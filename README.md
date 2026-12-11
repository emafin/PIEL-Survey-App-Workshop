# PIEL-Survey-App-Workshop
In this hands-on workshop, participants will learn how to use the PIEL Survey app to collect data in everyday life using experience sampling methods (ESM) or ecological momentary assessments (EMA). We’ll cover how to build a survey, schedule prompts and test the setup on a phone.

# License
All materials in this repository are licensed under the Creative Commons Attribution 4.0 International licence. Please credit Dr Emanuele Fino when reusing or adapting them. E-mail: e.fino@qub.ac.uk. 

# Generative AI Statement
These workshop materials were developed by Dr Emanuele Fino with help from Claude (Anthropic; Claude Opus 5.5), used in November 2026.

Claude was used to:

- edit the slides for grammar and flow, and restructure their order;
- draft the syntax tables for each question type and the solutions to the practice exercises;
- check the slides and control file examples against the [PIEL Survey App documentation](https://pielsurvey.org/instructions/).

All AI-generated content was reviewed, edited and approved by the author, who takes full responsibility for the materials. The original content, workshop design and control file are the author's own. PIEL Survey's own documentation is the authority on how the app works. If anything here differs from it, follow the documentation, and test control files in the app before using them in research.

## Before the workshop: try the PIEL Survey app

This repository includes two control files for practice:

| File | Mode | Use |
|---|---|---|
| `control_run_once.survey` | Run-once (event- or participant-triggered) | Start here: complete it whenever you like, without waiting for notifications. |
| `control_scheduled.survey` | Scheduled (signal-contingent) | Try it next, to see how prompts arrive at set times. |

## Getting started

1. Download the PIEL Survey app from [Google Play or the Apple App Store](https://pielsurvey.org/tutorials/quick-start/install).
2. Make sure [notifications are enabled for the app](https://www.youtube.com/watch?v=7NOVzf8f2RM) on your phone.
3. Send the control file to your phone (e.g. by email), open it and import it into PIEL. You may need to tap **Share → PIEL Survey**.
4. Open the project in the app and tap **Start Survey**.
5. Enter any ID, then complete the survey once or twice to see how it works.
6. When done, email your data file from the app by tapping the blue arrow at the top right of the screen.

### Testing the scheduled version

Import `control_scheduled.survey` using the same steps. While you test it:

- **Notifications must be enabled**, or you won't receive the survey prompts.
- **When the schedule begins:** if you tap **Start** before the first scheduled time that day (9am in this file), the schedule begins that day. If that time has already passed, it begins on the next scheduled day, so you may not get a notification straight away.
- **A static screen is normal:** after you tap **Start**, the screen may look static, with no obvious next step. That's how the app looks between prompts. It's worth getting used to this and telling your own participants in advance what to expect.

We'll discuss your experience during the workshop.
