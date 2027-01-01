# Realtime Whiteboard


A Metropolia team project for realtime collaborative drawing. Multiple users can draw together on shared boards, with a Spring Boot backend using WebSocket, Redis, and PostgreSQL, and a React and TypeScript frontend.


## My contributions


- Backend development with Spring Boot
- Authentication and authorization
- WebSocket-based realtime drawing communication
- Redis integration for realtime drawing events
- Board and stroke APIs
- Backend tests and CI


## Tech Stack


### Backend
- **Spring Boot** - Java framework for production-ready applications
- **Redis** - In-memory data store for real-time drawing event storage
- **PostgreSQL** - Relational database for persistent storage


### Frontend
- **React** - Component-based UI library
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework


## Key Features


- Real-time drawing with WebSocket communication
- Event-driven architecture: Redis → PostgreSQL data flow
- Fallback to PostgreSQL when Redis is unavailable
- Collaborative drawing with cursor tracking
- Type-safe frontend with React and TypeScript
- Multi-language support with automatic browser detection


## Localization


The application supports multiple languages with automatic detection and manual selection, in both the frontend UI and backend server messages.


### Frontend Localization (Client-Side UI)


All user-facing text (buttons, labels, tooltips, etc.) is stored in translation files for easy updates and language switching. The application uses **react-i18next** with the following features:


- **Automatic detection**: Browser language is detected on first load via `i18next-browser-languagedetector`
- **Persistent preference**: Language selection is stored in localStorage
- **Fallback language**: Defaults to English if selected language is unavailable
- **Translation files**: Located in `frontend/src/i18n/locales/*.json`


#### Supported Languages
- **English** (en)
- **Japanese** (ja) - 日本語
- **Russian** (ru) - Русский
- **Chinese** (zh) - 中文
- **Vietnamese** (vi) - Tiếng Việt


#### Language Selection
Users can change the application language using the **LanguageSelector** component:
1. Click the globe icon in the application header
2. Select preferred language from the dropdown menu
3. The selection is automatically saved to browser localStorage


#### Folder Structure


```bash
frontend/
├── src/
│   ├── i18n/
│   │   ├── index.ts
│   │   ├── locales/
│   │   │   ├── en.json
│   │   │   ├── ja.json
│   │   │   ├── ru.json
│   │   │   └── vi.json
│   └── components/
│       └── ...
```


#### Adding a New Language


1. Create a new translation file under `frontend/src/i18n/locales/` (e.g., `fr.json`):
   ```json
   {
     "user": {
       "id": "ID",
       "name": "名前"
     }
   }
   ```
2. Register it in the i18n configuration (`frontend/src/i18n/index.ts`):
   ```ts
   i18n.init({
     resources: {
       en: { translation: en },
       ru: { translation: ru },
       vi: { translation: vi },
       fr: { translation: fr },
     },
     fallbackLng: "en",
   });
   ```


#### Selecting a Language in Code
Use the `useTranslation` hook in components:


```tsx
import { useTranslation } from "react-i18next";


const { t } = useTranslation();


<Button>{t("home.join_board")} </Button>;
```


To test localization, run the frontend as described in Development Setup (`npm run dev`).


### Backend Localization (Server-Side Messages)


The backend uses Java ResourceBundles to deliver localized server messages, such as the "Message of the Day" displayed when users join boards.


#### User Locale Storage
Each user has a `locale` field in the database (e.g., "en", "ru", "zh", "ja", "vi") that determines which language they see for server-generated messages.


#### Message Bundles
Localized messages are stored in `backend/src/main/resources/MessageBundle_*.properties`:
- `MessageBundle_en_US.properties` - English
- `MessageBundle_ru_RU.properties` - Russian (Русский)
- `MessageBundle_zh_CN.properties` - Chinese (中文)
- `MessageBundle_ja_JP.properties` - Japanese (日本語)
- `MessageBundle.properties` - Default fallback


Example content:
```properties
welcome.message=Welcome to {0}!
board.created=Board created successfully
board.joined=You joined the board
```


#### Integration with Boards
When users view or join boards, the backend:
1. Retrieves the user's locale from the `users` table
2. Fetches localized messages via `LocalizationService`
3. Returns the board data with localized "Message of the Day" label and custom message


```java
// Example from BoardService
String messageOfDay = localizationService.getMessage("board.messageOfDay", userLocale);
```


This ensures board greetings and notifications appear in each user's preferred language.


## Technology Rationale


### Spring Boot
- Minimal boilerplate and auto-configuration accelerate development
- Built-in WebSocket support for real-time features
- Excellent integration with Redis and PostgreSQL through Spring Data, plus seamless CI/CD with Jenkins


### Redis for Drawing Events
- Sub-millisecond response times critical for real-time drawing
- High throughput for concurrent users
- Efficient Redis Hashes via `@RedisHash` annotation
- Temporary buffer before PostgreSQL persistence


### PostgreSQL
- Reliable production database
- Native JSON support


### React + TypeScript
- Component reusability for drawing tools
- Type safety prevents runtime errors
- Rich ecosystem for canvas/drawing libraries


### Tailwind CSS
- Rapid UI development with utility classes
- Consistent design system
- Optimized bundle size


## Development Setup


### Prerequisites
- Java 17+, Node.js 18+, PostgreSQL 13+, Redis 6+


### Backend Setup
```bash
cd backend
./mvnw spring-boot:run
```


### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```


### Run Unit Tests and Generate Coverage Report
```bash
cd backend
mvn clean test
```
- Open the Coverage Report
```bash
cd backend
open target/site/jacoco/index.html  #MacOs
```
```bash
cd backend
start target\site\jacoco\index.html #Window
```


## Code Quality & Static Analysis


### PMD Static Analysis
PMD is configured to detect code smells, potential bugs, and style violations.


```bash
cd backend
mvn pmd:pmd
# Report generated at: target/site/pmd.html
```


See [PMD Report Screenshot](docs/pmd_report_screenshot.png) for latest results.


### SonarQube Analysis
SonarQube provides comprehensive code quality metrics including:
- Code coverage
- Code smells and technical debt
- Security vulnerabilities
- Duplications and complexity


See [SonarQube Report Screenshot](docs/sonarqube_report_screenshot.png) for latest analysis.
