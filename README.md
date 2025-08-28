# Smart Job Matching & Precision Search Platform

A comprehensive AI-powered job matching platform that eliminates false positives through precision filtering and semantic search capabilities.

## Features

### Core Functionality
- **AI-Powered Matching**: Semantic search using TF-IDF and embedding-based algorithms
- **Precision Filtering**: Strict rule-based filtering to eliminate false positives
- **Natural Language Queries**: Search using plain English queries like "Python developers in Bangalore with 3+ years experience"
- **Resume Parsing**: Automated extraction of candidate information from PDF/DOCX resumes
- **Advanced Analytics**: Comprehensive insights and matching statistics

### Technical Capabilities
- **Multi-Criteria Matching**: Skills, experience, location, education, salary matching
- **Configurable Precision Levels**: Adjustable strictness for different use cases
- **Real-time Search**: Fast semantic search with intelligent caching
- **Scalable Architecture**: Built for high-volume job matching operations

## Quick Start

### Prerequisites
- Node.js 18+ 
- MongoDB database
- Environment variables configured

### Environment Variables
Create a `.env.local` file with:
\`\`\`
MONGODB_URI=your_mongodb_connection_string
\`\`\`

### Installation & Setup

1. **Install Dependencies**
   \`\`\`bash
   npm install
   \`\`\`

2. **Seed Database**
   Run the database seeding script to populate with sample data:
   \`\`\`bash
   # This will create sample jobs and candidates
   npm run seed
   \`\`\`

3. **Generate Embeddings**
   Generate AI embeddings for semantic search:
   \`\`\`bash
   # This creates vector embeddings for all jobs and candidates
   npm run generate-embeddings
   \`\`\`

4. **Start Development Server**
   \`\`\`bash
   npm run dev
   \`\`\`

5. **Access the Application**
   - Main App: http://localhost:3000
   - Demo & Testing: http://localhost:3000/demo
   - Health Check: http://localhost:3000/api/health

## Usage Guide

### 1. Upload Resumes
- Navigate to `/upload`
- Upload PDF/DOCX resume files
- System automatically extracts and parses candidate information

### 2. Natural Language Search
- Use `/search` for intelligent queries
- Examples:
  - "Python developers in Pune with 3+ years experience"
  - "Remote React jobs paying above 15 LPA"
  - "Only undergraduates from IIT with Java skills"

### 3. Precision Matching
- System automatically applies precision filters
- Configurable strictness levels
- Eliminates false positives from AI matching

### 4. Analytics & Insights
- Visit `/analytics` for comprehensive statistics
- Match success rates, popular skills, location trends
- System performance metrics

## API Endpoints

### Core APIs
- `GET /api/jobs` - List jobs with filtering
- `POST /api/jobs` - Create new job
- `GET /api/candidates` - List candidates with filtering
- `POST /api/upload-resume` - Upload and parse resume

### Search & Matching
- `POST /api/search/natural-language` - Natural language search
- `POST /api/search/precise` - Precision filtered search
- `POST /api/match/jobs` - Find matching jobs for candidate
- `POST /api/match/candidates` - Find matching candidates for job

### System
- `GET /api/health` - System health check
- `POST /api/parse-query` - Parse natural language query

## Architecture

### Backend Components
- **MongoDB**: Primary database for jobs and candidates
- **Matching Engine**: TF-IDF and embedding-based similarity
- **Precision Filter**: Rule-based filtering system
- **Resume Parser**: PDF/DOCX text extraction and parsing
- **NL Parser**: Natural language query understanding

### Frontend Components
- **Next.js 14**: React framework with App Router
- **Tailwind CSS**: Utility-first styling
- **shadcn/ui**: Component library
- **Real-time Search**: Instant search with debouncing

## Testing

### Demo Interface
Access `/demo` for comprehensive system testing:
- Health checks and system status
- Natural language search testing
- Precision filtering validation
- Integration test suite

### Manual Testing
1. Upload sample resumes
2. Create test job postings
3. Run natural language queries
4. Verify precision filtering
5. Check match accuracy

## Performance

### Optimization Features
- **Intelligent Caching**: Search results and embeddings cached
- **Batch Processing**: Bulk operations for large datasets
- **Indexed Queries**: Optimized database queries
- **Lazy Loading**: Progressive data loading in UI

### Scalability
- Horizontal scaling support
- Microservice-ready architecture
- Database connection pooling
- Efficient memory management

## Troubleshooting

### Common Issues
1. **Database Connection**: Verify MONGODB_URI is correct
2. **Missing Embeddings**: Run `npm run generate-embeddings`
3. **Search Not Working**: Check if database is seeded
4. **Upload Failures**: Ensure file size limits are appropriate

### Health Monitoring
- Use `/api/health` endpoint for system status
- Check `/demo` page for comprehensive testing
- Monitor database connection and collection status

## Contributing

1. Fork the repository
2. Create feature branch
3. Add tests for new functionality
4. Submit pull request with detailed description

## License

MIT License - see LICENSE file for details
