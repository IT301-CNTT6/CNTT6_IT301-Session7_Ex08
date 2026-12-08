# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau play_first(), current trỏ tới ZM001.
- Sau next_song(), current trỏ tới ZM002.
- Khi gọi prev_song(), code hiện tại sử dụng
  self.current.next nên current chuyển tới ZM003
  thay vì quay về ZM001.

Nguyên nhân là sử dụng sai chiều liên kết.

## 2. Dòng lệnh cần sửa trong prev_song

Dòng lệnh sai:

```python
self.current = self.current.next
```

Sửa thành:

```python
self.current = self.current.prev
```

Liên kết next dùng để tiến tới bài sau.
Liên kết prev dùng để lùi về bài trước.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Lúc này current đang trỏ tới ZM003.

Vì ZM003 là bài cuối nên current.next là None.

Sau lệnh:

```python
self.current = self.current.next
```

current trở thành None.

Dòng return truy cập self.current.value,
trong khi None không có thuộc tính value,
nên chương trình báo AttributeError.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Sau lỗi, trình phát không còn biết bài nào đang
được phát vì current đã trở thành None.

Cần kiểm tra biên trước khi thay đổi current.

Nếu không thể tiến hoặc lùi thì trả về thông báo
và giữ nguyên current.

Nếu kiểm tra sau khi gán, current đã mất liên kết
đến bài đang phát.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Điều kiện đang ở bài cuối:

```python
self.current is not None and self.current.next is None
```

Điều kiện đang ở bài đầu:

```python
self.current is not None and self.current.prev is None
```

Không cần sử dụng head hoặc tail.

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Khi trình phát mới mở, current có giá trị None.

Phương thức next_song() báo lỗi tại dòng:

```python
self.current = self.current.next
```

Lỗi:

AttributeError: 'NoneType' object has no attribute 'next'

Cần kiểm tra trước khi truy cập current.next:

```python
if self.current is None:
    return "Chưa phát bài nào."
```

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách rỗng, head có giá trị None.

Lệnh self.current = self.head làm current bằng None.

Sau đó truy cập self.current.value gây AttributeError.

Cần kiểm tra head trước khi phát:

```python
if self.head is None:
    return "Danh sách phát đang trống."
```

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Danh sách liên kết đôi:

- play_first(): O(1).
- next_song(): O(1).
- prev_song(): O(1).
- Bộ nhớ phụ mỗi thao tác: O(1).

Mỗi thao tác chỉ thực hiện một số bước cố định,
không cần vòng lặp tìm kiếm.

Dù danh sách có 3 bài hay 3.000 bài thì độ phức tạp
vẫn là O(1).

Nếu sử dụng danh sách liên kết đơn, mỗi node
chỉ có next mà không có prev.

Muốn tìm bài trước phải duyệt từ head để tìm
node đứng trước current.

Do đó, nút "Bài trước" có độ phức tạp O(n)
trong trường hợp xấu nhất.

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |