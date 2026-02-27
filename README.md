# DDS Interoperability Scenarios

## Purpose

This repository provides interoperability test scenarios for systems that use the Object Management Group (OMG) Data Distribution Service (DDS).

Many domain standards and application-layer specifications define:

* A set of DDS Topics
* The associated data types
* The required Quality of Service (QoS) settings for DataWriters and DataReaders
* Expected communication behavior between publishers and subscribers

The goal of this repository is to validate that independent implementations of those specifications interoperate correctly when built on different DDS vendor products.

These tests focus on **interoperability at the application level**, not on DDS specification conformance itself. They verify that applications using the same domain specification — but potentially different DDS implementations — can:

* Discover each other
* Match endpoints correctly
* Exchange data successfully
* Preserve the semantic expectations of the specification (topics, types, and QoS behavior)

---

## Scope

This repository is intended for:

* Standards organizations defining DDS-based specifications
* Vendors implementing those specifications
* Integrators validating multi-vendor deployments
* Conformance and interoperability test events

It is not:

* A DDS middleware implementation
* A vendor benchmark suite
* A replacement for DDS conformance testing

Instead, it validates **correct use of DDS as required by higher-level specifications**.

---

## Repository Organization

The repository contains subdirectories for each specification that defines DDS-based communication.

```
standards/
  <specification-1>/
  <specification-2>/
  <specification-3>/
```

Each specification directory contains one or more interoperability scenarios derived from that specification.

A scenario typically includes:

* The DDS Topics defined by the specification
* The associated data types
* The required QoS settings for writers and readers
* A test mechanism that validates communication and behavior

The internal structure of each specification directory may differ, because:

* Some specifications define types using OMG IDL
* Others may define types via XML, XSD, or other mechanisms
* Some rely on static type generation, others on dynamic type discovery
* The testing mechanism may vary depending on the specification’s requirements

What is common across all specifications is the objective:

> Validate that applications built according to the same specification interoperate correctly across different DDS vendor implementations.

---

## Interoperability Model

Each scenario generally exercises the following pattern:

1. A publishing application creates DataWriters for the Topics defined by the specification, using the required data types and QoS.
2. A subscribing application creates matching DataReaders using the required types and QoS.
3. The test verifies that:

   * Endpoint matching occurs as expected
   * Data is successfully delivered
   * Data contents are correct
   * Required QoS behavior is observed

The DDS vendors used by the publisher and subscriber may differ. Successful completion demonstrates interoperability at the specification level.

---

## Vendor Neutrality

This repository is vendor-neutral. Scenarios are defined in terms of:

* Topics
* Types
* QoS requirements
* Observable communication behavior

They do not depend on vendor-specific extensions or tooling.

Multiple DDS implementations may be used to execute the same scenario.

---

## Contribution Model

New specifications or scenarios may be added under the appropriate `standards/` subdirectory.

Each contribution should clearly identify:

* The specification name and version
* The scenario being tested
* The expected interoperability behavior

Detailed internal structure may vary by specification, but the overall objective remains consistent:
**repeatable, vendor-neutral interoperability validation.**

---

## Intended Outcome

By maintaining a shared, public set of interoperability scenarios:

* Standards bodies can validate that their DDS usage is well-defined and interoperable.
* Vendors can verify compatibility with other DDS implementations.
* System integrators gain confidence in multi-vendor deployments.

This repository serves as a practical validation layer between domain specifications and DDS middleware implementations.

---
