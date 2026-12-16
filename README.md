# Leverage Kit

Turn a rough request into a clear brief, pick a model, set a stopping point and plan what to do with your available time.

<a id="install"></a>

## Choose your download

| I use | Download | Read online |
| --- | --- | --- |
| Claude or Claude Code | [Download Claude ZIP](https://raw.githubusercontent.com/AutomatedMarketer/claude-leverage-kit/main/downloads/leverage-kit-claude.zip) | [Claude files](Claude/) |
| ChatGPT or Codex | [Download ChatGPT ZIP](https://raw.githubusercontent.com/AutomatedMarketer/claude-leverage-kit/main/downloads/leverage-kit-chatgpt.zip) | [ChatGPT files](ChatGPT/) |

Extract **one** ZIP and open **START HERE.txt**. Both editions cover the same 5 numbered prompts. Each file is written for the AI you chose. No registration or email required for these files.

- **Chat:** Open the Prompts folder and paste one text file at a time.
- **Code:** Follow the project skill instructions in START HERE. Each edition includes a SKILL.md and its own references.


## Your first run

Try “Rewrite only. Turn these notes into a 60-word opening for first-time hosts.” Add a short source note. Prompt 01 defines the output and a check, then recommends a model and effort. Prompt 02 lets you ask just about the model.

Use Loop Engineering separately to check a draft against its sources. Stop after two passes or sooner if the draft passes. Quota Maximizer works from visible limits or time you provide.

The 14-day review is optional and off by default. Claude uses Anthropic documentation and releases. ChatGPT uses OpenAI documentation and releases. A recurring check needs a scheduler and permission. You can always request a manual review.

## Prompt index

- 01  Prompt & Model Optimizer
- 02  Model and effort
- 03  Improve a difficult brief
- 04  Loop Engineering
- 05  Quota Maximizer

## Maintaining the downloads

From a Git checkout, review and stage all public template changes before running `python package_editions.py`. Keep private working copies outside the checkout. Run `python package_editions.py --check` to verify both archives, prompt numbering, platform separation and source matches. Never package your filled-in workspace.

[Existing Claude plugin instructions](docs/01-install.md) · [Earlier guides](docs/) · [Personal AIOS setup](https://github.com/AutomatedMarketer/cowork-ai-os)
