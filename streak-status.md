# Streak Status
Last run on: 2026-12-20 01:30:43 UTC

```
trackedAt: 2026-12-20T01:30:41.822Z
verified: true
reason: Session credited 10 XP; streak complete for 2026-12-20.
streak: 1351 -> 1351 (delta 0)
xp: 52711 -> 52721 (delta 10)
lastExtendedDate: 2026-12-20
```

## Practice output tail

```text

> duolingo-bot@1.0.0 practice /home/runner/work/Duolingo-bot/Duolingo-bot
> pnpm run exec-script src/practice.ts


> duolingo-bot@1.0.0 exec-script /home/runner/work/Duolingo-bot/Duolingo-bot
> node --loader ts-node/esm --experimental-specifier-resolution=node src/practice.ts

(node:2414) ExperimentalWarning: `--experimental-loader` may be removed in the future; instead use `register()`:
--import 'data:text/javascript,import { register } from "node:module"; import { pathToFileURL } from "node:url"; register("ts-node/esm", pathToFileURL("./"));'
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2414) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[dotenv@17.2.3] injecting env (0) from .env -- tip: ⚙️  write to custom object with { processEnv: myObject }
[dotenv@17.2.3] injecting env (0) from .env -- tip: 📡 add observability to secrets: https://dotenvx.com/ops
[dotenv@17.2.3] injecting env (0) from .env -- tip: ⚙️  specify custom .env file path with { path: '/custom/path/.env' }
Starting practice session...
Navigating to Words lesson...
Clicking Start button...
Session data captured
Idle iteration 25: url=https://www.duolingo.com/practice-hub/words/practice
Idle iteration 50: url=https://www.duolingo.com/practice-hub/words/practice
Challenge type: match
Solving Pair: "don’t you think" <-> "no crees"
Solving Pair: "grandmother" <-> "abuela"
Solving Pair: "nice" <-> "simpático"
Solving Pair: "husband" <-> "esposo"
Solving Pair: "wife" <-> "esposa"
Solved 5 tokens.
Challenge type: extendedListenMatch
Solving Self-Match: "wife-challenge-tap-token"
Solving Self-Match: "I'm translating-challenge-tap-token"
Solving Self-Match: "restaurants-challenge-tap-token"
Solving Self-Match: "grandmother-challenge-tap-token"
Solving Self-Match: "copy-challenge-tap-token"
Solving Self-Match: "super-challenge-tap-token"
Solving Self-Match: "don’t think-challenge-tap-token you"
Solving Self-Match: "honest-challenge-tap-token"
Solving Self-Match: "society-challenge-tap-token"
Solving Self-Match: "avenue-challenge-tap-token"
Solving Self-Match: "husband-challenge-tap-token"
Solving Self-Match: "debate-challenge-tap-token"
Solving Self-Match: "nice-challenge-tap-token"
No active tokens found
Solved 13 tokens.
Challenge type: extendedMatch
Solving Pair: "nice" <-> "simpático"
Solving Pair: "aunt" <-> "tía"
Solving Pair: "I'm translating" <-> "traduzco"
Solving Pair: "society" <-> "sociedad"
Solving Pair: "repellent" <-> "repelente"
Solving Pair: "husband" <-> "esposo"
Solving Pair: "honest" <-> "honesto"
Solving Pair: "innocent" <-> "inocente"
Solving Pair: "super" <-> "súper"
Solving Pair: "avenue" <-> "avenida"
Solving Pair: "don’t you think" <-> "no crees"
Solving Pair: "search" <-> "búsqueda"
Solving Pair: "to see" <-> "ver"
Solving Pair: "grandmother" <-> "abuela"
Solving Pair: "copy" <-> "fotocopia"
Solving Pair: "wife" <-> "esposa"
Solving Pair: "to teach" <-> "enseñar"
Solving Pair: "history" <-> "historia"
Solving Pair: "debate" <-> "debate"
Solving Pair: "restaurants" <-> "restaurante"
Solving Pair: "here" <-> "acá"
Solved 21 tokens.
Challenge type: extendedMatch
Error in loop: locator.getAttribute: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('button[data-test*="-challenge-tap-token"]').nth(2)

    at getVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/token.ts:16:29)
    at async solveMatchChallenge (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:43:31)
    at async solveVisibleTokens (/home/runner/work/Duolingo-bot/Duolingo-bot/src/utils/solver.ts:29:16)
    at async file:///home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:87:37 {
  name: 'TimeoutError'
}
XP credited during session (52711 -> 52721). Session complete!
Session loop ended.
Session end. Streak: 1351, XP: 52711, lastExtended: 2026-12-20
Post-session streak: 1351, XP: 52721, lastExtended: 2026-12-20
✅ Session credited 10 XP; streak complete for 2026-12-20.
```
