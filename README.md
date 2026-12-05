# Ember

<a id="ember.claim.identity"></a>
<a id="ember.claim.problem"></a>
I am now obsessed with training my own foundation model, creating my own harness for the terminal, and experimenting to push the bounds of what is possible with the resources I have. Ember is that work. It runs locally on one home computer with one consumer GPU, and every claim about what it can do points to public evidence anyone can check.

I've also earnestly been reading research papers, trying to understand software, computer science as much as I could by myself using available resources, not just entrusting that the agents would handle everything. In this work and in Ember, AI coding agents wrote most of the code under my direction. Training data is human-sourced first.

## What Ember is now

Ember currently spans four connected parts. The proposed 27B-to-Ember transformation is a research and engineering pathway, not an already demonstrated capability.

- **Ember 27B A3B.** A sparse unified text-image-audio decoder targeting a 1 million token context window and a 3.27B active-parameter budget per token. The stock 27B layer stack runs today at full dense parameters per token, and active-parameter routing remains an open hypothesis.
- **The transplant research.** Studying how to transfer learned capability into an open-weight recipient without losing existing capabilities. The goal isn't to make Ember 27B a Qwen specific recipient, but more of a universal recipient. A working paper draft states the design and claims no result yet, and no transplant harness is in this repository.
- **Ember, the agent.** Moving from human-guided experiments toward a local loop where Ember proposes runs, checks receipts against frozen bars, and updates records. Today the owner and the AI agents the owner directs still run most of the loop steps.
- **Ember Studio.** A native desktop research environment built around visual and spatial inspection, paired with the ember-lab daemon ([wordingone/ember-studio](https://github.com/wordingone/ember-studio), preview, no release published yet, application source not in this repository).

## History

Ember began as my attempt to train a 3 billion parameter foundation model from scratch on a single consumer GPU. It did not become a capable model. We will not be training the 3B Ember model anymore. Earlier 3B checkpoints, receipts and ledgers stay here as an archive.

## Status

<a id="ember.claim.maturity"></a>
<a id="ember.claim.target"></a>
- **Overall:** No current checkpoint is an admitted Ember model. The goal file still keeps the target of a sparse unified text-image-audio decoder with native reasoning and structured tool use.
- **Ember 27B A3B:** The stock 27B layer stack and vision encoder run today (27.45B dense parameters per token). The 3.27B active target has no passing result yet.
- **Current ledger:** Exact hypotheses, planning dates, and what runs today live on [the status page](docs/STATUS.md).

## What runs today

Anyone checking out this repository on CPU can run these read-only verification checks from the repository root (no GPU, credentials, or model weights needed):

```text
python src/ember/governance/scripts/verify_authority_conservation.py --root .
python src/ember/governance/scripts/receipt_check.py --selftest
python scripts/docs_information_system.py check --root .
```

The [verification guide](docs/guides/VERIFY.md) documents expected outputs and the full four-command public replay set.

## Where things are

| Kind | Name | Path | Contents |
|---|---|---|---|
| Domain | Model | `src/ember/model` | Canonical Python model implementation |
| Domain | Data | `src/ember/data` | Dataset custody, sync, and data-domain code |
| Domain | Training | `src/ember/training` | Canonical training-loop implementation |
| Domain | Evaluation | `src/ember/evaluation` | Protected and held-out evaluation entry points |
| Domain | Runtime | `src/ember/runtime` | Python inference and runtime entry points |
| Domain | Lab | `domains/lab` | Cross-domain experiments and interfaces |
| Domain | Infrastructure | `src/ember/infrastructure` | Operator tooling, launchers, and execution support |
| Domain | Governance/contracts | `src/ember/governance` | Policy enforcement and receipt-governance code |
| Artifact | Model | `src/ember/model/ember_v0_model.py` | Earlier 3B unified decoder (archive reference) |
| Artifact | Training loop | `src/ember/training/pretrain.py` | Owned pretraining loop |
| Artifact | Evaluator | `src/ember/evaluation/cbase_heldout_eval.py` | Held-out evaluation entry point |
| Artifact | Runtime entry | `src/ember/runtime/infer.py` | Inference entry point |
| Artifact | Data pipeline | `src/ember/infrastructure/tools/ember-restart-3b/text_lab_corpus.py` | Earlier 3B text-lab corpus pipeline |
| Artifact | Governing contracts | `docs/domains/governance/authority` | Canonical goal, continuity, and governance authorities |

## Inspect or install

Start with the [first-reader guide](docs/domains/governance/guides/START-HERE.md). On Windows, `tools/launchers/Ember.cmd` is the operator entry.

Python dependency authority: manifests/python-environment-v1.json.

Installation authorities are separate: Python uses [`manifests/python-environment-v1.json`](manifests/python-environment-v1.json), the ember-lab daemon comes from released builds on [wordingone/ember-studio](https://github.com/wordingone/ember-studio/releases) (its source is private, so no Rust build lives here), and `ember-cli` uses [`src/ember/infrastructure/tools/ember-cli/src/package.json`](src/ember/infrastructure/tools/ember-cli/src/package.json). Install the measured direct Python environment from the repository root:

```text
python src/ember/infrastructure/tools/ember-restart-3b/python_environment.py install --receipt state\receipts\python-environment-install-v1.json
```

This requires a supported Windows Python environment and network access for packages, with no model weights or GPU required.

## Current truth and roadmap

<a id="ember.claim.mutable-state-owner"></a>
Exact mutable state lives in [`docs/domains/governance/authority/CONTINUITY.md`](docs/domains/governance/authority/CONTINUITY.md). Public milestone contracts and certificates live under the [roadmap](docs/domains/governance/roadmap/README.md).

## Documentation routes

- [Docs map](docs/README.md), current pages versus archived 3B plans
- [Status](docs/STATUS.md), what runs today and open hypotheses
- [First-reader route](docs/domains/governance/guides/START-HERE.md) and [governance documentation map](docs/domains/governance/DOCS-README.md)
- [Verification guide](docs/guides/VERIFY.md), CPU-only checks
- [System overview](docs/architecture/system-overview.md) and [glossary](docs/GLOSSARY.md)
- [Operator documentation](docs/domains/governance/operator/README.md)
- [Generated canonical index](docs/INDEX.md)

## Contributing

Follow the [canonical contribution route](docs/contributing.md).

## License

See [LICENSE](LICENSE).

<!-- EMBER_CONSERVATION_V1
minimum_new_network_parameters=3000000000
destination_total_parameters=>27000000000
required_native_capabilities=text,image,audio,reasoning,structured_tool_use
borrowed_lineage=frozen_reference_only
mechanism_erasure=forbidden
-->
