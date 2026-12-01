<!-- [Vol. 2 | Book Page 525 | PDF Page 537] -->

## \*4.7. THAO TÁC TRÊN CHUỖI LŨY THỪA

NẾU CHÚNG TA ĐƯỢC CHO hai chuỗi lũy thừa

$$U(z) = U_0 + U_1 z + U_2 z^2 + \cdots, \qquad V(z) = V_0 + V_1 z + V_2 z^2 + \cdots, \tag{1}$$

mà các hệ số của chúng thuộc về một trường, ta có thể lập tổng, tích, và đôi khi cả thương của chúng, để thu được những chuỗi lũy thừa mới. Một đa thức hiển nhiên là một trường hợp đặc biệt của một chuỗi lũy thừa, trong đó chỉ có hữu hạn số hạng.

Tất nhiên, chỉ một số lượng hữu hạn các số hạng có thể được biểu diễn và lưu trữ bên trong một máy tính, nên hoàn toàn hợp lý khi đặt câu hỏi liệu số học chuỗi lũy thừa có khả thi trên máy tính hay không; và nếu nó khả thi, thì điều gì làm cho nó khác biệt với số học đa thức? Câu trả lời là chúng ta chỉ làm việc với $N$ hệ số đầu tiên của chuỗi lũy thừa, trong đó $N$ là một tham số mà về nguyên tắc có thể lớn tùy ý; thay vì số học đa thức thông thường, về bản chất chúng ta đang thực hiện số học đa thức theo modulo $z^N$, và điều này thường dẫn đến một quan điểm có phần khác biệt. Hơn nữa, những phép toán đặc biệt như "đảo ngược" (reversion) có thể được thực hiện trên các chuỗi lũy thừa nhưng không thực hiện được trên các đa thức, bởi vì các đa thức không đóng kín dưới những phép toán đó.

Việc thao tác trên chuỗi lũy thừa có nhiều ứng dụng vào giải tích số, nhưng có lẽ công dụng lớn nhất của nó là việc xác định các khai triển tiệm cận (như chúng ta đã thấy trong Mục 1.2.11.3), hoặc việc tính toán các đại lượng được định nghĩa bởi những hàm sinh nhất định. Những ứng dụng vừa nêu sau làm cho người ta mong muốn tính toán các hệ số một cách chính xác, thay vì bằng số học dấu phẩy động. Tất cả các thuật toán trong mục này, trừ những ngoại lệ hiển nhiên, đều có thể được thực hiện bằng cách chỉ sử dụng các phép toán hữu tỉ, nên các kỹ thuật của Mục 4.5.1 có thể được dùng để thu được các kết quả chính xác khi mong muốn.

Việc tính $W(z) = U(z) \pm V(z)$ tất nhiên là tầm thường, bởi vì ta có $W_n = [z^n]W(z) = U_n \pm V_n$ với $n = 0, 1, 2, \dots\,$. Cũng rất dễ dàng để tính các hệ số của $W(z) = U(z)V(z)$, bằng cách sử dụng quy tắc tích chập quen thuộc

$$W_n = \sum_{k=0}^n U_k V_{n-k} = U_0 V_n + U_1 V_{n-1} + \cdots + U_n V_0. \tag{2}$$

Thương $W(z) = U(z)/V(z)$, khi $V_0 \ne 0$, có thể thu được bằng cách hoán đổi $U$ và $W$ trong (2); ta thu được quy tắc

$$\begin{aligned}
W_n &= \Biggl(U_n - \sum_{k=0}^{n-1} W_k V_{n-k}\Biggr) \Bigg/ V_0 \\
&= (U_n - W_0 V_n - W_1 V_{n-1} - \cdots - W_{n-1} V_1)/V_0.
\end{aligned} \tag{3}$$

Hệ thức truy hồi này cho các $W$ giúp ta dễ dàng xác định lần lượt $W_0, W_1, W_2, \dots$, mà không cần nhập vào $U_n$ và $V_n$ cho đến sau khi $W_{n-1}$ đã được tính xong. Một thuật toán thao tác chuỗi lũy thừa có tính chất đó theo truyền thống được gọi là *trực tuyến* (online); với một thuật toán trực tuyến, chúng ta có thể xác định $N$ hệ số $W_0, W_1, \dots, W_{N-1}$ của kết quả mà không cần biết trước $N$, nên về nguyên tắc ta có thể cho thuật toán chạy vô hạn định và tính toàn bộ chuỗi lũy thừa. Chúng ta cũng có thể cho chạy

<!-- [Vol. 2 | Book Page 526 | PDF Page 538] -->

một thuật toán trực tuyến cho đến khi bất kỳ điều kiện mong muốn nào được thỏa mãn. (Trái nghĩa với "trực tuyến" là "ngoại tuyến" — offline.)

Nếu các hệ số $U_k$ và $V_k$ là các số nguyên nhưng các $W_k$ thì không, hệ thức truy hồi (3) bao gồm việc tính toán với các phân số. Điều này có thể tránh được bằng cách tiếp cận thuần số nguyên được mô tả trong bài tập 2.

Bây giờ chúng ta hãy xét phép toán tính $W(z) = V(z)^\alpha$, trong đó $\alpha$ là một lũy thừa "tùy ý". Chẳng hạn, ta có thể tính căn bậc hai của $V(z)$ bằng cách lấy $\alpha = \frac{1}{2}$, hoặc ta có thể tìm $V(z)^{-10}$ hay thậm chí là $V(z)^\pi$. Nếu $V_m$ là hệ số khác không đầu tiên của $V(z)$, ta có

$$\begin{aligned}
V(z) &= V_m z^m \bigl(1 + (V_{m+1}/V_m)z + (V_{m+2}/V_m)z^2 + \cdots\bigr), \\
V(z)^\alpha &= V_m^\alpha z^{\alpha m} \bigl(1 + (V_{m+1}/V_m)z + (V_{m+2}/V_m)z^2 + \cdots\bigr)^\alpha.
\end{aligned} \tag{4}$$

Biểu thức này sẽ là một chuỗi lũy thừa khi và chỉ khi $\alpha m$ là một số nguyên không âm. Từ (4) ta có thể thấy rằng bài toán tính các lũy thừa tổng quát có thể được quy về trường hợp $V_0 = 1$; khi đó bài toán là tính các hệ số của

$$W(z) = (1 + V_1 z + V_2 z^2 + V_3 z^3 + \cdots)^\alpha. \tag{5}$$

Hiển nhiên $W_0 = 1^\alpha = 1$.

Cách hiển nhiên để tìm các hệ số của (5) là sử dụng định lý nhị thức, Công thức 1.2.9–(19), hoặc (nếu $\alpha$ là một số nguyên dương) thử bình phương liên tiếp như trong Mục 4.6.3. Nhưng Leonhard Euler đã khám phá ra một cách thức đơn giản hơn và hiệu quả hơn nhiều để thu được các lũy thừa của chuỗi lũy thừa [*Introductio in Analysin Infinitorum* **1** (1748), §76]: Nếu $W(z) = V(z)^\alpha$, bằng phép lấy đạo hàm ta có

$$W_1 + 2W_2 z + 3W_3 z^2 + \cdots = W'(z) = \alpha V(z)^{\alpha - 1} V'(z); \tag{6}$$

do đó

$$W'(z)V(z) = \alpha W(z)V'(z). \tag{7}$$

Nếu bây giờ ta đồng nhất các hệ số của $z^{n-1}$ trong (7), ta thấy rằng

$$\sum_{k=0}^n k W_k V_{n-k} = \alpha \sum_{k=0}^n (n - k) W_k V_{n-k}, \tag{8}$$

và điều này mang lại cho chúng ta một quy tắc tính toán hữu ích có hiệu lực với mọi $n \ge 1$:

$$\begin{aligned}
W_n &= \sum_{k=1}^n \biggl(\biggl(\frac{\alpha + 1}{n}\biggr)k - 1\biggr) V_k W_{n-k} \\
&= \bigl((\alpha + 1 - n)V_1 W_{n-1} + (2\alpha + 2 - n)V_2 W_{n-2} + \cdots + n\alpha V_n W_0\bigr)/n.
\end{aligned} \tag{9}$$

Phương trình (9) dẫn đến một thuật toán trực tuyến đơn giản mà qua đó ta có thể xác định lần lượt $W_1, W_2, \dots,$ sử dụng xấp xỉ $2n$ phép nhân để tính hệ số thứ $n$. Hãy lưu ý trường hợp đặc biệt $\alpha = -1$, trong đó (9) trở thành trường hợp đặc biệt $U(z) = V_0 = 1$ của (3).

Một kỹ thuật tương tự có thể được sử dụng để lập $f\bigl(V(z)\bigr)$ khi $f$ là một hàm bất kỳ thỏa mãn một phương trình vi phân đơn giản. (Chẳng hạn, xem bài tập 4.) Một "phương pháp chuỗi lũy thừa" tương đối trực tiếp thường được sử dụng để thu được

<!-- [Vol. 2 | Book Page 527 | PDF Page 539] -->

![Hình 17. Đảo ngược chuỗi lũy thừa bằng Thuật toán L.](../../assets/vol2/fig_04_17_power_series_reversion.png)

nghiệm của các phương trình vi phân; kỹ thuật này được giải thích trong hầu như mọi cuốn sách giáo khoa về phương trình vi phân.

### Đảo ngược chuỗi.

Phép biến đổi chuỗi lũy thừa có lẽ được quan tâm nhiều nhất được gọi là "đảo ngược chuỗi" (reversion of series). Bài toán này là giải phương trình

$$z = t + V_2 t^2 + V_3 t^3 + V_4 t^4 + \cdots \tag{10}$$

theo $t$, thu được các hệ số của chuỗi lũy thừa

$$t = z + W_2 z^2 + W_3 z^3 + W_4 z^4 + \cdots. \tag{11}$$

Nhiều cách thức thú vị để đạt được một sự đảo ngược như vậy đã được biết đến. Chúng ta có thể nói rằng phương pháp "cổ điển" là phương pháp dựa trên công thức nghịch đảo đáng kinh ngạc của Lagrange [*Mémoires Acad. Royale des Sciences et Belles-Lettres de Berlin* **24** (1768), 251–326], phát biểu rằng

$$W_n = \frac{1}{n}[t^{n-1}]\,(1 + V_2 t + V_3 t^2 + \cdots)^{-n}. \tag{12}$$

Chẳng hạn, ta có $(1 - t)^{-5} = \binom{4}{4} + \binom{5}{4}t + \binom{6}{4}t^2 + \cdots$; suy ra hệ số thứ năm, $W_5$, trong phép đảo ngược của $z = t - t^2$ bằng $\binom{8}{4}/5 = 14$. Kết quả này khớp với các công thức đếm cây nhị phân trong Mục 2.3.4.4.

Hệ thức (12), vốn có một phép chứng minh thuật toán đơn giản (xem bài tập 16), chỉ ra rằng chúng ta có thể đảo ngược chuỗi (10) nếu ta tính lần lượt các lũy thừa âm $(1 + V_2 t + V_3 t^2 + \cdots)^{-n}$ với $n = 1, 2, 3, \dots\,$. Một sự áp dụng trực tiếp ý tưởng này sẽ dẫn đến một thuật toán đảo ngược trực tuyến sử dụng xấp xỉ $N^3/2$ phép nhân để tìm $N$ hệ số, nhưng Công thức (9) giúp ta có thể chỉ làm việc với $n$ hệ số đầu tiên của $(1 + V_2 t + V_3 t^2 + \cdots)^{-n}$, thu được một thuật toán trực tuyến chỉ đòi hỏi khoảng $N^3/6$ phép nhân.

**Thuật toán L** (*Đảo ngược chuỗi lũy thừa kiểu Lagrange*). Thuật toán trực tuyến này nhận đầu vào là giá trị của $V_n$ trong (10) và xuất ra giá trị của $W_n$ trong (11), với $n = 2, 3, 4, \dots, N$. (Con số $N$ không cần phải được chỉ định trước; bất kỳ tiêu chuẩn dừng mong muốn nào cũng có thể được thay thế vào.)

- **L1.** [Khởi tạo.] Đặt $n \leftarrow 1$, $U_0 \leftarrow 1$. (Hệ thức
  $$(1 + V_2 t + V_3 t^2 + \cdots)^{-n} = U_0 + U_1 t + \cdots + U_{n-1} t^{n-1} + O(t^n) \tag{13}$$
  sẽ được duy trì xuyên suốt thuật toán này.)

<!-- [Vol. 2 | Book Page 528 | PDF Page 540] -->

- **L2.** [Nhập $V_n$.] Tăng $n$ thêm 1. Nếu $n > N$, thuật toán kết thúc; ngược lại nhập vào hệ số kế tiếp, $V_n$.
- **L3.** [Chia.] Đặt $U_k \leftarrow U_k - U_{k-1} V_2 - \cdots - U_1 V_k - U_0 V_{k+1}$, với $k = 1, 2, \dots, n - 2$ (theo thứ tự này); sau đó đặt
  $$U_{n-1} \leftarrow -2U_{n-2} V_2 - 3U_{n-3} V_3 - \cdots - (n - 1)U_1 V_{n-1} - nU_0 V_n.$$
  (Qua đó chúng ta đã chia $U(z)$ cho $V(z)/z$; xem (3) và (9).)
- **L4.** [Xuất $W_n$.] Xuất $U_{n-1}/n$ (chính là $W_n$) và quay lại bước L2. $\blacksquare$

Khi được áp dụng cho ví dụ $z = t - t^2$, Thuật toán L tính được

$$\begin{array}{crrrrrrrr}
n & V_n & U_0 & U_1 & U_2 & U_3 & U_4 & W_n \\
1 & 1 & 1 & & & & & 1 \\
2 & -1 & 1 & 2 & & & & 1 \\
3 & 0 & 1 & 3 & 6 & & & 2 \\
4 & 0 & 1 & 4 & 10 & 20 & & 5 \\
5 & 0 & 1 & 5 & 15 & 35 & 70 & 14
\end{array}$$

Bài tập 8 chỉ ra rằng một sự điều chỉnh nhỏ đối với Thuật toán L sẽ giải quyết được một bài toán tổng quát hơn đáng kể chỉ với một chút công sức tăng thêm.

Bây giờ chúng ta hãy xét việc giải phương trình

$$U_1 z + U_2 z^2 + U_3 z^3 + \cdots = t + V_2 t^2 + V_3 t^3 + \cdots \tag{14}$$

theo $t$, thu được các hệ số của chuỗi lũy thừa

$$t = W_1 z + W_2 z^2 + W_3 z^3 + W_4 z^4 + \cdots. \tag{15}$$

Công thức (10) là trường hợp đặc biệt $U_1 = 1$, $U_2 = U_3 = \cdots = 0$. Nếu $U_1 \ne 0$, ta có thể giả sử rằng $U_1 = 1$, nếu ta thay thế $z$ bằng $(U_1 z)$; nhưng chúng ta sẽ xét phương trình tổng quát (14), bởi vì $U_1$ có thể bằng không.

**Thuật toán T** (*Đảo ngược chuỗi lũy thừa tổng quát*). Thuật toán trực tuyến này nhận đầu vào là các giá trị của $U_n$ và $V_n$ trong (14) và xuất ra giá trị của $W_n$ trong (15), với $n = 1, 2, 3, \dots, N$. Một ma trận phụ trợ $T_{mn}$, $1 \le m \le n \le N$, được sử dụng trong các tính toán.

- **T1.** [Khởi tạo.] Đặt $n \leftarrow 1$. Cho hai đầu vào đầu tiên (cụ thể là $U_1$ và $V_1$) được lưu vào $T_{11}$ và $V_1$ tương ứng. (Ta phải có $V_1 = 1$.)
- **T2.** [Xuất $W_n$.] Xuất giá trị của $T_{1n}$ (chính là $W_n$).
- **T3.** [Nhập $U_n, V_n$.] Tăng $n$ thêm 1. Nếu $n > N$, thuật toán kết thúc; ngược lại lưu hai đầu vào kế tiếp (cụ thể là $U_n$ và $V_n$) vào $T_{1n}$ và $V_n$.
- **T4.** [Nhân.] Đặt
  $$T_{mn} \leftarrow T_{11} T_{m-1,n-1} + T_{12} T_{m-1,n-2} + \cdots + T_{1,n-m+1} T_{m-1,m-1}$$
  và $T_{1n} \leftarrow T_{1n} - V_m T_{mn}$, với $2 \le m \le n$. (Sau bước này ta có
  $$t^m = T_{mm} z^m + T_{m,m+1} z^{m+1} + \cdots + T_{mn} z^n + O(z^{n+1}), \tag{16}$$
  với $1 \le m \le n$. Dễ dàng kiểm chứng (16) bằng quy nạp với $m \ge 2$, và khi $m = 1$, ta có $U_n = T_{1n} + V_2 T_{2n} + \cdots + V_n T_{nn}$ theo (14) và (16).) Quay lại bước T2. $\blacksquare$

<!-- [Vol. 2 | Book Page 529 | PDF Page 541] -->

Phương trình (16) giải thích cơ chế của thuật toán này, vốn là của Henry C. Thacher, Jr. [*CACM* **9** (1966), 10–11]. Thời gian chạy về bản chất giống như Thuật toán L, nhưng đòi hỏi không gian lưu trữ nhiều hơn đáng kể. Một ví dụ của thuật toán này được tính toán chi tiết trong bài tập 9.

Một cách tiếp cận khác nữa cho việc đảo ngược chuỗi lũy thừa đã được đề xuất bởi R. P. Brent và H. T. Kung [*JACM* **25** (1978), 581–595], dựa trên thực tế là các thủ tục lặp tiêu chuẩn được sử dụng để tìm nghiệm của các phương trình trên trường số thực cũng có thể được áp dụng cho các phương trình trên các chuỗi lũy thừa. Cụ thể, chúng ta có thể xét phương pháp Newton để tính các xấp xỉ cho một số thực $t$ sao cho $f(t) = 0$, khi biết một hàm $f$ cư xử tốt ở gần $t$: Nếu $x$ là một xấp xỉ tốt cho $t$, thì $\phi(x) = x - f(x)/f'(x)$ sẽ còn tốt hơn nữa, bởi vì nếu ta viết $x = t + \epsilon$ thì ta có $f(x) = f(t) + \epsilon f'(t) + O(\epsilon^2)$, $f'(x) = f'(t) + O(\epsilon)$; hệ quả là $\phi(x) = t + \epsilon - \bigl(0 + \epsilon f'(t) + O(\epsilon^2)\bigr)/\bigl(f'(t) + O(\epsilon)\bigr) = t + O(\epsilon^2)$. Áp dụng ý tưởng này vào các chuỗi lũy thừa, hãy đặt $f(x) = V(x) - U(z)$, trong đó $U$ và $V$ là các chuỗi lũy thừa trong Công thức (14). Chúng ta muốn tìm chuỗi lũy thừa $t$ theo $z$ sao cho $f(t) = 0$. Gọi $x = W_1 z + \cdots + W_{n-1} z^{n-1} = t + O(z^n)$ là một "xấp xỉ" cho $t$ có cấp $n$; khi đó $\phi(x) = x - f(x)/f'(x)$ sẽ là một xấp xỉ có cấp $2n$, bởi vì các giả thiết của phương pháp Newton đều đúng đối với $f$ và $t$ này.

Nói cách khác, chúng ta có thể sử dụng thủ tục sau đây:

**Thuật toán N** (*Đảo ngược chuỗi lũy thừa tổng quát bằng phương pháp Newton*). Thuật toán "bán trực tuyến" (semi-online) này nhận đầu vào là các giá trị của $U_n$ và $V_n$ trong (14) với $2^k \le n < 2^{k+1}$ và sau đó xuất ra các giá trị của $W_n$ trong (15) với $2^k \le n < 2^{k+1}$, qua đó tạo ra các câu trả lời theo từng lô có kích thước $2^k$ mỗi lần, với $k = 0, 1, 2, \dots, K$.

- **N1.** [Khởi tạo.] Đặt $N \leftarrow 1$. (Ta sẽ có $N = 2^k$.) Nhập các hệ số đầu tiên $U_1$ và $V_1$ (trong đó $V_1 = 1$), và đặt $W_1 \leftarrow U_1$.
- **N2.** [Xuất.] Xuất $W_n$ với $N \le n < 2N$.
- **N3.** [Nhập.] Đặt $N \leftarrow 2N$. Nếu $N > 2^K$, thuật toán kết thúc; ngược lại nhập các giá trị $U_n$ và $V_n$ với $N \le n < 2N$.
- **N4.** [Bước Newton.] Sử dụng một thuật toán hợp thành chuỗi lũy thừa (xem bài tập 11) để tính các hệ số $Q_j$ và $R_j$ ($0 \le j < N$) trong các chuỗi lũy thừa
  $$\begin{aligned}
  U_1 z + \cdots + U_{2N-1} z^{2N-1} - V(W_1 z + \cdots + W_{N-1} z^{N-1}) \\
  &= R_0 z^N + R_1 z^{N+1} + \cdots + R_{N-1} z^{2N-1} + O(z^{2N}), \\
  V'(W_1 z + \cdots + W_{N-1} z^{N-1}) &= Q_0 + Q_1 z + \cdots + Q_{N-1} z^{N-1} + O(z^N),
  \end{aligned}$$
  trong đó $V(x) = x + V_2 x^2 + \cdots$ và $V'(x) = 1 + 2V_2 x + \cdots\,$. Sau đó đặt $W_N, \dots, W_{2N-1}$ bằng các hệ số trong chuỗi lũy thừa
  $$\frac{R_0 + R_1 z + \cdots + R_{N-1} z^{N-1}}{Q_0 + Q_1 z + \cdots + Q_{N-1} z^{N-1}} = W_N + \cdots + W_{2N-1} z^{N-1} + O(z^N)$$
  và quay lại bước N2. $\blacksquare$

<!-- [Vol. 2 | Book Page 530 | PDF Page 542] -->

Thời gian chạy của thuật toán này để thu được các hệ số cho đến $N = 2^K$ là $T(N)$, trong đó

$$T(2N) = T(N) + (\text{thời gian thực hiện bước N4}) + O(N). \tag{17}$$

Các thuật toán trực tiếp cho phép hợp thành và phép chia trong bước N4 sẽ mất cỡ $N^3$ bước, nên Thuật toán N sẽ chạy chậm hơn Thuật toán T. Tuy nhiên, Brent và Kung đã tìm ra một cách để thực hiện phép hợp thành chuỗi lũy thừa cần thiết với $O(N \log N)^{3/2}$ phép toán số học, và bài tập 6 cung cấp một thuật toán thậm chí còn nhanh hơn nữa cho phép chia; suy ra (17) chỉ ra rằng việc đảo ngược chuỗi lũy thừa có thể đạt được bằng cách chỉ thực hiện $O(N \log N)^{3/2}$ phép toán khi $N \to \infty$. (Mặt khác, hằng số tỉ lệ lại lớn đến mức $N$ phải thực sự lớn trước khi các Thuật toán L và T chịu thua phương pháp "tốc độ cao" này.)

*Ghi chú lịch sử:* J. N. Bramhall và M. A. Chapple đã công bố phương pháp $O(N^3)$ đầu tiên cho việc đảo ngược chuỗi lũy thừa trong *CACM* **4** (1961), 317–318, 503. Đó là một thuật toán ngoại tuyến về bản chất tương đương với phương pháp của bài tập 16, với thời gian chạy xấp xỉ bằng thời gian chạy của các Thuật toán L và T.

### Lặp chuỗi.

Nếu chúng ta muốn nghiên cứu hành vi của một quá trình lặp $x_n \leftarrow f(x_{n-1})$, ta quan tâm đến việc nghiên cứu phép hợp thành $n$ lần của một hàm cho trước $f$ với chính nó, cụ thể là $x_n = f\bigl(f(\dots f(x_0)\dots)\bigr)$. Hãy định nghĩa $f^{[0]}(x) = x$ và $f^{[n]}(x) = f\bigl(f^{[n-1]}(x)\bigr)$, sao cho

$$f^{[m+n]}(x) = f^{[m]}\bigl(f^{[n]}(x)\bigr) \tag{18}$$

với mọi số nguyên $m, n \ge 0$. Trong nhiều trường hợp, ký hiệu $f^{[n]}(x)$ cũng có nghĩa ngay cả khi $n$ là một số nguyên âm, cụ thể là nếu $f^{[n]}$ và $f^{[-n]}$ là các hàm ngược sao cho $x = f^{[n]}\bigl(f^{[-n]}(x)\bigr)$; nếu các hàm ngược là duy nhất, (18) đúng với *mọi* số nguyên $m$ và $n$. Phép đảo ngược chuỗi về bản chất là phép toán tìm chuỗi lũy thừa ngược $f^{[-1]}(x)$; chẳng hạn, các Công thức (10) và (11) về bản chất phát biểu rằng $z = V\bigl(W(z)\bigr)$ và rằng $t = W\bigl(V(t)\bigr)$, nên $W = V^{[-1]}$.

Giả sử chúng ta được cho hai chuỗi lũy thừa $V(z) = z + V_2 z^2 + \cdots$ và $W(z) = z + W_2 z^2 + \cdots$ sao cho $W = V^{[-1]}$. Gọi $u$ là một hằng số khác không bất kỳ, và xét hàm

$$U(z) = W\bigl(u V(z)\bigr). \tag{19}$$

Dễ thấy rằng $U\bigl(U(z)\bigr) = W\bigl(u^2 V(z)\bigr)$, và tổng quát là

$$U^{[n]}(z) = W\bigl(u^n V(z)\bigr) \tag{20}$$

với mọi số nguyên $n$. Do đó chúng ta có một biểu thức đơn giản cho hàm lặp thứ $n$ $U^{[n]}$, vốn có thể được tính với lượng công sức xấp xỉ như nhau cho mọi $n$. Hơn nữa, ta thậm chí có thể sử dụng (20) để định nghĩa $U^{[n]}$ cho các giá trị không nguyên của $n$; chẳng hạn, "hàm lặp nửa bước" $U^{[1/2]}$ là một hàm sao cho $U^{[1/2]}\bigl(U^{[1/2]}(z)\bigr) = U(z)$. (Có hai hàm $U^{[1/2]}$ như vậy, thu được bằng cách sử dụng $\sqrt{u}$ và $-\sqrt{u}$ làm giá trị của $u^{1/2}$ trong (20).)

Chúng ta đã thu được cục diện đơn giản trong (20) bằng cách bắt đầu với $V$ và $u$, rồi định nghĩa $U$. Nhưng trong thực tế chúng ta thường muốn đi theo chiều ngược lại: Bắt đầu với

<!-- [Vol. 2 | Book Page 531 | PDF Page 543] -->

một hàm cho trước $U$ nào đó, ta muốn tìm $V$ và $u$ sao cho (19) thỏa mãn, cụ thể là sao cho

$$V\bigl(U(z)\bigr) = u V(z). \tag{21}$$

Một hàm $V$ như vậy được gọi là *hàm Schröder* (Schröder function) của $U$, bởi vì nó đã được Ernst Schröder giới thiệu trong *Math. Annalen* **3** (1871), 296–322. Bây giờ chúng ta hãy xem xét bài toán tìm hàm Schröder $V(z) = z + V_2 z^2 + \cdots$ của một chuỗi lũy thừa cho trước $U = U_1 z + U_2 z^2 + \cdots\,$. Hiển nhiên $u = U_1$ nếu (21) phải được thỏa mãn.

Khai triển (21) với $u = U_1$ và đồng nhất các hệ số của $z$ dẫn đến một dãy các phương trình mở đầu bằng

$$\begin{aligned}
U_1^2 V_2 + U_2 &= U_1 V_2 \\
U_1^3 V_3 + 2U_1 U_2 V_2 + U_3 &= U_1 V_3 \\
U_1^4 V_4 + 3U_1^2 U_2 V_3 + 2U_1 U_3 V_2 + U_2^2 V_2 + U_4 &= U_1 V_4
\end{aligned}$$

và cứ thế tiếp tục. Hiển nhiên không có nghiệm khi $U_1 = 0$ (trừ trường hợp tầm thường $U_2 = U_3 = \cdots = 0$); ngược lại sẽ có một nghiệm duy nhất trừ phi $U_1$ là một căn đơn vị. Chúng ta hẳn đã có thể dự đoán rằng điều gì đó kỳ cục sẽ xảy ra khi $U_1^n = 1$, bởi vì Công thức (20) bảo chúng ta rằng $U^{[n]}(z) = z$ nếu hàm Schröder tồn tại trong trường hợp đó. Tạm thời chúng ta hãy giả sử rằng $U_1$ khác không và không phải là một căn đơn vị; khi đó hàm Schröder thực sự tồn tại, và câu hỏi tiếp theo là làm thế nào để tính nó mà không phải tốn quá nhiều công sức.

Thủ tục sau đây đã được đề xuất bởi R. P. Brent và J. F. Traub. Phương trình (21) dẫn đến các bài toán con có dạng tương tự nhưng phức tạp hơn, nên chúng ta tự đặt ra cho mình một nhiệm vụ tổng quát hơn mà các bài toán con của nó có cùng dạng: Hãy thử tìm $V(z) = V_0 + V_1 z + \cdots + V_{n-1} z^{n-1}$ sao cho

$$V\bigl(U(z)\bigr) = W(z)V(z) + S(z) + O(z^n), \tag{22}$$

khi biết $U(z)$, $W(z)$, $S(z)$, và $n$, trong đó $n$ là một lũy thừa của 2 và $U(0) = 0$. Nếu $n = 1$ ta chỉ đơn giản đặt $V_0 = S(0)/\bigl(1 - W(0)\bigr)$, với $V_0 = 1$ nếu $S(0) = 0$ và $W(0) = 1$. Hơn nữa, hoàn toàn có thể đi từ $n$ lên $2n$: Trước hết ta tìm $R(z)$ sao cho

$$V\bigl(U(z)\bigr) = W(z)V(z) + S(z) - z^n R(z) + O(z^{2n}). \tag{23}$$

Sau đó ta tính

$$\hat{W}(z) = W(z)\bigl(z/U(z)\bigr)^n + O(z^n), \qquad \hat{S}(z) = R(z)\bigl(z/U(z)\bigr)^n + O(z^n), \tag{24}$$

và tìm $\hat{V}(z) = V_n + V_{n+1} z + \cdots + V_{2n-1} z^{n-1}$ sao cho

$$\hat{V}\bigl(U(z)\bigr) = \hat{W}(z)\hat{V}(z) + \hat{S}(z) + O(z^n). \tag{25}$$

Từ đó suy ra rằng hàm $V^*(z) = V(z) + z^n \hat{V}(z)$ thỏa mãn

$$V^*\bigl(U(z)\bigr) = W(z)V^*(z) + S(z) + O(z^{2n}),$$

đúng như mong muốn.

Thời gian chạy $T(n)$ của thủ tục này thỏa mãn

$$T(2n) = 2T(n) + C(n), \tag{26}$$

<!-- [Vol. 2 | Book Page 532 | PDF Page 544] -->

trong đó $C(n)$ là thời gian để tính $R(z)$, $\hat{W}(z)$, và $\hat{S}(z)$. Hàm $C(n)$ bị chi phối bởi thời gian tính $V\bigl(U(z)\bigr)$ theo modulo $z^{2n}$, và $C(n)$ có lẽ tăng nhanh hơn cỡ $n^{1+\epsilon}$; do đó nghiệm $T(n)$ của (26) sẽ có cỡ $C(n)$. Chẳng hạn, nếu $C(n) = cn^3$ ta có $T(n) \approx \frac{4}{3}cn^3$; hoặc nếu $C(n)$ là $O(n \log n)^{3/2}$ khi sử dụng phép hợp thành "nhanh", ta có $T(n) = O(n \log n)^{3/2}$.

Thủ tục gặp trục trặc khi $W(0) = 1$ và $S(0) \ne 0$, nên chúng ta cần khảo sát xem khi nào điều này có thể xảy ra. Dễ dàng chứng minh bằng quy nạp theo $n$ rằng việc giải (22) bằng phương pháp Brent–Traub kéo theo việc xét đúng $n$ bài toán con, trong đó hệ số của $V(z)$ ở vế phải nhận các giá trị tương ứng là $W(z)\bigl(z/U(z)\bigr)^j + O(z^n)$ với $0 \le j < n$ theo một thứ tự nào đó. Nếu $W(0) = U_1$ và nếu $U_1$ không phải là một căn đơn vị, do đó ta chỉ có $W(0) = 1$ khi $j = 1$; thủ tục sẽ chỉ thất bại trong trường hợp này nếu (22) không có nghiệm với $n = 2$.

Hệ quả là hàm Schröder cho $U$ có thể được tìm thấy bằng cách giải (22) với $n = 2, 4, 8, 16, \dots,$ cùng $W(z) = U_1$ và $S(z) = 0$, bất cứ khi nào $U_1$ khác không và không phải là một căn đơn vị.

Nếu $U_1 = 1$, không tồn tại hàm Schröder trừ phi $U(z) = z$. Nhưng Brent và Traub đã tìm ra một cách nhanh chóng để tính $U^{[n]}(z)$ ngay cả khi $U_1 = 1$, bằng cách sử dụng một hàm $V(z)$ sao cho

$$V\bigl(U(z)\bigr) = U'(z)V(z). \tag{27}$$

Nếu hai hàm $U(z)$ và $\hat{U}(z)$ cùng thỏa mãn (27), ứng với cùng một hàm $V$, thì dễ dàng kiểm tra được rằng hàm hợp của chúng $U\bigl(\hat{U}(z)\bigr)$ cũng thỏa mãn; do đó mọi hàm lặp của $U(z)$ đều là nghiệm của (27). Giả sử ta có $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ trong đó $k \ge 2$ và $U_k \ne 0$. Khi đó có thể chỉ ra rằng tồn tại duy nhất một chuỗi lũy thừa có dạng $V(z) = z^k + V_{k+1} z^{k+1} + V_{k+2} z^{k+2} + \cdots$ thỏa mãn (27). Ngược lại nếu một hàm $V(z)$ như vậy được cho trước, đồng thời $k \ge 2$ và $U_k$ được cho trước, thì tồn tại duy nhất một chuỗi lũy thừa có dạng $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ thỏa mãn (27). Hàm lặp mong muốn $U^{[n]}(z)$ chính là chuỗi lũy thừa duy nhất $P(z)$ thỏa mãn

$$V\bigl(P(z)\bigr) = P'(z)V(z) \tag{28}$$

sao cho $P(z) = z + nU_k z^k + \cdots\,$. Cả $V(z)$ lẫn $P(z)$ đều có thể được tìm thấy bằng những thuật toán thích hợp (xem bài tập 14).

Nếu $U_1$ là một căn đơn vị bậc $k$, nhưng khác 1, thì cùng phương pháp đó có thể được áp dụng cho hàm $U^{[k]}(z) = z + \cdots$, và $U^{[k]}(z)$ có thể được tìm thấy từ $U(z)$ bằng cách thực hiện $l(k)$ phép toán hợp thành (xem Mục 4.6.3). Chúng ta cũng có thể xử lý trường hợp $U_1 = 0$: Nếu $U(z) = U_k z^k + U_{k+1} z^{k+1} + \cdots$ trong đó $k \ge 2$ và $U_k \ne 0$, ý tưởng là tìm một nghiệm cho phương trình $V\bigl(U(z)\bigr) = U_k V(z)^k$; khi đó

$$U^{[n]}(z) = V^{[-1]}\bigl(U_k^{[(k^n - 1)/(k - 1)]} V(z)^{k^n}\bigr). \tag{29}$$

Cuối cùng, nếu $U(z) = U_0 + U_1 z + \cdots$ trong đó $U_0 \ne 0$, hãy gọi $\alpha$ là một "điểm bất động" sao cho $U(\alpha) = \alpha$, và đặt

$$\hat{U}(z) = U(\alpha + z) - \alpha = z U'(\alpha) + z^2 U''(\alpha)/2! + \cdots; \tag{30}$$

<!-- [Vol. 2 | Book Page 533 | PDF Page 545] -->

khi đó $U^{[n]}(z) = \hat{U}^{[n]}(z - \alpha) + \alpha$. Các chi tiết sâu hơn có thể được tìm thấy trong bài báo của Brent và Traub [*SICOMP* **9** (1980), 54–66]. Hàm $V$ của (27) trước đó đã được xem xét bởi M. Kuczma, *Functional Equations in a Single Variable* (Warsaw: PWN–Polish Scientific, 1968), Bổ đề 9.4, và một cách ngầm ẩn bởi E. Jabotinsky vài năm trước đó (xem bài tập 23).

### Các hàm đại số.

Các hệ số của mỗi chuỗi lũy thừa $W(z)$ thỏa mãn một phương trình tổng quát có dạng

$$A_n(z)W(z)^n + \cdots + A_1(z)W(z) + A_0(z) = 0, \tag{31}$$

trong đó mỗi $A_i(z)$ là một đa thức, có thể được tính một cách hiệu quả bằng cách sử dụng các phương pháp của H. T. Kung và J. F. Traub; xem *JACM* **25** (1978), 245–260. Xem thêm D. V. Chudnovsky và G. V. Chudnovsky, *J. Complexity* **2** (1986), 271–294; **3** (1987), 1–25.

## BÀI TẬP

- **1.** $[M10]$ Nội dung chính đã giải thích cách chia $U(z)$ cho $V(z)$ khi $V_0 \ne 0$; phép chia nên được thực hiện như thế nào khi $V_0 = 0$?

- **2.** $[20]$ Nếu các hệ số của $U(z)$ và $V(z)$ là các số nguyên và $V_0 \ne 0$, hãy tìm một hệ thức truy hồi cho các số nguyên $V_0^{n+1} W_n$, trong đó $W_n$ được định nghĩa bởi (3). Bạn có thể sử dụng điều này như thế nào cho phép chia chuỗi lũy thừa?

- **3.** $[M15]$ Công thức (9) có cho kết quả đúng khi $\alpha = 0$ không? Khi $\alpha = 1$ thì sao?

- ► **4.** $[HM23]$ Chỉ ra rằng những sự điều chỉnh đơn giản đối với (9) có thể được sử dụng để tính $e^{V(z)}$ khi $V_0 = 0$, và $\ln V(z)$ khi $V_0 = 1$.

- **5.** $[M00]$ Điều gì xảy ra khi một chuỗi lũy thừa bị đảo ngược hai lần — tức là, nếu đầu ra của Thuật toán L hoặc T lại được đảo ngược một lần nữa?

- ► **6.** $[M21]$ (H. T. Kung.) Áp dụng phương pháp Newton vào việc tính $W(z) = 1/V(z)$, khi $V(0) \ne 0$, bằng cách tìm nghiệm chuỗi lũy thừa của phương trình $f(x) = 0$, trong đó $f(x) = x^{-1} - V(z)$.

- **7.** $[M23]$ Sử dụng công thức nghịch đảo Lagrange (12) để tìm một biểu thức đơn giản cho hệ số $W_n$ trong phép đảo ngược của $z = t - t^m$.

- ► **8.** $[M25]$ Nếu $W(z) = W_1 z + W_2 z^2 + W_3 z^3 + \cdots = G_1 t + G_2 t^2 + G_3 t^3 + \cdots = G(t)$, trong đó $z = V_1 t + V_2 t^2 + V_3 t^3 + \cdots$ và $V_1 \ne 0$, Lagrange đã chứng minh rằng
  $$W_n = \frac{1}{n}[t^{n-1}]\,G'(t)/(V_1 + V_2 t + V_3 t^2 + \cdots)^n.$$
  (Phương trình (12) là trường hợp đặc biệt $G_1 = V_1 = 1$, $G_2 = G_3 = \cdots = 0$.) Hãy mở rộng Thuật toán L sao cho nó thu được các hệ số $W_1, W_2, \dots$ trong tình huống tổng quát hơn này, mà không làm tăng đáng kể thời gian chạy của nó.

- **9.** $[11]$ Tìm các giá trị của $T_{mn}$ được tính bởi Thuật toán T khi nó xác định năm hệ số đầu tiên trong phép đảo ngược của $z = t - t^2$.

- **10.** $[M20]$ Cho biết $y = x^\alpha + a_1 x^{\alpha+1} + a_2 x^{\alpha+2} + \cdots$, $\alpha \ne 0$, hãy chỉ ra cách tính các hệ số trong khai triển $x = y^{1/\alpha} + b_2 y^{2/\alpha} + b_3 y^{3/\alpha} + \cdots\,$.

- ► **11.** $[M25]$ (*Hợp thành các chuỗi lũy thừa.*) Cho
  $$U(z) = U_0 + U_1 z + U_2 z^2 + \cdots \quad \text{và} \quad V(z) = V_1 z + V_2 z^2 + V_3 z^3 + \cdots.$$
  Hãy thiết kế một thuật toán tính $N$ hệ số đầu tiên của $U\bigl(V(z)\bigr)$.

<!-- [Vol. 2 | Book Page 534 | PDF Page 546] -->

- **12.** $[M20]$ Tìm một mối liên hệ giữa phép chia đa thức và phép chia chuỗi lũy thừa: Cho các đa thức $u(x)$ và $v(x)$ có bậc tương ứng là $m$ và $n$ trên một trường, hãy chỉ ra cách tìm các đa thức $q(x)$ và $r(x)$ sao cho $u(x) = q(x)v(x) + r(x)$ và $\deg(r) < n$, bằng cách chỉ sử dụng các phép toán trên chuỗi lũy thừa.

- **13.** $[M27]$ (*Xấp xỉ bằng hàm hữu tỉ.*) Đôi khi người ta mong muốn tìm các đa thức mà thương của chúng có cùng các số hạng đầu tiên với một chuỗi lũy thừa cho trước. Chẳng hạn, nếu $W(z) = 1 + z + 3z^2 + 7z^3 + \cdots,$ về bản chất có bốn cách khác nhau để biểu diễn $W(z)$ dưới dạng $w_1(z)/w_2(z) + O(z^4)$ trong đó $w_1(z)$ và $w_2(z)$ là các đa thức với $\deg(w_1) + \deg(w_2) < 4$:
  $$\begin{aligned}
  (1 + z + 3z^2 + 7z^3)/1 &= 1 + z + 3z^2 + 7z^3 + 0z^4 + \cdots, \\
  (3 - 4z + 2z^2)/(3 - 7z) &= 1 + z + 3z^2 + 7z^3 + \tfrac{49}{3}z^4 + \cdots, \\
  (1 - z)/(1 - 2z - z^2) &= 1 + z + 3z^2 + 7z^3 + 17z^4 + \cdots, \\
  1/(1 - z - 2z^2 - 2z^3) &= 1 + z + 3z^2 + 7z^3 + 15z^4 + \cdots.
  \end{aligned}$$
  Các hàm hữu tỉ thuộc loại này thường được gọi là *các xấp xỉ Padé* (Padé approximations), bởi vì chúng đã được nghiên cứu sâu rộng bởi H. E. Padé [*Annales Scient. de l'École Normale Supérieure* (3) **9** (1892), S1–S93; (3) **16** (1899), 395–426].

  Hãy chỉ ra rằng mọi xấp xỉ Padé $W(z) = w_1(z)/w_2(z) + O(z^N)$ với $\deg(w_1) + \deg(w_2) < N$ đều có thể thu được bằng cách áp dụng một thuật toán Euclid mở rộng cho các đa thức $z^N$ và $W_0 + W_1 z + \cdots + W_{N-1} z^{N-1}$; đồng thời thiết kế một thuật toán thuần số nguyên cho trường hợp mỗi $W_i$ là một số nguyên. [*Gợi ý:* Xem bài tập 4.6.1–26.]

- ► **14.** $[HM30]$ Điền vào các chi tiết trong phương pháp của Brent và Traub để tính $U^{[n]}(z)$ khi $U(z) = z + U_k z^k + \cdots,$ bằng cách sử dụng (27) và (28).

- **15.** $[HM20]$ Đối với những hàm $U(z)$ nào thì $V(z)$ có dạng đơn giản $z^k$ trong (27)? Bạn suy ra được điều gì về các hàm lặp của $U(z)$?

- **16.** $[HM21]$ Cho $W(z) = G(t)$ như trong bài tập 8. Cách "hiển nhiên" để tìm các hệ số $W_1, W_2, W_3, \dots$ là tiến hành như sau: Đặt $n \leftarrow 1$ và $R_1(t) \leftarrow G(t)$. Sau đó bảo toàn hệ thức $W_n V(t) + W_{n+1} V(t)^2 + \cdots = R_n(t)$ bằng cách liên tiếp đặt $W_n \leftarrow [t]\,R_n(t)/V_1$, $R_{n+1}(t) \leftarrow R_n(t)/V(t) - W_n$, $n \leftarrow n + 1$.

  Hãy chứng minh công thức của Lagrange ở bài tập 8 bằng cách chỉ ra rằng
  $$\frac{1}{n}[t^{n-1}]\,R'_{k+1}(t)\,t^n / V(t)^n = \frac{1}{n + 1}[t^n]\,R'_k(t)\,t^{n+1} / V(t)^{n+1}, \quad \text{với mọi } n \ge 1 \text{ và } k \ge 1.$$

- ► **17.** $[M20]$ Cho chuỗi lũy thừa $V(z) = V_1 z + V_2 z^2 + V_3 z^3 + \cdots,$ ta định nghĩa *ma trận lũy thừa* (power matrix) của $V$ là mảng vô hạn gồm các hệ số $v_{nk} = \frac{n!}{k!}[z^n]V(z)^k$; *đa thức tựa lũy thừa* (poweroid) thứ $n$ của $V$ khi đó được định nghĩa là $V_n(x) = v_{n0} + v_{n1} x + \cdots + v_{nn} x^n$. Hãy chứng minh rằng các đa thức tựa lũy thừa thỏa mãn quy luật tích chập tổng quát
  $$V_n(x + y) = \sum_k \binom{n}{k} V_k(x) V_{n-k}(y).$$
  (Chẳng hạn, khi $V(z) = z$ ta có $V_n(x) = x^n$, và đây chính là định lý nhị thức. Khi $V(z) = \ln\bigl(1/(1 - z)\bigr)$ ta có $v_{nk} = \left[\begin{matrix} n \\ k \end{matrix}\right]$ theo Công thức 1.2.9–(26); suy ra đa thức tựa lũy thừa $V_n(x)$ là $x^{\overline{n}}$, và đồng nhất thức chính là kết quả đã được chứng minh trong bài tập 1.2.6–33. Khi $V(z) = e^z - 1$ ta có $V_n(x) = \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\} x^k$ và công thức tương đương với
  $$\binom{l + m}{m} \left\{\begin{matrix} n \\ l + m \end{matrix}\right\} = \sum_k \binom{n}{k} \left\{\begin{matrix} k \\ l \end{matrix}\right\} \left\{\begin{matrix} n - k \\ m \end{matrix}\right\},$$

<!-- [Vol. 2 | Book Page 535 | PDF Page 547] -->

  một đồng nhất thức mà chúng ta chưa từng gặp trước đây. Nhiều mảng tam giác gồm các hệ số khác nảy sinh trong toán học tổ hợp và phân tích thuật toán cũng hóa ra lại là các ma trận lũy thừa của những chuỗi lũy thừa.)

- **18.** $[HM22]$ Tiếp tục bài tập 17, hãy chứng minh rằng các đa thức tựa lũy thừa cũng thỏa mãn
  $$x V_n(x + y) = (x + y) \sum_k \binom{n - 1}{k - 1} V_k(x) V_{n-k}(y).$$
  [*Gợi ý:* Xét đạo hàm của $e^{x V(z)}$.]

- **19.** $[M25]$ Tiếp tục bài tập 17, hãy biểu diễn tất cả các số $v_{nk}$ theo các số $v_n = v_{n1} = n!\,V_n$ của cột đầu tiên, và tìm một hệ thức truy hồi đơn giản mà qua đó tất cả các cột đều có thể được tính từ dãy $v_1, v_2, \dots\,$. Cụ thể, hãy chỉ ra rằng nếu tất cả các $v_n$ đều là số nguyên, thì tất cả các $v_{nk}$ đều là số nguyên.

- **20.** $[HM20]$ Tiếp tục bài tập 17, giả sử ta có $W(z) = U\bigl(V(z)\bigr)$ và $U_0 = 0$. Hãy chứng minh rằng ma trận lũy thừa của $W$ là tích của các ma trận lũy thừa của $V$ và $U$: $w_{nk} = \sum_j v_{nj} u_{jk}$.

- ► **21.** $[HM27]$ Tiếp tục các bài tập trước, giả sử $V_1 \ne 0$ và đặt $W(z) = -V^{[-1]}(-z)$. Mục đích của bài tập này là chỉ ra rằng các ma trận lũy thừa của $V$ và $W$ là "đối ngẫu" với nhau; chẳng hạn, khi $V(z) = \ln\bigl(1/(1 - z)\bigr)$ ta có $V^{[-1]}(z) = 1 - e^{-z}$, $W(z) = e^z - 1$, và các ma trận lũy thừa tương ứng là những tam giác Stirling quen thuộc $v_{nk} = \left[\begin{matrix} n \\ k \end{matrix}\right]$, $w_{nk} = \left\{\begin{matrix} n \\ k \end{matrix}\right\}$.
  - **a)** Chứng minh rằng các công thức nghịch đảo 1.2.6–(47) cho các số Stirling đúng trong trường hợp tổng quát:
    $$\sum_k v_{nk} w_{km} (-1)^{n-k} = \sum_k w_{nk} v_{km} (-1)^{n-k} = \delta_{mn}.$$
  - **b)** Hệ thức $v_{n(n-k)} = n^{\underline{k}}[z^k]\bigl(V(z)/z\bigr)^{n-k}$ chỉ ra rằng, với $k$ cố định, đại lượng $v_{n(n-k)}/V_1^n$ là một đa thức theo $n$ có bậc $\le 2k$. Do đó chúng ta có thể định nghĩa
    $$v_{\alpha(\alpha-k)} = \alpha^{\underline{k}}[z^k]\bigl(V(z)/z\bigr)^{\alpha-k}$$
    cho $\alpha$ tùy ý khi $k$ là một số nguyên không âm, giống như chúng ta đã làm đối với các số Stirling trong Mục 1.2.6. Hãy chứng minh rằng $v_{(-k)(-n)} = w_{nk}$. (Điều này tổng quát hóa Công thức 1.2.6–(58).)

- ► **22.** $[HM27]$ Cho $U(z) = U_0 + U_1 z + U_2 z^2 + \cdots$ với $U_0 \ne 0$, *hàm cảm sinh* (induced function) thứ $\alpha$ $U^{\{\alpha\}}(z)$ là chuỗi lũy thừa $V(z)$ được định nghĩa ẩn bởi phương trình
  $$V(z) = U\bigl(z V(z)^\alpha\bigr).$$
  - **a)** Chứng minh rằng $U^{\{0\}}(z) = U(z)$ và $U^{\{\alpha\}\{\beta\}}(z) = U^{\{\alpha+\beta\}}(z)$.
  - **b)** Gọi $B(z)$ là chuỗi nhị thức đơn giản $1 + z$. Chúng ta đã từng thấy $B^{\{2\}}(z)$ ở đâu trước đây?
  - **c)** Chứng minh rằng $[z^n]\,U^{\{\alpha\}}(z)^x = \frac{x}{x + n\alpha}[z^n]\,U(z)^{x+n\alpha}$. *Gợi ý:* Nếu $W(z) = z/U(z)^\alpha$, ta có $U^{\{\alpha\}}(z) = \bigl(W^{[-1]}(z)/z\bigr)^{1/\alpha}$.
  - **d)** Hệ quả là mọi đa thức tựa lũy thừa $V_n(x)$ không những thỏa mãn các đồng nhất thức của bài tập 17 và 18, mà còn thỏa mãn
    $$\begin{aligned}
    \frac{(x + y) V_n(x + y + n\alpha)}{x + y + n\alpha} &= \sum_k \binom{n}{k} \frac{x V_k(x + k\alpha)}{x + k\alpha} \frac{y V_{n-k}\bigl(y + (n - k)\alpha\bigr)}{y + (n - k)\alpha}; \\
    \frac{V_n(x + y)}{y - n\alpha} &= (x + y) \sum_k \binom{n - 1}{k - 1} \frac{V_k(x + k\alpha)}{x + k\alpha} \frac{V_{n-k}(y - k\alpha)}{y - k\alpha}.
    \end{aligned}$$
    [Các trường hợp đặc biệt bao gồm định lý nhị thức Abel, Công thức 1.2.6–(16); các đồng nhất thức Rothe 1.2.6–(26) và 1.2.6–(30); tổng Torelli, bài tập 1.2.6–34.]

<!-- [Vol. 2 | Book Page 536 | PDF Page 548] -->

- **23.** $[HM35]$ (E. Jabotinsky.) Tiếp tục theo cùng mạch tư tưởng đó, giả sử rằng $U = (u_{nk})$ là ma trận lũy thừa của $U(z) = z + U_2 z^2 + \cdots\,$. Đặt $u_n = u_{n1} = n!\,U_n$.
  - **a)** Giải thích cách tính một ma trận $\ln U$ sao cho ma trận lũy thừa của $U^{[\alpha]}(z)$ là $\exp(\alpha \ln U) = I + \alpha \ln U + (\alpha \ln U)^2/2! + \cdots\,$.
  - **b)** Gọi $l_{nk}$ là phần tử ở hàng $n$ và cột $k$ của $\ln U$, và đặt
    $$l_n = l_{n1}, \qquad L(z) = l_2 \frac{z^2}{2!} + l_3 \frac{z^3}{3!} + l_4 \frac{z^4}{4!} + \cdots.$$
    Chứng minh rằng $l_{nk} = \binom{n}{k-1} l_{n+1-k}$ với $1 \le k \le n$. [*Gợi ý:* $U^{[\epsilon]}(z) = z + \epsilon L(z) + O(\epsilon^2)$.]
  - **c)** Xem $U^{[\alpha]}(z)$ như là một hàm của cả $\alpha$ lẫn $z$, hãy chứng minh rằng
    $$\frac{\partial}{\partial \alpha} U^{[\alpha]}(z) = L(z) \frac{\partial}{\partial z} U^{[\alpha]}(z) = L\bigl(U^{[\alpha]}(z)\bigr).$$
    (Hệ quả là $L(z) = (l_k/k!)V(z)$, trong đó $V(z)$ là hàm trong (27) và (28).)
  - **d)** Chỉ ra rằng nếu $u_2 \ne 0$, các số $l_n$ có thể được tính từ hệ thức truy hồi
    $$l_2 = u_2, \qquad \sum_{k=2}^n \binom{n}{k} l_k u_{n+1-k} = \sum_{k=2}^n l_k u_{nk}.$$
    Bạn sẽ sử dụng hệ thức truy hồi này như thế nào khi $u_2 = 0$?
  - **e)** Chứng minh đồng nhất thức
    $$u_n = \sum_{m=0}^{n-1} \frac{n!}{m!} \sum_{\substack{k_1 + \cdots + k_m = n + m - 1 \\ k_1, \dots, k_m \ge 2}} \frac{n_0}{k_1!} \frac{n_1}{k_2!} \cdots \frac{n_{m-1}}{k_m!} l_{k_1} l_{k_2} \dots l_{k_m},$$
    trong đó $n_j = 1 + k_1 + \cdots + k_j - j$.

- **24.** $[HM25]$ Cho chuỗi lũy thừa $U(z) = U_1 z + U_2 z^2 + \cdots,$ trong đó $U_1$ không phải là một căn đơn vị, gọi $U = (u_{nk})$ là ma trận lũy thừa của $U(z)$.
  - **a)** Giải thích cách tính một ma trận $\ln U$ sao cho ma trận lũy thừa của $U^{[\alpha]}(z)$ là $\exp(\alpha \ln U) = I + \alpha \ln U + (\alpha \ln U)^2/2! + \cdots\,$.
  - **b)** Chỉ ra rằng nếu $W(z)$ không đồng nhất bằng không và nếu $U\bigl(W(z)\bigr) = W\bigl(U(z)\bigr)$, thì $W(z) = U^{[\alpha]}(z)$ với một số phức $\alpha$ nào đó.

- **25.** $[M24]$ Nếu $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ và $V(z) = z + V_l z^l + V_{l+1} z^{l+1} + \cdots,$ trong đó $k \ge 2$, $l \ge 2$, $U_k \ne 0$, $V_l \ne 0$, và $U\bigl(V(z)\bigr) = V\bigl(U(z)\bigr)$, hãy chứng minh rằng ta phải có $k = l$ và $V(z) = U^{[\alpha]}(z)$ với $\alpha = V_k/U_k$.

- **26.** $[M22]$ Chỉ ra rằng nếu $U(z) = U_0 + U_1 z + U_2 z^2 \cdots$ và $V(z) = V_1 z + V_2 z^2 + \cdots$ là các chuỗi lũy thừa với tất cả các hệ số đều bằng 0 hoặc 1, ta có thể thu được $N$ hệ số đầu tiên của $U\bigl(V(z)\bigr) \bmod 2$ trong $O(N^{1+\epsilon})$ bước, với $\epsilon > 0$ bất kỳ.

- **27.** $[M22]$ (D. Zeilberger.) Tìm một hệ thức truy hồi tương tự như (9) để tính các hệ số của $W(z) = V(z)V(qz)\dots V(q^{m-1}z)$, khi biết $q$, $m$, và các hệ số của $V(z) = 1 + V_1 z + V_2 z^2 + \cdots\,$. Giả sử rằng $q$ không phải là một căn đơn vị.

- ► **28.** $[HM26]$ Một *chuỗi Dirichlet* (Dirichlet series) là một tổng có dạng $V(z) = V_1/1^z + V_2/2^z + V_3/3^z + \cdots$; tích $U(z)V(z)$ của hai chuỗi như vậy là chuỗi Dirichlet $W(z)$ trong đó
  $$W_n = \sum_{d \backslash n} U_d V_{n/d}.$$

<!-- [Vol. 2 | Book Page 537 | PDF Page 549] -->

  Các chuỗi lũy thừa thông thường là những trường hợp đặc biệt của các chuỗi Dirichlet, bởi vì ta có $V_0 + V_1 z + V_2 z^2 + V_3 z^3 + \cdots = V_0/1^s + V_1/2^s + V_2/4^s + V_3/8^s + \cdots$ khi $z = 2^{-s}$. Trên thực tế, các chuỗi Dirichlet về bản chất tương đương với các chuỗi lũy thừa $V(z_1, z_2, \dots)$ theo số lượng biến nhiều tùy ý, trong đó $z_k = p_k^{-s}$ và $p_k$ là số nguyên tố thứ $k$.

  Hãy tìm các hệ thức truy hồi tổng quát hóa (9) và các công thức của bài tập 4, giả sử rằng một chuỗi Dirichlet $V(z)$ được cho trước và ta muốn tính (a) $W(z) = V(z)^\alpha$ khi $V_1 = 1$; (b) $W(z) = \exp V(z)$ khi $V_1 = 0$; (c) $W(z) = \ln V(z)$ khi $V_1 = 1$. [*Gợi ý:* Gọi $t(n)$ là tổng số ước nguyên tố của $n$, tính cả bội, và đặt $\delta \sum_n V_n/n^z = \sum_n t(n)V_n/n^z$. Chỉ ra rằng $\delta$ tương tự như một đạo hàm; chẳng hạn, $\delta e^{V(z)} = e^{V(z)} \delta V(z)$.]

> *Dường như không thể có bất cứ điều gì*  
> *thực sự làm thay đổi được chuỗi vạn vật,*  
> *nếu không có cùng quyền năng vốn đã sản sinh ra chúng lúc ban đầu.*  
> — EDWARD STILLINGFLEET, *Origines Sacræ*, 2:3:2 (1662)
