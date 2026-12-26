# C2PA live media signing (experimental)

livesim2 can sign live streams with [C2PA][c2pa-org] content credentials, so that a client can check that every segment
comes from the signer of the stream and that nothing in it has changed. This is meant for testing players and
validators. The [README][readme-c2pa] describes the options in detail.

## The two methods

C2PA 2.5 has two methods for live video, and livesim2 has a URL option for each:

| | Verifiable Segment Info (VSI) | Per-segment manifests |
| --- | --- | --- |
| URL option | `c2pa_vsi` | `c2pa_seg` |
| Available | since v1.15.0 | from the next release (after v1.15.3) |
| C2PA 2.5 | §15.5 | §15.4 |
| Init segment | C2PA manifest that announces a session key | C2PA manifest |
| Media segment | `emsg` box signed with the session key, about 0.4 kB | its own C2PA manifest in a `uuid` box, about 2 to 2.5 kB |
| Order of the segments | the sequence number in the `emsg` must increase, so a missing segment is accepted | each manifest names the ID of the one before it, so a missing segment is detected |
| MPD | `InbandEventStream` for the `emsg` boxes | unchanged |
| Algorithm for the segments | Ed25519 | `c2paalg_ed25519` (default), `c2paalg_es256` or `c2paalg_ps256` |
| Low-latency chunks (`chunkdur_`) | no | yes, with an experimental placement of the box (see below) |
| Encryption (`eccp_`, `drm_`) | no | yes, also for pre-encrypted assets (see below) |
| After a server restart | fetch the init segment again, since the session keys are new | the IDs change, unless the server has a fixed `--c2paseed` |

Neither can be combined with `ssras_`, and `c2pa_vsi` not with generated time subtitles or `inbandps_1` either.
livesim2 answers such URLs with 400 Bad Request. CMAF ingest refuses `c2pa_seg`.

## Try it

The public server signs with VSI:

    https://livesim2.dashif.org/livesim2/c2pa_vsi/testpic_2s/Manifest.mpd

From the next release (after v1.15.3), there are also per-segment manifests, here with the default algorithm, with
ES256, and with low-latency chunks:

    https://livesim2.dashif.org/livesim2/c2pa_seg/testpic_2s/Manifest.mpd
    https://livesim2.dashif.org/livesim2/c2pa_seg/c2paalg_es256/testpic_2s/Manifest.mpd
    https://livesim2.dashif.org/livesim2/c2pa_seg/chunkdur_0.5/ato_1.5/testpic_2s/Manifest.mpd

The [/urlgen/][urlgen] page has the C2PA options as well. Players without C2PA support should ignore the added boxes.

## Your own server

Signing is off unless the server is started with `--c2pa`:

    out/livesim2 --vodroot=cmd/livesim2/app/testdata/assets --c2pa

* `--c2pacert` and `--c2pakey` set the certificate chain and the private key (PEM) that sign the manifests. Without
  them, livesim2 makes a test CA and test certificates at every start.
* From the next release (after v1.15.3), the test CA can be fetched from `/c2pa/testca.pem`, to be used as a trust
  anchor. Without it, a validator can check the signatures and the order of the segments, but not who signed them.
* From the next release, `--c2paseed` sets the secret that the manifest IDs of `c2pa_seg` are derived from. Servers with
  the same secret and stream URL give the same IDs.

## Check a stream with c2patool

The live video support in [c2patool][c2pa-rs] is not released yet. The branch `livesim2-interop` of
[Eyevinn/c2pa-rs][ev-c2pa-rs] has it, as in [c2pa-rs PR #2631][c2pa-rs-2631] with fixes. This builds
`target/release/c2patool`:

```sh
git clone -b livesim2-interop https://github.com/Eyevinn/c2pa-rs
cd c2pa-rs
cargo build --release -p c2patool --features unstable_live_video
```

With that `c2patool` in your `PATH`, fetch an init segment and some consecutive media segments, which are 2 s long here,
and validate them:

```sh
BASE=https://livesim2.dashif.org/livesim2/c2pa_vsi/testpic_2s/V300
mkdir segments && cd segments
curl -O $BASE/init.mp4
first=$(( $(date +%s) / 2 - 8 ))
for i in 0 1 2 3; do curl -O $BASE/$((first + i)).m4s; done
c2patool init.mp4 live-video --segments_glob '*.m4s'
```

The result is `"validation_state": "Valid"` in the JSON report. The validation fails if a segment is changed, unsigned
or
out of order. A missing segment makes it fail with `c2pa_seg`, but not with `c2pa_vsi`.

With the server's test CA as trust anchor, the state is `Trusted` instead. c2patool reads the trust anchors from
`c2pa-trust-list.pem` in the directory of its settings file, which itself does not have to exist:

```sh
mkdir ../trust
curl -o ../trust/c2pa-trust-list.pem http://localhost:8888/c2pa/testca.pem
c2patool --settings ../trust/c2pa.toml init.mp4 live-video --segments_glob '*.m4s'
```

The segments must come from the same server, without a restart in between, since the test CA is new at every start.

## Demo page

From the next release (after v1.15.3), livesim2 has a demo page that plays one stream in two dash.js players, signed
with VSI in one and with per-segment manifests in the other. For every segment it shows whether dash.js found it valid,
the
bytes that C2PA adds, and the time for signing and validation. It can switch algorithm, and between whole segments, low
latency and ultra-low latency.

The page is served at `/c2pa/demo/` by a server started with `--c2pa --c2pademodir web/c2pa-demo`. It needs a dash.js
build with C2PA validation, which dash.js has not released yet ([dash.js PR #5102][dashjs-5102]). The
[README][readme-demo] tells how to build it.

## Encrypted streams

From the next release (after v1.15.3), `c2pa_seg` also signs encrypted streams, for example with ClearKey:

    https://livesim2.dashif.org/livesim2/c2pa_seg/eccp_cbcs/testpic_2s/Manifest.mpd

The segments are encrypted first and signed afterwards, since a C2PA hash covers the bytes of a segment as they are
stored. A player or c2patool can then validate a segment without the key, and a player can do it before the segment is
decrypted. The signature covers the encrypted samples, so it does not tell whether the player has the right key.

See [[DRM-and-Encryption]] for `eccp_` and `drm_`.

## Low latency and the placement of the box

With `c2pa_seg` and `chunkdur_`, livesim2 sends each chunk as soon as it is ready and puts the `uuid` box with the
manifest after the last `mdat` of the segment. There is still one manifest per segment, not one per chunk.

This placement is an experiment. C2PA 2.5 puts the box before the first `mdat`, so the whole segment must be known
before any of it can be sent, and CMAF has no place for a box after the last fragment of a segment. The change is
proposed to the C2PA working group as [c2pa-org/specs-core#2779][specs-core-2779], which only C2PA members can read.
There is a [public summary][summary]. The placement may change with the outcome.

[c2pa-org]: https://c2pa.org
[readme-c2pa]: https://github.com/Dash-Industry-Forum/livesim2#c2pa-live-media-signing-experimental
[readme-demo]: https://github.com/Dash-Industry-Forum/livesim2#c2pa-demo-page
[urlgen]: https://livesim2.dashif.org/urlgen/
[c2pa-rs]: https://github.com/contentauth/c2pa-rs
[ev-c2pa-rs]: https://github.com/Eyevinn/c2pa-rs/tree/livesim2-interop
[c2pa-rs-2631]: https://github.com/contentauth/c2pa-rs/pull/2631
[dashjs-5102]: https://github.com/Dash-Industry-Forum/dash.js/pull/5102
[specs-core-2779]: https://github.com/c2pa-org/specs-core/issues/2779
[summary]: https://github.com/c2pa-org/specifications/issues/134#issuecomment-7675454790
