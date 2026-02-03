# Design Document: AWS DevChakra

## Overview

AWS DevChakra is a serverless Infrastructure as Code (IaC) platform that automates the complete lifecycle of AWS sandbox environments for students. The system uses a hub-and-spoke architecture where a central Management Account orchestrates the creation and deletion of isolated Sandbox Accounts via AWS Organizations. Each student receives a dedicated AWS account with pre-configured resources, strict security controls, and automated budget enforcement.

The platform is designed for massive scale (millions of users) using serverless technologies: AWS Lambda for orchestration, DynamoDB for state management, and API Gateway for external integration. Terraform serves as the IaC engine for provisioning baseline resources in each sandbox account.

### Key Design Principles

1. **Zero Manual Intervention**: All operations are API-driven and fully automated
2. **Security by Default**: Least privilege IAM roles and complete account isolation
3. **Cost Containment**: Hard budget limits with automated alerts
4. **Serverless Scalability**: No capacity planning required, scales automatically
5. **Idempotent Operations**: Safe to retry any operation without side effects

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Management Account                          │
│                                                                   │
│  ┌──────────────┐      ┌─────────────────────┐                 │
│  │ API Gateway  │─────▶│ Orchestration       │                 │
│  │ Endpoint     │      │ Lambda (Python 3.11)│                 │
│  └──────────────┘      └──────────┬──────────┘                 │
│                                    │                             │
│                                    ▼                             │
│                        ┌─────────────────────┐                  │
│                        │ DynamoDB State Table│                  │
│                        │ (user_id → account) │                  │
│                        └─────────────────────┘                  │
│                                    │                             │
└────────────────────────────────────┼─────────────────────────────┘
                                     │
                                     │ AWS Organizations
                                     │ + STS AssumeRole
                                     ▼
        ┌────────────────────────────────────────────────┐
        │         Student Sandbox Accounts               │
        │  (One per student, isolated via Organizations) │
        │                                                 │
        │  ┌──────────────────────────────────────────┐ │
        │  │ IAM Roles:                               │ │
        │  │  • StudentExecutionRole (least privilege)│ │
        │  │  • CrossAccountDeploymentRole (admin)    │ │
        │  └──────────────────────────────────────────┘ │
        │                                                 │
        │  ┌──────────────────────────────────────────┐ │
        │  │ Resources:                               │ │
        │  │  • S3 Bucket (devchakra-projects-{id})  │ │
        │  │  • AWS Budget ($1.00 limit)             │ │
        │  │  • SNS Topic (budget alerts)            │ │
        │  └──────────────────────────────────────────┘ │
        └────────────────────────────────────────────────┘
```

### Workflow: Sandbox Creation

```
DevChakra Backend
      │
      │ POST /sandbox
      │ { action: "CREATE", user_id: "...", user_email: "..." }
      ▼
API Gateway
      │
      │ Invoke
      ▼
Orchestration Lambda
      │
      ├─▶ 1. Check State_Table for existing account
      │   (Idempotency check)
      │
      ├─▶ 2. Call organizations:CreateAccount
      │   (Create new AWS account)
      │
      ├─▶ 3. Poll organizations:DescribeAccount
      │   (Wait for account to be ACTIVE)
      │
      ├─▶ 4. Call sts:AssumeRole
      │   (Assume CrossAccountDeploymentRole)
      │
      ├─▶ 5. Execute Terraform
      │   • Write baseline template to /tmp
      │   • terraform init
      │   • terraform apply -auto-approve
      │   (Provision IAM roles, S3, Budget, SNS)
      │
      ├─▶ 6. Update State_Table
      │   (Store user_id → account_id mapping)
      │
      └─▶ 7. Return success response
          { account_id: "...", status: "active" }
```

### Workflow: Sandbox Deletion

```
DevChakra Backend
      │
      │ POST /sandbox
      │ { action: "DELETE", user_id: "..." }
      ▼
API Gateway
      │
      │ Invoke
      ▼
Orchestration Lambda
      │
      ├─▶ 1. Query State_Table by user_id
      │   (Retrieve account_id)
      │
      ├─▶ 2. Call organizations:CloseAccount
      │   (Close AWS account)
      │
      ├─▶ 3. Update State_Table
      │   (Mark status as "deleted")
      │
      └─▶ 4. Return success response
          { status: "deleted" }
```

## Components and Interfaces

### 1. API Gateway Endpoint

**Purpose**: Provides HTTPS endpoint for DevChakra backend to trigger sandbox operations.

**Configuration**:
- REST API with POST method on `/sandbox` resource
- Lambda proxy integration with Orchestration Lambda
- Request validation enabled

**Request Schema**:
```json
{
  "action": "CREATE" | "DELETE",
  "user_id": "string (required)",
  "user_email": "string (required for CREATE)"
}
```

**Response Schema**:
```json
{
  "statusCode": 200 | 400 | 500,
  "body": {
    "account_id": "string (for CREATE)",
    "status": "active" | "deleted" | "failed",
    "message": "string (error details if failed)"
  }
}
```

### 2. Orchestration Lambda

**Purpose**: Core orchestration logic for sandbox lifecycle management.

**Runtime**: Python 3.11

**Handler**: `orchestration_lambda.lambda_handler`

**Environment Variables**:
- `STATE_TABLE_NAME`: DynamoDB table name for state tracking
- `MANAGEMENT_ACCOUNT_ID`: AWS account ID of Management Account
- `TERRAFORM_VERSION`: Version of Terraform binary to use

**Key Functions**:

```python
def lambda_handler(event: dict, context: Any) -> dict:
    """
    Main entry point for Lambda invocations.
    Routes to create_sandbox or delete_sandbox based on action.
    """

def create_sandbox(user_id: str, user_email: str) -> dict:
    """
    Creates a new sandbox account with baseline resources.
    Returns account_id and status.
    """

def delete_sandbox(user_id: str) -> dict:
    """
    Closes an existing sandbox account.
    Returns deletion status.
    """

def check_existing_account(user_id: str) -> Optional[dict]:
    """
    Queries State_Table to check if account already exists.
    Returns account record or None.
    """

def create_aws_account(user_id: str, user_email: str) -> str:
    """
    Creates AWS account via Organizations API.
    Polls until account is ACTIVE.
    Returns account_id.
    """

def assume_deployment_role(account_id: str, user_id: str) -> dict:
    """
    Assumes CrossAccountDeploymentRole in target account.
    Returns temporary credentials.
    """

def provision_baseline_resources(account_id: str, user_id: str, user_email: str, credentials: dict) -> None:
    """
    Executes Terraform to provision baseline template.
    Raises exception on failure.
    """

def execute_terraform(template_dir: str, credentials: dict) -> dict:
    """
    Runs terraform init and apply in specified directory.
    Returns Terraform outputs.
    """

def update_state_table(user_id: str, account_id: str, status: str, user_email: str) -> None:
    """
    Updates DynamoDB State_Table with account information.
    """

def close_aws_account(account_id: str) -> None:
    """
    Closes AWS account via Organizations API.
    """
```

**Dependencies** (requirements.txt):
```
boto3==1.34.0
```

**Deployment Package**:
- Python code and dependencies
- Terraform binary (linux_amd64)
- Baseline Terraform templates

### 3. DynamoDB State Table

**Purpose**: Tracks mapping between user_id and sandbox account_id.

**Table Name**: `devchakra-sandbox-state`

**Schema**:
- **Partition Key**: `user_id` (String)
- **Attributes**:
  - `account_id` (String): AWS account ID
  - `user_email` (String): Student email address
  - `status` (String): "active", "failed", or "deleted"
  - `created_at` (Number): Unix timestamp of creation
  - `updated_at` (Number): Unix timestamp of last update

**Capacity Mode**: On-demand (automatic scaling)

**Indexes**: None required (queries by partition key only)

### 4. Terraform Baseline Template

**Purpose**: Defines infrastructure to be provisioned in each Sandbox Account.

**File Structure**:
```
terraform_sandbox_template/
├── main.tf          # Budget, S3, SNS resources
├── iam.tf           # IAM roles and policies
├── variables.tf     # Input variables
└── outputs.tf       # Output values
```

**Input Variables**:
- `user_id`: Unique identifier for the student
- `user_email`: Email address for budget alerts
- `management_account_id`: Account ID to trust for cross-account role

**Resources Provisioned**:

1. **S3 Bucket**: `devchakra-projects-${user_id}`
   - Versioning enabled
   - Server-side encryption enabled
   - Block public access enabled

2. **StudentExecutionRole** (IAM Role):
   - Trusted by: Students (via AWS Console/CLI)
   - Permissions: Lambda (create, update, invoke), S3 (get/put on project bucket), API Gateway (create, POST), IAM (PassRole for self)
   - Explicit deny on all other actions

3. **CrossAccountDeploymentRole** (IAM Role):
   - Trusted by: Orchestration Lambda in Management Account
   - Permissions: AdministratorAccess (for provisioning)

4. **AWS Budget**:
   - Budget amount: $1.00 USD
   - Time period: Monthly
   - Alerts at 80% and 100% thresholds

5. **SNS Topic**: `devchakra-budget-alerts-${user_id}`
   - Subscription: Email to user_email
   - Used by AWS Budget for notifications

**Terraform Configuration**:

```hcl
# main.tf (excerpt)
resource "aws_s3_bucket" "project_bucket" {
  bucket = "devchakra-projects-${var.user_id}"
  
  tags = {
    Purpose = "DevChakra Student Projects"
    UserId  = var.user_id
  }
}

resource "aws_budgets_budget" "sandbox_budget" {
  name              = "devchakra-sandbox-budget-${var.user_id}"
  budget_type       = "COST"
  limit_amount      = "1.0"
  limit_unit        = "USD"
  time_period_start = "2024-01-01_00:00"
  time_unit         = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type            = "PERCENTAGE"
    notification_type         = "ACTUAL"
    subscriber_email_addresses = [var.user_email]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type            = "PERCENTAGE"
    notification_type         = "ACTUAL"
    subscriber_email_addresses = [var.user_email]
  }
}
```

```hcl
# iam.tf (excerpt)
resource "aws_iam_role" "student_execution_role" {
  name = "StudentExecutionRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "student_execution_policy" {
  name = "StudentExecutionPolicy"
  role = aws_iam_role.student_execution_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "lambda:CreateFunction",
          "lambda:UpdateFunctionCode",
          "lambda:InvokeFunction",
          "s3:PutObject",
          "s3:GetObject",
          "apigateway:CreateRestApi",
          "apigateway:POST"
        ]
        Resource = [
          "arn:aws:lambda:*:${data.aws_caller_identity.current.account_id}:function:*",
          "arn:aws:s3:::devchakra-projects-${var.user_id}/*",
          "arn:aws:apigateway:*::/*"
        ]
      },
      {
        Effect = "Allow"
        Action = "iam:PassRole"
        Resource = aws_iam_role.student_execution_role.arn
        Condition = {
          StringEquals = {
            "iam:PassedToService": "lambda.amazonaws.com"
          }
        }
      },
      {
        Effect = "Deny"
        NotAction = [
          "lambda:CreateFunction",
          "lambda:UpdateFunctionCode",
          "lambda:InvokeFunction",
          "s3:PutObject",
          "s3:GetObject",
          "apigateway:CreateRestApi",
          "apigateway:POST",
          "iam:PassRole"
        ]
        Resource = "*"
      }
    ]
  })
}

resource "aws_iam_role" "cross_account_deployment_role" {
  name = "CrossAccountDeploymentRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${var.management_account_id}:role/OrchestrationLambdaRole"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "deployment_admin_access" {
  role       = aws_iam_role.cross_account_deployment_role.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}
```

### 5. IAM Roles and Policies

#### OrchestrationLambdaRole (Management Account)

**Purpose**: Grants Orchestration Lambda permissions to manage Organizations and State Table.

**Trust Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Service": "lambda.amazonaws.com"
    },
    "Action": "sts:AssumeRole"
  }]
}
```

**Permissions Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "organizations:CreateAccount",
        "organizations:CloseAccount",
        "organizations:DescribeAccount",
        "organizations:DescribeCreateAccountStatus"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::*:role/CrossAccountDeploymentRole"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/devchakra-sandbox-state"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

## Data Models

### State Table Record

```python
from typing import Literal
from dataclasses import dataclass

@dataclass
class SandboxAccountRecord:
    """Represents a sandbox account record in DynamoDB."""
    user_id: str
    account_id: str
    user_email: str
    status: Literal["active", "failed", "deleted"]
    created_at: int  # Unix timestamp
    updated_at: int  # Unix timestamp
```

### API Request/Response Models

```python
from typing import Literal, Optional
from dataclasses import dataclass

@dataclass
class SandboxRequest:
    """Request payload for sandbox operations."""
    action: Literal["CREATE", "DELETE"]
    user_id: str
    user_email: Optional[str] = None  # Required for CREATE

@dataclass
class SandboxResponse:
    """Response payload for sandbox operations."""
    statusCode: int
    body: dict  # Contains account_id, status, message
```

### Terraform Variables Model

```python
@dataclass
class TerraformVariables:
    """Variables passed to Terraform baseline template."""
    user_id: str
    user_email: str
    management_account_id: str
```

## Correctness Properties


*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, several redundancies were identified:
- Requirements 5.2, 5.3, 5.4, 5.5 duplicate requirements from sections 3 and 4
- Requirements 6.2, 6.4, 6.5 duplicate requirements from sections 1 and 2
- Requirements 7.5 and 11.1 duplicate requirements 3.7 and 1.3
- Requirement 14.4 duplicates requirement 11.4

These redundant properties have been consolidated into comprehensive properties below.

### Core Orchestration Properties

**Property 1: Sandbox Creation Completeness**
*For any* valid user_id and user_email, when a CREATE request is processed successfully, the system should create a new AWS account via Organizations, provision all baseline resources via Terraform, store the account mapping in the State_Table, and return a success response containing the account_id.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4, 1.5, 1.6**

**Property 2: Sandbox Deletion Completeness**
*For any* valid user_id with an existing active sandbox account, when a DELETE request is processed successfully, the system should retrieve the account_id from the State_Table, close the AWS account via Organizations, update the State_Table status to "deleted", and return a success response.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

**Property 3: Error Response Consistency**
*For any* operation that fails at any step, the Orchestration Lambda should return an error response with a descriptive failure message and appropriate HTTP status code.
**Validates: Requirements 1.7, 2.6, 11.4, 14.5**

### Idempotency Properties

**Property 4: Create Idempotency**
*For any* user_id with an existing active sandbox account, when a CREATE request is received, the system should return the existing account_id without creating a new account or modifying existing resources.
**Validates: Requirements 12.1**

**Property 5: Delete Idempotency**
*For any* user_id that does not exist in the State_Table or has status "deleted", when a DELETE request is received, the system should return a success response without attempting account closure.
**Validates: Requirements 12.2**

### Security and Isolation Properties

**Property 6: Account Isolation**
*For any* created sandbox account, the account should be a separate AWS account within Organizations, ensuring complete resource isolation from other sandbox accounts and the Management Account.
**Validates: Requirements 3.1**

**Property 7: StudentExecutionRole Least Privilege**
*For any* created sandbox account, the StudentExecutionRole should have permissions for only the explicitly allowed actions (Lambda create/update/invoke, S3 get/put on project bucket, API Gateway create/POST, IAM PassRole for self) and should explicitly deny all other actions.
**Validates: Requirements 3.2, 3.3, 3.4**

**Property 8: CrossAccountDeploymentRole Trust Policy**
*For any* created sandbox account, the CrossAccountDeploymentRole should trust only the Orchestration Lambda from the Management Account and should have AdministratorAccess permissions.
**Validates: Requirements 3.5, 3.6**

**Property 9: Orchestration Lambda Isolation**
*For any* action performed by the Orchestration Lambda, it should not have direct permissions to perform actions within sandbox accounts except via assuming the CrossAccountDeploymentRole.
**Validates: Requirements 3.7, 7.5**

### Cost Control Properties

**Property 10: Budget Provisioning**
*For any* created sandbox account, an AWS Budget should be provisioned with a limit of exactly $1.00 USD and configured with alert thresholds at 80% and 100%.
**Validates: Requirements 4.1, 4.3, 4.4**

**Property 11: Budget Alert Configuration**
*For any* created sandbox account, the AWS Budget should be configured to send alert notifications to an SNS topic, and the SNS topic should be configured to notify the user_email provided during account creation.
**Validates: Requirements 4.2, 4.5**

### Baseline Resource Properties

**Property 12: S3 Bucket Provisioning**
*For any* created sandbox account with user_id, an S3 bucket named "devchakra-projects-{user_id}" should be provisioned with versioning enabled, encryption enabled, and public access blocked.
**Validates: Requirements 5.1**

**Property 13: Baseline Resource Completeness**
*For any* created sandbox account, all baseline resources (StudentExecutionRole, CrossAccountDeploymentRole, S3 bucket, AWS Budget, SNS topic) should be provisioned successfully via Terraform.
**Validates: Requirements 5.2, 5.3, 5.4, 5.5 (consolidated)**

### State Management Properties

**Property 14: State Table Record Structure**
*For any* sandbox account record stored in the State_Table, the record should include all required fields: user_id (partition key), account_id, user_email, status, created_at, and updated_at.
**Validates: Requirements 6.3**

**Property 15: State Table Create-Retrieve Round Trip**
*For any* user_id and account_id stored in the State_Table during sandbox creation, querying the State_Table with that user_id should return the same account_id.
**Validates: Requirements 1.5, 6.2 (consolidated)**

**Property 16: State Table Delete Update**
*For any* user_id with an active sandbox account, after successful deletion, querying the State_Table should show the status as "deleted".
**Validates: Requirements 2.3, 6.4 (consolidated)**

### IAM Permission Properties

**Property 17: Orchestration Lambda Organizations Permissions**
*For any* Orchestration Lambda role policy, it should include permissions for organizations:CreateAccount, organizations:CloseAccount, organizations:DescribeAccount, and organizations:DescribeCreateAccountStatus.
**Validates: Requirements 7.1**

**Property 18: Orchestration Lambda AssumeRole Permissions**
*For any* Orchestration Lambda role policy, it should include permissions for sts:AssumeRole on the CrossAccountDeploymentRole resource pattern.
**Validates: Requirements 7.2**

**Property 19: Orchestration Lambda DynamoDB Permissions**
*For any* Orchestration Lambda role policy, it should include permissions for dynamodb:PutItem, dynamodb:GetItem, and dynamodb:UpdateItem on the State_Table resource.
**Validates: Requirements 7.3**

**Property 20: Orchestration Lambda Logging Permissions**
*For any* Orchestration Lambda role policy, it should include permissions for logs:CreateLogGroup, logs:CreateLogStream, and logs:PutLogEvents.
**Validates: Requirements 7.4**

### API Gateway Properties

**Property 21: Request Validation**
*For any* request received by the API Gateway, if the request is missing required fields (action, user_id, or user_email for CREATE), the API Gateway should return a 400 Bad Request response.
**Validates: Requirements 8.2, 8.3**

**Property 22: Lambda Invocation**
*For any* valid request received by the API Gateway, the request payload should be passed to the Orchestration Lambda for processing.
**Validates: Requirements 8.4**

**Property 23: Response Pass-Through**
*For any* Lambda execution result, the API Gateway should return the Lambda's response to the caller with the appropriate HTTP status code (200 for success, 400 for bad request, 500 for internal errors).
**Validates: Requirements 8.5, 8.6**

### Terraform Execution Properties

**Property 24: Terraform File Preparation**
*For any* sandbox provisioning operation, the Orchestration Lambda should write all Baseline Template files to the Lambda temporary directory before executing Terraform.
**Validates: Requirements 10.2**

**Property 25: Terraform Execution Sequence**
*For any* sandbox provisioning operation, the Orchestration Lambda should execute "terraform init" followed by "terraform apply -auto-approve" in the template directory.
**Validates: Requirements 10.3, 10.4**

**Property 26: Terraform Output Capture**
*For any* successful Terraform execution, the Orchestration Lambda should capture and store the Terraform outputs.
**Validates: Requirements 10.5**

**Property 27: Terraform Error Handling**
*For any* failed Terraform execution, the Orchestration Lambda should capture the error output (stdout and stderr) and include it in the error response.
**Validates: Requirements 10.6**

### Cross-Account Role Properties

**Property 28: Credential Propagation**
*For any* sandbox provisioning operation, the Orchestration Lambda should provide the assumed CrossAccountDeploymentRole credentials to Terraform via AWS environment variables (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN).
**Validates: Requirements 11.2**

**Property 29: Session Name Audit Trail**
*For any* CrossAccountDeploymentRole assumption, the Orchestration Lambda should set a session name that includes the user_id for audit purposes.
**Validates: Requirements 11.3**

### Logging Properties

**Property 30: Request Logging**
*For any* incoming API request, the Orchestration Lambda should log the request with user_id and action in structured JSON format.
**Validates: Requirements 13.1, 13.6**

**Property 31: AWS API Call Logging**
*For any* AWS Organizations API call, the Orchestration Lambda should log the request parameters and response in structured JSON format.
**Validates: Requirements 13.2, 13.6**

**Property 32: Terraform Output Logging**
*For any* Terraform execution, the Orchestration Lambda should log all stdout and stderr output in structured JSON format.
**Validates: Requirements 13.3, 13.6**

**Property 33: State Table Operation Logging**
*For any* DynamoDB State_Table operation, the Orchestration Lambda should log the operation with keys and values in structured JSON format.
**Validates: Requirements 13.4, 13.6**

**Property 34: Error Stack Trace Logging**
*For any* error that occurs during execution, the Orchestration Lambda should log the complete error stack trace in structured JSON format.
**Validates: Requirements 13.5, 13.6**

### Error Handling and Recovery Properties

**Property 35: Account Creation Failure Atomicity**
*For any* sandbox creation operation where AWS Organizations account creation fails, the Orchestration Lambda should return an error response without updating the State_Table, ensuring no orphaned state records.
**Validates: Requirements 14.1**

**Property 36: Terraform Failure State Tracking**
*For any* sandbox creation operation where Terraform provisioning fails, the Orchestration Lambda should update the State_Table with status "failed" and log the failure details.
**Validates: Requirements 14.2**

**Property 37: State Table Retry Logic**
*For any* State_Table operation that fails with a transient error, the Orchestration Lambda should retry up to 3 times with exponential backoff before returning an error.
**Validates: Requirements 14.3**

### Exception Handling Properties

**Property 38: Boto3 Exception Handling**
*For any* Boto3 exception raised during AWS API calls, the Orchestration Lambda should catch the exception, log it appropriately, and return a descriptive error response to the caller.
**Validates: Requirements 15.5**

## Error Handling

### Error Categories

1. **Validation Errors** (HTTP 400)
   - Missing required fields (user_id, user_email for CREATE)
   - Invalid action type
   - Malformed request payload

2. **Resource Not Found Errors** (HTTP 404)
   - User_id does not exist in State_Table for DELETE operations
   - Account_id not found in Organizations

3. **AWS Service Errors** (HTTP 500)
   - Organizations API failures (CreateAccount, CloseAccount)
   - DynamoDB operation failures
   - STS AssumeRole failures
   - Terraform execution failures

4. **Transient Errors** (HTTP 503)
   - DynamoDB throttling
   - Organizations rate limiting
   - Temporary service unavailability

### Error Response Format

All error responses follow a consistent structure:

```json
{
  "statusCode": 400 | 404 | 500 | 503,
  "body": {
    "error": "ErrorType",
    "message": "Human-readable error description",
    "details": {
      "user_id": "...",
      "operation": "CREATE | DELETE",
      "failure_point": "account_creation | terraform_provisioning | state_update",
      "aws_error_code": "..." // If applicable
    }
  }
}
```

### Error Handling Strategies

**Organizations Account Creation Failures**:
- Log the Organizations API error response
- Do NOT update State_Table
- Return error response with Organizations error code
- Allow retry (idempotency check will prevent duplicates)

**Terraform Provisioning Failures**:
- Capture Terraform stdout and stderr
- Log complete Terraform output
- Update State_Table with status "failed" and account_id
- Return error response with Terraform error details
- Account remains in Organizations but marked as failed

**State_Table Operation Failures**:
- Implement exponential backoff retry (3 attempts)
- Log each retry attempt
- If all retries fail, return error response
- For CREATE operations, account may be orphaned (requires manual cleanup)

**Cross-Account Role Assumption Failures**:
- Log the STS error response
- Check if CrossAccountDeploymentRole exists (may indicate Terraform failure)
- Return error response with IAM error details
- Do NOT update State_Table if assumption fails during CREATE

**API Gateway Validation Failures**:
- Return 400 Bad Request immediately
- Do NOT invoke Lambda
- Include specific validation error in response

### Retry and Idempotency

**Safe to Retry**:
- CREATE operations (idempotency check prevents duplicates)
- DELETE operations (idempotency check handles already-deleted accounts)
- State_Table queries (read operations)

**Requires Caution**:
- Organizations CloseAccount (check account status first)
- Terraform apply (may partially provision resources)

**Automatic Retries**:
- State_Table operations: 3 attempts with exponential backoff (100ms, 200ms, 400ms)
- Organizations DescribeAccount polling: Up to 30 attempts with 10-second intervals (5 minutes total)

## Testing Strategy

### Dual Testing Approach

The AWS DevChakra platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific error scenarios (missing fields, invalid account IDs)
- Edge cases (empty strings, special characters in user_id)
- Mock AWS API responses for deterministic testing
- Integration between Lambda and API Gateway
- Terraform template validation

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random user_ids and emails
- Test idempotency with duplicate requests
- Verify state consistency across operations
- Test error handling with injected failures
- Validate IAM policy structures

### Property-Based Testing Configuration

**Library**: Hypothesis (Python)

**Configuration**:
- Minimum 100 iterations per property test
- Custom generators for AWS resource identifiers
- Stateful testing for workflow sequences

**Test Tagging Format**:
Each property test must include a comment referencing the design property:
```python
# Feature: aws-devchakra, Property 1: Sandbox Creation Completeness
@given(user_id=aws_user_id(), user_email=email_address())
def test_sandbox_creation_completeness(user_id, user_email):
    # Test implementation
```

### Test Organization

```
tests/
├── unit/
│   ├── test_api_gateway_validation.py
│   ├── test_lambda_handler.py
│   ├── test_terraform_execution.py
│   ├── test_state_table_operations.py
│   └── test_error_handling.py
├── property/
│   ├── test_orchestration_properties.py
│   ├── test_idempotency_properties.py
│   ├── test_security_properties.py
│   ├── test_state_management_properties.py
│   └── test_error_handling_properties.py
├── integration/
│   ├── test_end_to_end_create.py
│   └── test_end_to_end_delete.py
└── fixtures/
    ├── mock_aws_responses.py
    └── terraform_templates.py
```

### Key Testing Considerations

**Mocking AWS Services**:
- Use `moto` library for mocking AWS services (Organizations, DynamoDB, STS)
- Use `unittest.mock` for Terraform subprocess calls
- Create fixtures for common AWS API responses

**Terraform Testing**:
- Use `terraform validate` to verify template syntax
- Mock Terraform execution in unit tests
- Use Terraform's testing framework for template validation
- Test with actual Terraform execution in integration tests (with cleanup)

**State Management Testing**:
- Test concurrent operations with threading
- Verify State_Table consistency after failures
- Test retry logic with transient failures

**Security Testing**:
- Verify IAM policies match least privilege requirements
- Test that StudentExecutionRole cannot access other accounts
- Verify CrossAccountDeploymentRole trust policy

**Performance Testing**:
- Measure Lambda cold start time with Terraform binary
- Test Lambda timeout handling (15-minute max)
- Verify DynamoDB query performance

### Property Test Examples

**Example 1: Create Idempotency**
```python
# Feature: aws-devchakra, Property 4: Create Idempotency
@given(user_id=aws_user_id(), user_email=email_address())
def test_create_idempotency(user_id, user_email):
    """
    For any user_id with an existing active sandbox account,
    when a CREATE request is received, the system should return
    the existing account_id without creating a new account.
    """
    # First CREATE request
    response1 = create_sandbox(user_id, user_email)
    account_id1 = response1['account_id']
    
    # Second CREATE request (duplicate)
    response2 = create_sandbox(user_id, user_email)
    account_id2 = response2['account_id']
    
    # Should return same account_id
    assert account_id1 == account_id2
    
    # Should not create a second account
    assert get_account_count_for_user(user_id) == 1
```

**Example 2: State Table Round Trip**
```python
# Feature: aws-devchakra, Property 15: State Table Create-Retrieve Round Trip
@given(user_id=aws_user_id(), account_id=aws_account_id(), user_email=email_address())
def test_state_table_round_trip(user_id, account_id, user_email):
    """
    For any user_id and account_id stored in the State_Table,
    querying with that user_id should return the same account_id.
    """
    # Store record
    update_state_table(user_id, account_id, "active", user_email)
    
    # Retrieve record
    record = check_existing_account(user_id)
    
    # Verify round trip
    assert record is not None
    assert record['account_id'] == account_id
    assert record['user_email'] == user_email
    assert record['status'] == "active"
```

**Example 3: Error Response Consistency**
```python
# Feature: aws-devchakra, Property 3: Error Response Consistency
@given(user_id=aws_user_id(), failure_point=sampled_from(['account_creation', 'terraform', 'state_update']))
def test_error_response_consistency(user_id, failure_point):
    """
    For any operation that fails at any step, the system should
    return an error response with descriptive failure message.
    """
    # Inject failure at specified point
    with inject_failure(failure_point):
        response = create_sandbox(user_id, "test@example.com")
    
    # Verify error response structure
    assert response['statusCode'] >= 400
    assert 'error' in response['body']
    assert 'message' in response['body']
    assert len(response['body']['message']) > 0
    assert 'details' in response['body']
```

### Integration Testing

**End-to-End CREATE Test**:
1. Send CREATE request to API Gateway
2. Verify Lambda is invoked
3. Mock Organizations CreateAccount response
4. Mock Terraform execution
5. Verify State_Table is updated
6. Verify response contains account_id

**End-to-End DELETE Test**:
1. Pre-populate State_Table with test account
2. Send DELETE request to API Gateway
3. Verify Lambda is invoked
4. Mock Organizations CloseAccount response
5. Verify State_Table status is updated to "deleted"
6. Verify success response

### Test Data Generators

```python
from hypothesis import strategies as st

@st.composite
def aws_user_id(draw):
    """Generate valid user_id strings."""
    return draw(st.text(
        alphabet=st.characters(whitelist_categories=('Lu', 'Ll', 'Nd')),
        min_size=8,
        max_size=32
    ))

@st.composite
def aws_account_id(draw):
    """Generate valid AWS account IDs (12-digit strings)."""
    return draw(st.text(
        alphabet='0123456789',
        min_size=12,
        max_size=12
    ))

@st.composite
def email_address(draw):
    """Generate valid email addresses."""
    local = draw(st.text(
        alphabet=st.characters(whitelist_categories=('Ll', 'Nd')),
        min_size=1,
        max_size=20
    ))
    domain = draw(st.sampled_from(['example.com', 'test.org', 'demo.edu']))
    return f"{local}@{domain}"
```

## Deployment Considerations

### Lambda Deployment Package

**Size Optimization**:
- Terraform binary is ~80MB (compressed)
- Total deployment package should be under 250MB (Lambda limit)
- Use Lambda layers for Boto3 if needed
- Strip debug symbols from Terraform binary

**Packaging Steps**:
1. Install Python dependencies: `pip install -r requirements.txt -t package/`
2. Download Terraform binary for linux_amd64
3. Copy Lambda code and Terraform templates to package/
4. Create ZIP: `cd package && zip -r ../lambda.zip .`
5. Upload to S3 or deploy directly (if under 50MB)

### Environment Configuration

**Management Account Setup**:
1. Enable AWS Organizations
2. Create DynamoDB State_Table
3. Create OrchestrationLambdaRole with permissions
4. Deploy Orchestration Lambda
5. Create API Gateway with Lambda integration
6. Configure API Gateway request validation

**Terraform State Management**:
- Use Lambda's /tmp directory for Terraform state (ephemeral)
- Each sandbox provisioning is independent (no shared state)
- No remote state backend needed

### Monitoring and Alarms

**CloudWatch Metrics**:
- Lambda invocation count
- Lambda error rate
- Lambda duration (watch for timeouts)
- DynamoDB read/write capacity
- API Gateway 4xx and 5xx errors

**CloudWatch Alarms**:
- Lambda error rate > 5%
- Lambda duration > 5 minutes (approaching timeout)
- DynamoDB throttling events
- API Gateway 5xx rate > 1%

**CloudWatch Logs Insights Queries**:
```
# Failed sandbox creations
fields @timestamp, user_id, error
| filter action = "CREATE" and statusCode >= 400
| sort @timestamp desc

# Terraform failures
fields @timestamp, user_id, terraform_error
| filter terraform_error like /Error/
| sort @timestamp desc

# Average creation time
fields @timestamp, duration
| filter action = "CREATE" and statusCode = 200
| stats avg(duration) by bin(5m)
```

### Cost Estimation

**Per Sandbox Account**:
- AWS Organizations: Free
- DynamoDB: ~$0.000001 per request (negligible)
- Lambda: ~$0.0000002 per 100ms (creation takes ~30 seconds = $0.00006)
- API Gateway: ~$0.0000035 per request
- Total per sandbox creation: ~$0.0001

**At Scale (1 million sandboxes)**:
- Lambda: $60
- API Gateway: $3.50
- DynamoDB: $1
- Total: ~$65 for 1 million sandbox creations

### Security Hardening

**API Gateway**:
- Enable AWS WAF for DDoS protection
- Implement API key or IAM authentication
- Enable request throttling (e.g., 100 requests per second)
- Enable CloudWatch logging for all requests

**Lambda**:
- Use VPC endpoints for AWS service access (optional)
- Enable X-Ray tracing for debugging
- Rotate IAM role credentials regularly
- Use AWS Secrets Manager for sensitive configuration

**Organizations**:
- Enable CloudTrail for all Organizations API calls
- Set up SCPs (Service Control Policies) to restrict sandbox accounts
- Monitor for unusual account creation patterns

**DynamoDB**:
- Enable point-in-time recovery
- Enable encryption at rest
- Use VPC endpoints for access (optional)
- Implement backup strategy

### Disaster Recovery

**State_Table Backup**:
- Enable DynamoDB point-in-time recovery (35-day retention)
- Export State_Table to S3 daily for long-term backup
- Test restore procedures quarterly

**Lambda Code Backup**:
- Store Lambda deployment package in S3 with versioning
- Tag Lambda versions for rollback capability
- Maintain Terraform templates in version control

**Recovery Procedures**:
1. **State_Table Corruption**: Restore from point-in-time recovery or S3 backup
2. **Lambda Failure**: Rollback to previous Lambda version
3. **Organizations Issues**: Manual account reconciliation using CloudTrail logs
4. **Complete Region Failure**: Deploy to secondary region (requires multi-region setup)

