+++
menuPre = "<i class='fa-fw fas fa-scroll'></i> "
title = 'TLA+ Foundation Grant Recipients'
linkTitle = 'Grant Recipients'
description = "The TLA+ Foundation is pleased to announce the projects that have been funded by the TLA+ Foundation Grant Program. Grant recipients are selected based on their potential to advance TLA+ technology and benefit the broader community."
date = 2026-03-02T00:00:00-07:00
draft = false
weight = 50
+++

TLA+ Foundation is pleased to announce that the following projects have been funded by the TLA+ Foundation Grant Program.

## 2026

### Hardened Testing of TLA+ Model Checkers

**Lead:** Igor Konnov
**Grant:** $65,025

In 2026, frontier AI tools have adopted the TLA+ trifecta
[TLC](https://github.com/tlaplus/tlaplus),
[Apalache](https://github.com/apalache-mc/apalache), and
[TLAPS](https://proofs.tlapl.us/doc/web/content/Home.html) for protocol
verification, alongside Lean 4. As LLMs rely on the verdicts of model checkers
and proof assistants to guide specification and verification, these formal
verification tools must themselves be as free of bugs as possible.  Until
recently, soundness and completeness issues in these tools were mostly found by
human experts. A bug in a verification tool has two consequences: (1) a false
negative may misguide AI-driven proof search, and, more importantly, (2) a false
positive may give designers false confidence in a protocol, which an attacker's
AI tool can exploit.

This project develops [FuzzTLA](https://github.com/tlaplus/fuzztla), a framework
for systematic, hardened testing of the two TLA+ model checkers, TLC and
Apalache. Following differential testing, we run both checkers on generated
inputs and cross-check their results; for features unsupported by Apalache, we
compare single-worker TLC against multi-worker TLC. Test generation combines
**property-based**, **mutation**, and **metamorphic** testing with **random
graph generation**.  Running the framework in August-December 2026, while
building it, we **found 110
[issues](https://github.com/tlaplus/model-checker-hardening/issues)**, including
4 parsing bugs in SANY (one regression), 4 defects causing incorrect verdicts in
TLC (one a race condition), 17 in Apalache, 21 issues in Manyan (one causing
incorrect verdicts), 2 issues in the Java overrides of the TLA+ Community
Modules, and 9 performance issues.

Read a [detailed report](https://arxiv.org/abs/2612.06013) about the design of
FuzzTLA and the issues found during its execution.

## 2025

### TLAPS Proof Decomposition in VSCode

**Lead:** Karolis Petrauskas  
**Grant:** $12,800

In this project, a tool for proof decomposition has been implemented. It works by proposing user actions (refactorings) applicable at the current step to split a proof step into simpler ones, thus guiding a user through the proving process while decisions are mechanical. The tool is implemented as a part of the Language Server for the TLAPS and provides suggestions as LSP Code Actions. The TLAPS language server is currently integrated with the VSCode editor. Still, the proof decomposition actions are implemented in an editor-agnostic manner. They can also be incorporated into other editors.

The majority of the decomposition suggestions are based on the introduction and elimination rules of propositional logic. Their application accounts for a significant fraction of the proof's steps and is often quite mechanical. Nevertheless, the user is still responsible for deciding which actions to choose, in what order, which facts to expand, and, of course, the overall strategy of the proof. The tool also suggests definitions to expand in the current proof obligation and to introduce subproofs.

The next step is to integrate the proof decomposition actions into the proof obligation view, thereby making the tool more visible to the user. This requires a VSCode-specific implementation. Also, more proof decomposition suggestions can be implemented in this framework by reusing existing building blocks.

## 2024

### PlusCal Extensions, Unicode Adoption, and TLC Improvements

**Lead:** Andrew Helwer  
**Grant:** $93,000

This project focuses on TLA⁺ parsing infrastructure, with the overall goal of unifying development resources toward a single parser: SANY, the Syntactic ANalYzer, implemented in the core Java-based TLA⁺ tools. The largest work item is to change the TLA⁺ Proof System (TLAPS) parser to use SANY instead of its existing OCaml-based parser. This goal required preliminary work developing large implementation-independent test corpora for TLA⁺ parsing, including standardized error codes. That work unlocked additional SANY functionality such as incremental parsing of expressions. The project also includes documentation work: a developer onboarding tutorial was created on how to write a TLA⁺ parser & interpreter from scratch, covering the unique challenges of working within the language. Further documentation work will cover how to consume SANY's parse tree for the development of novel TLA⁺ applications.

### Fully Compositional Inductive Invariant Inference in TLA+

**Leads:** Ian Dardik and Eunsuk Kang  
**Grant:** $42,000

A key advantage to formal methods, such as TLA+, is the ability to *verify* that a specification is correct with respect to its desired properties. While the TLC model checker can show correctness for finite instances of a specification, it is often necessary to find an *inductive invariant* to prove that the specification is correct for all possible instances.

Inductive invariants are logical formulas that are notoriously complex and hard to create manually. As a result, the problem of automated *inductive invariant inference* is an active research topic. Despite recent progress in this area, complex specifications, such as Raft, currently remain out of reach for the state-of-the-art invariant inference tools.

This TLA Foundation-funded research project proposed *fully compositional* inductive invariant inference with the goal of extending invariant inference to complex, real-world specifications. The main innovation is the first divide-and-conquer framework for invariant inference. The framework verifies a TLA+ specification in the following four steps: (1) Decomposition: decompose the specification into smaller components, (2) Contract Creation: create an *assume-guarantee contract* for each component, (3) Local Inference: infer a *local inductive invariant* to prove each component’s contract, and (4) Global Correctness: by construction, the conjunction of all local invariants is an inductive invariant *for the entire system*.

The project team built an algorithm for synthesizing assume-guarantee contracts for TLA+ components, implemented in a research prototype tool called [Carini](https://github.com/cmu-soda/carini), which is publicly available for use by the TLA+ community.

The project team completed several case studies that use the fully compositional invariant inference framework to verify TLA+ specifications. Most encouragingly, they used the framework to semi-automatically verify a specification of Raft used at MongoDB. The project team views these results as a call for future research into compositional inductive invariant inference.

