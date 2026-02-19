# VintageFind - Visual Search for Secondhand Fashion

> Upload a photo, find the cheapest listing across resale platforms.

## Problem Statement

Finding specific vintage/secondhand clothing items is painful:
- Google Image Search prioritizes new retail, not resale platforms
- Secondhand listings are ephemeral and poorly indexed
- Manually searching eBay, Grailed, Depop, etc. is time-consuming
- No tool aggregates results and sorts by price/condition

## Solution

A web app that:
1. Takes a photo of a clothing item
2. Extracts searchable attributes using AI vision
3. Searches resale platforms via APIs
4. Returns matching listings sorted by price or quality

## Target Users

- Vintage fashion enthusiasts
- Thrift flippers looking for deals
- People trying to find specific discontinued items
- Budget-conscious shoppers

---

## Technical Architecture

### System Flow

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐     ┌──────────────┐
│ User Photo  │ ──▶ │ Claude Vision   │ ──▶ │ eBay API    │ ──▶ │ Results UI   │
│ (Upload)    │     │ (Extract attrs) │     │ (Search)    │     │ (Sorted)     │
└─────────────┘     └─────────────────┘     └─────────────┘     └──────────────┘
```

### Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | Next.js 14 (App Router) | React ecosystem, easy deployment, API routes built-in |
| **Styling** | Tailwind CSS | Fast to prototype, responsive by default |
| **Image Analysis** | Claude Vision API | Best-in-class for detailed clothing description |
| **Search** | eBay Browse API | Official API, free tier, largest secondhand inventory |
| **Deployment** | Vercel | Free tier sufficient for MVP, seamless Next.js deploy |

### API Costs (Estimated)

| Service | Cost | Notes |
|---------|------|-------|
| Claude Vision | ~$0.01-0.02/image | Using claude-3-haiku for cost efficiency |
| eBay API | Free | 5000 calls/day on free tier |
| Vercel | Free | Hobby tier sufficient |
| **Total** | ~$10-20/month | At ~1000 searches/month |

---

## Features

### MVP (Phase 1)

- [ ] Image upload (drag & drop + file picker + camera capture)
- [ ] Claude Vision extracts: brand, item type, color, era/style, condition descriptors
- [ ] eBay API search with extracted attributes
- [ ] Results grid showing: image, title, price, condition, seller rating
- [ ] Sort by: price (low→high), price (high→low), best match
- [ ] Filter by: price range, condition
- [ ] Direct links to eBay listings

### Phase 2 (If MVP Works)

- [ ] Add Grailed search (scraping with Playwright)
- [ ] User accounts (save searches, favorites)
- [ ] Price alerts (notify when item drops below threshold)
- [ ] Search history
- [ ] Share results via link

### Phase 3 (Scale)

- [ ] Add more platforms: Depop, Poshmark, Vestiaire, Mercari
- [ ] Price comparison across platforms
- [ ] "Similar items" suggestions
- [ ] Mobile app (React Native or PWA)

---

## Data Models

### SearchRequest

```typescript
interface SearchRequest {
  imageUrl: string;          // Uploaded image (stored temporarily)
  extractedAttributes: {
    brand?: string;          // "Nike", "Levi's", "Unknown"
    itemType: string;        // "jacket", "t-shirt", "pants"
    color: string[];         // ["blue", "white"]
    style?: string;          // "90s", "vintage", "Y2K"
    material?: string;       // "denim", "leather", "cotton"
    gender?: string;         // "men", "women", "unisex"
    keywords: string[];      // Additional searchable terms
  };
  filters?: {
    minPrice?: number;
    maxPrice?: number;
    condition?: string[];    // "new", "like new", "good", "fair"
  };
}
```

### SearchResult

```typescript
interface SearchResult {
  id: string;
  platform: "ebay" | "grailed" | "depop";
  title: string;
  price: number;
  currency: string;
  condition: string;
  imageUrl: string;
  listingUrl: string;
  sellerRating?: number;
  shippingCost?: number;
  location?: string;
}
```

---

## API Design

### POST /api/search

**Request:**
```json
{
  "image": "base64_encoded_image_or_url",
  "filters": {
    "minPrice": 0,
    "maxPrice": 200,
    "condition": ["new", "like new"]
  }
}
```

**Response:**
```json
{
  "query": {
    "extracted": {
      "brand": "Nike",
      "itemType": "windbreaker",
      "color": ["blue", "black"],
      "style": "90s vintage"
    },
    "searchTerms": "vintage Nike windbreaker blue 90s"
  },
  "results": [
    {
      "id": "ebay_123456",
      "platform": "ebay",
      "title": "Vintage 90s Nike Windbreaker Blue XL",
      "price": 45.00,
      "currency": "USD",
      "condition": "Pre-owned",
      "imageUrl": "https://...",
      "listingUrl": "https://ebay.com/...",
      "sellerRating": 99.2
    }
  ],
  "totalResults": 47
}
```

---

## Project Structure

```
vintage-find/
├── src/
│   ├── app/
│   │   ├── page.tsx              # Main search page
│   │   ├── layout.tsx            # Root layout
│   │   ├── api/
│   │   │   └── search/
│   │   │       └── route.ts      # Search endpoint
│   │   └── results/
│   │       └── page.tsx          # Results display
│   ├── components/
│   │   ├── ImageUpload.tsx       # Drag & drop + camera
│   │   ├── ResultCard.tsx        # Single listing card
│   │   ├── ResultsGrid.tsx       # Grid of results
│   │   ├── Filters.tsx           # Price/condition filters
│   │   └── SortDropdown.tsx      # Sort options
│   ├── lib/
│   │   ├── claude.ts             # Claude Vision API wrapper
│   │   ├── ebay.ts               # eBay API wrapper
│   │   └── types.ts              # TypeScript interfaces
│   └── styles/
│       └── globals.css           # Tailwind imports
├── public/
├── .env.local                    # API keys (not committed)
├── .env.example                  # Template for env vars
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

---

## Development Phases

### Phase 1: Setup (Day 1)
- [x] Create project plan
- [ ] Initialize Next.js project
- [ ] Set up Tailwind CSS
- [ ] Create basic page layout
- [ ] Set up environment variables

### Phase 2: Core Features (Days 2-3)
- [ ] Implement image upload component
- [ ] Integrate Claude Vision API
- [ ] Integrate eBay Browse API
- [ ] Build results display

### Phase 3: Polish (Days 4-5)
- [ ] Add filters and sorting
- [ ] Mobile responsive design
- [ ] Error handling
- [ ] Loading states
- [ ] Deploy to Vercel

---

## Environment Variables

```bash
# .env.local
ANTHROPIC_API_KEY=sk-ant-...
EBAY_APP_ID=your-ebay-app-id
EBAY_CERT_ID=your-ebay-cert-id
EBAY_ENVIRONMENT=SANDBOX  # or PRODUCTION
```

---

## eBay API Setup

1. Create eBay Developer account: https://developer.ebay.com/
2. Create application to get App ID and Cert ID
3. Use Browse API for searching: https://developer.ebay.com/api-docs/buy/browse/overview.html
4. Start with Sandbox environment for testing

### Key Endpoints

- `GET /buy/browse/v1/item_summary/search` - Search for items
- `GET /buy/browse/v1/item/{item_id}` - Get item details

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Claude Vision misidentifies items | Poor search results | Show extracted attributes, allow user to edit |
| eBay API rate limits | Service degradation | Cache results, implement backoff |
| No matching results found | Bad UX | Suggest broader search terms, show similar items |
| Image quality too low | Poor attribute extraction | Guide user on photo requirements |

---

## Success Metrics

**MVP Success** (validate concept):
- Can successfully find relevant eBay listings for 8/10 test images
- Search completes in under 5 seconds
- At least one result in top 5 is a reasonable match

**Product Success** (if launched):
- User completes search (doesn't abandon)
- User clicks through to listing
- User returns to use again

---

## Open Questions

1. Should we support multiple images per search (front + back of item)?
2. Do we need user accounts for MVP or can it be fully anonymous?
3. What's the image size limit we should accept?
4. Should we cache popular searches?

---

## Next Steps

1. Initialize the Next.js project
2. Get eBay API credentials (sandbox first)
3. Build image upload → Claude Vision flow
4. Connect to eBay search
5. Deploy MVP
