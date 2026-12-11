# Plan a study

Steps 1 to 3 of `run-user-interviews-study`. Contents: 1. Go/no-go check · 2. Pick the method · 3. Map it to User Interviews · 4. Sample size · 5. Research questions · 6. Participant criteria and screener · 7. Guide, task and survey questions.

Source: the research-planning plugin in [User Interviews research-skills](https://github.com/user-interviews/research-skills), drawn from the UX Research Field Guide.

---

## 1. Go/no-go check

Run before anything else. If any answer is yes, research may not be the right move. Say which check failed, offer the redirect, and let the person decide.

| Check | Redirect |
|---|---|
| Has the decision already been made? | Skip the study and write down the rationale, or test the implementation instead of the decision. |
| Can't the team act on the answer? | Find who owns the decision and bring them in first. |
| Could analytics, desk research or a teammate answer it? | Start there. It's cheaper and faster, and sharpens the question if a study is still needed. |
| Is the answer yes or no? | Use a survey question, A/B test or analytics, or reframe as "how" or "why". |
| Has this been researched before? | Pull the past research and scope around the gaps. |
| Is it mainly to win an argument? | A stakeholder workshop is more honest and faster. |
| Can't name who to talk to in one sentence? | The question is too broad or too early. Name the participant first. |
| Can't name the decision it informs? | Stop here. Ask what will change based on the answer. |
| Does the decision land before findings would? | Move the decision, run a small rapid round, or skip. |
| Is AI standing in for real participants? | AI can draft the guide or pressure-test it, but you still need real people. |

## 2. Pick the method

Route with one question: "Is there already a design, prototype or feature you want people to react to, or are you trying to understand a problem before anything is built?" Before anything is built → generative (interviews, diary studies, focus groups). Something to react to → evaluative (usability, concept, preference tests).

| Question type | Method type |
|---|---|
| "Why" or "how" | Qualitative: interviews, usability tests |
| "How many", "how much", "how often" | Quantitative: survey, analytics, A/B test |
| "Who are our users", "what should we build" | Generative: interviews, diary studies, focus groups |
| "Which design", "is this intuitive" | Evaluative: usability, preference, first-click tests |

Common redirects:
- **Preference isn't performance.** "Which do you like better?" doesn't tell you which one works. Test both with tasks.
- **"How many" is a survey,** not 30 interviews.
- **"Would you use this?" is a guess.** Ask about the last time they faced the problem instead.
- **Moderated or unmoderated:** moderated when confidence in the design is lower or the tasks are complex; unmoderated when confidence is higher and the tasks are simple.
- **Strategic work isn't rapid.** Foundational discovery, new product spaces and long-term behavior need a full study. Light usability, concept tests and surveys can move fast.

## 3. Map it to User Interviews

| Method | Study type · format | Typical length |
|---|---|---|
| Discovery interview | 1-on-1 · online, phone or in person | 30-60 min |
| Focus group | Focus group · online or in person, 5-10 per group | 60-90 min |
| Moderated usability test | 1-on-1 · online with screen share | 30-60 min |
| Unmoderated usability, survey, card sort, click test | Unmoderated task · online, with the testing or survey tool's link | 10-15 min (surveys 5-10) |
| Concept test | 1-on-1 or unmoderated task | 20-45 min |
| Diary study | Multi-day (length is the whole span) | days to weeks |

## 4. Sample size

Pick the method first, then the number. Don't let budget set n.

| Method | n |
|---|---|
| Interviews | 3-10 (5-8 typical per segment) |
| Usability (qualitative) | 5-8 per segment |
| A/B or preference test | 5-8 |
| Focus groups | 5-10 per group |
| Diary studies | 10-15 |
| Card sorting | 15+ per group |
| Quantitative studies | 20+ |
| Surveys | 100+ (100 per subgroup you'll compare) |

- **Per segment:** 3 personas at 5 each is 15, not 5.
- **Over-recruit:** about 11% for moderated studies (target 10 → recruit 12); 20-25% for hard-to-reach people or same-day sessions. For unmoderated, plan for 20-30% not finishing.
- **Below the floor** (a 40-person survey, 8-person "quant" usability): call it qualitative or raise n.

## 5. Research questions

- 3 to 5, each **specific** (you'll know when it's answered), **actionable** (the answer changes what you do) and **practical** (answerable in this study).
- Find the riskiest assumption: "If we're wrong that ___, this will fail." The riskiest, least-certain ones become the questions.
- More than 5 is two studies: split it.
- Fixes: too big → narrow to one decision · too small → A/B test or analytics · yes/no → how or why · leading → neutral · vague ("get to know our customers") → name the decision · method chosen first ("a survey to find out why users churn") → drop the method and re-ask.

## 6. Participant criteria and screener

- **Behavior over demographics.** "Ran a usability test in the last 90 days" is a segment; "millennials" isn't. Keep demographics to the one or two that predict the behavior.
- Record **Must-haves · Must-NOT-haves · Nice-to-haves.** Every must-have becomes a screener question with qualify and reject answers, because targeting guides matching but doesn't gate.
- Keep the screener short (under 15 questions) and only ask what qualifies someone.
- Make questions neutral so people can't guess the "right" answer: multiple choice with plausible decoys and "None of these", not yes/no.
- Ask about past behavior with a time frame ("In the last 3 months, which of these have you done?").
- Add one open-ended question to check articulateness for moderated sessions.
- Get the audience right before launch; changing it after hurts data quality.

## 7. Guide, task and survey questions

- Tie every question or task to a research question. Cut the rest.
- **Open, story-based:** "Tell me about the last time…", "Walk me through…". Funnel from broad context to specifics.
- Rewrite before showing: leading ("How much do you love…") → neutral · double-barreled → split · yes/no → open · future hypothetical ("Would you use…") → past behavior.
- **Usability tasks:** a realistic goal, not instructions. No UI labels that give away the answer, and a clear end state.
- **Surveys:** 5 minutes ideal, 10 max; one idea per question; balanced scales; "Other" and "Not applicable" where needed.
- **Consent:** say what's recorded and how it's used. Add an NDA when confidential work is shown, and disclose any AI analysis.
