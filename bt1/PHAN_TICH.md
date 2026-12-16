# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác    | _items sau thao tác     | Trả về     |
| ------------ | ------------------------ | ------------ |
| Ban đầu    | []                       | Chồng rỗng |
| push("TH01") | ["TH01"]                 | Không có   |
| push("TH02") | ["TH01", "TH02"]         | Không có   |
| push("TH03") | ["TH01", "TH02", "TH03"] | Không có   |
| peek()       | ["TH01", "TH02", "TH03"] | TH01         |
| pop()        | ["TH02", "TH03"]         | TH01         |
| size()       | ["TH02", "TH03"]         | 2            |

## 2. Đỉnh ở đầu hay cuối list; push và pop

Nên đặt đỉnh ngăn xếp ở cuối list. Hàm push() dùng append(box) để thêm thùng vào cuối list. Hàm pop() dùng pop() không truyền chỉ số để lấy thùng ở cuối list. Khi đó thùng được thêm sau cùng sẽ được lấy ra trước, đúng nguyên tắc LIFO (Last In, First Out).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Khi lấy phần tử ở đầu list bằng pop(0), các phần tử còn lại phải dịch sang trái một vị trí. Nếu có n phần tử thì thao tác này có độ phức tạp O(n). Lấy phần tử ở cuối list bằng pop() không cần dịch các phần tử còn lại nên có độ phức tạp O(1) trung bình. push() dùng append() cũng có độ phức tạp O(1) trung bình. Vì vậy sửa pop(0) thành pop() vừa đúng nguyên tắc Stack vừa giúp thao tác lấy thùng hiệu quả hơn.

## 4. peek trên chồng rỗng

Hàm peek() hiện tại trả về self._items[0]. Nếu list rỗng thì thao tác này gây IndexError. Tuy nhiên lỗi chưa có nội dung thông báo theo yêu cầu. Cần kiểm tra is_empty() trước; nếu chồng rỗng thì raise IndexError("ngăn xếp rỗng"). Nếu không rỗng thì trả về phần tử cuối list bằng self._items[-1]. peek() chỉ xem thùng trên cùng, không xóa thùng khỏi ngăn xếp.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Với thứ tự đưa vào TH01, TH02, TH03 và chỉ sử dụng thao tác push, pop theo nguyên tắc Stack, thứ tự lấy ra là TH03, TH02, TH01. TH03 được thêm sau cùng nên nằm trên cùng và được lấy ra trước; tiếp theo là TH02; cuối cùng là TH01

## 6. Bộ dữ liệu thử

| Dữ liệu                                                   | Kết quả mong đợi                                                | Sau khi sửa                                                                          |
| ----------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| push("TH01"), push("TH02"), push("TH03") rồi pop() ba lần | TH03, TH02, TH01                                                    | Đạt nếu pop() lấy phần tử cuối list                                            |
| push("TH01"), push("TH02") rồi peek()                      | TH02, size() vẫn bằng 2                                           | Đạt nếu peek() trả về self._items[-1] và không xóa phần tử                  |
| Chồng rỗng gọi peek()                                    | Phát sinh IndexError với thông báo "ngăn xếp rỗng"           | Đạt nếu kiểm tra is_empty() trước khi truy cập                                 |
| Chồng rỗng gọi pop()                                     | Phát sinh IndexError với thông báo "ngăn xếp rỗng"           | Đạt nếu kiểm tra is_empty() trước khi lấy phần tử                            |
| Thêm 100.000 thùng rồi lấy hết                         | Hoàn thành trong thời gian dưới 0,5 giây theo bài kiểm thử | Cần dùng pop() ở cuối list để tránh dịch chuyển phần tử sau mỗi lần lấy |
