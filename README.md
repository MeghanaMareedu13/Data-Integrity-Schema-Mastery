# 🛡️ Day 5: Data Integrity Gatekeepers — Validation Rules, Picklist Dependencies, & Schema Architecture

## 🎯 Strategic Overview
Day 5 focuses on **Clean Data at the Source**. In a high-performance Salesforce Org, preventing "dirty data" is cheaper than cleaning it later. We are "brushing up" on the declarative tools that enforce business logic integrity and visualize the complex web of object relationships.

---

## 1. Validation Rules: The Data Gatekeeper
Validation Rules intercept the record saving process. They ensure that data entered by users meets your organization's specific quality standards before a record is committed to the database.

### 🧩 Logic Engine: How it works
If the formula evaluates to **TRUE**, an error is thrown and the record is **NOT** saved.

```mermaid
graph LR
    A[User Input] --> B{Validation Formula}
    B -->|Evaluates to TRUE| C[ERROR: Stop Save]
    B -->|Evaluates to FALSE| D[SUCCESS: Commit to DB]
```

### 📋 Enterprise Use Cases & Formulas
- **Conditional Requirements**: *Example: If Status is "Closed", a "Closure Reason" must be provided.*
  - `AND( ISPICKVAL(Status, "Closed"), ISBLANK(Closure_Reason__c) )`
- **Format Enforcement**: *Example: Ensure a custom Project Code starts with 'PRJ-'.*
  - `NOT( BEGINS(Project_Code__c, "PRJ-") )`
- **Cross-Object Guardrails**: *Example: Prevent editing a record if the Parent Account is marked as "Inactive".*
  - `Account.Inactive__c = TRUE`

---

## 2. Field Dependencies: Controlling the UX Flow
Field Dependencies improve the user experience by reducing "Screen Noise." They dynamically filter available options in a picklist based on a "Controlling" value.

```mermaid
graph TD
    A[Controlling Field: Country] -->|Select 'USA'| B[Dependent: States]
    A -->|Select 'India'| C[Dependent: States]
    B --> B1[California, Texas, etc.]
    C --> C1[Maharashtra, Karnataka, etc.]
```

**Key Insight**: This is a **UI-level** guardrail. It ensures users only select logically valid combinations, significantly reducing data entry errors.

---

## 3. Schema Builder: The Architect's Blueprint
The Schema Builder is the visual interface for the Salesforce data model. It allows architects to visualize, create, and modify objects and their relationships in a drag-and-drop canvas.

```mermaid
classDiagram
    class Account {
        +Name
        +Industry
    }
    class Opportunity {
        +Amount
        +Stage
    }
    class CustomObject_Project {
        +Budget__c
        +Deadline__c
    }
    Account "1" -- "*" Opportunity : Lookup/MD
    Account "1" -- "0..1" CustomObject_Project : Relationship
```

**Elite Insight**: While OWD and Sharing Rules control *visibility*, the Schema Builder helps you audit the **structural health** of your Org—identifying redundant relationships and "Object Sprawl."

---

## 🛠️ Technical Execution Checklist
- [ ] **Data Guardrails**: Deployed Validation Rules to enforce business-critical data formats.
- [ ] **Smart UI**: Configured Field Dependencies to streamline complex picklist selections.
- [ ] **Architectural Review**: Used Schema Builder to verify relationship cardinality and object connectivity.

---
*Part of the 25-Day Salesforce Mastery Sprint.*
