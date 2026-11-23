# 第5回 解答

## 演習

- 回答モデル（実行時の`[model]`）：gemini-3.5-flash-lite
- 比較した質問：第2回の説明では、LoRAは何を固定し何を学習しますか？ QLoRAは何を加えますか？
- 対象資料（全文投入と他の方式で範囲が違う点も記録）：全文投入は全9資料・438ページ、ベクトル検索・Tree・Graphは第1〜3回の本講義214ページ

### 各方式の結果

| 方式 | 回答の要点・正しさ | 引用ページと根拠 | 時間（秒） | 入力／出力トークン数 | モデル応答回数 | 生成API推定費用（USD） |
|---|---|---|---|---|---|---|
| 全文投入 | ✓ 正確。元の重みを固定、差分（A・B）を学習、QLoRAは4bit圧縮を加える | 第2回・PDF p.51-52 | 2.61 | 117,025 / 180 | 1 | 0.004601 |
| ベクトル検索 | ✓ 正確。元の重みを固定、低ランク行列を学習、QLoRAは4bit圧縮 | 第2回・PDF p.51, p.52 | 3.02 | 3,027 / 179 | 2 | 0.001356 |
| Tree | ✓ 正確。より詳細な説明（付箋のイメージ、全体の1%未満のパラメータ） | 第2回・PDF p.52 | 5.42 | 9,214 / 329 | 5 | 0.003587 |
| Graph | ✓ 正確。元の重みを固定、低ランク行列の差分を学習、QLoRAは4bit圧縮 | 第2回・PDF p.51, p.52 | 3.10 | 5,775 / 237 | 2 | 0.002325 |

<!-- 未実行・算定不可の場合は、その旨を書いてください。質問を追加した場合は、質問ごとに表を分けてください。 -->

- 検索だけを実行して見つかったページと、その本文で確認できたこと：検索結果は正確に PDF p.51-52 を返した。p.52では「元の重みは固定し、小さな差分だけを学習する（LoRA）。さらに元の重みを4bitに圧縮する（QLoRA）」と明記されており、p.51ではLoRA・QLoRA・全体の比較表が示されていた
- `--trace`で見えたツール呼び出し（ツール名・引数・回数、Treeでたどった目次など）：ベクトル検索は search_materials を1回、Tree は browse_tree を5回（講義一覧→講義→章→ページ候補→指定ページの本文取得）、Graph は search_graph を1回呼び出した
- 取得した情報が足りなかった例、取得できたのに回答へ使えなかった例：全ての方式で必要な根拠（PDF p.51-52）を取得でき、正確な回答ができた。失敗例はなし
- 今回の用途に採用したい方式と、その理由・比較条件の限界：ベクトル検索を採用。理由：回答の正確さが最高で、コスト（$0.001356）と処理時間（3.02秒）が最小。Tree は詳細だが処理時間が長く、Graph は速いがToken数が多い。全文投入はToken数が114万超と極端に多い。ただし質問が単純だったため、複数ページにまたがる質問では方式による差が大きくなる可能性
- 気づき・疑問：ベクトル検索でモデル応答が2回なのは、最初の検索結果から次の検索が必要と判断したから。同じ質問でも回答の詳しさはTree > ベクトル検索 ≈ Graph。入力Token数の圧縮効率はGraph ＞ ベクトル検索 ＞ Tree だが、処理時間ではベクトル検索が優秀

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと（変更したファイル・設定・処理、または設計した取得方法）：
    - added "lec04-main", "lec05-main" to RAG_DOCUMENT_ID
    - added an instruction to answer in English on agent.py
- 比較した質問と、固定した条件（モデル・対象資料など）：
    - question: AIE_QUESTION='how can the catastrophic forgetting be addressed during fine-tuning? Does LoRA contribute to the prevention of the forgetting?"
    - controlled conditions: model & target documents
- 結果（変更前後の回答・根拠、`--trace`の出力、時間・トークン数・生成API推定費用など）：
    - full context
        - [time] 回答完了まで 4.44 秒（検索・埋め込みを含む）
        - [usage] 入力 117,036 tokens / 出力 268 tokens / モデル応答 1 回
        - [cost] 生成APIの推定コスト: $0.004825 USD（埋め込み・索引構築分は含まない）
    - RAG
        - lower on all the items
    - Graph
        - higher latency compared to full context & RAG but found the content that others did not find such as CPT mixing
    - Overall
        - Vector Search is 95% cheaper than Full-Context while providing the most detailed answer
        - Full-Context is fastest but wastes 38x more tokens (not scalable)
        - Graph provides discovery - found additional content on CPT mixing (p.48) that others didn't
- 改善した例と、残る失敗・制約：
    - changing top k to 7 from 5 allowed rag to find the insight similar to Graph
- 気づき・疑問：
    - graph rag is better for finding insight
