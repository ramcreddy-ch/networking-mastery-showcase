# CDN & Caching: Global Performance at Scale

> Speed is a feature. CDNs make your application feel instant worldwide.

## Table of Contents

1. [How CDNs Work](#how-cdns-work)
2. [Caching Strategies](#caching-strategies)
3. [Cache Invalidation](#cache-invalidation)
4. [CDN Security (DDoS, WAF)](#cdn-security-ddos-waf)
5. [SSL/TLS Termination](#ssltls-termination)
6. [Edge Computing](#edge-computing)
7. [Major CDN Providers](#major-cdn-providers)

---

## How CDNs Work

**Content Delivery Network**: Distributed servers (PoPs - Points of Presence) that cache content closer to users.

```mermaid
graph TD
    User_NY[New York User] -->|1. DNS Query| DNS[CDN DNS]
    DNS -->|2. Nearest Edge| Edge_NY[NYC Edge Server]
    Edge_NY -->|3. Cache Miss| Origin[Origin Server Virginia]
    Origin -->|4. Content| Edge_NY
    Edge_NY -->|5. Cached Response| User_NY
    
    User_Tokyo[Tokyo User] --> DNS
    DNS --> Edge_Tokyo[Tokyo Edge Server]
    Edge_Tokyo -.->|Cache Hit| User_Tokyo
```

### The Workflow

1. **User requests**: `https://example.com/image.jpg`
2. **DNS resolves**: to nearest CDN edge (anycast or GeoDNS)
3. **Edge checks cache**:
   - **Cache Hit**: Returns immediately (fast)
   - **Cache Miss**: Fetches from origin, caches, returns

---

## Caching Strategies

### Cache-Control Headers

```http
# Public: can be cached by anyone (CDN, browser)
Cache-Control: public, max-age=31536000

# Private: only browser can cache (not CDN)
Cache-Control: private, max-age=3600

# No-cache: must revalidate with origin
Cache-Control: no-cache

# No-store: never cache
Cache-Control: no-store
```

### CDN Behavior Examples

#### Static Assets (Images, CSS, JS)

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

#### API Responses

```http
# API Gateway response
Cache-Control: private, max-age=60
Vary: Authorization  # Different cache per user
```

### Cache Key Customization

**Default**: Full URL + query params

**Custom** (Cloudflare):

```javascript
// Ignore specific query params
addEventListener('fetch', event => {
  const url = new URL(event.request.url);
  url.searchParams.delete('utm_source');  // Ignore marketing params
  const cacheKey = url.toString();
  
  event.respondWith(
    caches.open('v1').then(cache => {
      return cache.match(cacheKey) || fetch(event.request);
    })
  );
});
```

---

## Cache Invalidation

> "There are only two hard things in Computer Science: cache invalidation and naming things." – Phil Karlton

### Methods

#### 1. TTL Expiry (Wait it Out)

```
File cached with max-age=3600
Wait 1 hour → Cache expires naturally
```

**Pros**: Simple  
**Cons**: Slow, can't force update

#### 2. Purge/Invalidate (Force Delete)

```bash
# Cloudflare API
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -H "Authorization: Bearer {api_token}" \
  -H "Content-Type: application/json" \
  --data '{"files":["https://example.com/image.jpg"]}'

# AWS CloudFront
aws cloudfront create-invalidation \
  --distribution-id E1234ABCDEF \
  --paths "/images/*"
```

**Pros**: Immediate  
**Cons**: Costly, can take 5-15 minutes to propagate

#### 3. Versioning (Best Practice)

```html
<!-- Old -->
<link rel="stylesheet" href="/style.css">

<!-- New (with hash/version) -->
<link rel="stylesheet" href="/style.abc123.css">
```

**Pros**: Instant, no purge needed  
**Cons**: Requires build process

---

## CDN Security (DDoS, WAF)

### DDoS Mitigation

CDN absorbs attack at the edge.

```
Normal: 1,000 req/sec
Attack: 1,000,000 req/sec → CDN edge servers absorb
Origin: Still sees 1,000 req/sec (protected)
```

### Rate Limiting

```javascript
// Cloudflare Workers
addEventListener('fetch', event => {
  const ip = event.request.headers.get('CF-Connecting-IP');
  
  // Limit to 100 req/min per IP
  if (isRateLimited(ip)) {
    return new Response('Too Many Requests', { status: 429 });
  }
  
  event.respondWith(fetch(event.request));
});
```

### Bot Detection

- **Challenge (CAPTCHA)**: Verify human
- **Managed Challenge**: Invisible check
- **Block**: Known bad bots

---

## SSL/TLS Termination

CDN handles encryption, reducing load on origin.

```mermaid
graph LR
    User -->|HTTPS| CDN[CDN Edge]
    CDN -->|HTTP or HTTPS| Origin[Origin Server]
```

### Modes

| Mode | Edge→User | Edge→Origin | Use Case |
|------|-----------|-------------|----------|
| **Off** | HTTP | HTTP | Development only |
| **Flexible** | HTTPS | HTTP | Quick HTTPS (insecure to origin) |
| **Full** | HTTPS | HTTPS (self-signed OK) | Production |
| **Full (Strict)** | HTTPS | HTTPS (valid cert) | Maximum security |

### Certificate Options

1. **Shared (CDN Certificate)**: Free, `example.com` uses Cloudflare cert
2. **Custom**: Upload your own cert
3. **Dedicated**: CDN provision cert for you

---

## Edge Computing

Run code **at the CDN edge** (near users).

### Cloudflare Workers

```javascript
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  
  // A/B test at the edge
  const variant = Math.random() < 0.5 ? 'A' : 'B';
  const response = await fetch(request);
  
  return new Response(response.body, {
    headers: {
      ...response.headers,
      'X-Variant': variant
    }
  });
}
```

### Lambda@Edge (AWS CloudFront)

```python
def lambda_handler(event, context):
    request = event['Records'][0]['cf']['request']
    
    # Add security header at edge
    request['headers']['strict-transport-security'] = [{
       ' key': 'Strict-Transport-Security',
        'value': 'max-age=31536000'
    }]
    
    return request
```

### Use Cases

- **Geolocation redirect**: Send EU users to /eu landing page
- **Image resizing**: On-the-fly thumbnail generation
- **Auth at edge**: Verify JWT before hitting origin
- **A/B testing**: Route to different backends

---

## Geo-Blocking & Compliance

### IP Geolocation

```javascript
// Cloudflare Workers
addEventListener('fetch', event => {
  const country = event.request.headers.get('CF-IPCountry');
  
  // Block specific countries
  if (['CN', 'RU'].includes(country)) {
    return new Response('Not available in your region', { status: 451 });
  }
  
  event.respondWith(fetch(event.request));
});
```

### GDPR Compliance

- **Cookie consent**: Inject banner at edge
- **Data residency**: Use regional CDN PoPs only

---

## Performance Optimization

### Compression

```nginx
# Origin server (Nginx)
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;
```

CDN auto-compresses if not already compressed.

### Image Optimization

**Cloudflare Polish**:

- WebP conversion
- Lossy/lossless compression
- Lazy loading

```html
<!-- Cloudflare auto converts to WebP if supported -->
<img src="/image.jpg" loading="lazy">
```

### HTTP/2 & HTTP/3

Enable at CDN to get:

- **Multiplexing**: Multiple files over one connection
- **Header Compression**: Smaller overhead
- **Server Push**: Proactive delivery

---

## Major CDN Providers

| Provider | Global PoPs | Strengths |
|----------|-------------|-----------|
| **Cloudflare** | 300+ | DDoS protection, Workers, free tier |
| **AWS CloudFront** | 400+ | AWS integration, Lambda@Edge |
| **Fastly** | 70+ | Real-time purge, VCL customization |
| **Akamai** | 4,000+ | Enterprise scale, streaming |
| **Azure CDN** | 100+ | Azure integration, Verizon/Akamai backend |
| **Google Cloud CDN** | 140+ | GCP integration, HTTP/3 support |

---

## Monitoring & Analytics

```bash
# Cloudflare Analytics API
curl -X GET "https://api.cloudflare.com/client/v4/zones/{zone_id}/analytics/dashboard" \
  -H "Authorization: Bearer {api_token}"

# Metrics:
# - Requests (total, cached, uncached)
# - Bandwidth saved
# - Cache hit ratio
# - Status codes
```

### Key Metrics

- **Cache Hit Ratio**: % of requests served from cache (target: >90%)
- **Time to First Byte (TTFB)**: Edge response time (target: <100ms)
- **Bandwidth Savings**: % of traffic offloaded from origin

---

## Troubleshooting

### Issue: Low Cache Hit Ratio

```bash
# Check headers
curl -I https://example.com/image.jpg

# Look for:
CF-Cache-Status: HIT | MISS | BYPASS | EXPIRED

# Common causes of MISS:
# - No Cache-Control header
# - Query params differ
# - Cookies prevent caching
```

### Issue: Stale Content After Deploy

```bash
# Option 1: Purge everything (nuclear option)
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  --data '{"purge_everything":true}'

# Option 2: Use versioned assets
# /app.js → /app.v2.js (new file, no purge needed)
```

---

## Best Practices

- ✅ Use **high TTLs** for static assets (1 year)
- ✅ Implement **versioning** for cache busting
- ✅ Enable **compression** (gzip/brotli)
- ✅ Use **HTTP/2** or **HTTP/3**
- ✅ Set proper **Cache-Control** headers
- ✅ Monitor **cache hit ratio** (target >90%)
- ✅ Use **edge computing** for dynamic personalization
- ✅ Enable **DDoS protection** and **WAF**

---

## Summary

You've mastered:

- ✅ CDN architecture and edge caching
- ✅ Cache strategies and invalidation methods
- ✅ Security (DDoS, WAF, rate limiting)
- ✅ SSL/TLS termination at the edge
- ✅ Edge computing (Workers, Lambda@Edge)
- ✅ Performance optimization and monitoring

**Next**: [Back to Security Overview](./README.md) | [Firewalls](./firewalls.md)
