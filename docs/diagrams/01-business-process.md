# 01 — Business process (As-Is / To-Be)

devtools-design-web คือแค็ตตาล็อกงานออกแบบแบบข้อความล้วน (ไม่มีรูป) บน App shell เริ่มด้วยงานตัวอย่าง 2 ชิ้นจาก `data/works.json` ผู้ใช้เพิ่ม ค้นหา เปลี่ยนสถานะ ลบ (มี Undo) และ export/import JSON ได้ โดยข้อมูลอยู่ใน localStorage ของเบราว์เซอร์ ส่วน `/api/mcp` เปิดเฉพาะงานตัวอย่างที่เผยแพร่

Last reviewed: 2026-11-28 · commit `17b31a6`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / DesignCatalogue"]
  SEEDJ["data/works.json (2 seed works)"] --> PAGE
  PAGE --> LOAD["on load: parseStoredWorks(localStorage design-v1)"]
  LOAD -->|"bad JSON, unknown status, overlong text"| REPAIR["repair or fall back to seed"]
  LOAD --> LIST["works list, status counts, approved count"]
  LIST --> FIND["filter by status, search title, type, tool, status"]
  LIST --> ADD["createWork: title max 80, up to 8 tools de-duplicated, status"]
  LIST --> STAT["change status / remove with Undo"]
  ADD --> SAVE["write works to localStorage"]
  STAT --> SAVE
  SAVE -->|"storage full or blocked"| NOSAVE["change kept in page only"]
  LIST --> EXP["Export versioned JSON file"]
  IMP["Import backup file"] --> VAL["importWorks: validate, BOM-tolerant, merge by id"]
  VAL -->|"at least 1 new id"| SAVE
  VAL -->|"invalid file or only known ids"| NOCHG["notice shown, list unchanged"]
  AGENT["MCP client"] --> RPC["POST /api/mcp (lib/mcp.ts handler)"]
  RPC -->|"get_all, get_by_id, search"| SEEDJ
  RPC -->|"unknown tool or method"| ERR["top-level JSON-RPC error"]
  RPC -->|"known tool, bad args"| TERR["result.isError true (no top-level error)"]
  PAGE -.->|"errors only, if DSN set"| SENTRY["Sentry (request, user, breadcrumbs, extra, URL queries removed; error text otherwise sent)"]
  PUSH["push or PR to main"] --> CI["GitHub CI: lint, typecheck, tests with coverage gate, build, security scan (no deploy job)"]
  PUSH -.->|"separate path"| VDEP["Vercel deploy: Vercel Git link builds each push to main, production updates when the build succeeds (verified 2026-11-28)"]
```

Sources: `components/design-catalogue.tsx`, `lib/works.ts`, `lib/catalogue.ts`, `data/works.json`, `lib/mcp.ts`, `app/api/mcp/route.ts`, `lib/site.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- Sentry (`lib/sentry.ts`): `beforeSend` ลบ request, user, breadcrumbs, extra, contexts นอก platform, ตัด query/hash ใน URL/ข้อความ error และลบ frame vars; ไม่ได้กรองข้อมูลอื่นในข้อความ error; ข้อมูลหน้าเว็บอยู่ในเบราว์เซอร์ ยกเว้น error report เมื่อมี DSN
- `/api/mcp`: tool หรือ method ที่ไม่รู้จักคืน `error` ระดับบน ส่วน tool ที่มีอยู่แต่อาร์กิวเมนต์ผิดคืน `result.isError: true` (client ต้องตรวจทั้งสองแบบ)
- Import บันทึกเฉพาะเมื่อมี id ใหม่อย่างน้อย 1 รายการ; ไฟล์ไม่ถูกต้องหรือมีแต่ id เดิมแจ้งผลโดยไม่เปลี่ยนรายการ
- งานที่ผู้เยี่ยมชมเพิ่มอยู่ในเบราว์เซอร์เท่านั้น MCP เห็นเฉพาะงานตัวอย่างใน `data/works.json`
- Undo หลัง import id เดิมจะเก็บสำเนาที่ import และไม่คืนสถานะก่อนลบ; โฟกัสไม่ย้ายเมื่อเปลี่ยนสถานะแล้วแถวหายจากรายการ (PRODUCT.md §Known limits)
- `lib/site.ts` ใช้ `NEXT_PUBLIC_SITE_URL` หรือค่าเริ่มต้น `https://design.bookchaowalit.com` สำหรับ metadata, robots, sitemap
- ไม่มี workflow deploy ใน repo; Vercel Git link ของโปรเจกต์ `bookchaowalit-design-frontend` deploy push ไป `main` (ตรวจผ่าน Vercel API 2026-11-28); production รันตรงกับ `main` HEAD 38d512f (deploy ผ่าน Vercel Git, ตรวจ 2026-11-28)

## To-Be (จาก docs/UPGRADE-PLAN.md §Backlog และ PRODUCT.md)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["GitHub CI (checks only)"]
  PUSH --> GIT["Vercel Git link to devtools-design-web (not gated by CI unless Deployment Checks set [ต้องยืนยัน])"]
  GIT --> LIVE["design.bookchaowalit.com runs latest main"]
  SEEDJ["data/works.json"] --> PAGE["DesignCatalogue"]
  THUMB["proposal, not approved: optional validated thumbnail URL per work (P2)"] --> PAGE
```

Sources: `docs/UPGRADE-PLAN.md` (P1 canonical domain, P2 thumbnail and unused deps), `PRODUCT.md` (owner action D9)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | deploy ด้วย CLI และ Git link ชี้ repo เก่า → เชื่อม Vercel Git กับ `devtools-design-web` | done | owner | `PRODUCT.md` owner action D9; Vercel API 2026-11-28: project `bookchaowalit-design-frontend` Git link → `bookchaowalit-website/devtools-design-web`, production branch `main` |
| G2 | ไม่มีรูปประกอบงาน → thumbnail ต่องาน (URL ที่ validate พร้อม provenance) เป็นตัวเลือก | decide | owner | `docs/UPGRADE-PLAN.md` P2 (ขัดกับ PRODUCT.md "No images" จึงต้องให้ owner ยืนยันก่อนเริ่ม) |
| G3 | `lucide-react` ยังอยู่ใน `package.json` แต่ไม่มี import ใน app, components, lib → ถอด dependency ที่ไม่ใช้ | todo | claude | `docs/UPGRADE-PLAN.md` P2; `package.json` |
| G4 | ค่า `NEXT_PUBLIC_SITE_URL` บน production ยังไม่ยืนยัน (โค้ดมีค่าเริ่มต้นเป็นโดเมนจริง) → ยืนยัน canonical domain | decide | owner | `docs/UPGRADE-PLAN.md` P1; `lib/site.ts` |

## Open questions

- `NEXT_PUBLIC_SENTRY_DSN` และ `NEXT_PUBLIC_SITE_URL` บน production ตั้งไว้หรือไม่
