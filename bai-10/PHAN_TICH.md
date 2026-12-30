# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

Mỗi phòng là một bộ `(mã phòng: str, giá: int)`, giá tính theo nghìn đồng.

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms` | `rooms`: list[tuple[str, int]] theo thứ tự tầng | List mới xếp tăng theo giá, cùng giá thì theo mã | Rỗng trả `[]`. List gốc không đổi (bẫy 2) |
| `find_pair` | `sorted_rooms`: list đã xếp theo giá; `budget`: int | `((lo, hi), số bước)` với lo < hi | List chưa xếp có thể bỏ sót cặp mà không báo lỗi (bẫy 1). Rỗng hoặc một phòng trả `(None, 0)`. Không có cặp trả `(None, n - 1)` |
| `pair_rooms` | `rooms`: list theo thứ tự tầng; `budget`: int | Chuỗi `Ngân sách 1310: P204 (610) + P101 (700), 6 bước` | Tự xếp bản sao trước khi tìm (bẫy 1, 2). Hai phòng cùng giá in mã nhỏ trước (bẫy 3). Không có cặp: `không ghép được` kèm số bước; rỗng: 0 bước (bẫy 4) |
| `pair_many` | `rooms`: list theo thứ tự tầng; `budgets`: list[int] | list[str], mỗi ngân sách một dòng, đúng thứ tự | Gọi `sort_rooms` đúng một lần (bẫy 5). Không có ngân sách nào trả `[]` |

Hàm phụ `pair_line(sorted_rooms, budget)` tạo một dòng kết quả từ list đã xếp. `pair_rooms` và `pair_many` dùng chung hàm này.

## 2. Giải thuật find_pair và lưu đồ

1. **B1** Đặt lo = 0, hi = n - 1, steps = 0.
2. **B2** Nếu lo >= hi (không còn đủ hai phòng), trả (None, steps).
3. **B3** Tính total = giá phòng lo + giá phòng hi, tăng steps thêm 1.
4. **B4** Nếu total bằng ngân sách, trả ((lo, hi), steps).
5. **B5** Nếu total lớn hơn ngân sách, giảm hi đi 1. Nếu nhỏ hơn, tăng lo thêm 1. Quay lại B2.

```mermaid
flowchart TD
    A["lo = 0, hi = n - 1, steps = 0"] --> B{"lo < hi?"}
    B -->|Không| C(["Trả (None, steps)"])
    B -->|Có| D["total = giá[lo] + giá[hi], steps += 1"]
    D --> E{"total == budget?"}
    E -->|Có| F(["Trả ((lo, hi), steps)"])
    E -->|Không| G{"total > budget?"}
    G -->|Có| H["hi -= 1"]
    G -->|Không| I["lo += 1"]
    H --> B
    I --> B
```

## 3. Chạy tay ngân sách 1310

Sau khi xếp:

| Chỉ số | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Phòng | P102 | P305 | P204 | P101 | P407 | P306 | P203 |
| Giá | 450 | 520 | 610 | 700 | 780 | 890 | 950 |

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | Lớn hơn | hi = 5 |
| 2 | 0 | 5 | 450 + 890 = 1340 | Lớn hơn | hi = 4 |
| 3 | 0 | 4 | 450 + 780 = 1230 | Nhỏ hơn | lo = 1 |
| 4 | 1 | 4 | 520 + 780 = 1300 | Nhỏ hơn | lo = 2 |
| 5 | 2 | 4 | 610 + 780 = 1390 | Lớn hơn | hi = 3 |
| 6 | 2 | 3 | 610 + 700 = 1310 | Bằng | Trả ((2, 3), 6) |

Kết quả: P204 (610) + P101 (700), 6 bước.

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

Khi tổng lớn hơn ngân sách, phòng hi ghép với phòng lo đã vượt. **Phòng lo là phòng rẻ nhất còn lại**, nên phòng hi ghép với bất kỳ phòng nào khác còn lại cũng cho tổng bằng hoặc cao hơn, tức vẫn vượt. Vậy phòng hi không thuộc cặp nào và bỏ được.

Tương tự, khi tổng nhỏ hơn ngân sách, phòng lo ghép với phòng đắt nhất còn lại vẫn thiếu nên bỏ được phòng lo.

Câu cần dữ liệu đã xếp là "phòng lo là phòng rẻ nhất còn lại" (và "phòng hi là phòng đắt nhất còn lại" ở chiều kia). Nếu list chưa xếp, hai đầu không chắc là giá nhỏ nhất và lớn nhất, nên có thể bỏ nhầm phòng thuộc cặp đúng.

Ví dụ `[("A", 500), ("B", 900), ("C", 400)]`, ngân sách 1400, cặp đúng là A + B:

| Bước | lo | hi | Tổng | Dịch |
|---|---|---|---|---|
| 1 | 0 (A) | 2 (C) | 900 < 1400 | lo = 1, bỏ nhầm A |
| 2 | 1 (B) | 2 (C) | 1300 < 1400 | lo = 2, dừng, trả (None, 2) |

Ở bước 1, C không phải phòng đắt nhất nên bỏ A là sai. Sau khi xếp thành C, A, B, hàm tìm thấy A (500) + B (900) sau 2 bước.

## 5. Bộ dữ liệu thử

R là danh sách bảy phòng trong đoạn chạy thử.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1: `pair_rooms([("A", 500), ("B", 900), ("C", 400)], 1400)` | A (500) + B (900), 2 bước | A (500) + B (900), 2 bước |
| Bẫy 2: `pair_rooms(R, 1310)` rồi xem R | P204 (610) + P101 (700), 6 bước; R vẫn bắt đầu bằng P101, kết thúc bằng P407 | Đúng như mong đợi |
| Bẫy 3: `[("P501", 700)]`, 1400 | không ghép được, 0 bước | không ghép được, 0 bước |
| Bẫy 3: `[("P502", 700), ("P501", 700)]`, 1400 | P501 (700) + P502 (700), 1 bước | P501 (700) + P502 (700), 1 bước |
| Bẫy 4: R, 1040 | không ghép được, 6 bước | không ghép được, 6 bước |
| Bẫy 4: `[]`, 1400 | không ghép được, 0 bước | không ghép được, 0 bước |
| Bẫy 5: 20.000 phòng, 100 ngân sách 10⁹ | 100 dòng không ghép được, 19999 bước, dưới 2 giây | 100 dòng không ghép được, 19999 bước, khoảng 0,18 giây |

`pytest -q`: 6 passed, gồm cả test đếm `sort_rooms` chỉ được gọi một lần.

## 6. Độ phức tạp

Với n phòng và q ngân sách, ở trường hợp xấu nhất:

| Cách làm | Thời gian | n = 20.000, q = 100 (ước lượng) |
|---|---|---|
| `pair_many`: xếp một lần, hai con trỏ | O(n log n + q·n) | Khoảng 0,3 triệu phép so để xếp + 2 triệu bước |
| Xếp lại trong từng yêu cầu | O(q·n log n) | Khoảng 29 triệu phép so để xếp + 2 triệu bước |
| Vét cạn mọi cặp | O(q·n²) | Khoảng 20 tỉ cặp |

Mỗi bước của `find_pair` loại đúng một phòng và dừng khi còn một phòng, nên mỗi ngân sách tốn nhiều nhất n - 1 bước.

Bộ nhớ phụ: O(n) cho bản sao đã xếp, dùng chung cho mọi ngân sách. `find_pair` chỉ cần O(1). List kết quả chiếm thêm O(q).
