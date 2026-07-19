# Tony Kus

**AI engineer in Stockholm. I build agentic systems for the case where being wrong is expensive.**

Every agent I ship has the same spine: it grounds its answer in real evidence, it
abstains and escalates instead of guessing, and its quality is measured by an
eval suite that fails the build when it regresses. That discipline comes from a
cybersecurity background — I think about permissions, audit trails and blast
radius before I think about the prompt.

### Selected work

**[CallSift](https://github.com/Tonyk91/callsift)** — finding the 0.01 % of AI voice-agent calls that went wrong
At a 0.01 % error rate the hard part is *finding* the failures, not fixing them: 65 bad calls in 650 000. Nineteen cheap signals per call rank them so that reviewing the top 2 % finds 64 % of failures — a 32× lift over random review. Includes a rulebook encoding Swedish debt-collection law and a barge-in model that catches breaches created by truncation. `Python · scikit-learn · CI-gated`

**[ConnectAI](https://github.com/Tonyk91/connectai)** — a support agent that refuses rather than guesses · [live demo](https://huggingface.co/spaces/tonyk91/connectai)
Hybrid retrieval with reranking behind an evidence gate: it cites its source when it answers and escalates when it lacks grounds. Hit Rate@5 1.00, MRR 0.971, refusal-accuracy 1.00. `Python · Chroma + BM25 · Claude · FastAPI · Docker`

**[TraceForge](https://github.com/Tonyk91/traceforge)** — access control inside the retriever · [live demo](https://huggingface.co/spaces/tonyk91/traceforge)
Multi-step agent over MCP tools where clearance is enforced *before* ranking, with an evidence gate that abstains: zero leakage across classification boundaries in verification. `Python · MCP · hybrid RAG · Kubernetes`

**[EvalOps](https://github.com/Tonyk91/evalops)** — the reliability layer that keeps a failure rate low
An eval suite that runs on every push and fails the build on regression against a committed baseline, emitting structured traces: latency, cost, retrieval scores, every gate trip. Built because "the agent seems better now" is not an engineering claim.

**[InspectIQ](https://github.com/Tonyk91/inspectiq)** — document intelligence with a human gate in front of money
Parses real invoices into line items and flags irregularities — duplicate charges, VAT errors, totals that don't add up — with human approval required before any consequential output.

### Working with

`Python` `SQL` `TypeScript` · agent design, tool use, MCP, RAG patterns · eval-harness design and regression gating in CI · Docker, Kubernetes, GitHub Actions, Terraform, AWS, Azure

CompTIA Security+ · AWS Certified Cloud Practitioner

Stockholm, Sweden · [zibevo.se](https://zibevo.se) · tony.kus91@gmail.com
