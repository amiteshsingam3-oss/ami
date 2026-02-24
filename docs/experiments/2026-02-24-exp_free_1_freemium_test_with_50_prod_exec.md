> 🧠 
> ## TL;DR
> We are giving 5000 new cloud users a free cloud plan with `50` monthly production executions to measure their product adoption.
> The main goal is to inform decisions for [Untitled](https://www.notion.so/2f05b6e0c94f805cbd1efdbc4f538cc4) 
> ### Experiment series
> Part of [(Exp Series) Estimate free cloud plan product adoption ](https://www.notion.so/2e35b6e0c94f805a8bd4c4a19e75dc1c)
> ### Results 
> - Actual:
> - Learning; 
> 


# 🎯 Experiment
> ⌛ We need to launch this asap to inform [Untitled](https://www.notion.so/2f05b6e0c94f805cbd1efdbc4f538cc4) decisions 
## Context 
We don’t know what users will do when give a free hosted n8n instance. 
For now, we’ve assumed user would behave the same way as new self-hosted users.
This matters to make decision on the Free plan specs, especially: 
- # production executions 
- # AI credits
- inactivity clean-up policy 
## Hypothesis
- If we give new cloud users access to a free cloud plan,  
- then users will behave similarly to new self-hosted users 
- which we’ll measure with product activity (UI action or active workflow) and the number of product executions per user 
| **Retention Month** | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Activity retention  | 100% | 20% | 15% | 12% |
| Prod exec bucket | x  | x | x | x |
## Success metrics
| **Primary Success Metric** | • % weekly UI-active users
• % activation  
• % prod exec buckets  |
| --- | --- |
| **Secondary Metrics** | • AI credit consumption
• % conversion  |
## Objective
Estimate product usage of n8n free users

## ❌ Out of scope
- Estimate conversion rate of free users – since we won’t have the paywalls in place
- Estimate impact of aggressive inactive clean-up policy on
  - Product usage 
  - Costs 
- Estimate impact of lower ressource  (lower memory, performance limitations) 
# Shaping (opt)
# 🔧 Requirements 
## Scope / Acceptance criteria 
Must-have
- UI 
  - Top banner
    - Should not mention trial 
    - Not dismissible 
  - Upgrade button present
- Spec
  - `50` monthly prod execution limits
    - [*get close to future spec*](/2fb5b6e0c94f8031b46de95853dfa86b)
  - All features same as Starter
- Infra : 
  - Sleep: `yes`  if possible (nice-to-have)
Emails 


- Stop sending any trial related email
- Instead 
  - Upfront comms
    - Time period 
    - Activity-bound instance pausing 
- Reminder before “experiment free plan” termination 
  - “You have x days left before n8n trial is over” 
  - “Your account is no longer active - upgrade or download your wfs” 
- Everything else 
  - should behave like Cloud trial 

✂️✂️ Out of scope ✂️✂️ 
- Implement inactivity pausing logic
- Change in other feature to reflect the  ( Max execution 
## Experiment gating
### Audience
- Max total `5000` users 
- Max `1000` new users per day
### Feature Flag 
`064_free_tier_v1` 
### Variants 
`control` 
`test`
## Telemetry 
| Schema | Description of action | Event name | Name in snakecase | Extra Payload |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
## Release process 
Where is it deployed
| Core | Cloud | Self-host |
| --- | --- | --- |
| ✅ | ✅ |  |
Type of release
- [x] Core release
- [ ] Core patch release
- [ ] Core Fast experiment 
- [x] Cloud release
# 📊 Metrics baselines 
### Primary Success Metric
- Metric: `% weekly UI-active users`
  - Current baseline:  
  - Target: 
  Exposures needed for stat significance: 
- Metric: `% activation`
  - Current baseline: 
  - Target: 
  Exposures needed for stat significance: 
- Metric:  `% prod exec buckets`
  - Current baseline: 
  - Target: 
  Exposures needed for stat significance: 
### Leading metrics (opt)
- Metric: 🔗 [Reference `Series doc`  metric]
  - Current baseline: 
  - Target: 
  Exposures needed for stat significance: 
# 📈 Results & Learning 
🔗 Link to dashboard:  <add Metabase link> 
### 🆎 Results summary
- Results highlight(s) and learning(s)
- Other learnings e.g. user behaviors, segment trends, traffic shifts, etc.
- Recommendations and next steps
### 💡 Learnings 
- What we learned for the `Series` 
### 🔮 Next step
- Decision : **Ship it** - Roll out to 100%   |  **Iterate** - Make changes and test again | 
  **| Kill it** - Move to different approach | **Inconclusive** 
- Rationale: 
- Ideas: 


---
# Appendix
## Open question
- [x] New SKU or extended trial 
- [x] Persistency 
## Checklist 
- [x] [Framing] `Status` moved to `Framing`
  - [x] [Shaping]  `Status` moved to `Shaping` 
  - [x] [Shaping] Spiked 
  - [x] [Shaping] Design & copy ready 
    - [x] [Shaping] Email @Paul Issert 
  - [x] [Shaping] Success metrics defined, incl. runtime 
  - [x] [Shaping] Shared in  
  - [x] [Shaping] Shared in [https://n8nio.slack.com/archives/C089XFWGYLR](https://n8nio.slack.com/archives/C089XFWGYLR)
    - [x] [Implementation] `Status` moved to `In Progress` , add `Expected Finish`
    - [x] [Implementation] FE / BE / Core / Cloud
    - [x] [Implementation] Logging
    - [x] [Implementation] Tested 
    - [x] [Implementation] Shared in   and [https://n8nio.slack.com/archives/C089XFWGYLR](https://n8nio.slack.com/archives/C089XFWGYLR) with staging instance
    - [x] [Implementation] Experiment tracking  - [https://github.com/n8n-io/n8n/blob/master/packages/frontend/editor-ui/src/constants.ts](https://github.com/n8n-io/n8n/blob/master/packages/frontend/editor-ui/src/constants.ts)
    - [x] [Implementation] Recordings enabled - [https://app.rudderstack.com/transformations/2zaN049aKWNdq9YJ6znvpeqMHGI](https://app.rudderstack.com/transformations/2zaN049aKWNdq9YJ6znvpeqMHGI)
    - [x] [Implementation] Once merged,`Status` = `Done`  
    - [x] ~~[Implementation] ~~~~Ping Data ~~~~@Ivan Santini~~~~ FYI (Linear ticket only if needed)~~
    - [x] [Implementation] Ping Support @Cristopher De Martino 
    - [x] [Implementation] Release
      - [x] [Docs] Screenshots added
      - [ ] [Docs] Added 
---
- [x] [Roll-out]  Update Posthog feature flag 
- [x] [Roll-out] `Status` moved to `Measuring`
- [x] [Roll-out]  `Measuring Since` updated 
  - [ ] [Measure] Metabase dash link added @Paul Issert 
  - [ ] [Measure] Monitor to check telemetry + early behavior  
    - [ ] [Conclude] Add `Results & Learning` section 
    - [ ] [Conclude] Share `Results & Learning` to 
    - [ ] [Conclude] Code cleaned → removed or to-prod

## Testing 
### 2026-02-18 - trying to reproduce the upgrade page 
```
[free-1802.app.n8n.cloud](http://free-1802.app.n8n.cloud/) 
paul+free2@n8n.io
```


### 2026-02-17 
`free-1702.app.n8n.cloud`
[`paul+free@n8n.io`](mailto:paul%2Bfree@n8n.io)
`Password1!`
ℹ️ Hit the 50 executions limit 2026-02-17