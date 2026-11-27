# bongoDev Homework Report
## Automated AWS Infrastructure with GitHub Actions and CloudFormation

**Project:** Infrastructure as Code (IaC) using GitHub Actions and AWS CloudFormation  
**GitHub repository:** [kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions](https://github.com/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions)  
**Branch:** `main`  
**AWS Region:** `ap-south-1` — Asia Pacific (Mumbai)  
**CloudFormation stack:** `bongodev-github-iac-dev`  
**Environment:** `dev`  
**Date:** November 2026

> **Viewing the report:** Keep this Markdown file in the project's root folder and the screenshots in `screenshots/`. GitHub renders the Mermaid diagrams below directly. The 13 screenshots have been reviewed. The tag-verification and cleanup screenshots remain recommended before final submission.

---

## 1. Project objective

In my previous lab, I deployed a CloudFormation template myself. In this homework, I learned to deploy infrastructure **automatically when I push code to GitHub**.

The work has two tests:

1. **First deployment:** GitHub Actions authenticates to AWS with OIDC, validates `cloudformation.yaml`, and creates a VPC, EC2 instance, and Nginx website.
2. **Second deployment:** I change only the EC2 `Course` tag, push again, and GitHub Actions updates the **same CloudFormation stack**.

The important idea is: **Git stores the infrastructure instructions; GitHub Actions runs the automation; AWS CloudFormation creates or updates the actual cloud resources.**

---

## 2. Architecture and workflow diagrams

### Diagram A — From Git push to a working website

The main deployment moves from the local Ubuntu computer to GitHub, through temporary AWS authentication, and finally into the AWS infrastructure. Colors separate the parts of the system; the boxes are kept short so the diagram remains readable on GitHub.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Arial, Helvetica, sans-serif", "fontSize": "16px", "lineColor": "#475569", "background": "#ffffff"}, "flowchart": {"curve": "basis", "nodeSpacing": 34, "rankSpacing": 54, "htmlLabels": true}}}%%
flowchart TB

    subgraph LOCAL["01  |  LOCAL DEVELOPMENT"]
      direction LR
      FILES["Edit infrastructure code<br/>cloudformation.yaml"] --> COMMIT["Save a Git commit<br/>git add + git commit"] --> PUSH["Push to GitHub<br/>git push origin main"]
    end

    subgraph GITHUB["02  |  GITHUB ACTIONS"]
      direction LR
      REPO["GitHub repository<br/>main branch"] --> WATCH["Workflow detects<br/>a watched-file change"] --> RUNNER["Ubuntu Actions runner<br/>checkout project files"]
    end

    subgraph AUTH["03  |  SECURE AWS AUTHENTICATION"]
      direction LR
      TOKEN["GitHub OIDC token<br/>Signed, short-lived identity"] --> PROVIDER["AWS IAM OIDC provider<br/>Trusts GitHub token issuer"] --> CHECK{"Trust policy matches<br/>audience, repo, branch?"} -->|Yes| STS["AWS STS assumes role<br/>Temporary AWS credentials"]
      CHECK -->|No| DENY["Access denied<br/>Workflow stops"]
      POLICY["Deployment IAM role<br/>CloudFormation + EC2 + SSM rights"] -.-> STS
    end

    subgraph CFN["04  |  CLOUDFORMATION DEPLOYMENT"]
      direction LR
      VALIDATE["Validate YAML template"] --> DEPLOY["Deploy named stack<br/>bongodev-github-iac-dev"] --> CREATE["First run<br/>CREATE_COMPLETE"]
    end

    subgraph AWS["05  |  AWS INFRASTRUCTURE"]
      direction LR
      NET["VPC + public subnet<br/>Internet Gateway + routes"] --> EC2["EC2 t3.micro<br/>Ubuntu 24.04 LTS"]
      AMI["SSM Parameter Store<br/>Ubuntu AMI ID"] --> EC2
      SG["Security group<br/>Inbound TCP port 80"] --> EC2
      EC2 --> BOOT["EC2 UserData<br/>Install and start Nginx"] --> WEB["HTTP webpage<br/>Public IPv4 address"]
    end

    subgraph VERIFY["06  |  CHECK THE RESULT"]
      direction LR
      OUTPUTS["CloudFormation outputs<br/>WebsiteURL + instance ID"] --> BROWSER["Open website<br/>Hello from bongoDev!"] --> SHOTS["Save first-deployment<br/>screenshots"]
    end

    PUSH --> REPO
    RUNNER --> TOKEN
    STS --> VALIDATE
    CREATE --> NET
    CREATE --> AMI
    CREATE --> SG
    WEB --> BROWSER
    CREATE --> OUTPUTS

    classDef local fill:#123B73,color:#FFFFFF,stroke:#93C5FD,stroke-width:2px;
    classDef github fill:#51228B,color:#FFFFFF,stroke:#C4B5FD,stroke-width:2px;
    classDef auth fill:#8A3519,color:#FFFFFF,stroke:#FDBA74,stroke-width:2px;
    classDef cloud fill:#17603A,color:#FFFFFF,stroke:#86EFAC,stroke-width:2px;
    classDef resource fill:#14566B,color:#FFFFFF,stroke:#67E8F9,stroke-width:2px;
    classDef success fill:#086A56,color:#FFFFFF,stroke:#6EE7B7,stroke-width:2px;
    classDef decision fill:#FDE68A,color:#422006,stroke:#B45309,stroke-width:2px;
    classDef fail fill:#991B36,color:#FFFFFF,stroke:#FDA4AF,stroke-width:2px;

    class FILES,COMMIT,PUSH local;
    class REPO,WATCH,RUNNER github;
    class TOKEN,PROVIDER,STS,POLICY auth;
    class CHECK decision;
    class DENY fail;
    class VALIDATE,DEPLOY,CREATE cloud;
    class NET,AMI,SG,EC2,BOOT,WEB resource;
    class OUTPUTS,BROWSER,SHOTS success;

    style LOCAL fill:#EFF6FF,stroke:#60A5FA,stroke-width:2px,color:#172554
    style GITHUB fill:#F5F3FF,stroke:#A78BFA,stroke-width:2px,color:#312E81
    style AUTH fill:#FFF7ED,stroke:#FB923C,stroke-width:2px,color:#7C2D12
    style CFN fill:#F0FDF4,stroke:#4ADE80,stroke-width:2px,color:#14532D
    style AWS fill:#ECFEFF,stroke:#22D3EE,stroke-width:2px,color:#164E63
    style VERIFY fill:#ECFDF5,stroke:#34D399,stroke-width:2px,color:#064E3B

    linkStyle default stroke:#64748B,stroke-width:2px;
```

**Reading the diagram:** Follow the arrows from the top. The yellow diamond is a security decision: AWS only grants temporary credentials if the GitHub identity matches the IAM role's trust policy. No permanent AWS access keys are stored in GitHub.

### Diagram B — Second push, update verification, and cleanup

This second diagram is separate on purpose: showing the update loop inside Diagram A would create long crossing lines and make both diagrams harder to read.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Arial, Helvetica, sans-serif", "fontSize": "16px", "lineColor": "#475569", "background": "#ffffff"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 58}}}%%
flowchart TB
    EDIT["Change only the EC2 Course tag<br/>bongoDev-DevOps-Homework-V2"]
    PUSH["git add + commit + push<br/>to main branch"]
    ACTIONS["GitHub Actions runs again<br/>using the existing OIDC role"]
    CFN["CloudFormation compares the template<br/>with bongodev-github-iac-dev"]
    DECIDE{"Does the stack<br/>already exist?"}
    UPDATE["Yes: update the same stack<br/>UPDATE_COMPLETE"]
    CREATE["No: create a new stack<br/>CREATE_COMPLETE"]
    TAG["Verify EC2 Course tag<br/>and compare instance ID"]
    EVIDENCE["Capture workflow, stack, EC2,<br/>and website screenshots"]
    READY{"All evidence<br/>saved?"}
    HOLD["Not yet: save the<br/>missing screenshots"]
    DISABLE["Disable deploy.yml workflow<br/>Prevent accidental redeployment"]
    DELETE["Delete only the homework stack<br/>in ap-south-1"]
    CONFIRM["Verify EC2 termination<br/>and stack resource removal"]

    EDIT --> PUSH --> ACTIONS --> CFN --> DECIDE
    DECIDE -->|Yes, second push| UPDATE --> TAG --> EVIDENCE --> READY
    DECIDE -->|No, first push| CREATE
    READY -->|No| HOLD --> EVIDENCE
    READY -->|Yes| DISABLE --> DELETE --> CONFIRM

    classDef edit fill:#123B73,color:#FFFFFF,stroke:#93C5FD,stroke-width:2px;
    classDef github fill:#51228B,color:#FFFFFF,stroke:#C4B5FD,stroke-width:2px;
    classDef cloud fill:#17603A,color:#FFFFFF,stroke:#86EFAC,stroke-width:2px;
    classDef verify fill:#14566B,color:#FFFFFF,stroke:#67E8F9,stroke-width:2px;
    classDef caution fill:#FDE68A,color:#422006,stroke:#B45309,stroke-width:2px;
    classDef cleanup fill:#881337,color:#FFFFFF,stroke:#FDA4AF,stroke-width:2px;

    class EDIT,PUSH edit;
    class ACTIONS github;
    class CFN,UPDATE,CREATE cloud;
    class TAG,EVIDENCE,HOLD verify;
    class DECIDE,READY caution;
    class DISABLE,DELETE,CONFIRM cleanup;
    linkStyle default stroke:#64748B,stroke-width:2px;
```

**Why the two diagrams matter:** The first describes **how infrastructure is created**. The second shows **how the same infrastructure is updated and safely removed**. Together, they cover the complete assignment without overcrowding one picture.

---

## 3. Important terms in very simple language

| Term | Meaning | In this assignment |
|---|---|---|
| **Git** | Tracks changes to files | Records YAML edits |
| **GitHub** | Stores a Git project online | Hosts the project and workflow |
| **Commit** | Saved version of the project | Records each deployment change |
| **Push** | Uploads commits to GitHub | Starts the workflow when watched files change |
| **GitHub Actions** | Runs automated tasks | Executes AWS CLI commands |
| **CI/CD** | Automatic checking and delivery | Validates and deploys infrastructure |
| **IaC** | Describing infrastructure as code | `cloudformation.yaml` |
| **CloudFormation** | AWS infrastructure builder | Creates and updates stack resources |
| **Stack** | Resources managed as a group | `bongodev-github-iac-dev` |
| **IAM** | AWS access-control system | Manages who can deploy and with which permissions |
| **IAM role** | An identity temporarily used by a service | GitHub Actions assumes it |
| **Permissions policy** | Says **what actions are allowed** | Grants CloudFormation, EC2, and SSM permissions |
| **Trust policy** | Says **who can assume a role** | Checks the GitHub repo, IDs and branch |
| **OIDC** | Secure identity proof using a signed token | Avoids permanent AWS access keys in GitHub |
| **AWS STS** | Issues temporary AWS credentials | Gives the workflow short-lived access |
| **EC2** | Virtual computer in AWS | Runs Ubuntu and Nginx |
| **AMI** | Image used to launch a virtual computer | Ubuntu 24.04 LTS image |
| **SSM Parameter Store** | Stores configuration values | Provides the current Ubuntu AMI ID |
| **VPC** | Private AWS network | Holds the lab networking resources |
| **Subnet** | Smaller network inside a VPC | Contains the EC2 instance |
| **Internet Gateway** | Connects the VPC to the internet | Allows internet access |
| **Route table** | Network traffic directions | Routes internet traffic to the gateway |
| **Security group** | Virtual firewall | Allows inbound HTTP port 80 |
| **UserData** | EC2 startup instructions | Installs and starts Nginx |
| **Nginx** | Web server | Serves the demonstration webpage |

**Simple analogy:** GitHub is my notebook, GitHub Actions is the worker, OIDC is the security pass, CloudFormation is the builder, and EC2 is the computer that runs my website.

---

## 4. Project structure

```text
Homework-IAC-with-CloudFormation-GitHubActions/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── cloudformation.yaml
├── iam/
│   ├── deployment-policy-lab.json
│   ├── trust-policy-new-repos-2026.json
│   └── trust-policy-legacy-repos.json
├── docs/
│   └── student-submission-checklist.md
├── screenshots/
├── .gitignore
├── README.md
└── BONGODEV_GITHUB_ACTIONS_CLOUDFORMATION_REPORT.md
```

`cloudformation.yaml` defines **what to build**. `.github/workflows/deploy.yml` defines **when and how to build it**. The `iam/` files contain classroom IAM policy examples.

---

## 5. Practical steps with screenshot evidence

### Step 1 — Create GitHub repository

I authenticated with GitHub CLI, initialized Git, committed my files, and created a public repository.

```bash
gh auth status
git init
git branch -M main
git add .
git commit -m "Initial commit: CloudFormation and GitHub Actions IaC"
gh repo create Homework-IAC-with-CloudFormation-GitHubActions --public --source=. --remote=origin --push
```

`git init` starts version tracking. `git commit` saves a version. `gh repo create --push` creates the remote repository and uploads the code.

![Step 1: GitHub repository](screenshots/step_1_create_an_empty_github_repo.png)

*Figure 1. The project repository on GitHub.*

### Step 2 — Retrieve GitHub owner and repository IDs

I retrieved the numeric identifiers used by the homework's OIDC trust policy:

```bash
gh api repos/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions \
  --jq '"\(.owner.login)@\(.owner.id)/\(.name)@\(.id)"'
```

```text
kupiMZS@127465249/Homework-IAC-with-CloudFormation-GitHubActions@1474786232
```

![Step 2: GitHub IDs](screenshots/step_2_find_your_github_owner_id_and_repo_id.png)

*Figure 2. Verified GitHub owner and repository identifiers.*

### Step 3 — Configure the AWS OIDC identity provider

In **AWS IAM → Identity providers**, I configured:

| Setting | Value |
|---|---|
| Identity provider type | OpenID Connect |
| URL | `https://token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |

This allows AWS to check identity tokens supplied by GitHub Actions.

![Step 3: OIDC provider](screenshots/step_3_create_the_github_oicd_identity_provider_in_aws_iam.png)

*Figure 3. IAM OIDC identity provider.*

### Step 4 — Create the deployment permissions policy

I used the existing JSON policy file:

```bash
\cat iam/deployment-policy-lab.json
```

I created the customer-managed policy named `bongodev-github-iac-lab-policy`.

It grants the lab's required CloudFormation actions, SSM AMI lookup, and EC2/VPC management. **This classroom policy is broader than a production policy should be.**

![Step 4: IAM permissions policy](screenshots/step_4_create_a_customer_managed_iam_policy.png)

*Figure 4. Deployment permissions policy in IAM.*

### Step 5 — Create the IAM role and its trust relationship

I created `bongodev-github-iac-deploy-role` using **Web identity** and attached the deployment policy.

![Step 5A: Deployment role](screenshots/step_5_a_i_create_a_role_github_actions_can_assume.png)

*Figure 5. The IAM role that GitHub Actions assumes.*

In **Trust relationships**, I configured the GitHub identity expected by the README:

```text
repo:kupiMZS@127465249/Homework-IAC-with-CloudFormation-GitHubActions@1474786232:ref:refs/heads/main
```

The trust policy must also check the `sts.amazonaws.com` audience and use the AWS account's GitHub OIDC provider.

![Step 5B: Trust policy](screenshots/step_5_b_update_trust_policy.png)

*Figure 6. IAM trust relationship configuration.*

**Remember:** The permissions policy asks **"What can the role do?"** The trust policy asks **"Who is allowed to use the role?"**

### Step 6 — Set GitHub Actions variables

The workflow needs the role ARN and AWS Region:

```bash
gh variable set AWS_ROLE_ARN \
  --body "arn:aws:iam::888425713126:role/bongodev-github-iac-deploy-role"
gh variable set AWS_REGION --body "ap-south-1"
gh variable list
```

These are configuration values, not long-lived secret keys. OIDC supplies temporary credentials.

![Step 6: Repository variables](screenshots/step_6_configure_github_action_variables_using_cli.png)

*Figure 7. GitHub repository variables configured using CLI.*

### Step 7 — Trigger the first deployment

The first workflow attempt failed while AWS authentication was still being configured. After IAM and variables were ready, I reran it successfully. A separate manual run also succeeded.

```bash
gh run list --workflow deploy.yml
gh run rerun 46050835188
gh run watch 46050835188
```

The workflow performs these actions: checkout → OIDC login → confirm AWS identity → validate template → deploy stack → print outputs.

```bash
aws cloudformation deploy \
  --template-file cloudformation.yaml \
  --stack-name "$STACK_NAME" \
  --parameter-overrides Environment=dev \
  --region "$AWS_REGION" \
  --no-fail-on-empty-changeset
```

`--no-fail-on-empty-changeset` means a deployment with no template changes can still finish successfully.

**Verified:** [First deployment, successful rerun](https://github.com/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions/actions/runs/46050835188) · [Successful manual run](https://github.com/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions/actions/runs/46060145864)

![Step 7: Initial GitHub Actions workflow](screenshots/step_7_trigger_the_first_successful_deployment.png)

*Figure 8. Initial deployment workflow history, including the successful rerun.*

### Step 8 — Verify the stack, website and EC2 instance

CloudFormation created a VPC (`10.42.0.0/16`), public subnet (`10.42.1.0/24`), Internet Gateway, routes, security group allowing HTTP/80, and Ubuntu 24.04 `t3.micro` EC2 instance. The instance's UserData script installed Nginx.

In the **CloudFormation console in Mumbai (`ap-south-1`)**, I verified `CREATE_COMPLETE`.

![Step 8A: CloudFormation CREATE_COMPLETE](screenshots/step_8_a_check_cloud_formation.png)

*Figure 9. CloudFormation stack in the CREATE_COMPLETE state.*

I retrieved the stack outputs with:

```bash
aws cloudformation describe-stacks \
  --stack-name bongodev-github-iac-dev \
  --region ap-south-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

| Output | Observed value |
|---|---|
| `WebsiteURL` | `http://3.109.58.219` |
| `PublicIPAddress` | `3.109.58.219` |
| `InstanceId` | `i-039ba9fbe8e65c090` |
| `VpcId` | `vpc-00a8c7d0881c4050d` |

**Note:** These are observed lab values. A public IP can change if AWS replaces or recreates the instance.

The website successfully displayed the demo message:

```text
Hello from bongoDev!
Infrastructure as Code is working!
Ubuntu 24.04 LTS + Nginx + AWS CloudFormation
Environment: dev
```

![Step 8B: Live Nginx website](screenshots/step_8_b_retrieve_website_url.png)

*Figure 10. Browser evidence that the Nginx website worked.*

I also verified the running EC2 instance and its networking details:

![Step 8C: EC2 instance](screenshots/step_8_c_check_ec2_instance.png)

*Figure 11. Ubuntu EC2 instance created by the stack.*

**Important:** `CREATE_COMPLETE` only confirms that the CloudFormation resources were created; it does not guarantee the UserData startup script has finished. That is why I also checked the website in my browser.

### Step 9 — Push a tag change to update the same stack

I changed exactly one value in `cloudformation.yaml`:

```diff
-          Value: bongoDev-DevOps
+          Value: bongoDev-DevOps-Homework-V2
```

Then:

```bash
git diff cloudformation.yaml
git add cloudformation.yaml
git commit -m "Update EC2 Course tag through IaC"
git push origin main
```

The second commit was `7824b89d19f68dfbbe428ede473fce0a2e8dc10c`.

[View second Git commit](https://github.com/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions/commit/7824b89d19f68dfbbe428ede473fce0a2e8dc10c)

![Step 9A: Second commit and push](screenshots/step_9_a_make_a_second_push_to_update_the_existing_stack.png)

*Figure 12. The tag edit, commit and Git push.*

The change triggered a second automatic deployment: [successful GitHub Actions run #3](https://github.com/kupiMZS/Homework-IAC-with-CloudFormation-GitHubActions/actions/runs/46062643098). CloudFormation reached **`UPDATE_COMPLETE`**, as shown below.

![Step 9B: CloudFormation UPDATE_COMPLETE](screenshots/step_9_b_verify_in_cloud_formation.png)

*Figure 13. The same CloudFormation stack after its successful update.*

To verify the tag directly, use:

```bash
aws ec2 describe-tags \
  --region ap-south-1 \
  --filters "Name=resource-id,Values=i-039ba9fbe8e65c090" \
            "Name=key,Values=Course" \
  --query "Tags[*].[Key,Value]" \
  --output table
```

Expected tag: `Course = bongoDev-DevOps-Homework-V2`. A separate screenshot of this tag would make the submission stronger.

---

## 6. Answers to all seven homework questions

### Q1. What is the difference between GitHub Actions and CloudFormation?

**GitHub Actions runs the steps. CloudFormation creates the infrastructure.** For example, GitHub Actions executes `aws cloudformation deploy`, and CloudFormation uses the YAML template to create the EC2 instance and VPC.

### Q2. Why can a Git push deploy without logging into the AWS Console?

The workflow watches `cloudformation.yaml` and `deploy.yml` on `main`. When I push a change to either watched file, GitHub Actions starts, authenticates to AWS through OIDC, and runs the AWS CLI commands automatically.

### Q3. What is OIDC, and why is it safer than access keys?

**OIDC** lets GitHub prove its identity with a signed, short-lived token. AWS checks it and allows the matching workflow to assume an IAM role, giving it temporary credentials. I do not need to store permanent AWS access keys in the repository. **Analogy:** A visitor pass that expires is safer than leaving a permanent key online.

### Q4. Why does the second push update the old stack?

The workflow always uses the **same stack name**, `bongodev-github-iac-dev`. CloudFormation recognizes that the stack exists, compares the new template with the deployed resources, and applies the change rather than starting a separate stack.

### Q5. Does `CREATE_COMPLETE` guarantee Nginx is ready?

**No.** CloudFormation can finish creating an EC2 instance while its UserData startup script is still installing Nginx. I need to open the website separately to confirm the web server is working.

### Q6. Why update an EC2 tag instead of the website HTML?

A tag is simple metadata that CloudFormation can normally update without replacing an instance. The webpage is written by UserData, which normally runs only at first boot, so changing the HTML in UserData does not automatically update the website on an existing server.

### Q7. What should happen after the assignment is complete?

I should capture the required proof, **disable automatic deployment**, delete the CloudFormation stack, and verify the lab resources are removed. This avoids unnecessary charges for EC2, storage, and public IPv4 usage.

---

## 7. Results and evidence checklist

| Requirement | Evidence | Status |
|---|---|---|
| GitHub repo created | Figure 1 | Confirmed |
| Owner and repository IDs identified | Figure 2 | Confirmed |
| OIDC provider and IAM role configured | Figures 3–6; successful OIDC authentication | Confirmed operationally |
| Repository variables configured | Figure 7 | Confirmed |
| First automated deployment successful | Run #1 rerun; Figure 8 | Confirmed |
| CloudFormation `CREATE_COMPLETE` | Figure 9 | Confirmed |
| Nginx website loads | Figure 10 | Confirmed in screenshot |
| Ubuntu EC2 running | Figure 11 | Confirmed in screenshot |
| Second push committed | Figure 12; commit `7824b89` | Confirmed |
| GitHub Actions second run successful | Run #3 | Confirmed |
| CloudFormation `UPDATE_COMPLETE` | Figure 13 | Confirmed in screenshot |
| Updated `Course` tag shown in EC2 | Additional screenshot recommended | Not yet evidenced separately |
| Stack deleted and resources removed | Cleanup screenshot required | Not yet evidenced |

**Optional evidence improvements:** Add a clean screenshot of the successful second GitHub Actions run and the EC2 `Course` tag. Keep the `UPDATE_COMPLETE` screenshot and website screenshot as they are.

---

## 8. Cleanup: avoid AWS charges

> Run these commands **only after** saving the required screenshots. The evidence supplied so far does not establish that cleanup has been completed.

First, disable the workflow so future pushes cannot recreate resources:

```bash
gh workflow disable deploy.yml
```

Then delete **only the homework stack** in Mumbai:

```bash
aws cloudformation delete-stack \
  --stack-name bongodev-github-iac-dev \
  --region ap-south-1

aws cloudformation wait stack-delete-complete \
  --stack-name bongodev-github-iac-dev \
  --region ap-south-1
```

Check CloudFormation and EC2 to confirm the stack-managed resources were removed. Investigate any `DELETE_FAILED` event. This stack is separate from my earlier EC2 projects.

---

## 9. What I learned

I learned that infrastructure can be managed like software: edit code, create a commit, push it, and let an automated workflow apply the change. GitHub Actions controls **when the work runs**, OIDC and IAM control **whether it may access AWS**, and CloudFormation controls **what infrastructure is created or updated**. Testing both creation and update showed how Infrastructure as Code makes deployments repeatable.

**Final takeaway:** *GitHub Actions is the automation worker; CloudFormation is the AWS infrastructure builder.*

---

## References

- [Assignment README](README.md)
- [GitHub Actions workflow](.github/workflows/deploy.yml)
- [CloudFormation template](cloudformation.yaml)
- [Deployment IAM policy](iam/deployment-policy-lab.json)
- [GitHub: Configuring OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS CLI: CloudFormation deploy](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/deploy/index.html)