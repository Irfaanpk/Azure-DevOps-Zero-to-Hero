# 1. Azure DevOps Processes and Communications

Azure DevOps Processes and Communications focuses on improving collaboration, planning, work tracking, documentation, feedback mechanisms, and communication throughout the software development lifecycle.

This module explains how organizations use Azure DevOps and GitHub to establish efficient software delivery processes.

---

## 1.1 Flow of Work

### Introduction to Azure DevOps

Azure DevOps is a Microsoft platform that provides integrated services for planning, developing, building, testing, and deploying software applications.

It supports collaboration between development, operations, security, testing, and business teams.

### Azure DevOps Services

| Service | Purpose |
|---|---|
| Azure Boards | Project planning and work tracking |
| Azure Repos | Source code management |
| Azure Pipelines | CI/CD automation |
| Azure Test Plans | Manual and exploratory testing |
| Azure Artifacts | Package and dependency management |

### Azure DevOps Services vs Azure DevOps Server

| Feature | Azure DevOps Services | Azure DevOps Server |
|---|---|---|
| Hosting | Microsoft Cloud | Self-hosted |
| Maintenance | Microsoft-managed | Customer-managed |
| Infrastructure | Not required | Required |
| Updates | Microsoft-managed | Administrator-managed |
| Accessibility | Internet-based | Depends on network configuration |

This repository primarily focuses on Azure DevOps Services.

### Azure DevOps Architecture

```text
Azure DevOps Organization
│
├── Project A
│   ├── Teams
│   ├── Boards
│   ├── Repositories
│   ├── Pipelines
│   ├── Test Plans
│   └── Artifact Feeds
│
└── Project B
    ├── Teams
    ├── Boards
    ├── Repositories
    └── Pipelines
```

#### Organization

An organization is the top-level management boundary in Azure DevOps Services.

It contains:

- Projects
- Users and security groups
- Agent pools
- Organization policies
- Extensions
- Billing configurations

#### Project

A project is a logical workspace for managing an application, product, or business initiative.

It contains repositories, pipelines, work items, teams, dashboards, and documentation.

#### Team

A team represents a group of users responsible for delivering specific features or managing an application.

Each team can maintain its own boards, backlogs, sprints, dashboards, and capacity configurations.

### Flow of Work

Flow of Work represents how a business requirement progresses from initial planning to production delivery.

```mermaid
flowchart TD
    A[Business Requirement] --> B[Planning]
    B --> C[Development]
    C --> D[Code Review]
    D --> E[Build and Test]
    E --> F[Security Validation]
    F --> G[Deployment]
    G --> H[Monitoring]
    H --> I[Feedback]
    I --> B
```

| Stage | Azure DevOps Service |
|---|---|
| Planning | Azure Boards |
| Development | Azure Repos |
| Code Review | Pull Requests |
| Build | Azure Pipelines |
| Testing | Azure Pipelines and Test Plans |
| Packaging | Azure Artifacts |
| Deployment | Azure Pipelines |
| Monitoring | Azure Monitor |
| Feedback | Azure Boards |

### Value Stream Mapping

Value Stream Mapping (VSM) is a technique used to visualize the activities involved in delivering value to customers.

It helps identify:

- Process bottlenecks
- Unnecessary activities
- Manual approval delays
- Long waiting periods
- Inefficient handoffs
- Opportunities for automation

Example:

| Activity | Processing Time | Waiting Time |
|---|---:|---:|
| Planning | 2 hours | 4 hours |
| Development | 8 hours | 0 hours |
| Code Review | 1 hour | 6 hours |
| Testing | 2 hours | 2 hours |
| Deployment | 30 minutes | 3 hours |

In this example, code review introduces a significant delay.

The organization can improve delivery by implementing smaller pull requests, automated validation, and faster review processes.

### Continuous Integration, Delivery and Deployment

| Practice | Purpose |
|---|---|
| Continuous Integration | Automatically validate frequently integrated code changes |
| Continuous Delivery | Keep validated application changes ready for production deployment |
| Continuous Deployment | Automatically deploy changes that pass all required validation |

Continuous Delivery may include manual production approval, whereas Continuous Deployment does not require manual release approval.

---

## 1.2 GitHub Flow

GitHub Flow is a lightweight branching workflow designed for collaborative development and frequent software releases.

The methodology can be implemented using GitHub, Azure Repos, and other Git-based platforms.

### GitHub Flow Lifecycle

```mermaid
flowchart TD
    A[Main Branch] --> B[Create Feature Branch]
    B --> C[Develop and Commit]
    C --> D[Create Pull Request]
    D --> E[Review and Validate]
    E --> F{Approved?}
    F -->|No| C
    F -->|Yes| G[Merge into Main]
    G --> H[Deploy]
    H --> I[Delete Feature Branch]
```

### Main Branch

The main branch contains the stable and deployable version of the application.

Direct commits to the main branch should generally be restricted in production environments.

### Feature Branch

Developers create separate branches for implementing features, fixing bugs, or making improvements.

Examples:

```text
feature/login-page
feature/payment-integration
bugfix/login-error
hotfix/payment-failure
```

### Pull Request

A pull request allows developers to propose changes from a source branch into a target branch.

Pull requests support:

- Code reviews
- Developer discussions
- Automated validation
- Security checks
- Work item linking
- Approval requirements
- Merge conflict resolution

### Branch Protection

Branch protection prevents unauthorized or unvalidated changes from entering important branches.

Azure Repos branch policies include:

- Minimum reviewer requirements
- Build validation
- Linked work item checks
- Comment resolution
- Required reviewers
- Merge type restrictions
- External status checks

GitHub provides branch protection rules and repository rulesets for similar purposes.

### Branching Strategy Comparison

| Feature | GitHub Flow | GitFlow | Trunk-Based Development |
|---|---|---|---|
| Permanent Branches | Main | Main and Develop | Main |
| Feature Branches | Short-lived | Often longer-lived | Very short-lived or none |
| Release Branches | Not required | Commonly used | Optional |
| Complexity | Low | High | Low |
| Release Frequency | Frequent | Scheduled | Very frequent |
| CI/CD Compatibility | Excellent | Supported | Excellent |

Detailed Git commands, branching strategies, and repository policies will be covered in Module 2.

---

## 1.3 Feedback Cycles and Notifications

A feedback cycle is the process of collecting information from development, testing, deployment, monitoring, and customer interactions to continuously improve software delivery.

### Feedback Cycle

```mermaid
flowchart TD
    A[Develop] --> B[Test]
    B --> C[Deploy]
    C --> D[Monitor]
    D --> E[Collect Feedback]
    E --> F[Create Work Items]
    F --> A
```

### Types of Feedback

| Feedback Type | Example |
|---|---|
| Development Feedback | Pull request review comments |
| Build Feedback | Pipeline build failures |
| Testing Feedback | Failed test cases |
| Security Feedback | Vulnerability detection |
| Deployment Feedback | Deployment success or failure |
| Operational Feedback | Application monitoring alerts |
| Customer Feedback | Feature requests and reported issues |

### Azure DevOps Notifications

Azure DevOps provides event-based notifications that inform users and teams about important activities.

Common notification events include:

- Work item creation
- Work item assignment
- Work item updates
- Pull request creation
- Pull request updates
- Code review requests
- Build completion
- Build failure
- Deployment completion
- Deployment failure

### Notification Scope

| Scope | Purpose |
|---|---|
| Personal | Notifications for individual users |
| Team | Notifications for team members |
| Project | Notifications associated with a project |
| Organization | Centrally managed notification subscriptions |

### Notification Channels

Notifications and feedback can be delivered through:

- Email
- Microsoft Teams integrations
- Service Hooks
- Webhooks
- External monitoring platforms
- Incident management platforms

### Benefits of Feedback Cycles

- Faster issue identification
- Improved collaboration
- Reduced recovery time
- Improved application quality
- Continuous process improvement
- Increased visibility into delivery activities

Notifications should be configured carefully to avoid alert fatigue.

---

## 1.4 Work Tracking

Work tracking is the process of planning, assigning, monitoring, and managing software development activities.

Azure Boards provides work tracking capabilities for Agile software development.

### Azure Boards Processes

Azure DevOps provides four default work item processes.

| Process | Work Item Types | Best Suited For |
|---|---|---|
| Basic | Epic, Issue, Task | Small teams and simple projects |
| Agile | Epic, Feature, User Story, Task, Bug | Agile development teams |
| Scrum | Epic, Feature, Product Backlog Item, Task, Bug | Scrum teams |
| CMMI | Epic, Feature, Requirement, Task, Bug, Change Request, Risk | Formal and regulated environments |

### Agile Work Item Hierarchy

```text
Epic
│
└── Feature
    │
    └── User Story
        │
        ├── Task
        └── Task
```

Bugs can be managed at the requirement or task level depending on team configuration.

### Epic

An Epic represents a large business objective that may require multiple features.

Example:

```text
Develop Ecommerce Platform
```

### Feature

A Feature represents a major application capability.

Example:

```text
Customer Authentication
```

### User Story

A User Story describes a requirement from the end user's perspective.

Example:

```text
As a customer, I want to log in to my account
so that I can view my previous orders.
```

### Task

A Task represents a specific implementation activity.

Examples:

```text
Develop login page
Configure authentication API
Implement password validation
```

### Bug

A Bug represents a defect or unexpected application behavior.

Example:

```text
Login page returns HTTP 500 after authentication.
```

### Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied before a work item is considered complete.

Example:

```text
- Users must be able to enter their email and password.
- Invalid credentials must display an error.
- Successful authentication must redirect users.
```

### Azure Boards Components

| Component | Purpose |
|---|---|
| Work Items | Create and manage individual requirements |
| Boards | Visualize work using Kanban |
| Backlogs | Prioritize upcoming development activities |
| Sprints | Manage work within fixed iterations |
| Queries | Filter and retrieve work items |
| Delivery Plans | Visualize planned work across teams |

### Area Paths

Area Paths categorize work items based on applications, components, departments, or teams.

Example:

```text
Ecommerce-DevOps
├── Frontend
├── Backend
├── Infrastructure
└── Security
```

### Iteration Paths

Iteration Paths organize work into time-based development cycles.

Example:

```text
Ecommerce-DevOps
├── Sprint 1
├── Sprint 2
└── Sprint 3
```

### Kanban Boards

Kanban boards visualize the progress of work items.

A typical Agile workflow is:

```text
New → Active → Resolved → Closed
```

Board columns can be customized based on team requirements.

### Work in Progress Limits

Work in Progress (WIP) limits restrict the number of work items being processed simultaneously.

Benefits include:

- Reduced multitasking
- Improved team focus
- Faster work completion
- Easier bottleneck identification

### Sprint Planning

A sprint is a fixed development period during which a team completes selected work items.

Sprint planning includes:

- Selecting backlog items
- Estimating work
- Assigning tasks
- Configuring team capacity
- Tracking remaining work

### Capacity Planning

Capacity planning determines how much work a team can realistically complete during a sprint.

It considers:

- Working hours
- Team member availability
- Holidays
- Planned leave
- Assigned activities

### GitHub Issues and Projects

GitHub Issues provides issue tracking for repositories.

GitHub Projects provides flexible planning and work tracking capabilities.

Features include:

- Issues
- Labels
- Milestones
- Assignees
- Custom fields
- Board views
- Table views
- Roadmap views
- Workflow automation

| Azure Boards | GitHub |
|---|---|
| Work Items | Issues |
| Kanban Boards | Project Board View |
| Backlogs | Project Table View |
| Iterations | Iteration Fields |
| Tags | Labels |
| Delivery Plans | Roadmap View |

Organizations can use Azure Boards, GitHub Projects, or integrate both platforms based on their requirements.

---

## 1.5 Traceability

Traceability is the ability to track a business requirement throughout the software development lifecycle.

It establishes relationships between planning, source code, builds, testing, releases, and deployments.

### End-to-End Traceability

```mermaid
flowchart TD
    A[Business Requirement] --> B[Work Item]
    B --> C[Git Branch]
    C --> D[Commit]
    D --> E[Pull Request]
    E --> F[Pipeline Build]
    F --> G[Artifact]
    G --> H[Deployment]
```

### Work Item Relationships

Azure Boards supports different types of work item links.

| Link Type | Purpose |
|---|---|
| Parent | Connect a work item to its parent |
| Child | Connect a work item to its children |
| Related | Associate related work items |
| Predecessor | Identify work that should happen first |
| Successor | Identify dependent future work |
| Duplicate | Identify duplicate work items |

### Development Links

Work items can also be linked to:

- Git branches
- Git commits
- Pull requests
- Builds
- Test cases
- External GitHub development activities

Deployment visibility depends on the pipeline and environment integration used.

### Azure Repos Commit Linking

Azure Repos supports linking work items through commit messages.

Example:

```bash
git commit -m "Implement login page #123"
```

Here, 123 represents the Azure Boards work item ID.

The association depends on the repository integration and work item linking configuration.

### GitHub Commit Linking

When Azure Boards is connected to GitHub, the AB# syntax can associate GitHub development activities with Azure Boards work items.

Example:

```bash
git commit -m "Implement login page AB#123"
```

The same reference can be included in a GitHub pull request description.

### Benefits of Traceability

- Improved auditing
- Requirement visibility
- Easier troubleshooting
- Release accountability
- Change management
- Compliance reporting
- Identification of deployed changes

---

## 1.6 DevOps Metrics, Dashboards and Queries

DevOps metrics help organizations evaluate software delivery performance, operational stability, and development efficiency.

### Flow Metrics

| Metric | Purpose |
|---|---|
| Lead Time | Time from work item creation to completion |
| Cycle Time | Time from starting work to completion |
| Throughput | Number of completed work items during a period |
| Work in Progress | Number of work items currently being processed |
| Velocity | Amount of estimated work completed during an iteration |

Velocity is primarily useful for team planning and should not be used to compare individual developer productivity.

### DORA Metrics

DORA metrics measure software delivery performance.

| Metric | Purpose |
|---|---|
| Deployment Frequency | How frequently software is deployed |
| Change Lead Time | Time from code commit to production deployment |
| Change Failure Rate | Percentage of deployments requiring intervention due to failure |
| Failed Deployment Recovery Time | Time required to recover from a failed deployment |
| Deployment Rework Rate | Proportion of deployments associated with unplanned work caused by production incidents |

The traditional DORA framework used four metrics. Deployment Rework Rate is an additional metric in the newer framework.

### Additional Operational Metrics

| Metric | Purpose |
|---|---|
| MTTR | Mean Time to Restore or Repair, depending on definition |
| Availability | Percentage of time a service remains available |
| Error Rate | Percentage of unsuccessful requests |
| Latency | Time required to process a request |
| Build Success Rate | Percentage of successful pipeline runs |
| Pipeline Duration | Time required to complete pipeline execution |

### Azure DevOps Queries

Queries retrieve work items based on specified conditions.

Common query examples:

- All active bugs
- Work items assigned to a specific developer
- Incomplete sprint tasks
- High-priority incidents
- Recently completed work items

### Query Types

| Query Type | Purpose |
|---|---|
| Flat List | Displays matching work items |
| Work Items and Direct Links | Displays work items with direct relationships |
| Tree of Work Items | Displays hierarchical work item relationships |

### WIQL

Work Item Query Language (WIQL) is used to query Azure Boards work items programmatically.

Example:

```sql
SELECT
    [System.Id],
    [System.Title],
    [System.State]
FROM WorkItems
WHERE
    [System.TeamProject] = @project
    AND [System.WorkItemType] = 'Bug'
    AND [System.State] <> 'Closed'
ORDER BY [System.CreatedDate] DESC
```

WIQL is commonly used with Azure DevOps REST APIs and automation scripts.

### Azure DevOps Dashboards

Dashboards provide centralized visibility into project activities.

Common dashboard widgets include:

- Query Results
- Query Tile
- Sprint Burndown
- Velocity
- Cumulative Flow Diagram
- Lead Time
- Cycle Time
- Build History
- Markdown

### Burndown Chart

A Burndown Chart displays the remaining work over a sprint or development period.

It helps teams determine whether work is progressing according to plan.

### Cumulative Flow Diagram

A Cumulative Flow Diagram displays the number of work items in different workflow states over time.

It helps identify:

- Bottlenecks
- Increasing work in progress
- Delays in specific workflow stages

### Azure DevOps Analytics

Azure DevOps Analytics provides reporting capabilities for Azure Boards and other supported Azure DevOps data.

It supports:

- Analytics widgets
- Analytics Views
- OData queries
- Power BI integration
- Historical reporting

### GitHub Insights

GitHub provides repository and development activity insights, including:

- Contributors
- Commit activity
- Code frequency
- Dependency information
- Repository traffic
- Pull request and issue reporting through Projects

Available insights depend on repository type, permissions, and subscription.

---

## 1.7 Documentation and Wikis

Documentation helps teams maintain consistent knowledge about applications, infrastructure, processes, and operational procedures.

### Types of DevOps Documentation

| Documentation | Purpose |
|---|---|
| README | Application introduction and usage |
| Architecture Documentation | System design and components |
| API Documentation | API endpoints and usage |
| Deployment Guide | Application deployment procedures |
| Runbook | Operational and troubleshooting procedures |
| Incident Report | Incident details and resolution |
| Release Notes | Changes included in a release |
| ADR | Architecture Decision Record |

### Azure DevOps Wiki

Azure DevOps Wiki provides centralized documentation for a project.

It supports:

- Markdown
- Page hierarchy
- Internal links
- Images and attachments
- Mermaid diagrams
- Version history
- Search
- Collaboration

### Types of Azure DevOps Wikis

| Wiki Type | Purpose |
|---|---|
| Project Wiki | Dedicated Git-backed wiki for project documentation |
| Code Wiki | Publishes Markdown documentation from an existing Git repository |

### Project Wiki

A Project Wiki is provisioned specifically for maintaining project documentation.

Example:

```text
Project Wiki
├── Application Overview
├── Architecture
├── Development Guide
├── Deployment Guide
├── Security Guidelines
└── Troubleshooting
```

### Code Wiki

A Code Wiki publishes documentation stored in a selected repository, branch, and folder.

Example:

```text
application-repository/
├── src/
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   └── troubleshooting.md
└── README.md
```

### Documentation as Code

Documentation as Code treats documentation similarly to application source code.

Documentation is:

- Stored in Git
- Version controlled
- Reviewed through pull requests
- Updated alongside application changes
- Validated using automation

### Markdown

Markdown is a lightweight markup language used for technical documentation.

Common Markdown syntax:

```text
# Main Heading
## Subheading

**Bold Text**

- List Item

[Link](https://example.com)
```

### Mermaid Diagrams

Mermaid allows teams to create diagrams using text-based definitions.

Example:

```mermaid
flowchart TD
    A[Developer] --> B[Git Repository]
    B --> C[CI/CD Pipeline]
    C --> D[Application]
```

Supported diagram types depend on the documentation platform and its Mermaid implementation.

### Architecture Decision Records

An Architecture Decision Record (ADR) documents an important technical decision.

Example structure:

```text
Title: Use Azure App Service for Application Hosting

Status: Accepted

Context:
The application requires managed hosting.

Decision:
Use Azure App Service.

Consequences:
Reduced infrastructure management.
Platform-specific limitations must be considered.
```

---

## 1.8 Release Notes and API Documentation

### Release Notes

Release notes describe the changes included in a specific application version.

They provide visibility into:

- New features
- Bug fixes
- Security updates
- Performance improvements
- Breaking changes
- Known issues
- Upgrade instructions

### Example Release Notes

```text
Version: 1.1.0

New Features:
- Added customer login.
- Added product search.

Bug Fixes:
- Fixed checkout validation.

Security:
- Updated vulnerable dependencies.

Known Issues:
- Product filtering requires further optimization.
```

### Semantic Versioning

Semantic Versioning uses the following format:

```text
MAJOR.MINOR.PATCH
```

| Component | Purpose |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

```text
1.0.0 → Initial stable release
1.1.0 → New backward-compatible feature
1.1.1 → Backward-compatible bug fix
2.0.0 → Breaking change
```

### Release Note Generation

Release notes can be generated using:

- Git commit history
- Git tags
- Pull request descriptions
- Azure Boards work items
- Azure DevOps REST APIs
- GitHub release automation
- Pipeline scripts and extensions

### API Documentation

API documentation explains how applications and external systems interact with an API.

It normally includes:

- API endpoints
- HTTP methods
- Authentication requirements
- Request parameters
- Request bodies
- Response formats
- Status codes
- Error handling
- Usage examples

### OpenAPI Specification

OpenAPI provides a standardized format for describing HTTP APIs.

Example:

```yaml
openapi: 3.0.3

info:
  title: Ecommerce API
  version: 1.0.0

paths:
  /products:
    get:
      summary: Retrieve products
      responses:
        '200':
          description: Successful response
```

### Swagger

Swagger provides tools for working with OpenAPI definitions.

Common tools include:

| Tool | Purpose |
|---|---|
| Swagger UI | Interactive API documentation |
| Swagger Editor | Create and validate API definitions |
| Swagger Codegen | Generate API clients and server stubs |

API documentation can be published alongside application documentation or through a dedicated documentation platform.

---

## 1.9 Automated Documentation

Automated documentation uses scripts, pipelines, and documentation tools to generate or validate technical documentation.

### Why Automate Documentation?

Manual documentation can become outdated when application changes are not reflected in documentation.

Automation helps maintain consistency between source code and documentation.

### Documentation Automation Tools

| Tool | Purpose |
|---|---|
| MkDocs | Generate static technical documentation |
| Docusaurus | Build documentation websites |
| Sphinx | Generate Python and technical documentation |
| Javadoc | Generate Java API documentation |
| TypeDoc | Generate TypeScript documentation |
| OpenAPI Generator | Generate API clients and related documentation |
| Markdownlint | Validate Markdown formatting |
| Terraform Docs | Generate Terraform module documentation |

### Automated Documentation Workflow

```mermaid
flowchart TD
    A[Code Commit] --> B[CI Pipeline]
    B --> C[Validate Documentation]
    C --> D[Generate Documentation]
    D --> E[Publish Artifact]
    E --> F[Documentation Website]
```

### Documentation Validation

Documentation pipelines can perform:

- Markdown linting
- Broken link detection
- OpenAPI specification validation
- Documentation generation
- Documentation build testing
- Publishing documentation artifacts

### Automated Release Notes

A pipeline can retrieve commits and work items associated with a release and generate a release summary.

Example Git command:

```bash
git log v1.0.0..v1.1.0 --pretty=format:"- %s"
```

This retrieves commit messages between two release tags.

Both tags must exist in the local repository.

### Documentation Pipeline Example

The following Azure Pipeline validates and builds MkDocs documentation.

```yaml
trigger:
  branches:
    include:
      - main

  paths:
    include:
      - docs/*
      - mkdocs.yml
      - requirements-docs.txt

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.12'

  - script: |
      python -m pip install -r requirements-docs.txt
      mkdocs build --strict
    displayName: Build Documentation

  - publish: site
    artifact: documentation
    displayName: Publish Documentation
```

This pipeline requires:

- A valid mkdocs.yml file
- A docs directory
- A requirements-docs.txt file containing MkDocs
- Available pipeline agent capacity

Detailed pipeline architecture and YAML syntax will be covered in Module 3.

---

## 1.10 Webhooks and DevOps Integrations

A webhook is an event-driven HTTP callback that allows one application to notify another application when a specific event occurs.

### Webhook Architecture

```mermaid
flowchart TD
    A[Azure DevOps Event] --> B[Service Hook]
    B --> C[HTTP POST Request]
    C --> D[External Application]
    D --> E[Process Event]
```

### Webhooks vs APIs

| Feature | API | Webhook |
|---|---|---|
| Communication | Request-based | Event-driven |
| Initiator | Client | Event source |
| Data Retrieval | On demand | Automatically on event |
| Polling | May be required | Usually not required |
| Example | Retrieve work items | Notify when a work item changes |

### Azure DevOps Service Hooks

Service Hooks allow Azure DevOps events to trigger actions in external applications.

Supported events include:

- Work item created
- Work item updated
- Code pushed
- Pull request created
- Pull request updated
- Pull request merge attempted
- Build completed
- Release deployment events

### Common Integrations

| Integration | Purpose |
|---|---|
| Webhooks | Send event data to HTTP endpoints |
| Jenkins | Trigger external automation |
| Slack | Send development notifications |
| Microsoft Teams | Team collaboration through supported integrations |
| Azure Service Bus | Event-based messaging |
| Azure Storage Queues | Queue-based event processing |

Available integrations and authentication methods depend on the service configuration.

### Webhook Payload

A webhook typically sends event information in JSON format.

Simplified example:

```json
{
  "eventType": "git.push",
  "resource": {
    "repository": {
      "name": "ecommerce-application"
    }
  }
}
```

Actual payloads contain additional event-specific properties.

### Azure DevOps REST API

Azure DevOps REST APIs allow external applications and automation scripts to interact with Azure DevOps resources.

Common operations include:

- Retrieve projects
- Create work items
- Retrieve repositories
- Trigger pipelines
- Retrieve build results
- Manage supported project configurations

Example endpoint:

```text
GET https://dev.azure.com/{organization}/_apis/projects?api-version=7.1
```

Authentication is required.

For automation, prefer Microsoft Entra-based authentication where supported. Use narrowly scoped, short-lived Personal Access Tokens only when necessary.

### Webhook Security

- Use HTTPS endpoints.
- Configure supported authentication.
- Validate incoming event data.
- Restrict endpoint access where possible.
- Avoid exposing credentials in webhook URLs.
- Implement retry handling.
- Prevent duplicate event processing.
- Monitor integration failures.

---

## 1.11 Azure Boards and GitHub Integration

Azure Boards can integrate with GitHub repositories to connect project management activities with application development.

Organizations can manage requirements in Azure Boards while developers maintain source code in GitHub.

### Integration Architecture

```mermaid
flowchart TD
    A[Azure Boards Work Item] --> B[GitHub Branch]
    B --> C[GitHub Commit]
    C --> D[GitHub Pull Request]
    D --> E[GitHub Actions or Azure Pipelines]
    E --> F[Deployment]
```

### Integration Benefits

- Centralized work tracking
- GitHub source code management
- Commit and pull request traceability
- Improved collaboration
- Development visibility
- Support for hybrid DevOps workflows

### Azure Boards GitHub App

The Azure Boards GitHub App establishes an integration between Azure Boards and authorized GitHub repositories.

It enables supported development links between Azure Boards work items and GitHub activities.

### Linking Work Items

Use the AB# syntax to reference Azure Boards work items from GitHub.

Example commit:

```bash
git commit -m "Add product listing AB#101"
```

Example pull request description:

```text
Implemented the product listing feature.

Related work item: AB#101
```

Supported linking and state-transition behavior depends on the integration configuration and reference syntax.

### Azure Repos vs GitHub Integration

| Component | Azure Repos Workflow | GitHub Workflow |
|---|---|---|
| Work Tracking | Azure Boards | Azure Boards or GitHub Issues |
| Source Code | Azure Repos | GitHub |
| Pull Requests | Azure Repos | GitHub |
| CI/CD | Azure Pipelines | GitHub Actions or Azure Pipelines |
| Work Item Linking | Native integration | Azure Boards GitHub integration |

### GitHub Actions and Azure Pipelines

GitHub repositories can use either GitHub Actions or Azure Pipelines for CI/CD.

The choice depends on:

- Existing organizational tools
- Security requirements
- Agent and runner requirements
- Deployment environments
- Governance requirements
- Cost and licensing

Detailed GitHub Actions and Azure Pipelines integration will be covered in subsequent modules.

---

## 1.12 Microsoft Teams Integration

Microsoft Teams provides communication and collaboration capabilities for development and operations teams.

Azure DevOps can integrate with Microsoft Teams to deliver development notifications and improve collaboration.

### Supported Integration Scenarios

- Work item notifications
- Pull request notifications
- Build completion notifications
- Pipeline failure notifications
- Deployment notifications
- Supported approval workflows

### Integration Architecture

```mermaid
flowchart TD
    A[Azure DevOps] --> B[Integration]
    B --> C[Microsoft Teams Channel]
    C --> D[Development Team]
    C --> E[Operations Team]
    C --> F[Security Team]
```

### Azure DevOps Applications for Teams

| Application | Purpose |
|---|---|
| Azure Boards | Work item tracking and notifications |
| Azure Repos | Repository and pull request notifications |
| Azure Pipelines | Pipeline and deployment notifications |

Application availability depends on the Microsoft Teams tenant, administrator policies, and supported integration features.

### Microsoft Teams Workflows

Teams Workflows can provide event-driven notifications through supported Power Automate workflows.

A typical workflow is:

```text
Azure DevOps Event
        ↓
Webhook or Supported Connector
        ↓
Teams Workflow
        ↓
Microsoft Teams Channel
```

Legacy Office 365 Connectors should not be used for new integrations when a supported replacement is available.

### Communication Best Practices

- Create dedicated channels for important applications.
- Separate development and production notifications.
- Send actionable alerts.
- Avoid duplicate notifications.
- Restrict sensitive information.
- Assign clear incident ownership.
- Configure appropriate notification filters.

---

# Hands-on Lab: Azure DevOps Processes and Communications

## Lab Objective

Implement an integrated software development workflow using Azure Boards, Azure Repos, GitHub, project documentation, dashboards, notifications, and service integrations.

## Lab Information

| Requirement | Details |
|---|---|
| Difficulty | Beginner to Intermediate |
| Estimated Duration | 2–3 Hours |
| Core Lab Cost | ₹0 within free-tier limits |
| Azure Subscription | Not Required |
| Implementation | GUI and basic Git |
| Paid Azure Infrastructure | None |
| Microsoft Teams | Optional |
| Pipeline Agent | Optional |

## Prerequisites

- Microsoft account
- GitHub account
- Git installed locally
- Internet connection
- Web browser
- Microsoft Teams access for optional integration

---

## Phase 1: Create an Azure DevOps Organization

1. Open:

   https://dev.azure.com/

2. Sign in using your Microsoft account.

3. Create a new organization.

4. Configure:

| Setting | Value |
|---|---|
| Organization Name | azure-devops-learning-yourname |
| Region | Select an available nearby region |

5. Complete the verification process.

6. Create the organization.

The organization name must be unique.

---

## Phase 2: Create an Azure DevOps Project

1. Select New Project.

2. Configure:

| Setting | Value |
|---|---|
| Project Name | Ecommerce-DevOps |
| Description | Azure DevOps Zero to Hero Project |
| Visibility | Private |
| Version Control | Git |
| Work Item Process | Agile |

3. Select Create.

4. Explore:

```text
Overview
Boards
Repos
Pipelines
Test Plans
Artifacts
Project Settings
```

This project will be reused throughout the repository.

---

## Phase 3: Configure Area Paths and Iterations

### Configure Area Paths

Navigate to:

```text
Project Settings → Project Configuration → Areas
```

Create the following child areas:

```text
Ecommerce-DevOps
├── Frontend
├── Backend
├── Infrastructure
└── Security
```

### Configure Iterations

Navigate to:

```text
Project Settings → Project Configuration → Iterations
```

Create:

```text
Sprint 1
Sprint 2
Sprint 3
```

Configure appropriate start and end dates.

Example:

| Sprint | Duration |
|---|---|
| Sprint 1 | 2 weeks |
| Sprint 2 | 2 weeks |
| Sprint 3 | 2 weeks |

### Configure Team Iterations

Navigate to:

```text
Project Settings → Team Configuration → Iterations
```

Add the created sprints to the default project team.

Configure the team's area paths so that the work items created in the following phases appear on its backlog.

---

## Phase 4: Create Work Items

Navigate to:

```text
Boards → Work Items
```

Create the following work items.

### Create an Epic

| Setting | Value |
|---|---|
| Title | Develop Ecommerce Platform |
| State | New |

### Create a Feature

| Setting | Value |
|---|---|
| Title | Ecommerce Homepage |
| Parent | Develop Ecommerce Platform |

### Create a User Story

| Setting | Value |
|---|---|
| Title | Display Available Products |
| Parent | Ecommerce Homepage |
| Area | Frontend |
| Iteration | Sprint 1 |
| Assigned To | Your Account |

Description:

```text
As a customer, I want to view available products
so that I can browse the ecommerce application.
```

Acceptance Criteria:

```text
- Display the application name.
- Display at least three products.
- Display a welcome message.
```

### Create Tasks

Create the following tasks:

```text
Develop HTML Homepage
Add Product Listing
Validate Homepage
Create Application Documentation
```

Link each task to the User Story using the Parent relationship.

Expected hierarchy:

```text
Develop Ecommerce Platform
└── Ecommerce Homepage
    └── Display Available Products
        ├── Develop HTML Homepage
        ├── Add Product Listing
        ├── Validate Homepage
        └── Create Application Documentation
```

---

## Phase 5: Configure Boards and Sprint Planning

Navigate to:

```text
Boards → Boards
```

Explore the available workflow columns.

Move the User Story from New to Active.

Open Board Settings and configure an appropriate WIP limit for the Active column.

Example:

```text
Active WIP Limit: 3
```

Navigate to:

```text
Boards → Backlogs
```

Review the work item hierarchy.

Navigate to:

```text
Boards → Sprints
```

Select Sprint 1.

Open Capacity and configure your daily availability.

Example:

```text
Activity: Development
Capacity per day: 4 hours
```

Assign tasks to yourself and configure remaining work.

---

## Phase 6: Initialize Azure Repos

Navigate to:

```text
Repos → Files
```

Initialize the repository with a README.md file.

Create an index.html file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ecommerce Application</title>
</head>
<body>

    <h1>Welcome to Ecommerce Application</h1>

    <p>Azure DevOps Zero to Hero</p>

</body>
</html>
```

Commit the file to the default branch.

For this initial setup, a direct commit is acceptable.

Future application changes will use feature branches and pull requests.

---

## Phase 7: Implement GitHub Flow

Navigate to:

```text
Repos → Branches
```

Create a new branch.

| Setting | Value |
|---|---|
| Branch Name | feature/product-listing |
| Based On | main |

Navigate to:

```text
Repos → Files
```

Switch to the feature/product-listing branch.

Edit index.html.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ecommerce Application</title>
</head>
<body>

    <h1>Welcome to Ecommerce Application</h1>

    <p>Azure DevOps Zero to Hero</p>

    <h2>Available Products</h2>

    <ul>
        <li>Laptop</li>
        <li>Smartphone</li>
        <li>Headphones</li>
    </ul>

</body>
</html>
```

Commit the changes.

Commit message:

```text
Add product listing to homepage
```

Verify that the changes are available in the feature branch but not in the main branch.

---

## Phase 8: Configure Branch Policies

Navigate to:

```text
Repos → Branches → main → Branch Policies
```

Configure:

| Policy | Configuration |
|---|---|
| Check for Linked Work Items | Required |
| Check for Comment Resolution | Required |

For individual learning, do not require an independent reviewer unless another project member is available.

In production, independent code review and automated build validation should normally be mandatory.

Build validation will be configured in Module 3.

---

## Phase 9: Create a Pull Request

Navigate to:

```text
Repos → Pull Requests → New Pull Request
```

Configure:

| Setting | Value |
|---|---|
| Source Branch | feature/product-listing |
| Target Branch | main |
| Title | Add Product Listing |

Link the Display Available Products User Story.

Review the changed files.

Add a reviewer if another project member is available.

Resolve any review comments.

Complete the pull request using:

```text
Merge Type: Squash Commit
Delete Source Branch: Enabled
```

Verify that the changes are available in the main branch.

---

## Phase 10: Verify Work Item Traceability

Navigate to:

```text
Boards → Work Items
```

Open:

```text
Display Available Products
```

Locate the Development or Links section.

Verify the linked pull request.

Open the associated development tasks and update their states based on completed work.

Expected workflow:

```text
User Story
    ↓
Development Tasks
    ↓
Feature Branch
    ↓
Pull Request
    ↓
Main Branch
```

---

## Phase 11: Configure Notifications

Open User Settings.

Navigate to:

```text
Notifications
```

Create or review notification subscriptions for:

- Work items assigned to you
- Pull requests requiring your review
- Pull request updates
- Work item changes

Update a work item and verify that a matching notification is generated when the subscription conditions are satisfied.

Some subscriptions exclude events initiated by the recipient.

If necessary, use another authorized project member to generate the test event.

---

## Phase 12: Create Azure Boards Queries

Navigate to:

```text
Boards → Queries
```

Create a new query.

### Query 1: Active User Stories

Configure:

| Field | Operator | Value |
|---|---|---|
| Work Item Type | = | User Story |
| State | = | Active |

Save as:

```text
Active User Stories
```

### Query 2: My Incomplete Tasks

Configure:

| Field | Operator | Value |
|---|---|---|
| Work Item Type | = | Task |
| Assigned To | = | @Me |
| State | <> | Closed |

Save as:

```text
My Incomplete Tasks
```

### Query 3: Active Bugs

Configure:

| Field | Operator | Value |
|---|---|---|
| Work Item Type | = | Bug |
| State | <> | Closed |

Save as:

```text
Active Bugs
```

Save queries under Shared Queries if they will be used by team dashboard widgets.

---

## Phase 13: Create a DevOps Dashboard

Navigate to:

```text
Overview → Dashboards
```

Create a dashboard.

```text
Dashboard Name: Ecommerce DevOps Dashboard
```

Add available widgets:

- Query Tile
- Query Results
- Sprint Burndown
- Cumulative Flow Diagram
- Velocity
- Markdown

Configure the Query Tile using the Active Bugs query.

Configure Query Results using My Incomplete Tasks.

Some Analytics widgets require historical work item data before meaningful results appear.

---

## Phase 14: Create a Project Wiki

Navigate to:

```text
Overview → Wiki
```

Select Create Project Wiki.

Create the following pages:

```text
Application Overview
Architecture
Development Guide
Deployment Guide
Release Notes
Troubleshooting
```

### Application Overview

```markdown
# Ecommerce Application

This application is used for learning Azure DevOps.

## Technologies

- HTML
- Git
- Azure Repos
- Azure Boards
- Azure Pipelines
```

### Architecture

Azure DevOps Wiki supports Mermaid diagrams using its Mermaid block syntax.

```text
::: mermaid
graph TD
    A[Azure Boards] --> B[Azure Repos]
    B --> C[Azure Pipelines]
    C --> D[Application]
:::
```

Save the Wiki pages.

Verify that the documentation and diagram are displayed.

---

## Phase 15: Create Release Notes and API Documentation

Navigate to:

```text
Repos → Files
```

Create a documentation feature branch.

```text
feature/application-documentation
```

Create:

```text
docs/
├── release-notes.md
└── openapi.yaml
```

### release-notes.md

```markdown
# Release Notes

## Version 1.0.0

### Features

- Created ecommerce homepage.
- Added product listing.
- Configured Azure DevOps work tracking.
- Implemented pull request workflow.
```

### openapi.yaml

```yaml
openapi: 3.0.3

info:
  title: Ecommerce API
  version: 1.0.0

paths:
  /products:
    get:
      summary: Retrieve products
      responses:
        '200':
          description: Successful response
```

The OpenAPI file is an example specification for a future backend API. The current HTML application does not implement this endpoint.

Create a pull request, link the documentation task, and merge the changes.

---

## Phase 16: Generate Documentation Automatically

This phase uses local Python and MkDocs to avoid Azure infrastructure charges.

Clone the Azure Repos repository using its Clone URL.

```bash
git clone https://dev.azure.com/ORGANIZATION/Ecommerce-DevOps/_git/Ecommerce-DevOps

cd Ecommerce-DevOps
```

Replace ORGANIZATION and the repository name with your actual values.

Create a feature branch.

```bash
git switch -c feature/automated-documentation
```

Create a Python virtual environment.

```bash
python3 -m venv .venv

source .venv/bin/activate
```

For Windows PowerShell, use:

```powershell
python -m venv .venv

.venv\Scripts\Activate.ps1
```

Create requirements-docs.txt.

```text
mkdocs==1.6.1
```

Install MkDocs.

```bash
python -m pip install -r requirements-docs.txt
```

Create mkdocs.yml.

```yaml
site_name: Ecommerce DevOps Documentation

nav:
  - Home: index.md
  - Release Notes: release-notes.md
```

Create docs/index.md.

```markdown
# Ecommerce DevOps Documentation

Welcome to the Azure DevOps Zero to Hero project.

This documentation is generated using MkDocs.
```

Create or update .gitignore.

```text
.venv/
site/
```

Build the documentation.

```bash
mkdocs build --strict
```

Expected result:

```text
Documentation built successfully
```

Start the local documentation server.

```bash
mkdocs serve
```

Open:

```text
http://127.0.0.1:8000
```

Verify the generated documentation website.

Stop the server using Ctrl+C.

Commit and push the documentation source files.

```bash
git add .

git commit -m "Configure automated documentation"

git push -u origin feature/automated-documentation
```

Create a pull request and link the documentation work item.

Merge the changes.

The same documentation build can later be automated using Azure Pipelines.

---

## Phase 17: Configure a Webhook

This phase demonstrates Azure DevOps Service Hooks.

Create a temporary HTTPS test endpoint using a trusted webhook testing service or an organization-approved endpoint.

Navigate to:

```text
Project Settings → Service Hooks
```

Select Create Subscription.

Choose:

```text
Service: Web Hooks
```

Select an event:

```text
Work Item Updated
```

Configure appropriate filters.

Enter the HTTPS endpoint URL.

Select Test.

Verify that the endpoint receives an HTTP request containing the event payload.

Complete the subscription.

Update a test work item.

Verify that the endpoint receives the new event.

Security Note:

Public webhook testing services are suitable only for non-sensitive learning data.

Do not send production source code, credentials, confidential work items, or customer information to public testing endpoints.

Delete the test subscription after verification.

---

## Phase 18: Integrate Azure Boards with GitHub

Create a private GitHub repository.

```text
Repository Name: ecommerce-github-integration
```

Initialize it with a README.md file.

Navigate to Azure DevOps:

```text
Project Settings → GitHub Connections
```

Select Connect or New Connection.

Authorize the Azure Boards GitHub integration.

Select the GitHub account and repository.

Complete the connection.

Create a new Azure Boards User Story.

```text
Title: Test GitHub Integration
```

Note its work item ID.

For example:

```text
Work Item ID: 15
```

Navigate to GitHub.

Create a new branch.

```text
feature/github-integration
```

Modify README.md.

Use the following commit message:

```text
Update application documentation AB#15
```

Replace 15 with the actual work item ID.

Create a pull request with:

```text
Related Azure Boards work item: AB#15
```

Navigate back to Azure Boards.

Open the work item and verify the GitHub development links.

Merge the GitHub pull request.

This repository demonstrates GitHub integration separately from the primary Azure Repos application repository.

---

## Phase 19: Microsoft Teams Integration (Optional)

This phase requires access to a supported Microsoft Teams tenant.

Open Microsoft Teams.

Create or select a team and channel.

Example:

```text
Team: Ecommerce DevOps
Channel: Development Notifications
```

Navigate to Apps.

Search for the supported Azure DevOps application:

```text
Azure Boards
Azure Repos
Azure Pipelines
```

Install Azure Boards if available and permitted by the tenant administrator.

Connect the Azure DevOps organization and project using the application's available sign-in and configuration options.

Configure a supported work item notification subscription.

Create or update a matching Azure Boards work item.

Verify that the notification appears in the Teams channel.

If the Azure DevOps application is unavailable, use an approved Teams Workflow or supported integration.

Microsoft Teams integration is optional because tenant policies, licensing, and application availability may prevent individual learners from completing this phase.

---

## Phase 20: Optional Documentation Pipeline

Create an azure-pipelines.yml file in the application repository using the documentation pipeline example from Section 1.9.

Navigate to:

```text
Pipelines → New Pipeline
```

Select:

```text
Azure Repos Git
```

Choose the application repository.

Select the existing YAML file.

Save and run the pipeline.

Verify:

- Repository checkout
- Python configuration
- MkDocs installation
- Documentation build
- Documentation artifact publication

Microsoft-hosted free parallel job capacity may require approval before it becomes available.

If hosted capacity is unavailable, use the local documentation build from Phase 16.

Self-hosted agent configuration will be covered in Module 3.

---

## Lab Verification

- [ ] Azure DevOps organization created
- [ ] Private project created
- [ ] Area Paths configured
- [ ] Iteration Paths configured
- [ ] Epic created
- [ ] Feature created
- [ ] User Stories created
- [ ] Tasks created
- [ ] Work item hierarchy configured
- [ ] Kanban Board explored
- [ ] Sprint capacity configured
- [ ] Azure Repos initialized
- [ ] Feature branch created
- [ ] Branch policies configured
- [ ] Pull request completed
- [ ] Work item traceability verified
- [ ] Notifications configured
- [ ] Work item queries created
- [ ] Dashboard configured
- [ ] Project Wiki created
- [ ] Release notes created
- [ ] OpenAPI documentation created
- [ ] Automated documentation generated
- [ ] Webhook tested
- [ ] GitHub integration verified
- [ ] Microsoft Teams integration tested, if available
- [ ] Documentation pipeline tested, if agent capacity is available

---

## Resource Cleanup

No paid Azure infrastructure is required for the core lab.

Retain:

- Azure DevOps organization
- Ecommerce-DevOps project
- Azure Repos repository
- Azure Boards work items
- Dashboards
- Wiki
- Application source code
- Documentation source files

These resources will be reused in upcoming modules.

Remove:

- Temporary webhook subscriptions
- Unnecessary test endpoints
- Unused feature branches
- Unnecessary integration permissions

Do not enable paid Azure DevOps extensions or additional paid licenses unless required.

---

## Best Practices

- Maintain a clearly defined software delivery workflow.
- Use Agile work tracking.
- Organize work using Epics, Features, User Stories, and Tasks.
- Use short-lived development branches.
- Protect important repository branches.
- Require code reviews and automated validation.
- Link work items with development activities.
- Monitor software delivery performance.
- Maintain documentation alongside source code.
- Automate documentation generation.
- Configure actionable notifications.
- Secure external integrations.
- Follow least-privilege access principles.
- Continuously improve development processes.

---

## Official References

- [AZ-400 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-400)
- [Azure DevOps Documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [Azure DevOps Overview](https://learn.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops)
- [Azure Boards](https://learn.microsoft.com/en-us/azure/devops/boards/)
- [Azure Repos](https://learn.microsoft.com/en-us/azure/devops/repos/)
- [Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Azure DevOps Reporting](https://learn.microsoft.com/en-us/azure/devops/report/)
- [Azure DevOps Wiki](https://learn.microsoft.com/en-us/azure/devops/project/wiki/)
- [Azure DevOps Notifications](https://learn.microsoft.com/en-us/azure/devops/organizations/notifications/)
- [Azure DevOps Service Hooks](https://learn.microsoft.com/en-us/azure/devops/service-hooks/)
- [Azure DevOps REST API](https://learn.microsoft.com/en-us/rest/api/azure/devops/)
- [Azure Boards and GitHub Integration](https://learn.microsoft.com/en-us/azure/devops/boards/github/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
- [DORA Metrics](https://dora.dev/guides/dora-metrics-four-keys/)
- [Semantic Versioning](https://semver.org/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [MkDocs Documentation](https://www.mkdocs.org/)
- [Azure DevOps Pricing](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/)

---

## Summary

This module covered Azure DevOps processes and communications, including:

- Flow of Work
- GitHub Flow
- Feedback Cycles and Notifications
- Work Tracking
- Traceability
- DevOps Metrics, Dashboards and Queries
- Documentation and Wikis
- Release Notes and API Documentation
- Automated Documentation
- Webhooks and DevOps Integrations
- Azure Boards and GitHub Integration
- Microsoft Teams Integration

The next module focuses on Azure Repos and Source Control.
