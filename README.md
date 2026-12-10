# Offline AI workbench: a build recipe for you and your agent

A private AI environment on one Windows PC: chat with vision, a confined coding agent, video generation, offline Wikipedia, private document collections, photo tools and, optionally, voice generation. Everything runs on the machine. Nothing it runs can reach the internet or read outside its own folder, and the operating system enforces both, not the good behaviour of the software.

This repository describes how such a workbench was designed and built, what was learned on the way, and where the traps are. It contains no code. It is written to be handed to your own AI agent, which turns it into instructions for your hardware, your operating system and your goals.

## What this is, and what it is not

**It is** a recipe: the concept, the architecture and the reasons behind it, the working method, measured numbers from a tested build, and the gotchas that cost the most time.

**It is not:**

- an installer, a script collection or anything to clone and run;
- a kit of ready-made stacks: no Docker, no Node.js runtime, no one-click bundles. Each component is chosen, pinned, installed into its own environment and confined by the operating system, and every piece of the confinement can be inspected and tested;
- tuned for your machine. Models, versions and sizes go stale; your agent checks what is current;
- a security guarantee. The design shrinks what local AI software can reach and lets you prove it; it does not make a machine safe from everything.

## Who it is for

You want local AI whose every moving part you can inspect. You are comfortable running commands in a terminal, reading what an agent writes before you apply it, and reviewing changes in git. The reference build has a 16 GB GPU and 64 GB of RAM; [`1-hardware/sizing-your-own.md`](1-hardware/sizing-your-own.md) covers what changes with less or more. Plan for roughly 300 GB of disk if you want everything; offline Wikipedia with pictures alone is about 130 GB.

This is a build of many sessions, not an afternoon.

## What you can end up with

- **A coding agent that only writes code.** It runs as its own account with access to a copy of one project: no shell, no code execution, no network. You review its diffs and run the tests. Work runs as jobs, driven by commands:
  - `/jobrefine` turns a hurried goal into a refined one before the job starts: it asks you what the goal leaves open, and sends you research briefs for the facts an offline model can't look up, which you answer in files;
  - `/jobstart` writes the job's plan before the first edit, from your goal or the refined one;
  - `/jobnext` adds a follow-up to the plan;
  - `/jobsleep` distils the working buffer into files on disk: the plan brought up to date, and a checkpoint of what the agent has learned. The job then survives a compaction, a new conversation or a powered-off PC;
  - `/jobresume` picks the job up in a fresh context and waits;
  - `/jobreview` reviews the plan or the changes as an adversary, in a fresh context, and changes nothing;
  - `/jobend` folds what lasts into a curated knowledge file that you approve.

  Reads are planned within a budget from an inventory of the part of the project in scope, so large codebases don't overflow the context.
- **Video generation you can leave running.** ComfyUI with native nodes only, driven over its API by a batch runner:
  - a job file names the reference frames (a first one, and any of a middle, late and last one), the prompt variants, the models and the number of takes;
  - prompts and the handling of the reference frames are stabilised first in 320p runs, which come back almost instantly;
  - once a prompt reliably does what it should, unattended batches render many takes at 720p;
  - model weight is traded for chances: on the reference build, LTX-2.5's distilled transformer renders a 5-second 720p clip in about 75 seconds, so a lighter model gets many attempts to hit the target;
  - each clip carries its full generation record inside its MP4 file.
- **Private knowledge, offline.** English Wikipedia with pictures, searched by the chat model through a tool; your own document collections, with the embedding model loaded only when needed; photo tools that find exact and near duplicates and search your photos by description, and never delete or move anything.
- **Voice generation and transcription.** Chatterbox Multilingual V3 speaks text in its built-in voice or clones a voice from a consented reference clip, for voiceovers and other jobs; Whisper large-v3, converted for CTranslate2, transcribes recordings and the chat's dictation. Each loads only when asked and gives the GPU back: voice after each job, transcription after ten idle minutes.
- **Chat with vision and tools** in a browser, and OpenAI-compatible APIs for your own scripts, all on localhost.

## How to use it

1. Give your agent this repository: open your coding agent in a clone of it, attach the files to a project, or give it the URL.
2. Tell it: *"Read AGENT-BRIEF.md and follow it."*
3. The agent interviews you about your hardware, operating system and goals, drafts a specification for your machine, and proposes a build order.
4. It then guides you one step at a time. You run each command and report the result; every step has a clear "succeeded when", and the next step comes only once it has.
5. Your own specification, decision log and build log are yours. They name your paths, accounts and projects, so keep them private, not in a fork of this repository.

## Map

| Folder | What is there |
| --- | --- |
| [`method/`](method/) | Working with the agent; the living documents; the build order; templates |
| [`1-hardware/`](1-hardware/) | VRAM, RAM and the integrated GPU, and how the design copes with them; the reference build; sizing other hardware |
| [`2-architecture/`](2-architecture/) | Principles; components and how they connect; isolation; offline provisioning; launchers; verification |
| [`3-capabilities/`](3-capabilities/) | The coding agent and the video pipeline, each with its templates; knowledge and photos |
| [`4-windows/`](4-windows/) | The Windows implementation and its gotchas |
| [`5-other-platforms/`](5-other-platforms/) | Linux and macOS: not done yet, to be contributed |

## Status

Built and in use on one machine with Windows 11 Pro; nothing has been done or tested on another platform ([`5-other-platforms/`](5-other-platforms/)). Models and versions are named as tested at the last update (2026-12-11); where a gotcha depends on a version, the version is given.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except two agent prompts in [`3-capabilities/coding-templates/prompts/`](3-capabilities/coding-templates/prompts/) that contain OpenCode's text, under the MIT licence ([its notice](3-capabilities/coding-templates/prompts/OPENCODE-LICENSE.txt)), and the two video workflows in [`3-capabilities/video-templates/`](3-capabilities/video-templates/), made from ComfyUI's templates, under the MIT licence ([its notice](3-capabilities/video-templates/COMFYUI-TEMPLATES-LICENSE.txt)).
