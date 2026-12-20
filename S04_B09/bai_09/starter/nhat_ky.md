# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Hỏi ban tổ chức"

Họ tên: Đoàn Nguyễn Minh Tâm

Lớp: HCM-KS26-CNTT2


| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề h2 "Hỏi ban tổ chức" trong section id="hoi-dap", đặt ngay sau mục "Đăng ký" trong main | Giữ | Cùng cấp h2 với mục "Đăng ký", không nhảy cấp tiêu đề, đúng vị trí đề yêu cầu | Script: mục "Dàn ý của trang khớp với đề" đạt (script tự thêm mục này vào dàn ý khi có h2 "Hỏi ban tổ chức"); mục "section, article nào cũng có tiêu đề" đạt |
| Thẻ form action="/hoi-dap" method="post" | Giữ | Đúng địa chỉ nhận của đề; dùng post để email người hỏi không hiện trên thanh địa chỉ | Trang có 2 form; W3C không báo lỗi; mục "Ô nhập và nút nằm trong biểu mẫu" đạt |
| Ô email: label for="email-nguoi-hoi" đứng riêng, input type="email" id="email-nguoi-hoi" name="email_nguoi_hoi" required | Giữ | Đúng kiểu ô, bắt buộc; id không trùng id="email" của biểu mẫu đăng ký; id nối gạch ngang, name nối gạch dưới | Script: "Ô nào cũng có nhãn, for của nhãn trùng id của ô" và "id nối bằng gạch ngang, name nối bằng gạch dưới" đạt; kiểm id trùng: không có. Thử trong Chrome: gõ "abc" thì checkValidity() là false |
| Ô câu hỏi: label for="cau-hoi" đứng riêng, textarea id="cau-hoi" name="cau_hoi" required maxlength="300" | Giữ | Nhiều dòng nhờ textarea, tối đa 300 ký tự nhờ maxlength, bắt buộc nhờ required | Thử trong Chrome: dán 350 ký tự thì chỉ nhận 300; để trống thì checkValidity() là false |
| Nút button type="submit" chữ "Gửi câu hỏi", nằm trong form | Giữ | Đúng chữ nút của đề; có type rõ ràng theo quy ước | Script: "Chỉ dùng kiểu ô, thuộc tính đã học; không dùng ARIA" đạt |
| Toàn bộ mục mới | Giữ (không có điều phải sửa hay loại bỏ) | Đã soát tìm div, fieldset, legend, role, aria-*, nhãn bọc ô, rows, cols, style, class: mã AI viết không có thứ nào trong số này, và chỉ dùng thẻ, thuộc tính của Session 01 và 03 | Script: mục "Không dùng div", "Không có CSS và JavaScript", "Chỉ dùng thẻ đã học ở buổi này", "Thẻ lồng nhau đúng quan hệ cha con" đều đạt; W3C (vnu.jar): không lỗi, không cảnh báo; script 55/55 mục đạt |

## Câu lệnh đã gửi cho AI

Câu lệnh đầu (kèm đề bài, các tệp phát và hai ảnh mẫu):

```text
- Tôi muốn viết thêm mục "Hỏi ban tổ chức" đặt ngay sau mục "Đăng ký" trong nội dung chính: một biểu mẫu thứ hai gửi tới /hoi-dap có ô thư điện tử của người hỏi, ô câu hỏi viết được nhiều dòng (tối đa 300 ký tự) và nút "Gửi câu hỏi"; cả hai ô bắt buộc để phục vụ cho dự án html mà tôi đang học.
- Không được dùng kiến thức ngoài, tất cả những kiến thức bạn sử dụng để hỗ trợ tôi viết đều phải nằm trong bài học mà tôi đã học và không dùng bất cứ code nâng cao nào. Hãy dùng những code mà trong chương trình tôi đã được tiếp xúc và đã học. 
```
