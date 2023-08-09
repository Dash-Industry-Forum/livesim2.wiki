DASH-IF has sponsored [Eyevinn Technology][ev] to develop livesim2 and migrate livesim to livesim2 during Aug-Oct 2023.
For more details on the contract, see further below.


The ongoing/finished work is:

| Nr | What | Issue | PR | Status |
| -- | ---- | ----- | -- | ------ |
| 1  | Add automatic TLS certificates | [#24][I24] | [#57][P57] | In Review |
| 2  | Setup a Linode VM at https://livesim2.dashif.org | - | - | Machine up, waiting for DNS entry |
| 3  | Make [livesim content][l-c] available | [#53][I53] | - | Ongoing |
| 4  | Add DASH-IF thumbnail support | [#47][I47] | ? | Ongoing |

For more planned activities see the [project][pt] and the [issue list][il].

## Contract scope:

Consultant will provide the following services to DASH-IF:

```
a. Migrate the live services from Livesim1 to Livesim2
i. Retire Livesim1 and replace it with Livesim2.
ii. Move it from AWS to Linode.
iii. Provide tutorial and package for easy set up of Livesim2 as a local
service.
iv. Adding automatic TLS-certificates from Let's Encrypt
b. Develop new features and fix bugs whose priority is described by the
DASH-IF.
i. Support for less perfect content (29.97fps and audio not matching
video).
ii. Negative test cases
iii. Features that are missing from Livesim2 according to a prioritized
list provided by DASH-IF.

MILESTONES and DELIVERABLES
a. No milestones are defined upfront, as the work is expected to be
continuously ongoing.
b. With each sprint, the DASH-IF and Consultant will agree on what are the
priority issues that the DASH-IF would like addressed.
```

The currently planned work and status is:

| Nr | What | Issue | PR | Status |
| -- | ---- | ----- | -- | ------ |
| 1  | Add automatic TLS certificates | [#24][I24] | [#57][P57] | Done |
| 2  | Setup a Linode VM at https://livesim2.dashif.org | - | - | In Review |
| 3  | Make [livesim content][l-c] available | [#53][I53] | - | Ongoing |
| 4  | Add DASH-IF thumbnail support | [#47][I47] | ? | Ongoing |

[ev]: https://www.eyevinntechnology.se
[I24]: https://github.com/Dash-Industry-Forum/livesim2/issues/24
[I47]: https://github.com/Dash-Industry-Forum/livesim2/issues/47
[I53]: https://github.com/Dash-Industry-Forum/livesim2/issues/53
[P57]: https://github.com/Dash-Industry-Forum/livesim2/pull/57
[l-c]: https://github.com/Dash-Industry-Forum/livesim-content
[pt]: https://github.com/orgs/Dash-Industry-Forum/projects/7
[il]: https://github.com/Dash-Industry-Forum/livesim2/issues
