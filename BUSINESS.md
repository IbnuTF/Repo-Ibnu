# Asset Management System (AMS) - Business Process Documentation

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Process Architecture](#2-business-process-architecture)
3. [Asset Lifecycle Processes](#3-asset-lifecycle-processes)
   - [3.1 Asset Under Construction (AUC)](#31-asset-under-construction-auc)
   - [3.2 Asset Project Completion (APC)](#32-asset-project-completion-apc)
   - [3.3 Fixed Asset Acquisition (FAA)](#33-fixed-asset-acquisition-faa)
   - [3.4 Fixed Asset Tagging](#34-fixed-asset-tagging)
   - [3.5 Fixed Asset Monitoring](#35-fixed-asset-monitoring)
   - [3.6 Fixed Asset Withdrawal (FAW)](#36-fixed-asset-withdrawal-faw)
   - [3.7 Non-Fixed Asset Acquisition (NFAA)](#37-non-fixed-asset-acquisition-nfaa)
   - [3.8 Non-Fixed Asset Withdrawal (NFAW)](#38-non-fixed-asset-withdrawal-nfaw)
   - [3.9 Leasing / Right of Use (ROU)](#39-leasing--right-of-use-rou)
4. [Supporting Processes](#4-supporting-processes)
5. [Key Business Rules](#5-key-business-rules)
6. [Integration Points](#6-integration-points)
7. [Reports & Analytics](#7-reports--analytics)
8. [Data Flow Diagrams](#8-data-flow-diagrams)

---

## 1. Executive Summary

### System Overview
The Asset Management System (AMS) is a comprehensive enterprise-level solution designed to manage the complete lifecycle of both fixed and non-fixed assets. Built on a modern microservices architecture, AMS provides end-to-end asset management capabilities from initial acquisition through final disposal.

### Business Value
- **Compliance**: Ensures compliance with accounting standards (IFRS 16, IAS 16) and local regulations
- **Cost Control**: Provides accurate depreciation tracking and budget management
- **Operational Efficiency**: Streamlines asset acquisition, transfer, and disposal processes
- **Audit Trail**: Maintains comprehensive records for regulatory compliance
- **Multi-Company Support**: Handles complex organizational structures with multiple entities

### Key Stakeholders
- **Asset Managers**: Responsible for asset lifecycle management
- **Finance Teams**: Handle depreciation calculations and financial reporting
- **Operations Teams**: Manage physical asset tracking and maintenance
- **Auditors**: Review asset records and compliance
- **IT Administrators**: Maintain system configuration and user access

### Core Business Objectives
1. **Asset Visibility**: Complete tracking of all organizational assets
2. **Financial Accuracy**: Precise depreciation and valuation calculations
3. **Process Automation**: Streamlined approval workflows and data processing
4. **Compliance Management**: Adherence to accounting and regulatory standards
5. **Cost Optimization**: Efficient asset utilization and disposal strategies

---

## 2. Business Process Architecture

### Major Business Domains

```mermaid
graph TB
    subgraph "Asset Lifecycle"
        A[AUC - Asset Under Construction] --> B[APC - Asset Project Completion]
        B --> C[FAA - Fixed Asset Acquisition]
        C --> D[FAM - Fixed Asset Monitoring]
        D --> E[FAW - Fixed Asset Withdrawal]
    end
    
    subgraph "Non-Fixed Assets"
        F[NFAA - Non-Fixed Asset Acquisition] --> G[NFAM - Non-Fixed Asset Monitoring]
        G --> H[NFAW - Non-Fixed Asset Withdrawal]
    end
    
    subgraph "Leasing"
        I[ROU - Right of Use] --> J[Lease Management]
    end
    
    subgraph "Supporting Services"
        K[Master Data] --> L[Workflow Management]
        L --> M[BAST Processing]
        M --> N[Reports & Analytics]
    end
```

### Service Mapping to Business Functions

| Business Function | Primary Service | Supporting Services |
|-------------------|-----------------|-------------------|
| Asset Under Construction | `auc-service` | `master-service`, `auth-service` |
| Asset Project Completion | `apc-service` | `auc-service`, `faa-service` |
| Fixed Asset Acquisition | `faa-service` | `master-service`, `auth-service` |
| Fixed Asset Withdrawal | `faw-service` | `faa-service`, `master-service` |
| Non-Fixed Asset Management | `nfam-service` | `master-service`, `auth-service` |
| Non-Fixed Asset Withdrawal | `nfaw-service` | `nfam-service`, `master-service` |
| Non-Fixed Asset Acquisition | `nf-faa-service` | `master-service`, `auth-service` |
| Right of Use | `rou-service` | `master-service`, `auth-service` |
| BAST Processing | `golang-service` | `nodejs-service`, `api-gateway` |
| User Management | `user-service` | `auth-service` |
| API Gateway | `api-gateway` | All services |

### Integration Between Processes

The AMS system uses a sophisticated integration pattern where:
- **API Gateway** routes all external requests to appropriate microservices
- **Shared Core Package** (`ams-core`) provides common models and utilities
- **Authentication Service** manages user access across all services
- **Master Data Service** provides reference data for all business processes
- **BAST Processing Service** synchronizes external procurement data

---

## 3. Asset Lifecycle Processes

### 3.1 Asset Under Construction (AUC)

The AUC process manages assets during their construction or development phase, tracking costs and progress until they are ready for capitalization.

#### 3.1.1 WBS Master Data Management

**Purpose**: Establish and maintain Work Breakdown Structure (WBS) codes for project cost tracking.

**Process Flow**:
1. **WBS Creation**: Create WBS codes with hierarchical structure
2. **WBS Assignment**: Link WBS codes to specific asset projects
3. **Cost Tracking**: Monitor costs against WBS codes
4. **Budget Management**: Track budget vs actual costs

**Key Entities**:
- `WBSMaster`: WBS code definitions
- `WBSAssignment`: Links between WBS and asset projects
- `AssetProject`: Construction projects

**Business Rules**:
- WBS codes must be unique within company
- Hierarchical structure must be maintained
- Cannot delete WBS codes with assigned costs

#### 3.1.2 Asset Project Management

**Purpose**: Track construction projects from initiation to completion.

**Process Flow**:
1. **Project Creation**: Create new asset project with basic information
2. **Project Planning**: Define project scope, timeline, and budget
3. **Cost Tracking**: Monitor actual costs against budget
4. **Progress Monitoring**: Track project completion status
5. **Project Completion**: Mark project as completed

**Key Entities**:
- `AssetProject`: Main project entity
- `AssetProjectApproval`: Approval workflow
- `AssetProjectCompletion`: Completion details

**Status Flow**:
```
Planning → Procurement → Construction → Commissioning → Capitalized → Cancelled
```

**Business Rules**:
- Projects must have valid WBS assignments before approval
- Budget estimation is required for all projects
- Project status changes require appropriate approvals

#### 3.1.3 Asset Project Approval Workflow

**Purpose**: Multi-level approval process for asset projects.

**Approval Process**:
1. **Submission**: Project creator submits for approval
2. **Sequential Review**: Reviewers approve in sequence
3. **Rejection Handling**: Rejected projects return to creator with reasons
4. **Final Approval**: All reviewers must approve before project proceeds

**Key Features**:
- **Sequential Approval**: Previous approver must approve before next reviewer
- **Rejection Reasons**: Detailed rejection reasons for improvement
- **Status Tracking**: Real-time approval status updates
- **Notification System**: Automated notifications for pending approvals

**Business Rules**:
- Cannot approve if previous approver hasn't approved
- Rejected projects require reason for rejection
- All approvals must be completed before project can proceed

#### 3.1.4 AUC Capitalization

**Purpose**: Convert construction-in-progress assets to fixed assets.

**Process Flow**:
1. **Capitalization Trigger**: Project completion triggers capitalization
2. **Asset Creation**: Create fixed asset records from project data
3. **Cost Allocation**: Distribute project costs to individual assets
4. **Depreciation Setup**: Initialize depreciation schedules
5. **Status Update**: Mark project as capitalized

**Key Entities**:
- `AUCCapitalization`: Capitalization records
- `AUCCapitalizationDetail`: Individual asset details
- `FixedAsset`: Resulting fixed assets

**Business Rules**:
- Project must be completed before capitalization
- All project costs must be allocated
- Depreciation schedules must be established

### 3.2 Asset Project Completion (APC)

The APC process handles the final stages of asset projects, including completion verification, settlement, and transition to fixed assets.

#### 3.2.1 Project Completion Upload

**Purpose**: Record and verify project completion details.

**Process Flow**:
1. **Completion Documentation**: Upload completion certificates and documents
2. **Verification**: Verify all project requirements are met
3. **Cost Finalization**: Finalize all project costs
4. **Quality Assurance**: Ensure project meets specifications

**Key Entities**:
- `AssetProjectCompletion`: Completion records
- `AssetProjectCompletionFile`: Supporting documents
- `AssetProjectCompletionSettlement`: Financial settlement

#### 3.2.2 Completion Approval Workflow

**Purpose**: Multi-stage approval for project completion.

**Approval Stages**:
1. **Technical Review**: Verify technical completion
2. **Financial Review**: Confirm cost accuracy
3. **Final Approval**: Management approval for completion

**Business Rules**:
- All completion documents must be uploaded
- Cost verification is required
- Final approval triggers capitalization

#### 3.2.3 Settlement Process

**Purpose**: Financial settlement of completed projects.

**Process Flow**:
1. **Cost Verification**: Verify all project costs
2. **Budget Reconciliation**: Compare actual vs budgeted costs
3. **Variance Analysis**: Analyze cost variances
4. **Final Settlement**: Complete financial settlement

#### 3.2.4 Fixed Asset Upload

**Purpose**: Bulk upload of completed assets to fixed asset system.

**Process Flow**:
1. **Asset Data Preparation**: Prepare asset data from project
2. **Bulk Upload**: Upload multiple assets simultaneously
3. **Data Validation**: Validate uploaded data
4. **Asset Creation**: Create fixed asset records

### 3.3 Fixed Asset Acquisition (FAA)

The FAA process manages fixed assets from acquisition through their operational lifecycle.

#### 3.3.1 Fixed Asset Master Data

**Purpose**: Comprehensive management of fixed asset information.

**Key Data Elements**:
- **Basic Information**: Asset code, name, description, category
- **Financial Data**: Acquisition cost, depreciation method, useful life
- **Physical Data**: Location, department, responsible person
- **Technical Data**: Specifications, serial numbers, warranty information

**Key Entities**:
- `FixedAsset`: Main asset entity
- `FixedAssetDepreciation`: Depreciation configuration
- `FixedAssetFile`: Supporting documents
- `FixedAssetTag`: Physical identification

#### 3.3.2 Depreciation Calculation

**Purpose**: Calculate and track asset depreciation using multiple methods.

**Depreciation Methods**:

**Straight-Line Method**:
- Formula: (Cost - Salvage Value) / Useful Life
- Equal annual depreciation amounts
- Most commonly used method

**Double Declining Balance**:
- Formula: 2 × (1/Useful Life) × Book Value
- Accelerated depreciation method
- Higher depreciation in early years

**Tax vs Commercial Depreciation**:
- **Commercial Depreciation**: For financial reporting
- **Tax Depreciation**: For tax compliance
- Separate calculation and tracking

**Key Entities**:
- `FixedAssetDepreciation`: Depreciation configuration
- `FixedAssetDepreciationDetail`: Monthly/yearly depreciation records
- `FixedAssetDepreciationSummary`: Summary reports

**Business Rules**:
- Depreciation must be calculated monthly
- Both commercial and tax depreciation tracked
- Depreciation schedules cannot be changed after first calculation

#### 3.3.3 Asset History Tracking

**Purpose**: Maintain comprehensive audit trail of asset changes.

**Tracked Changes**:
- Asset transfers between locations/departments
- Depreciation adjustments
- Status changes
- Maintenance activities
- Disposal actions

**Key Entities**:
- `FixedAssetLog`: Change history
- `ActivityLog`: System activity tracking

#### 3.3.4 Asset Transfer

**Purpose**: Manage asset transfers between locations and departments.

**Transfer Process**:
1. **Transfer Request**: Create transfer request with origin and destination
2. **Approval Workflow**: Multi-level approval based on asset value
3. **Physical Transfer**: Coordinate physical movement
4. **Data Update**: Update asset location and department
5. **Notification**: Notify relevant parties

**Key Entities**:
- `AssetTransfer`: Transfer records
- `AssetTransferApproval`: Approval workflow
- `AssetTransferReviewer`: Reviewer assignments

**Business Rules**:
- Transfer requires approval based on asset value
- Cannot transfer assets under maintenance
- Destination must be valid location/department

### 3.4 Fixed Asset Tagging

**Purpose**: Physical identification and tracking of assets.

#### 3.4.1 Tagging Process

**Process Flow**:
1. **Tag Generation**: Generate unique asset tags
2. **Physical Tagging**: Apply tags to physical assets
3. **Verification**: Verify tag placement and scanning
4. **Database Update**: Update asset records with tag information

#### 3.4.2 Label Printing

**Purpose**: Generate physical labels for asset identification.

**Label Types**:
- **Barcode Labels**: Machine-readable identification
- **QR Code Labels**: Mobile device scanning
- **Text Labels**: Human-readable information

#### 3.4.3 Tagging Reports

**Purpose**: Track tagging progress and status.

**Report Types**:
- Tagged vs untagged assets
- Tagging progress by department
- Missing or damaged tags
- Tag scanning history

### 3.5 Fixed Asset Monitoring

**Purpose**: Monitor asset condition, maintenance, and performance.

#### 3.5.1 Asset Count Schedule

**Purpose**: Plan and execute physical asset counts.

**Process Flow**:
1. **Count Planning**: Schedule regular physical counts
2. **Count Execution**: Perform physical verification
3. **Variance Analysis**: Compare physical vs system records
4. **Adjustment Processing**: Process count variances

#### 3.5.2 Inspection Schedule

**Purpose**: Schedule and track asset inspections.

**Inspection Types**:
- **Routine Inspections**: Regular condition checks
- **Safety Inspections**: Compliance verification
- **Maintenance Inspections**: Pre-maintenance checks

#### 3.5.3 Asset Maintenance

**Purpose**: Track and manage asset maintenance activities.

**Maintenance Types**:
- **Preventive Maintenance**: Scheduled maintenance
- **Corrective Maintenance**: Repair activities
- **Emergency Maintenance**: Urgent repairs

#### 3.5.4 Condition Monitoring

**Purpose**: Track asset condition and performance metrics.

**Monitoring Areas**:
- Physical condition assessment
- Performance metrics
- Maintenance history
- Cost tracking

### 3.6 Fixed Asset Withdrawal (FAW)

**Purpose**: Manage asset retirement and disposal processes.

#### 3.6.1 Retirement Methods

**Conversion to Non-Fixed Asset**:
- Convert fixed asset to consumable/movable asset
- Maintain asset record but change classification
- Continue tracking in non-fixed asset system

**Scrap/Disposal**:
- Physical disposal of asset
- Remove from active asset records
- Record disposal costs and proceeds

**Donation**:
- Donate asset to external organization
- Record donation value and recipient
- Remove from active records

**Sale**:
- Sell asset to external party
- Record sale proceeds and costs
- Remove from active records

**Maintenance (Temporary Removal)**:
- Temporarily remove for major maintenance
- Return to active status after completion
- Track maintenance costs

#### 3.6.2 Retirement Approval Workflow

**Purpose**: Multi-level approval for asset retirement.

**Approval Process**:
1. **Retirement Request**: Create retirement request with method
2. **Value Assessment**: Assess asset value and disposal costs
3. **Approval Workflow**: Multi-level approval based on asset value
4. **Execution**: Execute retirement method
5. **Finalization**: Complete retirement process

**Business Rules**:
- Retirement method must be specified
- Approval required based on asset value
- Cannot retire assets with pending maintenance

#### 3.6.3 Disposal Processing

**Purpose**: Execute different disposal methods.

**Processing by Method**:
- **Scrap**: Physical disposal, record costs
- **Donation**: Transfer ownership, record value
- **Sale**: Execute sale, record proceeds
- **Maintenance**: Temporary removal, track costs

### 3.7 Non-Fixed Asset Acquisition (NFAA)

**Purpose**: Manage acquisition of consumable and movable assets.

#### 3.7.1 NFA Master Data

**Purpose**: Manage non-fixed asset information.

**Key Data Elements**:
- Asset classification (consumable, movable)
- Acquisition details
- Location and department
- Responsible person
- Usage tracking

#### 3.7.2 NFA Depreciation

**Purpose**: Calculate depreciation for non-fixed assets.

**Depreciation Methods**:
- Straight-line method
- Usage-based depreciation
- Accelerated methods for specific asset types

#### 3.7.3 NFA Transfer

**Purpose**: Track movement of non-fixed assets.

**Transfer Process**:
1. **Transfer Request**: Create transfer request
2. **Approval**: Simple approval process
3. **Execution**: Update location/department
4. **Notification**: Notify relevant parties

### 3.8 Non-Fixed Asset Withdrawal (NFAW)

**Purpose**: Manage retirement of non-fixed assets.

#### 3.8.1 NFA Retirement

**Purpose**: Retire non-fixed assets using various methods.

**Retirement Methods**:
- **Consumption**: Use up consumable assets
- **Disposal**: Physical disposal
- **Transfer**: Move to different classification
- **Sale**: Sell to external parties

#### 3.8.2 Disposal Methods

**Purpose**: Execute disposal of non-fixed assets.

**Methods**:
- **Scrap**: Physical disposal
- **Donation**: Donate to external organization
- **Sale**: Sell to external party
- **Maintenance**: Temporary removal for maintenance

### 3.9 Leasing / Right of Use (ROU)

**Purpose**: Manage leased assets and right-of-use arrangements.

#### 3.9.1 Contract Management

**Purpose**: Track lease agreements and contracts.

**Key Elements**:
- Lease terms and conditions
- Payment schedules
- Renewal options
- Termination clauses

#### 3.9.2 Base Amount Determination

**Purpose**: Calculate lease base amounts for accounting.

**Calculation Process**:
1. **Lease Analysis**: Analyze lease terms
2. **Present Value Calculation**: Calculate NPV of lease payments
3. **Base Amount Determination**: Determine lease base amount
4. **Accounting Treatment**: Apply appropriate accounting standards

#### 3.9.3 Present Value Calculation

**Purpose**: Calculate present value of lease payments.

**Calculation Elements**:
- Lease payments
- Discount rate
- Lease term
- Residual value

#### 3.9.4 Lease Depreciation

**Purpose**: Calculate depreciation for right-of-use assets.

**Depreciation Method**:
- Straight-line over lease term
- Consider lease payments and residual value
- Track both asset and liability

---

## 4. Supporting Processes

### 4.1 BAST (Berita Acara Serah Terima) Processing

**Purpose**: Automated processing of delivery acceptance documents from external systems.

#### 4.1.1 BAST Data Synchronization

**Process Flow**:
1. **Data Fetching**: Automated retrieval from EVIM backend API
2. **Data Validation**: Validate fetched data integrity
3. **Duplicate Detection**: Skip already processed records
4. **Data Processing**: Process new BAST records
5. **Database Storage**: Store processed data in PostgreSQL

**Key Features**:
- **Concurrent Processing**: Process multiple BAST records simultaneously
- **Smart Duplicate Detection**: Automatically skip already processed records
- **Graceful Shutdown**: Handle interruptions without data loss
- **Error Resilience**: Continue processing despite individual failures

#### 4.1.2 PDF Collection and Merging

**Process Flow**:
1. **PDF Collection**: Gather PDFs from multiple sources:
   - BAST PDF (primary document)
   - BAST History PDF (historical document)
   - Detail PDFs (supporting documents)
2. **PDF Merging**: Combine all PDFs into single document
3. **Quality Assurance**: Verify merged document integrity
4. **Storage**: Upload to AWS S3 with organized folder structure

**PDF Sources**:
- **BAST PDF**: `/api/bast/bast-pdf/{bast_id}` (binary)
- **BAST History PDF**: `/api/bast/bast-history-pdf/{bast_id}` (base64)
- **Detail PDFs**: Various supporting documents (base64)

#### 4.1.3 Invoice Processing

**Purpose**: Process invoices associated with BAST records.

**Process Flow**:
1. **Invoice Detection**: Identify BAST records with invoice_id
2. **Invoice Data Fetching**: Retrieve invoice details from API
3. **PDF Collection**: Gather invoice-related PDFs:
   - Original invoice PDFs
   - Expenditures PDF
   - IAS PDF
   - Invoice History PDF
4. **PDF Merging**: Combine invoice PDFs
5. **Storage**: Upload merged invoice PDF to S3

#### 4.1.4 S3 Storage

**Purpose**: Organized storage of processed documents in AWS S3.

**Folder Structure**:
```
<AWS_S3_PATH>/
├── 2025/
│   ├── 01/
│   │   ├── 123/
│   │   │   ├── bast_123_merged.pdf
│   │   │   └── invoice_456_merged.pdf
│   │   └── 124/
│   │       └── bast_124_merged.pdf
```

**Storage Features**:
- **Organized Structure**: Year/Month/BAST_ID folder organization
- **File Management**: Upload, download, list, delete operations
- **Access Control**: Secure access to stored documents
- **Backup**: Automated backup and recovery

### 4.2 Master Data Management

**Purpose**: Centralized management of reference data used across all business processes.

#### 4.2.1 Company Management

**Purpose**: Multi-company support for complex organizational structures.

**Key Features**:
- **Company Hierarchy**: Parent-child company relationships
- **Currency Support**: Multi-currency operations per company
- **Data Isolation**: Company-specific data segregation
- **User Access**: Company-based user access control

#### 4.2.2 Department Structure

**Purpose**: Organizational hierarchy management.

**Key Features**:
- **Hierarchical Structure**: Department hierarchy with parent-child relationships
- **Cost Centers**: Link departments to cost centers
- **Responsibility Assignment**: Assign asset responsibility to departments
- **Reporting Structure**: Support for organizational reporting

#### 4.2.3 Location & Room Management

**Purpose**: Physical location tracking for assets.

**Location Hierarchy**:
- **Locations**: High-level physical locations (buildings, sites)
- **Rooms**: Specific rooms within locations
- **Asset Placement**: Track asset placement within rooms

#### 4.2.4 Currency & Exchange Rates

**Purpose**: Multi-currency support with exchange rate management.

**Key Features**:
- **Currency Master**: Supported currencies
- **Exchange Rates**: Daily exchange rate updates
- **Rate History**: Historical exchange rate tracking
- **Conversion**: Automatic currency conversion for transactions

#### 4.2.5 Asset Categories & Classes

**Purpose**: Asset classification system for proper categorization.

**Classification Hierarchy**:
- **Asset Categories**: High-level asset types
- **Asset Classes**: Detailed classification within categories
- **Depreciation Rules**: Class-specific depreciation methods
- **Accounting Treatment**: Class-specific accounting rules

#### 4.2.6 Vendor Management

**Purpose**: Supplier and vendor information management.

**Key Features**:
- **Vendor Master**: Comprehensive vendor information
- **Contact Management**: Vendor contact details
- **Performance Tracking**: Vendor performance metrics
- **Integration**: Link vendors to procurement systems

#### 4.2.7 Employee Management

**Purpose**: User and employee information management.

**Key Features**:
- **Employee Master**: Employee information and hierarchy
- **User Accounts**: System user accounts
- **Role Assignment**: Role-based access control
- **Department Assignment**: Link employees to departments

### 4.3 Workflow Management

**Purpose**: Configurable approval workflows and user access control.

#### 4.3.1 Reviewer Configuration

**Purpose**: Set up approval hierarchies for different business processes.

**Configuration Elements**:
- **Reviewer Assignment**: Assign reviewers to specific processes
- **Approval Levels**: Define approval levels and sequences
- **Value Thresholds**: Set approval thresholds based on asset value
- **Department Routing**: Route approvals based on department

#### 4.3.2 Role-Based Permissions

**Purpose**: Granular access control based on user roles.

**Permission Types**:
- **Module Access**: Access to specific business modules
- **Function Access**: Access to specific functions within modules
- **Data Access**: Access to specific data based on company/department
- **Action Permissions**: Create, read, update, delete permissions

#### 4.3.3 Approval Routing

**Purpose**: Dynamic approval routing based on business rules.

**Routing Rules**:
- **Value-Based Routing**: Route based on asset value
- **Department-Based Routing**: Route based on department
- **Type-Based Routing**: Route based on asset type
- **Exception Handling**: Handle exceptions and escalations

---

## 5. Key Business Rules

### 5.1 Approval Workflows

#### 5.1.1 Sequential Approval

**Rule**: Previous approver must approve before next reviewer can act.

**Implementation**:
- System checks for pending approvals from previous reviewers
- Prevents out-of-sequence approvals
- Maintains approval integrity

#### 5.1.2 Rejection Handling

**Rule**: Rejected items require detailed rejection reasons.

**Implementation**:
- Mandatory rejection reason field
- Rejection reasons stored for audit
- Automatic notification to requester
- Workflow returns to original state

#### 5.1.3 Automatic Status Updates

**Rule**: System automatically updates status based on approval actions.

**Status Updates**:
- **Approved**: All reviewers approved
- **Rejected**: Any reviewer rejected
- **Pending**: Waiting for reviewer action
- **Cancelled**: Request cancelled by user

#### 5.1.4 Notification Triggers

**Rule**: Automated notifications for approval actions.

**Notification Types**:
- **Pending Approval**: Notify reviewers of pending items
- **Approval Complete**: Notify requester of approval completion
- **Rejection**: Notify requester of rejection with reasons
- **Escalation**: Notify management of overdue approvals

### 5.2 Data Status Management

#### 5.2.1 Draft Status

**Rule**: Work in progress, fully editable.

**Characteristics**:
- Can be modified by creator
- Not visible to approvers
- Can be saved and resumed later
- No approval workflow triggered

#### 5.2.2 New Status

**Rule**: Submitted for approval, limited editability.

**Characteristics**:
- Submitted to approval workflow
- Visible to assigned reviewers
- Limited editing by creator
- Triggers approval notifications

#### 5.2.3 Assigned Status

**Rule**: Post-approval assignment, read-only for most users.

**Characteristics**:
- Approved and assigned to responsible parties
- Limited editing by authorized users
- Triggers operational workflows
- Tracks assignment history

### 5.3 Financial Controls

#### 5.3.1 Currency Conversion

**Rule**: All transactions must be converted to base currency.

**Implementation**:
- Automatic conversion using current exchange rates
- Historical rate tracking for audit
- Multi-currency display options
- Conversion accuracy validation

#### 5.3.2 Budget Tracking

**Rule**: Actual costs must be tracked against budgets.

**Implementation**:
- Budget vs actual reporting
- Variance analysis and alerts
- Budget approval workflows
- Cost center allocation

#### 5.3.3 Capitalization Thresholds

**Rule**: Assets below threshold are expensed, above threshold are capitalized.

**Implementation**:
- Configurable capitalization thresholds
- Automatic expense vs capitalize decision
- Threshold-based approval routing
- Audit trail for decisions

#### 5.3.4 Depreciation Rules

**Rule**: Depreciation must follow accounting standards and company policies.

**Implementation**:
- Method selection based on asset class
- Useful life determination
- Salvage value calculation
- Tax vs commercial depreciation tracking

---

## 6. Integration Points

### 6.1 External API Integration

#### 6.1.1 BAST Data from EVIM Backend

**Integration Type**: REST API with authentication

**Data Flow**:
1. **Authentication**: Token-based authentication
2. **Data Fetching**: Retrieve BAST records from external API
3. **Data Processing**: Process and validate fetched data
4. **Storage**: Store processed data in local database
5. **Document Management**: Fetch and merge related PDFs

**Key Endpoints**:
- `/api/bast/detail/{id}`: BAST detail information
- `/api/bast/bast-pdf/{id}`: BAST PDF document
- `/api/bast/bast-history-pdf/{id}`: BAST history PDF
- `/api/invoices/detail/{id}`: Invoice information
- `/api/invoices/pdf/expenditures/{contract_no}`: Expenditures PDF

#### 6.1.2 Vendor Synchronization

**Integration Type**: Periodic synchronization

**Process Flow**:
1. **Vendor Data Fetching**: Retrieve vendor information
2. **Data Validation**: Validate vendor data integrity
3. **Local Update**: Update local vendor master data
4. **Change Tracking**: Track vendor data changes

#### 6.1.3 Invoice Data Retrieval

**Integration Type**: On-demand data retrieval

**Process Flow**:
1. **Invoice Identification**: Identify invoices associated with BAST
2. **Data Fetching**: Retrieve invoice details
3. **PDF Collection**: Gather invoice-related documents
4. **Document Processing**: Merge and store invoice documents

### 6.2 Internal Service Communication

#### 6.2.1 API Gateway Routing

**Purpose**: Central routing point for all external requests.

**Routing Rules**:
- **Authentication**: Validate user authentication
- **Authorization**: Check user permissions
- **Service Discovery**: Route to appropriate microservice
- **Load Balancing**: Distribute load across service instances
- **Rate Limiting**: Control request rates per user

#### 6.2.2 Authentication (Laravel Sanctum)

**Purpose**: Secure authentication across all services.

**Authentication Flow**:
1. **Login**: User authenticates with credentials
2. **Token Generation**: Generate secure API token
3. **Token Validation**: Validate token for each request
4. **Permission Check**: Verify user permissions
5. **Session Management**: Manage user sessions

#### 6.2.3 Activity Logging

**Purpose**: Comprehensive audit trail of all system activities.

**Logged Activities**:
- **User Actions**: Login, logout, data changes
- **System Events**: Service interactions, errors
- **Data Changes**: Create, update, delete operations
- **Approval Actions**: Approval and rejection activities

#### 6.2.4 File Storage (AWS S3)

**Purpose**: Secure cloud storage for documents and files.

**Storage Features**:
- **Document Storage**: PDFs, images, and other documents
- **Organized Structure**: Hierarchical folder organization
- **Access Control**: Secure access to stored files
- **Backup and Recovery**: Automated backup and recovery
- **Version Control**: File version management

---

## 7. Reports & Analytics

### 7.1 Financial Reports

#### 7.1.1 Depreciation Reports

**Straight-Line Depreciation Report**:
- Asset-wise depreciation calculation
- Monthly/yearly depreciation schedules
- Accumulated depreciation tracking
- Net book value calculations

**Double Declining Balance Report**:
- Accelerated depreciation calculations
- Year-over-year depreciation comparison
- Tax vs commercial depreciation analysis
- Depreciation method effectiveness

#### 7.1.2 Asset History Reports

**Asset Lifecycle Report**:
- Complete asset history from acquisition to disposal
- Transfer history between locations/departments
- Maintenance history and costs
- Depreciation history and adjustments

**Asset Value Reports**:
- Current asset values by category/class
- Historical value trends
- Asset appreciation/depreciation analysis
- Portfolio value analysis

#### 7.1.3 Budget vs Actual Reports

**Project Budget Analysis**:
- Budget vs actual cost comparison
- Variance analysis and explanations
- Cost center performance
- Budget utilization trends

### 7.2 Operational Reports

#### 7.2.1 Asset Tagging Status

**Tagging Progress Report**:
- Tagged vs untagged assets
- Tagging progress by department
- Missing or damaged tags
- Tag scanning frequency

#### 7.2.2 Physical Count Reports

**Count Results Report**:
- Physical count vs system records
- Variance analysis and explanations
- Count accuracy by location
- Count frequency and scheduling

#### 7.2.3 Transfer History

**Asset Transfer Report**:
- Transfer history by asset
- Transfer patterns by department
- Transfer approval times
- Transfer cost analysis

#### 7.2.4 Maintenance Schedules

**Maintenance Planning Report**:
- Upcoming maintenance schedules
- Maintenance cost analysis
- Maintenance effectiveness
- Maintenance backlog

---

## 8. Data Flow Diagrams

### 8.1 Overall System Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[Next.js Frontend] --> B[React Components]
        B --> C[Redux Store]
    end
    
    subgraph "API Gateway"
        D[Laravel API Gateway] --> E[Authentication]
        E --> F[Authorization]
        F --> G[Routing]
    end
    
    subgraph "Microservices"
        H[AUC Service] --> I[APC Service]
        I --> J[FAA Service]
        J --> K[FAW Service]
        K --> L[NFAM Service]
        L --> M[NFAW Service]
        M --> N[ROU Service]
    end
    
    subgraph "Supporting Services"
        O[Auth Service] --> P[User Service]
        P --> Q[Master Service]
        Q --> R[Golang Service]
        R --> S[Node.js Service]
    end
    
    subgraph "Data Layer"
        T[PostgreSQL] --> U[AWS S3]
        U --> V[External APIs]
    end
    
    A --> D
    D --> H
    H --> T
    R --> U
    R --> V
```

### 8.2 Approval Workflow Pattern

```mermaid
graph TD
    A[Request Creation] --> B[Submit for Approval]
    B --> C{First Reviewer}
    C -->|Approve| D{Next Reviewer}
    C -->|Reject| E[Return to Creator]
    D -->|Approve| F{All Reviewers?}
    D -->|Reject| E
    F -->|No| D
    F -->|Yes| G[Approval Complete]
    E --> H[Update Request]
    H --> B
    G --> I[Execute Action]
```

### 8.3 Asset Lifecycle Stages

```mermaid
graph LR
    A[Asset Under Construction] --> B[Project Completion]
    B --> C[Fixed Asset Acquisition]
    C --> D[Asset Monitoring]
    D --> E[Asset Transfer]
    E --> F[Asset Retirement]
    F --> G[Disposal]
    
    A --> H[WBS Assignment]
    B --> I[Capitalization]
    C --> J[Depreciation]
    D --> K[Maintenance]
    E --> L[Location Change]
    F --> M[Retirement Method]
```

### 8.4 BAST Processing Pipeline

```mermaid
graph TD
    A[BAST Data Fetch] --> B[Duplicate Check]
    B -->|New| C[Process BAST]
    B -->|Exists| D[Skip Processing]
    C --> E[Fetch BAST PDF]
    E --> F[Fetch History PDF]
    F --> G[Collect Detail PDFs]
    G --> H[Merge All PDFs]
    H --> I[Upload to S3]
    I --> J[Save to Database]
    J --> K[Process Invoice]
    K --> L[Complete Processing]
```

### 8.5 Depreciation Calculation Flow

```mermaid
graph TD
    A[Asset Creation] --> B[Depreciation Setup]
    B --> C[Method Selection]
    C --> D{Straight Line?}
    D -->|Yes| E[SL Calculation]
    D -->|No| F{Double Declining?}
    F -->|Yes| G[DD Calculation]
    F -->|No| H[Other Method]
    E --> I[Monthly Depreciation]
    G --> I
    H --> I
    I --> J[Update Asset Value]
    J --> K[Generate Reports]
```

---

## Conclusion

The Asset Management System (AMS) provides a comprehensive solution for managing the complete lifecycle of organizational assets. Through its microservices architecture, the system supports complex business processes while maintaining data integrity and providing robust audit trails.

The system's key strengths include:

1. **Comprehensive Coverage**: End-to-end asset lifecycle management
2. **Flexible Architecture**: Microservices design allows for scalability and maintenance
3. **Robust Workflows**: Multi-level approval processes with proper controls
4. **Integration Capabilities**: Seamless integration with external systems
5. **Audit Compliance**: Complete audit trails for regulatory compliance
6. **User-Friendly Interface**: Modern web interface for ease of use

The business processes documented in this document provide the foundation for effective asset management, ensuring compliance with accounting standards while optimizing asset utilization and cost control.

---

*This document serves as the definitive guide to the business processes within the Asset Management System (AMS). For technical implementation details, refer to the individual service documentation and API specifications.*
