# FIE automatic workflow usability — rolling 14 days

Generated: `2027-01-02T16:12:29.872398+00:00`

Runs: **393**; usable: **80**; investigate: **63**; known gaps: **37**.

| State | Runs | Meaning |
|---|---:|---|
| USABLE | 80 | The invocation produced or verified a current, contract-valid result for its purpose. |
| NO_OP | 213 | Nothing was due, the immutable result already existed, or policy correctly skipped the invocation. |
| PARTIAL | 37 | Some intended evidence is usable, but declared source or portfolio coverage is incomplete. |
| BLOCKED | 2 | The workflow completed technically but did not prove a usable result for its intended purpose. |
| MISSED | 2 | A time-bound evidence opportunity passed without a valid prospective capture. |
| INFRASTRUCTURE | 59 | The workflow did not complete successfully because of a technical, runner, validation, or delivery failure. |

## Workflows

| Workflow | Runs | Usable | No-op | Partial | Blocked | Missed | Infrastructure | Investigate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Refresh FIE Current Season | 41 | 0 | 0 | 0 | 0 | 0 | 41 | 41 |
| Build FIE Window 1C Weekly Actions | 42 | 0 | 42 | 0 | 0 | 0 | 0 | 0 |
| Build FIE Window 1D Optimal Waiver | 42 | 0 | 42 | 0 | 0 | 0 | 0 | 0 |
| Build FIE Window 2A Trench Evidence | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture Daily FIE Availability Evidence | 14 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE M10 Prospective Research Evidence | 46 | 2 | 44 | 0 | 0 | 0 | 0 | 0 |
| Capture Immutable FIE Sleeper Weekly Benchmark | 33 | 23 | 10 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE PR2 Weekly Lineup Evidence | 47 | 0 | 46 | 0 | 0 | 0 | 1 | 1 |
| Capture Daily FIE Sleeper Season Projections / ADP | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE Sunday M10 / Sleeper Paired Checkpoint | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 2 |
| Capture FIE Waiver Evidence | 28 | 8 | 4 | 0 | 0 | 0 | 16 | 16 |
| Capture FIE Pregame Weather Evidence | 29 | 29 | 0 | 0 | 0 | 0 | 0 | 0 |
| Capture FIE Weekly Research Preparation | 28 | 0 | 0 | 28 | 0 | 0 | 0 | 0 |
| FIE Component Forecast and Weekly Evaluation | 24 | 2 | 19 | 0 | 2 | 0 | 1 | 3 |
| Evaluate FIE PR2 Weekly Lineup Capture | 6 | 0 | 6 | 0 | 0 | 0 | 0 | 0 |
| Evaluate FIE Prospective Three-Week Waiver Evidence | 9 | 0 | 0 | 9 | 0 | 0 | 0 | 0 |

## Runs worth investigating

Expected no-ops are excluded from this table.

| Time | Workflow | State | Reason | Run |
|---|---|---|---|---|
| 2027-01-02T12:18:32Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53296322962](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53296322962) |
| 2027-01-02T10:35:04Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#53285404874](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53285404874) |
| 2027-01-02T03:30:59Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53242390513](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53242390513) |
| 2027-01-01T22:46:31Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53211530443](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53211530443) |
| 2027-01-01T13:43:07Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53146735621](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53146735621) |
| 2027-01-01T03:48:37Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53084411235](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53084411235) |
| 2026-12-31T22:39:42Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#53049878358](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53049878358) |
| 2026-12-31T18:50:34Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#53020183386](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53020183386) |
| 2026-12-31T13:06:36Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52970014650](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52970014650) |
| 2026-12-31T11:08:16Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52953635059](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52953635059) |
| 2026-12-31T03:41:51Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52895729956](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52895729956) |
| 2026-12-30T22:46:18Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52855856632](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52855856632) |
| 2026-12-30T18:29:37Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52813371600](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52813371600) |
| 2026-12-30T13:05:21Z | FIE Component Forecast and Weekly Evaluation | BLOCKED | COMPONENT_FORECAST_NOT_ISSUED, WAITING_FOR_COMPLETED_PRIOR_WEEK_OR_OUTSIDE_SUPPORTED_WINDOW | [#52755988859](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52755988859) |
| 2026-12-30T12:50:48Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52753627220](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52753627220) |
| 2026-12-30T10:51:37Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52734643046](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52734643046) |
| 2026-12-30T03:31:23Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52671614032](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52671614032) |
| 2026-12-30T00:45:31Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52648564392](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52648564392) |
| 2026-12-29T23:53:37Z | FIE Component Forecast and Weekly Evaluation | BLOCKED | COMPONENT_FORECAST_NOT_ISSUED, WAITING_FOR_COMPLETED_PRIOR_WEEK_OR_OUTSIDE_SUPPORTED_WINDOW | [#52640745088](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52640745088) |
| 2026-12-29T22:42:36Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52629821360](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52629821360) |
| 2026-12-29T15:49:12Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52556493693](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52556493693) |
| 2026-12-29T13:31:28Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52531319884](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52531319884) |
| 2026-12-29T04:39:32Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52450363674](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52450363674) |
| 2026-12-29T01:05:32Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52422238092](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52422238092) |
| 2026-12-28T17:55:07Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52352366751](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52352366751) |
| 2026-12-28T14:17:00Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52313301321](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52313301321) |
| 2026-12-28T02:51:37Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52212553881](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52212553881) |
| 2026-12-27T21:26:35Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52173948966](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52173948966) |
| 2026-12-27T17:33:30Z | Capture FIE Sunday M10 / Sleeper Paired Checkpoint | MISSED | CHECKPOINT_MISSED | [#52145767855](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52145767855) |
| 2026-12-27T14:39:36Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#52124203383](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52124203383) |
| 2026-12-27T11:47:37Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52103844740](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52103844740) |
| 2026-12-27T02:34:01Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52045061978](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52045061978) |
| 2026-12-26T20:53:36Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#52007175566](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52007175566) |
| 2026-12-26T14:15:39Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#51959763090](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51959763090) |
| 2026-12-26T11:40:50Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51942533267](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51942533267) |
| 2026-12-26T02:59:48Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51887346363](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51887346363) |
| 2026-12-25T21:56:48Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51853859555](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51853859555) |
| 2026-12-25T14:52:00Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#51802620192](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51802620192) |
| 2026-12-25T12:13:36Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51783274750](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51783274750) |
| 2026-12-25T03:06:33Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51714358840](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51714358840) |
| 2026-12-24T21:58:58Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51674312905](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51674312905) |
| 2026-12-24T20:40:47Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#51663408828](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51663408828) |
| 2026-12-24T18:43:46Z | Capture FIE PR2 Weekly Lineup Evidence | INFRASTRUCTURE | JOB_FAILURE | [#51646268264](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51646268264) |
| 2026-12-24T14:53:12Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#51608905116](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51608905116) |
| 2026-12-24T12:27:36Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51584909578](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51584909578) |
| 2026-12-24T03:14:37Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51498597288](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51498597288) |
| 2026-12-23T21:55:49Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51447368544](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51447368544) |
| 2026-12-23T12:18:39Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51330397699](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51330397699) |
| 2026-12-23T03:19:31Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51236512089](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51236512089) |
| 2026-12-22T23:29:39Z | FIE Component Forecast and Weekly Evaluation | INFRASTRUCTURE | JOB_FAILURE | [#51198046894](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51198046894) |
| 2026-12-22T21:57:38Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51180363092](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51180363092) |
| 2026-12-22T15:02:45Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#51090103764](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51090103764) |
| 2026-12-22T12:41:51Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#51060147014](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51060147014) |
| 2026-12-21T23:34:19Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50926365450](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50926365450) |
| 2026-12-21T16:56:35Z | Capture FIE Waiver Evidence | INFRASTRUCTURE | JOB_CANCELLED | [#50851861817](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50851861817) |
| 2026-12-21T12:58:30Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50805797692](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50805797692) |
| 2026-12-21T02:04:28Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50711682486](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50711682486) |
| 2026-12-20T20:34:18Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50676587823](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50676587823) |
| 2026-12-20T16:24:39Z | Capture FIE Sunday M10 / Sleeper Paired Checkpoint | MISSED | CHECKPOINT_MISSED | [#50649980801](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50649980801) |
| 2026-12-20T16:09:01Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50648288386](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50648288386) |
| 2026-12-20T10:50:03Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50615498941](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50615498941) |
| 2026-12-20T01:55:29Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50567496879](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50567496879) |
| 2026-12-19T20:15:52Z | Refresh FIE Current Season | INFRASTRUCTURE | JOB_FAILURE | [#50534673927](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50534673927) |

## Known gaps

PARTIAL by design: every reason is declared in `known_gap_reasons` in the monitor config. Counted here, not under investigate. A new reason code moves a run back to the table above.

| Workflow | Known-gap runs | Declared reasons |
|---|---:|---|
| Build FIE Window 1C Weekly Actions | 0 | OPERATIONAL_READINESS_PARTIAL |
| Build FIE Window 1D Optimal Waiver | 0 | OPERATIONAL_READINESS_PARTIAL |
| Capture FIE Weekly Research Preparation | 28 | OPERATIONAL_READINESS_PARTIAL |
| Evaluate FIE Prospective Three-Week Waiver Evidence | 9 | OPERATIONAL_READINESS_PARTIAL |

## Expected no-ops

| Time | Workflow | Reason | Run |
|---|---|---|---|
| 2027-01-02T15:42:42Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53319272623](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53319272623) |
| 2027-01-02T13:39:53Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53305155967](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53305155967) |
| 2027-01-02T13:35:50Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53304729541](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53304729541) |
| 2027-01-02T13:32:32Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53304359132](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53304359132) |
| 2027-01-02T13:09:10Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53301797036](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53301797036) |
| 2027-01-02T12:33:07Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53297931888](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53297931888) |
| 2027-01-02T06:58:19Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53263220189](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53263220189) |
| 2027-01-02T05:58:11Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53257137532](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53257137532) |
| 2027-01-02T05:16:02Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53253004911](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53253004911) |
| 2027-01-02T05:11:08Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53252497452](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53252497452) |
| 2027-01-02T05:06:03Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53251973508](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53251973508) |
| 2027-01-02T03:37:17Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53243052777](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53243052777) |
| 2027-01-02T00:47:40Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#53225138189](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53225138189) |
| 2027-01-02T00:07:39Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53220711228](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53220711228) |
| 2027-01-02T00:03:56Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53220302616](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53220302616) |
| 2027-01-01T23:57:39Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53219589385](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53219589385) |
| 2027-01-01T23:31:04Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53216648635](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53216648635) |
| 2027-01-01T21:46:36Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53204488379](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53204488379) |
| 2027-01-01T21:36:12Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53203273556](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53203273556) |
| 2027-01-01T21:13:36Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53200560357](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53200560357) |
| 2027-01-01T17:18:58Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53172147494](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53172147494) |
| 2027-01-01T16:53:01Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53168980060](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53168980060) |
| 2027-01-01T15:53:19Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#53161768012](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53161768012) |
| 2027-01-01T14:57:12Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53155132781](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53155132781) |
| 2027-01-01T14:53:06Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53154680016](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53154680016) |
| 2027-01-01T14:37:10Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53152883262](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53152883262) |
| 2027-01-01T13:53:04Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53147838576](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53147838576) |
| 2027-01-01T07:31:07Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53107255903](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53107255903) |
| 2027-01-01T06:42:21Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53102148918](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53102148918) |
| 2027-01-01T05:41:19Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53095890493](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53095890493) |
| 2027-01-01T04:42:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53089916249](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53089916249) |
| 2027-01-01T04:39:16Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53089615180](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53089615180) |
| 2027-01-01T03:56:08Z | FIE Component Forecast and Weekly Evaluation | OUTSIDE_WINDOW_OR_CALENDAR | [#53085162267](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53085162267) |
| 2027-01-01T03:50:34Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#53084615968](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53084615968) |
| 2027-01-01T00:44:43Z | Capture FIE Waiver Evidence | POLICY_NOT_DUE | [#53064206317](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53064206317) |
| 2026-12-31T23:36:21Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53056400710](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53056400710) |
| 2026-12-31T23:33:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#53056053747](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53056053747) |
| 2026-12-31T23:29:33Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#53055611151](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53055611151) |
| 2026-12-31T21:13:46Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#53039295046](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53039295046) |
| 2026-12-31T17:11:01Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#53005936062](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53005936062) |
| 2026-12-31T16:42:19Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#53001735069](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/53001735069) |
| 2026-12-31T15:43:34Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#52992968428](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52992968428) |
| 2026-12-31T14:12:48Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52979518887](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52979518887) |
| 2026-12-31T14:09:48Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52979069236](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52979069236) |
| 2026-12-31T07:13:26Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#52921708470](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52921708470) |
| 2026-12-31T06:19:14Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52914874470](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52914874470) |
| 2026-12-31T05:26:34Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52908529454](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52908529454) |
| 2026-12-31T04:44:29Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52903447168](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52903447168) |
| 2026-12-31T04:40:46Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52903005565](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52903005565) |
| 2026-12-31T01:53:39Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#52882082922](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52882082922) |
| 2026-12-31T00:00:31Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52866689292](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52866689292) |
| 2026-12-30T23:57:27Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52866269290](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52866269290) |
| 2026-12-30T23:37:38Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52863482167](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52863482167) |
| 2026-12-30T21:05:48Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52839859354](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52839859354) |
| 2026-12-30T20:24:37Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#52833112782](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52833112782) |
| 2026-12-30T19:53:26Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#52827839954](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52827839954) |
| 2026-12-30T16:59:18Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52797332848](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52797332848) |
| 2026-12-30T15:33:02Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#52781762863](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52781762863) |
| 2026-12-30T14:38:12Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52771856748](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52771856748) |
| 2026-12-30T14:33:53Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52771091734](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52771091734) |
| 2026-12-30T13:48:19Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52763198739](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52763198739) |
| 2026-12-30T07:15:42Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#52701437137](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52701437137) |
| 2026-12-30T06:23:50Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52694269975](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52694269975) |
| 2026-12-30T05:24:46Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52686500569](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52686500569) |
| 2026-12-30T05:19:15Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52685772533](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52685772533) |
| 2026-12-30T05:15:46Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52685304329](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52685304329) |
| 2026-12-30T03:41:40Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE_UNTIL_RECAPTURE | [#52673007028](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52673007028) |
| 2026-12-29T23:47:01Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52639755091](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52639755091) |
| 2026-12-29T23:43:13Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52639178545](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52639178545) |
| 2026-12-29T23:37:03Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52638274629](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52638274629) |
| 2026-12-29T23:12:17Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52634445006](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52634445006) |
| 2026-12-29T22:50:09Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#52630998195](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52630998195) |
| 2026-12-29T20:27:45Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#52607096545](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52607096545) |
| 2026-12-29T17:15:04Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52572547344](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52572547344) |
| 2026-12-29T16:58:46Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52569489848](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52569489848) |
| 2026-12-29T14:45:13Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52544523312](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52544523312) |
| 2026-12-29T14:41:12Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52543794895](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52543794895) |
| 2026-12-29T07:39:29Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#52474628443](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52474628443) |
| 2026-12-29T07:05:02Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52469689129](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52469689129) |
| 2026-12-29T06:17:51Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52463167775](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52463167775) |
| 2026-12-29T02:08:49Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52430746261](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52430746261) |
| 2026-12-29T02:04:57Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52430231476](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52430231476) |
| 2026-12-28T22:26:57Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52398989384](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52398989384) |
| 2026-12-28T22:05:01Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52395361295](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52395361295) |
| 2026-12-28T15:19:19Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52324479104](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52324479104) |
| 2026-12-28T15:15:39Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52323815353](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52323815353) |
| 2026-12-28T11:28:17Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52285469069](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52285469069) |
| 2026-12-28T10:56:48Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52280385227](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52280385227) |
| 2026-12-28T03:59:40Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52220824290](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52220824290) |
| 2026-12-28T03:56:32Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52220481069](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52220481069) |
| 2026-12-28T01:04:14Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52199477628](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52199477628) |
| 2026-12-28T00:42:00Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52196791753](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52196791753) |
| 2026-12-27T23:18:21Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52187043815](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52187043815) |
| 2026-12-27T23:14:44Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52186624853](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52186624853) |
| 2026-12-27T19:45:51Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52161877616](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52161877616) |
| 2026-12-27T19:27:50Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52159719369](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52159719369) |
| 2026-12-27T18:40:22Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52153958915](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52153958915) |
| 2026-12-27T13:14:54Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52114019500](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52114019500) |
| 2026-12-27T12:48:12Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52110866574](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52110866574) |
| 2026-12-27T12:45:26Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52110544486](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52110544486) |
| 2026-12-27T12:41:37Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52110102585](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52110102585) |
| 2026-12-27T05:43:29Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52064376613](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52064376613) |
| 2026-12-27T04:45:48Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52058580963](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52058580963) |
| 2026-12-27T03:37:52Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52051687864](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52051687864) |
| 2026-12-27T03:33:56Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52051278360](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52051278360) |
| 2026-12-26T21:58:08Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#52014658257](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52014658257) |
| 2026-12-26T21:54:10Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#52014220400](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52014220400) |
| 2026-12-26T21:48:43Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#52013599313](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52013599313) |
| 2026-12-26T21:29:15Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#52011342847](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/52011342847) |
| 2026-12-26T17:39:45Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51983986627](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51983986627) |
| 2026-12-26T17:27:04Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51982476304](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51982476304) |
| 2026-12-26T13:24:45Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51954031846](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51954031846) |
| 2026-12-26T13:21:55Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51953714824](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51953714824) |
| 2026-12-26T09:57:00Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51931295736](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51931295736) |
| 2026-12-26T09:29:59Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51928414116](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51928414116) |
| 2026-12-26T04:46:00Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51898614138](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51898614138) |
| 2026-12-26T04:42:28Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51898251146](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51898251146) |
| 2026-12-26T01:10:14Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51875566170](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51875566170) |
| 2026-12-26T00:57:25Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51874138619](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51874138619) |
| 2026-12-25T22:50:32Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51860011950](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51860011950) |
| 2026-12-25T22:47:24Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51859663911](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51859663911) |
| 2026-12-25T18:42:32Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51830999561](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51830999561) |
| 2026-12-25T18:26:42Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51829068086](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51829068086) |
| 2026-12-25T13:16:01Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51790900096](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51790900096) |
| 2026-12-25T13:13:13Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51790551482](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51790551482) |
| 2026-12-25T10:29:59Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51770734898](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51770734898) |
| 2026-12-25T09:57:47Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51766702556](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51766702556) |
| 2026-12-25T04:19:52Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51723526250](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51723526250) |
| 2026-12-25T04:16:40Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51723136499](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51723136499) |
| 2026-12-25T01:19:28Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51700721774](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51700721774) |
| 2026-12-25T01:07:08Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51699109066](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51699109066) |
| 2026-12-24T22:50:42Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51681379999](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51681379999) |
| 2026-12-24T22:47:54Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51681007835](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51681007835) |
| 2026-12-24T18:24:58Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51643386249](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51643386249) |
| 2026-12-24T15:53:30Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#51619077718](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51619077718) |
| 2026-12-24T15:05:56Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#51611053961](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51611053961) |
| 2026-12-24T13:50:35Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51598430544](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51598430544) |
| 2026-12-24T13:47:08Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51597872456](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51597872456) |
| 2026-12-24T10:21:16Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51564532031](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51564532031) |
| 2026-12-24T06:42:33Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51529003286](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51529003286) |
| 2026-12-24T06:38:57Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#51528454700](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51528454700) |
| 2026-12-24T04:25:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51508883658](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51508883658) |
| 2026-12-24T04:22:40Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51508496983](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51508496983) |
| 2026-12-24T01:47:05Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#51485511977](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51485511977) |
| 2026-12-24T01:28:03Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51482625750](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51482625750) |
| 2026-12-24T01:13:12Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51480313447](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51480313447) |
| 2026-12-23T23:40:20Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51465610994](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51465610994) |
| 2026-12-23T23:37:48Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51465200381](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51465200381) |
| 2026-12-23T23:29:49Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51463873919](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51463873919) |
| 2026-12-23T19:40:52Z | FIE Component Forecast and Weekly Evaluation | ALREADY_DONE | [#51421533012](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51421533012) |
| 2026-12-23T18:58:41Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51413014675](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51413014675) |
| 2026-12-23T18:46:06Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51410521395](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51410521395) |
| 2026-12-23T15:11:16Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#51365276641](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51365276641) |
| 2026-12-23T14:19:54Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51354386949](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51354386949) |
| 2026-12-23T13:32:49Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51344809463](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51344809463) |
| 2026-12-23T13:29:18Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51344085446](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51344085446) |
| 2026-12-23T09:57:46Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51303610173](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51303610173) |
| 2026-12-23T09:39:22Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51300129090](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51300129090) |
| 2026-12-23T06:31:45Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51266668139](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51266668139) |
| 2026-12-23T04:18:19Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51245662377](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51245662377) |
| 2026-12-23T04:14:54Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51245121678](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51245121678) |
| 2026-12-23T01:23:15Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51217842280](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51217842280) |
| 2026-12-23T01:05:55Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51214909384](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51214909384) |
| 2026-12-22T23:44:51Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51200763929](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51200763929) |
| 2026-12-22T23:40:43Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51200054571](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51200054571) |
| 2026-12-22T23:32:06Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51198504585](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51198504585) |
| 2026-12-22T22:25:58Z | Evaluate FIE PR2 Weekly Lineup Capture | NO_IMMUTABLE_CAPTURE | [#51186080350](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51186080350) |
| 2026-12-22T20:42:23Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51164872984](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51164872984) |
| 2026-12-22T19:18:39Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51147133233](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51147133233) |
| 2026-12-22T14:36:48Z | Capture Immutable FIE Sleeper Weekly Benchmark | NO_REPOSITORY_CHANGE | [#51084296035](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51084296035) |
| 2026-12-22T13:57:45Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#51075685892](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51075685892) |
| 2026-12-22T13:53:43Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#51074844823](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51074844823) |
| 2026-12-22T13:38:43Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#51071696557](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51071696557) |
| 2026-12-22T10:11:52Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#51030887883](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/51030887883) |
| 2026-12-22T05:52:31Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50984905100](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50984905100) |
| 2026-12-22T00:35:40Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50936521315](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50936521315) |
| 2026-12-22T00:34:02Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50936251334](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50936251334) |
| 2026-12-22T00:32:25Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50935982492](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50935982492) |
| 2026-12-21T22:24:56Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50913971433](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50913971433) |
| 2026-12-21T15:17:56Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50832139818](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50832139818) |
| 2026-12-21T14:29:58Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50822674682](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50822674682) |
| 2026-12-21T14:13:56Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50819569448](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50819569448) |
| 2026-12-21T14:09:48Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50818753525](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50818753525) |
| 2026-12-21T05:38:54Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50736825101](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50736825101) |
| 2026-12-21T04:30:51Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50728606434](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50728606434) |
| 2026-12-21T03:19:17Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50720330014](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50720330014) |
| 2026-12-21T03:14:31Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50719753627](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50719753627) |
| 2026-12-20T21:39:19Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50683461938](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50683461938) |
| 2026-12-20T21:35:48Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50683105976](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50683105976) |
| 2026-12-20T21:34:51Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50683002470](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50683002470) |
| 2026-12-20T21:11:53Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50680546270](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50680546270) |
| 2026-12-20T18:06:00Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50660819050](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50660819050) |
| 2026-12-20T17:24:05Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50656338660](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50656338660) |
| 2026-12-20T17:22:23Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50656166038](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50656166038) |
| 2026-12-20T17:18:26Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50655728685](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50655728685) |
| 2026-12-20T16:57:45Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50653511516](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50653511516) |
| 2026-12-20T12:14:42Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50623730877](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50623730877) |
| 2026-12-20T11:52:25Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50621518004](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50621518004) |
| 2026-12-20T11:47:59Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50621094337](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50621094337) |
| 2026-12-20T11:45:13Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50620825997](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50620825997) |
| 2026-12-20T04:58:26Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50583446193](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50583446193) |
| 2026-12-20T03:59:12Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50578358451](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50578358451) |
| 2026-12-20T03:16:07Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50574669898](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50574669898) |
| 2026-12-20T03:12:38Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50574353336](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50574353336) |
| 2026-12-19T23:48:16Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50555696216](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50555696216) |
| 2026-12-19T21:17:06Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50540811154](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50540811154) |
| 2026-12-19T21:14:27Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50540538882](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50540538882) |
| 2026-12-19T21:09:42Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50540059446](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50540059446) |
| 2026-12-19T20:57:28Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50538818552](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50538818552) |
| 2026-12-19T17:38:12Z | Build FIE Window 1D Optimal Waiver | PIPELINE_UPSTREAM_NOT_DUE | [#50518424177](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50518424177) |
| 2026-12-19T17:35:06Z | Build FIE Window 1C Weekly Actions | CALENDAR_POLICY_SKIPPED_PRODUCER | [#50518105366](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50518105366) |
| 2026-12-19T17:03:39Z | Capture FIE PR2 Weekly Lineup Evidence | OUTSIDE_CHECKPOINT_WINDOW | [#50514784114](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50514784114) |
| 2026-12-19T16:39:00Z | Capture FIE M10 Prospective Research Evidence | NO_REPOSITORY_CHANGE | [#50512252296](https://github.com/constantinrube-hub/Fantasy-Intelligence/actions/runs/50512252296) |

A successful GitHub conclusion is not counted as usable unless the producer emitted a valid usability summary. Legacy successes without that proof are BLOCKED, not silently promoted.
