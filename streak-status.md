# Streak Status
Last run on: 2026-12-02 14:31:35 UTC

```
trackedAt: 2026-12-02T14:31:33.474Z
verified: true
reason: Session credited 10 XP; streak complete for 2026-12-02.
streak: 1332 -> 1333 (delta 1)
xp: 51782 -> 51792 (delta 10)
lastExtendedDate: 2026-12-02
```

## Practice output tail

```text

> duolingo-bot@1.0.0 practice /home/runner/work/Duolingo-bot/Duolingo-bot
> pnpm run exec-script src/practice.ts


> duolingo-bot@1.0.0 exec-script /home/runner/work/Duolingo-bot/Duolingo-bot
> node --loader ts-node/esm --experimental-specifier-resolution=node src/practice.ts

(node:2372) ExperimentalWarning: `--experimental-loader` may be removed in the future; instead use `register()`:
--import 'data:text/javascript,import { register } from "node:module"; import { pathToFileURL } from "node:url"; register("ts-node/esm", pathToFileURL("./"));'
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2372) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🛠️  run anywhere with `dotenvx run -- yourcommand`
[dotenv@17.2.3] injecting env (0) from .env -- tip: ✅ audit secrets and track compliance: https://dotenvx.com/ops
[dotenv@17.2.3] injecting env (0) from .env -- tip: ⚙️  suppress all logs with { quiet: true }
Starting practice session...
Navigating to Words lesson...
Clicking Start button...
Session data captured
Challenge type: match
Solving Pair: "hair" <-> "pelo"
Solving Pair: "nephew" <-> "sobrino"
Solving Pair: "who" <-> "quiénes"
Solving Pair: "niece" <-> "sobrina"
Solving Pair: "skinny" <-> "flaco"
Solved 5 tokens.
Challenge type: extendedListenMatch
Solving Self-Match: "skinny-challenge-tap-token"
Solving Self-Match: "design-challenge-tap-token"
Solving Self-Match: "past-challenge-tap-token"
Solving Self-Match: "nephew-challenge-tap-token"
Solving Self-Match: "door-challenge-tap-token"
Solving Self-Match: "review-challenge-tap-token to"
Solving Self-Match: "sun-challenge-tap-token"
Solving Self-Match: "center-challenge-tap-token"
Solving Self-Match: "niece-challenge-tap-token"
Solving Self-Match: "who-challenge-tap-token"
Solving Self-Match: "raise-challenge-tap-token to"
Solving Self-Match: "hair-challenge-tap-token"
Solving Self-Match: "being-challenge-tap-token human"
No active tokens found
Solved 13 tokens.
Challenge type: extendedMatch
Solving Pair: "who" <-> "quiénes"
Solving Pair: "past" <-> "pasado"
Solving Pair: "design" <-> "diseño"
Solving Pair: "door" <-> "puerta"
Solving Pair: "to review" <-> "repasar"
Solving Pair: "skinny" <-> "flaco"
Solving Pair: "niece" <-> "sobrina"
Solving Pair: "nephew" <-> "sobrino"
Solving Pair: "wedding" <-> "boda"
Solving Pair: "rushed" <-> "apurado"
Solving Pair: "butterfly" <-> "mariposa"
Solving Pair: "to raise" <-> "criar"
Solving Pair: "sun" <-> "sol"
Solving Pair: "human being" <-> "humano"
Solving Pair: "Mexican" <-> "mexicano"
Solving Pair: "hair" <-> "pelo"
Solving Pair: "center" <-> "centro"
Solving Pair: "shorts" <-> "shorts"
Solving Pair: "clinic" <-> "clínica"
Solving Pair: "campus" <-> "campus"
Solving Pair: "stand" <-> "renunciar"
Solved 21 tokens.
Challenge type: extendedMatch
Error in loop: locator.getAttribute: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('button[data-test*="-challenge-tap-token"]').nth(7)

    at getVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/token.ts:16:29)
    at async solveMatchChallenge (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:43:31)
    at async solveVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:29:16)
    at async file:///home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:87:37 {
  name: 'TimeoutError'
}
XP credited during session (51782 -> 51792). Session complete!
Session loop ended.
Session end. Streak: 1332, XP: 51782, lastExtended: 2026-12-01
Post-session streak: 1333, XP: 51792, lastExtended: 2026-12-02
✅ Session credited 10 XP; streak complete for 2026-12-02.
```
