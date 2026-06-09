# AWS CloudFormation - EC2 Instance Deployment using YAML

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using AWS CloudFormation. A YAML template is used to automatically provision an EC2 instance in the Sydney region without manually creating resources through the AWS Console.

---

## Objective

Create an EC2 instance automatically using a CloudFormation YAML template.

---

## Services Used

- AWS CloudFormation
- Amazon EC2
- Security Groups
- Key Pair

---

## Region

Sydney (ap-southeast-2)

---

## Architecture

YAML Template
↓
CloudFormation Stack
↓
CloudFormation Engine
↓
EC2 Instance Creation
↓
Demo-Instance Running

---

## CloudFormation Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: CloudFormation template to launch an EC2 instance

Resources:

  DemoEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      KeyName: my-keypair
      ImageId: ami-xxxxxxxxxxxxx
      SecurityGroupIds:
        - sg-xxxxxxxxxxxxx

      Tags:
        - Key: Name
          Value: Demo-Instance
```

## Deployment Steps

### Step 1

Create a YAML template file.

### Step 2

Navigate to AWS CloudFormation.

### Step 3

Click Create Stack.

### Step 4

Choose "Template is Ready".

### Step 5

Upload the YAML template.

### Step 6

Provide Stack Name:

```text
Demo
```

### Step 7

Review and Create Stack.

### Step 8

Wait for Stack Status:

```text
CREATE_COMPLETE
```

### Step 9

Verify the EC2 instance in the EC2 Console.

---
## Key Learnings

- Infrastructure as Code (IaC)
- CloudFormation Templates
- Stack Creation
- Automated Resource Provisioning
- YAML Syntax
- AWS Resource Management

## Outcome

Successfully automated EC2 instance creation using AWS CloudFormation and Infrastructure as Code principles.

---

 
