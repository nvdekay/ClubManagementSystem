<div align="center">

<img src="client/public/icon.png" alt="UCMS" width="72" />

# UCMS — University Club Management System

Hệ thống quản lý câu lạc bộ sinh viên trong trường đại học: từ thành lập CLB, tuyển thành viên,
tổ chức sự kiện, kinh phí, cơ sở vật chất đến báo cáo và đánh giá CLB.

[![CI](https://github.com/nvdekay/ClubManagementSystem/actions/workflows/ci.yml/badge.svg)](https://github.com/nvdekay/ClubManagementSystem/actions/workflows/ci.yml)
![Node](https://img.shields.io/badge/node-%3E%3D22.22-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_7-47A248?logo=mongodb&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

![Trang chủ UCMS](docs/04-user-guide/images/02-home.png)

</div>

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Tính năng](#tính-năng)
- [Giao diện](#giao-diện)
- [Công nghệ](#công-nghệ)
- [Kiến trúc](#kiến-trúc)
- [Chạy dự án lần đầu](#chạy-dự-án-lần-đầu-sau-khi-clone)
- [Kiểm tra](#kiểm-tra)
- [Triển khai](#triển-khai-một-container)
- [Bố cục thư mục](#bố-cục-thư-mục)
- [Tài liệu](#tài-liệu)
- [Quy tắc và đóng góp](#quy-tắc-và-đóng-góp)
- [Giấy phép](#giấy-phép)

## Giới thiệu

UCMS thay cho việc quản lý CLB bằng biểu mẫu giấy, bảng tính và email rời rạc. Mọi hồ sơ, đề
xuất và báo cáo đi qua một luồng phê duyệt có hạn xử lý (SLA), có thông báo trong app và qua
email.

| Người dùng | Làm gì trong hệ thống |
|---|---|
| **Khách** (chưa đăng nhập) | Xem trang chủ, danh bạ CLB, lịch sự kiện công khai |
| **Sinh viên** | Ứng tuyển CLB, đăng ký sự kiện, gửi phản hồi và khiếu nại, nộp hồ sơ thành lập CLB |
| **Club Member** (thành viên CLB) | Xem không gian thành viên, danh sách thành viên, điểm danh, phòng được phân |
| **Club Leader** (Chủ nhiệm, Phó chủ nhiệm) | Quản lý hồ sơ CLB, tuyển thành viên, đề xuất sự kiện, kinh phí, báo cáo |
| **ICPDP Officer** (cán bộ nhà trường) | Thẩm định mọi hồ sơ, quản lý vòng đời CLB, cơ sở vật chất, đánh giá CLB, chính sách và tài khoản |

Đăng nhập bằng tài khoản Google của trường (Google OAuth, giới hạn theo domain). Định nghĩa đầy đủ
actor, use case (UC) và quy tắc nghiệp vụ (BR) ở [`docs/srs.md`](docs/srs.md).

## Tính năng

| Nhóm | Chức năng chính |
|---|---|
| Tài khoản & cấu hình | Đăng nhập Google, phân quyền theo vai trò, chính sách nhà trường, lĩnh vực CLB, định tuyến phê duyệt, dashboard theo vai trò |
| Vòng đời CLB | Hồ sơ thành lập và thẩm định, thiết lập hồ sơ CLB, tạm ngừng, kích hoạt lại, giải thể |
| Ban chủ nhiệm & nhiệm kỳ | Đề cử và xác nhận ban chủ nhiệm, kế hoạch chuyển giao nhiệm kỳ, lịch sử ban chủ nhiệm |
| Tuyển & quản lý thành viên | Đợt tuyển, đơn ứng tuyển, sàng lọc và tiếp nhận, danh sách thành viên, yêu cầu rời CLB |
| Sự kiện | Đề xuất sự kiện kèm ngân sách, thẩm định, buổi bảo vệ đề xuất trực tiếp, công bố, đổi lịch, huỷ; sự kiện cấp trường và lời mời CLB |
| Đăng ký & điểm danh | Đăng ký, danh sách chờ, check-in, chốt điểm danh, phản hồi sau sự kiện |
| Kinh phí | Tạm ứng, tự chi hoàn sau, thanh toán trực tiếp nhà cung cấp, chứng từ, đối soát và hoàn trả |
| Cơ sở vật chất | Danh mục phòng và thiết bị, phân phòng học theo học kỳ, yêu cầu đặt và thẩm định |
| Báo cáo & tuân thủ | Báo cáo sau sự kiện, báo cáo định kỳ, hồ sơ vi phạm và giải trình |
| Đánh giá CLB | Bộ tiêu chí, sinh bản nháp, chốt và công bố kết quả; xuất dữ liệu |
| Phản hồi & khiếu nại | Khiếu nại của sinh viên, CLB phản hồi, ICPDP phân loại và xử lý |
| Thông báo & job nền | Hộp thư trong app theo không gian làm việc, email qua outbox, job nền nhắc hạn và tự xử lý hồ sơ quá hạn |

Ánh xạ từ use case ra route server và trang client: [`docs/03-implementation/uc-code-mapping.md`](docs/03-implementation/uc-code-mapping.md).

## Giao diện

### Đặc điểm chung

- **Hai shell:** khu công khai (`PublicLayout`, thanh menu trên cùng) và khu làm việc sau đăng nhập
  (`WorkspaceShell`, thanh bên chia nhóm theo không gian làm việc, breadcrumb, chuông thông báo).
- **Ba không gian làm việc** theo vai trò: Sinh viên, CLB (mỗi CLB một không gian), ICPDP. Tài
  khoản có nhiều vai trò chọn ở màn `/workspace` và đổi qua thẻ ở đầu thanh bên, không cần đăng
  nhập lại. Mục trên thanh bên và nút thao tác ẩn hiện theo permission mà `/auth/me` trả về.
- **Song ngữ Việt / Anh** (i18next, nút **EN/VI** ở thanh trên) và **giao diện sáng / tối**.
- **Phong cách:** tông cam FPT (`#F37021` cho điểm nhấn, `#C84C0C` cho chữ và nút để đạt tương
  phản WCAG AA), font Be Vietnam Pro, Tailwind CSS 4 và bộ component dùng chung ở
  [`client/src/components/ui/`](client/src/components/ui) (button, dialog, table, select, toast…).
- **Responsive:** thanh bên thu lại thành menu trên màn hình nhỏ.
- Form chỉ đánh dấu và báo lỗi tại chỗ ở trường bắt buộc; rời trang khi còn thay đổi chưa lưu
  sẽ được hỏi lại.

### Bản đồ màn hình

| Khu | Đường dẫn | Màn hình tiêu biểu |
|---|---|---|
| Công khai | `/`, `/clubs`, `/clubs/:id`, `/events`, `/events/:id`, `/login` | Trang chủ, danh bạ CLB, chi tiết CLB, lịch sự kiện, đăng nhập |
| Chọn không gian | `/workspace` | Một thẻ cho mỗi không gian tài khoản được vào |
| Sinh viên | `/student`, `/workspace/clubs`, `/workspace/recruitment`, `/workspace/applications`, `/workspace/event-registrations`, `/workspace/complaints` | Tổng quan, CLB của tôi, ứng tuyển, thành lập CLB, sự kiện của tôi, khiếu nại |
| CLB | `/club/:clubId` và các trang con `members`, `recruitment`, `board`, `events`, `event-attendance`, `budgets`, `rooms`, `bookings`, `event-reports`, `periodic-reports`, `evaluations`, `settings`… | Tổng quan CLB, thành viên, tuyển thành viên, ban chủ nhiệm, sự kiện, điểm danh, kinh phí, phòng, báo cáo, đánh giá, thiết lập |
| ICPDP | `/icpdp`, `/icpdp/clubs`, `/icpdp/accounts`, `/workspace/reviews`, `/workspace/event-proposals`, `/workspace/budgets`, `/workspace/properties`, `/workspace/evaluations`, `/workspace/policy`, `/workspace/exports`… | Dashboard SLA, quản lý CLB, các hàng chờ thẩm định, cơ sở vật chất, đánh giá, chính sách, tài khoản, xuất dữ liệu |

Danh sách route đầy đủ nằm ở [`client/src/main.tsx`](client/src/main.tsx).

### Ảnh chụp màn hình

Ảnh chụp tự động bằng Playwright từ app thật trên dữ liệu mẫu (`npm run guide:screenshots`).
Hướng dẫn từng bước cho mọi màn hình (73 ảnh):
**[`docs/04-user-guide/guide-book.md`](docs/04-user-guide/guide-book.md)**.

**Khu công khai và chọn không gian**

| | |
|---|---|
| ![Đăng nhập](docs/04-user-guide/images/01-login.png) | ![Danh bạ CLB](docs/04-user-guide/images/03-club-directory.png) |
| Đăng nhập Google | Danh bạ CLB: tìm theo tên, lọc theo lĩnh vực |
| ![Chi tiết CLB](docs/04-user-guide/images/04-club-detail.png) | ![Lịch sự kiện](docs/04-user-guide/images/05-event-directory.png) |
| Trang chi tiết CLB | Lịch sự kiện công khai |
| ![Chọn không gian](docs/04-user-guide/images/06-workspace-chooser.png) | ![Tổng quan sinh viên](docs/04-user-guide/images/07-student-home.png) |
| Chọn không gian làm việc | Tổng quan không gian Sinh viên |

**Không gian Sinh viên và CLB**

| | |
|---|---|
| ![Hồ sơ thành lập CLB](docs/04-user-guide/images/08-founding-form.png) | ![Đăng ký sự kiện](docs/04-user-guide/images/30-event-register.png) |
| Soạn hồ sơ thành lập CLB | Đăng ký sự kiện |
| ![Tổng quan Club Leader](docs/04-user-guide/images/11-club-leader-home.png) | ![Tổng quan Club Member](docs/04-user-guide/images/12-club-member-home.png) |
| Tổng quan CLB của Club Leader | Tổng quan CLB của Club Member |
| ![Đợt tuyển](docs/04-user-guide/images/17-recruitment-campaign.png) | ![Quản lý thành viên](docs/04-user-guide/images/20-members-manage.png) |
| Đợt tuyển thành viên | Quản lý thành viên |
| ![Đề xuất sự kiện](docs/04-user-guide/images/24-event-proposal-form.png) | ![Điểm danh](docs/04-user-guide/images/32-attendance.png) |
| Đề xuất sự kiện kèm ngân sách | Check-in và chốt điểm danh |

**Không gian ICPDP**

| | |
|---|---|
| ![Dashboard ICPDP](docs/04-user-guide/images/64-icpdp-home.png) | ![Quản lý CLB](docs/04-user-guide/images/58-icpdp-clubs.png) |
| Dashboard: hàng chờ, tỷ lệ duyệt đúng hạn SLA | Quản lý vòng đời CLB |
| ![Thẩm định đề xuất](docs/04-user-guide/images/26-event-proposal-review.png) | ![Buổi bảo vệ đề xuất](docs/04-user-guide/images/72-live-defense-room.png) |
| Thẩm định đề xuất sự kiện | Phòng bảo vệ đề xuất trực tiếp |
| ![Kinh phí](docs/04-user-guide/images/45-budgets.png) | ![Phân phòng](docs/04-user-guide/images/35-room-allocations.png) |
| Giải ngân kinh phí | Phân phòng học theo học kỳ |
| ![Đánh giá CLB](docs/04-user-guide/images/54-evaluations.png) | ![Chính sách](docs/04-user-guide/images/60-policy.png) |
| Đánh giá CLB | Chính sách nhà trường |

## Công nghệ

| Phần | Công nghệ |
|---|---|
| Client | React 19, Vite 8, React Router 8, TanStack Query 5, Tailwind CSS 4, i18next |
| Server | Node.js ≥ 22.22, Express 5, Mongoose 9, Zod 4, OpenAPI (Swagger UI ở `/docs`) |
| Cơ sở dữ liệu | MongoDB 7, chạy replica set (cần cho transaction nhiều document) |
| Xác thực | Google OAuth, phiên trong cookie `ucms_session`, chống CSRF bằng header `X-CSRF-Token` |
| Dịch vụ ngoài | Cloudinary (lưu tệp), Google SMTP (email) |
| Kiểm thử | Vitest (unit + integration), Playwright (end-to-end) |
| Công cụ | TypeScript, ESLint, Prettier, Docker, GitHub Actions, Dependabot, gitleaks |

## Kiến trúc

Một npm workspace gồm `server/` và `client/`, clean architecture ở cả hai phía; ranh giới tầng
được `scripts/check-constitution.sh` kiểm tra trên CI.

```
Trình duyệt ──► client (React, Vite) ──/api──► server (Express)
                                                 interface/  HTTP routes, OpenAPI, job nền
                                                 usecase/    nghiệp vụ, kiểm tra quyền CLB
                                                 domain/     thực thể, port repository
                                                 infra/      MongoDB, Cloudinary, SMTP
```

- `server/src/main.ts` dựng mọi repository rồi truyền vào `buildApp(deps)`; route chỉ được mount
  khi đủ dependency, và `/docs` chỉ hiện route thực sự chạy.
- Phân quyền CLB kiểm tra ở tầng usecase; UI ẩn hiện theo permission nhưng server vẫn tự kiểm tra.
- Bản production là một image Docker: Express phục vụ cả API lẫn bản build của client.

Chi tiết: [`.rules/architecture.md`](.rules/architecture.md) và [`CLAUDE.md`](CLAUDE.md).

## Chạy dự án lần đầu (sau khi clone)

### 1. Cài sẵn

| Công cụ | Phiên bản | Ghi chú |
|---|---|---|
| Node.js | >= 22.22 | Theo `engines` trong `package.json` (react-router 8 cần); kiểm tra bằng `node -v` |
| Docker Desktop | bản mới | Chạy MongoDB 7 ở chế độ replica set (cần cho transaction) |
| Git | bất kỳ | |

Không cần cài MongoDB riêng: `docker compose` lo phần này.

### 2. Lấy code và cài thư viện

```bash
git clone https://github.com/nvdekay/ClubManagementSystem.git
cd ClubManagementSystem
npm install              # một lần cho cả server/ và client/ (npm workspace)
```

### 3. Tạo file `.env`

```bash
cp .env.example .env
```

`.env` bị Git bỏ qua — không commit file này, không gửi secret qua chat. Điền các biến:

| Biến | Giá trị cho máy local |
|---|---|
| `MONGO_URI` | Giữ nguyên `mongodb://127.0.0.1:27017/ucms` |
| `PORT` | `3000` (cổng API) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | OAuth client loại *Web application* trong Google Cloud Console (xin trưởng nhóm hoặc tự tạo) |
| `SESSION_SECRET` | Chuỗi ngẫu nhiên ≥ 32 ký tự, ví dụ `openssl rand -hex 32` |
| `ALLOWED_DOMAIN` | `fpt.edu.vn`, hoặc `*` để cho mọi tài khoản Google (kể cả `@gmail.com`) |
| `BOOTSTRAP_ICPDP_EMAIL` | Email Google của bạn — tài khoản này thành ICPDP officer đầu tiên |
| `APP_BASE_URL` | `http://localhost:3000` |
| `CLIENT_BASE_URL` | `http://localhost:5173` |
| `CLOUDINARY_*` | Chỉ cần khi thử tải tài liệu hồ sơ UC07; để trống cũng chạy được |
| `API_DOCS` | Để trống. `/docs` luôn bật khi phát triển; khi `NODE_ENV=production` thì tắt, trừ khi đặt `true` |
| `TRUST_PROXY` | Để trống ở máy local (= `false`). Khi chạy sau reverse proxy, đặt số hop proxy (thường `1`) để giới hạn tần suất request (20/phút/IP cho `/api/v1/auth/*`, 300/phút/IP cho `/api/v1`) thấy đúng IP client |

Trong Google Cloud Console, thêm **Authorized redirect URI** `http://localhost:3000/api/v1/auth/callback`.
Khi OAuth app còn ở chế độ *Testing*, thêm email của bạn vào *Test users*. Chi tiết:
[`docs/03-implementation/auth-setup.md`](docs/03-implementation/auth-setup.md).

> Chưa có Google OAuth? Để trống **toàn bộ** biến Auth (`GOOGLE_*`, `SESSION_SECRET`,
> `ALLOWED_DOMAIN`, `BOOTSTRAP_ICPDP_EMAIL`, `APP_BASE_URL`, `CLIENT_BASE_URL`): server vẫn chạy
> nhưng chỉ mở khu công khai. Điền dở một phần thì server dừng ngay lúc khởi động.

### 4. Bật MongoDB và tạo cơ sở dữ liệu

```bash
docker compose up -d --wait   # Mongo 7, replica set rs0, chỉ nghe trên 127.0.0.1:27017
npm run db:init               # tạo collection + index (chạy lại được); npm run db:verify để kiểm tra
```

### 5. Nạp dữ liệu mẫu (tuỳ chọn, nên làm)

Chạy theo đúng thứ tự:

```bash
npm run seed                                   # CLB + sự kiện công khai (ảnh chụp dữ liệu PDP)
npm run seed:demo -- --owner=<email-google-của-bạn>   # dữ liệu nghiệp vụ; bạn thành ICPDP + Chủ nhiệm CLB HEBE
npm run seed:dashboard                         # ~150 sinh viên demo, 12 tháng hoạt động cho biểu đồ dashboard
```

Các lệnh seed chạy lại được, không tạo bản ghi trùng; `seed:dashboard` chỉ ghi vào DB localhost.

Một số bộ dữ liệu bổ sung thêm lên trên database demo (chạy sau ba lệnh trên khi cần), ví dụ
`npm run seed:periodic-reports -w server -- --officer=<email>` (báo cáo định kỳ Summer 2026) hay
`npm run seed:sponsored-payments -w server` (thanh toán hạng mục tài trợ); danh sách đủ ở `scripts` trong
[`server/package.json`](server/package.json), cách dùng ghi ở đầu từng file
`server/src/infra/db/seed-*.ts`.

Tài khoản demo chỉ là dữ liệu — không đăng nhập Google được.

### 6. Chạy

```bash
npm run dev
```

| Địa chỉ | Là gì |
|---|---|
| http://localhost:5173 | Giao diện web |
| http://localhost:3000/api/v1 | API (Vite đã proxy `/api` sang đây) |
| http://localhost:3000/docs | Tài liệu OpenAPI |

Mở http://localhost:5173, đăng nhập bằng email đã đặt ở `BOOTSTRAP_ICPDP_EMAIL` (hoặc `--owner`).
`Ctrl+C` để dừng; `docker compose stop` để tắt Mongo (dữ liệu giữ trong volume `mongo-data`).

### Gặp lỗi?

| Triệu chứng | Cách xử lý |
|---|---|
| Server báo thiếu biến / dừng ngay khi khởi động | `.env` chưa có hoặc điền dở bộ biến Auth (xem bước 3) |
| `Transaction numbers are only allowed on a replica set member` | Mongo không chạy replica set — dùng `docker compose` như bước 4 |
| Dữ liệu trống dù đã seed, hoặc thấy DB "lạ" | Máy đã có MongoDB khác (ví dụ Homebrew) chiếm cổng 27017. Tắt nó (`brew services stop mongodb-community`) rồi `docker compose up -d --wait` lại |
| `Port 5173 is in use` / client chạy sang cổng 5174 | Tắt ứng dụng đang dùng cổng 5173: đăng nhập Google luôn quay về `CLIENT_BASE_URL` |
| Cổng 3000 bị chiếm | Đặt `PORT=3055`, `APP_BASE_URL=http://localhost:3055` và đổi redirect URI trên Google Cloud tương ứng |
| Google báo `redirect_uri_mismatch` | Redirect URI trên Google Cloud phải đúng `<APP_BASE_URL>/api/v1/auth/callback` |
| Google báo app chưa được xác minh / không cho đăng nhập | Thêm email vào *Test users* của OAuth app |

## Kiểm tra

```bash
npm run check            # constitution + lint + format + typecheck + test — Definition of Done
```

### Kiểm thử giao diện end-to-end (Playwright)

```bash
npx playwright install chromium   # một lần: tải trình duyệt cho Playwright
npm run test:e2e                  # cần Mongo đang chạy (docker compose up -d --wait)
```

Mở trang thật trong Chromium trên server thật và một database riêng `ucms-e2e` (seed lại mỗi lần
chạy, xoá khi xong; không đụng DB `ucms` và không đọc `.env`). Đặt `E2E_SERVE_BUILD=1` để chạy trên
bản build của client do API phục vụ, dưới đúng CSP production. Không nằm trong `npm run check`;
CI chạy nó ở job `e2e` riêng (có `E2E_SERVE_BUILD=1`). Cách hoạt động, vai đăng nhập và cách viết test:
[`client/e2e/README.md`](client/e2e/README.md).

### Lint và format

Chạy tại thư mục gốc:

```bash
npm run lint            # kiểm tra ESLint ở cả server và client
npm run lint:fix        # tự sửa các lỗi ESLint có hỗ trợ autofix
npm run format          # format toàn bộ code và cấu hình được hỗ trợ
npm run format:check    # kiểm tra format, không sửa file
```

Khi dọn code, chạy `npm run lint:fix` rồi `npm run format`; sau đó chạy `npm run check`.
ESLint giữ các quy tắc TypeScript, React Hooks và ranh giới UI hiện có, đồng thời yêu cầu
dấu ngoặc nhọn cho mọi nhánh `if`/`else` và vòng lặp. Lệnh lint báo lỗi nếu còn warning.

Prettier thống nhất thụt 2 dấu cách, nháy đơn trong JavaScript/TypeScript, không chấm phẩy,
dấu phẩy cuối và xuống dòng theo độ rộng mục tiêu 100 ký tự. Cấu hình nằm trong
[`.prettierrc.json`](.prettierrc.json); [`.editorconfig`](.editorconfig) giữ UTF-8 và xuống dòng LF.
Hai lệnh format áp dụng cho code, test và cấu hình trong `server/`, `client/`, các file JSON/MJS
ở gốc và cấu hình VS Code. File sinh tự động (`*.generated.*`), lockfile, build output và tài liệu
được bỏ qua qua [`.prettierignore`](.prettierignore).

Trong VS Code, cài hai extension được repo đề xuất: **ESLint** và **Prettier - Code formatter**.
Workspace đã bật format khi lưu và tự sửa ESLint khi lưu file JavaScript/TypeScript.
CI gọi `npm run check`, nên code chưa đúng format sẽ làm bước kiểm tra thất bại.

### CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) chạy trên mỗi pull request và mỗi lần push
lên `main`, gồm năm job:

| Job | Làm gì |
|---|---|
| `gitleaks` | Quét secret trên toàn bộ lịch sử Git |
| `check` | `npm audit --omit=dev --audit-level=high`, `npm run check` (không có Mongo nên test integration bị bỏ qua), rồi `npm run build --workspaces` |
| `integration` | Bật Mongo replica set bằng `docker compose up -d --wait mongo`, chạy `npm run test:integration -w server` |
| `docker` | Build image production (không push) để bắt lỗi `Dockerfile` hoặc build context |
| `e2e` | Playwright trên bản build do API phục vụ (`E2E_SERVE_BUILD=1`); tải lên báo cáo khi fail |

[`.github/dependabot.yml`](.github/dependabot.yml) mở PR cập nhật hằng tuần cho npm (gộp các bản
minor/patch vào một PR) và cho GitHub Actions.

## Triển khai (một container)

Bản production là **một image Docker**: Express phục vụ cả API (`/api/v1`) lẫn bản build của
client (`client/dist`) trên cùng một cổng. [`Dockerfile`](Dockerfile) build cả hai workspace,
chỉ giữ thư viện production của server, chạy `node dist/main.js` bằng user `node` (không phải
root) với `NODE_ENV=production` và `CLIENT_DIST_DIR=/app/client/dist`, kèm `HEALTHCHECK` gọi
`/api/v1/health`. [`docker-compose.prod.yml`](docker-compose.prod.yml) chạy image đó cùng
MongoDB.

```bash
cp .env.example .env.production      # điền theo bảng dưới; file này không được commit
docker compose -f docker-compose.prod.yml --env-file .env.production up -d --build --wait
docker compose -f docker-compose.prod.yml logs -f app    # mỗi request một dòng JSON có requestId
```

Chỉ build image (CI cũng chạy bước này): `docker build -t ucms .`

### Biến môi trường bắt buộc ở production

Server **dừng ngay lúc khởi động** nếu thiếu hoặc sai các biến sau (chỉ in tên biến, không in giá trị):

| Biến | Ghi chú |
|---|---|
| `MONGO_URI` | Compose đã đặt sẵn `mongodb://mongo:27017/ucms?replicaSet=rs0`. Dùng Mongo khác thì Mongo đó **phải là replica set** (repository dùng transaction nhiều document), ví dụ MongoDB Atlas |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `SESSION_SECRET`, `ALLOWED_DOMAIN`, `BOOTSTRAP_ICPDP_EMAIL` | Như bước 3; production luôn yêu cầu đăng nhập nên thiếu bộ Auth là lỗi |
| `APP_BASE_URL`, `CLIENT_BASE_URL` | Cùng một địa chỉ công khai, ví dụ `https://clubs.example.edu.vn`, vì client và API chung origin. Redirect URI trên Google Cloud: `<APP_BASE_URL>/api/v1/auth/callback` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM` | Production bắt buộc gửi email qua SMTP (`MAIL_TRANSPORT=log` bị từ chối). Google: `smtp.gmail.com`, `587`, `SMTP_SECURE=false`, App Password |

Biến tuỳ chọn:

| Biến | Ghi chú |
|---|---|
| `CLOUDINARY_*` | Cần cho tải tệp (hồ sơ, minh chứng, đề án sự kiện); để trống thì các chức năng tải tệp tắt |
| `TRUST_PROXY` | **Đặt khi chạy sau reverse proxy** (nginx, Caddy, router của PaaS): số hop proxy, thường `1`. Nhờ đó giới hạn tần suất request thấy đúng IP client và server nhận ra request HTTPS (header `Strict-Transport-Security` chỉ gửi khi request đến qua HTTPS). Không có proxy thì để trống, vì tin một proxy không tồn tại cho phép client giả `X-Forwarded-For` |
| `API_DOCS` | `/docs` (Swagger UI) tắt ở production; đặt `true` để bật |
| `CLIENT_DIST_DIR` | Thư mục bản build của client; image đã đặt sẵn. Để trống thì server chỉ phục vụ API (khi phát triển, Vite phục vụ client) |
| `PORT` | Cổng trong container, mặc định `3000`. Compose publish ra `127.0.0.1:${APP_PORT:-3000}` |

### HTTPS và reverse proxy

Ở production cookie phiên có cờ `Secure`, nên ứng dụng phải được truy cập qua **HTTPS**. Đặt một
reverse proxy kết thúc TLS trước container (compose chỉ mở cổng trên `127.0.0.1`), chuyển tiếp
`X-Forwarded-For` và `X-Forwarded-Proto`, rồi đặt `TRUST_PROXY=1`. Proxy có thể gửi sẵn header
`X-Request-Id`; server giữ lại nếu là token ngắn an toàn (chữ, số, `.`, `_`, `:`, `-`, tối đa 64
ký tự), nếu không thì tự sinh, và luôn trả lại trong header `X-Request-Id` để đối chiếu log.

Server tự đặt các header bảo mật: `Content-Security-Policy` (chỉ cho script của chính ứng dụng;
style, font Google Fonts; ảnh `https:`; kết nối tới API và Cloudinary), `Permissions-Policy`,
`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`; `/docs` có CSP riêng cho Swagger UI.
Định nghĩa ở `server/src/interface/http/security-headers.ts` — thêm nguồn ngoài mới cho client
(CDN, dịch vụ ảnh) thì phải sửa ở đó.

### MongoDB và sao lưu

Mongo trong compose là replica set một node (`rs0`), tự khởi tạo ở lần chạy đầu, không publish
cổng ra ngoài và lưu dữ liệu ở volume `mongo-data`. Sao lưu định kỳ bằng `mongodump`, cất file
ngoài máy chủ (file dump có thể chứa dữ liệu cá nhân — không commit, `*.archive.gz` đã bị Git bỏ qua):

```bash
# Sao lưu
docker compose -f docker-compose.prod.yml exec -T mongo \
  mongodump --db ucms --archive --gzip > ucms-$(date +%F).archive.gz
# Khôi phục (ghi đè dữ liệu hiện có)
docker compose -f docker-compose.prod.yml exec -T mongo \
  mongorestore --drop --archive --gzip < ucms-2026-11-26.archive.gz
```

## Bố cục thư mục

```
server/       Express API — clean architecture (domain / usecase / interface / infra)
client/       React + Vite — pages, components, hooks, services, i18n
docs/         Tài liệu nghiệp vụ và thiết kế — bắt đầu từ docs/srs.md
.rules/       Toàn bộ quy tắc dự án — kiến trúc, backend, frontend
.sdd/         Spec và ADR
```

Mọi thư mục đều có một `README.md` nói rõ thứ gì thuộc về nó.

## Tài liệu

Baseline yêu cầu là **[`docs/srs.md`](docs/srs.md)** — danh mục UC và quy tắc nghiệp vụ, 12
vòng đời thực thể, mô hình dữ liệu, yêu cầu phi chức năng và ma trận truy vết. Mọi tài liệu
khác nằm trong [`docs/`](docs/README.md). Mapping code và phần còn thiếu xem
[`docs/current-implementation.md`](docs/current-implementation.md), và kế hoạch triển khai kèm thiết kế cơ sở dữ liệu ở
[`docs/03-implementation/`](docs/03-implementation/README.md).

## Quy tắc và đóng góp

Quy tắc — cho cả người đóng góp lẫn AI agent — nằm trong một thư mục duy nhất:
**[.rules/](.rules/README.md)**. `CLAUDE.md` và `AGENTS.md` chỉ là con trỏ tới đó.

Quy trình đóng góp:

1. Tạo nhánh từ `main`; tính năng mới bắt đầu bằng spec trong `.sdd/specs/feat-<tên>/`.
2. Đọc `README.md` của thư mục sắp ghi file vào, cùng [`.rules/backend.md`](.rules/backend.md) hoặc
   [`.rules/frontend.md`](.rules/frontend.md).
3. Chạy `npm run check` cho tới khi xanh (Definition of Done).
4. Mở pull request vào `main`; CI phải qua cả năm job.

Quy ước ngôn ngữ: **tài liệu viết bằng tiếng Việt**, còn **code, comment, commit, config, thông
báo lỗi và test viết bằng tiếng Anh** — chi tiết ở [`.rules/README.md`](.rules/README.md) §5.

## Giấy phép

[MIT](LICENSE)
