# firm-agent 

[local-filepath](file:///Users/ouyangli/Hierarchy/research/submissions/satcom-terminal-security/firm-paper/FirmAgent.pdf)

github: [FirmAgent](https://github.com/vul337/FirmAgent.git)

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

In order to detect vulnerbilities: 
- dynamic analysis 
- static analysis 

Dynamic analysis, particularly fuzzing: FirmAFL, SNIPUZZ, FirmFuzz, Greenhouse. 

Its cons: limited code coverage. 

Static analysis: SaTC, EMtaint, HermesScan, OctopusTaint. 

Its cons: high FP. 

Hybrid analysis, hybrid fuzzing: SAVIOR, Driller, QSYM, HyLLfuzz. 

The work is hybrid analysis too. 

> fuzzing is highly effective at covering a wide range of input source points within firmware. Static analysis can bypss input constraints. 

related work (agentic): LATTE, IRIS. 

The paper proposes: utilize fuzzing to identify code points that accept input, and then initiate LLM-based taint analysis to detect potential vulnerabilities. 

challenges: 
1. limited code coverage. without knowledge of individual devices, fuzzing cannot reach web service logic easily. 
2. source identification accuracy and effiency. 
3. Taint analysis' precision and verification overhead. 

Rather than generating inputs during fuzzing, the work leverages information from fuzzing. It eliminates the overhead of massive LLM invocations. 

Prerequisite of the work: single service rehosting framework. 

The work uses pre-fuzzing to find service handler. 

A lightweight memory-based detection mechanism using QEMU was implemented. 

Agents: 1. taint propagation. 2. PoC generation. 

Number of vuls, and accuracy is important in conparison. And, the validity of PoCs.  

ablation study of this work, evaluate individual component. 

## motivation 

SOTA tools, evaluated on 3 dimensions: source identification, taint propagation, PoC. 

This work combines fuzzing with LLM analysis to construct complete PoCs. 

## limitation of existing works

SA method limitation: inability to accurately identify **source paths**. high FP. 

Table II shows: 
- actual source function, candidate source function. 
- candidate and actual vulnerbility call chains. 

SA method limitation: false negatives due to **indirect calls**. 

Indirect Call: program call function by the pointer. 
SA tool cannot parse the target of function pointer, so it can not build the call eage. 

- source point: the entry 
- indirect call: the propogation 

DA method limitation: difficult to bypass checks (hardware states)

## insights 

fuzzing is not good at sink points, but is good at source points. 

method:
- leverage fuzzing to identify starting points(external inputs and indirect call). 
- use SA to analyse from the starting points. 

## challenges 

1. limited coverage 

numerous source points in various handler functions. 

2. Accurate and efficient identification of source points 

Tracking numerous imposes significant overhead. 

So, precise and computationall efficient is needed. 

3. Accuracy of static taint propagation analysis 

pointer aliasing issues, regocnizing sanitization mechanisms, manual intervention. 

## Methodology 

1. fuzzing-driven information collection 

lightweight static preprocessing with runtime instrumentation. 

source points and call graphs for taint propagation analysis. 

extraction of key elements: 
(1) URIs registered by the web service 
(2) input keywords 
(3) sink function address ranges 

2. Taint-to-PoC Agent. 

