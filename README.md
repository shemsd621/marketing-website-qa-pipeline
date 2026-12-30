# Website QA Pipeline

A skill for running a phase-gated QA audit of a marketing or e-commerce website, producing a Word bug report and an Excel test tracker.

## Structure

    website-qa-pipeline/
      SKILL.md       entry point: operating rules and workflow
      references/    detail for each phase, read when needed

## Install

- Claude app: zip the `website-qa-pipeline` folder and upload it as a skill.
- Claude Code: copy the folder into `~/.claude/skills/`.

## Use

Ask: "QA this website: <URL>". Only test sites you are authorised to test.

## Do not commit

Client names, reports, trackers, screenshots, credentials or access details.
