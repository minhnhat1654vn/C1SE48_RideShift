# 🚀 DEPLOY.md — Đưa RideShift lên mạng MIỄN PHÍ (Vercel + Render + Neon)

> Hướng dẫn từng cú click cho phương án **A**: frontend lên Vercel, backend lên Render,
> database PostGIS lên Neon. Tổng chi phí: **0đ**. Thời gian làm theo: **~45–60 phút**
> (lần đầu backend build + seed mất thêm 5–10 phút chờ).
>
> Áp dụng cho nhánh `feat/deploy-free-tier` (đã chứa các patch cross-domain bắt buộc).
> Đọc xong nếu cần sơ đồ kiến trúc: xem mục "Kiến trúc khi deploy" cuối file.

---

## Mục lục

1. [Chuẩn bị trước khi bắt đầu](#1-chuẩn-bị-trước-khi-bắt-đầu)
2. [Bước 1 — Database: tạo PostGIS trên Neon](#2-bước-1--database-tạo-postgis-trên-neon)
3. [Bước 2 — Backend: deploy FastAPI lên Render](#3-bước-2--backend-deploy-fastapi-lên-render)
4. [Bước 3 — Frontend: deploy Next.js lên Vercel](#4-bước-3--frontend-deploy-nextjs-lên-vercel)
5. [Bước 4 — Giữ ấm free tier bằng UptimeRobot](#5-bước-4--giữ-ấm-free-tier-bằng-uptimerobot)
6. [Bước 5 — Kiểm thử end-to-end](#6-bước-5--kiểm-thử-end-to-end)
7. [Troubleshooting — lỗi thường gặp](#7-troubleshooting--lỗi-thường-gặp)
8. [Bảng biến môi trường tổng hợp](#8-bảng-biến-môi-trường-tổng-hợp)
9. [Giới hạn của gói free](#9-giới-hạn-của-gói-free)
10. [Kiến trúc khi deploy](#10-kiến-trúc-khi-deploy)

---

## 1. Chuẩn bị trước khi bắt đầu

### 1.1. Merge nhánh deploy vào main

Render/Vercel build từ nhánh bạn chọn — đơn giản nhất là merge nhánh này vào `main`:

1. Mở `https://github.com/minhnhat1654vn/C1SE48_RideShift/pull/new/feat/deploy-free-tier`
2. Đặt tiêu đề PR (VD: `[Task 69] Deploy free-tier: cross-domain cookie, PORT env, DEPLOY.md`) → **Create pull request** → **Merge pull request**.
3. Nếu muốn giữ quy trình nhóm (rule.md), nhờ 1 thành viên approve trước khi merge.

> Không muốn merge ngay? Render và Vercel đều cho chọn nhánh khi tạo service —
> chọn `feat/deploy-free-tier` ở bước sau cũng chạy được.

### 1.2. Nhánh này đã thay đổi gì? (đã push sẵn, bạn không cần sửa code)

| File | Thay đổi | Vì sao cần |
|---|---|---|
| `backend/app/config.py` | Thêm `SESSION_COOKIE_SAMESITE` / `SESSION_COOKIE_SECURE` đọc từ env | Vercel và Render là **2 domain khác nhau** — cookie phiên admin chỉ được trình duyệt gửi qua fetch cross-site khi `samesite=none` + `secure=true` |
| `backend/app/auth.py` | Cookie dùng 2 biến env trên (mặc định giữ nguyên hành vi cũ) | Như trên; local Docker **không bị ảnh hưởng** |
| `backend/Dockerfile` | CMD dạng shell `--port ${PORT:-8000}` | Render cấp cổng HTTP qua biến môi trường `PORT`, không phải 8000 cứng |
| `frontend/src/app/page.tsx` | Ping `/health` qua `apiUrl()` thay vì route keepalive | Giữ ấm backend + đúng chuẩn cả 2 chế độ Docker/gateway |
| `frontend/src/app/api/backend-keepalive/route.ts` | **Đã xóa** | Route spawn script theo đường dẫn sandbox cũ, không tồn tại khi deploy → chỉ gây 404 và rủi ro crash |
| `.env.example`, `backend/.env.example` | Tài liệu hóa biến mới | Tham khảo khi điền env |

### 1.3. Tài khoản cần tạo (đều miễn phí, không cần thẻ tín dụng)

| Dịch vụ | Link | Dùng cho | Đăng nhập bằng |
|---|---|---|---|
| **Neon** | https://neon.tech | PostgreSQL 16 + PostGIS | GitHub |
| **Render** | https://render.com | Backend FastAPI (Docker) | GitHub |
| **Vercel** | https://vercel.com | Frontend Next.js | GitHub |
| **UptimeRobot** | https://uptimerobot.com | Giữ ấm backend (tùy chọn nhưng nên có) | Email |

> Mẹo: đăng ký cả 4 bằng cùng 1 email + GitHub account để khỏi nhầm.

### 1.4. Quy ước ký hiệu trong hướng dẫn

- `<backend-url>` = URL backend Render sau khi tạo, dạng `https://rideshift-backend-xxxx.onrender.com`
- `<frontend-url>` = URL frontend Vercel sau khi tạo, dạng `https://c1se48-rideshift.vercel.app` (hoặc `...-xxxx.vercel.app`)
- **Không bao giờ** thêm dấu `/` cuối vào URL khi điền vào biến môi trường.

---

## 2. Bước 1 — Database: tạo PostGIS trên Neon

### 2.1. Tạo project

1. Vào https://neon.tech → **Sign up** → chọn **Continue with GitHub** → authorize.
2. Màn hình đầu tiên hỏi tạo project: **Project name** = `rideshift`, **Postgres version** = 16 (hoặc mặc định), **Region** = chọn `Singapore` (gần Việt Nam, giảm latency) → **Create project**.
3. Chờ ~10 giây project khởi tạo xong.

### 2.2. Bật extension PostGIS (BẮT BUỘC)

Code backend yêu cầu PostGIS — `backend/app/schema.sql` sẽ **từ chối khởi động** nếu thiếu:

1. Sidebar trái → **SQL Editor** (icon terminal).
2. Dán lệnh sau → **Run**:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

3. Xác nhận đã cài thành công:

```sql
SELECT postgis_version();
```

→ phải trả về một dòng kiểu `3.4 USE_GEOS=1 USE_PROJ=1 USE_STATS=1`.

> Đừng tạo gì khác — toàn bộ 25 bảng / 6 schema backend **tự tạo lúc boot**.

### 2.3. Lấy connection string (điểm dễ sai nhất — đọc kỹ)

1. Sidebar trái → **Dashboard** → khối **Connection Details** (hoặc nút **Connect** góc phải trên).
2. Trong mục connection string, **tắt/chọn tab "Direct connection"** — KHÔNG dùng chuỗi có chữ `-pooler` trong hostname.
   - ✅ Đúng: `postgresql://user:pass@ep-xxx-123456.ap-southeast-1.aws.neon.tech/neondb?sslmode=require`
   - ❌ Sai: `...ep-xxx-123456-pooler.ap-southeast-1.aws.neon.tech...`
3. Copy chuỗi đó vào chỗ an toàn (không commit vào repo!).

> **Vì sao phải dùng direct?** Pipeline dataset lúc boot dùng session-level
> `pg_advisory_lock(14876)` (`backend/app/services/trend.py`). Qua PgBouncer
> transaction mode (pooler) lock có thể rơi vào connection khác → pipeline log lỗi
> hoặc chạy đúp. Kết nối trực tiếp thì đúng semantics.

---

## 3. Bước 2 — Backend: deploy FastAPI lên Render

### 3.1. Tạo Web Service

1. Vào https://dashboard.render.com → nút **New +** → **Web Service**.
2. Nếu được hỏi kết nối Git: chọn **Deploy an existing repo from GitHub** → authorize Render → chọn repo `minhnhat1654vn/C1SE48_RideShift` → **Connect**.
3. Điền form:
   - **Name**: `rideshift-backend`
   - **Project**: tạo mới `rideshift` (nếu hỏi)
   - **Language / Runtime**: `Docker` (Render tự phát hiện `backend/Dockerfile` khi Root Directory đúng)
   - **Root Directory**: `backend` ← **gõ đúng chữ này**, không có dấu `/`
   - **Branch**: `main` (sau khi merge) hoặc `feat/deploy-free-tier` (nếu chưa merge)
   - **Instance Type**: `Free`
   - **Health Check Path**: `/health` ← nên điền, Render dùng để xác định deploy thành công

### 3.2. Điền Environment Variables

Nhấn **Add Environment Variable** cho TỪNG dòng sau:

| Key | Value | Ghi chú |
|---|---|---|
| `DATABASE_URL` | chuỗi Neon bước 2.3 | Chuỗi **direct**, có `?sslmode=require` |
| `CORS_ORIGINS` | `http://localhost:3000` | Tạm thời; **sửa lại thành `<frontend-url>` ở bước 4** |
| `RIDESHIFT_SALT` | một chuỗi bất kỳ tự đặt | VD `rideshift-c1se48-prod-2026` — pepper băm mật khẩu |
| `SESSION_COOKIE_SAMESITE` | `none` | Bắt buộc cho cross-domain |
| `SESSION_COOKIE_SECURE` | `true` | Bắt buộc cho cross-domain (browsers yêu cầu Secure khi SameSite=None) |
| `GOONG_API_KEY` | *(để trống / bỏ qua nếu chưa có)* | Khuyến nghị đăng ký free goong.io để autocomplete có số nhà |
| `WAQI_TOKEN` | *(để trống / bỏ qua)* | Không có vẫn chạy với token demo builtin |

> ⚠️ `CORS_ORIGINS` phải là origin frontend **tường minh** (không `*`, không `/` cuối).
> Sau bước 4 bạn quay lại đây sửa thành `https://<frontend-url>` — nhớ nhấn **Save**.

### 3.3. Nhấn Deploy và theo dõi log lần đầu

1. Nhấn **Deploy Web Service** (cuối form). Render build Docker image ~3–6 phút.
2. Sau khi image build xong, container boot — **lần đầu lâu hơn bình thường (3–8 phút)** vì backend lần lượt:
   - chạy `schema.sql` (25 bảng, 6 schema),
   - import phường/xã 3 thành phố (19MB GeoJSON),
   - seed dữ liệu mẫu,
   - xử lý dataset Kaggle 25.590 dòng → 25.586 dòng vào DB.
3. Log thành công kết thúc bằng dòng:

```
INFO: RideShift backend ready v2026.11.22
```

4. Kiểm tra: mở `https://<backend-url>/health` → JSON có `"status"` và counts;
   mở `https://<backend-url>/docs` → thấy Swagger UI với 37 endpoint.
   Nếu cả 2 mở được → backend xong, chuyển bước 3.

> Render free **ngủ sau ~15 phút không có request** — lần truy cập đầu sau đó mất
> ~1 phút để dậy (đó là hành vi bình thường, không phải lỗi). Bước 5 sẽ trị việc này.

---

## 4. Bước 3 — Frontend: deploy Next.js lên Vercel

### 4.1. Tạo project

1. Vào https://vercel.com/new → chọn repo `minhnhat1654vn/C1SE48_RideShift` → **Import**.
2. Trước khi nhấn Deploy, mở mục **Root Directory** → **Edit** → chọn `frontend` → Continue.
   Vercel tự nhận Framework Preset = **Next.js** (giữ nguyên Build/Install commands mặc định).
3. Mở mục **Environment Variables**, thêm ĐÚNG 1 biến:

| Key | Value |
|---|---|
| `NEXT_PUBLIC_API_BASE` | `https://<backend-url>` ← URL Render bước 3, KHÔNG có `/` cuối |

> 🔑 Biến này được "bake" vào bundle JS lúc build. Đổi giá trị = phải redeploy
> (Deployments → ⋯ → Redeploy). Đây là bẫy kinh điển — ghi nhớ.

4. Nhấn **Deploy** → chờ ~2–4 phút → nhận URL dạng `https://c1se48-rideshift.vercel.app`.

### 4.2. Quay lại Render chốt CORS

1. Dashboard Render → service `rideshift-backend` → **Environment** (sidebar).
2. Sửa `CORS_ORIGINS` thành:

```
https://<frontend-url>
```

(chính xác URL Vercel vừa cấp, không `/` cuối, không `http://` — phải là `https://`)

3. Nhấn **Save Changes** → Render tự deploy lại backend (~1–2 phút, DB giữ nguyên,
   boot idempotent nên an toàn).

### 4.3. Mở trang web

Mở `https://<frontend-url>` — thấy cổng chọn thành phố (Hà Nội / Đà Nẵng / TP.HCM).
Nếu thấy đủ 3 thành phố nghĩa là frontend ↔ backend ↔ Neon đã thông.

---

## 5. Bước 4 — Giữ ấm free tier bằng UptimeRobot

Render free ngủ sau 15 phút vắng khách; mỗi lần ngủ dậy mất ~1 phút. Cách trị:

1. Vào https://uptimerobot.com → đăng ký free (50 monitor, chu kỳ 5 phút).
2. **Add New Monitor**:
   - Monitor Type: `HTTP(s)`
   - Friendly Name: `RideShift backend`
   - URL: `https://<backend-url>/health`
   - Monitoring Interval: `5 minutes`
3. **Create Monitor**.

> Ping /health mỗi 5 phút khiến Render không bao giờ ngủ (miễn phí 50 monitor × 5 phút
> vừa đủ 24/7), và nhờ `/health` truy vấn DB nên Neon cũng được giữ ấm theo.
> Trade-off: dùng hết một phần giờ compute free tier — xem mục 9.

Ngoài ra, mỗi tab mở trang web cũng tự ping `/health` mỗi 45 giây (đã patch ở
`page.tsx`) — lúc demo ai đó đang mở trang thì backend cũng không ngủ.

---

## 6. Bước 5 — Kiểm thử end-to-end

Làm lần lượt trên `https://<frontend-url>`:

| # | Việc | Kết quả đúng |
|---|---|---|
| 1 | Cổng thành phố hiện 3 TP, chọn **Hà Nội** | Bản đồ nạp 126 phường, màu phường hiện khi zoom < 12 |
| 2 | Gõ `120 Yên Lãng` vào ô điểm đi (không có Goong key thì gõ `Hoàn Kiếm`) | Dropdown gợi ý địa chỉ, có thể chọn |
| 3 | Chọn điểm đến khác (VD `Bờ Hồ`) → Bước 3 → **Phân tích chuyến đi** | Kết quả: km/phút/AQI, danh sách phương tiện xếp hạng có điểm TOPSIS |
| 4 | Bật lớp AQI ở footer bản đồ | Mây màu AQI + badge trạm đo thật |
| 5 | Tab **Chính sách** → chọn xe máy xăng | Thẻ trả lời lớn: BỊ CẤM ở Vành đai 1 (rule seed đã có) |
| 6 | Tab **Quản trị** → đăng nhập `admin` / `admin123` | Vào dashboard |
| 7 | Tổng quan: để khoảng 30 ngày gần nhất | KPI + biểu đồ hiện số liệu (bao gồm chuyến demo seed) |
| 8 | Vùng LEZ → wizard tạo vùng thử → vẽ 3 điểm → lưu | Zone mới xuất hiện trong bảng + bản đồ |
| 9 | Quan trọng nhất: **F5 trang admin 3 lần** | KHÔNG bị đá ra màn hình đăng nhập → cookie cross-domain hoạt động |

Nếu bước 9 fail → xem mục Troubleshooting 7.2 trước tiên.

---

## 7. Troubleshooting — lỗi thường gặp

### 7.1. Backend boot fail: `PostGIS extension not available`

`schema.sql` raise exception khi thiếu PostGIS. Kiểm tra:
- Đã chạy `CREATE EXTENSION IF NOT EXISTS postgis;` trên SQL Editor Neon chưa (mục 2.2)?
- `DATABASE_URL` có trỏ đúng project Neon không (không phải project khác)?

### 7.2. Đăng nhập admin: báo lỗi đăng nhập hoặc F5 bị đá ra

Xem theo thứ tự:
1. **Render Environment** đã có `SESSION_COOKIE_SAMESITE=none` + `SESSION_COOKIE_SECURE=true` chưa? Thiếu 1 trong 2 là cookie không qua được cross-site → sửa + Save (auto redeploy).
2. **`CORS_ORIGINS`** có đúng nguyên văn `https://<frontend-url>` không? Thừa `/` cuối, sai `http/https`, hay dùng `*` đều làm cookie bị trình duyệt bỏ.
3. Mở DevTools (F12) → tab **Application → Cookies** → vào domain backend → phải thấy cookie `rs_admin_session` sau khi login. Không thấy = backend không set (xem log Render khi bấm đăng nhập); thấy mà F5 mất = samesite/secure sai (mục 1).
4. Đổi mật khẩu admin (không có endpoint đổi mật khẩu — làm bằng SQL trên Neon SQL Editor):

```sql
-- thay NEW_SALT đúng bằng giá trị RIDESHIFT_SALT env trên Render
UPDATE core.admins
SET password_hash = 'NEW_SALT' || '$' || encode(
      sha256(('NEW_SALT:' || 'mat-khau-moi-cua-ban')::bytea), 'hex')
WHERE username = 'admin';
```

### 7.3. Frontend trắng/ trống, console báo lỗi fetch

- `NEXT_PUBLIC_API_BASE` sai hoặc thiếu `https://` → sửa env → **Redeploy** (bắt buộc, bake lúc build).
- Backend đang ngủ free tier → mở `https://<backend-url>/health` chờ ~1 phút dậy rồi quay lại.

### 7.4. Autocomplete chỉ gợi ý địa danh chung, không có số nhà

Nominatim công cộng bị chậm/rate-limit từ IP Render là chuyện thường. Khắc phục dứt điểm:
1. Đăng ký key miễn phí https://goong.io → lấy `GOONG_API_KEY`.
2. Render Environment → thêm `GOONG_API_KEY` → Save (auto redeploy).
Chuỗi tra cứu khi có key: **Goong (có số nhà) → Nominatim → địa danh local**.

### 7.5. `pg_advisory_lock` lỗi trong log lúc boot

Bạn đang dùng chuỗi **pooler** của Neon. Sửa lại `DATABASE_URL` thành chuỗi
direct (hostname **không** có `-pooler`) → Save → Manual Deploy.

### 7.6. Deploy lần đầu quá 10 phút chưa ready

Xem **Logs** Render:
- Đang build image (dòng `pip install`, `docker build`) → chờ thêm, lần đầu 3–6 phút.
- Log dừng ở import geojson/seed → bình thường, dataset lớn; đến `backend ready` là xong.
- Log lặp lỗi DB → gần như luôn là `DATABASE_URL` sai (chữ sai, thiếu sslmode, dùng pooler).

### 7.7. Lỗi CORS khi bấm Phân tích chuyến đi

Console trình duyệt hiện `blocked by CORS policy`. → `CORS_ORIGINS` trên Render
chưa chứa origin frontend đang dùng. Nhớ: mỗi custom domain mới đều phải thêm vào
danh sách (phân tách bằng dấu phẩy nếu nhiều).

---

## 8. Bảng biến môi trường tổng hợp

### Render (backend) — bắt buộc

| Biến | Giá trị |
|---|---|
| `DATABASE_URL` | chuỗi Neon direct `postgresql://...neon.tech/neondb?sslmode=require` |
| `CORS_ORIGINS` | `https://<frontend-url>` |
| `RIDESHIFT_SALT` | chuỗi tự đặt |
| `SESSION_COOKIE_SAMESITE` | `none` |
| `SESSION_COOKIE_SECURE` | `true` |

### Render (backend) — tùy chọn

| Biến | Giá trị |
|---|---|
| `GOONG_API_KEY` | key goong.io (khuyến nghị) |
| `WAQI_TOKEN` | token aqicn.org riêng (mặc định có token demo) |
| `NOMINATIM_URL` | mirror Nominatim nếu public bị chặn |

### Vercel (frontend) — bắt buộc

| Biến | Giá trị |
|---|---|
| `NEXT_PUBLIC_API_BASE` | `https://<backend-url>` |

---

## 9. Giới hạn của gói free

| Dịch vụ | Giới hạn | Với demo đồ án |
|---|---|---|
| Vercel Hobby | 100GB bandwidth/tháng; dùng cá nhân (non-commercial) | Dư sức, hàng nghìn lượt xem |
| Render Free | 750 giờ compute/tháng (tổng các service); ngủ sau 15′; RAM 512MB | 1 backend = ~744h/tháng là sát trần → chỉ deploy ĐÚNG 1 service backend; UptimeRobot giúp không ngủ |
| Neon Free | 0.5GB storage; compute tự ngủ sau 5′ | DB của app ~100–200MB (dataset + 388 phường) — dư; tự ngủ ~1s thêm cho request đầu |
| OSRM / Nominatim / Open-Meteo | public API, không SLA | Đã có fallback trong code; thêm Goong key để giảm phụ thuộc Nominatim |

> Nếu sau này cần "xịn hơn": Render Starter ($7/tháng, không ngủ, RAM 512MB→2GB),
> hoặc chuyển sang Oracle Cloud Always Free (VM 4 core/24GB chạy nguyên
> `docker compose up` như README — cần thẻ để xác minh đăng ký).

---

## 10. Kiến trúc khi deploy

```
┌──────────────────────────┐        ┌──────────────────────────────┐
│ Vercel (free)            │  HTTPS │ Render (free, Docker)        │
│  Next.js 16 + React 19   │ ─────► │  FastAPI + pandas + Shapely  │
│  Leaflet :443            │  CORS  │  uvicorn trên $PORT          │
│  NEXT_PUBLIC_API_BASE    │ +cookie│  CORS_ORIGINS=[vercel]       │
│  (*.vercel.app)          │        │  (*.onrender.com)            │
└──────────────────────────┘        └──────────────┬───────────────┘
                                                   │ postgresql:// (direct, sslmode)
                                    ┌──────────────▼───────────────┐
                                    │ Neon (free)                  │
                                    │  PostgreSQL 16 + PostGIS     │
                                    │  6 schema / 25 bảng          │
                                    └──────────────────────────────┘
     Dịch vụ ngoài (không tốn tiền): OSM tiles · OSRM · Nominatim/Goong
                                      · Open-Meteo · WAQI · moitruongthudo.vn
```

Luồng hoạt động giữ nguyên 100% so với Docker local: backend sở hữu schema
(tự tạo + seed + pipeline dataset lúc boot, idempotent), frontend là API consumer
thuần, TOPSIS tính ở backend, cookie phiên `rs_admin_session` 8h.

---

*DEPLOY.md v1.0 — 12/2026 — C1SE.48 RideShift · phương án A: Vercel + Render + Neon*
