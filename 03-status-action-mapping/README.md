# 03 — Status Action Mapping

## Overview

This exercise demonstrates how workflow statuses can be mapped directly to their corresponding next actions.

Instead of using multiple conditional statements, a JavaScript object is used as a key/value mapping.

## Mapping

| Status | Action |
|---|---|
| START | VALIDATE |
| PROCESS | SAVE |
| ERROR | RETRY |
| END | FINISH |
| Other values | INVALID |

## Example

### Input

```text
START