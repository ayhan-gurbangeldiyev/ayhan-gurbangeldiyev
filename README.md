### I like to build AI agents that ask before they act.

Currently working on [OpenRustDive](https://github.com/ayhan-gurbangeldiyev/openrustdive), an open-source macOS agent in Rust. It hears you, sees the screen and turns the model's tool calls into typed actions that wait for approval. The live model runs tools without blocking by default, so [the draft agent loop](https://github.com/ayhan-gurbangeldiyev/openrustdive/pull/14) declares every tool blocking.

**Things that broke, and what they taught me**

- [ClinicalBridge](https://ayhan-gurbangeldiyev.github.io/clinicalbridge/): our triage agent copied the monitor's own "urgent" label and raised a false alarm. The fix was to make it judge the case again. ([failure log](https://github.com/ayhan-gurbangeldiyev/clinicalbridge/blob/main/portfolio/failure_analysis.md))
- [Predictive maintenance](https://ayhan-gurbangeldiyev.github.io/predictive-maintenance/): under simulated drift the model flagged 32% of machines while only 2% failed. A good test score does not last on its own.
- [VirtuAI](https://ayhan-gurbangeldiyev.github.io/virtuai/): a safety check only helps if nothing can go around it. A CI test now fails when code calls the publisher directly.

Previously an AI engineering intern at Turkish Technology. Write to me at [info@ayhangurbangeldiyev.com](mailto:info@ayhangurbangeldiyev.com).
