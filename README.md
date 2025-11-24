# Implementation Plans Plugin for Claude Code

A Claude Code plugin that provides a skill for creating concise, executable implementation plans for solo developers working with AI agents.

## What This Plugin Does

This plugin provides an Implementation Plans skill that transforms how Claude Code creates implementation plans by:

- **Eliminating enterprise theater**: No stakeholder approvals, week-based timelines, or sign-off gates
- **Validating assumptions first**: Asks clarifying questions and flags uncertain assumptions before committing to an approach
- **Optimizing for AI execution**: Frames steps as "Have AI do X" vs "Review Y manually" for clear delegation
- **Staying brutally concise**: Plans that are actually read and executed, not ignored for being too verbose
- **Focusing on reality**: Checks actual data and system state before declaring solutions

## Who This Is For

This skill is designed for:

- Solo developers or small teams (2-3 engineers) working with AI agents
- Fast-moving projects where plans are completed in days/hours, not weeks
- Technical implementers who don't need approval gates or stakeholder alignment
- Teams that want actionable plans, not process documentation

## Installation

### Option 1: Via Marketplace (Recommended)

First, add the claude-dotnet-marketplace if you haven't already:

```bash
/plugin marketplace add NotMyself/claude-dotnet-marketplace
```

Then install the plugin:

```bash
/plugin install implementation-plans@NotMyself
```

### Option 2: Manual Installation

Clone this repository into your Claude Code plugins directory:

```bash
# For all projects (recommended)
cd ~/.claude/plugins
git clone https://github.com/NotMyself/implementation-plans.git

# For a specific project
cd your-project/.claude/plugins
git clone https://github.com/NotMyself/implementation-plans.git
```

Then enable the plugin in your Claude Code settings.

## Verification

After installation, start a new Claude Code session and ask:

```
Create an implementation plan for adding user authentication to my API
```

Claude should:
1. Ask clarifying questions about your requirements
2. Avoid week-based timelines
3. Frame steps for AI execution
4. Flag any unvalidated assumptions

## Structure

```
implementation-plans/
├── .claude-plugin/
│   └── plugin.json                    # Plugin metadata
├── skills/
│   └── implementation-plans/          # The skill bundled in this plugin
│       ├── SKILL.md                   # Core principles and process
│       ├── validation-checklist.md    # Comprehensive assumption validation
│       ├── ai-delegation-patterns.md  # AI execution guidance
│       └── examples/
│           ├── good-database-migration.md     # Exemplar plan
│           ├── bad-stakeholder-heavy.md       # Anti-pattern example
│           └── rag-pipeline-example.md        # Complex implementation example
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Usage

Once installed, the Implementation Plans skill is automatically available to Claude. It will be invoked when you ask Claude Code to create an implementation plan. Common trigger phrases:

- "Create an implementation plan for..."
- "I need a plan to..."
- "Help me plan out..."
- "What are the steps to implement..."

### Example Request

```
Create an implementation plan for migrating our .NET 4.8 API to .NET 10
```

### Expected Response Format

Claude will:

1. **Ask clarifying questions** if needed:
   - What's the current project structure?
   - Are there any specific dependencies or constraints?
   - What's the expected timeline?

2. **Provide verification steps** (if assumptions can't be validated):
   - Check current .NET version
   - Verify NuGet package compatibility
   - Confirm Azure DevOps pipeline configuration

3. **List implementation steps** with clear AI delegation:
   - Have AI analyze current dependencies and identify breaking changes
   - Review analysis for accuracy
   - Have AI create .NET 10 project files with updated configurations
   - Manually test build on local machine

4. **Flag unvalidated assumptions**:
   - 🚨 Verify: Azure App Service supports .NET 10 runtime
   - 🚨 Verify: Third-party SDK has .NET 10 compatible version

## Configuration

### Customization

You can fork this plugin and customize the skill files:

- **skills/implementation-plans/SKILL.md**: Modify core principles or process
- **skills/implementation-plans/validation-checklist.md**: Add domain-specific validation patterns
- **skills/implementation-plans/ai-delegation-patterns.md**: Add your team's delegation conventions
- **skills/implementation-plans/examples/**: Add examples from your own projects

### Project-Specific Adjustments

Create a `.claude/CLAUDE.md` file with project-specific guidance that works with this plugin:

```markdown
## Implementation Plans

When creating implementation plans for this project:
- Always consider our microservices architecture
- Reference our API gateway patterns in /docs/architecture.md
- Include database migration steps (we use Entity Framework Core)
- Consider our CI/CD pipeline constraints (Azure DevOps)
```

## Progressive Disclosure

The Implementation Plans skill uses progressive disclosure to keep Claude's context efficient:

- **SKILL.md**: Always loaded (core principles)
- **validation-checklist.md**: Referenced when validation patterns needed
- **ai-delegation-patterns.md**: Referenced when delegation details needed
- **examples/**: Referenced when specific examples would help

Claude automatically references additional files as needed based on your request complexity.

## Anti-Patterns This Plugin Prevents

❌ **The Assumption Cascade**: Building multi-step plans on unverified assumptions  
✅ **Fix**: Front-loads verification or explicitly flags assumptions

❌ **The Confident Wrong Answer**: Declaring solutions without checking actual data  
✅ **Fix**: Includes data inspection steps before solution steps

❌ **The Enterprise Theater**: Week-based timelines, approval gates, stakeholder meetings  
✅ **Fix**: Assumes work is approved, sequences by technical dependencies only

❌ **The Novel-Length Plan**: 2000-word documents nobody reads  
✅ **Fix**: Keeps plans under 500 words with progressive disclosure for details

## Examples

See the `skills/implementation-plans/examples/` directory for complete examples:

- **good-database-migration.md**: Shows proper validation and AI delegation
- **bad-stakeholder-heavy.md**: Demonstrates anti-patterns to avoid
- **rag-pipeline-example.md**: Complex multi-component implementation

## Contributing

Found a way to improve the plugin? Contributions welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes (add examples, improve checklists, etc.)
4. Submit a pull request

## License

MIT License - See LICENSE file for details

## Author

Created by Bobby Johnson ([@NotMyself](https://github.com/NotMyself))

Built from experience creating implementation plans that actually get executed, not filed away.

## Version

Current version: 1.0.0

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.
