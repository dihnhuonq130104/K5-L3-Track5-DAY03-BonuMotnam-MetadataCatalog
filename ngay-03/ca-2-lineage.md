# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.
>
> Nhóm chọn Ca 2 theo hướng dẫn của lab coach (chỉ làm một ca).

**Nhóm:** BonuMotnam
**Vai trong ca này:** trưởng nhóm dihnhuonq130104 · thư ký nghongsan · người trình bày laminh-h · người phản biện Thuydesign · hỗ trợ NguyenQuangDunghe161764

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: có dữ liệu gì, ở đâu, của ai, nghĩa là gì (đơn vị là bộ dữ liệu, bảng, cột); trả lời nửa đầu câu hỏi của OCC: bảng nào chứa dữ liệu lỗi và ai là owner.
- Lineage: dữ liệu đi qua những bước nào và bị đổi ở đâu (đơn vị là cạnh nối giữa hai bộ dữ liệu kèm phép biến đổi); trả lời nửa sau: báo cáo nào nằm phía sau bảng bị lỗi. OCC phạt Citi năm 2024 chính vì thiếu phần này.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn **hướng B (từ trên xuống)**: bắt đầu từ báo cáo bắt buộc quan trọng nhất, truy lineage ngược về nguồn, đặt kiểm soát ở từng bước chuyển đổi. Không chọn A vì nhiều năm mới có kết quả trong khi lệnh yêu cầu kế hoạch trong 30 ngày và rà soát hằng quý; không chọn C làm chính vì năm 2023 Fed New York đã kết luận kiểm soát bù trừ không hiệu quả. Giữ đối soát thủ công chỉ làm lớp tạm thời cho báo cáo chưa kịp truy lineage.
- Tiêu chí CDE: sai thì con số trên báo cáo bắt buộc sai, hoặc kéo theo quyết định tiền bạc lớn.
- Ở CaseCo bắt đầu với **5 CDE** của doanh thu theo kênh: `thanh_toan.so_tien`, `thanh_toan.don_vi`, `chuyen_di.gia_cuoc_vnd`, `chuyen_di.kenh`, `chuyen_di.ket_thuc_luc`.

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- Trưởng khối Tài chính (owner của bảng `doanh_thu_theo_kenh` trong catalog; người chịu trách nhiệm về ý nghĩa con số doanh thu). Steward lo cập nhật hằng ngày; Data Engineering là custodian, vận hành pipeline, không phải owner. Phụ lục 3 cho thấy nếu không gán một chức danh nghiệp vụ, cả ba nhóm đều nói "không phải việc của tôi".

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | `chuyen_di` → `stg_chuyen_di` (`01_stg_chuyen_di.sql`, lọc `trang_thai = 'hoan_thanh'`) | Có | Owner bảng doanh thu theo kênh, Khối Vận hành |
| 2 | `thanh_toan` → `stg_thanh_toan` (`02_stg_thanh_toan.sql`, lọc `thanh_cong`, không quy đổi `don_vi`) | Có | Owner bảng doanh thu theo kênh, Khối Tài chính |
| 3 | `stg_chuyen_di` + `stg_thanh_toan` → `doanh_thu_theo_kenh` (`03_...sql`, LEFT JOIN, `SUM(so_tien)`) | Có: lỗi `nghin_VND` của đối tác HK02 lọt vào đây, kênh doi_tac tuần 23/11 "giảm" 18,9% | Owner bảng doanh thu theo kênh, Khối Tài chính, Marketing |
| 4 | `doanh_thu_theo_kenh` → `dashboard_doanh_thu` (`04_...sql`, gộp theo tuần, tính % so tuần trước) | Không đổi tổng, chỉ gộp | Ban điều hành, Marketing |
| 5 | `dashboard_doanh_thu` → `phan_bo_ngan_sach` (`05_...sql`, chia % ngân sách theo tuần mới nhất) | Có: doi_tac bị chia thiếu ngân sách (21,4%) | Marketing |
