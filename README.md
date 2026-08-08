# JavaScript & n8n Automation — Business Logic

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)

## About

This repository demonstrates the implementation of simple business rules using JavaScript and workflow automation concepts with n8n.

The project was created to practice how business requirements can be translated into programmatic decision logic and automated workflows.

The scenarios are based on simplified digital banking operations, including transaction routing, status validation, and workflow action mapping.

---

## Business Context

In business operations, automation frequently depends on simple but critical decisions:

- What should happen when a transaction is approved?
- When should a process be sent for manual review?
- What should happen when an operation fails?
- What is the next action for a specific workflow status?

This project demonstrates how these decisions can be represented using JavaScript and n8n.

---

## Project Objectives

The main objectives are:

- Practice JavaScript programming logic
- Implement business rules using conditional statements
- Work with string comparisons
- Apply rule prioritization
- Use JavaScript objects for status mapping
- Implement fallback and error handling
- Understand workflow decision logic
- Translate business requirements into automation logic
- Apply JavaScript concepts in n8n workflows

---

## Technologies

- JavaScript
- n8n
- Git
- GitHub
- JSON
- Workflow Automation

---

## Project Structure

```text
n8n-javascript-logic-exercises/
│
├── README.md
│
├── 01-transaction-routing/
│   ├── README.md
│   └── solution.js
│
├── 02-status-validation/
│   ├── README.md
│   └── solution.js
│
├── 03-status-action-mapping/
│   ├── README.md
│   └── solution.js
│
└── 04-n8n-workflows/
    └── status-mapping.json