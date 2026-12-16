# SAT Solver Starter Checklist (Context + Execution Plan)

**Project:** C++20 CDCL Constraint Solver (`/solver`) + Vibe-Coded Web Visualizer (`/web`)  
**Architecture Rule:** Keep `/solver` 100% pure, hand-written C++20 (zero external dependencies) and keep `/web` decoupled so it only reads a fixed `trace.json` step log (or compiled WebAssembly later).

## Fixed `trace.json` Contract
```json
{
  "status": "SAT",
  "steps": [
    { "step": 1, "action": "decide",    "var": 4, "val": true,  "level": 1 },
    { "step": 2, "action": "propagate", "var": 7, "val": false, "clause": 12 },
    { "step": 3, "action": "conflict",  "clause": 19 },
    { "step": 4, "action": "learn",     "new_clause": [-4, 2],  "jump_to": 0 }
  ]
}
```

---

## Phase 0: Prior Research
- [ ] **Study Propositional Logic & CNF conversion:** Learn how rules (`AND` of `OR`s) encode Sudoku, N-Queens, and schedules.
- [ ] **Learn the DIMACS `.cnf` file standard:** Understand `p cnf <vars> <clauses>` headers and `0`-terminated integer clauses (e.g., `1 -3 0`).
- [ ] **Study the DPLL algorithm & Unit Propagation:** Trace how forced single-literal deductions prune the search tree.
- [ ] **Study CDCL, Two-Watched Literals & 1-UIP:** Read how implication graphs, conflict-clause learning, and non-chronological backjumping work.

## Phase 1: Weekend Setup
- [ ] **Create shared GitHub repo (`sat-visualizer`):** Add `/solver` (C++20) and `/web` folders and invite my friend.
- [ ] **Set up VS Code or Cursor:** Install `clangd` (or C/C++) and `CMake Tools` extensions for step-through debugging in `/solver`.
- [ ] **Hand-write a 3-clause DIMACS `test.cnf` file:** Encode a 2-variable logic puzzle on paper (`p cnf 2 3`).
- [ ] **Write and run the 50-line C++ DIMACS parser:** Load clauses into `std::vector<std::vector<int>>` and print them.

## Phase 2: Milestone 1 — Toy DPLL (Weeks 1–2)
- [ ] **Lock in the `trace.json` schema:** Agree on `decide`, `propagate`, `conflict`, and `learn` event fields.
- [ ] **Implement Unit Propagation in C++:** Force single-literal clauses true before branching.
- [ ] **Add recursive DPLL backtracking:** Verify on 4-Queens, 4x4 Sudoku, and known UNSAT cases.
- [ ] **Vibe-code the `/web` puzzle grid & `.cnf` exporter:** Clickable 4x4 Sudoku or N-Queens board generating DIMACS text.

## Phase 3: Milestones 2 & 3 — CDCL & Trace Visualizer (Weeks 3–8)
- [ ] **Upgrade propagation to Two-Watched Literals:** Use flat integer literals (`2 * var + sign`) for speed.
- [ ] **Emit step-by-step `trace.json` from `/solver`:** Record every decision level, forced propagation, and conflict.
- [ ] **Implement 1-UIP conflict analysis & backjumping:** Learn new conflict clauses and benchmark speedup vs. naive DPLL.
- [ ] **Animate `trace.json` in `/web`:** Show forced cells lighting up and newly learned clauses in the sidebar.

## Phase 4: Milestone 4 — Real Scheduler & Launch (Weeks 9–12)
- [ ] **Compile `/solver` to WebAssembly (or fast API):** Use Emscripten so solving runs directly in the browser.
- [ ] **Build the Club / Shift Scheduler UI mode:** Convert availability and conflict rules into CNF automatically.
- [ ] **Test with 5 real users & record a 30s demo clip:** Share the live solver link and gather feedback on UX.
