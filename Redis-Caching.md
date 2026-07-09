# ⚡ Redis Caching

ReadyBuy uses **Redis** as an in-memory data store to improve application performance by reducing database queries and decreasing API response times.

Instead of querying MongoDB for every request, frequently accessed data is temporarily stored in Redis, allowing the application to serve requests significantly faster.

---

# 🎯 Goals

The Redis integration is designed to provide:

- Faster API responses
- Reduced MongoDB load
- Improved scalability
- Lower server latency
- Better user experience
- Efficient cache management

---

# Why Redis?

Without caching, every request reaches MongoDB.

```
Client

↓

Backend

↓

MongoDB

↓

Response
```

As traffic increases, the database becomes the bottleneck.

With Redis:

```
Client

↓

Backend

↓

Redis

↓

Cache Hit

↓

Response
```

MongoDB is only queried when necessary.

---

# Redis Architecture

```
                Client

                  │

                  ▼

             Express API

                  │

          ┌───────┴────────┐

          ▼                ▼

      Redis Cache      MongoDB

          │

     Cached Response
```

Redis acts as the first layer before the database.

---

# Cache Workflow

## Cache Hit

```
Client

↓

Request Product

↓

Redis

↓

Product Found

↓

Return Response
```

No database query is required.

---

## Cache Miss

```
Client

↓

Redis

↓

Not Found

↓

MongoDB

↓

Store in Redis

↓

Return Response
```

Future requests are served directly from Redis.

---

# Cached Resources

ReadyBuy caches frequently requested data.

Examples include:

- Products
- Categories
- Homepage Products
- Featured Products
- Dashboard Statistics

Future caching may include:

- User Preferences
- Product Recommendations
- Search Results

---

# Product Cache

Example workflow

```
GET /products

↓

Redis

↓

Cache Hit

↓

Return Products
```

If missing

```
MongoDB

↓

Store Products

↓

Redis

↓

Return Products
```

---

# Category Cache

Frequently accessed categories are cached.

```
Client

↓

GET /categories

↓

Redis

↓

Response
```

This reduces repeated database queries during navigation.

---

# Dashboard Cache

Dashboard analytics are expensive to calculate.

Workflow

```
Admin Dashboard

↓

Redis

↓

Statistics

↓

Response
```

If not cached

```
MongoDB Aggregation

↓

Redis

↓

Dashboard
```

Caching significantly improves dashboard loading times.

---

# Cache Keys

Typical cache keys

```
products

products:featured

products:category:electronics

categories

dashboard:stats

dashboard:revenue
```

Using descriptive keys makes cache management simpler.

---

# Cache Expiration

Cached data should expire automatically.

Example

```
Products

↓

Store Cache

↓

Expire After

30 Minutes
```

Expiration ensures stale data is eventually refreshed.

---

# Cache Invalidation

Whenever data changes, related cache entries should be removed.

Example

```
Admin Updates Product

↓

Delete Product Cache

↓

Next Request

↓

MongoDB

↓

Store Updated Cache
```

This guarantees customers receive fresh information.

---

# Product Update Workflow

```
Update Product

↓

Save MongoDB

↓

Delete Redis Cache

↓

Future Request

↓

Generate New Cache
```

---

# Category Update Workflow

```
Update Category

↓

Delete Category Cache

↓

Delete Product Cache

↓

Future Requests

↓

New Cache Created
```

Related caches are invalidated together to maintain consistency.

---

# Dashboard Cache Workflow

```
New Order

↓

Revenue Changes

↓

Delete Dashboard Cache

↓

Next Dashboard Request

↓

Recalculate Statistics

↓

Store Cache
```

This ensures dashboard metrics remain accurate.

---

# Cache Strategy

ReadyBuy follows a **Cache-Aside Pattern**.

```
Client

↓

Redis

↓

Hit?

↓

Yes

↓

Return Cache
```

If no

```
MongoDB

↓

Store Cache

↓

Return Data
```

The application explicitly manages cache creation and invalidation.

---

# Cache Benefits

Caching provides:

- Faster responses
- Lower database usage
- Reduced server load
- Better scalability
- Improved user experience

---

# Redis Data Flow

```
Client

↓

Backend

↓

Redis

↓

Cache Hit

↓

JSON Response
```

If Redis misses

```
Backend

↓

MongoDB

↓

Redis

↓

Client
```

---

# Error Handling

If Redis becomes unavailable:

```
Redis Error

↓

Fallback

↓

MongoDB

↓

Return Response
```

The application continues functioning even without Redis.

Redis improves performance but is not a single point of failure.

---

# Monitoring

Important Redis metrics include:

- Memory Usage
- Hit Rate
- Miss Rate
- Connected Clients
- Evictions
- Response Time

Monitoring helps identify inefficient caching strategies.

---

# Best Practices

ReadyBuy follows several caching best practices.

- Cache read-heavy resources
- Use meaningful cache keys
- Set expiration times
- Invalidate cache after updates
- Avoid caching highly dynamic data
- Keep cache values lightweight

---

# Future Improvements

Planned enhancements include:

- Distributed Redis Cluster
- Redis Sentinel
- Cache Warming
- Search Result Caching
- Session Storage
- Rate Limiting with Redis
- Queue Support

---

# Benefits

Redis integration provides:

- High-speed data access
- Reduced database traffic
- Improved scalability
- Better dashboard performance
- Faster product browsing
- Production-ready caching strategy

---

# 📚 Related Documentation

Continue with:

- RabbitMQ Integration
- Cloudinary Integration
- Performance Optimization
- Security
- Database Design