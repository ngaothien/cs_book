<!-- [Vol. 4B | Book Page 344 | PDF Page 364] -->
<a id="page-344"></a>

  - **f)** Cho bất kỳ phân phối xác suất nào như trong bài tập 306(k), đặt $a = \lceil \lg t \rceil$ và $b = \lceil \lg 1/q_t \rceil$, trong đó $t/q_t = L$; do đó $L \le 2^{a+b} < 4L$. Chứng minh rằng nếu chiến lược của bài tập 307 được sử dụng với $N_j = S_j$, ta có
    $$\operatorname{E} X \le \Sigma(a, b, 1) + \sum_{k \ge 1} Q^k\bigl(\Sigma(a, b, k + 1) - \Sigma(a, b, k)\bigr), \quad \text{trong đó } Q = (1 - q_{2^a})^{2^b}.$$
  - **g)** Do đó $\langle S_n \rangle$ cho $\operatorname{E} X < 13l\lg l + 49l$, với mọi phân phối xác suất.

- **309.** \[20\] Bài tập 293 giải thích cách sử dụng dãy nhân đôi miễn cưỡng với Thuật toán C. Thuật toán C có phải là một thuật toán Las Vegas không?

- **310.** \[*M25*\] Giải thích cách tính “dãy Fibonacci miễn cưỡng”
  $$1, 1, 2, 1, 2, 3, 1, 1, 2, 3, 5, 1, 1, 2, 1, 2, 3, 5, 8, 1, 1, 2, 1, 2, 3, 1, 1, 2, 3, 5, 8, 13, 1, \dots,$$
  vốn hơi giống với (130) và hữu ích như trong bài tập 308, nhưng các phần tử của nó là các số Fibonacci thay vì các lũy thừa của $2$.

- **311.** \[21\] Tính các giá trị xấp xỉ của $\operatorname{E} X$ cho $100$ phân phối xác suất của bài tập 306(b) khi $n = l = 100$, sử dụng phương pháp của bài tập 307 với các dãy $\langle S_n \rangle$ của bài tập 308 và $\langle S_n' \rangle$ của bài tập 310. Đồng thời xét dãy “nhân đôi thước kẻ” (ruler doubling) $\langle R_n \rangle$ dễ sinh hơn, trong đó $R_n = n \mathbin{\&} -n = 2^{\rho n}$. Dãy nào là tốt nhất?

- **312.** \[*HM24*\] Đặt $T(m, n) = \operatorname{E} X$ khi phương pháp nhân đôi miễn cưỡng được áp dụng cho phân phối xác suất được định nghĩa trong bài tập 306(b). Hãy biểu diễn $T(m, n)$ theo các hàm sinh trong bài tập 308(c).

- **► 313.** \[22\] Thuật toán W luôn lật một literal không tốn chi phí (cost-free literal) nếu có mặt một literal như vậy trong $C_j$, mà không xét đến tham số $p$ của nó. Chứng minh rằng một phép lật như vậy luôn làm giảm số lượng mệnh đề chưa thỏa mãn, $r$; nhưng nó có thể *làm tăng* khoảng cách từ $x$ đến nghiệm gần nhất.

- **► 314.** \[36\] (H. H. Hoos, 1998.) Nếu các mệnh đề đã cho là thỏa mãn được, và nếu $p > 0$, liệu có thể có một $x$ ban đầu mà với nó Thuật toán W luôn lặp vô hạn không?

- **315.** \[*M18*\] Giá trị nào của $p$ là thích hợp trong Định lý J khi $d = 1$?

- **316.** \[*HM20*\] Định lý J có phải là hệ quả của Định lý L không?

- **► 317.** \[*M26*\] Đặt $\alpha(G) = \Pr(\overline{A}_1 \cap \cdots \cap \overline{A}_m)$ dưới các giả thiết của (133), khi $p_i = p = (d - 1)^{d-1}/d^d$ với $1 \le i \le m$ và mỗi đỉnh của $G$ có bậc tối đa là $d > 1$. Chứng minh bằng quy nạp theo $m$ rằng $\alpha(G) > 0$ và $\alpha(G) > \frac{d-1}{d}\alpha(G \setminus v)$ khi $v$ có bậc $< d$.

- **318.** \[*HM27*\] (J. B. Shearer.) Chứng minh rằng Định lý J là kết quả tốt nhất có thể thuộc loại này: Nếu $p > (d - 1)^{d-1}/d^d$ và $d > 1$, tồn tại một đồ thị $G$ có bậc lớn nhất $d$ sao cho $(p, \dots, p) \notin \mathcal{R}(G)$. *Gợi ý:* Xét các cây $t$-phân đầy đủ, trong đó $t = d - 1$.

- **319.** \[*HM20*\] Chứng minh rằng $pde < 1$ kéo theo $p \le (d - 1)^{d-1}/d^d$.

- **320.** \[*M24*\] Cho một đồ thị phụ thuộc lệch (lopsidependency graph) $G$, *ngưỡng xuất hiện* (occurrence threshold) $\rho(G)$ là giá trị nhỏ nhất $p$ sao cho đôi khi không thể tránh được tất cả các biến cố khi mỗi biến cố xảy ra với xác suất $p$. Ví dụ, đa thức Möbius cho đường đi $P_3$ là $1 - p_1 - p_2 - p_3 + p_1 p_3$; vì vậy ngưỡng xuất hiện là $\phi^{-2}$, giá trị $p$ nhỏ nhất thỏa mãn $1 - 3p + p^2 \le 0$.

  - **a)** Chứng minh rằng ngưỡng xuất hiện cho $P_m$ là $1/(4\cos^2 \frac{\pi}{m+2})$.
  - **b)** Ngưỡng xuất hiện cho đồ thị chu trình $C_m$ là bao nhiêu?

- **321.** \[*M24*\] Giả sử mỗi biến cố trong bốn biến cố ngẫu nhiên $A$, $B$, $C$, $D$ xảy ra với xác suất $p$, trong đó $\{A, C\}$ và $\{B, D\}$ là độc lập. Theo bài tập 320(b) với $m = 4$, tồn tại một phân phối đồng thời của $(A, B, C, D)$ sao cho ít nhất một trong các biến cố luôn xảy ra, bất cứ khi nào $p \ge (2 - \sqrt{2})/2 \approx 0.293$. Hãy chỉ ra một phân phối như vậy khi $p = 3/10$.

<!-- [Vol. 4B | Book Page 345 | PDF Page 365] -->
<a id="page-345"></a>

- **► 322.** \[*HM35*\] (K. Kolipaka và M. Szegedy, 2011.) Đáng ngạc nhiên là bài tập trước *không thể* giải được trong bối cảnh của Thuật toán M! Giả sử ta có các biến ngẫu nhiên độc lập $(W, X, Y, Z)$ sao cho $A$ phụ thuộc vào $W$ và $X$, $B$ phụ thuộc vào $X$ và $Y$, $C$ phụ thuộc vào $Y$ và $Z$, $D$ phụ thuộc vào $Z$ và $W$. Ở đây $W$ bằng $j$ với xác suất $w_j$ với mọi số nguyên $j$; $X$, $Y$, và $Z$ cũng tương tự. Bài tập này sẽ chứng minh rằng ràng buộc $\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}$ luôn thỏa mãn được, ngay cả khi $p$ lớn tới $0.333$.

  - **a)** Biểu diễn xác suất $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D})$ theo một cách thuận tiện.
  - **b)** Giả sử có một phân phối của $W$, $X$, $Y$, $Z$ với $\Pr(A) = \Pr(B) = \Pr(C) = \Pr(D) = p$ và $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}) = 0$. Chứng minh rằng có mười giá trị sao cho
    $$\begin{aligned}
    0 \le a, b, c, d, a', b', c', d' &\le 1, &\qquad 0 < \mu, \nu &< 1, \\
    \mu a + (1 - \mu)a' &\le p, &\qquad \mu b + (1 - \mu)b' &\le p, \\
    \nu c + (1 - \nu)c' &\le p, &\qquad \nu d + (1 - \nu)d' &\le p, \\
    a + d \ge 1 \text{ hoặc } b + c &\ge 1, &\qquad a + d' \ge 1 \text{ hoặc } b + c' &\ge 1, \\
    a' + d \ge 1 \text{ hoặc } b' + c &\ge 1, &\qquad a' + d' \ge 1 \text{ hoặc } b' + c' &\ge 1.
    \end{aligned}$$
  - **c)** Tìm tất cả các nghiệm của các ràng buộc đó khi $p = 1/3$.
  - **d)** Chuyển đổi các nghiệm đó thành các phân phối có $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}) = 0$.

- **323.** \[10\] Vết (trace) nào đứng trước $ccb$ trong danh sách (135)?

- **► 324.** \[22\] Cho một vết $\alpha = x_1 x_2 \dots x_n$ đối với một đồ thị $G$, hãy giải thích cách tìm tất cả các xâu $\beta$ tương đương với $\alpha$, sử dụng Thuật toán 7.2.1.2V. Có bao nhiêu xâu tạo ra (136)?

- **► 325.** \[20\] Một *định hướng phi chu trình* (acyclic orientation) của một đồ thị $G$ là một phép gán hướng cho mỗi cạnh của nó sao cho đồ thị có hướng thu được không có chu trình có hướng. Chứng minh rằng số lượng vết đối với $G$ là các *hoán vị* của các đỉnh (với mỗi đỉnh xuất hiện đúng một lần trong vết) bằng số lượng định hướng phi chu trình của $G$.

- **326.** \[20\] Đúng hay sai: Nếu $\alpha$ và $\beta$ là các vết với $\alpha = \beta$, thì $\alpha^R = \beta^R$. (Xem (137).)

- **► 327.** \[22\] Thiết kế một thuật toán để nhân hai vết $\alpha$ và $\beta$, khi sự xung đột (clashing) được định nghĩa bởi các tập lãnh thổ $T(a)$ trong một vũ trụ $U$ nào đó. Giả sử rằng $U$ nhỏ (chẳng hạn $|U| \le 64$), sao cho có thể dùng các phép toán trên bit để biểu diễn các lãnh thổ.

- **328.** \[20\] Tiếp tục bài tập 327, thiết kế một thuật toán tính $\alpha / \beta$. Chính xác hơn, nếu $\beta$ là một nhân tử phải của $\alpha$, theo nghĩa $\alpha = \gamma\beta$ với một vết $\gamma$ nào đó, thuật toán của bạn cần tính $\gamma$; ngược lại nó cần báo cáo rằng $\beta$ *không* phải là một nhân tử phải.

- **329.** \[21\] Tương tự, thiết kế một thuật toán hoặc tính $\alpha \setminus \beta$ hoặc báo cáo rằng $\alpha$ không phải là một nhân tử trái của $\beta$.

- **► 330.** \[21\] Cho một đồ thị bất kỳ $G$, hãy giải thích cách định nghĩa các tập lãnh thổ $T(a)$ cho các đỉnh $a$ của nó sao cho ta có $a = b$ hoặc $a \mathrel{\text{---}} b$ khi và chỉ khi $T(a) \cap T(b) \ne \emptyset$. (Do đó các vết luôn có thể được mô hình hóa bằng các sự chất đống (empilements) của các quân cờ.) Trong những hoàn cảnh nào thì có thể làm điều này với $|T(a)| = 2$ cho mọi $a$, như trong ví dụ (136) của văn bản chính?

- **331.** \[*M20*\] Điều gì xảy ra nếu vế phải của (139) được khai triển mà không cho phép *bất kỳ* biến nào giao hoán với nhau?

- **332.** \[20\] Khi một vết được biểu diễn bởi xâu nhỏ nhất theo thứ tự từ điển của nó, không có chữ cái nào trong xâu đại diện đó được theo sau bởi một chữ cái nhỏ hơn mà nó giao hoán được. (Ví dụ, không có chữ $c$ nào được theo sau bởi $a$ trong (135), bởi vì ta có thể thu được một xâu tương đương nhỏ hơn bằng cách đổi $ca$ thành $ac$.)

  Ngược lại, cho một tập các chữ cái được sắp thứ tự bất kỳ, trong đó một số chữ cái giao hoán với nhau, xét tất cả các xâu không có chữ cái nào được theo sau bởi một chữ cái nhỏ hơn mà nó giao hoán được. Có phải mọi xâu như vậy đều là xâu nhỏ nhất theo thứ tự từ điển trong vết của nó không?

<!-- [Vol. 4B | Book Page 346 | PDF Page 366] -->
<a id="page-346"></a>

- **► 333.** \[*M20*\] (Carlitz, Scoville, và Vaughan, 1976.) Giả sử $D$ là một đồ thị có hướng trên $\{1, \dots, m\}$, và $A$ là tập hợp tất cả các xâu $a_{j_1} \dots a_{j_n}$ sao cho $j_i \longrightarrow j_{i+1}$ trong $D$ với $1 \le i < n$. Tương tự giả sử $B$ là tập hợp tất cả các xâu $a_{j_1} \dots a_{j_n}$ sao cho $j_i \not\longrightarrow j_{i+1}$ với $1 \le i < n$. Chứng minh rằng
  $$\sum_{\alpha \in A} \alpha = 1 \Bigm/ \sum_{\beta \in B} (-1)^{|\beta|} \beta = \sum_{k \ge 0} \biggl(1 - \sum_{\beta \in B} (-1)^{|\beta|} \beta\biggr)^{\!k}$$
  là một đồng nhất thức trong các biến không giao hoán $\{a_1, \dots, a_m\}$. (Ví dụ, ta có
  $$1 + a + b + ab + ba + aba + bab + \cdots = \sum_{k \ge 0} (a + b - aa - bb + aaa + bbb - \cdots)^k$$
  trong trường hợp $m = 2$, $1 \not\longrightarrow 1$, $1 \longrightarrow 2$, $2 \longrightarrow 1$, $2 \not\longrightarrow 2$.)

- **► 334.** \[25\] Thiết kế một thuật toán để sinh tất cả các vết có độ dài $n$ tương ứng với một đồ thị đã cho trên bảng chữ cái $\{1, \dots, m\}$, biểu diễn mỗi vết bằng xâu nhỏ nhất theo thứ tự từ điển của nó.

- **335.** \[*HM26*\] Nếu các đỉnh của $G$ có thể được sắp thứ tự sao cho $x < y < z$ và $x \not\mathrel{\text{---}} y$ và $y \not\mathrel{\text{---}} z$ kéo theo $x \not\mathrel{\text{---}} z$, hãy chứng minh rằng chuỗi Möbius $M_G$ có thể được biểu diễn dưới dạng một định thức. Ví dụ,
  $$\text{nếu}\quad G = \begin{matrix} a\,\circ\!\text{---}\!\circ\,b \\ \ \ \,|\phantom{\text{---}}|\ \ \, \\ c\,\circ\!\text{---}\!\circ\,d \\ \ \ \,|\phantom{\text{---}}|\ \ \, \\ e\,\circ\!\text{---}\!\circ\,f \end{matrix} \quad\text{thì}\quad M_G = \det\begin{pmatrix}
  1 - a & -b & -c & 0 & 0 & 0 \\
  -a & 1 - b & 0 & -d & 0 & 0 \\
  -a & -b & 1 - c & -d & -e & 0 \\
  -a & -b & -c & 1 - d & 0 & -f \\
  -a & -b & -c & -d & 1 - e & -f \\
  -a & -b & -c & -d & -e & 1 - f
  \end{pmatrix}.$$

- **► 336.** \[*M20*\] Nếu các đồ thị $G$ và $H$ trên các đỉnh phân biệt có các chuỗi Möbius $M_G$ và $M_H$, thì các chuỗi Möbius cho (a) $G \oplus H$ và (b) $G \mathrel{\text{---}} H$ là gì?

- **337.** \[*M20*\] Giả sử ta thu được đồ thị $G'$ từ $G$ bằng cách thay thế một clique các đỉnh $\{a_1, \dots, a_k\}$ cho một đỉnh $a$ nào đó, rồi thêm các cạnh từ $a_j$ tới mỗi đỉnh kề của $a$ với $1 \le j \le k$. Hãy mô tả mối quan hệ giữa $M_{G'}$ và $M_G$.

- **338.** \[*M21*\] Chứng minh đồng nhất thức tổng quát của Viennot (144) cho các vết có ràng buộc nguồn (source-constrained traces).

- **► 339.** \[*HM26*\] (G. Viennot.) Bài tập này khám phá việc phân tích nhân tử các vết thành các hình chóp (pyramids).

  - **a)** Mỗi chữ cái $x_j$ của một vết đã cho $\alpha = x_1 \dots x_n$ nằm ở đỉnh của một hình chóp duy nhất $\beta_j$ sao cho $\beta_j$ là một nhân tử trái của $\alpha$. Ví dụ, trong vết $bcebafdc$ của (136), các hình chóp $\beta_1$, $\dots$, $\beta_8$ lần lượt là $b$, $bc$, $e$, $bcb$, $bcba$, $ef$, $bced$, và $bcebdc$. Hãy giải thích một cách trực quan cách tìm các nhân tử trái hình chóp này từ sự chất đống (empilement) của $\alpha$.
  - **b)** Một *vết có nhãn* (labeled trace) là một phép gán các số phân biệt cho các chữ cái của một vết; ví dụ, $abca$ có thể trở thành $a_4 b_7 c_6 a_3$. Một *hình chóp có nhãn* (labeled pyramid) là trường hợp đặc biệt khi phần tử trên cùng của hình chóp được yêu cầu phải có nhãn nhỏ nhất. Chứng minh rằng mọi vết có nhãn đều phân tích được một cách duy nhất thành các hình chóp có nhãn mà các nhãn trên cùng của chúng có thứ tự tăng dần. (Ví dụ, $b_6 c_2 e_4 b_7 a_8 f_5 d_1 c_3 = b_6 c_2 e_4 d_1 \cdot b_7 a_8 c_3 \cdot f_5$.)
  - **c)** Giả sử có $t_n$ vết có độ dài $n$, và $p_n$ hình chóp. Khi đó có $T_n = n!\,t_n$ vết có nhãn và $P_n = (n - 1)!\,p_n$ hình chóp có nhãn (bởi vì chỉ có thứ tự tương đối của các nhãn là có ý nghĩa). Đặt $T(z) = \sum_{n \ge 0} T_n z^n/n!$ và $P(z) = \sum_{n \ge 1} P_n z^n/n!$, hãy chứng minh rằng số lượng vết có nhãn có độ dài $n$ mà phân tích nhân tử ở phần (b) có đúng $l$ hình chóp là $n!\,[z^n]\,P(z)^l/l!$.
  - **d)** Hệ quả là $T(z) = e^{P(z)}$.
  - **e)** Do đó (và đây là điểm mấu chốt!) $\ln M_G(z) = -\sum_{n \ge 1} p_n z^n/n$.

<!-- [Vol. 4B | Book Page 347 | PDF Page 367] -->
<a id="page-347"></a>

- **► 340.** \[*M20*\] Nếu ta gán một trọng số $w(\sigma)$ cho mỗi hoán vị vòng quanh $\sigma$, thì mỗi hoán vị $\pi$ có một trọng số $w(\pi)$ là tích các trọng số của các chu trình của nó. Ví dụ, nếu $\pi = \binom{1\ 2\ 3\ 4\ 5\ 6\ 7}{3\ 1\ 4\ 2\ 7\ 6\ 5} = (1\,3\,4\,2)(5\,7)(6)$ thì $w(\pi) = w((1\,3\,4\,2))w((5\,7))w((6))$.

  *Đa thức hoán vị* (permutation polynomial) của một tập hợp $S$ là tổng của $w(\pi)$ trên tất cả các hoán vị của $S$. Cho một ma trận $n \times n$ bất kỳ $A = (a_{ij})$, hãy chứng minh rằng có thể định nghĩa các trọng số chu trình thích hợp sao cho đa thức hoán vị của $\{1, \dots, n\}$ là định thức của $A$.

- **341.** \[*M25*\] *Đa thức đối hợp* (involution polynomial) của một tập hợp $S$ là trường hợp đặc biệt của đa thức hoán vị khi các trọng số chu trình có dạng $w_{jj} x$ cho $1$-chu trình $(j)$ và $-w_{ij}$ cho $2$-chu trình $(i\,j)$, ngược lại $w(\sigma) = 0$. Ví dụ, đa thức đối hợp của $\{1, 2, 3, 4\}$ là $w_{11} w_{22} w_{33} w_{44} x^4 - w_{11} w_{22} w_{34} x^2 - w_{11} w_{23} w_{44} x^2 - w_{11} w_{24} w_{33} x^2 - w_{12} w_{33} w_{44} x^2 - w_{13} w_{22} w_{44} x^2 - w_{14} w_{22} w_{33} x^2 + w_{12} w_{34} + w_{13} w_{24} + w_{14} w_{23}$.

  Chứng minh rằng, nếu $w_{ij} > 0$ với $1 \le i \le j \le n$, đa thức đối hợp của $\{1, \dots, n\}$ có $n$ nghiệm thực phân biệt. *Gợi ý:* Hãy chứng minh thêm rằng, nếu các nghiệm đối với $\{1, \dots, n - 1\}$ là $q_1 < \cdots < q_{n-1}$, thì các nghiệm $r_k$ đối với $\{1, \dots, n\}$ thỏa mãn $r_1 < q_1 < r_2 < \cdots < q_{n-1} < r_n$.

- **342.** \[*HM25*\] (Cartier và Foata, 1969.) Giả sử $G_n$ là đồ thị có các đỉnh là $\sum_{k=1}^n \binom{n}{k}(k - 1)!$ hoán vị vòng quanh của các tập con của $\{1, \dots, n\}$, với $\sigma \mathrel{\text{---}} \tau$ khi $\sigma$ và $\tau$ giao nhau. Ví dụ, các đỉnh của $G_3$ là $(1)$, $(2)$, $(3)$, $(12)$, $(13)$, $(23)$, $(123)$, $(132)$; và chúng đôi một kề nhau ngoại trừ $(1) \not\mathrel{\text{---}} (2)$, $(1) \not\mathrel{\text{---}} (3)$, $(1) \not\mathrel{\text{---}} (23)$, $(2) \not\mathrel{\text{---}} (3)$, $(2) \not\mathrel{\text{---}} (13)$, $(12) \not\mathrel{\text{---}} (3)$. Hãy tìm một mối quan hệ đẹp đẽ giữa $M_{G_n}$ và đa thức đặc trưng của một ma trận $n \times n$.

- **► 343.** \[*M25*\] Nếu $G$ là một cograph bất kỳ, hãy chứng minh rằng $(p_1, \dots, p_m) \in \mathcal{R}(G)$ khi và chỉ khi ta có $M_G(p_1, \dots, p_m) > 0$. Hãy chỉ ra một đồ thị không phải cograph mà khẳng định sau *không* đúng.

- **344.** \[*M33*\] Cho một đồ thị $G$ như trong Định lý S, giả sử $B_1$, $\dots$, $B_m$ có phân phối xác suất đồng thời của bài tập MPR–31, với $\pi_I = 0$ bất cứ khi nào $I$ chứa các đỉnh phân biệt $\{i, j\}$ với $i \mathrel{\text{---}} j$, ngược lại $\pi_I = \prod_{i \in I} p_i$.

  - **a)** Chứng minh rằng phân phối này là hợp lệ (xem bài tập MPR–32) nếu $(p_1, \dots, p_m) \in \mathcal{R}(G)$.
  - **b)** Chứng minh rằng “phân phối cực trị” này cũng thỏa mãn điều kiện (147).
  - **c)** Đặt $\beta(G) = \Pr(\overline{B}_1 \cap \cdots \cap \overline{B}_m)$. Nếu $J \subseteq \{1, \dots, m\}$, hãy biểu diễn $\beta(G|J)$ theo $M_G$.
  - **d)** Định nghĩa $\alpha(G)$ như trong bài tập 317, với các biến cố $A_j$ thỏa mãn (133) và các xác suất $(p_1, \dots, p_m) \in \mathcal{R}(G)$, hãy chứng minh rằng $\alpha(G|J) \ge \beta(G|J)$ với mọi $J \subseteq \{1, \dots, m\}$.
  - **e)** Nếu $p_i$ thỏa mãn (134), hãy chứng minh rằng $\beta(G|J) \ge \prod_{j \in J} (1 - \theta_j)$.

- **345.** \[*M30*\] Xây dựng các biến cố không thể tránh được thỏa mãn (147) khi $(p_1, \dots, p_m) \notin \mathcal{R}(G)$.

- **► 346.** \[*HM28*\] Viết (142) dưới dạng $M_G = M_{G \setminus a}(1 - a K_{a,G})$ trong đó $K_{a,G} = M_{G \setminus a^*} / M_{G \setminus a}$.

  - **a)** Nếu $(p_1, \dots, p_m) \in \mathcal{R}(G)$, hãy chứng minh rằng $K_{a,G}$ là đơn điệu theo tất cả các tham số của nó: Nó không tăng nếu bất kỳ tham số nào trong $p_1$, $\dots$, $p_m$ bị giảm đi.
  - **b)** Khai thác sự kiện này để thiết kế một thuật toán tính $M_G(p_1, \dots, p_m)$ và quyết định xem $(p_1, \dots, p_m) \in \mathcal{R}(G)$ hay không, khi biết một đồ thị $G$ và các xác suất $(p_1, \dots, p_m)$. Minh họa thuật toán của bạn trên đồ thị $G = P_3 \mathbin{\square} P_2$ của bài tập 335.

- **► 347.** \[*M28*\] Một đồ thị được gọi là *đồ thị dây cung* (chordal) khi nó không có chu trình cảm sinh $C_k$ với $k > 3$. Tương đương (xem Mục 7.4.2), một đồ thị là đồ thị dây cung khi và chỉ khi các cạnh của nó có thể được định nghĩa bởi các tập lãnh thổ $T(a)$ cảm sinh các đồ thị con liên thông của một cây nào đó. Ví dụ, các đồ thị đoạn thẳng và các rừng là đồ thị dây cung.

  - **a)** Ta nói rằng một đồ thị là *được sắp thứ tự cây* (tree-ordered) nếu các đỉnh của nó có thể được sắp xếp thành các nút của một rừng sao cho
    $$\begin{aligned}
    a \mathrel{\text{---}} b &\text{ kéo theo } a \succ b \text{ hoặc } b \succ a; \\
    a \succ b \succ c \text{ và } a \mathrel{\text{---}} c &\text{ kéo theo } a \mathrel{\text{---}} b.
    \end{aligned} \tag{$*$}$$

<!-- [Vol. 4B | Book Page 348 | PDF Page 368] -->
<a id="page-348"></a>

    (Ở đây ‘$a \succ b$’ có nghĩa là $a$ là một tổ tiên thực sự của $b$ trong rừng.) Chứng minh rằng mọi đồ thị được sắp thứ tự cây đều là đồ thị dây cung.
  - **b)** Ngược lại, chứng minh rằng mọi đồ thị dây cung đều có thể được sắp thứ tự cây.
  - **c)** Chứng minh rằng thuật toán trong bài tập trước trở nên khá đơn giản khi được áp dụng cho một đồ thị được sắp thứ tự cây, nếu $a$ được khử trước $b$ bất cứ khi nào $a \succ b$.
  - **d)** Hệ quả là Định lý L có thể được làm mạnh lên đáng kể khi $G$ là một đồ thị dây cung: *Khi $G$ được sắp thứ tự cây bởi $\succ$, véctơ xác suất $(p_1, \dots, p_m)$ thuộc $\mathcal{R}(G)$ khi và chỉ khi có các số $0 \le \theta_1, \dots, \theta_m < 1$ sao cho*
    $$p_i = \theta_i \prod_{i \mathrel{\text{---}} j \text{ trong } G,\ i \succ j} (1 - \theta_j).$$

- **348.** \[*HM26*\] (A. Pringsheim, 1894.) Chứng minh rằng bất kỳ chuỗi lũy thừa nào $f(z) = \sum_{n=0}^\infty a_n z^n$ với $a_n \ge 0$ và bán kính hội tụ $\rho$, trong đó $0 < \rho < \infty$, đều có một điểm kỳ dị tại $z = \rho$.

- **► 349.** \[*M24*\] Phân tích *chính xác* Thuật toán M trong hai ví dụ được xét trong văn bản chính (xem (150)): Với mỗi véctơ nhị phân $x = x_1 \dots x_7$, hãy tính hàm sinh $g_x(z) = \sum_t p_{x,t} z^t$, trong đó $p_{x,t}$ là xác suất để bước M3 được thực hiện đúng $t$ lần sau khi bước M1 tạo ra $x$. Giả sử rằng bước M2 luôn chọn giá trị nhỏ nhất có thể của $j$. (Do đó kịch bản ‘Trường hợp 2’ trong (150) sẽ không bao giờ xảy ra.)

  Kỳ vọng và phương sai của thời gian chạy là bao nhiêu, trong (i) Trường hợp 1? (ii) Trường hợp 2?

- **► 350.** \[*HM26*\] (W. Pegden.) Giả sử Thuật toán M được áp dụng cho $m = n + 1$ biến cố
  $$A_j = x_j \quad \text{với } 1 \le j \le n; \qquad A_m = x_1 \lor \cdots \lor x_n.$$
  Do đó $A_m$ đúng bất cứ khi nào có bất kỳ $A_j$ nào khác đúng; vì vậy ta có thể cài đặt bước M2 bằng cách không bao giờ đặt $j \leftarrow m$. Một cách khác, ta có thể quyết định đặt $j \leftarrow m$ bất cứ khi nào có thể. Gọi $(N_{\text{i}}, N_{\text{ii}}, N_{\text{iii}}, N_{\text{iv}}, N_{\text{v}})$ là số lần lấy mẫu lại được thực hiện khi tham số $\xi_k$ của thuật toán là (i) $1/2$; (ii) $1/(2n)$; (iii) $1/2^n$; (iv) $1/(n + k)$; (v) $1/(n + k)^2$.

  - **a)** Tìm kỳ vọng và phương sai tiệm cận của mỗi $N$, nếu $j$ không bao giờ bằng $m$.
  - **b)** Tìm kỳ vọng và phương sai tiệm cận của mỗi $N$, nếu $j$ không bao giờ nhỏ hơn $m$.
  - **c)** Gọi $G$ là đồ thị trên $\{1, \dots, n + 1\}$ với các cạnh $j \mathrel{\text{---}} (n + 1)$ với $1 \le j \le n$, và đặt $p_j = \Pr(A_j)$. Với những lựa chọn nào trong năm lựa chọn của $\xi_k$ thì $(p_1, \dots, p_{n+1}) \in \mathcal{R}(G)$?

- **► 351.** \[25\] Bổ đề Địa phương (Local Lemma) có thể được áp dụng cho bài toán thỏa mãn được đối với $m$ mệnh đề trên $n$ biến nếu ta gọi $A_j$ là biến cố “$C_j$ không được thỏa mãn.” Khi đó đồ thị phụ thuộc $G$ có $i \mathrel{\text{---}} j$ bất cứ khi nào hai mệnh đề $C_i$ và $C_j$ có chung ít nhất một biến. Chẳng hạn, nếu $C_i$ là $(x_3 \lor \bar{x}_5 \lor x_6)$, thì (133) đúng bất cứ khi nào $p_i \ge (1 - \xi_3)\xi_5(1 - \xi_6)$, giả sử rằng mỗi $x_k$ đúng với xác suất $\xi_k$, độc lập với các biến $x$ khác.

  Nhưng chẳng hạn nếu $C_j$ là $(\bar{x}_2 \lor x_3 \lor x_7)$, điều kiện (133) vẫn đúng ngay cả khi ta không quy định rằng $i \mathrel{\text{---}} j$. Biến $x_3$ xuất hiện trong cả hai mệnh đề, tuy nhiên những trường hợp khi $C_j$ được thỏa mãn không bao giờ là tin xấu đối với $C_i$. Ta chỉ cần yêu cầu $i \mathrel{\text{---}} j$ trong điều kiện (133) khi $C_i$ và $C_j$ là các mệnh đề “hợp giải được” (resolvable), cụ thể là khi có một biến nào đó xuất hiện dương trong mệnh đề này và âm trong mệnh đề kia.

  Hãy mở rộng lập luận này cho bối cảnh tổng quát của Thuật toán M, nơi ta có các biến cố tùy ý $A_j$ phụ thuộc vào các biến $\Xi_j$: Định nghĩa một đồ thị phụ thuộc lệch $G$ sao cho (133) đúng mặc dù ta có thể có $i \not\mathrel{\text{---}} j$ trong một số trường hợp khi $\Xi_i \cap \Xi_j \ne \emptyset$.

- **352.** \[*M21*\] Chứng minh rằng $E_j \le \theta_j/(1 - \theta_j)$ trong (152), khi (134) đúng.

- **353.** \[*M21*\] Xét Trường hợp 1 và Trường hợp 2 của Thuật toán M như được minh họa trong (150).

  - **a)** Có thể có bao nhiêu nghiệm $x_1 \dots x_n$? (Tổng quát hóa từ $n = 7$ cho $n$ bất kỳ.)
  - **b)** Có bao nhiêu nghiệm được dự đoán bởi Định lý S?

<!-- [Vol. 4B | Book Page 349 | PDF Page 369] -->
<a id="page-349"></a>

  - **c)** Chứng minh rằng trong Trường hợp 2, đồ thị phụ thuộc lệch nhỏ hơn nhiều so với đồ thị phụ thuộc. Có bao nhiêu nghiệm được dự đoán khi sử dụng đồ thị nhỏ hơn đó?

- **354.** \[*HM20*\] Chứng minh rằng số bước lấy mẫu lại kỳ vọng $\operatorname{E} N$ trong Thuật toán M tối đa là $-M_G^{*\prime}(1)/M_G^*(1)$.

- **355.** \[*HM21*\] Trong (152), chứng minh rằng $E_j \le 1/\delta$ khi $(p_1, \dots, p_m)$ có độ dư (slack) dương $\delta$. *Gợi ý:* Xét việc thay $p_j$ bằng $p_j + \delta p_j$.

- **► 356.** \[*M33*\] (*Bổ đề Địa phương Clique.*) Giả sử $G$ là một đồ thị trên $\{1, \dots, m\}$, và $G|U_1$, $\dots$, $G|U_t$ là các clique phủ tất cả các cạnh của $G$. Gán các số $\theta_{ij} \ge 0$ cho các đỉnh của mỗi $U_j$, sao cho $\Sigma_j = \sum_{i \in U_j} \theta_{ij} < 1$. Giả sử rằng
  $$\Pr(A_i) = p_i \le \theta_{ij} \prod_{k \ne j,\ i \in U_k} (1 + \theta_{ik} - \Sigma_k) \quad \text{bất cứ khi nào } 1 \le i \le m \text{ và } i \in U_j.$$

  - **a)** Chứng minh rằng $(p_1, \dots, p_m) \in \mathcal{R}(G)$. *Gợi ý:* Dùng $\overline{A}_S$ để ký hiệu $\bigcap_{i \in S} \overline{A}_i$, hãy chứng minh rằng
    $$\Pr(A_i \mid \overline{A}_S) \le \theta_{ij} \quad \text{bất cứ khi nào } 1 \le i \le m \text{ và } i \in U_j \text{ và } S \cap U_j = \emptyset.$$
  - **b)** Đồng thời $E_i$ trong (152) tối đa là $\min_{i \mathrel{\text{---}} j \text{ trong } G} \theta_{ij}/(1 - \Sigma_j)$. (Xem các Định lý M và S.)
  - **c)** Cải thiện Định lý L bằng cách chứng minh rằng, nếu $0 \le \theta_j < \frac{1}{2}$, thì $(p_1, \dots, p_m) \in \mathcal{R}(G)$ khi
    $$p_i = \theta_i \biggl(\prod_{i \mathrel{\text{---}} j \text{ trong } G} (1 - \theta_j)\biggr) \Bigm/ \max_{i \mathrel{\text{---}} j \text{ trong } G} (1 - \theta_j).$$

- **► 357.** \[*M20*\] Đặt $x = \pi_{\bar{v}}$ và $y = \pi_v$ trong (155), và giả sử trường (field) của biến $v$ là $(p, q, r)$. Hãy biểu diễn $x$ và $y$ như các hàm của $p$, $q$, và $r$.

- **358.** \[*M20*\] Tiếp tục bài tập 357, chứng minh rằng $r = \max(p, q, r)$ khi và chỉ khi $x, y \ge \frac{1}{2}$.

- **359.** \[20\] Các phương trình (156) và (157) thực ra lẽ ra phải được viết là
  $$\gamma_{l \to C} = \frac{(1 - \pi_{\bar{l}})(1 - \eta_l)\prod_{l \in C' \ne C} (1 - \eta_{C \to l})}{\pi_{\bar{l}} + (1 - \pi_{\bar{l}})(1 - \eta_l)\prod_{l \in C' \ne C} (1 - \eta_{C \to l})} \quad \text{và} \quad \eta'_{C \to l} = \prod_{C \ni l' \ne l} \gamma_{l' \to C},$$
  để tránh phép chia cho không. Hãy đề xuất một cách hiệu quả để cài đặt các tính toán này.

- **360.** \[*M23*\] Tìm tất cả các điểm bất động của hệ bảy mệnh đề được minh họa trong (159), biết rằng $\pi_1 = \pi_{\bar{2}} = \pi_{\bar{4}} = 1$. Giả sử thêm rằng $\eta_l \eta_{\bar{l}} = 0$ với mọi $l$.

- **► 361.** \[*M22*\] Mô tả tất cả các điểm bất động $\eta_{C \to l} = \eta'_{C \to l}$ của các phương trình (154), (156), (157), mà với chúng mỗi $\eta_{C \to l}$ và mỗi $\eta_l$ bằng $0$ hoặc $1$.

- **362.** \[20\] Trình bày chi tiết các tính toán cần thiết để hoàn thành Thuật toán S ở bước S8.

- **► 363.** \[*M30*\] (*Các dàn của các phép gán bộ phận.*) Một phép gán bộ phận cho các biến của một bài toán thỏa mãn được được gọi là *ổn định* (stable, hay “hợp lệ”) nếu nó nhất quán và không thể mở rộng bằng lan truyền đơn vị. Nói cách khác, nó ổn định khi và chỉ khi không có mệnh đề nào hoàn toàn sai, hoặc hoàn toàn sai ngoại trừ tối đa một literal chưa được gán. Biến $x_k$ của một phép gán bộ phận được gọi là *bị ràng buộc* (constrained) nếu nó xuất hiện trong một mệnh đề mà ở đó $\pm x_k$ là đúng nhưng tất cả các literal khác đều sai (do đó giá trị của nó có một “lý do”).

  $3^n$ phép gán bộ phận của một bài toán $n$ biến có thể được biểu diễn dưới dạng các xâu $x = x_1 \dots x_n$ trên bảng chữ cái $\{0, 1, \ast\}$ hoặc dưới dạng các tập hợp $L$ gồm các literal phân biệt ngặt. Ví dụ, xâu $x = \ast 1 \ast 0 1 \ast$ tương ứng với tập hợp $L = \{2, \bar{4}, 5\}$. Ta viết $x \prec x'$ nếu $x'$ bằng $x$ ngoại trừ việc $x_k = \ast$ và $x_k' \in \{0, 1\}$; một cách tương đương $L \prec L'$ nếu $L' = L \cup k$ hoặc $L' = L \cup \bar{k}$. Đồng thời $x \sqsubseteq x'$ nếu có $t \ge 0$ phép gán bộ phận ổn định $x^{(j)}$ sao cho
  $$x = x^{(0)} \prec x^{(1)} \prec \cdots \prec x^{(t)} = x'.$$

<!-- [Vol. 4B | Book Page 350 | PDF Page 370] -->
<a id="page-350"></a>

  Giả sử $p_1$, $\dots$, $p_n$, $q_1$, $\dots$, $q_n$ là các xác suất, với $p_k + q_k = 1$ với $1 \le k \le n$. Định nghĩa trọng số $W(x)$ của một phép gán bộ phận là $0$ nếu $x$ không ổn định, ngược lại
  $$W(x) = \prod\{p_k \mid x_k = \ast\} \cdot \prod\{q_k \mid x_k \ne \ast \text{ và } x_k \text{ không bị ràng buộc}\}.$$
  \[E. Maneva, E. Mossel, và M. J. Wainwright, trong *JACM* **54** (2007), 17:1–17:41, đã nghiên cứu các thuật toán truyền thông điệp tổng quát trên các phép gán bộ phận có phân phối xác suất tỷ lệ với trọng số của chúng, trong trường hợp $p_1 = \cdots = p_n = p$, chỉ ra rằng lan truyền khảo sát (Thuật toán S) tương ứng với giới hạn khi $p \to 1$.\]

  - **a)** Đúng hay sai: Phép gán bộ phận được xác định bởi các literal hiện có trên vết (trail) ở bước C5 của Thuật toán C là ổn định.
  - **b)** Những trọng số $W(x)$ nào tương ứng với các mệnh đề $F$ trong (1)?
  - **c)** Giả sử $x$ là một phép gán bộ phận ổn định với $x_k = 1$, và $x'$ cùng $x''$ thu được từ $x$ bằng cách đặt $x_k' \leftarrow 0$, $x_k'' \leftarrow \ast$. Đúng hay sai: $x_k$ không bị ràng buộc trong $x$ khi và chỉ khi (i) $x'$ nhất quán; (ii) $x'$ ổn định; (iii) $x''$ ổn định.
  - **d)** Nếu mệnh đề duy nhất là $123 = (x_1 \lor x_2 \lor x_3)$, hãy tìm tất cả các tập hợp $L$ sao cho $L \sqsubseteq \{1, \bar{2}, \bar{3}\}$.
  - **e)** Các trọng số là gì khi chỉ có một mệnh đề duy nhất $123 = (x_1 \lor x_2 \lor x_3)$?
  - **f)** Tìm các mệnh đề sao cho các tập hợp $L$ với $L \sqsubseteq \{1, 2, 3, 4, 5\}$ là $\emptyset$, $\{4\}$, $\{5\}$, $\{1, 4\}$, $\{2, 5\}$, $\{4, 5\}$, $\{1, 4, 5\}$, $\{2, 4, 5\}$, $\{3, 4, 5\}$, $\{1, 3, 4, 5\}$, $\{2, 3, 4, 5\}$, $\{1, 2, 3, 4, 5\}$.
  - **g)** Giả sử $\mathcal{L}$ là một họ các tập hợp $\subseteq \{1, \dots, n\}$, đóng với phép giao, có tính chất là $L \in \mathcal{L}$ kéo theo $L = L^{(0)} \prec L^{(1)} \prec \cdots \prec L^{(t)} = \{1, \dots, n\}$ với các $L^{(j)} \in \mathcal{L}$ nào đó. (Các tập hợp trong (f) tạo thành một họ như vậy, với $n = 5$.) Hãy xây dựng các mệnh đề Horn ngặt có tính chất là $L \in \mathcal{L}$ khi và chỉ khi $L \sqsubseteq \{1, \dots, n\}$.
  - **h)** Đúng hay sai: Nếu $L$, $L'$, $L''$ ổn định và $L' \prec L$, $L'' \prec L$, thì $L' \cap L''$ ổn định.
  - **i)** Nếu $L' \sqsubseteq L$ và $L'' \sqsubseteq L$, hãy chứng minh rằng $L' \cap L'' \sqsubseteq L$.
  - **j)** Chứng minh rằng $\sum_{x' \sqsubseteq x} W(x') = \prod\{p_k \mid x_k = \ast\}$ bất cứ khi nào $x$ ổn định.

- **► 364.** \[*M21*\] Một *phép gán phủ* (covering assignment) là một phép gán bộ phận ổn định mà trong đó mọi biến được gán đều bị ràng buộc. Một *phép gán lõi* (core assignment) là một phép gán phủ $L$ thỏa mãn $L \sqsubseteq L'$ với một phép gán toàn phần $L'$ nào đó.

  - **a)** Đúng hay sai: Phép gán bộ phận rỗng $L = \emptyset$ luôn là phép gán phủ.
  - **b)** Tìm tất cả các phép gán phủ và phép gán lõi của các mệnh đề $F$ trong (1).
  - **c)** Tìm tất cả các phép gán phủ và phép gán lõi của các mệnh đề $R'$ trong (7).
  - **d)** Chứng minh rằng mỗi phép gán thỏa mãn $L'$ có một lõi duy nhất.
  - **e)** Các phép gán thỏa mãn tạo thành một đồ thị, nếu hai phép gán trong chúng kề nhau khi chúng chỉ khác nhau bằng cách lấy bù đúng một literal. Các thành phần liên thông của đồ thị này được gọi là các *cụm* (clusters). Chứng minh rằng các phần tử của mỗi cụm có cùng một lõi.
  - **f)** Nếu $L'$ và $L''$ có cùng một lõi, chúng có thuộc cùng một cụm không?

- **365.** \[*M27*\] Chứng minh rằng các mệnh đề $\mathit{waerden}(3, 3; n)$ có một phép gán phủ không tầm thường (tức là khác rỗng) với mọi $n$ đủ lớn (mặc dù chúng không thỏa mãn được).

- **► 366.** \[18\] Tiền xử lý các mệnh đề $R'$ của (7). Những quy tắc erp nào được sinh ra?

- **► 367.** \[20\] Giải thích tính đúng đắn của quy tắc erp (161) cho việc khử bằng hợp giải.

- **368.** \[16\] Chứng minh rằng sự bao hàm (subsumption) và hợp giải xuống dốc (downhill resolution) kéo theo điều kiện hóa đơn vị (unit conditioning): Bất kỳ bộ tiền xử lý nào thực hiện các phép biến đổi 2 và 4 cũng sẽ thực hiện phép biến đổi 1.

- **► 369.** \[21\] (N. Eén và A. Biere.) Giả sử $l$ chỉ xuất hiện trong các mệnh đề $C_1$, $\dots$, $C_p$ và $\bar{l}$ chỉ xuất hiện trong các mệnh đề $C_1'$, $\dots$, $C_q'$, trong đó ta có $C_1 = (l \lor l_1 \lor \cdots \lor l_r)$ và $C_j' = (\bar{l} \lor \bar{l}_j)$ với $1 \le j \le r$. Chứng minh rằng ta có thể khử $|l|$ bằng cách sử dụng quy tắc erp $\bar{l} \leftarrow (l_1 \lor \cdots \lor l_r)$ và thay thế $p + q$ mệnh đề đó bằng chỉ $(p - 2)r + q$ mệnh đề khác, cụ thể là
  $$\{C_1 \diamond C_j' \mid r < j \le q\} \cup \{C_i \diamond C_j' \mid 1 < i \le p,\ 1 \le j \le r\}.$$

<!-- [Vol. 4B | Book Page 351 | PDF Page 371] -->
<a id="page-351"></a>

  (Trường hợp $r = 1$ đặc biệt quan trọng. Trong nhiều ứng dụng — chẳng hạn trong các ví dụ về kiểm thử lỗi, chụp cắt lớp (tomography), và bài toán “Life in 4” về việc mở rộng Hình 78 — hơn một nửa tổng số phép khử biến cho phép rút gọn này.)

- **370.** \[20\] Các mệnh đề thu được bằng hợp giải có thể phức tạp một cách không cần thiết ngay cả khi bài tập 369 không áp dụng được. Ví dụ, giả sử rằng biến $x$ chỉ xuất hiện trong các mệnh đề $(x \lor a) \land (x \lor \bar{a} \lor c) \land (\bar{x} \lor b) \land (\bar{x} \lor \bar{b} \lor \bar{c})$. Hợp giải thay thế bốn mệnh đề đó bằng ba mệnh đề khác: $(a \lor b) \land (a \lor \bar{b} \lor \bar{c}) \land (\bar{a} \lor b \lor c)$. Tuy nhiên, hãy chứng minh rằng chỉ *hai* mệnh đề, cả hai đều *hai ngôi*, thực sự là đủ trong trường hợp cụ thể này.

- **371.** \[24\] Bằng cách tiền xử lý lặp đi lặp lại với các phép biến đổi 1–4, và sử dụng bài tập 369, hãy chứng minh rằng $32$ mệnh đề (9) của $\mathit{waerden}(3, 3; 9)$ là không thỏa mãn được.

- **372.** \[30\] Tìm một tập hợp “nhỏ” các mệnh đề *không thể* giải hoàn toàn thông qua các phép biến đổi 1–4 và việc sử dụng bài tập 369.

- **373.** \[25\] Lời giải của bài tập 228 định nghĩa $2m + \sum_{j=1}^m (j - 1)^2 \approx m^3/3$ mệnh đề theo $m^2$ biến đủ để bác bỏ các tiên đề phản phần tử cực đại của (99)–(101). Thuật toán L cần thời gian mũ để xử lý các mệnh đề này, theo Định lý R; và các thực nghiệm cho thấy rằng chúng cũng là tin xấu đối với Thuật toán C. Tuy nhiên, hãy chứng minh rằng việc tiền xử lý với các phép biến đổi 1–4 sẽ nhanh chóng chứng minh chúng không thỏa mãn được.

- **► 374.** \[32\] Thiết kế các cấu trúc dữ liệu để biểu diễn hiệu quả các mệnh đề bên trong một bộ tiền xử lý SAT. Đồng thời thiết kế các thuật toán để (a) hợp giải các mệnh đề $C$ và $C'$ đối với một biến $x$; (b) tìm tất cả các mệnh đề $C'$ bị bao hàm bởi một mệnh đề đã cho $C$; (c) tìm tất cả các mệnh đề $C'$ bị tự bao hàm bởi một mệnh đề đã cho $C$ và một literal $\bar{x} \in C$.

- **375.** \[21\] Cho $|l|$, làm thế nào ta có thể kiểm tra một cách hiệu quả xem tình huống đặc biệt trong bài tập 369 có áp dụng được hay không, bằng cách sử dụng (và mở rộng đôi chút) các cấu trúc dữ liệu của bài tập 374?

- **► 376.** \[36\] Sau khi một bộ tiền xử lý đã tìm thấy một phép biến đổi làm giảm tập hợp các mệnh đề hiện tại, nó được cho là sẽ thử lại và tìm kiếm các rút gọn tiếp theo. (Xem (160).) Hãy đề xuất các phương pháp tránh việc lặp lại không cần thiết các công việc trước đó, bằng cách sử dụng (và mở rộng đôi chút) các cấu trúc dữ liệu của bài tập 374.

- **377.** \[22\] (V. Vassilevska Williams.) Nếu $G$ là một đồ thị có $n$ đỉnh và $m$ cạnh, hãy xây dựng một bài toán 2SAT $F$ với $3n$ biến và $6m$ mệnh đề, sao cho $G$ chứa một tam giác (một $3$-clique) khi và chỉ khi $F$ có một literal thất bại (failed literal).

- **378.** \[20\] (*Khử mệnh đề bị chặn.*) Mệnh đề $C = (l \lor l_1 \lor \cdots \lor l_q)$ được gọi là *bị chặn* (blocked) bởi literal $l$ nếu mọi mệnh đề chứa $\bar{l}$ cũng chứa hoặc $\bar{l}_1$ hoặc $\cdots$ hoặc $\bar{l}_q$. Bài tập 161(b) chứng minh rằng mệnh đề $C$ có thể được loại bỏ mà không làm cho một bài toán không thỏa mãn được trở thành thỏa mãn được. Hãy chứng minh rằng phép biến đổi này đòi hỏi một quy tắc erp, mặc dù nó không khử bất kỳ biến nào. Quy tắc erp nào hoạt động?

- **► 379.** \[20\] (*Tự bao hàm bị chặn.*) Xét mệnh đề $(a \lor b \lor c \lor d)$, và giả sử rằng mọi mệnh đề chứa $\bar{a}$ nhưng không chứa $\bar{b}$ cũng không chứa $\bar{c}$ đều chứa $d$. Chứng minh rằng khi đó ta có thể rút ngắn mệnh đề thành $(a \lor b \lor c)$ mà không làm ảnh hưởng đến tính thỏa mãn được. Có cần một quy tắc erp không?

- **380.** \[21\] Đôi khi ta có thể sử dụng tự bao hàm theo chiều ngược lại, ví dụ bằng cách làm yếu mệnh đề $(l_1 \lor l_2 \lor l_3)$ thành $(l_1 \lor \cdots \lor l_k)$ nếu mỗi phép thay thế trung gian $(l_1 \lor \cdots \lor l_j)$ bằng $(l_1 \lor \cdots \lor l_{j-1})$ là chính đáng với $3 < j \le k$. Khi đó, nếu may mắn, mệnh đề $(l_1 \lor \cdots \lor l_k)$ đủ yếu để có thể bị khử; trong những trường hợp như vậy ta được phép khử $(l_1 \lor l_2 \lor l_3)$.

  - **a)** Chứng minh rằng $(a \lor b \lor c)$ có thể bị khử nếu nó đi kèm với các mệnh đề bổ sung $(a \lor b \lor \bar{d})$, $(a \lor d \lor e)$, $(b \lor d \lor \bar{e})$.
  - **b)** Chứng minh rằng $(a \lor b \lor c)$ cũng có thể bị khử khi đi kèm với $(a \lor b \lor \bar{d})$, $(a \lor \bar{c} \lor \bar{d})$, $(b \lor d \lor \bar{e})$, $(b \lor \bar{c} \lor \bar{e})$, miễn là không có mệnh đề nào khác chứa $\bar{c}$.

<!-- [Vol. 4B | Book Page 352 | PDF Page 372] -->
<a id="page-352"></a>

  - **c)** Những quy tắc erp nào, nếu có, là cần thiết cho các phép khử đó?

- **381.** \[22\] Kết hợp các bài tập 379 và 380, hãy chứng minh rằng bất kỳ một mệnh đề nào trong
  $$(\bar{x}_1 \lor x_2) \land (\bar{x}_2 \lor x_3) \land \cdots \land (\bar{x}_{n-1} \lor x_n) \land (\bar{x}_n \lor x_1)$$
  đều có thể được loại bỏ nếu không có mệnh đề nào khác có các literal âm. Hãy phát biểu các quy tắc erp.

- **382.** \[30\] Mặc dù các kỹ thuật trong các bài tập trước rất khó áp dụng về mặt tính toán, hãy chứng minh rằng một rừng nhìn trước (lookahead forest) dựa trên đồ thị có hướng phụ thuộc có thể được sử dụng để khám phá một số rút gọn đó một cách hiệu quả.

- **► 383.** \[23\] (*Xử lý nội bộ — Inprocessing.*) Một bộ giải SAT có thể phân hoạch cơ sở dữ liệu các mệnh đề hiện tại của nó thành hai phần, các mệnh đề “cứng” $\Phi$ và các mệnh đề “mềm” $\Psi$. Ban đầu $\Psi$ rỗng, trong khi $\Phi$ là $F$, tập hợp tất cả các mệnh đề đầu vào. Bốn loại thay đổi sau đó được cho phép:

  - **Học (Learning).** Ta có thể nối thêm một mệnh đề mềm mới $C$, miễn là $\Phi \cup \Psi \cup C$ thỏa mãn được bất cứ khi nào $\Phi \cup \Psi$ thỏa mãn được.
  - **Quên (Forgetting).** Ta có thể loại bỏ (thanh lọc) bất kỳ mệnh đề mềm nào.
  - **Làm cứng (Hardening).** Ta có thể phân loại lại bất kỳ mệnh đề mềm nào và gọi nó là cứng.
  - **Làm mềm (Softening).** Ta có thể phân loại lại bất kỳ mệnh đề cứng nào $C$ và gọi nó là mềm, miễn là $\Phi$ thỏa mãn được bất cứ khi nào $\Phi \setminus C$ thỏa mãn được. Trong trường hợp này ta cũng cần xuất ra bất kỳ quy tắc erp cần thiết nào, nhằm thay đổi các thiết lập của các biến sao cho bất kỳ nghiệm nào của $\Phi \setminus C$ đều trở thành một nghiệm của $\Phi$.

  - **a)** Chứng minh rằng, trong suốt bất kỳ thủ tục nào như vậy, $F$ thỏa mãn được $\iff \Phi$ thỏa mãn được $\iff \Phi \cup \Psi$ thỏa mãn được.
  - **b)** Hơn nữa, cho bất kỳ nghiệm nào của $\Phi$, ta thu được một nghiệm của $F$ bằng cách áp dụng các quy tắc erp theo thứ tự ngược lại.
  - **c)** Điều gì sai với kịch bản sau đây? Bắt đầu với một mệnh đề cứng, $(x)$, và không có mệnh đề mềm nào. Phân loại lại $(x)$ thành mềm, sử dụng quy tắc erp $x \leftarrow 1$. Sau đó nối thêm một mệnh đề mềm mới $(\bar{x})$.
  - **d)** Nếu $C$ là chứng nhận được (certifiable) đối với $\Phi$ (xem bài tập 385), ta có thể học $C$ một cách an toàn không?
  - **e)** Nếu $C$ là chứng nhận được đối với $\Phi \setminus C$, ta có thể quên $C$ một cách an toàn không?
  - **f)** Trong những trường hợp nào thì việc loại bỏ một mệnh đề, cứng hoặc mềm, bị bao hàm bởi một mệnh đề khác, cứng hoặc mềm, là hợp lệ?
  - **g)** Trong những trường hợp nào thì tự bao hàm được phép?
  - **h)** Giải thích cách khử tất cả các mệnh đề liên quan đến một biến cụ thể $x$.
  - **i)** Chứng minh rằng, nếu $z$ là một biến mới, ta có thể học một cách an toàn ba mệnh đề mềm mới $(x \lor z)$, $(y \lor z)$, $(\bar{x} \lor \bar{y} \lor \bar{z})$ trong khái niệm hợp giải mở rộng của Tseytin.

- **384.** \[25\] Tiếp tục bài tập trước, hãy chứng minh rằng ta luôn có thể quên một cách an toàn bất kỳ mệnh đề $C$ nào chứa một literal $l$ mà với nó $C \diamond C'$ là chứng nhận được đối với $\Phi \setminus C$ bất cứ khi nào $C' \in \Phi$ chứa $\bar{l}$. Quy tắc erp nào là thích hợp?

- **385.** \[22\] Mệnh đề $C$ được gọi là *chứng nhận được* (certifiable) đối với một tập mệnh đề $F$ nếu $F \land \overline{C} \vdash_1 \epsilon$, như trong (119). Nó được gọi là *bị hấp thụ* (absorbed) bởi $F$ nếu nó khác rỗng và $F \land \overline{C \setminus l} \vdash_1 l$ với mọi $l \in C$, hoặc nếu nó rỗng và $F \vdash_1 \epsilon$. (Mọi mệnh đề của $F$ hiển nhiên đều bị hấp thụ bởi $F$.)

  - **a)** Đúng hay sai: Nếu $C$ bị hấp thụ bởi $F$, thì nó chứng nhận được đối với $F$.
  - **b)** Những mệnh đề nào trong $\{\bar{1}, \bar{1}2, \bar{1}\bar{2}3\}$ được suy ra từ, chứng nhận được đối với, hoặc bị hấp thụ bởi $R'$ trong (7)?
  - **c)** Nếu $C$ chứng nhận được đối với $F$ và nếu tất cả các mệnh đề của $F$ đều bị hấp thụ bởi $F'$, hãy chứng minh rằng $C$ chứng nhận được đối với $F'$.
  - **d)** Nếu $C$ bị hấp thụ bởi $F$ và nếu tất cả các mệnh đề của $F$ đều bị hấp thụ bởi $F'$, hãy chứng minh rằng $C$ bị hấp thụ bởi $F'$.

<!-- [Vol. 4B | Book Page 353 | PDF Page 373] -->
<a id="page-353"></a>

- **► 386.** \[*M31*\] Gọi Thuật toán $\text{C}_0$ là một biến thể của Thuật toán C mà (i) đưa ra tất cả các quyết định một cách ngẫu nhiên; (ii) không bao giờ quên một mệnh đề đã học; và (iii) khởi động lại bất cứ khi nào một mệnh đề mới vừa được học. (Như vậy, bước C5 bỏ qua $M_{\text{p}}$ và $M_{\text{f}}$; bước C6 chọn $l$ ngẫu nhiên đều từ $2(n - F)$ literal hiện chưa được gán; bước C8 nhảy lùi trong khi $F > i_1$, thay vì trong khi $F > i_{d'+1}$; và sau khi bước C9 đã lưu trữ một mệnh đề mới, với $d > 0$, nó chỉ đơn giản đặt $d \leftarrow 0$ và quay lại C5. Các cấu trúc dữ liệu $\texttt{HEAP}$, $\texttt{HLOC}$, $\texttt{OVAL}$, $\texttt{ACT}$ không còn được sử dụng nữa.) Tuy nhiên, ta sẽ chứng minh rằng Thuật toán $\text{C}_0$ vẫn khá mạnh.

  Trong phần còn lại của bài tập này, $F$ ký hiệu tập hợp các mệnh đề được biết bởi Thuật toán $\text{C}_0$, cả ban đầu lẫn đã học; nói riêng, các mệnh đề đơn vị của $F$ sẽ là các literal đầu tiên $L_0$, $L_1$, $\dots$, $L_{i_1-1}$ trên vết (trail). Nếu $C$ là một mệnh đề bất kỳ và nếu $l \in C$, ta định nghĩa
  $$\operatorname{score}(F, C, l) = \begin{cases}
  \infty, & \text{nếu } F \land \overline{C \setminus l} \vdash_1 l; \\
  \bigl|\{l' \mid F \land \overline{C \setminus l} \vdash_1 l'\}\bigr|, & \text{ngược lại.}
  \end{cases}$$
  Như vậy $\operatorname{score}(F, C, l)$ biểu diễn tổng số literal trên vết sau khi đưa ra tất cả các quyết định không bị ép buộc của $\overline{C} \setminus \bar{l}$, nếu không có xung đột nào phát sinh. Ta nói rằng Thuật toán $\text{C}_0$ thực hiện một “vòng hữu ích” (helpful round) đối với $C$ và $l$ nếu (i) mọi literal quyết định đều thuộc $\overline{C}$; và (ii) $\bar{l}$ chỉ được chọn làm literal quyết định nếu các phần tử khác của $\overline{C}$ đã nằm trong vết.

  - **a)** Giả sử $C$ chứng nhận được đối với $F$, và giả sử rằng $\operatorname{score}(F, C, l) < \infty$ với một $l \in C$ nào đó. Chứng minh rằng nếu $F'$ ký hiệu $F$ cùng với một mệnh đề được học trong một vòng hữu ích đối với $C$ và $l$, thì $\operatorname{score}(F', C, l) > \operatorname{score}(F, C, l)$.
  - **b)** Hơn nữa $\operatorname{score}(F', C, l) \ge \operatorname{score}(F, C, l)$ sau một vòng không hữu ích.
  - **c)** Do đó $C$ sẽ bị hấp thụ bởi tập hợp $F'$ các mệnh đề đã biết sau khi tối đa $|C|n$ vòng hữu ích đã xảy ra.
  - **d)** Nếu $|C| = k$, hãy chứng minh rằng $\Pr(\text{vòng hữu ích}) \ge (k - 1)!/(2n)^k \ge 1/(4n^k)$.
  - **e)** Hệ quả là, theo bài tập 385(c), nếu tồn tại một chứng chỉ không thỏa mãn được $(C_1, \dots, C_t)$ cho một họ mệnh đề $F$ với $n$ biến, Thuật toán $\text{C}_0$ sẽ chứng minh $F$ không thỏa mãn được sau khi học trung bình $\mu \le 4\sum_{i=1}^t |C_i|n^{1+|C_i|}$ mệnh đề. (Và nó sẽ h.c.c. (q.s.) cần học tối đa $\mu n \ln n$ mệnh đề, theo bài tập MPR–102.)

- **► 387.** \[21\] Đồ thị $G$ được gọi là *nhúng được* (embedded) vào đồ thị $G'$ nếu mỗi đỉnh $v$ của $G$ tương ứng với một đỉnh phân biệt $v'$ của $G'$, trong đó $u' \mathrel{\text{---}} v'$ trong $G'$ bất cứ khi nào $u \mathrel{\text{---}} v$ trong $G$. Hãy giải thích cách xây dựng các mệnh đề thỏa mãn được khi và chỉ khi $G$ có thể nhúng được vào $G'$.

- **388.** \[20\] Chứng minh rằng các bài toán quyết định xem một đồ thị đã cho $G$ (a) có chứa một $k$-clique hay không, (b) có thể tô bằng $k$ màu hay không, hoặc (c) có một chu trình Hamilton hay không đều có thể được xem là các bài toán nhúng đồ thị.

- **► 389.** \[22\] Trong sơ đồ $4 \times 4$ này, ta có thể đi theo cụm từ ‘$\texttt{THE\char`\ OF\char`\ COMPUTER\char`\ PROGRAMMING}$’ bằng cách chỉ thực hiện các nước đi của quân vua và các nước đi của quân mã, *ngoại trừ* bước cuối cùng từ $\texttt{N}$ sang $\texttt{G}$.
  $$\begin{array}{|c|c|c|c|}
  \hline
  \texttt{N} & \texttt{T} & \texttt{E} & \texttt{F} \\ \hline
  \texttt{H} & \texttt{I} & \texttt{R} & \texttt{\char`\ } \\ \hline
  \texttt{U} & \texttt{P} & \texttt{O} & \texttt{A} \\ \hline
  \texttt{M} & \texttt{M} & \texttt{C} & \texttt{G} \\ \hline
  \end{array}$$
  Hãy sắp xếp lại các chữ cái sao cho có thể đi theo toàn bộ cụm từ đó.

- **► 390.** \[23\] Giả sử $G$ là một đồ thị với tập đỉnh $V$, tập cạnh $E$, $|E| = m$, $|V| = n$, và $s, t \in V$.

  - **a)** Xây dựng $O(kn)$ mệnh đề thỏa mãn được khi và chỉ khi có một đường đi có độ dài $k$ hoặc nhỏ hơn từ $s$ đến $t$, khi biết $k$.
  - **b)** Xây dựng $O(m)$ mệnh đề thỏa mãn được khi và chỉ khi có ít nhất một đường đi từ $s$ đến $t$.
  - **c)** Xây dựng $O(n^2)$ mệnh đề thỏa mãn được khi và chỉ khi $G$ liên thông.
  - **d)** Xây dựng $O(km)$ mệnh đề *không* thỏa mãn được khi và chỉ khi có một đường đi có độ dài $k$ hoặc nhỏ hơn từ $s$ đến $t$, khi biết $k$.

<!-- [Vol. 4B | Book Page 354 | PDF Page 374] -->
<a id="page-354"></a>

  - **e)** Xây dựng $O(m)$ mệnh đề *không* thỏa mãn được khi và chỉ khi có ít nhất một đường đi từ $s$ đến $t$.
  - **f)** Xây dựng $O(m)$ mệnh đề *không* thỏa mãn được khi và chỉ khi $G$ liên thông. (Cách xây dựng này tốt hơn nhiều so với (c), trong một đồ thị thưa.)

- **391.** \[*M25*\] Giá trị của hai biến nguyên thỏa mãn $0 \le x, y < d$, và chúng cần được biểu diễn dưới dạng các đại lượng $l$-bit $x_{l-1} \dots x_0$, $y_{l-1} \dots y_0$, trong đó $l = \lceil \lg d \rceil$. Hãy chỉ ra ba cách khác nhau để mã hóa quan hệ $x \ne y$:

  - **a)** Đặt $x = (x_{l-1} \dots x_0)_2$ và $y = (y_{l-1} \dots y_0)_2$; và để phép mã hóa ép buộc các điều kiện $(x_{l-1} \dots x_0)_2 < d$, và $(y_{l-1} \dots y_0)_2 < d$, cũng như đảm bảo rằng $x \ne y$ bằng cách đưa vào $2l + 1$ mệnh đề bổ sung theo $l$ biến phụ.
  - **b)** Giống như (a), nhưng có $d$ mệnh đề bổ sung (chứ không phải $2l + 1$), và không có biến phụ.
  - **c)** Tất cả các mẫu bit $x_{l-1} \dots x_0$ và $y_{l-1} \dots y_0$ đều hợp lệ, nhưng một số giá trị có thể có hai mẫu khác nhau. Phép mã hóa có $d$ mệnh đề và không có biến phụ.

- **392.** \[22\] Các ô trống trong các sơ đồ sau đây có thể được điền bằng các chữ cái sao cho tất cả các lần xuất hiện của cùng một chữ cái đều liên thông theo nước đi của quân xe (rookwise connected):

![Bài tập 7.2.2.2–392(a): Các câu đố chữ cái liên thông theo quân xe (i)–(v)](../../assets/vol4b/ex_7_2_2_2_392_a.png)

  - **a)** Hãy trình bày cách thực hiện điều đó. (Câu đố *(i)* thì dễ; các câu đố khác thì ít dễ hơn.)
  - **b)** Tương tự, hãy giải các câu đố sau đây — nhưng thay vào đó sử dụng tính liên thông *theo nước đi của quân vua* (kingwise connectedness).

![Bài tập 7.2.2.2–392(b): Các câu đố chữ cái liên thông theo quân vua (vi)–(viii)](../../assets/vol4b/ex_7_2_2_2_392_b.png)

  - **c)** Xây dựng các mệnh đề mà với chúng một bộ giải SAT có thể giải các câu đố tổng quát thuộc loại này: Cho một đồ thị $G$ và các tập đỉnh rời nhau $T_1$, $T_2$, $\dots$, $T_t$, một lời giải cần chỉ ra các tập đỉnh *liên thông* rời nhau $S_1$, $S_2$, $\dots$, $S_t$, với $T_j \subseteq S_j$ với $1 \le j \le t$.

- **393.** \[25\] (T. R. Dawson, 1911.) Chứng minh rằng mỗi quân trắng trong sơ đồ cờ vua đi kèm có thể bắt quân đen tương ứng, thông qua một đường đi không cắt bất kỳ đường đi nào khác. SAT có thể giúp giải bài toán này như thế nào?

![Bài tập 7.2.2.2–393: Câu đố đường đi cờ vua năm 1911 của Dawson](../../assets/vol4b/ex_7_2_2_2_393_chess.png)

- **394.** \[25\] Một cách để mã hóa ràng buộc tối-đa-một $S_{\le 1}(y_1, \dots, y_p)$ là đưa vào $l = \lceil \lg p \rceil$ biến phụ cùng với $nl + n - 2^l$ mệnh đề sau đây, về cơ bản dùng để “quảng bá” (broadcast) giá trị của $j$ khi $y_j$ trở thành đúng:
  $$\bigl(\bar{y}_j \lor (-1)^{b_t} a_t\bigr) \quad \text{với } 1 \le j \le p,\ 1 \le t \le q = \lfloor \lg(2p - j) \rfloor,\ \text{trong đó } 2p - j = (1 b_1 \dots b_q)_2.$$
  Ví dụ, các mệnh đề khi $p = 3$ là $(\bar{y}_1 \lor a_1) \land (\bar{y}_1 \lor \bar{a}_2) \land (\bar{y}_2 \lor a_1) \land (\bar{y}_2 \lor a_2) \land (\bar{y}_3 \lor \bar{a}_1)$.

  Hãy thử nghiệm với phép mã hóa này bằng cách áp dụng nó cho bài toán Langford, sử dụng nó thay cho (13) bất cứ khi nào $p \ge 7$.

- **395.** \[20\] Những mệnh đề nào cần thay thế (15), (16), và (17) nếu ta muốn sử dụng mã hóa thứ tự (order encoding) cho một bài toán tô màu đồ thị?

<!-- [Vol. 4B | Book Page 355 | PDF Page 375] -->
<a id="page-355"></a>

- **► 396.** \[23\] (*Các gợi ý clique kép.*) Nếu $x$ có một trong $d$ giá trị $\{0, 1, \dots, d - 1\}$, ta có thể biểu diễn nó theo kiểu nhị phân đối với *hai* thứ tự khác nhau bằng cách đặt $x^j = [x \ge j]$ và $\hat{x}^j = [x\pi \ge j]$ với $1 \le j < d$, trong đó $\pi$ là một hoán vị đã cho bất kỳ. Ví dụ, nếu $d = 4$ và $(0\pi, 1\pi, 2\pi, 3\pi) = (2, 3, 0, 1)$, các biểu diễn $x^1 x^2 x^3 : \hat{x}^1 \hat{x}^2 \hat{x}^3$ của $0$, $1$, $2$, và $3$ lần lượt là $000{:}110$, $100{:}111$, $110{:}000$, và $111{:}100$. Thứ tự kép này cho phép ta mã hóa các bài toán tô màu đồ thị bằng cách đưa vào không chỉ các gợi ý (162) mà còn cả
  $$\bigl(\overline{\hat{v}_1^{d-k+1}} \lor \cdots \lor \overline{\hat{v}_k^{d-k+1}}\bigr) \land \bigl(\hat{v}_1^{k-1} \lor \cdots \lor \hat{v}_k^{k-1}\bigr),$$
  bất cứ khi nào các đỉnh $\{v_1, \dots, v_k\}$ tạo thành một $k$-clique.

  Hãy giải thích cách xây dựng các mệnh đề cho phép mã hóa này, và thử nghiệm việc tô màu đồ thị quân hậu $n \times n$ khi $(0\pi, 1\pi, 2\pi, 3\pi, 4\pi, \dots) = (0, d - 1, 1, d - 2, 2, \dots)$ là nghịch đảo của hoán vị ống đàn đại phong cầm (organ-pipe permutation).

- **► 397.** \[22\] (N. Tamura, 2014.) Giả sử $x_0$, $x_1$, $\dots$, $x_{p-1}$ là các biến nguyên có miền giá trị $0 \le x_i < d$, được biểu diễn trong mã hóa thứ tự bởi các biến Boole $x_i^j = [x_i \ge j]$ với $0 \le i < p$ và $1 \le j < d$. Chứng minh rằng ràng buộc *tất-cả-khác-nhau* (all-different constraint), “$x_i \ne x_j$ với $0 \le i < j < p$,” có thể được mã hóa đẹp đẽ bằng cách đưa vào các biến nguyên phụ $y_0$, $y_1$, $\dots$, $y_{d-1}$ có miền giá trị $0 \le y_j < p$, được biểu diễn trong mã hóa thứ tự bởi các biến Boole $y_j^i = [y_j \ge i]$ với $1 \le i < p$ và $0 \le j < d$, và bằng cách thiết kế các mệnh đề để ép buộc điều kiện $x_i = j \implies y_j = i$. Hơn nữa, các gợi ý tương tự như (162) có thể được đưa ra.

- **398.** \[18\] Tiếp tục bài tập 397, đâu là cách thích hợp để ép buộc ràng buộc tất-cả-khác-nhau khi $x_0$, $\dots$, $x_{p-1}$ được biểu diễn trong mã hóa *trực tiếp* (direct encoding)?

- **► 399.** \[23\] Nếu các biến $u$ và $v$ biến thiên trên $d$ giá trị $\{1, \dots, d\}$, thật tự nhiên khi mã hóa chúng trực tiếp dưới dạng các dãy $u_1 \dots u_d$ và $v_1 \dots v_d$, trong đó $u_i = [u = i]$ và $v_j = [v = j]$, sử dụng các mệnh đề ít-nhất-một (15) và các mệnh đề tối-đa-một (17). Một *ràng buộc hai ngôi* (binary constraint) cho ta biết những cặp $(i, j)$ nào là hợp lệ; ví dụ, ràng buộc tô màu đồ thị nói rằng $i \ne j$ khi $i$ và $j$ là màu của các đỉnh kề nhau trong một đồ thị nào đó.

  Một cách để chỉ định một ràng buộc như vậy là khẳng định các *mệnh đề loại trừ* (preclusion clauses) $(\bar{u}_i \lor \bar{v}_j)$ cho tất cả các cặp *không hợp lệ* $(i, j)$, như ta đã làm đối với việc tô màu đồ thị trong (16). Nhưng cũng có một cách tổng quát khác: Thay vào đó ta có thể khẳng định các *mệnh đề hỗ trợ* (support clauses)
  $$\bigwedge_{i=1}^d \Bigl(\bar{u}_i \lor \bigvee\{v_j \mid (i, j) \text{ hợp lệ}\}\Bigr) \land \bigwedge_{j=1}^d \Bigl(\bar{v}_j \lor \bigvee\{u_i \mid (i, j) \text{ hợp lệ}\}\Bigr).$$
  Việc tô màu đồ thị với $d$ màu khi đó sẽ được biểu diễn bởi các mệnh đề chẳng hạn như $(\bar{u}_3 \lor v_1 \lor v_2 \lor v_4 \lor \cdots \lor v_d)$, khi $u$ và $v$ kề nhau.

  - **a)** Giả sử $t$ trong số $d^2$ cặp $(i, j)$ là hợp lệ. Cần bao nhiêu mệnh đề loại trừ? Bao nhiêu mệnh đề hỗ trợ?
  - **b)** Chứng minh rằng các mệnh đề hỗ trợ luôn mạnh ít nhất bằng các mệnh đề loại trừ, theo nghĩa là tất cả các hệ quả của các mệnh đề loại trừ dưới phép lan truyền đơn vị cũng là các hệ quả của các mệnh đề hỗ trợ dưới phép lan truyền đơn vị, với bất kỳ phép gán bộ phận nào cho các biến nhị phân $\{u_1, \dots, u_d, v_1, \dots, v_d\}$.
  - **c)** Ngược lại, trong trường hợp ràng buộc tô màu đồ thị, các mệnh đề loại trừ cũng mạnh ít nhất bằng các mệnh đề hỗ trợ (do đó mạnh ngang nhau).
  - **d)** Tuy nhiên, hãy chỉ ra một ràng buộc hai ngôi mà đối với nó các mệnh đề hỗ trợ mạnh hơn ngặt so với các mệnh đề loại trừ.

- **400.** \[25\] Thử nghiệm so sánh các mệnh đề loại trừ với các mệnh đề hỗ trợ bằng cách áp dụng chúng cho bài toán $n$ quân hậu. Sử dụng các Thuật toán L, C, và W để so sánh.

- **401.** \[16\] Nếu $x$ có biểu diễn một ngôi (unary representation) $x^1 x^2 \dots x^{d-1}$, thì biểu diễn một ngôi của (a) $y = \lceil x/2 \rceil$? (b) $z = \lfloor (x + 1)/3 \rfloor$ là gì?

<!-- [Vol. 4B | Book Page 356 | PDF Page 376] -->
<a id="page-356"></a>

- **402.** \[18\] Nếu $x$ có biểu diễn một ngôi $x^1 x^2 \dots x^{d-1}$, hãy mã hóa điều kiện bổ sung rằng $x$ là (a) chẵn; (b) lẻ.

- **403.** \[20\] Giả sử $x$, $y$, $z$ có mã hóa thứ tự, với $0 \le x, y, z < d$. Những mệnh đề nào ép buộc (a) $\min(x, y) \le z$? (b) $\max(x, y) \le z$? (c) $\min(x, y) \ge z$? (d) $\max(x, y) \ge z$?

- **► 404.** \[21\] Tiếp tục bài tập 403, hãy mã hóa điều kiện $|x - y| \ge a$, với một hằng số đã cho $a \ge 1$, sử dụng $d + 1 - a$ mệnh đề có độ dài $\le 4$ và không có biến phụ.

- **► 405.** \[*M23*\] Mục đích của bài tập này là mã hóa ràng buộc $ax + by \le c$, khi $a$, $b$, $c$ là các hằng số nguyên, giả sử rằng $x$, $y$ được mã hóa thứ tự với miền giá trị $[0\mathinner{..}d)$.

  - **a)** Chứng minh rằng chỉ cần xét các trường hợp trong đó $a, b, c > 0$.
  - **b)** Chỉ ra một phép mã hóa phù hợp cho trường hợp đặc biệt $13x - 8y \le 7$, $d = 8$.
  - **c)** Chỉ ra một phép mã hóa phù hợp cho trường hợp đặc biệt $13x - 8y \ge 1$, $d = 8$.
  - **d)** Chỉ định một phép mã hóa hoạt động cho $a$, $b$, $c$, $d$ tổng quát.

- **406.** \[*M24*\] Mã hóa thứ tự cho (a) $xy \le a$ và (b) $xy \ge a$, khi $a$ là một hằng số nguyên.

- **► 407.** \[*M22*\] Nếu $x$, $y$, $z$ được mã hóa thứ tự, với $0 \le x, y < d$ và $0 \le z < 2d - 1$, các mệnh đề
  $$\bigwedge_{k=1}^{2d-2} \bigwedge_{j=\max(0, k+1-d)}^k (\bar{x}^j \lor \bar{y}^{k-j} \lor z^k)$$
  thỏa mãn được khi và chỉ khi $x + y \le z$; đây là ý tưởng cơ bản nằm dưới (20). Một cách khác để mã hóa cùng quan hệ đó là đưa vào các biến mới được mã hóa thứ tự $u$ và $v$, và xây dựng các mệnh đề cho các quan hệ $\lfloor x/2 \rfloor + \lfloor y/2 \rfloor \le u$ và $\lceil x/2 \rceil + \lceil y/2 \rceil \le v$, sử dụng đệ quy các phương pháp cho các số nhỏ hơn $\lceil d/2 \rceil$ và $\lfloor d/2 \rfloor + 1$. Khi đó ta có thể hoàn thành công việc bằng cách đặt $z^1 = v^1$, $z^{2d-2} = v^d$ ($d$ chẵn) hoặc $u^{d-1}$ ($d$ lẻ), và nối thêm các mệnh đề
  $$(\bar{u}^j \lor z^{2j}) \land (\bar{v}^{j+1} \lor z^{2j}) \land (\bar{u}^j \lor \bar{v}^{j+1} \lor z^{2j+1}), \quad \text{với } 1 \le j \le d - 2.$$

  - **a)** Giải thích tại sao phương pháp thay thế này lại hợp lệ.
  - **b)** Với những giá trị nào của $d$ thì phương pháp đó tạo ra ít mệnh đề hơn?
  - **c)** Xét các phương pháp tương tự cho quan hệ $x + y \ge z$.

- **► 408.** \[25\] (*Lập lịch xưởng mở — Open shop scheduling.*) Xét một hệ thống gồm $m$ máy và $n$ công việc, cùng với một ma trận $m \times n$ gồm các trọng số nguyên không âm $W = (w_{ij})$ biểu diễn khoảng thời gian liên tục không ngắt quãng trên máy $i$ mà công việc $j$ cần đến.

  Bài toán lập lịch xưởng mở tìm một cách để hoàn thành toàn bộ công việc trong $t$ đơn vị thời gian, mà không gán hai công việc đồng thời cho cùng một máy và không để hai máy đồng thời được gán cho cùng một công việc. Ta muốn cực tiểu hóa $t$, đại lượng được gọi là “thời gian hoàn thành” (makespan) của lịch trình.

  Ví dụ, giả sử $m = n = 3$ và $W = \left(\begin{smallmatrix} 7 & 0 & 3 \\ 1 & 7 & 2 \\ 2 & 3 & 5 \end{smallmatrix}\right)$. Một thuật toán “tham lam”, liên tục lấp đầy khe thời gian nhỏ nhất theo thứ tự từ điển $(t, i, j)$ sao cho $w_{ij} > 0$ nhưng cả máy $i$ lẫn công việc $j$ đều chưa được lập lịch tại thời điểm $t$, đạt được thời gian hoàn thành bằng $12$ với lịch trình sau đây:

![Bài tập 7.2.2.2–408: Lịch trình xưởng mở có thời gian hoàn thành 12](../../assets/vol4b/ex_7_2_2_2_408_schedule.png)

  - **a)** $12$ có phải là thời gian hoàn thành tối ưu cho ma trận $W$ này không?
  - **b)** Chứng minh rằng thuật toán tham lam luôn tạo ra một lịch trình có thời gian hoàn thành nhỏ hơn $\bigl(\max_{i=1}^m \sum_{j=1}^n w_{ij}\bigr) + \bigl(\max_{j=1}^n \sum_{i=1}^m w_{ij}\bigr)$, trừ khi $W$ hoàn toàn bằng không.

<!-- [Vol. 4B | Book Page 357 | PDF Page 377] -->
<a id="page-357"></a>

  - **c)** Giả sử máy $i$ bắt đầu làm công việc $j$ tại thời điểm $s_{ij}$, khi $w_{ij} > 0$. Các thời điểm bắt đầu này cần thỏa mãn những điều kiện gì để đạt được thời gian hoàn thành $t$?
  - **d)** Chứng minh rằng *mã hóa thứ tự* của các biến $s_{ij}$ này tạo ra các mệnh đề SAT biểu diễn đẹp đẽ bất kỳ bài toán lập lịch xưởng mở nào.
  - **e)** Gọi $\lfloor W/k \rfloor$ là ma trận thu được bằng cách thay mỗi phần tử $w_{ij}$ của $W$ bởi $\lfloor w_{ij}/k \rfloor$. Chứng minh rằng nếu bài toán lập lịch xưởng mở đối với $\lfloor W/k \rfloor$ và $t$ là không thỏa mãn được, thì bài toán đối với $W$ và $kt$ cũng vậy.

- **► 409.** \[*M26*\] Tiếp tục bài tập 408, hãy tìm các thời gian hoàn thành tốt nhất trong các trường hợp sau:

  - **a)** $m = 3$, $n = 3r + 1$; $w_{1j} = w_{2(r+j)} = w_{3(2r+j)} = a_j$ với $1 \le j \le r$; $w_{1n} = w_{2n} = w_{3n} = \lfloor (a_1 + \cdots + a_r)/2 \rfloor$; ngược lại $w_{ij} = 0$. (Các số nguyên dương $a_j$ được cho trước.)
  - **b)** $m = 4$, $n = r + 2$; $w_{1j} = (r + 1)a_j$ và $w_{2j} = 1$ với $1 \le j \le r$; $w_{2(n-1)} = w_{2n} = (r + 1)\lfloor (a_1 + \cdots + a_r)/2 \rfloor$; $w_{3(n-1)} = w_{4n} = w_{2n} + r$; ngược lại $w_{ij} = 0$.
  - **c)** $m = n$; $w_{jj} = n - 2$, $w_{jn} = w_{nj} = 1$ với $1 \le j < n$; ngược lại $w_{ij} = 0$.
  - **d)** $m = 2$; $w_{1j} = a_j$ và $w_{2j} = b_j$ với $1 \le j \le n$, trong đó $a_1 + \cdots + a_n = b_1 + \cdots + b_n = s$ và $a_j + b_j \le s$ với $1 \le j \le n$.

- **410.** \[24\] Chỉ ra các mệnh đề cho ràng buộc $13x - 8y \le 7$ khi $x$ và $y$ được *mã hóa lô-ga-rít* (log-encoded) dưới dạng các số nguyên $3$-bit $x = (x_2 x_1 x_0)_2$ và $y = (y_2 y_1 y_0)_2$. (So sánh với bài tập 405(b).)

- **► 411.** \[25\] Nếu $x = (x_m \dots x_1)_2$, $y = (y_n \dots y_1)_2$, và $z = (z_{m+n} \dots z_1)_2$ ký hiệu các số nhị phân, văn bản chính giải thích cách mã hóa quan hệ $xy = z$ với ít hơn $20mn$ mệnh đề, sử dụng phép nhân Napier–Dadda. Hãy giải thích cách mã hóa các quan hệ $xy \le z$ và $xy \ge z$ với lần lượt ít hơn $9mn$ và $11mn$ mệnh đề.

- **412.** \[40\] Thử nghiệm việc mã hóa các số hơi lớn bằng cách sử dụng biểu diễn cơ số $d$ trong đó mỗi chữ số có mã hóa thứ tự.

- **413.** \[*M22*\] Tìm tất cả các công thức CNF cho hàm $(x_1 \oplus y_1) \lor \cdots \lor (x_n \oplus y_n)$.

- **414.** \[*M20*\] Sẽ còn lại bao nhiêu mệnh đề sau khi các biến phụ $a_1$, $\dots$, $a_{n-1}$ của (169) đã được khử bằng hợp giải?

- **► 415.** \[*M22*\] Tổng quát hóa (169) thành một phép mã hóa thứ tự từ điển trên các véctơ $d$-phân, $(x_1 \dots x_n)_d \le (y_1 \dots y_n)_d$, trong đó mỗi $x_k = x_k^1 + \cdots + x_k^{d-1}$ và $y_k = y_k^1 + \cdots + y_k^{d-1}$ có mã hóa thứ tự. Những sửa đổi nào đối với cách xây dựng của bạn sẽ mã hóa quan hệ *ngặt* $x_1 \dots x_n < y_1 \dots y_n$?

- **416.** \[20\] Mã hóa điều kiện ‘nếu $x_1 \dots x_n = y_1 \dots y_n$ thì $u_1 \dots u_m = v_1 \dots v_m$’, sử dụng $2m + 2n + 1$ mệnh đề và $n + 1$ biến phụ. *Gợi ý:* $2n$ trong số các mệnh đề đó nằm ở (172).

- **417.** \[21\] Tiếp tục bài tập 42, mã hóa Tseytin của phép toán mux ba ngôi ‘$s \leftarrow t\mathbin{?} u : v$’ là gì? Hãy sử dụng nó để giải thích tính đúng đắn của phép dịch các chương trình phân nhánh thông qua (173).

- **418.** \[23\] Sử dụng một chương trình phân nhánh để xây dựng các mệnh đề thỏa mãn được khi và chỉ khi $(x_{ij})$ là một ma trận Boole $m \times n$ có các hàng thỏa mãn hàm bit trọng số ẩn (hidden weighted bit function) $h_n$ và các cột thỏa mãn hàm bù $\bar{h}_m$. Nói cách khác,
  $$r_i = \sum_{j=1}^n x_{ij},\quad c_j = \sum_{i=1}^m x_{ij},\quad \text{và}\quad x_{i r_i} = 1,\ x_{c_j j} = 0,\quad \text{giả sử rằng } x_{i0} = x_{0j} = 0.$$

- **419.** \[*M21*\] Nếu $m, n \ge 3$, hãy tìm (bằng tay) tất cả các nghiệm của bài toán ở bài tập 418 sao cho (a) $\sum x_{ij} = m + 1$ (giá trị nhỏ nhất); (b) $\sum x_{ij} = mn - n - 1$ (giá trị lớn nhất).

- **420.** \[18\] Suy ra (175) một cách cơ học (tức là “không cần suy nghĩ”) từ dây chuyền Boole $s \leftarrow x_1 \oplus x_2$, $c \leftarrow x_1 \land x_2$, $t \leftarrow s \oplus x_3$, $c' \leftarrow s \land x_3$, yêu cầu $c = c' = 0$.

<!-- [Vol. 4B | Book Page 358 | PDF Page 378] -->
<a id="page-358"></a>

- **421.** \[18\] Suy ra (176) một cách cơ học từ chương trình phân nhánh $I_5 = (\bar{1}\mathbin{?} 4 : 3)$, $I_4 = (\bar{2}\mathbin{?} 1 : 2)$, $I_3 = (\bar{2}\mathbin{?} 2 : 0)$, $I_2 = (\bar{3}\mathbin{?} 1 : 0)$, bắt đầu tại $I_5$.

- **422.** \[11\] Lan truyền đơn vị suy ra được điều gì khi mệnh đề bổ sung $(x_1)$ hoặc $(x_2)$ được nối thêm vào (a) $F$ trong (175)? (b) $G$ trong (176)?

- **423.** \[22\] Một biểu diễn $F$ thỏa mãn một điều kiện giống như (180) nhưng với $l$ được thay bằng $\epsilon$ có thể được gọi là “cưỡng bức yếu” (weakly forcing). Bài tập 422 chỉ ra rằng (175) và (176) là cưỡng bức yếu. Có phải BDD của *mọi* hàm đều xác định một phép mã hóa cưỡng bức yếu, thông qua (173), hay không?

- **► 424.** \[20\] Đối ngẫu của hàm Pi có các mệnh đề nguyên tố $\{\bar{1}\bar{2}\bar{3}, \bar{1}3\bar{4}, 2\bar{3}\bar{4}, 234, 12\}$ (xem 7.1.1–(30)). Có thể lược bỏ bất kỳ mệnh đề nào trong số chúng khỏi một biểu diễn cưỡng bức không?

- **425.** \[18\] Một mệnh đề có đúng một literal dương được gọi là một mệnh đề Horn xác định (definite Horn clause), và Thuật toán 7.1.1C tính “lõi” (core) của các mệnh đề như vậy. Nếu $F$ gồm các mệnh đề Horn xác định, hãy chứng minh rằng $x$ nằm trong lõi khi và chỉ khi $F \vdash_1 x$, khi và chỉ khi $F \land (\bar{x}) \vdash_1 \epsilon$.

- **► 426.** \[*M20*\] Giả sử $F$ là một tập mệnh đề biểu diễn $f(x_1, \dots, x_n)$ có sử dụng các biến phụ $\{a_1, \dots, a_m\}$ như trong (170), trong đó $m > 0$. Gọi $G$ là các mệnh đề thu được sau khi biến $a_m$ đã bị khử như trong (112).

  - **a)** Đúng hay sai: Nếu $F$ là cưỡng bức thì $G$ là cưỡng bức.
  - **b)** Đúng hay sai: Nếu $F$ không cưỡng bức thì $G$ không cưỡng bức.

- **427.** \[*M30*\] Chỉ ra một hàm $f(x_1, \dots, x_n)$ mà mọi tập mệnh đề cưỡng bức không sử dụng biến phụ đều có kích thước $\Omega(3^n/n^2)$, mặc dù $f$ thực sự có thể được biểu diễn bởi một số lượng *đa thức* các mệnh đề cưỡng bức khi các biến phụ được đưa vào. *Gợi ý:* Xem bài tập 7.1.1–116.

- **428.** \[*M27*\] Một đồ thị tổng quát $G$ trên các đỉnh $\{1, \dots, n\}$ có thể được đặc trưng bởi $\binom{n}{2}$ biến Boole $X = \{x_{ij} \mid 1 \le i < j \le n\}$, trong đó $x_{ij} = [i \mathrel{\text{---}} j \text{ trong } G]$. Do đó các tính chất của $G$ có thể được xem là các hàm Boole, $f(X)$.

  - **a)** Đặt $f_{nd}(X) = [\chi(G) \le d]$; tức là $f_{nd}$ đúng khi và chỉ khi $G$ có một phép $d$-tô màu. Xây dựng các mệnh đề $F_{nd}$ biểu diễn hàm $f_{nd}(X) \lor y$, sử dụng các biến phụ $Z = \{z_{jk} \mid 1 \le j \le n,\ 1 \le k \le d\}$ có nghĩa là “đỉnh $j$ có màu $k$.”
  - **b)** Giả sử $G_{nd}$ là một biểu diễn cưỡng bức của hàm Boole $F_{nd}(X, y, Z)$, và giả sử rằng $G_{nd}$ có $M$ mệnh đề theo $N$ biến. ($N$ biến này cần bao gồm $\binom{n}{2} + 1 + nd$ biến của $F_{nd}$, cùng với một số lượng tùy ý các biến phụ bổ sung.) Hãy giải thích cách xây dựng một dây chuyền Boole đơn điệu có chi phí $O(M N^2)$ cho hàm $\bar{f}_{nd}$ (xem bài tập 7.1.2–84), khi biết các mệnh đề của $G_{nd}$.

  *Ghi chú:* Noga Alon và Ravi B. Boppana, *Combinatorica* **7** (1987), 1–22, đã chứng minh rằng mọi dây chuyền đơn điệu cho hàm này đều có độ dài $\exp\Omega((n/\log n)^{1/3})$ khi $d + 1 = \lfloor (n/\lg n)^{2/3}/4 \rfloor$. Do đó $M$ và $N$ không thể đồng thời có kích thước đa thức.

- **429.** \[22\] Chứng minh rằng các mệnh đề (20), (21) của Bailleux và Boufkhad là cưỡng bức: Nếu $r$ biến bất kỳ trong các biến $x$ đã được gán bằng $1$, thì lan truyền đơn vị sẽ cưỡng bức tất cả các biến còn lại bằng $0$.

- **430.** \[25\] Tương tự, các mệnh đề (18) và (19) của Sinz là cưỡng bức.

- **► 431.** \[20\] Xây dựng các mệnh đề hiệu quả, cưỡng bức cho quan hệ $x_1 + \cdots + x_m \le y_1 + \cdots + y_n$.

- **432.** \[24\] Bài tập 404 đưa ra các mệnh đề cho quan hệ $|x - y| \ge a$. Chúng có cưỡng bức không?

- **► 433.** \[25\] Các mệnh đề ràng buộc thứ tự từ điển trong (169) có cưỡng bức không?

- **434.** \[21\] Gọi $L_l$ là ngôn ngữ được định nghĩa bởi biểu thức chính quy $0^* 1^l 0^*$; nói cách khác, xâu nhị phân $x_1 \dots x_n$ thuộc $L_l$ khi và chỉ khi nó gồm không hoặc nhiều số $0$ theo sau bởi đúng $l$ số $1$ rồi theo sau bởi không hoặc nhiều số $0$.

  - **a)** Giải thích tại sao các mệnh đề sau đây thỏa mãn được khi và chỉ khi $x_1 \dots x_n \in L_l$: (i) $(\bar{p}_k \lor \bar{x}_k)$, $(\bar{p}_k \lor p_{k-1})$, và $(\bar{p}_{k-1} \lor x_k \lor p_k)$ với $1 \le k \le n$, cùng với $(p_0)$; (ii) $(\bar{q}_k \lor \bar{x}_k)$,

<!-- [Vol. 4B | Book Page 359 | PDF Page 379] -->
<a id="page-359"></a>

    $(\bar{q}_k \lor q_{k+1})$, và $(\bar{q}_{k+1} \lor x_k \lor q_k)$ với $1 \le k \le n$, cùng với $(q_{n+1})$; (iii) $(\bar{r}_k \lor p_{k-1}) \land \bigwedge_{0 \le d < l} (\bar{r}_k \lor x_{k+d}) \land (\bar{r}_k \lor q_{k+l})$ với $1 \le k \le n + 1 - l$, cùng với $(r_1 \lor \cdots \lor r_{n+1-l})$.
  - **b)** Chứng minh rằng các mệnh đề đó là cưỡng bức khi $l = 1$ nhưng không cưỡng bức khi $l = 2$.

- **► 435.** \[28\] Cho $l \ge 2$, hãy xây dựng một tập gồm $O(n\log l)$ mệnh đề đặc trưng cho ngôn ngữ $L_l$ của bài tập 434 và có tính cưỡng bức.

- **436.** \[*M32*\] (*Ô-tô-mát hữu hạn trạng thái không đơn định.*) Một ngôn ngữ chính quy $L$ trên bảng chữ cái $A$ có thể được định nghĩa theo cách quen thuộc sau đây: Gọi $Q$ là một tập hữu hạn các “trạng thái,” và gọi $I \subseteq Q$ cùng $O \subseteq Q$ là các “trạng thái vào” và “trạng thái ra” được chỉ định. Đồng thời gọi $T \subseteq Q \times A \times Q$ là một tập các “quy tắc chuyển.” Khi đó xâu $x_1 \dots x_n$ thuộc $L$ khi và chỉ khi có một dãy trạng thái $q_0$, $q_1$, $\dots$, $q_n$ sao cho $q_0 \in I$, $(q_{k-1}, x_k, q_k) \in T$ với $1 \le k \le n$, và $q_n \in O$.

  Cho một định nghĩa như vậy, trong đó $A = \{0, 1\}$, hãy sử dụng các biến phụ để xây dựng các mệnh đề thỏa mãn được khi và chỉ khi $x_1 \dots x_n \in L$. Các mệnh đề phải là cưỡng bức, và có tối đa $O(n|T|)$ mệnh đề như vậy.

  Làm ví dụ, hãy viết tường minh các mệnh đề cho ngôn ngữ $L_2 = 0^* 1^2 0^*$ của bài tập 434.

- **437.** \[*M21*\] Mở rộng bài tập 436 cho trường hợp tổng quát khi $A$ có nhiều hơn hai chữ cái.

- **438.** \[21\] Xây dựng một tập các mệnh đề cưỡng bức thỏa mãn được khi và chỉ khi một xâu nhị phân đã cho $x_1 \dots x_n$ chứa đúng $t$ mạch (runs) các số $1$, có độ dài $(l_1, l_2, \dots, l_t)$ từ trái sang phải. (Một cách tương đương, xâu $x_1 \dots x_n$ phải thuộc ngôn ngữ được định nghĩa bởi biểu thức chính quy $0^* 1^{l_1} 0^+ 1^{l_2} 0^+ \dots 0^+ 1^{l_t} 0^*$.)

- **► 439.** \[30\] Tìm các mệnh đề cưỡng bức hiệu quả cho ràng buộc $x_1 + \cdots + x_n = t$ và không có hai số $1$ liên tiếp nào. (Đây là trường hợp đặc biệt $l_1 = \cdots = l_t = 1$ của bài tập trước, nhưng có thể có một cách xây dựng đơn giản hơn nhiều.)

- **440.** \[*M33*\] Mở rộng bài tập 436 cho *các ngôn ngữ phi ngữ cảnh* (context free languages), vốn có thể được định nghĩa bởi một tập $S \subseteq N$ và bởi các quy tắc sản xuất $U$ và $W$ có các dạng quen thuộc sau đây: $U \subseteq \{P \to a \mid P \in N,\ a \in A\}$ và $W \subseteq \{P \to QR \mid P, Q, R \in N\}$, trong đó $N$ là một tập các “ký hiệu không kết thúc.” Một xâu $x_1 \dots x_n$ với mỗi $x_j \in A$ thuộc ngôn ngữ khi và chỉ khi nó có thể được sinh ra từ một ký hiệu không kết thúc $P \in S$.

- **441.** \[*M35*\] Chứng minh rằng bất kỳ hàm ngưỡng nào $f(x_1, \dots, x_n) = [w_1 x_1 + \cdots + w_n x_n \ge t]$ đều có một biểu diễn cưỡng bức có kích thước đa thức theo $\log|w_1| + \cdots + \log|w_n|$.

- **► 442.** \[*M27*\] Quan hệ lan truyền đơn vị $\vdash_1$ có thể được tổng quát hóa thành lan truyền cấp $k$, ký hiệu $\vdash_k$, như sau: Giả sử $F$ là một họ mệnh đề và $l$ là một literal. Nếu $(l_1, l_2, \dots, l_p)$ là một dãy các literal, ta viết $L_q^- = \{l_1, \dots, l_{q-1}, \bar{l}_q\}$ với $1 \le q \le p$. Khi đó
  $$\begin{aligned}
  F \vdash_0 l &\iff \epsilon \in F; \\
  F \vdash_{k+1} l &\iff F|L_1^- \vdash_k \epsilon,\ F|L_2^- \vdash_k \epsilon,\ \dots,\ \text{và } F|L_p^- \vdash_k \epsilon \\
  &\phantom{\iff{}} \qquad\text{với các literal phân biệt ngặt nào đó } l_1, l_2, \dots, l_p \text{ có } l_p = l; \\
  F \vdash_k \epsilon &\iff F \vdash_k l \text{ và } F \vdash_k \bar{l} \text{ với một literal } l \text{ nào đó.}
  \end{aligned}$$

  - **a)** Kiểm chứng rằng $\vdash_1$ tương ứng với lan truyền đơn vị theo định nghĩa này.
  - **b)** Mô tả $\vdash_2$ một cách không hình thức, sử dụng khái niệm “các literal thất bại.”
  - **c)** Chứng minh rằng $F \vdash_k \epsilon$ hoặc $F \vdash_k \bar{l}$ kéo theo $F|l \vdash_k \epsilon$ với mọi literal $l$, và hơn nữa $F \vdash_k \epsilon$ kéo theo $F \vdash_{k+1} \epsilon$, với mọi $k \ge 0$.
  - **d)** Đúng hay sai: $F \vdash_k l$ kéo theo $F \vdash_{k+1} l$.
  - **e)** Đặt $L_k(F) = \{l \mid F \vdash_k l\}$. $L_k(R')$ là gì, trong đó $R'$ xuất hiện ở (7) và $k \ge 0$?
  - **f)** Cho $k \ge 1$, hãy giải thích cách tính $L_k(F)$ và $F|L_k(F)$ trong $O(n^{2k-1} m)$ bước, khi $F$ có $m$ mệnh đề theo $n$ biến.

<!-- [Vol. 4B | Book Page 360 | PDF Page 380] -->
<a id="page-360"></a>

- **443.** \[*M24*\] (*Một phân cấp độ khó.*) Tiếp tục bài tập trước, một họ mệnh đề $F$ được gọi là thuộc lớp $\text{UC}_k$ nếu nó có tính chất là
  $$F|L \vdash \epsilon \implies F|L \vdash_k \epsilon \qquad \text{với mọi tập các literal phân biệt ngặt } L.$$
  (“Bất cứ khi nào một phép gán bộ phận tạo ra các mệnh đề không thỏa mãn được, sự mâu thuẫn có thể được phát hiện bằng lan truyền cấp $k$.”) Và $F$ được gọi là thuộc lớp $\text{PC}_k$ nếu
  $$F|L \vdash l \implies F|L \vdash_k l \qquad \text{với mọi tập các literal phân biệt ngặt } L \cup l.$$

  - **a)** Chứng minh rằng $\text{PC}_0 \subset \text{UC}_0 \subset \text{PC}_1 \subset \text{UC}_1 \subset \text{PC}_2 \subset \text{UC}_2 \subset \cdots$, trong đó các bao hàm tập hợp là ngặt (mỗi lớp được chứa trong nhưng không bằng lớp kế tiếp nó).
  - **b)** Mô tả tất cả các họ $F$ thuộc lớp nhỏ nhất, $\text{PC}_0$.
  - **c)** Đưa ra các ví dụ thú vị về các họ trong lớp nhỏ thứ hai, $\text{UC}_0$.
  - **d)** Đúng hay sai: Nếu $F$ chứa $n$ biến, $F \in \text{PC}_n$.
  - **e)** Đúng hay sai: Nếu $F$ chứa $n$ biến, $F \in \text{UC}_{n-1}$.
  - **f)** Các mệnh đề $R'$ của (7) nằm ở đâu trong phân cấp này?

- **444.** \[*M26*\] Thuật toán *hợp giải đơn vị nhìn trước đơn* (single lookahead unit resolution) sau đây, được gọi là SLUR, trả về ‘sat’, ‘unsat’, hoặc ‘maybe’, tùy thuộc vào việc một tập mệnh đề đã cho $F$ là thỏa mãn được, không thỏa mãn được, hay vượt quá khả năng quyết định của nó thông qua các phép lan truyền dễ dàng:

  - **E1.** [Lan truyền.] Nếu $F \vdash_1 \epsilon$, kết thúc (‘unsat’). Ngược lại đặt $F \leftarrow F|\{l \mid F \vdash_1 l\}$.
  - **E2.** [Đã thỏa mãn?] Nếu $F = \emptyset$, kết thúc (‘sat’). Ngược lại gán $l$ bằng một literal bất kỳ bên trong $F$.
  - **E3.** [Nhìn trước và lan truyền.] Nếu $F|l \not\vdash_1 \epsilon$, đặt $F \leftarrow F|l|\{l' \mid F|l \vdash_1 l'\}$ và quay lại E2. Ngược lại nếu $F|\bar{l} \not\vdash_1 \epsilon$, đặt $F \leftarrow F|\bar{l}|\{l' \mid F|\bar{l} \vdash_1 l'\}$ và quay lại E2. Ngược lại kết thúc (‘maybe’). $\blacksquare$

  Lưu ý rằng thuật toán này không quay lui sau khi đã cam kết ở E2 với $l$ hoặc $\bar{l}$.

  - **a)** Nếu $F$ gồm các mệnh đề Horn, có thể đã được đổi tên (xem bài tập 7.1.1–55), hãy chứng minh rằng SLUR sẽ không bao giờ trả về ‘maybe’, bất kể nó chọn $l$ như thế nào ở bước E2.
  - **b)** Tìm bốn mệnh đề $F$ trên ba biến sao cho SLUR luôn trả về ‘sat’, mặc dù $F$ *không* phải là một tập các mệnh đề Horn có thể đã được đổi tên.
  - **c)** Chứng minh rằng SLUR không bao giờ trả về ‘maybe’ khi và chỉ khi $F \in \text{UC}_1$ (xem bài tập 443).
  - **d)** Giải thích cách cài đặt SLUR trong thời gian tuyến tính theo tổng độ dài các mệnh đề.

- **► 445.** \[22\] Tìm các chứng chỉ không thỏa mãn được ngắn cho các mệnh đề chuồng bồ câu (106)–(107), khi chúng được bổ sung bởi (a) (181); (b) (182); (c) (183).

- **446.** \[*M10*\] Số cạnh lớn nhất trong một đồ thị con của $K_{m,n}$ có chu vi (girth) $\ge 6$ là bao nhiêu? (Biểu diễn câu trả lời của bạn theo $Z(m, n)$.)

- **► 447.** \[22\] Xác định số cạnh lớn nhất trong một đồ thị con chu vi $8$ của $K_{8,8}$.

- **448.** \[*M25*\] $Z(m, n)$ là bao nhiêu khi $m$ lẻ và $n = m(m - 1)/6$? *Gợi ý:* Xem 6.5–(16).

- **449.** \[21\] Chỉ ra các ma trận $n \times n$ không chứa hình chữ nhật bốn góc $1$ (quad-free) chứa số lượng số $1$ lớn nhất và tuân theo các ràng buộc thứ tự từ điển (185), (186), với $8 \le n \le 16$.

- **450.** \[25\] Chứng minh rằng về cơ bản chỉ có một hệ thống điểm và đường thẳng $10 \times 10$ không chứa tứ giác (quad-free) với $34$ quan hệ liên thuộc. *Gợi ý:* Trước hết hãy chứng minh rằng mỗi đường thẳng phải chứa hoặc $3$ điểm hoặc $4$ điểm; do đó mỗi điểm phải thuộc hoặc $3$ đường thẳng hoặc $4$ đường thẳng.

- **► 451.** \[28\] Tìm một cách tô màu các ô vuông của một bàn cờ $10 \times 10$ bằng ba màu, sao cho không có hình chữ nhật nào có bốn góc cùng màu. Chứng minh thêm rằng mọi bàn cờ “hình chữ nhật phi sắc” (nonchromatic rectangle) như vậy đều có phân phối màu $\{34, 34, 32\}$, chứ không phải $\{34, 33, 33\}$. Nhưng hãy chứng minh rằng nếu bất kỳ ô vuông nào của bàn cờ bị loại bỏ, thì có thể có một hình chữ nhật phi sắc với $33$ ô vuông của mỗi màu.

<!-- [Vol. 4B | Book Page 361 | PDF Page 381] -->
<a id="page-361"></a>

- **452.** \[34\] Tìm một hình chữ nhật phi sắc với *bốn* màu trên một bàn cờ $18 \times 18$.

- **453.** \[*M23*\] Một ma trận $m \times n$ $X = (x_{ij})$ được gọi là *phân rã được* (decomposable) nếu nó có các chỉ số hàng $R \subseteq \{1, \dots, m\}$ và các chỉ số cột $C \subseteq \{1, \dots, n\}$ sao cho $0 < |R| + |C| < m + n$, với $x_{ij} = 0$ bất cứ khi nào $(i \in R \text{ và } j \notin C)$ hoặc $(i \notin R \text{ và } j \in C)$. Nó biểu diễn một đồ thị hai phía trên các đỉnh $\{u_1, \dots, u_m\}$ và $\{v_1, \dots, v_n\}$, nếu $[u_i \mathrel{\text{---}} v_j] = [x_{ij} \ne 0]$.

  - **a)** Chứng minh rằng $X$ không phân rã được khi và chỉ khi đồ thị hai phía của nó liên thông.
  - **b)** *Tổng trực tiếp* $X' \oplus X''$ của các ma trận $X'$ và $X''$, trong đó $X'$ có kích thước $m' \times n'$ và $X''$ có kích thước $m'' \times n''$, là ma trận “đường chéo khối” $(m' + m'') \times (n' + n'')$ $X$ có $X'$ ở góc trên bên trái, $X''$ ở góc dưới bên phải, và các số không ở những vị trí khác (xem 7–(40)). Đúng hay sai: Nếu các hàng và các cột của $X'$ và $X''$ không âm và được sắp thứ tự từ điển như trong (185) và (186), thì các hàng và các cột của $X$ cũng vậy.
  - **c)** Giả sử $X$ là một ma trận không âm bất kỳ có các hàng và các cột không tăng theo thứ tự từ điển, như trong (185) và (186). Đúng hay sai: $X$ phân rã được khi và chỉ khi $X$ là một tổng trực tiếp của các ma trận nhỏ hơn $X'$ và $X''$.

- **454.** \[15\] Nếu $\tau$ là một tự đồng cấu (endomorphism) đối với các nghiệm của $f$, hãy chứng minh rằng $f(x) = f(x\tau)$ với mọi phần tử *chu trình* $x$ (mọi phần tử nằm trong một chu trình của $\tau$).

- **455.** \[*M20*\] Giả sử ta biết rằng (187) là một tự đồng cấu của các mệnh đề đã cho $F$ nào đó trên các biến $\{x_1, x_2, x_3, x_4\}$. Ta có thể chắc chắn rằng $F$ thỏa mãn được khi và chỉ khi $F \land C$ thỏa mãn được hay không, khi (a) $C = \bar{1}2\bar{4}$, tức là $C = (\bar{x}_1 \lor x_2 \lor \bar{x}_4)$? (b) $C = 2\bar{3}\bar{4}$? (c) $C = 123$? (d) $C = 1\bar{3}4$?

- **456.** \[*M21*\] (187) là một tự đồng cấu của bao nhiêu hàm $f(x_1, x_2, x_3, x_4)$?

- **457.** \[*HM19*\] Chứng minh rằng mọi hàm Boole $f(x_1, x_2, x_3, x_4)$ đều có nhiều hơn $51$ triệu tỷ ($51 \times 10^{15}$) tự đồng cấu, và một hàm $n$ biến có nhiều hơn $2^{2^n(n-1)}$ tự đồng cấu.

- **458.** \[20\] Việc rút gọn các mệnh đề bằng cách loại bỏ một phép tự túc (autarky) có thể được xem là việc khai thác một tự đồng cấu. Hãy giải thích tại sao.

- **► 459.** \[20\] Gọi $X_{ij}$ là ma trận con của $X$ gồm $i$ hàng đầu tiên và $j$ cột đầu tiên. Chứng minh rằng các số $\operatorname{sweep}(X_{ij})$ thỏa mãn một hệ thức truy hồi đơn giản, từ đó dễ dàng tính được $\operatorname{sweep}(X) = \operatorname{sweep}(X_{mn})$.

- **460.** \[21\] Cho $m$, $n$, $k$, và $r$, hãy xây dựng các mệnh đề được thỏa mãn bởi một ma trận nhị phân $m \times n$ $X = (x_{ij})$ khi và chỉ khi $\operatorname{sweep}(X) \le k$ và $\sum_{i,j} x_{ij} \ge r$.

- **461.** \[20\] Những mệnh đề bổ sung nào sẽ loại trừ các điểm không bất động của $\tau_1$ và $\tau_2$?

- **462.** \[*M22*\] Giải thích tại sao $\tau_1$, $\tau_2$, và $\tau_3$ bảo toàn tính thỏa mãn được trong bài toán quét (sweep problem).

- **► 463.** \[*M21*\] Chứng minh rằng $X$ là một điểm bất động của $\tau_1$, $\tau_2$, và $\tau_3$ khi và chỉ khi các hàng và các cột của nó không giảm. Do đó giá trị lớn nhất của $\nu X = \sum_{i,j} x_{ij}$ trên tất cả các ma trận nhị phân có độ quét $k$ là một hàm đơn giản của $m$, $n$, và $k$.

- **► 464.** \[*M25*\] Các phép biến đổi $\tau_1$ và $\tau_2$ không làm thay đổi ma trận ví dụ $10 \times 10$ của văn bản chính. Chứng minh rằng chúng sẽ không bao giờ làm thay đổi *bất kỳ* ma trận $10 \times 10$ nào có độ quét $3$ mà có $\nu X = 51$.

- **465.** \[*M21*\] Giải thích tính đúng đắn của quy tắc trong văn bản chính cho các tự đồng cấu đồng thời trong bài toán cặp ghép hoàn hảo: Bất kỳ cặp ghép hoàn hảo nào cũng phải dẫn đến một cặp ghép được giữ bất động bởi mọi $\tau_{uv}$.

- **466.** \[*M23*\] Chứng minh rằng khi $mn$ chẵn, quy tắc chẵn-lẻ (190) của văn bản chính cho các tự đồng cấu của các phép phủ đô-mi-nô $m \times n$ có đúng một điểm bất động.

- **467.** \[20\] Cắt xén các bàn cờ $7 \times 8$ và $8 \times 7$ bằng cách loại bỏ các ô góc trên bên phải và góc dưới bên trái. Những phép phủ đô-mi-nô nào được giữ bất động bởi tất cả các tự đồng cấu chẵn-lẻ giống như (190)?

<!-- [Vol. 4B | Book Page 362 | PDF Page 382] -->
<a id="page-362"></a>

- **468.** \[20\] Thử nghiệm với bài toán bàn cờ bị cắt xén khi các tự đồng cấu chẵn-lẻ được sửa đổi sao cho (a) chúng sử dụng *cùng* một quy tắc cho mọi $i$ và $j$; hoặc (b) mỗi tự đồng cấu thực hiện một lựa chọn ngẫu nhiên độc lập giữa ngang và dọc.

- **► 469.** \[*M25*\] Tìm một chứng chỉ không thỏa mãn được $(C_1, C_2, \dots, C_t)$ cho sự kiện rằng một bàn cờ $8 \times 8$ trừ đi các ô $(1, 8)$ và $(8, 1)$ không thể được phủ chính xác bởi các quân đô-mi-nô $h_{ij}$ và $v_{ij}$ được giữ bất động dưới tất cả các tự đồng cấu chẵn-lẻ. Mỗi $C_k$ với $1 \le k < t$ phải là một literal dương đơn lẻ. (Do đó các mệnh đề cho bài toán này thuộc lớp tương đối đơn giản $\text{PC}_2$ trong phân cấp của bài tập 443.)

- **► 470.** \[*M22*\] Một lớp tự đồng cấu khác, một tự đồng cấu cho *mọi* $4$-chu trình, cũng có thể được sử dụng trong các bài toán cặp ghép hoàn hảo: Giả sử *các đỉnh* (thay vì các cạnh) được sắp thứ tự toàn phần theo một cách nào đó. Mọi $4$-chu trình đều có thể được viết là $v_0 \mathrel{\text{---}} v_1 \mathrel{\text{---}} v_2 \mathrel{\text{---}} v_3 \mathrel{\text{---}} v_0$, với $v_0 > v_1 > v_3$ và $v_0 > v_2$; tự đồng cấu tương ứng làm thay đổi bất kỳ nghiệm nào có $v_0 v_1 = v_2 v_3 = 1$ bằng cách đặt $v_0 v_1 \leftarrow v_2 v_3 \leftarrow 0$ và $v_1 v_2 \leftarrow v_3 v_0 \leftarrow 1$. Chứng minh rằng mọi cặp ghép hoàn hảo đều dẫn đến một điểm bất động của tất cả các phép biến đổi này.

- **471.** \[16\] Tìm tất cả các điểm bất động của các ánh xạ trong bài tập 470 khi đồ thị là $K_{2n}$.

- **472.** \[*M25*\] Chứng minh rằng các tự đồng cấu chẵn-lẻ chẳng hạn như (190) trong bài toán phủ đô-mi-nô có thể được xem là các trường hợp riêng của các tự đồng cấu trong bài tập 470.

- **► 473.** \[*M23*\] Tổng quát hóa bài tập 470 thành các tự đồng cấu cho các mệnh đề không thỏa mãn được của các bài toán tính chẵn lẻ trên đồ thị của Tseytin trong bài tập 245.

- **474.** \[*M20*\] Một hoán vị có dấu $\sigma$ là một *phép đối xứng* (symmetry) của $f(x)$ khi và chỉ khi $f(x) = f(x\sigma)$ với mọi $x$, và nó là một *phép phản đối xứng* (antisymmetry) khi và chỉ khi ta có $f(x) = \bar{f}(x\sigma)$ với mọi $x$.

  - **a)** Có thể có bao nhiêu hoán vị có dấu của $n$ phần tử?
  - **b)** Viết $7 5 \bar{1} \bar{4} \bar{2} 6 \bar{3}$ dưới dạng chu trình, như một hoán vị không dấu của $\{1, \dots, 7, \bar{1}, \dots, \bar{7}\}$.
  - **c)** $\bar{4} 1 3 \bar{2}$ là một phép đối xứng của bao nhiêu hàm $f$ bốn biến?
  - **d)** $\bar{4} 1 3 \bar{2}$ là một phép phản đối xứng của bao nhiêu hàm $f$ bốn biến?
  - **e)** $7 5 \bar{1} \bar{4} \bar{2} 6 \bar{3}$ là một phép đối xứng hoặc phản đối xứng của bao nhiêu hàm $f(x_1, \dots, x_7)$?

- **475.** \[*M22*\] Tiếp tục bài tập 474, một hàm Boole được gọi là *bất đối xứng* (asymmetric) nếu phép đồng nhất là phép đối xứng duy nhất của nó; nó là *hoàn toàn bất đối xứng* (totally asymmetric) nếu nó bất đối xứng và không có phép phản đối xứng nào.

  - **a)** Nếu $f$ hoàn toàn bất đối xứng, có bao nhiêu hàm tương đương với $f$ dưới các phép toán hoán vị các biến, lấy bù các biến, và/hoặc lấy bù hàm?
  - **b)** Theo (a) và 7.1.1–(95), hàm $(x \lor y) \land (x \oplus z)$ không phải là hoàn toàn bất đối xứng. Phép đối xứng không tầm thường của nó là gì?
  - **c)** Chứng minh rằng nếu $f$ không phải là bất đối xứng, nó có một tự đẳng cấu cấp nguyên tố $p$.
  - **d)** Chứng minh rằng nếu $(uvw)(\bar{u}\bar{v}\bar{w})$ là một phép đối xứng của $f$, thì $(uv)(\bar{u}\bar{v})$ cũng vậy.
  - **e)** Đưa ra một khẳng định tương tự nếu $f$ có một phép đối xứng có dạng $(uvwxy)(\bar{u}\bar{v}\bar{w}\bar{x}\bar{y})$.
  - **f)** Kết luận rằng, nếu $n \le 5$, hàm Boole $f(x_1, \dots, x_n)$ là hoàn toàn bất đối xứng khi và chỉ khi không có phép đối hợp có dấu (signed involution) nào là một phép đối xứng hoặc phản đối xứng của $f$.
  - **g)** Tuy nhiên, hãy chỉ ra một phản ví dụ cho khẳng định đó khi $n = 6$.

- **476.** \[*M23*\] Với $n \le 5$, hãy tìm các hàm Boole của $n$ biến mà (a) bất đối xứng nhưng không hoàn toàn bất đối xứng; (b) hoàn toàn bất đối xứng. Hơn nữa, các hàm của bạn phải là dễ tính giá trị nhất (theo nghĩa có một dây chuyền Boole nhỏ nhất có thể), trong số tất cả các hàm thỏa mãn yêu cầu. *Gợi ý:* Kết hợp các bài tập 475 và 477.

- **► 477.** \[23\] (*Tính giá trị Boole tối ưu.*) Xây dựng các mệnh đề thỏa mãn được khi và chỉ khi có một dây chuyền Boole chuẩn $r$-bước tính $m$ hàm đã cho $g_1$,

<!-- [Vol. 4B | Book Page 363 | PDF Page 383] -->
<a id="page-363"></a>

  $\dots$, $g_m$ trên $n$ biến. (Ví dụ, nếu $n = 3$ và $g_1 = \langle x_1 x_2 x_3 \rangle$, $g_2 = x_1 \oplus x_2 \oplus x_3$, các mệnh đề như vậy với $r = 4$ và $5$ cho phép một bộ giải SAT khám phá ra một “bộ cộng đầy đủ” (full adder) có chi phí nhỏ nhất; xem 7.1.2–(1) và 7.1.2–(22).) *Gợi ý:* Biểu diễn từng bit của các bảng chân trị.

- **► 478.** \[23\] Đề xuất các cách để phá vỡ tính đối xứng trong các mệnh đề của bài tập 477.

- **► 479.** \[25\] Sử dụng công nghệ SAT để tìm các mạch tối ưu cho các bài toán sau đây:

  - **a)** Tính $z_2$, $z_1$, và $z_0$, khi $x_1 + x_2 + x_3 + x_4 = (z_2 z_1 z_0)_2$ (xem 7.1.2–(27)).
  - **b)** Tính $z_2$, $z_1$, và $z_0$, khi $x_1 + x_2 + x_3 + x_4 + x_5 = (z_2 z_1 z_0)_2$.
  - **c)** Tính cả bốn hàm đối xứng $S_0$, $S_1$, $S_2$, $S_3$ của $\{x_1, x_2, x_3\}$.
  - **d)** Tính cả năm hàm đối xứng $S_0$, $S_1$, $S_2$, $S_3$, $S_4$ của $\{x_1, x_2, x_3, x_4\}$.
  - **e)** Tính hàm đối xứng $S_3(x_1, x_2, x_3, x_4, x_5, x_6)$.
  - **f)** Tính hàm đối xứng $S_{0,4}(x_1, \dots, x_6) = [(x_1 + \cdots + x_6) \bmod 4 = 0]$.
  - **g)** Tính cả tám minterm của $\{x_1, x_2, x_3\}$ (xem 7.1.2–(30)).

- **480.** \[25\] Giả sử các giá trị $0$, $1$, $2$ được mã hóa bởi các mã hai bit $x_l x_r = 00$, $01$, và $1\ast$, tương ứng, trong đó $10$ và $11$ đều biểu diễn $2$. (Xem Phương trình 7.1.3–(120).)

  - **a)** Tìm một mạch tối ưu cho phép cộng mod $3$: $z_l z_r = (x_l x_r + y_l y_r) \bmod 3$.
  - **b)** Tìm một mạch tối ưu tính $z_l z_r = (x_1 + x_2 + x_3 + y_l y_r) \bmod 3$.
  - **c)** Kết luận rằng $[x_1 + \cdots + x_n \equiv a\ (\text{modulo } 3)]$ có thể được tính trong $< 3n$ bước.

- **► 481.** \[28\] Một cặp bit có thứ tự $xy$ có thể được mã hóa bởi một cặp bit có thứ tự khác $[\![xy]\!] = (x \oplus y)y$ mà không làm mất thông tin, bởi vì $[\![xy]\!] = uv$ kéo theo $[\![uv]\!] = xy$.

  - **a)** Tìm một mạch tối ưu tính $([\![zz']\!])_2 = x_1 + x_2 + x_3$.
  - **b)** Đặt $\nu[\![uv]\!] = (u \oplus v) + v$, và lưu ý rằng $\nu[\![00]\!] = 0$, $\nu[\![01]\!] = 2$, $\nu[\![1\ast]\!] = 1$. Tìm một mạch tối ưu mà, khi biết $x_1 \dots x_5$, tính $z_1 z_2 z_3$ sao cho ta có $\nu[\![x_1 x_2]\!] + \nu[\![x_3 x_4]\!] + x_5 = 2\nu[\![z_1 z_2]\!] + z_3$.
  - **c)** Sử dụng mạch đó để chứng minh bằng quy nạp rằng “tổng ngang” (sideways sum) $(z_{\lfloor \lg n \rfloor} \dots z_1 z_0)_2 = x_1 + x_2 + \cdots + x_n$ luôn có thể được tính với ít hơn $4.5n$ cổng.

- **► 482.** \[26\] (*Các mẫu sai lệch Erdős — Erdős discrepancy patterns.*) Dãy nhị phân $y_1 \dots y_t$ được gọi là *cân bằng mạnh* (strongly balanced) nếu ta có $\bigl|\sum_{j=1}^k (2y_j - 1)\bigr| \le 2$ với $1 \le k \le t$.

  - **a)** Chứng minh rằng điều kiện cân bằng này chỉ cần được kiểm tra với các số lẻ $k \ge 3$.
  - **b)** Mô tả các mệnh đề đặc trưng một cách hiệu quả cho một dãy cân bằng mạnh.
  - **c)** Xây dựng các mệnh đề được thỏa mãn bởi $x_1 x_2 \dots x_n$ khi và chỉ khi $x_d x_{2d} \dots x_{\lfloor n/d \rfloor d}$ là cân bằng mạnh với $1 \le d \le n$.

- **483.** \[21\] Tính đối xứng giữa các màu đã được phá vỡ trong các bài toán tô màu ở Bảng 6 bằng cách gán các màu cố định cho một clique lớn trong mỗi đồ thị. Nhưng nhiều đồ thị không có clique lớn, nên cần một chiến lược khác. Hãy giải thích cách mã hóa nguyên lý “xâu tăng trưởng hạn chế” (restricted growth string; xem Mục 7.2.1.5) bằng các mệnh đề thích hợp, khi biết một thứ tự $v_1 v_2 \dots v_n$ của các đỉnh: Màu của $v_j$ tối đa chỉ được lớn hơn một đơn vị so với màu lớn nhất đã được gán cho $\{v_1, \dots, v_{j-1}\}$. (Nói riêng, $v_1$ luôn có màu $1$.)

  Hãy thử nghiệm sơ đồ này bằng cách áp dụng nó cho các đồ thị Mycielski của bài tập 7.2.2.1–116.

- **484.** \[22\] (*Dập tắt đồ thị — Graph quenching.*) Một đồ thị có các đỉnh $(v_1, \dots, v_n)$ được gọi là “dập tắt được” (quenchable) nếu hoặc (i) $n = 1$; hoặc (ii) có một $k$ sao cho $v_k \mathrel{\text{---}} v_{k+1}$ và đồ thị trên $(v_1, \dots, v_{k-1}, v_{k+1}, \dots, v_n)$ có thể dập tắt được; hoặc (iii) có một $l$ sao cho $v_l \mathrel{\text{---}} v_{l+3}$ và đồ thị trên $(v_1, \dots, v_{l-1}, v_{l+3}, v_{l+1}, v_{l+2}, v_{l+4}, \dots, v_n)$ có thể dập tắt được.

  - **a)** Tìm một đồ thị $4$-phần tử dập tắt được mặc dù $v_3 \not\mathrel{\text{---}} v_4$.
  - **b)** Xây dựng các mệnh đề thỏa mãn được khi và chỉ khi một đồ thị đã cho là dập tắt được. *Gợi ý:* Sử dụng ba loại biến sau đây cho bài toán kiểm tra mô hình này:
<!-- [Vol. 4B | Book Page 364 | PDF Page 384] -->
<a id="page-364"></a>

    $x_{t,i,j} = [v_i \mathrel{\text{---}} v_j \text{ tại thời điểm } t]$, với $1 \le i < j \le n - t$; $q_{t,k} = [\text{một nước đi dập tắt loại (ii) dẫn đến thời điểm } t + 1]$; $s_{t,l} = [\text{một nước đi dập tắt loại (iii) dẫn đến thời điểm } t + 1]$.

- **► 485.** \[23\] Đôi khi các phép chuyển liên tiếp trong bài tập trước là giao hoán: Ví dụ, tác động của $q_{t,k}$ và $q_{t+1,k+1}$ giống với tác động của $q_{t,k+2}$ và $q_{t+1,k}$. Hãy giải thích cách phá vỡ tính đối xứng trong những trường hợp như vậy, bằng cách chỉ cho phép một trong hai khả năng.

- **486.** \[21\] (*Solitaire Ràng Buộc Muộn — Late Binding Solitaire.*) Xáo một bộ bài và chia ra $18$ lá bài; sau đó cố gắng thu gọn $18$ chồng bài này thành một chồng bài duy nhất, sử dụng một dãy các “nước bắt” (captures) trong đó một chồng bài được đặt lên trên một chồng bài khác. Một chồng bài chỉ có thể bắt chồng bài ngay bên trái nó, hoặc chồng bài tìm thấy bằng cách nhảy qua hai chồng bài khác về phía bên trái. Hơn nữa, một nước bắt chỉ được phép nếu lá bài trên cùng ở chồng bài đi bắt có cùng chất hoặc cùng hạng với lá bài trên cùng ở chồng bài bị bắt. Ví dụ, xét ván bài chia sau đây:
  $$\text{J}\heartsuit\ 5\heartsuit\ 10\clubsuit\ 8\diamondsuit\ \text{J}\clubsuit\ \text{A}\clubsuit\ \text{K}\spadesuit\ \text{A}\heartsuit\ 4\clubsuit\ 8\spadesuit\ 5\spadesuit\ 5\diamondsuit\ 2\diamondsuit\ 10\spadesuit\ \text{A}\spadesuit\ 6\heartsuit\ 3\heartsuit\ 10\diamondsuit$$
  Mười nước bắt có thể thực hiện được lúc đầu, bao gồm $5\heartsuit \times \text{J}\heartsuit$, $\text{A}\clubsuit \times\times 10\clubsuit$, và $5\diamondsuit \times 5\spadesuit$. Một số nước bắt sau đó làm cho các nước bắt khác trở nên khả thi, như trong $8\spadesuit \times\times \text{K}\spadesuit \times\times 8\diamondsuit$.

  Nếu các nước bắt phải được thực hiện một cách “tham lam” từ trái sang phải ngay khi có thể, trò chơi này giống hệt $18$ bước đầu tiên của một trò chơi một người cổ điển có tên là “Idle Year,” và ta kết thúc với năm chồng bài \[xem *Dick’s Games of Patience* (1883), 50–52\]. Nhưng nếu ta khéo léo trì hoãn cho đến khi cả $18$ lá bài đều đã được chia ra, ta có thể làm tốt hơn nhiều.

  Hãy chứng minh rằng ta có thể thắng từ thế bài này, nhưng không thắng được nếu nước đi đầu tiên là $\text{A}\clubsuit \times \text{J}\clubsuit$.

- **► 487.** \[27\] Có $\binom{64}{8} = 4426165368$ cách đặt tám quân hậu trên một bàn cờ vua. Cách đây rất lâu, W. H. Turton đã hỏi cách đặt nào trong số chúng làm cho số lượng ô trống không bị tấn công còn lại là lớn nhất. \[Xem W. W. Rouse Ball, *Mathematical Recreations and Problems*, ấn bản lần thứ ba (London: Macmillan, 1896), 109–110.\]

  Mỗi tập con $S$ của các đỉnh của một đồ thị có ba *tập biên* (boundary sets) được định nghĩa như sau:
  $$\begin{aligned}
  \partial S &= \text{tập hợp tất cả các cạnh có đúng một đầu mút } \in S; \\
  \partial_{\text{out}} S &= \text{tập hợp tất cả các đỉnh } \notin S \text{ có ít nhất một đỉnh kề } \in S; \\
  \partial_{\text{in}} S &= \text{tập hợp tất cả các đỉnh } \in S \text{ có ít nhất một đỉnh kề } \notin S.
  \end{aligned}$$
  Hãy tìm kích thước nhỏ nhất và lớn nhất của $\partial S$, $\partial_{\text{out}} S$, và $\partial_{\text{in}} S$, trên tất cả các tập $8$-phần tử $S$ trong đồ thị quân hậu $Q_8$ (bài tập 7.1.4–241). Tập hợp nào trả lời câu hỏi của Turton?

- **► 488.** \[24\] (*Các đạo quân hậu chung sống hòa bình.*) Chứng minh rằng các đạo quân gồm chín quân hậu trắng và chín quân hậu đen có thể cùng tồn tại trên một bàn cờ vua mà không tấn công lẫn nhau, nhưng các đạo quân có kích thước $10$ thì không thể, bằng cách thiết kế các tập mệnh đề thích hợp và áp dụng Thuật toán C. Đồng thời khảo sát tác động của việc phá vỡ tính đối xứng. (Bài toán này có mười sáu phép đối xứng, bởi vì ta có thể tráo đổi màu và/hoặc xoay và/hoặc lấy đối xứng gương bàn cờ.) Các đạo quân hậu cùng tồn tại có thể lớn đến mức nào trên các bàn cờ $n \times n$, với $n \le 11$?

- **489.** \[*M21*\] Tìm một hệ thức truy hồi cho $T_n$, số lượng phép đối hợp có dấu trên $n$ phần tử.

- **► 490.** \[15\] Định lý E có còn đúng khi $p_1 p_2 \dots p_n$ là một hoán vị *có dấu* bất kỳ không?

- **► 491.** \[22\] Các mệnh đề không thỏa mãn được $R$ trong (6) có hoán vị có dấu $234\bar{1}$ là một tự đẳng cấu. Sự kiện này có thể giúp ta kiểm chứng tính không thỏa mãn được của chúng như thế nào?

- **492.** \[*M20*\] Giả sử $\tau$ là một *ánh xạ có dấu* (signed mapping) của các biến $\{x_1, \dots, x_n\}$; ví dụ, ánh xạ có dấu ‘$\bar{4}13\bar{3}$’ biểu thị phép toán $(x_1, x_2, x_3, x_4) \mapsto (x_{\bar{4}}, x_1, x_3, x_{\bar{3}}) = (\bar{x}_4, x_1, x_3, \bar{x}_3)$. Khi một ánh xạ có dấu được áp dụng cho một mệnh đề, một số literal thu được có thể trùng nhau; hoặc hai literal có thể trở thành bù nhau, tạo nên một hằng đúng (tautology). Chẳng hạn, khi $\tau = \bar{4}13\bar{3}$, ta có $(123)\tau = \bar{4}13$, $(13\bar{4})\tau = \bar{4}3$, $(1\bar{3}\bar{4})\tau = \wp$.

<!-- [Vol. 4B | Book Page 365 | PDF Page 385] -->
<a id="page-365"></a>

  Một họ mệnh đề $F$ được gọi là “đóng” dưới một ánh xạ có dấu $\tau$ nếu $C\tau$ bị bao hàm bởi một mệnh đề nào đó của $F$ bất cứ khi nào $C \in F$. Chứng minh rằng $\tau$ là một tự đồng cấu của $F$ trong trường hợp như vậy.

- **493.** \[20\] Bài toán $\mathit{waerden}(3, 3; 9)$ có bốn phép đối xứng, bởi vì ta có thể lấy đối xứng gương và/hoặc lấy bù tất cả các biến. Làm thế nào ta có thể tăng tốc phép chứng minh tính không thỏa mãn được bằng cách thêm các mệnh đề để phá vỡ các phép đối xứng đó?

- **494.** \[21\] Chứng minh rằng nếu $(uvw)(\bar{u}\bar{v}\bar{w})$ là một phép đối xứng của các mệnh đề $F$ nào đó, ta được phép phá vỡ các đối xứng như thể $(uv)(\bar{u}\bar{v})$, $(uw)(\bar{u}\bar{w})$, và $(vw)(\bar{v}\bar{w})$ cũng là các phép đối xứng. Ví dụ, nếu $i < j < k$ và nếu $(ijk)(\bar{i}\bar{j}\bar{k})$ là một phép đối xứng, ta có thể khẳng định $(\bar{x}_i \vee x_j) \wedge (\bar{x}_j \vee x_k)$ đối với thứ tự toàn cục $p_1 \dots p_n = 1 \dots n$. Các mệnh đề hai ngôi tương ứng là gì khi phép đối xứng là (i) $(ij\bar{k})(\bar{i}\bar{j}k)$? (ii) $(i\bar{j}k)(\bar{i}j\bar{k})$? (iii) $(i\bar{j}\bar{k})(\bar{i}jk)$?

- **495.** \[*M22*\] Trình bày chi tiết cách ta có thể giải thích tính đúng đắn của việc nối thêm các mệnh đề để khẳng định (185) và (186), sử dụng Hệ quả E, bất cứ khi nào ta có một bài toán $m \times n$ mà các biến $x_{ij}$ của nó có cả tính đối xứng hàng lẫn tính đối xứng cột. (Nói cách khác, ta giả sử rằng $x_{ij} \mapsto x_{(i\pi)(j\rho)}$ là một tự đẳng cấu với mọi hoán vị $\pi$ của $\{1, \dots, m\}$ và $\rho$ của $\{1, \dots, n\}$.)

- **► 496.** \[*M20*\] B. C. Dull đã lập luận như sau: “Các mệnh đề chuồng bồ câu có tính đối xứng hàng và cột. Do đó ta có thể giả sử rằng các hàng tăng theo thứ tự từ điển từ trên xuống dưới, và các cột tăng theo thứ tự từ điển từ phải sang trái. Hệ quả là bài toán dễ dàng thấy là không thỏa mãn được.” Anh ta có đúng không?

- **497.** \[22\] Sử dụng các phương pháp BDD để xác định số lượng ma trận nhị phân $8 \times 8$ có cả các hàng lẫn các cột theo thứ tự từ điển không giảm. Có bao nhiêu ma trận trong số chúng có đúng $r$ số $1$, với $r = 24$, $r = 25$, $r = 64 - 25 = 39$, và $r = 64 - 24 = 40$?

- **498.** \[22\] Giải thích tính đúng đắn của việc thêm các mệnh đề phá vỡ đối xứng (183) vào các mệnh đề chuồng bồ câu.

- **499.** \[21\] Trong bài toán chuồng bồ câu, việc đưa vào các mệnh đề (183) cùng với các mệnh đề ép buộc thứ tự từ điển của hàng và cột có hợp lệ không?

- **500.** \[16\] Anh sinh viên sớm phát triển J. H. Quick quyết định mở rộng nguyên lý mỏ lết (monkey wrench principle), lập luận rằng nếu $F_0 \cup S \vdash l$ thì các mệnh đề ban đầu $F$ có thể được thay thế bằng $F|l$. Nhưng anh sớm nhận ra sai lầm của mình. Sai lầm đó là gì?

- **501.** \[22\] Martin Gardner đã giới thiệu một bài toán đặt quân hậu thú vị trong *Scientific American* **235**, 4 (tháng 10 năm 1976), 134–137: “Đặt $r$ quân hậu trên một bàn cờ $m \times n$ sao cho (i) không có ba quân hậu nào nằm trên cùng một hàng, cột, hoặc đường chéo; (ii) không có ô trống nào có thể được chiếm chỗ mà không vi phạm quy tắc (i); và (iii) $r$ nhỏ nhất có thể.” Hãy xây dựng các mệnh đề thỏa mãn được khi và chỉ khi có một nghiệm cho các điều kiện (i) và (ii) với tối đa $r$ quân hậu. (Một bài toán tương tự đã được xét trong bài tập 7.1.4–242.)

- **502.** \[16\] (*Các xâu gần nhất.*) Cho các xâu nhị phân $s_1, \dots, s_m$ có độ dài $n$, và các tham số ngưỡng $r_1, \dots, r_m$, hãy xây dựng các mệnh đề được thỏa mãn bởi $x = x_1 \dots x_n$ khi và chỉ khi $x$ khác với $s_j$ ở tối đa $r_j$ vị trí, với $1 \le j \le m$.

- **503.** \[*M20*\] (*Các xâu phủ.*) Cho $s_j$ và $r_j$ như trong bài tập 502, hãy chứng minh rằng *mọi* xâu có độ dài $n$ đều nằm trong phạm vi $r_j$ bit của một $s_j$ *nào đó* khi và chỉ khi bài toán xâu gần nhất không có nghiệm với các tham số $r_j' = n - 1 - r_j$.

- **► 504.** \[*M21*\] Bài toán trong bài tập 502 có thể được chứng minh là NP-đầy đủ như sau:

  - **a)** Gọi $w_j$ là xâu có độ dài $2n$ hoàn toàn bằng $0$ ngoại trừ các số $1$ ở các vị trí $2j - 1$ và $2j$, và đặt $w_{n+j} = \bar{w}_j$, với $1 \le j \le n$. Hãy mô tả tất cả các xâu nhị phân có độ dài $2n$ khác với mỗi xâu trong $w_1, \dots, w_{2n}$ ở tối đa $n$ vị trí bit.
  - **b)** Cho một mệnh đề $(l_1 \vee l_2 \vee l_3)$ với các literal phân biệt ngặt $l_1, l_2, l_3 \in \{x_1, \dots, x_n, \bar{x}_1, \dots, \bar{x}_n\}$, gọi $y$ là xâu có độ dài $2n$ hoàn toàn bằng không ngoại trừ việc nó có

<!-- [Vol. 4B | Book Page 366 | PDF Page 386] -->
<a id="page-366"></a>

    số $1$ ở vị trí $2k - 1$ khi một $l_i$ nào đó là $\bar{x}_k$, và số $1$ ở vị trí $2k$ khi một $l_i$ nào đó là $x_k$. Một xâu thỏa mãn (a) khác với $y$ ở bao nhiêu vị trí bit?
  - **c)** Cho một bài toán 3SAT $F$ với $m$ mệnh đề và $n$ biến, hãy sử dụng (a) và (b) để xây dựng các xâu $s_1, \dots, s_{m+2n}$ có độ dài $2n$ sao cho $F$ thỏa mãn được khi và chỉ khi bài toán xâu gần nhất thỏa mãn được với $r_j = n + [j > 2n]$.
  - **d)** Minh họa cách xây dựng của bạn ở (c) bằng cách chỉ ra các bài toán xâu gần nhất tương ứng với các bài toán 3SAT đơn giản $R$ và $R'$ trong (6) và (7).

- **505.** \[21\] Thử nghiệm việc làm cho Thuật toán L trở thành không đơn định, bằng cách ngẫu nhiên hóa thứ tự ban đầu của $\mathtt{VAR}$ ở bước L1 giống hệt như $\mathtt{HEAP}$ được khởi tạo ngẫu nhiên ở bước C1. Thuật toán đã sửa đổi hoạt động như thế nào trên, chẳng hạn, các bài toán D3, K0, và W2 của Bảng 6?

- **506.** \[22\] *Đồ thị tương tác biến có trọng số* (weighted variable interaction graph) của một họ mệnh đề có một đỉnh cho mỗi biến và trọng số $\sum 2 / (|c|(|c| - 1))$ giữa các đỉnh $u$ và $v$, trong đó tổng chạy trên tất cả các mệnh đề $c$ chứa cả $\pm u$ lẫn $\pm v$. Hình 95 biểu thị các trọng số này một cách gián tiếp, bằng cách làm cho các cạnh nặng hơn trở nên sẫm màu hơn.

  - **a)** Đúng hay sai: Tổng của tất cả các trọng số cạnh bằng tổng số lượng mệnh đề.
  - **b)** Giải thích tại sao đồ thị cho ca kiểm thử B2 có đúng $6$ cạnh có trọng số $2$. Trọng số của các cạnh khác trong đồ thị đó là bao nhiêu?

- **► 507.** \[21\] (Marijn Heule.) Giải thích tại sao các “vận may bất ngờ” (windfalls; xem (72)) lại giúp Thuật toán L xử lý các bài toán ghép mộng (miter problems) chẳng hạn như D5.

- **508.** \[*M20*\] Theo Bảng 7, Thuật toán C đã chứng minh bài toán T3 là không thỏa mãn được sau khi học khoảng $323$ nghìn mệnh đề. Nó đã đi vào pha thanh lọc (purging phase) ở bước C7 khoảng bao nhiêu lần?

- **509.** \[20\] Một số tác vụ trong “tập huấn luyện” được sử dụng khi tinh chỉnh các tham số của Thuật toán C đã được lấy từ $100$ ca kiểm thử của Bảng 6. Tại sao điều này không dẫn đến hiện tượng “quá khớp” (overfitting — cụ thể là chọn các tham số gắn quá chặt với các mẫu huấn luyện)?

- **510.** \[18\] Khi các điểm dữ liệu A1, A2, $\dots$, X8 được vẽ trong Hình 98, từng điểm một, đôi khi chúng che khuất một phần của các điểm đã được vẽ trước đó, do sự chồng lấp. Những ca kiểm thử nào bị che khuất một phần bởi (a) T2? (b) X6? (c) X7?

- **511.** \[22\] Bài toán P4 trong Bảng 6 là một tập hợp kỳ lạ gồm các mệnh đề dẫn đến hành vi cực đoan của Thuật toán C trong các Hình 97 và 98; và nó làm cho Thuật toán L bị “quá thời gian” (time out) trong Hình 96.

  - **a)** Thuật toán tiền xử lý của văn bản chính cần khoảng $1.5$ megamem để chuyển đổi $2509$ mệnh đề theo $400$ biến đó thành chỉ còn $2414$ mệnh đề theo $339$ biến. Hãy chỉ ra bằng thực nghiệm rằng Thuật toán L giải quyết nhanh gọn $2414$ mệnh đề thu được đó.
  - **b)** Thuật toán C hiệu quả đến mức nào trên các mệnh đề đã tiền xử lý đó?
  - **c)** Hành vi của WalkSAT trên P4, khi có và không có tiền xử lý, là như thế nào?

- **512.** \[29\] Tìm các tham số cho Thuật toán C sao cho nó tìm ra một mẫu sai lệch Erdős $x_1 x_2 \dots x_n$ một cách nhanh chóng khi $n = 500$. (Đây là bài toán E0 trong Bảng 6.) Sau đó so sánh thời gian chạy của chín lần chạy ngẫu nhiên với các tham số của bạn so với chín lần chạy ngẫu nhiên với (194), khi $n = 400$, $500$, $600$, $\dots$, $1100$, $1160$, và $1161$.

- **513.** \[24\] Tìm các tham số cho Thuật toán L để tinh chỉnh nó cho $\mathit{rand}(3, m, n, \mathit{seed})$.

- **514.** \[24\] Các thời gian chạy được trích dẫn trong văn bản chính đối với Thuật toán W, cho các bài toán trong Bảng 6, được dựa trên trung vị của chín lần chạy sử dụng các tham số $p = .4$ và $N = 50n$, khởi động lại từ đầu nếu cần cho đến khi tìm thấy một nghiệm. Các tham số đó hoạt động tốt trong hầu hết các trường hợp, trừ khi Thuật toán W không phù hợp với tác vụ đó. Nhưng bài toán C9 đã được giải nhanh hơn với $p = .6$ và $N = 2500n$ ($943\,\text{M}\mu$ so với $9.1\,\text{G}\mu$).

  Hãy tìm các giá trị của $p$ và $N/n$ mang lại hiệu năng gần tối ưu cho bài toán C9.

<!-- [Vol. 4B | Book Page 367 | PDF Page 387] -->
<a id="page-367"></a>

- **► 515.** \[23\] (*Sudoku khó.*) Hãy chỉ định các mệnh đề SAT mà với chúng một người thiết kế các câu đố sudoku có thể đáp ứng các đặc tả sau đây: (i) Nếu ô $(i, j)$ của câu đố để trống, thì ô $(10 - i, 10 - j)$ cũng để trống, với $1 \le i, j \le 9$. (ii) Mỗi hàng, mỗi cột, và mỗi hộp đều chứa ít nhất một ô trống. (Ở đây “hộp” có nghĩa là một trong chín mảng con $3 \times 3$ đặc biệt của sudoku.) (iii) Không có hộp nào chứa một hàng toàn ô trống hoặc một cột toàn ô trống. (iv) Có ít nhất hai cách để điền vào mỗi ô trống, mà không xung đột với các ô không trống trong cùng hàng, cột, hoặc hộp. (v) Nếu một hàng, cột, hoặc hộp chưa chứa $k$, thì có ít nhất hai vị trí để đặt $k$ vào hàng, cột, hoặc hộp đó, mà không gây xung đột. (vi) Nếu lời giải có một mảng con $2 \times 2$ có dạng $\begin{smallmatrix} k & l \\ l & k \end{smallmatrix}$, thì bốn ô đó không được đồng thời để trống tất cả.

  (Điều kiện (i) là một đặc trưng của các câu đố sudoku “cổ điển”. Các điều kiện (iv) và (v) đảm bảo rằng bài toán phủ chính xác tương ứng không có các nước đi bắt buộc; xem Mục 7.2.2.1. Điều kiện (vi) loại trừ các trường hợp phổ biến có lời giải không duy nhất.)

- **516.** \[*M49*\] Chứng minh hoặc bác bỏ *giả thuyết thời gian mũ mạnh* (strong exponential time hypothesis): “Nếu $\tau < 2$, tồn tại một số nguyên $k$ sao cho không có thuật toán ngẫu nhiên hóa nào có thể giải mọi bài toán $k$SAT trong ít hơn $\tau^n$ bước, trong đó $n$ là số lượng biến.”

- **517.** \[25\] Cho các mệnh đề $C_1, \dots, C_m$, bài toán thỏa mãn được *một-trên-mỗi-mệnh-đề* (one-per-clause satisfiability) hỏi xem có tồn tại một phép gán Boole $x_1 \dots x_n$ sao cho mỗi mệnh đề được thỏa mãn bởi một literal *duy nhất* hay không. Nói cách khác, ta muốn giải hệ phương trình đồng thời $\Sigma C_j = 1$ với $1 \le j \le m$, trong đó $\Sigma C$ là tổng các literal của mệnh đề $C$.

  - **a)** Chứng minh rằng bài toán này là NP-đầy đủ, bằng cách quy dẫn 3SAT về nó.
  - **b)** Chứng minh rằng đến lượt mình, bài toán này có thể được quy dẫn về trường hợp đặc biệt của nó là “thỏa mãn được *một-trong-ba*” (one-in-three satisfiability), trong đó mọi mệnh đề đã cho đều bắt buộc phải là mệnh đề ba ngôi.

- **518.** \[*M32*\] Cho một bài toán 3SAT với $m$ mệnh đề và $n$ biến, ta sẽ xây dựng một ma trận $(6m + n) \times (6m + n)$ gồm các số nguyên $M$ sao cho *định thức dương* (permanent), $\operatorname{per} M$, bằng không khi và chỉ khi các mệnh đề là không thỏa mãn được. Ví dụ, bài toán giải được (7) tương ứng với ma trận $46 \times 46$ được chỉ ra ở đây; mỗi hộp tô bóng biểu thị một ma trận $6 \times 6$ cố định $A$ tương ứng với một mệnh đề.

  ![Bài tập 7.2.2.2–518: Ma trận 46x46 cho bài toán (7)](../../assets/vol4b/ex_7_2_2_2_518_matrix.png)

  Mỗi ma trận $A$ có ba “đầu vào” ở các cột $1$, $3$, $5$ và ba “đầu ra” ở các hàng $2$, $4$, $6$. $n$ hàng đầu tiên và $n$ cột cuối cùng tương ứng với các biến. Bên ngoài các ma trận $A$, tất cả các phần tử đều bằng $0$ hoặc $2$; và các số $2$ liên kết các biến với các mệnh đề, theo một sơ đồ rất giống với các cấu trúc dữ liệu trong một số thuật toán ở mục này: Gọi $I_{ij}$ và $O_{ij}$ là đầu vào và đầu ra thứ $j$ của mệnh đề $i$, với $1 \le i \le m$ và $1 \le j \le 3$. Khi đó, nếu literal $l$ xuất hiện trong $t \ge 0$ mệnh đề $i_1 < \cdots < i_t$, với tư cách là phần tử $j_1, \dots, j_t$, ta đặt ‘$2$’ vào cột $I_{i_{k+1} j_{k+1}}$ của hàng $O_{i_k j_k}$ với $0 \le k \le t$ ($O_{i_0 j}$ là hàng $|l|$, $I_{i_{t+1} j}$ là cột $6m + |l|$).

  - **a)** Tìm một ma trận $6 \times 6$ $A = (a_{ij})$, có các phần tử bằng $0$, $1$, hoặc $-1$, sao cho
    $$\operatorname{per}\begin{pmatrix}
    a_{11} & a_{12} & a_{13} & a_{14} & a_{15} & a_{16} \\
    a_{21} + 2p & a_{22} & a_{23} + 2q & a_{24} & a_{25} + 2r & a_{26} \\
    a_{31} & a_{32} & a_{33} & a_{34} & a_{35} & a_{36} \\
    a_{41} + 2u & a_{42} & a_{43} + 2v & a_{44} & a_{45} + 2w & a_{46} \\
    a_{51} & a_{52} & a_{53} & a_{54} & a_{55} & a_{56} \\
    a_{61} + 2x & a_{62} & a_{63} + 2y & a_{64} & a_{65} + 2z & a_{66}
    \end{pmatrix} = 16\left(\operatorname{per}\begin{pmatrix} p + 1 & q & r \\ u & v + 1 & w \\ x & y & z + 1 \end{pmatrix} - 1\right).$$
    *Gợi ý:* Có một nghiệm với rất nhiều tính đối xứng.
  - **b)** Trong những hàng và cột nào của $M$ thì ‘$2$’ xuất hiện hai lần? một lần? không xuất hiện lần nào?
  - **c)** Kết luận rằng $\operatorname{per} M = 2^{4m+n} s$, khi bài toán 3SAT có đúng $s$ nghiệm.

<!-- [Vol. 4B | Book Page 368 | PDF Page 388] -->
<a id="page-368"></a>

- **519.** \[20\] Bảng 7 cho thấy các kết quả bất phân thắng bại trong một cuộc đua phân tích nhân tử giữa $\mathit{factor\_fifo}$ và $\mathit{factor\_lifo}$. Hiệu năng tương ứng của $\mathit{factor\_rand}(m, n, z, 314159)$ là như thế nào?

- **► 520.** \[24\] Mọi thực thể của SAT đều tương ứng một cách tự nhiên với một bài toán *khả thi quy hoạch nguyên* (integer programming feasibility): Tìm, nếu có thể, các số nguyên $x_1, \dots, x_n$ thỏa mãn các bất đẳng thức tuyến tính $0 \le x_j \le 1$ với $1 \le j \le n$ và
  $$l_1 + l_2 + \cdots + l_k \ge 1 \qquad \text{với mỗi mệnh đề } C = (l_1 \vee l_2 \vee \cdots \vee l_k).$$
  Ví dụ, bất đẳng thức tương ứng với mệnh đề $(x_1 \vee \bar{x}_3 \vee \bar{x}_4 \vee x_7)$ là $x_1 + (1 - x_3) + (1 - x_4) + x_7 \ge 1$; tức là $x_1 - x_3 - x_4 + x_7 \ge -1$.

  Các “bộ giải IP” (IP solvers) tinh vi đã được phát triển bởi nhiều nhà nghiên cứu để giải các hệ bất đẳng thức tuyến tính nguyên tổng quát, dựa trên các kỹ thuật “mặt phẳng cắt” (cutting planes) trong hình học nhiều chiều. Do đó ta có thể giải bất kỳ bài toán thỏa mãn được nào bằng cách sử dụng phần mềm đa năng như vậy, như một phương án thay thế cho việc thử dùng một bộ giải SAT.

  Hãy nghiên cứu hiệu năng của các bộ giải IP tốt nhất hiện có, đối với $100$ tập mệnh đề trong Bảng 6, và so sánh nó với hiệu năng của Thuật toán C trong Bảng 7.

- **521.** \[30\] Thử nghiệm với ý tưởng sau đây, vốn đơn giản hơn nhiều so với phương pháp thanh lọc mệnh đề được mô tả trong văn bản chính: “Quên một mệnh đề đã học có độ dài $k$ với xác suất $p_k$,” trong đó $p_1 \ge p_2 \ge p_3 \ge \cdots$ là một dãy xác suất có thể tinh chỉnh được.

- **► 522.** \[26\] (*Các bóng không có vòng — Loopless shadows.*) Một đường đi chu trình bên trong hình lập phương $P_3 \mathbin{\square} P_3 \mathbin{\square} P_3$ được chỉ ra ở đây, cùng với ba “cái bóng” xuất hiện khi nó được chiếu lên từng mặt phẳng tọa độ. Lưu ý rằng cái bóng ở dưới đáy chứa một vòng (chu trình), nhưng hai cái bóng còn lại thì không. Hình lập phương này có chứa một chu trình mà cả ba cái bóng của nó đều hoàn toàn *không có* vòng hay không? Hãy sử dụng công nghệ SAT để tìm hiểu.

  ![Bài tập 7.2.2.2–522: Đường đi chu trình bên trong hình lập phương P_3 \square P_3 \square P_3 với ba cái bóng](../../assets/vol4b/ex_7_2_2_2_522_cube.png)

- **523.** \[30\] Chứng minh rằng, với mọi $m$ hoặc $n$, không có chu trình nào của đồ thị $P_m \mathbin{\square} P_n \mathbin{\square} P_2$ có các bóng không có vòng.

- **► 524.** \[22\] Tìm tất cả *các đường đi Hamilton* của hình lập phương $P_3 \mathbin{\square} P_3 \mathbin{\square} P_3$ có các bóng không có vòng.

- **► 525.** \[40\] Hãy tìm bài toán 3SAT khó nhất mà bạn có thể tìm được với tối đa $100$ biến.

- **526.** \[*M25*\] (David S. Johnson, 1974.) Nếu $F$ có $m$ mệnh đề, tất cả đều có kích thước $\ge k$, hãy chứng minh rằng có một phép gán nào đó để lại tối đa $m / 2^k$ mệnh đề không được thỏa mãn.

<!-- [Vol. 4B | Book Page 369 | PDF Page 389] -->
<a id="page-369"></a>

> *Behold once more with serious labor here*
> *Haue I refurnisht out this little frame,*
> *Repaird some parts, defectiue here and there,*
> *And passages new added to the same.*
>
> (*Hãy nhìn xem một lần nữa bằng lao động nghiêm túc tại nơi đây*
> *Tôi đã tân trang lại bộ khung nhỏ bé này,*
> *Sửa chữa vài phần khiếm khuyết đó đây,*
> *Và thêm vào đó những đoạn văn mới.*)
>
> — SAMUEL DANIEL, *Certaine small Workes Heretofore Divulged* (1607)
