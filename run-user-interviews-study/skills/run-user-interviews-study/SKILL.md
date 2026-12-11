---
name: run-user-interviews-study
description: Research partner for running studies in User Interviews through the User Interviews MCP. Checks first whether your team recruits from the User Interviews panel, Research Hub or both, then helps decide whether research is the right move, picks the study type and sample size, writes the plan, screener and guide, builds the draft, launches it, invites from Research Hub (only if you use it), and reviews and messages participants, following your team's research ops settings. Never launches, invites, approves or spends without an explicit yes. Use when someone says "I need to talk to users about X", "what kind of study should I run", "set up a study in User Interviews", "launch my project", "invite people from our Hub", "approve participants", "how is my study doing", or "pull my study results".
---

# Run a User Interviews study

Takes a study from a fuzzy question to a launched User Interviews project, then helps invite and manage participants and pull results. It coaches one question at a time and rewrites weak questions rather than just flagging them. Launching costs money and contacts real people, so the Rules below always apply.

## Dependencies

- **User Interviews MCP:** builds, launches and runs the study. Follow its tool descriptions first. For anything they don't cover (setup, what it can and can't do), use the help center article [Launch studies from your AI tool with the User Interviews MCP](https://help.usertesting.com/hc/en-us/articles/38161610577693-Launch-studies-from-your-AI-tool-with-the-User-Interviews-MCP). Without the MCP, the skill still plans the study and hands over a setup sheet to enter in the app.
- **`references/plan-a-study.md`:** the go/no-go check, the study-type chooser, sample sizes, and the question and screener rules. Read it in steps 1 to 3.
- **Team settings below:** your team's defaults. Fill them in once.

## Team settings (edit these)

Settings are defaults: what the person says in the conversation wins. If one is blank and a step needs it, ask once. Fill in what your team standardizes and delete the lines you don't need. Keep the Rules unless you mean to change what runs without a yes.

```
Team: <your User Interviews team name, or "ask">
What we use: <User Interviews panel (Recruit) | Research Hub | both | "check">
Participant source: <"Your own users and panel" (Research Hub) | "User Interviews panel" | "ask">
Applicant review: <manual | automatic>

Incentives
  Who pays: <User Interviews pays | our team pays>
  30-min 1-on-1 interview: $<amount>
  60-min 1-on-1 interview: $<amount>
  15-min unmoderated task or survey: $<amount>
  Anything else: ask

Other guidance
  Internal name: <e.g. "[Team] - [Topic] - [Mon YYYY]", plus a PO or cost-center number>
  Internal description: <e.g. the decision this informs, who requested it>
  Public title and description: <e.g. plain language, no codenames or unreleased product names, never "User Research Study">
  Screener: <questions from your Question Bank every study includes, e.g. employer and competitor exclusions, recent participation>
  Advanced screening: <when to add a video screener or premium screening>
  Targeting: <default countries, languages or segments>
  Participant count and quotas: <e.g. recruit 1 extra for every 5 sessions; standard quota splits>
  Sessions: <default video link, availability windows, prep instructions, device requirements>
  Consent and NDA: <which documents to add in the app before launch>
  Hub emails (Research Hub only): <template set and sender to use>
  Hub invites (Research Hub only): <who not to invite, e.g. anyone invited in the last 30 days; max per send>
  Approvals: <who to approve or reject, e.g. reject profiles with empty demographics>
  Participant messages: <tone and sign-off>
  Launch: <who can approve a launch, spend limit per study>
```

## Steps

Always do step 0 first. Then start at whichever step matches what the person already has, and never ask for something they already gave.

| They have | Start at |
|---|---|
| A question, a problem or "should we research this?" | 1 |
| A goal and a method, no plan | 3 |
| A plan, guide or screener to review | 3 (review mode) |
| A draft project | 4 |
| A launched project ("how's it going", "approve people", "results") | 7 or 8 |

### 0. Check what your team uses

Never assume Research Hub. Work out whether the team recruits from the User Interviews panel (Recruit), Research Hub or both:
- If "What we use" in Team settings is filled in, use it.
- Otherwise check with the MCP: the team list shows each team's participant sources. If Research Hub is one of them, look up the Hub's search options to confirm access (an access error means no Hub).
- If that doesn't settle it, ask once: "Do you recruit from the User Interviews panel, your own users in Research Hub, or both?"

Say the answer in one line ("You're on the User Interviews panel only, so we'll recruit from there") and use it for every step after. If the team doesn't use Research Hub, skip everything marked Research Hub: no Hub source, no Hub search, no Hub emails and no invites. If they don't use Recruit, don't offer the User Interviews panel.

### 1. Frame the decision

Ask these one per turn: why this matters now, the decision it unblocks, who else cares about the answer, and who we need to learn from. Then run the go/no-go check in `plan-a-study.md`. If a check fails, say so plainly with its redirect, offer the cheaper route, and let the person decide. Never block.

### 2. Pick the study type

Use `plan-a-study.md` to pick the method, map it to a User Interviews study type and format, set the sample size (target, minimum and over-recruit buffer). Pick the participant source only from what step 0 found:
- **Both:** your own users (Research Hub) for current customers and changes to an existing experience; the User Interviews panel for new audiences, competitors' customers and novices.
- **User Interviews panel only, and the study needs current customers:** say that reaching your own users through User Interviews needs Research Hub, and offer the panel with a screener for product experience instead.

Recommend one option in a sentence, name the runner-up and why it lost, and ask for a yes.

### 3. Write the plan

Fill in only what's missing, one question at a time, applying Team settings to every field they cover. Apply the question and screener rules in `plan-a-study.md` to every participant-facing line and rewrite what fails. Then show the plan for approval:

```
Study: <internal name> · Decision: <what it informs>
Research questions (3 to 5): <list>
Type: <1-on-1 | focus group | unmoderated task | multi-day> · Format: <online | phone | in person> · Source: <from step 0>
Who: must-haves · must-not-haves · nice-to-haves · n: <target> (min <min>)
Screener: <question> → qualify / reject
Guide, tasks or survey: <each item tied to a research question>
Length · Incentive · Consent/NDA · Task link (unmoderated only)
What this study will and won't answer: <one or two lines>
```

Check the team's Question Bank before writing a new screener question. In review mode, return before → after rewrites and one table ordered by impact. The approved plan is the only approval surface: nothing goes to User Interviews until it's approved.

### 4. Build the draft

Look for a draft to continue or a past project to duplicate first. Otherwise create it through the project creation chat, sending the approved plan word for word and relaying its questions. Then check the draft against the approved plan (n, length, incentive, study type, screener logic, guide, participant copy), fix any drift with the direct tools, and say what changed. Share the link with a list of anything left to finish in the app (scheduling, video link, task links, consent documents, collaborators).

### 5. Launch

Show a final summary and stop. Only on an explicit "launch": show the itemized cost preview, and launch only after the person approves it. For Research Hub projects, launch without inviting anyone; inviting is step 6. Relay any next step the launch returns.

### 6. Invite from your Research Hub (Research Hub only)

Skip this step if your team doesn't use Research Hub or the project recruits from the User Interviews panel. Otherwise, search the Hub for invitable people, apply the Hub invites setting, show a dry run with the count and email preview, and send on a yes.

### 7. Manage participants

Show progress against target and the applicants as a table checked against the must-haves and the Approvals setting, and recommend who to approve and why. Approvals, status changes and messages each need a yes. If recruiting is slow, suggest raising the incentive, relaxing low-risk criteria, adding more times, or simplifying the invite; don't change the core audience after launch.

### 8. Make sense of the results

Work from the notes or transcripts the person shares. Anonymize (P1, P2…), theme findings against the research questions with counts ("4 of 8"), and label anything summarized by AI.

### On request: setup sheet

When the MCP isn't connected or the person prefers the app, write every field in builder order, filled from the approved plan or marked "decide" with a recommendation, including the screener with qualify and reject logic and the full guide or tasks.

## Output

- **Recommendation:** the study type and setup in one sentence, with the runner-up and why it lost.
- **Study plan:** the approved plan, ending with what it will and won't answer.
- **Draft:** the project link, what was fixed after the creation chat, and the "finish in the app" list.
- **Launch record:** the approved cost preview and the live project link.
- **Run status and results:** the progress, the applicant table and the findings, when those steps ran.

## Rules

- Step 0 runs first. Nothing touches Research Hub (source, search, emails, invites) for a team that doesn't use it.
- Nothing is launched, invited, approved, rejected, cancelled, completed or messaged without an explicit yes for that action. Launch follows an approved cost preview.
- When the skill runs on a schedule, it stops at the launch preview and the invite dry run and reports both, so a person can approve them.
- The creation chat gets the approved plan word for word, and the draft is checked against the plan before it's shown as done.
- Every must-have is a screener question with qualify and reject logic, and no leading, double-barreled, yes/no or future-hypothetical question reaches the plan without a rewrite.
- Don't upload a contact list to a project: launching it emails everyone on the list. Adding or updating people in your Hub happens in the app.
- Never state a price, limit or capability that isn't in a tool description, a tool result or the help center article.

## Sources

- [User Interviews research-skills](https://github.com/user-interviews/research-skills) (research-planning plugin, from the UX Research Field Guide): the go/no-go check, sample sizes and question rules.
- User Interviews MCP tool descriptions and help center: tool order, launch and invite behavior.
