# PHIẾU BÀI TẬP 04 — ĐÁP ÁN

## PHẦN A — KIỂM TRA ĐỌC HIỂU

### Câu A1 — 5 Loại Positioning

| Position | Vẫn chiếm chỗ trong flow? | Tham chiếu vị trí | Cuộn theo trang? | Use case |
|----------|---------------------------|-------------------|------------------|----------|
| `static` | Có | Vị trí tự nhiên trong flow | Có | Mặc định cho hầu hết phần tử |
| `relative` | Có | Vị trí ban đầu trong flow, sau đó dịch chuyển | Có | Dịch chuyển phần tử so với vị trí hiện tại |
| `absolute` | Không | `nearest positioned ancestor` hoặc `body` nếu không có | Không | Đặt phần tử vào góc phần tử cha hoặc canvas |
| `fixed` | Không | Viewport | Không | Nút cố định, header cố định |
| `sticky` | Có (trong vùng cha) | Mốc cuộn + vị trí ban đầu trong flow | Có | Thanh điều hướng dính khi scroll |

**Khi nào `absolute` tham chiếu `body`?**
Khi phần tử cha không có `position` khác `static`, `absolute` sẽ tham chiếu đến tài liệu hoặc `body`. Khi nào tham chiếu parent? Khi phần tử cha gần nhất có `position` là `relative`, `absolute`, `fixed` hoặc `sticky`; đó là `nearest positioned ancestor`.

### Câu A2 — Flexbox vs Grid

- Trường hợp 1: 4 items trong container flex, mỗi item `flex:1`, tức mỗi item chia đều, bố cục 4 cột ngang đều nhau.
- Trường hợp 2: 6 items với `flex-wrap: wrap`, mỗi item rộng 45% và margin 2.5%, nên mỗi hàng chứa 2 item; tổng 3 hàng.
- Trường hợp 3: 3 items trong flex container `justify-content: space-between; align-items: center;` → 3 item nằm trên 1 hàng, phân bố đều khoảng trống ngang, căn giữa theo chiều dọc.
- Trường hợp 4: grid 3 cột `200px 1fr 200px`, 3 items → item 1 vào cột 1, item 2 cột 2, item 3 cột 3; mỗi item 1 cột.
- Trường hợp 5: grid 3 cột `repeat(3,1fr)`, 7 items → 3 hàng: hàng 1 có item 1-3, hàng 2 có item 4-6, hàng 3 có item 7 ở vị trí cột đầu, 2 cột còn lại trống.

## PHẦN B — THỰC HÀNH CODE

- `positioning.html` + `positioning.css`: Fixed header, sticky sidebar, badge HOT absolute, button fixed top.
- `flexbox_layout.html` + `flexbox.css`: Navbar flex, 8 product cards flex-wrap, card column layout, button đáy.
- `grid_layout.html` + `grid.css`: Layout trang chủ dùng CSS Grid, header/hero/sidebar/main/ads/footer, 6 product cards.

> Chụp screenshot: do môi trường không tự chụp được, bạn mở các file và chụp:
> - `positioning.html` (header fixed + sidebar sticky + badge)
> - `flexbox_layout.html` (navbar + cards)
> - `grid_layout.html` (grid layout)

## PHẦN C — SUY LUẬN

### Câu C1 — Flexbox vs Grid

1. Navigation bar ngang: **Flexbox** — phù hợp khi bố cục 1 chiều ngang, cần căn giữa item.
2. Lưới ảnh Instagram: **Grid** — khi cần lưới đều nhau và số item thay đổi, Grid dễ quản lý hàng cột.
3. Layout blog: main content + sidebar: **Kết hợp** — Grid hoặc Flexbox đều được, nhưng Grid tốt hơn cho layout 2 cột, Flexbox có thể dùng trong nội dung.
4. Footer 4 cột: **Grid** — nhiều cột đồng nhất cùng hàng, Grid dễ định nghĩa cột và responsive.
5. Card sản phẩm: **Flexbox** — card dạng column, `margin-top: auto` giúp nút dính đáy.

### Câu C2 — Debug Flexbox

**Lỗi 1:** Card không đều chiều cao vì card không cùng flex column và không có `display: flex; flex-direction: column;` nên nội dung phân bổ khác nhau. Sửa:
```css
.card { width: 30%; margin: 1.5%; display: flex; flex-direction: column; }
.card .btn { margin-top: auto; }
```

**Lỗi 2:** Item chưa căn giữa vì thiếu `justify-content` và `align-items` trên container flex. Sửa:
```css
.hero { height: 100vh; display: flex; justify-content: center; align-items: center; }
```

**Lỗi 3:** Sidebar bị co lại khi content quá dài do không có `min-width` hoặc `flex-shrink: 0`. Sửa:
```css
.sidebar { width: 250px; flex-shrink: 0; }
.content { flex: 1; }
```

> Ghi chú: bạn có thể thêm screenshot trước/sau nếu cần nộp.
