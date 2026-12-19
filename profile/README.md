## Hi there 👋

**Dolfin** is an open-source language for modelling knowledge: clean, readable, and designed to be understood by domain experts, developers, and data architects alike.

### What is Dolfin?

Dolfin (`.dlf`) is an indentation-based ontology definition language that compiles to OWL/RDF (Turtle). Think of it as a schema language with superpowers:

```dolfin
concept Animal:
  has name: one string
  has species: one Species
  has vaccinations: Vaccination

concept Dog:
  sub Animal
  has breed: optional string
  has neutered: one boolean

rule flag_unvaccinated:
  match:
    ?animal a Animal
    none:
      ?animal vaccinations ?_
  then:
    ?animal a UnvaccinatedAnimal
```

No braces, no boilerplate, just your domain, clearly expressed.

### What makes it different?

| Traditional schema | Dolfin ontology |
|---|---|
| `name` column of type `text` | `name` must have **exactly one** value |
| Foreign key to `vet_id` | An intern **cannot** treat an emergency |
| ❎ | An unvaccinated animal is **automatically** flagged |
| ❎ | `Animal` here **is the same concept** as `fao:Animal` in the global species registry |

Dolfin separates *what your data means* from *where it is stored*. The same model drives validation, feeds a reasoning engine, and serves as shared vocabulary across a team.

### Key features

- **Python-like syntax**: indentation-based blocks, no braces
- **Rich type system**: primitives, references, enumerations, cardinality modifiers (`one`, `optional`, `any`, `some`)
- **Inference rules**: SWRL-style `match`/`then` blocks for automated reasoning
- **Quantifier constraints**: `at least N`, `at most N`, `exactly N`, `between N M`
- **Interoperability**: prefix declarations link your model to external IRI namespaces
- **Compiles to OWL/RDF Turtle**: works with any standards-compliant reasoner or graph store

### 🛝 Try it in your browser

No installation needed ➡️ visit **[dolfin.fr/playground](https://www.dolfin.fr/playground)** to experiment with Dolfin directly in your browser.

The playground is a fully featured in-browser environment powered by WebAssembly:

- **Live editor** with syntax highlighting, bracket matching, and real-time diagnostics
- **Language server** built in, hover for type info, autocomplete as you type, quick-fix suggestions
- **Multiple output tabs** view the parsed AST, compiled OWL/RDF Turtle, an SVG class diagram, or an interactive graph
- **Graph view**, explore your ontology as a node-link diagram; drag nodes, filter by data properties, and see relationships at a glance
- **Multi-file packages**, work with several `.dlf` files at once, just like a real project
- **Load & save**, import or export your whole package as a `.zip`
- **Built-in examples**, start from the Happy Paws veterinary clinic model or an HR ontology

### The ecosystem

Everything is open source under the MIT license, and almost all of it is written in Rust. Most crates are published on [crates.io](https://crates.io/search?q=dolfin).

```text
 .dlf files ──▶ rowl ──▶ dolfin-analysis ──▶ irukame ──▶ Turtle / OWL / N3 rules ──▶ retox, dolfin-shacl
               (parse)    (resolve, check)   (generate)                              (reason, validate)
```

#### Command line

| Repository | What it does |
|---|---|
| [**radeau**](https://github.com/dolfin-team/radeau) | The Dolfin CLI: create a package, lint, format, build to Turtle or N3 rules, and serve a local playground |
| [**radeau-plugin**](https://github.com/dolfin-team/radeau-plugin) | Protocol shared by `radeau` and its external `radeau-*` plugins (completion, interactive prompts) |

#### Language core

| Repository | What it does |
|---|---|
| [**rowl**](https://github.com/dolfin-team/rowl) | Parser for Dolfin: turns `.dlf` files and packages into a typed AST |
| [**dolfin-analysis**](https://github.com/dolfin-team/dolfin-analysis) | Semantic analysis: symbol index, type resolution, type checking |
| [**dolfin-lint**](https://github.com/dolfin-team/dolfin-lint) | Configurable linter with span-precise diagnostics and automatic fixes |
| [**dolfin-diagnostic**](https://github.com/dolfin-team/dolfin-diagnostic) | Diagnostic types (severity, codes, spans) shared by the whole toolchain |
| [**dolfin-datetime**](https://github.com/dolfin-team/dolfin-datetime) | Date, time, datetime and duration literals (`June 1st 2026`, `2:30 pm CET`) to XSD values |
| [**dolfin-units**](https://github.com/dolfin-team/dolfin-units) | Physical quantities (`42 km/h`): parsing, dimensional algebra, unit conversion |
| [**dolfin-query**](https://github.com/dolfin-team/dolfin-query) | Translates Dolfin `query` definitions to SPARQL 1.1 `SELECT` |
| [**dolfin-locks**](https://github.com/dolfin-team/dolfin-locks) | Reads the on-disk import locks of a package and loads the locked ontologies |

#### Code generation and interchange

| Repository | What it does |
|---|---|
| [**irukame**](https://github.com/dolfin-team/irukame) | Code generation: emits Turtle/OWL and N3 rules from a loaded package, with a plugin trait for other targets |
| [**mekarui**](https://github.com/dolfin-team/mekarui) | The reverse of irukame: converts Turtle/RDF (OWL, RDFS, SKOS) back into a Dolfin package. Not published yet |
| [**dolfin-ir**](https://github.com/dolfin-team/dolfin-ir) | Intermediate representation emitted by the compiler (concepts, properties, units, form layouts), wasm-safe |
| [**dolfin-form-ir**](https://github.com/dolfin-team/dolfin-form-ir) | Form specifications derived from SHACL shapes, for form runtimes to render |
| [**glossary-ir**](https://github.com/dolfin-team/glossary-ir) | Data types for the glossary pipeline and import interfaces |

#### Reasoning and validation

| Repository | What it does |
|---|---|
| [**retox**](https://github.com/dolfin-team/retox) | Forward-chaining RDFS/OWL reasoner with N3 rules, stratification, proof trees (`explain`, `whynot`) and SPARQL |
| [**dolfin-shacl**](https://github.com/dolfin-team/dolfin-shacl) | SHACL Core and SHACL-AF validation over RDF graphs and retox reasoning datasets |
| [**rdfs-hierarchy**](https://github.com/dolfin-team/rdfs-hierarchy) | `rdfs:subClassOf` / `rdfs:subPropertyOf` index with cached transitive closure, used by retox and dolfin-shacl |

#### Editor support

| Repository | What it does |
|---|---|
| [**dolfin-lsp**](https://github.com/dolfin-team/dolfin-lsp) | Language server over stdio for `.dlf` files, with syntax-level support for Turtle (`.ttl`) |
| [**dolfin-lsp-core**](https://github.com/dolfin-team/dolfin-lsp-core) | Transport-agnostic language server logic (native and WebAssembly): diagnostics, completion, hover, rename, code actions |
| [**turtle-lsp-core**](https://github.com/dolfin-team/turtle-lsp-core) | Syntax-level language server logic for Turtle files |
| [**turtle-index**](https://github.com/dolfin-team/turtle-index) | Lossless Turtle statement splitter (spans, prefixes, subjects) behind turtle-lsp-core |
| [**tree-sitter-dolfin**](https://github.com/dolfin-team/tree-sitter-dolfin) | Tree-sitter grammar: highlighting, indentation, folds and text objects for Helix, Neovim and others |
| [**dolfin-vscode-extension**](https://github.com/dolfin-team/dolfin-vscode-extension) | VS Code extension; the language server runs inside it as WebAssembly, nothing else to install |
| [**dolfin-zed-extension**](https://github.com/dolfin-team/dolfin-zed-extension) | Zed extension: highlighting, outline, text objects, and `dolfin-lsp` integration |

#### Examples

| Repository | What it does |
|---|---|
| [**dolfin-examples**](https://github.com/dolfin-team/dolfin-examples) | Small packages by domain (finance, library, inventory, recipes, real estate...) and one sample per semantic error code |
| [**examples-showcases-high-school**](https://github.com/dolfin-team/examples-showcases-high-school) | Showcase: a French lycée loaded from CSV and Excel, with rules that catch timetable mistakes |

### 🌈 Get involved

- Read the [documentation and tutorial](https://www.dolfin.fr/docs): follow Dr. Helen Portbridge as she builds a veterinary clinic ontology from scratch across ten chapters
- Browse the examples:
  - [HR](https://www.dolfin.fr/playground?p=hr)
  - [Happy paws](https://www.dolfin.fr/playground?p=hpc) from the tutorial
  - more packages in [dolfin-examples](https://github.com/dolfin-team/dolfin-examples)
- Open an issue or pull request on any repository: contributions welcome! See the [contributing guide](https://github.com/dolfin-team/.github/blob/main/CONTRIBUTING.md)

### 👩‍💻 Quick start

```bash
# Install the CLI (needs a Rust toolchain)
cargo install radeau

# Create a package, then check, format and compile it
radeau init --name "http://example.org/my-ontology" --description "My ontology"
radeau check .
radeau fmt .
radeau build --output ontology.ttl .
```

To use the parser as a library in your own Rust project:

```bash
cargo add rowl
```

---

*Dolfin: describe what your data means, let the implementation decide where it lives.*
