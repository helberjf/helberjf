# Hi, I'm Helber Soares

**Full Stack Developer**

React · TypeScript · Next.js · Node.js · Python · PostgreSQL · AWS

Rio de Janeiro, Brazil · [LinkedIn](https://www.linkedin.com/in/helber-soares)

I build web applications that connect user interfaces, REST APIs, authentication and databases. My portfolio includes business applications, web products, automation and AI integrations, with domain rules, automated tests and documentation.

My AWS skills cover serverless development, APIs, messaging, relational and NoSQL databases, access control, monitoring and deployment. I connect these cloud capabilities with full stack application development.

I am a Brazilian Navy officer, a graduate of the Brazilian Naval Academy, and hold a postgraduate degree in Artificial Intelligence from FGV. My background brings discipline, organization, analytical thinking and teamwork. I value clear documentation, code reviews and collaboration.

## Featured projects

My portfolio focuses on AWS application development, e-commerce, asynchronous backend services and AI-powered learning:

| Order | Project | Engineering highlights |
| --- | --- | --- |
| 1 | [AWS Serverless Orders](https://github.com/helberjf/aws-serverless-orders) | Event-driven TypeScript backend with Lambda, API Gateway, Cognito, DynamoDB, SQS, EventBridge and SNS. Transactional outbox, idempotent processing, recovery and AWS SAM infrastructure. |
| 2 | [E-commerce & Services Platform](https://github.com/helberjf/ecommerce-platform-casestudy) | Public architecture case study of a private Next.js/TypeScript application with Prisma/PostgreSQL, authentication, payments, scheduling, CRM and AI integration. |
| 3 | [Logs Microservices](https://github.com/helberjf/logs-microservices) | Node.js/Express, asynchronous processing with BullMQ/Redis, PostgreSQL, ingestion deduplication, failure tracking, search, metrics, OpenAPI, Docker and tests. |
| 4 | [Tutor and Professor](https://github.com/helberjf/tutor-professor) | Next.js, TypeScript and FastAPI; authentication, PostgreSQL, persistent study sessions, spaced repetition, AI integrations, API tests and browser tests. |

The project READMEs explain architecture, tradeoffs and verification scope, with setup instructions where application source is available. The AWS project separates its passing local validation from live AWS behavior that still needs deployment verification. The e-commerce repository is a public case study; application source code remains private.

## Product work: Mapa Hóspede

I am the lead developer of **Mapa Hóspede**, a platform for accommodation hosts to create digital guest guides and manage their properties. Hosts organize accommodation details in a dashboard and share guides through links, QR codes or individual invitations.

I lead development across the **React and TypeScript** interface, the **Express** API and the **PostgreSQL/Drizzle** data layer, covering public guest guides, host dashboards, Stripe subscriptions, multilingual content, media storage and calendar synchronization. The source code is private.

[Explore Mapa Hóspede](https://mapahospede.com.br).

## Engineering choices and tradeoffs

- **Reliable asynchronous workflows:** the AWS project pairs business updates with durable outbox records. This improves recovery but adds publication, deduplication and retry logic; at-least-once delivery still requires idempotent consumers.
- **Clear service boundaries:** Logs Microservices moves ingestion work to BullMQ/Redis so the API can acknowledge before processing finishes. The tradeoff is eventual consistency and additional queue/database operations.
- **A shared application where the domain fits:** Mapa Hóspede shares one TypeScript/Express application across persistent and serverless entry points. This keeps product rules together while requiring deliberate handling of database connections, function lifetimes and scheduled work.

The project READMEs explain these choices alongside their costs, limitations and source references.

## Technologies

- **Frontend:** React, Next.js, TypeScript, JavaScript, HTML, CSS and Tailwind CSS.
- **Backend and data:** Node.js, Express, Python/FastAPI, REST APIs, PostgreSQL, Prisma, Drizzle, Redis and Firebase.
- **AWS applications and data:** Lambda, API Gateway, SQS, SNS, EventBridge, S3, DynamoDB and Amazon RDS/Aurora.
- **AWS security and delivery:** Cognito, IAM, CloudWatch, AWS SAM and CI/CD.
- **Quality and delivery:** Git, Docker, GitHub Actions, Vitest and Playwright.
- **Applied AI:** language-model integrations, response validation and task automation.

## Additional work

- [Rental Book Equipment](https://github.com/helberjf/helberjf-rental-book-equipment): equipment and staff bookings with availability rules and domain tests.
- [Prontuario Web](https://github.com/helberjf/prontuario-web): validated forms, authentication, DOCX generation and API/UI tests.
- [Birthday List](https://github.com/helberjf/birthday-list): TypeScript RSVP monorepo with OpenAPI contracts and a generated client.
- [Norwell Brasil](https://github.com/helberjf/salmon-website): multilingual corporate website with responsive UI and accessibility checks.
- [Gym Management — Maquina Team](https://github.com/helberjf/gym-management-casestudy): public case study of a private management platform.

**Contact:** [LinkedIn — Helber Soares](https://www.linkedin.com/in/helber-soares)
