<div align="center">

# 💰 Expense-Tracker

### Personal finance ledger, budgets, and spending charts

**Expense-Tracker** is a clean, full-stack personal finance orchestration system engineered to map transactional income and expenditure trajectories. By implementing strict category isolation alongside real-time analytical data aggregation, the framework converts raw transaction sequences into structured, interactive financial overviews, enabling users to monitor micro-spending habits, set balancing budgets, and audit localized cash flows.

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

<p align="center">
  <a href="https://github.com/shreeharsh-patil/Expense-Tracker/stargazers"><img alt="Stars" src="https://badgen.net/github/stars/shreeharsh-patil/Expense-Tracker?color=47A248&icon=github"></a>
  <a href="https://github.com/shreeharsh-patil/Expense-Tracker/issues"><img alt="Issues" src="https://badgen.net/github/issues/shreeharsh-patil/Expense-Tracker?color=47A248&icon=github"></a>
  <a href="LICENSE"><img alt="License" src="https://badgen.net/badge/license/MIT/47A248"></a>
</p>

</div>

---

## 🏛️ Architecture & Stream Design Pattern

Standard financial dashboards encounter performance issues when recalculating multi-category arrays during continuous database modifications. Expense-Tracker resolves this by decoupling transaction I/O data pipelines from analytical chart-drawing threads, using unified state managers to feed real-time calculations directly to front-end visualization models without reloading the app.

```mermaid
graph TD
    subgraph Client Presentation Workspace
        A["🎨 UI Interface Shell <br><i>(React.js / Tailwind CSS)</i>"]
        B["📊 Visualization Engines <br><i>(Chart.js / Recharts Framework)</i>"]
        C["📥 State Context Store <br><i>(Unified Ledger Reducer)</i>"]
    end

    subgraph Server Processing Layer
        D["🔌 Secure API Router <br><i>(Express MVC Handlers)</i>"]
        E["🛡️ Validation Interceptor <br><i>(Schema Sanitizer middleware)</i>"]
        F["🧠 Aggregation Logic Core <br><i>(Math Metrics & Category Groups)</i>"]
    end

    subgraph Persistence Layer
        G["💾 High-Throughput DB <br><i>(MongoDB Atlas / Mongoose ODM)</i>"]
    end

    A <-->|User Activity Events| C
    C -->|Hydrate Visual States| B
    C <-->|Asynchronous JSON Requests| D
    D --->|Sanitize Payloads| E
    E --->|Map Ledger Document Records| F
    F <-->|Optimized Indexes & Queries| G

    style A fill:#20232A,stroke:#61DAFB,stroke-width:2px,color:#fff
    style B fill:#34B7F1,stroke:#209CEE,stroke-width:2px,color:#fff
    style C fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    style D fill:#000000,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff
    style F fill:#f1c40f,stroke:#f39c12,stroke-width:2px,color:#333
    style G fill:#47A248,stroke:#116117,stroke-width:2px,color:#fff
```

> [!NOTE]
> **Performance Architecture Strategy**: Analytical arrays are aggregated using MongoDB grouping indexes on the database layer wherever possible. This ensures complex historical computation work scales smoothly, shifting calculations away from user mobile viewports or primary web execution paths.

### 🔄 End-to-End Transaction Processing Lifecycle

The sequence blueprint below captures the asynchronous data sync that occurs when logging new financial line-items into the system:

```mermaid
sequenceDiagram
    autonumber
    actor User as Account Owner
    participant UI as React Client Dashboard
    participant ST as Local Context State
    participant AP as Express Backend API
    participant DB as MongoDB Cluster

    User->>UI: Submit Income/Expense Form Data
    UI->>ST: Dispatch Optimistic State Action
    Note over ST: Interface immediately shifts total balance graphics
    UI->>AP: HTTP POST /api/v1/transactions
    
    rect rgb(20, 30, 20)
        note over AP: Server-Side Sanitization Window
        AP->>AP: Validate numeric scales & absolute positive floats
        AP->>DB: Write Transaction Document Map (Schema strict)
        DB-->>AP: Write Confirmation Acknowledgement
    end

    AP-->>UI: Return Validated Persistent Record Object
    alt Transaction Write Fails
        AP-->>UI: Throw Exception Packet
        UI->>ST: Rollback Optimistic Interface State changes
        UI-->>User: Alert Interruption Notification Block
    end
```

## 🛠️ Production Pipeline Implementation

| Component | The Technical Challenge | Our Architecture Solution |
| :--- | :--- | :--- |
| **📉 Real-Time Analytics** | Repeated structural iterations over large data sets can stutter interface scroll behaviors. | Employs memoized compute hooks (`useMemo`) to refresh visual vector metrics only when fundamental tracking matrices change. |
| **🛡️ Schema Safety** | Malformed input objects or missing data parameters cause runtime failures in the database mapper. | Integrates Mongoose data schema layer rules alongside strict backend request verification, filtering out input formatting errors. |
| **🏷️ Smart Tag Isolation** | Overlapping descriptions mess up expense categorizations and distort analytics data. | Uses clear structural schema arrays that strictly separate incomes from expenses right at the payload level. |
| **📱 Unified Presentation** | Dense tabular tracking fields break and overlap on small mobile screens. | Utilizes an adaptive design framework powered by Tailwind flex-grid properties to ensure seamless scaling across all screen sizes. |

## 🎨 Interface Showcase

*(Interface mockup or screenshot of the application could go here)*

## Run Spendly locally

The root development script runs the Express application and watches Tailwind CSS for its server-rendered interface. The separate Next.js UI under `frontend/` is optional; its development API proxy expects Express on port 5001.

### Express UI and API

Use Node.js 22 or newer, npm, and a disposable development MongoDB database.

```sh
npm install
npm run install:backend
```

Create `backend/.env` with:

- `MONGODB_URI` — your development MongoDB connection URL (`MONGO_URL` is also accepted).
- `SECRET_KEY` — a strong random session secret.
- `PORT` — optional; Express defaults to `5001`. Leave this unchanged when using the Next.js frontend’s default proxy.

Run `npm run dev` from the repository root and open [http://localhost:5001](http://localhost:5001). To run Express alone, use `npm run dev:backend`.

### Optional Next.js UI

With Express already running on port 5001:

```sh
npm ci --prefix frontend
npm run dev --prefix frontend
```

Open [http://localhost:3000](http://localhost:3000). A production compilation of this frontend can be checked with `npm run build --prefix frontend`.

### Backend tests

Run `npm test --prefix backend`. The test helper starts a temporary MongoDB instance with `mongodb-memory-server`; the first run may need to download a MongoDB binary. Do not point these tests at a personal or production database.

---

## 📁 Framework Directory Architecture

```
root
├─ config/                          (System Connections Core)
│  └─ db.js                         (Asynchronous MongoDB network link bindings)
├─ controllers/                     (API Controller Core: Houses resource CRUD logic operations)
│  └─ transaction.controller.js      (Endpoints handler: Fetch records, commit line items, erase logs)
├─ models/                          (Strict Database Schema Schematics)
│  └─ Transaction.js                (Mongoose schema matching description, category, amount, timestamp)
├─ routes/                          (API Sub-router Matrices)
│  └─ transactions.js               (Path mapping boundaries hitting controller blocks)
├─ client/                          (React Client Interface Workspace)
│  ├─ src/
│  │  ├─ components/                (Modular Interface Component Bricks)
│  │  │  ├─ Balance.js              (Aggregated current balance state viewer)
│  │  │  ├─ IncomeExpenses.js       (Double-column cash-flow component summary logs)
│  │  │  ├─ TransactionList.js     (Reactive tabular list parsing data strings)
│  │  │  └─ AddTransaction.js      (Validated data capture transaction form)
│  │  ├─ context/                   (Global React State Architecture)
│  │  │  ├─ AppState.js             (Unified Context Provider wrapper)
│  │  │  └─ AppReducer.js           (State mutation definitions processing raw API updates)
│  │  └─ App.js                     (Main rendering workspace mounting client frames)
│  └─ package.json                  (Client layer explicit scripts configuration)
├─ package.json                     (Root deployment scripts & global dependencies manifest)
└─ README.md                        (Unified platform system documentation)
```

## ⚖️ Legal Guidelines & Disclaimer

> [!WARNING]
> This platform is provided under the terms of the MIT License. It operates independently as a custom financial tracking utility, automation test simulation, and student software engineering portfolio artifact. The application does not natively interface with legal banking APIs or provide official regulatory audit compliance. Users assume absolute accountability regarding database protection keys and alignment with localized consumer privacy regulations.

## 👤 Project Author

Developed and Maintained by **Shreeharsh Patil**.

Feel free to contact me or submit issues via:
* **Email**: shreeharsh.dev@gmail.com
* **GitHub Profile**: [github.com/shreeharsh-patil](https://github.com/shreeharsh-patil)
