# Editor 5: Trang hướng dẫn đọc URL

## Mô tả

Trang HTML trình bày 5 bước hướng dẫn đọc hiểu cấu trúc một URL bằng danh sách `<ol>`.

## Cấu trúc file

```
project/
└── index.html
```

## Nội dung 5 bước

1. **Xác định Protocol** — phần trước `://` (ví dụ: `https`)
2. **Đọc Domain** — phần sau `://` đến dấu `/` đầu tiên (ví dụ: `example.com`)
3. **Theo dõi Path** — phần sau domain đến `?` hoặc `#` (ví dụ: `/products/list`)
4. **Đọc Query String** — phần bắt đầu bằng `?` (ví dụ: `?page=2`)
5. **Nhận ra Fragment** — phần bắt đầu bằng `#` (ví dụ: `#top`)

## Cách chạy

1. Lưu file `index.html` về máy
2. Mở bằng trình duyệt (nhấp đôi hoặc kéo vào Chrome/Firefox)
3. Hoặc dán vào [CodePen](https://codepen.io) để xem online

## Đẩy lên GitHub Pages

```bash
git clone https://github.com/<username>/url-guide.git
git add index.html
git commit -m "Add URL reading guide page"
git push origin main
# Settings > Pages > branch main > Save
# Link: https://<username>.github.io/url-guide/
```

## Yêu cầu đã đáp ứng

- [x] Có tiêu đề `<h1>`
- [x] Có URL mẫu hiển thị
- [x] Dùng `<ol>` với đúng 5 bước
- [x] Mỗi bước giải thích cách nhận biết từng thành phần URL
