# Configuring Your RACHEL Proxy (`configs.yaml`)

This guide explains all the configuration settings available in `configs.yaml` in plain English. If you deploy this proxy to run your roleplay campaigns (using clients like JanitorAI or SillyTavern), you can tweak these settings to adjust memory limits, campaign pacing, background LLM models, and combat calculations.

---

## 💾 Section 1: Session State (`state`)
These settings control how the proxy stores the memory, inventory, and stats for your active campaigns.

### `num_states_to_track`
* **Type:** Integer (Whole Number)
* **Default:** `32`
* **What it does:** The number of recent turns the proxy remembers. Think of this as the number of **"autosave slots"** available per chat. If you edit messages or hit "Retry" on a turn within this limit, the proxy can restore your campaign state perfectly. If you exceed this limit, the oldest autosaves are cleaned up.

### `storage_dir`
* **Type:** Filepath/Text
* **Default:** `"data/states"`
* **What it does:** The folder on the server where campaign state JSON files are saved. Each session gets its own file. You rarely need to change this.

### `notes` (Working Memory to Future Self)
Guardrails for notes emitted via the `append_to_notes()` sandbox helper:
* `notes.max_calls_per_turn` (Integer, default `3`): Maximum times the LLM can call `append_to_notes` in a single turn.
* `notes.max_chars_per_note` (Integer, default `300`): Maximum characters per note. Longer notes are automatically truncated so execution never crashes.
* `notes.max_chars_per_turn` (Integer, default `500`): Combined character limit for all notes appended in a single turn.
* `notes.max_total_notes` (Integer, default `8`): Maximum number of active notes in the buffer. Uses FIFO (oldest note drops off when full). Notes are flushed whenever Plan mode successfully updates the roadmap.

---

## 🧪 Section 2: Sandbox Executions (`sandbox`)
These settings manage the calculations engine that runs game rules, dice rules, and attribute updates. **Note:** Sandbox execution is standardized entirely on the **V8 JavaScript engine**; the Python execution path is deprecated.

### `timeout_seconds`
* **Type:** Decimal Number
* **Default:** `8.0`
* **What it does:** The maximum number of seconds the proxy allows a math or battle calculation script to run before aborting it. This prevents broken scripts from hanging the game.

---

## 🔄 Section 3: Loop Orchestration (`langgraph`)
These settings manage how the agent handles complex multiple-step loops (e.g., rolling dice → calculating modifier → updating state → describing outcome).

### `max_iterations`
* **Type:** Integer (Whole Number)
* **Default:** `5`
* **What it does:** The maximum number of **tool-calling loops** the LLM can make in a single turn. For example, if combat requires calculating damage, rolling a save, and updating stats, the LLM might call tools 3 times in a row. This setting caps that at `5` to prevent the AI from getting stuck in an infinite loop and costing you extra API money.

---

## 🤖 Section 4: Main AI Model Settings (`llm`)
These settings define the primary AI model acting as the Game Master (GM) in your roleplays.

### `base_url`
* **Type:** URL/Text
* **Default:** `"https://openrouter.ai/api/v1/chat/completions"`
* **What it does:** The completion endpoint URL of your AI provider. Change this if you want to use a provider other than OpenRouter.

### `default_model`
* **Type:** Text
* **Default:** `"google/gemini-3.5-flash"`
* **What it does:** The default AI model the proxy falls back to if your chat client doesn't specify one.

### `include_reasoning`
* **Type:** Boolean (`true`/`false`)
* **Default:** `true`
* **What it does:** Whether to request "reasoning content" (the AI's inner thoughts/planning) from models that support it (such as DeepSeek R1 or Gemini). Recommended to keep as `true` to give you a window into the GM's logic.

### `reasoning_format`
* **Type:** Text
* **Default:** `"Open-Router"`
* **What it does:** The structure in which reasoning thoughts are received. Supported formats include: `Open-Router`, `OpenAI`, `Gemini`, `Anthropic`, `X.AI`, `Z.AI`, `DeepSeek`, or `custom`.

---

## 🎭 Section 5: Story Pacing & Memory updates (`orchestration`)
These settings control the automatic narrative planning, rolling summaries, and context management that keep the plot consistent and prevent the GM from forgetting older events.

### 🚀 1. Story Progression & History Compaction (`orchestration.progress`)
Settings for the main narrative generation node (Progress mode):

* **`summary_replace_actual_history`**: Boolean (`true`/`false`, default `true`).
  * When `false`, the entire chat history is forwarded on every LLM call.
  * When `true`, outgoing messages sent to the LLM are mirrored/compacted:
    - Message 0 (system character card) is always preserved at index 0.
    - The first $k$ messages (defined by `initial_num_msgs_to_include`, default `4`) are always preserved.
    - The last $m$ messages (defined by `last_num_msgs_to_include`, default `4`) as well as all messages after the latest summary (turns > `last_summary_turn`) up to the current turn's action and tool rounds are always preserved.
    - Historical messages between initial message $k$ and the recent tail end are omitted from the outgoing LLM payload, saving significant context tokens while retaining the rolling summary in the dynamic directive.
    - Overlapping indices between the initial and tail segments are automatically deduplicated to prevent duplicates when history is short (e.g., 6 messages).
* **`initial_num_msgs_to_include`**: Integer (default `4`). Number of initial non-system messages (after Message 0) preserved at the prefix of the outgoing messages stream.
* **`last_num_msgs_to_include`**: Integer (default `4`). Number of recent non-system messages preserved at the tail end of the outgoing messages stream.

### 📋 2. Story Planning Configuration (`orchestration.plan`)
Settings for the narrative planner node that updates your story roadmap checklist:

* **`trigger_type`**: Text (`"periodic"`, `"probabilistic"`, or `"disabled"`). How the planner decides it is time to update.
  * `"periodic"`: Triggers every fixed number of turns (set by `interval_turns`).
  * `"probabilistic"`: Triggers stochastically (chance set by `trigger_probability`).
  * `"disabled"`: The planner is never run.
* **`interval_turns`**: Integer. Trigger frequency if `trigger_type` is periodic (default `10` turns).
* **`trigger_probability`**: Decimal. Trigger chance if `trigger_type` is probabilistic (default `0.10` or 10%).
* **`initial_num_msgs_to_include`**: Integer. Number of initial non-system messages (after Message 0) preserved at the prefix of the outgoing messages stream (default `4`).
* **`max_retries`**: Integer. Maximum retry attempts on validation or JSON parsing errors (default `3`).
* **`max_item_length`**: Integer. Maximum character length allowed for each plan item's `description` and `remark` (default `720`).
* **`bundle_llm`**: **Deprecated/Removed**. All updates are now executed concurrently and synchronously prior to the narrative step using the node's own LLM settings (corresponding to `bundle_llm = false` behavior).
* **`llm.model`**: Text (or `null`). Model override for the story planner (default empty/`null`). When specified in config, it explicitly overwrites the model parameter from client requests for story planning. If empty (default), the planner uses the client request's `model`. If the client request also omits `model`, it falls back to a sensible default (`"deepseek/deepseek-v4.1-flash"` for OpenRouter, or the active provider's default model such as `"gpt-4o-mini"` for OpenAI).
* **`llm.base_url`**: Text. Completion URL override for the planner model.
* **`llm.include_reasoning`**: Boolean (`true`/`false`). Enable reasoning support for models that support it.
* **`llm.temperature`**: Decimal. Model sampling temperature (default `0.2` for logical, factual checklists).

### 📖 2. Narrative Summarization Configuration (`orchestration.summary`)
Settings for the summary node that compiles the rolling story recap:

* **`trigger_type`**: Text (`"periodic"`, `"probabilistic"`, or `"disabled"`). How the summarizer decides it is time to update.
  * `"periodic"`: Triggers every fixed number of turns (set by `interval_turns`).
  * `"probabilistic"`: Triggers stochastically (chance set by `trigger_probability`).
  * `"disabled"`: Summarization is never run.
* **`interval_turns`**: Integer. Trigger frequency if `trigger_type` is periodic (default `10` turns).
* **`trigger_probability`**: Decimal. Trigger chance if `trigger_type` is probabilistic (default `0.10` or 10%).
* **`initial_num_msgs_to_include`**: Integer. Number of initial non-system messages (after Message 0) preserved at the prefix of the outgoing messages stream (default `4`).
* **`bundle_llm`**: **Deprecated/Removed**. All updates are now executed concurrently and synchronously prior to the narrative step using the node's own LLM settings (corresponding to `bundle_llm = false` behavior).
* **`summary_target_words`**: Integer. Target word length for the summary block (default `200` words).
* **Summary Block Formatting**: Each incremental summary block is automatically stored and injected with the header prefix `Summary of Turn x to Turn y:\n<summary content>`, ensuring clear turn boundary context when referenced across turns and operating modes.
* **`llm.model`**: Text (or `null`). Model override for the summarizer (default empty/`null`). When specified in config, it explicitly overwrites the model parameter from client requests for summarization. If empty (default), the summarizer uses the client request's `model`. If the client request also omits `model`, it falls back to a sensible default (`"deepseek/deepseek-v4.1-flash"` for OpenRouter, or the active provider's default model).
* **`llm.base_url`**: Text. Completion URL override for the summarizer model.
* **`llm.include_reasoning`**: Boolean (`true`/`false`). Enable reasoning support.
* **`llm.temperature`**: Decimal. Model sampling temperature (default `0.2`).

### 🧹 3. State Cleanup Configuration (`orchestration.cleanup`)
Settings for the background cleanup node that validates game state constraints and prunes obsolete entries:

* **`trigger_type`**: Text (`"periodic"`, `"probabilistic"`, or `"disabled"`). Trigger mechanism.
* **`interval_turns`**: Integer. Trigger frequency if `trigger_type` is periodic (default `8` turns).
* **`trigger_probability`**: Decimal. Trigger chance if `trigger_type` is probabilistic (default `0.10` or 10%).
* **`initial_num_msgs_to_include`**: Integer. Number of initial non-system messages preserved at the prefix of the outgoing messages stream (default `4`).
* **`max_retries`**: Integer. Maximum retry attempts on validation or JavaScript execution errors (default `3`).
* **`llm.model`**: Text (or `null`). Model override for the cleanup node (default empty/`null`). When specified in config, it explicitly overwrites the model parameter from client requests for state cleanup. If empty (default), the cleanup node uses the client request's `model`. If the client request also omits `model`, it falls back to a sensible default (`"deepseek/deepseek-v4.1-flash"` for OpenRouter, or the active provider's default model).
* **`llm.base_url`**: Text. Completion URL override for cleanup model.
* **`llm.include_reasoning`**: Boolean (`true`/`false`). Enable reasoning support.
* **`llm.temperature`**: Decimal. Model sampling temperature (default `0.2`).

