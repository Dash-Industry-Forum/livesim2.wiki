# Welcome to the livesim2 wiki!

**livesim2** is an initiative of the [DASH Industry Forum][DASH-IF] to provide a flexible and performant emulated live DASH
source for testing of live DASH streaming to clients and other system components.

The URL structure used is very close to `dash-live-source-simulator (livesim1)` [livesim1], and most URLs
should still work with livesim2.

## Advantages of livesim2 compared to livesim1

The main advantages of livesim2 are:

* Livesim2 requires much less resources and is much easier to set up for local deployment or online with HTTPS via
Let's Encrypt support. Some short test content comes bundled with the source code, but there is also longer content
available at [livesim-content](livesim-content).

* Livesim2 is also much less limited in what content it supports. The assets can have a duration which is an
integral number of milliseconds instead of seconds and the same is true for the average segment duration.
This makes it possible to use 29.97fps video content and 25fps content with 1.92s segments.

* No need for a special content preparation step.

* Support for both SegmentTemplate with `$Number$` and SegmentTimeline with `$Time$` input VoD content

* Automatically generated subtitles with timing information in either wvtt or stpp format, chunked for low latency,
and in-band CTA-608 captions

* Low-latency DASH with on-the-fly chunking, also with Segment Sequence Representations (SSR)

* Ad signaling and insertion: SCTE-35 ad avails, Server-Guided Ad Insertion (SGAI) and SVTA2053 ad creative signaling

* Encryption with DASH-IF ECCP (ClearKey) or commercial DRMs via CPIX, and experimental
[[C2PA live media signing|C2PA-Live-Media-Signing]]

* DASH Content Steering, MPD Patch and Annex I query parameters

* Negative tests with cyclic HTTP errors and traffic problems per BaseURL

* CMAF ingest generation, with a separate receiver tool

See [[URL-Parameters]] for all URL parameters, and which of them livesim1 also has.

## By whom

This project is organized by the [Dash Industry Forum][DASH-IF], a non-profit industry association established to catalyze the adoption of MPEG-DASH. The base of this service has been made developed and made available by [Eyevinn Technology][Eyevinn] which is one of many [members] of DASH-IF.

## Status reports

* [[December 2026 status: what happened since Berlin|livesim2-status-2026-12]] ([PDF slides][status-2026-12])
* [[Q3 2026 report|livesim2-Q3-2026-report]] ([PDF][report-2026-Q3])

## Sponsoring or Specific Feature Requests

DASH-IF has sponsored work to [[transition from livesim to livesim2|Sponsored-transition-from-livesim1-to-livesim2]].

If you want to sponsor further development of this project, you can contact [Eyevinn Technology][eyevinn] directly,
or convince your organisation to sponsor Eyevinn or other development organisation to achieve the improvements or
new issues you desire.

[livesim1]: https://github.com/Dash-Industry-Forum/dash-live-source-simulator.wiki
[livesim-content]: https://github.com/Dash-Industry-Forum/livesim-content
[livesim2-online]: https://livesim2.dashif.org
[DASH-IF]: http://dashif.org/
[Eyevinn]: https://www.eyevinntechnology.se
[members]: http://dashif.org/members/
[report-2026-Q3]: https://github.com/Dash-Industry-Forum/livesim2/wiki/status/livesim2-Q3-2026-report.pdf
[status-2026-12]: https://github.com/Dash-Industry-Forum/livesim2/wiki/status/livesim2-status-2026-12.pdf
