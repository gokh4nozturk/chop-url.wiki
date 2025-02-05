# Technical Specifications

## System Architecture

### Overview
Chop URL is built using a modern serverless architecture, leveraging Cloudflare Workers for edge computing and Vercel for frontend deployment.

```mermaid
graph TD
    A[Client Applications] --> B[Cloudflare Workers]
    B --> C[Auth Service]
    B --> D[URL Service]
    B --> E[Analytics Service]
    D --> F[(D1 Database)]
    C --> F
    E --> F
    D --> G[KV Cache]
```

### Core Services
1. **Edge Runtime (Cloudflare Workers)**
   - Request routing
   - Rate limiting
   - Authentication middleware
   - Edge caching

2. **Auth Service**
   - JWT authentication
   - User management
   - Session handling
   - Security features

3. **URL Service**
   - URL shortening logic
   - Redirect handling
   - Custom domain support
   - Cache management

4. **Analytics Service**
   - Click tracking
   - Real-time analytics
   - Report generation
   - Data aggregation

## Technology Stack

### Frontend
- **Framework:** Next.js 14+
- **UI Library:** React 19
- **Styling:** Tailwind CSS
- **State Management:** React Query
- **Authentication:** JWT

### Backend
- **Runtime:** Cloudflare Workers
- **Language:** TypeScript 5+
- **Framework:** Hono
- **Authentication:** JWT

### Databases
- **Primary DB:** Cloudflare D1
- **Cache:** Cloudflare KV
- **Analytics:** Cloudflare Analytics

### Infrastructure
- **Edge Network:** Cloudflare
- **Frontend Hosting:** Vercel
- **CI/CD:** GitHub Actions
- **Monitoring:** Cloudflare Dashboard

## Development Setup

### Prerequisites
```bash
# Required software versions
Node.js >= 20.0.0
pnpm >= 8.0.0
Wrangler CLI >= 3.0.0
```

### Local Development
1. **Clone the Repository**
   ```bash
   git clone https://github.com/gokh4nozturk/chop-url.git
   cd chop-url
   ```

2. **Install Dependencies**
   ```bash
   pnpm install
   ```

3. **Environment Setup**
   ```bash
   # Copy environment files
   cp .env.example .env
   
   # Configure environment variables
   CLOUDFLARE_ACCOUNT_ID=...
   D1_DATABASE_ID=...
   ```

4. **Start Development Services**
   ```bash
   # Start backend
   pnpm dev:backend

   # Start frontend
   pnpm dev:frontend
   ```

### Project Structure
```
chop-url/
├── packages/
│   ├── backend/           # Cloudflare Workers
│   ├── chop-url-fe/      # Next.js frontend
│   └── chop-url-lib/     # Shared library
├── docs/                 # Documentation
└── scripts/             # Utility scripts
```

## API Documentation

### Base URL
- Development: `http://localhost:8787`
- Production: `https://api.chop-url.com`

### Authentication
```typescript
// JWT Authentication
Authorization: Bearer <token>

// API Key Authentication
X-API-Key: <api_key>
```

### Rate Limiting
- Anonymous: 60 requests/minute
- Authenticated: 1000 requests/minute
- Enterprise: Custom limits

## Deployment

### Production Requirements
- Cloudflare Workers account
- Cloudflare D1 database
- Cloudflare KV namespace
- Vercel account

### Deployment Process
1. **Build Application**
   ```bash
   pnpm build
   ```

2. **Deploy Backend**
   ```bash
   pnpm deploy:backend
   ```

3. **Deploy Frontend**
   ```bash
   pnpm deploy:frontend
   ```

## Security Considerations

### Authentication
- JWT with short expiration
- Refresh token rotation
- 2FA support
- Session management

### Data Protection
- Data encryption at rest
- HTTPS only
- CORS configuration
- Input validation

### Monitoring
- Error tracking
- Performance monitoring
- Security alerts
- Audit logging

## Performance Optimization

### Caching Strategy
- Cloudflare KV for URL redirects
- Cloudflare Cache for static assets
- Edge caching
- D1 query optimization

### Database Optimization
- D1 indexing strategy
- Query optimization
- Connection pooling
- Edge data access

## Testing

### Test Types
- Unit tests
- Integration tests
- E2E tests
- Load tests

### Running Tests
```bash
# Unit tests
pnpm test

# Integration tests
pnpm test:integration

# E2E tests
pnpm test:e2e
```

## Contribution Guidelines

### Code Style
- ESLint configuration
- Prettier formatting
- TypeScript strict mode
- Conventional commits

### Pull Request Process
1. Fork repository
2. Create feature branch
3. Submit pull request
4. Code review
5. Merge after approval

## Resources
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Hono Documentation](https://hono.dev)
- [Vercel Documentation](https://vercel.com/docs) 