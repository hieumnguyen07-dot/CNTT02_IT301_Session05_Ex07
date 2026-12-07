# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên \["A", "B", "C"\]

* **Trạng thái ban đầu:** \_data = \['A', 'B', 'C'\], \_size = 3.
* **Sau vòng dịch (for j in range(0, 2)):**
  * j = 0: \_data\[0\] = \_data\[1\] ('B') $\rightarrow$ \_data = \['B', 'B', 'C'\]
  * j = 1: \_data\[1\] = \_data\[2\] ('C') $\rightarrow$ \_data = \['B', 'C', 'C'\]
  * \_size vẫn là 3 (không đổi).
* **Các bước còn thiếu so với đặc tả:**
  1. Chưa giảm kích thước giỏ hàng: thiếu self.\_size -= 1.
  2. Chưa xóa tham chiếu thừa ở ô cuối vừa bỏ trống: thiếu self.\_data\[self.\_size\] = None.

## 2. Vì sao "Chè" vẫn trong giỏ

* Khi gọi basket.pop() (tức index = 4, \_size = 5), vòng lặp for j in range(4, 4) không chạy lượt nào, value lưu 'Chè' và trả về đúng 'Chè'.
* Tuy nhiên, do không có lệnh self.\_size -= 1 và self.\_data\[self.\_size\] = None, \_size vẫn giữ nguyên là 5 và \_data\[4\] vẫn trỏ tới 'Chè'. Vì phương thức items() duyệt theo range(self.\_size) (0..4), món 'Chè' ở vị trí cuối vẫn hiển thị trong giỏ.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Trạng thái đầu vào sau 2 lần pop: \_size = 5, \_data = \['Trà đá', 'Bánh mì', 'Trà đá', 'Chè', 'Chè'\].

| j | \_size | \_data sau vòng |
| --- | --- | --- |
| 0 | 5 | \['Bánh mì', 'Trà đá', 'Chè', 'Chè', 'Chè'\] (khớp 'Trà đá' tại j=0, gọi pop(0) dồn trái 4 phần tử, \_size vẫn bằng 5) |
| 1 | 5 | \['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè'\] (\_data\[1\] lúc này là 'Trà đá' do bị dồn lên, lại khớp điều kiện nên gọi pop(1) dồn trái tiếp) |
| 2 | 5 | \['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè'\] (\_data\[2\] là 'Chè' $\neq$ 'Trà đá', không dịch) |
| 3 | 5 | \['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè'\] (\_data\[3\] là 'Chè' $\neq$ 'Trà đá', không dịch) |
| 4 | 5 | \['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè'\] (\_data\[4\] là 'Chè' $\neq$ 'Trà đá', không dịch) |

* **Vì sao vòng lặp không dừng sau lần khớp đầu:** Trong remove(), sau khi gọi self.pop(j), hàm thiếu câu lệnh return để kết thúc ngay phương thức. Ngoài ra, hàm cũng thiếu câu lệnh raise ValueError("không tìm thấy món") ở cuối vòng lặp nếu duyệt hết giỏ mà không tìm thấy món.

## 4. Hai món trùng liền nhau

* Giả sử pop đã được sửa đúng (có giảm \_size và gán None), nhưng remove vẫn **không** return ngay sau lần khớp đầu:
  * **Trường hợp 1 (xóa ly 1, bỏ sót ly 2):** Ví dụ \['Phở', 'Trà đá', 'Trà đá', 'Chè'\]. Tại j = 1, khớp 'Trà đá' đầu tiên và gọi pop(1). Giỏ dồn thành \['Phở', 'Trà đá', 'Chè'\]. Sang lượt tiếp theo, j tăng lên 2 (trỏ vào 'Chè'), bỏ qua ly 'Trà đá' thứ hai vừa dồn về chỉ số 1 (chỉ xóa 1 ly nhưng tốn thêm bước so sánh dư thừa).
  * **Trường hợp 2 (xóa nhầm cả 2 ly):** Nếu lỗi ở pop chưa giảm \_size như mã cũ, ly 'Trà đá' thứ hai bị đẩy đúng vào vị trí j + 1 ở lượt kế tiếp nên bị xóa tiếp.

## 5. checks, moves; Big-O

Với giỏ có $n$ món (\_size = n):

| Món ở | checks | moves |
| --- | --- | --- |
| đầu (index = 0) | $1$ | $n - 1$ |
| cuối (index = n - 1) | $n$ | $0$ |
| không có | $n$ | $0$ (ném ValueError) |

* **Độ phức tạp thời gian (Big-O):** $O(n)$ trong trường hợp trung bình và xấu nhất (tổng số thao tác checks + moves luôn xấp xỉ $n$ ở mọi vị trí tìm thấy, và bằng $n$ khi không tìm thấy). Trường hợp tốt nhất là $\Omega(1)$ nếu chỉ xét riêng số lượt so sánh khi món nằm ở đầu danh sách, nhưng tổng chi phí dịch chuyển mảng vẫn là $\Theta(n)$.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| b = Basket(\["Phở"\])<br>b.pop() | Trả về "Phở", b.items() == \[\], len(b) == 0, b.\_data\[0\] is None | Trả về "Phở", b.items() == \[\], len(b) == 0, b.\_data\[0\] is None (Đạt) |
| b = Basket()<br>b.pop() | Ném ngoại lệ IndexError | Ném ngoại lệ IndexError (Đạt) |
| b = Basket(\["Phở", "Trà đá", "Trà đá", "Chè"\])<br>b.remove("Trà đá") | b.items() == \["Phở", "Trà đá", "Chè"\], len(b) == 3, b.checks == 2, b.moves == 2 | b.items() == \["Phở", "Trà đá", "Chè"\], len(b) == 3, b.checks == 2, b.moves == 2 (Đạt) |
| b = Basket(\["Phở"\])<br>b.remove("Cơm tấm") | Ném ngoại lệ ValueError("không tìm thấy món"), b.items() == \["Phở"\], b.checks == 1 | Ném ngoại lệ ValueError("không tìm thấy món"), b.items() == \["Phở"\], b.checks == 1 (Đạt) |
