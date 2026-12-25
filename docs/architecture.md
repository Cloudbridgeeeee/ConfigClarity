# ConfigClarity: proposed AWS architecture

ConfigClarity runs on AWS so rule checks are fast and repeatable, each manufacturer's product rules and pricing stay private, and every proposed configuration can be traced to the rules and requirements behind it.

## Request flow

1. Customer enquiry
2. Amazon S3
3. Amazon Textract
4. Amazon Bedrock
5. AWS Lambda checks
6. DynamoDB
7. Step Functions
8. Engineer approval

## Services

### Amazon S3

**Role:** Store enquiries and specifications

Keeps customer enquiries, specifications and approved configuration records with encryption, versioning and per-manufacturer prefixes.

### Amazon Textract

**Role:** Read scanned specifications

Extracts text and tables from scanned tender documents and datasheets so requirements can be identified and cited.

### Amazon Bedrock

**Role:** Interpret customer requirements

Extracts capacities, utilities, environment and compliance needs from customer text and maps them to rule inputs, citing the source sentence.

### AWS Lambda

**Role:** Run constraint checks

Evaluates each proposed configuration against compatibility, dependency, capacity and accessory rules in a deterministic way.

### Amazon DynamoDB

**Role:** Hold rules and decisions

Stores versioned product rules, proposed configurations, conflicts and engineer approvals with fast reads for the workspace.

### AWS Step Functions

**Role:** Route approvals

Orchestrates the review flow, sending configurations with exceptions to the right engineer and recording every decision.

## Principles

- **Rules, not guesses**. The language model interprets requests; only deterministic checks against approved rules decide what is valid.
- **Private product data**. Rules, pricing and customer data are isolated per manufacturer, in the AWS region agreed with each customer.
- **Every decision recorded**. Rule versions, proposals and approvals are kept, so any quote can be explained later.

## Safeguards

- **Engineers approve**. ConfigClarity proposes and checks. An engineer approves every configuration before it is quoted to a customer.
- **Approved rules only**. Options and rules come from your reviewed rule library. The AI never invents a product or option.
- **Explained conflicts**. Each conflict shows the requirement, the rule and the option involved, so staff can check it.
- **Protected pricing and rules**. Role-based access, encryption and a full audit log of who viewed and changed what.

## MVP scope

We start with one configurable product line. Your engineers share the rules they use today; we model and review them together, then run recent enquiries through ConfigClarity and compare the results with what was quoted.

- Rule model for one product line
- Requirement extraction from enquiries
- Conflict and missing accessory checks
- Engineer approval queue
- Pilot findings report
