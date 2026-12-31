# Selected Research Findings — November–December 2026

**Deepak Kainthal | Independent Researcher**

This page provides context for the summary numbers from my ongoing research. The outcomes are **recorded findings within specific controlled tests**, not third-party replication or proof of general AI capabilities.

## Part I — Initial Research Findings

### 1. Exact complete-task success

- **Control:** 6.8327%.
- **Tested condition:** 47.4030%.
- **Evaluation:** matched, controlled synthetic task set; 25,000,000 queries per method.
- **Metric:** percentage of entire queries for which all required parts were correct.
- **Interpretation:** the tested condition had higher exact complete-task success on this task set.
- **Boundary:** the dataset is synthetic; this result is not a public benchmark score or proof of similar accuracy on open-ended tasks.

![Paired complete-task comparison](complete_task_success.png)

### 2. Learning and knowledge accuracy

In a controlled study of **120,000 generated learning events**:

| Condition | Final knowledge accuracy |
|---|---:|
| Static comparison | 87.297% |
| Learning without the same checks | 91.242% |
| Learning with checks | **99.003%** |

In that study, the two learning conditions recorded **2,163** and **59** harmful knowledge updates, respectively. The static condition is **not** a comparable denominator for that update-reduction comparison because it does not perform learning updates.

![Controlled learning accuracy](learning_accuracy.png)

**Boundary:** this is a generated-event experiment, not a demonstration of general continual learning in unrestricted real-world use.

### 3. Memory maintenance

Across **five separate simulated runs of one million events each**, the recorded minimum reduction in modeled maintenance work was **62.651%** relative to the study's comparison condition.

**Boundary:** this is a work estimate inside the controlled simulation, **not** a measurement of real GPU power, electricity, physical memory usage, or disk throughput.

### Interpretation and evidence availability

These are selected aggregate values from archived research-test records. I prepared the public overview from those saved records; the underlying experiments were not independently rerun for this release.

Public material here includes charts and a short explanation. Detailed test-generation logic, private datasets, and implementation are not provided. This limits outside replication at the current stage. I intend to keep reporting the evaluated scope, positive findings, and important failures as the work develops.

[Read the Part I research introduction (PDF)](research-introduction-nov-2026.pdf)

---

## Part II — Further Research Findings

Published: 27 November 2026

| Research area | Recorded result |
|---|---|
| Finite-domain learning | 72/72 supported tasks successfully learned |
| Learning verification | 48/48 incorrect candidates rejected |
| Conditional statistical evaluation | 1,200/1,200 intervals covered the known probability under stated assumptions |
| Native generation reproduction | 16/16 and 12/12 recorded output matches in two reported checks |
| Structural reliability | 12,288/12,288 reference comparison matches |
| Software qualification | 922 workspace library unit tests passed |

Further multilingual experiments revealed challenges in language understanding and decision consistency.

These results are specific to their respective experimental conditions. They do not establish general-purpose AI capability, independent experimental validation, or measured hardware efficiency.

[Read the complete Part II research paper (PDF)](research-paper-part-ii-nov-2026.pdf)

---

## Part III — From Capability Preservation to Verified Learning

Published: 31 December 2026

Evidence period: 28 November–31 December 2026, with earlier experimental reanalysis identified separately in the research paper.

In this stage of my research, I investigated whether artificial intelligence could move beyond reproducing existing behavior toward discovering, verifying, retaining, correcting, and independently using newly acquired capabilities.

### 1. Capability preservation and numerical agreement

I evaluated preserved computational behavior against distinct numerical and historical references.

| Evaluation | Recorded result |
|---|---:|
| Complete model-execution cases | 102/102 |
| Direct-reference numerical digest checks | 510/510 |
| Historical greedy output tokens | 96/96 |
| Historical exact numerical prefill comparisons | 0/18 |
| Highest-scoring choice agreement | 4,510/4,510 |
| Numerical values in local comparison | 72,160 |
| Maximum absolute numerical difference | 0.000029564 |

**Interpretation:** selected output behavior remained consistent despite numerical differences.

**Boundary:** agreement with one reference does not establish exact equivalence with another reference. Discrete prediction agreement does not establish preservation across all possible inputs.

### 2. Autonomous mathematical capability discovery

I investigated whether existing executable abilities could support the discovery of a new mathematical capability.

| Evaluation | Recorded result |
|---|---:|
| Earlier best candidate | 77/126 (61.11%) |
| Automatically discovered candidate | 126/126 (100%) |
| Demonstration cases | 14/14 |
| Held-out verification | 112/112 |
| Extended input-domain generalisation | 1,920/1,920 |
| Auxiliary verification tests | 8/8 |

![Autonomous mathematical capability discovery](part_iii_capability_discovery.png)

**Interpretation:** automatic capability discovery succeeded within the tested mathematical domain, including verification beyond the demonstration cases.

**Boundary:** this was a controlled finite-domain experiment, not evidence of unrestricted mathematical invention or general reasoning.

### 3. Recursive capability development

I examined whether a previously developed capability could contribute to the discovery of another capability.

| Evaluation | Recorded result |
|---|---:|
| Parent capability verification | 2,046/2,046 |
| Derived capability verification | 2,046/2,046 |
| Detached execution across five fresh processes | 10,230/10,230 |
| Reduction in declared search work with reuse | 3.37% |

**Interpretation:** previously developed capabilities supported further capability construction and independent reuse within the evaluated domain.

**Boundary:** the expanded original search could also reach the derived behavior. The search-work reduction is not a measurement of runtime, energy consumption, or hardware efficiency.

### 4. Autonomous learning, correction and persistent retention

I investigated whether learned capabilities could remain available across execution sessions and whether contradictory evidence could lead to controlled correction.

| Evaluation | Recorded result |
|---|---:|
| Autonomous-learning reference trace | 48/48 steps |
| Fresh learning processes | 6/6 |
| Before-and-after domain verification | 402/402 |
| Rollback checks | 201/201 |
| Mature capability verification across five fresh processes | 1,005/1,005 |
| Detached reuse after original learning-store removal | 1,005/1,005 |

The controlled learning experiments identified five behavioral rules within the existing hypothesis space. One previously learned rule was contradicted and subsequently revised.

**Interpretation:** these experiments demonstrated bounded persistent learning, correction, restoration, and reuse beyond the original learning session.

**Boundary:** repeated fresh-process verification does not establish unrestricted long-duration autonomy or arbitrary real-world learning.

### 5. Experience consolidation and multi-source learning

I investigated selective consolidation of accumulated experience, preservation of useful knowledge, and acquisition of information from multiple pretrained models.

![Experience consolidation results](part_iii_experience_consolidation.png)

The experiments demonstrated bounded progress in verified acquisition, relational reuse, and selective consolidation.

Some intended multi-source composition objectives remained unqualified.

**Boundary:** successful consolidation does not establish universal knowledge compression, unrestricted capability acquisition, or complete absorption of pretrained models. Reductions in stored experience payload are not measurements of physical memory or hardware energy savings.

### 6. Earlier neural learning experiments and negative controls

An important question was whether information from pretrained models could improve independently trained neural capabilities beyond ordinary learning or randomized supervision.

An earlier matched experiment produced the following native execution results:

| Learning condition | Native execution score |
|---|---:|
| Native-only learning | 5.67% |
| Semantic supervision | 6.95% |
| Semantic and genuine internal signals | 7.64% |
| Randomized signal control | 8.56% |

![Neural learning negative-control experiment](part_iii_negative_control.png)

The randomized control outperformed both genuine-transfer conditions. I therefore retained this experiment as a negative result rather than interpreting the improvement over native-only learning as evidence of meaningful transfer.

A subsequent experiment produced:

| Learning condition | Recorded result |
|---|---:|
| Native-only learning | 32.44% |
| Randomized signals | 33.56% |
| Corrected genuine-signal learning | 33.78% |

The small separation from randomized supervision remained insufficient to establish reproducible transfer.

**Boundary:** these experiments used separate evaluation cohorts. Their scores should not be interpreted as a directly comparable performance timeline.

### 7. Controlled neural semantic transfer

In the final December campaign, I evaluated three matched learning conditions across three paired seeds.

| Learning condition | Mean complete semantic-frame accuracy |
|---|---:|
| Native-only learning | 51.09% |
| Randomized external signals | 50.00% |
| Genuine external signals | **56.45%** |

![Controlled neural semantic transfer](part_iii_semantic_transfer.png)

| Comparison | Recorded improvement |
|---|---:|
| Genuine signals versus native-only learning | +5.36 percentage points |
| Genuine signals versus randomized signals | +6.45 percentage points |
| Paired seeds favoring genuine signals over both controls | 3/3 |

**Interpretation:** unlike the earlier negative-control experiments, genuine semantic transfer outperformed both comparison conditions in all three paired seeds.

This provides bounded evidence that targeted information transfer contributed useful semantic learning under the tested conditions.

**Boundary:** these are descriptive three-seed results from an iteratively developed experimental campaign. Statistical significance, unrestricted generalisation, and performance on an untouched external benchmark have not been established.

### 8. Semantic understanding and independent execution

In the same final campaign, I evaluated additional measures of semantic interpretation and execution.

| Evaluation measure | Native-only | Genuine transfer | Change (percentage points) |
|---|---:|---:|---:|
| Complete semantic frame | 51.09% | 56.45% | +5.36 |
| Semantic span binding | 76.55% | 82.09% | +5.54 |
| Native semantic graph | 49.11% | 53.27% | +4.16 |
| Native solvable execution | 37.71% | 40.40% | +2.69 |
| Counterfactual understanding | 56.57% | 67.68% | +11.11 |
| Multi-context understanding | 48.72% | 58.97% | +10.25 |

The improvements represent different evaluation measures within the same campaign. They must not be averaged into a general intelligence score.

### 9. Execution qualification and remaining limitations

| Qualification measure | Recorded result |
|---|---:|
| Mean native solvable execution | 40.40% |
| Best individual seed | 88/198 (44.44%) |
| Required execution qualification target | 70.00% |
| Qualification outcome | Target not met |
| Successful experimental checkpoint reloads | 9/9 |

![Native execution qualification](part_iii_execution_qualification.png)

The experimental neural weights demonstrated bounded fresh-process execution and checkpoint consistency. Two experimental models executed without the original source-model runtime in the tested conditions.

Comprehensive source-independence and isolation verification remained incomplete.

With additional confidence-based restrictions in a specific experimental configuration, correct solvable execution coverage fell to **12.80%**.

Whether these restrictions achieved the intended reliability improvement or satisfied the maximum **2% wrong-release criterion** remains unestablished by the results presented here.

**Boundary:** the execution target was not met. General language competence and complete integration of neural learning with the established retention, verification, and correction lifecycle remain open research challenges.

### 10. Integrated software reliability

Alongside the scientific experiments, I investigated operational reliability during learning, correction, consolidation, restoration, and continued execution.

| Engineering evaluation | Recorded result |
|---|---:|
| Passing regression tests | 1,393 |
| Failed regression tests | 0 |
| Integrated workload turns | 18/18 |
| Lifecycle operations | 6/6 |
| Native-worker tests | 25/25 |
| Earlier concurrent workload reference matches | 624/624 |

These checks included controlled recovery, rejection of invalid changes, and preservation of previously accepted behavior.

**Boundary:** software qualification measures engineering reliability under specified conditions. Test counts are not independent scientific samples and do not establish general intelligence or production readiness.

---

## Research interpretation across Parts I, II and III

My research has progressively investigated three related questions:

| Research stage | Primary scientific question |
|---|---|
| Part I | Can learning, reasoning reliability, and knowledge preservation be improved under controlled conditions? |
| Part II | Can learned behavior be verified and translated into reliable executable capabilities? |
| Part III | Can new capabilities be discovered, retained, corrected, developed further, and supported by meaningful neural information transfer? |

The experiments provide bounded evidence across these research directions.

The negative findings are equally important. They identify limitations in capability novelty, numerical equivalence, semantic binding, independent execution, confidence assessment, and generalisation.

## Evidence availability and scientific boundaries

- All results apply to their respective experimental conditions.
- Different experimental cohorts and evaluation metrics must not be combined into a single intelligence score.
- The figures represent recorded experimental values, not additional experimental runs.
- Independent external replication has not been established.
- General-purpose artificial intelligence and unrestricted autonomous learning have not been established.
- Production readiness has not been established.
- Computational work estimates do not establish physical hardware efficiency or measured energy savings.
- Internal architecture, algorithms, unpublished mathematical mechanisms, private datasets, implementation details, and raw experimental artifacts are not disclosed in this public repository.

I will continue reporting meaningful scientific progress alongside failed experiments, unresolved questions, and the limitations of the evaluated evidence.

## Research publications

- [Part I — Research Introduction (PDF)](research-introduction-nov-2026.pdf)
- [Part II — From Controlled Experiments to Executable Intelligence (PDF)](research-paper-part-ii-nov-2026.pdf)
- [Part III — From Capability Preservation to Verified Learning (PDF)](research-paper-part-iii-dec-2026.pdf)

---

Deepak Kainthal  
Independent Researcher  
31 December 2026
