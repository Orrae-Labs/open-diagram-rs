# Changelog

## Unreleased

- `serde_json` is now at least 1.0.157. Earlier versions can overflow the stack when parsing untrusted JSON (RUSTSEC-2026-0650), and have two smaller advisories (RUSTSEC-2026-0649, RUSTSEC-2026-0659). The command and the MCP server parse JSON from files and from agents.
- `rmcp` is 3.12.1 and `which` is 8.0.7.

## 0.6.3

This release comes before open-diagram has a 0.6.3. It has every open-diagram change up to 3d281382eeae250069fdd19e6b72546cc2d95834, which is everything open-diagram 0.6.2 has, plus the fixes made after it. If open-diagram's own 0.6.3 adds more, those changes ship in a later version here.

- A quoted Mermaid label or line label can hold `;` and `%%`. `a["a;b"] --> b` and `a -->|"x; y"| b` used to be cut at the separator and reported as unreadable. Outside quotes, `;` still separates statements and `%%` still starts a comment. Ported from open-diagram e99256ae9bfce8def8df11ed361cbe861b5ad2e8.
- The GitHub Action example in `docs/cli.md` kept `states.json` inside the folder its `*.json` pattern reads, so the run stopped with `unknown key(s)`. The example now keeps it outside, and the page says every name in a states file must be in each diagram. Ported from open-diagram 3d281382eeae250069fdd19e6b72546cc2d95834, as are the next three entries.
- The agent skill and the MCP server's guide list the specific layout problems first, so `sits on the title of group` and `group ... overlaps` no longer match the general rows. They gain rows for `groups ... overlap` and `graph: the labels ... touch`.
- `docs/json.md` and the agent skill describe `legend` and `theme.link_labels`.
- The comparison table has corrected entries for Mermaid, D2 and archify.
- The skills carry `license: MIT`. Ported from open-diagram d40f02f65fd0bca697efbfa6ed660f279d8b5087.
- The README links the server's MCP listing.

## 0.6.2

The version number jumps from 0.1.0 to 0.6.2. From here on, a version has the features of the open-diagram release with the same number.

This release does not yet have one fix in open-diagram 0.6.2: quoted Mermaid labels that hold `;` or `%%` (e99256ae9bfce8def8df11ed361cbe861b5ad2e8). It is listed under Unreleased.

- Lines can be drawn as straight runs that meet at right angles. Set `"routing": "orthogonal"` at the top of a JSON file, or on one link. In Rust, use `Diagram::routing("orthogonal")` or `LinkSpec::routing`. A Mermaid flowchart whose `curve` is `step`, `stepBefore` or `stepAfter` gets right angles too. Lines that share a gap get their own tracks, ordered to avoid crossing each other. The default is still curved, so existing pictures don't change. Ported from open-diagram bd276519b62301fcf76d91aacab95c30eff4a925.
- `from_mermaid_with` reads a Mermaid flowchart with a given routing. `from_mermaid` keeps its 0.1.0 signature.
- Mermaid `RL` and `BT` flowcharts are laid out in reverse step order instead of being mirrored afterwards, so the space above a group's title stays on the side where the group starts. Ported from open-diagram 49982c0b93766aec4c2483da24afbda18e60c239.
- `base64` is now 0.23. The SVG output is unchanged.
- The README and the guides under `docs/` were rewritten. Release steps moved to `docs/releasing.md`.

## 0.1.0

The first crates.io release of the Rust tree. It was published without a git tag.

- `open-diagram-rs` measures every label from the bundled Inter fonts and writes a deterministic SVG.
- `open-diagram-rs-cli` is the `open-diagram-rs` command. It reads JSON and Mermaid.
- `open-diagram-rs-mcp` is the stdio MCP server. Its tools are `format_guide`, `template`, `check`, `describe`, and `draw`.
