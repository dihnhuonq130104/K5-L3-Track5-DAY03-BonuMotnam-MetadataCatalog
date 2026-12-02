# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** BonuMotnam
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | C (thuật ngữ), D (catalog, lineage), E (hợp đồng, golden record, quan sát viên) |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | A (pipeline, tìm lỗi, demo), B (lineage tự động, định nghĩa) |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Hai kênh: `doanh_nghiep` tuần 16/11 (−18,4%, 30.393.000 → 24.801.000 đồng) và `doi_tac` tuần 23/11 (−18,9%, 42.556.000 → 34.519.025 đồng).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach` (theo `lineage.py --tac-dong thanh_toan`).
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - `doi_tac` tuần 23/11 là lỗi dữ liệu: 67 thanh toán của đối tác HK02 ghi `don_vi = 'nghin_VND'` (so_tien ~135); `02_stg_thanh_toan.sql` không quy đổi, `03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(so_tien)`; quy đổi đúng thì ~43,5 triệu (+2,3%), số chuyến tăng 280 → 294. `doanh_nghiep` tuần 16/11 là dao động thật: toàn VND, số chuyến giảm 205 → 172, doanh thu mỗi chuyến ổn định ~149 nghìn. Truy vấn: `SELECT c.kenh, tuần, t.don_vi, COUNT(*), AVG(t.so_tien) FROM chuyen_di c JOIN thanh_toan t ON t.chuyen_id = c.chuyen_id WHERE t.trang_thai = 'thanh_cong' GROUP BY kenh, tuần, don_vi`.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - A 5.083 (Vận hành): tài xế bấm kết thúc chuyến, bảng `chuyen_di`. B 4.894 (Tài chính): thanh toán thành công trừ hoàn tiền trong 7 ngày, bảng `thanh_toan`. C 5.247 (Marketing): lượt đặt không bị hủy trong 2 phút đầu, `su_kien_ung_dung`. Cùng 2/11–29/11/2026; khác nhau vì khác sự kiện, nguồn và cửa sổ thời gian, không phải nhập sai.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả hai thuật ngữ có sự kiện, khoảng thời gian, hệ thống nguồn, cái không tính |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung do Chủ tịch hội đồng dữ liệu ký (một chức danh) |
| Catalog có owner nghiệp vụ | 20 | 11 dòng, owner là chức danh nghiệp vụ; Data Engineering là custodian |
| Lineage và lỗi | 20 | 7 cạnh thật, có bước ngoài SQL; phân biệt lỗi đơn vị tiền (doi_tac) với dao động thật (doanh_nghiep) |
| Hợp đồng kiểm tra được | 20 | Đơn vị đồng (VND), ngưỡng là con số, báo trước 14 ngày |
| Tổng | 100/100 | |
