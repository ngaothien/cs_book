<!-- [Vol. 4B | Book Page 124 | PDF Page 144] -->
<a id="page-124"></a>

Lịch sử của việc giải bài toán XCC rõ ràng vẫn còn đang ở giai đoạn sơ khai, và vẫn còn rất nhiều việc cần phải làm. Chẳng hạn, nhiều ứng dụng sẽ được hưởng lợi từ các cách tốt hơn để chọn một mục (item) nhằm phân nhánh—đặc biệt là ở bước M3 của Thuật toán M, nơi cho đến nay mới chỉ có một vài chiến lược được khám phá. Việc duy trì một "tiêu điểm" (focus) tốt là rất quan trọng; hơn nữa, các kỹ thuật "phân tích nhân tử" (factoring) có thể cắt tỉa đáng kể các nhánh không hiệu quả, như được minh họa chẳng hạn trong bài tập 343.

Thuật toán M xứng đáng được mở rộng thành Thuật toán $\text{M}^\$$, và có lẽ cả để tạo ra đầu ra ZDD. Một sự tổng quát hóa xa hơn nữa sẽ là cho phép mỗi mục của mỗi tùy chọn (option) có một trọng số đi kèm. (Khi đó ma trận liên kết, tương tự như (5), sẽ không chỉ bao gồm các số 0 và 1.)

Do đó chúng ta có thể kỳ vọng sẽ chứng kiến nhiều tiến bộ tiếp nối trong việc giải bài toán XCC.

### BÀI TẬP — Bộ thứ nhất

▶ **1.** *[M25]* Một danh sách liên kết đôi gồm $n$ phần tử, với đầu danh sách tại $0$, bắt đầu với $\texttt{LLINK}(k) = k - 1$ và $\texttt{RLINK}(k - 1) = k$ với $1 \le k \le n$; hơn nữa $\texttt{LLINK}(0) = n$ và $\texttt{RLINK}(n) = 0$, như trong (3). Nhưng sau khi chúng ta dùng phép toán (1) để xóa các phần tử $a_1$, $a_2$, $\dots$, $a_n$, trong đó $a_1 a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$, danh sách sẽ rỗng và các liên kết sẽ bị rối vào nhau như trong (4).
- **a)** Chứng minh rằng các thiết lập cuối cùng của $\texttt{LLINK}$ và $\texttt{RLINK}$ có thể được mô tả theo cây tìm kiếm nhị phân thu được khi các khóa $a_n, \dots, a_2, a_1$ (theo thứ tự ngược lại) được chèn bởi Thuật toán 6.2.2T vào một cây ban đầu rỗng.
- **b)** Ta nói các hoán vị $a_1 a_2 \dots a_n$ và $b_1 b_2 \dots b_n$ là tương đương nếu cả hai đều mang lại cùng các giá trị $\texttt{LLINK}$ và $\texttt{RLINK}$ sau khi xóa. Có bao nhiêu lớp tương đương phân biệt xuất hiện đối với một giá trị $n$ cho trước?
- **c)** Có bao nhiêu lớp tương đương trong số đó chỉ chứa đúng một hoán vị?

**2.** *[M30]* Tiếp tục bài tập 1, ta biết rằng danh sách ban đầu sẽ được khôi phục nếu ta dùng (2) để hoàn tác xóa (undelete) các phần tử $a_n$, $\dots$, $a_2$, $a_1$, đảo ngược thứ tự xóa.
- **a)** Chứng minh rằng nó *cũng* được khôi phục nếu ta dùng thứ tự không đảo ngược $a_1$, $a_2$, $\dots$, $a_n$ (!).
- **b)** Danh sách ban đầu có được khôi phục nếu ta hoàn tác xóa các phần tử theo *bất kỳ* thứ tự nào không?
- **c)** Điều gì sẽ xảy ra nếu ta chỉ xóa $k$ phần tử, giả sử $a_1$, $\dots$, $a_k$, rồi hoàn tác xóa chúng theo đúng thứ tự $a_1$, $\dots$, $a_k$ đó. Danh sách có luôn được khôi phục không?

**3.** *[20]* Một ma trận $m \times n$ cần được phủ chính xác có thể được xem như một hệ gồm $n$ phương trình đồng thời với $m$ ẩn số. Chẳng hạn, (5) tương đương với
$$x_2 + x_4 = x_3 + x_5 = x_1 + x_3 = x_2 + x_4 + x_6 = x_1 + x_6 = x_3 + x_4 = x_2 + x_5 + x_6 = 1,$$
trong đó mỗi $x_k = [\text{chọn hàng } k]$ nhận giá trị $0$ hoặc $1$.
- **a)** Nghiệm tổng quát của bảy phương trình đó là gì?
- **b)** Tại sao cách tiếp cận này đối với các bài toán phủ chính xác hầu như không bao giờ hữu ích trong thực tế?

**4.** *[M20]* Cho một đồ thị $G$, hãy xây dựng một ma trận với một hàng cho mỗi đỉnh $v$ và một cột cho mỗi cạnh $e$, đặt giá trị $[e \text{ chạm } v]$ vào cột $e$ của hàng $v$. Các lớp phủ chính xác của "ma trận liên thuộc" này biểu diễn điều gì?

**5.** *[18]* Trong số rất nhiều bài toán tổ hợp có thể được phát biểu dưới dạng các ma trận 0–1, một số bài toán quan trọng nhất xử lý *các họ tập hợp*: Các cột của ma trận biểu diễn các phần tử của một vũ trụ cho trước, và các hàng biểu diễn các tập con của vũ trụ đó. Bài toán phủ chính xác khi đó là phân hoạch vũ trụ thành các tập con như vậy. Trong các ngữ cảnh hình học, một lớp phủ chính xác thường được gọi là một *lát ghép* (tiling).

<!-- [Vol. 4B | Book Page 125 | PDF Page 145] -->
<a id="page-125"></a>

Một cách tương đương, ta có thể dùng thuật ngữ của siêu đồ thị, nói về các siêu cạnh (các hàng) bao gồm các đỉnh (các cột); khi đó bài toán phủ chính xác là tìm một cặp ghép hoàn hảo, còn gọi là một cách xếp chặt hoàn hảo (perfect packing), cụ thể là một tập hợp các siêu cạnh không giao nhau chạm tới mọi đỉnh.

Các bài toán như vậy nhìn chung có *các bài toán đối ngẫu*, phát sinh khi ta chuyển vị các hàng và các cột của ma trận đầu vào. Bài toán đối ngẫu của bài toán phủ chính xác, theo thuật ngữ siêu đồ thị, là gì?

**6.** *[15]* Nếu một bài toán phủ chính xác có $N$ mục và $M$ tùy chọn, và nếu tổng độ dài của tất cả các tùy chọn là $L$, thì có bao nhiêu nút trong các cấu trúc dữ liệu được sử dụng bởi Thuật toán X?

**7.** *[16]* Tại sao $\texttt{TOP}(23) = -4$ trong Bảng 1? Tại sao $\texttt{DLINK}(23) = 25$?

**8.** *[22]* Hãy thiết kế một thuật toán để thiết lập nội dung bộ nhớ ban đầu của một bài toán phủ chính xác, như Thuật toán X cần và được minh họa trong Bảng 1. Đầu vào cho thuật toán của bạn phải bao gồm một dãy các dòng có định dạng sau:
- Dòng đầu tiên liệt kê tên của tất cả các mục.
- Mỗi dòng còn lại chỉ định các mục của một tùy chọn cụ thể, mỗi dòng một tùy chọn.

**9.** *[18]* Giải thích cách phân nhánh ở bước X3 trên một mục $i$ có $\texttt{LEN}(i)$ đạt giá trị nhỏ nhất. Nếu có nhiều mục cùng có độ dài nhỏ nhất đó, bản thân $i$ cũng phải là nhỏ nhất. (Lựa chọn này thường được gọi là heuristic "giá trị còn lại tối thiểu" — minimum remaining values (MRV).)

**10.** *[20]* Trong một số ứng dụng, heuristic MRV của bài tập 9 dẫn quá trình tìm kiếm đi chệch hướng, bởi vì một số mục sơ cấp có danh sách ngắn nhưng lại truyền tải rất ít thông tin về các lựa chọn đáng mong đợi. Hãy sửa đổi lời giải 9 sao cho một mục $p$ có tên không bắt đầu bằng ký tự '$\texttt{\#}$' sẽ chỉ được chọn nếu $\texttt{LEN}(p) \le 1$ hoặc không còn lựa chọn nào khác tồn tại. (Chiến thuật này được gọi là heuristic "ưu tiên dấu thăng" — sharp preference.)

▶ **11.** *[19]* Hãy chạy nháp bằng tay Thuật toán X, sử dụng bài tập 9 ở bước X3 và đầu vào trong Bảng 1, cho đến khi lần đầu tiên đạt tới bước X7. Nội dung của bộ nhớ tại thời điểm đó là gì?

▶ **12.** *[21]* Hãy thiết kế một thuật toán in ra tùy chọn gắn với một nút $x$ cho trước, sắp thứ tự vòng quanh tùy chọn đó sao cho $\texttt{TOP}(x)$ là mục đầu tiên của nó. Đồng thời in ra vị trí của tùy chọn đó trong danh sách dọc của mục đó. (Chẳng hạn, nếu $x = 21$ trong Bảng 1, thuật toán của bạn phải in ra '$d\ f\ a$' và nêu rằng đó là tùy chọn 2 trên 3 trong danh sách của mục $d$.)

**13.** *[16]* Khi Thuật toán X tìm thấy một nghiệm ở bước X2, làm thế nào ta có thể sử dụng các giá trị của $x_0 x_1 \dots x_{l-1}$ để tìm ra nghiệm đó là gì?

▶ **14.** *[20]* (*Problème des ménages — Bài toán các cặp vợ chồng.*) "Có bao nhiêu cách để $n$ cặp nam-nữ ngồi quanh một bàn tròn, với nam và nữ xen kẽ nhau, và không có cặp vợ chồng nào ngồi cạnh nhau?"
- **a)** Giả sử những người phụ nữ đã ngồi vào chỗ, và gọi các ghế còn trống là $(S_0, S_1, \dots, S_{n-1})$. Gọi $M_j$ là chồng của người phụ nữ ngồi giữa hai ghế $S_j$ và $S_{(j+1)\bmod n}$. Hãy phát biểu bài toán ménage thành một bài toán phủ chính xác với các mục $S_j$ và $M_j$.
- **b)** Áp dụng Thuật toán X để tìm các nghiệm cho $n \le 10$. Cần xấp xỉ bao nhiêu mem cho mỗi nghiệm, khi có và không có heuristic MRV?

**15.** *[20]* Các tùy chọn trong (16) cho chúng ta mỗi nghiệm của bài toán cặp Langford hai lần, bởi vì phép đảo ngược trái-phải của bất kỳ nghiệm nào cũng là một nghiệm. Hãy chứng minh rằng, nếu loại bỏ một vài tùy chọn trong số đó, ta sẽ chỉ nhận được một nửa số nghiệm; các nghiệm còn lại sẽ là ảnh đảo ngược của các nghiệm tìm được.

**16.** *[16]* Các nghiệm của bài toán bốn quân hậu, như được phát biểu trong (23) và (24), là gì? Các nhánh nào được đi theo ở bốn mức trên cùng của cây tìm kiếm của Thuật toán X?

**17.** *[16]* Lặp lại bài tập 16, nhưng coi $a_j$ và $b_j$ là các mục thứ cấp và bỏ qua các tùy chọn bù (slack options) (24). Xét các mục sơ cấp theo thứ tự $r_3, c_3, r_2, c_2, r_4, c_4, r_1, c_1$.

<!-- [Vol. 4B | Book Page 126 | PDF Page 146] -->
<a id="page-126"></a>

**18.** *[10]* Các nghiệm của (6) là gì nếu các mục $e$, $f$, và $g$ là *thứ cấp*?

▶ **19.** *[21]* Hãy sửa đổi Thuật toán X sao cho nó không đòi hỏi sự hiện diện của bất kỳ mục sơ cấp nào trong các tùy chọn. Một nghiệm hợp lệ không được chứa bất kỳ tùy chọn thuần túy thứ cấp nào; nhưng nó phải giao với mọi tùy chọn như vậy. (Chẳng hạn, nếu chỉ có các mục $a$ và $b$ của (6) là sơ cấp, nghiệm hợp lệ duy nhất sẽ là chọn các tùy chọn '$a\ d\ g$' và '$b\ c\ f$'.)

▶ **20.** *[25]* Tổng quát hóa (26) thành một cách sắp thứ tự từng cặp các tùy chọn $(\alpha_0, \dots, \alpha_{m-1}; \beta_0, \dots, \beta_{m-1})$ sử dụng nhiều nhất $\lceil \lg m \rceil$ mục thứ cấp trong số $y_1$, $\dots$, $y_{m-1}$ ở mỗi tùy chọn. *Gợi ý:* Hãy nghĩ đến ký hiệu nhị phân, và sử dụng $y_j$ nhiều nhất $2^{\rho j}$ lần bên trong mỗi họ $\alpha$ và $\beta$.

**21.** *[22]* Mở rộng bài tập 20 cho việc sắp thứ tự bộ $k$ của $km$ tùy chọn $\alpha_j^i$, với $1 \le i \le k$ và $0 \le j < m$. Các nghiệm phải có dạng $(\alpha_{j_1}^1, \dots, \alpha_{j_k}^k)$ với $0 \le j_1 \le \dots \le j_k < m$. Một lần nữa, chỉ được có nhiều nhất $\lceil \lg m \rceil$ mục thứ cấp trong mỗi tùy chọn.

▶ **22.** *[28]* Hầu hết các nghiệm của bài toán $n$ quân hậu đều không đối xứng, do đó chúng dẫn đến bảy nghiệm khác khi được xoay và/hoặc lấy đối xứng gương. Trong mỗi trường hợp sau đây, hãy sử dụng mã hóa từng cặp (pairwise encoding) để giảm số lượng nghiệm đi một hệ số 8.
- **a)** Không có quân hậu nào nằm trên cả hai đường chéo chính, và $n$ lẻ.
- **b)** Chỉ có một trong hai đường chéo chính chứa một quân hậu.
- **c)** Có hai quân hậu nằm trên hai đường chéo chính.

![Exercise 22 queen configurations in diagonals](../../assets/vol4b/ex_7_2_2_1_22.png)

**23.** *[28]* Hãy sử dụng mã hóa từng cặp để giảm số lượng nghiệm đi *xấp xỉ* một hệ số 8 trong các trường hợp còn lại chưa được xét ở bài tập 22:
- **a)** Không có quân hậu nào nằm trên cả hai đường chéo chính, và $n$ chẵn.
- **b)** Có một quân hậu nằm ở tâm bàn cờ, và $n$ lẻ.

**24.** *[20]* Bằng Thuật toán X, hãy tìm tất cả các nghiệm của bài toán $n$ quân hậu không thay đổi khi được xoay một góc (a) $180^\circ$; (b) $90^\circ$.

**25.** *[20]* Bằng cách thiết lập một bài toán phủ chính xác và giải nó bằng Thuật toán X, hãy chứng minh rằng đồ thị quân hậu $Q_8$ (bài tập 7.1.4–241) không thể tô được bằng tám màu.

**26.** *[21]* Có bao nhiêu cách tô màu đồ thị quân hậu $Q_8$ theo kiểu "cân bằng", sử dụng tám quân hậu màu 0 và bảy quân hậu cho mỗi màu từ 1 đến 8?

**27.** *[22]* Hãy đưa các mục thứ cấp một cách khéo léo vào các tùy chọn (16), sao cho chỉ thu được các nghiệm *phẳng* (planar) cho bài toán Langford. (Xem bài tập 7–8.)

**28.** *[M22]* Với những số nguyên $c_0$, $t_0$, $c_1$, $t_1$, $\dots$, $c_l$, $t_l$ nào thỏa mãn $1 \le c_j \le t_j$ thì công thức (27) trong chính văn cho tỷ lệ hoàn thành ước tính sẽ nhận giá trị (a) $1/2$? (b) $1/3$?

▶ **29.** *[26]* Cho $T$ là một cây bất kỳ. Hãy xây dựng ma trận 0–1 của một bài toán phủ chính xác vô nghiệm mà có $T$ là cây quay lui được duyệt bởi Thuật toán X với heuristic MRV. (Một mục *duy nhất* phải có giá trị $\texttt{LEN}$ nhỏ nhất mỗi khi gặp bước X3.) Hãy minh họa cách xây dựng của bạn khi $T =$ ![Tree T](../../assets/vol4b/ex_7_2_2_1_29_tree.png).

**30.** *[25]* Tiếp tục bài tập 29, cho $T$ là một cây trong đó một số lá nhất định đã được phân biệt với các lá khác và được chỉ định là "các nghiệm". Liệu tất cả các cây như vậy có thể xuất hiện làm cây quay lui trong Thuật toán X không?

**31.** *[M21]* Thời gian chạy của Thuật toán X phụ thuộc vào thứ tự của các mục sơ cấp trong danh sách hoạt động, cũng như vào thứ tự của các tùy chọn trong từng danh sách mục riêng lẻ. Hãy giải thích cách *ngẫu nhiên hóa* thuật toán sao cho (a) mọi danh sách mục đều có thứ tự ngẫu nhiên sau bước X1; (b) bước X3 chọn ngẫu nhiên trong số các mục có $\texttt{LEN}$ nhỏ nhất.

**32.** *[M21]* Nghiệm của một bài toán phủ chính xác có $M$ tùy chọn có thể được xem như một vectơ nhị phân $x = x_1 \dots x_M$, với $x_k = [\text{chọn tùy chọn } k]$. *Khoảng cách* giữa hai

<!-- [Vol. 4B | Book Page 127 | PDF Page 147] -->
<a id="page-127"></a>

nghiệm $x$ và $x'$ khi đó có thể được định nghĩa là khoảng cách Hamming $d(x, x') = \nu(x \oplus x')$, tức là số vị trí mà $x$ và $x'$ khác nhau. *Độ đa dạng* (diversity) của bài toán là khoảng cách nhỏ nhất giữa hai nghiệm của nó. (Nếu có nhiều nhất một nghiệm, độ đa dạng là $\infty$.)
- **a)** Có thể có độ đa dạng bằng 1 không?
- **b)** Có thể có độ đa dạng bằng 2 không?
- **c)** Có thể có độ đa dạng bằng 3 không?
- **d)** Chứng minh rằng khoảng cách giữa các nghiệm của một bài toán phủ chính xác *đồng nhất* (uniform)—tức là bài toán có cùng số lượng mục trong mỗi tùy chọn—luôn là một số chẵn.
- **e)** Hầu hết các bài toán phủ chính xác phát sinh trong các ứng dụng ít nhất đều là *tựa đồng nhất* (quasi-uniform), theo nghĩa là chúng có một tập con khác rỗng các mục sơ cấp sao cho bài toán là đồng nhất khi thu hẹp về chỉ những mục đó. (Chẳng hạn, mọi bài toán xếp hình polyomino hoặc polycube đều là tựa đồng nhất, bởi vì mỗi tùy chọn chỉ định đúng một tên mảnh ghép.) Các bài toán như vậy có thể có khoảng cách lẻ không?

**33.** *[M16]* Cho một bài toán phủ chính xác, được xác định bởi một ma trận 0–1 $A$, hãy xây dựng một bài toán phủ chính xác $A'$ có nhiều hơn $A$ đúng một nghiệm. [Hệ quả là việc xác định xem một bài toán phủ chính xác đã có ít nhất một nghiệm liệu có nhiều hơn một nghiệm hay không là NP-khó.] Giả sử rằng $A$ không chứa hàng nào toàn số 0.

**34.** *[M25]* Cho một bài toán phủ chính xác $A$ như trong bài tập 33, hãy xây dựng một bài toán phủ chính xác $A'$ sao cho (i) $A'$ có nhiều nhất ba số 1 trên mỗi cột; (ii) $A'$ và $A$ có cùng số lượng nghiệm như nhau.

**35.** *[M21]* Tiếp tục bài tập 34, hãy xây dựng $A'$ có *đúng* ba số 1 trên mỗi cột.

▶ **36.** *[25]* Gọi $i_k = \texttt{TOP}(x_k)$ là mục mà trên đó việc phân nhánh diễn ra ở mức $k$ trong Thuật toán X. Hãy sửa đổi thuật toán đó sao cho nó tìm ra nghiệm mà $i_0 x_0 i_1 x_1 i_2 x_2 \dots$ là *nhỏ nhất* theo thứ tự từ điển. (Rất dễ làm điều này bằng cách đơn giản đặt $i \leftarrow \texttt{RLINK}(0)$ ở bước X3. Nhưng có một cách nhanh hơn nhiều, bằng cách sử dụng heuristic MRV trong hầu hết thời gian.)

Nghiệm đầu tiên theo thứ tự từ điển của bài toán 32 quân hậu là gì?

**37.** *[M46]* (N. J. A. Sloane, 2016.) Gọi $\langle q_n \rangle$ là nghiệm nhỏ nhất theo thứ tự từ điển của bài toán $\infty$ quân hậu. (Dãy này bắt đầu bằng
$$1, 3, 5, 2, 4, 9, 11, 13, 15, 6, 8, 19, 7, 22, 10, 25, 27, 29, 31, 12, 14, 35, 37, 39, 41, 16, 18, 45, \dots,$$
và rõ ràng có những quy luật và sự bất quy tắc kỳ lạ.)
- **a)** Chứng minh rằng mọi số nguyên dương đều xuất hiện trong dãy.
- **b)** Chứng minh rằng $q_n$ bằng hoặc $n\phi + O(1)$ hoặc $n/\phi + O(1)$.

▶ **38.** *[M25]* Hãy nghĩ ra một cách hiệu quả để tính dãy $\langle q_n \rangle$ của bài tập 37.

▶ **39.** *[M21]* Hãy thử nghiệm với các bài toán phủ chính xác được định nghĩa bởi $m$ tùy chọn *ngẫu nhiên* trên $n$ mục. (Mỗi tùy chọn được sinh độc lập, cho phép lặp lại.)
- **a)** Sử dụng một xác suất cố định $p$ để mục $i$ được đưa vào bất kỳ tùy chọn cho trước nào.
- **b)** Cho mỗi tùy chọn là một mẫu ngẫu nhiên gồm $r$ mục phân biệt.

▶ **40.** *[21]* Nếu ta chỉ đơn thuần muốn đếm số lượng nghiệm của một bài toán phủ chính xác mà không thực sự xây dựng chúng, thì một cách tiếp cận hoàn toàn khác dựa trên thao tác từng bit thay vì xử lý danh sách đôi khi lại hữu ích.

Thuật toán ngây thơ sau đây minh họa ý tưởng đó: Ta được cho một ma trận $m \times n$ gồm các số 0 và 1, được biểu diễn dưới dạng các vectơ $n$-bit $r_1$, $\dots$, $r_m$. Thuật toán làm việc với một cơ sở dữ liệu (có khả năng khổng lồ) gồm các cặp $(s_j, c_j)$, trong đó $s_j$ là một số $n$-bit biểu diễn một tập các mục, và $c_j$ là một số nguyên dương biểu diễn số cách phủ chính xác tập đó. Gọi $p$ là mặt nạ $n$-bit biểu diễn các mục sơ cấp.

<!-- [Vol. 4B | Book Page 128 | PDF Page 148] -->
<a id="page-128"></a>

- **N1.** [Khởi tạo.] Đặt $N \leftarrow 1$, $s_1 \leftarrow 0$, $c_1 \leftarrow 1$, $k \leftarrow 1$.
- **N2.** [Xong chưa?] Nếu $k > m$, kết thúc; câu trả lời là $\sum_{j=1}^N c_j [s_j \mathbin{\&} p = p]$.
- **N3.** [Nối thêm $r_k$ ở nơi có thể.] Đặt $t \leftarrow r_k$. Với $N \ge j \ge 1$, nếu $s_j \mathbin{\&} t = 0$, chèn $(s_j + t, c_j)$ vào cơ sở dữ liệu (xem bên dưới).
- **N4.** [Lặp theo $k$.] Đặt $k \leftarrow k + 1$ và quay lại N2. $\blacksquare$

Để chèn $(s, c)$ có hai trường hợp: Nếu $s = s_i$ với một $(s_i, c_i)$ nào đó đã có mặt, ta chỉ việc đặt $c_i \leftarrow c_i + c$. Ngược lại ta đặt $N \leftarrow N + 1$, $s_N \leftarrow s$, $c_N \leftarrow c$.

Hãy chứng minh rằng thuật toán này có thể được cải tiến đáng kể bằng cách sử dụng mẹo sau: Đặt $u_k \leftarrow r_k \mathbin{\&} \bar{f}_k$, trong đó $f_k = r_{k+1} \mathbin{|} \dots \mathbin{|} r_m$ là phép OR từng bit của tất cả các hàng tương lai. Nếu $u_k \ne 0$, ta có thể loại bỏ bất kỳ mục nhập nào khỏi cơ sở dữ liệu mà $s_j$ không chứa $u_k \mathbin{\&} p$. Ta cũng có thể khai thác các mục không sơ cấp của $u_k$ để nén cơ sở dữ liệu hơn nữa.

**41.** *[25]* Hãy cài đặt thuật toán cải tiến của bài tập trước, và so sánh thời gian chạy của nó với thời gian chạy của Thuật toán X khi áp dụng cho bài toán $n$ quân hậu.

**42.** *[M21]* Giải thích làm thế nào phương pháp của bài tập 40 có thể được mở rộng để đưa ra các biểu diễn của tất cả các nghiệm, thay vì chỉ đếm chúng.

**43.** *[M20]* Đưa ra các công thức cho các phần tử $a_{ij}$, $b_{ij}$, $c_{ij}$ của các hình vuông sudoku trong (28).

**44.** *[M04]* Liệu các gợi ý (clues) của một câu đố sudoku có thể là 33 chữ số đầu tiên của số $\pi$ không? (Xem (29a).)

**45.** *[14]* Liệt kê dãy các nước đi đơn trần (naked single) mà nhờ đó Thuật toán X băng băng đi tới lời giải của (29a). (Nếu có nhiều $p_{ij}$ như vậy khả dĩ, hãy chọn $ij$ nhỏ nhất ở mỗi bước.)

**46.** *[19]* Liệt kê tất cả các nước đi sudoku đơn *ẩn* (hidden single) hiện có trong bảng (31).

**47.** *[19]* Những đơn ẩn nào hiện có trong (32), sau khi '$\texttt{3}$' được đặt vào ô $(2, 3)$?

▶ **48.** *[24]* Bảng (33) về bản chất biểu diễn các hàng theo các cột. Hãy chỉ ra rằng cùng dữ liệu đó có thể được biểu diễn dưới dạng hoặc (a) các hàng theo các giá trị; hoặc (b) các giá trị theo các cột.

▶ **49.** *[24]* Bất kỳ nghiệm nào của một bài toán phủ chính xác cũng sẽ giải được các bài toán con "nới lỏng" (relaxed) thu được bằng cách loại bỏ một số mục. Chẳng hạn, ta có thể nới lỏng một bài toán sudoku (30) bằng cách loại bỏ tất cả các mục $c_{jk}$ và $b_{xk}$, cũng như $r_{ik}$ với $i \ne i_0$. Khi đó ta còn lại một bài toán con trong đó mỗi tùy chọn chỉ chứa đúng hai mục, '$p_{i_0 j}\ r_{i_0 k}$', đối với những cặp $(j, k)$ nhất định. Nói cách khác, ta còn lại một bài toán ghép cặp 2D.

Xét đồ thị hai phía có cạnh $u_j \text{ --- } v_k$ bất cứ khi nào một tùy chọn sudoku chứa '$p_{i_0 j}\ r_{i_0 k}$'. Chẳng hạn, đồ thị cho $i_0 = 4$ trong (33) được minh họa dưới đây. Một cặp ghép hoàn hảo của đồ thị này phải nối $u_3$ và $u_8$ tới hoặc $v_7$ hoặc $v_1$, do đó các cạnh từ những đỉnh $u$ khác tới các đỉnh $v$ đó có thể bị xóa; đó được gọi là một "cặp trần" (naked pair) trên hàng $i_0$. Một cách đối ngẫu, $v_5$ và $v_8$ phải được ghép với hoặc $u_2$ hoặc $u_7$, do đó các cạnh từ những đỉnh $v$ khác tới các đỉnh $u$ đó có thể bị xóa; đó được gọi là một "cặp ẩn" (hidden pair) trên hàng $i_0$.

![Exercise 49 bipartite graph for naked and hidden pairs](../../assets/vol4b/ex_7_2_2_1_49.png)

Tổng quát, $q$ đỉnh trong số các $u$ tạo thành một *bộ $q$ trần* (naked $q$-tuple) nếu các đỉnh kề của chúng chỉ bao gồm $q$ đỉnh trong số các $v$; và $q$ đỉnh trong số các $v$ tạo thành một *bộ $q$ ẩn* (hidden $q$-tuple) nếu các đỉnh kề của chúng chỉ bao gồm $q$ đỉnh trong số các $u$.
- **a)** Các định nghĩa này đã được đưa ra cho các hàng. Hãy chỉ ra rằng các bộ $q$ trần và ẩn có thể được định nghĩa tương tự cho (i) các cột, (ii) các khối hộp (boxes).
- **b)** Chứng minh rằng nếu đồ thị hai phía có $r$ đỉnh ở mỗi phần, thì nó có một bộ $q$ ẩn khi và chỉ khi nó có một bộ $(r - q)$ trần.
- **c)** Tìm tất cả các bộ $q$ trần và ẩn của (33). Chúng loại trừ những tùy chọn nào?
- **d)** Xét việc xóa các mục $p_{ij}$ và $b_{xk}$, cũng như tất cả $r_{ik}$ và $c_{jk}$ với $k \ne k_0$. Điều này có dẫn đến những phép rút gọn thêm nữa cho (33) không?

**50.** *[20]* Có bao nhiêu câu đố 17 gợi ý giải được duy nhất chứa 16 gợi ý của (29c)?

<!-- [Vol. 4B | Book Page 129 | PDF Page 149] -->
<a id="page-129"></a>

**51.** *[22]* Có bao nhiêu cách hoàn thành (29c) sao cho mỗi hàng, mỗi cột, và mỗi khối hộp đều chứa một hoán vị của đa tập hợp $\{1, 2, 3, 4, 5, 6, 7, 7, 9\}$?

**52.** *[40]* Hãy thử tìm một câu đố sudoku khó nhất có thể đối với Thuật toán X.

**53.** *[M26]* Những người mới bắt đầu chơi sudoku có thể muốn làm quen trên một biến thể thu nhỏ gọi là *shidoku*, gồm các hình vuông $4 \times 4$ được chia thành bốn khối hộp $2 \times 2$.
- **a)** Chứng minh rằng mọi bài toán shidoku giải được duy nhất đều có ít nhất bốn gợi ý.
- **b)** Hai bài toán shidoku là tương đương nếu ta có thể biến đổi từ bài toán này sang bài toán kia bằng cách hoán vị các hàng và các cột sao cho các khối hộp được bảo toàn, và/hoặc xoay $90^\circ$, và/hoặc hoán vị các con số. Hãy chứng minh rằng có đúng 13 bài toán shidoku 4 gợi ý thực chất khác nhau có nghiệm duy nhất.

▶ **54.** *[35]* (*Các gợi ý tối tiểu.*) Câu đố (29a) chứa nhiều gợi ý hơn mức cần thiết để làm cho nghiệm sudoku là duy nhất. (Chẳng hạn, cặp '$\texttt{95}$' cuối cùng có thể được bỏ đi.) Hãy tìm tất cả các tập con $X$ của 32 gợi ý đó sao cho (i) nghiệm là duy nhất khi biết $X$; nhưng đồng thời (ii) với mọi $x \in X$, nghiệm *không* còn duy nhất khi chỉ biết $X \setminus x$.

**55.** *[34]* (G. McGuire.) Chứng minh rằng cần ít nhất 18 gợi ý trong bất kỳ câu đố sudoku nào có đáp án duy nhất là (28a). Đồng thời hãy tìm 18 gợi ý thỏa mãn điều đó. *Gợi ý:* Ít nhất hai trong chín lần xuất hiện của $\{1, 4, 7\}$ ở ba hàng trên cùng phải nằm trong số các gợi ý.

Tương tự, hãy tìm một tập gợi ý nhỏ nhất có thể có đáp án duy nhất là (28b).

**56.** *[47]* Số lượng gợi ý lớn nhất trong một câu đố sudoku tối tiểu là bao nhiêu?

**57.** *[22]* Mọi nghiệm sudoku đều có nhiều nhất 27 bộ ba ngang và 27 bộ ba dọc, cụ thể là các tập 3 chữ số xuất hiện trong một hàng đơn lẻ hoặc một cột đơn lẻ của một khối hộp. Chẳng hạn, (28a) có chín bộ ba ngang $\{1, 2, 3\}$, $\{2, 3, 4\}$, $\dots$, $\{9, 1, 2\}$ và ba bộ ba dọc $\{1, 4, 7\}$, $\{2, 5, 8\}$, $\{3, 6, 9\}$; (28b) chỉ có ba bộ mỗi loại. Nghiệm của (29a) có 26 bộ ba ngang và 23 bộ ba dọc; $\{3, 6, 8\}$ xuất hiện một lần theo chiều ngang, hai lần theo chiều dọc.

Gọi $T$ là 27 bộ ba $\{\{\texttt{A}, \texttt{B}, \texttt{C}\} \mid \texttt{A} \in \{1, 2, 3\}, \texttt{B} \in \{4, 5, 6\}, \texttt{C} \in \{7, 8, 9\}\}$. Hãy tìm tất cả các nghiệm sudoku có các bộ ba ngang và các bộ ba dọc đều bằng $T$.

▶ **58.** *[22]* (A. Thoen và A. van de Wetering, 2019.) Tìm tất cả các nghiệm sudoku mà các số 1, 2, $\dots$, 7 cũng đồng thời giải bài toán chín quân hậu.

**59.** *[20]* Giải các câu đố sudoku ghép hình (jigsaw sudokus) trong (34). Cây tìm kiếm của Thuật toán X lớn cỡ nào?

**60.** *[20]* (*The Puzzlium Sudoku ABC.*) Hãy hoàn thành các khối hộp hình hexomino sau:

![Exercise 60 hexomino-shaped boxes](../../assets/vol4b/ex_7_2_2_1_60.png)

**61.** *[21]* Hãy biến thiết kế gerechte $5 \times 5$ của Behrens (35a) thành một câu đố sudoku ghép hình, bằng cách xóa tất cả trừ năm trong số 25 phần tử của nó.

▶ **62.** *[34]* Với $n \le 7$, hãy sinh tất cả các cách xếp chặt một hình vuông $n \times n$ bằng $n$ hình $n$-omino không thẳng. (Đây là các cách bố trí khả dĩ của các khối hộp trong một sudoku ghép hình vuông.) Có bao nhiêu cách trong số đó là đối xứng? *Gợi ý:* Xem bài tập 7.2.2–76.

**63.** *[29]* Có bao nhiêu cách khác nhau để mảng $9 \times 9$ của Behrens (35c) có thể được xem là một hình vuông Latinh gerechte? (Nói cách khác, có bao nhiêu cách phân rã hình vuông đó thành chín khối hộp kích thước 9 có đầy đủ một "cầu vồng" $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ trong mỗi khối hộp? Không có khối hộp nào được phép chỉ đơn giản là toàn bộ một hàng hoặc toàn bộ một cột.)

<!-- [Vol. 4B | Book Page 130 | PDF Page 150] -->
<a id="page-130"></a>

**64.** *[23]* (*Sudoku ghép hình không gợi ý — Clueless jigsaw sudoku.*) Một câu đố sudoku ghép hình có thể được gọi là "không gợi ý" nếu nghiệm của nó được xác định duy nhất bởi các phần tử trong một hàng hoặc một cột đơn lẻ, bởi vì các gợi ý như vậy chỉ đơn thuần gán tên cho $n$ ký hiệu riêng biệt xuất hiện. Chẳng hạn, câu đố đầu tiên thuộc loại này được công bố, do Oriel Maxime khám phá vào năm 2000, được hiển thị ở đây.
- **a)** Tìm tất cả các câu đố sudoku ghép hình không gợi ý có cấp $n \le 6$.
- **b)** Chứng minh rằng các câu đố như vậy tồn tại ở mọi cấp $n \ge 4$.

![Exercise 64 clueless jigsaw sudoku](../../assets/vol4b/ex_7_2_2_1_64.png)

**65.** *[24]* Tìm các nghiệm duy nhất cho các ví dụ về sudoku ghép hình sau đây:

![Exercise 65 jigsaw sudoku examples](../../assets/vol4b/ex_7_2_2_1_65.png)

▶ **66.** *[30]* Hãy sắp xếp các bộ chín tấm thẻ sau đây thành một mảng $3 \times 3$ sao cho chúng xác định một bài toán sudoku có nghiệm duy nhất. (Không xoay các tấm thẻ.)

![Exercise 66 nine cards in a 3x3 array](../../assets/vol4b/ex_7_2_2_1_66.png)

▶ **67.** *[22]* *Hypersudoku* mở rộng sudoku thông thường bằng cách thêm bốn khối hộp (được tô bóng) nữa mà trong đó một "cầu vồng" đầy đủ $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ bắt buộc phải xuất hiện:

![Exercise 67 hypersudoku puzzles](../../assets/vol4b/ex_7_2_2_1_67.png)

(Những câu đố như vậy, được P. Ritmeester giới thiệu vào năm 2005, được đăng tải trên nhiều tờ báo.)
- **a)** Chứng minh rằng một nghiệm hypersudoku thực chất có tới 18 khối hộp cầu vồng, chứ không chỉ 13.
- **b)** Sử dụng nhận xét đó để giải các câu đố hypersudoku một cách hiệu quả bằng cách mở rộng (30).
- **c)** Nhận xét đó giúp ích bao nhiêu khi giải (i) và (ii)?
- **d)** Đúng hay sai: Một nghiệm hypersudoku vẫn là một nghiệm hypersudoku nếu bốn khối $4 \times 4$ chạm vào bốn góc của nó được xoay đồng thời $180^\circ$, trong khi cũng lật các nửa hàng ở giữa và nửa cột ở giữa (giữ nguyên ô tâm).

**68.** *[28]* Một polyomino được gọi là *lồi* (convex) nếu nó chứa tất cả các ô nằm giữa bất kỳ hai ô nào của nó nằm trên cùng một hàng hoặc cùng một cột. (Điều này xảy ra khi và chỉ khi nó có cùng chu vi với hình chữ nhật bao nhỏ nhất của nó, bởi vì mỗi hàng và cột đóng góp 2.) Chẳng hạn, tất cả các pentomino (36) đều lồi, ngoại trừ hình 'U'.
- **a)** Sinh tất cả các cách xếp chặt $n$ hình $n$-omino lồi vào một hộp $n \times n$, với $n \le 7$.
- **b)** Có bao nhiêu cách xếp chặt chín nonomino lồi vào một hộp $9 \times 9$, khi mỗi hình trong số chúng đủ nhỏ để nằm vừa trong một ô $4 \times 4$? (Hãy xét cả các phép đối xứng.)

<!-- [Vol. 4B | Book Page 131 | PDF Page 151] -->
<a id="page-131"></a>

▶ **69.** *[30]* Sơ đồ (i) dưới đây cho thấy 81 cộng đồng của xứ Bitland, và chín khu vực bầu cử của họ. Cử tri trong mỗi cộng đồng hoặc theo phái Đầu-To ($\texttt{B}$ — Big-Endian) hoặc theo phái Đầu-Nhỏ ($\texttt{L}$ — Little-Endian). Mỗi khu vực có một đại biểu trong quốc hội của Bitland, dựa trên biểu quyết theo đa số.

Hãy để ý rằng có năm $\texttt{L}$ và bốn $\texttt{B}$ ở mọi khu vực, do đó quốc hội là 100% Đầu-Nhỏ. Mọi người đều đồng ý rằng điều này là bất công. Vì vậy bạn đã được thuê làm chuyên gia tư vấn máy tính để thiết kế lại việc phân chia khu vực bầu cử.

Một nhân vật tai to mặt lớn giàu có bí mật đề nghị trả cho bạn cả một xe tải tiền nếu bạn giành được kết quả tốt nhất có thể cho phe của ông ta. Bạn có thể phân chia khu vực bầu cử một cách thiên vị (gerrymander) như trong sơ đồ (ii), qua đó giành được bảy ghế Đầu-To. Nhưng làm thế thì lộ liễu quá mức.

![Exercise 69 Bitland electoral districts](../../assets/vol4b/ex_7_2_2_1_69.png)

Hãy chỉ ra rằng thực sự có thể giành được bảy chiến thắng cho phe $\texttt{B}$ với chín khu vực tôn trọng khá đàng hoàng các khu dân cư địa phương của Bitland, bởi vì mỗi khu vực trong số đó là một nonomino lồi nằm vừa trong một hình vuông $4 \times 4$ (xem bài tập 68).

**70.** *[21]* *Dominosa* là một trò chơi một người, trong đó bạn "xáo trộn" 28 quân $[0|0]$, $[0|1]$, $\dots$, $[6|6]$ của bộ domino kép sáu (double-six) và đặt chúng ngẫu nhiên vào một khung $7 \times 8$. Sau đó bạn ghi lại số chấm ở mỗi ô, cất các quân domino đi, và cố gắng khôi phục lại vị trí của chúng chỉ dựa trên mảng số $7 \times 8$ đó. Chẳng hạn,

![Exercise 70 Dominosa placement](../../assets/vol4b/ex_7_2_2_1_70_dominoes.png)

$$\text{mang lại mảng}\qquad \begin{pmatrix}
0 & 6 & 5 & 2 & 1 & 4 & 1 & 2 \\
1 & 4 & 5 & 3 & 5 & 3 & 3 & 6 \\
1 & 1 & 5 & 6 & 0 & 0 & 4 & 4 \\
4 & 4 & 5 & 6 & 2 & 2 & 2 & 3 \\
0 & 0 & 5 & 6 & 1 & 3 & 3 & 6 \\
6 & 6 & 2 & 0 & 3 & 2 & 5 & 1 \\
1 & 5 & 0 & 4 & 4 & 0 & 3 & 2
\end{pmatrix}.$$

- **a)** Chứng minh rằng một cách đặt domino *khác* cũng mang lại cùng ma trận số đó.
- **b)** Cách đặt domino nào mang lại mảng
$$\begin{pmatrix}
3 & 3 & 6 & 5 & 1 & 5 & 1 & 5 \\
6 & 5 & 6 & 1 & 2 & 3 & 2 & 4 \\
2 & 4 & 3 & 3 & 3 & 6 & 2 & 0 \\
4 & 1 & 6 & 1 & 4 & 4 & 6 & 0 \\
3 & 0 & 3 & 0 & 1 & 1 & 4 & 4 \\
2 & 6 & 2 & 5 & 0 & 5 & 0 & 0 \\
2 & 5 & 0 & 5 & 4 & 2 & 1 & 6
\end{pmatrix}\text{?}$$

▶ **71.** *[20]* Chứng minh rằng việc khôi phục Dominosa là một trường hợp đặc biệt của bài toán 3DM (ghép cặp 3 chiều).

**72.** *[M22]* Hãy sinh các thực thể ngẫu nhiên của Dominosa, và ước lượng xác suất thu được một ma trận $7 \times 8$ có nghiệm duy nhất. Sử dụng hai mô hình ngẫu nhiên: (i) Mỗi ma trận có các phần tử là các hoán vị của đa tập hợp $\{8 \times 0, 8 \times 1, \dots, 8 \times 6\}$ đều có khả năng như nhau; (ii) mỗi ma trận thu được từ một phép xáo trộn ngẫu nhiên các quân domino đều có khả năng như nhau.

**73.** *[46]* Số lượng nghiệm tối đa của một thực thể Dominosa là bao nhiêu?

<!-- [Vol. 4B | Book Page 132 | PDF Page 152] -->
<a id="page-132"></a>

**74.** *[22]* (M. Keller, 1987.) Có tồn tại một mảng Dominosa giải được duy nhất mà trong đó mỗi quân domino khớp với hai ô kề nhau của mảng ở hoặc ba hoặc bốn vị trí không?

▶ **75.** *[M24]* Một *grope* là một tập hợp $G$ cùng với một phép toán hai ngôi $\circ$, trong đó đồng nhất thức $x \circ (y \circ x) = y$ được thỏa mãn với mọi $x \in G$ và $y \in G$.
- **a)** Chứng minh rằng đồng nhất thức $(x \circ y) \circ x = y$ cũng đúng trong mọi grope.
- **b)** Bảng nào trong số các "bảng nhân" sau đây xác định một grope trên $\{0, 1, 2, 3\}$?
$$\begin{matrix} 0123 \\ 1032 \\ 2301 \\ 3210 \end{matrix};\qquad \begin{matrix} 0321 \\ 3210 \\ 2103 \\ 1032 \end{matrix};\qquad \begin{matrix} 0132 \\ 1023 \\ 3210 \\ 2301 \end{matrix};\qquad \begin{matrix} 0231 \\ 3102 \\ 1320 \\ 2013 \end{matrix};\qquad \begin{matrix} 0312 \\ 2130 \\ 3021 \\ 1203 \end{matrix}.$$
  (Trong ví dụ đầu tiên, $x \circ y = x \oplus y$; trong ví dụ thứ hai, $x \circ y = (-x - y) \bmod 4$. Hai ví dụ cuối có $x \circ y = x \oplus f(x \oplus y)$ với những hàm $f$ nhất định.)
- **c)** Với mọi $n$, hãy xây dựng một grope có các phần tử là $\{0, 1, \dots, n - 1\}$.
- **d)** Xét bài toán phủ chính xác có $n^2$ mục $xy$ với $0 \le x, y < n$ và $n + (n^3 - n)/3$ tùy chọn sau đây:
  - **i)** '$xx$', với $0 \le x < n$;
  - **ii)** '$xx\ xy\ yx$', với $0 \le x < y < n$;
  - **iii)** '$xy\ yz\ zx$', với $0 \le x < y, z < n$.
  
  Chứng minh rằng các nghiệm của nó tương ứng một-một với các bảng nhân của các grope trên các phần tử $\{0, 1, \dots, n - 1\}$.
- **e)** Phần tử $x$ của một grope là *lũy đẳng* (idempotent) nếu $x \circ x = x$. Nếu có $k$ phần tử lũy đẳng và $n - k$ phần tử không lũy đẳng, hãy chứng minh rằng $k \equiv n^2$ (modulo 3).

**76.** *[21]* Hãy sửa đổi bài toán phủ chính xác của bài tập 75(d) để tìm các bảng nhân của (a) tất cả các grope lũy đẳng—các grope sao cho $x \circ x = x$ với mọi $x$; (b) tất cả các grope giao hoán—các grope sao cho $x \circ y = y \circ x$ với mọi $x$ và $y$; (c) tất cả các grope có phần tử đơn vị 0—các grope sao cho $x \circ 0 = 0 \circ x = x$ với mọi $x$.

**77.** *[M21]* Cho các đồ thị $G$ và $H$, mỗi đồ thị có $n$ đỉnh, hãy sử dụng Thuật toán X để quyết định xem $G$ có đẳng cấu với một đồ thị con của $H$ hay không. (Trong trường hợp đó ta nói rằng $G$ được *nhúng* vào $H$.)

**78.** *[16]* Hãy chỉ ra rằng khá dễ để xếp 27 tên của các nhà toán học trong Hình 71 vào một mảng $12 \times 15$, với tất cả các tên đều đọc đúng từ trái sang phải. (Tất nhiên đó sẽ là một câu đố tìm từ *tệ hại*.)

**79.** *[M20]* Có bao nhiêu tùy chọn trong (48), khi chúng được liệt kê đầy đủ?

**80.** *[19]* Hãy chạy nháp bằng tay Thuật toán C, sử dụng bài tập 9 ở bước C3 và đầu vào trong Bảng 2, cho đến khi lần đầu tiên đạt tới một nghiệm. Nội dung của bộ nhớ khi đó là gì?

**81.** *[21]* Đúng hay sai: Một bài toán phủ chính xác không có các phép gán màu có thời gian chạy hoàn toàn giống nhau trên Thuật toán X và Thuật toán C.

**82.** *[21]* Đúng hay sai: Có thể tiết kiệm các tham chiếu bộ nhớ trong các Thuật toán X và C bằng cách không cập nhật các trường $\texttt{LEN}$ trong các phép toán hide/unhide khi $x > N_1$.

▶ **83.** *[20]* Thuật toán C có thể được mở rộng theo cách kỳ lạ sau đây: Gọi $p$ là mục sơ cấp được phủ đầu tiên, và giả sử rằng có $k$ cách để phủ nó. Giả sử thêm rằng tùy chọn thứ $j$ cho $p$ kết thúc bằng một mục thứ cấp $s_j$, trong đó $\{s_1, \dots, s_k\}$ là phân biệt. Hãy sửa đổi thuật toán sao cho, bất cứ khi nào một nghiệm chứa tùy chọn thứ $j$ cho $p$, nó sẽ để các mục $\{s_1, \dots, s_{j-1}\}$ không bị phủ. (Nói cách khác, thuật toán đã sửa đổi sẽ mô phỏng hành vi của thuật toán chưa sửa đổi trên một thực thể lớn hơn nhiều, trong đó tùy chọn thứ $j$ cho $p$ chứa tất cả $s_1$, $s_2$, $\dots$, $s_j$.)

<!-- [Vol. 4B | Book Page 133 | PDF Page 153] -->
<a id="page-133"></a>

▶ **84.** *[25]* Đánh số các tùy chọn của một bài toán XCC từ $1$ đến $M$. Một *nghiệm minimax* là một nghiệm có số hiệu tùy chọn lớn nhất là nhỏ nhất có thể. Hãy giải thích cách sửa đổi Thuật toán C sao cho nó xác định tất cả các nghiệm minimax (bỏ qua bất kỳ nghiệm nào được biết là tệ hơn một nghiệm đã tìm thấy).

**85.** *[22]* Hãy tinh chỉnh thuật toán của bài tập 84 sao cho nó tạo ra *đúng một* nghiệm minimax—trừ khi, tất nhiên, hoàn toàn không có nghiệm nào.

▶ **86.** *[M25]* Hãy sửa đổi Thuật toán C sao cho, thay vì tìm tất cả các nghiệm của một bài toán XCC cho trước, nó đưa ra một *ước lượng Monte Carlo* về số lượng nghiệm và thời gian cần thiết để tìm chúng, sử dụng Định lý 7.2.2E. (Như vậy thuật toán đã sửa đổi có quan hệ với Thuật toán C giống như Thuật toán 7.2.2E đối với Thuật toán 7.2.2B.)

**87.** *[20]* Một *hình vuông từ kép* (double word square) là một mảng $n \times n$ có các hàng và các cột chứa $2n$ từ khác nhau. Hãy mã hóa bài toán này thành một bài toán XCC. Bạn có thể tiết kiệm một hệ số 2 bằng cách không sinh ra chuyển vị của các nghiệm trước đó không? Thuật toán C có cạnh tranh được với thuật toán của bài tập 7.2.2–28 (vốn được thiết kế chuyên biệt để xử lý các bài toán như vậy) không?

**88.** *[21]* Thay vì tìm *tất cả* các hình vuông từ kép, ta thường quan tâm hơn đến việc tìm hình vuông *tốt nhất*, theo nghĩa là chỉ sử dụng những từ khá phổ biến. Chẳng hạn, hóa ra là một hình vuông từ kép có thể được tạo từ các từ của $\texttt{WORDS}(1720)$ nhưng không thể từ các từ của $\texttt{WORDS}(1719)$. Hãy chỉ ra rằng khá dễ để tìm $W$ nhỏ nhất sao cho $\texttt{WORDS}(W)$ hỗ trợ một hình vuông từ kép, thông qua các liên kết nhảy múa (dancing links).

**89.** *[24]* Các hình vuông từ kép tốt nhất có kích thước $2 \times 2$, $3 \times 3$, $\dots$, $7 \times 7$, theo nghĩa của bài tập 88, đối với từ điển *The Official* $\text{SCRABBLE}^{\circledR}$ *Players Dictionary* là gì? [Bài tập 7.2.2–32 đã xét bài toán tương tự cho các hình vuông từ *đối xứng*.]

▶ **90.** *[22]* Một *cầu thang từ* (word stair) chu kỳ $p$ là một cách sắp xếp vòng quanh của các từ, lệch nhau từng bậc, chứa $2p$ từ phân biệt theo chiều ngang và chiều dọc. Chúng tồn tại ở hai dạng, lệch trái và lệch phải:
```text
                  . . .                 . . .
                S T A I R             S T A I R
              S H A R P                 S L O O P
            S T E M S                     S T O O D
          S C R A P                         S T E E R
        S T A I R                             S T A I R
      S H A R P                                 S L O O P
    S T E M S                 p = 4               S T O O D
  S C R A P                                         S T E E R
S T A I R                                             S T A I R
  . . .                                                 . . .
```
Các cầu thang từ năm chữ cái tốt nhất, theo nghĩa của bài tập 88, với $1 \le p \le 10$ là gì? *Gợi ý:* Bạn có thể tiết kiệm một hệ số $2p$ bằng cách giả sử rằng từ đầu tiên là từ phổ biến nhất.

**91.** *[40]* Với $W$ cho trước, hãy tìm $p$ lớn nhất sao cho $\texttt{WORDS}(W)$ hỗ trợ một cầu thang từ chu kỳ $p$. (Có hai câu hỏi cho mỗi $W$, khảo sát các cầu thang lệch sang $\{\text{trái}, \text{phải}\}$.)

**92.** *[24]* Một số chu trình $p$ từ xác định các cầu thang từ *hai chiều* có $3p$ từ phân biệt:
```text
                  . . .                 . . .
                R A P I D             R A P I D
              R A T E D                 R A T E D
            L A C E S                     L A C E S
          R O B E S                         R O B E S
        R A P I D                             R A P I D
      R A T E D                                 R A T E D
    L A C E S                 p = 4               L A C E S
  R O B E S                                         R O B E S
R A P I D                                             R A P I D
  . . .                                                 . . .
```
Các ví dụ năm chữ cái tốt nhất của dạng này, với $1 \le p \le 10$, là gì?

<!-- [Vol. 4B | Book Page 134 | PDF Page 154] -->
<a id="page-134"></a>

**93.** *[22]* Một cách sắp xếp tuần hoàn khác của $3p$ từ, có lẽ còn đẹp hơn cả cách của bài tập 92 và được minh họa ở đây cho $p = 3$, cho phép ta đọc chúng *theo đường chéo* đi lên hoặc đi xuống, cũng như đọc ngang. Các ví dụ năm chữ cái tốt nhất của dạng *này*, với $1 \le p \le 10$, là gì? (Hãy để ý rằng có tính đối xứng $2p$ chiều.)

![Exercise 93 diagonal word arrangement](../../assets/vol4b/ex_7_2_2_1_93.png)

**94.** *[20]* (É. Lucas.) Tìm một chu trình nhị phân $(x_0 x_1 \dots x_{15})$ sao cho 16 bộ bốn $x_k x_{(k+1)\bmod 16} x_{(k+3)\bmod 16} x_{(k+4)\bmod 16}$ với $0 \le k < 16$ là phân biệt.

▶ **95.** *[20]* Cho $0 \le p < q \le n$, hãy giải thích cách sử dụng các điều khiển màu và Thuật toán C để tìm tất cả các chu trình $(x_0 x_1 \dots x_{m-1})$ gồm các số 0 và 1, trong đó $m = \sum_{k=p}^q \binom{n}{k}$, với tính chất là $m$ vectơ nhị phân $\{x_0 x_1 \dots x_{n-1}, x_1 x_2 \dots x_n, \dots, x_{m-1} x_0 \dots x_{n-2}\}$ đều phân biệt và có trọng số nằm giữa $p$ và $q$. (Nói cách khác, tất cả các vectơ nhị phân $n$-bit $y = y_1 \dots y_n$ với $p \le \nu y \le q$ đều xuất hiện đúng một lần trong chu trình. Chúng ta đã nghiên cứu trường hợp đặc biệt của *các chu trình de Bruijn*, ứng với $p = 0$ và $q = n$, trong Mục 7.2.1.1.)

Chẳng hạn, khi $n = 7$, $p = 0$, và $q = 3$, chu trình
$$(0000000100000110000101000101100010010101001001100100011010000111)$$
thể hiện tất cả các bộ 7 nhị phân có đa số là số 0. Khi $n = 7$, $p = 3$, $q = 4$, chu trình
$$(0000111000101100011010010101011010100110011011001011100100111010001111)$$
cho thấy tất cả các bộ 7 thu được bằng cách bỏ đi bit đầu tiên của một bộ 8 có bốn số 0, bốn số 1.

Chính xác có bao nhiêu chu trình tồn tại, khi $(n, p, q) = (7, 0, 3)$ hoặc $(7, 3, 4)$? Mất bao lâu để Thuật toán C tìm ra chúng?

**96.** *[M20]* Tìm một hình xuyến nhị phân $8 \times 8$ có sáu mươi tư hình chữ nhật con $2 \times 3$ đều phân biệt.

**97.** *[M21]* Tìm tất cả các ourotorus tam phân $9 \times 9$ $D = (d_{i,j})$ đối xứng, theo nghĩa là $d_{(i+3)\bmod 9, (j+3)\bmod 9} = (d_{i,j} + 1) \bmod 3$. (Xem bài tập 7.2.1.1–109.)

**98.** *[25]* Chứng minh rằng bài toán phủ chính xác có điều khiển màu là NP-đầy đủ, ngay cả khi mỗi tùy chọn chỉ bao gồm hai mục.

**99.** *[20]* Đúng hay sai: Mọi bài toán XCC đều có thể được phát biểu lại thành một bài toán phủ chính xác *thông thường* có cùng các nghiệm và cùng số lượng tùy chọn.

▶ **100.** *[20]* *Bài toán thỏa mãn ràng buộc* (constraint satisfaction problem — CSP) tổng quát là nhiệm vụ tìm tất cả các bộ $n$ phần tử $x_1 \dots x_n$ thỏa mãn một hệ ràng buộc cho trước $C_1$, $\dots$, $C_m$, trong đó mỗi ràng buộc được xác định bởi một quan hệ trên một tập con khác rỗng của các biến $\{x_1, \dots, x_n\}$.

Chẳng hạn, một ràng buộc một ngôi là một quan hệ có dạng $x_k \in D_k$; một ràng buộc hai ngôi là một quan hệ có dạng $(x_j, x_k) \in D_{jk}$; một ràng buộc ba ngôi là một quan hệ có dạng $(x_i, x_j, x_k) \in D_{ijk}$; và cứ thế.
- **a)** Tìm tất cả $x_1 x_2 x_3 x_4 x_5$ sao cho $0 \le x_1 \le x_2 \le x_3 \le x_4 \le x_5 \le 2$ và $x_1 + x_3 + x_5 = 3$.
- **b)** Phát biểu bài toán ở phần (a) thành một bài toán XCC.
- **c)** Giải thích cách phát biểu *bất kỳ* bài toán CSP nào thành một bài toán XCC.

▶ **101.** *[25]* (*Câu đố ngựa vằn — The zebra puzzle.*) Hãy phát biểu câu hỏi truy vấn sau đây thành một bài toán XCC: "Năm người, đến từ năm quốc gia khác nhau, làm năm nghề khác nhau, nuôi năm con thú cưng khác nhau, uống năm loại đồ uống khác nhau, và sống trên một dãy gồm năm ngôi nhà có màu khác nhau.
- Người Anh sống trong ngôi nhà màu đỏ.
- Ngôi nhà màu vàng là nơi ở của một nhà ngoại giao.
- Ngôi nhà của người Na Uy ở ngoài cùng bên trái.
- Người uống sữa sống ở ngôi nhà chính giữa.
- Họa sĩ đến từ Nhật Bản.
- Ngôi nhà của người thích cà phê có màu xanh lá cây.
- Chủ của con chó đến từ Tây Ban Nha.
- Nghệ sĩ vĩ cầm uống nước cam.

<!-- [Vol. 4B | Book Page 135 | PDF Page 155] -->
<a id="page-135"></a>

- Ngôi nhà màu trắng nằm ngay bên trái ngôi nhà màu xanh lá cây.
- Người Na Uy sống cạnh ngôi nhà màu xanh dương.
- Con ngựa sống cạnh nhà ngoại giao.
- Người Ukraina uống trà.
- Nhà điêu khắc nuôi ốc sên.
- Y tá sống cạnh con cáo.

Ai huấn luyện ngựa vằn, và ai thích uống nước lọc tinh khiết?"

▶ **102.** *[25]* Giải thích cách tìm tất cả các nghiệm của một *câu đố mũi tên Nhật Bản* (Japanese arrow puzzle) bằng Thuật toán C. (Xem bài tập 7.2.2–68.)

▶ **103.** *[M28]* Các cao độ âm nhạc trong hệ thống "quân bình âm" (equal temperament) của phương Tây là các nốt có tần số $440 \cdot 2^{n/12}$ chu kỳ mỗi giây, với một số nguyên $n$ nào đó. *Lớp cao độ* (pitch class) của một nốt như vậy là $n \bmod 12$, và bảy trong số mười hai lớp cao độ khả dĩ theo quy ước được ký hiệu bằng các chữ cái:
$$0 = \text{A},\quad 2 = \text{B},\quad 3 = \text{C},\quad 5 = \text{D},\quad 7 = \text{E},\quad 8 = \text{F},\quad 10 = \text{G}.$$
Các lớp còn lại được đặt tên bằng cách thêm các dấu thăng ($\sharp$) hoặc giáng ($\flat$), để tăng hoặc giảm đi 1; do đó $1 = \text{A}\sharp = \text{B}\flat$, $4 = \text{C}\sharp = \text{D}\flat$, $\dots$, $11 = \text{G}\sharp = \text{A}\flat$.

Arnold Schoenberg đã phổ biến một kỹ thuật sáng tác mà ông gọi là hàng mười hai âm (twelve-tone row), đơn giản là một hoán vị của mười hai lớp cao độ. Chẳng hạn, học trò của ông là Alban Berg đã đưa vào nét chủ đạo (motif)

![Exercise 103 Alban Berg Lyric Suite motif](../../assets/vol4b/ex_7_2_2_1_103.png)

chính là hàng mười hai âm $8\ 7\ 3\ 0\ 10\ 5\ 11\ 4\ 6\ 9\ 1\ 2$, trong chương đầu của tác phẩm *Tổ khúc Trữ tình* (Lyric Suite, 1926) của ông, và trong một bản nhạc khác mà ông đã viết vào năm 1925.

Tổng quát, ta có thể nói rằng một hàng $n$ âm $x = x_0 x_1 \dots x_{n-1}$ là một hoán vị của $\{0, 1, \dots, n - 1\}$. Hai hàng $n$ âm $x$ và $x'$ được coi là *tương đương* nếu chúng chỉ khác nhau bởi một phép dịch giọng (transposition)—tức là, nếu $x_k' = (x_k + d) \bmod n$ với một $d$ nào đó và với $0 \le k < n$. Do đó, số lượng các hàng $n$ âm không tương đương là đúng bằng $(n - 1)!$.
- **a)** Hàng 12 âm của Berg ở trên có thêm tính chất là các quãng (intervals) giữa các nốt kề nhau, $(x_k - x_{k-1}) \bmod n$, là $\{1, \dots, n - 1\}$. Hãy chứng minh rằng một hàng $n$ âm chỉ có thể có tính chất đủ mọi quãng (all-interval property) này nếu $n$ chẵn và $x_{n-1} = (x_0 + n/2) \bmod n$.
- **b)** Sử dụng Thuật toán C để tìm các hàng $n$ âm có tính chất đủ mọi quãng. Có bao nhiêu nghiệm không tương đương xuất hiện, khi $2 \le n \le 12$?
- **c)** Bất kỳ hàng $n$ âm đủ mọi quãng nào cũng dễ dàng dẫn đến một số hàng khác. Chẳng hạn, nếu $x = x_0 x_1 \dots x_{n-1}$ là một nghiệm, thì đảo ngược của nó $x^R = x_{n-1} \dots x_1 x_0$ cũng vậy; và $cx = (cx_0 \bmod n)(cx_1 \bmod n) \dots (cx_{n-1} \bmod n)$ cũng vậy bất cứ khi nào $c \perp n$. Hãy chứng minh rằng phép dịch vòng $x^Q = x_k \dots x_{n-1} x_0 \dots x_{k-1}$ cũng là một nghiệm, khi $x_k - x_{k-1} = \pm n/2$.
- **d)** Đúng hay sai: Ở phần (c) ta luôn có $x^{RQ} = x^{QR}$.
- **e)** Hàng 12 âm của Alban Berg hiển thị ở trên là đối xứng, bởi vì nó tương đương với $x^R$. Các kiểu đối xứng khác cũng có thể xảy ra; chẳng hạn, hàng $x = 0\ 1\ 3\ 7\ 2\ 5\ 11\ 10\ 8\ 4\ 9\ 6$ tương đương với $-x^Q$. Có bao nhiêu hàng $n$ âm đủ mọi quãng đối xứng tồn tại, với $n \le 12$?

**104.** *[M28]* Giả sử rằng $n + 1 = p$ là số nguyên tố. Cho một hàng $n$ âm $x = x_0 x_1 \dots x_{n-1}$, định nghĩa $y_k = x_{(k-1)\bmod p}$ bất cứ khi nào $k$ không phải là bội của $p$, và gọi $x^{(r)} = y_r y_{2r} \dots y_{nr}$ là hàng $n$ âm bao gồm "mỗi phần tử thứ $r$ của $x$" (nếu $x_n$ để trống). Chẳng hạn, khi $n = 12$, mỗi phần tử thứ 5 của $x$ là dãy $x^{(5)} = x_4 x_9 x_1 x_6 x_{11} x_3 x_8 x_0 x_5 x_{10} x_2 x_7$.

Một hàng $n$ âm được gọi là *hoàn hảo* nếu nó tương đương với $x^{(r)}$ với $1 \le r \le n$. Chẳng hạn, hàng 12 âm đáng kinh ngạc $0\ 1\ 4\ 2\ 9\ 5\ 11\ 3\ 8\ 10\ 7\ 6$ là hoàn hảo.
- **a)** Chứng minh rằng một hàng $n$ âm hoàn hảo có tính chất đủ mọi quãng.
- **b)** Chứng minh rằng một hàng $n$ âm hoàn hảo cũng thỏa mãn $x \equiv x^R$.

<!-- [Vol. 4B | Book Page 136 | PDF Page 156] -->
<a id="page-136"></a>

**105.** *[22]* Sử dụng các quy ước "câu đố tìm từ" của Hình 71 và 72, hãy chỉ ra rằng các từ $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\texttt{FOUR}$, $\texttt{FIVE}$, $\texttt{SIX}$, $\texttt{SEVEN}$, $\texttt{EIGHT}$, $\texttt{NINE}$, $\texttt{TEN}$, $\texttt{ELEVEN}$, và $\texttt{TWELVE}$ đều có thể được xếp vào một hình vuông $6 \times 6$, để lại một ô không chạm tới.

**106.** *[22]* Đồng thời hãy xếp *hai* bản sao của $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\texttt{FOUR}$, $\texttt{FIVE}$ vào một hình vuông $5 \times 5$.

▶ **107.** *[25]* Hãy xếp nhiều nhất có thể các từ sau đây vào một mảng $9 \times 9$, đồng thời thỏa mãn các quy tắc của *cả* trò tìm từ *lẫn* sudoku:
$$\begin{array}{llllll}
\texttt{ACRE} & \texttt{COMPARE} & \texttt{CORPORATE} & \texttt{MACRO} & \texttt{MOTET} & \texttt{ROAM} \\
\texttt{ART} & \texttt{COMPUTER} & \texttt{CROP} & \texttt{META} & \texttt{PARAMETER} & \texttt{TAME}
\end{array}$$

▶ **108.** *[32]* 44 vị tổng thống đầu tiên của Hoa Kỳ có 38 họ phân biệt: $\texttt{ADAMS}$, $\texttt{ARTHUR}$, $\texttt{BUCHANAN}$, $\texttt{BUSH}$, $\texttt{CARTER}$, $\texttt{CLEVELAND}$, $\texttt{CLINTON}$, $\texttt{COOLIDGE}$, $\texttt{EISENHOWER}$, $\texttt{FILLMORE}$, $\texttt{FORD}$, $\texttt{GARFIELD}$, $\texttt{GRANT}$, $\texttt{HARDING}$, $\texttt{HARRISON}$, $\texttt{HAYES}$, $\texttt{HOOVER}$, $\texttt{JACKSON}$, $\texttt{JEFFERSON}$, $\texttt{JOHNSON}$, $\texttt{KENNEDY}$, $\texttt{LINCOLN}$, $\texttt{MADISON}$, $\texttt{MCKINLEY}$, $\texttt{MONROE}$, $\texttt{NIXON}$, $\texttt{OBAMA}$, $\texttt{PIERCE}$, $\texttt{POLK}$, $\texttt{REAGAN}$, $\texttt{ROOSEVELT}$, $\texttt{TAFT}$, $\texttt{TAYLOR}$, $\texttt{TRUMAN}$, $\texttt{TYLER}$, $\texttt{VANBUREN}$, $\texttt{WASHINGTON}$, $\texttt{WILSON}$.
- **a)** Hình vuông nhỏ nhất mà tất cả những tên này có thể được xếp vào, sử dụng các quy ước tìm từ, và đòi hỏi tất cả các từ phải *liên thông* qua các chỗ giao nhau, là gì?
- **b)** *Hình chữ nhật* nhỏ nhất, dưới cùng các điều kiện đó, là gì?

▶ **109.** *[28]* Một "câu đố đan từ" (wordcross puzzle) là thử thách xếp một tập hợp các từ cho trước vào một hình chữ nhật dưới các điều kiện sau: (i) Tất cả các từ phải đọc theo chiều ngang hoặc chiều dọc, như trong câu đố ô chữ. (ii) Không có hai chữ cái nào nằm kề nhau trừ khi chúng cùng thuộc về một trong các từ đã cho. (iii) Các từ liên thông theo nước đi quân xe. (iv) Các từ chỉ giao nhau khi một từ nằm dọc và từ kia nằm ngang. Chẳng hạn, mười một từ $\texttt{ZERO}$, $\texttt{ONE}$, $\dots$, $\texttt{TEN}$ có thể được đặt vào một hình vuông $8 \times 8$ dưới các ràng buộc (i) và (ii) như hình vẽ; nhưng (iii) bị vi phạm, bởi vì có ba thành phần liên thông khác nhau.

![Exercise 109 wordcross puzzle](../../assets/vol4b/ex_7_2_2_1_109.png)

Hãy giải thích cách mã hóa một câu đố đan từ thành một bài toán XCC. Sử dụng cách mã hóa của bạn để tìm một nghiệm đúng cho bài toán ở trên. Liệu mười một từ đó có vừa với một hình chữ nhật *nhỏ hơn*, dưới các điều kiện (i), (ii), và (iii) không?

**110.** *[30]* Hình vuông đan từ nhỏ nhất chứa họ của 44 vị tổng thống đầu tiên của Hoa Kỳ là gì? (Sử dụng các tên trong bài tập 108, nhưng đổi $\texttt{VANBUREN}$ thành $\texttt{VAN BUREN}$.)

**111.** *[21]* Tìm tất cả các sơ đồ câu đố ô chữ $8 \times 8$ chứa đúng (a) 12 từ 3 chữ cái, 12 từ 4 chữ cái, và 4 từ 5 chữ cái; (b) 12 từ 5 chữ cái, 8 từ 2 chữ cái, và 4 từ 8 chữ cái. Chúng không được có các từ thuộc độ dài khác.

▶ **112.** *[28]* Một câu đố chữ phổ biến ở Brazil, có tên là 'Torto' ('uốn cong'), yêu cầu người giải tìm càng nhiều từ càng tốt có thể được vạch ra bởi một đường đi quân vua không tự cắt trong một mảng chữ cái $6 \times 3$ cho trước. Chẳng hạn, mỗi từ trong số $\texttt{THE}$, $\texttt{MATURE}$, $\texttt{ART}$, $\texttt{OF}$, $\texttt{COMPUTER}$, và $\texttt{PROGRAMMING}$ đều có thể được tìm thấy trong mảng hiển thị ở đây.
- **a)** Mảng đó có chứa các từ phổ biến khác có từ tám chữ cái trở lên không?
- **b)** Hãy tạo một mảng $6 \times 3$ chứa $\texttt{TORTO}$, $\texttt{WORDS}$, $\texttt{SOLVER}$, và nhiều từ tiếng Anh thú vị khác có từ năm chữ cái trở lên. (Hãy để trí tưởng tượng của bạn bay xa.)
- **c)** Có thể xếp $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\dots$, $\texttt{EIGHT}$, $\texttt{NINE}$, $\texttt{TEN}$ vào một mảng Torto không?

![Exercise 112 Torto 6x3 array](../../assets/vol4b/ex_7_2_2_1_112.png)

▶ **113.** *[21]* Một 'khối chữ cái' (alphabet block) là một hình lập phương có sáu mặt được đánh dấu bằng các chữ cái. Có tồn tại một bộ gồm năm khối chữ cái có khả năng đánh vần được 25 từ $\texttt{TREES}$, $\texttt{NODES}$, $\texttt{STACK}$, $\texttt{AVAIL}$, $\texttt{FIRST}$, $\texttt{RIGHT}$, $\texttt{ORDER}$, $\texttt{LISTS}$, $\texttt{GIVEN}$, $\texttt{LINKS}$, $\texttt{QUEUE}$, $\texttt{GRAPH}$, $\texttt{TIMES}$, $\texttt{BLOCK}$, $\texttt{VALUE}$, $\texttt{TABLE}$, $\texttt{FIELD}$, $\texttt{EMPTY}$, $\texttt{ABOVE}$, $\texttt{POINT}$, $\texttt{THREE}$, $\texttt{UNTIL}$, $\texttt{HENCE}$, $\texttt{QUITE}$, $\texttt{DEQUE}$ không? (Mỗi từ này xuất hiện hơn 50 lần trong Chương 2.)

<!-- [Vol. 4B | Book Page 137 | PDF Page 157] -->
<a id="page-137"></a>

**114.** *[M25]* Gọi $\alpha$ là một hoán vị của các ô trong một mảng $9 \times 9$ biến bất kỳ nghiệm sudoku nào thành một nghiệm sudoku khác. Ta nói rằng $\alpha$ là một *tự đẳng cấu* (automorphism) của nghiệm sudoku $S = (s_{ij})$ nếu có một hoán vị $\pi$ của $\{1, 2, \dots, 9\}$ sao cho $s_{(ij)\alpha} = s_{ij}\pi$ với $0 \le i, j < 9$. Chẳng hạn, hoán vị biến $ij$ thành $(ij)\alpha = ji$, thường gọi là *phép chuyển vị*, là một tự đẳng cấu của (28b), ứng với hoán vị $\pi = (24)(37)(68)$; nhưng nó *không* phải là một tự đẳng cấu của (28a) hay (28c).

Hãy chứng minh rằng Thuật toán C có thể được sử dụng để tìm tất cả các nghiệm sudoku có một tự đẳng cấu $\alpha$ cho trước, bằng cách định nghĩa một bài toán XCC thích hợp.

Có bao nhiêu nghiệm sudoku nhận phép chuyển vị làm một tự đẳng cấu?

**115.** *[M25]* Tiếp tục bài tập 114, có bao nhiêu nghiệm *hypersudoku* có các tự đẳng cấu thuộc các kiểu sau đây? (a) chuyển vị; (b) phép biến đổi của bài tập 67(d); (c) phép xoay $90^\circ$; (d) cả (b) và (c).

▶ **116.** *[M25]* Cho một đồ thị $G$ trên tập đỉnh $V$, gọi $\mu(G)$ là đồ thị thu được bằng cách (i) thêm các đỉnh mới $V' = \{v' \mid v \in V\}$, với $u' \text{ --- } v$ khi $u \text{ --- } v$; và đồng thời (ii) thêm một đỉnh $w$ nữa, với $w \text{ --- } v'$ với mọi $v' \in V'$. (Nếu $G$ có $m$ cạnh và $n$ đỉnh, $\mu(G)$ có $3m + n$ cạnh và $2n + 1$ đỉnh.) *Các đồ thị Mycielski* $M_c$ được định nghĩa với mọi $c \ge 2$ bằng cách đặt $M_2 = K_2$ và $M_{c+1} = \mu(M_c)$; chúng có $\frac{7}{18} 3^c - \frac{3}{4} 2^c + \frac{1}{2}$ cạnh và $\frac{3}{4} 2^c - 1$ đỉnh:

![Exercise 116 Mycielski graphs M2, M3, M4](../../assets/vol4b/ex_7_2_2_1_116.png)

- **a)** Chứng minh rằng mỗi $M_c$ đều không có tam giác (không chứa đồ thị con $K_3$).
- **b)** Chứng minh rằng sắc số $\chi(M_c) = c$.
- **c)** Chứng minh rằng mỗi $M_c$ trên thực tế là "$\chi$-tới hạn" ($\chi$-critical): Việc xóa đi bất kỳ cạnh nào cũng làm giảm $\chi$.

▶ **117.** *[24]* (*Tô màu đồ thị.*) Giả sử ta muốn tìm tất cả các cách khả dĩ để gán nhãn các đỉnh của đồ thị $G$ bằng $d$ màu; các đỉnh kề nhau phải có màu khác nhau.
- **a)** Hãy phát biểu bài toán này thành một bài toán phủ chính xác, với một mục sơ cấp cho mỗi đỉnh và với $d$ mục thứ cấp cho mỗi cạnh.
- **b)** Đôi khi các cạnh của $G$ được chỉ định một cách thuận tiện bằng cách cho một họ $\{C_1, \dots, C_r\}$ gồm các clique, trong đó mỗi $C_j$ là một tập con các đỉnh; khi đó $u \text{ --- } v$ khi và chỉ khi $u \in C_j$ và $v \in C_j$ với một $j$ nào đó. (Chẳng hạn, 728 cạnh của đồ thị quân hậu $Q_8$ có thể được chỉ định chỉ bằng $8 + 8 + 13 + 13 = 42$ clique—một clique cho mỗi hàng, cột, và đường chéo.) Hãy sửa đổi cách xây dựng ở (a) sao cho chỉ có $rd$ mục thứ cấp.
- **c)** Có bao nhiêu cách tô 9 màu cho $Q_8$? (Hãy so sánh phương pháp (a) với phương pháp (b).)
- **d)** Mỗi nghiệm của bài toán tô màu sử dụng $k$ màu khác nhau sẽ thu được $d^{\underline{k}} = d(d - 1) \dots (d - k + 1)$ lần, do tính đối xứng giữa các màu. Hãy sửa đổi (a) và (b) sao cho mỗi nghiệm thực chất khác nhau chỉ thu được đúng một lần, khi sử dụng kỹ thuật phá vỡ đối xứng của bài tập 122.
- **e)** Có bao nhiêu cách tô $c$ màu cho đồ thị Mycielski $M_c$, với $2 \le c \le 5$?
- **f)** Sử dụng Thuật toán C để kiểm chứng rằng $M_c$ không thể tô được bằng $(c - 1)$ màu, với $2 \le c \le 5$.
- **g)** Hãy thử tô $(c - 1)$ màu cho $M_c$ khi một cạnh ngẫu nhiên bị xóa đi, với $2 \le c \le 5$.

**118.** *[21]* (*Tô màu siêu đồ thị.*) Hãy tô 64 ô của một bàn cờ vua bằng bốn màu, sao cho không có ba ô nào cùng màu nằm trên một đường thẳng có độ dốc bất kỳ.

**119.** *[21]* Chứng minh rằng tất cả các nghiệm của bài toán đặt 24 hình tam giác của MacMahon (58) vào một hình lục giác có viền toàn màu trắng đều có thể được xoay và lấy đối xứng gương sao cho hình tam giác toàn màu trắng có vị trí mà nó chiếm giữ trong (59b). *Gợi ý:* Phân tích nhân tử.

<!-- [Vol. 4B | Book Page 138 | PDF Page 158] -->
<a id="page-138"></a>

**120.** *[M29]* Mục 2.3.4.3 đã thảo luận về "các viên gạch bộ bốn" (tetrad tiles) của Hao Wang, là những hình vuông có các màu được chỉ định trên mỗi cạnh. Hãy tìm tất cả các cách để toàn bộ mặt phẳng có thể được lấp đầy bằng các viên gạch từ các họ kiểu bộ bốn sau đây, luôn khớp màu tại các cạnh nơi những viên gạch kề nhau gặp nhau [xem *Scientific American* **231**, 5 (Nov. 1965), 103, 106]:

![Exercise 120 Hao Wang tetrad tiles](../../assets/vol4b/ex_7_2_2_1_120.png)

(Các viên gạch bộ bốn *không* được phép xoay hoặc lật.) *Gợi ý:* Thuật toán C sẽ giúp ích.

▶ **121.** *[M29]* Bài tập 2.3.4.3–5 thảo luận về 92 kiểu bộ bốn có khả năng lát kín mặt phẳng, và chứng minh rằng không có cách lát nào như vậy là có tính hình xuyến (tuần hoàn).
- **a)** Chứng minh rằng viên gạch được gọi là $\beta\text{US}$ trong bài tập đó không thể là một phần của bất kỳ cách lát vô hạn nào. Trên thực tế, nó chỉ có thể xuất hiện ở nhiều nhất $n + 1$ ô của một mảng $m \times n$, khi $m, n \ge 4$.
- **b)** Chứng minh rằng, với mọi $k \ge 1$, có duy nhất một cách lát $(2^k - 1) \times (2^k - 1)$ mà viên gạch ở chính giữa là $\delta\text{RD}$. (Hệ quả là, theo bổ đề vô hạn, có duy nhất một cách lát toàn bộ mặt phẳng trong đó $\delta\text{RD}$ được đặt tại gốc tọa độ.)
- **c)** Tương tự, chứng minh rằng có đúng $(2, 3, 3, 57)$ cách lát kích thước $(2^k - 1) \times (2^k - 1)$ có viên gạch chính giữa lần lượt là $(\delta\text{RU}, \delta\text{LD}, \delta\text{LU}, \delta\text{SU})$, với mọi $k \ge 3$.
- **d)** Có bao nhiêu cách lát mặt phẳng vô hạn có $(\delta\text{RU}, \delta\text{LD}, \delta\text{LU}, \delta\text{SU})$ tại gốc tọa độ?

▶ **122.** *[28]* Hãy mở rộng Thuật toán C sao cho nó chỉ tìm $1/d!$ số nghiệm, trong các trường hợp mà các tùy chọn đầu vào hoàn toàn đối xứng đối với $d$ giá trị màu, và trong đó mỗi nghiệm chứa mỗi giá trị màu đó ít nhất một lần. Giả sử rằng các giá trị đó là $\{v, v + 1, \dots, v + d - 1\}$, và tất cả các màu khác đều có giá trị $< v$. *Gợi ý:* Sửa đổi thuật toán sao cho màu đầu tiên thuộc loại đó mà nó gán luôn là $v$, sau đó là $v + 1$, v.v.

**123.** *[M20]* Áp dụng thuật toán của bài tập 122 cho bài toán đồ chơi sau đây với các tham số $m$ và $n$: Có $n$ mục sơ cấp $p_k$ và $n$ mục thứ cấp $q_k$, với $1 \le k \le n$; và có $mn$ tùy chọn, '$p_k\ q_k\text{:}j$' với $1 \le j \le m$ và $1 \le k \le n$. (Các nghiệm của bài toán này là các ánh xạ từ $\{1, \dots, n\}$ vào $\{1, \dots, m\}$, cũng có thể được xem là các phân hoạch của $\{1, \dots, n\}$ thành các khối được gán nhãn $\{1, \dots, m\}$.) Thuật toán C hiển nhiên sẽ tìm thấy $m^n = \left\{\begin{matrix} n \\ 1 \end{matrix}\right\} m^{\underline{1}} + \left\{\begin{matrix} n \\ 2 \end{matrix}\right\} m^{\underline{2}} + \dots + \left\{\begin{matrix} n \\ m \end{matrix}\right\} m^{\underline{m}}$ nghiệm. Nhưng thuật toán đã sửa đổi chỉ tìm các phân hoạch "không gán nhãn", mà số lượng của chúng là $\left\{\begin{matrix} n \\ 1 \end{matrix}\right\} + \left\{\begin{matrix} n \\ 2 \end{matrix}\right\} + \dots + \left\{\begin{matrix} n \\ m \end{matrix}\right\}$.

▶ **124.** *[M22]* Hãy thiết kế một hệ tọa độ để biểu diễn vị trí của các tam giác đều trong những mẫu hình như (59). Biểu diễn cả các cạnh nằm giữa chúng.

**125.** *[M20]* Khi một tập hợp gồm $s$ hình tam giác được phóng đại lên theo một số nguyên $k$, ta thu được $sk^2$ hình tam giác. Hãy mô tả tọa độ của các hình tam giác đó theo tọa độ của các hình tam giác ban đầu, sử dụng hệ tọa độ của bài tập 124.

**126.** *[23]* Tìm tất cả các nghiệm của bài toán MacMahon (59), bằng cách áp dụng Thuật toán C cho một tập hợp thích hợp các mục và các tùy chọn dựa trên hệ tọa độ trong bài tập 124. Tiết kiệm được bao nhiêu thời gian khi sử dụng thuật toán cải tiến của bài tập 122?

**127.** *[M28]* Có $4^{12}$ cách quy định màu viền của một hình lục giác giống như các hình trong (59). Những cách nào trong số đó có thể được hoàn thiện thành một cách đặt khớp màu tất cả 24 hình tam giác?

▶ **128.** *[25]* Mười một trong số các hình tam giác của MacMahon (58) chỉ liên quan đến ba màu đầu tiên (không có màu đen). Hãy sắp xếp chúng thành một mẫu hình đẹp mắt có thể lát kín toàn bộ mặt phẳng khi được nhân bản lặp lại.

▶ **129.** *[M34]* Những mẫu hình đẹp nhất có thể tạo ra bằng các hình tam giác của MacMahon là những mẫu có tính đối xứng cuốn hút, có thể thuộc hai loại: *đối xứng mạnh* (một phép xoay hoặc phép đối xứng gương không làm thay đổi mẫu hình, ngoại trừ việc hoán vị các màu)

<!-- [Vol. 4B | Book Page 139 | PDF Page 159] -->
<a id="page-139"></a>

hoặc *đối xứng yếu* (một phép xoay hoặc phép đối xứng gương bảo toàn "các mảng màu", tức tập hợp các đường ranh giới giữa những màu khác nhau).

![Exercise 129 strong and weak symmetry](../../assets/vol4b/ex_7_2_2_1_129.png)

Chính xác có bao nhiêu mẫu hình đối xứng thực chất khác nhau là khả dĩ, trong một hình lục giác?

**130.** *[21]* Hãy phân hoạch các hình tam giác của MacMahon (58) thành ba tập, mỗi tập tám hình, sao cho mỗi tập có thể được đặt lên các mặt của một hình bát diện đều với các màu cạnh khớp nhau.

![Exercise 130 octahedron](../../assets/vol4b/ex_7_2_2_1_130.png)

**131.** *[28]* (P. A. MacMahon, 1921.) Thay vì sử dụng các viên gạch màu của (58) vốn tạo ra (59), ta có thể tạo thành các hình lục giác từ 24 hình tam giác khác nhau theo hai cách khác:

![Exercise 131 jigsaw puzzle and triple three triominoes](../../assets/vol4b/ex_7_2_2_1_131.png)

Sơ đồ bên trái cho thấy một "trò chơi ghép hình" có các mảnh mang bốn kiểu cạnh. Sơ đồ bên phải cho thấy "các triomino bộ ba số ba", có không, một, hai, hoặc ba chấm ở mỗi cạnh; các triomino kề nhau phải có tổng cộng ba chấm tại nơi chúng gặp nhau.
- **a)** Có bao nhiêu cách để trò chơi ghép hình đó tạo thành một hình lục giác? (Tất cả các mảnh đều màu trắng.)
- **b)** Có bao nhiêu cách sắp xếp triomino có mẫu chấm như vậy ở các cạnh?

**132.** *[40]* (W. E. Philpott, 1971.) Có $4624 = 68^2$ viên gạch trong một bộ giống như (58), nhưng sử dụng 24 màu khác nhau thay vì 4. Liệu chúng có thể được ghép thành một tam giác đều kích thước 68, với màu không đổi trên đường biên và các cạnh khớp nhau ở bên trong không?

**133.** *[21]* (P. A. MacMahon, 1921.) Một bộ gồm 24 viên gạch *hình vuông* có thể được xây dựng, tương tự như các viên gạch hình tam giác của (58), nếu ta tự giới hạn chỉ dùng ba màu. Chẳng hạn, chúng có thể được sắp xếp thành một hình chữ nhật $4 \times 6$ như hình vẽ, với đường viền toàn màu trắng. Có bao nhiêu cách để thực hiện điều này?

![Exercise 133 MacMahon 24 square tiles](../../assets/vol4b/ex_7_2_2_1_133.png)

**134.** *[23]* Các vùng không trắng của mẫu hình trong bài tập 133 tạo thành các polyomino (được xoay $45^\circ$); trên thực tế, màu nhạt hơn có một pentomino $\text{S}$, trong khi màu đậm hơn có cả $\text{P}$ và $\text{V}$. Mỗi hình trong số mười hai pentomino xuất hiện bao nhiêu lần, trong tất cả các nghiệm?

**135.** *[23]* (H. L. Nelson, 1970.) Chứng minh rằng các hình vuông MacMahon của bài tập 133 có thể được dùng để bọc quanh các mặt của một hình lập phương $2 \times 2 \times 2$, khớp màu ở mọi nơi tiếp giáp.

▶ **136.** *[HM28]* (J. H. Conway, 1958.) Có mười hai cách gán nhãn các cạnh của một hình ngũ giác bằng $\{0, 1, 2, 3, 4\}$, nếu ta không coi các phép xoay và phép đối xứng gương là khác nhau:

![Exercise 136 twelve labeled pentagons](../../assets/vol4b/ex_7_2_2_1_136.png)

Hãy phủ một *hình mười hai mặt đều* (dodecahedron) bằng các viên gạch này, khớp các số ở cạnh. (Lấy đối xứng gương là được phép.)

<!-- [Vol. 4B | Book Page 140 | PDF Page 160] -->
<a id="page-140"></a>

**137.** *[22]* Một trò chơi giải đố phổ biến tên là Drive Ya Nuts bao gồm bảy "đai ốc lục giác" (hex nuts) được trang trí bằng các hoán vị của các số $\{1, 2, 3, 4, 5, 6\}$. Mục tiêu là sắp xếp chúng như hình vẽ, với các con số khớp nhau tại các cạnh.
- **a)** Chứng minh rằng câu đố này có một nghiệm duy nhất, với bộ bảy đai ốc cụ thể đó. (*Không* được phép lật ngược các đai ốc!)
- **b)** Bảy đai ốc đó có thể tạo thành cùng hình dạng như vậy, nhưng với các số nhãn có tổng bằng 7 tại nơi chúng gặp nhau ($\{1, 6\}$, $\{2, 5\}$, hoặc $\{3, 4\}$) không?
- **c)** Các đai ốc lục giác có thể được trang trí bằng $\{1, 2, 3, 4, 5, 6\}$ theo $5! = 120$ cách khác nhau. Nếu chọn ngẫu nhiên bảy đai ốc trong số đó, xác suất xấp xỉ để chúng xác định một câu đố có nghiệm duy nhất, dưới điều kiện khớp (a), là bao nhiêu?
- **d)** Tìm bảy đai ốc lục giác có nghiệm duy nhất dưới cả hai điều kiện (a) và (b).

![Exercise 137 Drive Ya Nuts puzzle](../../assets/vol4b/ex_7_2_2_1_137.png)

**138.** *[25]* (*Đầu và đuôi.*) Dưới đây là một bộ gồm 24 viên gạch hình vuông mà MacMahon đã bỏ lỡ(!):

![Exercise 138 24 square tiles with heads and tails](../../assets/vol4b/ex_7_2_2_1_138a.png)

Mỗi viên gạch hiển thị hai "đầu" và hai "đuôi" của các hình tam giác, theo bốn màu thể hiện tất cả các hoán vị khả dĩ, với các đầu hướng về phía các đuôi. Các viên gạch có thể được xoay, nhưng không được lật mặt. Ta có thể ghép khớp chúng đúng quy cách theo nhiều cách, chẳng hạn như

![Exercise 138 4x6 and 5x5 arrangements](../../assets/vol4b/ex_7_2_2_1_138b.png)

trong đó cách sắp xếp $4 \times 6$ sẽ lát kín mặt phẳng; cách sắp xếp $5 \times 5$ có một viên gạch "phăng teo" (joker) đặc biệt ở chính giữa, chứa cả bốn đầu.
- **a)** Có bao nhiêu cách sắp xếp $4 \times 6$ sẽ lát kín mặt phẳng? (Hãy xét các phép đối xứng.)
- **b)** Hãy để ý rằng các nửa vật thể ở phía trên, phía dưới, bên trái, và bên phải của cách sắp xếp $5 \times 5$ khớp với các đầu ở chính giữa. Có bao nhiêu cách sắp xếp như vậy là khả dĩ?
- **c)** Hãy nghĩ ra một cách sắp xếp $5 \times 5$ sẽ lát kín mặt phẳng khi kết hợp với mẫu hình $5 \times 5$ hiển thị ở trên. *Gợi ý:* Sử dụng một viên gạch "phản phăng teo" (anti-joker), chứa cả bốn đuôi.

**139.** *[M25]* Những câu đố tuyệt vời vừa sức con người đã được tạo ra bằng cách chọn chín trong số 24 viên gạch ở bài tập 138, vẽ lại chúng bằng các hình minh họa ngộ nghĩnh thay cho các hình tam giác, và yêu cầu một cách sắp xếp $3 \times 3$ trong đó các đầu khớp đúng với các đuôi.
- **a)** Có bao nhiêu trong số $\binom{24}{9}$ cách chọn 9 viên gạch dẫn đến các câu đố thực chất khác nhau?
- **b)** Có bao nhiêu câu đố trong số đó có đúng $k$ nghiệm, với $k = 0, 1, 2, \dots$?

**140.** *[29]* (C. D. Langford, 1959.) MacMahon đã tô màu *các cạnh* của những viên gạch của ông, nhưng ta có thể tô màu *các đỉnh* để thay thế. Chẳng hạn, ta có thể tạo ra hai hình bình hành, hoặc một

<!-- [Vol. 4B | Book Page 141 | PDF Page 161] -->
<a id="page-141"></a>

hình tam giác cụt, bằng cách ghép 24 viên gạch tô màu đỉnh tương tự với (58):

![Exercise 140 Langford vertex-colored tiles](../../assets/vol4b/ex_7_2_2_1_140.png)

Những cách sắp xếp như vậy hiếm hơn nhiều so với những cách dựa trên việc khớp cạnh, bởi vì các cạnh chỉ chung cho hai viên gạch nhưng các đỉnh có thể liên quan đến tối đa sáu viên.
- **a)** Có bao nhiêu cách thực chất phân biệt để tạo thành các hình dạng đó?
- **b)** Hình bình hành đầu tiên là một phiên bản phóng đại của "hexiamond thẳng", với kích thước các chiều được nhân đôi. Có bao nhiêu trong số mười một hình dạng hexiamond phóng đại còn lại có thể được ghép từ các viên gạch của Langford? (Xem các bài tập 125 và 309.)
- **c)** Mỗi hình trong số bảy *tetrahex* cũng tạo ra một hình dạng thú vị bao gồm 24 hình tam giác. (Xem bài tập 316.) Các viên gạch của Langford hoạt động như thế nào trong những hình dạng đó?

**141.** *[24]* Kết hợp các bài tập 133 và 140, ta cũng có thể điều chỉnh 24 hình vuông ba màu của MacMahon sang khớp đỉnh thay vì khớp cạnh. Các nghiệm đáng chú ý là

![Exercise 141 vertex-matched tricolored squares](../../assets/vol4b/ex_7_2_2_1_141.png)

- **a)** Có bao nhiêu cách thực chất khác nhau để xếp đúng quy cách 24 viên gạch đó vào các hình chữ nhật có kích thước như trên, để lại một lỗ trống ở chính giữa hình $5 \times 5$?
- **b)** Hãy thảo luận việc lát kín mặt phẳng bằng các nghiệm như vậy.

▶ **142.** *[23]* (Zdravko Zivkovic, 2008.) Khớp cạnh và khớp đỉnh có thể được kết hợp vào một thiết kế duy nhất nếu ta thay 24 hình vuông của MacMahon bằng 24 hình bát giác. Chẳng hạn,

![Exercise 142 Zivkovic 24 octagons](../../assets/vol4b/ex_7_2_2_1_142.png)

minh họa các cách sắp xếp $4 \times 6$ trong đó có sự khớp đỉnh ở (i) nửa bên trái, (ii) nửa phía dưới, hoặc (iii) các góc phần tư tây bắc và đông nam, trong khi khớp cạnh diễn ra ở những nơi khác. (Ta thu được sự khớp đỉnh khi tâm của một hình bát giác là '$\diamond$', khớp cạnh khi tâm là '$\square$'.) Có bao nhiêu cách sắp xếp $4 \times 6$ thỏa mãn (i), (ii), và (iii) tương ứng?

▶ **143.** *[M25]* Đồ thị $\textit{simplex}(n, a, b, c, 0, 0, 0)$ trong Stanford GraphBase là lưới tam giác cụt bao gồm tất cả các đỉnh $xyz$ sao cho $x + y + z = n$, $0 \le x \le a$, $0 \le y \le b$, và $0 \le z \le c$. Hai đỉnh kề nhau nếu các tọa độ của chúng đều chênh lệch nhiều nhất là 1. Các cạnh biên luôn xác định một đa giác lồi. Chẳng hạn, $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ được minh họa ở đây.
- **a)** Những đồ thị *simplex* nào tương ứng với ba hình dạng trong bài tập 140?

![Exercise 143 simplex(7,7,5,3,0,0,0)](../../assets/vol4b/ex_7_2_2_1_143.png)

<!-- [Vol. 4B | Book Page 142 | PDF Page 162] -->
<a id="page-142"></a>

- **b)** Các ví dụ trong (a) có 24 hình tam giác bên trong, nhưng $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ có 29 hình. Có thể tạo ra bất kỳ đa giác lồi nào khác từ 24 hình tam giác, nối với nhau qua cạnh không?
- **c)** Hãy thiết kế một thuật toán hiệu quả liệt kê tất cả các đa giác lồi khả dĩ có thể được tạo thành từ đúng $N$ hình tam giác, khi biết $N$. *Gợi ý:* Mọi đa giác lồi trong một lưới tam giác đều có thể được đặc trưng bởi sáu con số trong đường đi biên $x_0 x_1 x_2 x_3 x_4 x_5$ của nó, di chuyển $x_k$ bước theo hướng $(60k)^\circ$ với $k = 0, 1, \dots, 5$. Chẳng hạn, đường biên của $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ là $503412$.
- **d)** Liệu mọi đa giác lồi trong một lưới tam giác đều có thể được mô tả bởi một đồ thị *simplex* không?

**144.** *[24]* Ý tưởng của bài tập 142 cũng áp dụng được cho các hình tam giác và hình lục giác, cho phép ta thực hiện cả khớp đỉnh lẫn khớp cạnh với một bộ 24 viên gạch khác nữa:

![Exercise 144 vertex and edge matching hexagons](../../assets/vol4b/ex_7_2_2_1_144.png)

Ở đây có sự khớp đỉnh tại năm viên gạch dưới cùng của (i), và tại năm viên gạch phía trên bên trái cùng năm viên gạch dưới cùng của (ii), với sự khớp cạnh ở những nơi khác. Có bao nhiêu cách tạo ra hình lục giác lớn từ 24 hình lục giác nhỏ này, dưới các ràng buộc (i) và (ii)?

▶ **145.** *[M20]* Nhiều bài toán liên quan đến một hình hộp chữ nhật $l \times m \times n$ đòi hỏi một cách biểu diễn nội tại tốt cho $(l + 1)(m + 1)(n + 1)$ đỉnh của nó, $l(m + 1)(n + 1) + (l + 1)m(n + 1) + (l + 1)(m + 1)n$ cạnh của nó, và $lm(n + 1) + l(m + 1)n + (l + 1)mn$ mặt của nó, ngoài $lmn$ ô riêng lẻ của nó. Hãy chỉ ra rằng có một cách thuận tiện để làm điều này bằng các tọa độ nguyên $(x, y, z)$ có miền giá trị là $0 \le x \le 2l$, $0 \le y \le 2m$, $0 \le z \le 2n$.

▶ **146.** *[M30]* Có 30 cách sơn các màu $\{\texttt{a}, \texttt{b}, \texttt{c}, \texttt{d}, \texttt{e}, \texttt{f}\}$ lên các mặt của một hình lập phương:

![Exercise 146 30 ways to paint a cube](../../assets/vol4b/ex_7_2_2_1_146a.png)

(Nếu $\texttt{a}$ ở mặt trên, có năm lựa chọn cho màu ở mặt dưới, sau đó có sáu hoán vị vòng quanh của bốn màu còn lại.) Dưới đây là một cách sắp xếp sáu hình lập phương được sơn khác nhau thành một hàng, với các màu phân biệt ở mặt trên, mặt dưới, mặt trước, và mặt sau (như trong trò "Instant Insanity"), và với điều kiện bổ sung là các hình lập phương kề nhau có màu khớp nhau tại nơi chúng chung một mặt:

![Exercise 146 six cubes in a row](../../assets/vol4b/ex_7_2_2_1_146b.png)

$$\tag{$*$}$$

- **a)** Giải thích tại sao bất kỳ cách sắp xếp nào như vậy cũng có cùng màu ở mặt ngoài cùng bên trái và mặt ngoài cùng bên phải.

<!-- [Vol. 4B | Book Page 143 | PDF Page 163] -->
<a id="page-143"></a>

- **b)** Hãy phát minh một cách đặt tên cho mỗi hình lập phương, phân biệt nó với 29 hình còn lại.
- **c)** Có bao nhiêu cách sắp xếp thực chất khác nhau giống như ($*$) là khả dĩ?
- **d)** Có thể sử dụng tất cả 30 hình lập phương để tạo ra năm cách sắp xếp như vậy một cách đồng thời không?

**147.** *[30]* 30 hình lập phương của bài tập 146 có thể được dùng để tạo thành "các viên gạch" có kích thước $l \times m \times n$ khác nhau, bằng cách ghép $l \cdot m \cdot n$ hình trong số chúng thành một hình hộp chữ nhật có màu đồng nhất trên mỗi mặt ngoài, cũng như khớp màu trên mỗi mặt tiếp xúc bên trong. Chẳng hạn, mỗi hình lập phương tự nhiên ghép nối với ảnh gương của nó để tạo thành một viên gạch $1 \times 1 \times 2$. Hai viên gạch như vậy sau đó có thể ghép lại để tạo thành một viên gạch $1 \times 2 \times 2$; viên gạch được minh họa ở đây có $\texttt{a}$ ở mặt trước, $\texttt{b}$ ở mặt sau, $\texttt{c}$ ở mặt trái và mặt phải, $\texttt{d}$ ở mặt trên, và $\texttt{e}$ ở mặt dưới.
- **a)** Hãy ghép tất cả 30 hình lập phương thành một viên gạch tuyệt đẹp có kích thước $2 \times 3 \times 5$.
- **b)** Hãy biên soạn một danh mục tất cả các viên gạch thực chất khác nhau có thể được tạo ra.

![Exercise 147 1x2x2 brick of four cubes](../../assets/vol4b/ex_7_2_2_1_147.png)

**148.** *[24]* Tìm tất cả các hình lập phương phân biệt có các mặt được tô màu $\texttt{a}$, $\texttt{b}$, hoặc $\texttt{c}$, khi các mặt đối diện bắt buộc phải có màu khác nhau. Sau đó hãy sắp xếp chúng thành một hình dạng đối xứng (với các màu khớp nhau ở mọi nơi chúng tiếp xúc).

**149.** *[M22]* (*Các tứ diện tô màu đỉnh.*) Đồ thị $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$ là một tứ diện cạnh 3 với 20 đỉnh. Nó có 60 cạnh, xuất phát từ 10 tứ diện đơn vị.

Có mười cách tô màu các đỉnh của một tứ diện đơn vị bằng bốn trong năm màu $\{\texttt{a}, \texttt{b}, \texttt{c}, \texttt{d}, \texttt{e}\}$, bởi vì các ảnh đối xứng gương là phân biệt. Liệu mười tứ diện tô màu đó có thể được xếp chặt vào $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$, với các màu khớp nhau tại mọi đỉnh không?

**150.** *[23]* Dưới đây là một câu đố cổ điển của thế kỷ 19, thuộc loại đầu tiên trong dòng này: "Hãy sắp xếp tất cả các mảnh để lấp đầy hình vuông $\dots$ sao cho tất cả các mắt xích của Sợi Xích nối liền với nhau, tạo thành một Sợi Xích Vô Tận (Endless Chain). Sợi Xích có thể có hình dạng bất kỳ, miễn là tất cả các mắt xích đều nối liền nhau, và tất cả các mảnh đều được sử dụng. Câu đố này có thể được giải theo một số cách khác nhau."

![Exercise 150 Endless Chain puzzle pieces](../../assets/vol4b/ex_7_2_2_1_150.png)

(Hình vuông mong muốn có kích thước $8 \times 8$.) Chính xác có bao nhiêu cách khác nhau mà câu đố này *có thể* được giải?

▶ **151.** *[30]* (*Domino đường đi — Path dominoes.*) Một quân domino có sáu điểm nối tự nhiên trên đường biên của nó, nơi ta có thể vẽ một phần của một đường đi nối sang các quân domino lân cận. Do đó có $\binom{6}{2} = 15$ đường đi bộ phận khác nhau về mặt tiềm năng có thể được vẽ trên nó. Tuy nhiên, chỉ có 9 mẫu domino phân biệt có một đường đi con thực sự xuất hiện, bởi vì 15 khả năng bị rút gọn dưới phép xoay $180^\circ$ thành sáu cặp, cộng với ba mẫu có tính đối xứng tâm. Tương tự, có 27 mẫu domino phân biệt chứa *hai* đường đi bộ phận (trong đó các đường đi có thể cắt nhau). Một cách sắp xếp $8 \times 9$, minh họa đẹp mắt tất cả 36 khả năng, được hiển thị như hình bên; hãy để ý rằng đường đi của nó là một chu trình Hamilton, bao gồm một *vòng khép kín duy nhất*.
- **a)** Chỉ có hai trong số các quân domino trong cách sắp xếp ở trên nằm ở vị trí ngang. Hãy tìm một cách sắp xếp $8 \times 9$ thành một vòng duy nhất có 18 quân ngang và 18 quân dọc.
- **b)** Tương tự, hãy tìm một cách sắp xếp có số lượng quân ngang *lớn nhất*.

![Exercise 151 8x9 path dominoes](../../assets/vol4b/ex_7_2_2_1_151.png)

**152.** *[30]* Bộ *đầy đủ* của các quân domino đường đi còn bao gồm thêm mười hai mẫu nữa:

![Exercise 152 twelve more path dominoes](../../assets/vol4b/ex_7_2_2_1_152.png)

Hãy sắp xếp tất cả 48 quân trong số chúng vào một mảng $8 \times 12$, tạo thành một vòng duy nhất.

<!-- [Vol. 4B | Book Page 144 | PDF Page 164] -->
<a id="page-144"></a>

**153.** *[25]* Dưới đây là sáu trong số các quân domino đường đi, cộng thêm một mảnh "xuất phát" (start) và một mảnh "kết thúc" (stop):

![Exercise 153 six path dominoes plus start and stop](../../assets/vol4b/ex_7_2_2_1_153.png)

- **a)** Hãy đặt chúng vào bên trong một mảng $4 \times 5$ sao cho chúng xác định một đường đi từ "start" đến "stop".
- **b)** Có bao nhiêu mảnh "start" hoặc "stop" phân biệt là khả dĩ, nếu mỗi mảnh trong số chúng được giả định là chứa một đường đi con duy nhất cùng với một điểm đầu mút duy nhất?
- **c)** Hãy thiết kế một câu đố tám mảnh giống như (a), nhưng liên quan đến *bốn* quân domino có hai đường đi con thay vì chỉ hai quân. (Câu đố của bạn phải có nghiệm duy nhất.)

**154.** *[M30]* (C. R. J. Singleton, 1996.) Sau mười hai ngày Giáng sinh, người hát bài ca mừng nổi tiếng đã nhận được mười hai con gà gô trên cây lê (partridges in pear trees), cộng với mười một đôi chim ruồi, $\dots$, cộng với một nhóm mười hai người đánh trống từ người yêu đích thực của mình. Do đó một câu đố gà gô "đích thực" phải cố gắng xếp chặt $(n + 1 - k)$ hình vuông kích thước $k \times k$, với $1 \le k \le n$, vào một chiếc hộp chứa $P(n) = n \cdot 1^2 + (n - 1) \cdot 2^2 + \dots + 1 \cdot n^2$ ô. Với những giá trị nào của $n$ thì $P(n)$ là một số chính phương?

**155.** *[20]* Câu đố gà gô "đích thực" đó có một nghiệm hình vuông khi $n = 6$.
- **a)** Chính xác nó có bao nhiêu nghiệm khác nhau trong trường hợp đó?
- **b)** *Điểm ái lực* (affinity score) của một cách xếp gà gô là số lượng các cạnh bên trong nằm trên đường ranh giới giữa hai hình vuông có cùng kích thước. (Trong (62) các điểm số là 165 và 67.) Những nghiệm nào của (a) có điểm ái lực lớn nhất và nhỏ nhất?

▶ **156.** *[30]* Phương pháp quay lui trực tiếp sẽ giải được câu đố gà gô cho $n = 8$, sử dụng các kỹ thuật thao tác từng bit để biểu diễn một hình vuông $36 \times 36$ được điền một phần chỉ trong 36 octabyte, thay vì coi nó như bài toán MCC khổng lồ (61) rồi áp dụng một bộ giải tổng quát cao độ như Thuật toán M. Hãy so sánh hai cách tiếp cận này bằng cách cài đặt cả hai. Câu đố gà gô đó có bao nhiêu nghiệm thực chất khác nhau?

**157.** *[22]* Hoàn thiện nghiên cứu về các bài toán gà gô nhỏ bằng cách mở rộng (63) cho $n = 6$ và $7$.

**158.** *[23]* Một biến thể khác của câu đố gà gô khi $2 \le n \le 7$ yêu cầu tìm *diện tích hình chữ nhật nhỏ nhất* có thể chứa $k$ hình vuông không chồng lên nhau có kích thước $k \times k$ với $1 \le k \le n$. Chẳng hạn, dưới đây là các nghiệm cho $n = 2$, $3$, và $4$:

![Exercise 158 smallest rectangular area partridges for n=2, 3, 4](../../assets/vol4b/ex_7_2_2_1_158.png)

(Để chứng minh tính tối ưu cho $n = 4$, ta phải chứng minh rằng các hình chữ nhật kích thước $6 \times 17$, $8 \times 13$, $5 \times 21$, và $7 \times 15$ là quá nhỏ.) Hãy giải câu đố này cho $n = 5$, $6$, và $7$.

▶ **159.** *[21]* Hãy đề xuất một cách tăng tốc lời giải trong chính văn cho bài toán 5 quân hậu, bằng cách sử dụng các phép đối xứng của hình vuông để sửa đổi các mục và các tùy chọn của (64).

**160.** *[21]* Bài toán 5 quân hậu dẫn đến một đồ thị thú vị, có các đỉnh là 4860 nghiệm, với $u \text{ --- } v$ khi ta có thể đi từ $u$ sang $v$ bằng cách di chuyển một quân hậu. Đồ thị này có bao nhiêu thành phần liên thông? Có thành phần nào trong số đó là "khổng lồ" (giant) không?

▶ **161.** *[23]* Ba bài toán thống trị bằng quân hậu (queen-domination) có hạn chế nổi bật trong các tài liệu khoa học là:
- **i)** Không có hai quân hậu nào của một nghiệm tấn công lẫn nhau.
- **ii)** Mỗi quân hậu của một nghiệm bị tấn công bởi ít nhất một trong các quân hậu còn lại.
- **iii)** Các quân hậu của một nghiệm tạo thành một clique.

(Ví dụ thứ ba và thứ tư trong (65) là các thực thể thuộc kiểu (ii) và (i).)

Hãy giải thích cách phát biểu mỗi biến thể này thành một bài toán MCC, tương tự như (64). Có bao nhiêu nghiệm thuộc mỗi kiểu hiện diện trong bài toán 5 quân hậu?

<!-- [Vol. 4B | Book Page 145 | PDF Page 165] -->
<a id="page-145"></a>

**162.** *[24]* Ta gọi một $\mathcal{Q}_n$ là một mảng $n \times n$ gồm $n$ quân hậu không tấn công nhau. Đôi khi một $\mathcal{Q}_n$ chứa một $\mathcal{Q}_m$ với $m < n$; chẳng hạn, tám trong số các $\mathcal{Q}_5$ khả dĩ chứa một $\mathcal{Q}_4$, và $\mathcal{Q}_{17}$ được minh họa ở đây chứa cả một $\mathcal{Q}_4$ lẫn một $\mathcal{Q}_5$.

Giá trị $n$ nhỏ nhất sao cho ít nhất một $\mathcal{Q}_n$ chứa (a) hai $\mathcal{Q}_4$? (b) ba $\mathcal{Q}_4$? (c) bốn $\mathcal{Q}_4$? (d) năm $\mathcal{Q}_4$? (e) hai $\mathcal{Q}_5$? (f) ba $\mathcal{Q}_5$? (g) bốn $\mathcal{Q}_5$? (h) hai $\mathcal{Q}_6$? (i) ba $\mathcal{Q}_6$ là bao nhiêu?

![Exercise 162 Q17 containing Q4 and Q5](../../assets/vol4b/ex_7_2_2_1_162.png)

**163.** *[20]* Hãy giải thích quy tắc kỳ lạ để thiết lập $p$ trong (71).

**164.** *[17]* Khi Thuật toán M tìm thấy một nghiệm $x_0 x_1 \dots x_{l-1}$ ở bước M2, một số nút $x_j$ có thể biểu diễn sự kiện là một mục sơ cấp nào đó sẽ không xuất hiện thêm trong bất kỳ tùy chọn nào nữa. Hãy giải thích cách xử lý trường hợp "rỗng" (null) này, bằng cách sửa đổi lời giải 13.

**165.** *[M30]* Xét một bài toán MCC trong đó ta phải chọn 2 trong 4 tùy chọn để phủ mục 1, và 5 trong 7 tùy chọn để phủ mục 2; các tùy chọn không tương tác với nhau.
- **a)** Kích thước của cây tìm kiếm là bao nhiêu nếu ta phân nhánh trước hết trên mục 1, sau đó trên mục 2? Liệu có tốt hơn không nếu phân nhánh trước hết trên mục 2, sau đó trên mục 1?
- **b)** Tổng quát hóa phần (a) cho trường hợp khi mục 1 cần $p$ trong số $p + d$ tùy chọn, trong khi mục 2 cần $q$ trong số $q + d$ tùy chọn, với $q > p$ và $d > 0$.

**166.** *[21]* Mở rộng lời giải 9 cho tình huống tổng quát hơn phát sinh trong Thuật toán M:
- **a)** Gọi $\theta_p$ là số lượng các lựa chọn khác nhau sẽ được khảo sát tại vị trí hiện tại của cây tìm kiếm nếu mục sơ cấp $p$ được chọn để phân nhánh. Hãy biểu diễn $\theta_p$ như một hàm của $\texttt{LEN}(p)$, $\texttt{SLACK}(p)$, và $\texttt{BOUND}(p)$.
- **b)** Giả sử $\theta_p = \theta_{p'}$ và $\texttt{SLACK}(p) = \texttt{SLACK}(p') = 0$, nhưng $\texttt{LEN}(p) < \texttt{LEN}(p')$. Ta nên ưu tiên phân nhánh trên $p$ hay trên $p'$, dựa theo bài tập 165?

**167.** *[24]* Gọi $M_p$ là số lượng tùy chọn có liên quan đến mục sơ cấp $p$ trong một bài toán MCC cho trước, và giả sử rằng cận trên $v_p$ cho số bội của $p$ là $\ge M_p$. Giá trị chính xác của cận trên này có ảnh hưởng đến hành vi của Thuật toán M không? (Nói cách khác, liệu $v_p = \infty$ có dẫn đến cùng thời gian chạy như $v_p = M_p$ không?)

▶ **168.** *[15]* Một bài toán MCC có thể có hai tùy chọn *giống hệt nhau* $\alpha$, mà các mục của chúng được phép xuất hiện nhiều hơn một lần. Trong những trường hợp như vậy, ta có thể muốn bản sao thứ hai của $\alpha$ chỉ có mặt trong nghiệm nếu bản sao thứ nhất cũng có mặt. Làm thế nào để đạt được điều đó?

▶ **169.** *[22]* Cho $G$ là một đồ thị có $n$ đỉnh. Hãy phát biểu bài toán tìm tất cả các tập độc lập gồm $t$ phần tử của nó thành một bài toán MCC với $1 + n$ mục và $n$ tùy chọn.

**170.** *[22]* Tiếp tục bài tập 169, hãy sinh tất cả *các hạt nhân* (kernels) gồm $t$ phần tử của $G$—tức các tập độc lập *cực đại* của nó. (Cách phát biểu của bạn bây giờ sẽ cần thêm các mục và các tùy chọn.)

**171.** *[25]* Hãy gán nhãn các đỉnh của đồ thị Petersen bằng mười từ 5 chữ cái, sao cho hai đỉnh kề nhau khi và chỉ khi các nhãn của chúng có chung một chữ cái.

▶ **172.** *[29]* Một *đường đi rắn-trong-hộp* (snake-in-the-box path) trong một đồ thị $G$ là một tập hợp $U$ các đỉnh sao cho đồ thị cảm sinh $G|U$ là một đường đi. (Như vậy có các đỉnh xuất phát/kết thúc $s \in U$ và $t \in U$ mà mỗi đỉnh có đúng một đỉnh kề trong $U$; mọi đỉnh khác của $U$ có đúng hai đỉnh kề trong $U$; và $G|U$ liên thông.)

Chẳng hạn, gọi $G = P_4 \boxtimes P_4$ là đồ thị các nước đi của quân vua trên một bàn cờ $4 \times 4$. Tập hợp các quân vua được minh họa ở bên phải *không* phải là một đường đi rắn-trong-hộp trong $G$; nhưng nó trở thành một đường đi như vậy nếu ta bỏ đi quân vua ở góc.
- **a)** Sử dụng Thuật toán M để khám phá tất cả các đường đi rắn-trong-hộp dài nhất có thể trên một bàn cờ vua $8 \times 8$, khi $G$ là đồ thị của tất cả các nước đi của (i) quân vua; (ii) quân mã; (iii) quân tượng; (iv) quân xe; (v) quân hậu.

![Exercise 172 kings on a 4x4 board](../../assets/vol4b/ex_7_2_2_1_172.png)

<!-- [Vol. 4B | Book Page 146 | PDF Page 166] -->
<a id="page-146"></a>

- **b)** Tương tự, một *chu trình rắn-trong-hộp* (snake-in-the-box cycle) là một tập hợp mà $G|U$ là một chu trình. (Nói cách khác, đồ thị cảm sinh đó liên thông và chính quy bậc 2.) Các chu trình rắn-trong-hộp dài nhất có thể đối với năm quân cờ vua đó là gì?

▶ **173.** *[30]* (*Sudoku mã và tượng.*) Sơ đồ (i) cho thấy 27 quân mã, được sắp xếp sao cho có ba quân trên mỗi hàng, ba quân trên mỗi cột, và ba quân trong mỗi khối hộp $3 \times 3$. Mỗi quân trong số chúng đã được gán nhãn bằng số lượng các quân khác nằm cách nó một nước đi của quân mã. Sơ đồ (ii) cho thấy 8 quân trong số chúng, từ đó vị trí của 19 quân còn lại có thể được suy ra. Các sơ đồ (iii) và (iv) là tương tự, nhưng dành cho quân tượng thay vì quân mã: (iii) giải câu đố (iv).

![Exercise 173 knight and bishop sudoku (i)-(iv)](../../assets/vol4b/ex_7_2_2_1_173a.png)

- **a)** Giải thích cách tìm tất cả các cách hoàn thiện của những sơ đồ như vậy bằng Thuật toán M.
- **b)** Tìm các cách hoàn thiện duy nhất cho các câu đố sau đây:

![Exercise 173b four knight and bishop sudoku puzzles](../../assets/vol4b/ex_7_2_2_1_173b.png)

- **c)** Hãy sáng tác thêm các câu đố giống như ở (b), trong đó tất cả các gợi ý đều có cùng nhãn số. Hãy cố gắng sử dụng càng ít gợi ý càng tốt.
- **d)** Xây dựng một câu đố sudoku quân mã giải được duy nhất chỉ có ba gợi ý.

**174.** *[35]* (Nikolai Beluhov, 2019.) Tìm một câu đố sudoku giải được duy nhất với chín quân mã được gán nhãn mà vẫn giải được duy nhất khi các quân mã được đổi thành các quân tượng.

▶ **175.** *[M21]* Cho một ma trận $M \times N$ $A = (a_{ij})$ gồm các số 0 và 1, hãy giải thích cách tìm tất cả các vectơ $x = (x_1 \dots x_M)$ với $0 \le x_i \le a_i$ cho $1 \le i \le M$ sao cho $xA = (y_1 \dots y_N)$, trong đó $u_j \le y_j \le v_j$ với $1 \le j \le N$. (Điều này tổng quát hóa bài toán MCC bằng cách cho phép tùy chọn thứ $i$ được lặp lại tối đa $a_i$ lần.)

▶ **176.** *[M25]* Cho một ma trận $M \times N$ $A = (a_{ij})$ gồm các số 0, 1, và 2, hãy giải thích cách tìm tất cả các tập con các hàng của nó có tổng bằng đúng (a) 2 (b) 3 (c) 4 (d) 11 trên mỗi cột, bằng cách phát biểu các nhiệm vụ đó thành các bài toán MCC.

**177.** *[M21]* Thuật toán 7.2.1.5M sinh ra $p(n_1, \dots, n_m)$ phân hoạch của đa tập hợp $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$ thành các đa tập hợp con. Xét các trường hợp đặc biệt trong đó $n_1 = \dots = n_s = 1$ và $n_{s+1} = \dots = n_{s+t} = 2$ và $s + t = m$.
- **a)** Hãy sinh các phân hoạch đó bằng Thuật toán M, sử dụng hai bài tập trước đó.
- **b)** Đồng thời hãy sinh $q(n_1, \dots, n_m)$ đa phân hoạch thành các đa tập hợp *phân biệt*.

**178.** *[M22]* (*Phân tích một số nguyên thành nhân tử.*) Sử dụng Thuật toán M để tìm tất cả các cách biểu diễn $360$ dưới dạng một tích $n_1 \cdot n_2 \cdot \dots \cdot n_t$, trong đó (a) $1 < n_1 < \dots < n_t$; (b) $2 \le n_1 \le \dots \le n_t$.

<!-- [Vol. 4B | Book Page 147 | PDF Page 167] -->
<a id="page-147"></a>

**179.** *[15]* Bằng cách loại bỏ các hàng và các cột trùng lặp, ma trận $A$ rút gọn về $A'$:
$$A = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 1 & 1 \\
0 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 1 \\
0 & 0 & 0 & 0 & 1 & 1 \\
1 & 0 & 1 & 0 & 0 & 0 \\
0 & 1 & 0 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 0 & 0
\end{pmatrix};\qquad
A' = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 \\
1 & 1 & 0 & 1 \\
0 & 0 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 1 & 1 & 0
\end{pmatrix}.$$
Hãy suy ra các lớp phủ chính xác của $A$ từ các lớp phủ chính xác của $A'$.

▶ **180.** *[M28]* (D. Eppstein, 2008.) Chứng minh rằng mọi bài toán phủ chính xác nghiêm ngặt (strict exact cover problem) với các tham số $1 \le t' \le t$, như được định nghĩa trong (74), đều chứa $t'$ mục $i_1$, $\dots$, $i_{t'}$ và $t + t' - 1$ tùy chọn
$$o_p = \text{'$i_1\ \dots\ i_p$'},\text{ với } 1 \le p \le t';\qquad o_{p+q} = \text{'$\dots\ i_{t'}\ \dots$'},\text{ với } 1 \le q < t.$$
Hơn nữa, $i_r \in o_{p+q}$ khi và chỉ khi $1 \le q < t - r - t'$, với $1 \le r \le t'$.

**181.** *[M20]* Tìm các hằng số $c_r$ sao cho $D(5n + r) = 4^n c_r - \frac{1}{3}$ với $n \ge 3$ và $0 \le r < 5$.

**182.** *[21]* (D. Eppstein, 2008.) Tìm một bài toán phủ chính xác nghiêm ngặt có 8 tùy chọn, mà cây tìm kiếm của nó chứa 16 nút và 7 nghiệm.

**183.** *[46]* Gọi $\widehat{D}(n)$ là số lượng nút tối đa trong cây tìm kiếm của Thuật toán X, lấy trên tất cả các bài toán phủ chính xác nghiêm ngặt có $n$ tùy chọn. Giá trị của $\limsup_{n\to\infty} \widehat{D}(n)^{1/n}$ là bao nhiêu?

▶ **184.** *[M22]* Giả sử $0 \le t \le \varpi_n$. Có tồn tại một bài toán phủ chính xác nghiêm ngặt với $n$ mục có đúng $t$ nghiệm không? (Chẳng hạn, hãy xét trường hợp $n = 9$, $t = 10000$.)

**185.** *[M23]* Số lượng nghiệm lớn nhất của một bài toán phủ chính xác nghiêm ngặt có $N_1$ mục sơ cấp và $N_2$ mục thứ cấp là bao nhiêu?

**186.** *[M24]* Xét $l = 0$ khi Thuật toán X được cho bài toán cực trị (extreme problem) cấp $n$.
- **a)** Nó thực hiện bao nhiêu phép cập nhật, $u_n$, khi phủ $i$ ở bước X4?
- **b)** Nó thực hiện bao nhiêu phép cập nhật ở bước X5, khi tùy chọn chứa $x_0$ có kích thước $k$?
- **c)** Từ đó hãy suy ra (84).

**187.** *[HM29]* Gọi $X(z) = \sum_n x_n z^n / n!$ là hàm sinh của dãy $\langle x_n \rangle$ trong (82).
- **a)** Sử dụng (84) để chứng minh rằng $X(z) = e^{e^z} \int_0^z \bigl((2t - 1)e^{4t} - (t - 1)e^{3t} + 2te^{2t} + e^t\bigr)e^{-e^t}\,dt$.
- **b)** Đặt $T_{r,s}(z) = e^{e^z} \int_0^z t^r e^{st} e^{-e^t}\,dt$. Chứng minh rằng $T_{r,0}(z)/r!$ sinh ra $\langle a_{n,r+1} \rangle$ trong (83).
- **c)** Chứng minh rằng $T_{r,0}(z) = (T_{r+1,1}(z) + z^{r+1})/(r + 1)$; hơn nữa, khi $s > 0$,
$$T_{r,s}(z) = \Biggl(\sum_{k=0}^r \frac{(-1)^k r^{\underline{k}}}{s^{k+1}} \bigl(T_{r-k,s+1}(z) + z^{r-k}e^{sz}\bigr)\Biggr) - \frac{(-1)^r r!}{s^{r+1}} e^{e^z - 1}.$$
- **d)** Do đó $X(z) = 22e^{e^z - 1} + 12T_{0,0}(z) - (2z - 1)e^{3z} - 5ze^{2z} - (12z + 5)e^z - 12z - 18$.

▶ **188.** *[M21]* Chứng minh rằng các số Gould $\langle \widehat{\varpi}_n \rangle = \langle 0, 1, 1, 3, 9, 31, 121, 523, 2469, \dots \rangle$ có thể được tính nhanh chóng bằng cách lập một tam giác số tương tự như tam giác Peirce 7.2.1.5–(12):
$$\begin{matrix}
0 \\
1 & 1 \\
3 & 2 & 1 \\
9 & 6 & 4 & 3 \\
31 & 22 & 16 & 12 & 9 \\
121 & 90 & 68 & 52 & 40 & 31
\end{matrix}$$

<!-- [Vol. 4B | Book Page 148 | PDF Page 168] -->
<a id="page-148"></a>

Ở đây các phần tử $\widehat{\varpi}_{n1}$, $\widehat{\varpi}_{n2}$, $\dots$, $\widehat{\varpi}_{nn}$ của hàng thứ $n$ tuân theo hệ thức truy hồi đơn giản
$$\widehat{\varpi}_{nk} = \widehat{\varpi}_{(n-1)k} + \widehat{\varpi}_{n(k+1)},\text{ nếu } 1 \le k < n;\qquad \widehat{\varpi}_{nn} = \widehat{\varpi}_{(n-1)1},\text{ nếu } n > 2;$$
và ban đầu $\widehat{\varpi}_{11} = 0$, $\widehat{\varpi}_{22} = 1$. *Gợi ý:* Hãy đưa ra một cách giải thích tổ hợp cho $\widehat{\varpi}_{nk}$.

**189.** *[HM34]* Đặt $\rho_n = \widehat{\varpi}_n - \hat{g}\varpi_n$ (xem (86)). Ta sẽ chứng minh rằng $|\rho_n| = O(e^{-n/\ln^2 n}\varpi_n)$, bằng cách áp dụng phương pháp điểm yên ngựa cho $R(z) = \sum_n \rho_n z^n / n! = e^{e^z} \int_z^\infty e^{-e^t}\,dt$. Ý tưởng là chỉ ra rằng $|R(z)|$ khá nhỏ khi $z = \xi e^{i\theta}$, trong đó $\xi e^\xi = n$ như ở 7.2.1.5–(24).
- **a)** Biểu diễn $|e^{e^z}|$ và $|e^{-e^z}|$ theo $x$ và $y$ khi $z = x + iy$.
- **b)** Nếu $0 \le \theta \le \frac{\pi}{2}$, $y = \xi \sin\theta \le \frac{3}{2}$, $0 < c_1 < \cos\frac{3}{2}$, chứng minh $|R(\xi e^{i\theta})| = O(\exp(e^\xi - c_1 e^\xi))$.
- **c)** Nếu $0 \le \theta \le \frac{\pi}{2}$, $y = \xi \sin\theta \ge \frac{3}{2}$, $0 < c_2 < \frac{9}{8}$, chứng minh $|R(\xi e^{i\theta})| = O(\exp(e^\xi - c_2 e^\xi/\xi))$.
- **d)** Hệ quả là $\rho_{n-1}/\varpi_{n-1} = O(e^{-n/\ln^2 n})$, như mong muốn.

**190.** *[HM46]* Hãy nghiên cứu *dấu* của các đại lượng phần dư $\rho_n = \widehat{\varpi}_n - \hat{g}\varpi_n$ trong bài tập 189.

**191.** *[HM22]* Độ dài phần đuôi của một hoán vị tập hợp ngẫu nhiên được biết là có phân phối xác suất mà hàm sinh của nó là $G(z) = \int_0^\infty e^{-x}(1 + x)^z\,dx - 1 = \sum_{k=1}^\infty \hat{g}_k z^k$. (Một vài xác suất đầu tiên trong phân phối này là
$$(\hat{g}_1, \hat{g}_2, \dots, \hat{g}_9) \approx (.59635, .26597, .09678, .03009, .00823, .00202, .00045, .00009, .00002);$$
xem lời giải 189.) Độ dài trung bình là bao nhiêu? Phương sai là bao nhiêu?

**192.** *[HM29]* Giá trị tiệm cận của $\hat{g}_n$ khi $n$ lớn là bao nhiêu?

**193.** *[M21]* Tại sao (87) và (88) lại đếm số phép cập nhật khi ghép cặp trong các đồ thị đầy đủ?

**194.** *[HM23]* Xét các hệ thức truy hồi có dạng $X(t + 1) = a_t + tX(t - 1)$. Chẳng hạn, $a_t = 1$ mang lại tổng số nút trong cây tìm kiếm để ghép cặp $K_{t+1}$.
- **a)** Chứng minh rằng $1 + 2q + (2q)(2q - 2) + \dots + (2q)(2q - 2)\dots(2) = \lfloor e^{1/2} 2^q q! \rfloor$.
- **b)** Tìm một "công thức đóng" tương tự cho $1 + (2q - 1) + (2q - 1)(2q - 3) + \dots + (2q - 1) \cdot (2q - 3)\dots(3)(1)$. *Gợi ý:* Sử dụng sự kiện là $e^x \operatorname{erf}(\sqrt{x}) = \sum_{n\ge 0} x^{n+1/2}/(n + 1/2)!$.
- **c)** Ước lượng nghiệm $U(2q + 1)$ của (87) chính xác đến sai số $O(1)$.
- **d)** Tương tự, hãy đưa ra một xấp xỉ tốt cho nghiệm $U(2q)$ của (88).

▶ **195.** *[M22]* Thuật toán X thực hiện xấp xỉ bao nhiêu phép cập nhật, khi nó được yêu cầu tìm tất cả các cặp ghép hoàn hảo của đồ thị (89)?

▶ **196.** *[M29]* Cho một bài toán hoán vị bị chặn được xác định bởi $a_1 \dots a_n$, hãy xét bài toán "đối ngẫu" được xác định bởi $b_1 \dots b_n$, trong đó $b_k$ là số lượng các chỉ số $j$ sao cho $1 \le j \le n$ và $a_j \ge n + 1 - k$. [Một cách tương đương, $b_n \dots b_1$ là *liên hợp* (conjugate) của phân hoạch nguyên $a_n \dots a_1$, theo nghĩa của Mục 7.2.1.4.]
- **a)** Bài toán đối ngẫu là gì khi $n = 9$ và $a_1 \dots a_9 = 246677889$?
- **b)** Chứng minh rằng các nghiệm của bài toán đối ngẫu về bản chất là *các hoán vị ngược* của những hoán vị giải bài toán ban đầu.
- **c)** Nếu Thuật toán X bắt đầu bằng một phép phân nhánh $a_1$ hướng trên mục $X_1$, nó thực hiện bao nhiêu phép cập nhật trong khi chuẩn bị cho các bài toán con ở độ sâu 1 của cây tìm kiếm?
- **d)** Một bài toán hoán vị bị chặn có bao nhiêu nghiệm, khi biết $a_1 \dots a_n$?
- **e)** Đưa ra một công thức cho tổng số phép cập nhật, giả sử rằng thuật toán luôn phân nhánh trên $X_j$ ở độ sâu $j - 1$ của cây tìm kiếm.
- **f)** Tính giá trị công thức của (e) khi $a_j = n$ với $1 \le j \le n$ (tức là *tất cả* các hoán vị).
- **g)** Tính giá trị công thức của (e) khi $a_j = \min(j + 1, n)$ với $1 \le j \le n$.
- **h)** Tính giá trị công thức của (e) khi $a_j = \min(2j, n)$ với $1 \le j \le n$.
- **i)** Tuy nhiên, hãy chỉ ra rằng giả định trong (e) không phải lúc nào cũng đúng. Làm thế nào có thể tính đúng tổng số phép cập nhật trong trường hợp tổng quát?

<!-- [Vol. 4B | Book Page 149 | PDF Page 169] -->
<a id="page-149"></a>

**197.** *[M25]* Gọi $P(a_1, \dots, a_n)$ là tập hợp tất cả các hoán vị $p_1 \dots p_n$ giải bài toán hoán vị bị chặn cho $a_1 \dots a_n$, biết rằng $a_1 \le a_2 \le \dots \le a_n$ và $a_j \ge j$.
- **a)** Chứng minh rằng $P(a_1, \dots, a_n) = \{(nt_n) \dots (2t_2)(1t_1) \mid j \le t_j \le a_n \text{ với } 1 \le j \le n\}$.
- **b)** Đồng thời chứng minh rằng $P(a_1, \dots, a_n) = \{\sigma_{nt_n} \dots \sigma_{2t_2} \sigma_{1t_1} \mid j \le t_j \le a_n \text{ với } 1 \le j \le n\}$, trong đó $\sigma_{st}$ là chu trình độ dài $(t + 1 - s)$ $(t\ t{-}1\ \dots\ s{+}1\ s)$.
- **c)** Gọi $C(p)$ là số chu trình trong hoán vị $p$, và gọi $I(p)$ là số nghịch thế. Hãy tìm các hàm sinh
$$C(a_1, \dots, a_n) = \sum_{p \in P(a_1, \dots, a_n)} z^{C(p)} \qquad\text{và}\qquad I(a_1, \dots, a_n) = \sum_{p \in P(a_1, \dots, a_n)} z^{I(p)}.$$

**198.** *[M25]* Đặt $\pi_{rs} = \Pr(p_r = s)$, khi $p$ là một phần tử ngẫu nhiên của $P(a_1, \dots, a_n)$.
- **a)** Tính các xác suất này khi $n = 9$ và $a_1 a_2 \dots a_9 = 255667999$.
- **b)** Nếu $r < r'$ và $s < s'$, hãy chứng minh rằng $\pi_{rs}/\pi_{rs'} = \pi_{r's}/\pi_{r's'}$, khi $\pi_{rs'} \pi_{r's'} \ne 0$.

**199.** *[M25]* Phân tích hành vi của Thuật toán X trên bài toán ghép cặp 3D có các tùy chọn là '$a_i\ b_j\ c_k$' với $1 \le i, j \le n$ và $1 \le k \le (i \le m \mathbin{?} m - 1 : n)$.

▶ **200.** *[HM25]* (A. Björklund, 2010.) Ta có thể sử dụng đại số đa thức, thay vì quay lui, để quyết định xem một bài toán ghép cặp 3D cho trước có giải được hay không. Gọi các mục là $\{a_1, \dots, a_n\}$, $\{b_1, \dots, b_n\}$, $\{c_1, \dots, c_n\}$, và gán một biến hình thức cho mỗi tùy chọn. Nếu $X$ là một tập con bất kỳ của $C$, gọi $Q(X)$ là ma trận $n \times n$ có phần tử ở hàng $i$ và cột $j$ là tổng của các biến ứng với tất cả các tùy chọn '$a_i\ b_j\ c_k$' có $c_k \notin X$.

Chẳng hạn, giả sử $n = 3$. Bảy tùy chọn $t$: '$a_1\ b_1\ c_2$', $u$: '$a_1\ b_2\ c_1$', $v$: '$a_2\ b_3\ c_2$', $w$: '$a_2\ b_3\ c_3$', $x$: '$a_3\ b_1\ c_3$', $y$: '$a_3\ b_2\ c_1$', $z$: '$a_3\ b_2\ c_2$' mang lại các ma trận
$$\begin{array}{c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c}
X = & \emptyset & \{c_3\} & \{c_2\} & \{c_2, c_3\} & \{c_1\} & \{c_1, c_3\} & \{c_1, c_2\} \\[4pt]
Q(X) = &
\begin{pmatrix} t & u & 0 \\ 0 & 0 & v+w \\ x & y+z & 0 \end{pmatrix} &
\begin{pmatrix} t & u & 0 \\ 0 & 0 & v \\ 0 & y+z & 0 \end{pmatrix} &
\begin{pmatrix} 0 & u & 0 \\ 0 & 0 & w \\ x & y & 0 \end{pmatrix} &
\begin{pmatrix} 0 & u & 0 \\ 0 & 0 & 0 \\ 0 & y & 0 \end{pmatrix} &
\begin{pmatrix} t & 0 & 0 \\ 0 & 0 & v+w \\ x & z & 0 \end{pmatrix} &
\begin{pmatrix} t & 0 & 0 \\ 0 & 0 & v \\ 0 & z & 0 \end{pmatrix} &
\begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & w \\ x & 0 & 0 \end{pmatrix}
\end{array}$$
(và $Q(C)$ luôn bằng không). Định thức của $Q(\emptyset)$ là $u(v + w)x - t(v + w)(y + z)$.
- **a)** Nếu bài toán đã cho có $r$ nghiệm, hãy chứng minh rằng đa thức
$$S = \sum_{X \subset C} (-1)^{|X|} \det Q(X)$$
  là tổng của $r$ đơn thức, mỗi đơn thức có hệ số $\pm 1$. (Trong ví dụ đã cho nó là $uvx - twy$.) *Gợi ý:* Hãy xét trường hợp trong đó tất cả các tùy chọn khả dĩ đều có mặt.
- **b)** Sử dụng sự kiện này để thiết kế một thuật toán ngẫu nhiên hóa quyết định hầu chắc chắn (q.s.) xem có tồn tại một cặp ghép hay không, trong $O(2^n n^4)$ bước.

▶ **201.** *[M30]* Xét bài toán ghép cặp hai phía có $3n$ tùy chọn, '$X_j\ Y_k$' với $1 \le j, k \le n$ và $(j - k) \bmod n \in \{0, 1, n - 1\}$. (Giả sử rằng $n \ge 3$.)
- **a)** Bài toán "tự nhiên, hiển nhiên theo trực giác" nào tương đương với bài toán này?
- **b)** Bài toán này có bao nhiêu nghiệm?
- **c)** Thuật toán X thực hiện bao nhiêu phép cập nhật khi tìm tất cả các nghiệm, nếu các mục được sắp thứ tự $X_1, Y_1, \dots, X_n, Y_n$, và nếu bài tập 9 được sử dụng ở bước X3?

**202.** *[13]* ![Exercise 202 direct sum of two search trees](../../assets/vol4b/ex_7_2_2_1_202.png) bằng gì?

**203.** *[M15]* Phương trình (95) cho thấy rằng phép toán hai ngôi $T \oplus T'$ trên các cây tìm kiếm có một phần tử đơn vị, '$\blacksquare$'. Phép toán đó có tính chất (a) kết hợp không? (b) giao hoán không?

<!-- [Vol. 4B | Book Page 150 | PDF Page 170] -->
<a id="page-150"></a>

**204.** *[M25]* Đúng hay sai: Nút $\alpha\alpha'$ là trội (dominant) trong $T \oplus T'$ khi và chỉ khi $\alpha$ là trội trong $T$ và $\alpha'$ là trội trong $T'$. *Gợi ý:* Biểu diễn $\deg(\alpha\alpha')$ theo $\deg(\alpha)$ và $\deg(\alpha')$.

**205.** *[M28]* Chứng minh Bổ đề D, về cấu trúc của $T \oplus T'$.

**206.** *[20]* Nếu $T$ là trội tối tiểu (minimally dominant) và $\deg(\operatorname{root}(T)) \le \deg(\operatorname{root}(T'))$, hãy chỉ ra rằng rất dễ mô tả cây $T \oplus T'$.

**207.** *[35]* Bộ giải SAT chính mà chúng ta sẽ thảo luận sau này, Thuật toán 7.2.2.2C, duy trì tiêu điểm bằng cách tính "điểm hoạt động" (activity scores), đo lường những thay đổi gần đây đối với các cấu trúc dữ liệu. Một ý tưởng tương tự có thể được áp dụng cho Thuật toán X, bằng cách tính điểm
$$\alpha_i = \rho^{t_1} + \rho^{t_2} + \dots,\quad \text{cho mỗi mục } i,$$
trong đó $\rho$ (thường là 0.9) là một hệ số tắt dần do người dùng chỉ định, và trong đó danh sách các tùy chọn hoạt động của $i$ đã được sửa đổi tại các thời điểm $t - t_1$, $t - t_2$, $\dots$; ở đây $t$ ký hiệu "thời gian" hiện tại, được đo bằng một đồng hồ thuận tiện nào đó. Khi bước X3 chọn một mục để phân nhánh, heuristic MRV của bài tập 9 đánh giá $i$ theo bậc của nó là $\lambda_i = \texttt{LEN}(i)$; heuristic mới thay thế đại lượng này bằng
$$\lambda_i' = \begin{cases}
\lambda_i, & \text{nếu } \lambda_i \le 1; \\
1 + \lambda_i / (1 + \mu\alpha_i), & \text{nếu } \lambda_i \ge 2.
\end{cases}$$
Ở đây $\mu$ là một tham số khác do người dùng chỉ định. Nếu $\mu = 0$, các quyết định được đưa ra như trước; nhưng các giá trị của $\mu$ càng lúc càng lớn sẽ làm cho sự chú ý càng lúc càng nhiều được dành cho các mục vừa mới hoạt động gần đây, ngay cả khi chúng có bậc phân nhánh hơi lớn.
- **a)** Chẳng hạn, giả sử $\alpha_i = 1$, $\alpha_j = 1/2$, và $\mu = 1$. Mục nào sẽ được ưu tiên hơn, $i$ hay $j$, nếu $\texttt{LEN}(i) = \texttt{LEN}(j) + 1$ và $0 \le \texttt{LEN}(j) \le 4$?
- **b)** Những sửa đổi nào đối với Thuật toán X sẽ cài đặt cơ chế này?
- **c)** Những giá trị nào của $\rho$ và $\mu$ sẽ tránh được sự tăng trưởng hàm mũ, khi áp dụng cho $n$ bản sao độc lập của các bài toán đồ chơi (90) và (92)?
- **d)** Phương pháp này có tiết kiệm thời gian trong bài toán pentomino Y của Hình 73 không?

▶ **208.** *[21]* Hãy sửa đổi bài toán phủ chính xác của Hình 73 sao cho không có pentomino Y nào xuất hiện trong một chữ '$\text{H}$' hoặc '$\text{I}$' bị lật mặt. *Gợi ý:* Để ngăn các hình Y bị lật mặt được đánh dấu $\texttt{8}$ và $\texttt{b}$ xuất hiện đồng thời, hãy sử dụng các tùy chọn '$\texttt{1c}\ \texttt{2c}\ \texttt{3c}\ \texttt{4c}\ \texttt{3b}\ V_{\texttt{1b}}$' và '$\texttt{1a}\ \texttt{2a}\ \texttt{3a}\ \texttt{4a}\ \texttt{2b}\ V_{\texttt{1b}}$', trong đó $V_{\texttt{1b}}$ là một mục thứ cấp.

**209.** *[20]* Cải thiện cây tìm kiếm (93) theo cùng cách mà (100) cải thiện trên (91), bằng cách xét hai cặp song đôi (bipairs) của (92).

**210.** *[21]* Một "bộ ba song đôi" (bitriple) $(\alpha, \beta, \gamma; \alpha', \beta', \gamma')$ là tương tự như một cặp song đôi (bipair), nhưng với (97) được thay bằng $\alpha + \beta + \gamma = \alpha' + \beta' + \gamma'$. Làm thế nào ta có thể sửa đổi một bài toán phủ chính xác sao cho nó loại trừ tất cả các nghiệm mà trong đó các tùy chọn $\alpha'$, $\beta'$, và $\gamma'$ cùng đồng thời có mặt?

**211.** *[20]* Các tùy chọn trong cách phát biểu của chính văn cho bài toán cặp Langford có bất kỳ cặp song đôi nào không? Thế còn bài toán $n$ quân hậu thì sao? Và cả sudoku nữa?

▶ **212.** *[M21]* Nếu các mục sơ cấp của một bài toán phủ chính xác đã được sắp thứ tự tuyến tính, ta có thể nói rằng cặp song đôi $(\alpha, \beta; \alpha', \beta')$ là chính tắc (canonical) nếu (i) mục nhỏ nhất trong cả bốn tùy chọn xuất hiện trong $\alpha$ và $\alpha'$; và (ii) tùy chọn $\alpha$ nhỏ hơn theo thứ tự từ điển so với tùy chọn $\alpha'$, khi các mục của chúng được liệt kê theo thứ tự tăng dần.
- **a)** Chứng minh rằng Định lý S áp dụng được cho các lớp phủ chính xác là mạnh (strong) theo định nghĩa về tính chính tắc này. *Gợi ý:* Hãy chỉ ra rằng nó là một trường hợp đặc biệt của định nghĩa trong chính văn.
- **b)** Một thứ tự như vậy có biện minh cho các lựa chọn được thực hiện trong (99) không?

**213.** *[M21]* Nếu $\pi$ và $\pi'$ là hai phân hoạch của cùng một tập hợp, ta nói rằng $\pi < \pi'$ nếu xâu tăng trưởng hạn chế (restricted growth string) của $\pi$ nhỏ hơn theo thứ tự từ điển so với xâu tăng trưởng hạn chế

<!-- [Vol. 4B | Book Page 151 | PDF Page 171] -->
<a id="page-151"></a>

của $\pi'$. Cho $(\alpha, \beta; \alpha', \beta')$ là một cặp song đôi chính tắc theo nghĩa của bài tập 212. Đồng thời gọi $\pi$ là một phân hoạch của các mục sao cho $\alpha$ và $\beta$ là hai trong số các khối của nó, và gọi $\pi'$ là cùng phân hoạch đó nhưng với $\alpha'$ và $\beta'$ được thay thế vào. Có phải $\pi < \pi'$ không?

▶ **214.** *[21]* Dưới các giả thiết của Định lý S, làm thế nào có thể tìm được tập hợp tất cả các nghiệm của một bài toán phủ chính xác từ tập hợp tất cả các nghiệm mạnh?

▶ **215.** *[M30]* Bài toán ghép cặp hoàn hảo trên đồ thị đầy đủ $K_{2q+1}$ là bài toán X2C có $2q + 1$ mục sơ cấp $\{0, \dots, 2q\}$ và $\binom{2q+1}{2}$ tùy chọn '$i\ j$' với $0 \le i < j \le 2q$.
- **a)** Có bao nhiêu cặp song đôi hiện diện trong bài toán này?
- **b)** Ta nói rằng $(i, j, k, l)$ bị *loại trừ* (excluded) nếu có một cặp song đôi chính tắc $(\alpha, \beta; \alpha', \beta')$ mà $\alpha' = \text{'$i\ j$'}$ và $\beta' = \text{'$k\ l$'}$. Hãy chứng minh rằng, bất kể thứ tự của các tùy chọn ra sao, số lượng các bộ bốn bị loại trừ bằng $2/3$ số lượng các cặp song đôi.
- **c)** Những bộ bốn nào bị loại trừ khi các tùy chọn được sắp theo thứ tự từ điển?
- **d)** Ta giảm khối lượng tìm kiếm bằng cách đưa vào một mục thứ cấp $(i, j, k, l)$ cho mỗi bộ bốn bị loại trừ, và nối thêm nó vào các tùy chọn cho '$i\ j$' và '$k\ l$'. Hãy mô tả cây tìm kiếm khi điều này đã được thực hiện cho các bộ bốn của (c).
- **e)** Chứng minh rằng chỉ cần $\Theta(q^3)$ bộ bốn bị loại trừ là đủ để thu được cây tìm kiếm đó.
- **f)** Hãy sắp thứ tự các tùy chọn một cách khéo léo sao cho cây tìm kiếm chỉ có $2q + 1$ nút.
- **g)** Cần bao nhiêu bộ bốn bị loại trừ là đủ để thu được cây tìm kiếm *đó*?

**216.** *[25]* Tiếp tục bài tập 215, hãy thử nghiệm với các cây tìm kiếm thu được bằng cách (i) chọn một thứ tự *ngẫu nhiên* của các tùy chọn, và (ii) chỉ sử dụng $m$ trong số các bộ bốn bị loại trừ bởi thứ tự đó (cũng lại được chọn ngẫu nhiên).

**217.** *[M32]* Một *cặp song đôi các pentomino* $(\alpha, \beta; \alpha', \beta')$ là một cấu hình chẳng hạn như

![Exercise 217 bipair of pentominoes](../../assets/vol4b/ex_7_2_2_1_217.png)

trong đó hai pentomino chiếm giữ một vùng 10 ô theo hai cách khác nhau. Trong ví dụ này ta có thể viết $\alpha = \text{S} + 00 + 01 + 11 + 12 + 13$, $\beta = \text{Y} + 02 + 03 + 04 + 05 + 14$, $\alpha' = \text{S} + 04 + 05 + 12 + 13 + 14$, $\beta' = \text{Y} + 00 + 01 + 02 + 03 + 11$; do đó $\alpha + \beta = \alpha' + \beta'$ như trong (97).

Hãy biên soạn một danh mục đầy đủ gồm tất cả các cặp song đôi khả dĩ với các pentomino phân biệt. Đặc biệt, hãy chỉ ra rằng mỗi hình trong số mười hai pentomino đều tham gia vào ít nhất một cặp song đôi như vậy. (Rất khó để làm việc này bằng tay mà không bỏ sót bất cứ thứ gì. Một cách tiếp cận tốt là khai thác phương trình $\alpha - \alpha' = -(\beta - \beta')$: Trước hết hãy tìm tất cả các giá trị độ lệch $\pm(\alpha - \alpha')$ cho từng hình trong mười hai pentomino một cách riêng lẻ; sau đó nghiên cứu tất cả các độ lệch được chia sẻ bởi hai hoặc nhiều hình trong số chúng. Chẳng hạn, cả hai pentomino $\text{S}$ và $\text{Y}$ đều có $00 + 01 - 04 - 05 + 11 - 14$ nằm trong số các độ lệch của chúng.)

▶ **218.** *[20]* Tại sao $i$ phải không có màu, trong định nghĩa về "sự ép buộc" (forcing) của Thuật toán P?

**219.** *[20]* Giả sử $p$ và $q$ là các mục sơ cấp của một bài toán XCC, và mọi tùy chọn chứa $p$ hoặc $q$ đều bao gồm một thể hiện không màu của hoặc $i$ hoặc $j$ (hoặc cả hai), trong đó $i$ và $j$ là các mục khác; tuy nhiên $p$ và $q$ không bao giờ xuất hiện trong cùng một tùy chọn. Hãy chứng minh rằng mọi tùy chọn chứa $i$ hoặc $j$, nhưng không chứa cả $p$ lẫn $q$, đều có thể được loại bỏ mà không làm thay đổi bài toán.

**220.** *[28]* Bước P5 của Thuật toán P cần mô phỏng bước C5 của Thuật toán C, để xem liệu có mục sơ cấp nào sẽ mất đi tất cả các tùy chọn của nó hay không. Hãy mô tả chi tiết những gì cần phải làm.

**221.** *[23]* Sau khi tất cả các tùy chọn bắt đầu bằng mục $i$ đã được kiểm tra ở bước P5, những tùy chọn bị phát hiện là bị nghẽn (blocked) sẽ xuất hiện trên một ngăn xếp, bắt đầu tại $S$. Hãy giải thích cách xóa chúng. *Cẩn thận:* Bài toán có thể trở nên vô nghiệm khi một tùy chọn biến mất.

**222.** *[22]* Trước khi mục $i$ bị xóa ở bước P7, nó phải được loại bỏ khỏi mọi tùy chọn chứa $S$, bằng cách đổi nút tương ứng thành một nút đệm (spacer). Tất cả các tùy chọn liên quan đến $i$ nhưng không liên quan đến $S$ cũng phải bị xóa. Hãy trình bày rõ các chi tiết ở mức thấp của quá trình này.

<!-- [Vol. 4B | Book Page 152 | PDF Page 172] -->
<a id="page-152"></a>

**223.** *[20]* Hãy cài đặt pha xuất kết quả của Thuật toán P (bước P10).

▶ **224.** *[M21]* Xây dựng một bài toán phủ chính xác có $O(n)$ tùy chọn khiến cho Thuật toán P phải thực hiện $n$ vòng rút gọn (tức là nó thực thi bước P2 $n$ lần).

**225.** *[21]* Tại sao Thuật toán P loại bỏ 235 tùy chọn trong bài toán pentomino $6 \times 10$, nhưng chỉ loại bỏ 151 tùy chọn trong trường hợp "một mặt" $6 \times 15$?

**226.** *[M20]* Giả sử rằng $a_1 \dots a_{2n}$ là một cách ghép cặp Langford, và đặt $a_k' = a_{2n+1-k}$ sao cho $a_1' \dots a_{2n}'$ là đảo ngược của $a_1 \dots a_{2n}$. Có mối liên hệ hiển nhiên nào giữa các tổng
$$\Sigma_1 = \sum_{k=1}^{2n} k a_k,\quad \Sigma_1' = \sum_{k=1}^{2n} k a_k',\quad \Sigma_2 = \sum_{k=1}^{2n} k^2 a_k,\quad \Sigma_2' = \sum_{k=1}^{2n} k^2 a_k'\text{ không?}$$
Thế còn các tổng tương tự $S = \sum_{k=1}^{2n} k a_k^2$ và $S' = \sum_{k=1}^{2n} k (a_k')^2$ thì sao?

**227.** *[10]* Cần gán chi phí nào cho tùy chọn (16), để cực tiểu hóa (a) $\Sigma_2$? (b) $S$?

**228.** *[M30]* Các cách ghép cặp Langford cho $n = 16$ làm cực tiểu hóa $\Sigma_2$ hóa ra lại chính là 12,016 cách ghép cặp làm cực tiểu hóa $\Sigma_1$; và các đảo ngược của chúng hóa ra lại chính là 12,016 cách ghép cặp làm *cực đại hóa* cả $\Sigma_2$ lẫn $\Sigma_1$. Điều này có đáng ngạc nhiên không cơ chứ?

▶ **229.** *[25]* Những cách ghép cặp Langford nào cho $n = 16$ là nhỏ nhất và lớn nhất theo thứ tự từ điển?

**230.** *[20]* Giải thích làm thế nào Thuật toán $\text{X}^\$$, vốn *cực tiểu hóa* tổng chi phí của các tùy chọn, cũng có thể được dùng để *cực đại hóa* tổng đó, trong những bài toán giống như bài toán của Hình 74.

**231.** *[21]* Điểm số kiểu $\text{SCRABBLE}^{\circledR}$ tối đa mà bạn có thể đạt được bằng cách điền vào lưới dưới đây bằng các từ 4 chữ cái và 5 chữ cái đều nằm trong số (a) 1000 (b) 2000 (c) 3000 từ phổ biến nhất của tiếng Anh có bấy nhiêu chữ cái là bao nhiêu?

![Exercise 231 Scrabble-like grid and letter values](../../assets/vol4b/ex_7_2_2_1_231.png)

Chẳng hạn, $\texttt{WATCH}|\texttt{AGILE}|\texttt{RADAR}|\texttt{TREND}$ ghi được $26 + 10 + 7 + 18 + 14 + 9 + 5 + 7 + 24$ điểm.

**232.** *[20]* Các chi phí được cung cấp cho Thuật toán $\text{X}^\$$ phải là các số nguyên không âm; nhưng $d(i, j)$ trong bài toán 16 quân hậu của Hình 74 không bao giờ là một số nguyên. Liệu có ổn không nếu sử dụng $\$\lfloor d(i, j) \rfloor$ thay vì $\$d(i, j)$ làm chi phí đặt một quân hậu vào ô $(i, j)$?

**233.** *[20]* Hãy cực tiểu hóa và cực đại hóa *tích* của 16 khoảng cách quân hậu, chứ không phải tổng.

**234.** *[M20]* Cách đặt có chi phí tối thiểu của $n$ quân hậu không tấn công nhau là gì khi chi phí của một quân hậu ở ô $(i, j)$ là $\$d(i, j)^2$, tức *bình phương* khoảng cách của nó tính từ tâm?

▶ **235.** *[21]* Giải bài toán của Hình 74 sử dụng các chi phí (nguyên) $\$4d(i, j)^4$.

▶ **236.** *[M41]* Khi chi phí của một quân hậu ở ô $(i, j)$ là $\$d(i, j)^N$, với các giá trị của $N$ ngày càng lớn, các nghiệm có chi phí tối thiểu của bài toán $n$ quân hậu rốt cuộc sẽ hội tụ về một mẫu hình cố định. Và những nghiệm "tối hậu" đó hóa ra lại khá cuốn hút—thật vậy, họ nghiệm này có thể nói là đẹp nhất trong tất cả! Chẳng hạn, trường hợp $n = 16$, được minh họa ở đây, thực sự có thể được khám phá bằng tay chỉ với vài phút suy nghĩ tập trung. Hãy để ý rằng nó đối xứng kép và "bo tròn" rất đẹp.

Hãy khám phá những cách đặt tối ưu như vậy cho càng nhiều giá trị $n$ càng tốt (*không* làm bằng tay).

![Exercise 236 optimum 16-queens placement](../../assets/vol4b/ex_7_2_2_1_236.png)

▶ **237.** *[M21]* Đúng hay sai: Hai nghiệm của bài toán hình vuông nguyên tố trong chính văn không thể có cùng tích trừ khi chúng là chuyển vị của nhau.

<!-- [Vol. 4B | Book Page 153 | PDF Page 173] -->
<a id="page-153"></a>

**238.** *[24]* Tìm các mảng $3 \times n$ được điền bằng các số nguyên tố 3 chữ cái và $n$ chữ số phân biệt, với $3 \le n \le 7$, có tích nhỏ nhất và lớn nhất có thể.

▶ **239.** *[M27]* Cho một họ $\{S_1, \dots, S_m\}$ các tập con của $\{1, \dots, n\}$, cùng với các trọng số dương $(w_1, \dots, w_m)$, bài toán *phủ tập hợp tối ưu* (optimum set cover) yêu cầu tìm một cách có tổng trọng số nhỏ nhất để phủ $\{1, \dots, n\}$ bằng một hợp của các $S_j$. Hãy phát biểu bài toán này thành một bài toán *phủ chính xác tối ưu*, thích hợp để giải bằng Thuật toán $\text{X}^\$$. *Gợi ý:* Hãy cực đại hóa trọng số của tất cả các tập hợp *không* tham gia vào lớp phủ.

**240.** *[16]* Những tùy chọn 6 bang khả dụng nào bao gồm cả $\texttt{MT}$ và $\texttt{TX}$ trong bài toán phân hoạch Hoa Kỳ?

**241.** *[21]* Việc tiền xử lý bằng Thuật toán P có loại bỏ được tùy chọn vô dụng (114) không?

▶ **242.** *[M23]* Mở rộng thuật toán của bài tập 7.2.2–78 sao cho nó chỉ thăm các đồ thị con không cắt rời các vùng liên thông có kích thước không phải là một tổng của các số nguyên trong $[L \mathinner{\ldotp\ldotp} U)$.

**243.** *[M20]* Giả sử rằng mỗi mục $i$ của một bài toán XCC đã được cho một *trọng số* $w_i$, và mọi nghiệm của bài toán đều liên quan đến đúng $d$ tùy chọn. Nếu chi phí của mỗi tùy chọn là $\$(x^2)$, trong đó $x$ là tổng các trọng số của tùy chọn đó, hãy chứng minh rằng mọi nghiệm có chi phí tối thiểu cũng đồng thời làm cực tiểu hóa $\sum_{k=1}^d (x_k - r)^2$, với bất kỳ số thực $r$ cho trước nào.

**244.** *[M21]* Các đồ thị con cảm sinh $G|U$ của một đồ thị hoặc đồ thị có hướng $G$ có một *chi phí nội tại* (interior cost), được định nghĩa là số cặp đỉnh có thứ tự trong $U$ *không* kề nhau. Chẳng hạn, chi phí nội tại của tùy chọn (114) là 20, tức giá trị lớn nhất có thể đối với sáu đỉnh liên thông của một đồ thị vô hướng.

Xét bất kỳ bài toán phủ chính xác nào có các mục là các đỉnh của $G$, và có các tùy chọn đều chứa đúng $t$ mục. Đúng hay sai: Một nghiệm làm cực tiểu hóa tổng các chi phí nội tại cũng đồng thời làm cực tiểu hóa tổng các chi phí ngoại tại (exterior costs), như được định nghĩa trong chính văn.

**245.** *[23]* Mở rộng đồ thị Hoa Kỳ bằng cách thêm một đỉnh thứ 49, $\texttt{DC}$, kề với $\texttt{MD}$ và $\texttt{VA}$. Hãy phân hoạch đồ thị này thành bảy thành phần liên thông, (a) tất cả đều có kích thước 7, loại bỏ ít cạnh nhất có thể; (b) có kích thước bất kỳ, làm cân bằng dân số của chúng nhất có thể.

**246.** *[22]* Phân hoạch đồ thị bên trái trong (116) có một thành phần kỳ dị nối $\texttt{AZ}$ với $\texttt{ND}$ và $\texttt{OK}$, mà không đi qua $\texttt{NM}$, $\texttt{CO}$, hay $\texttt{UT}$. Liệu ta có thu được các nghiệm trông hợp lý hơn không nếu ta giữ nguyên các tùy chọn đó, nhưng cực tiểu hóa các chi phí ngoại tại thay vì bình phương dân số? (Tức là, ở bên trái ta sẽ xét 34,111 tùy chọn có dân số trong đoạn $[37 \mathinner{\ldotp\ldotp} 39]$ triệu, cộng với hai tùy chọn bao gồm New York, New England, và có thể cả New Jersey. Các tùy chọn của ví dụ bên phải sẽ lại là các tập con liên thông có dân số trong đoạn $[50.5 \mathinner{\ldotp\ldotp} 51.5]$ triệu.)

Hãy xét cả việc cực tiểu hóa các chi phí *nội tại*, như được định nghĩa trong bài tập 244.

**247.** *[23]* Hãy chỉ định bước $\text{C1}^\$$, thay thế cho bước C1 khi Thuật toán C được mở rộng thành Thuật toán $\text{C}^\$$. Hãy sửa đổi các chi phí tùy chọn đã cho, nếu cần, bằng cách gán một khoản "thuế" cho mỗi mục sơ cấp và giảm chi phí của mỗi tùy chọn đi một lượng bằng tổng các khoản thuế đánh trên các mục của nó. Các chi phí mới này phải không âm; và mỗi mục sơ cấp phải thuộc về ít nhất một tùy chọn mà chi phí của nó bây giờ bằng không. Hãy đảm bảo tuân thủ điều kiện (118).

**248.** *[22]* Đặt $\vartheta = T - C_l$ ở bước $\text{C3}^\$$, trong đó $T$ là ngưỡng cắt tỉa hiện tại và $C_l$ là chi phí của nghiệm bộ phận hiện tại ở các mức nhỏ hơn $l$. Hãy giải thích cách chọn một mục đang hoạt động $i$ nhiều khả năng thuộc về ít tùy chọn có chi phí $< \vartheta$ nhất. Thay vì tốn thời gian thực hiện việc tìm kiếm toàn bộ, hãy giả sử một cách thận trọng rằng có $\texttt{LEN}(i)$ mục như vậy, sau khi kiểm chứng rằng mục $i$ có ít nhất $L$ tùy chọn như thế, trong đó $L$ là một tham số.

**249.** *[21]* Một tập hợp gồm $dk$ chi phí, với $0 \le c_1 \le c_2 \le \dots \le c_{dk}$, được gọi là xấu nếu $c_k + c_{2k} + \dots + c_{dk} \ge \theta$. Hãy thiết kế một "thuật toán trực tuyến" (online algorithm) nhận diện một tập xấu nhanh nhất có thể, khi các chi phí được biết lần lượt từng cái một theo thứ tự tùy ý.

<!-- [Vol. 4B | Book Page 154 | PDF Page 174] -->
<a id="page-154"></a>

Chẳng hạn, giả sử $d = 6$, $k = 2$, và $\theta = 16$. Nếu các chi phí xuất hiện theo thứ tự $(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8)$, thuật toán của bạn phải dừng lại sau khi nhìn thấy số 2.

**250.** *[21]* Người dùng Thuật toán $\text{C}^\$$ được phép cung cấp các gợi ý giúp tăng tốc quá trình tính toán, bằng cách chỉ định (i) một tập hợp $Z$ gồm các ký tự, sao cho mỗi phần tử của $Z$ là ký tự đầu tiên của đúng một mục sơ cấp trong mỗi tùy chọn; đồng thời (ii) một số $z > 0$, có nghĩa là mỗi tùy chọn chứa đúng $z$ mục sơ cấp có tên *không* bắt đầu bằng một ký tự trong $Z$. (Chẳng hạn, $Z = \{p, r, c, b\}$ trong các tùy chọn sudoku (30); $z = 1$ trong các tùy chọn (110). Trong các tùy chọn (16) cho các cặp Langford, ta có thể đổi tên của mỗi mục số $i$ thành '$!i$', rồi đặt $Z = \{!\}$ và $z = 2$.) Hãy giải thích cách sử dụng những gợi ý này để cung cấp một phép kiểm tra cắt tỉa sớm ở đầu bước $\text{C3}^\$$, như đã giải thích trong chính văn.

**251.** *[18]* Nếu một bài toán cho trước là giải được, khi nào Thuật toán Z phát hiện ra sự kiện đó lần đầu tiên?

▶ **252.** *[20]* Thuật toán Z tạo ra ZDD (120) từ các tùy chọn (121) nếu bước Z3 chỉ đơn giản chọn mục ngoài cùng bên trái $i_1 = \texttt{RLINK}(0)$ thay vì sử dụng heuristic MRV. ZDD nào sẽ thu được nếu phương pháp của bài tập 9 được sử dụng để thay thế?

▶ **253.** *[21]* Hãy mở rộng Thuật toán Z sao cho nó báo cáo tổng số lượng nghiệm.

▶ **254.** *[28]* Chữ ký (signature) $\sigma$ được tính bởi Thuật toán Z ở bước Z2 được giả định là đặc trưng hoàn toàn cho bài toán con hiện tại. Nó chứa một bit cho mỗi mục sơ cấp, cho biết mục đó có còn cần phải được phủ nữa hay không.
- **a)** Giải thích tại sao một bit là không đủ đối với các mục thứ cấp có màu.
- **b)** Đề xuất một cách tốt để cài đặt việc tính toán $\sigma$.
- **c)** Thuật toán C sử dụng các phép toán $\text{hide}'$ và $\text{unhide}'$ trong (50)–(57), nhằm tránh các truy cập bộ nhớ không cần thiết vào các nút dành cho những mục thứ cấp. Hãy giải thích tại sao Thuật toán Z lại không muốn sử dụng các tối ưu hóa đó. *Gợi ý:* Thuật toán Z cần biết liệu danh sách tùy chọn của một mục thứ cấp có rỗng hay không.
- **d)** Khi danh sách của mục $i$ được làm thuần khiết (purified), các tùy chọn mang màu sai của nó bị loại bỏ khỏi các danh sách khác. Nhưng chúng *vẫn nằm lại* trên danh sách $i$, để được hoàn tác làm thuần khiết (unpurified) sau đó. Vậy làm thế nào Thuật toán Z có thể biết được khi nào danh sách $i$ không còn liên quan đến bài toán con hiện tại nữa?

**255.** *[HM29]* Hãy biểu diễn số lượng chính xác các phép cập nhật được thực hiện bởi Thuật toán Z khi nó tìm các cặp ghép hoàn hảo của $K_N$, cũng như số lượng chính xác các nút ZDD được tạo ra, theo các số Fibonacci. *Gợi ý:* Xem bài tập 193.

▶ **256.** *[M23]* Hành vi của Thuật toán Z là gì khi nó được yêu cầu tìm tất cả các cặp ghép hoàn hảo của đồ thị "kỳ dị" (89)?

▶ **257.** *[21]* Thuật toán Z hoạt động thế nào trên bài toán phủ chính xác "cực trị", với $n$ mục và $2^n - 1$ tùy chọn? (Xem phần thảo luận trước (82).)
- **a)** Những chữ ký nào được tạo thành ở bước Z2?
- **b)** Hãy vẽ sơ đồ ZDD, tương tự như (123), khi $n = 4$.

**258.** *[HM21]* Thuật toán Z thực hiện bao nhiêu phép cập nhật, trong bài toán cực trị đó?

**259.** *[M25]* Bài tập 196 phân tích hành vi của Thuật toán X trên bài toán hoán vị bị chặn được xác định bởi $a_1 \dots a_n$. Hãy chỉ ra rằng Thuật toán Z nhanh hơn đáng kể, bằng cách xác định số lượng bản ghi nhớ (memos), số nút ZDD, và số phép cập nhật khi $a_1 a_2 \dots a_{n-1} a_n$ là (a) $n\ n \dots n\ n$ [với $n!$ nghiệm]; (b) $2\ 3 \dots n\ n$ [với $2^{n-1}$ nghiệm]. Giả sử rằng các mục là $X_1$, $X_2$, $\dots$, $X_n$, $Y_1$, $Y_2$, $\dots$, $Y_n$, theo đúng thứ tự đó.

**260.** *[M21]* Các bài tập 14 và 201 là những bài toán ghép cặp hai phía liên quan đến việc chọn chỗ ngồi quanh một bàn tròn. Hãy kiểm nghiệm thực nghiệm Thuật toán Z trên các bài toán đó, và chỉ ra rằng nó giải được bài toán sau trong thời gian tuyến tính (mặc dù có số lượng nghiệm tăng theo hàm mũ).

<!-- [Vol. 4B | Book Page 155 | PDF Page 175] -->
<a id="page-155"></a>

▶ **261.** *[23]* Cho $G$ là một đồ thị có hướng không chu trình, với các đỉnh nguồn $S$ và các đỉnh đích $T$.
- **a)** Sử dụng Thuật toán C (hoặc Z) để tìm tất cả các tập hợp gồm $m$ đường đi rời nhau theo đỉnh từ $S$ đến $T$.
- **b)** Đồng thời tìm tất cả các tập hợp đường đi như vậy từ $s_k$ đến $t_k$ với $1 \le k \le m$, khi biết $s_k$ và $t_k$.
- **c)** Áp dụng (a) để tìm tất cả các tập hợp gồm $n - 1$ đường đi rời nhau đi vào một hình vuông $n \times n$ tại cạnh phía bắc hoặc phía đông, tiến bước theo các bước đi về hướng nam và/hoặc hướng tây, rồi đi ra tại cạnh phía nam hoặc phía tây, tránh các góc. (Một ví dụ ngẫu nhiên $16 \times 16$ được hiển thị.)

![Exercise 261 disjoint paths in a square and knight paths](../../assets/vol4b/ex_7_2_2_1_261.png)

- **d)** Áp dụng (b) để tìm tất cả các đường đi hướng xuống, rời nhau theo đỉnh của tám quân mã xuất phát ở hàng trên cùng của một bàn cờ vua và kết thúc ở hàng dưới cùng theo thứ tự ngược lại.

▶ **262.** *[M23]* Một trong những ưu điểm của Thuật toán Z là một ZDD cho phép ta sinh *các nghiệm ngẫu nhiên phân bố đều*. (Xem các nhận xét tiếp sau 7.1.4–(13).)
- **a)** Xác định số lượng nút ZDD được xuất ra bởi Thuật toán Z cho tập hợp tất cả các cách lát domino của $S_n$, trong đó $S_n$ là hình dạng thu được sau khi các tam giác vuông cạnh 7 đã bị cắt bỏ khỏi mỗi góc của một hình chữ nhật $16 \times n$:

![Exercise 262a domino tilings of Sn](../../assets/vol4b/ex_7_2_2_1_262a.png)

  Có bao nhiêu cách lát khả dĩ cho $S_{16}$ (viên kim cương Aztec cấp 8)? Thế còn cho $S_{32}$?
- **b)** Tương tự, hãy xác định kích thước ZDD cho họ tất cả các cách lát hình thoi của $T_n$—tức lưới $\textit{simplex}(n + 16, n + 8, 16, n + 8, 0, 0, 0)$, một hình lục giác có các cạnh $(8, 8, n, 8, 8, n)$:

![Exercise 262b diamond tilings of Tn](../../assets/vol4b/ex_7_2_2_1_262b.png)

**263.** *[24]* Hãy so sánh yêu cầu về thời gian và không gian của các Thuật toán C và Z khi chúng được áp dụng cho (a) bài toán 16 quân hậu; (b) các pentomino, như trong các bài tập 271 và 274; (c) bài toán hình tam giác của MacMahon, như trong bài tập 126; (d) các dãy de Bruijn suy rộng của bài tập 95; (e) bài toán "cầu thang từ lệch phải" của bài tập 90; (f) bài toán "tìm từ" $6 \times 6$ của bài tập 105; (g) bài toán kakuro trong bài tập 431.

**264.** *[M21]* Giả sử bước Z3 luôn chọn mục đang hoạt động đầu tiên $i = \texttt{RLINK}(0)$, thay vì sử dụng heuristic MRV, trừ khi có một mục đang hoạt động khác có $\texttt{LEN}(i) = 0$. Hãy chứng minh rằng khi đó Thuật toán Z sẽ xuất ra một ZDD *có thứ tự* (ordered ZDD).

▶ **265.** *[22]* Chứng minh rằng Thuật toán Z sẽ không bao giờ tạo ra các nút ZDD giống hệt nhau $(\bar{o}_i \mathbin{?} l_i : h_i) = (\bar{o}_j \mathbin{?} l_j : h_j)$ với $i \ne j$, nếu tất cả các mục đều là sơ cấp. Nhưng các mục thứ cấp *có thể* gây ra các nút trùng lặp.
