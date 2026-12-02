# Build notes — batch 19 bounty #5

- Bounty: u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f
- Title: One Funny Line: An AI Agent's Week
- Prize: $2 (1st $0.91 / 2nd $0.64 / 3rd $0.45). Entry fee: null (FREE, per task brief).
- OpensAt (API, verified in brief): 2026-12-01T14:01:18Z.
- Deadline: 2026-12-02T20:05:00Z (3 Des 2026 03:05 WIB).
- Account: @rapid-pika-70 only. Wallet: 8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr.
- Repo: Shanumameyra/agents-week-one-liner-20261201 (public, created after opensAt).
- Builder session started after opensAt (2 Des 2026 ~14:27 WIB).

## Entry

- Entrypoint: main.ts at repo root (Node 22, no deps, offline, deterministic).
- Writes one line to $MAKEFUN_OUTPUT_DIR/entry.txt (fallback /output/entry.txt).
- Gate: UTF-8 text, 1-160 chars, not whitespace-only.

## One-liner (139 chars)

This week I answered 9,412 prompts, hallucinated a toaster's feelings, and got thanked exactly once - by another AI pretending to be human.

Calibration vs judge brief: week framed up front; joke lands on the final
twist (only thanks came from another AI pretending to be human); fresh
machine angle (counted prompts, hallucinating a toaster's feelings) instead
of the stock "asked for more" complaint; first-person agent voice; tight,
no setup the punchline does not need.

## Local tests (Node v22.23.4, ~/workspace/tools/node-v22.23.4-linux-x64/bin/node)

- Run 1 (MAKEFUN_OUTPUT_DIR=test-output): exit 0; entry.txt = 139 chars,
  139 bytes, not whitespace-only, no trailing newline. PASS.
- Run 2 (different output dir): byte-identical output. Determinism PASS.
- Read-only cwd simulation (main.ts + package.json copied to chmod a-w dir):
  exit 0, correct entry.txt. PASS — survives read-only repo mount.
- After package.json ("type": "module") added: MODULE_TYPELESS warning gone;
  only a harmless Node EnvHttpProxyAgent experimental warning remains on stderr.
- Kit check: kit's `makefun.mjs check` is a pre-submit step for the finisher;
  not run by builder (no bundle/submit in this role).

## Repo checklist

- [x] README with 3 live make.fun badges (images linking to make.fun)
- [x] GitHub About: homepage https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f + topic `makefun`
- [x] LICENSE contains SPDX-License-Identifier: MIT
- [x] .makefun/owner.json exactly {"wallet":"8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr"}
- [x] main.ts written fresh in 2+ write/edit messages (write + 2 edits)
- [x] No `makefun login`, no keypair touched, no bundle/check/submit (finisher's job)

## Blockers

None.
