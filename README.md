# Open-Set Document Type Intelligence with Explainability

> **Production-grade document type classification with open-set recognition, hybrid type detection, and audit-ready explainability**

This project implements a **Document Type Intelligence Layer** that goes beyond traditional closed-set document classifiers. It combines RVL-CDIP–based pretraining with open-set detection, hybrid document reasoning, and human-readable explainability to support real-world enterprise document flows where taxonomies evolve continuously.

The system is designed for back-office automation domains such as **finance, insurance, legal, and vendor onboarding**, where rigid document categories fail and auditability is mandatory.

---

## Problem Statement

Most document classifiers assume:

* A fixed set of document types
* Single-label classification
* Accuracy is sufficient without explanations

In production, this breaks down:

* New document types appear regularly
* Documents often contain **multiple semantic types** (e.g., invoice + contract appendix)
* Compliance teams require *why* a document was classified a certain way

This project addresses these gaps by introducing:

* **Open-set document type recognition**
* **Hybrid / multi-type document detection**
* **Explainable, reviewable classification decisions**

---

## System Overview

The system acts as an intermediate intelligence layer between raw document ingestion and downstream extraction workflows.

**Core responsibilities:**

1. Classify known document types with high confidence
2. Detect unknown or novel document types
3. Identify hybrid documents spanning multiple types
4. Provide explainability suitable for human review and audits

---

## Architecture

<img width="2172" height="1036" alt="image" src="https://github.com/user-attachments/assets/dcebf2c8-6e6a-4662-a685-905d98ec2c2e" />


This architecture mirrors production document understanding systems used in large-scale automation platforms, where classification, validation, and retraining are tightly coupled.

---

## Modeling Strategy

### 1. RVL-CDIP–Based Foundation

RVL-CDIP is used as a **pretraining dataset**, not as the final taxonomy.

It provides:

* Strong visual and layout priors
* Exposure to diverse document structures
* A reliable baseline for document representation learning

Fine-tuning is performed using internal, domain-specific document classes layered on top of the pretrained encoder.

---

### 2. Dual-Path Classification

#### Closed-Set Path

* Multi-head classifier trained on known document types
* Used when confidence thresholds are exceeded
* Supports multi-label outputs for hybrid documents

#### Open-Set Path

* Shared document embeddings projected into a metric space
* Distance and density-based methods used to detect:

  * Out-of-distribution documents
  * Novel document clusters

This separation prevents forced misclassification when documents do not belong to known categories.

---

### 3. Hybrid Document Detection

Rather than enforcing a single document label, the system supports **hybrid reasoning**:

* Page-level or region-level classification
* Aggregation of semantic signals across the document

**Example output:**

```
Pages 1–2: Invoice (0.92)
Pages 3–6: Contract Terms (0.88)
→ Hybrid Document: Invoice + Contract
```

This is critical for real-world packets commonly seen in finance and insurance workflows.

---

## Explainability Framework

Explainability is treated as a first-class system requirement.

### Layout-Level Explanations

* Attention-weighted regions highlighted
* Key layout blocks (tables, headers, signatures) surfaced

### Semantic Reasoning

* Trigger phrases (e.g., "Total Amount Due", "Effective Date")
* Structural cues (line-item tables, clause density)

### Decision Trace

Each classification decision logs:

* Confidence scores
* Distance to known class centroids
* Unknown / hybrid triggers
* Model version and feature signals

This enables auditability, reviewer trust, and regulatory compliance.

---

## Human-in-the-Loop Workflow

Unknown or low-confidence documents are routed for review:

1. Reviewer sees:

   * Model prediction(s)
   * Highlighted reasoning regions
   * Why the document was flagged as unknown or hybrid
2. Reviewer actions:

   * Confirm classification
   * Assign new document type
   * Split or merge hybrid labels
3. Feedback is logged and used for:

   * Cluster stabilization
   * Incremental retraining
   * Taxonomy evolution

This creates a **self-improving document taxonomy** without frequent system redeployments.

---

## Tech Stack

| Layer           | Tooling                    | Rationale                               |
| --------------- | -------------------------- | --------------------------------------- |
| OCR             | Tesseract / Cloud OCR      | Preserves layout fidelity               |
| Layout Encoding | LayoutLMv3 / DocFormer     | Joint text, layout, and vision modeling |
| Embeddings      | Shared encoder head        | Enables open-set detection              |
| Classification  | Multi-head classifier      | Supports hybrid documents               |
| Clustering      | HDBSCAN / FAISS            | Discovers novel document types          |
| Explainability  | Attention + heuristics     | Human-readable explanations             |
| Feedback Loop   | Review UI + labeling store | Continuous learning                     |

---

## KPIs & Evaluation

The system is evaluated using production-oriented metrics:

* Known-type classification accuracy ≥ **95%**
* Unknown detection precision ≥ **90%**
* Hybrid detection recall ≥ **85%**
* Human review volume reduction ≥ **60%**
* Time-to-onboard new document type ≤ **1 week**

These KPIs align model performance with operational impact.

---

## Outcomes

By combining open-set recognition, hybrid reasoning, and explainability, this system:

* Prevents silent misclassification
* Adapts to evolving document ecosystems
* Reduces manual triage effort
* Supports audit and compliance requirements

This transforms document classification from a brittle preprocessing step into a **governed intelligence layer**.

---

## Future Work

* Active learning strategies for faster cluster labeling
* Cross-document type ontology alignment
* Automated downstream extractor selection based on hybrid outputs
* SLA-aware routing between automation and human review

---

## Why This Matters

Most document AI failures occur *after* classification—when the wrong assumptions cascade downstream.

This project addresses that failure mode directly by designing document type intelligence as a **living system**, not a static model.

---

## Motivation & Scope

### Motivation

Enterprise document pipelines fail most often **before extraction**—at the document type decision layer. Misclassification cascades into:

* Wrong extractor selection
* Silent data corruption
* Expensive human rework
* Compliance and audit risk

This project is motivated by a core observation:

> *Document type is not a static label—it is an evolving, probabilistic hypothesis.*

The system is designed to behave conservatively under uncertainty, surface ambiguity explicitly, and evolve its taxonomy over time.

### Scope

**In scope**:

* Document type classification (known + unknown)
* Hybrid / multi-type reasoning
* Explainability and audit traces
* Human-in-the-loop feedback for taxonomy evolution

**Out of scope**:

* Field-level extraction
* Fraud detection
* Signature or identity verification

---

## Dataset Details

This system is trained and evaluated using a **two-tier dataset strategy**: a large public foundation dataset for representation learning, and curated domain-specific datasets for behavioral specialization.

---

### 1. RVL-CDIP (Foundation Pretraining Dataset)

**Overview**

* ~400,000 document images
* 16 document classes
* Mixed scan quality, layouts, and visual artifacts
* Single-page and multi-page documents

**Classes**

* Letter
* Form
* Invoice
* Resume
* Memo
* Scientific Publication
* Questionnaire
* News Article
* Budget
* Email
* File Folder
* Handwritten
* Advertisement
* Presentation
* Specification
* Patent

**Why RVL-CDIP is used**
RVL-CDIP is not used for production classification. It is used to:

* Learn **layout priors** (tables, headers, columns, footers)
* Learn **visual noise robustness** (scans, skew, low DPI)
* Learn **document-level semantics** independent of business taxonomy

**What it intentionally does NOT provide**

* Fine-grained enterprise document categories
* Reliable page-level labels
* Modern digital-native layouts

This is why RVL-CDIP is treated strictly as a *representation pretraining corpus*.

---

### 2. Domain-Specific Closed-Set Datasets

These datasets define the **known document universe** at any point in time.

**Typical sources**

* Finance & accounting systems
* Contract management platforms
* Claims and case management tools
* Vendor onboarding pipelines

**Label characteristics**

* 10–200 document types per domain
* Hierarchical (e.g., `Invoice → Utility Invoice → Telecom Invoice`)
* Frequently revised

**Annotation strategy**

* Document-level labels
* Optional page-level labels for hybrid reasoning
* Reviewer disagreement preserved as signal

---

### 3. Open-Set / Unknown Document Pool

Documents intentionally excluded from the closed-set taxonomy:

* Rare document types
* New vendor or jurisdiction-specific formats
* Multi-purpose packets

**Purpose**

* Stress-test unknown detection
* Seed clustering for new taxonomy growth

These documents are *never force-labeled* during training.

---

### 4. Data Splits & Governance

* Train / validation / test splits are **time-based**, not random
* Prevents leakage of newly introduced document types

**Versioning**

* Dataset snapshots are versioned alongside model versions
* Enables reproducible audits and regression analysis

---

### 5. Scale Expectations (Production)

| Dimension             | Typical Range |
| --------------------- | ------------- |
| Documents / day       | 10k – 5M      |
| Avg pages / doc       | 1 – 30        |
| New doc types / month | 1 – 10        |

The dataset strategy is designed to scale with both **volume** and **taxonomy drift**.

---

## Model Stack & Behavioral Strategies

This system is intentionally **multi-model**. Each model has a behavioral role.

### 1. Document Encoder

**Behavioral role**: Universal document representation

**Why it exists**:

* Single shared representation enables consistency across classifiers and detectors

**Best at detecting**:

* Structural and visual patterns
* Semantic layout cues

**Outputs**:

* Dense document embedding
* Token- and region-level features

**Architecture (brief)**:

* LayoutLMv3 / DocFormer-style transformer
* Joint text + layout + vision inputs

---

### 2. Closed-Set Classifier

**Behavioral role**: High-confidence labeling of known document types

**Why it exists**:

* Automation requires decisive classification when certainty is high

**Best at detecting**:

* Well-defined, frequently seen document classes

**Outputs**:

* Class probabilities per known type

**Architecture (brief)**:

* Multi-head classifier over shared encoder embeddings

---

### 3. Open-Set / Novelty Detector

**Behavioral role**: Refusal and escalation under uncertainty

**Why it exists**:

* Forced classification is worse than abstention

**Best at detecting**:

* Out-of-distribution documents
* Emerging document types

**Outputs**:

* Unknown / known decision
* Distance and density scores

**Architecture (brief)**:

* Metric-space modeling with centroid distance + density estimation

---

### 4. Hybrid Type Reasoner

**Behavioral role**: Multi-type attribution

**Why it exists**:

* Real documents often combine semantic roles

**Best at detecting**:

* Multi-section packets
* Mixed-purpose documents

**Outputs**:

* Page-level or region-level labels
* Aggregated hybrid decision

**Architecture (brief)**:

* Page-wise classification + aggregation heuristics

---

## Failure Modes (Per Model)

### Encoder

* Overfits to visual artifacts
* Sensitive to OCR noise

### Closed-Set Classifier

* Overconfidence on near-miss classes
* Bias toward majority classes

### Open-Set Detector

* False unknowns on rare but valid types
* Cluster fragmentation

### Hybrid Reasoner

* Over-segmentation
* Ambiguous boundary attribution

Mitigations include confidence calibration, reviewer feedback, and periodic retraining.

---

## Why Not X? (Explicit Tradeoffs)

### Why not a single softmax classifier?

* Cannot represent uncertainty
* Forces incorrect labels

### Why not pure clustering?

* Lacks determinism for automation
* Poor UX for reviewers

### Why not LLM-only classification?

* Costly at scale
* Weak layout grounding
* Harder to audit

---

## End-to-End Runtime Behavior

<img width="1053" height="1444" alt="image" src="https://github.com/user-attachments/assets/409bf693-3ddf-4e6c-93a9-11413f14f93e" />


---

## Decision Math (Simplified)

* If `max(P_known) ≥ τ_conf` → accept known class
* Else if `distance_to_centroid ≥ τ_dist` → mark unknown
* Else → evaluate hybrid attribution

Thresholds are tuned to minimize downstream automation errors.

---

## Repository Structure

```
/ingestion
/ocr
/encoder
/classification
/open_set
/hybrid
/explainability
/training
/evaluation
/ui_review
```

---

## Implementation Details

### Frameworks

* PyTorch
* Hugging Face Transformers
* FAISS / HDBSCAN

### Training

* RVL-CDIP pretraining
* Domain-specific fine-tuning
* Periodic incremental updates

### Inference

* Stateless model serving
* Batch and streaming support

### Evaluation

* Accuracy, unknown precision
* Hybrid recall
* Human review reduction

---

## Open Source & Deployability

* Modular, framework-agnostic design
* Container-ready (Docker)
* Compatible with on-prem or cloud deployment

Designed to integrate into existing document pipelines without full re-architecture.

---

## Closing Note

This repository treats document classification as a **decision system**, not a prediction task.

Its primary goal is not raw accuracy, but **downstream correctness, trust, and adaptability**.
