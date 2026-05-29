# Standard Protocol Items for Clinical Trials (SPIRIT) Framework

This repository provides an object-oriented Python implementation for structuring, validating, and managing clinical trial protocols. The architecture is programmatically aligned with the **SPIRIT (Standard Protocol Items: Recommendations for Interventional Trials)** framework, which serves as the international gold standard for clinical trial protocol design and regulatory submissions.

## 📋 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture & Class Structure](#architecture--class-structure)
- [Installation & Requirements](#installation--requirements)
- [Quick Start Usage](#quick-start-usage)
- [JSON Schema Export](#json-schema-export)
- [Regulatory Alignment](#regulatory-alignment)

---

## 🔍 Overview

A clinical trial protocol must be a rigorous, reproducible, and highly trackable document. Developing clinical protocols using hardcoded documents or static templates frequently results in version control fragmentation and data inconsistencies across disparate internal networks and data layers.

This library models a trial protocol as an object graph, enabling:
* **Real-time Metadata Tracking:** Internal mutation auditing via automated timestamp management.
* **Separation of Clinical Boundaries:** Strict domain isolation among design elements, operational criteria, and statistical paradigms.
* **Automated Data Export:** Native mapping to standardized structural profiles (e.g., JSON syntax) for immediate data interchange or registry ingestion.

---

## ✨ Key Features

* **Object-Oriented Integrity:** Strongly typed domain modules protect against omitted parameters or malformed entries during protocol build phases.
* **Audit Trail Readiness:** The primary component objects record their baseline lineage and capture structural changes down to the millisecond.
* **Comprehensive Domain Mapping:** Built-in structures isolate administrative markers, design frameworks, patient eligibility limits, and computational boundaries.
* **Zero Dependencies:** Compiles natively across standard computational infrastructure without relying on external packages.

---

## 🏗️ Architecture & Class Structure

The core library splits clinical protocol logic into decoupled modules:

1. **`ProtocolComponent`**: The baseline operational layer handling automated lifecycle tracking timestamps (`created_at` and `last_updated`).
2. **`AdministrativeInfo`**: Anchors the root metadata profile of the document, maintaining the protocol code, registry validation tokens, and funding tracking configurations.
3. **`TrialDesign`**: Models structural frameworks (e.g., Parallel, Crossover, Factorial layouts), operational blinding strategies, and core primary or secondary investigative objectives.
4. **`EligibilityCriteria`**: Isolates strict subject selection metrics into distinct array indices for inclusion and exclusion parameters.
5. **`StatisticalPlan`**: Stores target sample dimensions, probability constraints, and predefined endpoints for final data analysis runs.
6. **`ClinicalTrialProtocol`**: The primary coordinator engine that aggregates these child modules into a unified entity.

---

## 🚀 Quick Start Usage

Save the core implementation as `protocol_engine.py` and invoke the engine using the baseline framework below:

```python
from protocol_engine import ClinicalTrialProtocol

# 1. Initialize Protocol Administrative Metadata
protocol = ClinicalTrialProtocol(
    title="Phase III Randomized Controlled Trial of Compound X for Type 2 Diabetes",
    registration_num="NCT01234567",
    sponsor="Global Pharma Corp",
    version="v1.0-Final"
)
protocol.admin.add_funding("National Institutes of Health (NIH)")

# 2. Establish Trial Architecture
protocol.set_design(
    framework="Parallel Group", 
    allocation_ratio="1:1", 
    masking=["Participant", "Care Provider", "Outcome Assessor"]
)
protocol.design.add_objective("Evaluate efficacy of Compound X vs Placebo in reducing HbA1c at 24 weeks.", is_primary=True)

# 3. Formulate Inclusion and Exclusion Guards
protocol.eligibility.add_inclusion("Adults aged 18 to 75 diagnosed with Type 2 Diabetes.")
protocol.eligibility.add_exclusion("History of severe cardiovascular events within past 6 months.")

# 4. Map Treatment Allocations & Statistical Boundaries
protocol.add_intervention_arm("Experimental Arm", "Compound X 10mg orally once daily for 24 weeks.")
protocol.add_intervention_arm("Control Arm", "Matching placebo tablet orally once daily for 24 weeks.")
protocol.set_statistical_plan(sample_size=450, power=0.90, alpha=0.05)
protocol.stats.set_analysis_method("Intention-to-Treat (ITT) Analysis using ANCOVA")

# 5. Export Final Structured Document Object to JSON
print(protocol.to_json())