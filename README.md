# NCT-Guide

English · [简体中文](README_ZH.md)

**[Browse all 31 native achievements](achievements/README.md)** for *The New Campaign Trail* or install the optional offline coach for advice during a campaign. Both contain spoilers and cover built-in scenarios only.

## Choose how to play

- **Read a walkthrough.** Find your goal in the [achievement index](achievements/README.md). Check the ticket, mode and difficulty before starting. The 34 English walkthroughs include question text, answers and state visits from successful runs. No installation required.
- **Get advice as you play.** The coach compares answers, estimates electoral and popular votes, and suggests which state to visit next. It runs locally in the bilingual game build, which includes the original English text.

## Install the coach

[Download game ZIP](https://github.com/hy0713/NCT-Chinese-Version/archive/refs/heads/main.zip) · [Download guide ZIP](https://github.com/hy0713/NCT-Guide/archive/refs/heads/main.zip)

1. Install Python 3. Extract both ZIPs side by side. Check that `NCT-Guide-main` contains `install.py` and `NCT-Chinese-Version-main` contains `server.py`.
2. Open a terminal in `NCT-Guide-main` and run the command below. Replace the quoted path if you renamed or moved the game folder.

```powershell
python install.py "..\NCT-Chinese-Version-main"
```

3. On Windows, double-click `start.bat` in the game folder. Choose **English** at the top, start a campaign and open **Guide (spoilers)**. Refresh first if the game was already open.

The installer needs the bilingual build’s localization files. To update an existing installation, run this from the new guide folder, pointing to your existing game folder.

```powershell
python install.py "..\NCT-Chinese-Version-main" --upgrade
```

The installer backs up files it replaces under `.test-artifacts/guide-install-backup` in the game folder. If it finds an unfamiliar edit, it stops so you can review the conflict.

## Aim for a win or an achievement

For a regular campaign, turn off **Enable achievement coaching** to keep general advice. For an achievement, leave it on and pick a **Run objective**. If your goal is missing, check the year, candidate and running mate against the index.

The coach flags required answers and missed choices. If you take a different path, it looks for another tested route compatible with your progress. The game’s own save confirms the unlock. See the [coach controls](achievements/LIVE_COACH.md).

## How reliable are the routes?

[All 31 achievements have recorded unlocks](achievements/COVERAGE.md). Random events can change the outcome even when you repeat the same choices. In the [route comparison](ACHIEVEMENT_ENSEMBLE.md), each route ran against eight separate validation sequences.

| Objective | Pairing | Previous | Updated |
| --- | --- | ---: | ---: |
| I'm Still Standing | 2016 Clinton / Kaine | 2/8 | 3/8 |
| Destiny · 2016 | Clinton / Warren | 3/8 | 5/8 |
| Destiny · 2000 | Gore / Lieberman | 3/8 | 7/8 |

Each Destiny row counts credit for one year of the seven-year objective. The current MAGA route scored 0/8 in the same validation set. These small samples describe the replays and cannot predict your odds on the next run.

[Full audit](ALL_ACHIEVEMENTS_AUDIT.md) · [Prediction model](guide/README.md) · [Sources](achievements/SOURCES.md) · [Rights and credits](NOTICE.md)
