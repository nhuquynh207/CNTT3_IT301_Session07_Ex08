# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?
Sau play_first() và next_song(), current đang ở ZM002.prev_song() hiện tại dời theo liên kết next, tới ZM003.
## 2. Dòng lệnh cần sửa trong prev_song
Sửa self.current = self.current.next thành self.current = self.current.prev.
## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?
current thành None vì ZM003.next là None.
Dòng return "Đang phát: " + self.current.value truy cập .value trên None nên gây AttributeError.
## 4. Vì sao phải kiểm tra biên trước khi dời current?
Vì nếu không kiểm tra biên trước thì khi chạm đầu hoặc cuối danh sách, lệnh gán sẽ làm current thành None và trình phát mất dấu bài đang phát. Phải kiểm tra trước để giữ nguyên current và trả về thông báo biên.
## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current
Đang ở bài cuối: self.current.next is None
Đang ở bài đầu: self.current.prev is None
## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?
current là None.
next_song() báo AttributeError ở dòng self.current = self.current.next.
## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?
Hiện tại gán self.current = self.head (None) rồi gọi .value gây AttributeError.
Cần kiểm tra if self.head is None: thì trả về "Danh sách phát đang trống."
## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?
Danh sách liên kết đôi: tốn 1 bước mỗi lần bấm nút dù danh sách có 3 bài hay 3.000 bài.
Danh sách liên kết đơn: nút "Bài trước" tốn tối đa n - 1 bước vì phải duyệt từ đầu danh sách để tìm node đứng trước current.
## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None |ZM001 |Đang phát: ZM001 |
| next_song() | ZM001 |ZM002 |Đang phát: ZM002 |
| prev_song() | ZM002 |ZM001 |Đang phát: ZM001 |
| prev_song() | ZM001 |ZM001 |Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 |ZM003 |Đã ở bài cuối, không thể chuyển tiếp. |
