
Healthcare systems increasingly depend on the **secure exchange of structured health information** between multiple stakeholders, including healthcare providers, laboratories, public authorities, research institutions, and digital health platforms.

Historically, healthcare interoperability has been limited by fragmented standards and inconsistent implementations across systems and countries.

The **HL7 FHIR standard** was developed to address these challenges by providing a modern, web-based framework for healthcare data exchange.

However, the FHIR standard is intentionally flexible, allowing multiple ways to represent the same information. To achieve interoperability in practice, communities define **Implementation Guides (IGs)** that specify how the standard should be used within a particular ecosystem.

### The European Context

In Europe, interoperability efforts are increasingly coordinated through initiatives such as:

* **European Health Data Space (EHDS)**
* **European Electronic Health Record Exchange Format (EEHRxF)**
* **HL7 Europe FHIR Implementation Guides**

These initiatives aim to create a **common framework for health data exchange across the European Union**, enabling:

* cross-border healthcare services
* patient access to their health data
* secure reuse of health data for research and innovation

HL7 Europe has introduced a **layered approach to interoperability**, including:

* **Base profiles** defining common healthcare concepts
* **Core profiles** defining reusable constraints across European implementations
* **Scoped implementation guides** addressing specific domains or use cases

### The HL7 Hellas Initiative

The **HL7 Hellas FHIR Core Workgroup** was established to support the **adoption of HL7 FHIR in the Greek healthcare ecosystem**.

The initiative aims to:

* create national interoperability assets
* align Greek specifications with European frameworks
* foster collaboration between public institutions, academia, and industry
* support the development of interoperable digital health systems

The HL7 Hellas FHIR Core Implementation Guide represents the **first step towards a coordinated national interoperability framework based on FHIR**.

### Community-Driven Development

The HL7 Hellas FHIR Core IG is developed through an **open and collaborative community process**.

Contributors include:

* healthcare organizations
* public authorities
* academic institutions
* technology vendors
* standards experts

All artifacts are developed openly through the HL7 Hellas GitHub repositories and reviewed through the HL7 Hellas governance process.

### Future Evolution

The HL7 Hellas FHIR Core IG will evolve over time to:

* incorporate feedback from implementers
* align with updates from HL7 International and HL7 Europe
* support emerging EU interoperability requirements
* expand coverage to additional healthcare domains

Future domain-specific guides may include:

* ePrescription
* Patient Summary
* Laboratory data exchange
* Clinical research interoperability
* Public health registries

### References

**EU references**

* [EU Base, dev](https://build.fhir.org/ig/hl7-eu/base/)
* [EU Base R5, dev](https://build.fhir.org/ig/hl7-eu/base-r5/)
* [EU Extensions](https://build.fhir.org/ig/hl7-eu/extensions/)
* [EU Patient Summary, dev](https://build.fhir.org/ig/hl7-eu/eps/)
* [EU Medication Prescription and Dispense, dev](https://build.fhir.org/ig/hl7-eu/mpd/)
* [EU Hospital Discharge Report](https://fhir.ehdsi.eu/hdr/)
* [EU Laboratory Report](https://fhir.ehdsi.eu/laboratory/) + [EU Laboratory Report, dev](https://build.fhir.org/ig/hl7-eu/laboratory/)
* [EU Imaging Study Report, dev](https://build.fhir.org/ig/hl7-eu/imaging/)
* [EU Imaging Manifest R5, dev](https://build.fhir.org/ig/hl7-eu/imaging-manifest/)

**International references**

* [International Patient Summary](https://www.hl7.org/fhir/uv/ips/) + [International Patient Summary, dev](https://build.fhir.org/ig/HL7/fhir-ips/)
* [xShare Project IPS+, dev](https://build.fhir.org/ig/hl7-eu/xshare-ips-plus/)

**European regulatory references**

* [European Health Data Space Regulation (EHDS)](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en)
