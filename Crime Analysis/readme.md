# Ontology-Driven Criminal Investigation Support Using Knowledge Graphs and Bayesian Networks

## Project Overview

This project focuses on developing an AI-based criminal investigation support framework using Ontology, Knowledge Graphs and Bayesian Networks.

The main objective is to organize investigation-related information such as witness statements, incidents, locations, objects and evidence records in a structured format.

The system connects related information through a knowledge graph and uses Bayesian Networks to represent uncertainty in selected evidence-related observations.

It aims to help investigators explore relationships between records, identify conflicting information and understand the sources behind each observation.

## Objectives

- Develop an ontology for representing investigation-related information.
- Construct a knowledge graph connecting cases, incidents, persons, locations and evidence.
- Maintain the source and history of recorded information.
- Identify missing, conflicting and incomplete records.
- Use Bayesian Networks to represent uncertainty in selected observations.
- Provide explanations and traceability for retrieved information.

## Key Features

- **Ontology-Based Knowledge Representation:** Organizes investigation concepts using structured classes and relationships.
- **Knowledge Graph Construction:** Connects related entities, statements, observations and evidence.
- **Source Tracking:** Maintains information about where each record originated.
- **Conflict Detection:** Identifies disagreements between witness statements and other records.
- **Bayesian Reasoning:** Models uncertainty using conditional dependencies between evidence-related variables.
- **Explainable Results:** Displays graph relationships, source records and reasoning assumptions.
- **Data Validation:** Flags missing timestamps, incomplete sources and inconsistent information.

## Technologies and Tools

The proposed implementation uses the following technologies:

- Python
- RDFLib
- Protégé (OWL Ontology)
- Knowledge Graphs
- Bayesian Networks
- pgmpy
- Neo4j (optional graph database)
- Streamlit

*Actual tools and versions should be updated according to the implementation.*

## System Workflow

1. Collect investigation records such as incident reports, witness statements and evidence details.
2. Validate records and capture their sources.
3. Map information to the investigation ontology.
4. Create entities and relationships in the knowledge graph.
5. Execute semantic queries to retrieve connected information.
6. Apply consistency rules to identify missing or conflicting records.
7. Use Bayesian Networks to examine selected uncertainties.
8. Generate explanations containing source information and assumptions.
9. Present the results for human review.

## Example Scenario

Consider a fictional investigation containing two witness statements and a CCTV observation.

One witness reports seeing a vehicle near a particular location, while another provides a different time estimate.

The system connects both observations to the same location, preserves their original sources and identifies the disagreement.

A Bayesian Network can then represent how factors such as source reliability and visibility influence the assessment of an observation.

The output helps organize information and highlight areas requiring further investigation.

## Dataset

The proposed prototype uses synthetic or fictional investigation records.

Example records may include:

- Incident details
- Witness statements
- Locations
- Objects and vehicles
- Evidence records
- Observation timestamps
- Source information
- Verification status

Real investigation data should only be used with appropriate authorization and privacy safeguards.

## Limitations

- The quality of results depends on the accuracy and completeness of input records.
- Entity resolution may require manual verification.
- Bayesian outputs depend on the selected model structure and probability values.
- Graph relationships do not establish causation or criminal involvement.
- Further implementation and evaluation are required before practical deployment.

## Future Enhancements

- Improved knowledge graph visualization.
- Integration with standardized evidence formats.
- Advanced provenance tracking.
- Better handling of conflicting records.
- More extensive Bayesian models.
- Improved investigator interface and audit functionality.

## Ethical Considerations

This system is designed strictly as an investigation-support framework.

It does not predict guilt, assign criminal responsibility or replace professional investigation and legal decision-making. All outputs require appropriate human review.

## Authors

- Bhuvanagiri Varun
- Dasari Gyan Vivek
- Lakshmi Nivas Ilapakurthy

Mahindra University

---

**Note:** This is an academic AI-based investigation-support framework intended to demonstrate knowledge representation, evidence organization and uncertainty-aware reasoning.