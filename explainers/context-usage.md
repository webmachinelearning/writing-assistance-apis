# Explainer: Context Usage and Context Window for Writing Assistance APIs

## Problem Description

The Writing Assistance APIs (`Summarizer`, `Writer`, and `Rewriter`) currently expose only `inputQuota` and `measureInputUsage()` to inspect input limits. Following W3C TAG feedback ([w3ctag/design-reviews#1093](https://github.com/w3ctag/design-reviews/issues/1093)), the sibling [Prompt API](https://github.com/webmachinelearning/prompt-api) (`LanguageModel`) adopted `contextUsage`, `contextWindow`, and `measureContextUsage()`.

Leaving the Writing Assistance APIs with only `inputQuota` and `measureInputUsage()` creates two pain points for web developers:

*   **Inconsistent Naming and Mental Model:** Developers using both `LanguageModel` and Writing Assistance APIs must track two different vocabularies (`contextWindow` / `contextUsage` / `measureContextUsage()` vs. `inputQuota` / `measureInputUsage()`).
*   **No Visibility Into Creation-Time Context Overhead:** Implementations may prefill system instructions and creation-time `sharedContext` into the model's context window during `create()`. Today, developers have no way to inspect how much of the context window is already occupied at creation time, or to measure the incremental token cost of a per-call input separately from that fixed session baseline.

## Proposal: `contextWindow`, `contextUsage`, and `measureContextUsage()`

Add `contextWindow`, `contextUsage`, and `measureContextUsage()` to `Summarizer`, `Writer`, and `Rewriter` to align with `LanguageModel`, while keeping `inputQuota` and `measureInputUsage()` unchanged for backwards compatibility.

### IDL Changes

```webidl
interface Summarizer {
  // ... existing members

  Promise<double> measureInputUsage(
    DOMString input,
    optional SummarizerSummarizeOptions options = {}
  );
  readonly attribute unrestricted double inputQuota;

  Promise<double> measureContextUsage(
    DOMString input,
    optional SummarizerSummarizeOptions options = {}
  );
  readonly attribute double contextUsage;
  readonly attribute unrestricted double contextWindow;
};

interface Writer {
  // ... existing members

  Promise<double> measureInputUsage(
    DOMString input,
    optional WriterWriteOptions options = {}
  );
  readonly attribute unrestricted double inputQuota;

  Promise<double> measureContextUsage(
    DOMString input,
    optional WriterWriteOptions options = {}
  );
  readonly attribute double contextUsage;
  readonly attribute unrestricted double contextWindow;
};

interface Rewriter {
  // ... existing members

  Promise<double> measureInputUsage(
    DOMString input,
    optional RewriterRewriteOptions options = {}
  );
  readonly attribute unrestricted double inputQuota;

  Promise<double> measureContextUsage(
    DOMString input,
    optional RewriterRewriteOptions options = {}
  );
  readonly attribute double contextUsage;
  readonly attribute unrestricted double contextWindow;
};
```

*   **`contextWindow`:** The total input context window capacity available for operations on this instance (measured in implementation-defined units, typically model tokens). May be `+Infinity` if the implementation has no fixed limit. Has the same value as `inputQuota`.
*   **`contextUsage`:** The portion of `contextWindow` consumed during `create()` by implementation-defined system instructions and `sharedContext`. This value is nonnegative, finite, `<= contextWindow`, and `0` when `contextWindow` is `+Infinity`. Because Writing Assistance operations are stateless across calls, `contextUsage` remains constant for the lifetime of the instance (unlike `LanguageModel`, where `contextUsage` grows across prompts and responses).
*   **`measureContextUsage(input, options)`:** Asynchronously returns the *incremental* context usage required for executing a call with `input` and per-call `options.context`, excluding the creation-time `contextUsage`. The returned value is nonnegative and finite (`0` when `contextWindow` is `+Infinity`), and is defined so that checking `session.contextUsage + await session.measureContextUsage(input, options) <= session.contextWindow` aligns with the quota limit enforced during execution.

## Relationship to `inputQuota` and `measureInputUsage()`

To avoid breaking existing callers of shipped `Summarizer`, `inputQuota` and `measureInputUsage()` retain their existing semantics alongside the new members:

| Member | Semantics | Quota Check Pattern |
| :--- | :--- | :--- |
| `contextWindow` | Total context window capacity (same value as `inputQuota`). | — |
| `contextUsage` | Creation-time overhead (system instructions + `sharedContext`); constant across calls. | `session.contextUsage <= session.contextWindow` |
| `measureContextUsage(input, options)` | **Incremental** per-call usage (excludes `contextUsage`). Matches `LanguageModel.measureContextUsage()`. | `session.contextUsage + await session.measureContextUsage(input, options) <= session.contextWindow` |
| `inputQuota` *(legacy)* | Total context window capacity (same value as `contextWindow`). | — |
| `measureInputUsage(input, options)` *(legacy)* | **Total** usage for executing the call (includes `contextUsage`). | `await session.measureInputUsage(input, options) <= session.inputQuota` |

Because tokenization is not always strictly additive across prompt boundaries (e.g., byte-pair encoding merges between prefilled context and per-call input), implementations computing `measureContextUsage()` from total prompt usage clamp `totalUsage - contextUsage` at `0`.

## Examples

### Showing Live Context Usage in a UI

`contextUsage` lets a page show fixed session overhead immediately after `create()`, and update the meter incrementally as the user edits their input:

```js
const summarizer = await Summarizer.create({
  sharedContext: "Technical engineering design documents for a browser engine.",
  type: "key-points",
});

meterEl.max = summarizer.contextWindow;
meterEl.value = summarizer.contextUsage;

textbox.addEventListener("input", async () => {
  const inputUsage = await summarizer.measureContextUsage(textbox.value);
  const totalUsage = summarizer.contextUsage + inputUsage;
  meterEl.value = totalUsage;
  submitButton.disabled = totalUsage > summarizer.contextWindow;
});

submitButton.addEventListener("click", async () => {
  outputEl.textContent = await summarizer.summarize(textbox.value);
  // Stateless: summarizer.contextUsage is unchanged after summarize().
});
```

### Avoiding Unnecessary Measurement Round-Trips

As with `measureInputUsage()`, `measureContextUsage()` requires a round-trip to the underlying model. If a page plans to invoke `summarize()`, `write()`, or `rewrite()` unconditionally, catching `QuotaExceededError` directly avoids an extra measurement pass:

```js
try {
  outputEl.textContent = await summarizer.summarize(articleText);
} catch (e) {
  if (e.name === "QuotaExceededError") {
    console.error(`Input too large: ${e.requested} / ${e.quota} tokens.`);
  }
}
```

## Alternatives Considered

### Expose only `contextWindow` and `contextUsage` (omit `measureContextUsage()`)
Without `measureContextUsage()`, developers coming from the Prompt API would naturally write `session.contextUsage + await session.measureInputUsage(input) <= session.contextWindow`. Because `measureInputUsage()` already includes `contextUsage`, that pattern would double-count `contextUsage` and report misleadingly high usage.

### Change `measureInputUsage()` to return incremental usage
`Summarizer` has already shipped with `measureInputUsage()` returning total usage compared directly against `inputQuota`. Changing its return semantics in place would silently break existing callers (especially those with a non-empty `sharedContext`) by under-reporting usage against `inputQuota`.

### Have `inputQuota` report remaining capacity (`contextWindow - contextUsage`)
Making `inputQuota` represent remaining capacity while `contextWindow` represents total capacity would make the two attributes diverge on the same object and break existing callers comparing total `measureInputUsage()` against `inputQuota`.

## Privacy and Security Considerations

`contextUsage`, `contextWindow`, and `measureContextUsage()` follow the same privacy model as existing `inputQuota`, `measureInputUsage()`, and `LanguageModel.measureContextUsage()`:

*   Token counts are returned as opaque implementation-defined numbers without exposing tokenizer vocabularies, raw token IDs, or model weights.
*   `contextUsage` reflects only options supplied by the calling page (`sharedContext` and creation options) together with implementation-defined framing overhead.
*   Per-session `contextWindow` and `contextUsage` are only readable after a page has successfully created a session via `create()`, which is already gated by permissions policy and download-time user activation.

## Related Discussions

*   [webmachinelearning/writing-assistance-apis#109](https://github.com/webmachinelearning/writing-assistance-apis/issues/109) — Add `contextUsage` and `contextWindow` to match Prompt API
*   [w3ctag/design-reviews#1093](https://github.com/w3ctag/design-reviews/issues/1093) — TAG design review feedback on context window naming
*   [Prompt API explainer](https://github.com/webmachinelearning/prompt-api) — `LanguageModel.contextUsage`, `contextWindow`, and `measureContextUsage()`
