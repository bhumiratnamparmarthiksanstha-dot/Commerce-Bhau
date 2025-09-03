# Commerce Bhau Educational Platform

## Overview

Commerce Bhau is an AI-powered educational platform designed to modernize student information systems and academic management. The platform combines a React frontend with an Express.js backend, utilizing PostgreSQL for data persistence and providing comprehensive tools for managing students, courses, attendance, fees, and academic performance.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development patterns
- **Routing**: Wouter for lightweight client-side routing with minimal bundle size
- **State Management**: TanStack Query (React Query) for server state management, caching, and synchronization
- **UI Components**: shadcn/ui component library built on Radix UI primitives for accessibility and consistency
- **Styling**: Tailwind CSS with custom CSS variables for theming and responsive design
- **Forms**: React Hook Form with Zod validation for robust form handling and validation
- **Build Tool**: Vite for fast development server and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API development
- **Language**: TypeScript with ES modules for type safety and modern JavaScript features
- **Database ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Session Management**: Express sessions with PostgreSQL storage for user authentication
- **Development**: tsx for TypeScript execution in development environment
- **Production**: esbuild for fast compilation and optimized bundling

### Database Design
- **Core Entities**: Users, Students, Courses, Enrollments, Attendance, Performance, Documents, Guardians, Fees
- **Schema Features**: UUID primary keys, automatic timestamps, foreign key constraints
- **Enhanced SIS Fields**: Comprehensive student information including demographics, medical info, admission details
- **Migration System**: Drizzle Kit for schema migrations and database synchronization
- **Validation**: Drizzle-Zod integration for runtime schema validation

### Authentication & Authorization
- **User Roles**: Student, Teacher, Admin with role-based access control
- **Session Storage**: PostgreSQL-backed sessions for persistence across server restarts
- **Security**: Secure session management, proper error handling, input validation

### API Architecture
- **REST Endpoints**: Express.js routes with consistent JSON responses and error handling
- **Data Layer**: Storage abstraction layer for database operations
- **Error Handling**: Centralized error middleware with proper HTTP status codes
- **Logging**: Request/response logging with performance metrics for monitoring

## External Dependencies

### Database
- **Neon Database**: Serverless PostgreSQL provider for cloud-hosted database
- **Drizzle ORM**: Type-safe ORM with PostgreSQL dialect for database operations
- **Connect-pg-simple**: PostgreSQL session store for Express sessions

### UI & Styling
- **Radix UI**: Headless UI components for accessibility and customization
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Utility for creating component variants

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type checking and compilation
- **ESBuild**: Fast bundler for production builds
- **Replit**: Development environment with integrated hosting

### Runtime Libraries
- **React Query**: Server state management and caching
- **React Hook Form**: Form handling and validation
- **Zod**: Schema validation for runtime type checking
- **Date-fns**: Date manipulation and formatting utilities
- **Wouter**: Lightweight client-side routing