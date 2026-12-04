# D00 frozen candidate — ADR-016 / MVP clarification
Candidate: 8607fbd5756015615953c530fb417ee3ef14050d
Base: 11ed55f410101265496b999d7cec2b8d9c2d4b9c
Tree: e9b2941369d414c685a569744df7a1ec40ea8c2b
Scope: all candidate blobs except tasks/D00/REVIEW_LEDGER.md (mutable review metadata). This manifest and subsequent ledger-only changes are administrative metadata. Historic manifests/answers are archival evidence, not alternative candidates. Substantive changes since 6970ffdb613c15218e95e2f4e73d88ceda03c7cc: 16 files (plus intervening review metadata and previous manifest). All previous verdicts retained but no PASS inherited. RC2 and historical audits/discussions unchanged.
| Path | Git blob SHA | Bytes |
|---|---|---:|
| AGENTS.md | f8d89484b731d381221d6a11631aee227d1912da | 5932 |
| README.md | 396af9edd6b4c7a0b542000ba739e66cf89dc8ba | 1192 |
| audits/D00/5d8f1bd-Gemini-access.md | 10fffe6b0169b853919273320bb22b29d06a0126 | 3220 |
| audits/D00/5d8f1bd-Gemini-continuation.md | 13b68fc5fb35537040fbe3b7c801ec64fe312652 | 6075 |
| audits/D00/5d8f1bd-Gemini-final.md | d1506d3575ae7686b8c7e851874486706bb53fca | 3744 |
| audits/D00/5d8f1bd-Gemini-partial.md | 83e922ad252128f4611d527de4c135ea9feca5cc | 3423 |
| audits/D00/DeepSeek-4194c83.md | 50f425d1b66e72fa7ce77db38152a04f39743c17 | 4541 |
| audits/D00/Gemini-critique.md | b693a5cc97ea5fea749fcf66ea6f2f3df8dc6afd | 5251 |
| audits/D00/SELF_REVIEW.md | ff674c13463e5ec6f6ed4f71c7208eec08b9660f | 2057 |
| audits/README.md | 05ab502654a871d26502aec56fcd812b88771d98 | 413 |
| decisions/ADR-014.md | 2414e61638e84336a8a34f38c80a6109c7f44c08 | 2591 |
| decisions/ADR-015.md | afd3711425a1fd94d01a1e182f1cb30690da0eb0 | 1304 |
| decisions/ADR-016.md | 1cb6142891cf20cae401599c91bc1d1fa4904fdc | 2486 |
| decisions/INDEX.md | 8eda39c98a6ec6aa372e547783e5fdc945812edf | 3084 |
| discussions/INDEX.md | 83ef089f9d29bbb44b3b3fce6add36d9f590cf69 | 1678 |
| discussions/history/Science_AI_Full_History_2026-12-02.md | 24f77e2bd9bd91ffc372ddedd2c254bd1162dd7b | 104804 |
| discussions/round_01/Claude-original.txt | 43fea303fc0ab7c5f8da9fd4244e71e3167da266 | 18187 |
| discussions/round_01/NOTES.md | bbce7c6c326ce33525ed3f50e2182c14c3a3506f | 4300 |
| discussions/round_02/DeepSeek-original.txt | 831905ff6ffef57f35836996a0785cbbc0e6549b | 22724 |
| discussions/round_02/Gemini-original.txt | 2f862cc0bcf04ba777379da58629be88f8ece6f7 | 24717 |
| discussions/round_02/NOTES.md | b11d50cbb68c4417360d46e8a79c76e384e8657f | 4089 |
| docs/ARCHITECTURE.md | a9b70fdc11aa44a35cab31a2807209d0a2cc6f9b | 13627 |
| docs/CURRENT_STATE.md | 0dfc1d5491a34925e326298ead536c84472d4e4a | 4833 |
| docs/GLOSSARY.md | 0d8e8f2fec34a1532bb8dc953be30b08b79d1b76 | 1395 |
| docs/MULTI_MODEL_REVIEW.md | 7d671bbe70817ddb3a0d6ae8c05f0705da847486 | 18709 |
| docs/OPEN_QUESTIONS.md | 890637b991832b46ff6817d601050c4ea1baa4e4 | 2123 |
| docs/PROJECT_VISION.md | e9322e6be67e8a75006226f6a33fa93565a013c6 | 2912 |
| docs/REQUIREMENTS.md | 683e0d9fd318275e2c42e2a5bb2b72fbc1c598e4 | 3501 |
| docs/ROADMAP.md | 347ea88428e6f8f3f396e480c877fad2e493f183 | 7121 |
| docs/SOURCE_REGISTER.md | aa48d3d8c2e5190d45c5ca0ac9fc89a4d382babd | 5163 |
| docs/TASK_PROTOCOL.md | 3d751b1a7887a4f43cb88f2c3491b5e4e152c08a | 5532 |
| docs/WORKFLOW.md | 480d38e61f58932c71ba4c7e7741ecc59f650c08 | 8184 |
| experiments/classifier_rc2/STATUS.md | 6d11e667bcc496245e38f4513aae56e94aa41b3a | 2630 |
| handoff/LATEST.md | b3499cb6897628d8ea82ce2f2bc9209d64ea0b92 | 4665 |
| handoff/LITE.md | cb2f9867d7c971363e0d84adb7a21b39b5ab91b6 | 1930 |
| prompts/NEXT_CHAT.md | 0be8330893f98e5e2ba98de0fd50e6738408e548 | 2863 |
| prompts/REVIEW_REQUESTS.md | e550238513217f78a03c3350ca1bb0129b504c4f | 2806 |
| research/governance/CONCEPT.md | 1a9f08634105c4e48079beb6da17cff1f617dcc4 | 11781 |
| research/llm_training/CONCEPT.md | 680372c1b85d77ed56be4ceed281162d050891a1 | 6195 |
| research/scientific_benchmark/CONCEPT.md | 941c701f2c3404487da9fead8cdb0def67a116ef | 2851 |
| research/scientific_memory/CONCEPT.md | 3a89177cd55e50f79ff1678fcd2606082eb32f4a | 4630 |
| specifications/README.md | 9bf19de182085732fcf43af9727fafbe3c9d4c08 | 278 |
| tasks/D00/RESULT.md | 73a6050444cca8ff08daecad65c3afc28f6825e3 | 3147 |
| tasks/D00/REVIEW_MANIFEST_4194c83.md | a595f64897c9bb81a35d72dd148ec4b0e9fdbcb7 | 4615 |
| tasks/D00/REVIEW_MANIFEST_5d8f1bd.md | 76bf5c1e93dfc81f8f1e81195ab2dc77f043742f | 3977 |
| tasks/D00/REVIEW_MANIFEST_6970ffd.md | 4f800c0205d78e84618e38abf77cd5c963812873 | 4390 |
| tasks/D00/REVIEW_MANIFEST_fd1b3a8.md | 2967ed5d8755eec1d4943a8636d895b15b4274ca | 4728 |
| tasks/REVIEW_LEDGER_TEMPLATE.md | 82a8395834d065afe98363ac4d7c907a4983626c | 736 |
| tasks/S01/TASK.md | 5ce7acdeaa31e9a70857f9c72d5304eca45d79db | 7761 |
| tasks/TEMPLATE.md | 318d9254e280e9366a78d4c95cd38e644abe0b02 | 1921 |
