# HEXAGON Red Team — Capstone A

> **Status:** Guided Pass / Functional In Session  
> **Environment:** Ubuntu Operator VM (`hx-operator`)  
> **Scope:** Local Operator VM / IPv4 Loopback Only  
> **Service:** Python `http.server`  
> **Endpoint:** `127.0.0.1:8000`  
> **Privileges:** Normal User / No `sudo`  
> **External Target:** None  
> **Date:** 2026-08-17

---

## Overview

Capstone A is a local Ubuntu integration exercise from my HEXAGON Red Team learning path.

The objective was not to demonstrate exploitation or interaction with an external target. The exercise was designed to combine several previously studied operator fundamentals into one controlled workflow:

- execution-context verification;
- network and socket baselining;
- controlled file creation;
- local service execution;
- listener validation;
- HTTP response validation;
- process termination;
- post-stop verification;
- evidence interpretation;
- SHA-256 integrity checking.

Unlike my earlier local-service lab, this exercise completed the intended technical validation chain successfully.

However, this was a **guided first run**, not an independently reconstructed Capstone.

That distinction is intentionally preserved.

---

## Objective

The Capstone required me to build and validate a complete local service lifecycle while keeping the activity contained to the Ubuntu Operator VM.

The validation model was:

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
HTTP headers
      ↓
HTTP body
      ↓
Process termination
      ↓
Listener disappearance
      ↓
Evidence interpretation
      ↓
Integrity verification
```

The goal was not simply to make a web page appear.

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

Before starting the controlled service, I captured the current Operator context and network state.

The baseline included:

- current user;
- user/group identity;
- hostname;
- operating-system information;
- virtualization environment;
- current working directory;
- interface addresses;
- routing state;
- listening sockets before the Capstone service existed.

This created a reference state against which later changes could be compared.

The Operator VM included:

```text
Loopback:   127.0.0.1/8
NAT:        10.0.2.15/24
Host-Only:  192.168.56.10/24
```

The service itself remained restricted to loopback.

---

## 2. Controlled Content

A dedicated web root was created for the Capstone:

```text
$HOME/hexagon/00_intro_basic/99_scratch/capstone_a_www
```

The controlled marker was:

```html
<h1>HEXAGON CAPSTONE A OK</h1>
```

Using deterministic content made the later HTTP-body validation meaningful: I knew exactly what the service was expected to return.

---

## 3. Local Service

The Python HTTP service was started using:

```bash
python3 -m http.server -b 127.0.0.1 8000 --directory "$HOME/hexagon/00_intro_basic/99_scratch/capstone_a_www/"
```

The explicit bind address restricted the listener to local IPv4 loopback.

The explicit web-root path also avoided depending on the shell's current working directory.

A browser request successfully rendered:

```text
HEXAGON CAPSTONE A OK
```

---

## 4. Socket Validation

While the service was running, the operating system showed a matching listener on:

```text
127.0.0.1:8000
```

This provided evidence that the expected TCP listener existed.

It did **not**, by itself, prove that the expected HTTP content was being returned.

That required separate application-level validation.

---

## 5. HTTP Validation

The response headers were checked separately from the response body.

Header validation returned:

```text
HTTP/1.0 200 OK
```

The response body returned the expected marker:

```html
<h1>HEXAGON CAPSTONE A OK</h1>
```

This separation was important:

```text
Listener exists
    ≠
Expected HTTP response exists
```

Socket state and application response answer different questions.

---

## 6. Stop and Closure Validation

The foreground Python process was intentionally terminated using `Ctrl+C`.

After termination, the listener check was repeated.

The expected `127.0.0.1:8000` match was no longer present.

The filtered post-stop check returned exit status:

```text
1
```

In this context, status `1` represented the expected **no-match condition**.

It was therefore negative evidence of the listener's absence rather than a failure of the Capstone.

---

## 7. Integrity Check

A SHA-256 manifest was created for selected evidence artifacts.

Verification returned four successful results:

```text
OK
OK
OK
OK
```

The check demonstrated that the selected files matched the manifest at verification time.

It does **not** prove historical authenticity, authorship, or that the files had never previously been modified.

That distinction remains important when interpreting integrity evidence.

---

# Evidence

## Evidence 01 — Browser Validation

![Browser validation](evidence/01-browser-validation.png)

The browser rendered the deterministic Capstone marker from:

```text
127.0.0.1:8000
```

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

Rather than publishing many small screenshots, I selected one frame that preserves the most useful parts of the lifecycle.

---

## Evidence 03 — SHA-256 Verification

![SHA-256 verification](evidence/03-sha256-verification.png)

Four selected Capstone evidence files successfully matched the generated SHA-256 manifest.

---

# Execution Friction and Corrections

The Capstone completed successfully, but the run was not clean or fully independent.

Those limitations are part of the record.

## Evidence-file command construction

While attempting to combine multiple shell actions using line continuation, I produced incorrect evidence-file content.

I detected the problem during review and corrected the affected artifact rather than treating command completion as proof that the saved evidence was correct.

This reinforced an important distinction:

```text
command executed
      ≠
artifact contains the intended evidence
```

---

## Exact syntax was not consistently independent

I generally understood **which tool was needed and why**, but several exact command constructions were not stable enough to reproduce from memory.

The main weak areas were:

- complex `find` expressions;
- exact `ss` option combinations;
- some `curl` syntax;
- multi-step evidence-path orchestration.

This is an important distinction in my current development:

```text
tool recognition
      ↓
mechanism understanding
      ↓
exact syntax generation
      ↓
full workflow orchestration
```

Those layers are not yet equally strong.

---

## SHA-256 command formatting error

During manifest creation, whitespace after a trailing shell continuation character caused the command to be interpreted incorrectly.

The resulting error was reviewed and the manifest command was rebuilt correctly.

The final verification returned four `OK` results.

This was a small syntax error, but it was useful because it showed how minor shell formatting can change command interpretation.

---

## Workflow orchestration

The individual mechanisms were considerably easier for me to understand than reconstructing the complete Capstone sequence from zero.

The exercise involved sixteen execution stages, multiple evidence files, validation points, and exact paths.

I could follow and interpret most of those components during execution, but the complete sequence is not yet independently stable.

---

# What I Demonstrated

During this run I was able to demonstrate working understanding of:

- execution context and environment baselining;
- controlled write boundaries;
- loopback-only service exposure;
- relationship between process and listening socket;
- distinction between socket-level and HTTP-level validation;
- header vs body validation;
- intentional service termination;
- post-stop negative evidence;
- exit-status interpretation;
- evidence sufficiency;
- basic SHA-256 manifest verification;
- limitations of integrity claims;
- reviewing evidence rather than assuming a command produced the intended result.

One of the strongest improvements compared with my earlier work was thinking less in terms of:

> "Did the command run?"

and more in terms of:

> "What exactly does this observation prove?"

---

# Current Limitations

This repository intentionally does not represent the exercise as independent mastery.

The current limitations are:

- full Capstone orchestration from zero is not yet independently stable;
- exact `ss` syntax remains weaker than the socket model itself;
- `curl` syntax remains relatively unfamiliar;
- complex `find` construction still requires support or documentation;
- evidence filenames and path orchestration create significant cognitive load;
- professional English technical writing is currently weaker than my technical understanding.

The English documentation in this repository should therefore not be interpreted as evidence that I can yet produce equivalent professional English reporting unaided.

Technical reasoning and English authoring are separate skills in my current learning state.

---

# Assessment

| Area | Current Assessment |
|---|---|
| Capstone Execution | **Successful** |
| Curriculum Result | **Completed** |
| Learning Evidence | **Guided Pass / Functional In Session** |
| Independent Mastery | **Not Yet Tested** |
| Mechanism Understanding | Stronger than exact syntax recall |
| Full Workflow Orchestration | Developing |
| Evidence Interpretation | Functional |
| Technical English Authoring | Developing / Scaffolded |

The result is deliberately neither downgraded to "I only followed instructions" nor upgraded to independent mastery.

I successfully completed the integrated workflow and understood much of what the individual stages were doing.

At the same time, I would not yet be able to reconstruct the complete sixteen-step Capstone from zero without reference material or documentation.

Both facts are part of the current state.

---

# Progression

This repository is part of a longer practical learning record.

An earlier local-service exercise documented an incomplete independent attempt and several foundational failures around process control, command recovery, and validation completeness.

Capstone A shows progression from that earlier state:

- the service lifecycle is clearer;
- listener and HTTP validation are separated correctly;
- header and body validation are both present;
- post-stop status is explicitly captured;
- evidence interpretation is more deliberate;
- integrity checking is integrated into the workflow.

The progression is not complete.

The next objective is not to erase the remaining weak areas, but to see whether the same underlying skills can later be reconstructed with less scaffolding and in changed contexts.

---

# Final Status

```text
CAPSTONE A
Execution:           SUCCESSFUL
Learning State:      GUIDED PASS
Functional In Session: YES
Independent Mastery: NOT YET TESTED
External Target:     NONE
Portfolio Record:    COMPLETE
```

This repository is intended to preserve development honestly.

The goal of the learning record is not to create a history in which every exercise appears effortless.

It is to make improvement visible over time.
