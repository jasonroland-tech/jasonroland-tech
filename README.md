# Jason Roland

**Identity and access management and cloud engineering.** I run Okta administration in production as a Senior IT Support Analyst at LogicGate, and I build hands on labs in Microsoft Entra ID, Okta and AWS. Every lab below has the problem, what I built, the results, redacted screenshots of each step and the troubleshooting I hit along the way.

**Start here:** [Salesforce access automation](https://github.com/jasonroland-tech/salesforce-access-automation), a production migration of 148 users with zero accounts deactivated.

---

## 🔐 Identity and Access Management

### Real production work

| Project | What it shows |
| --- | --- |
| [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Redesigned Salesforce access around one Okta attribute and group; migrated 148 users with Okta Workflows, zero accounts deactivated |
| [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | Restored WordPress SSO by moving from an expired SAML plugin to Okta OIDC across Dev, Stage and Prod |
| [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid single sign on with Okta SAML and MFA, live for users |

### Lakeview Health identity lab series

A fictional healthcare company, built from an on premises domain to cloud identity governance.

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure, 40 users from a CSV |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync and a least privilege gMSA |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation with dynamic groups |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | MFA for everyone, legacy auth blocked, break glass accounts |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on with group based assignment |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform, drift detection and CI |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SAML and SCIM into AWS IAM Identity Center |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, a custom role and Azure Policy guardrails |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access with PIM and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Python audit of Okta accounts with a read only token |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | Certificate based app, managed identity and consent lockdown |

**Tools:** Okta, Okta Workflows, Microsoft Entra ID, Active Directory, PIM, Conditional Access, SAML, OIDC, SCIM, Terraform, PowerShell, Python, Microsoft Graph

---

## ☁️ AWS Cloud Engineering

### Lakeview Health cloud engineering series

Building the same company's platform on AWS, from the account foundation to migration. *In progress: ✅ marks a project that is built and tested, with screenshots and results.*

| # | Project | Focus |
| --- | --- | --- |
| 1 | [aws-landing-zone](https://github.com/jasonroland-tech/aws-landing-zone) ✅ | Organizations, SCPs, org CloudTrail and Okta sign in, in Terraform |
| 2 | [aws-app-platform](https://github.com/jasonroland-tech/aws-app-platform) ✅ | Two AZ VPC, ECS Fargate behind an ALB with WAF, Multi AZ RDS |
| 3 | [aws-cicd-oidc](https://github.com/jasonroland-tech/aws-cicd-oidc) | GitHub Actions to ECS with OIDC and no stored keys, then Terraform through a pull request pipeline |
| 4 | [docker-kubernetes-lab](https://github.com/jasonroland-tech/docker-kubernetes-lab) | Docker, Kubernetes and Helm, then Amazon EKS |
| 5 | [aws-ssm-linux-ops](https://github.com/jasonroland-tech/aws-ssm-linux-ops) | Linux and Windows fleet operations with Systems Manager |
| 6 | [aws-observability-dr](https://github.com/jasonroland-tech/aws-observability-dr) | Alarms, backups, restore testing and a cost review that cuts the bill |
| 7 | [aws-security-automation](https://github.com/jasonroland-tech/aws-security-automation) | GuardDuty, Security Hub and auto remediation with a DynamoDB audit log |
| 8 | [aws-cloud-migration](https://github.com/jasonroland-tech/aws-cloud-migration) | Rehost an Azure VM with MGN, then run it behind a load balancer with Auto Scaling |

**Tools:** AWS (Organizations, IAM Identity Center, VPC, ECS, EKS, RDS, Systems Manager, CloudWatch, GuardDuty), Terraform, Docker, Kubernetes, GitHub Actions

---

*All lab data is fictional, and every screenshot is redacted before it's published.*
