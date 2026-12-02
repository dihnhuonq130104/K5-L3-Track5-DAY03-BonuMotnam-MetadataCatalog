# Phân công · Lab 3 · Track 5 · Ngày 3

> Nhóm BonuMotnam · 5 người. Thay A–E bằng tên GitHub của từng bạn.

## Chia việc

| Người | Mảng | Trong giờ lab (12:00–12:45) | Trước buổi Ngày 4 |
|---|---|---|---|
| **A** | Kỹ thuật (lead) | Chạy `chay_pipeline.py`, đọc `du-lieu/sql/01–05`, tìm mức giảm ~18% và phân biệt lỗi dữ liệu với dao động thật. Trả lời câu 1 và 3 trong `ngay-03/lab-catalog.md`. **Trình bày demo** | Bài viết cá nhân |
| **B** | Kỹ thuật | `lineage.py --tac-dong thanh_toan` và `lineage.py --ghi`; chạy/đọc 3 định nghĩa trong `du-lieu/sql/phan-tich/`. Trả lời câu 2 và 4. Điền mục "Kết quả của mảng kỹ thuật" trong `lineage-doanh-thu-theo-kenh.md` | So `lineage-tu-dong.md` với bản vẽ tay, ghi ≥ 1 khác biệt kèm lý do |
| **C** | Nghiệp vụ | 2 thuật ngữ trong `capstone/thuat-ngu.md` ("Chuyến hoàn thành", "Doanh thu theo kênh"): sự kiện, khoảng thời gian, hệ thống nguồn, không tính, steward, người duyệt (một chức danh, không ghi "hội đồng") | Nâng lên ≥ 10 thuật ngữ. Điền mục "Glossary & catalog" trong `capstone/van-hanh/charter-v0.md` |
| **D** | Nghiệp vụ | Catalog `capstone/catalog/README.md` ≥ 8 dòng (owner là chức danh nghiệp vụ, steward, custodian, dữ liệu cá nhân Có/Không, CDE). Vẽ lineage tay (mermaid + bảng bước), có bước nằm ngoài SQL; làm cùng B | Catalog đủ 11 dòng. Cập nhật dòng Metadata trong `capstone/van-hanh/muc-truong-thanh.md` kèm đường dẫn bằng chứng |
| **E** | Nghiệp vụ + **quan sát viên** | Hợp đồng `capstone/catalog/hop-dong-chuyen-di.md` (đơn vị tiền, ngưỡng là con số, số ngày báo trước, bên dùng). Chấm phiếu 5 tiêu chí trong `lab-catalog.md`. Điền `TEAM.md`, chạy `py -m labkit`, push | Golden record `capstone/catalog/golden-record-tai-xe.md`: mỗi trường 2 nguồn + quy tắc khi mâu thuẫn, quy tắc gộp mã `-B` |

## Lịch 45 phút

| Giờ | Việc |
|---|---|
| 12:00 | Phân công, A/B chạy pipeline |
| 12:03 | C viết thuật ngữ · A/B chạy script, đọc SQL |
| 12:12 | D làm catalog + lineage tay · B ghép lineage tự động |
| 12:27 | E viết hợp đồng · A chốt lỗi dữ liệu và bằng chứng |
| 12:39 | Xuất file từ trang lab, E chấm, chạy `py -m labkit`, push |
| 12:45 | Demo ~2 phút (A trình bày) |

## Ca thảo luận: nhóm chọn Ca 2 · Citigroup (theo hướng dẫn lab coach, chỉ làm 1 ca)

| Vai | Người | Việc |
|---|---|---|
| Dẫn | A | Giữ nhịp, giữ câu hỏi |
| Ghi | E | Điền `ngay-03/ca-2-lineage.md` |
| Trình bày | D | Nói thay nhóm |
| Phản biện | C | Tìm chỗ yếu trong lập luận |
| Hỗ trợ | B | Tra hồ sơ `docs/ho-so-ca/citigroup-lineage.md`, handout 04, kết quả lineage của lab |

## Việc cá nhân (ai cũng làm)

- Phiếu ra lớp (giấy, cuối buổi).
- Bài viết cá nhân ≤ 500 chữ + 1 hình lineage, nộp LMS trước Ngày 4.
- Mục `### @ten-github` trong `TEAM.md`.
- Nộp link fork trên LMS.

## Nhắc luật

- Owner là chức danh nghiệp vụ; Data Engineering/IT là custodian.
- Định nghĩa phải có mốc và khoảng thời gian.
- Ngưỡng hợp đồng phải là con số.
- Mô tả do AI viết mở đầu bằng `[AI, chưa duyệt]`.
