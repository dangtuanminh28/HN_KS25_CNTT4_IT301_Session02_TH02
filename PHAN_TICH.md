# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Danh sách books(mã, tên, tồn, giá) | In ra dòng có số thứ tự rồi dòng "Tổng: <a> đầu sách, <b> cuốn, trị giá <c>"| Khi kho trống thông báo "Kho sách đang trống" |
| 2 | mã(str) <br> Nếu mã đã có: số lượng(int) <br> Nếu mã mới: ten(str), giá(int), số lượng(int)| Mã đã có: Đã cộng thêm sách. Tồn mới: <n> <br> Mã mới: Đã thêm sách mới <MÃ>. Kho có <n> đầu sách. | Bẫy 1: nhập sai số nguyên dương và thông báo "Lỗi: Số lượng phải là số nguyên dương" hoặc "Giá bán phải là số nguyên dương" <br> Bẫy 3: Nhập sách thiếu thông tin|
| 3 |mã (str), số lượng (int)| "Đã bán. <tên> còn <n> cuốn"| Bẫy 2: Nếu mã không có: "Lỗi: Mã sách <MÃ> không có trong kho" <br> Nếu bán quá tồn:"Lỗi: Không đủ sách: còn <n> cuốn" |
| 4 | Không có | In ra top 3 sách tồn nhiều nhất, nhiều trước; tồn bằng nhau thì giữ thứ tự trong kho. Thứ tự của kho không được thay đổi sau khi xem top.| Khi kho trống thông báo "Kho sách đang trống"|
| Menu | Nhập lựa chọn (str)| Không có| Bẫy 4: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5"|

## 2. Luồng chương trình

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 | O(n) | Duyệt một lượt để in và cộng dồn tổng|
| 2 | O(n) | find_book tìm tuần tự tối đa n đầu sách; cộng dồn hay thêm vào cuối là O(1)|
| 3 | O(n) | find_book tìm tuần tự; trừ tồn là O(1)|
| 4 | O(n) | 3 lượt quét, mỗi lượt n đầu sách|