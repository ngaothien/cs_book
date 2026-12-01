<!-- [Vol. 1 | Book Page 96 | PDF Page 112] -->

### 1.2.10. Phân tích một Thuật toán (Analysis of an Algorithm)

Bây giờ chúng ta hãy áp dụng một số kỹ thuật của các mục trước vào việc nghiên cứu một thuật toán điển hình.

**Thuật toán M** (*Tìm giá trị lớn nhất [Find the maximum]*). Cho $n$ phần tử $X[1], X[2], \dots, X[n]$, chúng ta sẽ tìm $m$ và $j$ sao cho $m = X[j] = \max_{1 \le i \le n} X[i]$, trong đó $j$ là chỉ số lớn nhất thỏa mãn hệ thức này.

- **M1.** [Khởi tạo.] Đặt $j \leftarrow n$, $k \leftarrow n - 1$, $m \leftarrow X[n]$. (Trong suốt thuật toán này chúng ta sẽ có $m = X[j] = \max_{k < i \le n} X[i]$.)
- **M2.** [Đã kiểm tra hết?] Nếu $k = 0$, thuật toán kết thúc.
- **M3.** [So sánh.] Nếu $X[k] \le m$, chuyển sang bước M5.
- **M4.** [Thay đổi $m$.] Đặt $j \leftarrow k$, $m \leftarrow X[k]$. (Giá trị này của $m$ là một giá trị lớn nhất hiện thời mới.)
- **M5.** [Giảm $k$.] Giảm $k$ đi một đơn vị và quay lại bước M2. $\blacksquare$

Thuật toán khá hiển nhiên này có vẻ tầm thường đến mức tưởng như chúng ta chẳng cần bận tâm phân tích chi tiết làm gì; nhưng thực ra nó lại là một minh họa rất tốt cho cách thức mà những thuật toán phức tạp hơn có thể được nghiên cứu. Việc phân tích thuật toán khá quan trọng trong lập trình máy tính, bởi vì thông thường có nhiều thuật toán khả dĩ cho một ứng dụng cụ thể và chúng ta muốn biết thuật toán nào là tốt nhất.

<!-- [Vol. 1 | Book Page 97 | PDF Page 113] -->

![Hình 9. Thuật toán M. Các nhãn trên các mũi tên chỉ số lần mỗi nhánh được đi qua. Lưu ý rằng "định luật thứ nhất của Kirchhoff" phải được thỏa mãn: Lượng luồng đi vào mỗi nút phải bằng lượng luồng đi ra.](../../assets/vol1/fig_01_09_algorithm_m.png)

Thuật toán M đòi hỏi một lượng bộ nhớ cố định, vì vậy chúng ta sẽ chỉ phân tích thời gian cần thiết để thực hiện nó. Để làm điều này, chúng ta sẽ đếm số lần mỗi bước được thực hiện (xem Hình 9):

$$\begin{array}{cc}
\text{Số hiệu bước} & \text{Số lần thực hiện} \\
\text{M1} & 1 \\
\text{M2} & n \\
\text{M3} & n - 1 \\
\text{M4} & A \\
\text{M5} & n - 1
\end{array}$$

Việc biết được số lần mỗi bước được thực hiện sẽ cung cấp cho chúng ta thông tin cần thiết để xác định thời gian chạy trên một máy tính cụ thể.

Trong bảng trên chúng ta biết mọi thứ ngoại trừ đại lượng $A$, tức là số lần chúng ta phải thay đổi giá trị của phần tử lớn nhất hiện thời. Để hoàn tất việc phân tích, chúng ta sẽ nghiên cứu đại lượng thú vị $A$ này.

Việc phân tích thông thường bao gồm việc tìm giá trị *nhỏ nhất* của $A$ (dành cho những người lạc quan), giá trị *lớn nhất* của $A$ (dành cho những người bi quan), giá trị *trung bình* của $A$ (dành cho những người theo quan điểm xác suất), và *độ lệch chuẩn* của $A$ (một chỉ số định lượng cho biết chúng ta có thể kỳ vọng giá trị thực tế nằm gần giá trị trung bình đến mức nào).

Giá trị *nhỏ nhất* của $A$ bằng không; điều này xảy ra nếu

$$X[n] = \max_{1 \le k \le n} X[k].$$

Giá trị *lớn nhất* là $n - 1$; điều này xảy ra trong trường hợp

$$X[1] > X[2] > \dots > X[n].$$

Như vậy giá trị trung bình nằm giữa $0$ và $n - 1$. Liệu nó có phải là $\frac{1}{2}n$ không? Hay nó là $\sqrt{n}$? Để trả lời câu hỏi này chúng ta cần định nghĩa thế nào là giá trị trung bình; và để định nghĩa giá trị trung bình một cách đúng đắn, chúng ta phải đưa ra một số giả thiết về các đặc trưng của dữ liệu đầu vào $X[1], X[2], \dots, X[n]$. *Chúng ta sẽ giả sử rằng các $X[k]$ là những giá trị phân biệt, và mỗi một trong số $n!$ hoán vị của các giá trị này đều có khả năng xảy ra như nhau (đồng khả năng).* (Đây là một giả thiết hợp lý để đưa ra trong hầu hết các tình huống, nhưng việc phân tích cũng có thể được thực hiện dưới những giả thiết khác, như được chỉ ra trong các bài tập ở cuối mục này.)

<!-- [Vol. 1 | Book Page 98 | PDF Page 114] -->

Hiệu năng của Thuật toán M không phụ thuộc vào các giá trị chính xác của các $X[k]$; chỉ có thứ tự tương đối giữa chúng là có liên quan. Ví dụ, nếu $n = 3$ thì chúng ta đang giả sử rằng mỗi một trong sáu khả năng sau đây đều có xác suất xảy ra như nhau:

$$\begin{array}{cc@{\qquad\qquad}cc}
\text{Tình huống} & \text{Giá trị của } A & \text{Tình huống} & \text{Giá trị của } A \\[2pt]
X[1] < X[2] < X[3] & 0 & X[2] < X[3] < X[1] & 1 \\
X[1] < X[3] < X[2] & 1 & X[3] < X[1] < X[2] & 1 \\
X[2] < X[1] < X[3] & 0 & X[3] < X[2] < X[1] & 2
\end{array}$$

Giá trị trung bình của $A$ khi $n = 3$ tính ra bằng $(0 + 1 + 0 + 1 + 1 + 2)/6 = 5/6$.

Rõ ràng là chúng ta có thể lấy $X[1], X[2], \dots, X[n]$ là các số $1, 2, \dots, n$ theo một thứ tự nào đó; dưới giả thiết của chúng ta, chúng ta coi mỗi một trong số $n!$ hoán vị là đồng khả năng. *Xác suất* (*probability*) để $A$ nhận giá trị $k$ sẽ là

$$p_{nk} = (\text{số hoán vị của } n \text{ đối tượng mà tại đó } A = k)/n!. \tag{1}$$

Ví dụ, từ bảng của chúng ta ở trên, $p_{30} = \frac{1}{3}$, $p_{31} = \frac{1}{2}$, $p_{32} = \frac{1}{6}$.

Giá trị *trung bình* (*average*, hay "kỳ vọng" ["mean" hoặc "expected"]) được định nghĩa, như thường lệ, là

$$A_n = \sum_k k p_{nk}. \tag{2}$$

*Phương sai* (*variance*) $V_n$ được định nghĩa là giá trị trung bình của $(A - A_n)^2$; do đó chúng ta có

$$\begin{aligned}
V_n = \sum_k (k - A_n)^2 p_{nk} &= \sum_k k^2 p_{nk} - 2A_n \sum_k k p_{nk} + A_n^2 \sum_k p_{nk} \\
&= \sum_k k^2 p_{nk} - 2A_n A_n + A_n^2 = \sum_k k^2 p_{nk} - A_n^2.
\end{aligned} \tag{3}$$

Cuối cùng, *độ lệch chuẩn* (*standard deviation*) $\sigma_n$ được định nghĩa là $\sqrt{V_n}$.

Ý nghĩa của $\sigma_n$ có lẽ có thể được hiểu rõ nhất bằng cách lưu ý rằng, với mọi $r \ge 1$, xác suất để $A$ không nằm trong khoảng $r\sigma_n$ tính từ giá trị trung bình của nó là nhỏ hơn $1/r^2$. Ví dụ, $|A - A_n| > 2\sigma_n$ với xác suất $< 1/4$. (*Chứng minh:* Gọi $p$ là xác suất đang xét. Khi đó nếu $p > 0$, giá trị trung bình của $(A - A_n)^2$ lớn hơn $p \cdot (r\sigma_n)^2 + (1 - p) \cdot 0$; nghĩa là, $V_n > pr^2 V_n$.) Kết quả này thường được gọi là *bất đẳng thức Chebyshev* (*Chebyshev's inequality*), mặc dù thực ra nó đã được phát hiện lần đầu tiên bởi J. Bienaymé [*Comptes Rendus Acad. Sci.* Paris **37** (1853), 320–321].

Chúng ta có thể xác định hành vi của $A$ bằng cách xác định các xác suất $p_{nk}$. Không khó để làm điều này bằng quy nạp: Theo Phương trình $(1)$, chúng ta muốn đếm số lượng các hoán vị trên $n$ phần tử có $A = k$. Gọi số lượng này là $P_{nk} = n!\,p_{nk}$.

Xét các hoán vị $x_1 x_2 \dots x_n$ trên $\{1, 2, \dots, n\}$, giống như trong Mục 1.2.5. Nếu $x_1 = n$, giá trị của $A$ *cao hơn một đơn vị* so với giá trị thu được trên $x_2 \dots x_n$; nếu $x_1 \ne n$, giá trị của $A$ *hoàn toàn giống hệt* như giá trị của nó trên $x_2 \dots x_n$. Do đó chúng ta tìm thấy rằng $P_{nk} = P_{(n-1)(k-1)} + (n - 1)P_{(n-1)k}$, hay tương đương là

$$p_{nk} = \frac{1}{n} p_{(n-1)(k-1)} + \frac{n - 1}{n} p_{(n-1)k}. \tag{4}$$

<!-- [Vol. 1 | Book Page 99 | PDF Page 115] -->

![Hình 10. Phân phối xác suất cho bước M4, khi n = 12. Giá trị trung bình là 58301/27720, hay xấp xỉ 2.10. Phương sai xấp xỉ 1.54.](../../assets/vol1/fig_01_10_prob_dist_step_m4.png)

Phương trình này sẽ xác định $p_{nk}$ nếu chúng ta cung cấp các điều kiện ban đầu

$$p_{1k} = \delta_{0k}; \qquad p_{nk} = 0 \quad\text{nếu } k < 0. \tag{5}$$

Bây giờ chúng ta có thể thu thập thông tin về các đại lượng $p_{nk}$ bằng cách sử dụng hàm sinh. Đặt

$$G_n(z) = p_{n0} + p_{n1}z + \dots = \sum_k p_{nk} z^k. \tag{6}$$

Chúng ta biết rằng $A \le n - 1$, vì vậy $p_{nk} = 0$ đối với các giá trị lớn của $k$; như vậy $G_n(z)$ thực chất là một đa thức, mặc dù một tổng vô hạn đã được viết ra cho thuận tiện.

Từ Phương trình $(5)$ chúng ta có $G_1(z) = 1$; và từ Phương trình $(4)$ chúng ta có

$$G_n(z) = \frac{z}{n} G_{n-1}(z) + \frac{n - 1}{n} G_{n-1}(z) = \frac{z + n - 1}{n} G_{n-1}(z). \tag{7}$$

(Độc giả nên nghiên cứu kỹ mối liên hệ giữa các Phương trình $(4)$ và $(7)$.) Bây giờ chúng ta có thể thấy rằng

$$\begin{aligned}
G_n(z) = \frac{z + n - 1}{n} G_{n-1}(z) &= \frac{z + n - 1}{n} \frac{z + n - 2}{n - 1} G_{n-2}(z) = \dots \\
&= \frac{1}{n!} (z + n - 1)(z + n - 2)\dots(z + 1) \\
&= \frac{1}{z + n} \binom{z + n}{n}.
\end{aligned} \tag{8}$$

Vì vậy $G_n(z)$ về bản chất là một hệ số nhị thức!

Hàm số này xuất hiện trong mục trước, Phương trình 1.2.9–$(27)$, nơi chúng ta có

$$G_n(z) = \frac{1}{n!} \sum_k \left[\begin{matrix} n \\ k \end{matrix}\right] z^{k-1}.$$

Do đó $p_{nk}$ có thể được biểu diễn theo các số Stirling:

$$p_{nk} = \left[\begin{matrix} n \\ k + 1 \end{matrix}\right] \Big/ n!. \tag{9}$$

Hình 10 hiển thị độ lớn xấp xỉ của $p_{nk}$ khi $n = 12$.

<!-- [Vol. 1 | Book Page 100 | PDF Page 116] -->

Bây giờ tất cả những gì chúng ta phải làm là thay giá trị này của $p_{nk}$ vào các Phương trình $(2)$ và $(3)$ và chúng ta sẽ có được giá trị trung bình mong muốn. Nhưng nói thì dễ hơn làm. Thực tế, việc có thể xác định các xác suất $p_{nk}$ một cách tường minh là điều khá hiếm gặp; trong hầu hết các bài toán chúng ta sẽ biết hàm sinh $G_n(z)$, nhưng chúng ta sẽ không có bất kỳ tri thức đặc biệt nào về các xác suất thực sự. Sự kiện quan trọng ở đây là *chúng ta có thể xác định giá trị trung bình và phương sai một cách dễ dàng từ chính bản thân hàm sinh*.

Để thấy điều này, hãy giả sử rằng chúng ta có một hàm sinh mà các hệ số của nó biểu thị các xác suất:

$$G(z) = p_0 + p_1 z + p_2 z^2 + \dots.$$

Ở đây $p_k$ là xác suất để một sự kiện nào đó nhận giá trị $k$. Chúng ta muốn tính các đại lượng

$$\operatorname{mean}(G) = \sum_k k p_k, \qquad \operatorname{var}(G) = \sum_k k^2 p_k - \bigl(\operatorname{mean}(G)\bigr)^2. \tag{10}$$

Sử dụng phép lấy đạo hàm, không khó để khám phá ra cách thực hiện điều này. Lưu ý rằng

$$G(1) = 1, \tag{11}$$

vì $G(1) = p_0 + p_1 + p_2 + \dots$ là tổng của tất cả các xác suất có thể có. Tương tự, vì $G'(z) = \sum_k k p_k z^{k-1}$, chúng ta có

$$\operatorname{mean}(G) = \sum_k k p_k = G'(1). \tag{12}$$

Cuối cùng, chúng ta áp dụng phép lấy đạo hàm một lần nữa và thu được (xem bài tập 2)

$$\operatorname{var}(G) = G''(1) + G'(1) - G'(1)^2. \tag{13}$$

Các Phương trình $(12)$ và $(13)$ mang lại các biểu thức mong muốn của giá trị trung bình và phương sai theo hàm sinh.

Trong trường hợp của chúng ta, chúng ta muốn tính $G'_n(1) = A_n$. Từ Phương trình $(7)$ chúng ta có

$$\begin{aligned}
G'_n(z) &= \frac{1}{n} G_{n-1}(z) + \frac{z + n - 1}{n} G'_{n-1}(z); \\
G'_n(1) &= \frac{1}{n} + G'_{n-1}(1).
\end{aligned}$$

Từ điều kiện ban đầu $G'_1(1) = 0$, do đó chúng ta tìm được

$$A_n = G'_n(1) = H_n - 1. \tag{14}$$

Đây là số lần trung bình mong muốn mà bước M4 được thực hiện; nó xấp xỉ bằng $\ln n$ khi $n$ lớn. [*Lưu ý:* Mômen bậc $r$ của $A + 1$, cụ thể là đại lượng $\sum_k (k + 1)^r p_{nk}$, bằng $[z^n]\,(1 - z)^{-1} \sum_k \left\{\begin{matrix} r \\ k \end{matrix}\right\} \bigl(\ln \frac{1}{1-z}\bigr)^k$, và nó có giá trị xấp xỉ là $(\ln n)^r$; xem P. B. M. Roes *CACM* **9** (1966), 342. Phân phối của $A$ đã được nghiên cứu lần đầu tiên bởi F. G. Foster và A. Stuart, *J. Roy. Stat. Soc.* **B16** (1954), 1–22.]

Chúng ta có thể tiến hành tương tự để tính phương sai $V_n$. Trước khi làm điều này, chúng ta hãy phát biểu một sự đơn giản hóa quan trọng:

<!-- [Vol. 1 | Book Page 101 | PDF Page 117] -->

**Định lý A.** *Giả sử $G$ và $H$ là hai hàm sinh với $G(1) = H(1) = 1$. Nếu các đại lượng $\operatorname{mean}(G)$ và $\operatorname{var}(G)$ được định nghĩa bởi các Phương trình $(12)$ và $(13)$, chúng ta có*

$$\operatorname{mean}(GH) = \operatorname{mean}(G) + \operatorname{mean}(H); \qquad \operatorname{var}(GH) = \operatorname{var}(G) + \operatorname{var}(H). \tag{15}$$

Chúng ta sẽ chứng minh định lý này ở phần sau. Nó cho chúng ta biết rằng giá trị trung bình và phương sai của một tích các hàm sinh có thể được đưa về một tổng. $\blacksquare$

Đặt $Q_n(z) = (z + n - 1)/n$, chúng ta có $Q'_n(1) = 1/n$, $Q''_n(1) = 0$; do đó

$$\operatorname{mean}(Q_n) = \frac{1}{n}, \qquad \operatorname{var}(Q_n) = \frac{1}{n} - \frac{1}{n^2}.$$

Cuối cùng, vì $G_n(z) = \prod_{k=2}^n Q_k(z)$, suy ra rằng

$$\begin{aligned}
\operatorname{mean}(G_n) &= \sum_{k=2}^n \operatorname{mean}(Q_k) = \sum_{k=2}^n \frac{1}{k} = H_n - 1 \\[4pt]
\operatorname{var}(G_n) &= \sum_{k=2}^n \operatorname{var}(Q_k) = \sum_{k=1}^n \left(\frac{1}{k} - \frac{1}{k^2}\right) = H_n - H_n^{(2)}.
\end{aligned}$$

Tóm lại, chúng ta đã tìm ra các số liệu thống kê mong muốn liên quan đến đại lượng $A$:

$$A = \left(\text{min } 0, \quad \text{ave } H_n - 1, \quad \text{max } n - 1, \quad \text{dev } \sqrt{H_n - H_n^{(2)}}\right). \tag{16}$$

Ký hiệu được sử dụng trong Phương trình $(16)$ sẽ được dùng để mô tả các đặc trưng thống kê của những đại lượng ngẫu nhiên khác trong suốt cuốn sách này.

Chúng ta đã hoàn tất việc phân tích Thuật toán M; nét mới xuất hiện trong phân tích này là sự đưa vào của lý thuyết xác suất. Lý thuyết xác suất sơ cấp là đủ dùng cho hầu hết các ứng dụng trong cuốn sách này: Các kỹ thuật đếm đơn giản cùng các định nghĩa về giá trị trung bình, phương sai và độ lệch chuẩn vừa được đưa ra sẽ trả lời hầu hết các câu hỏi mà chúng ta muốn đặt ra. Các thuật toán phức tạp hơn sẽ giúp chúng ta phát triển khả năng lập luận nhuần nhuyễn về xác suất.

Chúng ta hãy xét một số bài toán xác suất đơn giản, để luyện tập thêm một chút việc sử dụng các phương pháp này. Rất có khả năng câu hỏi đầu tiên nảy ra trong đầu là một bài toán tung đồng xu: Giả sử chúng ta tung một đồng xu $n$ lần và có một xác suất $p$ để mặt ngửa (heads) xuất hiện sau mỗi lần tung cụ thể; số lần xuất hiện mặt ngửa trung bình sẽ là bao nhiêu? Độ lệch chuẩn là bao nhiêu?

Chúng ta sẽ coi đồng xu của mình là đồng xu thiên lệch (biased); tức là chúng ta sẽ không giả sử rằng $p = \frac{1}{2}$. Điều này làm cho bài toán thú vị hơn, và hơn nữa, mọi đồng xu thực tế đều có sự thiên lệch (nếu không thì chúng ta đã chẳng thể phân biệt được mặt này với mặt kia).

Tiến hành như trước, chúng ta gọi $p_{nk}$ là xác suất để có $k$ lần mặt ngửa xuất hiện, và gọi $G_n(z)$ là hàm sinh tương ứng. Rõ ràng chúng ta có

$$p_{nk} = p\,p_{(n-1)(k-1)} + q\,p_{(n-1)k}, \tag{17}$$

trong đó $q = 1 - p$ là xác suất để mặt sấp (tails) xuất hiện. Giống như trước, chúng ta lập luận từ Phương trình $(17)$ rằng $G_n(z) = (q + pz)G_{n-1}(z)$; và từ điều kiện ban đầu hiển nhiên

<!-- [Vol. 1 | Book Page 102 | PDF Page 118] -->

$G_1(z) = q + pz$ chúng ta có

$$G_n(z) = (q + pz)^n. \tag{18}$$

Do đó, theo Định lý A,

$$\begin{aligned}
\operatorname{mean}(G_n) &= n\operatorname{mean}(G_1) = pn; \\
\operatorname{var}(G_n) &= n\operatorname{var}(G_1) = (p - p^2)n = pqn.
\end{aligned}$$

Vì vậy, đối với số lần xuất hiện mặt ngửa, chúng ta có

$$\left(\text{min } 0, \quad \text{ave } pn, \quad \text{max } n, \quad \text{dev } \sqrt{pqn}\right). \tag{19}$$

Hình 11 hiển thị các giá trị của $p_{nk}$ khi $p = \frac{3}{5}$, $n = 12$. Khi độ lệch chuẩn tỷ lệ thuận với $\sqrt{n}$ và hiệu số giữa giá trị lớn nhất và giá trị nhỏ nhất tỷ lệ thuận với $n$, chúng ta có thể coi tình huống này là "ổn định" quanh giá trị trung bình.

![Hình 11. Phân phối xác suất cho việc tung đồng xu: 12 lần tung độc lập với cơ hội thành công bằng 3/5 ở mỗi lần tung.](../../assets/vol1/fig_01_11_prob_dist_coin_tossing.png)

Chúng ta hãy giải thêm một bài toán đơn giản nữa. Giả sử rằng trong một quá trình nào đó, khả năng thu được các giá trị $1, 2, \dots, n$ đều có xác suất *bằng nhau*. Hàm sinh cho tình huống này là

$$G(z) = \frac{1}{n}z + \frac{1}{n}z^2 + \dots + \frac{1}{n}z^n = \frac{1}{n}\frac{z^{n+1} - z}{z - 1}. \tag{20}$$

Sau một số tính toán khá vất vả, chúng ta tìm thấy rằng

$$\begin{aligned}
G'(z) &= \frac{nz^{n+1} - (n + 1)z^n + 1}{n(z - 1)^2}; \\
G''(z) &= \frac{n(n - 1)z^{n+1} - 2(n + 1)(n - 1)z^n + n(n + 1)z^{n-1} - 2}{n(z - 1)^3}.
\end{aligned}$$

Bây giờ để tính giá trị trung bình và phương sai, chúng ta cần biết $G'(1)$ và $G''(1)$; nhưng dạng biểu thức mà chúng ta vừa viết cho các phương trình này lại suy biến thành $0/0$ khi chúng ta thay $z = 1$. Điều này buộc chúng ta phải tìm giới hạn khi $z$ tiến tới đơn vị ($1$), và đó là một nhiệm vụ không hề tầm thường.

May mắn thay, có một cách tiến hành đơn giản hơn nhiều. Theo định lý Taylor chúng ta có

$$G(1 + z) = G(1) + G'(1)z + \frac{G''(1)}{2!}z^2 + \dots; \tag{21}$$

<!-- [Vol. 1 | Book Page 103 | PDF Page 119] -->

do đó chúng ta chỉ việc thay $z$ bởi $z + 1$ trong $(20)$ và đọc ra các hệ số:

$$G(1 + z) = \frac{1}{n}\frac{(1 + z)^{n+1} - 1 - z}{z} = 1 + \frac{n + 1}{2}z + \frac{(n + 1)(n - 1)}{6}z^2 + \dots.$$

Từ đó suy ra rằng $G'(1) = \frac{1}{2}(n + 1)$, $G''(1) = \frac{1}{3}(n + 1)(n - 1)$, và các số liệu thống kê cho phân phối đều là

$$\left(\text{min } 1, \quad \text{ave } \frac{n + 1}{2}, \quad \text{max } n, \quad \text{dev } \sqrt{\frac{(n + 1)(n - 1)}{12}}\right). \tag{22}$$

Trong trường hợp này, độ lệch vào khoảng $0.289n$ mang lại cho chúng ta một tình huống dễ nhận thấy là *không ổn định*.

Chúng ta kết thúc mục này bằng cách chứng minh Định lý A và liên hệ các khái niệm của chúng ta với lý thuyết xác suất cổ điển. Giả sử $X$ là một biến ngẫu nhiên chỉ nhận các giá trị nguyên không âm, trong đó $X = k$ với xác suất $p_k$. Khi đó $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$ được gọi là *hàm sinh xác suất* (*probability generating function*) cho $X$, và đại lượng $G(e^{it}) = p_0 + p_1 e^{it} + p_2 e^{2it} + \dots$ theo quy ước được gọi là *hàm đặc trưng* (*characteristic function*) của phân phối này. Phân phối được cho bởi tích của hai hàm sinh như vậy được gọi là *tích chập* (*convolution*) của hai phân phối đó, và nó biểu diễn tổng của hai biến ngẫu nhiên độc lập thuộc về hai phân phối tương ứng.

Giá trị trung bình của một đại lượng ngẫu nhiên $X$ thường được gọi là *giá trị kỳ vọng* (*expected value*) của nó, và được ký hiệu bởi $\operatorname{E} X$. Phương sai của $X$ khi đó là $\operatorname{E} X^2 - (\operatorname{E} X)^2$. Theo ký hiệu này, hàm sinh xác suất cho $X$ là $G(z) = \operatorname{E} z^X$, tức giá trị kỳ vọng của $z^X$, trong các trường hợp khi $X$ chỉ nhận các giá trị nguyên không âm. Tương tự, nếu $X$ là một mệnh đề chỉ nhận giá trị đúng hoặc sai, thì xác suất để $X$ đúng là $\operatorname{Pr}(X) = \operatorname{E}[X]$, sử dụng quy ước của Iverson (Phương trình 1.2.3–$(16)$).

Giá trị trung bình và phương sai chỉ là hai trong số những đại lượng được gọi là *bán bất biến* (*semi-invariants*) hay *tích lũy tử* (*cumulants*) do Thiele giới thiệu vào năm 1903. Các bán bất biến $\kappa_1, \kappa_2, \kappa_3, \dots$ được định nghĩa bởi quy tắc

$$\frac{\kappa_1 t}{1!} + \frac{\kappa_2 t^2}{2!} + \frac{\kappa_3 t^3}{3!} + \dots = \ln G(e^t). \tag{23}$$

Chúng ta có

$$\kappa_n = \left.\frac{d^n}{dt^n} \ln G(e^t)\right|_{t=0};$$

nói riêng,

$$\kappa_1 = \left.\frac{e^t G'(e^t)}{G(e^t)}\right|_{t=0} = G'(1)$$

bởi vì $G(1) = \sum_k p_k = 1$, và

$$\kappa_2 = \left.\frac{e^{2t} G''(e^t)}{G(e^t)} + \frac{e^t G'(e^t)}{G(e^t)} - \frac{e^{2t} G'(e^t)^2}{G(e^t)^2}\right|_{t=0} = G''(1) + G'(1) - G'(1)^2.$$

Vì các bán bất biến được định nghĩa theo *logarit* của một hàm sinh, nên Định lý A là hiển nhiên, và thực tế, nó có thể được tổng quát hóa để áp dụng cho tất cả các bán bất biến.

<!-- [Vol. 1 | Book Page 104 | PDF Page 120] -->

Một *phân phối chuẩn* (*normal distribution*) là một phân phối mà tất cả các bán bất biến đều bằng không ngoại trừ giá trị trung bình và phương sai. Trong một phân phối chuẩn, chúng ta có thể cải thiện đáng kể bất đẳng thức Chebyshev: Xác suất để một giá trị ngẫu nhiên có phân phối chuẩn sai khác so với giá trị trung bình một lượng nhỏ hơn độ lệch chuẩn là

$$\frac{1}{\sqrt{2\pi}} \int_{-1}^{+1} e^{-t^2/2}\,dt,$$

tức là khoảng $68.268949213709\%$ thời gian. Độ sai khác nhỏ hơn hai lần độ lệch chuẩn trong khoảng $95.449973610364\%$ thời gian, và nhỏ hơn ba lần độ lệch chuẩn trong khoảng $99.730020393674\%$ thời gian. Các phân phối được xác định bởi các Phương trình $(8)$ và $(18)$ là *xấp xỉ* chuẩn khi $n$ lớn (xem các bài tập 13 và 14).

Chúng ta thường cần biết rằng một biến ngẫu nhiên rất khó có khả năng lớn hơn nhiều hoặc nhỏ hơn nhiều so với giá trị trung bình của nó. Hai công thức cực kỳ đơn giản nhưng đầy sức mạnh, được gọi là các *bất đẳng thức đuôi* (*tail inequalities*), cung cấp những ước lượng thuận tiện cho các xác suất như vậy. Nếu $X$ có hàm sinh xác suất $G(z)$, thì

$$\begin{aligned}
\operatorname{Pr}(X \le r) &\le x^{-r} G(x) && \text{với } 0 < x \le 1; \tag{24} \\
\operatorname{Pr}(X \ge r) &\le x^{-r} G(x) && \text{với } x \ge 1. \tag{25}
\end{aligned}$$

Các phép chứng minh đều rất dễ dàng: Nếu $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$, chúng ta có

$$\operatorname{Pr}(X \le r) = p_0 + p_1 + \dots + p_{\lfloor r \rfloor} \le x^{-r} p_0 + x^{1-r} p_1 + \dots + x^{\lfloor r \rfloor - r} p_{\lfloor r \rfloor} \le x^{-r} G(x)$$

khi $0 < x \le 1$, và

$$\operatorname{Pr}(X \ge r) = p_{\lceil r \rceil} + p_{\lceil r \rceil + 1} + \dots \le x^{\lceil r \rceil - r} p_{\lceil r \rceil} + x^{\lceil r \rceil + 1 - r} p_{\lceil r \rceil + 1} + \dots \le x^{-r} G(x)$$

khi $x \ge 1$. Bằng cách chọn các giá trị của $x$ làm cực tiểu hóa hoặc xấp xỉ cực tiểu hóa các vế phải của $(24)$ và $(25)$, chúng ta thường thu được những cận trên khá sát với các xác suất đuôi thực sự ở các vế trái.

Các bài tập 21–23 minh họa các bất đẳng thức đuôi trong một số trường hợp quan trọng. Những bất đẳng thức này là các trường hợp đặc biệt của một nguyên lý tổng quát hơn được A. N. Kolmogorov chỉ ra lần đầu tiên trong cuốn sách *Grundbegriffe der Wahrscheinlichkeitsrechnung* (Springer, 1933) của ông: Nếu $f(t) \ge s > 0$ với mọi $t \ge r$, thì $\operatorname{Pr}(X \ge r) \le s^{-1}\operatorname{E} f(X)$ bất cứ khi nào $\operatorname{E} f(X)$ tồn tại. Chúng ta thu được $(25)$ khi $f(t) = x^t$ và $s = x^r$.

---

#### BÀI TẬP

**1.** $[10]$ Xác định giá trị của $p_{n0}$ từ các Phương trình $(4)$ và $(5)$ và giải thích ý nghĩa của kết quả này dưới góc độ của Thuật toán M.

**2.** $[HM16]$ Suy ra Phương trình $(13)$ từ Phương trình $(10)$.

**3.** $[M15]$ Giá trị nhỏ nhất, giá trị lớn nhất, giá trị trung bình, và độ lệch chuẩn của số lần bước M4 được thực hiện là bao nhiêu, nếu chúng ta đang sử dụng Thuật toán M để tìm phần tử lớn nhất trong số $1000$ phần tử phân biệt được sắp xếp ngẫu nhiên? (Hãy đưa ra câu trả lời dưới dạng các xấp xỉ thập phân cho những đại lượng này.)

**4.** $[M10]$ Đưa ra một công thức dạng đóng, tường minh cho các giá trị của $p_{nk}$ trong thí nghiệm tung đồng xu, Phương trình $(17)$.

**5.** $[M13]$ Giá trị trung bình và độ lệch chuẩn của phân phối trong Hình 11 là bao nhiêu?

<!-- [Vol. 1 | Book Page 105 | PDF Page 121] -->

**6.** $[HM27]$ Chúng ta đã tính giá trị trung bình và phương sai của các phân phối xác suất quan trọng $(8)$, $(18)$, $(20)$. Bán bất biến *thứ ba*, $\kappa_3$, trong mỗi trường hợp đó là gì?

**► 7.** $[M27]$ Trong phân tích của chúng ta về Thuật toán M, chúng ta đã giả sử rằng tất cả các $X[k]$ đều phân biệt. Thay vào đó, giả sử rằng chúng ta chỉ đưa ra giả thiết yếu hơn là $X[1], X[2], \dots, X[n]$ chứa đúng $m$ giá trị phân biệt; ngoài ràng buộc này ra thì các giá trị là ngẫu nhiên. Phân phối xác suất của $A$ trong trường hợp này là gì?

**► 8.** $[M20]$ Giả sử rằng mỗi $X[k]$ được lấy ngẫu nhiên từ một tập hợp gồm $M$ phần tử phân biệt, sao cho mỗi một trong số $M^n$ cách chọn khả dĩ cho $X[1], X[2], \dots, X[n]$ đều được coi là đồng khả năng. Xác suất để tất cả các $X[k]$ đều phân biệt là bao nhiêu?

**9.** $[M25]$ Tổng quát hóa kết quả của bài tập trước để tìm một công thức cho xác suất có đúng $m$ giá trị phân biệt xuất hiện trong số các phần tử $X$. Hãy biểu diễn câu trả lời của bạn theo các số Stirling.

**10.** $[M20]$ Kết hợp kết quả của ba bài tập đứng liền trước để thu được một công thức cho xác suất $A = k$ dưới giả thiết rằng mỗi phần tử $X$ được chọn ngẫu nhiên từ một tập hợp gồm $M$ đối tượng.

**► 11.** $[M15]$ Điều gì sẽ xảy ra với các bán bất biến của một phân phối nếu chúng ta thay đổi $G(z)$ thành $F(z) = z^n G(z)$?

**12.** $[HM21]$ Khi $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$ biểu diễn một phân phối xác suất, các đại lượng $M_n = \sum_k k^n p_k$ và $m_n = \sum_k (k - M_1)^n p_k$ lần lượt được gọi là "mômen bậc $n$" ("$n$th moment") và "mômen quy tâm bậc $n$" ("$n$th central moment"). Hãy chỉ ra rằng $G(e^t) = 1 + M_1 t + M_2 t^2/2! + \dots$; sau đó sử dụng công thức Arbogast (bài tập 1.2.5–21) để chỉ ra rằng

$$\kappa_n = \sum_{\substack{k_1, k_2, \dots, k_n \ge 0 \\ k_1 + 2k_2 + \dots = n}} \frac{(-1)^{k_1 + k_2 + \dots + k_n - 1} n!\,(k_1 + k_2 + \dots + k_n - 1)!}{k_1!\,1!^{k_1} k_2!\,2!^{k_2} \dots k_n!\,n!^{k_n}} M_1^{k_1} M_2^{k_2} \dots M_n^{k_n}.$$

Nói riêng, $\kappa_1 = M_1$, $\kappa_2 = M_2 - M_1^2$ (như chúng ta đã biết), $\kappa_3 = M_3 - 3M_1 M_2 + 2M_1^3$, và $\kappa_4 = M_4 - 4M_1 M_3 + 12M_1^2 M_2 - 3M_2^2 - 6M_1^4$. Các biểu thức tương tự cho $\kappa_n$ theo các mômen quy tâm $m_2, m_3, \dots$ là gì, khi $n \ge 2$?

**13.** $[HM38]$ Một dãy các hàm sinh xác suất $G_n(z)$ với các giá trị trung bình $\mu_n$ và các độ lệch chuẩn $\sigma_n$ được gọi là *tiến tới một phân phối chuẩn* (*approach a normal distribution*) nếu

$$\lim_{n \to \infty} e^{-it\mu_n/\sigma_n} G_n\bigl(e^{it/\sigma_n}\bigr) = e^{-t^2/2}$$

với mọi giá trị thực của $t$. Sử dụng $G_n(z)$ như được cho bởi Phương trình $(8)$, hãy chỉ ra rằng $G_n(z)$ tiến tới một phân phối chuẩn.

*Lưu ý:* Khái niệm "tiến tới phân phối chuẩn", như được định nghĩa ở đây, có thể được chứng minh là tương đương với sự kiện

$$\lim_{n \to \infty} \text{xác suất }\left(\frac{X_n - \mu_n}{\sigma_n} \le x\right) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^x e^{-t^2/2}\,dt,$$

trong đó $X_n$ là một đại lượng ngẫu nhiên có các xác suất được xác định bởi $G_n(z)$. Đây là một trường hợp đặc biệt của "định lý liên tục" ("continuity theorem") quan trọng của P. Lévy, một kết quả cơ bản trong lý thuyết xác suất toán học. Một phép chứng minh cho định lý của Lévy sẽ đưa chúng ta đi khá xa khỏi chủ đề chính, mặc dù nó không phải là cực kỳ khó [ví dụ, xem *Limit Distributions for Sums of Independent Random Variables* của B. V. Gnedenko và A. N. Kolmogorov, bản dịch tiếng Anh của K. L. Chung (Reading, Mass.: Addison–Wesley, 1954)].

<!-- [Vol. 1 | Book Page 106 | PDF Page 122] -->

**14.** $[HM30]$ (A. De Moivre.) Sử dụng các quy ước của bài tập trước, hãy chỉ ra rằng phân phối nhị thức $G_n(z)$ được cho bởi Phương trình $(18)$ tiến tới phân phối chuẩn.

**15.** $[HM23]$ Khi xác suất để một đại lượng nào đó nhận giá trị $k$ bằng $e^{-\mu}(\mu^k/k!)$, nó được gọi là có *phân phối Poisson với giá trị trung bình $\mu$* (*Poisson distribution with mean $\mu$*).
- a) Hàm sinh cho tập hợp các xác suất này là gì?
- b) Giá trị của các bán bất biến là bao nhiêu?
- c) Chỉ ra rằng khi $n \to \infty$, phân phối Poisson với giá trị trung bình $np$ tiến tới phân phối chuẩn theo nghĩa của bài tập 13.

**16.** $[M25]$ Giả sử $X$ là một biến ngẫu nhiên có các giá trị là một *hỗn hợp* (*mixture*) của các phân phối xác suất được sinh bởi $g_1(z), g_2(z), \dots, g_r(z)$, theo nghĩa là nó sử dụng $g_k(z)$ với xác suất $p_k$, trong đó $p_1 + p_2 + \dots + p_r = 1$. Hàm sinh cho $X$ là gì? Hãy biểu diễn giá trị trung bình và phương sai của $X$ theo các giá trị trung bình và phương sai của $g_1, g_2, \dots, g_r$.

**► 17.** $[M27]$ Giả sử $f(z)$ và $g(z)$ là các hàm sinh biểu diễn các phân phối xác suất.
- a) Chỉ ra rằng $h(z) = g\bigl(f(z)\bigr)$ cũng là một hàm sinh biểu diễn một phân phối xác suất.
- b) Giải thích ý nghĩa của $h(z)$ theo $f(z)$ và $g(z)$. (*Ý nghĩa* của các xác suất được biểu diễn bởi các hệ số của $h(z)$ là gì?)
- c) Đưa ra các công thức cho giá trị trung bình và phương sai của $h$ theo giá trị trung bình và phương sai của $f$ và $g$.

**18.** $[M28]$ Giả sử rằng các giá trị phân biệt mà $X[1], X[2], \dots, X[n]$ nhận được trong Thuật toán M bao gồm đúng $k_1$ số một, $k_2$ số hai, $\dots$, $k_n$ số $n$, được sắp xếp theo thứ tự ngẫu nhiên. (Ở đây

$$k_1 + k_2 + \dots + k_n = n.$$

Giả thiết trong phần chính văn là $k_1 = k_2 = \dots = k_n = 1$.) Hãy chỉ ra rằng trong tình huống tổng quát hóa này, hàm sinh $(8)$ trở thành

$$\left(\frac{k_{n-1}z + k_n}{k_{n-1} + k_n}\right)\left(\frac{k_{n-2}z + k_{n-1} + k_n}{k_{n-2} + k_{n-1} + k_n}\right)\dots\left(\frac{k_1 z + k_2 + \dots + k_n}{k_1 + k_2 + \dots + k_n}\right),$$

sử dụng quy ước $0/0 = 1$.

**19.** $[M21]$ Nếu $a_k > a_j$ với $1 \le j < k$, chúng ta nói rằng $a_k$ là một *cực đại từ trái sang phải* (*left-to-right maximum*) của dãy $a_1 a_2 \dots a_n$. Giả sử $a_1 a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$, và gọi $b_1 b_2 \dots b_n$ là hoán vị ngược, sao cho $a_k = l$ khi và chỉ khi $b_l = k$. Hãy chỉ ra rằng $a_k$ là một cực đại từ trái sang phải của $a_1 a_2 \dots a_n$ khi và chỉ khi $k$ là một cực tiểu từ phải sang trái (right-to-left minimum) của $b_1 b_2 \dots b_n$.

**► 20.** $[M22]$ Giả sử chúng ta muốn tính $\max\bigl\{|a_1 - b_1|, |a_2 - b_2|, \dots, |a_n - b_n|\bigr\}$ khi $b_1 \le b_2 \le \dots \le b_n$. Hãy chỉ ra rằng chỉ cần tính $\max\{m_L, m_R\}$ là đủ, trong đó

$$\begin{aligned}
m_L &= \max\bigl\{a_k - b_k \mid a_k \text{ là một cực đại từ trái sang phải của } a_1, a_2 \dots a_n\bigr\}, \\
m_R &= \max\bigl\{b_k - a_k \mid a_k \text{ là một cực tiểu từ phải sang trái của } a_1, a_2 \dots a_n\bigr\}.
\end{aligned}$$

[Như vậy, nếu các $a$ có thứ tự ngẫu nhiên, số lượng các chỉ số $k$ mà tại đó cần phải thực hiện một phép trừ chỉ vào khoảng $2\ln n$.]

**► 21.** $[HM21]$ Gọi $X$ là số lần mặt ngửa xuất hiện khi một đồng xu ngẫu nhiên được tung $n$ lần, với hàm sinh $(18)$. Hãy sử dụng $(25)$ để chứng minh rằng

$$\operatorname{Pr}\bigl(X \ge n(p + \epsilon)\bigr) \le e^{-\epsilon^2 n / (2q)}$$

khi $\epsilon \ge 0$, và thu nhận một ước lượng tương tự cho $\operatorname{Pr}\bigl(X \le n(p - \epsilon)\bigr)$.

<!-- [Vol. 1 | Book Page 107 | PDF Page 123] -->

**► 22.** $[HM22]$ Giả sử $X$ có hàm sinh $(q_1 + p_1 z)(q_2 + p_2 z)\dots(q_n + p_n z)$, trong đó $p_k + q_k = 1$ với $1 \le k \le n$. Đặt $\mu = \operatorname{E} X = p_1 + p_2 + \dots + p_n$. (a) Chứng minh rằng

$$\begin{aligned}
\operatorname{Pr}(X \le \mu r) &\le (r^{-r} e^{r-1})^\mu, && \text{khi } 0 < r \le 1; \\
\operatorname{Pr}(X \ge \mu r) &\le (r^{-r} e^{r-1})^\mu, && \text{khi } r \ge 1.
\end{aligned}$$

(b) Biểu diễn các vế phải của những ước lượng này dưới dạng thuận tiện khi $r \approx 1$.
(c) Chỉ ra rằng nếu $r$ đủ lớn thì chúng ta có $\operatorname{Pr}(X \ge \mu r) \le 2^{-\mu r}$.

**23.** $[HM23]$ Ước lượng các xác suất đuôi cho một biến ngẫu nhiên có *phân phối nhị thức âm* (*negative binomial distribution*) được sinh bởi $(q - pz)^{-n}$, trong đó $q = p + 1$.
