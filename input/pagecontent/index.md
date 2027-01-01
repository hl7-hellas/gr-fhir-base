
### HL7 Hellas FHIR Core Implementation Guide

Welcome to the **HL7 Hellas FHIR Core Implementation Guide (IG)**.

This site hosts the **national foundational specifications for the use of HL7 FHIR in Greece**, developed collaboratively by the **HL7 Hellas FHIR Core Workgroup**.

The guide aims to provide a **common baseline for interoperability across Greek digital health systems**, supporting healthcare providers, vendors, public organizations, and researchers implementing FHIR-based solutions.

The HL7 Hellas FHIR Core IG defines a set of **base profiles, constraints, terminology bindings, and implementation guidance** for commonly used healthcare concepts within the Greek healthcare ecosystem. These artifacts serve as a reusable foundation for:

* National digital health platforms
* Electronic Health Record (EHR) systems
* Healthcare registries
* Research infrastructures
* Public health systems
* Cross-border healthcare services

The guide follows a **layered interoperability approach** aligned with the European HL7 ecosystem:

* **HL7 International FHIR standard**
* **HL7 Europe Base and Core profiles**
* **European Health Data Space (EHDS) and EEHRxF specifications**
* **HL7 Hellas national profiles and implementation guidance**

This layered approach ensures that national implementations remain **consistent with European interoperability frameworks** while addressing **specific requirements of the Greek healthcare system**.

### Scope of the Guide

The HL7 Hellas FHIR Core IG focuses on defining **core interoperability assets for Greece**, including:

* Base healthcare resources and profiles (e.g., Patient, Practitioner, Organization)
* Terminology bindings and national code systems
* Extensions required for the Greek healthcare environment
* Implementation guidance for system integration
* Example data and reference implementations

These assets are intended to serve as the **foundation layer upon which domain-specific implementation guides can be built**, such as:

* ePrescription
* Patient Summary
* Laboratory Results
* Public Health Registries
* Clinical Research systems

### Continuous Build

This site represents the **continuous build of the HL7 Hellas FHIR Core Implementation Guide**.

Content is developed collaboratively by the HL7 Hellas community and may evolve as specifications mature. Stable versions of the guide will be published following the **HL7 Hellas governance and review process**.

### Overview

The **HL7 Hellas FHIR Core Implementation Guide** provides a national framework for the **consistent and interoperable use of HL7 FHIR within Greece**.

FHIR (Fast Healthcare Interoperability Resources) is an international standard developed by HL7 for the **exchange of electronic healthcare information**. However, the FHIR standard intentionally provides flexibility, allowing countries and projects to adapt it to their specific requirements. In practice, interoperability is achieved through **Implementation Guides (IGs)** that define how FHIR resources should be used in a particular context.

The HL7 Hellas FHIR Core IG establishes this context for the Greek healthcare ecosystem.

#### Objectives

The main objectives of this guide are:

**1. Enable national interoperability**

Provide common profiles and constraints for healthcare data exchange across systems in Greece.

**2. Align Greece with European digital health initiatives**

Ensure compatibility with:

* HL7 Europe specifications
* European Health Data Space (EHDS)
* European Electronic Health Record Exchange Format (EEHRxF)

**3. Promote reuse and consistency**

Provide reusable interoperability assets that can be adopted across projects and organizations.

**4. Support public and private healthcare systems**

Enable vendors, public agencies, and research infrastructures to implement interoperable digital health systems.

#### Architecture Approach

The HL7 Hellas FHIR Core framework follows a **layered interoperability model**:

```
International Layer
  HL7 FHIR Standard

European Layer
  HL7 Europe Base & Core Profiles
  EHDS / EEHRxF specifications

National Layer
  HL7 Hellas FHIR Core profiles and extensions

Domain Layer
  Project-specific Implementation Guides
  (ePrescription, Registries, Clinical Research etc.)
```

This structure ensures that national implementations remain **aligned with international and European interoperability frameworks** while supporting local requirements.

#### Intended Audience

This guide is intended for:

* Healthcare IT vendors
* System architects and developers
* National health authorities
* Healthcare providers
* Research infrastructures
* Digital health projects
* Standards and interoperability experts

#### Relationship with Other Specifications

The HL7 Hellas FHIR Core IG complements and aligns with several international and European initiatives, including:

* HL7 FHIR standard
* HL7 Europe Base and Core IG
* International Patient Summary (IPS)
* European Health Data Space (EHDS)
* European Electronic Health Record Exchange Format (EEHRxF)

These initiatives aim to ensure **secure and interoperable health data exchange across Europe**, enabling cross-border healthcare and supporting research and innovation.
