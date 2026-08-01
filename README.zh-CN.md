# HDL Chip Design Skill

[English](README.md) | 简体中文

`hdl-chip-design` 是一个面向 VHDL 和 Verilog 的 Agent Skill，用于 ASIC 和 FPGA RTL 设计。内容覆盖综合约束、组合逻辑、时序逻辑、有限状态机、三态总线和测试平台。

本仓库只包含整理后的 skill 文件，明确不上传原书 PDF，也不记录 PDF 来源链接。

## 安装

克隆仓库后，将 `hdl-chip-design` 目录复制到 Codex skills 目录。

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

### macOS 和 Linux

```bash
git clone https://github.com/lwp659/hdl-chip-design.git
cd hdl-chip-design

skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_root"
cp -R hdl-chip-design "$skill_root/hdl-chip-design"
```

如果目标目录已经存在，请先比较文件差异再更新。

## 使用

可以直接提出设计问题或代码审查请求，例如：

```text
Use $hdl-chip-design to review this VHDL FSM for latch inference and reset behavior.
```

也可以指定主题或章节，例如 FSM 编码、时序约束或测试平台。

## 内容结构

```text
hdl-chip-design/
├── SKILL.md
├── chapters/
├── cheatsheet.md
├── glossary.md
└── patterns.md
```

## 致谢

感谢 [Virgilio Jr.](https://github.com/virgiliojr94) 创建 [book-to-skill](https://github.com/virgiliojr94/book-to-skill)，本 skill 的结构整理使用了该工具和工作流。

## 许可证

仓库包装文件和原创文档使用 MIT License，详见 [LICENSE](LICENSE)。
