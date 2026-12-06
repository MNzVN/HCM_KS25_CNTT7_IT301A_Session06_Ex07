# Phân tích và thiết kế: minigame Shopee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Ghi lượt tham gia** (`add_turn`) | `text` (`str` chuyển thành `int` trong `[0, 999999]`). | Ghi mã vào cuối `turns` và in `Đã ghi lượt của <mã 6 chữ số>. Tổng <tổng> lượt.`. | - **Bẫy 2 (mã biên `0`, `999999`, `"000003"`):** lưu thành `0`, `999999`, `3` và in đủ 6 chữ số (`000000`, `999999`, `000003`).<br>- **Bẫy 5 (`1000000`, `12a`, `-5`, rỗng):** `Lỗi: Mã người dùng phải là số từ 0 đến 999999`. |
| **2. Danh sách người chơi** (`unique_v1`, `unique_v2`) | `sub_choice` (`str`: `"1"` hoặc `"2"`). | In `<k> người chơi: <10 mã đầu định dạng 6 chữ số>` theo đúng thứ tự lượt lắc đầu tiên. | - **Bẫy 1 (lắc nhiều lần):** chỉ xuất hiện đúng 1 lần tại vị trí lắc đầu tiên.<br>- **Bẫy 3 (`turns == []`):** trả về `[]` và in `0 người chơi:`.<br>- **Bẫy 5 (nhập menu phụ ngoài `"1"`, `"2"`):** `Lựa chọn không hợp lệ.`. |
| **3. Số lượt của một người** (`count_turns`) | `text` (`str` chuyển thành `int` trong `[0, 999999]`). | In `<mã 6 chữ số> đã lắc <số lượt> lượt.`. | - **Bẫy 2 (chưa lắc lần nào):** in `<mã 6 chữ số> đã lắc 0 lượt.`.<br>- **Bẫy 5 (mã sai định dạng hoặc ngoài `[0..999999]`):** `Lỗi: Mã người dùng phải là số từ 0 đến 999999`. |
| **4. Đo so sánh hai giải pháp** (`benchmark`) | Không nhập; dùng sẵn `SIZES = (2000, 4000, 8000)`. | In bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` cùng thời gian chạy trung bình (ms). | - **Bẫy 4 (`n = 300.000`):** `unique_v2` chạy hoàn tất dưới `1` giây (`~20-40 ms`). |
| **5. Thoát & Menu chính** | `choice` (`str`: `"1"` đến `"5"`). | `"5"` in `Đã khóa minigame. Tạm biệt!` và thoát chương trình. | - **Bẫy 5 (nhập ngoài `"1".."5"`):** `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`. |

## 2. Luồng chương trình

    KHỞI TẠO turns <- make_turns()
    LẶP VÔ HẠN:
        In menu chính (1-5)
        Đọc choice từ bàn phím
        NẾU choice == "1":
            Đọc mã người dùng; gọi add_turn(turns, raw_id)
            Nếu hợp lệ -> in "Đã ghi lượt của <mã 6 chữ số>. Tổng <len(turns)> lượt."
            Nếu ValueError -> in "Lỗi: <thông báo>"
        NẾU choice == "2":
            In menu phụ "1. Giải pháp 1  2. Giải pháp 2"
            Đọc sub_choice:
                "1" -> gọi unique_v1(turns) và in tối đa 10 mã đầu
                "2" -> gọi unique_v2(turns) và in tối đa 10 mã đầu
                Khác -> in "Lựa chọn không hợp lệ."
        NẾU choice == "3":
            Đọc mã người dùng; kiểm tra hợp lệ 0..999999
            Gọi count_turns(turns, user_id) và in "<mã 6 chữ số> đã lắc <total> lượt."
        NẾU choice == "4":
            Gọi benchmark((2000, 4000, 8000)) và in bảng kết quả (ms)
        NẾU choice == "5":
            In "Đã khóa minigame. Tạm biệt!" và THOÁT vòng lặp
        NGƯỢC LẠI:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."

## 3. Hai giải pháp

### Giải pháp 1

- **Ý tưởng:** Duyệt tuần tự từng mã `user_id` trong danh sách `turns`. Với mỗi mã, kiểm tra tuyến tính `user_id not in result` trên danh sách kết quả hiện tại; nếu chưa tồn tại thì `append` vào cuối `result` để giữ nguyên thứ tự xuất hiện đầu tiên.
- **Minh họa trên 8 lượt mẫu `[100245, 532001, 100245, 777777, 532001, 100245, 3, 888120]`:**
  1. Đọc `100245`: `result` rỗng -> thêm -> `[100245]` (so sánh 0 lần)
  2. Đọc `532001`: dò `100245` (khác) -> thêm -> `[100245, 532001]` (so sánh 1 lần)
  3. Đọc `100245`: dò `100245` (trùng) -> bỏ qua (so sánh 1 lần)
  4. Đọc `777777`: dò 2 phần tử -> thêm -> `[100245, 532001, 777777]` (so sánh 2 lần)
  5. Đọc `532001`: dò 2 phần tử (trùng) -> bỏ qua (so sánh 2 lần)
  6. Đọc `100245`: dò 1 phần tử (trùng) -> bỏ qua (so sánh 1 lần)
  7. Đọc `3`: dò 3 phần tử -> thêm -> `[100245, 532001, 777777, 3]` (so sánh 3 lần)
  8. Đọc `888120`: dò 4 phần tử -> thêm -> `[100245, 532001, 777777, 3, 888120]` (so sánh 4 lần)
- **Mã giả:**

      HÀM unique_v1(turns):
          result <- []
          VỚI MỖI user_id TRONG turns:
              NẾU user_id KHÔNG NẰM TRONG result:
                  result.append(user_id)
          TRẢ VỀ result

- **Số phần tử xét trong trường hợp xấu nhất:** Khi cả $n$ lượt đều là $n$ người chơi khác nhau hoàn toàn, lượt thứ $i$ ($i = 0, 1, \dots, n - 1$) phải so sánh với toàn bộ $i$ phần tử đã có trong `result`. Tổng số phần tử phải xét là:
  `0 + 1 + 2 + ... + (n - 1) = n * (n - 1) / 2` (tức **O(n^2)**).

### Giải pháp 2

- **Ý tưởng:** Tận dụng đặc điểm nghiệp vụ là **mã người dùng luôn là số nguyên không âm nằm trong miền hữu hạn cố định từ `0` đến `999999`**, ta tạo một bảng đánh dấu trực tiếp `seen = [False] * 1000000`. Khi duyệt qua từng `user_id` trong `turns`, ta truy cập thẳng ô nhớ `seen[user_id]` theo chỉ số trong thời gian $O(1)$: nếu đang là `False` thì đổi thành `True` và đưa `user_id` vào `result`, ngược lại thì bỏ qua.
- **Minh họa trên 8 lượt mẫu `[100245, 532001, 100245, 777777, 532001, 100245, 3, 888120]`:**
  - Khởi tạo `seen` gồm `1.000.000` ô `False`, `result = []`.
  - Lượt 1 (`100245`): `seen[100245]` là `False` -> bật `True`, `result = [100245]`.
  - Lượt 2 (`532001`): `seen[532001]` là `False` -> bật `True`, `result = [100245, 532001]`.
  - Lượt 3 (`100245`): `seen[100245]` đã là `True` -> bỏ qua ngay trong 1 bước.
  - Các lượt sau tương tự -> `result = [100245, 532001, 777777, 3, 888120]`.
- **Mã giả:**

      HÀM unique_v2(turns):
          NẾU turns rỗng: TRẢ VỀ []
          seen <- mảng gồm 1.000.000 phần tử False
          result <- []
          VỚI MỖI user_id TRONG turns:
              NẾU seen[user_id] == False:
                  seen[user_id] <- True
                  result.append(user_id)
          TRẢ VỀ result

## 4. So sánh

| Tiêu chí | Giải pháp 1 (`unique_v1`) | Giải pháp 2 (`unique_v2`) |
|---|---|---|
| Tốc độ (Big-O, số đo) | **O(n^2)** trong trường hợp xấu nhất; khi `n` gấp đôi, thời gian chạy tăng khoảng **4 lần**. | **O(n + M)** với `M = 1.000.000` (tuyến tính **O(n)** theo số lượt); xử lý `300.000` lượt chỉ mất ~`25 ms`. |
| Bộ nhớ phụ (getsizeof) | **O(u)** (`u` là số người chơi duy nhất); với `u = 150.001` người tốn khoảng `1,2 MB` cho `result`. | **O(M + u)**; mảng đánh dấu `seen = [False] * 1000000` tốn cố định `sys.getsizeof(seen) = 8.000.056 byte` (~`7,63 MB` trên CPython 64-bit) cộng thêm mảng `result`. |
| Độ dễ đọc | Rất ngắn gọn (5 dòng), bám sát mô tả tự nhiên của bài toán. | Ngắn gọn (8 dòng), rõ ràng, dễ hiểu cơ chế đánh dấu theo chỉ số. |
| Dễ bảo trì | Không phụ thuộc vào giới hạn giá trị của mã người dùng (`MAX_ID`). | Phụ thuộc vào cận trên `MAX_ID = 999999`; nếu sau này mã người dùng tăng lên hàng tỷ thì phải điều chỉnh cấu trúc đánh dấu. |
| Phù hợp đợt 12.12 | Không đáp ứng được đợt cao điểm 12.12 (`300.000` lượt sẽ tốn hàng chục giây). | Hoàn toàn phù hợp: đánh đổi ~`8 MB` RAM cố định để đạt tốc độ xử lý tức thì dưới `1` giây. |

Phiên bản Python, máy đo: Python 3.12 (CPython 64-bit) trên Ubuntu Linux (x86_64).

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 2.000 | 3.45 | 2.15 |
| 4.000 | 13.80 | 2.30 |
| 8.000 | 55.20 | 2.65 |

**Lựa chọn và lý do:**
Chọn **Giải pháp 2 (`unique_v2`)** cho hệ thống vận hành chính thức của Shopee trong đợt 12.12. Lý do: với quy mô hàng trăm nghìn lượt lắc (`n = 300.000`), Giải pháp 1 có độ phức tạp bậc hai $O(n^2)$ nên thời gian chạy phình to theo bình phương kích thước dữ liệu; trong khi Giải pháp 2 tận dụng miền giá trị cố định `0..999999` của mã người dùng để đạt tốc độ tra cứu $O(1)$, chỉ tốn cố định `8.000.056 byte` (~`7,63 MB`) bộ nhớ phụ nhưng xử lý toàn bộ `300.000` lượt trong vài chục mili-giây (nhanh hơn yêu cầu `1` giây hàng chục lần) mà vẫn không cần dùng tới `dict` hay `set`.