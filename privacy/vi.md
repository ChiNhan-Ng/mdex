---
title: Chính sách quyền riêng tư
lang: vi
permalink: /privacy/vi
---

# Chính sách quyền riêng tư — MdEX - MarkdownEx

Ngày hiệu lực: 03/12/2026 · Nhà phát hành: LoveMyApp · Liên hệ: [GitHub Issues](https://github.com/ChiNhan-Ng/mdex/issues) · [English](./) · [日本語](ja)

## 1. Tóm tắt

- MdEX **không có telemetry**, **không có tài khoản riêng**, không quảng cáo. Nhà phát hành không nhận dữ liệu nào từ ứng dụng.
- **Nội dung file của bạn không được MdEX gửi đi đâu.** Dữ liệu MdEX lưu nằm trên máy của bạn.
- Đọc và viết hoạt động ngoại tuyến.

## 2. Kết nối mạng

MdEX chỉ dùng mạng trong hai trường hợp:

1. **Ảnh từ xa khi bạn cho phép.** Ảnh có địa chỉ internet mặc định bị chặn. Bạn có thể cho phép một lần, luôn cho phép với một file, hoặc cho phép tất cả trong Thiết lập. Khi đó ảnh được tải từ máy chủ chứa ảnh; máy chủ đó, như mọi trang web, thấy được địa chỉ IP, thông tin trình duyệt cơ bản và địa chỉ ảnh. MdEX không gửi nội dung file tới máy chủ đó. Bạn chặn lại được trong Thiết lập.
2. **Microsoft Store.** Windows và Microsoft Store kiểm tra giấy phép, trả giá và xử lý việc mua "Bản đầy đủ". Hộp thoại mua là của Microsoft; MdEX không nhận và không lưu thông tin thanh toán, chỉ biết bạn có giấy phép hay không. Microsoft xử lý dữ liệu theo chính sách của Microsoft. Ứng dụng được cập nhật qua Microsoft Store. Mỗi lần mở, MdEX hỏi Microsoft Store xem đã có bản mới chưa; MdEX chỉ nhận về số phiên bản mới và không gửi thông tin nào về bạn hay file của bạn. Bạn tắt được việc này ở Thiết lập → Giới thiệu. Khi bạn bấm đánh giá ứng dụng, hộp thoại đánh giá là của Microsoft; MdEX chỉ biết bạn đã gửi hay đã hủy, không biết số sao hay nội dung bạn viết.

Dùng thử 15 ngày không cần mạng hay đăng nhập: MdEX không gửi thông tin nào để bắt đầu hay theo dõi dùng thử.

Khi bạn bấm liên kết ngoài, nó mở trong trình duyệt mặc định. Với file tải từ internet chưa được bạn tin cậy, MdEX không tải ảnh từ xa và hỏi trước khi mở liên kết. MdEX hiển thị nội dung bằng Microsoft Edge WebView2, một thành phần Windows do Microsoft cung cấp và chịu điều khoản của Microsoft. File HTML bạn xuất giữ nguyên địa chỉ của ảnh từ xa, nên trình duyệt mở file đó có thể tải các ảnh này.

MdEX không gửi báo cáo lỗi, thống kê sử dụng, và không có trình cập nhật riêng.

## 3. Dữ liệu lưu trên máy

| Dữ liệu | Nơi lưu | Nội dung |
|---|---|---|
| Thiết lập | Dữ liệu riêng của ứng dụng | Theme, font, ngôn ngữ, cỡ giao diện, tùy chọn xuất, màu dùng gần đây, nhãn bình luận dùng gần đây (tối đa 50, để gợi ý; không ghi từ chú thích có mật khẩu), màu bạn đặt cho nhãn (nhãn lưu dạng mã băm, không lưu chữ), tên hiển thị trong bình luận nếu bạn đặt, nội dung và đường dẫn CSS riêng, hoa văn thanh tiêu đề đã chọn và bản sao thu nhỏ của hình bạn chọn cho nó, lần đóng thông báo giấy phép gần nhất, đường dẫn các file được phép tải ảnh từ xa, các thư mục bạn tìm gần đây (tối đa 8), lệnh `mdex-cli` đang bật hay tắt |
| File gần đây | Như trên | Đường dẫn, tên, lần mở cuối, vị trí cuộn, chế độ cuối, ghim |
| Phiên làm việc | Như trên | Bố cục cửa sổ/pane, file đang mở, vị trí cuộn, zoom, thư mục và mẫu lọc tên file dùng lần cuối khi tìm nhiều file. Từ khóa tìm và kết quả không được lưu |
| Bản sao lưu | Như trên | Nội dung chưa lưu của tài liệu, để khôi phục khi tắt đột ngột; xóa khi bạn lưu hoặc chọn "Không lưu" |
| **Dùng thử và giấy phép** | Như trên | Thời điểm bắt đầu dùng thử; thời điểm muộn nhất ứng dụng đã thấy (để lùi đồng hồ không kéo dài dùng thử); kết quả kiểm tra giấy phép gần nhất (để dùng ngoại tuyến). Không có thông tin thanh toán |
| Lời mời đánh giá và bản mới | Như trên | Ngày chạy đầu, số ngày bạn có mở ứng dụng, số lần đã mời đánh giá và lựa chọn của bạn; số phiên bản bạn đã chọn bỏ qua. Chỉ lưu trên máy, không gửi đi đâu |
| Nháp bình luận | Như trên | Bình luận, trả lời đang viết hoặc đang sửa mà chưa lưu, đoạn văn bản được bình luận và đường dẫn tài liệu; xóa khi bạn lưu hoặc bỏ nháp, hoặc sau 30 ngày. Với chú thích đặt mật khẩu, nháp chỉ ở trong bộ nhớ |
| Chú thích dự phòng | Như trên | Chú thích của file nằm trong thư mục không ghi được |
| File đã tin cậy | Như trên | Với mỗi file tải từ internet mà bạn bấm "Tin cậy file này": đường dẫn, mã kiểm (SHA-256) của file và của file chú thích. Xóa được ở Thiết lập → Quyền riêng tư |
| Chú thích từng có mật khẩu | Như trên | Đường dẫn và mã định danh của tài liệu từng có chú thích đặt mật khẩu, để cảnh báo khi file chú thích bị thay bằng bản không mật khẩu. Không có mật khẩu |
| Kết quả biểu đồ Matplotlib | Như trên | Hình và chữ mà code trong khối `matplotlib` vẽ và in ra khi bạn bấm Chạy, để mở lại không phải chạy lại (tối đa 200 MB). Code chạy trên máy bạn, trong môi trường cô lập, không có mạng. Xóa được ở Thiết lập → Hiển thị |
| Nhật ký `mdex-cli` | Như trên | Mỗi lần một chương trình khác chạy lệnh `mdex-cli`: thời điểm, lệnh, đường dẫn tài liệu, số thao tác được áp dụng, bị bỏ qua và bị từ chối, có phải lần chạy thử hay không, mã thoát, và một mã lỗi ngắn nếu lệnh thất bại. Không ghi nội dung bình luận. Giữ 500 dòng gần nhất. Xóa được ở Thiết lập → Chung |
| Dữ liệu WebView2 | Như trên | Dữ liệu kỹ thuật và bộ nhớ đệm của thành phần hiển thị |
| **File `.mdpx`** | Cạnh file `.md` (ẩn được trong Thiết lập) | Từ khóa đã ghim, màu, bình luận và trả lời, tên hiển thị của người viết (nếu người đó đặt), nhãn của bình luận, đoạn trích ngữ cảnh để tìm lại vị trí bình luận; với thay đổi làm qua `mdex-cli`: mã băm của mã định danh từng thao tác và thời điểm áp dụng (tối đa 1.000 mục), để chạy lại cùng một lệnh không thêm trùng |
| Ảnh bạn dán/thả | Thư mục `assets` cạnh file `.md` (đổi được tên) | Ảnh bạn chủ động thêm |
| File bạn lưu hoặc xuất | Nơi bạn chọn | `.md`, PDF, DOCX, HTML |

**Về `.mdpx`:** ở chế độ mặc định, nội dung được mã hóa bằng khóa chung của mọi bản MdEX, để tránh đọc/sửa nhầm và phát hiện hỏng. **Đây không phải bảo mật**: ai có MdEX đều mở được. Bạn có thể đặt mật khẩu cho từng file; MdEX không lưu mật khẩu đó ở chế độ rõ và không khôi phục được nếu bạn quên. Gửi cả `.md` và `.mdpx` cho ai là chia sẻ cả chú thích.

**Về tên hiển thị:** nếu bạn đặt "Tên hiển thị trong comment", tên đó được ghi vào file `.mdpx` trên máy, trong mỗi bình luận và trả lời bạn viết, và đi theo file khi bạn tự chia sẻ. MdEX không lấy tên tài khoản Windows, không kiểm tra tên này và không gửi nó đi đâu. Đổi hay xóa tên không sửa các mục đã viết.

**Về `mdex-cli`:** MdEX có kèm lệnh `mdex-cli`, cho phép chương trình khác trên máy bạn đọc bình luận và các từ khóa đã ghim của một tài liệu, và thêm bình luận, trả lời. **Lệnh này tắt cho tới khi bạn bật** ở Thiết lập → Chung. Khi bật, mọi chương trình chạy dưới tài khoản Windows của bạn đọc được nội dung đó, kèm đoạn trích và vị trí của từng bình luận, và thêm được bình luận; chương trình ấy có thể gửi những gì nó đọc được đi nơi khác, theo điều khoản của chính nó chứ không phải của MdEX. Bản thân `mdex-cli` không dùng mạng và không bao giờ sửa file `.md` của bạn. Mục do lệnh thêm vào mang tên tác giả do chương trình gọi lệnh khai, MdEX không xác minh tên này. Lệnh không làm việc với chú thích có mật khẩu.

MdEX không ghi vào file `.md` nếu bạn không lưu hoặc không bật tự động lưu. Hết dùng thử không làm mất chú thích hay file nào; chú thích đã có vẫn xem được.

## 4. Chia sẻ dữ liệu

Nhà phát hành không có dữ liệu của bạn để chia sẻ hay bán. Bên thứ ba chỉ liên quan như nêu ở mục 2: máy chủ chứa ảnh bạn cho phép tải, và Microsoft. Microsoft có thể cung cấp cho nhà phát hành số liệu tổng hợp của Store (lượt cài, lượt mua) theo chính sách của Microsoft; số liệu đó không đến từ mã của MdEX.

## 5. Xem và xóa dữ liệu

- Xóa mục trong danh sách gần đây, xóa nhãn gần đây và các thư mục tìm gần đây (Thiết lập → Quyền riêng tư), xóa bình luận và từ khóa tô màu trong ứng dụng (sau dùng thử, sửa/xóa chú thích trong ứng dụng cần Bản đầy đủ). Không cần mua vẫn xóa được mọi chú thích của một file bằng cách xóa file `.mdpx` của nó (có thể phải bật hiện file ẩn). Bạn cũng xóa được nhật ký `mdex-cli` và tắt lệnh này (Thiết lập → Chung).
- **Gỡ MdEX** (Windows → Ứng dụng): Windows xóa dữ liệu riêng của ứng dụng, kể cả bản sao lưu chưa lưu và chú thích dự phòng. File của bạn, ảnh, file xuất và file `.mdpx` cạnh tài liệu được giữ nguyên.
- Giao dịch mua: quản lý trong tài khoản Microsoft.

## 6. Trẻ em

Nhà phát hành không thu thập dữ liệu cá nhân của bất kỳ ai qua ứng dụng, kể cả trẻ em.

## 7. Thay đổi

Nếu cách xử lý dữ liệu thay đổi, chính sách được cập nhật trước khi phát hành phiên bản đó, kèm ngày hiệu lực mới.

## 8. Liên hệ

LoveMyApp · [https://github.com/ChiNhan-Ng/mdex/issues](https://github.com/ChiNhan-Ng/mdex/issues) (công khai; đừng đăng thông tin cá nhân ở đó)
