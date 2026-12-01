<!-- [Vol. 3 | Book Page 219 | PDF Page 230] -->

## \*5.3.4. Mạng sắp xếp

Trong mục này, chúng ta sẽ nghiên cứu một kiểu sắp xếp có ràng buộc, đặc biệt thú vị bởi các ứng dụng và lý thuyết nền tảng phong phú của nó. Ràng buộc mới ở đây là đòi hỏi một dãy các phép so sánh *không phụ thuộc dữ liệu* (oblivious), theo nghĩa là bất cứ khi nào ta so sánh $K_i$ với $K_j$, các phép so sánh tiếp theo đối với trường hợp $K_i < K_j$ hoàn toàn giống hệt như đối với trường hợp $K_i > K_j$, chỉ khác là $i$ và $j$ được đổi chỗ cho nhau.

Hình 43(a) cho thấy một cây so sánh thỏa mãn điều kiện đồng nhất này. Lưu ý rằng mọi mức đều có cùng số lượng phép so sánh, do đó có $2^m$ kết quả sau khi $m$ phép so sánh đã được thực hiện. Nhưng $n!$ không phải là một lũy thừa của $2$; vì vậy một số phép so sánh bắt buộc phải dư thừa, theo nghĩa là

<!-- [Vol. 3 | Book Page 220 | PDF Page 231] -->

![Hình 43. (a) Một cây so sánh không phụ thuộc dữ liệu. (b) Mạng tương ứng.](../../assets/vol3/fig_43_oblivious_tree_and_network.png)

**Hình 43.** (a) Một cây so sánh không phụ thuộc dữ liệu. (b) Mạng tương ứng.

<!-- [Vol. 3 | Book Page 221 | PDF Page 232] -->

một trong các cây con của chúng không bao giờ có thể phát sinh trên thực tế. Nói cách khác, một số nhánh của cây phải thực hiện nhiều phép so sánh hơn mức cần thiết, nhằm đảm bảo rằng tất cả các nhánh tương ứng của cây đều sẽ sắp xếp đúng đắn.

Vì mỗi đường đi từ đỉnh xuống đáy của một cây như vậy xác định toàn bộ cây, nên một sơ đồ sắp xếp như thế được biểu diễn dễ dàng nhất dưới dạng một *mạng* (network); xem Hình 43(b). Các hộp trong một mạng như vậy biểu diễn các "mô-đun so sánh" (comparator modules) có hai đầu vào (được biểu diễn bằng các đường đi vào mô-đun từ phía trên) và hai đầu ra (được biểu diễn bằng các đường đi xuống phía dưới); đầu ra bên trái là giá trị nhỏ hơn trong hai đầu vào, và đầu ra bên phải là giá trị lớn hơn. Ở đáy của mạng, $K'_1$ là phần tử nhỏ nhất của $\{K_1, K_2, K_3, K_4\}$, $K'_2$ là phần tử nhỏ thứ hai, v.v. Không khó để chứng minh rằng bất kỳ mạng sắp xếp nào cũng tương ứng với một cây so sánh không phụ thuộc dữ liệu theo nghĩa ở trên, và bất kỳ cây không phụ thuộc dữ liệu nào cũng tương ứng với một mạng gồm các mô-đun so sánh.

Nhân tiện, chúng ta có thể lưu ý rằng các mô-đun so sánh khá dễ chế tạo dưới góc độ kỹ thuật. Chẳng hạn, giả sử các đường truyền chứa các số nhị phân, trong đó mỗi đơn vị thời gian có một bit đi vào mỗi mô-đun, bit có trọng số lớn nhất đi vào trước. Mỗi mô-đun so sánh có ba trạng thái, và hoạt động như sau:
$$\begin{array}{cccc}
\multicolumn{2}{c}{\text{Thời điểm } t} & \multicolumn{2}{c}{\text{Thời điểm } (t + 1)} \\
\text{Trạng thái} & \text{Đầu vào} & \text{Trạng thái} & \text{Đầu ra} \\
0 & 0\;0 & 0 & 0\;0 \\
0 & 0\;1 & 1 & 0\;1 \\
0 & 1\;0 & 2 & 0\;1 \\
0 & 1\;1 & 0 & 1\;1 \\
1 & x\;y & 1 & x\;y \\
2 & x\;y & 2 & y\;x
\end{array}$$
Ban đầu tất cả các mô-đun đều ở trạng thái $0$ và xuất ra $0\;0$. Một mô-đun sẽ chuyển sang trạng thái $1$ hoặc trạng thái $2$ ngay khi hai đầu vào của nó khác nhau. Các số bắt đầu được truyền vào ở đỉnh của Hình 43(b) tại thời điểm $t$ sẽ bắt đầu được xuất ra ở đáy, theo thứ tự đã sắp xếp, tại thời điểm $t + 3$, nếu một phần tử trễ thích hợp được gắn vào các đường $K'_1$ và $K'_4$.

![Hình 44. Một cách khác để biểu diễn mạng của Hình 43, khi nó sắp xếp dãy bốn số ⟨4, 1, 3, 2⟩.](../../assets/vol3/fig_44_sorting_network_4_1_3_2.png)

**Hình 44.** Một cách khác để biểu diễn mạng của Hình 43, khi nó sắp xếp dãy bốn số $\langle 4, 1, 3, 2\rangle$.

Để phát triển lý thuyết về mạng sắp xếp, sẽ rất thuận tiện nếu biểu diễn chúng theo một cách hơi khác một chút, như được minh họa trong Hình 44. Ở đây các số đi vào từ *bên trái*, và các mô-đun so sánh được biểu diễn bằng các đoạn nối thẳng đứng giữa hai đường ngang; mỗi bộ so sánh sẽ thực hiện hoán đổi hai đầu vào của nó, nếu cần thiết, sao cho số lớn hơn chìm xuống đường *phía dưới* sau khi đi qua bộ so sánh. Ở phía bên phải của sơ đồ, tất cả các số đều nằm theo đúng thứ tự từ trên xuống dưới.

<!-- [Vol. 3 | Book Page 222 | PDF Page 233] -->

Các nghiên cứu trước đây của chúng ta về sắp xếp tối ưu đã tập trung vào việc cực tiểu hóa số lượng phép so sánh, mà ít hoặc không quan tâm đến việc di chuyển dữ liệu bên dưới hay độ phức tạp của cấu trúc quyết định có thể cần đến. Về phương diện này, các mạng sắp xếp có những ưu điểm hiển nhiên, bởi vì dữ liệu có thể được duy trì trong $n$ vị trí nhớ và cấu trúc quyết định là "thẳng một mạch" (straight line) — không cần phải ghi nhớ kết quả của các phép so sánh trước đó, vì kế hoạch đã được cố định bất biến từ trước. Một ưu điểm quan trọng khác của mạng sắp xếp là chúng ta thường có thể gối đầu một số thao tác, thực hiện chúng đồng thời (trên một máy tính phù hợp). Ví dụ, năm bước trong Hình 43 và 44 có thể được gộp lại thành ba bước khi cho phép thực hiện đồng thời các phép so sánh không giao nhau, bởi vì hai bước đầu tiên và hai bước tiếp theo có thể được kết hợp lại. Chúng ta sẽ khai thác tính chất này của mạng sắp xếp ở phần sau của mục này. Như vậy, các mạng sắp xếp có thể rất hữu ích, mặc dù hoàn toàn không hiển nhiên rằng có thể xây dựng được các mạng sắp xếp $n$ phần tử hiệu quả cho $n$ lớn; ta có thể thấy rằng cần phải có thêm nhiều phép so sánh bổ sung để giữ cho cấu trúc quyết định không phụ thuộc dữ liệu.

![Hình 45. Tạo các bộ sắp xếp (n + 1) phần tử từ các bộ sắp xếp n phần tử: (a) chèn, (b) lựa chọn.](../../assets/vol3/fig_45_insertion_and_selection_sorters.png)

**Hình 45.** Tạo các bộ sắp xếp $(n + 1)$ phần tử từ các bộ sắp xếp $n$ phần tử: (a) chèn, (b) lựa chọn.

Có hai cách đơn giản để xây dựng một mạng sắp xếp cho $n + 1$ phần tử khi đã cho trước một mạng $n$ phần tử, bằng cách sử dụng nguyên lý *chèn* (insertion) hoặc nguyên lý *lựa chọn* (selection). Hình 45(a) cho thấy cách phần tử thứ $(n + 1)$ có thể được chèn vào đúng vị trí của nó sau khi $n$ phần tử đầu tiên đã được sắp xếp; và phần (b) của hình cho thấy cách phần tử lớn nhất có thể được chọn ra trước khi ta tiến hành sắp xếp các phần tử còn lại. Áp dụng lặp đi lặp lại Hình 45(a) sẽ mang lại phiên bản mạng tương tự với sắp xếp chèn trực tiếp (Thuật toán 5.2.1S), và áp dụng lặp đi lặp lại Hình 45(b) sẽ mang lại phiên bản mạng tương tự với sắp xếp nổi bọt (Thuật toán 5.2.2B). Hình 46 cho thấy các mạng sáu phần tử tương ứng.

![Hình 46. Các phiên bản mạng tương tự với những sơ đồ sắp xếp trong cơ bản, thu được bằng cách áp dụng lặp đi lặp lại các phép dựng của Hình 45: (a) chèn trực tiếp, (b) sắp xếp nổi bọt.](../../assets/vol3/fig_46_elementary_sorting_networks.png)

**Hình 46.** Các phiên bản mạng tương tự với những sơ đồ sắp xếp trong cơ bản, thu được bằng cách áp dụng lặp đi lặp lại các phép dựng của Hình 45: (a) chèn trực tiếp, (b) sắp xếp nổi bọt.

<!-- [Vol. 3 | Book Page 223 | PDF Page 234] -->

![Hình 47. Với tính song song, chèn trực tiếp = sắp xếp nổi bọt!](../../assets/vol3/fig_47_parallel_insertion_bubble.png)

**Hình 47.** Với tính song song, chèn trực tiếp = sắp xếp nổi bọt!

Lưu ý rằng khi ta dồn một trong hai mạng lại để cho phép các thao tác đồng thời, cả hai phương pháp thực chất đều rút gọn về cùng một thủ tục "hình tam giác" gồm $(2n - 3)$ tầng (Hình 47).

Thật dễ dàng để chứng minh rằng mạng trong Hình 43 và 44 sẽ sắp xếp bất kỳ tập hợp bốn số nào theo đúng thứ tự, bởi vì bốn bộ so sánh đầu tiên định tuyến phần tử nhỏ nhất và phần tử lớn nhất đến đúng vị trí của chúng, và bộ so sánh cuối cùng đặt hai phần tử còn lại vào đúng thứ tự. Nhưng không phải lúc nào cũng dễ dàng nhận biết liệu một mạng cho trước có sắp xếp được tất cả các dãy đầu vào khả dĩ hay không; chẳng hạn, cả hai mạng

![Các mạng sắp xếp 4 phần tử hợp lệ](../../assets/vol3/fig_p223_4_element_networks.png)

đều là những mạng sắp xếp 4 phần tử hợp lệ, nhưng việc chứng minh tính hợp lệ của chúng không hề tầm thường. Sẽ là đủ nếu kiểm tra mỗi mạng $n$ phần tử trên tất cả $n!$ hoán vị của $n$ số phân biệt, nhưng trên thực tế chúng ta có thể xoay xở với số phép thử ít hơn rất nhiều:

**Định lý Z** (Nguyên lý không-một). *Nếu một mạng có $n$ đường đầu vào sắp xếp tất cả $2^n$ dãy gồm các số $0$ và $1$ theo thứ tự không giảm, thì nó sẽ sắp xếp bất kỳ dãy $n$ số tùy ý nào theo thứ tự không giảm.*

*Chứng minh.* (Đây là một trường hợp đặc biệt của định lý Bouricius, bài tập 5.3.1–12.) Nếu $f(x)$ là một hàm đơn điệu bất kỳ, với $f(x) \le f(y)$ bất cứ khi nào $x \le y$, và nếu một mạng cho trước biến đổi $\langle x_1, \ldots, x_n\rangle$ thành $\langle y_1, \ldots, y_n\rangle$, thì dễ thấy rằng mạng đó sẽ biến đổi $\langle f(x_1), \ldots, f(x_n)\rangle$ thành $\langle f(y_1), \ldots, f(y_n)\rangle$. Nếu $y_i > y_{i+1}$ với một $i$ nào đó, hãy xét hàm đơn điệu $f$ biến tất cả các số $< y_i$ thành $0$ và tất cả các số $\ge y_i$ thành $1$; hàm này xác định một dãy $\langle f(x_1), \ldots, f(x_n)\rangle$ gồm các số $0$ và $1$ không được mạng sắp xếp đúng. Do đó, nếu mọi dãy $0$–$1$ đều được sắp xếp, ta có $y_i \le y_{i+1}$ với $1 \le i < n$. $\blacksquare$

Nguyên lý không-một khá hữu ích trong việc xây dựng các mạng sắp xếp. Như một ví dụ không tầm thường, chúng ta có thể suy ra một phiên bản tổng quát hóa của sắp xếp "trộn đổi chỗ" (merge exchange) của Batcher (Thuật toán 5.2.2M). Ý tưởng là sắp xếp $m + n$ phần tử bằng cách sắp xếp $m$ phần tử đầu và $n$ phần tử cuối một cách độc lập, sau đó áp dụng một *mạng trộn $(m, n)$* lên kết quả. Một mạng trộn $(m, n)$ có thể được xây dựng bằng quy nạp như sau:
- a) Nếu $m = 0$ hoặc $n = 0$, mạng là rỗng. Nếu $m = n = 1$, mạng là một mô-đun so sánh duy nhất.
- b) Nếu $mn > 1$, gọi các dãy cần trộn là $\langle x_1, \ldots, x_m\rangle$ và $\langle y_1, \ldots, y_n\rangle$. Hãy trộn các "dãy lẻ" $\langle x_1, x_3, \ldots, x_{2\lceil m/2\rceil - 1}\rangle$ và $\langle y_1, y_3, \ldots, y_{2\lceil n/2\rceil - 1}\rangle$,

<!-- [Vol. 3 | Book Page 224 | PDF Page 235] -->

![Hình 48. Phép trộn lẻ-chẵn, khi m = 4 và n = 7.](../../assets/vol3/fig_48_odd_even_merge_4_7.png)

**Hình 48.** Phép trộn lẻ-chẵn, khi $m = 4$ và $n = 7$.

  thu được kết quả đã sắp xếp $\langle v_1, v_2, \ldots, v_{\lceil m/2\rceil + \lceil n/2\rceil}\rangle$; và trộn các "dãy chẵn" $\langle x_2, x_4, \ldots, x_{2\lfloor m/2\rfloor}\rangle$ và $\langle y_2, y_4, \ldots, y_{2\lfloor n/2\rfloor}\rangle$, thu được kết quả đã sắp xếp $\langle w_1, w_2, \ldots, w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}\rangle$. Cuối cùng, áp dụng các thao tác so sánh-đổi chỗ
  $$w_1:v_2, \quad w_2:v_3, \quad w_3:v_4, \quad \ldots, \quad w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}:v^* \tag{1}$$
  lên dãy
  $$\langle v_1, w_1, v_2, w_2, v_3, w_3, \ldots, v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}, w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}, v^*, v^{**}\rangle; \tag{2}$$
  kết quả sẽ được sắp xếp. (!) Ở đây $v^* = v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor + 1}$ không tồn tại nếu cả $m$ và $n$ đều chẵn, và $v^{**} = v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor + 2}$ không tồn tại trừ khi cả $m$ và $n$ đều lẻ; tổng số mô-đun so sánh được chỉ ra trong (1) là $\lfloor (m + n - 1)/2\rfloor$.

Mạng trộn $(m, n)$ của Batcher được gọi là *phép trộn lẻ-chẵn* (odd-even merge). Một phép trộn $(4, 7)$ được xây dựng theo các nguyên lý này được minh họa trong Hình 48.

Để chứng minh rằng thủ tục trộn khá kỳ lạ này thực sự hoạt động đúng khi $mn > 1$, ta sử dụng nguyên lý không-một, kiểm tra nó trên tất cả các dãy gồm các số $0$ và $1$. Sau bước sắp xếp $m$ phần tử và sắp xếp $n$ phần tử ban đầu, dãy $\langle x_1, \ldots, x_m\rangle$ sẽ bao gồm $k$ số $0$ theo sau bởi $m - k$ số $1$, và dãy $\langle y_1, \ldots, y_n\rangle$ sẽ là $l$ số $0$ theo sau bởi $n - l$ số $1$, với $k$ và $l$ nào đó. Do đó dãy $\langle v_1, v_2, \ldots\rangle$ sẽ bao gồm đúng $\lceil k/2\rceil + \lceil l/2\rceil$ số $0$, theo sau bởi các số $1$; và $\langle w_1, w_2, \ldots\rangle$ sẽ bao gồm $\lfloor k/2\rfloor + \lfloor l/2\rfloor$ số $0$, theo sau bởi các số $1$. Và đây chính là điểm mấu chốt:
$$\bigl(\lceil k/2\rceil + \lceil l/2\rceil\bigr) - \bigl(\lfloor k/2\rfloor + \lfloor l/2\rfloor\bigr) = 0, 1, \text{ hoặc } 2. \tag{3}$$
Nếu hiệu số này bằng $0$ hoặc $1$, dãy (2) đã nằm sẵn theo đúng thứ tự, và nếu hiệu số bằng $2$ thì một trong các phép so sánh-đổi chỗ trong (1) sẽ chỉnh sửa lại mọi thứ cho đúng. Điều này hoàn tất phép chứng minh. (Lưu ý rằng nguyên lý không-một giúp rút gọn bài toán trộn từ việc phải xét $\binom{m+n}{m}$ trường hợp xuống chỉ còn $(m + 1)(n + 1)$ trường hợp, được đại diện bởi hai tham số $k$ và $l$.)

Gọi $C(m, n)$ là số mô-đun so sánh được sử dụng trong phép trộn lẻ-chẵn cho $m$ và $n$, không tính bước sắp xếp $m$ phần tử và sắp xếp $n$ phần tử ban đầu; ta có
$$C(m, n) = \begin{cases}
mn, & \text{nếu } mn \le 1; \\
C\bigl(\lceil m/2\rceil, \lceil n/2\rceil\bigr) + C\bigl(\lfloor m/2\rfloor, \lfloor n/2\rfloor\bigr) + \lfloor (m + n - 1)/2\rfloor, & \text{nếu } mn > 1.
\end{cases} \tag{4}$$

<!-- [Vol. 3 | Book Page 225 | PDF Page 236] -->

Nhìn chung, đây không phải là một hàm đặc biệt đơn giản theo $m$ và $n$, nhưng bằng cách lưu ý rằng $C(1, n) = n$ và rằng
$$\begin{aligned}
C(m + 1, n + 1) - C(m, n) \\
&= 1 + C\bigl(\lfloor m/2\rfloor + 1, \lfloor n/2\rfloor + 1\bigr) - C\bigl(\lfloor m/2\rfloor, \lfloor n/2\rfloor\bigr), \quad \text{nếu } mn \ge 1,
\end{aligned}$$
ta có thể suy ra hệ thức
$$C(m + 1, n + 1) - C(m, n) = \lfloor \lg m\rfloor + 2 + \bigl\lfloor n/2^{\lfloor \lg m\rfloor + 1}\bigr\rfloor, \quad \text{nếu } n \ge m \ge 1. \tag{5}$$
Do đó
$$C(m, m + r) = B(m) + m + R_m(r), \qquad \text{với } m \ge 0 \text{ và } r \ge 0, \tag{6}$$
trong đó $B(m)$ là hàm "chèn nhị phân" $\sum_{k=1}^m \lceil \lg k\rceil$ của phương trình 5.3.1–(3), và trong đó $R_m(r)$ ký hiệu tổng của $m$ số hạng đầu tiên của chuỗi
$$\left\lfloor \frac{r + 0}{1}\right\rfloor + \left\lfloor \frac{r + 1}{2}\right\rfloor + \left\lfloor \frac{r + 2}{4}\right\rfloor + \left\lfloor \frac{r + 3}{4}\right\rfloor + \left\lfloor \frac{r + 4}{8}\right\rfloor + \cdots + \left\lfloor \frac{r + j}{2^{\lfloor \lg j\rfloor + 1}}\right\rfloor + \cdots\,. \tag{7}$$
Đặc biệt, khi $r = 0$ ta có trường hợp đặc biệt quan trọng
$$C(m, m) = B(m) + m. \tag{8}$$
Hơn nữa, nếu $t = \lceil \lg m\rceil$,
$$\begin{aligned}
R_m(r + 2^t) &= R_m(r) + 1 \cdot 2^{t-1} + 2 \cdot 2^{t-2} + \cdots + 2^{t-1} \cdot 2^0 + m \\
&= R_m(r) + m + t \cdot 2^{t-1}.
\end{aligned}$$
Do đó $C(m, n + 2^t) - C(m, n)$ có dạng đơn giản, và
$$C(m, n) = \left(\frac{t}{2} + \frac{m}{2^t}\right)n + O(1), \qquad \text{với } m \text{ cố định, } n \to \infty, \, t = \lceil \lg m\rceil; \tag{9}$$
số hạng $O(1)$ là một hàm tuần hoàn về sau theo $n$, với độ dài chu kỳ là $2^t$. Khi $n \to \infty$, ta có $C(n, n) = n \lg n + O(n)$, theo phương trình (8) và bài tập 5.3.1–15.

**Các mạng có số phép so sánh tối thiểu.** Gọi $\hat{S}(n)$ là số bộ so sánh tối thiểu cần thiết trong một mạng sắp xếp cho $n$ phần tử; rõ ràng $\hat{S}(n) \ge S(n)$, trong đó $S(n)$ là số phép so sánh tối thiểu cần thiết trong một thủ tục sắp xếp không nhất thiết phải không phụ thuộc dữ liệu (xem Mục 5.3.1). Ta có $\hat{S}(4) = 5 = S(4)$, vì vậy ràng buộc mới không gây ra sự sụt giảm hiệu quả nào khi $n = 4$; nhưng ngay khi $n = 5$, hóa ra $\hat{S}(5) = 9$ trong khi $S(5) = 7$. Bài toán xác định $\hat{S}(n)$ dường như còn khó hơn cả bài toán xác định $S(n)$; ngay cả dáng điệu tiệm cận của $\hat{S}(n)$ hiện vẫn chưa được biết rõ.

Thật thú vị khi lần theo lịch sử của bài toán này, bởi mỗi bước tiến đều được tạo dựng với không ít gian nan. Các mạng sắp xếp lần đầu tiên được khảo sát bởi P. N. Armstrong, R. J. Nelson, và D. J. O'Connor vào khoảng năm 1954 [xem *Bằng sáng chế Hoa Kỳ 3029413*]; theo lời người đại diện sáng chế của họ, "Bằng cách sử dụng kỹ năng khéo léo, có thể thiết kế các chuyển mạch sắp xếp $n$ đường tiết kiệm bằng cách sử dụng một số lượng giảm thiểu các chuyển mạch sắp xếp hai đường." Sau khi nhận thấy rằng $\hat{S}(n + 1) \le \hat{S}(n) + n$, họ đã đưa ra các phép dựng đặc biệt cho $4 \le n \le 8$, sử dụng lần lượt $5, 9, 12, 18$, và $19$ bộ so sánh.

<!-- [Vol. 3 | Book Page 226 | PDF Page 237] -->

Sau đó, Nelson đã làm việc cùng với R. C. Bose để chỉ ra rằng $\hat{S}(2^n) \le 3^n - 2^n$ với mọi $n$; do đó $\hat{S}(n) = O(n^{\lg 3}) = O(n^{1.585})$. Bose và Nelson đã công bố phương pháp thú vị của họ trên tờ *JACM* **9** (1962), 282–296, nơi họ phỏng đoán rằng đó là kết quả tốt nhất có thể; T. N. Hibbard [*JACM* **10** (1963), 142–150] đã tìm ra một phép dựng tương tự nhưng đơn giản hơn một chút và sử dụng cùng số lượng phép so sánh, qua đó củng cố thêm phỏng đoán này.

Năm 1964, R. W. Floyd và D. E. Knuth đã tìm ra một hướng tiếp cận mới cho bài toán, dẫn đến một cận tiệm cận có dạng $\hat{S}(n) = O\bigl(n^{1+c/\sqrt{\log n}}\bigr)$. Làm việc một cách độc lập, K. E. Batcher đã khám phá ra chiến lược trộn tổng quát được phác thảo ở trên. Sử dụng số lượng bộ so sánh được xác định bởi hệ thức đệ quy
$$c(1) = 0, \quad c(n) = c\bigl(\lceil n/2\rceil\bigr) + c\bigl(\lfloor n/2\rfloor\bigr) + C\bigl(\lceil n/2\rceil, \lfloor n/2\rfloor\bigr) \quad \text{với } n \ge 2, \tag{10}$$
ông đã chứng minh (xem bài tập 5.2.2–14) rằng
$$c(2^t) = (t^2 - t + 4)2^{t-2} - 1;$$
do đó $\hat{S}(n) = O\bigl(n(\log n)^2\bigr)$. Cả Floyd và Knuth lẫn Batcher đều không công bố các phép dựng của mình cho đến một thời gian sau đó [*Notices of the Amer. Math. Soc.* **14** (1967), 283; *Proc. AFIPS Spring Joint Computer Conf.* **32** (1968), 307–314].

Nhiều người đã tìm ra các cách để giảm số lượng bộ so sánh được sử dụng bởi phép dựng trộn-đổi chỗ của Batcher; bảng sau đây cho thấy các cận trên tốt nhất hiện biết đối với $\hat{S}(n)$:
$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
c(n) & 0 & 1 & 3 & 5 & 9 & 12 & 16 & 19 & 26 & 31 & 37 & 41 & 48 & 53 & 59 & 63 \\
\multicolumn{1}{r@{\;\le\;}}{\hat{S}(n)} & 0 & 1 & 3 & 5 & 9 & 12 & 16 & 19 & 25 & 29 & 35 & 39 & 45 & 51 & 56 & 60
\end{array} \tag{11}$$
Vì $\hat{S}(n) < c(n)$ với $8 < n \le 16$, nên trộn đổi chỗ là không tối ưu với mọi $n > 8$. Khi $n \le 8$, trộn đổi chỗ sử dụng cùng số lượng bộ so sánh như phép dựng của Bose và Nelson. Floyd và Knuth đã chứng minh vào giai đoạn 1964–1966 rằng các giá trị được liệt kê cho $\hat{S}(n)$ là *chính xác* khi $n \le 8$ [xem *A Survey of Combinatorial Theory* (North-Holland, 1973), 163–172]; các giá trị của $\hat{S}(n)$ với $n > 8$ hiện vẫn chưa được biết.

Các phép dựng dẫn đến những giá trị trong (11) được thể hiện trong Hình 49. Mạng cho $n = 9$, dựa trên một phép trộn ba đường thú vị, đã được R. W. Floyd tìm ra vào năm 1964; tính hợp lệ của nó có thể được thiết lập bằng cách sử dụng nguyên lý tổng quát được mô tả trong bài tập 27. Mạng cho $n = 10$ được A. Waksman khám phá vào năm 1969, bằng cách coi các đầu vào là các hoán vị của $\{1, 2, \ldots, 10\}$ và cố gắng giảm tối đa số lượng giá trị có thể xuất hiện trên mỗi đường tại một giai đoạn cho trước, đồng thời duy trì một sự đối xứng nhất định.

Mạng được trình bày cho $n = 13$ có một lai lịch hoàn toàn khác biệt: Hughes Juillé [*Lecture Notes in Comp. Sci.* **929** (1995), 246–260] đã sử dụng một chương trình máy tính để xây dựng nó, bằng cách mô phỏng một quá trình tiến hóa của lai tạo di truyền. Mạng này không bộc lộ một quy luật hay lý lẽ hiển nhiên nào, nhưng nó hoạt động đúng — và nó ngắn hơn bất kỳ phép dựng nào khác từng được con người nghĩ ra bằng suy luận logic cho đến nay.

Một mạng sắp xếp 62 bộ so sánh cho 16 phần tử đã được G. Shapiro tìm ra vào năm 1969, và điều này khá bất ngờ bởi phương pháp của Batcher (63 phép so sánh)

<!-- [Vol. 3 | Book Page 227 | PDF Page 238] -->

![Hình 49. Các mạng sắp xếp hiệu quả.](../../assets/vol3/fig_49_efficient_sorting_networks.png)

**Hình 49.** Các mạng sắp xếp hiệu quả.

dường như phát huy hiệu quả tốt nhất khi $n$ là một lũy thừa của $2$. Ngay sau khi nghe tin về phép dựng của Shapiro, M. W. Green đã nhân sự bất ngờ lên gấp ba lần bằng cách tìm ra bộ sắp xếp 60 phép so sánh trong Hình 49. Phần đầu tiên trong phép dựng của Green khá dễ hiểu; sau khi 32 phép so sánh/đổi chỗ ở bên trái đường chấm chấm được thực hiện, các đường có thể được đánh nhãn bằng 16 tập hợp con của $\{a, b, c, d\}$, sao cho đường mang nhãn $s$ được biết là chứa một số nhỏ hơn hoặc bằng nội dung của đường mang nhãn $t$ bất cứ khi nào $s$ là một tập hợp con của $t$. Trạng thái của quá trình sắp xếp tại thời điểm này được thảo luận thêm trong bài tập 32. Tuy nhiên, các phép so sánh được thực hiện ở những mức tiếp theo trong mạng của Green ngày càng trở nên bí ẩn, và cho đến nay vẫn chưa ai thấy được cách tổng quát hóa phép dựng này để thu được các mạng hiệu quả tương ứng cho những giá trị cao hơn của $n$.

Shapiro và Green cũng đã khám phá ra mạng được chỉ ra cho $n = 12$. Khi $n = 11$, $14$, hoặc $15$, các mạng tốt có thể được tìm thấy bằng cách loại bỏ đường dưới cùng của mạng dành cho $n + 1$, cùng với tất cả các bộ so sánh chạm vào đường đó.

<!-- [Vol. 3 | Book Page 228 | PDF Page 239] -->

Mạng sắp xếp tốt nhất hiện biết cho 256 phần tử, của D. Van Voorhis, chỉ ra rằng $\hat{S}(256) \le 3651$, so với $3839$ theo phương pháp của Batcher. [Xem R. L. Drysdale và F. H. Young, *SICOMP* **4** (1975), 264–270.] Khi $n \to \infty$, trên thực tế hóa ra là $\hat{S}(n) = O(n \log n)$; cận trên đáng kinh ngạc này đã được chứng minh bởi Ajtai, Komlós, và Szemerédi trên tờ *Combinatorica* **3** (1983), 1–19. Các mạng mà họ xây dựng không có ý nghĩa thực tiễn, bởi vì rất nhiều bộ so sánh đã được đưa vào chỉ để tiết kiệm một thừa số $\log n$; phương pháp của Batcher tốt hơn rất nhiều, trừ phi $n$ vượt quá tổng dung lượng bộ nhớ của tất cả các máy tính trên trái đất! Nhưng định lý của Ajtai, Komlós, và Szemerédi thực sự đã thiết lập được tốc độ tăng trưởng tiệm cận đúng đắn của $\hat{S}(n)$, sai khác một thừa số hằng.

**Các mạng có thời gian tối thiểu.** Trong các hiện thực hóa vật lý của mạng sắp xếp, và trên các máy tính song song, ta có thể thực hiện các phép so sánh-đổi chỗ không giao nhau cùng một lúc; do đó một điều tự nhiên là cố gắng cực tiểu hóa thời gian trễ. Chỉ cần suy ngẫm một chút sẽ thấy rằng thời gian trễ của một mạng sắp xếp bằng số lượng bộ so sánh tối đa tiếp xúc với bất kỳ "đường đi" nào xuyên qua mạng, nếu ta định nghĩa một đường đi bao gồm bất kỳ lộ trình từ trái sang phải nào có thể chuyển đổi đường truyền tại các bộ so sánh. Ta có thể gắn một số thứ tự lên mỗi bộ so sánh để chỉ thời điểm sớm nhất mà nó có thể được thực thi; con số này lớn hơn $1$ đơn vị so với giá trị lớn nhất trong các số thứ tự của những bộ so sánh xuất hiện trước đó trên các đường đầu vào của nó. (Xem Hình 50(a); phần (b) của hình cho thấy cùng mạng đó được vẽ lại sao cho mỗi phép so sánh được thực hiện vào thời điểm sớm nhất có thể.)

![Hình 50. Thực hiện mỗi phép so sánh vào thời điểm sớm nhất có thể.](../../assets/vol3/fig_50_earliest_possible_time.png)

**Hình 50.** Thực hiện mỗi phép so sánh vào thời điểm sớm nhất có thể.

Mạng trộn lẻ-chẵn của Batcher được mô tả ở trên mất $T_B(m, n)$ đơn vị thời gian, trong đó $T_B(m, 0) = T_B(0, n) = 0$, $T_B(1, 1) = 1$, và
$$T_B(m, n) = 1 + \max\bigl(T_B(\lfloor m/2\rfloor, \lfloor n/2\rfloor),\, T_B(\lceil m/2\rceil, \lceil n/2\rceil)\bigr) \quad \text{với } mn \ge 2.$$
Ta có thể sử dụng các hệ thức này để chứng minh rằng $T_B(m, n + 1) \ge T_B(m, n)$, bằng quy nạp; do đó $T_B(m, n) = 1 + T_B(\lceil m/2\rceil, \lceil n/2\rceil)$ với $mn \ge 2$, và từ đó suy ra rằng
$$T_B(m, n) = 1 + \bigl\lceil \lg\max(m, n)\bigr\rceil, \qquad \text{với } mn \ge 1. \tag{12}$$
Bài tập 5 chỉ ra rằng phương pháp sắp xếp của Batcher do đó có thời gian trễ là
$$\binom{1 + \lceil \lg n\rceil}{2}. \tag{13}$$

Gọi $\hat{T}(n)$ là thời gian trễ tối thiểu có thể đạt được trong bất kỳ mạng sắp xếp nào cho $n$ phần tử. Có thể cải tiến một số mạng được mô tả ở trên sao

<!-- [Vol. 3 | Book Page 229 | PDF Page 240] -->

![Hình 51. Các mạng sắp xếp nhanh nhất được biết, khi các phép so sánh được thực hiện song song.](../../assets/vol3/fig_51_fastest_sorting_networks.png)

**Hình 51.** Các mạng sắp xếp nhanh nhất được biết, khi các phép so sánh được thực hiện song song.

cho chúng có thời gian trễ nhỏ hơn nhưng không sử dụng thêm bộ so sánh nào, như được chỉ ra cho $n = 6$ và $n = 9$ trong Hình 51, và cho $n = 10$ trong bài tập 7. Thời gian trễ thậm chí còn nhỏ hơn nữa có thể đạt được nếu ta thêm vào một hoặc hai mô-đun so sánh phụ, như được thể hiện trong các mạng đáng chú ý cho $n = 10$, $12$, và $16$ trong Hình 51. Các phép dựng này mang lại những cận trên sau đây cho $\hat{T}(n)$ với $n$ nhỏ:
$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
\multicolumn{1}{r@{\;\le\;}}{\hat{T}(n)} & 0 & 1 & 3 & 3 & 5 & 5 & 6 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & 9 & 9
\end{array} \tag{14}$$
Với $n \le 10$, các giá trị đưa ra ở đây được biết là chính xác (xem bài tập 4). Các mạng trong Hình 51 xứng đáng được nghiên cứu kỹ lưỡng, bởi vì hoàn toàn không hiển nhiên rằng chúng luôn luôn sắp xếp đúng; chúng đã được khám phá vào giai đoạn 1969–1971 bởi G. Shapiro ($n = 6, 9, 12$) và D. Van Voorhis ($n = 10, 16$).

<!-- [Vol. 3 | Book Page 230 | PDF Page 241] -->

**Các mạng trộn.** Gọi $\hat{M}(m, n)$ là số lượng mô-đun so sánh tối thiểu cần thiết trong một mạng trộn $m$ phần tử $x_1 \le \cdots \le x_m$ với $n$ phần tử $y_1 \le \cdots \le y_n$ để tạo thành dãy đã sắp xếp $z_1 \le \cdots \le z_{m+n}$. Hiện tại vẫn chưa có mạng trộn nào được khám phá mà ưu việt hơn phép trộn lẻ-chẵn được mô tả ở trên; do đó hàm $C(m, n)$ trong (6) biểu diễn cận trên tốt nhất hiện biết cho $\hat{M}(m, n)$.

R. W. Floyd đã khám phá ra một cách thú vị để tìm các *cận dưới* cho bài toán trộn này.

**Định lý F.** $\hat{M}(2n, 2n) \ge 2\hat{M}(n, n) + n$, *với mọi* $n \ge 1$.

*Chứng minh.* Xét một mạng có $\hat{M}(2n, 2n)$ mô-đun so sánh, có khả năng sắp xếp mọi dãy đầu vào $\langle z_1, \ldots, z_{4n}\rangle$ sao cho $z_1 \le z_3 \le \cdots \le z_{4n-1}$ và $z_2 \le z_4 \le \cdots \le z_{4n}$. Ta có thể giả sử rằng mỗi mô-đun thay thế $(z_i, z_j)$ bằng $\bigl(\min(z_i, z_j), \max(z_i, z_j)\bigr)$, với $i < j$ nào đó (xem bài tập 16). Do đó các bộ so sánh có thể được chia thành ba lớp:
- a) $i \le 2n$ và $j \le 2n$.
- b) $i > 2n$ và $j > 2n$.
- c) $i \le 2n$ và $j > 2n$.

Lớp (a) phải chứa ít nhất $\hat{M}(n, n)$ bộ so sánh, bởi vì $z_{2n+1}, z_{2n+2}, \ldots, z_{4n}$ có thể đã nằm sẵn ở vị trí cuối cùng của chúng khi quá trình trộn bắt đầu; tương tự, có ít nhất $\hat{M}(n, n)$ bộ so sánh trong lớp (b). Hơn nữa, dãy đầu vào $\langle 0, 1, 0, 1, \ldots, 0, 1\rangle$ chỉ ra rằng lớp (c) chứa ít nhất $n$ bộ so sánh, bởi vì $n$ số $0$ phải di chuyển từ $\{z_{2n+1}, \ldots, z_{4n}\}$ sang $\{z_1, \ldots, z_{2n}\}$. $\blacksquare$

Sử dụng lặp đi lặp lại Định lý F sẽ chứng minh được rằng $\hat{M}(2^m, 2^m) \ge \frac{1}{2}(m + 2)2^m$; do đó $\hat{M}(n, n) \ge \frac{1}{2}n \lg n + O(n)$. Chúng ta biết từ Định lý 5.3.2M rằng việc trộn *không có* hạn chế về mạng chỉ đòi hỏi $M(n, n) = 2n - 1$ phép so sánh; vì vậy chúng ta đã chứng minh được rằng trộn bằng mạng về bản chất khó hơn so với trộn nói chung.

Phép trộn lẻ-chẵn chỉ ra rằng
$$\hat{M}(m, n) \le C(m, n) = \frac{1}{2}(m + n)\lg\min(m, n) + O(m + n).$$
P. B. Miltersen, M. Paterson, và J. Tarui [*JACM* **43** (1996), 147–165] đã cải thiện Định lý F bằng cách thiết lập cận dưới
$$\hat{M}(m, n) \ge \frac{1}{2}\bigl((m + n)\lg(m + 1) - m/\ln 2\bigr) \qquad \text{với } 1 \le m \le n.$$
Do đó $\hat{M}(m, n) = \frac{1}{2}(m + n)\lg\min(m, n) + O(m + n)$.

Công thức chính xác $\hat{M}(2, n) = C(2, n) = \lceil \frac{3}{2}n\rceil$ đã được chứng minh bởi A. C. Yao và F. F. Yao [*JACM* **23** (1976), 566–571]. Giá trị của $\hat{M}(m, n)$ cũng được biết là bằng $C(m, n)$ với $m = n \le 5$; xem bài tập 9.

**Sắp xếp bitonic.** Khi cho phép thực hiện các phép so sánh đồng thời, chúng ta đã thấy trong phương trình (12) rằng phép trộn lẻ-chẵn sử dụng $\lceil \lg(2n)\rceil$ đơn vị thời gian trễ, khi $1 \le m \le n$. Batcher đã nghĩ ra một kiểu mạng khác dành cho việc trộn, được gọi là

<!-- [Vol. 3 | Book Page 231 | PDF Page 242] -->

![Hình 52. Bộ sắp xếp bitonic bậc 7 của Batcher.](../../assets/vol3/fig_52_bitonic_sorter_7.png)

**Hình 52.** Bộ sắp xếp bitonic bậc 7 của Batcher.

*bộ sắp xếp bitonic* (bitonic sorter), giúp hạ thời gian trễ xuống còn $\lceil \lg(m + n)\rceil$ mặc dù nó đòi hỏi nhiều mô-đun so sánh hơn. [Xem *Bằng sáng chế Hoa Kỳ 3428946* (1969).]

Ta nói rằng một dãy $\langle z_1, \ldots, z_p\rangle$ gồm $p$ số là *bitonic* nếu $z_1 \ge \cdots \ge z_k \le \cdots \le z_p$ với một $k$ nào đó, $1 \le k \le p$. (Hãy so sánh điều này với định nghĩa thông thường của các dãy "đơn điệu" — monotonic.) Một bộ sắp xếp bitonic bậc $p$ là một mạng bộ so sánh có khả năng sắp xếp bất kỳ dãy bitonic nào có độ dài $p$ thành thứ tự không giảm. Bài toán trộn $x_1 \le \cdots \le x_m$ với $y_1 \le \cdots \le y_n$ là một trường hợp đặc biệt của bài toán sắp xếp bitonic, bởi vì việc trộn có thể được thực hiện bằng cách áp dụng một bộ sắp xếp bitonic bậc $m + n$ lên dãy $\langle x_m, \ldots, x_1, y_1, \ldots, y_n\rangle$.

Lưu ý rằng khi một dãy $\langle z_1, \ldots, z_p\rangle$ là bitonic, thì tất cả các dãy con của nó cũng vậy. Ngay sau khi Batcher khám phá ra các mạng trộn lẻ-chẵn, ông đã nhận thấy rằng chúng ta có thể xây dựng một bộ sắp xếp bitonic bậc $p$ theo một cách tương tự, bằng cách trước hết sắp xếp các dãy con bitonic $\langle z_1, z_3, z_5, \ldots\rangle$ và $\langle z_2, z_4, z_6, \ldots\rangle$ một cách độc lập, sau đó so sánh và đổi chỗ $z_1:z_2$, $z_3:z_4$, $\ldots\,$. (Xem bài tập 10 để biết phép chứng minh.) Nếu $C'(p)$ là số lượng mô-đun so sánh tương ứng, ta có
$$C'(p) = C'\bigl(\lceil p/2\rceil\bigr) + C'\bigl(\lfloor p/2\rfloor\bigr) + \lfloor p/2\rfloor, \qquad \text{với } p \ge 2; \tag{15}$$
và thời gian trễ rõ ràng là $\lceil \lg p\rceil$. Hình 52 cho thấy bộ sắp xếp bitonic bậc 7 được xây dựng theo cách này: Nó có thể được sử dụng làm một mạng trộn $(3, 4)$ cũng như $(2, 5)$, với ba đơn vị trễ; phép trộn lẻ-chẵn cho $m = 2$ và $n = 5$ tiết kiệm được một bộ so sánh nhưng lại làm tăng thêm một mức trễ.

Bộ sắp xếp bitonic bậc $2^t$ của Batcher đặc biệt thú vị; nó bao gồm $t$ mức, mỗi mức có $2^{t-1}$ bộ so sánh. Nếu ta đánh số các đường đầu vào là $z_0, z_1, \ldots, z_{2^t-1}$, thì phần tử $z_i$ được so sánh với $z_j$ ở mức $l$ khi và chỉ khi $i$ và $j$ chỉ khác nhau ở bit có trọng số lớn thứ $l$ trong biểu diễn nhị phân của chúng. Cấu trúc đơn giản này dẫn đến các mạng sắp xếp song song nhanh ngang ngửa với trộn đổi chỗ, Thuật toán 5.2.2M, nhưng dễ cài đặt hơn đáng kể. (Xem các bài tập 11 và 13.)

Trộn bitonic là tối ưu, theo nghĩa là không một phương pháp trộn song song nào dựa trên các phép so sánh rời nhau đồng thời có thể sắp xếp trong ít hơn $\lceil \lg(m + n)\rceil$ tầng, bất kể nó có hoạt động không phụ thuộc dữ liệu hay không. (Xem bài tập 46.) Một cách khác để đạt được thời gian tối ưu này, với ít phép so sánh hơn nhưng logic điều khiển phức tạp hơn một chút, được thảo luận trong bài tập 57.

Khi $1 \le m \le n$, đầu ra nhỏ thứ $n$ của một mạng trộn $(m, n)$ phụ thuộc vào $2m + [m < n]$ đầu vào (xem bài tập 29). Nếu nó có thể được tính toán bởi các bộ so sánh với $l$ mức trễ, thì nó liên quan đến nhiều nhất $2^l$ đầu vào; do đó $2^l \ge 2m + [m < n]$, và $l \ge \bigl\lceil \lg\bigl(2m + [m < n]\bigr)\bigr\rceil$. Batcher đã chỉ ra [Report GER-14122 (Akron, Ohio: Goodyear Aerospace Corporation, 1968)] rằng

<!-- [Vol. 3 | Book Page 232 | PDF Page 243] -->

![Hình 53. Trộn một phần tử với sáu phần tử khác, với sự phân nhánh đa ngõ ra, nhằm đạt được thời gian trễ tối thiểu có thể.](../../assets/vol3/fig_53_merging_multiple_fanout.png)

**Hình 53.** Trộn một phần tử với sáu phần tử khác, với sự phân nhánh đa ngõ ra, nhằm đạt được thời gian trễ tối thiểu có thể.

thời gian trễ tối thiểu này có thể đạt được nếu ta cho phép "phân nhánh đa ngõ ra" (multiple fanout) trong mạng, cụ thể là việc tách các đường truyền để cùng một số được đưa tới nhiều mô-đun cùng một lúc. Ví dụ, một trong các mạng của ông, có khả năng trộn một phần tử với $n$ phần tử khác chỉ sau hai mức trễ, được minh họa cho $n = 6$ trong Hình 53. Tất nhiên, các mạng có phân nhánh đa ngõ ra không tuân theo các quy ước của chúng ta, và khá dễ để thấy rằng bất kỳ mạng trộn $(1, n)$ nào không có phân nhánh đa ngõ ra đều phải có thời gian trễ từ $\lg(n + 1)$ trở lên. (Xem bài tập 45.)

**Các mạng lựa chọn.** Chúng ta cũng có thể sử dụng mạng để tiếp cận bài toán của Mục 5.3.3. Gọi $\hat{U}_t(n)$ là số bộ so sánh tối thiểu cần thiết trong một mạng di chuyển $t$ phần tử lớn nhất trong số $n$ đầu vào phân biệt tới $t$ đường đầu ra được chỉ định trước; các số được phép xuất hiện theo bất kỳ thứ tự nào trên các đường đầu ra này. Gọi $\hat{V}_t(n)$ là số bộ so sánh tối thiểu cần thiết để di chuyển phần tử lớn thứ $t$ trong số $n$ đầu vào phân biệt tới một đường đầu ra được chỉ định; và gọi $\hat{W}_t(n)$ là số bộ so sánh tối thiểu cần thiết để di chuyển $t$ phần tử lớn nhất trong số $n$ đầu vào phân biệt tới $t$ đường đầu ra được chỉ định theo thứ tự không giảm. Không khó để suy ra (xem bài tập 17) rằng
$$\hat{U}_t(n) \le \hat{V}_t(n) \le \hat{W}_t(n). \tag{16}$$

Giả sử trước hết rằng ta có $2t$ phần tử $\langle x_1, \ldots, x_{2t}\rangle$ và ta muốn chọn ra $t$ phần tử lớn nhất. V. E. Alekseev [*Kibernetika* **5**, 5 (1969), 99–103] đã nhận xét rằng ta có thể thực hiện công việc này bằng cách trước tiên sắp xếp $\langle x_1, \ldots, x_t\rangle$ và $\langle x_{t+1}, \ldots, x_{2t}\rangle$, sau đó so sánh và đổi chỗ
$$x_1:x_{2t}, \qquad x_2:x_{2t-1}, \qquad \ldots, \qquad x_t:x_{t+1}. \tag{17}$$
Vì không có cặp nào trong số các cặp này có thể chứa nhiều hơn một phần tử thuộc nhóm $t$ phần tử lớn nhất (tại sao?), nên thủ tục của Alekseev chắc chắn sẽ chọn ra được $t$ phần tử lớn nhất.

Nếu ta muốn chọn $t$ phần tử lớn nhất trong số $nt$ phần tử, ta có thể áp dụng thủ tục của Alekseev $n - 1$ lần, mỗi lần loại bỏ đi $t$ phần tử; do đó
$$\hat{U}_t(nt) \le (n - 1)\bigl(2\hat{S}(t) + t\bigr). \tag{18}$$

<!-- [Vol. 3 | Book Page 233 | PDF Page 244] -->

![Hình 54. Tách bốn phần tử lớn nhất khỏi bốn phần tử nhỏ nhất. (Các số trên những đường này được sử dụng trong phép chứng minh Định lý A.)](../../assets/vol3/fig_54_separating_four_from_four.png)

**Hình 54.** Tách bốn phần tử lớn nhất khỏi bốn phần tử nhỏ nhất. (Các số trên những đường này được sử dụng trong phép chứng minh Định lý A.)

Alekseev cũng đã suy ra một *cận dưới* thú vị cho bài toán lựa chọn:

**Định lý A.** $\hat{U}_t(n) \ge (n - t)\lceil \lg(t + 1)\rceil$.

*Chứng minh.* Thuận tiện nhất là xét bài toán tương đương: chọn ra $t$ phần tử *nhỏ nhất*. Ta có thể gắn các cặp số $(l, u)$ vào mỗi đường của một mạng bộ so sánh, như trong Hình 54, trong đó $l$ và $u$ lần lượt ký hiệu giá trị nhỏ nhất và giá trị lớn nhất có thể xuất hiện tại vị trí đó khi đầu vào là một hoán vị của $\{1, 2, \ldots, n\}$. Gọi $l_i$ và $l_j$ là các cận dưới trên các đường $i$ và $j$ trước một phép so sánh $x_i:x_j$, và gọi $l'_i$ và $l'_j$ là các cận dưới tương ứng sau phép so sánh đó. Hiển nhiên là $l'_i = \min(l_i, l_j)$; bài tập 24 chứng minh hệ thức (không hiển nhiên) sau:
$$l'_j \le l_i + l_j. \tag{19}$$

![Hình 55. Một cách giải thích khác cho mạng của Hình 54.](../../assets/vol3/fig_55_another_interpretation_fig_54.png)

**Hình 55.** Một cách giải thích khác cho mạng của Hình 54.

Bây giờ chúng ta hãy giải thích lại các thao tác của mạng theo một cách khác (xem Hình 55): Tất cả các đường đầu vào được giả sử là chứa số $0$, và mỗi "bộ so sánh" giờ đây đặt giá trị nhỏ hơn trong hai đầu vào của nó lên đường phía trên và giá trị lớn hơn *cộng thêm một* xuống đường phía dưới. Các số thu được $\langle m_1, m_2, \ldots, m_n\rangle$ có tính chất là
$$2^{m_i} \ge l_i \tag{20}$$

<!-- [Vol. 3 | Book Page 234 | PDF Page 245] -->

**Bảng 1**
SỐ PHÉP SO SÁNH CẦN THIẾT TRONG CÁC MẠNG LỰA CHỌN ($\hat{U}_t(n),\, \hat{V}_t(n),\, \hat{W}_t(n)$)

| | $t = 1$ | $t = 2$ | $t = 3$ | $t = 4$ | $t = 5$ | $t = 6$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $n = 1$ | $(0, 0, 0)$ | | | | | |
| $n = 2$ | $(1, 1, 1)$ | $(0, 1, 1)$ | | | | |
| $n = 3$ | $(2, 2, 2)$ | $(2, 3, 3)$ | $(0, 2, 3)$ | | | |
| $n = 4$ | $(3, 3, 3)$ | $(4, 5, 5)$ | $(3, 5, 5)$ | $(0, 3, 5)$ | | |
| $n = 5$ | $(4, 4, 4)$ | $(6, 7, 7)$ | $(6, 7, 8)$ | $(4, 7, 9)$ | $(0, 4, 9)$ | |
| $n = 6$ | $(5, 5, 5)$ | $(8, 9, 9)$ | $(8, 10, 10)$ | $(8, 10, 12)$ | $(5, 9, 12)$ | $(0, 5, 12)$ |

xuyên suốt toàn bộ mạng, bởi vì bất đẳng thức này đúng ngay từ đầu và được bảo toàn qua mỗi bộ so sánh nhờ có (19). Hơn nữa, giá trị cuối cùng của
$$m_1 + m_2 + \cdots + m_n$$
chính là tổng số bộ so sánh trong mạng, vì mỗi bộ so sánh cộng thêm một đơn vị vào tổng này.

Nếu mạng chọn ra $t$ số nhỏ nhất, thì có $n - t$ giá trị $l_i$ thỏa mãn $\ge t + 1$; do đó phải có $n - t$ giá trị $m_i$ thỏa mãn $\ge \lceil \lg(t + 1)\rceil$. $\blacksquare$

Cận dưới trong Định lý A hóa ra là chính xác khi $t = 1$ và khi $t = 2$ (xem bài tập 19). Bảng 1 đưa ra một số giá trị của $\hat{U}_t(n)$, $\hat{V}_t(n)$, và $\hat{W}_t(n)$ với $t$ và $n$ nhỏ. Andrew Yao [Luận án Tiến sĩ, U. of Illinois (1975)] đã xác định được dáng điệu tiệm cận của $\hat{U}_t(n)$ với $t$ cố định, bằng cách chỉ ra rằng $\hat{U}_3(n) = 2n + \lg n + O(1)$ và $\hat{U}_t(n) = n\lceil \lg(t + 1)\rceil + O\bigl((\log n)^{\lfloor \lg t\rfloor}\bigr)$ khi $n \to \infty$; thời gian trễ tối thiểu là $\lg n + \lfloor \lg t\rfloor \lg \lg n + O(\log \log \log n)$. N. Pippenger [*SICOMP* **20** (1991), 878–887] đã chứng minh bằng các phương pháp phi kiến thiết rằng với mọi $\epsilon > 0$ đều tồn tại các mạng lựa chọn có $\hat{U}_{\lfloor n/2\rfloor}(n) \le (2 + \epsilon)n \lg n$, bất cứ khi nào $n$ đủ lớn (phụ thuộc vào $\epsilon$).

### BÀI TẬP — Bộ thứ nhất

Một số bài tập dưới đây phát triển chi tiết lý thuyết về mạng sắp xếp, và sẽ rất thuận tiện nếu đưa vào một vài ký hiệu. Ta dùng $[i:j]$ để chỉ một mô-đun so sánh/đổi chỗ. Một mạng có $n$ đầu vào và $r$ mô-đun so sánh được viết là $[i_1:j_1][i_2:j_2]\ldots[i_r:j_r]$, trong đó mỗi chỉ số $i$ và $j$ đều $\le n$; ta sẽ gọi tắt nó là một *mạng-$n$* ($n$-network). Một mạng được gọi là *chuẩn tắc* (standard) nếu $i_q < j_q$ với $1 \le q \le r$. Như vậy, chẳng hạn, Hình 44 ở trang 221 mô tả một mạng-4 chuẩn tắc, được ký hiệu bởi dãy bộ so sánh $[1:2][3:4][1:3][2:4][2:3]$.

Quy ước vẽ sơ đồ mạng trong正文 chỉ biểu diễn các mạng chuẩn tắc; tất cả các bộ so sánh $[i:j]$ đều được biểu diễn bằng một đoạn thẳng nối từ $i$ đến $j$, trong đó $i < j$. Khi cần phải vẽ các mạng không chuẩn tắc, ta có thể sử dụng một *mũi tên* đi từ $i$ đến $j$, biểu thị rằng số lớn hơn sẽ đi về phía đầu mũi tên. Ví dụ, Hình 56 minh họa một mạng không chuẩn tắc cho 16 phần tử, có các bộ so sánh là $[1:2][4:3][5:6][8:7]$ v.v. Bài tập 11 chứng minh rằng Hình 56 là một mạng sắp xếp.

Nếu $x = \langle x_1, \ldots, x_n\rangle$ là một véctơ-$n$ và $\alpha$ là một mạng-$n$, ta viết $x\alpha$ để chỉ véctơ các số $\langle (x\alpha)_1, \ldots, (x\alpha)_n\rangle$ được tạo ra bởi mạng đó. Để ngắn gọn, ta cũng đặt $a \vee b = \max(a, b)$, $a \wedge b = \min(a, b)$, $\bar{a} = 1 - a$. Như vậy $(x[i:j])_i = x_i \wedge x_j$, $(x[i:j])_j = x_i \vee x_j$,

<!-- [Vol. 3 | Book Page 235 | PDF Page 246] -->

![Hình 56. Một mạng sắp xếp không chuẩn tắc dựa trên sắp xếp bitonic.](../../assets/vol3/fig_56_nonstandard_bitonic_network.png)

**Hình 56.** Một mạng sắp xếp không chuẩn tắc dựa trên sắp xếp bitonic.

và $(x[i:j])_k = x_k$ khi $i \ne k \ne j$. Ta nói $\alpha$ là một *mạng sắp xếp* nếu $(x\alpha)_i \le (x\alpha)_{i+1}$ với mọi $x$ và với $1 \le i < n$.

Ký hiệu $e^{(i)}$ chỉ một véctơ có số $1$ ở vị trí $i$, và số $0$ ở mọi nơi khác; tức là $(e^{(i)})_j = \delta_{ij}$. Ký hiệu $D_n$ chỉ tập hợp tất cả $2^n$ véctơ $n$ thành phần gồm các số $0$ và $1$, và $P_n$ chỉ tập hợp tất cả $n!$ véctơ là các hoán vị của $\{1, 2, \ldots, n\}$. Ta viết $x \wedge y$ và $x \vee y$ để chỉ các véctơ $\langle x_1 \wedge y_1, \ldots, x_n \wedge y_n\rangle$ và $\langle x_1 \vee y_1, \ldots, x_n \vee y_n\rangle$, và ta viết $x \le y$ nếu $x_i \le y_i$ với mọi $i$. Như vậy $x \le y$ khi và chỉ khi $x \vee y = y$ khi và chỉ khi $x \wedge y = x$. Nếu $x$ và $y$ thuộc $D_n$, ta nói rằng $x$ *phủ* (covers) $y$ nếu $x = (y \vee e^{(i)}) \ne y$ với một $i$ nào đó. Cuối cùng, với mọi $x$ thuộc $D_n$, ta gọi $\nu(x)$ là số lượng số $1$ trong $x$, và $\zeta(x)$ là số lượng số $0$; do đó $\nu(x) + \zeta(x) = n$.

**1.** $[20]$ Hãy vẽ sơ đồ mạng cho phép trộn lẻ-chẵn khi $m = 3$ và $n = 5$.

**2.** $[22]$ Chỉ ra rằng thuật toán sắp xếp của V. Pratt (bài tập 5.2.1–30) dẫn đến một mạng sắp xếp cho $n$ phần tử có xấp xỉ $(\log_2 n)(\log_3 n)$ mức trễ. Hãy vẽ mạng tương ứng cho $n = 12$.

**3.** $[M20]$ (K. E. Batcher.) Tìm một hệ thức đơn giản giữa $C(m, m - 1)$ và $C(m, m)$.

**► 4.** $[M23]$ Chứng minh rằng $\hat{T}(6) = 5$.

**5.** $[M16]$ Chứng minh rằng (13) là thời gian trễ gắn với mạng sắp xếp được phác thảo trong (10).

**6.** $[28]$ Gọi $T(n)$ là số tầng tối thiểu cần thiết để sắp xếp $n$ số phân biệt bằng cách thực hiện *các phép so sánh rời nhau đồng thời* (mà không nhất thiết phải tuân theo ràng buộc mạng); các phép so sánh như vậy có thể được biểu diễn dưới dạng một nút chứa một tập hợp các cặp $\{i_1:j_1, i_2:j_2, \ldots, i_r:j_r\}$ trong đó $i_1, j_1, i_2, j_2, \ldots, i_r, j_r$ đôi một phân biệt, với $2^r$ nhánh bên dưới nút này ứng với các trường hợp tương ứng
$$\begin{aligned}
\langle K_{i_1} < K_{j_1},\; K_{i_2} < K_{j_2},\; \ldots,\; K_{i_r} < K_{j_r}\rangle, & \\
\langle K_{i_1} > K_{j_1},\; K_{i_2} < K_{j_2},\; \ldots,\; K_{i_r} < K_{j_r}\rangle, & \qquad \text{v.v.}
\end{aligned}$$
Chứng minh rằng $T(5) = T(6) = 5$.

<!-- [Vol. 3 | Book Page 236 | PDF Page 247] -->

![Hình 57. Sắp xếp 16 phần tử bằng các phép tráo bài hoàn hảo.](../../assets/vol3/fig_57_sorting_16_perfect_shuffles.png)

**Hình 57.** Sắp xếp 16 phần tử bằng các phép tráo bài hoàn hảo.

<!-- [Vol. 3 | Book Page 237 | PDF Page 248] -->

**7.** $[25]$ Chỉ ra rằng nếu ba bộ so sánh cuối cùng của mạng cho $n = 10$ trong Hình 49 được thay thế bởi dãy "yếu hơn" $[5:6][4:5][6:7]$, thì mạng vẫn sẽ sắp xếp đúng.

**8.** $[M20]$ Chứng minh rằng $\hat{M}(m_1 + m_2, n_1 + n_2) \ge \hat{M}(m_1, n_1) + \hat{M}(m_2, n_2) + \min(m_1, n_2)$, với $m_1, m_2, n_1, n_2 \ge 0$.

**9.** $[M25]$ (R. W. Floyd.) Chứng minh rằng $\hat{M}(3, 3) = 6$, $\hat{M}(4, 4) = 9$, $\hat{M}(5, 5) = 13$.

**10.** $[M22]$ Chứng minh rằng bộ sắp xếp bitonic của Batcher, như được định nghĩa trong các nhận xét trước (15), là hợp lệ. [*Gợi ý:* Chỉ cần chứng minh rằng mọi dãy bao gồm $k$ số $1$ theo sau bởi $l$ số $0$ rồi theo sau bởi $n - k - l$ số $1$ đều sẽ được sắp xếp đúng.]

**11.** $[M23]$ Chứng minh rằng bộ sắp xếp bitonic bậc $2^t$ của Batcher không những sắp xếp được các dãy $\langle z_0, z_1, \ldots, z_{2^t-1}\rangle$ thỏa mãn $z_0 \ge \cdots \ge z_k \le \cdots \le z_{2^t-1}$, mà nó còn sắp xếp được bất kỳ dãy nào thỏa mãn $z_0 \le \cdots \le z_k \ge \cdots \ge z_{2^t-1}$. [Hệ quả là, mạng trong Hình 56 sẽ sắp xếp được 16 phần tử, bởi vì mỗi tầng bao gồm các bộ sắp xếp bitonic hoặc các bộ sắp xếp bitonic theo thứ tự ngược, được áp dụng lên những dãy đã được sắp xếp theo hai chiều ngược nhau.]

**12.** $[M20]$ Chứng minh hoặc bác bỏ: Nếu $x$ và $y$ là các dãy bitonic có cùng độ dài, thì $x \vee y$ và $x \wedge y$ cũng vậy.

**► 13.** $[24]$ (H. S. Stone.) Chỉ ra rằng một mạng sắp xếp cho $2^t$ phần tử có thể được xây dựng bằng cách tuân theo khuôn mẫu được minh họa cho $t = 4$ trong Hình 57. Mỗi bước trong số $t^2$ bước của sơ đồ này bao gồm một "phép tráo bài hoàn hảo" (perfect shuffle) trộn $2^{t-1}$ phần tử đầu với $2^{t-1}$ phần tử cuối, theo sau bởi các thao tác đồng thời được thực hiện trên $2^{t-1}$ cặp phần tử kề nhau. Mỗi thao tác sau này hoặc là "$0$" (không làm gì), "$+$" (một mô-đun so sánh chuẩn tắc), hoặc "$-$" (một mô-đun so sánh đảo ngược). Quá trình sắp xếp diễn ra trong $t$ giai đoạn, mỗi giai đoạn gồm $t$ bước; trong suốt giai đoạn cuối cùng, tất cả các thao tác đều là "$+$". Trong giai đoạn $s$, với $s < t$, ta thực hiện $t - s$ bước trong đó mọi thao tác đều là "$0$", theo sau bởi $s$ bước mà trong đó các thao tác bên trong bước $q$ bao gồm xen kẽ $2^{q-1}$ dấu "$+$" nối tiếp bởi $2^{q-1}$ dấu "$-$", với $q = 1, 2, \ldots, s$.

[Lưu ý rằng sơ đồ sắp xếp này có thể được thực hiện bởi một thiết bị khá đơn giản mà mạch điện của nó thực hiện một bước "tráo-và-thao-tác" rồi đưa các đường đầu ra quay ngược trở lại đầu vào. Ba bước đầu tiên trong Hình 57 tất nhiên có thể được lược bỏ; chúng được giữ lại chỉ để làm rõ khuôn mẫu. Stone lưu ý rằng cùng khuôn mẫu "tráo/thao tác" này cũng xuất hiện trong một số thuật toán khác, chẳng hạn như phép biến đổi Fourier nhanh (xem 4.6.4–(40)).]

**► 14.** $[M27]$ (V. E. Alekseev.) Gọi $\alpha = [i_1:j_1]\ldots[i_r:j_r]$ là một mạng-$n$; với $1 \le s \le r$ ta định nghĩa $\alpha^s = [i'_1:j'_1]\ldots[i'_{s-1}:j'_{s-1}][i_s:j_s]\ldots[i_r:j_r]$, trong đó $i'_k$ và $j'_k$ thu được từ $i_k$ và $j_k$ bằng cách đổi $i_s$ thành $j_s$ và đổi $j_s$ thành $i_s$ ở bất cứ nơi nào chúng xuất hiện. Ví dụ, nếu $\alpha = [1:2][3:4][1:3][2:4][2:3]$, thì $\alpha^4 = [1:4][3:2][1:3][2:4][2:3]$.
- a) Chứng minh rằng $D_n\alpha = D_n(\alpha^s)$.
- b) Chứng minh rằng $(\alpha^s)^t = (\alpha^t)^s$.
- c) Một *liên hợp* (conjugate) của $\alpha$ là bất kỳ mạng nào có dạng $\bigl(\ldots((\alpha^{s_1})^{s_2})\ldots\bigr)^{s_k}$. Chứng minh rằng $\alpha$ có nhiều nhất $2^{r-1}$ liên hợp.
- d) Đặt $g_\alpha(x) = [x \in D_n\alpha]$, và đặt $f_\alpha(x) = (\bar{x}_{i_1} \vee x_{j_1}) \wedge \cdots \wedge (\bar{x}_{i_r} \vee x_{j_r})$. Chứng minh rằng $g_\alpha(x) = \bigvee \{f_{\alpha'}(x) \mid \alpha' \text{ là một liên hợp của } \alpha\}$.
- e) Gọi $G_\alpha$ là đồ thị có hướng với tập đỉnh $\{1, \ldots, n\}$ và với các cung $i_s \to j_s$ cho $1 \le s \le r$. Chứng minh rằng $\alpha$ là một mạng sắp xếp khi và chỉ khi $G_{\alpha'}$ có một đường đi có hướng từ $i$ đến $i + 1$ với $1 \le i < n$ và với mọi $\alpha'$ liên hợp với $\alpha$. [Điều kiện này khá thú vị, bởi vì $G_\alpha$ không phụ thuộc vào thứ tự của các bộ so sánh trong $\alpha$.]

**15.** $[20]$ Hãy tìm một mạng sắp xếp không chuẩn tắc cho bốn phần tử mà chỉ có năm mô-đun so sánh.

<!-- [Vol. 3 | Book Page 238 | PDF Page 249] -->

**16.** $[M22]$ Chứng minh rằng thuật toán sau đây biến đổi bất kỳ mạng sắp xếp $[i_1:j_1]\ldots[i_r:j_r]$ nào thành một mạng sắp xếp chuẩn tắc có cùng độ dài:
- **T1.** Gọi $q$ là chỉ số nhỏ nhất sao cho $i_q > j_q$. Nếu không tồn tại chỉ số như vậy, dừng lại.
- **T2.** Đổi tất cả các lần xuất hiện của $i_q$ thành $j_q$, và tất cả các lần xuất hiện của $j_q$ thành $i_q$, trong mọi bộ so sánh $[i_s:j_s]$ với $q \le s \le r$. Quay lại bước T1. $\blacksquare$

Như vậy, $[4:1][3:2][1:3][2:4][1:2][3:4]$ trước tiên được biến đổi thành $[1:4][3:2][4:3][2:1][4:2][3:1]$, sau đó thành $[1:4][2:3][4:2][3:1][4:3][2:1]$, rồi $[1:4][2:3][2:4][3:1][2:3][4:1]$, v.v., cho đến khi thu được mạng chuẩn tắc $[1:4][2:3][2:4][1:3][1:2][3:4]$.

**17.** $[M25]$ Gọi $D_{tn}$ là tập hợp tất cả $\binom{n}{t}$ dãy $\langle x_1, \ldots, x_n\rangle$ gồm các số $0$ và $1$ có đúng $t$ số $1$. Chỉ ra rằng $\hat{U}_t(n)$ là số bộ so sánh tối thiểu cần thiết trong một mạng sắp xếp tất cả các phần tử của $D_{tn}$; $\hat{V}_t(n)$ là số lượng tối thiểu cần thiết để sắp xếp $D_{tn} \cup D_{(t-1)n}$; và $\hat{W}_t(n)$ là số lượng tối thiểu cần thiết để sắp xếp $\bigcup_{0\le k\le t} D_{kn}$.

**► 18.** $[M20]$ Chứng minh rằng một mạng tìm phần tử trung vị của $2t - 1$ phần tử đòi hỏi ít nhất $(t - 1)\lceil \lg(t + 1)\rceil + \lceil \lg t\rceil$ mô-đun so sánh. [*Gợi ý:* Xem phép chứng minh của Định lý A.]

**19.** $[M22]$ Chứng minh rằng $\hat{U}_2(n) = 2n - 4$ và $\hat{V}_2(n) = 2n - 3$, với mọi $n \ge 2$.

**20.** $[24]$ Chứng minh rằng $\hat{V}_3(5) = 7$.

**21.** $[21]$ Đúng hay sai: Chèn thêm một bộ so sánh chuẩn tắc mới vào bất kỳ mạng sắp xếp chuẩn tắc nào cũng tạo ra một mạng sắp xếp chuẩn tắc khác.

**22.** $[M17]$ Gọi $\alpha$ là một mạng-$n$ bất kỳ, và gọi $x$ và $y$ là các véctơ-$n$.
- a) Chứng minh rằng $x \le y$ kéo theo $x\alpha \le y\alpha$.
- b) Chứng minh rằng $x \cdot y \le (x\alpha) \cdot (y\alpha)$, trong đó $x \cdot y$ ký hiệu tích vô hướng $x_1 y_1 + \cdots + x_n y_n$.

**23.** $[M18]$ Gọi $\alpha$ là một mạng-$n$. Chứng minh rằng tồn tại một hoán vị $p \in P_n$ sao cho $(p\alpha)_i = j$ khi và chỉ khi tồn tại các véctơ $x$ và $y$ thuộc $D_n$ sao cho $x$ phủ $y$, $(x\alpha)_i = 1$, $(y\alpha)_i = 0$ và $\zeta(y) = j$.

**► 24.** $[M21]$ (V. E. Alekseev.) Gọi $\alpha$ là một mạng-$n$, và với $1 \le k \le n$ đặt
$$l_k = \min\{(p\alpha)_k \mid p \in P_n\}, \qquad u_k = \max\{(p\alpha)_k \mid p \in P_n\}$$
lần lượt là cận dưới và cận trên của miền giá trị có thể xuất hiện trên đường $k$ của đầu ra. Gọi $l'_k$ và $u'_k$ được định nghĩa tương tự cho mạng $\alpha' = \alpha[i:j]$. Chứng minh rằng
$$l'_i = l_i \wedge l_j, \qquad l'_j \le l_i + l_j, \qquad u'_i \ge u_i + u_j - (n + 1), \qquad u'_j = u_i \vee u_j.$$
[*Gợi ý:* Với các véctơ $x$ và $y$ cho trước thuộc $D_n$ thỏa mãn $(x\alpha)_i = (y\alpha)_j = 0$, $\zeta(x) = l_i$, và $\zeta(y) = l_j$, hãy tìm một véctơ $z$ thuộc $D_n$ sao cho $(z\alpha')_j = 0$, $\zeta(z) \le l_i + l_j$.]

**25.** $[M30]$ Gọi $l_k$ và $u_k$ như được định nghĩa trong bài tập 24. Chứng minh rằng mọi số nguyên nằm giữa $l_k$ và $u_k$ (kể cả hai đầu mút) đều thuộc tập hợp $\{(p\alpha)_k \mid p \in P_n\}$.

**26.** $[M24]$ (R. W. Floyd.) Gọi $\alpha$ là một mạng-$n$. Chứng minh rằng ta có thể xác định được tập hợp $D_n\alpha = \{x\alpha \mid x \in D_n\}$ từ tập hợp $P_n\alpha = \{p\alpha \mid p \in P_n\}$; ngược lại, $P_n\alpha$ cũng có thể được xác định từ $D_n\alpha$.

**► 27.** $[M20]$ Gọi $x$ và $y$ là các véctơ, và giả sử $x\alpha$ cùng $y\alpha$ đã được sắp xếp. Chứng minh rằng $(x\alpha)_i \le (y\alpha)_j$ khi và chỉ khi, với mọi cách chọn $j$ phần tử từ $y$, ta đều có thể chọn ra $i$ phần tử từ $x$ sao cho mỗi phần tử được chọn từ $x$ đều $\le$ một phần tử nào đó được chọn từ $y$. Hãy sử dụng nguyên lý này để chứng minh rằng *nếu ta sắp xếp các hàng của một ma trận bất kỳ, sau đó sắp xếp các cột, thì các hàng vẫn sẽ giữ nguyên thứ tự đã sắp xếp.*

<!-- [Vol. 3 | Book Page 239 | PDF Page 250] -->

**► 28.** $[M20]$ Sơ đồ dưới đây minh họa sự kiện là chúng ta có thể viết ra một cách có hệ thống các công thức cho nội dung của tất cả các đường trong một mạng sắp xếp theo các đầu vào:

![Công thức cho nội dung của tất cả các đường trong một mạng sắp xếp](../../assets/vol3/fig_p239_ex28_network_formulas.png)

Sử dụng các luật giao hoán $x \wedge y = y \wedge x$, $x \vee y = y \vee x$, các luật kết hợp $x \wedge (y \wedge z) = (x \wedge y) \wedge z$, $x \vee (y \vee z) = (x \vee y) \vee z$, các luật phân phối $x \wedge (y \vee z) = (x \wedge y) \vee (x \wedge z)$, $x \vee (y \wedge z) = (x \vee y) \wedge (x \vee z)$, các luật hấp thụ $x \wedge (x \vee y) = x \vee (x \wedge y) = x$, và các luật lũy đẳng $x \wedge x = x \vee x = x$, ta có thể rút gọn các công thức ở bên phải của mạng này thành $(a \wedge b \wedge c \wedge d)$, $(a \wedge b \wedge c) \vee (a \wedge b \wedge d) \vee (a \wedge c \wedge d) \vee (b \wedge c \wedge d)$, $(a \wedge b) \vee (a \wedge c) \vee (a \wedge d) \vee (b \wedge c) \vee (b \wedge d) \vee (c \wedge d)$, và $a \vee b \vee c \vee d$, tương ứng.

Chứng minh rằng, trong trường hợp tổng quát, phần tử lớn thứ $t$ của $\{x_1, \ldots, x_n\}$ được cho bởi "hàm đối xứng sơ cấp"
$$\sigma_t(x_1, \ldots, x_n) = \bigvee \{x_{i_1} \wedge x_{i_2} \wedge \cdots \wedge x_{i_t} \mid 1 \le i_1 < i_2 < \cdots < i_t \le n\}.$$
[Có $\binom{n}{t}$ số hạng được kết nối với nhau bằng phép $\vee$. Như vậy, bài toán tìm mạng sắp xếp có chi phí tối thiểu tương đương với bài toán tính các hàm đối xứng sơ cấp với số mạch "và/hoặc" (and/or) tối thiểu, trong đó ở mỗi bước ta bắt buộc phải thay thế hai đại lượng $\phi$ và $\psi$ bằng $\phi \wedge \psi$ và $\phi \vee \psi$.]

**29.** $[M20]$ Cho biết $x_1 \le x_2 \le x_3$ và $y_1 \le y_2 \le y_3 \le y_4 \le y_5$, và $z_1 \le z_2 \le \cdots \le z_8$ là kết quả của việc trộn các phần tử $x$ với các phần tử $y$, hãy tìm công thức cho từng phần tử $z$ theo các phần tử $x$ và $y$, sử dụng các toán tử $\wedge$ và $\vee$.

**30.** $[HM24]$ Chứng minh rằng bất kỳ công thức nào liên quan đến $\wedge$ và $\vee$ cùng các biến độc lập $\{x_1, \ldots, x_n\}$ đều có thể được rút gọn bằng cách sử dụng các đồng nhất thức trong bài tập 28 về một dạng "chính tắc" (canonical) $\tau_1 \vee \tau_2 \vee \cdots \vee \tau_k$, trong đó $k \ge 1$, mỗi $\tau_i$ có dạng $\bigwedge \{x_j \mid j \text{ thuộc } S_i\}$ với $S_i$ là một tập hợp con của $\{1, 2, \ldots, n\}$, và không có tập $S_i$ nào nằm trong $S_j$ với $i \ne j$. Đồng thời chứng minh rằng hai dạng chính tắc như vậy bằng nhau với mọi $x_1, \ldots, x_n$ khi và chỉ khi chúng giống hệt nhau (không kể thứ tự).

**31.** $[M24]$ (R. Dedekind, 1897.) Gọi $\delta_n$ là số lượng dạng chính tắc phân biệt trên $x_1, \ldots, x_n$ theo nghĩa của bài tập 30. Như vậy $\delta_1 = 1$, $\delta_2 = 4$, và $\delta_3 = 18$. Hỏi $\delta_4$ bằng bao nhiêu?

**32.** $[M28]$ (M. W. Green.) Đặt $G_1 = \{00, 01, 11\}$, và gọi $G_{t+1}$ là tập hợp tất cả các xâu $\theta\phi\psi\omega$ sao cho $\theta$, $\phi$, $\psi$, $\omega$ có độ dài $2^{t-1}$ và $\theta\phi$, $\psi\omega$, $\theta\psi$, cùng $\phi\omega$ đều thuộc $G_t$. Gọi $\alpha$ là mạng bao gồm bốn mức đầu tiên của bộ sắp xếp 16 phần tử được chỉ ra trong Hình 49. Chỉ ra rằng $D_{16}\alpha = G_4$, và chứng minh rằng nó có đúng $\delta_4 + 2$ phần tử. (Xem bài tập 31.)

**► 33.** $[M22]$ Không phải tất cả $\delta_n$ hàm của $\langle x_1, \ldots, x_n\rangle$ trong bài tập 31 đều có thể xuất hiện trong các mạng bộ so sánh. Thực tế, hãy chứng minh rằng hàm $(x_1 \wedge x_2) \vee (x_2 \wedge x_3) \vee (x_3 \wedge x_4)$ không thể xuất hiện làm một đầu ra của bất kỳ mạng bộ so sánh nào trên $\langle x_1, \ldots, x_n\rangle$.

**34.** $[23]$ Mạng dưới đây có phải là một mạng sắp xếp hay không?

![Mạng của Bài tập 34](../../assets/vol3/fig_p239_ex34_network.png)

<!-- [Vol. 3 | Book Page 240 | PDF Page 251] -->

**35.** $[20]$ Chứng minh rằng bất kỳ mạng sắp xếp chuẩn tắc nào cũng phải chứa mỗi bộ so sánh *kề nhau* $[i:i+1]$, với $1 \le i < n$, ít nhất một lần.

**► 36.** $[22]$ Mạng của Hình 47 chỉ bao gồm các phép so sánh kề nhau $[i:i+1]$; ta hãy gọi một mạng như vậy là *nguyên thủy* (primitive).
- a) Chứng minh rằng một mạng sắp xếp nguyên thủy cho $n$ phần tử phải có ít nhất $\binom{n}{2}$ bộ so sánh. [*Gợi ý:* Hãy xét các nghịch thế của một hoán vị.]
- b) (R. W. Floyd, 1964.) Gọi $\alpha$ là một mạng nguyên thủy cho $n$ phần tử, và gọi $x$ là một véctơ sao cho $(x\alpha)_i > (x\alpha)_j$ với $i < j$ nào đó. Chứng minh rằng $(y\alpha)_i > (y\alpha)_j$, trong đó $y$ là véctơ $\langle n, n - 1, \ldots, 1\rangle$.
- c) Như một hệ quả của (b), một mạng nguyên thủy là một mạng sắp xếp khi và chỉ khi nó sắp xếp được véctơ duy nhất $\langle n, n - 1, \ldots, 1\rangle$.

**37.** $[M22]$ *Sắp xếp chuyển vị lẻ-chẵn* (odd-even transposition sort) cho $n$ số, $n \ge 3$, là một mạng sâu $n$ mức với $\frac{1}{2}n(n - 1)$ bộ so sánh, được bố trí theo hình viên gạch xây như trong Hình 58. (Khi $n$ chẵn, có hai khả năng.) Một phép sắp xếp như vậy đặc biệt dễ hiện thực hóa bằng phần cứng, bởi vì chỉ có hai loại hành động được thực hiện luân phiên nhau. Chứng minh rằng một mạng như vậy, trên thực tế, là một mạng sắp xếp hợp lệ. [*Gợi ý:* Xem bài tập 36.]

![Hình 58. Sắp xếp chuyển vị lẻ-chẵn.](../../assets/vol3/fig_58_odd_even_transposition_sort.png)

**Hình 58.** Sắp xếp chuyển vị lẻ-chẵn.

**► 38.** $[43]$ Đặt $N = \binom{n}{2}$. Hãy tìm một tương ứng một-một giữa các bảng Young (Young tableaux) có hình dạng $(n - 1, n - 2, \ldots, 1)$ và các mạng sắp xếp nguyên thủy $[i_1:i_1+1]\ldots[i_N:i_N+1]$. [Do đó, theo Định lý 5.1.4H, có đúng
$$\frac{N!}{1^{n-1}\,3^{n-2}\,5^{n-3}\ldots(2n - 3)^1}$$
mạng sắp xếp như vậy.] *Gợi ý:* Bài tập 36(c) chỉ ra rằng các mạng nguyên thủy không có bộ so sánh dư thừa tương ứng với các đường đi từ $1\,2\ldots n$ đến $n\ldots 2\,1$ trong các khối đa diện giống như Hình 1 ở Mục 5.1.1.

**39.** $[25]$ Giả sử rằng một mạng bộ so sánh nguyên thủy trên $n$ đường được biết là sắp xếp đúng đầu vào duy nhất $1\,0\,1\,0\ldots 1\,0$. (Xem bài tập 36; giả sử rằng $n$ chẵn.) Chỉ ra rằng " một phần ba ở giữa" của nó, bao gồm tất cả các bộ so sánh chỉ liên quan đến các đường từ $\lceil n/3\rceil$ đến $\lceil 2n/3\rceil$ (kể cả hai đầu mút), sẽ sắp xếp đúng *mọi* đầu vào.

**40.** $[HM44]$ Các bộ so sánh $[i_1:i_1+1][i_2:i_2+1]\ldots[i_r:i_r+1]$ được chọn ngẫu nhiên, với mỗi giá trị của $i_k \in \{1, 2, \ldots, n - 1\}$ có xác suất ngang nhau; quá trình dừng lại khi mạng chứa một cấu hình sắp xếp nổi bọt giống như của Hình 47 làm một mạng con. Chứng minh rằng $r \le 4n^2 + \sqrt{n}\lg n$, ngoại trừ với xác suất $O(n^{-1000})$.

**41.** $[M47]$ Các bộ so sánh $[i_1:j_1][i_2:j_2]\ldots[i_r:j_r]$ được chọn ngẫu nhiên, với mỗi lựa chọn *không dư thừa* $1 \le i_k < j_k \le n$ có xác suất ngang nhau; quá trình dừng lại khi thu được một mạng sắp xếp. Hãy ước lượng giá trị kỳ vọng của $r$; liệu nó có phải là $O(n^{1+\epsilon})$ với mọi $\epsilon > 0$ hay không?

**► 42.** $[25]$ (D. Van Voorhis.) Chứng minh rằng $\hat{S}(n) \ge \hat{S}(n - 1) + \lceil \lg n\rceil$.

<!-- [Vol. 3 | Book Page 241 | PDF Page 252] -->

**43.** $[48]$ Hãy tìm một mạng trộn $(m, n)$ có ít hơn $C(m, n)$ bộ so sánh, hoặc chứng minh rằng không tồn tại mạng như vậy.

**44.** $[50]$ Tìm giá trị chính xác của $\hat{S}(n)$ với một $n > 8$ nào đó.

**45.** $[M20]$ Chứng minh rằng bất kỳ mạng trộn $(1, n)$ nào không có phân nhánh đa ngõ ra đều phải có ít nhất $\lceil \lg(n + 1)\rceil$ mức trễ.

**► 46.** $[30]$ (M. Aigner.) Chỉ ra rằng số tầng tối thiểu cần thiết để trộn $m$ phần tử với $n$ phần tử, sử dụng bất kỳ thuật toán nào thực hiện các phép so sánh rời nhau đồng thời như trong bài tập 6, là ít nhất $\lceil \lg(m + n)\rceil$; do đó mạng trộn bitonic có độ trễ tối ưu.

**47.** $[47]$ Liệu hàm $T(n)$ của bài tập 6 có thực sự nhỏ hơn $\hat{T}(n)$ với một $n$ nào đó hay không?

**► 48.** $[26]$ Chúng ta có thể giải thích các mạng sắp xếp theo một cách khác, bằng cách để mỗi đường mang một đa tập hợp gồm $m$ số thay vì một số duy nhất; dưới cách giải thích này, thao tác $[i:j]$ thay thế $x_i$ và $x_j$ tương ứng bằng $x_i \mathbin{\bar{\wedge}} x_j$ và $x_i \mathbin{\underline{\vee}} x_j$, tức là $m$ số nhỏ nhất và $m$ số lớn nhất trong tổng số $2m$ số của $x_i \uplus x_j$. (Ví dụ, sơ đồ

![Cách giải thích mạng đa tập hợp](../../assets/vol3/fig_p241_ex48_multiset_network.png)

minh họa cách giải thích này khi $m = 2$; mỗi bộ so sánh trộn các đầu vào của nó rồi tách nửa dưới khỏi nửa trên.)

Nếu $a$ và $b$ là các đa tập hợp có $m$ số mỗi tập, ta nói rằng $a \ll b$ khi và chỉ khi $a \mathbin{\bar{\wedge}} b = a$ (tương đương với $a \mathbin{\underline{\vee}} b = b$; phần tử lớn nhất của $a$ nhỏ hơn hoặc bằng phần tử nhỏ nhất của $b$). Như vậy $a \mathbin{\bar{\wedge}} b \ll a \mathbin{\underline{\vee}} b$.

Gọi $\alpha$ là một mạng-$n$, và gọi $x = \langle x_1, \ldots, x_n\rangle$ là một véctơ trong đó mỗi $x_i$ là một đa tập hợp gồm $m$ phần tử. Chứng minh rằng nếu $(x\alpha)_i$ không thỏa mãn $\ll (x\alpha)_j$ theo cách giải thích ở trên, thì tồn tại một véctơ $y$ thuộc $D_n$ sao cho $(y\alpha)_i = 1$ và $(y\alpha)_j = 0$. [Hệ quả là, một mạng sắp xếp cho $n$ phần tử sẽ trở thành một mạng sắp xếp cho $mn$ phần tử nếu ta thay thế các phép so sánh bằng các phép trộn cỡ $m$. Hình 59 cho thấy một bộ sắp xếp 8 phần tử được xây dựng từ một bộ sắp xếp 4 phần tử bằng cách sử dụng nhận xét này.]

![Hình 59. Một bộ sắp xếp 8 phần tử được xây dựng từ một bộ sắp xếp 4 phần tử, bằng cách sử dụng cách giải thích trộn.](../../assets/vol3/fig_59_8_sorter_from_4_sorter.png)

**Hình 59.** Một bộ sắp xếp 8 phần tử được xây dựng từ một bộ sắp xếp 4 phần tử, bằng cách sử dụng cách giải thích trộn.

**49.** $[M23]$ Chỉ ra rằng, theo ký hiệu của bài tập 48, $(x \mathbin{\bar{\wedge}} y) \mathbin{\bar{\wedge}} z = x \mathbin{\bar{\wedge}} (y \mathbin{\bar{\wedge}} z)$ và $(x \mathbin{\underline{\vee}} y) \mathbin{\underline{\vee}} z = x \mathbin{\underline{\vee}} (y \mathbin{\underline{\vee}} z)$; tuy nhiên $(x \mathbin{\underline{\vee}} y) \mathbin{\bar{\wedge}} z$ *không* phải lúc nào cũng bằng $(x \mathbin{\bar{\wedge}} z) \mathbin{\underline{\vee}} (y \mathbin{\bar{\wedge}} z)$, và $(x \mathbin{\bar{\wedge}} y) \mathbin{\underline{\vee}} (x \mathbin{\bar{\wedge}} z) \mathbin{\underline{\vee}} (y \mathbin{\bar{\wedge}} z)$ *không* phải lúc nào cũng bằng $m$ phần tử ở giữa của $x \uplus y \uplus z$. Hãy tìm một công thức đúng, theo $x$, $y$, $z$ và các phép toán $\bar{\wedge}$ cùng $\underline{\vee}$, cho những phần tử ở giữa đó.

<!-- [Vol. 3 | Book Page 242 | PDF Page 253] -->

**50.** $[HM46]$ Khảo sát các tính chất của hai phép toán $\bar{\wedge}$ và $\underline{\vee}$ được định nghĩa trong bài tập 48. Liệu có thể đặc trưng hóa tất cả các đồng nhất thức trong đại số này theo một cách đẹp đẽ nào đó, hoặc suy ra tất cả chúng từ một tập hợp hữu hạn các đồng nhất thức hay không? Về phương diện này, những đồng nhất thức như $x \mathbin{\bar{\wedge}} x \mathbin{\bar{\wedge}} x = x \mathbin{\bar{\wedge}} x$, hoặc $x \mathbin{\bar{\wedge}} \bigl(x \mathbin{\underline{\vee}} \bigl(x \mathbin{\bar{\wedge}} (x \mathbin{\underline{\vee}} y)\bigr)\bigr) = x \mathbin{\bar{\wedge}} (x \mathbin{\underline{\vee}} y)$, vốn chỉ đúng với $m \le 2$, là tương đối ít thú vị; hãy chỉ xét những đồng nhất thức đúng với mọi $m$.

**► 51.** $[M25]$ (R. L. Graham.) Bộ so sánh $[i:j]$ được gọi là *dư thừa* (redundant) trong mạng $\alpha_1[i:j]\alpha_2$ nếu hoặc $(x\alpha_1)_i \le (x\alpha_1)_j$ với mọi véctơ $x$, hoặc $(x\alpha_1)_i \ge (x\alpha_1)_j$ với mọi véctơ $x$. Chứng minh rằng nếu $\alpha$ là một mạng có $r$ bộ so sánh không dư thừa, thì có ít nhất $r$ cặp có thứ tự $(i, j)$ phân biệt gồm các chỉ số phân biệt sao cho $(x\alpha)_i \le (x\alpha)_j$ với mọi véctơ $x$. (Hệ quả là, một mạng không có bộ so sánh dư thừa chứa nhiều nhất $\binom{n}{2}$ mô-đun.)

![Hình 61. Một họ các mạng mà khả năng sắp xếp của chúng rất khó kiểm chứng, được minh họa cho m = 3 và n = 5. (Xem bài tập 52.)](../../assets/vol3/fig_61_rabin_co_np_network.png)

**Hình 61.** Một họ các mạng mà khả năng sắp xếp của chúng rất khó kiểm chứng, được minh họa cho $m = 3$ và $n = 5$. (Xem bài tập 52.)

**► 52.** $[32]$ (M. O. Rabin, 1980.) Chứng minh rằng về bản chất rất khó để quyết định trong trường hợp tổng quát xem một dãy các bộ so sánh có xác định một mạng sắp xếp hay không, bằng cách xét các mạng có dạng được phác họa trong Hình 61. Để thuận tiện, ta đánh số các đầu vào từ $x_0$ đến $x_N$, trong đó $N = 2mn + m + 2n$; các số nguyên dương $m$ và $n$ là các tham số. Các bộ so sánh đầu tiên là $[j:j+2nk]$ với $1 \le j \le 2n$ và $1 \le k \le m$. Tiếp theo ta có $[2j-1:2j][0:2j]$ với $1 \le j \le n$, song song với một mạng con đặc biệt chỉ sử dụng các chỉ số $> 2n$. Kế đến ta so sánh $[0:2mn+2n+j]$ với $1 \le j \le m$. Và cuối cùng là một mạng sắp xếp hoàn chỉnh cho $\langle x_1, \ldots, x_N\rangle$, theo sau bởi $[0:1][1:2]\ldots[N-t-1:N-t]$, trong đó $t = mn + n + 1$.
- a) Hãy mô tả tất cả các đầu vào $\langle x_0, x_1, \ldots, x_N\rangle$ *không* được sắp xếp bởi một mạng như vậy, theo hành vi của mạng con đặc biệt.
- b) Cho trước một tập hợp các mệnh đề (clauses) chẳng hạn như $(y_1 \vee y_2 \vee \bar{y}_3) \wedge (\bar{y}_2 \vee y_3 \vee \bar{y}_4) \wedge \ldots$, hãy giải thích cách xây dựng một mạng con đặc biệt sao cho Hình 61 sắp xếp đúng mọi đầu vào khi và chỉ khi các mệnh đề đó là không thỏa được (unsatisfiable). [Do đó, tác vụ quyết định xem một dãy bộ so sánh có tạo thành một mạng sắp xếp hay không là đồng-NP-đầy đủ (co-NP-complete), theo nghĩa của Mục 7.9.]

<!-- [Vol. 3 | Book Page 243 | PDF Page 254] -->

**53.** $[30]$ (*Các mạng sắp xếp tuần hoàn.*) Hai mạng-16 dưới đây minh họa các phép dựng đệ quy tổng quát của các mạng $t$ mức cho $n = 2^t$ trong trường hợp $t = 4$:

![Các mạng-16 tuần hoàn](../../assets/vol3/fig_p243_ex53_periodic_networks.png)

Nếu ta đánh số các đường đầu vào từ $0$ đến $2^t - 1$, thì mức thứ $l$ trong trường hợp (a) có các bộ so sánh $[i:j]$ trong đó $i \bmod 2^{t+1-l} < 2^{t-l}$ và $j = i \oplus (2^{t+1-l} - 1)$; có tổng cộng $t2^{t-1}$ bộ so sánh, giống như trong phép trộn bitonic. Trong trường hợp (b), các bộ so sánh ở mức đầu tiên là $[2j:2j+1]$ với $0 \le j < 2^{t-1}$, và các bộ so sánh ở mức thứ $l$ với $2 \le l \le t$ là $[2j+1:2j+2^{t+1-l}]$ với $0 \le j < 2^{t-1} - 2^{t-l}$; có tổng cộng $(t - 1)2^{t-1} + 1$ bộ so sánh, giống như trong phép trộn lẻ-chẵn.

Nếu các số đầu vào có thứ tự-$2^k$ ($2^k$-ordered) theo nghĩa của Định lý 5.2.1H, với một $k \ge 1$ nào đó, hãy chứng minh rằng cả hai mạng đều cho ra các đầu ra có thứ tự-$2^{k-1}$. Do đó ta có thể sắp xếp $2^t$ số bằng cách cho chúng đi qua một trong hai mạng $t$ lần. [Khi $t$ lớn, các mạng sắp xếp này sử dụng số phép so sánh nhiều gấp khoảng hai lần so với Thuật toán 5.2.2M; nhưng tổng thời gian trễ thì bằng với trong Hình 57, và việc cài đặt đơn giản hơn bởi vì cùng một mạng được sử dụng lặp đi lặp lại.]

**54.** $[42]$ Nghiên cứu các tính chất của những mạng sắp xếp được tạo thành từ các mô-đun sắp xếp $m$ phần tử ($m$-sorter) thay vì các bộ sắp xếp 2 phần tử. (Ví dụ, G. Shapiro đã xây dựng mạng

![Mạng 16 phần tử của Shapiro từ các bộ sắp xếp 4 phần tử](../../assets/vol3/fig_p243_ex54_shapiro_4_sorters.png)

sắp xếp 16 phần tử bằng cách sử dụng mười bốn bộ sắp xếp 4 phần tử. Đây đã phải là kết quả tốt nhất có thể chưa? Chứng minh rằng $m^2$ phần tử có thể được sắp xếp với nhiều nhất 16 mức gồm các bộ sắp xếp $m$ phần tử, khi $m$ đủ lớn.)

**55.** $[23]$ Một *mạng hoán vị* (permutation network) là một dãy các mô-đun $[i_1:j_1]\ldots[i_r:j_r]$ trong đó mỗi mô-đun $[i:j]$ có thể được thiết lập bởi các tín hiệu điều khiển bên ngoài để cho phép các đầu vào của nó đi qua không đổi hoặc để chuyển mạch $x_i$ và $x_j$ (không phụ thuộc vào giá trị của $x_i$ và $x_j$), và sao cho mọi hoán vị

<!-- [Vol. 3 | Book Page 244 | PDF Page 255] -->

của các đầu vào đều có thể đạt được trên các đường đầu ra bằng một cách thiết lập nào đó của các mô-đun. Mọi mạng sắp xếp rõ ràng đều là một mạng hoán vị, nhưng điều ngược lại thì không đúng: Hãy tìm một mạng hoán vị cho năm phần tử mà chỉ có tám mô-đun.

**► 56.** $[25]$ Giả sử véctơ bit $x \in D_n$ chưa được sắp xếp. Chỉ ra rằng tồn tại một mạng-$n$ chuẩn tắc $\alpha_x$ không sắp xếp được $x$, mặc dù nó sắp xếp được tất cả các phần tử khác của $D_n$.

**57.** $[M35]$ *Phép trộn chẵn-lẻ* (even-odd merge) tương tự như phép trộn lẻ-chẵn của Batcher, ngoại trừ việc khi $mn > 2$, nó trộn đệ quy dãy $\langle x_{m \bmod 2 + 1}, \ldots, x_{m-3}, x_{m-1}\rangle$ với $\langle y_1, y_3, \ldots, y_{2\lceil n/2\rceil - 1}\rangle$ và $\langle x_{(m+1) \bmod 2 + 1}, \ldots, x_{m-2}, x_m\rangle$ với $\langle y_2, y_4, \ldots, y_{2\lfloor n/2\rfloor}\rangle$ trước khi thực hiện một tập hợp gồm $\lceil m/2\rceil + \lceil n/2\rceil - 1$ phép so sánh-đổi chỗ tương tự như (1). Chỉ ra rằng phép trộn chẵn-lẻ đạt được thời gian trễ tối ưu $\lceil \lg(m + n)\rceil$ của phép trộn bitonic, mà không thực hiện nhiều phép so sánh hơn phương pháp bitonic. Thực tế, hãy chứng minh rằng số phép so sánh $A(m, n)$ được thực hiện bởi phép trộn chẵn-lẻ thỏa mãn $C(m, n) \le A(m, n) < \frac{1}{2}(m + n)\lg\min(m, n) + m + \frac{3}{2}n$.

### BÀI TẬP — Bộ thứ hai

Các bài tập dưới đây đề cập đến một số loại câu hỏi tối ưu hóa khác nhau liên quan đến sắp xếp. Một vài bài toán đầu tiên dựa trên một sự tổng quát hóa "đa đầu đọc" (multihead) thú vị của sắp xếp nổi bọt, được khảo sát bởi P. N. Armstrong và R. J. Nelson ngay từ năm 1954. [Xem *Các bằng sáng chế Hoa Kỳ 3029413*, *3034102*.] Gọi $1 = h_1 < h_2 < \cdots < h_m = n$ là một dãy số nguyên tăng dần; ta sẽ gọi nó là một "dãy đầu đọc" (head sequence) có độ dài $m$ và độ trải (span) $n$, và ta sẽ dùng nó để định nghĩa một kiểu phương pháp sắp xếp đặc biệt. Việc sắp xếp các bản ghi $R_1 \ldots R_N$ diễn ra qua nhiều lượt (passes), và mỗi lượt bao gồm $N + n - 1$ bước. Ở bước $j$, với $j = 1 - n, 2 - n, \ldots, N - 1$, các bản ghi $R_{j+h[1]}, R_{j+h[2]}, \ldots, R_{j+h[m]}$ được kiểm tra và sắp xếp lại nếu cần thiết sao cho các khóa của chúng nằm theo đúng thứ tự. (Ta nói rằng $R_{j+h[1]}, \ldots, R_{j+h[m]}$ đang nằm "dưới các đầu đọc-ghi".) Khi $j + h[k]$ nhỏ hơn $1$ hoặc lớn hơn $N$, bản ghi $R_{j+h[k]}$ được bỏ qua không xét đến; về hiệu quả, các khóa $K_0, K_{-1}, K_{-2}, \ldots$ được coi như $-\infty$ và $K_{N+1}, K_{N+2}, \ldots$ được coi như $+\infty$. Do đó bước $j$ thực chất là tầm thường khi $j \le -h[m - 1]$ hoặc $j > N - h[2]$.)

Ví dụ, bảng dưới đây cho thấy một lượt của phép sắp xếp khi $m = 3$, $N = 9$, và $h_1 = 1$, $h_2 = 2$, $h_3 = 4$:
$$\begin{array}{lccccccccccccccc}
& K_{-2} & K_{-1} & K_0 & K_1 & K_2 & K_3 & K_4 & K_5 & K_6 & K_7 & K_8 & K_9 & K_{10} & K_{11} & K_{12} \\
j = -3 & \underline{\phantom{0}} & \underline{\phantom{0}} & & \underline{3} & 1 & 4 & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = -2 & & \underline{\phantom{0}} & \underline{\phantom{0}} & 3 & \underline{1} & 4 & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = -1 & & & \underline{\phantom{0}} & \underline{3} & 1 & \underline{4} & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = 0 & & & & \underline{1} & \underline{3} & 4 & \underline{5} & 9 & 2 & 6 & 8 & 7 & & & \\
j = 1 & & & & 1 & \underline{3} & \underline{4} & 5 & \underline{9} & 2 & 6 & 8 & 7 & & & \\
j = 2 & & & & 1 & 3 & \underline{2} & \underline{4} & 9 & \underline{5} & 6 & 8 & 7 & & & \\
j = 3 & & & & 1 & 3 & 2 & \underline{4} & \underline{6} & 5 & \underline{9} & 8 & 7 & & & \\
j = 4 & & & & 1 & 3 & 2 & 4 & \underline{5} & \underline{6} & 9 & \underline{8} & 7 & & & \\
j = 5 & & & & 1 & 3 & 2 & 4 & 5 & \underline{6} & \underline{7} & 8 & \underline{9} & & & \\
j = 6 & & & & 1 & 3 & 2 & 4 & 5 & 6 & \underline{7} & \underline{8} & 9 & \underline{\phantom{0}} & & \\
j = 7 & & & & 1 & 3 & 2 & 4 & 5 & 6 & 7 & \underline{8} & \underline{9} & & \underline{\phantom{0}} & \\
j = 8 & & & & 1 & 3 & 2 & 4 & 5 & 6 & 7 & 8 & \underline{9} & \underline{\phantom{0}} & & \underline{\phantom{0}}
\end{array}$$
Khi $m = 2$, $h_1 = 1$, và $h_2 = 2$, phương pháp đa đầu đọc này rút gọn về sắp xếp nổi bọt (Thuật toán 5.2.2B).

<!-- [Vol. 3 | Book Page 245 | PDF Page 256] -->

**58.** $[21]$ (James Dugundji.) Chứng minh rằng nếu $h[k + 1] = h[k] + 1$ với một $k$ nào đó, $1 \le k < m$, thì bộ sắp xếp đa đầu đọc được định nghĩa ở trên rốt cuộc sẽ sắp xếp xong bất kỳ tệp đầu vào nào sau một số hữu hạn lượt. Nhưng nếu $h[k + 1] \ge h[k] + 2$ với mọi $1 \le k < m$, thì đầu vào có thể *không bao giờ* trở nên được sắp xếp.

**59.** $[30]$ (Armstrong và Nelson.) Cho biết $h[k + 1] \le h[k] + k$ với $1 \le k < m$, và $N \ge n - 1$, hãy chứng minh rằng $n - 1$ phần tử lớn nhất luôn luôn di chuyển đến đích cuối cùng của chúng ngay trong lượt đầu tiên. [*Gợi ý:* Sử dụng nguyên lý không-một; khi sắp xếp các số $0$ và $1$, với ít hơn $n$ số $1$, hãy chứng minh rằng không thể có chuyện tất cả các đầu đọc đều đang đọc số $1$ trừ khi tất cả các số $0$ đều nằm ở bên trái của các đầu đọc.]

Chứng minh rằng việc sắp xếp sẽ hoàn tất sau nhiều nhất $\lceil (N - 1)/(n - 1)\rceil$ lượt khi các đầu đọc thỏa mãn những điều kiện đã cho. Liệu có một tệp đầu vào nào đòi hỏi đến từng ấy lượt hay không?

**60.** $[26]$ Nếu $n = N$, hãy chứng minh rằng lượt đầu tiên có thể được đảm bảo sẽ đưa khóa nhỏ nhất về vị trí $R_1$ khi và chỉ khi $h[k + 1] \le 2h[k]$ với $1 \le k < m$.

**61.** $[34]$ (J. Hopcroft.) Một "bộ sắp xếp hoàn hảo" (perfect sorter) cho $N$ phần tử là một bộ sắp xếp đa đầu đọc với $N = n$ luôn hoàn thành chỉ trong một lượt. Bài tập 59 chứng minh rằng dãy $\langle h_1, h_2, h_3, h_4, \ldots, h_m\rangle = \bigl\langle 1, 2, 4, 7, \ldots, 1 + \binom{m}{2}\bigr\rangle$ mang lại một bộ sắp xếp hoàn hảo cho $N = \binom{m}{2} + 1$ phần tử, sử dụng $m = (\sqrt{8N - 7} + 1)/2$ đầu đọc. Ví dụ, dãy đầu đọc $\langle 1, 2, 4, 7, 11, 16, 22\rangle$ là một bộ sắp xếp hoàn hảo cho 22 phần tử.

Chứng minh rằng, trên thực tế, dãy đầu đọc $\langle 1, 2, 4, 7, 11, 16, 23\rangle$ là một bộ sắp xếp hoàn hảo cho 23 phần tử.

**62.** $[49]$ Nghiên cứu giá trị $N$ lớn nhất mà các bộ sắp xếp hoàn hảo $m$ đầu đọc tồn tại, khi cho trước $m$. Phải chăng $N = O(m^2)$?

**63.** $[23]$ (V. Pratt.) Khi mỗi đầu đọc $h_k$ nằm ở vị trí $2^{k-1}$ với $1 \le k \le m$, cần bao nhiêu lượt để sắp xếp dãy $z_1\,z_2\ldots z_{2^{m-1}}$ gồm các số $0$ và $1$ trong đó $z_j = 0$ khi và chỉ khi $j$ là một lũy thừa của $2$?

**64.** $[24]$ (*Sắp xếp đồng đều — Uniform sorting.*) Cây trong Hình 34 ở Mục 5.3.1 thực hiện phép so sánh $2:3$ ở cả hai nhánh tại mức 1, và tại mức 2 nó so sánh $1:3$ ở mỗi nhánh trừ khi phép so sánh đó là dư thừa. Tổng quát hơn, ta có thể xét lớp tất cả các thuật toán sắp xếp mà các phép so sánh của chúng đồng đều theo cách như vậy; giả sử rằng $M = \binom{N}{2}$ cặp $\{(a, b) \mid 1 \le a < b \le N\}$ đã được sắp xếp thành một dãy
$$(a_1, b_1),\, (a_2, b_2),\, \ldots,\, (a_M, b_M),$$
ta có thể lần lượt thực hiện từng phép so sánh $K_{a_1}:K_{b_1}$, $K_{a_2}:K_{b_2}$, $\ldots$ nào mà kết quả của nó chưa được biết từ trước. Mỗi cách sắp xếp trong số $M!$ cách sắp xếp của các cặp $(a, b)$ xác định một thuật toán sắp xếp đồng đều. Khái niệm sắp xếp đồng đều là của H. L. Beus [*JACM* **17** (1970), 482–495], người mà công trình của ông đã gợi ý cho một vài bài tập tiếp theo.

Thật thuận tiện khi định nghĩa sắp xếp đồng đều một cách hình thức bằng lý thuyết đồ thị. Gọi $G$ là đồ thị có hướng trên tập đỉnh $\{1, 2, \ldots, N\}$ ban đầu chưa có cung nào. Với $i = 1, 2, \ldots, M$, ta thêm các cung vào $G$ như sau:
- *Trường hợp 1.* $G$ chứa một đường đi từ $a_i$ đến $b_i$. Thêm cung $a_i \to b_i$ vào $G$.
- *Trường hợp 2.* $G$ chứa một đường đi từ $b_i$ đến $a_i$. Thêm cung $b_i \to a_i$ vào $G$.
- *Trường hợp 3.* $G$ không chứa đường đi nào từ $a_i$ đến $b_i$ hay từ $b_i$ đến $a_i$. So sánh $K_{a_i}:K_{b_i}$; sau đó thêm cung $a_i \to b_i$ vào $G$ nếu $K_{a_i} \le K_{b_i}$, hoặc thêm cung $b_i \to a_i$ nếu $K_{a_i} > K_{b_i}$.

Chúng ta chủ yếu quan tâm đến số lượng phép so sánh khóa được thực hiện bởi một thuật toán sắp xếp đồng đều, chứ không quan tâm đến cơ chế mà nhờ đó các phép so sánh dư thừa thực sự được tránh khỏi. Do đó đồ thị $G$ không cần phải được xây dựng một cách tường minh; nó được sử dụng ở đây đơn thuần chỉ để giúp định nghĩa khái niệm sắp xếp đồng đều.

<!-- [Vol. 3 | Book Page 246 | PDF Page 257] -->

Chúng ta cũng sẽ xét *sắp xếp đồng đều hạn chế* (restricted uniform sorting), trong đó chỉ những đường đi có độ dài 2 mới được tính đến trong các trường hợp 1, 2, và 3 ở trên. (Một thuật toán sắp xếp đồng đều hạn chế có thể thực hiện một số phép so sánh dư thừa, nhưng bài tập 65 chỉ ra rằng việc phân tích sẽ đơn giản hơn đôi chút trong trường hợp hạn chế.)

Chứng minh rằng thuật toán đồng đều hạn chế trùng với thuật toán đồng đều khi dãy các cặp được lấy theo thứ tự từ điển
$$(1, 2)(1, 3)(1, 4)\ldots(1, N)(2, 3)(2, 4)\ldots(2, N)\ldots(N - 1, N).$$
Thực tế, hãy chỉ ra rằng cả hai thuật toán đều tương đương với quicksort (Thuật toán 5.2.2Q) khi các khóa là phân biệt và khi các phép so sánh dư thừa của quicksort được loại bỏ như trong bài tập 5.2.2–24. (Bỏ qua thứ tự mà các phép so sánh thực sự được thực hiện trong quicksort; chỉ xét xem những cặp khóa nào được đem ra so sánh.)

**65.** $[M38]$ Cho trước một dãy cặp $(a_1, b_1)\ldots(a_M, b_M)$ như trong bài tập 64, gọi $c_i$ là số lượng cặp $(j, k)$ sao cho $j < k < i$ và $(a_i, b_i)$, $(a_j, b_j)$, $(a_k, b_k)$ tạo thành một tam giác.
- a) Chứng minh rằng số phép so sánh trung bình được thực hiện bởi thuật toán sắp xếp đồng đều hạn chế là $\sum_{i=1}^M 2/(c_i + 2)$.
- b) Sử dụng các kết quả của (a) và bài tập 64 để xác định số phép so sánh không dư thừa trung bình được thực hiện bởi quicksort.
- c) Dãy cặp sau đây được lấy cảm hứng từ (nhưng không tương đương với) sắp xếp trộn:
  $$(1, 2)(3, 4)(5, 6)\ldots(1, 3)(1, 4)(2, 3)(2, 4)(5, 7)\ldots(1, 5)(1, 6)(1, 7)(1, 8)(2, 5)\ldots$$
  Liệu phương pháp đồng đều dựa trên dãy này thực hiện trung bình nhiều hơn hay ít hơn số phép so sánh so với quicksort?

**66.** $[M29]$ Trong trường hợp xấu nhất, quicksort thực hiện $\binom{N}{2}$ phép so sánh. Có phải tất cả các thuật toán sắp xếp đồng đều hạn chế (theo nghĩa của bài tập 64) đều thực hiện $\binom{N}{2}$ phép so sánh trong trường hợp xấu nhất của chúng hay không?

**67.** $[M48]$ (H. L. Beus.) Liệu quicksort có đạt số phép so sánh trung bình tối thiểu, trên tất cả các thuật toán sắp xếp đồng đều (hạn chế) hay không?

**68.** $[25]$ Luận án Tiến sĩ "Electronic Data Sorting" (Sắp xếp dữ liệu điện tử) của Howard B. Demuth (Đại học Stanford, tháng 10 năm 1956) có lẽ là ấn phẩm đầu tiên bàn luận chi tiết về các câu hỏi liên quan đến độ phức tạp tính toán. Demuth đã xem xét một số mô hình trừu tượng cho các thiết bị sắp xếp, và thiết lập các cận dưới cùng cận trên cho thời gian thực thi trung bình và tối đa có thể đạt được với mỗi mô hình. Mô hình đơn giản nhất của ông, "bộ nhớ vòng không đảo chiều được" (circular nonreversible memory, Hình 60), là chủ đề của bài tập này.

![Hình 60. Một thiết bị mà chiến lược sắp xếp nổi bọt là tối ưu.](../../assets/vol3/fig_60_circular_nonreversible_memory.png)

**Hình 60.** Một thiết bị mà chiến lược sắp xếp nổi bọt là tối ưu.

<!-- [Vol. 3 | Book Page 247 | PDF Page 258] -->

Xét một cỗ máy sắp xếp $R_1\,R_2\ldots R_N$ qua một số lượt, trong đó mỗi lượt chứa $N + 1$ bước sau đây:
- *Bước 1.* Đặt $R \leftarrow R_1$. ($R$ là một thanh ghi bên trong máy.)
- *Bước $i$*, với $1 \le i \le N$. Hoặc (i) đặt $R_{i-1} \leftarrow R$, $R \leftarrow R_i$, hoặc (ii) đặt $R_{i-1} \leftarrow R_i$, giữ nguyên $R$ không đổi.
- *Bước $N + 1$.* Đặt $R_N \leftarrow R$.

Bài toán đặt ra là tìm một cách lựa chọn giữa hai phương án (i) và (ii) ở mỗi lần, nhằm cực tiểu hóa số lượt cần thiết để sắp xếp.

Chứng minh rằng kỹ thuật "sắp xếp nổi bọt" là tối ưu cho mô hình này. Nói cách khác, hãy chỉ ra rằng chiến lược chọn phương án (i) bất cứ khi nào $R \le R_i$ và chọn phương án (ii) bất cứ khi nào $R > R_i$ sẽ đạt được số lượt tối thiểu.

> *Kẻ nào dệt mạng lưới sẽ phải bàng hoàng bối rối.*
> — Ê-sai 19:9
