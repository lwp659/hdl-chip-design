# HDL Chip Design Skill

English | 简体中文

`hdl-chip-design` is an Agent Skill for practical ASIC and FPGA RTL design in VHDL and Verilog. It covers synthesis constraints, combinational and synchronous logic, finite-state machines, tri-state buses, and test harnesses.

This repository contains the structured skill files only. The original book PDF is intentionally not included, and this repository does not record a PDF source link.

## Install

Clone the repository, then copy the `hdl-chip-design` directory into your Codex skills directory.

### Windows PowerShell

```powershell
git clone https://github.com/lwp659/hdl-chip-design.git
Set-Location .\hdl-chip-design

$skillRoot = if ($env:CODEX_HOME) {
    Join-Path $env:CODEX_HOME "skills"
} else {
    Join-Path $env:USERPROFILE ".codex\skills"
}

New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -Recurse -LiteralPath .\hdl-chip-design -Destination (Join-Path $skillRoot "hdl-chip-design")
```

### macOS and Linux

```bash
git clone https://github.com/lwp659/hdl-chip-design.git
cd hdl-chip-design

skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_root"
cp -R hdl-chip-design "$skill_root/hdl-chip-design"
```

If the destination already exists, compare the files before updating it.

## Use

Invoke the skill with a design question or a review request, for example:

```text
Use $hdl-chip-design to review this VHDL FSM for latch inference and reset behavior.
```

The skill can also load a specific topic or chapter, such as FSM encoding, timing constraints, or test harnesses.

## Contents

```text
hdl-chip-design/
├── SKILL.md
├── chapters/
├── cheatsheet.md
├── glossary.md
└── patterns.md
```

## Acknowledgment

Thanks to [Virgilio Jr.](https://github.com/virgiliojr94) for creating [book-to-skill](https://github.com/virgiliojr94/book-to-skill), the tool and workflow used to structure this skill.

## License

The repository packaging and original documentation are released under the MIT License. See [LICENSE](LICENSE).
