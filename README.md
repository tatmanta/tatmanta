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

Built in Claude Code with custom agents, skills and automated QA. Testing so far is three months of chest-strap data from one wearer; a group of test users is next.

---

## More projects

### US labor market analyses
[Repo](https://github.com/tatmanta/us-labor-market) · [Post](https://travisandrewtatman.substack.com/p/wolfers-unemployment-4-percent)

Checks public claims about the US job market against BLS, Census, DOL and IPUMS-CPS data, in Stata and R. The first analysis tested Justin Wolfers' argument that unemployment fell to 4% because of aging and slower immigration, not because people gave up looking. Every published number traces to a table in the repo.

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
