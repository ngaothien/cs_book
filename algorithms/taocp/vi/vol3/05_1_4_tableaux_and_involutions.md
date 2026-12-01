<!-- [Vol. 3 | Book Page 47 | PDF Page 58] -->

## \*5.1.4. Bảng và Phép đối hợp

Để hoàn tất cuộc khảo sát của chúng ta về các tính chất tổ hợp của các hoán vị, chúng ta sẽ thảo luận một số mối liên hệ đáng kinh ngạc gắn kết các hoán vị với các mảng số nguyên được gọi là bảng (tableau). Một *bảng Young có hình dạng* $(n_1, n_2, \ldots, n_m)$, trong đó $n_1 \ge n_2 \ge \cdots \ge n_m > 0$, là một cách sắp xếp $n_1 + n_2 + \cdots + n_m$ số nguyên phân biệt trong một mảng gồm các hàng được căn lề trái, với $n_i$ phần tử ở hàng $i$, sao cho các phần tử của mỗi hàng theo thứ tự tăng dần từ trái sang phải, và các phần tử của mỗi cột tăng dần từ trên xuống dưới. Ví dụ,

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 2 & 5 & 9 & 10 & 15 \\
\hline
3 & 6 & 7 & 13 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 8 & 12 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
11 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{1}$$

<!-- [Vol. 3 | Book Page 48 | PDF Page 59] -->

là một bảng Young có hình dạng $(6, 4, 4, 1)$. Những cách sắp xếp như vậy đã được Alfred Young giới thiệu như một công cụ hỗ trợ nghiên cứu các biểu diễn ma trận của các hoán vị [xem *Proc. London Math. Soc.* (2) **28** (1928), 255–292; Bruce E. Sagan, *The Symmetric Group* (Pacific Grove, Calif.: Wadsworth & Brooks/Cole, 1991)]. Để cho đơn giản, chúng ta sẽ chỉ nói "bảng" (tableau) thay vì "bảng Young".

Một *phép đối hợp* (involution) là một hoán vị mà chính nó là nghịch đảo của nó. Ví dụ, có mười phép đối hợp của $\{1, 2, 3, 4\}$,

$$\begin{gathered}
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 1 & 3 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 2 & 1 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 2 & 3 & 1 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 3 & 2 & 4 \end{pmatrix} \\[6pt]
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 4 & 3 & 2 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 4 & 3 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 1 & 4 & 3 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 4 & 1 & 2 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 3 & 2 & 1 \end{pmatrix}
\end{gathered} \tag{2}$$

Thuật ngữ "phép đối hợp" bắt nguồn từ các bài toán hình học cổ điển; các phép đối hợp theo nghĩa tổng quát được xét ở đây lần đầu tiên được nghiên cứu bởi H. A. Rothe khi ông đưa ra khái niệm hoán vị nghịch đảo (xem Mục 5.1.1).

Có vẻ kỳ lạ khi chúng ta lại thảo luận cả bảng lẫn phép đối hợp cùng một lúc, nhưng có một mối liên hệ phi thường giữa hai khái niệm bề ngoài dường như không liên quan này: *Số lượng phép đối hợp của $\{1, 2, \ldots, n\}$ đúng bằng số lượng bảng có thể được tạo thành từ các phần tử $\{1, 2, \ldots, n\}$.* Ví dụ, có đúng mười bảng có thể được tạo thành từ $\{1, 2, 3, 4\}$, cụ thể là:

$$\begin{gathered}
\begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 3 & 4 \\
\hline
2 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 4 \\
\hline
2 & \multicolumn{1}{c}{} \\
\cline{1-1}
3 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 3 \\
\hline
2 & \multicolumn{1}{c}{} \\
\cline{1-1}
4 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 2 & 4 \\
\hline
3 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \\[8pt]
\begin{array}{|c|c|}
\hline
1 & 2 \\
\hline
3 & \multicolumn{1}{c}{} \\
\cline{1-1}
4 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 2 & 3 \\
\hline
4 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 3 \\
\hline
2 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 2 \\
\hline
3 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|}
\hline
1 \\
\hline
2 \\
\hline
3 \\
\hline
4 \\
\hline
\end{array}
\end{gathered} \tag{3}$$

tương ứng lần lượt với mười phép đối hợp $(2)$.

Mối liên hệ này giữa các phép đối hợp và các bảng hoàn toàn không hiển nhiên chút nào, và có lẽ không có cách nào thật đơn giản để chứng minh nó. Phép chứng minh mà chúng ta sẽ thảo luận liên quan đến một thuật toán xây dựng bảng thú vị có một số tính chất đáng ngạc nhiên khác. Nó dựa trên một thủ tục đặc biệt dùng để chèn các phần tử mới vào một bảng.

Ví dụ, giả sử rằng chúng ta muốn chèn phần tử $8$ vào bảng

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 9 & 12 & 16 \\
\hline
2 & 6 & 10 & 15 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 13 & 14 & \multicolumn{3}{c}{} \\
\cline{1-3}
11 & \multicolumn{5}{c}{} \\
\cline{1-1}
17 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{4}$$

<!-- [Vol. 3 | Book Page 49 | PDF Page 60] -->

Phương pháp chúng ta sẽ sử dụng bắt đầu bằng cách đặt số $8$ vào hàng $1$, tại vị trí trước đó được chiếm bởi số $9$, vì $9$ là phần tử nhỏ nhất lớn hơn $8$ trong hàng đó. Phần tử $9$ bị "đẩy xuống" (bumped down) hàng $2$, nơi nó chiếm chỗ của số $10$. Số $10$ sau đó "đẩy" số $13$ từ hàng $3$ xuống hàng $4$; và vì hàng $4$ không chứa phần tử nào lớn hơn $13$, quá trình kết thúc bằng cách chèn $13$ vào đầu bên phải của hàng $4$. Như vậy, bảng $(4)$ đã được biến đổi thành

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 8 & 12 & 16 \\
\hline
2 & 6 & 9 & 15 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 10 & 14 & \multicolumn{3}{c}{} \\
\cline{1-3}
11 & 13 & \multicolumn{4}{c}{} \\
\cline{1-2}
17 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{5}$$

Một mô tả chính xác của quá trình này, cùng với phép chứng minh rằng nó luôn bảo toàn các tính chất của bảng, xuất hiện trong Thuật toán I.

**Thuật toán I** (*Chèn vào một bảng*). Giả sử $P = (P_{ij})$ là một bảng gồm các số nguyên dương, và $x$ là một số nguyên dương không nằm trong $P$. Thuật toán này biến đổi $P$ thành một bảng khác chứa thêm $x$ ngoài các phần tử ban đầu của nó. Bảng mới có cùng hình dạng với bảng cũ, ngoại trừ việc có thêm một vị trí mới ở hàng $s$, cột $t$, trong đó $s$ và $t$ là các đại lượng được xác định bởi thuật toán.

(Các nhận xét đặt trong ngoặc đơn trong thuật toán này dùng để chứng minh tính đúng đắn của nó, vì dễ dàng kiểm tra bằng quy nạp rằng các nhận xét đó là đúng và mảng $P$ vẫn là một bảng trong suốt quá trình. Để thuận tiện, chúng ta sẽ giả sử rằng bảng đã được bao quanh bởi các số không ở phía trên và bên trái, và bởi các ký hiệu $\infty$ ở bên phải và phía dưới, sao cho $P_{ij}$ được xác định với mọi $i, j \ge 0$. Nếu chúng ta định nghĩa quan hệ

$$a \lesssim b \qquad \text{khi và chỉ khi} \qquad a < b \quad \text{hoặc} \quad a = b = 0 \quad \text{hoặc} \quad a = b = \infty, \tag{6}$$

thì các bất đẳng thức của bảng có thể được biểu diễn dưới dạng thuận tiện sau:

$$\begin{aligned}
P_{ij} &= 0 && \text{khi và chỉ khi} \qquad i = 0 \quad \text{hoặc} \quad j = 0; \\
P_{ij} &\lesssim P_{i(j+1)} && \text{và} \quad P_{ij} \lesssim P_{(i+1)j}, \qquad \text{với mọi } i, j \ge 0.
\end{aligned} \tag{7}$$

Phát biểu "$x \notin P$" có nghĩa là hoặc $x = \infty$ hoặc $x \ne P_{ij}$ với mọi $i, j \ge 0$.)

- **I1.** [Đầu vào $x$.] Đặt $i \leftarrow 1$, đặt $x_1 \leftarrow x$, và đặt $j$ bằng giá trị nhỏ nhất sao cho $P_{1j} = \infty$.
- **I2.** [Tìm $x_{i+1}$.] (Tại thời điểm này $P_{(i-1)j} < x_i < P_{ij}$ và $x_i \notin P$.) Nếu $x_i < P_{i(j-1)}$, giảm $j$ đi $1$ và lặp lại bước này. Ngược lại, đặt $x_{i+1} \leftarrow P_{ij}$ và đặt $r_i \leftarrow j$.
- **I3.** [Thay thế bằng $x_i$.] (Lúc này $P_{i(j-1)} < x_i < x_{i+1} = P_{ij} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < x_i < x_{i+1} = P_{ij} \lesssim P_{(i+1)j}$, và $r_i = j$.) Đặt $P_{ij} \leftarrow x_i$.
- **I4.** [$x_{i+1} = \infty$?] (Lúc này $P_{i(j-1)} < P_{ij} = x_i < x_{i+1} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < P_{ij} = x_i < x_{i+1} \lesssim P_{(i+1)j}$, $r_i = j$, và $x_{i+1} \notin P$.) Nếu $x_{i+1} \ne \infty$, tăng $i$ thêm $1$ và quay lại bước I2.

<!-- [Vol. 3 | Book Page 50 | PDF Page 61] -->

- **I5.** [Xác định $s$, $t$.] Đặt $s \leftarrow i$, $t \leftarrow j$, và kết thúc thuật toán. (Tại thời điểm này các điều kiện

$$P_{st} \ne \infty \quad \text{và} \quad P_{(s+1)t} = P_{s(t+1)} = \infty \tag{8}$$

được thỏa mãn.) $\blacksquare$

Thuật toán I xác định một "dãy đẩy" (bumping sequence)

$$x = x_1 < x_2 < \cdots < x_s < x_{s+1} = \infty, \tag{9}$$

cũng như một dãy phụ gồm các chỉ số cột

$$r_1 \ge r_2 \ge \cdots \ge r_s = t; \tag{10}$$

phần tử $P_{ir_i}$ đã được đổi từ $x_{i+1}$ thành $x_i$, với $1 \le i \le s$. Ví dụ, khi chúng ta chèn $8$ vào $(4)$, dãy đẩy là $8, 9, 10, 13, \infty$, và dãy phụ là $4, 3, 2, 2$. Chúng ta lẽ ra có thể phát biểu lại thuật toán để nó sử dụng ít bộ nhớ tạm thời hơn nhiều; chỉ cần nhớ các giá trị hiện tại của $j$, $x_i$, và $x_{i+1}$. Nhưng các dãy $(9)$ và $(10)$ đã được đưa vào để chúng ta có thể chứng minh những điều thú vị về thuật toán.

Sự kiện then chốt mà chúng ta sẽ sử dụng về Thuật toán I là nó có thể chạy ngược lại: Khi biết các giá trị của $s$ và $t$ được xác định ở bước I5, chúng ta có thể biến đổi $P$ quay trở lại dạng ban đầu của nó, đồng thời xác định và loại bỏ phần tử $x$ đã được chèn vào. Ví dụ, xét $(5)$ và giả sử chúng ta được cho biết rằng phần tử $13$ nằm ở vị trí trước đây từng để trống. Khi đó $13$ hẳn đã bị đẩy xuống từ hàng $3$ bởi số $10$, vì $10$ là phần tử lớn nhất nhỏ hơn $13$ ở hàng đó; tương tự, số $10$ hẳn đã bị đẩy từ hàng $2$ bởi số $9$, và số $9$ hẳn đã bị đẩy từ hàng $1$ bởi số $8$. Do đó chúng ta có thể đi từ $(5)$ quay trở lại $(4)$. Thuật toán sau đây chỉ rõ quá trình này một cách chi tiết:

**Thuật toán D** (*Xóa khỏi một bảng*). Cho một bảng $P$ và các số nguyên dương $s$, $t$ thỏa mãn $(8)$, thuật toán này biến đổi $P$ thành một bảng khác, có hình dạng gần như giống hệt, nhưng với $\infty$ ở cột $t$ của hàng $s$. Một phần tử $x$, được xác định bởi thuật toán, sẽ bị xóa khỏi $P$.

(Cũng như trong Thuật toán I, các khẳng định đặt trong ngoặc đơn được đưa vào đây để tạo thuận lợi cho việc chứng minh rằng $P$ vẫn là một bảng trong suốt quá trình.)

- **D1.** [Đầu vào $s$, $t$.] Đặt $j \leftarrow t$, $i \leftarrow s$, $x_{s+1} \leftarrow \infty$.
- **D2.** [Tìm $x_i$.] (Tại thời điểm này $P_{ij} < x_{i+1} \lesssim P_{(i+1)j}$ và $x_{i+1} \notin P$.) Nếu $P_{i(j+1)} < x_{i+1}$, tăng $j$ thêm $1$ và lặp lại bước này. Ngược lại, đặt $x_i \leftarrow P_{ij}$ và $r_i \leftarrow j$.
- **D3.** [Thay thế bằng $x_{i+1}$.] (Lúc này $P_{i(j-1)} < P_{ij} = x_i < x_{i+1} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < P_{ij} = x_i < x_{i+1} \lesssim P_{(i+1)j}$, và $r_i = j$.) Đặt $P_{ij} \leftarrow x_{i+1}$.
- **D4.** [$i = 1$?] (Lúc này $P_{i(j-1)} < x_i < x_{i+1} = P_{ij} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < x_i < x_{i+1} = P_{ij} \lesssim P_{(i+1)j}$, và $r_i = j$.) Nếu $i > 1$, giảm $i$ đi $1$ và quay lại bước D2.
- **D5.** [Xác định $x$.] Đặt $x \leftarrow x_1$; thuật toán kết thúc. (Lúc này $0 < x < \infty$.) $\blacksquare$

<!-- [Vol. 3 | Book Page 51 | PDF Page 62] -->

Các khẳng định đặt trong ngoặc đơn xuất hiện trong các Thuật toán I và D không chỉ là một cách hữu ích để chứng minh rằng các thuật toán bảo toàn cấu trúc bảng; chúng còn giúp xác minh rằng *Thuật toán I và Thuật toán D là các phép nghịch đảo hoàn hảo của nhau*. Nếu chúng ta thực hiện Thuật toán I trước, với một bảng $P$ nào đó và một số nguyên dương $x \notin P$, nó sẽ chèn $x$ và xác định các số nguyên dương $s$, $t$ thỏa mãn $(8)$; Thuật toán D áp dụng lên kết quả đó sẽ tính lại được $x$ và khôi phục lại $P$. Ngược lại, nếu chúng ta thực hiện Thuật toán D trước, với một bảng $P$ nào đó và các số nguyên dương $s$, $t$ thỏa mãn $(8)$, nó sẽ sửa đổi $P$, xóa đi một số nguyên dương $x$ nào đó; Thuật toán I áp dụng lên kết quả đó sẽ tính lại được $s$, $t$ và khôi phục lại $P$. Lý do là vì các khẳng định trong ngoặc đơn của các bước I3 và D4 là giống hệt nhau, cũng như các khẳng định của các bước I4 và D3, và các khẳng định này đặc trưng duy nhất cho giá trị của $j$. Do đó các dãy phụ $(9)$, $(10)$ là như nhau trong mỗi trường hợp.

Bây giờ chúng ta đã sẵn sàng chứng minh một tính chất cơ bản của các bảng:

**Định lý A.** *Có một tương ứng một-một giữa tập hợp tất cả các hoán vị của $\{1, 2, \ldots, n\}$ và tập hợp các cặp có thứ tự $(P, Q)$ gồm các bảng được tạo thành từ $\{1, 2, \ldots, n\}$, trong đó $P$ và $Q$ có cùng hình dạng.*

(Một ví dụ của định lý này xuất hiện bên trong phép chứng minh dưới đây.)

*Chứng minh.* Sẽ thuận tiện hơn nếu chứng minh một kết quả tổng quát hơn một chút. Cho bất kỳ mảng hai dòng nào

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}, \qquad \begin{aligned} &q_1 < q_2 < \cdots < q_n, \\ &p_1, p_2, \ldots, p_n \text{ phân biệt,} \end{aligned} \tag{11}$$

chúng ta sẽ xây dựng hai bảng tương ứng $P$ và $Q$, trong đó các phần tử của $P$ là $\{p_1, \ldots, p_n\}$ và các phần tử của $Q$ là $\{q_1, \ldots, q_n\}$ và hình dạng của $P$ là hình dạng của $Q$.

Giả sử ban đầu $P$ và $Q$ đều rỗng. Sau đó, với $i = 1, 2, \ldots, n$ (theo thứ tự này), thực hiện thao tác sau: Chèn $p_i$ vào bảng $P$ bằng Thuật toán I; rồi đặt $Q_{st} \leftarrow q_i$, trong đó $s$ và $t$ chỉ định vị trí vừa mới được điền của $P$.

Ví dụ, nếu hoán vị đã cho là $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$, chúng ta thu được

$$\begin{array}{l@{\qquad\qquad}c@{\qquad\qquad}c}
& P & Q \\[6pt]
\text{Chèn } 7\text{:} &
\begin{array}{|c|} \hline 7 \\ \hline \end{array} &
\begin{array}{|c|} \hline 1 \\ \hline \end{array} \\[10pt]
\text{Chèn } 2\text{:} &
\begin{array}{|c|} \hline 2 \\ \hline 7 \\ \hline \end{array} &
\begin{array}{|c|} \hline 1 \\ \hline 3 \\ \hline \end{array} \\[16pt]
\text{Chèn } 9\text{:} &
\begin{array}{|c|c|} \hline 2 & 9 \\ \hline 7 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} \\[16pt]
\text{Chèn } 5\text{:} &
\begin{array}{|c|c|} \hline 2 & 5 \\ \hline 7 & 9 \\ \hline \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & 6 \\ \hline \end{array} \\[16pt]
\text{Chèn } 3\text{:} &
\begin{array}{|c|c|} \hline 2 & 3 \\ \hline 5 & 9 \\ \hline 7 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & 6 \\ \hline 8 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array}
\end{array} \tag{12}$$

<!-- [Vol. 3 | Book Page 52 | PDF Page 63] -->

vậy hai bảng $(P, Q)$ tương ứng với $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ là

$$P = \begin{array}{|c|c|}
\hline
2 & 3 \\
\hline
5 & 9 \\
\hline
7 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|}
\hline
1 & 5 \\
\hline
3 & 6 \\
\hline
8 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array}\,. \tag{13}$$

Từ cách xây dựng này, rõ ràng là $P$ và $Q$ luôn có cùng hình dạng; hơn nữa, vì chúng ta luôn thêm các phần tử vào biên ngoài của $Q$ theo thứ tự tăng dần, nên $Q$ là một bảng.

Ngược lại, khi cho hai bảng có cùng hình dạng $P$ và $Q$, chúng ta có thể tìm mảng hai dòng $(11)$ tương ứng như sau. Giả sử các phần tử của $Q$ là

$$q_1 < q_2 < \cdots < q_n.$$

Với $i = n, \ldots, 2, 1$ (theo thứ tự này), gọi $p_i$ là phần tử $x$ bị loại bỏ khi áp dụng Thuật toán D cho $P$, sử dụng các giá trị $s$ và $t$ sao cho $Q_{st} = q_i$.

Ví dụ, cách xây dựng này sẽ bắt đầu với $(13)$ và lần lượt hoàn tác phép tính $(12)$ cho đến khi $P$ rỗng, và thu được $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$.

Vì Thuật toán I và Thuật toán D là nghịch đảo của nhau, nên hai cách xây dựng mà chúng ta vừa mô tả là nghịch đảo của nhau, và tương ứng một-một đã được thiết lập. $\blacksquare$

Phép tương ứng được định nghĩa trong chứng minh của Định lý A có nhiều tính chất đáng kinh ngạc, và bây giờ chúng ta sẽ tiến hành suy ra một số tính chất đó. Độc giả được khuyến khích tự giải ví dụ trong bài tập 1 để làm quen với cách xây dựng này trước khi đọc tiếp.

Một khi một phần tử đã bị đẩy từ hàng $1$ xuống hàng $2$, nó không còn ảnh hưởng đến hàng $1$ nữa; hơn thế nữa, các hàng $2, 3, \ldots$ được xây dựng từ dãy các phần tử bị đẩy theo đúng cùng một cách như các hàng $1, 2, \ldots$ được xây dựng từ hoán vị ban đầu. Những sự kiện này gợi ý rằng chúng ta có thể nhìn nhận cách xây dựng của Định lý A theo một cách khác, chỉ tập trung vào hàng đầu tiên của $P$ và $Q$. Ví dụ, hoán vị $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ gây ra hoạt động sau đây ở hàng $1$, theo $(12)$:

$$\begin{aligned}
1\text{:} &\quad \text{Chèn } 7\text{, đặt } Q_{11} \leftarrow 1. \\
3\text{:} &\quad \text{Chèn } 2\text{, đẩy } 7. \\
5\text{:} &\quad \text{Chèn } 9\text{, đặt } Q_{12} \leftarrow 5. \\
6\text{:} &\quad \text{Chèn } 5\text{, đẩy } 9. \\
8\text{:} &\quad \text{Chèn } 3\text{, đẩy } 5.
\end{aligned} \tag{14}$$

Như vậy hàng đầu tiên của $P$ là $2\ 3$, và hàng đầu tiên của $Q$ là $1\ 5$. Hơn nữa, các hàng còn lại của $P$ và $Q$ là các bảng tương ứng với mảng hai dòng "bị đẩy"

$$\begin{pmatrix} 3 & 6 & 8 \\ 7 & 9 & 5 \end{pmatrix}. \tag{15}$$

Để nghiên cứu hành vi của cách xây dựng trên hàng $1$, chúng ta có thể xét các phần tử đi vào một cột cho trước của hàng này. Ta nói rằng $(q_i, p_i)$ thuộc

<!-- [Vol. 3 | Book Page 53 | PDF Page 64] -->

*lớp $t$* (class $t$) đối với mảng hai dòng

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}, \qquad \begin{aligned} &q_1 < q_2 < \cdots < q_n, \\ &p_1, p_2, \ldots, p_n \text{ phân biệt,} \end{aligned} \tag{16}$$

nếu $p_i = P_{1t}$ sau khi Thuật toán I đã được áp dụng liên tiếp cho $p_1, p_2, \ldots, p_i$, bắt đầu với một bảng rỗng $P$. (Hãy nhớ rằng Thuật toán I luôn chèn phần tử đã cho vào hàng $1$.)

Dễ thấy rằng $(q_i, p_i)$ thuộc lớp $1$ khi và chỉ khi $p_i$ có $i - 1$ nghịch thế, nghĩa là khi và chỉ khi $p_i = \min\{p_1, p_2, \ldots, p_i\}$ là một "cực tiểu từ trái sang phải". Nếu chúng ta gạch bỏ các cột thuộc lớp $1$ trong $(16)$, chúng ta thu được một mảng hai dòng khác

$$\begin{pmatrix} q'_1 & q'_2 & \ldots & q'_m \\ p'_1 & p'_2 & \ldots & p'_m \end{pmatrix} \tag{17}$$

sao cho $(q, p)$ thuộc lớp $t$ đối với $(17)$ khi và chỉ khi nó thuộc lớp $t + 1$ đối với $(16)$. Thao tác đi từ $(16)$ sang $(17)$ biểu thị việc loại bỏ vị trí ngoài cùng bên trái của hàng $1$. Điều này cung cấp cho chúng ta một cách có hệ thống để xác định các lớp. Ví dụ, trong $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$, các phần tử là cực tiểu từ trái sang phải là $7$ và $2$, nên lớp $1$ là $\{(1, 7), (3, 2)\}$; trong mảng còn lại $\binom{5\ 6\ 8}{9\ 5\ 3}$, tất cả các phần tử đều là cực tiểu, nên lớp $2$ là $\{(5, 9), (6, 5), (8, 3)\}$. Trong mảng "bị đẩy" $(15)$, lớp $1$ là $\{(3, 7), (8, 5)\}$ và lớp $2$ là $\{(6, 9)\}$.

Với bất kỳ giá trị cố định nào của $t$, các phần tử của lớp $t$ có thể được đánh nhãn là

$$(q_{i_1}, p_{i_1}), \ldots, (q_{i_k}, p_{i_k})$$

theo cách sao cho

$$\begin{aligned}
q_{i_1} &< q_{i_2} < \cdots < q_{i_k}, \\
p_{i_1} &> p_{i_2} > \cdots > p_{i_k},
\end{aligned} \tag{18}$$

bởi vì vị trí bảng $P_{1t}$ nhận dãy giá trị giảm dần $p_{i_1}, \ldots, p_{i_k}$ khi thuật toán chèn diễn ra. Khi kết thúc quá trình xây dựng, chúng ta có

$$P_{1t} = p_{i_k}, \qquad Q_{1t} = q_{i_1}; \tag{19}$$

và mảng hai dòng "bị đẩy" dùng để xác định các hàng $2, 3, \ldots$ của $P$ và $Q$ sẽ chứa các cột

$$\begin{pmatrix} q_{i_2} & q_{i_3} & \ldots & q_{i_k} \\ p_{i_1} & p_{i_2} & \ldots & p_{i_{k-1}} \end{pmatrix} \tag{20}$$

cộng với các cột khác được tạo thành theo cách tương tự từ các lớp khác.

Những quan sát này dẫn đến một phương pháp đơn giản để tính $P$ và $Q$ bằng tay (xem bài tập 3), đồng thời chúng cũng cung cấp cho chúng ta phương tiện để chứng minh một kết quả khá bất ngờ:

**Định lý B.** *Nếu hoán vị*

$$\begin{pmatrix} 1 & 2 & \ldots & n \\ a_1 & a_2 & \ldots & a_n \end{pmatrix}$$

*tương ứng với các bảng $(P, Q)$ trong cách xây dựng của Định lý A, thì hoán vị nghịch đảo tương ứng với $(Q, P)$.*

<!-- [Vol. 3 | Book Page 54 | PDF Page 65] -->

Sự kiện này khá đáng kinh ngạc, bởi vì $P$ và $Q$ được tạo thành bởi những phương pháp hoàn toàn khác nhau trong Định lý A, và bởi vì nghịch đảo của một hoán vị thu được bằng cách xáo trộn các cột của mảng hai dòng một cách khá thất thường.

*Chứng minh.* Giả sử rằng chúng ta có một mảng hai dòng $(16)$; việc đổi chỗ hai dòng và sắp xếp các cột sao cho dòng trên mới theo thứ tự tăng dần sẽ cho mảng "nghịch đảo"

$$\begin{aligned}
\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}^- &= \begin{pmatrix} p_1 & p_2 & \ldots & p_n \\ q_1 & q_2 & \ldots & q_n \end{pmatrix} \\
&= \begin{pmatrix} p'_1 & p'_2 & \ldots & p'_n \\ q'_1 & q'_2 & \ldots & q'_n \end{pmatrix}, \qquad \begin{aligned} &p'_1 < p'_2 < \cdots < p'_n; \\ &q'_1, q'_2, \ldots, q'_n \text{ phân biệt.} \end{aligned}
\end{aligned} \tag{21}$$

Chúng ta sẽ chỉ ra rằng thao tác này tương ứng với việc đổi chỗ $P$ và $Q$ trong cách xây dựng của Định lý A.

Bài tập 2 phát biểu lại các nhận xét của chúng ta về việc xác định lớp sao cho lớp của $(q_i, p_i)$ không phụ thuộc vào việc $q_1, q_2, \ldots, q_n$ có theo thứ tự tăng dần hay không. Vì điều kiện thu được có tính đối xứng giữa các $q$ và các $p$, thao tác $(21)$ không làm phá vỡ cấu trúc lớp; nếu $(q, p)$ thuộc lớp $t$ đối với $(16)$, thì $(p, q)$ thuộc lớp $t$ đối với $(21)$. Do đó, nếu chúng ta sắp xếp các phần tử của lớp $t$ sau này thành

$$\begin{aligned}
p_{i_k} &< \cdots < p_{i_2} < p_{i_1}, \\
q_{i_k} &> \cdots > q_{i_2} > q_{i_1},
\end{aligned} \tag{22}$$

tương tự như $(18)$, chúng ta có

$$P_{1t} = q_{i_1}, \qquad Q_{1t} = p_{i_k} \tag{23}$$

như trong $(19)$, và các cột

$$\begin{pmatrix} p_{i_{k-1}} & \ldots & p_{i_2} & p_{i_1} \\ q_{i_k} & \ldots & q_{i_3} & q_{i_2} \end{pmatrix} \tag{24}$$

đi vào mảng "bị đẩy" như trong $(20)$. Do đó các hàng đầu tiên của $P$ và $Q$ được đổi chỗ cho nhau. Hơn nữa, mảng hai dòng "bị đẩy" của $(21)$ chính là nghịch đảo của mảng hai dòng "bị đẩy" của $(16)$, nên phép chứng minh được hoàn tất bằng quy nạp theo số hàng trong các bảng. $\blacksquare$

**Hệ quả.** *Số lượng bảng có thể được tạo thành từ $\{1, 2, \ldots, n\}$ bằng số lượng phép đối hợp trên $\{1, 2, \ldots, n\}$.*

*Chứng minh.* Nếu $\pi$ là một phép đối hợp tương ứng với $(P, Q)$, thì $\pi = \pi^-$ tương ứng với $(Q, P)$; do đó $P = Q$. Ngược lại, nếu $\pi$ là một hoán vị bất kỳ tương ứng với $(P, P)$, thì $\pi^-$ cũng tương ứng với $(P, P)$; do đó $\pi = \pi^-$. Vậy có một tương ứng một-một giữa các phép đối hợp $\pi$ và các bảng $P$. $\blacksquare$

Rõ ràng phần tử ở góc trên bên trái của một bảng luôn là phần tử nhỏ nhất. Điều này gợi ý một cách khả dĩ để sắp xếp một tập hợp các số: Đầu tiên chúng ta có thể đưa các số vào một bảng, bằng cách sử dụng lặp đi lặp lại Thuật toán I; việc này đưa phần tử nhỏ nhất về góc. Sau đó chúng ta xóa phần tử nhỏ nhất đó, sắp xếp lại

<!-- [Vol. 3 | Book Page 55 | PDF Page 66] -->

các phần tử còn lại sao cho chúng tạo thành một bảng khác; rồi chúng ta lại xóa phần tử nhỏ nhất mới; và cứ tiếp tục như vậy.

Do đó chúng ta hãy xét xem điều gì sẽ xảy ra khi ta xóa phần tử ở góc khỏi bảng

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 7 & 11 & 15 \\
\hline
2 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 9 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & 12 & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,. \tag{25}$$

Nếu số $1$ bị lấy ra, số $2$ phải đi lên để thế chỗ nó. Sau đó chúng ta có thể chuyển số $4$ lên chỗ cũ của số $2$, nhưng chúng ta không thể chuyển số $10$ lên vị trí của số $4$; thay vào đó số $9$ có thể được chuyển sang, rồi đến số $12$ thế vào chỗ của số $9$. Tổng quát, chúng ta được dẫn đến thủ tục sau đây.

**Thuật toán S** (*Xóa phần tử ở góc*). Cho một bảng $P$, thuật toán này xóa phần tử ở góc trên bên trái của $P$ và di chuyển các phần tử khác sao cho các tính chất của bảng được bảo toàn. Các quy ước ký hiệu của Thuật toán I và Thuật toán D được sử dụng.

- **S1.** [Khởi tạo.] Đặt $r \leftarrow 1$, $s \leftarrow 1$.
- **S2.** [Xong chưa?] Nếu $P_{rs} = \infty$, quá trình hoàn tất.
- **S3.** [So sánh.] Nếu $P_{(r+1)s} \lesssim P_{r(s+1)}$, chuyển sang bước S5. (Chúng ta kiểm tra các phần tử ngay bên dưới và ngay bên phải của ô trống, và chúng ta sẽ di chuyển phần tử nhỏ hơn trong hai phần tử đó.)
- **S4.** [Dịch trái.] Đặt $P_{rs} \leftarrow P_{r(s+1)}$, $s \leftarrow s + 1$, và quay lại S3.
- **S5.** [Dịch lên.] Đặt $P_{rs} \leftarrow P_{(r+1)s}$, $r \leftarrow r + 1$, và quay lại S2. $\blacksquare$

Dễ dàng chứng minh được rằng $P$ vẫn là một bảng sau khi Thuật toán S đã xóa phần tử ở góc của nó (xem bài tập 10). Vì vậy, nếu chúng ta lặp lại Thuật toán S cho đến khi $P$ rỗng, chúng ta có thể đọc ra các phần tử của nó theo thứ tự tăng dần. Đáng tiếc là cách này hóa ra không phải là một thuật toán sắp xếp hiệu quả bằng các phương pháp khác mà chúng ta sẽ thấy; thời gian chạy tối thiểu của nó tỷ lệ với $n^{1.5}$, nhưng các thuật toán tương tự sử dụng cây thay vì cấu trúc bảng có thời gian thực thi vào cỡ $n \log n$.

Mặc dù Thuật toán S không dẫn đến một thuật toán sắp xếp siêu hiệu quả, nó vẫn có một số tính chất rất thú vị.

**Định lý C** (M. P. Schützenberger). *Nếu $P$ là bảng được tạo thành bởi cách xây dựng của Định lý A từ hoán vị $a_1 a_2 \ldots a_n$, và nếu*

$$a_i = \min\{a_1, a_2, \ldots, a_n\},$$

*thì Thuật toán S biến đổi $P$ thành bảng tương ứng với $a_1 \ldots a_{i-1} a_{i+1} \ldots a_n$.*

*Chứng minh.* Xem bài tập 13. $\blacksquare$

<!-- [Vol. 3 | Book Page 56 | PDF Page 67] -->

Sau khi áp dụng Thuật toán S cho một bảng, chúng ta hãy đặt phần tử bị xóa vào vị trí vừa mới bị bỏ trống $P_{rs}$, nhưng viết bằng *chữ in nghiêng* để chỉ ra rằng nó không thực sự là một phần của bảng. Ví dụ, sau khi áp dụng thủ tục này cho bảng $(25)$, chúng ta sẽ có

$$\begin{array}{|c|c|c|c|c|c|}
\hline
2 & 3 & 5 & 7 & 11 & 15 \\
\hline
4 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
9 & 12 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,,$$

và hai lần áp dụng nữa cho kết quả

$$\begin{array}{|c|c|c|c|c|c|}
\hline
4 & 5 & 7 & 11 & 15 & \mathit{2} \\
\hline
6 & 8 & 13 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
9 & 12 & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,.$$

Tiếp tục cho đến khi tất cả các phần tử đều bị lấy ra sẽ cho

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\mathit{16} & \mathit{14} & \mathit{13} & \mathit{12} & \mathit{10} & \mathit{2} \\
\hline
\mathit{15} & \mathit{9} & \mathit{6} & \mathit{4} & \multicolumn{2}{c}{} \\
\cline{1-4}
\mathit{11} & \mathit{5} & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
\mathit{8} & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
\mathit{7} & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,, \tag{26}$$

có cùng hình dạng với bảng ban đầu $(25)$. Cấu hình này có thể được gọi là một *bảng đối ngẫu* (dual tableau), vì nó giống như một bảng ngoại trừ việc "thứ tự đối ngẫu" đã được sử dụng (đảo ngược vai trò của $<$ và $>$). Chúng ta hãy ký hiệu bảng đối ngẫu được tạo thành từ $P$ theo cách này bởi ký hiệu $P^S$.

Từ $P^S$ chúng ta có thể xác định $P$ một cách duy nhất; trên thực tế, chúng ta có thể thu được bảng ban đầu $P$ từ $P^S$ bằng cách áp dụng chính xác cùng thuật toán đó — nhưng đảo ngược thứ tự cũng như vai trò của chữ in nghiêng và chữ in thường, vì $P^S$ là một bảng đối ngẫu. Ví dụ, hai bước của thuật toán áp dụng cho $(26)$ cho

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\mathit{14} & \mathit{13} & \mathit{12} & \mathit{10} & \mathit{2} & 15 \\
\hline
\mathit{11} & \mathit{9} & \mathit{6} & \mathit{4} & \multicolumn{2}{c}{} \\
\cline{1-4}
\mathit{8} & \mathit{5} & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
\mathit{7} & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,,$$

và cuối cùng $(25)$ sẽ được tái tạo lại! Sự kiện đáng chú ý này là một trong những hệ quả của định lý tiếp theo của chúng ta.

<!-- [Vol. 3 | Book Page 57 | PDF Page 68] -->

**Định lý D** (C. Schensted, M. P. Schützenberger). *Giả sử*

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix} \tag{27}$$

*là mảng hai dòng tương ứng với hai bảng $(P, Q)$.*
- a) *Sử dụng thứ tự đối ngẫu (đảo ngược) trên các $q$, nhưng không dùng trên các $p$, mảng hai dòng*

$$\begin{pmatrix} q_n & \ldots & q_2 & q_1 \\ p_n & \ldots & p_2 & p_1 \end{pmatrix} \tag{28}$$

*tương ứng với $\bigl(P^T, (Q^S)^T\bigr)$.*

Như thường lệ, "$T$" ký hiệu phép chuyển vị hàng và cột; $P^T$ là một bảng, trong khi $(Q^S)^T$ là một bảng đối ngẫu, vì thứ tự của các $q$ bị đảo ngược.
- b) *Sử dụng thứ tự đối ngẫu trên các $p$, nhưng không dùng trên các $q$, mảng hai dòng $(27)$ tương ứng với $\bigl((P^S)^T, Q^T\bigr)$.*
- c) *Sử dụng thứ tự đối ngẫu trên cả các $p$ và các $q$, mảng hai dòng $(28)$ tương ứng với $(P^S, Q^S)$.*

*Chứng minh.* Chưa có phép chứng minh đơn giản nào cho định lý này được biết đến. Sự kiện trường hợp (a) tương ứng với $(P^T, X)$ với một bảng đối ngẫu $X$ nào đó được chứng minh trong bài tập 5; do đó theo Định lý B, trường hợp (b) tương ứng với $(Y, Q^T)$ với một bảng đối ngẫu $Y$ nào đó, và $Y$ phải có hình dạng của $P^T$.

Gọi $p_i = \min\{p_1, \ldots, p_n\}$; vì $p_i$ là phần tử "lớn nhất" theo thứ tự đối ngẫu, nó xuất hiện ở biên ngoài của $Y$, và nó không đẩy bất kỳ phần tử nào trong cách xây dựng của Định lý A. Như vậy, nếu chúng ta lần lượt chèn $p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_n$ sử dụng thứ tự đối ngẫu, chúng ta nhận được $Y - \{p_i\}$, nghĩa là $Y$ với $p_i$ bị loại bỏ. Theo Định lý C, nếu chúng ta lần lượt chèn $p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_n$ sử dụng thứ tự thông thường, chúng ta nhận được bảng $d(P)$ thu được bằng cách áp dụng Thuật toán S cho $P$. Bằng quy nạp theo $n$, $Y - \{p_i\} = \bigl(d(P)^S\bigr)^T$. Nhưng vì

$$(P^S)^T - \{p_i\} = \bigl(d(P)^S\bigr)^T, \tag{29}$$

theo định nghĩa của phép toán $S$, và vì $Y$ có cùng hình dạng với $(P^S)^T$, chúng ta phải có $Y = (P^S)^T$.

Điều này chứng minh phần (b), và phần (a) suy ra từ việc áp dụng Định lý B. Áp dụng liên tiếp các phần (a) và (b) sau đó chỉ ra rằng trường hợp (c) tương ứng với $\bigl(((P^T)^S)^T, ((Q^S)^T)^T\bigr)$; và đây chính là $(P^S, Q^S)$ vì $(P^S)^T = (P^T)^S$ do tính đối xứng hàng-cột của phép toán $S$. $\blacksquare$

Đặc biệt, định lý này thiết lập hai sự kiện đáng ngạc nhiên về thuật toán chèn bảng: Nếu việc chèn liên tiếp các phần tử phân biệt $p_1, \ldots, p_n$ vào một bảng rỗng cho ra bảng $P$, thì việc chèn theo thứ tự ngược lại $p_n, \ldots, p_1$ sẽ cho ra bảng *chuyển vị* $P^T$. Và nếu chúng ta không chỉ chèn các $p$ theo thứ tự $p_n, \ldots, p_1$ này mà còn đổi chỗ vai trò của $<$ và $>$, cũng như của $0$ và $\infty$, trong quá trình chèn, chúng ta sẽ thu được bảng đối ngẫu $P^S$. Độc giả được khuyến khích thử nghiệm các quá trình này trên một vài ví dụ đơn giản. Bản chất khác thường của những sự trùng hợp này có thể khiến chúng ta nghi ngờ rằng có một thứ phép thuật phù thủy nào đó đang vận hành

<!-- [Vol. 3 | Book Page 58 | PDF Page 69] -->

ở phía sau hậu trường! Hiện vẫn chưa có lời giải thích đơn giản nào cho các hiện tượng này; dường như không có cách hiển nhiên nào để chứng minh ngay cả việc trường hợp (c) tương ứng với các bảng có cùng *hình dạng* với $P$ và $Q$, mặc dù đặc trưng của các lớp trong bài tập 2 thực sự cung cấp một manh mối quan trọng.

Phép tương ứng của Định lý A đã được G. de B. Robinson đưa ra [*American J. Math.* **60** (1938), 745–760, §5], dưới một dạng hơi mơ hồ và khác biệt, như một phần trong lời giải của ông cho một bài toán khá khó trong lý thuyết nhóm. Robinson đã phát biểu Định lý B mà không chứng minh. Nhiều năm sau, C. Schensted đã độc lập khám phá lại phép tương ứng này, mà ông mô tả theo khái niệm "đẩy" (bumping) giống như chúng ta đã làm trong Thuật toán I; Schensted cũng đã chứng minh phần "$P$" của Định lý D(a) [xem *Canadian J. Math.* **13** (1961), 179–191]. M. P. Schützenberger [*Math. Scand.* **12** (1963), 117–128] đã chứng minh Định lý C và phần "$Q$" của Định lý D(a), từ đó suy ra (b) và (c). Có thể mở rộng phép tương ứng này cho các hoán vị của các *đa tập hợp* (multisets); trường hợp $p_1, \ldots, p_n$ không nhất thiết phân biệt đã được Schensted xem xét, và sự tổng quát hóa "tối hậu" cho trường hợp cả các $p$ lẫn các $q$ đều có thể chứa các phần tử lặp lại đã được Knuth khảo sát [*Pacific J. Math.* **34** (1970), 709–727].

Bây giờ chúng ta hãy chuyển sang một câu hỏi liên quan: *Có bao nhiêu bảng được tạo thành từ $\{1, 2, \ldots, n\}$ có một hình dạng cho trước $(n_1, n_2, \ldots, n_m)$, trong đó $n_1 + n_2 + \cdots + n_m = n$?* Nếu chúng ta ký hiệu con số này là $f(n_1, n_2, \ldots, n_m)$, và nếu chúng ta cho phép các tham số $n_j$ là các số nguyên tùy ý, thì hàm $f$ phải thỏa mãn các hệ thức

$$\begin{aligned}
f(n_1, n_2, \ldots, n_m) &= 0 \qquad \text{trừ khi} \qquad n_1 \ge n_2 \ge \cdots \ge n_m \ge 0; \tag{30} \\
f(n_1, n_2, \ldots, n_m, 0) &= f(n_1, n_2, \ldots, n_m); \tag{31} \\
f(n_1, n_2, \ldots, n_m) &= f(n_1 - 1, n_2, \ldots, n_m) + f(n_1, n_2 - 1, \ldots, n_m) \\
&\qquad\qquad\qquad\qquad\qquad + \cdots + f(n_1, n_2, \ldots, n_m - 1), \\
&\qquad\qquad \text{nếu} \quad n_1 \ge n_2 \ge \cdots \ge n_m \ge 1. \tag{32}
\end{aligned}$$

Hệ thức truy hồi $(32)$ xuất phát từ sự kiện là một bảng khi bỏ đi phần tử lớn nhất của nó thì luôn là một bảng khác; ví dụ, số lượng bảng có hình dạng $(6, 4, 4, 1)$ là $f(5, 4, 4, 1) + f(6, 3, 4, 1) + f(6, 4, 3, 1) + f(6, 4, 4, 0) = f(5, 4, 4, 1) + f(6, 4, 3, 1) + f(6, 4, 4)$, bởi vì mọi bảng có hình dạng $(6, 4, 4, 1)$ trên $\{1, 2, \ldots, 15\}$ đều được tạo thành bằng cách chèn phần tử $15$ vào vị trí thích hợp trong một bảng có hình dạng $(5, 4, 4, 1)$, $(6, 4, 3, 1)$, hoặc $(6, 4, 4)$. Minh họa bằng sơ đồ:

![Phương trình (33): Sơ đồ hệ thức truy hồi của bảng](../../assets/vol3/fig_05_01_4_eq33.png)

$$\tag{33}$$

Hàm $f(n_1, n_2, \ldots, n_m)$ thỏa mãn các hệ thức này có một dạng khá đơn giản:

$$f(n_1, n_2, \ldots, n_m) = \frac{\Delta(n_1 + m - 1, n_2 + m - 2, \ldots, n_m)\,n!}{(n_1 + m - 1)!\,(n_2 + m - 2)!\,\ldots\,n_m!}, \tag{34}$$

<!-- [Vol. 3 | Book Page 59 | PDF Page 70] -->

miễn là các điều kiện tương đối nhẹ nhàng

$$n_1 + m - 1 \ge n_2 + m - 2 \ge \cdots \ge n_m$$

được thỏa mãn; ở đây $\Delta$ ký hiệu hàm "căn bậc hai của biệt thức"

$$\Delta(x_1, x_2, \ldots, x_m) = \det \begin{pmatrix}
x_1^{m-1} & x_2^{m-1} & \ldots & x_m^{m-1} \\
\vdots & \vdots & & \vdots \\
x_1^2 & x_2^2 & & x_m^2 \\
x_1 & x_2 & & x_m \\
1 & 1 & \ldots & 1
\end{pmatrix} = \prod_{1 \le i < j \le m} (x_i - x_j). \tag{35}$$

Công thức $(34)$ đã được G. Frobenius suy ra [*Sitzungsberichte preuß. Akad. der Wissenschaften* (1900), 516–534, §3], liên quan đến một bài toán tương đương trong lý thuyết nhóm, bằng cách sử dụng một lập luận lý thuyết nhóm khá sâu sắc; một phép chứng minh tổ hợp đã được MacMahon đưa ra một cách độc lập [*Philosophical Trans.* **A209** (1909), 153–175]. Công thức này có thể được thiết lập bằng quy nạp, vì các hệ thức $(30)$ và $(31)$ dễ dàng được chứng minh và $(32)$ suy ra bằng cách đặt $y = -1$ trong đồng nhất thức của bài tập 17.

Định lý A mang lại một đồng nhất thức đáng chú ý gắn liền với công thức tính số lượng bảng này. Nếu chúng ta lấy tổng trên tất cả các hình dạng, chúng ta có

$$\begin{aligned}
n! &= \sum_{\substack{k_1 \ge k_2 \ge \cdots \ge k_n \ge 0 \\ k_1 + k_2 + \cdots + k_n = n}} f(k_1, k_2, \ldots, k_n)^2 \\
&= n!^2 \sum_{\substack{k_1 \ge k_2 \ge \cdots \ge k_n \ge 0 \\ k_1 + k_2 + \cdots + k_n = n}} \frac{\Delta(k_1 + n - 1, k_2 + n - 2, \ldots, k_n)^2}{(k_1 + n - 1)!^2\,(k_2 + n - 2)!^2\,\ldots\,k_n!^2} \\
&= n!^2 \sum_{\substack{q_1 > q_2 > \cdots > q_n \ge 0 \\ q_1 + q_2 + \cdots + q_n = (n+1)n/2}} \frac{\Delta(q_1, q_2, \ldots, q_n)^2}{q_1!^2\,q_2!^2\,\ldots\,q_n!^2};
\end{aligned}$$

do đó

$$\sum_{\substack{q_1 + q_2 + \cdots + q_n = (n+1)n/2 \\ q_1, q_2, \ldots, q_n \ge 0}} \frac{\Delta(q_1, q_2, \ldots, q_n)^2}{q_1!^2\,q_2!^2\,\ldots\,q_n!^2} = 1. \tag{36}$$

Các bất đẳng thức $q_1 > q_2 > \cdots > q_n$ đã được lược bỏ trong tổng sau, vì số hạng lấy tổng là một hàm đối xứng của các $q$ và triệt tiêu khi $q_i = q_j$. Một đồng nhất thức tương tự xuất hiện trong bài tập 24.

Công thức tính số lượng bảng cũng có thể được biểu diễn theo một cách thú vị hơn nhiều, dựa trên ý tưởng về "các móc" (hooks). *Móc* tương ứng với một ô trong bảng được định nghĩa là bản thân ô đó cộng với các ô nằm phía dưới và bên phải nó. Ví dụ, vùng được tô đậm trong Hình 5 là móc tương ứng với ô $(2, 3)$ ở hàng $2$, cột $3$; nó chứa sáu ô. Mỗi ô của Hình 5 đã được điền vào bằng độ dài móc của nó.

<!-- [Vol. 3 | Book Page 60 | PDF Page 71] -->

![Hình 5. Các móc và độ dài móc.](../../assets/vol3/fig_05_05_hooks_and_hook_lengths.png)

Nếu hình dạng của bảng là $(n_1, n_2, \ldots, n_m)$, thì móc dài nhất có độ dài $n_1 + m - 1$. Việc khảo sát kỹ hơn các độ dài móc cho thấy hàng $1$ chứa tất cả các độ dài $n_1 + m - 1$, $n_1 + m - 2$, $\ldots$, $1$ *ngoại trừ* $(n_1 + m - 1) - (n_m)$, $(n_1 + m - 1) - (n_{m-1} + 1)$, $\ldots$, $(n_1 + m - 1) - (n_2 + m - 1)$. Trong Hình 5, chẳng hạn, các độ dài móc ở hàng $1$ là $12, 11, 10, \ldots, 1$ ngoại trừ $10, 9, 6, 3, 2$; các trường hợp ngoại lệ tương ứng với năm móc không tồn tại, từ các ô không tồn tại $(6, 3)$, $(5, 3)$, $(4, 5)$, $(3, 7)$, $(2, 7)$ dẫn lên tới ô $(1, 7)$. Tương tự, hàng $j$ chứa tất cả các độ dài $n_j + m - j, \ldots, 1$, ngoại trừ $(n_j + m - j) - (n_m)$, $\ldots$, $(n_j + m - j) - (n_{j+1} + m - j - 1)$. Từ đó suy ra tích của tất cả các độ dài móc bằng

$$\frac{(n_1 + m - 1)!\,(n_2 + m - 2)!\,\ldots\,n_m!}{\Delta(n_1 + m - 1, n_2 + m - 2, \ldots, n_m)}.$$

Đây chính là những gì xảy ra trong Phương trình $(34)$, vì vậy chúng ta đã suy ra được kết quả nổi tiếng sau đây của J. S. Frame, G. de B. Robinson, và R. M. Thrall [*Canadian J. Math.* **6** (1954), 316–318]:

**Định lý H.** *Số lượng bảng trên $\{1, 2, \ldots, n\}$ có một hình dạng cho trước bằng $n!$ chia cho tích của các độ dài móc.* $\blacksquare$

Vì đây là một quy tắc quá đỗi đơn giản, nó xứng đáng có một phép chứng minh đơn giản; một lập luận gợi mở (heuristic) diễn ra như sau: Mỗi phần tử của bảng là phần tử nhỏ nhất trong móc của nó. Nếu chúng ta điền ngẫu nhiên vào hình dạng bảng, xác suất để ô $(i, j)$ chứa phần tử nhỏ nhất của móc tương ứng là nghịch đảo của độ dài móc; nhân các xác suất này trên tất cả các $i$ và $j$ sẽ cho Định lý H. Nhưng đáng tiếc là lập luận này lại ngụy biện, bởi vì các xác suất đó hoàn toàn không độc lập với nhau! Không có phép chứng minh trực tiếp nào cho Định lý H, dựa trên các tính chất tổ hợp của các móc được sử dụng một cách đúng đắn, được biết đến cho mãi tới năm 1992 (xem bài tập 39), mặc dù các nhà nghiên cứu đã tìm ra một số phép chứng minh gián tiếp giàu tính gợi mở (các bài tập 35, 36, và 38).

Định lý H có một mối liên hệ thú vị với bài toán đếm cây mà chúng ta đã xem xét trong Chương 2. Chúng ta đã nhận thấy rằng các cây nhị phân có $n$ nút tương ứng với các hoán vị có thể thu được bằng một ngăn xếp, và các hoán vị như vậy tương ứng với các dãy $a_1 a_2 \ldots a_{2n}$ gồm $n$ chữ $\text{S}$ và $n$ chữ $\text{X}$, trong đó số lượng chữ $\text{S}$ không bao giờ nhỏ hơn số lượng chữ $\text{X}$ khi ta đọc từ trái sang phải. (Xem các bài tập 2.2.1–3 và 2.3.1–6.) Các dãy nói sau tương ứng một cách tự nhiên với các bảng có hình dạng $(n, n)$; chúng ta đặt vào hàng $1$ các chỉ số $i$ sao cho $a_i = \text{S}$, và ở hàng $2$ chúng ta đặt các chỉ số có $a_i = \text{X}$. Ví dụ, dãy

$$\text{S S S X X S S X X S X X}$$

<!-- [Vol. 3 | Book Page 61 | PDF Page 72] -->

tương ứng với bảng

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 2 & 3 & 6 & 7 & 10 \\
\hline
4 & 5 & 8 & 9 & 11 & 12 \\
\hline
\end{array}\,. \tag{37}$$

Ràng buộc về cột được thỏa mãn trong bảng này khi và chỉ khi số lượng chữ $\text{X}$ không bao giờ vượt quá số lượng chữ $\text{S}$ từ trái sang phải. Theo Định lý H, số lượng bảng có hình dạng $(n, n)$ là

$$\frac{(2n)!}{(n + 1)!\,n!};$$

vậy đây là số lượng cây nhị phân, phù hợp với Phương trình 2.3.4.4–(14). Hơn nữa, lập luận này giải quyết "bài toán bỏ phiếu" (ballot problem) tổng quát hơn được xét trong lời giải bài tập 2.2.1–4, nếu chúng ta sử dụng các bảng có hình dạng $(n, m)$ với $n \ge m$. Như vậy Định lý H bao hàm một số bài toán đếm khá phức tạp như những trường hợp riêng đơn giản.

Bất kỳ bảng $A$ nào có hình dạng $(n, n)$ trên các phần tử $\{1, 2, \ldots, 2n\}$ đều tương ứng với hai bảng $(P, Q)$ có cùng hình dạng, theo cách sau đây do MacMahon đề xuất [*Combinatory Analysis* **1** (1915), 130–131]: Cho $P$ gồm các phần tử $\{1, \ldots, n\}$ như chúng xuất hiện trong $A$; sau đó $Q$ được tạo thành bằng cách lấy các phần tử còn lại, xoay cấu hình đi $180^\circ$, và thay thế $n + 1, n + 2, \ldots, 2n$ tương ứng bởi $n, n - 1, \ldots, 1$. Ví dụ, $(37)$ tách thành

$$\begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 6 \\
\hline
4 & 5 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}
\qquad \text{và} \qquad
\begin{array}{c c|c|c|}
\cline{3-4}
& & 7 & 10 \\
\hline
\multicolumn{1}{|c|}{8} & 9 & 11 & 12 \\
\hline
\end{array}\,;$$

việc xoay và đổi tên cấu hình sau sẽ cho

$$P = \begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 6 \\
\hline
4 & 5 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|c|}
\hline
1 & 2 & 4 & 5 \\
\hline
3 & 6 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}\,. \tag{38}$$

Ngược lại, bất kỳ cặp bảng nào có cùng hình dạng gồm tối đa hai hàng, mỗi bảng chứa $n$ ô, đều tương ứng theo cách này với một bảng có hình dạng $(n, n)$. Do đó theo bài tập 7, *số lượng hoán vị $a_1 a_2 \ldots a_n$ của $\{1, 2, \ldots, n\}$ không chứa dãy con giảm $a_i > a_j > a_k$ với $i < j < k$ đúng bằng số lượng cây nhị phân có $n$ nút.* Một tương ứng một-một thú vị giữa các hoán vị như vậy và các cây nhị phân, trực tiếp hơn phương pháp vòng vo thông qua Thuật toán I mà chúng ta đã sử dụng ở đây, đã được D. Rotem tìm ra [*Inf. Proc. Letters* **4** (1975), 58–61]; tương tự, có một tương ứng khá trực tiếp giữa các cây nhị phân và các hoán vị không có trường hợp nào mà $a_j > a_k > a_i$ với $i < j < k$ (xem bài tập 2.2.1–5).

Số cách điền một bảng có hình dạng $(6, 4, 4, 1)$ hiển nhiên bằng số cách đặt các nhãn $\{1, 2, \ldots, 15\}$ lên các đỉnh của đồ thị có hướng

![Phương trình (39): Đồ thị có hướng cho bảng có hình dạng (6,4,4,1)](../../assets/vol3/fig_05_01_4_eq39_digraph.png)

$$\tag{39}$$

<!-- [Vol. 3 | Book Page 62 | PDF Page 73] -->

sao cho nhãn của đỉnh $u$ nhỏ hơn nhãn của đỉnh $v$ mỗi khi $u \to v$. Nói cách khác, đó là số cách sắp xếp tôpô quan hệ thứ tự bộ phận $(39)$, theo nghĩa của Mục 2.2.3.

Tổng quát, chúng ta có thể đặt cùng câu hỏi đó cho bất kỳ đồ thị có hướng nào không chứa chu trình có hướng. Sẽ thật tuyệt nếu có một công thức đơn giản nào đó tổng quát hóa Định lý H cho trường hợp một đồ thị có hướng tùy ý; nhưng không phải mọi đồ thị đều có những tính chất dễ chịu như các đồ thị tương ứng với các bảng. Một số lớp đồ thị có hướng khác mà bài toán gán nhãn có lời giải đơn giản được thảo luận trong các bài tập ở cuối mục này. Các bài tập khác chỉ ra rằng một số đồ thị có hướng *không* có công thức đơn giản nào tương ứng với Định lý H. Ví dụ, số cách thực hiện việc gán nhãn không phải lúc nào cũng là một ước số của $n!$.

Để hoàn tất các khảo sát của chúng ta, hãy đếm tổng số bảng có thể được tạo thành từ $n$ phần tử phân biệt; chúng ta sẽ ký hiệu số này là $t_n$. Theo hệ quả của Định lý B, $t_n$ là số phép đối hợp của $\{1, 2, \ldots, n\}$. Một hoán vị là nghịch đảo của chính nó khi và chỉ khi dạng chu trình của nó chỉ bao gồm các chu trình độ dài 1 (điểm bất động) và các chu trình độ dài 2 (phép chuyển trí). Vì $t_{n-1}$ trong số $t_n$ phép đối hợp có $(n)$ là một chu trình độ dài 1, và vì $t_{n-2}$ trong số chúng có $(j\ n)$ là một chu trình độ dài 2, với $j < n$ cố định, chúng ta thu được công thức

$$t_n = t_{n-1} + (n - 1)t_{n-2}, \tag{40}$$

mà Rothe đã nghĩ ra vào năm 1800 để lập bảng $t_n$ cho các giá trị $n$ nhỏ. Các giá trị với $n \ge 0$ là $1, 1, 2, 4, 10, 26, 76, 232, 764, 2620, 9496, \ldots\,$.

Đếm theo một cách khác, chúng ta hãy giả sử rằng có $k$ chu trình độ dài 2 và $(n - 2k)$ chu trình độ dài 1. Có $\binom{n}{2k}$ cách chọn các điểm bất động, và hệ số đa thức $(2k)!/(2!)^k$ là số cách sắp xếp các phần tử còn lại thành $k$ phép chuyển trí phân biệt được; chia cho $k!$ để làm cho các phép chuyển trí không phân biệt được, do đó chúng ta thu được

$$t_n = \sum_{k=0}^{\lfloor n/2\rfloor} t_n(k), \qquad t_n(k) = \frac{n!}{(n - 2k)!\,2^k k!}. \tag{41}$$

Đáng tiếc là tổng này không có dạng đóng đơn giản (trừ khi chúng ta chọn coi đa thức Hermite $i^n 2^{-n/2} H_n(-i/\sqrt{2})$ là đơn giản), vì vậy chúng ta phải nhờ đến hai cách tiếp cận gián tiếp để hiểu rõ hơn về $t_n$:
- a) Chúng ta có thể tìm hàm sinh

$$\sum_n t_n z^n / n! = e^{z + z^2/2}; \tag{42}$$

xem bài tập 25.
- b) Chúng ta có thể xác định dáng điệu tiệm cận của $t_n$. Đây là một bài toán giàu tính gợi mở, bởi vì nó liên quan đến một số kỹ thuật tổng quát sẽ hữu ích cho chúng ta trong các mối liên hệ khác, nên chúng ta sẽ kết thúc mục này bằng một phân tích về dáng điệu tiệm cận của $t_n$.

<!-- [Vol. 3 | Book Page 63 | PDF Page 74] -->

Bước đầu tiên trong việc phân tích dáng điệu tiệm cận của $(41)$ là xác định vị trí đóng góp chính cho tổng. Vì

$$\frac{t_n(k + 1)}{t_n(k)} = \frac{(n - 2k)(n - 2k - 1)}{2(k + 1)}, \tag{43}$$

chúng ta có thể thấy rằng các số hạng tăng dần từ $k = 0$ cho đến khi $t_n(k + 1) \approx t_n(k)$ khi $k$ xấp xỉ $\frac{1}{2}(n - \sqrt{n})$; sau đó chúng giảm về không khi $k$ vượt quá $\frac{1}{2}n$. Đóng góp chính rõ ràng đến từ lân cận của $k = \frac{1}{2}(n - \sqrt{n})$. Thông thường người ta thích đặt đóng góp chính tại giá trị $0$ hơn, nên chúng ta viết

$$k = \frac{1}{2}(n - \sqrt{n}) + x, \tag{44}$$

và chúng ta sẽ khảo sát độ lớn của $t_n(k)$ như một hàm của $x$.

Một cách hữu ích để khử các giai thừa trong $t_n(k)$ là sử dụng xấp xỉ Stirling, Phương trình 1.2.11.2–(18). Vì mục đích này, sẽ rất thuận tiện (như chúng ta sẽ thấy ngay sau đây) nếu giới hạn $x$ trong khoảng

$$-n^{\epsilon + 1/4} \le x \le n^{\epsilon + 1/4}, \tag{45}$$

trong đó $\epsilon = 0.001$, chẳng hạn, để có thể đưa vào một số hạng sai số. Một phép tính hơi vất vả, mà tác giả đã tính bằng tay vào những năm 60 nhưng ngày nay dễ dàng thực hiện được với sự trợ giúp của đại số máy tính, mang lại công thức

$$\begin{aligned}
t_n(k) = \exp\bigl(&\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - 2x^2/\sqrt{n} - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi \\
&- \tfrac{4}{3}x^3/n + 2x/\sqrt{n} + \tfrac{1}{3}/\sqrt{n} - \tfrac{4}{3}x^4/n\sqrt{n} + O(n^{5\epsilon - 3/4})\bigr).
\end{aligned} \tag{46}$$

Sự giới hạn đối với $x$ trong $(45)$ có thể được biện minh bởi sự kiện là chúng ta có thể đặt $x = \pm n^{\epsilon + 1/4}$ để nhận được một cận trên cho tất cả các số hạng bị loại bỏ, cụ thể là

$$e^{-2n^{2\epsilon}} \exp\bigl(\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi + O(n^{3\epsilon - 1/4})\bigr), \tag{47}$$

và nếu nhân biểu thức này với $n$, chúng ta nhận được một cận trên cho tổng của các số hạng bị loại trừ. Cận trên này có bậc nhỏ hơn các số hạng mà chúng ta sẽ tính cho $x$ trong miền giới hạn $(45)$, do thừa số $\exp(-2n^{2\epsilon})$, vốn nhỏ hơn nhiều so với bất kỳ đa thức nào theo $n$.

Hiển nhiên chúng ta có thể đưa thừa số

$$\exp\bigl(\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi + \tfrac{1}{3}/\sqrt{n}\bigr) \tag{48}$$

ra ngoài tổng, và điều này để lại cho chúng ta nhiệm vụ tính tổng

$$\begin{aligned}
\exp\bigl(&{-2x^2}/\sqrt{n} - \tfrac{4}{3}x^3/n + 2x/\sqrt{n} - \tfrac{4}{3}x^4/n\sqrt{n} + O(n^{5\epsilon - 3/4})\bigr) \\
&= \exp\left(\frac{-2x^2}{\sqrt{n}}\right)\left(1 - \frac{4}{3}\frac{x^3}{n} + \frac{x^6}{n^2}\right)\left(1 + 2\frac{x}{\sqrt{n}} + 2\frac{x^2}{n}\right) \\
&\qquad\qquad\qquad\qquad \times \left(1 - \frac{4}{3}\frac{x^4}{n\sqrt{n}}\right)\bigl(1 + O(n^{9\epsilon - 3/4})\bigr)
\end{aligned} \tag{49}$$

<!-- [Vol. 3 | Book Page 64 | PDF Page 75] -->

trên miền $x = \alpha, \alpha + 1, \ldots, \beta - 2, \beta - 1$, trong đó $-\alpha$ và $\beta$ xấp xỉ bằng $n^{\epsilon + 1/4}$ (và không nhất thiết là các số nguyên). Công thức lấy tổng Euler, Phương trình 1.2.11.2–(10), có thể được viết thành

$$\begin{aligned}
\sum_{\alpha \le x < \beta} f(x) &= \int_\alpha^\beta f(x)\,dx - \frac{1}{2}f(x)\Big|_\alpha^\beta \\
&\quad + \frac{1}{2}B_2 \frac{f'(x)}{1!}\Big|_\alpha^\beta + \cdots + \frac{1}{m + 1}B_{m+1}\frac{f^{(m)}(x)}{m!}\Big|_\alpha^\beta + R_{m+1},
\end{aligned} \tag{50}$$

bằng cách tịnh tiến khoảng lấy tổng. Ở đây $|R_m| \le \bigl(4/(2\pi)^m\bigr)\int_\alpha^\beta |f^{(m)}(x)|\,dx$. Nếu chúng ta đặt $f(x) = x^t \exp(-2x^2/\sqrt{n})$, trong đó $t$ là một số nguyên không âm cố định, công thức lấy tổng Euler sẽ cho một chuỗi tiệm cận cho $\sum f(x)$ khi $n \to \infty$, vì

$$f^{(m)}(x) = n^{(t-m)/4} g^{(m)}(n^{-1/4}x), \qquad g(y) = y^t e^{-2y^2}, \tag{51}$$

và $g(y)$ là một hàm cư xử tốt độc lập với $n$. Đạo hàm $g^{(m)}(y)$ bằng $e^{-2y^2}$ nhân với một đa thức theo $y$, do đó $R_m = O(n^{(t+1-m)/4})\int_{-\infty}^{+\infty} |g^{(m)}(y)|\,dy = O(n^{(t+1-m)/4})$. Hơn nữa, nếu chúng ta thay $\alpha$ và $\beta$ bởi $-\infty$ và $+\infty$ ở vế phải của $(50)$, chúng ta mắc một sai số tối đa là $O\bigl(\exp(-2n^\epsilon)\bigr)$ ở mỗi số hạng. Như vậy

$$\sum_{\alpha \le x < \beta} f(x) = \int_{-\infty}^\infty f(x)\,dx + O(n^{-m}), \qquad \text{với mọi } m \ge 0; \tag{52}$$

chỉ có tích phân là thực sự đáng kể, với cách chọn $f(x)$ cụ thể này! Tích phân đó không khó tính (xem bài tập 26), vì vậy chúng ta có thể nhân bung ra và lấy tổng công thức $(49)$, thu được $\sqrt{\pi/2}\bigl(n^{1/4} - \frac{1}{24}n^{-1/4} + O(n^{-1/2})\bigr)$. Do đó

$$t_n = \frac{1}{\sqrt{2}}n^{n/2} e^{-n/2 + \sqrt{n} - 1/4}\bigl(1 + \tfrac{7}{24}n^{-1/2} + O(n^{-3/4})\bigr). \tag{53}$$

Thực ra các số hạng $O$ ở đây lẽ ra phải có thêm $9\epsilon$ ở số mũ, nhưng các biến đổi của chúng ta làm rõ rằng lượng $9\epsilon$ này sẽ biến mất nếu chúng ta giữ độ chính xác cao hơn trong các phép tính trung gian. Về nguyên tắc, phương pháp chúng ta đã sử dụng có thể được mở rộng để thu được $O(n^{-k})$ với bất kỳ $k$ nào, thay vì $O(n^{-3/4})$. Chuỗi tiệm cận này cho $t_n$ lần đầu tiên được xác định (bằng một phương pháp khác) bởi Moser và Wyman, *Canadian J. Math.* **7** (1955), 159–168.

Phương pháp mà chúng ta đã sử dụng để suy ra $(53)$ là một kỹ thuật cực kỳ hữu ích cho phân tích tiệm cận, được giới thiệu bởi P. S. Laplace [*Mémoires Acad. Sci.* Paris (1782), 1–88]; nó được thảo luận dưới tên gọi "đánh đổi phần đuôi" (trading tails) trong *CMath*, §9.4. Để xem thêm các ví dụ và phần mở rộng của kỹ thuật đánh đổi phần đuôi, hãy xem phần kết của Mục 5.2.2.

### BÀI TẬP

**1.** $[16]$ Hai bảng $(P, Q)$ nào tương ứng với mảng hai dòng

$$\begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\ 6 & 4 & 9 & 5 & 7 & 1 & 2 & 8 & 3 \end{pmatrix},$$

<!-- [Vol. 3 | Book Page 65 | PDF Page 76] -->

trong cách xây dựng của Định lý A? Mảng hai dòng nào tương ứng với hai bảng

$$P = \begin{array}{|c|c|c|}
\hline
1 & 4 & 7 \\
\hline
2 & 8 & \multicolumn{1}{c}{} \\
\cline{1-2}
5 & 9 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|}
\hline
1 & 3 & 7 \\
\hline
4 & 5 & \multicolumn{1}{c}{} \\
\cline{1-2}
8 & 9 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\quad ?$$

**2.** $[M21]$ Chứng minh rằng $(q, p)$ thuộc lớp $t$ đối với $(16)$ khi và chỉ khi $t$ là số lượng lớn nhất các chỉ số $i_1, \ldots, i_t$ sao cho

$$p_{i_1} < p_{i_2} < \cdots < p_{i_t} = p, \qquad q_{i_1} < q_{i_2} < \cdots < q_{i_t} = q.$$

► **3.** $[M24]$ Chỉ ra rằng phép tương ứng được định nghĩa trong chứng minh của Định lý A cũng có thể được thực hiện bằng cách xây dựng một bảng như sau:

$$\begin{array}{lccccc}
\text{Dòng } 0 & 1 & 3 & 5 & 6 & 8 \\
\text{Dòng } 1 & 7 & 2 & 9 & 5 & 3 \\
\text{Dòng } 2 & \infty & 7 & \infty & 9 & 5 \\
\text{Dòng } 3 & & \infty & & \infty & 7 \\
\text{Dòng } 4 & & & & & \infty
\end{array}$$

Ở đây dòng $0$ và dòng $1$ hợp thành mảng hai dòng đã cho. Với $k \ge 1$, dòng $k + 1$ được tạo thành từ dòng $k$ theo thủ tục sau:
- a) Đặt $p \leftarrow \infty$.
- b) Gọi cột $j$ là cột ngoài cùng bên trái mà tại đó dòng $k$ chứa một số nguyên $< p$, nhưng dòng $k + 1$ đang để trống. Nếu không tồn tại cột nào như vậy, và nếu $p = \infty$, thì dòng $k + 1$ đã hoàn tất; nếu không tồn tại cột nào như vậy và $p < \infty$, quay lại bước (a).
- c) Chèn $p$ vào cột $j$ ở dòng $k + 1$, sau đó đặt $p$ bằng phần tử ở cột $j$ của dòng $k$ và quay lại bước (b).

Một khi bảng đã được xây dựng theo cách này, hàng $k$ của $P$ bao gồm những số nguyên ở dòng $k$ không nằm ở dòng $(k + 1)$; hàng $k$ của $Q$ bao gồm những số nguyên ở dòng $0$ xuất hiện trong một cột có chứa $\infty$ ở dòng $k + 1$.

► **4.** $[M30]$ Giả sử $a_1 \ldots a_{j-1} a_j \ldots a_n$ là một hoán vị của các phần tử phân biệt, và giả sử rằng $1 < j \le n$. Hoán vị $a_1 \ldots a_{j-2} a_j a_{j-1} a_{j+1} \ldots a_n$, thu được bằng cách đổi chỗ $a_{j-1}$ với $a_j$, được gọi là "chấp nhận được" (admissible) nếu thỏa mãn một trong hai điều kiện:
- i) $j \ge 3$ và $a_{j-2}$ nằm giữa $a_{j-1}$ và $a_j$; hoặc
- ii) $j < n$ và $a_{j+1}$ nằm giữa $a_{j-1}$ và $a_j$.

Ví dụ, có đúng ba phép đổi chỗ chấp nhận được có thể thực hiện trên hoán vị $1\ 5\ 4\ 6\ 8\ 3\ 7$; chúng ta có thể đổi chỗ $1$ và $5$ vì $1 < 4 < 5$; chúng ta có thể đổi chỗ $8$ và $3$ vì $3 < 6 < 8$ (hoặc vì $3 < 7 < 8$); nhưng chúng ta không thể đổi chỗ $5$ và $4$, hay $3$ và $7$.
- a) Chứng minh rằng một phép đổi chỗ chấp nhận được không làm thay đổi bảng $P$ được tạo thành từ hoán vị bằng cách chèn liên tiếp các phần tử $a_1, a_2, \ldots, a_n$ vào một bảng ban đầu rỗng.
- b) Ngược lại, chứng minh rằng hai hoán vị bất kỳ có cùng bảng $P$ đều có thể được biến đổi thành nhau thông qua một dãy gồm một hoặc nhiều phép đổi chỗ chấp nhận được. [*Gợi ý:* Giả sử hình dạng của $P$ là $(n_1, n_2, \ldots, n_m)$, hãy chỉ ra rằng bất kỳ hoán vị nào tương ứng với $P$ đều có thể được biến đổi thành "hoán vị chính tắc" $P_{m1} \ldots P_{mn_m} \ldots P_{21} \ldots P_{2n_2} P_{11} \ldots P_{1n_1}$ bằng một dãy các phép đổi chỗ chấp nhận được.]

► **5.** $[M22]$ Gọi $P$ là bảng tương ứng với hoán vị $a_1 a_2 \ldots a_n$; hãy sử dụng bài tập 4 để chứng minh rằng $P^T$ là bảng tương ứng với $a_n \ldots a_2 a_1$.

<!-- [Vol. 3 | Book Page 66 | PDF Page 77] -->

**6.** $[M26]$ (M. P. Schützenberger.) Giả sử $\pi$ là một phép đối hợp có $k$ điểm bất động. Chứng minh rằng bảng tương ứng với $\pi$, trong chứng minh của hệ quả Định lý B, có đúng $k$ cột có độ dài lẻ.

**7.** $[M20]$ (C. Schensted.) Gọi $P$ là bảng tương ứng với hoán vị $a_1 a_2 \ldots a_n$. Chứng minh rằng số *cột* trong $P$ là độ dài lớn nhất $c$ của một dãy con tăng $a_{i_1} < a_{i_2} < \cdots < a_{i_c}$, với $i_1 < i_2 < \cdots < i_c$; số *hàng* trong $P$ là độ dài lớn nhất $r$ của một dãy con giảm $a_{j_1} > a_{j_2} > \cdots > a_{j_r}$ với $j_1 < j_2 < \cdots < j_r$.

**8.** $[M18]$ (P. Erdős, G. Szekeres.) Chứng minh rằng bất kỳ hoán vị nào chứa nhiều hơn $n^2$ phần tử đều có một dãy con đơn điệu có độ dài lớn hơn $n$; nhưng có những hoán vị của $n^2$ phần tử không có dãy con đơn điệu nào có độ dài lớn hơn $n$. [*Gợi ý:* Xem bài tập trước.]

**9.** $[M24]$ Tiếp tục bài tập 8, hãy tìm một công thức "đơn giản" cho số lượng chính xác các hoán vị của $\{1, 2, \ldots, n^2\}$ không có dãy con đơn điệu nào có độ dài lớn hơn $n$.

**10.** $[M20]$ Chứng minh rằng $P$ là một bảng khi Thuật toán S kết thúc, nếu ban đầu nó là một bảng.

**11.** $[20]$ Nếu chỉ biết các giá trị của $r$ và $s$ sau khi Thuật toán S kết thúc, liệu có thể khôi phục $P$ về trạng thái ban đầu của nó hay không?

**12.** $[M24]$ Bước S3 được thực hiện bao nhiêu lần, nếu Thuật toán S được sử dụng lặp đi lặp lại để xóa tất cả các phần tử của một bảng $P$ có hình dạng $(n_1, n_2, \ldots, n_m)$? Giá trị nhỏ nhất của đại lượng này, lấy trên tất cả các hình dạng có $n_1 + n_2 + \cdots + n_m = n$, là bao nhiêu?

**13.** $[M28]$ Chứng minh Định lý C.

**14.** $[M43]$ Tìm một phép chứng minh trực tiếp hơn cho Định lý D, phần (c).

**15.** $[M20]$ Có bao nhiêu hoán vị của đa tập hợp $\{l \cdot a, m \cdot b, n \cdot c\}$ có tính chất là, khi ta đọc hoán vị từ trái sang phải, số lượng chữ $c$ không bao giờ vượt quá số lượng chữ $b$, và số lượng chữ $b$ không bao giờ vượt quá số lượng chữ $a$? (Ví dụ, $a\ a\ b\ c\ a\ b\ b\ c\ a\ c\ a$ là một hoán vị như vậy.)

**16.** $[M08]$ Quan hệ thứ tự bộ phận được biểu diễn bởi $(39)$ có thể được sắp xếp tôpô theo bao nhiêu cách?

**17.** $[HM25]$ Đặt

$$\begin{aligned}
g(x_1, x_2, \ldots, x_n; y) &= x_1\,\Delta(x_1 + y, x_2, \ldots, x_n) + x_2\,\Delta(x_1, x_2 + y, \ldots, x_n) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + \cdots + x_n\,\Delta(x_1, x_2, \ldots, x_n + y).
\end{aligned}$$

Chứng minh rằng

$$g(x_1, x_2, \ldots, x_n; y) = \left(x_1 + x_2 + \cdots + x_n + \binom{n}{2}y\right)\Delta(x_1, x_2, \ldots, x_n).$$

[*Gợi ý:* Đa thức $g$ là thuần nhất (tất cả các số hạng đều có cùng bậc tổng); và nó phản đối xứng theo các biến $x$ (đổi chỗ $x_i$ và $x_j$ làm đổi dấu của $g$).]

**18.** $[HM30]$ Tổng quát hóa bài tập 17, hãy tính tổng

$$x_1^m\,\Delta(x_1 + y, x_2, \ldots, x_n) + x_2^m\,\Delta(x_1, x_2 + y, \ldots, x_n) + \cdots + x_n^m\,\Delta(x_1, x_2, \ldots, x_n + y),$$

khi $m \ge 0$.

<!-- [Vol. 3 | Book Page 67 | PDF Page 78] -->

**19.** $[M40]$ Tìm một công thức cho số cách điền vào một mảng giống như một bảng nhưng bị cắt bỏ mất hai ô ở phía bên trái của hàng $1$; ví dụ,

![Sơ đồ Bài tập 19](../../assets/vol3/fig_05_01_4_ex19.png)

là một hình dạng như vậy. (Các hàng và các cột phải theo thứ tự tăng dần, giống như trong các bảng thông thường.)

Nói cách khác, có bao nhiêu bảng có hình dạng $(n_1, n_2, \ldots, n_m)$ trên các phần tử $\{1, 2, \ldots, n_1 + \cdots + n_m\}$ có cả hai phần tử $1$ và $2$ nằm ở hàng đầu tiên?

**20.** $[M24]$ Chứng minh rằng số cách đánh nhãn các nút của một cây cho trước bằng các phần tử $\{1, 2, \ldots, n\}$, sao cho nhãn của mỗi nút nhỏ hơn nhãn của các hậu duệ của nó, bằng $n!$ chia cho tích của các kích thước cây con (số nút trong mỗi cây con). Ví dụ, số cách đánh nhãn các nút của

![Sơ đồ cây Bài tập 20](../../assets/vol3/fig_05_01_4_ex20_tree.png)

là $11! / 11 \cdot 4 \cdot 1 \cdot 5 \cdot 1 \cdot 2 \cdot 3 \cdot 1 \cdot 1 \cdot 1 \cdot 1 = 10 \cdot 9 \cdot 8 \cdot 7 \cdot 6$. (Hãy so sánh với Định lý H.)

**21.** $[HM31]$ (R. M. Thrall.) Giả sử $n_1 > n_2 > \cdots > n_m$ chỉ định hình dạng của một "bảng dịch chuyển" (shifted tableau) trong đó hàng $i + 1$ bắt đầu lệch sang phải một vị trí so với hàng $i$; ví dụ, một bảng dịch chuyển có hình dạng $(7, 5, 4, 1)$ có dạng như sơ đồ

![Sơ đồ bảng dịch chuyển Bài tập 21](../../assets/vol3/fig_05_01_4_ex21_shifted_tableau.png)

Chứng minh rằng số cách đặt các số nguyên $1, 2, \ldots, n = n_1 + n_2 + \cdots + n_m$ vào các bảng dịch chuyển có hình dạng $(n_1, n_2, \ldots, n_m)$, sao cho các hàng và các cột theo thứ tự tăng dần, bằng $n!$ chia cho tích của các "độ dài móc suy rộng"; một móc suy rộng có độ dài $11$, tương ứng với ô ở hàng $1$ cột $2$, đã được tô đậm trong sơ đồ trên. (Các móc trong phần "cầu thang ngược" của mảng, ở phía bên trái, có hình chữ U nghiêng $90^\circ$, thay vì hình chữ L.) Như vậy có

$$17! / 12 \cdot 11 \cdot 8 \cdot 7 \cdot 5 \cdot 4 \cdot 1 \cdot 9 \cdot 6 \cdot 5 \cdot 3 \cdot 2 \cdot 5 \cdot 4 \cdot 2 \cdot 1 \cdot 1$$

cách điền vào hình dạng đó với các hàng và các cột theo thứ tự tăng dần.

**22.** $[M39]$ Có bao nhiêu cách điền vào một mảng có hình dạng $(n_1, n_2, \ldots, n_m)$ bằng các phần tử lấy từ tập hợp $\{1, 2, \ldots, N\}$ *cho phép lặp lại*, sao cho các hàng là

<!-- [Vol. 3 | Book Page 68 | PDF Page 79] -->

không giảm và các cột là tăng ngặt? Ví dụ, hình dạng $m$ hàng đơn giản $(1, 1, \ldots, 1)$ có thể được điền theo $\binom{N}{m}$ cách; hình dạng $1$ hàng $(m)$ có thể được điền theo $\binom{m+N-1}{m}$ cách; hình vuông nhỏ $(2, 2)$ theo $\frac{1}{3}\binom{N+1}{2}\binom{N}{2}$ cách.

► **23.** $[HM30]$ (D. André.) Có bao nhiêu cách, $A_n$, để đặt các số $\{1, 2, \ldots, n\}$ vào mảng gồm $n$ ô

![Sơ đồ cầu thang Bài tập 23](../../assets/vol3/fig_05_01_4_ex23_staircase.png)

sao cho các hàng và các cột đều theo thứ tự tăng dần? Hãy tìm hàm sinh $g(z) = \sum A_n z^n / n!$.

**24.** $[M28]$ Chứng minh rằng

$$\begin{aligned}
\sum_{\substack{q_1 + \cdots + q_n = t \\ 0 \le q_1, \ldots, q_n \le m}} &\binom{m}{q_1} \ldots \binom{m}{q_n} \Delta(q_1, \ldots, q_n)^2 \\
&= n! \binom{nm - (n^2 - n)}{t - \frac{1}{2}(n^2 - n)} \binom{m}{n - 1} \binom{m}{n - 2} \ldots \binom{m}{0} \Delta(n - 1, \ldots, 0)^2.
\end{aligned}$$

[*Gợi ý:* Chứng minh rằng $\Delta(k_1 + n - 1, \ldots, k_n) = \Delta(m - k_n + n - 1, \ldots, m - k_1)$; phân rã một bảng $n \times (m - n + 1)$ theo cách tương tự như $(38)$; và biến đổi tổng giống như trong cách suy ra $(36)$.]

**25.** $[M20]$ Tại sao $(42)$ lại là hàm sinh cho các phép đối hợp?

**26.** $[HM21]$ Tính $\int_{-\infty}^\infty x^t \exp(-2x^2/\sqrt{n})\,dx$ khi $t$ là một số nguyên không âm.

**27.** $[M24]$ Giả sử $Q$ là một bảng Young trên $\{1, 2, \ldots, n\}$; gọi phần tử $i$ nằm ở hàng $r_i$ và cột $c_i$. Ta nói rằng $i$ nằm "phía trên" $j$ khi $r_i < r_j$.
- a) Chứng minh rằng, với $1 \le i < n$, $i$ nằm phía trên $i + 1$ khi và chỉ khi $c_i \ge c_{i+1}$.
- b) Giả sử $Q$ sao cho $(P, Q)$ tương ứng với hoán vị

$$\begin{pmatrix} 1 & 2 & \ldots & n \\ a_1 & a_2 & \ldots & a_n \end{pmatrix},$$

chứng minh rằng $i$ nằm phía trên $i + 1$ khi và chỉ khi $a_i > a_{i+1}$. (Do đó chúng ta có thể xác định số lượng mạch tăng (runs) trong hoán vị khi chỉ biết $Q$. Kết quả này là của M. P. Schützenberger.)
- c) Chứng minh rằng, với $1 \le i < n$, $i$ nằm phía trên $i + 1$ trong $Q$ khi và chỉ khi $i + 1$ nằm phía trên $i$ trong $Q^S$.

**28.** $[M43]$ Chứng minh rằng độ dài trung bình của dãy con tăng dài nhất của một hoán vị ngẫu nhiên của $\{1, 2, \ldots, n\}$ tiệm cận với $2\sqrt{n}$. (Đây là độ dài trung bình của hàng $1$ trong phép tương ứng của Định lý A.)

**29.** $[HM25]$ Chứng minh rằng một hoán vị ngẫu nhiên của $n$ phần tử có một dãy con tăng có độ dài $\ge l$ với xác suất $\le \binom{n}{l}/l!$. Xác suất này là $O(1/\sqrt{n})$ khi $l = e\sqrt{n} + O(1)$, và là $O\bigl(\exp(-c\sqrt{n})\bigr)$ khi $l = 3\sqrt{n}$, $c = 6\ln 3 - 6$.

**30.** $[M41]$ (M. P. Schützenberger.) Chỉ ra rằng phép toán đi từ $P$ sang $P^S$ là một trường hợp riêng của một phép toán áp dụng được cho *bất kỳ* tập hợp có thứ tự bộ phận hữu hạn nào, chứ không chỉ riêng cho một bảng: Hãy đánh nhãn các phần tử của một tập hợp có thứ tự bộ phận bằng các số nguyên

<!-- [Vol. 3 | Book Page 69 | PDF Page 80] -->

$\{1, 2, \ldots, n\}$ sao cho thứ tự bộ phận tương thích với cách đánh nhãn. Tìm một cách đánh nhãn đối ngẫu tương tự như $(26)$, bằng cách lần lượt xóa các nhãn $1, 2, \ldots$ đồng thời di chuyển các nhãn khác theo cách tương tự như Thuật toán S và đặt $\mathit{1}, \mathit{2}, \ldots$ vào các vị trí vừa bỏ trống. Chỉ ra rằng phép toán này, khi được lặp lại trên cách đánh nhãn đối ngẫu theo thứ tự số học ngược lại, sẽ mang lại cách đánh nhãn ban đầu; và hãy khám phá các tính chất khác của phép toán đó.

**31.** $[HM30]$ Gọi $x_n$ là số cách đặt $n$ quân xe không ăn lẫn nhau trên một bàn cờ $n \times n$, trong đó mỗi cách sắp xếp đều không đổi qua phép đối xứng qua cả hai đường chéo. Như vậy, $x_4 = 6$. (Các phép đối hợp chỉ đòi hỏi phải đối xứng qua một đường chéo. Bài tập 5.1.3–19 xem xét một bài toán liên quan.) Hãy tìm dáng điệu tiệm cận của $x_n$.

**32.** $[HM21]$ Chứng minh rằng $t_n$ là giá trị kỳ vọng của $X^n$, khi $X$ là một biến ngẫu nhiên phân phối chuẩn có trung bình bằng $1$ và phương sai bằng $1$.

**33.** $[M25]$ (O. H. Mitchell, 1881.) Đúng hay sai: $\Delta(a_1, a_2, \ldots, a_m)/\Delta(1, 2, \ldots, m)$ là một số nguyên khi $a_1, a_2, \ldots, a_m$ là các số nguyên.

**34.** $[25]$ (T. Nakayama, 1940.) Chứng minh rằng nếu một hình dạng bảng chứa một móc có độ dài $ab$, thì nó chứa một móc có độ dài $a$.

► **35.** $[30]$ (A. P. Hillman và R. M. Grassl, 1976.) Một cách sắp xếp các số nguyên không âm $p_{ij}$ trong một hình dạng bảng được gọi là một *phân hoạch phẳng của $m$* (plane partition of $m$) nếu $\sum p_{ij} = m$ và

$$p_{i1} \ge \cdots \ge p_{in_i}, \qquad p_{1j} \ge \cdots \ge p_{n'_j j}, \qquad \text{với } 1 \le i \le n'_1,\ 1 \le j \le n_1,$$

khi có $n_i$ ô ở hàng $i$ và $n'_j$ ô ở cột $j$. Nó được gọi là một *phân hoạch phẳng ngược* (reverse plane partition) nếu thay vào đó

$$p_{i1} \le \cdots \le p_{in_i}, \qquad p_{1j} \le \cdots \le p_{n'_j j}, \qquad \text{với } 1 \le i \le n'_1,\ 1 \le j \le n_1.$$

Xét thuật toán sau đây, tác động lên các phân hoạch phẳng ngược của một hình dạng cho trước và xây dựng một mảng số khác $q_{ij}$ có cùng hình dạng:
- **G1.** [Khởi tạo.] Đặt $q_{ij} \leftarrow 0$ với $1 \le j \le n_i$ và $1 \le i \le n'_1$. Sau đó đặt $j \leftarrow 1$.
- **G2.** [Tìm ô khác không.] Nếu $p_{n'_j j} > 0$, đặt $i \leftarrow n'_j$, $k \leftarrow j$, và chuyển sang bước G3. Ngược lại, nếu $j < n_1$, tăng $j$ thêm $1$ và lặp lại bước này. Ngược lại thì dừng (mảng $p$ lúc này toàn số không).
- **G3.** [Giảm $p$.] Giảm $p_{ik}$ đi $1$.
- **G4.** [Di chuyển lên trên hoặc sang phải.] Nếu $i > 1$ và $p_{(i-1)k} > p_{ik}$, giảm $i$ đi $1$ và quay lại G3. Ngược lại, nếu $k < n_i$, tăng $k$ thêm $1$ và quay lại G3.
- **G5.** [Tăng $q$.] Tăng $q_{ij}$ thêm $1$ và quay lại G2. $\blacksquare$

Chứng minh rằng cách xây dựng này xác định một tương ứng một-một giữa các phân hoạch phẳng ngược của $m$ và các nghiệm của phương trình

$$m = \sum h_{ij} q_{ij},$$

trong đó các số $h_{ij}$ là các độ dài móc của hình dạng đó, bằng cách thiết kế một thuật toán tính lại các $p$ từ các $q$.

**36.** $[HM27]$ (R. P. Stanley, 1971.) (a) Chứng minh rằng số lượng phân hoạch phẳng ngược của $m$ trong một hình dạng cho trước là $[z^m]\,1 / \prod (1 - z^{h_{ij}})$, trong đó các số $h_{ij}$ là các độ dài móc của hình dạng đó. (b) Suy ra Định lý H từ kết quả này. [*Gợi ý:* Số lượng phân hoạch tiệm cận khi $m \to \infty$ là bao nhiêu?]

<!-- [Vol. 3 | Book Page 70 | PDF Page 81] -->

**37.** $[M20]$ (P. A. MacMahon, 1912.) Hàm sinh cho tất cả các phân hoạch phẳng là gì? (Hệ số của $z^m$ phải là tổng số phân hoạch phẳng của $m$ khi hình dạng bảng không bị giới hạn.)

► **38.** $[M30]$ (Greene, Nijenhuis, và Wilf, 1979.) Chúng ta có thể xây dựng một đồ thị có hướng không có chu trình trên các ô $T$ của bất kỳ hình dạng bảng cho trước nào bằng cách cho các cung chạy từ mỗi ô đến các ô khác trong móc của nó; khi đó bán bậc ra của ô $(i, j)$ sẽ là $d_{ij} = h_{ij} - 1$, trong đó $h_{ij}$ là độ dài móc. Giả sử chúng ta sinh một đường đi ngẫu nhiên trong đồ thị có hướng này bằng cách chọn một ô bắt đầu ngẫu nhiên $(i, j)$ và chọn tiếp các cung một cách ngẫu nhiên, cho đến khi đi tới một ô ở góc mà từ đó không có lối ra. Mỗi lựa chọn ngẫu nhiên được thực hiện theo phân phối đều.
- a) Gọi $(a, b)$ là một ô ở góc của $T$, và gọi $I = \{i_0, \ldots, i_k\}$ và $J = \{j_0, \ldots, j_l\}$ là các tập hợp gồm các hàng và các cột với $i_0 < \cdots < i_k = a$ và $j_0 < \cdots < j_l = b$. Đồ thị có hướng chứa $\binom{k+l}{k}$ đường đi có tập hợp hàng và tập hợp cột tương ứng là $I$ và $J$; gọi $P(I, J)$ là xác suất để đường đi ngẫu nhiên là một trong số các đường đi này. Chứng minh rằng $P(I, J) = 1 / (n\,d_{i_0 b} \ldots d_{i_{k-1} b}\,d_{a j_0} \ldots d_{a j_{l-1}})$, trong đó $n = |T|$.
- b) Đặt $f(T) = n! / \prod h_{ij}$. Chứng minh rằng đường đi ngẫu nhiên kết thúc tại góc $(a, b)$ với xác suất $f\bigl(T \setminus \{(a, b)\}\bigr)/f(T)$.
- c) Chỉ ra rằng kết quả của phần (b) chứng minh Định lý H và cũng cho chúng ta một cách để sinh một bảng ngẫu nhiên có hình dạng $T$, với tất cả $f(T)$ bảng đều có khả năng xảy ra như nhau.

**39.** $[M38]$ (I. M. Pak và A. V. Stoyanovskii, 1992.) Giả sử $P$ là một mảng có hình dạng $(n_1, \ldots, n_m)$ đã được điền bởi một hoán vị bất kỳ của các số nguyên $\{1, \ldots, n\}$, trong đó $n = n_1 + \cdots + n_m$. Thủ tục sau đây, tương tự như thuật toán "sàng lên" (siftup) trong Mục 5.2.3, có thể được sử dụng để chuyển đổi $P$ thành một bảng. Nó cũng xác định một mảng $Q$ có cùng hình dạng, có thể được dùng để cung cấp một phép chứng minh tổ hợp cho Định lý H.
- **P1.** [Lặp theo $(i, j)$.] Thực hiện các bước P2 và P3 cho tất cả các ô $(i, j)$ của mảng, theo thứ tự từ điển ngược (nghĩa là từ dưới lên trên, và từ phải sang trái trong mỗi hàng); sau đó dừng lại.
- **P2.** [Sửa $P$ tại $(i, j)$.] Đặt $K \leftarrow P_{ij}$ và thực hiện Thuật toán $\text{S}'$ (xem bên dưới).
- **P3.** [Điều chỉnh $Q$.] Đặt $Q_{ik} \leftarrow Q_{i(k+1)} + 1$ với $j \le k < s$, và đặt $Q_{is} \leftarrow i - r$. $\blacksquare$

Ở đây Thuật toán $\text{S}'$ giống hệt như Thuật toán S của Schützenberger, ngoại trừ việc các bước S1 và S2 được tổng quát hóa đôi chút:
- **$\text{S1}'$.** [Khởi tạo.] Đặt $r \leftarrow i$, $s \leftarrow j$.
- **$\text{S2}'$.** [Xong chưa?] Nếu $K \lesssim P_{(r+1)s}$ và $K \lesssim P_{r(s+1)}$, đặt $P_{rs} \leftarrow K$ và kết thúc.

(Thuật toán S về cơ bản là trường hợp riêng $i = 1$, $j = 1$, $K = \infty$.)

Ví dụ, Thuật toán P chỉnh đốn một mảng cụ thể có hình dạng $(3, 3, 2)$ theo cách sau đây, nếu chúng ta quan sát nội dung của hai mảng $P$ và $Q$ vào lúc bắt đầu bước P2, với $P_{ij}$ được in đậm:

$$\begin{aligned}
P &=
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & 4 \\ \hline 3 & \mathbf{2} & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & 4 \\ \hline \mathbf{3} & 2 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & \mathbf{4} \\ \hline 2 & 3 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & \mathbf{6} & 4 \\ \hline 2 & 3 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline \mathbf{1} & 3 & 4 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & \mathbf{5} \\ \hline 1 & 3 & 4 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & \mathbf{8} & 4 \\ \hline 1 & 3 & 5 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \mathbf{7} & 3 & 4 \\ \hline 1 & 5 & 8 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array} \\[8pt]
Q &=
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & -1 \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & 0 & -1 \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}
\end{aligned}$$

<!-- [Vol. 3 | Book Page 71 | PDF Page 82] -->

Kết quả cuối cùng là

$$P = \begin{array}{|c|c|c|}
\hline
1 & 3 & 4 \\
\hline
2 & 5 & 8 \\
\hline
6 & 7 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|}
\hline
1 & -2 & -1 \\
\hline
0 & -1 & 0 \\
\hline
1 & 0 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,.$$

- a) Nếu $P$ chỉ đơn giản là một mảng $1 \times n$, Thuật toán P sắp xếp nó thành $\begin{array}{|c|c|c|}\hline 1 & \ldots & n \\ \hline\end{array}\,$. Hãy giải thích mảng $Q$ sẽ chứa gì trong trường hợp đó.
- b) Trả lời cùng câu hỏi đó nếu $P$ có kích thước $n \times 1$ thay vì $1 \times n$.
- c) Chứng minh rằng, trong trường hợp tổng quát, chúng ta sẽ có

$$-b_{ij} \le Q_{ij} \le r_{ij},$$

trong đó $b_{ij}$ là số ô nằm phía dưới $(i, j)$ và $r_{ij}$ là số ô nằm bên phải. Như vậy, số giá trị khả dĩ cho $Q_{ij}$ đúng bằng $h_{ij}$, kích thước của móc thứ $(i, j)$.
- d) Định lý H sẽ được chứng minh một cách kiến thiết nếu chúng ta có thể chỉ ra rằng Thuật toán P xác định một tương ứng một-một giữa $n!$ cách điền vào hình dạng ban đầu và các cặp mảng đầu ra $(P, Q)$, trong đó $P$ là một bảng và các phần tử của $Q$ thỏa mãn điều kiện của phần (c). Do đó chúng ta muốn tìm một phép nghịch đảo của Thuật toán P. Với những hoán vị ban đầu nào thì Thuật toán P tạo ra mảng $2 \times 2$ là $Q = \binom{0\ -1}{0\ \phantom{-}0}$?
- e) Hoán vị ban đầu nào được Thuật toán P chuyển đổi thành hai mảng

$$P = \begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 7 & 11 & 15 \\
\hline
2 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 9 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & 12 & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|c|c|c|}
\hline
-2 & -3 & -1 & -1 & 1 & 0 \\
\hline
3 & -2 & -1 & 0 & \multicolumn{2}{c}{} \\
\cline{1-4}
0 & -1 & 0 & \multicolumn{3}{c}{\qquad ?} \\
\cline{1-3}
-1 & 0 & \multicolumn{4}{c}{} \\
\cline{1-2}
0 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}$$

- f) Hãy thiết kế một thuật toán đảo ngược Thuật toán P, khi cho bất kỳ cặp mảng $(P, Q)$ nào sao cho $P$ là một bảng và $Q$ thỏa mãn điều kiện của phần (c). [*Gợi ý:* Xây dựng một cây có hướng có các đỉnh là các ô $(i, j)$, với các cung

$$\begin{aligned}
(i, j) &\to (i, j - 1) \quad \text{nếu } P_{i(j-1)} > P_{(i-1)j}; \\
(i, j) &\to (i - 1, j) \quad \text{nếu } P_{i(j-1)} < P_{(i-1)j}.
\end{aligned}$$

Trong ví dụ của phần (e) chúng ta có cây

![Cây có hướng Bài tập 39(f)](../../assets/vol3/fig_05_01_4_ex39f_tree.png)

Các đường đi của cây này nắm giữ chìa khóa để đảo ngược Thuật toán P.]

**40.** $[HM43]$ Giả sử một bảng Young ngẫu nhiên đã được xây dựng bằng cách lần lượt đặt các số $1, 2, \ldots, n$ sao cho mỗi khả năng đều có xác suất xảy ra như nhau khi một số mới được đặt vào. Ví dụ, bảng $(1)$ sẽ thu được với xác suất $\frac{1}{1} \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{4} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{4} \cdot \frac{1}{4} \cdot \frac{1}{5} \cdot \frac{1}{4} \cdot \frac{1}{5} \cdot \frac{1}{4}$ khi sử dụng thủ tục này.

Chứng minh rằng, với xác suất cao, hình dạng thu được $(n_1, n_2, \ldots, n_m)$ sẽ có $m \approx \sqrt{6n}$ và $\sqrt{k} + \sqrt{n_{k+1}} \approx \sqrt{m}$ với $0 \le k \le m$.

<!-- [Vol. 3 | Book Page 72 | PDF Page 83] -->

**41.** $[25]$ (*Sự lộn xộn trong thư viện.*) Những người dùng vãng lai của một thư viện thường đặt sách trở lại kệ sai vị trí. Một cách để đo mức độ lộn xộn hiện có trong một thư viện là xét số lần tối thiểu chúng ta phải lấy một cuốn sách ra khỏi một vị trí và chèn nó vào một vị trí khác, trước khi tất cả các cuốn sách được khôi phục về đúng thứ tự.

Vì vậy, giả sử $\pi = a_1 a_2 \ldots a_n$ là một hoán vị của $\{1, 2, \ldots, n\}$. Một "thao tác xóa-chèn" làm thay đổi $\pi$ thành

$$a_1 \ldots a_{i-1} a_{i+1} \ldots a_j a_i a_{j+1} \ldots a_n \qquad \text{hoặc} \qquad a_1 \ldots a_j a_i a_{j+1} \ldots a_{i-1} a_{i+1} \ldots a_n,$$

với $i$ và $j$ nào đó. Gọi $\operatorname{dis}(\pi)$ là số thao tác xóa-chèn tối thiểu để sắp xếp $\pi$ về đúng thứ tự. Liệu $\operatorname{dis}(\pi)$ có thể được biểu diễn theo các đặc trưng đơn giản hơn của $\pi$ hay không?

► **42.** $[30]$ (*Sự lộn xộn trong bộ gen.*) DNA của loài *Lobelia fervens* có các gen xuất hiện theo trình tự $g_7^R g_1 g_2 g_4 g_5 g_3 g_6^R$, trong đó $g_7^R$ biểu thị phép phản xạ trái-phải của $g_7$; các gen tương tự cũng xuất hiện ở cây thuốc lá, nhưng theo thứ tự $g_1 g_2 g_3 g_4 g_5 g_6 g_7$. Hãy chỉ ra rằng cần năm thao tác "lật" (flip) trên các xâu con để đi từ $g_1 g_2 g_3 g_4 g_5 g_6 g_7$ đến $g_7^R g_1 g_2 g_4 g_5 g_3 g_6^R$. (Một thao tác lật biến $\alpha \beta \gamma$ thành $\alpha \beta^R \gamma$, khi $\alpha$, $\beta$, và $\gamma$ là các xâu.)

**43.** $[35]$ Tiếp tục bài tập trước, hãy chỉ ra rằng cần tối đa $n + 1$ thao tác lật để sắp xếp bất kỳ cách sắp xếp lại nào của $g_1 g_2 \ldots g_n$. Hãy xây dựng các ví dụ đòi hỏi $n + 1$ thao tác lật, với mọi $n > 3$.

**44.** $[M37]$ Chỉ ra rằng số thao tác lật trung bình cần thiết để sắp xếp một cách bố trí ngẫu nhiên của $n$ gen lớn hơn $n - H_n$, nếu tất cả $2^n n!$ cách sắp xếp lại bộ gen đều có khả năng xảy ra như nhau.
