# DFR Prototype - Digital Footprint Remediation

## Overview

The DFR (Digital Footprint Remediation) Prototype is a full-stack web application designed to monitor device telemetry, detect data leaks, and manage digital identity security. The platform provides real-time tracking of data transmission events, simulates leak detection across multiple threat vectors, calculates risk scores, and enables automated remediation actions. Built with a focus on enterprise data security, it offers comprehensive visibility into digital footprints across multiple devices and applications.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server for fast hot module replacement
- Wouter for lightweight client-side routing
- React Query (TanStack Query) for server state management and caching

**UI Component System**
- Shadcn UI component library (New York variant) with Radix UI primitives
- IBM Carbon Design System principles for data-intensive enterprise applications
- Tailwind CSS for utility-first styling with custom design tokens
- IBM Plex Sans and IBM Plex Mono fonts for typography
- Custom theme system with light/dark mode support

**State Management**
- React Query for server state with disabled auto-refetching
- React Context for theme management
- Local component state for UI interactions

**Design Rationale**: The frontend prioritizes clarity and efficiency for complex data visualization, using IBM's Carbon Design System principles to handle telemetry data, leak detection, and risk scoring in an enterprise-appropriate interface.

### Backend Architecture

**Server Framework**
- Express.js for HTTP server and REST API endpoints
- Node.js runtime with ES modules
- HTTP server created separately to support potential WebSocket upgrades

**API Design**
- RESTful endpoints for CRUD operations on telemetry, leaks, devices, aliases, and remediation actions
- Statistics and activity endpoints for dashboard aggregation
- Risk scoring endpoints for security analysis
- Export functionality for forensic data retrieval

**Request Processing**
- JSON body parsing with raw body capture for webhook verification
- URL-encoded form data support
- Request logging middleware with duration tracking
- Static file serving for production builds

**Validation**
- Zod schema validation for all API inputs and outputs
- Type-safe request/response handling through shared schemas

**Design Rationale**: Express provides a minimal, unopinionated framework suitable for building custom security monitoring APIs, while the middleware architecture enables flexible request processing and logging.

### Data Storage

**Database Technology**
- PostgreSQL via Neon serverless driver
- Drizzle ORM for type-safe database queries and schema management
- Schema-first design with TypeScript type generation

**Data Models**
1. **Telemetry**: Device data transmission events with app name, data type, endpoint, and flags (shadow SDK, anomalies, cloud drip)
2. **Leaks**: Detected data exposure events with source, risk score, detection type, and status tracking
3. **Devices**: Monitored devices with status, risk level, and Wi-Fi trust scores
4. **Aliases**: Disposable identity mappings (email, phone, payment) with rotation capabilities
5. **Remediation**: Automated security actions (token rotation, permission revocation, endpoint blocking)
6. **Risk Scores**: Calculated risk metrics per device and data type with trend analysis

**In-Memory Storage Fallback**
- Mock storage implementation using Maps for development and testing
- Maintains the same interface as database storage for seamless switching

**Design Rationale**: PostgreSQL provides robust relational data management for complex security monitoring, while Drizzle ORM maintains type safety across the stack. The in-memory fallback enables rapid development without database dependencies.

### Security Features

**Leak Detection Types**
- Shadow SDK detection: Identifying hidden/unexpected endpoints
- Cloud drip monitoring: Detecting slow periodic exfiltration patterns
- Synthetic identity detection: Tracking partial data combination into fake identities
- Behavioral anomaly detection: Flagging events deviating from baseline patterns
- Permission drift monitoring: Cross-app permission changes

**Identity Management**
- Disposable alias generation for email, phone, and payment identities
- Alias rotation and revocation capabilities
- Original data mapping for forensic analysis

**Remediation Actions**
- Automated token rotation
- Permission revocation
- Alias generation
- Endpoint blocking
- Status tracking (pending, in progress, completed, failed)

**Design Rationale**: The security model simulates real-world threat detection and response patterns, providing a comprehensive framework for digital footprint protection.

## External Dependencies

### Database & ORM
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon database
- **drizzle-orm**: Type-safe ORM for database queries
- **drizzle-kit**: Schema management and migration tools
- **drizzle-zod**: Zod schema generation from Drizzle schemas

### Frontend Libraries
- **React & React DOM**: Core UI framework
- **@tanstack/react-query**: Server state management and data fetching
- **wouter**: Lightweight routing library
- **recharts**: Data visualization and charting

### UI Components & Styling
- **@radix-ui/react-***: Headless accessible UI primitives (accordion, dialog, dropdown, etc.)
- **Tailwind CSS**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant styling
- **clsx & tailwind-merge**: Conditional className utilities

### Form Management
- **react-hook-form**: Form state and validation
- **@hookform/resolvers**: Zod integration for form validation

### Utilities
- **zod**: Schema validation and type inference
- **date-fns**: Date formatting and manipulation
- **nanoid**: Unique ID generation
- **uuid**: UUID generation for database records

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Static type checking
- **esbuild**: JavaScript bundler for production builds
- **@replit/vite-plugin-***: Replit-specific development enhancements

### Design Assets
- **IBM Plex Sans & IBM Plex Mono**: Typography via Google Fonts CDN
- **Lucide React**: Icon library

**Integration Points**: The application connects to a PostgreSQL database through environment variables (DATABASE_URL). All other dependencies are bundled client-side or server-side with no additional external service requirements.