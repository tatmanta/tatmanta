# travis andrew tatman

Behavioral-science-driven product builder and marketing strategist. Builds systems and stories that help people make better decisions and live healthier, wealthier, happier lives.

## Highlighted project

### System II
[Product overview](https://systemii.co/product-overview/) · [Analysis repo](https://github.com/tatmanta/sii-pva-analysis)

A wearable health app for better decisions and cognitive performance. It compares the stress a person says they feel with what their heart rate and heart rate variability (HRV) show, and points out the moments when the two disagree.

- Took System II from discovery to closed alpha, connecting a Polar H10 ECG strap, Garmin, Apple Watch and Oura Ring (sleep via HealthKit) to iOS, watchOS and Connect IQ apps.
- Turns heart rate, HRV and sleep data into a daily Recovery score, trends and check-ins.
- Logged 27.7K HRV readings: 62% from the ECG strap and 14% from Garmin and Apple Watch.
- Tested 49 signals against 610 self-reported check-ins. In 63% of check-ins where stress was reported, heart rate rose less than 5%, so a heart-rate trigger alone would have missed most of those moments.
- Built in Claude Code with custom agents, skills and automated QA. Signals are backtested in R and Python before they reach the app.

Results so far come from one wearer (the founder) and haven't been tested on other users yet. The analysis repo has the R scripts and data, including the tests that went against the original hypotheses.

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
