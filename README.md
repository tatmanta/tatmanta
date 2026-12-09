# travis andrew tatman

Behavioral-science-driven product builder and marketing strategist. Builds systems and stories that help people make better decisions and live healthier, wealthier, happier lives.

## Highlighted project

### System II
[Product overview](https://systemii.co/product-overview/) · [Write-up](https://travisandrewtatman.substack.com/p/system-ii-a-behavioral-health-product)

A behavioral health app for wearables, in alpha testing on iOS, watchOS and Garmin. Most wearables give a stress score that's hard to read or act on. System II compares the stress a person says they feel with what their body shows, and helps them build the habit of noticing it on their own.

- **Signals:** heart rate and heart rate variability from a chest ECG strap, movement and posture from the phone, and sleep from a wrist wearable or ring.
- **Detection:** flags heart rate rises against the wearer's own baseline, with movement, posture and recent exercise screened out first.
- **Daily view:** the day's three highest readings, quick stress check-ins (0-10 scale plus what was going on), and calendar context.
- **Patterns:** trends over time, plus how sleep, standing, breathing sessions and work time line up with stress over 7, 14 or 30 days.
- **Breathing:** short guided sessions (SOS, Recovery, Focus, Pause) built on cyclic sighing at about six breaths a minute.
- **Left out on purpose:** a 0-100 stress score, streaks and badges.

<p align="center">
<img width="60%" alt="System II on iPhone and Apple Watch: daily brief, breathing sessions, patterns, check-ins" src="assets/system-ii/app-screens-ios-watchos.jpg" />
</p>

What the data showed so far: on one wearer's check-ins, neither heart rate nor HRV moved the way textbook stress would predict. HRV didn't fall as reported stress rose (its trend line tilts slightly up), and heart rate stayed flat. That gap between felt and measured stress is what the product is built around.

<p align="center">
<img width="45%" alt="HRV (RMSSD) against self-reported stress: slightly higher, not lower, at higher stress" src="assets/system-ii/hrv-vs-perceived-stress.png" />
<img width="45%" alt="Heart rate against self-reported stress: flat across stress levels" src="assets/system-ii/hr-vs-perceived-stress.png" />
</p>

Built in Claude Code with custom agents, skills and automated QA. Testing so far is three months of chest-strap data from one wearer; a group of test users is next.

---

## More projects

### US labor market analyses
[Repo](https://github.com/tatmanta/us-labor-market) · [Post](https://travisandrewtatman.substack.com/p/wolfers-unemployment-4-percent)

Checks public claims about the US job market against BLS, Census, DOL and IPUMS-CPS data, in Stata and R. The first analysis tested Justin Wolfers' argument that unemployment fell to 4% because of aging and slower immigration, not because people gave up looking. Every published number traces to a table in the repo.

<p align="center">
<img width="45%" alt="Hiring as a share of jobs: about 830,000 fewer hires a month than today's unemployment rate would normally bring" src="assets/us-labor-market/hiring-gap.png" />
<img width="45%" alt="What pulled unemployment from 4.5% to 4.0%: aging and slower immigration did most of the work, 10,000 simulations" src="assets/us-labor-market/unemployment-drop-causes.png" />
</p>

Wolfers' main point held up: aging and slower immigration explain most of the drop, with ranges from 10,000 simulations. The bigger problem is hiring. Employers are making about 830,000 fewer hires a month than a 4% unemployment rate would normally bring, which is why the job market feels much worse than the headline rate.

### 95% Confidence Interval Quiz
[Repo](https://github.com/tatmanta/confidence-interval-quiz) · [Live demo](https://ciquiz.systemii.co/)

A Python/Flask web app that tests real-world understanding of 95% confidence intervals.  
Users enter lower/upper bounds for 20 questions, get instant scoring and interpretation,  
and see global accuracy stats aggregated across all runs. Deployed on Railway with a custom domain.

<center>
<img width="20%" height="" alt="Confidence Interval app 3" src="https://github.com/user-attachments/assets/44c09897-ac54-4b27-b84a-a53ba611e18e" />
<img width="20%" height="" alt="Confidence Interval app 2" src="https://github.com/user-attachments/assets/b0c9bd6e-3535-4627-87a2-1b219b016737" />
<img width="20%" height="" alt="Confidence Interval app 1" src="https://github.com/user-attachments/assets/e86832ad-e6ae-4053-ac5f-ebe290059b96" />
</center>

### Discrete choice survey
[Repo](https://github.com/tatmanta/discrete-choice-demo)

A full-stack discrete choice survey app with a serverless backend, the Google Sheets API, live aggregate results and location data added at Netlify's edge.
