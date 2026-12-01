<!-- [Vol. 1 | Book Page 298 | PDF Page 314] -->

### 2.2.6. Mảng và Danh sách trực giao

Một trong những sự tổng quát hóa đơn giản nhất của danh sách tuyến tính là một mảng thông tin hai chiều hoặc nhiều chiều hơn. Ví dụ, hãy xét trường hợp một ma trận $m \times n$

$$
\begin{pmatrix}
\texttt{A[}1, 1\texttt{]} & \texttt{A[}1, 2\texttt{]} & \dots & \texttt{A[}1, n\texttt{]} \\
\texttt{A[}2, 1\texttt{]} & \texttt{A[}2, 2\texttt{]} & \dots & \texttt{A[}2, n\texttt{]} \\
\vdots & \vdots & & \vdots \\
\texttt{A[}m, 1\texttt{]} & \texttt{A[}m, 2\texttt{]} & \dots & \texttt{A[}m, n\texttt{]}
\end{pmatrix}. \tag{1}
$$

<!-- [Vol. 1 | Book Page 299 | PDF Page 315] -->

Trong mảng hai chiều này, mỗi nút $\texttt{A[}j, k\texttt{]}$ thuộc về hai danh sách tuyến tính: danh sách “hàng $j$” $\texttt{A[}j, 1\texttt{]}, \texttt{A[}j, 2\texttt{]}, \dots, \texttt{A[}j, n\texttt{]}$ và danh sách “cột $k$” $\texttt{A[}1, k\texttt{]}, \texttt{A[}2, k\texttt{]}, \dots, \texttt{A[}m, k\texttt{]}$. Các danh sách hàng và cột trực giao này về cơ bản tạo nên cấu trúc hai chiều của một ma trận. Những nhận xét tương tự cũng áp dụng cho các mảng thông tin nhiều chiều hơn.

**Cấp phát tuần tự.** Khi một mảng được lưu trữ trong các ô nhớ *tuần tự*, bộ nhớ thường được cấp phát sao cho

$$
\texttt{LOC(A[J,K])} = a_0 + a_1 \texttt{J} + a_2 \texttt{K}, \tag{2}
$$

trong đó $a_0$, $a_1$ và $a_2$ là các hằng số. Hãy xét một trường hợp tổng quát hơn: Giả sử ta có một mảng bốn chiều với các phần tử một từ máy `Q[I,J,K,L]` cho $0 \le \texttt{I} \le 2$, $0 \le \texttt{J} \le 4$, $0 \le \texttt{K} \le 10$, $0 \le \texttt{L} \le 2$. Ta muốn cấp phát bộ nhớ sao cho

$$
\texttt{LOC(Q[I,J,K,L])} = a_0 + a_1 \texttt{I} + a_2 \texttt{J} + a_3 \texttt{K} + a_4 \texttt{L}. \tag{3}
$$

Điều này có nghĩa là một sự thay đổi trong `I`, `J`, `K` hoặc `L` sẽ dẫn đến một sự thay đổi dễ dàng tính toán được trong địa chỉ của `Q[I,J,K,L]`. Cách tự nhiên nhất (và được sử dụng phổ biến nhất) để cấp phát bộ nhớ là sắp xếp các phần tử mảng theo thứ tự từ điển của các chỉ số của chúng (bài tập 1.2.1–15(d)), đôi khi được gọi là “thứ tự ưu tiên hàng” (row major order):

$$
\begin{aligned}
\texttt{Q[0,0,0,0]},\ \texttt{Q[0,0,0,1]},\ \texttt{Q[0,0,0,2]},\ \texttt{Q[0,0,1,0]},\ \texttt{Q[0,0,1,1]},\ \dots, \\
\texttt{Q[0,0,10,2]},\ \texttt{Q[0,1,0,0]},\ \dots,\ \texttt{Q[0,4,10,2]},\ \texttt{Q[1,0,0,0]},\ \dots, \\
\texttt{Q[2,4,10,2]}.
\end{aligned}
$$

Dễ thấy rằng thứ tự này thỏa mãn các yêu cầu của (3), và ta có

$$
\texttt{LOC(Q[I,J,K,L])} = \texttt{LOC(Q[0,0,0,0])} + 165\texttt{I} + 33\texttt{J} + 3\texttt{K} + \texttt{L}. \tag{4}
$$

Tổng quát, cho một mảng $k$ chiều với các phần tử dài $c$ từ máy $\texttt{A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{]}$ với

$$
0 \le \texttt{I}_1 \le d_1, \quad 0 \le \texttt{I}_2 \le d_2, \quad \dots, \quad 0 \le \texttt{I}_k \le d_k,
$$

ta có thể lưu trữ nó trong bộ nhớ dưới dạng

$$
\begin{aligned}
\texttt{LOC(A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{])} \\
&= \texttt{LOC(A[0,0},\dots,\texttt{0])} + c(d_2 + 1)\dots(d_k + 1)\texttt{I}_1 + \dots + c(d_k + 1)\texttt{I}_{k-1} + c\texttt{I}_k \\
&= \texttt{LOC(A[0,0},\dots,\texttt{0])} + \sum_{1 \le r \le k} a_r \texttt{I}_r,
\end{aligned}
\tag{5}
$$

trong đó

$$
a_r = c \prod_{r < s \le k} (d_s + 1). \tag{6}
$$

Để thấy tại sao công thức này hoạt động, hãy nhận xét rằng $a_r$ là dung lượng bộ nhớ cần thiết để lưu trữ mảng con $\texttt{A[I}_1, \dots, \texttt{I}_r, \texttt{J}_{r+1}, \dots, \texttt{J}_k\texttt{]}$ nếu $\texttt{I}_1, \dots, \texttt{I}_r$ được giữ cố định còn $\texttt{J}_{r+1}, \dots, \texttt{J}_k$ biến thiên qua mọi giá trị $0 \le \texttt{J}_{r+1} \le d_{r+1}, \dots, 0 \le \texttt{J}_k \le d_k$; do đó theo bản chất của thứ tự từ điển, địa chỉ của $\texttt{A[I}_1, \dots, \texttt{I}_k\texttt{]}$ phải thay đổi đúng một lượng bằng bấy nhiêu khi $\texttt{I}_r$ thay đổi 1 đơn vị.

<!-- [Vol. 1 | Book Page 300 | PDF Page 316] -->

Các công thức (5) và (6) tương ứng với giá trị của số $\texttt{I}_1 \texttt{I}_2 \dots \texttt{I}_k$ trong một hệ đếm cơ số hỗn hợp. Ví dụ, nếu ta có mảng `TIME[W,D,H,M,S]` với $0 \le \texttt{W} < 4$, $0 \le \texttt{D} < 7$, $0 \le \texttt{H} < 24$, $0 \le \texttt{M} < 60$, và $0 \le \texttt{S} < 60$, thì địa chỉ của `TIME[W,D,H,M,S]` sẽ bằng địa chỉ của `TIME[0,0,0,0,0]` cộng với đại lượng “$\texttt{W}\text{ tuần} + \texttt{D}\text{ ngày} + \texttt{H}\text{ giờ} + \texttt{M}\text{ phút} + \texttt{S}\text{ giây}$” được quy đổi ra giây. Tất nhiên, phải là một ứng dụng cực kỳ cầu kỳ mới dùng đến một mảng có tới 2.419.200 phần tử.

Phương pháp thông thường để lưu trữ mảng nhìn chung phù hợp khi mảng có cấu trúc hình chữ nhật đầy đủ, nghĩa là mọi phần tử $\texttt{A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{]}$ đều hiện diện đối với các chỉ số nằm trong các miền độc lập $l_1 \le \texttt{I}_1 \le u_1$, $l_2 \le \texttt{I}_2 \le u_2$, $\dots$, $l_k \le \texttt{I}_k \le u_k$. Bài tập 2 chỉ ra cách điều chỉnh (5) và (6) cho trường hợp các cận dưới $(l_1, l_2, \dots, l_k)$ không phải là $(0, 0, \dots, 0)$.

Nhưng có rất nhiều tình huống mà trong đó một mảng không hoàn toàn có dạng hình chữ nhật. Phổ biến nhất là *ma trận tam giác*, nơi ta chỉ muốn lưu trữ các phần tử $\texttt{A[}j, k\texttt{]}$ với, chẳng hạn, $0 \le k \le j \le n$:

$$
\begin{pmatrix}
\texttt{A[0,0]} & & & \\
\texttt{A[1,0]} & \texttt{A[1,1]} & & \\
\vdots & \vdots & \ddots & \\
\texttt{A[}n,\texttt{0]} & \texttt{A[}n,\texttt{1]} & \dots & \texttt{A[}n, n\texttt{]}
\end{pmatrix}. \tag{7}
$$

Ta có thể biết rằng tất cả các phần tử khác đều bằng không, hoặc $\texttt{A[}j, k\texttt{]} = \texttt{A[}k, j\texttt{]}$, sao cho chỉ cần lưu trữ một nửa số giá trị. Nếu ta muốn lưu trữ ma trận tam giác dưới (7) trong $\frac{1}{2}(n + 1)(n + 2)$ vị trí bộ nhớ liên tiếp, ta buộc phải từ bỏ khả năng cấp phát tuyến tính như trong Công thức (2), nhưng bù lại ta có thể yêu cầu một cách bố trí cấp phát có dạng

$$
\texttt{LOC(A[J,K])} = a_0 + f_1(\texttt{J}) + f_2(\texttt{K}) \tag{8}
$$

trong đó $f_1$ và $f_2$ là các hàm một biến. (Hằng số $a_0$ có thể được gộp vào $f_1$ hoặc $f_2$ nếu muốn.) Khi việc định địa chỉ có dạng (8), một phần tử ngẫu nhiên $\texttt{A[}j, k\texttt{]}$ có thể được truy cập nhanh chóng nếu ta lưu giữ hai bảng phụ (khá ngắn) chứa các giá trị của $f_1$ và $f_2$; nhờ đó các hàm này chỉ cần được tính một lần duy nhất.

Hóa ra thứ tự từ điển của các chỉ số cho mảng (7) thỏa mãn điều kiện (8), và với các phần tử dài một từ máy, thực tế ta có công thức đơn giản

$$
\texttt{LOC(A[J,K])} = \texttt{LOC(A[0,0])} + \frac{\texttt{J}(\texttt{J} + 1)}{2} + \texttt{K}. \tag{9}
$$

Nhưng thực sự có một cách tốt hơn nhiều để lưu trữ các ma trận tam giác, nếu ta đủ may mắn có hai ma trận như vậy với cùng kích thước. Giả sử rằng ta muốn lưu trữ cả $\texttt{A[}j, k\texttt{]}$ lẫn $\texttt{B[}j, k\texttt{]}$ với $0 \le k \le j \le n$. Khi đó ta có thể ghép khít cả hai vào trong một ma trận duy nhất $\texttt{C[}j, k\texttt{]}$ với $0 \le j \le n$, $0 \le k \le n + 1$, bằng cách sử dụng quy ước

$$
\texttt{A[}j, k\texttt{]} = \texttt{C[}j, k\texttt{]}, \qquad \texttt{B[}j, k\texttt{]} = \texttt{C[}k, j + 1\texttt{]}. \tag{10}
$$

<!-- [Vol. 1 | Book Page 301 | PDF Page 317] -->

Như vậy

$$
\begin{pmatrix}
\texttt{C[0,0]} & \texttt{C[0,1]} & \texttt{C[0,2]} & \dots & \texttt{C[0,}n\texttt{+1]} \\
\texttt{C[1,0]} & \texttt{C[1,1]} & \texttt{C[1,2]} & \dots & \texttt{C[1,}n\texttt{+1]} \\
\vdots & & & & \vdots \\
\texttt{C[}n,\texttt{0]} & \texttt{C[}n,\texttt{1]} & \texttt{C[}n,\texttt{2]} & \dots & \texttt{C[}n, n\texttt{+1]}
\end{pmatrix}
\equiv
\begin{pmatrix}
\texttt{A[0,0]} & \texttt{B[0,0]} & \texttt{B[1,0]} & \dots & \texttt{B[}n,\texttt{0]} \\
\texttt{A[1,0]} & \texttt{A[1,1]} & \texttt{B[1,1]} & \dots & \texttt{B[}n,\texttt{1]} \\
\vdots & & & & \vdots \\
\texttt{A[}n,\texttt{0]} & \texttt{A[}n,\texttt{1]} & \texttt{A[}n,\texttt{2]} & \dots & \texttt{B[}n, n\texttt{]}
\end{pmatrix}.
$$

Hai ma trận tam giác được đóng gói khít khao cùng nhau trong phạm vi không gian gồm $(n + 1)(n + 2)$ ô nhớ, và ta có được cách định địa chỉ tuyến tính như trong (2).

Sự tổng quát hóa của các ma trận tam giác lên các chiều cao hơn được gọi là *mảng tứ diện* (tetrahedral array). Chủ đề thú vị này là đối tượng của các bài tập từ 6 đến 8.

Để xem một ví dụ về các kỹ thuật lập trình điển hình dùng cho các mảng được lưu trữ tuần tự, hãy xem bài tập 1.3.2–10 và hai lời giải được đưa ra cho bài tập đó. Các kỹ thuật cơ bản để duyệt hiệu quả các hàng và các cột, cũng như việc sử dụng các ngăn xếp tuần tự, đặc biệt đáng chú ý trong các chương trình đó.

**Cấp phát liên kết.** Cấp phát bộ nhớ liên kết cũng áp dụng cho các mảng thông tin nhiều chiều một cách tự nhiên. Nhìn chung, các nút của chúng ta có thể chứa $k$ trường liên kết, mỗi trường cho một danh sách mà nút đó thuộc về. Việc sử dụng bộ nhớ liên kết thường dành cho các trường hợp mà các mảng không mang tính chất hình chữ nhật chặt chẽ.

![Hình 13. Mỗi nút nằm trong bốn danh sách khác nhau.](../../assets/vol1/fig_02_13_four_lists.png)

**Hình 13.** Mỗi nút nằm trong bốn danh sách khác nhau.

Ví dụ, ta có thể có một danh sách mà trong đó mỗi nút đại diện cho một người, với bốn trường liên kết: `SEX` (giới tính), `AGE` (tuổi), `EYES` (màu mắt), và `HAIR` (màu tóc). Trong trường `EYES`, ta liên kết tất cả các nút có cùng màu mắt lại với nhau, v.v. (Xem Hình 13.) Thật dễ hình dung các thuật toán hiệu quả để chèn thêm người mới vào danh sách; tuy nhiên, việc xóa sẽ chậm hơn nhiều, trừ khi ta sử dụng liên kết kép. Ta cũng có thể nghĩ ra các thuật toán với mức độ hiệu quả khác nhau để thực hiện những việc như “Tìm tất cả phụ nữ tóc vàng mắt xanh ở độ tuổi từ 21 đến 23”; xem bài tập 9 và 10. Các bài toán mà trong đó mỗi nút của một danh sách phải đồng thời cư trú trong nhiều loại danh sách khác nhau phát sinh khá thường xuyên; quả thực, mô phỏng hệ thống thang máy được mô tả trong mục trước có các nút đồng thời nằm trong cả danh sách `QUEUE` lẫn danh sách `WAIT`.

<!-- [Vol. 1 | Book Page 302 | PDF Page 318] -->

Để làm một ví dụ chi tiết về việc sử dụng cấp phát liên kết cho các danh sách trực giao, chúng ta sẽ xét trường hợp các *ma trận thưa* (tức là các ma trận cấp lớn mà trong đó hầu hết các phần tử đều bằng không). Mục tiêu là thao tác trên các ma trận này cứ như thể toàn bộ ma trận đều hiện diện, nhưng tiết kiệm được một lượng lớn thời gian và không gian bởi vì các phần tử bằng không không cần phải được biểu diễn. Một cách để làm điều này, hướng tới việc tham chiếu ngẫu nhiên tới các phần tử của ma trận, là sử dụng các phương pháp lưu trữ và truy xuất của Chương 6 để tìm $\texttt{A[}j, k\texttt{]}$ từ khóa “$[j, k]$”; tuy nhiên, có một cách khác để xử lý các ma trận thưa thường được ưa chuộng hơn vì nó phản ánh cấu trúc ma trận một cách thích hợp hơn, và đây là phương pháp mà chúng ta sẽ thảo luận tại đây.

Cách biểu diễn mà chúng ta sẽ thảo luận bao gồm các danh sách liên kết vòng cho mỗi hàng và mỗi cột. Mỗi nút của ma trận chứa ba từ máy và năm trường:

$$
\begin{array}{|c|c|c|c|c|}
\hline
\multicolumn{3}{|c|}{\texttt{ROW}} & \multicolumn{2}{c|}{\texttt{UP}} \\
\hline
\multicolumn{3}{|c|}{\texttt{COL}} & \multicolumn{2}{c|}{\texttt{LEFT}} \\
\hline
\multicolumn{5}{|c|}{\texttt{VAL}} \\
\hline
\end{array}
\tag{11}
$$

Ở đây `ROW` và `COL` là các chỉ số hàng và cột của nút; `VAL` là giá trị được lưu trữ tại phần đó của ma trận; `LEFT` và `UP` lần lượt là các liên kết trỏ tới phần tử khác không tiếp theo ở bên trái trong hàng, hoặc ở phía trên trong cột. Có các nút đầu danh sách đặc biệt, $\texttt{BASEROW[}i\texttt{]}$ và $\texttt{BASECOL[}j\texttt{]}$, cho mỗi hàng và mỗi cột. Các nút này được nhận diện bởi

$$
\texttt{COL(LOC(BASEROW[}i\texttt{]))} < 0 \qquad \text{và} \qquad \texttt{ROW(LOC(BASECOL[}j\texttt{]))} < 0.
$$

Như thường lệ trong một danh sách vòng, liên kết `LEFT` trong $\texttt{BASEROW[}i\texttt{]}$ là địa chỉ của giá trị ngoài cùng bên phải trong hàng đó, và `UP` trong $\texttt{BASECOL[}j\texttt{]}$ trỏ tới giá trị dưới cùng trong cột đó. Ví dụ, ma trận

$$
\begin{pmatrix}
50 & 0 & 0 & 0 \\
10 & 0 & 20 & 0 \\
0 & 0 & 0 & 0 \\
-30 & 0 & -60 & 5
\end{pmatrix} \tag{12}
$$

sẽ được biểu diễn như minh họa trong Hình 14.

Nếu sử dụng cấp phát bộ nhớ tuần tự, một ma trận $200 \times 200$ sẽ chiếm 40000 từ máy, và con số này lớn hơn dung lượng bộ nhớ mà nhiều máy tính trước đây từng có; nhưng một ma trận $200 \times 200$ đủ thưa có thể được biểu diễn như trên ngay cả trong bộ nhớ 4000 từ máy của `MIX`. (Xem bài tập 11.) Lượng thời gian cần thiết để truy cập một phần tử ngẫu nhiên $\texttt{A[}j, k\texttt{]}$ cũng khá hợp lý, *nếu* chỉ có ít phần tử trên mỗi hàng hoặc mỗi cột; và vì hầu hết các thuật toán ma trận đều tiến hành bằng cách đi tuần tự qua ma trận thay vì truy cập các phần tử một cách ngẫu nhiên, nên cách biểu diễn liên kết này thường hoạt động nhanh hơn so với cách biểu diễn tuần tự.

Để làm ví dụ điển hình cho một thuật toán không tầm thường xử lý các ma trận thưa dưới dạng này, chúng ta sẽ xét phép toán *bước xoay* (pivot step), vốn là một phần quan trọng của các thuật toán giải hệ phương trình tuyến tính, nghịch đảo ma trận, và

<!-- [Vol. 1 | Book Page 303 | PDF Page 319] -->

![Hình 14. Biểu diễn của ma trận (12)](../../assets/vol1/fig_02_14_sparse_matrix.png)

**Hình 14.** Biểu diễn của ma trận (12), với các nút có định dạng $\begin{array}{|c|c|c|c|} \hline \multicolumn{2}{|c|}{\texttt{LEFT}} & \multicolumn{2}{c|}{\texttt{UP}} \\ \hline \texttt{ROW} & \texttt{COL} & \multicolumn{2}{c|}{\texttt{VAL}} \\ \hline \end{array}$ . Các đầu danh sách xuất hiện ở bên trái và ở phía trên.

giải các bài toán quy hoạch tuyến tính bằng phương pháp đơn hình (simplex method). Một bước xoay là phép biến đổi ma trận sau đây:

$$
\begin{array}{c@{\qquad}c}
\text{Trước bước xoay} & \text{Sau bước xoay} \\[6pt]
\begin{array}{r@{\quad}c}
& \begin{array}{cc} \text{Cột} & \begin{array}{c}\text{Cột}\\\text{khác}\end{array} \\ \text{xoay} & \text{bất kỳ} \end{array} \\
\begin{array}{r}
\\
\text{Hàng xoay} \\
\\
\text{Hàng khác bất kỳ} \\
\\
\end{array} &
\left(\begin{array}{ccccc}
& \vdots & & \vdots & \\
\cdots & a & \cdots & b & \cdots \\
& \vdots & & \vdots & \\
\cdots & c & \cdots & d & \cdots \\
& \vdots & & \vdots &
\end{array}\right),
\end{array} &
\begin{array}{c}
\begin{array}{c@{\qquad}c} \text{Cột} & \begin{array}{c}\text{Cột}\\\text{khác}\end{array} \\ \text{xoay} & \text{bất kỳ} \end{array} \\
\left(\begin{array}{ccccc}
& \vdots & & \vdots & \\
\cdots & 1/a & \cdots & b/a & \cdots \\
& \vdots & & \vdots & \\
\cdots & -c/a & \cdots & d - bc/a & \cdots \\
& \vdots & & \vdots &
\end{array}\right)
\end{array}
\end{array}
\tag{13}
$$

Ta giả thiết rằng *phần tử xoay* (pivot element), $a$, khác không. Ví dụ, một bước xoay áp dụng cho ma trận (12), lấy phần tử 10 ở hàng 2 cột 1 làm phần tử xoay, sẽ dẫn đến

$$
\begin{pmatrix}
-5 & 0 & -100 & 0 \\
0.1 & 0 & 2 & 0 \\
0 & 0 & 0 & 0 \\
3 & 0 & 0 & 5
\end{pmatrix}. \tag{14}
$$

<!-- [Vol. 1 | Book Page 304 | PDF Page 320] -->

Mục tiêu của chúng ta là thiết kế một thuật toán thực hiện phép toán xoay này trên các ma trận thưa được biểu diễn như trong Hình 14. Rõ ràng là phép biến đổi (13) chỉ làm ảnh hưởng tới những hàng của ma trận có phần tử khác không trong cột xoay, và chỉ làm ảnh hưởng tới những cột có phần tử khác không trong hàng xoay.

Thuật toán xoay xét về nhiều mặt là một ứng dụng trực tiếp của các kỹ thuật liên kết mà chúng ta đã thảo luận; nói riêng, nó mang nhiều nét tương đồng mạnh mẽ với Thuật toán 2.2.4A để cộng hai đa thức. Tuy nhiên, có hai điều làm cho bài toán trở nên hơi lắt léo một chút: Nếu trong (13) ta có $b \ne 0$ và $c \ne 0$ nhưng $d = 0$, thì biểu diễn ma trận thưa không có nút nào cho $d$ và ta phải chèn thêm một nút mới; còn nếu $b \ne 0$, $c \ne 0$, $d \ne 0$, nhưng $d - bc/a = 0$, thì ta phải xóa bỏ nút vốn có ở đó trước đây. Các phép toán chèn và xóa này trong mảng hai chiều thú vị hơn so với trường hợp một chiều; để thực hiện chúng, ta phải biết những liên kết nào bị ảnh hưởng. Thuật toán của chúng ta xử lý các hàng của ma trận lần lượt từ dưới lên trên. Khả năng chèn và xóa hiệu quả gắn liền với việc đưa vào một tập hợp các biến con trỏ $\texttt{PTR[}j\texttt{]}$, mỗi biến cho một cột được xét; các biến này duyệt các cột theo chiều đi lên, mang lại cho ta khả năng cập nhật các liên kết thích hợp ở cả hai chiều.

**Thuật toán S** (*Bước xoay trong một ma trận thưa*). Cho một ma trận được biểu diễn như trong Hình 14, ta thực hiện phép toán xoay (13). Giả sử rằng `PIVOT` là một biến liên kết trỏ tới phần tử xoay. Thuật toán sử dụng một bảng phụ gồm các biến liên kết $\texttt{PTR[}j\texttt{]}$, mỗi biến cho một cột của ma trận. Biến `ALPHA` và trường `VAL` của mỗi nút được giả thiết là các đại lượng dấu phẩy động hoặc hữu tỉ, trong khi mọi thứ khác trong thuật toán này đều mang giá trị nguyên.

- **S1.** [Khởi tạo.] Đặt $\texttt{ALPHA} \leftarrow 1.0/\texttt{VAL(PIVOT)}$, $\texttt{VAL(PIVOT)} \leftarrow 1.0$, và

$$
\begin{aligned}
\texttt{I0} &\leftarrow \texttt{ROW(PIVOT)}, & \texttt{P0} &\leftarrow \texttt{LOC(BASEROW[I0])}; \\
\texttt{J0} &\leftarrow \texttt{COL(PIVOT)}, & \texttt{Q0} &\leftarrow \texttt{LOC(BASECOL[J0])}.
\end{aligned}
$$

- **S2.** [Xử lý hàng xoay.] Đặt $\texttt{P0} \leftarrow \texttt{LEFT(P0)}$, $\texttt{J} \leftarrow \texttt{COL(P0)}$. Nếu $\texttt{J} < 0$, chuyển sang bước S3 (hàng xoay đã được duyệt xong). Ngược lại, đặt $\texttt{PTR[J]} \leftarrow \texttt{LOC(BASECOL[J])}$ và $\texttt{VAL(P0)} \leftarrow \texttt{ALPHA} \times \texttt{VAL(P0)}$, rồi lặp lại bước S2.

- **S3.** [Tìm hàng mới.] Đặt $\texttt{Q0} \leftarrow \texttt{UP(Q0)}$. (Phần còn lại của thuật toán xử lý lần lượt từng hàng, từ dưới lên trên, mà tại đó có một phần tử nằm trong cột xoay.) Đặt $\texttt{I} \leftarrow \texttt{ROW(Q0)}$. Nếu $\texttt{I} < 0$, thuật toán kết thúc. Nếu $\texttt{I} = \texttt{I0}$, lặp lại bước S3 (ta đã làm xong hàng xoay rồi). Ngược lại, đặt $\texttt{P} \leftarrow \texttt{LOC(BASEROW[I])}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$. (Hai con trỏ `P` và `P1` bây giờ sẽ tiến dọc theo hàng `I` từ phải sang trái, khi `P0` di chuyển đồng bộ dọc theo hàng `I0`; Thuật toán 2.2.4A hoàn toàn tương tự. Ta có $\texttt{P0} = \texttt{LOC(BASEROW[I0])}$ tại thời điểm này.)

- **S4.** [Tìm cột mới.] Đặt $\texttt{P0} \leftarrow \texttt{LEFT(P0)}$, $\texttt{J} \leftarrow \texttt{COL(P0)}$. Nếu $\texttt{J} < 0$, đặt $\texttt{VAL(Q0)} \leftarrow -\texttt{ALPHA} \times \texttt{VAL(Q0)}$ và quay lại S3. Nếu $\texttt{J} = \texttt{J0}$, lặp lại bước S4. (Như vậy ta xử lý phần tử thuộc cột xoay trong hàng `I` *sau khi* tất cả các phần tử cột khác đã được xử lý xong; lý do là vì $\texttt{VAL(Q0)}$ cần được dùng trong bước S7.)

<!-- [Vol. 1 | Book Page 305 | PDF Page 321] -->

- **S5.** [Tìm phần tử `I`, `J`.] Nếu $\texttt{COL(P1)} > \texttt{J}$, đặt $\texttt{P} \leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$, và lặp lại bước S5. Nếu $\texttt{COL(P1)} = \texttt{J}$, chuyển tới bước S7. Ngược lại, chuyển tới bước S6 (ta cần chèn một phần tử mới vào cột `J` của hàng `I`).

- **S6.** [Chèn phần tử `I`, `J`.] Nếu $\texttt{ROW(UP(PTR[J]))} > \texttt{I}$, đặt $\texttt{PTR[J]} \leftarrow \texttt{UP(PTR[J])}$, và lặp lại bước S6. (Ngược lại, ta sẽ có $\texttt{ROW(UP(PTR[J]))} < \texttt{I}$; phần tử mới sẽ được chèn ngay phía trên $\texttt{NODE(PTR[J])}$ theo chiều dọc, và ngay bên trái $\texttt{NODE(P)}$ theo chiều ngang.) Ngược lại, đặt $\texttt{X} \Leftarrow \texttt{AVAIL}$, $\texttt{VAL(X)} \leftarrow 0$, $\texttt{ROW(X)} \leftarrow \texttt{I}$, $\texttt{COL(X)} \leftarrow \texttt{J}$, $\texttt{LEFT(X)} \leftarrow \texttt{P1}$, $\texttt{UP(X)} \leftarrow \texttt{UP(PTR[J])}$, $\texttt{LEFT(P)} \leftarrow \texttt{X}$, $\texttt{UP(PTR[J])} \leftarrow \texttt{X}$, $\texttt{P1} \leftarrow \texttt{X}$.

- **S7.** [Xoay.] Đặt $\texttt{VAL(P1)} \leftarrow \texttt{VAL(P1)} - \texttt{VAL(Q0)} \times \texttt{VAL(P0)}$. Bây giờ nếu $\texttt{VAL(P1)} = 0$, chuyển tới S8. (*Ghi chú:* Khi sử dụng số học dấu phẩy động, phép kiểm tra “$\texttt{VAL(P1)} = 0$” này cần được thay thế bằng “$|\texttt{VAL(P1)}| < \texttt{EPSILON}$” hoặc tốt hơn nữa là bằng điều kiện “hầu hết các chữ số có nghĩa của $\texttt{VAL(P1)}$ đã bị mất đi trong phép trừ.”) Ngược lại, đặt $\texttt{PTR[J]} \leftarrow \texttt{P1}$, $\texttt{P} \leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$, và quay lại S4.

- **S8.** [Xóa phần tử `I`, `J`.] Nếu $\texttt{UP(PTR[J])} \ne \texttt{P1}$ (hoặc, về cơ bản là cùng một điều, nếu $\texttt{ROW(UP(PTR[J]))} > \texttt{I}$), đặt $\texttt{PTR[J]} \leftarrow \texttt{UP(PTR[J])}$ và lặp lại bước S8; ngược lại, đặt $\texttt{UP(PTR[J])} \leftarrow \texttt{UP(P1)}$, $\texttt{LEFT(P)} \leftarrow \texttt{LEFT(P1)}$, $\texttt{AVAIL} \Leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$. Quay lại S4. $\blacksquare$

Việc lập trình thuật toán này được để lại như một bài tập rất bổ ích cho độc giả (xem bài tập 15). Đáng chỉ ra ở đây là ta chỉ cần cấp phát một từ máy bộ nhớ cho mỗi nút $\texttt{BASEROW[}i\texttt{]}$, $\texttt{BASECOL[}j\texttt{]}$, bởi vì hầu hết các trường của chúng đều không có ý nghĩa. (Xem các vùng tô xám trong Hình 14, và xem chương trình của Mục 2.2.5.) Hơn nữa, giá trị $-\texttt{PTR[}j\texttt{]}$ có thể được lưu trữ ngay tại $\texttt{ROW(LOC(BASECOL[}j\texttt{]))}$ để tiết kiệm thêm không gian lưu trữ. Thời gian chạy của Thuật toán S xấp xỉ tỷ lệ thuận với số lượng phần tử ma trận bị ảnh hưởng bởi phép toán xoay.

Cách biểu diễn các ma trận thưa thông qua các danh sách vòng trực giao này mang tính minh họa rất tốt, nhưng các nhà giải tích số đã phát triển những phương pháp tốt hơn. Xem Fred G. Gustavson, *ACM Trans. on Math. Software* **4** (1978), 250–269; xem thêm các thuật toán đồ thị và mạng trong Chương 7.

### BÀI TẬP

**1.** $[17]$ Hãy đưa ra công thức cho $\texttt{LOC(A[J,K])}$ nếu `A` là ma trận của (1), và nếu mỗi nút của mảng dài hai từ máy, giả sử rằng các nút được lưu trữ liên tiếp theo thứ tự từ điển của các chỉ số.

► **2.** $[21]$ Công thức (6) đã được thiết lập dựa trên giả thiết $0 \le \texttt{I}_r \le d_r$ với $1 \le r \le k$; hãy đưa ra một công thức tổng quát áp dụng cho trường hợp $l_r \le \texttt{I} \le u_r$, trong đó $l_r$ và $u_r$ là các cận dưới và cận trên bất kỳ của từng chiều.

**3.** $[21]$ Nội dung bài học xét các ma trận tam giác dưới $\texttt{A[}j, k\texttt{]}$ với $0 \le k \le j \le n$. Làm thế nào để dễ dàng sửa đổi phần thảo luận về các ma trận như vậy cho trường hợp các chỉ số bắt đầu từ 1 thay vì 0, tức là $1 \le k \le j \le n$?

**4.** $[22]$ Hãy chứng tỏ rằng nếu ta lưu trữ mảng tam giác *trên* $\texttt{A[}j, k\texttt{]}$ với $0 \le j \le k \le n$ theo thứ tự từ điển của các chỉ số, thì việc cấp phát thỏa mãn điều kiện của Công thức (8). Hãy tìm một công thức cho $\texttt{LOC(A[J,K])}$ theo nghĩa này.

<!-- [Vol. 1 | Book Page 306 | PDF Page 322] -->

**5.** $[20]$ Hãy chứng tỏ rằng ta có thể đưa giá trị của `A[J,K]` vào thanh ghi A chỉ trong một lệnh `MIX`, bằng cách sử dụng tính năng định địa chỉ gián tiếp của bài tập 2.2.2–3, ngay cả khi `A` là một ma trận *tam giác* như trong (9). (Giả sử rằng các giá trị của `J` và `K` đang nằm trong các thanh ghi chỉ số.)

► **6.** $[M24]$ Xét các “mảng tứ diện” $\texttt{A[}i, j, k\texttt{]}$, $\texttt{B[}i, j, k\texttt{]}$, trong đó $0 \le k \le j \le i \le n$ trong `A`, và $0 \le i \le j \le k \le n$ trong `B`. Giả sử rằng cả hai mảng này đều được lưu trữ trong các ô nhớ liên tiếp theo thứ tự từ điển của các chỉ số; hãy chứng tỏ rằng $\texttt{LOC(A[I,J,K])} = a_0 + f_1(\texttt{I}) + f_2(\texttt{J}) + f_3(\texttt{K})$ đối với các hàm $f_1$, $f_2$, $f_3$ nào đó. Liệu $\texttt{LOC(B[I,J,K])}$ có thể được biểu diễn theo cách tương tự hay không?

**7.** $[M23]$ Hãy tìm một công thức tổng quát để cấp phát bộ nhớ cho mảng tứ diện $k$ chiều $\texttt{A[}i_1, i_2, \dots, i_k\texttt{]}$, trong đó $0 \le i_k \le \dots \le i_2 \le i_1 \le n$.

**8.** $[33]$ (P. Wegner.) Giả sử ta có sáu mảng tứ diện `A[I,J,K]`, `B[I,J,K]`, `C[I,J,K]`, `D[I,J,K]`, `E[I,J,K]`, và `F[I,J,K]` cần lưu trữ trong bộ nhớ, trong đó $0 \le \texttt{K} \le \texttt{J} \le \texttt{I} \le n$. Có cách nào gọn đẹp để thực hiện việc này, tương tự như (10) trong trường hợp hai chiều hay không?

**9.** $[22]$ Giả sử một bảng, giống như bảng được chỉ ra trong Hình 13 nhưng lớn hơn nhiều, đã được thiết lập sao cho mọi liên kết đều đi theo cùng một chiều như minh họa ở đó (cụ thể là $\texttt{LINK(X)} < \texttt{X}$ đối với mọi nút và liên kết). Hãy thiết kế một thuật toán tìm địa chỉ của tất cả phụ nữ tóc vàng mắt xanh ở độ tuổi từ 21 đến 23, bằng cách đi qua các trường liên kết khác nhau sao cho khi hoàn tất thuật toán, mỗi danh sách trong số các danh sách `FEMALE`, `A21`, `A22`, `A23`, `BLOND` và `BLUE` được duyệt qua nhiều nhất một lần.

**10.** $[26]$ Bạn có thể nghĩ ra một cách tốt hơn để tổ chức một bảng nhân sự sao cho các phép tìm kiếm như mô tả ở bài tập trước trở nên hiệu quả hơn không? (Câu trả lời cho bài tập này *không* chỉ đơn thuần là “có” hoặc “không.”)

**11.** $[11]$ Giả sử rằng ta có một ma trận $200 \times 200$ mà trong đó có nhiều nhất bốn phần tử khác không trên mỗi hàng. Cần bao nhiêu bộ nhớ để biểu diễn ma trận này như trong Hình 14, nếu ta sử dụng ba từ máy cho mỗi nút ngoại trừ các đầu danh sách chỉ dùng một từ máy?

► **12.** $[20]$ `VAL(Q0)`, `VAL(P0)` và `VAL(P1)` ở đầu bước S7 là gì, xét theo các ký hiệu $a$, $b$, $c$, $d$ được dùng trong (13)?

► **13.** $[22]$ Tại sao các danh sách vòng lại được sử dụng trong Hình 14 thay vì các danh sách tuyến tính thẳng? Liệu Thuật toán S có thể được viết lại sao cho không sử dụng tới liên kết vòng hay không?

**14.** $[22]$ Thuật toán S thực sự tiết kiệm thời gian xoay trong một ma trận thưa, bởi vì nó tránh phải xét đến những cột mà tại đó hàng xoay có phần tử bằng không. Hãy chứng tỏ rằng sự tiết kiệm thời gian chạy này cũng có thể đạt được trong một ma trận thưa lớn được lưu trữ tuần tự, với sự trợ giúp của một bảng phụ $\texttt{LINK[}j\texttt{]}$, $1 \le j \le n$.

► **15.** $[29]$ Hãy viết một chương trình `MIXAL` cho Thuật toán S. Giả sử rằng trường `VAL` là một số dấu phẩy động, và các toán tử số học dấu phẩy động `FADD`, `FSUB`, `FMUL`, và `FDIV` của `MIX` có thể được sử dụng cho các phép toán trên trường này. Để đơn giản, giả sử rằng `FADD` và `FSUB` trả về kết quả bằng không khi các toán hạng được cộng hoặc trừ làm triệt tiêu hầu hết các chữ số có nghĩa, sao cho phép kiểm tra “$\texttt{VAL(P1)} = 0$” có thể được sử dụng một cách an toàn ở bước S7. Các phép toán dấu phẩy động chỉ sử dụng $\text{rA}$, không dùng $\text{rX}$.

**16.** $[25]$ Hãy thiết kế một thuật toán để *sao chép* một ma trận thưa. (Nói cách khác, thuật toán phải tạo ra hai biểu diễn phân biệt của một ma trận trong bộ nhớ, có dạng như Hình 14, khi ban đầu chỉ được cho một biểu diễn như vậy.)

**17.** $[26]$ Hãy thiết kế một thuật toán để *nhân* hai ma trận thưa; cho hai ma trận `A` và `B`, hãy lập một ma trận mới `C`, trong đó $\texttt{C[}i, j\texttt{]} = \sum_k \texttt{A[}i, k\texttt{]}\texttt{B[}k, j\texttt{]}$. Hai ma trận đầu vào và ma trận đầu ra đều phải được biểu diễn như trong Hình 14.

<!-- [Vol. 1 | Book Page 307 | PDF Page 323] -->

**18.** $[22]$ Thuật toán sau đây thay thế một ma trận bằng nghịch đảo của ma trận đó, giả sử rằng các phần tử là $\texttt{A[}i, j\texttt{]}$, với $1 \le i, j \le n$:
- i) Với $k = 1, 2, \dots, n$, thực hiện như sau: Tìm kiếm trên hàng $k$ ở tất cả các cột chưa từng được dùng làm cột xoay, để tìm một phần tử có giá trị tuyệt đối lớn nhất; đặt $\texttt{C[}k\texttt{]}$ bằng cột mà tại đó tìm thấy phần tử này, và thực hiện một bước xoay lấy phần tử này làm phần tử xoay. (Nếu tất cả các phần tử như vậy đều bằng không, ma trận là suy biến và không có nghịch đảo.)
- ii) Hoán vị các hàng và các cột sao cho hàng vốn là hàng $k$ trở thành hàng $\texttt{C[}k\texttt{]}$, và cột vốn là cột $\texttt{C[}k\texttt{]}$ trở thành cột $k$.

Yêu cầu trong bài tập này là sử dụng thuật toán đã nêu để nghịch đảo ma trận

$$
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 2 \\
0 & 0 & 1
\end{pmatrix}
$$

bằng cách tính tay.

**19.** $[31]$ Hãy sửa đổi thuật toán được mô tả ở bài tập 18 sao cho nó thu được nghịch đảo của một ma trận thưa được biểu diễn dưới dạng của Hình 14. Hãy đặc biệt chú ý đến việc làm cho các phép toán hoán vị hàng và cột của bước (ii) đạt hiệu quả cao.

**20.** $[20]$ Một *ma trận ba đường chéo* (tridiagonal matrix) có các phần tử $a_{ij}$ bằng không ngoại trừ khi $|i - j| \le 1$, với $1 \le i, j \le n$. Hãy chứng tỏ rằng tồn tại một hàm cấp phát có dạng

$$
\texttt{LOC(A[I,J])} = a_0 + a_1 \texttt{I} + a_2 \texttt{J}, \qquad |\texttt{I} - \texttt{J}| \le 1,
$$

biểu diễn toàn bộ các phần tử có liên quan của một ma trận ba đường chéo trong $(3n - 2)$ ô nhớ liên tiếp.

**21.** $[20]$ Hãy đề xuất một hàm cấp phát bộ nhớ cho các ma trận $n \times n$ trong đó $n$ biến thiên. Các phần tử `A[I,J]` với $1 \le \texttt{I}, \texttt{J} \le n$ phải chiếm $n^2$ ô nhớ liên tiếp, bất kể giá trị của $n$ là bao nhiêu.

**22.** $[M25]$ (P. Chowla, 1961.) Hãy tìm một đa thức $p(i_1, \dots, i_k)$ nhận mỗi giá trị nguyên không âm đúng một lần khi các chỉ số $(i_1, \dots, i_k)$ chạy qua toàn bộ các vectơ nguyên không âm $k$ chiều, kèm theo tính chất bổ sung là $i_1 + \dots + i_k < j_1 + \dots + j_k$ kéo theo $p(i_1, \dots, i_k) < p(j_1, \dots, j_k)$.

**23.** $[23]$ Một *ma trận khả mở rộng* (extendible matrix) ban đầu có kích thước $1 \times 1$, sau đó nó phát triển từ kích thước $m \times n$ lên kích thước $(m + 1) \times n$ hoặc $m \times (n + 1)$ bằng cách thêm vào một hàng mới hoặc một cột mới. Hãy chứng tỏ rằng một ma trận như vậy có thể được gán một hàm cấp phát đơn giản mà trong đó các phần tử `A[I,J]` chiếm $mn$ ô nhớ liên tiếp, với $0 \le \texttt{I} < m$ và $0 \le \texttt{J} < n$; không có phần tử nào thay đổi vị trí khi ma trận phát triển.

► **24.** $[25]$ (*Mẹo mảng thưa.*) Giả sử bạn muốn sử dụng một mảng lớn để truy cập ngẫu nhiên, mặc dù thực tế bạn sẽ không tham chiếu tới quá nhiều phần tử của nó. Bạn muốn $\texttt{A[}k\texttt{]}$ bằng không trong lần đầu tiên bạn truy cập nó, nhưng bạn lại không muốn tốn thời gian đặt mọi ô nhớ về không. Hãy giải thích làm thế nào để có thể đọc và ghi bất kỳ phần tử mong muốn nào $\texttt{A[}k\texttt{]}$ một cách đáng tin cậy khi biết $k$, mà không giả định bất cứ điều gì về nội dung bộ nhớ ban đầu thực tế, bằng cách chỉ thực hiện thêm một số lượng nhỏ cố định các phép toán phụ cho mỗi lần truy cập mảng.
