# TEAM · Track 5 · Day 03

- **Tên nhóm:** BonuMotnam
- **Lớp**

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | dihnhuonq130104 | Đinh Thị Hường | 2A202603569 | Kỹ thuật | Chạy pipeline, tìm lỗi dữ liệu kênh doi_tac, câu hỏi kỹ thuật 1 và 3, file phân công, dẫn Ca 2, trình bày demo |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup (nhóm chọn ca này theo hướng dẫn lab coach) | dihnhuonq130104 | | | |
| Ca 3 · Target Canada | | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @ten-github

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.

### @dihnhuonq130104

- **Phần tôi đã đóng góp:** Phụ trách mảng kỹ thuật trong Lab 3: chạy `tao_du_lieu.py` và `chay_pipeline.py`, đọc dashboard doanh thu theo tuần và chỉ ra hai kênh có tuần giảm khoảng 18% (doanh_nghiep tuần 16/11, doi_tac tuần 23/11). Truy ngược từ `dashboard_doanh_thu` về `thanh_toan` và tìm ra 67 thanh toán của đối tác HK02 ghi đơn vị `nghin_VND` không được quy đổi ở bước `02_stg_thanh_toan.sql` và `03_doanh_thu_theo_kenh.sql`, nên mức giảm của doi_tac là lỗi dữ liệu, còn doanh_nghiep là dao động thật. Viết file phân công `PHAN-CONG.md`, trả lời bốn câu kỹ thuật trong `ngay-03/lab-catalog.md`, dẫn thảo luận Ca 2 · Citigroup và trình bày demo.
- **Điều tôi học được:** Một con số "giảm" trên dashboard chưa chắc là thị trường thật; phải có lineage mới truy được con số đi qua những bước nào và bước nào làm nó đổi. Lỗi đơn vị tiền chỉ lộ ra khi đặt số chuyến cạnh doanh thu và xem doanh thu mỗi chuyến, và nếu bảng `thanh_toan` có hợp đồng dữ liệu ghi rõ đơn vị cùng số ngày báo trước thì lỗi đã bị chặn trước khi tới dashboard.
