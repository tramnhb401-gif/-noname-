# -CNPM odoo19-
#Vy
#Nguyen Phu Tu
#Vu Huy
1. Nhập **Master Password** (giá trị `admin_passwd` trong `config/odoo.conf`).
2. Database Name: `odoo_lab`, Country: `Vietnam`, bỏ chọn **Demo Data**.
3. Cài đặt các ứng dụng chuẩn: `Sales`, `Purchase`, `Inventory`, `Invoicing`, `CRM`, `Contacts`.

---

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

---

## 7. Giới hạn triển khai & Lỗi còn tồn tại
- Môi trường hiện tại phục vụ **phát triển local / học tập** (đơn công ty, `workers=0`, `list_db=True`), chưa cấu hình HTTPS reverse proxy và tách PostgreSQL role cho production.
- Phiên bản Community không bao gồm Odoo Studio và hóa đơn điện tử/kế toán tuân thủ pháp lý Việt Nam mặc định.
- **Lỗi đã biết / tồn đọng:** *(Cập nhật sau mỗi Sprint)*
