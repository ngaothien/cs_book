<!-- [Vol. 1 | Book Page 87 | PDF Page 103] -->

### 1.2.9. Hàm sinh (Generating Functions)

Bất cứ khi nào chúng ta muốn thu thập thông tin về một dãy số $\langle a_n \rangle = a_0, a_1, a_2, \dots$, chúng ta có thể thiết lập một tổng vô hạn theo một "tham số" $z$,

$$G(z) = a_0 + a_1 z + a_2 z^2 + \cdots = \sum_{n \ge 0} a_n z^n. \tag{1}$$

Sau đó chúng ta có thể cố gắng thu thập thông tin về hàm $G$. Hàm số này là một đại lượng duy nhất đại diện cho toàn bộ dãy số; nếu dãy $\langle a_n \rangle$ được định nghĩa bằng quy nạp (tức là nếu $a_n$ được định nghĩa theo $a_0, a_1, \dots, a_{n-1}$) thì đây là một lợi thế quan trọng. Hơn nữa, chúng ta có thể khôi phục lại các giá trị riêng lẻ của $a_0, a_1, \dots$ từ hàm $G(z)$, với giả thiết rằng tổng vô hạn trong Phương trình $(1)$ tồn tại đối với một giá trị khác không nào đó của $z$, bằng cách sử dụng các kỹ thuật của phép tính vi phân.

Chúng ta gọi $G(z)$ là *hàm sinh* (*generating function*) cho dãy $a_0, a_1, a_2, \dots$. Việc sử dụng các hàm sinh mở ra cả một phạm vi kỹ thuật hoàn toàn mới, và nó làm tăng đáng kể năng lực giải quyết bài toán của chúng ta. Như đã đề cập trong mục trước, A. De Moivre đã giới thiệu các hàm sinh nhằm giải bài toán hệ thức truy hồi tuyến tính tổng quát. Lý thuyết của De Moivre đã được mở rộng sang các hệ thức truy hồi phức tạp hơn một chút bởi James Stirling, người đã chỉ ra cách áp dụng phép lấy đạo hàm và tích phân cũng như các phép toán số học [*Methodus Differentialis* (London: 1730), Mệnh đề 15]. Một vài năm sau đó, L. Euler bắt đầu sử dụng các hàm sinh theo nhiều cách mới, chẳng hạn như trong các bài báo của ông về phân hoạch [*Commentarii Acad. Sci. Pet.* **13** (1741), 64–93; *Novi Comment. Acad. Sci. Pet.* **3** (1750), 125–169)]. Pierre S. Laplace đã phát triển các kỹ thuật này xa hơn nữa trong tác phẩm kinh điển của ông là *Théorie Analytique des Probabilités* (Paris: 1812).

Câu hỏi về sự hội tụ của tổng vô hạn $(1)$ có một tầm quan trọng nhất định. Bất kỳ cuốn sách giáo khoa nào về lý thuyết chuỗi vô hạn cũng sẽ chứng minh rằng:

- a) Nếu chuỗi hội tụ tại một giá trị cụ thể của $z = z_0$, thì nó hội tụ tại mọi giá trị của $z$ với $|z| < |z_0|$.
- b) Chuỗi hội tụ tại một giá trị $z \ne 0$ nào đó khi và chỉ khi dãy $\langle \sqrt[n]{|a_n|} \rangle$ bị chặn. (Nếu điều kiện này không được thỏa mãn, chúng ta có thể thu được một chuỗi hội tụ cho dãy $\langle a_n / n! \rangle$ hoặc cho một dãy liên quan nào khác.)

Mặt khác, thường thì chúng ta không cần phải bận tâm lo lắng về sự hội tụ của chuỗi khi làm việc với các hàm sinh, bởi vì chúng ta chỉ đang khám phá các hướng tiếp cận khả dĩ để đi tới lời giải của một bài toán nào đó. Khi chúng ta khám phá ra lời giải bằng *bất kỳ* phương tiện nào, dù có thiếu chặt chẽ đến đâu, chúng ta vẫn có thể chứng minh tính đúng đắn của lời giải đó một cách độc lập. Ví dụ, trong mục trước chúng ta đã sử dụng một hàm sinh để suy ra Phương trình $(14)$; thế nhưng một khi một phương trình như vậy đã được tìm ra, việc chứng minh nó bằng quy nạp chỉ là một vấn đề đơn giản, và chúng ta thậm chí không cần phải nhắc đến chuyện đã dùng hàm sinh để khám phá ra nó. Hơn nữa người ta có thể chỉ ra rằng hầu hết (nếu không muốn nói là tất cả) các phép toán mà chúng ta thực hiện với các hàm sinh đều có thể được biện minh một cách chặt chẽ mà không cần xét đến sự hội tụ của chuỗi. Xem, chẳng hạn, E. T. Bell, *Trans. Amer. Math. Soc.* **25** (1923), 135–154; Ivan Niven, *AMM* **76** (1969),

<!-- [Vol. 1 | Book Page 88 | PDF Page 104] -->

871–889; Peter Henrici, *Applied and Computational Complex Analysis* **1** (Wiley, 1974), Chương 1.

Bây giờ chúng ta hãy nghiên cứu các kỹ thuật chính được sử dụng với các hàm sinh.

**A. Phép cộng (Addition).** Nếu $G(z)$ là hàm sinh cho $\langle a_n \rangle = a_0, a_1, \dots$ và $H(z)$ là hàm sinh cho $\langle b_n \rangle = b_0, b_1, \dots$, thì $\alpha G(z) + \beta H(z)$ là hàm sinh cho $\langle \alpha a_n + \beta b_n \rangle = \alpha a_0 + \beta b_0, \alpha a_1 + \beta b_1, \dots$:

$$\alpha \sum_{n \ge 0} a_n z^n + \beta \sum_{n \ge 0} b_n z^n = \sum_{n \ge 0} (\alpha a_n + \beta b_n)z^n. \tag{2}$$

**B. Phép dịch chuyển (Shifting).** Nếu $G(z)$ là hàm sinh cho $\langle a_n \rangle = a_0, a_1, \dots$ thì $z^m G(z)$ là hàm sinh cho $\langle a_{n-m} \rangle = 0, \dots, 0, a_0, a_1, \dots$:

$$z^m \sum_{n \ge 0} a_n z^n = \sum_{n \ge m} a_{n-m} z^n. \tag{3}$$

Tổng cuối cùng có thể được mở rộng ra cho mọi $n \ge 0$ nếu chúng ta coi $a_n = 0$ đối với mọi giá trị âm của $n$.

Tương tự, $\bigl(G(z) - a_0 - a_1 z - \cdots - a_{m-1} z^{m-1}\bigr)/z^m$ là hàm sinh cho $\langle a_{n+m} \rangle = a_m, a_{m+1}, \dots$:

$$z^{-m} \sum_{n \ge m} a_n z^n = \sum_{n \ge 0} a_{n+m} z^n. \tag{4}$$

Chúng ta đã kết hợp hai phép toán A và B để giải bài toán Fibonacci trong mục trước: $G(z)$ là hàm sinh cho $\langle F_n \rangle$, $z G(z)$ cho $\langle F_{n-1} \rangle$, $z^2 G(z)$ cho $\langle F_{n-2} \rangle$, và $(1 - z - z^2)G(z)$ cho $\langle F_n - F_{n-1} - F_{n-2} \rangle$. Khi đó, vì $F_n - F_{n-1} - F_{n-2}$ bằng không khi $n \ge 2$, chúng ta tìm thấy rằng $(1 - z - z^2)G(z)$ là một đa thức. Tương tự, với một dãy *truy hồi tuyến tính* (*linearly recurrent*) bất kỳ cho trước, tức là một dãy mà trong đó $a_n = c_1 a_{n-1} + \cdots + c_m a_{n-m}$, hàm sinh của nó sẽ là một đa thức chia cho $(1 - c_1 z - \cdots - c_m z^m)$.

Chúng ta hãy xét ví dụ đơn giản nhất trong tất cả các ví dụ: Nếu $G(z)$ là hàm sinh cho dãy *hằng* $1, 1, 1, \dots$, thì $z G(z)$ sinh ra $0, 1, 1, \dots$, do đó $(1 - z)G(z) = 1$. Điều này mang lại cho chúng ta công thức đơn giản nhưng vô cùng quan trọng:

$$\frac{1}{1 - z} = 1 + z + z^2 + \cdots. \tag{5}$$

**C. Phép nhân (Multiplication).** Nếu $G(z)$ là hàm sinh cho $a_0, a_1, \dots$ và $H(z)$ là hàm sinh cho $b_0, b_1, \dots$, thì

$$\begin{aligned}
G(z)H(z) &= (a_0 + a_1 z + a_2 z^2 + \cdots)(b_0 + b_1 z + b_2 z^2 + \cdots) \\
&= (a_0 b_0) + (a_0 b_1 + a_1 b_0)z + (a_0 b_2 + a_1 b_1 + a_2 b_0)z^2 + \cdots;
\end{aligned}$$

như vậy $G(z)H(z)$ là hàm sinh cho dãy $c_0, c_1, \dots$, trong đó

$$c_n = \sum_{k=0}^n a_k b_{n-k}. \tag{6}$$

<!-- [Vol. 1 | Book Page 89 | PDF Page 105] -->

Phương trình $(3)$ là một trường hợp rất đặc biệt của công thức này. Một trường hợp đặc biệt quan trọng khác xảy ra khi mỗi $b_n$ đều bằng đơn vị ($1$):

$$\frac{1}{1 - z} G(z) = a_0 + (a_0 + a_1)z + (a_0 + a_1 + a_2)z^2 + \cdots. \tag{7}$$

Ở đây chúng ta có hàm sinh cho các tổng riêng của dãy ban đầu.

Quy tắc cho tích của *ba* hàm số được suy ra từ $(6)$; $F(z)G(z)H(z)$ sinh ra $d_0, d_1, d_2, \dots$, trong đó

$$d_n = \sum_{\substack{i, j, k \ge 0 \\ i+j+k=n}} a_i b_j c_k. \tag{8}$$

Quy tắc tổng quát cho tích của *một số lượng bất kỳ* các hàm số (bất cứ khi nào điều này có nghĩa) là

$$\prod_{j \ge 0} \sum_{k \ge 0} a_{jk} z^k = \sum_{n \ge 0} z^n \sum_{\substack{k_0, k_1, \dots \ge 0 \\ k_0 + k_1 + \cdots = n}} a_{0 k_0} a_{1 k_1} \dots. \tag{9}$$

Khi hệ thức truy hồi cho một dãy nào đó có liên quan đến các hệ số nhị thức, chúng ta thường muốn thu được một hàm sinh cho một dãy $c_0, c_1, \dots$ được định nghĩa bởi

$$c_n = \sum_k \binom{n}{k} a_k b_{n-k}. \tag{10}$$

Trong trường hợp này, thông thường tốt hơn hết là sử dụng các hàm sinh cho các dãy $\langle a_n / n! \rangle$, $\langle b_n / n! \rangle$, $\langle c_n / n! \rangle$, bởi vì chúng ta có

$$\biggl( \frac{a_0}{0!} + \frac{a_1}{1!} z + \frac{a_2}{2!} z^2 + \cdots \biggr) \biggl( \frac{b_0}{0!} + \frac{b_1}{1!} z + \frac{b_2}{2!} z^2 + \cdots \biggr) = \biggl( \frac{c_0}{0!} + \frac{c_1}{1!} z + \frac{c_2}{2!} z^2 + \cdots \biggr), \tag{11}$$

trong đó $c_n$ được cho bởi Phương trình $(10)$.

**D. Đổi biến $z$ (Change of $z$).** Rõ ràng $G(cz)$ là hàm sinh cho dãy $a_0, ca_1, c^2 a_2, \dots$. Như một trường hợp riêng, hàm sinh cho $1, c, c^2, c^3, \dots$ là $1/(1 - cz)$.

Có một mẹo quen thuộc để trích xuất các số hạng xen kẽ (chẵn/lẻ) của một chuỗi:

$$\begin{aligned}
\frac{1}{2}\bigl(G(z) + G(-z)\bigr) &= a_0 \phantom{{} + a_1 z} + a_2 z^2 \phantom{{} + a_3 z^3} + a_4 z^4 \phantom{{} + a_5 z^5} + \cdots, \\
\frac{1}{2}\bigl(G(z) - G(-z)\bigr) &= \phantom{a_0 + {}} a_1 z \phantom{{} + a_2 z^2} + a_3 z^3 \phantom{{} + a_4 z^4} + a_5 z^5 + \cdots.
\end{aligned} \tag{12}$$

Sử dụng các căn phức của đơn vị, chúng ta có thể mở rộng ý tưởng này và trích xuất cứ mỗi số hạng thứ $m$: Đặt $\omega = e^{2\pi i/m} = \cos(2\pi/m) + i\sin(2\pi/m)$; chúng ta có

$$\sum_{n \bmod m = r} a_n z^n = \frac{1}{m} \sum_{0 \le k < m} \omega^{-kr} G(\omega^k z), \quad 0 \le r < m. \tag{13}$$

(Xem bài tập 14.) Ví dụ, nếu $m = 3$ và $r = 1$, chúng ta có $\omega = -\frac{1}{2} + \frac{\sqrt{3}}{2}i$, một căn bậc ba phức của đơn vị; từ đó suy ra rằng

$$a_1 z + a_4 z^4 + a_7 z^7 + \cdots = \frac{1}{3}\bigl(G(z) + \omega^{-1}G(\omega z) + \omega^{-2}G(\omega^2 z)\bigr).$$

<!-- [Vol. 1 | Book Page 90 | PDF Page 106] -->

**E. Phép lấy đạo hàm và tích phân (Differentiation and integration).** Các kỹ thuật của giải tích cung cấp cho chúng ta những phép toán xa hơn nữa. Nếu $G(z)$ được cho bởi Phương trình $(1)$, thì đạo hàm của nó là

$$G'(z) = a_1 + 2a_2 z + 3a_3 z^2 + \cdots = \sum_{k \ge 0} (k + 1)a_{k+1} z^k. \tag{14}$$

Hàm sinh cho dãy $\langle n a_n \rangle$ là $z G'(z)$. Do đó chúng ta có thể kết hợp số hạng thứ $n$ của một dãy với các đa thức theo $n$ bằng cách biến đổi hàm sinh.

Đảo ngược quá trình trên, phép lấy tích phân mang lại một phép toán hữu ích khác:

$$\int_0^z G(t) \, dt = a_0 z + \frac{1}{2} a_1 z^2 + \frac{1}{3} a_2 z^3 + \cdots = \sum_{k \ge 1} \frac{1}{k} a_{k-1} z^k. \tag{15}$$

Như những trường hợp đặc biệt, chúng ta có đạo hàm và tích phân của $(5)$:

$$\begin{aligned}
\frac{1}{(1 - z)^2} &= 1 + 2z + 3z^2 + \cdots = \sum_{k \ge 0} (k + 1)z^k. \tag{16} \\[4pt]
\ln \frac{1}{1 - z} &= z + \frac{1}{2} z^2 + \frac{1}{3} z^3 + \cdots = \sum_{k \ge 1} \frac{1}{k} z^k. \tag{17}
\end{aligned}$$

Chúng ta có thể kết hợp công thức thứ hai với Phương trình $(7)$ để thu được hàm sinh cho các số điều hòa:

$$\frac{1}{1 - z} \ln \frac{1}{1 - z} = z + \frac{3}{2} z^2 + \frac{11}{6} z^3 + \cdots = \sum_{k \ge 0} H_k z^k. \tag{18}$$

**F. Các hàm sinh đã biết (Known generating functions).** Bất cứ khi nào có thể xác định được khai triển chuỗi lũy thừa của một hàm số, chúng ta đã ngầm tìm ra hàm sinh cho một dãy số cụ thể. Những hàm đặc biệt này có thể khá hữu ích khi kết hợp với các phép toán được mô tả ở trên. Các khai triển chuỗi lũy thừa quan trọng nhất được đưa ra trong danh sách dưới đây.

i) *Định lý nhị thức (Binomial theorem).*

$$(1 + z)^r = 1 + rz + \frac{r(r - 1)}{2} z^2 + \cdots = \sum_{k \ge 0} \binom{r}{k} z^k. \tag{19}$$

Khi $r$ là một số nguyên âm, chúng ta thu được một trường hợp đặc biệt vốn đã được phản ánh trong các Phương trình $(5)$ và $(16)$:

$$\frac{1}{(1 - z)^{n+1}} = \sum_{k \ge 0} \binom{-n - 1}{k} (-z)^k = \sum_{k \ge 0} \binom{n + k}{n} z^k. \tag{20}$$

Ngoài ra còn có một tổng quát hóa đã được chứng minh trong bài tập 1.2.6–25:

$$x^r = 1 + rz + \frac{r(r - 2t - 1)}{2} z^2 + \cdots = \sum_{k \ge 0} \binom{r - kt}{k} \frac{r}{r - kt} z^k, \tag{21}$$

nếu $x$ là hàm liên tục theo $z$ giải phương trình $x^{t+1} = x^t + z$, trong đó $x = 1$ khi $z = 0$.

<!-- [Vol. 1 | Book Page 91 | PDF Page 107] -->

ii) *Chuỗi hàm mũ (Exponential series).*

$$\exp z = e^z = 1 + z + \frac{1}{2!} z^2 + \cdots = \sum_{k \ge 0} \frac{1}{k!} z^k. \tag{22}$$

Một cách tổng quát, chúng ta có công thức sau đây liên quan đến các số Stirling:

$$(e^z - 1)^n = z^n + \frac{1}{n + 1} \left\{ \begin{matrix} n + 1 \\ n \end{matrix} \right\} z^{n+1} + \cdots = n! \sum_k \left\{ \begin{matrix} k \\ n \end{matrix} \right\} z^k / k!. \tag{23}$$

iii) *Chuỗi logarit (Logarithm series)* (xem $(17)$ và $(18)$).

$$\ln(1 + z) = z - \frac{1}{2} z^2 + \frac{1}{3} z^3 - \cdots = \sum_{k \ge 1} \frac{(-1)^{k+1}}{k} z^k, \tag{24}$$

$$\frac{1}{(1 - z)^{m+1}} \ln\biggl(\frac{1}{1 - z}\biggr) = \sum_{k \ge 1} (H_{m+k} - H_m) \binom{m + k}{k} z^k. \tag{25}$$

Các số Stirling, giống như trong $(23)$, mang lại cho chúng ta một phương trình tổng quát hơn:

$$\biggl( \ln \frac{1}{1 - z} \biggr)^n = z^n + \frac{1}{n + 1} \left[ \begin{matrix} n + 1 \\ n \end{matrix} \right] z^{n+1} + \cdots = n! \sum_k \left[ \begin{matrix} k \\ n \end{matrix} \right] z^k / k!. \tag{26}$$

Các tổng quát hóa xa hơn nữa, bao gồm nhiều tổng của các số điều hòa, xuất hiện trong các bài báo của D. A. Zave, *Inf. Proc. Letters* **5** (1976), 75–77; J. Spieß, *Math. Comp.* **55** (1990), 839–863.

iv) *Các công thức hỗn hợp khác (Miscellaneous).*

$$\begin{aligned}
z(z + 1)\dots(z + n - 1) &= \sum_k \left[ \begin{matrix} n \\ k \end{matrix} \right] z^k, \tag{27} \\[4pt]
\frac{z^n}{(1 - z)(1 - 2z)\dots(1 - nz)} &= \sum_k \left\{ \begin{matrix} k \\ n \end{matrix} \right\} z^k, \tag{28} \\[4pt]
\frac{z}{e^z - 1} = 1 - \frac{1}{2} z + \frac{1}{12} z^2 + \cdots &= \sum_{k \ge 0} \frac{B_k z^k}{k!}. \tag{29}
\end{aligned}$$

Các hệ số $B_k$ xuất hiện trong công thức cuối cùng là *các số Bernoulli* (*Bernoulli numbers*); chúng sẽ được khảo sát kỹ hơn trong Mục 1.2.11.2. Một bảng các số Bernoulli có trong Phụ lục A.

Đồng nhất thức tiếp theo, tương tự như $(21)$, sẽ được chứng minh trong bài tập 2.3.4.4–29:

$$x^r = 1 + rz + \frac{r(r + 2t)}{2} z^2 + \cdots = \sum_{k \ge 0} \frac{r(r + kt)^{k-1}}{k!} z^k, \tag{30}$$

nếu $x$ là hàm liên tục theo $z$ giải phương trình $x = e^{z x^t}$, trong đó $x = 1$ khi $z = 0$. Những tổng quát hóa quan trọng của $(21)$ và $(30)$ được thảo luận trong bài tập 4.7–22.

<!-- [Vol. 1 | Book Page 92 | PDF Page 108] -->

**G. Trích xuất một hệ số (Extracting a coefficient).** Việc sử dụng ký hiệu

$$[z^n]\, G(z) \tag{31}$$

để chỉ hệ số của $z^n$ trong $G(z)$ thường rất thuận tiện. Ví dụ, nếu $G(z)$ là hàm sinh trong $(1)$ thì chúng ta có $[z^n]\, G(z) = a_n$ và $[z^n]\, G(z)/(1 - z) = \sum_{k=0}^n a_k$. Một trong những kết quả cơ bản nhất trong lý thuyết hàm biến phức là một công thức của A. L. Cauchy [*Exercices de Math.* **1** (1826), 95–113 = *Œuvres* (2) **6**, 124–145, Phương trình (11)], nhờ đó chúng ta có thể trích xuất bất kỳ hệ số mong muốn nào với sự trợ giúp của một tích phân đường đóng:

$$[z^n]\, G(z) = \frac{1}{2\pi i} \oint_{|z|=r} \frac{G(z) \, dz}{z^{n+1}}, \tag{32}$$

nếu $G(z)$ hội tụ tại $z = z_0$ và $0 < r < |z_0|$. Ý tưởng cơ bản là $\oint_{|z|=r} z^m \, dz$ bằng không với mọi số nguyên $m$ ngoại trừ $m = -1$, khi đó tích phân bằng

$$\int_{-\pi}^\pi (re^{i\theta})^{-1} \, d(re^{i\theta}) = i \int_{-\pi}^\pi d\theta = 2\pi i.$$

Phương trình $(32)$ có tầm quan trọng chủ yếu khi chúng ta muốn nghiên cứu giá trị xấp xỉ của một hệ số.

Chúng ta kết thúc mục này bằng cách quay trở lại một bài toán mới chỉ được giải quyết một phần trong Mục 1.2.3. Chúng ta đã thấy trong Phương trình 1.2.3–$(13)$ và bài tập 1.2.3–29 rằng

$$\begin{aligned}
\sum_{1 \le i \le j \le n} x_i x_j &= \frac{1}{2} \Biggl( \sum_{k=1}^n x_k \Biggr)^2 + \frac{1}{2} \Biggl( \sum_{k=1}^n x_k^2 \Biggr); \\[4pt]
\sum_{1 \le i \le j \le k \le n} x_i x_j x_k &= \frac{1}{6} \Biggl( \sum_{k=1}^n x_k \Biggr)^3 + \frac{1}{2} \Biggl( \sum_{k=1}^n x_k \Biggr) \Biggl( \sum_{k=1}^n x_k^2 \Biggr) + \frac{1}{3} \Biggl( \sum_{k=1}^n x_k^3 \Biggr).
\end{aligned}$$

Một cách tổng quát, giả sử rằng chúng ta có $n$ số $x_1, x_2, \dots, x_n$ và chúng ta muốn tính tổng

$$h_m = \sum_{1 \le j_1 \le \cdots \le j_m \le n} x_{j_1} \dots x_{j_m}. \tag{33}$$

Nếu có thể, tổng này nên được biểu diễn theo $S_1, S_2, \dots, S_m$, trong đó

$$S_j = \sum_{k=1}^n x_k^j, \tag{34}$$

là tổng của các lũy thừa bậc $j$. Sử dụng ký hiệu gọn gàng hơn này, các công thức ở trên trở thành $h_2 = \frac{1}{2} S_1^2 + \frac{1}{2} S_2$; $h_3 = \frac{1}{6} S_1^3 + \frac{1}{2} S_1 S_2 + \frac{1}{3} S_3$.

Chúng ta có thể tấn công bài toán này bằng cách thiết lập hàm sinh

$$G(z) = 1 + h_1 z + h_2 z^2 + \cdots = \sum_{k \ge 0} h_k z^k. \tag{35}$$

<!-- [Vol. 1 | Book Page 93 | PDF Page 109] -->

Theo các quy tắc nhân chuỗi của chúng ta, chúng ta tìm thấy rằng

$$\begin{aligned}
G(z) &= (1 + x_1 z + x_1^2 z^2 + \cdots)(1 + x_2 z + x_2^2 z^2 + \cdots)\dots(1 + x_n z + x_n^2 z^2 + \cdots) \\
&= \frac{1}{(1 - x_1 z)(1 - x_2 z)\dots(1 - x_n z)}.
\end{aligned} \tag{36}$$

Vì vậy $G(z)$ là nghịch đảo của một đa thức. Việc lấy logarit của một tích thường rất hữu ích, và chúng ta tìm thấy từ $(17)$ rằng

$$\begin{aligned}
\ln G(z) &= \ln \frac{1}{1 - x_1 z} + \cdots + \ln \frac{1}{1 - x_n z} \\
&= \Biggl( \sum_{k \ge 1} \frac{x_1^k z^k}{k} \Biggr) + \cdots + \Biggl( \sum_{k \ge 1} \frac{x_n^k z^k}{k} \Biggr) = \sum_{k \ge 1} \frac{S_k z^k}{k}.
\end{aligned} \tag{37}$$

Bây giờ $\ln G(z)$ đã được biểu diễn theo các đại lượng $S$; vì vậy tất cả những gì chúng ta phải làm để thu được đáp số cho bài toán của mình là tính lại khai triển chuỗi lũy thừa của $G(z)$, với sự trợ giúp của $(22)$ và $(9)$:

$$\begin{aligned}
G(z) = e^{\ln G(z)} = \exp\Biggl( \sum_{k \ge 1} \frac{S_k z^k}{k} \Biggr) &= \prod_{k \ge 1} e^{S_k z^k / k} \\
&= \biggl( 1 + S_1 z + \frac{S_1^2 z^2}{2!} + \cdots \biggr) \biggl( 1 + \frac{S_2 z^2}{2} + \frac{S_2^2 z^4}{2^2 \cdot 2!} + \cdots \biggr) \dots \\
&= \sum_{m \ge 0} \Biggl( \sum_{\substack{k_1, k_2, \dots, k_m \ge 0 \\ k_1 + 2k_2 + \cdots + m k_m = m}} \frac{S_1^{k_1}}{1^{k_1} k_1!} \frac{S_2^{k_2}}{2^{k_2} k_2!} \dots \frac{S_m^{k_m}}{m^{k_m} k_m!} \Biggr) z^m.
\end{aligned} \tag{38}$$

Đại lượng nằm trong ngoặc đơn chính là $h_m$. Tổng trông có vẻ đồ sộ này thực ra không hề phức tạp khi được xem xét kỹ lưỡng. Số lượng các số hạng đối với một giá trị cụ thể của $m$ là $p(m)$, tức số các phân hoạch của $m$ (Mục 1.2.1). Ví dụ, một phân hoạch của $12$ là

$$12 = 5 + 2 + 2 + 2 + 1;$$

điều này tương ứng với một nghiệm của phương trình $k_1 + 2k_2 + \cdots + 12k_{12} = 12$, trong đó $k_j$ là số lượng các số $j$ trong phân hoạch. Trong ví dụ của chúng ta, $k_1 = 1$, $k_2 = 3$, $k_5 = 1$, và các giá trị $k$ khác đều bằng không; vì vậy chúng ta thu được số hạng

$$\frac{S_1}{1^1 1!} \frac{S_2^3}{2^3 3!} \frac{S_5}{5^1 1!} = \frac{1}{240} S_1 S_2^3 S_5$$

như một phần của biểu thức cho $h_{12}$. Bằng cách lấy đạo hàm của $(37)$, không khó để suy ra hệ thức truy hồi

$$h_n = \frac{1}{n}(S_1 h_{n-1} + S_2 h_{n-2} + \cdots + S_n h_0), \quad n \ge 1. \tag{39}$$

Một lời giới thiệu thú vị về các ứng dụng của hàm sinh đã được đưa ra bởi G. Pólya, "On picture writing," *AMM* **63** (1956), 689–697; cách tiếp cận của ông được tiếp nối trong *CMath*, Chương 7. Xem thêm cuốn sách *generatingfunctionology* của H. S. Wilf, ấn bản thứ hai (Academic Press, 1994).

<!-- [Vol. 1 | Book Page 94 | PDF Page 110] -->

> *Hàm sinh là một sợi dây phơi quần áo mà trên đó chúng ta treo một dãy số lên để trưng bày.*
> — H. S. WILF (1989)

---

### BÀI TẬP

**1.** $[M12]$ Hàm sinh cho dãy $2, 5, 13, 35, \dots = \langle 2^n + 3^n \rangle$ là gì?

**► 2.** $[M13]$ Chứng minh Phương trình $(11)$.

**3.** $[HM21]$ Lấy đạo hàm của hàm sinh $(18)$ cho $\langle H_n \rangle$, và so sánh kết quả này với hàm sinh cho $\langle \sum_{k=0}^n H_k \rangle$. Bạn có thể suy ra hệ thức nào?

**4.** $[M01]$ Giải thích tại sao Phương trình $(19)$ là một trường hợp đặc biệt của Phương trình $(21)$.

**5.** $[M20]$ Chứng minh Phương trình $(23)$ bằng quy nạp theo $n$.

**► 6.** $[HM15]$ Tìm hàm sinh cho

$$\Biggl\langle \sum_{0 < k < n} \frac{1}{k(n - k)} \Biggr\rangle;$$

hãy lấy đạo hàm của nó và biểu diễn các hệ số theo các số điều hòa.

**7.** $[M15]$ Kiểm chứng tất cả các bước dẫn đến Phương trình $(38)$.

**8.** $[M23]$ Tìm hàm sinh cho $p(n)$, số các phân hoạch của $n$.

**9.** $[M11]$ Theo ký hiệu của các Phương trình $(34)$ và $(35)$, biểu thức của $h_4$ theo $S_1$, $S_2$, $S_3$, và $S_4$ là gì?

**► 10.** $[M25]$ Một *hàm đối xứng sơ cấp* (*elementary symmetric function*) được định nghĩa bởi công thức

$$a_m = \sum_{1 \le j_1 < \cdots < j_m \le n} x_{j_1} \dots x_{j_m}.$$

(Biểu thức này giống như $h_m$ của Phương trình $(33)$, ngoại trừ việc các chỉ số dưới bằng nhau không được phép xuất hiện.) Hãy tìm hàm sinh cho $a_m$, và biểu diễn $a_m$ theo các đại lượng $S_j$ trong Phương trình $(34)$. Viết tường minh các công thức cho $a_1$, $a_2$, $a_3$, và $a_4$.

**► 11.** $[M25]$ Phương trình $(39)$ cũng có thể được sử dụng để biểu diễn các đại lượng $S$ theo các đại lượng $h$: Chúng ta tìm thấy $S_1 = h_1$, $S_2 = 2h_2 - h_1^2$, $S_3 = 3h_3 - 3h_1 h_2 + h_1^3$, v.v. Hệ số của $h_1^{k_1} h_2^{k_2} \dots h_m^{k_m}$ trong biểu diễn này của $S_m$ là gì, khi $k_1 + 2k_2 + \cdots + m k_m = m$?

**► 12.** $[M20]$ Giả sử chúng ta có một dãy hai chỉ số $a_{mn}$ với $m, n = 0, 1, \dots$; hãy chỉ ra cách biểu diễn dãy kép này bằng một hàm sinh *duy nhất* của hai biến, và xác định hàm sinh cho dãy $a_{mn} = \binom{n}{m}$.

**13.** $[HM22]$ *Biến đổi Laplace* (*Laplace transform*) của một hàm $f(x)$ là hàm số

$$\mathbf{L}f(s) = \int_0^\infty e^{-st} f(t) \, dt.$$

Cho biết $a_0, a_1, a_2, \dots$ là một dãy vô hạn có hàm sinh hội tụ, đặt $f(x)$ là hàm bậc thang $\sum_k a_k [0 \le k \le x]$. Hãy biểu diễn biến đổi Laplace của $f(x)$ theo hàm sinh $G$ của dãy này.

**14.** $[HM21]$ Chứng minh Phương trình $(13)$.

<!-- [Vol. 1 | Book Page 95 | PDF Page 111] -->

**15.** $[M28]$ Bằng cách xét $H(w) = \sum_{n \ge 0} G_n(z) w^n$, hãy tìm một dạng đóng cho hàm sinh

$$G_n(z) = \sum_{k=0}^n \binom{n - k}{k} z^k = \sum_{k=0}^n \binom{2k - n - 1}{k} (-z)^k.$$

**16.** $[M22]$ Đưa ra một công thức đơn giản cho hàm sinh $G_{nr}(z) = \sum_k a_{nkr} z^k$, trong đó $a_{nkr}$ là số cách chọn $k$ trong số $n$ đối tượng, thỏa mãn điều kiện mỗi đối tượng được chọn nhiều nhất là $r$ lần. (Nếu $r = 1$, chúng ta có $\binom{n}{k}$ cách, và nếu $r \ge k$, chúng ta có số các tổ hợp lặp như trong bài tập 1.2.6–60.)

**17.** $[M25]$ Các hệ số của $1/(1 - z)^w$ là gì nếu hàm số này được khai triển thành một chuỗi lũy thừa *kép* theo cả hai biến $z$ và $w$?

**► 18.** $[M25]$ Cho các số nguyên dương $n$ và $r$, hãy tìm một công thức đơn giản cho giá trị của các tổng sau đây: (a) $\sum_{1 \le k_1 < k_2 < \cdots < k_r \le n} k_1 k_2 \dots k_r$; (b) $\sum_{1 \le k_1 \le k_2 \le \cdots \le k_r \le n} k_1 k_2 \dots k_r$. (Ví dụ, khi $n = 3$ và $r = 2$, các tổng tương ứng là $1 \cdot 2 + 1 \cdot 3 + 2 \cdot 3$ và $1 \cdot 1 + 1 \cdot 2 + 1 \cdot 3 + 2 \cdot 2 + 2 \cdot 3 + 3 \cdot 3$.)

**19.** $[HM32]$ (C. F. Gauss, 1812.) Tổng của các chuỗi vô hạn sau đây đã được biết đến rộng rãi:

$$\begin{gathered}
1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots = \ln 2; \qquad 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots = \frac{\pi}{4}; \\
1 - \frac{1}{4} + \frac{1}{7} - \frac{1}{10} + \cdots = \frac{\pi\sqrt{3}}{9} + \frac{1}{3}\ln 2.
\end{gathered}$$

Sử dụng định nghĩa

$$H_x = \sum_{n \ge 1} \biggl( \frac{1}{n} - \frac{1}{n + x} \biggr)$$

được tìm thấy trong lời giải của bài tập 1.2.7–24, các chuỗi này có thể được viết lại lần lượt thành

$$1 - \frac{1}{2} H_{1/2}; \qquad \frac{2}{3} - \frac{1}{4} H_{1/4} + \frac{1}{4} H_{3/4}; \qquad \frac{3}{4} - \frac{1}{6} H_{1/6} + \frac{1}{6} H_{2/3}.$$

Hãy chứng minh rằng, một cách tổng quát, $H_{p/q}$ có giá trị bằng

$$\frac{q}{p} - \frac{\pi}{2} \cot \frac{p}{q}\pi - \ln 2q + 2 \sum_{0 < k < q/2} \cos \frac{2pk}{q}\pi \cdot \ln \sin \frac{k}{q}\pi,$$

khi $p$ và $q$ là các số nguyên thỏa mãn $0 < p < q$. [*Gợi ý:* Theo định lý giới hạn Abel, tổng trên bằng

$$\lim_{x \to 1-} \sum_{n \ge 1} \biggl( \frac{1}{n} - \frac{1}{n + p/q} \biggr) x^{p+nq}.$$

Hãy sử dụng Phương trình $(13)$ để biểu diễn chuỗi lũy thừa này sao cho có thể tính được giới hạn.]

**20.** $[M21]$ Với các hệ số $c_{mk}$ nào thì $\sum_{n \ge 0} n^m z^n = \sum_{k=0}^m c_{mk} z^k / (1 - z)^{k+1}$?

**21.** $[HM30]$ Thiết lập hàm sinh cho dãy $\langle n! \rangle$ và nghiên cứu các tính chất của hàm số này.

**22.** $[M21]$ Tìm một hàm sinh $G(z)$ sao cho

$$[z^n]\, G(z) = \sum_{k_0 + 2k_1 + 4k_2 + 8k_3 + \cdots = n} \binom{r}{k_0} \binom{r}{k_1} \binom{r}{k_2} \binom{r}{k_3} \dots.$$

<!-- [Vol. 1 | Book Page 96 | PDF Page 112] -->

**23.** $[M33]$ (L. Carlitz.) (a) Chứng minh rằng với mọi số nguyên $m \ge 1$, tồn tại các đa thức $f_m(z_1, \dots, z_m)$ và $g_m(z_1, \dots, z_m)$ sao cho công thức

$$\begin{aligned}
\sum_{k_1, \dots, k_m \ge 0} \binom{r}{n - k_1} \binom{k_1}{n - k_2} \dots \binom{k_{m-1}}{n - k_m} z_1^{k_1} \dots z_m^{k_m} \\
= f_m(z_1, \dots, z_m)^{n-r} g_m(z_1, \dots, z_m)^r
\end{aligned}$$

là một đồng nhất thức với mọi số nguyên $n \ge r \ge 0$.

(b) Tổng quát hóa bài tập 15, hãy tìm một dạng đóng cho tổng

$$S_n(z_1, \dots, z_m) = \sum_{k_1, \dots, k_m \ge 0} \binom{k_1}{n - k_2} \binom{k_2}{n - k_3} \dots \binom{k_m}{n - k_1} z_1^{k_1} \dots z_m^{k_m}$$

theo các hàm $f_m$ và $g_m$ trong phần (a).

(c) Tìm một biểu thức đơn giản cho $S_n(z_1, \dots, z_m)$ khi $z_1 = \cdots = z_m = z$.

**24.** $[M22]$ Chứng minh rằng, nếu $G(z)$ là một hàm sinh bất kỳ, chúng ta có

$$\sum_k \binom{m}{k} [z^{n-k}]\, G(z)^k = [z^n]\, \bigl(1 + zG(z)\bigr)^m.$$

Hãy tính giá trị cả hai vế của đồng nhất thức này khi $G(z)$ là (a) $1/(1 - z)$; (b) $(e^z - 1)/z$.

**► 25.** $[M23]$ Tính tổng $\sum_k \binom{n}{k} \binom{2n-2k}{n-k} (-2)^k$ bằng cách rút gọn công thức tương đương $\sum_k [w^k]\,(1 - 2w)^n [z^{n-k}]\,(1 + z)^{2n-2k}$.

**26.** $[M40]$ Khám phá một sự tổng quát hóa của ký hiệu $(31)$, theo đó chúng ta có thể viết, chẳng hạn, $[z^2 - 2z^5]\, G(z) = a_2 - 2a_5$ khi $G(z)$ được cho bởi $(1)$.
