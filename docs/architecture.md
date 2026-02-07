## Product Choice

Product: Telegram (https://www.telegram.org)

Telegram is a messaging app with a focus on speed and security, it’s super-fast, simple and free. You can use Telegram on all your devices at the same time — your messages sync seamlessly across any number of your phones, tablets or computers.

## Main components

![Telegram Component Diagram](./diagrams/out/telegram/component-diagram/Component%20Diagram.svg)

[Telegram Component Diagram Code](./diagrams/src/telegram/component-diagram.puml)

**Core services**:
1. Chanel/Broadcast Service
    - Handles the creation, management, and broadcasting of messages to large channels and groups, enabling one-to-many communication for updates and announcements.
2. Message Handling Service
    - Processes incoming and outgoing messages, including routing, delivery, storage, and synchronization across devices in regular chats.
3. Auth & Session Service
    - Manages user authentication, session creation, and maintenance, verifying identities and terminating unauthorized sessions for secure access.
4. Notification/Update Service
    - Delivers push notifications and real-time updates to users about new messages, events, or changes via WebSockets or similar mechanisms.
5. Media & File Service
    - Optimizes, stores, and serves media files like images, videos, and documents, often using CDNs for fast global delivery and caching.​
6. Secret chat relay
    - Facilitates end-to-end encrypted secret chats by relaying messages directly between peers without server storage, ensuring privacy and self-destruct options.​

## Data flow

![Telegram Sequence Diagram](./diagrams/out/telegram/sequence-diagram/Sequence%20Diagram.svg)

[Telegram Sequence Diagram Code](./diagrams/src/telegram/sequence-diagram.puml)

**How media upload works:**

Alice uploads media (like a photo) to Telegram in encrypted chunks using the 'saveFilePart' RPC call before sending the message. The app streams each chunk via the gateway to the Media Service, which writes it to Distributed File Storage (DFS), verifies checksums, saves metadata (e.g., owner: Alice) in the DB, and acknowledges back to the app—repeating until the full file is stored.

**Component Interactions**

1. Media Upload
    - App ↔ Gateway
    - Gateway ↔ MediaSvc
    - MediaSvc ↔ DFS
    - MediaSvc ↔ DB
2. Send Message
    - App ↔ Gateway
    - Gateway ↔ AuthSvc
    - Gateway ↔ MsgSvc
    - MsgSvc ↔ DB/Cache
3. Event Propagation
    - MsgSvc → Kafka
    - Kafka ↔ Gateway
4. Delivery to Bob
    - Kafka ↔ PushSvc
    - PushSvc ↔ Cache/DB
    - PushSvc → APNS
    - Bob ↔ Gateway ↔ MsgSvc ↔ DFS

## Deployment

![Telegram Deployment Diagram](./diagrams/out/telegram/deployment-diagram/Deployment%20Diagram.svg)

[Telegram Deployment Diagram Code](./diagrams/src/telegram/deployment-diagram.puml)

**Deployment Locations**

1. Client Tier
    - Telegram apps (mobile, desktop, web) run on user devices like smartphones and computers.
2. External Ecosystem  
    - Push services (FCM/APNs) and SMS providers operate in external clouds/third-party servers.
3. Core Infrastructure  
    - All core services (Auth, Message, Channel, Media, Push), MTProto Gateways, Kafka bus, Redis cache, sharded DB, and DFS are deployed in Telegram's proprietary global cloud data centers within containerized Compute Clusters.

## Assumptions

I assume the Media Service implements file deduplication by hashing chunks to avoid redundant storage of identical media across users.

I assume Kafka provides exactly-once delivery semantics for `NewMessageUpdate` events, ensuring no lost propagations during fan-out.

## Open questions

How does the exact peer-to-peer relay mechanism work in Secret Chat Relay for end-to-end encryption key exchange and message forwarding?​

How are the containerized Compute Clusters orchestrated (e.g., Kubernetes, custom scheduler) for auto-scaling core services during peak loads?