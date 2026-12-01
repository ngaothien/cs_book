<!-- [Vol. 2 | Book Page 61 | PDF Page 73] -->

> *Sự điềm tĩnh của một người tung đồng xu trung bình*
> *phụ thuộc vào một quy luật ... vốn đảm bảo rằng*
> *anh ta sẽ không làm bản thân buồn phiền vì thua quá nhiều*
> *cũng chẳng làm đối thủ phật ý vì thắng quá thường xuyên.*
> — TOM STOPPARD, *Rosencrantz & Guildenstern are Dead* (1966)

### 3.3.2. Các kiểm định thực nghiệm (Empirical Tests)

Trong mục này chúng ta sẽ thảo luận mười một loại kiểm định cụ thể theo truyền thống đã được áp dụng cho các dãy số nhằm khảo sát tính ngẫu nhiên của chúng. Phần thảo luận của mỗi phép kiểm định gồm hai phần: (a) một mô tả kiểu “lắp vào dùng ngay” (“plug-in”) về cách thức thực hiện phép kiểm định; và (b) một nghiên cứu về cơ sở lý thuyết cho phép kiểm định đó. (Những độc giả thiếu nền tảng toán học có thể bỏ qua các phần thảo luận lý thuyết. Ngược lại, những độc giả có thiên hướng toán học có thể thấy lý thuyết đi kèm khá thú vị, ngay cả khi họ không bao giờ có ý định kiểm định các bộ sinh số ngẫu nhiên, bởi vì ở đây có liên quan đến một số câu hỏi tổ hợp giàu tính gợi mở. Thật vậy, mục này giới thiệu một số chủ đề sẽ rất quan trọng đối với chúng ta về sau trong những ngữ cảnh hoàn toàn khác.)

Mỗi phép kiểm định được áp dụng cho một dãy
$$\langle U_n \rangle = U_0, U_1, U_2, \dots \tag{1}$$
gồm các số thực, được cho là có phân phối đều và độc lập giữa không và một. Một số phép kiểm định được thiết kế chủ yếu cho các dãy nhận giá trị nguyên, thay vì dãy nhận giá trị thực (1). Trong trường hợp này, dãy phụ trợ
$$\langle Y_n \rangle = Y_0, Y_1, Y_2, \dots \tag{2}$$
được định nghĩa bởi quy tắc
$$Y_n = \lfloor dU_n \rfloor \tag{3}$$
sẽ được sử dụng để thay thế. Đây là một dãy các số nguyên được cho là có phân phối đều và độc lập giữa $0$ và $d - 1$. Số $d$ được chọn sao cho thuận tiện; ví dụ, chúng ta có thể lấy $d = 64 = 2^6$ trên một máy tính nhị phân, sao cho $Y_n$ biểu diễn sáu bit có trọng số cao nhất của biểu diễn nhị phân của $U_n$. Giá trị của $d$ cần phải đủ lớn để phép kiểm định có ý nghĩa, nhưng không quá lớn đến mức làm cho phép kiểm định trở nên khó thực hiện một cách phi thực tế.

Các đại lượng $U_n$, $Y_n$, và $d$ sẽ mang ý nghĩa đã nêu ở trên xuyên suốt mục này, mặc dù giá trị của $d$ có thể sẽ khác nhau trong các phép kiểm định khác nhau.

**A. Kiểm định phân phối đều (Kiểm định tần số) — Equidistribution test (Frequency test).** Yêu cầu đầu tiên mà dãy (1) phải đáp ứng là các số của nó, trên thực tế, có phân phối đều giữa không và một. Có hai cách để thực hiện phép kiểm định này: (a) Sử dụng kiểm định Kolmogorov–Smirnov, với $F(x) = x$ cho $0 \le x \le 1$. (b) Đặt $d$ là một số thuận tiện, chẳng hạn như $100$ trên máy tính thập phân, $64$ hoặc $128$ trên máy tính nhị phân, và sử dụng dãy (2) thay cho (1). Với mỗi số nguyên $r$, $0 \le r < d$, đếm số lần mà $Y_j = r$ với $0 \le j < n$, rồi sau đó áp dụng kiểm định khi bình phương bằng cách sử dụng $k = d$ và xác suất $p_s = 1/d$ cho mỗi phân loại.

Lý thuyết đằng sau phép kiểm định này đã được trình bày trong Mục 3.3.1.

<!-- [Vol. 2 | Book Page 62 | PDF Page 74] -->

**B. Kiểm định nối tiếp (Serial test).** Tổng quát hơn, chúng ta muốn các cặp số liên tiếp có phân phối đều một cách độc lập. Xét về lâu dài, mặt trời mọc lên cũng thường xuyên ngang với lúc nó lặn xuống, nhưng điều đó không làm cho chuyển động của nó trở nên ngẫu nhiên.

Để tiến hành kiểm định nối tiếp, chúng ta chỉ việc đếm số lần mà cặp $(Y_{2j}, Y_{2j+1}) = (q, r)$ xuất hiện, với $0 \le j < n$; các phép đếm này cần được thực hiện cho từng cặp số nguyên $(q, r)$ với $0 \le q, r < d$, và kiểm định khi bình phương được áp dụng cho $k = d^2$ phân loại này với xác suất $1/d^2$ ở mỗi phân loại. Giống như với kiểm định phân phối đều, $d$ có thể là bất kỳ số thuận tiện nào, nhưng nó sẽ nhỏ hơn đôi chút so với các giá trị được gợi ý ở trên bởi vì một kiểm định khi bình phương hợp lệ cần phải có $n$ lớn so với $k$ (chẳng hạn ít nhất là $n \ge 5d^2$).

Rõ ràng chúng ta có thể tổng quát hóa phép kiểm định này cho các bộ ba, bộ bốn, v.v., thay vì các cặp (xem bài tập 2); tuy nhiên, khi đó giá trị của $d$ phải được giảm mạnh để tránh có quá nhiều phân loại. Do vậy, khi xét các bộ bốn và số lượng lớn hơn các phần tử liền kề, chúng ta sử dụng các phép kiểm định kém tinh vi hơn như kiểm định poker hoặc kiểm định cực đại được mô tả dưới đây.

Hãy chú ý rằng $2n$ số của dãy (2) được sử dụng trong phép kiểm định này để thực hiện $n$ quan sát. Sẽ là một sai lầm nếu thực hiện kiểm định nối tiếp trên các cặp $(Y_0, Y_1), (Y_1, Y_2), \dots, (Y_{n-1}, Y_n)$; độc giả có thấy tại sao không? Chúng ta có thể thực hiện một kiểm định nối tiếp khác trên các cặp $(Y_{2j+1}, Y_{2j+2})$, và kỳ vọng dãy vượt qua cả hai phép kiểm định, đồng thời ghi nhớ rằng hai phép kiểm định này không độc lập với nhau. Một cách khác, George Marsaglia đã chứng minh rằng, nếu các cặp $(Y_0, Y_1)$, $(Y_1, Y_2), \dots, (Y_{n-1}, Y_n)$ được sử dụng, và nếu chúng ta dùng phương pháp khi bình phương thông thường để tính cả thống kê $V_2$ cho kiểm định nối tiếp lẫn $V_1$ cho kiểm định tần số trên $Y_0, \dots, Y_{n-1}$ với cùng giá trị của $d$, thì $V_2 - V_1$ sẽ có phân phối khi bình phương với $d(d - 1)$ bậc tự do khi $n$ lớn. (Xem bài tập 24.)

**C. Kiểm định khoảng trống (Gap test).** Một phép kiểm định khác được sử dụng để khảo sát độ dài của các “khoảng trống” (gaps) giữa những lần xuất hiện của $U_j$ trong một khoảng nhất định. Nếu $\alpha$ và $\beta$ là hai số thực với $0 \le \alpha < \beta \le 1$, chúng ta muốn xét độ dài của các dãy con liên tiếp $U_j$, $U_{j+1}, \dots, U_{j+r}$ trong đó $U_{j+r}$ nằm giữa $\alpha$ và $\beta$ nhưng các phần tử $U$ khác thì không. (Dãy con gồm $r + 1$ số này biểu thị một khoảng trống có độ dài $r$.)

**Thuật toán G** (*Dữ liệu cho kiểm định khoảng trống — Data for gap test*). Thuật toán sau đây, khi áp dụng cho dãy (1) với các giá trị $\alpha$ và $\beta$ bất kỳ cho trước, sẽ đếm số lượng các khoảng trống có độ dài $0, 1, \dots, t - 1$ và số lượng các khoảng trống có độ dài $\ge t$, cho đến khi $n$ khoảng trống đã được lập bảng.
- **G1.** [Khởi tạo.] Đặt $j \leftarrow -1$, $s \leftarrow 0$, và đặt $\texttt{COUNT}[r] \leftarrow 0$ với $0 \le r \le t$.
- **G2.** [Đặt $r$ bằng không.] Đặt $r \leftarrow 0$.
- **G3.** [$\alpha \le U_j < \beta$?] Tăng $j$ thêm $1$. Nếu $U_j \ge \alpha$ và $U_j < \beta$, chuyển sang bước G5.
- **G4.** [Tăng $r$.] Tăng $r$ thêm một, và quay lại bước G3.
- **G5.** [Ghi nhận độ dài khoảng trống.] (Lúc này một khoảng trống có độ dài $r$ đã được tìm thấy.) Nếu $r \ge t$, tăng $\texttt{COUNT}[t]$ thêm một, ngược lại tăng $\texttt{COUNT}[r]$ thêm một.
- **G6.** [Đã tìm thấy $n$ khoảng trống?] Tăng $s$ thêm một. Nếu $s < n$, quay lại bước G2. $\blacksquare$

<!-- [Vol. 2 | Book Page 63 | PDF Page 75] -->

![Hình 6. Thu thập dữ liệu cho kiểm định khoảng trống. (Các thuật toán cho “kiểm định người sưu tầm phiếu” và “kiểm định mạch” cũng tương tự.)](../../assets/vol2/fig_3_3_2_fig6.png)

Sau khi Thuật toán G đã được thực hiện, kiểm định khi bình phương được áp dụng cho $k = t + 1$ giá trị của $\texttt{COUNT}[0], \texttt{COUNT}[1], \dots, \texttt{COUNT}[t]$, sử dụng các xác suất sau đây:
$$p_r = p(1 - p)^r, \quad \text{với } 0 \le r \le t - 1; \qquad p_t = (1 - p)^t. \tag{4}$$
Ở đây $p = \beta - \alpha$ là xác suất để $\alpha \le U_j < \beta$. Các giá trị của $n$ và $t$ cần được chọn, như thường lệ, sao cho mỗi giá trị của $\texttt{COUNT}[r]$ được kỳ vọng là từ $5$ trở lên, tốt nhất là nhiều hơn.

Kiểm định khoảng trống thường được áp dụng với $\alpha = 0$ hoặc $\beta = 1$ nhằm lược bỏ một trong các phép so sánh ở bước G3. Các trường hợp đặc biệt $(\alpha, \beta) = (0, \frac{1}{2})$ hoặc $(\frac{1}{2}, 1)$ làm phát sinh các phép kiểm định đôi khi được gọi tương ứng là “các mạch trên trung bình” (runs above the mean) và “các mạch dưới trung bình” (runs below the mean).

Các xác suất trong phương trình (4) dễ dàng được suy ra, vì vậy cách thiết lập này được dành lại cho độc giả. Hãy chú ý rằng kiểm định khoảng trống như được mô tả ở trên quan sát độ dài của $n$ *khoảng trống*; nó không quan sát độ dài các khoảng trống trong phạm vi $n$ *số*. Nếu dãy $\langle U_n \rangle$ đủ không ngẫu nhiên, Thuật toán G có thể sẽ không dừng. Các kiểm định khoảng trống khác khảo sát một số lượng cố định các phần tử $U$ cũng đã được đề xuất (xem bài tập 5).

**D. Kiểm định poker (Kiểm định phân hoạch) — Poker test (Partition test).** Kiểm định poker “cổ điển” xét $n$ nhóm gồm năm số nguyên liên tiếp, $\{Y_{5j}, Y_{5j+1}, \dots, Y_{5j+4}\}$ với $0 \le j < n$, và quan sát xem mỗi bộ năm (không kể thứ tự) khớp với mẫu nào trong bảy khuôn mẫu sau đây:
$$\begin{aligned}
\text{Tất cả khác nhau (All different):} &\quad abcde \\
\text{Một đôi (One pair):} &\quad aabcd \\
\text{Hai đôi (Two pairs):} &\quad aabbc \\
\text{Bộ ba / Sám cô (Three of a kind):} &\quad aaabc \\
\text{Cù lũ (Full house):} &\quad aaabb \\
\text{Tứ quý (Four of a kind):} &\quad aaaab \\
\text{Ngũ quý (Five of a kind):} &\quad aaaaa
\end{aligned}$$
Một kiểm định khi bình phương được dựa trên số lượng các bộ năm trong mỗi phân loại.

Sẽ là hợp lý nếu yêu cầu một phiên bản đơn giản hơn đôi chút của phép kiểm định này, nhằm tạo điều kiện thuận lợi cho việc lập trình có liên quan. Một sự thỏa hiệp tốt là chỉ việc đếm

<!-- [Vol. 2 | Book Page 64 | PDF Page 76] -->

số lượng các giá trị *phân biệt* trong tập hợp gồm năm số đó. Khi đó chúng ta sẽ có năm phân loại:
$$\begin{aligned}
\text{5 giá trị} &= \text{tất cả khác nhau}; \\
\text{4 giá trị} &= \text{một đôi}; \\
\text{3 giá trị} &= \text{hai đôi, hoặc bộ ba}; \\
\text{2 giá trị} &= \text{cù lũ, hoặc tứ quý}; \\
\text{1 giá trị} &= \text{ngũ quý}.
\end{aligned}$$
Cách phân chia này dễ xác định một cách có hệ thống hơn, và phép kiểm định cũng gần như tốt tương đương.

Tổng quát, chúng ta có thể xét $n$ nhóm gồm $k$ số liên tiếp, và chúng ta có thể đếm số lượng các bộ $k$ có $r$ giá trị khác nhau. Sau đó một kiểm định khi bình phương được thực hiện, sử dụng xác suất
$$p_r = \frac{d(d - 1)\dots(d - r + 1)}{d^k} \left\{\begin{matrix} k \\ r \end{matrix}\right\} \tag{5}$$
để có $r$ giá trị khác nhau. (Các số Stirling $\left\{\begin{matrix} k \\ r \end{matrix}\right\}$ được định nghĩa trong Mục 1.2.6, và chúng có thể dễ dàng được tính bằng cách sử dụng các công thức được cho ở đó.) Bởi vì xác suất $p_r$ rất nhỏ khi $r = 1$ hoặc $2$, chúng ta thường gộp một vài phân loại có xác suất thấp lại với nhau trước khi áp dụng kiểm định khi bình phương.

Để suy ra công thức đúng đắn cho $p_r$, chúng ta phải đếm xem có bao nhiêu bộ trong số $d^k$ bộ $k$ số nằm giữa $0$ và $d - 1$ có đúng $r$ phần tử khác nhau, rồi chia tổng số đó cho $d^k$. Bởi vì $d(d - 1)\dots(d - r + 1)$ là số cách chọn có thứ tự $r$ phần tử từ một tập hợp gồm $d$ đối tượng, chúng ta chỉ cần chỉ ra rằng $\left\{\begin{matrix} k \\ r \end{matrix}\right\}$ là số cách phân hoạch một tập hợp gồm $k$ phần tử thành đúng $r$ phần. Do đó bài tập 1.2.6–64 hoàn tất việc thiết lập phương trình (5).

**E. Kiểm định người sưu tầm phiếu (Coupon collector’s test).** Phép kiểm định tiếp theo có liên hệ với kiểm định poker phần nào giống như cách mà kiểm định khoảng trống liên hệ với kiểm định tần số. Chúng ta sử dụng dãy $Y_0$, $Y_1, \dots$, và chúng ta quan sát độ dài của các đoạn $Y_{j+1}, Y_{j+2}, \dots, Y_{j+r}$ cần thiết để thu được một “bộ đầy đủ” (complete set) các số nguyên từ $0$ đến $d - 1$. Thuật toán C mô tả điều này một cách chính xác:

**Thuật toán C** (*Dữ liệu cho kiểm định người sưu tầm phiếu — Data for coupon collector’s test*). Cho trước một dãy các số nguyên $Y_0, Y_1, \dots$, với $0 \le Y_j < d$, thuật toán này đếm độ dài của $n$ đoạn “người sưu tầm phiếu” liên tiếp. Khi kết thúc thuật toán, $\texttt{COUNT}[r]$ là số lượng các đoạn có độ dài $r$, với $d \le r < t$, và $\texttt{COUNT}[t]$ là số lượng các đoạn có độ dài $\ge t$.
- **C1.** [Khởi tạo.] Đặt $j \leftarrow -1$, $s \leftarrow 0$, và đặt $\texttt{COUNT}[r] \leftarrow 0$ với $d \le r \le t$.
- **C2.** [Đặt $q, r$ bằng không.] Đặt $q \leftarrow r \leftarrow 0$, và đặt $\texttt{OCCURS}[k] \leftarrow 0$ với $0 \le k < d$.
- **C3.** [Quan sát tiếp theo.] Tăng $r$ và $j$ thêm $1$. Nếu $\texttt{OCCURS}[Y_j] \ne 0$, lặp lại bước này.
- **C4.** [Đã đủ bộ?] Đặt $\texttt{OCCURS}[Y_j] \leftarrow 1$ và $q \leftarrow q + 1$. (Dãy con được quan sát cho đến lúc này chứa $q$ giá trị phân biệt; nếu $q = d$, do đó chúng ta đã có một bộ đầy đủ.) Nếu $q < d$, quay lại bước C3.

<!-- [Vol. 2 | Book Page 65 | PDF Page 77] -->

- **C5.** [Ghi nhận độ dài.] Nếu $r \ge t$, tăng $\texttt{COUNT}[t]$ thêm một, ngược lại tăng $\texttt{COUNT}[r]$ thêm một.
- **C6.** [Đã tìm thấy $n$ đoạn?] Tăng $s$ thêm một. Nếu $s < n$, quay lại bước C2. $\blacksquare$

Để xem một ví dụ của thuật toán này, hãy xem bài tập 7. Chúng ta có thể hình dung một cậu bé đang sưu tầm $d$ loại phiếu thưởng (coupons), được phân phối ngẫu nhiên trong các hộp ngũ cốc ăn sáng của cậu; cậu phải tiếp tục ăn thêm ngũ cốc cho đến khi có được một phiếu của mỗi loại.

Một kiểm định khi bình phương sẽ được áp dụng cho $\texttt{COUNT}[d], \texttt{COUNT}[d + 1], \dots, \texttt{COUNT}[t]$, với $k = t - d + 1$, sau khi Thuật toán C đã đếm được $n$ độ dài. Các xác suất tương ứng là
$$p_r = \frac{d!}{d^r}\left\{\begin{matrix} r - 1 \\ d - 1 \end{matrix}\right\}, \qquad d \le r < t; \qquad p_t = 1 - \frac{d!}{d^{t-1}}\left\{\begin{matrix} t - 1 \\ d \end{matrix}\right\}. \tag{6}$$
Để suy ra các xác suất này, chúng ta chỉ cần lưu ý rằng nếu $q_r$ ký hiệu xác suất để một dãy con có độ dài $r$ là *chưa đầy đủ*, thì
$$q_r = 1 - \frac{d!}{d^r}\left\{\begin{matrix} r \\ d \end{matrix}\right\}$$
theo phương trình (5); bởi vì điều này có nghĩa là chúng ta có một bộ $r$ phần tử không chứa đủ cả $d$ giá trị khác nhau. Khi đó (6) suy ra từ các hệ thức $p_t = q_{t-1}$ và
$$p_r = q_{r-1} - q_r \qquad \text{với } d \le r < t.$$

Đối với các công thức nảy sinh liên quan đến những *tổng quát hóa* của kiểm định người sưu tầm phiếu, hãy xem các bài tập 9 và 10 cùng các bài báo của George Pólya, *Zeitschrift für angewandte Math. und Mech.* **10** (1930), 96–97; Hermann von Schelling, *AMM* **61** (1954), 306–311.

**F. Kiểm định hoán vị (Permutation test).** Chia dãy đầu vào thành $n$ nhóm, mỗi nhóm gồm $t$ phần tử, tức là $(U_{jt}, U_{jt+1}, \dots, U_{jt+t-1})$ với $0 \le j < n$. Các phần tử trong mỗi nhóm có thể có $t!$ cách sắp thứ tự tương đối khả dĩ; số lần xuất hiện của mỗi cách sắp thứ tự được đếm, và một kiểm định khi bình phương được áp dụng với $k = t!$ và với xác suất $1/t!$ cho mỗi cách sắp thứ tự.

Ví dụ, nếu $t = 3$ chúng ta sẽ có sáu phân loại khả dĩ, tùy theo việc $U_{3j} < U_{3j+1} < U_{3j+2}$ hay $U_{3j} < U_{3j+2} < U_{3j+1}$ hay $\cdots$ hay $U_{3j+2} < U_{3j+1} < U_{3j}$. Trong phép kiểm định này chúng ta giả sử rằng sự bằng nhau giữa các phần tử $U$ không xảy ra; một giả định như vậy là có cơ sở, bởi vì xác suất để hai phần tử $U$ bằng nhau là bằng không.

Một cách thuận tiện để thực hiện kiểm định hoán vị trên máy tính là sử dụng thuật toán sau đây, vốn tự thân nó cũng đã rất đáng quan tâm:

**Thuật toán P** (*Phân tích một hoán vị — Analyze a permutation*). Cho trước một dãy các phần tử phân biệt $(U_1, \dots, U_t)$, chúng ta tính một số nguyên $f(U_1, \dots, U_t)$ sao cho
$$0 \le f(U_1, \dots, U_t) < t!,$$
và $f(U_1, \dots, U_t) = f(V_1, \dots, V_t)$ khi và chỉ khi $(U_1, \dots, U_t)$ và $(V_1, \dots, V_t)$ có cùng thứ tự tương đối.

<!-- [Vol. 2 | Book Page 66 | PDF Page 78] -->

- **P1.** [Khởi tạo.] Đặt $r \leftarrow t$, $f \leftarrow 0$. (Trong suốt thuật toán này chúng ta sẽ có $0 \le f < t!/r!$.)
- **P2.** [Tìm cực đại.] Tìm giá trị cực đại của $\{U_1, \dots, U_r\}$, và giả sử rằng $U_s$ là giá trị cực đại đó. Đặt $f \leftarrow r \cdot f + s - 1$.
- **P3.** [Hoán đổi.] Hoán đổi $U_r \leftrightarrow U_s$.
- **P4.** [Giảm $r$.] Giảm $r$ đi một. Nếu $r > 1$, quay lại bước P2. $\blacksquare$

Dãy $(U_1, \dots, U_t)$ sẽ được sắp xếp theo thứ tự tăng dần khi thuật toán này dừng lại. Để chứng minh rằng kết quả $f$ đặc trưng duy nhất cho thứ tự *ban đầu* của $(U_1, \dots, U_t)$, chúng ta lưu ý rằng Thuật toán P có thể được chạy ngược lại:
$$\begin{aligned}
&\text{Với } r = 2, 3, \dots, t, \\
&\quad \text{đặt } s \leftarrow f \bmod r,\; f \leftarrow \lfloor f/r \rfloor, \\
&\quad \text{và hoán đổi } U_r \leftrightarrow U_{s+1}.
\end{aligned}$$
Dễ thấy rằng điều này sẽ hoàn tác các hiệu ứng của các bước P2–P4; do đó không có hai hoán vị nào có thể mang lại cùng một giá trị của $f$, và Thuật toán P hoạt động đúng như đã quảng cáo.

Ý tưởng cốt lõi nằm bên dưới Thuật toán P là một biểu diễn cơ số hỗn hợp được gọi là “hệ đếm giai thừa” (factorial number system): Mọi số nguyên trong phạm vi $0 \le f < t!$ đều có thể được viết một cách duy nhất dưới dạng
$$\begin{aligned}
f &= \bigl(\dots(c_{t-1} \times (t - 1) + c_{t-2}) \times (t - 2) + \cdots + c_2\bigr) \times 2 + c_1 \\
&= (t - 1)!\,c_{t-1} + (t - 2)!\,c_{t-2} + \cdots + 2!\,c_2 + 1!\,c_1
\end{aligned} \tag{7}$$
trong đó các “chữ số” $c_j$ là các số nguyên thỏa mãn
$$0 \le c_j \le j, \qquad \text{với }\, 1 \le j < t. \tag{8}$$
Trong Thuật toán P, $c_{r-1} = s - 1$ khi bước P2 được thực hiện cho một giá trị cho trước của $r$.

**G. Kiểm định mạch (Run test).** Một dãy cũng có thể được kiểm định về “các mạch tăng” (runs up) và “các mạch giảm” (runs down). Điều này có nghĩa là chúng ta khảo sát độ dài của các phần *đơn điệu* của dãy ban đầu (các đoạn đang tăng dần hoặc giảm dần).

Để lấy một ví dụ về định nghĩa chính xác của một mạch, hãy xét dãy gồm mười chữ số “$1298536704$”. Đặt một vạch thẳng đứng ở bên trái và bên phải và ở giữa $X_j$ và $X_{j+1}$ bất cứ khi nào $X_j > X_{j+1}$, ta thu được
$$|\,1\;\;2\;\;9\,|\,8\,|\,5\,|\,3\;\;6\;\;7\,|\,0\;\;4\,|, \tag{9}$$
hiển thị các “mạch tăng”: Có một mạch có độ dài $3$, theo sau bởi hai mạch có độ dài $1$, theo sau bởi một mạch khác có độ dài $3$, theo sau bởi một mạch có độ dài $2$. Thuật toán của bài tập 12 chỉ ra cách lập bảng độ dài của các “mạch tăng”.

Không giống như kiểm định khoảng trống và kiểm định người sưu tầm phiếu (vốn giống với phép kiểm định này ở nhiều khía cạnh khác), *chúng ta không nên áp dụng một kiểm định khi bình phương cho các số đếm mạch*, bởi vì các mạch liền kề nhau *không* độc lập với nhau. Một mạch dài sẽ có xu hướng được nối tiếp bởi một mạch ngắn, và ngược lại. Sự thiếu tính độc lập này là đủ để

<!-- [Vol. 2 | Book Page 67 | PDF Page 79] -->

làm mất hiệu lực một kiểm định khi bình phương trực tiếp. Thay vào đó, đại lượng thống kê sau đây có thể được tính, khi độ dài của các mạch đã được xác định như trong bài tập 12:
$$V = \frac{1}{n - 6} \sum_{1 \le i,j \le 6} (\texttt{COUNT}[i] - nb_i)(\texttt{COUNT}[j] - nb_j)a_{ij}, \tag{10}$$
trong đó $n$ là độ dài của dãy, và các ma trận hệ số $A = (a_{ij})_{1 \le i,j \le 6}$ cùng $B = (b_i)_{1 \le i \le 6}$ được cho bởi
$$A = \begin{pmatrix}
4529.4 & 9044.9 & 13568 & 18091 & 22615 & 27892 \\
9044.9 & 18097 & 27139 & 36187 & 45234 & 55789 \\
13568 & 27139 & 40721 & 54281 & 67852 & 83685 \\
18091 & 36187 & 54281 & 72414 & 90470 & 111580 \\
22615 & 45234 & 67852 & 90470 & 113262 & 139476 \\
27892 & 55789 & 83685 & 111580 & 139476 & 172860
\end{pmatrix}, \qquad B = \begin{pmatrix}
\frac{1}{6} \\[3pt]
\frac{5}{24} \\[3pt]
\frac{11}{120} \\[3pt]
\frac{19}{720} \\[3pt]
\frac{29}{5040} \\[3pt]
\frac{1}{840}
\end{pmatrix}. \tag{11}$$
(Các giá trị của $a_{ij}$ hiển thị ở đây chỉ là xấp xỉ; các giá trị chính xác có thể thu được từ các công thức được thiết lập bên dưới.) *Đại lượng thống kê $V$ trong (10) cần phải có phân phối khi bình phương với sáu, chứ không phải năm, bậc tự do, khi $n$ lớn.* Giá trị của $n$ nên là, chẳng hạn, từ $4000$ trở lên. Cùng phép kiểm định đó có thể được áp dụng cho các “mạch giảm”.

Một kiểm định mạch đơn giản hơn và thực tế hơn rất nhiều xuất hiện trong bài tập 14, vì vậy một độc giả chỉ quan tâm đến việc kiểm định các bộ sinh số ngẫu nhiên nên bỏ qua vài trang tiếp theo và chuyển thẳng đến “kiểm định cực đại của $t$” sau khi xem bài tập 14. Mặt khác, xét từ góc độ toán học thì việc xem xét cách xử lý một kiểm định mạch phức tạp với các mạch phụ thuộc lẫn nhau lại rất giàu tính gợi mở, vì vậy bây giờ chúng ta sẽ tạm tản mạn một chút.

Cho trước một hoán vị bất kỳ của $n$ phần tử, đặt $Z_{pi} = 1$ nếu vị trí $i$ là điểm bắt đầu của một mạch tăng có độ dài từ $p$ trở lên, và đặt $Z_{pi} = 0$ trong trường hợp ngược lại. Ví dụ, xét hoán vị (9) với $n = 10$; ta có
$$Z_{11} = Z_{21} = Z_{31} = Z_{14} = Z_{15} = Z_{16} = Z_{26} = Z_{36} = Z_{19} = Z_{29} = 1,$$
và tất cả các $Z$ khác đều bằng không. Với ký hiệu này,
$$R_p' = Z_{p1} + Z_{p2} + \cdots + Z_{pn} \tag{12}$$
là số lượng các mạch có độ dài $\ge p$, và
$$R_p = R_p' - R_{p+1}' \tag{13}$$
là số lượng các mạch có độ dài đúng bằng $p$. Mục tiêu của chúng ta là tính giá trị trung bình của $R_p$, và cả *hiệp phương sai* (covariance)
$$\operatorname{covar}(R_p, R_q) = \operatorname{mean}\Bigl(\bigl(R_p - \operatorname{mean}(R_p)\bigr)\bigl(R_q - \operatorname{mean}(R_q)\bigr)\Bigr),$$
đo lường sự phụ thuộc lẫn nhau của $R_p$ và $R_q$. Các giá trị trung bình này cần được tính như là trung bình trên tập hợp của tất cả $n!$ hoán vị.

<!-- [Vol. 2 | Book Page 68 | PDF Page 80] -->

Các phương trình (12) và (13) cho thấy rằng các câu trả lời có thể được biểu diễn thông qua các giá trị trung bình của $Z_{pi}$ và của $Z_{pi}Z_{qj}$, vì vậy như bước đầu tiên của quá trình thiết lập chúng ta thu được các kết quả sau đây (giả sử rằng $i < j$):
$$\begin{aligned}
\frac{1}{n!} \sum Z_{pi} &= \begin{cases}
\dfrac{p + \delta_{i1}}{(p + 1)!}, & \text{nếu } i \le n - p + 1; \\[6pt]
0, & \text{ngược lại.}
\end{cases} \\[8pt]
\frac{1}{n!} \sum Z_{pi}Z_{qj} &= \begin{cases}
\dfrac{(p + \delta_{i1})q}{(p + 1)!\,(q + 1)!}, & \text{nếu } i + p < j \le n - q + 1; \\[8pt]
\dfrac{p + \delta_{i1}}{(p + 1)!\,q!} - \dfrac{p + q + \delta_{i1}}{(p + q + 1)!}, & \text{nếu } i + p = j \le n - q + 1; \\[8pt]
0, & \text{ngược lại.}
\end{cases}
\end{aligned} \tag{14}$$
Các dấu $\sum$ đại diện cho việc lấy tổng trên tất cả các hoán vị khả dĩ. Để minh họa các phép tính có liên quan ở đây, chúng ta sẽ giải quyết trường hợp khó nhất, khi $i + p = j \le n - q + 1$, và khi $i > 1$. Đại lượng $Z_{pi}Z_{qj}$ chỉ bằng không hoặc một, vì vậy phép lấy tổng bao gồm việc đếm tất cả các hoán vị $U_1 U_2 \dots U_n$ mà tại đó $Z_{pi} = Z_{qj} = 1$, nghĩa là tất cả các hoán vị sao cho
$$U_{i-1} > U_i < \cdots < U_{i+p-1} > U_{i+p} < \cdots < U_{i+p+q-1}. \tag{15}$$
Số lượng các hoán vị như vậy có thể được liệt kê như sau: Có $\binom{n}{p+q+1}$ cách chọn các phần tử cho các vị trí được chỉ ra trong (15); có
$$(p + q + 1)\binom{p + q}{p} - \binom{p + q + 1}{p + 1} - \binom{p + q + 1}{1} + 1 \tag{16}$$
cách sắp xếp chúng theo thứ tự (15), như được chỉ ra trong bài tập 13; và có $(n - p - q - 1)!$ cách sắp xếp các phần tử còn lại. Do đó tổng cộng có $\binom{n}{p+q+1}(n - p - q - 1)!$ nhân với (16) cách, và chúng ta chia cho $n!$ để nhận được công thức mong muốn.

Từ các hệ thức (14), một phép tính khá dài dòng dẫn đến
$$\begin{aligned}
\operatorname{mean}(R_p') &= (n + 1)p/(p + 1)! - (p - 1)/p!, \qquad 1 \le p \le n; \tag{17} \\[6pt]
\operatorname{covar}(R_p', R_q') &= \operatorname{mean}(R_p' R_q') - \operatorname{mean}(R_p')\operatorname{mean}(R_q') \\
&= \sum_{1 \le i,j \le n} \frac{1}{n!} \sum Z_{pi}Z_{qj} - \operatorname{mean}(R_p')\operatorname{mean}(R_q') \\
&= \begin{cases}
\operatorname{mean}(R_t') + f(p, q, n), & \text{nếu } p + q \le n, \\
\operatorname{mean}(R_t') - \operatorname{mean}(R_p')\operatorname{mean}(R_q'), & \text{nếu } p + q > n,
\end{cases} \tag{18}
\end{aligned}$$
trong đó $t = \max(p, q)$, $s = p + q$, và
$$\begin{aligned}
f(p, q, n) &= (n + 1)\left(\frac{s(1 - pq) + pq}{(p + 1)!\,(q + 1)!} - \frac{2s}{(s + 1)!}\right) + 2\left(\frac{s - 1}{s!}\right) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + \frac{(s^2 - s - 2)pq - s^2 - p^2 q^2 + 1}{(p + 1)!\,(q + 1)!}.
\end{aligned} \tag{19}$$

<!-- [Vol. 2 | Book Page 69 | PDF Page 81] -->

Biểu thức này cho hiệp phương sai không may lại khá phức tạp, nhưng nó là cần thiết cho một kiểm định mạch thành công như đã mô tả ở trên. Từ các công thức này, dễ dàng tính được
$$\begin{aligned}
\operatorname{mean}(R_p) &= \operatorname{mean}(R_p') - \operatorname{mean}(R_{p+1}'), \\
\operatorname{covar}(R_p, R_q') &= \operatorname{covar}(R_p', R_q') - \operatorname{covar}(R_{p+1}', R_q'), \\
\operatorname{covar}(R_p, R_q) &= \operatorname{covar}(R_p, R_q') - \operatorname{covar}(R_p, R_{q+1}').
\end{aligned} \tag{20}$$
Trong *Annals Math. Stat.* **15** (1944), 163–165, J. Wolfowitz đã chứng minh rằng các đại lượng $R_1, R_2, \dots, R_{t-1}, R_t'$ trở thành có phân phối chuẩn khi $n \to \infty$, tuân theo kỳ vọng và hiệp phương sai được biểu diễn ở trên; điều này hàm ý rằng phép kiểm định sau đây cho các mạch là hợp lệ: Cho trước một dãy gồm $n$ số ngẫu nhiên, hãy tính số lượng các mạch $R_p$ có độ dài $p$ với $1 \le p < t$, và cả số lượng các mạch $R_t'$ có độ dài từ $t$ trở lên. Đặt
$$\begin{gathered}
Q_1 = R_1 - \operatorname{mean}(R_1), \quad \dots, \quad Q_{t-1} = R_{t-1} - \operatorname{mean}(R_{t-1}), \\
Q_t = R_t' - \operatorname{mean}(R_t').
\end{gathered} \tag{21}$$
Lập ma trận $C$ gồm các hiệp phương sai của các $R$; ví dụ, $C_{13} = \operatorname{covar}(R_1, R_3)$, trong khi $C_{1t} = \operatorname{covar}(R_1, R_t')$. Khi $t = 6$, ta có
$$C = nC_1 + C_2, \tag{22}$$
trong đó
$$\begin{aligned}
C_1 &= \begin{pmatrix}
\frac{23}{180} & \frac{-7}{360} & \frac{-5}{336} & \frac{-433}{60480} & \frac{-13}{5670} & \frac{-121}{181440} \\[4pt]
\frac{-7}{360} & \frac{2843}{20160} & \frac{-989}{20160} & \frac{-7159}{362880} & \frac{-10019}{1814400} & \frac{-1303}{907200} \\[4pt]
\frac{-5}{336} & \frac{-989}{20160} & \frac{54563}{907200} & \frac{-21311}{1814400} & \frac{-62369}{19958400} & \frac{-7783}{9979200} \\[4pt]
\frac{-433}{60480} & \frac{-7159}{362880} & \frac{-21311}{1814400} & \frac{886657}{39916800} & \frac{-257699}{239500800} & \frac{-62611}{239500800} \\[4pt]
\frac{-13}{5670} & \frac{-10019}{1814400} & \frac{-62369}{19958400} & \frac{-257699}{239500800} & \frac{29874811}{5448643200} & \frac{-1407179}{21794572800} \\[4pt]
\frac{-121}{181440} & \frac{-1303}{907200} & \frac{-7783}{9979200} & \frac{-62611}{239500800} & \frac{-1407179}{21794572800} & \frac{2134697}{1816214400}
\end{pmatrix}, \\[8pt]
C_2 &= \begin{pmatrix}
\frac{83}{180} & \frac{-29}{180} & \frac{-11}{210} & \frac{-41}{12096} & \frac{91}{25920} & \frac{41}{18144} \\[4pt]
\frac{-29}{180} & \frac{-305}{4032} & \frac{319}{20160} & \frac{2557}{72576} & \frac{10177}{604800} & \frac{413}{64800} \\[4pt]
\frac{-11}{210} & \frac{319}{20160} & \frac{-58747}{907200} & \frac{19703}{604800} & \frac{239471}{19958400} & \frac{39517}{9979200} \\[4pt]
\frac{-41}{12096} & \frac{2557}{72576} & \frac{19703}{604800} & \frac{-220837}{4435200} & \frac{1196401}{239500800} & \frac{360989}{239500800} \\[4pt]
\frac{91}{25920} & \frac{10177}{604800} & \frac{239471}{19958400} & \frac{1196401}{239500800} & \frac{-139126639}{7264857600} & \frac{4577641}{10897286400} \\[4pt]
\frac{41}{18144} & \frac{413}{64800} & \frac{39517}{9979200} & \frac{360989}{239500800} & \frac{4577641}{10897286400} & \frac{-122953057}{21794572800}
\end{pmatrix}
\end{aligned}$$
nếu $n \ge 12$. Bây giờ lập $A = (a_{ij})$, ma trận nghịch đảo của ma trận $C$, và tính $\sum_{i,j=1}^t Q_i Q_j a_{ij}$. Kết quả đối với $n$ lớn sẽ có phân phối xấp xỉ khi bình phương với $t$ bậc tự do.

Ma trận $A$ được cho trước đó trong (11) là nghịch đảo của $C_1$ lấy đến năm chữ số có nghĩa. Ma trận nghịch đảo thực sự, $A$, là $n^{-1}C_1^{-1} - n^{-2}C_1^{-1}C_2 C_1^{-1} + n^{-3}C_1^{-1}C_2 C_1^{-1}C_2 C_1^{-1} - \cdots$, và hóa ra là $C_1^{-1}C_2 C_1^{-1}$ gần như bằng $-6C^{-1}$. Do đó $V \approx Q^T C_1^{-1}Q/(n - 6)$.

<!-- [Vol. 2 | Book Page 70 | PDF Page 82] -->

**H. Kiểm định cực đại của $t$ (Maximum-of-$t$ test).** Với $0 \le j < n$, đặt $V_j = \max(U_{tj}, U_{tj+1}, \dots, U_{tj+t-1})$. Bây giờ áp dụng kiểm định Kolmogorov–Smirnov cho dãy $V_0, V_1, \dots, V_{n-1}$, với hàm phân phối $F(x) = x^t$, $0 \le x \le 1$. Một cách khác, áp dụng kiểm định phân phối đều cho dãy $V_0^t, V_1^t, \dots, V_{n-1}^t$.

Để kiểm chứng phép kiểm định này, chúng ta phải chỉ ra rằng hàm phân phối cho các $V_j$ là $F(x) = x^t$. Xác suất để $\max(U_1, U_2, \dots, U_t) \le x$ là xác suất để $U_1 \le x$ và $U_2 \le x$ và $\dots$ và $U_t \le x$, vốn là tích của các xác suất thành phần, cụ thể là $xx\dots x = x^t$.

**I. Kiểm định va chạm (Collision test).** Các kiểm định khi bình phương chỉ có thể được thực hiện khi có một số lượng không tầm thường các phần tử được kỳ vọng trong mỗi phân loại. Nhưng một loại kiểm định khác có thể được sử dụng khi số lượng phân loại lớn hơn rất nhiều so với số lượng quan sát; phép kiểm định này có liên hệ với “băm” (hashing), một phương pháp quan trọng để truy xuất thông tin mà chúng ta sẽ nghiên cứu trong Mục 6.4.

Giả sử chúng ta có $m$ chiếc bình và chúng ta ném ngẫu nhiên $n$ quả bóng vào những chiếc bình đó, trong đó $m$ lớn hơn $n$ rất nhiều. Hầu hết các quả bóng sẽ rơi vào những chiếc bình trước đó đang trống rỗng, nhưng nếu một quả bóng rơi vào một chiếc bình đã chứa sẵn ít nhất một quả bóng thì chúng ta nói rằng một “va chạm” (collision) đã xảy ra. Kiểm định va chạm đếm số lượng các va chạm, và một bộ sinh vượt qua phép kiểm định này nếu nó không gây ra quá nhiều hoặc quá ít va chạm.

Để cố định ý tưởng, giả sử $m = 2^{20}$ và $n = 2^{14}$. Khi đó trung bình mỗi chiếc bình sẽ chỉ nhận được một phần $64$ quả bóng. Xác suất để một chiếc bình cho trước chứa đúng $k$ quả bóng là $p_k = \binom{n}{k}m^{-k}(1 - m^{-1})^{n-k}$, vì vậy số va chạm kỳ vọng trên mỗi chiếc bình là
$$\sum_{k \ge 1} (k - 1)p_k = \sum_{k \ge 0} kp_k - \sum_{k \ge 1} p_k = \frac{n}{m} - 1 + p_0.$$
Bởi vì $p_0 = (1 - m^{-1})^n = 1 - nm^{-1} + \binom{n}{2}m^{-2} - \text{các số hạng nhỏ hơn}$, chúng ta tìm thấy rằng tổng số va chạm trung bình tính trên tất cả $m$ chiếc bình là nhỏ hơn một chút so với $n^2/(2m) = 128$. (Giá trị thực tế là $\approx 127.33$.)

Chúng ta có thể sử dụng kiểm định va chạm để đánh giá một bộ sinh số ngẫu nhiên trong một số chiều lớn. Ví dụ, khi $m = 2^{20}$ và $n = 2^{14}$ chúng ta có thể kiểm định tính ngẫu nhiên $20$ chiều của một bộ sinh số bằng cách đặt $d = 2$ và lập các vector $20$ chiều $V_j = (Y_{20j}, Y_{20j+1}, \dots, Y_{20j+19})$ với $0 \le j < n$. Chúng ta lưu giữ một bảng gồm $m = 2^{20}$ bit để xác định các va chạm, một bit cho mỗi giá trị khả dĩ của vector $V_j$; trên một máy tính có $32$ bit mỗi từ máy (word), bảng này tương đương với $2^{15}$ từ máy. Ban đầu tất cả $2^{20}$ bit của bảng này được xóa về không; sau đó với mỗi $V_j$, nếu bit tương ứng đã bằng $1$ thì chúng ta ghi nhận một va chạm, ngược lại chúng ta đặt bit đó thành $1$. Phép kiểm định này cũng có thể được sử dụng trong $10$ chiều với $d = 4$, v.v.

Để quyết định xem phép kiểm định có được vượt qua hay không, chúng ta có thể sử dụng bảng các điểm phần trăm sau đây khi $m = 2^{20}$ và $n = 2^{14}$:
$$\begin{array}{rccccccc}
\text{số va chạm } \le & 101 & 108 & 119 & 126 & 134 & 145 & 153 \\[2pt]
\text{với xác suất} & .009 & .043 & .244 & .476 & .742 & .946 & .989
\end{array}$$
Lý thuyết làm nền tảng cho các xác suất này cũng chính là lý thuyết chúng ta đã sử dụng trong kiểm định poker, phương trình (5); xác suất để xảy ra $c$ va chạm là xác suất để $n - c$ chiếc bình

<!-- [Vol. 2 | Book Page 71 | PDF Page 83] -->

có chứa bóng, cụ thể là
$$\frac{m(m - 1)\dots(m - n + c + 1)}{m^n} \left\{\begin{matrix} n \\ n - c \end{matrix}\right\}.$$
Mặc dù $m$ và $n$ rất lớn, không khó để tính các xác suất này bằng cách sử dụng phương pháp sau đây:

**Thuật toán S** (*Các điểm phần trăm cho kiểm định va chạm — Percentage points for collision test*). Cho trước $m$ và $n$, thuật toán này xác định phân phối của số lượng va chạm xảy ra khi $n$ quả bóng được rải vào $m$ chiếc bình. Một mảng phụ trợ $A[0], A[1], \dots, A[n]$ gồm các số dấu phẩy động được sử dụng cho việc tính toán; thực ra $A[j]$ sẽ chỉ khác không với $j_0 \le j \le j_1$, và $j_1 - j_0$ sẽ có bậc tối đa là $\log n$, vì vậy có thể xoay xở với lượng bộ nhớ ít hơn đáng kể.
- **S1.** [Khởi tạo.] Đặt $A[j] \leftarrow 0$ với $0 \le j \le n$; sau đó đặt $A[1] \leftarrow 1$ và $j_0 \leftarrow j_1 \leftarrow 1$. Tiếp theo thực hiện bước S2 đúng $n - 1$ lần rồi chuyển sang bước S3.
- **S2.** [Cập nhật các xác suất.] (Thực hiện bước này một lần tương ứng với việc tung một quả bóng vào một chiếc bình; $A[j]$ biểu diễn xác suất để có đúng $j$ chiếc bình chứa bóng.) Đặt $j_1 \leftarrow j_1 + 1$. Sau đó với $j \leftarrow j_1, j_1 - 1, \dots, j_0$ (theo đúng thứ tự này), đặt $A[j] \leftarrow (j/m)A[j] + \bigl((1 + 1/m) - (j/m)\bigr)A[j - 1]$. Nếu $A[j]$ trở nên rất nhỏ do kết quả của phép tính này, chẳng hạn $A[j] < 10^{-20}$, hãy đặt $A[j] \leftarrow 0$; và trong trường hợp như vậy, giảm $j_1$ đi $1$ nếu $j = j_1$, hoặc tăng $j_0$ thêm $1$ nếu $j = j_0$.
- **S3.** [Tính các câu trả lời.] Trong bước này chúng ta sử dụng một bảng phụ trợ $(T_1, T_2, \dots, T_{\text{tmax}}) = (.01, .05, .25, .50, .75, .95, .99, 1.00)$ chứa các điểm phần trăm được chỉ định mà ta quan tâm. Đặt $p \leftarrow 0$, $t \leftarrow 1$, và $j \leftarrow j_0 - 1$. Thực hiện phép lặp sau đây cho đến khi $t = \text{tmax}$: Tăng $j$ thêm $1$, và đặt $p \leftarrow p + A[j]$; sau đó nếu $p > T_t$, xuất ra $n - j - 1$ và $1 - p$ (có nghĩa là với xác suất $1 - p$ có nhiều nhất $n - j - 1$ va chạm) và lặp đi lặp lại việc tăng $t$ thêm $1$ cho đến khi $p \le T_t$. $\blacksquare$

**J. Kiểm định khoảng cách ngày sinh (Birthday spacings test).** George Marsaglia đã giới thiệu một loại kiểm định mới vào năm 1984: Chúng ta ném $n$ quả bóng vào $m$ chiếc bình, giống như trong kiểm định va chạm, nhưng bây giờ chúng ta hình dung những chiếc bình như “các ngày trong một năm” và những quả bóng như “các ngày sinh”. Giả sử các ngày sinh là $(Y_1, \dots, Y_n)$, trong đó $0 \le Y_k < m$. Hãy sắp xếp chúng theo thứ tự không giảm $Y_{(1)} \le \cdots \le Y_{(n)}$; sau đó định nghĩa $n$ “khoảng cách” (spacings) $S_1 = Y_{(2)} - Y_{(1)}$, $\dots$, $S_{n-1} = Y_{(n)} - Y_{(n-1)}$, $S_n = Y_{(1)} + m - Y_{(n)}$; cuối cùng sắp xếp các khoảng cách theo thứ tự, $S_{(1)} \le \cdots \le S_{(n)}$. Gọi $R$ là số lượng các khoảng cách bằng nhau, cụ thể là số lượng các chỉ số $j$ sao cho $1 < j \le n$ và $S_{(j)} = S_{(j-1)}$. Khi $m = 2^{25}$ và $n = 512$, chúng ta cần phải có
$$\begin{array}{rcccc}
R = & 0 & 1 & 2 & \text{từ 3 trở lên} \\[2pt]
\text{với xác suất} & .368801577 & .369035243 & .183471182 & .078691997
\end{array}$$
(Số lượng trung bình các khoảng cách bằng nhau đối với cách chọn $m$ và $n$ này phải xấp xỉ bằng $1$.) Hãy lặp lại phép kiểm định $1000$ lần, chẳng hạn, và thực hiện một kiểm định khi bình phương với $3$ bậc tự do để so sánh các giá trị $R$ thực nghiệm với phân phối đúng; điều này sẽ cho biết liệu bộ sinh có tạo ra các khoảng cách ngày sinh ngẫu nhiên một cách hợp lý hay không. Các bài tập 28–30 phát triển lý thuyết đằng sau phép kiểm định này cùng các công thức cho các giá trị khác của $m$ và $n$.

<!-- [Vol. 2 | Book Page 72 | PDF Page 84] -->

Một phép kiểm định khoảng cách ngày sinh như vậy là quan trọng chủ yếu bởi sự kiện đáng chú ý là các bộ sinh Fibonacci trễ (lagged Fibonacci generators) liên tục *thất bại* trước nó, mặc dù chúng vượt qua các phép kiểm định truyền thống khác khá đẹp đẽ. [Những ví dụ đầy kịch tính về các thất bại như vậy đã được Marsaglia, Zaman, và Tsang báo cáo trong *Stat. and Prob. Letters* **8** (1990), 35–39.] Xét chẳng hạn dãy
$$X_n = (X_{n-24} + X_{n-55}) \bmod m$$
của phương trình 3.2.2–(7). Các số của dãy này thỏa mãn
$$X_n + X_{n-86} \equiv X_{n-24} + X_{n-31} \pmod m$$
bởi vì cả hai vế đều đồng dư với $X_{n-24} + X_{n-55} + X_{n-86}$. Do đó hai cặp hiệu số là bằng nhau:
$$X_n - X_{n-24} \equiv X_{n-31} - X_{n-86},$$
và
$$X_n - X_{n-31} \equiv X_{n-24} - X_{n-86}.$$
Bất cứ khi nào $X_n$ khá gần với $X_{n-24}$ hoặc $X_{n-31}$ (như nó cần phải thế trong một dãy thực sự ngẫu nhiên), hiệu số đó có cơ hội cao xuất hiện ở hai trong số các khoảng cách. Vì vậy chúng ta nhận được nhiều trường hợp bằng nhau hơn một cách đáng kể — thông thường trung bình là $R \approx 2$, chứ không phải $1$. Nhưng nếu chúng ta khấu trừ khỏi $R$ bất kỳ khoảng cách bằng nhau nào nảy sinh từ đồng dư thức đã nêu, thì thống kê thu được $R'$ thường vượt qua kiểm định ngày sinh. (Một cách để tránh thất bại là loại bỏ một số phần tử nhất định của dãy, chẳng hạn chỉ sử dụng $X_0, X_2, X_4, \dots$ làm các số ngẫu nhiên; khi đó chúng ta không bao giờ lấy đủ cả bốn phần tử của tập hợp $\{X_n, X_{n-24}, X_{n-31}, X_{n-86}\}$, và các khoảng cách ngày sinh không còn là vấn đề nữa. Một cách thậm chí còn tốt hơn để tránh vấn đề này là loại bỏ các lô số liên tiếp, như Lüscher đã gợi ý; xem Mục 3.2.2.) Những nhận xét tương tự cũng áp dụng cho các bộ sinh trừ-có-mượn (subtract-with-borrow) và cộng-có-nhớ (add-with-carry) của bài tập 3.2.1.1–14.

**K. Kiểm định tương quan nối tiếp (Serial correlation test).** Chúng ta cũng có thể tính đại lượng thống kê sau đây:
$$C = \frac{n(U_0 U_1 + U_1 U_2 + \cdots + U_{n-2}U_{n-1} + U_{n-1}U_0) - (U_0 + U_1 + \cdots + U_{n-1})^2}{n(U_0^2 + U_1^2 + \cdots + U_{n-1}^2) - (U_0 + U_1 + \cdots + U_{n-1})^2}. \tag{23}$$
Đây là “hệ số tương quan nối tiếp” (serial correlation coefficient), một độ đo mức độ phụ thuộc của $U_{j+1}$ vào $U_j$.

Các hệ số tương quan xuất hiện thường xuyên trong công tác thống kê. Nếu chúng ta có $n$ đại lượng $U_0, U_1, \dots, U_{n-1}$ và $n$ đại lượng khác $V_0, V_1, \dots, V_{n-1}$, hệ số tương quan giữa chúng được định nghĩa là
$$C = \frac{n\sum (U_j V_j) - \bigl(\sum U_j\bigr)\bigl(\sum V_j\bigr)}{\sqrt{\Bigl(n\sum U_j^2 - \bigl(\sum U_j\bigr)^2\Bigr)\Bigl(n\sum V_j^2 - \bigl(\sum V_j\bigr)^2\Bigr)}}. \tag{24}$$
Tất cả các phép lấy tổng trong công thức này đều được thực hiện trên phạm vi $0 \le j < n$; phương trình (23) là trường hợp đặc biệt $V_j = U_{(j+1) \bmod n}$. Mẫu số của (24) bằng không khi $U_0 = U_1 = \cdots = U_{n-1}$ hoặc $V_0 = V_1 = \cdots = V_{n-1}$; chúng ta loại trừ trường hợp đó ra khỏi cuộc thảo luận.

<!-- [Vol. 2 | Book Page 73 | PDF Page 85] -->

Một hệ số tương quan luôn nằm giữa $-1$ và $+1$. Khi nó bằng không hoặc rất nhỏ, nó chỉ ra rằng các đại lượng $U_j$ và $V_j$ (nói một cách tương đối) là độc lập với nhau, trong khi giá trị $\pm 1$ chỉ ra sự phụ thuộc tuyến tính hoàn toàn. Trên thực tế, $V_j = \alpha \pm \beta U_j$ với mọi $j$ trong trường hợp sau, với các hằng số $\alpha$ và $\beta$ nào đó. (Xem bài tập 17.)

Do đó người ta mong muốn có $C$ trong phương trình (23) gần bằng không. Trên thực tế, bởi vì $U_0 U_1$ không hoàn toàn độc lập với $U_1 U_2$, hệ số tương quan nối tiếp không được kỳ vọng là bằng không *một cách chính xác*. (Xem bài tập 18.) Một giá trị “tốt” của $C$ sẽ nằm giữa $\mu_n - 2\sigma_n$ và $\mu_n + 2\sigma_n$, trong đó
$$\mu_n = \frac{-1}{n - 1}, \qquad \sigma_n^2 = \frac{n^2}{(n - 1)^2(n - 2)}, \qquad n > 2. \tag{25}$$
Chúng ta kỳ vọng $C$ nằm giữa các giới hạn này khoảng $95$ phần trăm số lần.

Công thức cho $\sigma_n^2$ trong (25) là một cận trên, có hiệu lực đối với các tương quan nối tiếp giữa các biến ngẫu nhiên độc lập từ một phân phối tùy ý. Khi các phần tử $U$ có phân phối đều, phương sai thực sự thu được bằng cách trừ đi $\frac{24}{5}n^{-2} + O(n^{-7/3}\log n)$. (Xem bài tập 20.)

Thay vì chỉ đơn thuần tính hệ số tương quan giữa các quan sát $(U_0, U_1, \dots, U_{n-1})$ và các phần tử kế tiếp ngay sau chúng $(U_1, \dots, U_{n-1}, U_0)$, chúng ta cũng có thể tính nó giữa $(U_0, U_1, \dots, U_{n-1})$ và bất kỳ dãy dịch chuyển vòng quanh nào $(U_q, \dots, U_{n-1}, U_0, \dots, U_{q-1})$; các tương quan vòng quanh cần phải nhỏ với $0 < q < n$. Một phép tính trực tiếp phương trình (24) cho mọi $q$ sẽ đòi hỏi khoảng $n^2$ phép nhân, nhưng thực ra có thể tính tất cả các tương quan chỉ trong $O(n\log n)$ bước bằng cách sử dụng “biến đổi Fourier nhanh” (fast Fourier transforms). (Xem Mục 4.6.4; xem thêm L. P. Schmid, *CACM* **8** (1965), 115.)

**L. Các kiểm định trên dãy con (Tests on subsequences).** Các chương trình bên ngoài thường gọi các số ngẫu nhiên theo từng lô. Ví dụ, nếu một chương trình làm việc với ba biến ngẫu nhiên $X$, $Y$, và $Z$, nó có thể liên tục gọi việc sinh ba số ngẫu nhiên cùng một lúc. Trong các ứng dụng như vậy, điều quan trọng là các dãy con bao gồm cứ mỗi số hạng *thứ ba* của dãy ban đầu phải là ngẫu nhiên. Nếu chương trình đòi hỏi $q$ số cùng một lúc, các dãy
$$U_0, U_q, U_{2q}, \dots; \quad U_1, U_{q+1}, U_{2q+1}, \dots; \quad \dots; \quad U_{q-1}, U_{2q-1}, U_{3q-1}, \dots$$
đều có thể lần lượt được đưa qua các phép kiểm định đã mô tả ở trên dành cho dãy ban đầu $U_0$, $U_1$, $U_2$, $\dots\,$.

Kinh nghiệm với các dãy đồng dư tuyến tính đã chỉ ra rằng các dãy dẫn xuất này hiếm khi, nếu có bao giờ, hành xử kém ngẫu nhiên hơn dãy ban đầu, trừ khi $q$ có một ước số chung lớn với độ dài chu kỳ. Chẳng hạn, trên một máy tính nhị phân với $m$ bằng kích thước từ máy, một phép kiểm định các dãy con ứng với $q = 8$ sẽ có xu hướng cho tính ngẫu nhiên kém nhất trong tất cả các $q < 16$; và trên một máy tính thập phân, $q = 10$ mang lại các dãy con có khả năng cao nhất là không đạt yêu cầu. (Điều này có thể được giải thích phần nào dựa trên cơ sở tiềm lực, bởi vì những giá trị như vậy của $q$ sẽ có xu hướng làm giảm tiềm lực. Bài tập 3.2.1.2–20 cung cấp một lời giải thích chi tiết hơn.)

<!-- [Vol. 2 | Book Page 74 | PDF Page 86] -->

**M. Nhận xét lịch sử và thảo luận thêm (Historical remarks and further discussion).** Các kiểm định thống kê đã nảy sinh một cách tự nhiên trong quá trình các nhà khoa học nỗ lực “chứng minh” hoặc “bác bỏ” các giả thuyết về những dữ liệu quan sát được khác nhau. Những bài báo đầu tiên được biết đến nhiều nhất bàn về việc kiểm định tính ngẫu nhiên của các con số được tạo ra một cách nhân tạo là hai bài viết của M. G. Kendall và B. Babington-Smith trên tạp chí *Journal of the Royal Statistical Society* **101** (1938), 147–166, và trong phụ trương của tạp chí đó, **6** (1939), 51–61. Những bài báo đó quan tâm đến việc kiểm định các chữ số ngẫu nhiên giữa $0$ và $9$, hơn là các số thực ngẫu nhiên; vì mục đích này, các tác giả đã thảo luận về kiểm định tần số, kiểm định nối tiếp, kiểm định khoảng trống, và kiểm định poker, mặc dù họ đã áp dụng sai kiểm định nối tiếp. Kendall và Babington-Smith cũng đã sử dụng một biến thể của kiểm định người sưu tầm phiếu; phương pháp được mô tả trong mục này được R. E. Greenwood giới thiệu trong *Math. Comp.* **9** (1955), 1–5.

Kiểm định mạch có một lịch sử khá thú vị. Ban đầu, các phép kiểm định được thực hiện trên các mạch tăng và giảm cùng một lúc: Một mạch tăng sẽ được nối tiếp bởi một mạch giảm, sau đó là một mạch tăng khác, v.v. Hãy lưu ý rằng kiểm định mạch và kiểm định hoán vị không phụ thuộc vào phân phối đều của các phần tử $U$, mà chỉ phụ thuộc vào sự kiện là $U_i = U_j$ xảy ra với xác suất bằng không khi $i \ne j$; do đó các phép kiểm định này có thể được áp dụng cho nhiều loại dãy ngẫu nhiên. Kiểm định mạch ở dạng sơ khai được khởi xướng bởi J. Bienaymé [*Comptes Rendus Acad. Sci.* Paris **81** (1875), 417–423]. Khoảng sáu mươi năm sau, W. O. Kermack và A. G. McKendrick đã công bố hai bài báo chuyên sâu về chủ đề này (*Proc. Royal Society Edinburgh* **57** (1937), 228–240, 332–376]; để lấy ví dụ, họ phát biểu rằng lượng mưa ở Edinburgh trong khoảng thời gian từ năm 1785 đến năm 1930 là “hoàn toàn mang tính chất ngẫu nhiên” xét theo kiểm định mạch (mặc dù họ chỉ khảo sát kỳ vọng và độ lệch chuẩn của độ dài các mạch). Một số người khác đã bắt đầu sử dụng phép kiểm định này, nhưng mãi đến năm 1944 việc sử dụng phương pháp khi bình phương kết hợp với phép kiểm định này mới được chỉ ra là không chính xác. Một bài báo của H. Levene và J. Wolfowitz trong *Annals Math. Stat.* **15** (1944), 58–69, đã giới thiệu kiểm định mạch đúng đắn (cho các mạch tăng và giảm xen kẽ nhau) và thảo luận về những ngụy biện trong các cách dùng sai trước đó của phép kiểm định ấy. Các phép kiểm định riêng biệt cho các mạch tăng và các mạch giảm, như được đề xuất trong chính văn ở trên, phù hợp hơn với ứng dụng máy tính, vì vậy chúng ta đã không đưa ra các công thức phức tạp hơn cho trường hợp tăng-giảm-xen-kẽ. Xem bài báo tổng quan của D. E. Barton và C. L. Mallows, *Annals Math. Stat.* **36** (1965), 236–260.

Trong tất cả các phép kiểm định mà chúng ta đã thảo luận, kiểm định tần số và kiểm định tương quan nối tiếp dường như là yếu nhất, theo nghĩa là hầu như mọi bộ sinh số ngẫu nhiên đều vượt qua chúng. Cơ sở lý thuyết cho điểm yếu của các phép kiểm định này được thảo luận ngắn gọn trong Mục 3.5 (xem bài tập 3.5–26). Mặt khác, kiểm định mạch lại khá mạnh: Kết quả của các bài tập 3.3.3–23 và 24 gợi ý rằng các bộ sinh đồng dư tuyến tính có xu hướng có các mạch hơi dài hơn bình thường nếu thừa số nhân không đủ lớn, vì vậy kiểm định mạch của bài tập 14 chắc chắn là rất đáng được khuyến nghị.

Kiểm định va chạm cũng rất được khuyến nghị, bởi vì nó đã được thiết kế đặc biệt để phát hiện những khiếm khuyết của nhiều bộ sinh kém cỏi vốn không may lại trở nên phổ biến rộng rãi. Dựa trên các ý tưởng của H. Delgas Christiansen [Inst. Math. Stat. and Oper. Res., Tech. Univ. Denmark (October 1975), chưa công bố], phép

<!-- [Vol. 2 | Book Page 75 | PDF Page 87] -->

kiểm định này là phép kiểm định đầu tiên được phát triển sau sự ra đời của máy tính; nó được nhắm cụ thể tới việc sử dụng trên máy tính, và không phù hợp để tính tay.

Độc giả có lẽ đang tự hỏi, *“Tại sao lại có nhiều phép kiểm định đến vậy?”* Người ta từng nói rằng thời gian máy tính dành cho việc kiểm định các số ngẫu nhiên còn nhiều hơn cả thời gian sử dụng chúng trong các ứng dụng! Điều này không đúng, mặc dù đúng là người ta có thể đi quá đà trong việc kiểm định.

Sự cần thiết của việc thực hiện nhiều phép kiểm định đã được ghi nhận bằng rất nhiều tư liệu. Chẳng hạn, người ta đã phát hiện ra rằng một số con số được sinh bởi một biến thể của phương pháp bình phương ở giữa (middle-square method) đã vượt qua kiểm định tần số, kiểm định khoảng trống, và kiểm định poker, thế nhưng lại trượt thẳng cẳng ở kiểm định nối tiếp. Các dãy đồng dư tuyến tính với thừa số nhân nhỏ đã được biết là vượt qua nhiều phép kiểm định, nhưng lại thất bại ở kiểm định mạch bởi vì có quá ít mạch có độ dài bằng một. Kiểm định cực đại của $t$ cũng đã được sử dụng để vạch trần một số bộ sinh tồi mà ở các mặt khác dường như hoạt động khá đàng hoàng. Một bộ sinh trừ-có-mượn thất bại ở kiểm định khoảng trống khi độ dài khoảng trống cực đại vượt quá độ trễ lớn nhất; xem Vattulainen, Kankaala, Saarinen, và Ala-Nissila, *Computer Physics Communications* **86** (1995), 209–226, nơi nhiều phép kiểm định khác cũng được báo cáo. Các bộ sinh Fibonacci trễ, vốn về mặt lý thuyết được đảm bảo là có các bit có trọng số thấp nhất phân phối đều, vẫn thất bại trước một số biến thể đơn giản của kiểm định phân phối đều $1$-bit (xem các bài tập 31 và 35, cùng 3.6–14).

Có lẽ lý do chính của việc thực hiện kiểm định sâu rộng trên các bộ sinh số ngẫu nhiên là vì những người sử dụng sai bộ sinh số ngẫu nhiên của Ông X sẽ hầu như chẳng bao giờ chịu thừa nhận rằng chương trình của họ có lỗi: Họ sẽ đổ lỗi cho bộ sinh, cho đến khi Ông X có thể *chứng minh* cho họ thấy rằng các con số của ông là đủ ngẫu nhiên. Mặt khác, nếu nguồn số ngẫu nhiên chỉ phục vụ cho nhu cầu cá nhân của Ông X, ông có thể quyết định chẳng bận tâm đến việc kiểm định chúng, bởi vì các kỹ thuật được khuyến nghị trong chương này có xác suất cao là sẽ thỏa đáng.

Khi máy tính trở nên nhanh hơn, ngày càng có nhiều số ngẫu nhiên được tiêu thụ hơn bao giờ hết, và các bộ sinh số ngẫu nhiên từng một thời là thỏa đáng nay không còn đủ tốt cho các ứng dụng tinh vi trong vật lý, tổ hợp, hình học ngẫu nhiên, v.v. Do đó George Marsaglia đã giới thiệu một số *phép kiểm định nghiêm ngặt* (stringent tests), vượt xa các phương pháp cổ điển như kiểm định khoảng trống và kiểm định poker, nhằm đáp ứng những thách thức mới. Ví dụ, ông đã tìm thấy rằng dãy $X_{n+1} = (62605X_n + 113218009) \bmod 2^{29}$ có một độ chệch đáng chú ý trong thí nghiệm sau đây: Sinh $2^{21}$ số ngẫu nhiên $X_n$ và trích ra $10$ bit đầu của chúng $Y_n = \lfloor X_n / 2^{19} \rfloor$. Đếm xem có bao nhiêu cặp trong số $2^{20}$ cặp khả dĩ $(y, y')$ gồm các số $10$-bit *không* xuất hiện trong số $(Y_1, Y_2), (Y_2, Y_3), \dots, (Y_{2^{21}-1}, Y_{2^{21}})$. Đáng lẽ phải có khoảng $141909.33$ cặp bị khuyết, với độ lệch chuẩn $\approx 290.46$ (xem bài tập 34). Thế nhưng sáu lần thử liên tiếp, bắt đầu với $X_1 = 1234567$, đều tạo ra các số đếm thấp hơn từ $1.5$ đến $3.5$ độ lệch chuẩn. Phân phối hơi quá “phẳng” để có thể là ngẫu nhiên — có lẽ bởi vì $2^{21}$ số là một phần đáng kể, $1/256$, của toàn bộ chu kỳ. Một bộ sinh tương tự với thừa số nhân $69069$ và modulo $2^{30}$ đã tỏ ra tốt hơn. Marsaglia và Zaman gọi thủ tục này là “kiểm định con khỉ” (monkey test), bởi vì nó đếm số lượng các tổ hợp hai ký tự mà một con khỉ sẽ bỏ sót sau khi gõ ngẫu nhiên trên một bàn phím có $1024$ phím; xem *Computers and Math.* **26**, 9 (November 1993), 1–10, để biết phân tích về một số kiểm định con khỉ.

<!-- [Vol. 2 | Book Page 76 | PDF Page 88] -->

### BÀI TẬP (EXERCISES)

**1.** [*10*] Tại sao kiểm định nối tiếp được mô tả trong phần B lại nên được áp dụng cho $(Y_0, Y_1)$, $(Y_2, Y_3)$, $\dots$, $(Y_{2n-2}, Y_{2n-1})$ thay vì cho $(Y_0, Y_1)$, $(Y_1, Y_2)$, $\dots$, $(Y_{n-1}, Y_n)$?

**2.** [*10*] Hãy phát biểu một cách thích hợp để tổng quát hóa kiểm định nối tiếp cho các bộ ba, bộ bốn, v.v., thay vì các cặp.

▶ **3.** [*M20*] Trung bình cần phải khảo sát bao nhiêu phần tử $U$ trong kiểm định khoảng trống (Thuật toán G) trước khi tìm thấy $n$ khoảng trống, giả sử rằng dãy là ngẫu nhiên? Độ lệch chuẩn của đại lượng này là bao nhiêu?

**4.** [*M12*] Chứng minh rằng các xác suất trong (4) là chính xác đối với kiểm định khoảng trống.

**5.** [*M23*] Kiểm định khoảng trống “cổ điển” được Kendall và Babington-Smith sử dụng coi các số $U_0, U_1, \dots, U_{N-1}$ là một dãy vòng quanh với $U_{N+j}$ được đồng nhất với $U_j$. Ở đây $N$ là một số lượng cố định các phần tử $U$ sẽ phải chịu phép kiểm định. Nếu $n$ số trong các số $U_0, \dots, U_{N-1}$ rơi vào phạm vi $\alpha \le U_j < \beta$, sẽ có $n$ khoảng trống trong dãy vòng quanh đó. Gọi $Z_r$ là số lượng các khoảng trống có độ dài $r$, với $0 \le r < t$, và gọi $Z_t$ là số lượng các khoảng trống có độ dài $\ge t$; hãy chứng minh rằng đại lượng $V = \sum_{0 \le r \le t} (Z_r - np_r)^2/np_r$ sẽ có phân phối khi bình phương với $t$ bậc tự do, tại giới hạn khi $N$ tiến ra vô cùng, trong đó $p_r$ được cho trong phương trình (4).

**6.** [*40*] (H. Geiringer.) Một phép đếm tần số của $2000$ chữ số thập phân đầu tiên trong biểu diễn của $e = 2.71828\dots$ đã cho một giá trị $\chi^2$ bằng $1.06$, chỉ ra rằng tần số thực tế của các chữ số $0, 1, \dots, 9$ là quá gần với các giá trị kỳ vọng của chúng nên không thể được coi là phân phối ngẫu nhiên. (Trên thực tế, $\chi^2 \ge 1.15$ với xác suất $99.9$ phần trăm.) Cùng phép kiểm định đó khi áp dụng cho $10{,}000$ chữ số đầu tiên của $e$ lại cho giá trị hợp lý $\chi^2 = 8.61$; nhưng sự kiện là $2000$ chữ số đầu tiên được phân phối quá đồng đều vẫn gây ngạc nhiên. Hiện tượng tương tự có xảy ra trong biểu diễn của $e$ ở các cơ số khác hay không? [Xem *AMM* **72** (1965), 483–500.]

**7.** [*08*] Áp dụng thủ tục kiểm định người sưu tầm phiếu (Thuật toán C), với $d = 3$ và $n = 7$, cho dãy $1101221022120202001212201010201121$. Bảy dãy con đó có độ dài bằng bao nhiêu?

▶ **8.** [*M22*] Trung bình cần phải khảo sát bao nhiêu phần tử $U$ trong kiểm định người sưu tầm phiếu trước khi tìm thấy $n$ bộ đầy đủ bằng Thuật toán C, giả sử rằng dãy là ngẫu nhiên? Độ lệch chuẩn là bao nhiêu? [*Gợi ý:* Xem phương trình 1.2.9–(28).]

**9.** [*M21*] Tổng quát hóa kiểm định người sưu tầm phiếu sao cho việc tìm kiếm dừng lại ngay khi tìm thấy $w$ giá trị phân biệt, trong đó $w$ là một số nguyên dương cố định nhỏ hơn hoặc bằng $d$. Những xác suất nào cần được sử dụng để thay cho (6)?

**10.** [*M23*] Giải bài tập 8 cho kiểm định người sưu tầm phiếu tổng quát hơn được mô tả trong bài tập 9.

**11.** [*00*] Các “mạch tăng” trong một hoán vị cụ thể được hiển thị trong (9); các “mạch giảm” trong hoán vị đó là gì?

**12.** [*20*] Cho $U_0, U_1, \dots, U_{n-1}$ là $n$ số phân biệt. Hãy viết một thuật toán xác định độ dài của tất cả các mạch tăng trong dãy. Khi thuật toán của bạn kết thúc, $\texttt{COUNT}[r]$ phải là số lượng các mạch có độ dài $r$, với $1 \le r \le 5$, và $\texttt{COUNT}[6]$ phải là số lượng các mạch có độ dài từ $6$ trở lên.

**13.** [*M23*] Chứng minh rằng (16) là số lượng các hoán vị của $p + q + 1$ phần tử phân biệt có khuôn mẫu (15).

<!-- [Vol. 2 | Book Page 77 | PDF Page 89] -->

▶ **14.** [*M15*] Nếu chúng ta “vứt bỏ” phần tử đứng ngay sau một mạch, sao cho khi $X_j$ lớn hơn $X_{j+1}$ chúng ta bắt đầu mạch tiếp theo tại $X_{j+2}$, thì độ dài của các mạch là độc lập với nhau, và một kiểm định khi bình phương đơn giản có thể được sử dụng (thay vì phương pháp phức tạp kinh khủng được thiết lập trong chính văn). Các xác suất độ dài mạch thích hợp cho kiểm định mạch đơn giản này là gì?

**15.** [*M10*] Trong kiểm định cực đại của $t$, tại sao $V_0^t, V_1^t, \dots, V_{n-1}^t$ lại được cho là có phân phối đều giữa không và một?

▶ **16.** [*15*] Anh J. H. Quick (một sinh viên) muốn thực hiện kiểm định cực đại của $t$ cho vài giá trị khác nhau của $t$.
- a) Đặt $Z_{jt} = \max(U_j, U_{j+1}, \dots, U_{j+t-1})$, anh ấy đã tìm ra một cách khéo léo để đi từ dãy $Z_{0(t-1)}, Z_{1(t-1)}, \dots$, sang dãy $Z_{0t}, Z_{1t}, \dots$, sử dụng rất ít thời gian và bộ nhớ. Ý tưởng sáng suốt của anh ấy là gì?
- b) Anh ấy quyết định sửa đổi phương pháp cực đại của $t$ sao cho quan sát thứ $j$ sẽ là $\max(U_j, \dots, U_{j+t-1})$; nói cách khác, anh ấy lấy $V_j = Z_{jt}$ thay vì $V_j = Z_{(tj)t}$ như chính văn đã nêu. Anh ấy lập luận rằng *tất cả* các $Z$ đều phải có cùng phân phối, vì vậy phép kiểm định sẽ còn mạnh hơn nữa nếu mỗi $Z_{jt}$, $0 \le j < n$, đều được sử dụng thay vì chỉ lấy cứ mỗi phần tử thứ $t$. Nhưng khi anh ấy thử một kiểm định phân phối đều khi bình phương trên các giá trị của $V_j^t$, anh ấy lại nhận được các giá trị cực kỳ cao của thống kê $V$, và chúng thậm chí còn cao hơn nữa khi $t$ tăng lên. Tại sao điều này lại xảy ra?

**17.** [*M25*] Cho trước các số bất kỳ $U_0, \dots, U_{n-1}, V_0, \dots, V_{n-1}$, gọi các giá trị trung bình của chúng là
$$\bar{u} = \frac{1}{n} \sum_{0 \le k < n} U_k, \qquad \bar{v} = \frac{1}{n} \sum_{0 \le k < n} V_k.$$
- a) Đặt $U_k' = U_k - \bar{u}$, $V_k' = V_k - \bar{v}$. Chứng minh rằng hệ số tương quan $C$ được cho trong phương trình (24) bằng
$$\sum_{0 \le k < n} U_k' V_k' \Bigg/ \sqrt{\sum_{0 \le k < n} U_k'^2} \sqrt{\sum_{0 \le k < n} V_k'^2}.$$
- b) Đặt $C = N/D$, trong đó $N$ và $D$ ký hiệu tử số và mẫu số của biểu thức trong phần (a). Chứng minh rằng $N^2 \le D^2$, do đó $-1 \le C \le 1$; và thu thập một công thức cho hiệu số $D^2 - N^2$. [*Gợi ý:* Xem bài tập 1.2.3–30.]
- c) Nếu $C = \pm 1$, chứng minh rằng $\alpha U_k + \beta V_k = \tau$, $0 \le k < n$, với các hằng số $\alpha$, $\beta$, và $\tau$ nào đó, không đồng thời bằng không.

**18.** [*M20*] (a) Chứng minh rằng nếu $n = 2$, hệ số tương quan nối tiếp (23) luôn luôn bằng $-1$ (trừ khi mẫu số bằng không). (b) Tương tự, chứng minh rằng khi $n = 3$, hệ số tương quan nối tiếp luôn luôn bằng $-\frac{1}{2}$. (c) Chứng minh rằng mẫu số trong (23) bằng không khi và chỉ khi $U_0 = U_1 = \cdots = U_{n-1}$.

**19.** [*M30*] (J. P. Butler.) Cho $U_0, \dots, U_{n-1}$ là các biến ngẫu nhiên độc lập có cùng phân phối. Chứng minh rằng giá trị kỳ vọng của hệ số tương quan nối tiếp (23), tính trung bình trên tất cả các trường hợp có mẫu số khác không, là $-1/(n - 1)$.

**20.** [*HM41*] Tiếp tục bài tập trước, hãy chứng minh rằng phương sai của (23) bằng $n^2/(n - 1)^2(n - 2) - n^3\,\text{E}\bigl((U_0 - U_1)^4/D^2\bigr)/2(n - 2)$, trong đó $D$ là mẫu số của (23) và $\text{E}$ ký hiệu giá trị kỳ vọng trên tất cả các trường hợp có $D \ne 0$. Giá trị tiệm cận của $\text{E}\bigl((U_0 - U_1)^4/D^2\bigr)$ khi mỗi $U_j$ có phân phối đều là bao nhiêu?

**21.** [*19*] Giá trị nào của $f$ được tính bởi Thuật toán P nếu nó được đưa vào hoán vị $(1, 2, 9, 8, 5, 3, 6, 7, 0, 4)$?

<!-- [Vol. 2 | Book Page 78 | PDF Page 90] -->

**22.** [*18*] Đối với hoán vị nào của $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$ thì Thuật toán P sẽ tạo ra giá trị $f = 1024$?

**23.** [*M22*] Cho $\langle Y_n \rangle$ và $\langle Y_n' \rangle$ là các dãy số nguyên có độ dài chu kỳ lần lượt là $\lambda$ và $\lambda'$, với $0 \le Y_n, Y_n' < d$; đồng thời đặt $Z_n = (Y_n + Y_{n+r}') \bmod d$, trong đó $r$ được chọn ngẫu nhiên giữa $0$ và $\lambda' - 1$. Chứng minh rằng $\langle Z_n \rangle$ vượt qua kiểm định nối tiếp $t$ chiều ít nhất cũng tốt bằng $\langle Y_n \rangle$, theo nghĩa sau đây: Gọi $P(x_1, \dots, x_t)$ và $Q(x_1, \dots, x_t)$ là các xác suất để bộ $t$ phần tử $(x_1, \dots, x_t)$ xuất hiện trong $\langle Y_n \rangle$ và $\langle Z_n \rangle$:
$$\begin{aligned}
P(x_1, \dots, x_t) &= \frac{1}{\lambda} \sum_{n=0}^{\lambda-1} \bigl[(Y_n, \dots, Y_{n+t-1}) = (x_1, \dots, x_t)\bigr]; \\
Q(x_1, \dots, x_t) &= \frac{1}{\lambda\lambda'} \sum_{n=0}^{\lambda-1} \sum_{r=0}^{\lambda'-1} \bigl[(Z_n, \dots, Z_{n+t-1}) = (x_1, \dots, x_t)\bigr].
\end{aligned}$$
Khi đó $\displaystyle \sum_{(x_1, \dots, x_t)} \bigl(Q(x_1, \dots, x_t) - d^{-t}\bigr)^2 \le \sum_{(x_1, \dots, x_t)} \bigl(P(x_1, \dots, x_t) - d^{-t}\bigr)^2$.

**24.** [*HM35*] (G. Marsaglia.) Chứng minh rằng kiểm định nối tiếp trên $n$ bộ $t$ phần tử gối lên nhau $(Y_1, Y_2, \dots, Y_t)$, $(Y_2, Y_3, \dots, Y_{t+1})$, $\dots$, $(Y_n, Y_1, \dots, Y_{t-1})$ có thể được tiến hành như sau: Với mỗi xâu $\alpha = a_1\dots a_m$ có $0 \le a_i < d$, gọi $N(\alpha)$ là số lần $\alpha$ xuất hiện như một xâu con của $Y_1 Y_2\dots Y_n Y_1\dots Y_{m-1}$, và gọi $P(\alpha) = P(a_1)\dots P(a_m)$ là xác suất để $\alpha$ xuất hiện tại bất kỳ vị trí cho trước nào; các chữ số riêng lẻ có thể xuất hiện với các xác suất khác nhau $P(0), P(1), \dots, P(d - 1)$. Hãy tính đại lượng thống kê
$$V = \frac{1}{n} \sum_{|\alpha| = t} \frac{N(\alpha)}{P(\alpha)} - \frac{1}{n} \sum_{|\alpha| = t - 1} \frac{N(\alpha)}{P(\alpha)}.$$
Khi đó $V$ sẽ có phân phối khi bình phương với $d^t - d^{t-1}$ bậc tự do khi $n$ lớn. [*Gợi ý:* Sử dụng bài tập 3.3.1–25.]

**25.** [*M46*] Tại sao $C_1^{-1}C_2 C_1^{-1} \approx -6C_1^{-1}$, khi $C_1$ và $C_2$ là các ma trận được định nghĩa sau (22)?

**26.** [*HM30*] Cho $U_1, U_2, \dots, U_n$ là các biến ngẫu nhiên phân phối đều độc lập trong $[0\,..\,1)$, và gọi $U_{(1)} \le U_{(2)} \le \cdots \le U_{(n)}$ là các giá trị của chúng sau khi sắp xếp; đồng thời định nghĩa các khoảng cách $S_1 = U_{(2)} - U_{(1)}$, $\dots$, $S_{n-1} = U_{(n)} - U_{(n-1)}$, $S_n = U_{(1)} + 1 - U_{(n)}$ và các khoảng cách đã sắp xếp $S_{(1)} \le \cdots \le S_{(n)}$ giống như trong kiểm định khoảng cách ngày sinh. Sẽ rất thuận tiện trong các phép tính dưới đây nếu sử dụng ký hiệu $x_+^n$ làm cách viết tắt cho biểu thức $x^n[x \ge 0]$.
- a) Cho trước các số thực bất kỳ $s_1, s_2, \dots, s_n$, hãy chứng minh rằng các bất đẳng thức đồng thời $S_1 \ge s_1, S_2 \ge s_2, \dots, S_n \ge s_n$ xảy ra với xác suất $(1 - s_1 - s_2 - \cdots - s_n)_+^{n-1}$.
- b) Hệ quả là khoảng cách nhỏ nhất $S_{(1)}$ sẽ $\le s$ với xác suất $1 - (1 - ns)_+^{n-1}$.
- c) Các hàm phân phối $F_k(s) = \Pr(S_{(k)} \le s)$, với $1 \le k \le n$, là gì?
- d) Hãy tính kỳ vọng và phương sai của mỗi $S_{(k)}$.

▶ **27.** [*HM26*] (*Các khoảng cách lặp — Iterated spacings.*) Theo ký hiệu của bài tập trước, hãy chứng minh rằng các số $S_1' = nS_{(1)}$, $S_2' = (n - 1)(S_{(2)} - S_{(1)})$, $\dots$, $S_n' = 1(S_{(n)} - S_{(n-1)})$ có cùng phân phối xác suất đồng thời như các khoảng cách ban đầu $S_1, \dots, S_n$ của $n$ biến ngẫu nhiên đều. Do đó chúng ta có thể sắp xếp chúng theo thứ tự, $S_{(1)}' \le \cdots \le S_{(n)}'$, và lặp lại phép biến đổi này để nhận được một tập hợp các khoảng cách ngẫu nhiên khác nữa $S_1'', \dots, S_n''$, v.v. Mỗi tập hợp khoảng cách liên tiếp $S_1^{(k)}, \dots, S_n^{(k)}$ có thể được đưa vào kiểm định Kolmogorov–Smirnov

<!-- [Vol. 2 | Book Page 79 | PDF Page 91] -->

bằng cách sử dụng
$$\begin{aligned}
K_{n-1}^+ &= \sqrt{n - 1} \max_{1 \le j < n} \left(\frac{j}{n - 1} - S_1^{(k)} - \cdots - S_j^{(k)}\right), \\
K_{n-1}^- &= \sqrt{n - 1} \max_{1 \le j < n} \left(S_1^{(k)} + \cdots + S_j^{(k)} - \frac{j - 1}{n - 1}\right).
\end{aligned}$$
Hãy khảo sát chi tiết phép biến đổi từ $(S_1, \dots, S_n)$ sang $(S_1', \dots, S_n')$ trong các trường hợp $n = 2$ và $n = 3$; giải thích tại sao việc tiếp tục lặp đi lặp lại quá trình này rốt cuộc sẽ bị đổ vỡ khi nó được áp dụng cho các con số sinh bởi máy tính có độ chính xác hữu hạn. (Một cách để so sánh các bộ sinh số ngẫu nhiên là xem chúng có thể tiếp tục sống sót qua một phép thử tra tấn như vậy trong bao lâu.)

**28.** [*M26*] Gọi $b_{nrs}(m)$ là số lượng các bộ $n$ phần tử $(y_1, \dots, y_n)$ với $0 \le y_j < m$ có đúng $r$ khoảng cách bằng nhau và $s$ khoảng cách bằng không. Như vậy, xác suất để $R = r$ trong kiểm định khoảng cách ngày sinh là $\sum_{s=0}^{r+1} b_{nrs}(m)/m^n$. Đồng thời gọi $p_n(m)$ là số các phân hoạch của $m$ thành nhiều nhất $n$ phần (bài tập 5.1.1–15). (a) Hãy biểu diễn $b_{n00}(m)$ thông qua các phân hoạch. [*Gợi ý:* Xét các trường hợp với $m$ và $n$ nhỏ.] (b) Chứng minh rằng có một hệ thức đơn giản giữa $b_{nrs}(m)$ và $b_{(n-s)(r+1-s)0}(m)$ khi $s > 0$. (c) Suy ra một công thức tường minh cho xác suất để không có các khoảng cách nào bằng nhau.

**29.** [*M35*] Tiếp tục bài tập 28, hãy tìm các biểu thức đơn giản cho các hàm sinh $b_{nr}(z) = \sum_{m \ge 0} b_{nr0}(m)z^m/m$, khi $r = 0, 1$, và $2$.

**30.** [*HM41*] Tiếp tục các bài tập trước, hãy chứng minh rằng nếu $m = n^3/\alpha$ ta có
$$p_n(m) = \frac{m^{n-1}e^{\alpha/4}}{n!\,(n - 1)!}\left(1 - \frac{13\alpha^2}{288n} + \frac{169\alpha^4 + 2016\alpha^3 - 1728\alpha^2 - 41472\alpha}{165888n^2} + O(n^{-3})\right)$$
với $\alpha$ cố định khi $n \to \infty$. Tìm một công thức tương tự cho $q_n(m)$, số các phân hoạch của $m$ thành $n$ phần nguyên dương *phân biệt*. Suy ra các xác suất tiệm cận để kiểm định khoảng cách ngày sinh tìm thấy $R$ bằng $0$, $1$, và $2$, chính xác đến $O(1/n)$.

▶ **31.** [*M21*] Hệ thức truy hồi $Y_n = (Y_{n-24} + Y_{n-55}) \bmod 2$, vốn mô tả các bit có trọng số thấp nhất của bộ sinh Fibonacci trễ 3.2.2–(7) cũng như các bit có trọng số thấp thứ nhì của 3.2.2–($7'$), được biết là có độ dài chu kỳ $2^{55} - 1$; do đó mọi mẫu bit khác không khả dĩ $(Y_n, Y_{n+1}, \dots, Y_{n+54})$ đều xuất hiện thường xuyên ngang nhau. Tuy nhiên, hãy chứng minh rằng nếu chúng ta sinh $79$ bit ngẫu nhiên liên tiếp $Y_n, \dots, Y_{n+78}$ bắt đầu tại một điểm ngẫu nhiên trong chu kỳ, xác suất là hơn $51\%$ để có nhiều bit 1 hơn bit 0. Nếu chúng ta sử dụng các bit như vậy để định nghĩa một “bước đi ngẫu nhiên” (random walk) di chuyển sang phải khi bit bằng $1$ và sang trái khi bit bằng $0$, chúng ta sẽ kết thúc ở bên phải điểm xuất phát của mình nhiều hơn đáng kể so với một nửa số lần. [*Gợi ý:* Tìm hàm sinh $\sum_{k=0}^{79} \Pr(Y_n + \cdots + Y_{n+78} = k)\,z^k$.]

**32.** [*M20*] Đúng hay sai: Nếu $X$ và $Y$ là các biến ngẫu nhiên độc lập, có cùng phân phối với kỳ vọng bằng $0$, và nếu chúng có nhiều khả năng nhận giá trị dương hơn là âm, thì $X + Y$ có nhiều khả năng nhận giá trị dương hơn là âm.

**33.** [*HM32*] Tìm giá trị tiệm cận của xác suất để $k + l$ bit liên tiếp được sinh bởi hệ thức truy hồi $Y_n = (Y_{n-l} + Y_{n-k}) \bmod 2$ có nhiều bit 1 hơn bit 0, khi $k > 2l$ và độ dài chu kỳ của hệ thức truy hồi này là $2^k - 1$, giả sử rằng $k$ lớn.

**34.** [*HM29*] Giải thích cách ước lượng kỳ vọng và phương sai của số lượng các tổ hợp hai chữ cái không xuất hiện liên tiếp nhau trong một xâu ngẫu nhiên có độ dài $n$ trên một bảng chữ cái gồm $m$ chữ cái. Giả sử rằng $m$ lớn và $n \approx 2m^2$.

▶ **35.** [*HM32*] (J. H. Lindholm, 1968.) Giả sử chúng ta sinh các bit ngẫu nhiên $\langle Y_n \rangle$ bằng cách sử dụng hệ thức truy hồi
$$Y_n = (a_1 Y_{n-1} + a_2 Y_{n-2} + \cdots + a_k Y_{n-k}) \bmod 2,$$

<!-- [Vol. 2 | Book Page 80 | PDF Page 92] -->

với một cách chọn $a_1, \dots, a_k$ nào đó sao cho độ dài chu kỳ là $2^k - 1$; bắt đầu với $Y_0 = 1$ và $Y_1 = \cdots = Y_{k-1} = 0$. Đặt $Z_n = (-1)^{Y_n + 1} = 2Y_n - 1$ là một dấu ngẫu nhiên, và xét đại lượng thống kê $S_m = Z_n + Z_{n+1} + \cdots + Z_{n+m-1}$, trong đó $n$ là một điểm ngẫu nhiên trong chu kỳ.
- a) Chứng minh rằng $\text{E}\,S_m = m/N$, trong đó $N = 2^k - 1$.
- b) $\text{E}\,S_m^2$ bằng bao nhiêu? Giả sử rằng $m \le N$. *Gợi ý:* Xem bài tập 3.2.2–16.
- c) $\text{E}\,S_m$ và $\text{E}\,S_m^2$ sẽ bằng bao nhiêu nếu các $Z$ thực sự là ngẫu nhiên?
- d) Giả sử rằng $m \le N$, hãy chứng minh rằng $\text{E}\,S_m^3 = m^3/N - 6B(N + 1)/N$, trong đó
$$B = \sum_{0 < i < j < m} \bigl[(Y_{i+1}Y_{i+2}\dots Y_{i+k-1})_2 = (Y_{j+1}Y_{j+2}\dots Y_{j+k-1})_2\bigr](m - j).$$
- e) Tính giá trị của $B$ trong trường hợp đặc biệt được xét ở bài tập 31: $m = 79$ và $Y_n = (Y_{n-24} + Y_{n-55}) \bmod 2$.
