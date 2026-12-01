<!-- [Vol. 4A | Book Page 355 | PDF Page 372] -->
<a id="page-355"></a>

# 7.2.1.3. Sinh mọi tổ hợp

Toán học tổ hợp thường được mô tả là "nghiên cứu về các hoán vị, tổ hợp, v.v.", vì vậy bây giờ chúng ta chuyển sự chú ý sang các tổ hợp. Một *tổ hợp chập $t$ của $n$ phần tử*, thường được gọi đơn giản là một $t$-tổ hợp của $n$ phần tử, là một cách chọn một tập con kích thước $t$ từ một tập hợp cho trước có kích thước $n$. Chúng ta biết từ phương trình 1.2.6–(2) rằng có đúng $\binom{n}{t}$ cách để làm điều này; và chúng ta đã học trong Mục 3.4.2 cách chọn ngẫu nhiên các $t$-tổ hợp.

Việc chọn $t$ trong $n$ đối tượng tương đương với việc chọn $n - t$ phần tử không được chọn. Chúng ta sẽ nhấn mạnh tính đối xứng này bằng cách đặt
$$n = s + t \tag{1}$$
xuyên suốt thảo luận của chúng ta, và chúng ta sẽ thường gọi một $t$-tổ hợp của $n$ phần tử là một "$(s, t)$-tổ hợp". Như vậy, một $(s, t)$-tổ hợp là một cách chia nhỏ $s + t$ đối tượng thành hai tập hợp có kích thước $s$ và $t$.

> *Nếu tôi hỏi có bao nhiêu tổ hợp chập 21 có thể lấy ra từ 25,*
> *thì thực chất tôi đang hỏi có bao nhiêu tổ hợp chập 4 có thể lấy ra.*
> *Bởi vì có bấy nhiêu cách lấy 21 thì cũng có bấy nhiêu cách để lại 4.*
> — AUGUSTUS DE MORGAN, *An Essay on Probabilities* (1838)

Có hai cách chính để biểu diễn các $(s, t)$-tổ hợp: Chúng ta có thể liệt kê các phần tử $c_t \dots c_2 c_1$ đã được chọn, hoặc chúng ta có thể làm việc với các xâu nhị phân $a_{n-1} \dots a_1 a_0$ sao cho
$$a_{n-1} + \dots + a_1 + a_0 = t. \tag{2}$$
Biểu diễn dạng xâu có $s$ số $0$ và $t$ số $1$, tương ứng với các phần tử không được chọn hoặc được chọn. Biểu diễn dạng danh sách $c_t \dots c_2 c_1$ thường hoạt động tốt nhất nếu chúng ta cho các phần tử thuộc tập hợp $\{0, 1, \dots, n - 1\}$ và liệt kê chúng theo thứ tự *giảm dần*:
$$n > c_t > \dots > c_2 > c_1 \ge 0. \tag{3}$$
Ký hiệu nhị phân kết nối hai cách biểu diễn này một cách đẹp mắt, bởi vì danh sách các phần tử $c_t \dots c_2 c_1$ tương ứng với tổng
$$2^{c_t} + \dots + 2^{c_2} + 2^{c_1} = \sum_{k=0}^{n-1} a_k 2^k = (a_{n-1} \dots a_1 a_0)_2. \tag{4}$$

<!-- [Vol. 4A | Book Page 356 | PDF Page 373] -->
<a id="page-356"></a>

Tất nhiên chúng ta cũng có thể liệt kê các vị trí $b_s \dots b_2 b_1$ của các số $0$ trong $a_{n-1} \dots a_1 a_0$, trong đó
$$n > b_s > \dots > b_2 > b_1 \ge 0. \tag{5}$$

Các tổ hợp quan trọng không chỉ vì các tập con hiện diện ở khắp mọi nơi trong toán học mà còn vì chúng tương đương với nhiều cấu hình khác. Ví dụ, mỗi $(s, t)$-tổ hợp tương ứng với một tổ hợp chập $t$ của $s + 1$ phần tử *có lặp*, còn gọi là một *đa tổ hợp* (multicombination) của $s + 1$ phần tử, tức là một dãy các số nguyên $d_t \dots d_2 d_1$ với
$$s \ge d_t \ge \dots \ge d_2 \ge d_1 \ge 0. \tag{6}$$
Một lý do là $d_t \dots d_2 d_1$ thỏa mãn (6) khi và chỉ khi $c_t \dots c_2 c_1$ thỏa mãn (3), trong đó
$$c_t = d_t + t - 1, \quad \dots, \quad c_2 = d_2 + 1, \quad c_1 = d_1 \tag{7}$$
(xem bài tập 1.2.6–60). Và có một cách hữu ích khác để liên hệ các tổ hợp có lặp với các tổ hợp thông thường, được đề xuất bởi Solomon Golomb [*AMM* **75** (1968), 530–531], đó là định nghĩa
$$e_j = \begin{cases} c_j, & \text{nếu } c_j \le s; \\ e_{c_j - s}, & \text{nếu } c_j > s. \end{cases} \tag{8}$$
Ở dạng này các số $e_t \dots e_1$ không nhất thiết xuất hiện theo thứ tự giảm dần, nhưng đa tập hợp $\{e_1, e_2, \dots, e_t\}$ bằng $\{c_1, c_2, \dots, c_t\}$ khi và chỉ khi $\{e_1, e_2, \dots, e_t\}$ là một tập hợp. (Xem Bảng 1 và bài tập 1.)

Một $(s, t)$-tổ hợp cũng tương đương với một *phân hoạch có thứ tự* (composition) của $n + 1$ thành $t + 1$ phần, cụ thể là một tổng có thứ tự
$$n + 1 = p_t + \dots + p_1 + p_0, \qquad \text{trong đó } p_t, \dots, p_1, p_0 \ge 1. \tag{9}$$
Mối liên hệ với (3) bây giờ là
$$p_t = n - c_t, \quad p_{t-1} = c_t - c_{t-1}, \quad \dots, \quad p_1 = c_2 - c_1, \quad p_0 = c_1 + 1. \tag{10}$$
Tương đương, nếu $q_j = p_j - 1$, ta có
$$s = q_t + \dots + q_1 + q_0, \qquad \text{trong đó } q_t, \dots, q_1, q_0 \ge 0, \tag{11}$$
một phân hoạch có thứ tự của $s$ thành $t + 1$ phần *không âm*, liên hệ với (6) bằng cách đặt
$$q_t = s - d_t, \quad q_{t-1} = d_t - d_{t-1}, \quad \dots, \quad q_1 = d_2 - d_1, \quad q_0 = d_1. \tag{12}$$

Hơn nữa, dễ thấy rằng một $(s, t)$-tổ hợp tương đương với một đường đi có độ dài $s + t$ từ góc này đến góc đối diện của một lưới $s \times t$, bởi vì một đường đi như vậy chứa $s$ bước dọc và $t$ bước ngang.

Như vậy, các tổ hợp có thể được nghiên cứu dưới ít nhất tám diện mạo khác nhau. Bảng 1 minh họa tất cả $\binom{6}{3} = 20$ khả năng trong trường hợp $s = t = 3$.

Những người anh em họ này của tổ hợp thoạt nhìn có vẻ khá rối rắm, nhưng hầu hết chúng có thể được hiểu trực tiếp từ biểu diễn nhị phân $a_{n-1} \dots a_1 a_0$. Chẳng hạn, hãy xét xâu bit "ngẫu nhiên"
$$a_{23} \dots a_1 a_0 = 011001001000011111101101, \tag{13}$$

<!-- [Vol. 4A | Book Page 357 | PDF Page 374] -->
<a id="page-357"></a>

**Bảng 1**
CÁC $(3, 3)$-TỔ HỢP VÀ CÁC DẠNG TƯƠNG ĐƯƠNG CỦA CHÚNG

![Bảng 1. Các (3,3)-tổ hợp và các dạng tương đương của chúng](../../assets/vol4a/v4a_p357_table_1_paths.png)

| $a_5 a_4 a_3 a_2 a_1 a_0$ | $b_3 b_2 b_1$ | $c_3 c_2 c_1$ | $d_3 d_2 d_1$ | $e_3 e_2 e_1$ | $p_3 p_2 p_1 p_0$ | $q_3 q_2 q_1 q_0$ | đường đi |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `000111` | `543` | `210` | `000` | `210` | `4111` | `3000` | $\uparrow\uparrow\uparrow\rightarrow\rightarrow\rightarrow$ |
| `001011` | `542` | `310` | `100` | `310` | `3211` | `2100` | $\uparrow\uparrow\rightarrow\uparrow\rightarrow\rightarrow$ |
| `001101` | `541` | `320` | `110` | `320` | `3121` | `2010` | $\uparrow\uparrow\rightarrow\rightarrow\uparrow\rightarrow$ |
| `001110` | `540` | `321` | `111` | `321` | `3112` | `2001` | $\uparrow\uparrow\rightarrow\rightarrow\rightarrow\uparrow$ |
| `010011` | `532` | `410` | `200` | `010` | `2311` | `1200` | $\uparrow\rightarrow\uparrow\uparrow\rightarrow\rightarrow$ |
| `010101` | `531` | `420` | `210` | `020` | `2221` | `1110` | $\uparrow\rightarrow\uparrow\rightarrow\uparrow\rightarrow$ |
| `010110` | `530` | `421` | `211` | `121` | `2212` | `1101` | $\uparrow\rightarrow\uparrow\rightarrow\rightarrow\uparrow$ |
| `011001` | `521` | `430` | `220` | `030` | `2131` | `1020` | $\uparrow\rightarrow\rightarrow\uparrow\uparrow\rightarrow$ |
| `011010` | `520` | `431` | `221` | `131` | `2122` | `1011` | $\uparrow\rightarrow\rightarrow\uparrow\rightarrow\uparrow$ |
| `011100` | `510` | `432` | `222` | `232` | `2113` | `1002` | $\uparrow\rightarrow\rightarrow\rightarrow\uparrow\uparrow$ |
| `100011` | `432` | `510` | `300` | `110` | `1411` | `0300` | $\rightarrow\uparrow\uparrow\uparrow\rightarrow\rightarrow$ |
| `100101` | `431` | `520` | `310` | `220` | `1321` | `0210` | $\rightarrow\uparrow\uparrow\rightarrow\uparrow\rightarrow$ |
| `100110` | `430` | `521` | `311` | `221` | `1312` | `0201` | $\rightarrow\uparrow\uparrow\rightarrow\rightarrow\uparrow$ |
| `101001` | `421` | `530` | `320` | `330` | `1231` | `0120` | $\rightarrow\uparrow\rightarrow\uparrow\uparrow\rightarrow$ |
| `101010` | `420` | `531` | `321` | `331` | `1222` | `0111` | $\rightarrow\uparrow\rightarrow\uparrow\rightarrow\uparrow$ |
| `101100` | `410` | `532` | `322` | `332` | `1213` | `0102` | $\rightarrow\uparrow\rightarrow\rightarrow\uparrow\uparrow$ |
| `110001` | `321` | `540` | `330` | `000` | `1141` | `0030` | $\rightarrow\rightarrow\uparrow\uparrow\uparrow\rightarrow$ |
| `110010` | `320` | `541` | `331` | `111` | `1132` | `0021` | $\rightarrow\rightarrow\uparrow\uparrow\rightarrow\uparrow$ |
| `110100` | `310` | `542` | `332` | `222` | `1123` | `0012` | $\rightarrow\rightarrow\uparrow\rightarrow\uparrow\uparrow$ |
| `111000` | `210` | `543` | `333` | `333` | `1114` | `0003` | $\rightarrow\rightarrow\rightarrow\uparrow\uparrow\uparrow$ |

có $s = 11$ số $0$ và $t = 13$ số $1$, do đó $n = 24$. Tổ hợp đối ngẫu $b_s \dots b_1$ liệt kê các vị trí của các số $0$, cụ thể là
$$23\ 20\ 19\ 17\ 16\ 14\ 13\ 12\ 11\ 4\ 1,$$
bởi vì vị trí ngoài cùng bên trái là $n - 1$ và vị trí ngoài cùng bên phải là $0$. Tổ hợp gốc $c_t \dots c_1$ liệt kê các vị trí của các số $1$, cụ thể là
$$22\ 21\ 18\ 15\ 10\ 9\ 8\ 7\ 6\ 5\ 3\ 2\ 0.$$
Đa tổ hợp tương ứng $d_t \dots d_1$ liệt kê số lượng các số $0$ ở bên phải mỗi số $1$:
$$10\ 10\ 8\ 6\ 2\ 2\ 2\ 2\ 2\ 2\ 1\ 1\ 0.$$
Phân hoạch có thứ tự $p_t \dots p_0$ liệt kê khoảng cách giữa các số $1$ liên tiếp, nếu ta tưởng tượng có thêm các số $1$ ở bên trái và bên phải:
$$2\ 1\ 3\ 3\ 5\ 1\ 1\ 1\ 1\ 1\ 2\ 1\ 2\ 1.$$
Và phân hoạch có thứ tự không âm $q_t \dots q_0$ đếm xem có bao nhiêu số $0$ xuất hiện giữa các "cọc hàng rào" được biểu diễn bởi các số $1$:
$$1\ 0\ 2\ 2\ 4\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 1\ 0;$$
như vậy ta có
$$a_{n-1} \dots a_1 a_0 = 0^{q_t} 1 0^{q_{t-1}} 1 \dots 1 0^{q_1} 1 0^{q_0}. \tag{14}$$
Các đường đi trong Bảng 1 cũng có một cách giải thích đơn giản (xem bài tập 2).

<!-- [Vol. 4A | Book Page 358 | PDF Page 375] -->
<a id="page-358"></a>

**Sinh theo thứ tự từ điển.** Bảng 1 hiển thị các tổ hợp $a_{n-1} \dots a_1 a_0$ và $c_t \dots c_1$ theo thứ tự từ điển, đó cũng là thứ tự từ điển của $d_t \dots d_1$. Lưu ý rằng các tổ hợp đối ngẫu $b_s \dots b_1$ và các phân hoạch có thứ tự tương ứng $p_t \dots p_0$, $q_t \dots q_0$ khi đó xuất hiện theo thứ tự từ điển *ngược*.

Thứ tự từ điển thường gợi ý cách thuận tiện nhất để sinh các cấu hình tổ hợp. Thật vậy, Thuật toán 7.2.1.2L đã giải quyết bài toán cho các tổ hợp dưới dạng $a_{n-1} \dots a_1 a_0$, vì các $(s, t)$-tổ hợp ở dạng xâu bit cũng giống như các hoán vị của đa tập hợp $\{s \cdot 0, t \cdot 1\}$. Thuật toán đa năng đó có thể được tinh giản theo những cách hiển nhiên khi áp dụng cho trường hợp đặc biệt này. (Xem thêm bài tập 7.1.3–20, trình bày một chuỗi bảy phép toán thao tác bit đáng chú ý giúp chuyển đổi bất kỳ số nhị phân $(a_{n-1} \dots a_1 a_0)_2$ nào đã cho thành $t$-tổ hợp kế tiếp theo thứ tự từ điển, giả sử rằng $n$ không vượt quá độ dài từ máy tính.)

Tuy nhiên, hãy tập trung vào việc sinh các tổ hợp ở dạng chính thứ hai $c_t \dots c_2 c_1$, dạng liên quan trực tiếp hơn đến các cách mà tổ hợp thường được cần đến, và gọn hơn các xâu bit khi $t$ nhỏ so với $n$. Trước hết, chúng ta nên nhớ rằng một chuỗi các vòng lặp lồng nhau đơn giản sẽ làm tốt công việc khi $t$ rất nhỏ. Ví dụ, khi $t = 3$ thì các chỉ thị sau là đủ:
$$\begin{aligned}
&\text{Với } c_3 = 2, 3, \dots, n - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad \text{Với } c_2 = 1, 2, \dots, c_3 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\quad \text{Với } c_1 = 0, 1, \dots, c_2 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\quad\quad \text{Thăm tổ hợp } c_3 c_2 c_1.
\end{aligned} \tag{15}$$
(Xem tình huống tương tự trong 7.2.1.1–(3).)

Mặt khác, khi $t$ thay đổi hoặc không quá nhỏ, chúng ta có thể sinh các tổ hợp theo thứ tự từ điển bằng cách làm theo công thức tổng quát được thảo luận sau Thuật toán 7.2.1.2L, cụ thể là tìm phần tử cực phải $c_j$ có thể tăng lên được và sau đó đặt các phần tử tiếp theo $c_{j-1} \dots c_1$ về các giá trị nhỏ nhất có thể của chúng:

**Thuật toán L** (*Các tổ hợp theo thứ tự từ điển*). Thuật toán này sinh mọi $t$-tổ hợp $c_t \dots c_2 c_1$ của $n$ số $\{0, 1, \dots, n - 1\}$, cho trước $n \ge t \ge 0$. Các biến bổ sung $c_{t+1}$ và $c_{t+2}$ được sử dụng làm lính canh.
- **L1.** [Khởi tạo.] Đặt $c_j \leftarrow j - 1$ với $1 \le j \le t$; đồng thời đặt $c_{t+1} \leftarrow n$ và $c_{t+2} \leftarrow 0$.
- **L2.** [Thăm.] Thăm tổ hợp $c_t \dots c_2 c_1$.
- **L3.** [Tìm $j$.] Đặt $j \leftarrow 1$. Sau đó, chừng nào $c_j + 1 = c_{j+1}$, đặt $c_j \leftarrow j - 1$ và $j \leftarrow j + 1$; cuối cùng điều kiện $c_j + 1 \ne c_{j+1}$ sẽ xảy ra.
- **L4.** [Xong?] Kết thúc thuật toán nếu $j > t$.
- **L5.** [Tăng $c_j$.] Đặt $c_j \leftarrow c_j + 1$ và quay lại L2. $\blacksquare$

Thời gian chạy của thuật toán này không khó để phân tích. Bước L3 đặt $c_j \leftarrow j - 1$ ngay sau khi thăm một tổ hợp mà $c_{j+1} = c_1 + j$, và số lượng các tổ hợp như vậy là số nghiệm của hệ bất đẳng thức
$$n > c_t > \dots > c_{j+1} \ge j; \tag{16}$$

<!-- [Vol. 4A | Book Page 359 | PDF Page 376] -->
<a id="page-359"></a>

nhưng công thức này tương đương với một $(t - j)$-tổ hợp của $n - j$ đối tượng $\{n - 1, \dots, j\}$, nên phép gán $c_j \leftarrow j - 1$ xảy ra đúng $\binom{n-j}{t-j}$ lần. Lấy tổng với $1 \le j \le t$ cho chúng ta biết rằng vòng lặp ở bước L3 được thực hiện tổng cộng
$$\binom{n-1}{t-1} + \binom{n-2}{t-2} + \dots + \binom{n-t}{0} = \binom{n-1}{s} + \binom{n-2}{s} + \dots + \binom{s}{s} = \binom{n}{s+1} \tag{17}$$
lần, hay trung bình là
$$\binom{n}{s+1} \bigg/ \binom{n}{t} = \frac{n!}{(s+1)!\,(t-1)!} \bigg/ \frac{n!}{s!\,t!} = \frac{t}{s+1} \tag{18}$$
lần cho mỗi lần thăm. Tỷ số này nhỏ hơn $1$ khi $t \le s$, vì vậy Thuật toán L khá hiệu quả trong những trường hợp như vậy.

Nhưng đại lượng $t/(s + 1)$ có thể lớn đến mức đáng ngại khi $t$ gần $n$ và $s$ nhỏ. Thật vậy, Thuật toán L đôi khi đặt $c_j \leftarrow j - 1$ một cách không cần thiết, vào những lúc mà $c_j$ đã bằng $j - 1$ rồi. Xem xét kỹ hơn cho thấy chúng ta không phải lúc nào cũng cần tìm kiếm chỉ số $j$ cần thiết trong các bước L4 và L5, vì giá trị đúng của $j$ thường có thể được dự đoán từ các hành động vừa thực hiện. Ví dụ, sau khi chúng ta vừa tăng $c_4$ và đặt lại $c_3 c_2 c_1$ về các giá trị bắt đầu $210$ của chúng, tổ hợp tiếp theo chắc chắn sẽ làm tăng $c_3$. Những quan sát này dẫn đến một phiên bản tinh chỉnh của thuật toán:

**Thuật toán T** (*Các tổ hợp theo thứ tự từ điển*). Thuật toán này giống như Thuật toán L, nhưng nhanh hơn. Để thuận tiện, nó cũng giả sử rằng $t < n$.
- **T1.** [Khởi tạo.] Đặt $c_j \leftarrow j - 1$ với $1 \le j \le t$; sau đó đặt $c_{t+1} \leftarrow n$, $c_{t+2} \leftarrow 0$, và $j \leftarrow t$.
- **T2.** [Thăm.] (Tại thời điểm này $j$ là chỉ số nhỏ nhất sao cho $c_{j+1} > j$.) Thăm tổ hợp $c_t \dots c_2 c_1$. Sau đó, nếu $j > 0$, đặt $x \leftarrow j$ và chuyển đến bước T6.
- **T3.** [Trường hợp dễ?] Nếu $c_1 + 1 < c_2$, đặt $c_1 \leftarrow c_1 + 1$ và quay lại T2. Ngược lại đặt $j \leftarrow 2$.
- **T4.** [Tìm $j$.] Đặt $c_{j-1} \leftarrow j - 2$ và $x \leftarrow c_j + 1$. Nếu $x = c_{j+1}$, đặt $j \leftarrow j + 1$ và lặp lại bước T4.
- **T5.** [Xong?] Kết thúc thuật toán nếu $j > t$.
- **T6.** [Tăng $c_j$.] Đặt $c_j \leftarrow x$, $j \leftarrow j - 1$, và quay lại T2. $\blacksquare$

Bây giờ $j = 0$ ở bước T2 khi và chỉ khi $c_1 > 0$, vì vậy các phép gán ở bước T4 không bao giờ dư thừa. Bài tập 6 thực hiện việc phân tích đầy đủ Thuật toán T.

Lưu ý rằng tham số $n$ chỉ xuất hiện trong các bước khởi tạo L1 và T1, chứ không xuất hiện trong các phần chính của Thuật toán L và T. Do đó chúng ta có thể coi quá trình này là việc sinh $\binom{n}{t}$ tổ hợp đầu tiên của một danh sách *vô hạn* chỉ phụ thuộc vào $t$. Sự đơn giản hóa này nảy sinh vì danh sách các $t$-tổ hợp của $n + 1$ phần tử bắt đầu bằng danh sách của $n$ phần tử, theo quy ước của chúng ta; chúng ta đã sử dụng thứ tự từ điển trên các dãy giảm dần $c_t \dots c_1$ chính vì lý do này, thay vì làm việc với các dãy tăng dần $c_1 \dots c_t$.

Derrick Lehmer đã nhận thấy một tính chất thú vị khác của Thuật toán L và T [*Applied Combinatorial Mathematics*, biên tập bởi E. F. Beckenbach (1964), 27–30]:

<!-- [Vol. 4A | Book Page 360 | PDF Page 377] -->
<a id="page-360"></a>

**Định lý L.** *Tổ hợp $c_t \dots c_2 c_1$ được thăm sau khi đúng*
$$\binom{c_t}{t} + \dots + \binom{c_2}{2} + \binom{c_1}{1} \tag{19}$$
*tổ hợp khác đã được thăm.*

*Chứng minh.* Có $\binom{c_k}{k}$ tổ hợp $c'_t \dots c'_2 c'_1$ với $c'_j = c_j$ cho $t \ge j > k$ và $c'_k < c_k$, cụ thể là $c_t \dots c_{k+1}$ theo sau bởi các $k$-tổ hợp của $\{0, \dots, c_k - 1\}$. $\blacksquare$

Ví dụ, khi $t = 3$, các số
$$\binom{2}{3} + \binom{1}{2} + \binom{0}{1}, \quad \binom{3}{3} + \binom{1}{2} + \binom{0}{1}, \quad \binom{3}{3} + \binom{2}{2} + \binom{0}{1}, \quad \dots, \quad \binom{5}{3} + \binom{4}{2} + \binom{3}{1}$$
tương ứng với các tổ hợp $c_3 c_2 c_1$ trong Bảng 1 chỉ đơn giản chạy qua dãy $0$, $1$, $2$, $\dots$, $19$. Định lý L cho chúng ta một cách hay để hiểu *hệ thống số tổ hợp* (combinatorial number system) bậc $t$, hệ thống biểu diễn mỗi số nguyên không âm $N$ một cách duy nhất dưới dạng
$$N = \binom{n_t}{t} + \dots + \binom{n_2}{2} + \binom{n_1}{1}, \qquad n_t > \dots > n_2 > n_1 \ge 0. \tag{20}$$
[Xem Ernesto Pascal, *Giornale di Matematiche* **25** (1887), 45–49.]

**Cây nhị thức.** Họ các cây $T_n$ được định nghĩa bởi

![Phương trình (21): Định nghĩa các cây nhị thức T_n](../../assets/vol4a/v4a_p360_eq_21_binomial_tree.png)

$$T_0 = \circ, \qquad T_n = \text{gốc với các cây con } T_0, T_1, \dots, T_{n-1} \text{ trên các nhánh } 0, 1, \dots, n-1 \quad \text{với } n > 0, \tag{21}$$
nảy sinh trong một số ngữ cảnh quan trọng và làm sáng tỏ thêm việc sinh tổ hợp. Ví dụ, $T_4$ là

![Phương trình (22): Cây nhị thức T_4](../../assets/vol4a/v4a_p360_eq_22_binomial_tree_t4.png)

$$\tag{22}$$
và $T_5$, được vẽ nghệ thuật hơn, xuất hiện ở trang minh họa đầu sách (frontispiece) của Tập 1 trong bộ sách này.

Lưu ý rằng $T_n$ giống như $T_{n-1}$, ngoại trừ việc có thêm một bản sao của $T_{n-1}$; do đó $T_n$ có tổng cộng $2^n$ nút. Hơn nữa, số lượng nút ở mức $t$ là hệ số nhị thức $\binom{n}{t}$; sự kiện này giải thích cho cái tên "cây nhị thức". Thật vậy, dãy các nhãn gặp phải trên đường đi từ gốc đến mỗi nút ở mức $t$ xác định một tổ hợp $c_t \dots c_1$, và mọi tổ hợp xuất hiện theo thứ tự từ điển từ trái sang phải. Như vậy, Thuật toán L và T có thể được xem là các thủ tục để duyệt các nút ở mức $t$ của cây nhị thức $T_n$.

<!-- [Vol. 4A | Book Page 361 | PDF Page 378] -->
<a id="page-361"></a>

Cây nhị thức vô hạn $T_\infty$ thu được bằng cách cho $n \to \infty$ trong (21). Gốc của cây này có vô số nhánh, nhưng mọi nút ngoại trừ gốc tổng thể ở mức $0$ đều là gốc của một cây con nhị thức hữu hạn. Mọi $t$-tổ hợp có thể có đều xuất hiện theo thứ tự từ điển ở mức $t$ của $T_\infty$.

Hãy làm quen hơn với các cây nhị thức bằng cách xét mọi cách có thể để đóng gói một chiếc ba lô (rucksack). Chính xác hơn, giả sử chúng ta có $n$ món đồ chiếm lần lượt $w_{n-1}, \dots, w_1, w_0$ đơn vị sức chứa, trong đó
$$w_{n-1} \ge \dots \ge w_1 \ge w_0 \ge 0; \tag{23}$$
chúng ta muốn sinh mọi vectơ nhị phân $a_{n-1} \dots a_1 a_0$ sao cho
$$a \cdot w = a_{n-1} w_{n-1} + \dots + a_1 w_1 + a_0 w_0 \le N, \tag{24}$$
trong đó $N$ là tổng sức chứa của chiếc ba lô. Tương đương, chúng ta muốn tìm mọi tập con $C$ của $\{0, 1, \dots, n - 1\}$ sao cho $w(C) = \sum_{c \in C} w_c \le N$; các tập con như vậy sẽ được gọi là *khả thi* (feasible). Chúng ta sẽ viết một tập con khả thi dưới dạng $c_1 \dots c_t$, trong đó $c_1 > \dots > c_t \ge 0$, đánh số các chỉ số dưới khác với quy ước của (3) ở trên bởi vì $t$ thay đổi trong bài toán này.

Mỗi tập con khả thi tương ứng với một nút của $T_n$, và mục tiêu của chúng ta là thăm từng nút khả thi. Rõ ràng nút cha của mọi nút khả thi đều khả thi, và nút anh em bên trái (nếu có) cũng vậy; do đó một thủ tục khám phá cây đơn giản hoạt động tốt:

**Thuật toán F** (*Đóng gói ba lô*). Thuật toán này sinh mọi cách khả thi $c_1 \dots c_t$ để đóng gói một chiếc ba lô, cho trước $w_{n-1}, \dots, w_1, w_0$, và $N$. Ta đặt $\delta_j = w_j - w_{j-1}$ với $1 \le j < n$.
- **F1.** [Khởi tạo.] Đặt $t \leftarrow 0$, $c_0 \leftarrow n$, và $r \leftarrow N$.
- **F2.** [Thăm.] Thăm tổ hợp $c_1 \dots c_t$, tổ hợp này sử dụng $N - r$ đơn vị sức chứa.
- **F3.** [Thử thêm $w_0$.] Nếu $c_t > 0$ và $r \ge w_0$, đặt $t \leftarrow t + 1$, $c_t \leftarrow 0$, $r \leftarrow r - w_0$, và quay lại F2.
- **F4.** [Thử tăng $c_t$.] Kết thúc nếu $t = 0$. Ngược lại, nếu $c_{t-1} > c_t + 1$ và $r \ge \delta_{c_t+1}$, đặt $c_t \leftarrow c_t + 1$, $r \leftarrow r - \delta_{c_t}$, và quay lại F2.
- **F5.** [Loại bỏ $c_t$.] Đặt $r \leftarrow r + w_{c_t}$, $t \leftarrow t - 1$, và quay lại F4. $\blacksquare$

Lưu ý rằng thuật toán ngầm thăm các nút của $T_n$ theo thứ tự trước (preorder), bỏ qua các cây con không khả thi. Một phần tử $c > 0$ được đặt vào ba lô, nếu nó vừa chỗ, ngay sau khi thủ tục đã khám phá mọi khả năng sử dụng phần tử $c - 1$ thay vào chỗ của nó. Thời gian chạy tỷ lệ thuận với số lượng các tổ hợp khả thi được thăm (xem bài tập 20).

Nhân tiện, "bài toán cái túi" (knapsack problem) cổ điển của vận trù học thì khác: Nó yêu cầu tìm một tập con khả thi $C$ sao cho $v(C) = \sum_{c \in C} v(c)$ là lớn nhất, trong đó mỗi món đồ $c$ đã được gán một giá trị $v(c)$. Thuật toán F không phải là một cách đặc biệt tốt để giải bài toán đó, bởi vì nó thường xét đến những trường hợp có thể bị loại trừ. Ví dụ, nếu $C$ và $C'$ là các tập con của $\{1, \dots, n - 1\}$ với $w(C) \le w(C') \le N - w_0$ và $v(C) \ge v(C')$, Thuật toán F sẽ kiểm tra cả $C \cup 0$ lẫn $C' \cup 0$, nhưng tập con sau sẽ không bao giờ cải thiện được giá trị lớn nhất. Chúng ta sẽ xem xét các phương pháp cho bài toán cái túi cổ điển sau; Thuật toán F chỉ dành cho các tình huống khi *tất cả* các khả năng khả thi đều có tiềm năng liên quan.

<!-- [Vol. 4A | Book Page 362 | PDF Page 379] -->
<a id="page-362"></a>

**Mã Gray cho các tổ hợp.** Thay vì chỉ đơn thuần sinh mọi tổ hợp, chúng ta thường thích thăm chúng theo cách sao cho mỗi tổ hợp thu được bằng cách chỉ thực hiện một thay đổi nhỏ đối với tổ hợp liền trước nó.

![Minh họa hai căn phòng có cửa xoay](../../assets/vol4a/v4a_p362_revolving_door.png)

Ví dụ, chúng ta có thể yêu cầu cái mà Nijenhuis và Wilf đã gọi là "thuật toán cửa xoay" (revolving door algorithm): Hãy tưởng tượng hai căn phòng chứa lần lượt $s$ và $t$ người, với một cánh cửa xoay ở giữa chúng. Bất cứ khi nào một người đi vào phòng đối diện, một người khác lại đi ra. Liệu chúng ta có thể nghĩ ra một chuỗi các bước di chuyển sao cho mỗi $(s, t)$-tổ hợp xuất hiện đúng một lần không?

Câu trả lời là có, và trên thực tế tồn tại một số lượng khổng lồ các mẫu như vậy. Ví dụ, hóa ra là nếu chúng ta kiểm tra tất cả các xâu $n$-bit $a_{n-1} \dots a_1 a_0$ theo thứ tự quen thuộc của mã nhị phân Gray (Mục 7.2.1.1), nhưng chỉ chọn những xâu có đúng $s$ số $0$ và $t$ số $1$, thì các xâu thu được sẽ tạo thành một mã cửa xoay.

Đây là chứng minh: Mã nhị phân Gray được định nghĩa bởi hệ thức truy hồi $\Gamma_n = 0\Gamma_{n-1}, 1\Gamma_{n-1}^R$ của 7.2.1.1–(5), vì vậy dãy con $(s, t)$ của nó thỏa mãn hệ thức truy hồi
$$\Gamma_{st} = 0\Gamma_{(s-1)t},\ 1\Gamma_{s(t-1)}^R \tag{25}$$
khi $st > 0$. Ta cũng có $\Gamma_{s0} = 0^s$ và $\Gamma_{0t} = 1^t$. Do đó bằng quy nạp ta thấy rõ rằng $\Gamma_{st}$ bắt đầu bằng $0^s 1^t$ và kết thúc bằng $1 0^s 1^{t-1}$ khi $st > 0$. Bước chuyển tại dấu phẩy trong (25) là từ phần tử cuối cùng của $0\Gamma_{(s-1)t}$ đến phần tử cuối cùng của $1\Gamma_{s(t-1)}$, cụ thể là từ $0 1 0^{s-1} 1^{t-1} = 0 1 0^{s-1} 1 1^{t-2}$ đến $1 1 0^s 1^{t-2} = 1 1 0^{s-1} 0 1^{t-2}$ khi $t \ge 2$, và điều này thỏa mãn ràng buộc cửa xoay. Trường hợp $t = 1$ cũng nghiệm đúng. Ví dụ, $\Gamma_{33}$ được cho bởi các cột của
$$\begin{matrix}
000111 & 011010 & 110001 & 101010 \\
001101 & 011100 & 110010 & 101100 \\
001110 & 010101 & 110100 & 100101 \\
001011 & 010110 & 111000 & 100110 \\
011001 & 010011 & 101001 & 100011
\end{matrix} \tag{26}$$
và $\Gamma_{23}$ có thể được tìm thấy trong hai cột đầu tiên của mảng này. Thêm một vòng quay của cánh cửa nữa sẽ đưa phần tử cuối cùng về phần tử đầu tiên. [Những tính chất này của $\Gamma_{st}$ đã được phát hiện bởi J. E. Miller trong luận án Tiến sĩ của bà (Đại học Columbia, 1971), sau đó một cách độc lập bởi D. T. Tang và C. N. Liu, *IEEE Trans.* **C-22** (1973), 176–180. Một cài đặt không vòng lặp đã được trình bày bởi J. R. Bitner, G. Ehrlich, và E. M. Reingold, *CACM* **19** (1976), 517–521.]

Khi chúng ta chuyển đổi các xâu bit $a_5 a_4 a_3 a_2 a_1 a_0$ trong (26) sang các dạng danh sách chỉ số tương ứng $c_3 c_2 c_1$, một quy luật nổi bật trở nên rõ ràng:
$$\begin{matrix}
210 & 431 & 540 & 531 \\
320 & 432 & 541 & 532 \\
321 & 420 & 542 & 520 \\
310 & 421 & 543 & 521 \\
430 & 410 & 530 & 510
\end{matrix} \tag{27}$$
Các thành phần đầu tiên $c_3$ xuất hiện theo thứ tự không giảm; nhưng với mỗi giá trị cố định của $c_3$, các giá trị của $c_2$ xuất hiện theo thứ tự không *tăng*. Và với $c_3 c_2$ cố định, các giá trị của $c_1$ lại không giảm. Điều tương tự cũng đúng trong trường hợp tổng quát: *Mọi tổ hợp*

<!-- [Vol. 4A | Book Page 363 | PDF Page 380] -->
<a id="page-363"></a>

*$c_t \dots c_2 c_1$ xuất hiện theo thứ tự từ điển của*
$$(c_t, -c_{t-1}, c_{t-2}, \dots, (-1)^{t-1} c_1) \tag{28}$$
*trong mã Gray cửa xoay $\Gamma_{st}$.* Tính chất này suy ra bằng quy nạp, bởi vì (25) trở thành
$$\Gamma_{st} = \Gamma_{(s-1)t},\ (s + t - 1)\Gamma_{s(t-1)}^R \tag{29}$$
với $st > 0$ khi chúng ta sử dụng ký hiệu danh sách chỉ số thay vì ký hiệu xâu bit. Do đó dãy này có thể được sinh một cách hiệu quả bằng thuật toán sau đây của W. H. Payne [xem *ACM Trans. Math. Software* **5** (1979), 163–172]:

**Thuật toán R** (*Các tổ hợp cửa xoay*). Thuật toán này sinh mọi $t$-tổ hợp $c_t \dots c_2 c_1$ của $\{0, 1, \dots, n - 1\}$ theo thứ tự từ điển của dãy đan dấu (28), giả sử rằng $n > t > 1$. Bước R3 có hai biến thể, tùy thuộc vào việc $t$ chẵn hay lẻ.
- **R1.** [Khởi tạo.] Đặt $c_j \leftarrow j - 1$ với $t \ge j \ge 1$, và $c_{t+1} \leftarrow n$.
- **R2.** [Thăm.] Thăm tổ hợp $c_t \dots c_2 c_1$.
- **R3.** [Trường hợp dễ?] Nếu $t$ lẻ: Nếu $c_1 + 1 < c_2$, tăng $c_1$ thêm $1$ và quay lại R2, ngược lại đặt $j \leftarrow 2$ và chuyển đến R4. Nếu $t$ chẵn: Nếu $c_1 > 0$, giảm $c_1$ đi $1$ và quay lại R2, ngược lại đặt $j \leftarrow 2$ và chuyển đến R5.
- **R4.** [Thử giảm $c_j$.] (Tại thời điểm này $c_j = c_{j-1} + 1$.) Nếu $c_j \ge j$, đặt $c_j \leftarrow c_{j-1}$, $c_{j-1} \leftarrow j - 2$, và quay lại R2. Ngược lại tăng $j$ thêm $1$.
- **R5.** [Thử tăng $c_j$.] (Tại thời điểm này $c_{j-1} = j - 2$.) Nếu $c_j + 1 < c_{j+1}$, đặt $c_{j-1} \leftarrow c_j$, $c_j \leftarrow c_j + 1$, và quay lại R2. Ngược lại tăng $j$ thêm $1$, và chuyển đến R4 nếu $j \le t$. $\blacksquare$

Các bài tập 21–25 khám phá thêm các tính chất của dãy thú vị này. Một trong số đó là một kết quả song hành đẹp mắt với Định lý L: *Tổ hợp $c_t c_{t-1} \dots c_2 c_1$ được thăm bởi Thuật toán R sau khi đúng*
$$N = \binom{c_t+1}{t} - \binom{c_{t-1}+1}{t-1} + \dots + (-1)^t \binom{c_2+1}{2} - (-1)^t \binom{c_1+1}{1} - [t \text{ lẻ}] \tag{30}$$
*tổ hợp khác đã được thăm.* Chúng ta có thể gọi đây là biểu diễn của $N$ trong "hệ thống số tổ hợp đan dấu" bậc $t$; chẳng hạn, một hệ quả là mọi số nguyên dương đều có một biểu diễn duy nhất dưới dạng $N = \binom{a}{3} - \binom{b}{2} + \binom{c}{1}$ với $a > b > c > 0$. Thuật toán R cho chúng ta biết cách cộng $1$ vào $N$ trong hệ thống này.

Mặc dù các xâu của (26) và (27) không theo thứ tự từ điển, chúng là những ví dụ của một khái niệm tổng quát hơn được gọi là *thứ tự từ điển tổng quát* (genlex order), một cái tên được đặt bởi Timothy Walsh. Một dãy các xâu $\alpha_1, \dots, \alpha_N$ được gọi là theo thứ tự genlex khi mọi xâu có chung một tiền tố đều xuất hiện liên tiếp nhau. Ví dụ, tất cả các $3$-tổ hợp bắt đầu bằng $53$ đều xuất hiện cùng nhau trong (27).

Thứ tự genlex có nghĩa là các xâu có thể được sắp xếp trong một cấu trúc cây tiền tố (trie), như trong Hình 31 của Mục 6.3, nhưng với các nút con của mỗi nút được sắp thứ tự tùy ý. Khi một cây trie được duyệt theo bất kỳ thứ tự nào sao cho mỗi nút được thăm ngay trước hoặc ngay sau các nút hậu duệ của nó, tất cả các nút có chung một tiền tố — tức là tất cả các nút của

<!-- [Vol. 4A | Book Page 364 | PDF Page 381] -->
<a id="page-364"></a>

một cây trie con — đều xuất hiện liên tiếp nhau. Nguyên lý này tương ứng với các lược đồ sinh đệ quy, nên nó làm cho thứ tự genlex trở nên thuận tiện. Do đó, nhiều thuật toán chúng ta từng thấy để sinh các bộ $n$ phần tử đã tạo ra kết quả của chúng theo một phiên bản nào đó của thứ tự genlex; tương tự, phương pháp "thay đổi đơn giản" (Thuật toán 7.2.1.2P) thăm các hoán vị theo một thứ tự genlex của các bảng nghịch thế tương ứng.

Phương pháp cửa xoay của Thuật toán R là một thủ tục genlex chỉ thay đổi một phần tử của tổ hợp ở mỗi bước. Nhưng nó chưa hoàn toàn thỏa đáng, bởi vì nó thường xuyên phải thay đổi đồng thời hai trong số các chỉ số $c_j$, để bảo toàn điều kiện $c_t > \dots > c_2 > c_1$. Ví dụ, Thuật toán R đổi $210$ thành $320$, và (27) bao gồm chín bước di chuyển "giao cắt" (crossing) như vậy.

Nguồn gốc của khiếm khuyết này có thể được truy nguyên về chứng minh của chúng ta rằng (25) thỏa mãn tính chất cửa xoay: Chúng ta đã nhận xét rằng xâu $0 1 0^{s-1} 1 1^{t-2}$ được theo sau bởi $1 1 0^{s-1} 0 1^{t-2}$ khi $t \ge 2$. Do đó phép dựng đệ quy $\Gamma_{st}$ liên quan đến các bước chuyển có dạng $1 1 0^a 0 \leftrightarrow 0 1 0^a 1$, khi một xâu con như $11000$ được đổi thành $01001$ hoặc ngược lại; hai số $1$ băng qua nhau.

Một đường đi Gray cho các tổ hợp được gọi là *thuần nhất* (homogeneous) nếu nó chỉ thay đổi một trong các chỉ số $c_j$ ở mỗi bước. Một lược đồ thuần nhất được đặc trưng ở dạng xâu bit bởi việc chỉ có các bước chuyển dạng $1 0^a \leftrightarrow 0^a 1$ bên trong các xâu, với $a \ge 1$, khi chúng ta đi từ xâu này sang xâu tiếp theo. Với một lược đồ thuần nhất, chẳng hạn, chúng ta có thể chơi tất cả các hợp âm $t$ nốt trên một bàn phím $n$ nốt bằng cách mỗi lần chỉ di chuyển một ngón tay.

![Bàn tay đang chơi một hợp âm trên bàn phím](../../assets/vol4a/v4a_p364_hand_chord.png)

Một sửa đổi nhỏ của (25) mang lại một lược đồ genlex cho các $(s, t)$-tổ hợp vừa thuần nhất vừa dễ chịu. Ý tưởng cơ bản là xây dựng một dãy bắt đầu bằng $0^s 1^t$ và kết thúc bằng $1^t 0^s$, và phép đệ quy sau đây tự khắc gợi mở gần như ngay lập tức: Đặt $K_{s0} = 0^s$, $K_{0t} = 1^t$, $K_{s(-1)} = \emptyset$, và
$$K_{st} = 0K_{(s-1)t},\ 10K_{(s-1)(t-1)}^R,\ 11K_{s(t-2)} \quad \text{với } st > 0. \tag{31}$$
Tại các dấu phẩy của dãy này, ta có $0 1^t 0^{s-1}$ được theo sau bởi $1 0 1^{t-1} 0^{s-1}$, và $1 0^s 1^{t-1}$ được theo sau bởi $1 1 0^s 1^{t-2}$; cả hai bước chuyển này đều thuần nhất, mặc dù bước chuyển thứ hai đòi hỏi số $1$ phải nhảy qua $s$ số $0$. Các tổ hợp $K_{33}$ với $s = t = 3$ là
$$\begin{matrix}
000111 & 010101 & 101100 & 100011 \\
001011 & 010011 & 101001 & 110001 \\
001101 & 011001 & 101010 & 110010 \\
001110 & 011010 & 100110 & 110100 \\
010110 & 011100 & 100101 & 111000
\end{matrix} \tag{32}$$
ở dạng xâu bit, và các "mẫu ngón tay" tương ứng là
$$\begin{matrix}
210 & 420 & 532 & 510 \\
310 & 410 & 530 & 540 \\
320 & 430 & 531 & 541 \\
321 & 431 & 521 & 542 \\
421 & 432 & 520 & 543.
\end{matrix} \tag{33}$$

<!-- [Vol. 4A | Book Page 365 | PDF Page 382] -->
<a id="page-365"></a>

Khi một lược đồ thuần nhất cho các tổ hợp thông thường $c_t \dots c_1$ được chuyển đổi sang lược đồ tương ứng (6) cho các tổ hợp có lặp $d_t \dots d_1$, nó vẫn giữ được tính chất là chỉ có một trong các chỉ số $d_j$ thay đổi ở mỗi bước. Và khi nó được chuyển đổi sang các lược đồ tương ứng (9) hoặc (11) cho các phân hoạch có thứ tự $p_t \dots p_0$ hoặc $q_t \dots q_0$, chỉ có hai phần (kề nhau) thay đổi khi $c_j$ thay đổi.

**Các lược đồ gần hoàn hảo.** Nhưng chúng ta có thể làm tốt hơn thế nữa! Mọi $(s, t)$-tổ hợp đều có thể được sinh bởi một dãy các bước chuyển thuần nhất mạnh có dạng hoặc là $01 \leftrightarrow 10$ hoặc là $001 \leftrightarrow 100$. Nói cách khác, chúng ta có thể đòi hỏi rằng mỗi bước chỉ làm cho một chỉ số $c_j$ duy nhất thay đổi tối đa là $2$. Hãy gọi các lược đồ sinh như vậy là *gần hoàn hảo* (near-perfect).

Việc áp đặt những điều kiện mạnh như vậy thực ra lại giúp cho việc khám phá các lược đồ gần hoàn hảo trở nên khá dễ dàng, bởi vì có tương đối ít lựa chọn khả dĩ. Thật vậy, nếu chúng ta tự giới hạn trong các phương pháp genlex gần hoàn hảo trên các xâu $n$-bit, T. A. Jenkyns và D. McCarthy đã nhận thấy rằng mọi phương pháp như vậy đều có thể được đặc trưng hóa một cách dễ dàng [*Ars Combinatoria* **40** (1995), 153–159]:

**Định lý N.** *Nếu $st > 0$, có đúng $2s$ cách gần hoàn hảo để liệt kê mọi $(s, t)$-tổ hợp theo một thứ tự genlex. Thực tế, khi $1 \le a \le s$, có đúng một danh sách như vậy, $N_{sta}$, bắt đầu bằng $1^t 0^s$ và kết thúc bằng $0^a 1^t 0^{s-a}$; $s$ khả năng còn lại là các danh sách đảo ngược, $N_{sta}^R$.*

*Chứng minh.* Kết quả chắc chắn đúng khi $s = t = 1$; ngược lại ta dùng quy nạp theo $s + t$. Danh sách $N_{sta}$, nếu tồn tại, phải có dạng $1X_{s(t-1)}, 0Y_{(s-1)t}$ với các danh sách genlex gần hoàn hảo $X_{s(t-1)}$ và $Y_{(s-1)t}$ nào đó. Nếu $t = 1$, $X_{s(t-1)}$ là xâu đơn $0^s$; do đó $Y_{(s-1)t}$ phải là $N_{(s-1)1(a-1)}$ nếu $a > 1$, và nó phải là $N_{(s-1)11}^R$ nếu $a = 1$. Mặt khác nếu $t > 1$, điều kiện gần hoàn hảo kéo theo rằng xâu cuối cùng của $X_{s(t-1)}$ không thể bắt đầu bằng $1$; do đó $X_{s(t-1)} = N_{s(t-1)b}$ với $b$ nào đó. Nếu $a > 1$, $Y_{(s-1)t}$ phải là $N_{(s-1)t(a-1)}$, suy ra $b$ phải bằng $1$; tương tự, $b$ phải bằng $1$ nếu $s = 1$. Ngược lại ta có $a = 1 < s$, và điều này buộc $Y_{(s-1)t} = N_{(s-1)tc}^R$ với $c$ nào đó. Bước chuyển từ $1 0^b 1^{t-1} 0^{s-b}$ sang $0^{c+1} 1^t 0^{s-1-c}$ chỉ gần hoàn hảo nếu $c = 1$ và $b = 2$. $\blacksquare$

Chứng minh của Định lý N mang lại các công thức đệ quy sau đây khi $st > 0$:
$$N_{sta} = \begin{cases}
1N_{s(t-1)1},\ 0N_{(s-1)t(a-1)}, & \text{nếu } 1 < a \le s; \\
1N_{s(t-1)2},\ 0N_{(s-1)t1}^R, & \text{nếu } 1 = a < s; \\
1N_{1(t-1)1},\ 01^t, & \text{nếu } 1 = a = s.
\end{cases} \tag{34}$$
Ngoài ra, tất nhiên, $N_{s0a} = 0^s$.

Hãy đặt $A_{st} = N_{st1}$ và $B_{st} = N_{st2}$. Các danh sách gần hoàn hảo này, được phát hiện bởi Phillip J. Chase vào năm 1976, có hiệu ứng tổng thể là dịch chuyển một khối các số $1$ ngoài cùng bên trái sang phải tương ứng một hoặc hai vị trí, và chúng thỏa mãn các hệ thức đệ quy tương hỗ sau đây:
$$A_{st} = 1B_{s(t-1)},\ 0A_{(s-1)t}^R; \qquad\qquad B_{st} = 1A_{s(t-1)},\ 0A_{(s-1)t}. \tag{35}$$
"Để tiến một bước, hãy tiến hai bước, rồi lùi một bước; để tiến hai bước, hãy tiến một bước, rồi tiến thêm bước nữa." Các phương trình này

<!-- [Vol. 4A | Book Page 366 | PDF Page 383] -->
<a id="page-366"></a>

**Bảng 2**
CÁC DÃY CỦA CHASE CHO CÁC $(3, 3)$-TỔ HỢP

$$\begin{array}{cccc}
\multicolumn{4}{c}{A_{33} = \widehat{C}_{33}^R} \\
\hline
543 & 531 & 321 & 420 \\
541 & 530 & 320 & 421 \\
540 & 510 & 310 & 431 \\
542 & 520 & 210 & 430 \\
532 & 521 & 410 & 432 \\
\hline
\end{array}
\qquad\qquad
\begin{array}{cccc}
\multicolumn{4}{c}{B_{33} = C_{33}} \\
\hline
543 & 520 & 432 & 410 \\
542 & 510 & 430 & 210 \\
540 & 530 & 431 & 310 \\
541 & 531 & 421 & 320 \\
521 & 532 & 420 & 321 \\
\hline
\end{array}$$

đúng với mọi giá trị nguyên của $s$ và $t$, nếu ta định nghĩa $A_{st}$ và $B_{st}$ là $\emptyset$ khi $s$ hoặc $t$ âm, ngoại trừ việc $A_{00} = B_{00} = \epsilon$ (xâu rỗng). Như vậy $A_{st}$ thực sự tiến $\min(s, 1)$ bước, và $B_{st}$ thực sự tiến $\min(s, 2)$ bước. Ví dụ, Bảng 2 hiển thị các danh sách liên quan cho $s = t = 3$, sử dụng dạng danh sách chỉ số tương đương $c_3 c_2 c_1$ thay vì các xâu bit $a_5 a_4 a_3 a_2 a_1 a_0$.

Chase nhận thấy rằng việc cài đặt trên máy tính các dãy này trở nên đơn giản hơn nếu ta định nghĩa
$$C_{st} = \begin{cases}
A_{st}, & \text{nếu } s + t \text{ lẻ}; \\
B_{st}, & \text{nếu } s + t \text{ chẵn};
\end{cases}
\qquad\qquad
\widehat{C}_{st} = \begin{cases}
A_{st}^R, & \text{nếu } s + t \text{ chẵn}; \\
B_{st}^R, & \text{nếu } s + t \text{ lẻ}.
\end{cases} \tag{36}$$
[Xem *Congressus Numerantium* **69** (1989), 215–242.] Khi đó ta có
$$C_{st} = \begin{cases}
1C_{s(t-1)},\ 0\widehat{C}_{(s-1)t}, & \text{nếu } s + t \text{ lẻ}; \\
1C_{s(t-1)},\ 0C_{(s-1)t}, & \text{nếu } s + t \text{ chẵn};
\end{cases} \tag{37}$$
$$\widehat{C}_{st} = \begin{cases}
0C_{(s-1)t},\ 1\widehat{C}_{s(t-1)}, & \text{nếu } s + t \text{ chẵn}; \\
0\widehat{C}_{(s-1)t},\ 1\widehat{C}_{s(t-1)}, & \text{nếu } s + t \text{ lẻ}.
\end{cases} \tag{38}$$
Khi bit $a_j$ sẵn sàng thay đổi, chúng ta có thể biết mình đang ở đâu trong phép đệ quy bằng cách kiểm tra xem $j$ chẵn hay lẻ.

Thật vậy, dãy $C_{st}$ có thể được sinh bởi một thuật toán đơn giản đến bất ngờ, dựa trên những ý tưởng tổng quát áp dụng được cho *bất kỳ* lược đồ genlex nào. Hãy nói rằng bit $a_j$ là * tích cực* (active) trong một thuật toán genlex nếu nó phải thay đổi trước khi bất kỳ thứ gì ở bên trái nó bị biến đổi. (Nói cách khác, nút dành cho một bit tích cực trong cây trie tương ứng không phải là nút con ngoài cùng bên phải của nút cha của nó.) Giả sử chúng ta có một bảng phụ $w_n \dots w_1 w_0$, trong đó $w_j = 1$ khi và chỉ khi hoặc $a_j$ tích cực hoặc $j < r$, với $r$ là chỉ số dưới nhỏ nhất sao cho $a_r \ne a_0$; ta cũng đặt $w_n = 1$. Khi đó phương pháp sau đây sẽ tìm phần tử kế tiếp của $a_{n-1} \dots a_1 a_0$:
$$\begin{aligned}
&\text{Đặt } j \leftarrow r.\text{ Nếu } w_j = 0,\text{ đặt } w_j \leftarrow 1,\ j \leftarrow j + 1,\text{ và lặp lại cho đến khi} \\
&w_j = 1.\text{ Kết thúc nếu } j = n;\text{ ngược lại đặt } w_j \leftarrow 0.\text{ Đổi } a_j \\
&\text{thành } 1 - a_j,\text{ và thực hiện bất kỳ thay đổi nào khác đối với } a_{j-1} \dots a_0 \text{ và } r \\
&\text{áp dụng cho lược đồ genlex cụ thể đang được sử dụng.}
\end{aligned} \tag{39}$$
Vẻ đẹp của cách tiếp cận này đến từ thực tế là vòng lặp được đảm bảo có hiệu quả cao: Chúng ta có thể chứng minh rằng phép toán $j \leftarrow j + 1$ sẽ được thực hiện trung bình ít hơn một lần cho mỗi bước sinh (xem bài tập 36).

<!-- [Vol. 4A | Book Page 367 | PDF Page 384] -->
<a id="page-367"></a>

Bằng cách phân tích các bước chuyển xảy ra khi các bit thay đổi trong (37) và (38), chúng ta có thể dễ dàng hoàn thiện các chi tiết còn lại:

**Thuật toán C** (*Dãy của Chase*). Thuật toán này thăm mọi $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$, trong đó $n = s + t$, theo thứ tự gần hoàn hảo của dãy Chase $C_{st}$.
- **C1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ với $0 \le j < s$, $a_j \leftarrow 1$ với $s \le j < n$, và $w_j \leftarrow 1$ với $0 \le j \le n$. Nếu $s > 0$, đặt $r \leftarrow s$; ngược lại đặt $r \leftarrow t$.
- **C2.** [Thăm.] Thăm tổ hợp $a_{n-1} \dots a_1 a_0$.
- **C3.** [Tìm $j$ và rẽ nhánh.] Đặt $j \leftarrow r$. Chừng nào $w_j = 0$, đặt $w_j \leftarrow 1$ và $j \leftarrow j + 1$. Kết thúc nếu $j = n$; ngược lại đặt $w_j \leftarrow 0$ và thực hiện rẽ bốn nhánh: Chuyển đến C4 nếu $j$ lẻ và $a_j \ne 0$, đến C5 nếu $j$ chẵn và $a_j \ne 0$, đến C6 nếu $j$ chẵn và $a_j = 0$, đến C7 nếu $j$ lẻ và $a_j = 0$.
- **C4.** [Dịch phải một.] Đặt $a_{j-1} \leftarrow 1$, $a_j \leftarrow 0$. Nếu $r = j$ và $j > 1$, đặt $r \leftarrow j - 1$; ngược lại nếu $r = j - 1$ đặt $r \leftarrow j$. Quay lại C2.
- **C5.** [Dịch phải hai.] Nếu $a_{j-2} \ne 0$, chuyển đến C4. Ngược lại đặt $a_{j-2} \leftarrow 1$, $a_j \leftarrow 0$. Nếu $r = j$, đặt $r \leftarrow \max(j - 2, 1)$; ngược lại nếu $r = j - 2$, đặt $r \leftarrow j - 1$. Quay lại C2.
- **C6.** [Dịch trái một.] Đặt $a_j \leftarrow 1$, $a_{j-1} \leftarrow 0$. Nếu $r = j$ và $j > 1$, đặt $r \leftarrow j - 1$; ngược lại nếu $r = j - 1$ đặt $r \leftarrow j$. Quay lại C2.
- **C7.** [Dịch trái hai.] Nếu $a_{j-1} \ne 0$, chuyển đến C6. Ngược lại đặt $a_j \leftarrow 1$, $a_{j-2} \leftarrow 0$. Nếu $r = j - 2$, đặt $r \leftarrow j$; ngược lại nếu $r = j - 1$, đặt $r \leftarrow j - 2$. Quay lại C2. $\blacksquare$

**\*Phân tích dãy của Chase.** Những tính chất kỳ diệu của Thuật toán C thôi thúc việc khám phá sâu hơn, và một cái nhìn kỹ hơn hóa ra lại mang tính khai sáng rất cao. Cho một xâu bit $a_{n-1} \dots a_1 a_0$, hãy định nghĩa $a_n = 1$, $u_n = n \bmod 2$, và
$$u_j = (1 - u_{j+1})a_{j+1}, \quad v_j = (u_j + j) \bmod 2, \quad w_j = (v_j + a_j) \bmod 2, \tag{40}$$
với $n > j \ge 0$. Ví dụ, ta có thể có $n = 26$ và
$$\begin{aligned}
a_{25} \dots a_1 a_0 &= 11001001000011111101101010, \\
u_{25} \dots u_1 u_0 &= 10100100100001010100100101, \\
v_{25} \dots v_1 v_0 &= 00001110001011111110001111, \\
w_{25} \dots w_1 w_0 &= 11000111001000000011100101.
\end{aligned} \tag{41}$$
Với các định nghĩa này, chúng ta có thể chứng minh bằng quy nạp rằng $v_j = 0$ khi và chỉ khi bit $a_j$ đang được "điều khiển" bởi $C$ thay vì bởi $\widehat{C}$ trong các phép đệ quy (37)–(38) sinh ra $a_{n-1} \dots a_1 a_0$, ngoại trừ khi $a_j$ là một phần của mạch (run) cuối cùng gồm các số $0$ hoặc các số $1$ ở đầu bên phải. Do đó $w_j$ khớp với giá trị được tính bởi Thuật toán C tại thời điểm khi $a_{n-1} \dots a_1 a_0$ được thăm, với $r \le j < n$. Các công thức này có thể được sử dụng để xác định chính xác vị trí mà một tổ hợp đã cho xuất hiện trong dãy của Chase (xem bài tập 39).

Nếu chúng ta muốn làm việc với dạng danh sách chỉ số $c_t \dots c_2 c_1$ thay vì các xâu bit $a_{n-1} \dots a_1 a_0$, sẽ thuận tiện hơn nếu thay đổi ký hiệu một chút, viết

<!-- [Vol. 4A | Book Page 368 | PDF Page 385] -->
<a id="page-368"></a>

$C_t(n)$ cho $C_{st}$ và $\widehat{C}_t(n)$ cho $\widehat{C}_{st}$ khi $s + t = n$. Khi đó $C_0(n) = \widehat{C}_0(n) = \epsilon$, và các phép đệ quy với $t \ge 0$ có dạng
$$C_{t+1}(n+1) = \begin{cases}
nC_t(n),\ \widehat{C}_{t+1}(n), & \text{nếu } n \text{ chẵn}; \\
nC_t(n),\ C_{t+1}(n), & \text{nếu } n \text{ lẻ};
\end{cases} \tag{42}$$
$$\widehat{C}_{t+1}(n+1) = \begin{cases}
C_{t+1}(n),\ n\widehat{C}_t(n), & \text{nếu } n \text{ lẻ}; \\
\widehat{C}_{t+1}(n),\ n\widehat{C}_t(n), & \text{nếu } n \text{ chẵn}.
\end{cases} \tag{43}$$
Những phương trình mới này có thể được khai triển để cho chúng ta biết, chẳng hạn, rằng
$$\begin{aligned}
C_{t+1}(9) &= 8C_t(8),\ 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7); \\
C_{t+1}(8) &= 7C_t(7),\ 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5); \\
\widehat{C}_{t+1}(9) &= \phantom{8C_t(8),\ } 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7),\ 8\widehat{C}_t(8); \\
\widehat{C}_{t+1}(8) &= \phantom{8C_t(8),\ } 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7);
\end{aligned} \tag{44}$$
lưu ý rằng cùng một khuôn mẫu chiếm ưu thế trong cả bốn dãy. Ý nghĩa của "$\dots$" ở giữa phụ thuộc vào giá trị của $t$: Chúng ta chỉ đơn giản lược bỏ mọi số hạng $nC_t(n)$ và $n\widehat{C}_t(n)$ mà ở đó $n < t$.

Ngoại trừ các hiệu ứng biên ở ngay đầu hoặc cuối, tất cả các khai triển trong (44) đều dựa trên cấp số vô hạn
$$\dots,\ 10,\ 8,\ 6,\ 4,\ 2,\ 0,\ 1,\ 3,\ 5,\ 7,\ 9,\ \dots, \tag{45}$$
đây là một cách tự nhiên để sắp xếp các số nguyên không âm thành một dãy vô hạn hai đầu. Nếu chúng ta lược bỏ mọi số hạng của (45) nhỏ hơn $t$, với bất kỳ số nguyên $t \ge 0$ cho trước nào, các số hạng còn lại vẫn giữ được tính chất là các phần tử kề nhau hơn kém nhau $1$ hoặc $2$. Richard Stanley đã đề xuất cái tên *thứ tự endo* (endo-order) cho dãy này, bởi vì chúng ta có thể nhớ nó bằng cách nghĩ "số chẵn giảm dần, số lẻ $\dots$" (even numbers decreasing, odd $\dots$). (Lưu ý rằng nếu chúng ta chỉ giữ lại các số hạng nhỏ hơn $N$ và lấy phần bù đối với $N$, thứ tự endo sẽ trở thành thứ tự ống đàn đại phong cầm (organ-pipe order); xem bài tập 6.1–18.)

Chúng ta có thể lập trình trực tiếp các phép đệ quy của (42) và (43), nhưng sẽ rất thú vị nếu khử đệ quy chúng bằng cách sử dụng (44), qua đó thu được một thuật toán lặp tương tự như Thuật toán C. Kết quả chỉ cần $O(t)$ ô nhớ, và nó đặc biệt hiệu quả khi $t$ tương đối nhỏ so với $n$. Bài tập 45 chứa các chi tiết.

**\*Các hoán vị đa tập hợp gần hoàn hảo.** Các dãy của Chase dẫn dắt một cách tự nhiên đến một thuật toán giúp sinh các hoán vị của bất kỳ đa tập hợp mong muốn nào $\{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$ theo cách gần hoàn hảo, nghĩa là
- i) mỗi bước chuyển hoặc là $a_{j+1} a_j \leftrightarrow a_j a_{j+1}$ hoặc là $a_{j+1} a_j a_{j-1} \leftrightarrow a_{j-1} a_j a_{j+1}$;
- ii) các bước chuyển thuộc loại thứ hai có $a_j = \min(a_{j-1}, a_{j+1})$.

Thuật toán C cho chúng ta biết cách làm điều này khi $d = 1$, và chúng ta có thể mở rộng nó cho các giá trị lớn hơn của $d$ bằng phép dựng đệ quy sau đây [*CACM* **13** (1970), 368–369, 376]: Giả sử
$$\alpha_0,\ \alpha_1,\ \dots,\ \alpha_{N-1}$$

<!-- [Vol. 4A | Book Page 369 | PDF Page 386] -->
<a id="page-369"></a>

là một danh sách gần hoàn hảo bất kỳ của các hoán vị của $\{s_1 \cdot 1, \dots, s_d \cdot d\}$. Khi đó Thuật toán C, với $s = s_0$ và $t = s_1 + \dots + s_d$, cho chúng ta biết cách sinh một danh sách
$$\Lambda_j = \alpha_j 0^s,\ \dots,\ 0^a \alpha_j 0^{s-a} \tag{46}$$
trong đó mọi bước chuyển đều là $0x \leftrightarrow x0$ hoặc $00x \leftrightarrow x00$; mục cuối cùng có $a = 1$ hoặc $2$ số $0$ ở đầu, tùy thuộc vào $s$ và $t$. Do đó mọi bước chuyển của dãy
$$\Lambda_0,\ \Lambda_1^R,\ \Lambda_2,\ \dots,\ (\Lambda_{N-1} \text{ hoặc } \Lambda_{N-1}^R) \tag{47}$$
đều gần hoàn hảo; và danh sách này rõ ràng chứa tất cả các hoán vị.

Ví dụ, các hoán vị của $\{0, 0, 0, 1, 1, 2\}$ được sinh theo cách này là
$$\begin{matrix}
211000, & 210100, & 210001, & 210010, & 200110, & 200101, & 200011, & 201001, & 201010, & 201100, \\
021100, & 021001, & 021010, & 020110, & 020101, & 020011, & 000211, & 002011, & 002101, & 002110, \\
001120, & 001102, & 001012, & 000112, & 010012, & 010102, & 010120, & 011020, & 011002, & 011200, \\
101200, & 101020, & 101002, & 100012, & 100102, & 100120, & 110020, & 110002, & 110200, & 112000, \\
121000, & 120100, & 120001, & 120010, & 100210, & 100201, & 100021, & 102001, & 102010, & 102100, \\
012100, & 012001, & 012010, & 010210, & 010201, & 010021, & 000121, & 001021, & 001201, & 001210.
\end{matrix}$$

**\*Các lược đồ hoàn hảo.** Tại sao chúng ta lại phải bằng lòng với một bộ sinh gần hoàn hảo như $C_{st}$, thay vì đòi hỏi rằng mọi bước chuyển đều phải có dạng đơn giản nhất có thể là $01 \leftrightarrow 10$?

Một lý do là các lược đồ hoàn hảo không phải lúc nào cũng tồn tại. Ví dụ, chúng ta đã nhận xét trong 7.2.1.2–(2) rằng không có cách nào để sinh tất cả sáu hoán vị của $\{1, 1, 2, 2\}$ bằng các phép đổi chỗ kề nhau; do đó không có lược đồ hoàn hảo cho các $(2, 2)$-tổ hợp. Trên thực tế, cơ hội đạt được sự hoàn hảo của chúng ta chỉ vào khoảng $1$ trên $4$:

**Định lý P.** *Việc sinh mọi $(s, t)$-tổ hợp $a_{s+t-1} \dots a_1 a_0$ bằng các phép đổi chỗ kề nhau $01 \leftrightarrow 10$ là khả thi khi và chỉ khi $s \le 1$ hoặc $t \le 1$ hoặc $st$ là số lẻ.*

*Chứng minh.* Xét mọi hoán vị của đa tập hợp $\{s \cdot 0, t \cdot 1\}$. Chúng ta đã biết trong bài tập 5.1.2–16 rằng số lượng $m_k$ các hoán vị như vậy có $k$ nghịch thế là hệ số của $z^k$ trong hệ số $z$-nhị thức
$$\binom{s+t}{t}_z = \prod_{k=s+1}^{s+t} (1 + z + \dots + z^{k-1}) \bigg/ \prod_{k=1}^t (1 + z + \dots + z^{k-1}). \tag{48}$$
Mỗi phép đổi chỗ kề nhau làm thay đổi số nghịch thế một lượng $\pm 1$, nên một lược đồ sinh hoàn hảo chỉ khả thi nếu xấp xỉ một nửa trong số tất cả các hoán vị có một số lẻ các nghịch thế. Chính xác hơn, giá trị của $\binom{s+t}{t}_{-1} = m_0 - m_1 + m_2 - \dots$ phải bằng $0$ hoặc $\pm 1$. Nhưng bài tập 49 chỉ ra rằng
$$\binom{s+t}{t}_{-1} = \binom{\lfloor (s+t)/2 \rfloor}{\lfloor t/2 \rfloor}[st \text{ chẵn}], \tag{49}$$
và đại lượng này vượt quá $1$ trừ khi $s \le 1$ hoặc $t \le 1$ hoặc $st$ là số lẻ.

Ngược lại, các lược đồ hoàn hảo rất dễ dàng với $s \le 1$ hoặc $t \le 1$, và hóa ra chúng cũng khả thi bất cứ khi nào $st$ lẻ. Trường hợp không tầm thường đầu tiên xảy ra với $s = t = 3$, khi có bốn lời giải khác nhau về bản chất; lời giải đối xứng nhất trong số này là
$$\begin{gathered}
210\text{ --- }310\text{ --- }410\text{ --- }510\text{ --- }520\text{ --- }521\text{ --- }531\text{ --- }532\text{ --- }432\text{ --- }431\text{ --- } \\
\quad 421\text{ --- }321\text{ --- }320\text{ --- }420\text{ --- }430\text{ --- }530\text{ --- }540\text{ --- }541\text{ --- }542\text{ --- }543
\end{gathered} \tag{50}$$

<!-- [Vol. 4A | Book Page 370 | PDF Page 387] -->
<a id="page-370"></a>

(xem bài tập 51). Một số tác giả đã xây dựng các đường đi Hamilton trong đồ thị liên quan cho các số lẻ $s$ và $t$ tùy ý; ví dụ, phương pháp của Eades, Hickey, và Read [*JACM* **31** (1984), 19–29] tạo thành một bài tập thú vị về lập trình với các đồng thường trình (coroutines) đệ quy. Tuy nhiên, thật không may, không có phép dựng đã biết nào đủ đơn giản để mô tả trong một không gian ngắn, hoặc để cài đặt với hiệu quả hợp lý. Do đó các bộ sinh tổ hợp hoàn hảo vẫn chưa chứng tỏ được tầm quan trọng trong thực tế. $\blacksquare$

Tóm lại, chúng ta đã thấy rằng việc nghiên cứu các $(s, t)$-tổ hợp dẫn đến nhiều khuôn mẫu hấp dẫn, một số trong đó có tầm quan trọng thực tiễn to lớn và một số trong đó chỉ đơn thuần là thanh lịch và/hoặc đẹp mắt. Hình 46 minh họa các tùy chọn chính hiện có trong trường hợp $s = t = 5$, khi có $\binom{10}{5} = 252$ tổ hợp nảy sinh. Thứ tự từ điển (Thuật toán L), mã Gray cửa xoay (Thuật toán R), lược đồ thuần nhất $K_{55}$ của (31), và lược đồ gần hoàn hảo của Chase (Thuật toán C) được hiển thị trong các phần (a), (b), (c), và (d) của hình minh họa. Phần (e) hiển thị lược đồ gần hoàn hảo tiệm cận sự hoàn hảo nhất có thể trong khi vẫn giữ thứ tự genlex của mảng $c$ (xem bài tập 34), trong khi phần (f) là lược đồ hoàn hảo của Eades, Hickey, và Read. Cuối cùng, các Hình 46(g) và 46(h) là các danh sách tiến triển bằng cách quay vòng $a_j a_{j-1} \dots a_0 \leftarrow a_{j-1} \dots a_0 a_j$ hoặc bằng cách hoán đổi $a_j \leftrightarrow a_0$, tương tự như các Thuật toán 7.2.1.2C và 7.2.1.2E (xem các bài tập 55 và 56).

**\*Các tổ hợp của một đa tập hợp.** Nếu các đa tập hợp có thể có các hoán vị, thì chúng cũng có thể có các tổ hợp. Ví dụ, xét đa tập hợp $\{b, b, b, b, g, g, g, r, r, r, w, w\}$, biểu diễn một chiếc bao chứa bốn quả bóng màu xanh dương và ba quả màu xanh lá cây, ba quả màu đỏ, hai quả màu trắng. Có $37$ cách để chọn năm quả bóng từ chiếc bao này; theo thứ tự từ điển (nhưng giảm dần trong mỗi tổ hợp) chúng là
$$\begin{aligned}
&gbbbb,\ ggbbb,\ gggbb,\ rbbbb,\ rgbbb,\ rggbb,\ rgggb,\ rrbbb,\ rrgbb,\ rrggb, \\
&rrggg,\ rrrbb,\ rrrgb,\ rrrgg,\ wbbbb,\ wgbbb,\ wggbb,\ wgggb,\ wrbbb,\ wrgbb, \\
&wrggb,\ wrggg,\ wrrbb,\ wrrgb,\ wrrgg,\ wrrrb,\ wrrrg,\ wwbbb,\ wwgbb,\ wwggb, \\
&wwggg,\ wwrbb,\ wwrgb,\ wwrgg,\ wwrrb,\ wwrrg,\ wwrrr.
\end{aligned} \tag{51}$$
Sự kiện này có vẻ phù phiếm và/hoặc bí hiểm, thế nhưng chúng ta sẽ thấy trong Định lý W dưới đây rằng việc sinh theo thứ tự từ điển các tổ hợp của đa tập hợp mang lại các lời giải tối ưu cho những bài toán tổ hợp quan trọng.

James Bernoulli đã nhận xét trong cuốn *Ars Conjectandi* (1713), 119–123 của ông rằng chúng ta có thể liệt kê các tổ hợp như vậy bằng cách nhìn vào hệ số của $z^5$ trong tích $(1 + z + z^2)(1 + z + z^2 + z^3)^2(1 + z + z^2 + z^3 + z^4)$. Thật vậy, nhận xét của ông rất dễ hiểu, bởi vì chúng ta nhận được mọi cách chọn có thể từ chiếc bao nếu chúng ta nhân khai triển các đa thức
$$(1 + w + ww)(1 + r + rr + rrr)(1 + g + gg + ggg)(1 + b + bb + bbb + bbbb).$$

Các tổ hợp đa tập hợp cũng tương đương với *các phân hoạch có thứ tự bị chặn* (bounded compositions), tức là các phân hoạch có thứ tự mà trong đó từng phần riêng lẻ đều bị chặn. Ví dụ, $37$ đa tổ hợp được liệt kê trong (51) tương ứng với $37$ nghiệm của
$$5 = r_3 + r_2 + r_1 + r_0, \qquad 0 \le r_3 \le 2, \quad 0 \le r_2, r_1 \le 3, \quad 0 \le r_0 \le 4,$$
cụ thể là $5 = 0 + 0 + 1 + 4 = 0 + 0 + 2 + 3 = 0 + 0 + 3 + 2 = 0 + 1 + 0 + 4 = \dots = 2 + 3 + 0 + 0$.

<!-- [Vol. 4A | Book Page 371 | PDF Page 388] -->
<a id="page-371"></a>

![Hình 46. Các ví dụ về các (5,5)-tổ hợp: a) từ điển; b) cửa xoay; c) thuần nhất; d) gần hoàn hảo; e) gần hoàn hảo hơn; f) hoàn hảo; g) quay vòng hậu tố; h) hoán đổi phải.](../../assets/vol4a/v4a_fig_46.png)

**Hình 46.** Các ví dụ về các $(5, 5)$-tổ hợp:
- a) từ điển (lexicographic);
- b) cửa xoay (revolving-door);
- c) thuần nhất (homogeneous);
- d) gần hoàn hảo (near-perfect);
- e) gần hoàn hảo hơn (nearer-perfect);
- f) hoàn hảo (perfect);
- g) quay vòng hậu tố (suffix-rotated);
- h) hoán đổi phải (right-swapped).

<!-- [Vol. 4A | Book Page 372 | PDF Page 389] -->
<a id="page-372"></a>

Đến lượt mình, các phân hoạch có thứ tự bị chặn lại là những trường hợp đặc biệt của *các bảng ngẫu nhiên* (contingency tables), vốn có tầm quan trọng rất lớn trong thống kê. Và tất cả các cấu hình tổ hợp này đều có thể được sinh bằng các mã kiểu Gray cũng như theo thứ tự từ điển. Các bài tập 60–63 khám phá một số ý tưởng cơ bản liên quan.

**\*Bóng.** Các tập hợp gồm các tổ hợp xuất hiện thường xuyên trong toán học. Ví dụ, một tập hợp các $2$-tổ hợp (tức là một tập hợp các cặp) về bản chất là một đồ thị, và một tập hợp các $t$-tổ hợp với $t$ tổng quát được gọi là một siêu đồ thị đều (uniform hypergraph). Nếu các đỉnh của một đa diện lồi bị nhiễu một chút, sao cho không có ba đỉnh nào thẳng hàng, không có bốn đỉnh nào cùng nằm trên một mặt phẳng, và tổng quát là không có $t + 1$ đỉnh nào cùng nằm trên một siêu phẳng $(t - 1)$-chiều, thì các mặt $(t - 1)$-chiều thu được là các "đơn hình" (simplexes) mà các đỉnh của chúng có ý nghĩa to lớn trong các ứng dụng máy tính. Các nhà nghiên cứu đã nhận thấy rằng những tập hợp các tổ hợp như vậy có các tính chất quan trọng liên quan đến việc sinh theo thứ tự từ điển.

Nếu $\alpha$ là một $t$-tổ hợp $c_t \dots c_2 c_1$ bất kỳ, *bóng* (shadow) $\partial\alpha$ của nó là tập hợp tất cả các tập con $(t - 1)$ phần tử của nó: $c_{t-1} \dots c_2 c_1$, $\dots$, $c_t \dots c_3 c_1$, $c_t \dots c_3 c_2$. Ví dụ, $\partial 5310 = \{310, 510, 530, 531\}$. Chúng ta cũng có thể biểu diễn một $t$-tổ hợp dưới dạng một xâu bit $a_{n-1} \dots a_1 a_0$, trong trường hợp đó $\partial\alpha$ là tập hợp tất cả các xâu thu được bằng cách đổi một số $1$ thành một số $0$: $\partial 101011 = \{001011, 100011, 101001, 101010\}$. Nếu $A$ là một tập hợp bất kỳ gồm các $t$-tổ hợp, ta định nghĩa bóng của nó
$$\partial A = \bigcup \{ \partial\alpha \mid \alpha \in A \} \tag{52}$$
là tập hợp tất cả các $(t - 1)$-tổ hợp nằm trong bóng của các phần tử của nó. Ví dụ, $\partial\partial 5310 = \{10, 30, 31, 50, 51, 53\}$.

Các định nghĩa này cũng áp dụng cho các tổ hợp có lặp, tức là các đa tổ hợp: $\partial 5330 = \{330, 530, 533\}$ và $\partial\partial 5330 = \{30, 33, 50, 53\}$. Tổng quát, khi $A$ là một tập hợp các đa tập hợp $t$ phần tử, $\partial A$ là một tập hợp các đa tập hợp $(t - 1)$ phần tử. Tuy nhiên, lưu ý rằng bản thân $\partial A$ không bao giờ có các phần tử lặp lại.

*Bóng trên* (upper shadow) $\varrho\alpha$ đối với một vũ trụ $U$ được định nghĩa tương tự, nhưng nó đi từ các $t$-tổ hợp lên các $(t + 1)$-tổ hợp:
$$\begin{aligned}
\varrho\alpha &= \{ \beta \subseteq U \mid \alpha \in \partial\beta \}, & \quad &\text{với } \alpha \in U; \tag{53} \\
\varrho A &= \bigcup \{ \varrho\alpha \mid \alpha \in A \}, & \quad &\text{với } A \subseteq U. \tag{54}
\end{aligned}$$
Ví dụ, nếu $U = \{0, 1, 2, 3, 4, 5, 6\}$, ta có $\varrho 5310 = \{53210, 54310, 65310\}$; mặt khác, nếu $U = \{\infty \cdot 0, \infty \cdot 1, \dots, \infty \cdot 6\}$, ta có $\varrho 5310 = \{53100, 53110, 53210, 53310, 54310, 55310, 65310\}$.

Các định lý cơ bản sau đây, vốn có nhiều ứng dụng trong các nhánh khác nhau của toán học và khoa học máy tính, cho chúng ta biết bóng của một tập hợp có thể nhỏ đến mức nào:

**Định lý K.** *Nếu $A$ là một tập hợp gồm $N$ $t$-tổ hợp chứa trong $U = \{0, 1, \dots, n - 1\}$, thì*
$$|\partial A| \ge |\partial P_{Nt}| \qquad \text{và} \qquad |\varrho A| \ge |\varrho Q_{Nnt}|, \tag{55}$$
*trong đó $P_{Nt}$ ký hiệu $N$ tổ hợp đầu tiên được sinh bởi Thuật toán L, tức là $N$ tổ hợp nhỏ nhất theo thứ tự từ điển $c_t \dots c_2 c_1$ thỏa mãn (3), và $Q_{Nnt}$ ký hiệu $N$ tổ hợp lớn nhất theo thứ tự từ điển.* $\blacksquare$

<!-- [Vol. 4A | Book Page 373 | PDF Page 390] -->
<a id="page-373"></a>

**Định lý M.** *Nếu $A$ là một tập hợp gồm $N$ $t$-đa tổ hợp chứa trong đa tập hợp $U = \{\infty \cdot 0, \infty \cdot 1, \dots, \infty \cdot s\}$, thì*
$$|\partial A| \ge |\partial \widehat{P}_{Nt}| \qquad \text{và} \qquad |\varrho A| \ge |\varrho \widehat{Q}_{Nst}|, \tag{56}$$
*trong đó $\widehat{P}_{Nt}$ ký hiệu $N$ đa tổ hợp nhỏ nhất theo thứ tự từ điển $d_t \dots d_2 d_1$ thỏa mãn (6), và $\widehat{Q}_{Nst}$ ký hiệu $N$ đa tổ hợp lớn nhất theo thứ tự từ điển.* $\blacksquare$

Cả hai định lý này đều là hệ quả của một kết quả mạnh hơn mà chúng ta sẽ chứng minh sau. Định lý K thường được gọi là định lý Kruskal–Katona, bởi vì nó được phát hiện bởi J. B. Kruskal [*Math. Optimization Techniques*, biên tập bởi R. Bellman (1963), 251–278] và được phát hiện lại bởi G. Katona [*Theory of Graphs*, Tihany 1966, biên tập bởi Erdős và Katona (Academic Press, 1968), 187–207]; M. P. Schutzenberger trước đó đã phát biểu nó trong một ấn phẩm ít được biết đến hơn, với chứng minh chưa đầy đủ [*RLE Quarterly Progress Report* **55** (1959), 117–118]. Định lý M có từ thời F. S. Macaulay, nhiều năm trước đó [*Proc. London Math. Soc.* (2) **26** (1927), 531–555].

Trước khi chứng minh (55) và (56), hãy xem xét kỹ hơn ý nghĩa của các công thức đó. Chúng ta biết từ Định lý L rằng $N$ tổ hợp đầu tiên trong tất cả các $t$-tổ hợp được thăm bởi Thuật toán L là những tổ hợp đứng trước $n_t \dots n_2 n_1$, trong đó
$$N = \binom{n_t}{t} + \dots + \binom{n_2}{2} + \binom{n_1}{1}, \qquad n_t > \dots > n_2 > n_1 \ge 0$$
là biểu diễn tổ hợp bậc $t$ của $N$. Đôi khi biểu diễn này có ít hơn $t$ số hạng khác không, bởi vì $n_j$ có thể bằng $j - 1$; hãy lược bỏ các số không, và viết
$$N = \binom{n_t}{t} + \binom{n_{t-1}}{t-1} + \dots + \binom{n_v}{v}, \qquad n_t > n_{t-1} > \dots > n_v \ge v \ge 1. \tag{57}$$
Bây giờ $\binom{n_t}{t}$ tổ hợp đầu tiên $c_t \dots c_1$ là các $t$-tổ hợp của $\{0, \dots, n_t - 1\}$; $\binom{n_{t-1}}{t-1}$ tổ hợp tiếp theo là những tổ hợp mà trong đó $c_t = n_t$ và $c_{t-1} \dots c_1$ là một $(t - 1)$-tổ hợp của $\{0, \dots, n_{t-1} - 1\}$; và cứ thế tiếp tục. Ví dụ, nếu $t = 5$ và $N = \binom{9}{5} + \binom{7}{4} + \binom{4}{3}$, thì $N$ tổ hợp đầu tiên là
$$P_{N5} = \{43210, \dots, 87654\} \cup \{93210, \dots, 96543\} \cup \{97210, \dots, 97321\}. \tag{58}$$
May mắn thay, bóng của tập hợp $P_{N5}$ này rất dễ hiểu: Đó là
$$\partial P_{N5} = \{3210, \dots, 8765\} \cup \{9210, \dots, 9654\} \cup \{9710, \dots, 9732\}, \tag{59}$$
tức là $\binom{9}{4} + \binom{7}{3} + \binom{4}{2}$ tổ hợp đầu tiên theo thứ tự từ điển khi $t = 4$.

Nói cách khác, nếu chúng ta định nghĩa hàm Kruskal $\kappa_t$ bằng công thức
$$\kappa_t N = \binom{n_t}{t-1} + \binom{n_{t-1}}{t-2} + \dots + \binom{n_v}{v-1} \tag{60}$$
khi $N$ có biểu diễn duy nhất (57), với $\kappa_t 0 = 0$, ta có
$$\partial P_{Nt} = P_{(\kappa_t N)(t-1)}. \tag{61}$$

<!-- [Vol. 4A | Book Page 374 | PDF Page 391] -->
<a id="page-374"></a>

Chẳng hạn, Định lý K cho chúng ta biết rằng một đồ thị có một triệu cạnh có thể chứa tối đa
$$\binom{1414}{3} + \binom{1009}{2} = 470,700,300$$
hình tam giác, tức là tối đa $470,700,300$ tập đỉnh $\{u, v, w\}$ với $u\text{ --- }v\text{ --- }w\text{ --- }u$. Lý do là $1000000 = \binom{1414}{2} + \binom{1009}{1}$ theo bài tập 17, và các cạnh $P_{(1000000)2}$ thực sự nâng đỡ $\binom{1414}{3} + \binom{1009}{2}$ hình tam giác; nhưng nếu có nhiều hơn, đồ thị nhất thiết phải có ít nhất $\kappa_3 470700301 = \binom{1414}{2} + \binom{1009}{1} + \binom{1}{0} = 1000001$ cạnh nằm trong bóng của chúng.

Kruskal đã định nghĩa hàm đồng hành
$$\lambda_t N = \binom{n_t}{t+1} + \binom{n_{t-1}}{t} + \dots + \binom{n_v}{v+1} \tag{62}$$
để giải quyết những câu hỏi như thế này. Các hàm $\kappa$ và $\lambda$ liên hệ với nhau qua một quy luật thú vị được chứng minh trong bài tập 72:
$$M + N = \binom{s+t}{t} \quad \text{kéo theo} \quad \kappa_s M + \lambda_t N = \binom{s+t}{t+1}, \quad \text{nếu } st > 0. \tag{63}$$

Chuyển sang Định lý M, kích thước của $\partial\widehat{P}_{Nt}$ và $\varrho\widehat{Q}_{Nst}$ hóa ra là
$$|\partial\widehat{P}_{Nt}| = \mu_t N \qquad \text{và} \qquad |\varrho\widehat{Q}_{Nst}| = N + \kappa_s N \tag{64}$$
(xem bài tập 81), trong đó hàm $\mu_t$ thỏa mãn
$$\mu_t N = \binom{n_t - 1}{t - 1} + \binom{n_{t-1} - 1}{t - 2} + \dots + \binom{n_v - 1}{v - 1} \tag{65}$$
khi $N$ có biểu diễn tổ hợp (57).

Bảng 3 cho thấy các hàm $\kappa_t N$, $\lambda_t N$, và $\mu_t N$ này hoạt động như thế nào đối với các giá trị nhỏ của $t$ và $N$. Khi $t$ và $N$ lớn, chúng có thể được xấp xỉ tốt theo một hàm đáng chú ý $\tau(x)$ được giới thiệu bởi Teiji Takagi vào năm 1903; xem Hình 47 và các bài tập 82–85.

Định lý K và M là các hệ quả của một định lý tổng quát hơn nhiều thuộc hình học rời rạc, được phát hiện bởi Da-Lun Wang và Ping Wang [*SIAM J. Applied Math.* **33** (1977), 55–59], mà bây giờ chúng ta sẽ tiến hành khảo sát. Xét *hình xuyến rời rạc $n$-chiều* (discrete $n$-dimensional torus) $T(m_1, \dots, m_n)$ có các phần tử là các vectơ nguyên $x = (x_1, \dots, x_n)$ với $0 \le x_1 < m_1$, $\dots$, $0 \le x_n < m_n$. Chúng ta định nghĩa tổng và hiệu của hai vectơ $x$ và $y$ như vậy giống như trong các phương trình 4.3.2–(2) và 4.3.2–(3):
$$\begin{aligned}
x + y &= \bigl((x_1 + y_1) \bmod m_1, \dots, (x_n + y_n) \bmod m_n\bigr), \tag{66} \\
x - y &= \bigl((x_1 - y_1) \bmod m_1, \dots, (x_n - y_n) \bmod m_n\bigr). \tag{67}
\end{aligned}$$
Chúng ta cũng định nghĩa cái gọi là *thứ tự chéo* (cross order) trên các vectơ như vậy bằng cách nói rằng $x \preceq y$ khi và chỉ khi
$$\nu x < \nu y \quad \text{hoặc} \quad (\nu x = \nu y \text{ và } x \ge y \text{ theo thứ tự từ điển}); \tag{68}$$
ở đây, như thường lệ, $\nu(x_1, \dots, x_n) = x_1 + \dots + x_n$. Ví dụ, khi $m_1 = m_2 = 2$ và $m_3 = 3$, $12$ vectơ $x_1 x_2 x_3$ theo thứ tự chéo tăng dần là
$$000,\ 100,\ 010,\ 001,\ 110,\ 101,\ 011,\ 002,\ 111,\ 102,\ 012,\ 112, \tag{69}$$

<!-- [Vol. 4A | Book Page 375 | PDF Page 392] -->
<a id="page-375"></a>

**Bảng 3**
CÁC VÍ DỤ VỀ CÁC HÀM KRUSKAL–MACAULAY $\kappa$, $\lambda$, VÀ $\mu$

| | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ |
| $\kappa_1 N =$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\kappa_2 N =$ | $0$ | $2$ | $3$ | $3$ | $4$ | $4$ | $4$ | $5$ | $5$ | $5$ | $5$ | $6$ | $6$ | $6$ | $6$ | $6$ | $7$ | $7$ | $7$ | $7$ | $7$ |
| $\kappa_3 N =$ | $0$ | $3$ | $5$ | $6$ | $6$ | $8$ | $9$ | $9$ | $10$ | $10$ | $10$ | $12$ | $13$ | $13$ | $14$ | $14$ | $14$ | $15$ | $15$ | $15$ | $15$ |
| $\kappa_4 N =$ | $0$ | $4$ | $7$ | $9$ | $10$ | $10$ | $13$ | $15$ | $16$ | $16$ | $18$ | $19$ | $19$ | $20$ | $20$ | $20$ | $23$ | $25$ | $26$ | $26$ | $28$ |
| $\kappa_5 N =$ | $0$ | $5$ | $9$ | $12$ | $14$ | $15$ | $15$ | $19$ | $22$ | $24$ | $25$ | $25$ | $28$ | $30$ | $31$ | $31$ | $33$ | $34$ | $34$ | $35$ | $35$ |
| $\lambda_1 N =$ | $0$ | $0$ | $1$ | $3$ | $6$ | $10$ | $15$ | $21$ | $28$ | $36$ | $45$ | $55$ | $66$ | $78$ | $91$ | $105$ | $120$ | $136$ | $153$ | $171$ | $190$ |
| $\lambda_2 N =$ | $0$ | $0$ | $0$ | $1$ | $1$ | $2$ | $4$ | $4$ | $5$ | $7$ | $10$ | $10$ | $11$ | $13$ | $16$ | $20$ | $20$ | $21$ | $23$ | $26$ | $30$ |
| $\lambda_3 N =$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $2$ | $2$ | $3$ | $5$ | $5$ | $5$ | $6$ | $6$ | $7$ | $9$ | $9$ | $10$ | $12$ | $15$ |
| $\lambda_4 N =$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $3$ | $3$ | $4$ | $6$ | $6$ | $6$ | $6$ | $7$ | $7$ |
| $\lambda_5 N =$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $2$ | $3$ | $3$ | $3$ | $4$ | $4$ | $5$ |
| $\mu_1 N =$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\mu_2 N =$ | $0$ | $1$ | $2$ | $2$ | $3$ | $3$ | $3$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ | $5$ | $5$ | $5$ | $6$ | $6$ | $6$ | $6$ | $6$ |
| $\mu_3 N =$ | $0$ | $1$ | $2$ | $3$ | $3$ | $4$ | $5$ | $5$ | $6$ | $6$ | $6$ | $7$ | $8$ | $8$ | $9$ | $9$ | $9$ | $10$ | $10$ | $10$ | $10$ |
| $\mu_4 N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $4$ | $5$ | $6$ | $7$ | $7$ | $8$ | $9$ | $9$ | $10$ | $10$ | $10$ | $11$ | $12$ | $13$ | $13$ | $14$ |
| $\mu_5 N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $5$ | $6$ | $7$ | $8$ | $9$ | $9$ | $10$ | $11$ | $12$ | $12$ | $13$ | $14$ | $14$ | $15$ | $15$ |

![Hình 47. Xấp xỉ một hàm Kruskal bằng hàm Takagi.](../../assets/vol4a/v4a_fig_47.png)

**Hình 47.** Xấp xỉ một hàm Kruskal bằng hàm Takagi. (Đường cong trơn trong đồ thị bên trái là cận dưới $\underline{\kappa}_5 N - N$ của bài tập 80.)

lược bỏ dấu ngoặc đơn và dấu phẩy cho thuận tiện. *Phần bù* (complement) của một vectơ trong $T(m_1, \dots, m_n)$ là
$$\overline{x} = (m_1 - 1 - x_1, \dots, m_n - 1 - x_n). \tag{70}$$
Lưu ý rằng $x \preceq y$ đúng khi và chỉ khi $\overline{x} \succeq \overline{y}$. Do đó ta có
$$\operatorname{rank}(x) + \operatorname{rank}(\overline{x}) = T - 1, \qquad \text{trong đó } T = m_1 \dots m_n, \tag{71}$$
nếu $\operatorname{rank}(x)$ ký hiệu số lượng các vectơ đứng trước $x$ theo thứ tự chéo.

Chúng ta sẽ thấy thuận tiện khi gọi các vectơ là "các điểm" và đặt tên cho các điểm là $e_0, e_1, \dots, e_{T-1}$ theo thứ tự chéo tăng dần. Như vậy ta có $e_7 = 002$ trong (69), và $\overline{e}_r = e_{T-1-r}$ trong trường hợp tổng quát. Lưu ý rằng
$$e_1 = 100 \dots 00, \quad e_2 = 010 \dots 00, \quad \dots, \quad e_n = 000 \dots 01; \tag{72}$$

<!-- [Vol. 4A | Book Page 376 | PDF Page 393] -->
<a id="page-376"></a>

đây là những cái được gọi là *các vectơ đơn vị*. Tập hợp
$$S_N = \{e_0, e_1, \dots, e_{N-1}\} \tag{73}$$
bao gồm $N$ điểm nhỏ nhất được gọi là một *tập chuẩn* (standard set), và trong trường hợp đặc biệt $N = n + 1$ ta viết
$$E = \{e_0, e_1, \dots, e_n\} = \{000 \dots 00, 100 \dots 00, 010 \dots 00, \dots, 000 \dots 01\}. \tag{74}$$

Một tập điểm $X$ bất kỳ có một *độ trải* (spread) $X^+$, một *lõi* (core) $X^\circ$, và một *đối ngẫu* (dual) $X^\sim$, được định nghĩa bởi các quy tắc
$$\begin{aligned}
X^+ &= \{\, x \in S_T \mid x \in X \text{ hoặc } x - e_1 \in X \text{ hoặc } \dots \text{ hoặc } x - e_n \in X \,\}; \tag{75} \\
X^\circ &= \{\, x \in S_T \mid x \in X \text{ và } x + e_1 \in X \text{ và } \dots \text{ và } x + e_n \in X \,\}; \tag{76} \\
X^\sim &= \{\, x \in S_T \mid \overline{x} \notin X \,\}. \tag{77}
\end{aligned}$$
Chúng ta cũng có thể định nghĩa độ trải của $X$ secara đại số, viết
$$X^+ = X + E, \tag{78}$$
trong đó $X + Y$ ký hiệu $\{\, x + y \mid x \in X \text{ và } y \in Y \,\}$. Rõ ràng
$$X^+ \subseteq Y \qquad \text{khi và chỉ khi} \qquad X \subseteq Y^\circ. \tag{79}$$
Những khái niệm này có thể được minh họa trong trường hợp hai chiều $m_1 = 4$, $m_2 = 6$, bằng cách sắp xếp trên hình xuyến ít nhiều ngẫu nhiên $X = \{00, 12, 13, 14, 15, 21, 22, 25\}$ mà đối với nó ta có, bằng hình ảnh,

![Phương trình (80): Các cách sắp xếp trên hình xuyến X, X^\circ và X^+, X^\sim, X^{\sim\circ} và X^{\sim+}](../../assets/vol4a/v4a_p376_eq_80_grids.png)

$$\tag{80}$$
ở đây $X$ trong hai sơ đồ đầu tiên bao gồm các điểm được đánh dấu $\bullet$ hoặc $\circ$, $X^\circ$ chỉ bao gồm các dấu $\circ$, và $X^+$ bao gồm các dấu $+$ cộng với các dấu $\bullet$ cộng với các dấu $\circ$. Lưu ý rằng nếu chúng ta xoay sơ đồ của $X^{\sim\circ}$ và $X^{\sim+}$ đi $180^\circ$, chúng ta sẽ thu được sơ đồ của $X^\circ$ và $X^+$, nhưng với $(\bullet, \circ, +, \text{ })$ tương ứng được đổi thành $(+, \text{ }, \bullet, \circ)$; và trên thực tế các đồng nhất thức
$$X^\circ = X^{\sim+\sim}, \qquad X^+ = X^{\sim\circ\sim} \tag{81}$$
đúng trong trường hợp tổng quát (xem bài tập 86).

Bây giờ chúng ta đã sẵn sàng phát biểu định lý của Wang và Wang:

**Định lý W.** *Cho $X$ là một tập hợp bất kỳ gồm $N$ điểm trong hình xuyến rời rạc $T(m_1, \dots, m_n)$, trong đó $m_1 \le \dots \le m_n$. Khi đó $|X^+| \ge |S_N^+|$ và $|X^\circ| \le |S_N^\circ|$.*

*Chứng minh.* Nói cách khác, các tập chuẩn $S_N$ có độ trải nhỏ nhất và lõi lớn nhất, trong số tất cả các tập hợp $N$ điểm. Chúng ta sẽ chứng minh kết quả này bằng cách làm theo một cách tiếp cận tổng quát được sử dụng lần đầu tiên bởi F. W. J. Whipple để chứng minh Định lý M [*Proc. London Math. Soc.* (2) **28** (1928), 431–437]. Bước đầu tiên là chứng minh rằng độ trải và lõi của các tập chuẩn cũng là tập chuẩn:

<!-- [Vol. 4A | Book Page 377 | PDF Page 394] -->
<a id="page-377"></a>

**Bổ đề S.** *Tồn tại các hàm $\alpha$ và $\beta$ sao cho $S_N^+ = S_{\alpha N}$ và $S_N^\circ = S_{\beta N}$.*

*Chứng minh.* Ta có thể giả sử rằng $N > 0$. Gọi $r$ là số lớn nhất thỏa mãn $e_r \in S_N^+$, và đặt $\alpha N = r + 1$; ta phải chứng minh rằng $e_q \in S_N^+$ với $0 \le q < r$. Giả sử $e_q = x = (x_1, \dots, x_n)$ và $e_r = y = (y_1, \dots, y_n)$, và gọi $k$ là chỉ số dưới lớn nhất thỏa mãn $x_k > 0$. Vì $y \in S_N^+$, tồn tại một chỉ số dưới $j$ sao cho $y - e_j \in S_N$. Chỉ cần chứng minh rằng $x - e_k \preceq y - e_j$ là đủ, và bài tập 88 thực hiện điều này.

Phần thứ hai suy ra từ (81), với $\beta N = T - \alpha(T - N)$, bởi vì $S_N^\sim = S_{T-N}$. $\blacksquare$

Định lý W hiển nhiên đúng khi $n = 1$, vì vậy ta giả sử theo quy nạp rằng nó đã được chứng minh trong $n - 1$ chiều. Bước tiếp theo là *nén* (compress) tập hợp đã cho $X$ ở vị trí tọa độ thứ $k$, bằng cách phân hoạch nó thành các tập hợp rời nhau
$$X_k(a) = \{\, x \in X \mid x_k = a \,\} \tag{82}$$
với $0 \le a < m_k$ và thay thế mỗi $X_k(a)$ bằng
$$X'_k(a) = \{\, (s_1, \dots, s_{k-1}, a, s_k, \dots, s_{n-1}) \mid (s_1, \dots, s_{n-1}) \in S_{|X_k(a)|} \,\}, \tag{83}$$
một tập hợp có cùng số lượng phần tử. Các tập hợp $S$ được sử dụng trong (83) là các tập chuẩn trong hình xuyến $(n - 1)$-chiều $T(m_1, \dots, m_{k-1}, m_{k+1}, \dots, m_n)$. Lưu ý rằng ta có $(x_1, \dots, x_{k-1}, a, x_{k+1}, \dots, x_n) \preceq (y_1, \dots, y_{k-1}, a, y_{k+1}, \dots, y_n)$ khi và chỉ khi $(x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n) \preceq (y_1, \dots, y_{k-1}, y_{k+1}, \dots, y_n)$; do đó $X'_k(a) = X_k(a)$ khi và chỉ khi các điểm $(n - 1)$-chiều $(x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n)$ với $(x_1, \dots, x_{k-1}, a, x_{k+1}, \dots, x_n) \in X$ là nhỏ nhất có thể khi được chiếu lên hình xuyến $(n - 1)$-chiều. Ta đặt
$$C_k X = X'_k(0) \cup X'_k(1) \cup \dots \cup X'_k(m_k - 1) \tag{84}$$
là phép nén của $X$ ở vị trí $k$. Bài tập 90 chứng minh sự kiện cơ bản là phép nén không làm tăng kích thước của độ trải:
$$|X^+| \ge |(C_k X)^+|, \qquad \text{với } 1 \le k \le n. \tag{85}$$
Hơn nữa, nếu phép nén làm thay đổi $X$, nó sẽ thay thế một số phần tử bằng các phần tử khác có hạng thấp hơn. Do đó chúng ta chỉ cần chứng minh Định lý W cho các tập hợp $X$ đã được nén hoàn toàn, tức là có $X = C_k X$ với mọi $k$.

Ví dụ, hãy xét trường hợp $n = 2$. Một tập hợp được nén hoàn toàn trong hai chiều có tất cả các điểm được dồn về phía bên trái của hàng và phía dưới cùng của cột của chúng, như trong các tập hợp mười một điểm

![Các tập hợp 11 điểm được nén hoàn toàn trong hai chiều](../../assets/vol4a/v4a_p377_compressed_grids.png)

tập hợp ngoài cùng bên phải trong số này là tập chuẩn, và có độ trải nhỏ nhất. Bài tập 91 hoàn tất chứng minh của Định lý W trong hai chiều.

<!-- [Vol. 4A | Book Page 378 | PDF Page 395] -->
<a id="page-378"></a>

Khi $n > 2$, giả sử $x = (x_1, \dots, x_n) \in X$ và $x_j > 0$. Điều kiện $C_k X = X$ kéo theo rằng, nếu $0 \le i < j$ và $i \ne k \ne j$, ta có $x + e_i - e_j \in X$. Áp dụng sự kiện này cho ba giá trị của $k$ cho chúng ta biết rằng $x + e_i - e_j \in X$ bất cứ khi nào $0 \le i < j$. Do đó
$$X_n(a) + E_n(0) \subseteq X_n(a - 1) + e_n \quad \text{với } 0 < a < m, \tag{86}$$
trong đó $m = m_n$ và $E_n(0)$ là một cách viết tắt khéo léo cho tập hợp $\{e_0, \dots, e_{n-1}\}$.

Giả sử $X_n(a)$ có $N_a$ phần tử, sao cho $N = |X| = N_0 + N_1 + \dots + N_{m-1}$, và đặt $Y = X^+$. Khi đó
$$Y_n(a) = \bigl(X_n\bigl((a - 1) \bmod m\bigr) + e_n\bigr) \cup \bigl(X_n(a) + E_n(0)\bigr)$$
là tập chuẩn trong $n - 1$ chiều, và (86) cho chúng ta biết rằng
$$N_{m-1} \le \beta N_{m-2} \le N_{m-2} \le \dots \le N_1 \le \beta N_0 \le N_0 \le \alpha N_0,$$
trong đó $\alpha$ và $\beta$ đề cập đến các tọa độ từ $1$ đến $n - 1$. Do đó
$$\begin{aligned}
|Y| &= |Y_n(0)| + |Y_n(1)| + |Y_n(2)| + \dots + |Y_n(m - 1)| \\
&= \alpha N_0 + N_0 + N_1 + \dots + N_{m-2} = \alpha N_0 + N - N_{m-1}.
\end{aligned}$$

Chứng minh của Định lý W bây giờ có một kết thúc tuyệt đẹp. Đặt $Z = S_N$, và giả sử $|Z_n(a)| = M_a$. Chúng ta muốn chứng minh rằng $|X^+| \ge |Z^+|$, tức là
$$\alpha N_0 + N - N_{m-1} \ge \alpha M_0 + N - M_{m-1}, \tag{87}$$
bởi vì các lập luận của đoạn văn trước áp dụng cho $Z$ cũng như cho $X$. Chúng ta sẽ chứng minh (87) bằng cách chỉ ra rằng $N_{m-1} \le M_{m-1}$ và $N_0 \ge M_0$.

Sử dụng các hàm $\alpha$ và $\beta$ $(n - 1)$-chiều, hãy định nghĩa
$$\begin{aligned}
N'_{m-1} &= N_{m-1},\ \ N'_{m-2} = \alpha N'_{m-1},\ \ \dots,\ \ N'_1 = \alpha N'_2,\ \ N'_0 = \alpha N'_1; \tag{88} \\
N''_0 &= N_0,\ \ N''_1 = \beta N''_0,\ \ N''_2 = \beta N''_1,\ \ \dots,\ \ N''_{m-1} = \beta N''_{m-2}. \tag{89}
\end{aligned}$$
Khi đó ta có $N'_a \le N_a \le N''_a$ với $0 \le a < m$, và từ đó suy ra
$$N' = N'_0 + N'_1 + \dots + N'_{m-1} \le N \le N'' = N''_0 + N''_1 + \dots + N''_{m-1}. \tag{90}$$
Bài tập 92 chứng minh rằng tập chuẩn $Z' = S_{N'}$ có đúng $N'_a$ phần tử có tọa độ thứ $n$ bằng $a$, với mỗi $a$; và nhờ tính đối ngẫu giữa $\alpha$ và $\beta$, tập chuẩn $Z'' = S_{N''}$ tương tự cũng có đúng $N''_a$ phần tử có tọa độ thứ $n$ bằng $a$. Cuối cùng, do đó,
$$\begin{aligned}
M_{m-1} &= |Z_n(m - 1)| \ge |Z'_n(m - 1)| = N_{m-1}, \\
M_0 &= |Z_n(0)| \le |Z''_n(0)| = N_0,
\end{aligned}$$
bởi vì $Z' \subseteq Z \subseteq Z''$ theo (90). Theo (81) ta cũng có $|X^\circ| \le |Z^\circ|$. $\blacksquare$

Bây giờ chúng ta đã sẵn sàng chứng minh Định lý K và M, mà trên thực tế là các trường hợp đặc biệt của một định lý tổng quát hơn đáng kể của Clements và Lindström áp dụng cho các đa tập hợp tùy ý [*J. Combinatorial Theory* **7** (1969), 230–238]:

<!-- [Vol. 4A | Book Page 379 | PDF Page 396] -->
<a id="page-379"></a>

**Hệ quả C.** *Nếu $A$ là một tập hợp gồm $N$ $t$-đa tổ hợp chứa trong đa tập hợp $U = \{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$, trong đó $s_0 \ge s_1 \ge \dots \ge s_d$, thì*
$$|\partial A| \ge |\partial P_{Nt}| \qquad \text{và} \qquad |\varrho A| \ge |\varrho Q_{Nt}|, \tag{91}$$
*trong đó $P_{Nt}$ ký hiệu $N$ đa tổ hợp nhỏ nhất theo thứ tự từ điển $d_t \dots d_2 d_1$ của $U$, và $Q_{Nt}$ ký hiệu $N$ đa tổ hợp lớn nhất theo thứ tự từ điển.*

*Chứng minh.* Các đa tổ hợp của $U$ có thể được biểu diễn dưới dạng các điểm $x_1 \dots x_n$ của hình xuyến $T(m_1, \dots, m_n)$, trong đó $n = d + 1$ và $m_j = s_{n-j} + 1$; ta đặt $x_j$ là số lần xuất hiện của $n - j$. Phép tương ứng này bảo toàn thứ tự từ điển. Ví dụ, nếu $U = \{0, 0, 0, 1, 1, 2, 3\}$, các $3$-đa tổ hợp của nó là
$$000,\ 100,\ 110,\ 200,\ 210,\ 211,\ 300,\ 310,\ 311,\ 320,\ 321, \tag{92}$$
theo thứ tự từ điển, và các điểm tương ứng $x_1 x_2 x_3 x_4$ là
$$0003,\ 0012,\ 0021,\ 0102,\ 0111,\ 0120,\ 1002,\ 1011,\ 1020,\ 1101,\ 1110. \tag{93}$$

Gọi $T_w$ là các điểm của hình xuyến có trọng số $x_1 + \dots + x_n = w$. Khi đó mọi tập hợp cho phép $A$ gồm các $t$-đa tổ hợp đều là một tập con của $T_t$. Hơn nữa — và đây là điểm mấu chốt — độ trải của $T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A$ là
$$\begin{aligned}
(T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A)^+ &= T_0^+ \cup T_1^+ \cup \dots \cup T_{t-1}^+ \cup A^+ \\
&= T_0 \cup T_1 \cup \dots \cup T_t \cup \varrho A.
\end{aligned} \tag{94}$$
Như vậy bóng trên $\varrho A$ chỉ đơn giản là $(T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A)^+ \cap T_{t+1}$, và Định lý W về thực chất cho chúng ta biết rằng $|A| = N$ kéo theo $|\varrho A| \ge |\varrho(S_{M+N} \cap T_t)|$, trong đó $M = |T_0 \cup \dots \cup T_{t-1}|$. Do đó, theo định nghĩa của thứ tự chéo, $S_{M+N} \cap T_t$ bao gồm $N$ $t$-đa tổ hợp lớn nhất theo thứ tự từ điển, tức là $Q_{Nt}$.

Chứng minh rằng $|\partial A| \ge |\partial P_{Nt}|$ bây giờ suy ra bằng cách lấy phần bù (xem bài tập 94). $\blacksquare$

## BÀI TẬP

- **1.** $[M23]$ Giải thích tại sao quy tắc (8) của Golomb làm cho mọi tập hợp $\{c_1, \dots, c_t\} \subseteq \{0, \dots, n - 1\}$ tương ứng duy nhất với các đa tập hợp $\{e_1, \dots, e_t\} \subseteq \{\infty \cdot 0, \dots, \infty \cdot (n - t)\}$.
- **2.** $[16]$ Đường đi nào trong một lưới $11 \times 13$ tương ứng với xâu bit (13)?
- **► 3.** $[21]$ (R. R. Fenichel, 1968.) Chỉ ra rằng các phân hoạch có thứ tự $q_t + \dots + q_1 + q_0$ của $s$ thành $t + 1$ phần không âm có thể được sinh theo thứ tự từ điển bằng một thuật toán không vòng lặp đơn giản.
- **4.** $[16]$ Chỉ ra rằng mỗi phân hoạch có thứ tự $q_t \dots q_0$ của $s$ thành $t + 1$ phần không âm tương ứng với một phân hoạch có thứ tự $r_s \dots r_0$ của $t$ thành $s + 1$ phần không âm. Phân hoạch có thứ tự nào tương ứng với $1\ 0\ 2\ 2\ 4\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 1\ 0$ dưới phép tương ứng này?
- **► 5.** $[20]$ Đâu là một cách tốt để sinh tất cả các nghiệm nguyên của các hệ bất đẳng thức sau?
  - a) $n > x_t \ge x_{t-1} > x_{t-2} \ge x_{t-3} > \dots > x_1 \ge 0$, khi $t$ lẻ.
  - b) $n \gg x_t \gg x_{t-1} \gg \dots \gg x_2 \gg x_1 \gg 0$, trong đó $a \gg b$ có nghĩa là $a \ge b + 2$.
- **6.** $[M22]$ Mỗi bước của Thuật toán T được thực hiện bao nhiêu lần?

<!-- [Vol. 4A | Book Page 380 | PDF Page 397] -->
<a id="page-380"></a>

- **7.** $[22]$ Thiết kế một thuật toán chạy qua các tổ hợp "đối ngẫu" $b_s \dots b_2 b_1$ theo thứ tự từ điển *giảm dần* (xem (5) và Bảng 1). Giống như Thuật toán T, thuật toán của bạn cần tránh các phép gán dư thừa và việc tìm kiếm không cần thiết.
- **8.** $[M23]$ Thiết kế một thuật toán sinh mọi $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$ theo thứ tự từ điển dưới dạng xâu bit. Tổng thời gian chạy phải là $O\bigl(\binom{n}{t}\bigr)$, giả sử rằng $st > 0$.
- **9.** $[M26]$ Khi tất cả các $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$ được liệt kê theo thứ tự từ điển, gọi $2A_{st}$ là tổng số lần thay đổi bit giữa các xâu kề nhau. Ví dụ, $A_{33} = 25$ bởi vì có lần lượt
$$2 + 2 + 2 + 4 + 2 + 2 + 4 + 2 + 2 + 6 + 2 + 2 + 4 + 2 + 2 + 4 + 2 + 2 + 2 = 50$$
  lần thay đổi bit giữa $20$ xâu trong Bảng 1.
  - a) Chỉ ra rằng $A_{st} = \min(s, t) + A_{(s-1)t} + A_{s(t-1)}$ khi $st > 0$; $A_{st} = 0$ khi $st = 0$.
  - b) Chứng minh rằng $A_{st} < 2\binom{s+t}{t}$.
- **► 10.** $[21]$ Giải bóng chày "World Series" theo truyền thống là một cuộc thi đấu trong đó nhà vô địch giải American League (A) đấu với nhà vô địch giải National League (N) cho đến khi một trong hai đội đánh bại đội kia bốn lần. Đâu là một cách tốt để liệt kê tất cả các kịch bản có thể xảy ra AAAA, AAANA, AAANNA, $\dots$, NNNN? Đâu là một cách đơn giản để gán các số nguyên liên tiếp cho các kịch bản đó?
- **11.** $[19]$ Kịch bản nào trong bài tập 10 xảy ra thường xuyên nhất trong những năm 1900? Kịch bản nào chưa bao giờ xảy ra? [*Gợi ý:* Tỷ số các trận World Series có thể dễ dàng tìm thấy trên Internet.]
- **12.** $[HM32]$ Một tập hợp $V$ gồm các vectơ $n$-bit đóng kín dưới phép cộng theo modulo $2$ được gọi là một *không gian vectơ nhị phân*.
  - a) Chứng minh rằng mọi tập $V$ như vậy chứa $2^t$ phần tử, với một số nguyên $t$ nào đó, và có thể được biểu diễn dưới dạng tập hợp $\{\, x_1 \alpha_1 \oplus \dots \oplus x_t \alpha_t \mid 0 \le x_1, \dots, x_t \le 1 \,\}$ trong đó các vectơ $\alpha_1, \dots, \alpha_t$ tạo thành một "cơ sở chính tắc" (canonical basis) với tính chất sau: Tồn tại một $t$-tổ hợp $c_t \dots c_2 c_1$ của $\{0, 1, \dots, n - 1\}$ sao cho, nếu $\alpha_k$ là vectơ nhị phân $a_{k(n-1)} \dots a_{k1} a_{k0}$, ta có
$$a_{k c_j} = [j = k] \quad \text{với } 1 \le j, k \le t; \qquad\qquad a_{kl} = 0 \quad \text{với } 0 \le l < c_k,\ 1 \le k \le t.$$
    Ví dụ, các cơ sở chính tắc với $n = 9$, $t = 4$, và $c_4 c_3 c_2 c_1 = 7641$ có dạng tổng quát
$$\begin{aligned}
\alpha_1 &= *\ 0\ 0\ *\ 0\ *\ *\ 1\ 0, \\
\alpha_2 &= *\ 0\ 0\ *\ 1\ 0\ 0\ 0\ 0, \\
\alpha_3 &= *\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0, \\
\alpha_4 &= *\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0;
\end{aligned}$$
    có $2^8$ cách để thay thế tám dấu hoa thị bằng các số $0$ và/hoặc các số $1$, và mỗi cách này xác định một cơ sở chính tắc. Ta gọi $t$ là số chiều của $V$.
  - b) Có thể có bao nhiêu không gian $t$-chiều với các vectơ $n$-bit?
  - c) Thiết kế một thuật toán để sinh tất cả các cơ sở chính tắc $(\alpha_1, \dots, \alpha_t)$ có số chiều $t$. *Gợi ý:* Cho các tổ hợp liên kết $c_t \dots c_1$ tăng theo thứ tự từ điển như trong Thuật toán L.
  - d) Cơ sở thứ $1000000$ được thăm bởi thuật toán của bạn khi $n = 9$ và $t = 4$ là gì?
- **13.** $[25]$ Một *cấu hình Ising* một chiều có độ dài $n$, trọng số $t$, và năng lượng $r$, là một xâu nhị phân $a_{n-1} \dots a_0$ sao cho $\sum_{j=0}^{n-1} a_j = t$ và $\sum_{j=1}^{n-1} b_j = r$, trong đó $b_j =$

<!-- [Vol. 4A | Book Page 381 | PDF Page 398] -->
<a id="page-381"></a>

  $a_j \oplus a_{j-1}$. Ví dụ, $a_{12} \dots a_0 = 1100100100011$ có trọng số $6$ và năng lượng $6$, vì $b_{12} \dots b_1 = 010110110010$.

  Hãy thiết kế một thuật toán để sinh tất cả các cấu hình như vậy, cho trước $n$, $t$, và $r$.
- **14.** $[26]$ Khi các xâu nhị phân $a_{n-1} \dots a_1 a_0$ của các $(s, t)$-tổ hợp được sinh theo thứ tự từ điển, đôi khi chúng ta cần thay đổi $2\min(s, t)$ bit để đi từ một tổ hợp sang tổ hợp kế tiếp. Ví dụ, $011100$ được theo sau bởi $100011$ trong Bảng 1. Do đó có vẻ như chúng ta không thể hy vọng sinh được mọi tổ hợp bằng một thuật toán không vòng lặp trừ khi chúng ta thăm chúng theo một thứ tự nào khác.

  Tuy nhiên, hãy chỉ ra rằng thực sự có một cách để tính phần tử kế tiếp theo thứ tự từ điển của một tổ hợp đã cho trong $O(1)$ bước, nếu mỗi tổ hợp được biểu diễn gián tiếp trong một danh sách liên kết đôi như sau: Có các mảng $l[0], \dots, l[n]$ và $r[0], \dots, r[n]$ sao cho $l[r[j]] = j$ với $0 \le j \le n$. Nếu $x_0 = l[0]$ và $x_j = l[x_{j-1}]$ với $0 < j < n$, thì $a_j = [x_j > s]$ với $0 \le j < n$.
- **15.** $[M22]$ Sử dụng sự kiện là các tổ hợp đối ngẫu $b_s \dots b_2 b_1$ xuất hiện theo thứ tự từ điển ngược để chứng minh rằng tổng $\binom{b_s}{s} + \dots + \binom{b_2}{2} + \binom{b_1}{1}$ có một mối liên hệ đơn giản với tổng $\binom{c_t}{t} + \dots + \binom{c_2}{2} + \binom{c_1}{1}$.
- **16.** $[M21]$ Tổ hợp thứ một triệu được sinh bởi Thuật toán L là gì khi $t$ bằng (a) $2$? (b) $3$? (c) $4$? (d) $5$? (e) $1000000$?
- **17.** $[HM25]$ Cho trước $N$ và $t$, đâu là một cách tốt để tính biểu diễn tổ hợp (20)?
- **► 18.** $[20]$ Chúng ta nhận được cây nhị phân nào khi cây nhị thức $T_n$ được biểu diễn bằng các con trỏ "con phải" (right child) và "anh em trái" (left sibling) như trong bài tập 2.3.2–5?
- **19.** $[21]$ Thay vì gán nhãn cho các nhánh của cây nhị thức $T_4$ như trong (22), chúng ta có thể gán nhãn cho mỗi nút bằng xâu bit của tổ hợp tương ứng của nó:

![Bài tập 19: Cây nhị thức T_4 được gán nhãn bằng các xâu bit](../../assets/vol4a/v4a_p381_ex_19_t4.png)

  Nếu $T_\infty$ đã được gán nhãn theo cách này, lược bỏ các số $0$ ở đầu, thì thứ tự trước (preorder) cũng giống như thứ tự tăng dần thông thường của ký hiệu nhị phân; vì vậy nút thứ một triệu hóa ra là $11110100001000111111$. Nhưng nút thứ một triệu của $T_\infty$ theo *thứ tự sau* (postorder) là gì?
- **20.** $[M20]$ Hãy lập các hàm sinh $g$ và $h$ sao cho Thuật toán F tìm thấy đúng $[z^N]\,g(z)$ tổ hợp khả thi và thực hiện phép gán $t \leftarrow t + 1$ đúng $[z^N]\,h(z)$ lần.
- **21.** $[M22]$ (Joan E. Miller, 1971.) Chứng minh quy luật tổ hợp đan dấu (30).
- **22.** $[M23]$ Tổ hợp cửa xoay thứ một triệu được thăm bởi Thuật toán R là gì khi $t$ bằng (a) $2$? (b) $3$? (c) $4$? (d) $5$? (e) $1000000$?
- **23.** $[M23]$ Giả sử chúng ta bổ sung vào Thuật toán R bằng cách đặt $j \leftarrow t + 1$ ở bước R1, và $j \leftarrow 1$ nếu R3 đi trực tiếp đến R2. Tìm phân phối xác suất của $j$, và giá trị trung bình của nó. Điều này hàm ý gì về thời gian chạy của thuật toán?

<!-- [Vol. 4A | Book Page 382 | PDF Page 399] -->
<a id="page-382"></a>

- **► 24.** $[M25]$ (W. H. Payne, 1974.) Tiếp tục bài tập trước, gọi $j_k$ là giá trị của $j$ trong lần thăm thứ $k$ bởi Thuật toán R. Chỉ ra rằng $|j_{k+1} - j_k| \le 2$, và giải thích cách làm cho thuật toán trở thành không vòng lặp bằng cách khai thác tính chất này.
- **25.** $[M35]$ Gọi $c_t \dots c_2 c_1$ và $c'_t \dots c'_2 c'_1$ là các tổ hợp thứ $N$ và thứ $N'$ được sinh bởi phương pháp cửa xoay, Thuật toán R. Nếu tập hợp $C = \{c_t, \dots, c_2, c_1\}$ có $m > 0$ phần tử không nằm trong $C' = \{c'_t, \dots, c'_2, c'_1\}$, hãy chứng minh rằng $|N - N'| > \sum_{k=1}^{m-1} \binom{2k}{k-1}$.
- **26.** $[26]$ Các phần tử của mã Gray phản xạ *tam phân* có những tính chất tương tự như mã Gray cửa xoay $\Gamma_{st}$ không, nếu chúng ta chỉ trích xuất các bộ $n$ phần tử $a_{n-1} \dots a_1 a_0$ sao cho (a) $a_{n-1} + \dots + a_1 + a_0 = t$? (b) $\{a_{n-1}, \dots, a_1, a_0\} = \{r \cdot 0, s \cdot 1, t \cdot 2\}$?
- **► 27.** $[25]$ Chỉ ra rằng có một cách đơn giản để sinh mọi tổ hợp gồm *tối đa* $t$ phần tử của $\{0, 1, \dots, n - 1\}$, chỉ sử dụng các bước chuyển kiểu mã Gray $0 \leftrightarrow 1$ và $01 \leftrightarrow 10$. (Nói cách khác, mỗi bước chỉ nên hoặc chèn một phần tử mới, xóa một phần tử, hoặc dịch chuyển một phần tử một lượng $\pm 1$.) Ví dụ,
$$0000,\ 0001,\ 0011,\ 0010,\ 0110,\ 0101,\ 0100,\ 1100,\ 1010,\ 1001,\ 1000$$
  là một dãy như vậy khi $n = 4$ và $t = 2$. *Gợi ý:* Hãy nghĩ đến trò chơi vòng Cửu liên hoàn (Chinese rings).
- **28.** $[M21]$ Đúng hay sai: Một danh sách các $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$ ở dạng xâu bit có thứ tự genlex khi và chỉ khi các danh sách dạng chỉ số tương ứng $b_s \dots b_2 b_1$ (cho các số $0$) và $c_t \dots c_2 c_1$ (cho các số $1$) đều có thứ tự genlex.
- **► 29.** $[M28]$ (P. J. Chase.) Cho một xâu trên các ký hiệu `+`, `-`, và `0`, ta nói rằng một *khối R* (R-block) là một xâu con có dạng $\mathtt{-}^{k+1}$ đứng ngay sau `0` và không có `-` theo sau; một *khối L* (L-block) là một xâu con có dạng $\mathtt{+-}^k$ có `0` theo sau; trong cả hai trường hợp $k \ge 0$. Ví dụ, xâu `-`$\boxed{\mathtt{+}} \mathtt{00++--+}\boxed{\mathtt{+-}}\mathtt{000}\boxed{\mathtt{-}}$ có hai khối L và một khối R, được tô khung. Lưu ý rằng các khối không thể chồng lấn lên nhau.

  Ta tạo *phần tử kế tiếp* (successor) của một xâu như vậy như sau, bất cứ khi nào có ít nhất một khối hiện diện: Thay thế $\mathtt{0-}^{k+1}$ cực phải bằng $\mathtt{-+}^k\mathtt{0}$, nếu khối cực phải là một khối R; ngược lại thay thế $\mathtt{+-}^k\mathtt{0}$ cực phải bằng $\mathtt{0+}^{k+1}$. Đồng thời đảo dấu của dấu đầu tiên (nếu có) xuất hiện ở bên phải khối vừa được thay đổi. Ví dụ,
$$\mathtt{-}\boxed{\mathtt{+}}\mathtt{00++-} \to \mathtt{-0}\boxed{\mathtt{+}}\mathtt{0}\boxed{\mathtt{-}}\mathtt{+-} \to \mathtt{-0}\boxed{\mathtt{+-}}\mathtt{0}\boxed{\mathtt{--}} \to \mathtt{-0+--}\boxed{\mathtt{+}}\mathtt{0} \to \mathtt{-0}\boxed{\mathtt{+--}}\mathtt{0+} \to \mathtt{-00+++-},$$
  trong đó ký hiệu $\alpha \to \beta$ có nghĩa là $\beta$ là phần tử kế tiếp của $\alpha$.
  - a) Những xâu nào không có khối nào (và do đó không có phần tử kế tiếp)?
  - b) Có thể có một chu trình các xâu với $\alpha_0 \to \alpha_1 \to \dots \to \alpha_{k-1} \to \alpha_0$ không?
  - c) Chứng minh rằng nếu $\alpha \to \beta$ thì $-\beta \to -\alpha$, trong đó "$-$" có nghĩa là "đảo tất cả các dấu." (Do đó mỗi xâu có tối đa một phần tử liền trước.)
  - d) Chỉ ra rằng nếu $\alpha_0 \to \alpha_1 \to \dots \to \alpha_k$ và $k > 0$, các xâu $\alpha_0$ và $\alpha_k$ không có tất cả các số `0` của chúng ở cùng các vị trí. (Do đó, nếu $\alpha_0$ có $s$ dấu và $t$ số không, $k$ phải nhỏ hơn $\binom{s+t}{t}$.)
  - e) Chứng minh rằng mọi xâu $\alpha$ có $s$ dấu và $t$ số không đều thuộc về đúng một dây xích $\alpha_0 \to \alpha_1 \to \dots \to \alpha_{\binom{s+t}{t}-1}$.
- **30.** $[M32]$ Bài tập trước định nghĩa $2^s$ cách để sinh mọi tổ hợp gồm $s$ số $0$ và $t$ số $1$, thông qua ánh xạ $\mathtt{+} \mapsto 0$, $\mathtt{-} \mapsto 0$, và $\mathtt{0} \mapsto 1$. Chỉ ra rằng mỗi cách trong số này là một dãy genlex thuần nhất, có thể định nghĩa được bằng một hệ thức truy hồi thích hợp. Dãy của Chase (37) có phải là một trường hợp đặc biệt của phép dựng tổng quát này không?
- **31.** $[M23]$ Có thể có bao nhiêu danh sách genlex của các $(s, t)$-tổ hợp ở (a) dạng xâu bit $a_{n-1} \dots a_1 a_0$? (b) dạng danh sách chỉ số $c_t \dots c_2 c_1$?

<!-- [Vol. 4A | Book Page 383 | PDF Page 400] -->
<a id="page-383"></a>

- **► 32.** $[M32]$ Có bao nhiêu danh sách genlex của các xâu $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$ (a) có tính chất cửa xoay? (b) là thuần nhất?
- **33.** $[HM33]$ Có bao nhiêu danh sách genlex trong bài tập 31(b) là gần hoàn hảo?
- **34.** $[M32]$ Tiếp tục bài tập 33, hãy giải thích cách tìm các lược đồ như vậy sao cho gần với sự hoàn hảo nhất có thể, theo nghĩa là số lượng các bước chuyển "không hoàn hảo" $c_j \leftarrow c_j \pm 2$ được cực tiểu hóa, khi $s$ và $t$ không quá lớn.
- **35.** $[M26]$ Có bao nhiêu bước của dãy Chase $C_{st}$ sử dụng một bước chuyển không hoàn hảo?
- **► 36.** $[M21]$ Chứng minh rằng phương pháp (39) thực hiện phép toán $j \leftarrow j + 1$ tổng cộng đúng $\binom{s+t}{t} - 1$ lần khi nó sinh mọi $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$, với bất kỳ lược đồ genlex cho trước nào dành cho các tổ hợp ở dạng xâu bit.
- **► 37.** $[27]$ Thuật toán nào thu được khi phương pháp genlex tổng quát (39) được sử dụng để tạo ra các $(s, t)$-tổ hợp $a_{n-1} \dots a_1 a_0$ theo (a) thứ tự từ điển? (b) thứ tự cửa xoay của Thuật toán R? (c) thứ tự thuần nhất của (31)?
- **38.** $[26]$ Thiết kế một thuật toán genlex giống như Thuật toán C cho dãy *đảo ngược* $C_{st}^R$.
- **39.** $[M21]$ Khi $s = 12$ và $t = 14$, có bao nhiêu tổ hợp đứng trước xâu bit $11001001000011111101101010$ trong dãy Chase $C_{st}$? (Xem (41).)
- **40.** $[M22]$ Tổ hợp thứ một triệu trong dãy Chase $C_{st}$ là gì, khi $s = 12$ và $t = 14$?
- **41.** $[M27]$ Chỉ ra rằng tồn tại một hoán vị $c(0), c(1), c(2), \dots$ của các số nguyên không âm sao cho các phần tử của dãy Chase $C_{st}$ thu được bằng cách lấy phần bù của $s + t$ bit có trọng số thấp nhất của các phần tử $c(k)$ với $0 \le k < 2^{s+t}$ có trọng số $\nu(c(k)) = s$. (Như vậy dãy $\overline{c}(0), \dots, \overline{c}(2^n - 1)$ chứa, dưới dạng các dãy con, tất cả các $C_{st}$ mà $s + t = n$, giống hệt như mã nhị phân Gray $g(0), \dots, g(2^n - 1)$ chứa tất cả các dãy cửa xoay $\Gamma_{st}$.) Giải thích cách tính biểu diễn nhị phân $c(k) = (\dots a_2 a_1 a_0)_2$ từ biểu diễn nhị phân $k = (\dots b_2 b_1 b_0)_2$.
- **42.** $[HM34]$ Sử dụng các hàm sinh có dạng $\sum_{s,t} g_{st} w^s z^t$ để phân tích từng bước của Thuật toán C.
- **43.** $[20]$ Chứng minh hoặc bác bỏ: Nếu $s(x)$ và $p(x)$ ký hiệu tương ứng phần tử kế tiếp và phần tử liền trước của $x$ theo thứ tự endo, thì $s(x + 1) = p(x) + 1$.
- **► 44.** $[M21]$ Gọi $C_t(n) - 1$ là dãy thu được từ $C_t(n)$ bằng cách gạch bỏ mọi tổ hợp có $c_1 = 0$, sau đó thay thế $c_t \dots c_1$ bằng $(c_t - 1) \dots (c_1 - 1)$ trong các tổ hợp còn lại. Chỉ ra rằng $C_t(n) - 1$ là gần hoàn hảo.
- **45.** $[32]$ Khai thác thứ tự endo và các khai triển được phác thảo trong (44) để sinh các tổ hợp $c_t \dots c_2 c_1$ của dãy Chase $C_t(n)$ bằng một thủ tục không đệ quy.
- **► 46.** $[33]$ Xây dựng một thuật toán không đệ quy cho các tổ hợp đối ngẫu $b_s \dots b_2 b_1$ của dãy Chase $C_{st}$, tức là cho các vị trí của các số $0$ trong $a_{n-1} \dots a_1 a_0$.
- **47.** $[26]$ Cài đặt phương pháp hoán vị đa tập hợp gần hoàn hảo của (46) và (47).
- **48.** $[M21]$ Giả sử $\alpha_0, \alpha_1, \dots, \alpha_{N-1}$ là một danh sách bất kỳ của các hoán vị của đa tập hợp $\{s_1 \cdot 1, \dots, s_d \cdot d\}$, trong đó $\alpha_k$ khác với $\alpha_{k+1}$ bởi phép đổi chỗ hai phần tử. Gọi $\beta_0, \dots, \beta_{M-1}$ là một danh sách cửa xoay bất kỳ cho các $(s, t)$-tổ hợp, trong đó $s = s_0$, $t = s_1 + \dots + s_d$, và $M = \binom{s+t}{t}$. Sau đó gọi $\Lambda_j$ là danh sách gồm $M$ phần tử thu được bằng cách bắt đầu với $\alpha_j \uparrow \beta_0$ và áp dụng các phép trao đổi cửa xoay; ở đây $\alpha \uparrow \beta$ ký hiệu xâu thu được bằng cách thay thế các phần tử của $\alpha$ vào chỗ của các số $1$ trong $\beta$, bảo toàn thứ tự từ trái sang phải. Ví dụ, nếu $\beta_0, \dots, \beta_{M-1}$ là $0110, 0101, 1100, 1001, 0011, 1010$, và nếu $\alpha_j = 12$, thì $\Lambda_j$ là $0120, 0102, 1200, 1002, 0012, 1020$. (Danh sách cửa xoay *không* nhất thiết phải thuần nhất.)

<!-- [Vol. 4A | Book Page 384 | PDF Page 401] -->
<a id="page-384"></a>

  Chứng minh rằng danh sách (47) chứa tất cả các hoán vị của $\{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$, và các hoán vị kề nhau khác nhau bởi phép đổi chỗ hai phần tử.
- **49.** $[HM23]$ Nếu $q$ là một căn nguyên thủy bậc $m$ của đơn vị, chẳng hạn như $e^{2\pi i/m}$, hãy chỉ ra rằng
$$\binom{n}{k}_q = \binom{\lfloor n/m \rfloor}{\lfloor k/m \rfloor} \binom{n \bmod m}{k \bmod m}_q.$$
- **► 50.** $[HM25]$ Mở rộng công thức của bài tập trước cho các hệ số *$q$-đa thức* ($q$-multinomial coefficients)
$$\binom{n_1 + \dots + n_t}{n_1, \dots, n_t}_q.$$
- **51.** $[25]$ Tìm tất cả các đường đi Hamilton trong đồ thị có các đỉnh là các hoán vị của $\{0, 0, 0, 1, 1, 1\}$ có quan hệ với nhau qua phép chuyển vị kề nhau. Những đường đi nào trong số đó tương đương với nhau dưới các phép toán đổi chỗ các số $0$ với các số $1$ và/hoặc phép đối xứng gương trái-phải?
- **52.** $[M37]$ Tổng quát hóa Định lý P, hãy tìm điều kiện cần và đủ để mọi hoán vị của đa tập hợp $\{s_0 \cdot 0, \dots, s_d \cdot d\}$ có thể được sinh bởi các phép chuyển vị kề nhau $a_j a_{j-1} \leftrightarrow a_{j-1} a_j$.
- **53.** $[M46]$ (D. H. Lehmer, 1965.) Giả sử $N$ hoán vị của $\{s_0 \cdot 0, \dots, s_d \cdot d\}$ không thể được sinh bởi một lược đồ hoàn hảo, bởi vì $(N + x)/2$ trong số chúng có một số chẵn các nghịch thế, với $x \ge 2$. Liệu có thể sinh tất cả chúng bằng một dãy gồm $N + x - 2$ phép đổi chỗ kề nhau $a_{\delta_k} \leftrightarrow a_{\delta_k - 1}$ với $1 \le k < N + x - 1$, trong đó $x - 1$ trường hợp là các "nhánh cụt" (spurs) với $\delta_k = \delta_{k-1}$ đưa chúng ta quay trở lại hoán vị vừa mới thấy không? Ví dụ, một dãy thích hợp $\delta_1 \dots \delta_{94}$ cho $90$ hoán vị của $\{0, 0, 1, 1, 2, 2\}$, trong đó $x = \binom{2+2+2}{2, 2, 2}_{-1} = 6$, là $234535432523451\alpha 42\alpha^R 51\alpha 42\alpha^R 51\alpha 4$, với $\alpha = 45352542345355$, nếu ta bắt đầu với $a_5 a_4 a_3 a_2 a_1 a_0 = 221100$.
- **54.** $[M40]$ Với những giá trị nào của $s$ và $t$ thì mọi $(s, t)$-tổ hợp đều có thể được sinh nếu chúng ta cho phép các phép hoán đổi vòng quanh hai đầu $a_{n-1} \leftrightarrow a_0$ bên cạnh các phép đổi chỗ kề nhau $a_j \leftrightarrow a_{j-1}$?
- **► 55.** $[33]$ (Frank Ruskey, 2004.) (a) Chỉ ra rằng mọi $(s, t)$-tổ hợp $a_{s+t-1} \dots a_1 a_0$ có thể được sinh một cách hiệu quả bằng cách thực hiện các phép quay vòng liên tiếp $a_j a_{j-1} \dots a_0 \leftarrow a_{j-1} \dots a_0 a_j$. (b) Những lệnh `MMIX` nào sẽ đưa $(a_{s+t-1} \dots a_1 a_0)_2$ đến phần tử kế tiếp của nó, khi $s + t < 64$?
- **56.** $[M49]$ (Buck và Wiedemann, 1984.) Liệu mọi $(t, t)$-tổ hợp $a_{2t-1} \dots a_1 a_0$ có thể được sinh bằng cách lặp đi lặp lại việc hoán đổi $a_0$ với một phần tử nào khác không?
- **► 57.** $[22]$ (Frank Ruskey.) Một người chơi đàn dương cầm có thể lướt qua tất cả các hợp âm $4$ nốt có thể có trải rộng tối đa một quãng tám, mỗi lần chỉ thay đổi một ngón tay không? Đây là bài toán sinh mọi tổ hợp $c_t \dots c_1$ sao cho $n > c_t > \dots > c_1 \ge 0$ và $c_t - c_1 < m$, trong đó $t = 4$ và (a) $m = 8$, $n = 52$ nếu ta chỉ xét các phím trắng của bàn phím đàn dương cầm; (b) $m = 13$, $n = 88$ nếu ta xét cả các phím đen.
- **58.** $[20]$ Xét bài toán người chơi đàn dương cầm của bài tập 57 với điều kiện bổ sung là các hợp âm không chứa các nốt kề nhau. (Nói cách khác, $c_{j+1} > c_j + 1$ với $t > j \ge 1$. Những hợp âm như vậy thường hài hòa hơn.)
- **59.** $[M25]$ Có tồn tại một lời giải *hoàn hảo* cho bài toán người chơi đàn dương cầm $4$ nốt, trong đó mỗi bước di chuyển một ngón tay sang một phím *kề cạnh* không?
- **60.** $[23]$ Thiết kế một thuật toán để sinh tất cả các phân hoạch có thứ tự *bị chặn*
$$t = r_s + \dots + r_1 + r_0, \qquad \text{trong đó } 0 \le r_j \le m_j \text{ với } s \ge j \ge 0.$$
- **61.** $[32]$ Chỉ ra rằng mọi phân hoạch có thứ tự bị chặn đều có thể được sinh bằng cách chỉ thay đổi hai trong số các phần ở mỗi bước.

<!-- [Vol. 4A | Book Page 385 | PDF Page 402] -->
<a id="page-385"></a>

- **► 62.** $[M27]$ Một *bảng ngẫu nhiên* (contingency table) là một ma trận $m \times n$ gồm các số nguyên không âm $(a_{ij})$ có tổng các hàng cho trước $r_i = \sum_{j=1}^n a_{ij}$ và tổng các cột cho trước $c_j = \sum_{i=1}^m a_{ij}$, trong đó $r_1 + \dots + r_m = c_1 + \dots + c_n$.
  - a) Chỉ ra rằng các bảng ngẫu nhiên $2 \times n$ tương đương với các phân hoạch có thứ tự bị chặn.
  - b) Đâu là bảng ngẫu nhiên lớn nhất theo thứ tự từ điển cho $(r_1, \dots, r_m; c_1, \dots, c_n)$, khi các phần tử ma trận được đọc theo từng hàng từ trái sang phải và từ trên xuống dưới, cụ thể là theo thứ tự $(a_{11}, a_{12}, \dots, a_{1n}, a_{21}, a_{22}, \dots, a_{2n}, \dots, a_{m1}, a_{m2}, \dots, a_{mn})$?
  - c) Đâu là bảng ngẫu nhiên lớn nhất theo thứ tự từ điển cho $(r_1, \dots, r_m; c_1, \dots, c_n)$, khi các phần tử ma trận được đọc theo từng cột từ trên xuống dưới và từ trái sang phải, cụ thể là theo thứ tự $(a_{11}, a_{21}, \dots, a_{m1}, a_{12}, a_{22}, \dots, a_{m2}, \dots, a_{1n}, a_{2n}, \dots, a_{mn})$?
  - d) Đâu là bảng ngẫu nhiên nhỏ nhất theo thứ tự từ điển cho $(r_1, \dots, r_m; c_1, \dots, c_n)$, theo nghĩa từng hàng và theo nghĩa từng cột?
  - e) Giải thích cách sinh tất cả các bảng ngẫu nhiên cho $(r_1, \dots, r_m; c_1, \dots, c_n)$ theo thứ tự từ điển.
- **63.** $[M41]$ Chỉ ra rằng mọi bảng ngẫu nhiên cho $(r_1, \dots, r_m; c_1, \dots, c_n)$ đều có thể được sinh bằng cách thay đổi đúng bốn phần tử của ma trận ở mỗi bước.
- **► 64.** $[M30]$ Xây dựng một chu trình Gray genlex cho tất cả $2^s \binom{s+t}{t}$ *siêu lập phương con* (subcubes) có $s$ chữ số và $t$ dấu hoa thị, chỉ sử dụng các phép biến đổi $*0 \leftrightarrow 0*$, $*1 \leftrightarrow 1*$, $0 \leftrightarrow 1$. Ví dụ, một chu trình như vậy khi $s = t = 2$ là
$$\begin{aligned}
(&00**,\ 01**,\ 0*1*,\ 0**1,\ 0**0,\ 0*0*,\ *00*,\ *01*,\ *0*1,\ *0*0,\ **00,\ **01, \\
&\qquad\qquad **11,\ **10,\ *1*0,\ *1*1,\ *11*,\ *10*,\ 1*0*,\ 1**0,\ 1**1,\ 1*1*,\ 11**,\ 10**).
\end{aligned}$$
- **65.** $[M40]$ Đếm tổng số đường đi Gray genlex trên các siêu lập phương con chỉ sử dụng các phép biến đổi được cho phép trong bài tập 64. Có bao nhiêu đường đi trong số đó là chu trình?
- **► 66.** $[22]$ Cho $n \ge t \ge 0$, hãy chỉ ra rằng tồn tại một đường đi Gray đi qua tất cả các cơ sở chính tắc $(\alpha_1, \dots, \alpha_t)$ của bài tập 12, chỉ thay đổi một bit ở mỗi bước. Ví dụ, một đường đi như vậy khi $n = 3$ và $t = 2$ là
$$\begin{matrix} 001 \\ 010 \end{matrix}, \quad \begin{matrix} 101 \\ 010 \end{matrix}, \quad \begin{matrix} 101 \\ 110 \end{matrix}, \quad \begin{matrix} 001 \\ 110 \end{matrix}, \quad \begin{matrix} 001 \\ 100 \end{matrix}, \quad \begin{matrix} 011 \\ 100 \end{matrix}, \quad \begin{matrix} 010 \\ 100 \end{matrix}.$$
- **67.** $[46]$ Xét các cấu hình Ising của bài tập 13 mà ở đó $a_0 = 0$. Cho trước $n$, $t$, và $r$, có tồn tại một chu trình Gray cho các cấu hình này mà trong đó mọi bước chuyển đều có dạng $0^k 1 \leftrightarrow 1 0^k$ hoặc $0 1^k \leftrightarrow 1^k 0$ không? Ví dụ, trong trường hợp $n = 9$, $t = 5$, $r = 6$, có một chu trình duy nhất
$$(010101110,\ 010110110,\ 011010110,\ 011011010,\ 011101010,\ 010111010).$$
- **68.** $[M01]$ Nếu $\alpha$ là một $t$-tổ hợp, thì (a) $\partial^t \alpha$ là gì? (b) $\partial^{t+1} \alpha$ là gì?
- **► 69.** $[M22]$ Tập hợp $A$ gồm các $t$-tổ hợp nhỏ nhất mà $|\partial A| < |A|$ có kích thước bằng bao nhiêu?
- **70.** $[M25]$ Giá trị lớn nhất của $\kappa_t N - N$, với $N \ge 0$, là bao nhiêu?
- **71.** $[M20]$ Một đồ thị có một triệu cạnh có thể có bao nhiêu $t$-đồ thị đầy đủ con ($t$-cliques)?
- **► 72.** $[M22]$ Chỉ ra rằng nếu $N$ có biểu diễn tổ hợp bậc $t$ (57), thì có một cách dễ dàng để tìm biểu diễn tổ hợp bậc $s$ của phần bù $M = \binom{s+t}{t} - N$, bất cứ khi nào $N < \binom{s+t}{t}$. Suy ra (63) như một hệ quả.
- **73.** $[M23]$ (A. J. W. Hilton, 1976.) Cho $A$ là một tập hợp các $s$-tổ hợp và $B$ là một tập hợp các $t$-tổ hợp, cả hai đều chứa trong $U = \{0, \dots, n - 1\}$ trong đó $n \ge s + t$. Chỉ ra rằng nếu $A$ và $B$ *giao chéo nhau* (cross-intersecting), theo nghĩa là $\alpha \cap \beta \ne \emptyset$ với mọi $\alpha \in A$ và $\beta \in B$, thì các tập hợp $Q_{Mns}$ và $Q_{Nnt}$ được định nghĩa trong Định lý K cũng vậy, trong đó $M = |A|$ và $N = |B|$.

<!-- [Vol. 4A | Book Page 386 | PDF Page 403] -->
<a id="page-386"></a>

- **74.** $[M21]$ $|\varrho P_{Nt}|$ và $|\varrho Q_{Nnt}|$ trong Định lý K bằng bao nhiêu?
- **75.** $[M20]$ Vế phải của (60) không phải lúc nào cũng là biểu diễn tổ hợp bậc $(t - 1)$ của $\kappa_t N$, bởi vì $v - 1$ có thể bằng không. Tuy nhiên, hãy chỉ ra rằng một số nguyên dương $N$ có tối đa hai biểu diễn nếu ta cho phép $v = 0$ trong (57), và cả hai biểu diễn đó đều mang lại cùng một giá trị $\kappa_t N$ theo (60). Do đó
$$\kappa_k \kappa_{k+1} \dots \kappa_t N = \binom{n_t}{k-1} + \binom{n_{t-1}}{k-2} + \dots + \binom{n_v}{k - 1 + v - t} \qquad \text{với } 1 \le k \le t.$$
- **76.** $[M20]$ Tìm một công thức đơn giản cho $\kappa_t(N + 1) - \kappa_t N$.
- **► 77.** $[M26]$ Chứng minh các tính chất sau đây của các hàm $\kappa$ bằng cách biến đổi các hệ số nhị thức, không giả sử Định lý K:
  - a) $\kappa_t(M + N) \le \kappa_t M + \kappa_t N$.
  - b) $\kappa_t(M + N) \le \max(\kappa_t M, N) + \kappa_{t-1} N$.
  *Gợi ý:* $\binom{m_t}{t} + \dots + \binom{m_1}{1} + \binom{n_t}{t} + \dots + \binom{n_1}{1}$ bằng $\binom{m_t \vee n_t}{t} + \dots + \binom{m_1 \vee n_1}{1} + \binom{m_t \wedge n_t}{t} + \dots + \binom{m_1 \wedge n_1}{1}$, trong đó $\vee$ và $\wedge$ ký hiệu max và min.
- **78.** $[M22]$ Chỉ ra rằng Định lý K dễ dàng suy ra từ bất đẳng thức (b) trong bài tập trước. Ngược lại, cả hai bất đẳng thức đều là các hệ quả đơn giản của Định lý K. *Gợi ý:* Một tập hợp $A$ bất kỳ gồm các $t$-tổ hợp có thể được viết là $A = A_1 + A_0 0$, trong đó $A_1 = \{\, \alpha \in A \mid 0 \notin \alpha \,\}$.
- **79.** $[M23]$ Chứng minh rằng nếu $t \ge 2$, ta có $M \ge \mu_t N$ khi và chỉ khi $M + \lambda_{t-1} M \ge N$.
- **80.** $[HM26]$ (L. Lovász, 1979.) Hàm số $\binom{x}{t}$ tăng đơn điệu từ $0$ đến $\infty$ khi $x$ tăng từ $t - 1$ đến $\infty$; do đó ta có thể định nghĩa
$$\underline{\kappa}_t N = \binom{x}{t-1}, \qquad \text{nếu } N = \binom{x}{t} \text{ và } x \ge t - 1.$$
  Chứng minh rằng $\kappa_t N \ge \underline{\kappa}_t N$ với mọi số nguyên $t \ge 1$ và $N \ge 0$. *Gợi ý:* Đẳng thức xảy ra khi $x$ là một số nguyên.
- **► 81.** $[M27]$ Chỉ ra rằng kích thước bóng nhỏ nhất trong Định lý M được cho bởi (64).
- **82.** $[HM31]$ Hàm Takagi của Hình 47 được định nghĩa với $0 \le x \le 1$ bởi công thức
$$\tau(x) = \sum_{k=1}^\infty \int_0^x r_k(t)\,dt,$$
  trong đó $r_k(t) = (-1)^{\lfloor 2^k t \rfloor}$ là hàm Rademacher của phương trình 7.2.1.1–(16).
  - a) Chứng minh rằng $\tau(x)$ liên tục trên đoạn $[0 \mathinner{\ldotp\ldotp} 1]$, nhưng đạo hàm của nó không tồn tại tại bất kỳ điểm nào.
  - b) Chỉ ra rằng $\tau(x)$ là hàm liên tục duy nhất thỏa mãn
$$\tau(\tfrac{1}{2}x) = \tau(1 - \tfrac{1}{2}x) = \tfrac{1}{2}x + \tfrac{1}{2}\tau(x) \qquad \text{với } 0 \le x \le 1.$$
  - c) Giá trị tiệm cận của $\tau(\epsilon)$ khi $\epsilon$ nhỏ là gì?
  - d) Chứng minh rằng $\tau(x)$ là số hữu tỷ khi $x$ là số hữu tỷ.
  - e) Tìm tất cả các nghiệm của phương trình $\tau(x) = 1/2$.
  - f) Tìm tất cả các nghiệm của phương trình $\tau(x) = \max_{0 \le x \le 1} \tau(x)$.
- **83.** $[HM46]$ Xác định tập hợp $R$ gồm tất cả các số hữu tỷ $r$ sao cho phương trình $\tau(x) = r$ có không đếm được các nghiệm. Nếu $\tau(x)$ là số hữu tỷ và $x$ là số vô tỷ, có đúng là $\tau(x) \in R$ không? (*Cảnh báo:* Bài toán này có thể gây nghiện.)
- **84.** $[HM27]$ Nếu $T = \binom{2t-1}{t}$, hãy chứng minh công thức tiệm cận
$$\kappa_t N - N = \frac{T}{t} \left( \tau\!\left(\frac{N}{T}\right) + O\!\left(\frac{(\log t)^3}{t}\right) \right) \qquad \text{với } 0 \le N \le T.$$

<!-- [Vol. 4A | Book Page 387 | PDF Page 404] -->
<a id="page-387"></a>

- **85.** $[HM21]$ Liên hệ các hàm $\lambda_t N$ và $\mu_t N$ với hàm Takagi $\tau(x)$.
- **86.** $[M20]$ Chứng minh quy luật đối ngẫu độ trải/lõi, $X^{\sim+} = X^{\circ\sim}$.
- **87.** $[M21]$ Đúng hay sai: (a) $X \subseteq Y^\circ$ khi và chỉ khi $Y^\sim \subseteq X^{\sim\circ}$; (b) $X^{\circ+\circ} = X^\circ$; (c) $\alpha M \le N$ khi và chỉ khi $M \le \beta N$.
- **88.** $[M20]$ Giải thích tại sao thứ tự chéo lại hữu ích, bằng cách hoàn tất chứng minh của Bổ đề S.
- **89.** $[16]$ Tính các hàm $\alpha$ và $\beta$ cho hình xuyến $2 \times 2 \times 3$ (69).
- **90.** $[M22]$ Chứng minh bổ đề nén cơ bản, (85).
- **91.** $[M24]$ Chứng minh Định lý W cho các hình xuyến hai chiều $T(l, m)$, $l \le m$.
- **92.** $[M28]$ Gọi $x = x_1 \dots x_{n-1}$ là phần tử thứ $N$ của hình xuyến $T(m_1, \dots, m_{n-1})$, và gọi $S$ là tập hợp tất cả các phần tử của $T(m_1, \dots, m_{n-1}, m)$ thỏa mãn $\preceq x_1 \dots x_{n-1}(m - 1)$ theo thứ tự chéo. Nếu $N_a$ phần tử của $S$ có thành phần cuối cùng bằng $a$, với $0 \le a < m$, hãy chứng minh rằng $N_{m-1} = N$ và $N_{a-1} = \alpha N_a$ với $1 \le a < m$, trong đó $\alpha$ là hàm độ trải cho các tập chuẩn trong $T(m_1, \dots, m_{n-1})$.
- **93.** $[M25]$ (a) Tìm một giá trị $N$ mà kết luận của Định lý W bị sai khi các tham số $m_1, m_2, \dots, m_n$ chưa được sắp xếp theo thứ tự không giảm. (b) Chứng minh của định lý đó sử dụng giả thiết $m_1 \le m_2 \le \dots \le m_n$ ở chỗ nào?
- **94.** $[M20]$ Chỉ ra rằng nửa $\partial$ của Hệ quả C suy ra từ nửa $\varrho$. *Gợi ý:* Phần bù của các đa tổ hợp (92) đối với $U$ là $3211, 3210, 3200, 3110, 3100, 3000, 2110, 2100, 2000, 1100, 1000$.
- **95.** $[17]$ Giải thích tại sao Định lý K và M suy ra từ Hệ quả C.
- **► 96.** $[M22]$ Nếu $S$ là một dãy vô hạn $(s_0, s_1, s_2, \dots)$ gồm các số nguyên dương, đặt
$$\binom{S(n)}{k} = [z^k] \prod_{j=0}^{n-1} (1 + z + \dots + z^{s_j});$$
  như vậy $\binom{S(n)}{k}$ là hệ số nhị thức thông thường $\binom{n}{k}$ nếu $s_0 = s_1 = s_2 = \dots = 1$.

  Tổng quát hóa hệ thống số tổ hợp, hãy chỉ ra rằng mỗi số nguyên không âm $N$ có một biểu diễn duy nhất
$$N = \binom{S(n_t)}{t} + \binom{S(n_{t-1})}{t-1} + \dots + \binom{S(n_1)}{1}$$
  trong đó $n_t \ge n_{t-1} \ge \dots \ge n_1 \ge 0$ và $\{n_t, n_{t-1}, \dots, n_1\} \subseteq \{s_0 \cdot 0, s_1 \cdot 1, s_2 \cdot 2, \dots\}$. Sử dụng biểu diễn này để đưa ra một công thức đơn giản cho các số $|\partial P_{Nt}|$ trong Hệ quả C.
- **► 97.** $[M26]$ Nội dung chính của mục đã nhận xét rằng các đỉnh của một đa diện lồi có thể bị nhiễu nhẹ sao cho tất cả các mặt của nó đều là các đơn hình. Tổng quát, bất kỳ tập hợp các tổ hợp nào chứa bóng của tất cả các phần tử của nó được gọi là một *phức đơn hình* (simplicial complex); như vậy $C$ là một phức đơn hình khi và chỉ khi $\alpha \subseteq \beta$ và $\beta \in C$ kéo theo $\alpha \in C$, khi và chỉ khi $C$ là một i-đê-an thứ tự (order ideal) đối với quan hệ bao hàm tập hợp.

  *Vectơ kích thước* (size vector) của một phức đơn hình $C$ trên $n$ đỉnh là $(N_0, N_1, \dots, N_n)$ khi $C$ chứa đúng $N_t$ tổ hợp có kích thước $t$.
  - a) Vectơ kích thước của năm khối đa diện đều (tứ diện, lập phương, bát diện, thập nhị diện, và nhị thập diện) là gì, khi các đỉnh của chúng bị dịch chuyển nhẹ?
  - b) Xây dựng một phức đơn hình có vectơ kích thước $(1, 4, 5, 2, 0)$.
  - c) Tìm điều kiện cần và đủ để một vectơ kích thước cho trước $(N_0, N_1, \dots, N_n)$ là khả thi.
  - d) Chứng minh rằng $(N_0, \dots, N_n)$ là khả thi khi và chỉ khi vectơ "đối ngẫu" của nó $(\overline{N}_0, \dots, \overline{N}_n)$ là khả thi, trong đó ta định nghĩa $\overline{N}_t = \binom{n}{t} - N_{n-t}$.

<!-- [Vol. 4A | Book Page 388 | PDF Page 405] -->
<a id="page-388"></a>

  - e) Liệt kê tất cả các vectơ kích thước khả thi $(N_0, N_1, N_2, N_3, N_4)$ và các đối ngẫu của chúng. Những vectơ nào trong số đó là tự đối ngẫu (self-dual)?
- **98.** $[30]$ Tiếp tục bài tập 97, hãy tìm một cách hiệu quả để đếm các vectơ kích thước khả thi $(N_0, N_1, \dots, N_n)$ khi $n \le 100$.
- **99.** $[M25]$ Một *tập hợp phản chuỗi* (clutter) là một tập hợp $C$ gồm các tổ hợp không so sánh được với nhau, theo nghĩa là $\alpha \subseteq \beta$ và $\alpha, \beta \in C$ kéo theo $\alpha = \beta$. Vectơ kích thước của một clutter được định nghĩa như trong bài tập 97.
  - a) Tìm điều kiện cần và đủ để $(M_0, M_1, \dots, M_n)$ là vectơ kích thước của một clutter.
  - b) Liệt kê tất cả các vectơ kích thước như vậy trong trường hợp $n = 4$.
- **► 100.** $[M30]$ (Clements và Lindström.) Cho $A$ là một "đa phức đơn hình" (simplicial multicomplex), một tập hợp gồm các đa tập hợp con của đa tập hợp $U$ trong Hệ quả C với tính chất là $\partial A \subseteq A$. Tổng trọng số $\nu A = \sum \{\, |\alpha| \mid \alpha \in A \,\}$ có thể lớn đến mức nào khi $|A| = N$?
- **101.** $[M25]$ Nếu $f(x_1, \dots, x_n)$ là một công thức Boole, gọi $F(p)$ là xác suất để $f(x_1, \dots, x_n) = 1$ khi mỗi biến $x_j$ độc lập nhận giá trị $1$ với xác suất $p$.
  - a) Tính $G(p)$ và $H(p)$ cho các công thức Boole $g(w, x, y, z) = wxz \vee wyz \vee xy\bar{z}$, $h(w, x, y, z) = \bar{w}yz \vee xyz$.
  - b) Chỉ ra rằng tồn tại một hàm Boole *đơn điệu* $f(w, x, y, z)$ sao cho $F(p) = G(p)$, nhưng không tồn tại hàm nào như vậy với $F(p) = H(p)$. Giải thích cách kiểm tra điều kiện này trong trường hợp tổng quát.
- **102.** $[HM35]$ (F. S. Macaulay, 1927.) Một *i-đê-an đa thức* (polynomial ideal) $I$ theo các biến $\{x_1, \dots, x_s\}$ là một tập hợp các đa thức đóng kín dưới các phép toán cộng, nhân với một hằng số, và nhân với bất kỳ biến nào. Nó được gọi là *thuần nhất* (homogeneous) nếu nó bao gồm tất cả các tổ hợp tuyến tính của một tập hợp các đa thức thuần nhất, tức là các đa thức giống như $xy + z^2$ mà các hạng tử của chúng đều có cùng bậc. Gọi $N_t$ là số lượng tối đa các phần tử độc lập tuyến tính có bậc $t$ trong $I$. Ví dụ, nếu $s = 2$, tập hợp tất cả các đa thức $\alpha(x_0, x_1, x_2)(x_0 x_1^2 - 2x_1 x_2^2) + \beta(x_0, x_1, x_2) x_0 x_1 x_2^2$, trong đó $\alpha$ và $\beta$ chạy qua mọi đa thức có thể có theo $\{x_0, x_1, x_2\}$, là một i-đê-an đa thức thuần nhất với $N_0 = N_1 = N_2 = 0$, $N_3 = 1$, $N_4 = 4$, $N_5 = 9$, $N_6 = 15$, $\dots$.
  - a) Chứng minh rằng với bất kỳ i-đê-an $I$ nào như vậy, tồn tại một i-đê-an khác $I'$ mà trong đó tất cả các đa thức thuần nhất bậc $t$ đều là các tổ hợp tuyến tính của $N_t$ *đơn thức* (monomials) độc lập. (Một đơn thức là một tích của các biến, giống như $x_1^3 x_2 x_5^4$.)
  - b) Sử dụng Định lý M và (64) để chứng minh rằng $N_{t+1} \ge N_t + \kappa_s N_t$ với mọi $t \ge 0$.
  - c) Chỉ ra rằng $N_{t+1} > N_t + \kappa_s N_t$ chỉ xảy ra với một số hữu hạn giá trị $t$. (Phát biểu này tương đương với "định lý cơ sở của Hilbert", được chứng minh bởi David Hilbert trong *Göttinger Nachrichten* (1888), 450–457; *Math. Annalen* **36** (1890), 473–534.)
- **► 103.** $[M38]$ Bóng của một siêu lập phương con $a_1 \dots a_n$, trong đó mỗi $a_j$ hoặc là $0$ hoặc là $1$ hoặc là $*$, thu được bằng cách thay thế một dấu $*$ nào đó bằng $0$ hoặc $1$. Ví dụ,
$$\partial 0*11*0 = \{0011*0,\ 0111*0,\ 0*1100,\ 0*1110\}.$$
  Hãy tìm một tập hợp $P_{Nst}$ sao cho, nếu $A$ là một tập hợp bất kỳ gồm $N$ siêu lập phương con $a_1 \dots a_n$ có $s$ chữ số và $t$ dấu hoa thị, thì $|\partial A| \ge |P_{Nst}|$.
- **104.** $[M41]$ Bóng của một xâu nhị phân $a_1 \dots a_n$ thu được bằng cách xóa một trong các bit của nó. Ví dụ,
$$\partial 110010010 = \{10010010,\ 11010010,\ 11000010,\ 11001000,\ 11001010,\ 11001001\}.$$
  Hãy tìm một tập hợp $P_{Nn}$ sao cho, nếu $A$ là một tập hợp bất kỳ gồm $N$ xâu nhị phân $a_1 \dots a_n$, thì $|\partial A| \ge |P_{Nn}|$.

<!-- [Vol. 4A | Book Page 389 | PDF Page 406] -->
<a id="page-389"></a>

- **105.** $[M20]$ Một *chu trình vạn năng của các $t$-tổ hợp* (universal cycle of $t$-combinations) cho $\{0, 1, \dots, n - 1\}$ là một chu trình gồm $\binom{n}{t}$ số mà các khối gồm $t$ phần tử liên tiếp của nó chạy qua mọi $t$-tổ hợp $\{c_1, \dots, c_t\}$. Ví dụ,
$$(02145061320516243152630425364103546)$$
  là một chu trình vạn năng khi $t = 3$ và $n = 7$.

  Chứng minh rằng không thể có một chu trình như vậy trừ khi $\binom{n}{t}$ là một bội số của $n$.
- **106.** $[M21]$ (L. Poinsot, 1809.) Tìm một chu trình vạn năng "đẹp" của các $2$-tổ hợp cho $\{0, 1, \dots, 2m\}$. *Gợi ý:* Xét hiệu của các phần tử liên tiếp, $\bmod\ (2m + 1)$.
- **107.** $[22]$ (O. Terquem, 1849.) Định lý của Poinsot hàm ý rằng tất cả $28$ quân đô-mi-nô của một bộ "kép sáu" (double-six) truyền thống có thể được xếp thành một chu trình sao cho số chấm của các quân đô-mi-nô kề nhau khớp với nhau:

![Bài tập 107: Chu trình gồm 28 quân đô-mi-nô](../../assets/vol4a/v4a_p389_ex_107_dominoes.png)

  Có thể có bao nhiêu chu trình như vậy?
- **108.** $[M31]$ Tìm các chu trình vạn năng của các $3$-tổ hợp cho các tập hợp $\{0, \dots, n - 1\}$ khi $n \bmod 3 \ne 0$.
- **109.** $[M31]$ Tìm các chu trình vạn năng của *các $3$-đa tổ hợp* cho $\{0, 1, \dots, n - 1\}$ khi $n \bmod 3 \ne 0$ (tức là cho các tổ hợp $d_1 d_2 d_3$ được phép lặp). Ví dụ,
$$(00012241112330222344133340024440113)$$
  là một chu trình như vậy khi $n = 5$.
- **► 110.** $[26]$ *Cribbage* là một trò chơi được chơi với $52$ lá bài, trong đó mỗi lá bài có một chất ($\clubsuit$, $\diamondsuit$, $\heartsuit$, hoặc $\spadesuit$) và một mệnh giá ($\mathtt{A}$, $\mathtt{2}$, $\mathtt{3}$, $\mathtt{4}$, $\mathtt{5}$, $\mathtt{6}$, $\mathtt{7}$, $\mathtt{8}$, $\mathtt{9}$, $\mathtt{10}$, $\mathtt{J}$, $\mathtt{Q}$, hoặc $\mathtt{K}$). Người chơi trò này phải trở nên thành thạo trong việc tính điểm của một tổ hợp $5$ lá bài $C = \{c_1, c_2, c_3, c_4, c_5\}$, trong đó một lá bài $c_k$ được gọi là *lá bài mở đầu* (starter). Điểm số là tổng số điểm được tính như sau, cho mỗi tập con $S$ của $C$ và mỗi cách chọn $k$: Đặt $|S| = s$.
  - i) Mười lăm (Fifteens): Nếu $\sum \{\, v(c) \mid c \in S \,\} = 15$, trong đó $\bigl(v(\mathtt{A}), v(\mathtt{2}), v(\mathtt{3}), \dots, v(\mathtt{9}), v(\mathtt{10}), v(\mathtt{J}), v(\mathtt{Q}), v(\mathtt{K})\bigr) = (1, 2, 3, \dots, 9, 10, 10, 10, 10)$, được hai điểm.
  - ii) Đôi (Pairs): Nếu $s = 2$ và cả hai lá bài có cùng mệnh giá, được hai điểm.
  - iii) Sảnh (Runs): Nếu $s \ge 3$ và các mệnh giá liên tiếp nhau, đồng thời nếu $C$ không chứa một sảnh có độ dài $s + 1$, được $s$ điểm.
  - iv) Thùng (Flushes): Nếu $s = 4$ và tất cả các lá bài của $S$ có cùng chất, đồng thời nếu $c_k \notin S$, được $4 + [c_k \text{ có cùng chất với các lá bài kia}]$.
  - v) Nobs: Nếu $s = 1$ và $c_k \notin S$, được $1$ điểm nếu lá bài đó là $\mathtt{J}$ có cùng chất với $c_k$.

  Ví dụ, nếu bạn cầm $\{\mathtt{J}\clubsuit, \mathtt{5}\clubsuit, \mathtt{5}\diamondsuit, \mathtt{6}\heartsuit\}$ và nếu $\mathtt{4}\clubsuit$ là lá bài mở đầu, bạn ghi được $4 \times 2$ điểm cho các tổng mười lăm, $2$ điểm cho một đôi, $2 \times 3$ điểm cho các sảnh, cộng với $1$ điểm cho nobs, tổng cộng là $17$ điểm.

  Có chính xác bao nhiêu tổ hợp và cách chọn lá bài mở đầu dẫn đến số điểm là $x$ điểm, với $x = 0, 1, 2, \dots$?
- **► 111.** $[M26]$ (P. Erdős, C. Ko, và R. Rado.) Giả sử $A$ là một tập hợp các $r$-tổ hợp của một tập hợp $n$ phần tử, với $\alpha \cap \beta \ne \emptyset$ bất cứ khi nào $\alpha, \beta \in A$. Chỉ ra rằng $|A| \le \binom{n-1}{r-1}$, nếu $r \le n/2$. *Gợi ý:* Xét $\partial^{n-2r} B$, trong đó $B$ là tập hợp các phần bù của $A$.
