# Mảng hai chiều MxN – Nhập, xuất và tính tổng các phần tử trên đường chéo chính (1 Loop – For)

## Thông tin bài tập

- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán

- Nhập số dòng m và số cột n.
- Nhập giá trị các phần tử trong mảng hai chiều.
- Xuất mảng hai chiều ra màn hình dưới dạng ma trận.
- Truy cập trực tiếp các phần tử nằm trên đường chéo chính.
- Tính và xuất tổng các phần tử trên đường chéo chính bằng một vòng lặp for.
- Tối ưu thuật toán tính tổng so với phương pháp sử dụng hai vòng lặp lồng nhau.

## Kiến thức áp dụng

- Mảng hai chiều (Two-Dimensional Array).
- Vòng lặp for (For Loop).
- Vòng lặp for lồng nhau (Nested For Loop).
- Chỉ số dòng (Row Index).
- Chỉ số cột (Column Index).
- Toán tử logic AND (&&).
- Đường chéo chính (Main Diagonal).
- Phép cộng dồn (Accumulation).
- Truy cập trực tiếp phần tử (Direct Access).
- Tối ưu hóa thuật toán (Algorithm Optimization).

## Thuật toán tính tổng các phần tử trên đường chéo chính

```c
int tong = 0;

for (i = 0; i < m && i < n; i++)
{
    tong = tong + a[i][i];
}

printf("%d", tong);
```

## Ví dụ minh họa

**Dữ liệu đầu vào:**

```text
Nhap so dong m: 3
Nhap so cot n: 3

a[0][0]: 1
a[0][1]: 2
a[0][2]: 3
a[1][0]: 4
a[1][1]: 5
a[1][2]: 6
a[2][0]: 7
a[2][1]: 8
a[2][2]: 9
```

**Kết quả chương trình:**

```text
Mang 2 chieu sau khi nhap:

    1    2    3
    4    5    6
    7    8    9
15
```

Tổng các phần tử trên đường chéo chính:

```text
tong = a[0][0] + a[1][1] + a[2][2]
     = 1 + 5 + 9
     = 15
```

## Độ phức tạp thuật toán

- Thời gian nhập mảng: O(m × n).
- Thời gian xuất mảng: O(m × n).
- Thời gian tính tổng đường chéo chính: O(min(m, n)).
- Độ phức tạp thời gian toàn chương trình: O(m × n).
- Bộ nhớ phụ trợ: O(1), không tính bộ nhớ lưu trữ mảng.
- Số lần duyệt khi tính tổng: min(m, n).
- Số lần cộng dồn: min(m, n).

## Lưu ý

- Biến i đại diện cho chỉ số dòng và chỉ số cột khi truy cập đường chéo chính.
- Biến j được sử dụng trong quá trình nhập và xuất mảng.
- Chỉ số mảng bắt đầu từ 0.
- Các phần tử trên đường chéo chính có chỉ số dòng bằng chỉ số cột.
- Sử dụng a[i][i] để truy cập trực tiếp các phần tử trên đường chéo chính.
- Biến tong phải được khởi tạo bằng 0 trước khi tính tổng.
- Điều kiện i < m && i < n giúp tránh vượt quá giới hạn dòng và cột khi duyệt đường chéo chính.
- Thuật toán có thể áp dụng cho cả ma trận vuông và ma trận chữ nhật.
- Không cần sử dụng hai vòng lặp lồng nhau và câu lệnh if để tính tổng đường chéo chính.
- Định dạng %5d giúp căn chỉnh các phần tử khi xuất ma trận.
- Cần kiểm tra kích thước mảng hợp lệ trước khi nhập dữ liệu.
- Giới hạn mảng: 10 dòng và 20 cột.
