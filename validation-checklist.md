# Validation Checklist

This document provides comprehensive checklists for validating assumptions before committing to an implementation approach.

## Data Assumptions

### Structure Validation
- [ ] What is the actual schema/structure of the data?
- [ ] Are field types what we expect (string vs int, nullable vs required)?
- [ ] What's the actual data volume (rows, file size, throughput)?
- [ ] Are there nested or complex structures we haven't accounted for?

### Edge Cases
- [ ] What happens with null/empty/missing values?
- [ ] Are there outliers in the data (extremely large values, unusual formats)?
- [ ] What about special characters, unicode, or encoding issues?
- [ ] How does the system handle duplicate records?

### Data Quality
- [ ] Is the data clean or does it need preprocessing?
- [ ] Are there known data quality issues in production?
- [ ] What's the error rate or invalid record percentage?
- [ ] Do we have sample data that represents production reality?

### Validation Methods
- Run sample queries to inspect actual data
- Check production logs for data-related errors
- Review existing data validation rules
- Ask user to provide representative samples

## Technology Assumptions

### Feature Support
- [ ] Does this tool/library/service actually support the required feature?
- [ ] Is the feature in the version we're using (or planning to use)?
- [ ] Are there known limitations or restrictions?
- [ ] Does the feature require specific tier/plan/license?

### Version Compatibility
- [ ] What version are we currently running?
- [ ] Are there breaking changes between versions?
- [ ] Do dependencies support the required versions?
- [ ] Are there known compatibility issues with our stack?

### Access & Permissions
- [ ] Do we have the necessary API keys/credentials?
- [ ] Are permissions configured correctly?
- [ ] Can we access the service from our network/environment?
- [ ] Are there rate limits or quotas we need to consider?

### Validation Methods
- Use web search to verify feature availability and requirements
- Check official documentation for version-specific details
- Test connectivity/access before building the plan
- Review pricing/tier documentation for feature availability

## Architecture Assumptions

### Existing Patterns
- [ ] Does our codebase already have patterns for this type of work?
- [ ] Are there existing utilities/helpers we should reuse?
- [ ] What's the established pattern for similar functionality?
- [ ] Will our approach be consistent with the rest of the codebase?

### Dependencies
- [ ] What other systems/services does this depend on?
- [ ] Are those dependencies stable and available?
- [ ] What happens if a dependency fails?
- [ ] Are there circular dependency risks?

### Conflicts & Constraints
- [ ] Will this conflict with existing functionality?
- [ ] Are there performance constraints we need to consider?
- [ ] Will this approach scale with expected growth?
- [ ] Are there security/compliance requirements?

### Integration Points
- [ ] How does this integrate with existing systems?
- [ ] What APIs/interfaces do we need to maintain?
- [ ] Are there backwards compatibility concerns?
- [ ] What's the rollback strategy if things go wrong?

### Validation Methods
- Review existing codebase for similar patterns
- Check architecture documentation
- Consult with team members about known constraints
- Review recent incidents/issues related to the area

## Web Search Validation Techniques

When you can't validate assumptions through conversation or code inspection, use web search:

### Technology Verification
**Query patterns**:
- "[Tool name] [version] [feature] support"
- "[Library] [feature] documentation"
- "[Service] tier features comparison"
- "[Framework] breaking changes [version]"

**Example**: "Azure AI Search semantic ranking tier requirements"

### Common Issues
**Query patterns**:
- "[Tool] [version] known issues"
- "[Feature] limitations"
- "[Technology] [operation] performance"
- "reddit [tool] [problem]" (for community experiences)

**Example**: ".NET 10 migration breaking changes from .NET 4.8"

### Best Practices
**Query patterns**:
- "[Technology] best practices"
- "[Pattern] recommendations [year]"
- "[Tool] production deployment guide"

**Example**: "PowerShell 7 Azure DevOps pipeline best practices"

## Red Flags: When to Stop and Verify

These situations require explicit verification before proceeding:

1. **No concrete examples**: If you can't find actual code examples or real-world usage
2. **Version ambiguity**: If documentation doesn't specify version requirements
3. **"Should work" language**: If sources use uncertain language about compatibility
4. **Conflicting information**: If different sources contradict each other
5. **Absent from documentation**: If a feature isn't mentioned in official docs
6. **Only old discussions**: If the only references are years old
7. **Requires workarounds**: If every example requires hacks or workarounds

## Validation Decision Tree

```
Can you validate the assumption right now?
├─ YES → Include verified information in plan
├─ NO, but user can answer → Ask clarifying question
├─ NO, but web search would help → Search and verify
└─ NO, requires runtime/environment check → Add verification step to plan

Example verification step format:
"Step 1: Verify Azure AI Search tier supports semantic ranking by checking current subscription in Azure Portal"
```

## Common .NET/Azure Gotchas

### Azure Services
- Service tier features vary dramatically (Basic vs Standard vs Premium)
- Regional availability differs for newer features
- Some features require preview enrollment
- Managed identity permissions aren't always obvious

### .NET Migrations
- API changes between major versions (.NET 4.8 vs .NET 10)
- NuGet package compatibility
- Configuration system changes (app.config vs appsettings.json)
- Async/await pattern evolution

### Azure DevOps
- YAML pipeline syntax differences between agents
- Windows vs Linux agent capabilities
- Marketplace extension compatibility
- Service connection permissions

### PowerShell
- PowerShell 5.1 vs 7+ cmdlet availability
- Module compatibility across versions
- Execution policy differences
- Cross-platform path handling (Windows vs Linux)

When working in these areas, always verify version-specific documentation rather than assuming features exist.
