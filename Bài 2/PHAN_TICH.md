# Phân tích lỗi: báo cáo khách hàng chi tiêu cao

## 1. Mức trung bình tính bằng / và bằng //; hai lỗi làm KH03 bị chọn
Mức trung bình cần được tính bằng / để giữ phần lẻ và khi chọn tệp khách hàng cần dùng > để chọn được khách có mức chi trả lớn hơn trung bình

## 2. Số lần cộng của mã hiện tại
Vòng lặp bên ngoài chạy n lần, vòng lặp bên trong chạy n lần nên ta có:

f(n) = n * n = n² ; Big-O:O(n²)

## 3. Hai vòng lặp nối tiếp

| Vòng |                                 Việc làm                                                   | Số lần cộng 
|------|--------------------------------------------------------------------------------------------|-------------
|   1  | Duyệt danh sách khách hàng để tính tổng chi tiêu của toàn bộ khách hàng                    |      n      
|   2  | Duyệt danh sách khách hàng, so sánh mức chi tiêu trung bình để tìm khách hàng đủ điều kiện |      0

Big-O sau khi sửa: O(n)

## 4. Gian hàng chưa có khách
Cần kiểm tra danh sách trước khi tính trung bình, nếu chưa có khách trả về [], 0

## 5. Tỉ lệ tăng khi n tăng 10 lần

|        |    100 khách    |     1.000 khách    |   Tăng  |
|--------|-----------------|--------------------|---------|
| Mã cũ  | 10.000 lần cộng | 1.000.000 lần cộng | 100 lần |
| Mã mới |   100 lần cộng  |   1.000 lần cộng   | 10 lần  |

## 6. Ước lượng với 200.000 khách
Mã cũ: với n = 200.000 khách thì độ phức tạp = 200.000 * 200.000 = 40 tỷ lần cộng
Mã mới: với n = 200.000 khách thì độ phức tạp = 200.000 lần cộng

## 7. Tri ân khách chi lớn hơn 1,5 lần mức trung bình
Hàm cần sửa đổi dòng
if c["spent"] > average:
thành
if c["spent"] > 1.5 * average:
Số cần cộng và Big-O không thay đổi