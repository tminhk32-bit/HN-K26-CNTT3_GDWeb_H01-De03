# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Đào Tuấn Minh
- **Lớp:** HN-K26-CNTT3
- **Link repository:** https://github.com/tminhk32-bit/HN-K26-CNTT3_GDWeb_H01-De03
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/TYlMMhV1jKul

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | @media (min-width: 768) | Mọi bề rộng: thiếu đơn vị px nên media query không hợp lệ, khối .hero không chuyển sang hàng ngang và .card không đổi hướng | @media (min-width: 768px) |
| 2 | img { ... height: 300px; } và .hero-img { width: 100%; } | Mọi bề rộng: ép chiều cao cố định 300px làm méo/bóp hoặc cắt mất tỉ lệ ảnh | Bỏ height: 300px, dùng max-width: 100%; height: auto; cho ảnh co giãn đúng tỉ lệ |
| 3 | @media (min-width: 1024px) { .card { flex-basis: 50%; } } | Từ 1024px trở lên: đặt flex-basis: 50% trực tiếp lên .card mà không trừ gap, dễ gây tràn hàng hoặc lệch cột | Dùng flex: 0 0 calc((100% - gap) / 2) trên .card-list > .card và đảm bảo .card-list có display: flex; flex-wrap: wrap; |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 360 | không |
| 768px | 2 | 358 | không |
| 1280px | 3 | 377.33 | không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
