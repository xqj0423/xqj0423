<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="xqj0423 — Mechanical Engineering, CAD Verification & Industrial PHM" src="./assets/header-light.svg" width="100%">
</picture>

<br/>

I build mechanical parts in Python, verify what survives CAD / STEP export with Open CASCADE and SOLIDWORKS 2026 COM automation, and develop industrial PHM models and traceable engineering Agent Skills.

机械工程背景，用**参数化模型、独立几何校验、实测数据与回归测试**，做可复现的 CAD 自动化、工业设备预测性维护（PHM）与工程 AI Agent Skills。

---

## [CAD Witness](https://github.com/xqj0423/cad-witness) [v0.5.1](https://github.com/xqj0423/cad-witness/releases/tag/v0.5.1) is out

Independent STEP geometry verification for AI CAD deliveries — `PASS`, `FAIL`, or `UNSUPPORTED` with measurement evidence against a declared spec.

独立验收 AI 建模交付的 STEP 几何，返回带测量证据的 `PASS` / `FAIL` / `UNSUPPORTED`。`PASS` 只证明声明的局部几何符合给定公差，不代表整体设计正确；`UNSUPPORTED` 不等于 `PASS`。

[Repo](https://github.com/xqj0423/cad-witness) · [Release v0.5.1](https://github.com/xqj0423/cad-witness/releases/tag/v0.5.1) · [PyPI](https://pypi.org/project/cad-witness/) · [MCP Registry (`io.github.xqj0423/cad-witness`)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.xqj0423%2Fcad-witness/versions/latest)

**Latest / 最新动态**

- **v0.5.0** — 新增闭世界完整性检查（`closed` 模式做面记账，未声明的型腔/倒角不再静默放过，`open` 为默认）。[Release](https://github.com/xqj0423/cad-witness/releases/tag/v0.5.0)
- **v0.4.0** — 新增 stdio MCP server（`cad-witness-mcp`），现已上架官方 MCP registry。[Release](https://github.com/xqj0423/cad-witness/releases/tag/v0.4.0)
- **v0.3.0** — GitHub Action 分发入口（v0.3.1 起覆盖 Windows/Linux runner）。[Release](https://github.com/xqj0423/cad-witness/releases/tag/v0.3.0)

### Featured Projects / 精选项目

- [cad-witness](https://github.com/xqj0423/cad-witness) — STEP geometry checks for AI CAD workflows (CLI, GitHub Action, stdio MCP); `PASS` / `FAIL` / `UNSUPPORTED` with evidence.
- [cad_parts](https://github.com/xqj0423/cad_parts) — Parametric mechanical parts and STEP geometry checks.
- [brep-witness-bench](https://github.com/xqj0423/brep-witness-bench) — A reproducible benchmark for CAD geometry checks on labeled STEP pairs.
- [laser-scanline-fill](https://github.com/xqj0423/laser-scanline-fill) — Scanline hatch fill for laser toolpaths.
- [Agent HUD #364](https://github.com/jazzenchen/agent-hud-open/pull/364) — Merged an optimization that caches repeated executable lookups on Windows.

**倒角方向反例 / Chamfer direction.** 把同一条棱上的 Y 向 8 mm、Z 向 4 mm 退距对调，体积和表面积仍相同。STEP Witness 按图样分别核对两个方向的退距，能识别这处错误。 [公开反例 C05 / ADV09](https://github.com/xqj0423/brep-witness-bench/blob/v0.3.0/docs/step-witness-directed-chamfer.md)

- **独立倒角盲测**：STEP Witness 在单实体平面挤出块的单条定向外倒角范围内，正确判定 **24/24** 件。另有 **6 个**超范围探针均返回 `unsupported`。 [发布记录](https://github.com/xqj0423/cad_parts/releases/tag/v0.3.0)
- **公开基准**：STEP Witness v2 在 BRep Witness Benchmark 中检出 **19/27** 个受控错误，加不加体积校验的结果一致。 [公开评分记录](https://github.com/xqj0423/brep-witness-bench/pull/2)

---

### Tech Stack / 技术栈

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img alt="SOLIDWORKS 2026" src="https://img.shields.io/badge/SOLIDWORKS_2026-DA291C?style=flat-square&logo=dassaultsystemes&logoColor=white" />
  <img alt="build123d" src="https://img.shields.io/badge/build123d-1F6FEB?style=flat-square" />
  <img alt="Open CASCADE" src="https://img.shields.io/badge/Open_CASCADE-0A5C8A?style=flat-square" />
  <img alt="STEP/DXF" src="https://img.shields.io/badge/STEP%2FDXF-475569?style=flat-square" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
</p>

---

### CAD Toolpaths & Mechanical Design / CAD 刀路与机械设计

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">What It Verifies / Delivers</th>
      <th align="left">Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/xqj0423/laser-scanline-fill"><b>laser-scanline-fill</b></a><br/><a href="https://xqj0423.github.io/laser-scanline-fill/"><img alt="Live Demo" src="https://img.shields.io/badge/Live_Demo-0969da?style=flat-square" /></a></td>
      <td>Parallel scanline hatch fill for laser &amp; CNC toolpaths — Clipper kerf offset, analytic scan fill, millimeter DXF export, single-file offline demo with tests</td>
      <td><code>HTML5 Canvas</code> <code>Clipper</code> <code>DXF</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/xqj0423/mech-design-skills-cn"><b>mech-design-skills-cn</b></a></td>
      <td>6 traceable GB mechanical design Agent Skills linking calculation reports (<code>gb-calc-report</code>), tolerance checks, SHA-256 traced STEP parts, and first-angle drawings</td>
      <td><code>Agent Skills</code> <code>build123d</code> <code>GB</code></td>
    </tr>
  </tbody>
</table>

### Industrial PHM & Predictive Maintenance

- [**cmapss-engine-rul-prediction**](https://github.com/xqj0423/cmapss-engine-rul-prediction) — Turbofan engine Remaining Useful Life (RUL) prediction on NASA C-MAPSS (FD001–FD004) with health-indicator features, LightGBM, and sequence models.
- [**tool-wear-prediction-phm2010**](https://github.com/xqj0423/tool-wear-prediction-phm2010) — Milling cutter flank wear (`VB`) prediction from force, vibration, and AE signals on PHM 2010 under strict Leave-One-Cutter-Out (LOCO) evaluation.
- [**cwru-bearing-fault-diagnosis**](https://github.com/xqj0423/cwru-bearing-fault-diagnosis) — 10-class bearing fault classification on CWRU 12 kHz vibration data with a WDCNN-style 1D-CNN under cross-load evaluation.

---

### Open-Source CAD Contributions / 开源贡献

| Upstream | Status & Reference | Contribution |
| :--- | :--- | :--- |
| **cadmpeg/cadmpeg** | Merged PRs · [#5260](https://github.com/cadmpeg/cadmpeg/pull/5260) · [#5310](https://github.com/cadmpeg/cadmpeg/pull/5310) · [dutchman#2092](https://github.com/dutchman-cad/dutchman/issues/2092#issuecomment-8081707105) | Extended the Rust `.sldprt` parser to read table-driven pattern rows, their coordinate frame and skipped instances |
| **dutchman-cad/dutchman** | Maintainer-checked · [Issue #1975](https://github.com/dutchman-cad/dutchman/issues/1975#issuecomment-8066935418) · [14 Pattern Parts](https://github.com/dutchman-cad/dutchman/issues/1975#issuecomment-8082197454) | 35 native SOLIDWORKS files across six CC0 test suites + 14 table-driven pattern parts. In one case, requesting a skip on the last row still left all four holes in the reopened part; recorded the actual hole positions alongside requested skips, and [the maintainer checked all 14 STEP files](https://github.com/dutchman-cad/dutchman/issues/1975#issuecomment-8082419416) |
| **luigidoria/CADapter** | Submitted PRs · [#1](https://github.com/luigidoria/CADapter/pull/1) · [#2](https://github.com/luigidoria/CADapter/pull/2) | SolidWorks MCP patches for COM reconnect / RPC disconnect hardening and assembly solver motion &amp; collision checks |
