<!-- [Vol. 4B | Book Page 317 | PDF Page 337] -->
<a id="page-317"></a>

các biến, độ gần gũi với các mệnh đề Horn, v.v. Các mẫu có thể nhanh chóng được lấy để ước lượng xem có bao nhiêu phép lan truyền đơn vị xảy ra ở các mức $1$, $4$, $16$, $64$, $256$, và cần bao nhiêu quyết định trước khi chạm tới một xung đột. Dựa trên những con số này, cùng với kinh nghiệm về hiệu năng của các bộ giải khác trên các bộ đo điểm chuẩn (benchmarks) của năm trước, `SATzilla` đã được huấn luyện để chọn ra thuật toán có vẻ nhiều khả năng thành công nhất. Cách tiếp cận "danh mục đầu tư" (portfolio) này, vốn tự tinh chỉnh rất tốt theo đặc điểm của các tập mệnh đề hết sức khác biệt nhau, đã tiếp tục thống trị các cuộc thi quốc tế kể từ đó. Tất nhiên các bộ giải danh mục đầu tư dựa vào sự tồn tại của các bộ giải "thực sự", được phát minh độc lập và không có lỗi, tỏa sáng đối với các lớp bài toán cụ thể. Và tất nhiên người chiến thắng trong các cuộc thi có thể không phải là hệ thống thực tế tốt nhất để sử dụng trong thực tiễn. [Xem L. Xu, F. Hutter, H. H. Hoos, và K. Leyton-Brown, *J. Artificial Intelligence Research* **32** (2008), 565–606; *LNCS* **7317** (2012), 228–241; *CACM* **57**, 5 (tháng 5 năm 2014), 98–107.]

Các ghi chú lịch sử về chi tiết của các thuật toán, cũng như về các kỹ thuật liên quan quan trọng chẳng hạn như tiền xử lý và mã hóa, đã được thảo luận ở trên khi các thuật toán và kỹ thuật đó được mô tả.

Một chủ đề lặp đi lặp lại dường như là hành vi của các bộ giải SAT ẩn chứa đầy những bất ngờ: Một số cải tiến quan trọng nhất đã được đưa vào vì những lý do mà hóa ra lại là sai lầm, và sự thấu hiểu về mặt lý thuyết vẫn còn lâu mới thỏa đáng.

[Đột phá tiếp theo trong tương lai có thể đến từ "học biến" (variable learning), như được gợi ý bởi ý tưởng hợp giải mở rộng (extended resolution) của Tseytin: Giống hệt như việc học mệnh đề làm tăng số lượng mệnh đề, $m$, chúng ta có thể tìm ra những cách tốt để làm tăng số lượng biến, $n$. Chủ đề này dường như vẫn còn lâu mới được khám phá hết.]

## BÀI TẬP

**1.** [*10*] Các tập mệnh đề ngắn nhất (a) thỏa mãn được (b) không thỏa mãn được là gì?

**2.** [*20*] Những du khách đến hành tinh Pincus xa xôi đã báo cáo rằng tất cả những người bản địa khỏe mạnh đều thích khiêu vũ, trừ phi họ lười biếng. Những người không khiêu vũ mà lười biếng thì hạnh phúc, và những người khiêu vũ khỏe mạnh cũng vậy. Những người không khiêu vũ mà hạnh phúc thì khỏe mạnh; nhưng những người bản địa vừa lười biếng vừa khỏe mạnh thì không hạnh phúc. Mặc dù những người không hạnh phúc, không khỏe mạnh thì luôn lười biếng, nhưng những người khiêu vũ lười biếng lại khỏe mạnh. Chúng ta có thể kết luận gì về người Pincus, dựa trên những báo cáo này?

**3.** [*M21*] Có chính xác bao nhiêu mệnh đề trong $\textit{waerden}(j, k; n)$?

**4.** [*22*] Chứng minh rằng $32$ ràng buộc của $\textit{waerden}(3, 3; 9)$ trong $(9)$ vẫn không thỏa mãn được ngay cả khi loại bỏ tới bốn ràng buộc trong số chúng.

**5.** [*M46*] Liệu $W(3, k) = \Theta(k^2)$?

**► 6.** [*HM37*] Sử dụng Bổ đề Cục bộ (Local Lemma) để chứng minh rằng $W(3, k) = \Omega\bigl(k^2 / (\log k)^3\bigr)$.

**7.** [*21*] Ta có thể làm thỏa mãn các mệnh đề $\{(x_i \vee x_{i+2^d} \vee x_{i+2^{d+1}}) \mid 1 \le i \le n - 2^{d+1},\, d \ge 0\} \cup \{(\bar{x}_i \vee \bar{x}_{i+2^d} \vee \bar{x}_{i+2^{d+1}}) \mid 1 \le i \le n - 2^{d+1},\, d \ge 0\}$ hay không?

**► 8.** [*20*] Định nghĩa các mệnh đề $\textit{waerden}(k_0, k_1, \ldots, k_{b-1}; n)$ thỏa mãn được khi và chỉ khi $n < W(k_0, k_1, \ldots, k_{b-1})$.

**9.** [*24*] Xác định giá trị của $W(2, 2, k)$ với mọi $k \ge 0$. *Gợi ý:* Xét $k \bmod 6$.

**► 10.** [*21*] Chứng minh rằng mọi bài toán tính thỏa mãn được với $m$ mệnh đề và $n$ biến đều có thể được biến đổi thành một bài toán đơn điệu tương đương với $m + n$ mệnh đề và $2n$ biến,

<!-- [Vol. 4B | Book Page 318 | PDF Page 338] -->
<a id="page-318"></a>

trong đó $m$ mệnh đề đầu tiên chỉ có các literal âm, và $n$ mệnh đề cuối cùng là các mệnh đề hai ngôi với hai literal dương.

**11.** [*27*] (M. Tsimelzon, 1994.) Chứng minh rằng một bài toán 3SAT tổng quát với các mệnh đề $\{C_1, \ldots, C_m\}$ và các biến $\{1, \ldots, n\}$ có thể được quy dẫn về một bài toán ghép cặp 3 chiều (3D matching) có kích thước $10m$ liên quan đến các bộ ba được thiết kế khéo léo sau đây:

Mỗi mệnh đề $C_j$ tương ứng với $3 \times 10$ đỉnh, cụ thể là $lj$, $\bar{l}j$, $|l|j'$, và $|l|j''$ với mỗi $l \in C_j$, cùng với $wj$, $xj$, $yj$, và $zj$, và cả $j'k$ cùng $j''k$ với $1 \le k \le 7$. Nếu $i$ hoặc $\bar{i}$ xuất hiện trong $t$ mệnh đề $C_{j_1}$, $\ldots$, $C_{j_t}$, sẽ có $t$ bộ ba "đúng" $\{ij_k, ij_k', ij_k''\}$ và $t$ bộ ba "sai" $\{\bar{i}j_k, ij_k', ij_{1+(k \bmod t)}''\}$, với $1 \le k \le t$. Mỗi mệnh đề $C_j = (l_1 \vee l_2 \vee l_3)$ cũng sinh ra ba bộ ba "thỏa mãn được" $\{\bar{l}_1 j, j'1, j''1\}$, $\{\bar{l}_2 j, j'1, j''2\}$, $\{\bar{l}_3 j, j'1, j''3\}$; sáu bộ ba "lấp đầy" (filler) $\{l_1 j, j'2, j''1\}$, $\{\bar{l}_1 j, j'3, j''1\}$, $\{l_2 j, j'4, j''2\}$, $\{\bar{l}_2 j, j'5, j''2\}$, $\{l_3 j, j'6, j''3\}$, $\{\bar{l}_3 j, j'7, j''3\}$; và mười hai bộ ba "cơ cấu" (gadget) $\{wj, j'2, j''4\}$, $\{wj, j'4, j''4\}$, $\{wj, j'6, j''4\}$, $\{xj, j'2, j''5\}$, $\{xj, j'5, j''5\}$, $\{xj, j'7, j''5\}$, $\{yj, j'3, j''6\}$, $\{yj, j'4, j''6\}$, $\{yj, j'7, j''6\}$, $\{zj, j'3, j''7\}$, $\{zj, j'5, j''7\}$, $\{zj, j'6, j''7\}$. Do đó có tổng cộng $27m$ bộ ba.

Ví dụ, bài toán tính thỏa mãn được của Rivest $(6)$ dẫn đến một bài toán ghép cặp 3 chiều với $216$ bộ ba trên $240$ đỉnh; các bộ ba có liên quan đến các đỉnh $18$ và $\bar{1}8$ là $\{18, 18', 18''\}$, $\{\bar{1}8, 18', 11''\}$, $\{\bar{1}8, 8'1, 8''2\}$, $\{18, 8'4, 8''2\}$, $\{\bar{1}8, 8'5, 8''2\}$.

**12.** [*21*] (M. J. H. Heule.) Đơn giản hóa $(13)$ bằng cách khai thác đồng nhất thức
$$
S_{\le 1}(y_1, \ldots, y_p) = \exists t\,\bigl(S_{\le 1}(y_1, \ldots, y_j, t) \wedge S_{\le 1}(\bar{t}, y_{j+1}, \ldots, y_p)\bigr).
$$

**13.** [*24*] Bài tập 7.2.2.1–15 định nghĩa một bài toán phủ chính xác tương ứng với các cặp Langford cấp $n$.
- a) Các ràng buộc tương tự như $(12)$ khi $n = 4$ là gì?
- b) Chứng minh rằng có một cách đơn giản để tránh các mệnh đề hai ngôi trùng lặp chẳng hạn như các mệnh đề trong $(14)$, bất cứ khi nào một bài toán phủ chính xác được chuyển đổi thành các mệnh đề bằng cách sử dụng $(13)$.
- c) Mô tả các mệnh đề tương ứng $\textit{langford}(4)$ và $\textit{langford}'(4)$.

**14.** [*22*] Giải thích tại sao các mệnh đề $(17)$ có thể giúp một bộ giải SAT tô màu một đồ thị.

**15.** [*24*] Bằng cách so sánh đồ thị McGregor cấp $10$ trong Hình 76 với đồ thị McGregor cấp $3$ được chỉ ra ở đây, hãy đưa ra một định nghĩa chính xác cho các đỉnh và các cạnh của đồ thị McGregor có cấp là một số cho trước $n \ge 3$. Có chính xác bao nhiêu đỉnh và cạnh hiện diện trong đồ thị này, tính theo hàm của $n$?

![Đồ thị McGregor cấp 3](../../assets/vol4b/ex_07_2_2_2_ex15_mcgregor3.png)

**16.** [*21*] Các đồ thị McGregor có các clique kích thước $4$ hay không?

**17.** [*26*] Gọi $f(n)$ và $g(n)$ là các giá trị nhỏ nhất và lớn nhất của $r$ sao cho đồ thị McGregor cấp $n$ có thể được tô bằng $4$ màu, và sao cho có một màu nào đó xuất hiện đúng $r$ lần. Hãy sử dụng một bộ giải SAT để tìm càng nhiều giá trị của $f(n)$ và $g(n)$ càng tốt.

**► 18.** [*28*] Bằng cách khảo sát các cách tô màu tìm được trong bài tập 17, hãy xác định một cách tường minh để tô $4$ màu một đồ thị McGregor cấp $n$ *tùy ý*, sao cho một trong các màu được sử dụng nhiều nhất là $\frac{5}{6}n$ lần. *Gợi ý:* Cách dựng phụ thuộc vào giá trị của $n \bmod 6$.

**► 19.** [*29*] Tiếp tục bài tập 17, gọi $h(n)$ là số lượng miền lớn nhất có thể được gán đồng thời hai màu (mà không sử dụng các mệnh đề $(17)$). Hãy khảo sát $h(n)$.

**20.** [*40*] Bản đồ của McGregor (Hình 76) có thể được tô bằng bốn màu theo chính xác bao nhiêu cách?

**21.** [*22*] Sử dụng một bộ giải SAT để tìm một *hạt nhân* (kernel) có kích thước nhỏ nhất trong đồ thị của Hình 76.

**22.** [*20*] Tô màu đồ thị $\overline{C_5 \boxtimes C_5}$ với ít màu nhất. (Hai đỉnh của đồ thị này có thể nhận cùng một màu khi và chỉ khi chúng cách nhau một nước đi của quân vua trên một mặt xuyến $5 \times 5$.)

<!-- [Vol. 4B | Book Page 319 | PDF Page 339] -->
<a id="page-319"></a>

**23.** [*20*] So sánh các mệnh đề $(18)$ và $(19)$ với $(20)$ và $(21)$ trong trường hợp $n = 7$, $r = 4$.

**► 24.** [*M34*] Các mệnh đề thu được từ $(20)$ và $(21)$ trong bài tập trước có thể được đơn giản hóa, bởi vì ta có thể loại bỏ hai mệnh đề có chứa literal thuần túy $b_1^2$.
- a) Chứng minh rằng literal $b_1^2$ *luôn luôn* thuần túy trong $(20)$ và $(21)$, khi $r > n/2$.
- b) Chỉ ra rằng $b_1^2$ cũng có thể thuần túy trong một số trường hợp khi $r < n/2$.
- c) Các mệnh đề thu được từ $(20)$ và $(21)$ có *nhiều* literal thuần túy $b_j^k$ khi $r$ nhận giá trị lớn nhất của nó là $n - 1$. Hơn nữa, việc loại bỏ chúng lại làm cho các literal khác trở nên thuần túy. Sẽ còn lại bao nhiêu mệnh đề trong trường hợp này sau khi tất cả các literal thuần túy đã bị khử bỏ?
- d) Chứng minh rằng cây nhị phân hoàn chỉnh có $n \ge 2$ lá thu được từ các cây nhị phân hoàn chỉnh có $n'$ và $n'' = n - n'$ lá, trong đó hoặc $n'$ hoặc $n''$ là một lũy thừa của $2$.
- e) Gọi $a(n, r)$ và $c(n, r)$ lần lượt là số lượng các biến phụ $b_j^k$ và tổng số mệnh đề còn lại sau khi tất cả các literal phụ thuần túy đã được loại bỏ khỏi $(20)$ và $(21)$. Giá trị của $a(2^k, 2^{k-1})$ và $c(2^k, 2^{k-1})$ là bao nhiêu?
- f) Chứng minh rằng $a(n, r) = a(n, n'') = a(n, n')$ với $n'' \le r \le n'$, và giá trị chung này bằng $\max_{1 \le r < n} a(n, r)$. Ngoài ra $a(n, r) = a(n, n - r)$; và $c(n, r) \ge c(n, n - r)$ nếu $r \le n/2$.

**25.** [*21*] Chứng minh rằng $(18)$–$(19)$ và $(20)$–$(21)$ có hiệu quả ngang nhau khi $r = 2$.

**26.** [*22*] Chứng minh rằng các mệnh đề $(18)$ và $(19)$ của Sinz cưỡng bức ràng buộc lực lượng $x_1 + \cdots + x_n \le r$. *Gợi ý:* Chỉ ra rằng chúng kéo theo $s_j^k = 1$ bất cứ khi nào $x_1 + \cdots + x_{j+k-1} \ge k$.

**27.** [*20*] Tương tự, chứng minh tính đúng đắn của các công thức $(20)$ và $(21)$ của Bailleux và Boufkhad. *Gợi ý:* Chúng kéo theo $b_j^k = 1$ bất cứ khi nào các lá bên dưới nút $k$ chứa từ $j$ số $1$ trở lên.

**► 28.** [*20*] Những mệnh đề nào thu được từ $(18)$ và $(19)$ khi ta muốn đảm bảo rằng $x_1 + \cdots + x_n \ge 1$? (Trường hợp đặc biệt này chuyển đổi các mệnh đề tùy ý thành các mệnh đề 3SAT.)

**► 29.** [*20*] Thay vì một ràng buộc đơn lẻ $x_1 + \cdots + x_n \le r$, giả sử ta muốn áp đặt một dãy các ràng buộc $x_1 + \cdots + x_i \le r_i$ với $1 \le i \le n$. Liệu điều này có thể được thực hiện một cách đẹp đẽ với các mệnh đề bổ sung và các biến phụ hay không?

**► 30.** [*22*] Nếu các biến phụ $s_j^k$ được sử dụng như trong $(18)$ và $(19)$ để làm cho $x_1 + \cdots + x_n \le r$, trong khi $s_j^{\prime k}$ được sử dụng để làm cho $\bar{x}_1 + \cdots + \bar{x}_n \le n - r$, hãy chứng minh rằng ta có thể hợp nhất chúng bằng cách lấy $s_k^{\prime j} = \overline{s_j^k}$, với $1 \le j \le n - r$, $1 \le k \le r$. Liệu $(20)$ và $(21)$ có thể được hợp nhất một cách tương tự không?

**► 31.** [*28*] Gọi $F_t(r)$ là số $n$ nhỏ nhất sao cho tồn tại một vectơ bit $x_1 \ldots x_n$ với $x_1 + \cdots + x_n = r$ và không có $t$ số $1$ nào cách đều nhau. Ví dụ, $F_3(12) = 30$ vì nghiệm duy nhất $101100011010000000010110001101$. Hãy thảo luận cách tính hiệu quả $F_t(r)$ với sự trợ giúp của một bộ giải SAT.

**32.** [*15*] Một *phép tô màu theo danh sách* (list coloring) là một phép tô màu đồ thị trong đó màu của $v$ thuộc về một tập hợp cho trước $L(v)$, với mỗi đỉnh $v$. Hãy biểu diễn bài toán tô màu theo danh sách như một bài toán SAT.

**33.** [*21*] Một *phép tô màu kép* (double coloring) của một đồ thị là một phép gán hai màu phân biệt cho mỗi đỉnh sao cho các đỉnh láng giềng không có chung màu nào. Tương tự, một phép tô màu bộ $q$ ($q$-tuple coloring) gán $q$ màu phân biệt cho mỗi đỉnh. Hãy tìm các phép tô màu kép và tô màu bộ ba của các đồ thị chu trình $C_5$, $C_7$, $C_9$, $\ldots$, sử dụng ít màu nhất có thể.

**34.** [*HM26*] *Sắc số phân số* (fractional coloring number) $\chi^*(G)$ của một đồ thị $G$ được định nghĩa là tỷ số nhỏ nhất $p/q$ sao cho $G$ có một phép tô màu bộ $q$ sử dụng $p$ màu.
- a) Chứng minh rằng $\chi^*(G) \le \chi(G)$, và chỉ ra rằng dấu bằng xảy ra trong các đồ thị của McGregor.
- b) Gọi $S_1$, $\ldots$, $S_N$ là tất cả các tập con độc lập gồm các đỉnh của $G$. Chứng minh rằng
$$
\chi^*(G) = \min_{\lambda_1, \ldots, \lambda_N \ge 0} \bigl\{\lambda_1 + \cdots + \lambda_N \bigm| \textstyle\sum_{j=1}^N \lambda_j [v \in S_j] = 1 \text{ với mọi đỉnh } v\bigr\}.
$$
(Đây là một bài toán phủ chính xác phân số.)

<!-- [Vol. 4B | Book Page 320 | PDF Page 340] -->
<a id="page-320"></a>

- c) Sắc số phân số $\chi^*(C_n)$ của đồ thị chu trình $C_n$ là bao nhiêu?
- d) Xét thuật toán tham lam sau đây để tô màu $G$: Đặt $k \leftarrow 0$ và $G_0 \leftarrow G$; chừng nào $G_k$ còn khác rỗng, đặt $k \leftarrow k + 1$ và $G_k \leftarrow G_{k-1} \setminus C_k$, trong đó $C_k$ là một tập độc lập cực đại của $G_{k-1}$. Chứng minh rằng $k \le H_{\alpha(G)} \chi^*(G)$, trong đó $\alpha(G)$ là kích thước của tập độc lập lớn nhất của $G$; suy ra $\chi(G)/\chi^*(G) \le H_{\alpha(G)} = O(\log n)$. *Gợi ý:* Đặt $t_v = 1/|C_i|$ nếu $v \in C_i$, và chỉ ra rằng $\sum_{v \in S} t_v \le H_{|S|}$ bất cứ khi nào $S$ là một tập độc lập.

**35.** [*22*] Xác định $\chi^*(G)$ khi $G$ là (a) đồ thị của vùng Hoa Kỳ lục địa (xem 7.2.2.1–(113)); (b) đồ thị của bài tập 22.

**► 36.** [*22*] Một *phép tô màu vô tuyến* (radio coloring) của một đồ thị, còn được gọi là một phép gán nhãn $L(2, 1)$, là một phép gán các màu nguyên cho các đỉnh sao cho màu của $u$ và $v$ chênh nhau ít nhất là $2$ khi $u \text{---} v$, và ít nhất là $1$ khi $u$ và $v$ có một láng giềng chung. (Khái niệm này, được Fred Roberts giới thiệu vào năm 1988, xuất phát từ bài toán phân bổ kênh cho các máy phát vô tuyến, sao cho không có nhiễu từ các máy phát "gần" và không có nhiễu mạnh từ các máy phát "rất gần".) Hãy tìm một phép tô màu vô tuyến của đồ thị McGregor, Hình 76, chỉ sử dụng $16$ màu liên tiếp.

**37.** [*20*] Tìm một phép tô màu vô tuyến tối ưu của đồ thị Hoa Kỳ lục địa, 7.2.2.1–(113).

**38.** [*M25*] Cần bao nhiêu màu liên tiếp cho một phép tô màu vô tuyến của (a) lưới vuông $n \times n$ $P_n \mathbin{\square} P_n$? (b) các đỉnh $\{(x, y, z) \mid x, y, z \ge 0,\, x + y + z = n\}$, tạo thành một lưới tam giác có $n + 1$ đỉnh trên mỗi cạnh?

**39.** [*M46*] Tìm một phép tô màu vô tuyến tối ưu của khối lập phương $n$ chiều, với một giá trị nào đó của $n > 6$.

**40.** [*01*] Bài toán phân tích nhân tử $(22)$ có luôn không thỏa mãn được bất cứ khi nào $z$ là một số nguyên tố hay không?

**41.** [*M21*] Xác định số lượng phép toán Boole $\wedge$, $\vee$, $\oplus$ cần thiết để nhân các số $m$ bit với các số $n$ bit bằng lược đồ của Dadda, khi $2 \le m \le n$.

**42.** [*21*] Phép mã hóa Tseytin tương tự như $(24)$ cũng có thể được thiết kế cho các phép toán ba ngôi, mà không cần đưa thêm bất kỳ biến bổ sung nào ngoài các biến của hàm đang được mã hóa. Hãy minh họa nguyên lý này bằng cách mã hóa trực tiếp các phép toán cơ bản $x \leftarrow t \oplus u \oplus v$ và $y \leftarrow \langle tuv \rangle$ của một bộ cộng đầy đủ (full adder), thay vì hợp thành chúng từ $\oplus$, $\wedge$, và $\vee$.

**► 43.** [*21*] Với những số nguyên $n \ge 2$ nào thì tồn tại các số nhị phân đối xứng (palindromic) lẻ $x = (x_n \ldots x_1)_2 = (x_1 \ldots x_n)_2$ và $y = (y_n \ldots y_1)_2 = (y_1 \ldots y_n)_2$ sao cho tích của chúng $xy = (z_{2n} \ldots z_1)_2 = (z_1 \ldots z_{2n})_2$ cũng đối xứng?

**► 44.** [*30*] (*Số bit 1 cực đại.*) Tìm giá trị lớn nhất có thể của $\nu x + \nu y + \nu(xy)$, tức là tổng số lượng bit $1$ lớn nhất, trên tất cả các phép nhân của hai số nhị phân $32$ bit $x$ và $y$.

**45.** [*20*] Chỉ rõ các mệnh đề ràng buộc $(z_t \ldots z_1)_2$ phải là một số chính phương.

**46.** [*30*] Tìm số chính phương lớn nhất nhỏ hơn $2^{100}$ đồng thời là một số đối xứng nhị phân.

**► 47.** [*20*] Giả sử một mạch như Hình 77 có $m$ đầu ra và $n$ đầu vào, với $g$ cổng biến đổi hai tín hiệu thành một và $h$ cổng biến đổi một tín hiệu thành hai. Hãy tìm một hệ thức giữa $g$ và $h$, bằng cách biểu diễn tổng số dây dẫn theo hai cách.

**48.** [*20*] Mạch nhỏ được minh họa ở đây có ba đầu vào, ba cổng XOR, một cổng phân nhánh (fanout gate), tám dây dẫn, và một đầu ra. Những lỗi kẹt đơn (single-stuck-at faults) nào được phát hiện bởi mỗi một trong tám mẫu kiểm thử $pqr$?

![Mạch XOR nhỏ với các đầu vào p, q, r và đầu ra z](../../assets/vol4b/ex_07_2_2_2_ex48_circuit.png)

**49.** [*24*] Viết một chương trình xác định chính xác những lỗi nào trong số $100$ lỗi kẹt đơn của mạch trong Hình 77 được phát hiện bởi mỗi một trong $32$ mẫu đầu vào khả dĩ. Đồng thời tìm tất cả các tập hợp mẫu kiểm thử có kích thước nhỏ nhất sẽ phát hiện được mọi lỗi như vậy (trừ phi lỗi đó không thể phát hiện được).

<!-- [Vol. 4B | Book Page 321 | PDF Page 341] -->
<a id="page-321"></a>

**50.** [*24*] Minh họa phương pháp của Larrabee để biểu diễn các lỗi kẹt bằng cách mô tả các mệnh đề đặc trưng cho các mẫu kiểm thử đối với lỗi "$x_2^1$ bị kẹt ở $1$" trong Hình 77. (Đây là dây dẫn tách ra từ $x_2$ và đi vào $x_2^3$ cùng $x_2^4$, rồi tới $b_2$ và $b_3$; xem Bảng 1.)

**51.** [*40*] Nghiên cứu hành vi của các bộ giải SAT trên bài toán tìm một số lượng nhỏ các mẫu kiểm thử cho tất cả các lỗi kẹt đơn có thể phát hiện được của mạch $\textit{prod}(32, 32)$. Liệu một tập hợp đầy đủ các mẫu cho mạch lớn này có thể được khám phá "một cách tự động" (mà không dựa vào lý thuyết số) hay không?

**52.** [*15*] Những mệnh đề nào tương ứng với $(29)$ và $(30)$ khi trường hợp *thứ hai* ở bên trái của Bảng 2, $f(1, 0, 1, 0, \ldots, 1) = 1$, được tính đến?

**► 53.** [*M20*] Các con số trong Bảng 2 chắc chắn không phải là ngẫu nhiên. Bạn có thấy tại sao không?

**► 54.** [*23*] Mở rộng Bảng 2 bằng cách sử dụng quy tắc trong bài tập trước. Cần bao nhiêu hàng trước khi $f(x)$ không còn biểu diễn $M$ số hạng nào ở dạng DNF, khi $M = 3$, $4$, và $5$?

**55.** [*21*] Tìm một phương trình tương tự như $(27)$ nhất quán với Bảng 2 và có mọi biến đều được lấy bù. (Do đó hàm thu được là đơn điệu giảm.)

**► 56.** [*22*] Phương trình $(27)$ chỉ ra một hàm khớp với Bảng 2 mà chỉ phụ thuộc vào $8$ trong số $20$ biến. Hãy sử dụng một bộ giải SAT để chứng minh rằng ta thực sự có thể tìm được một hàm $f$ phù hợp chỉ phụ thuộc vào *năm* biến trong số các $x_j$.

**► 57.** [*29*] Kết hợp bài tập trước với các phương pháp của Mục 7.1.2, hãy chỉ ra một hàm $f$ cho Bảng 2 có thể được tính chỉ với sáu phép toán Boole(!).

**► 58.** [*20*] Thảo luận việc thêm các mệnh đề $\bar{p}_{i,j} \vee \bar{q}_{i,j}$ vào $(29)$, $(30)$, và $(31)$.

**59.** [*M20*] Tính xác suất chính xác để $\hat{f}(x)$ trong $(32)$ khác với $f(x)$ trong $(27)$.

**60.** [*24*] Thử nghiệm với bài toán học hàm $f(x)$ trong $(27)$ từ các tập huấn luyện có kích thước $32$ và $64$. Sử dụng một bộ giải SAT để tìm một hàm phỏng đoán, $\hat{f}(x)$; sau đó sử dụng các phương pháp BDD để xác định xác suất mà $\hat{f}(x)$ này khác với $f(x)$ đối với $x$ ngẫu nhiên.

**61.** [*20*] Giải thích cách kiểm tra khi nào một tập mệnh đề được sinh ra từ một tập huấn luyện thông qua $(29)$–$(31)$ chỉ thỏa mãn được bởi hàm $f(x)$ trong $(27)$.

**62.** [*23*] Thử học một hàm DNF nhỏ bí mật với các tập huấn luyện $N$ bit $x^{(0)}$, $x^{(1)}$, $x^{(2)}$, $\ldots$, trong đó $x^{(0)}$ là ngẫu nhiên nhưng mỗi bit của $x^{(k)} \oplus x^{(k-1)}$ với $k > 0$ bằng $1$ với xác suất $p$. (Do đó, nếu $p$ nhỏ, các điểm dữ liệu liên tiếp sẽ có xu hướng nằm gần nhau.) Liệu các tập như vậy trong thực tế có hóa ra hiệu quả hơn so với các tập thuần túy ngẫu nhiên phát sinh khi $p = 1/2$ hay không?

**► 63.** [*20*] Cho một mạng $n$ dây $\alpha = [i_1 : j_1][i_2 : j_2] \ldots [i_r : j_r]$, như được định nghĩa trong các bài tập của Mục 5.3.4, hãy giải thích cách sử dụng một bộ giải SAT để kiểm tra xem $\alpha$ có phải là một mạng sắp xếp hay không. *Gợi ý:* Sử dụng Định lý 5.3.4Z.

**64.** [*26*] Thời gian tối thiểu chính xác $\hat{T}(n)$ của một mạng sắp xếp cho $n$ phần tử là một bài toán mở nổi tiếng, và sự kiện $\hat{T}(9) = 7$ lần đầu tiên được thiết lập vào năm 1987 bằng cách chạy một chương trình được tối ưu hóa cao trong nhiều giờ trên siêu máy tính Cray 2.

Hãy chỉ ra rằng kết quả này giờ đây có thể được chứng minh bằng một bộ giải SAT trong chưa đầy một giây(!).

**► 65.** [*28*] Mô tả các cách mã hóa hàm chuyển trạng thái Life $(35)$ thành các mệnh đề.
- a) Chỉ sử dụng các biến $x_{ij}'$ và $x_{ij}$.
- b) Sử dụng các biến phụ như trong phép mã hóa Bailleux và Boufkhad $(20)$–$(21)$, chia sẻ các kết quả trung gian giữa các ô láng giềng như đã thảo luận trong phần nội dung chính.

**66.** [*24*] Sử dụng một bộ giải SAT để tìm các phiên bản ngắn tương ứng với Hình 78 trong đó (a) $X_1 = \text{\textbf{\textsf{LIFE}}}$; (b) $X_2 = \text{\textbf{\textsf{LIFE}}}$. Trong mỗi trường hợp $X_0$ phải có số lượng ô sống nhỏ nhất có thể.

<!-- [Vol. 4B | Book Page 322 | PDF Page 342] -->
<a id="page-322"></a>

**67.** [*24*] Tìm một đường đi linh động trên bàn cờ vua $X_0 \to X_1 \to \cdots \to X_{21}$ với không quá năm ô sống trong mỗi $X_t$. (Tàu lượn trong $(37)$ rời khỏi bàn cờ sau $X_{20}$.) Còn $X_{22}$ thì sao?

**68.** [*39*] Tìm một đường đi linh động có độ dài cực đại trong đó luôn có từ $6$ đến $10$ ô sống.

**69.** [*23*] Tìm tất cả (a) các tĩnh vật (still lifes) và (b) các bộ dao động (oscillators) có chu kỳ $> 1$ sống trong một bàn cờ $4 \times 4$.

**70.** [*21*] Các ô sống của một bộ dao động được chia thành một *rô-to* (rotor — những ô thay đổi) và một *sta-to* (stator — những ô giữ nguyên trạng thái sống).
- a) Chứng minh rằng rô-to không thể chỉ là một ô đơn lẻ.
- b) Tìm ví dụ nhỏ nhất về một bộ dao động có rô-to là $\square\square \leftrightarrow \blacksquare\blacksquare$.
- c) Tương tự, tìm các bộ dao động nhỏ nhất có chu kỳ $3$ mà rô-to của chúng có các dạng sau đây: ![Ba dạng rô-to chu kỳ 3](../../assets/vol4b/ex_07_2_2_2_ex70c_rotors.png)

**► 71.** [*22*] Khi tìm kiếm các dãy chuyển trạng thái Life trên một lưới vuông, một nghiệm bất đối xứng sẽ xuất hiện dưới tám dạng khác nhau, bởi vì lưới có tám phép đối xứng khác nhau. Hơn nữa, một nghiệm tuần hoàn bất đối xứng sẽ xuất hiện dưới $8r$ dạng khác nhau, nếu $r$ là độ dài của chu kỳ.

Hãy giải thích cách thêm các mệnh đề bổ sung sao cho các nghiệm tương đương về bản chất sẽ chỉ xuất hiện một lần: Chỉ có các "dạng chính tắc" mới thỏa mãn các điều kiện.

**72.** [*28*] Các bộ dao động chu kỳ $3$ đặc biệt hấp dẫn, bởi vì trò chơi Life có vẻ mang bản chất nhị phân cố hữu.
- a) Các bộ dao động như vậy nhỏ nhất (xét theo hộp bao) là gì?
- b) Tìm các bộ dao động chu kỳ $3$ có kích thước $9 \times n$ và $10 \times n$, với $n$ lẻ, có "đối xứng bậc bốn" (fourfold symmetry): Các mẫu không thay đổi sau phép phản xạ trái-phải và/hoặc trên-dưới. (Các mẫu như vậy không chỉ đẹp mắt, mà còn dễ tìm hơn rất nhiều, bởi vì ta chỉ cần xét số lượng biến bằng khoảng một phần tư.)
- c) Những bộ dao động chu kỳ $3$ nào có đối xứng bậc bốn chứa nhiều ô sống nhất có thể, trên các lưới có kích thước $15 \times 15$, $15 \times 16$, và $16 \times 16$?
- d) Bộ dao động chu kỳ $3$ được minh họa ở đây có một kiểu đối xứng bốn chiều khác, bởi vì nó không đổi sau phép quay $90^\circ$. (Nó được khám phá vào năm 1972 bởi Robert Wainwright, người đã gọi nó là "vũ điệu loài rắn" (snake dance) bởi vì sta-to của nó có bốn con rắn.) Những bộ dao động chu kỳ $3$ nào có đối xứng $90^\circ$ chứa nhiều ô sống nhất có thể, trên các lưới có kích thước $15 \times 15$ và $16 \times 16$?

![Bộ dao động chu kỳ 3 "vũ điệu loài rắn" của Robert Wainwright](../../assets/vol4b/ex_07_2_2_2_ex72d_snakedance.png)

**► 73.** [*21*] (*Các flipflop linh động.*) Một bộ dao động chu kỳ $2$ được gọi là một *flipflop*, và các mẫu Life của các flipflop linh động (mobile flipflops) đặc biệt cuốn hút: Mỗi ô hoặc là trống (chết tại mọi thời điểm $t$) hoặc thuộc loại A (sống khi $t$ chẵn) hoặc thuộc loại B (sống khi $t$ lẻ). Mọi ô khác trống (i) có đúng ba láng giềng thuộc loại kia, và (ii) không có đúng hai hoặc ba láng giềng thuộc cùng loại.
- a) Các ô trống của một flipflop linh động cũng thỏa mãn một điều kiện đặc biệt. Đó là gì?
- b) Tìm một flipflop linh động trên một lưới $8 \times 8$, có hàng trên cùng là ![Hàng trên cùng BA / ABAB](../../assets/vol4b/ex_07_2_2_2_ex73b_toprow.png).
- c) Tìm các mẫu là các flipflop linh động trên các mặt xuyến $m \times n$ với nhiều giá trị $m$ và $n$ khác nhau. (Do đó, nếu được nhân bản vô hạn, mỗi mẫu sẽ lát kín mặt phẳng bằng một flipflop linh động vô hạn.) *Gợi ý:* Một nghiệm không có bất kỳ ô trống nào; một nghiệm khác có các ô trống giống như bàn cờ vua.

**74.** [*M28*] Tiếp tục bài tập trước, hãy chứng minh rằng không có ô khác trống nào của một flipflop linh động hữu hạn có nhiều hơn một láng giềng thuộc cùng loại với nó. (Sự kiện này làm tăng tốc đáng kể việc tìm kiếm các flipflop linh động hữu hạn.) Hai ô loại A có thể kề nhau theo đường chéo được không?

**75.** [*M22*] (Stephen Silver, 2000.) Chứng minh rằng một bộ dao động linh động, hữu hạn có chu kỳ $p \ge 3$ phải có một ô nào đó sống nhiều hơn một lần trong suốt chu kỳ.

<!-- [Vol. 4B | Book Page 323 | PDF Page 343] -->
<a id="page-323"></a>

**76.** [*41*] Dựng một bộ dao động Life linh động có chu kỳ $3$.

**77.** [*20*] "Bước $X_{-1}$," đứng trước $X_0$ trong $(38)$, có cấu hình tàu lượn ![Cấu hình tàu lượn 1](../../assets/vol4b/ex_07_2_2_2_ex77_glider1.png) thay vì ![Cấu hình tàu lượn 2](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png). Những điều kiện nào trên tĩnh vật $X_5$ sẽ đảm bảo rằng trạng thái $X_0$ thực sự đạt tới được? (Ta không muốn quá trình tiêu hóa bắt đầu quá sớm.)

**78.** [*21*] Tìm một nghiệm cho bài toán kẻ ăn bốn bước (four-step eater) trong $(38)$ hoạt động trên một lưới $7 \times n$, với $n$ nào đó, thay vì $8 \times 8$.

**79.** [*23*] Điều gì sẽ xảy ra nếu tàu lượn gặp kẻ ăn của $(39)$ ở pha ngược lại của nó (cụ thể là ![Tàu lượn ở pha ngược lại](../../assets/vol4b/ex_07_2_2_2_ex79_glider3.png) thay vì ![Tàu lượn ở pha ban đầu](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png))?

**80.** [*21*] Để khắc phục vấn đề trong bài tập trước, hãy tìm một kẻ ăn đối xứng khi phản xạ qua một đường chéo, sao cho nó ăn cả ![Tàu lượn ở pha ngược lại](../../assets/vol4b/ex_07_2_2_2_ex79_glider3.png) lẫn ![Tàu lượn ở pha ban đầu](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png). (Bạn sẽ phải xét kích thước lớn hơn $8 \times 8$, và bạn sẽ phải chờ lâu hơn cho quá trình tiêu hóa.)

**81.** [*21*] Conway đã khám phá ra một "tàu vũ trụ" (spaceship) đáng chú ý, trong đó $X_4$ là $X_0$ dịch lên trên $2$ ô:

![Tàu vũ trụ của Conway X0 -> ... -> X4](../../assets/vol4b/ex_07_2_2_2_ex81_spaceship.png)

Liệu có một tĩnh vật đối xứng trái-phải nào sẽ ăn những tàu vũ trụ như vậy không?

**► 82.** [*22*] (*Tốc độ ánh sáng.*) Hãy tưởng tượng trò chơi Life trên một mặt phẳng vô hạn, với tất cả các ô đều chết tại thời điểm $0$ ngoại trừ ở góc phần tư phía dưới bên trái. Chính xác hơn, giả sử $X_t = (x_{tij})$ được định nghĩa với mọi $t \ge 0$ và mọi số nguyên $-\infty < i, j < +\infty$, và $x_{0ij} = 0$ bất cứ khi nào $i > 0$ hoặc $j > 0$.
- a) Chứng minh rằng $x_{tij} = 0$ bất cứ khi nào $0 \le t < \max(i, j)$.
- b) Hơn nữa $x_{tij} = 0$ khi $0 \le -i \le j$ và $0 \le t < i + 2j$.
- c) Và $x_{tij} = 0$ với $0 \le t < 2i + 2j$, nếu $i \ge 0$ và $j \ge 0$. *Gợi ý:* Nếu $x_{tij} = 0$ bất cứ khi nào $i \ge -j$, hãy chứng minh rằng $x_{tij} = 0$ bất cứ khi nào $i > -j$.

**83.** [*21*] Theo bài tập trước, thời điểm sớm nhất có thể mà ô $(i, j)$ có thể trở nên sống, nếu toàn bộ sự sống ban đầu bị giới hạn trong góc phần tư phía dưới bên trái của mặt phẳng, ít nhất là
$$
f(i, j) = i[i \ge 0] + j[j \ge 0] + (i + j)[i + j \ge 0].
$$
Ví dụ, khi $|i| \le 5$ và $|j| \le 5$ các giá trị của $f(i, j)$ được chỉ ra ở bên phải.
$$
\begin{array}{r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
5 & 6 & 7 & 8 & 9 & 10 & 12 & 14 & 16 & 18 & 20 \\
4 & 4 & 5 & 6 & 7 & 8 & 10 & 12 & 14 & 16 & 18 \\
3 & 3 & 3 & 4 & 5 & 6 & 8 & 10 & 12 & 14 & 16 \\
2 & 2 & 2 & 2 & 3 & 4 & 6 & 8 & 10 & 12 & 14 \\
1 & 1 & 1 & 1 & 1 & 2 & 4 & 6 & 8 & 10 & 12 \\
0 & 0 & 0 & 0 & 0 & 0 & 2 & 4 & 6 & 8 & 10 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 3 & 5 & 7 & 9 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 4 & 6 & 8 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 5 & 7 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 4 & 6 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 4 & 5
\end{array}
$$

Gọi $f^*(i, j)$ là thời điểm tối thiểu thực tế mà tại đó ô $(i, j)$ có thể sống, đối với một trạng thái ban đầu nào đó như vậy. Hãy thiết kế một tập mệnh đề mà qua đó một bộ giải SAT có thể kiểm tra xem $f^*(i_0, j_0) = f(i_0, j_0)$ hay không, khi biết $i_0$ và $j_0$. (Các mệnh đề như vậy tạo nên những bài kiểm tra điểm chuẩn rất thú vị.)

**84.** [*33*] Chứng minh rằng $f^*(i, j) = f(i, j)$ trong các trường hợp sau đây khi $j > 0$: (a) $i = j$, $i = j + 1$, và $i = j - 1$. (b) $i = 0$ và $i = -1$. (c) $i = 1 - j$. (d) $i = j - 2$. (e) $i = -2$.

**► 85.** [*39*] Một *Vườn Địa Đàng* (Garden of Eden) là một trạng thái của Life không có trạng thái tiền nhiệm.
- a) Nếu mẫu gồm $92$ ô được minh họa ở đây xuất hiện ở bất kỳ đâu bên trong một ảnh bit $X$, hãy kiểm chứng rằng $X$ là một Vườn Địa Đàng. (Các ô màu xám có thể hoặc chết hoặc sống.)
- b) Mẫu "mồ côi" (orphan) này, được tìm thấy với sự trợ giúp của một bộ giải SAT, là mẫu nhỏ nhất hiện được biết. Bạn có thể hình dung nó đã được khám phá như thế nào không?

![Mẫu mồ côi Vườn Địa Đàng nhỏ nhất được biết](../../assets/vol4b/ex_07_2_2_2_ex85_garden.png)

**86.** [*M23*] Trung bình một ảnh bit $10 \times 10$ ngẫu nhiên có bao nhiêu trạng thái tiền nhiệm Life?

**87.** [*21*] Giải thích tại sao các mệnh đề $(42)$ biểu diễn các chương trình $(40)$ của Alice và Bob, và đưa ra một công thức tổng quát để chuyển đổi các chương trình như vậy thành các tập mệnh đề tương đương.

<!-- [Vol. 4B | Book Page 324 | PDF Page 344] -->
<a id="page-324"></a>

**88.** [*18*] Làm thỏa mãn $(41)$ và $(42)$ với $0 \le t < 6$, cùng $20 \times 6$ mệnh đề hai ngôi bổ sung dùng để loại trừ việc ở nhiều trạng thái cùng lúc, kèm theo các mệnh đề đơn vị "đáng xấu hổ" $(\text{A3}_6) \wedge (\text{B3}_6)$.

**89.** [*21*] Dưới đây là một giao thức loại trừ tương hỗ từng được khuyến nghị vào năm 1966. Nó có hoạt động đúng không?

| | |
| :--- | :--- |
| $\text{A0.}$ Có thể đi tới $\text{A1}$. | $\text{B0.}$ Có thể đi tới $\text{B1}$. |
| $\text{A1.}$ Đặt $a \leftarrow 1$, đi tới $\text{A2}$. | $\text{B1.}$ Đặt $b \leftarrow 1$, đi tới $\text{B2}$. |
| $\text{A2.}$ Nếu $l$ đi tới $\text{A3}$, ngược lại tới $\text{A5}$. | $\text{B2.}$ Nếu $l$ đi tới $\text{B5}$, ngược lại tới $\text{B3}$. |
| $\text{A3.}$ Nếu $b$ đi tới $\text{A3}$, ngược lại tới $\text{A4}$. | $\text{B3.}$ Nếu $a$ đi tới $\text{B3}$, ngược lại tới $\text{B4}$. |
| $\text{A4.}$ Đặt $l \leftarrow 0$, đi tới $\text{A2}$. | $\text{B4.}$ Đặt $l \leftarrow 1$, đi tới $\text{B2}$. |
| $\text{A5.}$ Tới hạn, đi tới $\text{A6}$. | $\text{B5.}$ Tới hạn, đi tới $\text{B6}$. |
| $\text{A6.}$ Đặt $a \leftarrow 0$, đi tới $\text{A0}$. | $\text{B6.}$ Đặt $b \leftarrow 0$, đi tới $\text{B0}$. |

**90.** [*20*] Chỉ ra rằng $(43)$, $(45)$, và $(46)$ cho phép xảy ra sự bỏ đói (starvation), bằng cách làm thỏa mãn $(47)$ và $(48)$.

**91.** [*M21*] Nói một cách hình thức, Alice được gọi là bị "bỏ đói" nếu tồn tại (i) một dãy vô hạn các bước chuyển $X_0 \to X_1 \to \cdots$ bắt đầu từ trạng thái ban đầu $X_0$, và (ii) một dãy vô hạn $@_0, @_1, \ldots$ gồm các "cú hích" (bumps) Boole thay đổi vô hạn lần, sao cho (iii) Alice chỉ ở trạng thái "có thể" hoặc "tới hạn" một số hữu hạn lần. Hãy chứng minh rằng điều này có thể xảy ra khi và chỉ khi tồn tại một chu trình bỏ đói $(47)$ như đã thảo luận trong phần nội dung chính.

**92.** [*20*] Đề xuất $O(r^2)$ mệnh đề mà với chúng ta có thể xác định xem một giao thức loại trừ tương hỗ có cho phép một đường đi $X_0 \to X_1 \to \cdots \to X_r$ gồm các trạng thái *phân biệt* hay không.

**93.** [*20*] Những mệnh đề nào tương ứng với số hạng $\neg\Phi(X')$ trong $(51)$?

**► 94.** [*21*] Giả sử ta biết rằng $(X_0 \to X_1 \to \cdots \to X_r) \wedge \neg\Phi(X_r)$ là không thỏa mãn được với $0 \le r \le k$. Những mệnh đề nào sẽ đảm bảo rằng $\Phi$ là bất biến? (Trường hợp $k = 1$ là $(51)$.)

**95.** [*20*] Sử dụng các bất biến giống như $(50)$, hãy chứng minh rằng $(45)$ và $(46)$ đảm bảo loại trừ tương hỗ.

**96.** [*22*] Tìm tất cả các nghiệm của $(52)$ khi $r = 2$. Đồng thời minh họa sự kiện là các bất biến cực kỳ hữu ích, bằng cách tìm một nghiệm với các trạng thái phân biệt $X_0$, $X_1$, $\ldots$, $X_r$ và với $r$ lớn hơn $2$ đáng kể, nếu các mệnh đề liên quan đến $\Phi$ bị loại bỏ.

**97.** [*20*] Các trạng thái $\text{A6}$ và $\text{B6}$ có thể xảy ra đồng thời trong giao thức $(49)$ của Peterson hay không?

**► 98.** [*M23*] Bài tập này nói về việc chứng minh sự không tồn tại của các chu trình bỏ đói $(47)$.
- a) Một chu trình trạng thái được gọi là "thuần túy" nếu một trong hai người chơi không bao giờ được hích, và "đơn" nếu không có trạng thái nào bị lặp lại. Chứng minh rằng chu trình không thuần túy ngắn nhất, nếu có, hoặc là chu trình đơn hoặc bao gồm hai chu trình thuần túy đơn có chung một trạng thái.
- b) Nếu Alice bị bỏ đói bởi một chu trình nào đó với giao thức $(49)$, ta biết rằng cô ấy không bao giờ ở trạng thái $\text{A0}$ hoặc $\text{A5}$ bên trong chu trình. Hãy chỉ ra rằng cô ấy cũng không thể ở trạng thái $\text{A1}$, $\text{A2}$, hoặc $\text{A6}$.
- c) Xây dựng các mệnh đề để kiểm tra xem có tồn tại các trạng thái $X_0 \to X_1 \to \cdots \to X_r$, với $X_0$ tùy ý, sao cho $(X_0 X_1 \ldots X_{k-1})$ là một chu trình bỏ đói với $k \le r$ nào đó hay không.
- d) Do đó ta có thể kết luận rằng $(49)$ không gây bỏ đói mà không tốn thêm nhiều công sức.

**99.** [*25*] Th. Dekker đã thiết kế giao thức loại trừ tương hỗ đúng đắn đầu tiên vào năm 1965:

| | |
| :--- | :--- |
| $\text{A0.}$ Có thể đi tới $\text{A1}$. | $\text{B0.}$ Có thể đi tới $\text{B1}$. |
| $\text{A1.}$ Đặt $a \leftarrow 1$, đi tới $\text{A2}$. | $\text{B1.}$ Đặt $b \leftarrow 1$, đi tới $\text{B2}$. |
| $\text{A2.}$ Nếu $b$ đi tới $\text{A3}$, ngược lại tới $\text{A6}$. | $\text{B2.}$ Nếu $a$ đi tới $\text{B3}$, ngược lại tới $\text{B6}$. |
| $\text{A3.}$ Nếu $l$ đi tới $\text{A4}$, ngược lại tới $\text{A2}$. | $\text{B3.}$ Nếu $l$ đi tới $\text{B2}$, ngược lại tới $\text{B4}$. |
| $\text{A4.}$ Đặt $a \leftarrow 0$, đi tới $\text{A5}$. | $\text{B4.}$ Đặt $b \leftarrow 0$, đi tới $\text{B5}$. |
| $\text{A5.}$ Nếu $l$ đi tới $\text{A5}$, ngược lại tới $\text{A1}$. | $\text{B5.}$ Nếu $l$ đi tới $\text{B1}$, ngược lại tới $\text{B5}$. |
| $\text{A6.}$ Tới hạn, đi tới $\text{A7}$. | $\text{B6.}$ Tới hạn, đi tới $\text{B7}$. |
| $\text{A7.}$ Đặt $l \leftarrow 1$, đi tới $\text{A8}$. | $\text{B7.}$ Đặt $l \leftarrow 0$, đi tới $\text{B8}$. |
| $\text{A8.}$ Đặt $a \leftarrow 0$, đi tới $\text{A0}$. | $\text{B8.}$ Đặt $b \leftarrow 0$, đi tới $\text{B0}$. |

Hãy sử dụng kiểm chứng mô hình bị chặn (bounded model checking) để xác minh tính đúng đắn của nó.

<!-- [Vol. 4B | Book Page 325 | PDF Page 345] -->
<a id="page-325"></a>

**100.** [*22*] Chứng minh rằng giao thức sau đây có thể bỏ đói một người chơi nhưng không bỏ đói người kia:

| | |
| :--- | :--- |
| $\text{A0.}$ Có thể đi tới $\text{A1}$. | $\text{B0.}$ Có thể đi tới $\text{B1}$. |
| $\text{A1.}$ Đặt $a \leftarrow 1$, đi tới $\text{A2}$. | $\text{B1.}$ Đặt $b \leftarrow 1$, đi tới $\text{B2}$. |
| $\text{A2.}$ Nếu $b$ đi tới $\text{A2}$, ngược lại tới $\text{A3}$. | $\text{B2.}$ Nếu $a$ đi tới $\text{B3}$, ngược lại tới $\text{B5}$. |
| $\text{A3.}$ Tới hạn, đi tới $\text{A4}$. | $\text{B3.}$ Đặt $b \leftarrow 0$, đi tới $\text{B4}$. |
| $\text{A4.}$ Đặt $a \leftarrow 0$, đi tới $\text{A0}$. | $\text{B4.}$ Nếu $a$ đi tới $\text{B4}$, ngược lại tới $\text{B1}$. |
| | $\text{B5.}$ Tới hạn, đi tới $\text{B6}$. |
| | $\text{B6.}$ Đặt $b \leftarrow 0$, đi tới $\text{B0}$. |

**► 101.** [*31*] Giao thức $(49)$ có một khiếm khuyết tiềm ẩn là cả Alice và Bob đều có thể đang cố gán giá trị cho $l$ cùng một lúc. Hãy thiết kế một giao thức loại trừ tương hỗ trong đó mỗi người điều khiển hai tín hiệu nhị phân, mà người kia có thể nhìn thấy được. *Gợi ý:* Phương pháp của bài tập trước có thể được bao bọc bên trong một giao thức khác.

**102.** [*22*] Nếu Alice đang gán giá trị cho một biến cùng lúc khi Bob đang cố đọc nó, ta có thể muốn xét một mô hình nghiêm ngặt hơn mà theo đó anh ta nhìn thấy hoặc $0$ hoặc $1$, một cách tất định. (Và nếu anh ta nhìn $k$ lần trước khi cô ấy chuyển sang bước tiếp theo, anh ta có thể nhìn thấy $2^k$ dãy bit khả dĩ.) Hãy giải thích cách xử lý mô hình các biến "nhấp nháy" (flickering) này bằng cách sửa đổi các mệnh đề của bài tập 87.

**103.** [*18*] (Hãy làm bài tập này *bằng tay*, rất vui đấy!) Tìm bức ảnh $7 \times 21$ có các tổng cắt lớp (tomographic sums) là $(r_1, \ldots, r_7) = (1, 0, 13, 6, 12, 7, 19)$; $(c_1, \ldots, c_{21}) = (4, 3, 3, 4, 1, 6, 1, 3, 3, 3, 5, 1, 1, 5, 1, 5, 1, 5, 1, 1, 1)$; $(a_1, \ldots, a_{27}) = (0, 0, 1, 2, 2, 3, 2, 3, 3, 2, 3, 3, 4, 3, 2, 3, 3, 3, 4, 3, 2, 2, 1, 1, 1, 1, 1)$; $(b_1, \ldots, b_{27}) = (0, 0, 0, 0, 0, 1, 3, 3, 4, 3, 2, 2, 2, 3, 3, 4, 2, 3, 3, 3, 3, 3, 4, 3, 2, 1, 1)$.

**104.** [*M21*] Với những $m$ và $n$ nào thì ta có thể làm thỏa mãn bài toán chụp cắt lớp số (digital tomography) với $a_d = b_d = 1$ với $0 < d < m + n$? (Một cách tương đương, khi nào thì có thể đặt $m + n - 1$ quân tượng không ăn nhau trên một bàn cờ $m \times n$?)

**► 105.** [*M28*] Một ma trận có các phần tử thuộc $\{-1, 0, +1\}$ là *cân bằng cắt lớp* (tomographically balanced) nếu các tổng hàng, cột, và đường chéo của nó đều bằng không. Hai ảnh nhị phân $X = (x_{ij})$ và $X' = (x_{ij}')$ rõ ràng có cùng các tổng hàng, cột, và đường chéo khi và chỉ khi $X - X'$ là cân bằng cắt lớp.
- a) Giả sử $Y$ là cân bằng cắt lớp và có $m$ hàng, $n$ cột, cùng $t$ lần xuất hiện của $+1$. Có bao nhiêu ma trận nhị phân $m \times n$ $X$ và $X'$ thỏa mãn $X - X' = Y$?
- b) Biểu diễn điều kiện "$Y$ là cân bằng cắt lớp" theo các mệnh đề, với các giá trị $\{-1, 0, +1\}$ được biểu diễn tương ứng bởi các mã $2$ bit $\{10, 00, 01\}$.
- c) Đếm số lượng $T(m, n)$ các ma trận cân bằng cắt lớp, với $m, n \le 8$.
- d) Có bao nhiêu ma trận như vậy có đúng bốn lần xuất hiện của $+1$?
- e) Một ma trận cân bằng cắt lớp $2n \times 2n$ có thể có nhiều nhất bao nhiêu số $+1$?
- f) Đúng hay sai: Các vị trí của các số $+1$ xác định các vị trí của các số $-1$.

**106.** [*M20*] Xác định một cận trên rộng rãi cho số lượng khả dĩ các bộ dữ liệu đầu vào khác nhau $\{r_i, c_j, a_d, b_d\}$ có thể được đưa vào một bài toán chụp cắt lớp số $25 \times 30$, bằng cách giả sử rằng mỗi tổng đó nhận một cách độc lập bất kỳ giá trị khả dĩ nào của nó. Cận này so với $2^{750}$ thì như thế nào?

**► 107.** [*22*] Những người đan giỏ thuộc nền văn hóa Tonga ở Inhambane, Mozambique, đã phát triển những mẫu thiết kế tuần hoàn bắt mắt được gọi là "mẫu gipatsi" chẳng hạn như mẫu này:

![Mẫu đan giỏ gipatsi của người Tonga](../../assets/vol4b/ex_07_2_2_2_ex107_gipatsi.png)

(Chú ý rằng một lưới điểm ảnh thông thường đã được quay đi $45^\circ$.) Nói một cách hình thức, một mẫu gipatsi có chu kỳ $p$ và bề rộng $n$ là một ma trận nhị phân $p \times n$ $(x_{i,j})$ trong đó ta có

<!-- [Vol. 4B | Book Page 326 | PDF Page 346] -->
<a id="page-326"></a>

$x_{i,1} = x_{i,n} = 1$ với $1 \le i \le p$. Hàng $i$ của ma trận sẽ được dịch sang phải $i - 1$ vị trí trong mẫu thực tế. Ví dụ ở trên có $p = 6$, $n = 13$, và hàng đầu tiên của ma trận của nó là $1111101111101$. Một mẫu như vậy có các tổng hàng $r_i = \sum_{j=1}^n x_{i,j}$ với $1 \le i \le p$ và các tổng cột $c_j = \sum_{i=1}^p x_{i,j}$ với $1 \le j \le n$, như thường lệ. Tương tự với $(53)$, nó cũng có
$$
a_d = \sum_{i + j \equiv d \pmod p} x_{i,j}, \quad 1 \le d \le p; \qquad b_d = \sum_{2i + j \equiv d \pmod{2p}} x_{i,j}, \quad 1 \le d \le 2p.
$$
- a) Các tham số cắt lớp $r_i$, $c_j$, $a_d$, và $b_d$ trong mẫu ví dụ là gì?
- b) Có mẫu gipatsi nào khác có cùng các tham số đó không?

**108.** [*23*] Các tổng cột $c_j$ trong bài tập trước có phần hơi nhân tạo, bởi vì chúng chỉ đếm các điểm ảnh đen trong một phần nhỏ của một đường thẳng vô hạn. Tuy nhiên, nếu ta quay lưới ở một góc khác, ta có thể thu được các mẫu tuần hoàn vô hạn mà đối với chúng mỗi một trong bốn hướng của Hình 79 chỉ bắt gặp một số hữu hạn các điểm ảnh.

Hãy thiết kế một mẫu có chu kỳ $6$ trong đó các đường thẳng song song luôn có các hình chiếu cắt lớp bằng nhau, bằng cách đổi mỗi điểm ảnh màu xám trong sơ đồ sau đây thành hoặc trắng hoặc đen:

![Lưới tuần hoàn đã quay cho các hình chiếu cắt lớp](../../assets/vol4b/ex_07_2_2_2_ex108_tomo.png)

**► 109.** [*20*] Giải thích cách tìm nghiệm nhỏ nhất theo thứ tự từ điển $x_1 \ldots x_n$ cho một bài toán tính thỏa mãn được, bằng cách sử dụng lặp đi lặp lại một bộ giải SAT. (Xem Hình 80(a).)

**110.** [*19*] Các nghiệm (đầu tiên, cuối cùng) theo thứ tự từ điển của $\textit{waerden}(3, 10; 96)$ là gì?

**111.** [*40*] Các nghiệm đầu tiên và cuối cùng theo thứ tự từ điển của bài toán "Cheshire Tom" trong Hình 80 dựa trên thứ tự từ-trên-xuống-dưới-và-từ-trái-sang-phải của các điểm ảnh. Hãy thử nghiệm với các thứ tự điểm ảnh khác—chẳng hạn, thử từ-dưới-lên-trên-và-từ-phải-sang-trái.

**112.** [*46*] Bài toán chụp cắt lớp của Hình 79 có chính xác bao nhiêu nghiệm?

**► 113.** [*30*] Chứng minh rằng bài toán chụp cắt lớp số là NP-đầy đủ, ngay cả khi các tổng biên $r$, $c$, $a$, $b$ là nhị phân: Hãy chỉ ra rằng một thuật toán hiệu quả để quyết định xem có tồn tại hay không một ảnh điểm ảnh $n \times n$ $(x_{ij})$, với các giá trị $0$–$1$ cho trước của $r_i = \sum_j x_{ij}$, $c_j = \sum_i x_{ij}$, $a_d = \sum_{i+j=d+1} x_{ij}$, và $b_d = \sum_{i-j=d-n} x_{ij}$, có thể được sử dụng để giải bài toán bảng ngẫu nhiên ten-xơ nhị phân (binary tensor contingency problem) của bài tập 212(a).

**114.** [*27*] Mỗi ô $(i, j)$ của một lưới chữ nhật cho trước hoặc chứa một quả mìn ($x_{i,j} = 1$) hoặc an toàn ($x_{i,j} = 0$). Trong trò chơi *Dò mìn* (*Minesweeper*), bạn phải xác định tất cả các quả mìn ẩn giấu, bằng cách thăm dò những vị trí mà bạn hy vọng là an toàn: Nếu bạn quyết định thăm dò một ô có $x_{i,j} = 1$, quả mìn sẽ phát nổ và bạn chết (ít nhất là trên thế giới ảo). Nhưng nếu $x_{i,j} = 0$ bạn sẽ được cho biết số lượng $n_{i,j}$ các ô láng giềng có chứa mìn, $0 \le n_{i,j} \le 8$, và bạn sống sót để thực hiện một lần thăm dò khác. Bằng cách xem xét cẩn thận những manh mối bằng số này, bạn thường có thể tiếp tục với những lần thăm dò hoàn toàn an toàn, rốt cuộc chạm tới mọi ô không có mìn.

Ví dụ, giả sử những quả mìn ẩn giấu tình cờ khớp với mẫu $25 \times 30$ của chú mèo Cheshire (Hình 79), và bạn bắt đầu bằng cách thăm dò góc trên bên phải. Ô đó hóa ra là an toàn, và bạn biết được rằng $n_{1,30} = 0$; do đó hoàn toàn an toàn khi thăm dò cả ba láng giềng của $(1, 30)$. Tiếp tục theo hướng này chẳng mấy chốc sẽ dẫn tới hình minh họa $(\alpha)$ dưới đây, mô tả thông tin về các ô $(i, j)$ với $1 \le i \le 9$ và $21 \le j \le 30$; các ô chưa được thăm dò

<!-- [Vol. 4B | Book Page 327 | PDF Page 347] -->
<a id="page-327"></a>

được thể hiện bằng màu xám, ngược lại thì giá trị của $n_{i,j}$ xuất hiện. Từ dữ liệu này dễ dàng suy ra rằng $x_{1,24} = x_{2,24} = x_{3,25} = x_{4,25} = \cdots = x_{9,26} = 1$; bạn sẽ không bao giờ muốn thăm dò ở những vị trí đó, vì vậy bạn có thể đánh dấu những ô như vậy bằng chữ $\text{\textsf{X}}$, đi đến trạng thái $(\beta)$ vì $n_{3,24} = n_{5,25} = 4$. Tiến thêm xuống dưới tới hàng $17$, rồi sang trái và đi lên, dẫn tới trạng thái $(\gamma)$ mà không gặp khó khăn gì. (Chú ý rằng quá trình này tương tự với chụp cắt lớp số, bởi vì bạn đang cố khôi phục một mảng nhị phân từ thông tin về các tổng riêng phần.)

![Các trạng thái Dò mìn (alpha), (beta), và (gamma)](../../assets/vol4b/ex_07_2_2_2_ex114_minesweeper.png)

- a) Bây giờ hãy tìm các lần thăm dò an toàn cho tất cả mười ba ô vẫn còn màu xám trong $(\gamma)$.
- b) Chính xác thì bao nhiêu phần của chú mèo Cheshire có thể được hé lộ mà không cần thực hiện bất kỳ phỏng đoán không an toàn nào, nếu bạn được cho biết trước rằng (i) $x_{1,1} = 0$? (ii) $x_{1,30} = 0$? (iii) $x_{25,1} = 0$? (iv) $x_{25,30} = 0$? (v) cả bốn góc đều an toàn? *Gợi ý:* Một bộ giải SAT có thể giúp ích.

**115.** [*25*] Ước lượng bằng thực nghiệm xác suất để một ván Dò mìn $9 \times 9$, với $10$ quả mìn được đặt ngẫu nhiên, có thể thắng bằng các lần thăm dò hoàn toàn an toàn sau lần đoán đầu tiên.

**116.** [*22*] Tìm các ví dụ về các flipflop Life mà đối với chúng $X$ và $X'$ bằng nhau về mặt cắt lớp.

**117.** [*23*] Cho một dãy $x = x_1 \ldots x_n$, đặt $\nu^{(2)} x = x_1 x_2 + x_2 x_3 + \cdots + x_{n-1} x_n$. (Một tổng tương tự xuất hiện trong hệ số tương quan chuỗi, 3.3.2–(23).)
- a) Chứng minh rằng, khi $x$ là một dãy nhị phân, số lượng các mạch (runs) gồm các bit $1$ trong $x$ có thể được biểu diễn theo $\nu x$ và $\nu^{(2)} x$.
- b) Giải thích cách mã hóa điều kiện $\nu^{(2)} x \le r$ thành một tập mệnh đề, bằng cách sửa đổi các ràng buộc lực lượng $(20)$–$(21)$ của Bailleux và Boufkhad.
- c) Tương tự, hãy mã hóa điều kiện $\nu^{(2)} x \ge r$.

**118.** [*20*] Một *phép lát tatami* (tatami tiling) là một phép phủ bằng các quân đô-mi-nô trong đó không có ba quân nào chung nhau một góc:

![Phép lát đô-mi-nô TATAMI](../../assets/vol4b/ex_07_2_2_2_ex118_tatami.png)

(Chú ý rằng ![Bốn quân đô-mi-nô chung góc](../../assets/vol4b/ex_07_2_2_2_ex118_corner1.png) bị cấm, nhưng ![Ba quân đô-mi-nô không chung góc trong](../../assets/vol4b/ex_07_2_2_2_ex118_corner2.png) thì hoàn toàn ổn.) Hãy giải thích cách sử dụng một bộ giải SAT để tìm một phép lát tatami phủ một tập hợp các điểm ảnh cho trước, trừ phi không tồn tại phép lát nào như vậy.

**119.** [*18*] Gọi $F = \textit{waerden}(3, 3; 9)$ là $32$ mệnh đề trong $(9)$. Với literal $l$ nào thì công thức rút gọn $F|l$ là nhỏ nhất? Hãy chỉ ra các mệnh đề thu được.

**120.** [*M20*] Đúng hay sai: $F|L = \{C \setminus \bar{L} \mid C \in F \text{ và } C \cap L = \emptyset\}$, nếu $\bar{L} = \{\bar{l} \mid l \in L\}$.

**121.** [*21*] Trình bày chi tiết những thay đổi đối với các trường liên kết trong các cấu trúc dữ liệu, bằng cách khai triển các mô tả mức cao hơn xuất hiện ở các bước A3, A4, A7, và A8 của Thuật toán A.

**► 122.** [*21*] Sửa đổi Thuật toán A sao cho nó tìm *tất cả* các phép gán làm thỏa mãn của các mệnh đề.

**123.** [*17*] Chỉ ra nội dung của các cấu trúc dữ liệu nội bộ $\text{L}$, $\text{START}$, và $\text{LINK}$ khi Thuật toán B hoặc Thuật toán D bắt đầu xử lý bảy mệnh đề $R'$ của $(7)$.

<!-- [Vol. 4B | Book Page 328 | PDF Page 348] -->
<a id="page-328"></a>

**► 124.** [*21*] Trình bày chi tiết các thao tác trên trường liên kết mức thấp được phác thảo ở bước B3.

**► 125.** [*20*] Sửa đổi Thuật toán B sao cho nó tìm *tất cả* các phép gán làm thỏa mãn của các mệnh đề.

**126.** [*20*] Mở rộng phép tính trong $(59)$ thêm một bước nữa.

**127.** [*17*] Những mã nước đi $m_1 \ldots m_d$ nào tương ứng với phép tính được phác thảo trong $(59)$, ngay trước và sau khi sự quay lui xảy ra?

**128.** [*19*] Mô tả toàn bộ phép tính mà qua đó Thuật toán D chứng minh rằng các mệnh đề $(6)$ của Rivest là không thỏa mãn được, sử dụng một định dạng giống như $(59)$. (Xem Hình 82.)

**129.** [*20*] Trong ngữ cảnh của Thuật toán D, hãy thiết kế một chương trình con nhận vào một literal $l$, trả về $1$ hoặc $0$ tùy theo $l$ có đang được theo dõi hay không trong một mệnh đề nào đó mà các literal khác của nó hoàn toàn sai.

**130.** [*22*] Những thao tác xử lý danh sách mức thấp nào là cần thiết để "dọn sạch danh sách theo dõi cho $\bar{x}_k$" ở bước D6?

**► 131.** [*30*] Sau khi Thuật toán D thoát khỏi bước D3 mà không tìm thấy bất kỳ mệnh đề đơn vị nào, nó đã kiểm tra các danh sách theo dõi của mọi biến tự do. Do đó nó có thể đã tính được độ dài của các danh sách theo dõi đó, với chi phí bổ sung rất nhỏ; và thông tin về những độ dài đó có thể được sử dụng để đưa ra một quyết định sáng suốt hơn về biến được chọn để phân nhánh ở bước D4. Hãy thử nghiệm với các mẹo (heuristics) phân nhánh khác nhau thuộc loại này.

**► 132.** [*22*] Định lý 7.1.1K cho ta biết rằng mọi bài toán 2SAT đều có thể được giải trong thời gian tuyến tính. Liệu có một dãy các mệnh đề 2SAT nào khiến cho Thuật toán D mất thời gian hàm mũ hay không?

**► 133.** [*25*] Kích thước của một cây quay lui chẳng hạn như Hình 82 có thể phụ thuộc rất lớn vào việc lựa chọn biến phân nhánh được thực hiện tại mỗi nút.
- a) Tìm một cây quay lui cho $\textit{waerden}(3, 3; 9)$ có ít nút nhất có thể.
- b) Cây quay lui *lớn nhất* cho bài toán đó là gì?

**134.** [*22*] Các bảng $\text{BIMP}$ được sử dụng bởi Thuật toán L là các danh sách tuần tự có kích thước biến thiên động. Một cách hấp dẫn để cài đặt chúng là bắt đầu với việc cho mọi danh sách có dung lượng bằng $4$ (chẳng hạn); sau đó khi một danh sách cần trở nên lớn hơn, dung lượng của nó có thể được nhân đôi.

Hãy thích nghi hệ thống bạn đồng hành (buddy system — Thuật toán 2.5R) vào tình huống này. (Các danh sách co lại khi quay lui không cần giải phóng bộ nhớ của chúng, vì nhiều khả năng chúng sẽ lại phình ra sau đó.)

**► 135.** [*16*] Các literal $l'$ trong $\text{BIMP}(l)$ là những literal sao cho $l \longrightarrow l'$ trong "đồ thị có hướng kéo theo" (implication digraph) của một bài toán tính thỏa mãn được đã cho. Làm thế nào ta có thể dễ dàng tìm được tất cả các literal $l''$ sao cho $l'' \longrightarrow l$, khi biết $l$?

**136.** [*15*] Những cặp nào sẽ nằm trong $\text{TIMP}(\bar{3})$, trước và sau khi $x_5$ được gán bằng không đối với các mệnh đề $(9)$ của $\textit{waerden}(3, 3; 9)$, giả sử rằng ta đang ở mức quyết định $d = 0$?

**137.** [*24*] Trình bày chi tiết các quá trình (a) loại bỏ một biến $X$ khỏi danh sách tự do và khỏi tất cả các cặp trong các danh sách $\text{TIMP}$ (bước L7 của Thuật toán L), và (b) khôi phục lại nó sau đó (bước L12). Các cấu trúc dữ liệu thay đổi chính xác như thế nào?

**► 138.** [*20*] Thảo luận những gì xảy ra ở bước L9 của Thuật toán L nếu ta tình cờ có cả $\bar{v} \in \text{BIMP}(\bar{u})$ lẫn $\bar{u} \in \text{BIMP}(\bar{v})$.

**139.** [*25*] (*Các mệnh đề hợp giải bù trừ — Compensation resolvents.*) Nếu $w \in \text{BIMP}(v)$, mệnh đề hai ngôi $u \vee v$ kéo theo mệnh đề hai ngôi $u \vee w$, bởi vì ta có thể hợp giải $u \vee v$ với $\bar{v} \vee w$. Do đó bước L9 có thể khai thác sâu hơn mỗi mệnh đề hai ngôi mới, bằng cách nối thêm cả $w$ cũng như $v$ vào $\text{BIMP}(\bar{u})$, với mọi $w$ như vậy. Hãy thảo luận cách thực hiện việc này một cách hiệu quả.

<!-- [Vol. 4B | Book Page 329 | PDF Page 349] -->
<a id="page-329"></a>

**140.** [*21*] Các mảng $\text{FORCE}$, $\text{BRANCH}$, $\text{BACKF}$, và $\text{BACKI}$ trong Thuật toán L hiển nhiên sẽ không bao giờ chứa nhiều hơn $n$ mục mỗi mảng. Liệu có một cận trên khá nhỏ cho kích thước lớn nhất có thể của $\text{ISTACK}$ hay không?

**141.** [*18*] Thuật toán L có thể tăng $\text{ISTAMP}$ thường xuyên đến mức nó làm tràn kích thước của các trường $\text{IST}(l)$. Cơ chế của $(63)$ có thể tránh lỗi trong trường hợp như vậy bằng cách nào?

**142.** [*24*] Các Thuật toán A, B, và D có thể hiển thị tiến độ hiện tại của chúng bằng cách đưa ra một dãy các mã nước đi $m_1 \ldots m_d$ chẳng hạn như $(58)$ và $(60)$; nhưng Thuật toán L không có những mã như vậy. Hãy chỉ ra rằng một dãy tương tự $m_1 \ldots m_F$ có thể được in ra ở bước L2, nếu muốn. Hãy sử dụng các mã của Thuật toán D; nhưng mở rộng chúng để hiển thị $m_j = 6$ (hoặc $7$) nếu $R_{j-1}$ là một literal đúng (hoặc sai) có giá trị được phát hiện là bị cưỡng bức bởi Thuật toán X, hoặc bị cưỡng bức do là một mệnh đề đơn vị trong đầu vào.

**► 143.** [*30*] Sửa đổi Thuật toán L sao cho nó áp dụng được cho các mệnh đề khác rỗng có kích thước bất kỳ. Gọi một mệnh đề là *lớn* (big) nếu kích thước của nó lớn hơn $2$. Thay vì các bảng $\text{TIMP}$, hãy biểu diễn mọi mệnh đề lớn bằng các bảng '$\text{KINX}$' và '$\text{CINX}$': Mọi literal $l$ có một danh sách tuần tự $\text{KINX}(l)$ gồm các chỉ số mệnh đề lớn; mọi mệnh đề lớn $c$ có một danh sách tuần tự $\text{CINX}(c)$ gồm các literal; $c$ nằm trong $\text{KINX}(l)$ khi và chỉ khi $l$ nằm trong $\text{CINX}(c)$. Số lượng hiện tại của các mệnh đề đang hoạt động chứa $l$ được chỉ ra bởi $\text{KSIZE}(l)$; số lượng hiện tại của các literal đang hoạt động trong $c$ được chỉ ra bởi $\text{CSIZE}(c)$.

**144.** [*15*] Đúng hay sai: Nếu $l$ không xuất hiện trong bất kỳ mệnh đề nào, thì $h'(l) = 0.1$ trong $(65)$.

**145.** [*23*] Bắt đầu với $h(l) = 1$ cho mỗi một trong $18$ literal $l$ của $\textit{waerden}(3, 3; 9)$, hãy tìm các ước lượng được làm mịn liên tiếp $h'(l)$, $h''(l)$, $\ldots$, bằng cách sử dụng $(65)$ đối với $32$ mệnh đề ba ngôi $(9)$. Sau đó, giả sử rằng $x_5$ đã được đặt thành sai như trong bài tập 136, và các mệnh đề hai ngôi thu được $13$, $19$, $28$, $34$, $37$, $46$, $67$, $79$ đã được đưa vào các bảng $\text{BIMP}$, hãy làm tương tự cho $16$ literal còn lại ở độ sâu $d = 1$.

**146.** [*25*] Đề xuất một phương án thay thế cho $(64)$ và $(65)$ để sử dụng khi Thuật toán L đã được mở rộng cho các mệnh đề không phải ba ngôi như trong bài tập 143. (Hãy hướng tới sự đơn giản.)

**147.** [*05*] Tính $C_{\max}$ trong $(66)$ với $d = 0$, $1$, $10$, $20$, $30$, sử dụng các giá trị mặc định $C_0$ và $C_1$.

**148.** [*21*] Phương trình $(66)$ chặn số lượng ứng viên tối đa bằng cách sử dụng một công thức phụ thuộc vào độ sâu hiện tại $d$, nhưng không phụ thuộc vào tổng số biến tự do. Cùng các ngưỡng cắt đó được sử dụng trong các bài toán với bất kỳ số lượng biến nào. Tại sao đó lại là một chiến lược hợp lý?

**► 149.** [*26*] Thiết kế một cấu trúc dữ liệu giúp thuận tiện cho biết liệu một biến cho trước $x$ có phải là một "người tham gia" (participant) trong Thuật toán L hay không.

**150.** [*24*] Tiếp tục câu chuyện trong phần nội dung chính về việc nhìn trước (lookahead) trong $\textit{waerden}(3, 3; 9)$: Điều gì xảy ra ở độ sâu $d = 1$ khi $l \leftarrow 7$ và $T \leftarrow 22$ (xem $(70)$), sau khi literal $4$ đã trở thành đúng nguyên mẫu (proto true)? (Giả sử rằng không thực hiện nhìn trước kép.)

**► 151.** [*26*] Đồ thị có hướng phụ thuộc $(68)$ có $16$ cung, chỉ $8$ trong số đó được nắm bắt trong rừng con $(69)$. Hãy chỉ ra rằng, thay vì $(70)$, ta thực sự có thể liệt kê các literal $l$ và gán cho chúng các độ lệch (offsets) $o(l)$ sao cho $u$ xuất hiện trước $v$ trong danh sách và có $o(u) > o(v)$ khi và chỉ khi $v \longrightarrow u$ trong $(68)$. Do đó ta có thể nắm bắt tất cả $16$ sự phụ thuộc thông qua các mức chân lý.

**152.** [*22*] Đưa ra một thực thể của 3SAT mà đối với nó không có "người tham gia" tự do nào được tìm thấy ở bước X3, tuy nhiên tất cả các mệnh đề đều được thỏa mãn. Đồng thời mô tả một cách hiệu quả để xác minh sự thỏa mãn đó.

**153.** [*17*] Đâu là một cách tốt để loại bỏ bớt các ứng viên không mong muốn ở bước X3, nếu $C > C_{\max}$?

**154.** [*20*] Giả sử ta đang nhìn trước chỉ với bốn biến ứng viên, $\{a, b, c, d\}$, và chúng liên hệ với nhau bởi ba mệnh đề hai ngôi $(a \vee \bar{b}) \wedge (a \vee \bar{c}) \wedge (c \vee \bar{d})$. Hãy tìm một rừng con và một dãy các mức chân lý để tạo thuận lợi cho việc nhìn trước, tương tự như $(69)$ và $(70)$.

<!-- [Vol. 4B | Book Page 330 | PDF Page 350] -->
<a id="page-330"></a>

**155.** [*32*] Phác thảo một cách hiệu quả để dựng rừng nhìn trước ở bước X4.

**156.** [*05*] Tại sao một literal thuần túy lại là một trường hợp đặc biệt của một phép tự túc (autarky)?

**157.** [*10*] Đưa ra một ví dụ về một phép tự túc không phải là một literal thuần túy.

**158.** [*15*] Nếu $l$ là một literal thuần túy, liệu Thuật toán X có phát hiện ra nó không?

**159.** [*M17*] Đúng hay sai: (a) $A$ là một phép tự túc cho $F$ khi và chỉ khi $F|A \subseteq F$. (b) Nếu $A$ là một phép tự túc cho $F$ và $A' \subseteq A$, thì $A \setminus A'$ là một phép tự túc cho $F|A'$.

**160.** [*18*] (*Nguyên lý đen và trắng.*) Xét bất kỳ quy tắc nào mà theo đó các literal đã được tô màu trắng, đen, hoặc xám sao cho $l$ có màu trắng khi và chỉ khi $\bar{l}$ có màu đen. (Ví dụ, ta có thể nói rằng $l$ có màu trắng nếu nó xuất hiện trong ít mệnh đề hơn so với $\bar{l}$.)
- a) Giả sử mọi mệnh đề của $F$ chứa một literal trắng cũng chứa một literal đen. Chứng minh rằng $F$ thỏa mãn được khi và chỉ khi các mệnh đề toàn màu xám của nó thỏa mãn được.
- b) Giải thích tại sao phép ẩn dụ này là một cách khác để mô tả khái niệm phép tự túc.

**► 161.** [*21*] (*Nguyên lý đen và xanh dương.*) Bây giờ xét việc tô màu các literal bằng màu trắng, đen, cam, xanh dương, hoặc xám, sao cho $l$ có màu trắng khi và chỉ khi $\bar{l}$ có màu đen, và $l$ có màu cam khi và chỉ khi $\bar{l}$ có màu xanh dương. (Suy ra $l$ có màu xám khi và chỉ khi $\bar{l}$ có màu xám.) Giả sử thêm rằng $F$ là một tập mệnh đề trong đó mọi mệnh đề chứa một literal trắng cũng chứa hoặc một literal đen hoặc một literal xanh dương (hoặc cả hai). Gọi $A = \{a_1, \ldots, a_p\}$ là các literal đen và gọi $L = \{l_1, \ldots, l_q\}$ là các literal xanh dương. Đồng thời gọi $F'$ là tập mệnh đề thu được bằng cách thêm $p$ mệnh đề bổ sung $(\bar{l}_1 \vee \cdots \vee \bar{l}_q \vee a_j)$ vào $F$, với $1 \le j \le p$.
- a) Chứng minh rằng $F$ thỏa mãn được khi và chỉ khi $F'$ thỏa mãn được.
- b) Phát biểu lại và đơn giản hóa kết quả đó trong trường hợp $p = 1$.
- c) Phát biểu lại và đơn giản hóa kết quả đó trong trường hợp $q = 1$.
- d) Phát biểu lại và đơn giản hóa kết quả đó trong trường hợp $p = q = 1$. (Trong trường hợp đặc biệt này, $(\bar{l} \vee a)$ được gọi là một *mệnh đề hai ngôi bị chắn* — blocked binary clause.)

**162.** [*21*] Thiết kế một cách hiệu quả để khám phá tất cả (a) các mệnh đề hai ngôi bị chắn $(\bar{l} \vee a)$ và (b) các phép tự túc kích thước hai $A = \{a, a'\}$ của một bài toán $k$SAT đã cho $F$.

**► 163.** [*M25*] Chứng minh rằng thủ tục đệ quy $R(F)$ sau đây sẽ giải bất kỳ bài toán 3SAT $n$ biến $F$ nào với nhiều nhất $O(\phi^n)$ lần thực hiện các bước R1, R2, hoặc R3:

- **R1.** [Kiểm tra các trường hợp dễ.] Nếu $F = \emptyset$, trả về true. Nếu $\emptyset \in F$, trả về false. Ngược lại gọi $\{l_1, \ldots, l_s\} \in F$ là một mệnh đề có kích thước nhỏ nhất $s$.
- **R2.** [Kiểm tra các phép tự túc.] Nếu $s = 1$ hoặc nếu $\{l_s\}$ là một phép tự túc, đặt $F \leftarrow F|l_s$ và quay lại R1. Ngược lại nếu $\{\bar{l}_s, l_{s-1}\}$ là một phép tự túc, đặt $F \leftarrow F|\bar{l}_s, l_{s-1}$ và quay lại R1.
- **R3.** [Đệ quy.] Nếu $R(F|l_s)$ là true, trả về true. Ngược lại đặt $F \leftarrow F|\bar{l}_s$, $s \leftarrow s - 1$, và quay lại R2. $\blacksquare$

**164.** [*M30*] Tiếp tục bài tập 163, hãy chặn thời gian chạy khi $F$ là $k$SAT.

**► 165.** [*26*] Thiết kế một thuật toán tìm phép tự túc dương lớn nhất $A$ cho một $F$ đã cho, cụ thể là một phép tự túc chỉ chứa các literal dương. *Gợi ý:* Khởi động bằng cách tìm phép tự túc dương lớn nhất cho các mệnh đề $\{12\bar{3}, 1\bar{2}5, \bar{1}3\bar{4}, 13\bar{6}, 1\bar{4}5, 156, \bar{2}35, 2\bar{4}6, 345, \bar{3}\bar{5}6\}$.

**166.** [*30*]iện minh cho các thao tác của bước X9. *Gợi ý:* Chứng minh rằng một phép tự túc có thể được dựng lên, nếu $w = 0$ sau khi $(72)$ đã được thực hiện.

**► 167.** [*21*] Biện minh cho bước X11 và cách sử dụng tương tự của X12 ở bước X6.

**168.** [*26*] Đề xuất một cách chọn literal phân nhánh $l$ ở bước L3, dựa trên các điểm số ước đoán $H(l)$ đã được tổng hợp bởi Thuật toán X ở bước L2. *Gợi ý:* Kinh nghiệm cho thấy rất tốt khi có cả $H(l)$ lẫn $H(\bar{l})$ đều lớn.

<!-- [Vol. 4B | Book Page 331 | PDF Page 351] -->
<a id="page-331"></a>

**► 169.** [*HM30*] (T. Ahmed, O. Kullmann.) Những kết quả xuất sắc đã thu được trong một số bài toán khi biến phân nhánh ở bước L3 được chọn để cực tiểu hóa đại lượng $\tau(H(l), H(\bar{l}))$, trong đó $\tau(a, b)$ là nghiệm dương của $\tau^{-a} + \tau^{-b} = 1$. (Ví dụ, $\tau(1, 2) = \phi \approx 1.62$ và $\tau(\sqrt{2}, \sqrt{2}) = 2^{1/\sqrt{2}} \approx 1.63$, vì vậy ta ưa thích $(1, 2)$ hơn $(\sqrt{2}, \sqrt{2})$.) Cho một danh sách các cặp số dương $(a_1, b_1)$, $\ldots$, $(a_s, b_s)$, đâu là một cách hiệu quả để xác định một chỉ số $j$ làm cực tiểu hóa $\tau(a_j, b_j)$, mà không cần tính lô-ga-rít?

**170.** [*25*] (Marijn Heule, 2013.) Chứng minh rằng Thuật toán L giải 2SAT trong thời gian tuyến tính.

**171.** [*20*] Mục đích của $\text{DFAIL}$ trong Thuật toán Y là gì?

**172.** [*21*] Giải thích tại sao `$+\text{LO}[j]$` xuất hiện trong công thức của bước Y2 cho $\text{DT}$.

**173.** [*40*] Sử dụng một cài đặt của Thuật toán L để thử nghiệm với các bài toán 3SAT ngẫu nhiên chẳng hạn như $\textit{rand}(3, 2062, 500, 314)$. Hãy khảo sát tác động của những việc như (i) tắt nhìn trước kép; (ii) tắt "vòng cuốn" (wraparound), bằng cách thay đổi các trường hợp $j = S$ và $\hat{\jmath} = S$ trong X7 và Y4 sao cho chúng chỉ đơn giản chuyển tới X6 và Y3; (iii) tắt rừng nhìn trước, bằng cách cho tất cả các literal ứng viên có $\text{PARENT}$ rỗng; (iv) tắt các mệnh đề hợp giải bù trừ ở bước L9; (v) tắt các "vận may bất ngờ" (windfalls) trong $(72)$; (vi) phân nhánh trên một ứng viên tự do *ngẫu nhiên* $l$ ở L3, thay vì sử dụng các điểm số $H$ như trong bài tập 168; hoặc (vii) tắt hoàn toàn mọi việc nhìn trước như trong "Thuật toán $\text{L}^0$."

**174.** [*15*] Đâu là một cách dễ dàng để thực hiện (i) trong bài tập trước?

**175.** [*32*] Khi Thuật toán L được mở rộng cho các mệnh đề không phải ba ngôi như trong bài tập 143, các Thuật toán X và Y cũng phải thay đổi như thế nào? (Thay vì sử dụng $(64)$ và $(65)$ để tính một ước đoán cho việc sơ tuyển, hãy sử dụng công thức đơn giản hơn nhiều trong lời giải 146. Và thay vì sử dụng $h(u)h(v)$ trong $(67)$ để ước lượng trọng số của một mệnh đề ba ngôi sẽ được rút gọn thành hai ngôi, hãy coi một mệnh đề rút gọn mô phỏng có kích thước $s \ge 2$ có trọng số $K_s \approx \gamma^{s-2}$, trong đó $\gamma$ là một hằng số (thường là $0.2$).)

**176.** [*M25*] Đồ thị "snark hoa" (flower snark) $J_q$ là một đồ thị bậc ba (cubic graph) với $4q$ đỉnh $t_j$, $u_j$, $v_j$, $w_j$, và $6q$ cạnh $t_j \text{---} t_{j+1}$, $t_j \text{---} u_j$, $u_j \text{---} v_j$, $u_j \text{---} w_j$, $v_j \text{---} w_{j+1}$, $w_j \text{---} v_{j+1}$, với $1 \le j \le q$, với các chỉ số dưới được tính theo modulo $q$. Ví dụ, dưới đây là $J_5$ và đồ thị cạnh (line graph) $L(J_5)$ của nó:

![Đồ thị snark hoa J5 và đồ thị cạnh L(J5) của nó](../../assets/vol4b/ex_07_2_2_2_ex176_snark.png)

- a) Gán các nhãn $a_j$, $b_j$, $c_j$, $d_j$, $e_j$, và $f_j$ cho các cạnh của $J_q$, với $1 \le j \le q$. (Do đó $a_j$ ký hiệu $t_j \text{---} t_{j+1}$ và $b_j$ ký hiệu $t_j \text{---} u_j$, v.v.) Các cạnh của $L(J_q)$ là gì?
- b) Chứng minh rằng $\chi(J_q) = 2$ và $\chi(L(J_q)) = 3$ khi $q$ chẵn.
- c) Chứng minh rằng $\chi(J_q) = 3$ và $\chi(L(J_q)) = 4$ khi $q$ lẻ. *Ghi chú:* Gọi $\textit{fsnark}(q)$ là các mệnh đề $(15)$ và $(16)$ tương ứng với việc tô $3$ màu $L(J_q)$, cùng với $(b_{1,1}) \wedge (c_{1,2}) \wedge (d_{1,3})$ để đặt màu của $(b_1, c_1, d_1)$ thành $(1, 2, 3)$. Các mệnh đề này tạo nên những bài kiểm tra điểm chuẩn xuất sắc cho các bộ giải SAT.

**177.** [*HM26*] Gọi $I_q$ là số lượng các tập độc lập của đồ thị cạnh snark hoa $L(J_q)$. Hãy tính $I_q$ với $1 \le q \le 8$, và xác định tốc độ tăng trưởng tiệm cận.

**► 178.** [*M23*] Khi Thuật toán B được đưa vào các mệnh đề không thỏa mãn được $\textit{fsnark}(q)$ của bài tập 176, với $q$ lẻ, tốc độ của nó phụ thuộc sống còn vào thứ tự của các biến.

<!-- [Vol. 4B | Book Page 332 | PDF Page 352] -->
<a id="page-332"></a>

Hãy chứng minh rằng thời gian chạy là $\Theta(2^q)$ khi các biến được xét theo thứ tự
$$
a_{1,1} a_{1,2} a_{1,3} b_{1,1} b_{1,2} b_{1,3} c_{1,1} c_{1,2} c_{1,3} d_{1,1} d_{1,2} d_{1,3} e_{1,1} e_{1,2} e_{1,3} f_{1,1} f_{1,2} f_{1,3} a_{2,1} a_{2,2} a_{2,3} \ldots;
$$
nhưng cần nhiều, nhiều thời gian hơn thế rất nhiều khi thứ tự là
$$
a_{1,1} b_{1,1} c_{1,1} d_{1,1} e_{1,1} f_{1,1} a_{2,1} b_{2,1} c_{2,1} d_{2,1} e_{2,1} f_{2,1} \ldots a_{q,1} b_{q,1} c_{q,1} d_{q,1} e_{q,1} f_{q,1} a_{1,2} b_{1,2} c_{1,2} \ldots\,.
$$

**179.** [*25*] Chứng minh rằng có đúng $4380$ cách lấp đầy $32$ ô của khối lập phương $5$ chiều bằng tám khối lập phương con $4$ phần tử. Ví dụ, một cách như vậy là sử dụng các khối lập phương con $000{**}$, $001{**}$, $\ldots$, $111{**}$, theo ký hiệu của 7.1.1–(29); một cách thú vị hơn là sử dụng
$$
0{*}0{*}0, \quad 1{*}0{*}0, \quad {**}001, \quad {**}110, \quad {*}010{*}, \quad {*}110{*}, \quad 0{**}11, \quad 1{**}11.
$$
Sự kiện này cho bạn biết điều gì về giá trị của $q_8$ trong Hình 83?

**► 180.** [*25*] Giải thích cách sử dụng các BDD để tính các số $Q_m$ làm nền tảng cho Hình 83. Giá trị của $\max_{0 \le m \le 80} Q_m$ là bao nhiêu?

**► 181.** [*25*] Mở rộng ý tưởng của bài tập trước sao cho có thể xác định được các phân phối xác suất $T_m$ của Hình 84.

**182.** [*M16*] Với những giá trị nào của $m$ trong Hình 84 thì $T_m$ có một giá trị hằng số?

**183.** [*M30*] Thảo luận mối quan hệ giữa Hình 85 và Hình 86.

**184.** [*M20*] Tại sao $(77)$ đặc trưng cho mối quan hệ giữa $\hat{q}_m$ và $q_m$?

**185.** [*M20*] Sử dụng $(77)$ để chứng minh sự kiện hiển nhiên về mặt trực giác rằng $\hat{q}_m \ge q_m$.

**186.** [*M21*] Sử dụng $(77)$ để rút gọn $\sum_m \hat{q}_m$ và $\sum_m (2m + 1)\hat{q}_m$ về $(78)$ và $(79)$.

**187.** [*M20*] Phân tích tính thỏa mãn được ngẫu nhiên trong trường hợp $k = n$: Giá trị của $S_{n,n}$ và $\widehat{S}_{n,n}$ là bao nhiêu?

**► 188.** [*HM25*] Phân tích 1SAT ngẫu nhiên, trường hợp $k = 1$: Giá trị của $S_{1,n}$ và $\widehat{S}_{1,n}$ là bao nhiêu?

**189.** [*27*] Áp dụng các phương pháp BDD cho các bài toán 3SAT ngẫu nhiên trên $50$ biến. Kích thước BDD xấp xỉ là bao nhiêu sau khi $m$ mệnh đề phân biệt đã được AND lại với nhau, khi $m$ tăng lên?

**190.** [*M20*] Chỉ ra một hàm Boole của $4$ biến không thể biểu diễn được ở dạng 3CNF. (Không được phép dùng biến phụ: Chỉ có $x_1$, $x_2$, $x_3$, và $x_4$ được phép xuất hiện.)

**191.** [*M25*] Có bao nhiêu hàm Boole của $4$ biến *có thể* được biểu diễn ở dạng 3CNF?

**► 192.** [*HM21*] Một cách khác để mô hình hóa tính thỏa mãn được khi có $N$ mệnh đề đồng khả năng là nghiên cứu $S(p)$, xác suất thỏa mãn được khi mỗi mệnh đề hiện diện một cách độc lập với xác suất $p$.
- a) Biểu diễn $S(p)$ theo các số $Q_m = \binom{N}{m} q_m$.
- b) Gán các số ngẫu nhiên đều trong $[0\,.\,.\,1)$ cho mỗi mệnh đề; sau đó tại thời điểm $t$, với $0 \le t \le N$, xét tất cả các mệnh đề đã được gán một số nhỏ hơn $t/N$. (Do đó xấp xỉ $t$ mệnh đề sẽ được chọn, khi $N$ lớn.) Chứng minh rằng $\overline{S}_{k,n} = \int_0^N S_{k,n}(t/N)\,dt$, khoảng thời gian kỳ vọng mà trong đó các mệnh đề được chọn vẫn còn thỏa mãn được, rất giống với ngưỡng thỏa mãn được $S_{k,n}$ của $(76)$.

**193.** [*HM48*] Xác định ngưỡng thỏa mãn được $(81)$ của 3SAT ngẫu nhiên. Có đúng là $\liminf_{n \to \infty} S_{3,n}/n = \limsup_{n \to \infty} S_{3,n}/n$ hay không? Nếu vậy, giới hạn đó có $\approx 4.2667$ không?

**194.** [*HM49*] Nếu $\alpha < \liminf_{n \to \infty} S_{3,n}/n$, liệu có tồn tại một thuật toán thời gian đa thức có khả năng làm thỏa mãn $\lfloor \alpha n \rfloor$ mệnh đề 3SAT ngẫu nhiên với xác suất $\ge \delta$, với $\delta > 0$ nào đó hay không?

**195.** [*HM21*] (J. Franco và M. Paull, 1983.) Sử dụng nguyên lý mô-men thứ nhất MPR–(21) để chứng minh rằng $\lfloor (2^k \ln 2)n \rfloor$ mệnh đề $k$SAT ngẫu nhiên hầu như luôn không thỏa mãn được. *Gợi ý:* Đặt $X = \sum_x [x \text{ làm thỏa mãn tất cả các mệnh đề}]$, lấy tổng trên tất cả $2^n$ vectơ nhị phân $x = x_1 \ldots x_n$.

<!-- [Vol. 4B | Book Page 333 | PDF Page 353] -->
<a id="page-333"></a>

**► 196.** [*HM25*] (D. B. Wilson.) Một mệnh đề của một bài toán tính thỏa mãn được là "dễ" nếu nó chứa một hoặc nhiều biến không xuất hiện trong bất kỳ mệnh đề nào khác. Chứng minh rằng, với xác suất $1 - O(n^{-2\epsilon})$, một bài toán $k$SAT có $m = \lfloor \alpha n \rfloor$ mệnh đề ngẫu nhiên chứa $\bigl(1 - (1 - e^{-k\alpha})^k\bigr)m + O(n^{1/2+\epsilon})$ mệnh đề dễ. (Ví dụ, khoảng $0.000035n$ trong số $4.27n$ mệnh đề của một bài toán 3SAT ngẫu nhiên ở gần ngưỡng sẽ là dễ.)

**197.** [*HM21*] Chứng minh rằng thương số $q(a, b, A, B, n) = \binom{(a+b)n}{an}\binom{(A+B)n}{An} \Big/ \binom{(a+b+A+B)n}{(a+A)n}$ là $O(n^{-1/2})$ khi $n \to \infty$, nếu $a, b, A, B > 0$.

**► 198.** [*HM30*] Sử dụng các bài tập 196 và 197 để chỉ ra rằng sự chuyển pha trong Hình 89 không quá đột ngột: Nếu $S_3(m, n) > \frac{2}{3}$ và $S_3(m', n) < \frac{1}{3}$, hãy chứng minh rằng $m' = m + \Omega(\sqrt{n})$.

**199.** [*M21*] Gọi $p(t, m, N)$ là xác suất để $t$ chữ cái được chỉ định mỗi chữ cái đều xuất hiện ít nhất một lần bên trong một từ ngẫu nhiên $m$ chữ cái trên một bảng chữ cái $N$ chữ cái.
- a) Chứng minh rằng $p(t, m, N) \le m^{\underline{t}} / N^t$.
- b) Suy ra công thức chính xác $p(t, m, N) = \sum_k \binom{t}{k} (-1)^k (N - k)^m / N^m$.
- c) Và $p(t, m, N)/t! = \left\{\begin{matrix} t \\ t \end{matrix}\right\}\binom{m}{t}/N^t - \left\{\begin{matrix} t + 1 \\ t \end{matrix}\right\}\binom{m}{t+1}/N^{t+1} + \left\{\begin{matrix} t + 2 \\ t \end{matrix}\right\}\binom{m}{t+2}/N^{t+2} - \cdots\,$.

**► 200.** [*M21*] Hoàn tất chứng minh trong phần nội dung chính cho $(84)$ khi $c < 1$:
- a) Chứng minh rằng mọi công thức 2SAT không thỏa mãn được đều chứa các mệnh đề của một cái bẫy (snare).
- b) Ngược lại, các mệnh đề của một cái bẫy có luôn không thỏa mãn được hay không?
- c) Kiểm chứng bất đẳng thức $(89)$. *Gợi ý:* Xem bài tập 199.

**201.** [*HM29*] Các mệnh đề rắn-$t$ ($t$-snake clauses) được xác định bởi một xích $(l_1, \ldots, l_{2t-1})$ có thể được viết là $(\bar{l}_i \vee l_{i+1})$ với $0 \le i < 2t$, trong đó $l_0 = \bar{l}_t$ và các chỉ số dưới được tính theo mod $2t$.
- a) Mô tả tất cả các cách gán hai trong số các $l$ sao cho $(\bar{x}_1 \vee x_2)$ là một trong $2t$ mệnh đề đó.
- b) Tương tự, gán ba chữ $l$ để thu được $(\bar{x}_1 \vee x_2)$ và $(\bar{x}_2 \vee x_3)$.
- c) Đồng thời gán ba chữ để thu được cả $(\bar{x}_0 \vee x_1)$ lẫn $(\bar{x}_{t-1} \vee x_t)$; ở đây $\bar{x}_0 \equiv x_t$ và $t > 2$.
- d) Làm thế nào để các mệnh đề $(\bar{x}_i \vee x_{i+1})$ với $0 \le i < t$ đều có thể thu được bằng cách gán $t$ trong số các $l$?
- e) Tổng quát, gọi $N(q, r)$ là số cách chọn $r$ trong số các mệnh đề chuẩn $(\bar{x}_i \vee x_{i+1})$, liên quan đến đúng $q$ trong số các biến $\{x_1, \ldots, x_{2t-1}\}$, và gán $q$ giá trị của $\{l_1, \ldots, l_{2t-1}\}$ để thu được $r$ mệnh đề đã chọn. Hãy tính $N(2, 1)$.
- f) Tương tự, hãy tính $N(3, 2)$, $N(t, t)$, và $N(2t - 1, 2t)$.
- g) Chứng minh rằng xác suất $p_r$ trong $(95)$ là $\le \sum_q N(q, r)/(2^q n^{\underline{q}})$.
- h) Do đó cận trên $(96)$ là hợp lệ.

**202.** [*HM21*] Bài tập này làm rõ thêm chứng minh trong phần nội dung chính của Định lý C khi $c > 1$.
- a) Giải thích vế phải của công thức $(93)$.
- b) Tại sao $(97)$ suy ra từ $(95)$, $(96)$, và các lựa chọn đã nêu của $t$ và $m$?

**► 203.** [*HM33*] (K. Xu và W. Li, 2000.) Bắt đầu với $n$ mệnh đề tô màu đồ thị $(15)$, và tùy chọn thêm $n\binom{d}{2}$ mệnh đề loại trừ $(17)$, hãy xét việc sử dụng các mệnh đề hai ngôi được sinh ngẫu nhiên thay vì $(16)$. Có $mq$ mệnh đề hai ngôi ngẫu nhiên, thu được dưới dạng $m$ tập hợp độc lập gồm $q$ mệnh đề mỗi tập, trong đó mỗi tập hợp như vậy được chọn bằng cách chọn các đỉnh phân biệt $u$ và $v$, sau đó chọn $q$ mệnh đề hai ngôi phân biệt $(\bar{u}_i \vee \bar{v}_j)$ với $1 \le i, j \le d$. (Do đó số lượng các dãy mệnh đề ngẫu nhiên khác nhau khả dĩ bằng đúng $\bigl(\binom{n}{2}\binom{d^2}{q}\bigr)^m$ và mỗi dãy đều có khả năng xảy ra như nhau.) Phương pháp sinh mệnh đề này được gọi là "Mô hình RB" (Model RB); nó tổng quát hóa 2SAT ngẫu nhiên, tức là trường hợp $d = 2$ và $q = 1$.

Giả sử $d = n^\alpha$ và $q = pd^2$, trong đó ta yêu cầu $\frac{1}{2} < \alpha < 1$ và $0 \le p \le \frac{1}{2}$. Đồng thời đặt $m = rn \ln d$. Đối với miền giá trị này của các tham số, ta sẽ chứng minh rằng có một ngưỡng thỏa mãn được sắc nét: Các mệnh đề không thỏa mãn được q.s. (hầu chắc chắn hoàn toàn), khi $n \to \infty$, nếu $r \ln(1 - p) + 1 < 0$; nhưng chúng thỏa mãn được a.s. (hầu chắc chắn) nếu $r \ln(1 - p) + 1 > 0$.

<!-- [Vol. 4B | Book Page 334 | PDF Page 354] -->
<a id="page-334"></a>

Đặt $X(j_1, \ldots, j_n) = [\text{tất cả các mệnh đề đều được thỏa mãn khi mỗi biến thứ } i \text{ là } v \text{ có } v_{j_i} = 1]$; ở đây $1 \le j_1, \ldots, j_n \le d$. Đồng thời đặt $X = \sum_{1 \le j_1, \ldots, j_n \le d} X(j_1, \ldots, j_n)$. Khi đó $X = 0$ khi và chỉ khi các mệnh đề không thỏa mãn được.
- a) Sử dụng nguyên lý mô-men thứ nhất để chứng minh rằng $X = 0$ q.s. khi $r \ln(1 - p) + 1 < 0$.
- b) Tìm một công thức cho $p_s = \Pr(X(j_1, \ldots, j_n) = 1 \mid X(1, \ldots, 1) = 1)$, biết rằng có đúng $s$ trong số các màu $\{j_1, \ldots, j_n\}$ bằng $1$.
- c) Sử dụng (b) và bất đẳng thức kỳ vọng có điều kiện MPR–(24) để chứng minh rằng $X > 0$ a.s. nếu
$$
\sum_{s=0}^n \binom{n}{s}\biggl(\frac{1}{d}\biggr)^s \biggl(1 - \frac{1}{d}\biggr)^{n-s} \biggl(1 + \frac{p}{1 - p}\frac{s^2}{n^2}\biggr)^m \to 1 \qquad \text{khi } n \to \infty.
$$
- d) Gọi $t_s$ là số hạng ứng với $s$ trong tổng đó, hãy chứng minh rằng $\sum_{s=0}^{3n/d} t_s \approx 1$.
- e) Giả sử $r \ln(1 - p) + 1 = \epsilon > 0$, trong đó $\epsilon$ nhỏ. Hãy chỉ ra rằng các số hạng $t_s$ đầu tiên tăng, sau đó giảm, rồi lại tăng, rồi lại giảm một lần nữa, khi $s$ tăng từ $0$ lên $n$. *Gợi ý:* Xét tỷ số $x_s = t_{s+1}/t_s$.
- f) Cuối cùng, chứng minh rằng $t_s$ nhỏ cỡ hàm mũ đối với $3n/d \le s \le n$.

**► 204.** [*28*] Hình 89 có thể gợi ý rằng các bài toán 3SAT trên $n$ biến luôn dễ khi có ít hơn $2n$ mệnh đề. Tuy nhiên, ta sẽ chứng minh rằng *bất kỳ* tập hợp gồm $m$ mệnh đề ba ngôi nào trên $n$ biến cũng có thể được biến đổi một cách cơ học thành một tập hợp các mệnh đề ba ngôi khác trên $N = O(m)$ biến trong đó không có biến nào xuất hiện quá bốn lần. Bài toán sau biến đổi có cùng số lượng nghiệm như bài toán gốc; do đó nó không hề đơn giản hơn chút nào, mặc dù (với nhiều nhất $4N$ literal) nó có nhiều nhất $\frac{4}{3}N$ mệnh đề.
- a) Trước hết hãy thay thế $m$ mệnh đề gốc bằng $m$ mệnh đề mới $(X_1 \vee X_2 \vee X_3)$, $\ldots$, $(X_{3m-2} \vee X_{3m-1} \vee X_{3m})$, trên $3m$ biến mới, và chỉ ra cách thêm $3m$ mệnh đề kích thước $2$ sao cho $4m$ mệnh đề thu được có số lượng nghiệm bằng đúng với bài toán gốc.
- b) Dựng các mệnh đề ba ngôi có nghiệm duy nhất, nhưng không có biến nào xuất hiện quá bốn lần.
- c) Sử dụng (a) và (b) để chứng minh kết quả $N$ biến đã khẳng định ở trên.

**205.** [*26*] Nếu $F$ và $F'$ là các tập mệnh đề, gọi $F \sqcup F'$ là bất kỳ tập nào khác thu được từ $F \cup F'$ bằng cách thay thế một hoặc nhiều mệnh đề $C$ của $F$ bằng $x \vee C$ và một hoặc nhiều mệnh đề $C'$ của $F'$ bằng $\bar{x} \vee C'$, trong đó $x$ là một biến mới. Khi đó $F \sqcup F'$ không thỏa mãn được bất cứ khi nào cả $F$ và $F'$ đều không thỏa mãn được. Ví dụ, nếu $F = \{\epsilon\}$ và $F' = \{1, \bar{1}\}$, thì $F \sqcup F'$ hoặc là $\{2, 1\bar{2}, \bar{1}\bar{2}\}$ hoặc là $\{2, 1, \bar{1}\bar{2}\}$ hoặc là $\{2, 1\bar{2}, \bar{1}\}$.
- a) Dựng $16$ mệnh đề ba ngôi không thỏa mãn được trên $15$ biến, trong đó mỗi biến xuất hiện nhiều nhất bốn lần.
- b) Dựng một bài toán 4SAT không thỏa mãn được trong đó mỗi biến xuất hiện nhiều nhất năm lần.

**206.** [*M22*] Một tập mệnh đề là *không thỏa mãn được tối tiểu* (minimally unsatisfiable) nếu nó không thỏa mãn được, nhưng lại trở nên thỏa mãn được nếu bất kỳ mệnh đề nào bị xóa đi. Chứng minh rằng, nếu $F$ và $F'$ không có biến chung nào, thì $F \sqcup F'$ là không thỏa mãn được tối tiểu khi và chỉ khi $F$ và $F'$ là không thỏa mãn được tối tiểu.

**207.** [*25*] Mỗi một trong các literal $\{1, \bar{1}, 2, \bar{2}, 3, \bar{3}, 4, \bar{4}\}$ xuất hiện đúng ba lần trong tám mệnh đề không thỏa mãn được $(6)$. Hãy dựng một bài toán 3SAT không thỏa mãn được với $15$ biến trong đó mỗi một trong $30$ literal xuất hiện đúng *hai lần*. *Gợi ý:* Xét $\{\bar{1}2, \bar{2}3, \bar{3}1, 123, \bar{1}\bar{2}\bar{3}\}$.

**208.** [*25*] Thông qua các bài tập 204(a) và 207, hãy chứng minh rằng bất kỳ bài toán 3SAT nào cũng có thể được biến đổi thành một tập mệnh đề ba ngôi tương đương trong đó mỗi literal chỉ xuất hiện đúng hai lần.

**209.** [*25*] (C. A. Tovey.) Chứng minh rằng mọi công thức $k$SAT trong đó không có biến nào xuất hiện quá $k$ lần đều thỏa mãn được. (Do đó các giới hạn về số lần xuất hiện trong các bài tập 204–208 không thể hạ thấp hơn được nữa, khi $k = 3$ và $k = 4$.) *Gợi ý:* Sử dụng lý thuyết ghép cặp hai phía.

<!-- [Vol. 4B | Book Page 335 | PDF Page 355] -->
<a id="page-335"></a>

**210.** [*M36*] Nhưng kết quả trong bài tập trước có thể được cải thiện khi $k$ lớn. Hãy sử dụng Bổ đề Cục bộ để chứng minh rằng mọi bài toán 7SAT với nhiều nhất $13$ lần xuất hiện của mỗi biến đều thỏa mãn được.

**211.** [*30*] (R. W. Irving và M. Jerrum, 1994.) Sử dụng bài tập 208 để quy dẫn 3SAT về bài toán tô màu theo danh sách một đồ thị lưới có dạng $K_N \mathbin{\square} K_3$. (Do đó bài toán sau, còn được gọi là *dựng hình chữ nhật Latinh* — latin rectangle construction, là NP-đầy đủ.)

**212.** [*32*] Tiếp tục bài tập trước, ta sẽ quy dẫn việc tô màu lưới theo danh sách về một bài toán thú vị khác được gọi là *dựng hình vuông Latinh bộ phận* (partial latin square construction). Cho ba ma trận nhị phân $n \times n$ $(r_{ik})$, $(c_{jk})$, $(p_{ij})$, nhiệm vụ là dựng một mảng $n \times n$ $(X_{ij})$ sao cho $X_{ij}$ để trống khi $p_{ij} = 0$, ngược lại $X_{ij} = k$ với $k$ nào đó thỏa mãn $r_{ik} = c_{jk} = 1$; hơn nữa các phần tử khác trống phải phân biệt nhau trong mỗi hàng và mỗi cột.
- a) Chứng minh rằng bài toán này đối xứng theo cả ba tọa độ: Nó tương đương với việc dựng một ten-xơ nhị phân $n \times n \times n$ $(x_{ijk})$ sao cho $x_{*jk} = c_{jk}$, $x_{i*k} = r_{ik}$, và $x_{ij*} = p_{ij}$, với $1 \le i, j, k \le n$, trong đó '$*$' ký hiệu việc lấy tổng một chỉ số từ $1$ đến $n$. (Do đó nó còn được biết đến với tên gọi *bài toán bảng ngẫu nhiên nhị phân $n \times n \times n$* — binary $n \times n \times n$ contingency problem, khi biết $n^2$ tổng hàng, $n^2$ tổng cột, và $n^2$ tổng cọc.)
- b) Một điều kiện cần để có nghiệm là $c_{*k} = r_{*k}$, $c_{j*} = p_{*j}$, và $r_{i*} = p_{i*}$. Hãy chỉ ra một ví dụ nhỏ trong đó điều kiện này chưa phải là điều kiện đủ.
- c) Nếu $M < N$, hãy quy dẫn việc tô màu theo danh sách $K_M \mathbin{\square} K_N$ về bài toán tô màu theo danh sách $K_N \mathbin{\square} K_N$.
- d) Cuối cùng, hãy giải thích cách quy dẫn việc tô màu theo danh sách $K_N \mathbin{\square} K_N$ về bài toán dựng một hình vuông Latinh bộ phận $n \times n$, trong đó $n = N + \sum_{I,J} |L(I, J)|$. *Gợi ý:* Thay vì xét các số nguyên $1 \le i, j, k \le n$, hãy cho $i$, $j$, $k$ chạy trên một *tập hợp* gồm $n$ phần tử. Định nghĩa $p_{ij} = 0$ cho hầu hết các giá trị của $i$ và $j$; đồng thời làm cho $r_{ik} = c_{ik}$ với mọi $i$ và $k$.

**► 213.** [*M20*] Kinh nghiệm với việc phân tích các thuật toán sắp xếp trong Chương 5 gợi ý rằng các bài toán tính thỏa mãn được ngẫu nhiên có thể được mô hình hóa đẹp đẽ nếu ta giả sử rằng, trong mỗi một trong số $m$ mệnh đề độc lập, các literal $x_j$ và $\bar{x}_j$ xuất hiện với các xác suất tương ứng là $p$ và $q$, một cách độc lập với $1 \le j \le n$, trong đó $p + q \le 1$. Tại sao đây *không* phải là một mô hình thú vị khi $n \to \infty$, khi $p$ và $q$ là hằng số? *Gợi ý:* Xác suất để $x_1 \ldots x_n = b_1 \ldots b_n$ làm thỏa mãn tất cả các mệnh đề là bao nhiêu, khi $b_1 \ldots b_n$ là một vectơ nhị phân cho trước?

**214.** [*HM38*] Mặc dù mô hình ngẫu nhiên trong bài tập trước không dạy cho chúng ta cách giải các bài toán SAT, nhưng nó lại dẫn đến toán học rất thú vị: Giả sử $0 < p < 1$ và xét hệ thức truy hồi
$$
T_0 = 0; \qquad T_n = n + 2 \sum_{k=0}^{n-1} \binom{n}{k} p^k (1 - p)^{n-k} T_k, \quad \text{với } n > 0.
$$
- a) Tìm một hệ thức hàm được thỏa mãn bởi $T(z) = \sum_{n=0}^\infty T_n z^n / n!$.
- b) Suy ra rằng ta có $T(z) = z e^z \sum_{m=0}^\infty (2p)^m \prod_{k=0}^{m-1} (1 - e^{-p^k (1-p) z})$.
- c) Từ đó, nếu $p \ne 1/2$, ta có thể sử dụng phép biến đổi Mellin (như trong suy dẫn của 5.2.2–(50)) để chứng minh rằng $T_n = C_p n^\alpha \bigl(1 + \delta(n) + O(1/n)\bigr) + n/(1 - 2p)$, trong đó $\alpha = 1/\lg(1/p)$, $C_p$ là một hằng số, và $\delta$ là một "dao động lắc lư" (wobble) nhỏ với $\delta(n) = \delta(pn)$.

**► 215.** [*HM28*] Biên dạng kỳ vọng (expected profile) của cây tìm kiếm là gì khi một thủ tục quay lui đơn giản được sử dụng để tìm tất cả các nghiệm của một bài toán 3SAT ngẫu nhiên với $m$ mệnh đề độc lập trên $n$ biến? (Có một nút ở mức $l$ cho mỗi nghiệm bộ phận $x_1 \ldots x_l$ không mâu thuẫn với bất kỳ mệnh đề nào.) Hãy tính các giá trị này khi $m = 200$ và $n = 50$. Đồng thời ước lượng tổng kích thước cây khi $m = \alpha n$, với $\alpha$ cố định khi $n \to \infty$.

**216.** [*HM38*] (P. W. Purdom, Jr., và C. A. Brown.) Mở rộng bài tập trước cho một kiểu quay lui tinh vi hơn, trong đó tất cả các lựa chọn bị cưỡng bức bởi các mệnh đề đơn vị đều được

<!-- [Vol. 4B | Book Page 336 | PDF Page 356] -->
<a id="page-336"></a>

theo đuổi trước khi thực hiện phân nhánh hai chiều. (Tuy nhiên, "quy tắc literal thuần túy" không được khai thác, bởi vì nó không tìm ra tất cả các nghiệm.) Chứng minh rằng kích thước cây kỳ vọng giảm đi rất nhiều khi $m = 200$ và $n = 50$. (Một cận trên là đủ.)

**217.** [*20*] Đúng hay sai: Nếu $A$ và $B$ là các mệnh đề tùy ý có thể thỏa mãn được đồng thời, và nếu $l$ là một literal bất kỳ, thì mệnh đề $C = (A \cup B) \setminus \{l, \bar{l}\}$ cũng thỏa mãn được. (Ở đây ta đang nghĩ về $A$, $B$, và $C$ như các *tập hợp* gồm các literal, chứ không phải như các phép tuyển của các literal.)

**218.** [*20*] Biểu diễn công thức $(x \vee A) \wedge (\bar{x} \vee B)$ theo toán tử ba ngôi $u \mathbin{?} v \mathbin{:} w$.

**► 219.** [*M20*] Phát biểu một định nghĩa tổng quát cho toán tử hợp giải $C = C' \diamond C''$ sao cho (i) thống nhất với định nghĩa trong phần nội dung chính khi $C' = x \vee A'$ và $C'' = \bar{x} \vee A''$; (ii) áp dụng được cho các mệnh đề *tùy ý* $C'$ và $C''$; (iii) có tính chất là $C' \wedge C''$ kéo theo $C' \diamond C''$.

**220.** [*M24*] Ta nói rằng mệnh đề $C$ *bao hàm* (subsumes) mệnh đề $C'$, viết là $C \subseteq C'$, nếu $C' = \wp$ hoặc nếu $C' \ne \wp$ và mọi literal của $C$ đều xuất hiện trong $C'$.
- a) Đúng hay sai: $C \subseteq C'$ và $C' \subseteq C''$ kéo theo $C \subseteq C''$.
- b) Đúng hay sai: $(C \vee \alpha) \diamond (C' \vee \alpha') \subseteq (C \diamond C') \vee \alpha \vee \alpha'$, với $\diamond$ như trong bài tập 219.
- c) Đúng hay sai: $C' \subseteq C''$ kéo theo $C \diamond C' \subseteq C \diamond C''$.
- d) Ký hiệu $C_1, \ldots, C_m \vdash C$ có nghĩa là tồn tại một xích hợp giải $C_1, \ldots, C_{m+r}$ với $C_{m+r} \subseteq C$, đối với $r \ge 0$ nào đó. Hãy chỉ ra rằng ta có thể có $C_1, \ldots, C_m \vdash C$ mặc dù $C$ không thể thu được từ $\{C_1, \ldots, C_m\}$ bằng các phép hợp giải liên tiếp $(104)$.
- e) Chứng minh rằng nếu $C_1 \subseteq C_1'$, $\ldots$, $C_m \subseteq C_m'$, và $C_1', \ldots, C_m' \vdash C$, thì $C_1, \ldots, C_m \vdash C$.
- f) Hơn nữa $C_1, \ldots, C_m \vdash C$ kéo theo $C_1 \vee \alpha_1, \ldots, C_m \vee \alpha_m \vdash C \vee \alpha_1 \vee \cdots \vee \alpha_m$.

**221.** [*16*] Vẽ cây tìm kiếm tương tự như Hình 81 được duyệt ngầm khi Thuật toán A được áp dụng cho các mệnh đề không thỏa mãn được $\{\bar{1}\bar{2}, 2, \bar{2}\}$. Giải thích tại sao nó *không* tương ứng với một phép bác bỏ bằng hợp giải tương tự như Hình 91.

**222.** [*M30*] (Oliver Kullmann, 2000.) Chứng minh rằng, với mọi mệnh đề $C$ trong một bài toán tính thỏa mãn được $F$, tồn tại một phép tự túc làm thỏa mãn $C$ khi và chỉ khi $C$ không thể được sử dụng làm nhãn của một đỉnh nguồn trong bất kỳ phép bác bỏ bằng hợp giải nào của $F$.

**223.** [*HM40*] Bước X9 suy ra một mệnh đề hai ngôi không thể suy dẫn được bằng hợp giải (xem bài tập 166). Hãy chứng minh rằng, mặc dù vậy, thời gian chạy của Thuật toán L trên đầu vào không thỏa mãn được sẽ không bao giờ nhỏ hơn độ dài của một phép bác bỏ dạng cây ngắn nhất.

**224.** [*M20*] Cho một cây hợp giải bác bỏ các tiên đề $F|\bar{x}$, hãy chỉ ra cách dựng một cây hợp giải có cùng kích thước mà hoặc bác bỏ các tiên đề $F$ hoặc suy dẫn ra mệnh đề $\{x\}$ từ $F$ mà không cần hợp giải trên biến $x$.

**► 225.** [*M31*] (G. S. Tseytin, 1966.) Nếu $T$ là một cây hợp giải bất kỳ bác bỏ một tập tiên đề $F$, hãy chỉ ra cách chuyển đổi nó thành một cây hợp giải *chính quy* (regular resolution tree) $T_r$ bác bỏ $F$, trong đó $T_r$ không lớn hơn $T$.

**226.** [*M20*] Nếu $\alpha$ là một nút trong một cây bác bỏ, gọi $C(\alpha)$ là nhãn của nó, và gọi $\|\alpha\|$ là số lượng lá trong cây con của nó. Chứng minh rằng, khi cho một cây bác bỏ có $N$ lá, Người chứng minh (Prover) có thể tìm thấy một nút với $\|\alpha\| \le N/2^s$ mà phép gán hiện tại làm sai lệch $C(\alpha)$, bất cứ khi nào Người trì hoãn (Delayer) đã ghi được $s$ điểm trong trò chơi Người chứng minh – Người trì hoãn.

**227.** [*M27*] Cho một cây nhị phân mở rộng, bài tập 7.2.1.6–124 giải thích cách gán nhãn mỗi nút bằng số Horton–Strahler của nó. Ví dụ, các nút ở độ sâu $2$ trong Hình 91 được gán nhãn $1$, bởi vì các con của chúng có nhãn $1$ và $0$; gốc được gán nhãn $3$.

Hãy chứng minh rằng điểm số tối đa mà Người trì hoãn có thể đảm bảo, khi chơi trò chơi Người chứng minh – Người trì hoãn cho một tập mệnh đề không thỏa mãn được $F$, bằng với nhãn gốc Horton–Strahler nhỏ nhất có thể trong một phép bác bỏ dạng cây của $F$.

<!-- [Vol. 4B | Book Page 337 | PDF Page 357] -->
<a id="page-337"></a>

**► 228.** [*M21*] Phép bác bỏ của Stålmarck đối với $(99)$–$(101)$ thực ra thu được $\epsilon$ mà không cần sử dụng tất cả các tiên đề! Hãy chỉ ra rằng chỉ cần khoảng $1/3$ số mệnh đề đó là đã đủ cho tính không thỏa mãn được.

**► 229.** [*M21*] Tiếp tục bài tập 228, hãy chứng minh thêm rằng tập mệnh đề $(99)$, $(100')$, $(101)$ là không thỏa mãn được, trong đó $(100')$ ký hiệu $(100)$ bị thu hẹp về các trường hợp $i \le k$ và $j < k$.

**230.** [*M22*] Chứng minh rằng các mệnh đề với $i \ne j$ trong bài tập trước tạo thành một tập không thỏa mãn được *tối tiểu*: Việc loại bỏ bất kỳ một mệnh đề nào trong số chúng đều để lại một phần còn lại thỏa mãn được.

**231.** [*M30*] (Sam Buss.) Bác bỏ các mệnh đề của bài tập 229 bằng một xích hợp giải có độ dài $O(m^3)$. *Gợi ý:* Suy dẫn các mệnh đề $G_{ij} = (x_{ij} \vee x_{i(j+1)} \vee \cdots \vee x_{im})$ với $1 \le i \le j \le m$.

**► 232.** [*M28*] Chứng minh rằng các mệnh đề $\textit{fsnark}(q)$ của bài tập 176 có thể bị bác bỏ bằng hợp giải dạng cây trong $O(q^6)$ bước.

**233.** [*16*] Giải thích tại sao $(105)$ thỏa mãn $(104)$, bằng cách chỉ ra $j(i)$ và $k(i)$ với $9 \le i \le 22$.

**234.** [*20*] Chứng minh rằng Người trì hoãn có thể ghi được ít nhất $m$ điểm trước bất kỳ Người chứng minh nào cố gắng bác bỏ các mệnh đề chuồng bồ câu $(106)$ và $(107)$.

**► 235.** [*30*] Bác bỏ các mệnh đề chuồng bồ câu đó bằng một xích có độ dài $m(m + 3)2^{m-2}$.

**236.** [*48*] Xích trong bài tập trước đã ngắn nhất có thể hay chưa?

**► 237.** [*28*] Chứng minh rằng một số lượng bước đa thức là đủ để bác bỏ các mệnh đề chuồng bồ câu $(106)$, $(107)$, nếu thủ thuật *hợp giải mở rộng* được sử dụng để nối thêm các mệnh đề mới.

**238.** [*HM21*] Hoàn tất chứng minh của Bổ đề B. *Gợi ý:* Làm cho $r \le \rho^{-b}$ khi $W = b$.

**► 239.** [*M21*] Những mệnh đề $\alpha_0$ nào trên $n$ biến làm cho $\|\alpha_0 \vdash \epsilon\|$ lớn nhất có thể?

**► 240.** [*HM23*] Chọn các số nguyên $f_{ij} \in \{1, \ldots, m\}$ ngẫu nhiên đều, với $1 \le i \le 5$ và $0 \le j \le m$, và gọi $G_0$ là đồ thị hai phía có các cạnh $a_j \text{---} b_k$ khi và chỉ khi $k \in \{f_{1j}, \ldots, f_{5j}\}$. Chứng minh rằng $\Pr(G_0 \text{ thỏa mãn điều kiện mở rộng mạnh } (108)) \ge 1/2$.

**241.** [*20*] Chứng minh rằng bất kỳ tập hợp nào gồm nhiều nhất $m/3000$ con chim bồ câu đều có thể được ghép cặp vào các lỗ phân biệt, dưới các ràng buộc chuồng bồ câu thu hẹp $G_0$ của Định lý B.

**242.** [*M20*] Các tiên đề chuồng bồ câu $(106)$ và $(107)$ tương đương với các mệnh đề $(15)$ và $(16)$ phát sinh nếu ta cố tô màu đồ thị đầy đủ $K_{m+1}$ bằng $m$ màu.

Giả sử ta đưa thêm vào các tiên đề tương ứng với $(17)$, cụ thể là
$$
(\bar{x}_{jk} \vee \bar{x}_{jk'}), \qquad \text{với } 0 \le j \le m \text{ và } 1 \le k < k' \le m.
$$
Định lý B có còn đúng nữa không, hay các tiên đề bổ sung này làm giảm bề rộng bác bỏ?

**243.** [*HM31*] (E. Ben-Sasson và A. Wigderson.) Gọi $F$ là một tập hợp gồm $\lfloor \alpha n \rfloor$ mệnh đề 3SAT ngẫu nhiên trên $n$ biến, trong đó $\alpha > 1/e$ là một hằng số cho trước. Với bất kỳ mệnh đề $C$ nào trên các biến đó, định nghĩa $\mu(C) = \min\bigl\{|F'| \bigm| F' \subseteq F \text{ và } F' \vdash C\bigr\}$. Đồng thời gọi $V(F')$ là các biến xuất hiện trong một họ mệnh đề cho trước $F'$.
- a) Chứng minh rằng $|V(F')| \ge |F'|$ a.s., khi $F' \subseteq F$ và $|F'| \le n/(2\alpha e^2)$.
- b) Do đó hoặc $F$ thỏa mãn được hoặc $\mu(\epsilon) > n/(2\alpha e^2)$, a.s.
- c) Đặt $n' = n/(1000000\alpha^4)$, và giả sử rằng $n' \ge 2$. Chứng minh rằng $2|V(F')| - 3|F'| \ge n'/4$ q.s., khi $F' \subseteq F$ và $n'/2 \le |F'| < n'$.
- d) Hệ quả là hoặc $F$ thỏa mãn được hoặc $w(F \vdash \epsilon) \ge n'/4$, a.s.

**244.** [*M20*] Nếu $A$ là một tập hợp các biến, gọi $[A]^0$ hoặc $[A]^1$ là tập hợp tất cả các mệnh đề có thể được tạo thành từ $A$ với một số lượng chẵn hoặc lẻ các literal âm tương ứng; mỗi mệnh đề phải có mặt tất cả các biến. (Ví dụ, $[\{1, 2, 3\}]^1 = \{12\bar{3}, 1\bar{2}3, \bar{1}23, \bar{1}\bar{2}\bar{3}\}$.) Nếu $A$ và $B$ rời nhau, hãy biểu diễn $[A \cup B]^0$ theo các tập hợp $[A]^0$, $[A]^1$, $[B]^0$, $[B]^1$.

<!-- [Vol. 4B | Book Page 338 | PDF Page 358] -->
<a id="page-338"></a>

**► 245.** [*M27*] Gọi $G$ là một đồ thị liên thông có các đỉnh $v \in V$ mỗi đỉnh được gán nhãn $0$ hoặc $1$, trong đó tổng của tất cả các nhãn là một số lẻ. Ta sẽ dựng các mệnh đề trên tập hợp các biến $e_{uv}$, một biến cho mỗi cạnh $u \text{---} v$ trong $G$. Các tiên đề là $\alpha(v) = [E(v)]^{l(v) \oplus 1}$ với mỗi $v \in V$ (xem bài tập 244), trong đó $E(v) = \{e_{uv} \mid u \text{---} v\}$ và $l(v)$ là nhãn của $v$.

Ví dụ, đỉnh $1$ của đồ thị dưới đây được vẽ bằng một chấm đen để chỉ ra rằng $l(1) = 1$, trong khi các đỉnh khác xuất hiện dưới dạng các chấm trắng và được gán nhãn $l(2) = \cdots = l(6) = 0$. Đồ thị và các tiên đề của nó là

![Đồ thị G trên 6 đỉnh với các nhãn cạnh từ a đến h](../../assets/vol4b/ex_07_2_2_2_ex245_graph.png)

$$
\begin{aligned}
\alpha(1) &= \{af, \bar{a}\bar{f}\}, & \alpha(4) &= \{c\bar{d}, \bar{c}d\}, \\
\alpha(2) &= \{ab\bar{g}, a\bar{b}g, \bar{a}bg, \bar{a}\bar{b}\bar{g}\}, & \alpha(5) &= \{de\bar{h}, d\bar{e}h, \bar{d}eh, \bar{d}\bar{e}\bar{h}\}, \\
\alpha(3) &= \{bc\bar{h}, b\bar{c}h, \bar{b}ch, \bar{b}\bar{c}\bar{h}\}, & \alpha(6) &= \{ef\bar{g}, e\bar{f}g, \bar{e}fg, \bar{e}\bar{f}\bar{g}\}.
\end{aligned}
$$

Chú ý rằng, khi $v$ có $d > 0$ láng giềng trong $G$, tập hợp $\alpha(v)$ bao gồm $2^{d-1}$ mệnh đề kích thước $d$. Hơn nữa, các tiên đề của $\alpha(v)$ đều được thỏa mãn khi và chỉ khi
$$
\bigoplus_{e_{uv} \in E(v)} e_{uv} = l(v).
$$
Nếu ta lấy tổng phương trình này trên tất cả các đỉnh $v$, theo mod $2$, ta thu được $0$ ở vế trái, bởi vì mỗi cạnh $e_{uv}$ xuất hiện đúng hai lần (một lần trong $E(u)$ và một lần trong $E(v)$). Nhưng ta lại thu được $1$ ở vế phải. Do đó các mệnh đề $\alpha(G) = \bigcup_v \alpha(v)$ là không thỏa mãn được.
- a) Các tiên đề $\alpha(G)|b$ và $\alpha(G)|\bar{b}$ trong ví dụ này hóa ra lại là $\alpha(G')$ và $\alpha(G'')$, trong đó ![Các đồ thị G' và G'' thu được bằng cách xóa cạnh b](../../assets/vol4b/ex_07_2_2_2_ex245a_graphs.png). Hãy giải thích những gì xảy ra trong trường hợp tổng quát.
- b) Đặt $\mu(C) = \min\bigl\{|V'| \bigm| V' \subseteq V \text{ và } \bigcup_{v \in V'} \alpha(v) \vdash C\bigr\}$, với mọi mệnh đề $C$ có liên quan đến các biến $e_{uv}$. Chứng minh rằng $\mu(C) = 1$ với mọi tiên đề $C \in \alpha(G)$. Giá trị của $\mu(\epsilon)$ là bao nhiêu?
- c) Nếu $V' \subseteq V$, đặt $\partial V' = \{e_{uv} \mid u \in V' \text{ và } v \notin V'\}$. Chứng minh rằng, nếu $\bigcup_{v \in V'} \alpha(v) \vdash C$ và $|V'| = \mu(C)$, mọi biến của $\partial V'$ đều xuất hiện trong $C$.
- d) Một đồ thị Ramanujan bậc ba không hai phía $G$ trên $m$ đỉnh $V$ có ba cạnh $v \text{---} v\rho$, $v \text{---} v\sigma$, $v \text{---} v\tau$ chạm vào mỗi đỉnh, trong đó $\rho$, $\sigma$, và $\tau$ là các hoán vị có các tính chất sau đây: (i) $\rho = \rho^-$ và $\tau = \sigma^-$; (ii) $G$ liên thông; (iii) Nếu $V'$ là một tập con bất kỳ gồm $s$ đỉnh, và nếu có $t$ cạnh nối giữa $V'$ và $V \setminus V'$, thì ta có $s/(s + t) \le (s/m + 8)/9$. Hãy chứng minh rằng $w(\alpha(G) \vdash \epsilon) > m/78$.

**► 246.** [*M28*] (G. S. Tseytin.) Cho một đồ thị có nhãn $G$ với $m$ cạnh, $n$ đỉnh, và $N$ mệnh đề không thỏa mãn được $\alpha(G)$ như trong bài tập trước, hãy giải thích cách bác bỏ các mệnh đề đó bằng $O(mn + N)$ bước hợp giải *mở rộng*.

**247.** [*18*] Áp dụng phép khử biến cho chỉ năm trong sáu mệnh đề $(112)$, bỏ qua `$1\bar{2}$'.

**248.** [*M20*] Nói một cách hình thức, SAT là bài toán tính giá trị của công thức có lượng từ
$$
\exists x_1 \ldots \exists x_{n-1} \exists x_n\, F(x_1, \ldots, x_{n-1}, x_n),
$$
trong đó $F$ là một hàm Boole được cho ở dạng CNF như một phép hội của các mệnh đề. Hãy giải thích cách biến đổi dạng CNF của $F$ thành dạng CNF của $F'$ trong bài toán rút gọn
$$
\exists x_1 \ldots \exists x_{n-1}\, F'(x_1, \ldots, x_{n-1}), \quad F'(x_1, \ldots, x_{n-1}) = F(x_1, \ldots, x_{n-1}, 0) \vee F(x_1, \ldots, x_{n-1}, 1).
$$

**249.** [*18*] Áp dụng Thuật toán I cho $(112)$ bằng cách sử dụng Phương pháp IA của Cook.

**250.** [*25*] Vì các mệnh đề $R'$ trong $(7)$ là thỏa mãn được, Thuật toán I có thể khám phá ra một nghiệm mà không bao giờ cần đi tới bước I4. Tuy nhiên, hãy cố đưa ra các lựa chọn ở các bước I2, I3, và I4 sao cho thuật toán mất nhiều thời gian nhất có thể để khám phá ra một nghiệm.

<!-- [Vol. 4B | Book Page 339 | PDF Page 359] -->
<a id="page-339"></a>

**► 251.** [*30*] Chứng minh rằng Thuật toán I có thể chứng minh tính không thỏa mãn được của các mệnh đề chống phần tử cực đại $(99)$–$(101)$ bằng cách thực hiện $O(m^3)$ phép hợp giải, nếu các lựa chọn có tính thấu thị thích hợp được thực hiện ở các bước I2, I3, và I4.

**252.** [*M26*] Tính không thỏa mãn được của $(99)$–$(101)$ có thể được chứng minh trong thời gian đa thức bằng cách thực hiện lặp đi lặp lại việc khử biến và bao hàm hay không?

**► 253.** [*18*] Hai mệnh đề tiếp theo được học là gì nếu quyết định `$5$' tiếp nối ngay sau $(114)$?

**254.** [*16*] Cho các mệnh đề hai ngôi $\{12, \bar{1}3, \bar{2}\bar{3}, \bar{2}\bar{4}, \bar{3}4\}$, một bộ giải CDCL sẽ học mệnh đề nào đầu tiên nếu nó bắt đầu bằng cách quyết định rằng $1$ là đúng?

**► 255.** [*20*] Dựng một bài toán tính thỏa mãn được với các mệnh đề ba ngôi, mà đối với nó một bộ giải CDCL bắt đầu với các literal quyết định `$1$', `$2$', `$3$' ở các mức $1$, $2$, và $3$ sẽ học mệnh đề `$45$' sau một xung đột ở mức $3$.

**256.** [*20*] Làm thế nào mà mệnh đề `${**}$' trong Bảng 3 lại có thể dễ dàng được học như vậy?

**► 257.** [*30*] (Niklas Sörensson.) Một literal $\bar{l}$ được gọi là *dư thừa* (redundant), đối với một mệnh đề cho trước $c$ và vết (trail) hiện tại, nếu $l$ nằm trong vết và hoặc (i) $l$ được định nghĩa ở mức $0$, hoặc (ii) $l$ không phải là một literal quyết định và mọi literal sai trong lý do của $l$ đều hoặc nằm trong $c$ hoặc (một cách đệ quy) là dư thừa. (Định nghĩa này mạnh hơn các trường hợp đặc biệt mà qua đó $(115)$ rút gọn về $(116)$, bởi vì bản thân $\bar{l}$ không cần phải thuộc về $c$.) Ví dụ, nếu $c = (\bar{l}' \vee \bar{b}_1 \vee \bar{b}_2 \vee \bar{b}_3 \vee \bar{b}_4)$, giả sử lý do của $b_4$ là $(b_4 \vee \bar{b}_1 \vee \bar{a}_1)$, trong đó lý do của $a_1$ là $(a_1 \vee \bar{b}_2 \vee \bar{a}_2)$ và lý do của $a_2$ là $(a_2 \vee \bar{b}_1 \vee \bar{b}_3)$. Khi đó $\bar{b}_4$ là dư thừa, bởi vì $\bar{a}_2$ và $\bar{a}_1$ là dư thừa.
- a) Giả sử $c = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$ là một mệnh đề mới được học. Chứng minh rằng nếu $\bar{b}_j \in c$ là dư thừa, thì một $\bar{b}_i \in c$ nào khác đã trở thành sai ở cùng mức của vết như $\bar{b}_j$.
- b) Thiết kế một thuật toán hiệu quả khám phá tất cả các literal dư thừa $\bar{b}_i$ trong một mệnh đề mới được học cho trước $c = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$. *Gợi ý:* Sử dụng các dấu tem (stamps).

**258.** [*21*] Một literal không phải quyết định $l$ trong vết của Thuật toán C luôn có một lý do $R_l = (l_0 \vee l_1 \vee \cdots \vee l_{k-1})$, trong đó $l_0 = l$ và $\bar{l}_1$, $\ldots$, $\bar{l}_{k-1}$ đứng trước $l$ trong vết. Hơn nữa, thuật toán đã phát hiện ra mệnh đề này trong khi đang nhìn vào danh sách theo dõi của $l_1$. Đúng hay sai: $\bar{l}_2$, $\ldots$, $\bar{l}_{k-1}$ đứng trước $\bar{l}_1$ trong vết. *Gợi ý:* Xét Bảng 3 và phần tiếp theo của nó.

**259.** [*M20*] Liệu $\text{ACT}(j)$ có thể vượt quá $\text{ACT}(k)$ đối với các giá trị của $\rho$ gần $0$ hoặc $1$, nhưng không phải với *mọi* $\rho$ hay không?

**260.** [*18*] Mô tả chi tiết việc thiết lập $\text{MEM}$, các danh sách theo dõi, và vết ở bước C1.

**261.** [*21*] Vòng lặp chính của Thuật toán C là quá trình lan truyền đơn vị của các bước C3 và C4. Hãy mô tả các chi tiết mức thấp của việc điều chỉnh liên kết, v.v., cần được thực hiện trong các bước đó.

**262.** [*20*] Những thao tác mức thấp nào làm nền tảng cho các thay đổi đối với đống (heap) ở các bước C6–C8?

**263.** [*21*] Viết ra đầy đủ các chi tiết tỉ mỉ mà qua đó bước C7 dựng một mệnh đề mới và bước C9 đưa nó vào các cấu trúc dữ liệu của Thuật toán C.

**264.** [*20*] Đề xuất một cách mà qua đó Thuật toán C có thể cho biết tiến độ bằng cách hiển thị các "mã nước đi" tương tự như các mã của các Thuật toán A, B, D, và L. (Xem bài tập 142.)

**265.** [*21*] Mô tả một vài tình huống trong đó các literal được theo dõi $l_0$ và/hoặc $l_1$ của một mệnh đề $c$ thực sự trở thành sai trong quá trình thực thi Thuật toán C.

**266.** [*20*] Để tránh rơi vào lối mòn, các bộ giải CDCL thường được thiết kế để đưa ra các quyết định một cách ngẫu nhiên, với một xác suất nhỏ $p$ (chẳng hạn $p = .02$), thay vì luôn chọn một biến có độ hoạt động cực đại. Chính sách này sẽ làm thay đổi bước C6 như thế nào?

**► 267.** [*25*] Các thực thể của SAT thường chứa rất nhiều mệnh đề hai ngôi, vốn được xử lý hiệu quả bởi vòng lặp lan truyền đơn vị $(62)$ của Thuật toán L nhưng lại không như vậy đối với vòng lặp tương ứng ở bước C3 của Thuật toán C. (Kỹ thuật các literal được theo dõi rất tuyệt vời cho các

<!-- [Vol. 4B | Book Page 340 | PDF Page 360] -->
<a id="page-340"></a>

mệnh đề dài, nhưng lại tương đối cồng kềnh đối với các mệnh đề ngắn.) Những cấu trúc dữ liệu bổ sung nào sẽ làm tăng tốc vòng lặp trong của Thuật toán C, khi các mệnh đề hai ngôi xuất hiện dồi dào?

**268.** [*21*] Khi Thuật toán C làm cho một literal trở thành sai ở mức $0$ của vết, ta có thể loại bỏ nó khỏi tất cả các mệnh đề. Việc cập nhật như vậy có thể mất nhiều thời gian, nếu ta thực hiện nó một cách "sốt sắng" (eagerly); nhưng có một lối thoát lười biếng (lazy): Ta có thể xóa một literal sai vĩnh viễn nếu tình cờ bắt gặp nó ở bước C3 trong khi đang tìm kiếm một literal mới để theo dõi (xem bài tập 261).

Hãy giải thích cách điều chỉnh các quy ước cấu trúc dữ liệu $\text{MEM}$ sao cho các phép xóa như vậy có thể được thực hiện *tại chỗ* (*in situ*), mà không cần sao chép các mệnh đề từ vị trí này sang vị trí khác.

**269.** [*23*] Giả sử Thuật toán C chạm tới một xung đột ở mức $d$ của vết, sau khi đã chọn các literal quyết định $u_1$, $u_2$, $\ldots$, $u_d$. Khi đó "mệnh đề tầm thường" $(\bar{l}' \vee \bar{u}_1 \vee \cdots \vee \bar{u}_{d'})$ phải đúng nếu các mệnh đề đã cho là thỏa mãn được, trong đó $l'$ và $d'$ được định nghĩa ở bước C7.
- a) Chứng minh rằng, nếu ta bắt đầu với mệnh đề $(\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$ thu được ở bước C7 rồi sau đó hợp giải nó bằng cách nào đó với không hoặc nhiều mệnh đề đã biết, ta luôn có thể đi tới một mệnh đề bao hàm mệnh đề tầm thường.
- b) Đôi khi, như trong $(115)$, mệnh đề dự kiến được học ở bước C9 dài hơn nhiều so với mệnh đề tầm thường. Hãy dựng một ví dụ trong đó $d = 3$, $d' = 1$, và $r = 10$, tuy nhiên không có literal nào trong số $\bar{b}_1$, $\ldots$, $\bar{b}_r$ là dư thừa theo nghĩa của bài tập 257.
- c) Đề xuất một cách cải tiến Thuật toán C theo hướng đó.

**270.** [*25*] (*Bao hàm ngay tức thì — On-the-fly subsumption.*) Các mệnh đề trung gian phát sinh ở bước C7, ngay sau khi hợp giải với một lý do $R_l$, thỉnh thoảng lại hóa ra bằng với mệnh đề ngắn hơn $R_l \setminus l$. Trong những trường hợp như vậy ta có một cơ hội để *làm mạnh thêm* mệnh đề đó bằng cách xóa $l$ khỏi nó, nhờ vậy làm cho nó có tiềm năng hữu ích hơn trong tương lai.
- a) Dựng một ví dụ trong đó hai mệnh đề mỗi mệnh đề đều có thể được bao hàm theo cách này trong khi đang giải quyết một xung đột duy nhất. Các mệnh đề được bao hàm đều phải chứa hai literal được gán ở mức hiện tại trong vết, cũng như một literal từ một mức thấp hơn.
- b) Chỉ ra rằng rất dễ nhận biết những cơ hội như vậy, và làm mạnh thêm các mệnh đề như vậy một cách hiệu quả, bằng cách sửa đổi các bước của lời giải 263.

**► 271.** [*25*] Dãy các mệnh đề được học $C_1$, $C_2$, $\ldots$ thường bao gồm những trường hợp trong đó $C_i$ bao hàm mệnh đề đứng ngay trước nó, $C_{i-1}$. Trong những trường hợp như vậy ta cũng nên *loại bỏ* luôn $C_{i-1}$, vốn xuất hiện ở ngay cuối của $\text{MEM}$, và lưu trữ $C_i$ vào vị trí của nó, trừ phi $C_{i-1}$ vẫn đang được sử dụng làm lý do cho một literal nào đó trên vết. (Ví dụ, hơn $8{,}600$ trong số $52{,}000$ mệnh đề thường được học từ $\textit{waerden}(3, 10; 97)$ bởi Thuật toán C có thể được loại bỏ theo cách này. Những phép loại bỏ như vậy khác với các phép bao hàm ngay tức thì được xét trong bài tập 270, bởi vì mệnh đề bị bao hàm $C_{i-1}$ chỉ chứa một literal từ mức xung đột ban đầu của nó; hơn nữa, các mệnh đề được học thường đã được đơn giản hóa đáng kể bởi thủ tục của bài tập 257, trừ phi chúng là tầm thường.)

Hãy thiết kế một cách hiệu quả để phát hiện khi nào $C_{i-1}$ có thể được loại bỏ một cách an toàn.

**272.** [*30*] Thử nghiệm với ý tưởng sau đây: Các mệnh đề của $\textit{waerden}(j, k; n)$ có tính đối xứng dưới phép phản xạ, theo nghĩa là chúng không thay đổi xét trên tổng thể nếu ta thay $x_k$ bằng $x_k^R = x_{n+1-k}$ với $1 \le k \le n$. Do đó, bất cứ khi nào Thuật toán C học một mệnh đề $C = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$, nó cũng có quyền học mệnh đề phản xạ $C^R = (\bar{l}^{\prime R} \vee \bar{b}_1^R \vee \cdots \vee \bar{b}_r^R)$.

**273.** [*27*] Một mệnh đề $C$ được học từ $\textit{waerden}(j, k; n)$ cũng hợp lệ đối với $\textit{waerden}(j, k; n')$ khi $n' > n$; và các mệnh đề $C + i$ thu được bằng cách cộng $i$ vào mỗi literal của $C$, với $1 \le i \le n' - n$, cũng vậy. Ví dụ, sự kiện `$35$' suy ra từ $\textit{waerden}(3, 3; 7)$ cho phép ta thêm các mệnh đề $35$, $46$, $57$ vào $\textit{waerden}(3, 3; 9)$.
- a) Khai thác ý tưởng này để tăng tốc việc tính các số van der Waerden.

<!-- [Vol. 4B | Book Page 341 | PDF Page 361] -->
<a id="page-341"></a>

- b) Giải thích cách áp dụng nó cho cả kiểm chứng mô hình bị chặn.

**274.** [*35*] Thuật toán C gán "lý do" cho một literal $l$ ngay khi nó nhận thấy một mệnh đề cưỡng bức $l$ phải đúng. Về sau, các mệnh đề khác cưỡng bức $l$ thường được bắt gặp trong thực tế; nhưng Thuật toán C phớt lờ chúng, mặc dù một trong số chúng có thể là một "lý do tốt hơn." (Ví dụ, một mệnh đề cưỡng bức khác có thể ngắn hơn đáng kể.) Hãy khảo sát một sửa đổi của Thuật toán C cố gắng cải thiện các lý do của các literal không phải quyết định.

**► 275.** [*22*] Thích nghi Thuật toán C vào bài toán tìm nghiệm nhỏ nhất theo thứ tự từ điển của một bài toán tính thỏa mãn được, bằng cách kết hợp các ý tưởng của bài tập 109.

**276.** [*M15*] Đúng hay sai: Nếu $F$ là một họ mệnh đề và $L$ là một tập hợp gồm các literal phân biệt ngặt, thì $F \wedge L \vdash_1 \epsilon$ khi và chỉ khi $(F|L) \vdash_1 \epsilon$.

**277.** [*M18*] Nếu $(C_1, \ldots, C_t)$ là một chứng chỉ không thỏa mãn được cho $F$, và nếu tất cả các mệnh đề của $F$ đều có độ dài $\ge 2$, hãy chứng minh rằng có một $C_i$ nào đó là một mệnh đề đơn vị.

**278.** [*22*] Tìm một chứng chỉ không thỏa mãn được gồm sáu bước cho $\textit{waerden}(3, 3; 9)$.

**279.** [*M20*] Đúng hay sai: Mọi bài toán 2SAT không thỏa mãn được đều có một chứng chỉ `$(l, \epsilon)$'.

**► 280.** [*M26*] Bài toán $\textit{cook}(j, k)$ bao gồm tất cả $\binom{n}{j}$ mệnh đề dương độ dài $j$ và tất cả $\binom{n}{k}$ mệnh đề âm độ dài $k$ trên $\{1, \ldots, n\}$, trong đó $n = j + k - 1$. Ví dụ, $\textit{cook}(2, 3)$ là
$$
\{12, 13, 14, 23, 24, 34, \bar{1}\bar{2}\bar{3}, \bar{1}\bar{2}\bar{4}, \bar{1}\bar{3}\bar{4}, \bar{2}\bar{3}\bar{4}\}.
$$
- a) Tại sao các mệnh đề này hiển nhiên không thỏa mãn được?
- b) Tìm một chứng chỉ hoàn toàn dương cho $\textit{cook}(j, k)$, có độ dài $\binom{n-1}{j-1}$.
- c) Thực tế hãy chứng minh rằng Thuật toán C luôn học *đúng* $\binom{n-1}{j-1}$ mệnh đề khi nó chứng minh tính không thỏa mãn được của $\textit{cook}(j, k)$, nếu $M_{\text{p}} = M_{\text{f}} = \infty$ (không thanh lọc hay xả).

**281.** [*21*] Dựng một chứng chỉ không thỏa mãn được bác bỏ $(99)$, $(100)$, $(101)$.

**► 282.** [*M33*] Dựng một chứng chỉ không thỏa mãn được cho các mệnh đề $\textit{fsnark}(q)$ của bài tập 176 khi $q \ge 3$ lẻ, sử dụng $O(q)$ mệnh đề, tất cả đều có độ dài $\le 4$. *Gợi ý:* Đưa vào các mệnh đề $(\bar{a}_{j,p} \vee \bar{e}_{j,p})$, $(\bar{a}_{j,p} \vee \bar{f}_{j,p})$, $(\bar{e}_{j,p} \vee \bar{f}_{j,p})$, và $(a_{j,p} \vee e_{j,p} \vee f_{j,p})$ với $1 \le j \le q$, $1 \le p \le 3$.

**283.** [*HM46*] Thuật toán C có giải bài toán snark hoa trong thời gian tuyến tính hay không? Chính xác hơn, gọi $p_q(M)$ là xác suất để thuật toán bác bỏ $\textit{fsnark}(q)$ trong khi thực hiện nhiều nhất $M$ tham chiếu tới $\text{MEM}$. Liệu có tồn tại một hằng số $N$ sao cho $p_q(Nq) > \frac{1}{2}$ với mọi $q$ hay không?

**284.** [*23*] Cho $F$ và $(C_1, \ldots, C_t)$, một chương trình kiểm tra chứng chỉ sẽ kiểm tra điều kiện $(119)$ bằng cách xác minh rằng $F$ và các mệnh đề $C_1$, $\ldots$, $C_{i-1}$ sẽ cưỡng bức ra một xung đột khi chúng được bổ sung thêm các literal đơn vị của $\bar{C}_i$. Trong khi làm việc này, nó có thể đánh dấu mỗi mệnh đề của $F \cup \{C_1, \ldots, C_{i-1}\}$ đã bị rút gọn thành một mệnh đề đơn vị trong suốt quá trình cưỡng bức; khi đó chân lý của $C_i$ không phụ thuộc vào chân lý của bất kỳ mệnh đề nào không được đánh dấu.

Trong thực tế, nhiều mệnh đề của $F$ không bao giờ được đánh dấu cả, do đó $F$ sẽ vẫn không thỏa mãn được ngay cả khi ta lược bỏ chúng. Hơn nữa, nhiều mệnh đề $C_i$ không được đánh dấu trong quá trình xác minh bất kỳ mệnh đề kế tiếp nào của chúng, $\{C_{i+1}, \ldots, C_t\}$; các mệnh đề $C_i$ như vậy không cần phải được xác minh, và ta cũng chẳng cần đánh dấu bất kỳ mệnh đề nào mà chúng phụ thuộc vào.

Do đó ta có thể tiết kiệm công sức bằng cách kiểm tra chứng chỉ theo chiều ngược lại: Bắt đầu bằng cách đánh dấu mệnh đề cuối cùng $C_t$, tức là $\epsilon$ và luôn cần phải được xác minh. Sau đó, với $i = t$, $t - 1$, $\ldots$, chỉ kiểm tra $C_i$ nếu nó đã được đánh dấu.

Các phép lan truyền đơn vị đều có thể được thực hiện mà không cần ghi lại "lý do" $R_l$ đã khiến cho bất kỳ literal $l$ nào bị cưỡng bức. Tuy nhiên, trong thực tế, nhiều literal bị cưỡng bức không thực sự đóng góp vào các xung đột phát sinh, và ta không muốn đánh dấu bất kỳ mệnh đề nào không thực sự liên quan.

Hãy giải thích cách sử dụng các lý do, như trong Thuật toán C, sao cho các mệnh đề chỉ được đánh dấu bởi trình xác minh nếu chúng thực sự tham gia vào chứng minh của một mệnh đề đã được đánh dấu $C_i$.

<!-- [Vol. 4B | Book Page 342 | PDF Page 362] -->
<a id="page-342"></a>

**285.** [*19*] Sử dụng dữ liệu trong Hình 93, phần nội dung chính nhận xét rằng công thức $(124)$ cho ta $j = 95$, $s_j = 3081$, và $m_j = 59$ khi $\alpha = \frac{15}{16}$. Giá trị của $j$, $s_j$, và $m_j$ là bao nhiêu khi (a) $\alpha = \frac{9}{16}$? (b) $\alpha = \frac{1}{2}$? (c) $\alpha = \frac{7}{16}$? Đồng thời hãy so sánh tính hiệu quả của các $\alpha$ khác nhau bằng cách tính số lượng $b_j$ của các mệnh đề "đen" (những mệnh đề có $0 < \text{RANGE}(c) < j$ đã chứng tỏ là hữu ích).

**286.** [*M24*] Lựa chọn chữ-ký-cần-giữ-lại nào trong Hình 93 là *tối ưu*, theo nghĩa là nó cực đại hóa $\sum b_{pq} x_{pq}$ tuân theo các điều kiện $\sum a_{pq} x_{pq} \le 3114$, $x_{pq} \in \{0, 1\}$, và $x_{pq} \ge x_{p'q'}$ với $1 \le p \le p' \le 7$, $0 \le q \le q' \le 8$? Ở đây $a_{pq}$ và $b_{pq}$ là diện tích của các mệnh đề xám và đen có chữ ký $(p, q)$, như được cho bởi các ma trận trong phần nội dung chính. [Đây là một trường hợp đặc biệt của "bài toán cái túi với một thứ tự bộ phận".]

**287.** [*25*] Những thay đổi nào đối với Thuật toán C là cần thiết để làm cho nó thực hiện một "lượt chạy đầy đủ" (full run), rồi sau đó học từ tất cả các xung đột đã phát sinh trong suốt lượt chạy đó?

**288.** [*28*] Trình bày chi tiết việc tính các điểm số $\text{RANGE}$ rồi sau đó nén cơ sở dữ liệu gồm các mệnh đề đã học, trong một vòng thanh lọc (purging).

**289.** [*M20*] Giả sử rằng vòng thanh lọc thứ $k$ bắt đầu với $y_k$ mệnh đề trong bộ nhớ sau khi $k\Delta + \binom{k}{2}\delta$ mệnh đề đã được học, và việc thanh lọc loại bỏ $\frac{1}{2}y_k$ trong số các mệnh đề đó. Hãy tìm một công thức dạng đóng cho $y_k$ như một hàm của $k$.

**290.** [*17*] Giải thích cách tìm $x_k$, biến chưa được gán có độ hoạt động cực đại được sử dụng để xả (flushing) các literal. *Gợi ý:* Nó nằm trong mảng $\text{HEAP}$.

**291.** [*20*] Trong kịch bản giả định của phần nội dung chính về việc xả Bảng 3 lùi về mức $15$, tại sao $49$ sẽ sớm xuất hiện trên vết, thay vì $\overline{49}$?

**292.** [*M21*] $\text{AGILITY}$ có thể lớn đến mức nào sau khi thực hiện lặp đi lặp lại $(127)$?

**293.** [*21*] Trình bày chi tiết việc cập nhật $M_{\text{f}}$ thành $M + \Delta_{\text{f}}$ khi quyết định xem có xả hay không. Đồng thời hãy tính ngưỡng linh hoạt (agility threshold) được chỉ định trong Bảng 4. *Gợi ý:* Xem $(131)$.

**294.** [*HM21*] Với mỗi vectơ nhị phân $\alpha = x_1 x_2 x_3 x_4$, hãy tìm hàm sinh $g_\alpha(z) = \sum_{j=0}^\infty p_{\alpha,j} z^j$, trong đó $p_{\alpha,j}$ là xác suất để Thuật toán P giải được bảy mệnh đề của $(7)$ sau khi thực hiện đúng $j$ lần lật, khi biết các giá trị ban đầu $\alpha$ ở bước P1. Suy ra kỳ vọng và phương sai của số bước cần thiết để tìm ra một nghiệm.

**295.** [*M23*] Thuật toán P thường tìm ra nghiệm nhanh hơn nhiều so với dự đoán của Hệ quả W. Nhưng hãy chỉ ra rằng một số mệnh đề 3SAT sẽ thực sự đòi hỏi $\Omega((4/3)^n)$ phép thử.

**296.** [*HM20*] Hoàn tất chứng minh của Định lý U bằng cách cực đại hóa (xấp xỉ) đại lượng $f(p, q)$ trong $(129)$. *Gợi ý:* Xét $f(p + 1, q)/f(p, q)$.

**► 297.** [*HM26*] (Emo Welzl.) Gọi $G_q(z) = \sum_p C_{p,p+q-1} (z/3)^{p+q} (2z/3)^p$ là hàm sinh cho thời điểm dừng $t = 2p + q$ khi $Y_0 = q$ trong chứng minh của Định lý U.
- a) Tìm một dạng đóng cho $G_q(z)$, sử dụng các công thức từ Mục 7.2.1.6.
- b) Giải thích tại sao $G_q(1)$ nhỏ hơn $1$.
- c) Tính và diễn giải đại lượng $G_q'(1)/G_q(1)$.
- d) Sử dụng bất đẳng thức Markov để chặn xác suất có $Y_t = 0$ với $t \le N$ nào đó.
- e) Chứng minh rằng Hệ quả W suy ra từ phân tích này.

**298.** [*HM22*] Tổng quát hóa Định lý U và Hệ quả W cho trường hợp mỗi mệnh đề có nhiều nhất $k$ literal, trong đó $k \ge 3$.

**299.** [*HM23*] Tiếp tục bài tập trước, hãy khảo sát trường hợp $k = 2$.

**► 300.** [*25*] Sửa đổi Thuật toán P sao cho nó có thể được cài đặt bằng các phép toán thao tác bit, qua đó chạy (chẳng hạn) $64$ phép thử độc lập một cách đồng thời.

**► 301.** [*25*] Thảo luận việc cài đặt hiệu quả thuật toán của bài tập 300 trên `MMIX`.

<!-- [Vol. 4B | Book Page 343 | PDF Page 363] -->
<a id="page-343"></a>

**302.** [*26*] Khai triển mô tả mức cao trong phần nội dung chính của các bước W4 và W5, bằng cách cung cấp các chi tiết mức thấp về những gì máy tính cần thực hiện một cách chính xác.

**303.** [*HM20*] Giải bài tập 294 với Thuật toán W thay cho Thuật toán P.

**304.** [*HM34*] Xét bài toán 2SAT với $n(n - 1)$ mệnh đề $(\bar{x}_j \vee x_k)$ với mọi $j \ne k$. Tìm các hàm sinh cho số lần lật được thực hiện bởi các Thuật toán P và W. *Gợi ý:* Các bài tập 1.2.6–68 và MPR–105 rất hữu ích để tìm các công thức chính xác.

**► 305.** [*HM29*] Thêm một mệnh đề nữa, $(\bar{x}_1 \vee \bar{x}_2)$, vào bài tập trước và tìm các hàm sinh thu được khi $n = 4$. Điều gì xảy ra khi $p = 0$ trong Thuật toán W?

**► 306.** [*HM32*] (Luby, Sinclair, và Zuckerman, 1993.) Xét một "thuật toán Las Vegas" hoặc thành công hoặc thất bại; nó thành công ở bước $t$ với xác suất $p_t$, và thất bại với xác suất $p_\infty < 1$. Đặt $q_t = p_1 + p_2 + \cdots + p_t$ và $E_t = p_1 + 2p_2 + \cdots + t p_t$; đồng thời đặt $E_\infty = \infty$ nếu $p_\infty > 0$, ngược lại $E_\infty = \sum_t t p_t$. (Tổng sau này có thể bằng $\infty$.)
- a) Giả sử ta hủy bỏ thuật toán và khởi động lại nó, bất cứ khi nào $N$ bước đầu tiên chưa thành công. Chứng minh rằng nếu $q_N > 0$, chiến lược này sẽ thành công sau khi thực hiện trung bình $l(N) < \infty$ bước. Giá trị của $l(N)$ là gì?
- b) Tính $l(N)$ khi $p_m = \frac{m}{n}$, $p_\infty = \frac{n-m}{n}$, và $p_t = 0$ trong các trường hợp khác, trong đó $1 \le m \le n$.
- c) Cho phân phối đều, $p_t = \frac{1}{n}$ với $1 \le t \le n$, giá trị của $l(N)$ là gì?
- d) Tìm tất cả các phân phối xác suất sao cho $l(N) = l(1)$ với mọi $N \ge 1$.
- e) Tìm tất cả các phân phối xác suất sao cho $l(N) = l(n)$ với mọi $N \ge n$.
- f) Tìm tất cả các phân phối xác suất sao cho $q_{n+1} = 1$ và $l(n) \le l(n + 1)$.
- g) Tìm tất cả các phân phối xác suất sao cho $q_3 = 1$ và $l(1) < l(3) < l(2)$.
- h) Đặt $l = \inf_{N \ge 1} l(N)$, và gọi $N^*$ là số nguyên dương nhỏ nhất sao cho $l(N^*) = l$, hoặc $\infty$ nếu không tồn tại số nguyên nào như vậy. Chứng minh rằng $N^* = \infty$ kéo theo $l = E_\infty < \infty$.
- i) Tìm $N^*$ cho phân phối xác suất $p_t = [t > n]/\bigl((t - n)(t + 1 - n)\bigr)$, khi biết $n \ge 0$.
- j) Chỉ ra một ví dụ đơn giản về một phân phối xác suất mà đối với nó $N^* = \infty$.
- k) Đặt $L = \min_{t \ge 1} t/q_t$. Chứng minh rằng $l \le L \le 2l - 1$.

**307.** [*HM28*] Tiếp tục bài tập 306, xét một chiến lược tổng quát hơn được xác định bởi một dãy vô hạn các số nguyên dương $(N_1, N_2, \ldots)$: "Đặt $j \leftarrow 0$; sau đó, chừng nào chưa đạt được thành công, đặt $j \leftarrow j + 1$ và chạy thuật toán với tham số ngưỡng cắt $N_j$."
- a) Giải thích cách tính $\text{E}X$, trong đó $X$ là số bước được thực hiện trước khi chiến lược này thành công.
- b) Đặt $T_j = N_1 + \cdots + N_j$. Chứng minh rằng $\text{E}X = \sum_{j=1}^\infty \Pr(T_{j-1} < X \le T_j)\, l(N_j)$, nếu ta có $q_{N_j} > 0$ với mọi $j$.
- c) Hệ quả là chiến lược ổn định $(N^*, N^*, \ldots)$ là tốt nhất: $\text{E}X \ge l(N^*) = l$.
- d) Khi biết $n$, bài tập 306(b) định nghĩa $n$ phân phối xác suất đơn giản $p^{(m)}$ có $l(N^*) = n$, nhưng giá trị của $N^* = m$ lại khác nhau trong mỗi trường hợp. Hãy chứng minh rằng bất kỳ dãy $(N_1, N_2, \ldots)$ nào cũng phải có $\text{E}X > \frac{1}{4}n H_n - \frac{1}{2}n = \frac{1}{4}l H_l - \frac{1}{2}l$ trên ít nhất một trong các phân phối $p^{(m)}$ đó. *Gợi ý:* Xét số $r$ nhỏ nhất sao cho, với mỗi $m$, xác suất để $r$ lượt chạy thử là đủ đạt $\ge \frac{1}{2}$; chỉ ra rằng có $\ge n/(2m)$ phần tử trong $\{N_1, \ldots, N_r\}$ là $\ge m$.

**308.** [*M29*] Bài tập này khám phá dãy "nhân đôi miễn cưỡng" (reluctant doubling) $(130)$.
- a) Số $n$ nhỏ nhất sao cho $S_n = 2^a$ là bao nhiêu, khi biết $a \ge 0$?
- b) Chứng minh rằng $\{n \mid S_n = 1\} = \{2k + 1 - \nu k \mid k \ge 0\}$; suy ra hàm sinh $\sum_n z^n [S_n = 1]$ là tích vô hạn $z(1 + z)(1 + z^3)(1 + z^7)(1 + z^{15})\ldots\,$.
- c) Tìm các biểu thức tương tự cho $\{n \mid S_n = 2^a\}$ và $\sum_n z^n [S_n = 2^a]$.
- d) Đặt $\Sigma(a, b, k) = \sum_{n=1}^{r(a,b,k)} S_n$, trong đó $S_{r(a,b,k)}$ là lần xuất hiện thứ $2^b k$ của $2^a$ trong $\langle S_n \rangle$. Ví dụ, $\Sigma(1, 0, 3) = S_1 + \cdots + S_{10} = 16$. Hãy tính $\Sigma(a, b, 1)$ dưới dạng đóng.
- e) Chứng minh rằng $\Sigma(a, b, k + 1) - \Sigma(a, b, k) \le (a + b + 2k - 1)2^{a+b}$, với mọi $k \ge 1$.
