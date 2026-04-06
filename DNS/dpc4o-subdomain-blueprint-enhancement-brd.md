# Business Requirements Document: DPC4O DAP Blueprint Subdomain Enhancement

**Version**: 1.0  
**Created**: March 11, 2026  
**Status**: Draft  
**Owner**: Dell Private Cloud for OpenShift Product Team

---

## 1. Executive Summary

High-level overview of the project, rationale, outcomes, and impacted parties.

- **Project Overview**: Enhance Dell Automation Platform (DAP) blueprints to support DNS subdomain specification for Dell Private Cloud for OpenShift (DPC4O) deployments, extending beyond current root domain limitations
- **Business Rationale**: Current DAP blueprints only support root domain entry, preventing customers from deploying DPC4O with organizational subdomain structures and causing manual post-installation reconfiguration
- **Expected Outcomes**: Enable flexible subdomain deployment during blueprint execution, eliminate manual DNS reconfiguration, reduce deployment time by 30%
- **Impacted Parties**: DPC4O installers, customers with existing DNS infrastructure, DAP platform developers, operations teams

---

## 2. Problem Statement

Current challenges, gaps, inefficiencies, and quantified pain points.

- **Current State**: DAP blueprints only accept root domain input (e.g., "company.com"), forcing all DPC4O deployments to use the same domain level
- **Identified Gaps**: No subdomain specification capability in blueprint parameters, inability to deploy to organizational subdomains (e.g., "dpc4o.company.com"), lack of DNS hierarchy support
- **Inefficiencies**: Manual DNS reconfiguration required after deployment to move services to proper subdomains, average 3-4 hours additional work per deployment, high risk of misconfiguration
- **Quantified Impact**: 45% of customers require subdomain deployment, current limitation causes 25% increase in deployment time, generates 20+ support tickets monthly related to domain reconfiguration

---

## 3. Goals & Objectives

Business goals, customer goals, KPIs, OKR alignment.

### Business Goals
- Extend DAP blueprint framework to support hierarchical DNS structures
- Reduce post-deployment domain reconfiguration by 90%
- Increase customer adoption of DPC4O by removing domain constraints
- Decrease DNS-related support tickets by 60%

### Customer Goals
- Deploy DPC4O directly to organizational subdomains during initial installation
- Maintain existing DNS hierarchy and naming conventions
- Avoid manual post-installation domain changes
- Integrate seamlessly with current DNS infrastructure

### KPIs
| KPI | Target | Baseline |
|-----|--------|----------|
| Subdomain Deployment Success Rate | > 95% | 0% |
| Post-Deployment DNS Changes | < 5% | 100% |
| Deployment Time Reduction | > 30% | 0% |
| Customer Satisfaction | > 85% | 70% |

### OKR Alignment
- **Objective**: Enhance DAP platform flexibility to support enterprise DNS requirements
- **Key Results**: Enable subdomain specification in blueprints, eliminate manual domain reconfiguration, improve deployment efficiency

---

## 4. In-Scope Requirements

### Functional Requirements
- **FR-001**: Extend DAP blueprint parameter schema to support subdomain specification
- **FR-002**: Validate subdomain format and DNS hierarchy compliance during blueprint execution
- **FR-003**: Configure OpenShift cluster components with specified subdomain during deployment
- **FR-004**: Generate SSL certificates for subdomain-specific services
- **FR-005**: Update all DPC4O configuration manifests to use subdomain structure
- **FR-006**: Maintain backward compatibility with existing root domain deployments
- **FR-007**: Provide subdomain preview and validation before deployment initiation

### Non-Functional Requirements
- **NFR-001**: Subdomain validation must complete within 15 seconds
- **NFR-002**: Support for multi-level subdomains (e.g., "dpc4o.prod.company.com")
- **NFR-003**: Zero impact on existing root domain blueprint functionality
- **NFR-004**: Real-time subdomain availability checking

### Data Requirements
- **DR-001**: Store subdomain hierarchy in deployment metadata
- **DR-002**: Maintain mapping between blueprint parameters and generated configurations
- **DR-003**: Log all subdomain validation and configuration changes

### Process Requirements
- **PR-001**: Integrate subdomain specification into existing DAP blueprint parameter workflow
- **PR-002**: Provide clear guidance for subdomain format and constraints
- **PR-003**: Include subdomain configuration in deployment validation checks

### AI/ML Requirements
- **AI-001**: Suggest optimal subdomain structures based on customer organization
- **AI-002**: Detect potential subdomain conflicts with existing infrastructure

### Reporting & Analytics
- **RA-001**: Track subdomain usage patterns across deployments
- **RA-002**: Monitor subdomain configuration success rates
- **RA-003**: Generate deployment analytics comparing root domain vs subdomain deployments

### Compliance Requirements
- **CR-001**: Ensure subdomain configurations meet corporate DNS standards
- **CR-002**: Maintain compliance with DNS security best practices

---

## 5. Out-of-Scope

### Excluded Features
- Automatic DNS record creation in customer zones
- Multi-domain deployment per blueprint execution
- Dynamic subdomain changes after deployment completion

### Deferred to Future Phases
- Subdomain migration tools for existing deployments
- Advanced subdomain routing and load balancing
- Integration with external DNS management platforms

### Optional Enhancements
- Subdomain templates based on organizational structure
- Automated subdomain health monitoring
- Subdomain-based access control policies

---

## 6. Stakeholders & Roles

| Role | Name | Responsibility |
|------|------|----------------|
| Business Owner | DAP Platform Product Manager | Platform enhancement strategy |
| Product Manager | DPC4O PM | Feature requirements and prioritization |
| Engineering Lead | DAP Platform Tech Lead | Blueprint framework enhancement |
| UX Lead | DAP UX Team | Blueprint parameter interface design |
| QA Lead | DAP QA Team | Testing and validation framework |
| Legal | Dell Legal | Compliance and DNS policy review |
| Operations | DPC4O Ops | Deployment and maintenance |

---

## 7. User Personas & User Profiles

### Persona 1: DAP Blueprint Developer
- **Role**: Dell Automation Platform Developer
- **Goals**: Extend blueprint framework to support new parameter types, maintain backward compatibility
- **Pain Points**: Current framework limitations, complex parameter validation, testing across deployment scenarios
- **Behaviors**: Develops and maintains blueprint schemas, implements validation logic
- **Permissions**: Full DAP platform development access

### Persona 2: DPC4O Installer
- **Role**: Dell Professional Services Engineer
- **Goals**: Deploy DPC4O with customer-specified subdomains, avoid manual reconfiguration
- **Pain Points**: Limited domain options, post-deployment DNS work, customer dissatisfaction
- **Behaviors**: Executes DAP blueprints, configures deployment parameters
- **Permissions**: Blueprint execution and configuration access

### Persona 3: Customer DNS Administrator
- **Role**: Customer IT Infrastructure Manager
- **Goals**: Maintain DNS hierarchy, ensure proper subdomain delegation
- **Pain Points**: Manual DNS changes after deployment, lack of control over domain structure
- **Behaviors**: Manages DNS zones, reviews deployment requirements
- **Permissions**: DNS zone management, deployment specification review

---

## 8. Use Cases / User Stories

### Use Case 1: Subdomain Specification in Blueprint
**As a** DPC4O installer, **I want to** specify a custom subdomain in the DAP blueprint parameters, **so that** the deployment uses the proper DNS hierarchy from the start.

**Acceptance Criteria**:
1. **Given** a DAP blueprint execution, **When** I access domain parameters, **Then** I see options for both root domain and subdomain
2. **Given** subdomain input, **When** I enter "dpc4o.prod.company.com", **Then** the system validates the format and hierarchy
3. **Given** valid subdomain specification, **When** deployment proceeds, **Then** all services are configured under the specified subdomain

### Use Case 2: Backward Compatibility with Root Domain
**As a** DPC4O installer, **I want to** continue using root domain deployments, **so that** existing workflows remain functional.

**Acceptance Criteria**:
1. **Given** an existing blueprint with root domain, **When** I execute it, **Then** it works without modification
2. **Given** a new blueprint, **When** I only specify root domain, **Then** deployment proceeds as before
3. **Given** mixed deployment types, **When** I manage multiple deployments, **Then** both root domain and subdomain deployments coexist

### Use Case 3: Subdomain Validation and Preview
**As a** DPC4O installer, **I want to** see validation results for subdomain specification, **so that** I can correct issues before deployment.

**Acceptance Criteria**:
1. **Given** subdomain input, **When** validation runs, **Then** I see real-time feedback on format and hierarchy
2. **Given** potential conflicts, **When** detected, **Then** I receive specific warnings and suggestions
3. **Given** valid subdomain, **When** previewed, **Then** I see the complete domain structure that will be created

---

## 9. Business Rules

### Subdomain Format Rules
- **BR-001**: Subdomain must follow RFC 1035 naming conventions
- **BR-002**: Support for multi-level subdomains up to 5 levels deep
- **BR-003**: Each subdomain label cannot exceed 63 characters
- **BR-004**: Total domain length cannot exceed 253 characters

### Validation Logic
- **BR-005**: Subdomain hierarchy must be valid (parent domains must exist)
- **BR-006**: Subdomain cannot conflict with existing DPC4O deployments
- **BR-007**: Special characters limited to hyphens within labels

### Compatibility Rules
- **BR-008**: Existing root domain deployments remain unchanged
- **BR-009**: Blueprint parameters must be optional for subdomain specification
- **BR-010**: Default behavior maintains current root domain approach

### Constraints
- **BR-011**: Only one subdomain structure per deployment
- **BR-012**: Subdomain changes require new deployment
- **BR-013**: Wildcard subdomains not supported in initial release

---

### Design system (Dell) and accessibility

- UI components use Dell Design System React components where applicable: https://www.delldesignsystem.com/getting-started/react
- Icons follow Dell icon guidance (including meaningful labels/alt where needed): https://www.delldesignsystem.com/foundations/icons
- WCAG expectations (document which level applies): AA
- Keyboard support (tab order, focus visibility, no keyboard traps)
- Screen reader semantics (labels, roles, names; error messaging announced)
- Color contrast meets required ratios for text and UI elements
- Motion/animation respects reduced motion preferences when applicable

---

## 10. Process & User Flows

### Enhanced Blueprint Execution Workflow
1. Installer initiates DAP blueprint execution
2. System displays domain configuration parameters
3. Installer chooses between root domain or subdomain specification
4. For subdomain: installer enters complete subdomain path
5. System validates subdomain format and hierarchy
6. System checks for conflicts with existing deployments
7. Validation passes, deployment proceeds with specified domain structure
8. OpenShift cluster configured with subdomain-specific settings
9. SSL certificates generated for subdomain
10. Deployment validation confirms subdomain configuration
11. Installer receives confirmation of successful subdomain deployment

### Backward Compatibility Flow
1. Installer initiates existing blueprint
2. System displays current root domain parameter
3. Installer enters root domain as before
4. Deployment proceeds with existing behavior
5. No subdomain-specific configurations applied

### Decision Trees
- **Decision Point 1**: Subdomain vs Root Domain → Show subdomain input fields / Use existing root domain flow
- **Decision Point 2**: Subdomain validation fails → Display specific error with RFC guidance / Allow correction and retry
- **Decision Point 3**: Hierarchy conflict detected → Show conflict details / Suggest alternative subdomain / Proceed with override

### Triggers
- Blueprint parameter schema update
- Subdomain validation service activation
- Domain configuration generation phase
- SSL certificate request generation

### Notifications
- Success: Subdomain configuration applied successfully
- Warning: Potential hierarchy conflicts detected
- Error: Subdomain validation failed with specific reasons
- Info: Root domain deployment proceeding (backward compatibility)

---

## 11. Data Requirements

### Data Sources
| Source | Type | Frequency |
|--------|------|-----------|
| DAP Blueprint Schema | Configuration | Updated per blueprint version |
| Subdomain Validation | External API | During deployment |
| DNS Hierarchy Check | DNS Query | Real-time |
| Deployment Metadata | Internal | Per deployment |

### Data Transformations
- Parse subdomain input into hierarchical components
- Generate domain-specific configuration templates
- Create SSL certificate signing requests for subdomain
- Update OpenShift manifests with subdomain paths

### Data Formats
- Subdomain Input: String (multi-level RFC 1035 compliant)
- Validation Results: JSON with hierarchy analysis
- Configuration Templates: YAML with domain variables
- Certificate Requests: CSR format with subdomain SANs

### CRUD Operations
| Entity | Create | Read | Update | Delete |
|--------|--------|------|--------|--------|
| Blueprint Subdomain Config | Y | Y | N | N |
| Validation Results | Y | Y | N | N |
| Deployment Domain Mapping | Y | Y | N | N |
| Hierarchy Analysis | Y | Y | N | N |

### Data Retention
- Blueprint subdomain configurations: Retain for 7 years
- Validation results: Retain for 1 year
- Hierarchy analysis logs: Retain for 2 years

### Data Security
- Encrypt subdomain specifications at rest
- Secure DNS queries during validation
- Role-based access to domain configuration data

---

## 12. Integrations & External Dependencies

### Dell Automation Platform Blueprint Framework

- Applies to: Blueprint Engine (`docs/sdd/public-doc/blueprint-engine.yaml`) | Parameter Validation (`docs/sdd/public-doc/validation.yaml`) | Configuration Generation (`docs/sdd/public-doc/config-gen.yaml`)
- Endpoints and operationIds:
  - `/blueprints/{id}/schema/extend` - Extend blueprint parameter schema
  - `/parameters/validate/subdomain` - Validate subdomain format and hierarchy
  - `/configurations/generate/subdomain` - Generate subdomain-specific configurations
- Auth model/roles assumed: Blueprint Developer role with schema modification permissions
- Expected rate limits/timeouts: 50 requests/minute, 15-second timeout for validation

### DNS Hierarchy Validation

- Integration with customer DNS infrastructure for hierarchy validation
- Public DNS resolvers for basic subdomain resolution testing
- Internal DNS services for Dell infrastructure validation

### OpenShift Configuration Integration

- Update cluster ingress with subdomain-specific configurations
- Generate subdomain-aware routes and service configurations
- Apply subdomain-specific network policies

### Error Handling
- Comprehensive error logging with blueprint execution context
- User-friendly error messages for subdomain format issues
- Graceful fallback to root domain if subdomain configuration fails

---

## 13. UI/UX Requirements

### Required Blueprint Parameter Screens
- **Domain Configuration Screen**: Enhanced parameter input supporting both root domain and subdomain options
- **Subdomain Validation Screen**: Real-time validation feedback with hierarchy visualization
- **Configuration Preview Screen**: Preview of generated configurations with subdomain structure

### Layout Expectations
- Progressive disclosure: root domain by default, subdomain options on demand
- Clear visual distinction between root domain and subdomain input areas
- Real-time validation indicators next to input fields

### Accessibility
- WCAG 2.1 AA compliance for all blueprint parameter interfaces
- Screen reader announcements for validation status
- Keyboard navigation between root domain and subdomain options

### Navigation
- Seamless integration into existing blueprint parameter workflow
- Clear indication of optional vs required domain parameters
- Help tooltips explaining subdomain format and hierarchy

---

## 14. Compliance, Legal & Risk Requirements

### Regulatory Requirements
- **DNS Standards**: Compliance with RFC 1035 and related DNS standards
- **Data Privacy**: Customer domain information handled according to privacy policies

### Privacy Requirements
- Subdomain specifications treated as customer confidential data
- Limited access to domain hierarchy information

### Security Requirements
- Input sanitization to prevent DNS injection attacks
- Secure DNS queries during hierarchy validation
- Certificate management following subdomain security practices

### Auditability
- Complete audit trail of blueprint parameter changes
- Logging of all subdomain validation attempts
- Integration with existing DAP audit systems

---

## 15. Assumptions

### Dependencies
- DAP blueprint framework supports parameter schema extension
- Customer DNS infrastructure allows subdomain resolution queries
- OpenShift can be configured with arbitrary subdomain structures

### Constraints
- Limited to one subdomain structure per blueprint execution
- Cannot modify domain structure after deployment completion
- Dependent on customer DNS zone delegation

### Technical Limitations
- DNS hierarchy validation may be limited by customer network policies
- SSL certificate generation requires proper subdomain ownership verification

### Behavioral Assumptions
- Blueprint developers understand DNS hierarchy concepts
- Installers have access to complete subdomain information
- Customers will coordinate DNS changes with IT teams

---

## 16. Success Metrics / KPIs

| Category | Metric | Target | Measurement Method |
|----------|--------|--------|-------------------|
| Adoption | % deployments using subdomain specification | > 70% | DAP blueprint analytics |
| Performance | Subdomain validation time | < 15 seconds | Blueprint execution logs |
| Efficiency | Reduction in post-deployment DNS work | 90% decrease | Support ticket analysis |
| Compatibility | Root domain deployment success rate | 100% | Deployment success tracking |
| Satisfaction | Blueprint developer satisfaction | > 80% | Developer surveys |

---

## 17. Acceptance Criteria

### Functional Acceptance
- [ ] Blueprint parameter schema supports subdomain specification
- [ ] Subdomain validation checks format and hierarchy compliance
- [ ] OpenShift cluster configured with specified subdomain structure
- [ ] SSL certificates generated for subdomain-specific services
- [ ] Backward compatibility maintained for root domain deployments
- [ ] Real-time validation feedback provided during blueprint execution
- [ ] Configuration preview shows complete subdomain structure

### Non-Functional Acceptance
- [ ] Subdomain validation completes within 15 seconds
- [ ] Support for multi-level subdomains (up to 5 levels)
- [ ] Zero impact on existing root domain blueprint functionality
- [ ] All subdomain configurations logged for audit purposes

### UX Acceptance
- [ ] Subdomain input integrates seamlessly into existing blueprint interface
- [ ] Clear visual distinction between root domain and subdomain options
- [ ] Progressive disclosure keeps interface simple for root domain users
- [ ] Help content available for subdomain format guidance

### Data Validations
- [ ] Subdomain format validation (RFC 1035 compliance)
- [ ] DNS hierarchy validation before deployment
- [ ] Conflict detection with existing deployments
- [ ] Certificate generation validation for subdomain

### Approvals Required
- [ ] DAP Platform Product Manager: Blueprint framework enhancement
- [ ] DPC4O Product Manager: Feature requirements validation
- [ ] Engineering Lead: Technical implementation approach
- [ ] QA Lead: Testing strategy for backward compatibility

---

## 18. Risks & Mitigations

| Risk Type | Risk | Likelihood | Impact | Mitigation |
|-----------|------|------------|--------|------------|
| Technical | Blueprint framework cannot support parameter extension | Low | High | Early proof of concept, fallback to manual configuration |
| Operational | Customer DNS prevents hierarchy validation | Medium | Medium | Provide manual override option, clear documentation |
| Business | Customers don't adopt subdomain feature | Low | Medium | Training and documentation, success stories |
| Compatibility | Breaking changes to existing blueprints | Medium | High | Extensive testing, gradual rollout, feature flags |
| Security | Subdomain injection attacks | Low | High | Input sanitization, RFC validation, security testing |

---

## 19. Dependencies & Constraints

### Resource Constraints
- DAP platform development team availability
- DPC4O engineering resources for integration
- Customer validation resources for testing

### Technology Constraints
- DAP blueprint framework extensibility limitations
- OpenShift domain configuration constraints
- DNS validation API rate limits

### Policy Constraints
- Must maintain DAP platform backward compatibility
- Customer domain handling policies
- DNS security and compliance requirements

### Financial Constraints
- Development budget allocated for Q2 2026
- Minimal additional infrastructure costs expected

---

## 20. Release Plan / Phase Breakdown

### MVP (Phase 1)
- **Target Date**: June 30, 2026
- **Scope**: Basic subdomain parameter support, validation, and configuration generation

### Phase 2
- **Target Date**: August 31, 2026
- **Scope**: Enhanced validation, hierarchy checking, and user experience improvements

### Phase 3
- **Target Date**: October 31, 2026
- **Scope**: Advanced features, analytics, and optimization

### Rollout Strategy
- Internal DAP platform testing (May 2026)
- Pilot with select customers (July 2026)
- General availability (September 2026)

---

## 21. Open Questions & Unresolved Items

| # | Question | Owner | Due Date | Status |
|---|----------|-------|----------|--------|
| 1 | DAP blueprint framework extension capabilities | DAP Engineering | March 25, 2026 | Open |
| 2 | Customer DNS validation requirements | Product Management | April 1, 2026 | Open |
| 3 | Impact on existing blueprint library | DPC4O Ops | April 8, 2026 | Open |
| 4 | SSL certificate management for subdomains | Security Team | April 15, 2026 | Open |

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | March 11, 2026 | DPC4O Product Team | Initial draft focusing on DAP blueprint subdomain enhancement |
