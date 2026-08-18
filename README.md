# HEXAGON Red Team — Capstone A

> **Status:** Guided Pass / Functional In Session  
> **Environment:** Ubuntu Operator VM (`hx-operator`)  
> **Scope:** Local Operator VM / IPv4 Loopback Only  
> **Service:** Python `http.server`  
> **Endpoint:** `127.0.0.1:8000`  
> **Privileges:** Normal User / No `sudo`  
> **External Target:** None  
> **Date:** 2026-08-17 → 2026-08-18

---

## Overview

Capstone A is a local Ubuntu integration exercise from my HEXAGON Red Team learning path.

The goal was to combine several previously studied operator fundamentals into one controlled workflow:

- execution-context verification;
- network and socket baselining;
- controlled file creation;
- local service execution;
- listener validation;
- HTTP header and body validation;
- intentional service termination;
- post-stop verification;
- evidence interpretation;
- SHA-256 integrity checking.

The technical validation chain completed successfully.

This was, however, a **guided first run**, not an independently reconstructed Capstone.

That distinction is intentionally preserved.

---

## Objective

The exercise required me to build and validate a complete local HTTP service lifecycle while keeping all activity contained to the Ubuntu Operator VM.

```text
Operator context
      ↓
Network baseline
      ↓
Controlled content
      ↓
Local HTTP service
      ↓
TCP listener
      ↓
HTTP validation
      ↓
Process termination
      ↓
Listener disappearance
      ↓
Evidence review
      ↓
Integrity verification
```

The objective was not simply to make a web page appear.

Each stage had to provide evidence for a specific part of the resulting system state.

---

## Scope and Environment

| Item | Value |
|---|---|
| Host | `hx-operator` |
| User | `ubuntu` |
| Operating System | Ubuntu Linux |
| Virtualization | VirtualBox |
| Service | Python `http.server` |
| Bind Address | `127.0.0.1` |
| Port | `8000` |
| External Target | None |
| SSH | Not used |
| Elevated Privileges | Not required |
| Write Boundary | `$HOME/hexagon/00_intro_basic` |

The HTTP service was deliberately restricted to IPv4 loopback.

No external host, production system, or remote target was involved.

---

# Execution Summary

## 1. Context and Baseline

Before starting the service, I captured the Operator context and relevant network state.

This included:

- user and host identity;
- operating-system and virtualization information;
- current working directory;
- interface addresses;
- routing state;
- listening sockets before the Capstone service existed.

Relevant network state:

```text
Loopback:   127.0.0.1/8
NAT:        10.0.2.15/24
Host-Only:  192.168.56.10/24
```

The Capstone service itself remained restricted to loopback.

---

## 2. Controlled Content and Local Service

A dedicated web root was created:

```text
$HOME/hexagon/00_intro_basic/99_scratch/capstone_a_www
```

The controlled marker was:

```html
<h1>HEXAGON CAPSTONE A OK</h1>
```

The Python HTTP service was then started on:

```text
127.0.0.1:8000
```

with the dedicated Capstone directory used explicitly as the web root.

The browser successfully rendered the expected marker.

---

## 3. Socket and HTTP Validation

While the service was running, the operating system showed a matching TCP listener on:

```text
127.0.0.1:8000
```

That proved the listener existed, but did not by itself prove that the expected HTTP content was available.

Application-level validation was therefore performed separately.

The response headers returned:

```text
HTTP/1.0 200 OK
```

The response body returned:

```html
<h1>HEXAGON CAPSTONE A OK</h1>
```

This reinforced an important distinction:

```text
TCP listener exists
        ≠
Expected HTTP response exists
```

---

## 4. Stop and Closure Validation

The foreground Python process was intentionally terminated using `Ctrl+C`.

The listener check was then repeated.

The expected `127.0.0.1:8000` match was no longer present.

The filtered post-stop check returned:

```text
1
```

In this context, exit status `1` represented the expected **no-match condition**, providing negative evidence that the Capstone listener was gone.

---

## 5. Integrity Verification

A SHA-256 manifest was created for selected evidence artifacts.

Verification returned four successful results.

The check demonstrated that the selected files matched the manifest at verification time.

It does **not** prove historical authenticity, authorship, or that the files had never previously been modified.

---

# Evidence

## Evidence 01 — Browser Validation

![Browser validation](evidence/01-browser-validation.png)

The browser rendered the deterministic Capstone marker from `127.0.0.1:8000`.

This demonstrates application-level reachability and successful retrieval of the expected controlled content.

---

## Evidence 02 — Technical Validation and Closure

![Terminal validation](evidence/02-terminal-validation.png)

This frame captures the strongest combined technical evidence from the exercise:

- listener on `127.0.0.1:8000`;
- successful HTTP response;
- expected response body;
- service termination;
- post-stop listener validation;
- expected no-match status `1`.

---

## Evidence 03 — SHA-256 Verification

![SHA-256 verification](evidence/03-sha256-verification.png)

Four selected Capstone evidence files successfully matched the generated SHA-256 manifest.

---

# Execution Friction and Corrections

The Capstone completed successfully, but the run was not clean or fully independent.

Those limitations are intentionally preserved.

## Evidence-file construction

While combining multiple shell actions using line continuation, I produced incorrect evidence-file content.

The problem was detected during review and the affected artifact was corrected.

This reinforced a simple but important rule:

```text
command executed
      ≠
artifact contains the intended evidence
```

---

## Exact syntax

Tool recognition and mechanism understanding were generally stronger than exact syntax recall.

The main weak areas were:

- complex `find` expressions;
- exact `ss` option combinations;
- some `curl` syntax;
- multi-step evidence-path orchestration.

Documentation and command help remain valid recovery mechanisms when exact syntax is not retained.

---

## SHA-256 formatting error

During manifest creation, whitespace after a trailing shell continuation character caused the command to be interpreted incorrectly.

The error was reviewed, the command was corrected, and the final verification returned four `OK` results.

---

## Workflow orchestration

The individual mechanisms were easier to understand than reconstructing the complete Capstone sequence from zero.

The full workflow involved multiple stages, evidence files, validation points, and exact paths.

I could follow and interpret most of those components during execution, but the complete orchestration is not yet independently stable.

---

# What I Demonstrated

During this run I demonstrated working understanding of:

- execution context and baselining;
- controlled write boundaries;
- loopback-only service exposure;
- process and listener relationships;
- socket-level vs application-level validation;
- HTTP header and body validation;
- intentional service termination;
- post-stop negative evidence;
- exit-status interpretation;
- evidence sufficiency;
- SHA-256 manifest verification;
- limitations of integrity claims;
- reviewing actual evidence instead of assuming a successful command produced the intended state.

A key shift in this Capstone was moving from:

> "Did the command run?"

toward:

> "What exactly does this observation prove?"

---

# Current Limitations

This repository does not represent the exercise as independent mastery.

Current limitations include:

- full Capstone orchestration from zero is not yet independently stable;
- exact `ss` syntax remains weaker than the underlying socket model;
- `curl` syntax remains relatively unfamiliar;
- complex `find` construction still requires documentation or support;
- evidence-file and path orchestration creates additional cognitive load;
- technical English documentation was scaffolded and is assessed separately from technical reasoning.

---

# Assessment

| Area | Current Assessment |
|---|---|
| Capstone Execution | **Successful** |
| Curriculum Result | **Completed** |
| Learning Evidence | **Guided Pass / Functional In Session** |
| Independent Mastery | **Not Yet Tested** |
| Mechanism Understanding | Stronger than exact syntax recall |
| Workflow Orchestration | Developing |
| Evidence Interpretation | Functional |
| Technical English Authoring | Developing / Scaffolded |

The result is intentionally neither downgraded to simple instruction-following nor upgraded to independent mastery.

The integrated workflow completed successfully, while full independent reconstruction remains a future validation target.

---

# Final Status

```text
CAPSTONE A

Execution:             SUCCESSFUL
Learning State:        GUIDED PASS
Functional In Session: YES
Independent Mastery:   NOT YET TESTED
External Target:       NONE
Portfolio Record:      COMPLETE
```

This repository preserves the current learning state honestly.

The goal is not to make every exercise appear effortless.

It is to make technical development visible over time.
