# 01 — Transaction Routing

## Overview

This exercise simulates a simple transaction routing workflow in a digital banking environment.

The program receives three pieces of information:

- Event type
- Transaction status
- Current workflow stage

Based on these inputs, the program determines the appropriate next action.

## Business Rules

| Event | Status | Stage | Result |
|---|---|---|---|
| PIX | OK | validar | PROCESSAR |
| TED | OK | validar | AGENDAR |
| Any | ERRO | Any | FALHA |
| Any | Any | revisar | ANALISAR |
| Any | Any | Any other | IGNORAR |

## Example

### Input

```text
PIX
OK
validar