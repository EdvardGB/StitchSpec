# StitchSpec Specification v1.0 (Draft)

## 1. Purpose & Scope

StitchSpec is an open, declarative specification for describing knitting and crochet patterns in a machine-readable and human-readable way. The primary goal is to enable **parameterized, adaptable, and verifiable patterns** that can be rendered into multiple outputs (text instructions, size variants, and 3D visualizations) from a single source of truth.

StitchSpec explicitly aims to solve common problems in traditional patterns:

* Poor fit due to fixed sizes
* Gauge mismatch between knitter and designer
* Ambiguous or underspecified instructions
* Difficulty remixing or adapting patterns

Out of scope (v1.0):

* Yarn substitution recommendations beyond basic metadata
* Artistic judgment or stylistic optimization
* Physical simulation of fabric drape

---

## 2. Core Concepts

### Pattern

A Pattern is a complete, self-contained description of a textile object, defined declaratively and parameterized for adaptation.

### Manifest

A Manifest is a YAML document conforming to this specification. It is the single source of truth.

### Gauge

Gauge describes the relationship between physical dimensions and stitch/row counts, derived from a user-provided swatch.

### Swatch

A Swatch is a 10×10 cm (default) sample knitted or crocheted by the user, used to calculate gauge.

### Geometry

Geometry defines the target physical shape and dimensions of the object, independent of stitch patterns.

### Stitch Pattern

A Stitch Pattern defines local stitch behavior (e.g. stockinette, rib, cables) and may affect effective gauge.

### Variant

A Variant is a concrete instantiation of a Pattern with all parameters resolved (e.g. a specific body size and gauge).

---

## 3. Design Principles

* Declarative, not imperative
* Deterministic outputs
* Explicit assumptions
* Human-readable first, machine-validatable always

---

## 4. StitchSpec Manifest Format

### 4.1 Top-level Structure

```yaml
stitchspec: "1.0.0"
metadata:
geometry:
gauge:
stitch_patterns:
shaping:
```

All keys listed above MUST be present unless explicitly stated otherwise.

---

## 5. Metadata

```yaml
metadata:
  name: string
  craft: knitting | crochet
  author: string
  difficulty: beginner | intermediate | advanced
  units: metric
```

---

## 6. Gauge & Adaptation

### 6.1 Swatch Input

```yaml
gauge:
  swatch:
    width_cm: 10
    height_cm: 10
    stitches: number
    rows: number
```

The user MUST provide stitch and row counts measured from their own swatch.

### 6.2 Effective Gauge

Effective gauge MUST be calculated as:

* stitches_per_cm = stitches / width_cm
* rows_per_cm = rows / height_cm

---

## 7. Geometry

Geometry defines target physical dimensions and MUST be independent of stitch patterns.

```yaml
geometry:
  body:
    chest_circumference_cm: number
    body_length_cm: number
```

All geometry values MUST be expressed in physical units.

---

## 8. Stitch Patterns & Gauge Modifiers

```yaml
stitch_patterns:
  stockinette:
    width_factor: 1.0
    height_factor: 1.0
  rib_1x1:
    width_factor: 0.85
    height_factor: 1.0
```

### Rules:

* width_factor < 1.0 indicates horizontal contraction
* Effective stitch gauge MUST be multiplied by width_factor when applied

This mechanism ensures that **pattern adaptation does not break geometry**.

---

## 9. Shaping

Shaping defines how geometry is translated into stitch counts.

```yaml
shaping:
  body:
    construction: top_down
    cast_on:
      expr: chest_circumference_cm * stitches_per_cm
```

Expressions MUST be pure and side-effect free.

---

## 10. Validation Rules (Non-exhaustive)

* All calculated stitch counts MUST be integers
* Negative or zero stitch counts MUST invalidate the manifest
* All expressions MUST be resolvable with provided parameters

---

## 11. Determinism Requirements

* Same manifest + same inputs MUST produce identical variants
* All rounding behavior MUST be explicitly defined (default: round to nearest integer)

---

## 12. Outputs (Non-normative)

An implementation MAY generate:

* Text instructions
* Size tables
* 3D visualizations

These are derived artifacts and NOT part of the manifest.

---

## 13. Versioning & Governance

* Semantic versioning
* Breaking changes require major version bump
* Proposals via public repository discussion
