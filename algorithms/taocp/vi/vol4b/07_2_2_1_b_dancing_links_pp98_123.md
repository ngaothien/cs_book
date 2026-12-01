<!-- [Vol. 4B | Book Page 98 | PDF Page 118] -->
<a id="page-98"></a>

  ngược lại thực hiện $\text{commit}(p, j)$ và đặt $p \leftarrow p + 1$. (Vòng lặp này phủ hoặc cam kết các mục $\ne i$ trong tùy chọn có chứa $x_l$.) Đặt $l \leftarrow l + 1$ và quay lại M2.
- **M7.** [Thử lại.] Đặt $p \leftarrow x_l - 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \texttt{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \texttt{DLINK}(p)$; ngược lại nếu $j \le N_1$, đặt $\texttt{BOUND}(j) \leftarrow \texttt{BOUND}(j) + 1$, $p \leftarrow p - 1$, và thực hiện $\text{uncover}'(j)$ nếu $\texttt{BOUND}(j)$ giờ đây bằng $1$; ngược lại thực hiện $\text{uncommit}(p, j)$ và đặt $p \leftarrow p - 1$. (Vòng lặp này bỏ phủ hoặc hủy cam kết các mục $\ne i$ trong tùy chọn có chứa $x_l$, sử dụng thứ tự đảo ngược.) Đặt $x_l \leftarrow \texttt{DLINK}(x_l)$ và quay lại M5.
- **M8.** [Khôi phục $i$.] Nếu $\texttt{BOUND}(i) = \texttt{SLACK}(i) = 0$, bỏ phủ mục $i$ bằng cách sử dụng (52). Ngược lại hãy gọi $\text{untweak}(l)$ (xem (71)), hoặc $\text{untweak}'(l)$ nếu $\texttt{BOUND}(i) = 0$. Đặt $\texttt{BOUND}(i) \leftarrow \texttt{BOUND}(i) + 1$.
- **M9.** [Rời khỏi mức $l$.] Kết thúc nếu $l = 0$. Ngược lại đặt $l \leftarrow l - 1$. Nếu $x_l \le N$, đặt $i \leftarrow x_l$, $p \leftarrow \texttt{LLINK}(i)$, $q \leftarrow \texttt{RLINK}(i)$, $\texttt{RLINK}(p) \leftarrow \texttt{LLINK}(q) \leftarrow i$, và chuyển sang M8. (Bước đó tái kích hoạt $i$.) Ngược lại đặt $i \leftarrow \texttt{TOP}(x_l)$ và chuyển sang M7. $\blacksquare$

#### \*Phân tích Thuật toán X

Bây giờ chúng ta hãy đi vào định lượng, và xem chúng ta thực sự có thể *chứng minh* được điều gì về thời gian chạy của các thuật toán này.

Để đơn giản, chúng ta sẽ bỏ qua các ràng buộc màu và chỉ xem xét Thuật toán X, khi nó tìm tất cả các lời giải cho một bài toán phủ chính xác, trong đó bài toán được xác định theo một ma trận $M \times N$ gồm các số $0$ và $1$ là $A$ chẳng hạn như (5).

Chúng ta sẽ giả sử rằng bài toán là *nghiêm ngặt* (*strict*), theo nghĩa là không có hai hàng nào của ma trận giống hệt nhau, và không có hai cột nào của ma trận giống hệt nhau. Bởi vì nếu có hai hay nhiều hàng hoặc cột bằng nhau, chúng ta chỉ cần giữ lại một trong số chúng; rất dễ liên hệ tất cả các lời giải của bài toán ban đầu $A$ với các lời giải của bài toán đã rút gọn $A'$ này. (Xem bài tập 179.)

Mục tiêu đầu tiên của chúng ta sẽ là tìm một cận trên cho số lượng các nút trong cây tìm kiếm, như một hàm của số lượng hàng của $A$ (số lượng các tùy chọn). Cận trên này tăng theo hàm mũ, bởi vì bài toán phủ chính xác có thể có rất nhiều lời giải; nhưng chúng ta sẽ thấy rằng nó thực sự không thể quá lớn.

Vì mục đích này, chúng ta sẽ định nghĩa *hàm ngày tận thế* (*doomsday function*) $D(n)$, có tính chất là cây tìm kiếm cho mọi bài toán phủ chính xác nghiêm ngặt với $n$ tùy chọn có nhiều nhất $D(n)$ nút, khi Thuật toán X sử dụng heuristic MRV trong bước X3.

Cây tìm kiếm có một nút gốc được đánh nhãn bằng ma trận ban đầu $A$, và các nút khác của nó được định nghĩa một cách đệ quy: Khi một nút tại mức $l$ được đánh nhãn bằng một bài toán con mà đối với nó bước X3 thực hiện một phép phân nhánh $t$ ngả, nút đó có $t$ cây con, mà gốc của chúng được đánh nhãn bởi bài toán đã rút gọn còn lại sau khi bước X4 đã phủ mục $i$ và sau khi bước X5 đã tùy chọn phủ một hoặc nhiều mục $j$ khác, ứng với $t$ lựa chọn khác nhau của $x_l$.

Chẳng hạn, dưới đây là cây tìm kiếm hoàn chỉnh khi $A$ là ma trận của (5):

![Complete search tree when A is the matrix of (5)](../../assets/vol4b/fig_7_2_2_1_p98_tree.png)

<!-- [Vol. 4B | Book Page 99 | PDF Page 119] -->
<a id="page-99"></a>

(Mỗi ma trận và ma trận con trong sơ đồ này đều đã được đóng khung bằng một đường viền màu xám nhạt. Nút ở góc dưới bên trái minh họa một ma trận con $0 \times 1$, nơi thuật toán đã phải quay lui bởi vì nó không có cách nào để phủ cột còn lại. Nút ở góc dưới bên phải minh họa một ma trận con $0 \times 0$, tình cờ lại là một lời giải cho bài toán $1 \times 2$ ở phía trên nó.) Nếu muốn, chúng ta có thể *rút gọn* tất cả các ma trận con bằng cách khử các cột lặp lại, mặc dù Thuật toán X không làm điều này; khi đó chúng ta thu được các bài toán phủ chính xác *nghiêm ngặt* tại mọi nút của cây tìm kiếm:

![Search tree with reduced strict submatrices (73)](../../assets/vol4b/eq_7_2_2_1_73.png)

$$\tag{73}$$

Một phép phân nhánh $t$ ngả hàm ý rằng ma trận $A$ có một cấu trúc nhất định. Chúng ta biết rằng có một cột nào đó, giả sử $i_1 = i$, có số $1$ ở đúng $t$ hàng, giả sử $o_1$, $\dots$, $o_t$, và rằng *mọi* cột đều chứa ít nhất $t$ số $1$. Khi chúng ta phân nhánh trên hàng $o_p$, với $1 \le p \le t$, bài toán đã rút gọn xác định cây con thứ $p$ sẽ giữ lại tất cả ngoại trừ $s_p$ hàng của $A$, trong đó $s_p$ là số lượng các hàng giao với $o_p$. Chúng ta có thể sắp thứ tự các hàng sao cho $s_1 \le \cdots \le s_t$. Chẳng hạn, trong (73) ta có $t = 2$ và $s_1 = s_2 = 4$.

Một điều thú vị giờ đây xảy ra: Luôn luôn tồn tại một chỉ số duy nhất $0 \le t' \le t$ sao cho
$$s_p \;=\; t + p - 1, \qquad \text{với } 1 \le p \le t'. \tag{74}$$
Nghĩa là, hoặc $s_1 > t$ và $t' = 0$; hoặc $s_1 = t$ và $t' = 1$ và hoặc ($t = 1$ hoặc $s_2 > t + 1$); hoặc $s_1 = t$ và $s_2 = t + 1$ và $t' = 2$ và hoặc ($t = 2$ hoặc $s_3 > t + 2$); hoặc $\dots$; hoặc $s_1 = t$ và $s_2 = t + 1$ và $\dots$ và $s_t = 2t - 1$ và $t' = t$.

Giả sử, chẳng hạn, rằng $t = 4$ và $s_1 = 4$; chúng ta phải chứng minh rằng $s_2 \ge 5$. Bởi vì $s_1 = 4$, hàng $o_1$ không giao với bất kỳ hàng nào ngoại trừ $\{o_1, \dots, o_t\}$; hệ quả là tùy chọn $o_1$ chỉ bao gồm một mục *đơn lẻ* ‘$i_1$’. Do đó tùy chọn $o_2$ phải chứa ít nhất hai mục, ‘$i_1\ i_2\ \dots$’, nếu không thì bài toán sẽ không nghiêm ngặt. Tuy nhiên, mục mới này xuất hiện trong ít nhất $4$ tùy chọn, mà một trong số đó khác với $o_1$. Vì vậy tùy chọn $o_2$ giao với $5$ tùy chọn trở lên (kể cả chính nó). ĐPCM.

Tương tự, nếu $t = 4$ và $s_1 = 4$ và $s_2 = 5$, bài tập 180 chứng minh rằng $s_3 \ge 6$, và quả thực nó còn chứng minh rằng nhiều điều hơn thế nữa cũng đúng. Chẳng hạn, nếu $t = t' = 4$, sao cho $(s_1, s_2, s_3, s_4) = (4, 5, 6, 7)$ như được đòi hỏi bởi (74), bài tập 180 chứng minh sự tồn tại của các tùy chọn $o_5$, $o_6$, $o_7$ có dạng đặc biệt đơn giản:
$$\begin{gathered}
o_1 = \text{‘}i_1\text{’}; \quad o_2 = \text{‘}i_1\ i_2\text{’}; \quad o_3 = \text{‘}i_1\ i_2\ i_3\text{’}; \quad o_4 = \text{‘}i_1\ i_2\ i_3\ i_4\text{’}; \\
o_5 = \text{‘}i_2\ i_3\ i_4\ \dots\text{’}; \quad o_6 = \text{‘}i_3\ i_4\ \dots\text{’}; \quad o_7 = \text{‘}i_4\ \dots\text{’}.
\end{gathered} \tag{75}$$

Được rồi, giờ chúng ta đã sẵn sàng xây dựng "hàm ngày tận thế" $D(n)$ đã hứa. Nó khởi đầu rất hiền lành,
$$D(0) \;=\; D(1) \;=\; 1; \tag{76}$$
và để thuận tiện chúng ta đặt $D(n) = -\infty$ nếu $n < 0$. Khi $n \ge 2$ định nghĩa là
$$D(n) = \max \bigl\{ d(n, t, t') \bigm| 1 \le t < n \text{ và } 0 \le t' \le t \bigr\}, \tag{77}$$

<!-- [Vol. 4B | Book Page 100 | PDF Page 120] -->
<a id="page-100"></a>

trong đó $d(n, t, t')$ là một cận trên cho kích thước của cây tìm kiếm trên tất cả các bài toán phủ chính xác nghiêm ngặt có $n$ tùy chọn mà các tham số (74) của chúng là $t$ và $t'$. Một cận như vậy,
$$d(n, t, 0) \;=\; 1 + t \cdot D(n - t - 1), \tag{78}$$
xử lý trường hợp $t' = 0$, bởi vì cây tìm kiếm trong trường hợp đó là một phép phân nhánh $t$ ngả

![Search tree for t-way branch with t' = 0 (79)](../../assets/vol4b/eq_7_2_2_1_79.png)

$$\tag{79}$$

và mỗi bài toán con $A_p$ có nhiều nhất $n - t - 1$ tùy chọn.

Công thức cho $t' > 0$ tinh vi hơn, và ít hiển nhiên hơn:
$$d(n, t, t') \;=\; t' + t' \cdot D(n - t - t' + 1) + (t - t') \cdot D(n - t - t' - 1), \quad \text{nếu } 1 \le t' \le t. \tag{80}$$
Nó có thể được biện minh bởi lý thuyết cấu trúc của bài tập 180, sử dụng sự kiện là mỗi nhánh trong $t' - 1$ nhánh đầu tiên đều được theo sau ngay lập tức bởi một nhánh 1 ngả. Chẳng hạn, cây tìm kiếm trông như thế này khi $t = 5$ và $t' = 3$:

![Search tree when t = 5 and t' = 3 (81)](../../assets/vol4b/eq_7_2_2_1_81.png)

$$\tag{81}$$

Ở đây $A_1'$ là cách duy nhất để phủ $i_2$ trong $A_1$, và $A_2'$ là cách duy nhất để phủ $i_3$ trong $A_2$. Các bài toán nghiêm ngặt $A_1'$, $A_2'$, và $A_3$ có nhiều nhất $n - 7$ tùy chọn; $A_4$ và $A_5$ có nhiều nhất $n - 9$ tùy chọn. Do đó (81) có nhiều nhất $3 + 3D(n - 7) + 2D(n - 9)$ nút.

Với một chương trình máy tính đơn giản, (76), (78), và (80) dẫn tới các giá trị

$$\begin{array}{r@{\;=\;}cccccccccccccccccccccc}
n & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 \\
D(n) & 1 & 1 & 2 & 4 & 5 & 6 & 10 & 13 & 17 & 22 & 31 & 41 & 53 & 69 & 94 & 125 & 165 & 213 & 283 & 377 & 501 & 661
\end{array}$$

và hóa ra giá trị cực đại đạt được *duy nhất* khi $t = 4$ và $t' = 0$, với mọi $n \ge 19$. Do đó chúng ta có $D(n) = 1 + 4D(n - 5)$ với mọi $n$ đủ lớn; và thực tế bài tập 181 trưng ra một công thức đơn giản biểu diễn chính xác $D(n)$.

**Định lý E.** *Cây tìm kiếm của một bài toán phủ chính xác nghiêm ngặt với $n$ tùy chọn có $O(4^{n/5}) = O(1.31951^n)$ nút; nó có thể có nhiều tới $\Omega(7^{n/8}) = \Omega(1.27537^n)$ nút.*

*Chứng minh.* Cận trên suy ra từ bài tập 181; cận dưới suy ra từ họ các bài toán trong bài tập 182. $\blacksquare$

[David Eppstein đã tặng định lý này cho tác giả như một lời chúc mừng sinh nhật(!); xem `11011110.github.io/blog/2008/01/10/analyzing-algorithm-x.html`.]

<!-- [Vol. 4B | Book Page 101 | PDF Page 121] -->
<a id="page-101"></a>

Cho đến nay chúng ta mới chỉ đơn giản phân tích số lượng các nút trong cây tìm kiếm của Thuật toán X. Nhưng một số nút có thể tốn kém hơn nhiều so với những nút khác, bởi vì chúng có thể loại bỏ một số lượng lớn bất thường các tùy chọn khỏi các danh sách hiện đang hoạt động.

Vì vậy, chúng ta hãy đào sâu hơn, bằng cách nghiên cứu số lượng các *cập nhật* (*updates*) mà Thuật toán X thực hiện đối với các cấu trúc dữ liệu của nó, cụ thể là số lần mà nó sử dụng phép toán (1) để loại bỏ một phần tử khỏi một danh sách liên kết đôi. (Đây cũng là số lần mà rốt cuộc nó sẽ sử dụng phép toán (2) để *khôi phục* một phần tử.) Chính xác hơn, số lượng cập nhật là số lần $\text{cover}(i)$ được gọi, cộng với số lần mà $\text{hide}(p)$ đặt $\texttt{LEN}(x) \leftarrow \texttt{LEN}(x) - 1$. (Xem (12) và (13).) Tổng thời gian chạy của Thuật toán X, đo bằng mem, thường hóa ra xấp xỉ bằng $13$ lần tổng số lượng cập nhật mà nó thực hiện.

Rất bổ ích khi phân tích số lượng cập nhật được thực hiện khi giải các bài toán phủ chính xác "cực đoan" ("extreme"), nảy sinh khi có $n$ mục và $2^n - 1$ tùy chọn: Những bài toán như vậy có nhiều lời giải nhất và nhiều dữ liệu nhất, bởi vì *mọi* tập hợp con khác rỗng của các mục đều là một tùy chọn. Các lời giải cho những bài toán cực đoan này chính xác là các *phân hoạch tập hợp* — $\varpi_n$ cách khả dĩ để phân hoạch các mục thành các khối rời nhau, mà chúng ta đã nghiên cứu trong Mục 7.2.1.5. Chẳng hạn, khi $n = 3$ các tùy chọn là ‘$1$’, ‘$2$’, ‘$1\ 2$’, ‘$3$’, ‘$1\ 3$’, ‘$2\ 3$’, ‘$1\ 2\ 3$’, và có $\varpi_3 = 5$ lời giải: ‘$1$’, ‘$2$’, ‘$3$’; ‘$1$’, ‘$2\ 3$’; ‘$1\ 2$’, ‘$3$’; ‘$1\ 3$’, ‘$2$’; ‘$1\ 2\ 3$’.

Bất kỳ mục cho trước nào cũng có thể được phủ theo $2^{n-1}$ cách; và nếu chúng ta phủ nó bằng một tùy chọn có kích thước $k$, chúng ta còn lại bài toán cực đoan trên $n - k$ mục còn lại. Do đó Thuật toán X tiến lên $2^{n-1}$ lần từ mức $0$ lên mức $1$, mà sau đó về bản chất nó tự gọi lại chính mình một cách đệ quy. Và tại mức $0$ nó thực hiện một số lượng cập nhật nhất định, giả sử là $v_n$, bất kể chiến lược nào được sử dụng trong bước X3 để chọn một mục nhằm phân nhánh. Vì vậy nó thực hiện tổng cộng $x_n$ cập nhật, trong đó
$$x_n \;=\; v_n + \binom{n - 1}{0} x_{n-1} + \binom{n - 1}{1} x_{n-2} + \cdots + \binom{n - 1}{n - 1} x_0. \tag{82}$$

Nghiệm của hệ thức truy hồi này là $x_0 = v_0$, $x_1 = v_0 + v_1$, $x_2 = 2v_0 + v_1 + v_2$, và tổng quát là $x_n = \sum_{k=0}^n a_{nk} v_k$, trong đó ma trận $(a_{nk})$ là
$$\left(\begin{array}{ccccccc}
1 & 0 & 0 & 0 & 0 & 0 & 0 \dots \\
1 & 1 & 0 & 0 & 0 & 0 & 0 \dots \\
2 & 1 & 1 & 0 & 0 & 0 & 0 \dots \\
5 & 3 & 1 & 1 & 0 & 0 & 0 \dots \\
15 & 9 & 4 & 1 & 1 & 0 & 0 \dots \\
52 & 31 & 14 & 5 & 1 & 1 & 0 \dots \\
203 & 121 & 54 & 20 & 6 & 1 & 1 \dots \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot
\end{array}\right)
\;=\;
\left(\begin{array}{rrrrrrr}
1 & 0 & 0 & 0 & 0 & 0 & 0 \dots \\
-1 & 1 & 0 & 0 & 0 & 0 & 0 \dots \\
-1 & -1 & 1 & 0 & 0 & 0 & 0 \dots \\
-1 & -2 & -1 & 1 & 0 & 0 & 0 \dots \\
-1 & -3 & -3 & -1 & 1 & 0 & 0 \dots \\
-1 & -4 & -6 & -4 & -1 & 1 & 0 \dots \\
-1 & -5 & -10 & -10 & -5 & -1 & 1 \dots \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot
\end{array}\right)^{-1}, \tag{83}$$
với các hàng và các cột được đánh số từ $0$. Các số $a_{n0}$ ở cột bên trái, giải (82) khi $v_n = \delta_{n0}$, là các số Bell quen thuộc $\varpi_n$; chúng đếm các lá trong cây tìm kiếm. Các số $a_{n1}$ ở cột kế tiếp, giải (82) khi $v_n = \delta_{n1}$, là các số Gould $\widehat{\varpi}_n$; chúng đếm các phân hoạch tập hợp mà khối cuối cùng hay "đuôi" ("tail") của chúng là một tập đơn điểm (singleton), khi các khối của phân hoạch được sắp thứ tự theo phần tử nhỏ nhất của chúng. Nhìn chung, $a_{nk}$ với $k > 0$ là số lượng các phân hoạch

<!-- [Vol. 4B | Book Page 102 | PDF Page 122] -->
<a id="page-102"></a>

tập hợp có đuôi mang kích thước $k$. [Xem H. W. Gould và J. Quaintance, *Applicable Analysis and Discrete Mathematics* **1** (2007), 371–385.]

Bài tập 186 chứng minh rằng số lượng cập nhật thực sự tại mức $0$ là
$$v_n \;=\; \bigl((9n - 27) 4^n - (8n - 32) 3^n + (36n - 36) 2^n + 72 - 41 \delta_{n0}\bigr) / 72; \tag{84}$$
và bài tập 187 khai thác các mối quan hệ giữa các dãy $\langle a_{nk} \rangle$ để chỉ ra rằng
$$x_n \;=\; 22 \varpi_n + 12 \widehat{\varpi}_n - (\tfrac{2}{3} n - 1) 3^n - \tfrac{5}{2} n 2^n - 12n - 5 - 12 \delta_{n1} - 18 \delta_{n0}. \tag{85}$$
Về mặt tiệm cận, $\widehat{\varpi}_n / \varpi_n$ hội tụ nhanh chóng tới "hằng số Euler–Gompertz"
$$\hat{g} = \int_0^\infty \frac{e^{-x} dx}{1 + x} = 0.59634\,73623\,23194\,07434\,10784\,99369\,27937\,60741+ \tag{86}$$
(xem bài tập 189). Do đó $x_n \approx (22 + 12 \hat{g}) \varpi_n \approx 29.156 \varpi_n$, và chúng ta đã chứng minh được rằng *trung bình Thuật toán X thực hiện xấp xỉ $29.156$ cập nhật cho mỗi lời giải của bài toán phủ chính xác cực đoan.* Điều đó thật đáng khích lệ: Người ta có thể nghi ngờ rằng các thao tác danh sách cần thiết để xử lý $2^n$ tùy chọn có độ dài trung bình $n$ sẽ tốn kém hơn đáng kể, nhưng cách tiếp cận các liên kết nhảy múa hóa ra lại chỉ nằm trong phạm vi một thừa số hằng số so với các phương pháp được tinh chỉnh cao độ cho phân hoạch tập hợp của Mục 7.2.1.5.

#### \*Phân tích các bài toán ghép cặp (matching problems)

Trong số những bài toán phủ chính xác đơn giản nhất là những bài toán mà các tùy chọn của chúng không chứa nhiều mục. Chẳng hạn, cái gọi là bài toán X2C ("phủ chính xác bằng các tập hợp 2 phần tử" / "exact cover with 2-sets") là trường hợp đặc biệt trong đó mỗi tùy chọn có đúng $2$ mục; một bài toán X3C có $3$ mục trên mỗi tùy chọn; và cứ thế tiếp tục. Chúng ta đã thấy trong (30) rằng sudoku là một bài toán X4C.

Hãy xem xét kỹ trường hợp đơn giản nhất, các bài toán X2C. Bất chấp sự đơn giản của chúng, chúng ta sẽ thấy rằng những bài toán như vậy thực ra bao gồm nhiều trường hợp đáng quan tâm. Mỗi bài toán X2C tương ứng theo một cách hiển nhiên với một đồ thị $G$, có các đỉnh $v$ là các mục và có các cạnh $u \mathrel{\text{---}} v$ là các cặp mục cùng xuất hiện với nhau trong một tùy chọn ‘$u\ v$’. Theo các thuật ngữ này, bài toán X2C chính là tác vụ cổ điển tìm một cặp ghép hoàn hảo (perfect matching), cụ thể là một tập hợp các cạnh chứa mỗi đỉnh đúng một lần.

Chúng ta sẽ nghiên cứu các thuật toán hiệu quả cho cặp ghép hoàn hảo trong Mục 7.5.5 dưới đây. Nhưng một câu hỏi thú vị đang đặt ra trước mắt chúng ta ngay lúc này, trong mục hiện tại: Thuật toán X đa năng của chúng ta so sánh như thế nào với các thuật toán chuyên dụng được tinh chỉnh cao độ vốn được phát triển đặc biệt cho việc ghép cặp trong đồ thị?

Giả sử, chẳng hạn, rằng $G$ là đồ thị đầy đủ $K_{2q+1}$. Nói cách khác, giả sử rằng có $n = 2q + 1$ mục $\{0, 1, \dots, 2q\}$, và có $m = \binom{2q+1}{2} = (2q + 1)q$ tùy chọn ‘$i\ j$’ với $0 \le i < j \le 2q$. Bài toán này rõ ràng không có lời giải, bởi vì chúng ta không thể phủ một số lẻ các điểm bằng các tập hợp 2 phần tử! Nhưng Thuật toán X sẽ không biết điều này (trừ khi chúng ta cho nó một gợi ý bằng cách phân tích nhân tử bài toán một cách thích hợp). Do đó, thật thú vị khi xem Thuật toán X sẽ quay bánh xe tại chỗ trong bao lâu trước khi bỏ cuộc trên bài toán này.

Thực ra việc phân tích rất dễ dàng: Bất kể mục $i$ nào được chọn trong bước X3, thuật toán sẽ tách một cách đẹp đẽ thành $2q$ nhánh, một nhánh cho mỗi tùy chọn ‘$i\ j$’ với $j \ne i$. Và mỗi nhánh trong số đó sẽ tương đương với bài toán ghép cặp trên $2q - 1$ mục còn lại; các tùy chọn còn lại, trên thực tế, sẽ tương đương với đồ thị đầy đủ $K_{2q-1}$. Do đó cây tìm kiếm sẽ có $2q$ nút ở độ sâu $1$,

<!-- [Vol. 4B | Book Page 103 | PDF Page 123] -->
<a id="page-103"></a>

$(2q)(2q - 2)$ nút ở độ sâu $2$, $\dots$, và $(2q)(2q - 2) \dots (2) = 2^q q!$ nút ở độ sâu $q$. Việc quay lui sẽ diễn ra tại những nút cuối cùng này, vốn là các lá bởi vì chúng tương ứng với việc ghép cặp bất khả thi trong đồ thị $K_1$.

Quá trình này mất bao lâu? Một cái nhìn kỹ hơn (xem bài tập 193) cho thấy tổng số lượng cập nhật đối với cấu trúc dữ liệu sẽ thỏa mãn hệ thức truy hồi
$$U(2q + 1) \;=\; 1 + 2q + 4q^2 + 2q U(2q - 1), \quad \text{với } q > 0; \qquad U(1) = 1. \tag{87}$$
Hệ quả là (xem bài tập 194) số lượng cập nhật mà Thuật toán X cần để khám phá ra rằng $K_{2q+1}$ không có cặp ghép hoàn hảo hóa ra lại nhỏ hơn $8.244$ lần số lượng lá.

Có tin tốt hơn khi Thuật toán X được trao cho đồ thị đầy đủ $K_{2q}$, bởi vì bài toán này có lời giải — rất nhiều lời giải. Quả thực, dễ thấy rằng $K_{2q}$ có đúng $(2q - 1)(2q - 3) \dots (3)(1) = (2q)! / (2^q q!)$ cặp ghép hoàn hảo. Chẳng hạn, $K_8$ có $7 \cdot 5 \cdot 3 \cdot 1 = 105$ cặp ghép hoàn hảo. Tổng số lượng cập nhật trong trường hợp này thỏa mãn một hệ thức truy hồi tương tự như (87):
$$U(2q) \;=\; 1 - 2q + 4q^2 + (2q - 1) U(2q - 2), \quad \text{với } q > 0; \qquad U(0) = 0. \tag{88}$$
Và bài tập 194 chứng minh rằng con số này nhỏ hơn $10.054$ cập nhật cho mỗi cặp ghép được tìm thấy.

Được trang bị những sự thật này, chúng ta có thể tính ra điều gì sẽ xảy ra khi đồ thị

![Graph K_{2q+1} connected to K_{2r} via an intermediate vertex (89)](../../assets/vol4b/eq_7_2_2_1_89.png)

$$\tag{89}$$

được đưa vào cho Thuật toán X. (Đồ thị này có $2q + 2r + 2$ đỉnh.) Kết quả, được tiết lộ trong bài tập 195, vừa giàu tính sư phạm vừa kỳ quặc.

Một bài toán ghép cặp 2D — còn được gọi là ghép cặp hai phía (bipartite matching), và viết tắt là 2DM — là trường hợp đặc biệt của một bài toán X2C trong đó mỗi tùy chọn có dạng ‘$X_j\ Y_k$’, với các mục $\{X_1, \dots, X_n\}$ và $\{Y_1, \dots, Y_n\}$ là những tập hợp rời nhau. Việc ghép cặp nhiều chiều hơn được định nghĩa tương tự; sudoku thực chất là một trường hợp của 4DM.

Hãy hoàn thiện các phân tích của chúng ta về việc ghép cặp bằng cách xem xét *bài toán hoán vị bị chặn* (*bounded permutation problem*): "Cho một dãy các số nguyên dương $a_1 \dots a_n$, hãy tìm tất cả các hoán vị $p_1 \dots p_n$ của $\{1, \dots, n\}$ sao cho $p_j \le a_j$ với $1 \le j \le n$." Chúng ta có thể giả sử rằng $a_1 \le \cdots \le a_n$, bởi vì $p_1 \dots p_n$ là một hoán vị; chúng ta cũng có thể giả sử rằng $a_j \ge j$, nếu không thì không có lời giải nào; và không mất tính tổng quát, chúng ta có thể giả sử rằng $a_n \le n$. Dễ thấy đây là một bài toán 2DM, có đúng $a_1 + \cdots + a_n$ tùy chọn, cụ thể là ‘$X_j\ Y_k$’ với $1 \le j \le n$ và $1 \le k \le a_j$.

Giả sử chúng ta phân nhánh trước tiên trên $X_1$. Khi đó mỗi bài toán con trong số $a_1$ bài toán con dễ thấy về bản chất lại là một bài toán hoán vị bị chặn với $n$ giảm đi $1$, và với $a_1 \dots a_n$ được thay bằng $(a_2 - 1) \dots (a_n - 1)$. Như vậy một phép phân tích đệ quy có thể áp dụng được, và một lần nữa chúng ta thấy rằng thuật toán các liên kết nhảy múa hoạt động khá tốt. Chẳng hạn, nếu $a_j = \min(j + 1, n)$ với $1 \le j \le n$, có $2^{n-1}$ lời giải, và Thuật toán X chỉ thực hiện khoảng $12$ cập nhật cho mỗi lời giải. Nếu $a_j = \min(2j, n)$ với $1 \le j \le n$, có $\lfloor \frac{n+1}{2} \rfloor! \lfloor \frac{n+2}{2} \rfloor!$ lời giải, và Thuật toán X chỉ cần khoảng $4e - 1 \approx 9.87$ cập nhật cho mỗi lời giải. Bài tập 196 trình bày chi tiết.

<!-- [Vol. 4B | Book Page 104 | PDF Page 124] -->
<a id="page-104"></a>

#### \*Duy trì một tiêu điểm thỏa đáng (Maintaining a decent focus)

Một số thuật toán quay lui lãng phí thời gian do cố gắng giải hai hay nhiều bài toán có liên hệ lỏng lẻo với nhau cùng một lúc. Hãy xét, chẳng hạn, bài toán 2DM với $7$ mục $\{0, 1, \dots, 6\}$ và $13$ tùy chọn sau đây:
$$\text{‘}0\ 1\text{’},\ \text{‘}0\ 2\text{’},\ \text{‘}1\ 4\text{’},\ \text{‘}1\ 5\text{’},\ \text{‘}1\ 6\text{’},\ \text{‘}2\ 4\text{’},\ \text{‘}2\ 5\text{’},\ \text{‘}2\ 6\text{’},\ \text{‘}3\ 4\text{’},\ \text{‘}3\ 5\text{’},\ \text{‘}3\ 6\text{’},\ \text{‘}4\ 5\text{’},\ \text{‘}4\ 6\text{’}. \tag{90}$$
Thuật toán X, sử dụng heuristic MRV của nó, sẽ phân nhánh trên mục $0$, chọn hoặc là ‘$0\ 1$’ hoặc là ‘$0\ 2$’; sau đó nó sẽ phải đối mặt với một phép phân nhánh ba ngả; và rốt cuộc nó sẽ kết luận rằng không có lời giải nào, sau khi ngầm duyệt qua một cây tìm kiếm 19 nút,

![19-node search tree for problem (90) (91)](../../assets/vol4b/eq_7_2_2_1_91.png)

$$\tag{91}$$

Chúng ta thu được một ví dụ cực đoan về sự mất tập trung (bad focus) nếu chúng ta lấy $n$ bản sao độc lập của bài toán (90), với $7n$ mục $\{k0, k1, \dots, k6\}$ và $13n$ tùy chọn ‘$k0\ k1$’, ‘$k0\ k2$’, $\dots$, ‘$k4\ k6$’, với $0 \le k < n$: Thuật toán sẽ bắt đầu bằng các phép phân nhánh 2 ngả trên mỗi mục $00$, $10$, $\dots$, $(n - 1)0$; sau đó nó sẽ chỉ ra rằng mỗi bài toán con trong số $2^n$ bài toán con thu được là không giải được, thực hiện các phép phân nhánh 3 ngả khi nó bắt đầu nghiên cứu từng bài toán con một. Cây tìm kiếm của nó, trước khi bỏ cuộc, sẽ có $10 \cdot 2^n - 1$ nút. Ngược lại, nếu bằng cách nào đó chúng ta ép thuật toán giữ sự chú ý của nó vào ngay bản sao đầu tiên của (90) (trường hợp $k = 0$), thay vì sử dụng heuristic MRV, thì nó hẳn đã kết luận rằng không có lời giải nào sau khi quay lui qua chỉ $19$ nút.

Tương tự, bài toán phủ chính xác đơn giản trên các mục $\{0, 1, \dots, 5\}$ với các tùy chọn
$$\text{‘}0\ 1\text{’},\ \text{‘}0\ 2\text{’},\ \text{‘}1\ 3\ 4\text{’},\ \text{‘}1\ 3\ 5\text{’},\ \text{‘}1\ 4\ 5\text{’},\ \text{‘}2\ 3\ 4\text{’},\ \text{‘}2\ 3\ 4\ 5\text{’},\ \text{‘}2\ 4\ 5\text{’},\ \text{‘}3\ 4\text{’},\ \text{‘}3\ 5\text{’},\ \text{‘}4\ 5\text{’}, \tag{92}$$
có một cây tìm kiếm với $9$ nút, mà một trong số đó là một lời giải:

![9-node search tree for problem (92) (93)](../../assets/vol4b/eq_7_2_2_1_93.png)

$$\tag{93}$$

Việc lấy $n$ bản sao độc lập của (92) mang lại cho chúng ta một bài toán phủ chính xác có lời giải duy nhất, mà cây tìm kiếm của nó thông qua Thuật toán X và MRV có $8 \cdot 2^n - 7$ nút. Nhưng nếu thuật toán có khả năng tập trung vào từng bài toán một, nó hẳn đã khám phá ra lời giải với một cây tìm kiếm chỉ có $8n + 1$ nút.

Xét theo quan điểm thực tế, phải thừa nhận rằng hành vi hàm mũ của những ví dụ đồ chơi có tiêu điểm kém này chỉ đáng lo ngại khi $n$ lớn hơn khoảng $30$, bởi vì $2^n$ không có gì đáng sợ đối với các máy tính hiện đại khi $n$ nhỏ. Tuy vậy, chúng ta có thể thấy rằng một cách tiếp cận có tiêu điểm tốt có thể mang lại những lợi thế đáng kể. Vì vậy sẽ rất hữu ích nếu hiểu được cách Thuật toán X và các họ hàng của nó hành xử nói chung, khi dữ liệu đầu vào thực sự bao gồm hai bài toán độc lập.

Hãy dừng lại một phút để định nghĩa cây tìm kiếm một cách chính xác. Cho một ma trận $m \times n$ gồm các số $0$ và $1$ là $A$, cây tìm kiếm $T$ của bài toán phủ chính xác đi kèm với nó chỉ đơn giản là một nút lời giải ‘$\blacksquare$’ khi $n = 0$; ngược lại $T$ là

![Search tree T with subtrees T_1, T_2, ..., T_d (94)](../../assets/vol4b/eq_7_2_2_1_94.png)

$$\tag{94}$$

<!-- [Vol. 4B | Book Page 105 | PDF Page 125] -->
<a id="page-105"></a>

trong đó mục được chọn để phân nhánh trong bước X3 có $d$ tùy chọn, và $T_k$ là cây tìm kiếm cho bài toán đã rút gọn sau khi các mục của tùy chọn thứ $k$ đã bị loại bỏ. (Với heuristic MRV, $d$ là độ dài nhỏ nhất của tất cả các danh sách mục đang hoạt động, và chúng ta chọn mục ngoài cùng bên trái có giá trị $d$ này.)

Bài toán phủ chính xác mà chúng ta thu được khi cố gắng giải hai bài toán độc lập được cho bởi các ma trận $A$ và $A'$ chính là bài toán tương ứng với tổng trực tiếp $A \oplus A'$ (xem Phương trình 7–(40)). Do đó nếu $T$ và $T'$ là các cây tìm kiếm tương ứng, chúng ta sẽ viết $T \oplus T'$ cho cây tìm kiếm của $A \oplus A'$, dưới heuristic MRV. (Cây đó chỉ phụ thuộc vào $T$ và $T'$, chứ không phụ thuộc vào bất kỳ khía cạnh nào khác của $A$ hoặc $A'$.) Nếu hoặc $T$ hoặc $T'$ chỉ đơn giản là một nút lời giải, quy tắc rất đơn giản:
$$T \oplus \blacksquare = T; \qquad \blacksquare \oplus T' = T'. \tag{95}$$
Ngược lại $T$ và $T'$ có dạng (94), và ta có

![Recursive definition of direct sum search tree T \oplus T' (96)](../../assets/vol4b/eq_7_2_2_1_96.png)

$$\tag{96}$$

Độc giả thân mến, xin hãy làm bài tập 202 — một bài rất dễ! — trước khi đọc tiếp. Bài tập đó sẽ giúp bạn hiểu định nghĩa của $T \oplus T'$; và bạn cũng sẽ thấy rằng mỗi nút của $T \oplus T'$ đều được gắn với một cặp có thứ tự $\alpha\alpha'$, trong đó $\alpha$ và $\alpha'$ lần lượt là các nút của $T$ và $T'$. Những cặp có thứ tự này là chìa khóa cho cấu trúc của $T \oplus T'$: Nếu $\alpha$ và $\alpha'$ xuất hiện tại các mức $l > 0$ và $l' > 0$ của cây của chúng, sao cho chúng được đi tới từ các gốc bởi các đường đi tương ứng là $\alpha_0 \mathrel{\text{---}} \alpha_1 \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_l = \alpha$ và $\alpha_0' \mathrel{\text{---}} \alpha_1' \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_{l'}' = \alpha'$, thì nút cha của $\alpha\alpha'$ trong $T \oplus T'$ hoặc là $\alpha_{l-1}\alpha'$ hoặc là $\alpha\alpha_{l'-1}'$. Hệ quả là mọi tổ tiên $\alpha_k$ của $\alpha$ trong $T$, với $0 \le k \le l$, đều xuất hiện trong một tổ tiên $\alpha_k \alpha_{k'}'$ của $\alpha\alpha'$ trong $T \oplus T'$, với $0 \le k' \le l'$ nào đó.

Gọi $\deg(\alpha)$ là số lượng các nút con mà nút $\alpha$ có trong một cây tìm kiếm, ngoại trừ việc chúng ta định nghĩa $\deg(\alpha) = \infty$ khi $\alpha$ là một nút lời giải. (Một cách tương đương, $\deg(\alpha)$ là độ dài nhỏ nhất của một danh sách mục, lấy trên tất cả các mục đang hoạt động trong bài toán con tương ứng với nút $\alpha$. Nếu $\alpha$ là một lời giải, không có mục đang hoạt động nào, do đó giá trị nhỏ nhất là vô cùng.) Hãy gọi $\alpha$ là một *nút trội* (*dominant node*) nếu bậc của nó vượt quá bậc của tất cả các tổ tiên thực sự của nó. Nút gốc luôn là nút trội, và mọi nút lời giải cũng vậy. Chẳng hạn, (91) có ba nút trội, và (93) có bốn nút trội.

Theo các thuật ngữ này, bài tập 205 chứng minh một sự kiện quan trọng về các tổng trực tiếp:

**Bổ đề D.** *Mọi nút của $T \oplus T'$ đều tương ứng với một cặp có thứ tự $\alpha\alpha'$ gồm các nút thuộc về $T$ và $T'$. Hoặc $\alpha$ hoặc $\alpha'$ là nút trội trong cây của nó, hoặc cả hai đều là nút trội.* $\blacksquare$

Bổ đề D là một tin tốt lành xét về mặt tiêu điểm, bởi vì các cây tìm kiếm nảy sinh trong thực tế có xu hướng có tương đối ít nút trội. Trong những trường hợp như vậy, heuristic MRV xoay xở giữ cho quá trình tìm kiếm được tập trung khá tốt, bởi vì $T \oplus T'$ không quá lớn. Chẳng hạn, các cây tìm kiếm cho các cặp Langford, hoặc cho bài toán $n$ quân hậu, là "trội tối thiểu" ("minimally dominant"): Chỉ có các nút gốc và các lời giải của chúng là trội; ở những chỗ khác các bậc phân nhánh không vươn tới những đỉnh cao mới.

<!-- [Vol. 4B | Book Page 106 | PDF Page 126] -->
<a id="page-106"></a>

![Fig. 73. A 15 x 15 square tiled with Y pentominoes](../../assets/vol4b/fig_7_2_2_1_73.png)

**Hình 73.** Một hình vuông $15 \times 15$ có thể được lát kín bằng các pentomino Y, bằng cách thiết lập một bài toán phủ chính xác với một mục cho mỗi ô và một tùy chọn cho mỗi vị trí đặt một mảnh Y. (Để loại bỏ tính đối xứng gấp 8 lần, chỉ có $5$ trong số $40$ tùy chọn chiếm ô trung tâm là được cho phép.) Lời giải đầu tiên của Thuật toán X, được hiển thị ở đây, đã được tìm thấy bằng cách phân nhánh liên tiếp trên những cách khả dĩ để làm đầy các ô được đánh dấu `0`, `1`, $\dots$, `9`, `a`, $\dots$, `z`, `A`, $\dots$, `I`.

Bây giờ hãy xem xét một ví dụ không gượng gạo. Hình 73 minh họa một cách hơi bất ngờ để xếp chặt $45$ pentomino Y vào một hình vuông $15 \times 15$. [Những cách lát như vậy đã được tìm thấy lần đầu tiên vào năm 1973 bởi J. Haselgrove, vào một thời điểm khi các cách xếp chặt hoàn hảo bằng mảnh Y mới chỉ được biết cho các hình chữ nhật có diện tích chẵn. Chương trình của bà trước hết đã loại trừ tất cả các hình chữ nhật có diện tích lẻ nhỏ hơn $225$, cũng như trường hợp $9 \times 25$, trước khi khám phá ra một lời giải $15 \times 15$. Xem *JRM* **7** (1974), 229.] Hãy lưu ý rằng tám pentomino đầu tiên trong Hình 73, những mảnh được đánh dấu từ `0` đến `7`, đã được đặt ở trong hoặc ngay cạnh bốn góc — qua đó đùa giỡn một cách nguy hiểm với khả năng là thuật toán có thể đang cố gắng giải bốn bài toán độc lập cùng một lúc! May mắn thay, các lựa chọn tiếp theo đã có khả năng giành lại và duy trì tiêu điểm, bởi vì các ô khó lấp đầy hầu như luôn tiếp tục nảy ra ở gần khu vực vừa có hoạt động gần đây. Một phép phân nhánh năm ngả chỉ cần đến khi đặt các pentomino được đánh dấu `8`, `b`, `e`, `g`, `h`, và `C` trong lời giải được hiển thị.

Đôi khi tiêu điểm có thể được cải thiện bằng cách tường minh ưu tiên một số mục hơn những mục khác, dựa trên tên của chúng; hãy xem heuristic "ưu tiên dấu thăng" ("sharp preference") của bài tập 10.

Bài tập 207 thảo luận một cách tiếp cận khác, một sửa đổi thử nghiệm của Thuật toán X, cố gắng cải thiện tiêu điểm trong những tình huống giống như Hình 73 bằng cách cho phép người dùng chỉ định tầm quan trọng của hoạt động gần đây. Các ý tưởng này khá thú vị, nhưng cho đến nay chúng vẫn chưa dẫn tới bất kỳ thành công ngoạn mục nào.

#### Khai thác tính tương đương cục bộ (Exploiting local equivalence)

Một cái nhìn kỹ vào Hình 73 tiết lộ một hiện tượng khác thường hiện diện trong các bài toán phủ chính xác: Các mảnh lát được đánh dấu `8` và `b`, ở gần góc trên bên phải, tạo thành một hình chữ ‘H’, có thể được phản xạ trái-phải để mang lại một cách lát hợp lệ khác. Thực tế có ba chữ H khác như vậy trong bức hình; do đó Hình 73 thực chất biểu diễn $2^4 = 16$ lời giải khác nhau cho bài toán, mặc dù những lời giải đó là tương đương "cục bộ" ("locally" equivalent).

Hóa ra bài toán lát $15 \times 15$ trong Hình 73 có đúng $212$ lời giải không tương đẳng (incongruent) đôi một với nhau, mà mỗi lời giải trong đó có thể được xoay và/hoặc phản xạ để tạo thành một tập hợp gồm tám lời giải tương đẳng với nhau; và mỗi lời giải đó đều chứa ít nhất hai chữ H. Thuật toán X chỉ cần $92\text{ G}\mu$ để tìm tất cả chúng. Nhưng chúng ta có thể làm tốt hơn nữa, nhờ có tính tương đương chữ H: Một sự mở rộng nhỏ đối với các tùy chọn của bài toán phủ chính xác sẽ chỉ tạo ra những lời giải mà đối với chúng mọi chữ ‘H’ chỉ có đúng một trong hai dạng của nó — và mọi chữ ‘$\text{\rotatebox{90}{H}}$’, tức là mọi phép quay $90^\circ$ của một chữ ‘H’, cũng vậy. (Xem bài tập 208.) Bài toán đã sửa đổi này chỉ có $16$ lời giải, được thu nhận chỉ với $26\text{ G}\mu$ tính toán và biểu diễn một cách gọn gàng tất cả $212$ lời giải.

<!-- [Vol. 4B | Book Page 107 | PDF Page 127] -->
<a id="page-107"></a>

Nhìn chung, một phép phủ chính xác có thể chứa bốn tùy chọn phân biệt $\alpha$, $\beta$, $\alpha'$, $\beta'$ sao cho $\alpha$ và $\beta$ rời nhau, $\alpha'$ và $\beta'$ rời nhau, và
$$\alpha + \beta \;=\; \alpha' + \beta'. \tag{97}$$
(Dấu ‘$+$’ ở đây giống như ‘$\cup$’; nó đại diện cho phép cộng các vectơ nhị phân, khi các tùy chọn là các hàng của một ma trận $0$–$1$.) Trong những trường hợp như vậy, chúng ta nói rằng $(\alpha, \beta; \alpha', \beta')$ là một *cặp đôi* (*bipair*). Bất cứ khi nào $(\alpha, \beta; \alpha', \beta')$ là một cặp đôi, mọi lời giải chứa cả $\alpha$ và $\beta$ đều dẫn tới một lời giải khác chứa cả $\alpha'$ và $\beta'$, và ngược lại. Do đó chúng ta có thể tránh việc xem xét một nửa trong số tất cả các lời giải như vậy nếu chúng ta loại trừ một trong hai phương án đó. Và rất dễ để làm điều đó: Chẳng hạn, để loại trừ tất cả các trường hợp chứa cả $\alpha'$ và $\beta'$, chúng ta chỉ đơn giản đưa vào một mục thứ cấp mới, và nối thêm nó vào các tùy chọn $\alpha'$ và $\beta'$.

Để minh họa ý tưởng này, hãy áp dụng nó cho bài toán đồ chơi không giải được (90). Bài toán đó có nhiều cặp đôi, nhưng chúng ta sẽ chỉ xét hai trong số chúng,
$$(\text{‘}0\ 1\text{’}, \text{‘}2\ 4\text{’};\, \text{‘}0\ 2\text{’}, \text{‘}1\ 4\text{’}) \quad \text{và} \quad (\text{‘}0\ 1\text{’}, \text{‘}2\ 5\text{’};\, \text{‘}0\ 2\text{’}, \text{‘}1\ 5\text{’}). \tag{98}$$
Để tránh các lời giải chứa cả ‘$0\ 1$’ và ‘$2\ 4$’, cũng như những lời giải chứa cả ‘$0\ 2$’ và ‘$1\ 5$’, chúng ta đưa vào các mục thứ cấp A và B, và chúng ta mở rộng bốn trong số các tùy chọn (90) thành
$$\text{‘}0\ 1\ \text{A’}, \quad \text{‘}0\ 2\ \text{B’}, \quad \text{‘}1\ 5\ \text{B’}, \quad \text{‘}2\ 4\ \text{A’}. \tag{99}$$
Khi đó cây tìm kiếm (91) rút gọn về

![Reduced search tree after adding secondary items for bipairs (100)](../../assets/vol4b/eq_7_2_2_1_100.png)

$$\tag{100}$$

và các vấn đề về tiêu điểm trước kia biến mất.

Nhưng khoan đã, bạn nói. Cả hai cặp đôi trong (98) đều liên quan đến các tùy chọn ‘$0\ 1$’ và ‘$0\ 2$’. Tại sao lại hợp lệ khi ưu tiên các nửa khác nhau của những cặp đôi chồng lấp lên nhau đó? Chẳng phải có khả năng là chúng ta có thể "tự dồn mình vào chân tường", nếu chúng ta cho phép mình đưa ra các quyết định tùy ý về từng cặp đôi trong số nhiều cặp đôi có liên hệ qua lại với nhau hay sao?

Đó là một câu hỏi hay. Quả thực, những quyết định tồi *có thể* dẫn tới rắc rối. Hãy xét, chẳng hạn, bài toán cặp ghép hoàn hảo trên đồ thị hai phía đầy đủ $K_{3,3}$, có thể được mã hóa như một bài toán X2C với chín tùy chọn ‘$x\ X$’ với $x \in \{\texttt{x}, \texttt{y}, \texttt{z}\}$ và $X \in \{\texttt{X}, \texttt{Y}, \texttt{Z}\}$. (Bài toán cặp ghép hoàn hảo trên $K_{n,n}$ tương đương với việc tìm các hoán vị của $n$ phần tử; do đó $K_{3,3}$ có $3! = 6$ cặp ghép hoàn hảo.)

Mỗi cặp đôi $(\text{‘}t\ u\text{’}, \text{‘}v\ w\text{’};\, \text{‘}t\ w\text{’}, \text{‘}u\ v\text{’})$ trong một bài toán cặp ghép hoàn hảo tương đương với một chu trình 4 đỉnh (4-cycle) $t \mathrel{\text{---}} u \mathrel{\text{---}} v \mathrel{\text{---}} w \mathrel{\text{---}} t$ trong đồ thị đã cho. Và nếu chúng ta không cho phép nửa bên phải của sáu cặp đôi
$$\begin{aligned}
(\text{‘}\texttt{x}\ \texttt{Y}\text{’}, \text{‘}\texttt{y}\ \texttt{X}\text{’};\, \text{‘}\texttt{x}\ \texttt{X}\text{’}, \text{‘}\texttt{y}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{x}\ \texttt{Y}\text{’}, \text{‘}\texttt{y}\ \texttt{Z}\text{’};\, \text{‘}\texttt{x}\ \texttt{Z}\text{’}, \text{‘}\texttt{y}\ \texttt{Y}\text{’}) \\
(\text{‘}\texttt{y}\ \texttt{Y}\text{’}, \text{‘}\texttt{z}\ \texttt{X}\text{’};\, \text{‘}\texttt{y}\ \texttt{X}\text{’}, \text{‘}\texttt{z}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{y}\ \texttt{Y}\text{’}, \text{‘}\texttt{z}\ \texttt{Z}\text{’};\, \text{‘}\texttt{y}\ \texttt{Z}\text{’}, \text{‘}\texttt{z}\ \texttt{Y}\text{’}) \\
(\text{‘}\texttt{z}\ \texttt{Y}\text{’}, \text{‘}\texttt{x}\ \texttt{X}\text{’};\, \text{‘}\texttt{z}\ \texttt{X}\text{’}, \text{‘}\texttt{x}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{z}\ \texttt{Y}\text{’}, \text{‘}\texttt{x}\ \texttt{Z}\text{’};\, \text{‘}\texttt{z}\ \texttt{Z}\text{’}, \text{‘}\texttt{x}\ \texttt{Y}\text{’})
\end{aligned}$$
chúng ta thu được chín tùy chọn không có lời giải nào:
$$\begin{aligned}
&\text{‘}\texttt{x}\ \texttt{X}\ \text{A’}, &\qquad &\text{‘}\texttt{y}\ \texttt{X}\ \text{B’}, &\qquad &\text{‘}\texttt{z}\ \texttt{X}\ \text{C’}, \\
&\text{‘}\texttt{x}\ \texttt{Y}\ \text{C}\ \text{D’}, &\qquad &\text{‘}\texttt{y}\ \texttt{Y}\ \text{A}\ \text{E’}, &\qquad &\text{‘}\texttt{z}\ \texttt{Y}\ \text{B}\ \text{F’}, \\
&\text{‘}\texttt{x}\ \texttt{Z}\ \text{E’}, &\qquad &\text{‘}\texttt{y}\ \texttt{Z}\ \text{F’}, &\qquad &\text{‘}\texttt{z}\ \texttt{Z}\ \text{D’}.
\end{aligned} \tag{101}$$

<!-- [Vol. 4B | Book Page 108 | PDF Page 128] -->
<a id="page-108"></a>

Tuy nhiên, may mắn thay, luôn luôn có một cách an toàn và dễ dàng để tiến hành. Chúng ta có thể gán một thứ tự tùy ý (nhưng cố định) cho tập hợp tất cả các tùy chọn. Khi đó, nếu đối với mỗi cặp đôi $(\alpha, \beta; \alpha', \beta')$ chúng ta luôn chọn nửa có chứa $\min(\alpha, \beta, \alpha', \beta')$, thì các lựa chọn sẽ nhất quán.

Chính xác hơn, chúng ta có thể biểu diễn mọi cặp đôi ở dạng chính tắc
$$(\alpha, \beta; \alpha', \beta') \qquad \alpha < \beta,\ \alpha < \alpha',\text{ và }\alpha' < \beta', \tag{102}$$
đối với bất kỳ thứ tự cố định nào của các tùy chọn. Một phép phủ chính xác được gọi là *mạnh* (*strong*), đối với một tập hợp các cặp đôi chính tắc như vậy, nếu các tùy chọn của nó không bao gồm cả $\alpha'$ lẫn $\beta'$ đối với bất kỳ cặp đôi nào trong tập hợp đó.

**Định lý S.** *Nếu một bài toán phủ chính xác có một lời giải, thì nó có một lời giải mạnh.*

*Chứng minh.* Mỗi lời giải $\Sigma$ tương ứng với một vectơ nhị phân $x = x_1 \dots x_M$, trong đó $x_j = [\text{tùy chọn } j \text{ nằm trong } \Sigma]$. Nếu $\Sigma$ không mạnh, đối với một tập hợp các cặp đôi chính tắc cho trước, nó vi phạm ít nhất một trong những cặp đôi đó, giả sử $(\alpha, \beta; \alpha', \beta')$. Như vậy có các chỉ số $j$, $k$, $j'$, $k'$ với $j < k$, $j < j'$, và $j' < k'$ sao cho $\alpha$, $\beta$, $\alpha'$, $\beta'$ lần lượt là các tùy chọn thứ $j$, thứ $k$, thứ $j'$, thứ $k'$, và sao cho $x_{j'} = x_{k'} = 1$. Theo (97), $x_j = x_k = 0$; và chúng ta thu được một lời giải khác $\Sigma'$ bằng cách đặt $x_j' \leftarrow x_k' \leftarrow 1$, $x_{j'}' \leftarrow x_{k'}' \leftarrow 0$, còn lại thì $x_i' = x_i$. Vectơ $x'$ này lớn hơn $x$ theo thứ tự từ điển; vì vậy rốt cuộc chúng ta sẽ thu được một lời giải mạnh bằng cách lặp lại quá trình này. $\blacksquare$

Nói riêng, chúng ta được phép loại trừ cả ‘$0\ 1$’ và ‘$2\ 4$’, cũng như cả ‘$0\ 2$’ và ‘$1\ 5$’, đối với các cặp đôi (98), bởi vì chúng ta có thể chọn một thứ tự trong đó các tùy chọn ‘$1\ 4$’ và ‘$2\ 5$’ đứng trước các tùy chọn khác ‘$0\ 1$’, ‘$0\ 2$’, ‘$1\ 5$’, ‘$2\ 4$’.

Một cách thuận tiện khác để đưa ra các lựa chọn nhất quán giữa những cặp đôi có liên quan là dựa trên việc sắp thứ tự các mục sơ cấp, thay vì các tùy chọn. (Xem bài tập 212.)

Thật thú vị khi áp dụng lý thuyết này cho bài toán cặp ghép hoàn hảo trong đồ thị đầy đủ $K_{2q+1}$. Chúng ta đã chỉ ra trong (87) ở trên rằng Thuật toán X cần một thời gian *dài* — $\Omega(2^q q!)$ mem — để khám phá ra rằng bài toán này không có lời giải. Nhưng các cặp đôi đã đến giải cứu.

Quả thực, $K_{2q+1}$ có rất nhiều cặp đôi, $\Theta(q^4)$ cặp đôi. Một ứng dụng trực tiếp của Định lý S, sử dụng thứ tự tự nhiên ‘$0\ 1$’ $<$ ‘$0\ 2$’ $<$ $\cdots$ $<$ ‘$(2q - 1)\ 2q$’ trên $\binom{2q+1}{2}$ tùy chọn, giải quyết bài toán trong $\Theta(q^4)$ mem, bằng cách chỉ sử dụng $\Theta(q^3)$ cặp đôi. Và một cách khéo léo hơn để sắp thứ tự các tùy chọn cho phép chúng ta giải nó chỉ trong $\Theta(q^2)$ mem, chỉ sử dụng $\Theta(q^2)$ cặp đôi được chọn lọc tốt. Cây tìm kiếm thực sự có thể được rút gọn xuống chỉ còn $2q + 1$ nút — mức tối ưu! Bài tập 215 giải thích tất cả.

#### \*Tiền xử lý các tùy chọn (Preprocessing the options)

Đôi khi dữ liệu đầu vào cho một bài toán XCC có thể được đơn giản hóa đi rất nhiều, bởi vì chúng ta có thể khử bỏ nhiều tùy chọn và/hoặc mục của nó. Ý tưởng tổng quát về "tiền xử lý" ("preprocessing"), biến đổi một bài toán tổ hợp thành một bài toán tương đương nhưng hy vọng là đơn giản hơn, là một mô hình quan trọng, thường được gọi là *hạt nhân hóa* (*kernelization*) vì những lý do mà chúng ta sẽ thảo luận sau.

Thuật toán P dưới đây là một ví dụ điển hình. Nó nhận bất kỳ dãy các mục và tùy chọn nào vốn được chấp nhận bởi Thuật toán X hoặc Thuật toán C, và tạo ra một dãy khác như vậy có cùng số lượng lời giải. Bất kỳ lời giải nào của bài toán mới trên thực tế đều có thể được chuyển đổi thành một lời giải của bài toán ban đầu, nếu muốn.

<!-- [Vol. 4B | Book Page 109 | PDF Page 129] -->
<a id="page-109"></a>

Thuật toán này hoàn toàn dựa trên hai nguyên lý tổng quát, được sử dụng lặp đi lặp lại cho đến khi chúng không còn áp dụng được nữa:

- Một tùy chọn có thể bị loại bỏ nếu nó chặn tất cả các cách sử dụng của một mục sơ cấp nào đó.
- Một mục có thể bị loại bỏ nếu một mục sơ cấp nào đó luôn ép nó phải xuất hiện.

Chính xác hơn, gọi $o$ là một tùy chọn tổng quát ‘$i_1\ i_2[:c_2]\ \dots\ i_t[:c_t]$’, trong đó $i_1$ là sơ cấp và $t - 1$ mục còn lại có thể có các kiểm soát màu. Khi Thuật toán C xử lý tùy chọn $o$, nó phủ $i_1$ trong bước C4 và cam kết các mục khác trong bước C5, qua đó loại bỏ tất cả các tùy chọn không tương thích với $o$. Nếu quá trình này làm cho một mục sơ cấp $p$ nào đó mất đi tùy chọn còn lại cuối cùng của nó, chúng ta nói rằng $p$ bị "chặn" ("blocked") bởi $o$. Trong một trường hợp như vậy, $o$ là vô ích, và chúng ta có thể loại bỏ nó. Chẳng hạn, ‘$d\ e\ g$’ có thể bị loại bỏ khỏi (6), bởi vì nó chặn $a$; ‘$1\ s_4\ s_6$’ có thể bị loại bỏ khỏi (17), bởi vì nó chặn $s_3$; sau đó ‘$1\ s_1\ s_3$’ và ‘$2\ s_2\ s_5$’ cũng biến mất, bởi vì chúng chặn $s_4$.

Đó là nguyên lý thứ nhất được nhắc đến ở trên, nguyên lý loại bỏ các tùy chọn. Nguyên lý loại bỏ mục cũng tương tự, nhưng mang tính kịch tính hơn khi nó áp dụng được: Giả sử $p$ là một mục sơ cấp, và giả sử rằng tất cả các tùy chọn của $p$ đều chứa một trường hợp không tô màu của một mục khác nào đó, $i$. Trong một trường hợp như vậy, chúng ta nói rằng $p$ "ép" ("forces") $i$; và chúng ta có thể loại bỏ mục $i$, bởi vì $p$ phải được phủ trong mọi lời giải và nó kéo theo $i$ đi cùng. Chẳng hạn, $a$ ép $d$ trong (6). Do đó chúng ta có thể loại bỏ mục $d$, rút ngắn tùy chọn thứ hai và thứ tư xuống chỉ còn ‘$a\ g$’ và ‘$a\ f$’.

Hai nguyên lý này, chặn (blocking) và ép (forcing), hoàn toàn không phải là một danh mục đầy đủ các phép biến đổi có thể được sử dụng để tiền xử lý các bài toán phủ chính xác. Chẳng hạn, chúng không có khả năng khám phá ra sự thật rằng (38) là một tùy chọn vô ích trong bài toán pentomino, và chúng cũng không khám phá ra những sự đơn giản hóa mà chúng ta đã suy ra bằng cách phân tích nhân tử bài toán khối lập phương Soma. (Xem phần thảo luận trước (46).) Bài tập 219 thảo luận thêm một cách khác nữa để loại bỏ các tùy chọn dư thừa.

Một bộ tiền xử lý "hoàn hảo" và "đầy đủ" trên thực tế sẽ có khả năng nhận diện *bất kỳ* bài toán nào có nhiều nhất một lời giải. Chúng ta không thể hy vọng đạt được điều đó, vì vậy chúng ta phải dừng lại ở một điểm nào đó. Chúng ta sẽ tự giới hạn mình vào việc loại bỏ sự chặn và sự ép, bởi vì những phép biến đổi đó có thể được thực hiện trong thời gian đa thức, và bởi vì không có sự đơn giản hóa dễ nhận biết nào khác là hiển nhiên.

Thuật toán P khám phá ra tất cả các sự đơn giản hóa như vậy bằng cách duyệt một cách có hệ thống qua các mục và tùy chọn đã cho, sử dụng cùng các cấu trúc dữ liệu từng được Thuật toán C tận hưởng. Nó lặp vòng qua tất cả các mục $i$, cố gắng trước hết loại bỏ $i$ bằng cách nghiên cứu điều gì sẽ xảy ra khi $i$ được phủ. Nếu điều đó thất bại, nó nghiên cứu điều gì sẽ xảy ra khi các mục của những tùy chọn bắt đầu bằng $i$ được cam kết. Nó cần một số biến thể nhỏ của các phép toán ‘cover’ và ‘hide’ trước đây (hãy so sánh với (12)–(15), (50)–(53)):
$$\begin{aligned}
\text{cover}''(i) &= \begin{cases}
\text{Đặt } p \leftarrow \texttt{DLINK}(i).\text{ Trong khi } p \ne i, \\
\quad \text{thực hiện }\text{hide}''(i)\text{ trừ phi }\texttt{COLOR}(p) \ne 0, \\
\quad \text{sau đó đặt } p \leftarrow \texttt{DLINK}(p)\text{ và lặp lại.}
\end{cases} \tag{103} \\[4pt]
\text{hide}''(p) &= \begin{cases}
\text{Thực hiện phép toán }\text{hide}(p);\text{ nhưng đồng thời đặt } S \leftarrow x, \\
\quad \text{bất cứ khi nào }\texttt{LEN}(x)\text{ vừa được đặt về }0\text{ và } x \le N_1.
\end{cases} \tag{104} \\[4pt]
\text{uncover}''(i) &= \begin{cases}
\text{Đặt } p \leftarrow \texttt{ULINK}(i).\text{ Trong khi } p \ne i, \\
\quad \text{thực hiện }\text{unhide}(i)\text{ trừ phi }\texttt{COLOR}(p) \ne 0, \\
\quad \text{sau đó đặt } p \leftarrow \texttt{ULINK}(p)\text{ và lặp lại.}
\end{cases} \tag{105}
\end{aligned}$$

<!-- [Vol. 4B | Book Page 110 | PDF Page 130] -->
<a id="page-110"></a>

**Thuật toán P** (*Tiền xử lý cho việc phủ chính xác*). Thuật toán này rút gọn một bài toán XCC cho trước cho đến khi không còn trường hợp chặn hoặc ép nào hiện diện. Nó sử dụng các cấu trúc dữ liệu của Thuật toán C, cùng với các biến toàn cục mới $C$ và $S$.

- **P1.** [Khởi tạo.] Thiết lập bài toán trong bộ nhớ, như trong bước C1 của Thuật toán C. (Một lần nữa có $N$ mục, trong đó có $N_1$ mục là sơ cấp.) Đồng thời đặt $C \leftarrow 1$. Nếu có một mục $i \le N_1$ với $\texttt{LEN}(i) = 0$, chuyển sang P9.
- **P2.** [Bắt đầu một vòng.] Nếu $C = 0$, chuyển sang P10. Ngược lại đặt $C \leftarrow 0$, $i \leftarrow 1$.
- **P3.** [Mục $i$ có đang hoạt động không?] Nếu $i = N$, quay lại P2. Ngược lại nếu $\texttt{LEN}(i) = 0$, chuyển sang P8.
- **P4.** [Phủ $i$.] Đặt $S \leftarrow 0$. Sử dụng (103) để phủ mục $i$. Sau đó chuyển sang P7 nếu $S \ne 0$; ngược lại đặt $x \leftarrow \texttt{DLINK}(i)$.
- **P5.** [Thử $x$.] Nếu $x$ không phải là nút ngoài cùng bên trái còn lại của tùy chọn của nó, chuyển sang P6. Ngược lại hãy sử dụng phương pháp của bài tập 220 để kiểm tra xem tùy chọn này có chặn một mục sơ cấp nào đó hay không. Nếu có, đặt $C \leftarrow 1$, $\texttt{TOP}(x) \leftarrow S$, và $S \leftarrow x$.
- **P6.** [Thử lại.] Đặt $x \leftarrow \texttt{DLINK}(x)$, và quay lại P5 nếu $x \ne i$. Ngược lại bỏ phủ mục $i$ bằng cách sử dụng (105); sử dụng phương pháp của bài tập 221 để xóa tất cả các tùy chọn đã được đưa vào ngăn xếp trong bước P5; và chuyển sang P8.
- **P7.** [Loại bỏ mục $i$.] Bỏ phủ mục $i$ (vốn bị ép bởi mục sơ cấp $S$). Sau đó sử dụng phương pháp của bài tập 222 để xóa hoặc rút ngắn mọi tùy chọn có sử dụng mục $i$. Cuối cùng, đặt $C \leftarrow 1$, $\texttt{DLINK}(i) \leftarrow \texttt{ULINK}(i) \leftarrow i$, $\texttt{LEN}(i) \leftarrow 0$.
- **P8.** [Lặp trên $i$.] Đặt $i \leftarrow i + 1$ và quay lại P3.
- **P9.** [Sụp đổ.] Đặt $N \leftarrow 1$ và xóa tất cả các tùy chọn. (Bài toán không giải được.)
- **P10.** [Kết thúc.] Xuất ra bài toán đã rút gọn, mà các mục của nó là những mục có $\texttt{LEN}(i) > 0$ hoặc $i = N = 1$, và kết thúc. (Xem bài tập 223.) $\blacksquare$

Thuật toán P hiệu quả đến mức nào? À, đôi khi nó chỉ quay bánh xe tại chỗ và hoàn toàn chẳng tìm thấy điều gì để đơn giản hóa. Chẳng hạn, các tùy chọn (16) cho $n$ cặp Langford không chứa bất kỳ trường hợp chặn hay ép nào khi $n > 5$. Các tùy chọn cho bài toán $n$ quân hậu cũng vậy khi $n > 3$. Không có "mỡ thừa" nào trong những đặc tả đó. Trong bài toán hình tam giác của MacMahon (bài tập 126), Thuật toán P chỉ cần $20$ megamem để loại bỏ $576$ trong số $1537$ tùy chọn; nhưng những tùy chọn mà nó loại bỏ không thực sự quan trọng, bởi vì Thuật toán C duyệt qua chính xác cùng một cây tìm kiếm, dù có hay không có chúng.

Chúng ta thực sự tiết kiệm được $10\%$ khi thử xếp chặt các pentomino vào một chiếc hộp $6 \times 10$ (bài tập 271): Nếu không có tiền xử lý, Thuật toán X cần $4.11\text{ G}\mu$ để khám phá ra tất cả $2339$ lời giải cho tác vụ kinh điển đó. Nhưng Thuật toán P chỉ cần $0.19\text{ G}\mu$ để loại bỏ $235$ trong số $2032$ tùy chọn, mà sau đó Thuật toán X tìm thấy cùng $2339$ lời giải đó trong $3.52\text{ G}\mu$; vì vậy tổng thời gian đã được giảm xuống còn $3.71\text{ G}\mu$. Bài toán tương tự của việc xếp chặt các pentomino *một mặt* (*one-sided* pentominoes) vào một chiếc hộp $6 \times 15$ mang lại lợi ích thậm chí còn lớn hơn: Nó có $3308$ tùy chọn khi không tiền xử lý, và cần $15.5\text{ T}\mu$ để xử lý chúng. Nhưng sau khi tiền xử lý — vốn chỉ tốn vỏn vẹn $260\text{ M}\mu$ — chỉ còn $3157$ tùy chọn, và thời gian chạy đã giảm xuống còn $13.1\text{ T}\mu$.

Những sự đơn giản hóa được Thuật toán P khám phá ra cho các bài toán pentomino đó chỉ liên quan đến việc chặn (xem bài tập 225). Nhưng những phép rút gọn tinh tế hơn lại diễn ra trong

<!-- [Vol. 4B | Book Page 111 | PDF Page 131] -->
<a id="page-111"></a>

bài toán pentomino Y của Hình 73. Chẳng hạn, ô 20 bị ép bởi ô 10, trong bài toán đó; và ở vòng 2, ô 00 bị ép bởi ô 22. Ở vòng 4, ô 61 bị chặn bởi tùy chọn ‘`50 51 52 53 62`’ — một khám phá đáng ngạc nhiên! Tuy nhiên, thật không may, những phép rút gọn khéo léo đó lại có ít ảnh hưởng đến tổng thời gian chạy.

Việc tiền xử lý thực sự tỏa sáng trên bài toán của bài tập 114, yêu cầu tìm tất cả các lời giải sudoku tự tương đương (self-equivalent) khi được phản xạ qua đường chéo chính của chúng. Trong trường hợp này, Thuật toán P được trao cho $5410$ tùy chọn bao gồm các kiểm soát màu tinh vi, trên $585$ mục sơ cấp và $90$ mục thứ cấp. Nó nhanh chóng rút gọn chúng xuống chỉ còn $2426$ tùy chọn, trên $506$ mục sơ cấp và $90$ mục thứ cấp; và Thuật toán C chỉ cần $287\text{ G}\mu$ để xử lý các tùy chọn đã rút gọn và khám phá ra $30{,}286{,}432$ lời giải. Tốc độ đó nhanh hơn $7.5$ lần so với $2162\text{ G}\mu$ mà nó sẽ cần nếu không có bước rút gọn.

Như vậy, tiền xử lý là một con dao hai lưỡi (mixed bag). Nó có thể thắng lớn, hoặc có thể chỉ là sự lãng phí thời gian. Chúng ta có thể phòng ngừa rủi ro bằng cách cấp phát một ngân sách cố định — chẳng hạn bằng cách quyết định rằng Thuật toán P sẽ chỉ được phép chạy tối đa một phút hoặc đại loại thế. Các cấu trúc dữ liệu của nó ở trong trạng thái "an toàn" tại đầu bước P3; do đó chúng ta có thể nhảy từ đó thẳng tới bước P10 nếu chúng ta không muốn chạy cho đến khi hoàn tất.

Dĩ nhiên, việc tiền xử lý cũng có thể được áp dụng cho các bài toán con nảy sinh ở giữa một phép tính dài hơn. Một sự cân bằng cẩn thận giữa các chiến lược khác nhau có thể là chìa khóa để giải quyết những bài toán đặc biệt hóc búa.


#### Các lời giải có chi phí nhỏ nhất (Minimum-cost solutions)

Nhiều bài toán phủ chính xác mà chúng ta đã nghiên cứu có rất ít lời giải, nếu có. Trong những trường hợp như vậy, niềm vui của chúng ta là khám phá ra những viên ngọc quý hiếm. Nhưng trong nhiều trường hợp khác, các bài toán lại có vô số lời giải; và đối với những bài toán như vậy, cho đến nay chúng ta đã tập trung sự chú ý của mình vào tác vụ cực tiểu hóa lượng thời gian cho mỗi lời giải, giả sử rằng tất cả các lời giải đều thú vị.

Một góc nhìn mới nảy sinh khi mỗi tùy chọn của bài toán của chúng ta được gán một *chi phí* (*cost*) không âm. Khi đó việc tìm kiếm các lời giải có chi phí nhỏ nhất trở thành điều tự nhiên. Và lý tưởng nhất là chúng ta muốn làm điều này mà hoàn toàn không phải kiểm tra quá nhiều lời giải có chi phí cao; về cơ bản chúng là vô ích, nhưng một lời giải có chi phí thấp thì có thể là vô giá.

May mắn thay, có một cách khá đơn giản để sửa đổi các thuật toán của chúng ta, sao cho chúng thực sự sẽ tìm ra các lời giải có chi phí nhỏ nhất khá nhanh chóng. Nhưng trước khi xem xét chi tiết những sửa đổi đó, sẽ rất hữu ích nếu nhìn qua một số ví dụ về những gì có thể làm được.

Hãy xét, chẳng hạn, bài toán các cặp Langford dưới góc nhìn này. Chúng ta đã nhận xét ở gần ngay đầu Chương 7 rằng có $2L_{16} = 653{,}443{,}600$ cách để đặt $32$ con số $\{1, 1, 2, 2, \dots, 16, 16\}$ vào một mảng $a_1 a_2 \dots a_{32}$ sao cho có đúng $i$ mục nhập nằm giữa hai lần xuất hiện của $i$, với $1 \le i \le 16$. Và chúng ta đã khẳng định rằng cách ghép cặp được hiển thị trong 7–(3), cụ thể là
$$2\ 3\ 4\ 2\ 1\ 3\ 1\ 4\ 16\ 13\ 15\ 5\ 14\ 7\ 9\ 6\ 11\ 5\ 12\ 10\ 8\ 7\ 6\ 13\ 9\ 16\ 15\ 14\ 11\ 8\ 10\ 12, \tag{106}$$
là một trong $12{,}016$ lời giải cực đại hóa tổng $\Sigma_1 = \sum_{k=1}^{32} k a_k$. Hệ quả là *đảo ngược* của cách ghép cặp đó, cụ thể là
$$12\ 10\ 8\ 11\ 14\ 15\ 16\ 9\ 13\ 6\ 7\ 8\ 10\ 12\ 5\ 11\ 6\ 9\ 7\ 14\ 5\ 15\ 13\ 16\ 4\ 1\ 3\ 1\ 2\ 4\ 3\ 2, \tag{107}$$

<!-- [Vol. 4B | Book Page 112 | PDF Page 132] -->
<a id="page-112"></a>

là một trong $12{,}016$ lời giải *cực tiểu hóa* $\Sigma_1$. Chúng ta đã lưu ý trong (16) ở trên rằng các cặp Langford là lời giải cho một bài toán phủ chính xác đơn giản, có các tùy chọn ‘$i\ s_j\ s_k$’ biểu diễn các phép gán $a_j = i$ và $a_k = i$. Do đó, nếu chúng ta gắn chi phí $\$(ji + ki)$ với tùy chọn ‘$i\ s_j\ s_k$’, các lời giải có chi phí nhỏ nhất sẽ chính xác là những cách ghép cặp Langford cực tiểu hóa $\Sigma_1$. (Xem bài tập 226.)

Dĩ nhiên, một cách để cực tiểu hóa tổng chi phí là thăm tất cả các lời giải và tính từng tổng riêng lẻ. Nhưng có một cách tốt hơn: Biến thể chi phí nhỏ nhất của Thuật toán X dưới đây, mà chúng ta sẽ gọi là Thuật toán $\text{X}^\$$, tìm ra một lời giải có chi phí $\$3708$ và chứng minh tính cực tiểu của nó chỉ sau $60$ gigamem tính toán. Tốc độ đó nhanh hơn gấp $36$ lần so với việc sử dụng Thuật toán X thông thường, vốn cần $2.2$ *teramem* để chạy qua toàn bộ tập hợp các lời giải.

Hơn nữa, Thuật toán $\text{X}^\$$ không dừng lại ở đó. Nó thực sự sẽ tính ra $K$ lời giải có chi phí thấp nhất, cho bất kỳ giá trị $K$ cho trước nào. Chẳng hạn, nếu chúng ta lấy $K = 12500$, nó chỉ cần $70$ gigamem để khám phá ra $12{,}016$ lời giải có chi phí $\$3708$, cùng với $484$ lời giải có chi phí thấp kế tiếp (tình cờ là $\$3720$).

Tin tức thậm chí còn tốt hơn nữa khi chúng ta thử cực tiểu hóa $\Sigma_2 = \sum_{k=1}^{32} k^2 a_k$ thay vì $\Sigma_1$. Thuật toán $\text{X}^\$$ chỉ cần $28\text{ G}\mu$ để chứng minh rằng giá trị nhỏ nhất của $\Sigma_2$ là $\$68880$. Và tuyệt vời hơn nữa là sự thật, thu được chỉ trong $10\text{ G}\mu$, rằng giá trị nhỏ nhất của $\sum_{k=1}^{32} k a_k^2$ là $\$37552$, đạt được *duy nhất* bởi cách ghép cặp đáng chú ý
$$16\ 14\ 15\ 9\ 6\ 13\ 5\ 7\ 12\ 10\ 11\ 6\ 5\ 9\ 8\ 7\ 14\ 16\ 15\ 13\ 10\ 12\ 11\ 8\ 4\ 1\ 3\ 1\ 2\ 4\ 3\ 2, \tag{108}$$
mà tình cờ cũng cực tiểu hóa cả $\Sigma_1$ lẫn $\Sigma_2$! (Xem bài tập 229.)

Một tác vụ tổ hợp kinh điển khác, bài toán $16$ quân hậu, cung cấp một ví dụ giàu tính sư phạm khác. Chúng ta biết từ các thảo luận trước rằng có đúng $14{,}772{,}512$ cách để đặt $16$ quân hậu không ăn nhau trên một bàn cờ $16 \times 16$. Chúng ta cũng biết rằng Thuật toán X cần khoảng $40\text{ G}\mu$ tính toán để thăm tất cả chúng, khi chúng ta cung cấp cho nó các tùy chọn giống như (23).

Hãy giả sử rằng chi phí của việc đặt một quân hậu vào ô $(i, j)$ là *khoảng cách* từ ô đó tới tâm của bàn cờ. (Nếu chúng ta đánh số các hàng và các cột từ $1$ đến $16$, khoảng cách đó $d(i, j)$ là $\sqrt{(i - 17/2)^2 + (j - 17/2)^2}$; nó biến thiên từ $d(8, 8) = 1/\sqrt{2}$ đến $d(1, 1) = 15/\sqrt{2}$.) Như vậy chúng ta muốn tập trung các quân hậu ở gần tâm nhất có thể, mặc dù nhiều quân hậu trong số đó phải nằm ở hoặc gần các cạnh biên bởi vì phải có một quân hậu ở mỗi hàng và một quân hậu ở mỗi cột.

![Fig. 74. Optimum solutions to the 16 queens problem](../../assets/vol4b/fig_7_2_2_1_74.png)

**Hình 74.** Các lời giải tối ưu cho bài toán $16$ quân hậu, đặt chúng (a) gần tâm nhất có thể, hoặc (b, c) xa tâm nhất có thể.

<!-- [Vol. 4B | Book Page 113 | PDF Page 133] -->
<a id="page-113"></a>

Hình 74(a) chỉ ra cách cực tiểu hóa tổng chi phí — và câu trả lời này hóa ra thực sự là duy nhất, ngoại trừ phép quay và phép phản xạ. Tương tự, các Hình 74(b) và 74(c) hiển thị các cách đặt *cực đại hóa* chi phí. (Kỳ lạ thay, những lời giải đó có thể thu được từ nhau bằng cách phản xạ tám hàng ở giữa, mà không làm thay đổi bốn hàng trên cùng hay bốn hàng dưới cùng.) Thuật toán $\text{X}^\$$, với $K = 9$, khám phá và chứng minh tính tối ưu của những cách đặt đó chỉ trong (a) $3.7\text{ G}\mu$; (b, c) $0.8\text{ G}\mu$.

Những sửa đổi chuyển đổi Thuật toán X thành Thuật toán $\text{X}^\$$ cũng chuyển đổi Thuật toán C thành Thuật toán $\text{C}^\$$. Do đó chúng ta có thể tìm các lời giải có chi phí nhỏ nhất cho các bài toán XCC, vốn vượt xa khỏi các bài toán phủ chính xác thông thường.

Chẳng hạn, đây là một bài toán đồ chơi giờ đây trở nên khả giải: *Hãy đặt mười số nguyên tố có 5 chữ số khác nhau vào các hàng và các cột của một mảng $5 \times 5$, sao cho tích của chúng nhỏ nhất có thể.* (Một số nguyên tố có 5 chữ số là một trong $8363$ số nguyên tố nằm giữa $10007$ và $99991$, tính cả hai đầu mút.) Một "hình vuông nguyên tố" ("prime square") như vậy, được tạo thành hoàn toàn từ các số nguyên tố nhỏ hơn $30000$, là
$$\left[\begin{array}{ccccc}
2 & 1 & 2 & 1 & 1 \\
2 & 0 & 1 & 0 & 1 \\
1 & 1 & 0 & 0 & 3 \\
1 & 1 & 0 & 6 & 9 \\
1 & 1 & 1 & 1 & 3
\end{array}\right]. \tag{109}$$

Để thiết lập bài toán này dưới dạng một bài toán XCC, hãy đưa vào mười mục sơ cấp $\{a_1, a_2, a_3, a_4, a_5\}$ và $\{d_1, d_2, d_3, d_4, d_5\}$ biểu diễn "hàng ngang" ("across") và "cột dọc" ("down"), cùng với $25$ mục thứ cấp $ij$ với $1 \le i, j \le 5$ biểu diễn các ô của mảng, cùng với $8363$ mục thứ cấp bổ sung $p_1 p_2 p_3 p_4 p_5$, một mục cho mỗi số nguyên tố đủ tiêu chuẩn $p = p_1 p_2 p_3 p_4 p_5$. Khi đó các tùy chọn để đặt $p$ vào hàng $i$ hoặc cột $j$ là
$$\begin{aligned}
&\text{‘}a_i\quad i1\text{:}p_1\quad i2\text{:}p_2\quad i3\text{:}p_3\quad i4\text{:}p_4\quad i5\text{:}p_5\quad p_1 p_2 p_3 p_4 p_5\text{’}; \\
&\text{‘}d_j\quad 1j\text{:}p_1\quad 2j\text{:}p_2\quad 3j\text{:}p_3\quad 4j\text{:}p_4\quad 5j\text{:}p_5\quad p_1 p_2 p_3 p_4 p_5\text{’}.
\end{aligned} \tag{110}$$
Chẳng hạn, ‘$a_4\ 41\text{:}1\ 42\text{:}1\ 43\text{:}0\ 44\text{:}6\ 45\text{:}9\ 11069$’ kích hoạt số nguyên tố $11069$ trong (109).

Đây là một ví dụ tốt nơi việc tiền xử lý tỏ ra hữu ích, bởi vì các số nguyên tố có thể sử dụng được trong $a_1$ và $d_1$ không được phép chứa chữ số $0$; hơn nữa, các số nguyên tố có thể sử dụng được trong $a_5$ và $d_5$ chỉ được phép chứa các chữ số $\{1, 3, 7, 9\}$. Thuật toán P tự mình khám phá ra những sự thật đó, mà không cần được mách bảo bất cứ điều gì đặc biệt về lý thuyết số. Nó rút gọn $83630$ tùy chọn của (110) xuống chỉ còn $62900$; và những sự rút gọn đó cung cấp các manh mối hữu ích cho việc lựa chọn các mục để phân nhánh.

Ước lượng Monte Carlo của bài tập 86 cho chúng ta biết rằng có xấp xỉ $6 \times 10^{14}$ cách khác nhau để lắp mười số nguyên tố vào một mảng $5 \times 5$ — một con số khổng lồ. Có lẽ chúng ta không cần phải xem xét quá nhiều khả năng trong số đó, thế nhưng không hề dễ để quyết định xem những khả năng nào trong đó có thể được bỏ qua một cách an toàn không cần kiểm tra.

Để cực tiểu hóa tích của các số nguyên tố, chúng ta gán chi phí $\$(\ln p)$ cho mỗi tùy chọn trong (110). (Cách này hoạt động được bởi vì lôgarit của một tích bằng tổng các lôgarit của các thừa số.) Chính xác hơn, chúng ta sử dụng chi phí $\$\lfloor C \ln p \rfloor$, trong đó $C$ đủ lớn để làm cho sai số chặt cụt trở nên không đáng kể, nhưng không quá lớn đến mức gây ra tràn số học, bởi vì Thuật toán $\text{C}^\$$ muốn tất cả các chi phí đều là số nguyên.

Mỗi lời giải đều có cùng chi phí với chuyển vị của nó. Do đó chúng ta có thể thu được năm hình vuông nguyên tố tốt nhất bằng cách yêu cầu Thuật toán $\text{C}^\$$ tính ra $K = 10$ lời giải có chi phí

<!-- [Vol. 4B | Book Page 114 | PDF Page 134] -->
<a id="page-114"></a>

thấp nhất, mà mỗi lời giải trong đó xuất hiện hai lần. Dưới đây là năm hình vuông đó, với hình tốt nhất ở ngoài cùng bên trái:
$$\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 1 & 0 & 3 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 7 & 6 & 9 \\
1 & 1 & 1 & 7 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 1 & 0 & 3 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 7 & 7 & 1 \\
1 & 1 & 1 & 9 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 9 & 9 \\
1 & 1 & 1 & 1 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 6 & 3 \\
1 & 1 & 1 & 7 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 6 & 3 \\
1 & 1 & 1 & 9 & 7
\end{array}\right]. \tag{111}$$
Thời gian chạy, $440\text{ G}\mu$, hẳn đã là $1270\text{ G}\mu$ nếu không có tiền xử lý; vì vậy $280\text{ G}\mu$ đã bỏ ra trong bước tiền xử lý là hoàn toàn xứng đáng. Nhưng năm lời giải có chi phí lớn nhất,
$$\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 6 & 8 & 9 \\
9 & 9 & 7 & 9 & 3 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 9 & 8 & 9 & 9 \\
9 & 6 & 7 & 9 & 9 \\
9 & 8 & 7 & 3 & 7 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 7 & 1 \\
9 & 9 & 9 & 7 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 8 & 1 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 7 & 7 \\
9 & 9 & 9 & 7 & 1
\end{array}\right] \tag{112}$$
(lớn nhất ở ngoài cùng bên phải), có thể được tìm thấy chỉ trong $22\text{ G}\mu$, không cần tiền xử lý.

Bây giờ hãy chuyển từ các bài toán thuần túy toán học sang một số kịch bản "hữu cơ" điển hình hơn của thế giới thực. $48$ tiểu bang tiếp giáp nhau của Hoa Kỳ

![Planar graph of the USA's 48 contiguous states (113)](../../assets/vol4b/eq_7_2_2_1_113.png)

$$\tag{113}$$

xác định một đồ thị phẳng thú vị vốn đã cung cấp cho chúng ta nhiều ví dụ giàu tính sư phạm. Đồ thị $G$ này có $48$ đỉnh và $105$ cạnh. Giả sử chúng ta muốn phân hoạch nó thành tám đồ thị con liên thông gồm sáu đỉnh mỗi đồ thị. Số lượng cạnh ít nhất cần loại bỏ để làm được điều đó là bao nhiêu?

À, bài tập 7.2.2–76 đã cho chúng ta biết cách liệt kê tất cả các tập hợp con liên thông gồm sáu tiểu bang, và tình cờ có $11505$ tập hợp con như vậy. Điều đó mang lại cho chúng ta $11505$ tùy chọn cho một bài toán phủ chính xác trên $48$ mục, mà các lời giải của nó chính xác là những phân hoạch tiềm năng đang được quan tâm. Tổng số lượng lời giải hóa ra là $4{,}536{,}539$; và Thuật toán X có khả năng thăm tất cả chúng, với chi phí là $807$ gigamem.

Nhưng hãy thử làm tốt hơn, bằng cách sử dụng Thuật toán $\text{X}^\$$. Mỗi đồ thị con cảm sinh $G|U$ có một *chi phí ngoại vi* (*exterior cost*), tức là số lượng cạnh nối từ $U$ tới các đỉnh không nằm trong $U$. Khi chúng ta phân hoạch một đồ thị bằng cách loại bỏ các cạnh, mỗi cạnh như vậy đóng góp vào chi phí ngoại vi của hai trong số các thành phần còn lại; do đó số lượng cạnh bị loại bỏ bằng đúng một nửa tổng các chi phí ngoại vi. Vì vậy phân hoạch tốt nhất tương ứng với lời giải có chi phí nhỏ nhất cho bài toán phủ chính xác của chúng ta, nếu chúng ta gán các chi phí ngoại vi cho mỗi tùy chọn. Chẳng hạn, một trong $11505$ tùy chọn là
$$\text{‘}\texttt{ND SD NE KS OK TX}\text{’}, \tag{114}$$
và chúng ta gán một chi phí là $\$19$ cho tùy chọn đó.

Thuật toán $\text{X}^\$$ giờ đây sốt sắng tìm ra, chỉ trong $3.2$ gigamem, rằng lời giải tối ưu có chi phí $\$72$. Do đó chúng ta thu được phân hoạch mong muốn bằng cách chỉ loại bỏ $36$ cạnh.

<!-- [Vol. 4B | Book Page 115 | PDF Page 135] -->
<a id="page-115"></a>

Trước khi nhìn vào câu trả lời, hãy ngắm nhìn bài toán thêm một chút nữa, bởi vì chúng ta vẫn chưa khám phá ra cách tốt nhất để giải nó! Một sự kiểm tra kỹ hơn cho thấy tùy chọn (114) là vô ích, bởi vì nó thực sự không bao giờ có thể xuất hiện trong bất kỳ lời giải nào: Nó cắt đồ thị thành hai mảnh, với $11$ tiểu bang ở bên trái và $31$ tiểu bang ở bên phải. (Chúng ta đã bắt gặp một tình huống tương tự trước đó trong (38).) Thực tế, $4961$ trong số $11505$ tùy chọn hóa ra là không sử dụng được, vì cùng một lý do về bản chất. Tiểu bang Maine (`ME`), chẳng hạn, thuộc về $25$ đồ thị con liên thông bậc $6$; nhưng chúng ta có thể dễ dàng thấy rằng cách duy nhất để đưa `ME` vào phân hoạch cuối cùng là nhóm nó với năm tiểu bang khác của vùng New England (`NH`, `VT`, `MA`, `CT`, `RI`). Bài tập 242 giải thích cách phát hiện và loại bỏ nhanh chóng các tùy chọn vô ích.

Bài toán còn lại, có $6544$ tùy chọn, được giải bởi Thuật toán X trong $327\text{ G}\mu$ và bởi Thuật toán $\text{X}^\$$ chỉ trong $1046\text{ M}\mu$.

Về cơ bản cùng các phương pháp đó sẽ phân hoạch đồ thị một cách đẹp đẽ thành sáu cụm liên thông bậc tám. Lần này bài toán phủ chính xác có $40520$ tùy chọn sau khi rút gọn, và tổng cộng $4{,}177{,}616$ lời giải. Nhưng Thuật toán $\text{X}^\$$ cần chưa tới $2\text{ G}\mu$ để xác định chi phí nhỏ nhất, bằng $\$54$.

Dưới đây là các ví dụ về những phân hoạch tối ưu được tìm thấy, $8 \times 6$ và $6 \times 8$:

![Optimum partitions 8 x 6 and 6 x 8 of the contiguous-USA graph (115)](../../assets/vol4b/eq_7_2_2_1_115.png)

$$\tag{115}$$

Trong mỗi trường hợp, mức tối ưu thực sự có thể đạt được theo hai cách: Ở bên trái, người ta có thể hoán đổi sự trực thuộc của `VA` và `WV`; ở bên phải, một phép xáo trộn xoay vòng phức tạp hơn (`MI NE LA VA`) có thể được sử dụng.

Cũng rất bổ ích khi giải một loại bài toán khác, cụ thể là sử dụng dữ liệu điều tra dân số và phân hoạch $G$ dựa trên *dân số* của mỗi tiểu bang. Chẳng hạn, hãy thử tìm tám cụm liên thông mà mỗi cụm chứa gần như cùng một số lượng người. Tổng dân số, $P$, của $48$ tiểu bang theo thống kê chính thức là $306084180$ vào năm 2010. Chúng ta muốn mỗi cụm đại diện cho $P/8$ người, hoặc gần với $P/8$ nhất có thể. Con số đó vào khoảng $38$ triệu người mỗi cụm.

Thuật toán của bài tập 242 sẽ tìm và rút gọn tất cả các đồ thị con liên thông có tổng dân số $x$ thỏa mãn $L \le x < U$, cho bất kỳ cận $L$ và $U$ cho trước nào. Nếu chúng ta lấy $L > \lfloor P/9 \rfloor$ (tức là khoảng $34$ triệu) và $U \le \lceil P/7 \rceil$ (tức là khoảng $44$ triệu), những đồ thị con ứng cử viên đó sẽ xác định một bài toán phủ chính xác mà đối với nó mọi lời giải đều sử dụng đúng tám tùy chọn, bởi vì $9x > P$ và $7x < P$.

Thuật toán đó chứng minh rằng $G$ chứa $1{,}926{,}811$ tập hợp tiểu bang liên thông có dân số nằm trong $[34009354 \mathinner{\ldotp\ldotp} 43726312)$; và nó cắt tỉa bỏ đi $1{,}571{,}057$ tập hợp trong số đó, để lại $355{,}754$. Nhưng như vậy là quá mức cần thiết. Bài toán này có đủ sự linh hoạt để lời giải cuối cùng của nó có thể được kỳ vọng là chỉ chứa những tập hợp có dân số khá gần với $38$ triệu. Do đó chúng ta hoàn toàn có thể tự giới hạn mình vào khoảng $[37000000 \mathinner{\ldotp\ldotp} 39000000)$ để thay thế. Có $34{,}111$ tùy chọn như vậy; chắc hẳn chừng đó sẽ đủ để giải quyết bài toán của chúng ta.

<!-- [Vol. 4B | Book Page 116 | PDF Page 136] -->
<a id="page-116"></a>

À, điều đó nghe rất hợp lý, nhưng thật không may nó lại không hoạt động: $34{,}111$ tùy chọn đó không có lời giải nào, bởi vì Thuật toán X không thể sử dụng chúng để phủ `NY` (New York)! Hãy lưu ý rằng `NY` là một điểm khớp (articulation point) của $G$. Dân số của New York vào khoảng $19.4$ triệu người, và dân số gộp lại của sáu tiểu bang vùng New England vào khoảng $14.3$ triệu người. Bất kỳ tùy chọn nào phủ New York thì tốt hơn hết cũng phải phủ luôn toàn bộ vùng New England, nếu không vùng New England sẽ bị mắc kẹt cô lập. Như vậy tổng cộng là $19.4 + 14.3 = 33.7$ triệu người. Những láng giềng duy nhất khác của New York là New Jersey ($8.8$ triệu) và Pennsylvania ($12.7$ triệu); việc thêm bất kỳ bang nào trong hai bang đó cũng sẽ đưa chúng ta vượt quá $42$ triệu.

Vì vậy rõ ràng chúng ta sẽ không thể phủ New York bằng một cụm gần với mức $38$ triệu mong muốn. Chúng ta sẽ cần hoặc là một cụm hạng nhẹ (New York cộng với New England) hoặc là một cụm hạng nặng (có cả New Jersey nữa). Hãy đưa thêm hai tùy chọn đó vào cùng với $34{,}111$ tùy chọn kia.

Hãy lưu ý rằng bài toán này khá khác biệt so với những bài toán khác mà chúng ta đã thảo luận, bởi vì các tùy chọn của nó biến thiên rất lớn về kích thước. Một trong các tùy chọn chỉ chứa duy nhất một tiểu bang, `CA` (California), có dân số lớn nhất ($37.3$ triệu); những tùy chọn khác chứa tới mười lăm tiểu bang, gần như vắt ngang lục địa từ `DE` tới `NV`.

Bây giờ chúng ta gán chi phí $\$(x^2)$ cho mỗi tùy chọn có dân số $x$, bởi vì các lời giải có chi phí nhỏ nhất khi đó sẽ cực tiểu hóa tổng bình phương các độ lệch $(x_1 - P/8)^2 + \cdots + (x_8 - P/8)^2$. (Xem bài tập 243.) Cách này hoạt động rất tốt; và Thuật toán $\text{X}^\$$ chỉ cần $3.3$ gigamem để tìm ra lời giải tối ưu dưới đây. Bảy tùy chọn không liên quan đến New York đều chứa từ $37.3$ đến $38.1$ triệu người.

Một phân tích tương tự, phân hoạch thành sáu cụm có dân số ngang nhau thay vì tám cụm, mang lại trong $1.1\text{ G}\mu$ một lời giải có chi phí nhỏ nhất mà sáu mức dân số của nó đều nằm trong khoảng $[50650000 \mathinner{\ldotp\ldotp} 51150000]$. Cả hai lời giải đều được minh họa ở đây, với diện tích của mỗi đỉnh tỷ lệ thuận với dân số của nó:

![Equipopulated partitions into 8 and 6 clusters of the contiguous-USA graph (116)](../../assets/vol4b/eq_7_2_2_1_116.png)

$$\tag{116}$$

Trong cả hai trường hợp, lời giải đều là duy nhất. (Và trong cả hai trường hợp, hãy nhìn thẳng vào sự thật, lời giải cũng khá kỳ dị. Những phân hoạch như thế này chỉ có thể được nhào nặn ra bởi một chiếc máy tính. Bài tập 246 thảo luận các lời giải xấp xỉ ít lập dị hơn.)

#### \*Cài đặt các ngưỡng cắt chi phí nhỏ nhất (Implementing the min-cost cutoffs)

Được rồi, giờ chúng ta đã thấy rất nhiều lý do tại sao các Thuật toán $\text{X}^\$$ và $\text{C}^\$$ lại đáng mong ước. Nhưng chính xác thì làm thế nào chúng ta có thể thu được những thuật toán đó bằng cách mở rộng Thuật toán X và C? Chỉ cần mô tả Thuật toán $\text{C}^\$$ là đủ.

Sứ mệnh của Thuật toán $\text{C}^\$$ là tìm $K$ lời giải có chi phí nhỏ nhất. Chính xác hơn, nó phải khám phá ra $K$ lời giải có tổng chi phí nhỏ nhất có thể, với sự hiểu ngầm rằng các lời giải khác nhau có thể có cùng chi phí. Hãy tưởng tượng, chẳng hạn, một bài toán có đúng mười lời giải, và chi phí của chúng là $\$3$, $\$1$, $\$4$, $\$1$, $\$5$, $\$9$, $\$2$, $\$6$, $\$5$, $\$3$, theo thứ tự mà Thuật toán C sẽ

<!-- [Vol. 4B | Book Page 117 | PDF Page 137] -->
<a id="page-117"></a>

khám phá ra chúng. Thuật toán $\text{C}^\$$ sẽ không khác gì Thuật toán C cho đến khi nó đã tìm được $K$ lời giải, bởi vì $K$ lời giải đó biết đâu lại hóa ra là tốt nhất. Tuy nhiên, sau khi $K$ lời giải đã được biết, nó sẽ trở nên khó tính hơn: Nó sẽ chỉ chấp nhận một lời giải mới nếu lời giải đó tốt hơn một trong $K$ lời giải tốt nhất mà nó đang biết. Do đó nếu $K = 3$, chẳng hạn, các lời giải được chấp nhận sẽ có chi phí là $\$3$, $\$1$, $\$4$, $\$1$, $\$2$; Thuật toán $\text{C}^\$$ sẽ không tìm năm lời giải kia.

Để cài đặt hành vi đó, chúng ta duy trì một bảng $\text{BEST}$, chứa $K$ chi phí nhỏ nhất được biết cho đến thời điểm hiện tại. Bảng đó được "sắp thứ tự đống" ("heap ordered"), với

$$\text{BEST}[\lfloor j/2 \rfloor] \ge \text{BEST}[j] \qquad \text{với } 1 \le \lfloor j/2 \rfloor < j \le K \tag{117}$$

(xem Phương trình 5.2.3–(3)). Nói riêng, $\text{BEST}[1]$ sẽ là giá trị lớn nhất trong $K$ chi phí nhỏ nhất, và chúng ta gọi nó là *giá trị ngưỡng cắt* (*cutoff value*), $T$. Thuật toán $\text{C}^\$$ sẽ bác bỏ bất kỳ lời giải nào có chi phí từ $T$ trở lên. Ban đầu, $\text{BEST}[j] = \infty$ với $1 \le j \le K$; sau đó mỗi lời giải mới có chi phí $c < T$ sẽ được "sàng" ("sifted") vào trong bảng $\text{BEST}$ giống như trong Thuật toán 5.2.3H. Do đó các giá trị ngưỡng cắt liên tiếp trong ví dụ trên, nếu $K = 3$, sẽ là $\infty$, $\infty$, $4$, $3$, $3$, $3$, $2$, $2$, $2$, $2$. Nếu $K = 4$ chúng sẽ là $\infty$, $\infty$, $\infty$, $4$, $4$, $4$, $3$, $3$, $3$, $3$.

Thuật toán $\text{C}^\$$ thêm một trường $\text{COST}$ vào mỗi nút, qua đó làm cho mỗi nút lớn hơn trước $64$ bit. Bước $\text{C1}^\$$ lưu trữ chi phí của mỗi tùy chọn, được giả sử là một số nguyên không âm, trong mỗi nút thuộc về tùy chọn đó.

Các chi phí trong mỗi danh sách tùy chọn được tạo ra bởi bước $\text{C1}^\$$ đều được *sắp thứ tự*, sao cho

$$\text{COST}(x) \le \text{COST}(y) \qquad \text{nếu } y = \text{DLINK}(x), \tag{118}$$

bất cứ khi nào cả $x$ lẫn $y$ đều không phải là nút đầu danh sách. Do đó, nếu $p$ là sơ cấp và thuộc về $t$ tùy chọn, ta có $\text{COST}(x_1) \le \text{COST}(x_2) \le \cdots \le \text{COST}(x_t)$, trong đó $x_1 = \text{DLINK}(p)$, $x_{j+1} = \text{DLINK}(x_j)$ với $1 \le j < t$, và $p = \text{DLINK}(x_t)$. Sự kiện này sẽ cho phép chúng ta bỏ qua những tùy chọn quá đắt đỏ không thể là một phần của một lời giải có chi phí nhỏ nhất.

Vì mục đích này, chúng ta tổng quát hóa các phép toán cơ sở là phủ, thanh lọc, bỏ phủ, và hủy thanh lọc (xem (50)–(57)), bằng cách đưa thêm vào một tham số *ngưỡng* (*threshold*) $\vartheta$: Các vòng lặp của chúng trong Thuật toán $\text{C}^\$$ giờ đây viết là 'Trong khi $q \ne i$ và $\text{COST}(q) < \vartheta$' thay vì chỉ đơn giản là 'Trong khi $q \ne i$'. Chúng ta cũng thay đổi các phép toán bỏ phủ và hủy thanh lọc, sao cho giờ đây chúng đi xuống dưới bằng các $\text{DLINK}$ thay vì đi lên trên bằng các $\text{ULINK}$. Hơn nữa, chúng ta làm cho phép toán bỏ ẩn của (15) đi từ trái sang phải, với $q$ tăng dần, giống hệt như phép ẩn làm trong (13). (Những quy ước này rõ ràng bất chấp các quy tắc mà nhờ đó chúng ta đã thiết lập tính đúng đắn của các liên kết nhảy múa ngay từ đầu! Nhưng chúng ta gặp may, bởi vì chúng được biện minh bởi lý thuyết trong bài tập 2.)

Tại mức $l$ của quá trình tìm kiếm, Thuật toán $\text{C}^\$$ đã xây dựng được một lời giải bộ phận, bao gồm $l$ tùy chọn được biểu diễn bởi các nút $x_0 \ldots x_{l-1}$. Gọi $C_l$ là tổng chi phí của chúng. Trong bước $\text{C4}^\$$ chúng ta đặt $x_l \leftarrow \text{DLINK}(i)$, sau đó phủ mục $i$ bằng cách sử dụng giá trị ngưỡng $\vartheta_0 = T - C_l - \text{COST}(x_l)$. (Mục $i$ sẽ đã được chọn sao cho $\vartheta_0 > 0$.) Quá trình phủ giờ đây sẽ diễn ra nhanh hơn trước, nếu $\vartheta_0$ khá thấp, bởi vì nó sẽ không bận tâm tới việc ẩn đi những tùy chọn không thể nằm trong một lời giải được chấp nhận. Chúng ta cần ghi nhớ giá trị của $\vartheta_0$, để chính xác cùng ngưỡng đó sẽ được sử dụng khi quay lui; vì vậy bước $\text{C4}^\$$ đặt $\text{TH0}[l] \leftarrow \vartheta_0$, và bước $\text{C7}^\$$ sử dụng $\text{TH0}[l]$ làm ngưỡng để bỏ phủ mục $i$, trong đó $\text{TH0}$ là một mảng phụ trợ.

Giá trị ngưỡng cắt $T$ giảm dần khi quá trình tính toán tiếp diễn. Do đó ngưỡng $\vartheta = T - C_l - \text{COST}(x_l)$ được sử dụng trong bước $\text{C5}^\$$ cho việc phủ và thanh lọc có thể

<!-- [Vol. 4B | Book Page 118 | PDF Page 138] -->
<a id="page-118"></a>

khác nhau ở mỗi lần. Bước $\text{C5}^\$$ cần chuyển thẳng tới $\text{C7}^\$$ nếu $\vartheta \le 0$. Ngược lại nó đặt $\text{TH}[l] \leftarrow \vartheta$ trong bước đó, và sử dụng $\text{TH}[l]$ cho việc hoàn tác trong bước $\text{C6}^\$$, trong đó $\text{TH}$ là một mảng phụ trợ khác.

Bước $\text{C3}^\$$, bước chọn mục để phân nhánh tại mức $l$, dĩ nhiên có tầm quan trọng sống còn. Nếu một mục sơ cấp $i$ nào đó không có tùy chọn nào, hoặc nếu chi phí của tùy chọn ít đắt đỏ nhất của nó cao đến mức không thể dẫn tới một lời giải tốt hơn những gì chúng ta đã tìm thấy, bước $\text{C3}^\$$ cần nhảy ngay lập tức tới bước $\text{C8}^\$$. Ngược lại, nhiều chiến lược rất đáng để khảo sát, và ở đây chỉ có không gian để thảo luận phương pháp đã được sử dụng trong các thí nghiệm của tác giả: Những kết quả tốt đã thu được bằng cách chọn một mục $i$ có ít tùy chọn không-quá-đắt-đỏ nhất, như trong heuristic MRV. Trong trường hợp đồng hạng, bản cài đặt của tác giả đã chọn một mục $i$ mà tùy chọn ít đắt đỏ nhất của nó có chi phí *lớn nhất*. (Mục đó sớm hay muộn cũng phải được phủ, vì vậy không có cách nào tránh khỏi việc phải trả từng ấy chi phí. Có lẽ chúng ta có cơ hội tốt hơn để sớm đạt tới một ngưỡng cắt nếu chúng ta cực đại hóa cơ hội thất bại của mình.) Bài tập 248 trình bày chi tiết đầy đủ.

Nhiều ứng dụng của Thuật toán $\text{C}^\$$ có những đặc điểm riêng cho phép chúng ta cắt tỉa các nhánh không hiệu quả khỏi cây tìm kiếm từ rất lâu trước khi chúng bị cắt bỏ bởi các phương pháp đã thảo luận cho đến nay. Chẳng hạn, mỗi tùy chọn trong bài toán "hình vuông nguyên tố" của chúng ta có đúng một mục sơ cấp (xem (110)). Trong những trường hợp như vậy, chúng ta biết rằng mọi lời giải thu được bằng cách mở rộng $x_0 \ldots x_{l-1}$ đều phải có chi phí ít nhất là

$$C_l + \text{COST}(\text{DLINK}(i_1)) + \cdots + \text{COST}(\text{DLINK}(i_t)), \tag{119}$$

do (118), trong đó $i_1$, $\ldots$, $i_t$ là các mục sơ cấp vẫn đang hoạt động. Nếu tổng này từ $T$ trở lên, bước $\text{C3}^\$$ có thể chuyển ngay lập tức sang bước $\text{C8}^\$$.

Tương tự, trong bài toán $n$ quân hậu, mỗi tùy chọn có đúng hai mục sơ cấp, một mục có dạng $\text{R}_i$ và một mục có dạng $\text{C}_j$. Do đó các mục đang hoạt động $i_1, \ldots, i_t$ phải chứa $t/2$ mục mỗi loại. Gọi $C_{\text{R}}$ và $C_{\text{C}}$ là $\sum \text{COST}(\text{DLINK}(i_j))$, lấy tổng trên các loại đó. Nếu *hoặc* $C_l + C_{\text{R}}$ *hoặc* $C_l + C_{\text{C}}$ đạt $\ge T$, bước $\text{C3}^\$$ có thể nhảy tới $\text{C8}^\$$.

Trong bài toán đầu tiên của chúng ta cho các bang tiếp giáp của Hoa Kỳ, mỗi tùy chọn có đúng $6$ mục. (Xem (114).) Do đó số lượng các mục đang hoạt động, $t$, luôn là một bội số của $6$. Bài tập 249 trình bày một thuật toán đẹp mắt để tìm chi phí nhỏ nhất khả dĩ của $t/6$ tùy chọn tương lai; bước $\text{C3}^\$$ của Thuật toán $\text{C}^\$$ sử dụng phương pháp đó để tìm các ngưỡng cắt sớm.

Bài toán cặp Langford có các tùy chọn gồm ba mục, mà một trong số đó là một chữ số. Các bài toán pentomino có các tùy chọn gồm sáu mục, mà một trong số đó là tên một mảnh ghép. Trong cả hai trường hợp, Thuật toán $\text{C}^\$$ có thể thu được các cận dưới thích hợp cho việc cắt nhánh sớm bằng cách *kết hợp* các chiến lược vừa nêu. (Xem bài tập 250.)

Cuối cùng, Thuật toán $\text{C}^\$$ sử dụng một kỹ thuật quan trọng khác: Nó tạo đà bám tốt hơn bằng cách *tiền xử lý các chi phí*. Hãy lưu ý rằng *nếu $p$ là một mục sơ cấp, và nếu chi phí của mọi tùy chọn bao gồm $p$ đều từ $c$ trở lên, chúng ta có thể giảm chi phí của tất cả các tùy chọn đó đi $c$, mà không làm thay đổi tập hợp các lời giải có chi phí nhỏ nhất*. Điều đó đúng bởi vì $p$ sẽ xuất hiện đúng một lần trong mọi lời giải. Chúng ta có thể nghĩ về $c$ như một khoản *thuế* không thể tránh khỏi hay "phí vào cửa" ("cover charge"), phải được trả "trước".

Nhìn chung có nhiều cách để tiền xử lý các chi phí mà không làm thay đổi bài toán cơ sở. Các chi phí được biến đổi đúng đắn có thể giúp các heuristic của thuật toán đưa ra những lựa chọn thông minh hơn nhiều. Bài tập 247 thảo luận phương pháp đơn giản đã được sử dụng cho bước $\text{C1}^\$$ trong các thí nghiệm của tác giả đã thảo luận trước đó.

<!-- [Vol. 4B | Book Page 119 | PDF Page 139] -->
<a id="page-119"></a>

#### \*Nhảy múa cùng các ZDD (Dancing with ZDDs)

Các lời giải được thăm bởi Thuật toán X trong bước X2 có thể được biểu diễn một cách tự nhiên dưới dạng một cây quyết định, như chúng ta đã thảo luận trong Mục 7.1.4. Chẳng hạn, dưới đây là một cây quyết định cho các lời giải của bài toán phủ tám ô của một bàn cờ $3 \times 3$ bằng bốn quân domino, sau khi ô ở góc $22$ đã bị loại bỏ:

![ZDD decision tree for covering a 3x3 board minus cell 22 with four dominoes (120)](../../assets/vol4b/eq_7_2_2_1_120.png)

$$\tag{120}$$

Sơ đồ này sử dụng các quy ước ZDD tiêu chuẩn: Mỗi nút nhánh nêu tên một tùy chọn. Một đường nét liền có nghĩa là tùy chọn đó được lấy, trong khi một đường nét đứt có nghĩa là nó không được lấy. Các nút lá $\bot$ và $\top$ biểu diễn sự thất bại và sự thành công. Bài toán này có bốn lời giải, tương ứng với bốn đường đi từ gốc tới $\top$.

Chúng ta đã học được trong Mục 7.1.4 rằng các ZDD có thể dễ dàng được thao tác, và rằng một ZDD nhỏ đôi khi có thể đặc trưng cho một họ lớn các lời giải. Nếu gặp may, chúng ta có thể tiết kiệm một lượng khổng lồ thời gian và năng lượng bằng cách chỉ đơn giản sinh ra một ZDD thích hợp thay vì thăm từng lời giải một.

Những sự tiết kiệm như vậy nảy sinh khi cùng một bài toán con xuất hiện lặp đi lặp lại. Chẳng hạn, hai nhánh chụm lại với nhau trong (120) tại nút được đánh dấu '$\ast$'; điều này xảy ra bởi vì bài toán còn lại sau khi đặt hai quân domino '$00\ 10$' và '$01\ 11$' giống hệt với bài toán phần dư sau khi đặt '$00\ 01$' và '$10\ 11$'. "Chúng ta đã từng đến đó và đã làm điều đó rồi." Do đó chúng ta không cần phải lặp lại các hành động trước kia của mình, nếu chúng ta đã xây dựng một ZDD con (subZDD) để ghi nhớ những gì chúng ta đã làm. (Hai cặp vị trí đặt domino đó tạo thành một "cặp đôi" ("bipair"), như đã thảo luận trước đó; nhưng ý tưởng ZDD tổng quát và mạnh mẽ hơn đáng kể.)

Hãy xem xét kỹ hơn các chi tiết ẩn bên dưới. Bài toán phủ chính xác được giải bởi (120) có tám mục $00$, $01$, $10$, $02$, $11$, $20$, $12$, $21$, biểu diễn các ô cần được phủ; và nó có mười tùy chọn sau đây, biểu diễn các vị trí đặt domino:

$$\begin{aligned}
1\text{: } & 00\ 01 &\qquad 3\text{: } & 01\ 02 &\qquad 5\text{: } & 02\ 12 &\qquad 7\text{: } & 10\ 20 &\qquad 9\text{: } & 11\ 21 \\
2\text{: } & 00\ 10 &\qquad 4\text{: } & 01\ 11 &\qquad 6\text{: } & 10\ 11 &\qquad 8\text{: } & 11\ 12 &\qquad 10\text{: } & 20\ 21
\end{aligned} \tag{121}$$

ZDD (120) được biểu diễn nội bộ dưới dạng một dãy các lệnh phân nhánh,

$$\begin{aligned}
I_{12} &= (\bar{2}?\ 8\mathbin{:}11), &\quad I_9 &= (\bar{8}?\ 0\mathbin{:}2), &\quad I_6 &= (\bar{5}?\ 0\mathbin{:}5), \\
I_{11} &= (\bar{4}?\ 10\mathbin{:}3), &\quad I_8 &= (\bar{1}?\ 0\mathbin{:}7), &\quad I_5 &= (\bar{9}?\ 0\mathbin{:}1), \\
I_{10} &= (\bar{3}?\ 0\mathbin{:}9), &\quad I_7 &= (\bar{7}?\ 4\mathbin{:}6), &\quad I_4 &= (\bar{6}?\ 0\mathbin{:}3),
\end{aligned} \qquad \begin{aligned}
I_3 &= (\bar{5}?\ 0\mathbin{:}2), \\
I_2 &= (\overline{10}?\ 0\mathbin{:}1),
\end{aligned} \tag{122}$$

trong đó $0$ và $1$ đại diện cho $\bot$ và $\top$. (Xem, chẳng hạn, 7.1.4–(8).) "Nếu chúng ta không lấy tùy chọn $2$, hãy chuyển sang lệnh $8$; nhưng nếu chúng ta có lấy nó, hãy tiếp tục với lệnh $11$."

<!-- [Vol. 4B | Book Page 120 | PDF Page 140] -->
<a id="page-120"></a>

Một vài sửa đổi đối với Thuật toán X sẽ biến đổi nó từ một phương pháp thăm lời giải thành một bộ xây dựng các ZDD. Thực tế, các kiểm soát màu cũng có thể được xử lý:

**Thuật toán Z** (*Nhảy múa cùng các ZDD*). Cho một bài toán XCC như trong Thuật toán C, thuật toán này xuất ra một ZDD tự do (free ZDD) cho các tập hợp tùy chọn thỏa mãn nó. Các lệnh ZDD $\{I_2, \ldots, I_s\}$ có dạng $(\bar{o}_j?\ l_j\mathbin{:}h_j)$ được minh họa trong (122), và $I_s$ là gốc. (Nhưng nếu bài toán không có lời giải nào, thuật toán kết thúc với $s = 1$, và gốc là $0$.) Các cấu trúc dữ liệu của Thuật toán C được mở rộng thêm một "bộ nhớ đệm ghi nhớ" ("memo cache") bao gồm các chữ ký (signatures) $\text{S}[j]$ và các con trỏ ZDD $\text{Z}[j]$. Bảng các lựa chọn $x_0 x_1 \ldots$ của Thuật toán C được kết hợp thêm hai bảng phụ trợ mới $m_0 m_1 \ldots$ và $z_0 z_1 \ldots$, được đánh chỉ số bởi mức hiện tại $l$.

- **Z1.** [Khởi tạo.] Thiết lập bài toán trong bộ nhớ, như trong bước C1 của Thuật toán C. Đồng thời đặt $N$ bằng số lượng các mục, $Z$ bằng địa chỉ nút ngăn cách cuối cùng, $l \leftarrow 0$, $\text{S}[0] \leftarrow 0$, $\text{Z}[0] \leftarrow 1$, $m \leftarrow 1$, $s \leftarrow 1$.
- **Z2.** [Đi vào mức $l$.] Tạo lập một "chữ ký" $\sigma$ đặc trưng cho bài toán con hiện tại (xem bên dưới). Nếu $\sigma = \text{S}[t]$ với $t$ nào đó (đây là một lần "trúng bộ nhớ đệm" / "cache hit"), đặt $\zeta \leftarrow \text{Z}[t]$ và chuyển sang Z8. Ngược lại đặt $\text{S}[m] \leftarrow \sigma$, $m_l \leftarrow m$, $z_l \leftarrow 0$, và $m \leftarrow m + 1$.
- **Z3.** [Chọn $i$.] Tại thời điểm này các mục $i_1$, $\ldots$, $i_t$ vẫn cần được phủ, như trong bước C3 của Thuật toán C. Hãy chọn một mục trong số chúng, và gọi nó là $i$.
- **Z4.** [Phủ $i$.] Phủ mục $i$ bằng cách sử dụng (12), và đặt $x_l \leftarrow \text{DLINK}(i)$.
- **Z5.** [Thử $x_l$.] Nếu $x_l = i$, chuyển sang Z7. Ngược lại đặt $p \leftarrow x_l + 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{ULINK}(p)$; ngược lại thực hiện $\text{commit}(p, j)$ và đặt $p \leftarrow p + 1$. Đặt $l \leftarrow l + 1$ và quay lại Z2.
- **Z6.** [Thử lại.] Đặt $p \leftarrow x_l - 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $o \leftarrow 1 - j$ và $p \leftarrow \text{DLINK}(p)$; ngược lại thực hiện $\text{uncommit}(p, j)$ và đặt $p \leftarrow p - 1$. Nếu $\zeta \ne 0$, đặt $s \leftarrow s + 1$, xuất ra $I_s = (\bar{o}?\ z_l\mathbin{:}\zeta)$, và đặt $z_l \leftarrow s$. Đặt $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, và quay lại Z5.
- **Z7.** [Quay lui.] Bỏ phủ mục $i$ bằng cách sử dụng (14). Sau đó đặt $\text{Z}[m_l] \leftarrow z_l$ và $\zeta \leftarrow z_l$.
- **Z8.** [Rời khỏi mức $l$.] Kết thúc nếu $l = 0$. Ngược lại đặt $l \leftarrow l - 1$ và chuyển sang Z6. $\blacksquare$

*Quan trọng:* Các phép toán '$\text{commit}$' và '$\text{uncommit}$' trong các bước Z5 và Z6 cần sửa đổi (54)–(57), bằng cách gọi $\text{cover}(j)$, $\text{hide}(q)$, $\text{uncover}(j)$, và $\text{unhide}(q)$ thay vì $\text{cover}'(j)$, $\text{hide}'(q)$, $\text{uncover}'(j)$, và $\text{unhide}'(q)$. Những thay đổi này làm cho mọi bước của Thuật toán Z đều hơi khác một chút so với bước tương ứng của Thuật toán C. (Tuy nhiên chỉ có bước Z2 là thay đổi đáng kể.)

Bài tập 253 chỉ ra rằng một vài thay đổi nữa sẽ làm cho Thuật toán Z tính tổng số lượng lời giải, thay vì (hoặc bên cạnh việc) xuất ra một ZDD.

Chìa khóa dẫn đến thành công của Thuật toán Z là các *chữ ký* được tính trong bước Z2. Phép tính này rất dễ nếu không có các mục thứ cấp: Khi đó chữ ký $\sigma$ chỉ đơn giản là một vectơ bit có độ dài $N$, chứa số $1$ ở mọi vị trí $i$ mà tại đó mục $i$ vẫn đang hoạt động. Tuy nhiên, phép tính này hơi tinh tế hơn khi có sự hiện diện của các mục thứ cấp; bài tập 254 trình bày chi tiết.

Rất bổ ích khi phân tích một số trường hợp đặc biệt. Chẳng hạn, giả sử Thuật toán Z được yêu cầu tìm các cặp ghép hoàn hảo của đồ thị đầy đủ $K_N$. Bài

<!-- [Vol. 4B | Book Page 121 | PDF Page 141] -->
<a id="page-121"></a>

toán này có $N$ mục sơ cấp $\{1, \ldots, N\}$, và $\binom{N}{2}$ tùy chọn '$j\ k$' với $1 \le j < k \le N$. Chúng ta đã lưu ý trước đó, trong phần thảo luận đứng trước (87), rằng mọi danh sách mục ở mức $l$ đều có đúng $N - 1 - 2l$ tùy chọn, bất kể những lựa chọn được đưa ra trong bước Z3 là gì. Nếu chúng ta luôn chọn mục chưa được phủ nhỏ nhất, bước Z2 sẽ tính ra đúng $\binom{N-l}{l}$ chữ ký khác nhau ở mức $l$, cụ thể là những chữ ký trong đó các mục $\{1, \ldots, l\}$ đã được phủ và $l$ trong số các mục khác $\{l + 1, \ldots, N\}$ cũng vậy. Do đó tổng số lượng mục nhập trong bộ nhớ đệm là $\sum_{l=0}^N \binom{N-l}{l} = F_{N+1}$, một số Fibonacci(!). (Xem bài tập 1.2.8–16.) Hơn nữa, các vòng lặp chính trong các bước Z5 và Z6 được thực hiện $(N - 1 - 2l)\binom{N-l}{l}$ lần tại mức $l$, bởi vì các bước Z3 và Z4 được thực hiện $\binom{N-l}{l}$ lần.

Thực tế, khi $N$ chẵn, ZDD được xuất ra cho tất cả các cặp ghép hoàn hảo của $K_N$ hóa ra có đúng $\sum_{l=0}^N (N - 1 - 2l)\binom{N-l}{l} + 2$ nút, xấp xỉ bằng $\frac{N}{5} F_{N+1}$. Bài tập 255 chỉ ra rằng tổng thời gian chạy để tính ZDD này là $\Theta(N^2 F_N) = \Theta(N^2 \phi^N)$; và cùng ước lượng đó cũng đúng khi $N$ lẻ và ZDD chỉ có một nút '$\bot$'. Con số này nhỏ hơn nhiều so với thời gian mà Thuật toán X cần, vốn là $\Theta((N/e)^{N/2})$.

Cụ thể hơn, Thuật toán X tính $2{,}027{,}025$ cặp ghép hoàn hảo của $K_{16}$ trong khoảng $360$ megamem, sử dụng khoảng $6$ kilobyte bộ nhớ. Thuật toán Z chỉ cần khoảng $2$ megamem để đặc trưng hóa những cặp ghép đó bằng một ZDD có $10{,}228$ nút; nhưng nó sử dụng $2.5$ megabyte bộ nhớ. Đối với $K_{32}$ có $191{,}898{,}783{,}962{,}510{,}625$ cặp ghép hoàn hảo, và sự khác biệt thậm chí còn kịch tính hơn: Thuật toán X tốn khoảng $34$ ngàn petamem và $25$ kilobyte; Thuật toán Z tốn khoảng $16$ gigamem và $85$ megabyte, cho một ZDD có $48$ meganút.

Ví dụ này minh họa một số điểm quan trọng: (1) Thuật toán Z có thể làm giảm đáng kể thời gian chạy của Thuật toán X (hoặc Thuật toán C), đánh đổi không gian lấy thời gian. (2) Những cải tiến này cũng có thể đạt được đối với các bài toán không có lời giải, giống như các cặp ghép của $K_{2q+1}$. (3) Số lượng các nút trong ZDD được xuất ra có thể vượt xa số lượng các bản ghi nhớ trong bộ nhớ đệm của Thuật toán Z.

Hãy xem xét kỹ hơn các ZDD. Kết quả xuất ra cho $N = 8$, về mặt sơ đồ, là

![Schematic ZDD output for N = 8 perfect matchings of K_8 (123)](../../assets/vol4b/eq_7_2_2_1_123.png)

$$\tag{123}$$

trong đó, chẳng hạn, '$\text{\ovalbox{\scriptsize 00101101}}$' biểu diễn các nút cho chữ ký $00101101$.

<!-- [Vol. 4B | Book Page 122 | PDF Page 142] -->
<a id="page-122"></a>

Một chữ ký biểu diễn một bài toán con. Nếu bài toán con đó có ít nhất một lời giải, ZDD cho bài toán đầy đủ sẽ có một ZDD con xác định tất cả các lời giải của bài toán con. Và nếu chữ ký đó nằm ở vị trí bộ nhớ đệm $\text{S}[t]$, gốc của ZDD con tương ứng sẽ được lưu trữ trong $\text{Z}[t]$, ở cuối bước Z7.

ZDD con này có một cấu trúc rất đặc biệt, được minh họa trong (123). Giả sử chúng ta phân nhánh trên mục $i$ khi đang làm việc trên chữ ký $\sigma$; và giả sử các lời giải được tìm thấy cho các tùy chọn $o_1$, $o_2$, $\ldots$, $o_k$ trong danh sách của mục $i$. Khi đó sẽ có các ZDD con có gốc tại $\zeta_1$, $\zeta_2$, $\ldots$, $\zeta_k$, gắn với các bài toán con có chữ ký là $\sigma \setminus o_1$, $\sigma \setminus o_2$, $\ldots$, $\sigma \setminus o_k$. Hiệu ứng tổng hợp của các bước Z3–Z6 là xây dựng một ZDD con cho $\sigma$ mà về bản chất bắt đầu bằng $k$ lệnh có điều kiện:

$$o_k?\ \zeta_k\mathbin{:}\ \ldots\ o_2?\ \zeta_2\mathbin{:}\ o_1?\ \zeta_1\mathbin{:}\ \bot. \tag{124}$$

(ZDD được xây dựng từ dưới lên trên, vì vậy nó kiểm tra $o_k$ trước tiên.)

Chẳng hạn, '$\text{\ovalbox{\scriptsize 00101101}}$' trong (123) là gốc của ZDD con cho bài toán con cần phủ $\{3, 5, 6, 8\}$. Chúng ta phân nhánh trên mục $3$, mà danh sách của nó có ba tùy chọn '$3\ 5$', '$3\ 6$', '$3\ 8$'. Ba lệnh phân nhánh được xuất ra,

$$I_\theta = (\overline{3\ 5}?\ 0\mathbin{:}\gamma), \qquad I_\eta = (\overline{3\ 6}?\ \theta\mathbin{:}\beta), \qquad I_\zeta = (\overline{3\ 8}?\ \eta\mathbin{:}\alpha);$$

ở đây $\gamma$, $\beta$, $\alpha$ lần lượt là các ZDD con cho các chữ ký $00000101$, $00001001$, $00001100$. ZDD con cho $00101101$ bắt đầu tại $\zeta$.

Do đó (123) minh họa một ZDD có $1 \cdot 7 + 7 \cdot 5 + 15 \cdot 3 + 10 \cdot 1 + 2 = 99$ nút. Hãy lưu ý rằng các liên kết chấm chấm luôn đi tới hoặc là $\bot$ hoặc là một nút "vô hình" ("invisible"), tức là một trong $k - 1$ nút phụ thuộc trong một chuỗi các nhánh chẳng hạn như (124). Mỗi nút vô hình chỉ có một nút cha duy nhất. Nhưng có một nút hữu hình (visible node) cho mỗi chữ ký thành công, và một nút hữu hình có thể có nhiều nút cha.

Các bài tập 256–262 thảo luận một số ví dụ nơi Thuật toán Z mang lại những cải tiến ngoạn mục so với Thuật toán X (và so với Thuật toán C khi có liên quan đến màu sắc). Nhiều ví dụ bổ sung khác cũng có thể được đưa ra. Nhưng hầu hết các bài toán phủ chính xác mà chúng ta đã xem xét trong các ví dụ của mình lại *không* có sự dồi dào các bài toán con chung, vì vậy chúng thu hoạch được rất ít lợi ích từ bộ nhớ đệm ghi nhớ.

Chẳng hạn, hãy xét người bạn quen thuộc lâu năm của chúng ta, bài toán các cặp Langford. Thuật toán X cần $15\text{ G}\mu$ để chỉ ra rằng không có lời giải nào khi $n = 14$; Thuật toán Z làm giảm con số này đôi chút, xuống còn $11\text{ G}\mu$. Thuật toán X cần $1153\text{ G}\mu$ để liệt kê $326{,}721{,}800$ lời giải cho $n = 16$; Thuật toán Z tính ra con số đó trong $450\text{ G}\mu$; nhưng nó cần tới $20$ *gigabyte* bộ nhớ, và tạo ra một ZDD có $500$ triệu nút!

Tương tự, Thuật toán Z không phải là phương pháp được lựa chọn cho bài toán $n$ quân hậu, hay cho các bài toán xếp từ, mặc dù nó quả thực có mang lại những sự tăng tốc khiêm tốn thường xuyên hơn người ta có thể nghĩ. Bài tập 263 khảo sát một số ví dụ điển hình.

#### Tóm tắt

Chúng ta đã bắt đầu mục này bằng việc nhận xét rằng những tính chất đơn giản của danh sách liên kết có thể nâng cao hiệu quả của việc quay lui, đặc biệt là khi được áp dụng cho các bài toán phủ chính xác (XC). Sau đó chúng ta nhận thấy rằng một loạt rất rộng các tác vụ tổ hợp, vượt xa khỏi bài toán ghép cặp, hóa ra lại là những trường hợp đặc biệt của việc phủ chính xác.

Tuy nhiên, "bài học đúc kết" quan trọng nhất chính là sự thật rằng các *mã màu* dẫn tới một sự tổng quát hóa có ý nghĩa lớn lao của bài toán phủ chính xác cổ điển.

<!-- [Vol. 4B | Book Page 123 | PDF Page 143] -->
<a id="page-123"></a>

Quả thực, bài toán XCC tổng quát, "phủ chính xác có màu", có một số lượng ứng dụng thực sự phi thường. Các bài tập dưới đây trưng ra hàng tá bài toán giàu tính sư phạm có thể được mô tả hết sức tự nhiên theo các "tùy chọn", liên quan đến các "mục" có thể được hoặc không được tô màu theo những cách nhất định. Chúng ta đã thảo luận Thuật toán X (cho các bài toán XC) và Thuật toán C (cho các bài toán XCC); và tin tốt lành là hai thuật toán đó gần như giống hệt nhau.

Hơn nữa, chúng ta đã thấy cách mở rộng Thuật toán C theo một số hướng: Thuật toán M xử lý bài toán MCC tổng quát, cho phép các mục được phủ với những khoảng số bội khác nhau. Thuật toán $\text{C}^\$$ gắn một chi phí với mỗi tùy chọn, và tìm các lời giải XCC có tổng chi phí nhỏ nhất. Thuật toán Z tạo ra các lời giải XCC dưới dạng các ZDD, vốn có thể được thao tác và tối ưu hóa theo những cách khác.

#### Ghi chú lịch sử

Ý tưởng cơ sở của (2) được giới thiệu bởi H. Hitotumatu và K. Noshita [*Information Processing Letters* **8** (1979), 174–175], những người đã áp dụng nó cho bài toán $n$ quân hậu. Thuật toán 7.2.1.2X, được J. S. Rohl xuất bản vào năm 1983, có thể được xem như một phiên bản đơn giản hóa của các liên kết nhảy múa, cho những trường hợp mà các danh sách liên kết đơn là đủ. (Quả thực, như Rohl đã nhận xét, bài toán $n$ quân hậu là một trường hợp như vậy.) Sự mở rộng của nó cho các bài toán phủ chính xác nói chung, như trong Thuật toán X ở trên, là chủ đề trong bài viết tri ân của tác giả dành cho C. A. R. Hoare trong cuốn *Millennial Perspectives in Computer Science* (2000), 187–214, nơi vô số ví dụ đã được đưa ra. [Bài báo đó sau này đã được in lại cùng với các bổ sung và đính chính thành Chương 38 của cuốn *FGbook*.] Bản cài đặt ban đầu của ông, được gọi là DLX, sử dụng một cấu trúc dữ liệu phức tạp hơn so với (10), liên quan đến các nút có liên kết bốn chiều.

Knuth đã mở rộng Thuật toán X thành Thuật toán C vào tháng 11 năm 2000, trong khi đang suy nghĩ về các dãy de Bruijn hai chiều. Một trường hợp đặc biệt của Thuật toán M, trong đó tất cả các số bội đều cố định, tiếp bước theo sau vào tháng 8 năm 2004, khi ông đang suy nghĩ về việc xếp chặt các kích cỡ gạch khác nhau vào trong các chiếc hộp. Dạng hiện tại của Thuật toán M được phát triển vào tháng Giêng năm 2017, sau khi ông nghiên cứu một sự tổng quát hóa độc lập của Thuật toán X mà Wei-Hwa Huang đã viết vào năm 2007.

Các chương trình máy tính đầu tiên cho các bài toán phủ chính xác đã được phát triển độc lập bởi J. F. Pierce [*Management Science* **15** (1968), 191–209] và bởi R. S. Garfinkel và G. L. Nemhauser [*Operations Research* **17** (1969), 848–856]. Trong cả hai trường hợp, mỗi tùy chọn đã cho đều có một chi phí đi kèm, và mục tiêu là thu được các lời giải có chi phí nhỏ nhất thay vì các lời giải tùy ý. Cả hai thuật toán đều tương tự nhau, mặc dù chúng sử dụng những cách khác nhau để cắt tỉa các lựa chọn không tối ưu: Các mục được chọn để phân nhánh theo một thứ tự cố định, được tính trước, và các tùy chọn được biểu diễn dưới dạng các vectơ bit. Một tùy chọn không bao giờ bị loại bỏ khỏi danh sách mục của nó; nó sẽ bị bác bỏ lặp đi lặp lại nếu các bit của nó giao với các mục đã được chọn trước đó. (*Thận trọng:* Các tài liệu từ cộng đồng nghiên cứu vận tải học (operations research) theo truyền thống đảo ngược vai trò của các hàng và các cột trong những ma trận giống như (5). Đối với họ, các mục là các hàng và các tùy chọn là các cột, mặc dù các vectơ bit trông giống như các hàng.)

Khái niệm "nhảy múa cùng các ZDD" được giới thiệu bởi M. Nishino, N. Yasuda, S. Minato, và M. Nagata, tại *Hội nghị AAAI về Trí tuệ Nhân tạo* (*AAAI Conference on Artificial Intelligence*) **31** (2017), 868–874, nơi họ trình bày trường hợp đặc biệt của Thuật toán Z trong đó tất cả các mục đều là sơ cấp.
