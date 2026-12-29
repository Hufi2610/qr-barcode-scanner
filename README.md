# Quét mã QR & Barcode

Ứng dụng web tĩnh bằng tiếng Việt, quét mã bằng camera hoặc từ ảnh. Hỗ trợ QR Code, EAN, UPC, Code 128 và một số định dạng phổ biến khác.

## Chạy ứng dụng

Mở `index.html` qua HTTPS hoặc localhost để trình duyệt cho phép truy cập camera. Ví dụ:

```sh
python3 -m http.server 8000
```

Sau đó mở `http://localhost:8000`. Ứng dụng tải thư viện quét mã từ CDN nên cần kết nối Internet.

Mỗi lần đẩy thay đổi lên nhánh `main`, GitHub Actions sẽ triển khai trang GitHub Pages.

## Riêng tư

Việc quét và xử lý ảnh/video diễn ra trong trình duyệt; dữ liệu không được gửi lên máy chủ.
