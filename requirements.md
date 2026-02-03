# Requirements Document: AWS DevChakra

## Introduction

AWS DevChakra is an Infrastructure as Code (IaC) solution that automates the creation, management, and destruction of secure, isolated AWS sandbox environments for students. The platform enables millions of students to safely learn and experiment with AWS services without incurring high costs or creating security risks. Each student receives a dedicated AWS account with strict security controls, budget limits, and automated lifecycle management.

## Glossary

- **Management_Account**: The central AWS account that orchestrates all sandbox operations and maintains the Organizations hierarchy
- **Sandbox_Account**: An individual AWS account created for a single student via AWS Organizations
- **Orchestration_Lambda**: The Lambda function in the Management Account that handles sandbox lifecycle operations
- **StudentExecutionRole**: The IAM role within a Sandbox Account that students use to interact with AWS services (least privilege)
- **CrossAccountDeploymentRole**: The IAM role within a Sandbox Account that allows the Orchestration Lambda to provision resources
- **Baseline_Template**: The Terraform configuration that provisions initial resources in each Sandbox Account
- **Budget_Limit**: The maximum allowed spending ($1.00 USD) for each Sandbox Account
- **API_Gateway_Endpoint**: The HTTPS endpoint that receives sandbox lifecycle requests from the DevChakra backend
- **State_Table**: The DynamoDB table that tracks the mapping between user_id and account_id
- **DevChakra_Backend**: The external system that triggers sandbox operations via API calls

## Requirements

### Requirement 1: Automated Sandbox Creation

**User Story:** As a DevChakra backend system, I want to create isolated AWS sandbox accounts for students via API calls, so that students can begin learning AWS services immediately without manual provisioning.

#### Acceptance Criteria

1. WHEN the DevChakra Backend sends a CREATE request to the API Gateway Endpoint with user_id and user_email, THE Orchestration_Lambda SHALL create a new Sandbox Account via AWS Organizations
2. WHEN the Sandbox Account creation is initiated, THE Orchestration_Lambda SHALL wait for account creation completion before proceeding
3. WHEN the Sandbox Account is ready, THE Orchestration_Lambda SHALL assume the CrossAccountDeploymentRole in the new account
4. WHEN the CrossAccountDeploymentRole is assumed, THE Orchestration_Lambda SHALL execute the Baseline_Template to provision initial resources
5. WHEN the Baseline_Template execution completes successfully, THE Orchestration_Lambda SHALL store the account_id mapped to user_id in the State_Table
6. WHEN the Baseline_Template execution completes successfully, THE Orchestration_Lambda SHALL return a success response containing the account_id
7. IF any step in the creation process fails, THEN THE Orchestration_Lambda SHALL return an error response with descriptive failure information

### Requirement 2: Automated Sandbox Deletion

**User Story:** As a DevChakra backend system, I want to delete student sandbox accounts via API calls, so that unused resources are cleaned up and costs are minimized.

#### Acceptance Criteria

1. WHEN the DevChakra Backend sends a DELETE request to the API Gateway Endpoint with user_id, THE Orchestration_Lambda SHALL retrieve the account_id from the State_Table
2. WHEN the account_id is retrieved, THE Orchestration_Lambda SHALL close the Sandbox Account via AWS Organizations
3. WHEN the Sandbox Account is closed, THE Orchestration_Lambda SHALL update the State_Table record to mark the account as deleted
4. WHEN the State_Table is updated, THE Orchestration_Lambda SHALL return a success response
5. IF the user_id does not exist in the State_Table, THEN THE Orchestration_Lambda SHALL return an error response indicating the account was not found
6. IF the account closure fails, THEN THE Orchestration_Lambda SHALL return an error response with descriptive failure information

### Requirement 3: Security Isolation

**User Story:** As a security administrator, I want complete isolation between student sandbox accounts and from the Management Account, so that students cannot access other students' resources or compromise the platform.

#### Acceptance Criteria

1. THE Management_Account SHALL create each Sandbox Account as a separate AWS account within AWS Organizations
2. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision a StudentExecutionRole with least privilege permissions
3. THE StudentExecutionRole SHALL allow only lambda:CreateFunction, lambda:UpdateFunctionCode, lambda:InvokeFunction, s3:PutObject, s3:GetObject on devchakra-projects-{user_id}, apigateway:CreateRestApi, apigateway:POST, and iam:PassRole for itself
4. THE StudentExecutionRole SHALL explicitly deny all other AWS actions not listed in the allowed permissions
5. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision a CrossAccountDeploymentRole that trusts only the Orchestration_Lambda from the Management_Account
6. THE CrossAccountDeploymentRole SHALL have AdministratorAccess permissions for provisioning resources
7. THE Orchestration_Lambda SHALL NOT have permissions to perform actions within Sandbox Accounts except via the CrossAccountDeploymentRole

### Requirement 4: Cost Control and Budget Enforcement

**User Story:** As a platform administrator, I want strict automated budget controls on each sandbox account, so that students cannot incur excessive costs and the platform remains financially sustainable.

#### Acceptance Criteria

1. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision an AWS Budget with a Budget_Limit of $1.00 USD
2. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision an SNS topic for budget alert notifications
3. WHEN the Sandbox Account spending reaches 80% of the Budget_Limit, THE AWS Budget SHALL send an alert notification to the SNS topic
4. WHEN the Sandbox Account spending reaches 100% of the Budget_Limit, THE AWS Budget SHALL send a critical alert notification to the SNS topic
5. THE Baseline_Template SHALL configure budget alerts to notify the user_email provided during account creation

### Requirement 5: Baseline Resource Provisioning

**User Story:** As a student, I want my sandbox account to include essential resources pre-configured, so that I can immediately start building projects without manual setup.

#### Acceptance Criteria

1. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision an S3 bucket named devchakra-projects-{user_id}
2. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision the StudentExecutionRole with permissions defined in Requirement 3
3. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision the CrossAccountDeploymentRole with permissions defined in Requirement 3
4. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision an AWS Budget as defined in Requirement 4
5. WHEN a Sandbox Account is created, THE Baseline_Template SHALL provision an SNS topic for budget alerts as defined in Requirement 4
6. THE Baseline_Template SHALL use Terraform as the Infrastructure as Code tool

### Requirement 6: State Management and Tracking

**User Story:** As the Orchestration Lambda, I want to track the mapping between user identifiers and AWS account identifiers, so that I can manage sandbox lifecycles correctly.

#### Acceptance Criteria

1. THE Management_Account SHALL provision a State_Table using DynamoDB
2. WHEN a Sandbox Account is created, THE Orchestration_Lambda SHALL store a record in the State_Table with user_id as the partition key
3. THE State_Table record SHALL include account_id, user_email, creation_timestamp, and status fields
4. WHEN a Sandbox Account is deleted, THE Orchestration_Lambda SHALL update the status field in the State_Table to "deleted"
5. WHEN retrieving account information, THE Orchestration_Lambda SHALL query the State_Table using user_id

### Requirement 7: Orchestration Lambda Permissions

**User Story:** As a security administrator, I want the Orchestration Lambda to have only the minimum permissions required for its operations, so that the platform follows the principle of least privilege.

#### Acceptance Criteria

1. THE Orchestration_Lambda SHALL have permissions for organizations:CreateAccount, organizations:CloseAccount, and organizations:DescribeAccount
2. THE Orchestration_Lambda SHALL have permissions for sts:AssumeRole to assume the CrossAccountDeploymentRole in Sandbox Accounts
3. THE Orchestration_Lambda SHALL have permissions for dynamodb:PutItem, dynamodb:GetItem, and dynamodb:UpdateItem on the State_Table
4. THE Orchestration_Lambda SHALL have permissions for logs:CreateLogGroup, logs:CreateLogStream, and logs:PutLogEvents for CloudWatch logging
5. THE Orchestration_Lambda SHALL NOT have permissions to perform direct actions within Sandbox Accounts

### Requirement 8: API Gateway Integration

**User Story:** As the DevChakra backend system, I want a secure HTTPS API endpoint to trigger sandbox operations, so that I can integrate sandbox management into the platform workflow.

#### Acceptance Criteria

1. THE Management_Account SHALL provision an API_Gateway_Endpoint that accepts POST requests
2. WHEN a request is received, THE API_Gateway_Endpoint SHALL validate that the request contains required fields (action, user_id)
3. WHEN a CREATE action is requested, THE API_Gateway_Endpoint SHALL validate that user_email is provided
4. WHEN the request is valid, THE API_Gateway_Endpoint SHALL invoke the Orchestration_Lambda with the request payload
5. WHEN the Orchestration_Lambda completes, THE API_Gateway_Endpoint SHALL return the Lambda response to the caller
6. THE API_Gateway_Endpoint SHALL return appropriate HTTP status codes (200 for success, 400 for bad request, 500 for internal errors)

### Requirement 9: Serverless Scalability

**User Story:** As a platform administrator, I want the infrastructure to scale automatically from 1 to millions of users, so that the platform can grow without manual capacity planning.

#### Acceptance Criteria

1. THE Orchestration_Lambda SHALL use AWS Lambda for serverless execution
2. THE State_Table SHALL use DynamoDB with on-demand capacity mode for automatic scaling
3. THE API_Gateway_Endpoint SHALL use AWS API Gateway for automatic request scaling
4. THE architecture SHALL NOT include any EC2 instances or other non-serverless compute resources
5. WHEN concurrent sandbox creation requests increase, THE system SHALL handle them without manual intervention

### Requirement 10: Terraform Execution in Lambda

**User Story:** As the Orchestration Lambda, I want to execute Terraform configurations to provision baseline resources, so that sandbox accounts are configured consistently.

#### Acceptance Criteria

1. THE Orchestration_Lambda SHALL include the Terraform binary in its deployment package
2. WHEN provisioning a Sandbox Account, THE Orchestration_Lambda SHALL write the Baseline_Template files to the Lambda temporary directory
3. WHEN the Baseline_Template files are written, THE Orchestration_Lambda SHALL execute terraform init in the template directory
4. WHEN terraform init completes, THE Orchestration_Lambda SHALL execute terraform apply with auto-approve flag
5. WHEN terraform apply completes successfully, THE Orchestration_Lambda SHALL capture the Terraform outputs
6. IF terraform apply fails, THEN THE Orchestration_Lambda SHALL capture the error output and include it in the error response

### Requirement 11: Cross-Account Role Assumption

**User Story:** As the Orchestration Lambda, I want to assume roles in student sandbox accounts, so that I can provision resources on behalf of students.

#### Acceptance Criteria

1. WHEN provisioning a Sandbox Account, THE Orchestration_Lambda SHALL use AWS STS to assume the CrossAccountDeploymentRole
2. THE Orchestration_Lambda SHALL provide the assumed role credentials to Terraform via environment variables
3. WHEN the CrossAccountDeploymentRole is assumed, THE Orchestration_Lambda SHALL set a session name that includes the user_id for audit purposes
4. IF role assumption fails, THEN THE Orchestration_Lambda SHALL return an error response indicating the failure reason

### Requirement 12: Idempotent Operations

**User Story:** As the DevChakra backend system, I want sandbox operations to be idempotent, so that retrying failed requests does not create duplicate resources or errors.

#### Acceptance Criteria

1. WHEN a CREATE request is received for a user_id that already exists in the State_Table with status "active", THE Orchestration_Lambda SHALL return the existing account_id without creating a new account
2. WHEN a DELETE request is received for a user_id that does not exist or has status "deleted", THE Orchestration_Lambda SHALL return a success response without attempting account closure
3. WHEN a CREATE request fails after account creation but before State_Table update, THE Orchestration_Lambda SHALL handle the orphaned account on retry

### Requirement 13: Logging and Observability

**User Story:** As a platform administrator, I want comprehensive logging of all sandbox operations, so that I can troubleshoot issues and audit platform usage.

#### Acceptance Criteria

1. THE Orchestration_Lambda SHALL log all incoming API requests with user_id and action
2. THE Orchestration_Lambda SHALL log all AWS Organizations API calls with request parameters and responses
3. THE Orchestration_Lambda SHALL log all Terraform execution output including stdout and stderr
4. THE Orchestration_Lambda SHALL log all State_Table operations with keys and values
5. WHEN an error occurs, THE Orchestration_Lambda SHALL log the complete error stack trace
6. THE Orchestration_Lambda SHALL use structured logging with JSON format for easy parsing

### Requirement 14: Error Handling and Recovery

**User Story:** As a platform administrator, I want graceful error handling for all failure scenarios, so that partial failures can be recovered and do not leave the system in an inconsistent state.

#### Acceptance Criteria

1. IF AWS Organizations account creation fails, THEN THE Orchestration_Lambda SHALL return an error response without updating the State_Table
2. IF Terraform provisioning fails, THEN THE Orchestration_Lambda SHALL log the failure but still update the State_Table with status "failed"
3. IF State_Table operations fail, THEN THE Orchestration_Lambda SHALL retry up to 3 times with exponential backoff
4. IF the CrossAccountDeploymentRole assumption fails, THEN THE Orchestration_Lambda SHALL return an error response with the specific IAM error
5. WHEN any operation fails, THE Orchestration_Lambda SHALL include actionable error messages in the response

### Requirement 15: Python and Boto3 Implementation

**User Story:** As a developer, I want the orchestration logic implemented in Python 3.11 with Boto3, so that the codebase uses modern, well-supported AWS SDK features.

#### Acceptance Criteria

1. THE Orchestration_Lambda SHALL use Python 3.11 runtime
2. THE Orchestration_Lambda SHALL use Boto3 for all AWS API interactions
3. THE Orchestration_Lambda SHALL include a requirements.txt file specifying Boto3 version
4. THE Orchestration_Lambda code SHALL follow Python best practices including type hints and docstrings
5. THE Orchestration_Lambda SHALL handle Boto3 exceptions appropriately
