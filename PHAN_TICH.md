# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem toàn bộ | Lựa chọn 1 (str) | Chuỗi các mã nối bằng ->, kết thúc None; Tổng: n khách | Rỗng: None, Tổng: 0 khách |
| Xem trang | Vị trí k (str) | Tối đa 3 dòng vị trí. mã khách | Lỗi: Vị trí phải là số nguyên; Lỗi: Vị trí phải từ 1 đến n; trang cuối có thể ít hơn 3 khách |
| Đặt cọc | Mã khách (str) | Đã nhận cọc của KH106, vị trí 6. | Lỗi: Mã khách phải có dạng KH và 3 chữ số; Lỗi: Khách KH102 đã có trong danh sách |
| Chèn ưu tiên | Mã khách, vị trí (str) | Đã chèn KH200 vào vị trí 1. | Kiểm tra mã trước vị trí; lỗi mã như đặt cọc; Lỗi: Vị trí phải là số nguyên; Lỗi: Vị trí phải từ 1 đến n+1 (in giá trị thực) |
| Hủy suất | Vị trí (str) | Đã hủy suất của KH201 (vị trí 8). | Lỗi: Danh sách đặt cọc đang trống; Lỗi: Vị trí phải là số nguyên; Lỗi: Vị trí phải từ 1 đến n |
| Thoát | 5 (str) | Đã lưu danh sách đặt cọc. Tạm biệt! | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Menu phụ sai: Lựa chọn không hợp lệ. Mã khách được strip và upper trước khi kiểm tra. Các giới hạn n được tính theo danh sách hiện tại.

## 2. Luồng chương trình

1. Khởi tạo KH101 đến KH105 bằng make_list().
2. In menu, đọc lựa chọn.
3. Xem: chọn toàn bộ hoặc trang; trang kiểm tra vị trí, duyệt tới node bắt đầu và lấy tối đa 3 node.
4. Đặt cọc: chuẩn hóa mã, kiểm tra dạng và trùng, thêm sau tail, trả mã và vị trí.
5. Chèn: kiểm tra mã trước, kiểm tra vị trí 1..n+1, đổi sang chỉ số k-1 rồi chèn.
6. Hủy: kiểm tra rỗng, kiểm tra vị trí 1..n, xóa node tại chỉ số k-1.
7. Nếu ValueError, in Lỗi: kèm thông báo rồi quay lại menu. Chọn 5 thì kết thúc.

## 3. Sơ đồ con trỏ khi chèn, hủy

### Chèn đầu (k = 1)
```
Trước: head -> A -> B -> None (tail = B)
Sau:   head -> X -> A -> B -> None (tail = B)
```
X.next = head cũ; head = X. Nếu rỗng thì head = tail = X.

### Chèn giữa
```
Trước: head -> A -> B -> C -> None
Sau:   head -> A -> X -> B -> C -> None
```
Giữ node trước vị trí chèn (A). Gán X.next = A.next trước, sau đó A.next = X. Head và tail không đổi.

### Chèn cuối (k = n+1)
```
Trước: head -> A -> B -> None (tail = B)
Sau:   head -> A -> B -> X -> None (tail = X)
```
B.next = X; X.next = None; tail = X.

### Hủy cuối (k = n)
```
Trước: head -> A -> B -> C -> None (tail = C)
Sau:   head -> A -> B -> None (tail = B)
```
Giữ node trước C là B; B.next = None; tail = B. Nếu chỉ có một node, đặt head = tail = None.

### Hủy đầu và giữa
Hủy đầu: head = head.next; nếu head là None thì tail = None. Hủy giữa: previous.next = node.next, head và tail không đổi.

## 4. Số node đi qua và Big-O

Với n là số node, k là vị trí tính từ 1. Số bước dưới đây tính trên thao tác hợp lệ, không tính tạo node hoặc gán con trỏ là bước duyệt.

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| count | n node | O(n) |
| add_last | Không duyệt, dùng tail | O(1) |
| get | k node, k-1 lần đi theo next | O(k), xấu nhất O(n) |
| insert_at | Đầu: không duyệt; còn lại k-1 node để tìm node trước | O(1) ở đầu; O(n) xấu nhất |
| remove_at | Đầu: truy cập 1 node; còn lại k-1 node để tìm node trước và truy cập node cần xóa | O(1) ở đầu; O(n) xấu nhất |
| page | n node để count, sau đó k-1 bước tới vị trí bắt đầu và đọc tối đa 3 node | O(n) |

Chèn cuối bằng insert_at vẫn duyệt tới node trước vị trí chèn; add_last dùng tail nên O(1). Các hàm nghiệp vụ đặt cọc/chèn/hủy còn có bước kiểm tra mã hoặc đếm node nên xấu nhất O(n). Bộ nhớ phụ của các thao tác con trỏ là O(1); page trả tối đa 3 phần tử.

## 5. So với list Python

- List Python chèn đầu bằng insert(0, value) phải dịch n phần tử sang phải: O(n).
- Danh sách liên kết đơn chèn đầu chỉ tạo node, nối next và cập nhật head (tail nếu rỗng): O(1).
- List Python truy cập chỉ số O(1), danh sách liên kết phải duyệt từ head nên xấu nhất O(n).
- Hủy cuối danh sách liên kết đơn phải tìm node trước tail nên O(n); list Python pop() cuối thường O(1).
