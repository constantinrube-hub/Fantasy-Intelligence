# FIE automatic workflow usability — rolling 14 days

Generated: `2026-12-10T00:06:55.942229+00:00`

Runs: **262**; usable: **81**; investigate: **27**; known gaps: **30**.

| State | Runs | Meaning |
|---|---:|---|
| USABLE | 81 | The invocation produced or verified a current, contract-valid result for its purpose. |
| NO_OP | 124 | Nothing was due, the immutable result already existed, or policy correctly skipped the invocation. |
| PARTIAL | 30 | Some intended evidence is usable, but declared source or portfolio coverage is incomplete. |
| BLOCKED | 0 | The workflow completed technically but did not prove a usable result for its intended purpose. |
| MISSED | 3 | A time-bound evidence opportunity passed without a valid prospective capture. |
| INFRASTRUCTURE | 24 | The workflow did not complete successfully because of a technical, runner, validation, or delivery failure. |

## Workflows

| Workflow | Runs | Usable | No-op | Partial | Blocked | Missed | Infrastructure | Investigate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Refresh FIE Current Season | 27 | 10 | 0 | 0 | 0 | 0 | 17 | 17 |
| Build FIE Window 1C Weekly Actions | 27 | 0 | 26 | 1 | 0 | 0 | 0 | 0 |
| Build FIE Window 1D Optimal Waiver | 27 | 0 | 26 | 1 | 0 | 0 | 0 | 0 |
| Build FIE Window 2A Trench Evidence | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture Daily FIE Availability Evidence | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE M10 Prospective Research Evidence | 30 | 1 | 24 | 0 | 0 | 1 | 4 | 5 |
| Capture Immutable FIE Sleeper Weekly Benchmark | 22 | 19 | 3 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE PR2 Weekly Lineup Evidence | 32 | 0 | 32 | 0 | 0 | 0 | 0 | 0 |
| Capture Daily FIE Sleeper Season Projections / ADP | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE Sunday M10 / Sleeper Paired Checkpoint | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 2 |
| Capture FIE Waiver Evidence | 17 | 12 | 2 | 0 | 0 | 0 | 3 | 3 |
| Capture FIE Pregame Weather Evidence | 21 | 21 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE Weekly Research Preparation | 23 | 0 | 0 | 23 | 0 | 0 | 0 | 0 |
| FIE Component Forecast and Weekly Evaluation | 9 | 3 | 6 | 0 | 0 | 0 | 0 | 0 |
| Evaluate FIE PR2 Weekly Lineup Capture | 5 | 0 | 5 | 0 | 0 | 0 | 0 | 0 |
| Evaluate FIE Prospective Three-Week Waiver Evidence | 5 | 0 | 0 | 5 | 0 | 0 | 0 | 0 |

## Runs worth investigating

Expected no-ops are excluded from this table.

| Time | Workflow | State | Reason | Run |
|---|---|---|---|---|
| 2026-12-09T07:42:47Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#48254317440](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48254317440) |
| 2026-12-09T07:41:05Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#48254074157](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48254074157) |
| 2026-12-08T22:24:17Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#48175993606](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48175993606) |
| 2026-12-08T05:40:45Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47996135528](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47996135528) |
| 2026-12-07T16:59:37Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47873231703](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47873231703) |
| 2026-12-06T23:22:21Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47715817809](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47715817809) |
| 2026-12-06T19:34:24Z | Capture FIE Sunday M10 / Sleeper Paired Checkpoint | MISSED | CHECKPOINT_MISSED | [#47692276091](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47692276091) |
| 2026-12-06T14:25:21Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47660742946](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47660742946) |
| 2026-12-06T03:59:10Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47605932408](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47605932408) |
| 2026-12-05T23:15:07Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47581397296](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47581397296) |
| 2026-12-05T16:26:19Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#47542024344](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47542024344) |
| 2026-12-05T14:22:00Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47530116735](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47530116735) |
| 2026-12-05T04:22:07Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47478271889](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47478271889) |
| 2026-12-04T19:43:22Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47411242939](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47411242939) |
| 2026-12-04T09:09:27Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47303883617](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47303883617) |
| 2026-12-03T17:19:56Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#47161140027](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47161140027) |
| 2026-12-03T13:25:29Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#47115545553](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47115545553) |
| 2026-12-02T09:01:25Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#46846837580](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46846837580) |
| 2026-12-01T07:42:54Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#46600629381](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46600629381) |
| 2026-11-30T16:55:11Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#46467379898](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46467379898) |
| 2026-11-29T19:36:48Z | Capture FIE Sunday M10 / Sleeper Paired Checkpoint | MISSED | CHECKPOINT_MISSED | [#46301876872](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46301876872) |
| 2026-11-28T00:32:10Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#46088401620](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46088401620) |
| 2026-11-27T18:43:40Z | Capture FIE M10 Prospective Research Evidence | MISSED | MISSED_CAPTURE_COMMITTED | [#46051598444](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46051598444) |
| 2026-11-27T07:14:17Z | Capture FIE M10 Prospective Research Evidence | INFRASTRUCTURE | JOB_FAILURE | [#45957073181](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45957073181) |
| 2026-11-26T21:23:26Z | Capture FIE M10 Prospective Research Evidence | INFRASTRUCTURE | JOB_FAILURE | [#45897803678](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45897803678) |
| 2026-11-26T11:58:59Z | Capture FIE M10 Prospective Research Evidence | INFRASTRUCTURE | JOB_FAILURE | [#45815411392](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45815411392) |
| 2026-11-26T01:39:42Z | Capture FIE M10 Prospective Research Evidence | INFRASTRUCTURE | JOB_FAILURE | [#45737247971](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45737247971) |

## Known gaps

PARTIAL by design: every reason is declared in `known_gap_reasons` in the monitor config. Counted here, not under investigate. A new reason code moves a run back to the table above.

| Workflow | Known-gap runs | Declared reasons |
|---|---:|---|
| Build FIE Window 1C Weekly Actions | 1 | OPERATIONAL_READINESS_PARTIAL |
| Build FIE Window 1D Optimal Waiver | 1 | OPERATIONAL_READINESS_PARTIAL |
| Capture FIE Weekly Research Preparation | 23 | OPERATIONAL_READINESS_PARTIAL |
| Evaluate FIE Prospective Three-Week Waiver Evidence | 5 | OPERATIONAL_READINESS_PARTIAL |

## Expected no-ops

| Time | Workflow | Reason | Run |
|---|---|---|---|
| 2026-12-09T22:44:39Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#48423435743](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48423435743) |
| 2026-12-09T20:57:09Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#48403513876](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48403513876) |
| 2026-12-09T20:09:04Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#48394270562](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48394270562) |
| 2026-12-09T11:58:43Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#48296831131](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48296831131) |
| 2026-12-09T08:41:26Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#48263247295](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48263247295) |
| 2026-12-09T08:37:37Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#48262628679](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48262628679) |
| 2026-12-09T05:44:02Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#48238255331](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48238255331) |
| 2026-12-09T03:22:28Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#48220382427](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48220382427) |
| 2026-12-09T02:53:54Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#48216702026](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48216702026) |
| 2026-12-08T23:50:07Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#48190440202](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48190440202) |
| 2026-12-08T23:46:59Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#48189954881](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48189954881) |
| 2026-12-08T19:03:02Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#48137435545](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48137435545) |
| 2026-12-08T18:23:39Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#48129646762](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48129646762) |
| 2026-12-08T17:48:38Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#48122714968](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48122714968) |
| 2026-12-08T06:33:15Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#48003175342](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48003175342) |
| 2026-12-08T06:29:34Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#48002661709](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/48002661709) |
| 2026-12-08T04:22:58Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47986113125](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47986113125) |
| 2026-12-08T04:01:51Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47983356297](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47983356297) |
| 2026-12-07T18:01:18Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47885678058](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47885678058) |
| 2026-12-07T17:57:18Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47884895188](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47884895188) |
| 2026-12-07T13:23:12Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47829981525](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47829981525) |
| 2026-12-07T12:49:18Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47824014142](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47824014142) |
| 2026-12-07T02:32:14Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47736271104](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47736271104) |
| 2026-12-07T02:18:59Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47734764995](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47734764995) |
| 2026-12-07T00:15:17Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47721154150](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47721154150) |
| 2026-12-07T00:11:27Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47720727336](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47720727336) |
| 2026-12-06T21:35:32Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47704845124](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47704845124) |
| 2026-12-06T20:29:53Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47697984158](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47697984158) |
| 2026-12-06T19:58:52Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47694718482](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47694718482) |
| 2026-12-06T15:25:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47666815193](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47666815193) |
| 2026-12-06T15:21:50Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47666453962](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47666453962) |
| 2026-12-06T11:52:57Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47646162551](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47646162551) |
| 2026-12-06T11:29:59Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47644115641](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47644115641) |
| 2026-12-06T04:59:59Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47610874814](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47610874814) |
| 2026-12-06T04:56:28Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47610624078](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47610624078) |
| 2026-12-06T02:20:23Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47597702536](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47597702536) |
| 2026-12-06T02:07:23Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47596564173](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47596564173) |
| 2026-12-06T00:15:07Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47586743608](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47586743608) |
| 2026-12-06T00:12:10Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47586485173](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47586485173) |
| 2026-12-05T20:29:04Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47565658376](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47565658376) |
| 2026-12-05T19:59:32Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47562727271](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47562727271) |
| 2026-12-05T15:09:08Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47534517900](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47534517900) |
| 2026-12-05T15:05:38Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47534185934](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47534185934) |
| 2026-12-05T11:56:29Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47517013843](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47517013843) |
| 2026-12-05T11:36:11Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47515308572](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47515308572) |
| 2026-12-05T05:13:06Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47482679958](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47482679958) |
| 2026-12-05T05:09:14Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47482338923](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47482338923) |
| 2026-12-05T02:54:13Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47470218178](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47470218178) |
| 2026-12-05T02:47:30Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47469593964](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47469593964) |
| 2026-12-04T20:49:32Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47422493416](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47422493416) |
| 2026-12-04T20:43:46Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47421527574](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47421527574) |
| 2026-12-04T20:39:35Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47420822307](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47420822307) |
| 2026-12-04T20:27:04Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47418704298](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47418704298) |
| 2026-12-04T16:02:55Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#47371559349](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47371559349) |
| 2026-12-04T10:36:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47317494056](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47317494056) |
| 2026-12-04T10:33:18Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47317011782](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47317011782) |
| 2026-12-04T09:40:02Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47308649109](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47308649109) |
| 2026-12-04T09:31:43Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#47307356689](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47307356689) |
| 2026-12-04T01:25:58Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#47243424689](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47243424689) |
| 2026-12-03T20:16:43Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#47194212008](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47194212008) |
| 2026-12-03T17:17:19Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#47160642876](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47160642876) |
| 2026-12-03T14:16:00Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#47124705826](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47124705826) |
| 2026-12-03T14:12:16Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#47123998773](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47123998773) |
| 2026-12-03T09:25:31Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#47075881793](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/47075881793) |
| 2026-12-02T18:27:13Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#46940262164](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46940262164) |
| 2026-12-02T15:07:11Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46910683979](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46910683979) |
| 2026-12-02T14:37:31Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#46904762030](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46904762030) |
| 2026-12-02T12:57:01Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46886297468](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46886297468) |
| 2026-12-02T10:02:14Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46857051295](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46857051295) |
| 2026-12-02T09:58:32Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#46856417464](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46856417464) |
| 2026-12-02T03:32:55Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#46803361082](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46803361082) |
| 2026-12-01T16:04:17Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46686718479](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46686718479) |
| 2026-12-01T14:52:38Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46672440296](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46672440296) |
| 2026-12-01T09:06:06Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46613148459](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46613148459) |
| 2026-12-01T09:02:27Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#46612555411](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46612555411) |
| 2026-11-30T22:33:27Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46528268802](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46528268802) |
| 2026-11-30T22:04:20Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46523291079](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46523291079) |
| 2026-11-30T17:35:10Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46474946168](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46474946168) |
| 2026-11-30T17:32:11Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#46474401039](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46474401039) |
| 2026-11-30T08:34:17Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46382836003](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46382836003) |
| 2026-11-30T06:49:28Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46369105715](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46369105715) |
| 2026-11-30T05:42:43Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46361413538](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46361413538) |
| 2026-11-30T05:37:11Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46360795540](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46360795540) |
| 2026-11-30T00:32:26Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46329506370](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46329506370) |
| 2026-11-30T00:26:37Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46328919427](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46328919427) |
| 2026-11-30T00:13:38Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46327616192](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46327616192) |
| 2026-11-29T23:46:32Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46325123345](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46325123345) |
| 2026-11-29T21:31:44Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46312637955](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46312637955) |
| 2026-11-29T17:50:16Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46291814795](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46291814795) |
| 2026-11-29T17:28:18Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46289765555](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46289765555) |
| 2026-11-29T15:41:19Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46279810846](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46279810846) |
| 2026-11-29T15:35:15Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46279252363](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46279252363) |
| 2026-11-29T07:25:51Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46237961830](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46237961830) |
| 2026-11-29T06:08:18Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46232133529](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46232133529) |
| 2026-11-29T05:11:55Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46228084400](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46228084400) |
| 2026-11-29T05:05:54Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46227644950](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46227644950) |
| 2026-11-28T23:41:31Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46202809498](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46202809498) |
| 2026-11-28T23:40:08Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46202697776](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46202697776) |
| 2026-11-28T23:36:00Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46202378350](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46202378350) |
| 2026-11-28T23:26:21Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46201600328](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46201600328) |
| 2026-11-28T17:31:49Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46170961315](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46170961315) |
| 2026-11-28T15:12:23Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46158627092](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46158627092) |
| 2026-11-28T15:11:53Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46158583067](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46158583067) |
| 2026-11-28T15:07:03Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46158149545](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46158149545) |
| 2026-11-28T07:47:20Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46122802262](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46122802262) |
| 2026-11-28T03:07:57Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#46101367094](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46101367094) |
| 2026-11-28T01:27:00Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46093164271](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46093164271) |
| 2026-11-28T01:23:08Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#46092836400](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46092836400) |
| 2026-11-27T23:26:45Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#46082531411](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46082531411) |
| 2026-11-27T17:30:56Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#46042439319](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46042439319) |
| 2026-11-27T16:07:54Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#46030956428](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46030956428) |
| 2026-11-27T16:01:30Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#46030018709](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/46030018709) |
| 2026-11-27T12:18:13Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#45997500395](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45997500395) |
| 2026-11-27T01:46:30Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#45924483488](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45924483488) |
| 2026-11-27T01:43:01Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#45924152269](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45924152269) |
| 2026-11-27T01:39:57Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#45923850480](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45923850480) |
| 2026-11-26T19:47:47Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#45886288273](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45886288273) |
| 2026-11-26T17:53:12Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#45871458987](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45871458987) |
| 2026-11-26T16:53:27Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#45862879965](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45862879965) |
| 2026-11-26T16:32:42Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#45859742880](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45859742880) |
| 2026-11-26T16:26:20Z | Build FIE Window 1C Weekly Actions | PIPELINE_OUTSIDE_TUESDAY_WEDNESDAY | [#45858765230](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45858765230) |
| 2026-11-26T08:51:25Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#45786710659](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45786710659) |
| 2026-11-26T03:33:55Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#45749725870](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45749725870) |
| 2026-11-26T02:24:46Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#45742236985](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/45742236985) |

A successful GitHub conclusion is not counted as usable unless the producer emitted a valid usability summary. Legacy successes without that proof are BLOCKED, not silently promoted.
