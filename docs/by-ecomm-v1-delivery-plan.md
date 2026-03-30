# by-ecomm v1 Delivery Plan

## 1. Purpose

This document translates the v1 specification into an implementation plan that can be used for sprint execution and backlog generation.

It does not replace [docs/by-ecomm-v1-spec.md](docs/by-ecomm-v1-spec.md). The specification remains the source of truth for business rules, interface contracts, architecture boundaries, persistence behavior, and testing expectations. This plan defines how that scope should be delivered in a controlled, backlog-friendly sequence.

The intended outcome is a practical five-sprint path that keeps scope aligned with the specification, reduces rework, and gives each sprint a clear definition of done.

## 2. Delivery Approach

Delivery should proceed from the center of the system outward. The first priority is to establish the project structure and dependency direction, then implement the domain and application core, and only then attach persistence and inbound adapters.

Clean architecture boundaries must be protected from the beginning. Domain and application code must remain independent from JPA, HTTP, CLI, and framework-specific concerns so that business behavior is implemented once and reused consistently.

REST API and CLI must stay aligned through shared application use cases. Channel-specific responsibilities should be limited to input mapping, output rendering, transport concerns, and channel-local validation. Business rules, lifecycle behavior, visibility rules, and reference-data validation must remain in shared core flows.

This approach is intentionally delivery-oriented rather than exhaustive. Each sprint should produce a usable increment, while the plan avoids premature detail that belongs in sprint backlog tickets.

## 3. Sprint Plan

### Sprint 1: Foundation and Project Skeleton

Objective:
Establish the multi-module project foundation, build conventions, and baseline runtime configuration required for the remaining delivery work.

Scope:

- Create the Gradle multi-module structure defined by the specification.
- Add root and module build files, Gradle wrapper files, and shared dependency conventions.
- Create the initial package layout for domain, application, infrastructure, API, and CLI modules.
- Add baseline Spring Boot entry points and environment-aware configuration files for runnable modules.
- Prepare PostgreSQL, Flyway, Testcontainers, and required validation libraries as dependencies.
- Establish module dependency rules so outer layers depend on inner layers only.

Acceptance criteria:

- The repository builds successfully as a multi-module Gradle project.
- Runnable API and CLI modules start with baseline application configuration.
- Module boundaries reflect the clean architecture direction defined in the specification.
- Configuration files exist for shared, API, CLI, local, and test environments where applicable.
- Flyway and PostgreSQL integration are wired as project dependencies, even if migrations are not yet complete.

Expected outcome:
The repository is structurally ready for feature delivery, and the team can create sprint backlog items against stable modules, build files, and configuration boundaries.

### Sprint 2: Domain and Application Core

Objective:
Implement the shared business core so user lifecycle behavior is defined once and can later be reused by both inbound channels.

Scope:

- Implement the `User` aggregate, status model, and domain-level lifecycle rules.
- Define application use case interfaces, command/query models, result models, and outbound ports.
- Implement application services for create, get, list, patch, activate, deactivate, delete, and reference-data listing.
- Encode validation flow for uniqueness checks, reference-data validation, phone validation, and status transitions through ports.
- Define list/search semantics in the application layer, including pagination defaults and supported filters.
- Add domain and application tests for the required business behaviors.

Acceptance criteria:

- User creation always initializes `ACTIVE`, generates the identifier through a port, sets `created_at`, and leaves `updated_at` null.
- Patch use cases accept only mutable profile fields, require at least one field, and validate the full merged state after applying the patch.
- Status changes are available only through dedicated activate, deactivate, and delete use cases.
- Delete behavior follows the specification, including `PASSIVE -> DELETED` only and not-found handling for already deleted users.
- Read-side application behavior excludes `DELETED` users and defaults to excluding `PASSIVE` users unless explicit inclusion is requested.
- Supported filters are exact-match and case-insensitive at the business-use-case level.
- Domain and application test coverage includes lifecycle rules, validation failures, conflicts, and visibility behavior required by the specification.

Expected outcome:
The shared business core is stable enough for backlog items in later sprints to focus on adapters and integration rather than re-deciding business behavior.

### Sprint 3: Infrastructure and Persistence

Objective:
Implement the infrastructure adapters that connect the shared core to PostgreSQL, reference data, identifier generation, time, and phone validation.

Scope:

- Implement JPA entities, repository implementations, persistence mappers, and query specifications.
- Add Flyway migration(s) for the `app.users` schema and required database constraints.
- Implement repository adapters for create, update, get, list, search, and logical delete support.
- Implement UUIDv7 generation and clock adapters behind outbound ports.
- Add code-versioned reference-data resources and loaders for countries, cities, postcodes, and dialing metadata.
- Implement phone validation and normalization using the selected adapter.
- Add persistence and infrastructure integration tests with PostgreSQL Testcontainers.

Acceptance criteria:

- The `app.users` table enforces primary key, not-null, and uniqueness constraints required by the specification.
- Timestamp fields are persisted as `timestamp with time zone` and written in UTC.
- Domain objects remain separate from JPA entities, with explicit mapping in infrastructure.
- Repository-backed reads never return `DELETED` users.
- Repository-backed list/search behavior defaults to active-only results and includes passive users only when explicitly requested.
- Filter execution remains exact-match and case-insensitive for supported fields.
- Reference data and dialing metadata are loaded from versioned resources, not hidden in hardcoded branching logic.
- Infrastructure tests verify repository behavior, uniqueness constraints, ORM mapping, UTC timestamp persistence, and reference-data-backed validation paths.

Expected outcome:
The shared core runs against real persistence and reference-data adapters, and the project is ready for channel delivery without changing the underlying business flows.

### Sprint 4: REST API

Objective:
Expose the shared use cases through the REST contract defined in the specification.

Scope:

- Implement REST controllers for all user and reference-data operations.
- Implement request and response DTOs, channel mapping, and pagination response handling.
- Implement the success response envelope and RFC 7807-compatible problem details responses.
- Add request ID propagation and API-layer exception mapping.
- Implement API-specific timezone rendering and date serialization rules.
- Add API tests for success paths, validation failures, conflicts, visibility rules, and reference-data responses.

Acceptance criteria:

- All specified user endpoints and the reference-data endpoint are reachable under `/api/v1`.
- API responses use the required success envelope and problem-details error structure.
- API request validation rejects invalid pagination, invalid input shape, and unsupported request patterns with `400 Bad Request` where required by the specification.
- API conflict and not-found mappings align with shared business errors.
- API list and get responses never expose `DELETED` users and respect the default exclusion of `PASSIVE` users.
- API filtering behavior remains exact-match and case-insensitive.
- API date rendering uses the exact format `yyyy-MM-dd'T'HH:mm:ss`.
- API date rendering includes no timezone suffix, no offset, and no fractional seconds.

Expected outcome:
The REST API is specification-aligned, test-backed, and suitable for integration and backlog decomposition at endpoint level.

### Sprint 5: CLI and Final Hardening

Objective:
Expose the same business capabilities through the CLI and complete final consistency, quality, and documentation hardening.

Scope:

- Implement the Picocli command structure for user and reference-data operations.
- Implement CLI argument mapping to shared application use cases.
- Implement human-readable output for success, list, and error cases.
- Implement stable exit-code handling and command help behavior.
- Implement CLI-specific timezone rendering and output formatting rules.
- Add CLI tests for parsing, execution flow, exit codes, and reference-data commands.
- Close remaining cross-layer gaps in consistency, tests, and delivery documentation.

Acceptance criteria:

- CLI commands cover the same user and reference-data capabilities as the shared application layer.
- CLI update supports partial profile updates and does not introduce channel-specific business logic.
- CLI output is deterministic and suitable for repeatable verification.
- CLI failures produce actionable messages without default stack-trace noise.
- CLI exit codes are stable: `0` on success and non-zero on failure.
- CLI read behavior never exposes `DELETED` users and respects passive-visibility rules consistently with the API.
- CLI date rendering uses the exact format `yyyy-MM-dd'T'HH:mm:ss`.
- CLI date rendering includes no timezone suffix, no offset, and no fractional seconds.
- Final test coverage satisfies the minimum domain, application, persistence, API, and CLI expectations defined in the specification.

Expected outcome:
Both inbound channels are complete on top of the same application core, and the v1 scope is ready for review, demo, and sprint-close backlog verification.

## 4. Cross-Sprint Acceptance Checklist

The following items must remain visible across all sprints because they are easy to miss during implementation but materially affect specification compliance:

- `includePassive=false` is the default behavior when the flag is absent.
- `DELETED` users are never returned from read models.
- Filtering is exact-match and case-insensitive.
- Patch validation runs after merge against the full resulting state.
- Date rendering uses the exact format `yyyy-MM-dd'T'HH:mm:ss`.
- Date rendering includes no timezone suffix, no offset, and no fractional seconds.
- Dialing metadata is code-versioned reference data, not hidden in hardcoded logic.

## 5. Recommended Implementation Sequence

Implementation should follow this order:

1. Lock the multi-module structure and dependency direction.
2. Complete shared domain and application use cases before channel work.
3. Attach persistence, reference data, clock, ID, and phone adapters.
4. Deliver REST on top of the shared core.
5. Deliver CLI on top of the same core, then close consistency and test gaps.

## 6. Reference Repository Structure

The following structure is a reference target for implementation planning and backlog slicing. It is not part of the normative specification.

```text
/Users/hasanbarisyalcin/Desktop/java-demo
├── docs
│   ├── by-ecomm-v1-spec.md
│   ├── by-ecomm-v1-todo.md
│   └── file-tree.txt
├── by-ecomm
│   ├── settings.gradle
│   ├── build.gradle
│   ├── gradle.properties
│   ├── gradlew
│   ├── gradlew.bat
│   ├── gradle
│   │   └── wrapper
│   │       ├── gradle-wrapper.jar
│   │       └── gradle-wrapper.properties
│   ├── by-ecomm-domain
│   │   ├── build.gradle
│   │   └── src
│   │       ├── main
│   │       │   └── java
│   │       │       └── com
│   │       │           └── by
│   │       │               └── ecomm
│   │       │                   └── domain
│   │       │                       ├── User.java
│   │       │                       ├── UserStatus.java
│   │       │                       ├── UserProfile.java
│   │       │                       ├── UserId.java
│   │       │                       ├── DomainException.java
│   │       │                       ├── UserNotFoundException.java
│   │       │                       ├── DuplicateEmailException.java
│   │       │                       ├── DuplicatePhoneNumberException.java
│   │       │                       ├── InvalidStatusTransitionException.java
│   │       │                       ├── InvalidLocationException.java
│   │       │                       ├── InvalidPhoneNumberException.java
│   │       │                       ├── ValidationException.java
│   │       │                       └── service
│   │       │                           └── UserStatusTransitionPolicy.java
│   │       └── test
│   │           └── java
│   │               └── com
│   │                   └── by
│   │                       └── ecomm
│   │                           └── domain
│   │                               ├── UserTest.java
│   │                               └── UserStatusTransitionPolicyTest.java
│   ├── by-ecomm-application
│   │   ├── build.gradle
│   │   └── src
│   │       ├── main
│   │       │   └── java
│   │       │       └── com
│   │       │           └── by
│   │       │               └── ecomm
│   │       │                   └── application
│   │       │                       ├── port
│   │       │                       │   ├── in
│   │       │                       │   │   ├── CreateUserUseCase.java
│   │       │                       │   │   ├── GetUserUseCase.java
│   │       │                       │   │   ├── ListUsersUseCase.java
│   │       │                       │   │   ├── PatchUserUseCase.java
│   │       │                       │   │   ├── ActivateUserUseCase.java
│   │       │                       │   │   ├── DeactivateUserUseCase.java
│   │       │                       │   │   ├── DeleteUserUseCase.java
│   │       │                       │   │   └── ListReferenceDataUseCase.java
│   │       │                       │   └── out
│   │       │                       │       ├── UserRepositoryPort.java
│   │       │                       │       ├── UuidGeneratorPort.java
│   │       │                       │       ├── ClockPort.java
│   │       │                       │       ├── ReferenceDataPort.java
│   │       │                       │       └── PhoneValidationPort.java
│   │       │                       ├── model
│   │       │                       │   ├── command
│   │       │                       │   │   ├── CreateUserCommand.java
│   │       │                       │   │   ├── PatchUserCommand.java
│   │       │                       │   │   ├── ActivateUserCommand.java
│   │       │                       │   │   ├── DeactivateUserCommand.java
│   │       │                       │   │   └── DeleteUserCommand.java
│   │       │                       │   ├── query
│   │       │                       │   │   ├── GetUserQuery.java
│   │       │                       │   │   └── ListUsersQuery.java
│   │       │                       │   └── result
│   │       │                       │       ├── UserResult.java
│   │       │                       │       ├── PagedResult.java
│   │       │                       │       └── ReferenceDataResult.java
│   │       │                       ├── service
│   │       │                       │   ├── UserApplicationService.java
│   │       │                       │   └── ReferenceDataApplicationService.java
│   │       │                       └── mapper
│   │       │                           └── UserApplicationMapper.java
│   │       └── test
│   │           └── java
│   │               └── com
│   │                   └── by
│   │                       └── ecomm
│   │                           └── application
│   │                               ├── UserApplicationServiceTest.java
│   │                               └── ReferenceDataApplicationServiceTest.java
│   ├── by-ecomm-infrastructure
│   │   ├── build.gradle
│   │   └── src
│   │       ├── main
│   │       │   ├── java
│   │       │   │   └── com
│   │       │   │       └── by
│   │       │   │           └── ecomm
│   │       │   │               └── infrastructure
│   │       │   │                   ├── config
│   │       │   │                   │   ├── PersistenceConfig.java
│   │       │   │                   │   ├── ReferenceDataConfig.java
│   │       │   │                   │   └── PhoneConfig.java
│   │       │   │                   ├── persistence
│   │       │   │                   │   ├── entity
│   │       │   │                   │   │   └── UserEntity.java
│   │       │   │                   │   ├── repository
│   │       │   │                   │   │   └── UserJpaRepository.java
│   │       │   │                   │   ├── adapter
│   │       │   │                   │   │   └── UserRepositoryAdapter.java
│   │       │   │                   │   ├── mapper
│   │       │   │                   │   │   └── UserEntityMapper.java
│   │       │   │                   │   └── specification
│   │       │   │                   │       └── UserSpecifications.java
│   │       │   │                   ├── reference
│   │       │   │                   │   ├── ReferenceDataProvider.java
│   │       │   │                   │   ├── LocationReferenceData.java
│   │       │   │                   │   ├── PhoneDialingMetadata.java
│   │       │   │                   │   ├── CountryReference.java
│   │       │   │                   │   ├── CityReference.java
│   │       │   │                   │   ├── PostcodeReference.java
│   │       │   │                   │   └── adapter
│   │       │   │                   │       └── ReferenceDataAdapter.java
│   │       │   │                   ├── phone
│   │       │   │                   │   └── LibPhoneNumberAdapter.java
│   │       │   │                   ├── time
│   │       │   │                   │   └── SystemClockAdapter.java
│   │       │   │                   └── id
│   │       │   │                       └── UuidV7GeneratorAdapter.java
│   │       │   └── resources
│   │       │       ├── application.yml
│   │       │       ├── application-infrastructure.yml
│   │       │       ├── application-local.yml
│   │       │       ├── application-test.yml
│   │       │       ├── db
│   │       │       │   └── migration
│   │       │       │       └── V1__create_app_users.sql
│   │       │       └── reference-data
│   │       │           ├── countries.yml
│   │       │           ├── phone-dialing-metadata.yml
│   │       │           ├── locations-tr.yml
│   │       │           ├── locations-de.yml
│   │       │           ├── locations-es.yml
│   │       │           ├── locations-nl.yml
│   │       │           ├── locations-it.yml
│   │       │           ├── locations-fr.yml
│   │       │           ├── locations-gb.yml
│   │       │           └── locations-at.yml
│   │       └── test
│   │           └── java
│   │               └── com
│   │                   └── by
│   │                       └── ecomm
│   │                           └── infrastructure
│   │                               ├── persistence
│   │                               │   ├── UserRepositoryAdapterIT.java
│   │                               │   ├── UserEntityMappingIT.java
│   │                               │   ├── UserUniquenessConstraintIT.java
│   │                               │   └── UtcTimestampPersistenceIT.java
│   │                               └── support
│   │                                   └── PostgresContainerSupport.java
│   ├── by-ecomm-api
│   │   ├── build.gradle
│   │   └── src
│   │       ├── main
│   │       │   ├── java
│   │       │   │   └── com
│   │       │   │       └── by
│   │       │   │           └── ecomm
│   │       │   │               └── api
│   │       │   │                   ├── ByEcommApiApplication.java
│   │       │   │                   ├── config
│   │       │   │                   │   ├── ApiTimezoneConfig.java
│   │       │   │                   │   ├── JacksonConfig.java
│   │       │   │                   │   └── RequestIdFilter.java
│   │       │   │                   ├── controller
│   │       │   │                   │   ├── UserController.java
│   │       │   │                   │   └── ReferenceDataController.java
│   │       │   │                   ├── dto
│   │       │   │                   │   ├── request
│   │       │   │                   │   │   ├── CreateUserRequest.java
│   │       │   │                   │   │   ├── PatchUserRequest.java
│   │       │   │                   │   │   └── UserListRequest.java
│   │       │   │                   │   └── response
│   │       │   │                   │       ├── ApiResponse.java
│   │       │   │                   │       ├── PagingResponse.java
│   │       │   │                   │       ├── UserResponse.java
│   │       │   │                   │       └── ReferenceDataResponse.java
│   │       │   │                   ├── error
│   │       │   │                   │   ├── ProblemDetailsResponse.java
│   │       │   │                   │   └── GlobalExceptionHandler.java
│   │       │   │                   └── mapper
│   │       │   │                       └── ApiMapper.java
│   │       │   └── resources
│   │       │       ├── application.yml
│   │       │       ├── application-api.yml
│   │       │       ├── application-local.yml
│   │       │       └── application-test.yml
│   │       └── test
│   │           └── java
│   │               └── com
│   │                   └── by
│   │                       └── ecomm
│   │                           └── api
│   │                               ├── UserControllerTest.java
│   │                               ├── UserControllerIT.java
│   │                               ├── ReferenceDataControllerTest.java
│   │                               └── GlobalExceptionHandlerTest.java
│   └── by-ecomm-cli
│       ├── build.gradle
│       └── src
│           ├── main
│           │   ├── java
│           │   │   └── com
│           │   │       └── by
│           │   │           └── ecomm
│           │   │               └── cli
│           │   │                   ├── ByEcommCliApplication.java
│           │   │                   ├── config
│           │   │                   │   └── CliTimezoneConfig.java
│           │   │                   ├── command
│           │   │                   │   ├── RootCommand.java
│           │   │                   │   ├── user
│           │   │                   │   │   ├── UserCommand.java
│           │   │                   │   │   ├── CreateUserCommand.java
│           │   │                   │   │   ├── GetUserCommand.java
│           │   │                   │   │   ├── ListUsersCommand.java
│           │   │                   │   │   ├── UpdateUserCommand.java
│           │   │                   │   │   ├── ActivateUserCommand.java
│           │   │                   │   │   ├── DeactivateUserCommand.java
│           │   │                   │   │   └── DeleteUserCommand.java
│           │   │                   │   └── reference
│           │   │                   │       └── ReferenceDataCommand.java
│           │   │                   ├── formatter
│           │   │                   │   ├── UserCliFormatter.java
│           │   │                   │   ├── TableFormatter.java
│           │   │                   │   └── ErrorFormatter.java
│           │   │                   └── runner
│           │   │                       └── CliRunner.java
│           │   └── resources
│           │       ├── application.yml
│           │       ├── application-cli.yml
│           │       ├── application-local.yml
│           │       └── application-test.yml
│           └── test
│               └── java
│                   └── com
│                       └── by
│                           └── ecomm
│                               └── cli
│                                   └── command
│                                       ├── CreateUserCommandTest.java
│                                       ├── ListUsersCommandTest.java
│                                       ├── ReferenceDataCommandTest.java
│                                       └── CliExitCodeTest.java
├── .vscode
├── .gitattributes
└── .gitignore
```
