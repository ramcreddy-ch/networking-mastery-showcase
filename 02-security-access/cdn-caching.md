# Content Delivery Networks (CDN): Speed at Scale

If your users are in Japan and your server is in Virginia, you need a CDN.

## 1. How it Works (Edge Caching)

1. User requests `image.png`.
2. DNS routes user to nearest **Edge Location** (e.g., Tokyo).
3. If Edge has file (Cache Hit) -> Returns it instantly.
4. If missing (Cache Miss) -> Edge fetches from **Origin** (Virginia), caches it, and returns it.

## 2. Invalidation

The hardest problem in caching.

- **TTL Expiry**: Wait for it to expire naturally.
- **Purge/Invalidate**: Force delete from all edge locations. Expensive and can sometimes take minutes.
- **Versioning**: Best practice. Rename file `style.v2.css`. Bypasses cache entirely.

## 3. Security

CDNs act as a massive shield.

- **DDoS Protection**: They absorb the volumetric attack at the edge.
- **SSL Termination**: Handshake happens at the edge, offloading CPU from your origin server.

## 4. Geo-Blocking

Restricting content based on user location (e.g., GDPR compliance or licensing rights) is often enforced at the CDN level.

## 5. Major Players

- Cloudflare
- AWS CloudFront
- Akamai
- Fastly
