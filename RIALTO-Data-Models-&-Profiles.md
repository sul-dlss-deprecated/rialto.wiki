Table of Contents
=================

* [Data Models & Profiles](#data-models)
  * [Publications (aka Documents or Citations)](#publications-aka-documents-or-citations)
  * [Topics (Concepts)](#topics-concepts)
  * [Agents](#agents)
    * [Persons](#persons)
    * [Organizations](#organizations)
    * [Groups](#groups)
  * [Grants](#grants)
  * [Projects](#projects)
* [Source Mappings](#source-mappings)
  * [Named Graphs](#named-graphs)
  * [Namespaces & Schemas](#namespaces--schemas)
  * [Organizations (Profiles) mapping](#organizations-profiles-mapping)
  * [Grants (SeRA) Mapping](#grants-sera-mapping)

# Data Models & Mappings

RIALTO is primarily interested in **Publications** (articles, research output, publications, etc.), **Agents** (people, departments, agencies, organizations, etc.), and **Grants**. Each of these is represented by a data model that defines the scope of the entity and a metadata application profile that shows what information we capture about these entities for RIALTO's usage.

What is currently implemented within the phase 1 work cycle efforts is noted with an astericks (e.g. `*`). What has available or possible data sources for the field or entity type are also indicated below, with available mappings if implemented. Unimplemented modeling remains for sake of using later, as it was derived from the original user stories, not the available or known data sources.

## Publications (aka Documents or Citations)

Publications are representations of articles, research outputs, datasets, etc. If feasible, there should link to manifestations of that Work (i.e. DOI).

* **Current Sources**: Web of Science
* **Proposed / Future Sources**: Profiles, MedLine, Dimensions, SDR

See the MAP & mapping here: https://docs.google.com/spreadsheets/d/1cgSsJfa9lbThlE-4bdpLZTu74zjvzXw3D1GyozrsEBc/edit#gid=0

## Topics (Concepts)
Topics are subject areas or concepts. Works (Publications) may be associated with a Topic in our current implementation. Future implementations can have Grants, Departments, or Agents with a research area that is a Topic. 

* **Current Sources**: Web of Science
* **Proposed / Future Sources**: Profiles

See the MAP & mapping here: https://docs.google.com/spreadsheets/d/1cgSsJfa9lbThlE-4bdpLZTu74zjvzXw3D1GyozrsEBc/edit#gid=160661200

## Agents

Agents are some sort of actor involved in creating works or projects, or in supporting works or projects via grants or institutional support. 

### Persons

* **Current Sources**: CAP Profiles API (Stanford Affiliates scholarly record type info)
* **Proposed / Future Sources**: Stanford LDAP, ORCID, ISNI

See the MAP & mapping here: https://docs.google.com/spreadsheets/d/1cgSsJfa9lbThlE-4bdpLZTu74zjvzXw3D1GyozrsEBc/edit#gid=1733749800

### Organizations
  * Top level / generic: Agent: http://xmlns.com/foaf/0.1/Agent
  * Top level / generic: Organization: http://xmlns.com/foaf/0.1/Organization
  * Association: http://vivoweb.org/ontology/core#Association
  * Center: http://vivoweb.org/ontology/core#Center
  * College: http://vivoweb.org/ontology/core#College
  * Consortium: http://vivoweb.org/ontology/core#Consortium
  * Department: http://vivoweb.org/ontology/core#Department
  * Division: http://vivoweb.org/ontology/core#Division
  * Foundation: http://vivoweb.org/ontology/core#Foundation
  * Funding Organization: http://vivoweb.org/ontology/core#FundingOrganization
  * Government Agency: http://vivoweb.org/ontology/core#GovernmentAgency
  * Hospital: http://vivoweb.org/ontology/core#Hospital
  * Institute (Academic): http://vivoweb.org/ontology/core#Institute
  * Laboratory: http://vivoweb.org/ontology/core#Laboratory
  * Library: http://vivoweb.org/ontology/core#Library
  * Museum: http://vivoweb.org/ontology/core#Museum
  * Program: http://vivoweb.org/ontology/core#Program
  * Publisher: http://vivoweb.org/ontology/core#Publisher
  * Research Organization: http://vivoweb.org/ontology/core#ResearchOrganization
  * School: http://vivoweb.org/ontology/core#School
  * Student Organization: http://vivoweb.org/ontology/core#StudentOrganization
  * University: http://vivoweb.org/ontology/core#University

Field   | Predicate        | Expected Data Type    | Cardinality | Definition
------- | ---------------- | --------------------- | ----------- | ----------
@type   | rdf:type  | URI from list above | [1,n]      |  Type of the resource.
address | vcard:hasAddress | URI for vcard:Address | [0,1]       | Address for the Organization.
country | dcterms:spatial  | URI for country in address | [0,n]  | Normalized country the Organization is based in.
email address | vcard:hasEmail | string literal | [0,n] | Email address for the Organization.
administering (grant) | vivo:relatedBy vivo:Grant | URI for vivo:Grant | [0,n] | Grant administered by the Organization.
funded by (grant) | vivo:hasFundingVehicle | Grant URI | [0,n] | Grant (or contract) providing funding for the Agent (or their Position).
children organizations | obo:BFO_0000051 foaf:Organization | URI for foaf:Organization | [0,n] | Organization this organization is contains.
parent organizations | obo:BFO_0000050 foaf:Organization | URI for foaf:Organization | [0,n] | Organization this organization is a part of.
employees | vivo:relatedBy vivo:Position* vivo:relates foaf:Agent | URIs for Agents | [0,n] | Agents that hold a position in the Organization.
name | skos:prefLabel, rdfs:label | string literal | [1,1] | Primary name for the Organization.
alternate name | skos:altLabel | string literal | [0,n] | Alternate names for the Organization.
abbreviation | vivo:abbrevation | string literal | [0,n] | Abbreviated names for the Organization.
related topic areas | vivo:hasResearchArea | URI for skos:Concept | [0,n] | Topical area the Organization does research on or in.

### Groups
  * Top level / generic: Agent: http://xmlns.com/foaf/0.1/Agent
  * Top level / generic: Group: http://xmlns.com/foaf/0.1/Group
  * Committee: http://vivoweb.org/ontology/core#Committee
  * Team: http://vivoweb.org/ontology/core#Team

Field   | Predicate        | Expected Data Type    | Cardinality | Definition
------- | ---------------- | --------------------- | ----------- | ----------
@type   | rdf:type  | URI from list above | [1,n]      |  Type of the resource.
institution | obo:BFO_0000050 foaf:Organization | URI for foaf:Organization | [0,n] | Organization this organization is a part of.
name | skos:prefLabel, rdfs:label | string literal | [1,1] | Primary name for the Organization.
alternate name | skos:altLabel | string literal | [0,n] | Alternate names for the Organization.
abbreviation | vivo:abbrevation | string literal | [0,n] | Abbreviated names for the Organization.

## Grants

Grants are awards for some project(s) or work(s), usually attached to one or more lead agents (PIs) whether people or departments, and awarded or funded by an organization or agency.

* **Sources**: Web of Science (funding agency string / grant number in metadata), SERA (not done yet)
* **Types**: 
  * Top level / generic: http://vivoweb.org/ontology/core#Grant

Field        | Predicate     | Expected Data Type | Cardinality | Definition
------------ | ------------- | ------------------ | ----------- | ----------
@type        | rdf:type  | URI from list above | [1,n]      |  Type of the resource.
Grant Name   | skos:prefLabel, rdfs:label | string-literal     | [1,1]       | Name or title of the grant. 
Abstract     | vivo:abstract | string-literal     | [1,1]       | Description or abstract of the grant. 
Funds        | vivo:fundingVehicleFor | URI for vivo:Position, foaf:Agent, or bibo:Document | [0,n] | What has been funded by the Grant.
Grant Amount | vivo:totalAwardAmount | decimal-literal? | [0,1] | Amount awarded by the Grant.
Principal Investigator | vivo:relates vivo:PrincipalInvestigatorRole obo:RO_0000052 foaf:Person | URI for foaf:Person | [1,n] | Principal Investigator for the grant.
Administered By | vivo:relates vivo:AdminRole obo:RO_0000052 foaf:Organization | URI for foaf:Organization | [1,n] | Administrating Organization for the grant's funds.
Funded By    | vivo:assignedBy | URI for foaf:Organization | [1,n] | Funding Organization for the grant.
Start Date   | frapo:hasStartDate | datetime literal | [0,1] | Date the Grant support / funding starts.
End Date     | frapo:hasEndDate   | datetime literal | [0,1] | Date the Grant support / funding ends.
Award Date   | frapo:hasAwardDate | date literal     | [1,1] | Date the Grant was awarded.

## Projects

Projects here are research projects that are funded by grants or institutions, worked on by agents, and may produce multiple works. 

* **Sources**: SERA (not done yet)
* **Types**: 
  * Top level / generic: Project: http://xmlns.com/foaf/0.1/Project

Field           | Predicate     | Expected Data Type | Cardinality | Definition
--------------- | ------------- | ------------------ | ----------- | ----------
Title           | dcterms:title | string-literal     | [1,1] | Title for the project. 
Alternate title | dcterms:alternative | string-literal | [0,n] | Alternative title(s) for the project. 
Start Date   | frapo:hasStartDate | datetime literal | [0,1] | Date the Project starts.
End Date     | frapo:hasEndDate   | datetime literal | [0,1] | Date the Project ends.

# Source Mappings

## Named Graphs

Create one named graph per data source.

## Namespaces & Schemas

* RIALTO namespace base (not resolvable): http://sul.stanford.edu/rialto/
* Organizations NS: `agents/orgs/`
* People NS: `agents/people/`
* Publications NS: `publications/`
* Concepts NS: `concepts/`
* Grants NS: `grants/`
* Context nodes:
  * `context/addresses/`
  * `context/names/`
  * `context/positions/`
  * `context/relationships/`
  * `context/roles/`
* External:
  * VIVO = Namespace("http://vivoweb.org/ontology/core#")
  * OBO = Namespace("http://purl.obolibrary.org/obo/")
  * VCARD = Namespace("http://www.w3.org/2006/vcard/ns#")
  * RDF, FOAF, SKOS, RDFS, DCTERMS

## Organizations (Profiles) mapping

* Organization Identifier == $.alias (string)
* RDF.type == FOAF.Agent, FOAF.Organization
* Organization URI == RIALTO organizations namespace + organization identifier
* Organization Alias == $.alias (string)
* Children == $.children (array of strings, identifiers for each child), mapped to OBO.BFO_0000051 for each child identifier as a child organization URI
* Organization Name == $.name (string), mapped to SKOS.prefLabel & RDFS.label as a Literal
* Organization Codes == $.orgCodes (array of strings), mapped to DCTERMS.identifier as a Literal
* Parent == $.parent (string, identifier for parent), mapped to OBO.BFO_0000050 for parent identifier as a parent organization URI
* Organization Types == $.type
* Based on $.type
   * "DEPARTMENT": RDF.type, VIVO.Department
   * "DIVISION": RDF.type, VIVO.Division
   * "ROOT": RDF.type, VIVO.University (Always Stanford University)
   * "SCHOOL": VIVO.School
   * "SUB_DIVISION": VIVO.Division

## Grants (SeRA) Mapping

* URI == RIALTO grant namespace + `$.spoNumber`
* RDF.type == `VIVO.Grant`
* RDFS.label, SKOS.prefLabel == `$.projectTitle`
* DC.identifier = `$.spoNumber` + normalized form of `$.spoNumber` to aid entity resolution. normalization includes stripping out non-alphanumeric characters and downcasing alpha characters.
* FRAPO.hasStartDate == `$.projectStartDate` (parse out first 10 characters to get date string)
* FRAPO.hasEndDate == `$.projectEndDate` (parse out first 10 characters to get date string)
* VIVO.assignedBy == run value of `$.directSponsorName` through entity resolution, create entity if no matches
* VIVO.relates == get person URI using entity resolution on `$.piSunetId` or create person if no entity. construct PI role URI using rialto context roles namespace + `$.spoNumber` + `_` + `$.piSunetId`. create node relating PI role (@type of VIVO.PrincipalInvestigatorRole) to grant URI using `VIVO.relatedBy`. relate role to PI using `OBO.RO_0000052`, and relate person back to role using `OBO.RO_0000053`. relate PI to grant using URI of person as `@id` and `VIVO.relatedBy` to the grant URI.


