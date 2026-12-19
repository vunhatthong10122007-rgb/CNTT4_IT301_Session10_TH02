# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 xem hàng chờ | lựa chọn 1 kiểu chuỗi | danh sách thứ tự mã, sđt và Đang chờ: n cuộc gọi | hàng rỗng in Không có cuộc gọi đang chờ |
| 2 có cuộc gọi đến | lựa chọn 2 và sđt kiểu chuỗi | Đã xếp mã sđt, vị trí n | sai định dạng in Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; trùng số đang chờ in Lỗi: Số sđt đang trong hàng chờ; số đã nghe xong gọi lại bình thường và cấp mã mới không dùng lại mã cũ |
| 3 nhận cuộc gọi | lựa chọn 3 kiểu chuỗi | Đang nghe mã sđt | hàng rỗng in Lỗi: Không có cuộc gọi đang chờ; nhận phần tử cuối thì đưa cả head và tail về None |
| 4 xem cuộc gọi tiếp theo | lựa chọn 4 kiểu chuỗi | Tiếp theo: mã sđt, xem nhiều lần vẫn giữ nguyên thứ tự và số lượng | hàng rỗng in Không có cuộc gọi đang chờ |
| 5 thoát | lựa chọn 5 kiểu chuỗi | Tổng đài kết thúc ca trực. Tạm biệt! rồi dừng | nhập ngoài 1 đến 5 in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình

- bước 1 gọi make_queue tạo hàng chờ ban đầu có 3 cuộc gọi CG001, CG002, CG003
- bước 2 lặp vô hạn in menu bằng show_menu và đọc lựa chọn của người dùng
- bước 3 nếu chọn 1 thì gọi waiting để lấy danh sách đang chờ; nếu rỗng thì báo Không có cuộc gọi đang chờ, ngược lại in từng cuộc gọi theo thứ tự và in tổng số đang chờ từ queue.size
- bước 4 nếu chọn 2 thì đọc chuỗi số điện thoại và gọi incoming trong try except; hợp lệ thì in Đã xếp kèm mã, sđt và vị trí queue.size; gặp ValueError thì in Lỗi kèm thông báo lỗi
- bước 5 nếu chọn 3 thì gọi answer trong try except; hợp lệ thì in Đang nghe kèm mã và sđt; gặp ValueError khi hàng rỗng thì in Lỗi kèm thông báo lỗi
- bước 6 nếu chọn 4 thì gọi queue.peek trong try except; hợp lệ thì in Tiếp theo kèm mã và sđt mà không lấy ra; gặp IndexError khi hàng rỗng thì in Không có cuộc gọi đang chờ
- bước 7 nếu chọn 5 thì in thông báo kết thúc ca trực và thoát vòng lặp
- bước 8 nếu nhập giá trị khác 1 đến 5 thì báo lựa chọn không hợp lệ và tiếp tục vòng lặp; chương trình không bị dừng bởi bất kỳ lỗi nhập liệu nào

## 3. Sơ đồ head, tail

trạng thái ban đầu có 3 cuộc gọi trong hàng chờ:

```text
head -> CG001 -> CG002 -> CG003 -> None
                            ^
                           tail
```

nhận cuộc gọi CG001 bằng dequeue, head tiến sang CG002:

```text
head -> CG002 -> CG003 -> None
                   ^
                  tail
```

nhận cuộc gọi CG002 bằng dequeue, head và tail cùng trỏ CG003:

```text
head -> CG003 -> None
          ^
         tail
```

nhận cuộc gọi cuối cùng CG003 bằng dequeue, head thành None nên phải gán tail về None:

```text
head = None
tail = None
```

có cuộc gọi mới CG004 bằng enqueue khi hàng rỗng, cả head và tail cùng trỏ tới nút mới:

```text
head -> CG004 -> None
          ^
         tail
```

## 4. Big-O và so với list

- lý do cần cả head và tail: hàng đợi thêm ở cuối và lấy ở đầu; nếu chỉ có head thì mỗi lần thêm vào cuối phải duyệt hết hàng mất O n, nhờ có tail trỏ sẵn nút cuối nên thao tác ở hai đầu đều làm trực tiếp không cần duyệt
- Big-O các phương thức của LinkedQueue:
  - enqueue: O 1 do tạo nút mới và gắn ngay sau tail
  - dequeue: O 1 do lấy trực tiếp nút ở head và cập nhật head sang nút tiếp theo
  - peek: O 1 do đọc thẳng giá trị tại head
  - is_empty: O 1 do kiểm tra _size bằng 0
  - size: O 1 do trả về biến _size đang lưu sẵn
- vì sao list.pop 0 không phù hợp khi hàng chờ dài: list Python lưu phần tử liên tiếp trên vùng nhớ mảng động nên khi xóa phần tử ở chỉ số 0 phải dịch chuyển toàn bộ n - 1 phần tử còn lại sang trái mất O n; lúc cao điểm hàng chờ dài sẽ làm thao tác nhận cuộc gọi chậm dần theo số lượng đang chờ, trong khi LinkedQueue luôn giữ ổn định ở mức O 1
