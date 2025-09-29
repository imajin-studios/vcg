# VCG Website Project - Complete Overview

## Project Summary
**Goal**: Migrate VCG Technology Services Ltd website from WordPress to Next.js/Strapi
**Company**: UK-based MSP with 20+ years experience in IT services
**Location**: Stockport, England (SK6 2SN)
**Current**: WordPress site (vcg.group)
**Target**: Next.js + Strapi + Cloudflare Pages

## Technology Stack ✅

### Frontend
- **Framework**: Next.js 14 with TypeScript
- **UI Library**: NextUI v2 (formerly HeroUI)
- **Styling**: Tailwind CSS 3.4+
- **Animations**: Framer Motion 11+
- **Fonts**: Inter (headings) + JetBrains Mono (body)
- **Deployment**: Cloudflare Pages

### Backend
- **CMS**: Strapi v5 (headless)
- **Database**: PostgreSQL (managed by Railway)
- **Deployment**: Railway (all-in-one)
- **API**: REST/GraphQL

### Infrastructure
- **CDN**: Cloudflare (already in use)
- **Domain**: vcg.group
- **SSL**: Cloudflare managed

## Complete Page Inventory (35+ Pages)

### Main Navigation Pages (10)
1. **Home** - Landing page with services overview
2. **Who We Are** - Company background, mission, values
3. **Careers** - Job openings and career opportunities
4. **Sustainability** - Environmental commitments and practices
5. **Events** - Upcoming and past events
6. **Resources** - Whitepapers, case studies, articles
7. **Your Journey** - Digital transformation guidance hub
8. **Solutions** - Technology solutions overview
9. **Managed Services** - IT management services
10. **Contact** - Contact information and inquiry forms

### Your Journey Subpages (4)
11. **Digital Transformation** - Digital evolution strategies
12. **Business Continuity** - Uninterrupted operations planning
13. **Cost Optimisation** - Cost efficiency approaches
14. **Data Management** - Data handling and security

### Solutions Subpages (4)
15. **Connect** - Networking solutions
16. **Cloud** - Cloud computing services
17. **Voice** - Communication/VoIP services
18. **Secure** - Cybersecurity solutions

### Managed Services Subpages (3)
19. **VCG Care** - Support and maintenance services
20. **Consultancy and Advisory** - Expert consulting
21. **Professional Services** - Specialized IT services

### Additional/Feature Pages (6+)
22. **VCG Connect** - Client portal or specific services
23. **Get a Quote** - Service quotation form
24. **Trusted by** - Client showcase
25. **Featured Case Studies** - British Heart Foundation project
26. **Featured Case Studies** - Poundland project
27. **Zero Cost 20 Day Cyber Trial** - Free trial promotion

### Subdomains (1)
28. **Networks** - networks.vcg.group - Network transformation services

### Likely Hidden/Legal Pages (5+)
29. **Privacy Policy** - Data usage and privacy practices
30. **Terms and Conditions** - Legal terms
31. **Cookie Policy** - Cookie usage information
32. **Sitemap** - vcg.group/sitemap/
33. **404 Error Page** - Custom error page
34. **Blog/News** - Articles and industry updates (if exists)
35. **FAQs** - Frequently asked questions (if exists)

## Strapi Component Architecture

### Core Section Components (20+)

1. **Hero Section** - Prominent banners with CTAs
2. **Service Grid** - Service cards with icons and descriptions
3. **Case Study Showcase** - Client success stories and testimonials
4. **Client Logos** - Trust indicators and partner logos
5. **Contact Forms** - Inquiry and quote request forms
6. **Team Grid** - Staff profiles and expertise areas
7. **News Feed** - Blog posts and industry articles
8. **CTA Section** - Call-to-action blocks and promotions
9. **Resource Library** - Downloadable content and whitepapers
10. **Event Calendar** - Company events and webinars
11. **FAQ Accordion** - Frequently asked questions
12. **Service Detail** - In-depth service descriptions
13. **About Section** - Company information and values
14. **Sustainability Showcase** - Environmental initiatives
15. **Careers Section** - Job listings and company culture
16. **Interactive Calculators** - ROI and cost optimization tools
17. **Live Chat Integration** - Customer support widget
18. **Interactive Demos** - Product and service demonstrations
19. **Trust Badges** - Certifications and security indicators
20. **Performance Metrics** - Uptime and success statistics

### Strapi Content Types
1. **Page** - Dynamic zone with all components
2. **Service** - Individual service details
3. **Case Study** - Client success stories
4. **Team Member** - Staff profiles
5. **Blog Post** - Articles and news
6. **Event** - Company events
7. **Resource** - Downloadable content
8. **FAQ** - Frequently asked questions
9. **Client** - Client information
10. **Testimonial** - Client feedback

## VCG Brand Theme

### Typography
- **Headings**: Inter (modern, clean, professional)
- **Body Text**: JetBrains Mono (tech-focused, readable)
- **Implementation**: @next/font for optimization

### Color Palette
```css
/* Primary Blues (Trust & Technology) */
--vcg-primary-50: #eff6ff
--vcg-primary-100: #dbeafe
--vcg-primary-200: #bfdbfe
--vcg-primary-300: #93c5fd
--vcg-primary-400: #60a5fa
--vcg-primary-500: #3b82f6  /* Main VCG blue */
--vcg-primary-600: #2563eb
--vcg-primary-700: #1d4ed8
--vcg-primary-800: #1e40af
--vcg-primary-900: #1e3a8a

/* Secondary Grays (Professional) */
--vcg-secondary-50: #f8fafc
--vcg-secondary-100: #f1f5f9
--vcg-secondary-200: #e2e8f0
--vcg-secondary-300: #cbd5e1
--vcg-secondary-400: #94a3b8
--vcg-secondary-500: #64748b  /* Main gray */
--vcg-secondary-600: #475569
--vcg-secondary-700: #334155
--vcg-secondary-800: #1e293b
--vcg-secondary-900: #0f172a
```

### Design Principles
- **Professional & Trustworthy** - Blue color scheme
- **Clean & Minimal** - Let content shine
- **Technology-Focused** - Modern, digital-first
- **Accessible** - Good contrast and readability
- **Consistent** - Same styling across all components

## Migration Strategy (6 Weeks)

### Phase 1: Project Setup (Week 1)
- [ ] Create Next.js 14 project with TypeScript
- [ ] Install NextUI v2 + Tailwind CSS + Framer Motion
- [ ] Set up VCG theme with Inter + JetBrains Mono
- [ ] Configure NextUI theme for VCG branding
- [ ] Set up basic project structure and folders

### Phase 2: Core Components (Week 2)
- [ ] Build essential NextUI components
- [ ] Create VCG-specific component variants
- [ ] Implement responsive design system
- [ ] Set up component library structure
- [ ] Test component functionality

### Phase 3: Strapi Backend (Week 3)
- [ ] Set up Strapi v5 on Railway
- [ ] Configure PostgreSQL database
- [ ] Create content types and relationships
- [ ] Set up API endpoints
- [ ] Configure media library

### Phase 4: Content Migration (Week 4)
- [ ] Export WordPress content
- [ ] Transform content to Strapi format
- [ ] Import content via Strapi API
- [ ] Set up content relationships
- [ ] Verify data integrity

### Phase 5: Page Building (Week 5)
- [ ] Build all pages using components
- [ ] Implement dynamic content from Strapi
- [ ] Set up routing and navigation
- [ ] Add animations and interactions
- [ ] Test all functionality

### Phase 6: Deployment & Launch (Week 6)
- [ ] Deploy Strapi to Railway
- [ ] Deploy Next.js to Cloudflare Pages
- [ ] Configure custom domain
- [ ] Set up monitoring and analytics
- [ ] Final testing and launch

## Technical Requirements

### Performance
- **Page Load Speed**: < 2 seconds
- **Core Web Vitals**: All green
- **Mobile Performance**: Score > 90
- **SEO Score**: Maintained or improved

### Accessibility
- **WCAG 2.1 AA** compliance
- **Keyboard navigation** support
- **Screen reader** compatibility
- **Color contrast** ratios

### Security
- **API security** with proper authentication
- **Form validation** and sanitization
- **File upload** security
- **HTTPS** enforcement

## Success Metrics

### Performance Improvements
- Faster page load times
- Better mobile experience
- Improved SEO rankings
- Enhanced user engagement

### Content Management
- Easy content updates
- Flexible page layouts
- Consistent branding
- Reduced maintenance

### Business Impact
- Maintained lead generation
- Improved user experience
- Better brand perception
- Increased conversions

## Next Steps

1. **Set up development environment**
2. **Create Next.js project with NextUI**
3. **Configure VCG theme**
4. **Build core components**
5. **Set up Strapi backend**
6. **Begin content migration**

## Project Files Created
- `vcg-website-analysis.md` - Complete page inventory
- `vcg-strapi-components.md` - Component designs
- `vcg-project-overview.md` - This comprehensive overview

## Ready to Start! 🚀

All planning complete, technology stack confirmed, and ready to begin development!


