I build parametric mechanical parts in Python and verify what survives CAD / STEP export. I also work on industrial PHM — predicting equipment failure from measured signals, evaluated strictly out-of-sample.

**[CAD Witness](https://github.com/xqj0423/cad-witness)** — Independent STEP geometry verification for AI CAD deliveries: `PASS`, `FAIL`, or `UNSUPPORTED`, with measurement evidence against a declared spec. In a blind chamfer test it judged 24/24 in-scope parts correctly and refused all 6 out-of-scope probes. [PyPI](https://pypi.org/project/cad-witness/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.xqj0423%2Fcad-witness/versions/latest)

- [cad_parts](https://github.com/xqj0423/cad_parts) — Parametric parts with STEP geometry checks · [brep-witness-bench](https://github.com/xqj0423/brep-witness-bench) — labeled STEP benchmark
- [laser-scanline-fill](https://github.com/xqj0423/laser-scanline-fill) — Laser / CNC scanline hatch fill with DXF export ([demo](https://xqj0423.github.io/laser-scanline-fill/)) · [mech-design-skills-cn](https://github.com/xqj0423/mech-design-skills-cn) — traceable GB design Agent Skills
- PHM: [tool wear](https://github.com/xqj0423/tool-wear-prediction-phm2010) · [engine RUL](https://github.com/xqj0423/cmapss-engine-rul-prediction) · [bearing faults](https://github.com/xqj0423/cwru-bearing-fault-diagnosis)

Upstream: [cadmpeg](https://github.com/cadmpeg/cadmpeg/pull/5310) (merged Rust `.sldprt` parser work) · [dutchman](https://github.com/dutchman-cad/dutchman/issues/1975) (maintainer-verified SOLIDWORKS test files) · [Agent HUD #364](https://github.com/jazzenchen/agent-hud-open/pull/364) (merged)
