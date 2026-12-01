# Independent University, Bangladesh
## CSE309 Web Application & Internet
## Final Project Submission Report

**Project title:** Smart Campus Lost and Found
<br>**Student name:** Zarin Tabassum Medha
<br>**Student ID:** 2222497
<br>**Section:** 5
<br>**Team number:** Individual
<br>**Semester:** Autumn 2026
<br>**Submission date:** 28 November 2026
<br>**Submitted to:** Sayef Reyadh, Adjunct Lecturer, Department of Computer Science & Engineering
<br>**GitHub repository:** <https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found>
<br>**Vercel frontend:** <https://campus-lost-found-medha.vercel.app>

> **Evidence accuracy note (reviewed 1 December 2026):** This report distinguishes source-code implementation, executed automated tests, direct live HTTP verification, and available screenshot evidence. The three screenshot PDFs are committed on the remote `medha-frontend` branch: `users_ss.pdf` (10 pages), `admin_ss.pdf` (4 pages), and `Timestamps_and_Notes.pdf` (1 page). The separate `docs/PRD.md`, `docs/SRS.md`, and `docs/TDD.md` are present on remote `main` but are not in the local `medha-frontend` checkout reviewed here. Fourteen corresponding PNGs and a 7-minute-50.767-second demo recording are also present locally but are not committed on the feature branch. No account credentials or production database records are reproduced in this report.

## Table of Contents

- 1. Executive Summary
  - 1.1 Project overview
  - 1.2 What was built
  - 1.3 Live links and verification
- Part A. Product Requirements (PRD)
  - A1. Problem Statement
  - A2. Users and Roles
  - A3. Goals and Success Measures
  - A4. Scope and Non-Goals
  - A5. User Stories
- Part B. Software Requirements (SRS)
  - B1. Introduction
  - B2. Functional Requirements
  - B3. Non-Functional Requirements
  - B4. Roles and Permission Matrix
  - B5. Use Cases
  - B6. Acceptance Criteria
  - B7. Traceability Matrix
- Part C. Technical Design (TDD)
  - C1. Technology Stack
  - C2. System Architecture
  - C3. Backend and Frontend Structure
  - C4. Data Model
  - C5. API Design
  - C6. JWT Authentication Design
  - C7. RBAC Design
  - C8. Admin Dashboard Design
  - C9. Security Design and Threats
  - C10. Deployment on Vercel
  - C11. Testing
- Part D. Evidence: Screenshots of the Running Application
  - D1. Evidence availability
  - D2. User Side
  - D3. Security Behaviour
  - D4. Admin Dashboard
  - D5. Deployment and Tests
- Part E. Project Management and Conclusion
  - E1. How to Run and Test
  - E2. GitHub Work
  - E3. Limitations
  - E4. Future Work
  - E5. Sources, Libraries and Tools

## Status Definitions

| Status | Meaning |
|---|---|
| Implemented | Present in the application source and consistent with the repository state |
| Implemented and tested | Present in source and covered by an executed automated test |
| Partial | Some of the requested behaviour exists, but a required part is absent |
| Not implemented | No implementation for the requested behaviour was found |
| Evidence unavailable | The feature or result may exist in source, but direct screenshot, PDF, or live demonstration evidence was not found |
| Not verified | The implementation cannot be confirmed at runtime or against the production environment from the available evidence |

## List of Figures and Screenshots

| Number | Caption | Location/page status |
|---|---|---|
| Figure 1 | Use-case diagram | Embedded in Part B of this Markdown report; no separate final-report PDF was supplied |
| Figure 2 | System architecture | Embedded in Part C of this Markdown report; no separate final-report PDF was supplied |
| Figure 3 | Entity relationship diagram | Embedded in Part C of this Markdown report; no separate final-report PDF was supplied |
| Figure 4 | JWT/session sequence diagram | Embedded in Part C of this Markdown report; no separate final-report PDF was supplied |
| Figure 5 | Authorization flow | Embedded in Part C of this Markdown report; no separate final-report PDF was supplied |
| Figure 6 | Vercel deployment layout | Embedded in Part C of this Markdown report; no separate final-report PDF was supplied |
| S1 | Signup and login evidence | `users_ss.pdf`, pp. 7-8: login screen and success; registration/validation error not shown |
| S2 | Logged-in item page, search/filter, and report workflow | `users_ss.pdf`, pp. 1, 4, 10: item list/search/filter and report form |
| S3 | Profile and password-change attempt | `users_ss.pdf`, pp. 2-3: profile/password form; rejected wrong-password attempt not shown |
| S4 | Sessions list and revoke action | `users_ss.pdf`, p. 2: sessions and revoke control; revocation result not shown |
| S5 | Group members and owner/member permissions | No group-member view in the supplied PDFs or local screenshots |
| S6 | RBAC denial and HTTP 403 | Source/tests verify behaviour; no denial/Network-panel screenshot |
| S7 | Masked Authorization header and expired-token HTTP 401 | No corresponding screenshot |
| S8 | Refresh rotation and storage behaviour | Source/tests verify JSON refresh rotation; no corresponding screenshot |
| S9 | Banned user rejection | Source implements rejection; no dedicated live/test screenshot |
| S10 | Admin overview statistics | `admin_ss.pdf`, p. 4 |
| S11 | Admin user search, filters, and pagination | `admin_ss.pdf`, pp. 2-3: search/filter controls and page navigation; changing pages is not demonstrated |
| S12 | Admin user detail with sessions/activity | Not implemented; evidence unavailable |
| S13 | Ban action and resulting banned state | `admin_ss.pdf`, pp. 2-3: ban controls; no resulting banned-state or ban-reason field |
| S14 | Moderation list and bulk action | Not implemented; evidence unavailable |
| S15 | Activity/audit log and triggering events | `admin_ss.pdf`, p. 1: audit entries and export control |
| S16 | Failed logins by IP and account | `admin_ss.pdf`, p. 2: login-attempt cards with email/result/IP; no grouping/filtering |
| S17 | Downloaded/opened audit CSV | Export control visible on `admin_ss.pdf`, p. 1; downloaded-file evidence unavailable |
| S18 | Vercel production deployment and domain | `users_ss.pdf`, p. 5; timestamp notes identify the deployed domain; Vercel console screenshot unavailable |
| S19 | Vercel environment variable names | Evidence unavailable |
| S20 | Live API documentation | Not available: direct `/docs` check returned HTTP 404 |
| S21 | Automated test output | 10-test run executed 1 December 2026; no test-output screenshot |

# 1. Executive Summary

## 1.1 Project overview

Smart Campus Lost and Found is a campus-oriented web application for reporting and browsing lost or found items. Public visitors can search public, ungrouped reports. Authenticated users can maintain a profile and password, manage revocable sessions, report items, and participate in groups. Group owners and members receive fixed contextual permissions. Administrators can view platform totals, search and paginate users, change roles, ban or unban accounts, review login attempts and audit records, and export audit records as CSV.

**Technology stack:** React 19.3 and TypeScript 7 with Vite 8 for the frontend; FastAPI and SQLAlchemy for the backend; PostgreSQL-compatible persistence with psycopg; Pydantic and PyJWT for validation and token handling; Argon2 password hashing through `pwdlib`; Vercel for frontend/API routing.

## 1.2 What was built

- Registration, login, JWT access tokens, rotating refresh tokens, logout, sessions, profile updates, and password changes.
- System roles and reusable permission dependencies, item ownership checks, fixed group owner/member permissions, and private group-item visibility.
- Public browsing and signed-in item CRUD, text search, Lost/Found filtering, image-as-data-URL upload, and group-scoped reports.
- Group creation, settings, membership, member removal, and confirmed non-destructive archive.
- Admin statistics, user search/role/status filters and pagination, role changes, ban/unban actions, login-attempt display, audit-log display, and CSV export.
- SQLAlchemy startup table creation and a compatibility migration that adds a nullable `items.group_id` column while preserving existing rows.
- Automated in-memory SQLite API tests and a successful production frontend build.

Implementation gaps include a password pepper, HttpOnly refresh-cookie delivery, per-member configurable permissions, an admin user-detail page, admin session revocation, bulk actions, content moderation, audit filters, grouped security analytics, and several unimplemented instructor-sample features. These gaps are described in the relevant requirements rather than presented as complete.

## 1.3 Live links and verification

**Table 1. Project links and current verification**

| Resource | Link or status |
|---|---|
| GitHub repository | <https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found> |
| Production frontend | <https://campus-lost-found-medha.vercel.app> — direct HTTP check on 1 December 2026 returned 200 |
| API health | <https://campus-lost-found-medha.vercel.app/api/health> — direct HTTP check returned 200 |
| Items API | <https://campus-lost-found-medha.vercel.app/api/items> — direct HTTP check returned 200 |
| API documentation | <https://campus-lost-found-medha.vercel.app/docs> — direct HTTP check returned 404 |
| Demo recording | `project record/2026-11-28 22-36-21.mp4` — present locally; duration 7 minutes 50.767 seconds in the accompanying notes |
| Demo account credentials | Not reproduced; no repository or report source verifies approved production credentials |

# Part A. Product Requirements (PRD)

## A1. Problem Statement

The PRD identifies campus students and university staff/faculty as the target audience. These users need a practical way to report and find lost or found belongings. Informal messages and scattered posts make searching by item, location, description, or report date difficult. Group sharing also requires a clear distinction between public reports and reports visible only to a particular campus group.

The implemented application provides a single React interface and a persistent FastAPI API for public report browsing, authenticated account operations, group-scoped reports, and administrative oversight.

## A2. Users and Roles

**Table 2. Users and roles**

| Role | Who they are | Main tasks | Restrictions |
|---|---|---|---|
| Visitor | Not authenticated | Browse public ungrouped items; register or log in | Cannot create/edit/delete reports or access private groups |
| User | Authenticated account holder | Update profile/password; manage own sessions; create reports; create groups | Cannot edit/delete another user's ungrouped item or access a private group without ownership/membership |
| Group member | Owner/member membership row exists | View/create group items; edit/delete own group items | Cannot manage group settings/members or edit/delete another member's item |
| Group owner | `ItemGroup.owner_id` equals the account ID | Manage owned group settings/membership/items | No automatic access to private groups owned by another account |
| Admin | System `role = "admin"` | View totals/users/login attempts/audit records; export logs; change roles; ban/unban | No implicit private-group access; can ban another admin; cannot ban or demote self |

System roles (`user`, `admin`) and contextual group roles (`owner`, `member`) are separate concepts.

## A3. Goals and Success Measures

**Table 3. Goals and measures**

| ID | Goal | Measure and verified status |
|---|---|---|
| G-01 | Browsable reports | Implemented and live `/api/items` returned HTTP 200 |
| G-02 | Protected operations | Implemented and tested for missing, invalid/tampered, and expired access tokens |
| G-03 | Ownership and group boundaries | Implemented and covered by automated item/group tests |
| G-04 | Revocable sessions | Implemented and covered by refresh, logout, and revocation tests |
| G-05 | Administrative oversight | Core statistics, user management, login attempts, audit logs, and CSV export are implemented |
| G-06 | Public deployment | Frontend, health, and items endpoints returned HTTP 200 on 1 December 2026 |
| G-07 | Reproducible demo | Screenshot PDFs are on the remote feature branch and the recording/PNGs are local; approved account credentials and a final submitted report PDF are unavailable |

## A4. Scope and Non-Goals

**In scope**

- Account registration, login, profile/password management, access/refresh tokens, logout, and session management.
- Public and group-shared lost/found reports, search/filter, ownership restrictions, and image attachment.
- Fixed group owner/member permissions, membership management, settings, and confirmed archive.
- Admin totals, user filtering/pagination, role and ban controls, login attempts, audit logs, and CSV export.
- FastAPI, SQLAlchemy, PostgreSQL-compatible persistence, automated tests, and Vercel routing.

**Out of scope or not implemented**

- Password pepper; password reset and email verification.
- HttpOnly refresh-token cookies; refresh tokens are JSON responses stored in browser `localStorage`.
- Individual configurable group member permissions.
- Item ownership transfer.
- Admin user-detail activity/session views.
- Admin revocation of another user's sessions.
- Bulk admin or bulk moderation actions.
- Audit/action/date/actor filtering and IP/account grouping.
- Production database record inspection or secret disclosure.

**Assumptions and constraints**

- `VITE_API_URL` may be blank for same-origin Vercel `/api/*` routing.
- Backend configuration is supplied by environment variables.
- PostgreSQL compatibility is represented by SQLAlchemy and the psycopg driver; the live production schema and data were not inspected.
- Browser compatibility evidence is limited to the available 1920×1080 screenshots and recording.

## A5. User Stories

**Table 4. User stories**

| ID | User story | Status |
|---|---|---|
| US-01 | As a visitor, I want to register so that I can report items. | Implemented |
| US-02 | As a user, I want to log in and refresh my session. | Implemented and tested |
| US-03 | As a user, I want to update profile/password. | Implemented |
| US-04 | As a user, I want to review and revoke sessions. | Implemented and tested |
| US-05 | As a user, I want to create/search/filter lost/found reports. | Implemented |
| US-06 | As a user, I want to attach an image to a report. | Implemented; client-side base64 with 1 MB limit |
| US-07 | As a group owner, I want to add/remove members. | Implemented |
| US-08 | As a group member, I want to manage only my group reports. | Implemented and tested |
| US-09 | As a group owner, I want to manage group settings/items. | Implemented |
| US-10 | As a group owner, I want to confirm archive while preserving item rows. | Implemented and tested |
| US-11 | As an admin, I want platform statistics. | Implemented |
| US-12 | As an admin, I want to search/filter/paginate users. | Implemented |
| US-13 | As an admin, I want to change roles and ban/unban users. | Implemented; another admin may be banned |
| US-14 | As an admin, I want audit review and CSV export. | Implemented; no audit filters |

# Part B. Software Requirements (SRS)

## B1. Introduction

This section defines observable requirements and clearly separates implemented behaviour from partial, missing, and unverified features.

**Definitions**

| Term | Definition |
|---|---|
| JWT | Signed JSON Web Token used as a bearer credential |
| Access token | Short-lived JWT carrying `sub`, `role`, `sid`, `jti`, `iat`, and `exp` |
| Refresh token | Opaque random token exchanged for a new access/refresh pair |
| RBAC | Role-based access control combined with group ownership/membership checks |
| Audit log | Database record containing actor, action, target, details, and timestamp |

**References**

- RFC 7519: <https://www.rfc-editor.org/rfc/rfc7519>
- FastAPI: <https://fastapi.tiangolo.com/>
- SQLAlchemy: <https://docs.sqlalchemy.org/>
- React: <https://react.dev/>
- Vercel: <https://vercel.com/docs>
- Repository source and tests cited throughout this report

The concise [PRD](https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found/blob/main/docs/PRD.md), [SRS](https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found/blob/main/docs/SRS.md), and [TDD](https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found/blob/main/docs/TDD.md) are available on remote `main` (merged through PRs #2, #6, and #7); they are absent from this local feature-branch checkout. Their stated baseline scope is:

- **PRD:** campus students and staff/faculty report lost/found items, browse/search reports, and use authentication, roles, profile/post management, security, and deployment in the beta.
- **SRS:** item create/read/update/delete, registration/login, RBAC, and admin removal of inappropriate posts; it sets a target of API responses under two seconds.
- **TDD:** React/TypeScript, FastAPI/Python, SQLite or PostgreSQL, basic item CRUD routes, and an item schema containing a title, description, category, location, contact information, and creation timestamp.

This report retains the more detailed implemented-feature and gap analysis below. In particular, admin item permission exists for ungrouped items, but a moderation queue/UI and group-wide admin moderation are not implemented. The SRS response-time target has not been measured. The implementation uses field names `item_name` and `item_type`, stores contact and email separately, and includes a creation timestamp; this differs from the TDD's conceptual item schema.

The PRD's profile dashboard and own-post management scope is partly represented by the account profile/session view and owner controls on the shared item list; there is no separate dashboard limited to a user's posts.

## B2. Functional Requirements

**Table 5. Authentication requirements**

| ID | Requirement | Status and evidence |
|---|---|---|
| FR-AUTH-01 | Register valid users and reject duplicate email | Implemented |
| FR-AUTH-02 | Hash and verify passwords; return generic invalid credentials | Implemented with `pwdlib` Argon2; ordinary invalid credentials return 401 |
| FR-AUTH-03 | Use a separately managed password pepper | Not implemented |
| FR-AUTH-04 | Issue access JWT claims and enforce 1-15 minute lifetime | Implemented; 15-minute default |
| FR-AUTH-05 | Rotate refresh tokens and reject reuse | Implemented and tested; returned through JSON, not an HttpOnly cookie |
| FR-AUTH-06 | Revoke the corresponding session on logout | Implemented |
| FR-AUTH-07 | List/revoke only the user's own sessions | Implemented and tested |
| FR-AUTH-08 | Limit repeated failed logins and record outcomes | Implemented as five failures for one email within 15 minutes; not covered by the 10 automated tests |
| FR-AUTH-09 | Update profile/password after current-password verification | Implemented; incorrect current password returns 400 |
| FR-AUTH-10 | Reject missing/invalid/tampered/expired tokens | Implemented and tested |
| FR-AUTH-11 | Reject banned users on protected requests and refresh | Implemented in source; dedicated automated test not found |

**Table 6. RBAC requirements**

| ID | Requirement | Status and evidence |
|---|---|---|
| FR-RBAC-01 | Distinguish system and group roles | Implemented |
| FR-RBAC-02 | Validate protected operations on the backend | Implemented |
| FR-RBAC-03 | Owner/admin control over ungrouped item CRUD | Implemented and tested |
| FR-RBAC-04 | Authenticated creator becomes sole group owner | Implemented |
| FR-RBAC-05 | Owners/members may view/create group items | Implemented and tested |
| FR-RBAC-06 | Members edit/delete own group items only | Implemented and tested |
| FR-RBAC-07 | Owner manages any item/settings/membership | Implemented |
| FR-RBAC-08 | Assign individual member permissions | Not implemented |
| FR-RBAC-09 | Confirmed owner archive preserves item rows | Implemented and tested |
| FR-RBAC-10 | Protect admin ban/demotion rules | Partial: self-ban and self-demotion blocked; other admin can be banned/demoted |
| FR-RBAC-11 | No implicit admin access to private groups | Implemented |

**Table 7. Administration requirements**

| ID | Requirement | Status and evidence |
|---|---|---|
| FR-ADM-01 | Display platform totals | Implemented |
| FR-ADM-02 | Name/email search, role/status filters, pagination | Implemented; limit 1-100 |
| FR-ADM-03 | User detail with sessions/activity | Not implemented |
| FR-ADM-04 | Ban/unban and record action | Implemented; no ban reason field |
| FR-ADM-05 | Change system role and record action | Implemented |
| FR-ADM-06 | Admin revoke another user's session | Not implemented |
| FR-ADM-07 | Bulk admin actions and affected/skipped counts | Not implemented |
| FR-ADM-08 | Filtered content/group moderation and bulk actions | Partial: admin item permission allows ungrouped item management through the item API, but no moderation queue/UI or bulk actions exist; private group items remain membership-scoped |
| FR-ADM-09 | Filterable, paginated audit review | Partial: pagination only |
| FR-ADM-10 | Failed-login security view grouped/filterable by IP/account | Partial: records include email/IP but no grouping/filtering |
| FR-ADM-11 | Export audit logs to CSV | Implemented and test-verified |
| FR-ADM-12 | Record important account/item/group/admin events | Implemented across route actions; exhaustive event testing not present |

**Table 8. Domain requirements**

| ID | Requirement | Status and evidence |
|---|---|---|
| FR-DOMAIN-01 | Visitor browsing of public reports | Implemented |
| FR-DOMAIN-02 | Authenticated item creation with server-side creator | Implemented |
| FR-DOMAIN-03 | Creator edit/delete and unauthorized rejection | Implemented and tested |
| FR-DOMAIN-04 | Attach image no larger than 1 MB | Implemented as base64 in the browser |
| FR-DOMAIN-05 | Search name/location/description and Lost/Found filter | Implemented in frontend source |
| FR-DOMAIN-06 | Preserve group association and original creator | Implemented and tested |
| FR-DOMAIN-07 | Remove member access without deleting/transferring items | Implemented and tested |
| FR-DOMAIN-08 | Validate item/group input | Implemented using Pydantic and route checks |

## B3. Non-Functional Requirements

**Table 9. Non-functional requirements**

| ID | Area | Requirement | Status |
|---|---|---|---|
| NFR-01 | Security | Environment-provided signing secret of at least 32 characters | Implemented; value not disclosed |
| NFR-02 | Security | Generic invalid-credential response | Implemented for ordinary invalid credentials |
| NFR-03 | Security | Access lifetime from 1 through 15 minutes | Implemented |
| NFR-04 | Performance | API responses under two seconds, as specified by the SRS | Not measured; no response-time benchmark was run |
| NFR-05 | Usability | Responsive layouts and visible focus states | CSS evidence exists; cross-device manual verification unavailable |
| NFR-06 | Reliability | Loading/error feedback | Present in major flows; not systematically tested |
| NFR-07 | Reliability | Existing item rows survive migration | Tested using SQLite migration |
| NFR-08 | Maintainability | Centralized RBAC and automated tests | Implemented: `backend/rbac.py` and 10 tests |
| NFR-09 | Security | Production CORS excludes localhost origins | Implemented and unit-tested |
| NFR-10 | Performance | Admin user-list requests return no more than 100 users | Implemented; maximum limit validated in source |

## B4. Roles and Permission Matrix

**Table 10. Endpoint groups against roles**

| Endpoint/action | Visitor | User | Member | Owner | Admin without group membership |
|---|---|---|---|---|---|
| Health | Yes | Yes | Yes | Yes | Yes |
| Browse public items | Yes | Yes | Yes | Yes | Yes |
| Read private group items | No | No | Own groups | Owned groups | No |
| Registration/login | Yes | Yes | Yes | Yes | Yes |
| Profile/own sessions | No | Own account | Own account | Own account | Own account |
| Create ungrouped item | No | Yes | Yes | Yes | Yes |
| Edit/delete ungrouped item | No | Own item | Own item | Own item | Admin override |
| Create group | No | Yes | Yes | Yes | Yes |
| Create group item | No | No | Yes | Yes | No unless member/owner |
| Edit/delete group item | No | No | Own item | Any owned-group item | No unless member/owner |
| Manage group settings/archive/members | No | No | No | Own group | No unless owner |
| Admin statistics/users/logs/export | No | No | No | No | Yes |

**Table 11. Group permissions**

| Permission | Owner | Member |
|---|---|---|
| View active group items | Yes | Yes |
| Create group item | Yes | Yes |
| Edit/delete own item | Yes | Yes |
| Edit/delete another member's item | Yes | No |
| Change name/description | Yes | No |
| Add/remove members | Yes | No |
| Assign individual permission flags | Not implemented | Not implemented |
| Archive group | Yes, with confirmation | No |
| Transfer item creator | Not implemented | Not implemented |

**Table 12. Admin rules**

| Rule | Actual behavior |
|---|---|
| Cannot remove own admin role | Enforced |
| Cannot ban self | Enforced |
| Cannot ban another admin | Not enforced |
| Cannot demote another admin | Not enforced |
| Automatically bypasses private groups | No |
| Revokes another user's session | Not implemented |
| Separate super-admin role | Not implemented |

## B5. Use Cases

**Table 13. Use cases**

| ID/use case | Main flow | Alternative/error flow | Postcondition |
|---|---|---|---|
| UC-01 Login/refresh | Verify password; create server session; return access/refresh pair; refresh on 401 | Invalid 401; five failures 429; banned 403; invalid refresh 401 | Active or locally cleared session |
| UC-02 Create item | Validate data; check optional group permission; assign creator; save/audit | Invalid 422; missing/invalid token 401; inaccessible group 404/403 | Item row and audit event exist |
| UC-03 Manage membership | Owner checks email and uniqueness; add/remove membership and audit | Non-owner 403; unknown 404; duplicate/banned 409 | Membership changes only; item rows remain |
| UC-04 Denied item edit | Load item; check group role; compare creator for member | Outsider 404; unauthorized member 403 | Item unchanged |
| UC-05 Ban user | Admin selects target; self-ban check; set banned status/audit | Non-admin 403; missing 404; self-ban 400 | Target rejected on protected requests |
| UC-06 Audit/export | Admin requests paginated logs or CSV; backend applies admin dependency | Unauthenticated 401; non-admin 403 | Records displayed/exported |

**Use-case diagram (Figure 1)**

```mermaid
flowchart LR
  Visitor --> Public[Browse public reports]
  Visitor --> Account[Register or log in]
  User[Authenticated user] --> Profile[Manage profile and sessions]
  User --> OwnItem[Create and manage own reports]
  Owner[Group owner] --> OwnerGroup[Manage group settings and members]
  Owner --> OwnerItems[Manage all owned-group reports]
  Member[Group member] --> MemberView[View and create group reports]
  Member --> MemberItems[Manage own group reports]
  Admin --> Stats[View statistics and users]
  Admin --> Audit[Review/export audit logs]
```

## B6. Acceptance Criteria

**Table 14. Acceptance criteria**

| ID | Given | When | Then | Verification |
|---|---|---|---|---|
| AC-01 | Protected route, no bearer token | Request is sent | 401 | Automated |
| AC-02 | Modified or expired access token | `/api/me` is requested | 401 | Automated |
| AC-03 | Item belongs to another user | Unauthorized update/delete | 403 and unchanged | Automated |
| AC-04 | Member attempts to edit another member's item | Item update | 403 | Automated |
| AC-05 | User is outside a private group | Group item is requested | 404; no disclosure | Automated |
| AC-06 | Five failures for one email in 15 minutes | Another login attempt | 429 | Source implementation; no automated test |
| AC-07 | User is banned | Protected request or refresh | 403/no refreshed tokens | Source implementation; no dedicated test |
| AC-08 | Admin attempts self-ban | Ban endpoint | 400 | Source implementation; no dedicated test |
| AC-09 | Admin attempts to ban another admin | Ban endpoint | Requirement not met; current code permits it | Source finding |
| AC-10 | Owner archive without confirmation | `confirm:false` | 400; group remains | Automated |
| AC-11 | Removed member requests former group item | Request after removal | 404 and item row remains | Automated |
| AC-12 | Password changes with wrong current password | Password endpoint | 400; password unchanged | Source implementation |

## B7. Traceability Matrix

**Table 15. Requirements to implementation and tests**

| Requirement | Source/API | Test | Evidence |
|---|---|---|---|
| FR-AUTH-04/05/07/10 | `backend/auth.py`; refresh/logout/session routes | `test_refresh...`, `test_logout...`, `test_missing...` | 10 tests pass |
| FR-AUTH-11 | `rbac.py` `_authenticate`; `/api/refresh` | No dedicated banned-user test | Source only |
| FR-RBAC-03/06/11 | `rbac.py`; item/group routes | `test_role_and_item...`; `test_group_roles...` | Tested |
| FR-RBAC-09 | `DELETE /api/groups/{id}` | `test_archiving...` | Tested |
| FR-ADM-02 | `GET /api/admin/users` | `test_admin_user_filters...` | Tested |
| FR-ADM-11/12 | Audit/export routes | `test_failed_login...` | Tested |
| FR-DOMAIN-01/02/06/07 | Item and group routes | `test_group_roles...` | Tested |
| NFR-07 | `ensure_item_group_column()` | `test_existing_item_table...` | Tested |
| NFR-09 | `get_allowed_origins()` | `test_production_cors...` | Tested |

# Part C. Technical Design (TDD)

## C1. Technology Stack

**Table 16. Technology and responsibility**

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React 19.3, TypeScript 7, Vite 8 | Routing/views, forms, fetch calls, local token storage |
| API | FastAPI | HTTP routes, validation, dependency injection, OpenAPI |
| Database | SQLAlchemy 2 | Models, queries, transactions, startup table creation |
| Database service | PostgreSQL-compatible via psycopg | Production-compatible persistent storage |
| Passwords | `pwdlib[argon2]` | Password hashing and verification |
| JWT | PyJWT | Access token encoding/decoding and claim verification |
| Deployment | Vercel services | Same-origin `/api/*` rewrite, static frontend |

## C2. System Architecture

**Figure 2. System architecture**

```mermaid
flowchart LR
  Browser[React browser app] -->|HTTPS JSON| Rewrite[/api/* Vercel rewrite/]
  Rewrite --> FastAPI[FastAPI backend]
  FastAPI --> SQLAlchemy[SQLAlchemy ORM]
  SQLAlchemy --> Database[(PostgreSQL-compatible database)]
  Browser -->|VITE_API_URL optional| FastAPI
```

The frontend stores access token, refresh token, and session ID in `localStorage`. `authenticatedFetch()` attaches the access token, retries once after a 401 using the refresh endpoint, and clears local state if refresh fails.

## C3. Backend and Frontend Structure

**Backend**

- `backend/main.py`: application startup, API routes, audit logging, item/group/admin operations.
- `backend/auth.py`: password hashing, refresh-token generation, JWT creation/decoding.
- `backend/rbac.py`: authentication dependencies, role permissions, and group/item authorization.
- `backend/models.py`: SQLAlchemy entities.
- `backend/schemas.py`: Pydantic request/response schemas.
- `backend/database.py`: engine and database session setup.
- `backend/tests/test_sessions.py`: 10 in-memory SQLite tests.

**Frontend**

- `frontend/src/App.tsx`: application state, API calls, account, items, groups, sessions, and admin dashboard.
- `frontend/src/index.css`: layouts and responsive/focus styling.
- `frontend/vite.config.ts`: development proxy.
- `frontend/package.json`: React/Vite dependencies and build script.
- `vercel.json`: Vercel service roots and API/frontend rewrites.

## C4. Data Model

**Figure 3. Entity relationship diagram**

```mermaid
erDiagram
  USER ||--o{ ITEM : owns
  USER ||--o{ USER_SESSION : has
  USER ||--o{ LOGIN_ATTEMPT : generates
  USER ||--o{ AUDIT_LOG : actor
  USER ||--o{ ITEM_GROUP : owns
  USER ||--o{ GROUP_MEMBERSHIP : joins
  ITEM_GROUP ||--o{ GROUP_MEMBERSHIP : contains
  ITEM_GROUP ||--o{ ITEM : contains

  USER {
    int id PK
    string name
    string email UK
    string password_hash
    string role
    boolean is_banned
  }
  ITEM {
    int id PK
    string item_name
    string item_type
    string location
    string date
    text description
    text image
    int user_id FK
    int group_id FK
    datetime created_at
  }
  ITEM_GROUP {
    int id PK
    string name
    text description
    int owner_id FK
    datetime archived_at
  }
  USER_SESSION {
    int id PK
    int user_id FK
    string refresh_token_hash UK
    string access_token_jti
    datetime expires_at
  }
  AUDIT_LOG {
    int id PK
    int actor_id FK
    string action
    string target_type
    int target_id
  }
```

Database persistence is implemented. The production database contents and migrations were not inspected.

## C5. API Design

**Table 17. API routes**

| Route | Authentication | Main result |
|---|---|---|
| `POST /api/register` | Public | 201 user |
| `POST /api/login` | Public | 200 access/refresh/session pair |
| `POST /api/refresh` | Refresh token body | 200 rotated pair |
| `POST /api/logout` | Refresh token body | 200; server session revoked |
| `GET /api/sessions` | Current user | Own sessions |
| `DELETE /api/sessions/{id}` | Session owner | 200 or 404 |
| `GET/PATCH /api/me` | Current user | Profile read/update |
| `POST /api/me/password` | Current user | 400 on wrong password; 200 on success |
| `POST/GET/PATCH/DELETE /api/groups` | User/owner/member rules | Group lifecycle |
| `GET/POST/DELETE /api/groups/{id}/members` | Owner for mutation; owner/member for reading | Membership lifecycle |
| `GET/POST/PUT/DELETE /api/items` | Optional/public read; protected mutation | Item CRUD |
| `GET /api/admin/stats` | Admin | Platform totals |
| `GET/PATCH /api/admin/users` | Admin | User list/role/ban/unban |
| `GET /api/admin/login-attempts` | Admin | Bounded-paged records |
| `GET /api/admin/audit-logs` | Admin | Bounded-paged records |
| `GET /api/admin/audit-logs/export` | Admin | CSV download |

## C6. JWT Authentication Design

**Figure 4. JWT and session sequence**

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  participant D as Database

  B->>A: Email/password
  A->>D: Verify hash and create session
  A-->>B: Access JWT + opaque refresh token + session ID
  B->>A: Bearer access JWT
  A->>D: Verify session, JTI, expiry, ban status
  A-->>B: Protected response or 401/403
  B->>A: Rotating refresh token
  A->>D: Verify hash and ban/session state
  A-->>B: New access JWT and refresh token
```

Only refresh-token hashes are stored. Access tokens contain `sub`, `role`, `sid`, `jti`, `iat`, and `exp`. Logout and individual revocation set `revoked_at`; refresh updates the stored hash, JTI, and expiry. A role claim is not the sole authorization source: database user role and session state are checked.

## C7. RBAC Design

**Figure 5. Authorization flow**

```mermaid
flowchart TD
  Request[Incoming request] --> Bearer{Bearer and session valid?}
  Bearer -->|No| R401[401 Unauthorized]
  Bearer -->|Yes| Banned{User banned?}
  Banned -->|Yes| R403[403 Forbidden]
  Banned -->|No| Operation{Operation type?}
  Operation -->|Admin| AdminPerm{admin:access?}
  Operation -->|Ungrouped item| Owner{Owner or admin?}
  Operation -->|Group| GroupRole{Owner or member?}
  AdminPerm -->|No| R403
  Owner -->|No| R403
  GroupRole -->|No| R404[R404 hide private group]
  AdminPerm -->|Yes| Allow[Allow]
  Owner -->|Yes| Allow
  GroupRole -->|Permission in role| Allow
  GroupRole -->|Permission absent| R403
```

Ungrouped public-item reads are anonymous; mutations require authentication and ownership/admin permission. Private group reads/mutations require active owner/member status and the appropriate named permission.

## C8. Admin Dashboard Design

The UI loads statistics, users, login attempts, and audit logs in a single admin refresh. User search and role/banned-status controls call `/api/admin/users`; pages contain 20 records. Login attempts and audit logs use the bounded `skip` and `limit` parameters. CSV export builds `audit_logs.csv` in the browser from the all-record API response.

Not implemented: user-detail view, admin cross-user session revocation, bulk actions, moderation, audit filters, and grouped security analytics.

## C9. Security Design and Threats

**Table 18. Security controls and limitations**

| Risk | Control | Limitation/evidence |
|---|---|---|
| Weak passwords | Minimum 8 characters and Argon2 hashing | No pepper |
| Invalid JWT | Signed JWT using the configured algorithm (HS256 by default), with required claims and expiry | Access lifetime 1-15 minutes |
| Stolen refresh token | Hash at rest and rotating/revocable sessions | Token also stored in `localStorage`; HttpOnly cookie absent |
| Session reuse | JTI and session record must match | Rotation rejects the old refresh token |
| Banned account | Authentication and refresh checks reject banned users | Dedicated test and live screenshot unavailable |
| Brute force | Five failures per email within 15 minutes return 429 | Source-based only; no IP-based limit |
| Unauthorized item/group access | Backend dependencies and owner/group checks | Frontend restrictions are not trusted alone |
| CORS misuse | Configured origins; production excludes localhost | Unit-tested; live CORS screenshot unavailable |
| Secret exposure | Secrets in environment variables | Example environment files contain example variable names only; no repository-wide secret scan |

## C10. Deployment on Vercel

**Figure 6. Vercel service layout**

```mermaid
flowchart LR
  Domain[campus-lost-found-medha.vercel.app] --> Frontend[Vite frontend service]
  Domain -->|/api/*| Backend[FastAPI backend service]
  Backend --> Env[Environment variables]
  Backend --> DB[(Configured database)]
```

`vercel.json` declares separate `backend` and `frontend` services and rewrites `/api/(.*)` to FastAPI. The frontend uses same-origin `/api/*` calls when `VITE_API_URL` is blank. Direct checks on 1 December 2026 returned 200 for `/`, `/api/health`, and `/api/items`; `/docs` returned 404. Production deployment status and environment values cannot be independently inferred beyond these HTTP responses.

## C11. Testing

The backend suite was executed on 1 December 2026 with the repository virtual environment:

```text
Ran 10 tests in 4.739s
OK
```

**Table 19. Automated test inventory**

| Test | Behavior |
|---|---|
| `test_production_cors_excludes_local_origins` | Production CORS filtering |
| `test_existing_item_table_migration_preserves_rows` | Nullable migration compatibility |
| `test_missing_invalid_and_expired_access_tokens_return_401` | Access-token rejection |
| `test_refresh_rotates_tokens_and_invalidates_previous_access` | Refresh rotation/reuse rejection |
| `test_logout_and_session_revocation_invalidate_access` | Logout/revoke invalidation |
| `test_failed_login_is_included_in_admin_audit_csv` | Failed login and CSV export |
| `test_admin_user_filters_and_pagination` | Admin user search/filter/pagination |
| `test_role_and_item_ownership_permissions` | Role and ungrouped item boundaries |
| `test_group_roles_visibility_membership_and_item_preservation` | Group visibility, permissions, removal |
| `test_archiving_group_requires_confirmation_and_preserves_items` | Archive confirmation and row preservation |

The frontend production build was executed successfully:

```text
tsc && vite build
✓ built in 296ms
```

No dedicated test was found for rate limiting, banned-user rejection, self-ban, password mismatch, or several gaps. No browser automation or browser-console capture was executed as part of this report revision.

# Part D. Evidence: Screenshots of the Running Application

## D1. Evidence availability

The remote `medha-frontend` branch contains [users_ss.pdf](./users_ss.pdf) (10 pages), [admin_ss.pdf](./admin_ss.pdf) (4 pages), and [Timestamps_and_Notes.pdf](./Timestamps_and_Notes.pdf) (1 page). The notes document a 7-minute-50.767-second source recording and state that the screenshots are 1920×1080 frames. Fourteen corresponding PNGs and a demo recording are present in the local workspace but are untracked there; the PDFs are the versioned evidence. The supplied PDFs do not cover every S1-S21 requirement. Page numbers below refer to the screenshot PDFs, not to this Markdown report.

## D2. User Side

### S1: Signup and login — partially available

`users_ss.pdf` p. 7 shows the login page, and p. 8 shows the successful-login popup. The timestamp notes place these frames at 00:02:17 and 00:02:40 respectively. The login page includes a Register control, but no completed registration or validation-error submission is shown.

### S2: Item browsing and report workflow — available

`users_ss.pdf` p. 4 (00:03:25) shows the recent lost/found list, search field, Lost/Found selector, and item details. Pages 1 (00:03:30) and 10 (00:04:00) show the report form fields, group selector, image upload, and submit control.

### S3: Profile and password — partial

`users_ss.pdf` p. 3 (00:04:38) shows profile information; p. 2 (00:05:04) shows the change-password form. No incorrect-current-password rejection response is captured.

### S4: Sessions — partial

`users_ss.pdf` p. 2 (00:05:04) shows session entries and a Revoke session button. A revocation action and resulting 401/logout effect are not visible.

### S5: Groups — evidence unavailable

The report form contains a Share with group selector (`users_ss.pdf`, p. 10), but no separate group-members view or recording excerpt is available. Source and tests verify owner/member and membership behaviour; no visual record of member roles or individually configurable permissions is present.

## D3. Security Behaviour

### S6/S7/S8/S9 — evidence unavailable or source-only

- S6: item/group/RBAC denial is tested; HTTP 403 UI and Network panel evidence is unavailable.
- S7: missing/tampered/expired-token behaviour is implemented/tested; a masked Authorization header and expired-token screenshot is unavailable.
- S8: refresh rotation is implemented/tested and stores tokens in `localStorage`; no HttpOnly-cookie behaviour exists, and no refresh screenshot is available.
- S9: banned login/protected/refresh rejection is implemented in source; no dedicated test or screenshot is available.

## D4. Admin Dashboard

### S10: Overview statistics — available

`admin_ss.pdf` p. 4 (00:05:33) shows the Admin Dashboard and Platform Statistics cards: 2 total users, 2 total items, 1 administrator, 0 banned users, 1 lost item, and 1 found item in the displayed demo state.

### S11: User management — available/partial

`admin_ss.pdf` p. 3 (00:06:07) shows name/email search, All Roles and All Statuses filters, user cards, role selectors, and Ban User controls. Page 2 shows Previous/Page 1/Next controls; a page transition is not demonstrated.

### S12: User detail — not implemented

No user-detail endpoint or UI exists. S12 cannot be supplied truthfully.

### S13: Ban/unban — partial

Ban User controls are visible in `admin_ss.pdf`, pp. 2-3. There is no reason field or resulting banned-state frame, and the backend stores no ban reason.

### S14: Moderation/bulk actions — not implemented

No moderation or bulk-action implementation or screenshot is present.

### S15: Audit log — available

`admin_ss.pdf` p. 1 (00:06:37) shows audit cards, actions including `USER_LOGIN` and `USER_LOGOUT`, actor/target data, details, timestamps, and an export control. It does not show audit filters or a completed file download.

### S16: Login attempts — partial

`admin_ss.pdf` p. 2 (00:06:27) shows login-attempt cards with email, result, user ID, IP, and time. It is not a grouped or filterable security analytics view.

### S17: CSV export — source/test evidence only

The export endpoint and browser download function are implemented, and the audit CSV test passes. A downloaded/opened file screenshot is unavailable.

## D5. Deployment and Tests

### S18: Live deployment — partial

The timestamp notes identify `users_ss.pdf` p. 5 (00:00:03) as the logged-in homepage and state that its address bar shows `campus-lost-found-medha.vercel.app`. Direct HTTP verification on 1 December 2026 confirmed 200 for `/`, `/api/health`, and `/api/items`. A Vercel deployment-console screenshot is unavailable.

### S19: Environment variables — evidence unavailable

No screenshot or secret values are present. Variable names are documented from repository configuration examples, not from a Vercel console capture.

### S20: API documentation — not available

The direct `/docs` endpoint returned HTTP 404 on 1 December 2026. The FastAPI framework may expose docs when served by the backend directly, but same-origin Vercel documentation was not verified.

### S21: Automated tests — executed, screenshot unavailable

The 10 backend tests passed locally in 4.739 seconds. The frontend build passed. These results are implementation evidence, not a captured screenshot.

# Part E. Project Management and Conclusion

## E1. How to Run and Test

**Backend**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m unittest discover -s tests -v
```

Set `DATABASE_URL`, `JWT_SECRET_KEY`, and optional token lifetime settings in the local environment. `JWT_SECRET_KEY` must contain at least 32 characters.

**Frontend**

```powershell
cd frontend
npm install
npm run build
npm run dev
```

Leave `VITE_API_URL` blank for the local Vite proxy or same-origin Vercel API rewrite.

## E2. GitHub Work

**Table 20. GitHub pull requests and merge status**

| Pull request | Status | Verified purpose |
|---|---|---|
| PR #2 | Closed and merged | Documentation PRD |
| PR #4 | Closed and merged | Item CRUD operations |
| PR #5 | Closed and merged | Frontend |
| PR #6 | Closed and merged | SRS documentation |
| PR #7 | Closed and merged | TDD documentation |

There are no open pull requests according to the GitHub data inspected on 1 December 2026.

**Table 21. Issues**

| Issue | Status | Verified purpose |
|---|---|---|
| Issue #1 | Closed | PRD/SRS/TDD documentation |
| Issue #3 | Closed | Complete item CRUD |

There are no open issues according to the GitHub data inspected on 1 December 2026.

**Commits**

- The latest main-branch commit returned by GitHub was `6729feca66d68...`, titled “Update FINAL_REPORT.md,” dated 30 November 2026.
- Local `git log` also showed recent commits `933b3c5`, `0e8e7e6`, `9c8f6dc`, and `373d1bf`.
- Commit `3791abc` is the merged commit for PR #4.
- The report must not imply that any commit other than those verified above introduced a feature unless the commit diff confirms it.

## E3. Limitations

The implementation is substantial but does not satisfy every advanced instructor-sample feature. The principal limitations are:

1. Refresh tokens are in `localStorage`, not Secure HttpOnly cookies.
2. No password pepper, password reset, or email verification is implemented.
3. Group permissions are fixed by owner/member rather than configurable per member.
4. Admins cannot view one user's detail, sessions, or activity history.
5. Admin cross-user session revocation is absent.
6. Bulk administration/moderation and affected/skipped counts are absent.
7. Audit lists lack filters; login-attempt records lack grouping/filtering.
8. An admin may ban or demote another admin.
9. Live production database contents and Vercel environment values were not inspected.
10. The screenshot PDFs are committed on `medha-frontend`, while PRD/SRS/TDD are on `main`; the documentation files are not included in the local feature-branch checkout. A separate final-report PDF is not available.

## E4. Future Work

Future implementation should prioritize:

- Secure HttpOnly refresh cookies, CSRF protection, and token rotation telemetry.
- Password pepper, password recovery, email verification, and MFA.
- A dedicated user-detail and cross-user session administration view.
- Configurable group permissions or a documented fixed-permission model.
- Audit and login-attempt filters, grouping, and exports.
- Bulk moderation with affected/skipped reporting.
- Admin safety rules preventing one admin from banning or demoting another admin.
- Explicit deployment/CORS/secret configuration checks.
- Browser, network, mobile, and accessibility automation.
- Realistic seed/demo data with approved test accounts held outside source control.

## E5. Sources, Libraries and Tools

**Table 22. Sources, libraries, and tools**

| Item | Purpose | Version/status |
|---|---|---|
| React | Frontend UI | 19.3.0 in package manifest |
| React DOM | Browser rendering | 19.3.0 in package manifest |
| Vite | Frontend build/development | 8.3.2 |
| TypeScript | Frontend typing | 7.0.2 |
| FastAPI | Backend framework | 0.141.1 or newer in dependency constraint |
| SQLAlchemy | ORM | 2.x or newer in dependency constraint |
| psycopg | PostgreSQL driver | 3.2 or newer in dependency constraint |
| PyJWT | JWT operations | 2.10.0 or newer |
| `pwdlib[argon2]` | Password hashing | 0.4.2 or newer |
| Pydantic | Request/response schemas | Provided by FastAPI |
| Python `unittest` | Backend test runner | Standard library |
| Vercel | Frontend/API deployment | Live endpoints verified |
| Git and GitHub | Source control and project history | Verified pull requests/issues/commits |
| Browser screenshots | Running UI evidence | Screenshot PDFs versioned on `medha-frontend`; 14 corresponding PNGs and the demo recording are local workspace files |
| Browser developer tools | Intended for network/token evidence | Evidence unavailable for the 21-item capture |

## Conclusion

Smart Campus Lost and Found is an implemented full-stack application with persistent item/group data, authentication, session rotation/revocation, role and group authorization, administrative controls, audit logging, and CSV export. The strongest verified evidence is the source implementation, 10 passing backend tests, successful frontend build, screenshot PDFs on the remote feature branch, 14 corresponding local PNGs, the local demo recording, and direct 200 responses for the live frontend, health endpoint, and item endpoint.

The report does not claim that every advanced requirement or requested screenshot is complete. Missing implementation is identified, and evidence that could not be found is marked unavailable. `/docs` returned 404 in a direct live check; the screenshot PDFs are available on the feature branch, while PRD/SRS/TDD are available on `main` but absent from the local feature-branch checkout. Production database/environment contents were not inspected.
