# AI Delegation Patterns

This document provides guidance on how to effectively delegate tasks to AI agents in implementation plans.

## Core Principles

### Specificity Over Vagueness
AI agents work best with clear, specific instructions. The more precise the task definition, the better the execution.

**Vague** (❌): "Fix the bug"
- What bug? Where? How to verify it's fixed?

**Specific** (✅): "Have AI add error handling to the `ProcessOrder` function in `OrderService.cs` to catch `ArgumentNullException` when `customerId` is null"
- Clear location, specific issue, defined solution approach

### Context is Currency
AI agents need sufficient context to make good decisions. Include what they need to know.

**Insufficient** (❌): "Have AI update the API"

**Sufficient** (✅): "Have AI update the `UserController.cs` API endpoint `/api/users/{id}` to return 404 instead of 500 when user not found, following the existing error response pattern in `ErrorResponse.cs`"

## Delegation Framework

### Format: Have AI [Action] [Object] [Method/Tool] [Expected Outcome]

**Components**:
1. **Action**: Generate, update, refactor, migrate, test, analyze
2. **Object**: Specific file, function, component, or system
3. **Method/Tool**: Using what approach or tool
4. **Expected Outcome**: What success looks like

### Examples by Task Type

#### Code Generation
**Pattern**: "Have AI generate [component] using [technology/pattern] with [specific requirements]"

✅ "Have AI generate a REST API controller for order management using ASP.NET Core with:
- GET /orders (with pagination)
- POST /orders (with validation)
- Standard error handling pattern from `BaseController.cs`"

#### Code Updates
**Pattern**: "Have AI update [file/function] to [specific change] while [constraint]"

✅ "Have AI update `DatabaseContext.cs` to add `Preferences` entity with:
- JSONB column type for PostgreSQL
- Navigation property from `User` entity
- Migration file with up/down methods"

#### Refactoring
**Pattern**: "Have AI refactor [code location] to [new pattern] maintaining [requirements]"

✅ "Have AI refactor `UserService.cs` dependency injection from constructor injection to property injection, maintaining existing interface contracts and test compatibility"

#### Migration
**Pattern**: "Have AI migrate [from] to [to] converting [specific aspects]"

✅ "Have AI migrate `ConfigurationManager` usage in `AppSettings.cs` from .NET 4.8 to `IConfiguration` pattern for .NET 10, preserving all existing config keys"

#### Testing
**Pattern**: "Have AI create [test type] for [component] covering [scenarios]"

✅ "Have AI create xUnit tests for `OrderValidator.cs` covering:
- Valid order scenarios
- Null/empty field validation
- Business rule violations
- Edge cases from production bugs (see comments in code)"

#### Analysis
**Pattern**: "Have AI analyze [code/system] for [specific concern] and report [format]"

✅ "Have AI analyze `DataAccess` layer for N+1 query patterns, report findings with:
- Affected methods
- Example query output
- Suggested Include() statements"

## Human Review Points

Not everything should be fully automated. Identify critical points where human judgment is essential.

### Always Review Manually
1. **Security changes**: Authentication, authorization, data access controls
2. **Data migrations**: Schema changes, data transformations affecting production
3. **Breaking changes**: API contract modifications, interface changes
4. **Configuration changes**: Connection strings, service endpoints, feature flags
5. **Complex business logic**: Rules that affect money, compliance, or user safety

### Review Format in Plans

```markdown
1. Have AI [generate/update code]

2. Review generated code for:
   - [Specific security concern]
   - [Performance implication]
   - [Edge case handling]

3. Manually verify [critical aspect]
```

**Example**:
```markdown
1. Have AI generate SQL migration script to add `audit_log` table

2. Review migration for:
   - Index performance on high-volume columns
   - Proper foreign key constraints
   - Rollback script completeness

3. Manually test rollback on staging database
```

## Context Requirements for AI

### Minimal Context
When task is straightforward and follows existing patterns:

"Have AI add logging to `ProcessPayment` method using the existing `ILogger` pattern"

AI can infer:
- Where to find logging patterns
- Standard log level conventions
- Message format style

### Moderate Context
When task requires understanding of specific implementation:

"Have AI implement retry logic in `ApiClient.cs`:
- Use Polly library (already in project)
- Retry 3 times with exponential backoff
- Log retry attempts
- Follow pattern in `DatabaseClient.cs`"

Provides:
- Specific library to use
- Configuration values
- Reference implementation

### Maximum Context
When task is novel or has many constraints:

"Have AI create caching layer for product catalog:
- Use Redis (connection string in appsettings.json)
- Cache key pattern: `product:{id}:v{version}`
- TTL: 1 hour for hot products (>100 views/day), 24 hours for others
- Invalidate on product update via `ProductUpdated` event
- Fall back to database if Redis unavailable
- Reference: `UserCacheService.cs` for cache-aside pattern"

Provides:
- Technology choice
- Naming conventions
- Business rules
- Integration points
- Error handling approach
- Reference implementation

## Iteration and Feedback Loops

### Single-Pass Tasks
Some tasks can complete in one iteration:

```markdown
1. Have AI add null check to `GetUser` method with ArgumentNullException
```

Simple, clear, verifiable.

### Multi-Pass Tasks
Complex tasks benefit from iteration:

```markdown
1. Have AI analyze current authentication flow in `AuthController.cs` and document:
   - Current token generation approach
   - Session management pattern
   - Password validation rules

2. Review analysis for accuracy

3. Have AI propose OAuth 2.0 migration approach based on current implementation

4. Review proposal and provide feedback

5. Have AI implement approved approach incrementally:
   a. Add OAuth dependencies
   b. Create new auth endpoints (leaving old ones)
   c. Add feature flag to switch between old/new
   d. Update tests

6. Review each increment before proceeding to next
```

**Why iterate**:
- Allows course correction
- Reduces waste from wrong assumptions
- Builds shared understanding
- Validates approach before full commitment

## Anti-Patterns to Avoid

### ❌ The Kitchen Sink
"Have AI implement the entire feature"

**Problem**: Too broad, no clear success criteria, high risk of misunderstanding

**Fix**: Break into specific, verifiable steps

### ❌ The Assumption Bomb
"Have AI integrate with the payment gateway"

**Problem**: Assumes AI knows which gateway, what the API looks like, authentication method

**Fix**: "Have AI integrate with Stripe payment gateway using the existing `IPaymentProvider` interface, following the pattern in `PayPalProvider.cs`"

### ❌ The Mind Reader
"Have AI fix the performance issue"

**Problem**: Which performance issue? Where? What's the target?

**Fix**: "Have AI optimize the `GetUserOrders` query that's taking 3+ seconds with 1000+ orders by adding appropriate indexes based on query execution plan"

### ❌ The Hope and Pray
"Have AI update the code and everything should work"

**Problem**: No verification step, no definition of "work"

**Fix**: Add explicit verification: "Have AI update the code, then verify by running existing test suite and checking that `TestOrderProcessing` passes"

## Template for Complex Delegations

Use this structure for non-trivial tasks:

```markdown
### [Task Name]

**Context**:
- Current state: [what exists now]
- Goal: [what we want to achieve]
- Constraints: [what we must maintain/avoid]

**Implementation**:
1. Have AI [first step]
   - Input: [what AI needs]
   - Expected output: [what to produce]
   - Success criteria: [how to verify]

2. Review [output] for:
   - [Concern 1]
   - [Concern 2]

3. Have AI [second step] based on review feedback

4. Manually verify [critical aspect] by [method]

**Acceptance**:
- [ ] [Verification checkpoint 1]
- [ ] [Verification checkpoint 2]
```

## Real-World Examples

### Example 1: Simple Enhancement
```markdown
Have AI add request logging to `ApiController.cs`:
- Log request path, method, and user ID
- Use structured logging with Serilog (already configured)
- Follow pattern in `AuditController.cs`
```

**Why it works**: Specific file, clear requirements, reference implementation

### Example 2: Data Migration
```markdown
1. Have AI analyze current `users` table schema:
   - Document current columns and types
   - Identify foreign key relationships
   - Note any indexes or constraints

2. Review analysis for accuracy

3. Have AI generate migration script to add `preferences` JSONB column:
   - Include default value for existing rows
   - Add GIN index for JSONB queries
   - Generate both up and down migrations
   - Follow naming pattern: `V{timestamp}__AddUserPreferences.sql`

4. Review migration for:
   - Index performance impact
   - Rollback safety
   - Data type correctness

5. Manually test migration on staging database

6. Have AI update C# entity model `User.cs` to include Preferences property
```

**Why it works**: Iterative, validated at each step, clear success criteria

### Example 3: Bug Fix
```markdown
1. Reproduce the bug manually:
   - Navigate to /orders/123
   - Observe 500 error in console

2. Have AI examine error logs and `OrderController.cs` to identify root cause

3. Review AI's diagnosis for accuracy

4. Have AI implement fix in `OrderController.cs`:
   - Add null check before accessing order.Customer
   - Return 404 with meaningful error message if order not found
   - Follow error response pattern in `ErrorResponse.cs`

5. Have AI add test case to `OrderControllerTests.cs` covering this scenario

6. Manually verify:
   - Test returns 404 for non-existent order
   - Error message is clear
   - No other endpoints affected
```

**Why it works**: Diagnosis before fix, specific implementation, comprehensive verification

## Key Takeaways

1. **Be specific**: "Update user validation" → "Add email format validation to User.cs using regex pattern"
2. **Provide context**: Include relevant files, patterns, libraries to reference
3. **Define success**: What does "done" look like? How do we verify?
4. **Iterate wisely**: Simple tasks single-pass, complex tasks multi-pass
5. **Review critically**: Human judgment for security, data, breaking changes
6. **Learn patterns**: Reference existing code when possible

The goal is to make AI execution as deterministic as possible while preserving human judgment where it matters most.
