# Microsoft Certified: Azure Administrator Associate (AZ-104) Notes

[![Microsoft Certified](https://img.shields.io/badge/Microsoft-Azure%20Administrator-0078D4?logo=microsoft)](https://learn.microsoft.com/credentials/certifications/azure-administrator/)

I put these notes together while preparing for AZ-104. I'm sharing them in case they're useful to anyone else studying for the exam.

They cover the main Azure administration topics, with service comparisons, configuration points and examples of the choices that come up in practice questions. They are my revision notes, not a complete guide to Azure or a guarantee of what will appear in the exam.

## How the notes are organised

Notes `01–13` cover the technical topics. They are grouped by subject, rather than following the Microsoft exam domains in order.

- [Exam Domains Overview](exam_domains_overview.md) gives a summary of the exam domains and weightings.
- [Decision Trees](notes/14-decision-trees.md) is a quick reference when choosing between Azure services or features.
- [Exam Patterns and Common Traps](notes/15-exam-patterns.md) collects points that can come up across more than one topic.

## How I used the notes

My usual revision loop was:

1. Read the relevant topic.
2. Try practice questions.
3. For any wrong or uncertain answer, work out which detail I missed.
4. Check that detail against Microsoft documentation.
5. Add a short note if it is useful beyond that particular question.

I found it more useful to understand why an answer worked, and why the other options did not, than to memorise the questions.

```text
Scenario
   ↓
What is required?
   ↓
What constraints apply?
   ↓
Which Azure service or feature fits?
   ↓
What needs to be configured?
```

## Repository structure

```text
.
├── README.md
├── exam_domains_overview.md
└── notes/
    ├── 01-azure-foundations-and-resource-management.md
    ├── 02-identity-and-access.md
    ├── 03-azure-governance-and-cost-management.md
    ├── 04-storage-accounts-and-access.md
    ├── 05-blob-storage-and-azure-files.md
    ├── 06-azure-file-sync-and-storage-recovery.md
    ├── 07-arm-bicep-and-resource-deployment.md
    ├── 08-virtual-machines-and-scale-sets.md
    ├── 09-containers-and-app-service.md
    ├── 10-virtual-networking-and-routing.md
    ├── 11-network-security-connectivity-and-load-balancing.md
    ├── 12-azure-monitoring-and-alerts.md
    ├── 13-backup-and-recovery.md
    ├── 14-decision-trees.md
    └── 15-exam-patterns.md
```

## Practice resources

I mainly used Whizlabs for practice questions, with the Microsoft Learn Practice Assessment and Tutorials Dojo as additional resources.

Use the [current AZ-104 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-104/) to check the exam objectives before sitting the exam. Microsoft can update the blueprint, and related topics may also be covered. Practice questions from third-party providers are useful for revision, but check explanations against Microsoft documentation, especially where an answer depends on a particular SKU, region, default setting or product version.

## Use of AI tools

AI tools helped me organise and review parts of these notes. I have checked and edited the material, but you should still verify important details against the current Microsoft documentation.

## Sharing and reuse

You are welcome to read these notes for personal study and share a link to this repository. The content is my own study material. Please contact me before reproducing, modifying or redistributing the material elsewhere.

## Disclaimer

These are personal study notes. They are not affiliated with or endorsed by Microsoft or any practice exam provider. They do not contain real exam questions, exam dumps or confidential exam content.

Microsoft Azure services and product names are trademarks of Microsoft Corporation.
