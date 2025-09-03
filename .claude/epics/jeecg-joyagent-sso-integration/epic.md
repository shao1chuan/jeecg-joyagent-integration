---
name: jeecg-joyagent-sso-integration
status: backlog
created: 2025-09-03T04:40:07Z
progress: 0%
prd: .claude/prds/jeecg-joyagent-sso-integration.md
github: [Will be updated when synced to GitHub]
---

# Epic: JeecgBoot-JoyAgent SSO Integration

## Overview

Implementation of unified authentication and authorization between JeecgBoot and JoyAgent-JDGenie using a microservices architecture. JeecgBoot serves as the centralized authentication provider issuing RS256 JWT tokens, while JoyAgent validates tokens and enforces RBAC with multi-tenant data isolation. Integration achieved through reverse proxy routing and shared JWT context.

## Architecture Decisions

**Authentication Strategy**
- JWT (RS256) tokens issued by JeecgBoot containing user context (user_id, tenant_id, dept_id, roles, permissions)
- JoyAgent validates tokens using cached public keys from JeecgBoot
- Token lifecycle: 2h access tokens, 24-72h refresh tokens, blacklist for forced logout

**Frontend Integration Pattern**
- Reverse proxy approach using Nginx (/joyagent/* → JoyAgent UI)
- Same-domain deployment to eliminate CORS issues
- JeecgBoot menu system integration for seamless navigation
- Permission-driven UI component visibility

**Data Isolation Model**
- Three-tier isolation: tenant_id (multi-tenancy), dept_id (department), created_by (user-level)
- ORM interceptors for automatic tenant/department context injection
- Database schema augmentation with audit fields in all JoyAgent tables

**Security Architecture**
- RS256 key rotation every 30-90 days via /.well-known/jwks.json endpoint
- Redis-based token blacklisting for revocation
- Rate limiting: 1000 req/min per user, 10000 req/min per tenant
- TLS 1.3 for inter-service communication

## Technical Approach

### Frontend Components

**JeecgBoot Modifications**
- JWT token generation service with user context embedding
- Menu system routes for JoyAgent integration (/joyagent/*)
- Public key endpoint (/.well-known/jwks.json) for token validation
- Token refresh and blacklist management APIs

**JoyAgent Frontend Adaptations**
- Remove existing authentication flows (login/logout)
- Implement JWT token extraction from headers/cookies
- Permission-based route guards and component visibility
- User context display integration with JeecgBoot user info

**Nginx Configuration**
- Reverse proxy rules for path-based routing
- Header propagation (Authorization, X-Request-Id, user context)
- Static file serving optimization for both UIs

### Backend Services

**JeecgBoot Authentication Service**
- Enhanced /sys/login endpoint with JWT claims generation
- Public key rotation service with Redis caching
- Token blacklist management (Redis-based with TTL)
- User context API for cross-system data sharing

**JoyAgent Authorization Layer**
- JWT validation filter with public key verification
- Spring Security integration with method-level annotations
- Permission service mapping joy:* permissions to Spring authorities
- Multi-tenant data access interceptors

**Database Schema Updates**
```sql
-- JoyAgent tables augmentation
ALTER TABLE joy_agent ADD COLUMN tenant_id VARCHAR(64) NOT NULL;
ALTER TABLE joy_agent ADD COLUMN dept_id VARCHAR(64);
ALTER TABLE joy_agent ADD COLUMN created_by VARCHAR(64) NOT NULL;
ALTER TABLE joy_agent ADD COLUMN created_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE joy_agent ADD COLUMN updated_by VARCHAR(64);
ALTER TABLE joy_agent ADD COLUMN updated_time TIMESTAMP;

-- Indexes for performance
CREATE INDEX idx_joy_agent_tenant ON joy_agent(tenant_id);
CREATE INDEX idx_joy_agent_dept ON joy_agent(dept_id);
```

**API Security Annotations**
```java
@PreAuthorize("hasAuthority('joy:agent:create')")
@PostMapping("/api/agents")
public AgentVO createAgent(@RequestBody AgentCreateReq req) {
    // Automatic tenant_id injection via interceptor
}
```

### Infrastructure

**Deployment Architecture**
- Single domain with path-based routing (company.com/joyagent/*)
- JeecgBoot: 8080 (API), 3100 (UI)
- JoyAgent: 8080 (API, different port if needed), 3000 (UI)
- Redis cluster for session management and caching
- Load balancer with health checks

**Monitoring & Observability**
- Unified request tracing with X-Request-Id propagation
- Audit event correlation across systems
- Performance metrics: JWT validation latency, cache hit rates
- Security metrics: failed auth attempts, permission denials

**Key Management**
- RS256 private/public key pair generation
- Automated key rotation with zero-downtime deployment
- Public key distribution via JeecgBoot JWKS endpoint

## Implementation Strategy

**Phase-Based Development**
1. **M1 (Core Auth)**: JWT generation/validation, basic RBAC
2. **M2 (Frontend Integration)**: Reverse proxy, menu integration, data isolation
3. **M3 (Audit & Monitoring)**: Cross-system tracing, comprehensive logging
4. **M4 (Security Hardening)**: Key rotation, rate limiting, security testing

**Risk Mitigation**
- Graceful degradation when auth service unavailable
- Circuit breaker patterns for external dependencies
- Comprehensive integration testing with both systems
- Security review at each milestone

**Testing Approach**
- Unit tests for JWT validation and permission enforcement
- Integration tests for cross-system authentication flows
- Performance testing for JWT validation latency (<10ms)
- Security penetration testing for authentication bypass attempts

## Task Breakdown Preview

High-level task categories that will be created:
- [ ] **JWT Authentication Infrastructure**: Token generation, validation, and lifecycle management
- [ ] **RBAC & Permission System**: Permission model implementation and authorization annotations
- [ ] **Multi-Tenant Data Layer**: Database schema updates and data isolation interceptors
- [ ] **Frontend Integration**: Reverse proxy setup and UI navigation integration
- [ ] **Audit & Monitoring**: Cross-system tracing and comprehensive logging implementation
- [ ] **Security Hardening**: Key rotation, rate limiting, and security testing
- [ ] **Deployment & Operations**: Infrastructure setup and monitoring configuration

## Dependencies

**External Service Dependencies**
- Redis cluster availability for session management and token blacklisting
- MySQL/PostgreSQL databases for both JeecgBoot and JoyAgent
- PKI infrastructure for JWT signing key management
- Network connectivity between services (<10ms latency required)

**Internal Team Dependencies**
- JeecgBoot team: JWT generation service, menu system modifications, public key endpoint
- JoyAgent team: Authentication removal, JWT validation, permission annotations
- DevOps team: Nginx configuration, deployment pipeline, certificate management
- Security team: Code review, penetration testing, compliance validation

**Prerequisite Work**
- JeecgBoot Spring Security configuration assessment
- JoyAgent existing auth system removal planning  
- Database migration strategy for audit fields
- Network architecture planning for service communication

## Success Criteria (Technical)

**Performance Benchmarks**
- JWT token validation: <10ms per request (95th percentile)
- Authentication flow: <2 seconds total time
- Cross-system navigation: <1 second transition time
- Database queries with tenant filtering: <100ms

**Quality Gates**
- Zero authentication bypass vulnerabilities
- 100% test coverage for security-critical components
- All database operations enforce tenant/department isolation
- Comprehensive audit trail for all user actions

**Acceptance Criteria**
- Single sign-on success rate >99.5%
- Permission system blocks unauthorized access 100% of time
- Data isolation prevents cross-tenant data access
- System maintains 99.9% uptime during normal operations

## Estimated Effort

**Overall Timeline: 9 weeks**
- M1 (JWT Integration): 2 weeks - 3 developers
- M2 (Frontend Integration & RBAC): 3 weeks - 4 developers  
- M3 (Audit & Monitoring): 2 weeks - 2 developers
- M4 (Security Hardening): 2 weeks - 3 developers

**Resource Requirements**
- 4 backend developers (Java/Spring expertise)
- 2 frontend developers (Vue3/React expertise)  
- 1 DevOps engineer (Nginx/Redis/deployment)
- 1 security engineer (JWT/RBAC/penetration testing)

**Critical Path Items**
1. JWT token generation service in JeecgBoot (affects all subsequent work)
2. Database schema migration (blocks data isolation features)
3. Nginx reverse proxy configuration (enables frontend integration)
4. Permission annotation framework (enables RBAC enforcement)

## Tasks Created
- [ ] 001.md - JWT Authentication Infrastructure in JeecgBoot (parallel: true)
- [ ] 002.md - JWT Validation Layer in JoyAgent (parallel: false, depends on 001)
- [ ] 003.md - Multi-Tenant Database Schema Updates (parallel: true)
- [ ] 004.md - RBAC Permission System Implementation (parallel: false, depends on 002,003)
- [ ] 005.md - Frontend Integration and Reverse Proxy Setup (parallel: true, depends on 001,002)
- [ ] 006.md - Audit and Cross-System Monitoring (parallel: true, depends on 004)
- [ ] 007.md - Security Hardening and Production Deployment (parallel: false, depends on 005,006)

Total tasks: 7
Parallel tasks: 3 (001, 003, 005, 006 can run in parallel at different phases)
Sequential tasks: 4 (002, 004, 007 have dependencies)
Estimated total effort: 56 hours