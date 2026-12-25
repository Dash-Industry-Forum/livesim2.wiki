
## URL parameters

livesim2 is configured by path elements between `/livesim2/` and the asset, each of the form `<key>_<value>`:

    https://livesim2.dashif.org/livesim2/segtimeline_1/tsbd_60/testpic_2s/Manifest.mpd

The [/urlgen/][urlgen] page builds such URLs from a form, and the [README][readme] describes the larger features in
detail. livesim2 grew out of [livesim1][livesim1], and most livesim1 URLs still work: the last column says which
parameters livesim1 has as well.

### Timing and MPD

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| start or ast | int >= 0 | availabilityStartTime in seconds after the Epoch | Yes |
| stop | int > 0 | Stop time for a time-limited event | Yes |
| startrel | int | Start time relative to now, set via a Location element | Yes |
| stoprel | int | Stop time relative to now, set via a Location element | Yes |
| timeoffset | float | Offset in seconds added to the server's wall-clock time | Yes |
| tsbd | int | timeShiftBufferDepth in seconds | Yes |
| mup | int > 0 | minimumUpdatePeriod in seconds | Yes |
| spd | int | suggestedPresentationDelay in seconds | Yes |
| snr | int | startNumber; -1 leaves it out of the MPD (which then means 1) | Yes |
| utc | hyphen-separated list | UTCTiming methods: `direct`, `head`, `ntp`, `sntp`, `httpxsdate`, `httpxsdatems`, `httpiso`, `httpisoms`, `none`, or `keep` alone to keep those of the VoD MPD | Yes |
| patch | int > 0 | MPD Patch with this TTL in seconds, see [[MPD-Patch]] | No |

### Segment addressing and codecs

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| segtimeline | `1` or `pattern` | SegmentTimeline with `$Time$`; `pattern` uses a SegmentTimeline Pattern for audio | Yes (`1`) |
| segtimelinenr | `1` or `pattern` | SegmentTimeline with `$Number$`; `pattern` as above | Yes (`1`) |
| inbandps | `0` or `1` | AVC and HEVC with in-band parameter sets, signaled as `avc3` and `hev1` | No |

### Low latency

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| ato | float or `inf` | availabilityTimeOffset in seconds, see [[AvailabilityTimeOffset]] | Yes |
| chunkdur | float > 0 | Chunk duration in seconds for on-the-fly chunking | Yes |
| ltgt | int | Low-latency target latency in milliseconds | No |
| ssras | `asId,value;...` | SegmentSequenceProperties (SSR) per AdaptationSet | No |
| chunkdurssr | `asId,duration;...` | Chunk duration per AdaptationSet in SSR mode; needs `ssras` | No |
| prft | `0` or `1` | `prft` boxes with the UTC time of the first frame in front of each segment or chunk, from the next release (after v1.15.3), see the [README][readme]. Off by default, but on for [CMAF ingest][ingest] | No |

### Multiple periods

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| periods | int 1-60 | Number of periods per hour | Yes |
| continuous | `1` | Period continuity signaling; needs `periods` | Yes |
| xlink | `1` | Completed periods are referenced via XLink; use with `periods` | Yes (as periods per hour) |

### Subtitles and captions

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| timesubsstpp | comma-separated languages | Generated `stpp` (TTML) subtitles showing the UTC time, one track per language | No |
| timesubswvtt | comma-separated languages | Generated `wvtt` (WebVTT) subtitles, as above | No |
| timesubsstpc | `langs[;nochange=0\|1][;body=0\|1]` | Experimental paint-model TTML, see [Low-latency subtitles][llsubs] | No |
| timesubswvtc | `langs[;nochange=0\|1]` | Experimental paint-model WebVTT, as above | No |
| timesubsdur | int > 0 | Cue duration of generated subtitles in milliseconds (default 900) | No |
| timesubssegnr | `0` or `1` | Segment number in the cue text (default 1) | No |
| timesubsreg | `0` or `1` | Region of generated subtitles: 0 bottom, 1 top | No |
| timecc608 | `<channel>-<lang>[-<mode>[-<modifier>]]` | In-band CTA-608 captions with a UTC clock, for example `CC1-eng`, see the [README][readme] | No |

### Ad signaling

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| scte35 | `1`, `2`, `3`, or a break schedule with options | SCTE-35 ad avails in-band and/or in the MPD, see [SCTE-35 ad-avail signaling][scte35] | Yes (`1`-`3`) |
| sgai | break schedule with options, e.g. `30:20` or `p60:20` | Server-Guided Ad Insertion (DASH Ed. 6 Alternative MPD), see [[Server-Guided-Ad-Insertion]] | No |
| svta | break schedule with options | SVTA2053 ad creative signaling, see [SVTA2053 ad creative signaling][svta] | No |

### Content protection and signing

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| drm | package name | Encryption with a DRM package configured with `--drmcfgfile`, see [[DRM-and-Encryption]] | No |
| eccp | `cbcs` or `cenc` | DASH-IF Enhanced ClearKey Content Protection, see [[DRM-and-Encryption]] | No |
| c2pa | `vsi` or `seg` | Experimental C2PA live media signing with Verifiable Segment Info (`vsi`) or, from the next release (after v1.15.3), per-segment manifests (`seg`); needs a server started with `--c2pa`, see [[C2PA-Live-Media-Signing]] | No |
| c2paalg | `ed25519`, `es256` or `ps256` | Signing algorithm of `c2pa_seg` (default `ed25519`), from the next release (after v1.15.3) | No |

### Content steering

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| steer | `loc1,loc2[,...][;options]` | DASH Content Steering between service locations, see [DASH Content Steering][steering] | No |
| csid | name | Steering group: clients with the same `csid` switch together | No |
| cdn, sid | | Set by livesim2 in the BaseURLs it generates for steering, not for hand-written URLs | No |

### Annex I and negative tests

| Parameter | Values | Description | livesim1 |
| --------- | ------ | ----------- | -------- |
| annexI | `key=value,...` | Query parameters that the MPD asks clients to add to video segment requests, see [[Annex-I-Query-Parameters]] | No |
| statuscode | `[{code:404,cycle:30,rsq:0,rep:video},...]` | Cyclic HTTP error responses to segment requests: `code` 400-599, `cycle` in seconds, `rsq` the relative sequence number in the cycle, `rep` the Representations (all if left out) | No |
| traffic | `u50d10,u10d50` | Up (`u`), down (`d`), slow (`s`) and hanging (`h`) intervals in seconds, one pattern per BaseURL; down gives 404, slow delays responses by 2 s, hang by 10 s | No |

### livesim1 parameters that livesim2 does not support

* `modulo` is rejected with 400 Bad Request.
* `baseurl`, `mpdcallback` and `sts` are not recognized, so a URL with them fails with 404.
* `cont`, `dur`, `etp`, `etpDuration`, `init`, `insertad`, `peroff`, `segtimelineloss`, `sidx` and `tfdt` are accepted
  by v1.15.3 and earlier releases, which do not act on them. From the next release they are not recognized either,
  so a URL with one of them fails with 404.
* Instead of inserting a `sidx` on request (`sidx_1`), livesim2 keeps the `sidx` of VoD segments that have one and
  updates it to match the live segment; chunked low-latency segments are sent without it.
* livesim1 accepted and ignored `sid`; livesim2 uses it for content steering.

## Query-string time specification

There are a few query-string parameters that can be used to specify the wall-clock time that livesim2 uses
to generate a response. In this way, it is possible to get the response corresponding to a request at
a specific time in the past or in the future.

The parameters are

| parameter | value | meaning |
| ----------| ----- | ------- |
| nowMS | int | Time since epoch start 1970-01-01 in milliseconds |
| nowDate | ISO 8601 timestamp | A UTC time specified (will be converted to nowMS as milliseconds + 1) |
| publishTime | ISO 8601 timestamp | similar to nowDate, but used to fetch an MPD with a certain publishTime |

With these timestamps, one can for example ask for a segment at a specific time and see if it is available:

`livesim2/asset/video/2323322.cmfv?nowMS=1713528527000`.

It also applies to MPD Patch where one can ask for a patch relative a publishTime with a nowDate 18s later.

`/patch/.../Manifest.mpp?publishTime=2024-04-16T07:34:38Z&nowDate=2024-04-16T07:34:56Z"`

This request will generate the same MPD patch document totally independent of the current wall-clock time.

*Note. In general, it should be possible to use an RFC-3339 timestamp instead of an ISO 8601 timestamp*.

[livesim1]: https://github.com/Dash-Industry-Forum/dash-live-source-simulator
[readme]: https://github.com/Dash-Industry-Forum/livesim2#readme
[urlgen]: https://livesim2.dashif.org/urlgen/
[llsubs]: https://github.com/Dash-Industry-Forum/livesim2#low-latency-subtitles
[scte35]: https://github.com/Dash-Industry-Forum/livesim2#scte-35-ad-avail-signaling
[svta]: https://github.com/Dash-Industry-Forum/livesim2#svta2053-ad-creative-signaling
[steering]: https://github.com/Dash-Industry-Forum/livesim2#dash-content-steering
[ingest]: https://github.com/Dash-Industry-Forum/livesim2#cmaf-ingest-support
