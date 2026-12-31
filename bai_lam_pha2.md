# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên** nguyễn công vinh
- **Lớp:** cntt3
- **Link repository:** https://github.com/vinhduy200608-wq/HN-K26-CNTT1-GDWeb-HD01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:
## 4.7. Responsive mobile-first
- Ảnh co giãn, không vượt quá khung chứa và giữ đúng tỉ lệ.
- [x] Khối thẻ hiển thị 1 thẻ mỗi hàng dưới 768px, 1 thẻ mỗi hàng từ 768px đến dưới 1024px và 2 thẻ mỗi hàng từ 1024px.
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px.
- [x] Thẻ xếp dọc dưới 768px, nằm ngang từ 768px.
> Chấm trực tiếp trên file meomap/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 1 / 1 / 2 thẻ mỗi hành
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [X] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px;|Ảnh bị cố định chiều cao 300px, có thể méo tỉ lệ khi ảnh co giãn. | Đổi thành height: auto;.|
| 2 | @media (min-width: 768)|Thiếu đơn vị px, truy vấn không hợp lệ nên CSS bên trong không hoạt động. Hero và card vẫn xếp dọc ở màn hình từ 768px. | Sửa thành @media (min-width: 768px).|
| 3 |  flex-basis: 50%; |Từ 1024px, mỗi thẻ chiếm 50% thay vì 48% theo yêu cầu, khiến kích thước và khoảng cách giữa các thẻ không đúng thiết kế. |Đổi thành flex-basis: 48%;.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| chưa đo|không|
| 768px | 1| chưa đo |không|
| 1280px | 2|chưa do | không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Chưa ghi nhận sai lệch về cách sắp xếp thẻ theo yêu cầu responsive. Cần kiểm tra chiều rộng thực tế của thẻ trong DevTools để xác định chính xác kích thước.