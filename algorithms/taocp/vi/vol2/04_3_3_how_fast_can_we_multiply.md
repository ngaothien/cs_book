<!-- [Vol. 2 | Book Page 294 | PDF Page 306] -->

### \*4.3.3. Chúng ta có thể nhân nhanh đến mức nào?

Thủ tục thông thường cho phép nhân trong các hệ thống số theo vị trí, Thuật toán 4.3.1M, đòi hỏi xấp xỉ $cmn$ phép toán để nhân một số $m$ chữ số với một số $n$ chữ số, trong đó $c$ là một hằng số. Trong phần này, để thuận tiện chúng ta hãy giả sử rằng $m = n$, và chúng ta hãy xem xét câu hỏi sau đây: *Phải chăng mọi thuật toán máy tính tổng quát để nhân hai số $n$ chữ số đều đòi hỏi thời gian thực thi tỷ lệ với $n^2$, khi $n$ tăng lên?*

(Trong câu hỏi này, một thuật toán "tổng quát" có nghĩa là một thuật toán chấp nhận đầu vào gồm số $n$ và hai số $n$ chữ số tùy ý trong ký hiệu theo vị trí; thuật toán phải xuất ra tích của chúng dưới dạng theo vị trí. Chắc chắn nếu chúng ta được phép chọn một thuật toán khác nhau cho mỗi giá trị của $n$, câu hỏi sẽ không có gì thú vị, vì phép nhân có thể được thực hiện cho bất kỳ giá trị cụ thể nào của $n$ bằng một phép toán "tra bảng" trong một bảng khổng lồ nào đó. Thuật ngữ "thuật toán máy tính" ngụ ý một thuật toán thích hợp để cài đặt trên một máy tính số giống như `MIX`, và thời gian thực thi là thời gian cần thiết để thực hiện thuật toán trên một máy tính như vậy.)

#### A. Các phương pháp số (Digital methods)

Câu trả lời cho câu hỏi trên, khá đáng ngạc nhiên, lại là "Không", và trên thực tế không quá khó để thấy tại sao. Để thuận tiện, trong suốt phần này chúng ta hãy giả sử rằng chúng ta đang làm việc với các số nguyên được biểu diễn trong ký hiệu nhị phân. Nếu chúng ta có hai số $2n$-bit $u = (u_{2n-1} \dots u_1 u_0)_2$ và $v = (v_{2n-1} \dots v_1 v_0)_2$, chúng ta có thể viết

$$u = 2^n U_1 + U_0, \qquad v = 2^n V_1 + V_0, \tag{1}$$

<!-- [Vol. 2 | Book Page 295 | PDF Page 307] -->

trong đó $U_1 = (u_{2n-1} \dots u_n)_2$ là "nửa có nghĩa nhất" của số $u$ và $U_0 = (u_{n-1} \dots u_0)_2$ là "nửa ít có nghĩa nhất"; tương tự $V_1 = (v_{2n-1} \dots v_n)_2$ và $V_0 = (v_{n-1} \dots v_0)_2$. Bây giờ chúng ta có

$$uv = (2^{2n} + 2^n) U_1 V_1 + 2^n (U_1 - U_0)(V_0 - V_1) + (2^n + 1) U_0 V_0. \tag{2}$$

Công thức này quy bài toán nhân các số $2n$-bit về ba phép nhân các số $n$-bit, cụ thể là $U_1 V_1$, $(U_1 - U_0)(V_0 - V_1)$, và $U_0 V_0$, cộng thêm một số phép toán dịch và cộng đơn giản.

Công thức $(2)$ có thể được sử dụng để nhân các đầu vào có độ chính xác kép khi chúng ta muốn một kết quả có độ chính xác gấp bốn, và nó sẽ chỉ nhanh hơn một chút so với phương pháp truyền thống trên nhiều máy. Nhưng ưu điểm chính của $(2)$ là chúng ta có thể sử dụng nó để định nghĩa một quá trình đệ quy cho phép nhân vốn nhanh hơn đáng kể so với phương pháp cấp $n^2$ quen thuộc khi $n$ lớn: Nếu $T(n)$ là thời gian cần thiết để thực hiện phép nhân các số $n$-bit, chúng ta có

$$T(2n) \le 3 T(n) + cn \tag{3}$$

với một hằng số $c$ nào đó, vì vế phải của $(2)$ chỉ sử dụng ba phép nhân cộng thêm một số phép cộng và dịch. Hệ thức $(3)$ kéo theo bằng quy nạp rằng

$$T(2^k) \le c(3^k - 2^k), \qquad k \ge 1, \tag{4}$$

nếu chúng ta chọn $c$ đủ lớn sao cho bất đẳng thức này hợp lệ khi $k = 1$; do đó chúng ta có

$$T(n) \le T\bigl(2^{\lceil \lg n \rceil}\bigr) \le c\bigl(3^{\lceil \lg n \rceil} - 2^{\lceil \lg n \rceil}\bigr) < 3c \cdot 3^{\lg n} = 3c n^{\lg 3}. \tag{5}$$

Hệ thức $(5)$ chỉ ra rằng thời gian chạy cho phép nhân có thể giảm từ cấp $n^2$ xuống cấp $n^{\lg 3} \approx n^{1.585}$, vì vậy phương pháp đệ quy nhanh hơn nhiều so với phương pháp truyền thống khi $n$ lớn. Bài tập 18 thảo luận về một cách cài đặt phương pháp tiếp cận này.

(Một phương pháp tương tự nhưng phức tạp hơn một chút để thực hiện phép nhân với thời gian chạy cỡ $n^{\lg 3}$ dường như đã được đề xuất lần đầu tiên bởi A. Karatsuba trong *Doklady Akad. Nauk SSSR* **145** (1962), 293–294 [bản dịch tiếng Anh trong *Soviet Physics–Doklady* **7** (1963), 595–596]. Kỳ lạ thay, ý tưởng này dường như chưa từng được khám phá trước năm 1962; không ai trong số những "thần đồng tính toán" vốn nổi tiếng về khả năng nhân nhẩm các số lớn được ghi nhận là đã sử dụng bất kỳ phương pháp nào như vậy, mặc dù công thức $(2)$ khi điều chỉnh sang ký hiệu thập phân dường như dẫn đến một cách khá dễ dàng để nhân nhẩm các số tám chữ số trong đầu.)

Thời gian chạy có thể được giảm hơn nữa, ở giới hạn khi $n$ tiến tới vô cùng, nếu chúng ta nhận thấy rằng phương pháp vừa sử dụng về cơ bản là trường hợp đặc biệt $r = 1$ của một phương pháp tổng quát hơn mang lại

$$T\bigl((r + 1)n\bigr) \le (2r + 1) T(n) + cn \tag{6}$$

với bất kỳ $r$ cố định nào. Phương pháp tổng quát hơn này có thể thu được như sau: Cho

$$u = (u_{(r+1)n-1} \dots u_1 u_0)_2 \qquad \text{và} \qquad v = (v_{(r+1)n-1} \dots v_1 v_0)_2$$

<!-- [Vol. 2 | Book Page 296 | PDF Page 308] -->

được chia thành $r + 1$ phần,

$$u = U_r 2^{rn} + \dots + U_1 2^n + U_0, \qquad v = V_r 2^{rn} + \dots + V_1 2^n + V_0, \tag{7}$$

trong đó mỗi $U_j$ và mỗi $V_j$ là một số $n$-bit. Xét các đa thức

$$U(x) = U_r x^r + \dots + U_1 x + U_0, \qquad V(x) = V_r x^r + \dots + V_1 x + V_0, \tag{8}$$

và đặt

$$W(x) = U(x) V(x) = W_{2r} x^{2r} + \dots + W_1 x + W_0. \tag{9}$$

Vì $u = U(2^n)$ và $v = V(2^n)$, chúng ta có $uv = W(2^n)$, nên chúng ta có thể dễ dàng tính $uv$ nếu biết các hệ số của $W(x)$. Bài toán đặt ra là tìm một cách tốt để tính các hệ số của $W(x)$ bằng cách chỉ sử dụng $2r + 1$ phép nhân các số $n$-bit cộng thêm một số phép toán khác chỉ đòi hỏi thời gian thực thi tỷ lệ với $n$. Điều này có thể được thực hiện bằng cách tính

$$U(0) V(0) = W(0), \quad U(1) V(1) = W(1), \quad \dots, \quad U(2r) V(2r) = W(2r). \tag{10}$$

Các hệ số của một đa thức bậc $2r$ có thể được viết dưới dạng một tổ hợp tuyến tính của các giá trị của đa thức đó tại $2r + 1$ điểm phân biệt; việc tính một tổ hợp tuyến tính như vậy đòi hỏi thời gian thực thi nhiều nhất là tỷ lệ với $n$. (Thực ra, các tích $U(j) V(j)$ không hẳn là các tích của các số $n$-bit, mà chúng là tích của các số nhiều nhất là $(n + t)$-bit, trong đó $t$ là một giá trị cố định phụ thuộc vào $r$. Rất dễ thiết kế một chương trình con nhân cho các số $(n + t)$-bit chỉ đòi hỏi $T(n) + c_1 n$ phép toán, trong đó $T(n)$ là số phép toán cần thiết cho các phép nhân $n$-bit, vì hai tích của các số $t$-bit với các số $n$-bit có thể được thực hiện trong $c_2 n$ phép toán khi $t$ cố định.) Do đó chúng ta thu được một phương pháp nhân thỏa mãn $(6)$.

Hệ thức $(6)$ kéo theo rằng $T(n) \le c_3 n^{\log_{r+1}(2r+1)} < c_3 n^{1 + \log_{r+1} 2}$, nếu chúng ta lập luận giống như khi suy ra $(5)$, vì vậy bây giờ chúng ta đã chứng minh được kết quả sau đây:

**Định lý A.** *Cho trước $\epsilon > 0$, tồn tại một thuật toán nhân sao cho số phép toán sơ cấp $T(n)$ cần thiết để nhân hai số $n$-bit thỏa mãn*

$$T(n) < c(\epsilon) n^{1+\epsilon}, \tag{11}$$

*với một hằng số $c(\epsilon)$ nào đó độc lập với $n$.* $\blacksquare$

Định lý này vẫn chưa phải là kết quả mà chúng ta đang hướng tới. Nó không thỏa đáng cho các mục đích thực tế bởi vì phương pháp trở nên khá phức tạp khi $\epsilon \to 0$ (và do đó khi $r \to \infty$), làm cho $c(\epsilon)$ tăng nhanh đến mức cần phải có những giá trị cực kỳ khổng lồ của $n$ trước khi chúng ta có được bất kỳ cải tiến đáng kể nào so với $(5)$. Và nó không thỏa đáng cho các mục đích lý thuyết bởi vì nó không tận dụng hết sức mạnh của phương pháp đa thức làm nền tảng cho nó. Chúng ta có thể thu được một kết quả tốt hơn nếu để $r$ *biến thiên* theo $n$, chọn các giá trị ngày càng lớn của $r$ khi $n$ tăng. Ý tưởng này là của A. L. Toom [*Doklady Akad. Nauk SSSR* **150** (1963), 496–498, bản dịch tiếng Anh trong *Soviet Mathematics* **4** (1963), 714–716], người đã sử dụng nó để chỉ ra rằng mạch máy tính cho phép nhân các số $n$-bit có thể được

<!-- [Vol. 2 | Book Page 297 | PDF Page 309] -->

xây dựng với một số lượng linh kiện khá nhỏ khi $n$ tăng lên. S. A. Cook [*On the Minimum Computation Time of Functions* (Luận án, Đại học Harvard, 1966), 51–77] sau đó đã chỉ ra rằng phương pháp của Toom có thể được điều chỉnh cho các chương trình máy tính nhanh.

Trước khi thảo luận sâu hơn về thuật toán Toom–Cook, chúng ta hãy nghiên cứu một ví dụ nhỏ về sự chuyển tiếp từ $U(x)$ và $V(x)$ sang các hệ số của $W(x)$. Ví dụ này sẽ không chứng minh được tính hiệu quả của phương pháp, vì các con số quá nhỏ, nhưng nó bộc lộ một số sự đơn giản hóa hữu ích mà chúng ta có thể thực hiện trong trường hợp tổng quát. Giả sử rằng chúng ta muốn nhân $u = 1234$ với $v = 2341$; trong ký hiệu nhị phân đây là

$$u = (0100\;1101\;0010)_2 \quad \text{nhân với} \quad v = (1001\;0010\;0101)_2. \tag{12}$$

Đặt $r = 2$; các đa thức $U(x)$ và $V(x)$ trong $(8)$ là

$$U(x) = 4x^2 + 13x + 2, \qquad V(x) = 9x^2 + 2x + 5.$$

Do đó chúng ta tìm được, đối với $W(x) = U(x)V(x)$,

$$\begin{alignedat}{5}
U(0) &= 2, &\quad U(1) &= 19, &\quad U(2) &= 44, &\quad U(3) &= 77, &\quad U(4) &= 118; \\
V(0) &= 5, &\quad V(1) &= 16, &\quad V(2) &= 45, &\quad V(3) &= 92, &\quad V(4) &= 157; \\
W(0) &= 10, &\quad W(1) &= 304, &\quad W(2) &= 1980, &\quad W(3) &= 7084, &\quad W(4) &= 18526.
\end{alignedat} \tag{13}$$

Công việc của chúng ta là tính năm hệ số của $W(x)$ từ năm giá trị sau cùng này.

Một thuật toán nhỏ hấp dẫn có thể được sử dụng để tính các hệ số của một đa thức $W(x) = W_{m-1} x^{m-1} + \dots + W_1 x + W_0$ khi biết các giá trị $W(0), W(1), \dots, W(m - 1)$. Trước hết chúng ta hãy viết

$$W(x) = a_{m-1} x^{\underline{m-1}} + a_{m-2} x^{\underline{m-2}} + \dots + a_1 x^{\underline{1}} + a_0, \tag{14}$$

trong đó $x^{\underline{k}} = x(x - 1)\dots(x - k + 1)$, và trong đó các hệ số $a_j$ là chưa biết. Các lũy thừa giai thừa giảm có tính chất quan trọng là

$$W(x + 1) - W(x) = (m - 1) a_{m-1} x^{\underline{m-2}} + (m - 2) a_{m-2} x^{\underline{m-3}} + \dots + a_1;$$

do đó bằng quy nạp chúng ta thấy rằng, với mọi $k \ge 0$,

$$\begin{aligned}
\frac{1}{k!} \left(W(x + k) - \binom{k}{1} W(x + k - 1) + \binom{k}{2} W(x + k - 2) - \dots + (-1)^k W(x)\right) \\
= \binom{m - 1}{k} a_{m-1} x^{\underline{m-1-k}} + \binom{m - 2}{k} a_{m-2} x^{\underline{m-2-k}} + \dots + \binom{k}{k} a_k.
\end{aligned} \tag{15}$$

Ký hiệu vế trái của $(15)$ là $(1/k!)\,\Delta^k W(x)$, chúng ta thấy rằng

$$\frac{1}{k!}\,\Delta^k W(x) = \frac{1}{k} \left(\frac{1}{(k - 1)!}\,\Delta^{k-1} W(x + 1) - \frac{1}{(k - 1)!}\,\Delta^{k-1} W(x)\right)$$

<!-- [Vol. 2 | Book Page 298 | PDF Page 310] -->

và $(1/k!)\,\Delta^k W(0) = a_k$. Vì vậy các hệ số $a_j$ có thể được tính bằng một phương pháp rất đơn giản, được minh họa ở đây cho đa thức $W(x)$ trong $(13)$:

$$\begin{array}{rcrcrcrcr}
10 & & & & & & & & \\
& 294 & & & & & & & \\
304 & & 1382/2 = \phantom{1}691 & & & & & & \\
& 1676 & & 1023/3 = 341 & & & & & \\
1980 & & 3428/2 = 1714 & & 144/4 = 36 \\
& 5104 & & 1455/3 = 485 & & & & & \\
7084 & & 6338/2 = 3169 & & & & & & \\
& 11442 & & & & & & & \\
18526 & & & & & & & &
\end{array} \tag{16}$$

Cột ngoài cùng bên trái của bảng này là danh sách các giá trị đã cho của $W(0), W(1), \dots, W(4)$; cột kế tiếp thứ $k$ thu được bằng cách tính hiệu giữa các giá trị liên tiếp của cột đứng trước và chia cho $k$. Các hệ số $a_j$ xuất hiện ở đỉnh của các cột, sao cho $a_0 = 10$, $a_1 = 294$, $\dots$, $a_4 = 36$, và chúng ta có

$$\begin{aligned}
W(x) &= 36 x^{\underline{4}} + 341 x^{\underline{3}} + 691 x^{\underline{2}} + 294 x^{\underline{1}} + 10 \\
&= \bigl(\bigl((36(x - 3) + 341)(x - 2) + 691\bigr)(x - 1) + 294\bigr)x + 10.
\end{aligned} \tag{17}$$

Tổng quát, chúng ta có thể viết

$$W(x) = \bigl(\dots\bigl((a_{m-1}(x - m + 2) + a_{m-2})(x - m + 3) + a_{m-3}\bigr)(x - m + 4) + \dots + a_1\bigr)x + a_0,$$

và công thức này chỉ ra cách thức mà các hệ số $W_{m-1}, \dots, W_1, W_0$ có thể thu được từ các số $a$:

$$\begin{array}{r|r|r|r|r}
\hline
36 & 341 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
& -3 \cdot 36 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
\cline{1-2}
36 & 233 & 691 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
& -2 \cdot 36 & -2 \cdot 233 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
\cline{1-3}
36 & 161 & 225 & 294 & \multicolumn{1}{r}{} \\
& -1 \cdot 36 & -1 \cdot 161 & -1 \cdot 225 & \multicolumn{1}{r}{} \\
\cline{1-4}
\multicolumn{1}{r}{36} & \multicolumn{1}{r}{125} & \multicolumn{1}{r}{64} & \multicolumn{1}{r|}{69} & 10
\end{array} \tag{18}$$

Ở đây các số nằm dưới các đường kẻ ngang lần lượt cho thấy các hệ số của các đa thức

$$\begin{aligned}
&a_{m-1}, \\
&a_{m-1}(x - m + 2) + a_{m-2}, \\
&\bigl(a_{m-1}(x - m + 2) + a_{m-2}\bigr)(x - m + 3) + a_{m-3}, \qquad \text{v.v.}
\end{aligned}$$

Từ bảng này chúng ta có

$$W(x) = 36x^4 + 125x^3 + 64x^2 + 69x + 10, \tag{19}$$

vì vậy câu trả lời cho bài toán ban đầu của chúng ta là $1234 \cdot 2341 = W(16) = 2888794$, trong đó $W(16)$ thu được bằng cách cộng và dịch. Một tổng quát hóa của phương pháp tìm hệ số này được thảo luận trong Mục 4.6.4.

Đồng nhất thức số Stirling cơ bản của Phương trình 1.2.6–(45),

$$x^n = \left\{ \begin{matrix} n \\ n \end{matrix} \right\} x^{\underline{n}} + \dots + \left\{ \begin{matrix} n \\ 1 \end{matrix} \right\} x^{\underline{1}} + \left\{ \begin{matrix} n \\ 0 \end{matrix} \right\},$$

<!-- [Vol. 2 | Book Page 299 | PDF Page 311] -->

chỉ ra rằng nếu các hệ số của $W(x)$ là không âm, thì các số $a_j$ cũng vậy, và trong trường hợp như thế *tất cả các kết quả trung gian trong phép tính ở trên đều không âm.* Điều này làm đơn giản hóa thêm thuật toán nhân Toom–Cook, mà bây giờ chúng ta sẽ xem xét chi tiết. (Tuy nhiên, những độc giả thiếu kiên nhẫn nên nhảy sang mục con C bên dưới.)

**Thuật toán T** (*Phép nhân độ chính xác cao cho các số nhị phân*). Cho trước một số nguyên dương $n$ và hai số nguyên không âm $n$-bit $u$ và $v$, thuật toán này tạo ra tích $2n$-bit của chúng là $w$. Bốn ngăn xếp (stacks) phụ được sử dụng để lưu giữ các số dài được thao tác trong suốt thủ tục:

$$\begin{aligned}
&\text{Các ngăn xếp } U, V\text{:} && \text{Lưu trữ tạm thời } U(j) \text{ và } V(j) \text{ ở bước T4.} \\
&\text{Ngăn xếp } C\text{:} && \text{Các số cần nhân, và các mã điều khiển.} \\
&\text{Ngăn xếp } W\text{:} && \text{Lưu trữ } W(j).
\end{aligned}$$

Các ngăn xếp này có thể chứa các số nhị phân hoặc các ký hiệu điều khiển đặc biệt được gọi là $\text{code-1}$, $\text{code-2}$, và $\text{code-3}$. Thuật toán cũng xây dựng một bảng phụ gồm các số $q_k$, $r_k$; bảng này được duy trì theo cách sao cho nó có thể được lưu trữ như một danh sách tuyến tính, nơi một con trỏ duy nhất duyệt qua danh sách (di chuyển tới và lui) có thể được sử dụng để truy cập mục bảng hiện tại đang được quan tâm.

(Các ngăn xếp $C$ và $W$ được sử dụng để điều khiển cơ chế đệ quy của thuật toán nhân này theo một cách khá trực tiếp, vốn là một trường hợp đặc biệt của các thủ tục tổng quát được thảo luận trong Chương 8.)
- **T1.** [Tính các bảng $q, r$.] Đặt các ngăn xếp $U$, $V$, $C$, và $W$ rỗng. Đặt

$$k \leftarrow 1, \qquad q_0 \leftarrow q_1 \leftarrow 16, \qquad r_0 \leftarrow r_1 \leftarrow 4, \qquad Q \leftarrow 4, \qquad R \leftarrow 2.$$

  Bây giờ nếu $q_{k-1} + q_k < n$, đặt

$$k \leftarrow k + 1, \qquad Q \leftarrow Q + R, \qquad R \leftarrow \lfloor \sqrt{Q} \rfloor, \qquad q_k \leftarrow 2^Q, \qquad r_k \leftarrow 2^R,$$

  và lặp lại phép toán này cho đến khi $q_{k-1} + q_k \ge n$. (*Lưu ý:* Phép tính $R \leftarrow \lfloor \sqrt{Q} \rfloor$ không đòi hỏi phải khai căn bậc hai, vì chúng ta có thể chỉ cần đặt $R \leftarrow R + 1$ nếu $(R + 1)^2 \le Q$ và giữ nguyên $R$ nếu $(R + 1)^2 > Q$; xem bài tập 2. Trong bước này chúng ta xây dựng các dãy

$$\begin{array}{rcccccccc}
k = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & \dots \\
q_k = & 2^4 & 2^4 & 2^6 & 2^8 & 2^{10} & 2^{13} & 2^{16} & \dots \\
r_k = & 2^2 & 2^2 & 2^2 & 2^2 & 2^3 & 2^3 & 2^4 & \dots
\end{array}$$

  Phép nhân các số $70000$-bit sẽ làm cho bước này kết thúc với $k = 6$, vì $70000 < 2^{13} + 2^{16}$.)
- **T2.** [Đưa $u, v$ vào ngăn xếp.] Đưa $\text{code-1}$ vào ngăn xếp $C$, sau đó đặt $u$ và $v$ vào ngăn xếp $C$ dưới dạng các số có đúng $q_{k-1} + q_k$ bit mỗi số.
- **T3.** [Kiểm tra mức đệ quy.] Giảm $k$ đi $1$. Nếu $k = 0$, đỉnh của ngăn xếp $C$ bây giờ chứa hai số $32$-bit, $u$ và $v$; lấy chúng ra, đặt $w \leftarrow uv$ bằng cách sử dụng một chương trình con có sẵn để nhân các số $32$-bit, và chuyển đến bước T10. Nếu $k > 0$, đặt $r \leftarrow r_k$, $q \leftarrow q_k$, $p \leftarrow q_{k-1} + q_k$, và tiếp tục sang bước T4.

<!-- [Vol. 2 | Book Page 300 | PDF Page 312] -->

![Hình 8. Thuật toán Toom–Cook cho phép nhân độ chính xác cao.](../../assets/vol2/fig_04_08_toom_cook.png)

- **T4.** [Chia thành $r + 1$ phần.] Coi số ở đỉnh ngăn xếp $C$ như một danh sách gồm $r + 1$ số với $q$ bit mỗi số, $(U_r \dots U_1 U_0)_{2^q}$. (Đỉnh của ngăn xếp $C$ bây giờ chứa một số $(r + 1)q = (q_k + q_{k+1})$-bit.) Với $j = 0, 1, \dots, 2r$, tính các số $p$-bit

$$\bigl(\dots(U_r j + U_{r-1})j + \dots + U_1\bigr)j + U_0 = U(j)$$

  và lần lượt đưa các giá trị này vào ngăn xếp $U$. (Đáy của ngăn xếp $U$ bây giờ chứa $U(0)$, tiếp theo là $U(1)$, v.v., với $U(2r)$ ở trên đỉnh. Chúng ta có

$$U(j) \le U(2r) < 2^q \bigl((2r)^r + (2r)^{r-1} + \dots + 1\bigr) < 2^{q+1}(2r)^r \le 2^p,$$

  theo bài tập 3.) Sau đó lấy $U_r \dots U_1 U_0$ ra khỏi ngăn xếp $C$.

  Bây giờ đỉnh của ngăn xếp $C$ chứa một danh sách khác gồm $r + 1$ số $q$-bit, $V_r \dots V_1 V_0$, và các số $p$-bit

$$\bigl(\dots(V_r j + V_{r-1})j + \dots + V_1\bigr)j + V_0 = V(j)$$

  cần được đưa vào ngăn xếp $V$ theo cùng cách như vậy. Sau khi việc này hoàn tất, lấy $V_r \dots V_1 V_0$ ra khỏi ngăn xếp $C$.
- **T5.** [Đệ quy.] Lần lượt đưa các mục sau đây vào ngăn xếp $C$, đồng thời làm rỗng các ngăn xếp $U$ và $V$:

$$\begin{aligned}
\text{code-2},\; V(2r),\; U(2r),\; &\text{code-3},\; V(2r - 1),\; U(2r - 1),\; \dots, \\
&\text{code-3},\; V(1),\; U(1),\; \text{code-3},\; V(0),\; U(0).
\end{aligned}$$

  Quay lại bước T3.
- **T6.** [Lưu một tích.] (Tại thời điểm này thuật toán nhân đã đặt $w$ thành một trong các tích $W(j) = U(j)V(j)$.) Đưa $w$ vào ngăn xếp $W$. (Số $w$ này chứa $2(q_k + q_{k-1})$ bit.) Quay lại bước T3.
- **T7.** [Tìm các số $a$.] Đặt $r \leftarrow r_k$, $q \leftarrow q_k$, $p \leftarrow q_{k-1} + q_k$. (Tại thời điểm này ngăn xếp $W$ chứa một dãy các số kết thúc bằng $W(0), W(1), \dots, W(2r)$ từ dưới lên trên, trong đó mỗi $W(j)$ là một số $2p$-bit.)

<!-- [Vol. 2 | Book Page 301 | PDF Page 313] -->

  Bây giờ với $j = 1, 2, 3, \dots, 2r$, thực hiện vòng lặp sau đây: Với $t = 2r, 2r - 1, 2r - 2, \dots, j$, đặt $W(t) \leftarrow \bigl(W(t) - W(t - 1)\bigr)/j$. (Ở đây $j$ phải tăng và $t$ phải giảm. Đại lượng $\bigl(W(t) - W(t - 1)\bigr)/j$ sẽ luôn là một số nguyên không âm vừa trong $2p$ bit; xem $(16)$.)
- **T8.** [Tìm các số $W$.] Với $j = 2r - 1, 2r - 2, \dots, 1$, thực hiện vòng lặp sau đây: Với $t = j, j + 1, \dots, 2r - 1$, đặt $W(t) \leftarrow W(t) - j W(t + 1)$. (Ở đây $j$ phải giảm và $t$ phải tăng. Kết quả của phép toán này một lần nữa sẽ là một số nguyên không âm $2p$-bit; xem $(18)$.)
- **T9.** [Đặt kết quả.] Đặt $w$ thành số nguyên $2(q_k + q_{k+1})$-bit

$$\bigl(\dots\bigl(W(2r) 2^q + W(2r - 1)\bigr) 2^q + \dots + W(1)\bigr) 2^q + W(0).$$

  Lấy $W(2r), \dots, W(0)$ ra khỏi ngăn xếp $W$.
- **T10.** [Trở về.] Đặt $k \leftarrow k + 1$. Lấy phần tử ở đỉnh của ngăn xếp $C$ ra. Nếu nó là $\text{code-3}$, chuyển đến bước T6. Nếu nó là $\text{code-2}$, đưa $w$ vào ngăn xếp $W$ và chuyển đến bước T7. Và nếu nó là $\text{code-1}$, kết thúc thuật toán ($w$ là câu trả lời). $\blacksquare$

Bây giờ chúng ta hãy ước lượng thời gian chạy, $T(n)$, cho Thuật toán T, theo những đơn vị mà chúng ta sẽ gọi là "chu kỳ" (cycles), nghĩa là các phép toán máy sơ cấp. Bước T1 mất $O(q_k)$ chu kỳ, ngay cả khi chúng ta biểu diễn số $q_k$ ở bên trong như một chuỗi dài gồm $q_k$ bit theo sau bởi một ký hiệu phân cách nào đó, vì $q_k + q_{k-1} + \dots + q_0$ sẽ là $O(q_k)$. Bước T2 hiển nhiên mất $O(q_k)$ chu kỳ.

Bây giờ gọi $t_k$ là khối lượng tính toán cần thiết để đi từ bước T3 đến bước T10 đối với một giá trị cụ thể của $k$ (sau khi $k$ đã bị giảm ở đầu bước T3). Bước T3 đòi hỏi nhiều nhất là $O(q)$ chu kỳ. Bước T4 bao gồm $r$ phép nhân các số $p$-bit với các số $(\lg 2r)$-bit, và $r$ phép cộng các số $p$-bit, tất cả được lặp lại $4r + 2$ lần. Như vậy chúng ta cần tổng cộng $O(r^2 q \log r)$ chu kỳ. Bước T5 đòi hỏi việc di chuyển $4r + 2$ số $p$-bit, nên nó bao gồm $O(rq)$ chu kỳ. Bước T6 đòi hỏi $O(q)$ chu kỳ, và nó được thực hiện $2r + 1$ lần trong mỗi lần lặp. Sự đệ quy liên quan khi thuật toán về cơ bản tự gọi chính nó (bằng cách quay lại bước T3) đòi hỏi $t_{k-1}$ chu kỳ, $2r + 1$ lần. Bước T7 đòi hỏi $O(r^2)$ phép trừ các số $p$-bit và các phép chia các số $2p$-bit cho các số $(\lg 2r)$-bit, nên nó đòi hỏi $O(r^2 q \log r)$ chu kỳ. Tương tự, bước T8 đòi hỏi $O(r^2 q \log r)$ chu kỳ. Bước T9 bao gồm $O(rq)$ chu kỳ, và T10 hầu như không tốn chút thời gian nào.

Tổng kết lại, chúng ta có $T(n) = O(q_k) + O(q_k) + t_{k-1}$, trong đó (nếu $q = q_k$ và $r = r_k$) phần đóng góp chính vào thời gian chạy thỏa mãn

$$\begin{aligned}
t_k &= O(q) + O(r^2 q \log r) + O(rq) + (2r + 1)O(q) + O(r^2 q \log r) \\
&\qquad\qquad\qquad\qquad\qquad\quad + O(r^2 q \log r) + O(rq) + O(q) + (2r + 1) t_{k-1} \\
&= O(r^2 q \log r) + (2r + 1) t_{k-1}.
\end{aligned}$$

Như vậy có một hằng số $c$ sao cho

$$t_k \le c r_k^2 q_k \lg r_k + (2r_k + 1) t_{k-1}.$$

Để hoàn tất việc ước lượng $t_k$, chúng ta có thể chứng minh trực tiếp (brute force) rằng

$$t_k \le C q_{k+1} 2^{2.5\sqrt{\lg q_{k+1}}} \tag{20}$$

<!-- [Vol. 2 | Book Page 302 | PDF Page 314] -->

với một hằng số $C$ nào đó. Chúng ta hãy chọn $C > 20c$, và cũng hãy lấy $C$ đủ lớn sao cho $(20)$ hợp lệ với $k \le k_0$, trong đó $k_0$ sẽ được xác định bên dưới. Khi đó với $k > k_0$, đặt $Q_k = \lg q_k$, $R_k = \lg r_k$; theo quy nạp chúng ta có

$$t_k \le c q_k r_k^2 \lg r_k + (2r_k + 1) C q_k 2^{2.5\sqrt{Q_k}} = C q_{k+1} 2^{2.5\sqrt{\lg q_{k+1}}} (\eta_1 + \eta_2),$$

trong đó

$$\begin{aligned}
\eta_1 &= \frac{c}{C} R_k 2^{R_k - 2.5\sqrt{Q_{k+1}}} < \frac{1}{20} R_k 2^{-R_k} < 0.05, \\[4pt]
\eta_2 &= \left(2 + \frac{1}{r_k}\right) 2^{2.5(\sqrt{Q_k} - \sqrt{Q_{k+1}})} \to 2^{-1/4} < 0.85,
\end{aligned}$$

vì

$$\sqrt{Q_{k+1}} - \sqrt{Q_k} = \sqrt{Q_k + \lfloor \sqrt{Q_k} \rfloor} - \sqrt{Q_k} \to \tfrac{1}{2}$$

khi $k \to \infty$. Suy ra rằng chúng ta có thể tìm được $k_0$ sao cho $\eta_2 < 0.95$ với mọi $k > k_0$, và điều này hoàn tất chứng minh của $(20)$ bằng quy nạp.

Cuối cùng, do đó, chúng ta đã sẵn sàng để ước lượng $T(n)$. Vì $n > q_{k-1} + q_{k-2}$, chúng ta có $q_{k-1} < n$; do đó

$$r_{k-1} = 2^{\lfloor \sqrt{\lg q_{k-1}} \rfloor} < 2^{\sqrt{\lg n}}, \qquad \text{và} \qquad q_k = r_{k-1} q_{k-1} < n 2^{\sqrt{\lg n}}.$$

Như vậy

$$t_{k-1} \le C q_k 2^{2.5\sqrt{\lg q_k}} < C n 2^{\sqrt{\lg n} + 2.5(\sqrt{\lg n} + 1)},$$

và, vì $T(n) = O(q_k) + t_{k-1}$, chúng ta đã suy ra được định lý sau đây:

**Định lý B.** *Tồn tại một hằng số $c_0$ sao cho thời gian thực thi của Thuật toán T nhỏ hơn $c_0 n 2^{3.5\sqrt{\lg n}}$ chu kỳ.* $\blacksquare$

Vì $n 2^{3.5\sqrt{\lg n}} = n^{1 + 3.5/\sqrt{\lg n}}$, kết quả này mạnh hơn rõ rệt so với Định lý A. Bằng cách thêm một vài chi tiết phức tạp vào thuật toán, đẩy các ý tưởng đến giới hạn biểu kiến của chúng (xem bài tập 5), chúng ta có thể cải thiện thời gian thực thi ước lượng thành

$$T(n) = O\bigl(n 2^{\sqrt{2\lg n}} \log n\bigr). \tag{21}$$

#### \*B. Một phương pháp môđun

Có một cách khác để nhân các số lớn rất nhanh chóng, dựa trên các ý tưởng của số học môđun như đã trình bày trong Mục 4.3.2. Thoạt đầu rất khó tin rằng phương pháp này có thể mang lại lợi thế, vì một thuật toán nhân dựa trên số học môđun phải bao gồm việc chọn các môđun và việc chuyển đổi các số vào và ra khỏi biểu diễn môđun, bên cạnh bản thân phép toán nhân thực sự. Bất chấp những khó khăn đáng gờm này, A. Schönhage đã khám phá ra rằng tất cả các phép toán này đều có thể được thực hiện khá nhanh chóng.

Để hiểu cơ chế cốt lõi của phương pháp Schönhage, chúng ta sẽ xem xét một trường hợp đặc biệt. Xét dãy được định nghĩa bởi các quy tắc

$$q_0 = 1, \qquad q_{k+1} = 3q_k - 1, \tag{22}$$

sao cho $q_k = 3^k - 3^{k-1} - \dots - 1 = \frac{1}{2}(3^k + 1)$. Chúng ta sẽ nghiên cứu một thủ tục nhân các số $p_k$-bit, trong đó $p_k = (18q_k + 8)$, thông qua một phương pháp

<!-- [Vol. 2 | Book Page 303 | PDF Page 315] -->

nhân các số $p_{k-1}$-bit. Như vậy, nếu chúng ta biết cách nhân các số có $p_0 = 26$ bit, thủ tục sắp được mô tả sẽ chỉ cho chúng ta cách nhân các số có $p_1 = 44$ bit, sau đó là $98$ bit, rồi $260$ bit, v.v., cuối cùng làm tăng số lượng bit lên gần gấp $3$ lần tại mỗi bước.

Khi nhân các số $p_k$-bit, ý tưởng là sử dụng sáu môđun

$$\begin{aligned}
m_1 &= 2^{6q_k - 1} - 1, &\quad m_2 &= 2^{6q_k + 1} - 1, &\quad m_3 &= 2^{6q_k + 2} - 1, \\
m_4 &= 2^{6q_k + 3} - 1, &\quad m_5 &= 2^{6q_k + 5} - 1, &\quad m_6 &= 2^{6q_k + 7} - 1.
\end{aligned} \tag{23}$$

Các môđun này nguyên tố cùng nhau, theo Phương trình 4.3.2–(19), vì các số mũ

$$6q_k - 1, \quad 6q_k + 1, \quad 6q_k + 2, \quad 6q_k + 3, \quad 6q_k + 5, \quad 6q_k + 7 \tag{24}$$

luôn nguyên tố cùng nhau (xem bài tập 6). Sáu môđun trong $(23)$ có khả năng biểu diễn các số lên tới $m = m_1 m_2 m_3 m_4 m_5 m_6 > 2^{36q_k + 16} = 2^{2p_k}$, vì vậy không có nguy cơ xảy ra tràn số trong phép nhân các số $p_k$-bit $u$ và $v$. Như vậy chúng ta có thể sử dụng phương pháp sau đây, khi $k > 0$:
- a) Tính $u_1 = u \bmod m_1$, $\dots$, $u_6 = u \bmod m_6$; và $v_1 = v \bmod m_1$, $\dots$, $v_6 = v \bmod m_6$.
- b) Nhân $u_1$ với $v_1$, $u_2$ với $v_2$, $\dots$, $u_6$ với $v_6$. Đây là các số có nhiều nhất $6q_k + 7 = 18q_{k-1} + 1 < p_{k-1}$ bit, vì vậy các phép nhân có thể được thực hiện bằng cách sử dụng thủ tục nhân $p_{k-1}$-bit đã giả định.
- c) Tính $w_1 = u_1 v_1 \bmod m_1$, $w_2 = u_2 v_2 \bmod m_2$, $\dots$, $w_6 = u_6 v_6 \bmod m_6$.
- d) Tính $w$ sao cho $0 \le w < m$, $w \bmod m_1 = w_1$, $\dots$, $w \bmod m_6 = w_6$.

Gọi $t_k$ là lượng thời gian cần thiết cho quá trình này. Không khó để thấy rằng phép toán (a) mất $O(p_k)$ chu kỳ, vì việc xác định $u \bmod (2^e - 1)$ khá đơn giản (giống như "loại bỏ số chín"), như đã chỉ ra trong Mục 4.3.2. Tương tự, phép toán (c) mất $O(p_k)$ chu kỳ. Phép toán (b) đòi hỏi về cơ bản là $6 t_{k-1}$ chu kỳ. Điều này để lại cho chúng ta phép toán (d), vốn dường như là một phép tính khá khó khăn; nhưng Schönhage đã tìm ra một cách tài tình để thực hiện bước (d) trong $O(p_k \log p_k)$ chu kỳ, và đây chính là mấu chốt của phương pháp. Do đó, chúng ta có

$$t_k = 6 t_{k-1} + O(p_k \log p_k).$$

Vì $p_k = 3^{k+2} + 17$, chúng ta có thể chỉ ra rằng thời gian cho phép nhân $n$-bit là

$$T(n) = O(n^{\log_3 6}) = O(n^{1.63}). \tag{25}$$

(Xem bài tập 7.)

Mặc dù phương pháp môđun phức tạp hơn so với thủ tục $O(n^{\lg 3})$ được thảo luận ở đầu phần này, Phương trình $(25)$ chỉ ra rằng trên thực tế nó dẫn đến một thời gian thực thi tốt hơn đáng kể so với $O(n^2)$ cho phép nhân các số $n$-bit. Như vậy chúng ta đã thấy cách cải thiện phương pháp cổ điển bằng cách sử dụng một trong hai cách tiếp cận hoàn toàn khác nhau.

Bây giờ chúng ta hãy phân tích phép toán (d) ở trên. Giả sử rằng chúng ta được cho một tập hợp các số nguyên dương $e_1 < e_2 < \dots < e_r$, nguyên tố cùng nhau từng đôi một; đặt

$$m_1 = 2^{e_1} - 1, \qquad m_2 = 2^{e_2} - 1, \qquad \dots, \qquad m_r = 2^{e_r} - 1. \tag{26}$$

<!-- [Vol. 2 | Book Page 304 | PDF Page 316] -->

Chúng ta cũng được cho các số $w_1, \dots, w_r$ sao cho $0 \le w_j \le m_j$. Công việc của chúng ta là xác định biểu diễn nhị phân của số $w$ thỏa mãn các điều kiện

$$\begin{gather}
0 \le w < m_1 m_2 \dots m_r, \\
w \equiv w_1 \pmod{m_1}, \qquad \dots, \qquad w \equiv w_r \pmod{m_r}.
\end{gather} \tag{27}$$

Phương pháp này dựa trên $(24)$ và $(25)$ của Mục 4.3.2. Trước hết chúng ta tính

$$w'_j = \bigl(\dots\bigl((w_j - w'_1)\,c_{1j} - w'_2\bigr)\,c_{2j} - \dots - w'_{j-1}\bigr)\,c_{(j-1)j} \bmod m_j, \tag{28}$$

với $j = 2, \dots, r$, trong đó $w'_1 = w_1 \bmod m_1$; sau đó chúng ta tính

$$w = \bigl(\dots(w'_r m_{r-1} + w'_{r-1}) m_{r-2} + \dots + w'_2\bigr) m_1 + w'_1. \tag{29}$$

Ở đây $c_{ij}$ là một số sao cho $c_{ij} m_i \equiv 1 \pmod{m_j}$; các số $c_{ij}$ này không được cho trước, chúng phải được xác định từ các $e_j$.

Phép tính $(28)$ với mọi $j$ bao gồm $\binom{r}{2}$ phép cộng theo môđun $m_j$, mỗi phép cộng mất $O(e_r)$ chu kỳ, cộng thêm $\binom{r}{2}$ phép nhân với $c_{ij}$, theo môđun $m_j$. Phép tính $w$ bằng công thức $(29)$ bao gồm $r$ phép cộng và $r$ phép nhân với $m_j$; rất dễ nhân với $m_j$, vì đây chỉ là cộng, dịch và trừ, nên rõ ràng là việc tính Phương trình $(29)$ mất $O(r^2 e_r)$ chu kỳ. Chúng ta sẽ sớm thấy rằng mỗi phép nhân với $c_{ij}$, theo môđun $m_j$, chỉ đòi hỏi $O(e_r \log e_r)$ chu kỳ, và do đó *có thể hoàn thành toàn bộ công việc chuyển đổi trong $O(r^2 e_r \log e_r)$ chu kỳ.*

Những nhận xét này để lại cho chúng ta bài toán sau đây cần giải quyết: Cho trước các số nguyên dương $e$ và $f$ với $e < f$, và một số nguyên không âm $u < 2^f$, hãy tính giá trị của $(cu) \bmod (2^f - 1)$, trong đó $c$ là số sao cho $(2^e - 1)c \equiv 1 \pmod{2^f - 1}$; toàn bộ phép tính này phải được thực hiện trong $O(f \log f)$ chu kỳ. Kết quả của bài tập 4.3.2–6 đưa ra một công thức cho $c$ gợi ý một thủ tục thích hợp. Trước hết chúng ta tìm số nguyên dương nhỏ nhất $b$ sao cho

$$be \equiv 1 \pmod{f}. \tag{30}$$

Thuật toán Euclid sẽ tìm ra $b$ trong $O\bigl((\log f)^3\bigr)$ chu kỳ, vì nó đòi hỏi $O(\log f)$ lần lặp khi áp dụng cho $e$ và $f$, và mỗi lần lặp đòi hỏi $O\bigl((\log f)^2\bigr)$ chu kỳ. Ngoài ra, chúng ta có thể làm rất đại khái ở đây mà không vi phạm ràng buộc tổng thời gian, bằng cách chỉ cần thử $b = 1, 2, \text{v.v.}$, cho đến khi $(30)$ được thỏa mãn; một quá trình như vậy sẽ mất tổng cộng $O(f \log f)$ chu kỳ. Một khi đã tìm được $b$, bài tập 4.3.2–6 cho chúng ta biết rằng

$$c = c[b] = \left(\sum_{0 \le j < b} 2^{je}\right) \bmod (2^f - 1). \tag{31}$$

Một phép nhân trực tiếp (brute-force) của $(cu) \bmod (2^f - 1)$ sẽ không đủ tốt để giải quyết bài toán, vì chúng ta không biết cách nhân các số $f$-bit tổng quát trong $O(f \log f)$ chu kỳ. Nhưng dạng đặc biệt của $c$ cung cấp một manh mối: Biểu diễn nhị phân của $c$ được cấu thành từ các bit theo một mẫu đều đặn, và Phương trình $(31)$ chỉ ra rằng số $c[2b]$ có thể thu được một cách đơn giản từ $c[b]$. Điều này gợi ý

<!-- [Vol. 2 | Book Page 305 | PDF Page 317] -->

rằng chúng ta có thể nhân nhanh một số $u$ với $c[b]$ nếu chúng ta xây dựng $c[b]u$ trong $\lg b$ bước theo một cách khéo léo thích hợp, chẳng hạn như cách sau đây: Giả sử $b$ là

$$b = (b_s \dots b_2 b_1 b_0)_2$$

trong ký hiệu nhị phân; chúng ta có thể tính bốn dãy $a_k$, $d_k$, $u_k$, $v_k$ được định nghĩa bởi

$$\begin{aligned}
a_0 &= e, &\qquad a_k &= 2 a_{k-1} \bmod f; \\
d_0 &= b_0 e, &\qquad d_k &= (d_{k-1} + b_k a_k) \bmod f; \\
u_0 &= u, &\qquad u_k &= (u_{k-1} + 2^{a_{k-1}} u_{k-1}) \bmod (2^f - 1); \\
v_0 &= b_0 u, &\qquad v_k &= (v_{k-1} + b_k 2^{d_{k-1}} u_k) \bmod (2^f - 1).
\end{aligned} \tag{32}$$

Rất dễ chứng minh bằng quy nạp theo $k$ rằng

$$\begin{aligned}
a_k &= (2^k e) \bmod f; &\qquad u_k &= (c[2^k] u) \bmod (2^f - 1); \\
d_k &= \bigl((b_k \dots b_1 b_0)_2\, e\bigr) \bmod f; &\qquad v_k &= \bigl(c[(b_k \dots b_1 b_0)_2] u\bigr) \bmod (2^f - 1).
\end{aligned} \tag{33}$$

Do đó kết quả mong muốn, $(c[b]u) \bmod (2^f - 1)$, chính là $v_s$. Việc tính $a_k$, $d_k$, $u_k$, và $v_k$ từ $a_{k-1}$, $d_{k-1}$, $u_{k-1}$, $v_{k-1}$ mất $O(\log f) + O(\log f) + O(f) + O(f) = O(f)$ chu kỳ; do đó toàn bộ phép tính có thể được thực hiện trong $s\,O(f) = O(f \log f)$ chu kỳ như mong muốn.

Độc giả sẽ thấy rất bổ ích khi nghiên cứu thật kỹ phương pháp tài tình được biểu diễn bởi $(32)$ và $(33)$. Các kỹ thuật tương tự được thảo luận trong Mục 4.6.3.

Bài báo của Schönhage [*Computing* **1** (1966), 182–196] chỉ ra rằng những ý tưởng này có thể được mở rộng cho phép nhân các số $n$-bit bằng cách sử dụng $r \approx 2^{\sqrt{2\lg n}}$ môđun, thu được một phương pháp tương tự như Thuật toán T. Chúng ta sẽ không đi sâu vào các chi tiết ở đây, vì Thuật toán T luôn vượt trội hơn; trên thực tế, một phương pháp thậm chí còn tốt hơn nữa sẽ là mục tiếp theo trong chương trình của chúng ta.

#### C. Biến đổi Fourier rời rạc

Bài toán then chốt trong phép nhân độ chính xác cao là việc xác định các "tích chập" (convolution products) chẳng hạn như

$$u_r v_0 + u_{r-1} v_1 + \dots + u_0 v_r, \tag{34}$$

và có một mối quan hệ mật thiết giữa các tích chập và một khái niệm toán học quan trọng được gọi là "phép biến đổi Fourier" (Fourier transformation). Nếu $\omega = \exp(2\pi i/K)$ là một căn bậc $K$ của đơn vị, biến đổi Fourier một chiều của dãy các số phức $(u_0, u_1, \dots, u_{K-1})$ được định nghĩa là dãy $(\hat{u}_0, \hat{u}_1, \dots, \hat{u}_{K-1})$, trong đó

$$\hat{u}_s = \sum_{0 \le t < K} \omega^{st} u_t, \qquad 0 \le s < K. \tag{35}$$

Cho $(\hat{v}_0, \hat{v}_1, \dots, \hat{v}_{K-1})$ được định nghĩa theo cùng cách như vậy, như là biến đổi Fourier của $(v_0, v_1, \dots, v_{K-1})$, không khó để thấy rằng $(\hat{u}_0 \hat{v}_0, \hat{u}_1 \hat{v}_1, \dots, \hat{u}_{K-1} \hat{v}_{K-1})$ là biến đổi của $(w_0, w_1, \dots, w_{K-1})$, trong đó

$$\begin{aligned}
w_r &= u_r v_0 + u_{r-1} v_1 + \dots + u_0 v_r + u_{K-1} v_{r+1} + \dots + u_{r+1} v_{K-1} \\
&= \sum_{i + j \equiv r \pmod K} u_i v_j.
\end{aligned} \tag{36}$$

<!-- [Vol. 2 | Book Page 306 | PDF Page 318] -->

Khi $K \ge 2n - 1$ và $u_n = u_{n+1} = \dots = u_{K-1} = v_n = v_{n+1} = \dots = v_{K-1} = 0$, các số $w$ chính là những gì chúng ta cần cho phép nhân, vì các số hạng $u_{K-1} v_{r+1} + \dots + u_{r+1} v_{K-1}$ triệt tiêu khi $0 \le r \le 2n - 2$. Nói cách khác, *biến đổi của một tích chập là tích thông thường của các biến đổi.* Ý tưởng này thực ra là một trường hợp đặc biệt của việc Toom sử dụng các đa thức (xem $(10)$), với $x$ được thay bằng các căn của đơn vị.

Nếu $K$ là một lũy thừa của $2$, biến đổi Fourier rời rạc $(35)$ có thể thu được khá nhanh chóng khi các phép tính được sắp xếp theo một cách nhất định, và biến đổi ngược (xác định các $w$ từ các $\hat{w}$) cũng vậy. Tính chất này của biến đổi Fourier đã được khai thác bởi V. Strassen vào năm 1968, người đã khám phá ra cách nhân các số lớn nhanh hơn mức có thể dưới tất cả các lược đồ đã biết trước đó. Ông và A. Schönhage sau đó đã tinh chỉnh phương pháp này và công bố các thủ tục cải tiến trong *Computing* **7** (1971), 281–292. Những ý tưởng tương tự, nhưng với các phương pháp toàn số nguyên, đã được tìm ra một cách độc lập bởi J. M. Pollard [*Math. Comp.* **25** (1971), 365–374]. Để hiểu cách tiếp cận bài toán của họ, trước hết chúng ta hãy xem xét cơ chế của các phép biến đổi Fourier nhanh (fast Fourier transforms).

Cho trước một dãy gồm $K = 2^k$ số phức $(u_0, \dots, u_{K-1})$, và cho trước số phức

$$\omega = \exp(2\pi i/K), \tag{37}$$

dãy $(\hat{u}_0, \dots, \hat{u}_{K-1})$ được định nghĩa trong $(35)$ có thể được tính nhanh chóng bằng cách thực hiện lược đồ sau đây. (Trong các công thức này, các tham số $s_j$ và $t_j$ bằng $0$ hoặc $1$, sao cho mỗi "lượt" — pass — đại diện cho $2^k$ phép tính sơ cấp.)

$$\begin{aligned}
&\textbf{Lượt 0.} \;\; \text{Đặt } A^{[0]}(t_{k-1}, \dots, t_0) = u_t, \text{ trong đó } t = (t_{k-1} \dots t_0)_2. \\
&\textbf{Lượt 1.} \;\; \text{Đặt } A^{[1]}(s_{k-1}, t_{k-2}, \dots, t_0) \leftarrow \\
&\qquad\qquad\qquad\qquad A^{[0]}(0, t_{k-2}, \dots, t_0) + \omega^{2^{k-1} s_{k-1}} A^{[0]}(1, t_{k-2}, \dots, t_0). \\
&\textbf{Lượt 2.} \;\; \text{Đặt } A^{[2]}(s_{k-1}, s_{k-2}, t_{k-3}, \dots, t_0) \leftarrow \\
&\qquad\qquad A^{[1]}(s_{k-1}, 0, t_{k-3}, \dots, t_0) + \omega^{2^{k-2}(s_{k-2} s_{k-1})_2} A^{[1]}(s_{k-1}, 1, t_{k-3}, \dots, t_0). \\
&\qquad\dots \\
&\textbf{Lượt } \boldsymbol{k}\textbf{.} \;\; \text{Đặt } A^{[k]}(s_{k-1}, \dots, s_1, s_0) \leftarrow \\
&\qquad\qquad\qquad A^{[k-1]}(s_{k-1}, \dots, s_1, 0) + \omega^{(s_0 s_1 \dots s_{k-1})_2} A^{[k-1]}(s_{k-1}, \dots, s_1, 1).
\end{aligned}$$

Khá dễ dàng chứng minh bằng quy nạp rằng chúng ta có

$$A^{[j]}(s_{k-1}, \dots, s_{k-j}, t_{k-j-1}, \dots, t_0) = \sum_{0 \le t_{k-1}, \dots, t_{k-j} \le 1} \omega^{2^{k-j}(s_{k-j} \dots s_{k-1})_2 (t_{k-1} \dots t_{k-j})_2} u_t, \tag{38}$$

trong đó $t = (t_{k-1} \dots t_1 t_0)_2$, sao cho

$$A^{[k]}(s_{k-1}, \dots, s_1, s_0) = \hat{u}_s, \qquad \text{trong đó } s = (s_0 s_1 \dots s_{k-1})_2. \tag{39}$$

(Điều quan trọng cần chú ý là các chữ số nhị phân của $s$ bị đảo ngược trong kết quả cuối cùng $(39)$. Mục 4.6.4 chứa thảo luận sâu hơn về các phép biến đổi như thế này.)

<!-- [Vol. 2 | Book Page 307 | PDF Page 319] -->

Để thu được biến đổi Fourier ngược $(u_0, \dots, u_{K-1})$ từ các giá trị của $(\hat{u}_0, \dots, \hat{u}_{K-1})$, hãy lưu ý rằng "biến đổi kép" là

$$\begin{aligned}
\hat{\hat{u}}_r = \sum_{0 \le s < K} \omega^{rs} \hat{u}_s &= \sum_{0 \le s, t < K} \omega^{rs} \omega^{st} u_t \\
&= \sum_{0 \le t < K} u_t \left(\sum_{0 \le s < K} \omega^{s(t+r)}\right) = K u_{(-r) \bmod K},
\end{aligned} \tag{40}$$

vì cấp số nhân $\sum_{0 \le s < K} \omega^{sj}$ có tổng bằng không trừ khi $j$ là một bội số của $K$. Do đó biến đổi ngược có thể được tính theo cùng cách như bản thân phép biến đổi, ngoại trừ việc các kết quả cuối cùng phải được chia cho $K$ và hoán vị nhẹ.

Quay trở lại bài toán nhân số nguyên, giả sử chúng ta muốn tính tích của hai số nguyên $n$-bit $u$ và $v$. Giống như trong Thuật toán T, chúng ta sẽ làm việc với các nhóm bit; đặt

$$2n \le 2^k l < 4n, \qquad K = 2^k, \qquad L = 2^l, \tag{41}$$

và viết

$$u = (U_{K-1} \dots U_1 U_0)_L, \qquad v = (V_{K-1} \dots V_1 V_0)_L, \tag{42}$$

coi $u$ và $v$ như các số $K$ chữ số trong cơ số $L$ sao cho mỗi chữ số $U_j$ hoặc $V_j$ là một số nguyên $l$-bit. Thực ra các chữ số đứng đầu $U_j$ và $V_j$ đều bằng không với mọi $j \ge K/2$, bởi vì $2^{k-1} l \ge n$. Chúng ta sẽ chọn các giá trị thích hợp cho $k$ và $l$ sau; vào lúc này mục tiêu của chúng ta là xem điều gì xảy ra trong trường hợp tổng quát, để chúng ta có thể chọn $k$ và $l$ một cách thông minh khi tất cả các dữ kiện đã bày ra trước mắt.

Bước tiếp theo của thủ tục nhân là tính các biến đổi Fourier $(\hat{u}_0, \dots, \hat{u}_{K-1})$ và $(\hat{v}_0, \dots, \hat{v}_{K-1})$ của các dãy $(u_0, \dots, u_{K-1})$ và $(v_0, \dots, v_{K-1})$, trong đó chúng ta định nghĩa

$$u_t = U_t / 2^{k+l}, \qquad v_t = V_t / 2^{k+l}. \tag{43}$$

Việc đổi tỷ lệ này được thực hiện để thuận tiện sao cho mỗi $u_t$ và $v_t$ đều nhỏ hơn $2^{-k}$, đảm bảo rằng các giá trị tuyệt đối $|\hat{u}_s|$ và $|\hat{v}_s|$ sẽ nhỏ hơn $1$ với mọi $s$.

Một vấn đề hiển nhiên nảy sinh ở đây, vì số phức $\omega$ không thể được biểu diễn chính xác trong ký hiệu nhị phân. Làm thế nào chúng ta có thể tính được một biến đổi Fourier đáng tin cậy? Nhờ một sự may mắn, hóa ra mọi thứ sẽ hoạt động đúng đắn nếu chúng ta thực hiện các phép tính chỉ với một mức độ chính xác khiêm tốn. Tạm thời chúng ta hãy bỏ qua câu hỏi này và giả sử rằng các phép tính có độ chính xác vô hạn đang được thực hiện; chúng ta sẽ phân tích sau xem thực sự cần độ chính xác bao nhiêu.

Một khi các $\hat{u}_s$ và $\hat{v}_s$ đã được tìm thấy, chúng ta đặt $\hat{w}_s = \hat{u}_s \hat{v}_s$ với $0 \le s < K$ và xác định biến đổi Fourier ngược $(w_0, \dots, w_{K-1})$. Như đã giải thích ở trên, bây giờ chúng ta có

$$w_r = \sum_{i+j=r} u_i v_j = \sum_{i+j=r} U_i V_j / 2^{2k+2l},$$

<!-- [Vol. 2 | Book Page 308 | PDF Page 320] -->

**Bảng 1**
PHÉP NHÂN THÔNG QUA BIẾN ĐỔI FOURIER RỜI RẠC

| $s$ | $2^7 \hat{u}_s$ | $2^7 \hat{v}_s$ | $2^{14} \hat{w}_s$ | $2^{14} \hat{\hat{w}}_s$ | $2^{14} w_s = W_s$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| $0$ | $19$ | $16$ | $304$ | $80$ | $10$ |
| $1$ | $2 + 4i + 13\omega$ | $5 + 9i + 2\omega$ | $-26 + 64i + 69\omega - 125\bar{\omega}$ | $0$ | $69$ |
| $2$ | $-2 + 13i$ | $-4 + 2i$ | $-18 - 56i$ | $0$ | $64$ |
| $3$ | $2 - 4i - 13\bar{\omega}$ | $5 - 9i - 2\bar{\omega}$ | $-26 - 64i + 125\omega - 69\bar{\omega}$ | $0$ | $125$ |
| $4$ | $-7$ | $12$ | $-84$ | $288$ | $36$ |
| $5$ | $2 + 4i - 13\omega$ | $5 + 9i - 2\omega$ | $-26 + 64i - 69\omega + 125\bar{\omega}$ | $1000$ | $0$ |
| $6$ | $-2 - 13i$ | $-4 - 2i$ | $-18 + 56i$ | $512$ | $0$ |
| $7$ | $2 - 4i + 13\bar{\omega}$ | $5 - 9i + 2\bar{\omega}$ | $-26 - 64i - 125\omega + 69\bar{\omega}$ | $552$ | $0$ |

vì vậy các số nguyên $W_r = 2^{2k+2l} w_r$ là các hệ số trong tích mong muốn

$$u \cdot v = W_{K-2} L^{K-2} + \dots + W_1 L + W_0. \tag{44}$$

Vì $0 \le W_r < (r + 1)L^2 < KL^2$, mỗi $W_r$ có nhiều nhất $k + 2l$ bit, nên sẽ không khó để tính biểu diễn nhị phân khi đã biết các số $W$ trừ khi $k$ lớn so với $l$.

Ví dụ, giả sử chúng ta muốn nhân $u = 1234$ với $v = 2341$ khi các tham số là $k = 3$ và $l = 4$. Việc tính $(\hat{u}_0, \dots, \hat{u}_7)$ từ $u$ diễn ra như sau (xem $(12)$):

$$\begin{array}{rcccccccc}
(r, s, t) = & (0, 0, 0) & (0, 0, 1) & (0, 1, 0) & (0, 1, 1) & (1, 0, 0) & (1, 0, 1) & (1, 1, 0) & (1, 1, 1) \\
2^7 A^{[0]}(r, s, t) = & 2 & 13 & 4 & 0 & 0 & 0 & 0 & 0 \\
2^7 A^{[1]}(r, s, t) = & 2 & 13 & 4 & 0 & 2 & 13 & 4 & 0 \\
2^7 A^{[2]}(r, s, t) = & 6 & 13 & -2 & 13 & 2 + 4i & 13 & 2 - 4i & 13 \\
2^7 A^{[3]}(r, s, t) = & 19 & -7 & -2 + 13i & -2 - 13i & \alpha + \beta & \alpha - \beta & \bar{\alpha} - \bar{\beta} & \bar{\alpha} + \bar{\beta}
\end{array}$$

Ở đây $\alpha = 2 + 4i$, $\beta = 13\omega$, và $\omega = (1 + i)/\sqrt{2}$; điều này cho chúng ta cột có tiêu đề $\hat{u}_s$ trong Bảng 1. Cột $\hat{v}_s$ thu được từ $v$ theo cùng cách như vậy; sau đó chúng ta nhân $\hat{u}_s$ với $\hat{v}_s$ để thu được $\hat{w}_s$. Biến đổi một lần nữa cho chúng ta $w_s$ và $W_s$, sử dụng hệ thức $(40)$. Một lần nữa chúng ta lại thu được các tích chập trong $(19)$, lần này sử dụng các số phức thay vì bám vào một phương pháp toàn số nguyên.

Chúng ta hãy thử ước lượng xem phương pháp này mất bao nhiêu thời gian trên các số lớn, nếu số học dấu phẩy tĩnh $m$-bit được sử dụng trong việc tính các biến đổi Fourier. Bài tập 10 chỉ ra rằng tất cả các đại lượng $A^{[j]}$ trong suốt tất cả các lượt của các phép tính biến đổi sẽ có độ lớn nhỏ hơn $1$ nhờ việc đổi tỷ lệ $(43)$, do đó chỉ cần làm việc với các phân số $m$-bit $(.a_{-1} \dots a_{-m})_2$ cho các phần thực và phần ảo của tất cả các đại lượng trung gian là đủ. Có thể thực hiện những sự đơn giản hóa bởi vì các đầu vào $u_t$ và $v_t$ nhận giá trị thực; chỉ cần mang theo $K$ giá trị thực thay vì $2K$ giá trị trong mỗi bước (xem bài tập 4.6.4–14). Chúng ta sẽ bỏ qua những tinh chỉnh như vậy để giữ các chi tiết phức tạp ở mức tối thiểu.

Công việc đầu tiên là tính $\omega$ và các lũy thừa của nó. Để đơn giản chúng ta sẽ lập một bảng gồm các giá trị $\omega^0, \dots, \omega^{K-1}$. Đặt

$$\omega_r = \exp(2\pi i / 2^r), \tag{45}$$

<!-- [Vol. 2 | Book Page 309 | PDF Page 321] -->

sao cho $\omega_1 = -1$, $\omega_2 = i$, $\omega_3 = (1 + i)/\sqrt{2}$, $\dots$, $\omega_k = \omega$. Nếu $\omega_r = x_r + i y_r$, chúng ta có $\omega_{r+1} = x_{r+1} + i y_{r+1}$ trong đó

$$x_{r+1} = \sqrt{\frac{1 + x_r}{2}}, \qquad y_{r+1} = \frac{y_r}{2 x_{r+1}}. \tag{46}$$

[Xem S. R. Tate, *IEEE Transactions* **SP-43** (1995), 1709–1711.] Việc tính $\omega_1, \omega_2, \dots, \omega_k$ mất thời gian không đáng kể so với các phép tính khác mà chúng ta cần, vì vậy chúng ta có thể sử dụng bất kỳ thuật toán trực tiếp nào cho căn bậc hai. Một khi các $\omega_r$ đã được tính, chúng ta có thể tính tất cả các lũy thừa $\omega^j$ bằng cách lưu ý rằng

$$\omega^j = \omega_1^{j_{k-1}} \dots \omega_{k-1}^{j_1} \omega_k^{j_0} \qquad \text{nếu } j = (j_{k-1} \dots j_1 j_0)_2. \tag{47}$$

Phương pháp tính toán này giữ cho sai số không bị lan truyền, vì mỗi $\omega^j$ là tích của nhiều nhất $k$ thừa số $\omega_r$. Tổng thời gian để tính tất cả các $\omega^j$ là $O(KM)$, trong đó $M$ là thời gian để thực hiện một phép nhân phức $m$-bit, bởi vì chỉ cần một phép nhân để thu được mỗi $\omega^j$ từ một giá trị đã được tính trước đó. Các bước tiếp theo sẽ đòi hỏi nhiều hơn $O(KM)$ chu kỳ, vì vậy các lũy thừa của $\omega$ đã được tính với chi phí không đáng kể.

Mỗi phép biến đổi trong ba phép biến đổi Fourier bao gồm $k$ lượt, mỗi lượt bao gồm $K$ phép toán có dạng $a \leftarrow b + \omega^j c$, vì vậy tổng thời gian để tính các biến đổi Fourier là

$$O(kKM) = O(Mnk/l).$$

Cuối cùng, công việc liên quan đến việc tính các chữ số nhị phân của $u \cdot v$ bằng $(44)$ là $O\bigl(K(k + l)\bigr) = O(n + nk/l)$. Lấy tổng trên tất cả các phép toán, chúng ta thấy rằng tổng thời gian để nhân các số $n$-bit $u$ và $v$ sẽ là $O(n) + O(Mnk/l)$.

Bây giờ chúng ta hãy xem độ chính xác trung gian $m$ cần lớn đến mức nào, để biết $M$ cần lớn bao nhiêu. Để đơn giản, chúng ta sẽ hài lòng với các ước lượng an toàn về độ chính xác, thay vì tìm các cận tốt nhất có thể. Sẽ rất thuận tiện nếu tính tất cả các $\omega^j$ theo cách sao cho các xấp xỉ $(\omega^j)'$ của chúng ta sẽ thỏa mãn $|(\omega^j)'| \le 1$; điều kiện này rất dễ đảm bảo nếu chúng ta chặt cụt về phía không thay vì làm tròn, bởi vì $x_{r+1}^2 + y_{r+1}^2 = (1 + x_r^2 + y_r^2 + 2x_r)/(2 + 2x_r)$ trong $(46)$. Các phép toán mà chúng ta cần thực hiện với số học phức dấu phẩy tĩnh $m$-bit đều thu được bằng cách thay thế một phép tính chính xác có dạng $a \leftarrow b + \omega^j c$ bằng phép tính xấp xỉ

$$a' \leftarrow \operatorname{truncate}\bigl(b' + (\omega^j)' c'\bigr), \tag{48}$$

trong đó $b'$, $(\omega^j)'$, và $c'$ là các xấp xỉ đã được tính trước đó; tất cả các số phức này và các xấp xỉ của chúng đều bị chặn bởi $1$ về giá trị tuyệt đối. Nếu $|b' - b| \le \delta_1$, $|(\omega^j)' - \omega^j| \le \delta_2$, và $|c' - c| \le \delta_3$, không khó để thấy rằng chúng ta sẽ có $|a' - a| < \delta + \delta_1 + \delta_2 + \delta_3$, trong đó

$$\delta = |2^{-m} + 2^{-m} i| = 2^{1/2 - m}, \tag{49}$$

bởi vì chúng ta có $\bigl|(\omega^j)' c' - \omega^j c\bigr| = \bigl|\bigl((\omega^j)' - \omega^j\bigr) c' + \omega^j (c' - c)\bigr| \le \delta_2 + \delta_3$, và $\delta$ vượt quá sai số chặt cụt cực đại. Các xấp xỉ $(\omega^j)'$ thu được bằng cách bắt đầu với các xấp xỉ $\omega'_r$ cho các số được định nghĩa trong $(46)$, và chúng ta có thể

<!-- [Vol. 2 | Book Page 310 | PDF Page 322] -->
giả sử rằng $(46)$ được thực hiện với độ chính xác đủ để làm cho $|\omega'_r - \omega_r| < \delta$. Khi đó $(47)$ kéo theo rằng $\bigl|(\omega^j)' - \omega^j\bigr| < (2k - 1)\delta$ với mọi $j$, bởi vì sai số gây ra bởi nhiều nhất $k$ phép xấp xỉ và $k - 1$ phép chặt cụt.

Nếu chúng ta có sai số nhiều nhất là $\epsilon$ trước bất kỳ lượt nào của phép biến đổi Fourier nhanh, các phép toán của lượt đó do vậy có dạng $(48)$ trong đó $\delta_1 = \delta_3 = \epsilon$ và $\delta_2 = (2k - 1)\delta$; các sai số sau lượt đó sẽ nhiều nhất là $2\epsilon + 2k\delta$. Không có sai số nào trong Lượt 0, vì vậy bằng quy nạp theo $j$ chúng ta thấy rằng sai số cực đại sau Lượt $j$ bị chặn bởi $(2^j - 1) \cdot 2k\delta$, và các giá trị tính được của $\hat{u}_s$ sẽ thỏa mãn $\bigl|(\hat{u}_s)' - \hat{u}_s\bigr| < (2^k - 1) \cdot 2k\delta$. Một công thức tương tự sẽ đúng cho $(\hat{v}_s)'$; và chúng ta sẽ có

$$\bigl|(\hat{w}_s)' - \hat{w}_s\bigr| < 2(2^k - 1) \cdot 2k\delta + \delta < (4k 2^k - 2k)\delta.$$

Trong quá trình biến đổi ngược có thêm sự tích lũy sai số, nhưng phép chia cho $K = 2^k$ làm giảm nhẹ phần lớn sai số này; bằng cùng lập luận đó chúng ta thấy rằng các giá trị tính được $w'_r$ sẽ thỏa mãn

$$\bigl|(\hat{\hat{w}}_r)' - \hat{\hat{w}}_r\bigr| < 2^k (4k 2^k - 2k)\delta + (2^k - 1) 2k\delta; \qquad |w'_r - w_r| < 4k 2^k \delta.$$

Chúng ta cần đủ độ chính xác để làm cho $2^{2k+2l} w'_r$ làm tròn về đúng số nguyên $W_r$, do đó chúng ta cần

$$2^{2k + 2l + 2 + \lg k + k + 1/2 - m} \le \frac{1}{2}; \tag{50}$$

nghĩa là, $m \ge 3k + 2l + \lg k + 7/2$. Điều này sẽ thỏa mãn nếu chúng ta chỉ cần yêu cầu rằng

$$k \ge 7 \qquad \text{và} \qquad m \ge 4k + 2l. \tag{51}$$

Các hệ thức $(41)$ và $(51)$ có thể được sử dụng để xác định các tham số $k$, $l$, $m$ sao cho phép nhân mất $O(n) + O(Mnk/l)$ đơn vị thời gian, trong đó $M$ là thời gian để nhân các phân số $m$-bit.

Chẳng hạn, nếu chúng ta đang sử dụng MIX, giả sử chúng ta muốn nhân các số nhị phân có $n = 2^{13} = 8192$ bit mỗi số. Chúng ta có thể chọn $k = 11$, $l = 8$, $m = 60$, sao cho các phép toán $m$-bit cần thiết không gì khác hơn là số học độ chính xác kép. Do đó thời gian chạy $M$ cần thiết để thực hiện phép nhân phức dấu phẩy tĩnh $m$-bit sẽ tương đối nhỏ. Với các phép toán độ chính xác gấp ba, chúng ta có thể nâng lên chẳng hạn tới $k = l = 15$, $n \le 15 \cdot 2^{14}$, vượt xa dung lượng bộ nhớ của MIX. Trên một máy lớn hơn, chúng ta có thể nhân một cặp số gigabit nếu lấy $k = l = 27$ và $m = 44$.

Nghiên cứu sâu hơn về việc chọn $k$, $l$, và $m$ trên thực tế dẫn đến một kết luận khá đáng ngạc nhiên: *Đối với mọi mục đích thực tế, chúng ta có thể giả sử rằng $M$ là hằng số, và kỹ thuật nhân Schönhage–Strassen sẽ có thời gian chạy tỷ lệ tuyến tính với $n$.* Lý do là chúng ta có thể chọn $k = l$ và $m = 6k$; lựa chọn $k$ này luôn nhỏ hơn $\lg n$, vì vậy chúng ta sẽ không bao giờ cần sử dụng quá độ chính xác gấp sáu (sextuple precision) trừ khi $n$ lớn hơn kích thước từ của máy tính của chúng ta. (Cụ thể, $n$ sẽ phải lớn hơn dung lượng của một thanh ghi chỉ số, nên có lẽ chúng ta không thể chứa vừa các số $u$ và $v$ trong bộ nhớ chính.)

Do đó, bài toán thực tế về phép nhân nhanh đã được giải quyết, ngoại trừ những cải tiến về hệ số hằng. Trên thực tế, thuật toán tích chập toàn số nguyên của bài tập 4.6.4–59 có lẽ là một lựa chọn tốt hơn cho phép nhân độ chính xác cao trong thực tế.

<!-- [Vol. 2 | Book Page 311 | PDF Page 323] -->

Tuy nhiên, sự quan tâm của chúng ta đối với việc nhân các số lớn một phần mang tính lý thuyết, bởi vì thật thú vị khi khám phá những giới hạn tột cùng của độ phức tạp tính toán. Vì vậy chúng ta hãy tạm quên đi những cân nhắc thực tế và giả sử rằng $n$ cực kỳ khổng lồ, có lẽ lớn hơn nhiều so với số nguyên tử trong vũ trụ. Chúng ta có thể lấy $m$ xấp xỉ $6 \lg n$, và sử dụng đệ quy cùng thuật toán đó để thực hiện các phép nhân $m$-bit. Thời gian chạy sẽ thỏa mãn $T(n) = O\bigl(n T(\log n)\bigr)$; do đó

$$T(n) \le C n (C \lg n)(C \lg \lg n)(C \lg \lg \lg n)\ldots, \tag{52}$$

trong đó tích tiếp tục cho đến khi đạt tới một thừa số có $\lg \ldots \lg n \le 1$.

Schönhage và Strassen đã chỉ ra cách cải thiện cận trên lý thuyết này thành $O(n \log n \log \log n)$ trong bài báo của họ, bằng cách sử dụng các số *nguyên* $\omega$ để thực hiện các phép biến đổi Fourier nhanh trên các số nguyên, theo môđun các số có dạng $2^e + 1$. Cận trên này áp dụng cho các máy Turing, cụ thể là các máy tính có bộ nhớ hữu hạn và một số lượng hữu hạn các băng dài tùy ý.

Nếu chúng ta tự cho phép mình một máy tính mạnh hơn, với khả năng truy cập ngẫu nhiên tới bất kỳ số lượng từ nào có kích thước bị chặn, Schönhage đã chỉ ra rằng cận trên giảm xuống còn $O(n \log n)$. Bởi vì chúng ta có thể chọn $k = l$ và $m = 6k$, và chúng ta có thời gian để xây dựng một bảng cửu chương hoàn chỉnh gồm tất cả các tích khả dĩ $xy$ với $0 \le x, y < 2^{\lceil m/12 \rceil}$. (Số lượng các tích như vậy là $2^k$ hoặc $2^{k+1}$, và chúng ta có thể tính mỗi mục bảng bằng phép cộng từ một trong các mục đứng trước nó trong $O(k)$ bước, do đó $O(k 2^k) = O(n)$ bước sẽ là đủ cho phép tính.) Trong trường hợp này $M$ là thời gian cần thiết để thực hiện số học $12$ chữ số trong cơ số $2^{\lceil m/12 \rceil}$, và suy ra rằng $M = O(k) = O(\log n)$ bởi vì phép nhân $1$ chữ số có thể được thực hiện bằng tra bảng. (Thời gian để truy cập một từ bộ nhớ được giả sử là tỷ lệ với số bit trong địa chỉ của từ đó.)

Hơn nữa, Schönhage đã khám phá ra vào năm 1979 rằng một *máy con trỏ* (pointer machine) có thể thực hiện phép nhân $n$-bit trong $O(n)$ bước; xem bài tập 12. Các thiết bị như vậy (còn được gọi là "các máy sửa đổi lưu trữ" — storage modification machines — và "các ôtômat liên kết" — linking automata) dường như cung cấp các mô hình tính toán tốt nhất khi $n \to \infty$, như đã thảo luận ở cuối Mục 2.6. Vì vậy chúng ta có thể kết luận rằng phép nhân trong $O(n)$ bước là khả thi cho các mục đích lý thuyết cũng như trong thực tế.

Một máy tính đa năng khác thường có tên là Little Fermat, với khả năng đặc biệt là nhân các số nguyên lớn một cách nhanh chóng, đã được thiết kế vào năm 1986 bởi D. V. Chudnovsky, G. V. Chudnovsky, M. M. Denneau, và S. G. Younis. Phần cứng của nó nổi bật với số học nhanh theo môđun $2^{256} + 1$ trên các từ $257$-bit; khi đó một tích chập của các mảng $256$ từ có thể được thực hiện bằng cách sử dụng $256$ phép nhân đơn từ, cùng với ba phép biến đổi rời rạc chỉ đòi hỏi phép cộng, phép trừ và phép dịch. Điều này làm cho việc nhân hai số nguyên $10^6$-bit trở nên khả thi trong vòng chưa đầy $0.1$ giây, dựa trên thời gian chu kỳ đường ống (pipelined cycle time) xấp xỉ $60$ nano giây [*Proc. Third Int. Conf. on Supercomputing* **2** (1988), 498–499; *Contemporary Math.* **143** (1993), 136].

### D. Phép chia

Bây giờ khi chúng ta đã có các chương trình con hiệu quả cho phép nhân, chúng ta hãy xem xét bài toán ngược. Hóa ra phép chia có thể được thực hiện nhanh ngang ngửa phép nhân, chỉ sai khác một hệ số hằng.

<!-- [Vol. 2 | Book Page 312 | PDF Page 324] -->

Để chia một số $n$-bit $u$ cho một số $n$-bit $v$, trước hết chúng ta có thể tìm một xấp xỉ $n$-bit cho $1/v$, sau đó nhân với $u$ để thu được một xấp xỉ $\hat{q}$ cho $u/v$; cuối cùng, chúng ta có thể thực hiện sự hiệu chỉnh nhỏ cần thiết đối với $\hat{q}$ để đảm bảo rằng $0 \le u - qv < v$ bằng cách sử dụng một phép nhân khác. Từ lập luận này, chúng ta thấy rằng chỉ cần có một cách hiệu quả để xấp xỉ nghịch đảo của một số $n$-bit là đủ. Thuật toán sau đây thực hiện việc này, sử dụng "phương pháp Newton" như đã giải thích ở cuối Mục 4.3.1.

**Thuật toán R** (*Nghịch đảo độ chính xác cao*). Giả sử $v$ có biểu diễn nhị phân $v = (0.v_1 v_2 v_3 \ldots)_2$, trong đó $v_1 = 1$. Thuật toán này tính một xấp xỉ $z$ cho $1/v$, sao cho

$$|z - 1/v| \le 2^{-n}. \tag{54}$$

- **R1.** [Xấp xỉ ban đầu.] Đặt $z \leftarrow \frac{1}{4}\lfloor 32/(4v_1 + 2v_2 + v_3)\rfloor$ và $k \leftarrow 0$.
- **R2.** [Phép lặp Newton.] (Tại thời điểm này chúng ta có một số $z$ có dạng nhị phân $(xx.xx \ldots x)_2$ với $2^k + 1$ chữ số sau dấu tách phần phân, và $z \le 2$.) Tính chính xác $z^2 = (xxx.xx \ldots x)_2$, sử dụng một chương trình con nhân tốc độ cao. Sau đó tính chính xác $V_k z^2$, trong đó $V_k = (0.v_1 v_2 \ldots v_{2^{k+1}+3})_2$. Tiếp theo đặt $z \leftarrow 2z - V_k z^2 + r$, trong đó $0 \le r < 2^{-2^{k+1}-1}$ được cộng thêm nếu cần để làm tròn $z$ lên sao cho nó là một bội số của $2^{-2^{k+1}-1}$. Cuối cùng, đặt $k \leftarrow k + 1$.
- **R3.** [Kiểm tra kết thúc.] Nếu $2^k < n$, quay lại bước R2; nếu không thì thuật toán kết thúc. $\blacksquare$

Thuật toán này dựa trên một gợi ý của S. A. Cook. Một kỹ thuật tương tự đã được sử dụng trong phần cứng máy tính [xem Anderson, Earle, Goldschmidt, và Powers, *IBM J. Res. Dev.* **11** (1967), 48–52]. Tất nhiên, cần phải kiểm tra độ chính xác của Thuật toán R khá cẩn thận, bởi vì nó tiến rất sát đến ranh giới mất chính xác. Chúng ta sẽ chứng minh bằng quy nạp rằng

$$z \le 2 \qquad \text{và} \qquad |z - 1/v| \le 2^{-2^k} \tag{55}$$

ở đầu và cuối bước R2.

Vì mục đích này, đặt $\delta_k = 1/v - z_k$, trong đó $z_k$ là giá trị của $z$ sau $k$ lần lặp của bước R2. Để bắt đầu quy nạp theo $k$, chúng ta có

$$\delta_0 = 1/v - 8/v' + (32/v' - \lfloor 32/v'\rfloor)/4 = \eta_1 + \eta_2,$$

trong đó $v' = (v_1 v_2 v_3)_2$ và $\eta_1 = (v' - 8v)/vv'$, sao cho chúng ta có $-\frac{1}{2} < \eta_1 \le 0$ và $0 \le \eta_2 < \frac{1}{4}$. Do đó $|\delta_0| < \frac{1}{2}$. Bây giờ giả sử rằng $(55)$ đã được kiểm chứng với $k$; khi đó

$$\begin{aligned}
\delta_{k+1} = 1/v - z_{k+1} &= 1/v - z_k - z_k(1 - z_k V_k) - r \\
&= \delta_k - z_k(1 - z_k v) - z_k^2(v - V_k) - r \\
&= \delta_k - (1/v - \delta_k)v \delta_k - z_k^2(v - V_k) - r \\
&= v\delta_k^2 - z_k^2(v - V_k) - r.
\end{aligned}$$

Bây giờ $0 \le v\delta_k^2 < \delta_k^2 \le (2^{-2^k})^2 = 2^{-2^{k+1}}$, và

$$0 \le z^2(v - V_k) + r < 4(2^{-2^{k+1}-3}) + 2^{-2^{k+1}-1} = 2^{-2^{k+1}},$$

<!-- [Vol. 2 | Book Page 313 | PDF Page 325] -->

vì vậy $|\delta_{k+1}| \le 2^{-2^{k+1}}$. Chúng ta vẫn phải kiểm chứng bất đẳng thức đầu tiên của $(55)$; để chỉ ra rằng $z_{k+1} \le 2$, có ba trường hợp:
- a) $V_k = \frac{1}{2}$; khi đó $z_{k+1} = 2$.
- b) $V_k \ne \frac{1}{2} = V_{k-1}$; khi đó $z_k = 2$, vì vậy $2z_k - z_k^2 V_k \le 2 - 2^{-2^{k+1}-1}$.
- c) $V_{k-1} \ne \frac{1}{2}$; khi đó $z_{k+1} = 1/v - \delta_{k+1} < 2 - 2^{-2^{k+1}} \le 2$, vì $k > 0$.

Thời gian chạy của Thuật toán R bị chặn bởi

$$2T(4n) + 2T(2n) + 2T(n) + 2T(\tfrac{1}{2}n) + \cdots + O(n)$$

bước, trong đó $T(n)$ là một cận trên cho thời gian cần thiết để thực hiện một phép nhân các số $n$-bit. Nếu $T(n)$ có dạng $n f(n)$ với một hàm đơn điệu không giảm $f(n)$ nào đó, chúng ta có

$$T(4n) + T(2n) + T(n) + \cdots < T(8n), \tag{56}$$

vì vậy phép chia có thể được thực hiện với tốc độ tương đương với tốc độ của phép nhân, chỉ sai khác một hệ số hằng.

R. P. Brent đã chỉ ra rằng các hàm như $\log x$, $\exp x$, và $\arctan x$ có thể được tính đến $n$ bit có nghĩa trong $O\bigl(M(n)\log n\bigr)$ bước, nếu mất $M(n)$ đơn vị thời gian để nhân các số $n$-bit [*JACM* **23** (1976), 242–251].

### E. Phép nhân trong thời gian thực

Thật tự nhiên khi tự hỏi liệu phép nhân các số $n$-bit có thể được hoàn thành chỉ trong $n$ bước hay không. Chúng ta đã đi từ cấp $n^2$ xuống đến cấp $n$, vì vậy có lẽ chúng ta có thể ép thời gian xuống mức tối thiểu tuyệt đối. Trên thực tế, hoàn toàn có thể xuất ra kết quả nhanh ngang với tốc độ chúng ta nhập các chữ số vào, nếu chúng ta rời bỏ lĩnh vực lập trình máy tính thông thường và tự cho phép mình chế tạo một máy tính có số lượng linh kiện không giới hạn cùng hoạt động một lúc.

Một *mảng lặp tuyến tính* (linear iterative array) gồm các ôtômat là một tập hợp các thiết bị $M_1$, $M_2$, $M_3$, $\ldots$ mà mỗi thiết bị có thể ở trong một tập hợp hữu hạn các "trạng thái" tại mỗi bước của phép tính. Các máy $M_2$, $M_3$, $\ldots$ đều có mạch điện *giống hệt nhau*, và trạng thái của chúng tại thời điểm $t + 1$ là một hàm của trạng thái của chính chúng tại thời điểm $t$ cũng như trạng thái của các láng giềng bên trái và bên phải của chúng tại thời điểm $t$. Máy đầu tiên $M_1$ hơi khác một chút: Trạng thái của nó tại thời điểm $t + 1$ là một hàm của trạng thái của chính nó và của $M_2$ tại thời điểm $t$, và đồng thời của *đầu vào* tại thời điểm $t$. *Đầu ra* của một mảng lặp tuyến tính là một hàm được định nghĩa trên các trạng thái của $M_1$.

Gọi $u = (u_{n-1} \ldots u_1 u_0)_2$, $v = (v_{n-1} \ldots v_1 v_0)_2$, và $q = (q_{n-1} \ldots q_1 q_0)_2$ là các số nhị phân, và đặt $uv + q = w = (w_{2n-1} \ldots w_1 w_0)_2$. Có một sự kiện đáng chú ý là một mảng lặp tuyến tính có thể được xây dựng, độc lập với $n$, sẽ xuất ra $w_0$, $w_1$, $w_2$, $\ldots$ tại các thời điểm $1$, $2$, $3$, $\ldots$, nếu nó được cung cấp các đầu vào $(u_0, v_0, q_0)$, $(u_1, v_1, q_1)$, $(u_2, v_2, q_2)$, $\ldots$ tại các thời điểm $0$, $1$, $2$, $\ldots$.

Chúng ta có thể phát biểu hiện tượng này bằng ngôn ngữ của phần cứng máy tính bằng cách nói rằng có thể thiết kế một môđun mạch tích hợp đơn lẻ với tính chất sau đây: Nếu chúng ta nối dây đủ nhiều các con chip này lại với nhau thành một đường thẳng, với mỗi môđun chỉ giao tiếp với các láng giềng bên trái và bên phải của nó, mạch điện thu được sẽ tạo ra tích $2n$-bit của các số $n$-bit trong đúng $2n$ xung nhịp đồng hồ.

<!-- [Vol. 2 | Book Page 314 | PDF Page 326] -->

**Bảng 2**
PHÉP NHÂN TRONG MỘT MẢNG LẶP TUYẾN TÍNH

$$\begin{array}{c@{\quad}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c}
\hline
\text{Thời điểm} & \multicolumn{2}{c}{\text{Đầu vào}} & \multicolumn{5}{c}{\text{Môđun } M_1} & \multicolumn{5}{c}{\text{Môđun } M_2} & \multicolumn{5}{c}{\text{Môđun } M_3} \\
\hline
& \begin{matrix} u_j \\ v_j \end{matrix} & q_j & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} \\
\hline
0 & \begin{matrix} 1 \\ 1 \end{matrix} & 1 & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
1 & \begin{matrix} 1 \\ 1 \end{matrix} & 1 & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
2 & \begin{matrix} 1 \\ 1 \end{matrix} & 0 & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
3 & \begin{matrix} 0 \\ 0 \end{matrix} & 1 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
4 & \begin{matrix} 1 \\ 1 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 1 \end{matrix} & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
5 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 1 \end{matrix} & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
6 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
7 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} \\[10pt]
8 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
9 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
10 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
11 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\
\hline
\end{array}$$

<!-- [Vol. 2 | Book Page 315 | PDF Page 327] -->

Ý tưởng cơ bản có thể được hiểu như sau. Tại thời điểm $0$, máy $M_1$ nhận biết $(u_0, v_0, q_0)$ và do đó nó có thể xuất ra $(u_0 v_0 + q_0) \bmod 2$ tại thời điểm $1$. Sau đó nó thấy $(u_1, v_1, q_1)$ và có thể xuất ra $(u_0 v_1 + u_1 v_0 + q_1 + k_1) \bmod 2$, trong đó $k_1$ là "số nhớ" còn lại từ bước trước, tại thời điểm $2$. Tiếp theo nó thấy $(u_2, v_2, q_2)$ và xuất ra $(u_0 v_2 + u_1 v_1 + u_2 v_0 + q_2 + k_2) \bmod 2$; hơn nữa, trạng thái của nó lưu giữ các giá trị của $u_2$ và $v_2$ để máy $M_2$ sẽ có thể nhận biết các giá trị này tại thời điểm $3$, và $M_2$ sẽ có thể tính $u_2 v_2$ phục vụ cho $M_1$ tại thời điểm $4$. Máy $M_1$ về cơ bản thu xếp để khởi động $M_2$ nhân dãy $(u_2, v_2)$, $(u_3, v_3)$, $\ldots$, và $M_2$ cuối cùng sẽ giao cho $M_3$ công việc nhân $(u_4, v_4)$, $(u_5, v_5)$, v.v. May mắn thay, mọi thứ vừa vặn khớp với nhau nên không có thời gian nào bị mất đi. Độc giả sẽ thấy thú vị khi suy ra thêm các chi tiết từ mô tả hình thức dưới đây.

Mỗi ôtômat có $2^{11}$ trạng thái $(c, x_0, y_0, x_1, y_1, x, y, z_2, z_1, z_0)$, trong đó $0 \le c < 4$ và mỗi giá trị trong số các $x$, $y$, và $z$ đều bằng $0$ hoặc $1$. Ban đầu, tất cả các thiết bị đều ở trạng thái $(0, 0, 0, 0, 0, 0, 0, 0, 0, 0)$. Giả sử rằng một máy $M_j$, với $j > 1$, đang ở trạng thái $(c, x_0, y_0, x_1, y_1, x, y, z_2, z_1, z_0)$ tại thời điểm $t$, và láng giềng bên trái của nó $M_{j-1}$ đang ở trạng thái $(c^l, x_0^l, y_0^l, x_1^l, y_1^l, x^l, y^l, z_2^l, z_1^l, z_0^l)$ trong khi láng giềng bên phải của nó $M_{j+1}$ đang ở trạng thái $(c^r, x_0^r, y_0^r, x_1^r, y_1^r, x^r, y^r, z_2^r, z_1^r, z_0^r)$ tại thời điểm đó. Khi đó máy $M_j$ sẽ chuyển sang trạng thái $(c', x'_0, y'_0, x'_1, y'_1, x', y', z'_2, z'_1, z'_0)$ tại thời điểm $t + 1$, trong đó

$$\begin{aligned}
c' &= \min(c + 1, 3) &&\text{nếu } c^l = 3, & 0 \qquad &\text{trong trường hợp ngược lại;} \\
(x'_0, y'_0) &= (x^l, y^l) &&\text{nếu } c = 0, & (x_0, y_0) \quad &\text{trong trường hợp ngược lại;} \\
(x'_1, y'_1) &= (x^l, y^l) &&\text{nếu } c = 1, & (x_1, y_1) \quad &\text{trong trường hợp ngược lại;} \\
(x', y') &= (x^l, y^l) &&\text{nếu } c \ge 2, & (x, y) \qquad &\text{trong trường hợp ngược lại;}
\end{aligned} \tag{57}$$

và $(z'_2 z'_1 z'_0)_2$ là ký hiệu nhị phân cho

$$z_0^r + z_1 + z_2^l + \begin{cases}
x^l y^l & \text{nếu } c = 0; \\
x_0 y^l + x^l y_0 & \text{nếu } c = 1; \\
x_0 y^l + x_1 y_1 + x^l y_0 & \text{nếu } c = 2; \\
x_0 y^l + x_1 y + x y_1 + x^l y_0 & \text{nếu } c = 3.
\end{cases} \tag{58}$$

Máy ngoài cùng bên trái $M_1$ hành xử gần như giống hệt các máy khác; nó hoạt động chính xác như thể có một máy ở bên trái của nó đang ở trạng thái $(3, 0, 0, 0, 0, u, v, q, 0, 0)$ khi nó đang nhận các đầu vào $(u, v, q)$. Đầu ra của mảng là thành phần $z_0$ của $M_1$.

Bảng 2 cho thấy một ví dụ về mảng này hoạt động trên các đầu vào

$$u = v = (\ldots 00010111)_2, \qquad q = (\ldots 00001011)_2.$$

Dãy đầu ra xuất hiện ở phần dưới bên phải của các trạng thái của $M_1$:

$$0, 0, 1, 1, 1, 0, 0, 0, 0, 1, 0, \ldots,$$

biểu diễn số $(\ldots 01000011100)_2$ từ phải sang trái.

Cách xây dựng này dựa trên một cách xây dựng tương tự được công bố lần đầu tiên bởi A. J. Atrubin, *IEEE Trans.* **EC-14** (1965), 394–399.

Dù nhanh đến vậy, mảng lặp chỉ tối ưu khi các bit đầu vào đến từng bit một. Nếu tất cả các bit đầu vào đều có mặt đồng thời, chúng ta ưa chuộng mạch song song sẽ thu được tích của hai số $n$-bit sau $O(\log n)$ mức

<!-- [Vol. 2 | Book Page 316 | PDF Page 328] -->

trễ (levels of delay). Các mạch hiệu quả thuộc loại đó đã được mô tả, chẳng hạn, bởi C. S. Wallace, *IEEE Trans.* **EC-13** (1964), 14–17; D. E. Knuth, *The Stanford GraphBase* (New York: ACM Press, 1994), 270–279.

S. Winograd [*JACM* **14** (1967), 793–802] đã khảo sát thời gian nhân tối thiểu có thể đạt được trong một mạch lôgic khi biết trước $n$ và khi các đầu vào có sẵn tất cả cùng một lúc dưới dạng mã hóa tùy ý. Đối với các câu hỏi tương tự khi cả phép nhân và phép cộng đều phải được hỗ trợ đồng thời, xem A. C. Yao, *STOC* **13** (1981), 308–311; Mansour, Nisan, và Tiwari, *STOC* **22** (1990), 235–243.

> *Phép nhân là nỗi phiền não của tôi,*
> *Và Phép chia cũng tệ chẳng kém:*
> *Quy tắc Vàng là chiếc ghế làm tôi vấp ngã,*
> *Và Thực hành khiến tôi phát điên.*
> — BẢN THẢO ĐƯỢC SƯU TẦM BỞI J. O. HALLIWELL (khoảng 1570)

### BÀI TẬP

**1.** $[22]$ Ý tưởng được biểu diễn trong $(2)$ có thể được tổng quát hóa cho hệ thập phân, nếu cơ số $2$ được thay bằng $10$. Sử dụng tổng quát hóa này, hãy tính $1234$ nhân với $2341$ (quy tích của các số bốn chữ số này về ba tích của các số hai chữ số, và quy mỗi tích sau về các tích của các số một chữ số).

**2.** $[M22]$ Chứng minh rằng, ở bước T1 của Thuật toán T, giá trị của $R$ hoặc giữ nguyên hoặc tăng lên một khi chúng ta đặt $R \leftarrow \lfloor\sqrt{Q}\rfloor$. (Do đó, như đã nhận xét trong bước đó, chúng ta không cần tính căn bậc hai.)

**3.** $[M22]$ Chứng minh rằng các dãy $q_k$ và $r_k$ được định nghĩa trong Thuật toán T thỏa mãn bất đẳng thức $2^{q_k + 1} (2r_k)^{r_k} \le 2^{q_{k-1} + q_k}$, khi $k > 0$.

► **4.** $[28]$ (K. Baker.) Chỉ ra rằng sẽ có lợi nếu tính giá trị đa thức $W(x)$ tại các điểm $x = -r, \ldots, 0, \ldots, r$ thay vì tại các điểm không âm $x = 0, 1, \ldots, 2r$ như trong Thuật toán T. Đa thức $U(x)$ có thể được viết là

$$U(x) = U_e(x^2) + x U_o(x^2),$$

và tương tự $V(x)$ cùng $W(x)$ có thể được khai triển theo cách này; hãy chỉ ra cách khai thác ý tưởng này, thu được các phép tính nhanh hơn ở các bước T7 và T8.

► **5.** $[35]$ Chỉ ra rằng nếu ở bước T1 của Thuật toán T chúng ta đặt $R \leftarrow \lceil\sqrt{2Q}\rceil + 1$ thay vì đặt $R \leftarrow \lfloor\sqrt{Q}\rfloor$, với các giá trị ban đầu thích hợp của $q_0$, $q_1$, $r_0$, và $r_1$, thì $(21)$ có thể được cải thiện thành $t_k \le q_{k+1} 2^{\sqrt{2 \lg q_{k+1}}} (\lg q_{k+1})$.

**6.** $[M23]$ Chứng minh rằng sáu số trong $(24)$ nguyên tố cùng nhau từng đôi một.

**7.** $[M23]$ Chứng minh $(25)$.

**8.** $[M20]$ Đúng hay sai: Chúng ta có thể bỏ qua việc đảo ngược bit $(s_{k-1}, \ldots, s_0) \to (s_0, \ldots, s_{k-1})$ trong $(39)$, bởi vì đằng nào phép biến đổi Fourier ngược cũng sẽ đảo ngược lại các bit một lần nữa.

**9.** $[M15]$ Giả sử phương pháp biến đổi Fourier trong văn bản được áp dụng với tất cả các lần xuất hiện của $\omega$ được thay bằng $\omega^q$, trong đó $q$ là một số nguyên cố định nào đó. Hãy tìm một hệ thức đơn giản giữa các số $(\tilde{u}_0, \tilde{u}_1, \ldots, \tilde{u}_{K-1})$ thu được bằng thủ tục tổng quát này và các số $(\hat{u}_0, \hat{u}_1, \ldots, \hat{u}_{K-1})$ thu được khi $q = 1$.

<!-- [Vol. 2 | Book Page 317 | PDF Page 329] -->

**10.** $[M26]$ Việc đổi tỷ lệ trong $(43)$ làm cho rõ ràng rằng tất cả các số phức $A^{[j]}$ được tính bởi lượt $j$ của chương trình con biến đổi sẽ nhỏ hơn $2^{j-k}$ về giá trị tuyệt đối, trong quá trình tính $\hat{u}_s$ và $\hat{v}_s$ trong thuật toán nhân Schönhage–Strassen. Hãy chỉ ra rằng tất cả các $A^{[j]}$ sẽ nhỏ hơn $1$ về giá trị tuyệt đối trong phép biến đổi Fourier *thứ ba* (phép tính $\hat{\hat{w}}_r$).

► **11.** $[M26]$ Nếu $n$ cố định, cần bao nhiêu ôtômat trong mảng lặp tuyến tính được định nghĩa bởi $(57)$ và $(58)$ để tính tích của các số $n$-bit? (Hãy chú ý rằng ôtômat $M_j$ chỉ bị ảnh hưởng bởi thành phần $z_0^r$ của máy ở bên phải nó, vì vậy chúng ta có thể loại bỏ tất cả các ôtômat có thành phần $z_0$ luôn bằng không bất cứ khi nào các đầu vào là các số $n$-bit.)

► **12.** $[M41]$ (A. Schönhage.) Mục đích của bài tập này là chứng minh rằng một dạng đơn giản của máy con trỏ có thể nhân các số $n$-bit trong $O(n)$ bước. Máy không có các phương tiện tích hợp sẵn cho số học; tất cả những gì nó làm là thao tác với các nút (nodes) và các con trỏ (pointers). Mỗi nút có cùng một số lượng hữu hạn các trường liên kết, và có hữu hạn các thanh ghi liên kết. Các phép toán duy nhất mà máy này có thể thực hiện là:
- i) đọc một bit đầu vào và nhảy nếu bit đó là $0$;
- ii) xuất ra $0$ hoặc $1$;
- iii) nạp vào một thanh ghi nội dung của một thanh ghi khác hoặc nội dung của một trường liên kết trong một nút được trỏ tới bởi một thanh ghi;
- iv) lưu nội dung của một thanh ghi vào một trường liên kết trong một nút được trỏ tới bởi một thanh ghi;
- v) nhảy nếu hai thanh ghi bằng nhau;
- vi) tạo một nút mới và làm cho một thanh ghi trỏ tới nó;
- vii) dừng.

Hãy cài đặt hiệu quả phương pháp nhân dùng biến đổi Fourier trên một máy như vậy. [*Gợi ý:* Trước hết hãy chỉ ra rằng nếu $N$ là một số nguyên dương bất kỳ, có thể tạo ra $N$ nút biểu diễn các số nguyên $\{0, 1, \ldots, N - 1\}$, trong đó nút biểu diễn $p$ có các con trỏ trỏ tới các nút biểu diễn $p + 1$, $\lfloor p/2\rfloor$, và $2p$. Các nút này có thể được tạo ra trong $O(N)$ bước. Hãy chỉ ra rằng số học với cơ số $N$ bây giờ có thể được mô phỏng mà không gặp khó khăn gì: Ví dụ, mất $O(\log N)$ bước để tìm nút cho $(p + q) \bmod N$ và để xác định xem $p + q \ge N$ hay không, khi biết các con trỏ trỏ tới $p$ và $q$; và phép nhân có thể được mô phỏng trong $O(\log N)^2$ bước. Bây giờ xét thuật toán trong văn bản, với $k = l$ và $m = 6k$ và $N = 2^{\lceil m/13\rceil}$, sao cho tất cả các đại lượng trong các phép tính số học dấu phẩy tĩnh là các số nguyên $13$ chữ số với cơ số $N$. Cuối cùng, hãy chỉ ra rằng mỗi lượt của các phép biến đổi Fourier nhanh có thể được thực hiện trong $O\bigl(K + (N \log N)^2\bigr) = O(K)$ bước, bằng cách sử dụng ý tưởng sau đây: Mỗi phép gán trong số $K$ phép gán cần thiết có thể được "biên dịch" thành một danh sách bị chặn gồm các lệnh cho một máy tính mô phỏng kiểu MIX có kích thước từ là $N$, và các lệnh cho $K$ máy như vậy hoạt động song song có thể được mô phỏng trong $O\bigl(K + (N \log N)^2\bigr)$ bước nếu trước tiên chúng được sắp xếp sao cho tất cả các lệnh giống hệt nhau được thực hiện cùng nhau. (Hai lệnh là giống hệt nhau nếu chúng có cùng mã lệnh, cùng nội dung thanh ghi, và cùng nội dung toán hạng bộ nhớ.) Lưu ý rằng $N^2 = O(n^{12/13})$, vì vậy $(N \log N)^2 = O(K)$.]

**13.** $[M25]$ (A. Schönhage.) Một cận trên tốt cho thời gian cần thiết để nhân một số $m$-bit với một số $n$-bit là gì, khi cả $m$ và $n$ đều rất lớn nhưng $n$ lớn hơn $m$ rất nhiều, dựa trên các kết quả đã thảo luận trong phần này cho trường hợp $m = n$?

**14.** $[M42]$ Viết một chương trình cho Thuật toán T, kết hợp các cải tiến của bài tập 4. So sánh nó với một chương trình cho Thuật toán 4.3.1M và với một chương trình dựa trên $(2)$, để xem $n$ phải lớn đến mức nào trước khi Thuật toán T trở thành một sự cải thiện.

<!-- [Vol. 2 | Book Page 318 | PDF Page 330] -->

**15.** $[M49]$ (S. A. Cook.) Một thuật toán nhân được gọi là *trực tuyến* (online) nếu các bit đầu vào thứ $(k + 1)$ của các toán hạng, tính từ phải sang trái, không được đọc cho đến khi bit đầu ra thứ $k$ đã được tạo ra. Các thuật toán nhân trực tuyến nhanh nhất có thể đạt được trên các loài ôtômat khác nhau là gì?

► **16.** $[25]$ Chứng minh rằng chỉ mất $O(K \log K)$ phép toán số học để tính biến đổi Fourier rời rạc $(35)$, ngay cả khi $K$ không phải là một lũy thừa của $2$. [*Gợi ý:* Viết lại $(35)$ dưới dạng

$$\hat{u}_s = \omega^{-s^2/2} \sum_{0 \le t < K} \omega^{(s+t)^2/2} \omega^{-t^2/2} u_t$$

và biểu diễn tổng này như một tích chập.]

**17.** $[M26]$ Lược đồ nhân của Karatsuba $(2)$ thực hiện $K_n$ phép nhân $1$ chữ số khi nó tạo tích của các số $n$ chữ số, trong đó $K_1 = 1$, $K_{2n} = 3K_n$, và $K_{2n+1} = 2K_{n+1} + K_n$ với $n \ge 1$. Hãy "giải" hệ thức truy hồi này bằng cách tìm một công thức tường minh cho $K_n$ khi $n = 2^{e_1} + 2^{e_2} + \cdots + 2^{e_t}$, $e_1 > e_2 > \cdots > e_t \ge 0$.

► **18.** $[M30]$ Nghĩ ra một lược đồ cấp phát bộ nhớ cho các kết quả trung gian khi phép nhân được thực hiện bởi một thuật toán đệ quy dựa trên $(2)$: Cho trước hai số nguyên $N$ chữ số $u$ và $v$, mỗi số nằm trong $N$ vị trí bộ nhớ liên tiếp, hãy chỉ ra cách sắp xếp phép tính sao cho tích $uv$ xuất hiện trong $2N$ vị trí ít có nghĩa nhất của một vùng lưu trữ làm việc có $\bigl(3N + O(\log N)\bigr)$ vị trí.

► **19.** $[M23]$ Chỉ ra cách tính $uv \bmod m$ với một số lượng bị chặn các phép toán đáp ứng các quy tắc cơ bản của bài tập 3.2.1.1–11, nếu bạn cũng được phép kiểm tra xem một toán hạng có nhỏ hơn toán hạng kia hay không. Cả $u$ và $v$ đều là biến số, nhưng $m$ là hằng số. *Gợi ý:* Xét sự phân rã trong $(2)$.
