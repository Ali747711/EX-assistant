---
name: generating-proposals
description: Generates freelance client proposals from a project request or brief. Use when the user mentions a new client inquiry, project request, proposal, quote, bid, Upwork job, or wants to respond to a freelance opportunity.
---

# Generating Client Proposals

Turn a client request into a structured proposal ready to send. Detects platform (Upwork vs direct client) and uses the right format.

## Platform Detection

Detect which mode to use based on context:

| Signal | Mode |
|--------|------|
| User mentions "Upwork", "proposal", "connects", job description with structured requirements | **Upwork Mode** |
| User mentions "client email", "inquiry", "quote", direct message from a person | **Direct Client Mode** |
| Unclear | Ask: "Is this for Upwork or a direct client?" |

---

## Mode 1: Upwork Proposals

### Key Research (from raw/upwork/)

- Short proposals (195-285 words) get 30% more replies than long ones
- Clients scan proposals for 18-30 seconds on mobile
- Applying within 1 hour of posting increases response by 48%
- Using client's name vs generic greeting: +60% response improvement
- Specific numbers beat vague claims: "47 stores built" > "extensive experience"
- Including relevant portfolio samples boosts engagement by ~40%
- Hybrid approach (AI draft + human review) achieves 24-35% response rates

### 7-Part Formula

Every Upwork proposal follows this structure:

| Part | Max Words | What to Write |
|------|-----------|---------------|
| **1. Hook** | 25 | Client name (if visible) + reference their specific problem/product |
| **2. Relevance** | 50-75 | Your most comparable past project with quantified results |
| **3. Solution** | 50-75 | Bullet list of exact deliverables or how you'd approach their work |
| **4. Proof** | 30-50 | 1-2 past projects with specific metrics |
| **5. Timeline** | 15-25 | Specific availability, not "ASAP" or "flexible" |
| **6. Investment** | 10-15 | Clear rate or fixed price — no ranges |
| **7. CTA** | 15-20 | One specific next step (trial task, call, code walkthrough) |

**Total target: 195-285 words.**

### Upwork Proposal Workflow

```
- [ ] Step 1: Analyze the job description
- [ ] Step 2: Match Azamat's experience to requirements
- [ ] Step 3: Identify the portfolio piece to reference
- [ ] Step 4: Draft using the 7-part formula
- [ ] Step 5: Verify word count (195-285) and check quality
```

#### Step 1: Analyze the Job Description

Extract from the posting:
- **What they're building** (product type, industry)
- **Their stack** (match each item to Azamat's experience)
- **Screening question** (many posts end with a specific ask — answer it directly)
- **Budget/rate** (fixed or hourly, and what range)
- **Red flags** (unrealistic scope, no payment verification, vague requirements)

#### Step 2: Match Experience to Requirements

Map their requirements to Azamat's real work:

| Their Need | Azamat's Match | Source |
|------------|---------------|--------|
| React/Next.js | Silk Road Professionals dashboard, Livit, Morning Cup | context/me.md |
| NestJS/Node.js | Silk Road Professionals API (40+ endpoints) | context/me.md |
| PostgreSQL | Silk Road Professionals database | context/me.md |
| MongoDB | ISHONCH inventory system (60% query reduction) | context/me.md |
| Real-time/Socket.io | Silk Road notifications (read receipts, typing) | context/me.md |
| Docker/AWS | Multi-stage builds, EC2, S3, Nginx, PM2 | context/me.md |
| AI Integration | OpenAI API, LangChain, Groq, Ollama | context/me.md |
| Auth/JWT | JWT + refresh token rotation, 4-level RBAC | context/me.md |
| Stripe/Payments | E-commerce platform integration | portfolio |
| Java/Spring Boot | ISHONCH catalog system (30+ endpoints) | context/me.md |

Always use **specific numbers** from real projects. Never use vague claims like "extensive experience."

#### Step 3: Identify Portfolio Piece

Choose the most relevant project to reference. Priority:
1. **Exact industry match** (real estate job → Livit)
2. **Stack match** (NestJS job → Silk Road)
3. **Problem match** (inventory system → ISHONCH)

If the user specifies which project to reference, use that one.

#### Step 4: Draft Using 7-Part Formula

Use the template in [upwork-proposal-template.md](upwork-proposal-template.md).

Critical rules:
- **Never** start with "Dear Hiring Manager" or "I am writing to express my interest"
- **Never** list skills without connecting them to their specific project
- **Always** answer their screening question if they have one
- **Always** mention timezone/availability proactively
- Sign off with "— Azamat"

#### Step 5: Quality Check

Before presenting the proposal:
- [ ] Word count between 195-285?
- [ ] Opens with their product/problem, not "I am..."?
- [ ] Contains at least 2 specific numbers/metrics?
- [ ] Every stack item in their listing is addressed?
- [ ] Screening question answered directly?
- [ ] Ends with one clear, low-friction CTA?
- [ ] No generic phrases ("I'm passionate about...", "I'd love the opportunity...")?

### Upwork Bidding Strategy Notes

- **Client vetting**: Check payment verification, hiring history, total spend. Flag if unverified.
- **Rate strategy**: Azamat's base is $25-27/hr. For first 3-5 jobs, competitive pricing wins reviews. After Top Rated, $45-55/hr.
- **Fixed-price jobs under $500**: Easier to win with 0 reviews — prioritize these early.
- **Connects**: Each proposal costs connects. Don't waste on low-quality postings.
- **Follow-up**: If no response in 48 hours, a polite follow-up boosts reply rate by 18%.

---

## Mode 2: Direct Client Proposals

For direct clients (email, Slack, referrals) — use the longer format.

### Workflow

```
- [ ] Step 1: Clarify the request
- [ ] Step 2: Break down requirements
- [ ] Step 3: Define scope and deliverables
- [ ] Step 4: Estimate timeline and pricing
- [ ] Step 5: Draft the proposal
- [ ] Step 6: Review and refine
```

### Step 1: Clarify the Request

Ask for any missing info. At minimum, establish:
- What the client wants built
- Their timeline expectations
- Their budget range (if known)
- Any technical constraints or preferences

If the user provides a raw message from a client, extract these details from it.

### Step 2: Break Down Requirements

Create a structured breakdown:

```markdown
## Requirements

### Core Features
- [Feature]: [One-line description]

### Nice-to-Haves (if mentioned)
- [Feature]: [One-line description]

### Technical Constraints
- [Stack, hosting, integrations, existing systems]
```

### Step 3: Define Scope and Deliverables

Split work into clear phases with concrete deliverables:

```markdown
## Scope

### Phase 1: [Name] (Week 1-X)
- Deliverable: ...
- Deliverable: ...

### Phase 2: [Name] (Week X-Y)
- Deliverable: ...

### Out of Scope
- [Explicitly list what's NOT included]
```

Always include an "Out of Scope" section to prevent scope creep.

### Step 4: Estimate Timeline and Pricing

Ask the user how they want to price it:
- **Fixed price** -- provide a total with phase breakdown
- **Hourly** -- estimate hours per phase
- **Milestone-based** -- tie payments to deliverables

If the user hasn't specified, default to milestone-based pricing with phase deliverables.

### Step 5: Draft the Proposal

Use the template in [proposal-template.md](proposal-template.md). Adapt tone and length to the client context:
- **Small/casual client**: Keep it short and direct
- **Corporate/enterprise client**: More formal, include methodology section

### Step 6: Review and Refine

Before finalizing, check:
- Does the scope match what the client actually asked for?
- Are deliverables specific and measurable?
- Is the timeline realistic?
- Are assumptions and exclusions clearly stated?
- Is the tone professional but not overly corporate?

Ask the user to confirm before sending.

## Pricing Guidelines

When the user doesn't specify rates, ask. Never assume pricing. Useful prompts:
- "What's your hourly rate for this type of work?"
- "Do you have a target budget for this project?"
- "Want to price this fixed, hourly, or milestone-based?"

## Research Reference

Upwork-specific research is stored in:
- `raw/upwork/2026-04-16-upwork-profile-optimization-guide.md`
- `raw/upwork/2026-04-16-upwork-proposal-7-part-formula.md`
- `raw/upwork/2026-04-16-upwork-algorithm-jss-seo.md`

## Output

- **Upwork**: Ready-to-paste proposal text (195-285 words). No formatting beyond what Upwork supports.
- **Direct client**: Ready-to-send proposal for email or document. Always end with a clear next step.
