*DASH-IF livesim2 · maintenance report · Q3 2026 (July to September)*

livesim2 is the DASH-IF live source simulator. It turns VoD DASH assets into synchronized live
streams and runs publicly at [livesim2.dashif.org](https://livesim2.dashif.org). This quarter
brought three releases, answered requests from outside the project, fixed several bugs, and sent
fixes found with livesim2 to dash.js and Shaka Player.

Prepared for SVTA. Maintainer: Torbjörn Einarsson. Also available as [PDF][pdf].

| Releases | Pull requests merged | Commits on main | Outside contributors engaged | Player fixes submitted upstream |
| :------: | :------------------: | :-------------: | :--------------------------: | :-----------------------------: |
| **3**    | **26**               | **53**          | **3**                        | **5**                           |

## Releases

| Version | Date | Main content |
| ------- | ---- | ------------ |
| [v1.12.0][v1.12.0] | 2026-07-23 | AV1 video with on-the-fly encryption; in-band CTA-608 closed captions (`timecc608_`) |
| [v1.13.0][v1.13.0] | 2026-08-11 | CTA-608 caption modes with paint-on as default; pop-on timing fix |
| [v1.14.0][v1.14.0] | 2026-09-30 | SVTA2053 ad-creative signaling; SCTE-35 rework; low-latency and paint-model subtitles; CMAF ingest labels and fixes. Deployed at livesim2.dashif.org. |

## External requests and contributions

* **SVTA2053 Ad Creative Signaling** ([#310][ls310]), requested by @avelad. Implemented in
  [#331][ls331] with @avelad commenting during review, and released in v1.14.0 as the `svta_` URL
  option. Each ad creative carries VAST-named tracking beacons, and the whole measurement round
  trip can be watched live at `/sgai/session_status`.
* **Two CMAF ingest bugs** reported by @chburdinat on 2026-09-23: chunked uploads held back each
  chunk's last bytes, adding one chunk of latency ([#341][ls341]), and with `ato` > 0 a session
  could push every chunk late for tens of seconds ([#342][ls342]). Both were fixed the next day
  ([#343][ls343], [#344][ls344]).
* **SCTE-35 `time_signal` support** proposed by @tru64master in [#313][ls313] and [#327][ls327].
  The PRs were not merged as submitted. The design was worked out together in [#335][ls335] and
  landed in [#336][ls336], with credit in the changelog.
* **DASH-IF Ingest track labels**: the Ingest spec now recommends `labl` boxes for track labels
  (Ingest PR 167). livesim2's CMAF ingest sender and receiver support them in both directions
  ([#348][ls348]).

## Bug fixes in livesim2

* CTA-608 captions were displayed 0.6 to 0.76 s after the time they named ([#325][ls325], fixed
  in v1.13.0).
* SCTE-35 messages carried a `pts_adjustment` that made every computed splice time 0
  ([#334][ls334]).
* SCTE-35 review findings ([#347][ls347]), checked against SCTE 35 2023r1 and SCTE 214-1:
  * adjacent breaks got duplicate message ids;
  * a cue right after the stream start was never delivered;
  * video timescales above about 5 MHz overflowed;
  * ad numbering used the wrong 2023r1 fields.
* `ProducerReferenceTime` ignored the `utc_` timing option ([#339][ls339]).
* CMAF ingest latency and pacing ([#341][ls341], [#342][ls342], above), and a duplicate `udta`
  box in ingested init segments.
* Other fixes:
  * generated subtitle AdaptationSets could share an `id`;
  * Windows builds served XML templates with CRLF line endings;
  * the AD BREAK slate failed on segments made of several fragments.

## New features

* AV1 video, including on-the-fly cenc/cbcs encryption ([#322][ls322]).
* In-band CTA-608 captions injected into AVC/HEVC video, with pop-on, paint-on and roll-up modes
  ([#323][ls323], [#329][ls329]).
* SVTA2053 Ad Creative Signaling ([#331][ls331]).
* SCTE-35 rework ([#336][ls336]):
  * the same break schedule as `sgai_` and `svta_`;
  * `time_signal` cues with nested segmentation levels;
  * cues carried in an MPD `EventStream`;
  * a visible AD BREAK slate with a countdown.
* Low-latency subtitles: generated stpp and WebVTT are chunked like the video, and unchanged
  restatements are marked as redundant ([#337][ls337]). Experimental [paint-model][paint-model]
  tracks `stpc` and `wvtc` are also available ([#345][ls345]).

## Fixes contributed to players

These were found by playing livesim2 streams, and they benefit every user of these players.

### dash.js

* CTA-608 captions rendered without merged or dropped text and with the right column alignment.
  [#5078][dj5078] — *merged 2026-09-01*
* Timed-text format taken from the sample entry instead of a substring search, which sent unknown
  text codecs to the WebVTT parser. [#5145][dj5145] — **in review**
* TTML captions invisible in Safari because the caption container stayed 0×0.
  [#5156][dj5156] — **in review**

### Shaka Player

* Each sample of a multi-sample stpp segment is clipped to its own time; before, overlapping
  captions were shown. Reported in [#10597][sp10597]. [#10602][sp10602] — *merged 2026-09-16*
* Every fragment of a multi-fragment WebVTT segment is parsed. [#10642][sp10642] —
  *merged 2026-09-25*
* SVTA2053 tracking issues reported: the last ad of an interstitial pod never fired `complete`
  ([#10545][sp10545]), and a spurious `resume` beacon fired on first playout
  ([#10562][sp10562]). — *both closed*

## Maintenance

* Supporting Go libraries were updated for the new features:
  * mp4ff v0.53 to v0.57: AV1 parsing and encryption, CTA-608 SEI, the `labl` box, paint-model
    boxes;
  * the new go-608 CTA-608 library, v0.5 to v0.9;
  * dash-mpd v0.17 to v0.18.1: zero `Event@duration`, `GroupLabel`.
* Security and CI: dependency updates (`golang.org/x/net`, `golang.org/x/crypto`), GitHub Actions
  moved to Node 24 runtimes, and a new govulncheck workflow ([#340][ls340]).
* Chunked segments share sample data instead of copying it ([#346][ls346]). Releases now take
  their version from the git tag ([#349][ls349]).

## Open going into Q4

* SVTA2053 follow-ups: remote tracking fields ([#332][ls332]) and VAST macros in tracking URLs
  ([#333][ls333]).
* SCTE-35 signaling bundled with ad content ([#335][ls335]), and multi-period SSAI with ad breaks
  as real ad Periods ([#338][ls338]).
* dash.js reviews of [#5145][dj5145] and [#5156][dj5156].

## Funding

Maintenance funding from SVTA: $15k/year.

[pdf]: https://github.com/Dash-Industry-Forum/livesim2/wiki/status/livesim2-Q3-2026-report.pdf
[paint-model]: https://github.com/Eyevinn/paint-model-subtitles
[v1.12.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.12.0
[v1.13.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.13.0
[v1.14.0]: https://github.com/Dash-Industry-Forum/livesim2/releases/tag/v1.14.0
[ls310]: https://github.com/Dash-Industry-Forum/livesim2/issues/310
[ls313]: https://github.com/Dash-Industry-Forum/livesim2/pull/313
[ls322]: https://github.com/Dash-Industry-Forum/livesim2/pull/322
[ls323]: https://github.com/Dash-Industry-Forum/livesim2/pull/323
[ls325]: https://github.com/Dash-Industry-Forum/livesim2/issues/325
[ls327]: https://github.com/Dash-Industry-Forum/livesim2/pull/327
[ls329]: https://github.com/Dash-Industry-Forum/livesim2/pull/329
[ls331]: https://github.com/Dash-Industry-Forum/livesim2/pull/331
[ls332]: https://github.com/Dash-Industry-Forum/livesim2/issues/332
[ls333]: https://github.com/Dash-Industry-Forum/livesim2/issues/333
[ls334]: https://github.com/Dash-Industry-Forum/livesim2/pull/334
[ls335]: https://github.com/Dash-Industry-Forum/livesim2/issues/335
[ls336]: https://github.com/Dash-Industry-Forum/livesim2/pull/336
[ls337]: https://github.com/Dash-Industry-Forum/livesim2/pull/337
[ls338]: https://github.com/Dash-Industry-Forum/livesim2/issues/338
[ls339]: https://github.com/Dash-Industry-Forum/livesim2/pull/339
[ls340]: https://github.com/Dash-Industry-Forum/livesim2/pull/340
[ls341]: https://github.com/Dash-Industry-Forum/livesim2/issues/341
[ls342]: https://github.com/Dash-Industry-Forum/livesim2/issues/342
[ls343]: https://github.com/Dash-Industry-Forum/livesim2/pull/343
[ls344]: https://github.com/Dash-Industry-Forum/livesim2/pull/344
[ls345]: https://github.com/Dash-Industry-Forum/livesim2/pull/345
[ls346]: https://github.com/Dash-Industry-Forum/livesim2/pull/346
[ls347]: https://github.com/Dash-Industry-Forum/livesim2/pull/347
[ls348]: https://github.com/Dash-Industry-Forum/livesim2/pull/348
[ls349]: https://github.com/Dash-Industry-Forum/livesim2/pull/349
[dj5078]: https://github.com/Dash-Industry-Forum/dash.js/pull/5078
[dj5145]: https://github.com/Dash-Industry-Forum/dash.js/pull/5145
[dj5156]: https://github.com/Dash-Industry-Forum/dash.js/pull/5156
[sp10545]: https://github.com/shaka-project/shaka-player/issues/10545
[sp10562]: https://github.com/shaka-project/shaka-player/issues/10562
[sp10597]: https://github.com/shaka-project/shaka-player/issues/10597
[sp10602]: https://github.com/shaka-project/shaka-player/pull/10602
[sp10642]: https://github.com/shaka-project/shaka-player/pull/10642
