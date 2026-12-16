# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 passed (3/3, pass rate 1.00, citation rate 1.00). STEP 2 failed (all 3 cases failed the "出典" and "根拠の回" rules, pass rate 0.00, citation rate 0.00, exit code 1). STEP 3 passed (3/3, exit code 0).
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：Comparing the STEP 1 run with the "出典の指示なし" run, the only condition that changed was `instructions_sha` (b922c00126d0 → f5b3ae3f5037); apart from `git_dirty` becoming True, everything else was the same. The model (gemini-3.5-flash-lite), tools, index and evaluation set did not change. In the trace, the output of `search_materials` still contained the lecture and page number (for example `"lecture": 3, "page": 12`), so retrieval was returning what is needed for a citation. Even so, the answers stopped adding citations in the "第N回・PDF p.N" format and only said things like "第1回資料によると…" or "講義資料によると…". The cause was not retrieval but removing the one line of the instructions that asks for citations.
- 気づき・疑問：All 29 tests passed, so the tests alone cannot notice that the citations disappeared. In stage 0, "ベースラインから変わったもの" showed "行動（ツール）" and "物差し（評価セット）" in addition to "指示". The tools changed because `make_quiz` was registered in the Lecture 3 exercise. The evaluation set changed because the file was checked out on Windows with CRLF line endings, which changed its fingerprint (c30b872a05e2 → ce592f0082d8) even though the content is the same. When comparing by fingerprint, the line-ending policy (for example with .gitattributes) also needs to be fixed. The time per question was longer than the baseline (2.6 s on average): 7 to 9 s on average, and once a 503 made the gate wait 30 seconds and retry.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：I put `lectures/08/gate.yml` in `lec08` as `.github/workflows/gate.yml` and registered `GEMINI_API_KEY` as a repository secret for Actions in my fork. From `lec08` I created the branch `lec08-gate-test`, removed the same citation line as in STEP 2, pushed it, and opened a PR from `lec08-gate-test` to `lec08` inside my fork (#8). Then I undid the change with `git revert --no-edit HEAD`, pushed again, checked that the result changed, and closed the PR without merging.
- 結果：
  - The first run, before the secret was registered, passed (✓). Only stage 0 ran (29 tests passed), and stage 1 was skipped with the warning that `GEMINI_API_KEY` is not registered as an Actions secret. Without the key, even the bad change that removes the citation instruction gets through.
  - After registering the secret and re-running the job, it failed (✗). Stage 0 passed with 29 tests and showed "ベースラインから変わったもの: 指示、行動（ツール）". In stage 1, all three cases (lec01-5steps, lec02-lora, lec03-loop) failed with "出典 ✗" and "根拠の回 ✗", pass rate 0.00 and citation rate 0.00, and the job ended with `Process completed with exit code 1`.
  - After the revert and push, it passed again (✓). All three cases passed in stage 1 (pass rate 1.00, citation rate 1.00). A 503 appeared twice, but the gate waited 30 seconds, retried and finished (stage 1 took 1 min 34 s).
  - On Actions (Linux), "物差し（評価セット）" did not appear as a change. It only appeared when I ran the exercise on Windows, which confirms that it was a fingerprint difference caused by CRLF line endings.
- 気づき・疑問：
  - Since stage 1 is skipped and the check turns green when the secret is missing, if the gate is used as a required check it would be safer to make the job fail instead of only showing a warning when there is no key.
  - A workflow triggered by `pull_request` uses the `.github/workflows/gate.yml` from the PR branch. This means the person making the change could weaken the gate by editing the workflow or `data/eval/` inside the same PR. To prevent this, I found that you can set owners for `.github/workflows/` and `data/eval/` with `CODEOWNERS`, and use branch protection (or a ruleset) with "Require review from Code Owners" and `gate` as a required status check. Then a PR that changes the gate or the evaluation set cannot be merged without the owner's approval, and a PR with a failing gate cannot be merged either.
  - When the same key and model were used by Actions and locally at the same time, 503 errors and rate limits added waiting time and made each question slower. When comparing time in CI, it is better to avoid overlapping with other usage, or to treat time differences only as a reference.
