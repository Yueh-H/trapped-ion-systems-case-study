# Trapped-ion control systems: sanitized case study

This repository is a public, recruiter-facing map of a trapped-ion control workflow. It explains how pulse intent can move through compilation, deterministic scheduling, readout, analysis, and guarded calibration while keeping every evidence level explicit.

[Open the interactive case study](https://yueh-h.github.io/trapped-ion-systems-engineering/)

## Problem

Quantum-control projects are easy to overstate. A simulator result, an electrical pulse capture, and a physical-ion measurement answer different questions. The engineering problem is to preserve experiment identity and verification provenance across the full path instead of collapsing them into one generic “works” claim.

## My role

- Designed Python orchestration and typed control contracts around ARTIQ/Kasli-SoC.
- Mapped primitive circuit compilation to deterministic execution and traceable readout records.
- Separated hardware adapters from experiment logic so backend changes stay bounded.
- Defined evidence gates for analysis and calibration updates.
- Documented failure paths and integration targets without presenting them as shipped hardware.

## Result

The public case study presents a reviewable architecture for:

- pulse and timing validation;
- primitive OpenQASM-to-control flow;
- deterministic software simulation;
- TTL and controlled-photon electrical emulation;
- PMT-oriented acquisition and analysis contracts;
- stale-dependency checks and guarded calibration writeback.

## Verification boundary

| Evidence level | What the public material supports | What it does not support |
|---|---|---|
| Software simulation | Deterministic contracts, compilation identity, repeatable synthetic outputs, and failure-path behavior. | Real-time electrical behavior, ion state preparation, or gate fidelity. |
| Electrical emulation | Controller-timed TTL/DDS envelopes and controlled photon/readout paths without ions. | Physical-ion operation or a calibrated quantum gate. |
| Physical-ion verification | **Not claimed by this public artifact.** | No fidelity, state-preparation, coherence, or QEC-performance conclusion should be inferred. |

## Public walkthrough

- [Measurement-aware timing](https://yueh-h.github.io/trapped-ion-systems-engineering/scope.html)
- [Architecture and adapter boundaries](https://yueh-h.github.io/trapped-ion-systems-engineering/architecture.html)
- [Verification lanes](https://yueh-h.github.io/trapped-ion-systems-engineering/verification.html)
- [Circuit-to-readout path](https://yueh-h.github.io/trapped-ion-systems-engineering/fullstack.html)
- [Evidence-gated calibration](https://yueh-h.github.io/trapped-ion-systems-engineering/calibration.html)

## Confidentiality boundary

This repository intentionally contains no lab device database, channel map, calibration constants, credentials, host information, unpublished raw data, or proprietary control code. Public diagrams and examples are sanitized, synthetic, or based on already-public technical material.

