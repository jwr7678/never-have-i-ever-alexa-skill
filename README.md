# Never Have I Ever - Alexa Skill

> Archived project: this repository preserves a 2018 Alexa Skill prototype for portfolio and historical reference. It is not an actively maintained or deployable release.

This project explored a hands-free version of the party game Never Have I Ever. The interaction model supports game menus, standard and Thanksgiving statement sets, spoken yes/no/skip answers, player-name input, repetition, and a pause-for-discussion flow.

## What is preserved

- `skill.json` - Alexa Skill manifest
- `models/en-US.json` - English (US) interaction model, intents, slot types, utterances, and answer synonyms
- `icons` - original small and large skill icons

## Archive limitations

The Lambda handler and statement data were not present in the surviving source snapshot. The manifest's `lambda/custom` source path is retained as historical context, but that directory is intentionally absent rather than reconstructed and presented as original work.

The original ASK CLI deployment state was removed before publication because it contained an Alexa skill ID, AWS account number, Lambda ARN, revision identifiers, and other account-specific deployment metadata. No credentials, secrets, deployment environment, or user data are included.

## Interaction design

The preserved model includes:

- `MenuSelectionIntent` for selecting a statement pack
- `NameIntent` for spoken player names
- `NumberIntent` for numeric responses
- `NewGameIntent` for starting or restarting a session
- `AnswerIntent` with yes, no, and skip synonyms
- `RepeatStatementIntent` and Amazon repeat/pause/help/stop intents

The skill was designed to keep discussion natural: users could say phrases such as "pause for discussion" or "conversation time" before continuing.

## Reconstructing the prototype

To make the skill deployable again, provide a custom Alexa endpoint under `lambda/custom`, implement the intents defined in `models/en-US.json`, add statement content, and update the manifest for the current Alexa Skills Kit toolchain. Keep generated ASK deployment state and cloud identifiers out of version control.

## Origin and license

The project began from Amazon's Alexa quiz-game sample and retains its Apache 2.0 license in `LICENSE.txt`. The manifest and interaction model were adapted for the Never Have I Ever concept. Amazon and Alexa are trademarks of their respective owner.
