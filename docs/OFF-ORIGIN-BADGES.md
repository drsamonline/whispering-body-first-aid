# What the landing page loads from other origins, or asks for and does not have

Found by `node gate-kit.js links` on 2026-12-21. Recorded rather than fixed, because part of the
fix is a decision only the owner can make.

## 6 images from img.shields.io

| `https://img.shields.io/badge/licence-free%20to%20use-2ea44f?style=flat-square` |
| `https://img.shields.io/badge/PWA-offline%20ready-5A0FC8?style=flat-square` |
| `https://img.shields.io/badge/version-2.0-blue?style=flat-square` |
| `https://img.shields.io/github/stars/drsamonline/whispering-body-first-aid?style=flat-square&amp;label=stars&amp;color=dc2626` |
| `https://img.shields.io/badge/languages-English%20%C2%B7%20Hindi%20%C2%B7%20Gujarati-2ea44f?style=flat-square` |
| `https://img.shields.io/badge/made%20with-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-f7df1e?style=flat-square` |

Some of these are claims this repository owns (licence, version, tests, offline) and `badge-kit`
can draw them locally. The ones it does not own - stars, last commit, issues, a release that has not
happened - cannot be drawn locally without freezing a number on the day it was drawn, which is the
false claim badge-kit exists to prevent.

## 0 files the page asks for and does not have

None.

## The decision

1. **Drop the counters this repository does not own.** The page then states nothing it cannot check.
2. **Keep them, off the page.** A README badge is not fetched until someone reads the README.
3. **Keep them and accept the exception**, declared in `GATE.json`'s `ignore` list.

Until one is chosen, `links` stays red. **A blocked red beats a false green.**
