# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

  -Dòng lệnh `prices.sort(reverse=True)` trong hàm `top_prices()` làm đổi thứ tự niêm yết từ cao xuống thấp

  -Bộ nhớ phụ của top_price sau khi chỉnh sửa là O(n) vì sorted() tạo một danh sách mới có n phần tử. Lấy lát cắt ranked[:k] cũng tạo list kết quả có k phần tử

## 2. Chuyện gì xảy ra với `ranked = prices.sort(reverse=True)`

-Nếu viết `ranked = prices.sort(reverse=True)` rồi `return ranked[:k]` thì sẽ bị lỗi TypeError: 'NoneType' object is not subscriptable. 

-Nguyên nhân là sort() chỉ sắp xếp list tại chỗ à trả về None. Vì vậy, biến ranked nhận giá trị None, không phải một list, nên không thể thực hiện phép cắt ranked[:k].

## 3. Bản sao trong average_price

-Trong `average_price`, dòng `copy = prices[:]` tạo thêm 100000 phần tử với gian hàng 100000 sản phẩm 

-Hàm `average_price` này không cần bản sao này vì chỉ cần duyệt các giá trong list ban đầu để tính tổng

-Bộ nhớ phụ trước khi sửa: O(n), vì tạo bản sao có n phần tử. Sau khi sửa: O(1) do chỉ sử dụng các biến đơn như total, price và không tạo list mới

## 4. ZeroDivisionError và cách sửa

-`average_price([])` báo `ZeroDivisionError` là do chưa kiểm tra trường hợp list rỗng, list mà rỗng thì chương trình sẽ báo lỗi ngay

-Cách sửa: validate thêm trường hợp list rỗng thì sẽ trả về None

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

-Trong `cheapest_after_discount`, sau lệnh `discounted = prices`, `discounted` và `prices` không phải hai list khác nhau vì `discounted` được gán bằng `price`

-Lệnh `discounted[i] = discounted[i] * (100 - percent) // 100` lệnh này giảm trực tiếp vào list ban đầu, khiến giá niêm yết bị thay đổi

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

-cheapest = min(prices)
-Hàm min() tìm giá nhỏ nhất trong list mà không sửa list.

## 7. Bảng độ phức tạp sau khi sửa

|              Hàm          | Thời gian | Bộ nhớ phụ |
|---------------------------|-----------|------------|
| `top_prices`              |    O(n)   |   O(n)     |
| `average_price`           |    O(n)   |   O(1)     |
| `cheapest_after_discount` |    O(n)   |   O(1)     |