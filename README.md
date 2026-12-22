# Offline Robot Manual Assistant (RAG)

A fully offline question-answering assistant for robot service manuals. It retrieves
manual pages and answers with page citations using a small language model (3B,
4-bit) run locally with Ollama.

## Demo
TODO: screenshot or short GIF of 3 questions and answers

## How it works
PDF -> page text (PyMuPDF) -> chunks (300 words, 50 overlap) -> embeddings (bge-small)
-> hybrid retrieval (vector + exact-match) -> SLM answer with [p.N] citations

## Manual used
Universal Robots e-Series Service Handbook (TODO: exact version, SW 5.xx).
Link: TODO. PDF not included. Citations use PDF page indices, which are 6 higher
than the page numbers printed on the manual's pages.

## Evaluation
50 questions written/reviewed by me (TODO: how many were model-drafted and human-reviewed):
20 spec lookup, 15 troubleshooting, 10 procedure, 5 unanswerable.

| Model | Retrieval hit@k | Citation correct | Accuracy (correct) | Hallucinated on unanswerable | Median latency |
|---|---|---|---|---|---|
| Qwen2.5 3B | TODO | TODO | TODO | TODO | TODO |
| Llama 3.2 3B | TODO | TODO | TODO | TODO | TODO |
| Phi-3 mini | TODO | TODO | TODO | TODO | TODO |

## Failure analysis
TODO: 3-5 concrete failures (question, what the model said, why it failed). Include:
flowchart/figure pages that text extraction can't read, omitted safety warnings,
and any wrong citations.

## Limitations
Text-only extraction; one manual; small question set; single grader.

## Run it
TODO: Colab link or steps
