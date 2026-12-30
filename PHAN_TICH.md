# Phân tích lỗi: ghép hai dịch vụ dùng hết voucher

## 1. Chạy tay mã hiện tại (voucher 730)

Với prices = [150, 320, 480, 250, 600, 410] và voucher = 730:

| i | j | prices[i] + prices[j] | pairs | Việc xảy ra |
|---|---|---|---|---|
| 0 | 0 | 150 + 150 = 300 | 1 | Khác 730, tiếp tục vòng trong |
| 0 | 1 | 150 + 320 = 470 | 2 | Khác 730, tiếp tục vòng trong |
| 0 | 2 | 150 + 480 = 630 | 3 | Khác 730, tiếp tục vòng trong |
| 0 | 3 | 150 + 250 = 400 | 4 | Khác 730, tiếp tục vòng trong |
| 0 | 4 | 150 + 600 = 750 | 5 | Khác 730, tiếp tục vòng trong |
| 0 | 5 | 150 + 410 = 560 | 6 | Khác 730, kết thúc vòng trong |

Hàm kết thúc ở dòng return None, pairs (dòng 9 của ghep_dich_vu.py), trả về (None, 6). Vì lệnh này bị thụt lề nằm bên trong vòng lặp for i, nên ngay sau khi duyệt xong i = 0 mà chưa thấy tổng bằng 730, hàm đã thoát luôn mà không xét các giá trị i = 1..5.

## 2. Lỗi báo "không có" quá sớm
- Dòng gây lỗi: return None, pairs (bị thụt lề vào bên trong vòng lặp for i in range(len(prices)):).
- Trái với bước nào của giải thuật: Trái với B4 ("thử hết mọi cặp mà chưa thấy thì báo không có").
- Mức thụt lề đúng: Phải bỏ bớt 1 cấp thụt lề để return None, pairs nằm ngang hàng với for i (bên ngoài cả hai vòng lặp).

## 3. Lỗi ghép một dịch vụ với chính nó
- Dòng gây lỗi: for j in range(i, len(prices)):.
- Trái với bước nào của giải thuật: Trái với B2 ("với dịch vụ thứ nhất đó, lấy lần lượt từng dịch vụ đứng sau làm dịch vụ thứ hai"), tức phải là range(i + 1, len(prices)).
- Vì sao voucher 730 không lộ ra lỗi này: Vì 730 là số lẻ nếu chia đôi thành hai dịch vụ nguyên (150  2 = 300 != 730), không có dịch vụ nào ở i = 0 có 2  prices[i] == 730; và hàm lại bị thoát sớm ngay sau i = 0 do lỗi ở mục 2.

## 4. Chạy tay sau khi sửa (voucher 960)
Sau khi sửa thành for j in range(i + 1, len(prices)): và đưa return None, pairs ra ngoài vòng lặp for i:
- i = 0: xét (0, 1), (0, 2), (0, 3), (0, 4), (0, 5) → 5 cặp (tổng: 470, 630, 400, 750, 560)
- i = 1: xét (1, 2), (1, 2), (1, 3), (1, 4), (1, 5) → 4 cặp (tổng: 800, 570, 920, 730)
- i = 2: xét (2, 3), (2, 4), (2, 5) → 3 cặp (tổng: 730, 1080, 890)
- i = 3: xét (3, 4), (3, 5) → 2 cặp (tổng: 850, 660)
- i = 4: xét (4, 5) → 1 cặp (tổng: 1010)
- i = 5: không có dịch vụ đứng sau → 0 cặp

Không có cặp nào có tổng bằng 960. Hàm xét tất cả 5 + 4 + 3 + 2 + 1 = 15 cặp và trả về (None, 15).

## 5. Số cặp nhiều nhất với 40 dịch vụ
- Công thức theo n: n  (n - 1) / 2
- Với n = 40: hàm xét nhiều nhất 40  39 / 2 = 780 cặp.

## 6. List rỗng, một dịch vụ, hai dịch vụ cùng giá
- Vì sao list rỗng gây TypeError: Với prices = [], len(prices) == 0 nên vòng lặp for i in range(0) không chạy lần nào. Do return None, pairs bị thụt lề vào bên trong for i, hàm chạy đến cuối mà không gặp lệnh return nào nên trả về None. Khi report thực hiện giải nén combo, pairs = find_combo(prices, voucher) thì phát sinh lỗi TypeError: cannot unpack non-iterable NoneType object.
- Kết quả sau khi sửa:
  - find_combo([], 500) → (None, 0)
  - find_combo([480], 960) → (None, 0)
  - find_combo([480, 480], 960) → ((0, 1), 1)

## 7. Độ phức tạp
- Độ phức tạp thời gian: O(n^2) (trong trường hợp xấu nhất không tìm thấy cặp, duyệt n(n - 1) / 2 cặp).
- Bộ nhớ phụ: O(1) (chỉ dùng các biến đếm và chỉ số pairs, i, j).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| find_combo([], 500) (list rỗng) | (None, 0) | (None, 0) |
| find_combo([480], 960) (một dịch vụ) | (None, 0) | (None, 0) |
| find_combo([150, 320, 480, 250, 600, 410], 1010) (cặp cuối) | ((4, 5), 15) | ((4, 5), 15) |
| find_combo([150, 320, 480, 250, 600, 410], 300) (voucher = 2 × giá) | (None, 15) | (None, 15) |
| find_combo([150, 320, 480, 250, 600, 410], 2000) (không có cặp) | (None, 15) | (None, 15) |