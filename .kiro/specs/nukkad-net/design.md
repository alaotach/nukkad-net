# Design Document: Nukkad Net

## Overview

Nukkad Net is a hyper-local community operating system that unifies fragmented social and event platforms into a single, voice-first accessible application. The system is designed specifically for the Indian market (Bharat) with support for Hindi, Hinglish, and English, prioritizing accessibility for users with varying levels of digital literacy.

The architecture follows a microservices pattern with specialized services for AI/ML operations, real-time chat, event management, and marketplace functionality. The system leverages Graph Neural Networks for personalized recommendations and uses a hybrid database approach combining PostgreSQL for transactional data and Neo4j for social graph relationships.

### Key Design Principles

1. **Voice-First Accessibility**: All core features accessible via voice commands in Hindi/Hinglish
2. **Hyper-Local Focus**: Location-aware features optimized for neighborhood-level communities
3. **Scalable Architecture**: Microservices design supporting horizontal scaling
4. **Real-Time Communication**: WebSocket-based chat with Elixir for concurrency
5. **AI-Powered Intelligence**: ML models for recommendations, transcription, and content generation
6. **Offline-First Mobile**: Progressive enhancement with offline capability

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[Mobile App - Flutter/React Native]
        Web[Web App - React]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway - Kong/AWS API Gateway]
    end
    
    subgraph "Service Layer"
        Auth[Auth Service - Node.js]
        User[User Service - Node.js]
        Community[Community Service - Node.js]
        Event[Event Service - Node.js]
        Chat[Chat Service - Elixir]
        AI[AI Service - FastAPI]
        Venue[Venue Service - Node.js]
        Payment[Payment Service - Node.js]
    end
    
    subgraph "AI/ML Layer"
        Bedrock[AWS Bedrock - Claude/Llama]
        Transcribe[AWS Transcribe]
        Polly[AWS Polly]
        GNN[Graph Neural Network - PyTorch]
    end
    
    subgraph "Data Layer"
        Postgres[(PostgreSQL)]
        Neo4j[(Neo4j Graph DB)]
        Vector[(Pinecone/Milvus Vector DB)]
        Redis[(Redis Cache)]
        S3[S3 Storage]
    end
    
    Mobile --> Gateway
    Web --> Gateway
    Gateway --> Auth
    Gateway --> User
    Gateway --> Community
    Gateway --> Event
    Gateway --> Chat
    Gateway --> AI
    Gateway --> Venue
    Gateway --> Payment
    
    AI --> Bedrock
    AI --> Transcribe
    AI --> Polly
    AI --> GNN
    AI --> Vector
    
    Auth --> Postgres
    User --> Postgres
    User --> Neo4j
    Community --> Postgres
    Community --> Neo4j
    Event --> Postgres
    Chat --> Postgres
    Chat --> Redis
    Venue --> Postgres
    Payment --> Postgres
    
    Event --> S3
    User --> S3
```


### Service Responsibilities

**Auth Service**
- User authentication and authorization
- JWT token generation and validation
- Email verification for Campus Wall access
- Role-based access control (RBAC)

**User Service**
- User profile management
- POAP storage and display
- Notification preferences
- Privacy settings

**Community Service**
- Chaupal creation and management
- Channel management (Main_Stage, Tree_Shade, Breakout_Circles)
- Member management and roles
- Campus Wall and sub-community hierarchies

**Event Service**
- Event creation and management
- Dynamic landing page generation
- QR code generation and validation
- Check-in tracking
- POAP issuance
- Analytics dashboard

**Chat Service (Elixir)**
- Real-time message delivery via WebSockets
- Voice note storage and retrieval
- Threaded discussions (Breakout_Circles)
- Message history and search
- Presence tracking

**AI Service (FastAPI)**
- Voice transcription orchestration
- Text-to-speech generation
- Event poster generation
- Venue matchmaking
- Vibe Check recommendation engine
- Multi-language translation

**Venue Service**
- Venue listing management
- Availability calendar
- Booking request handling
- Venue search and filtering

**Payment Service**
- Ticket purchase processing
- Venue booking payments
- Refund handling
- Payment gateway integration (Razorpay/Stripe)

## Components and Interfaces

### 1. Nikki AI - Voice Assistant

**Components:**
- Voice Input Handler
- Transcription Service Adapter
- Natural Language Understanding (NLU) Engine
- Response Generator
- Text-to-Speech Adapter

**Interfaces:**

```typescript
interface VoiceQuery {
  audioData: Buffer;
  language: 'hi' | 'en' | 'hi-en'; // Hindi, English, Hinglish
  userId: string;
  context?: ConversationContext;
}

interface TranscriptionResult {
  text: string;
  confidence: number;
  language: string;
  duration: number;
}

interface NikkiResponse {
  textResponse: string;
  audioResponse: Buffer;
  actionType: 'search' | 'create_event' | 'navigate' | 'info';
  data?: any;
}

interface EventCreationRequest {
  title: string;
  description: string;
  datetime: Date;
  venueRequirements?: VenueRequirements;
  language: string;
}

interface VenueRequirements {
  capacity: number;
  location: GeoPoint;
  amenities: string[];
  budget: number;
}
```

**Voice Processing Flow:**
1. Capture audio input from user
2. Send to AWS Transcribe for speech-to-text
3. Detect language (Hindi/English/Hinglish)
4. Process through NLU to extract intent and entities
5. Execute appropriate action (search, create, navigate)
6. Generate response text
7. Convert to speech using AWS Polly
8. Return audio and text response

### 2. Vibe Check Recommendation Engine

**Components:**
- Graph Neural Network Model
- Feature Extractor
- Recommendation Ranker
- Feedback Loop Processor

**Graph Structure:**
```
Nodes: Users, Events, Chaupals, Venues, Tags
Edges: 
  - User -> Event (attended, saved, viewed)
  - User -> Chaupal (member, admin)
  - User -> User (follows, connected)
  - Event -> Venue (hosted_at)
  - Event -> Tag (tagged_with)
  - Chaupal -> Event (hosts)
```

**Interfaces:**

```typescript
interface UserNode {
  id: string;
  features: {
    interests: string[];
    activityLevel: number;
    preferredLanguage: string;
    location: GeoPoint;
  };
}

interface EventNode {
  id: string;
  features: {
    category: string;
    tags: string[];
    capacity: number;
    location: GeoPoint;
    datetime: Date;
  };
}

interface RecommendationRequest {
  userId: string;
  limit: number;
  filters?: {
    location?: GeoPoint;
    radius?: number;
    categories?: string[];
    dateRange?: DateRange;
  };
}

interface RecommendationResult {
  eventId: string;
  score: number;
  explanation: string;
  reasons: string[];
}
```

**GNN Architecture:**
- 3-layer Graph Convolutional Network (GCN)
- Node embeddings: 128 dimensions
- Training: Mini-batch sampling with negative sampling
- Update frequency: Daily batch training + online updates for new interactions
- Inference: Real-time scoring using cached embeddings

### 3. Chaupal Chat System

**Components:**
- WebSocket Connection Manager
- Message Router
- Thread Manager
- Voice Note Handler
- Notification Dispatcher

**Interfaces:**

```typescript
interface Chaupal {
  id: string;
  name: string;
  type: 'public' | 'private' | 'campus_wall';
  channels: Channel[];
  members: Member[];
  createdBy: string;
  settings: ChaupalSettings;
}

interface Channel {
  id: string;
  chaupalId: string;
  name: string;
  type: 'main_stage' | 'tree_shade' | 'custom';
  permissions: ChannelPermissions;
}

interface Message {
  id: string;
  channelId: string;
  authorId: string;
  content: string;
  type: 'text' | 'voice_note' | 'image' | 'event_link';
  voiceNote?: VoiceNote;
  threadId?: string;
  timestamp: Date;
}

interface VoiceNote {
  audioUrl: string;
  duration: number;
  transcription?: string;
  transcriptionStatus: 'pending' | 'completed' | 'failed';
}

interface BreakoutCircle {
  id: string;
  channelId: string;
  parentMessageId: string;
  topic: string;
  messages: Message[];
  participants: string[];
}
```

**Real-Time Architecture (Elixir):**
- Phoenix Framework with Channels
- GenServer for connection state management
- PubSub for message broadcasting
- Presence for online status tracking
- ETS tables for in-memory message caching


### 4. Campus Wall and Super Communities

**Components:**
- Email Verification Service
- Domain Validator
- Hierarchy Manager
- Access Control Manager

**Interfaces:**

```typescript
interface CampusWall {
  id: string;
  institutionName: string;
  authorizedDomains: string[];
  superNodeId: string;
  subCommunities: SubCommunity[];
  settings: CampusWallSettings;
}

interface SubCommunity {
  id: string;
  parentId: string;
  name: string;
  type: 'club' | 'department' | 'batch' | 'custom';
  architects: string[];
  chaupalId: string;
}

interface EmailVerification {
  userId: string;
  email: string;
  domain: string;
  token: string;
  expiresAt: Date;
  status: 'pending' | 'verified' | 'expired';
}

interface DomainValidationRequest {
  email: string;
  campusWallId: string;
}

interface DomainValidationResult {
  isValid: boolean;
  domain: string;
  campusWallId?: string;
}
```

**Email Verification Flow:**
1. User provides institutional email
2. Extract domain from email
3. Check if domain matches Campus Wall authorized domains
4. Generate verification token (JWT with 24h expiry)
5. Send verification email with link
6. User clicks link, token validated
7. Grant access to Campus Wall and sub-communities

### 5. Event Management System

**Components:**
- Event Creator
- Landing Page Generator
- QR Code Service
- Check-In Manager
- POAP Issuer
- Analytics Engine

**Interfaces:**

```typescript
interface Event {
  id: string;
  title: string;
  description: string;
  descriptionHindi?: string;
  organizerId: string;
  chaupalId?: string;
  datetime: Date;
  duration: number;
  venue?: Venue;
  capacity: number;
  ticketPrice: number;
  currency: 'INR';
  posterUrl: string;
  landingPageUrl: string;
  status: 'draft' | 'pending_approval' | 'published' | 'completed' | 'cancelled';
  registrations: Registration[];
  checkIns: CheckIn[];
}

interface Registration {
  id: string;
  eventId: string;
  userId: string;
  qrCode: string;
  status: 'confirmed' | 'cancelled' | 'refunded';
  purchaseDate: Date;
  amount: number;
}

interface CheckIn {
  id: string;
  registrationId: string;
  eventId: string;
  userId: string;
  timestamp: Date;
  location?: GeoPoint;
}

interface POAP {
  id: string;
  eventId: string;
  userId: string;
  issuedAt: Date;
  design: POAPDesign;
  metadata: {
    eventName: string;
    eventDate: Date;
    venue: string;
  };
}

interface POAPDesign {
  imageUrl: string;
  backgroundColor: string;
  badgeStyle: 'minimal' | 'detailed' | 'certificate';
}

interface LandingPage {
  eventId: string;
  url: string;
  template: 'modern' | 'classic' | 'minimal';
  sections: LandingPageSection[];
}

interface LandingPageSection {
  type: 'hero' | 'details' | 'venue' | 'organizer' | 'registration';
  content: any;
  order: number;
}
```

**QR Code Generation:**
- Format: JWT containing {registrationId, eventId, userId, timestamp}
- Signed with event-specific secret
- Encoded as QR code (PNG, 512x512px)
- Validation: Decode QR → Verify JWT signature → Check registration status

**Landing Page Generation:**
1. Extract event data
2. Select template based on event type
3. Generate hero section with poster
4. Add event details, venue map, organizer info
5. Embed registration form
6. Generate unique URL: `nukkad.net/e/{event-slug}-{short-id}`
7. Cache page for fast loading

### 6. Venue Marketplace

**Components:**
- Venue Listing Manager
- Availability Calendar
- Booking Request Handler
- AI Matchmaking Engine

**Interfaces:**

```typescript
interface Venue {
  id: string;
  name: string;
  partnerId: string;
  location: GeoPoint;
  address: string;
  capacity: number;
  amenities: Amenity[];
  pricing: VenuePricing;
  images: string[];
  availability: AvailabilitySlot[];
  rating: number;
  reviews: Review[];
}

interface Amenity {
  type: 'wifi' | 'projector' | 'sound_system' | 'parking' | 'catering' | 'ac' | 'outdoor';
  available: boolean;
  additionalCost?: number;
}

interface VenuePricing {
  basePrice: number;
  currency: 'INR';
  pricingModel: 'hourly' | 'half_day' | 'full_day';
  minimumBooking: number;
  securityDeposit: number;
}

interface AvailabilitySlot {
  date: Date;
  startTime: string;
  endTime: string;
  status: 'available' | 'booked' | 'blocked';
  bookingId?: string;
}

interface BookingRequest {
  venueId: string;
  eventId: string;
  organizerId: string;
  date: Date;
  startTime: string;
  endTime: string;
  expectedAttendees: number;
  requiredAmenities: string[];
  additionalNotes?: string;
}

interface VenueMatchRequest {
  capacity: number;
  location: GeoPoint;
  radius: number;
  date: Date;
  duration: number;
  budget: number;
  requiredAmenities: string[];
}

interface VenueMatchResult {
  venue: Venue;
  compatibilityScore: number;
  explanation: string;
  tradeoffs?: string[];
  estimatedCost: number;
}
```

**AI Venue Matchmaking Algorithm:**
1. Filter venues by hard constraints (capacity, location radius, availability)
2. Score each venue based on:
   - Amenity match: 30%
   - Price fit: 25%
   - Distance: 20%
   - Rating: 15%
   - Past booking success: 10%
3. Generate explanation for each match
4. Identify tradeoffs for near-matches
5. Return top 5 ranked results


### 7. Sponsor Marketplace

**Components:**
- Sponsor Profile Manager
- Opportunity Matcher
- Communication Facilitator

**Interfaces:**

```typescript
interface Sponsor {
  id: string;
  companyName: string;
  industry: string;
  interests: string[];
  budgetRange: {
    min: number;
    max: number;
    currency: 'INR';
  };
  targetAudience: string[];
  preferredLocations: string[];
  pastSponsorships: Sponsorship[];
}

interface SponsorshipOpportunity {
  eventId: string;
  organizerId: string;
  seekingAmount: number;
  benefits: string[];
  audienceSize: number;
  audienceDemographics: Demographics;
  status: 'open' | 'in_discussion' | 'confirmed' | 'closed';
}

interface Sponsorship {
  id: string;
  sponsorId: string;
  eventId: string;
  amount: number;
  benefits: string[];
  brandingAssets: string[];
  status: 'proposed' | 'confirmed' | 'completed';
  contract?: string;
}
```

## Data Models

### User Data Model

```typescript
interface User {
  id: string;
  email: string;
  phoneNumber?: string;
  passwordHash: string;
  profile: UserProfile;
  role: 'citizen' | 'architect' | 'super_node' | 'controller';
  preferences: UserPreferences;
  verifications: Verification[];
  createdAt: Date;
  lastActive: Date;
}

interface UserProfile {
  name: string;
  displayName?: string;
  avatar?: string;
  bio?: string;
  location?: GeoPoint;
  languages: string[];
  interests: string[];
  poaps: string[];
}

interface UserPreferences {
  language: 'hi' | 'en' | 'hi-en';
  notifications: NotificationPreferences;
  privacy: PrivacySettings;
  accessibility: AccessibilitySettings;
}

interface NotificationPreferences {
  pushEnabled: boolean;
  emailEnabled: boolean;
  eventReminders: boolean;
  communityUpdates: boolean;
  mentions: boolean;
}

interface PrivacySettings {
  profileVisibility: 'public' | 'private' | 'friends';
  showActivity: boolean;
  showPOAPs: boolean;
}

interface AccessibilitySettings {
  screenReaderEnabled: boolean;
  highContrast: boolean;
  fontSize: 'small' | 'medium' | 'large';
}

interface Verification {
  type: 'email' | 'phone' | 'campus_wall';
  value: string;
  verifiedAt: Date;
  campusWallId?: string;
}
```

### Graph Database Schema (Neo4j)

```cypher
// Node Types
(:User {id, name, location})
(:Event {id, title, datetime, location})
(:Chaupal {id, name, type})
(:Venue {id, name, location})
(:Tag {name, category})

// Relationship Types
(:User)-[:ATTENDED {timestamp}]->(:Event)
(:User)-[:SAVED {timestamp}]->(:Event)
(:User)-[:VIEWED {timestamp, duration}]->(:Event)
(:User)-[:MEMBER_OF {joinedAt, role}]->(:Chaupal)
(:User)-[:FOLLOWS {since}]->(:User)
(:User)-[:CONNECTED_TO {strength}]->(:User)
(:Event)-[:HOSTED_AT]->(:Venue)
(:Event)-[:TAGGED_WITH]->(:Tag)
(:Event)-[:ORGANIZED_BY]->(:User)
(:Chaupal)-[:HOSTS]->(:Event)
(:Chaupal)-[:PARENT_OF]->(:Chaupal)
```

### PostgreSQL Schema

**users table:**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone_number VARCHAR(20),
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL,
  profile JSONB,
  preferences JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  last_active TIMESTAMP,
  INDEX idx_email (email),
  INDEX idx_role (role)
);
```

**chaupals table:**
```sql
CREATE TABLE chaupals (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  type VARCHAR(20) NOT NULL,
  created_by UUID REFERENCES users(id),
  settings JSONB,
  member_count INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_type (type),
  INDEX idx_created_by (created_by)
);
```

**events table:**
```sql
CREATE TABLE events (
  id UUID PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  description_hindi TEXT,
  organizer_id UUID REFERENCES users(id),
  chaupal_id UUID REFERENCES chaupals(id),
  datetime TIMESTAMP NOT NULL,
  duration INTEGER,
  venue_id UUID REFERENCES venues(id),
  capacity INTEGER,
  ticket_price DECIMAL(10,2),
  poster_url VARCHAR(500),
  landing_page_url VARCHAR(500),
  status VARCHAR(20) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_datetime (datetime),
  INDEX idx_status (status),
  INDEX idx_organizer (organizer_id),
  INDEX idx_chaupal (chaupal_id)
);
```

**messages table:**
```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY,
  channel_id UUID REFERENCES channels(id),
  author_id UUID REFERENCES users(id),
  content TEXT,
  type VARCHAR(20) NOT NULL,
  voice_note JSONB,
  thread_id UUID,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_channel (channel_id),
  INDEX idx_thread (thread_id),
  INDEX idx_created_at (created_at)
);
```

**registrations table:**
```sql
CREATE TABLE registrations (
  id UUID PRIMARY KEY,
  event_id UUID REFERENCES events(id),
  user_id UUID REFERENCES users(id),
  qr_code TEXT NOT NULL,
  status VARCHAR(20) NOT NULL,
  purchase_date TIMESTAMP DEFAULT NOW(),
  amount DECIMAL(10,2),
  checked_in_at TIMESTAMP,
  UNIQUE(event_id, user_id),
  INDEX idx_event (event_id),
  INDEX idx_user (user_id),
  INDEX idx_qr_code (qr_code)
);
```

**venues table:**
```sql
CREATE TABLE venues (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  partner_id UUID REFERENCES users(id),
  location GEOGRAPHY(POINT),
  address TEXT,
  capacity INTEGER,
  amenities JSONB,
  pricing JSONB,
  images TEXT[],
  rating DECIMAL(3,2),
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_location USING GIST(location),
  INDEX idx_partner (partner_id)
);
```

### Vector Database Schema (Pinecone/Milvus)

**Event Embeddings:**
- Dimension: 768 (from sentence-transformers)
- Metadata: eventId, category, location, datetime, tags
- Used for: Semantic search, similar event recommendations

**User Interest Embeddings:**
- Dimension: 768
- Metadata: userId, interests, activity_level
- Used for: Personalization, user similarity

