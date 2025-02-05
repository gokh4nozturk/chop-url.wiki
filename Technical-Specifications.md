# Technical Specifications

## System Architecture

### Overview
Chop URL is built using a modern microservices architecture, designed for scalability and maintainability.

```mermaid
graph TD
    A[Client Applications] --> B[API Gateway]
    B --> C[Auth Service]
    B --> D[URL Service]
    B --> E[Analytics Service]
    D --> F[(URL Database)]
    C --> G[(User Database)]
    E --> H[(Analytics Database)]
    D --> I[Redis Cache]
```

### Core Services
1. **API Gateway**
   - Next.js App Router
   - Rate limiting
   - Request routing
   - Authentication middleware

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
- **Authentication:** NextAuth.js

### Backend
- **Runtime:** Node.js 20+
- **Language:** TypeScript 5+
- **API:** tRPC
- **Authentication:** JWT, OAuth2

### Databases
- **Primary DB:** PostgreSQL 15+
- **Cache:** Redis 7+
- **Analytics:** ClickHouse

### Infrastructure
- **Hosting:** Vercel
- **CI/CD:** GitHub Actions
- **Monitoring:** Grafana
- **Logging:** Winston

## Development Setup

### Prerequisites
```bash
# Required software versions
Node.js >= 20.0.0
pnpm >= 8.0.0
PostgreSQL >= 15.0
Redis >= 7.0
Docker >= 24.0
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
   DATABASE_URL=postgresql://...
   REDIS_URL=redis://...
   ```

4. **Start Development Services**
   ```bash
   # Start databases
   docker-compose up -d

   # Start development server
   pnpm dev
   ```

### Project Structure
```
chop-url/
├── packages/
│   ├── backend/           # Backend services
│   ├── chop-url-fe/      # Frontend application
│   └── chop-url-lib/     # Shared libraries
├── docker/               # Docker configurations
├── docs/                 # Documentation
└── scripts/             # Utility scripts
```

## API Documentation

### Base URL
- Development: `http://localhost:3000/api`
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
- Node.js runtime
- PostgreSQL database
- Redis instance
- SSL certificate
- Domain configuration

### Deployment Process
1. **Build Application**
   ```bash
   pnpm build
   ```

2. **Database Migration**
   ```bash
   pnpm db:migrate
   ```

3. **Deploy to Vercel**
   ```bash
   vercel --prod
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
- Redis for URL redirects
- CDN for static assets
- API response caching
- Database query caching

### Database Optimization
- Indexing strategy
- Query optimization
- Connection pooling
- Sharding preparation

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
- [Next.js Documentation](https://nextjs.org/docs)
- [tRPC Documentation](https://trpc.io)
- [Vercel Documentation](https://vercel.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/) 