# Kestrel

**A voice and text assistant for the tasks you keep putting off.**

Kestrel helps people turn postponed work into a first action they can start or schedule. It is designed for anyone facing procrastination in everyday life, whether they are avoiding a difficult email, delaying a household errand, or struggling to start an assignment.

**Developer** · Julakanti Hari Charan Reddy  
**Hackathon** · Sarvam AI Year-End Hackathon 2026  
**Track** · Resolution 05 — Stop Procrastinating

## Where the project started

The first prototype explored whether a typed or spoken request could become an editable calendar event. The product comparison showed that voice capture and conversational scheduling already exist. That changed the design question to what happens when someone already has a plan and still puts off the task. We chose to focus on the next attempt, where the reason for the delay can guide a different action.

## The problem

An important task can stay on a to-do list for several different reasons. Someone might have run out of time, found the task overwhelming, or lacked a clear starting point. A reminder can bring the task back to their attention. Kestrel is designed around what happens next, when the person decides whether to try again and how to begin.

## What I'm building

The main idea is to **change the next step based on why the task was postponed**. The proposed screen asks one question, “What made it hard to start?” The person reviews the suggestion, edits it if needed, and chooses whether to start now or schedule it.

| Postponed task | What got in the way | Proposed response |
| --- | --- | --- |
| Reply to an important email | I didn't know what to say | Write two bullets you want to cover. |
| Reply to an important email | I ran out of time | Keep the original task and choose another time. |
| Reply to an important email | It felt overwhelming | Spend five minutes drafting the opening sentence. |

Task breakdown, reminders, and calendar scheduling are already available in productivity apps. Kestrel combines these capabilities around the moment someone returns to a task after it slips. The hypothesis is that addressing the reason for delay can make the next attempt easier to start.

## Prototype status

| Available in the prototype | Proposed for the hackathon demo |
| --- | --- |
| Type a request or upload a short WAV voice note. | Reopen a postponed task and ask why it was delayed. |
| Transcribe audio with Saaras and draft one calendar event with Sarvam 105B. Both require a live API key. | Suggest a first action or offer a new time based on the answer. |
| Edit the title, time, and duration. Save locally and download an `.ics` file for manual calendar import. | Start the suggested action immediately or pass it to the existing scheduling flow. |
| Try a built-in example or enter an event manually without a key. | Evaluate whether users begin the revised action. |

The live Sarvam calls have not been verified in this workspace. Saved events are stored in the current browser. Calendar import is a separate step, and the prototype does not connect to calendar accounts or detect missed events automatically.

## Application architecture

### Current prototype

```text
WAV recording → Saaras transcription → Editable request
Typed request ──────────────────────→ Editable request
Editable request → Sarvam 105B → Editable event → Browser storage → .ics export
```

- [`index.html`](index.html) contains the interface, event editor, browser storage, and calendar export.
- [`server.mjs`](server.mjs) serves the page and handles the Sarvam requests. `POST /transcribe` sends audio to Saaras v4. `POST /draft` sends the request, local time, and time zone to Sarvam 105B through the Token Factory chat endpoint.
- Audio submitted for transcription and text submitted for drafting are sent to Sarvam by the server. The built-in example and manual event editor work locally without calling Sarvam. [Sarvam developer docs](https://docs.sarvam.ai/)

## Proposed workflow for a postponed task

```mermaid
flowchart TD
    A["User reopens a postponed task"] --> B{"What made it hard to start?"}
    B -->|"I ran out of time"| C["Keep the original task and choose another time"]
    B -->|"I was unsure how to begin"| D["Suggest a concrete first action"]
    B -->|"It felt overwhelming"| E["Suggest a smaller action with a short time limit"]
    D --> F["Review or edit the action"]
    E --> F
    F --> G["Start now"]
    F --> H["Choose a time"]
    C --> H
    H --> I["Review and export a calendar event"]
```

The user selects the reason, reviews the suggested action, and decides when to do it. The existing event editor and export handle the last step once a time is chosen. This workflow is a design proposal.

## Proposed main screen

```text
Kestrel

Still pending
Reply to an important email

What made it hard to start?
● I didn't know what to say
○ I ran out of time
○ It felt overwhelming

Your first step
Write two bullets you want to cover.
5 minutes

[ Start now ]     [ Schedule first step ]
```

## Research we did and what we learned

We reviewed four papers on procrastination and planning, then compared the publicly documented workflows in existing productivity apps. The papers helped us understand why a task can remain pending. The product comparison showed which parts of the workflow already exist.

| Paper | What we learned | What it changed in Kestrel |
| --- | --- | --- |
| **Steel (2007), The Nature of Procrastination** | A meta-analysis of 691 correlations found consistent associations with task unpleasantness, delay, low confidence, and impulsiveness. A delayed task can have different causes for different people. [Full-text PDF](https://studypedia.au.dk/fileadmin/www.studiemetro.au.dk/Procrastination_2.pdf) | Ask what made the task hard to start before suggesting a change. If the user ran out of time, offer another time. If the task is unclear, help define the first action. |
| **Sirois & Pychyl (2013), Procrastination and the Priority of Short-Term Mood Regulation** | The authors argue that avoiding an unpleasant task can bring immediate relief while leaving the work for the future self. [Open manuscript](https://eprints.whiterose.ac.uk/id/eprint/91793/) | Use a neutral question after a missed session and give the user a manageable way back into the task. |
| **Gollwitzer & Sheeran (2006), Implementation Intentions and Goal Achievement** | Across 94 tests, plans that linked a clear situation to a specific action improved general goal attainment on average, with variation across studies. [Full text](https://kops.uni-konstanz.de/entities/publication/2e749bfb-8533-437c-8203-7e788c910c5f) | Pair the first action with a clear cue. “After lunch, write two bullets for the reply” gives the user a time and something concrete to do. |
| **Rozental et al. (2018), Targeting Procrastination Using Psychological Treatments** | The review found a small average benefit across 12 studies and 718 participants (Hedges’ g = 0.34, 95% CI 0.11–0.56), with substantial variation. The studies examined psychological interventions and used self-reported procrastination outcomes. [Open full text](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2018.01588/full) | First measure whether the person starts the selected action. |

### Existing apps and where they are strongest

| Product | What its public workflow covers |
| --- | --- |
| **Forest and Freedom** | Focus sessions and distraction blocking. [Forest](https://www.forestapp.cc/) · [Freedom](https://freedom.to/) |
| **Goblin Tools** | Breaking large tasks into smaller checklist items. [Magic ToDo](https://goblin.tools/) |
| **Todoist Ramble** | Capturing tasks from speech. [Todoist](https://www.todoist.com/ramble) |
| **Reclaim** | Scheduling tasks around calendar availability. [Reclaim Tasks](https://reclaim.ai/features/tasks) |
| **Gemini with Google Calendar** | Creating, finding, and editing calendar events through a conversation. [Gemini Calendar help](https://support.google.com/gemini/answer/15305236?hl=en) |

The closest comparisons are **Reclaim** for calendar scheduling, **Gemini** for carrying out calendar requests, and **Goblin Tools** for choosing smaller steps. Each does a piece of the job Kestrel needs.

The review led us to focus on what happens after a task is postponed. Voice capture and calendar drafting support that workflow. The design decision we want to test is whether the user’s reason for delaying should determine how the plan changes. The comparison covered public documentation, and the papers inform the design. We have yet to measure whether Kestrel helps people start more often.

## Hackathon demo and evaluation

Use one postponed task and show two paths. Select **I ran out of time** to show rescheduling. Select **I didn't know what to say** to show how Kestrel proposes a smaller action. Then review the plan and export it using the scheduling flow.

In a short usability test, compare a generic reminder such as “Reply to the email” with a plan such as “Write two bullets for the reply.” Keep the time cue the same. Record whether people understand the first action, whether they begin it, and where they hesitate. Track calendar export separately as a technical check. A short demo can assess usability and task initiation. Changes in procrastination over time would require a longer study.
