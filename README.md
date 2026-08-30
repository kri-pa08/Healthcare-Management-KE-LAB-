# Healthcare Management Knowledge Repository

## Experiment 3

### Aim

To create a knowledge repository for a real-world business system and make it publicly accessible on a cloud-based platform such as GitHub.

## Problem Domain

The selected real-world problem is a **Healthcare Management System**.

The system represents entities, facts, relationships and rules related to healthcare management.

## Knowledge Base

The main entities are:

* Patient
* Doctor
* Disease
* Hospital
* Medicine

The main attributes include:

* Name
* Age
* Disease
* Specialization
* Symptoms

### Example Fact

Rahul is 25 years old and has Flu.

### Relationships

* Patient has Disease.
* Doctor treats Disease.

### Rule

If a patient has Flu, the system can retrieve the symptoms and treatment associated with Flu.

## Knowledge Resolution

The repository also contains rules used for knowledge resolution and instantiated decision-making.

For example, if the input disease is **Flu**, the system searches the knowledge base, matches the corresponding rule and retrieves the associated symptoms and treatment.

## Repository Structure

```text
knowledge-base/
└── healthcare_knowledge.md

decision-rules/
└── resolution_rules.md

docs/
└── experiment_report.md
```

## Relation to Previous Experiments

**Experiment 1:** Designed and constructed the knowledge base for the Healthcare Management System.

**Experiment 2:** Developed a program for knowledge resolution using facts and rules from the knowledge base.

**Experiment 3:** Created a structured knowledge repository containing the healthcare knowledge and resolution rules and made it publicly accessible using GitHub.

## Tools Used

* GitHub
* Markdown
* Artificial Intelligence concepts

## Result

A structured knowledge repository for the Healthcare Management System was created and organized into separate sections for the knowledge base, decision rules and experiment documentation. The repository is publicly accessible through GitHub.
