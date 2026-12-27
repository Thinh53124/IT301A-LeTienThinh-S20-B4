# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

1. Xem các bưu cục
   - Input: Không có.
   - Output: In số thứ tự, tên và số lượng bưu phẩm của từng bưu cục.
   - Trường hợp đặc biệt: Bưu cục rỗng vẫn được liệt kê với số lượng 0.

2. Nhận bưu phẩm
   - Input: Số bưu cục, mã bưu phẩm và giờ nhận.
   - Output: Thêm bưu phẩm vào bưu cục và in xác nhận.
   - Trường hợp đặc biệt: Nếu dữ liệu sai, in lỗi theo đúng thứ tự kiểm tra quy định.

3. Xem bảng kê chung
   - Input: Không có.
   - Output: In danh sách theo giờ tăng dần và tổng số bưu phẩm, số phép so sánh.
   - Trường hợp đặc biệt: Không có bưu cục hoặc tất cả bưu cục rỗng thì trả danh sách rỗng và 0 phép so sánh.

4. Xem bưu phẩm trong khung giờ
   - Input: Giờ bắt đầu và giờ kết thúc.
   - Output: In các bưu phẩm có giờ nhận nằm trong khoảng, tính cả hai đầu.
   - Trường hợp đặc biệt: Nếu không có bưu phẩm phù hợp, in thông báo không có bưu phẩm trong khung giờ này. Nếu giờ bắt đầu muộn hơn giờ kết thúc, báo lỗi.

5. Thoát
   - Input: Chọn `5`.
   - Output: In `Tạm biệt!` và kết thúc chương trình.

Mã được loại bỏ khoảng trắng hai đầu và đổi thành chữ hoa trước khi lưu. Mã hợp lệ gồm `VP` và đúng bốn chữ số ASCII. Mọi bưu cục phải luôn có danh sách đã tăng dần theo giờ; giờ mới được phép bằng giờ cuối nhưng không được nhỏ hơn giờ cuối.

Khi nhận bưu phẩm, thứ tự kiểm tra và thông báo là:

1. Bưu cục phải từ 1 đến `<k>`.
2. Mã bưu phẩm phải có dạng VP và 4 chữ số.
3. Mã bưu phẩm đã có: `<mã>`.
4. Giờ phải có dạng HH:MM từ 06:00 đến 21:00.
5. Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (`<giờ>`).

Sai thứ tự nhập nhiều trường thì báo lỗi ở bước kiểm tra đầu tiên. Bởi vậy bưu cục sai được báo trước cả khi mã và giờ cũng sai.

Các trường hợp đặc biệt khác: trộn một bưu cục vẫn trả list mới; trộn không bưu cục hoặc các bưu cục rỗng trả danh sách rỗng và 0 so sánh; bảng kê không làm thay đổi danh sách nguồn. Khung giờ tính cả hai đầu và khung ngược báo `Giờ bắt đầu không được muộn hơn giờ kết thúc`.

## 2. Luồng chương trình
Bắt đầu
  |
Khởi tạo dữ liệu make_offices()
  |
In menu, đọc lựa chọn
  +-- 1: In tên và số bưu phẩm từng bưu cục
  +-- 2: Đọc bưu cục, mã, giờ -> add_parcel
  |       +-- hợp lệ: thêm bưu phẩm và báo thành công
  |       +-- ValueError: in "Lỗi: ...", không kết thúc chương trình
  +-- 3: merge_all -> in các dòng và tổng số phép so sánh
  +-- 4: Đọc hai giờ -> in các bưu phẩm trong khoảng hoặc thông báo rỗng
  |       +-- ValueError: in "Lỗi: ...", không kết thúc chương trình
  +-- 5: In "Tạm biệt!" -> kết thúc
  +-- lựa chọn khác: in thông báo lựa chọn không hợp lệ
  |
Quay lại menu (trừ lựa chọn 5)

Các hàm nghiệp vụ chỉ nhận tham số và trả kết quả hoặc báo `ValueError`; việc đọc và in dữ liệu chỉ nằm trong `main.py`.

## 3. `merge_all`: giải thuật và chạy tay

`merge_all` bắt đầu với bảng kê rỗng. Lần lượt theo đúng thứ tự bưu cục, nó gọi `merge_two(bảng_kê_hiện_tại, danh_sách_bưu_cục)`, cộng số phép so sánh và thay bảng kê hiện tại bằng list mới trả về. Nếu một phía đã hết phần tử, phần còn lại được chép nối tiếp mà không phát sinh so sánh.

merge_all(offices):
    result = []
    total = 0
    với mỗi bưu cục theo thứ tự:
        result, comparisons = merge_two(result, danh_sách_bưu_phẩm)
        total = total + comparisons
    trả về (result, total)

Chạy trên dữ liệu mẫu:

| Bưu cục   | Số phần tử sau trộn | So sánh lần này | Lũy kế |
| --------- | ------------------: | --------------: | -----: |
| Cầu Giấy  |                   3 |               0 |      0 |
| Hà Đông   |                   5 |               4 |      4 |
| Long Biên |                   8 |               7 |     11 |

Kết quả sau từng bước:

Cầu Giấy:  07:10 VP1001, 08:40 VP1004, 10:05 VP1007
Hà Đông:   07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007
Long Biên: 06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008

Vì vậy bảng kê mẫu có 8 bưu phẩm và tổng cộng 11 phép so sánh.

## 4. Thứ tự các bưu phẩm cùng giờ

Trong `merge_two`, khi giờ ở `left` nhỏ hơn hoặc bằng giờ ở `right`, thuật toán lấy phần tử từ `left`. Vì vậy, các phần tử cùng giờ đã có trong bảng kê (thuộc những bưu cục trước) luôn đi trước phần tử cùng giờ của bưu cục đang được trộn.

Mỗi lần trộn giữ nguyên thứ tự tương đối trong từng danh sách. `merge_all` xử lý bưu cục từ đầu đến cuối, nên quy tắc `<=` bảo toàn thứ tự ưu tiên của bưu cục xuyên suốt tất cả các lần trộn. Ví dụ, VP1001 của Cầu Giấy đứng trước VP1002 của Hà Đông khi cả hai cùng nhận lúc 07:10.

## 5. Chi phí và cách trộn khác

Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm. Ở lần trộn thứ `i` (đánh số từ 1), tối đa khoảng `i * m` phần tử được đưa vào list kết quả. Tổng lượng phần tử được chép qua các lần trộn là:

m + 2m + 3m + ... + km = m * k * (k + 1) / 2 = Θ(k²m)

Đây là cách trộn lần lượt theo yêu cầu. Một phương án tốn ít hơn khi có nhiều bưu cục là trộn k chiều bằng hàng đợi ưu tiên (min-heap): đưa phần tử đầu của mỗi bưu cục vào heap, mỗi lượt lấy phần tử nhỏ nhất rồi đưa phần kế tiếp của chính bưu cục đó vào. Khóa heap có thể gồm `(giờ, số_thứ_tự_bưu_cục)` để giữ quy tắc cùng giờ. Với `N` bưu phẩm, cách này tốn `O(N log k)` thời gian và `O(k)` phần tử heap, không cần sắp xếp lại toàn bộ dữ liệu.
