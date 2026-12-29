# 第3回 解答

## 演習

- 第1回（素のLLM）とエージェントの回答の違い： 
- `--trace` で見えたツール呼び出し（ツール名と引数）： 
    [tool call]   make_quiz({'lecture': 2})
    [tool return] make_quiz -> {"question": "What is \"ランク（LoRAのr）\"? Explain it in your own words.", "answer": "LoRAで使う低ランク行列の大きさを決めるハイパーパラメータ。大きいほど表現…

- 1つの質問での LLM 呼び出し回数（`requests`）： twice
- 追加したツールと、docstring に書いた説明：def make_quiz(lecture: int) -> str:
    """Pick one term from the given lecture and
    return a review question and its answer.
    Use when asked for a review question,
    e.g. “Give me a review question on Lecture 2”.
    """

## 宿題

- 取り組んだレベル：実装
- やったこと： build save_learning_log
- 結果：it went successful
- 気づき・疑問：
    - the doctstring must be explicit as "When the user asks to save, record, or create a learning log, call save_learning_log before writing the final answer. Never say it was saved unless the tool was called." or it fails to use the tool. 
    - also, not only adding a tool but needs some more extra implmentations as:
               - from pydantic_ai import Agent, DeferredToolRequests, DeferredToolResults, ToolDenied
        - agent.tool_plain(tools.save_learning_log, requires_approval=True)
        - agent = Agent(instructions=INSTRUCTIONS, output_type=[str, DeferredToolRequests])
            - DeferredToolRequests: Pydantic AI returns when a run stops because a tool call needs your approval. "Deferred" means "postponed": the model has asked for the tool, but it hasn't run yet.
        - also, add function to ask for the approval
            <pre><code>
            def ask_approval(requests: DeferredToolRequests) -> DeferredToolResults:
                """Ask the user about each tool call that is waiting for approval."""
                results = DeferredToolResults()
                for call in requests.approvals:
                    print(f"\n[approval needed] {call.tool_name}")
                    for name, value in call.args_as_dict().items():
                        print(f"  {name}: {value}")
                    if input("Save this? [y/N] ").strip().lower() == "y":
                        results.approvals[call.tool_call_id] = True
                    else:
                        results.approvals[call.tool_call_id] = ToolDenied("The user chose not to save.")
                return results
