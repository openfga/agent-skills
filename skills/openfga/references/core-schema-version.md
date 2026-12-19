---
title: Schema Version
---

## Schema Version

Always declare `schema 1.1` in single-file models to access all OpenFGA features.

Modular models are different: the `fga.mod` manifest declares `schema: '1.2'`, and the individual module files start with `module <name>` instead of a `model` block. Only use modular models when you are asked to modularize the model.

**Incorrect (missing schema version):**

```dsl.openfga
model

type user

type document
  relations
    define owner: [user]
```

**Correct (explicit schema version):**

```dsl.openfga
model
  schema 1.1

type user

type document
  relations
    define owner: [user]
```

Schema 1.1 enables conditions, intersection, exclusion, and other advanced features.
