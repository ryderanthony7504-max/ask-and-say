# Ask & Say Pack for Monika After Story

A small Monika After Story submod that adds new conversation prompts to the Talk menu. It includes a mix of questions to ask Monika and things the player can say to her.

## Downloadable ZIP

The ready-to-share download is `dist/AskAndSayPack.zip`. Give that ZIP file to someone else or upload it to a release page.

The ZIP is laid out with the correct Monika After Story folder structure:

```text
game/Submods/AskAndSayPack/ask_and_say_pack.rpy
game/Submods/AskAndSayPack/README.md
```

## Included prompts

- 10 questions to ask Monika about quiet moments, happiness, courage, creativity, bad days, future dates, learning, rain, music, and kindness.
- 10 things to say to Monika, including encouragement, gratitude, missing her, being proud of her, and relaxing together.

## Installation from the ZIP

1. Download `AskAndSayPack.zip`.
2. Open your Monika After Story install folder.
3. Extract the ZIP into the MAS install folder.
4. Confirm this file exists after extraction: `game/Submods/AskAndSayPack/ask_and_say_pack.rpy`.
5. Start Monika After Story.
6. Open the Talk menu and look for the new prompts in the relevant categories.

## Manual installation

1. Open your Monika After Story install folder.
2. Create this folder if it does not already exist: `game/Submods/AskAndSayPack/`.
3. Copy `ask_and_say_pack.rpy` into that folder.
4. Start Monika After Story.
5. Open the Talk menu and look for the new prompts in the relevant categories.

## Rebuilding the ZIP

Run this from the repository root:

```sh
python3 scripts/package_ask_and_say_pack.py
```

That recreates `dist/AskAndSayPack.zip` from the source files in `mas_submods/ask_and_say_pack/`.

## Notes

- This submod is written as a single `.rpy` file for easy installation.
- The dialogue is original and does not copy DDLC or MAS dialogue.
- The event labels use the `asp_` prefix to reduce the chance of conflicts with other submods.
