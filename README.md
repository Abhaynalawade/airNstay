# airNstay

AirNstay is a full‑stack travel booking application:
- Frontend: Angular (UI, payments, booking flows)
  - Key files: [Frontend/package.json](Frontend/package.json), [`AppModule`](Frontend/src/app/app.module.ts) ([Frontend/src/app/app.module.ts](Frontend/src/app/app.module.ts))
  - Payment components: [`PackagePaymentComponent`](Frontend/src/app/package-payment/package-payment.component.ts), [`FlightPaymentComponent`](Frontend/src/app/flight-payment/flight-payment.component.ts), [`HotelPaymentComponent`](Frontend/src/app/hotel-payment/hotel-payment.component.ts)
- Backend: Spring Boot (REST APIs)
  - Key files: [Backend/pom.xml](Backend/pom.xml), [Backend/README.md](Backend/README.md)

Project structure (top-level)
- Backend/ — Spring Boot backend (Maven)
- Frontend/ — Angular frontend
- .git/ — repo metadata (existing remote configured)

Prerequisites (local development — Windows)
- Java 11+ and Maven (or use included Maven wrapper)
- Node 16+ and npm (or yarn)
- Optional: Angular CLI if you prefer `ng` commands
- Git
- If using HTTPS Git push: a GitHub Personal Access Token (PAT) or configure SSH keys

Quick start — Backend (Windows PowerShell)
1. Open terminal at repository root:
   cd "c:\Users\2440795\OneDrive - Cognizant\Desktop\airNstay"
2. Build and run with Maven wrapper:
   - Build: .\Backend\mvnw.cmd -f .\Backend\ clean package
   - Run: .\Backend\mvnw.cmd -f .\Backend\ spring-boot:run
   Or run the generated jar: java -jar Backend\target\<artifact>.jar

Quick start — Frontend (Windows PowerShell)
1. cd Frontend
2. Install and serve:
   npm install
   npm run start    # or ng serve
3. Open http://localhost:4200

Notes and configuration
- Database: Backend contains a local DB file at `Backend/data/dcbapp.mv.db` (check `application.properties` if present). Ensure the backend starts with the expected datasource settings.
- Payment gateway: Razorpay is used in payment components. Replace keys and configure backend endpoints before making real payments. See [`PackagePaymentComponent`](Frontend/src/app/package-payment/package-payment.component.ts) and [`FlightPaymentComponent`](Frontend/src/app/flight-payment/flight-payment.component.ts).
- API base URL: update frontend services to point to your running backend (search for base URLs in `Frontend/src/app`).
- If you need to change the commit author displayed on GitHub: commits show the author name/email encoded in the commit. To update existing commits author info see Git docs (amend single commit or rewrite history) — careful with force pushes.

Build for production
- Frontend: from Frontend/ run `npm run build` (or `ng build --configuration production`). Deploy `dist/` files to static host.
- Backend: build using Maven and deploy the generated jar.

Running tests
- Backend: mvn test (in Backend/)
- Frontend: npm test (in Frontend/)

Common Git push issues
- If you get HTTP 403 when pushing: ensure Git is authenticated as the GitHub user who owns the target repo. Remove cached credentials via Windows Credential Manager or use SSH. Update git remote if needed:
  - Set remote: git remote set-url origin https://github.com/Abhaynalawade/airNstay.git
  - Force push only if you intend to rewrite remote history: git push -u origin main --force

Useful file links
- [Backend/pom.xml](Backend/pom.xml)
- [Backend/README.md](Backend/README.md)
- [Frontend/package.json](Frontend/package.json)
- [`AppModule` — Frontend/src/app/app.module.ts](Frontend/src/app/app.module.ts)
- [`PackagePaymentComponent`](Frontend/src/app/package-payment/package-payment.component.ts)
- [.git/config (local repo remote)](.git/config)
