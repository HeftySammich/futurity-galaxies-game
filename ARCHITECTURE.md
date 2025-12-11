# Futurity Galaxies - Card Game Architecture

## Overview

A tabletop card game application built for the Futurity Galaxies Hedera NFT project. The system combines a Unity game client with a web-based companion app for deck building, marketplace, and account management.

---

## Tech Stack Recommendation

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Game Client** | Unity (C#) | Cross-platform, excellent 2D/3D support, mature networking |
| **Web Frontend** | Next.js 14 (React) | SSR, API routes, excellent DX, TypeScript support |
| **Backend API** | Node.js + NestJS | Type-safe, scalable, WebSocket support built-in |
| **Real-time** | Socket.io | Reliable real-time for game state sync |
| **Database** | Supabase (PostgreSQL) | Auth, DB, real-time subscriptions, row-level security |
| **Cache/Sessions** | Redis | Fast session management, matchmaking queues |
| **Auth** | Supabase Auth + HashConnect | Traditional auth + Hedera wallet integration |
| **Blockchain** | Hedera SDK | NFT verification, on-chain card ownership |

---

## System Architecture Diagram

```
+-----------------------------------------------------------------------------+
|                              CLIENTS                                         |
+--------------------------------+--------------------------------------------+
|         Unity Game Client      |           Next.js Web App                  |
|  +---------------------------+ |  +--------------------------------------+  |
|  | - Card Battles            | |  | - Deck Builder                       |  |
|  | - Real-time Multiplayer   | |  | - Card Collection Gallery            |  |
|  | - Visual Effects          | |  | - Marketplace                        |  |
|  | - Offline Mode            | |  | - Account Management                 |  |
|  +---------------------------+ |  | - Leaderboards                       |  |
|              |                 |  +--------------------------------------+  |
|              | REST + WebSocket|              | REST + WebSocket            |
+--------------+-----------------+--------------+-----------------------------+
               |                                |
               v                                v
+-----------------------------------------------------------------------------+
|                           API GATEWAY / LOAD BALANCER                        |
+-----------------------------------------------------------------------------+
               |
               v
+-----------------------------------------------------------------------------+
|                              BACKEND SERVICES                                |
+----------------+----------------+----------------+--------------------------+
|  Auth Service  |  Game Service  |  Card Service  |  Matchmaking Service     |
| +-----------+  | +-----------+  | +-----------+  | +----------------------+ |
| | Supabase  |  | | Game Loop |  | | NFT Sync  |  | | Queue Manager        | |
| | Auth      |  | | State Mgmt|  | | Metadata  |  | | ELO/MMR System       | |
| | HashConn. |  | | Validation|  | | Ownership |  | | Lobby System         | |
| +-----------+  | +-----------+  | +-----------+  | +----------------------+ |
+----------------+----------------+----------------+--------------------------+
               |                                |
               v                                v
+-----------------------------------------------------------------------------+
|                              DATA LAYER                                      |
+----------------------------+----------------------+-------------------------+
|    Supabase (Postgres)     |        Redis         |    Hedera Network       |
| +------------------------+ | +------------------+ | +---------------------+ |
| | Users                  | | | Sessions         | | | NFT Token Registry  | |
| | Decks                  | | | Match Queue      | | | Card Ownership      | |
| | Match History          | | | Game State Cache | | | Transaction History | |
| | Leaderboards           | | | Real-time PubSub | | | Smart Contracts     | |
| +------------------------+ | +------------------+ | +---------------------+ |
+----------------------------+----------------------+-------------------------+
```

---

## Project Folder Structure

### Unity Client

```
unity-client/
+-- Assets/
|   +-- Scripts/
|   |   +-- Core/           # GameManager, TurnManager, StateManager
|   |   +-- Cards/          # Card, CardData, CardEffects
|   |   +-- Board/          # BoardManager, Hand, Deck, PlayZone
|   |   +-- Networking/     # NetworkManager, APIClient, WebSocketClient
|   |   +-- UI/             # MainMenuUI, GameUI, DeckSelectUI
|   |   +-- Auth/           # AuthManager, WalletConnector
|   |   +-- Utils/          # Helpers and utilities
|   +-- Prefabs/            # Cards/, UI/, Effects/
|   +-- Scenes/             # MainMenu, Game, DeckBuilder, Loading
|   +-- Resources/          # CardData ScriptableObjects, Config
|   +-- Art/                # Cards/, UI/, Effects/
|   +-- Audio/
+-- Packages/
+-- ProjectSettings/
```

### Web Application (Next.js 14)

```
web-app/
+-- src/
|   +-- app/                    # App Router
|   |   +-- (auth)/             # login/, register/, wallet-connect/
|   |   +-- (dashboard)/        # collection/, deck-builder/, marketplace/, profile/
|   |   +-- api/                # auth/, cards/, decks/, hedera/
|   |   +-- layout.tsx
|   |   +-- page.tsx
|   +-- components/
|   |   +-- ui/                 # Shadcn/ui components
|   |   +-- cards/              # Card display components
|   |   +-- deck/               # Deck builder components
|   |   +-- layout/             # Layout components
|   +-- lib/
|   |   +-- supabase.ts         # Supabase client
|   |   +-- hedera.ts           # Hedera SDK wrapper
|   |   +-- utils.ts
|   +-- hooks/                  # Custom React hooks
|   +-- stores/                 # Zustand: authStore, deckStore, cardStore
|   +-- types/                  # TypeScript types
+-- public/
+-- next.config.js
+-- tailwind.config.js
+-- package.json
```

### Backend (NestJS)

```
backend/
+-- src/
|   +-- modules/
|   |   +-- auth/               # controller, service, strategies/, guards/
|   |   +-- game/               # gateway (WebSocket), service, engines/
|   |   +-- cards/              # controller, service
|   |   +-- decks/              # Deck management
|   |   +-- matchmaking/        # service, queue.service, elo.service
|   |   +-- hedera/             # hedera.service, nft.service, wallet.service
|   |   +-- users/
|   +-- common/                 # decorators/, filters/, interceptors/, pipes/
|   +-- config/
|   +-- app.module.ts
|   +-- main.ts
+-- prisma/
|   +-- schema.prisma
+-- package.json
```

### Shared and Infrastructure

```
shared/                          # Shared between projects
+-- types/                       # card.types.ts, game.types.ts, user.types.ts
+-- constants/                   # game-rules.ts, card-types.ts
+-- utils/                       # validators.ts

infrastructure/                  # DevOps
+-- docker/                      # Dockerfiles, docker-compose.yml
+-- k8s/                         # Kubernetes manifests
+-- terraform/                   # Infrastructure as code

docs/                            # Documentation
+-- game-rules.md
+-- api-reference.md
+-- deployment.md
```

---

## Component Details

### 1. Unity Game Client

| Component | Purpose |
|-----------|---------|
| `GameManager.cs` | Singleton orchestrating game flow, turn phases, win conditions |
| `TurnManager.cs` | Manages turn order, phase transitions, timers |
| `StateManager.cs` | Local game state, syncs with server state |
| `Card.cs` | Card MonoBehaviour - rendering, animations, interactions |
| `CardData.cs` | ScriptableObject defining card stats, effects, artwork |
| `NetworkManager.cs` | WebSocket connection, message serialization |
| `APIClient.cs` | REST API calls (auth, deck loading, match history) |

### 2. Next.js Web Application

| Directory | Purpose |
|-----------|---------|
| `app/(auth)/` | Public authentication pages |
| `app/(dashboard)/` | Protected user dashboard pages |
| `app/api/` | Backend-for-Frontend API routes |
| `components/ui/` | Reusable UI components (shadcn/ui) |
| `stores/` | Zustand stores for client state |
| `lib/supabase.ts` | Supabase client configuration |
| `lib/hedera.ts` | HashConnect wallet integration |

### 3. NestJS Backend

| Module | Purpose |
|--------|---------|
| `auth` | JWT authentication, Hedera wallet verification |
| `game` | WebSocket gateway, game state management, rule validation |
| `cards` | Card metadata, NFT sync from Hedera |
| `decks` | Deck CRUD, validation against game rules |
| `matchmaking` | Queue management, ELO/MMR calculations |
| `hedera` | Hedera SDK integration, NFT ownership verification |

---

## Where State Lives

| State Type | Location | Technology |
|------------|----------|------------|
| **User Profile** | Database | Supabase PostgreSQL |
| **Card Ownership** | Blockchain + Cache | Hedera + Redis |
| **Deck Configurations** | Database | Supabase PostgreSQL |
| **Active Game State** | Memory + Cache | Backend RAM + Redis |
| **Match Queue** | Cache | Redis |
| **Session Tokens** | Cache | Redis |
| **UI State (Web)** | Client | Zustand |
| **Game State (Unity)** | Client | StateManager |
| **Leaderboards** | Database | Supabase PostgreSQL |

---

## Service Connections

```
+-------------------+        +-------------------+
|   Unity Client    |        |   Next.js Web     |
+--------+----------+        +--------+----------+
         |                            |
         | REST + WebSocket           | REST
         v                            v
+--------+----------------------------+----------+
|            API Gateway (nginx/Kong)            |
+------------------------------------------------+
         |
         v
+--------+----------+        +-------------------+
|   NestJS Backend  +------->+      Redis        |
+--------+----------+        +-------------------+
         |
         +------------------+------------------+
         v                  v                  v
+-----------------+ +----------------+ +----------------+
| Supabase        | | Hedera Network | | File Storage   |
| (PostgreSQL)    | | (NFT/Tokens)   | | (Card Images)  |
+-----------------+ +----------------+ +----------------+
```

---

## Authentication Flow

### Traditional Auth (Email/Password)
1. User submits credentials
2. Next.js API route -> Supabase Auth
3. Supabase returns JWT
4. JWT stored in httpOnly cookie
5. Subsequent requests include JWT
6. Backend validates JWT with Supabase

### Wallet Auth (Hedera)
1. User clicks "Connect Wallet"
2. HashConnect initiates pairing
3. User approves in HashPack/Blade wallet
4. Backend receives wallet signature
5. Backend verifies signature + creates/links account
6. JWT issued with wallet address claim
7. NFT ownership checked against wallet

---

## Database Schema (Supabase/PostgreSQL)

```sql
-- Users table (extends Supabase auth.users)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  display_name TEXT,
  avatar_url TEXT,
  hedera_account_id TEXT UNIQUE,
  elo_rating INTEGER DEFAULT 1000,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Cards metadata (synced from Hedera NFTs)
CREATE TABLE cards (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  token_id TEXT UNIQUE NOT NULL,
  serial_number INTEGER,
  name TEXT NOT NULL,
  card_type TEXT NOT NULL,
  rarity TEXT NOT NULL,
  attack INTEGER,
  defense INTEGER,
  cost INTEGER,
  abilities JSONB,
  image_url TEXT
);

-- User card ownership (cached from Hedera)
CREATE TABLE user_cards (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id),
  card_id UUID REFERENCES cards(id),
  quantity INTEGER DEFAULT 1,
  UNIQUE(user_id, card_id)
);

-- Decks
CREATE TABLE decks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id),
  name TEXT NOT NULL,
  is_active BOOLEAN DEFAULT false,
  card_ids UUID[] NOT NULL
);

-- Match history
CREATE TABLE matches (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  player1_id UUID REFERENCES profiles(id),
  player2_id UUID REFERENCES profiles(id),
  winner_id UUID REFERENCES profiles(id),
  match_data JSONB,
  duration_seconds INTEGER,
  ended_at TIMESTAMPTZ
);
```

---

## Deployment Recommendation

| Environment | Platform | Notes |
|-------------|----------|-------|
| **Web App** | Vercel | Native Next.js support, edge functions |
| **Backend** | Railway / Render | Easy NestJS deployment, WebSocket support |
| **Database** | Supabase | Managed PostgreSQL + Auth |
| **Redis** | Upstash | Serverless Redis, global replication |
| **Unity Builds** | Steam / Epic / Web (WebGL) | Platform-specific distribution |

---

## Next Steps

1. **Phase 1: Foundation**
   - Set up monorepo structure
   - Initialize Unity project with basic card rendering
   - Set up Next.js with Supabase auth
   - Create NestJS backend skeleton

2. **Phase 2: Core Features**
   - Implement card data models
   - Build deck builder UI
   - Create basic game loop in Unity
   - Integrate Hedera wallet connection

3. **Phase 3: Multiplayer**
   - WebSocket game synchronization
   - Matchmaking queue
   - ELO rating system

4. **Phase 4: Polish**
   - Card animations and effects
   - Sound design
   - Leaderboards
   - Tournament mode
