# Đồ án học phần **Công nghệ phần mềm (122005)** — Đại học Giao thông Vận tải TP.HCM (UTH).

## 1. Thông tin nhóm & Liên kết
- **Jira Board:**(https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog)
- **Repository:**(https://github.com/tramnhb401-gif/-noname-)

| STT | Họ và tên | MSSV | Vai trò | Git Username |
|---|---|---|---|---|
| 1 | Nguyễn Hổng Bảo Trâm | 079307041840 | Leader| tramnhb401-gif |
| 2 | Đặng Huỳnh Ngân Vy | 079307030003 |   | vy54 |
| 3 | Vũ Đỗ Quang Huy | 048207005589 || Victor-7z |
| 4 | Nguyễn Phú Tứ | 051207012286 | | Nguyen-Phu-Tu |


---

## 2. Phiên bản & Môi trường triển khai
- **Odoo Edition:** Odoo 19.0 Community (`odoo:19.0`)
- **Database:** PostgreSQL 15 (`postgres:15`)
- **Image Digest:**
  - `odoo:19.0`: `[Chạy: docker image inspect odoo:19.0 --format='{{index .RepoDigests 0}}']`
  - `postgres:15`: `[Chạy: docker image inspect postgres:15 --format='{{index .RepoDigests 0}}']`
- **Hệ điều hành kiểm thử:** macOS (Apple Silicon / Intel), Windows 10/11 (WSL 2)
- **Công cụ yêu cầu:** Docker Desktop, Git, VS Code

---

## 3. Cấu trúc thư mục
```text
.
├── compose.yaml                  # Cấu hình Docker Compose (Odoo 19 + PostgreSQL 15)
├── .env.example                  # Mẫu biến môi trường (KHÔNG commit file .env thật)
├── .gitignore                    # Loại trừ secret, backup, cache
├── config/
│   └── odoo.conf.example         # Mẫu cấu hình Odoo (KHÔNG commit odoo.conf thật)
├── addons/
│   ├── lab_equipment/            # Custom module quản lý thiết bị
│   └── lab_sale_extension/       # Custom module mở rộng Sales (kế thừa sale.order)
├── PMP/                          # Kế hoạch Sprint 1–8, nhật ký họp, báo cáo W1.md–W8.md
├── SRS/                          # Phân tích & đặc tả yêu cầu (SRS.md)
├── SWD/                          # Thiết kế kiến trúc, DB, UI/UX (SWD.md)
├── docs/                         # DATA_DICTIONARY.md, ROLE_MATRIX.md, TEST_PLAN.md, DEPLOYMENT.md
└── README.md
```

---

## 4. Hướng dẫn cài đặt & chạy Local

### Bước 1: Clone repo và tạo file cấu hình từ file mẫu
```bash
git clone <link-repo-cua-nhom>
cd <ten-thu-muc-repo>

cp .env.example .env
cp config/odoo.conf.example config/odoo.conf
```
> Mở `.env` và `config/odoo.conf`, thay mật khẩu mẫu bằng mật khẩu riêng (dùng chữ và số). **Tuyệt đối không commit 2 file này lên Git.**

### Bước 2: Khởi động hệ thống bằng Docker Compose
```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```
Truy cập trình duyệt tại: **http://localhost:8069** (hoặc `http://127.0.0.1:8069`).

### Bước 3: Khởi tạo Database lần đầu
## 5. Cài đặt, Nâng cấp & Kiểm thử Custom Addon

### Cài mới / Nâng cấp addon qua CLI
```bash
docker compose stop web
# Cài lần đầu (thay -i bằng -u để nâng cấp)
docker compose run --rm web odoo -d odoo_lab -i lab_equipment,lab_sale_extension --stop-after-init --no-http
docker compose up -d web
```

### Chạy Automated Test (`TransactionCase`)
*(Chạy trên DB kiểm thử riêng `odoo_test`, không chạy trên DB chính)*
```bash
docker compose stop web
docker compose run --rm web odoo -d odoo_test -i lab_equipment --test-enable --test-tags /lab_equipment --stop-after-init --no-http
docker compose up -d web
```

### Backup & Restore
- Backup đầy đủ (DB + Filestore): vào `http://localhost:8069/web/database/manager` → chọn **Backup** định dạng **ZIP** (lưu ngoài Git).
- **Cảnh báo:** Không chạy `docker compose down -v` vì sẽ xóa toàn bộ dữ liệu volume.

---

## 6. Quy trình làm việc Git & Jira
1. Nhận task trên Jira (chuyển trạng thái sang `In Progress`).
2. Tạo nhánh riêng từ `main` kèm mã Jira:
   ```bash
   git checkout main && git pull
   git checkout -b feature/PMP-12-mo-ta-ngan
   ```
3. Commit có gắn mã task:
   ```bash
   git commit -m "PMP-12: Mo ta thay doi"
   ```
4. Push nhánh lên remote, mở **Pull Request / Merge Request**, gắn link vào Jira và chuyển sang `In Review`.
5. Sau khi có thành viên review đạt và Leader merge vào `main` → chuyển Jira sang `Done`.
