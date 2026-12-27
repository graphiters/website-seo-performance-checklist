# Website SEO & Performance Audit Checklist

A comprehensive website audit checklist covering technical SEO, on-page SEO, local SEO, Core Web Vitals, website performance, accessibility, website security and AI search readiness.

Developed and maintained by [Graphiters](https://graphiters.com/), a website development, custom software development and digital marketing company founded in 2016 in Islamabad, Pakistan, serving businesses internationally.

## Table of Contents

- [Technical SEO](#1-technical-seo)
- [On-Page SEO](#2-on-page-seo)
- [Core Web Vitals](#3-core-web-vitals)
- [Website Performance](#4-website-performance)
- [Mobile Optimization](#5-mobile-optimization)
- [Structured Data](#6-structured-data)
- [Local SEO](#7-local-seo)
- [Website Security](#8-website-security)
- [Accessibility](#9-accessibility)
- [AI Search Readiness](#10-ai-search-readiness)
- [Analytics and Monitoring](#11-analytics-and-monitoring)
- [Recommended Tools](#recommended-tools)
- [About Graphiters](#about-graphiters)

## 1. Technical SEO

Technical SEO establishes the foundation for website crawling, indexing and organic search visibility.

- [ ] Verify website ownership in Google Search Console.
- [ ] Verify website ownership in Bing Webmaster Tools.
- [ ] Create and submit an XML sitemap.
- [ ] Validate robots.txt configuration.
- [ ] Ensure important pages are crawlable and indexable.
- [ ] Implement appropriate canonical URLs.
- [ ] Identify and resolve broken internal links.
- [ ] Identify and resolve redirect chains and loops.
- [ ] Implement permanent 301 redirects where appropriate.
- [ ] Resolve duplicate content issues.
- [ ] Ensure consistent HTTPS and domain configuration.
- [ ] Review HTTP status codes.
- [ ] Identify and resolve orphan pages.
- [ ] Optimize website architecture and URL structure.
- [ ] Validate hreflang implementation for multilingual websites.
- [ ] Review JavaScript rendering and content accessibility.
- [ ] Ensure XML sitemaps contain canonical, indexable URLs.

For professional technical SEO, on-page optimization and organic search strategies, explore [SEO services by Graphiters](https://graphiters.com/seo/).

## 2. On-Page SEO

- [ ] Conduct keyword research based on search intent.
- [ ] Assign a relevant primary keyword to each important page.
- [ ] Write unique and descriptive title tags.
- [ ] Write relevant meta descriptions.
- [ ] Use a clear primary page heading.
- [ ] Maintain a logical heading hierarchy.
- [ ] Create descriptive, user-friendly URLs.
- [ ] Optimize image alternative text.
- [ ] Add relevant contextual internal links.
- [ ] Identify overlapping search intent across pages.
- [ ] Review content accuracy and usefulness.
- [ ] Include relevant supporting topics and terminology.
- [ ] Remove outdated or misleading information.
- [ ] Avoid keyword stuffing and unnecessary content duplication.
- [ ] Optimize content for users rather than search engines alone.

## 3. Core Web Vitals

Core Web Vitals measure important aspects of real-world user experience.

| Metric | Good | Needs Improvement | Poor |
| --- | --- | --- | --- |
| Largest Contentful Paint (LCP) | <= 2.5s | > 2.5s to 4s | > 4s |
| Interaction to Next Paint (INP) | <= 200ms | > 200ms to 500ms | > 500ms |
| Cumulative Layout Shift (CLS) | <= 0.1 | > 0.1 to 0.25 | > 0.25 |

These thresholds are evaluated at the 75th percentile of page visits using field data where available.

### Largest Contentful Paint (LCP)

- [ ] Optimize server response times.
- [ ] Compress and resize large images.
- [ ] Prioritize loading of the main visible content.
- [ ] Avoid lazy loading the LCP image.
- [ ] Reduce render-blocking resources.
- [ ] Optimize critical resource delivery.

### Interaction to Next Paint (INP)

- [ ] Reduce unnecessary JavaScript execution.
- [ ] Break up long main-thread tasks.
- [ ] Optimize event handlers.
- [ ] Reduce excessive third-party scripts.
- [ ] Improve rendering efficiency.

### Cumulative Layout Shift (CLS)

- [ ] Specify image and video dimensions.
- [ ] Reserve space for dynamic content.
- [ ] Optimize web font loading.
- [ ] Avoid inserting unexpected content above existing elements.
- [ ] Prevent unnecessary layout changes during page loading.

Reference: [Google Web Vitals Documentation](https://web.dev/articles/vitals)

## 4. Website Performance

- [ ] Test important pages using Google PageSpeed Insights.
- [ ] Test desktop and mobile performance separately.
- [ ] Optimize images using appropriate formats such as WebP or AVIF.
- [ ] Implement responsive images.
- [ ] Enable lazy loading for suitable below-the-fold images.
- [ ] Minify CSS and JavaScript where appropriate.
- [ ] Remove unused CSS and JavaScript.
- [ ] Enable Brotli or Gzip compression.
- [ ] Configure browser caching.
- [ ] Implement server-side caching where appropriate.
- [ ] Use a CDN when beneficial.
- [ ] Optimize database queries.
- [ ] Reduce unnecessary HTTP requests.
- [ ] Optimize web font delivery.
- [ ] Review third-party scripts and tracking tools.
- [ ] Monitor performance after website updates.

Performance optimization should be considered during website architecture, design and development rather than treated solely as a post-launch activity.

Explore [website design and development services](https://graphiters.com/web-design/) by Graphiters.

## 5. Mobile Optimization

- [ ] Implement responsive website design.
- [ ] Configure the viewport correctly.
- [ ] Ensure content is readable without zooming.
- [ ] Provide appropriately sized touch targets.
- [ ] Prevent horizontal scrolling.
- [ ] Optimize mobile navigation.
- [ ] Test forms on mobile devices.
- [ ] Avoid intrusive interstitials.
- [ ] Ensure important content is available on mobile.
- [ ] Test across different devices and screen sizes.
- [ ] Optimize mobile loading performance.

## 6. Structured Data

Structured data helps search engines understand website content and relationships between entities.

- [ ] Implement relevant Organization structured data.
- [ ] Implement LocalBusiness structured data where applicable.
- [ ] Implement BreadcrumbList structured data where appropriate.
- [ ] Implement Product structured data for eligible product pages.
- [ ] Implement Article structured data for relevant articles.
- [ ] Ensure structured data matches visible page content.
- [ ] Validate structured data syntax.
- [ ] Review eligibility for Google rich results.
- [ ] Avoid misleading or unsupported structured data.
- [ ] Monitor structured data errors in Google Search Console.

Structured data does not guarantee rich results or higher rankings.

References:

- [Schema.org](https://schema.org/)
- [Google Structured Data Documentation](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)

## 7. Local SEO

- [ ] Create and verify eligible Google Business Profiles.
- [ ] Maintain accurate business names, addresses and phone numbers.
- [ ] Select relevant business categories.
- [ ] Maintain accurate business hours.
- [ ] Add relevant business services.
- [ ] Maintain consistent business information across directories.
- [ ] Create useful location-specific landing pages where appropriate.
- [ ] Encourage genuine customer reviews.
- [ ] Respond professionally to customer reviews.
- [ ] Add relevant business photographs.
- [ ] Maintain accurate website and contact links.
- [ ] Monitor local search visibility.

Avoid creating duplicate or misleading business listings.

## 8. Website Security

- [ ] Install and maintain a valid SSL/TLS certificate.
- [ ] Redirect HTTP traffic to HTTPS.
- [ ] Resolve mixed-content issues.
- [ ] Keep website software and dependencies updated.
- [ ] Implement appropriate security headers.
- [ ] Enable multi-factor authentication for administrative accounts.
- [ ] Apply appropriate access controls.
- [ ] Protect forms against automated abuse.
- [ ] Avoid exposing API keys or credentials.
- [ ] Configure regular website backups.
- [ ] Test backup restoration procedures.
- [ ] Monitor security vulnerabilities.
- [ ] Review third-party integrations and dependencies.

Reference: [OWASP](https://owasp.org/)

## 9. Accessibility

Website accessibility improves usability for people with different abilities and browsing requirements.

- [ ] Use semantic HTML elements.
- [ ] Maintain a logical heading structure.
- [ ] Provide meaningful alternative text for informative images.
- [ ] Ensure sufficient text and background contrast.
- [ ] Support keyboard navigation.
- [ ] Provide visible keyboard focus indicators.
- [ ] Associate form inputs with descriptive labels.
- [ ] Provide clear and accessible validation messages.
- [ ] Use descriptive link text.
- [ ] Provide captions or transcripts for relevant media.
- [ ] Respect reduced-motion preferences.
- [ ] Test with assistive technologies.
- [ ] Review applicable WCAG 2.2 AA requirements.

Automated accessibility tests should be supplemented with manual testing.

Reference: [W3C Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG22/)

## 10. AI Search Readiness

AI Search Readiness focuses on making website content accessible, understandable, accurate and useful across traditional and emerging search experiences.

This includes practices commonly associated with Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO).

### Answer Engine Optimization (AEO)

- [ ] Identify common customer questions.
- [ ] Provide clear and direct answers.
- [ ] Organize content using descriptive headings.
- [ ] Include useful summaries where appropriate.
- [ ] Structure complex information using lists and tables.
- [ ] Support factual claims with credible references.
- [ ] Keep important information accessible in HTML.
- [ ] Maintain accurate and up-to-date content.

### Generative Engine Optimization (GEO)

- [ ] Maintain consistent brand and business information.
- [ ] Clearly describe company expertise and services.
- [ ] Publish original research, insights and case studies.
- [ ] Include verifiable business achievements.
- [ ] Provide relevant author and company information.
- [ ] Maintain credible third-party profiles.
- [ ] Support claims with reliable sources.
- [ ] Review crawler access according to business requirements.
- [ ] Monitor brand visibility across relevant search platforms.
- [ ] Avoid fabricated statistics, reviews and credentials.

These practices can support content discoverability and credibility but do not guarantee inclusion, citations or recommendations in AI-generated answers.

## 11. Analytics and Monitoring

- [ ] Configure Google Analytics 4 where appropriate.
- [ ] Configure Google Search Console.
- [ ] Define meaningful business conversion events.
- [ ] Validate form submission tracking.
- [ ] Validate ecommerce tracking where applicable.
- [ ] Monitor organic search impressions and clicks.
- [ ] Monitor indexing and crawling issues.
- [ ] Track Core Web Vitals using available field data.
- [ ] Monitor organic leads and revenue.
- [ ] Compare performance before and after major updates.
- [ ] Configure privacy and consent controls where required.
- [ ] Conduct periodic technical website audits.

## Recommended Tools

| Tool | Purpose |
| --- | --- |
| [Google Search Console](https://search.google.com/search-console/) | Search performance and indexing |
| [Google PageSpeed Insights](https://pagespeed.web.dev/) | Website performance and Core Web Vitals |
| [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/) | Performance, accessibility and SEO auditing |
| [Google Analytics](https://analytics.google.com/) | Website traffic and conversion measurement |
| [Bing Webmaster Tools](https://www.bing.com/webmasters/) | Bing search performance and indexing |
| [Google Rich Results Test](https://search.google.com/test/rich-results) | Google rich result eligibility |
| [Schema Markup Validator](https://validator.schema.org/) | Structured data validation |
| [WAVE](https://wave.webaim.org/) | Accessibility evaluation |
| [GTmetrix](https://gtmetrix.com/) | Website performance analysis |
| [WebPageTest](https://www.webpagetest.org/) | Detailed website performance testing |

## Recommended Audit Workflow

1. Establish baseline website performance.
2. Identify crawling and indexing issues.
3. Review website architecture and technical SEO.
4. Audit on-page content and internal linking.
5. Evaluate Core Web Vitals and mobile performance.
6. Review structured data and local SEO.
7. Evaluate accessibility and security.
8. Assess AI search readiness.
9. Prioritize issues according to business impact.
10. Implement improvements and validate results.
11. Monitor performance and repeat audits periodically.

## Contributing

Suggestions, improvements and corrections are welcome through GitHub Issues and Pull Requests.

Please support technical recommendations with reliable documentation and avoid unsupported ranking claims.

## About Graphiters

Founded in 2016, Graphiters is a website development, custom software development and digital marketing company based in Islamabad, Pakistan, serving businesses across international markets.

Our expertise includes:

- Custom website design and development
- Ecommerce development
- Custom software development
- Mobile app development
- Search Engine Optimization (SEO)
- Local SEO
- Answer Engine Optimization (AEO)
- Generative Engine Optimization (GEO)
- Website performance optimization
- AI integration and business process automation

Official website: [https://graphiters.com/](https://graphiters.com/)

Company profile: [Graphiters on Clutch](https://clutch.co/profile/graphiters)

---

Maintained by Graphiters.

This checklist is intended as a practical educational resource. Recommendations should be evaluated according to individual website requirements, technology and business objectives.
