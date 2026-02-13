# XML (extensible markup language)

- It is case sensitive.
- It's allow only one parent root.
- Every atrribute value is inside the double quote( id = "1").
- Can create own tag not predefine.
- Every tage is Paired tag. (<name></name)

## XML Type
1. Structure (DTD - Document Type Definition)
2. Content (XSD - XML Schema Definition)

```
Structure - <name>, <physics> <sub>
Content 'priti', 98, PCMC
```

---
# Syndication
Sharing the same content, data, or service from one source to many platforms or consumers automatically. Instead of creating or maintaining the same thing again and again, one source publishes it and others consume it.

1
```
🔹 Real-Life (Non-Technical) Example:

📰 News Syndication: A big news agency like Reuters writes one news article. That same article appears on:
- NDTV
- Times of India
- Hindustan Times

➡️ The news is written once but published everywhere. This is content syndication.
```
2
```
🔹 API / Backend Example: Product Data Syndication

You have one backend API: GET(/api/products) 

This API is used by:
- Website (React App)
- Mobile App
- Partner apps
- Admin dashboard

All platforms get the same data from one source.
```

## How to create Syndication: 
To create syndication, you need 3 things:

1. One Central Source (where data/content lives)
2. A Distribution Mechanism (API, Feed, Webhook, Queue)
3. Multiple Consumers (apps, websites, services)
```
ONE SOURCE  →  MANY CONSUMERS
```
### Menthod of Sundication
1. Social Media Syndication: Facebook, Twitter, Instagram
2. API-Based Syndication: Web apps, Mobile apps, Partner platforms
3. RSS Feed Syndication (Content / Blogs) : Blog, News website
4. Webhook-Based Syndication (Real-Time): Used when instant updates are required.
5. Message Queue / Event Stream (Large Systems): Apache Kafka, RabbitMQ

### Which method to use
| Use Case          | Best Method     |
| ----------------- | --------------- |
| Web + Mobile Apps | API Syndication |
| Blogs / Articles  | RSS             |
| Real-Time Events  | Webhooks        |
| Microservices     | Kafka / Queue   |
| Social Media      | Auto-posting    |












