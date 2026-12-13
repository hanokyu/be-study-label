# 🧪 Tạo Nhãn Ống Nghiệm BE

Ứng dụng Streamlit tạo nhãn in cho ống nghiệm trong nghiên cứu tương đương sinh học
(Bioequivalence – BE). Từ các thông số của nghiên cứu (mã nghiên cứu, số người tình
nguyện, số giai đoạn, số thời điểm lấy mẫu), ứng dụng tự động sinh file PDF chứa toàn
bộ nhãn, sẵn sàng để in trên khổ giấy tem Tomy A4 (5 cột × 6 hàng nhãn/tờ).

Mỗi giai đoạn (period) gồm 3 bản nhãn:

- **Ống Tổng** – sắp xếp theo người tình nguyện
- **Ống A** – sắp xếp theo thời điểm lấy mẫu
- **Ống S** – sắp xếp theo thời điểm lấy mẫu

## Tính năng

- **Sinh PDF nhãn** theo đúng khổ giấy 5×6 nhãn/tờ, tự động phân trang.
- **Xem trước nhãn** ngay trên web trước khi tải PDF: xem trang đầu tiên (Ống Tổng -
  Giai đoạn 1) để kiểm tra nhanh hình dạng và nội dung chữ có ổn hay không trước khi in.
- **Ghi nhớ thông số đã nhập lần cuối**: mã nghiên cứu, số người tình nguyện, số giai
  đoạn, số thời điểm lấy mẫu được lưu vào file `last_params.json` cạnh ứng dụng và tự
  động điền lại ở lần mở sau, giúp không phải nhập lại từ đầu.
  > Lưu ý: nếu chạy trên nền tảng hosting có filesystem tạm thời (ví dụ Streamlit
  > Community Cloud), file này có thể bị xóa khi app khởi động lại/redeploy. Khi chạy
  > trên máy cá nhân (`streamlit run`), thông số sẽ được giữ lại lâu dài.
- **Tuỳ chỉnh tên nhãn**: đổi tên ống thứ 2 / thứ 3 (mặc định A / S) và ký hiệu người
  tình nguyện / thời điểm (mặc định S / T). Ví dụ đổi Ống S thành Ống R thì tiêu đề in
  "ONG R" và mã ống có hậu tố `_R`. Tên tuỳ chỉnh được ghi nhớ cùng các thông số khác.
- **Tuỳ chỉnh khổ nhãn (thử nghiệm)**: mục riêng, tắt theo mặc định, cho phép đổi số
  cột/hàng mỗi trang, kích thước nhãn, khoảng cách và cỡ chữ để dùng với các loại giấy
  tem khác ngoài Tomy A4 5×6. Có tuỳ chọn tự động co cỡ chữ theo kích thước nhãn để
  tránh tràn chữ, và cảnh báo nếu bố cục vượt khổ giấy A4. Dùng phần Xem trước nhãn để
  kiểm tra bố cục tuỳ chỉnh trước khi in.

## Cài đặt & chạy trên máy cá nhân

1. Cài các thư viện cần thiết:

   ```bash
   pip install -r requirements.txt
   ```

2. Chạy ứng dụng:

   ```bash
   streamlit run streamlit_app.py
   ```

3. Mở trình duyệt theo địa chỉ được in ra (mặc định `http://localhost:8501`).

## Cách sử dụng

1. Nhập **Mã nghiên cứu**, **số người tình nguyện**, **số giai đoạn**, **số thời điểm
   lấy mẫu**.
2. Xem thông tin tổng quan (tổng số ống, tổng số nhãn) để kiểm tra số lượng trước khi in.
3. Dùng phần **Xem trước nhãn** để duyệt qua từng trang, kiểm tra nội dung nhãn đúng
   trước khi in giấy tem.
4. Nhấn **Tạo PDF**, sau đó nhấn **Tải xuống PDF** để lấy file in.

## Công nghệ sử dụng

- [Streamlit](https://streamlit.io/) – giao diện web
- [ReportLab](https://www.reportlab.com/) – sinh file PDF
