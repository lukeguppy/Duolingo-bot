# Streak Status
Last run on: 2026-12-11 11:51:48 UTC

```
trackedAt: 2026-12-11T11:51:46.803Z
verified: true
reason: Session credited 10 XP; streak complete for 2026-12-11.
streak: 1342 -> 1342 (delta 0)
xp: 52152 -> 52162 (delta 10)
lastExtendedDate: 2026-12-11
```

## Practice output tail

```text

> duolingo-bot@1.0.0 practice /home/runner/work/Duolingo-bot/Duolingo-bot
> pnpm run exec-script src/practice.ts


> duolingo-bot@1.0.0 exec-script /home/runner/work/Duolingo-bot/Duolingo-bot
> node --loader ts-node/esm --experimental-specifier-resolution=node src/practice.ts

(node:2564) ExperimentalWarning: `--experimental-loader` may be removed in the future; instead use `register()`:
--import 'data:text/javascript,import { register } from "node:module"; import { pathToFileURL } from "node:url"; register("ts-node/esm", pathToFileURL("./"));'
(Use `node --trace-warnings ...` to show where the warning was created)
(node:2564) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🔐 prevent building .env in docker: https://dotenvx.com/prebuild
[dotenv@17.2.3] injecting env (0) from .env -- tip: 📡 add observability to secrets: https://dotenvx.com/ops
[dotenv@17.2.3] injecting env (0) from .env -- tip: 🔐 prevent committing .env to code: https://dotenvx.com/precommit
Starting practice session...
Navigating to Words lesson...
Clicking Start button...
Session data captured
Idle iteration 25: url=https://www.duolingo.com/practice-hub/words/practice
Idle iteration 50: url=https://www.duolingo.com/practice-hub/words/practice
Challenge type: match
Solving Pair: "math" <-> "matemáticas"
Solving Pair: "to review" <-> "repasar"
Solving Pair: "in a group" <-> "en grupo"
Solving Pair: "kind of" <-> "un poco"
Solving Pair: "classmate" <-> "compañero"
Solved 5 tokens.
Start/Review button detected mid-session; starting next round.
Error in loop: locator.click: Timeout 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: /START|REVIEW/i })
    - locator resolved to <button dir="ltr" lang="en" translate="no" aria-disabled="true" data-test="review-challenge-tap-token to" class="_2wryV _3fmUm _2V6ug _1ursp _7jW2t notranslate _3ZtW_ _2O7Ua _3U5_i _1YHBP _3Ymqr">…</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
      - waiting 100ms
    58 × waiting for element to be visible, enabled and stable
       - element is not enabled
     - retrying click action
       - waiting 500ms

    at /home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:131:39 {
  name: 'TimeoutError'
}
Challenge type: extendedListenMatch
Solving Self-Match: "tuna-challenge-tap-token"
Solving Self-Match: "math-challenge-tap-token"
Solving Self-Match: "kind of-challenge-tap-token"
Solving Self-Match: "angel-challenge-tap-token"
Solving Self-Match: "classmate-challenge-tap-token"
Solving Self-Match: "bargain-challenge-tap-token"
Solving Self-Match: "sand-challenge-tap-token"
Solving Self-Match: "gel-challenge-tap-token"
Solving Self-Match: "caffeine-challenge-tap-token"
Solving Self-Match: "animal-challenge-tap-token"
Solving Self-Match: "review-challenge-tap-token to"
Solving Self-Match: "symptom-challenge-tap-token"
Solving Self-Match: "a group-challenge-tap-token in"
No active tokens found
Solved 13 tokens.
Start/Review button detected mid-session; starting next round.
Error in loop: locator.click: Timeout 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: /START|REVIEW/i })
    - locator resolved to <button dir="ltr" lang="en" translate="no" aria-disabled="true" data-test="review-challenge-tap-token to" class="_2wryV _3fmUm _2V6ug _1ursp _7jW2t notranslate _3ZtW_ _2O7Ua _3U5_i _1YHBP _3Ymqr">…</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
      - waiting 100ms
    58 × waiting for element to be visible, enabled and stable
       - element is not enabled
     - retrying click action
       - waiting 500ms

    at /home/runner/work/Duolingo-bot/Duolingo-bot/src/practice.ts:131:39 {
  name: 'TimeoutError'
}
Challenge type: extendedMatch
Solving Pair: "in a group" <-> "en grupo"
Solving Pair: "gel" <-> "gel"
Solving Pair: "caffeine" <-> "cafeína"
Solving Pair: "in shape" <-> "en forma"
Solving Pair: "animal" <-> "animal"
Solving Pair: "classmate" <-> "compañero"
Solving Pair: "math" <-> "matemáticas"
Solving Pair: "to review" <-> "repasar"
Solving Pair: "angel" <-> "ángel"
Solving Pair: "tuna" <-> "atún"
Solving Pair: "bargain" <-> "ganga"
Solving Pair: "let's" <-> "preguntar"
Solving Pair: "ordered" <-> "pedido"
Solving Pair: "urgent" <-> "urgente"
Solving Pair: "sand" <-> "arena"
Solving Pair: "watermelons" <-> "sandías"
Solving Pair: "symptom" <-> "síntoma"
Solving Pair: "kind of" <-> "un poco"
Solving Pair: "leaf" <-> "hoja"
Solving Pair: "escape" <-> "escapar"
Solving Pair: "comedy" <-> "comedia"
Solved 21 tokens.
Challenge type: extendedMatch
XP credited during session (52152 -> 52162). Session complete!
Session loop ended.
Session end. Streak: 1342, XP: 52152, lastExtended: 2026-12-11
Post-session streak: 1342, XP: 52162, lastExtended: 2026-12-11
✅ Session credited 10 XP; streak complete for 2026-12-11.
```
