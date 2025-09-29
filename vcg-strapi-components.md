# VCG Website Strapi Component Design

## Component-Based Architecture Strategy
Instead of creating individual page types, we're creating **reusable components** that can be mixed and matched using **Dynamic Zones** in Strapi. This gives content editors maximum flexibility.

## Core Section Components

### 1. Hero Sections
**Component: `hero-section`**
- **Current Issues**: Basic, static hero banners
- **Fields**: 
  - Title (Text)
  - Subtitle (Text)
  - Description (Rich Text)
  - Background Image/Video (Media)
  - CTA Buttons (Repeatable Component)
  - Overlay Settings (Color, Opacity)
- **Improvements**: 
  - Video backgrounds for engagement
  - Multiple CTA options
  - Animated text effects
  - Mobile-optimized layouts

### 2. Service Overview Cards
**Component: `service-grid`**
- **Current Issues**: Basic service cards, limited visual appeal
- **Fields**:
  - Services (Repeatable Component)
  - Layout Type (Select: Grid, List, Icons)
  - Background Color (Color Picker)
  - Animation Settings (Boolean)
- **Improvements**:
  - Hover animations and micro-interactions
  - Icon animations
  - Better visual hierarchy
  - Interactive service previews

### 3. Case Studies/Testimonials
**Component: `case-study-showcase`**
- **Current Issues**: Static case study blocks, limited engagement
- **Fields**:
  - Case Studies (Repeatable Component)
  - Layout (Select: Carousel, Grid, Featured)
  - Filter Options (Categories, Industries)
- **Improvements**:
  - Interactive case study carousel
  - Industry filtering
  - Video testimonials
  - Before/after comparisons
  - ROI metrics display

### 4. Client Logo Carousel
**Component: `client-logos`**
- **Current Issues**: Basic logo display
- **Fields**:
  - Logos (Repeatable Component)
  - Animation Speed (Select)
  - Layout Type (Select: Horizontal, Grid, Masonry)
- **Improvements**:
  - Smooth infinite scroll
  - Hover effects
  - Clickable logos (to case studies)
  - Responsive grid layouts

### 5. Contact Forms
**Component: `contact-form`**
- **Current Issues**: Basic contact forms, limited functionality
- **Fields**:
  - Form Fields (Dynamic Repeatable)
  - Validation Rules (JSON)
  - Success Message (Text)
  - Redirect URL (Text)
- **Improvements**:
  - Multi-step forms
  - Real-time validation
  - File upload capability
  - Integration with CRM
  - Chatbot integration

### 6. Team Member Profiles
**Component: `team-grid`**
- **Current Issues**: Basic team listings
- **Fields**:
  - Team Members (Repeatable Component)
  - Layout Type (Select: Grid, List, Featured)
  - Social Links (Boolean)
- **Improvements**:
  - Interactive team member cards
  - Expertise tags
  - Social media integration
  - Video introductions
  - Contact individual team members

### 7. News/Blog Sections
**Component: `news-feed`**
- **Current Issues**: Basic article listings
- **Fields**:
  - Articles (Repeatable Component)
  - Categories (Select Multiple)
  - Featured Articles (Repeatable Component)
  - Layout Type (Select: Grid, List, Masonry)
- **Improvements**:
  - Category filtering
  - Search functionality
  - Reading time estimates
  - Social sharing
  - Related articles
  - Author profiles

### 8. Call-to-Action Blocks
**Component: `cta-section`**
- **Current Issues**: Generic CTA sections
- **Fields**:
  - Title (Text)
  - Description (Text)
  - Button Text (Text)
  - Button Link (Text)
  - Background (Media/Color)
  - Urgency Level (Select)
- **Improvements**:
  - A/B testing capability
  - Urgency indicators
  - Multiple CTA options
  - Exit-intent triggers
  - Personalized CTAs

### 9. Resource Downloads
**Component: `resource-library`**
- **Current Issues**: Basic download links
- **Fields**:
  - Resources (Repeatable Component)
  - Categories (Select Multiple)
  - Gating (Boolean: Form Required)
  - File Types (Select Multiple)
- **Improvements**:
  - Gated content with lead capture
  - Resource previews
  - Download tracking
  - Related resources
  - Progress indicators

### 10. Event Listings
**Component: `event-calendar`**
- **Current Issues**: Basic event information
- **Fields**:
  - Events (Repeatable Component)
  - Calendar View (Boolean)
  - Registration Links (Boolean)
  - Event Types (Select Multiple)
- **Improvements**:
  - Interactive calendar
  - Event filtering
  - Registration integration
  - Event reminders
  - Past event archives

### 11. FAQ Sections
**Component: `faq-accordion`**
- **Current Issues**: Basic accordion (if any)
- **Fields**:
  - FAQs (Repeatable Component)
  - Categories (Select Multiple)
  - Search Functionality (Boolean)
- **Improvements**:
  - Searchable FAQs
  - Category filtering
  - Video answers
  - Contact escalation
  - Analytics tracking

### 12. Service Detail Pages
**Component: `service-detail`**
- **Current Issues**: Text-heavy service descriptions
- **Fields**:
  - Service Info (Rich Text)
  - Features (Repeatable Component)
  - Benefits (Repeatable Component)
  - Process Steps (Repeatable Component)
  - Pricing (Component)
- **Improvements**:
  - Interactive feature comparisons
  - Process flow diagrams
  - Pricing calculators
  - ROI calculators
  - Implementation timelines

### 13. About/Company Sections
**Component: `about-section`**
- **Current Issues**: Static company information
- **Fields**:
  - Company Info (Rich Text)
  - Timeline (Repeatable Component)
  - Values (Repeatable Component)
  - Certifications (Repeatable Component)
  - Awards (Repeatable Component)
- **Improvements**:
  - Interactive company timeline
  - Animated statistics
  - Video company tour
  - Culture highlights
  - Office locations map

### 14. Sustainability/CSR
**Component: `sustainability-showcase`**
- **Current Issues**: Basic sustainability information
- **Fields**:
  - Initiatives (Repeatable Component)
  - Metrics (Repeatable Component)
  - Impact Stories (Repeatable Component)
  - Certifications (Repeatable Component)
- **Improvements**:
  - Interactive impact metrics
  - Progress tracking
  - Story timelines
  - Partner certifications
  - Environmental calculators

### 15. Careers/Job Listings
**Component: `careers-section`**
- **Current Issues**: Basic job postings
- **Fields**:
  - Job Listings (Repeatable Component)
  - Departments (Select Multiple)
  - Benefits (Repeatable Component)
  - Culture (Rich Text)
- **Improvements**:
  - Advanced job filtering
  - Company culture videos
  - Employee testimonials
  - Application tracking
  - Referral system

## Advanced Components for Better UX

### 16. Interactive Calculators
**Component: `calculator-tool`**
- **Fields**: Calculator Type, Input Fields, Formulas, Results Display
- **Use Cases**: ROI calculators, cost optimization tools, security assessments

### 17. Live Chat Integration
**Component: `chat-widget`**
- **Fields**: Chat Settings, Hours, Department Routing, Bot Integration
- **Improvements**: AI-powered responses, department routing, file sharing

### 18. Interactive Demos
**Component: `demo-showcase`**
- **Fields**: Demo Type, Interactive Elements, Guided Tours
- **Use Cases**: Product demos, service walkthroughs, virtual consultations

### 19. Trust Indicators
**Component: `trust-badges`**
- **Fields**: Certifications, Awards, Security Badges, Compliance
- **Improvements**: Animated badges, clickable details, verification status

### 20. Performance Metrics
**Component: `metrics-dashboard`**
- **Fields**: Metrics (repeatable), Time Periods, Visualizations
- **Use Cases**: Uptime stats, performance metrics, client success rates

## Strapi Content Type Structure

### Main Content Types:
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

### Component Categories:
- **Layout Components** (Hero, Content, CTA)
- **Interactive Components** (Forms, Calculators, Demos)
- **Content Components** (Services, Case Studies, Team)
- **Navigation Components** (Menus, Breadcrumbs, Pagination)
- **Utility Components** (Trust Badges, Metrics, Social)

## Benefits of This Approach:
1. **Flexibility** - Editors can create any page layout
2. **Consistency** - Same components across all pages
3. **Reusability** - Components used multiple times
4. **Scalability** - Easy to add new section types
5. **Maintenance** - Update component once, affects all pages

## Implementation Strategy:
1. **Phase 1**: Create core components (Hero, Service, Content)
2. **Phase 2**: Add advanced components (Testimonial, CTA, Team)
3. **Phase 3**: Create content types and relationships
4. **Phase 4**: Build pages using Dynamic Zones


