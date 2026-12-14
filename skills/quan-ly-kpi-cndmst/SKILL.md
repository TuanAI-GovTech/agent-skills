---
name: quan-ly-kpi-cndmst
description: Tự động hóa quy trình quản lý KPI công chức (tháng, quý, năm) theo Nghị định 335/2025/NĐ-CP và liên thông đánh giá đảng viên theo Quy định 366-QĐ/TW cho Phòng Công nghệ và Đổi mới sáng tạo. Dùng khi cần tổng hợp nhật ký công việc, quy đổi giờ chuẩn VTVL (1.904 giờ/năm), tính điểm KPI 3 trục (a, b, c), xuất Excel Dashboard, lập Phiếu Mẫu số 01/02, Phụ lục minh chứng vượt mức, bảng lọc trần HTXSNV, Bản kiểm điểm Đảng viên Mẫu 2B và đóng gói công cụ chạy 1 chạm trên Windows.
---

# Quản lý KPI Công chức & Đánh giá Đảng viên (Phòng CN&ĐMST)

Chuẩn hóa và tự động hóa quy trình khép kín từ nhật ký công việc hằng ngày đến hồ sơ đánh giá công chức (trước 15/12) và hồ sơ kiểm điểm đảng viên (trước 20/12) cho Phòng Công nghệ và Đổi mới sáng tạo.

## Khi nào sử dụng

- Tổng hợp dữ liệu công việc hằng ngày (nhật ký văn bản đi, bảng VTVL, hồ sơ thẩm định, góp ý văn bản, kiểm tra tiến độ NVKHCN, báo cáo chuyên đề) để tính KPI tháng, quý, năm.
- Lập Excel Dashboard theo dõi 12 tháng / 4 quý, cảnh báo trễ hạn và lọc trần 20% (hoặc 25%) Hoàn thành xuất sắc nhiệm vụ.
- Xuất trọn bộ biểu mẫu Word (`.docx`) chuẩn thể thức Nghị định 30/2020/NĐ-CP: Phiếu Mẫu số 01 (tháng/quý), Mẫu số 02 (năm), Phụ lục minh chứng ≥ 30% vượt mức và Bản kiểm điểm Đảng viên Mẫu 2B.
- Đóng gói script Python cục bộ và file chạy 1 chạm `CHAY_DANH_GIA_KPI.bat` cho người dùng không chuyên kỹ thuật trên Windows.

## 1. Khung pháp lý & Công thức chấm điểm (2026)

### Đánh giá Công chức (Tháng, Quý, Năm)
- **Căn cứ:** Luật Cán bộ, công chức số 80/2025/QH15 (Điều 25–27) và Nghị định 335/2025/NĐ-CP (hiệu lực từ 01/01/2026).
- **Thang điểm 100:** `30 điểm Tiêu chí chung` + `70 điểm Kết quả thực hiện nhiệm vụ`.
- **Công thức (Chuyên viên không giữ chức vụ lãnh đạo):**
  - `Điểm nhiệm vụ = 70 × (a + b + c) / 3`
  - Trong đó:
    - `a`: Tỷ lệ số lượng sản phẩm quy đổi theo định mức giờ chuẩn VTVL (`1.904 giờ/người/năm`).
    - `b`: Chất lượng sản phẩm.
    - `c`: Tiến độ thực hiện.
- **4 mức xếp loại:**
  - **Hoàn thành xuất sắc nhiệm vụ (HTXSNV):** ≥ 90 điểm, 100% nhiệm vụ đúng hạn, ≥ 30% nhiệm vụ vượt mức có minh chứng, trần tối đa 20% (hoặc 25% nếu đơn vị có thành tích nổi trội).
  - **Hoàn thành tốt nhiệm vụ (HTTNV):** 70 đến < 90 điểm.
  - **Hoàn thành nhiệm vụ (HTNV):** 50 đến < 70 điểm.
  - **Không hoàn thành nhiệm vụ (KHTNV):** < 50 điểm hoặc vi phạm kỷ luật.
- **Mốc hoàn thành:** Trước ngày **15/12** hằng năm.

### Đánh giá Đảng viên cuối năm
- **Căn cứ:** Quy định 366-QĐ/TW (30/8/2025), Hướng dẫn 43-HD/BTCTW, Công văn 2772-CV/BTCTW (13/11/2026) và Quy định 221-QĐ/TW (05/10/2026) về lấy ý kiến nơi cư trú toàn trình trên môi trường điện tử.
- **Nguyên tắc liên thông:**
  - Kế thừa trực tiếp bảng kê 70 điểm nhiệm vụ từ KPI quý/tháng.
  - **Tuyệt đối không cộng dồn cơ học** kết quả các quý để xếp loại cuối năm.
  - Bổ sung kiểm điểm công tác tư tưởng, kỷ luật phát ngôn, trách nhiệm nêu gương và chừa sẵn mục nhận xét chi ủy nơi cư trú điện tử theo Quy định 221-QĐ/TW.
- **Mốc hoàn thành:** Trước ngày **20/12** hằng năm.

## 2. Bảng quy đổi 5 nhóm sản phẩm đầu ra VTVL Phòng CN&ĐMST

| Nhóm sản phẩm đầu ra | Sản phẩm chuẩn | Giờ chuẩn quy đổi |
| :--- | :--- | :--- |
| Thẩm định / Ý kiến công nghệ dự án đầu tư | Công văn ý kiến / Báo cáo thẩm định + Phiếu trình | 12 – 24 giờ/hồ sơ |
| Góp ý dự thảo QPPL, Đề án, Chiến lược | Công văn góp ý pháp lý + Bảng tổng hợp đối chiếu | 16 – 32 giờ/văn bản |
| Kiểm tra tiến độ, nghiệm thu NVKHCN | Biên bản kiểm tra (Mẫu V.04) + Báo cáo 3 trục | 20 – 40 giờ/nhiệm vụ |
| Báo cáo chuyên đề, DNKHCN, NQ 50 | Báo cáo tổng hợp + Bảng Excel chuẩn hóa | 24 – 48 giờ/báo cáo |
| Thẩm định quy hoạch, ĐTM, sáng kiến | Văn bản thẩm định / Hồ sơ sáng kiến kèm minh chứng | 16 – 40 giờ/hồ sơ |

## 3. Quy tắc an toàn & Bảo toàn môi trường

1. **Phạm vi xử lý:** Chỉ thao tác trong thư mục dự án đang mở; **không** sửa, xóa hay ghi đè file gốc đầu vào.
2. **Quản lý phiên bản script:** Đặt tên script theo chuẩn `MMDD_KPI_CNDMST_V[xx].py` và giữ lại bản cũ để có thể hoàn tác.
3. **Tách biệt thư mục đầu ra:** Xuất toàn bộ kết quả vào thư mục riêng:
   - `01_KET_QUA_KPI_CONG_CHUC/`
   - `02_HO_SO_DANG_VIEN/`
4. **Môi trường cục bộ:** Chạy mượt trên CPU-only, tự kiểm tra và cài đặt thư viện Python cần thiết nếu thiếu; tích hợp phím dừng khẩn cấp `Ctrl + Shift + Q` nếu có giao diện tự động.

## 4. Quy trình thực thi tuần tự

1. **Khảo sát & Ánh xạ dữ liệu:** Quét toàn bộ cây thư mục hiện tại để đọc dữ liệu công việc hằng ngày, bảng VTVL và tài liệu hướng dẫn kiểm điểm, ánh xạ sang 5 nhóm sản phẩm VTVL.
2. **Tính toán KPI & Xuất Dashboard Excel:** Viết script Python tính 3 trục `(a, b, c)` trên nền `1.904 giờ/năm`, tổng hợp thang điểm 100 (`30 + 70`), xuất Excel Dashboard theo dõi 12 tháng / 4 quý, gắn cờ cảnh báo trễ hạn và tạo bảng lọc trần 20% HTXSNV.
3. **Xuất hồ sơ Word chuẩn Nghị định 30/2020/NĐ-CP:**
   - Trong `01_KET_QUA_KPI_CONG_CHUC/`: Phiếu Mẫu số 01 (tháng/quý), Mẫu số 02 (năm), Phụ lục minh chứng ≥ 30% vượt mức.
   - Trong `02_HO_SO_DANG_VIEN/`: Bản kiểm điểm Đảng viên Mẫu 2B liên thông bảng kê nhiệm vụ (không cộng dồn cơ học, có mục nhận xét cư trú điện tử theo Quy định 221-QĐ/TW).
4. **Đóng gói 1 chạm:** Tạo file `CHAY_DANH_GIA_KPI.bat` cho phép chạy toàn bộ quy trình bằng thao tác bấm đúp và tự mở thư mục kết quả.
5. **Ghi nhớ & Bàn giao:** Lưu cấu trúc thư mục và quy tắc quy đổi vào `AGENTS.md`; báo cáo ngắn gọn bằng tiếng Việt danh sách file đã tạo và hướng dẫn bấm đúp file `.bat`.

## 5. Cổng kiểm chứng bắt buộc

Trước khi bàn giao, bắt buộc xác minh:
- Kiểm tra cú pháp và chạy thử 100% trên dữ liệu thật (hoặc tự tạo file Excel mẫu 9 chuyên viên nếu thư mục chưa có dữ liệu đầu vào).
- Xác nhận tiếng Việt UTF-8 không lỗi font, công thức Excel không lỗi (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`), không còn chữ chờ điền dang dở ở phần số liệu.
- Chạy thử `CHAY_DANH_GIA_KPI.bat` thành công từ đầu đến cuối.

## 6. Mẫu Siêu Câu Lệnh 5 Khối (tham chiếu nhanh)

```text
[KHỐI 1 — MỤC TIÊU VÀ GIÁ TRỊ ĐẦU RA]
Tôi là người dùng không rành kỹ thuật, chỉ thao tác copy-paste và bấm nút chạy sẵn. Hãy xây dựng và chạy hoàn chỉnh hệ thống tự động ngay trong thư mục dự án đang mở để:
1. Đọc toàn bộ dữ liệu công việc hằng ngày (nhật ký văn bản đi, bảng VTVL, hồ sơ thẩm định, góp ý văn bản, kiểm tra tiến độ NVKHCN, báo cáo chuyên đề) và tài liệu hướng dẫn kiểm điểm có sẵn.
2. Tính điểm KPI tháng, quý, năm theo Nghị định 335/2025/NĐ-CP (30 điểm chung + 70 điểm nhiệm vụ theo 3 trục a, b, c trên nền 1.904 giờ/năm).
3. Xuất trọn bộ hồ sơ: Phiếu Mẫu số 01 (tháng/quý), Mẫu số 02 (năm) + Phụ lục minh chứng ≥ 30% vượt mức + Bảng lọc trần 20% HTXSNV (trước 15/12); liên thông sang Bản kiểm điểm Đảng viên Mẫu 2B theo Quy định 366-QĐ/TW và Công văn 2772-CV/BTCTW (không cộng dồn cơ học, chừa mục cư trú điện tử Quy định 221-QĐ/TW, trước 20/12).
4. Đóng gói file chạy 1 chạm CHAY_DANH_GIA_KPI.bat.

[KHỐI 2 — QUY TẮC AN TOÀN VÀ BẢO TOÀN MÔI TRƯỜNG]
- Chỉ xử lý trong thư mục đang mở; KHÔNG sửa, xóa hay ghi đè file gốc đầu vào.
- Đặt tên script theo chuẩn MMDD_KPI_CNDMST_V[xx].py, giữ bản cũ để hoàn tác.
- Xuất kết quả vào thư mục riêng (01_KET_QUA_KPI_CONG_CHUC/, 02_HO_SO_DANG_VIEN/).
- Chạy mượt trên CPU-only, tự kiểm tra thư viện Python, tích hợp phím dừng khẩn cấp Ctrl + Shift + Q nếu có giao diện tự động.

[KHỐI 3 — NHIỆM VỤ THỰC THI TUẦN TỰ]
1. Khảo sát tự động toàn bộ cây thư mục để ánh xạ dữ liệu sẵn có sang 5 nhóm sản phẩm VTVL.
2. Viết script Python tính 3 trục (a, b, c), xuất Excel Dashboard theo dõi 12 tháng/4 quý và gắn cờ cảnh báo trễ hạn.
3. Xuất file Word (.docx) chuẩn Nghị định 30/2020/NĐ-CP cho Mẫu 01, Mẫu 02, Phụ lục minh chứng và Mẫu 2B Đảng viên.
4. Tạo file CHAY_DANH_GIA_KPI.bat chạy 1 chạm và tự mở thư mục kết quả.

[KHỐI 4 — CỔNG KIỂM CHỨNG BẮT BUỘC]
- Kiểm tra cú pháp và chạy thử 100% trên dữ liệu thật (hoặc tự tạo file Excel mẫu 9 chuyên viên nếu chưa có).
- Xác nhận tiếng Việt UTF-8 không lỗi font, công thức Excel không lỗi, không còn chữ chờ điền dang dở ở phần số liệu.
- Chạy thử file CHAY_DANH_GIA_KPI.bat thành công.

[KHỐI 5 — GHI NHỚ HỌC TẬP & BÀN GIAO]
- Lưu cấu trúc thư mục và quy tắc quy đổi vào AGENTS.md.
- Báo cáo ngắn gọn bằng tiếng Việt: các file đã tạo và cách bấm đúp file .bat.
```
