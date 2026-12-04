# D00 — frozen candidate ADR-017
Candidate: 29cf72e22b233f1a955fe00c1449d806d045a526
Base: 11ed55f410101265496b999d7cec2b8d9c2d4b9c
Tree: 82a53c6daa65b514b2cb3ea02f13d1b36d1cddc2
Scope: all candidate blobs except mutable review metadata tasks/D00/REVIEW_LEDGER.md. This manifest and subsequent ledger-only records are metadata. Earlier manifests and historical reviewer replies are archival evidence. No previous PASS is inherited automatically. Owner-directed organizational change after three substantive correction cycles; the counter is not reset. 18 changed files vs immediate parent. Scientific concepts, RC2, historical audits and discussions unchanged.
| Path | Git blob SHA | Bytes |
|---|---|---:|
| AGENTS.md | b6abd63d8079b7097c84a8ae19872bdb4029b72a | 6241 |
| README.md | 396af9edd6b4c7a0b542000ba739e66cf89dc8ba | 1192 |
| audits/D00/5d8f1bd-Gemini-access.md | 10fffe6b0169b853919273320bb22b29d06a0126 | 3220 |
| audits/D00/5d8f1bd-Gemini-continuation.md | 13b68fc5fb35537040fbe3b7c801ec64fe312652 | 6075 |
| audits/D00/5d8f1bd-Gemini-final.md | d1506d3575ae7686b8c7e851874486706bb53fca | 3744 |
| audits/D00/5d8f1bd-Gemini-partial.md | 83e922ad252128f4611d527de4c135ea9feca5cc | 3423 |
| audits/D00/DeepSeek-4194c83.md | 50f425d1b66e72fa7ce77db38152a04f39743c17 | 4541 |
| audits/D00/Gemini-critique.md | b693a5cc97ea5fea749fcf66ea6f2f3df8dc6afd | 5251 |
| audits/D00/SELF_REVIEW.md | ff674c13463e5ec6f6ed4f71c7208eec08b9660f | 2057 |
| audits/README.md | 05ab502654a871d26502aec56fcd812b88771d98 | 413 |
| decisions/ADR-014.md | 57f8ccbc64b7b39309959ab1f6ce3cd8780eeeef | 2782 |
| decisions/ADR-015.md | afd3711425a1fd94d01a1e182f1cb30690da0eb0 | 1304 |
| decisions/ADR-016.md | a370565504eca9a4bd0e87b9ec48267c0ea91998 | 2658 |
| decisions/ADR-017.md | 00be45da5739fd22dfa2329e97350e37e35c67d2 | 3486 |
| decisions/INDEX.md | 899fdf4ae8a57518390810f107ff1bb4ef780b82 | 3261 |
| discussions/INDEX.md | 83ef089f9d29bbb44b3b3fce6add36d9f590cf69 | 1678 |
| discussions/history/Science_AI_Full_History_2026-12-02.md | 24f77e2bd9bd91ffc372ddedd2c254bd1162dd7b | 104804 |
| discussions/round_01/Claude-original.txt | 43fea303fc0ab7c5f8da9fd4244e71e3167da266 | 18187 |
| discussions/round_01/NOTES.md | bbce7c6c326ce33525ed3f50e2182c14c3a3506f | 4300 |
| discussions/round_02/DeepSeek-original.txt | 831905ff6ffef57f35836996a0785cbbc0e6549b | 22724 |
| discussions/round_02/Gemini-original.txt | 2f862cc0bcf04ba777379da58629be88f8ece6f7 | 24717 |
| discussions/round_02/NOTES.md | b11d50cbb68c4417360d46e8a79c76e384e8657f | 4089 |
| docs/ARCHITECTURE.md | a9b70fdc11aa44a35cab31a2807209d0a2cc6f9b | 13627 |
| docs/CURRENT_STATE.md | 898f27c015bfaa7c4af5e7a242e640f2829efb27 | 4900 |
| docs/GLOSSARY.md | 0d8e8f2fec34a1532bb8dc953be30b08b79d1b76 | 1395 |
| docs/MULTI_MODEL_REVIEW.md | 9a10e3ead0c32eb5d33c994a3661e494f25f51ad | 20460 |
| docs/OPEN_QUESTIONS.md | 890637b991832b46ff6817d601050c4ea1baa4e4 | 2123 |
| docs/PROJECT_VISION.md | e9322e6be67e8a75006226f6a33fa93565a013c6 | 2912 |
| docs/REQUIREMENTS.md | 683e0d9fd318275e2c42e2a5bb2b72fbc1c598e4 | 3501 |
| docs/ROADMAP.md | e7f49d629ca1cc8429db16821f0425e00235de52 | 7110 |
| docs/SOURCE_REGISTER.md | aa48d3d8c2e5190d45c5ca0ac9fc89a4d382babd | 5163 |
| docs/TASK_PROTOCOL.md | c6d70eb806978db5783d9d8917e59950c016d204 | 5804 |
| docs/WORKFLOW.md | 52513dc9c89ada2c2cd479b6d3b558edecc00633 | 8503 |
| experiments/classifier_rc2/STATUS.md | 6d11e667bcc496245e38f4513aae56e94aa41b3a | 2630 |
| handoff/LATEST.md | 705e0d032b01f8035b9f436d4b8028cd97f10e69 | 5360 |
| handoff/LITE.md | 7a3d8098e47824f15ccd3d45068509c9b89c519e | 2016 |
| prompts/NEXT_CHAT.md | 75324f54f214bce6f755f866317f27aaa4496401 | 3005 |
| prompts/REVIEW_REQUESTS.md | 8360c7f4922d4fca816f2bb768d63866ad36ff67 | 3497 |
| research/governance/CONCEPT.md | 1a9f08634105c4e48079beb6da17cff1f617dcc4 | 11781 |
| research/llm_training/CONCEPT.md | 680372c1b85d77ed56be4ceed281162d050891a1 | 6195 |
| research/scientific_benchmark/CONCEPT.md | 941c701f2c3404487da9fead8cdb0def67a116ef | 2851 |
| research/scientific_memory/CONCEPT.md | 3a89177cd55e50f79ff1678fcd2606082eb32f4a | 4630 |
| specifications/README.md | 9bf19de182085732fcf43af9727fafbe3c9d4c08 | 278 |
| tasks/D00/RESULT.md | 103169f9291a9005ad992930538c8ccdc8d33ec8 | 3688 |
| tasks/D00/REVIEW_MANIFEST_4194c83.md | a595f64897c9bb81a35d72dd148ec4b0e9fdbcb7 | 4615 |
| tasks/D00/REVIEW_MANIFEST_5d8f1bd.md | 76bf5c1e93dfc81f8f1e81195ab2dc77f043742f | 3977 |
| tasks/D00/REVIEW_MANIFEST_6970ffd.md | 4f800c0205d78e84618e38abf77cd5c963812873 | 4390 |
| tasks/D00/REVIEW_MANIFEST_8607fbd.md | df7e07ef53f7677b925e8c3a044e2715f5a12286 | 4811 |
| tasks/D00/REVIEW_MANIFEST_fd1b3a8.md | 2967ed5d8755eec1d4943a8636d895b15b4274ca | 4728 |
| tasks/REVIEW_LEDGER_TEMPLATE.md | 9f65c107053d878227843798b8bfa3c93a2fb39e | 902 |
| tasks/S01/TASK.md | 909fc3a484438e061932ba89c38ab82e3754065d | 7806 |
| tasks/TEMPLATE.md | 31bc7de16f02e6003b675487c0f2b184496d7ef6 | 2003 |
