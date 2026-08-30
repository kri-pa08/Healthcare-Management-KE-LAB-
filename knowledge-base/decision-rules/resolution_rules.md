# Healthcare Knowledge Resolution Rules

## Purpose

These rules are used for knowledge resolution and instantiated decision-making in the Healthcare Management System.

## Rule 1: Disease Search

**IF** a patient has a disease
**THEN** search for that disease in the knowledge base.

## Rule 2: Flu Information

**IF** the patient has Flu
**THEN** retrieve the symptoms and treatment associated with Flu.

## Rule 3: Disease Matching

**IF** the disease matches an available rule
**THEN** derive the corresponding symptoms and treatment.

## Example

### Input Fact

* Patient: Rahul
* Age: 25
* Disease: Flu

### Inference

The system searches for Flu in the knowledge base and matches the corresponding rule.

### Decision

The system retrieves the symptoms and treatment associated with Flu.

