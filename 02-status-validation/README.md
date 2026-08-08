# 02 — Status Validation

## Overview

This exercise simulates a workflow decision based on the status of a banking request.

The system receives a single status and determines the appropriate operational action.

## Business Rules

| Status | Result |
|---|---|
| APROVADO | PAGAMENTO |
| PENDENTE | ANALISE_MANUAL |
| NEGADO | ENCERRAMENTO |
| Any other value | ERRO_STATUS |

## Example

### Input

```text
APROVADO