# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン / Windows 11, run natively with `scripts/dev.sh`, index `aie-index-gemini`）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：gemini-3.5-flash-lite (`prompt=e8bc154203bc`)

## 質問と判定

<!-- 必要なだけ行を足します。 -->

All 22 questions were sent in a new thread each, before the change. The judgments below are for the run before the change.

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 第8回の品質ゲートの段階0と段階1の違いは？ | ○ | Correct, cites the Lecture 8 slides and exercise material |
| 2 | 演習用のブランチを作り直したいときのコマンドは？ | ○ | Correct commands from the Lecture 8 exercise material |
| 3 | 第8回の演習で MLflow の画面を見るためのサーバーを起動するコマンドは？ | △ | Command has a broken space (`sqlite:/// .cache/...`); the same space is already in the indexed chunk, so it comes from ingestion |
| 4 | 第8回の宿題（基礎）では、予備のモデルとして何を使う？ | ○ | gemini-3.1-flash-lite, cited |
| 5 | 第8回の退行ケースは何件で、どの回から作られている？ | ○ | 3 cases from Lectures 1–3, cited |
| 6 | 第7回の宿題は、基礎・実装・発展のどれか1つをやれば完了？ | × | Lecture 7 homework chunk ("4 つを順に実施") not retrieved; the keyword "第7回" hit Lecture 8 slides, so it answered with the Lecture 8 rule |
| 7 | 第7回の演習で使う AWS の SSO のプロファイル名は？ | × | Profile name is not in the index; it gave the SSO session name (AIE-SSO) as the profile name, with no citation |
| 8 | 第7回で作った AWS のリソースを片付けるにはどうする？ | ○ | Follows the Lecture 7 cleanup slide, cited |
| 9 | 第8回のゲートの段階1で使う判定ルールを教えて | × | The exercise chunk with the 4 rules (出典・検索・検索エラーなし・根拠の回) was not retrieved; answered only "stop if one case fails" |
| 10 | 第5回の Tree と Graph はどう使い分ける？ | ○ | Correct, cites the Lecture 5 materials |
| 11 | 第3回と第5回の演習の違いは？ | △ | Outline is right, but Lecture 3/5 materials were not retrieved and it cited only the Lecture 2 slides |
| 12 | 第1回で説明された AI エンジニアリングの5つの工程は？ | ○ | Correct 5 steps (from the Lecture 8 recap slide) |
| 13 | LoRA では何を固定して、何を学習する？ | △ | Content correct and labeled as general knowledge, but the Lecture 2 slide with the answer exists; "LoRA" only returned Lecture 8 chunks |
| 14 | 宿題の締切はいつまで？ | △ | Said "one week after the lecture"; the Student Guide row (next lecture day, 17:00 JST) was not retrieved |
| 15 | 宿題はどの場合に完了になる？ | ○ | Any one level, cited |
| 16 | Gemini API で 429 エラーが出たらどうすればいい？ | ○ | Wait and retry, check the limit, cites the Lecture 2 exercise material |
| 17 | 第4回の評価で、LLM による採点（ジャッジ）を使うときに気をつけることは？ | ○ | Biases and splitting the rubric, cites Lecture 4 |
| 18 | 第6回で自分で作った MCP のツールがエージェントに表示されないときは？ | ○ | Register the tool, check with `--list-tools`, cites Lecture 6 |
| 19 | 最終課題は何人のチームで取り組む？ | ○ | Individual, cites the final assignment overview |
| 20 | 第8回のゲートの終了コード 0 と 1 はそれぞれ何を意味する？ | ○ | 0 = pass, 1 = fail, cited |
| 21 | Codespaces を停止する方法は？ | ○ | Stop Current Codespace, cites the Lecture 1 exercise material |
| 22 | 第7回の演習で terraform plan の結果を保存して apply するコマンドは？ | △ | `tfplan` is not in the index; it said so and gave the general `plan -out` / `apply` commands |

- 原因がありそうなところ（一言）：Mostly retrieval. In 5 of the 8 failures the material with the answer is in the index, but the chunk was not returned, so the answer was built from other lectures (often Lecture 8, which mentions many earlier lectures and is matched by keywords like "第7回" or "LoRA").
- 失敗の分類と件数：
  - Before the change: ○ 14, △ 5, × 3
  - Retrieval: the right chunk exists but was not returned (6, 9, 11, 13, 14): 5 (× 2, △ 3)
  - Materials: the answer is not in the index (7, 22): 2 (× 1 answered as if it were a fact with no citation, △ 1 said it was not found and labeled the general answer)
  - Ingestion: the text in the index is broken (3, a space inside `sqlite:///.cache/...`): 1 (△)

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：The number of chunks each search tool returns, from 5 to 3. In `apps/demo-api/src/main.py` I passed `top_k=3` to `SqliteKeywordRetriever` and `SqliteVectorRetriever` (the default in `sqlite_retriever.py` is 5). The model, system prompt, index and questions stayed the same.
- 比べた質問：All 22 questions, sent again in the same order after the change.
- 変更前の回答（要点）とトレースの `prompt=`：`prompt=e8bc154203bc`. ○ 14 / △ 5 / × 3. Total 241.7 s (median 10.3 s), input 274,467 tokens, output 7,012 tokens, 38 search calls (about 7,200 input tokens per call).
- 変更後の回答（要点）とトレースの `prompt=`：`prompt=e8bc154203bc` (same). ○ 16 / △ 5 / × 1. Total 169.7 s (median 5.8 s), input 228,102 tokens, output 7,071 tokens, 42 search calls (about 5,400 input tokens per call).
- 違い（変わらなかった場合も、そのまま書く）：
  - Time went down by 30% (241.7 s → 169.7 s) and input tokens by 17% (274,467 → 228,102). Output tokens almost did not change (7,012 → 7,071).
  - × did not increase; it went from 3 to 1. Question 6 (Lecture 7 homework) and question 9 (the 4 stage-1 rules) became ○: with fewer results per search, the model searched again with other words and reached the right chunk. Question 13 (LoRA) went from △ to ○ for the same reason, now citing the Lecture 2 slide.
  - Some answers got worse. Question 10 (Tree and Graph) went from ○ to △: the only chunk it used was a transcript that is not shown as a citation, so the answer had no citation. Question 7 (AWS SSO profile name) stayed ×, because the name is not in the index.
  - The number of search calls went up a little (38 → 42), so part of the token saving is used by extra searches.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- 仮説（実装・発展）：Most input tokens come from the chunks returned by the search tools (5 full blocks per call; the per-call difference after the change suggests about 900 tokens each). Most answers only use 1 or 2 of them, and the failures are about the right chunk not being returned at all, not about having too few chunks. So returning 3 chunks instead of 5 should reduce the input tokens and the time without increasing ×. The risk is that a question that needs the 4th or 5th chunk loses it.
- 結果（発展は、秒数かトークン数の前後も）：
  - Before (top_k=5): ○ 14 / △ 5 / × 3, 241.7 s, input 274,467, output 7,012 tokens.
  - After (top_k=3): ○ 16 / △ 5 / × 1, 169.7 s, input 228,102, output 7,071 tokens.
  - Time −30% and input tokens −17%, and × did not increase (3 → 1).
  - To see how much runs vary by themselves, I also ran all 22 questions a second time with the same settings (top_k=5). That run gave ○ 14 / △ 5 / × 3 again, but with 276.3 s and 325,710 input tokens (+14% time, +19% tokens compared with the first run), because the model made more searches (43 calls). So a difference of about 15–20% can come from randomness alone. The input tokens per search call are more stable: about 7,200 and 7,600 with 5 chunks, and about 5,400 with 3 chunks. This difference is bigger than the variation, so I think the token saving comes from the change.
- 気づき・疑問：
  - Fewer chunks did not lower quality here. It made the model search again with different words, and this fixed some retrieval failures. But it also adds search calls, so the saving per call (about −25%) is larger than the saving in total (−17%).
  - The time includes waiting for the API. Gemini returned many 503 errors ("high demand") during this work, and some runs had to retry, so the seconds are less reliable than the tokens. I counted a question as sent only when a new line appeared in `traces.jsonl`, because a 503 does not write a trace.
  - On Windows, the automatic reload after editing `main.py` did not replace the old worker process: the old process (top_k=5) kept answering on the same port. I noticed it because the trace still had 5 results per search, so I stopped all processes and started the server again before the real "after" run. Checking the trace for the number of results was the only way to see that the change was really applied.
  - The ingestion problem (a space inside the MLflow command) and the missing materials (AWS profile name, `tfplan`) cannot be fixed by the number of chunks; they need changes to the index or the materials.
