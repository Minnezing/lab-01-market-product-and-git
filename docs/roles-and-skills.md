## Components and roles

- **Mobile App (iOS/Android)**
  - Mobile engineer (iOS/Swift, Android/Kotlin)
  - QA engineer (mobile testing)
  - UI/UX designer
  - Release manager

- **Desktop App**
  - Desktop engineer (Electron/Qt)
  - QA engineer
  - Frontend engineer

- **Web Client (WebA/WebK)**
  - Frontend engineer (React/Vue)
  - QA engineer
  - DevOps (CI/CD for web)

- **MTProto Gateway (Connection Layer)**
  - Backend engineer (Go/C++)
  - Network engineer
  - Security engineer
  - DevOps/SRE

- **Auth & Session Service**
  - Backend engineer
  - Security engineer
  - DevOps (scaling/auth infra)
  - QA engineer

- **Message Handling Service**
  - Backend engineer (distributed systems)
  - Database engineer
  - DevOps/SRE
  - QA engineer

- **Channel/Broadcast Service**
  - Backend engineer
  - Database engineer
  - DevOps (high-throughput)

- **Media & File Service**
  - Backend engineer
  - DevOps (storage/CDN)
  - Database engineer
  - Security engineer (file scanning)

- **Notification/Update Service**
  - Backend engineer
  - DevOps (push infra)
  - QA engineer

- **Secret Chat Relay**
  - Security engineer (crypto)
  - Backend engineer (P2P)
  - Network engineer

- **Sharded Chat DB**
  - Database engineer
  - Backend engineer
  - DevOps (sharding/scaling)

- **Distributed File System (DFS)**
  - Storage engineer
  - DevOps (distributed storage)
  - Backend engineer

## Roles and responsibilities

Selected five roles: Backend engineer, Mobile engineer, DevOps/SRE, Security engineer, QA engineer.

- **Backend engineer**  
  Designs and implements server-side logic for services like Message Handling and Media Service. Writes scalable APIs using MTProto protocol, integrates with databases and Kafka, and optimizes for high throughput. Troubleshoots production issues and refactors code for performance.

- **Mobile engineer (iOS/Android)**  
  Builds and maintains Telegram mobile apps using Swift for iOS and Kotlin for Android. Implements UI components, handles MTProto client connections, and ensures seamless sync across devices. Optimizes battery usage and integrates push notifications.

- **DevOps/SRE**  
  Manages deployment of containerized services in Telegram's global data centers. Sets up auto-scaling for Compute Clusters, monitors Kafka and Redis performance, and handles incident response. Automates CI/CD pipelines and ensures high availability.

- **Security engineer**  
  Implements end-to-end encryption for Secret Chat Relay and secures Auth Service against attacks. Conducts crypto reviews for MTProto, scans media uploads for malware, and audits session management. Responds to vulnerability reports and enforces compliance.

- **QA engineer**  
  Creates test plans for new features like media uploads and channel broadcasts. Runs automated tests on mobile/desktop clients, performs load testing on gateways, and verifies cross-device sync. Files bugs and validates fixes before releases.

## Common skills across roles

- **Programming languages**: Go, C++, Swift/Kotlin, JavaScript – used for backend services, mobile apps, and web clients.
- **Distributed systems**: Experience with sharding, Kafka event streaming, Redis caching – essential for scaling Message and Media Services.
- **Cloud/container orchestration**: Docker, Kubernetes (or custom), CI/CD tools like Jenkins/GitHub Actions – for deploying across global data centers.
- **Networking/protocols**: TCP, WebSockets, MTProto – critical for gateways, P2P relays, and real-time updates.
- **Git/version control**: Branching, PR reviews, release tagging – standard for collaborative development.
- **Monitoring/logging**: Prometheus, Grafana, ELK stack – for observability in production environments.
- **Testing frameworks**: Unit/integration tests (JUnit, XCTest), load testing (JMeter) – shared across QA and engineering roles.