# Zero-Employee Business

A complete system for running an automated business with AI agents.

## The Team

| Agent | Role | What it does |
|-------|------|--------------|
| Sales Agent | 💰 | Qualifies leads, follows up, closes deals |
| Support Agent | 🎧 | Answers questions, resolves issues |
| Content Agent | ✍️ | Creates content, manages social |
| Analytics Agent | 📊 | Tracks metrics, generates reports |

## Quick Start

### 1. Deploy the Landing Page
```
npx vercel --prod
```

### 2. Configure Agents
Copy each agent's SOUL.md to your OpenClaw workspace:
```
/agents/sales/SOUL.md → Your main SOUL.md
```

### 3. Set Up Communication
- Connect email (Gmail)
- Connect Telegram/WhatsApp
- Set up CRM

### 4. Launch
- Test each agent
- Monitor performance
- Optimize workflows

## Minimum Viable Setup

To test the model, you need:

1. **Sales Agent** - Most important
2. **Basic landing page** - For lead capture
3. **Email** - For follow-ups

Total cost: ~£89-297/month

## Pricing Tiers

- Starter: £297/mo (2 agents)
- Growth: £497/mo (4 agents)
- Enterprise: £997/mo (unlimited)

## Niche Examples

- Plumbers → AI receptionist for bookings
- Restaurants → AI for reservations & orders
- Salons → AI for appointments
- Dental → AI for bookings & inquiries

## Files

```
/agents/
├── sales/      # Sales agent config
├── support/    # Support agent config
├── content/    # Content agent config
└── analytics/  # Analytics agent config

index.html     # Landing page
```

## License

MIT
