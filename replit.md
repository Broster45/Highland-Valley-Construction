# Highland Valley Construction - replit.md

## Overview

Highland Valley Construction is a modern, full-stack web application built for a construction company specializing in new builds, remodels, and high-end kitchen and bathroom renovations. The application features a professional company website with contact form functionality and focuses on showcasing the company's services, portfolio, and core values.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **Styling**: Tailwind CSS with shadcn/ui component library
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API endpoints
- **Development**: Development server with hot module replacement via Vite middleware
- **Production**: Built and bundled using esbuild

### Data Storage Strategy
- **ORM**: Drizzle ORM configured for PostgreSQL
- **Database**: PostgreSQL (via Neon Database serverless)
- **Development Storage**: In-memory storage implementation for rapid prototyping
- **Schema Management**: Shared schema definitions between client and server
- **Migrations**: Drizzle Kit for database schema management

## Key Components

### Frontend Components
- **Layout System**: Consistent navigation and footer across all pages
- **UI Components**: Comprehensive shadcn/ui component library including forms, cards, buttons, dialogs, and navigation elements
- **Page Structure**: 
  - Home (hero section with company overview)
  - Services (detailed service offerings)
  - Gallery (project portfolio showcase)
  - About (company story and team)
  - Core Foundations (company values and principles)
  - Contact (contact form and company information)

### Backend Services
- **Contact Management**: API endpoints for handling contact form submissions
- **Storage Interface**: Abstracted storage layer supporting both in-memory and database implementations
- **Request Logging**: Comprehensive API request/response logging with performance metrics
- **Error Handling**: Centralized error handling with appropriate HTTP status codes

### Shared Components
- **Schema Definitions**: Centralized data schemas using Drizzle and Zod
- **Type Safety**: Full TypeScript integration across frontend and backend
- **Validation**: Shared validation schemas for forms and API endpoints

## Data Flow

### Contact Form Submission
1. User fills out contact form on frontend
2. React Hook Form validates data using shared Zod schemas
3. TanStack Query sends POST request to `/api/contact` endpoint
4. Express server validates request using shared schemas
5. Data is stored via the storage interface (memory or database)
6. Success response triggers UI feedback via toast notifications
7. Query cache is invalidated to ensure fresh data

### Page Navigation
1. User interaction triggers Wouter navigation
2. Route changes load appropriate page components
3. Shared layout components (navigation, footer) persist across routes
4. Mobile-responsive navigation with hamburger menu for smaller screens

## External Dependencies

### Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Hook Form
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state
- **Styling**: Tailwind CSS, shadcn/ui components, Radix UI primitives
- **Forms & Validation**: React Hook Form, Zod, hookform/resolvers

### Backend Dependencies
- **Server**: Express.js with TypeScript support
- **Database**: Drizzle ORM, Neon Database serverless driver
- **Development**: tsx for TypeScript execution, Vite for development server
- **Build**: esbuild for production bundling

### UI & Styling Dependencies
- **Component Library**: Extensive Radix UI primitives (accordion, dialog, dropdown, etc.)
- **Icons**: Lucide React for consistent iconography
- **Styling Utilities**: class-variance-authority, clsx, tailwind-merge
- **Date Handling**: date-fns for date manipulation

## Deployment Strategy

### Development Environment
- **Dev Server**: Vite development server with HMR
- **API Integration**: Express server with Vite middleware for seamless full-stack development
- **Database**: In-memory storage for rapid prototyping, with easy migration to PostgreSQL
- **TypeScript**: Real-time type checking across the entire stack

### Production Build
- **Frontend**: Vite builds optimized static assets to `dist/public`
- **Backend**: esbuild bundles server code to `dist/index.js`
- **Deployment**: Single production build serving both static assets and API endpoints
- **Database**: PostgreSQL via Neon Database with connection pooling

### Configuration Management
- **Environment Variables**: DATABASE_URL for database connection
- **Build Scripts**: Separate dev, build, start, and check commands
- **Database Management**: Drizzle Kit for schema migrations (`db:push` command)

## Changelog

```
Changelog:
- July 03, 2025. Initial setup
- July 09, 2025. Added comprehensive gallery management system with:
  - Upload functionality for custom images from laptop
  - Dynamic gallery expansion with "Add New Photo" feature
  - Image compression to handle storage quota limits
  - localStorage persistence for gallery state
  - Edit mode for titles and descriptions
  - Graceful error handling for storage limits
- July 10, 2025. Mobile-first performance optimization phase:
  - Implemented responsive design improvements across all components
  - Added touch-optimized gallery with pinch-to-zoom and swipe navigation
  - Enhanced LazyImage component with intersection observer
  - Added PWA manifest for mobile app-like experience
  - Optimized font loading and reduced motion preferences
  - Improved mobile navigation with better touch targets
  - Performance enhancements with will-change CSS properties
- July 23, 2025. Final launch preparation and comprehensive bug fixes:
  - Fixed footer text visibility (black text on dark background)
  - Corrected phone number consistency across all pages (760) 522-9797
  - Resolved CSS class issues with missing text- prefixes for brand colors
  - Fixed CheckCircle icon styling throughout services and contact pages
  - Updated About page team photo with proper rounded corners
  - Comprehensive testing of all routes, forms, navigation, and functionality
  - Website declared LAUNCH-READY with all critical bugs resolved
```

## User Preferences

```
Preferred communication style: Simple, everyday language.
```