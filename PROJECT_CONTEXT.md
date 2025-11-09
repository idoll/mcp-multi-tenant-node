# SFMC Multi-Tenant MCP Server - Project Context

## Project Overview
Building a multi-tenant MCP (Model Context Protocol) server that allows AI assistants (Claude, ChatGPT) to interact with Salesforce Marketing Cloud APIs on behalf of multiple organizations.

## Critical Architecture Decisions

### Multi-Tenancy Strategy
- **Pattern**: Single shared server, tenant context via AsyncLocalStorage
- **Isolation**: Each tenant's credentials stored in HashiCorp Vault at `/sfmc/{tenant_id}/credentials`
- **Context Propagation**: Use `nestjs-cls` for automatic tenant context through request lifecycle
- **Database**: Shared Postgres with Row-Level Security (RLS) and `tenant_id` column

### Tech Stack
- **Framework**: NestJS 10+ with TypeScript 5+
- **MCP SDK**: `@modelcontextprotocol/sdk` (official TypeScript SDK)
- **Tenant Context**: `nestjs-cls` (wraps AsyncLocalStorage)
- **Database**: Postgres with Prisma ORM
- **Secrets**: HashiCorp Vault via `node-vault`
- **Caching**: Redis via `ioredis`
- **SFMC APIs**: Custom axios clients (REST + SOAP)

### Code Organization Principles

#### 1. Tenant Context Rules
```typescript
// ✅ ALWAYS get tenant context using ClsService
constructor(private cls: ClsService) {}

getTenantId(): string {
  return this.cls.get('tenantId');
}

// ❌ NEVER use global variables or singletons for tenant data
// ❌ NEVER hardcode tenant IDs except in middleware default
```

#### 2. MCP Tool Patterns
```typescript
// ✅ Tools automatically use tenant context
server.tool('tool_name', schema, async (args) => {
  const tenantId = this.cls.get('tenantId');
  const credentials = await this.vault.get(`/sfmc/${tenantId}/credentials`);
  return await this.executeSfmcOperation(credentials, args);
});

// ❌ NEVER pass tenant ID as a tool parameter visible to LLM
```

#### 3. Security Requirements
- All tenant credentials MUST be in Vault, never environment variables
- All database queries MUST include tenant_id filter
- All logs MUST include tenant_id for audit trails
- Session-tenant binding MUST be validated on every request
- SFMC OAuth tokens MUST be cached in Redis with tenant prefix

#### 4. Session Management
```typescript
// ✅ Store sessions with tenant validation
interface TenantSession {
  sessionId: string;
  tenantId: string;
  transport: StreamableHTTPServerTransport;
  mcpServer: McpServer;
  createdAt: Date;
}

// ❌ NEVER allow session reuse across different tenants
```

## Key Dependencies & Versions
```json
{
  "@nestjs/common": "^10.0.0",
  "nestjs-cls": "^4.0.0",
  "@modelcontextprotocol/sdk": "latest",
  "ioredis": "^5.0.0",
  "node-vault": "^0.10.0",
  "@prisma/client": "^5.0.0"
}
```

## Development Workflow

### Starting a New Feature
1. Read relevant docs in `/docs` directory
2. Check existing patterns in similar files
3. Ensure tenant context is properly propagated
4. Add logging with tenant_id
5. Write tests that validate tenant isolation

### Testing Multi-Tenancy
Every feature MUST be tested with multiple tenants to ensure isolation.

## Common Patterns

### Service Structure
```typescript
@Injectable()
export class MyService {
  constructor(
    private cls: ClsService,
    private vault: VaultService,
    private prisma: PrismaService
  ) {}
  
  async doSomething() {
    const tenantId = this.cls.get('tenantId');
    // Use tenantId for all operations
  }
}
```

### Controller Structure  
```typescript
@Controller('mcp')
export class McpController {
  @Get(':tenantId')
  async initSession(
    @Param('tenantId') tenantId: string,
    @Res() res: Response
  ) {
    // Validate tenant, create session
  }
}
```

## References
- MCP Specification: https://modelcontextprotocol.io/docs
- NestJS CLS: https://papooch.github.io/nestjs-cls/
- SFMC API Docs: https://developer.salesforce.com/docs/marketing/marketing-cloud/