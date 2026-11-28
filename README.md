# LamLamiu

Trang web tĩnh đa phương tiện (**Loves**) kết hợp hiệu ứng không gian thiên hà 3D, hình ảnh kỷ niệm (`IMG_4050.jpeg`) và âm thanh nền (`e.mp3`), hoạt động trực tiếp trên trình duyệt mà không cần cài đặt thư viện hay bước build.

- **Trang trực tuyến:** [https://hnguynbeeit.github.io/LamLamiu/](https://hnguynbeeit.github.io/LamLamiu/)

## Tính năng nổi bật

- **Hiệu ứng không gian 3D tương tác:** Kết hợp Canvas thiên hà (`#galaxy`) và khung xoay 3D CSS (`perspective`, `transform-style: preserve-3d`) phản hồi thao tác người dùng.
- **Tích hợp âm thanh & hình ảnh:** Phát nhạc nền (`e.mp3`) kết hợp trình diễn hình ảnh kỷ niệm (`IMG_4050.jpeg`).
- **Tối ưu triển khai GitHub Pages:** Hoạt động tức thì chỉ bằng trình duyệt web, không cần backend.

## Công nghệ sử dụng (Tech Stack)

- **Frontend:** HTML5, CSS3 (3D Transforms & Perspective), Vanilla JavaScript, HTML5 Canvas
- **Đa phương tiện:** HTML5 Audio (`e.mp3`), hình ảnh (`IMG_4050.jpeg`)
- **Triển khai:** GitHub Pages

## Cấu trúc tệp

- `index.html`: Trang hiển thị chính, hiệu ứng thiên hà và kịch bản tương tác.
- `IMG_4050.jpeg`: Hình ảnh hiển thị.
- `e.mp3`: Âm thanh nền.

## Hướng dẫn cài đặt & khởi chạy

```bash
# Clone repository
git clone https://github.com/HnguynbeeIT/LamLamiu.git
cd LamLamiu

# Chạy máy chủ cục bộ (hoặc mở trực tiếp index.html trong trình duyệt)
python3 -m http.server 8080
```

---
## Hệ Sinh Thái HNG, Tác Giả & Bản Quyền (HNG Ecosystem & License)

**LamLamiu** — Powered by HNT & HNM là sản phẩm thuộc hệ sinh thái [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/):

- **Tập đoàn chủ quản:** [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/)
- **Công nghệ & Hạ tầng (HNT):** [Hyper Next Technologies](https://hng-hypernextgenerationgroup.vercel.app/) — Kiến trúc hệ thống, phát triển phần mềm & giải pháp công nghệ
- **Âm nhạc & Nội dung (HNM):** [Hyper Next Media](https://hng-hypernextgenerationgroup.vercel.app/) — Sản xuất âm nhạc, truyền thông & nội dung số đa nền tảng
- **Tác giả:** Nguyễn Ngọc Hà Nguyên — `@_hnguynbee.hng_` ([HnguynbeeIT](https://github.com/HnguynbeeIT)) • [Portfolio](https://hanguynbeeit-portfolio.vercel.app/)
- **Hỗ trợ & Liên hệ kỹ thuật:** `hnguynbee.hng@gmail.com` • `hnbeestudio@gmail.com`
- **Giấy phép:** Phát hành dưới giấy phép MIT License © 2026 Nguyễn Ngọc Hà Nguyên — [HNG (Hyper Next Generation Group)](https://hng-hypernextgenerationgroup.vercel.app/).
