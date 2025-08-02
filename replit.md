# replit.md

## Overview

This is a pet name generator application built with a modern full-stack architecture. The application helps users generate personalized names for their pets based on pet type, gender, and personality traits. It features a React frontend with shadcn/ui components and an Express.js backend with PostgreSQL database integration using Drizzle ORM.

## Recent Changes (August 2, 2025)
- Removed all search functionality, converted to generation-only workflow
- Fixed Heart import error by replacing with PawPrint icon
- Added Netlify deployment configuration with netlify.toml
- Created serverless function for basic API support
- Added comprehensive README.md with deployment instructions
- Generated deployment-ready zip file (pawprint-pet-name-generator-netlify.zip)
- Configured proper .gitignore for GitHub deployment
- Optimized build process for static site deployment

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for development and production builds
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **UI Framework**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Database ORM**: Drizzle ORM for type-safe database operations
- **API Design**: RESTful API with `/api` prefix
- **Development**: Hot reload with tsx for TypeScript execution

### Data Storage
- **Primary Database**: PostgreSQL with Neon serverless driver
- **Schema Management**: Drizzle Kit for migrations and schema changes
- **In-Memory Storage**: Fallback MemStorage implementation for development
- **Session Management**: PostgreSQL session store with connect-pg-simple

## Key Components

### Pet Name Generation System
- **Name Database**: Extensive collections of pet names organized by type and gender
- **Personality Traits**: Predefined traits with icons and descriptions
- **Generation Algorithm**: Smart name selection based on user preferences
- **PDF Export**: Client-side PDF generation for name lists

### UI Components
- **Pet Type Selector**: Visual selection with animal emojis
- **Gender Selector**: Icon-based gender selection (male, female, unisex)
- **Personality Selector**: Multi-select trait picker with 3-trait limit
- **Name Results**: Animated results display with copy-to-clipboard functionality

### Database Schema
- **Users Table**: Basic user authentication with username/password
- **UUID Primary Keys**: Generated using PostgreSQL's gen_random_uuid()
- **Type Safety**: Drizzle-zod integration for runtime validation

## Data Flow

1. **User Input Collection**: Multi-step form captures pet type, gender, and personality traits
2. **Name Generation**: Client-side algorithm selects appropriate names from static database
3. **Results Display**: Generated names shown with descriptions and trait associations
4. **Export Options**: PDF generation and clipboard copy functionality
5. **User Management**: Basic authentication system for potential user accounts

## External Dependencies

### Core Technologies
- **@neondatabase/serverless**: PostgreSQL database connectivity
- **drizzle-orm**: Type-safe database operations
- **@tanstack/react-query**: Server state management
- **wouter**: Lightweight React routing

### UI Libraries
- **@radix-ui/***: Accessible component primitives
- **lucide-react**: Icon library
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management

### Development Tools
- **vite**: Frontend build tool and dev server
- **tsx**: TypeScript execution for Node.js
- **esbuild**: Fast JavaScript bundler for production

## Deployment Strategy

### Netlify Deployment (Primary)
- **Build Command**: `npm install && npm run build`
- **Publish Directory**: `dist/public`
- **Node Version**: 20
- **Configuration**: netlify.toml handles routing and build settings
- **Functions**: Minimal serverless function for health checks
- **GitHub Integration**: Ready for continuous deployment from GitHub

### Build Process
- **Frontend**: Vite builds React app to `dist/public`
- **Assets**: All static assets bundled and optimized
- **SPA Routing**: Configured to serve index.html for all routes
- **No Backend Required**: Fully client-side application

### Development Environment
- **Local Development**: Vite dev server with hot reload
- **Replit Integration**: Development-only plugins and error overlay
- **Build Testing**: `npm run build` creates production-ready static files

The application follows a clean separation of concerns with shared TypeScript types between frontend and backend, comprehensive UI component library, and a scalable database architecture ready for user authentication and data persistence features.