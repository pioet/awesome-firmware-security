# firm-agent 

[local-filepath](file:///Users/ouyangli/Hierarchy/research/submissions/satcom-terminal-security/firm-paper/FirmAgent.pdf)

- DNSS 2026 
- zhao chao (contact author )
- This paper focus on detecting vulnerbilities in IoT firmwares, not rehosting them. 

## summary 

Limitation prior works: 
- static method: high FP, no PoC 
- dynamic method: high FN 

The paper's method: 
- hybrid solution, agentic method. 
- fuzzing to identify input-related code, SA analyse path from the code 

workflow: 

1. fuzzing is used to colloet input points (i.e., taint sources). 
2. agent conducts context-aware taint analysis and generates PoC testcases 

result: 
- 14 real IoT firmware, 182 vuls, 140 unknown. 17 CVEs 

## introduction 

