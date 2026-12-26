# BusinessPulse AI - Database Architecture

## Architecture Overview

BusinessPulse AI uses a shared-database multi-tenant
architecture with business-specific data isolation.

Development Database: SQLite
Planned Production Database: PostgreSQL
ORM: Entity Framework Core
Authentication: ASP.NET Core Identity

## Core Entities

### Business

- Id (Guid, Primary Key)
- Name (Required, 150 characters)
- Slug (Required, Unique, 100 characters)
- Industry (Optional, 100 characters)
- Description (Optional, 1000 characters)
- CurrencyCode (Required, 3 characters)
- TimeZoneId (Required, 100 characters)
- IsActive
- CreatedAtUtc
- UpdatedAtUtc

### ApplicationUser

Extends ASP.NET Core IdentityUser.

Custom properties:

- FirstName
- LastName
- CreatedAtUtc
- LastLoginAtUtc
- IsActive

### BusinessMember

- Id (Guid, Primary Key)
- BusinessId (Guid, Foreign Key)
- UserId (String, Foreign Key)
- Role (BusinessRole)
- IsActive
- JoinedAtUtc
- UpdatedAtUtc

Unique constraint:

- BusinessId + UserId

## Entity Relationships

- Business has many BusinessMembers.
- ApplicationUser has many BusinessMembers.
- BusinessMember belongs to one Business.
- BusinessMember belongs to one ApplicationUser.

## Business Roles

1. Viewer
2. Contributor
3. Analyst
4. Administrator
5. Owner

Roles are specific to individual business workspaces.
Permissions are enforced through authorization policies.

## Security Requirements

- Validate business membership server-side.
- Enforce tenant isolation on reads and writes.
- Never trust client-supplied tenant identifiers.
- Store customer files outside wwwroot.
- Never commit credentials or customer data.
- Protect business ownership and billing operations.
- Test cross-tenant access restrictions.

## Database Conventions

- Singular entity class names.
- Plural database table names.
- GUID identifiers for custom business entities.
- String identifiers for ASP.NET Identity users.
- UTC timestamps.
- Decimal values for financial amounts.
- EF Core Fluent API configurations.
- EF Core migrations for schema changes.

## Future Database Modules

### Phase 2 - Data Ingestion

- DataSources
- DataImports
- DataColumns
- DataRecords

### Phase 3 - Business Intelligence

- Dashboards
- DashboardWidgets
- Metrics

### Phase 4 - Artificial Intelligence

- AIInsights
- AIConversations
- AIMessages
- AIUsageLogs

### Phase 5 - Business Automation

- Reports
- ReportSchedules
- Alerts
- Notifications

### Phase 6 - Commercialization

- SubscriptionPlans
- Subscriptions
- BillingEvents

## Implementation Status

- [x] Initial architecture designed
- [ ] Business entity implemented
- [ ] ApplicationUser entity implemented
- [ ] BusinessMember entity implemented
- [ ] Entity relationships configured
- [ ] Database migrations applied
- [ ] Tenant isolation implemented
- [ ] Business onboarding implemented
- [ ] Security and integration tests completed
