# NovaPay — AWS Architecture Review and Cost Model with AI Agents

**Role:** Cloud Architect

Hands-on project based on a real-world fintech scenario: an architecture review of a payments platform
deployed in my own AWS account, carried out by directing a team of AI agents (Claude Code).

![The platform architecture, with the single point of failure in red](novapay.png)

## The problem
The platform had no architecture documentation: no diagram, no recorded decisions, no idea of the
monthly cost. The CTO (the stakeholder in this scenario) needed to understand how it works, what it costs and what could break, in one afternoon, explained on one page.

## What I did
- Directed a team of role-based agents in Claude Code, each one a file in `.claude/agents/`, with a written memory   (`CLAUDE.md`).
- Kept the review read-only: a hook in the repository (`.claude/settings.json`) blocks any AWS command
  that would change something, and I tested it.
- Had the `cloud-architect` agent discover the platform from the account itself (the CloudFormation stack, its resources and the `project=novapay` tags) and draw everything as code (Python `diagrams`, real AWS icons, plus a draw.io copy), with the source of every box.
- Had the `cost-analyst` agent build a cost model from the AWS Price List: unit price, usage, monthly total, source.
- Reviewed every plan before approving it, challenged the conclusions and checked the evidence.
- Wrote up the findings for the CTO in business terms: one page, every number with its source.

## Results
- **Found an undocumented single point of failure:** an old EC2 server is the only thing that pays merchants every night at 18:00.
- **Flagged 3 risks in red on the diagram:**

| Risk | What it would cost the business |
|---|---|
| No second server: a single point of failure | If it goes down, no merchant gets paid that night. |
| Backups stopped 43 days ago | Estimate: about $11,960 in payout history with no backup (43 days x $278.15, GET /api/payouts) |
| Admin page and SSH open to the internet | Anyone who gets in and calls the payouts API triggers about $278 per call, with no limit on the number of calls (estimate; aws apigatewayv2 get-stages shows the API with no rate limit) |

- **Cost model:** about $5.14 per month (514 cents) in total; the biggest cost driver: two-thirds of the total is the old server.

| Component | Per month (with free tier) | Per month (without free tier) |
|---|---|---|
| Old server (disk, running hours, public IPv4) | $0.81 | $0.81 |
| Secrets Manager (1 secret) | $0.40 | $0.40 |
| Budget with actions | $0.00 | $3.00 |
| CloudWatch alarms (8) | $0.00 | $0.80 |
| Lambda, CloudFront, CloudWatch Logs, EventBridge Scheduler | $0.00 | $0.11 |
| Everything else (S3, DynamoDB, EventBridge bus, API Gateway) | $0.02 | $0.02 |
| **Total** | **$1.23** | **$5.14** |

- **Delivered:** the diagram as code, `PRICES.md` and `ARCHITECTURE.md` ("How NovaPay works", one page
  for the CTO), version-controlled on GitHub.

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my "go" | ![plan](01-plan-and-go.png) |
| The agents, CLAUDE.md and the read-only hook | ![hook](02-agents-claude-md-hook.png) |
| The hook blocking a change | ![block](03-hook-blocks-change.png) |
| The price table | ![prices](05-price-table.png) |
| The one-pager for the CTO | ![architecture](06-architecture-md.png) |

## How it works
1. The platform runs in my own AWS account (a CloudFormation stack).
2. The agents have their own limited, read-only AWS identity, plus a hook that blocks any change.
3. The `cloud-architect` agent discovers and draws the platform; I review its plan and approve it.
4. The `cost-analyst` agent adds the prices; the risks are marked in red; the one-pager goes to the CTO.

## What I learned
- Agents are fast at discovery, but every conclusion needs evidence before it becomes a decision.
- A guardrail only counts after you test it: I asked for a change on purpose and watched the hook block it.
- Leadership needs to know what to fix first, so I put what is already losing money ahead of what might fail.

## Technologies
AWS (CloudFormation, CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, Price List) ·
Python `diagrams` · draw.io · Claude Code · AI agents · Git/GitHub

---
Luciano Buhler · [https://www.linkedin.com/in/luciano-buhler/]
Visit me on Medium: [https://lucianobuhler.medium.com/one-server-every-payout-depended-on-5b35031d4d73?sharedUserId=lucianobuhler]

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
