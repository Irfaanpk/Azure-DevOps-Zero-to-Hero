# 1.1 Flow of Work

## 1. Introduction to Azure DevOps

Azure DevOps is a Microsoft platform that provides a collection of integrated services for planning, developing, building, testing, deploying, and monitoring software applications.

It enables development, operations, security, and testing teams to collaborate throughout the Software Development Life Cycle (SDLC).

Azure DevOps supports:

- Agile project management
- Source code management
- Continuous Integration (CI)
- Continuous Delivery and Deployment (CD)
- Automated testing
- Package management
- Infrastructure automation
- Security integration
- Continuous feedback and monitoring

Azure DevOps supports applications built using different programming languages, frameworks, operating systems, and cloud platforms.

---

## 2. Azure DevOps Services

Azure DevOps provides five primary services.

| Service | Purpose |
|---|---|
| Azure Boards | Project planning, work tracking, and Agile management |
| Azure Repos | Source code management and version control |
| Azure Pipelines | Continuous Integration and Continuous Delivery |
| Azure Test Plans | Manual testing, exploratory testing, and test management |
| Azure Artifacts | Package management and dependency sharing |

### 2.1 Azure Boards

Azure Boards helps teams plan, track, and manage software development activities.

Features include:

- Epics and Features
- User Stories
- Tasks and Bugs
- Product Backlogs
- Sprint Planning
- Kanban Boards
- Work Item Queries
- Dashboards and Reports

### 2.2 Azure Repos

Azure Repos provides version control services for managing application source code.

It supports:

- Git — Distributed version control
- TFVC — Centralized version control

Features include:

- Private repositories
- Branching and merging
- Pull requests
- Code reviews
- Branch policies
- Repository permissions

### 2.3 Azure Pipelines

Azure Pipelines automates application building, testing, and deployment.

It supports:

- Continuous Integration
- Continuous Delivery
- Continuous Deployment
- Classic Pipelines
- YAML Pipelines
- Microsoft-hosted agents
- Self-hosted agents
- Multi-stage pipelines
- Infrastructure as Code
- Multi-cloud deployments

### 2.4 Azure Test Plans

Azure Test Plans provides tools for managing software testing activities.

Features include:

- Manual testing
- Exploratory testing
- Test cases
- Test suites
- Test configurations
- Test execution
- Defect tracking

Advanced Azure Test Plans capabilities require appropriate licenses.

### 2.5 Azure Artifacts

Azure Artifacts provides centralized package management.

Supported package types include:

- Maven
- npm
- NuGet
- Python
- Universal Packages
- Cargo

It enables teams to publish, store, manage, and share software packages and dependencies securely.

---

## 3. Azure DevOps Services vs Azure DevOps Server

Azure DevOps is available in two deployment models.

| Feature | Azure DevOps Services | Azure DevOps Server |
|---|---|---|
| Deployment | Cloud-based SaaS | Self-hosted |
| Hosting | Microsoft-managed | Organization-managed |
| Maintenance | Microsoft | Organization |
| Updates | Managed automatically | Managed by administrators |
| Infrastructure | Not required locally | Required |
| Accessibility | Internet-based | Depends on network configuration |
| Data Control | Cloud-based | Greater infrastructure-level control |
| Scalability | Microsoft-managed | Depends on infrastructure |

### Azure DevOps Services

Azure DevOps Services is the cloud-hosted version of Azure DevOps.

Access it using:

https://dev.azure.com/

### Azure DevOps Server

Azure DevOps Server is the self-hosted version that organizations can install and manage within their own infrastructure.

It is commonly considered when organizations require greater control over infrastructure, network access, and data hosting.

> This repository primarily focuses on Azure DevOps Services.

---

## 4. Azure DevOps Architecture

Azure DevOps Services follows a hierarchical organizational structure.

```mermaid
flowchart TD
    A["Azure DevOps Organization"] --> B["Project A"]
    A --> C["Project B"]

    B --> D["Teams"]
    B --> E["Azure Boards"]
    B --> F["Azure Repos"]
    B --> G["Azure Pipelines"]
    B --> H["Azure Test Plans"]
    B --> I["Azure Artifacts"]
```

### 4.1 Organization

An organization is the top-level management boundary in Azure DevOps Services.

An organization contains:

- Projects
- Users
- Security groups
- Organization settings
- Agent pools
- Billing configurations
- Extensions
- Shared resources

Example:

```text
https://dev.azure.com/contoso-devops
```

### 4.2 Project

A project is a logical workspace used to manage a software application, product, or development initiative.

A project can contain:

- Teams
- Work items
- Git repositories
- Build pipelines
- Release pipelines
- Test plans
- Artifact feeds
- Wikis
- Dashboards

Example:

```text
Organization: contoso-devops
Project: ecommerce-application
```

### 4.3 Team

A team is a group of users working on a particular application, feature, or business requirement.

Each team can have its own:

- Backlogs
- Boards
- Sprint configurations
- Area paths
- Dashboards
- Capacity planning

Example:

```text
Ecommerce Project
├── Frontend Team
├── Backend Team
├── DevOps Team
├── Security Team
└── Testing Team
```

### 4.4 Repository

A repository stores application source code, configuration files, scripts, and infrastructure definitions.

A project can contain multiple repositories.

Example:

```text
Ecommerce Project
├── frontend-repository
├── backend-repository
├── infrastructure-repository
└── kubernetes-manifests
```

### 4.5 Pipeline

A pipeline defines automated workflows for building, testing, scanning, packaging, and deploying applications.

A project can contain multiple pipelines for different applications and environments.

---

## 5. What is Flow of Work?

Flow of Work refers to the movement of a business requirement or software change through different stages of the software development lifecycle until it is delivered to the end user.

The objective is to deliver software continuously, efficiently, securely, and reliably.

A typical DevOps workflow includes:

1. Planning
2. Development
3. Code Review
4. Build
5. Testing
6. Security Validation
7. Packaging
8. Deployment
9. Monitoring
10. Continuous Feedback

---

## 6. End-to-End DevOps Workflow

```mermaid
flowchart TD
    A["Business Requirement"] --> B["Plan - Azure Boards"]
    B --> C["Develop - Azure Repos"]
    C --> D["Pull Request and Code Review"]
    D --> E["Build - Azure Pipelines"]
    E --> F["Automated Testing"]
    F --> G["Security Validation"]
    G --> H["Publish Artifact"]
    H --> I["Deploy to Environment"]
    I --> J["Monitor Application"]
    J --> K["Continuous Feedback"]
    K --> B
```

### 6.1 Planning

Business requirements are converted into work items using Azure Boards.

Examples:

- Add a new login feature
- Fix a payment processing bug
- Improve application performance
- Implement security controls

The work is assigned to the appropriate team members.

### 6.2 Development

Developers retrieve the application source code from Azure Repos or GitHub.

They create branches, implement changes, and commit their code.

Example:

```text
main
 └── feature/login-page
```

### 6.3 Code Review

Developers create a pull request to merge their changes into the target branch.

The changes are reviewed by other team members.

Branch policies can enforce:

- Minimum number of reviewers
- Successful build validation
- Linked work items
- Resolution of review comments

### 6.4 Build

Azure Pipelines retrieves the source code and builds the application.

Examples:

| Application | Build Tool |
|---|---|
| Java | Maven or Gradle |
| Node.js | npm |
| .NET | .NET CLI |
| Python | pip and Python build tools |
| Containerized Application | Docker |

### 6.5 Testing

Automated tests validate application functionality and quality.

Common testing types include:

- Unit testing
- Integration testing
- Functional testing
- Regression testing
- Performance testing

If mandatory tests fail, the pipeline can prevent the application from progressing to deployment.

### 6.6 Security Validation

Security checks are performed to identify vulnerabilities before deployment.

Examples:

- Static Application Security Testing (SAST)
- Software Composition Analysis (SCA)
- Secret scanning
- Container image scanning
- Infrastructure as Code scanning

Common tools include:

- CodeQL
- Trivy
- Gitleaks
- Checkov
- SonarQube

### 6.7 Packaging and Artifact Management

After a successful build, the application is packaged into a deployable format.

Examples:

- JAR files
- WAR files
- ZIP files
- Docker images
- npm packages
- NuGet packages

Artifacts can be stored using:

| Service | Purpose |
|---|---|
| Pipeline Artifacts | Store and transfer pipeline build outputs |
| Azure Artifacts | Store and share software packages |
| Azure Container Registry | Store container images |
| GitHub Packages | Store supported packages and container images |

### 6.8 Deployment

Azure Pipelines deploys the application to the target environment.

Common environments include:

- Development
- Testing
- Staging
- Production

Supported deployment destinations include:

- Azure Virtual Machines
- Azure App Service
- Azure Kubernetes Service
- Azure Container Apps
- Azure Container Instances
- Azure Functions
- AWS
- Google Cloud
- On-premises infrastructure

### 6.9 Monitoring

After deployment, the application and infrastructure are continuously monitored.

Common monitoring tools include:

- Azure Monitor
- Application Insights
- Log Analytics
- Prometheus
- Grafana

Monitoring helps identify:

- Application failures
- Performance issues
- Infrastructure problems
- Security incidents
- Resource utilization

### 6.10 Continuous Feedback

Monitoring results, customer feedback, testing results, and production incidents are used to improve the application.

New bugs, tasks, and feature requests can be created in Azure Boards.

This creates a continuous improvement cycle.

---

## 7. Continuous Integration, Delivery and Deployment

### 7.1 Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating them.

A CI pipeline typically performs:

```text
Code Commit
    ↓
Build
    ↓
Automated Testing
    ↓
Security Scanning
    ↓
Publish Artifact
```

Benefits:

- Early detection of defects
- Reduced integration problems
- Consistent application builds
- Improved code quality

### 7.2 Continuous Delivery

Continuous Delivery ensures that successfully validated application changes are always ready for deployment.

Production deployment may require manual approval.

```text
CI Pipeline
    ↓
Deploy to Development
    ↓
Deploy to Testing
    ↓
Manual Approval
    ↓
Deploy to Production
```

### 7.3 Continuous Deployment

Continuous Deployment automatically deploys every change that successfully passes the required validation and automated deployment controls.

```text
CI Pipeline
    ↓
Automated Validation
    ↓
Automated Deployment
    ↓
Production
```

### Comparison

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Automated Build | Yes | Yes | Yes |
| Automated Testing | Yes | Yes | Yes |
| Deployment Automation | Not Required | Yes | Yes |
| Manual Production Approval | Not Applicable | May Be Required | No Manual Release Approval |
| Primary Objective | Validate Code | Keep Software Release-Ready | Automatically Release Validated Changes |

---

## 8. Work Item Traceability

Traceability connects business requirements with source code changes, builds, deployments, and testing activities.

```mermaid
flowchart TD
    A["Azure Boards Work Item"] --> B["Git Branch"]
    B --> C["Code Commit"]
    C --> D["Pull Request"]
    D --> E["Pipeline Build"]
    E --> F["Build Artifact"]
    F --> G["Deployment"]
```

Traceability helps organizations understand:

- Why a change was implemented
- Who implemented the change
- Which code changes belong to a requirement
- Whether the changes passed testing
- Which application version was deployed
- Which environment received the deployment

Traceability is established through work item links, commits, pull requests, pipeline integration, and deployment tracking.

---

## 9. Value Stream Mapping

Value Stream Mapping (VSM) is a technique used to visualize the activities required to deliver value to customers.

It helps identify delays, bottlenecks, unnecessary activities, and inefficient processes in software delivery.

Example:

| Stage | Processing Time | Waiting Time |
|---|---:|---:|
| Planning | 2 Hours | 4 Hours |
| Development | 8 Hours | 0 Hours |
| Code Review | 1 Hour | 6 Hours |
| Build and Testing | 1 Hour | 2 Hours |
| Deployment | 30 Minutes | 3 Hours |

In this example, code review has significant waiting time.

The organization can improve its workflow by introducing:

- Automated build validation
- Smaller pull requests
- Faster code review processes
- Automated testing
- Automated deployments

---

## 10. Important Flow Metrics

| Metric | Purpose |
|---|---|
| Lead Time | Measures the time from a work request to its completion |
| Cycle Time | Measures the time from starting work to completing it |
| Throughput | Number of work items completed within a specific period |
| Work in Progress (WIP) | Number of work items currently being processed |
| Deployment Frequency | Measures how frequently deployments occur |
| Change Lead Time | Measures the time from code commit to production deployment |
| Change Failure Rate | Percentage of deployments that require intervention due to failure |
| Failed Deployment Recovery Time | Time required to recover from a failed deployment |
| Deployment Rework Rate | Proportion of deployments associated with unplanned work resulting from production incidents |

These metrics help teams identify bottlenecks and improve software delivery performance.

Detailed metrics, dashboards, and reporting will be covered in later sections.

---

# Hands-on Lab: Getting Started with Azure DevOps

## Lab Objective

Create an Azure DevOps organization and project, explore the available services, create a work item, initialize a Git repository, and establish basic work item traceability.

## Lab Information

| Requirement | Details |
|---|---|
| Difficulty | Beginner |
| Estimated Duration | 30–45 Minutes |
| Estimated Cost | ₹0 within free-tier limits |
| Azure Subscription | Not Required |
| Implementation | GUI |
| Paid Azure Resources | None |

## Prerequisites

- Microsoft account
- Internet connection
- Web browser

---

## Step 1: Create an Azure DevOps Organization

1. Open the Azure DevOps website.

   https://dev.azure.com/

2. Sign in using your Microsoft account.

3. Select the option to create a new organization.

4. Configure the organization.

| Setting | Value |
|---|---|
| Organization Name | azure-devops-learning-yourname |
| Hosting Region | Select an available nearby region |

5. Complete the verification if prompted.

6. Select Continue.

The organization name must be globally unique within Azure DevOps.

Your organization URL will look similar to:

```text
https://dev.azure.com/azure-devops-learning-yourname
```

---

## Step 2: Create an Azure DevOps Project

Inside the organization:

1. Select New Project.

2. Configure the following settings.

| Setting | Value |
|---|---|
| Project Name | Ecommerce-DevOps |
| Description | Azure DevOps Zero to Hero Learning Project |
| Visibility | Private |
| Version Control | Git |
| Work Item Process | Agile |

The Version Control and Work Item Process options may appear under Advanced settings.

3. Select Create.

The project will be used for upcoming Azure DevOps labs.

---

## Step 3: Explore Azure DevOps Services

From the project navigation menu, explore the following services.

| Menu | Purpose |
|---|---|
| Overview | Project summary, dashboards, and Wiki |
| Boards | Work item management |
| Repos | Source code management |
| Pipelines | Build and deployment automation |
| Test Plans | Test management |
| Artifacts | Package management |

Some features may be restricted depending on the assigned access level and licenses.

---

## Step 4: Create a User Story

1. Navigate to:

```text
Boards → Work Items
```

2. Select New Work Item.

3. Select User Story.

4. Configure the following values.

| Setting | Value |
|---|---|
| Title | Create Ecommerce Homepage |
| Assigned To | Your User Account |
| State | New |
| Priority | 2 |

5. Add the following description.

```text
As a customer, I want to access the ecommerce homepage
so that I can view the available products.
```

6. Add the following acceptance criteria.

```text
- The homepage must display a welcome message.
- The homepage must display the application name.
- The homepage must load successfully.
```

7. Select Save.

Note the generated Work Item ID.

Example:

```text
Work Item ID: 1
```

The actual ID may be different in your project.

---

## Step 5: Create a Task

1. Navigate to Boards → Work Items.

2. Select New Work Item → Task.

3. Configure the following values.

| Setting | Value |
|---|---|
| Title | Develop Homepage HTML File |
| Assigned To | Your User Account |
| State | New |

4. Save the task.

5. Open the task and locate the Related Work or Links section.

6. Add an existing work item link.

7. Select Parent as the link type.

8. Enter the User Story ID created in the previous step.

9. Save the changes.

The relationship should look like:

```text
User Story: Create Ecommerce Homepage
    └── Task: Develop Homepage HTML File
```

---

## Step 6: Initialize the Azure Git Repository

1. Navigate to:

```text
Repos → Files
```

2. Locate the default empty Git repository.

3. Select Initialize with a README file.

4. Select Initialize.

The repository should now contain:

```text
README.md
```

---

## Step 7: Create a Sample Application File

1. Navigate to Repos → Files.

2. Select the option to create a new file.

3. Enter the file name.

```text
index.html
```

4. Add the following HTML code.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>Ecommerce Application</title>
</head>
<body>

    <h1>Welcome to Ecommerce Application</h1>

    <p>Azure DevOps Zero to Hero</p>

    <p>Our first application source code.</p>

</body>
</html>
```

5. Select Commit.

6. Enter the commit message.

```text
Add ecommerce homepage
```

7. If the commit dialog provides a Work Items option, select the Task created earlier.

8. Commit the file to the default branch.

> Direct commits to the default branch are used only for this introductory lab. Feature branches, pull requests, and branch protection will be implemented in upcoming sections.

---

## Step 8: Verify Work Item Traceability

1. Navigate to Boards → Work Items.

2. Open the task:

```text
Develop Homepage HTML File
```

3. Locate the Development or Links section.

4. Verify whether the Git commit is linked to the task.

If the commit was not linked during creation:

1. Navigate to Repos → Commits.
2. Open the application commit.
3. Copy the commit ID.
4. Open the task in Azure Boards.
5. Select Add Link → Existing Item.
6. Select Commit as the link type.
7. Select the repository and enter the commit ID.
8. Save the work item.

Expected relationship:

```text
User Story
    ↓
Development Task
    ↓
Git Commit
    ↓
Application Source Code
```

---

## Step 9: Update Work Item Status

1. Navigate to Boards → Work Items.

2. Open the development task.

3. Change its state from New to Active.

4. After verifying the source code, change the task state to Closed.

5. Save the changes.

Keep the User Story open until the application has been validated against its acceptance criteria.

---

## Step 10: Explore the Azure Boards Kanban Board

1. Navigate to:

```text
Boards → Boards
```

2. Locate the User Story created earlier.

3. Review the available workflow columns.

A default Agile board typically contains:

```text
New → Active → Resolved → Closed
```

4. Move the User Story to Active.

5. Observe how the work item state changes.

The exact columns depend on the team's board configuration.

---

## Step 11: Explore Project Settings

Navigate to Project Settings.

Explore the following configuration areas.

| Setting | Purpose |
|---|---|
| Overview | Project information |
| Teams | Team management |
| Permissions | Project-level access control |
| Project Configuration | Area paths and iteration paths |
| Team Configuration | Team-specific Agile settings |
| Repositories | Git repository configuration |
| Agent Pools | Pipeline execution agents |
| Service Connections | External service authentication |
| Service Hooks | Event-driven integrations |

Detailed configuration of these features will be covered in subsequent sections.

---

## Lab Verification

After completing the lab, verify the following:

- [ ] Azure DevOps organization created
- [ ] Private Azure DevOps project created
- [ ] Agile process selected
- [ ] Azure DevOps services explored
- [ ] User Story created
- [ ] Development Task created
- [ ] Parent-child work item relationship configured
- [ ] Git repository initialized
- [ ] Sample HTML application committed
- [ ] Git commit linked to a work item
- [ ] Task status updated
- [ ] Azure Boards workflow explored
- [ ] Project settings explored

---

## Resource Cleanup

No paid Azure infrastructure was created in this lab.

Do not delete the Azure DevOps organization, project, work items, or Git repository.

These resources will be reused throughout the upcoming labs.

---

## Best Practices

- Use meaningful organization and project names.
- Keep enterprise repositories private unless public access is required.
- Apply the principle of least privilege.
- Link work items with code changes.
- Use descriptive commit messages.
- Maintain clear acceptance criteria.
- Keep work items updated.
- Use feature branches for application changes.
- Enforce code reviews and branch policies.
- Automate repetitive development activities.
- Implement security validation throughout the lifecycle.
- Continuously monitor and improve software delivery.

---

## Official References

- [Azure DevOps Documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [What is Azure DevOps?](https://learn.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops)
- [Create an Azure DevOps Organization](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/create-organization)
- [Create an Azure DevOps Project](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/create-project)
- [Azure Boards Documentation](https://learn.microsoft.com/en-us/azure/devops/boards/)
- [Azure Repos Documentation](https://learn.microsoft.com/en-us/azure/devops/repos/)
- [Azure Pipelines Documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Azure Artifacts Documentation](https://learn.microsoft.com/en-us/azure/devops/artifacts/)
- [Azure Test Plans Documentation](https://learn.microsoft.com/en-us/azure/devops/test/)
- [Azure DevOps Pricing](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/)
- [DORA Metrics](https://dora.dev/guides/dora-metrics-four-keys/)
- [AZ-400 Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-400)

---

## Summary

In this section, we learned:

- Azure DevOps fundamentals
- Azure DevOps services
- Azure DevOps Services and Azure DevOps Server
- Organization, project, team, and repository architecture
- End-to-end DevOps workflow
- Continuous Integration, Delivery, and Deployment
- Work item traceability
- Value Stream Mapping
- Software delivery metrics
- Azure DevOps organization and project creation
- Basic Azure Boards and Azure Repos implementation
