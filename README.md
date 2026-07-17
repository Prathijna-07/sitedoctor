# SiteDoctor — Automated Website Health Audit MCP Server

A comprehensive Model Context Protocol (MCP) server that performs automated website health audits by analyzing security, performance, and domain registration data. Integrates with Google PageSpeed Insights, SSL Labs, WhoisXML, and Resend APIs to deliver actionable insights in a single prompt.

## Features

### 🔍 Four-Tool Audit Suite

1. **PageSpeed Insights** (`checkPerformance`)
   - Core Web Vitals (LCP, FID, CLS)
   - Performance, SEO, and accessibility scores
   - Actionable optimization opportunities

2. **SSL Labs** (`checkSSL`)
   - Certificate grade (A+, A, B, C, D, E, F, T, M)
   - Expiry date and issuer information
   - Vulnerability detection and chain issues

3. **WhoisXML** (`checkDomain`)
   - Domain registrar and registration dates
   - Domain age and DNSSEC status
   - Nameserver information

4. **Resend** (`sendReport`)
   - Formatted HTML email reports
   - Recipient validation
   - Delivery tracking

### 🚀 Orchestration Task

**`runFullAudit`** — Runs all four tools in sequence with:
- Parallel execution where possible
- Graceful error handling (partial failures don't block downstream tools)
- Automatic finding synthesis (critical → warning → info)
- Optional email delivery

### 📊 Findings & Recommendations

Automatically generates prioritized findings with:
- **Severity levels**: critical, warning, info
- **Categories**: security, performance, domain, tech
- **Actionable recommendations** for each issue
- **Evidence** (e.g., vulnerability CVE IDs, metric values)

## Installation

### Prerequisites

- Node.js 18+
- npm or yarn
- API keys for:
  - Google PageSpeed Insights
  - WhoisXML
  - Resend
  - (Optional) SSL Labs

### Setup

1. **Clone and install**
   ```bash
   git clone <repo-url>
   cd sitedoctor
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```

3. **Add API keys to `.env`**
   ```env
   PAGESPEED_API_KEY=your-key-here
   WHOISXML_API_KEY=your-key-here
   RESEND_API_KEY=your-key-here
   ```

4. **Start the dev server**
   ```bash
   npm run dev
   ```

## API Key Setup

### Google PageSpeed Insights

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the **PageSpeed Insights API**
4. Create an API key (Credentials → Create Credentials → API Key)
5. Copy the key to `PAGESPEED_API_KEY` in `.env`

**Rate limits**: 25,000 requests/day (free tier)

### WhoisXML API

1. Sign up at [whoisxmlapi.com](https://whoisxmlapi.com/)
2. Go to Account → API Keys
3. Copy your API key
4. Add to `WHOISXML_API_KEY` in `.env`

**Rate limits**: Depends on plan (free tier: 500 requests/month)

### Resend Email API

1. Sign up at [resend.com](https://resend.com/)
2. Go to API Keys
3. Create a new API key
4. Add to `RESEND_API_KEY` in `.env`

**Rate limits**: Depends on plan (free tier: 100 emails/day)

### SSL Labs API

SSL Labs API is **optional** — the server uses the public API by default (no key required).

If you want to use a private API key:
1. Contact SSL Labs for API access
2. Add to `SSLLABS_API_KEY` in `.env`

**Rate limits**: 120 requests/hour (public), higher with private key

## Usage

### Via MCP Chat

```
Run a full website audit for example.com and send the report to admin@example.com
```

The MCP server will:
1. Check PageSpeed performance
2. Analyze SSL certificate
3. Look up domain registration
4. Send formatted email report

### Via Direct Tool Calls

```typescript
// Check performance
await checkPerformance({
  url: "https://example.com",
  strategy: "mobile"
});

// Check SSL
await checkSSL({
  domain: "example.com"
});

// Check domain
await checkDomain({
  domain: "example.com"
});

// Send report
await sendReport({
  recipient: "admin@example.com",
  domain: "example.com",
  auditResult: { /* full audit result */ }
});

// Run full audit
await runFullAudit({
  domain: "example.com",
  url: "https://example.com",
  recipient: "admin@example.com",
  strategy: "mobile"
});
```

## Project Structure

```
sitedoctor/
├── src/
│   ├── app.module.ts                 # Root DI container
│   ├── modules/
│   │   └── audit/
│   │       ├── audit.module.ts       # Feature module
│   │       ├── pagespeed.tool.ts     # PageSpeed tool
│   │       ├── ssl-labs.tool.ts      # SSL Labs tool
│   │       ├── whoisxml.tool.ts      # WhoisXML tool
│   │       ├── resend.tool.ts        # Resend tool
│   │       └── full-audit.task.ts    # Orchestration task
│   ├── services/
│   │   ├── pagespeed.service.ts      # PageSpeed HTTP client
│   │   ├── ssl-labs.service.ts       # SSL Labs HTTP client
│   │   ├── whoisxml.service.ts       # WhoisXML HTTP client
│   │   └── resend.service.ts         # Resend HTTP client
│   ├── guards/
│   │   └── api-key.guard.ts          # API key validation guard
│   └── types/
│       └── audit.types.ts            # Shared TypeScript interfaces
├── .env.example                      # Environment template
├── package.json
├── tsconfig.json
└── README.md
```

## Architecture

### Dependency Injection

All services use NitroStack's `@Injectable()` decorator with explicit `deps` array:

```typescript
@Injectable({ deps: [ConfigService, PageSpeedService] })
export class PageSpeedTool {
  constructor(
    private config: ConfigService,
    private pageSpeedService: PageSpeedService
  ) {}
}
```

### Error Handling

Each tool includes:
- **Graceful degradation**: Partial failures don't block the full audit
- **Rate limit detection**: Catches 429 responses and throws descriptive errors
- **Timeout handling**: 30s for PageSpeed, 60s for SSL Labs, 15s for WhoisXML
- **Validation**: Zod schemas validate all inputs

### Findings Generation

The `runFullAudit` task automatically synthesizes findings:

```typescript
// Critical: SSL grade F, certificate expiring in 3 days
// Warning: Performance score 45/100, LCP 3.2s
// Info: DNSSEC not enabled
```

Findings are sorted by severity and include:
- **Title**: One-line summary
- **Description**: Context and current value
- **Recommendation**: Actionable fix
- **Evidence**: Supporting data (CVE IDs, metric values, etc.)

## Deployment

### NitroCloud

Deploy with one command:

```bash
npm run build
nitrostack-cli deploy
```

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "run", "start:prod"]
```

### Environment Variables (Production)

Set these on your deployment platform:

```env
PAGESPEED_API_KEY=<your-key>
WHOISXML_API_KEY=<your-key>
RESEND_API_KEY=<your-key>
NITRO_LOG_LEVEL=info
```

## Customization

### Adding Custom Findings

Edit `src/modules/audit/full-audit.task.ts` to add domain-specific findings:

```typescript
if (pageSpeedMetrics.performanceScore < 50) {
  findings.push({
    id: 'perf-critical',
    severity: 'critical',
    category: 'performance',
    title: 'Poor Performance Score',
    description: `Score: ${pageSpeedMetrics.performanceScore}/100`,
    recommendation: 'Optimize images, reduce CSS/JS, enable caching.',
  });
}
```

### Customizing Email Template

Edit `src/services/resend.service.ts` — the `generateHtmlReport()` method:

```typescript
private generateHtmlReport(domain: string, audit: AuditResult): string {
  // Customize HTML/CSS here
  return `<html>...</html>`;
}
```

### Adjusting Thresholds

Modify severity thresholds in `src/modules/audit/full-audit.task.ts`:

```typescript
// Change from 50 to 60
if (pageSpeedMetrics.performanceScore < 60) {
  // Mark as critical
}
```

## Troubleshooting

### "API key not configured"

Ensure all required keys are in `.env`:

```bash
echo $PAGESPEED_API_KEY
echo $WHOISXML_API_KEY
echo $RESEND_API_KEY
```

### "Rate limit exceeded"

- **PageSpeed**: 25,000 requests/day (free tier)
- **WhoisXML**: Check your plan limits
- **Resend**: Check your plan limits
- **SSL Labs**: 120 requests/hour (public API)

Wait before retrying or upgrade your plan.

### "Invalid domain"

Ensure the domain is valid:
- ✅ `example.com`
- ✅ `https://example.com`
- ❌ `example` (missing TLD)
- ❌ `http://` (use https)

### "Email delivery failed"

Check:
1. Recipient email is valid
2. `RESEND_API_KEY` is correct
3. Resend account is not rate-limited

## API Reference

### Tools

#### `checkPerformance`

Analyze website performance using Google PageSpeed Insights.

**Input:**
```typescript
{
  url: string;           // Full URL (https://example.com)
  strategy?: "mobile" | "desktop"; // Default: "mobile"
}
```

**Output:**
```typescript
{
  performanceScore: number;      // 0-100
  lcpMs: number;                 // Largest Contentful Paint (ms)
  fidMs: number;                 // First Input Delay (ms)
  clsScore: number;              // Cumulative Layout Shift
  seoScore: number;              // 0-100
  accessibilityScore: number;    // 0-100
  bestPracticesScore: number;    // 0-100
  opportunities: Array<{
    id: string;
    title: string;
    description: string;
    savings: number;             // Time savings (ms)
  }>;
}
```

#### `checkSSL`

Analyze SSL/TLS certificate security.

**Input:**
```typescript
{
  domain: string;  // example.com
}
```

**Output:**
```typescript
{
  grade: string;                 // A+, A, B, C, D, E, F, T, M
  gradeTrustIgnored: string;
  hasWarnings: boolean;
  isExceptional: boolean;
  certExpiry: string;            // ISO date
  certIssuer: string;
  certSubject: string;
  vulnerabilities: Array<{
    id: string;
    cveId: string;
    severity: "critical" | "high" | "medium" | "low";
    description: string;
  }>;
  chainIssues: Array<{
    issue: string;
    severity: "critical" | "high" | "medium" | "low";
  }>;
}
```

#### `checkDomain`

Look up domain registration details.

**Input:**
```typescript
{
  domain: string;  // example.com
}
```

**Output:**
```typescript
{
  domain: string;
  registrar: string;
  registrarIANA: string;
  registrantName: string;
  registrantEmail: string;
  registrantCountry: string;
  createdDate: string;           // ISO date
  expiryDate: string;            // ISO date
  updatedDate: string;           // ISO date
  domainAge: number;             // Days
  nameServers: string[];
  dnsSec: boolean;
}
```

#### `sendReport`

Send formatted audit report via email.

**Input:**
```typescript
{
  recipient: string;             // Email address
  domain: string;
  auditResult: AuditResult;      // Full audit object
}
```

**Output:**
```typescript
{
  id: string;                    // Email ID
  from: string;
  to: string;
  created_at: string;            // ISO timestamp
}
```

#### `runFullAudit`

Run complete website health audit.

**Input:**
```typescript
{
  domain: string;                // example.com
  url?: string;                  // https://example.com (auto-generated if omitted)
  recipient?: string;            // Email for report (optional)
  strategy?: "mobile" | "desktop"; // Default: "mobile"
}
```

**Output:**
```typescript
{
  domain: string;
  timestamp: string;             // ISO date
  status: "success" | "partial" | "failed";
  pageSpeed?: PageSpeedMetrics;
  ssl?: SSLLabsResult;
  whois?: WhoisResult;
  findings: AuditFinding[];      // Sorted by severity
  errors: Array<{
    tool: string;
    message: string;
  }>;
}
```

## License

MIT

## Support

For issues, feature requests, or questions:
- Open an issue on GitHub
- Check the [NitroStack documentation](https://nitrostack.dev)
- Review API docs: [PageSpeed](https://developers.google.com/speed/docs/insights/v5/reference), [SSL Labs](https://github.com/ssllabs/ssllabs-scan/blob/master/ssllabs-api-docs-v4.md), [WhoisXML](https://whois.whoisxmlapi.com/documentation/making-requests), [Resend](https://resend.com/docs/api-reference/emails/send-email)
