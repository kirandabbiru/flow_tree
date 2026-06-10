# Flow conversion mapping & audit tool — context pack

Context for AI coding agents (Cursor/Claude) building the legacy-P&R → RM-P&R
conversion audit tool. Read this fully before writing code. The human owner is
a chip-design CAD engineer; the end users include engineers new to both flows.

## Problem

A legacy place-and-route (P&R) flow (custom TCL/shell scripts, ad-hoc directory
layout) is being converted to a Synopsys Fusion Compiler RM (Reference
Methodology) flow by an LLM agent. We need a tool that compares the legacy run
directory against the RM-converted run directory and shows **how the mapping
happened** — which file/command went where — so engineers can confirm the
conversion is clean and sign off on it.

The deliverable is a **static, self-contained HTML report** generated per
conversion run by a Python script. No server, no install for viewers — it must
open from a file path in any browser, attach to the conversion job, and work
inside the corporate network.

## Glossary

- **Legacy flow**: existing in-house P&R scripts. TCL + shell wrappers,
  directories like `scripts/`, `utils/`, `hooks/`, `setup/`.
- **RM flow**: Synopsys Reference Methodology structure for Fusion Compiler —
  `rm_setup/`, step scripts (`init_design.tcl`, `place_opt.tcl`,
  `clock_opt_cts.tcl`, `route_auto.tcl`, `chip_finish.tcl`), pre/post hooks.
- **Stage**: flow phase — Setup, Floorplan/Init, Place, CTS, Route, Finish.
- **Mapping manifest**: JSON emitted by the conversion agent describing how
  every legacy file/command maps to RM. Single source of truth for the report.
- **Execution trace**: ordered log of every file `source`d during a run, with
  nesting depth. Captured per flow (see "Trace capture").

## Three structures over the same files (key insight)

1. **Directory tree** — storage. Familiar but semantically weakest.
2. **Source-nesting tree** — who sources whom (a call tree). Determines order.
3. **Execution order** — the linearized trace Fusion Compiler actually obeys.

The tool treats execution order and nesting as primary semantics. The
directory tree survives as **swimlanes and path labels**, not as the
comparison axis. Two files adjacent on disk can be a whole flow apart in
execution; an option set one stage late silently changes QoR.

## Report layers (drill-down hierarchy)

Each level fits one screen and answers exactly one question.

### L0 — Summary & triage (landing page)
- Plain-language caption per stage, generated from the manifest, e.g.
  "Place: legacy ran place.tcl plus a custom density script; in RM this is
  place_opt.tcl with the custom logic moved to a pre-hook." 4–6 sentences.
- Finding counts: drops, value drifts, order crossings, low-confidence
  mappings. **Exception-first**: the landing view lists the N items needing
  human eyes, not the wall of green.
- Each finding has a disposition control (accept-intended / reject-fix),
  persisted to a JSON sidecar. On re-conversion, already-dispositioned
  findings are suppressed; only the delta since last review surfaces.
- QoR parity table at top: utilization, WNS/TNS, DRC count, wirelength per
  stage, legacy vs RM, delta-highlighted.

### L1/L2 — Swimlane stage map (the primary visualization)
Chosen layout (owner preference — do not replace with Sankey/tree/matrix):

- **Two horizontal bands**: legacy flow on top, RM flow below, with a gap
  between them for mapping ribbons. Vertical "pour" direction: legacy → RM.
- **Lanes = directories** (e.g. `scripts/`, `utils/` on top; `rm_setup/`,
  step-scripts dir, `hooks/` below). Lane label at left inside the lane.
- **Columns = stages** (Setup, Place, CTS, Route, …) with dashed column
  guides through the gap. Same x-axis meaning on both bands.
- **Chips = files**, placed by a pure function of `(directory, stage,
  exec_seq)`: lane from directory, column from stage, horizontal offset
  within column from execution sequence. Each chip shows a small execution-
  order badge number. No manual layout anywhere.
- **Ribbons = mappings**: cubic bezier from legacy chip bottom to RM chip
  top. A dropped legacy file gets a short red dashed stub heading down and
  dying in the gap; an RM-only file gets a mirror gray stub rising up.
- **Hooks lane encodes nesting**: a hook chip sits in the `hooks/` lane under
  the column of the stage that sources it.
- **Order violations are diagonal ribbons**: content that landed in a
  different RM stage crosses the dashed column guides → render amber
  regardless of mapping type and list it as a finding.
- Default view collapses to stage level; per-lane "+N clean files" pills
  expand on click. Chips never shrink below ~90 px — collapse instead.

Interactions: hover a chip = highlight its ribbons and connected chips, dim
the rest; hover tooltip shows the file's one-line `purpose` from the
manifest; click = open L3 recipe panel for that pair; every chip/row links
to raw `file:line` evidence.

### L3 — Recipe (command-level) mapping
When a ribbon/chip is opened: side-by-side **command-aligned** comparison.
Never align by text lines — RM rewrites everything; parse both files into a
command stream and align by intent using the manifest (fuzzy match on
normalized command + option names as fallback).

Each pair is classified into exactly one of five buckets:

| Status | Color | Meaning |
|---|---|---|
| identical | teal/green | same command, same values |
| transformed | purple (or amber per L1 legend) | rewritten but semantically equivalent (e.g. `set place_density 0.70` → `set_app_options -name place.coarse.max_density -value 0.70`); show agent rationale + confidence |
| value differs | amber, first-class | command mapped but the value changed (RM template default silently winning). Most dangerous bucket. Own filter, own zero-count sign-off gate. Highlight the differing token. |
| dropped | red | legacy command with no RM equivalent |
| RM-only | gray | new in RM (template conventions: `save_block`, QoR snapshots) |

Filter chips per status. Verdicts roll upward: worst pair status → file chip
color → stage color. A green ribbon must genuinely mean every command
underneath checked out.

### L4 — Blame/provenance view
Per RM file, a `git blame`-style gutter: each line annotated with its legacy
origin (`place.tcl:12`), `RM template`, or `drift` marker. Zero learning curve
— engineers already read blame. Generated from the manifest, one HTML page
per RM file.

### Supporting deliverables
- **Search box, both directions**: filename / variable / command → jump to
  its mapping. Reverse lookup (RM → legacy provenance) is required, not
  optional — it is what debugging uses six months later.
- **Rename dictionary**: flat searchable table, legacy var/command → FC app
  option, aggregated across all files. Standalone page; engineers keep it
  open for months and it transfers to the next conversion.
- **Effective-state diff**: static parsing can't prove conditional logic
  (`if {$FLOW_MODE == "hier"} {...}`). Run both flows on a small block; at
  each stage boundary dump `report_app_options -non_default`, `write_sdc`,
  a `get_app_var` sweep, env; diff the dumps pair-wise per stage and render
  in the same five-bucket UI.

## Data contracts

### Mapping manifest (from the conversion agent)
```json
{
  "version": 1,
  "files": [
    {
      "legacy_path": "scripts/place.tcl",
      "rm_paths": ["place_opt.tcl"],
      "type": "direct | split | merge | transformed | dropped | rm_only",
      "stage": "place",
      "purpose": "sets placement density and congestion options",
      "confidence": 0.96,
      "commands": [
        {
          "legacy": {"file": "scripts/place.tcl", "line": 12,
                      "text": "set place_density 0.70"},
          "rm": {"file": "place_opt.tcl", "line": 8,
                  "text": "set_app_options -name place.coarse.max_density -value 0.70"},
          "status": "identical | transformed | value_differs | dropped | rm_only",
          "rationale": "legacy inline arg converted to FC app option",
          "confidence": 0.96
        }
      ]
    }
  ]
}
```

### Execution trace (one per flow)
CSV or JSON rows: `seq, depth, normalized_path, parent_path`. Captured by
wrapping `source` before the run (RM flows funnel through `rm_source` — an
even cleaner hook point):

```tcl
rename source __real_source
set __depth 0; set __seq 0
proc source {args} {
    global __depth __seq
    puts $::trace_fh "[incr __seq],$__depth,[file normalize [lindex $args end]]"
    incr __depth; set r [uplevel 1 __real_source $args]; incr __depth -1
    return $r
}
```

Static parsing of `source`/`rm_source` statements is the fallback only; it
misses conditional sourcing.

### Disposition sidecar
`findings.json`: finding id (stable hash of legacy/rm path + command + status),
disposition (`accepted | rejected | open`), reviewer, timestamp, note.

## Visual & UX invariants

- **One color language across every level.** Teal/green = clean, purple =
  transformed-equivalent, amber = value drift / order moved (needs review),
  red = dropped, gray = RM-only/neutral. Pair every color with a secondary
  cue (dash pattern, badge text) — never color alone.
- **Ten-second rule**: each level readable in ten seconds; progressive
  disclosure everywhere; first screen is stage-level + captions + findings.
- **Easy must not drift into reassuring**: drops, value drifts, order
  crossings, low-confidence mappings are loud, on top, never collapsed away.
- A short "how to read this" legend strip at the top of the report.
- Every claim clickable down to `file:line` evidence in raw sources.
- Sentence-case labels; no jargon in chip labels.

## Implementation guidance

- Python generator: walk both run dirs + manifest + traces (+ optional state
  dumps, QoR reports) → emit one self-contained HTML file (inline CSS/JS/data;
  no CDN dependence inside the corporate network if avoidable).
- The swimlane layout is custom — Plotly Sankey and mermaid cannot do
  lanes×columns. Hand-rolled SVG (lanes = rects, chips = rects from the
  position function, ribbons = cubic beziers) or D3. A few hundred lines.
- TCL parsing: Tcl's grammar is simple (one command per line, brackets,
  continuations) — a small tokenizer suffices. Classify commands into kinds:
  app options/vars, flow commands, constraints, sourcing, reports, file I/O.
  Shell wrappers get the same treatment (env vars, tool invocations).
- Build/iterate one layer at a time in this order: L1/L2 map → L3 recipe →
  L0 triage → L4 blame → dictionary → state diff. Each layer is useful alone.

## Acceptance criteria ("clean conversion" is checkable)

- zero dropped legacy commands without an accepted disposition
- zero value drifts without an accepted disposition
- zero order crossings without an accepted disposition
- effective-state dumps identical (or dispositioned) per stage boundary
- QoR deltas within agreed tolerance
- hallway test: an engineer who has never seen either flow answers, in under
  two minutes, unaided: (1) where did the legacy density setting go?
  (2) what got dropped? (3) did anything run in a different order?

## Non-goals

- Not a generic diff viewer; alignment is by parsed command intent.
- No additional diagram types (treemap, chord, force-directed) — rejected as
  harder to read than the swimlane map.
- The tool audits the *mapping*; run equivalence is covered only via the QoR
  parity table and state diffs, not by re-implementing signoff.
