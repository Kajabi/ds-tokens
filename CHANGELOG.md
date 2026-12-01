## 2.2.0 (2026-12-01)

### Features 🚀

- **styles:** change --pine-border-radius-sm to 8px to match pds-box ([a0cfdbb](https://github.com/Kajabi/ds-tokens/commit/a0cfdbb))

### ❤️ Thank You

- Quinton Jason

## 2.1.0 (2026-11-30)

### Features 🚀

- **styles:** add --pine-border-radius-xs (4px) ([21e9ecb](https://github.com/Kajabi/ds-tokens/commit/21e9ecb))

### ❤️ Thank You

- Quinton Jason

## 2.0.1 (2026-11-13)

### Bug Fixes 🐛

- separate de-emphasized-but-active text tokens from disabled, and bring them to AA contrast ([3d8bc36](https://github.com/Kajabi/ds-tokens/commit/3d8bc36))

### ❤️ Thank You

- Quinton Jason

# 2.0.0 (2026-10-08)

### Features 🚀

- **styles:** repoint accent semantic tokens to the neutral primary ramp ([809ef4a](https://github.com/Kajabi/ds-tokens/commit/809ef4a))
- ⚠️  **styles:** use core palette refs for accent tokens ([e750039](https://github.com/Kajabi/ds-tokens/commit/e750039))
- **styles:** add subtle and solid chip sentiment tokens ([#57](https://github.com/Kajabi/ds-tokens/pull/57))

### Bug Fixes 🐛

- **styles:** emit outline.focus into the dark theme block ([722e482](https://github.com/Kajabi/ds-tokens/commit/722e482))
- **styles:** invert danger-disabled tokens for dark theme ([b6d06ed](https://github.com/Kajabi/ds-tokens/commit/b6d06ed))
- **styles:** invert info/success/warning-disabled tokens for dark theme ([c46dc1e](https://github.com/Kajabi/ds-tokens/commit/c46dc1e))

### ⚠️  Breaking Changes

- **styles:** color.accent.*, color.text.accent.* and the composites

### ❤️ Thank You

- Cursor Agent @cursoragent
- Phillip Lovelace
- Quinton Jason

## 1.4.2 (2026-09-23)

### Bug Fixes 🐛

- normalize Inter letter spacing at the token source ([0d81b51](https://github.com/Kajabi/ds-tokens/commit/0d81b51))
- **styles:** repoint focus-ring token from purple to neutral grey ([#51](https://github.com/Kajabi/ds-tokens/pull/51))
- **typography:** point heading composites at corrected letter-spacing roles ([975381d](https://github.com/Kajabi/ds-tokens/commit/975381d))

### ❤️ Thank You

- Cursor Agent @cursoragent
- Sam Croswell

## 1.4.1 (2026-07-20)

### Bug Fixes 🐛

- emit literal font-family keywords in typography tokens instead of bogus var() refs ([43e7993](https://github.com/Kajabi/ds-tokens/commit/43e7993))

### Documentation 📄

- add architecture decision records for token design ([13e2ece](https://github.com/Kajabi/ds-tokens/commit/13e2ece))
- address ADR review and add CDN, output, prefix, and lint-mappings ADRs ([a9f2259](https://github.com/Kajabi/ds-tokens/commit/a9f2259))
- add CONTRIBUTING and versioning policy for token contributors ([8ef4539](https://github.com/Kajabi/ds-tokens/commit/8ef4539))
- cross-link Token Studio / Figma authoring path in CONTRIBUTING ([b690bfc](https://github.com/Kajabi/ds-tokens/commit/b690bfc))

### ❤️ Thank You

- Quinton Jason

## 1.4.0 (2026-06-03)

### Features 🚀

- add color-background-overlay token for modal surfaces ([789de7d](https://github.com/Kajabi/ds-tokens/commit/789de7d))

### Bug Fixes 🐛

- **release:** add publish-only workflow and npm auth for release step ([101d38e](https://github.com/Kajabi/ds-tokens/commit/101d38e))
- **release:** pass npm dist-tag to publish-only step ([8273ffd](https://github.com/Kajabi/ds-tokens/commit/8273ffd))
- **release:** pass npm tag via env to avoid workflow injection ([0351152](https://github.com/Kajabi/ds-tokens/commit/0351152))

### ❤️ Thank You

- Quinton Jason

## 1.3.0 (2026-05-29)

### Features 🚀

- publish motion duration and easing tokens ([c1de679](https://github.com/Kajabi/ds-tokens/commit/c1de679))

### Bug Fixes 🐛

- emit motion reduced-motion block from Style Dictionary format ([349dcbe](https://github.com/Kajabi/ds-tokens/commit/349dcbe))

### ❤️ Thank You

- Quinton Jason

## 1.2.0 (2026-05-13)

### Features 🚀

- **chip:** add dark-mode tokens ([da19bf7](https://github.com/Kajabi/ds-tokens/commit/da19bf7))

### Bug Fixes 🐛

- use KAJABI_CI_GH_TOKEN to match org bot convention ([5260f6b](https://github.com/Kajabi/ds-tokens/commit/5260f6b))
- **FLEX-3032:** make kajabi_products.css fully self-contained; drop pine-core.css dependency ([1e63667](https://github.com/Kajabi/ds-tokens/commit/1e63667))
- **release:** use kajabi-github-actions PAT to bypass branch protection ([40eacf2](https://github.com/Kajabi/ds-tokens/commit/40eacf2))
- **release:** pin origin remote to PAT to bypass branch protection ([#38](https://github.com/Kajabi/ds-tokens/pull/38))
- **release:** drop redundant checkout that wiped PAT auth ([#39](https://github.com/Kajabi/ds-tokens/pull/39))
- **styles:** strip duplicate Pine tokens from kajabi_products.css (FLEX-3032) ([3e9f211](https://github.com/Kajabi/ds-tokens/commit/3e9f211))
- **transform:** keep auto-generated banner at line 1 in kajabi_products.css ([12304a0](https://github.com/Kajabi/ds-tokens/commit/12304a0))

### ❤️ Thank You

- Paul Simpson @prsimp
- Quinton Jason

## 1.1.2 (2026-05-06)

### Bug Fixes 🐛

- use KAJABI_CI_GH_TOKEN to match org bot convention ([5260f6b](https://github.com/Kajabi/ds-tokens/commit/5260f6b))
- **FLEX-3032:** make kajabi_products.css fully self-contained; drop pine-core.css dependency ([1e63667](https://github.com/Kajabi/ds-tokens/commit/1e63667))
- **release:** use kajabi-github-actions PAT to bypass branch protection ([40eacf2](https://github.com/Kajabi/ds-tokens/commit/40eacf2))
- **release:** pin origin remote to PAT to bypass branch protection ([06f815a](https://github.com/Kajabi/ds-tokens/commit/06f815a))
- **release:** drop redundant checkout in setup that wiped PAT auth ([d77c603](https://github.com/Kajabi/ds-tokens/commit/d77c603))
- **styles:** strip duplicate Pine tokens from kajabi_products.css (FLEX-3032) ([3e9f211](https://github.com/Kajabi/ds-tokens/commit/3e9f211))
- **transform:** keep auto-generated banner at line 1 in kajabi_products.css ([12304a0](https://github.com/Kajabi/ds-tokens/commit/12304a0))

### ❤️ Thank You

- Paul Simpson
- Quinton Jason

## 1.1.1 (2026-04-29)

### Bug Fixes 🐛

- **tokens:** update brand dark mode token to grey-050 ([21bac0b](https://github.com/Kajabi/ds-tokens/commit/21bac0b))

### ❤️ Thank You

- Quinton Jason

## 1.1.0 (2026-04-27)

### Features 🚀

- **tokens:** update semantic heading tokens to use Inter ([889693a](https://github.com/Kajabi/ds-tokens/commit/889693a))

### ❤️ Thank You

- Quinton Jason

## 1.0.8 (2026-04-21)

### Bug Fixes 🐛

- update to alert color link ([0ea0551](https://github.com/Kajabi/ds-tokens/commit/0ea0551))
- **alert:** add dark mode support for alert component ([5ef8368](https://github.com/Kajabi/ds-tokens/commit/5ef8368))
- **alert:** resolve catch ([a2932ee](https://github.com/Kajabi/ds-tokens/commit/a2932ee))
- **border-radius:** add semantic border radius tokens ([72dc2f6](https://github.com/Kajabi/ds-tokens/commit/72dc2f6))

### ❤️ Thank You

- Quinton Jason

## 1.0.7 (2026-03-04)

### Bug Fixes 🐛

- add site-brand semantic token overrides for member-facing pages ([04553a1](https://github.com/Kajabi/ds-tokens/commit/04553a1))
- add before the build ([d24f460](https://github.com/Kajabi/ds-tokens/commit/d24f460))

### ❤️ Thank You

- Quinton Jason

## 1.0.6 (2026-01-12)

### Bug Fixes 🐛

- add kajabi products brand ([742fc8f](https://github.com/Kajabi/ds-tokens/commit/742fc8f))
- add dark kp to theme ([2cac9d8](https://github.com/Kajabi/ds-tokens/commit/2cac9d8))

### ❤️ Thank You

- Quinton Jason

## 1.0.5 (2026-01-08)

### Bug Fixes 🐛

- add token mapping script ([4dc368b](https://github.com/Kajabi/ds-tokens/commit/4dc368b))

### Documentation 📄

- update lint mappings to readme ([37dbbea](https://github.com/Kajabi/ds-tokens/commit/37dbbea))

### ❤️ Thank You

- Quinton Jason

## 1.0.4 (2026-01-05)

### Bug Fixes 🐛

- remove dev version ([701cd43](https://github.com/Kajabi/ds-tokens/commit/701cd43))
- fix version ([eac3f86](https://github.com/Kajabi/ds-tokens/commit/eac3f86))
- update brand color token from mercury to grey ([#21](https://github.com/Kajabi/ds-tokens/pull/21))

### ❤️ Thank You

- Phillip Lovelace
- Quinton Jason

## 1.0.3 (2025-12-11)

### Bug Fixes 🐛

- restore JSON token exports to dist/tokens ([c547a3d](https://github.com/Kajabi/ds-tokens/commit/c547a3d))

### ❤️ Thank You

- Quinton Jason

## 1.0.2 (2025-12-10)

### Bug Fixes 🐛

- update primary hover dark mode color ([788151e](https://github.com/Kajabi/ds-tokens/commit/788151e))
- update error message text from red 600 rto red 500 ([1fedf2a](https://github.com/Kajabi/ds-tokens/commit/1fedf2a))
- build generated tokens ([8ffe1b7](https://github.com/Kajabi/ds-tokens/commit/8ffe1b7))

### ❤️ Thank You

- Kajabi Bot @dev-kjbot
- Quinton Jason

## 1.0.1 (2025-12-08)

### Bug Fixes 🐛

- remove divider and test versions ([de1e01f](https://github.com/Kajabi/ds-tokens/commit/de1e01f))
- add missing version ([ee68d64](https://github.com/Kajabi/ds-tokens/commit/ee68d64))

### ❤️ Thank You

- Quinton Jason

# 1.0.0 (2025-12-01)

This was a version bump only, there were no code changes.

## 0.3.2-0 (2025-12-01)

### Bug Fixes 🐛

- remove prefers media query in favor of data theme ([c81313a](https://github.com/Kajabi/ds-tokens/commit/c81313a))

### ❤️ Thank You

- Quinton Jason

## 0.3.1 (2025-11-26)

### Bug Fixes 🐛

- update config to handle dark mode ([0601501](https://github.com/Kajabi/ds-tokens/commit/0601501))
- removed in favor of dev workflow ([b4a54c4](https://github.com/Kajabi/ds-tokens/commit/b4a54c4))
- restructure token sets and variables ([7ee2602](https://github.com/Kajabi/ds-tokens/commit/7ee2602))
- update token file structure ([dc86bb9](https://github.com/Kajabi/ds-tokens/commit/dc86bb9))
- combined dark and light into single file ([7e8c330](https://github.com/Kajabi/ds-tokens/commit/7e8c330))
- add typography and other tokens to semantic ([c4c0c0c](https://github.com/Kajabi/ds-tokens/commit/c4c0c0c))
- add semantic tokens ([441690c](https://github.com/Kajabi/ds-tokens/commit/441690c))
- update component tokens ([f065121](https://github.com/Kajabi/ds-tokens/commit/f065121))
- restructure token set to only nest semantic light and dark ([4e9c324](https://github.com/Kajabi/ds-tokens/commit/4e9c324))
- added typography ([cffb48f](https://github.com/Kajabi/ds-tokens/commit/cffb48f))
- updated transform to match new token structure ([8e0f0e7](https://github.com/Kajabi/ds-tokens/commit/8e0f0e7))
- add missing semantic tokens ([2542221](https://github.com/Kajabi/ds-tokens/commit/2542221))
- resolve typography tokens not having semantic tokens ([c5b6841](https://github.com/Kajabi/ds-tokens/commit/c5b6841))
- add semantic brand token ([4c55af1](https://github.com/Kajabi/ds-tokens/commit/4c55af1))
- add letter spacing ([3b0c844](https://github.com/Kajabi/ds-tokens/commit/3b0c844))
- add semantic brand ([84c3b58](https://github.com/Kajabi/ds-tokens/commit/84c3b58))
- add component files ([d587b9e](https://github.com/Kajabi/ds-tokens/commit/d587b9e))
- add dark mode border tokens ([f1c405a](https://github.com/Kajabi/ds-tokens/commit/f1c405a))
- add border dark mode tokens ([136b2af](https://github.com/Kajabi/ds-tokens/commit/136b2af))

### Styles 🎨

- add dark mode tokens ([aec6d88](https://github.com/Kajabi/ds-tokens/commit/aec6d88))

### ❤️ Thank You

- Kajabi Bot @dev-kjbot
- Quinton Jason

## 0.3.0 (2025-11-17)

This was a version bump only, there were no code changes.

## 0.2.1 (2025-11-17)

### Bug Fixes 🐛

- update config to handle dark mode ([ce1e73e](https://github.com/Kajabi/ds-tokens/commit/ce1e73e))
- removed in favor of dev workflow ([7f35eba](https://github.com/Kajabi/ds-tokens/commit/7f35eba))

### Styles 🎨

- add dark mode tokens ([1ead130](https://github.com/Kajabi/ds-tokens/commit/1ead130))

### ❤️ Thank You

- Kajabi Bot @dev-kjbot
- Quinton Jason

## 0.2.0 (2025-10-06)

### Features 🚀

- **z-index:** add z-index tokens and semantic variables ([#12](https://github.com/Kajabi/ds-tokens/pull/12))

### ❤️ Thank You

- Phillip Lovelace

## 0.1.1 (2025-07-23)

### Bug Fixes 🐛

- add semantic background token for app background ([0220802](https://github.com/Kajabi/ds-tokens/commit/0220802))

### ❤️ Thank You

- Quinton Jason

## 0.1.0 (2025-05-13)

### Features 🚀

- **alert:** add alert component tokens ([#5](https://github.com/Kajabi/ds-tokens/pull/5))

### ❤️ Thank You

- Phillip Lovelace

## 0.0.3 (2025-04-23)

### Bug Fixes 🐛

- **line-height:** remove the calculation fomr line-height.body ([4cc666c](https://github.com/Kajabi/ds-tokens/commit/4cc666c))

### ❤️ Thank You

- Julian Skinner

## 0.0.2 (2025-04-23)

This was a version bump only, there were no code changes.

## 0.0.2-dev.0 (2025-04-23)

### Bug Fixes 🐛

- add base token files to distributed package ([067e6f6](https://github.com/Kajabi/ds-tokens/commit/067e6f6))

### Documentation 📄

- update both the root and styles readme files ([#3](https://github.com/Kajabi/ds-tokens/pull/3))

### ❤️ Thank You

- Julian Skinner @ju-Skinner

## 0.0.1 (2025-04-22)

### Documentation 📄

- update readme ([#2](https://github.com/Kajabi/ds-tokens/pull/2))
- update package.json with author and description ([c776bc2](https://github.com/Kajabi/ds-tokens/commit/c776bc2))

### ❤️ Thank You

- Julian Skinner @ju-Skinner
