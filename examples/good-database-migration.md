# Good Example: Database Migration Plan

This example demonstrates a well-structured implementation plan for adding user preferences to an existing database.

## Add User Preferences to Database

### Verification Steps
1. Check current `users` table schema:
   ```sql
   SELECT column_name, data_type, is_nullable 
   FROM information_schema.columns 
   WHERE table_name = 'users'
   ```
2. Verify we have ALTER permissions: `SELECT has_table_privilege('users', 'ALTER')`
3. Confirm PostgreSQL version supports JSONB: `SELECT version()`

### Implementation

1. **Have AI analyze current schema and generate migration script**
   - Context: Users table exists with id, email, name, created_at columns
   - Generate SQL to add `preferences` JSONB column with default empty object `{}`
   - Include GIN index for efficient JSONB querying: `CREATE INDEX idx_user_preferences ON users USING GIN (preferences)`
   - Create both up and down migrations following naming: `V20241123_001__AddUserPreferences.sql`
   - Expected output: Two SQL files (up and down)

2. **Review migration script for:**
   - Default value handling (all existing users get empty object, not null)
   - Index creation (won't block table during creation on large datasets)
   - Rollback safety (down migration cleanly removes column and index)
   - Transaction wrapping (entire migration in BEGIN/COMMIT)

3. **Have AI create test script to validate migration**
   - Insert test user before migration
   - Run migration
   - Verify test user has default empty preferences
   - Insert new user with preferences
   - Query preferences using JSONB operators
   - Run down migration and verify cleanup

4. **Manually test on local database:**
   - Run up migration
   - Check schema change
   - Verify existing data unchanged
   - Test rollback with down migration

5. **Have AI update C# entity model**
   - Add `Preferences` property to `User.cs` entity
   - Type: `Dictionary<string, object>` or custom `UserPreferences` class
   - Configure EF Core JSON column mapping in `UserConfiguration.cs`
   - Follow existing entity configuration patterns

6. **Have AI update repository layer**
   - Add methods to `IUserRepository.cs`: `GetUserPreferencesAsync`, `UpdateUserPreferencesAsync`
   - Implement in `UserRepository.cs` with proper JSONB querying
   - Add appropriate indexes hints if needed

7. **Have AI create integration tests**
   - Test reading preferences from existing users (should return empty object)
   - Test creating users with preferences
   - Test updating preferences
   - Test querying users by preference values

8. **Review all code changes before merging**

9. **Execute migration on staging database during low-traffic window**

10. **Monitor for 24 hours before production deployment**

### Dependencies
None - this is an additive change that doesn't affect existing functionality

### 🚨 Unvalidated Assumptions
None - all verified in verification steps

---

## Why This Plan Works

### ✅ Validates Assumptions First
Steps 1-3 confirm:
- Current schema structure
- Database permissions
- Technology support

### ✅ Clear AI Delegation
Each step specifies:
- What AI should generate
- What context AI has
- What the expected output is

### ✅ Human Review Points
Explicitly identifies where human judgment is needed:
- Migration script review (step 2)
- Local testing (step 4)
- Code review (step 8)
- Monitoring (step 10)

### ✅ Incremental Approach
Breaks complex change into:
1. Database structure
2. Entity model
3. Repository layer
4. Tests
5. Deployment

### ✅ Risk Mitigation
Includes:
- Rollback scripts
- Test scripts
- Local testing before staging
- Staging before production
- Monitoring period

### ✅ No Enterprise Theater
No mention of:
- Stakeholder approvals
- Week-based timelines
- Team alignment meetings
- Sign-off gates

### ✅ Realistic Timeline
This plan could be completed in:
- 2-3 hours for experienced developer with AI
- No artificial week-long phases

### ✅ Focused and Concise
Plan is ~300 words of actionable steps
- No filler content
- No vague instructions
- Easy to scan and execute
