# BloodLink Mobile

A cross-platform mobile application designed to connect blood donors with recipients, facilitate blood donation requests, and enable real-time communication.

## Project Status

Currently under active development, with planned improvements to architecture, geospatial matching, database security, and performance.

## Features

- User authentication and registration
- Donor and recipient profiles
- Blood donation requests
- Emergency request creation
- Blood type filtering
- Donor responses
- Real-time messaging
- Request and response history
- Device geolocation
- Blood compatibility reference
- Notification preferences
- Donor verification prototype
- Rewards and achievements prototype

## Technology Stack

| Technology | Purpose |
|---|---|
| React Native | Mobile development |
| Expo | Development environment |
| TypeScript | Type safety |
| Supabase | Backend services |
| PostgreSQL | Relational database |
| Supabase Auth | Authentication |
| Supabase Realtime | Real-time communication |
| React Navigation | Application navigation |
| AsyncStorage | Local persistence |
| Expo Location | Geolocation |
| React Native Maps | Interactive maps |
| Expo Notifications | Notification integration |

## Current Architecture

```mermaid
flowchart TD
    U[Mobile User] --> A[React Native Application]
    A --> N[React Navigation]
    N --> S[Application Screens]
    S --> C[Supabase Client]
    S --> L[Expo Native Services]
    C --> AUTH[Supabase Auth]
    C --> DB[(PostgreSQL)]
    C --> RT[Supabase Realtime]
    L --> GPS[Device Location]
    L --> PN[Push Token Registration]
    L --> IP[Image Picker]
```

## Application Navigation

```mermaid
flowchart TD
    A[Application] --> B[Splash Screen]
    B --> C{Onboarding Completed?}
    C -->|No| D[Onboarding]
    C -->|Yes| E{Authenticated?}
    D --> E
    E -->|No| F[Authentication]
    E -->|Yes| G{Profile Exists?}
    F --> G
    G -->|No| H[Profile Setup]
    G -->|Yes| I[Main Navigation]
    I --> J[Home]
    I --> K[Explore]
    I --> L[Requests]
    I --> M[Messages]
    I --> N[Profile]
    J --> O[Create Request]
    J --> P[Emergency Request]
    K --> Q[Interactive Map]
    K --> R[Blood Compatibility]
    L --> S[Request History]
    M --> T[Real-Time Chat]
    N --> V[Donor Verification]
    N --> W[Rewards]
    N --> X[Notification Settings]
```

## Logical Database Model

The following diagram represents relationships inferred from the application queries. Database constraints and security policies require verification against the deployed Supabase schema.

```mermaid
erDiagram
    PROFILES ||--o{ BLOOD_REQUESTS : creates
    PROFILES ||--o{ BLOOD_REQUEST_RESPONSES : submits
    BLOOD_REQUESTS ||--o{ BLOOD_REQUEST_RESPONSES : receives
    PROFILES ||--o{ MESSAGES : sends
    PROFILES ||--o{ MESSAGES : receives
    PROFILES ||--o{ DONOR_VERIFICATIONS : requests

    PROFILES {
        uuid id
        string full_name
        string phone
        string blood_type
        string city
        string role
        boolean available_to_donate
    }

    BLOOD_REQUESTS {
        uuid id
        uuid user_id
        string blood_type
        string location
        string message
        string urgency
        string status
        boolean is_emergency
        timestamp created_at
    }

    BLOOD_REQUEST_RESPONSES {
        uuid request_id
        uuid donor_id
        string message
        timestamp created_at
    }

    MESSAGES {
        uuid id
        uuid sender_id
        uuid receiver_id
        string message
        timestamp created_at
    }

    DONOR_VERIFICATIONS {
        uuid user_id
        string status
        boolean documents_uploaded
        timestamp submitted_at
    }
```

## Real-Time Messaging

```mermaid
sequenceDiagram
    participant A as Sender
    participant DB as Supabase PostgreSQL
    participant RT as Supabase Realtime
    participant B as Recipient

    B->>RT: Subscribe to message inserts
    A->>DB: Insert message
    DB-->>A: Confirm insertion
    DB->>RT: Database change event
    RT-->>B: New message event
    B->>B: Filter conversation and update UI
```

## Planned Architecture

The next development phase introduces separation of concerns, centralized server-state management, optimized database queries, and server-side business logic.

```mermaid
flowchart TD
    A[React Native Screens] --> B[Reusable Components]
    A --> C[Custom Hooks]
    C --> D[TanStack Query]
    C --> E[Authentication Context]
    D --> F[Service Layer]
    F --> G[Supabase Client]
    G --> H[Supabase Auth]
    G --> I[(PostgreSQL)]
    G --> J[Supabase Realtime]
    G --> K[Supabase Edge Functions]
    I --> L[PostGIS Spatial Queries]
    I --> M[Database Functions]
    I --> N[Row Level Security]
    K --> O[Expo Push Notification API]
```

## Planned Donor Matching

The proposed matching system will filter and prioritize potential donor matches using blood group, geographic distance, availability, and request urgency.

```mermaid
flowchart TD
    A[Blood Donation Request] --> B[Identify Potential Blood Group Matches]
    B --> C[Filter Available Donors]
    C --> D[Calculate Geographic Distance]
    D --> E[Apply Search Radius]
    E --> F[Rank Potential Matches]
    F --> G[Return Prioritized Results]
```

Matching results are intended for coordination purposes only. Medical eligibility and transfusion compatibility must be confirmed by qualified healthcare professionals.

## Planned Emergency Notification Workflow

```mermaid
sequenceDiagram
    participant U as Requester
    participant DB as Supabase
    participant EF as Edge Function
    participant PN as Expo Push API
    participant D as Donor

    U->>DB: Create emergency request
    DB->>EF: Trigger notification workflow
    EF->>DB: Find potential nearby donors
    DB-->>EF: Matching donors and device tokens
    EF->>PN: Send push notifications
    PN-->>D: Receive notification
```

## Project Structure

    blood-link-mobile/
    ├── assets/
    ├── components/
    ├── lib/
    │   ├── supabase.ts
    │   └── notifications.ts
    ├── screens/
    ├── types/
    ├── App.tsx
    ├── app.config.js
    ├── package.json
    └── README.md

## Getting Started

### Prerequisites

- Node.js
- npm
- Expo-compatible development environment
- Supabase project
- Google Maps API key

### Installation

    npm install

Create a `.env` file in the project root:

    EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
    EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
    EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

Only use a public client key for Supabase. Never expose a service-role key in the mobile application.

Start the application:

    npm start

### Available Scripts

| Command | Description |
|---|---|
| npm start | Start Expo development server |
| npm run android | Start Android application |
| npm run ios | Start iOS application |
| npm run web | Start web development mode |

The Supabase database must be configured separately. Database migrations and security policies are not yet included in this repository.

## Known Limitations

- Map request markers currently use simulated coordinates.
- Emergency notification delivery is not yet implemented.
- Donor verification currently records submission status without uploading documents.
- Rewards and achievements currently use demonstration data.
- Notification preferences are stored locally.
- Database setup scripts are not yet included.
- Automated testing is not yet implemented.

This application is a development prototype and is not intended for real medical emergencies or clinical decision-making.

## Development Roadmap

### Phase 1 — Database and Security

- [ ] Export Supabase database schema
- [ ] Review Row Level Security policies
- [ ] Add database constraints and indexes
- [ ] Generate TypeScript database types

### Phase 2 — Application Architecture

- [ ] Introduce dedicated service layer
- [ ] Introduce reusable custom hooks
- [ ] Integrate TanStack Query
- [ ] Improve TypeScript type safety
- [ ] Separate business logic from screen components

### Phase 3 — Geospatial Matching

- [ ] Replace simulated coordinates with real locations
- [ ] Integrate PostGIS
- [ ] Implement distance-based filtering
- [ ] Implement donor matching and ranking

### Phase 4 — Performance

- [ ] Implement message pagination
- [ ] Optimize real-time subscriptions
- [ ] Prevent duplicate messages
- [ ] Optimize database queries
- [ ] Introduce centralized caching

### Phase 5 — Feature Completion

- [ ] Implement emergency push notification delivery
- [ ] Complete donor verification workflow
- [ ] Implement dynamic achievements
- [ ] Integrate notification preferences

### Phase 6 — Final Release

- [ ] Add unit tests
- [ ] Add integration tests
- [ ] Verify application workflows
- [ ] Update technical documentation
- [ ] Publish final release

## Author

Developed by Zakaria.

GitHub: https://github.com/iamzakariaaa
