# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không nhập thêm | Từng dòng `<STT>. <Mã CGxxx> \| <Số ĐT>` và dòng cuối `Đang chờ: <n> cuộc gọi` | Hàng rỗng: `Đang chờ: 0 cuộc gọi` |
| 2. Có cuộc gọi đến | `phone_input` (`str` gồm 10 chữ số, bắt đầu bằng `0`) | Sinh mã mới `CGxxx` (không dùng lại mã cũ), xếp cuối hàng, in `Đã xếp <CGxxx> (<SĐT>), vị trí <n>.` (số đã nghe xong gọi lại vẫn hợp lệ) | - Sai định dạng (thiếu/thừa số, không bắt đầu `0`, có chữ, rỗng): `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`<br>- Số đang chờ gọi lại: `Lỗi: Số <SĐT> đang trong hàng chờ` |
| 3. Nhận cuộc gọi | Không nhập thêm | Lấy cuộc gọi ở `head`, in `Đang nghe <CGxxx> (<SĐT>).` (lấy cuộc gọi cuối cùng đưa cả `head`, `tail` về `None`) | Hàng trống: `Lỗi: Không có cuộc gọi đang chờ` |
| 4. Xem cuộc gọi tiếp theo | Không nhập thêm | `Tiếp theo: <CGxxx> (<SĐT>)` (dùng `peek`, không lấy khỏi hàng, xem nhiều lần không đổi `_size`) | Hàng trống: `Không có cuộc gọi đang chờ.` |
| Menu chính (1–5) | `choice` (`str`) | Chạy chức năng 1–4; chọn `5` in `Tổng đài kết thúc ca trực. Tạm biệt!` và thoát | Nhập ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```plaintext
BƯỚC 1: Khởi tạo hàng đợi mẫu queue = make_queue() (3 cuộc gọi CG001..CG003).
BƯỚC 2: Vòng lặp chính (while True):
    2.1. Hiển thị menu 1..5 và đọc choice.
    2.2. Xử lý theo choice:
        - "1": lấy danh sách qua waiting(queue), in từng cuộc gọi và dòng tổng queue.size().
        - "2": đọc số điện thoại -> gọi incoming(queue, phone_input) trong try/except ValueError.
        - "3": gọi answer(queue) trong try/except ValueError để lấy cuộc gọi đầu hàng.
        - "4": nếu queue.is_empty() in "Không có cuộc gọi đang chờ.", ngược lại gọi queue.peek().
        - "5": in lời chào kết thúc ca trực và break.
        - Khác: in thông báo lựa chọn không hợp lệ.
```

## 3. Sơ đồ head, tail

Xét quá trình nhận cuộc gọi đến khi hết sạch hàng rồi có cuộc gọi mới (giả sử hàng đang có 2 cuộc gọi `CG002`, `CG003`):

1. **Đang có 2 cuộc gọi (`_size = 2`):**
   ```plaintext
   head                      tail
    ↓                         ↓
   [CG002] ───────────────► [CG003] ──► None
   ```
2. **Nhận `CG002` (`dequeue()` lần 1, `_size = 1`):**
   ```plaintext
   head, tail
       ↓
    [CG003] ──► None
   ```
3. **Nhận nốt `CG003` (`dequeue()` lần 2 — hàng về rỗng, `_size = 0`):**
   - `self.head = self.head.next` trở thành `None`, do đó bắt buộc đặt **`self.tail = None`**:
   ```plaintext
   head = None
   tail = None
   ```
4. **Có cuộc gọi mới `CG005` đến (`enqueue(CG005)`, `_size = 1`):**
   - Vì `head` là `None`, cả `head` và `tail` cùng trỏ vào node mới `[CG005]`:
   ```plaintext
   head, tail
       ↓
    [CG005] ──► None
   ```

## 4. Big-O và so với list

- **Vì sao `LinkedQueue` cần cả `head` và `tail`?**
  - Hàng đợi FIFO yêu cầu thêm ở một đầu và lấy ra ở đầu đối diện. Trên danh sách liên kết đơn, các mũi tên `next` đi từ đầu (`head`) về cuối (`tail`): lấy ở `head` chỉ cần `head = head.next` ($O(1)$), còn thêm ở cuối nếu không giữ con trỏ `tail` thì mỗi lần `enqueue` phải duyệt hết cả hàng $n$ node mới tới cuối ($O(n)$). Giữ đồng thời `head`, `tail` và `_size` giúp mọi thao tác của `LinkedQueue` đều đạt $O(1)$.
- **Big-O của các phương thức `LinkedQueue`:**
  - `enqueue(value)`: **$O(1)$**
  - `dequeue()`: **$O(1)$**
  - `peek()`: **$O(1)$**
  - `is_empty()`: **$O(1)$**
  - `size()`: **$O(1)$**
  *(Riêng hàm nghiệp vụ `incoming` có bước quét kiểm tra trùng số điện thoại đang chờ nên tốn $O(n)$, còn `answer` tốn $O(1)$).*
- **Vì sao `list.pop(0)` không phù hợp khi hàng chờ dài?**
  - Trong `list` Python (mảng động liền kề), mỗi lần lấy cuộc gọi đầu hàng bằng `pop(0)` buộc toàn bộ $n - 1$ tham chiếu phía sau phải dồn sang trái 1 ô, tốn **$O(n)$** cho một cuộc gọi (và phục vụ $n$ cuộc gọi tốn $O(n^2)$). Vào giờ cao điểm hàng nghìn khách chờ, `pop(0)` làm tổng đài nhận cuộc gọi ngày càng chậm, trong khi `LinkedQueue.dequeue()` chỉ đổi con trỏ `head` trong **$O(1)$** không phụ thuộc độ dài hàng chờ.
