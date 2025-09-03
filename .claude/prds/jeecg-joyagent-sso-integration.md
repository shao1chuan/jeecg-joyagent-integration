---
name: jeecg-joyagent-sso-integration
description: Unified authentication and authorization integration between JeecgBoot and JoyAgent-JDGenie microservices
status: backlog
created: 2025-09-03T04:33:08Z
---

# PRD: JeecgBoot-JoyAgent SSO Integration

## Executive Summary

This PRD defines the integration architecture for unified authentication and authorization between JeecgBoot (enterprise AI low-code platform) and JoyAgent-JDGenie (multi-agent AI system). The solution implements a microservices approach where JeecgBoot serves as the centralized authentication and permission center, while JoyAgent operates as an independent microservice with mirrored audit fields and RBAC integration.

The integration enables seamless single sign-on (SSO), multi-tenant data isolation, comprehensive audit trails, and unified frontend experience through reverse proxy architecture.

## Problem Statement

### Current State
- JeecgBoot: Mature enterprise platform with complete user management, RBAC, and multi-tenant capabilities
- JoyAgent-JDGenie: Independent AI agent system with its own user and permission system
- Both systems operate in isolation, requiring separate authentication and authorization

### Problems Being Solved
1. **Duplicate User Management**: Users must maintain separate accounts and permissions across systems
2. **Inconsistent Authorization**: Different RBAC models lead to permission management complexity
3. **Data Isolation Challenges**: No unified multi-tenant and department-level data segregation
4. **Audit Trail Gaps**: Fragmented audit logs across systems without unified traceability
5. **Poor User Experience**: Users need to authenticate separately for each system

### Why This is Important Now
- Enterprise customers require unified authentication for compliance and governance
- Multi-tenant SaaS deployment needs consistent data isolation
- Operational efficiency demands centralized user and permission management
- Audit and compliance requirements need comprehensive cross-system traceability

## User Stories

### Primary User Personas

**1. System Administrator (JOY_ADMIN)**
- As a system admin, I want to manage all users and permissions from JeecgBoot so that I have centralized control
- As a system admin, I want to configure tenant-level policies that automatically apply to JoyAgent features
- As a system admin, I want to view unified audit logs across both systems for compliance reporting

**2. AI Platform Creator (JOY_CREATOR)**
- As a creator, I want to login once through JeecgBoot and access JoyAgent features seamlessly
- As a creator, I want my department-level permissions to automatically restrict which agents I can create/modify
- As a creator, I want to register AI models and secrets with proper authorization controls

**3. Task Operator (JOY_OPERATOR)**
- As an operator, I want to run AI tasks with permissions inherited from my JeecgBoot role
- As an operator, I want to view task logs and results within my tenant/department boundaries
- As an operator, I want to retry/cancel tasks based on my assigned permissions

**4. Business Viewer (JOY_VIEWER)**
- As a viewer, I want read-only access to JoyAgent features based on my JeecgBoot permissions
- As a viewer, I want to see only data within my organizational scope (tenant/department)

**5. Compliance Auditor (JOY_AUDITOR)**
- As an auditor, I want to access comprehensive audit trails across both systems
- As an auditor, I want to trace all AI agent activities back to specific users and authorization decisions

### Detailed User Journeys

**Journey 1: Initial System Access**
1. User navigates to unified domain (jeecg.company.com)
2. Authenticates through JeecgBoot login
3. Receives JWT token with embedded permissions and tenant context
4. Accesses JoyAgent features through /joyagent/* routes
5. All subsequent API calls use the same JWT token

**Journey 2: AI Agent Management**
1. Creator logs into system with joy:agent:create permission
2. Navigates to AI Agent management section
3. Creates new agent - system automatically applies tenant_id and dept_id
4. Other users in same department can view agent based on their permissions
5. All actions are logged with full user context and trace ID

**Journey 3: Cross-System Data Access**
1. JoyAgent needs business data from JeecgBoot
2. Makes API call with user's JWT token (On-behalf-of pattern)
3. JeecgBoot validates token and applies user's data permissions
4. Returns data filtered by tenant/department/user scope
5. Action is audited in both systems with same trace ID

## Requirements

### Functional Requirements

**Authentication & SSO**
- Single login endpoint through JeecgBoot (/sys/login)
- JWT token (RS256) generation with user context and permissions
- Token refresh mechanism with secure rotation
- Token revocation and blacklist management
- Support for forced logout across systems

**Authorization & RBAC**
- Permission model with joy:* namespace convention
- Five-tier role hierarchy: JOY_ADMIN, JOY_CREATOR, JOY_OPERATOR, JOY_VIEWER, JOY_AUDITOR
- Granular permissions for agents, tasks, models, secrets, and admin functions
- Method-level authorization annotations in JoyAgent APIs
- Permission-driven UI component visibility

**Multi-Tenant Data Isolation**
- Automatic tenant_id injection in all JoyAgent database operations
- Department-level isolation with dept_id scoping
- Row-level security based on created_by ownership
- Cross-tenant access controls with system service account exceptions

**Frontend Integration**
- Reverse proxy routing (/joyagent/* → JoyAgent UI)
- Same-domain deployment to avoid CORS issues
- Unified navigation bar with permission-based menu rendering
- Seamless user session management

**Audit & Compliance**
- Unified request tracing with X-Request-Id propagation
- Comprehensive audit event logging (LOGIN, AGENT_CREATE, TASK_RUN, etc.)
- Cross-system audit log correlation
- GDPR/SOC2 baseline compliance features

**Data Sharing & Security**
- On-behalf-of API access pattern between systems
- Encrypted storage for sensitive data (API keys, secrets)
- Key management system (KMS) integration
- Secure inter-service communication

### Non-Functional Requirements

**Performance**
- JWT validation < 10ms per request
- Public key caching with 1-hour TTL
- Database query optimization for tenant/department filtering
- API response times < 500ms for 95% of requests

**Security**
- RS256 JWT signing with key rotation every 30-90 days
- TLS 1.3 for all inter-service communication
- Rate limiting: 1000 req/min per user, 10000 req/min per tenant
- Input validation and SQL injection prevention
- XSS and CSRF protection

**Scalability**
- Horizontal scaling support for JoyAgent services
- Redis cluster for session and cache management
- Database connection pooling and read replicas
- Load balancer health checks and circuit breakers

**Reliability**
- 99.9% uptime SLA
- Graceful degradation when auth service unavailable
- Circuit breaker patterns for external service calls
- Comprehensive monitoring and alerting

**Compliance**
- Audit log retention: 90/180/365 days based on data classification
- Data encryption at rest and in transit
- Access control reviews and approval workflows
- Privacy controls for sensitive user data

## Success Criteria

### Measurable Outcomes

**User Experience**
- Single sign-on success rate: >99.5%
- Average authentication time: <2 seconds
- Cross-system navigation latency: <1 second
- User satisfaction score: >4.5/5

**Security & Compliance**
- Zero authentication bypass incidents
- 100% audit trail coverage for sensitive operations
- Compliance audit pass rate: 100%
- Security vulnerability remediation: <48 hours

**Operational Efficiency**
- User provisioning time reduction: 80%
- Permission management effort reduction: 70%
- Support ticket reduction: 50%
- System administration overhead: -60%

**Technical Performance**
- API response time: <500ms (95th percentile)
- System availability: >99.9%
- Token validation performance: <10ms
- Database query optimization: <100ms for filtered queries

### Key Metrics and KPIs

**Adoption Metrics**
- Active user sessions across both systems
- Feature usage distribution by role type
- Cross-system navigation frequency
- Permission utilization rates

**Security Metrics**
- Failed authentication attempts
- Token refresh frequency
- Permission denied events
- Security incident response time

**Performance Metrics**
- Authentication latency percentiles
- Database query performance
- Cache hit rates
- API error rates

## Constraints & Assumptions

### Technical Limitations
- JeecgBoot runs on Spring Boot 2.7.18 with Spring Security configuration constraints
- JoyAgent uses Spring Boot 3.2.2 with different security paradigms
- MySQL 5.7+ required for JSON field support and performance
- Redis cluster needed for high-availability session management

### Timeline Constraints
- M1 (JWT Integration): 2 weeks
- M2 (Frontend Integration): 3 weeks  
- M3 (Audit & Monitoring): 2 weeks
- M4 (Security Hardening): 2 weeks
- Total timeline: 9 weeks

### Resource Limitations
- Limited to existing development team (no additional hires)
- Must maintain backward compatibility with existing JeecgBoot installations
- Cannot modify core JoyAgent architecture significantly
- Database migration windows limited to maintenance periods

### Assumptions
- Both systems will continue parallel development during integration
- Network latency between services <10ms in production environment
- External AI model APIs maintain 99.5% availability
- User load will not exceed 10,000 concurrent sessions initially

## Out of Scope

### Explicitly NOT Building

**Identity Provider Integration**
- LDAP/Active Directory synchronization
- SAML 2.0 or OAuth 2.0 provider capabilities
- Social login integration (Google, Microsoft, etc.)

**Advanced Security Features**
- Multi-factor authentication (MFA) implementation
- Biometric authentication
- Hardware security module (HSM) integration
- Advanced threat detection and prevention

**Data Migration Tools**
- Automated user data migration between systems
- Bulk permission conversion utilities
- Historical audit log consolidation

**Advanced UI Features**
- Real-time collaboration features
- Advanced dashboard customization
- Mobile application integration
- Offline capability support

**Third-Party Integrations**
- Enterprise service bus (ESB) integration
- External workflow management systems
- Third-party monitoring and observability platforms

## Dependencies

### External Dependencies
- **Redis Cluster**: Required for distributed session management and caching
- **MySQL/PostgreSQL**: Database systems for both platforms
- **Nginx/HAProxy**: Load balancer and reverse proxy for routing
- **PKI Infrastructure**: For JWT signing key management and rotation
- **Monitoring Stack**: ELK/Prometheus for logging and metrics (optional but recommended)

### Internal Team Dependencies
- **JeecgBoot Team**: JWT token generation, user context API, menu system modifications
- **JoyAgent Team**: Authorization annotations, audit field implementation, token validation
- **DevOps Team**: Deployment pipeline, monitoring setup, certificate management
- **Security Team**: Security review, penetration testing, compliance validation
- **QA Team**: Integration testing, performance testing, security testing

### Service Dependencies
- **JeecgBoot Authentication Service**: Must be available for JWT token issuance and validation
- **Redis Cache**: Required for token blacklisting and session management
- **Database Services**: Both JeecgBoot and JoyAgent databases must be accessible
- **Network Infrastructure**: Stable internal network for service-to-service communication

### Technical Dependencies
- **Java 17+**: Required runtime for both applications
- **Spring Security**: Different versions need compatibility bridge
- **JWT Libraries**: Must support RS256 signing and validation
- **Database Migration Tools**: Flyway/Liquibase for schema updates
- **Build Systems**: Maven for both projects with compatible plugin versions

## Implementation Phases

### M1: Core Authentication Integration (2 weeks)
**Deliverables:**
- JWT token generation with user context in JeecgBoot
- JWT validation filter in JoyAgent with RS256 public key verification
- Basic permission annotations on JoyAgent API endpoints
- Token refresh endpoint implementation
- Integration testing framework setup

**Acceptance Criteria:**
- Users can authenticate through JeecgBoot and access JoyAgent APIs
- JWT tokens contain all required user context (user_id, tenant_id, dept_id, roles, permissions)
- Permission annotations block unauthorized access
- Token refresh works without requiring re-authentication

### M2: Frontend Integration & RBAC (3 weeks)  
**Deliverables:**
- Nginx reverse proxy configuration for /joyagent/* routing
- JeecgBoot menu system integration with JoyAgent routes
- Permission-based UI component visibility
- Multi-tenant data filtering in JoyAgent database layer
- Audit field implementation (tenant_id, dept_id, created_by) in all JoyAgent tables

**Acceptance Criteria:**
- Users navigate seamlessly between JeecgBoot and JoyAgent UIs
- Menu items appear/disappear based on user permissions
- Data isolation works correctly at tenant and department levels
- All database operations automatically apply tenant/department scoping

### M3: Audit & Monitoring (2 weeks)
**Deliverables:**
- Unified request tracing with X-Request-Id propagation
- Comprehensive audit logging in both systems
- Cross-system audit event correlation
- Health check endpoints and monitoring dashboards
- Performance metrics collection

**Acceptance Criteria:**
- Every user action is logged with complete context across both systems
- Audit logs can be correlated using trace IDs
- System health and performance metrics are visible
- SLA monitoring and alerting is functional

### M4: Security Hardening (2 weeks)
**Deliverables:**
- JWT signing key rotation mechanism
- Token blacklist implementation for forced logout
- Rate limiting and DDoS protection
- Data encryption for sensitive fields
- Security testing and penetration test remediation

**Acceptance Criteria:**
- Key rotation works without service interruption
- Token revocation takes effect within 30 seconds
- Rate limits prevent abuse while allowing normal usage
- All sensitive data is encrypted at rest
- Security scan shows no high/critical vulnerabilities