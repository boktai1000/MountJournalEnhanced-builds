# Mount Journal Enhanced with fixes (unofficial builds)

[The official addon](https://github.com/exochron/MountJournalEnhanced) plus the fixes listed below, until they are in an official release. GitHub makes a new build by itself when the author releases a new version or a fix changes.

**Unofficial.** If something breaks, try the [official version](https://github.com/exochron/MountJournalEnhanced) before you report it to the author.

## Newest build: 2.58.1-build.1

[**Download**](https://github.com/boktai1000/MountJournalEnhanced-builds/releases/download/2.58.1-build.1/MountJournalEnhanced-2.58.1-build.1.zip) · Jan 01, 2027, 04:57 UTC · [all builds](https://github.com/boktai1000/MountJournalEnhanced-builds/releases)

Official [2.58.1](https://github.com/exochron/MountJournalEnhanced/releases/tag/2.58.1) + 1 fix

**Fixes in this build**
- [favorites-button-in-combat.patch](https://github.com/boktai1000/MountJournalEnhanced-builds/blob/main/patches/favorites-button-in-combat.patch) Don't show the favorites button in combat

## Install and update

- instawow: `instawow install github:boktai1000/MountJournalEnhanced-builds`, from then on `instawow update`
- By hand: unzip `MountJournalEnhanced` into `_forever_\Interface\AddOns`
- Which build is loaded: `/run print(C_AddOns.GetAddOnMetadata("MountJournalEnhanced","X-Build"))`

## Settings

- **Build right now:** [Actions](https://github.com/boktai1000/MountJournalEnhanced-builds/actions/workflows/build.yml) > Run workflow
- **Leave a fix out or add one:** [edit build.yml](https://github.com/boktai1000/MountJournalEnhanced-builds/edit/main/.github/workflows/build.yml)

## Source and license

All credit for the addon goes to its author: [exochron/MountJournalEnhanced](https://github.com/exochron/MountJournalEnhanced). This build has the same license. [changes.patch](changes.patch) is everything that differs from the official version. Apart from that, only an `X-Build` line is added to the .toc file.
