# Kết quả kiểm tra phông chữ N4

## 1. Network

Đã kiểm tra từng trang bằng DevTools → Network → Font, bật Disable cache rồi tải lại trang.

### Trang `index.html`
- Số tệp phông đã tải: 5 tệp.
- Tên tệp: 5 tệp `.woff2` (cần đối chiếu đầy đủ tên).

### Trang `dat-lich.html`
- Số tệp phông đã tải: 6 tệp.
- Tên tệp: 3 tệp Lexend và 3 tệp Literata.
## 2. Rendered Fonts

| Phần tử | Phông đo được |
|---|---|
| `h1` | Literata |
| Liên kết “Đặt lịch đo” | Lexend |
| Ô tiêu đề “Kiểu áo” (`th`) | Lexend |
| Nhãn “Họ tên” (`label`) | Lexend |
| Ô nhập “Họ tên” (`input`) | [ghi phông thực tế trong Rendered Fonts] |

## 3. Giải thích ô nhập “Họ tên”

Nhãn “Họ tên” là phần tử `label` nên kế thừa phông Lexend và được CSS đặt độ đậm 500. Ô nhập “Họ tên” là phần tử `input`; trình duyệt có thể hiển thị nó bằng phông giao diện mặc định riêng vì đề không yêu cầu đặt phông cho các ô nhập liệu.
