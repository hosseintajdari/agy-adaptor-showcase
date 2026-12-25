# AGY Adaptor

**An OpenAI-compatible face for a CLI endpoint.**

[English](README.md) · [فارسی](README.fa.md)

![Status](https://img.shields.io/badge/status-in%20build-0969da?style=flat-square) ![Core](https://img.shields.io/badge/core-private-57606a?style=flat-square) ![Evidence](https://img.shields.io/badge/evidence-dated%202026--12--25-1a7f37?style=flat-square)



> This is a public showcase. The product core is private; no operational
> code, keys or user data are published here. Status figures below are
> read from the private repository and dated 2026-12-25, so the work can be
> judged on evidence rather than claims.

## The problem

Useful model capacity hides behind a command-line tool that speaks no standard API, so editors and agents cannot use it.

## Who it serves

A developer who wants several clients — editor, agent, chat — sharing one endpoint through the interface they already speak.

## Design

- OpenAI-compatible surface: streaming, tool calls and finish reasons translated faithfully.
- Multi-client serving with process-group isolation and two-phase termination.
- A self-healing watchdog pipeline instead of manual restarts.
- One honest model contract, advertised as what it is.

## Architecture, at showcase level

Python adapter and watchdog pipeline. This showcase publishes no endpoints, credentials, routing details or code.

## Honest status — 2026-12-25

| Evidence | Figure |
| --- | --- |
| Repository created | **2026-10-17** |
| Python in the private core | **~139 KB** |
| Open pull requests | **3, CI red** |
| Last core activity | **2026-11-21** |

The open pull requests still have red CI and are not claimed as merged; the pipeline is paused, not polished.

## Why a private core with a public showcase

The users' data is a trust and the core is the asset. This page shows the
problem, the design and the dated evidence — enough for an employer or
partner to judge the work, nothing an imitator can lift.
