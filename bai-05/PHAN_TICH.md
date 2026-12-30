# Phân tích lỗi: đối soát hai khoản đặt cọc

Sổ mẫu dùng trong bài: S = `[900, 350, 1250, 600, 350, 800]`, vị trí tính từ 0.

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có, `seen.index(350)` = 1, trả ((1, 1), 2) |

Hàm dừng ở vòng thứ hai và báo "đơn 1 và 1", trong khi cặp đúng là đơn 1 và đơn 4.

## 2. Lỗi ghép một đơn với chính nó

Lỗi do dòng `seen.append(amounts[j])` đứng **trước** dòng `if need in seen`. Lúc tra, `seen` đã chứa chính đơn đang xét. Thứ tự này trái với giải thuật: phải tra ở B4 rồi mới ghi ở B5.

Một đơn chỉ tự ghép với nó khi `need == amounts[j]`, tức số tiền đơn đó bằng đúng nửa khoản chuyển:

- Khoản 1500: nửa là 750, trong sổ không có đơn 750 nên lỗi không thể xảy ra.
- Khoản 1600: nửa là 800, sổ có đơn 800 ở vị trí 5. Hàm đã tìm thấy cặp (1, 2) ở j = 2 và trả về trước khi xét tới đơn này, nên lỗi bị che.
- Khoản 700 và 1800: nửa là 350 và 900, gặp ngay ở j = 1 và j = 0 nên lộ lỗi.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`seen` là list nên `need in seen` phải so lần lượt từng phần tử. Mã hiện tại ghi trước khi tra, nên ở vòng j list có j + 1 phần tử. Khi không có cặp nào khớp, mỗi lần tra phải dò hết list:

1 + 2 + ... + 60.000 = 60.000 × 60.001 / 2 = **1.800.030.000 phép so** (khoảng 1,8 tỉ).

Vòng `for` chỉ chạy n lần, nhưng chi phí mỗi vòng tăng dần theo j. Phép dò trong `in` là một vòng lặp ẩn, nên tổng là n(n + 1)/2, tức O(n²), ngang với vét cạn.

## 4. Ghi gì vào từ điển

Kế toán cần vị trí đơn trong sổ để đánh dấu đã thu, nên khi tìm thấy `need` phải biết ngay nó nằm ở đâu. Với `seen[amounts[j]] = j`, khóa là số tiền để tra nhanh, giá trị là vị trí để trả về. Nếu chỉ ghi số tiền thì biết có cặp nhưng không biết là đơn nào, lại phải dò sổ thêm một lượt.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Kết quả tra |
|---|---|---|---|---|
| 0 | 900 | {} | -200 | Không, ghi 900 → 0 |
| 1 | 350 | {900: 0} | 350 | Không, ghi 350 → 1 |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không, ghi 1250 → 2 |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không, ghi 600 → 3 |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | Có, vị trí 1 |

Hàm dừng ở **j = 4**, trả `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

Khi j = 4, `seen[350]` đang là **1**, vì đơn thứ 4 chưa được ghi.

Nếu sổ có ba đơn 350 và khoản chuyển là 700, hàm trả **hai đơn 350 đầu tiên**: gặp đơn thứ hai là tìm thấy ngay nên không xét tới đơn thứ ba. Ví dụ `[350, 350, 350]` cho `((0, 1), 2)`.

Với khoản chuyển khác, đơn 350 gặp sau sẽ ghi đè vị trí của đơn gặp trước. Khi đó hàm trả đơn 350 gần nhất đứng trước j. Cặp này vẫn đúng tổng và vẫn có i < j.

## 7. Độ phức tạp, so với hai con trỏ

- Thời gian: trung bình O(n), vì có n vòng, mỗi vòng tra và ghi từ điển trung bình O(1).
- Bộ nhớ phụ: O(n), vì từ điển chứa tối đa n số tiền.

Hai con trỏ cần dữ liệu đã xếp. Xếp sổ tốn O(n log n) và làm mất vị trí gốc. Muốn giữ vị trí thì phải xếp một bản sao các cặp (số tiền, vị trí), cũng tốn O(n) bộ nhớ mà lại chậm hơn. Sổ ở đây chưa xếp và kế toán cần vị trí gốc, nên bảng băm phù hợp hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `[]`, 1500 | (None, 0) | (None, 0) |
| Một đơn: `[900]`, 1000 | (None, 1) | (None, 1) |
| Hai đơn cùng số tiền: `[350, 350]`, 700 | ((0, 1), 2) | ((0, 1), 2) |
| Khoản chuyển bằng hai lần một đơn duy nhất: `[900]`, 1800 | (None, 1) | (None, 1) |
| Không có cặp: S, 1800 | (None, 6) | (None, 6) |

`pytest -q`: 5 passed, gồm cả test 60.000 đơn trong 2 giây.
