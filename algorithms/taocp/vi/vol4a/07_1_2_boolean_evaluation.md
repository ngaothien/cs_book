<!-- [Vol. 4A | Book Page 96 | PDF Page 113] -->
<a id="page-96"></a>

## 7.1.2. Tính giá trị hàm Boole (Boolean Evaluation)

Mục tiêu tiếp theo của chúng ta là nghiên cứu cách tính giá trị hiệu quả các hàm Boole, tương tự như cách chúng ta đã nghiên cứu việc tính giá trị đa thức trong Mục 4.6.4. Một hướng tự nhiên để khảo sát chủ đề này là xem xét các dây chuyền phép toán cơ bản, tương tự như các dây chuyền đa thức đã thảo luận trong mục đó.

Một *dây chuyền Boole* (Boolean chain), đối với các hàm $n$ biến $(x_1, \dots, x_n)$, là một dãy $(x_{n+1}, \dots, x_{n+r})$ có tính chất là mỗi bước kết hợp hai trong số các bước đứng trước:

$$x_i = x_{j(i)} \circ_i x_{k(i)}, \qquad \text{với } n + 1 \le i \le n + r, \tag{1}$$

trong đó $1 \le j(i) < i$ và $1 \le k(i) < i$, còn $\circ_i$ là một trong mười sáu toán tử hai ngôi ở Bảng 7.1.1–1. Ví dụ, khi $n = 3$, hai dây chuyền

$$\begin{aligned}
x_4 &= x_1 \land x_2 \\
x_5 &= \bar{x}_1 \land x_3 \\
x_6 &= x_4 \lor x_5
\end{aligned}
\qquad\qquad \text{và} \qquad\qquad
\begin{aligned}
x_4 &= x_2 \oplus x_3 \\
x_5 &= x_1 \land x_4 \\
x_6 &= x_3 \oplus x_5
\end{aligned} \tag{2}$$

đều tính giá trị hàm "mux" (hợp kênh) hay hàm "nếu-thì-ngược-lại" (if-then-else) $x_6 = (x_1?\ x_2:\ x_3)$, nhận giá trị $x_2$ hoặc $x_3$ tùy thuộc vào việc $x_1$ bằng $1$ (đúng) hay $0$ (sai).

<!-- [Vol. 4A | Book Page 97 | PDF Page 114] -->
<a id="page-97"></a>

(Chú ý rằng ví dụ bên trái trong (2) sử dụng ký hiệu rút gọn '$x_5 = \bar{x}_1 \land x_3$' để chỉ định phép toán NOTBUT, thay vì dạng '$x_5 = x_1 \mathbin{\overline{\subset}} x_3$' xuất hiện trong Bảng 7.1.1–1. Điểm chính yếu là, bất kể dùng ký hiệu nào, mỗi bước của một dây chuyền Boole đều là một tổ hợp Boole của hai kết quả trước đó.)

Các dây chuyền Boole tương ứng một cách tự nhiên với các mạch điện tử, trong đó mỗi bước trong dây chuyền tương ứng với một "cổng" (gate) có hai đầu vào và một đầu ra. Các kỹ sư điện theo truyền thống thường biểu diễn các dây chuyền Boole trong (2) bằng các sơ đồ mạch như

![Sơ đồ mạch cho các dây chuyền Boole (3)](../../assets/vol4a/eq_7_1_2_3.png)

$$\tag{3}$$

Họ cần thiết kế các mạch tiết kiệm chi phí dưới nhiều ràng buộc công nghệ khác nhau; chẳng hạn, một số cổng có thể đắt hơn các cổng khác, một số đầu ra có thể cần được khuếch đại nếu tái sử dụng, bố cục mạch có thể cần phải phẳng hoặc gần phẳng, một số đường đi có thể cần phải ngắn. Nhưng mối quan tâm chính của chúng ta trong cuốn sách này là phần mềm chứ không phải phần cứng, nên ta không phải lo lắng về những điều như vậy. Đối với mục đích của chúng ta, mọi cổng đều có chi phí như nhau, và mọi đầu ra đều có thể được tái sử dụng bao nhiêu lần tùy ý. (Nói theo thuật ngữ chuyên ngành, các dây chuyền Boole của chúng ta quy về các mạch mà trong đó mọi cổng đều có độ vào (fan-in) bằng $2$ và độ ra (fan-out) không giới hạn.)

Hơn nữa, chúng ta sẽ biểu diễn các dây chuyền Boole dưới dạng các cây nhị phân như

![Sơ đồ cây nhị phân cho các dây chuyền Boole (4)](../../assets/vol4a/eq_7_1_2_4.png)

$$\tag{4}$$

thay vì sử dụng các sơ đồ mạch như (3). Những cây nhị phân như vậy sẽ có các cây con chồng lấp nhau khi các bước trung gian của dây chuyền được sử dụng nhiều hơn một lần. Mọi nút trong đều được gán nhãn bằng một toán tử hai ngôi; các nút ngoài được gán nhãn bằng một số nguyên $k$, biểu thị biến $x_k$. Nhãn '$\oslash$' (hay dấu '$<$' nằm trong vòng tròn) ở cây bên trái của (4) biểu thị toán tử NOTBUT, vì $\bar{x} \land y = [x < y]$; tương tự, toán tử BUTNOT, $x \land \bar{y}$, có thể được biểu diễn bằng nhãn nút là dấu '$>$' nằm trong vòng tròn.

Nhiều dây chuyền Boole khác nhau có thể có cùng một sơ đồ cây. Chẳng hạn, cây bên trái của (4) cũng biểu diễn dây chuyền

$$x_4 = \bar{x}_1 \land x_3, \qquad x_5 = x_1 \land x_2, \qquad x_6 = x_5 \lor x_4.$$

Bất kỳ phép sắp xếp tôpô nào đối với các nút của cây cũng đều mang lại một dây chuyền tương đương.

Cho một hàm Boole $f$ gồm $n$ biến, ta thường muốn tìm một dây chuyền Boole sao cho $x_{n+r} = f(x_1, \dots, x_n)$, trong đó $r$ nhỏ nhất có thể. *Độ phức tạp tổ hợp* (combinational complexity) $C(f)$ của một hàm $f$ là độ dài của dây chuyền ngắn nhất tính được hàm đó. Để tránh dài dòng không cần thiết, chúng ta sẽ gọi đơn giản $C(f)$ là "chi phí của $f$". Hàm mux trong các ví dụ trên của chúng ta có chi phí bằng $3$, bởi vì ta có thể chứng minh bằng cách thử vét cạn rằng nó không thể được tạo ra bởi bất kỳ dây chuyền Boole nào có độ dài bằng $2$.

Các biểu diễn dạng chuẩn tuyển (DNF) và dạng chuẩn hội (CNF) của $f$, mà chúng ta đã nghiên cứu trong Mục 7.1.1, hiếm khi cho ta biết nhiều về $C(f)$, bởi lẽ các sơ đồ tính toán hiệu quả hơn đáng kể

<!-- [Vol. 4A | Book Page 98 | PDF Page 115] -->
<a id="page-98"></a>

thường hoàn toàn khả thi. Ví dụ, trong phần thảo luận ngay sau công thức 7.1.1–(30), chúng ta đã thấy rằng hàm bốn biến có vẻ ngẫu nhiên với bảng chân trị $1100\ 1001\ 0000\ 1111$ không có biểu thức DNF nào ngắn hơn

$$(\bar{x}_1 \land \bar{x}_2 \land \bar{x}_3) \lor (\bar{x}_1 \land \bar{x}_3 \land \bar{x}_4) \lor (x_2 \land x_3 \land x_4) \lor (x_1 \land x_2). \tag{5}$$

Công thức này tương ứng với một dây chuyền Boole gồm $10$ bước. Nhưng hàm đó cũng có thể được biểu diễn một cách khéo léo hơn dưới dạng

$$\bigl(((x_2 \land \bar{x}_4) \oplus \bar{x}_3) \land \bar{x}_1\bigr) \oplus x_2, \tag{6}$$

nên độ phức tạp của nó tối đa là $4$.

Làm thế nào có thể khám phá ra những công thức không hề hiển nhiên như (6)? Chúng ta sẽ thấy rằng máy tính có thể tìm ra các dây chuyền tốt nhất cho các hàm bốn biến mà không cần phải thực hiện một khối lượng công việc khổng lồ. Dù vậy, các kết quả thu được vẫn có thể gây kinh ngạc, ngay cả đối với những người đã có nhiều kinh nghiệm về đại số Boole. Những ví dụ điển hình của hiện tượng này có thể được nhìn thấy trong Hình 9, nơi minh họa các hàm bốn biến có lẽ được quan tâm nhiều nhất nói chung, đó là những hàm đối xứng qua mọi hoán vị của các biến.

Hãy xét, ví dụ, hàm $S_2(x_1, x_2, x_3, x_4)$, mà theo Hình 9 ta có

$$\begin{array}{l@{\qquad\qquad}l}
x_1 & 0000\ 0000\ 1111\ 1111 \\
x_2 & 0000\ 1111\ 0000\ 1111 \\
x_3 & 0011\ 0011\ 0011\ 0011 \\
x_4 & 0101\ 0101\ 0101\ 0101 \\
x_5 = x_1 \oplus x_3 & 0011\ 0011\ 1100\ 1100 \\
x_6 = x_1 \oplus x_2 & 0000\ 1111\ 1111\ 0000 \\
x_7 = x_3 \oplus x_4 & 0110\ 0110\ 0110\ 0110 \\
x_8 = x_5 \lor x_6 & 0011\ 1111\ 1111\ 1100 \\
x_9 = x_6 \oplus x_7 & 0110\ 1001\ 1001\ 0110 \\
x_{10} = x_8 \land \bar{x}_9 & 0001\ 0110\ 0110\ 1000
\end{array} \tag{7}$$

Các bảng chân trị được trình bày ở đây để ta có thể dễ dàng kiểm tra từng bước của phép tính. Bước $x_8$ mang lại một hàm nhận giá trị đúng bất cứ khi nào $x_1 \ne x_2$ hoặc $x_1 \ne x_3$; và $x_9 = x_1 \oplus x_2 \oplus x_3 \oplus x_4$ là hàm chẵn lẻ (parity function) $(x_1 + x_2 + x_3 + x_4) \bmod 2$. Do đó kết quả cuối cùng, $x_{10}$, nhận giá trị đúng chính xác khi có đúng hai biến trong $\{x_1, x_2, x_3, x_4\}$ bằng $1$; đây là những trường hợp vừa thỏa mãn $x_8$ vừa có tính chẵn lẻ là chẵn.

Một số sơ đồ tính toán khác trong Hình 9 cũng có thể được giải thích bằng trực giác. Nhưng một số dây chuyền, chẳng hạn như dây chuyền cho $S_{1,4}$, thực sự vô cùng đáng kinh ngạc.

Chú ý rằng kết quả trung gian $x_6$ được sử dụng hai lần trong (7). Trên thực tế, không thể có dây chuyền sáu bước nào cho hàm $S_2(x_1, x_2, x_3, x_4)$ nếu không tái sử dụng hai lần một biểu thức con trung gian nào đó; các công thức đại số ngắn nhất cho $S_2$, bao gồm cả những công thức đối xứng đẹp đẽ như

$$\bigl((x_1 \land x_2) \lor (x_3 \land x_4)\bigr) \oplus \bigl((x_1 \lor x_2) \land (x_3 \lor x_4)\bigr), \tag{8}$$

đều có chi phí bằng $7$. Nhưng Hình 9 cho thấy các hàm đối xứng khác của bốn biến đều có thể được tính giá trị một cách tối ưu thông qua các cây nhị phân "thuần túy", không có các cây con chồng lấp ngoại trừ tại các nút ngoài (vốn biểu diễn các biến).

<!-- [Vol. 4A | Book Page 99 | PDF Page 116] -->
<a id="page-99"></a>

![Hình 9. Các dây chuyền Boole tối ưu cho các hàm đối xứng bốn biến.](../../assets/vol4a/fig_7_1_2_9.png)

Tổng quát, nếu $f(x_1, \dots, x_n)$ là một hàm Boole bất kỳ, ta nói *độ dài* (length) $L(f)$ của nó là số lượng toán tử hai ngôi trong công thức ngắn nhất của $f$. Hiển nhiên $L(f) \ge C(f)$; và ta có thể dễ dàng kiểm chứng rằng $L(f) = C(f)$ bất cứ khi nào $n \le 3$, bằng cách xét mười bốn kiểu cơ bản của các hàm 3 biến trong 7.1.1–(95). Nhưng chúng ta vừa thấy rằng $L(S_2) = 7$ lớn hơn $C(S_2) = 6$ khi $n = 4$, và trên thực tế $L(f)$ hầu như luôn lớn hơn đáng kể so với $C(f)$ khi $n$ lớn (xem bài tập 49).

*Độ sâu* (depth) $D(f)$ của một hàm Boole $f$ là một thước đo quan trọng khác về độ phức tạp cố hữu của nó: Ta nói độ sâu của một dây chuyền Boole là độ dài của đường đi hướng xuống dài nhất trong sơ đồ cây của nó, và $D(f)$ là độ sâu nhỏ nhất có thể đạt được khi xét tất cả các dây chuyền Boole cho $f$. Tất cả các dây chuyền minh họa trong Hình 9 không chỉ có chi phí nhỏ nhất mà còn có độ sâu nhỏ nhất — ngoại trừ hai trường hợp $S_{2,3}$ và $S_{1,2}$, nơi ta không thể đồng thời đạt được chi phí $6$ và độ sâu $3$. Công thức

$$S_{2,3}(x_1, x_2, x_3, x_4) = \bigl((x_1 \land x_2) \oplus (x_3 \land x_4)\bigr) \lor \bigl((x_1 \lor x_2) \land (x_3 \oplus x_4)\bigr) \tag{9}$$

chứng tỏ rằng $D(S_{2,3}) = 3$, và một công thức tương tự cũng hoạt động cho $S_{1,2}$.

**Các dây chuyền tối ưu cho $n = 4$.** Các phép tính vét cạn cho các hàm 4 biến hoàn toàn khả thi bởi vì những hàm như vậy chỉ có $2^{16} = 65{,}536$ bảng chân trị khả dĩ. Thực tế, ta chỉ cần xét một nửa số bảng chân trị đó, bởi vì phần bù $\bar{f}$ của bất kỳ hàm $f$ nào cũng có cùng chi phí, độ dài và độ sâu với chính $f$.

<!-- [Vol. 4A | Book Page 100 | PDF Page 117] -->
<a id="page-100"></a>

Ta hãy gọi $f(x_1, \dots, x_n)$ là *chuẩn tắc* (normal) nếu $f(0, \dots, 0) = 0$, và tổng quát hơn,

$$f(x_1, \dots, x_n) \oplus f(0, \dots, 0) \tag{10}$$

là "dạng chuẩn tắc hóa" (normalization) của $f$. Bất kỳ dây chuyền Boole nào cũng có thể được chuẩn tắc hóa bằng cách chuẩn tắc hóa từng bước của nó và thực hiện những thay đổi thích hợp đối với các toán tử; bởi lẽ nếu $(\hat{x}_1, \dots, \hat{x}_{i-1})$ là các dạng chuẩn tắc hóa của $(x_1, \dots, x_{i-1})$ và nếu $x_i = x_{j(i)} \circ_i x_{k(i)}$ như trong (1), thì $\hat{x}_i$ rõ ràng là một hàm hai ngôi của $\hat{x}_{j(i)}$ và $\hat{x}_{k(i)}$. (Bài tập 7 trình bày một ví dụ.) Do đó, không mất tính tổng quát, ta có thể giới hạn việc xem xét trong phạm vi các dây chuyền Boole chuẩn tắc.

Chú ý rằng một dây chuyền Boole là chuẩn tắc khi và chỉ khi mỗi toán tử hai ngôi $\circ_i$ của nó là chuẩn tắc. Và chỉ có tám toán tử hai ngôi chuẩn tắc — trong đó có ba toán tử là $\perp$, $\mathsf{L}$, và $\mathsf{R}$ là tầm thường. Vì vậy ta có thể giả sử rằng mọi dây chuyền Boole đáng quan tâm đều được tạo thành từ năm toán tử $\land$, $\overline{\subset}$, $\overline{\supset}$, $\lor$, và $\oplus$, được ký hiệu tương ứng bởi $\land$, $<$, $>$, $\lor$, và $+$ bên trong các vòng tròn ở Hình 9. Hơn nữa, ta có thể giả sử rằng $j(i) < k(i)$ ở mỗi bước.

Có $2^{15} = 32{,}768$ hàm chuẩn tắc gồm bốn biến, và ta có thể tính độ dài của chúng không mấy khó khăn bằng cách liệt kê có hệ thống tất cả các hàm có độ dài $0$, $1$, $2$, v.v. Thật vậy, $L(f) = r$ suy ra rằng $f = g \circ h$ với $g$ và $h$ nào đó, trong đó $L(g) + L(h) = r - 1$ và $\circ$ là một trong năm toán tử chuẩn tắc không tầm thường; vì vậy ta có thể tiến hành như sau:

**Thuật toán L** (*Tìm các độ dài chuẩn tắc*). Thuật toán này xác định $L(f)$ cho tất cả các bảng chân trị chuẩn tắc $0 \le f < 2^{2^n-1}$, bằng cách xây dựng các danh sách chứa mọi hàm chuẩn tắc khác không có độ dài $r$ với $r \ge 0$.

- **L1.** [Khởi tạo.] Đặt $L(0) \leftarrow 0$ và $L(f) \leftarrow \infty$ với $1 \le f < 2^{2^n-1}$. Sau đó, với $1 \le k \le n$, đặt $L(x_k) \leftarrow 0$ và đưa $x_k$ vào danh sách $0$, trong đó

$$x_k = (2^{2^n} - 1)/(2^{2^{n-k}} + 1) \tag{11}$$

là bảng chân trị của $x_k$. (Xem bài tập 8.) Cuối cùng, đặt $c \leftarrow 2^{2^n-1} - n - 1$; $c$ là số vị trí mà tại đó $L(f) = \infty$.
- **L2.** [Lặp theo $r$.] Thực hiện bước L3 với $r = 1, 2, \dots$; rốt cuộc thuật toán sẽ kết thúc khi $c$ giảm về $0$.
- **L3.** [Lặp theo $j$ và $k$.] Thực hiện bước L4 với $j = 0, 1, \dots$, và $k = r - 1 - j$, chừng nào $j \le k$.
- **L4.** [Lặp theo $g$ và $h$.] Thực hiện bước L5 với mọi $g$ trong danh sách $j$ và mọi $h$ trong danh sách $k$. (Nếu $j = k$, chỉ cần giới hạn $h$ ở những hàm *đứng sau* $g$ trong danh sách $k$.)
- **L5.** [Lặp theo $f$.] Thực hiện bước L6 với $f = g \mathbin{\&} h$, $f = \bar{g} \mathbin{\&} h$, $f = g \mathbin{\&} \bar{h}$, $f = g \mathbin{|} h$, và $f = g \oplus h$. (Ở đây $g \mathbin{\&} h$ biểu thị phép AND theo từng bit của hai số nguyên $g$ và $h$; ta đang biểu diễn các bảng chân trị bằng các số nguyên trong hệ nhị phân.)
- **L6.** [$f$ có mới không?] Nếu $L(f) = \infty$, đặt $L(f) \leftarrow r$, $c \leftarrow c - 1$, và đưa $f$ vào danh sách $r$. Kết thúc thuật toán nếu $c = 0$. $\blacksquare$

Bài tập 10 chỉ ra rằng một thủ tục tương tự sẽ tính được tất cả các độ sâu $D(f)$.

Với thêm một chút công sức, trên thực tế ta có thể sửa đổi Thuật toán L để nó tìm ra các cận trên tốt hơn cho $C(f)$, bằng cách tính một vectơ bit heuristic $\phi(f)$ được gọi là

<!-- [Vol. 4A | Book Page 101 | PDF Page 118] -->
<a id="page-101"></a>

**Bảng 1**
SỐ LƯỢNG HÀM BỐN BIẾN CÓ ĐỘ PHỨC TẠP CHO TRƯỚC

$$\begin{array}{rrr@{\qquad\qquad}rrr@{\qquad\qquad}rrr}
\hline
C(f) & \text{Số lớp} & \text{Số hàm} & L(f) & \text{Số lớp} & \text{Số hàm} & D(f) & \text{Số lớp} & \text{Số hàm} \\
\hline
0 & 2 & 10 & 0 & 2 & 10 & 0 & 2 & 10 \\
1 & 2 & 60 & 1 & 2 & 60 & 1 & 2 & 60 \\
2 & 5 & 456 & 2 & 5 & 456 & 2 & 17 & 1458 \\
3 & 20 & 2474 & 3 & 20 & 2474 & 3 & 179 & 56456 \\
4 & 34 & 10624 & 4 & 34 & 10624 & 4 & 22 & 7552 \\
5 & 75 & 24184 & 5 & 75 & 24184 & 5 & 0 & 0 \\
6 & 72 & 25008 & 6 & 68 & 24640 & 6 & 0 & 0 \\
7 & 12 & 2720 & 7 & 16 & 3088 & 7 & 0 & 0 \\
\hline
\end{array}$$

"dấu chân" (footprint) của $f$. Một dây chuyền Boole chuẩn tắc chỉ có thể bắt đầu theo $5\binom{n}{2}$ cách khác nhau, vì bước đầu tiên $x_{n+1}$ phải là $x_1 \land x_2$ hoặc $\bar{x}_1 \land x_2$ hoặc $x_1 \land \bar{x}_2$ hoặc $x_1 \lor x_2$ hoặc $x_1 \oplus x_2$ hoặc $x_1 \land x_3$ hoặc $\cdots$ hoặc $x_{n-1} \oplus x_n$. Giả sử $\phi(f)$ là một vectơ bit có độ dài $5\binom{n}{2}$ và $U(f)$ là một cận trên của $C(f)$, với tính chất sau: Mỗi bit $1$ trong $\phi(f)$ tương ứng với bước đầu tiên của một dây chuyền Boole nào đó tính được $f$ trong $U(f)$ bước.

Các cặp $(U(f), \phi(f))$ như vậy có thể được tính bằng cách mở rộng chiến lược cơ bản của Thuật toán L. Ban đầu ta đặt $U(f) \leftarrow 1$ và đặt $\phi(f)$ bằng một vectơ thích hợp $0\dots 010\dots 0$, cho tất cả các hàm $f$ có chi phí bằng $1$. Sau đó, với $r = 2, 3, \dots$, ta tiến hành tìm các hàm $f = g \circ h$ trong đó $U(g) + U(h) = r - 1$, giống như trước, nhưng với hai thay đổi: (1) Nếu dấu chân của $g$ và $h$ có ít nhất một phần tử chung, cụ thể là nếu $\phi(g) \mathbin{\&} \phi(h) \ne 0$, thì ta biết rằng $C(f) \le r - 1$, nên ta có thể giảm $U(f)$ nếu trước đó nó $\ge r$. (2) Nếu chi phí của $g \circ h$ bằng (nhưng không nhỏ hơn) cận trên hiện tại $U(f)$ của ta, ta có thể đặt $\phi(f) \leftarrow \phi(f) \mathbin{|} (\phi(g) \mathbin{|} \phi(h))$ nếu $U(f) = r$, và đặt $\phi(f) \leftarrow \phi(f) \mathbin{|} (\phi(g) \mathbin{\&} \phi(h))$ nếu $U(f) = r - 1$. Bài tập 11 sẽ trình bày chi tiết.

Hóa ra phương pháp heuristic dấu chân này đủ mạnh để tìm ra các dây chuyền có chi phí tối ưu $U(f) = C(f)$ cho tất cả các hàm $f$ khi $n = 4$. Hơn nữa, lát nữa chúng ta sẽ thấy rằng dấu chân cũng giúp giải quyết các bài toán tính giá trị phức tạp hơn.

Theo Bảng 7.1.1–5, $2^{16} = 65{,}536$ hàm bốn biến chỉ thuộc về $222$ lớp phân biệt khi ta bỏ qua những khác biệt nhỏ do hoán vị các biến và/hoặc lấy phần bù các giá trị. Thuật toán L và các biến thể của nó dẫn đến bảng thống kê tổng thể được trình bày trong Bảng 1.

**\*Tính giá trị với bộ nhớ tối thiểu.** Giả sử các giá trị Boole $x_1, \dots, x_n$ xuất hiện trong $n$ thanh ghi, và chúng ta muốn tính giá trị một hàm bằng cách thực hiện một dãy các phép toán có dạng

$$x_{j(i)} \leftarrow x_{j(i)} \circ_i x_{k(i)}, \qquad \text{với } 1 \le i \le r, \tag{12}$$

trong đó $1 \le j(i) \le n$ và $1 \le k(i) \le n$ còn $\circ_i$ là một toán tử hai ngôi. Khi kết thúc tính toán, giá trị hàm mong muốn phải xuất hiện trong một trong các thanh ghi. Chẳng hạn, khi $n = 3$, dãy bốn bước

$$\begin{aligned}
x_1 &\leftarrow x_1 \oplus x_2 \\
x_3 &\leftarrow x_3 \land x_1 \\
x_2 &\leftarrow x_2 \land \bar{x}_1 \\
x_3 &\leftarrow x_3 \lor x_2
\end{aligned}
\qquad
\begin{array}{lll}
(x_1 = 00001111 & x_2 = 00110011 & x_3 = 01010101) \\
(x_1 = 00111100 & x_2 = 00110011 & x_3 = 01010101) \\
(x_1 = 00111100 & x_2 = 00110011 & x_3 = 00010100) \\
(x_1 = 00111100 & x_2 = 00000011 & x_3 = 00010100) \\
(x_1 = 00111100 & x_2 = 00000011 & x_3 = 00010111)
\end{array} \tag{13}$$

<!-- [Vol. 4A | Book Page 102 | PDF Page 119] -->
<a id="page-102"></a>

tính trung vị $\langle x_1 x_2 x_3 \rangle$ và đặt kết quả vào vị trí ban đầu của $x_3$. (Tất cả tám khả năng của nội dung thanh ghi được hiển thị ở đây dưới dạng các bảng chân trị, trước và sau mỗi phép toán.)

Trên thực tế, ta có thể kiểm tra phép tính bằng cách chỉ làm việc với một bảng chân trị tại mỗi thời điểm, thay vì theo dõi cả ba bảng, nếu ta phân tích tình huống theo chiều ngược lại. Gọi $f_l(x_1, \dots, x_n)$ là hàm được tính bởi các bước $l, l + 1, \dots, r$ của dãy, lược bỏ $l - 1$ bước đầu tiên; như vậy, trong ví dụ của chúng ta, $f_2(x_1, x_2, x_3)$ sẽ là kết quả trong $x_3$ sau ba bước $x_3 \leftarrow x_3 \land x_1$, $x_2 \leftarrow x_2 \land \bar{x}_1$, $x_3 \leftarrow x_3 \lor x_2$. Khi đó hàm được tính trong thanh ghi $x_3$ bởi cả bốn bước là

$$f_1(x_1, x_2, x_3) = f_2(x_1 \oplus x_2, x_2, x_3). \tag{14}$$

Tương tự, $f_2(x_1, x_2, x_3) = f_3(x_1, x_2, x_3 \land x_1)$, $f_3(x_1, x_2, x_3) = f_4(x_1, x_2 \land \bar{x}_1, x_3)$, $f_4(x_1, x_2, x_3) = f_5(x_1, x_2, x_3 \lor x_2)$, và $f_5(x_1, x_2, x_3) = x_3$. Do đó ta có thể đi ngược từ $f_5$ về $f_4$ về $\cdots$ về $f_1$ bằng cách thao tác trên các bảng chân trị theo cách thích hợp.

Ví dụ, giả sử $f(x_1, x_2, x_3)$ là một hàm có bảng chân trị là

$$t = a_0 a_1 a_2 a_3 a_4 a_5 a_6 a_7;$$

khi đó bảng chân trị của $g(x_1, x_2, x_3) = f(x_1 \oplus x_2, x_2, x_3)$ là

$$u = a_0 a_1 a_6 a_7 a_4 a_5 a_2 a_3,$$

thu được bằng cách thay $a_x$ bởi $a_{x'}$, trong đó

$$x = (x_1 x_2 x_3)_2 \qquad \text{suy ra} \qquad x' = \bigl((x_1 \oplus x_2) x_2 x_3\bigr)_2.$$

Tương tự, bảng chân trị của, chẳng hạn, $h(x_1, x_2, x_3) = f(x_1, x_2, x_3 \land x_1)$ là

$$v = a_0 a_0 a_2 a_2 a_4 a_5 a_6 a_7.$$

Và ta có thể sử dụng các phép toán theo bit để tính $u$ và $v$ từ $t$ (xem 7.1.3–(83)):

$$\begin{aligned}
u &= t \oplus \bigl((t \oplus (t \gg 4) \oplus (t \ll 4)) \mathbin{\&} (00110011)_2\bigr); \tag{15} \\
v &= t \oplus \bigl((t \oplus (t \gg 1)) \mathbin{\&} (01010000)_2\bigr). \tag{16}
\end{aligned}$$

Gọi $C_m(f)$ là độ dài của một phép tính dùng bộ nhớ tối thiểu ngắn nhất cho $f$. Nguyên lý tính ngược cho ta biết rằng, nếu đã biết bảng chân trị của mọi hàm $f$ có $C_m(f) < r$, ta có thể dễ dàng tìm ra tất cả các bảng chân trị của những hàm có $C_m(f) = r$. Cụ thể, ta có thể giới hạn việc xem xét ở các hàm chuẩn tắc như trước. Sau đó, với mọi hàm chuẩn tắc $g$ sao cho $C_m(g) = r - 1$, ta có thể xây dựng $5n(n - 1)$ bảng chân trị cho

$$g(x_1, \dots, x_{j-1}, x_j \circ x_k, x_{j+1}, \dots, x_n) \tag{17}$$

và đánh dấu chúng với chi phí $r$ nếu trước đó chúng chưa được đánh dấu. Bài tập 14 chỉ ra rằng tất cả những bảng chân trị đó đều có thể được tính bằng cách thực hiện các phép toán theo bit đơn giản trên bảng chân trị của $g$.

Khi $n = 4$, tất cả ngoại trừ $13$ trong số $222$ kiểu hàm cơ bản hóa ra đều có $C_m(f) = C(f)$, nên chúng có thể được tính giá trị trong bộ nhớ tối thiểu mà không làm tăng chi phí. Cụ thể, tất cả các hàm đối xứng đều có tính chất này — mặc dù sự thật đó hoàn toàn không hiển nhiên chút nào nếu nhìn từ Hình 9. Năm lớp hàm

<!-- [Vol. 4A | Book Page 103 | PDF Page 120] -->
<a id="page-103"></a>

có $C(f) = 5$ nhưng $C_m(f) = 6$; tám lớp có $C(f) = 6$ nhưng $C_m(f) = 7$. Ví dụ thú vị nhất của loại sau có lẽ là hàm $(x_1 \lor x_2) \oplus (x_3 \lor x_4) \oplus (x_1 \land x_2 \land x_3 \land x_4)$, có chi phí bằng $6$ nhờ công thức

$$x_1 \oplus (x_3 \lor x_4) \oplus \bigl(x_2 \land (\bar{x}_1 \lor (x_3 \land x_4))\bigr), \tag{18}$$

nhưng nó không có dây chuyền dùng bộ nhớ tối thiểu nào có độ dài nhỏ hơn $7$. (Xem bài tập 15.)

**\*Xác định chi phí tối thiểu.** Giá trị chính xác của $C(f)$ có thể được tìm ra bằng cách nhận xét rằng mọi dây chuyền Boole tối ưu $(x_{n+1}, \dots, x_{n+r})$ cho $f$ hiển nhiên phải thỏa mãn ít nhất một trong ba điều kiện sau:

- i) $x_{n+r} = x_j \circ x_k$, trong đó $x_j$ và $x_k$ không sử dụng chung bất kỳ kết quả trung gian nào;
- ii) $x_{n+1} = x_j \circ x_k$, trong đó hoặc $x_j$ hoặc $x_k$ không được sử dụng trong các bước $x_{n+2}, \dots, x_{n+r}$;
- iii) Không thỏa mãn cả hai điều kiện trên, ngay cả khi các bước trung gian được đánh số lại.

Trong trường hợp (i), ta có $f = g \circ h$, với $C(g) + C(h) = r - 1$, và ta có thể gọi đây là phép xây dựng "từ trên xuống" (top-down). Trong trường hợp (ii), ta có $f(x_1, \dots, x_n) = g(x_1, \dots, x_{j-1}, x_j \circ x_k, x_{j+1}, \dots, x_n)$, với $C(g) = r - 1$; ta gọi phép xây dựng này là "từ dưới lên" (bottom-up).

Các dây chuyền tốt nhất chỉ sử dụng đệ quy các phép xây dựng từ trên xuống tương ứng với độ dài công thức nhỏ nhất, $L(f)$. Các dây chuyền tốt nhất chỉ sử dụng đệ quy các phép xây dựng từ dưới lên tương ứng với các phép tính dùng bộ nhớ tối thiểu, có độ dài $C_m(f)$. Chúng ta có thể làm tốt hơn nữa bằng cách pha trộn các phép xây dựng từ trên xuống với các phép xây dựng từ dưới lên; nhưng ta vẫn sẽ chưa thể biết chắc là mình đã tìm được $C(f)$, bởi vì một dây chuyền đặc biệt thuộc trường hợp (iii) có thể còn ngắn hơn.

May mắn thay, những dây chuyền đặc biệt như vậy rất hiếm, bởi vì chúng phải thỏa mãn những điều kiện khá mạnh, và chúng có thể được liệt kê vét cạn khi $n$ và $r$ không quá lớn. Ví dụ, bài tập 19 chứng minh rằng không tồn tại dây chuyền đặc biệt nào khi $r < n + 2$; và khi $n = 4$, $r = 6$, chỉ có $25$ dây chuyền đặc biệt khác biệt về bản chất mà không thể rút ngắn một cách hiển nhiên:

![25 dây chuyền đặc biệt khác biệt về bản chất cho n = 4, r = 6](../../assets/vol4a/fig_7_1_2_p103_special_chains.png)

Bằng cách thử có hệ thống $5^r$ khả năng trong mỗi dây chuyền đặc biệt, mỗi khả năng ứng với một cách gán một toán tử chuẩn tắc cho các nút trong của cây, ta sẽ tìm được ít nhất

<!-- [Vol. 4A | Book Page 104 | PDF Page 121] -->
<a id="page-104"></a>

một hàm $f$ trong mỗi lớp tương đương mà chi phí tối thiểu $C(f)$ chỉ có thể đạt được trong trường hợp (iii).

Trên thực tế, khi $n = 4$ và $r = 6$, $25 \cdot 5^6 = 390{,}625$ phép thử này chỉ mang lại duy nhất một lớp hàm không thể tính được trong $6$ bước bởi bất kỳ dây chuyền kết hợp từ-trên-xuống và từ-dưới-lên nào. Lớp bị thiếu đó, đại diện điển hình bởi hàm đối xứng từng phần $(\langle x_1 x_2 x_3 \rangle \lor x_4) \oplus (x_1 \land x_2 \land x_3)$, có thể đạt tới trong sáu bước bằng cách chuyên biệt hóa thích hợp một trong năm dây chuyền đầu tiên được minh họa ở trên; chẳng hạn, một cách là

$$\begin{aligned}
x_5 &= x_1 \land x_2, \quad x_6 = x_1 \lor x_2, \quad x_7 = x_3 \oplus x_5, \\
&\qquad\qquad\qquad x_8 = x_4 \land \bar{x}_5, \quad x_9 = x_6 \land x_7, \quad x_{10} = x_8 \lor x_9,
\end{aligned} \tag{19}$$

tương ứng với dây chuyền đặc biệt đầu tiên. Vì tất cả các hàm khác đều có $L(f) \le 7$, những phép tính thử nghiệm này đã xác lập được chi phí tối thiểu thực sự trong mọi trường hợp.

*Ghi chú lịch sử:* Những nỗ lực tập trung đầu tiên nhằm tính giá trị tối ưu mọi hàm Boole $f(w, x, y, z)$ đã được báo cáo trong *Annals of the Computation Laboratory of Harvard University* **27** (1951), nơi nhóm cộng sự của Howard Aiken trình bày các phương pháp heuristic và các bảng dữ liệu đồ sộ chứa những mạch chuyển mạch tốt nhất mà họ có thể xây dựng được. Thước đo chi phí $V(f)$ của họ khác với chi phí $C(f)$ mà chúng ta đang xét, bởi vì nó dựa trên số "lưới điều khiển" (control grids) của đèn điện tử chân không: Họ có bốn loại cổng, $\text{NOT}(f)$, $\text{NAND}(f, g)$, $\text{OR}(f_1, \dots, f_k)$, và $\text{AND}(f_1, \dots, f_k)$, có chi phí lần lượt là $1$, $2$, $k$, và $0$. Mọi đầu vào của $\text{NOT}$, $\text{NAND}$, hoặc $\text{OR}$ có thể là một biến, hoặc phần bù của một biến, hoặc kết quả của một cổng trước đó; mọi đầu vào của $\text{AND}$ bắt buộc phải là đầu ra của $\text{NOT}$ hoặc $\text{NAND}$ mà không đồng thời được sử dụng ở nơi khác.

Với những tiêu chí chi phí đó, một hàm có thể không có cùng chi phí với phần bù của nó. Chẳng hạn, người ta có thể tính $x \land y$ dưới dạng $\text{AND}(\text{NOT}(\bar{x}), \text{NOT}(\bar{y}))$, với chi phí $2$; nhưng chi phí của $\bar{x} \lor (\bar{y} \land \bar{z}) = \text{NAND}(x, \text{OR}(y, z))$ là $4$ trong khi phần bù của nó là $x \land (y \lor z) = \text{AND}(\text{NOT}(\bar{x}), \text{NAND}(\bar{y}, \bar{z}))$ chỉ tốn chi phí $3$. Do đó, các nhà nghiên cứu tại Harvard cần phải xem xét $402$ lớp hàm 4 biến khác biệt về bản chất thay vì $222$ lớp (xem lời giải bài tập 7.1.1–125). Tất nhiên vào thời đó họ làm việc chủ yếu bằng tay. Họ tìm thấy $V(f) < 20$ trong mọi trường hợp, ngoại trừ $64$ hàm tương đương với $S_{0,1}(w, x, y, z) \lor (S_2(w, x, y) \land z)$, mà họ tính giá trị bằng $20$ lưới điều khiển như sau:

$$\begin{aligned}
g_1 &= \text{AND}(\text{NOT}(\bar{w}), \text{NOT}(\bar{x})), \quad g_2 = \text{NAND}(\bar{y}, z), \\
&\qquad g_3 = \text{AND}(\text{NOT}(w), \text{NOT}(x)); \\
f &= \text{AND}\bigl(\text{NAND}(g_1, g_2), \text{NAND}(g_3, \text{AND}(\text{NOT}(\bar{y}), \text{NOT}(\bar{z}))), \\
&\qquad\qquad\qquad \text{NOT}(\text{AND}(\text{NOT}(g_3), \text{NOT}(\bar{y}), \text{NOT}(z))), \\
&\qquad\qquad\qquad\qquad\qquad \text{NOT}(\text{AND}(\text{NOT}(g_1), \text{NOT}(g_2), \text{NOT}(g_3)))\bigr).
\end{aligned} \tag{20}$$

Chương trình máy tính đầu tiên tìm ra các mạch được chứng minh là tối ưu đã được viết bởi Leo Hellerman [*IEEE Transactions* **EC-12** (1963), 198–223], người đã xác định số lượng cổng $\text{NOR}$ ít nhất cần thiết để tính giá trị bất kỳ hàm $f(x, y, z)$ cho trước nào. Ông yêu cầu mọi đầu vào của mọi cổng phải là một biến không lấy bù hoặc là đầu ra của một cổng trước đó; độ vào và độ ra bị giới hạn tối đa là $3$. Khi hai mạch có cùng số lượng cổng, ông ưu tiên chọn mạch có tổng số đầu vào nhỏ nhất.

<!-- [Vol. 4A | Book Page 105 | PDF Page 122] -->
<a id="page-105"></a>

**Bảng 2**
SỐ LƯỢNG HÀM NĂM BIẾN CÓ ĐỘ PHỨC TẠP CHO TRƯỚC

$$\begin{array}{rrr@{\qquad}rrr@{\qquad}rrr}
\hline
C(f) & \text{Số lớp} & \text{Số hàm} & L(f) & \text{Số lớp} & \text{Số hàm} & D(f) & \text{Số lớp} & \text{Số hàm} \\
\hline
0 & 2 & 12 & 0 & 2 & 12 & 0 & 2 & 12 \\
1 & 2 & 100 & 1 & 2 & 100 & 1 & 2 & 100 \\
2 & 5 & 1140 & 2 & 5 & 1140 & 2 & 17 & 5350 \\
3 & 20 & 11570 & 3 & 20 & 11570 & 3 & 1789 & 6702242 \\
4 & 93 & 109826 & 4 & 93 & 109826 & 4 & 614316 & 4288259592 \\
5 & 389 & 995240 & 5 & 366 & 936440 & 5 & 0 & 0 \\
6 & 1988 & 8430800 & 6 & 1730 & 7236880 & 6 & 0 & 0 \\
7 & 11382 & 63401728 & 7 & 8782 & 47739088 & 7 & 0 & 0 \\
8 & 60713 & 383877392 & 8 & 40297 & 250674320 & 8 & 0 & 0 \\
9 & 221541 & 1519125536 & 9 & 141422 & 955812256 & 9 & 0 & 0 \\
10 & 293455 & 2123645248 & 10 & 273277 & 1945383936 & 10 & 0 & 0 \\
11 & 26535 & 195366784 & 11 & 145707 & 1055912608 & 11 & 0 & 0 \\
12 & 1 & 1920 & 12 & 4423 & 31149120 & 12 & 0 & 0 \\
\hline
\end{array}$$

Ví dụ, ông đã tính $\bar{x} = \text{NOR}(x)$ với chi phí $1$; $x \lor y \lor z = \text{NOR}(\text{NOR}(x, y, z))$ với chi phí $2$; $\langle xyz \rangle = \text{NOR}(\text{NOR}(x, y), \text{NOR}(x, z), \text{NOR}(y, z))$ với chi phí $4$; $S_1(x, y, z) = \text{NOR}(\text{NOR}(x, y, z), \langle xyz \rangle)$ với chi phí $6$; v.v. Vì giới hạn độ ra ở mức $3$, ông thấy rằng mọi hàm ba biến đều có thể được tính giá trị với chi phí từ $7$ trở xuống, ngoại trừ hàm chẵn lẻ $x \oplus y \oplus z = (x \equiv y) \equiv z$, trong đó $x \equiv y$ có chi phí $4$ vì nó bằng $\text{NOR}(\text{NOR}(x, \text{NOR}(x, y)), \text{NOR}(y, \text{NOR}(x, y)))$.

Các kỹ sư điện tiếp tục khám phá những tiêu chí chi phí khác; nhưng các hàm bốn biến dường như nằm ngoài tầm với cho đến năm 1977, khi Frank M. Liang xác lập được các giá trị $C(f)$ trình bày trong Bảng 1. Phép dẫn xuất chưa công bố của Liang dựa trên việc nghiên cứu tất cả các dây chuyền không thể rút gọn được bằng phép xây dựng từ dưới lên.

**Trường hợp $n = 5$.** Có $616{,}126$ lớp hàm $f(x_1, x_2, x_3, x_4, x_5)$ khác biệt về bản chất, theo Bảng 7.1.1–5. Máy tính ngày nay đã đủ nhanh để con số này không còn đáng sợ nữa; vì vậy trong khi viết mục này, tác giả đã quyết định khảo sát $C(f)$ cho tất cả các hàm Boole năm biến. Nhờ một chút may mắn, các kết quả hoàn chỉnh đã thực sự thu được, dẫn đến bảng thống kê trong Bảng 2.

Để thực hiện phép tính này, Thuật toán L và các biến thể của nó đã được sửa đổi để làm việc với các phần tử đại diện của lớp, thay vì với toàn bộ tập hợp gồm $2^{31}$ bảng chân trị chuẩn tắc. Phương pháp ở bài tập 7.2.1.2–20 giúp dễ dàng sinh ra tất cả các hàm của một lớp khi biết bất kỳ một hàm nào trong lớp đó, mang lại sự tăng tốc gấp hàng nghìn lần. Phương pháp từ dưới lên đã được cải tiến đôi chút, cho phép nó suy ra chẳng hạn rằng $f(x_1 \land x_2, x_1 \lor x_2, x_3, x_4, x_5)$ có chi phí $\le r$ nếu $C(f) = r - 2$. Sau khi tất cả các lớp có chi phí $10$ đã được tìm thấy, các phương pháp từ trên xuống và từ dưới lên đã có thể tìm ra các dây chuyền có độ dài $\le 11$ cho tất cả ngoại trừ bảy lớp hàm. Sau đó, phần tiêu tốn thời gian nhất của phép tính bắt đầu, trong đó xấp xỉ $53$ triệu dây chuyền đặc biệt với $n = 5$ và $r = 11$ được sinh ra; mỗi dây chuyền như vậy dẫn đến $5^{11} = 48{,}828{,}125$ hàm, mà hy vọng một số trong đó sẽ rơi vào bảy lớp bí ẩn còn lại. Nhưng chỉ có sáu trong số các lớp đó được tìm thấy là có lời giải 11 bước. Kẻ sống sót duy nhất, có bảng chân trị là $\text{169ae443}$ trong ký hiệu thập lục phân, là lớp duy nhất có $C(f) = 12$, và nó cũng có $L(f) = 12$.

<!-- [Vol. 4A | Book Page 106 | PDF Page 123] -->
<a id="page-106"></a>

![Hình 10. Các dây chuyền Boole có chi phí tối thiểu cho các hàm đối xứng năm biến.](../../assets/vol4a/fig_7_1_2_10.png)

Các cấu trúc thu được cho các hàm đối xứng được trình bày trong Hình 10. Một số cấu trúc đẹp đến kinh ngạc; một số lại đơn giản một cách tuyệt đẹp; và những cấu trúc khác thì đơn giản là gây kinh ngạc. (Hãy nhìn, chẳng hạn, vào phép tính 8 bước của $S_{2,3}(x_1, x_2, x_3, x_4, x_5)$, hoặc công thức thanh lịch cho $S_{2,3,4}$, hoặc các dây chuyền không đơn điệu cho $S_{4,5}$ và $S_{3,4,5}$.) Nhân tiện, Bảng 2 cho thấy mọi hàm 5 biến đều có độ sâu $\le 4$, nhưng Hình 10 không cố gắng cực tiểu hóa độ sâu.

Hóa ra tất cả các hàm đối xứng này đều có thể được tính giá trị trong bộ nhớ tối thiểu mà không làm tăng chi phí. Hiện chưa ai biết lý do đơn giản nào giải thích cho điều này.

<!-- [Vol. 4A | Book Page 107 | PDF Page 124] -->
<a id="page-107"></a>

**Đa đầu ra (Multiple outputs).** Chúng ta thường muốn tính giá trị nhiều hàm Boole khác nhau $f_1(x_1, \dots, x_n)$, $\dots$, $f_m(x_1, \dots, x_n)$ tại cùng các giá trị đầu vào $x_1, \dots, x_n$; nói cách khác, ta thường muốn tính một hàm nhiều bit $y = f(x)$, trong đó $y = f_1 \dots f_m$ là một vectơ nhị phân có độ dài $m$ và $x = x_1 \dots x_n$ là một vectơ nhị phân có độ dài $n$. Nếu may mắn, phần lớn công việc liên quan đến phép tính một giá trị thành phần $f_j(x_1, \dots, x_n)$ có thể được chia sẻ với các phép toán cần thiết để tính các giá trị thành phần khác $f_k(x_1, \dots, x_n)$.

Gọi $C(f) = C(f_1 \dots f_m)$ là độ dài của một dây chuyền Boole ngắn nhất tính tất cả các hàm không tầm thường $f_j$. Chính xác hơn, dây chuyền $(x_{n+1}, \dots, x_{n+r})$ phải có tính chất là, với $1 \le j \le m$, hoặc $f_j(x_1, \dots, x_n) = x_{l(j)}$ hoặc $f_j(x_1, \dots, x_n) = \bar{x}_{l(j)}$, với một $l(j)$ nào đó thỏa mãn $0 \le l(j) \le n + r$, trong đó $x_0 = 0$. Rõ ràng $C(f) \le C(f_1) + \cdots + C(f_m)$, nhưng ta có thể làm tốt hơn thế rất nhiều.

Ví dụ, giả sử chúng ta muốn tính các hàm $z_1$ và $z_0$ được định nghĩa bởi

$$(z_1 z_0)_2 = x_1 + x_2 + x_3, \tag{21}$$

tức tổng nhị phân hai bit của ba biến Boole. Ta có

$$z_1 = \langle x_1 x_2 x_3 \rangle \qquad \text{và} \qquad z_0 = x_1 \oplus x_2 \oplus x_3, \tag{22}$$

nên các chi phí riêng lẻ là $C(z_1) = 4$ và $C(z_0) = 2$. Nhưng dễ thấy rằng chi phí kết hợp $C(z_1 z_0)$ tối đa là $5$, bởi vì $x_1 \oplus x_2$ là một bước đầu tiên phù hợp trong việc tính giá trị của mỗi bit $z_j$:

$$\begin{aligned}
x_4 &= x_1 \oplus x_2, & z_0 &= x_5 = x_3 \oplus x_4; \\
x_6 &= x_3 \land x_4, & x_7 &= x_1 \land x_2, \quad z_1 = x_8 = x_6 \lor x_7.
\end{aligned} \tag{23}$$

Hơn nữa, các phép tính vét cạn cho thấy $C(z_1 z_0) > 4$; do đó $C(z_1 z_0) = 5$.

Các kỹ sư điện theo truyền thống gọi mạch thực hiện (21) là một *bộ cộng đầy đủ* (full adder), bởi vì $n$ khối cơ sở như vậy có thể được mắc nối với nhau để cộng hai số $n$ bit. Trường hợp đặc biệt của (22) trong đó $x_3 = 0$ cũng rất quan trọng, mặc dù nó quy giản đơn giản về

$$z_1 = x_1 \land x_2 \qquad \text{và} \qquad z_0 = x_1 \oplus x_2 \tag{24}$$

và có độ phức tạp bằng $2$; các kỹ sư gọi nó là "bộ bán tổng" hay "bộ cộng nửa" (half adder) bất chấp thực tế là chi phí của một bộ cộng đầy đủ lớn hơn chi phí của hai bộ cộng nửa.

Bài toán tổng quát của phép cộng cơ số 2

$$\begin{array}{r}
(x_{n-1} \dots x_1 x_0)_2 \\
(y_{n-1} \dots y_1 y_0)_2 \\
\hline
(z_n z_{n-1} \dots z_1 z_0)_2
\end{array} \tag{25}$$

là tính $n + 1$ đầu ra Boole $z_n \dots z_1 z_0$ từ $2n$ đầu vào Boole $x_{n-1} \dots x_1 x_0 y_{n-1} \dots y_1 y_0$; và nó được giải dễ dàng nhờ các công thức

$$c_{j+1} = \langle x_j y_j c_j \rangle, \qquad z_j = x_j \oplus y_j \oplus c_j, \qquad \text{với } 0 \le j < n, \tag{26}$$

trong đó các $c_j$ là các "bit nhớ" (carry bits) và ta có $c_0 = 0$, $z_n = c_n$. Do đó, ta có thể sử dụng một bộ cộng nửa để tính $c_1$ và $z_0$, theo sau bởi $n - 1$ bộ cộng đầy đủ để tính các bit $c$ và $z$ còn lại, tích lũy tổng chi phí là $5n - 3$. Và trên thực tế, N. P. Red'kin [*Problemy Kibernetiki* **38** (1981), 181–216] đã chứng minh rằng $5n - 3$ bước

<!-- [Vol. 4A | Book Page 108 | PDF Page 125] -->
<a id="page-108"></a>

là thực sự cần thiết, bằng cách xây dựng một phép chứng minh quy nạp công phu dài 35 trang, kết thúc ở Trường hợp 2.2.2.3.1.2.3.2.4.3(!). Nhưng độ sâu của mạch này, $2n - 1$, là quá lớn đối với tính toán song song thực tế, vì vậy rất nhiều công sức đã được đổ vào nhiệm vụ thiết kế các mạch cộng có độ sâu $O(\log n)$ cũng như có chi phí hợp lý. (Xem các bài tập 41–44.)

Bây giờ chúng ta hãy mở rộng (21) và thử tính một "tổng ngang" (sideways sum) tổng quát

$$(z_{\lfloor \lg n \rfloor} \dots z_1 z_0)_2 = x_1 + x_2 + \cdots + x_n. \tag{27}$$

Nếu $n = 2k + 1$, ta có thể sử dụng $k$ bộ cộng đầy đủ để rút gọn tổng về $(x_1 + \cdots + x_n) \bmod 2$ cộng với $k$ bit có trọng số $2$, bởi vì mỗi bộ cộng đầy đủ làm giảm số lượng bit có trọng số 1 đi $2$. Chẳng hạn, nếu $n = 9$ và $k = 4$, phép tính là

$$\begin{aligned}
x_{10} &= x_1 \oplus x_2 \oplus x_3, & x_{11} &= x_4 \oplus x_5 \oplus x_6, & x_{12} &= x_7 \oplus x_8 \oplus x_9, & x_{13} &= x_{10} \oplus x_{11} \oplus x_{12}, \\
y_1 &= \langle x_1 x_2 x_3 \rangle, & y_2 &= \langle x_4 x_5 x_6 \rangle, & y_3 &= \langle x_7 x_8 x_9 \rangle, & y_4 &= \langle x_{10} x_{11} x_{12} \rangle,
\end{aligned}$$

và ta có $x_1 + \cdots + x_9 = x_{13} + 2(y_1 + y_2 + y_3 + y_4)$. Nếu $n = 2k$ là số chẵn, một phép rút gọn tương tự cũng áp dụng được nhưng có một bộ cộng nửa ở cuối. Các bit có trọng số $2$ sau đó có thể được cộng lại theo cùng cách như vậy; nhờ đó ta thu được hệ thức truy hồi

$$s(n) = 5\lfloor n/2 \rfloor - 3[n \text{ chẵn}] + s(\lfloor n/2 \rfloor), \qquad s(0) = 0, \tag{28}$$

cho tổng số cổng cần thiết để tính $z_{\lfloor \lg n \rfloor} \dots z_1 z_0$. (Một công thức đóng cho $s(n)$ xuất hiện trong bài tập 30.) Ta có $s(n) < 5n$, và những giá trị đầu tiên

$$\begin{array}{r@{\ =\ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 \\
s(n) & 0 & 2 & 5 & 9 & 12 & 17 & 20 & 26 & 29 & 34 & 37 & 44 & 47 & 52 & 55 & 63 & 66 & 71 & 74 & 81
\end{array}$$

cho thấy phương pháp này khá hiệu quả ngay cả với $n$ nhỏ. Ví dụ, khi $n = 5$ nó tạo ra

![Mạch tổng ngang cho n = 5 (29)](../../assets/vol4a/eq_7_1_2_29.png)

$$\tag{29}$$

vốn tính ba hàm đối xứng khác nhau $z_2 = S_{4,5}(x_1, \dots, x_5)$, $z_1 = S_{2,3}(x_1, \dots, x_5)$, $z_0 = S_{1,3,5}(x_1, \dots, x_5)$ chỉ trong $12$ bước. Phép tính 10 bước của $S_{4,5}$ là tối ưu theo Hình 10; tất nhiên phép tính 4 bước của $S_{1,3,5}$ cũng là tối ưu. Hơn nữa, mặc dù $C(S_{2,3}) = 8$, hàm $S_{2,3}$ được tính ở đây theo một cách 10 bước khéo léo chia sẻ tất cả ngoại trừ một cổng với $S_{4,5}$.

Chú ý rằng giờ đây ta có thể tính giá trị hiệu quả *bất kỳ* hàm đối xứng nào, bởi vì mọi hàm đối xứng của $\{x_1, \dots, x_n\}$ đều là một hàm Boole của $z_{\lfloor \lg n \rfloor} \dots z_1 z_0$. Chẳng hạn, ta biết rằng bất kỳ hàm Boole bốn biến nào cũng có độ phức tạp $\le 7$; do đó bất kỳ hàm đối xứng $S_{k_1, \dots, k_t}(x_1, \dots, x_{15})$ nào cũng chỉ tốn chi phí tối đa là $s(15) + 7 = 62$. Thật bất ngờ: Các hàm đối xứng $n$ biến nằm trong số những hàm khó tính giá trị nhất khi $n$ nhỏ, nhưng lại nằm trong số những hàm dễ nhất khi $n \ge 10$.

<!-- [Vol. 4A | Book Page 109 | PDF Page 126] -->
<a id="page-109"></a>

Chúng ta cũng có thể tính giá trị hiệu quả các *tập hợp* hàm đối xứng. Chẳng hạn, nếu muốn tính tất cả $n + 1$ hàm đối xứng $S_k(x_1, \dots, x_n)$ với $0 \le k \le n$ bằng một dây chuyền Boole duy nhất, ta chỉ đơn giản cần tính $n + 1$ *minterm* (hội sơ cấp đầy đủ) đầu tiên của $z_0$, $z_1$, $\dots$, $z_{\lfloor \lg n \rfloor}$. Ví dụ, khi $n = 5$, các minterm mang lại cho ta tất cả các hàm $S_k$ lần lượt là $S_0 = \bar{z}_0 \land \bar{z}_1 \land \bar{z}_2$, $S_1 = \bar{z}_0 \land \bar{z}_1 \land z_2$, $\dots$, $S_5 = z_0 \land \bar{z}_1 \land z_2$.

Việc tính tất cả $2^n$ minterm của $n$ biến khó đến mức nào? Các kỹ sư điện gọi hàm này là một *bộ giải mã nhị phân* (binary decoder) $n$-sang-$2^n$, bởi vì nó chuyển đổi $n$ bit $x_1 \dots x_n$ thành một dãy gồm $2^n$ bit $d_0 d_1 \dots d_{2^n-1}$, trong đó chỉ có đúng một bit bằng $1$. Nguyên lý "chia để trị" gợi ý rằng trước hết ta hãy tính tất cả các minterm trên $\lceil n/2 \rceil$ biến đầu tiên, cũng như tất cả các minterm trên $\lfloor n/2 \rfloor$ biến cuối cùng; sau đó $2^n$ cổng $\text{AND}$ sẽ hoàn tất công việc. Chi phí của phương pháp này là $t(n)$, trong đó

$$t(0) = t(1) = 0; \qquad t(n) = 2^n + t(\lceil n/2 \rceil) + t(\lfloor n/2 \rfloor) \quad \text{với } n \ge 2. \tag{30}$$

Vì vậy $t(n) = 2^n + O(2^{n/2})$; xấp xỉ một cổng cho mỗi minterm. (Xem bài tập 32.)

Các hàm đa đầu ra thường giúp chúng ta xây dựng những hàm lớn hơn có một đầu ra. Ví dụ, ta đã thấy rằng bộ cộng ngang (27) cho phép tính các hàm đối xứng; và một bộ giải mã $n$-sang-$2^n$ cũng có nhiều ứng dụng, bất chấp thực tế là $2^n$ có thể khổng lồ khi $n$ lớn. Một ví dụ điển hình là *bộ hợp kênh $2^m$ đường* ($2^m$-way multiplexer) $M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1})$, còn được gọi là *hàm truy cập bộ nhớ* $m$ bit, có $n = m + 2^m$ đầu vào và nhận giá trị $y_k$ khi $(x_1 \dots x_m)_2 = k$. Theo định nghĩa, ta có

$$M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1}) = \bigvee_{k=0}^{2^m-1} (d_k \land y_k), \tag{31}$$

trong đó $d_k$ là đầu ra thứ $k$ của một bộ giải mã nhị phân $m$-sang-$2^m$; do đó, theo (30), ta có thể tính $M_m$ bằng $2^m + (2^m - 1) + t(m) = 3n + O(\sqrt{n}\,)$ cổng. Nhưng bài tập 39 chỉ ra rằng thực chất ta có thể giảm chi phí xuống chỉ còn $2n + O(\sqrt{n}\,)$. (Xem thêm bài tập 79.)

**Các sự kiện tiệm cận.** Khi số lượng biến nhỏ, các phương pháp tìm kiếm vét cạn của chúng ta đã phát hiện ra rất nhiều trường hợp mà ở đó các hàm Boole có thể được tính giá trị với hiệu quả đáng kinh ngạc. Vì vậy, thật tự nhiên khi kỳ vọng rằng khi có mặt nhiều biến hơn, sẽ càng có thêm nhiều cơ hội hơn nữa cho những cách tính giá trị tài tình. Nhưng sự thật lại hoàn toàn ngược lại, ít nhất là dưới góc độ thống kê:

**Định lý S.** *Chi phí của hầu hết mọi hàm Boole $f(x_1, \dots, x_n)$ đều vượt quá $2^n/n$. Chính xác hơn, nếu có $c(n, r)$ hàm Boole có độ phức tạp $\le r$, ta có*

$$(r - 1)!\, c(n, r) \le 2^{2r+1} (n + r - 1)^{2r}. \tag{32}$$

*Chứng minh.* Nếu một hàm có thể được tính trong $r - 1$ bước, nó cũng có thể được tính bởi một dây chuyền $r$ bước. (Khẳng định này là hiển nhiên khi $r = 1$; trong trường hợp khác ta có thể đặt $x_{n+r} = x_{n+r-1} \land x_{n+r-1}$.) Chúng ta sẽ chứng minh rằng không có quá nhiều dây chuyền $r$ bước, do đó ta không thể tính được quá nhiều hàm khác nhau với chi phí $\le r$.

Gọi $\pi$ là một hoán vị của $\{1, \dots, n + r\}$ biến $1 \mapsto 1$, $\dots$, $n \mapsto n$, và $n + r \mapsto n + r$; có $(r - 1)!$ hoán vị như vậy. Giả sử $(x_{n+1}, \dots, x_{n+r})$ là một

<!-- [Vol. 4A | Book Page 110 | PDF Page 127] -->
<a id="page-110"></a>

dây chuyền Boole mà trong đó mỗi bước trung gian $x_{n+1}, \dots, x_{n+r-1}$ đều được sử dụng ở ít nhất một bước tiếp theo. Khi đó các dây chuyền đã hoán vị được xác định bởi quy tắc

$$x_i = x_{j'(i)} \circ_i' x_{k'(i)} = x_{j(i\pi)\pi^-} \circ_{i\pi} x_{k(i\pi)\pi^-}, \qquad \text{với } n < i \le n + r, \tag{33}$$

là phân biệt ứng với các $\pi$ khác nhau. (Nếu $\pi$ biến $a \mapsto b$, ta viết $b = a\pi$ và $a = b\pi^-$.) Ví dụ, nếu $\pi$ biến $5 \mapsto 6 \mapsto 7 \mapsto 8 \mapsto 9 \mapsto 5$, dây chuyền (7) trở thành

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Ban đầu} & \text{Đã hoán vị} \\[3pt]
\begin{aligned}
x_5 &= x_1 \oplus x_3, \\
x_6 &= x_1 \oplus x_2, \\
x_7 &= x_3 \oplus x_4, \\
x_8 &= x_5 \lor x_6, \\
x_9 &= x_6 \oplus x_7, \\
x_{10} &= x_8 \land \bar{x}_9;
\end{aligned}
&
\begin{aligned}
x_5 &= x_1 \oplus x_2, \\
x_6 &= x_3 \oplus x_4, \\
x_7 &= x_9 \lor x_5, \\
x_8 &= x_5 \oplus x_6, \\
x_9 &= x_1 \oplus x_3, \\
x_{10} &= x_7 \land \bar{x}_8.
\end{aligned}
\end{array} \tag{34}$$

Chú ý rằng ta có thể có $j'(i) \ge k'(i)$ hoặc $j'(i) > i$ hoặc $k'(i) > i$, trái với các quy tắc thông thường của chúng ta. Nhưng dây chuyền đã hoán vị vẫn tính cùng hàm $x_{n+r}$ như trước, và nó không có bất kỳ chu trình nào khiến một phần tử được định nghĩa gián tiếp theo chính nó, bởi vì $x_i$ đã hoán vị chính là $x_{i\pi}$ ban đầu.

Ta có thể giới hạn việc xem xét ở các dây chuyền Boole *chuẩn tắc*, như đã nhận xét trước đó. Vì vậy $c(n, r)/2$ hàm Boole chuẩn tắc có chi phí $\le r$ dẫn đến $(r - 1)!\,c(n, r)/2$ dây chuyền đã hoán vị khác nhau, trong đó toán tử $\circ_i$ ở mỗi bước hoặc là $\land$, $\lor$, $\overline{\supset}$, hoặc là $\oplus$. Và có tối đa $4^r(n + r - 1)^{2r}$ dây chuyền như vậy, bởi vì có bốn cách chọn cho $\circ_i$ và $n + r - 1$ cách chọn cho mỗi chỉ số $j(i)$ và $k(i)$, với $n < i \le n + r$. Bất đẳng thức (32) được suy ra từ đây; và ta thu được phát biểu mở đầu của định lý bằng cách đặt $r = \lfloor 2^n/n \rfloor$. (Xem bài tập 46.) $\blacksquare$

Mặt khác, cũng có tin tốt cho những người có tư duy hướng tới vô cực: Thực chất chúng ta có thể tính giá trị mọi hàm Boole $n$ biến chỉ với số bước tính toán nhỉnh hơn $2^n/n$ một chút, ngay cả khi ta tránh dùng $\oplus$ và $\equiv$, bằng cách sử dụng một kỹ thuật do C. E. Shannon nghĩ ra và được O. B. Lupanov cải tiến [*Bell System Tech. J.* **28** (1949), 59–98, Định lý 6; *Isvestiia VUZov, Radiofizika* **1** (1958), 120–140].

Trên thực tế, cách tiếp cận Shannon–Lupanov dẫn đến những kết quả hữu ích ngay cả khi $n$ nhỏ, vì vậy chúng ta hãy làm quen với nó bằng cách nghiên cứu một ví dụ nhỏ. Hãy xét

$$f(x_1, x_2, x_3, x_4, x_5, x_6) = \bigl[(x_1 x_2 x_3 x_4 x_5 x_6)_2 \text{ là số nguyên tố}\bigr], \tag{35}$$

một hàm nhận diện tất cả các số nguyên tố 6 bit. Bảng chân trị của nó có $2^6 = 64$ bit, và ta có thể làm việc với nó một cách thuận tiện bằng cách sử dụng một mảng $4 \times 16$ để quan sát các bit đó thay vì tự bó buộc mình trong một chiều:

$$\begin{array}{r@{\ }c@{\ }l}
& \begin{array}{@{}r@{\ =\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{}}
x_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
x_4 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 \\
x_5 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 \\
x_6 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1
\end{array} & \\[14pt]
\begin{array}{r@{}}
x_1 x_2 = 00 \\
x_1 x_2 = 01 \\[2pt]
x_1 x_2 = 10 \\
x_1 x_2 = 11
\end{array}
&
\begin{array}{|@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }|}
\hline
0 & 0 & 1 & 1 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1 \\[2pt]
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 \\
\hline
\end{array}
&
\begin{array}{@{}l}
\left.\vphantom{\begin{array}{c}0\\0\end{array}}\right\} \text{Nhóm 1} \\[2pt]
\left.\vphantom{\begin{array}{c}0\\0\end{array}}\right\} \text{Nhóm 2}
\end{array}
\end{array} \tag{36}$$

<!-- [Vol. 4A | Book Page 111 | PDF Page 128] -->
<a id="page-111"></a>

Các hàng đã được chia thành hai nhóm, mỗi nhóm gồm hai hàng; và mỗi nhóm hàng có $16$ cột thuộc bốn kiểu cơ bản, cụ thể là $\begin{smallmatrix}0\\0\end{smallmatrix}$, $\begin{smallmatrix}0\\1\end{smallmatrix}$, $\begin{smallmatrix}1\\0\end{smallmatrix}$, hoặc $\begin{smallmatrix}1\\1\end{smallmatrix}$. Do đó ta thấy rằng hàm có thể được biểu diễn dưới dạng

$$\begin{aligned}
f(x_1, \dots, x_6) = &\phantom{\lor\ } \bigl([x_1 x_2 \in \{00\}] \phantom{{, 01}} \land [x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{01\}] \phantom{{, 01}} \land [x_3 x_4 x_5 x_6 \in \{0001, 1111\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{00, 01\}] \land [x_3 x_4 x_5 x_6 \in \{0011, 0111, 1101\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{10\}] \phantom{{, 11}} \land [x_3 x_4 x_5 x_6 \in \{1001, 1111\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{11\}] \phantom{{, 11}} \land [x_3 x_4 x_5 x_6 \in \{1101\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{10, 11\}] \land [x_3 x_4 x_5 x_6 \in \{0101, 1011\}]\bigr).
\end{aligned} \tag{37}$$

(Dòng đầu tiên tương ứng với nhóm 1, kiểu $\begin{smallmatrix}1\\0\end{smallmatrix}$, tiếp theo là nhóm 1, kiểu $\begin{smallmatrix}0\\1\end{smallmatrix}$, v.v.; dòng cuối cùng tương ứng với nhóm 2 và kiểu $\begin{smallmatrix}1\\1\end{smallmatrix}$.) Một hàm như $[x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]$ là phép $\text{OR}$ của ba minterm của $\{x_3, x_4, x_5, x_6\}$.

Tổng quát, ta có thể xem bảng chân trị như một mảng $2^k \times 2^{n-k}$, với $l$ nhóm hàng có $\lfloor 2^k/l \rfloor$ hoặc $\lceil 2^k/l \rceil$ hàng trong mỗi nhóm. Một nhóm có kích thước $m$ sẽ có các cột thuộc $2^m$ kiểu cơ bản. Ta lập một phép hội $\bigl(g_{it}(x_1, \dots, x_k) \land h_{it}(x_{k+1}, \dots, x_n)\bigr)$ cho mỗi nhóm $i$ và mỗi kiểu khác không $t$, trong đó $g_{it}$ là phép $\text{OR}$ của tất cả các minterm của $\{x_1, \dots, x_k\}$ ứng với các hàng của nhóm mà tại đó $t$ có bit $1$, còn $h_{it}$ là phép $\text{OR}$ của tất cả các minterm của $\{x_{k+1}, \dots, x_n\}$ ứng với các cột có kiểu $t$ trong nhóm $i$. Phép $\text{OR}$ của tất cả các phép hội $(g_{it} \land h_{it})$ này sẽ cho ta $f(x_1, \dots, x_n)$.

Một khi ta đã chọn các tham số $k$ và $l$, với $1 \le k \le n - 2$ và $1 \le l \le 2^k$, việc tính toán bắt đầu bằng cách tính tất cả các minterm của $\{x_1, \dots, x_k\}$ và tất cả các minterm của $\{x_{k+1}, \dots, x_n\}$, trong $t(k) + t(n - k)$ bước (xem (30)). Sau đó, với $1 \le i \le l$, ta cho nhóm $i$ bao gồm các hàng ứng với các giá trị của $(x_1, \dots, x_k)$ sao cho $(i - 1)2^k/l \le (x_1 \dots x_k)_2 < i2^k/l$; nhóm này chứa $m_i = \lceil i2^k/l \rceil - \lceil (i - 1)2^k/l \rceil$ hàng. Ta lập tất cả các hàm $g_{it}$ với $t \in S_i$, tức họ gồm $2^{m_i} - 1$ tập con khác rỗng của các hàng đó; $2^{m_i} - m_i - 1$ phép $\text{OR}$ của các minterm đã tính trước đó sẽ hoàn thành nhiệm vụ này. Ta cũng lập tất cả các hàm $h_{it}$ biểu diễn các cột có kiểu khác không $t$; vì mục đích này ta sẽ cần tối đa $2^{n-k}$ phép toán $\text{OR}$ trong mỗi nhóm $i$, bởi lẽ ta có thể $\text{OR}$ từng minterm vào hàm $h$ của kiểu $t$ thích hợp. Cuối cùng ta tính $f = \bigvee_{i=1}^l \bigvee_{t \in S_i} (g_{it} \land h_{it})$; mỗi phép toán $\text{AND}$ được bù lại bởi một phép $\text{OR}$ đầu tiên không cần thiết vào $h_{it}$. Vì vậy tổng chi phí tối đa là

$$t(k) + t(n - k) + (l - 1) + \sum_{i=1}^l \bigl((2^{m_i} - m_i - 1) + 2^{n-k} + (2^{m_i} - 2)\bigr); \tag{38}$$

ta muốn chọn $k$ và $l$ sao cho cận trên này đạt cực tiểu. Bài tập 52 thảo luận về cách chọn tốt nhất khi $n$ nhỏ. Còn khi $n$ lớn, một lựa chọn tốt sẽ mang lại một dây chuyền được chứng minh là gần tối ưu, ít nhất là đối với hầu hết các hàm:

**Định lý L.** *Gọi $C(n)$ là chi phí của các hàm Boole đắt đỏ nhất gồm $n$ biến. Khi đó khi $n \to \infty$ ta có*

$$\begin{aligned}
C(n) &\ge \frac{2^n}{n}\left(1 + \frac{\lg n}{n} + O\left(\frac{1}{n}\right)\right); \tag{39} \\
C(n) &\le \frac{2^n}{n}\left(1 + 3\frac{\lg n}{n} + O\left(\frac{1}{n}\right)\right). \tag{40}
\end{aligned}$$

<!-- [Vol. 4A | Book Page 112 | PDF Page 129] -->
<a id="page-112"></a>

*Chứng minh.* Bài tập 48 chỉ ra rằng cận dưới (39) là một hệ quả của Định lý S. Đối với cận trên, ta đặt $k = \lfloor 2\lg n \rfloor$ và $l = \lceil 2^k/(n - 3\lg n) \rceil$ trong phương pháp của Lupanov; xem bài tập 53. $\blacksquare$

**Tổng hợp một dây chuyền tốt.** Công thức (37) không phải là cách tốt nhất để cài đặt một bộ nhận diện số nguyên tố 6 bit, nhưng nó thực sự gợi ý một chiến lược khá ổn. Chẳng hạn, ta không nhất thiết phải để hai biến $x_1$ và $x_2$ chi phối các hàng: Bài tập 51 chỉ ra rằng một dây chuyền tốt hơn sẽ thu được nếu các hàng dựa trên $x_5 x_6$ trong khi các cột đến từ $x_1 x_2 x_3 x_4$, và nhìn chung có rất nhiều cách để phân hoạch một bảng chân trị bằng cách đối chiếu $k$ biến với $n - k$ biến còn lại.

Hơn nữa, ta có thể cải tiến (37) bằng cách sử dụng hiểu biết toàn diện của mình về tất cả các hàm 4 biến; không cần phải tính một hàm như $[x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]$ bằng cách tính trước các minterm của $\{x_3, x_4, x_5, x_6\}$, nếu ta đã biết cách tốt nhất để tính mọi hàm như vậy ngay từ đầu. Mặt khác, ta thực sự cần tính đồng thời nhiều hàm 4 biến, nên cách tiếp cận dùng minterm rốt cuộc có thể không phải là một ý tưởng quá tồi. Liệu ta có thực sự cải tiến được nó không?

Hãy thử tìm một cách tốt để tổng hợp một dây chuyền Boole tính một tập hợp cho trước gồm các hàm 4 biến. Sáu hàm của $x_3 x_4 x_5 x_6$ trong (37) khá đơn giản (xem bài tập 54), nên chúng ta sẽ học hỏi được nhiều hơn bằng cách xem xét một ví dụ thú vị hơn được chọn từ đời sống hàng ngày.

![Bố cục màn hình bảy đoạn](../../assets/vol4a/fig_7_1_2_p112_7seg.png)

*Màn hình hiển thị bảy đoạn* (seven-segment display) là một cách thức hiện nay có mặt ở khắp mọi nơi để biểu diễn một số 4 bit $(x_1 x_2 x_3 x_4)_2$ thông qua bảy đoạn thẳng được bố trí khéo léo ở trạng thái bật sáng hoặc tắt ẩn. Các đoạn này theo truyền thống được đặt tên là $(a, b, c, d, e, f, g)$ như hình vẽ; ta thu được chữ số '$0$' bằng cách bật các đoạn $(a, b, c, d, e, f)$, nhưng chữ số '$1$' chỉ sử dụng các đoạn $(b, c)$. (Nhân tiện, ý tưởng về loại màn hình hiển thị như vậy đã được phát minh bởi F. W. Wood, *Bằng sáng chế Hoa Kỳ* số 974943 (1910), mặc dù thiết kế nguyên bản của Wood sử dụng tám đoạn vì ông cho rằng chữ số '$4$' đòi hỏi một nét gạch chéo.) Các màn hình bảy đoạn thường chỉ hỗ trợ các chữ số thập phân '$0$', '$1$', $\dots$, '$9$'; nhưng tất nhiên chiếc đồng hồ điện tử của một nhà khoa học máy tính thì phải hiển thị được cả các chữ số thập lục phân. Vì vậy chúng ta sẽ thiết kế mạch logic bảy đoạn hiển thị mười sáu chữ số

![Mười sáu chữ số thập lục phân bảy đoạn (41)](../../assets/vol4a/eq_7_1_2_41.png)

$$\tag{41}$$

khi nhận các đầu vào tương ứng $x_1 x_2 x_3 x_4 = 0000$, $0001$, $0010$, $\dots$, $1111$.

Nói cách khác, chúng ta muốn tính giá trị bảy hàm Boole có các bảng chân trị lần lượt là

$$\begin{aligned}
a &= 1011\ 0111\ 1110\ 0011, \\
b &= 1111\ 1001\ 1110\ 0100, \\
c &= 1101\ 1111\ 1111\ 0100, \\
d &= 1011\ 0110\ 1101\ 1110, \\
e &= 1010\ 0010\ 1011\ 1111, \\
f &= 1000\ 1111\ 1111\ 0011, \\
g &= 0011\ 1110\ 1111\ 1111.
\end{aligned} \tag{42}$$

<!-- [Vol. 4A | Book Page 113 | PDF Page 130] -->
<a id="page-113"></a>

Nếu chỉ đơn giản muốn tính từng hàm một cách riêng rẽ, nhiều phương pháp mà ta đã thảo luận sẽ cho ta biết cách thực hiện điều đó với các chi phí tối thiểu $C(a) = 5$, $C(b) = C(c) = C(d) = 6$, $C(e) = C(f) = 5$, và $C(g) = 4$; tổng chi phí cho cả bảy hàm khi đó sẽ là $37$. Nhưng chúng ta muốn tìm một dây chuyền Boole duy nhất chứa tất cả bảy hàm đó, và dây chuyền ngắn nhất như vậy chắc hẳn sẽ hiệu quả hơn nhiều. Làm sao ta có thể khám phá ra nó?

Thực ra, nhiệm vụ tìm kiếm một dây chuyền thực sự tối ưu cho $\{a, b, c, d, e, f, g\}$ có lẽ là bất khả thi dưới góc độ tính toán. Nhưng một lời giải tốt đến bất ngờ có thể được tìm thấy với sự trợ giúp của ý tưởng "dấu chân" đã giải thích trước đó. Cụ thể, ta biết cách tính không chỉ chi phí tối thiểu của một hàm, mà còn cả tập hợp tất cả các bước đầu tiên tương thích với chi phí tối thiểu đó trong một dây chuyền chuẩn tắc. Chẳng hạn, hàm $e$ có chi phí bằng $5$, nhưng chỉ khi ta tính nó bằng cách bắt đầu với một trong các lệnh

$$x_5 = x_1 \oplus x_4 \qquad \text{hoặc} \qquad x_5 = x_2 \land \bar{x}_3 \qquad \text{hoặc} \qquad x_5 = x_2 \lor x_3.$$

May mắn thay, một trong những bước đầu tiên đáng mong muốn lại thuộc về bốn trong số bảy dấu chân: Các hàm $c$, $d$, $f$, và $g$ đều có thể được tính tối ưu bằng cách bắt đầu với $x_5 = x_2 \oplus x_3$. Vì vậy đó là một lựa chọn hoàn toàn tự nhiên; về bản chất nó giúp ta tiết kiệm được ba bước, bởi vì ta biết rằng sẽ chỉ cần tối đa $33$ trong số $37$ bước ban đầu để hoàn tất.

Bây giờ ta có thể tính lại chi phí và dấu chân của tất cả $2^{16}$ hàm, tiến hành như trước nhưng đồng thời khởi tạo chi phí của hàm mới $x_5$ bằng không. Kết quả là chi phí của các hàm $c$, $d$, $f$, và $g$ giảm đi $1$, và các dấu chân cũng thay đổi theo. Ví dụ, hàm $a$ vẫn có chi phí bằng $5$, nhưng dấu chân của nó đã mở rộng từ $\{x_1 \oplus x_3, x_2 \land x_3\}$ thành $\{x_1 \oplus x_3, x_1 \land x_4, \bar{x}_1 \land x_4, x_2 \land x_3, \bar{x}_2 \land x_4, x_2 \oplus x_4, x_4 \land x_5, x_4 \oplus x_5\}$ khi hàm $x_5 = x_2 \oplus x_3$ đã có sẵn miễn phí.

Trên thực tế, $x_6 = \bar{x}_1 \land x_4$ là phần tử chung của bốn trong số các dấu chân mới, nên một lần nữa ta lại có một cách tự nhiên để tiếp tục. Và khi mọi thứ được tính toán lại với chi phí bằng không được gán cho cả $x_5$ lẫn $x_6$, bước tiếp theo $x_7 = x_3 \land \bar{x}_6$ hóa ra lại được ưa chuộng trong năm dấu chân mới nhất. Tiếp tục theo kiểu "tham lam" (greedy) này, không phải lúc nào chúng ta cũng may mắn như vậy, nhưng một dây chuyền gồm $22$ bước thực sự đã lộ diện; và David Stevenson đã chỉ ra rằng thực chất chỉ cần $21$ bước nếu ta chọn $x_{10}$ theo cách không tham lam:

$$\begin{aligned}
x_5 &= x_2 \oplus x_3, & x_{12} &= x_1 \land x_2, & \bar{a} &= x_{19} = x_{15} \oplus x_{18}, \\
x_6 &= \bar{x}_1 \land x_4, & x_{13} &= x_9 \land \bar{x}_{12}, & \bar{b} &= x_{20} = x_{11} \land \bar{x}_{13}, \\
x_7 &= x_3 \land \bar{x}_6, & x_{14} &= \bar{x}_3 \land x_{13}, & \bar{c} &= x_{21} = \bar{x}_8 \land x_{11}, \\
x_8 &= x_1 \oplus x_2, & x_{15} &= x_5 \oplus x_{14}, & \bar{d} &= x_{22} = x_9 \land \bar{x}_{16}, \\
x_9 &= x_4 \oplus x_5, & x_{16} &= x_1 \oplus x_7, & \bar{e} &= x_{23} = x_6 \lor x_{14}, \\
x_{10} &= x_3 \lor x_9, & x_{17} &= x_1 \lor x_5, & \bar{f} &= x_{24} = \bar{x}_8 \land x_{15}, \\
x_{11} &= x_6 \oplus x_{10}, & x_{18} &= x_6 \oplus x_{13}, & g &= x_{25} = x_7 \lor x_{17}.
\end{aligned} \tag{43}$$

(Đây là một dây chuyền *chuẩn tắc*, nên nó chứa các dạng chuẩn tắc hóa $\{\bar{a}, \bar{b}, \bar{c}, \bar{d}, \bar{e}, \bar{f}, g\}$ thay vì $\{a, b, c, d, e, f, g\}$. Những thay đổi đơn giản sẽ tạo ra các hàm chưa chuẩn tắc hóa mà không làm thay đổi chi phí.)

**Hàm bộ phận (Partial functions).** Trong thực tế, giá trị đầu ra của một hàm Boole thường chỉ được quy định tại một số đầu vào $x_1 \dots x_n$ nhất định, còn các đầu ra trong những trường hợp khác không thực sự quan trọng. Chẳng hạn, ta có thể biết rằng một số tổ hợp đầu vào

<!-- [Vol. 4A | Book Page 114 | PDF Page 131] -->
<a id="page-114"></a>

sẽ không bao giờ phát sinh. Trong những trường hợp như vậy, ta đặt một dấu hoa thị ($*$) vào các vị trí tương ứng của bảng chân trị, thay vì quy định $0$ hoặc $1$ ở khắp mọi nơi.

Màn hình bảy đoạn cung cấp một ví dụ điển hình, bởi vì hầu hết các ứng dụng của nó chỉ liên quan đến mười đầu vào thập phân mã hóa nhị phân (BCD) mà với chúng ta có $(x_1 x_2 x_3 x_4)_2 \le 9$. Ta không quan tâm những đoạn nào sẽ hiển thị trong sáu trường hợp còn lại. Vì vậy các bảng chân trị của (42) thực chất trở thành

$$\begin{aligned}
a &= 1011\ 0111\ 11{**}\ {****}, \\
b &= 1111\ 1001\ 11{**}\ {****}, \\
c &= 1101\ 1111\ 11{**}\ {****}, \\
d &= 1011\ 0110\ 11{**}\ {****}, \\
e &= 1010\ 0010\ 10{**}\ {****}, \\
f &= 1000\ 111{*}\ 11{**}\ {****}, \\
g &= 0011\ 1110\ 11{**}\ {****}.
\end{aligned} \tag{44}$$

(Hàm $f$ ở đây cũng có một dấu hoa thị tại vị trí $x_1 x_2 x_3 x_4 = 0111$, bởi vì chữ số '$7$' có thể được hiển thị dưới dạng $\mathsf{7}$ [các đoạn $a, b, c$] hoặc $\mathsf{7}$ có móc bên trái phía trên [các đoạn $a, b, c, f$]. Cả hai kiểu hiển thị này đều xuất hiện với tần suất ngang nhau trên các thiết bị hiển thị mà tác giả tiếp cận được khi viết mục này. Các biến thể cụt của chữ số $\mathsf{6}$ [không có đoạn $a$] và chữ số $\mathsf{9}$ [không có đoạn $d$] đôi khi được nhìn thấy vào thời xưa, nhưng may thay chúng đã biến mất.)

Các dấu hoa thị trong bảng chân trị thường được gọi là các *tùy định* (don't-cares — nghĩa đen là "không quan tâm") — một thuật ngữ ngộ nghĩnh mà chỉ một kỹ sư điện mới có thể nghĩ ra. Bảng 3 cho thấy quyền tự do lựa chọn các đầu ra tùy ý mang lại nhiều lợi thế. Ví dụ, có $\binom{16}{3}2^{13} = 4{,}587{,}520$ bảng chân trị có $3$ tùy định; $69\%$ trong số đó có chi phí từ $4$ trở xuống, mặc dù chỉ có $21\%$ các bảng chân trị không có dấu hoa thị cho phép mức tiết kiệm như vậy. Mặt khác, các tùy định không giúp ta tiết kiệm được nhiều như ta có thể hy vọng; bài tập 63 chứng minh rằng một hàm ngẫu nhiên có, chẳng hạn, $30\%$ tùy định trong bảng chân trị của nó chỉ có xu hướng tiết kiệm được khoảng $30\%$ chi phí so với một hàm được quy định đầy đủ.

Đâu là dây chuyền Boole ngắn nhất tính giá trị bảy hàm được quy định bộ phận trong (44)? Phương pháp dấu chân tham lam của chúng ta thích nghi dễ dàng với sự hiện diện của các tùy định, bởi vì ta có thể $\text{OR}$ các dấu chân của tất cả $2^d$ hàm khớp với một mẫu có $d$ dấu hoa thị lại với nhau. Chi phí ban đầu để tính riêng rẽ từng hàm giờ đây giảm xuống còn $C(a) = 3$, $C(b) = C(c) = 2$, $C(d) = 5$, $C(e) = 2$, $C(f) = 3$, $C(g) = 4$, tổng cộng chỉ còn $21$ thay vì $37$. Hàm $g$ không rẻ hơn, nhưng nó có một dấu chân lớn hơn. Tiến hành như trước, nhưng tận dụng các tùy định, giờ đây ta có thể tìm ra một dây chuyền phù hợp có độ dài chỉ vỏn vẹn $13$ — một dây chuyền tốn chưa tới hai phép toán cho mỗi đầu ra(!):

$$\begin{aligned}
x_5 &= x_1 \oplus x_2, & \bar{e} &= x_{10} = x_4 \lor x_8, & \bar{b} &= x_{15} = x_2 \land \bar{x}_{13}, \\
x_6 &= x_3 \land \bar{x}_4, & g &= x_{11} = x_7 \oplus x_8, & \bar{c} &= x_{16} = \bar{x}_2 \land x_6, \\
x_7 &= x_1 \oplus x_3, & x_{12} &= x_4 \oplus x_{11}, & \bar{f} &= x_{17} = \bar{x}_5 \land x_9. \\
x_8 &= x_2 \land \bar{x}_6, & \bar{d} &= x_{13} = x_{10} \land x_{12}, & & \\
x_9 &= x_3 \lor x_4, & \bar{a} &= x_{14} = \bar{x}_3 \land x_{13}, & &
\end{aligned} \tag{45}$$

**Cờ caro 3×3 (Tic-tac-toe).** Bây giờ chúng ta hãy chuyển sang một bài toán lớn hơn đôi chút, dựa trên một trò chơi phổ biến của trẻ em. Hai người chơi lần lượt điền vào các ô của một lưới $3 \times 3$. Một người viết chữ $\mathsf{X}$ và người kia viết chữ $\mathsf{O}$, tiếp tục cho đến khi có ba

<!-- [Vol. 4A | Book Page 115 | PDF Page 132] -->
<a id="page-115"></a>

**Bảng 3**
SỐ LƯỢNG HÀM 4 BIẾN CÓ $d$ TÙY ĐỊNH VÀ CHI PHÍ $c$

$$\begin{array}{l@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r}
\hline
& c = 0 & c = 1 & c = 2 & c = 3 & c = 4 & c = 5 & c = 6 & c = 7 \\
\hline
d = 0 & 10 & 60 & 456 & 2474 & 10624 & 24184 & 25008 & 2720 \\
d = 1 & 160 & 960 & 7296 & 35040 & 131904 & 227296 & 119072 & 2560 \\
d = 2 & 1200 & 7200 & 52736 & 221840 & 700512 & 816448 & 166144 & \\
d = 3 & 5600 & 33600 & 228992 & 831232 & 2045952 & 1381952 & 60192 & \\
d = 4 & 18200 & 108816 & 666528 & 2034408 & 3505344 & 1118128 & 3296 & \\
d = 5 & 43680 & 257472 & 1367776 & 3351488 & 3491648 & 433568 & 32 & \\
d = 6 & 80080 & 455616 & 2015072 & 3648608 & 1914800 & 86016 & & \\
d = 7 & 114400 & 606944 & 2115648 & 2474688 & 533568 & 12032 & & \\
d = 8 & 128660 & 604756 & 1528808 & 960080 & 71520 & 896 & & \\
d = 9 & 114080 & 440960 & 707488 & 197632 & 4160 & & & \\
d = 10 & 78960 & 224144 & 189248 & 20160 & & & & \\
d = 11 & 41440 & 72064 & 25472 & 800 & & & & \\
d = 12 & 15480 & 12360 & 1280 & & & & & \\
d = 13 & 3680 & 800 & & & & & & \\
d = 14 & 480 & & & & & & & \\
d = 15 & 32 & & & & & & & \\
d = 16 & 1 & & & & & & & \\
\hline
\end{array}$$

chữ $\mathsf{X}$ hoặc ba chữ $\mathsf{O}$ nằm trên một đường thẳng (trong trường hợp đó người chơi tương ứng sẽ thắng) hoặc cả chín ô đều đã được điền đầy mà không có người thắng (trong trường hợp đó ván cờ hòa, tiếng Anh gọi là "cat's game"). Ví dụ, ván chơi có thể diễn ra như sau:

![Ván cờ tic-tac-toe mẫu (46)](../../assets/vol4a/eq_7_1_2_46.png)

$$\tag{46}$$

$\mathsf{X}$ đã thắng. Mục tiêu của chúng ta là thiết kế một cỗ máy chơi tic-tac-toe một cách tối ưu — thực hiện một nước đi chiến thắng từ mỗi thế cờ có thể ép thắng, và không bao giờ đi một nước dẫn đến thua cuộc từ một thế cờ có thể tránh khỏi thất bại.

Chính xác hơn, chúng ta sẽ thiết lập sao cho có $18$ biến Boole $x_1, \dots, x_9, o_1, \dots, o_9$, điều khiển các bóng đèn chiếu sáng các ô của thế cờ hiện tại. Các ô được đánh số $\begin{smallmatrix} 1 & | & 2 & | & 3 \\ \hline 4 & | & 5 & | & 6 \\ \hline 7 & | & 8 & | & 9 \end{smallmatrix}$ giống như trên bàn phím điện thoại. Ô $j$ hiển thị chữ $\mathsf{X}$ nếu $x_j = 1$, chữ $\mathsf{O}$ nếu $o_j = 1$, hoặc để trống nếu $x_j = o_j = 0$.\* Ta không bao giờ có $x_j = o_j = 1$, bởi vì điều đó sẽ hiển thị '$\otimes$'. Chúng ta sẽ giả sử rằng các biến $x_1 \dots x_9 o_1 \dots o_9$ đã được đặt để biểu thị một thế cờ hợp lệ mà trong đó chưa ai thắng; máy tính cầm quân $\mathsf{X}$, và hiện đang đến lượt máy tính đi. Vì mục đích này, chúng ta muốn định nghĩa chín hàm $y_1, \dots, y_9$, trong đó $y_j$ có nghĩa là "đổi $x_j$ từ $0$ thành $1$". Nếu thế cờ hiện tại đã hết nước đi (hòa), ta phải đặt $y_1 = \cdots = y_9 = 0$; ngược lại, phải có đúng một $y_j$ bằng $1$, và tất nhiên giá trị đầu ra $y_j = 1$ chỉ được phép xảy ra nếu $x_j = o_j = 0$.

Với $18$ biến, mỗi hàm trong chín hàm $y_j$ của chúng ta sẽ có một bảng chân trị kích thước $2^{18} = 262{,}144$. Hóa ra chỉ có $4520$ đầu vào hợp lệ $x_1 \dots x_9 o_1 \dots o_9$ là

> \* Thiết lập này dựa trên một hiện vật trưng bày từ đầu những năm 1950 tại Bảo tàng Khoa học và Công nghiệp ở Chicago, nơi tác giả lần đầu tiên được biết đến phép màu của các mạch chuyển mạch. Cỗ máy ở Chicago, được thiết kế vào khoảng năm 1940 bởi W. Keister tại Phòng thí nghiệm Điện thoại Bell, cho phép tôi đi trước; thế nhưng tôi sớm nhận ra rằng không có cách nào đánh bại được nó. Vì vậy tôi quyết định đi ngớ ngẩn nhất có thể, với hy vọng rằng người thiết kế đã không lường trước được hành vi kỳ quặc như vậy. Thực tế là tôi đã để cho cỗ máy đạt tới một thế cờ mà nó có hai nước đi chiến thắng; và nó đã chớp lấy *cả hai*! Đi hai nước cùng lúc tất nhiên là một sự vi phạm trắng trợn luật chơi, nên tôi đã giành được một chiến thắng về mặt tinh thần mặc dù cỗ máy thông báo rằng tôi đã thua.

<!-- [Vol. 4A | Book Page 116 | PDF Page 133] -->
<a id="page-116"></a>

> *Tôi bắt đầu khảo sát một trò chơi có tên là "tit-tat-to" $\dots$*
> *để xác định xem cần bao nhiêu tổ hợp*
> *cho tất cả các biến thể khả dĩ của các nước đi và tình huống.*
> *Tôi nhận thấy con số này là tương đối không đáng kể.*
> *$\dots$ Tuy nhiên, một khó khăn thuộc loại mới lạ đã nảy sinh.*
> *Khi cỗ máy tự động phải đi, có thể xảy ra trường hợp có*
> *hai nước đi khác nhau, mỗi nước đều dẫn đến chiến thắng cho nó như nhau.*
> *$\dots$ Hơn nữa, nếu không có một biện pháp dự phòng nào đó,*
> *cỗ máy sẽ cố gắng thực hiện hai chuyển động mâu thuẫn nhau.*
> — CHARLES BABBAGE, *Passages from the Life of a Philosopher* (1864)

khả dĩ, nên những bảng chân trị đó có tới $98.3\%$ là các tùy định. Dù vậy, $4520$ vẫn là một con số lớn đến mức khó chịu nếu ta hy vọng thiết kế và hiểu được một dây chuyền Boole có ý nghĩa trực giác. Mục 7.1.4 sẽ thảo luận các cách thay thế để biểu diễn hàm Boole, qua đó thường có thể xử lý hàng trăm biến mặc dù các bảng chân trị liên kết lớn đến mức bất khả thi.

Hầu hết các hàm $18$ biến đều đòi hỏi nhiều hơn $2^{18}/18$ cổng, nhưng hãy hy vọng rằng chúng ta có thể làm tốt hơn. Thật vậy, một chiến lược hợp lý để thực hiện các nước đi phù hợp trong trò tic-tac-toe lập tức tự hiển hiện thông qua một số điều kiện không khó để nhận diện:

$$\begin{aligned}
w_j,\ &\text{một chữ } \mathsf{X} \text{ ở ô } j \text{ sẽ thắng, hoàn thành một hàng } \mathsf{X}; \\
b_j,\ &\text{một chữ } \mathsf{O} \text{ ở ô } j \text{ sẽ làm ta thua, hoàn thành một hàng } \mathsf{O}; \\
f_j,\ &\text{một chữ } \mathsf{X} \text{ ở ô } j \text{ sẽ tạo cho } \mathsf{X} \text{ hai đường thắng (bắt đôi)}; \\
d_j,\ &\text{một chữ } \mathsf{O} \text{ ở ô } j \text{ sẽ tạo cho } \mathsf{O} \text{ hai đường thắng}.
\end{aligned}$$

Chẳng hạn, nước đi của $\mathsf{X}$ vào ô trung tâm trong (46) là cần thiết để chặn $\mathsf{O}$, nên nó thuộc kiểu $b_5$; may mắn thay nó cũng thuộc kiểu $f_5$, ép thắng ở nước đi tiếp theo.

Gọi $L = \{\{1, 2, 3\}, \{4, 5, 6\}, \{7, 8, 9\}, \{1, 4, 7\}, \{2, 5, 8\}, \{3, 6, 9\}, \{1, 5, 9\}, \{3, 5, 7\}\}$ là tập hợp các đường thẳng chiến thắng. Khi đó ta có

$$\begin{aligned}
m_j &= \bar{x}_j \land \bar{o}_j; & [\text{đi vào ô } j \text{ là hợp lệ}] \tag{47} \\
w_j &= m_j \land \bigvee_{\{i, j, k\} \in L} (x_i \land x_k); & [\text{đi vào ô } j \text{ sẽ thắng}] \tag{48} \\
b_j &= m_j \land \bigvee_{\{i, j, k\} \in L} (o_i \land o_k); & [\text{đi vào ô } j \text{ sẽ chặn đối phương}] \tag{49} \\
f_j &= m_j \land S_2\bigl(\{\alpha_{ik} \mid \{i, j, k\} \in L\}\bigr); & [\text{đi vào ô } j \text{ sẽ bắt đôi (fork)}] \tag{50} \\
d_j &= m_j \land S_2\bigl(\{\beta_{ik} \mid \{i, j, k\} \in L\}\bigr); & [\text{đi vào ô } j \text{ sẽ phòng thủ}] \tag{51}
\end{aligned}$$

ở đây $\alpha_{ik}$ và $\beta_{ik}$ biểu thị một chữ $\mathsf{X}$ hoặc $\mathsf{O}$ đơn lẻ đi kèm với một ô trống, cụ thể là

$$\alpha_{ik} = (x_i \land m_k) \lor (m_i \land x_k), \qquad \beta_{ik} = (o_i \land m_k) \lor (m_i \land o_k). \tag{52}$$

Ví dụ, $b_1 = m_1 \land \bigl((o_2 \land o_3) \lor (o_4 \land o_7) \lor (o_5 \land o_9)\bigr)$; $f_2 = m_2 \land S_2(\alpha_{13}, \alpha_{58}) = m_2 \land \alpha_{13} \land \alpha_{58}$; $d_5 = m_5 \land S_2(\beta_{19}, \beta_{28}, \beta_{37}, \beta_{46})$.

Với những định nghĩa này, ta có thể thử xếp hạng ưu tiên các nước đi của mình như sau:

$$\{w_1, \dots, w_9\} > \{b_1, \dots, b_9\} > \{f_1, \dots, f_9\} > \{d_1, \dots, d_9\} > \{m_1, \dots, m_9\}. \tag{53}$$

"Hãy thắng nếu có thể; bằng không hãy chặn nếu có thể; bằng không hãy bắt đôi nếu có thể; bằng không hãy phòng thủ nếu có thể; bằng không hãy đi một nước hợp lệ." Hơn nữa, khi lựa chọn

<!-- [Vol. 4A | Book Page 117 | PDF Page 134] -->
<a id="page-117"></a>

giữa các nước đi hợp lệ, có vẻ hợp lý khi sử dụng thứ tự

$$m_5 > m_1 > m_3 > m_9 > m_7 > m_2 > m_6 > m_8 > m_4, \tag{54}$$

bởi vì ô $5$, tức ô chính giữa, xuất hiện trong bốn đường thắng, trong khi một nước đi vào góc $1$, $3$, $9$, hoặc $7$ xuất hiện trong ba đường thắng, còn một ô cạnh $2$, $6$, $8$, hoặc $4$ chỉ xuất hiện trong hai đường thắng. Ta cũng có thể áp dụng thứ tự chỉ số dưới này bên trong cả năm nhóm nước đi $\{w_j\}$, $\{b_j\}$, $\{f_j\}$, $\{d_j\}$, và $\{m_j\}$ ở (53).

Để đảm bảo rằng chỉ có tối đa một nước đi được chọn, ta định nghĩa $w_j'$, $b_j'$, $f_j'$, $d_j'$, $m_j'$ với ý nghĩa là "có một lựa chọn ưu tiên hơn đứng trước". Như vậy, $w_5' = 0$, $w_1' = w_5$, $w_3' = w_1 \lor w_1'$, $\dots$, $w_4' = w_8 \lor w_8'$, $b_5' = w_4 \lor w_4'$, $b_1' = b_5 \lor b_5'$, $\dots$, $m_4' = m_8 \lor m_8'$. Khi đó ta có thể hoàn tất định nghĩa của một otomat chơi tic-tac-toe bằng cách đặt

$$y_j = (w_j \land \bar{w}_j') \lor (b_j \land \bar{b}_j') \lor (f_j \land \bar{f}_j') \lor (d_j \land \bar{d}_j') \lor (m_j \land \bar{m}_j'), \quad \text{với } 1 \le j \le 9. \tag{55}$$

Như vậy chúng ta đã xây dựng $9$ cổng cho các biến $m$, $48$ cổng cho các biến $w$, $48$ cổng cho các biến $b$, $144$ cổng cho các biến $\alpha$ và $\beta$, $35$ cổng cho các biến $f$ (với sự trợ giúp của Hình 9), $35$ cổng cho các biến $d$, $43$ cổng cho các biến có dấu phẩy, và $80$ cổng cho các biến $y$. Hơn nữa, ta có thể sử dụng hiểu biết của mình về các hàm bộ phận 4 biến để giảm sáu phép toán trong (52) xuống chỉ còn bốn phép toán:

$$\alpha_{ik} = (x_i \oplus x_k) \lor \overline{(o_i \oplus o_k)}, \qquad \beta_{ik} = \overline{(x_i \oplus x_k)} \lor (o_i \oplus o_k). \tag{56}$$

Mẹo này tiết kiệm được $48$ cổng; vì vậy thiết kế của chúng ta tốn tổng cộng $396$ cổng.

Chiến lược chơi tic-tac-toe trong (47)–(56) hoạt động tốt trong hầu hết các trường hợp, nhưng nó cũng có một số lỗ hổng rõ rệt. Chẳng hạn, nó thua một cách muối mặt trong ván đấu

![Ván cờ tic-tac-toe thua cuộc (57)](../../assets/vol4a/eq_7_1_2_57.png)

$$\tag{57}$$

nước đi thứ hai của $\mathsf{X}$ là $d_3$, phòng thủ chống lại một đòn bắt đôi của $\mathsf{O}$, thế nhưng nó lại thực sự ép $\mathsf{O}$ tạo đòn bắt đôi ở góc đối diện! Một thất bại khác phát sinh, ví dụ, sau thế cờ $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \phantom{\mathsf{X}} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \phantom{\mathsf{O}} & | & \mathsf{O} \end{smallmatrix}$, khi nước đi $m_5$ dẫn đến ván cờ hòa $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \phantom{\mathsf{O}} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \mathsf{O} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \mathsf{X} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \mathsf{O} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, thay vì dẫn đến chiến thắng cho $\mathsf{X}$ như đã xuất hiện trong (46). Bài tập 65 sẽ vá lại những lỗ hổng này và thu được một đấu thủ tic-tac-toe Boole hoàn toàn chính xác mà chỉ cần $445$ cổng.

**\*Phân rã hàm (Functional decomposition).** Nếu hàm $f(x_1, \dots, x_n)$ có thể được viết dưới dạng $g\bigl(x_1, \dots, x_k, h(x_{k+1}, \dots, x_n)\bigr)$, thì thông thường sẽ là một ý tưởng hay nếu ta tính $y = h(x_{k+1}, \dots, x_n)$ trước rồi sau đó tính $g(x_1, \dots, x_k, y)$. Robert L. Ashenhurst đã mở đầu việc nghiên cứu các phép phân rã như vậy vào năm 1952 [xem *Annals Computation Lab. Harvard University* **29** (1957), 74–116], và nhận thấy rằng có một cách dễ dàng để nhận biết khi nào $f$ có tính chất đặc biệt này: Nếu ta viết bảng chân trị của $f$ thành một mảng $2^k \times 2^{n-k}$ như trong (36), với các hàng ứng với mỗi cách gán giá trị của $x_1 \dots x_k$ và các cột ứng với mỗi cách gán giá trị của $x_{k+1} \dots x_n$, thì các hàm con $g$ và $h$ mong muốn tồn tại khi và chỉ khi các cột của mảng này có tối đa hai giá trị khác nhau. Ví dụ, bảng chân trị của hàm $\langle x_1 x_2 \langle x_3 x_4 x_5 \rangle \rangle$ là

$$\begin{array}{cccccccc}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 0 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1
\end{array}$$

<!-- [Vol. 4A | Book Page 118 | PDF Page 135] -->
<a id="page-118"></a>

khi được biểu diễn dưới dạng hai chiều này. Một kiểu cột tương ứng với trường hợp $h(x_{k+1}, \dots, x_n) = 0$; kiểu kia tương ứng với $h(x_{k+1}, \dots, x_n) = 1$.

Tổng quát, tập các biến $X = \{x_1, \dots, x_n\}$ có thể được phân hoạch thành hai tập con rời nhau bất kỳ $Y = \{y_1, \dots, y_k\}$ và $Z = \{z_1, \dots, z_{n-k}\}$, và ta có thể có $f(x) = g(y, h(z))$. Ta có thể kiểm tra xem có tồn tại phép phân rã $(Y, Z)$ hay không bằng cách nhìn vào các cột của bảng chân trị $2^k \times 2^{n-k}$ mà các hàng của nó tương ứng với các giá trị của $y$. Nhưng có tới $2^n$ cách như vậy để phân hoạch $X$; và tất cả chúng đều là những ứng cử viên tiềm năng, ngoại trừ các trường hợp tầm thường khi $|Y| = 0$ hoặc $|Z| \le 1$. Làm thế nào ta có thể tránh phải kiểm tra một số lượng khả năng khổng lồ đến thế?

Một cách tiếp cận thực tế đã được khám phá bởi V. Y.-S. Shen, A. C. McKellar, và P. Weiner [*IEEE Transactions* **C-20** (1971), 304–309], mà phương pháp của họ thường chỉ cần $O(n^2)$ bước để nhận diện bất kỳ phân hoạch $(Y, Z)$ có ích tiềm năng nào có thể tồn tại. Ý tưởng cơ bản rất đơn giản: Giả sử $x_i \in Z$, $x_j \in Z$, và $x_m \in Y$. Định nghĩa tám vectơ nhị phân $\delta_l$ với $l = (l_1 l_2 l_3)_2$, trong đó $\delta_l$ có các giá trị $(l_1, l_2, l_3)$ lần lượt tại các thành phần $(i, j, m)$, và bằng không ở các vị trí khác. Xét một vectơ được chọn ngẫu nhiên bất kỳ $x = x_1 \dots x_n$, và tính $f_l = f(x \oplus \delta_l)$ với $0 \le l \le 7$. Khi đó bốn cặp

$$\binom{f_0}{f_1} \qquad \binom{f_2}{f_3} \qquad \binom{f_4}{f_5} \qquad \binom{f_6}{f_7} \tag{58}$$

sẽ xuất hiện trong một ma trận con $2 \times 4$ của bảng chân trị $2^k \times 2^{n-k}$. Vì vậy việc phân rã là bất khả thi nếu bốn cặp này đôi một phân biệt, hoặc nếu chúng chứa ba giá trị khác nhau.

Ta hãy gọi các cặp này là "tốt" nếu tất cả chúng đều bằng nhau, hoặc nếu chúng chỉ có hai giá trị khác nhau. Ngược lại thì chúng là "xấu". Nếu $f$ có hành vi về cơ bản là ngẫu nhiên, ta sẽ sớm tìm thấy các cặp xấu nếu thực hiện thí nghiệm này với một vài vectơ $x$ khác nhau được chọn ngẫu nhiên, bởi vì chỉ có $88$ trong số $256$ khả năng của $f_0 f_1 \dots f_7$ tương ứng với một bộ gồm các cặp tốt; xác suất tìm thấy các cặp tốt mười lần liên tiếp chỉ là $(\frac{88}{256})^{10} \approx .00002$. Và khi thực sự phát hiện ra các cặp xấu, ta có thể kết luận rằng

$$x_i \in Z \quad \text{và} \quad x_j \in Z \quad \Longrightarrow \quad x_m \in Z, \tag{59}$$

bởi vì phương án thay thế $x_m \in Y$ là bất khả thi.

Ví dụ, giả sử $n = 9$ và $f$ là hàm có bảng chân trị $11001001000011\dots 00101$ bao gồm $512$ bit có nghĩa nhất của số $\pi$ trong biểu diễn nhị phân. (Đây là "hàm có vẻ ngẫu nhiên" mà chúng ta đã nghiên cứu với $n = 4$ trong (5) và (6) ở trên.) Các cặp xấu đối với hàm $\pi$ này nhanh chóng được tìm thấy trong mỗi trường hợp $(i, j, m)$ có $m \ne i < j \ne m$. Thật vậy, trong các thí nghiệm của tác giả, $170$ trong số $252$ trường hợp đó đã được quyết định ngay lập tức; số lượng trung bình các vectơ $x$ ngẫu nhiên cho mỗi trường hợp chỉ là $1.52$; và chỉ có một trường hợp cần tới tám vectơ $x$ trước khi các cặp xấu xuất hiện. Do đó (59) đúng với mọi bộ $(i, j, m)$ liên quan, và hàm này rõ ràng là không thể phân rã được (indecomposable). Trên thực tế, bài tập 73 chỉ ra rằng ta không cần phải thực hiện đủ $252$ phép kiểm tra để xác lập tính không phân rã được của hàm $\pi$ này; chỉ cần $\binom{n}{2} = 36$ phép kiểm tra trong số đó là đã đủ.

Chuyển sang một hàm ít ngẫu nhiên hơn, đặt $f(x_1, \dots, x_9) = (\det X) \bmod 2$, trong đó

$$X = \begin{pmatrix} x_1 & x_2 & x_3 \\ x_4 & x_5 & x_6 \\ x_7 & x_8 & x_9 \end{pmatrix}. \tag{60}$$

<!-- [Vol. 4A | Book Page 119 | PDF Page 136] -->
<a id="page-119"></a>

Hàm này không thỏa mãn điều kiện (59) khi $i = 1$, $j = 2$, và $m = 3$, bởi vì không có cặp xấu nào trong trường hợp đó. Nhưng nó thỏa mãn (59) với $4 \le m \le 9$ khi $\{i, j\} = \{1, 2\}$. Ta có thể biểu thị hành vi này bằng cách viết tắt thuận tiện '$12 \Rightarrow 456789$'; tập hợp đầy đủ của các phép kéo theo, cho tất cả các cặp $\{i, j\}$, là

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 456789 & 18 \Rightarrow 34569 & 27 \Rightarrow 34569 & 37 \Rightarrow 24568 & 48 \Rightarrow 12369 & 67 \Rightarrow 12358 \\
13 \Rightarrow 456789 & 19 \Rightarrow 24568 & 28 \Rightarrow 134679 & 38 \Rightarrow 14567 & 49 \Rightarrow 12358 & 68 \Rightarrow 12347 \\
14 \Rightarrow 235689 & 23 \Rightarrow 456789 & 29 \Rightarrow 14567 & 39 \Rightarrow 124578 & 56 \Rightarrow 123789 & 69 \Rightarrow 124578 \\
15 \Rightarrow 36789 & 24 \Rightarrow 36789 & 34 \Rightarrow 25789 & 45 \Rightarrow 123789 & 57 \Rightarrow 12369 & 78 \Rightarrow 123456 \\
16 \Rightarrow 25789 & 25 \Rightarrow 134679 & 35 \Rightarrow 14789 & 46 \Rightarrow 123789 & 58 \Rightarrow 134679 & 79 \Rightarrow 123456 \\
17 \Rightarrow 235689 & 26 \Rightarrow 14789 & 36 \Rightarrow 124578 & 47 \Rightarrow 235689 & 59 \Rightarrow 12347 & 89 \Rightarrow 123456
\end{array}$$

(xem bài tập 69). Các cặp xấu khó tìm hơn một chút khi ta thăm dò ngẫu nhiên hàm này: Số lượng trung bình các vectơ $x$ cần thiết trong các thí nghiệm của tác giả đã tăng lên khoảng $3.6$, khi các cặp xấu thực sự tồn tại. Và tất nhiên cần phải giới hạn việc kiểm tra bằng cách chọn một ngưỡng dung sai $t$ rồi từ bỏ khi $t$ lần thử liên tiếp thất bại trong việc tìm ra cặp xấu. Việc chọn $t = 10$ sẽ tìm ra tất cả ngoại trừ $8$ trong số $198$ phép kéo theo được liệt kê ở trên.

Các phép kéo theo như (59) là những mệnh đề Horn (Horn clauses), và ta đã biết từ Mục 7.1.1 rằng rất dễ thực hiện các suy diễn tiếp theo từ các mệnh đề Horn. Thật vậy, phương pháp ở bài tập 74 sẽ suy ra rằng phân hoạch khả dĩ duy nhất có $|Z| > 1$ là phân hoạch tầm thường ($Y = \emptyset$, $Z = \{x_1, \dots, x_9\}$), sau khi xem xét chưa tới $50$ trường hợp $(i, j, m)$.

Các kết quả tương tự cũng xảy ra khi $f(x_1, \dots, x_9) = [\text{per } X > 0]$, trong đó $\text{per}$ biểu thị hàm *định thức dương* (permanent). (Trong trường hợp này, $f$ cho ta biết liệu có tồn tại một cặp ghép hoàn hảo trong đồ thị con hai phía của $K_{3,3}$ có các cạnh được xác định bởi các biến $x_1 \dots x_9$ hay không.) Lúc này chỉ có $180$ phép kéo theo,

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 456789 & 18 \Rightarrow 3459 & 27 \Rightarrow 3459 & 37 \Rightarrow 2468 & 48 \Rightarrow 1269 & 67 \Rightarrow 1358 \\
13 \Rightarrow 456789 & 19 \Rightarrow 2468 & 28 \Rightarrow 134679 & 38 \Rightarrow 1567 & 49 \Rightarrow 1358 & 68 \Rightarrow 2347 \\
14 \Rightarrow 235689 & 23 \Rightarrow 456789 & 29 \Rightarrow 1567 & 39 \Rightarrow 124578 & 56 \Rightarrow 123789 & 69 \Rightarrow 124578 \\
15 \Rightarrow 3678 & 24 \Rightarrow 3678 & 34 \Rightarrow 2579 & 45 \Rightarrow 123789 & 57 \Rightarrow 1269 & 78 \Rightarrow 123456 \\
16 \Rightarrow 2579 & 25 \Rightarrow 134679 & 35 \Rightarrow 1489 & 46 \Rightarrow 123789 & 58 \Rightarrow 134679 & 79 \Rightarrow 123456 \\
17 \Rightarrow 235689 & 26 \Rightarrow 1489 & 36 \Rightarrow 124578 & 47 \Rightarrow 235689 & 59 \Rightarrow 2347 & 89 \Rightarrow 123456,
\end{array}$$

mà chỉ $122$ trong số đó sẽ được phát hiện với ngưỡng cắt $t = 10$. (Cách chọn $t$ tốt nhất chưa rõ ràng; có lẽ nó nên biến thiên động.) Dù vậy, $122$ mệnh đề Horn đó vẫn là quá đủ để xác lập tính không phân rã được.

Thế còn một hàm phân rã được thì sao? Với $f = \langle x_2 x_3 x_6 x_9 \langle x_1 x_4 x_5 x_7 x_8 \rangle \rangle$, ta thu được $i \land j \Rightarrow m$ với mọi $m \notin \{i, j\}$, ngoại trừ khi $\{i, j\} \subseteq \{1, 4, 5, 7, 8\}$; trong trường hợp sau, $m$ cũng phải thuộc về $\{1, 4, 5, 7, 8\}$. Mặc dù chỉ có $185$ trong số $212$ phép kéo theo này được phát hiện với ngưỡng dung sai $t = 10$, phân hoạch $Y = \{x_2, x_3, x_6, x_9\}$, $Z = \{x_1, x_4, x_5, x_7, x_8\}$ vẫn nhanh chóng nổi lên như một khả năng mạnh mẽ.

Bất cứ khi nào một phép phân rã tiềm năng được củng cố bởi các bằng chứng, ta cần kiểm chứng rằng bảng chân trị $2^k \times 2^{n-k}$ tương ứng thực sự chỉ có một hoặc hai cột phân biệt. Nhưng chúng ta rất sẵn lòng bỏ ra $2^n$ đơn vị thời gian cho việc kiểm chứng đó, bởi vì nhờ vậy ta đã đơn giản hóa được rất nhiều việc tính giá trị của $f$.

<!-- [Vol. 4A | Book Page 120 | PDF Page 137] -->
<a id="page-120"></a>

Hàm so sánh $f = \bigl[(x_1 x_2 x_3 x_4)_2 \ge (x_5 x_6 x_7 x_8)_2 + x_9\bigr]$ là một trường hợp thú vị khác. $184$ phép kéo theo có thể suy diễn tiềm năng của nó là

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 3456789 & 18 \Rightarrow 2345679 & 27 \Rightarrow 34689 & 37 \Rightarrow 489 & 48 \Rightarrow 9 & 67 \Rightarrow 23489 \\
13 \Rightarrow 2456789 & 19 \Rightarrow 2345678 & 28 \Rightarrow 34679 & 38 \Rightarrow 479 & 49 \Rightarrow 8 & 68 \Rightarrow 23479 \\
14 \Rightarrow 2356789 & 23 \Rightarrow 46789 & 29 \Rightarrow 34678 & 39 \Rightarrow 478 & 56 \Rightarrow 1234789 & 69 \Rightarrow 23478 \\
15 \Rightarrow 2346789 & 24 \Rightarrow 36789 & 34 \Rightarrow 789 & 45 \Rightarrow 1236789 & 57 \Rightarrow 1234689 & 78 \Rightarrow 349 \\
16 \Rightarrow 2345789 & 25 \Rightarrow 1346789 & 35 \Rightarrow 1246789 & 46 \Rightarrow 23789 & 58 \Rightarrow 1234679 & 79 \Rightarrow 348 \\
17 \Rightarrow 2345689 & 26 \Rightarrow 34789 & 36 \Rightarrow 24789 & 47 \Rightarrow 389 & 59 \Rightarrow 1234678 & 89 \Rightarrow 4,
\end{array}$$

và $145$ trong số đó đã được tìm thấy khi $t = 10$. Ba phép phân rã tự bộc lộ trong trường hợp này, có $Z = \{x_4, x_8, x_9\}$, $Z = \{x_3, x_4, x_7, x_8, x_9\}$, và $Z = \{x_2, x_3, x_4, x_6, x_7, x_8, x_9\}$ tương ứng. Ashenhurst đã chứng minh rằng ta có thể rút gọn $f$ ngay lập tức ngay khi tìm thấy một phép phân rã không tầm thường; các phép phân rã khác sẽ xuất hiện sau đó, khi ta cố gắng rút gọn các hàm đơn giản hơn là $g$ và $h$.

**\*Phân rã các hàm bộ phận.** Khi hàm $f$ chỉ được quy định bộ phận, một phép phân rã với phân hoạch $(Y, Z)$ xoay quanh việc có thể gán giá trị cho các tùy định sao cho chỉ có tối đa hai cột khác nhau xuất hiện trong bảng chân trị $2^k \times 2^{n-k}$ tương ứng.

Hai vectơ $u_1 \dots u_m$ và $v_1 \dots v_m$ bao gồm các ký hiệu $0$, $1$, và $*$ được gọi là *không tương thích* (incompatible) nếu hoặc $u_j = 0$ và $v_j = 1$ hoặc $u_j = 1$ và $v_j = 0$, với một $j$ nào đó — tương đương với việc các khối lập phương con của khối lập phương $m$ chiều được xác định bởi $u$ và $v$ không có điểm chung nào. Xét đồ thị có các đỉnh là các cột của một bảng chân trị chứa tùy định, trong đó $u \mathrel{\text{---}} v$ khi và chỉ khi $u$ và $v$ không tương thích. Ta có thể gán giá trị cho các dấu $*$ để đạt được tối đa hai cột phân biệt khi và chỉ khi đồ thị này là *đồ thị hai phía* (bipartite). Bởi lẽ nếu $u_1, \dots, u_l$ đôi một tương thích với nhau, thì phần tử đồng thuận tổng quát (generalized consensus) $u_1 \sqcup \cdots \sqcup u_l$ của chúng, được định nghĩa trong bài tập 7.1.1–32, sẽ tương thích với tất cả chúng. [Xem S. L. Hight, *IEEE Trans.* **C-22** (1973), 103–110; E. Boros, V. Gurvich, P. L. Hammer, T. Ibaraki, và A. Kogan, *Discrete Applied Math.* **62** (1995), 51–75.] Vì một đồ thị là hai phía khi và chỉ khi nó không chứa chu trình lẻ nào, ta có thể dễ dàng kiểm tra điều kiện này bằng thuật toán tìm kiếm theo chiều sâu (xem Mục 7.4.1).

Hệ quả là phương pháp của Shen, McKellar, và Weiner cũng hoạt động khi có mặt các tùy định: Bốn cặp trong (58) được coi là xấu khi và chỉ khi có ba cặp trong số chúng đôi một không tương thích với nhau. Ta có thể vận hành gần như trước, mặc dù các cặp xấu tự nhiên sẽ khó tìm hơn khi có nhiều dấu $*$ (xem bài tập 72). Tuy nhiên, định lý của Ashenhurst không còn áp dụng được nữa. Khi tồn tại nhiều phép phân rã, tất cả chúng đều cần được khảo sát thêm, bởi vì chúng có thể sử dụng những cách gán giá trị khác nhau cho các tùy định, và một số cách có thể tốt hơn những cách khác.

Mặc dù hầu hết các hàm $f(x)$ không có phép phân rã đơn giản $g(y, h(z))$, ta không cần phải từ bỏ hy vọng quá sớm, bởi vì các dạng khác như $g(y, h_1(z), h_2(z))$ rất có thể sẽ dẫn đến một dây chuyền hiệu quả. Ví dụ, nếu $f$ đối xứng đối với ba biến $\{z_1, z_2, z_3\}$ của nó, ta luôn có thể viết $f(x) = g\bigl(y, S_{1,2}(z_1, z_2, z_3), S_{1,3}(z_1, z_2, z_3)\bigr)$, vì $S_{1,2}(z_1, z_2, z_3)$ và $S_{1,3}(z_1, z_2, z_3)$ đặc trưng hoàn toàn cho giá trị của $z_1 + z_2 + z_3$. (Chú ý rằng chỉ cần bốn bước là đủ để tính cả $S_{1,2}$ lẫn $S_{1,3}$.)

Tổng quát, như đã được H. A. Curtis nhận xét [*JACM* **8** (1961), 484–496], $f(x)$ có thể được biểu diễn dưới dạng $g\bigl(y, h_1(z), \dots, h_r(z)\bigr)$ khi và chỉ khi bảng chân trị $2^k \times 2^{n-k}$

<!-- [Vol. 4A | Book Page 121 | PDF Page 138] -->
<a id="page-121"></a>

tương ứng với $Y$ và $Z$ có tối đa $2^r$ cột khác nhau. Và khi có mặt các tùy định, kết quả tương tự vẫn đúng khi và chỉ khi đồ thị không tương thích đối với $Y$ và $Z$ có thể được tô màu bằng tối đa $2^r$ màu.

Ví dụ, hàm $f(x) = (\det X) \bmod 2$ được xét ở trên hóa ra chỉ có tám cột phân biệt khi $Z = \{x_4, x_5, x_6, x_7, x_8, x_9\}$; đó là một con số nhỏ đến kinh ngạc, nếu xét đến việc bảng chân trị có $8$ hàng và $64$ cột. Từ sự kiện này, ta có thể được dẫn dắt tới việc khám phá ra cách khai triển một định thức theo các phần phụ đại số của hàng đầu tiên,

$$f(x) = x_1 \land h_1(x_4, \dots, x_9) \oplus x_2 \land h_2(x_4, \dots, x_9) \oplus x_3 \land h_3(x_4, \dots, x_9),$$

nếu trước đó ta chưa biết quy tắc như vậy.

Khi có $d \le 2^r$ cột khác nhau, ta có thể nghĩ về $f(x)$ như một hàm của $y$ và $h(z)$, trong đó $h$ ánh xạ mỗi vectơ nhị phân $z_1 \dots z_{n-k}$ vào một trong các giá trị $\{0, 1, \dots, d - 1\}$. Như vậy $(h_1, \dots, h_r)$ về bản chất là một phép mã hóa của các kiểu cột khác nhau, và ta hy vọng tìm được những hàm rất đơn giản $h_1, \dots, h_r$ cung cấp một phép mã hóa như thế. Hơn nữa, nếu $d$ thực sự nhỏ hơn $2^r$, hàm $g(y, h_1, \dots, h_r)$ sẽ có nhiều tùy định rất có thể giúp làm giảm chi phí của nó.

Các cột phân biệt cũng có thể gợi ý một hàm $g$ mà đối với nó các hàm $h$ lại có chứa tùy định. Chẳng hạn, ta có thể sử dụng $g(y_1, y_2, h_1, h_2) = \bigl(y_1 \oplus (h_1 \land y_2)\bigr) \land h_2$ khi tất cả các cột đều có dạng $(0, 0, 0, 0)^T$ hoặc $(0, 0, 1, 1)^T$ hoặc $(0, 1, 1, 0)^T$; khi đó giá trị của $h_1(z)$ là tùy ý khi $z$ tương ứng với một cột toàn số không. H. A. Curtis đã giải thích cách khai thác ý tưởng này khi $|Y| = 1$ và $|Z| = n - 1$ [xem *IEEE Transactions* **C-25** (1976), 1033–1044].

Để xem một thảo luận toàn diện về các kỹ thuật phân rã, hãy tham khảo Richard M. Karp, *J. Society for Industrial and Applied Math.* **11** (1963), 291–335.

**Các giá trị $n$ lớn hơn.** Từ đầu đến giờ chúng ta mới chỉ xem xét những ví dụ khá nhỏ của hàm Boole. Định lý S cho ta biết rằng các ví dụ lớn và ngẫu nhiên tự bản chất là rất khó; nhưng các ví dụ trong thực tế lại rất có thể mang tính phi ngẫu nhiên cao. Vì vậy việc tìm kiếm các phép rút gọn bằng những phương pháp heuristic là hoàn toàn hợp lý.

Khi $n$ tăng lên, những cách tốt nhất hiện được biết đến để xử lý các hàm Boole thường bắt đầu bằng một dây chuyền Boole — chứ không phải bằng một bảng chân trị khổng lồ — và cố gắng cải thiện dây chuyền đó thông qua "những thay đổi cục bộ" (local changes). Dây chuyền có thể được xác định bởi một hệ phương trình. Khi đó, nếu một kết quả trung gian chỉ được sử dụng trong tương đối ít các bước tiếp theo, ta có thể thử loại bỏ nó, tạm thời biến những bước tiếp theo đó thành các hàm ba biến, và định hình lại các hàm đó nhằm tạo ra một dây chuyền tốt hơn khi có thể.

Ví dụ, giả sử cổng $x_i = x_j \circ x_k$ chỉ được sử dụng duy nhất một lần, trong cổng $x_l = x_i \mathbin{\square} x_m$, sao cho $x_l = (x_j \circ x_k) \mathbin{\square} x_m$. Các cổng khác có thể đã tồn tại sẵn, qua đó ta đã tính được những hàm khác của $x_j$, $x_k$, và $x_m$; đồng thời định nghĩa của $x_j$, $x_k$, và $x_m$ có thể hàm ý rằng một số bộ giá trị kết hợp của $(x_j, x_k, x_m)$ là không thể xảy ra. Do đó ta có thể tính được $x_l$ từ các cổng khác bằng cách chỉ thực hiện thêm một phép toán nữa. Chẳng hạn, nếu $x_i = x_j \land x_k$ và $x_l = x_i \lor x_m$, đồng thời nếu các giá trị $x_j \lor x_m$ và $x_k \lor x_m$ đã xuất hiện ở đâu đó trong dây chuyền, ta có thể đặt $x_l = (x_j \lor x_m) \land (x_k \lor x_m)$; cách này loại bỏ được $x_i$ và giảm chi phí đi $1$. Hoặc nếu,

<!-- [Vol. 4A | Book Page 122 | PDF Page 139] -->
<a id="page-122"></a>

chẳng hạn, $x_j \land (x_k \oplus x_m)$ xuất hiện ở nơi khác và ta biết rằng $x_j x_k x_m \ne 101$, ta có thể đặt $x_l = x_m \oplus \bigl(x_j \land (x_k \oplus x_m)\bigr)$.

Nếu $x_i$ chỉ được dùng trong $x_l$ và $x_l$ chỉ được dùng trong $x_p$, thì cổng $x_p$ phụ thuộc vào bốn biến, và ta có thể giảm chi phí bằng cách sử dụng hiểu biết toàn diện của mình về các hàm bốn biến, thu được $x_p$ theo một cách tốt hơn trong khi loại bỏ được cả $x_i$ lẫn $x_l$. Tương tự, nếu $x_i$ chỉ xuất hiện trong $x_l$ và $x_p$, ta có thể loại bỏ $x_i$ nếu tìm được một cách tốt hơn để tính hai hàm bốn biến khác nhau, có thể kèm theo các tùy định và có sẵn miễn phí các hàm khác của bốn biến đó. Một lần nữa, chúng ta biết cách giải quyết những bài toán như vậy bằng cách sử dụng phương pháp dấu chân đã thảo luận ở trên.

Khi không có thay đổi cục bộ nào có khả năng làm giảm chi phí, ta cũng có thể thử các thay đổi cục bộ giữ nguyên hoặc thậm chí làm tăng chi phí, nhằm khám phá các loại dây chuyền khác nhau có thể giúp đơn giản hóa theo những hướng khác. Chúng ta sẽ thảo luận sâu rộng về các phương pháp tìm kiếm cục bộ như vậy trong Mục 7.10.

Những bài khảo sát xuất sắc về các kỹ thuật tối ưu hóa Boole, mà các kỹ sư điện gọi là bài toán "tổng hợp logic đa mức" (multilevel logic synthesis), đã được công bố bởi R. K. Brayton, G. D. Hachtel, và A. L. Sangiovanni-Vincentelli, *Proceedings of the IEEE* **78** (1990), 264–300, và trong cuốn sách *Synthesis and Optimization of Digital Circuits* của G. De Micheli (McGraw–Hill, 1994).

**Các cận dưới.** Định lý S cho ta biết rằng hầu như mọi hàm Boole có $n \ge 12$ biến đều khó tính giá trị, đòi hỏi một dây chuyền có độ dài vượt quá $2^n/n$. Thế nhưng các máy tính hiện đại, vốn được chế tạo từ các mạch logic liên quan đến những tín hiệu điện biểu diễn hàng nghìn biến Boole, vẫn vui vẻ tính giá trị hàng tỷ tỷ hàm Boole mỗi micro-giây. Rõ ràng là có rất nhiều hàm quan trọng có thể được tính giá trị nhanh chóng, bất chấp Định lý S. Thật vậy, phép chứng minh của định lý đó là gián tiếp; chúng ta chỉ đơn giản đếm số trường hợp có chi phí thấp, nên hoàn toàn chẳng biết thêm được điều gì về bất kỳ ví dụ cụ thể nào có thể phát sinh trong thực tế. Khi muốn tính một hàm cho trước và chỉ nghĩ ra được một cách làm nặng nhọc, làm sao ta có thể chắc chắn rằng không có một lối tắt khéo léo nào?

Câu trả lời cho câu hỏi đó gần như là một nỗi hổ thẹn: Sau hàng thập kỷ nghiên cứu tập trung, các nhà khoa học máy tính vẫn không thể tìm ra *bất kỳ* họ hàm tường minh $f(x_1, \dots, x_n)$ nào có chi phí phi tuyến tính cố hữu khi $n$ tăng lên. Hành vi thực sự là $2^n/n$, nhưng chưa có một cận dưới nào mạnh cỡ $n\log\log\log n$ được chứng minh! Tất nhiên chúng ta có thể dàn dựng những ví dụ nhân tạo, chẳng hạn như "bảng chân trị nhỏ nhất theo thứ tự từ điển có độ dài $2^n$ mà không thể đạt được bởi bất kỳ dây chuyền Boole nào có độ dài $\lfloor 2^n/n \rfloor - 1$"; nhưng những hàm như vậy chắc chắn không phải là tường minh. Bảng chân trị của một hàm tường minh $f(x_1, \dots, x_n)$ phải có thể tính được trong tối đa, chẳng hạn, $2^{cn}$ đơn vị thời gian với một hằng số $c$ nào đó; nghĩa là, thời gian cần thiết để xác định tất cả các giá trị của hàm phải là đa thức theo độ dài của bảng chân trị. Dưới những quy tắc nền tảng đó, hiện chưa có họ hàm một đầu ra nào được biết là có độ phức tạp tổ hợp vượt quá $3n + O(1)$ khi $n \to \infty$. [Xem N. Blum, *Theoretical Computer Science* **28** (1984), 337–345.]

Bức tranh không hoàn toàn ảm đạm, bởi vì một số cận dưới *tuyến tính* thú vị đã được chứng minh cho các hàm có tầm quan trọng thực tế. Một cách cơ bản để thu được những kết quả như vậy đã được N. P. Red'kin đưa ra vào năm 1970: Giả sử ta có

<!-- [Vol. 4A | Book Page 123 | PDF Page 140] -->
<a id="page-123"></a>

một dây chuyền tối ưu có chi phí $r$ cho $f(x_1, \dots, x_n)$. Bằng cách đặt $x_n \leftarrow 0$ hoặc $x_n \leftarrow 1$, ta thu được các dây chuyền rút gọn cho các hàm $g(x_1, \dots, x_{n-1}) = f(x_1, \dots, x_{n-1}, 0)$ và $h(x_1, \dots, x_{n-1}) = f(x_1, \dots, x_{n-1}, 1)$, có chi phí là $r - u$ nếu $x_n$ được sử dụng làm đầu vào cho $u$ cổng khác nhau. Hơn nữa, nếu $x_n$ được sử dụng trong một cổng "dẫn kênh" (canalizing gate) $x_i = x_n \circ x_k$, trong đó toán tử $\circ$ không phải là $\oplus$ cũng không phải là $\equiv$, thì một cách gán giá trị nào đó của $x_n$ sẽ ép $x_i$ trở thành hằng số, qua đó rút gọn hơn nữa dây chuyền cho $g$ hoặc $h$. Do đó, các cận dưới của $g$ và/hoặc $h$ sẽ dẫn đến một cận dưới của $f$. (Xem các bài tập 77–81.)

Nhưng những phép chứng minh cho các cận dưới phi tuyến nằm ở đâu? Hầu hết mọi bài toán có câu trả lời có-không đều có thể được phát biểu dưới dạng một hàm Boole, nên không hề thiếu những hàm tường minh mà ta không biết cách tính trong thời gian tuyến tính, hay thậm chí trong thời gian đa thức. Ví dụ, bất kỳ đồ thị có hướng $G$ nào có tập đỉnh $\{v_1, \dots, v_m\}$ đều có thể được biểu diễn bằng ma trận kề $X$ của nó, trong đó $x_{ij} = [v_i \to v_j]$; khi đó

$$f(x_{12}, \dots, x_{1m}, \dots, x_{m1}, \dots, x_{m(m-1)}) = \bigl[G \text{ có đường đi Hamilton}\bigr] \tag{61}$$

là một hàm Boole của $n = m(m - 1)$ biến. Chúng ta vô cùng mong ước có thể tính được hàm này trong, chẳng hạn, $n^4$ bước. Ta thực sự biết cách tính bảng chân trị của $f$ trong $O(m!\,2^n) = 2^{n + O(\sqrt{n}\log n)}$ bước, vì chỉ tồn tại $m!$ đường đi Hamilton tiềm năng; do đó $f$ quả thực là "tường minh". Nhưng không ai biết cách tính $f$ trong thời gian đa thức, hay cách chứng minh rằng không tồn tại một dây chuyền $4n$ bước.

Theo tất cả những gì chúng ta biết, các dây chuyền Boole ngắn cho $f$ có thể tồn tại với mỗi $n$. Xét cho cùng, Hình 9 và Hình 10 đã hé lộ sự tồn tại của những dây chuyền khéo léo đến mức ma quái ngay cả trong trường hợp $4$ và $5$ biến. Các dây chuyền hiệu quả cho tất cả những bài toán lớn hơn mà chúng ta sẽ từng cần giải quyết rất có thể đang nằm "ngoài kia" — nhưng lại hoàn toàn vượt quá tầm với của chúng ta, bởi vì ta không có đủ thời gian để tìm ra chúng. Ngay cả khi một đấng toàn tri tiết lộ những dây chuyền đơn giản đó cho chúng ta, ta cũng có thể thấy chúng không thể nào hiểu nổi, bởi vì phép chứng minh ngắn nhất cho tính đúng đắn của chúng có thể còn dài hơn số lượng tế bào trong não bộ của chúng ta.

Định lý S loại trừ một kịch bản như vậy đối với hầu hết các hàm Boole. Nhưng sẽ chỉ có ít hơn $2^{100}$ hàm Boole từng có tầm quan trọng thực tế trong toàn bộ lịch sử thế giới, và Định lý S chẳng cho ta biết một chút thông tin nào về chúng cả.

Tuy nhiên, vào năm 1974, Larry Stockmeyer và Albert Meyer đã có thể xây dựng được một hàm Boole $f$ có độ phức tạp được chứng minh là khổng lồ. Hàm $f$ của họ không "tường minh" theo nghĩa chính xác được mô tả ở trên, nhưng nó cũng không hề nhân tạo; nó phát sinh một cách tự nhiên trong logic toán học. Hãy xét các phát biểu ký hiệu như

$$\begin{align}
&\mathtt{048+1015\ne 1063;} \tag{62} \\
&\mathtt{\forall m\exists n(m<n+1);} \tag{63} \\
&\mathtt{\forall n\exists m(m+1<n);} \tag{64} \\
&\mathtt{\forall a\forall b(b\ge a+2\Rightarrow \exists ab(a<ab\land ab<b));} \tag{65} \\
&\mathtt{\forall A\forall B(A\equiv B\Leftrightarrow \neg\exists n(n\in A\land n\notin B\lor n\in B\land n\notin A));} \tag{66} \\
&\mathtt{\forall A(\exists n(n\in A)\Rightarrow \exists m(m\in A\land \forall n(n\in A\Rightarrow m\le n)));} \tag{67} \\
&\mathtt{\forall A(\exists n(n\in A)\Rightarrow \exists m(m\in A\land \forall n(n\in A\Rightarrow m\ge n)));} \tag{68} \\
&\mathtt{\exists P\forall a((a\in P\Leftrightarrow a+3\notin P)\Leftrightarrow a<1000);} \tag{69} \\
&\mathtt{\forall A\forall B(\forall C\forall c(C\equiv A\land c=1\lor C\equiv B\land c=0\Rightarrow (\forall n(n\in C\Leftrightarrow n+1\in C)\Leftrightarrow c=1))\Rightarrow \neg A\equiv B).} \tag{70}
\end{align}$$

<!-- [Vol. 4A | Book Page 124 | PDF Page 141] -->
<a id="page-124"></a>

Stockmeyer và Meyer đã định nghĩa một ngôn ngữ $L$ bằng cách sử dụng bảng chữ cái gồm 63 ký tự

$$\mathtt{\forall\exists\neg()\equiv\in\notin+\land\lor\Rightarrow\Leftrightarrow<\le=\ne\ge>abcdefghijklmnopqABCDEFGHIJKLMNOPQ0123456789}$$

và gán ý nghĩa thông thường cho các ký hiệu này. Các xâu chữ cái viết thường bên trong các câu của $L$, như '$\mathtt{ab}$' trong (65), biểu diễn các biến số, bị giới hạn ở các số nguyên không âm; các xâu chữ cái viết hoa biểu diễn các biến tập hợp, bị giới hạn ở các tập hợp hữu hạn gồm những số như vậy. Ví dụ, (66) có nghĩa là: "Với mọi tập hợp hữu hạn $A$ và $B$, ta có $A = B$ khi và chỉ khi không tồn tại một số $n$ thuộc $A$ nhưng không thuộc $B$, hoặc thuộc $B$ nhưng không thuộc $A$." Một số phát biểu này là đúng; những phát biểu khác là sai. (Xem bài tập 82.)

Tất cả các xâu (62)–(70) đều thuộc $L$, nhưng ngôn ngữ này thực chất khá hạn chế: Phép toán số học duy nhất được cho phép trên một số là cộng thêm một hằng số; ta có thể viết '$\mathtt{a+13}$' nhưng không thể viết '$\mathtt{a+b}$'. Quan hệ duy nhất được cho phép giữa một số và một tập hợp là quan hệ thuộc ($\mathtt{\in}$ hoặc $\mathtt{\notin}$). Quan hệ duy nhất được cho phép giữa các tập hợp là quan hệ bằng nhau ($\mathtt{\equiv}$). Hơn nữa, mọi biến đều phải được lượng từ hóa bởi $\mathtt{\exists}$ hoặc $\mathtt{\forall}$.\*

Mọi câu của $L$ có độ dài $k \le n$ đều có thể được biểu diễn bằng một vectơ nhị phân có độ dài $6n$, với các số không ở $6(n - k)$ bit cuối cùng. Gọi $f(x)$ là một hàm Boole gồm $6n$ biến sao cho $f(x) = 1$ bất cứ khi nào $x$ biểu diễn một câu đúng của $L$, và $f(x) = 0$ bất cứ khi nào $x$ biểu diễn một câu sai; giá trị của $f(x)$ không được quy định (tùy định) khi $x$ không biểu diễn một câu có nghĩa. Bảng chân trị của một hàm $f$ như vậy có thể được xây dựng trong một số hữu hạn bước, theo các định lý của Büchi và Elgot [*Zeitschrift für math. Logik und Grundlagen der Math.* **6** (1960), 66–92; *Transactions of the Amer. Math. Soc.* **98** (1961), 21–51]. Nhưng "hữu hạn" không có nghĩa là "khả thi": Stockmeyer và Meyer đã chứng minh rằng

$$C(f) > 2^{r-5} \qquad \text{bất cứ khi nào } n \ge 460 + .302r + 5.08\ln r \text{ và } r > 36. \tag{71}$$

Cụ thể, ta có $C(f) > 2^{426} > 10^{128}$ khi $n = 621$. *Một dây chuyền Boole với số lượng cổng nhiều như vậy sẽ không bao giờ có thể được chế tạo*, bởi vì $10^{128}$ đã là một cận trên hào phóng cho tổng số proton trong vũ trụ. Vì vậy đây là một bài toán hữu hạn, khá nhỏ nhưng sẽ không bao giờ được giải quyết.

Chi tiết về phép chứng minh của Stockmeyer và Meyer xuất hiện trên tạp chí *JACM* **49** (2002), 753–784. Ý tưởng cơ bản là ngôn ngữ $L$, mặc dù hạn chế, vẫn đủ phong phú để mô tả các bảng chân trị và độ phức tạp của các dây chuyền Boole bằng những câu khá ngắn; do đó $f$ phải xử lý những đầu vào mà về bản chất là tự quy chiếu đến chính chúng.

**\*Tài liệu đọc thêm.** Hàng nghìn bài báo quan trọng đã được viết về mạng các cổng Boole, bởi vì những mạng như vậy làm nền tảng cho rất nhiều khía cạnh của lý thuyết và thực hành. Trong mục này, chúng ta chủ yếu tập trung vào các chủ đề liên quan đến lập trình máy tính cho các máy tuần tự. Nhưng các chủ đề khác cũng đã được khảo sát sâu rộng, có sự liên quan hàng đầu đến tính toán song song, chẳng hạn như việc nghiên cứu các mạch có độ sâu nhỏ mà trong đó các cổng có thể có số lượng đầu vào tùy ý ("độ vào không giới hạn" — unlimited fan-in). Cuốn sách *The Complexity of*

> \* Nói một cách kỹ thuật, các câu của $L$ thuộc về "logic đơn nguyên bậc hai yếu với một phần tử kế tiếp" (weak second-order monadic logic with one successor). Logic bậc hai yếu cho phép lượng từ hóa trên các tập hợp hữu hạn; logic đơn nguyên với $k$ phần tử kế tiếp là lý thuyết về các cây $k$-phân không gán nhãn.

<!-- [Vol. 4A | Book Page 125 | PDF Page 142] -->
<a id="page-125"></a>

*Boolean Functions* (Teubner and Wiley, 1987) của Ingo Wegener cung cấp một lời giới thiệu tốt cho toàn bộ chủ đề này.

Chúng ta phần lớn đã xem xét các dây chuyền Boole mà trong đó mọi toán tử hai ngôi đều có tầm quan trọng ngang nhau. Đối với mục đích của chúng ta, các cổng như $\oplus$ hoặc $\overline{\subset}$ không đáng mong muốn hơn mà cũng chẳng kém hơn các cổng như $\land$ hoặc $\lor$. Nhưng thật tự nhiên khi tự hỏi liệu ta có thể xoay xở chỉ với các toán tử đơn điệu $\land$ và $\lor$ khi tính giá trị một hàm đơn điệu hay không. Alexander Razborov đã phát triển những kỹ thuật chứng minh đầy ấn tượng để chỉ ra rằng, trên thực tế, bản thân các toán tử đơn điệu có những hạn chế cố hữu về năng lực. Ông đã chứng minh, chẳng hạn, rằng mọi dây chuyền $\text{AND}$-$\text{OR}$ dùng để xác định xem định thức dương (permanent) của một ma trận $n \times n$ gồm các số $0$ và $1$ bằng không hay khác không đều phải có chi phí $n^{\Omega(\log n)}$. [Xem *Doklady Akademii Nauk SSSR* **281** (1985), 798–801; *Matematicheskie Zametki* **37** (1985), 887–900.] Ngược lại, chúng ta sẽ thấy trong Mục 7.5.1 rằng bài toán này, tương đương với "cặp ghép trên đồ thị hai phía", có thể giải được chỉ trong $O(n^{2.5})$ bước. Hơn nữa, các phương pháp hiệu quả trong mục đó có thể được cài đặt dưới dạng các dây chuyền Boole có chi phí chỉ lớn hơn một chút, khi ta cho phép phép phủ định hoặc các phép toán Boole khác ngoài $\land$ và $\lor$. (Vaughan Pratt đã gọi điều này là "sức mạnh của tư duy phủ định" — the power of negative thinking.) Phần giới thiệu về các phương pháp của Razborov xuất hiện trong bài tập 85 và 86.

### BÀI TẬP

**1.** $[24]$ Hàm "ngẫu nhiên" trong công thức (6) tương ứng với một dây chuyền Boole có chi phí $4$ và độ sâu $4$. Hãy tìm một công thức có độ sâu $3$ mà có cùng chi phí.

**2.** $[21]$ Hãy chỉ ra cách tính (a) $w \oplus \langle xyz \rangle$ và (b) $w \land \langle xyz \rangle$ bằng các công thức có độ sâu $3$ và chi phí $5$.

**3.** $[M23]$ (B. I. Finikov, 1957.) Nếu hàm Boole $f(x_1, \dots, x_n)$ nhận giá trị đúng tại đúng $k$ điểm, hãy chứng minh rằng $L(f) < 2n + (k - 2)2^{k-1}$. *Gợi ý:* Hãy nghĩ về $k = 3$ và $n = 10^6$.

**4.** $[M26]$ (P. M. Spira, 1971.) Chứng minh rằng độ sâu tối thiểu và độ dài công thức tối thiểu của một hàm Boole thỏa mãn $\lg L(f) < D(f) \le \alpha\lg L(f) + 1$, trong đó $\alpha = 2/\lg(\frac{3}{2}) \approx 3.419$. *Gợi ý:* Mọi cây nhị phân có $r \ge 3$ nút trong đều chứa một cây con có $s$ nút trong, với $\frac{1}{3}r \le s < \frac{2}{3}r$.

**5.** ▶ $[21]$ Hàm ngưỡng Fibonacci $F_n(x_1, \dots, x_n) = \langle x_1^{F_1} x_2^{F_2} \dots x_{n-1}^{F_{n-1}} x_n^{F_{n-2}} \rangle$ đã được phân tích trong bài tập 7.1.1–101, khi $n \ge 3$. Có cách nào hiệu quả để tính giá trị nó không?

**6.** $[20]$ Đúng hay sai: Một hàm Boole $f(x_1, \dots, x_n)$ là chuẩn tắc khi và chỉ khi nó thỏa mãn luật phân phối tổng quát $f(x_1, \dots, x_n) \land y = f(x_1 \land y, \dots, x_n \land y)$.

**7.** $[20]$ Hãy chuyển đổi dây chuyền Boole '$x_5 = x_1 \mathbin{\overline{\lor}} x_4$, $x_6 = \bar{x}_2 \lor x_5$, $x_7 = \bar{x}_1 \land \bar{x}_3$, $x_8 = x_6 \equiv x_7$' thành một dây chuyền tương đương $(\hat{x}_5, \hat{x}_6, \hat{x}_7, \hat{x}_8)$ mà trong đó mọi bước đều là chuẩn tắc.

**8.** ▶ $[20]$ Giải thích tại sao (11) lại là bảng chân trị của biến $x_k$.

**9.** $[20]$ Thuật toán L xác định độ dài của các công thức ngắn nhất cho tất cả các hàm $f$, nhưng không cung cấp thêm thông tin nào khác. Hãy mở rộng thuật toán để nó đồng thời cung cấp các công thức có độ dài tối thiểu thực sự giống như (6).

**10.** ▶ $[20]$ Sửa đổi Thuật toán L để nó tính $D(f)$ thay vì $L(f)$.

**11.** ▶ $[22]$ Sửa đổi Thuật toán L để, thay vì tính các độ dài $L(f)$, nó tính các cận trên $U(f)$ và các dấu chân $\phi(f)$ như được mô tả trong chính văn.

**12.** $[15]$ Dây chuyền Boole nào tương đương với sơ đồ dùng bộ nhớ tối thiểu (13)?

<!-- [Vol. 4A | Book Page 126 | PDF Page 143] -->
<a id="page-126"></a>

**13.** $[16]$ Các bảng chân trị của $f_1$, $f_2$, $f_3$, $f_4$, và $f_5$ trong ví dụ (13) là gì?

**14.** $[22]$ Đâu là cách thuận tiện để tính $5n(n - 1)$ bảng chân trị của (17), khi biết bảng chân trị của $g$? (Sử dụng các phép toán theo bit như trong (15) và (16).)

**15.** $[28]$ Tìm các cách ngắn nhất có thể để tính giá trị các hàm sau đây bằng bộ nhớ tối thiểu: (a) $S_2(x_1, x_2, x_3, x_4)$; (b) $S_1(x_1, x_2, x_3, x_4)$; (c) hàm trong (18).

**16.** $[HM33]$ Chứng minh rằng có ít hơn $2^{118}$ trong số $2^{128}$ hàm Boole $f(x_1, \dots, x_7)$ là có thể tính được trong bộ nhớ tối thiểu.

**17.** ▶ $[25]$ (M. S. Paterson, 1977.) Mặc dù các hàm Boole $f(x_1, \dots, x_n)$ không phải lúc nào cũng tính được trong $n$ thanh ghi, hãy chứng minh rằng $n + 1$ thanh ghi luôn là đủ. Nói cách khác, hãy chỉ ra rằng luôn tồn tại một dãy các phép toán giống như (13) để tính $f(x_1, \dots, x_n)$ nếu ta cho phép $0 \le j(i), k(i) \le n$.

**18.** ▶ $[35]$ Khảo sát các phép tính dùng bộ nhớ tối thiểu tối ưu cho $f(x_1, x_2, x_3, x_4, x_5)$: Có bao nhiêu lớp hàm năm biến có $C_m(f) = r$, với $r = 0, 1, 2, \dots$?

**19.** $[M22]$ Nếu một dây chuyền Boole sử dụng $n$ biến và có độ dài $r < n + 2$, hãy chứng minh rằng nó bắt buộc phải là một phép xây dựng "từ trên xuống" hoặc "từ dưới lên".

**20.** ▶ $[40]$ (R. Schroeppel, 2004.) Một dây chuyền Boole được gọi là *dẫn kênh* (canalizing) nếu nó không sử dụng các toán tử $\oplus$ hoặc $\equiv$. Hãy tìm chi phí, độ dài và độ sâu tối ưu của tất cả các hàm 4 biến dưới ràng buộc này. Phương pháp heuristic dấu chân có còn mang lại các kết quả tối ưu hay không?

**21.** $[46]$ Đối với bao nhiêu hàm bốn biến thì các nhà nghiên cứu tại Harvard đã khám phá ra một mạch đèn điện tử chân không tối ưu vào năm 1951?

**22.** $[21]$ Giải thích dây chuyền cho $S_3$ trong Hình 10, bằng cách lưu ý rằng nó kết hợp dây chuyền cho $S_{2,3}$ trong Hình 9. Hãy tìm một dây chuyền tương tự cho $S_2(x_1, x_2, x_3, x_4, x_5)$.

**23.** ▶ $[23]$ Hình 10 chỉ minh họa $16$ trong số $64$ hàm đối xứng trên năm phần tử. Hãy giải thích cách viết ra các dây chuyền tối ưu cho các hàm còn lại.

**24.** $[47]$ Có phải mọi hàm đối xứng $f$ đều có $C_m(f) = C(f)$ hay không?

**25.** ▶ $[17]$ Giả sử chúng ta muốn có một dây chuyền Boole bao gồm *tất cả* các hàm của $n$ biến: Gọi $f_k(x_1, \dots, x_n)$ là hàm có bảng chân trị là biểu diễn nhị phân của $k$, với $0 \le k < m = 2^{2^n}$. Giá trị của $C(f_0 f_1 \dots f_{m-1})$ là bao nhiêu?

**26.** $[25]$ Đúng hay sai: Nếu $f(x_0, \dots, x_n) = \bigl(x_0 \land g(x_1, \dots, x_n)\bigr) \oplus h(x_1, \dots, x_n)$, trong đó $g$ và $h$ là các hàm Boole không tầm thường có chi phí kết hợp là $C(gh)$, thì $C(f) = 2 + C(gh)$.

**27.** ▶ $[23]$ Một bộ cộng đầy đủ (22) có thể được cài đặt trong năm bước chỉ bằng cách sử dụng bộ nhớ tối thiểu (tức là hoàn toàn bên trong ba thanh ghi một bit) hay không?

**28.** $[26]$ Chứng minh rằng $C(u' v') = C(u'' v'') = 5$ đối với các hàm hai đầu ra được định nghĩa bởi

$$(u' v')_2 = \bigl(x + y - (uv)_2\bigr) \bmod 4, \qquad (u'' v'')_2 = \bigl(-x - y - (uv)_2\bigr) \bmod 4.$$

Sử dụng các hàm này để tính $[(x_1 + \cdots + x_n) \bmod 4 = 0]$ trong ít hơn $2.5n$ bước.

**29.** $[M28]$ Chứng minh rằng mạch tính tổng ngang (27) trong chính văn có độ sâu $O(\log n)$.

**30.** $[M25]$ Giải hệ thức truy hồi nhị phân (28) cho chi phí $s(n)$ của phép cộng ngang.

**31.** $[21]$ Nếu $f(x_1, \dots, x_n)$ là hàm đối xứng, hãy chứng minh rằng $C(f) \le 5n + O(n/\log n)$.

**32.** $[HM16]$ Tại sao nghiệm của (30) lại thỏa mãn $t(n) = 2^n + O(2^{n/2})$?

**33.** $[HM22]$ Đúng hay sai: Nếu $1 \le N \le 2^n$, $N$ minterm đầu tiên của $\{x_1, \dots, x_n\}$ đều có thể được tính giá trị trong $N + O(\sqrt{N}\,)$ bước, khi $n \to \infty$ và $N \to \infty$.

<!-- [Vol. 4A | Book Page 127 | PDF Page 144] -->
<a id="page-127"></a>

**34.** ▶ $[22]$ Một *bộ mã hóa ưu tiên* (priority encoder) có $n = 2^m - 1$ đầu vào $x_1 \dots x_n$ và $m$ đầu ra $y_1 \dots y_m$, trong đó $(y_1 \dots y_m)_2 = k$ khi và chỉ khi $k = \max\{j \mid j = 0 \text{ hoặc } x_j = 1\}$. Hãy thiết kế một bộ mã hóa ưu tiên có chi phí $O(n)$ và độ sâu $O(m)$.

**35.** $[23]$ Nếu $n > 1$, hãy chỉ ra rằng các phép hội $x_1 \land \cdots \land x_{k-1} \land x_{k+1} \land \cdots \land x_n$ với $1 \le k \le n$ đều có thể được tính từ $(x_1, \dots, x_n)$ với tổng chi phí $\le 3n - 6$.

**36.** ▶ $[M28]$ (R. E. Ladner và M. J. Fischer, 1980.) Gọi $y_k$ là "tiền tố" $x_1 \land \cdots \land x_k$ với $1 \le k \le n$. Rõ ràng $C(y_1 \dots y_n) = n - 1$ và $D(y_1 \dots y_n) = \lceil \lg n \rceil$; nhưng ta không thể đồng thời cực tiểu hóa cả chi phí lẫn độ sâu. Hãy tìm một dây chuyền có độ sâu tối ưu $\lceil \lg n \rceil$ mà có chi phí $< 4n$.

**37.** $[M28]$ (Marc Snir, 1986.) Cho $n \ge m \ge 1$, xét thuật toán sau đây:

- **S1.** [Vòng lặp đi lên.] Với $t \leftarrow 1, 2, \dots, \lceil \lg m \rceil$, đặt $x_{\min(m, 2^t k)} \leftarrow x_{2^t(k - 1/2)} \land x_{\min(m, 2^t k)}$ với $k \ge 1$ và $2^t(k - 1/2) < m$.
- **S2.** [Vòng lặp đi xuống.] Với $t \leftarrow \lceil \lg m \rceil - 1, \lceil \lg m \rceil - 2, \dots, 1$, đặt $x_{2^t(k + 1/2)} \leftarrow x_{2^t k} \land x_{2^t(k + 1/2)}$ với $k \ge 1$ và $2^t(k + 1/2) < m$.
- **S3.** [Mở rộng.] Với $k \leftarrow m + 1, m + 2, \dots, n$, đặt $x_k \leftarrow x_{k-1} \land x_k$. $\blacksquare$

- a) Chứng minh rằng thuật toán này giải quyết bài toán tiền tố ở bài tập 36: Nó biến đổi $(x_1, x_2, \dots, x_n)$ thành $(x_1, x_1 \land x_2, \dots, x_1 \land x_2 \land \cdots \land x_n)$.
- b) Gọi $c(m, n)$ và $d(m, n)$ là chi phí và độ sâu của dây chuyền Boole tương ứng. Chứng minh với $m$ cố định rằng, nếu $n$ đủ lớn, $c(m, n) + d(m, n) = 2n - 2$.
- c) Cho $n > 1$, giá trị của $d(n) = \min_{1 \le m \le n} d(m, n)$ là bao nhiêu? Chứng minh rằng $d(n) < 2\lg n$.
- d) Chứng minh rằng có một dây chuyền Boole với chi phí $2n - 2 - d$ và độ sâu $d$ cho bài toán tiền tố bất cứ khi nào $d(n) \le d < n$. (Chi phí này là tối ưu, theo bài tập 81.)

**38.** $[25]$ Trong Mục 5.3.4 chúng ta đã nghiên cứu *mạng sắp xếp* (sorting networks), qua đó $\hat{S}(n)$ mô-đun so sánh có thể sắp xếp $n$ số $(x_1, x_2, \dots, x_n)$ theo thứ tự tăng dần. Nếu các đầu vào $x_j$ là các số $0$ và $1$, mỗi mô-đun so sánh tương đương với hai cổng $(x \land y, x \lor y)$; vì vậy một mạng sắp xếp tương ứng với một loại dây chuyền Boole nhất định, tính giá trị $n$ hàm cụ thể của $(x_1, x_2, \dots, x_n)$.

- a) $n$ hàm $f_1 f_2 \dots f_n$ mà một mạng sắp xếp tính toán là những hàm nào?
- b) Chỉ ra rằng các hàm $\{f_1, f_2, \dots, f_n\}$ đó có thể được tính trong $O(n)$ bước bằng một dây chuyền có độ sâu $O(\log n)$. (Do đó các mạng sắp xếp không tối ưu tiệm cận xét trên phương diện Boole.)

**39.** ▶ $[M21]$ (M. S. Paterson và P. Klein, 1980.) Hãy cài đặt bộ hợp kênh $2^m$ đường $M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1})$ của (31) bằng một dây chuyền hiệu quả giúp xác lập đồng thời các cận trên $C(M_m) \le 2n + O(\sqrt{n}\,)$ và $D(M_m) \le m + O(\log m)$.

**40.** $[25]$ Nếu $n \ge k \ge 1$, gọi $f_{nk}(x_1, \dots, x_n)$ là hàm "$k$ bit 1 liên tiếp",

$$(x_1 \land \cdots \land x_k) \lor (x_2 \land \cdots \land x_{k+1}) \lor \cdots \lor (x_{n+1-k} \land \cdots \land x_n).$$

Chứng minh rằng chi phí $C(f_{nk})$ của hàm này nhỏ hơn $4n - 3k$.

**41.** $[M23]$ (*Bộ cộng tổng có điều kiện — Conditional-sum adders.*) Một cách để thực hiện phép cộng nhị phân (25) với độ sâu $O(\log n)$ dựa trên mẹo hợp kênh của bài tập 4: Nếu $(xx')_2 + (yy')_2 = (zz')_2$, trong đó $|x'| = |y'| = |z'|$, ta có hoặc $(x)_2 + (y)_2 = (z)_2$ và $(x')_2 + (y')_2 = (z')_2$, hoặc $(x)_2 + (y)_2 + 1 = (z)_2$ và $(x')_2 + (y')_2 = (1z')_2$. Để tiết kiệm thời gian, ta có thể tính đồng thời *cả* $(x)_2 + (y)_2$ lẫn $(x)_2 + (y)_2 + 1$ trong lúc đang tính $(x')_2 + (y')_2$. Sau đó, khi đã biết phần ít có nghĩa hơn $(x')_2 + (y')_2$ có sinh ra bit nhớ hay không, ta có thể sử dụng các bộ hợp kênh để chọn ra các bit đúng cho phần có nghĩa nhất.

<!-- [Vol. 4A | Book Page 128 | PDF Page 145] -->
<a id="page-128"></a>

Nếu phương pháp này được sử dụng đệ quy để xây dựng các bộ cộng $2n$ bit từ các bộ cộng $n$ bit, cần bao nhiêu cổng khi $n = 2^m$? Độ sâu tương ứng là bao nhiêu?

**42.** $[25]$ Trong phép cộng nhị phân (25), đặt $u_k = x_k \land y_k$ và $v_k = x_k \oplus y_k$ với $0 \le k < n$.

- a) Chỉ ra rằng $z_k = v_k \oplus c_k$, trong đó các bit nhớ $c_k$ thỏa mãn

$$c_k = u_{k-1} \lor \bigl(v_{k-1} \land (u_{k-2} \lor (v_{k-2} \land (\dots (v_1 \land u_0) \dots)))\bigr).$$

- b) Đặt $U_k^k = 0$, $V_k^k = 1$, và $U_j^{k+1} = u_k \lor (v_k \land U_j^k)$, $V_j^{k+1} = v_k \land V_j^k$, với $k \ge j$. Chứng minh rằng $c_k = U_0^k$, và $U_i^k = U_j^k \lor (V_j^k \land U_i^j)$, $V_i^k = V_j^k \land V_i^j$ với $i \le j \le k$.
- c) Đặt $h(m) = 2^{m(m-1)/2}$. Chỉ ra rằng khi $n = h(m)$, các bit nhớ $c_1, \dots, c_n$ đều có thể được tính giá trị với độ sâu $(m + 1)m/2 \approx \lg n + \sqrt{2\lg n}$ và với tổng chi phí $O(2^m n)$.

**43.** ▶ $[28]$ Một *máy biến đổi hữu hạn trạng thái* (finite-state transducer) là một cỗ máy trừu tượng có một bảng chữ cái đầu vào hữu hạn $A$, một bảng chữ cái đầu ra hữu hạn $B$, và một tập hợp hữu hạn các trạng thái nội $Q$. Một trong những trạng thái đó, $q_0$, được gọi là "trạng thái khởi đầu". Với một xâu cho trước $\alpha = a_1 \dots a_n$, trong đó mỗi $a_j \in A$, máy sẽ tính một xâu $\beta = b_1 \dots b_n$, trong đó mỗi $b_j \in B$, như sau:

- **T1.** [Khởi tạo.] Đặt $j \leftarrow 1$ và $q \leftarrow q_0$.
- **T2.** [Đã xong chưa?] Kết thúc thuật toán nếu $j > n$.
- **T3.** [Xuất $b_j$.] Đặt $b_j \leftarrow c(q, a_j)$.
- **T4.** [Tăng $j$.] Đặt $q \leftarrow d(q, a_j)$, $j \leftarrow j + 1$, và quay lại bước T2. $\blacksquare$

Máy có các lệnh tích hợp sẵn quy định $c(q, a) \in B$ và $d(q, a) \in Q$ cho mọi trạng thái $q \in Q$ và mọi ký tự $a \in A$. Mục đích của bài tập này là chỉ ra rằng, nếu các bảng chữ cái $A$ và $B$ của một máy biến đổi hữu hạn trạng thái bất kỳ được mã hóa dưới dạng nhị phân, thì xâu $\beta$ có thể được tính từ $\alpha$ bằng một dây chuyền Boole có kích thước $O(n)$ và độ sâu $O(\log n)$.

- a) Xét bài toán biến đổi một vectơ nhị phân $a_1 \dots a_n$ thành $b_1 \dots b_n$ bằng cách đặt

$$b_j \leftarrow a_j \oplus \bigl[a_j = a_{j-1} = \cdots = a_{j-k} = 1 \text{ và } a_{j-k-1} = 0,\text{ trong đó } k \ge 1 \text{ là số lẻ}\bigr],$$

giả sử rằng $a_0 = 0$. Ví dụ, $\alpha = 1100100100011111101101010 \mapsto \beta = 1000100100010101001001010$. Chứng minh rằng phép biến đổi này có thể được thực hiện bởi một máy biến đổi hữu hạn trạng thái có $|A| = |B| = |Q| = 2$.
- b) Giả sử một máy biến đổi hữu hạn trạng thái có $|Q| = 2$ đang ở trạng thái $q_j$ sau khi đọc $a_1 \dots a_{j-1}$. Hãy giải thích cách tính dãy $q_1 \dots q_n$ bằng một dây chuyền Boole có chi phí $O(n)$ và độ sâu $O(\log n)$, sử dụng phép xây dựng của Ladner và Fischer ở bài tập 36. (Từ dãy $q_1 \dots q_n$ này có thể dễ dàng tính được $b_1 \dots b_n$, vì $b_j = c(q_j, a_j)$.)
- c) Áp dụng phương pháp ở phần (b) cho bài toán ở phần (a).

**44.** ▶ $[26]$ (R. E. Ladner và M. J. Fischer, 1980.) Chỉ ra rằng bài toán cộng nhị phân (25) có thể được xem như một phép biến đổi hữu hạn trạng thái. Hãy mô tả dây chuyền Boole thu được từ phép xây dựng của bài tập 43 khi $n = 2^m$, và so sánh nó với bộ cộng tổng có điều kiện của bài tập 41.

**45.** $[HM20]$ Tại sao phép chứng minh của Định lý S không lập luận đơn giản rằng số cách chọn $j(i)$ và $k(i)$ sao cho $1 \le j(i), k(i) < i$ là $n^2(n + 1)^2 \dots (n + r - 1)^2$?

**46.** ▶ $[HM21]$ Gọi $\alpha(n) = c(n, \lfloor 2^n/n \rfloor)/2^{2^n}$ là tỷ lệ các hàm Boole $n$ biến $f(x_1, \dots, x_n)$ có $C(f) \le 2^n/n$. Chứng minh rằng $\alpha(n) \to 0$ một cách nhanh chóng khi $n \to \infty$.

**47.** $[M23]$ Mở rộng Định lý S cho các hàm có $n$ đầu vào và $m$ đầu ra.

**48.** $[HM23]$ Tìm số nguyên nhỏ nhất $r = r(n)$ sao cho $(r - 1)!\,2^{2^n} \le 2^{2r+1}(n + r - 1)^{2r}$, (a) một cách chính xác khi $1 \le n \le 16$; (b) một cách tiệm cận khi $n \to \infty$.

<!-- [Vol. 4A | Book Page 129 | PDF Page 146] -->
<a id="page-129"></a>

**49.** $[HM25]$ Chứng minh rằng, khi $n \to \infty$, hầu hết mọi hàm Boole $f(x_1, \dots, x_n)$ đều có độ dài công thức tối thiểu $L(f) > 2^n/\lg n - 2^{n+2}/(\lg n)^2$.

**50.** $[24]$ Các nguyên nhân nguyên tố (prime implicants) và mệnh đề nguyên tố (prime clauses) của hàm số nguyên tố (35) là gì? Hãy biểu diễn hàm đó dưới dạng (a) DNF (b) CNF có độ dài tối thiểu.

**51.** $[20]$ Biểu diễn nào của bộ nhận diện số nguyên tố sẽ thay thế (37), nếu các hàng của bảng chân trị dựa trên $x_5 x_6$ thay vì $x_1 x_2$?

**52.** $[23]$ Những lựa chọn nào của $k$ và $l$ làm cực tiểu hóa cận trên (38) khi $5 \le n \le 16$?

**53.** $[HM22]$ Hãy ước lượng (38) khi $k = \lfloor 2\lg n \rfloor$ và $l = \lceil 2^k/(n - 3\lg n) \rceil$ và $n \to \infty$.

**54.** $[29]$ Tìm một dây chuyền Boole ngắn để tính giá trị cả sáu hàm $f_j(x) = [x_1 x_2 x_3 x_4 \in A_j]$, trong đó $A_1 = \{0010, 0101, 1011\}$, $A_2 = \{0001, 1111\}$, $A_3 = \{0011, 0111, 1101\}$, $A_4 = \{1001, 1111\}$, $A_5 = \{1101\}$, $A_6 = \{0101, 1011\}$. (Sáu hàm này xuất hiện trong bộ nhận diện số nguyên tố (37).) Hãy so sánh dây chuyền của bạn với sơ đồ tính minterm trước trong phương pháp tổng quát của Lupanov.

**55.** $[34]$ Chứng minh rằng chi phí của hàm nhận diện số nguyên tố 6 bit tối đa là $14$.

**56.** ▶ $[16]$ Giải thích tại sao tất cả các hàm có từ $14$ tùy định trở lên trong Bảng 3 đều có chi phí bằng $0$.

**57.** $[19]$ Những "chữ số" bảy đoạn nào sẽ được hiển thị khi $(x_1 x_2 x_3 x_4)_2 > 9$ trong (45)?

**58.** ▶ $[30]$ Một *hộp S* (S-box) $4 \times 4$ bit là một hoán vị của các vectơ 4 bit $\{0000, 0001, \dots, 1111\}$; những hoán vị như vậy được sử dụng làm các thành phần của những hệ mật mã nổi tiếng chẳng hạn như tiêu chuẩn Nga GOST 28147 (1989). Mọi hộp S $4 \times 4$ bit đều tương ứng với một dãy gồm bốn hàm $f_1(x_1, x_2, x_3, x_4)$, $\dots$, $f_4(x_1, x_2, x_3, x_4)$, biến đổi $x_1 x_2 x_3 x_4 \mapsto f_1 f_2 f_3 f_4$.

Hãy tìm tất cả các hộp S $4 \times 4$ bit có $C(f_1) = C(f_2) = C(f_3) = C(f_4) = 7$.

**59.** $[29]$ Một trong các hộp S thỏa mãn điều kiện của bài tập 58 biến $(0, \dots, \text{f}) \mapsto (0, 6, 5, \text{b}, 3, 9, \text{f}, \text{e}, \text{c}, 4, 7, 8, \text{d}, 2, \text{a}, 1)$; nói cách khác, các bảng chân trị của $(f_1, f_2, f_3, f_4)$ lần lượt là $(\text{179a}, \text{63e8}, \text{5b26}, \text{3e29})$. Hãy tìm một dây chuyền Boole tính giá trị bốn hàm "khó tối đa" này trong ít hơn $20$ bước.

**60.** $[23]$ (Frank Ruskey.) Giả sử $z = (x + y) \bmod 3$, trong đó $x = (x_1 x_2)_2$, $y = (y_1 y_2)_2$, $z = (z_1 z_2)_2$, và mỗi giá trị hai bit bắt buộc phải bằng $00$, $01$, hoặc $10$. Hãy tính $z_1$ và $z_2$ từ $x_1$, $x_2$, $y_1$, và $y_2$ trong sáu bước Boole.

**61.** $[34]$ Tiếp tục bài tập 60, hãy tìm một cách tốt để tính $z = (x + y) \bmod 5$, sử dụng các giá trị ba bit $000$, $001$, $010$, $011$, $100$.

**62.** $[HM23]$ Xét một hàm bộ phận Boole ngẫu nhiên gồm $n$ biến có $2^n c$ điểm "quan tâm" (cares) và $2^n d$ điểm "tùy định" (don't-cares), trong đó $c + d = 1$. Chứng minh rằng chi phí của hầu hết mọi hàm bộ phận như vậy đều vượt quá $2^n c/n$.

**63.** $[HM35]$ (L. A. Sholomov, 1969.) Tiếp tục bài tập 62, hãy chứng minh rằng mọi hàm như vậy đều có chi phí $\le 2^n c/n(1 + O(n^{-1}\log n))$. *Gợi ý:* Tồn tại một tập hợp gồm $2^m(1 + k)$ vectơ $x_1 \dots x_k$ giao với mọi khối lập phương con $(k - m)$ chiều của khối lập phương $k$ chiều.

**64.** $[25]$ (*Tổng mười lăm kỳ diệu — Magic Fifteen.*) Hai người chơi luân phiên chọn các chữ số từ $1$ đến $9$, không chữ số nào được dùng hai lần; người chiến thắng, nếu có, là người đầu tiên có được ba chữ số có tổng bằng $15$. Đâu là một chiến lược tốt để chơi trò chơi này?

**65.** ▶ $[35]$ Sửa đổi chiến lược chơi tic-tac-toe của (47)–(56) để nó luôn chơi chính xác.

**66.** $[20]$ Hãy phê bình các nước đi được chọn trong bài tập 65. Chúng có luôn tối ưu hay không?

<!-- [Vol. 4A | Book Page 130 | PDF Page 147] -->
<a id="page-130"></a>

**67.** ▶ $[40]$ Thay vì chỉ đơn giản tìm một nước đi đúng cho mỗi thế cờ trong trò tic-tac-toe, ta có thể muốn tìm tất cả các nước đi như vậy. Nói cách khác, với $x_1 \dots x_9 o_1 \dots o_9$ cho trước, ta có thể thử tính chín đầu ra $g_1 \dots g_9$, trong đó $g_j = 1$ khi và chỉ khi nước đi vào ô $j$ là hợp lệ và làm cực tiểu hóa kết cục trường hợp xấu nhất của $\mathsf{X}$. Ví dụ, các dấu chấm than chỉ ra tất cả các nước đi đúng cho $\mathsf{X}$ trong các thế cờ điển hình sau đây:

![Các thế cờ tic-tac-toe điển hình với mọi nước đi tối ưu được đánh dấu](../../assets/vol4a/fig_7_1_2_ex67.png)

Một cỗ máy chọn ngẫu nhiên trong số những khả năng này sẽ thú vị hơn khi đấu cùng so với một cỗ máy chỉ có duy nhất một chiến lược cố định.

Một cách hấp dẫn để giải bài toán tìm-tất-cả-các-nước-đi-tốt là sử dụng sự kiện tic-tac-toe có tám phép đối xứng. Hãy hình dung một vi mạch (chip) có $18$ đầu vào $x_1 \dots x_9 o_1 \dots o_9$ và ba đầu ra $(c, s, m)$, đại diện cho "góc" (corner), "cạnh" (side), và "giữa" (middle), với tính chất là các hàm $g_j$ mong muốn có thể được tính bằng cách ghép nối tám vi mạch như vậy lại với nhau một cách thích hợp:

$$\begin{aligned}
g_1 &= c(x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 o_1 o_2 o_3 o_4 o_5 o_6 o_7 o_8 o_9) \\
&\qquad\qquad \lor c(x_1 x_4 x_7 x_2 x_5 x_8 x_3 x_6 x_9 o_1 o_4 o_7 o_2 o_5 o_8 o_3 o_6 o_9), \\
g_2 &= s(x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 o_1 o_2 o_3 o_4 o_5 o_6 o_7 o_8 o_9) \\
&\qquad\qquad \lor s(x_3 x_2 x_1 x_6 x_5 x_4 x_9 x_8 x_7 o_3 o_2 o_1 o_6 o_5 o_4 o_9 o_8 o_7), \\
g_3 &= c(x_3 x_2 x_1 x_6 x_5 x_4 x_9 x_8 x_7 o_3 o_2 o_1 o_6 o_5 o_4 o_9 o_8 o_7) \\
&\qquad\qquad \lor c(x_3 x_6 x_9 x_2 x_5 x_8 x_1 x_4 x_7 o_3 o_6 o_9 o_2 o_5 o_8 o_1 o_4 o_7), \\
g_4 &= s(x_1 x_4 x_7 x_2 x_5 x_8 x_3 x_6 x_9 o_1 o_4 o_7 o_2 o_5 o_8 o_3 o_6 o_9) \\
&\qquad\qquad \lor s(x_7 x_4 x_1 x_8 x_5 x_2 x_9 x_6 x_3 o_7 o_4 o_1 o_8 o_5 o_2 o_9 o_6 o_3), \qquad \dots \\
g_9 &= c(x_9 x_8 x_7 x_6 x_5 x_4 x_3 x_2 x_1 o_9 o_8 o_7 o_6 o_5 o_4 o_3 o_2 o_1) \\
&\qquad\qquad \lor c(x_9 x_6 x_3 x_8 x_5 x_2 x_7 x_4 x_1 o_9 o_6 o_3 o_8 o_5 o_2 o_7 o_4 o_1),
\end{aligned}$$

và $g_5$ là phép $\text{OR}$ của các đầu ra $m$ từ cả tám vi mạch.

Hãy thiết kế mạch logic cho một vi mạch như vậy, sử dụng ít hơn $2000$ cổng.

**68.** $[M25]$ Xét hàm $\pi$ $n$ bit $\pi_n(x_1 \dots x_n)$, có giá trị là bit thứ $(x_1 \dots x_n)_2$ tính về bên phải kể từ bit có nghĩa nhất trong biểu diễn nhị phân của số $\pi$. Liệu phương pháp ở bài tập 4.3.1–39, vốn mô tả một cách hiệu quả để tính các bit tùy ý của $\pi$, có chứng minh được rằng $C(\pi_n) < 2^n/n$ với $n$ đủ lớn hay không?

**69.** $[M24]$ Giả sử biểu diễn đa tuyến tính (multilinear representation) của $f$ là

$$\alpha_{000} \oplus \alpha_{001} x_m \oplus \alpha_{010} x_j \oplus \alpha_{011} x_j x_m \oplus \alpha_{100} x_i \oplus \alpha_{101} x_i x_m \oplus \alpha_{110} x_i x_j \oplus \alpha_{111} x_i x_j x_m,$$

trong đó mỗi hệ số $\alpha_l$ là một hàm của các biến $\{x_1, \dots, x_n\} \setminus \{x_i, x_j, x_m\}$.

- a) Chứng minh rằng các cặp (58) là "tốt" khi và chỉ khi các hệ số thỏa mãn

$$\alpha_{010}\alpha_{101} = \alpha_{011}\alpha_{100}, \qquad \alpha_{101}\alpha_{110} = \alpha_{100}\alpha_{111}, \qquad \text{và} \qquad \alpha_{110}\alpha_{011} = \alpha_{111}\alpha_{010}.$$

- b) Với những giá trị $(i, j, m)$ nào thì các cặp đó là xấu, khi $f = (\det X) \bmod 2$? (Xem (60).)

**70.** ▶ $[M27]$ Cho $X$ là ma trận Boole $3 \times 3$ trong (60). Hãy tìm các dây chuyền hiệu quả cho các hàm Boole (a) $(\det X) \bmod 2$; (b) $[\text{per } X > 0]$; (c) $[\det X > 0]$.

**71.** ▶ $[M26]$ Giả sử $f(x)$ bằng $0$ với xác suất $p$ tại mỗi điểm $x = x_1 \dots x_n$, độc lập với giá trị của nó tại các điểm khác.

- a) Xác suất để các cặp (58) là tốt bằng bao nhiêu?
- b) Xác suất để tồn tại các cặp xấu (58) bằng bao nhiêu?
- c) Xác suất để tìm thấy các cặp xấu (58) trong tối đa $t$ lần thử ngẫu nhiên bằng bao nhiêu?
- d) Thời gian kỳ vọng để kiểm tra trường hợp $(i, j, m)$ là bao nhiêu, tính như một hàm của $p$, $t$, và $n$?

<!-- [Vol. 4A | Book Page 131 | PDF Page 148] -->
<a id="page-131"></a>

**72.** $[M24]$ Mở rộng bài tập trước cho trường hợp các hàm bộ phận, trong đó $f(x) = 0$ với xác suất $p$, $f(x) = 1$ với xác suất $q$, và $f(x) = *$ với xác suất $r$.

**73.** ▶ $[20]$ Nếu các cặp xấu (58) tồn tại với mọi $(i, j, m)$ có $m \ne i \ne j \ne m$, hãy chỉ ra rằng tính không phân rã được của $f$ có thể được suy ra chỉ sau khi kiểm tra $\binom{n}{2}$ bộ ba $(i, j, m)$ được chọn khéo léo.

**74.** $[25]$ Mở rộng ý tưởng trong bài tập trước, đề xuất một chiến lược để chọn các bộ ba $(i, j, m)$ liên tiếp khi sử dụng phương pháp của Shen, McKellar, và Weiner.

**75.** $[20]$ Điều gì sẽ xảy ra khi thủ tục phân rã trong chính văn được áp dụng cho hàm "tất cả bằng nhau" $S_{0,n}(x_1, \dots, x_n)$?

**76.** ▶ $[M25]$ (D. Uhlig, 1974.) Mục đích của bài tập này là chứng minh sự kiện đáng kinh ngạc rằng, đối với một số hàm $f$ nhất định, dây chuyền tốt nhất để tính giá trị hàm Boole

$$F(u_1, \dots, u_n, v_1, \dots, v_n) = f(u_1, \dots, u_n) \lor f(v_1, \dots, v_n)$$

tốn chi phí *nhỏ hơn* $2C(f)$; do đó phân rã hàm *không phải* lúc nào cũng là một ý tưởng hay.

Ta đặt $n = m + 2^m$ và viết $f(i_1, \dots, i_m, x_0, \dots, x_{2^m-1}) = f_i(x)$, trong đó $i$ được coi là số $(i_1 \dots i_m)_2$. Khi đó $(u_1, \dots, u_n) = (i_1, \dots, i_m, x_0, \dots, x_{2^m-1})$, $(v_1, \dots, v_n) = (j_1, \dots, j_m, y_0, \dots, y_{2^m-1})$, và $F(u, v) = f_i(x) \lor f_j(y)$.

- a) Chứng minh rằng một dây chuyền có chi phí $O(n/\log n)^2$ là đủ để tính giá trị $2^m + 1$ hàm

$$z_l = x \oplus \bigl(([l \le i] \oplus [i \le j]) \land (x \oplus y)\bigr), \qquad 0 \le l \le 2^m,$$

từ các vectơ cho trước $i$, $j$, $x$, và $y$; mỗi $z_l$ là một vectơ có độ dài $2^m$.
- b) Đặt $g_i(x) = f_i(x) \oplus f_{i-1}(x)$ với $0 \le i \le 2^m$, trong đó $f_{-1}(x) = f_{2^m}(x) = 0$. Hãy ước lượng chi phí tính $2^m + 1$ giá trị $c_l = g_l(z_l)$, khi biết các vectơ $z_l$, với $0 \le l \le 2^m$.
- c) Đặt $c_l' = c_l \land ([i \le j] \equiv [l \le i])$ và $c_l'' = c_l \land ([i \le j] \equiv [j > l])$. Chứng minh rằng

$$f_i(x) = c_0' \oplus c_1' \oplus \cdots \oplus c_{2^m}', \qquad f_j(y) = c_0'' \oplus c_1'' \oplus \cdots \oplus c_{2^m}''.$$

- d) Kết luận rằng $C(F) \le 2^n/n + O(2^n(\log n)/n^2)$. (Khi $n$ đủ lớn, chi phí này chắc chắn nhỏ hơn $2^{n+1}/n$, nhưng tồn tại các hàm $f$ có $C(f) > 2^n/n$.)
- e) Để cho rõ ràng, hãy viết tường minh dây chuyền cho $F$ khi $m = 1$ và $f(i, x_0, x_1) = (i \land x_0) \lor x_1$.

**77.** ▶ $[35]$ (N. P. Red'kin, 1970.) Giả sử một dây chuyền Boole chỉ sử dụng các phép toán $\text{AND}$, $\text{OR}$, hoặc $\text{NOT}$; như vậy, mỗi bước hoặc là $x_i = x_{j(i)} \land x_{k(i)}$ hoặc là $x_i = x_{j(i)} \lor x_{k(i)}$ hoặc là $x_i = \bar{x}_{j(i)}$. Chứng minh rằng nếu một dây chuyền như vậy tính hàm "tính chẵn lẻ là lẻ" (odd parity) $f_n(x_1, \dots, x_n) = x_1 \oplus \cdots \oplus x_n$ hoặc hàm "tính chẵn lẻ là chẵn" (even parity) $f_n(x_1, \dots, x_n) = 1 \oplus x_1 \oplus \cdots \oplus x_n$, với $n \ge 2$, thì độ dài của dây chuyền ít nhất là $4(n - 1)$.

**78.** $[26]$ (W. J. Paul, 1977.) Giả sử $f(x_1, \dots, x_m, y_0, \dots, y_{2^m-1})$ là một hàm Boole bất kỳ bằng $y_k$ bất cứ khi nào $(x_1 \dots x_m)_2 = k \in S$, với một tập hợp cho trước $S \subseteq \{0, 1, \dots, 2^m - 1\}$; ta không quan tâm đến giá trị của $f$ tại các điểm khác. Chứng minh rằng $C(f) \ge 2\|S\| - 2$ bất cứ khi nào $S$ khác rỗng. (Cụ thể, khi $S = \{0, 1, \dots, 2^m - 1\}$, dây chuyền hợp kênh của bài tập 39 là tối ưu tiệm cận.)

**79.** $[32]$ (C. P. Schnorr, 1976.) Ta nói hai biến $u$ và $v$ là "bạn đời" (mates) trong một dây chuyền Boole nếu có đúng một đường đi đơn giữa chúng trong sơ đồ cây nhị phân tương ứng. Hai biến chỉ có thể là bạn đời nếu mỗi biến chỉ được sử dụng duy nhất một lần trong dây chuyền; nhưng điều kiện cần này chưa phải là điều kiện đủ. Ví dụ, hai biến $2$ và $4$ là bạn đời trong dây chuyền cho $S_{1,2,3}$ ở Hình 9, nhưng chúng không phải là bạn đời trong dây chuyền cho $S_2$.

- a) Chứng minh rằng một dây chuyền Boole trên $n$ biến không có cặp bạn đời nào thì có chi phí $\ge 2n - 2$.
- b) Chứng minh rằng $C(f) = 2n - 3$ khi $f$ là hàm tất cả bằng nhau $S_{0,n}(x_1, \dots, x_n)$.

<!-- [Vol. 4A | Book Page 132 | PDF Page 149] -->
<a id="page-132"></a>

**80.** ▶ $[M27]$ (L. J. Stockmeyer, 1977.) Một ký hiệu khác cho các hàm đối xứng đôi khi rất thuận tiện: Nếu $\alpha = a_0 a_1 \dots a_n$ là một xâu nhị phân bất kỳ, đặt $S_\alpha(x) = a_{\nu x}$. Ví dụ, $\langle x_1 x_2 x_3 \rangle = S_{0011}$ và $x_1 \oplus x_2 \oplus x_3 = S_{0101}$ theo ký hiệu này. Chú ý rằng $S_\alpha(0, x_2, \dots, x_n) = S_{\alpha'}(x_2, \dots, x_n)$ và $S_\alpha(1, x_2, \dots, x_n) = S_{'\!\alpha}(x_2, \dots, x_n)$, trong đó $\alpha'$ và $'\!\alpha$ lần lượt biểu thị $\alpha$ sau khi xóa bỏ phần tử cuối cùng hoặc phần tử đầu tiên. Đồng thời,

$$S_\alpha\bigl(f(x_3, \dots, x_n), \bar{f}(x_3, \dots, x_n), x_3, \dots, x_n\bigr) = S_{'\!\alpha'}(x_3, \dots, x_n)$$

khi $f$ là một hàm Boole bất kỳ gồm $n - 2$ biến.

- a) Một hàm chẵn lẻ có $a_0 \ne a_1 \ne a_2 \ne \cdots \ne a_n$. Giả sử $n \ge 2$. Chứng minh rằng nếu $S_\alpha$ không phải là hàm chẵn lẻ và $S_{'\!\alpha'}$ không phải là hằng số, thì

$$C(S_\alpha) \ge \max\bigl(C(S_{\alpha'}) + 2,\, C(S_{'\!\alpha}) + 2,\, \min\bigl(C(S_{\alpha'}) + 3,\, C(S_{'\!\alpha}) + 3,\, C(S_{'\!\alpha'}) + 5\bigr)\bigr).$$

- b) Những cận dưới nào cho $C(S_k)$ và $C(S_{\ge k})$ được suy ra từ kết quả này, khi $0 \le k \le n$?

**81.** $[23]$ (M. Snir, 1986.) Chứng minh rằng mọi dây chuyền có chi phí $c$ và độ sâu $d$ cho bài toán tiền tố ở bài tập 36 đều thỏa mãn $c + d \ge 2n - 2$.

**82.** ▶ $[M23]$ Hãy giải thích các câu logic (62)–(70). Những câu nào trong số đó là đúng?

**83.** $[21]$ Nếu có một dây chuyền Boole cho $f(x_1, \dots, x_n)$ chứa $p$ phép toán dẫn kênh, hãy chỉ ra rằng $C(f) < (p + 1)(n + p/2)$.

**84.** $[M20]$ Một *dây chuyền Boole đơn điệu* (monotone Boolean chain) là một dây chuyền Boole mà trong đó mọi toán tử $\circ_i$ đều đơn điệu. Độ dài của một dây chuyền đơn điệu ngắn nhất cho $f$ được ký hiệu là $C^+(f)$. Nếu có một dây chuyền Boole đơn điệu cho $f(x_1, \dots, x_n)$ chứa $p$ lần xuất hiện của $\land$ và $q$ lần xuất hiện của $\lor$, hãy chỉ ra rằng $C^+(f) < \min\bigl((p + 1)(n + p/2), (q + 1)(n + q/2)\bigr)$.

**85.** ▶ $[M28]$ Gọi $M_n$ là tập hợp tất cả các hàm đơn điệu gồm $n$ biến. Nếu $L$ là một họ các hàm nằm trong $M_n$, đặt

$$x \sqcup y = \bigwedge \{z \in L \mid z \supseteq x \lor y\} \qquad \text{và} \qquad x \sqcap y = \bigvee \{z \in L \mid z \subseteq x \land y\}.$$

Ta gọi $L$ là "hợp thức" (legitimate) nếu nó bao gồm các hàm hằng $0$ và $1$ cũng như các hàm chiếu $x_j$ với $1 \le j \le n$, đồng thời nếu $x \sqcup y \in L$, $x \sqcap y \in L$ bất cứ khi nào $x, y \in L$.

- a) Khi $n = 3$ ta có thể viết $M_3 = \{\mathtt{00}, \mathtt{01}, \mathtt{03}, \mathtt{05}, \mathtt{11}, \mathtt{07}, \mathtt{13}, \mathtt{15}, \mathtt{0f}, \mathtt{33}, \mathtt{55}, \mathtt{17}, \mathtt{1f}, \mathtt{37}, \mathtt{57}, \mathtt{3f}, \mathtt{5f}, \mathtt{77}, \mathtt{7f}, \mathtt{ff}\}$, biểu diễn mỗi hàm bằng bảng chân trị thập lục phân của nó. Có $2^{15}$ họ $L$ sao cho $\{\mathtt{00}, \mathtt{0f}, \mathtt{33}, \mathtt{55}, \mathtt{ff}\} \subseteq L \subseteq M_3$; có bao nhiêu họ trong số đó là hợp thức?
- b) Nếu $A$ là một tập con của $\{1, \dots, n\}$, đặt $\lceil A \rceil = \bigvee_{a \in A} x_a$; đồng thời đặt $\lceil \infty \rceil = 1$. Giả sử $\mathcal{A}$ là một họ các tập con của $\{1, \dots, n\}$ chứa mọi tập có kích thước $\le 1$ và đóng kín đối với phép giao; nói cách khác, $A \cap B \in \mathcal{A}$ bất cứ khi nào $A \in \mathcal{A}$ và $B \in \mathcal{A}$. Chứng minh rằng họ $L = \{\lceil A \rceil \mid A \in \mathcal{A} \cup \infty\}$ là hợp thức.
- c) Giả sử $(x_{n+1}, \dots, x_{n+r})$ là một dây chuyền Boole đơn điệu (1). Giả sử $(\hat{x}_{n+1}, \dots, \hat{x}_{n+r})$ thu được từ cùng dây chuyền Boole đó, nhưng với mọi toán tử $\land$ được đổi thành $\sqcap$ và mọi toán tử $\lor$ được đổi thành $\sqcup$, đối với một họ hợp thức $L$ nào đó. Chứng minh rằng, với $n + 1 \le l \le n + r$, ta phải có

$$\begin{aligned}
\hat{x}_l &\subseteq x_l \lor \bigvee_{i=n+1}^l \bigl\{\hat{x}_i \oplus (\hat{x}_{j(i)} \lor \hat{x}_{k(i)}) \;\big|\; \circ_i = \lor\bigr\}; \\
x_l &\subseteq \hat{x}_l \lor \bigvee_{i=n+1}^l \bigl\{\hat{x}_i \oplus (\hat{x}_{j(i)} \land \hat{x}_{k(i)}) \;\big|\; \circ_i = \land\bigr\}.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 133 | PDF Page 150] -->
<a id="page-133"></a>

**86.** $[HM37]$ Một đồ thị $G$ trên tập đỉnh $\{1, \dots, n\}$ có thể được xác định bởi $N = \binom{n}{2}$ biến Boole $x_{uv}$ với $1 \le u < v \le n$, trong đó $x_{uv} = [u \mathrel{\text{---}} v \text{ trong } G]$. Gọi $f$ là hàm $f(x) = [G \text{ chứa một hình tam giác}]$; ví dụ, khi $n = 4$, $f(x_{12}, x_{13}, x_{14}, x_{23}, x_{24}, x_{34}) = (x_{12} \land x_{13} \land x_{23}) \lor (x_{12} \land x_{14} \land x_{24}) \lor (x_{13} \land x_{14} \land x_{34}) \lor (x_{23} \land x_{24} \land x_{34})$. Mục đích của bài tập này là chứng minh rằng độ phức tạp đơn điệu $C^+(f)$ là $\Omega(n/\log n)^3$.

- a) Nếu $u_j \mathrel{\text{---}} v_j$ với $1 \le j \le r$ trong một đồ thị $G$, gọi $S = \{\{u_1, v_1\}, \dots, \{u_r, v_r\}\}$ là một *họ-$r$* ($r$-family), và gọi $\Delta(S) = \bigcup_{1 \le i < j \le r} (\{u_i, v_i\} \cap \{u_j, v_j\})$ là các phần tử trong các giao từng đôi của nó. Ta nói $G$ là *$r$-đóng* ($r$-closed) nếu ta có $u \mathrel{\text{---}} v$ bất cứ khi nào $\Delta(S) \subseteq \{u, v\}$ với một họ-$r$ $S$ nào đó. Nó được gọi là *$r$-đóng mạnh* (strongly $r$-closed) nếu, ngoài ra, ta có $|\Delta(S)| \ge 2$ với mọi họ-$r$ $S$. Chứng minh rằng một đồ thị $r$-đóng mạnh thì cũng là $(r + 1)$-đóng mạnh.
- b) Chứng minh rằng đồ thị hai phía đầy đủ $K_{m,n}$ là $r$-đóng mạnh khi $r > \max(m, n)$.
- c) Chứng minh rằng một đồ thị $r$-đóng mạnh có tối đa $(r - 1)^2$ cạnh.
- d) Gọi $L$ là họ các hàm $\{1\} \cup \{\lceil G \rceil \mid G \text{ là một đồ thị } r\text{-đóng mạnh trên } \{1, \dots, n\}\}$. (Xem bài tập 85(b); ta coi $G$ như một tập hợp các cạnh. Ví dụ, khi các cạnh là $1 \mathrel{\text{---}} 3$, $1 \mathrel{\text{---}} 4$, $2 \mathrel{\text{---}} 3$, $2 \mathrel{\text{---}} 4$, ta có $\lceil G \rceil = x_{13} \lor x_{14} \lor x_{23} \lor x_{24}$.) Họ $L$ có hợp thức không?
- e) Giả sử $x_{N+1}, \dots, x_{N+p+q} = f$ là một dây chuyền Boole đơn điệu có $p$ bước-$\land$ và $q$ bước-$\lor$, đồng thời xét dây chuyền sửa đổi $\hat{x}_{N+1}, \dots, \hat{x}_{N+p+q} = \hat{f}$ dựa trên họ $L$ ở phần (d). Nếu $\hat{f} \ne 1$, hãy chỉ ra rằng $2(r - 1)^3 p + (r - 1)^2(n - 2) \ge \binom{n}{3}$. *Gợi ý:* Sử dụng công thức thứ hai trong bài tập 85(c).
- f) Hơn nữa, nếu $\hat{f} = 1$ ta phải có $r^2 q \ge 2^{r-1}$.
- g) Do đó $p = \Omega(n/\log n)^3$. *Gợi ý:* Đặt $r \approx 6\lg n$ và áp dụng bài tập 84.

**87.** $[M20]$ Chỉ ra rằng khi cho phép các phép toán không đơn điệu, hàm tam giác của bài tập 86 có chi phí $C(f) = O(n^{\lg 7}(\log n)^2) = O(n^{2.81})$. *Gợi ý:* Một đồ thị có một hình tam giác khi và chỉ khi lũy thừa bậc ba của ma trận kề của nó có đường chéo khác không.

**88.** $[40]$ Một *dây chuyền trung vị* (median chain) tương tự như một dây chuyền Boole, nhưng nó sử dụng các bước lấy trung vị của ba phần tử $x_i = \langle x_{j(i)} x_{k(i)} x_{l(i)} \rangle$ với $n + 1 \le i \le n + r$, thay vì các phép toán hai ngôi trong (1).

Hãy nghiên cứu độ dài, độ sâu và chi phí tối ưu của các dây chuyền trung vị cho tất cả các hàm Boole đơn điệu tự đối ngẫu gồm $7$ biến. Đâu là dây chuyền ngắn nhất cho $\langle x_1 x_2 x_3 x_4 x_5 x_6 x_7 \rangle$?

> $\text{Phu nhân Caroline}$ $\qquad$ *Xì! Đó chỉ là một mẹo vặt tầm thường!*
> $\text{Ngài Simon}$ $\qquad$ *Một mẹo vặt, thưa Phu nhân Caroline, mà*
> $\qquad$ *những người am hiểu đã bảo chứng là hoàn toàn vững chắc.*
> — GEORGE COLMAN, *John Bull*, Hồi 3, Cảnh 1 (1803)
