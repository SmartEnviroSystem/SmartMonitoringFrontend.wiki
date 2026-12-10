# Documentation template

This page is the standard template for all function documentation pages in the SmartMonitoring wiki.
**All function pages must follow this structure** to provide a consistent reading experience.

---

## Template

Copy the following structure into every new function page.

### 1. Short description

[One or two sentences describing what the feature does and why it is useful.]

---

### 2. Usage instructions

#### Prerequisites

* [Prerequisite 1 - e.g. the backend and frontend are available]
* [Prerequisite 2 - e.g. an observed object has been created]

#### Procedure

1. [First step]
    * [Sub-step or detail]
    * [Sub-step or detail]
2. [Second step]
    * [Sub-step or detail]
3. [Third step]

#### Exceptions

* [What happens when X is missing or invalid]
* [What happens when Y is not configured]

---

### 3. Optional features
* **[Feature name]:** [Description]. Requires activation in the Administration area
* **[Feature name]:** [Description]

_If the functin has no optional features, write: "This function has no optional features."_

---

### 4. Administration

How to enable, disable or configure this function:

1. [Open the administration area]
2. [Navigate to the relevant section]
3. [Toggle the function or configure the setting]

**Reference:** [Link to the related page, e.g. `Functionalities`]

_If the function has no administration options, write: "This function has no administration options."_

---

## Example

Below is an example of a function page that follows the template.



---

## Notes for contributors

- Use **British English** (e.g. `visualisation`, `labelling`, `synchronisation`)
- Use **sentence case** for titles (`Object map`, not `Object Map`)
- Use **backsticks** for technical identifiers: `masterURL`, `tbl_systemconfiguration`
- Use **quotes** for UI labels: Save, Add
- Keep the **section order** and **section titles** exactly as above
- **Do not invent content.** If a section is not documented in the source, either leave it empty, mark it "to be completed", or **cite the page where the information is actually documented** (e.g. "see [Observed object view](...), Functions 10 and 11").
