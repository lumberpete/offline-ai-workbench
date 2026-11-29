# <Workbench name>: specification

Version <n> · <date> · <one line of status; what is missing is in section "Known limitations and open work">

The workbench as it is now: what it is, what it provides and how it works. Its history, with the measurements behind it, is in the build log; the decisions and their reasons, cited here as "decision #n", are in the decision log.

<!-- Rules for this document: the present only; a fact once, in the section that owns it, elsewhere a reference by heading; removed components disappear entirely; updated at the end of each piece of work. Delete sections the build doesn't have. -->

## Overview

### Purpose and scope

<What the workbench is for, in a few bullets. Then: what is out of scope, explicitly.>

### Capabilities

| Capability | State | How |
| --- | --- | --- |
| <capability> | <works / partly / not built> | <role or component; section reference> |

### Principles

<The adopted principles, numbered, each one line with its decision reference.>

## Platform

### Hardware and host

| Item | Detail |
| --- | --- |
| Computer | <model, CPU, integrated GPU, RAM, OS edition> |
| GPU | <model, VRAM, how attached, driver, power limit> |
| Workbench drive | <drive, size, file system; the workbench's size> |
| Owner's shell | <shell and version; anything in its profile that affects child processes> |
| Host apps | <the few programs outside the workbench> |

<Hardware rules: docking, display connection, power limit.>

### Drive layout

<A tree of the root with one line per folder; what is tracked by git and what is not.>

### Accounts and confinement

<Each account: what it runs, what it may read and write, how its password is stored. The file-system rules. Where the permission model is kept as data, and how it is applied and checked.>

### Processes and tasks

<How the long-running processes start, as which account, in which session; the task definitions; what the owner can and cannot see of them.>

### Network

<Diagram of who talks to whom. Table: service, address, endpoints, key, started by. Firewall rules.>

### Secrets

| Secret | What it is | Protected by |
| --- | --- | --- |

## Model serving

### Router

<The model router's configuration rules, groups, logs.>

### Roles and profiles

| | <profile 1> | <profile 2> |
| --- | --- | --- |
| Selected when | | |
| `chat` | | |
| `coder` | | |
| `embed` | | |

<Measured speeds per role and profile.>

### GPU sharing

<What may share the GPU with what; who unloads whom; the memory figures that set the limits.>

## Capabilities

### Chat and tools

<Chat UI settings, as they are in the installed version, with the version named.>

### Coding

<Session files, job commands, read budget, the launcher's actions.>

### Video

<Workflows, job file format, measured times per clip, the runner's actions.>

## Launcher

### Layout

### Scripts

| Script | Runs as | Purpose |
| --- | --- | --- |

### Conventions

<Output convention, script pattern, hygiene rules, paste safety.>

## Operations

### Everyday

### Checks

<Each check: what it covers, how long it takes, its result line.>

### Logs

### Snapshots

### Provisioning and updates

### Moves and repairs

### Troubleshooting

<Symptom, cause, fix.>

## Component reference

### Versions

| Component | Version | Notes |
| --- | --- | --- |

<Then one subsection per component: its behaviours and traps, as found, with the version.>

## Known limitations and open work

**Known gaps** (accepted for now):

**Open work**, in the owner's order of interest:

## References
