# VintageFind

Visual search engine for secondhand fashion. Upload a photo → find matching listings on eBay (and later other resale platforms).

## Quick Context

- **Stack**: Next.js 14, Tailwind, Claude Vision API, eBay Browse API
- **Status**: Planning phase
- **Goal**: MVP that searches eBay from a photo

## Key Files

| File | Purpose |
|------|---------|
| `PLAN.md` | Full project specification and architecture |
| `src/lib/claude.ts` | Claude Vision API integration |
| `src/lib/ebay.ts` | eBay Browse API integration |
| `src/app/api/search/route.ts` | Main search endpoint |

## Commands

```bash
npm run dev      # Start dev server
npm run build    # Build for production
npm run lint     # Run linter
```

## API Keys Required

- `ANTHROPIC_API_KEY` - For Claude Vision
- `EBAY_APP_ID` - For eBay API
- `EBAY_CERT_ID` - For eBay API

## Current Phase

**Phase 1: MVP**
- Image upload
- Claude Vision attribute extraction
- eBay search
- Results display sorted by price

## Notes

- Use claude-3-haiku for vision (cost-effective)
- eBay API free tier: 5000 calls/day
- Start with eBay Sandbox environment for testing
