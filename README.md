# Independent AI Research — Progress and Results

**Deepak Kainthal | Independent Researcher | November–December 2026**

I am exploring whether AI systems can keep learning and improving while retaining earlier knowledge, handling multi-step tasks more reliably, and using computing resources more carefully.

My research has progressively extended from controlled learning and reasoning experiments toward executable intelligence, autonomous capability discovery, persistent learning, and neural capability acquisition.

This repository is a public record of selected research updates. It is **not a software release** or a claim that a complete general-purpose AI system has been built.

## What I am studying

- Reliability when a task has several requirements and all of them must be satisfied.
- Learning new information without damaging earlier knowledge.
- Memory accuracy and maintenance during repeated operation.
- Reducing unnecessary computation without sacrificing correct results.
- Autonomous discovery, verification, and retention of new capabilities.
- Acquisition and consolidation of useful knowledge from multiple pretrained AI models.
- Continuous development of independently executable intelligence.

## Selected results — Part I

These numbers come from saved results of controlled experiments, mostly with synthetic tasks. The tests were **not independently rerun** for this public release.

| Study | Recorded result | Test scope |
|---|---|---|
| Complete-task success | **6.8327% → 47.4030%** | Matched synthetic comparison, **25 million queries per condition** |
| Knowledge accuracy | **91.242% → 99.003%** | Different conditions in a **120,000-event** generated-learning study |
| Harmful knowledge updates | **2,163 → 59** | Same learning study, comparison of those two conditions |
| Memory maintenance work | **At least 62.651% less simulated work** | Five separate runs of **one million generated events** |

The results have different test designs and should **not** be combined into a single overall AI performance score.

### Figures

**Complete-task success** — exact whole-task correctness, not the accuracy of individual steps.

![Complete task success in a matched synthetic comparison](complete_task_success.png)

**Knowledge accuracy** — three conditions in one controlled learning study.

![Knowledge accuracy in three controlled learning conditions](learning_accuracy.png)

## Research progress — Part II (27 November 2026)

### From controlled experiments to executable intelligence

Following the initial research, I investigated how AI systems can acquire new capabilities, recognise incorrect learning, verify proposed knowledge, and preserve reliability as the work moves toward executable software. Further experiments also explored mathematical verification, bounded generation, multilingual instruction understanding, and computational reliability.

### Selected results — Part II

| Study | Recorded result | Test scope |
|---|---|---|
| Finite-domain learning | **72/72** supported tasks learned | Controlled finite-domain tasks |
| Incorrect learning detection | **48/48** incorrect candidates rejected; **0/48** promoted | Unsupported tasks in the same controlled study; all initially produced incorrect candidates |
| Conditional statistical evaluation | **1,200/1,200** intervals covered the known probability | Synthetic trials under stated statistical assumptions |
| Real-model decision evaluation | **36/40** decisions correct | Recorded finite-domain decisions regraded against a separate mathematical reference |
| Bounded native generation | **16/16** and **12/12** recorded outputs reproduced; **164/164** inputs produced bounded output | October reconstruction of historical learned behavior; not a new training benchmark |
| Multilingual decision consistency | **12/12** cases completed; all 12 showed at least one disagreement | English, Hindi and Hinglish development study; 60 model requests |
| Language boundary development | **8/8** identified boundary breaches addressed; **42/42** expected bounded proposals preserved | Development checks, not independent semantic accuracy |
| Structural reliability | **12,288/12,288** reference comparison matches | Exhaustive finite structural comparison without the operational search cap |
| Software qualification | **922** workspace library unit tests passed | 13 November bounded software qualification; additional integration and code-quality checks reported |

These results come from different studies and cannot be combined into a single AI performance score. They include recorded experiments, reproduction evidence, development diagnostics, and software qualification results.

### Figures — Part II

**Learning and verification** — successful acquisition in the supported domain and rejection of incorrect candidates outside it.

![Finite-domain learning and verification](part_ii_learning_verification.png)

**Bounded native generation** — historical agreement with a reference model, revisited through October output reproduction. Performance on out-of-distribution paraphrases remained limited.

![Historical bounded generation results](part_ii_native_generation.png)

**Language boundary checks** — observed development corrections and preservation of previously supported proposals.

![Language boundary development checks](part_ii_language_boundary.png)

The figures above are redrawn from recorded experimental values for this repository. They are not additional experimental runs.

### Scientific observations and remaining questions

- Learning a behavior and establishing its correctness are separate challenges. Successful examples alone may not reveal incorrect learning elsewhere.
- Reproducing bounded generative behavior does not establish general language competence or factual accuracy.
- Multilingual experiments revealed decision inconsistency, even when all cases completed. Independent semantic assessment remains necessary.
- Software reliability and computational work reduction are being investigated separately from measured hardware performance.

The results remain limited to their respective experimental conditions. General-purpose AI capability, independent external validation, measured hardware efficiency, and production readiness have not been established by these findings.

**Full research continuation:** [Read Part II — From Controlled Experiments to Executable Intelligence (PDF)](research-paper-part-ii-nov-2026.pdf)

## Research progress — Part III (31 December 2026)

### From capability preservation to verified learning

In the third stage of my research, I investigated a deeper question: whether an AI system can move beyond reproducing existing capabilities and begin acquiring, verifying, retaining, correcting, and developing genuinely new capabilities.

My December research extended into autonomous mathematical capability discovery, persistent learning across execution sessions, selective consolidation of experience, acquisition of useful information from multiple pretrained models, and the development of independently trained neural weights.

A central objective was to distinguish genuine learning from apparent learning, memorisation, and the reproduction of capabilities that were already present.

### Selected results — Part III

| Study | Recorded result | Test scope |
|---|---|---|
| Capability preservation | **102/102** complete execution cases | Bounded model-execution qualification |
| Numerical reference agreement | **510/510** direct-reference digest checks matched | Selected numerical comparisons against the direct reference |
| Historical output preservation | **96/96** greedy output tokens matched | Selected historical output comparisons |
| Historical numerical exactness | **0/18** exact numerical prefill comparisons matched | Separate historical reference; original exactness requirement remained unmet |
| Prediction stability | **4,510/4,510** highest-scoring choices matched | Local numerical comparison |
| Autonomous mathematical discovery | **112 held-out checks** | Bounded discovery of a mathematical capability |
| Native-only neural learning | **51.09%** | Mean complete semantic-frame accuracy across three seeds |
| Randomized-signal control | **50.00%** | Matched three-seed control condition |
| Genuine semantic transfer | **56.45%** | Mean complete semantic-frame accuracy across three paired seeds |
| Transfer consistency | **3/3** paired seeds favored genuine transfer | Comparison against native-only and randomized-signal conditions |

### Figures — Part III

**Autonomous capability discovery** — bounded mathematical capability discovery and evaluation on held-out checks.

![Autonomous mathematical capability discovery](part_iii_capability_discovery.png)

**Experience consolidation** — reduction in stored experience payload under controlled consolidation conditions.

![Experience consolidation results](part_iii_experience_consolidation.png)

**Neural learning and negative controls** — earlier experiments in which genuine pretrained-model signals did not establish a learning advantage.

![Neural learning negative-control experiment](part_iii_negative_control.png)

**Controlled semantic transfer** — comparison of native-only learning, randomized signals, and genuine semantic transfer across three paired seeds.

![Controlled neural semantic transfer](part_iii_semantic_transfer.png)

**Native execution qualification** — measured execution performance against the defined qualification target, highlighting the remaining generalisation and execution challenges.

![Native execution qualification](part_iii_execution_qualification.png)

These figures are taken from my Part III research paper. They represent distinct experimental evaluations, including successful findings, negative results, and unmet qualification targets. They are not additional experimental runs and should not be interpreted as a combined measure of intelligence.

### Autonomous development and persistent learning

I investigated whether newly acquired capabilities could remain available beyond the execution session in which they were learned.

The experiments demonstrated bounded progress in:

- Automatic discovery and verification of mathematical capabilities.
- Persistent reuse of learned capabilities across fresh execution processes.
- Controlled correction of previously learned behavior.
- Selective consolidation of accumulated experience.
- Development of additional capabilities from prior learning.
- Acquisition and retention of useful information from multiple pretrained models.

These investigations distinguish temporary successful behavior from persistent, verified capability acquisition.

### Neural capability acquisition

An important part of this research was determining whether useful information from pretrained AI models could contribute to the development of independently trained neural capabilities.

Earlier negative-control experiments did not establish a benefit from genuine pretrained-model signals. I retained those failures and continued investigating the conditions under which meaningful transfer could occur.

In the latest controlled three-seed comparison, genuine semantic transfer improved mean complete semantic-frame accuracy by:

- **5.36 percentage points** compared with native-only learning.
- **6.45 percentage points** compared with randomized signals.

All three paired seeds favored genuine transfer.

These findings provide bounded experimental evidence that targeted information transfer can improve learned semantic behavior under the tested conditions. They do not establish universal transferability or unrestricted language understanding.

### Scientific observations and remaining questions

- Preserving an existing capability is not equivalent to acquiring a genuinely new capability.
- Agreement in discrete predictions does not establish exact numerical equivalence.
- Successful learning must be distinguished from memorisation and previously existing knowledge.
- Persistent learning requires verification of retained capabilities, not merely successful execution during training.
- Negative controls are essential for determining whether improvements arise from meaningful information transfer.
- Neural semantic learning and reliable independent execution remain distinct challenges.

Native solvable execution remained below its **70% qualification target**. General language competence, unrestricted autonomous learning, and complete integration of neural learning with the established retention, verification, and correction lifecycle remain open research challenges.

The findings represent progress under specific experimental conditions rather than a single measure of overall intelligence.

**Full research continuation:** [Read Part III — From Capability Preservation to Verified Learning (PDF)](research-paper-part-iii-dec-2026.pdf)

## Short research overview

[Read the two-page overview (PDF)](research-introduction-nov-2026.pdf).

For earlier experimental context, see [RESULTS.md](RESULTS.md). For the public research timeline, see [UPDATES.md](UPDATES.md).

## What the results do not establish

- They do **not** prove that a finished general-purpose AI model exists.
- They do **not** establish artificial general intelligence or unrestricted autonomous development.
- They do **not** establish performance on public, real-world AI benchmarks.
- Bounded capability preservation does **not** establish equivalence across all possible inputs.
- The work estimates in some experiments do **not** measure electrical energy or GPU efficiency on physical hardware.
- Independent replication is not yet available from this public record.
- Production readiness has not been established.
- Some experiments identified meaningful failures, limitations, and unresolved research questions.

## What I plan to share

I will continue publishing progress when there is a meaningful result, a new limitation, or a question worth discussing.

My ongoing research focuses on the development of AI systems that can acquire new capabilities, retain earlier learning, correct mistakes, and progressively improve their intelligence while maintaining reliability and computational efficiency.

I am interested in scientific feedback on **the research questions and evaluation methods**, including ways to test learning, generalisation, retention, and reliability more rigorously.

Detailed implementation and unpublished methods are not part of this public repository.

**First public introduction:** [LinkedIn research update](https://www.linkedin.com/feed/update/urn:li:activity:7530185731298811904/)

## Research Publications

### Part I — Research Introduction

Published: November 2026

Initial experimental findings in continuous learning, reasoning reliability, knowledge preservation, and computational efficiency.

[Read Part I (PDF)](research-introduction-nov-2026.pdf)

### Part II — From Controlled Experiments to Executable Intelligence

Published: 27 November 2026

Further experimental findings in autonomous learning, mathematical verification, reasoning, language understanding, and system reliability, along with progress toward executable intelligence.

[Read Part II (PDF)](research-paper-part-ii-nov-2026.pdf)

### Part III — From Capability Preservation to Verified Learning

Published: 31 December 2026

Further evidence on autonomous development, mathematical capability discovery, persistent learning, experience consolidation, multi-model capability acquisition, and controlled neural semantic transfer.

[Read Part III (PDF)](research-paper-part-iii-dec-2026.pdf)

**LinkedIn Research Announcement:** [Part III — From Capability Preservation to Verified Learning](https://lnkd.in/p/gncSEE6q)

---

All three publications form part of my ongoing independent AI research into continuously developing artificial intelligence.

— Deepak Kainthal

