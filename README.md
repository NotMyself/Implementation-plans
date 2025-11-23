# Implementation Plans Skill for Claude Code

A Claude Code skill that creates concise, executable implementation plans for solo developers working with AI agents.

## What This Skill Does

This skill transforms how Claude Code creates implementation plans by:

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

### Option 1: Direct Download

1. Download this repository as a ZIP file
2. Extract to `.claude/skills/implementation-plans/` in your project or home directory
   ```bash
   # For project-specific skill
   mkdir -p .claude/skills/implementation-plans
   unzip implementation-plans.zip -d .claude/skills/implementation-plans/
   
   # For global skill (all projects)
   mkdir -p ~/.claude/skills/implementation-plans
   unzip implementation-plans.zip -d ~/.claude/skills/implementation-plans/
   ```

### Option 2: Git Clone

```bash
# For project-specific skill
git clone https://github.com/NotMyself/Implementation-plans.git .claude/skills/implementation-plans

# For global skill (all projects)
git clone https://github.com/NotMyself/Implementation-plans.git ~/.claude/skills/implementation-plans
```

### Option 3: Git Submodule (for version control)

If you want to track the skill version in your project:

```bash
cd your-project
git submodule add https://github.com/NotMyself/Implementation-plans.git .claude/skills/implementation-plans
```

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
├── SKILL.md                           # Core principles and process
├── validation-checklist.md            # Comprehensive assumption validation
├── ai-delegation-patterns.md          # AI execution guidance
└── examples/
    ├── good-database-migration.md     # Exemplar plan
    ├── bad-stakeholder-heavy.md       # Anti-pattern example
    └── rag-pipeline-example.md        # Complex implementation example
```

## Usage

The skill is automatically invoked when you ask Claude Code to create an implementation plan. Common trigger phrases:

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

You can customize the skill by editing the files:

- **SKILL.md**: Modify core principles or process
- **validation-checklist.md**: Add domain-specific validation patterns
- **ai-delegation-patterns.md**: Add your team's delegation conventions
- **examples/**: Add examples from your own projects

### Project-Specific Adjustments

Create a `.claude/CLAUDE.md` file with project-specific guidance that works with this skill:

```markdown
## Implementation Plans

When creating implementation plans for this project:
- Always consider our microservices architecture
- Reference our API gateway patterns in /docs/architecture.md
- Include database migration steps (we use Entity Framework Core)
- Consider our CI/CD pipeline constraints (Azure DevOps)
```

## Progressive Disclosure

The skill uses progressive disclosure to keep Claude's context efficient:

- **SKILL.md**: Always loaded (core principles)
- **validation-checklist.md**: Loaded when validation patterns needed
- **ai-delegation-patterns.md**: Loaded when delegation details needed
- **examples/**: Loaded when specific examples would help

Claude automatically loads additional files as needed based on your request complexity.

## Anti-Patterns This Skill Prevents

❌ **The Assumption Cascade**: Building multi-step plans on unverified assumptions  
✅ **Fix**: Front-loads verification or explicitly flags assumptions

❌ **The Confident Wrong Answer**: Declaring solutions without checking actual data  
✅ **Fix**: Includes data inspection steps before solution steps

❌ **The Enterprise Theater**: Week-based timelines, approval gates, stakeholder meetings  
✅ **Fix**: Assumes work is approved, sequences by technical dependencies only

❌ **The Novel-Length Plan**: 2000-word documents nobody reads  
✅ **Fix**: Keeps plans under 500 words with progressive disclosure for details

## Examples

See the `examples/` directory for complete examples:

- **good-database-migration.md**: Shows proper validation and AI delegation
- **bad-stakeholder-heavy.md**: Demonstrates anti-patterns to avoid
- **rag-pipeline-example.md**: Complex multi-component implementation

## Contributing

Found a way to improve the skill? Contributions welcome:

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

## Changelog

### 1.0.0 (Initial Release)
- Core skill structure with progressive disclosure
- Validation checklist for assumptions
- AI delegation patterns and examples
- Three complete example plans (good, bad, complex)
