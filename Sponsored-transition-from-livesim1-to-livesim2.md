DASH-IF has sponsored [Eyevinn Technology][ev] to develop livesim2 and migrate livesim to livesim2 during Aug-Oct 2023.
For more details on the contract, see further below.


The ongoing/finished work is:

| Nr | What | Issue | PR | Status |
| -- | ---- | ----- | -- | ------ |
| 1  | Add automatic TLS certificates | [#24][I24] | [#57][P57] | Done |
| 2  | Setup a Linode VM at https://livesim2.dashif.org | - | - | Done |
| 3  | Make [livesim content][l-c] available | [#53][I53] | - | Done |
| 4  | Add DASH-IF thumbnail support | [#47][I47] | [#61][P61] | Done |
| 5  | Add stpp/IMSC-1 subtitle support (text and image) | [#45][I45] | [#63][P63] | Done |
| 6  | HTTP redirects for /livesim and /dash/vod for livesim compatibility | [#64][I64] | [#65][P65] | Done |
| 7  | Make all dash.js livesim test URLs work with livesim2 | [#59][I59] | [#68][P68] [#70][P70] | Done|
| 8  | Make all shaka-player livesim test URLs work with livesim2 | [#55][I55] | [#74][P74] [#75][P75] | Done |
| 9  | Provide livesim1 live streams online at https://livesim2.dashif.org | [#49][I49] | - | Done |
| 10 | Announce on livesim1 that livesim2 will replace livesim | [#56][I56] | - | Done |


For more planned activities see the [project][pt] and the [issue list][il].

The next milestone is [v0.9][m3].

**Contract scope**

```
Consultant will provide the following services to DASH-IF:

a. Migrate the live services from Livesim1 to Livesim2
  i. Retire Livesim1 and replace it with Livesim2.
  ii. Move it from AWS to Linode.
  iii. Provide tutorial and package for easy set up of Livesim2 as a local
service.
  iv. Adding automatic TLS-certificates from Let's Encrypt
b. Develop new features and fix bugs whose priority is described by the
DASH-IF.
  i. Support for less perfect content (29.97fps and audio not matching video).
  ii. Negative test cases
  iii. Features that are missing from Livesim2 according to a prioritized
       list provided by DASH-IF.

MILESTONES and DELIVERABLES
a. No milestones are defined upfront, as the work is expected to be
continuously ongoing.
b. With each sprint, the DASH-IF and Consultant will agree on what are the
priority issues that the DASH-IF would like addressed.
```

[ev]: https://www.eyevinntechnology.se
[I24]: https://github.com/Dash-Industry-Forum/livesim2/issues/24
[I45]: https://github.com/Dash-Industry-Forum/livesim2/issues/45
[I47]: https://github.com/Dash-Industry-Forum/livesim2/issues/47
[I49]: https://github.com/Dash-Industry-Forum/livesim2/issues/49
[I53]: https://github.com/Dash-Industry-Forum/livesim2/issues/53
[I55]: https://github.com/Dash-Industry-Forum/livesim2/issues/55
[I56]: https://github.com/Dash-Industry-Forum/livesim2/issues/56
[I59]: https://github.com/Dash-Industry-Forum/livesim2/issues/59
[I64]: https://github.com/Dash-Industry-Forum/livesim2/issues/64
[P57]: https://github.com/Dash-Industry-Forum/livesim2/pull/57
[P61]: https://github.com/Dash-Industry-Forum/livesim2/pull/61
[P63]: https://github.com/Dash-Industry-Forum/livesim2/pull/63
[P65]: https://github.com/Dash-Industry-Forum/livesim2/pull/65
[P68]: https://github.com/Dash-Industry-Forum/livesim2/pull/68
[P70]: https://github.com/Dash-Industry-Forum/livesim2/pull/70
[P74]: https://github.com/Dash-Industry-Forum/livesim2/pull/74
[P75]: https://github.com/Dash-Industry-Forum/livesim2/pull/75
[l-c]: https://github.com/Dash-Industry-Forum/livesim-content
[pt]: https://github.com/orgs/Dash-Industry-Forum/projects/7
[il]: https://github.com/Dash-Industry-Forum/livesim2/issues
[m1]: https://github.com/Dash-Industry-Forum/livesim2/milestone/1
[m2]: https://github.com/Dash-Industry-Forum/livesim2/milestone/2
[m3]: https://github.com/Dash-Industry-Forum/livesim2/milestone/3
