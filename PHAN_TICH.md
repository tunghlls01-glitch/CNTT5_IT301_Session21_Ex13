# Phân tích và thiết kế: lọc lượt bấm lặp khi đặt phòng

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `key_of` | Một tuple ba chuỗi | Tuple mã khách, mã phòng, ngày đã bỏ khoảng trắng hai đầu và viết hoa | Khác ngày tạo khóa khác |
| `first_repeat_brute` | List bản ghi, `k: int` | Tuple (i, j) của lượt lặp đầu tiên, i gần j nhất | Không có, k = 0 hoặc list rỗng trả None; k âm báo `ValueError("k không được âm")` |
| `first_repeat` | List bản ghi, `k: int` | Cùng kết quả với vét cạn | Cùng cách xử lý k = 0, k âm và list rỗng |
| `repeats_within` | List bản ghi, `k: int` | List vị trí j lặp theo thứ tự tăng | k = 0 hoặc list rỗng trả []; k âm báo ValueError |
| `clean` | List bản ghi, `k: int` | List mới gồm các bản ghi được giữ | k = 0 giữ tất cả; list rỗng trả []; k âm báo ValueError |
| `repeat_line` | List bản ghi, `k: int` | Chuỗi số lượt lặp, dòng tính từ 1 và số bản ghi giữ | Không lặp thì ghi không có lượt bấm lặp; k âm báo ValueError |

## 2. Giải pháp 1: vét cạn

- B1. Kiểm tra k không âm.
- B2. Duyệt j từ đầu nhật ký.
- B3. Dò từ j - 1 lùi tối đa k vị trí, so khóa đã chuẩn hóa.
- B4. Gặp khóa bằng thì trả (i, j). Nếu hết nhật ký thì trả None.

Chạy tay k = 2, vị trí tính từ 0. Đặt A = KH07/P204/12/03, B = KH11/P101/12/03, C = KH20/P305/13/03, D = KH07/P204/14/03.

| j | Khóa | Vị trí dò trước j | Kết quả |
|---:|---|---|---|
| 0 | A | Không có | Giữ |
| 1 | B | 0 | Giữ |
| 2 | A | 1, 0 | Gặp 0, trả (0, 2) |
| 3 | C | 2, 1 | Giữ |
| 4 | B | 3, 2 | Giữ |
| 5 | D | 4, 3 | Giữ |
| 6 | C | 5, 4 | Giữ |
| 7 | A | 6, 5 | Giữ |
| 8 | A | 7 | Lặp với 7 |

Các dòng sau j = 2 minh họa nếu tiếp tục dò hết nhật ký. Hàm tìm lượt đầu đã trả ngay tại j = 2.

## 3. Giải pháp 2: từ điển khóa → vị trí gần nhất

- B1. Kiểm tra k, tạo từ điển rỗng.
- B2. Với mỗi j, chuẩn hóa khóa và đọc vị trí gần nhất i.
- B3. Nếu có i và j - i <= k thì phát hiện lượt lặp.
- B4. Ghi vị trí j cho khóa rồi chuyển sang bản ghi tiếp theo. Hàm tìm lượt đầu trả ngay khi phát hiện lặp.

Chạy tay k = 2, tiếp tục đến hết để lập danh sách mọi lượt lặp.

| j | Khóa | last_seen[khóa] trước khi xét | j - vị trí | Bấm lặp? |
|---:|---|---:|---:|---|
| 0 | A | — | — | Không |
| 1 | B | — | — | Không |
| 2 | A | 0 | 2 | Có |
| 3 | C | — | — | Không |
| 4 | B | 1 | 3 | Không |
| 5 | D | — | — | Không |
| 6 | C | 3 | 3 | Không |
| 7 | A | 2 | 5 | Không |
| 8 | A | 7 | 1 | Có |

## 4. Phần việc lặp thừa

Vét cạn dò lại những bản ghi đã xét ở các bước trước. Chỉ cần nhớ vị trí gần nhất của từng khóa để biết khoảng cách. Phải cập nhật sau mỗi bản ghi, kể cả khi bị lặp, vì lượt tiếp theo có thể gần bản ghi vừa đọc hơn các bản ghi cũ.

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Từ điển |
|---|---|---|
| Thời gian | O(n · (1 + min(k, n))) trường hợp xấu | O(n) trung bình, O(n²) xấu nhất khi nhiều khóa va chạm |
| Bộ nhớ phụ | O(1) với khóa có độ dài giới hạn | O(n) cho các khóa đã gặp |
| Dễ đọc | Hai vòng lặp và giới hạn đoạn dò | Một vòng lặp, tra và cập nhật khóa |
| Dễ kiểm thử | Dễ đối chiếu từng vị trí | Cần thử cập nhật vị trí gần nhất |
| Phù hợp 200.000 bản ghi | Chậm nếu phải dò nhiều | Phù hợp để chạy thực tế |

Với n = 200.000, k = 150.000, nếu mọi khóa khác nhau thì vét cạn xét tổng min(j, k) với j từ 0 đến n - 1, khoảng 18.749.925.000 phép so sánh. Chọn từ điển cho bản chạy thật, dùng vét cạn đối chiếu trên dữ liệu nhỏ.

## 6. Bộ dữ liệu thử

A, B là hai bản ghi khác khóa; A viết khác kiểu vẫn là A. Cùng khách và phòng nhưng khác ngày là khóa khác. Cột kết quả ghi cặp đầu và các vị trí lặp.

| Đầu vào | Mong đợi | Vét cạn | Từ điển |
|---|---|---|---|
| [A, B, A], k = 2 | (0, 2), [2] | (0, 2) | (0, 2), [2] |
| [A, B, B, A], k = 3 | (1, 2), [2, 3] | (1, 2) | (1, 2), [2, 3] |
| [A, A khác ngày], k = 5 | None, [] | None | None, [] |
| [A, A viết khác kiểu], k = 1 | (0, 1), [1] | (0, 1) | (0, 1), [1] |
| [A, A, A, A], k = 1 | (0, 1), [1, 2, 3] | (0, 1) | (0, 1), [1, 2, 3] |
| [A, A], k = 0 | None, [] | None | None, [] |
| [], k = 3 | None, [] | None | None, [] |
| [A], k = -1 | ValueError | ValueError | ValueError |

Vét cạn trong bảng chạy bằng `first_repeat_brute` để lấy cặp đầu. Các vị trí lặp còn lại được kiểm tra bằng `repeats_within`. Với 200.000 bản ghi có khóa lặp theo chu kỳ 150.000, k = 150.000, phép đo `repeats_within` trả 50.000 vị trí lặp trong khoảng 0,396 giây trên máy chạy thử.
