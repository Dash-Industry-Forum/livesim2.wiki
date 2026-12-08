*DASH-IF livesim2 · status · December 2026 · what happened since Berlin*

livesim2 is the DASH-IF live source simulator. It turns VoD DASH assets into wall-clock
synchronized live streams, and every feature is a URL option. It runs publicly at
[livesim2.dashif.org](https://livesim2.dashif.org), with a URL generator at `/urlgen`. This page
covers June 20 to December 8, 2026, from the Berlin meeting and v1.10.0 with Server-Guided Ad
Insertion (SGAI) up to today.

Torbjörn Einarsson, Eyevinn Technology. Also available as [PDF slides][pdf].

| Releases | Pull requests merged | Commits on main | Issues closed | Outside contributors | Player fixes sent upstream |
| :------: | :------------------: | :-------------: | :-----------: | :------------------: | :------------------------: |
| **8**    | **88**               | **162**         | **24**        | **6**                | **5** (3 merged)           |

Commits are counted from the v1.10.0 tag. Outside contributors are people who sent code,
requests or bug reports.

## Releases

| Version | Date | Main content |
| ------- | ---- | ------------ |
| v1.10.0 | 2026-06-15 | SGAI, shown in Berlin |
| [v1.11.0][v1.11.0] | 2026-06-30 | Content Steering; XLink Periods |
| [v1.12.0][v1.12.0] | 2026-07-23 | AV1 with encryption; CTA-608 captions |
| [v1.13.0][v1.13.0] | 2026-08-11 | CTA-608 modes: paint-on, roll-up |
| [v1.14.0][v1.14.0] | 2026-09-30 | SVTA2053; SCTE-35 rework; low-latency subtitles |
| [v1.15.0][v1.15.0] to [v1.15.3][v1.15.3] | 2026-10-23 to 10-27 | C2PA signing; SegmentTimeline assets; dashcheck fixes; performance |
| v1.16.0 | next | SGAI preroll and demo; low-latency signaling |

livesim2.dashif.org runs **v1.15.3** with livesim-content v3.0.0. The work for v1.16.0 is on main.

## The Berlin proposals, and beyond

| Proposed in Berlin | Status | What exists today |
| --- | --- | --- |
| Content Steering | v1.11.0 | `steer_`: steering server, trigger and rotate modes, live monitor, client verification |
| More SGAI: SVTA2053 | v1.14.0 | `svta_`: ad creative signaling with tracking beacons, remote tracking in v1.15.0 |
| Mixed encrypted content and clear ads | partly | `sgai_` with `eccp_`: encrypted main content, clear ad pod. Ad Periods: [#338][ls338] |
| CMCD validation and report receiver | open | Only the CMCD sent with SGAI beacons is recorded |
| Key rotation | open | Not started |

Not discussed in Berlin:

| Feature | Status | |
| --- | --- | --- |
| C2PA live media signing | v1.15.0 | Signed init segments, and a VSI `emsg` per segment |
| livesim-content | v3.0.0 | All service content in the repository, `contentgen` |
| On-the-fly CTA-608 captions | v1.12.0 | A caption clock in any AVC or HEVC video |
| SCTE-35 rework | v1.14.0 | `time_signal`, MPD events, a visible slate |
| Low-latency subtitles | v1.14.0 | Chunked like the video, paint-model tracks |
| Conformance checks | nightly | dashcheck on main and on livesim2.dashif.org |

## Ad insertion

### SGAI: from demo to stock players

* **Preroll** when a viewer joins (Annex G.23): `sgai_p60:20;preroll=10`
  ([#364][ls364], contributed by @bbert).
* The ad request carries the **Annex I state of every break**: how late it starts, how much is
  left, and how often it was played ([#425][ls425]).
* Ad decisioning at `/sgai/ads.mpd`, and short beacons with only the session and break ids.
* Breaks that ended stay in the MPD until they leave the timeshift buffer.
* A **demo page** at `/sgai/demo/` (server option `--sgaidemodir`): one live stream, two players,
  two ad pods.

In Berlin the players were patched. Today *stock Shaka Player 5.3* plays these streams. The gaps
found with livesim2 were fixed by the Shaka team, and late join, preroll and the real Annex I
state come with Shaka 5.4.0.

![The SGAI demo page: two stock Shaka players on the same live stream showing different ads](images/sgai-demo-stock-shaka.png)

### SVTA2053 Ad Creative Signaling

* Requested by @avelad of Shaka Player ([#310][ls310]), released in v1.14.0 as `svta_`.
* An `EventStream` describes each creative: identifiers, duration and tracking URLs.
* VAST-named tracking events: `impression`, `start`, the quartiles, `complete`, `pause`, `resume`
  and click tracking.
* The same signaling inside SGAI ad pods with `sgai_…;svta=1`.
* **Remote tracking** (v1.15.0): the tracking is fetched from a `$remote.tracking` URL, with
  failure modes to test the player.
* The whole measurement round trip is visible live at `/sgai/session_status`.

```
/livesim2/svta_p60:20;ads=2/testpic_2s/Manifest.mpd?sessionId=alice
```

### SCTE-35: reworked ad-avail signaling

* `time_signal` cues with nested segmentation levels, next to the legacy `splice_insert`.
* Carried in `emsg` boxes, in an MPD `EventStream` (`mpd=bin` or `mpd=xml`), or both.
* An AD BREAK slate, and a countdown before the break, make the avail visible on screen.
* The messages are tested against an independent decoder and the samples of the specification.
* The design was worked out with @tru64master, who proposed the `time_signal` support
  ([#335][ls335], [#336][ls336]).

One break schedule, three ways to signal it:

```
/livesim2/sgai_p60:20@10/...                     Alternative MPD Replace events
/livesim2/svta_p60:20@10;ads=2/...               SVTA2053 ad creative events
/livesim2/scte35_p60:20@10;cmd=timesignal/...    SCTE-35 cue messages
```

## Delivery

### DASH Content Steering

* `steer_alpha,beta` advertises several service locations, "CDNs", that all point back to
  livesim2, plus a `ContentSteering` element.
* The steering server answers with a pathway priority and a TTL: `mode=trigger` holds until
  switched, `mode=rotate` rotates every TTL.
* Switch one session, or a whole `csid_` group, from the API or the live monitor page
  `/steering/session_status`.
* The client's `_DASH_pathway` and `_DASH_throughput` messages are verified, and a client that
  ignores the steering is flagged.
* Released in **v1.11.0**, ten days after Berlin.

Also in v1.11.0: `xlink_1` replaces completed Periods with XLink `onRequest` references,
contributed by @bbert.

### Low latency

* **Signaling for `chunkdur_` streams** (v1.16.0): the DASH-IF low-latency profile, a `Resync`
  element, MPD validity expiration events and `@qualityRanking`.
* **Low-delay Partial Segments, `ssras_`** (v1.15.0): a Partial Segment is available after its
  own duration, and gives 425 before that. `SegmentSequenceProperties@cadence` follows the IDR
  pictures of the content.
* **In review**, from @dsilhavy of dash.js: AV1 switch frames, `selfinit_` segments for fast
  tune-in, and 59.94 fps content ([#426][ls426] to [#429][ls429]).

### CMAF ingest

* **Track labels** in `labl` boxes, as the DASH-IF Ingest specification now recommends: the MPD
  `Label` and `GroupLabel` travel in both directions ([#348][ls348]).
* Chunked uploads no longer hold back the end of every chunk, and chunks are paced against the
  current time. Both were reported by @chburdinat and fixed the next day ([#341][ls341],
  [#342][ls342]).
* The receiver answers 400 to an upload that ends inside an MP4 box, and the ingester sends a
  failed segment once more ([#365][ls365]).
* Hardening: no allocation from a claimed size, 413 for chunks above 200 MB, no hang on a box of
  size 0 ([#369][ls369]).

## Media and captions

### Codecs and assets

* **AV1** video, with on-the-fly `cenc` and `cbcs` encryption (v1.12.0).
* `inbandps_1` serves AVC and HEVC as `avc3` and `hev1`, with in-band parameter sets, from the
  same content (v1.15.0).
* VoD assets with **SegmentTimeline and `$Number$`**, as Shaka Packager writes them, can now be
  used (v1.15.0).
* **livesim-content v3.0.0**: all content of livesim2.dashif.org is in the
  [repository][livesim-content], and all its MPDs pass dashcheck. The new `contentgen` tool makes
  a test asset from a YAML config, with AVC, HEVC or AV1. `testpic4_8s` is now generated, and only
  its config is stored.

![testpic4_8s: every Representation shows its own codec, bitrate, resolution, segment and frame number](images/testpic4_8s.png)

### On-the-fly CTA-608 captions

* **Before:** captions came only with a canned asset, encoded into its video once and for all.
* **Now:** `timecc608_CC1-eng` writes them on the fly into any AVC or HEVC video, as SEI
  messages (v1.12.0).
* A UTC clock and the segment number, frame-accurate, also in low-latency chunks.
* CTA-608 sends one byte pair per frame, so paint-on types **two characters per frame**.
* Also roll-up and pop-on modes (v1.13.0), built on the new [go-608][go-608] library.

### Low-latency subtitles: the video cadence at low cost

* The goal: subtitle chunks as short as the video's, down to **one frame**, so that video and
  audio never wait for the subtitles.
* Today every chunk must repeat the whole document: `stpp` chunked at 25 fps costs about
  280 kbit/s and 25 XML parses a second, for text that changes less than once a second.
* The **paint model** is the optimization: a chunk where nothing changes is an 8-byte sample.
* In livesim2: `stpp` and `wvtt` chunked like the video (v1.14.0), and the experimental `stpc`
  and `wvtc` tracks to measure and to test players.
* Background and measurements: [paint-model-subtitles][paint-model].

**MPEG contribution m78455** proposes this for ISO/IEC 14496-30. It will be discussed in an open
meeting on December 9, 2026.

### C2PA live media signing

* Contributed by @mrappard ([#354][ls354]), released in v1.15.0 as **experimental**.
* Server option `--c2pa`: every clear init segment gets a C2PA manifest.
* URL option `c2pa_vsi`: every media segment gets a C2PA 2.5 *Verifiable Segment Info* `emsg`.
* Your own certificate with `--c2pacert` and `--c2pakey`, otherwise a generated test CA.
* Not yet together with encryption or low-latency chunks.

```
https://livesim2.dashif.org/livesim2/c2pa_vsi/testpic_2s/Manifest.mpd
```

## Quality

### dashcheck: livesim2 is checked every night

* [dashcheck][dashcheck] is a new open-source MPEG-DASH conformance checker for MPDs, segments
  and live timing: a Go command-line tool that also runs in the browser.
* Two sweeps over every asset and every URL option led to **more than 20 fixes** in livesim2,
  released in v1.15.0 and v1.15.3 ([#394][ls394]).
* Typical findings: audio edit lists, `trun` versions, `@publishTime`, timescales, Period
  boundaries, and 500 answers that should be 4xx.
* **Nightly CI** checks a server built from main with the test assets, and livesim2.dashif.org
  with the DASH-IF test vectors.

Left as known: one content limit by design, and two open questions on the dashcheck side.

### Faster, and easier to maintain

* Segments are written straight to the response, without copies of the sample data: 20 to 67 %
  fewer allocated bytes per segment, and up to 40 % less time.
* VoD segments are read into reused buffers, which removes up to 98 % of the rest for clear
  video.
* The AD BREAK slate is generated about three times faster.
* Go 1.27, with timing tests on a fake clock and an in-memory server.
* Web pages are rendered with type-safe *templ* components.
* `govulncheck` in CI, and the version comes from the git tag, also in the Docker image.
* A logo, a favicon and a link preview image.

## What went upstream

| Project | Result |
| --- | --- |
| dash.js | CTA-608 rendering fix merged ([#5078][dj5078]). Timed-text format detection ([#5145][dj5145]) and TTML in Safari ([#5156][dj5156]) are in review |
| Shaka Player | `stpp` sample clipping ([#10602][sp10602]) and multi-fragment WebVTT ([#10642][sp10642]) merged. The SVTA2053 and SGAI issues found with livesim2 were fixed by the Shaka team |
| [mp4ff][mp4ff] | 13 releases, v0.53 to v0.64: AV1 encryption, CTA-608 SEI, `labl` boxes, far fewer allocations |
| [go-608][go-608] | New CTA-608 library, v0.5 to v0.9 |
| [dash-mpd][dash-mpd] | v0.16 to v0.19: the final DASH 6th edition schema, `GroupLabel` |
| [hi264][hi264] | v0.11 to v0.12: the encoder behind the AD BREAK slate |

## Contributions and requests from outside

| Who | What |
| --- | --- |
| @bbert | XLink `onRequest` Periods (v1.11.0), SGAI preroll (v1.16.0), `startWithOffset` ([#434][ls434], in review) |
| @mrappard | C2PA live media signing (v1.15.0) |
| @tru64master | SCTE-35 `time_signal` proposal, designed together (v1.14.0) |
| @avelad | SVTA2053 request (v1.14.0), and the SGAI fixes in Shaka Player |
| @chburdinat | Two CMAF ingest bug reports (v1.14.0) |
| @dsilhavy | Four pull requests for low-delay DASH ([#426][ls426] to [#429][ls429], in review) |

Many of the features on this page started as a request, a bug report or a pull request from
someone else.

## What comes next

**v1.16.0**

* SGAI preroll, Annex I state and the demo page
* Low-latency signaling

**In review**

* Low-delay DASH: AV1 switch frames, `selfinit_`, 59.94 fps ([#426][ls426] to [#429][ls429])
* SGAI `startWithOffset` ([#434][ls434])

**Backlog**

* Ad Periods on the main timeline: multi-period SSAI ([#338][ls338])
* VAST macros in SVTA2053 tracking URLs ([#333][ls333])
* SCTE-35 follow-ups ([#375][ls375])
* From Berlin: CMCD report receiver, key rotation
* Common Access Token ([#225][ls225])

What should livesim2 simulate next? Issues and ideas are welcome on
[GitHub](https://github.com/Dash-Industry-Forum/livesim2/issues).

## Try it

* **livesim2.dashif.org** runs v1.15.3: start at `/urlgen` and `/assets`
* Source, issues and wiki: [github.com/Dash-Industry-Forum/livesim2](https://github.com/Dash-Industry-Forum/livesim2)
* Docker image: `ghcr.io/dash-industry-forum/livesim2/livesim2:v1.15.3`
* Test content: [livesim-content][livesim-content]
* Conformance checker: [dashcheck][dashcheck]
* Live monitors: `/sgai/session_status` and `/steering/session_status`

[pdf]: https://github.com/Dash-Industry-Forum/livesim2/wiki/status/livesim2-status-2026-12.pdf
[livesim-content]: https://github.com/Dash-Industry-Forum/livesim-content
[dashcheck]: https://github.com/tobbee/dashcheck
[paint-model]: https://github.com/Eyevinn/paint-model-subtitles
[mp4ff]: https://github.com/Eyevinn/mp4ff
[go-608]: https://github.com/Eyevinn/go-608
[dash-mpd]: https://github.com/Eyevinn/dash-mpd
[hi264]: https://github.com/Eyevinn/hi264
[v1.11.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.11.0
[v1.12.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.12.0
[v1.13.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.13.0
[v1.14.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.14.0
[v1.15.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.15.0
[v1.15.3]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.15.3
[ls225]: https://github.com/Dash-Industry-Forum/livesim2/issues/225
[ls310]: https://github.com/Dash-Industry-Forum/livesim2/issues/310
[ls333]: https://github.com/Dash-Industry-Forum/livesim2/issues/333
[ls335]: https://github.com/Dash-Industry-Forum/livesim2/issues/335
[ls336]: https://github.com/Dash-Industry-Forum/livesim2/pull/336
[ls338]: https://github.com/Dash-Industry-Forum/livesim2/issues/338
[ls341]: https://github.com/Dash-Industry-Forum/livesim2/issues/341
[ls342]: https://github.com/Dash-Industry-Forum/livesim2/issues/342
[ls348]: https://github.com/Dash-Industry-Forum/livesim2/pull/348
[ls354]: https://github.com/Dash-Industry-Forum/livesim2/pull/354
[ls364]: https://github.com/Dash-Industry-Forum/livesim2/pull/364
[ls365]: https://github.com/Dash-Industry-Forum/livesim2/pull/365
[ls369]: https://github.com/Dash-Industry-Forum/livesim2/pull/369
[ls375]: https://github.com/Dash-Industry-Forum/livesim2/issues/375
[ls394]: https://github.com/Dash-Industry-Forum/livesim2/issues/394
[ls425]: https://github.com/Dash-Industry-Forum/livesim2/issues/425
[ls426]: https://github.com/Dash-Industry-Forum/livesim2/pull/426
[ls429]: https://github.com/Dash-Industry-Forum/livesim2/pull/429
[ls434]: https://github.com/Dash-Industry-Forum/livesim2/pull/434
[dj5078]: https://github.com/Dash-Industry-Forum/dash.js/pull/5078
[dj5145]: https://github.com/Dash-Industry-Forum/dash.js/pull/5145
[dj5156]: https://github.com/Dash-Industry-Forum/dash.js/pull/5156
[sp10602]: https://github.com/shaka-project/shaka-player/pull/10602
[sp10642]: https://github.com/shaka-project/shaka-player/pull/10642
