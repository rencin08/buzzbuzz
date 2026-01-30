# CLAUDE.md - AI Assistant Guide for buzzbuzz

## Project Overview

**buzzbuzz** is an application that allows users to dump thoughts and feelings about a person, which then gets personalized into pretty cards that can be sent via email or text.

### Current State

This is a freshly initialized repository in the early planning stage. No source code, configuration, or infrastructure has been set up yet.

## Repository Structure

```
buzzbuzz/
├── README.md          # Project description
├── CLAUDE.md          # This file - AI assistant guide
└── (future directories to be created)
```

### Planned Structure (to be implemented)

```
buzzbuzz/
├── src/               # Source code
│   ├── components/    # UI components
│   ├── pages/         # Page components/routes
│   ├── services/      # Business logic and API services
│   ├── utils/         # Utility functions
│   └── styles/        # Global styles and themes
├── public/            # Static assets
├── tests/             # Test files
├── docs/              # Documentation
└── scripts/           # Build and deployment scripts
```

## Development Guidelines

### Getting Started

Since this project is not yet initialized, the first steps are:

1. Choose and set up the tech stack (see recommendations below)
2. Initialize package.json with dependencies
3. Set up the build system
4. Create the basic directory structure
5. Implement core features

### Recommended Tech Stack

For a card-generation and messaging application like buzzbuzz, consider:

**Frontend:**
- React or Next.js for the UI
- Tailwind CSS or styled-components for styling
- Canvas API or a library like html2canvas for card generation

**Backend (if needed):**
- Node.js with Express or Next.js API routes
- Database for storing card templates and user data

**Services:**
- Email: SendGrid, Mailgun, or AWS SES
- SMS: Twilio or similar
- Image generation: Sharp, Canvas, or cloud-based services

### Code Conventions (to establish)

When implementing code, follow these conventions:

1. **TypeScript** - Use TypeScript for type safety
2. **Naming Conventions:**
   - Components: PascalCase (e.g., `CardGenerator.tsx`)
   - Utilities: camelCase (e.g., `formatMessage.ts`)
   - Constants: SCREAMING_SNAKE_CASE
3. **File Organization:**
   - One component per file
   - Co-locate tests with source files or in a parallel `__tests__` directory
4. **Styling:**
   - Use consistent spacing and indentation (2 spaces recommended)
   - Prefer functional components with hooks

### Commands (to be configured)

Once the project is set up, these commands should be available:

```bash
npm install          # Install dependencies
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run linter
npm run format       # Format code
```

## Core Features to Implement

### 1. Thought Input System
- Text input for users to write their thoughts/feelings
- Support for multiple entries or free-form text
- Optional prompts to guide user input

### 2. Card Personalization Engine
- Template selection
- AI-powered text summarization/beautification
- Visual customization (colors, fonts, layouts)
- Preview functionality

### 3. Card Generation
- Convert personalized content to shareable card images
- Multiple format support (PNG, JPG)
- Various sizes for different platforms

### 4. Delivery System
- Email integration
- SMS/text message support
- Direct download option
- Social media sharing (optional)

## Environment Variables (to configure)

Create a `.env.local` file (never commit to git) with:

```env
# API Keys (examples)
EMAIL_SERVICE_API_KEY=
SMS_SERVICE_API_KEY=

# Database (if applicable)
DATABASE_URL=

# Other configuration
NEXT_PUBLIC_APP_URL=
```

## Testing Strategy

When implementing tests:

1. **Unit Tests** - Test utility functions and business logic
2. **Component Tests** - Test UI components in isolation
3. **Integration Tests** - Test feature workflows
4. **E2E Tests** - Test critical user journeys

## AI Assistant Instructions

### When working on this codebase:

1. **Check current state first** - Always verify what exists before making changes
2. **Follow established patterns** - Once code exists, match the existing style
3. **Keep it simple** - Avoid over-engineering; implement what's needed
4. **Security first** - Sanitize user inputs, validate data, protect API keys
5. **Accessibility** - Ensure UI components are accessible (ARIA labels, keyboard nav)

### Priority areas for initial development:

1. Project initialization (package.json, build config)
2. Basic UI for thought input
3. Simple card template system
4. Card image generation
5. Email delivery integration
6. SMS delivery integration

### What to avoid:

- Don't add unnecessary dependencies
- Don't implement features not requested
- Don't store sensitive data in code
- Don't skip error handling for user-facing features

## Git Workflow

- Main branch should always be deployable
- Create feature branches for new work
- Write clear, descriptive commit messages
- Keep commits focused and atomic

## Resources

- [README.md](./README.md) - Project description

---

*This document should be updated as the project evolves and conventions are established.*
