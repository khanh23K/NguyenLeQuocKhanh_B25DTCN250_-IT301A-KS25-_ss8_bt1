# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1| ZM002|
| 2 | ZM002| 2| ZM003|
| 3 | ZM003| 3| ZM004|

Vòng lặp dừng khi current ở node nào? Node đó đã được đếm chưa?
vòng lặp dừng lại ZM004.
Node ZM004 chưa được đếm nên kết quả chỉ là 3 thay vì 4.
## 2. Điều kiện đúng của vòng while trong count
là while current is not none
## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?
current cũng bằng None. Code cũ gọi current.next nên gây lỗi AttributeError.
sau khi sửa thành while current is not None, vòng lặp không chạy lần nào và trả về 0. Không còn lỗi.
## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?
trong find biến bị rời là self.head
## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?
Các node ZM001, ZM002 chưa chắc đã bị xóa khỏi bộ nhớ, nhưng chúng không còn đường truy cập từ head của danh sách.
Đây là lỗi làm mất liên kết của danh sách phát.
## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?
vì code cũ trả về position sau khi duyệt hết danh sách mà không tìm thấy mã bài.
khi không tìm thấy giá trị trả về là none
## 7. Vòng lặp của find viết lại với biến current

## 8. Big-O thời gian của count và find, kèm lý do
count() O(n) 
find() O(n) 