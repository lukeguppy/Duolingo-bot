# Streak Status
Last run on: 2026-12-26 02:41:47 UTC

```
trackedAt: 2026-12-26T02:41:46.022Z
verified: true
reason: Session credited 10 XP; streak complete for 2026-12-26.
streak: 1357 -> 1357 (delta 0)
xp: 52991 -> 53001 (delta 10)
lastExtendedDate: 2026-12-26
```

## Practice output tail

```text

> duolingo-bot@1.0.0 practice /home/runner/work/Duolingo-bot/Duolingo-bot
> pnpm run exec-script src/practice.ts


> duolingo-bot@1.0.0 exec-script /home/runner/work/Duolingo-bot/Duolingo-bot
> node --loader ts-node/esm --experimental-specifier-resolution=node src/practice.ts

(node:2438) ExperimentalWarning: `--experimental-loader` may be removed in the future; instead use `register()`:
--import 'data:text/javascript,import { register } from "node:module"; import { pathToFileURL } from "node:url"; register("ts-node/esm", pathToFileURL("./"));'
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2438) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🔐 encrypt with Dotenvx: https://dotenvx.com
[dotenv@17.2.3] injecting env (0) from .env -- tip: 📡 add observability to secrets: https://dotenvx.com/ops
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🔐 prevent building .env in docker: https://dotenvx.com/prebuild
Starting practice session...
Navigating to Words lesson...
Clicking Start button...
Session data captured
Idle iteration 25: url=https://www.duolingo.com/practice-hub/words/practice
Idle iteration 50: url=https://www.duolingo.com/practice-hub/words/practice
Challenge type: match
Solving Pair: "make the bed" <-> "hacer la cama"
Solving Pair: "calmly" <-> "con calma"
Solving Pair: "patience" <-> "paciencia"
Solving Pair: "lentils" <-> "lentejas"
Solving Pair: "dishwasher" <-> "lavavajillas"
Solved 5 tokens.
Challenge type: extendedListenMatch
Solving Self-Match: "dishwasher-challenge-tap-token"
Solving Self-Match: "red-challenge-tap-token"
Solving Self-Match: "move-challenge-tap-token"
Solving Self-Match: "baseball-challenge-tap-token"
Solving Self-Match: "patience-challenge-tap-token"
Solving Self-Match: "yesterday-challenge-tap-token"
Solving Self-Match: "podcast-challenge-tap-token"
Solving Self-Match: "bed-challenge-tap-token make the"
Solving Self-Match: "poet-challenge-tap-token"
Solving Self-Match: "stocking-challenge-tap-token"
Solving Self-Match: "rat-challenge-tap-token"
Solving Self-Match: "calmly-challenge-tap-token"
Solving Self-Match: "lentils-challenge-tap-token"
No active tokens found
Solved 13 tokens.
Challenge type: extendedMatch
Solving Pair: "patience" <-> "paciencia"
Solving Pair: "dishwasher" <-> "lavavajillas"
Solving Pair: "specter" <-> "fantasma"
Solving Pair: "stocking" <-> "media"
Solving Pair: "podcast" <-> "pódcast"
Solving Pair: "author" <-> "autor"
Solving Pair: "some" <-> "unos cuantos"
Solving Pair: "gym" <-> "gimnasio"
Solving Pair: "baseball" <-> "béisbol"
Solving Pair: "red" <-> "tinto"
Solving Pair: "criminal" <-> "criminal"
Solving Pair: "poet" <-> "poeta"
Solving Pair: "lentils" <-> "lentejas"
Solving Pair: "couple" <-> "pareja"
Solving Pair: "horror" <-> "de terror"
Solving Pair: "move" <-> "muevo"
Solving Pair: "yesterday" <-> "ayer"
Solving Pair: "rat" <-> "rata"
Solving Pair: "make the bed" <-> "hacer la cama"
Solving Pair: "calmly" <-> "con calma"
Solving Pair: "earring" <-> "arete"
Solved 21 tokens.
Challenge type: extendedMatch
Error in loop: locator.getAttribute: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('button[data-test*="-challenge-tap-token"]').nth(4)

    at getVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/token.ts:16:29)
    at async solveMatchChallenge (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:43:31)
    at async solveVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:29:16)
    at async file:///home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:87:37 {
  name: 'TimeoutError'
}
XP credited during session (52991 -> 53001). Session complete!
Session loop ended.
Session end. Streak: 1357, XP: 52991, lastExtended: 2026-12-26
Post-session streak: 1357, XP: 53001, lastExtended: 2026-12-26
✅ Session credited 10 XP; streak complete for 2026-12-26.
```
