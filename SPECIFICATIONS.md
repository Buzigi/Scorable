# Scorable - Board Game Scoring Application
## Comprehensive Specifications Document

**Version:** 1.0
**Date:** November 5, 2025
**Developer:** Solo Developer
**Domain:** Buzigi.com

---

## 1. Executive Summary

**Scorable** is a cross-platform board game scoring application that enables players to track scores for any board game in existence, as well as future games not yet created. The app features a community-driven public game library where users can search for pre-configured games or create custom scoring mechanisms. With real-time multi-device support, social features, and comprehensive analytics, Scorable aims to become the universal scoring companion for board game enthusiasts.

---

## 2. Project Vision & Goals

### 2.1 Vision
To create a flexible, user-friendly platform that handles scoring for any board game, from simple point tracking to complex multi-category calculations, while fostering a community of board game players.

### 2.2 Core Goals
- **Universal Compatibility**: Support scoring mechanisms for all existing and future board games
- **User-Friendly**: Simple, intuitive interface that doesn't overwhelm users despite powerful features
- **Social Engagement**: Connect players through friends, groups, and shared gaming experiences
- **Quality Content**: Curated public game library with manual approval for quality control
- **Real-Time Experience**: Synchronize game sessions across multiple devices instantly
- **Scalability**: Architecture designed to grow with user base

---

## 3. User Roles & Access Levels

### 3.1 Guest Users (Unauthenticated)
- Browse and search public game library
- View game scoring mechanisms
- **Cannot**: Create games, join sessions, save favorites, or access social features

### 3.2 Registered Users (Authenticated)
- All guest capabilities, plus:
- Create and host game sessions
- Join game sessions
- Create public game mechanisms (pending approval)
- Create private game mechanisms
- Save favorite games
- View personal game history
- Access statistics and analytics
- Add friends and join groups
- Share private games with friends
- Receive notifications

### 3.3 Administrator (You)
- All registered user capabilities, plus:
- Approve/reject public game mechanism submissions
- Moderate content
- Manage user accounts
- System configuration

---

## 4. Core Features & Functionality

## 4.1 MVP (Phase 1) - Core Features

### 4.1.1 User Authentication & Management
- **Registration**: Email + password
- **Login**: Email + password with session management
- **Session Duration**: 30 days before expiration
- **Password Requirements**:
  - Minimum 8 characters
  - Mix of uppercase, lowercase, numbers, special characters
- **Account Management**:
  - Email verification
  - Password reset via email
  - Profile settings (username, display name, avatar)
  - Account deletion (GDPR compliance)
  - Data export (GDPR compliance)

### 4.1.2 Game Mechanism Library

#### Public Game Library
- **Search**: By game name (fuzzy search support)
- **Display**: Game cards with:
  - Game name
  - Brief description
  - Player count range
  - Average play time
  - Complexity indicator
  - Number of times played (popularity)
  - Creator name
  - Preview of scoring categories
- **Status System**:
  - Pending: Awaiting admin approval
  - Approved: Visible in public library
  - Rejected: Not visible, creator notified

#### Private Games
- Only visible to creator
- Can be shared with specific friends
- Not in public library
- Can be converted to public (requires new approval)

### 4.1.3 Game Mechanism Creation

**Guided Wizard Approach** (Phase-by-phase):

**Phase 1: Basic Information**
- Game name (required, unique)
- Description (optional, 500 chars max)
- Publisher/Designer (optional)
- Player count (min/max, or flexible)
- Estimated play time (optional)
- Game complexity (1-5 scale, optional)
- Game cover image (optional)
- Tags/categories (optional: strategy, family, party, card game, etc.)

**Phase 2: Game Structure**
- Single round or multiple rounds?
- If multiple: Fixed number or flexible?
- Simultaneous scoring or turn-based?
- Win condition:
  - Highest score
  - Lowest score
  - First to reach X points
  - Custom condition

**Phase 3: Scoring Categories**
Users can add multiple scoring categories:
- Category name (e.g., "Victory Points", "Gold", "Military")
- Category type:
  - **Manual Entry**: Players enter numbers directly
  - **Incremental**: Plus/minus buttons (for quick adjustments)
  - **Checkbox/Achievements**: Binary yes/no scoring items
  - **Selection**: Choose from predefined options (e.g., "1st place = 10pts, 2nd place = 5pts")
  - **Formula-based**: Calculate from other categories
- Value range (min/max, can be negative)
- Default value (starting value, usually 0)
- Visibility: Always visible, or only at end-game?
- Per-round or cumulative across rounds?

**Phase 4: Advanced Scoring (Optional)**
- Multipliers (e.g., "Gold × 2 if you have Royal Card")
- Conditional scoring (e.g., "If Military > 10, add 5 bonus points")
- End-game bonuses
- Penalties/deductions
- Formulas using other categories

**Phase 5: Templates**
Pre-configured templates for common patterns:
- Simple Total (just add up points)
- Multi-Category (Ticket to Ride style)
- Round-Based (score each round, track totals)
- Negative Scoring (Golf-style, lowest wins)
- Achievement-Based (check off accomplishments)
- Resource Conversion (convert resources to points at end)

**Phase 6: Review & Publish**
- Preview the game mechanism
- Test mode (simulate a quick game)
- Choose visibility:
  - Private (only me)
  - Shared with friends
  - Public (submit for approval)
- Agree to terms of service

### 4.1.4 Active Game Session

#### Creating a Session
- Select game from library (or create new)
- Host creates session and receives:
  - Join code (6-character alphanumeric)
  - QR code for easy joining
  - Shareable link
- Configure session:
  - Number of rounds (if applicable)
  - Starting scores (if non-zero)
  - Timer duration (optional)
  - Player names/colors

#### Joining a Session
- Enter join code, scan QR, or click link
- Choose player name/avatar
- Wait for host to start game

#### During Active Game
**Host Controls:**
- Start game
- Add/remove players (before game starts)
- Advance to next round
- End game early
- Pause game

**All Players Can:**
- View live leaderboard (current standings)
- Enter scores for themselves (based on game mechanism)
- Edit/correct their own previous entries
- View round tracker (current round/total rounds)
- See timer (if enabled)
- View other players' scores (real-time updates)

**Real-Time Sync:**
- All score changes broadcast immediately via SignalR
- Leaderboard updates instantly
- Round transitions synchronized
- Connection status indicators
- Auto-reconnect on network interruption

**Offline Mode:**
- Favorite games cached locally
- Can play offline (single device only)
- Sync to server when connection restored

#### UI During Game
- Prominent leaderboard at top
- Player cards showing current scores
- Score entry interface (tailored to game mechanism)
- Round indicator
- Timer (if applicable)
- Menu for settings/end game

### 4.1.5 Post-Game Features

**Immediately After Game Ends:**
- Display final standings/winner
- Confetti/celebration animation for winner
- Summary statistics:
  - Total scores
  - Score progression graph (if multi-round)
  - Highest single-round score
  - Comebacks/lead changes
- Action buttons:
  - Save to history (automatic for registered users)
  - Share results
  - Rematch (new game with same players/settings)
  - Rate game mechanism (1-5 stars)

**Sharing Options:**
- Screenshot of final standings
- Export to image (branded with Scorable logo)
- Share link (view-only game summary)
- Social media integration (Twitter, Facebook, Instagram)
- Copy results as text

**Game History:**
- Saved to user's profile
- Filterable by:
  - Game name
  - Date range
  - Players involved
  - Win/loss
- Each entry shows:
  - Date/time
  - Game name
  - Players
  - Final scores
  - Duration

---

## 4.2 Post-MVP (Phase 2) - Social & Analytics Features

### 4.2.1 Friends System
- **Add Friends**:
  - Search by username
  - Generate friend invite code
  - Scan QR code
  - Send friend request
- **Friend Management**:
  - Accept/decline requests
  - Remove friends
  - Block users
- **Friend List**:
  - Online/offline status
  - Recent activity
  - Quick invite to game

### 4.2.2 Groups/Clubs
- Create groups (e.g., "Friday Night Gamers")
- Invite multiple friends
- Group game history
- Group leaderboards
- Group chat (future consideration)

### 4.2.3 Statistics & Analytics

**Personal Stats:**
- Total games played
- Win rate (overall and per game)
- Favorite games (most played)
- Average scores per game
- Score trends over time
- Streaks (winning streak, games played consecutively)
- Time spent playing

**Friend Comparisons:**
- Head-to-head records
- Friend leaderboards
- Who wins most often
- Shared game history

**Game-Specific Stats:**
- Average score by game
- Best/worst performances
- Score distributions
- Round-by-round analysis

**Visualizations:**
- Graphs: Line charts for trends, bar charts for comparisons
- Heatmaps: Activity by day/time
- Pie charts: Game distribution

### 4.2.4 Achievements & Badges (Future Phase)
*To be designed:*
- Game-specific achievements
- Platform-wide badges (e.g., "Play 100 games", "Create 10 game mechanisms")
- Rare/special badges
- Achievement showcase on profile
- Notification when earned

### 4.2.5 Privacy Settings
- Profile visibility (public, friends only, private)
- Game history visibility
- Online status visibility
- Who can send friend requests
- Who can invite to games

---

## 5. Technical Architecture

### 5.1 Technology Stack

#### Frontend
- **Mobile Native**: .NET MAUI (C#)
  - iOS app
  - Android app
  - Shared codebase
- **Web/PWA**: Blazor WebAssembly
  - Progressive Web App
  - Installable on mobile/desktop
  - Shared components with MAUI (Blazor hybrid)

#### Backend
- **API**: ASP.NET Core 8.0+ Web API
  - RESTful endpoints
  - SignalR hubs for real-time
  - JWT authentication
- **Database**: PostgreSQL 15+
  - Primary data store
  - Full-text search capabilities
- **Authentication**: ASP.NET Core Identity
  - Password hashing (bcrypt/PBKDF2)
  - Token management
  - Role-based authorization
- **Real-Time**: SignalR
  - WebSocket connections
  - Fallback to long polling
  - Connection management
  - Room/group support for game sessions

#### Storage
- **Files**: VPS filesystem initially
  - User avatars
  - Game cover images
  - Shared screenshots
- **Future**: Cloudflare R2 (free tier) if storage needs grow

#### Hosting
- **VPS**: Hostinger VPS (self-hosted)
- **Domain**: Buzigi.com (with subdomain for API)
- **Containerization**: Docker
  - Separate containers for API, database, reverse proxy
  - Docker Compose for orchestration
- **Reverse Proxy**: Nginx
  - SSL/TLS termination (Let's Encrypt)
  - Load balancing (future)
  - Static file serving

#### CI/CD
- **Version Control**: Git (GitHub)
- **CI/CD**: GitHub Actions
  - Automated testing on push
  - Build Docker images
  - Deploy to VPS via SSH
  - Database migrations
- **Environments**:
  - Development (local)
  - Staging (VPS subdomain)
  - Production (main domain)

### 5.2 Database Schema (High-Level)

**Core Tables:**
- `Users`: User accounts, credentials, profile info
- `Sessions`: Authentication sessions (30-day expiration)
- `GameMechanisms`: Game definitions and rules
- `ScoringCategories`: Categories within each game
- `GameSessions`: Active/completed game instances
- `Players`: Player participation in game sessions
- `Scores`: Individual score entries
- `GameHistory`: Completed games archive

**Social Tables (Phase 2):**
- `Friendships`: Friend relationships
- `FriendRequests`: Pending friend requests
- `Groups`: Group/club definitions
- `GroupMembers`: Group memberships
- `Notifications`: User notifications

**System Tables:**
- `ApprovalQueue`: Pending public game submissions
- `AuditLog`: System activity tracking
- `UserFavorites`: User's favorite games

### 5.3 API Structure

**Authentication Endpoints:**
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/refresh-token`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`

**Game Mechanism Endpoints:**
- `GET /api/games` (public library)
- `GET /api/games/{id}`
- `GET /api/games/search?q={query}`
- `POST /api/games` (create)
- `PUT /api/games/{id}` (update)
- `DELETE /api/games/{id}`
- `POST /api/games/{id}/publish` (submit for approval)
- `GET /api/games/my-games` (user's created games)

**Game Session Endpoints:**
- `POST /api/sessions` (create session)
- `GET /api/sessions/{id}`
- `POST /api/sessions/{id}/join` (join via code)
- `POST /api/sessions/{id}/start`
- `POST /api/sessions/{id}/end`
- `POST /api/sessions/{id}/scores` (submit score)
- `PUT /api/sessions/{id}/scores/{scoreId}` (edit score)
- `DELETE /api/sessions/{id}/players/{playerId}` (remove player)

**User Endpoints:**
- `GET /api/users/me` (current user profile)
- `PUT /api/users/me` (update profile)
- `DELETE /api/users/me` (delete account)
- `GET /api/users/me/history` (game history)
- `GET /api/users/me/favorites`
- `POST /api/users/me/favorites/{gameId}`
- `GET /api/users/me/export-data` (GDPR)

**Admin Endpoints:**
- `GET /api/admin/approval-queue`
- `POST /api/admin/games/{id}/approve`
- `POST /api/admin/games/{id}/reject`

**SignalR Hubs:**
- `GameHub`: Real-time game session updates
  - `JoinGame(sessionId)`
  - `LeaveGame(sessionId)`
  - `ScoreUpdated(playerId, score)`
  - `RoundAdvanced(roundNumber)`
  - `GameEnded()`

### 5.4 Security Considerations

**Authentication:**
- Password hashing with strong algorithm (PBKDF2/bcrypt)
- JWT tokens with appropriate expiration
- Refresh token rotation
- Secure cookie flags (HttpOnly, Secure, SameSite)
- Rate limiting on auth endpoints

**Authorization:**
- Role-based access control (User, Admin)
- Claim-based authorization for specific permissions
- Session ownership verification
- Private game access control

**Data Protection:**
- HTTPS only (redirect HTTP to HTTPS)
- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- XSS prevention (output encoding)
- CSRF protection
- Rate limiting on API endpoints

**Privacy:**
- GDPR compliance:
  - Data export functionality
  - Right to deletion
  - Clear consent mechanisms
  - Privacy policy
- User data encryption at rest (future)
- Minimal data collection principle

**Content Moderation:**
- Terms of Service enforcement
- Manual approval for public games
- Report mechanism for inappropriate content (future)
- Profanity filter for user-generated content

### 5.5 Scalability & Performance

**Database Optimization:**
- Proper indexing on frequently queried fields
- Connection pooling
- Query optimization
- Pagination for large result sets
- Caching strategy (Redis, future)

**API Performance:**
- Response caching where appropriate
- Compression (gzip/brotli)
- CDN for static assets (future)
- Database query optimization
- Async/await throughout

**Real-Time Performance:**
- SignalR scale-out with Redis backplane (future)
- Connection throttling
- Message batching for high-frequency updates
- Graceful degradation if WebSocket fails

**Storage Constraints:**
- VPS has 200GB limit (shared with other apps)
- Image compression and resizing
- File size limits (avatars: 2MB, game covers: 5MB)
- Cleanup of abandoned sessions
- Archive old game sessions (compress/move to cold storage)

**Monitoring:**
- Application logging (Serilog)
- Performance metrics
- Error tracking
- Database query monitoring
- Storage usage tracking

---

## 6. User Experience & Design

### 6.1 Design Principles
- **Simple**: Clean interfaces, no clutter
- **Gamified**: Fun, playful elements throughout
- **Colorful**: Vibrant color palette
- **Intuitive**: Self-explanatory navigation
- **Responsive**: Works on all screen sizes
- **Accessible**: Prepared for future accessibility features

### 6.2 Color Scheme & Branding
*To be determined by UI expert:*
- Primary color palette
- Secondary/accent colors
- Typography (fonts for headings, body)
- Logo design
- Icon style
- Illustration style

### 6.3 Key UI Considerations

**Navigation:**
- Bottom tab bar (mobile) / Side nav (web)
- Clear hierarchy
- Breadcrumb trails for deep navigation
- Back button behavior

**Animations:**
- Playful transitions between screens
- Score update animations (numbers counting up)
- Celebration animations (winner announcement)
- Loading states (fun loading animations, not just spinners)
- Micro-interactions (button presses, swipes)

**Dark Mode:**
- System preference detection
- Manual toggle
- Appropriate color adjustments
- High contrast preservation

**Feedback:**
- Toast messages for actions
- Loading indicators
- Error messages (friendly, helpful)
- Success confirmations
- Haptic feedback on mobile

**Offline Indicators:**
- Clear indication when offline
- Pending sync indicators
- What works offline vs requires connection

### 6.4 Accessibility Preparation
*Not implemented initially, but code should be structured to easily add:*
- Screen reader support (semantic HTML, ARIA labels)
- Keyboard navigation
- Color contrast compliance (WCAG AA)
- Font size adjustments
- Colorblind modes
- Reduced motion option

### 6.5 Localization Preparation
- English only initially
- All user-facing strings in resource files (not hardcoded)
- Date/time formatting infrastructure
- Number formatting infrastructure
- UTF-8 support for future languages

---

## 7. Notifications

### 7.1 Notification Types

**Push Notifications (Mobile):**
- Friend request received
- Friend request accepted
- Game invitation received
- Game starting soon (if accepted invitation)

**Email Notifications:**
- Welcome email (registration)
- Email verification
- Password reset
- Friend request received (if push disabled)
- Game invitation (if push disabled)
- Public game mechanism approved/rejected
- Weekly summary (optional, future)

### 7.2 Notification Preferences
- Enable/disable push notifications
- Enable/disable email notifications
- Per-type granularity (can disable invites but keep friend requests)

### 7.3 Implementation
- Push: Firebase Cloud Messaging (FCM) for Android, Apple Push Notification Service (APNS) for iOS
- Email: SendGrid, Mailgun, or similar (free tier)
- In-app notification center (future)

---

## 8. Testing Strategy

### 8.1 Testing Approach
Given the vertical, feature-by-feature implementation approach:

**Per-Feature Testing:**
- Unit tests for business logic
- Integration tests for API endpoints
- Database integration tests
- SignalR hub tests
- UI/E2E tests for critical flows

**Test Coverage Goals:**
- Backend: 80%+ code coverage
- Critical paths: 100% coverage
- API endpoints: Full integration test suite
- SignalR: Connection and message tests

### 8.2 Test Types

**Unit Tests:**
- Service layer logic
- Validation rules
- Calculation engines (scoring formulas)
- Helper/utility functions

**Integration Tests:**
- API endpoints with test database
- Authentication flows
- Database operations
- External service integrations

**E2E Tests (Playwright/Appium):**
- User registration and login
- Creating a game mechanism
- Hosting and joining a session
- Scoring during active game
- Viewing game history

**Performance Tests:**
- Load testing API endpoints
- Concurrent SignalR connections
- Database query performance
- Large game sessions (10+ players)

**Manual Testing Checklist:**
- Each feature tested on iOS
- Each feature tested on Android
- Each feature tested on web/PWA
- Dark mode verification
- Offline mode verification
- Multi-device sync verification

---

## 9. Development Phases & Milestones

### 9.1 Implementation Strategy
**Vertical Slices**: Implement each feature from database to UI, test thoroughly, before moving to next feature.

### Phase 0: Project Setup & Infrastructure
**Duration**: 1-2 weeks

**Tasks:**
- Initialize Git repository
- Set up solution structure (.NET MAUI + Blazor + API)
- Configure PostgreSQL database
- Create base entity models
- Set up Entity Framework Core
- Configure Docker containers
- Set up GitHub Actions CI/CD pipeline
- Configure deployment to VPS
- Set up SSL certificates
- Create base API project with Swagger
- Set up logging infrastructure
- Create development/staging/production environments

**Deliverable**: Empty application that deploys successfully

---

### Phase 1: Authentication & User Management
**Duration**: 2-3 weeks

**Database:**
- Users table
- Sessions table
- Email verification tokens
- Password reset tokens

**Backend:**
- User registration endpoint
- Login/logout endpoints
- Email verification flow
- Password reset flow
- Session management (30-day expiration)
- JWT token generation/validation
- User profile endpoints

**Frontend:**
- Registration screen
- Login screen
- Password reset flow
- Profile screen
- Account settings

**Testing:**
- Unit tests for auth logic
- Integration tests for all endpoints
- E2E test: Complete registration to login flow

**Milestone**: Users can register, verify email, log in, and manage their profile

---

### Phase 2: Game Mechanism Creation (Private Only)
**Duration**: 3-4 weeks

**Database:**
- GameMechanisms table
- ScoringCategories table
- Game templates table

**Backend:**
- CRUD endpoints for game mechanisms
- Validation logic for game rules
- Template system
- Game mechanism search (basic)

**Frontend:**
- Guided wizard for creating games (all 6 phases)
- Template selection
- Game preview
- My games list
- Edit/delete games

**Testing:**
- Unit tests for validation logic
- Integration tests for CRUD operations
- E2E test: Create game with various scoring types
- Template system validation

**Milestone**: Users can create and manage custom game mechanisms (private only)

---

### Phase 3: Active Game Sessions (Core Functionality)
**Duration**: 4-5 weeks

**Database:**
- GameSessions table
- Players table
- Scores table
- RoundData table

**Backend:**
- Session CRUD endpoints
- Join code generation
- SignalR hub implementation
- Real-time score synchronization
- Session state management
- Player management

**Frontend:**
- Create session screen
- Join session (code, QR, link)
- Lobby (waiting for players)
- Active game screen
  - Live leaderboard
  - Score entry interface (dynamic based on game mechanism)
  - Round tracker
  - Timer
- Host controls
- Score editing

**Testing:**
- SignalR connection tests
- Multi-client synchronization tests
- Score calculation tests
- E2E test: Complete game session from create to end
- Offline mode tests
- Reconnection tests

**Milestone**: Users can host/join games, score in real-time across multiple devices

---

### Phase 4: Post-Game & History
**Duration**: 2-3 weeks

**Database:**
- GameHistory table (or repurpose completed GameSessions)
- GameHistoryStats table

**Backend:**
- End game logic
- Save to history
- History retrieval endpoints
- Filtering/pagination
- Share URL generation

**Frontend:**
- End game screen with final standings
- Winner celebration
- Share options (screenshot, social media)
- Rematch functionality
- Game history list
- History detail view
- Filters and search

**Testing:**
- History retrieval tests
- Share functionality tests
- E2E test: Complete game and verify history

**Milestone**: Completed games are saved and viewable in history

---

### Phase 5: Public Game Library & Approval System
**Duration**: 2-3 weeks

**Database:**
- ApprovalQueue table
- GameRatings table

**Backend:**
- Public game search endpoint
- Publish game endpoint
- Admin approval/rejection endpoints
- Notification system (email for approval status)

**Frontend:**
- Browse public games
- Search games
- Game detail view (public)
- Submit game for approval
- Admin panel for approval queue
- Approval notifications

**Testing:**
- Search functionality tests
- Approval workflow tests
- E2E test: Submit game, approve, verify in public library

**Milestone**: Public game library with curated content

---

### Phase 6: Favorites & User Experience Polish
**Duration**: 1-2 weeks

**Database:**
- UserFavorites table

**Backend:**
- Favorites endpoints
- Offline caching support

**Frontend:**
- Favorite/unfavorite games
- Favorites list
- Quick access from home screen
- Offline favorite games support

**Testing:**
- Favorites functionality tests
- Offline access tests

**Milestone**: MVP Complete - Core application is fully functional

---

### Phase 7 (Post-MVP): Friends System
**Duration**: 3-4 weeks

**Database:**
- Friendships table
- FriendRequests table
- Notifications table

**Backend:**
- Friend search endpoint
- Friend request endpoints
- Accept/decline/remove friend
- Friend list endpoint
- Friend invite code generation
- Push notification integration

**Frontend:**
- Add friend (search, QR, invite code)
- Friend requests screen
- Friend list
- Invite friend to game
- Push notification handling

**Testing:**
- Friend relationship tests
- Notification delivery tests
- E2E test: Full friend lifecycle

**Milestone**: Social features - Friends system complete

---

### Phase 8 (Post-MVP): Statistics & Analytics
**Duration**: 3-4 weeks

**Database:**
- Aggregated statistics tables
- Statistics calculation views/procedures

**Backend:**
- Statistics calculation services
- Personal stats endpoints
- Friend comparison endpoints
- Game-specific stats
- Data aggregation jobs

**Frontend:**
- Personal stats dashboard
- Charts and visualizations
- Friend leaderboards
- Game-specific insights

**Testing:**
- Statistics calculation accuracy tests
- Performance tests for analytics queries

**Milestone**: Analytics features complete

---

### Phase 9 (Post-MVP): Groups & Privacy
**Duration**: 2-3 weeks

**Database:**
- Groups table
- GroupMembers table
- PrivacySettings table

**Backend:**
- Group CRUD endpoints
- Group invitation system
- Privacy settings endpoints

**Frontend:**
- Create/manage groups
- Group game sessions
- Group leaderboards
- Privacy settings screen

**Testing:**
- Group functionality tests
- Privacy enforcement tests

**Milestone**: Social features complete

---

### Phase 10 (Future): Achievements & Badges
**Duration**: TBD

*Design and implement achievements system*

---

## 10. Deployment & Operations

### 10.1 Deployment Process

**Infrastructure Setup:**
1. Provision Hostinger VPS
2. Install Docker and Docker Compose
3. Configure Nginx reverse proxy
4. Set up SSL with Let's Encrypt
5. Configure firewall (UFW)
6. Set up PostgreSQL container with persistent volume
7. Configure backup strategy

**Application Deployment:**
1. GitHub Actions triggers on push to main branch
2. Run automated tests
3. Build Docker images (API, web)
4. Push images to Docker registry (GitHub Container Registry)
5. SSH into VPS
6. Pull latest images
7. Run database migrations
8. Rolling restart of containers (zero downtime)
9. Health check verification
10. Rollback on failure

**Environment Variables:**
- Database connection strings
- JWT secret keys
- Email service API keys
- Push notification keys
- File storage paths
- SignalR configuration

### 10.2 Monitoring & Maintenance

**Logging:**
- Structured logging with Serilog
- Log levels: Debug (dev only), Info, Warning, Error, Critical
- Log aggregation (consider free tier of Seq or similar)
- Separate logs for API, SignalR, background jobs

**Monitoring:**
- Application health checks
- Database performance monitoring
- Disk usage alerts (important with 200GB limit)
- Memory/CPU usage tracking
- SignalR connection monitoring
- API response time tracking

**Backups:**
- Daily PostgreSQL backups
- Retention: 7 daily, 4 weekly, 12 monthly
- Backup to separate location (off-VPS)
- Test restore procedure regularly

**Maintenance:**
- Database maintenance (vacuum, analyze)
- Log rotation
- Storage cleanup (old temporary files)
- Security updates
- Dependency updates

### 10.3 Disaster Recovery
- Document restore procedures
- Off-site backups
- Database restore testing
- Emergency contact procedures
- Service status page

---

## 11. Legal & Compliance

### 11.1 Terms of Service
Users must agree to ToS that covers:
- Acceptable use policy
- User-generated content guidelines
- Intellectual property (who owns created games)
- Liability limitations
- Dispute resolution
- Account termination conditions
- Modification of terms

### 11.2 Privacy Policy
- Data collection practices
- Data usage and retention
- Third-party services (analytics, notifications)
- User rights (access, deletion, export)
- Cookie policy
- Children's privacy (COPPA compliance if applicable)

### 11.3 GDPR Compliance
- Data export functionality
- Right to deletion (account + all data)
- Data processing transparency
- Consent mechanisms
- Data breach notification procedures
- Privacy by design principles

### 11.4 Content Moderation
- Manual approval for public games
- User reporting mechanism (future)
- Content guidelines (no offensive names, descriptions)
- Moderator actions (remove content, ban users)

### 11.5 Intellectual Property
- Board game names/trademarks (user responsibility to verify)
- User-created content licensing
- Copyright infringement policy (DMCA if applicable)

---

## 12. Success Metrics (KPIs)

### 12.1 User Metrics
- Total registered users
- Active users (DAU, WAU, MAU)
- Retention rate (1-day, 7-day, 30-day)
- Registration completion rate
- Session duration

### 12.2 Engagement Metrics
- Games played per user
- Average game session length
- Game mechanisms created
- Public vs private games ratio
- Favorite games per user
- Return play rate (same game played again)

### 12.3 Social Metrics (Post-MVP)
- Friend connections per user
- Group formation rate
- Friend invitations sent
- Social game sessions (with friends) vs solo

### 12.4 Content Metrics
- Total game mechanisms in library
- Submission to approval ratio
- Rejection reasons
- Most popular games
- Game ratings distribution

### 12.5 Technical Metrics
- API response times (p50, p95, p99)
- Error rates
- SignalR connection success rate
- Offline mode usage
- App crash rate
- Database query performance

---

## 13. Future Considerations

### 13.1 Potential Future Features
- **AI Suggestions**: Recommend games based on play history
- **Tournaments**: Bracket-style competitions
- **Leagues**: Season-long competition tracking
- **Game Designer Tools**: Advanced formula builders
- **Video/Voice Chat**: Integrate communication for remote play
- **Marketplace**: Paid premium game mechanisms (monetization)
- **Integration with BoardGameGeek**: Import game data
- **Smart Home Integration**: Alexa/Google Home for voice scoring
- **Wearables**: Apple Watch/Wear OS app for quick scoring
- **Streaming Integration**: Twitch/YouTube streaming overlay

### 13.2 Scaling Considerations
- Multi-region deployment
- CDN for global performance
- Redis caching layer
- Read replicas for database
- Microservices architecture (if needed)
- Kubernetes orchestration (if scale demands)

### 13.3 Monetization (If Pursued)
- Premium subscription:
  - Unlimited private games
  - Advanced analytics
  - Custom themes
  - Ad-free experience
  - Priority support
- One-time purchases for premium game packs
- Creator tips/donations
- Enterprise licensing (for game cafes/stores)

---

## 14. Risks & Mitigation

### 14.1 Technical Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| VPS storage limit reached | High | Medium | Monitor usage, implement cleanup, plan migration to cloud storage |
| SignalR performance issues | High | Low | Load testing, connection limits, scale-out planning |
| Database performance degradation | High | Medium | Proper indexing, query optimization, monitoring |
| Real-time sync conflicts | Medium | Medium | Conflict resolution logic, last-write-wins with timestamps |
| Third-party service outages | Medium | Low | Graceful degradation, retry logic, fallback options |

### 14.2 Business Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Low user adoption | High | Medium | Focus on quality, user feedback, iterative improvements |
| Manual approval bottleneck | Medium | High | Clear approval criteria, quick turnaround, consider semi-automation |
| Abuse/spam content | Medium | Medium | Rate limiting, reporting mechanism, automated filters |
| Trademark issues | Medium | Low | User responsibility clause in ToS, DMCA policy |

### 14.3 Resource Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Solo development bandwidth | High | High | Phased approach, focus on MVP, avoid scope creep |
| Long development timeline | Medium | Medium | Clear milestones, realistic estimates, vertical slices |
| Burnout | High | Medium | Sustainable pace, celebrate milestones, take breaks |

---

## 15. Open Questions & Decisions Needed

### 15.1 Design Decisions
- [ ] Finalize color palette and branding
- [ ] Logo design
- [ ] Icon set selection
- [ ] Animation style guide
- [ ] Sound effects (celebration, notifications)

### 15.2 Technical Decisions
- [ ] Push notification service (FCM only, or also APNS directly?)
- [ ] Email service provider (SendGrid vs Mailgun vs MailerSend)
- [ ] Image storage: filesystem vs Cloudflare R2
- [ ] Analytics service (self-hosted vs third-party)
- [ ] Error tracking service (Sentry free tier?)

### 15.3 Business Decisions
- [ ] Subdomain structure (api.buzigi.com, scorable.buzigi.com, or scorable.buzigi.com/api)
- [ ] Social media presence (Twitter, Instagram, Reddit)
- [ ] Community building strategy
- [ ] Beta testing program

### 15.4 Feature Clarifications
- [ ] Maximum number of players per game session
- [ ] Maximum number of scoring categories per game
- [ ] Timeout duration for inactive sessions
- [ ] Data retention policy for old game sessions
- [ ] Achievement system design (when implemented)

---

## 16. Appendices

### 16.1 Glossary
- **Game Mechanism**: The scoring rules and structure for a specific board game
- **Game Session**: An active or completed instance of playing a game
- **Host**: The user who creates a game session
- **Join Code**: Alphanumeric code used to join a game session
- **Scoring Category**: A component of a game's scoring system (e.g., "Victory Points")
- **Template**: Pre-configured game structure for common scoring patterns
- **Round**: A segment of gameplay in multi-round games

### 16.2 References
- ASP.NET Core Documentation: https://docs.microsoft.com/aspnet/core
- .NET MAUI Documentation: https://docs.microsoft.com/dotnet/maui
- Blazor Documentation: https://docs.microsoft.com/aspnet/core/blazor
- SignalR Documentation: https://docs.microsoft.com/aspnet/core/signalr
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- BoardGameGeek (research): https://boardgamegeek.com

### 16.3 Revision History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-05 | Developer | Initial specifications document |

---

## 17. Document Approval

This specifications document represents the complete requirements for the Scorable application as of November 5, 2025. Development will proceed in vertical slices as outlined in Phase 0-10, with each feature fully implemented and tested before moving to the next.

**Next Steps:**
1. Review and approve this specifications document
2. Begin Phase 0: Project Setup & Infrastructure
3. Establish regular progress check-ins
4. Set up project management/tracking system

---

*End of Specifications Document*
