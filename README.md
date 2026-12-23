# Qihong Zeng

**Applied AI & Forward Deployed Engineering** · Systems Engineering at Johns Hopkins University

I build tools that help people check an AI system’s work. My projects focus on retrieving evidence, flagging uncertain answers, and giving reviewers a way to trace decisions back to source documents.

## [LedgerWorks](https://github.com/qzeng16/enterprise-ai-reconciliation-platform) · Invoice reconciliation

What happens when an invoice lists 100 units but the warehouse received 90? LedgerWorks compares invoices with purchase orders and goods receipts, shows the source records behind each discrepancy, and records the reviewer’s decision.

I built the review interface in React and TypeScript, the API in FastAPI, and the job queue with Redis and Celery. PostgreSQL keeps the job state. The system uses rules for matching and can use an LLM to extract PDF fields and explain discrepancies.

In a [synthetic run on AWS](https://github.com/qzeng16/enterprise-ai-reconciliation-platform/blob/main/docs/evaluation-results.md), **6 of 13 submissions matched and 7 were flagged**. Resubmitting the same request returned the existing job.

[Walk through the workflow](https://github.com/qzeng16/enterprise-ai-reconciliation-platform/blob/main/docs/user-guide.md) · [Architecture](https://github.com/qzeng16/enterprise-ai-reconciliation-platform/blob/main/docs/system-architecture.md) · [Deployment and CI/CD](https://github.com/qzeng16/enterprise-ai-reconciliation-platform/blob/main/docs/aws-cd.md)

## AI evaluation and multimodal reasoning

| Project | What I tested |
| --- | --- |
| [Multimodal ToM Agent](https://github.com/qzeng16/multimodal-tom-agent) | How does rejecting low-confidence answers affect accuracy and coverage when inferring beliefs from video? [Try the demo](https://huggingface.co/spaces/qzeng16/multimodal-tom-agent) |
| [Evidence-Aware LLM](https://github.com/qzeng16/Evidence-Aware-LLM) | How do retrieval, reranking, and abstention thresholds affect claim verification? |
| [Multimodal Evidence Agent](https://github.com/qzeng16/multimodal-evidence-agent) | Can a reviewer retrace a visual claim through OCR results, selected evidence, and a record of tool calls? |

## Tools I use

- **AI and evaluation** · PyTorch, Sentence Transformers, BLIP, OCR, retrieval, regression tests
- **Applications** · Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, Celery, React, TypeScript
- **Deployment** · Docker Compose, AWS (EC2, RDS, S3), CloudFormation, GitHub Actions

[Email me](mailto:qzeng16@jh.edu)
