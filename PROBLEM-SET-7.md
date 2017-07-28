# **CS5560 Knowledge Discovery and Management**

### **Name: Sreelakshmi Nandanamudi**

### **Classid:17**

## Logical knowledge representation

Knowledge representation and reasoning (KR) is the field of artificial intelligence (AI) dedicated to representing information about the world in a form that a computer system can utilize to solve complex tasks such as diagnosing a medical condition or having a dialog in a natural language.

## First-Order Logic

## First-Order Logic (FOL or FOPC) Syntax

User defines these primitives:

Constant symbols (i.e., the "individuals" in the world) E.g., Mary, 3
Function symbols (mapping individuals to individuals) E.g., father-of(Mary) = John, color-of(Sky) = Blue
Predicate symbols (mapping from individuals to truth values) E.g., greater(5,3), green(Grass), color(Grass, Green)

FOL supplies these primitives:

Variable symbols. E.g., x, y
Connectives. Same as in PL: not (~), and (^), or (v), implies (=>), if and only if (<=>)
Quantifiers: Universal (A) and Existential (E)

### Semantically and syntactically:

The goal of syntactic analysis is to determine whether the text string on input is a sentence in the given (natural) language.Semantic and pragmatic analysis make up the most complex phase of language processing as they build up on results of all the mentioned disciplines

## Description Logic

Description Logics allow formal concept definitions that can be reasoned about to be expressed. An important element of the Semantic Web. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-7/des.PNG)

## SPARQL:

SPARQL is the query language of the Semantic Web. It lets us:

* Pull values from structured and semi-structured data
* Explore data by querying unknown relationships
* Perform complex joins of disparate databases in a single, simple query
* Transform RDF data from one vocabulary to another

## SWRL:

A Semantic Web Rule Language -Combining OWL and RuleML

Semantic Web Rule Language (SWRL) based on a combination of the OWL DL and OWL Lite sublanguages of the OWL Web Ontology Language with the Unary/Binary Datalog RuleML sublanguages of the Rule Markup Language. SWRL includes a high-level abstract syntax for Horn-like rules in both the OWL DL and OWL Lite sublanguages of OWL. A model-theoretic semantics is given to provide the formal meaning for OWL ontologies including rules written in this abstract syntax.