# C# Code Mentor

[English](README.md) | [العربية](README.ar.md)

A Claude skill that teaches a C# project **one logical unit at a time** (a method, class, interface, property, or service), so you understand *how* and *why* the code works, not just what it does.

## What it does

- Reviews your project structure, lists the main components, and shows where execution starts.
- Proposes a numbered learning order, then starts with the first unit.
- Teaches **one unit per response** and stops, so you can ask questions or say "continue".
- Explains C# terms and concepts the first time they appear, in plain language.
- Connects every unit to the ones already covered, so you see how the whole application fits together.
- Replies in the language you write in (for example English or Arabic).

## The format of each lesson

Every unit follows the same six sections:

| # | Section | What you get |
|---|---------|--------------|
| 1 | Purpose | What the code is responsible for and why it exists |
| 2 | Code walkthrough | The code explained block by block, or line by line where it matters |
| 3 | How it works | Logic, execution flow, C# concepts, and why it is written this way |
| 4 | Dependencies | What it uses, what uses it, and where it sits in the architecture |
| 5 | Practical example | A concrete scenario, tracing real values through the code |
| 6 | Key takeaways | 3 to 5 short points to remember |

Each lesson ends with a **Next step** line naming the next unit.

## Repository layout

```
csharp-code-mentor/
├── SKILL.md       # the skill itself (instructions + metadata)
├── README.md      # this file (English)
└── README.ar.md   # Arabic version
```

## Installation

### Claude (web, desktop, mobile)

1. Package the folder as a `.skill` file (a zip containing the `csharp-code-mentor` folder), or download the `.skill` file from this repository's releases.
2. Upload it in the Skills section of your Claude settings, or click **Save skill** on the file card when Claude presents it.

Skill creation must be allowed by your organization's settings.

### Claude Code

Copy the folder into your skills directory:

```bash
# Personal skill (available in all projects)
mkdir -p ~/.claude/skills
cp -r csharp-code-mentor ~/.claude/skills/

# Or project skill (shared with the team through the repo)
mkdir -p .claude/skills
cp -r csharp-code-mentor .claude/skills/
```

## Usage

Share your code first (upload the files, a zip of the solution, or paste the key files), then ask in your own words. For example:

- "Walk me through this C# project step by step."
- "Explain the `ProductRepository` class so I really understand it."
- "I'm learning C#. Teach me how this solution works, one class at a time."
- "اشرح لي هذا المشروع خطوة بخطوة."

The skill triggers on requests to understand, learn, or be walked through C# code, even if you don't mention the skill by name. After each lesson, reply with a question, or say **continue** to move on. To jump to a different unit, just name it.

## Notes

- The skill never explains code it hasn't seen. If you haven't shared any, it will ask for it first.
- If it spots a bug or a better alternative, it mentions it briefly after the lesson instead of interrupting it.
- The skill is project-agnostic: it works with any C# codebase (console apps, WinForms, ASP.NET, class libraries, 3-tier solutions, and more).

## Customizing

Edit `SKILL.md` to adjust the lesson format, the teaching style, or the pacing. To make it follow the conventions of one stack (for example a specific layering or data-access pattern), add a short section describing them.

## License

Add the license of your choice (for example MIT) in a `LICENSE` file.
