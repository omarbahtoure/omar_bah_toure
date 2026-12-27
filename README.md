<h1 align="center">Oumar BAH TOURE</h1>

<p align="center">
  <strong>Software & AI Engineer</strong><br>
  Élève ingénieur en 5e année, Software Engineering & IA, ENIAD Berkane<br>
  À la recherche d'un stage de fin d'études (PFE) à partir de février 2027<br>
  Maroc, mobile partout au Maroc et à l'international
</p>

<p align="center">
  <a href="https://bahoumartoure.vercel.app">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/bahoumartoure">LinkedIn</a>
</p>

## À propos

Je conçois des solutions logicielles complètes, de l'idée à la mise en production, et j'y intègre l'intelligence artificielle là où elle apporte une vraie valeur.

Curieux, autodidacte et sociable, je suis en apprentissage continu. J'ai un fort intérêt pour le développement moderne et je reste attaché aux bonnes pratiques : Clean Code, SOLID, Design Patterns et System Design.

## Ce que je construis

| Domaine | En pratique |
|---|---|
| **Développement full-stack web et mobile** | APIs REST, GraphQL et gRPC, microservices Spring Boot, .NET et Django, interfaces React, Next.js, Angular et Flutter |
| **DevOps** | Docker, CI/CD avec GitHub Actions, Nginx, observabilité avec Prometheus et Grafana, déploiement sur Azure et Vercel |
| **MLOps** | Quantification et compression de modèles, déploiement sur mobile, mesure des performances en conditions réelles, télémétrie |
| **ML, Deep Learning, IA agentique et RAG** | NLP, vision par ordinateur, LLM embarqués, agents IA avec MCP et Code Mode, LangChain, LangGraph, Spring AI, RAG |
| **Big Data et BI** | Écosystème Hadoop (Spark, Hive), modélisation en étoile, tableaux de bord Power BI et DAX |
| **Automatisation** | Pipelines événementiels, orchestration d'agents et de workflows IA, tâches asynchrones avec Celery et RabbitMQ |

## Expérience

**Software Engineer Intern, AriMayi** (Île-de-France, à distance), juillet à octobre 2026<br>
Plateforme SaaS d'audit de dette technique, au sein d'une équipe Agile Scrum de 20 personnes.

- Conception et développement de l'**orchestrateur événementiel** : pipeline en 11 étapes coordonnant 15 modules, avec idempotence, reprises automatiques et reprise après panne.
- Responsable du **module de reporting** et de l'**export des livrables décisionnels** : scores sur 7 types de dette (architecture, code, sécurité, tests, documentation, DevOps, maintenabilité) et plans de remédiation, couverts par plus de 1 436 tests.
- Conception du design system, contribution au front-end Next.js et réalisation de la landing page d'acquisition.
- Participation à l'intégration de la plateforme, validée par plus de 7 200 tests automatisés.

<sub>Python · Django REST Framework · PostgreSQL · Pydantic · LangChain · Next.js · Docker · Nginx · OpenAPI · Pytest</sub>

## Projets

### Intelligence artificielle

**[Edge AI : assistant IA embarqué, 100 % hors ligne](https://github.com/omarbahtoure/edge_assistant)**<br>
Assistant vocal Android qui comprend le français, exécute des commandes, répond avec un LLM local et classe des images, sans réseau. Pipeline d'optimisation des modèles (compression, quantification, encodage, compilation) : Qwen3.5-0.8B en 4 bits, EfficientNet-Lite0 en int8. Pipeline NLP complet (mot d'éveil, transcription, classification d'intention, extraction d'entités, synthèse vocale), architecture hexagonale, routeur hybride Privacy by Design. Mesuré sur appareil réel : commande exécutée en 53 ms, 1,3 Go de RAM en pointe.<br>
<sub>Flutter · llama.cpp · Vosk · TensorFlow Lite · Supabase</sub>

**[Ebank BDC : plateforme bancaire agentique](https://github.com/omarbahtoure/ebank-bdc-app-ai)**<br>
Microservices bancaires exposés en REST, GraphQL, gRPC et MCP, pilotés par un agent IA qui demande une confirmation explicite avant chaque opération. API Gateway sécurisée OAuth2/JWT, événements Kafka, interface Angular et bot Discord.<br>
<sub>Java 21 · Spring Boot · Spring AI · Kafka · Keycloak · Angular · Docker</sub>

**Deep Learning : NLP avec LSTM**<br>
Classification AG News à 91 % de précision (F1 de 0,92), traduction anglais-français en Seq2Seq et génération de texte avec Beam Search. Étude comparative LSTM, BiLSTM (+1,5 %) et GRU.<br>
<sub>Python · TensorFlow · Keras · LSTM · Seq2Seq</sub>

**[Profila : adaptateur de CV par IA](https://profila-app.vercel.app/)** ([code](https://github.com/omarbahtoure/profila-app))<br>
Plateforme publique qui génère en moins de 3 minutes un CV ciblé pour une offre, optimisé pour les logiciels de recrutement (ATS). Utilisée par plus de 10 étudiants.<br>
<sub>React · Vite · Gemini · Vercel</sub>

### Back-end et architectures distribuées

**[Tabib : plateforme de téléconsultation](https://tabib-ma-18207.spaincentral.cloudapp.azure.com)** ([code](https://github.com/tabib-ma/tabib-platform))<br>
Plateforme de téléconsultation médicale pour le Maroc, réalisée en binôme et déployée en production sur Azure. Un assistant IA oriente le patient vers la bonne spécialité (détection des urgences avant tout appel au modèle, question anonymisée, aucun diagnostic), puis il réserve un créneau auprès d'un médecin vérifié et rejoint la visio depuis son navigateur. Cinq microservices derrière une API Gateway Spring Cloud, une base PostgreSQL par service, événements Kafka avec outbox transactionnelle, double réservation rendue impossible, JWT RS256 et motif de consultation chiffré en AES-GCM. CI/CD GitHub Actions avec ArchUnit, Testcontainers, Trivy, Semgrep et gitleaks, déploiement après approbation avec rollback automatique. 28 décisions d'architecture documentées.<br>
<sub>Java 25 · Spring Boot 4.2 · Spring Cloud · Kafka · PostgreSQL · React · TypeScript · Docker · Azure</sub>

**[HubEats : plateforme de livraison de restauration](https://github.com/omarbahtoure/HubEats)**<br>
Marketplace de livraison construite sur 9 microservices (Spring Cloud Gateway, Eureka, RabbitMQ) : suivi en temps réel par WebSocket, résilience avec Resilience4j, observabilité avec Prometheus et Grafana, le tout conteneurisé. Ce dépôt contient le back-office React ; le [service d'identité](https://github.com/omarbahtoure/restaurant-identity-service) (JWT RS256, contrôle d'accès par rôles, base dédiée) est public, l'API et l'application mobile Flutter sont privées.<br>
<sub>Spring Boot · React · Flutter · PostgreSQL · Redis · Firebase · MinIO/S3 · Docker</sub>

**Yahya Express : livraison express** (client réel, Berkane, code privé)<br>
Back-end développé from scratch avec l'équipe pour une société de livraison locale, application mobile Flutter et design system.<br>
<sub>Spring Boot · PostgreSQL · JWT · Flutter</sub>

**[Plateforme de soutien scolaire](https://github.com/omarbahtoure/Test-technique-Spring-Boot-plateforme-soutien)**<br>
API REST qui met en relation élèves et enseignants : matières, demandes d'accompagnement, messagerie, sécurité JWT par rôles et par propriété des données. Documentée avec Swagger et Postman.<br>
<sub>Spring Boot · Spring Security · PostgreSQL · Docker</sub>

### Data et BI

**BI : missions spatiales (1957-2024)**<br>
Plus de 7 500 lancements sur 67 ans modélisés en schéma en étoile, KPI en DAX (coût moyen, ROI, taux de succès) et tableau de bord interactif par période, agence et mission.<br>
<sub>Power BI · DAX · Data Modeling</sub>

### Web et mobile

**[Portfolio](https://github.com/omarbahtoure/MonPortfolio)** : site multilingue (français, anglais, espagnol, arabe) avec interface d'administration. [Voir le site](https://bahoumartoure.vercel.app)<br>
<sub>Next.js · TypeScript · Prisma · PostgreSQL</sub>

**[MeteoLive](https://meteolive.vercel.app/)** : météo en temps réel, recherche de ville, géolocalisation et prévisions sur 5 jours.<br>
<sub>React · Tailwind CSS · OpenWeather API</sub>

**[Pointeuse](https://github.com/omarbahtoure/Pointeuse)** : application web installable (PWA) de suivi des heures de travail, utilisable hors ligne, avec export PDF. [Démo](https://pointeuse-psi.vercel.app)<br>
<sub>JavaScript · PWA · Service Worker</sub>

**Applications Flutter** : [Fitness Log](https://github.com/omarbahtoure/fitness_log_) (journal d'entraînement avec graphiques), [Burger Queen](https://github.com/omarbahtoure/burgger_queen) (interface de menu), [Authentication App](https://github.com/omarbahtoure/autehtification_app) (connexion, inscription et tableau de bord).

## Compétences techniques

**Langages** : Java, C#, Python, TypeScript, JavaScript, Dart, SQL<br>
**Back-end** : Spring Boot, Spring Cloud, Spring Security, Spring AI, .NET Core, ASP.NET Core, Entity Framework Core, Django REST Framework, REST, GraphQL, gRPC, WebSocket<br>
**Messagerie et asynchrone** : Kafka, RabbitMQ, Celery, Redis<br>
**Architecture** : Clean Architecture, architecture hexagonale, microservices, event-driven, SOLID, Design Patterns, System Design<br>
**Front-end et mobile** : React, Next.js, Angular, Flutter, Tailwind CSS, CSS<br>
**Bases de données** : PostgreSQL, Redis, SQLite, Supabase, Prisma, Flyway<br>
**Big Data et BI** : Hadoop, Spark, Hive, Power BI, DAX, modélisation de données<br>
**IA et ML** : TensorFlow, Keras, TensorFlow Lite, llama.cpp, NLP, vision par ordinateur, LangChain, LangGraph, RAG, MCP et Code Mode, orchestration d'agents, prompt engineering<br>
**DevOps et qualité** : Docker, GitHub Actions, Nginx, Caddy, Prometheus, Grafana, Resilience4j, Azure, Vercel, Pytest, JUnit, Testcontainers, ArchUnit, Trivy, Semgrep<br>
**Outils IA** : Claude Code, GitHub Copilot, Google Antigravity<br>
**En apprentissage** : LangGraph, Kubernetes, cloud computing, sécurité des systèmes d'information

## Certifications

- Introduction au RAG (Retrieval-Augmented Generation), Microsoft, 2026
- Data Science et Machine Learning avec Python, Udemy, 2026
- Flutter & Dart, Udemy, 2026
- JavaScript, React & Bootstrap, Udemy, 2025
- Java, Udemy, 2025

## Formation

- **Cycle ingénieur d'État en Génie Informatique**, ENIAD Berkane, 2024 à 2027
- **DEUG Sciences Mathématiques et Informatique**, Faculté des Sciences d'Oujda, 2022 à 2024
- **Baccalauréat Sciences Mathématiques**, Niamey (Niger), 2019 à 2022

## Langues

Français (C1), anglais (B1), arabe (B1), dialecte marocain (B1)

## Contact

Ouvert aux opportunités de stage PFE en développement logiciel et en ingénierie IA.<br>
[Portfolio](https://bahoumartoure.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bahoumartoure) · [GitHub](https://github.com/omarbahtoure)
