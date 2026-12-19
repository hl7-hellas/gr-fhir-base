
{% comment %}With a multi-language template the pages are generated in per-language folders, while the download files stay at the site root{% endcomment %}
{% assign rootpath = '' %}{% if site.data.languages.hasTranslations %}{% assign rootpath = '../' %}{% endif %}

You can download different files and aspects of this implementation guide below.

### Specification

A downloadable version of this IG is available so it can be hosted locally:

- [Entire implementation guide]({{rootpath}}full-ig.zip)

### NPM Package and Definitions

The following package file includes an NPM package file. It contains all the value sets, profiles, extensions, list of pages and URLs in the IG, etc., defined as part of this version of the Implementation Guides. This file SHOULD be the first choice whenever generating any implementation artifacts since it contains all the rules about what makes the profiles valid. Implementers must still be familiar with the specification content and profiles that apply to create a conformant implementation. See the validating profiles and resources documentation in FHIR for more information.

- [Package(compressed folder)]({{rootpath}}package.tgz)

In addition, there are format specific definition files:

- the NPM Package and Definitions resources in [JSON]({{rootpath}}definitions.json.zip), [XML]({{rootpath}}definitions.xml.zip), [TTL]({{rootpath}}definitions.ttl.zip), or [CSV]({{rootpath}}csvs.zip) format, or
- the example resources in [JSON]({{rootpath}}examples.json.zip), [XML]({{rootpath}}examples.xml.zip) or [TTL]({{rootpath}}examples.ttl.zip) format.

The source code for this Implementation Guide can be found on [GitHub](https://github.com/hl7-hellas/gr-fhir-base)

### Examples

All the examples in this Implementation Guide are available for download:

- [JSON (compressed folder)]({{rootpath}}examples.json.zip)
- [XML (compressed folder)]({{rootpath}}examples.xml.zip)
- [TTL (compressed folder)]({{rootpath}}examples.ttl.zip)

### Consolidated CSV and Excel File Representations of Profiles

All the profile information for the Implementation Guide in a single CSV or Excel file, which may be helpful to testers and analysts to review element properties across profiles in a single table:

- [CSV (compressed folder)]({{rootpath}}csvs.zip)
- [Excel (compressed folder)]({{rootpath}}excels.zip)

### Schematrons

Schematrons are also available for download:

- [Schematrons (compressed folder)]({{rootpath}}schematrons.zip)

###  Dependencies

{% include dependency-table.xhtml %}
