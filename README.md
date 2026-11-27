# Pathology Mini Module (Spring Boot + JPA + Angular + MySQL)

Features: Test Master (add/list/search), Test Orders (create/list today, unique order number),
Result Entry (value + notes, mark Completed, view completed), printable HTML report (save as PDF).

## Folder structure
```
pathology-module/
├── backend/            Spring Boot 3 (Java 17, Maven)
│   └── src/main/java/com/pathology/{config,controller,dto,entity,exception,repository,service}
└── frontend/           Angular 17 (standalone components)
    └── src/app/{models,services,pages/{test-master,test-order,result-entry}}
```

## Prerequisites
- JDK 17+, Maven 3.8+
- MySQL 8 running on localhost:3306
- Node.js 18.13+ (or 20+) and npm

## 1) Backend
1. Start MySQL in Laragon. The default configuration uses the Laragon credentials (`root` with no password).
   If your MySQL credentials differ, set `DB_USERNAME` and `DB_PASSWORD` before starting the backend.
   The database `pathology_db` is created automatically; tables are auto-created by JPA.
2. Run:
```
cd backend
mvn spring-boot:run
```
Backend starts at http://localhost:8080 (5 demo tests are inserted on first start).

## 2) Frontend
```
cd frontend
npm install
npm start
```
Open http://localhost:4200

## REST APIs
| Method | URL | Purpose |
|--------|-----|---------|
| POST | /api/tests | Add test |
| GET | /api/tests?search=blood | List / search tests by name |
| POST | /api/orders | Create order (auto order no: ORD-yyyyMMdd-0001) |
| GET | /api/orders/today | Today's orders |
| GET | /api/orders?status=PENDING | Orders by status |
| POST | /api/orders/{id}/result | Save result, mark order COMPLETED |
| GET | /api/orders/{id}/result | View result of an order |
| GET | /api/results | All completed results |
| GET | /api/orders/{id}/report | Printable HTML report (Ctrl+P -> Save as PDF) |

## Functional flow (for the demo)
1. **Test Master** -> add tests (name, code, sample type, normal range, price); search by name.
2. **Test Orders** -> enter patient name, phone, select test -> order number generated -> appears in Today's list.
3. Click **Enter Result** (goes to Result Entry with the order pre-selected) -> enter value + notes -> Save.
   Order becomes COMPLETED; result appears in Completed Results; open the printable report.

## Code flow
Angular component -> `ApiService` (HttpClient) -> Controller (validation `@Valid`) -> Service (business rules)
-> Repository (Spring Data JPA) -> MySQL. Errors are returned as `{ "message": "..." }` by `GlobalExceptionHandler`
and shown as alerts in the UI.

## Troubleshooting
- "Access denied for user" -> fix MySQL credentials in application.properties.
- UI shows "Cannot load..." -> backend not running on port 8080 (CORS allows http://localhost:4200 only).
- Port 8080 in use -> change `server.port` AND `baseUrl` in `frontend/src/app/services/api.service.ts`.
