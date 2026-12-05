# Fixr — Architecture and Development Guide

Fixr is a mobile marketplace connecting **clients** who need household work with **workers/handymen** who provide those services. The application includes job posting, worker discovery, favorites, job browsing, employee-of-the-month displays, and early booking and earnings interfaces. Prices are displayed in Sri Lankan rupees (LKR).

The repository contains an **Expo/React Native application** and a separate **Node.js/Express API backed by MongoDB**. Firebase Storage holds uploaded images; a direct Gemini API integration attempts to estimate job duration.

**Project status:** this is a development prototype. Several interfaces use sample data, some actions are not connected to persistence, and there are authentication and data-integrity defects. Read the setup limitations and known issues before building on a workflow or exposing the API. This guide describes the checked-in implementation; proposed changes are explicitly labeled.

Documentation reviewed on **5 December 2026**. Application code was inspected at commit `861b844`. No existing credential values are reproduced here.

## Contents

- [1. Features and implementation status](#1-features-and-implementation-status)
- [2. Technology stack](#2-technology-stack)
- [3. System architecture](#3-system-architecture)
- [4. Repository map](#4-repository-map)
- [5. Data model](#5-data-model)
- [6. Backend and API reference](#6-backend-and-api-reference)
- [7. Frontend architecture and navigation](#7-frontend-architecture-and-navigation)
- [8. Main application flows](#8-main-application-flows)
- [9. Local development setup](#9-local-development-setup)
- [10. Development data and API examples](#10-development-data-and-api-examples)
- [11. Known issues and repair priorities](#11-known-issues-and-repair-priorities)
- [12. Adding features and modifying the project](#12-adding-features-and-modifying-the-project)
- [13. Testing and troubleshooting](#13-testing-and-troubleshooting)
- [14. Deployment and operations](#14-deployment-and-operations)

## 1. Features and implementation status

“API-connected” below means the code makes real requests; it does not mean the complete workflow has passed end-to-end testing.

| Area | Current implementation | Remaining work |
| --- | --- | --- |
| Registration | Separate client/worker forms and `/auth/signup` handler | Both forms write phone input into `email`; backend omits required `phone` when creating a user, so normal signup fails |
| Sign-in | Username/password login, one-hour JWT, role-specific redirect, local token storage | Password hashing, protected navigation, session restoration, secure logout, and removal of test login |
| Client home | Fetches workers, current EOM, and current client's favorites | “Top Workers” lists all workers without ranking; categories are static |
| Favorites | Worker cards call a token-protected toggle endpoint | Dedicated Favorites tab is a placeholder |
| Job posting | Form posts jobs; optional image uploads and AI duration estimate | Real client identity, consistent API host, validation, upload cleanup, server-side AI integration |
| Client job list/detail | Fetches real jobs and displays details | “My Job Posts” fetches all jobs; edit opens a blank creation form; delete only navigates |
| Worker job discovery | Fetches all jobs and computes a displayed estimate from hourly rate × estimated hours | No recommendation algorithm, filtering, pagination, or working apply action |
| Nearby jobs | “Job Map Here” placeholder | Location collection, geospatial queries, map integration |
| Interested handymen | Static cards and navigation | Persist applications and load applicants for a job |
| Appointment scheduling | Calendar with sample dates, warnings, and time slots | No booking API call, availability model, conflict detection, or weather service |
| Client bookings | Static booking cards | Load actual scheduled jobs |
| Worker My Jobs | Empty content area | Assigned-job list and lifecycle actions |
| Worker profile | Profile data from `/worker/mydata` | Profile editing; summary figures are static; phone field reads the wrong object level |
| Earnings | Sample earning rows and sample calculations | Authoritative completed-job totals, fee policy, payment/accounting integration |
| Employee of the Month (EOM) | MongoDB records, current top-three query, leaderboard UI | No automatic scoring or monthly scheduler; navigation and historical response need correction |
| Client search/profile | Header-only screens | Search, filtering, profile viewing/editing |

There is no implemented payment gateway, messaging service, push notification system, review submission workflow, QR scanning flow, or admin application. A schema field or screen label alone does not implement the corresponding feature.

## 2. Technology stack

Versions below come from the package manifests; lockfiles contain the resolved dependency trees.

| Layer | Technologies | Purpose |
| --- | --- | --- |
| Mobile UI | React `18.2.0`, React Native `0.74.5` | JavaScript/JSX components for mobile interfaces |
| App tooling | Expo `~51.0.28` (locked `51.0.32`) | Development server, bundling, native integration |
| Navigation | Expo Router `~3.5.23` | File-based stack/tab navigation |
| Styling | NativeWind `^2.0.11`, Tailwind CSS `^3.3.2` | `className` styling plus React Native styles |
| Networking | Axios `^1.7.7` and built-in `fetch` | REST API calls made directly in components |
| Local persistence | AsyncStorage `^1.23.1` | JWT and development role values |
| Media | Expo Image Picker `~15.0.7`, Firebase `^10.14.1` | Select images and upload to Cloud Storage |
| AI | `@google/generative-ai` `^0.21.0` | Client-side job duration estimate |
| UI libraries | React Native Calendars, Picker, SVG, star-rating widget, safe-area context, screens | Calendar, inputs, ratings, native layout/navigation support |
| API | Express `^4.21.0`, CommonJS modules | HTTP routing and JSON responses |
| Database | MongoDB, Mongoose `^8.7.0` | Document storage, schemas, references, queries |
| Authentication | `jsonwebtoken` `^9.0.2` | JWT signing and verification |
| API support | CORS `^2.8.5`, dotenv `^16.4.5`, express-validator `^7.2.0` | Cross-origin requests and configuration; validation package is not fully wired |
| Development | npm lockfiles, nodemon `^3.1.7`, Babel | Dependency management, backend reload, frontend transformation |

There is no TypeScript setup, root npm workspace, Redux/global state store, dedicated service layer, automated test suite, container configuration, or CI pipeline in this checkout. `nodemon` is currently listed under backend dependencies, not devDependencies.

## 3. System architecture

```mermaid
flowchart LR
    Person[Client or worker] --> App[Expo / React Native app]
    App <--> Local[AsyncStorage: token and role values]
    App -->|HTTP JSON: Axios / fetch| API[Express API :8010]
    API --> Routes[Domain routers]
    Routes --> Controllers[Controllers and limited JWT middleware]
    Controllers --> Models[Mongoose models]
    Models <--> DB[(MongoDB)]
    App -->|Image blobs| Storage[Firebase Storage]
    Storage -->|Download URLs| App
    App -->|Title and description| AI[Gemini API]
    AI -->|Text parsed as estimated hours| App
```

### Boundaries and responsibilities

- **Frontend:** renders screens, owns form/loading state, reads the saved token, calls the API, uploads images, and calculates display estimates. Most data fetching is embedded in screen or card components.
- **API:** parses JSON, mounts routers, authenticates a small subset of routes, and performs MongoDB CRUD operations. Controllers contain both HTTP handling and business logic.
- **MongoDB:** stores users, role profiles, jobs, favorites, and EOM records. Images are represented as URL strings, not binary files.
- **Firebase:** currently used for Storage only. The code does not use Firestore or Firebase Authentication.
- **Gemini:** called directly from the mobile app. The Express backend does not mediate or validate this integration.

An ordinary database request follows `screen/component → router → controller → Mongoose model → MongoDB → JSON → component state`. Uploads and AI requests bypass Express. There are no queues, background workers, WebSockets, or scheduled tasks.

### Backend startup

[backend/index.js](backend/index.js) loads dotenv, enables unrestricted `cors()` and `express.json()`, starts a MongoDB connection, mounts six routers, and listens on `0.0.0.0` using `PORT` or `8010`.

The HTTP listener starts without waiting for MongoDB. Therefore, “Server running” does **not** prove the database is connected; verify the separate “MongoDB connected” message. Connection errors are logged, without a readiness endpoint or fail-fast startup policy.

## 4. Repository map

```text
Fixr/
├── README.md
├── backend/
│   ├── index.js                    # API entry point, DB connection, route mounts
│   ├── package.json / package-lock.json
│   ├── .env                        # Existing tracked configuration; keep secrets out of docs
│   ├── routes/
│   │   ├── user/                   # Authentication and user reads
│   │   ├── client/                 # Client CRUD, mydata, favorites
│   │   ├── worker/                 # Worker CRUD, mydata, EOM
│   │   └── job/                    # Job CRUD and filtered queries
│   ├── controllers/                # Request handlers and business logic by domain
│   └── models/                     # Mongoose schemas by domain
└── frontend/
    ├── app/
    │   ├── _layout.jsx             # Fonts and root stack
    │   ├── index.jsx               # Branded loading screen, then sign-in
    │   ├── (auth)/                 # Sign-in, sign-up, TestLogin, auth stack
    │   ├── (client-tabs)/          # Home, search, bookings, favorites, profile
    │   ├── (worker-tabs)/          # Home, myjobs, earnings, profile
    │   └── [screens]/              # Detail/form screens; currently a dynamic segment
    │       ├── client/mybookings/  # Create/list/detail jobs, applicants, scheduling
    │       └── worker/home/        # Job details and EOM leaderboard
    ├── components/
    │   ├── common/                 # Buttons, fields, headers, tab icons, auth forms
    │   ├── client/                 # Worker, category, job, booking, applicant cards
    │   └── worker/                 # Job discovery, EOM, profile, earnings components
    ├── constants/                  # Asset exports, category/demo data, legacy theme
    ├── utils/                      # Firebase, uploads, profile fetches, calculations
    ├── assets/                     # Images, icons, Montserrat font files
    ├── ios/                        # Workspace metadata only; incomplete native project
    ├── app.json                    # Expo app identity, assets, scheme, router plugin
    ├── babel.config.js             # Expo preset and NativeWind plugin
    ├── tailwind.config.js          # Scanned directories and color extensions
    └── package.json / package-lock.json
```

The `.txt` files under screen folders and component `readme.txt` files are scaffolding, not a separate architecture layer. The `ios/` directory contains workspace metadata but no complete Xcode project/Podfile; do not treat it as a ready native build.

## 5. Data model

MongoDB creates `_id` values. References point to another document's `_id`; `User`, `Client`, and `Worker` IDs are **different identities**. For example, `Job.clientId` must identify a **Client** document, not its User document.

```mermaid
erDiagram
    USER ||--o{ CLIENT : "userId"
    USER ||--o{ WORKER : "userId"
    CLIENT ||--o{ JOB : "clientId"
    CLIENT }o--o{ WORKER : "favorites"
    WORKER }o--o{ JOB : "interestedHandymen"
    WORKER o|--o{ JOB : "scheduledWorkerId"
    WORKER ||--o{ EOM : "workerId"
```

The application intends one role profile per account at signup, but `Client.userId` and `Worker.userId` have no unique constraint. The diagram reflects that duplicate profiles are structurally possible. MongoDB/Mongoose references do not enforce foreign-key existence or cascade deletion.

### User — [user.model.js](backend/models/user/user.model.js)

| Field | Type | Rules |
| --- | --- | --- |
| `name`, `location`, `phone` | String | Required |
| `email`, `username` | String | Required; declared unique |
| `password` | String | Required; currently stored as plaintext |
| `profilePic` | String | Optional image URL |
| `rating` | Number | Defaults to `0`; no bounds or review aggregation |

`unique` declares a database index; it is not an express-validator rule. No role field is persisted on User. Sign-in infers role by looking for linked Worker/Client records, preferring Worker when both exist.

### Client — [client.model.js](backend/models/client/client.model.js)

| Field | Type | Rules |
| --- | --- | --- |
| `userId` | ObjectId → User | Required |
| `favorites` | Array of ObjectId → Worker | Favorite worker references |

### Worker — [worker.model.js](backend/models/worker/worker.model.js)

| Field | Type | Rules |
| --- | --- | --- |
| `userId` | ObjectId → User | Required |
| `age`, `hourlyRate`, `experience` | Number | Required; experience represents years |
| `category` | String | Required, free text |
| `socialLinks` | String array | Optional |
| `earnings` | Number | Defaults to `0`; not automatically synchronized with jobs |

Name, phone, location, rating, and profile picture belong to the linked User. There is no Worker `scheduled`, `name`, or `place` schema field.

### Job — [job.model.js](backend/models/job/job.model.js)

| Field | Type | Rules / meaning |
| --- | --- | --- |
| `title`, `description`, `category` | String | Required |
| `environment` | String | Required; `Indoor` or `Outdoor` |
| `clientId` | ObjectId → Client | Required; posting client |
| `address`, `city` | String | Required |
| `budget` | Number | Required; no minimum enforced |
| `images` | String array | Uploaded image URLs |
| `estDuration` | String | Optional estimated hours; frontend treats it numerically |
| `createdAt` | Date | Defaults to `Date.now` |
| `status` | String | `pending` (default), `ongoing`, `completed`, `canceled` |
| `interestedHandymen` | ObjectId array → Worker | Application references; no dedicated apply endpoint |
| `scheduled` | Boolean | Defaults to `false` |
| `scheduledDate`, `scheduledTime` | Date, String | Scheduling fields, without timezone/conflict rules |
| `scheduledWorkerId` | ObjectId → Worker | Optional assigned worker |
| `startTime`, `endTime` | Date | Optional execution timestamps |
| `jobCost` | Number | Optional; no server calculation policy |
| `qrCode` | String | Optional; no generation/scanning workflow |

The status enum lists allowed values on validated saves; it does not enforce transitions. Scheduling is separate from status. Generic updates currently omit `runValidators: true`, so even schema validation is not consistently applied to updates.

### EOM — [eom.model.js](backend/models/worker/eom.model.js)

| Field | Type | Rules |
| --- | --- | --- |
| `workerId` | ObjectId → Worker | Required |
| `place`, `year`, `month` | Number | Required; current-month helper uses month `1–12` |

No bounds, monthly uniqueness, ranking calculation, or automatic update job are defined. Other than Job's explicit `createdAt`, the schemas do not enable automatic `createdAt`/`updatedAt` timestamps.

## 6. Backend and API reference

All paths below are relative to `http://<api-host>:8010`. There is no `/api` prefix or version prefix. Send JSON bodies with `Content-Type: application/json`.

**Authentication column:** `Bearer` means the route attaches JWT middleware. `None` describes current code, including write routes that should be protected before real use. Protected routes expect `Authorization: Bearer <token>`; missing tokens return `401`, invalid/expired tokens return `403`.

### Authentication and users

| Method | Path | Auth | Input / response |
| --- | --- | --- | --- |
| POST | `/auth/signup` | None | Common user fields + `userType: "client"` or `"worker"`; worker fields when applicable. Intended `201 { message, token }`; currently fails required-phone validation |
| POST | `/auth/signin` | None | `{ username, password }`; `200 { message, token, userType, redirectUrl }` |
| GET | `/user` | None | All User documents, currently including passwords |
| GET | `/user/:id` | None | One User document, currently including password |

Auth code is in [authController.js.js](backend/controllers/user/authController.js.js). The double extension is unusual, but the current CommonJS import resolves to that file; it is not by itself a confirmed startup failure. Rename the file and update its import together when cleaning up.

JWT payload contains `userId` and `email`, with a one-hour expiry. Signing and the two verification middleware functions use the same hard-coded secret. Setting a `JWT_SECRET` environment variable currently changes nothing. `validationResult()` is called, but auth routes do not install validation chains.

### Clients

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET | `/client/mydata` | Bearer | Finds Client using JWT `userId`; populates the complete User |
| GET | `/client` | None | All clients, with complete populated Users |
| GET | `/client/:id` | None | Client with User fields `name email profilePic rating` |
| POST | `/client/create` | None | Creates Client from request body; does not create a User |
| PUT | `/client/update/:id` | None | Generic partial update, returns updated document |
| DELETE | `/client/delete/:id` | None | Deletes Client only |
| POST | `/client/favorite` | Bearer | `{ workerId }`; toggles current client's favorite and returns `{ message, favorites }` |

### Workers

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET | `/worker/mydata` | Bearer | Finds Worker using JWT `userId`; populates complete User |
| GET | `/worker` | None | All workers, with complete populated Users |
| GET | `/worker/:id` | None | Worker document; `userId` remains an ID |
| POST | `/worker/create` | None | Creates Worker from body; does not create a User |
| PUT | `/worker/update/:id` | None | Generic partial update |
| DELETE | `/worker/delete/:id` | None | Deletes Worker only |

### Jobs

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET | `/job` | None | All jobs; populates Client, but not its User |
| GET | `/job/:id` | None | Job with Client and nested User `profilePic`; attempts scheduled Worker population |
| GET | `/job/client/:id` | None | Intended client filter; broken parameter lookup in controller |
| GET | `/job/worker/:id` | None | Intended scheduled-worker filter; broken parameter lookup in controller |
| POST | `/job/create` | None | Creates Job from body |
| PUT | `/job/update/:id` | None | Generic partial update |
| DELETE | `/job/delete/:id` | None | Deletes Job only; does not delete stored images |

The client and worker filters read `req.params.clientId` and `req.params.scheduledWorkerId` even though both routes define `:id`. Fix this before relying on either query. Job detail/client-list population also uses `match: { scheduled: true }` on the **Worker** document; `scheduled` belongs to Job, so the related worker can incorrectly become `null`.

### Employee of the Month

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET | `/eom/current` | None | Server's current month/year; sort by `place`, limit 3, populate Worker → User |
| GET | `/eom/:month/:year` | None | Sort/limit historical entries; projects Worker `name`, which is absent from Worker schema |
| POST | `/eom/update` | None | `{ topEmployees: [{ workerId }, ...] }`; deletes current-month records and inserts ranks in array order |
| POST | `/eom/create` | None | Array of `{ workerId, place, year, month }`; inserts records |

`/eom/update` is a destructive replacement for the current month, not a merge. It deletes before validating/mapping input, is not transactional, and does not limit submitted entries to three. There is no scheduler calling it.

### Response conventions and relationships

Most reads return a document or an array directly. Creates generally return `201`; reads/updates/deletes generally use `200`. Missing single records return `404`. Filtered job queries return `404` when empty, while general list routes return `[]`. Error bodies vary between `{ message, error }`, `{ message }`, validation arrays, and plain-text JWT errors.

Population changes response shape: `worker.userId` is an object in `/worker` and `/worker/mydata`, but an ID in `/worker/:id`. Likewise, `job.clientId` is populated in reads but is an ID in a newly created job response. Account for these differences until explicit response DTOs are introduced. Unrestricted User population currently exposes credentials and must be corrected.

## 7. Frontend architecture and navigation

### Startup, state, and routes

The frontend entry is `expo-router/entry`. [app/_layout.jsx](frontend/app/_layout.jsx) loads nine Montserrat fonts, controls the splash screen, and defines the root stack. [app/index.jsx](frontend/app/index.jsx) waits three seconds then pushes `/sign-in`, regardless of any stored token.

| Route location | Responsibility |
| --- | --- |
| `app/(auth)/sign-in.jsx` | Login form and rendered `TestLogin` helper |
| `app/(auth)/sign-up.jsx` | Switches between common ClientSignUp/WorkerSignUp components |
| `app/(client-tabs)/_layout.jsx` | Home, Search, Bookings, Favorites, Profile tabs |
| `app/(worker-tabs)/_layout.jsx` | Home, My Jobs, Earnings, Profile tabs |
| `app/[screens]/client/mybookings/` | `addJob`, `myJobPosts`, `jobPost`, interested workers, scheduling |
| `app/[screens]/worker/home/` | `jobdetails` and `eom` |

Parenthesized folders are route groups; square brackets denote a dynamic URL segment. Therefore `[screens]` currently accepts a segment value such as `pages` or `screens`; it is **not** an ordinary organizational folder. Calls use both `/pages/...` and `/screens/...`, plus relative paths. Normalize the structure deliberately, update every caller, and verify back navigation and deep links. See [Expo Router notation](https://docs.expo.dev/router/basics/notation/).

There are two client detail implementations: `jobPost.jsx` and `JobPost/[jobId].jsx`. The list navigates to the former. The latter uses `router.query.jobId`, unlike the search-parameter hooks used elsewhere, and needs replacement or removal. Root stack declarations for `jobdetails` and `eom` also do not match their nested file locations.

State is local React `useState`/`useEffect`; data is not centrally cached. Sign-in saves `token`; development controls also use inconsistent keys `role` and `userRole`. Changing those values only navigates between tabs; it does not create a role profile or grant backend access. Header “Logout” navigates to sign-in but does not remove the token.

### Components and utilities

| Location | Main responsibilities / extension points |
| --- | --- |
| `components/common/` | `CustomButton`, `FormField`, `Header`, `Heading`, `TabIcon`; reuse these for consistent UI |
| `components/common/auth/` | Registration form state and submission |
| `components/client/home/` | Categories, worker list, favorites toggle |
| `components/client/` | Booking/job cards, applicant cards, icon bar, modal alerts |
| `components/worker/home/` | API-backed job cards, job/client detail views, EOM displays, placeholder map |
| `components/worker/profile/` | Profile fetch/display and static statistics |
| `components/worker/earnings/` | Sample rows and earnings summary |
| `utils/uploadImage.js` | Sequential URI → blob → Storage upload → download URL collection |
| `utils/firebaseConfig.js` | Hard-coded Firebase project configuration and Storage initialization |
| `utils/FetchMyData.js` | Worker/client token-based fetch helpers; currently unused and use port `8080` |
| `utils/CalcEarnings.jsx` | Multiplication, percentage fee, net amount; `CalcTotalHours` only subtracts inputs without unit conversion |
| `utils/FormatCurrency.jsx` | `en-US` formatting with two decimal places; caller adds `LKR` |
| `constants/constants.js` | Static categories, earnings and demo records |
| `constants/images.js`, `icons.js` | Central local asset maps |

NativeWind scans `app/` and `components/`. Extend `tailwind.config.js` if adding styled components elsewhere. Montserrat is loaded, but `constants/theme.js` still names DM fonts and has a separate palette; consolidate theme sources before a broad redesign.

## 8. Main application flows

### Sign-in and current-user data

```mermaid
sequenceDiagram
    participant UI as Mobile app
    participant API as Express
    participant DB as MongoDB
    UI->>API: POST /auth/signin {username, password}
    API->>DB: Find User; compare plaintext password
    API->>DB: Find Worker and Client by userId
    API-->>UI: token, userType, redirectUrl
    UI->>UI: Save token in AsyncStorage; navigate
    UI->>API: GET /worker/mydata or /client/mydata + Bearer token
    API->>API: Verify JWT
    API->>DB: Find role profile and populate User
    API-->>UI: Profile document
```

The sign-in form calls its input “email” internally but sends it as `username`; email-based login is not implemented. Signup currently fails before this flow because of the missing phone assignment. Even after that repair, signup has no transaction: profile creation failure can leave a User without a profile, and invalid `userType` is checked after saving User.

### Job creation, media, and estimation

1. Client enters job details in `addJob.jsx` and optionally selects images with Expo Image Picker.
2. “Estimate Duration” sends title/description directly to the configured `gemini-1.5-flash` model. The first numeric match in its text response becomes the estimated hours. Availability of that legacy model is not verified by this repository; consult the provider's [model lifecycle guidance](https://ai.google.dev/gemini-api/docs/deprecations) before restoring this feature.
3. Posting uploads selected images sequentially to paths like `jobs/<timestamp>.jpg`, then collects download URLs.
4. The app sends `/job/create` a body containing those URLs, estimated duration, budget, and a hard-coded Client ID. No bearer header is attached.
5. Mongoose saves the Job and returns the document. Worker discovery subsequently fetches it through `/job`.

AI estimation is optional in the code. Image upload failures can produce partial results; successful uploads are not rolled back when job creation fails. There is no storage cleanup on job deletion. The displayed worker estimate (`hourlyRate × estDuration`) is calculated on the client and is not an agreed or persisted charge.

### Favorites and EOM

A worker-card heart posts `workerId` with the saved JWT. The API finds the current Client, toggles the reference, and returns the favorites array. The standalone Favorites screen still needs implementation.

Home screens request `/eom/current` and render its first entry. The leaderboard requests the same list. Rankings are manually stored; no job/rating/earnings calculation produces them. With no current-month entries, the EOM card keeps showing a spinner instead of an empty state.

### Intended job lifecycle — not yet implemented

The schema can support `pending → ongoing → completed`, or cancellation, with a separate scheduling flag. Application, selection, schedule confirmation, start/end tracking, and completion are not enforced workflows. Implement server-authorized transitions and conflict checks before treating the booking UI as functional.

## 9. Local development setup

### Prerequisites

- Git and Node.js/npm. No Node version is pinned by `.nvmrc`, `.node-version`, or root `engines`. Locked React Native and AI SDK packages declare Node `>=18`; that is a dependency minimum, not a tested runtime recommendation. Choose and record a supported Node release compatible with your Expo upgrade/toolchain.
- A local MongoDB service or a separate development MongoDB database with a connection URI. Database provisioning is not automated here.
- An Android emulator/device or an iOS Simulator with a compatible Expo client; Xcode is needed for the iOS Simulator.
- Firebase Storage configuration only for upload development; provider access only for AI estimation development.

**Expo version compatibility:** this repository uses SDK 51. Do not assume the latest store Expo Go runs it. Use a matching Android/iOS Simulator client from [Expo Go downloads](https://expo.dev/go), a compatible development build, or upgrade the SDK. Expo documents physical-iOS limitations for older SDK clients and recommends incremental SDK upgrades. See [version mismatch troubleshooting](https://docs.expo.dev/troubleshooting/expo-go-version-mismatch/) and [the upgrade guide](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/).

### Install the two applications

From the repository root, install each package independently:

```sh
cd backend
npm ci
```

In a separate terminal, from the repository root:

```sh
cd frontend
npm ci
```

Both lockfiles are committed. The backend lockfile's root metadata still declares Mongoose `^8.6.3`, while `package.json` declares `^8.7.0`; the resolved package is `8.7.0`, which satisfies the manifest. Dependency installation has not been verified for this documentation change. If npm reports a lock mismatch, reconcile it with `npm install` under the agreed toolchain and review the lockfile diff. Do not use `--force` or `--legacy-peer-deps` as an unexplained default.

After installation, inspect Expo compatibility from `frontend/`:

```sh
npx expo install --check
npx expo-doctor
```

These commands may require network access. Review their results before upgrading packages. Modules such as `expo-font` are imported without being direct manifest dependencies; some exist transitively in the lockfile. Declare directly used dependencies and align native packages with the selected Expo SDK during dependency cleanup.

### Configure and start the API

Edit or create `backend/.env` for a disposable development database. Do not overwrite an existing environment file blindly. The local example is:

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/fixr_dev
PORT=8010
```

| Setting | Currently read? | Meaning |
| --- | --- | --- |
| `MONGO_URI` | Yes | Required MongoDB connection string |
| `PORT` | Yes | Optional HTTP port; defaults to `8010` |
| `JWT_SECRET` | No | Proposed improvement; secret is currently embedded in three controller locations |
| Frontend API URL env variable | No | API origins are currently hard-coded at call sites |
| Firebase/Gemini env variables | No | Integration configuration is currently embedded in frontend source |

`backend/.env` is tracked in Git, and the existing ignore rules cover `.env*.local`, not plain `.env`. For further development, remove secret-bearing configuration from tracking, add appropriate ignore rules, supply a sanitized `.env.example`, and rotate exposed credentials. Ignoring an already tracked file does not remove it from history. Those repository/security changes are follow-up work, not changes made by this README.

Run from `backend/` so dotenv finds the expected file:

```sh
npm run dev
```

Use `npm start` for plain Node without nodemon. Confirm both listener and database logs, then check from another terminal:

```sh
curl -i http://localhost:8010/job
```

An empty development database should return `200` and `[]` once connected. There is no root welcome route or `/health` endpoint; `GET /` returning `404` is expected.

### Make the API reachable from the app

There is no shared API base URL. Before testing, replace **all** development origins with the correct host/port. Locate them from the repository root:

```sh
rg -n 'http://192\.168\.' frontend --glob '*.js' --glob '*.jsx'
```

Current calls use `192.168.1.3:8010`, `192.168.8.103:8010`, and `192.168.1.3:8080`. Fixing only the sign-in URL leaves other screens disconnected.

| App runtime | Typical API origin when API runs on your computer |
| --- | --- |
| iOS Simulator on the same Mac | `http://localhost:8010` |
| Standard Android Studio emulator | `http://10.0.2.2:8010` |
| Physical device | `http://<computer-LAN-IP>:8010`; device and computer need network reachability |
| Browser on the same computer | `http://localhost:8010` |

The backend already binds to all interfaces. Check local firewall/network isolation if a phone cannot connect. An Expo tunnel carries the development bundle; it does not automatically publish the separately running Express API.

**Proposed refactor:** add one API module and replace every literal origin with `process.env.EXPO_PUBLIC_API_URL`, defined in `frontend/.env.local`. Merely adding that variable today has no effect. Expo public variables are embedded in the app bundle, so API secrets must remain on the server. See [Expo environment variables](https://docs.expo.dev/guides/environment-variables/).

### Start the frontend

From `frontend/`, choose one:

```sh
npm start
# Or launch an installed emulator/simulator:
npm run android
npm run ios
```

To clear Metro's cache after configuration changes:

```sh
npx expo start --clear
```

The scripts start Expo; they do not build signed release binaries. A `npm run web` script exists, but `react-dom` and `react-native-web` are absent from the manifest/lockfile. Web is not a verified target; add SDK-compatible web dependencies and check native-only behaviors before depending on it.

### External services

For images, configure your own development Firebase project/Storage bucket in `frontend/utils/firebaseConfig.js`. No Storage rules or emulator configuration are versioned. Firebase user-based Storage rules integrate with Firebase Authentication; the app's Express JWT does not automatically authenticate Firebase requests. Implement an authentication bridge or a server-mediated upload design before expecting protected uploads to work. Avoid solving upload errors by opening public writes. See [Firebase Storage security rules](https://firebase.google.com/docs/storage/security).

For duration estimates, `addJob.jsx` embeds a provider API key and model name. Move this call to the backend, rotate the exposed provider credential, select an available model, and add request validation and error handling. Do not place a replacement secret in an Expo public variable. You can test basic job CRUD without selecting images or invoking estimation.

## 10. Development data and API examples

There is no seed script. A fresh database contains no accounts, jobs, or leaderboard entries. The signup bug currently prevents normal account creation; either repair signup first or use synthetic data in an isolated local database for exploration.

### Optional local-only bootstrap

The following intentionally mirrors the current plaintext-password implementation so sign-in can be explored before the authentication repair. Use these invented credentials only in `fixr_dev`. Run once against a fresh local development database; it is not an idempotent migration or a production seed.

```sh
mongosh "mongodb://127.0.0.1:27017/fixr_dev"
```

Paste into the MongoDB shell:

```javascript
const clientUserId = db.users.insertOne({
  name: "Demo Client", location: "Colombo", phone: "0000000000",
  email: "client@example.test", username: "demo_client",
  password: "local-demo-only", rating: 0
}).insertedId;

const workerUserId = db.users.insertOne({
  name: "Demo Worker", location: "Colombo", phone: "0000000001",
  email: "worker@example.test", username: "demo_worker",
  password: "local-demo-only", rating: 4.5
}).insertedId;

const clientId = db.clients.insertOne({
  userId: clientUserId, favorites: []
}).insertedId;

const workerId = db.workers.insertOne({
  userId: workerUserId, age: 30, category: "Plumbing",
  hourlyRate: 1500, experience: 5, socialLinks: [], earnings: 0
}).insertedId;

db.jobs.insertOne({
  title: "Repair a dripping tap", description: "Replace a worn tap washer",
  category: "Plumbing", environment: "Indoor", clientId,
  address: "Development address", city: "Colombo", budget: 3000,
  estDuration: "2", images: [], interestedHandymen: [],
  status: "pending", scheduled: false, createdAt: new Date()
});

const now = new Date();
db.eoms.insertOne({
  workerId, place: 1, month: now.getMonth() + 1, year: now.getFullYear()
});

printjson({ clientId, workerId });
```

Direct database insertion bypasses Mongoose validation. The seed's Client ID still must replace the hard-coded ID in the posting form for local UI experiments, until proper identity handling is implemented. EOM uses server-local month/year; align the seed period if the shell and API have different timezones near a month boundary.

### Sign in and retrieve the profile

```sh
curl -sS http://localhost:8010/auth/signin \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo_client","password":"local-demo-only"}'
```

Expected response fields are `message`, `token`, `userType: "client"`, and `redirectUrl: "(client-tabs)/home"`. Use the returned token locally:

```sh
curl -sS http://localhost:8010/client/mydata \
  -H 'Authorization: Bearer <TOKEN_FROM_SIGNIN>'
```

Replace bracketed placeholders before running. Do not commit real tokens or captured profile responses.

### Create a job

Use the **Client `_id`** from `/client/mydata` or the local bootstrap:

```sh
curl -i http://localhost:8010/job/create \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Repair a dripping tap",
    "description": "Replace a worn tap washer",
    "category": "Plumbing",
    "environment": "Indoor",
    "clientId": "<CLIENT_OBJECT_ID>",
    "address": "Development address",
    "city": "Colombo",
    "budget": 3000,
    "estDuration": "2",
    "images": []
  }'
```

This route currently requires no token. After authorization is implemented, derive Client identity on the server and update this example accordingly. Copy the returned Job `_id` to test `GET /job/<JOB_ID>`.

For favorites, post `{"workerId":"<WORKER_OBJECT_ID>"}` to `/client/favorite` with the client token. For signup after fixing phone handling, send required User fields and `userType`, plus `age`, `category`, `hourlyRate`, and `experience` for a worker; send `socialLinks` as an array.

## 11. Known issues and repair priorities

These are code findings, not fixes included in this documentation change.

### Priority 0 — authentication and access control

| Finding | Source / consequence | Required direction |
| --- | --- | --- |
| Plaintext passwords and credential disclosure | User schema/controller, unrestricted User population, rendered `TestLogin` reads users' passwords | Hash passwords; exclude credentials from every response; remove demo login; migrate/reset existing credentials |
| Hard-coded signing secret | Auth, Client, and Worker controllers | Centralize JWT middleware and configuration, rotate the key, validate configuration at startup |
| Mostly unprotected read/write endpoints | Only the two `mydata` routes and favorite toggle attach JWT checks | Authenticate protected resources; enforce role and ownership for every operation, especially jobs and EOM administration |
| Committed configuration/provider credential | Tracked `backend/.env`; Gemini key in `addJob.jsx` | Rotate exposed secrets, stop tracking secret files, use server configuration; Firebase client configuration separately requires correct rules/restrictions |
| Broken registration | Auth controller omits `phone`; both auth forms write phone into `email` | Correct both layers, validate role before persistence, make User/profile creation atomic, parse worker numeric/array fields |
| Incomplete session handling | Header logout leaves token; startup ignores it; debug logs include tokens | Clear session on logout, implement restoration/expiry handling, remove sensitive logs, choose appropriate secure token storage |

### Priority 1 — reliable job and navigation flows

| Finding | Source / consequence | Required direction |
| --- | --- | --- |
| Three API origins | Screens/components and unused `FetchMyData.js` | One API client/configuration module |
| Hard-coded job owner | `addJob.jsx` | Derive client profile from authenticated user on the backend |
| Incorrect filtered queries | Job route `:id` differs from controller parameter names | Align names and test client/worker isolation |
| Incorrect scheduled-worker population | Worker population filters on nonexistent `scheduled` field | Filter Job itself; populate Worker without this match |
| “My” list includes everyone's jobs | `myJobPosts.jsx` calls `/job` | Use an ownership-scoped endpoint after query/auth repairs |
| Generic updates trust the body | Client/Worker/Job controllers omit allowlists and update validators | Validate allowed fields, apply `runValidators`, enforce business rules and ownership |
| Unfinished detail actions | Apply has no handler; delete only navigates; edit opens creation form | Implement actual commands and loading/error/success behavior |
| Ambiguous route layout | `[screens]`, mixed prefixes, duplicate detail routes, mismatched stack declarations | Select a consistent route layout and update all links; use Expo Router parameter hooks |
| Scheduling confirmation error | `scheduleAppointment.jsx` uses `router` without importing it | Fix navigation and implement selection state plus persistence; a router import alone does not implement booking |
| Unvalidated rank replacement | `/eom/update` deletes before processing input | Validate first, authorize an administrator, use a transaction/atomic replacement strategy |
| Historical EOM lacks user names | Historical query selects Worker `name` | Populate `workerId.userId` consistently and project safe public fields |

### Priority 2 — correctness, completeness, and maintainability

- Protect multi-document changes, prevent duplicate role profiles, validate referenced records, and define deletion/orphan policies.
- Normalize categories (`Electrical` in constants versus `Electrical work` in the posting form); image lookup uses lowercased category keys, so inconsistent labels can yield missing icons.
- Use a numeric duration with explicit units and a defined money representation; validate budgets, hourly rates, ratings, and time ranges.
- Fix Worker profile phone display to read `workerData.userId.phone` after a safe API response is defined.
- Distinguish empty data from loading/errors. EOM and client/job cards can otherwise show indefinite spinners.
- Load current Worker once rather than inside every RecommendedJobCard; avoid one profile and one client request per card. Add pagination and deliberate public response projections.
- Implement upload ownership, unique filenames, size/type limits, retries, and deletion cleanup. The current helper labels every upload `.jpg` regardless of the original media type.
- Replace static earnings, booking, availability, weather warnings, and profile statistics with real data only after their backend contracts exist.
- Establish linting, formatting, test tooling, runtime pinning, and SDK-compatible direct dependencies. Keep an Expo upgrade separate from feature changes so regressions are easier to identify.

## 12. Adding features and modifying the project

### Where to make a change

| Feature / modification | Backend work | Frontend work |
| --- | --- | --- |
| User/profile field | User/Client/Worker schema, auth mapping, validated update/read projection | Auth form, profile card, shared inputs |
| New job field | Job schema, create/update validation, response shape, existing-data migration | Add-job form, job cards/details, validation |
| Apply for a job | Authenticated atomic addition to `interestedHandymen`, duplicate/status checks | Worker job-details action; client applicant list |
| Schedule a worker | Authorized assignment, availability/conflict policy, date/time validation | Interested workers and calendar screens; bookings/myjobs lists |
| Job completion/earnings | Authorized status transitions; authoritative cost/fee calculation | Worker My Jobs, job detail, earnings summary/list |
| Search or nearby jobs | Filtered/paginated query; geo fields and indexes if location-based | Client Search and worker NearbyJobs components |
| Favorites screen | Safe populated favorite-worker query or explicit public worker reads | Client Favorites tab, reuse worker cards |
| EOM automation | Scoring definition, idempotent monthly job, validated ranking writes | Existing EOM cards/leaderboard and empty states |
| Image workflow | Ownership/auth bridge or upload API, metadata and cleanup | Picker, upload utility, progress/error handling |
| AI estimation | Server-side provider adapter, secret config, validation, timeout/rate limit | Call your API, display an editable estimate and recoverable error |
| UI branding | Usually none | Tailwind theme, asset maps, fonts, common components |

### A repeatable feature workflow

1. **Define behavior and permissions.** Identify which role acts, which record it owns, accepted inputs, response shape, empty/error states, and retry behavior. For job actions, specify valid status transitions.
2. **Model the data.** Modify the appropriate schema, plan indexes and existing-data migration, and distinguish User IDs from profile IDs. Schema edits do not automatically backfill old documents.
3. **Implement the backend contract.** Add validation and authenticated ownership checks, implement controller/service logic, add the domain route, and mount a new router in `backend/index.js` only when adding a new domain.
4. **Implement the frontend integration.** Use a shared API layer once introduced; fetch session/profile once, handle loading/errors/empty data, and update/refetch affected lists after mutations.
5. **Wire navigation and visuals.** Add screen routes under a deliberate layout, reuse common components, use parameter hooks, and keep public route paths consistent.
6. **Verify the behavior.** Exercise success, invalid input, unauthenticated, wrong-role, other-user ownership, empty data, and retry/concurrency cases relevant to the feature.
7. **Update documentation.** Record endpoint contracts, data/environment changes, setup steps, and changed feature status here.

### Suggested structure as complexity grows

The following directories are proposals, not existing modules:

```text
backend/
  config/          # Validated environment configuration and DB connection
  middleware/      # Authentication, authorization, validation, error handling
  services/        # Job transitions, booking rules, earnings, AI/storage adapters
  tests/           # API and business-rule tests
frontend/
  services/        # Shared HTTP client and domain API functions
  hooks/           # Reusable data fetching and mutation hooks
  context/         # Session/profile provider
```

Keep controllers responsible for request/response handling and put reusable business rules in services. Avoid implementing the same rule independently in UI and API; client validation improves usability, while the server must enforce correctness.

### Example: implementing “Apply for the job”

Introduce a proposed `POST /job/:id/applications` endpoint. Authenticate the user, resolve their Worker profile, confirm the job accepts applications, and use an atomic operation such as `$addToSet` to prevent duplicates. Derive the Worker ID from the token rather than accepting an arbitrary applicant ID. Return an intentional response and distinguish duplicate application, unavailable job, and missing job.

Then connect the existing button in `worker/home/jobdetails.jsx`, disable it during submission, show applied state, and load actual applicant profiles in `interestedHandymen.jsx`. Restrict applicant visibility and scheduling to the job's Client. Verify two simultaneous applications cannot create duplicates and one client cannot schedule another client's job.

For booking, define timezones, duration, overlap rules, cancellation policy, and concurrent reservation behavior before wiring the calendar. A generic update of `scheduled: true` does not enforce availability.

## 13. Testing and troubleshooting

### Available scripts

| Directory | Command | Current meaning |
| --- | --- | --- |
| `backend` | `npm run dev` | API with nodemon reload |
| `backend` | `npm start` | API with Node |
| `backend` | `npm test` | Placeholder that intentionally exits with failure; no suite |
| `frontend` | `npm start` | Expo development server |
| `frontend` | `npm run android` / `npm run ios` | Start Expo and target emulator/simulator |
| `frontend` | `npm run web` | Web startup request; dependencies/setup incomplete |

There are no configured frontend test/lint scripts. Add meaningful integration tests for authentication, ownership, signup/profile atomicity, filtered queries, and job transitions first. Use a disposable test database. Frontend tests should target navigation, session expiry, forms, mutation feedback, and loading/empty/error states; provider integrations need controlled mocks plus separate integration checks.

### Manual smoke checklist

- Start the API and confirm database connectivity; verify `/job` returns JSON.
- Sign in as both synthetic roles and confirm each `mydata` endpoint returns its matching profile; test missing/expired tokens.
- Verify both home screens handle an empty database/current-month EOM gracefully after empty-state repairs.
- Create/read a job through the API, then test the repaired posting form with the current client's identity.
- Test favorites toggling and persistence after a reload.
- Navigate job lists/details, EOM, and booking screens; inspect missing parameters and back navigation.
- Test upload denial/network failure and AI failure separately; basic job creation should have a usable path without them.
- As lifecycle features are implemented, test cross-user access and concurrent operations, not only button success.

### Common symptoms

| Symptom | Check |
| --- | --- |
| Network error from app | All hard-coded hosts/ports, device reachability, backend process, firewall |
| API listens but reads time out | MongoDB connection and `MONGO_URI`; listener starts before DB is ready |
| Signup returns server error | Backend drops required phone; forms overwrite email with phone |
| Login rejects an email | Endpoint expects username, despite frontend state variable `email` |
| Protected request returns `401` / `403` | Missing token / invalid or expired token; expiry is one hour |
| Role switch shows no profile | Development button changes navigation only; corresponding profile may not exist |
| Worker/client filtered jobs are wrong | Route/controller parameter-name mismatch |
| Blank client details or hanging cards | Invalid hard-coded Client ID, dangling references, failed client fetch |
| Assigned worker becomes `null` | Invalid `scheduled` match in Worker population |
| EOM spinner never resolves | No entry for API server's current month; UI lacks empty state |
| Calendar Confirm throws | Missing `router` import; booking persistence also absent |
| Job detail parameter error | Duplicate dynamic detail uses `router.query`; use Router parameter hooks |
| Expo client reports incompatibility | Match SDK 51 client or plan a controlled SDK upgrade |
| Web build asks for dependencies | Web dependencies are not fully declared |
| Firebase upload denied | Storage rules, bucket configuration, missing Firebase authentication bridge |
| AI duration fails | Embedded provider key/model, provider access, network; add server-side handling |
| Styles/fonts differ across screens | NativeWind scan paths, loaded Montserrat versus legacy theme font names |

### Verification performed for this guide

All 18 backend JavaScript files passed `node --check`. A static scan found no missing relative frontend imports/assets, and all four Expo-configured image assets exist. API mounts, routes, model fields, package scripts, and dependency/lockfile metadata were inspected against source. The unusual auth controller import was verified to resolve.

Dependencies were not installed in this checkout during documentation work. The API was not started against a database, the mobile app was not bundled/launched, and Firebase/Gemini access was not exercised. These static checks are not an end-to-end test or a claim that the existing workflows pass.

## 14. Deployment and operations

No hosting configuration, Dockerfile, release workflow, EAS configuration, database migration system, monitoring, or backup automation is included. `app.json` defines the name/slug `Fixr`, scheme `Fixr`, portrait/light presentation, images, and router plugin; it does not define complete store-release configuration.

Before a shared staging or production deployment, complete the Priority 0 repairs and establish:

- A reproducible Node/Expo toolchain, CI checks, and separate development/staging/production configuration.
- A reachable HTTPS API, appropriate browser CORS policy, secret management, validated startup configuration, and database readiness checks.
- Authorized data access, protected uploads, bounded/validated inputs, safe error responses, and logs without passwords/tokens.
- Database indexes/migrations, backup/restore verification, reference/deletion policies, and transaction support where required.
- Mobile identifiers/signing and a tested build pipeline; generate/maintain complete native projects as needed rather than relying on the partial `ios/` metadata.
- Health/readiness endpoints, process supervision, graceful shutdown, monitoring, and a documented rollback procedure.

Maintain this guide alongside implementation: when replacing a placeholder, fixing a defect, or adding an environment variable, update its status and contract here so the next developer can distinguish established behavior from planned work.
