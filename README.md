# Car Scraping Admin Dashboard with AI Analysis

A complete automotive market management system featuring web scraping validation, LLM-powered analysis, and AI clustering of car listings in Madagascar.

## System Overview

**Backend**: Flask REST API with MongoDB integration, LLM analysis, and intelligent clustering.
**Frontend**: React admin dashboard for scraping validation, AI insights, and market analysis.
**Database**: MongoDB for persistent storage of validated and analyzed listings.
**AI Services**: OpenAI/Claude integration for car analysis, market value estimation, and semantic clustering.

## Core Features

### 1. Scraping & Validation
- Import car listings from apifyclient scraper
- Multi-step validation workflow (Review → Edit → Confirm → Save)
- Real-time comparison of original vs. modified data
- Draft/Validated/Analyzed/Rejected status tracking
- MongoDB persistence with full audit trail

### 2. AI Analysis
- Market value estimation with confidence scores
- Condition assessment and quality scoring (0-100)
- Demand forecasting based on market data
- Key insights generation
- Market comparison analysis against similar listings

### 3. Market Clustering
- LLM-powered semantic similarity clustering
- Group cars by vehicle type, price range, condition, features
- Cluster profiling with common characteristics
- Market trend analysis and actionable insights
- Dynamic cluster visualization

## Technology Stack

**Backend:**
- Flask 2.3.3 - Web framework
- PyMongo 4.5.0 - MongoDB driver
- OpenAI/Anthropic - LLM integration
- Python 3.8+

**Frontend:**
- Next.js 15+ - React framework
- TypeScript - Type safety
- Tailwind CSS - Styling
- shadcn/ui - Component library
- Axios - API calls

**Database:**
- MongoDB - Document storage
- Indexes for performance optimization

## Quick Start

### Prerequisites
- Python 3.8+
- Node.js 16+
- MongoDB (local or Atlas)

### Setup

```bash
# 1. Backend
cd backend
pip install -r requirements.txt
cp .env.example .env
# Edit .env with MongoDB URI and LLM API keys
python app.py

# 2. Frontend (new terminal)
npm install
npm run dev
```

Access dashboard at `http://localhost:3000`

**See `QUICKSTART.md` for detailed steps.**

## Project Structure

```
project/
├── backend/                          # Flask API
│   ├── app.py                       # Entry point
│   ├── config.py                    # Configuration
│   ├── models/car_listing.py        # MongoDB model
│   ├── services/                    # Business logic
│   │   ├── scraping_service.py
│   │   ├── llm_analysis_service.py
│   │   └── llm_clustering_service.py
│   ├── controllers/                 # Route handlers
│   ├── utils/llm_client.py         # LLM wrapper
│   └── scripts/                     # Standalone scripts
│       ├── car_analysis.py
│       └── clustering_analysis.py
│
└── frontend/                         # React/Next.js
    ├── app/admin/                   # Admin pages
    │   ├── page.tsx                 # Dashboard
    │   ├── scraping/                # Scraping page
    │   ├── analysis/                # Analysis page
    │   ├── clustering/              # Clustering page
    │   └── listings/                # Listings page
    └── components/
        └── scraping/                # Validation components
```

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/scraping/import` | Import scraped listings |
| GET | `/api/scraping/pending` | Get draft listings |
| POST | `/api/scraping/validate` | Validate a listing |
| GET | `/api/listings` | Get all listings |
| POST | `/api/analysis/analyze/<id>` | Analyze listing with LLM |
| POST | `/api/clustering/cluster` | Run clustering analysis |
| GET | `/api/clustering/clusters` | Get all clusters |

## Key Features

### Validation Workflow
1. **Review**: Examine scraped data
2. **Edit**: Modify fields if needed
3. **Confirm**: Final review before saving
4. **Save**: Persist to MongoDB with status

### Analysis Process
- Market value estimation with confidence levels
- Condition assessment from description
- Demand forecasting based on market trends
- Quality scoring (0-100 scale)
- Key insights highlighting important factors

### Clustering Algorithm
- Groups similar cars using LLM embeddings
- Identifies market segments
- Generates cluster profiles
- Provides market insights and trends
- Shows characteristic patterns

## Configuration

Create `.env` in `backend/`:

```env
MONGO_URI=mongodb://localhost:27017/car_scraping
LLM_PROVIDER=openai
LLM_MODEL=gpt-3.5-turbo
OPENAI_API_KEY=sk-...
CORS_ORIGINS=http://localhost:3000
```

## Standalone Scripts

```bash
# Analyze validated listings
python backend/scripts/car_analysis.py --batch-size 20

# Run clustering
python backend/scripts/clustering_analysis.py --limit 50
```

## Integration with Your Scraper

Format your apifyclient results and send to API:

```python
import requests

results = [
    {
        'title': 'Toyota Camry 2020',
        'price': 18000,
        'condition': 'used',
        'location': 'Antananarivo, Madagascar',
        'description': '...',
        'images': [],
        'url': '...',
        'scraped_at': datetime.now()
    }
]

requests.post('http://localhost:5000/api/scraping/import', json={'results': results})
```

## Database Schema

Car listings stored with:
- Original scraped data
- Modified data (after validation)
- LLM analysis results (market value, quality score, insights)
- Cluster assignment (ID, name, profile)
- Status tracking (draft, validated, analyzed, rejected)
- Audit timestamps (created, updated, validated)

## Development

**Frontend development:**
```bash
npm run dev      # Start dev server
npm run build    # Build for production
```

**Backend development:**
```bash
python app.py                  # Development mode
python backend/scripts/car_analysis.py    # Analyze listings
python backend/scripts/clustering_analysis.py  # Cluster listings
```

## Deployment

**Frontend**: Deploy to Vercel, Netlify, or any Node.js host
**Backend**: Deploy to Heroku, PythonAnywhere, AWS Lambda, or any Python host

Configure environment variables for production MongoDB and LLM services.

## Documentation

- **`QUICKSTART.md`** - Get running in 5 minutes
- **`SETUP.md`** - Comprehensive setup guide
- **`backend/app.py`** - API route documentation
- **`backend/services/`** - Business logic implementation

## Support

For issues or questions:
1. Check `SETUP.md` for configuration help
2. Review API endpoints in `app.py`
3. Check component implementation in `components/`
4. Verify MongoDB connection and LLM API keys

## License

Proprietary - Automotive Market Analysis System

---

**Ready to start?** Follow `QUICKSTART.md` to get the system running locally.
"# projetscrapeauto" 
