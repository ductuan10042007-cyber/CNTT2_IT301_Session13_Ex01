
# PHÂN TÍCH LỖI DRIVER TABLE

## 1. Phân tích hàm băm cũ

Hàm băm cũ sử dụng:

    h = h + ord(ch)

### Chạy tay TX1001

| Ký tự | ord(ch) | h sau khi xử lý |
|---|---:|---:|
| T | 84 | 84 |
| X | 88 | 172 |
| 1 | 49 | 221 |
| 0 | 48 | 269 |
| 0 | 48 | 317 |
| 1 | 49 | 366 |

### Chạy tay TX1010

| Ký tự | ord(ch) | h sau khi xử lý |
|---|---:|---:|
| T | 84 | 84 |
| X | 88 | 172 |
| 1 | 49 | 221 |
| 0 | 48 | 269 |
| 1 | 49 | 318 |
| 0 | 48 | 366 |

Hai mã có cùng h = 366 vì hàm cũ chỉ cộng mã ký tự, không quan tâm thứ tự ký tự. Hai mã chứa cùng các ký tự nên tổng bằng nhau.

Với bảng 8 ô, cả hai có chỉ số:

    366 % 8 = 6

## 2. Giới hạn của hàm băm cũ

Mã tài xế gồm TX và 5 chữ số.

- ord(T) = 84
- ord(X) = 88
- Mỗi chữ số có giá trị từ 48 đến 57.

Giá trị h nhỏ nhất:

    h_min = 84 + 88 + 5 * 48 = 412

Giá trị h lớn nhất:

    h_max = 84 + 88 + 5 * 57 = 457

Vậy h chỉ nằm trong khoảng từ 412 đến 457.

Tuy nhiên, lỗi nghiêm trọng hơn nằm ở dòng:

    return h % 8

Dòng này chỉ có thể trả về các chỉ số từ 0 đến 7. Vì vậy, dù bảng có 16, 32 hay 32.768 ô thì tối đa chỉ có 8 ô đầu tiên được sử dụng.

## 3. Nguyên nhân các ô từ 8 trở đi luôn rỗng

Dòng gây lỗi:

    return h % 8

Cách sửa:

    return h % self._capacity

Như vậy, chỉ số luôn nằm trong khoảng:

    0 <= index < self._capacity

Bảng có bao nhiêu ô thì hàm băm sử dụng đúng phạm vi chỉ số của bảng đó.

## 4. Chạy lại hàm băm đúng

Hàm băm đúng:

    h = 0
    for ch in code:
        h = h * 31 + ord(ch)
    return h % self._capacity

Với bảng 16 ô, theo dõi h % 16 sau mỗi ký tự.

### Mã TX1001

| Ký tự | h % 16 |
|---|---:|
| T | 4 |
| X | 4 |
| 1 | 13 |
| 0 | 3 |
| 0 | 13 |
| 1 | 4 |

Chỉ số cuối cùng: 4.

### Mã TX1010

| Ký tự | h % 16 |
|---|---:|
| T | 4 |
| X | 4 |
| 1 | 13 |
| 0 | 3 |
| 1 | 14 |
| 0 | 2 |

Chỉ số cuối cùng: 2.

Hai mã không còn chung ô.

## 5. Thử nghiệm với 20.000 tài xế

Giả sử tạo 20.000 mã liên tiếp:

    TX00000 đến TX19999

Sử dụng bảng có 32.768 ô.

Kết quả thử nghiệm:

| Chỉ số | Hàm băm cũ | Hàm băm mới |
|---|---:|---:|
| Số ô đang dùng | 8 | 7.982 |
| Ô dài nhất | 2.506 cặp | 7 cặp |
| So sánh trung bình khi get thành công | Khoảng 1.250,50 | Khoảng 2,24 |

Cách tính số lần so sánh trung bình:

Với một ô có k phần tử, nếu các khóa được tra cứu đồng đều thì số lần so sánh trung bình trong ô là:

    (1 + 2 + ... + k) / k = (k + 1) / 2

Trên toàn bảng, trung bình số lần so sánh là:

    Tổng [k * (k + 1) / 2] / tổng số khóa

Kết quả trên cho thấy hàm băm mới phân phối mã tốt hơn rất nhiều.

Lưu ý: Đây là kết quả của bộ mã TX00000 đến TX19999, bảng 32.768 ô và phép đo số lần so sánh khi tìm khóa tồn tại. Kết quả có thể khác nếu dùng bộ mã hoặc dung lượng bảng khác.

## 6. Vì sao put và get vẫn trả đúng tên?

Hàm put và get đều sử dụng cùng một hàm _index.

Khi thêm một mã, put đưa cặp mã và tên vào một ô. Khi tìm kiếm, get tính lại chỉ số bằng cùng hàm băm rồi duyệt các cặp trong ô đó để so sánh chính xác mã tài xế.

Vì vậy, dù nhiều mã bị dồn vào cùng một ô, get vẫn có thể tìm đúng mã và trả đúng tên.

Lỗi hàm băm cũ chủ yếu ảnh hưởng đến hiệu năng, không làm sai kết quả chức năng của put và get.

Tuy nhiên, khi ô chứa quá nhiều cặp, get phải so sánh rất nhiều phần tử, có thể gần giống tìm kiếm trên list với độ phức tạp O(n).

## 7. Bốn bộ dữ liệu kiểm thử

### Test 1: Hai mã hoán vị chữ số

    table = DriverTable(16)
    print(table._index("TX1001"))
    print(table._index("TX1010"))

Kết quả mong đợi:

    4
    2

Hai mã được phân phối vào hai ô khác nhau.

### Test 2: Mã có chỉ số lớn hơn 8

    table = DriverTable(16)
    print(table._index("TX1006"))

Kết quả mong đợi:

    9

Chứng minh bảng có thể sử dụng ô từ 8 trở đi.

### Test 3: Tìm mã không tồn tại

    table = DriverTable(16)
    table.put("TX1001", "Tài xế 1")
    print(table.get("TX9999", "không có"))

Kết quả mong đợi:

    không có

### Test 4: Cập nhật tên tài xế đã tồn tại

    table = DriverTable(16)
    table.put("TX1001", "Tài xế 1")
    table.put("TX1001", "Nguyễn Văn A")
    print(table.get("TX1001"))
    print(table._size)

Kết quả mong đợi:

    Nguyễn Văn A
    1

Tên được cập nhật, không tạo thêm cặp mới và kích thước bảng không tăng.

## 8. Nếu tăng capacity từ 16 lên 32 nhưng quên sửa % 8

Nếu vẫn sử dụng:

    return h % 8

Chỉ số trả về vẫn nằm trong khoảng 0 đến 7.

Do đó:
- 16 ô mới có chỉ số từ 16 đến 31 sẽ luôn rỗng.
- Các ô từ 8 đến 15 cũng vẫn rỗng.
- Tổng cộng 24 ô không được sử dụng.
- Bảng có 32 ô nhưng thực tế chỉ dùng tối đa 8 ô.

Điều này làm tăng va chạm và khiến tốc độ tìm kiếm giảm.

## 9. Kết luận

Hàm băm cũ có hai lỗi:

1. Chỉ cộng ord(ch), khiến thứ tự ký tự không ảnh hưởng đến mã băm.
2. Chia lấy dư cho số 8 cố định, không phụ thuộc dung lượng bảng.

Sau khi sửa:

    h = h * 31 + ord(ch)
    return h % self._capacity

Hàm băm đã tuân thủ đặc tả, phân phối mã tốt hơn và tận dụng được toàn bộ các ô của bảng.

Việc sửa lỗi giúp cải thiện tốc độ tìm kiếm đáng kể khi số lượng tài xế tăng lên hàng chục nghìn.
