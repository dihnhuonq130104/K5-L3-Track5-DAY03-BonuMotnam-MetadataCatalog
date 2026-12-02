# TEAM · Track 5 · Day 03

- **Tên nhóm:** BonuMotnam
- **Lớp**

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | dihnhuonq130104 | Đinh Thị Hường | 2A202603569 | Kỹ thuật | Chạy pipeline, tìm lỗi dữ liệu kênh doi_tac, câu hỏi kỹ thuật 1 và 3, file phân công, dẫn Ca 2, trình bày demo |
| 2 | NguyenQuangDunghe161764 | Nguyễn Quang Dũng | 2A202604031 | Kỹ thuật | Chạy `lineage.py --tac-dong thanh_toan` và `lineage.py --ghi`, đọc ba định nghĩa "chuyến hoàn thành" trong `phan-tich/`, câu hỏi kỹ thuật 2 và 4, đối chiếu lineage tự động với lineage vẽ tay, hỗ trợ Ca 2 |
| 3 | Thuydesign | Nguyễn Thị Thanh Thúy | 2A202603523 | Nghiệp vụ | Viết thuật ngữ "Chuyến hoàn thành", "Doanh thu theo kênh", "Chuyến đã thu tiền" và chọn người duyệt; mở rộng glossary lên 10 thuật ngữ; mục Glossary & catalog trong charter; phản biện Ca 2 |
| 4 | laminh-h | Hoàng Lam Minh | 2A202603566 | Nghiệp vụ | Catalog 11 bộ dữ liệu (owner, steward, custodian, dữ liệu cá nhân, CDE), lineage vẽ tay và phân tích tác động doanh thu theo kênh, dòng Metadata trong bảng trưởng thành, trình bày Ca 2 |
| 5 | nghongsan | Nguyễn Thị Hồng San | 2A202603513 | Nghiệp vụ, quan sát viên | Hợp đồng dữ liệu `chuyen_di`, phiếu chấm của quan sát viên, ghi kiểm tra nhanh Ca 2, golden record tài xế |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup (nhóm chọn ca này theo hướng dẫn lab coach) | dihnhuonq130104 | nghongsan | laminh-h | Thuydesign |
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

### @NguyenQuangDunghe161764

- **Phần tôi đã đóng góp:** Phụ trách lineage tự động trong mảng kỹ thuật của Lab 3: chạy `python3 scripts/lineage.py --tac-dong thanh_toan` để xác định bốn bộ dữ liệu phía sau bị ảnh hưởng khi `thanh_toan` đổi (`stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`), sinh `lineage-tu-dong.md` bằng `--ghi` và so với lineage vẽ tay. Đọc ba truy vấn trong `du-lieu/sql/phan-tich/` để giải thích vì sao Vận hành, Tài chính và Marketing ra ba con số 5.083, 4.894 và 5.247 cho cùng "chuyến hoàn thành". Hỗ trợ tra hồ sơ ca và handout trong thảo luận Ca 2 · Citigroup.
- **Điều tôi học được:** Lineage tự động chỉ thấy những gì nằm trong SQL: cạnh `su_kien_ung_dung → chuyen_di` do ứng dụng gộp sự kiện thành chuyến nên công cụ bỏ sót, vì vậy vẫn cần người vẽ tay và đối chiếu. Ba con số "chuyến hoàn thành" khác nhau không phải vì ai nhập sai mà vì mỗi khối dùng một sự kiện, một nguồn và một cửa sổ thời gian khác nhau, nên một thuật ngữ phải có đủ ba thành phần đó.

### @NguyenQuangDunghe161764

- **Phần tôi đã đóng góp:** Phụ trách lineage tự động trong mảng kỹ thuật của Lab 3: chạy `python3 scripts/lineage.py --tac-dong thanh_toan` để xác định bốn bộ dữ liệu phía sau bị ảnh hưởng khi `thanh_toan` đổi (`stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`), sinh `lineage-tu-dong.md` bằng `--ghi` và so với lineage vẽ tay. Đọc ba truy vấn trong `du-lieu/sql/phan-tich/` để giải thích vì sao Vận hành, Tài chính và Marketing ra ba con số 5.083, 4.894 và 5.247 cho cùng "chuyến hoàn thành". Hỗ trợ tra hồ sơ ca và handout trong thảo luận Ca 2 · Citigroup.
- **Điều tôi học được:** Lineage tự động chỉ thấy những gì nằm trong SQL: cạnh `su_kien_ung_dung → chuyen_di` do ứng dụng gộp sự kiện thành chuyến nên công cụ bỏ sót, vì vậy vẫn cần người vẽ tay và đối chiếu. Ba con số "chuyến hoàn thành" khác nhau không phải vì ai nhập sai mà vì mỗi khối dùng một sự kiện, một nguồn và một cửa sổ thời gian khác nhau, nên một thuật ngữ phải có đủ ba thành phần đó.

### @Thuydesign

- **Phần tôi đã đóng góp:** Phụ trách thuật ngữ trong mảng nghiệp vụ của Lab 3: viết "Chuyến hoàn thành" và "Doanh thu theo kênh" đủ sự kiện, khoảng thời gian, hệ thống nguồn và cái gì không tính, tách thêm "Chuyến đã thu tiền" để giải thích vì sao Tài chính ra 4.894 còn Vận hành ra 5.083, và chọn Chủ tịch hội đồng dữ liệu ký cho thuật ngữ dùng chung nhiều khối. Mở rộng `capstone/thuat-ngu.md` lên 10 thuật ngữ và điền mục Glossary & catalog trong `charter-v0.md`. Phản biện trong thảo luận Ca 2 · Citigroup.
- **Điều tôi học được:** Một định nghĩa chỉ dùng được khi nói rõ tính theo mốc nào và trong bao lâu: cùng là "chuyến hoàn thành" nhưng đếm lúc tài xế bấm kết thúc, lúc thanh toán thành công hay lúc đặt không bị hủy sẽ ra ba con số khác nhau. Người duyệt phải là một chức danh ở đúng tầng, vì thuật ngữ dùng chung nhiều khối mà để một khối tự ký thì các khối khác không bị ràng buộc.

### @laminh-h

- **Phần tôi đã đóng góp:** Phụ trách catalog và lineage trong mảng nghiệp vụ của Lab 3: điền đủ 11 dòng `capstone/catalog/README.md` với owner là chức danh nghiệp vụ, steward, custodian (Data Engineering), cột dữ liệu cá nhân và CDE; vẽ lineage tay của doanh thu theo kênh, đánh dấu các bước làm đổi con số (01, 02, 03, 05) và ai phải được báo, viết phân tích tác động khi `thanh_toan` đổi. Cập nhật dòng Metadata và glossary trong `muc-truong-thanh.md` kèm đường dẫn bằng chứng. Trình bày thay nhóm trong Ca 2 · Citigroup.
- **Điều tôi học được:** Owner phải là người chịu trách nhiệm về ý nghĩa con số, không phải đội vận hành hệ thống: Data Engineering chạy cả năm bước SQL nhưng chỉ là custodian. Lineage vẽ tay cho thấy bước gộp sự kiện thành chuyến nằm ngoài SQL mà công cụ không thấy, và giúp chỉ ngay ai phải được báo khi một bước như `02_stg_thanh_toan` thay đổi.

### @nghongsan

- **Phần tôi đã đóng góp:** Phụ trách hợp đồng dữ liệu và vai quan sát viên trong Lab 3: viết `capstone/catalog/hop-dong-chuyen-di.md` với đơn vị đồng (VND) cho `gia_cuoc_vnd`, năm quy tắc chất lượng có ngưỡng là con số, báo trước 14 ngày khi đổi schema hoặc đơn vị và danh sách bên dùng; chấm phiếu 5 tiêu chí. Ghi file kiểm tra nhanh Ca 2 · Citigroup. Trước Ngày 4 viết golden record tài xế: nguồn ưu tiên cho từng trường, quy tắc khi mâu thuẫn và quy tắc gộp 5 mã trùng `-B`.
- **Điều tôi học được:** Hợp đồng chỉ có tác dụng khi kiểm tra được: nếu bảng thanh toán có điều khoản đơn vị tiền và số ngày báo trước, việc đối tác HK02 đổi sang `nghin_VND` đã bị chặn trước khi làm sai dashboard. Với golden record, trường nào sai làm tiền đi nhầm người (tài khoản nhận tiền) thì không được gộp tự động mà phải có người xác nhận.
