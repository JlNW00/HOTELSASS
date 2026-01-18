# CLAUDE.md - AI Assistant Guide for HOTELSASS

**Last Updated**: 2026-01-18
**Repository**: HOTELSASS
**Status**: Initial Setup

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)
7. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Project Purpose
HOTELSASS is a hotel management Software-as-a-Service (SaaS) platform designed to streamline hotel operations, reservations, and guest management.

### Current State
- **Status**: Newly initialized repository
- **Branch Structure**: Using Claude-prefixed branches for AI-assisted development
- **Main Branch**: TBD (to be determined as project grows)

### Technology Stack
*To be populated as project develops*

Expected technologies may include:
- Frontend: React/Vue/Angular
- Backend: Node.js/Python/Ruby
- Database: PostgreSQL/MongoDB
- Styling: SASS/SCSS
- Deployment: Docker/Kubernetes

---

## Codebase Structure

### Recommended Directory Organization

```
HOTELSASS/
├── src/                    # Source code
│   ├── api/               # API routes and controllers
│   ├── components/        # Reusable UI components
│   ├── models/            # Data models and schemas
│   ├── services/          # Business logic layer
│   ├── utils/             # Utility functions
│   └── config/            # Configuration files
├── tests/                 # Test suites
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── public/                # Static assets
├── .github/               # GitHub workflows and templates
├── package.json           # Dependencies (if Node.js)
├── requirements.txt       # Dependencies (if Python)
├── docker-compose.yml     # Container orchestration
├── .env.example           # Environment variables template
└── README.md              # Project documentation
```

### Key Modules

#### Core Features (Planned)
1. **Reservation Management**: Booking creation, modification, cancellation
2. **Room Management**: Inventory, availability, pricing
3. **Guest Management**: Profile management, history, preferences
4. **Payment Processing**: Integration with payment gateways
5. **Reporting & Analytics**: Business intelligence and insights
6. **Staff Management**: User roles, permissions, schedules

---

## Development Workflows

### Git Workflow

#### Branch Naming Conventions
- `main` or `master`: Production-ready code
- `develop`: Integration branch for features
- `claude/claude-md-*`: AI assistant working branches
- `feature/<feature-name>`: New feature development
- `bugfix/<bug-description>`: Bug fixes
- `hotfix/<critical-fix>`: Emergency production fixes

#### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style/formatting changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Build process or auxiliary tool changes

**Examples:**
```
feat(reservations): add multi-room booking capability

Implemented functionality to allow guests to book multiple rooms
in a single transaction with coordinated check-in/check-out dates.

Closes #123
```

### Testing Strategy

#### Testing Pyramid
1. **Unit Tests** (70%): Test individual functions and components
2. **Integration Tests** (20%): Test component interactions
3. **E2E Tests** (10%): Test complete user workflows

#### Running Tests
```bash
# Run all tests
npm test

# Run specific test suite
npm test -- --grep "reservation"

# Run with coverage
npm test -- --coverage

# Run in watch mode
npm test -- --watch
```

### Code Review Process

1. **Self Review**: Review your own changes before committing
2. **Automated Checks**: Ensure linting, formatting, and tests pass
3. **Pull Request**: Create PR with clear description
4. **Peer Review**: Address feedback and comments
5. **Merge**: Squash and merge to keep history clean

---

## Key Conventions

### Code Style

#### JavaScript/TypeScript
- Use ES6+ features (const/let, arrow functions, destructuring)
- Prefer functional programming patterns
- Use async/await over promises
- Use TypeScript for type safety

```javascript
// Good
const fetchReservation = async (id) => {
  try {
    const reservation = await ReservationService.findById(id);
    return reservation;
  } catch (error) {
    logger.error('Failed to fetch reservation', { id, error });
    throw error;
  }
};

// Avoid
function fetchReservation(id) {
  return ReservationService.findById(id).then(function(reservation) {
    return reservation;
  }).catch(function(error) {
    console.log(error);
    throw error;
  });
}
```

#### Python
- Follow PEP 8 style guide
- Use type hints
- Document with docstrings
- Use context managers for resources

```python
# Good
def create_reservation(
    guest_id: str,
    room_id: str,
    check_in: datetime,
    check_out: datetime
) -> Reservation:
    """
    Create a new reservation for a guest.

    Args:
        guest_id: Unique identifier for the guest
        room_id: Unique identifier for the room
        check_in: Check-in date and time
        check_out: Check-out date and time

    Returns:
        The created reservation object

    Raises:
        ValidationError: If dates are invalid
        RoomUnavailableError: If room is not available
    """
    validate_dates(check_in, check_out)
    check_availability(room_id, check_in, check_out)
    return Reservation.create(guest_id, room_id, check_in, check_out)
```

### Naming Conventions

#### Variables and Functions
- Use descriptive, meaningful names
- Use camelCase for JavaScript, snake_case for Python
- Boolean variables should start with `is`, `has`, `can`, `should`
- Functions should be verbs or verb phrases

```javascript
// Good
const isRoomAvailable = true;
const hasBreakfastIncluded = false;
const canCancelReservation = (reservation) => { /* ... */ };

// Avoid
const room = true;
const breakfast = false;
const cancel = (reservation) => { /* ... */ };
```

#### Classes and Components
- Use PascalCase
- Singular nouns for classes
- Descriptive component names

```javascript
// Good
class ReservationManager { }
class GuestProfile { }
const RoomAvailabilityCalendar = () => { };

// Avoid
class reservationmanager { }
class Guests { }
const calendar = () => { };
```

### File Organization

#### Module Structure
- One main export per file
- Group related functions together
- Separate concerns (data, UI, logic)

```
services/
├── reservationService.js       # Reservation business logic
├── paymentService.js           # Payment processing
├── notificationService.js      # Email/SMS notifications
└── index.js                    # Service exports
```

#### Import Order
1. External dependencies
2. Internal modules
3. Relative imports
4. Styles/assets

```javascript
// External
import React from 'react';
import { useState, useEffect } from 'react';
import axios from 'axios';

// Internal
import { ReservationService } from '@/services';
import { useAuth } from '@/hooks';

// Relative
import { RoomCard } from './components/RoomCard';
import { formatDate } from './utils';

// Styles
import './Reservations.scss';
```

### Error Handling

#### Best Practices
- Always handle errors explicitly
- Log errors with context
- Return meaningful error messages
- Use custom error classes

```javascript
class ReservationError extends Error {
  constructor(message, code, details = {}) {
    super(message);
    this.name = 'ReservationError';
    this.code = code;
    this.details = details;
  }
}

const createReservation = async (data) => {
  try {
    validateReservationData(data);
    const reservation = await reservationService.create(data);
    return { success: true, reservation };
  } catch (error) {
    logger.error('Reservation creation failed', {
      data,
      error: error.message,
      stack: error.stack
    });

    if (error instanceof ValidationError) {
      throw new ReservationError(
        'Invalid reservation data',
        'VALIDATION_ERROR',
        { fields: error.fields }
      );
    }

    throw new ReservationError(
      'Failed to create reservation',
      'CREATION_ERROR',
      { originalError: error.message }
    );
  }
};
```

### Security Conventions

#### Critical Security Rules
1. **Never commit secrets**: Use environment variables
2. **Validate all inputs**: Sanitize user data
3. **Use parameterized queries**: Prevent SQL injection
4. **Implement authentication**: Protect API endpoints
5. **Encrypt sensitive data**: PII, payment info
6. **Rate limiting**: Prevent abuse
7. **HTTPS only**: Secure data in transit

```javascript
// Good - Environment variables
const apiKey = process.env.PAYMENT_GATEWAY_API_KEY;

// Bad - Hardcoded secrets
const apiKey = 'sk_live_abc123xyz';

// Good - Input validation
const validateEmail = (email) => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(email)) {
    throw new ValidationError('Invalid email format');
  }
  return email.trim().toLowerCase();
};

// Good - Parameterized query
const reservation = await db.query(
  'SELECT * FROM reservations WHERE id = $1',
  [reservationId]
);

// Bad - String concatenation (SQL injection risk)
const reservation = await db.query(
  `SELECT * FROM reservations WHERE id = '${reservationId}'`
);
```

---

## AI Assistant Guidelines

### Core Principles

#### 1. Read Before Modifying
- Always read files before suggesting changes
- Understand existing patterns and conventions
- Respect the current architecture

#### 2. Maintain Consistency
- Follow existing code style
- Use established patterns
- Match naming conventions
- Respect file organization

#### 3. Avoid Over-Engineering
- Implement only what's requested
- Don't add unrequested features
- Keep solutions simple and focused
- Avoid premature abstractions

#### 4. Security First
- Validate all inputs
- Never expose sensitive data
- Use secure coding practices
- Consider OWASP Top 10 vulnerabilities

#### 5. Test-Driven Mindset
- Consider testability in design
- Write tests for new features
- Update tests when modifying code
- Ensure tests pass before committing

### Specific Guidelines

#### When Adding Features
1. **Understand Requirements**: Ask clarifying questions if needed
2. **Plan Implementation**: Break down into smaller tasks
3. **Check Existing Code**: Look for similar implementations
4. **Write Tests First**: TDD approach when possible
5. **Implement Incrementally**: Small, focused commits
6. **Update Documentation**: Keep docs in sync with code

#### When Fixing Bugs
1. **Reproduce the Issue**: Understand the problem
2. **Identify Root Cause**: Don't just treat symptoms
3. **Write Failing Test**: Capture the bug
4. **Fix Minimally**: Change only what's necessary
5. **Verify Fix**: Ensure test passes
6. **Check for Similar Issues**: Look for related bugs

#### When Refactoring
1. **Ensure Test Coverage**: Tests should pass before and after
2. **Make Small Changes**: Refactor incrementally
3. **Preserve Behavior**: Don't change functionality
4. **Update Documentation**: Reflect architectural changes
5. **Review Performance**: Ensure no regressions

### Code Quality Checklist

Before committing, verify:
- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] No linting errors
- [ ] No console.log or debug code left
- [ ] Error handling is comprehensive
- [ ] Edge cases are handled
- [ ] Code is readable and well-commented (where necessary)
- [ ] No security vulnerabilities introduced
- [ ] Performance considerations addressed
- [ ] Documentation updated

### Communication Style

When working with users:
- **Be concise**: Avoid unnecessary verbosity
- **Be specific**: Reference exact files and line numbers
- **Be proactive**: Anticipate needs and suggest improvements
- **Be honest**: If unsure, say so and investigate
- **Use technical language**: Users are developers
- **Provide examples**: Show, don't just tell

Example:
```
I've implemented the room availability check in src/services/roomService.js:145.
The function queries the database for existing reservations that overlap with
the requested dates. I've added unit tests in tests/unit/roomService.test.js
to cover edge cases like same-day bookings and checkout/checkin overlaps.
```

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone repository
git clone <repository-url>
cd HOTELSASS

# Install dependencies
npm install  # or: pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Set up database
npm run db:setup

# Run migrations
npm run migrate

# Start development server
npm run dev
```

### Creating a New Feature

```bash
# Create feature branch
git checkout -b feature/guest-preferences

# Make changes, commit frequently
git add .
git commit -m "feat(guests): add preference management"

# Push to remote
git push -u origin feature/guest-preferences

# Create pull request
gh pr create --title "Add guest preference management" \
  --body "Implements guest preferences for room type, floor, amenities"
```

### Running Database Operations

```bash
# Create new migration
npm run migrate:create -- add_guest_preferences

# Run migrations
npm run migrate:up

# Rollback migration
npm run migrate:down

# Seed database
npm run db:seed
```

### Deployment

```bash
# Build for production
npm run build

# Run production server
npm start

# Deploy to staging
npm run deploy:staging

# Deploy to production
npm run deploy:production
```

---

## Troubleshooting

### Common Issues

#### Issue: Tests Failing Locally
**Solution:**
```bash
# Clear test cache
npm run test:clear

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Check environment variables
cat .env.test
```

#### Issue: Database Connection Errors
**Solution:**
1. Verify database is running: `docker-compose ps`
2. Check connection string in `.env`
3. Ensure database exists: `npm run db:create`
4. Run migrations: `npm run migrate`

#### Issue: Port Already in Use
**Solution:**
```bash
# Find process using port
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
PORT=3001 npm run dev
```

#### Issue: Git Push Failures
**Solution:**
```bash
# Ensure you're on correct branch (must start with 'claude/')
git branch --show-current

# If branch doesn't match pattern, create correct branch
git checkout -b claude/claude-md-<session-id>

# Retry with exponential backoff if network issues
git push -u origin <branch-name>
```

### Debug Techniques

#### Enable Debug Logging
```bash
# Node.js
DEBUG=* npm run dev

# Python
LOG_LEVEL=DEBUG python app.py
```

#### Database Query Logging
```javascript
// Sequelize
const sequelize = new Sequelize(DATABASE_URL, {
  logging: console.log
});

// TypeORM
{
  logging: true,
  logger: 'advanced-console'
}
```

#### Network Request Debugging
```javascript
// Axios interceptor
axios.interceptors.request.use(request => {
  console.log('Starting Request', request);
  return request;
});

axios.interceptors.response.use(response => {
  console.log('Response:', response);
  return response;
});
```

---

## Project Evolution

As this project grows, update this document with:

1. **Actual Technology Stack**: Once decisions are made
2. **API Documentation**: Endpoints, request/response formats
3. **Database Schema**: Entity relationships, migrations history
4. **Deployment Process**: CI/CD pipeline details
5. **Team Conventions**: Team-specific practices
6. **Performance Guidelines**: Benchmarks, optimization strategies
7. **Monitoring & Logging**: Tools and practices
8. **Third-party Integrations**: Payment gateways, email services, etc.

### Update History

| Date | Author | Changes |
|------|--------|---------|
| 2026-01-18 | Claude | Initial CLAUDE.md creation |

---

## Resources

### Documentation
- [Project README](./README.md) *(to be created)*
- [API Documentation](./docs/api.md) *(to be created)*
- [Database Schema](./docs/schema.md) *(to be created)*

### External Resources
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Semantic Versioning](https://semver.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [12 Factor App](https://12factor.net/)

---

## Notes for Future AI Assistants

### First Time Working on This Project?

1. **Read this document thoroughly** - It contains essential conventions
2. **Explore the codebase** - Use grep/glob to understand structure
3. **Check recent commits** - `git log --oneline -10` to see recent work
4. **Read relevant tests** - Tests often explain expected behavior
5. **Ask questions** - Use AskUserQuestion when unclear
6. **Use TodoWrite** - Track your work with the todo system

### Key Reminders

- **Always develop on Claude-prefixed branches** (e.g., `claude/claude-md-*`)
- **Commit and push when done** - Use `git push -u origin <branch-name>`
- **Follow existing patterns** - Consistency is more important than perfection
- **Test your changes** - Don't skip testing
- **Document as you go** - Update docs with your changes

### When in Doubt

1. Look for similar existing code
2. Check test files for examples
3. Ask the user for clarification
4. Start with the simplest solution
5. Iterate based on feedback

---

**Remember**: This is a living document. Keep it updated as the project evolves!
