# TOPIC - Global Auth Service: Implementation Plan & Architecture

## Executive Summary

This document outlines the comprehensive architecture and implementation plan for a **Global Authentication Service** that provides SSO, centralized user management, and role-based access control (RBAC) across multiple independent applications in your ecosystem.

---

## 1. High-Level Architecture Diagram

![alt text](/images/system_design.png)

### Data Flow Example: User Login from Project A

1. **Request Initiation**: ShopCardd app sends `POST /api/v1/auth/login` with API Key in header
2. **Load Balancer**: NGINX routes to API Gateway, applies rate limiting
3. **API Gateway (Kong)**:
    - Validates API Key
    - Extracts `project_id` from API key mapping
    - Forwards request to Auth Service with `X-Project-ID` header
4. **Auth Service**:
    - Validates credentials against PostgreSQL
    - Checks user belongs to requesting project
    - Retrieves user roles/permissions for that project
    - Generates JWT with project context
    - Stores session in Redis
5. **Response**: Returns JWT + Refresh Token to client
6. **Async Processing**: Publishes audit log event to RabbitMQ

---

## 2. Database Schema & Multi-Tenancy Strategy

### Multi-Tenancy Approach: **Row-Level Multi-Tenancy with Project Isolation**

Every data record includes a `project_id` foreign key, ensuring complete data isolation between projects. This approach offers the best balance of:

-   **Data Isolation**: Projects cannot access each other's data
-   **Cost Efficiency**: Single database instance serves all projects
-   **Flexibility**: Easy to migrate individual projects to separate DBs if needed
-   **Performance**: Proper indexing ensures queries remain fast

### PostgreSQL Schema Design

```sql
-- ============================================
-- PROJECTS TABLE
-- ============================================
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    domain VARCHAR(255),
    api_key VARCHAR(64) UNIQUE NOT NULL,
    api_secret_hash VARCHAR(255) NOT NULL,
    status VARCHAR(20) DEFAULT 'active', -- active, suspended, archived
    settings JSONB DEFAULT '{}', -- project-specific configs
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_projects_slug (slug),
    INDEX idx_projects_api_key (api_key),
    INDEX idx_projects_status (status)
);

-- ============================================
-- USERS TABLE
-- ============================================
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    password_hash VARCHAR(255),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    avatar_url TEXT,
    email_verified BOOLEAN DEFAULT FALSE,
    phone_verified BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'active', -- active, suspended, deleted
    last_login_at TIMESTAMP,
    password_changed_at TIMESTAMP,
    failed_login_attempts INTEGER DEFAULT 0,
    locked_until TIMESTAMP,
    metadata JSONB DEFAULT '{}', -- flexible user attributes
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    UNIQUE (project_id, email),

    -- Indexes
    INDEX idx_users_project_id (project_id),
    INDEX idx_users_email (email),
    INDEX idx_users_phone (phone),
    INDEX idx_users_status (project_id, status),
    INDEX idx_users_created_at (project_id, created_at DESC)
);

-- ============================================
-- ROLES TABLE
-- ============================================
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL,
    description TEXT,
    is_system_role BOOLEAN DEFAULT FALSE, -- e.g., super_admin, admin
    permissions JSONB DEFAULT '[]', -- array of permission strings
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    UNIQUE (project_id, slug),

    -- Indexes
    INDEX idx_roles_project_id (project_id),
    INDEX idx_roles_slug (project_id, slug)
);

-- ============================================
-- USER_ROLES TABLE (Many-to-Many)
-- ============================================
CREATE TABLE user_roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    assigned_by UUID REFERENCES users(id),
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP, -- optional: temporary role assignments

    -- Constraints
    UNIQUE (user_id, role_id),

    -- Indexes
    INDEX idx_user_roles_user_id (user_id),
    INDEX idx_user_roles_role_id (role_id),
    INDEX idx_user_roles_project_id (project_id)
);

-- ============================================
-- PERMISSIONS TABLE (Optional: for dynamic permissions)
-- ============================================
CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    resource VARCHAR(100) NOT NULL, -- e.g., users, orders, products
    action VARCHAR(50) NOT NULL, -- e.g., create, read, update, delete
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_permissions_resource_action (resource, action)
);

-- ============================================
-- REFRESH_TOKENS TABLE
-- ============================================
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) UNIQUE NOT NULL,
    device_info JSONB DEFAULT '{}', -- user agent, IP, device name
    expires_at TIMESTAMP NOT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    revoked_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_refresh_tokens_user_id (user_id),
    INDEX idx_refresh_tokens_token_hash (token_hash),
    INDEX idx_refresh_tokens_expires_at (expires_at)
);

-- ============================================
-- OAUTH_CONNECTIONS TABLE
-- ============================================
CREATE TABLE oauth_connections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider VARCHAR(50) NOT NULL, -- google, github, facebook, etc.
    provider_user_id VARCHAR(255) NOT NULL,
    access_token TEXT,
    refresh_token TEXT,
    token_expires_at TIMESTAMP,
    profile_data JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    UNIQUE (project_id, provider, provider_user_id),

    -- Indexes
    INDEX idx_oauth_user_id (user_id),
    INDEX idx_oauth_provider (project_id, provider)
);

-- ============================================
-- AUDIT_LOGS TABLE
-- ============================================
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL, -- login, logout, password_reset, etc.
    resource_type VARCHAR(100), -- user, role, permission
    resource_id UUID,
    ip_address INET,
    user_agent TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_audit_logs_project_id (project_id),
    INDEX idx_audit_logs_user_id (user_id),
    INDEX idx_audit_logs_action (action),
    INDEX idx_audit_logs_created_at (project_id, created_at DESC)
);

-- ============================================
-- PASSWORD_RESET_TOKENS TABLE
-- ============================================
CREATE TABLE password_reset_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) UNIQUE NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    used_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_reset_tokens_user_id (user_id),
    INDEX idx_reset_tokens_token_hash (token_hash)
);

-- ============================================
-- EMAIL_VERIFICATION_TOKENS TABLE
-- ============================================
CREATE TABLE email_verification_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) UNIQUE NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    verified BOOLEAN DEFAULT FALSE,
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Indexes
    INDEX idx_verification_tokens_user_id (user_id),
    INDEX idx_verification_tokens_token_hash (token_hash)
);
```

### Redis Schema Design (Session Storage)

```
Key Pattern: session:{project_id}:{user_id}:{session_id}
Value: {
  userId: "uuid",
  projectId: "uuid",
  roles: ["admin", "editor"],
  permissions: ["users:read", "users:write"],
  deviceInfo: {...},
  createdAt: "timestamp",
  lastActivity: "timestamp"
}
TTL: 24 hours (sliding window on activity)

Key Pattern: refresh_token:{token_hash}
Value: {
  userId: "uuid",
  projectId: "uuid",
  expiresAt: "timestamp"
}
TTL: 30 days

Key Pattern: token_blacklist:{jti}
Value: "1"
TTL: Until original token expiry

Key Pattern: rate_limit:{project_id}:{ip}:{endpoint}
Value: request_count
TTL: 1 minute
```

### Data Isolation Strategy

**Every query MUST include project_id in WHERE clause:**

```sql
-- CORRECT: Project-scoped query
SELECT * FROM users
WHERE project_id = $1 AND email = $2;

-- INCORRECT: Missing project isolation
SELECT * FROM users
WHERE email = $1;
```

**Application-Level Safeguards:**

1. **Middleware Layer**: Extract `project_id` from validated API key and inject into request context
2. **Repository Pattern**: All database queries automatically include project_id filter
3. **Row-Level Security (RLS)**: PostgreSQL RLS policies as additional safeguard

```sql
-- Example RLS Policy
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY users_isolation_policy ON users
USING (project_id = current_setting('app.current_project_id')::UUID);
```

---

## 3. Integration & Implementation Plan

### 3.1 API Design

**Base URL**: `https://auth.domain.com/api/v1`

**Authentication**: API Key in header `X-API-Key: {project_api_key}`

#### Core Endpoints

```yaml
# ============================================
# AUTHENTICATION ENDPOINTS
# ============================================

POST /auth/register
Description: Register a new user
Headers:
  X-API-Key: string (required)
  Content-Type: application/json
Request Body:
  {
    "email": "user@example.com",
    "password": "SecurePass123!",
    "firstName": "Himanshu",
    "lastName": "Wandhare",
    "phone": "+1234567890",
    "metadata": {}
  }
Response: 201 Created
  {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "firstName": "Himanshu",
      "lastName": "Wandhare",
      "emailVerified": false
    },
    "message": "Registration successful. Verification email sent."
  }

---

POST /auth/login
Description: Authenticate user and return JWT
Headers:
  X-API-Key: string (required)
  Content-Type: application/json
Request Body:
  {
    "email": "user@example.com",
    "password": "SecurePass123!",
    "deviceInfo": {
      "deviceName": "iPhone 13",
      "deviceId": "unique-device-id"
    }
  }
Response: 200 OK
  {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600,
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "roles": ["user"],
      "permissions": ["orders:read", "orders:create"]
    }
  }

---

POST /auth/refresh
Description: Refresh access token using refresh token
Headers:
  X-API-Key: string (required)
  Content-Type: application/json
Request Body:
  {
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
  }
Response: 200 OK
  {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600
  }

---

POST /auth/logout
Description: Logout user and invalidate tokens
Headers:
  X-API-Key: string (required)
  Authorization: Bearer {accessToken}
Response: 200 OK
  {
    "message": "Logout successful"
  }

---

POST /auth/forgot-password
Description: Initiate password reset flow
Headers:
  X-API-Key: string (required)
Request Body:
  {
    "email": "user@example.com"
  }
Response: 200 OK
  {
    "message": "Password reset email sent"
  }

---

POST /auth/reset-password
Description: Reset password with token
Headers:
  X-API-Key: string (required)
Request Body:
  {
    "token": "reset-token-from-email",
    "newPassword": "NewSecurePass123!"
  }
Response: 200 OK
  {
    "message": "Password reset successful"
  }

---

POST /auth/verify-email
Description: Verify email with token
Headers:
  X-API-Key: string (required)
Request Body:
  {
    "token": "verification-token-from-email"
  }
Response: 200 OK
  {
    "message": "Email verified successfully"
  }

---

GET /auth/oauth/{provider}
Description: Initiate OAuth flow (Google, GitHub, etc.)
Query Params:
  redirect_uri: string (required)
Response: 302 Redirect to OAuth provider

---

GET /auth/oauth/{provider}/callback
Description: OAuth callback handler
Query Params:
  code: string
  state: string
Response: 302 Redirect with tokens in URL/cookies

---

# ============================================
# USER MANAGEMENT ENDPOINTS
# ============================================

GET /users/me
Description: Get current user profile
Headers:
  Authorization: Bearer {accessToken}
Response: 200 OK
  {
    "id": "uuid",
    "email": "user@example.com",
    "firstName": "Himanshu",
    "roles": ["user", "editor"],
    "permissions": [...]
  }

---

PATCH /users/me
Description: Update current user profile
Headers:
  Authorization: Bearer {accessToken}
Request Body:
  {
    "firstName": "Jane",
    "phone": "+9876543210"
  }
Response: 200 OK

---

GET /users
Description: List users (Admin only)
Headers:
  Authorization: Bearer {accessToken}
Query Params:
  page: number (default: 1)
  limit: number (default: 20)
  search: string
  role: string
Response: 200 OK
  {
    "users": [...],
    "pagination": {
      "total": 100,
      "page": 1,
      "pages": 5
    }
  }

---

GET /users/{userId}
Description: Get specific user (Admin only)
Headers:
  Authorization: Bearer {accessToken}
Response: 200 OK

---

# ============================================
# ROLE & PERMISSION ENDPOINTS
# ============================================

GET /roles
Description: List all roles in project
Headers:
  Authorization: Bearer {accessToken}
Response: 200 OK
  {
    "roles": [
      {
        "id": "uuid",
        "name": "Administrator",
        "slug": "admin",
        "permissions": ["users:*", "roles:*"]
      }
    ]
  }

---

POST /roles
Description: Create new role (Admin only)
Headers:
  Authorization: Bearer {accessToken}
Request Body:
  {
    "name": "Content Editor",
    "slug": "editor",
    "permissions": ["posts:read", "posts:write"]
  }
Response: 201 Created

---

PATCH /users/{userId}/roles
Description: Assign/remove roles (Admin only)
Headers:
  Authorization: Bearer {accessToken}
Request Body:
  {
    "roleIds": ["uuid1", "uuid2"]
  }
Response: 200 OK

---

# ============================================
# ADMIN / PROJECT MANAGEMENT
# ============================================

GET /admin/projects
Description: List all projects (Super Admin only)
Headers:
  Authorization: Bearer {accessToken}
Response: 200 OK

---

POST /admin/projects
Description: Create new project
Request Body:
  {
    "name": "New E-commerce App",
    "slug": "new-ecommerce",
    "domain": "shop.example.com"
  }
Response: 201 Created
  {
    "project": {...},
    "apiKey": "generated-api-key",
    "apiSecret": "generated-secret"
  }

---

GET /admin/audit-logs
Description: Get audit logs
Query Params:
  userId: uuid
  action: string
  startDate: date
  endDate: date
Response: 200 OK
```

### 3.2 Tech Stack Choices

| Component                   | Technology           | Justification                                                                                                                                                                                                     |
| --------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Runtime**                 | Node.js 20 LTS       | Non-blocking I/O perfect for auth service handling many concurrent connections. Large ecosystem for auth libraries.                                                                                               |
| **Framework**               | NestJS               | Enterprise-grade structure with built-in dependency injection, middleware, guards. TypeScript support ensures type safety. Modular architecture ideal for microservices.                                          |
| **Database**                | PostgreSQL 15        | ACID compliance critical for auth data. Strong JSONB support for flexible metadata. Excellent performance with proper indexing. Row-level security for additional isolation. Battle-tested for multi-tenant apps. |
| **Cache/Session**           | Redis Cluster        | Sub-millisecond latency for session lookups. Built-in TTL for automatic token expiry. Persistence options (AOF) prevent session loss. Pub/Sub for real-time features.                                             |
| **API Gateway**             | Kong                 | Industry-standard for microservices. Built-in rate limiting, API key management, request transformation. Plugin ecosystem (OAuth2, JWT validation). High performance (C/Lua core).                                |
| **Message Queue**           | RabbitMQ             | Reliable message delivery with acknowledgments. Flexible routing (direct, topic, fanout exchanges). Dead letter queues for failure handling. Better for task queues vs Kafka's log-based approach.                |
| **Load Balancer**           | NGINX                | Proven stability and performance. SSL/TLS termination. Advanced rate limiting. Low resource footprint.                                                                                                            |
| **Monitoring**              | Prometheus + Grafana | Pull-based metrics ideal for microservices. Rich query language (PromQL). Grafana provides beautiful dashboards.                                                                                                  |
| **Logging**                 | ELK Stack            | Elasticsearch for fast log searching. Logstash for log aggregation. Kibana for visualization and alerts.                                                                                                          |
| **Tracing**                 | Jaeger               | OpenTelemetry compatible. Distributed tracing across services. Performance bottleneck identification.                                                                                                             |
| **Container Orchestration** | Kubernetes (K8s)     | Auto-scaling based on load. Self-healing containers. Rolling updates with zero downtime. Service discovery.                                                                                                       |

**Why NOT certain alternatives:**

-   **MongoDB over PostgreSQL**: Auth data is relational (users → roles → permissions). PostgreSQL's JSONB handles flexible metadata while maintaining referential integrity. ACID compliance is non-negotiable for financial/auth data.

-   **Kafka over RabbitMQ**: Kafka is overkill for our use case. We need task queues (send email, log audit), not event streaming. RabbitMQ is simpler to operate and has better message acknowledgment patterns.

-   **Express over NestJS**: While Express is lighter, NestJS provides structure that prevents spaghetti code in large teams. Built-in guards, interceptors, and decorators reduce boilerplate for auth logic.

### 3.3 Failure Handling & Resilience

#### Circuit Breaker Pattern

```typescript
// Implemented using @nestjs/terminus and custom decorators

@Injectable()
export class EmailService {
    private circuitBreaker = new CircuitBreaker({
        failureThreshold: 5, // Open after 5 failures
        successThreshold: 2, // Close after 2 successes
        timeout: 30000, // 30 second timeout
        resetTimeout: 60000, // Try again after 1 minute
    });

    async sendEmail(to: string, subject: string, body: string) {
        return this.circuitBreaker.execute(async () => {
            // Actual email sending logic
            await this.emailProvider.send(to, subject, body);
        });
    }
}
```

#### Retry Strategy with Exponential Backoff

```typescript
// RabbitMQ consumer with retry logic

@Injectable()
export class EmailWorker {
    @RabbitSubscribe({
        exchange: "auth.events",
        routingKey: "email.send",
        queue: "email-queue",
        queueOptions: {
            durable: true,
            deadLetterExchange: "auth.dlx",
            messageTtl: 3600000, // 1 hour
        },
    })
    async handleEmailJob(msg: EmailJobMessage) {
        const maxRetries = 3;
        const retryCount = msg.retryCount || 0;

        try {
            await this.emailService.sendEmail(msg.to, msg.subject, msg.body);
            // Acknowledge successful processing
            return { success: true };
        } catch (error) {
            if (retryCount < maxRetries) {
                // Exponential backoff: 1s, 2s, 4s
                const delay = Math.pow(2, retryCount) * 1000;

                // Re-queue with delay
                await this.queueService.publish(
                    "email.send",
                    {
                        ...msg,
                        retryCount: retryCount + 1,
                    },
                    { delay }
                );

                return { requeued: true };
            } else {
                // Max retries exceeded, send to DLQ
                await this.logService.error("Email failed after max retries", {
                    msg,
                    error,
                });
                // DLQ will be handled separately for manual intervention
                throw error;
            }
        }
    }
}
```

#### Database Failover Strategy

```typescript
// PostgreSQL read replicas for high availability

@Injectable()
export class DatabaseService {
    constructor(
        @InjectDataSource("primary") private primaryDB: DataSource,
        @InjectDataSource("replica") private replicaDB: DataSource
    ) {}

    // Writes always go to primary
    async executeWrite(query: string, params: any[]) {
        try {
            return await this.primaryDB.query(query, params);
        } catch (error) {
            // Alert ops team, primary DB is down
            await this.alertService.critical("Primary DB unavailable", error);
            throw new ServiceUnavailableException("Database write failed");
        }
    }

    // Reads can use replica with fallback to primary
    async executeRead(query: string, params: any[]) {
        try {
            return await this.replicaDB.query(query, params);
        } catch (error) {
            this.logger.warn("Replica unavailable, falling back to primary");
            return await this.primaryDB.query(query, params);
        }
    }
}
```

#### API Rate Limiting & Throttling

```typescript
// Implemented at Kong API Gateway level + Application level

// Kong configuration (declarative)
rate-limiting:
  - name: rate-limiting
    config:
      minute: 60
      hour: 1000
      policy: redis
      redis_host: redis.cluster
      fault_tolerant: true  // Continue even if Redis is down

// Application-level (NestJS)
@Injectable()
export class RateLimitGuard implements CanActivate {
  constructor(private redis: RedisService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const key = `rate_limit:${request.project.id}:${request.ip}:${request.route}`;

    const current = await this.redis.incr(key);
    if (current === 1) {
      await this.redis.expire(key, 60); // 1 minute window
    }

    if (current > request.project.rateLimit) {
      throw new ThrottlerException('Rate limit exceeded');
    }

    return true;
  }
}
```

#### Graceful Degradation

```typescript
// Feature flags for graceful degradation

@Injectable()
export class AuthService {
    async login(email: string, password: string, projectId: string) {
        // Core authentication - always required
        const user = await this.validateCredentials(email, password, projectId);

        // Non-critical features with fallbacks
        try {
            // Try to log audit trail
            await this.auditService.log("login", user.id);
        } catch (error) {
            // Don't block login if audit logging fails
            this.logger.error("Audit logging failed", error);
        }

        try {
            // Try to send login notification email
            if (
                await this.featureFlags.isEnabled(
                    "login_notifications",
                    projectId
                )
            ) {
                await this.emailService.sendLoginNotification(user.email);
            }
        } catch (error) {
            // Don't block login if email fails
            this.logger.error("Login notification failed", error);
        }

        // Return tokens regardless of non-critical failures
        return this.generateTokens(user);
    }
}
```

#### Health Checks & Auto-Recovery

```typescript
// Kubernetes liveness and readiness probes

@Controller("health")
export class HealthController {
    constructor(
        private health: HealthCheckService,
        private db: TypeOrmHealthIndicator,
        private redis: RedisHealthIndicator,
        private rabbitmq: RabbitMQHealthIndicator
    ) {}

    @Get("live")
    // Liveness: Is the service running?
    async liveness() {
        return { status: "ok", timestamp: new Date().toISOString() };
    }

    @Get("ready")
    // Readiness: Can the service handle requests?
    async readiness() {
        return this.health.check([
            () => this.db.pingCheck("database", { timeout: 1000 }),
            () => this.redis.pingCheck("redis", { timeout: 1000 }),
            () => this.rabbitmq.checkConnection("rabbitmq"),
        ]);
    }
}
```

**Kubernetes Deployment Configuration:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: auth-service
spec:
    replicas: 3
    template:
        spec:
            containers:
                - name: auth-service
                  image: auth-service:latest
                  livenessProbe:
                      httpGet:
                          path: /health/live
                          port: 3000
                      initialDelaySeconds: 30
                      periodSeconds: 10
                      failureThreshold: 3
                  readinessProbe:
                      httpGet:
                          path: /health/ready
                          port: 3000
                      initialDelaySeconds: 10
                      periodSeconds: 5
                      failureThreshold: 2
                  resources:
                      requests:
                          memory: "256Mi"
                          cpu: "200m"
                      limits:
                          memory: "512Mi"
                          cpu: "500m"
```

#### Disaster Recovery Plan

| Scenario                        | Detection               | Recovery Strategy                                | RTO    | RPO                  |
| ------------------------------- | ----------------------- | ------------------------------------------------ | ------ | -------------------- |
| **Primary DB Failure**          | Health check failure    | Auto-failover to replica, promote to primary     | 2 min  | 0 (sync replication) |
| **Redis Cluster Down**          | Connection timeout      | Use database for sessions (degraded performance) | 1 min  | N/A                  |
| **RabbitMQ Failure**            | Message publish failure | Queue in-memory buffer, retry when available     | 5 min  | 5 min                |
| **Service Instance Crash**      | K8s liveness probe      | K8s restarts pod automatically                   | 30 sec | N/A                  |
| **Complete Data Center Outage** | Multi-region monitoring | Failover to DR region                            | 15 min | 5 min                |

---

## 4. Roadmap (Micro-Steps)

### Phase 1: Foundation & Setup

**Sprint 1.1: Environment Setup**

-   [ ] Set up Git repository with monorepo structure (NX/Lerna)
-   [ ] Configure development, staging, production environments
-   [ ] Set up PostgreSQL with connection pooling (PgBouncer)
-   [ ] Set up Redis cluster (3 master + 3 replica nodes)
-   [ ] Configure RabbitMQ with management plugin
-   [ ] Set up Docker Compose for local development
-   [ ] Configure CI/CD pipeline (GitHub Actions/GitLab CI)

**Sprint 1.2: Core Infrastructure**

-   [ ] Initialize NestJS project with modular structure
-   [ ] Set up TypeORM with migrations system
-   [ ] Implement database seeding scripts
-   [ ] Configure environment variables with validation (Joi schema)
-   [ ] Set up logging infrastructure (Winston + ELK)
-   [ ] Implement health check endpoints
-   [ ] Set up API documentation (Swagger/OpenAPI)

**Sprint 1.3: Database Schema Implementation**

-   [ ] Create migration: projects table
-   [ ] Create migration: users table with constraints
-   [ ] Create migration: roles and permissions tables
-   [ ] Create migration: user_roles junction table
-   [ ] Create migration: refresh_tokens table
-   [ ] Create migration: audit_logs table
-   [ ] Implement Row-Level Security policies
-   [ ] Create database indexes for performance
-   [ ] Write database seed data for testing

**Deliverable**: Working development environment with database schema deployed

---

### Phase 2: Core Authentication Logic

**Sprint 2.1: User Registration & Basic Auth**

-   [ ] Implement user registration endpoint
-   [ ] Hash passwords with bcrypt (12 rounds)
-   [ ] Implement email validation logic
-   [ ] Create email verification token system
-   [ ] Implement basic login endpoint
-   [ ] JWT generation logic (access + refresh tokens)
-   [ ] Store sessions in Redis
-   [ ] Unit tests for auth logic (80% coverage)

**Sprint 2.2: Token Management**

-   [ ] Implement refresh token rotation
-   [ ] Create token blacklist mechanism
-   [ ] Implement logout endpoint (single device)
-   [ ] Implement logout all devices endpoint
-   [ ] Add device tracking functionality
-   [ ] Create token revocation logic
-   [ ] Write integration tests for token flows

**Sprint 2.3: Password Management**

-   [ ] Implement forgot password endpoint
-   [ ] Create password reset token system
-   [ ] Implement reset password endpoint
-   [ ] Add password strength validation
-   [ ] Implement password history (prevent reuse)
-   [ ] Add account lockout after failed attempts
-   [ ] Create password change endpoint
-   [ ] Add password expiry warnings

**Deliverable**: Complete authentication flow with JWT-based session management

---

### Phase 3: Multi-Tenancy & Project Management

**Sprint 3.1: Project Isolation**

-   [ ] Implement API key generation system
-   [ ] Create API key validation middleware
-   [ ] Build project context injection system
-   [ ] Add project_id to all database queries
-   [ ] Implement tenant isolation tests
-   [ ] Create project CRUD endpoints (admin)
-   [ ] Add project status management
-   [ ] Build project settings management

**Sprint 3.2: Kong API Gateway Integration**

-   [ ] Deploy Kong in Kubernetes cluster
-   [ ] Configure Kong services and routes
-   [ ] Implement API key authentication plugin
-   [ ] Set up rate limiting per project
-   [ ] Configure request/response transformation
-   [ ] Set up Kong logging to ELK
-   [ ] Create Kong backup/restore scripts
-   [ ] Document Kong configuration

**Sprint 3.3: Security Hardening**

-   [ ] Implement CORS configuration
-   [ ] Add helmet.js security headers
-   [ ] Set up SQL injection prevention
-   [ ] Implement XSS protection
-   [ ] Add CSRF token validation
-   [ ] Configure rate limiting at app level
-   [ ] Implement IP whitelist/blacklist
-   [ ] Add brute force protection
-   [ ] Security audit and penetration testing

**Deliverable**: Secure multi-tenant system with complete project isolation

---

### Phase 4: RBAC & Permissions

**Sprint 4.1: Role Management**

-   [ ] Implement role CRUD endpoints
-   [ ] Create role assignment logic
-   [ ] Build role hierarchy system
-   [ ] Add role inheritance support
-   [ ] Implement system roles (super_admin, admin)
-   [ ] Create role permissions editor
-   [ ] Add role expiry functionality
-   [ ] Write RBAC unit tests

**Sprint 4.2: Permission System**

-   [ ] Define permission schema (resource:action)
-   [ ] Implement permission checking middleware
-   [ ] Create permission decorators (@RequirePermission)
-   [ ] Build permission inheritance logic
-   [ ] Add dynamic permission evaluation
-   [ ] Implement permission caching
-   [ ] Create permission audit trail
-   [ ] Document permission naming conventions

**Sprint 4.3: Authorization Guards**

-   [ ] Build JWT authentication guard
-   [ ] Implement role-based guard
-   [ ] Create permission-based guard
-   [ ] Add resource ownership guard
-   [ ] Implement custom authorization logic
-   [ ] Create guard composition system
-   [ ] Add authorization error messages
-   [ ] Write authorization integration tests

**Deliverable**: Complete RBAC system with fine-grained permissions

---

### Phase 5: OAuth & Social Login

**Sprint 5.1: OAuth Infrastructure**

-   [ ] Implement OAuth2 flow handlers
-   [ ] Create provider configuration system
-   [ ] Build OAuth callback endpoints
-   [ ] Implement state parameter validation
-   [ ] Add PKCE support for mobile apps
-   [ ] Create OAuth connection storage
-   [ ] Implement account linking logic
-   [ ] Add OAuth error handling

**Sprint 5.2: Provider Integration**

-   [ ] Integrate Google OAuth
-   [ ] Integrate GitHub OAuth
-   [ ] Integrate Facebook OAuth
-   [ ] Integrate Microsoft OAuth
-   [ ] Integrate Apple Sign In
-   [ ] Create provider abstraction layer
-   [ ] Add provider-specific data mapping
-   [ ] Test all OAuth flows

**Sprint 5.3: Account Management**

-   [ ] Implement account linking UI flows
-   [ ] Create account merging logic
-   [ ] Add OAuth token refresh
-   [ ] Implement disconnect OAuth account
-   [ ] Build OAuth profile sync
-   [ ] Add conflict resolution (email exists)
-   [ ] Document OAuth setup for projects

**Deliverable**: Full OAuth/SSO support for multiple providers

---

### Phase 6: Async Processing & Workers

**Sprint 6.1: RabbitMQ Setup**

-   [ ] Design exchange and queue topology
-   [ ] Implement message publisher service
-   [ ] Create base worker class
-   [ ] Add message serialization/deserialization
-   [ ] Implement dead letter queue handling
-   [ ] Add message acknowledgment logic
-   [ ] Create retry mechanism
-   [ ] Set up RabbitMQ monitoring

**Sprint 6.2: Worker Implementation**

-   [ ] Build email worker service
-   [ ] Create audit log worker
-   [ ] Implement webhook notification worker
-   [ ] Add password reset email worker
-   [ ] Create verification email worker
-   [ ] Build login notification worker
-   [ ] Implement worker health checks
-   [ ] Add worker scaling configuration

**Sprint 6.3: Email Integration**

-   [ ] Integrate SendGrid/AWS SES
-   [ ] Create email template system
-   [ ] Implement template rendering
-   [ ] Add email tracking (opens, clicks)
-   [ ] Create unsubscribe mechanism
-   [ ] Build email preference management
-   [ ] Add email sending rate limiting
-   [ ] Test email delivery

**Deliverable**: Async processing system with email capabilities

---

### Phase 7: Monitoring & Observability

**Sprint 7.1: Metrics & Monitoring**

-   [ ] Deploy Prometheus server
-   [ ] Configure Prometheus exporters
-   [ ] Create custom metrics (login rate, errors)
-   [ ] Build Grafana dashboards
-   [ ] Add alerting rules
-   [ ] Set up PagerDuty/Slack integration
-   [ ] Create SLO/SLI metrics
-   [ ] Document monitoring runbook

**Sprint 7.2: Logging & Tracing**

-   [ ] Deploy ELK stack
-   [ ] Configure Logstash pipelines
-   [ ] Create Kibana dashboards
-   [ ] Implement structured logging
-   [ ] Add correlation IDs
-   [ ] Deploy Jaeger for tracing
-   [ ] Instrument code with OpenTelemetry
-   [ ] Create log retention policies

**Sprint 7.3: Performance Monitoring**

-   [ ] Set up APM (Application Performance Monitoring)
-   [ ] Add database query monitoring
-   [ ] Implement slow query alerts
-   [ ] Create performance benchmarks
-   [ ] Add memory leak detection
-   [ ] Set up error tracking (Sentry)
-   [ ] Build performance dashboard
-   [ ] Create performance optimization plan

**Deliverable**: Complete observability stack with alerting

---

### Phase 8: Testing & Quality Assurance

**Sprint 8.1: Automated Testing**

-   [ ] Achieve 80%+ unit test coverage
-   [ ] Write integration tests for all flows
-   [ ] Create end-to-end test suite (Cypress)
-   [ ] Add load testing (k6/JMeter)
-   [ ] Implement security scanning (OWASP ZAP)
-   [ ] Create test data factories
-   [ ] Set up test CI pipeline
-   [ ] Document testing strategy

**Sprint 8.2: Performance Testing**

-   [ ] Run load tests (1000+ concurrent users)
-   [ ] Identify bottlenecks
-   [ ] Optimize database queries
-   [ ] Tune Redis configuration
-   [ ] Optimize API response times
-   [ ] Test auto-scaling behavior
-   [ ] Create performance test reports
-   [ ] Document performance baselines

**Sprint 8.3: Security Testing**

-   [ ] Conduct security audit
-   [ ] Perform penetration testing
-   [ ] Fix identified vulnerabilities
-   [ ] Implement security best practices
-   [ ] Create security checklist
-   [ ] Document security protocols
-   [ ] Set up vulnerability scanning
-   [ ] Create incident response plan

**Deliverable**: Production-ready service with comprehensive testing

---

### Phase 9: Documentation & SDK

**Sprint 9.1: API Documentation**

-   [ ] Complete OpenAPI/Swagger docs
-   [ ] Write API integration guide
-   [ ] Create authentication guide
-   [ ] Document error codes
-   [ ] Add code examples (cURL, JavaScript, Python)
-   [ ] Create postman collection
-   [ ] Build interactive API playground
-   [ ] Create video tutorials

**Sprint 9.2: SDK Development**

-   [ ] Build JavaScript/TypeScript SDK
-   [ ] Create Python SDK
-   [ ] Develop PHP SDK
-   [ ] Add SDK documentation
-   [ ] Publish SDKs to package managers
-   [ ] Create SDK example projects
-   [ ] Write SDK migration guides
-   [ ] Add SDK versioning strategy

**Sprint 9.3: Developer Portal**

-   [ ] Build developer documentation site
-   [ ] Create getting started guide
-   [ ] Add use case examples
-   [ ] Build changelog system
-   [ ] Create status page
-   [ ] Add community forum/support
-   [ ] Build API key management UI
-   [ ] Create developer sandbox

**Deliverable**: Complete documentation and client SDKs

---

### Phase 10: Production Deployment

**Sprint 10.1: Infrastructure Setup**

-   [ ] Provision production Kubernetes cluster
-   [ ] Set up database replication
-   [ ] Configure Redis cluster
-   [ ] Deploy RabbitMQ cluster
-   [ ] Set up load balancers
-   [ ] Configure CDN (CloudFlare)
-   [ ] Set up backup systems
-   [ ] Create disaster recovery plan

**Sprint 10.2: Deployment Pipeline**

-   [ ] Configure blue-green deployment
-   [ ] Set up canary releases
-   [ ] Create rollback procedures
-   [ ] Implement database migrations strategy
-   [ ] Set up secrets management (Vault)
-   [ ] Configure auto-scaling rules
-   [ ] Create deployment checklist
-   [ ] Document deployment process

**Sprint 10.3: Go-Live Preparation**

-   [ ] Migrate first project (pilot)
-   [ ] Monitor for issues
-   [ ] Gather feedback
-   [ ] Fix production bugs
-   [ ] Optimize based on real traffic
-   [ ] Create operational runbooks
-   [ ] Train operations team
-   [ ] Plan gradual rollout to all projects

**Deliverable**: Production deployment with first client integrated

---

### Phase 11: Client Migration & Support

**Sprint 11.1: Migration Tools**

-   [ ] Build user data migration scripts
-   [ ] Create role mapping tools
-   [ ] Develop API compatibility layer
-   [ ] Build migration validation tools
-   [ ] Create rollback procedures
-   [ ] Document migration process
-   [ ] Create migration checklist
-   [ ] Set up migration support channel

**Sprint 11.2: Client Onboarding**

-   [ ] Migrate E-commerce App
-   [ ] Migrate Office Management System
-   [ ] Migrate Delivery Management System
-   [ ] Migrate Courier App
-   [ ] Monitor each migration
-   [ ] Gather client feedback
-   [ ] Fix integration issues
-   [ ] Optimize based on usage patterns

**Sprint 11.3: Post-Launch Support**

-   [ ] Set up 24/7 support rotation
-   [ ] Create support ticket system
-   [ ] Build internal knowledge base
-   [ ] Conduct post-mortems
-   [ ] Implement quick wins
-   [ ] Plan feature enhancements
-   [ ] Create roadmap for next quarter
-   [ ] Celebrate launch!

**Deliverable**: All existing projects migrated and running smoothly

---

## Appendix A: Technology Justification Deep Dive

### Why PostgreSQL?

**Strengths:**

-   ACID compliance ensures data consistency (critical for auth)
-   JSONB support provides NoSQL flexibility within SQL structure
-   Advanced indexing (B-tree, Hash, GiST, GIN) for complex queries
-   Row-Level Security for defense-in-depth multi-tenancy
-   Mature replication (streaming, logical) for HA
-   Strong community and enterprise support

**Use Case Fit:**
Auth data is inherently relational (users belong to projects, have roles, which grant permissions). Foreign keys prevent orphaned records. Transactions ensure atomicity when assigning roles.

**Scalability Path:**

-   Vertical: Scale to 1TB+ on single server
-   Horizontal: Read replicas for geographic distribution
-   Partitioning: Partition audit logs by date for archival

### Why Redis for Sessions?

**Strengths:**

-   Sub-millisecond latency (avg 0.2ms read)
-   Built-in TTL for automatic session expiry
-   Atomic operations prevent race conditions
-   Persistence options (RDB + AOF) prevent data loss
-   Pub/Sub for real-time session invalidation

**Alternative Considered:**

-   **JWT-only (stateless)**: Cannot invalidate tokens before expiry. Security risk for logout/password change.
-   **Database sessions**: 50-100ms latency vs 0.2ms. Doesn't scale for high concurrency.

**Decision:** Redis provides best balance of speed, reliability, and features for session management.

### Why RabbitMQ over Kafka?

**RabbitMQ Strengths:**

-   Message acknowledgments (at-least-once delivery)
-   Flexible routing (topic, fanout, headers exchanges)
-   Lower operational complexity
-   Better for task queues vs event logs
-   Priority queues for urgent tasks
-   TTL and dead letter queues built-in

**Kafka Strengths:**

-   Event streaming and replay
-   Higher throughput for large messages
-   Long-term message retention
-   Distributed commit log

**Decision:** Our use cases (send email, log audit) are task-based, not event streaming. RabbitMQ is simpler to operate and has better acknowledgment semantics for ensuring tasks complete.

### Why Kong API Gateway?

**Kong Strengths:**

-   High performance (10,000+ req/s per node)
-   Extensive plugin ecosystem
-   Declarative configuration (infrastructure as code)
-   Multi-protocol support (HTTP, gRPC, WebSocket)
-   Enterprise features available if needed

**Alternatives Considered:**

-   **AWS API Gateway**: Vendor lock-in, cold start issues
-   **NGINX alone**: Requires custom Lua scripting for features
-   **Traefik**: Great for Kubernetes, but less mature plugin ecosystem

**Decision:** Kong provides production-grade features out of box with minimal configuration.

---

## Appendix B: Security Best Practices

### Password Security

-   **Hashing**: bcrypt with cost factor 12 (not MD5, SHA1, or plain text)
-   **Minimum Requirements**: 8 characters, mix of upper/lower/numbers/symbols
-   **Breach Detection**: Check against HaveIBeenPwned API
-   **History**: Store hash of last 5 passwords, prevent reuse
-   **Expiry**: Optional 90-day expiry for high-security projects

### Token Security

-   **Access Token**: Short-lived (15 min), JWT, contains minimal claims
-   **Refresh Token**: Long-lived (30 days), opaque, stored in database
-   **Rotation**: Refresh tokens rotate on each use
-   **Binding**: Tokens bound to device fingerprint (optional)
-   **Revocation**: Blacklist mechanism for emergency invalidation

### API Key Security

-   **Generation**: Cryptographically secure random (32 bytes)
-   **Storage**: Hash API secret with bcrypt, store hash only
-   **Transmission**: HTTPS only, never in URL parameters
-   **Rotation**: Support key rotation without downtime
-   **Scoping**: Limit keys to specific endpoints (future enhancement)

### Network Security

-   **TLS 1.3**: Enforce minimum TLS version
-   **Certificate Pinning**: For mobile apps
-   **HSTS**: Strict-Transport-Security header
-   **CSP**: Content-Security-Policy header
-   **CORS**: Strict origin validation

### Application Security

-   **Input Validation**: All inputs validated with Joi schemas
-   **SQL Injection**: Parameterized queries only (no string concatenation)
-   **XSS Prevention**: Output encoding, CSP headers
-   **CSRF**: Token-based protection for state-changing operations
-   **Rate Limiting**: Per-IP, per-user, per-project limits

---

## Appendix C: Scalability Considerations

### Current Capacity (Single Region)

| Component        | Capacity                     | Scaling Strategy                   |
| ---------------- | ---------------------------- | ---------------------------------- |
| **API Gateway**  | 10,000 req/s                 | Horizontal (add nodes)             |
| **Auth Service** | 5,000 req/s per pod          | Horizontal (K8s HPA)               |
| **PostgreSQL**   | 20,000 read/s, 5,000 write/s | Read replicas + connection pooling |
| **Redis**        | 100,000 ops/s                | Cluster mode (6 nodes)             |
| **RabbitMQ**     | 50,000 msg/s                 | Cluster (3 nodes)                  |

### Horizontal Scaling Triggers

**Auth Service Pods:**

-   Scale out: CPU > 70% or Memory > 80%
-   Scale in: CPU < 30% and Memory < 50%
-   Min replicas: 3, Max replicas: 20

**Database:**

-   Read replicas: Add when read latency > 50ms p99
-   Write scaling: Partition by project_id (future)
-   Connection pool: PgBouncer with 1000 connections

### Geographic Distribution

**Multi-Region Strategy:**

1. Deploy auth service in 3 regions (US, EU, APAC)
2. PostgreSQL: Primary in US, async replicas in EU/APAC
3. Redis: Per-region clusters for low latency
4. Global load balancer routes to nearest region

### Caching Strategy

**L1 Cache (Application Memory):**

-   Permission definitions: 1 hour TTL
-   Project settings: 15 min TTL

**L2 Cache (Redis):**

-   User roles: 5 min TTL
-   Session data: Until token expiry
-   Rate limit counters: 1 min TTL

---

## Conclusion

This Global Auth Service architecture provides:

**Scalability**: Handles 10+ projects today, 100+ projects tomorrow  
 **Security**: Defense-in-depth with encryption, RBAC, audit trails  
 **Reliability**: 99.9% uptime with auto-healing and failover  
 **Developer Experience**: Clean APIs, comprehensive docs, client SDKs  
 **Observability**: Full visibility into system health and performance

---

---

# Bonus Challenge

# Dynamic Tax & Invoicing Engine - Complete Design

## 1. The Logic Flow (Algorithm)

### Pseudocode for Tax Calculation

```
FUNCTION calculateTax(transaction):
    // Input validation
    IF transaction is NULL OR missing required fields:
        THROW ValidationError

    // Extract transaction details
    sellerState = transaction.seller.state
    buyerState = transaction.buyer.state
    itemType = transaction.item.type  // 'PRODUCT' or 'SERVICE'
    itemCategory = transaction.item.category
    baseAmount = transaction.amount

    // Step 1: Determine if transaction is intra-state or inter-state
    isIntraState = (sellerState == buyerState)

    // Step 2: Get applicable tax rate
    IF itemType == 'SERVICE':
        taxRate = getTaxRateFromMaster('SERVICE', itemCategory, transaction.date)
        // Default 18% for most services
    ELSE IF itemType == 'PRODUCT':
        taxRate = getTaxRateFromMaster('PRODUCT', itemCategory, transaction.date)
        // Could be 5%, 12%, 18%, or 28%
    ELSE:
        THROW InvalidItemTypeError

    // Step 3: Calculate tax components based on location
    IF isIntraState:
        cgstRate = taxRate / 2
        sgstRate = taxRate / 2
        igstRate = 0

        cgstAmount = (baseAmount * cgstRate) / 100
        sgstAmount = (baseAmount * sgstRate) / 100
        igstAmount = 0

        taxBreakdown = {
            type: 'INTRA_STATE',
            cgst: { rate: cgstRate, amount: cgstAmount },
            sgst: { rate: sgstRate, amount: sgstAmount },
            igst: { rate: 0, amount: 0 }
        }
    ELSE:
        cgstRate = 0
        sgstRate = 0
        igstRate = taxRate

        cgstAmount = 0
        sgstAmount = 0
        igstAmount = (baseAmount * igstRate) / 100

        taxBreakdown = {
            type: 'INTER_STATE',
            cgst: { rate: 0, amount: 0 },
            sgst: { rate: 0, amount: 0 },
            igst: { rate: igstRate, amount: igstAmount }
        }

    // Step 4: Calculate totals
    totalTaxAmount = cgstAmount + sgstAmount + igstAmount
    totalAmount = baseAmount + totalTaxAmount

    // Step 5: Return complete tax calculation
    RETURN {
        baseAmount: baseAmount,
        taxBreakdown: taxBreakdown,
        totalTaxAmount: totalTaxAmount,
        totalAmount: totalAmount,
        taxMasterId: taxRate.masterId,  // Reference to tax rule used
        calculatedAt: currentTimestamp
    }
END FUNCTION

FUNCTION getTaxRateFromMaster(itemType, category, effectiveDate):
    // Query Tax_Master table for applicable rate
    query = "
        SELECT id, tax_rate, cgst_rate, sgst_rate, igst_rate
        FROM Tax_Master
        WHERE item_type = :itemType
        AND category = :category
        AND effective_from <= :effectiveDate
        AND (effective_to IS NULL OR effective_to >= :effectiveDate)
        AND is_active = true
        ORDER BY effective_from DESC
        LIMIT 1
    "

    result = executeQuery(query, {itemType, category, effectiveDate})

    IF result is empty:
        // Fallback to default rates
        RETURN getDefaultTaxRate(itemType)

    RETURN result
END FUNCTION
```

### Flowchart Description

## ![alt text](/images/flowchart.drawio.png)

## 2. Database Design for Invoices

### Schema Design

![alt text](images/invoices_db_design.png)

```sql
-- =============================================
-- Tax Master Table
-- Stores all tax rates with validity periods
-- =============================================
CREATE TABLE Tax_Master (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    item_type ENUM('PRODUCT', 'SERVICE') NOT NULL,
    category VARCHAR(100) NOT NULL,
    hsn_sac_code VARCHAR(20),  -- HSN for products, SAC for services

    -- Tax rates (stored as percentages)
    tax_rate DECIMAL(5,2) NOT NULL,  -- Total tax rate (e.g., 18.00)
    cgst_rate DECIMAL(5,2),           -- Half of tax_rate for intra-state
    sgst_rate DECIMAL(5,2),           -- Half of tax_rate for intra-state
    igst_rate DECIMAL(5,2),           -- Full rate for inter-state

    -- Validity period
    effective_from DATE NOT NULL,
    effective_to DATE,

    -- Metadata
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_item_type_category (item_type, category),
    INDEX idx_effective_dates (effective_from, effective_to),
    INDEX idx_hsn_sac (hsn_sac_code)
);

-- =============================================
-- Invoice Table
-- Master invoice record
-- =============================================
CREATE TABLE Invoice (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    invoice_date DATETIME NOT NULL,

    -- Transaction type
    transaction_type ENUM('PRODUCT_SALE', 'SERVICE_SALE') NOT NULL,
    platform_type ENUM('SHOPCARDD', 'CLEANING_SERVICE', 'HOTEL', 'RENTAL') NOT NULL,

    -- Seller information
    seller_id BIGINT NOT NULL,
    seller_name VARCHAR(255) NOT NULL,
    seller_gstin VARCHAR(15),
    seller_address TEXT,
    seller_state VARCHAR(100) NOT NULL,
    seller_state_code VARCHAR(2) NOT NULL,

    -- Buyer information
    buyer_id BIGINT NOT NULL,
    buyer_name VARCHAR(255) NOT NULL,
    buyer_gstin VARCHAR(15),
    buyer_address TEXT,
    buyer_state VARCHAR(100) NOT NULL,
    buyer_state_code VARCHAR(2) NOT NULL,

    -- Transaction classification
    is_intra_state BOOLEAN NOT NULL,  -- TRUE if same state, FALSE if different

    -- Amounts (stored in smallest currency unit, e.g., paise)
    subtotal_amount BIGINT NOT NULL,      -- Sum of all items before tax
    total_cgst_amount BIGINT DEFAULT 0,   -- Total CGST
    total_sgst_amount BIGINT DEFAULT 0,   -- Total SGST
    total_igst_amount BIGINT DEFAULT 0,   -- Total IGST
    total_tax_amount BIGINT NOT NULL,     -- Sum of all taxes
    discount_amount BIGINT DEFAULT 0,
    grand_total BIGINT NOT NULL,          -- Final amount

    -- Payment information
    payment_status ENUM('PENDING', 'PAID', 'PARTIALLY_PAID', 'REFUNDED') DEFAULT 'PENDING',
    payment_method VARCHAR(50),

    -- Metadata
    notes TEXT,
    status ENUM('DRAFT', 'FINALIZED', 'CANCELLED') DEFAULT 'DRAFT',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    finalized_at TIMESTAMP,

    INDEX idx_invoice_number (invoice_number),
    INDEX idx_seller (seller_id),
    INDEX idx_buyer (buyer_id),
    INDEX idx_invoice_date (invoice_date),
    INDEX idx_status (status),

    FOREIGN KEY (seller_id) REFERENCES Users(id),
    FOREIGN KEY (buyer_id) REFERENCES Users(id)
);

-- =============================================
-- Invoice Items Table
-- Individual line items in an invoice
-- =============================================
CREATE TABLE Invoice_Items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_id BIGINT NOT NULL,

    -- Item details
    item_type ENUM('PRODUCT', 'SERVICE') NOT NULL,
    item_id BIGINT NOT NULL,  -- Reference to Product or Service table
    item_name VARCHAR(255) NOT NULL,
    item_description TEXT,
    hsn_sac_code VARCHAR(20),

    -- Quantity and pricing
    quantity DECIMAL(10,3) NOT NULL,
    unit_price BIGINT NOT NULL,        -- Price per unit (in paise)
    line_total BIGINT NOT NULL,        -- quantity * unit_price

    -- Tax snapshot (preserves exact tax calculation at time of invoice)
    tax_master_id BIGINT NOT NULL,     -- Reference to Tax_Master used
    applicable_tax_rate DECIMAL(5,2) NOT NULL,  -- Snapshot of total rate

    -- Tax breakdown
    cgst_rate DECIMAL(5,2) DEFAULT 0,
    cgst_amount BIGINT DEFAULT 0,
    sgst_rate DECIMAL(5,2) DEFAULT 0,
    sgst_amount BIGINT DEFAULT 0,
    igst_rate DECIMAL(5,2) DEFAULT 0,
    igst_amount BIGINT DEFAULT 0,

    total_tax_amount BIGINT NOT NULL,
    line_total_with_tax BIGINT NOT NULL,

    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_invoice (invoice_id),
    INDEX idx_item_type_id (item_type, item_id),

    FOREIGN KEY (invoice_id) REFERENCES Invoice(id) ON DELETE CASCADE,
    FOREIGN KEY (tax_master_id) REFERENCES Tax_Master(id)
);

-- =============================================
-- Invoice Number Sequence Table
-- Ensures unique sequential invoice numbers
-- =============================================
CREATE TABLE Invoice_Number_Sequence (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    year INT NOT NULL,
    month INT NOT NULL,
    sequence_number INT NOT NULL,
    prefix VARCHAR(20) DEFAULT 'INV',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE KEY unique_year_month_seq (year, month, sequence_number),
    INDEX idx_year_month (year, month)
);

-- =============================================
-- Tax Audit Trail
-- Tracks all tax calculations for compliance
-- =============================================
CREATE TABLE Tax_Audit_Trail (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_id BIGINT NOT NULL,
    invoice_item_id BIGINT,

    -- Tax calculation snapshot
    calculation_timestamp TIMESTAMP NOT NULL,
    tax_master_id BIGINT NOT NULL,
    tax_rule_description TEXT,

    -- Input parameters
    base_amount BIGINT NOT NULL,
    seller_state VARCHAR(100),
    buyer_state VARCHAR(100),
    is_intra_state BOOLEAN,

    -- Calculated values
    tax_breakdown JSON,  -- Complete breakdown as JSON

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_invoice (invoice_id),
    FOREIGN KEY (invoice_id) REFERENCES Invoice(id) ON DELETE CASCADE,
    FOREIGN KEY (tax_master_id) REFERENCES Tax_Master(id)
);
```

### Key Design Principles

1. **Historical Tax Rate Preservation**: Each `Invoice_Items` record stores a snapshot of the tax rates (`applicable_tax_rate`, `cgst_rate`, `sgst_rate`, `igst_rate`) and references the `tax_master_id` that was active at the time of invoice creation.

2. **Immutability**: Once an invoice is finalized, its tax amounts never change, even if tax rules are updated in `Tax_Master`.

3. **Temporal Validity**: `Tax_Master` uses `effective_from` and `effective_to` dates to manage tax rate changes over time.

4. **Audit Trail**: Separate `Tax_Audit_Trail` table maintains complete history of tax calculations for compliance and debugging.

---

## 3. Invoice Generation Strategy

### Algorithm for Unique Sequential Invoice Numbers

```
FUNCTION generateInvoiceNumber():
    maxRetries = 3
    retryCount = 0

    WHILE retryCount < maxRetries:
        TRY:
            // Start database transaction with row-level locking
            BEGIN TRANSACTION WITH ISOLATION LEVEL SERIALIZABLE

            // Get current year and month
            currentYear = getCurrentYear()  // e.g., 2025
            currentMonth = getCurrentMonth()  // e.g., 1 for January

            // Lock and get next sequence number
            query = "
                SELECT sequence_number
                FROM Invoice_Number_Sequence
                WHERE year = :year AND month = :month
                ORDER BY sequence_number DESC
                LIMIT 1
                FOR UPDATE  -- Row-level lock
            "

            result = executeQuery(query, {year: currentYear, month: currentMonth})

            IF result is empty:
                // First invoice of this month
                nextSequence = 1
            ELSE:
                nextSequence = result.sequence_number + 1

            // Insert new sequence record
            INSERT INTO Invoice_Number_Sequence
                (year, month, sequence_number, prefix)
            VALUES
                (:year, :month, :nextSequence, 'INV')

            // Format invoice number: INV-YYYY-MM-XXXX
            invoiceNumber = formatInvoiceNumber(currentYear, currentMonth, nextSequence)
            // Example: INV-2025-01-0001

            COMMIT TRANSACTION

            RETURN invoiceNumber

        CATCH DatabaseLockException:
            ROLLBACK TRANSACTION
            retryCount++

            IF retryCount < maxRetries:
                // Exponential backoff
                sleepMilliseconds = 100 * (2 ^ retryCount)
                SLEEP(sleepMilliseconds)
            ELSE:
                THROW InvoiceGenerationError("Failed to generate unique invoice number after retries")

        CATCH Exception as e:
            ROLLBACK TRANSACTION
            THROW e

END FUNCTION

FUNCTION formatInvoiceNumber(year, month, sequence):
    // Pad sequence with leading zeros (4 digits)
    paddedSequence = padLeft(sequence, 4, '0')
    paddedMonth = padLeft(month, 2, '0')

    RETURN "INV-" + year + "-" + paddedMonth + "-" + paddedSequence
    // Examples:
    // INV-2025-01-0001
    // INV-2025-01-0002
    // INV-2025-12-9999
END FUNCTION
```

### High-Load Handling Strategies

#### 1. Database-Level Strategies

```sql
-- Use optimistic locking with version control
ALTER TABLE Invoice ADD COLUMN version INT DEFAULT 1;

-- Use PostgreSQL sequences (if using PostgreSQL)
CREATE SEQUENCE invoice_seq_2025_01 START 1;

-- Get next value atomically
SELECT nextval('invoice_seq_2025_01');
```

#### 2. Application-Level Strategies

```
STRATEGY: Distributed Invoice Number Generation

// Use Redis for distributed locking
FUNCTION generateInvoiceNumberDistributed():
    lockKey = "invoice_lock:" + getCurrentYear() + ":" + getCurrentMonth()
    lockTimeout = 5000  // 5 seconds

    // Acquire distributed lock
    lockAcquired = redisClient.setNX(lockKey, serverInstanceId, lockTimeout)

    IF NOT lockAcquired:
        // Wait and retry
        RETURN retryWithBackoff()

    TRY:
        // Generate invoice number safely
        invoiceNumber = generateInvoiceNumberFromDB()

        RETURN invoiceNumber
    FINALLY:
        // Release lock
        redisClient.delete(lockKey)
END FUNCTION
```

#### 3. Pre-Generation Pool Strategy

```
STRATEGY: Invoice Number Pool (For Very High Load)

// Background job pre-generates invoice numbers
FUNCTION preallocateInvoiceNumbers():
    poolSize = 100
    currentPool = getAvailablePoolSize()

    IF currentPool < 20:  // Low threshold
        FOR i = 1 TO poolSize:
            invoiceNumber = generateAndReserveInvoiceNumber()

            INSERT INTO Invoice_Number_Pool
                (invoice_number, status, reserved_at)
            VALUES
                (invoiceNumber, 'AVAILABLE', NOW())
        END FOR
END FUNCTION

// When creating invoice, pick from pool
FUNCTION getInvoiceNumberFromPool():
    BEGIN TRANSACTION

    query = "
        SELECT invoice_number
        FROM Invoice_Number_Pool
        WHERE status = 'AVAILABLE'
        LIMIT 1
        FOR UPDATE SKIP LOCKED  -- Skip locked rows
    "

    result = executeQuery(query)

    IF result is empty:
        // Fallback to direct generation
        RETURN generateInvoiceNumber()

    UPDATE Invoice_Number_Pool
    SET status = 'USED', used_at = NOW()
    WHERE invoice_number = result.invoice_number

    COMMIT TRANSACTION

    RETURN result.invoice_number
END FUNCTION
```

### Invoice Number Format Options

```
Format Options:

1. Year-Month-Sequence:
   INV-2025-01-0001
   INV-2025-01-0002

2. Fiscal Year Based:
   INV-FY2425-0001  (April 2024 to March 2025)

3. Seller-Specific:
   INV-S1234-2025-0001  (Seller ID included)

4. Platform-Specific:
   SHOP-2025-0001  (ShopCardd)
   SRV-2025-0001   (Services)

5. Continuous Sequence:
   INV-0000000001
   INV-0000000002
   (Never resets, but can grow very large)
```

### Complete Invoice Creation Flow

```
FUNCTION createInvoice(transactionData):
    // Step 1: Validate input
    validateTransactionData(transactionData)

    // Step 2: Calculate taxes for all items
    taxCalculations = []
    FOR EACH item IN transactionData.items:
        taxCalc = calculateTax({
            seller: transactionData.seller,
            buyer: transactionData.buyer,
            item: item,
            amount: item.amount
        })
        taxCalculations.push(taxCalc)
    END FOR

    // Step 3: Generate unique invoice number
    invoiceNumber = generateInvoiceNumber()

    // Step 4: Create invoice record
    BEGIN TRANSACTION

    invoice = INSERT INTO Invoice (
        invoice_number,
        invoice_date,
        seller_id, buyer_id,
        seller_state, buyer_state,
        is_intra_state,
        subtotal_amount,
        total_tax_amount,
        grand_total,
        status
    ) VALUES (...)

    // Step 5: Create invoice items with tax snapshots
    FOR EACH (item, taxCalc) IN zip(transactionData.items, taxCalculations):
        INSERT INTO Invoice_Items (
            invoice_id,
            item_type, item_name,
            quantity, unit_price,
            tax_master_id,
            applicable_tax_rate,
            cgst_rate, cgst_amount,
            sgst_rate, sgst_amount,
            igst_rate, igst_amount,
            total_tax_amount
        ) VALUES (...)
    END FOR

    // Step 6: Create audit trail
    INSERT INTO Tax_Audit_Trail (
        invoice_id,
        tax_master_id,
        calculation_timestamp,
        tax_breakdown
    ) VALUES (...)

    COMMIT TRANSACTION

    RETURN invoice
END FUNCTION
```

---

## Summary

This design provides:

**Flexible Tax Calculation**: Handles both intra-state (CGST+SGST) and inter-state (IGST) scenarios  
**Historical Accuracy**: Tax rates are frozen at invoice creation time  
**Scalability**: Multiple strategies for high-load invoice number generation  
**Audit Compliance**: Complete trail of tax calculations  
**Future-Proof**: Tax rate changes don't affect old invoices  
**Uniqueness Guarantee**: No duplicate invoice numbers even under concurrent load

---

## Additional Considerations

### 1. Tax Rate Management

```sql
-- Example: Insert tax rates for different product categories
INSERT INTO Tax_Master (item_type, category, hsn_sac_code, tax_rate, cgst_rate, sgst_rate, igst_rate, effective_from, description)
VALUES
    ('PRODUCT', 'Electronics', '8517', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Mobile phones and accessories'),
    ('PRODUCT', 'Clothing', '6201', 12.00, 6.00, 6.00, 12.00, '2024-01-01', 'Men''s apparel'),
    ('PRODUCT', 'Food Items', '1905', 5.00, 2.50, 2.50, 5.00, '2024-01-01', 'Biscuits and bakery products'),
    ('SERVICE', 'Cleaning', '998811', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Cleaning services'),
    ('SERVICE', 'Hotel', '996311', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Hotel accommodation');
```

### 2. Error Handling

```
FUNCTION handleTaxCalculationError(error, transaction):
    // Log error with full context
    logError({
        errorType: error.type,
        errorMessage: error.message,
        transaction: transaction,
        timestamp: NOW()
    })

    // Notify administrators for critical errors
    IF error.isCritical:
        sendAlert(administrators, error)

    // Return user-friendly error
    RETURN {
        success: false,
        error: "Unable to calculate tax. Please contact support.",
        errorCode: error.code
    }
END FUNCTION
```

### 3. Performance Optimization

```sql
-- Add composite indexes for common queries
CREATE INDEX idx_invoice_seller_date ON Invoice(seller_id, invoice_date DESC);
CREATE INDEX idx_invoice_buyer_date ON Invoice(buyer_id, invoice_date DESC);
CREATE INDEX idx_invoice_status_date ON Invoice(status, invoice_date DESC);

-- Partition large tables by date
ALTER TABLE Invoice
PARTITION BY RANGE (YEAR(invoice_date)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

### 4. Compliance and Reporting

```sql
-- GST Report Query Example
SELECT
    DATE_FORMAT(invoice_date, '%Y-%m') as month,
    is_intra_state,
    SUM(subtotal_amount) as total_taxable_value,
    SUM(total_cgst_amount) as total_cgst,
    SUM(total_sgst_amount) as total_sgst,
    SUM(total_igst_amount) as total_igst,
    COUNT(*) as invoice_count
FROM Invoice
WHERE status = 'FINALIZED'
    AND invoice_date BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY DATE_FORMAT(invoice_date, '%Y-%m'), is_intra_state
ORDER BY month, is_intra_state;
```

---
