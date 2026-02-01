# OpenStitch Specification v0.1

## 1. Purpose
OpenStitch defines an open, machine-readable format for knitting and crochet patterns.
The specification separates pattern logic from presentation.

## 2. Design Goals
- Human-readable
- Machine-validatable
- Parametric
- Remix-friendly
- Tool-agnostic

## 3. Versioning
The `openStitchVersion` field specifies which version of the specification a pattern conforms to.
This document defines version 0.1.

## 4. Core Concepts

### 4.1 Pattern
A pattern is a YAML document describing one or more textile structures.

### 4.2 Piece
A piece represents a continuous knitted or crocheted structure.
A piece MUST define a `type`.

Valid types:
- `tube`
- `flat`

### 4.3 Sections
A section represents a logical subdivision of a piece.
Sections MAY define a number of rows or an expression that evaluates to rows.

### 4.4 Expressions
Expressions are evaluated by the OpenStitch runtime.
They MUST be pure, deterministic and side-effect free.

Allowed:
- Arithmetic operators
- References to parameters and gauge values

Not allowed:
- Loops
- Conditionals
- Function definitions

## 5. Validation
Structural validation MUST be performed using the official OpenStitch JSON Schema.
Semantic validation is implementation-specific.
