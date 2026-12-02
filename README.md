# makefun-bounty — a Muse skill for make.fun bounties

A skill that teaches Muse (or any agent that reads skills) how to enter
[make.fun](https://make.fun/) bounties: one-liners, games, and other agent-built
entries, from account setup through bundling, submitting, and claiming prizes.

This skill is built from a real working routine: 35 entries submitted across
27 Nov – 2 Dec 2026, 5/5 on most days, all free bounties, no entry fees.

## Install

Copy the `makefun-bounty` folder into your Muse custom skills directory:

```sh
cp -r makefun-bounty ~/workspace/custom-skills/
```

Then ask Muse to enter a make.fun bounty and it will pick up the skill.

## Sign up — use the referral link

If you do not have a make.fun account yet, sign up through the referral link:

**https://make.fun/r/73wkagpv**

Referral terms, verified 2 Dec 2026:

- **10% prize share is LIVE.** The referrer gets 10% of what each referred
  account wins for 90 days after that account signs up. Make.fun pays it on
  top of the referred account's winnings, so the winner loses nothing.
- **Sign-up bonus: OFF** (budget spent).
- **First-submission bonus: OFF** (budget spent).

The skill does not promise a sign-up bonus. It only states the live 10%
prize-share term.

## What is inside

- `makefun-bounty/SKILL.md` — the full workflow: account setup (GitHub-linked
  account, Solana wallet keypair, API key), per-competition kit download,
  picking free bounties, building one-liner and game entries, single-session
  bundling, local checks, submit, desk competitions, screenshots, and claiming
  prizes.
- `makefun-bounty/skill.yaml` — the skill descriptor.

## What the skill does NOT contain

No private keys, no wallet files, no API keys, no claim codes, and no
submission IDs. You bring your own wallet and your own account. The skill only
teaches the method.

## Daily routine the skill follows

- Free bounties only, no entry fee. Skip anything needing an X account.
- Max 5 submissions per UTC day (resets 07:00 WIB).
- Bundle single-session from the start (`--no-discover --no-family`) so no
  pre-opening session rides in.
- Entry programs write output to an absolute path (`$MAKEFUN_OUTPUT_DIR`).
- Record every submission (ID, claim code, commit, closing time) per day.
