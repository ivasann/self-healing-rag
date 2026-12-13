# Self-Healing RAG Pipeline

**Project status** — Design proposal. This repository currently contains documentation only. The workflow, evaluation suite and metrics below are planned.

The goal is to answer questions using evidence from retrieved documents. When the evidence is incomplete, the system should try a more specific search and stop after a fixed number of attempts.

## Proposed LangGraph workflow

1. Keep the original question unchanged. Start with the question as the search query.
2. Retrieve passages and retain their source IDs. Skip drafting if retrieval returns no evidence.
3. Draft an answer with a source ID for each factual claim.
4. Have a critic check each claim against the cited passage and identify any missing evidence.
5. Return a supported answer. Otherwise, use the missing evidence to refine the query, then retrieve again. After two retries, explain what the available documents cannot establish.

Use the same retry budget for empty results and unsupported drafts. Record the attempt count, source IDs and final outcome for evaluation. Avoid logging raw questions or document text.

## Example

A user asks whether a refund policy covers annual plans. The first search returns a passage about monthly plans. The critic flags the unsupported claim about annual plans. A second search targets annual subscriptions and refunds. If no passage addresses annual plans by the final attempt, the answer should say the policy is unclear and avoid promising a refund.

## Acceptance tests for the first implementation

| Fixture | Expected behavior |
| --- | --- |
| A passage directly supports the answer | Cite the passage and stop after one retrieval. |
| The first result is irrelevant and the second is sufficient | Refine the query once and cite the second result. |
| A draft cites a passage that does not support its claim | Reject the unsupported draft even when the source ID exists. |
| Every search returns empty results | Stop after three total searches and report insufficient evidence. |
| The query repeats without finding new evidence | Stop early and explain the gap. |

Start with deterministic retrieval and critic fixtures so the routing tests can run without provider keys. Measure supported answers, unsupported answers, abstentions and average retrieval attempts separately.
