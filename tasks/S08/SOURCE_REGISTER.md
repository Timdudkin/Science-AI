# S08 Gate 0 provenance (2026-12-04)
Common base 9404ee0629d665fe42cd67bd05e9ccf598f20303, Git tree 83e8f8cbe5ebc0e189862d38e0dbae9d26d6d04b (GitHub metadata). Main observed 315c17969486c0b8f23ac984914c99208df3ca0b, compare ahead 1/behind 0; five coordination paths only (CURRENT_STATE, ACCEPTED_BASELINE, LATEST, S08_START, STREAMS). Both design branches initially at common base, no open PR/issues at observation. Planning branch 7619aac0f4060ca5a29df9b533d32dec9ede825a is ancestor (ahead 3 at old SHA) of recovered 95f2ac3c7215013df5ac3e65822add9816708079. Do not move it.
## Normative pins: matched 13/13 against accepted registry and GitHub tree
AGENTS.md aba4c8f316f5e177a4c1f35d2f4cb501153ecb29
docs/PROJECT_VISION.md e9322e6be67e8a75006226f6a33fa93565a013c6
docs/REQUIREMENTS.md 9adbcab0ad881a4c2bfe969e3eeb69becb5c3d1d
specifications/S01/SPEC.md 9a0c7b99c0e8b523e5349a074a86da977a1b9110
docs/WORKFLOW.md a643e5e9e802cb276ff24081f030e6c46ef306d0
docs/TASK_PROTOCOL.md d0c49d02a8ebf2ae67bbbec99d5b79651dc8ed58
docs/MULTI_MODEL_REVIEW.md e83f18b7e9bc363cc5ddc0d2ef727d37e861ada2
decisions/ADR-018.md 294643b679ab17fb5e59ab4a6a562c77d50a6354
decisions/ADR-019.md 3767cd3bd6ea702b2295c99694fe175f260887cb
docs/ROADMAP.md 332eb41160794b21a15c6cf2d69bb363c56eeb0d
docs/OPEN_QUESTIONS.md 890637b991832b46ff6817d601050c4ea1baa4e4
tasks/S01/REVIEW_LEDGER.md 168e33e97c4b54ffdb23a2eab13b87c52e588aef
tasks/ADR-019/RESULT.md 3f6fd6d55098440ffc5e3d887a571f516cacd2f2
Git object identifiers from API; not independently recomputed cryptographically. Retrieved all named files, reviewed applicable portions of SPEC §0/4/7/9 and governance/current-state excerpts; large responses truncated in places, no claim of full line-by-line audit. Coordination docs read from main, not mutable normative substitutes.
## Prior materials (exact blob reuse, historical/unaccepted)
Source planning/S08/ at 95f2ac3c7215013df5ac3e65822add9816708079. Archives in tasks/S08/history/ (HANDOFF, FEASIBILITY, SCOPE, PARALLEL_DEVELOPMENT, START_PROMPT), specifications/S08/history/A0_PROTOCOL.md, prompts/S08/history/{A0_R1_PROMPT,R1_RELAY_SUPPLEMENT}.md, discussions/S08/history/R1_RESPONSE_01.md, audits/S08/history/R1_DISPOSITION_01.md. Original blob identities preserved; historical status labels not current. R1 response UNKNOWN author, incomplete contract-only evidence; no formal pass. See prior disposition for all 13 IDs.
## Public sources (metadata reconnaissance 2026-12-04)
https://huggingface.co/Qwen/Qwen3-0.6B-Base
https://huggingface.co/Qwen/Qwen3-1.7B-Base
https://huggingface.co/Qwen/Qwen2.5-0.5B
https://huggingface.co/HuggingFaceTB/SmolLM2-360M
https://huggingface.co/HuggingFaceTB/SmolLM2-135M
Cards report Apache-2.0; Qwen2.5-0.5B LICENSE also checked via public metadata. Pin revision, file checksums, licence/NOTICE and actual availability before admission. No weights downloaded. Prior literature references retained in archived FEASIBILITY and disposition; ACL abstracts rechecked https://aclanthology.org/2024.acl-long.296/ and https://aclanthology.org/2024.emnlp-main.444/ (conditional factual learning results, no evidence of matched small-GPU superiority). Colab FAQ https://research.google.com/colaboratory/faq.html confirms dynamic limited free resources; no reservation. No systematic literature search or full paper audit in this step.

## Current R1/R2 inputs and synthesis
Main 55c2e005da4db03e259db623f0ed5e356179e9c4 is ahead 5/behind 0 vs accepted base; changed only coordination paths (CURRENT_STATE, ACCEPTED_BASELINE, LATEST, R1_COMBINED, R1_RESPONSES, R2_COMBINED, R2_RESPONSES, S08_R1_COMMENTS, S08_R2_COMMENTS, S08_START, STREAMS). Rechecked 13/13 pins against base and main trees, GitHub metadata not independent hashing. Original sources copied by exact blob into scoped archives (R1/R2_RESPONSES, R1/R2_COMBINED, R1/R2_COMMENTS, STREAMS snapshot). S08 portions of both rounds and all S08 comments read; S02 not evaluated. Public abstract/card/PEFT metadata reconfirmed (see FEASIBILITY); no full paper review or model download. Prior v0.2 DESIGN/FEASIBILITY/task/ledger/result/source/handoff preserved by blob under history/pre-r2. All substantive input pins for pre-design captured in follow-up manifest; future implementation/data/roles/rights/env manifests not yet exist and cannot claim ADR-019 narrow merge exception for unknown dependencies.

## v0.4 input and transport
Main df7eca7a32d7e9dfea5c969fb4ab62d05cb11838: three full review/correction/cross-review records read, exact originals archived by blob. S01 §§4,5,7,9 verbatim with §§0,1,8 context, full ADR-018/019 in text packet; source text separated from commentary. Candidate metadata separate to avoid circular hash. No new literature verification or hardware measurement; GitHub object IDs not independent cryptographic rehash. 

## v0.5 sources
Main 1a0265762dd1b2eeb238d5c33d1ca6a88c896180: exact Claude advisory 1ce9b5c3a542ff43001cdf2e93f9d7318708136c and coordinator corrections 020d6a62dff34f4dc10154444cba639ee6ddfc75 read; v0.4 review disposition and transport index read, originals preserved. 13 normative pins unchanged at observed main/branch/base. No external literature review or new empirical source. Segmented audit packet includes exact applicable S01 §§0–5,7–9 (not §§6,10), full ADR-018/019, current full texts, previous review records and diff/pins. Object metadata not independent Git rehash; slices verified losslessly. No permission change.
