# Streak Status
Last run on: 2027-01-01 02:06:26 UTC

```
trackedAt: 2027-01-01T02:06:25.032Z
verified: true
reason: Session credited 10 XP; streak complete for 2027-01-01.
streak: 1362 -> 1363 (delta 1)
xp: 53246 -> 53256 (delta 10)
lastExtendedDate: 2027-01-01
```

## Practice output tail

```text

> duolingo-bot@1.0.0 practice /home/runner/work/Duolingo-bot/Duolingo-bot
> pnpm run exec-script src/practice.ts


> duolingo-bot@1.0.0 exec-script /home/runner/work/Duolingo-bot/Duolingo-bot
> node --loader ts-node/esm --experimental-specifier-resolution=node src/practice.ts

(node:2435) ExperimentalWarning: `--experimental-loader` may be removed in the future; instead use `register()`:
--import 'data:text/javascript,import { register } from "node:module"; import { pathToFileURL } from "node:url"; register("ts-node/esm", pathToFileURL("./"));'
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2435) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[dotenv@17.2.3] injecting env (0) from .env -- tip: ⚙️  specify custom .env file path with { path: '/custom/path/.env' }
[dotenv@17.2.3] injecting env (0) from .env -- tip: ⚙️  suppress all logs with { quiet: true }
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🔑 add access controls to secrets: https://dotenvx.com/ops
Starting practice session...
Navigating to Words lesson...
Clicking Start button...
Session data captured
Idle iteration 25: url=https://www.duolingo.com/practice-hub/words/practice
Idle iteration 50: url=https://www.duolingo.com/practice-hub/words/practice
Challenge type: match
Solving Pair: "seventy" <-> "setenta"
Solving Pair: "in particular" <-> "en particular"
Solving Pair: "ninety" <-> "noventa"
Solving Pair: "two thousand ten" <-> "dos mil diez"
Solving Pair: "eighty" <-> "ochenta"
Solved 5 tokens.
Challenge type: extendedListenMatch
Solving Self-Match: "too-challenge-tap-token"
Solving Self-Match: "tall-challenge-tap-token"
Solving Self-Match: "seventy-challenge-tap-token"
Solving Self-Match: "ninety-challenge-tap-token"
Solving Self-Match: "disaster-challenge-tap-token"
Solving Self-Match: "cruise-challenge-tap-token"
Solving Self-Match: "ten-challenge-tap-token thousand two"
Solving Self-Match: "video-challenge-tap-token"
Solving Self-Match: "eighty-challenge-tap-token"
Solving Self-Match: "in particular-challenge-tap-token"
Solving Self-Match: "ball-challenge-tap-token"
Solving Self-Match: "agree-challenge-tap-token to"
Solving Self-Match: "silence-challenge-tap-token"
No active tokens found
Solved 13 tokens.
Challenge type: extendedMatch
Solving Pair: "two thousand ten" <-> "dos mil diez"
Solving Pair: "eighty" <-> "ochenta"
Solving Pair: "shape" <-> "forma"
Solving Pair: "ball" <-> "pelota"
Solving Pair: "bags" <-> "bolsas"
Solving Pair: "cabin" <-> "cabaña"
Solving Pair: "too" <-> "demasiado"
Solving Pair: "silence" <-> "silencio"
Solving Pair: "disaster" <-> "desastre"
Solving Pair: "nail" <-> "uña"
Solving Pair: "in particular" <-> "en particular"
Solving Pair: "copying" <-> "copia"
Solving Pair: "cruise" <-> "crucero"
Solving Pair: "tall" <-> "alto"
Solving Pair: "tail" <-> "cola"
Solving Pair: "seventy" <-> "setenta"
Solving Pair: "to agree" <-> "estar de acuerdo"
Solving Pair: "ninety" <-> "noventa"
Solving Pair: "video" <-> "video"
Solving Pair: "(you) make" <-> "haz"
Solving Pair: "(I) reign" <-> "reino"
Solved 21 tokens.
Challenge type: extendedMatch
Error in loop: locator.getAttribute: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('[data-test^="challenge challenge-"]').first()

    at getChallengeType (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:8:43)
    at async solveMatchChallenge (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:42:48)
    at async solveVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:29:16)
    at async file:///home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:87:37 {
  name: 'TimeoutError'
}
XP credited during session (53246 -> 53256). Session complete!
Session loop ended.
Session end. Streak: 1362, XP: 53246, lastExtended: 2026-12-31
Post-session streak: 1363, XP: 53256, lastExtended: 2027-01-01
✅ Session credited 10 XP; streak complete for 2027-01-01.
```
