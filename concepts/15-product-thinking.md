# 15. Product Thinking & MVP

## Why This Matters
Building the right thing matters more than building the thing right. Product thinking prevents wasted engineering effort.

---

## MVP Mindset

### What Is an MVP?
The **smallest version of the product that delivers value** and lets you learn from real users.

It's NOT:
- A prototype (that's for internal testing)
- A half-finished product (it should work well for its scope)
- Version 1.0 (it's version 0.1)

### The MVP Formula
```
MVP = Core Value Proposition + Minimum Usable Interface + Just Enough Quality
```

### Scoping an MVP
Ask these questions:
1. **What is the one thing this app must do?** (not five things — one)
2. **Who is the first user?** (not "everyone" — one persona)
3. **What's the simplest way to deliver that?** (not the most elegant)
4. **What can I skip for now?** (everything that isn't #1)

---

## Feature Prioritization

### The ICE Framework
Score each feature 1-10:

| Factor | Question |
|--------|----------|
| **Impact** | How much will this move the needle? |
| **Confidence** | How sure are we this will work? |
| **Ease** | How quickly can we build this? |

**ICE Score = Impact x Confidence x Ease**

Build highest scores first.

### MoSCoW Method
| Category | Meaning | Example |
|----------|---------|---------|
| **Must** | App doesn't work without it | User login, core workflow |
| **Should** | Important but can workaround | Search, filtering |
| **Could** | Nice to have | Dark mode, export to CSV |
| **Won't** | Not this version | Mobile app, AI assistant |

---

## User Stories

### Format
```
As a [type of user],
I want to [perform an action],
so that [I get a benefit].
```

### Examples for Pathlight AI
```
As a client admin,
I want to see all my active workflows in a dashboard,
so that I can monitor their status at a glance.

As an agency operator,
I want to create workflows on behalf of clients,
so that I can deliver automation services efficiently.

As a client user,
I want to receive email notifications when a workflow fails,
so that I can take corrective action quickly.
```

### Acceptance Criteria
Each story needs clear "done" criteria:
```
Given: I am logged in as a client admin
When: I navigate to /dashboard/workflows
Then: I see a list of all workflows for my organization
And: Each workflow shows name, status, last run time
And: I can filter by status (active, paused, failed)
```

---

## Build Phases

### Phase 1: Core (MVP)
- One user type, one core flow
- Manual processes for edge cases
- Basic UI (functional, not polished)
- No admin panel (use DB directly)

### Phase 2: Usable
- Additional user roles
- Error handling and edge cases
- Basic admin features
- Notifications

### Phase 3: Scalable
- Performance optimization
- Advanced features
- Analytics/reporting
- API for integrations

### Phase 4: Polished
- Design refinement
- Mobile responsiveness
- Advanced admin tools
- Self-service onboarding

---

## Decision-Making Framework

### Build vs Buy vs Integrate
| Factor | Build | Buy/SaaS | Integrate (n8n) |
|--------|-------|----------|-----------------|
| Core differentiator? | Build it | No | No |
| Commoditized feature? | No | Use a service | Use a service |
| Need full control? | Build it | No | Maybe |
| Time-critical? | No | Yes | Yes |
| Complex integration? | Maybe | No | Yes — n8n shines here |

### Tech Choice Checklist
Before adding a new tool/library/service:
- [ ] Does it solve a real problem we have now (not hypothetically)?
- [ ] Is it maintained and well-documented?
- [ ] Can we switch away from it without rewriting everything?
- [ ] Does the team (even if it's just you) know how to use it?
- [ ] Is it proven at our scale? (We don't need tools for 1M users on day 1)

---

## Shipping Checklist

### Before Each Release
- [ ] Core flow works end-to-end
- [ ] Error states handled gracefully
- [ ] Loading states present (no blank screens)
- [ ] Basic input validation (client + server)
- [ ] Auth/permissions working
- [ ] No secrets in code
- [ ] Works on target browsers/devices
- [ ] README updated with setup instructions

### Before Going Live
- [ ] Domain and SSL configured
- [ ] Environment variables set in production
- [ ] Database backed up
- [ ] Monitoring and alerts configured
- [ ] Error tracking (Sentry) connected
- [ ] Health check endpoint working
- [ ] Rate limiting enabled
- [ ] CORS properly configured

---

## Feedback Loops

### Build → Measure → Learn
```
Build MVP → Deploy → Collect Data → Analyze → Decide → Build Next
     ↑                                                      |
     └──────────────────────────────────────────────────────┘
```

### What to Measure
- **Usage:** Are people using the feature?
- **Completion:** Are they completing the flow?
- **Errors:** Where do they get stuck?
- **Feedback:** What do they say? (Direct asks beat analytics)

---

## Anti-Patterns
- **Building for hypothetical users** — Build for the user in front of you
- **Feature creep** — "While we're at it..." is the enemy of shipping
- **Perfectionism** — Good enough today beats perfect next month
- **No feedback loop** — Building without talking to users is guessing
- **Gold plating** — Adding polish to features nobody uses yet
