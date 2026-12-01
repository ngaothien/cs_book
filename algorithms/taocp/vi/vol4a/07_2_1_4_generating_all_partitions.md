<!-- [Vol. 4A | Book Page 390 | PDF Page 407] -->
<a id="page-390"></a>

#### 7.2.1.4. Sinh tất cả các phân hoạch (Generating all partitions)

Cuốn sách tuyệt vời *Enumerative Combinatorics* (1986) của Richard Stanley mở đầu bằng việc thảo luận về Mười Hai Con Đường (The Twelvefold Way), một mảng $2 \times 2 \times 3$ gồm các bài toán tổ hợp cơ bản thường xuyên nảy sinh trong thực tế (xem Bảng 1), dựa trên một loạt bài giảng của Gian-Carlo Rota. Cả mười hai bài toán cơ bản này đều có thể được mô tả thông qua các cách đặt một số lượng quả bóng cho trước vào một số lượng chiếc bình cho trước. Ví dụ, có chín cách đặt 2 quả bóng vào 3 chiếc bình nếu các quả bóng và các chiếc bình đều được đánh nhãn:

![Nine ways to put 2 labeled balls into 3 labeled urns](../../assets/vol4a/fig_07_2_1_4_balls_urns_9.png)

(Thứ tự của các quả bóng *bên trong* một chiếc bình được bỏ qua.) Nhưng nếu các quả bóng không được đánh nhãn, một số cách sắp xếp trong số này là không thể phân biệt được với nhau, do đó chỉ có thể có sáu cách khác nhau:

![Six ways to put 2 unlabeled balls into 3 labeled urns](../../assets/vol4a/fig_07_2_1_4_eq01_balls_urns_6.png)

$$\tag{1}$$

Nếu các chiếc bình không được đánh nhãn, những cách sắp xếp như ![Urns 1 2](../../assets/vol4a/fig_07_2_1_4_urns_inline_1.png) và ![Urns 2 empty 1](../../assets/vol4a/fig_07_2_1_4_urns_inline_2.png) về cơ bản là giống nhau, do đó chỉ có hai trong số chín cách sắp xếp ban đầu là có thể phân biệt được. Và nếu ta có ba quả bóng được đánh nhãn, những cách phân biệt duy nhất để đặt chúng vào ba chiếc bình không được đánh nhãn là

![Five ways to put 3 labeled balls into 3 unlabeled urns](../../assets/vol4a/fig_07_2_1_4_eq02_balls_urns_5.png)

$$\tag{2}$$

Cuối cùng, nếu cả bóng lẫn bình đều không được đánh nhãn, năm khả năng này rút gọn lại chỉ còn ba:

![Three ways to put 3 unlabeled balls into 3 unlabeled urns](../../assets/vol4a/fig_07_2_1_4_eq03_balls_urns_3.png)

$$\tag{3}$$

Mười Hai Con Đường xét tất cả các cách sắp xếp khả dĩ khi các quả bóng và các chiếc bình được đánh nhãn hoặc không được đánh nhãn, và khi các chiếc bình có thể tùy chọn bị đòi hỏi phải chứa ít nhất một quả bóng hoặc nhiều nhất một quả bóng.

**Bảng 1**
MƯỜI HAI CON ĐƯỜNG (THE TWELVEFOLD WAY)

| *số bóng mỗi bình* | không hạn chế | $\le 1$ | $\ge 1$ |
| :---: | :---: | :---: | :---: |
| $n$ bóng có nhãn,<br>$m$ bình có nhãn | các bộ $n$<br>của $m$ phần tử | các chỉnh hợp chập $n$<br>của $m$ phần tử | các phân hoạch của $\{1, \dots, n\}$<br>thành $m$ phần có thứ tự |
| $n$ bóng không nhãn,<br>$m$ bình có nhãn | các tổ hợp lặp chập $n$<br>của $m$ phần tử | các tổ hợp chập $n$<br>của $m$ phần tử | các phân tích (compositions) của $n$<br>thành $m$ phần |
| $n$ bóng có nhãn,<br>$m$ bình không nhãn | các phân hoạch của $\{1, \dots, n\}$<br>thành $\le m$ phần | $n$ chim bồ câu<br>vào $m$ chuồng | các phân hoạch của $\{1, \dots, n\}$<br>thành $m$ phần |
| $n$ bóng không nhãn,<br>$m$ bình không nhãn | các phân hoạch của $n$<br>thành $\le m$ phần | $n$ chim bồ câu<br>vào $m$ chuồng | các phân hoạch của $n$<br>thành $m$ phần |

<!-- [Vol. 4A | Book Page 391 | PDF Page 408] -->
<a id="page-391"></a>

Chúng ta đã tìm hiểu về các bộ $n$, các hoán vị (chỉnh hợp), các tổ hợp, và các phân tích (compositions) trong những mục trước của chương này; và hai trong số mười hai ô trong Bảng 1 là tầm thường (đó là những ô liên quan đến "chim bồ câu"). Vì vậy chúng ta có thể hoàn tất việc nghiên cứu toán học tổ hợp cổ điển bằng cách tìm hiểu về năm ô còn lại trong bảng, tất cả đều liên quan đến *các phân hoạch* (partitions).

> *Chúng ta hãy bắt đầu bằng việc thừa nhận rằng từ "phân hoạch"*
> *có vô số ý nghĩa trong toán học.*
> *Bất cứ khi nào việc chia một đối tượng nào đó thành các đối tượng con được thực hiện,*
> *từ phân hoạch nhiều khả năng sẽ xuất hiện.*
> — GEORGE ANDREWS, *The Theory of Partitions* (1976)

Hai khái niệm khá khác nhau cùng chia sẻ một cái tên: *Các phân hoạch của một tập hợp* là những cách chia nhỏ nó thành các tập con khác rỗng, rời nhau; như vậy (2) minh họa năm phân hoạch của $\{1, 2, 3\}$, đó là

$$\{1, 2, 3\}, \qquad \{1, 2\}\{3\}, \qquad \{1, 3\}\{2\}, \qquad \{1\}\{2, 3\}, \qquad \{1\}\{2\}\{3\}. \tag{4}$$

Và *các phân hoạch của một số nguyên* là những cách viết nó dưới dạng một tổng các số nguyên dương, không kể thứ tự; như vậy (3) minh họa ba phân hoạch của $3$, đó là

$$3, \qquad\qquad 2 + 1, \qquad\qquad 1 + 1 + 1. \tag{5}$$

Chúng ta sẽ tuân theo thông lệ phổ biến là gọi các phân hoạch số nguyên đơn giản là "các phân hoạch" (partitions), không kèm theo tính từ bổ nghĩa nào; loại kia sẽ được gọi là "các phân hoạch tập hợp" (set partitions) trong những phần tiếp theo, để làm rõ sự phân biệt. Cả hai loại phân hoạch đều quan trọng, vì vậy chúng ta sẽ lần lượt nghiên cứu từng loại một.

**Sinh tất cả các phân hoạch của một số nguyên.** Một phân hoạch của $n$ có thể được định nghĩa một cách hình thức như một dãy các số nguyên không âm $a_1 \ge a_2 \ge \cdots$ sao cho $n = a_1 + a_2 + \cdots$; ví dụ, một phân hoạch của $7$ có $a_1 = a_2 = 3$, $a_3 = 1$, và $a_4 = a_5 = \cdots = 0$. Số lượng các số hạng khác không được gọi là số *phần* (parts), và các số hạng bằng không thường được lược bỏ. Do đó ta viết $7 = 3 + 3 + 1$, hoặc đơn giản là $331$ để tiết kiệm không gian khi ngữ cảnh đã rõ ràng.

Cách đơn giản nhất để sinh tất cả các phân hoạch, và cũng là một trong những cách nhanh nhất, là duyệt chúng theo thứ tự từ điển ngược (reverse lexicographic order), bắt đầu với '$n$' và kết thúc với '$11\dots 1$'. Ví dụ, các phân hoạch của $8$ là

$$\begin{gathered}
8,\ 71,\ 62,\ 611,\ 53,\ 521,\ 5111,\ 44,\ 431,\ 422,\ 4211,\ 41111,\ 332,\ 3311, \\
3221,\ 32111,\ 311111,\ 2222,\ 22211,\ 221111,\ 2111111,\ 11111111,
\end{gathered} \tag{6}$$

khi được liệt kê theo thứ tự này.

Nếu một phân hoạch không phải gồm toàn các số $1$, nó kết thúc bằng $(x+1)$ theo sau bởi không hoặc nhiều số $1$, với một số $x \ge 1$ nào đó; do đó phân hoạch nhỏ hơn tiếp theo trong thứ tự từ điển thu được bằng cách thay thế hậu tố $(x+1)1\dots 1$ bằng $x\dots x r$ với một số dư thích hợp $r \le x$ nào đó. Quá trình này khá hiệu quả nếu ta theo dõi chỉ số lớn nhất $q$ sao cho $a_q \ne 1$, như đề xuất của J. K. S. McKay [*CACM* **13** (1970), 52], và đệm mảng bằng các số $1$ như đề xuất của A. Zoghbi và I. Stojmenović [*International Journal of Computer Math.* **70** (1998), 319–332]:

<!-- [Vol. 4A | Book Page 392 | PDF Page 409] -->
<a id="page-392"></a>

**Thuật toán P** (*Các phân hoạch của $n$ theo thứ tự từ điển ngược*). Cho một số nguyên $n \ge 1$, thuật toán này sinh tất cả các phân hoạch $a_1 \ge a_2 \ge \cdots \ge a_m \ge 1$ với $a_1 + a_2 + \cdots + a_m = n$ và $1 \le m \le n$. Giá trị của $a_0$ cũng được đặt bằng không.

- **P1.** [Khởi tạo.] Đặt $a_m \leftarrow 1$ với $n \ge m > 1$. Sau đó đặt $m \leftarrow 1$ và $a_0 \leftarrow 0$.
- **P2.** [Lưu phần cuối cùng.] Đặt $a_m \leftarrow n$ và $q \leftarrow m - [n = 1]$.
- **P3.** [Thăm.] Thăm phân hoạch $a_1 a_2 \dots a_m$. Sau đó nhảy tới P5 nếu $a_q \ne 2$.
- **P4.** [Đổi $2$ thành $1+1$.] Đặt $a_q \leftarrow 1$, $q \leftarrow q - 1$, $m \leftarrow m + 1$, và quay lại P3. (Tại thời điểm này ta có $a_k = 1$ với $q < k \le n$.)
- **P5.** [Giảm $a_q$.] Kết thúc thuật toán nếu $q = 0$. Ngược lại đặt $x \leftarrow a_q - 1$, $a_q \leftarrow x$, $n \leftarrow m - q + 1$, và $m \leftarrow q + 1$.
- **P6.** [Sao chép $x$ nếu cần.] Nếu $n \le x$, quay lại bước P2. Ngược lại đặt $a_m \leftarrow x$, $m \leftarrow m + 1$, $n \leftarrow n - x$, và lặp lại bước này. $\blacksquare$

Lưu ý rằng thao tác đi từ một phân hoạch sang phân hoạch tiếp theo đặc biệt dễ dàng nếu có mặt một số $2$; khi đó bước P4 chỉ đơn giản đổi số $2$ ngoài cùng bên phải thành một số $1$ và nối thêm một số $1$ khác vào bên phải. Tình huống thuận lợi này, may mắn thay, lại là trường hợp phổ biến nhất. Ví dụ, gần $79\%$ tất cả các phân hoạch có chứa một số $2$ khi $n = 100$.

Một thuật toán đơn giản khác có thể được dùng khi ta muốn sinh tất cả các phân hoạch của $n$ thành một số phần cố định. Phương pháp sau đây, từng xuất hiện nổi bật trong luận án thế kỷ 18 của C. F. Hindenburg [*Infinitinomii Dignitatum Exponentis Indeterminati* (Göttingen, 1779), 73–91], duyệt các phân hoạch theo thứ tự *đối từ điển* (*colex* order), tức là theo thứ tự từ điển của dãy phản chiếu $a_m \dots a_2 a_1$:

**Thuật toán H** (*Các phân hoạch của $n$ thành $m$ phần*). Cho các số nguyên $n \ge m \ge 2$, thuật toán này sinh tất cả các bộ $m$ số nguyên $a_1 \dots a_m$ sao cho $a_1 \ge \cdots \ge a_m \ge 1$ và $a_1 + \cdots + a_m = n$. Một giá trị cầm canh (sentinel) được lưu trong $a_{m+1}$.

- **H1.** [Khởi tạo.] Đặt $a_1 \leftarrow n - m + 1$ và $a_j \leftarrow 1$ với $1 < j \le m$. Cũng đặt $a_{m+1} \leftarrow -1$.
- **H2.** [Thăm.] Thăm phân hoạch $a_1 \dots a_m$. Sau đó nhảy tới H4 nếu $a_2 \ge a_1 - 1$.
- **H3.** [Tinh chỉnh $a_1$ và $a_2$.] Đặt $a_1 \leftarrow a_1 - 1$, $a_2 \leftarrow a_2 + 1$, và quay lại H2.
- **H4.** [Tìm $j$.] Đặt $j \leftarrow 3$ và $s \leftarrow a_1 + a_2 - 1$. Sau đó, chừng nào $a_j \ge a_1 - 1$, đặt $s \leftarrow s + a_j$ và $j \leftarrow j + 1$. (Bây giờ $s = a_1 + \cdots + a_{j-1} - 1$ và $a_j < a_1 - 1$.)
- **H5.** [Tăng $a_j$.] Kết thúc nếu $j > m$. Ngược lại đặt $x \leftarrow a_j + 1$, $a_j \leftarrow x$, $j \leftarrow j - 1$.
- **H6.** [Tinh chỉnh $a_1 \dots a_j$.] Chừng nào $j > 1$, đặt $a_j \leftarrow x$, $s \leftarrow s - x$, và $j \leftarrow j - 1$. Cuối cùng đặt $a_1 \leftarrow s$ và quay lại H2. $\blacksquare$

Ví dụ, khi $n = 11$ và $m = 4$ các phân hoạch liên tiếp được thăm là

$$8111,\ 7211,\ 6311,\ 5411,\ 6221,\ 5321,\ 4421,\ 4331,\ 5222,\ 4322,\ 3332. \tag{7}$$

Ý tưởng cơ bản là thứ tự đối từ điển (colex) đi từ một phân hoạch $a_1 \dots a_m$ sang phân hoạch tiếp theo bằng cách tìm chỉ số $j$ nhỏ nhất sao cho $a_j$ có thể được tăng lên mà không làm thay đổi $a_{j+1} \dots a_m$. Phân hoạch mới $a'_1 \dots a'_m$ sẽ có $a'_1 \ge \cdots \ge a'_j = a_j + 1$ và $a'_1 + \cdots + a'_j =$

<!-- [Vol. 4A | Book Page 393 | PDF Page 410] -->
<a id="page-393"></a>

$a_1 + \cdots + a_j$, và những điều kiện này có thể đạt được khi và chỉ khi $a_j < a_1 - 1$. Hơn nữa, phân hoạch $a'_1 \dots a'_m$ nhỏ nhất như vậy theo thứ tự đối từ điển có $a'_2 = \cdots = a'_j = a_j + 1$.

Bước H3 xử lý trường hợp đơn giản $j = 2$, vốn là trường hợp phổ biến nhất vượt trội. Và quả thực, giá trị của $j$ hầu như luôn hóa ra khá nhỏ; lát nữa ta sẽ chứng minh rằng tổng thời gian chạy của Thuật toán H nhiều nhất bằng một hằng số nhỏ nhân với số lượng các phân hoạch được thăm, cộng với $O(m)$.

**Các biểu diễn khác của phân hoạch.** Chúng ta đã định nghĩa một phân hoạch như một dãy các số nguyên không âm $a_1 a_2 \dots$ với $a_1 \ge a_2 \ge \cdots$ và $a_1 + a_2 + \cdots = n$, nhưng ta cũng có thể coi nó như một bộ $n$ số nguyên không âm $c_1 c_2 \dots c_n$ sao cho

$$c_1 + 2c_2 + \cdots + nc_n = n. \tag{8}$$

Ở đây $c_j$ là số lần số nguyên $j$ xuất hiện trong dãy $a_1 a_2 \dots$; ví dụ, phân hoạch $331$ tương ứng với các số đếm $c_1 = 1$, $c_2 = 0$, $c_3 = 2$, $c_4 = c_5 = c_6 = c_7 = 0$. Số phần khi đó là $c_1 + c_2 + \cdots + c_n$. Một thủ tục tương tự như Thuật toán P có thể dễ dàng được thiết kế để sinh các phân hoạch ở dạng đếm phần (part-count form); xem bài tập 5.

Chúng ta đã thấy biểu diễn đếm phần một cách ẩn tàng trong những công thức như Công thức 1.2.9–(38), công thức biểu diễn hàm đối xứng

$$h_n = \sum_{N \ge d_n \ge \cdots \ge d_2 \ge d_1 \ge 1} x_{d_1} x_{d_2} \dots x_{d_n} \tag{9}$$

dưới dạng

$$\sum_{\substack{c_1, c_2, \dots, c_n \ge 0 \\ c_1 + 2c_2 + \cdots + nc_n = n}} \frac{S_1^{c_1}}{1^{c_1} c_1!} \frac{S_2^{c_2}}{2^{c_2} c_2!} \dots \frac{S_n^{c_n}}{n^{c_n} c_n!}, \tag{10}$$

trong đó $S_j$ là hàm đối xứng $x_1^j + x_2^j + \cdots + x_N^j$. Tổng trong (9) về cơ bản được lấy trên tất cả các tổ hợp lặp chập $n$ của $N$ phần tử, trong khi tổng trong (10) được lấy trên tất cả các phân hoạch của $n$. Như vậy, chẳng hạn, $h_3 = \frac{1}{6}S_1^3 + \frac{1}{2}S_1 S_2 + \frac{1}{3}S_3$, và khi $N = 2$ ta có

$$x^3 + x^2 y + xy^2 + y^3 = \frac{1}{6}(x + y)^3 + \frac{1}{2}(x + y)(x^2 + y^2) + \frac{1}{3}(x^3 + y^3).$$

Các tổng khác trên các phân hoạch xuất hiện trong các bài tập 1.2.5–21, 1.2.9–10, 1.2.9–11, 1.2.10–12, v.v.; vì lý do này các phân hoạch có tầm quan trọng trung tâm trong việc nghiên cứu các hàm đối xứng, một lớp hàm thấm đẫm trong toán học nói chung. [Chương 7 trong cuốn *Enumerative Combinatorics* **2** (1999) của Richard Stanley là một phần giới thiệu xuất sắc về các khía cạnh nâng cao của lý thuyết hàm đối xứng.]

Các phân hoạch có thể được trực quan hóa theo một cách hấp dẫn bằng cách xét một mảng gồm $n$ dấu chấm, có $a_1$ dấu chấm ở hàng trên cùng và $a_2$ dấu chấm ở hàng tiếp theo, v.v. Một cách sắp xếp các dấu chấm như vậy được gọi là *sơ đồ Ferrers* (Ferrers diagram) của phân hoạch, để vinh danh N. M. Ferrers [xem *Philosophical Mag.* **5** (1853), 199–202]; và mảng con hình vuông lớn nhất gồm các dấu chấm mà nó chứa được gọi là *hình vuông Durfee* (Durfee square), theo tên W. P. Durfee [xem *Johns Hopkins Univ. Circular* **2** (December 1882), 23]. Ví dụ, sơ đồ Ferrers của $8887211$ được hiển thị cùng với hình vuông Durfee $4 \times 4$ của nó trong Hình 48(a).

<!-- [Vol. 4A | Book Page 394 | PDF Page 411] -->
<a id="page-394"></a>

![Fig. 48. The Ferrers diagrams and Durfee squares of two conjugate partitions.](../../assets/vol4a/fig_07_48_ferrers_durfee.png)

**Hình 48.** Các sơ đồ Ferrers và các hình vuông Durfee của hai phân hoạch liên hợp.

Hình vuông Durfee chứa $k^2$ dấu chấm khi $k$ là chỉ số lớn nhất sao cho $a_k \ge k$; ta có thể gọi $k$ là *vết* (trace) của phân hoạch.

Nếu $\alpha$ là một phân hoạch bất kỳ $a_1 a_2 \dots$, *liên hợp* (conjugate) của nó $\alpha^T = b_1 b_2 \dots$ thu được bằng cách chuyển vị sơ đồ Ferrers của nó — tức là bằng cách lấy đối xứng sơ đồ qua đường chéo chính. Ví dụ, Hình 48(b) chỉ ra rằng $(8887211)^T = 75444443$. Khi $\beta = \alpha^T$ hiển nhiên ta có $\alpha = \beta^T$; phân hoạch $\beta$ có $a_1$ phần và $\alpha$ có $b_1$ phần. Quả thực, có một hệ thức đơn giản giữa biểu diễn đếm phần $c_1 \dots c_n$ của $\alpha$ và phân hoạch liên hợp $b_1 b_2 \dots$, đó là

$$b_j - b_{j+1} = c_j \qquad \text{với mọi } j \ge 1. \tag{11}$$

Hệ thức này giúp dễ dàng tính được liên hợp của một phân hoạch cho trước, hoặc viết ngay nó ra bằng cách quan sát (xem bài tập 6).

Khái niệm liên hợp thường giải thích được những tính chất của các phân hoạch mà nếu không sẽ khá bí ẩn. Ví dụ, giờ đây khi đã biết định nghĩa của $\alpha^T$, ta có thể dễ dàng thấy rằng giá trị của $j - 1$ trong bước H5 của Thuật toán H chính là phần nhỏ thứ hai của phân hoạch liên hợp $(a_1 \dots a_m)^T$, nếu $m < n$. Do đó khối lượng công việc trung bình cần được thực hiện trong các bước H4 và H6 về cơ bản tỷ lệ thuận với kích thước trung bình của phần nhỏ thứ hai của một phân hoạch ngẫu nhiên có phần lớn nhất là $m$. Và ta sẽ thấy ở dưới đây rằng phần nhỏ thứ hai hầu như luôn khá nhỏ.

Hơn nữa, *Thuật toán H tạo ra các phân hoạch theo thứ tự từ điển của các liên hợp của chúng*. Ví dụ, các liên hợp tương ứng của (7) là

$$\begin{gathered}
41111111,\ 4211111,\ 422111,\ 42221,\ 431111, \\
43211,\ 4322,\ 4331,\ 44111,\ 4421,\ 443;
\end{gathered} \tag{12}$$

đây là các phân hoạch của $n = 11$ có phần lớn nhất bằng $4$. Một cách để sinh tất cả các phân hoạch của $n$ là bắt đầu với phân hoạch tầm thường '$n$', sau đó chạy Thuật toán H lần lượt cho $m = 2$, $3$, $\dots$, $n$; quá trình này mang lại tất cả các $\alpha$ theo thứ tự từ điển của $\alpha^T$ (xem bài tập 7). Như vậy Thuật toán H có thể được coi là một đối ngẫu của Thuật toán P.

Có ít nhất một cách hữu ích nữa để biểu diễn các phân hoạch, được gọi là *biểu diễn vành* (rim representation) [xem S. Comét, *Numer. Math.* **1** (1959), 90–109]. Giả sử ta thay thế các dấu chấm của một sơ đồ Ferrers bằng các ô vuông, qua đó thu được một hình dạng bảng Young (tableau shape) như ta đã làm trong Mục 5.1.4; ví dụ, phân hoạch $8887211$ của Hình 48(a) trở thành

![Rim representation of 8887211](../../assets/vol4a/fig_07_2_1_4_eq13_rim.png)

$$\tag{13}$$

<!-- [Vol. 4A | Book Page 395 | PDF Page 412] -->
<a id="page-395"></a>

Biên phía bên phải của hình dạng này có thể được coi là một đường đi có độ dài $2n$ từ góc dưới bên trái tới góc trên bên phải của một hình vuông $n \times n$, và ta biết từ Bảng 7.2.1.3–1 rằng một đường đi như vậy tương ứng với một $(n, n)$-tổ hợp.

Ví dụ, (13) tương ứng với xâu 70-bit

$$0\dots 01001011111010001\dots 1 = 0^{28} 1^1 0^2 1^1 0^1 1^5 0^1 1^1 0^3 1^{27}, \tag{14}$$

trong đó ta đặt đủ các số $0$ ở đầu và các số $1$ ở cuối để tạo ra đúng $n$ bit mỗi loại. Các số $0$ biểu diễn các bước đi lên của đường đi, và các số $1$ biểu diễn các bước đi sang phải. Dễ thấy rằng xâu bit được định nghĩa theo cách này có đúng $n$ nghịch thế; ngược lại, mọi hoán vị của đa tập hợp $\{n \cdot 0,\, n \cdot 1\}$ có đúng $n$ nghịch thế đều tương ứng với một phân hoạch của $n$. Khi số lượng các phần phân biệt của một phân hoạch bằng $t$, xâu bit của nó có thể được viết dưới dạng

$$0^{n - q_1 - q_2 - \cdots - q_t} 1^{p_1} 0^{q_1} 1^{p_2} 0^{q_2} \dots 1^{p_t} 0^{q_t} 1^{n - p_1 - p_2 - \cdots - p_t}, \tag{15}$$

trong đó các số mũ $p_j$ và $q_j$ là các số nguyên dương. Khi đó biểu diễn tiêu chuẩn của phân hoạch là

$$a_1 a_2 \dots = (p_1 + \cdots + p_t)^{q_t} (p_1 + \cdots + p_{t-1})^{q_{t-1}} \dots (p_1)^{q_1}, \tag{16}$$

cụ thể là $(1+1+5+1)^3 (1+1+5)^1 (1+1)^1 (1)^2 = 8887211$ trong ví dụ của chúng ta.

**Số lượng các phân hoạch.** Lấy cảm hứng từ một câu hỏi do Philippe Naudé đặt ra cho ông vào năm 1740, Leonhard Euler đã viết hai bài báo nền tảng trong đó ông đếm các phân hoạch thuộc nhiều loại khác nhau bằng cách nghiên cứu các hàm sinh của chúng [*Commentarii Academiæ Scientiarum Petropolitanæ* **13** (1741), 64–93; *Novi Comment. Acad. Sci. Pet.* **3** (1750), 125–169]. Ông nhận xét rằng hệ số của $z^n$ trong tích vô hạn

$$(1 + z + z^2 + \cdots + z^j + \cdots)(1 + z^2 + z^4 + \cdots + z^{2k} + \cdots)(1 + z^3 + z^6 + \cdots + z^{3l} + \cdots)\dots$$

là số nghiệm nguyên không âm của phương trình $j + 2k + 3l + \cdots = n$; và $1 + z^m + z^{2m} + \cdots$ bằng $1/(1 - z^m)$. Do đó nếu ta viết

$$P(z) = \prod_{m=1}^\infty \frac{1}{1 - z^m} = \sum_{n=0}^\infty p(n) z^n, \tag{17}$$

thì số phân hoạch của $n$ là $p(n)$. Hàm $P(z)$ này hóa ra có một số lượng đáng kinh ngạc các tính chất toán học tinh tế.

Ví dụ, Euler đã khám phá ra rằng sự triệt tiêu hàng loạt xảy ra khi mẫu số của $P(z)$ được nhân bung ra:

$$\begin{aligned}
(1 - z)(1 - z^2)(1 - z^3)\dots &= 1 - z - z^2 + z^5 + z^7 - z^{12} - z^{15} + z^{22} + z^{26} - \cdots \\
&= \sum_{-\infty < n < \infty} (-1)^n z^{(3n^2 + n)/2}.
\end{aligned} \tag{18}$$

Một chứng minh tổ hợp cho đồng nhất thức đáng chú ý này, dựa trên các sơ đồ Ferrers, xuất hiện trong bài tập 5.1.1–14; ta cũng có thể chứng minh nó bằng cách đặt $u = z$ và $v = z^2$ trong

<!-- [Vol. 4A | Book Page 396 | PDF Page 413] -->
<a id="page-396"></a>

đồng nhất thức thậm chí còn đáng chú ý hơn mà Jacobi đã công bố vào năm 1829,

$$\prod_{k=1}^\infty (1 - u^k v^{k-1})(1 - u^{k-1} v^k)(1 - u^k v^k) = \sum_{n=-\infty}^\infty (-1)^n u^{\binom{n}{2}} v^{\binom{-n}{2}}, \tag{19}$$

bởi vì vế trái trở thành $\prod_{k=1}^\infty (1 - z^{3k-2})(1 - z^{3k-1})(1 - z^{3k})$; xem bài tập 5.1.1–20. Euler đã chỉ ra rằng, nhờ có (18), các số phân hoạch với $n > 0$ thỏa mãn hệ thức truy hồi khác thường

$$p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \cdots, \tag{20}$$

với $p(k) = 0$ khi $k < 0$; hệ thức truy hồi này cho phép ta tính giá trị của chúng nhanh hơn so với việc thực hiện các tính toán chuỗi lũy thừa trong (17):

$$\begin{array}{rccccccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\
p(n) = & 1 & 1 & 2 & 3 & 5 & 7 & 11 & 15 & 22 & 30 & 42 & 56 & 77 & 101 & 135 & 176
\end{array}$$

Ta biết từ Mục 1.2.8 rằng nghiệm của hệ thức truy hồi Fibonacci $f(n) = f(n - 1) + f(n - 2)$ tăng theo hàm mũ, với $f(n) = \Theta(\phi^n)$ khi $f(0)$ và $f(1)$ dương. Tuy nhiên, các số hạng bổ sung '$-p(n - 5) - p(n - 7)$' trong (20) có tác dụng kìm hãm các số phân hoạch; thực tế, nếu ta dừng hệ thức truy hồi ở đó, dãy thu được sẽ dao động giữa các giá trị dương và âm. Các số hạng tiếp theo '$+p(n - 12) + p(n - 15)$' khôi phục lại sự tăng trưởng hàm mũ.

Tốc độ tăng trưởng thực tế của $p(n)$ hóa ra có cỡ $A^{\sqrt{n}}/n$ với một hằng số $A$ nào đó. Ví dụ, bài tập 33 chứng minh trực tiếp rằng $p(n)$ tăng ít nhất nhanh bằng $e^{2\sqrt{n}}/n$. Và một cách khá dễ dàng để thu được một cận *trên* tương đối tốt là lấy logarit trong (17),

$$\ln P(z) = \sum_{m=1}^\infty \ln \frac{1}{1 - z^m} = \sum_{m=1}^\infty \sum_{n=1}^\infty \frac{z^{mn}}{n}, \tag{21}$$

rồi sau đó xem xét hành vi gần $z = 1$ bằng cách đặt $z = e^{-t}$ với $t > 0$:

$$\ln P(e^{-t}) = \sum_{m, n \ge 1} \frac{e^{-mnt}}{n} = \sum_{n \ge 1} \frac{1}{n} \frac{1}{e^{tn} - 1} < \sum_{n \ge 1} \frac{1}{n^2 t} = \frac{\zeta(2)}{t}. \tag{22}$$

Hệ quả là, vì $p(n) \le p(n + 1) < p(n + 2) < \cdots$ và $e^t > 1$, ta có

$$\frac{p(n)}{1 - e^{-t}} = \sum_{k=n}^\infty p(n) e^{(n-k)t} < \sum_{k=0}^\infty p(k) e^{(n-k)t} = e^{nt} P(e^{-t}) < e^{nt + \zeta(2)/t} \tag{23}$$

với mọi $t > 0$. Đặt $t = \sqrt{\zeta(2)/n}$ cho ta

$$p(n) < C e^{2C\sqrt{n}} / \sqrt{n}, \qquad \text{trong đó } C = \sqrt{\zeta(2)} = \pi / \sqrt{6}. \tag{24}$$

Ta có thể thu được thông tin chính xác hơn về độ lớn của $\ln P(e^{-t})$ bằng cách sử dụng công thức tổng Euler (Mục 1.2.11.2) hoặc biến đổi Mellin (Mục 5.2.2); xem bài tập 25. Nhưng những phương pháp mà chúng ta đã thấy cho đến nay chưa đủ mạnh để suy ra hành vi chính xác của $P(e^{-t})$, vì vậy đã đến lúc chúng ta bổ sung thêm một vũ khí mới vào kho kỹ thuật của mình.

<!-- [Vol. 4A | Book Page 397 | PDF Page 414] -->
<a id="page-397"></a>

Hàm sinh $P(z)$ của Euler cực kỳ phù hợp với *công thức tổng Poisson* [*J. École Royale Polytechnique* **12** (1823), 404–509, §63], theo đó

$$\sum_{n=-\infty}^\infty f(n + \theta) = \lim_{M \to \infty} \sum_{m=-M}^M e^{2\pi m i \theta} \int_{-\infty}^\infty e^{-2\pi m i y} f(y)\,dy, \tag{25}$$

bất cứ khi nào $f$ là một hàm "cư xử tốt" (well-behaved). Công thức này dựa trên sự kiện là vế trái là một hàm tuần hoàn theo $\theta$, và vế phải là khai triển của hàm đó thành chuỗi Fourier. Hàm $f$ là đủ đẹp nếu, chẳng hạn, $\int_{-\infty}^\infty |f(y)|\,dy < \infty$ và thỏa mãn một trong hai điều kiện:

- i) $f(n + \theta)$ là một hàm giải tích của biến phức $\theta$ trong miền $|\Im\theta| \le \epsilon$ với một $\epsilon > 0$ nào đó và $0 \le \Re\theta \le 1$ và với mọi $n$, đồng thời vế trái của (25) hội tụ đều với $|\Im\theta| \le \epsilon$; hoặc
- ii) $f(\theta) = \frac{1}{2} \lim_{\epsilon \to 0} \bigl(f(\theta - \epsilon) + f(\theta + \epsilon)\bigr) = g(\theta) - h(\theta)$ với mọi số thực $\theta$, trong đó $g$ và $h$ là các hàm đơn điệu tăng và $g(\pm\infty)$, $h(\pm\infty)$ hữu hạn.

[Xem Peter Henrici, *Applied and Computational Complex Analysis* **2** (New York: Wiley, 1977), Định lý 10.6e.] Công thức của Poisson không phải là thuốc tiên cho mọi bài toán tính tổng; nhưng khi nó áp dụng được thì kết quả có thể vô cùng ngoạn mục, như chúng ta sẽ thấy.

Hãy nhân công thức Euler (18) với $z^{1/24}$ để "hoàn thành bình phương":

$$\frac{z^{1/24}}{P(z)} = \sum_{n=-\infty}^\infty (-1)^n z^{\frac{3}{2}(n + \frac{1}{6})^2}. \tag{26}$$

Khi đó với mọi $t > 0$ ta có $e^{-t/24}/P(e^{-t}) = \sum_{n=-\infty}^\infty f(n)$, trong đó

$$f(y) = e^{-\frac{3}{2}t(y + \frac{1}{6})^2 + \pi i y}; \tag{27}$$

và hàm $f$ này đủ điều kiện áp dụng công thức tổng Poisson theo cả hai tiêu chuẩn (i) và (ii) nêu trên. Do đó ta thử lấy tích phân $e^{-2\pi m i y} f(y)$, và tích phân đó hóa ra lại dễ tính với mọi $m$ (xem bài tập 27):

$$\int_{-\infty}^\infty e^{-a(y+b)^2 + 2c i y}\,dy = \sqrt{\frac{\pi}{a}} e^{-c^2/a - 2b c i} \qquad \text{khi } a > 0. \tag{28}$$

Thay vào (25), với $\theta = 0$, $a = \frac{3}{2}t$, $b = \frac{1}{6}$, và $c = (\frac{1}{2} - m)\pi$, ta thu được

$$\sum_{n=-\infty}^\infty f(n) = \sum_{m=-\infty}^\infty g(m), \qquad g(m) = \sqrt{\frac{2\pi}{3t}} e^{-2(m - \frac{1}{2})^2 \pi^2 / (3t) + \frac{1-2m}{6}\pi i}. \tag{29}$$

Các số hạng này kết hợp và triệt tiêu nhau một cách tuyệt đẹp, như được chỉ ra trong bài tập 27, mang lại

$$\frac{e^{-t/24}}{P(e^{-t})} = \sqrt{\frac{2\pi}{t}} \sum_{n=-\infty}^\infty (-1)^n e^{-6\pi^2(n + \frac{1}{6})^2/t} = \sqrt{\frac{2\pi}{t}} \frac{e^{-\zeta(2)/t}}{P(e^{-4\pi^2/t})}. \tag{30}$$

Bất ngờ chưa! Chúng ta đã chứng minh được một sự kiện đáng chú ý nữa về $P(z)$:

<!-- [Vol. 4A | Book Page 398 | PDF Page 415] -->
<a id="page-398"></a>

**Định lý D.** *Hàm sinh (17) cho các phân hoạch thỏa mãn hệ thức hàm*

$$\ln P(e^{-t}) = \frac{\zeta(2)}{t} + \frac{1}{2} \ln \frac{t}{2\pi} - \frac{t}{24} + \ln P(e^{-4\pi^2/t}) \tag{31}$$

*khi $\Re t > 0$.* $\blacksquare$

Định lý này đã được khám phá bởi Richard Dedekind [*Crelle* **83** (1877), 265–292, §6], người đã viết $\eta(\tau)$ cho hàm $z^{1/24}/P(z)$ khi $z = e^{2\pi i \tau}$; chứng minh của ông dựa trên một lý thuyết phức tạp hơn nhiều của các hàm elliptic. Lưu ý rằng khi $t$ là một số dương nhỏ, $\ln P(e^{-4\pi^2/t})$ là *cực kỳ* nhỏ; ví dụ, khi $t = 0.1$ ta có $\exp(-4\pi^2/t) \approx 3.5 \times 10^{-172}$. Do đó Định lý D cho chúng ta biết về cơ bản mọi thứ ta cần biết về giá trị của $P(z)$ khi $z$ ở gần $1$.

G. H. Hardy và S. Ramanujan đã sử dụng kiến thức này để suy ra hành vi tiệm cận của $p(n)$ khi $n$ lớn, và công trình của họ đã được mở rộng nhiều năm sau đó bởi Hans Rademacher, người đã khám phá ra một chuỗi không chỉ tiệm cận mà còn hội tụ [*Proc. London Math. Soc.* (2) **17** (1918), 75–115; **43** (1937), 241–254]. Công thức Hardy–Ramanujan–Rademacher cho $p(n)$ chắc chắn là một trong những đồng nhất thức đáng kinh ngạc nhất từng được khám phá; nó phát biểu rằng

$$p(n) = \frac{\pi}{2^{5/4} 3^{3/4} (n - 1/24)^{3/4}} \sum_{k=1}^\infty \frac{A_k(n)}{k} I_{3/2}\!\left(\sqrt{\frac{2}{3}} \frac{\pi}{k} \sqrt{n - 1/24}\right). \tag{32}$$

Ở đây $I_{3/2}$ ký hiệu hàm Bessel cầu cải biên (modified spherical Bessel function)

$$I_{3/2}(z) = \left(\frac{z}{2}\right)^{3/2} \sum_{k=0}^\infty \frac{1}{\Gamma(k + 5/2)} \frac{(z^2/4)^k}{k!} = \sqrt{\frac{2z}{\pi}} \left(\frac{\cosh z}{z} - \frac{\sinh z}{z^2}\right); \tag{33}$$

và hệ số $A_k(n)$ được định nghĩa bởi công thức

$$A_k(n) = \sum_{h=0}^{k-1} [h \perp k] \exp\!\left(2\pi i \left(\frac{\sigma(h, k, 0)}{24} - \frac{nh}{k}\right)\right) \tag{34}$$

trong đó $\sigma(h, k, 0)$ là tổng Dedekind được định nghĩa trong Công thức 3.3.3–(16). Ta có

$$A_1(n) = 1, \qquad A_2(n) = (-1)^n, \qquad A_3(n) = 2 \cos \frac{(24n + 1)\pi}{18}, \tag{35}$$

và nhìn chung $A_k(n)$ nằm giữa $-k$ và $k$.

Một chứng minh cho (32) sẽ đưa chúng ta đi quá xa, nhưng ý tưởng cơ bản là sử dụng "phương pháp điểm yên ngựa" (saddle point method) được thảo luận trong Mục 7.2.1.5. Số hạng ứng với $k = 1$ được suy ra từ hành vi của $P(z)$ khi $z$ ở gần $1$; và số hạng tiếp theo được suy ra từ hành vi khi $z$ ở gần $-1$, nơi một phép biến đổi tương tự như (31) có thể được áp dụng. Nhìn chung, số hạng thứ $k$ của (32) tính đến cách thức $P(z)$ cư xử khi $z$ tiến tới $e^{2\pi i h / k}$ đối với các phân số tối giản $h/k$ có mẫu số $k$; mỗi căn bậc $k$ của đơn vị là một cực điểm của từng nhân tử $1/(1 - z^k)$, $1/(1 - z^{2k})$, $1/(1 - z^{3k})$, $\dots$ trong tích vô hạn cho $P(z)$.

<!-- [Vol. 4A | Book Page 399 | PDF Page 416] -->
<a id="page-399"></a>

Số hạng dẫn đầu của (32) có thể được đơn giản hóa rất nhiều, nếu ta chỉ đơn thuần muốn một xấp xỉ thô:

$$p(n) = \frac{e^{\pi\sqrt{2n/3}}}{4n\sqrt{3}} \bigl(1 + O(n^{-1/2})\bigr). \tag{36}$$

Hoặc, nếu ta chọn giữ lại thêm một vài chi tiết nữa,

$$p(n) = \frac{e^{\pi\sqrt{2n'/3}}}{4n'\sqrt{3}} \left(1 - \frac{1}{\pi}\sqrt{\frac{3}{2n'}}\,\right) \bigl(1 + O(e^{-\pi\sqrt{n/6}})\bigr), \quad n' = n - \frac{1}{24}. \tag{37}$$

Ví dụ, $p(100)$ có giá trị chính xác là $190{,}569{,}292$; công thức (36) cho ta biết rằng $p(100) \approx 1.993 \times 10^8$, trong khi (37) cho ước lượng tốt hơn rất nhiều là $190{,}568{,}944.783$.

Andrew Odlyzko đã nhận xét rằng, khi $n$ lớn, công thức Hardy–Ramanujan–Rademacher thực sự mang lại một cách gần như tối ưu để tính giá trị chính xác của $p(n)$, bởi vì các phép toán số học có thể được thực hiện trong gần $O\bigl(\log p(n)\bigr) = O(n^{1/2})$ bước. Một vài số hạng đầu tiên của (32) mang lại đóng góp chính; sau đó chuỗi ổn định dần về các số hạng có cỡ $k^{-3/2}$ và thường là có cỡ $k^{-2}$. Hơn nữa, khoảng một nửa số hệ số $A_k(n)$ hóa ra bằng không (xem bài tập 28). Ví dụ, khi $n = 10^6$, các số hạng ứng với $k = 1$, $2$, và $3$ lần lượt là $\approx 1.47 \times 10^{1107}$, $1.23 \times 10^{550}$, và $-1.23 \times 10^{364}$. Tổng của 250 số hạng đầu tiên là $\approx 1471684986\dots 73818.01$, trong khi giá trị thực sự là $1471684986\dots 73818$; và 123 trong số 250 số hạng đó bằng không.

**Số lượng các phần.** Sẽ rất thuận tiện nếu đưa vào ký hiệu

$$\left| \begin{matrix} n \\ m \end{matrix} \right| \tag{38}$$

cho số lượng các phân hoạch của $n$ có đúng $m$ phần. Khi đó hệ thức truy hồi

$$\left| \begin{matrix} n \\ m \end{matrix} \right| = \left| \begin{matrix} n - 1 \\ m - 1 \end{matrix} \right| + \left| \begin{matrix} n - m \\ m \end{matrix} \right| \tag{39}$$

đúng với mọi số nguyên $m$ và $n$, bởi vì $\left|\begin{smallmatrix} n - 1 \\ m - 1 \end{smallmatrix}\right|$ đếm các phân hoạch có phần nhỏ nhất bằng $1$ và $\left|\begin{smallmatrix} n - m \\ m \end{smallmatrix}\right|$ đếm các phân hoạch còn lại. (Nếu phần nhỏ nhất bằng $2$ hoặc lớn hơn, ta có thể trừ $1$ khỏi mỗi phần và thu được một phân hoạch của $n - m$ thành $m$ phần.) Bằng lập luận tương tự, ta có thể kết luận rằng $\left|\begin{smallmatrix} m + n \\ m \end{smallmatrix}\right|$ là số phân hoạch của $n$ thành *nhiều nhất* $m$ phần, tức là thành $m$ số hạng không âm. Ta cũng biết, bằng cách chuyển vị các sơ đồ Ferrers, rằng $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ là số phân hoạch của $n$ có phần *lớn nhất* là $m$. Như vậy $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ là một con số rất đáng biết. Các điều kiện biên

$$\left| \begin{matrix} n \\ 0 \end{matrix} \right| = \delta_{n0} \qquad\text{và}\qquad \left| \begin{matrix} n \\ m \end{matrix} \right| = 0 \quad \text{với } m < 0 \text{ hoặc } n < 0 \tag{40}$$

giúp dễ dàng lập bảng $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ cho các giá trị nhỏ của các tham số, và ta thu được một mảng các con số tương tự như các tam giác quen thuộc cho $\binom{n}{m}$, $\left[\begin{smallmatrix} n \\ m \end{smallmatrix}\right]$, $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$, và $\left\langle\begin{smallmatrix} n \\ m \end{smallmatrix}\right\rangle$ mà ta đã thấy trước đây; xem Bảng 2. Hàm sinh là

$$\sum_n \left| \begin{matrix} n \\ m \end{matrix} \right| z^n = \frac{z^m}{(1 - z)(1 - z^2)\dots(1 - z^m)}. \tag{41}$$

<!-- [Vol. 4A | Book Page 400 | PDF Page 417] -->
<a id="page-400"></a>

**Bảng 2**
CÁC SỐ PHÂN HOẠCH (PARTITION NUMBERS)

| $n$ | $\left\vert\begin{matrix} n \\ 0 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 1 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 2 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 3 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 4 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 5 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 6 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 7 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 8 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 9 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 10 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 11 \end{matrix}\right\vert$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0 | 1 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 1 | 2 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 1 | 3 | 3 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 7 | 0 | 1 | 3 | 4 | 3 | 2 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 0 | 1 | 4 | 5 | 5 | 3 | 2 | 1 | 1 | 0 | 0 | 0 |
| 9 | 0 | 1 | 4 | 7 | 6 | 5 | 3 | 2 | 1 | 1 | 0 | 0 |
| 10 | 0 | 1 | 5 | 8 | 9 | 7 | 5 | 3 | 2 | 1 | 1 | 0 |
| 11 | 0 | 1 | 5 | 10 | 11 | 10 | 7 | 5 | 3 | 2 | 1 | 1 |

Hầu hết các phân hoạch của $n$ có $\Theta(\sqrt{n} \log n)$ phần. Sự kiện này, được khám phá bởi P. Erdös và J. Lehner [*Duke Math. J.* **8** (1941), 335–345], có một chứng minh rất giàu tính sư phạm:

**Định lý E.** *Đặt $C = \pi/\sqrt{6}$ và $m = \frac{1}{2C}\sqrt{n}\ln n + x\sqrt{n} + O(1)$. Khi đó*

$$\frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| = F(x) \bigl(1 + O(n^{-1/2+\epsilon})\bigr) \tag{42}$$

*với mọi $\epsilon > 0$ và mọi $x$ cố định khi $n \to \infty$, trong đó*

$$F(x) = e^{-e^{-Cx}/C}. \tag{43}$$

Hàm $F(x)$ trong (43) tiến tới $0$ khá nhanh khi $x \to -\infty$, và nó tăng nhanh tới $1$ khi $x \to +\infty$; do đó nó là một hàm phân phối xác suất. Hình 49(b) chỉ ra rằng hàm mật độ tương ứng $f(x) = F'(x)$ tập trung phần lớn trong miền $-2 \le x \le 4$. (Xem bài tập 35.)

Các giá trị của $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| = \left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right| - \left|\begin{smallmatrix} m-1+n \\ m-1 \end{smallmatrix}\right|$ được hiển thị trong Hình 49(a) để so sánh khi $n = 100$; trong trường hợp này $\frac{1}{2C}\sqrt{n}\ln n \approx 18$.

*Chứng minh.* Ta sẽ sử dụng sự kiện là $\left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right|$ là số lượng các phân hoạch của $n$ có phần lớn nhất $\le m$. Khi đó, theo nguyên lý bù trừ (inclusion and exclusion), Công thức 1.3.3–(29), ta có

$$\left| \begin{matrix} m + n \\ m \end{matrix} \right| = p(n) - \sum_{j > m} p(n - j) + \sum_{j_2 > j_1 > m} p(n - j_1 - j_2) - \sum_{j_3 > j_2 > j_1 > m} p(n - j_1 - j_2 - j_3) + \cdots,$$

bởi vì $p(n - j_1 - \cdots - j_r)$ là số lượng các phân hoạch của $n$ sử dụng mỗi phần trong $\{j_1, \dots, j_r\}$ ít nhất một lần. Hãy viết biểu thức này dưới dạng

$$\frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| = 1 - \Sigma_1 + \Sigma_2 - \Sigma_3 + \cdots, \quad \Sigma_r = \sum_{j_r > \cdots > j_1 > m} \frac{p(n - j_1 - \cdots - j_r)}{p(n)}. \tag{44}$$

<!-- [Vol. 4A | Book Page 401 | PDF Page 418] -->
<a id="page-401"></a>

![Fig. 49. Partitions of n with m parts, when (a) n = 100; (b) n -> infinity. (See Theorem E.)](../../assets/vol4a/fig_07_49_partitions_m_parts.png)

**Hình 49.** Các phân hoạch của $n$ có $m$ phần, khi (a) $n = 100$; (b) $n \to \infty$. (Xem Định lý E.)

Để tính $\Sigma_r$, ta cần có một ước lượng tốt cho tỷ số $p(n - t)/p(n)$. Và chúng ta gặp may, bởi vì Công thức (36) suy ra rằng

$$\begin{aligned}
\frac{p(n - t)}{p(n)} &= \exp\bigl(2C\sqrt{n - t} - \ln(n - t) + O\bigl((n - t)^{-1/2}\bigr) - 2C\sqrt{n} + \ln n\bigr) \\
&= \exp\bigl(-Ct n^{-1/2} + O(n^{-1/2+2\epsilon})\bigr) \qquad \text{nếu } 0 \le t \le n^{1/2+\epsilon}.
\end{aligned} \tag{45}$$

Hơn nữa, nếu $t \ge n^{1/2+\epsilon}$ ta có $p(n - t)/p(n) \le p(n - n^{1/2+\epsilon})/p(n) \approx \exp(-Cn^\epsilon)$, một giá trị nhỏ hơn tiệm cận so với bất kỳ lũy thừa nào của $n$. Do đó ta có thể yên tâm sử dụng xấp xỉ

$$\frac{p(n - t)}{p(n)} \approx \alpha^t, \qquad\qquad \alpha = \exp(-Cn^{-1/2}), \tag{46}$$

cho mọi giá trị của $t \ge 0$. Ví dụ, ta có

$$\begin{aligned}
\Sigma_1 = \sum_{j > m} \frac{p(n - j)}{p(n)} &= \frac{\alpha^{m+1}}{1 - \alpha} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + \sum_{n \ge j > n^{1/2+\epsilon}} \frac{p(n - j)}{p(n)} \\
&= \frac{e^{-Cx}}{C} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + O(n e^{-Cn^\epsilon}),
\end{aligned}$$

bởi vì $\alpha/(1 - \alpha) = n^{1/2}/C + O(1)$ và $\alpha^m = n^{-1/2} e^{-Cx} + O(n^{-1})$. Một lập luận tương tự (xem bài tập 36) chứng minh rằng, nếu $r = O(\log n)$,

$$\Sigma_r = \frac{e^{-Crx}}{C^r r!} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + O(e^{-n^{\epsilon/2}}). \tag{47}$$

Cuối cùng — và đây là một tính chất tuyệt vời của nguyên lý bù trừ nói chung — các tổng riêng của (44) luôn "kẹp" (bracket) giá trị thực sự ở giữa, theo nghĩa là

$$1 - \Sigma_1 + \Sigma_2 - \cdots - \Sigma_{2r-1} \le \frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| \le 1 - \Sigma_1 + \Sigma_2 - \cdots - \Sigma_{2r-1} + \Sigma_{2r} \tag{48}$$

với mọi $r$. (Xem bài tập 37.) Khi $2r$ ở gần $\ln n$ và $n$ lớn, số hạng $\Sigma_{2r}$ là cực kỳ nhỏ; do đó ta thu được (42), ngoại trừ việc có $2\epsilon$ thay cho $\epsilon$. $\blacksquare$

<!-- [Vol. 4A | Book Page 402 | PDF Page 419] -->
<a id="page-402"></a>

![Fig. 50. Temperley's curve (49) for the limiting shape of a random partition.](../../assets/vol4a/fig_07_50_temperley_curve.png)

**Hình 50.** Đường cong Temperley (49) cho hình dạng giới hạn của một phân hoạch ngẫu nhiên.

Định lý E cho ta biết rằng phần lớn nhất của một phân hoạch ngẫu nhiên hầu như luôn bằng $\frac{1}{2C}\sqrt{n}\ln n + O(\sqrt{n}\log\log\log n)$, và khi $n$ tương đối lớn thì các phần khác cũng có xu hướng có thể dự đoán được. Giả sử, chẳng hạn, ta lấy tất cả các phân hoạch của $25$ và chồng các sơ đồ Ferrers của chúng lên nhau, đổi các dấu chấm thành các ô vuông như trong biểu diễn vành. Những ô nào được chiếm chỗ thường xuyên nhất? Hình 50 cho thấy kết quả: Một phân hoạch ngẫu nhiên có xu hướng mang một hình dạng điển hình tiến dần tới một đường cong giới hạn khi $n \to \infty$.

H. N. V. Temperley [*Proc. Cambridge Philos. Soc.* **48** (1952), 683–697] đã đưa ra những lý do gợi mở (heuristic) để tin rằng hầu hết các phần $a_k$ của một phân hoạch ngẫu nhiên lớn $a_1 \dots a_m$ sẽ thỏa mãn quy luật xấp xỉ

$$e^{-Ck/\sqrt{n}} + e^{-Ca_k/\sqrt{n}} \approx 1, \tag{49}$$

và công thức của ông sau đó đã được kiểm chứng ở một dạng mạnh. Ví dụ, một định lý của Boris Pittel [*Advances in Applied Math.* **18** (1997), 432–488] cho phép ta kết luận rằng vết của một phân hoạch ngẫu nhiên hầu như luôn bằng $\frac{\ln 2}{C}\sqrt{n} \approx 0.54\sqrt{n}$, phù hợp với (49), với sai số nhiều nhất là $O(\sqrt{n}\ln n)^{1/2}$; như vậy khoảng $29\%$ tất cả các dấu chấm Ferrers có xu hướng nằm trong hình vuông Durfee.

Mặt khác, nếu ta chỉ nhìn vào các phân hoạch của $n$ có $m$ phần, trong đó $m$ cố định, thì hình dạng giới hạn lại khá khác biệt: Hầu hết tất cả các phân hoạch như vậy đều có

$$a_k \approx \frac{n}{m} \ln \frac{m}{k}, \tag{50}$$

nếu $m$ và $n$ tương đối lớn. Hình 51 minh họa trường hợp $n = 50$, $m = 5$. Thực tế, cùng giới hạn đó vẫn đúng khi $m$ tăng theo $n$, nhưng với tốc độ chậm hơn $\sqrt{n}$ [xem Vershik và Yakubovich, *Moscow Math. J.* **1** (2001), 457–468].

![Fig. 51. The limiting shape (50) when there are m parts.](../../assets/vol4a/fig_07_51_limiting_shape_m_parts.png)

**Hình 51.** Hình dạng giới hạn (50) khi có $m$ phần.

<!-- [Vol. 4A | Book Page 403 | PDF Page 420] -->
<a id="page-403"></a>

Biểu diễn vành của các phân hoạch cho ta thêm thông tin về các phân hoạch *bị chặn kép* (doubly bounded), theo nghĩa là ta không chỉ giới hạn số lượng các phần mà còn giới hạn cả kích thước của mỗi phần. Một phân hoạch có nhiều nhất $m$ phần, mỗi phần có kích thước nhiều nhất là $l$, nằm vừa vặn bên trong một hộp $m \times l$. Tất cả những phân hoạch như vậy tương ứng với các hoán vị của đa tập hợp $\{m \cdot 0,\, l \cdot 1\}$ có đúng $n$ nghịch thế, và chúng ta đã nghiên cứu các nghịch thế của hoán vị đa tập hợp trong bài tập 5.1.2–16. Cụ thể, bài tập đó suy ra một công thức không hiển nhiên cho số cách mà $n$ nghịch thế có thể xảy ra:

**Định lý C.** *Số lượng các phân hoạch của $n$ có không quá $m$ phần và không có phần nào lớn hơn $l$ là*

$$[z^n] \binom{l + m}{m}_z = [z^n] \frac{(1 - z^{l+1})(1 - z^{l+2})\dots(1 - z^{l+m})}{(1 - z)(1 - z^2)\dots(1 - z^m)}. \tag{51}$$

Kết quả này là của A. Cauchy, *Comptes Rendus Acad. Sci.* **17** (Paris, 1843), 523–531. Lưu ý rằng khi $l \to \infty$ tử số đơn giản trở thành $1$. Một chứng minh tổ hợp thú vị cho một kết quả tổng quát hơn xuất hiện trong bài tập 40 dưới đây. $\blacksquare$

**Phân tích các thuật toán.** Bây giờ chúng ta đã biết quá đủ về các khía cạnh định lượng của phân hoạch để suy ra hành vi của Thuật toán P một cách khá chính xác. Giả sử các bước P1, $\dots$, P6 của thuật toán đó được thực hiện tương ứng $T_1(n)$, $\dots$, $T_6(n)$ lần. Hiển nhiên ta có $T_1(n) = 1$ và $T_3(n) = p(n)$; hơn nữa định luật Kirchhoff cho ta biết rằng $T_2(n) = T_5(n)$ và $T_4(n) + T_5(n) = T_3(n)$. Ta đi tới bước P4 một lần ứng với mỗi phân hoạch có chứa một số $2$; và số lượng này rõ ràng là $p(n - 2)$.

Như vậy điều bí ẩn duy nhất có thể có về thời gian chạy của Thuật toán P là số lần ta phải thực hiện bước P6, vốn tự lặp lại chính nó. Tuy nhiên, suy nghĩ một chút sẽ thấy rằng thuật toán chỉ lưu một giá trị $\ge 2$ vào mảng $a_1 a_2 \dots$ ở bước P2 hoặc khi ta sắp sửa kiểm tra $n \le x$ ở P6; và mọi giá trị như vậy rốt cuộc đều bị giảm đi $1$, hoặc ở bước P4 hoặc ở bước P5. Do đó

$$T''_2(n) + T_6(n) = p(n) - 1, \tag{52}$$

trong đó $T''_2(n)$ là số lần bước P2 đặt $a_m$ thành một giá trị $\ge 2$. Đặt $T_2(n) = T'_2(n) + T''_2(n)$, sao cho $T'_2(n)$ là số lần bước P2 đặt $a_m \leftarrow 1$. Khi đó $T'_2(n) + T_4(n)$ là số lượng các phân hoạch kết thúc bằng $1$, do đó

$$T'_2(n) + T_4(n) = p(n - 1). \tag{53}$$

Aha! Chúng ta đã tìm được đủ các phương trình để xác định tất cả các đại lượng cần tìm:

$$\begin{aligned}
\bigl(T_1(n), \dots, T_6(n)\bigr) &= \\
\bigl(1,\;\; p(n) &- p(n - 2),\;\; p(n),\;\; p(n - 2),\;\; p(n) - p(n - 2),\;\; p(n - 1) - 1\bigr).
\end{aligned} \tag{54}$$

Và từ tính chất tiệm cận của $p(n)$ ta cũng biết được khối lượng tính toán trung bình trên mỗi phân hoạch:

$$\left(\frac{T_1(n)}{p(n)}, \dots, \frac{T_6(n)}{p(n)}\right) = \left(0,\, \frac{2C}{\sqrt{n}},\, 1,\, 1 - \frac{2C}{\sqrt{n}},\, \frac{2C}{\sqrt{n}},\, 1 - \frac{C}{\sqrt{n}}\right) + O\!\left(\frac{1}{n}\right), \tag{55}$$

trong đó $C = \pi/\sqrt{6} \approx 1.283$. (Xem bài tập 45.) Tổng số lần truy cập bộ nhớ trên mỗi phân hoạch do đó chỉ bằng $3 + C/\sqrt{n} + O(1/n)$.

<!-- [Vol. 4A | Book Page 404 | PDF Page 421] -->
<a id="page-404"></a>

> *Bất cứ ai muốn bắt tay vào việc sinh tất cả các phân hoạch*
> *không những phải đắm mình vào một công việc lao nhọc khổng lồ,*
> *mà còn phải hết sức chịu khó giữ sự chú tâm hoàn toàn,*
> *để không bị đánh lừa một cách tai hại.*
> — LEONHARD EULER, *De Partitione Numerorum* (1750)

Thuật toán H khó phân tích hơn, nhưng ít nhất ta có thể chứng minh một cận trên tương đối tốt cho thời gian chạy của nó. Đại lượng then chốt là giá trị của $j$, chỉ số nhỏ nhất mà tại đó $a_j < a_1 - 1$. Các giá trị liên tiếp của $j$ khi $m = 4$ và $n = 11$ là $(2, 2, 2, 3, 2, 2, 3, 4, 2, 3, 5)$, và ta đã nhận xét rằng $j = b_{l-1} + 1$ khi $b_1 \dots b_l$ là phân hoạch liên hợp $(a_1 \dots a_m)^T$ và $m < n$. (Xem (7) và (12).) Bước H3 tách riêng trường hợp $j = 2$, bởi vì trường hợp này không những là phổ biến nhất, mà còn đặc biệt dễ xử lý.

Gọi $c_m(n)$ là tổng giá trị tích lũy của $j - 1$, lấy tổng trên tất cả $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ phân hoạch được sinh bởi Thuật toán H. Ví dụ, $c_4(11) = 1 + 1 + 1 + 2 + 1 + 1 + 2 + 3 + 1 + 2 + 4 = 19$. Ta có thể coi $c_m(n)/\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ như một chỉ báo tốt về thời gian chạy trên mỗi phân hoạch, bởi vì thời gian thực hiện các bước tốn kém nhất, H4 và H6, xấp xỉ tỷ lệ thuận với $j - 2$. Tỷ số $c_m(n)/\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ này *không* bị chặn, bởi vì $c_m(m) = m$ trong khi $\left|\begin{smallmatrix} m \\ m \end{smallmatrix}\right| = 1$. Nhưng định lý sau đây chỉ ra rằng Thuật toán H dẫu sao vẫn rất hiệu quả:

**Định lý H.** *Độ đo chi phí $c_m(n)$ cho Thuật toán H nhiều nhất là $3\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| + m$.*

*Chứng minh.* Ta có thể dễ dàng kiểm tra rằng $c_m(n)$ thỏa mãn cùng hệ thức truy hồi như $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$, đó là

$$c_m(n) = c_{m-1}(n - 1) + c_m(n - m), \qquad \text{với } m, n \ge 1, \tag{56}$$

nếu ta định nghĩa một cách giả tạo rằng $c_m(n) = 1$ khi $1 \le n < m$; xem (39). Nhưng các điều kiện biên bây giờ lại khác:

$$c_m(0) = [m > 0]; \qquad\qquad c_0(n) = 0. \tag{57}$$

Bảng 3 cho thấy $c_m(n)$ cư xử như thế nào khi $m$ và $n$ nhỏ.

Để chứng minh định lý, ta thực ra sẽ chứng minh một kết quả mạnh hơn,

$$c_m(n) \le 3\left| \begin{matrix} n \\ m \end{matrix} \right| + 2m - n - 1 \qquad \text{với } n \ge m \ge 2. \tag{58}$$

Bài tập 50 chỉ ra rằng bất đẳng thức này đúng khi $m \le n \le 2m$, do đó chứng minh sẽ hoàn tất nếu ta có thể chứng minh nó khi $n > 2m$. Trong trường hợp sau ta có

$$\begin{aligned}
c_m(n) &= c_1(n - m) + c_2(n - m) + c_3(n - m) + \cdots + c_m(n - m) \\
&\le 1 + \left(3\left|\begin{matrix} n - m \\ 2 \end{matrix}\right| + 3 - n + m\right) + \left(3\left|\begin{matrix} n - m \\ 3 \end{matrix}\right| + 5 - n + m\right) + \cdots \\
&\qquad\qquad\qquad\qquad\qquad\qquad\qquad + \left(3\left|\begin{matrix} n - m \\ m \end{matrix}\right| + 2m - 1 - n + m\right) \\
&= 3\left|\begin{matrix} n - m \\ 1 \end{matrix}\right| + 3\left|\begin{matrix} n - m \\ 2 \end{matrix}\right| + \cdots + 3\left|\begin{matrix} n - m \\ m \end{matrix}\right| - 3 + m^2 - (m - 1)(n - m) \\
&= 3\left|\begin{matrix} n \\ m \end{matrix}\right| + 2m^2 - m - (m - 1)n - 3
\end{aligned}$$

bằng quy nạp; và $2m^2 - m - (m - 1)n - 3 \le 2m - n - 1$ bởi vì $n \ge 2m + 1$. $\blacksquare$


<!-- [Vol. 4A | Book Page 405 | PDF Page 422] -->
<a id="page-405"></a>

**Bảng 3**
CHI PHÍ TRONG THUẬT TOÁN H (COSTS IN ALGORITHM H)

| $n$ | $c_0(n)$ | $c_1(n)$ | $c_2(n)$ | $c_3(n)$ | $c_4(n)$ | $c_5(n)$ | $c_6(n)$ | $c_7(n)$ | $c_8(n)$ | $c_9(n)$ | $c_{10}(n)$ | $c_{11}(n)$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 0 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 1 | 2 | 3 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 4 | 0 | 1 | 3 | 3 | 4 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 5 | 0 | 1 | 3 | 4 | 4 | 5 | 1 | 1 | 1 | 1 | 1 | 1 |
| 6 | 0 | 1 | 4 | 6 | 5 | 5 | 6 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0 | 1 | 4 | 7 | 7 | 6 | 6 | 7 | 1 | 1 | 1 | 1 |
| 8 | 0 | 1 | 5 | 8 | 11 | 8 | 7 | 7 | 8 | 1 | 1 | 1 |
| 9 | 0 | 1 | 5 | 11 | 12 | 12 | 9 | 8 | 8 | 9 | 1 | 1 |
| 10 | 0 | 1 | 6 | 12 | 16 | 17 | 13 | 10 | 9 | 9 | 10 | 1 |
| 11 | 0 | 1 | 6 | 14 | 19 | 21 | 18 | 14 | 11 | 10 | 10 | 11 |

**\*Một mã Gray cho các phân hoạch.** Khi các phân hoạch được sinh ở dạng đếm phần $c_1 \dots c_n$ như trong bài tập 5, có nhiều nhất bốn trong số các giá trị $c_j$ thay đổi ở mỗi bước. Nhưng ta có thể thích cực tiểu hóa những thay đổi trên từng phần riêng lẻ hơn, bằng cách sinh các phân hoạch sao cho phần tử kế tiếp của $a_1 a_2 \dots$ luôn thu được bằng cách đơn giản đặt $a_j \leftarrow a_j + 1$ và $a_k \leftarrow a_k - 1$ với $j$ và $k$ nào đó, giống như trong các thuật toán "cửa xoay" (revolving door) của Mục 7.2.1.3. Hóa ra điều này luôn thực hiện được; thực tế, có một cách duy nhất để làm việc đó khi $n = 6$:

$$111111,\ 21111,\ 3111,\ 2211,\ 222,\ 321,\ 33,\ 42,\ 411,\ 51,\ 6. \tag{59}$$

Và nhìn chung, $\left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right|$ phân hoạch của $n$ thành nhiều nhất $m$ phần luôn có thể được sinh bởi một đường đi Gray thích hợp.

Lưu ý rằng $\alpha \to \beta$ là một phép chuyển hợp lệ từ một phân hoạch sang một phân hoạch khác khi và chỉ khi ta thu được sơ đồ Ferrers cho $\beta$ bằng cách di chuyển đúng một dấu chấm trong sơ đồ Ferrers cho $\alpha$. Do đó $\alpha^T \to \beta^T$ cũng là một phép chuyển hợp lệ. Suy ra rằng mọi mã Gray cho các phân hoạch thành nhiều nhất $m$ phần đều tương ứng với một mã Gray cho các phân hoạch thành các phần không vượt quá $m$. Chúng ta sẽ làm việc với ràng buộc sau.

Tổng số các mã Gray cho các phân hoạch là cực kỳ lớn: Có $52$ mã khi $n = 7$, và $652$ mã khi $n = 8$; có $298{,}896$ mã khi $n = 9$, và $2{,}291{,}100{,}484$ mã khi $n = 10$. Nhưng chưa có phép dựng thực sự đơn giản nào được biết. Lý do có lẽ là một vài phân hoạch chỉ có đúng hai láng giềng, đó là các phân hoạch $d^{n/d}$ khi $1 < d < n$ và $d$ là một ước số của $n$. Những phân hoạch như vậy bắt buộc phải được đứng liền trước và liền sau bởi $\{(d+1)d^{n/d-2}(d-1),\, d^{n/d-1}(d-1)1\}$, và yêu cầu này dường như loại trừ bất kỳ cách tiếp cận đệ quy đơn giản nào.

Carla D. Savage [*J. Algorithms* **10** (1989), 577–595] đã tìm ra một cách vượt qua những khó khăn này chỉ với một mức độ phức tạp vừa phải. Đặt

$$\mu(m, n) = \overbrace{m\;\; m\;\; \dots\;\; m}^{\lfloor n/m \rfloor}\;\; (n \bmod m) \tag{60}$$

<!-- [Vol. 4A | Book Page 406 | PDF Page 423] -->
<a id="page-406"></a>

là phân hoạch lớn nhất theo thứ tự từ điển của $n$ với các phần $\le m$; mục tiêu của chúng ta sẽ là xây dựng các đường đi Gray được định nghĩa đệ quy $L(m, n)$ và $M(m, n)$ từ phân hoạch $1^n$ tới $\mu(m, n)$, trong đó $L(m, n)$ chạy qua tất cả các phân hoạch có các phần bị chặn bởi $m$ trong khi $M(m, n)$ chạy qua những phân hoạch đó và thêm một vài phân hoạch nữa: $M(m, n)$ cũng bao gồm các phân hoạch có phần lớn nhất là $m + 1$, miễn là các phần khác đều nhỏ hơn ngặt so với $m$. Ví dụ, $L(3, 8)$ là $11111111$, $2111111$, $311111$, $221111$, $22211$, $2222$, $3221$, $32111$, $3311$, $332$, trong khi $M(3, 8)$ là

$$\begin{gathered}
11111111,\ 2111111,\ 221111,\ 22211,\ 2222,\ 3221, \\
3311,\ 32111,\ 311111,\ 41111,\ 4211,\ 422,\ 332;
\end{gathered} \tag{61}$$

các phân hoạch bổ sung bắt đầu bằng $4$ sẽ cho chúng ta "không gian xoay xở" ở những phần khác của đệ quy. Ta sẽ định nghĩa $L(m, n)$ cho mọi $n \ge 0$, nhưng chỉ định nghĩa $M(m, n)$ cho $n > 2m$.

Phép dựng sau đây, được minh họa với $m = 5$ để làm đơn giản hóa ký hiệu, *gần như* hoạt động tốt:

$$L(5) = \left\{\begin{array}{l} L(3) \\ 4L(\infty)^R \\ 5L(\infty) \end{array}\right\} \text{ nếu } n \le 7; \quad \left\{\begin{array}{l} L(3) \\ 4L(2)^R \\ 5L(2) \\ 4\,3\,1 \\ 4\,4 \\ 5\,3 \end{array}\right\} \text{ nếu } n = 8; \quad \left\{\begin{array}{l} M(4) \\ 5\,4L(4)^R \\ 5\,5L(5) \end{array}\right\} \text{ nếu } n \ge 9; \tag{62}$$

$$M(5) = \left\{\begin{array}{l} L(4) \\ 5L(4)^R \\ 6L(3) \\ 6\,4L(\infty)^R \\ 5\,5L(\infty) \end{array}\right\} \text{ nếu } 11 \le n \le 13; \qquad \left\{\begin{array}{l} L(4) \\ 5M(4)^R \\ 6L(4) \\ 5\,5\,4L(4)^R \\ 5\,5\,5L(5) \end{array}\right\} \text{ nếu } n \ge 14. \tag{63}$$

Ở đây tham số $n$ trong $L(m, n)$ và $M(m, n)$ đã được lược bỏ bởi vì nó có thể được suy ra từ ngữ cảnh; mỗi $L$ hoặc $M$ được giả định là sẽ sinh các phân hoạch của bất kỳ lượng nào còn lại sau khi các phần trước đó đã được trừ đi. Như vậy, chẳng hạn, (63) quy định rằng

$$M(5, 14) = L(4, 14),\; 5M(4, 9)^R,\; 6L(4, 8),\; 5\,5\,4L(4, 0)^R,\; 5\,5\,5L(5, -1);$$

dãy $L(5, -1)$ thực ra là rỗng, và $L(4, 0)$ là xâu rỗng, do đó phân hoạch cuối cùng của $M(5, 14)$ là $5\,5\,4 = \mu(5, 14)$ đúng như mong đợi. Ký hiệu $L(\infty)$ viết tắt cho $L(\infty, n) = L(n, n)$, đường đi Gray của tất cả các phân hoạch của $n$, bắt đầu với $1^n$ và kết thúc với $n^1$.

Nhìn chung, $L(m)$ và $M(m)$ được định nghĩa với mọi $m \ge 3$ bởi các quy tắc về cơ bản là giống hệt, nếu ta thay thế các chữ số $2$, $3$, $4$, $5$, và $6$ trong (62) và (63) lần lượt bằng $m - 3$, $m - 2$, $m - 1$, $m$, và $m + 1$. Các miền $n \le 7$, $n = 8$, $n \ge 9$ trở thành $n \le 2m - 3$, $n = 2m - 2$, $n \ge 2m - 1$; các miền $11 \le n \le 13$ và $n \ge 14$ trở thành $2m + 1 \le n \le 3m - 2$ và $n \ge 3m - 1$. Các dãy $L(0)$, $L(1)$, $L(2)$ có các định nghĩa hiển nhiên bởi vì các đường đi là duy nhất khi $m \le 2$. Dãy $M(2)$ là $1^n$, $21^{n-2}$, $31^{n-3}$, $221^{n-4}$, $2221^{n-6}$, $\dots$, $\mu(2, n)$ với $n \ge 5$.

<!-- [Vol. 4A | Book Page 407 | PDF Page 424] -->
<a id="page-407"></a>

**Định lý S.** *Các đường đi Gray $L'(m, n)$ với $m, n \ge 0$ và $M'(m, n)$ với $n \ge 2m + 1 \ge 5$ tồn tại cho tất cả các phân hoạch với các tính chất được mô tả ở trên, ngoại trừ trong trường hợp $L'(4, 6)$. Hơn nữa, $L'$ và $M'$ tuân theo các đệ quy tương hỗ (62) và (63) ngoại trừ trong một vài trường hợp.*

*Chứng minh.* Chúng ta đã lưu ý ở trên rằng (62) và (63) *gần như* hoạt động tốt; độc giả có thể kiểm tra rằng trục trặc duy nhất xảy ra trong trường hợp $L(4, 6)$, khi (62) cho

$$\begin{aligned}
L(4, 6) &= L(2, 6),\; 3L(1, 3)^R,\; 4L(1, 2),\; 321,\; 33,\; 42 \\
&= 111111,\; 21111,\; 2211,\; 222,\; 3111,\; 411,\; 321,\; 33,\; 42.
\end{aligned} \tag{64}$$

Nếu $m > 4$, mọi thứ đều ổn bởi vì phép chuyển từ cuối của $L(m-2, 2m-2)$ sang đầu của $(m-1)L(m-3, m-1)^R$ là từ $(m-2)(m-2)2$ sang $(m-1)(m-3)2$. Không có đường đi $L(4, 6)$ thỏa đáng nào, bởi vì mọi mã Gray đi qua chín phân hoạch đó đều bắt buộc phải kết thúc bằng $411$, $33$, $3111$, $222$, hoặc $2211$.

Để vô hiệu hóa sự bất thường này, ta cần vá lại các định nghĩa của $L(m, n)$ và $M(m, n)$ tại tám vị trí nơi "chương trình con bị lỗi" $L(4, 6)$ được gọi. Một cách đơn giản là đưa ra các định nghĩa sau:

$$\begin{aligned}
L'(4, 6) &= 111111,\ 21111,\ 3111,\ 411,\ 321,\ 33,\ 42; \\
L'(3, 5) &= 11111,\ 2111,\ 221,\ 311,\ 32.
\end{aligned} \tag{65}$$

Như vậy, ta bỏ qua $222$ và $2211$ khỏi $L(4, 6)$; ta cũng lập trình lại $L(3, 5)$ sao cho $2111$ kề với $221$. Khi đó bài tập 60 chỉ ra rằng luôn dễ dàng "ghép nối vào" hai phân hoạch bị thiếu khỏi $L(4, 6)$. $\blacksquare$

### BÀI TẬP (EXERCISES)

- **► 1.** [*M21*] Hãy đưa ra các công thức cho tổng số khả năng trong mỗi bài toán của Mười Hai Con Đường. Ví dụ, số lượng các bộ $n$ của $m$ phần tử là $m^n$. (Hãy sử dụng ký hiệu (38) khi thích hợp, và cẩn thận để làm cho các công thức của bạn đúng ngay cả khi $m = 0$ hoặc $n = 0$.)
- **► 2.** [*20*] Hãy chỉ ra rằng một thay đổi nhỏ ở bước H1 sẽ mang lại một thuật toán sinh tất cả các phân hoạch của $n$ thành *nhiều nhất* $m$ phần.
- **3.** [*M17*] Một phân hoạch $a_1 + \cdots + a_m$ của $n$ thành $m$ phần $a_1 \ge \cdots \ge a_m$ là *cân bằng tối ưu* (optimally balanced) nếu $|a_i - a_j| \le 1$ với $1 \le i, j \le m$. Chứng minh rằng có đúng một phân hoạch như vậy, bất cứ khi nào $n \ge m \ge 1$, và hãy đưa ra một công thức đơn giản biểu diễn phần thứ $j$ là $a_j$ như một hàm của $j$, $m$, và $n$.
- **4.** [*M22*] (Gideon Ehrlich, 1974.) Phân hoạch nhỏ nhất theo thứ tự từ điển của $n$ trong đó tất cả các phần đều $\ge r$ là gì? Ví dụ, khi $n = 19$ và $r = 5$ đáp số là $766$.
- **► 5.** [*23*] Hãy thiết kế một thuật toán sinh tất cả các phân hoạch của $n$ ở dạng đếm phần $c_1 \dots c_n$ của (8). Hãy sinh chúng theo thứ tự đối từ điển (colex order), tức là theo thứ tự từ điển của $c_n \dots c_1$, vốn tương đương với thứ tự từ điển của các phân hoạch tương ứng $a_1 a_2 \dots$. Để đạt hiệu quả, hãy duy trì thêm một bảng các liên kết $l_0 l_1 \dots l_n$ sao cho, nếu các giá trị phân biệt của $k$ mà tại đó $c_k > 0$ là $k_1 < \cdots < k_t$, ta có

$$l_0 = k_1, \quad l_{k_1} = k_2, \quad \dots, \quad l_{k_{t-1}} = k_t, \quad l_{k_t} = 0.$$

(Như vậy phân hoạch $331$ sẽ được biểu diễn bởi $c_1 \dots c_7 = 1020000$, $l_0 = 1$, $l_1 = 3$, và $l_3 = 0$; các liên kết khác $l_2$, $l_4$, $l_5$, $l_6$, $l_7$ có thể được đặt thành bất kỳ giá trị thuận tiện nào.)

<!-- [Vol. 4A | Book Page 408 | PDF Page 425] -->
<a id="page-408"></a>

- **6.** [*20*] Hãy thiết kế một thuật toán để tính $b_1 b_2 \dots = (a_1 a_2 \dots)^T$, khi biết $a_1 a_2 \dots$.
- **7.** [*M20*] Giả sử $a_1 \dots a_n$ và $a'_1 \dots a'_n$ là các phân hoạch của $n$ với $a_1 \ge \cdots \ge a_n \ge 0$ và $a'_1 \ge \cdots \ge a'_n \ge 0$, và gọi các liên hợp tương ứng của chúng là $b_1 \dots b_n = (a_1 \dots a_n)^T$, $b'_1 \dots b'_n = (a'_1 \dots a'_n)^T$. Chứng minh rằng $b_1 \dots b_n < b'_1 \dots b'_n$ khi và chỉ khi $a_n \dots a_1 < a'_n \dots a'_1$.
- **8.** [*15*] Khi $(p_1 \dots p_t, q_1 \dots q_t)$ mang lại biểu diễn vành của một phân hoạch $a_1 a_2 \dots$ như trong (15) và (16), thì biểu diễn vành của phân hoạch liên hợp $(a_1 a_2 \dots)^T$ là gì?
- **9.** [*22*] Nếu $a_1 a_2 \dots a_m$ và $b_1 b_2 \dots b_m = (a_1 a_2 \dots a_m)^T$ là các phân hoạch liên hợp, hãy chứng minh rằng các đa tập hợp $\{a_1 + 1, a_2 + 2, \dots, a_m + m\}$ và $\{b_1 + 1, b_2 + 2, \dots, b_m + m\}$ bằng nhau.
- **10.** [*21*] Hai loại cây nhị phân đơn giản đôi khi rất hữu ích để lập luận về các phân hoạch: (a) một cây bao gồm tất cả các phân hoạch của mọi số nguyên, và (b) một cây bao gồm tất cả các phân hoạch của một số nguyên cho trước $n$, được minh họa ở đây với $n = 8$:

![Exercise 10 binary trees for partitions](../../assets/vol4a/ex_07_2_1_4_10_trees.png)

Hãy suy ra các quy tắc tổng quát nằm dưới những phép dựng này. Thứ tự duyệt cây nào tương ứng với thứ tự từ điển của các phân hoạch?

- **11.** [*M22*] Có bao nhiêu cách để trả một đồng euro, sử dụng các đồng xu có mệnh giá $1$, $2$, $5$, $10$, $20$, $50$, và/hoặc $100$ xu (cent)? Điều gì xảy ra nếu bạn được phép sử dụng nhiều nhất hai đồng xu mỗi loại?
- **► 12.** [*M21*] (L. Euler, 1750.) Hãy sử dụng các hàm sinh để chứng minh rằng số cách phân hoạch $n$ thành các phần *phân biệt* bằng số cách phân hoạch $n$ thành các phần *lẻ*. Ví dụ, $5 = 4 + 1 = 3 + 2$; $5 = 3 + 1 + 1 = 1 + 1 + 1 + 1 + 1$.
  [*Ghi chú:* Hai bài tập tiếp theo sử dụng các kỹ thuật tổ hợp để chứng minh những mở rộng của định lý nổi tiếng này.]
- **► 13.** [*M23*] (F. Franklin, 1882.) Hãy tìm một tương ứng một-một $\alpha \leftrightarrow \beta$ giữa các phân hoạch của $n$ sao cho $\alpha$ có đúng $k$ phần được lặp lại nhiều hơn một lần khi và chỉ khi $\beta$ có đúng $k$ phần chẵn. (Ví dụ, phân hoạch $64421111$ có hai phần lặp lại $\{4, 1\}$ và ba phần chẵn $\{6, 4, 2\}$. Trường hợp $k = 0$ tương ứng với kết quả của Euler.)
- **► 14.** [*M28*] (J. J. Sylvester, 1882.) Hãy tìm một tương ứng một-một giữa các phân hoạch của $n$ thành các phần phân biệt $a_1 > a_2 > \cdots > a_m$ có đúng $k$ "khoảng trống" (gaps) nơi mà $a_j > a_{j+1} + 1$, và các phân hoạch của $n$ thành các phần lẻ có đúng $k + 1$ giá trị khác nhau. (Ví dụ, khi $k = 0$ phép dựng này chứng minh rằng số cách viết $n$ thành một tổng các số nguyên liên tiếp bằng số các ước số lẻ của $n$.)
- **15.** [*M20*] (J. J. Sylvester.) Hãy tìm một hàm sinh cho số lượng các phân hoạch *tự liên hợp* (self-conjugate; tức là các phân hoạch sao cho $\alpha = \alpha^T$).
- **16.** [*M21*] Hãy tìm một công thức cho $\sum_{m, n} p(k, m, n) w^m z^n$, trong đó $p(k, m, n)$ là số lượng các phân hoạch của $n$ có $m$ phần và có vết bằng $k$. Lấy tổng của nó theo $k$ để thu được một đồng nhất thức không tầm thường.

<!-- [Vol. 4A | Book Page 409 | PDF Page 426] -->
<a id="page-409"></a>

- **17.** [*M26*] Một *phân hoạch ghép* (joint partition) của $n$ là một cặp dãy $(a_1, \dots, a_r;\; b_1, \dots, b_s)$ gồm các số nguyên dương mà đối với chúng ta có

$$a_1 \ge \cdots \ge a_r, \quad b_1 > \cdots > b_s, \quad\text{và}\quad a_1 + \cdots + a_r + b_1 + \cdots + b_s = n.$$

Như vậy nó là một phân hoạch thông thường nếu $s = 0$, và là một phân hoạch thành các phần phân biệt nếu $r = 0$.
  - a) Hãy tìm một công thức đơn giản cho hàm sinh $\sum u^{r+s} v^s z^n$, lấy tổng trên tất cả các phân hoạch ghép của $n$ với $r$ phần thông thường $a_i$ và $s$ phần phân biệt $b_j$.
  - b) Tương tự, hãy tìm một công thức đơn giản cho $\sum v^s z^n$ khi tổng được lấy trên tất cả các phân hoạch ghép có tổng số phần bằng đúng $r + s = t$, khi biết giá trị của $t$. Ví dụ, đáp số khi $t = 2$ là $(1 + v)(1 + vz)z^2 / \bigl((1 - z)(1 - z^2)\bigr)$.
  - c) Bạn suy ra được đồng nhất thức nào?
- **► 18.** [*M23*] (Doron Zeilberger.) Hãy chỉ ra rằng có một tương ứng một-một giữa các cặp dãy số nguyên $(a_1, a_2, \dots, a_r;\; b_1, b_2, \dots, b_s)$ sao cho

$$a_1 \ge a_2 \ge \cdots \ge a_r, \qquad b_1 > b_2 > \cdots > b_s,$$

và các cặp dãy số nguyên $(c_1, c_2, \dots, c_{r+s};\; d_1, d_2, \dots, d_{r+s})$ sao cho

$$c_1 \ge c_2 \ge \cdots \ge c_{r+s}, \qquad d_j \in \{0, 1\} \quad \text{với } 1 \le j \le r + s,$$

liên hệ với nhau bởi các phương trình đa tập hợp

$$\{a_1, a_2, \dots, a_r\} = \{c_j \mid d_j = 0\} \quad\text{và}\quad \{b_1, b_2, \dots, b_s\} = \{c_j + r + s - j \mid d_j = 1\}.$$

Hệ quả là ta thu được đồng nhất thức thú vị

$$\sum_{\substack{a_1 \ge \cdots \ge a_r > 0,\, r \ge 0 \\ b_1 > \cdots > b_s > 0,\, s \ge 0}} u^{r+s} v^s z^{a_1 + \cdots + a_r + b_1 + \cdots + b_s} = \sum_{\substack{c_1 \ge \cdots \ge c_t > 0,\, t \ge 0 \\ d_1, \dots, d_t \in \{0, 1\}}} u^t v^{d_1 + \cdots + d_t} z^{c_1 + \cdots + c_t + (t-1)d_1 + \cdots + d_{t-1}}.$$

- **19.** [*M22*] (E. Heine, 1847.) Chứng minh đồng nhất thức bốn tham số

$$\prod_{m=1}^\infty \frac{(1 - wxz^m)(1 - wyz^m)}{(1 - wz^m)(1 - wxyz^m)} = \sum_{k=0}^\infty \frac{w^k (x - 1)(x - z)\dots(x - z^{k-1})(y - 1)(y - z)\dots(y - z^{k-1})z^k}{(1 - z)(1 - z^2)\dots(1 - z^k)(1 - wz)(1 - wz^2)\dots(1 - wz^k)}.$$

*Gợi ý:* Thực hiện phép lấy tổng theo $k$ hoặc $l$ trong công thức

$$\sum_{k, l \ge 0} u^k v^l z^{kl} \frac{(z - az)(z - az^2)\dots(z - az^k)}{(1 - z)(1 - z^2)\dots(1 - z^k)} \frac{(z - bz)(z - bz^2)\dots(z - bz^l)}{(1 - z)(1 - z^2)\dots(1 - z^l)}$$

và xét những sự đơn giản hóa xảy ra khi $b = auz$.

- **► 20.** [*M21*] Phải mất xấp xỉ bao lâu để tính một bảng các số phân hoạch $p(n)$ với $1 \le n \le N$, sử dụng hệ thức truy hồi của Euler (20)?
- **21.** [*M21*] (L. Euler.) Gọi $q(n)$ là số lượng các phân hoạch của $n$ thành các phần phân biệt. Đâu là một cách tốt để tính $q(n)$ nếu bạn đã biết sẵn các giá trị của $p(1)$, $\dots$, $p(n)$?
- **22.** [*HM21*] (L. Euler.) Gọi $\sigma(n)$ là tổng tất cả các ước số dương của số nguyên dương $n$. Như vậy, $\sigma(n) = n + 1$ khi $n$ là số nguyên tố, và $\sigma(n)$ có thể lớn hơn $n$ đáng kể khi $n$ là hợp số cao. Chứng minh rằng, bất chấp hành vi khá hỗn loạn này, $\sigma(n)$ thỏa mãn hầu như cùng một hệ thức truy hồi (20) như các số phân hoạch:

$$\sigma(n) = \sigma(n - 1) + \sigma(n - 2) - \sigma(n - 5) - \sigma(n - 7) + \sigma(n - 12) + \sigma(n - 15) - \cdots$$

với $n \ge 1$, ngoại trừ việc khi một số hạng ở vế phải là '$\sigma(0)$' thì giá trị '$n$' được sử dụng để thay thế. Ví dụ, $\sigma(11) = 1 + 11 = \sigma(10) + \sigma(9) - \sigma(6) - \sigma(4) = 18 + 13 - 12 - 7$; $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = \sigma(11) + \sigma(10) - \sigma(7) - \sigma(5) + 12 = 12 + 18 - 8 - 6 + 12$.

<!-- [Vol. 4A | Book Page 410 | PDF Page 427] -->
<a id="page-410"></a>

- **23.** [*HM25*] Sử dụng đồng nhất thức tích bộ ba của Jacobi (19) để chứng minh một công thức khác mà ông đã khám phá ra:

$$\prod_{k=1}^\infty (1 - z^k)^3 = 1 - 3z + 5z^3 - 7z^6 + 9z^{10} - \cdots = \sum_{n=0}^\infty (-1)^n (2n + 1) z^{\binom{n+1}{2}}.$$

- **24.** [*M26*] (S. Ramanujan, 1919.) Đặt $A(z) = \prod_{k=1}^\infty (1 - z^k)^4$.
  - a) Chứng minh rằng $[z^n]\,A(z)$ là một bội số của $5$ khi $n \bmod 5 = 4$.
  - b) Chứng minh rằng $[z^n]\,A(z)B(z)^5$ có cùng tính chất đó, nếu $B$ là bất kỳ chuỗi lũy thừa nào có các hệ số nguyên.
  - c) Do đó $p(n)$ là một bội số của $5$ khi $n \bmod 5 = 4$.
- **25.** [*HM27*] Hãy cải tiến (22) bằng cách sử dụng (a) công thức tổng Euler và (b) biến đổi Mellin để ước lượng $\ln P(e^{-t})$. *Gợi ý:* Hàm dilogarithm $\operatorname{Li}_2(x) = x/1^2 + x^2/2^2 + x^3/3^2 + \cdots$ thỏa mãn $\operatorname{Li}_2(x) + \operatorname{Li}_2(1 - x) = \zeta(2) - (\ln x)\ln(1 - x)$.
- **26.** [*HM22*] Trong các bài tập 5.2.2–44 và 5.2.2–51 chúng ta đã nghiên cứu hai cách để chứng minh rằng

$$\sum_{k=1}^\infty e^{-k^2/n} = \frac{1}{2}(\sqrt{\pi n} - 1) + O(n^{-M}) \qquad \text{với mọi } M > 0.$$

Hãy chỉ ra rằng công thức tổng Poisson mang lại một kết quả mạnh hơn nhiều.

- **27.** [*HM21*] Chứng minh (28) và hoàn tất các tính toán dẫn tới Định lý D.
- **28.** [*HM42*] (D. H. Lehmer.) Hãy chỉ ra rằng các hệ số Hardy–Ramanujan–Rademacher $A_k(n)$ được định nghĩa trong (34) có những tính chất đáng chú ý sau đây:
  - a) Nếu $k$ lẻ, thì $A_{2k}\bigl(km + 4n + (k^2 - 1)/8\bigr) = A_2(m) A_k(n)$.
  - b) Nếu $p$ là số nguyên tố, $p^e > 2$, và $k \perp 2p$, thì

$$A_{p^e k}\bigl(k^2 m + p^{2e} n - (k^2 + p^{2e} - 1)/24\bigr) = (-1)^{[p^e = 4]} A_{p^e}(m) A_k(n).$$

    Trong công thức này $k^2 + p^{2e} - 1$ là một bội số của $24$ nếu $p$ hoặc $k$ chia hết cho $2$ hoặc $3$; ngược lại phép chia cho $24$ cần được thực hiện theo modulo $p^e k$.
  - c) Nếu $p$ là số nguyên tố, $|A_{p^e}(n)| < 2^{[p > 2]} p^{e/2}$.
  - d) Nếu $p$ là số nguyên tố, $A_{p^e}(n) \ne 0$ khi và chỉ khi $1 - 24n$ là một thặng dư bậc hai modulo $p$ và hoặc $e = 1$ hoặc $24n \bmod p \ne 1$.
  - e) Xác suất để $A_k(n) = 0$, khi $k$ chia hết cho đúng $t$ số nguyên tố $\ge 5$ và $n$ là một số nguyên ngẫu nhiên, xấp xỉ bằng $1 - 2^{-t}$.
- **► 29.** [*M16*] Tổng quát hóa (41), hãy tính tổng $\sum_{a_1 \ge a_2 \ge \cdots \ge a_m \ge 1} z_1^{a_1} z_2^{a_2} \dots z_m^{a_m}$.
- **30.** [*M17*] Hãy tìm dạng đóng cho các tổng

$$\text{(a)}\quad \sum_{k \ge 0} \left| \begin{matrix} n - km \\ m - 1 \end{matrix} \right| \qquad\text{và}\qquad \text{(b)}\quad \sum_{k \ge 0} \left| \begin{matrix} n \\ m - k \end{matrix} \right|$$

(chúng đều hữu hạn, bởi vì các số hạng được lấy tổng đều bằng không khi $k$ lớn).

- **31.** [*M24*] (A. De Morgan, 1843.) Chứng minh rằng $\left|\begin{smallmatrix} n \\ 2 \end{smallmatrix}\right| = \lfloor n/2 \rfloor$ và $\left|\begin{smallmatrix} n \\ 3 \end{smallmatrix}\right| = \lfloor (n^2 + 6)/12 \rfloor$; hãy tìm một công thức tương tự cho $\left|\begin{smallmatrix} n \\ 4 \end{smallmatrix}\right|$.
- **32.** [*M15*] Chứng minh rằng $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| \le p(n - m)$ với mọi $m, n \ge 0$. Khi nào thì dấu bằng xảy ra?
- **33.** [*HM20*] Sử dụng sự kiện là có đúng $\binom{n-1}{m-1}$ *phân tích* (compositions) của $n$ thành $m$ phần, Công thức 7.2.1.3–(9), để chứng minh một cận dưới cho $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$. Sau đó đặt $m = \lfloor\sqrt{n}\,\rfloor$ để thu được một cận dưới sơ cấp cho $p(n)$.

<!-- [Vol. 4A | Book Page 411 | PDF Page 428] -->
<a id="page-411"></a>

- **► 34.** [*HM21*] Chứng minh rằng $\left|\begin{smallmatrix} n - m(m-1)/2 \\ m \end{smallmatrix}\right|$ là số lượng các phân hoạch của $n$ thành $m$ phần phân biệt. Hệ quả là

$$\left| \begin{matrix} n \\ m \end{matrix} \right| = \frac{n^{m-1}}{m!\,(m - 1)!} \left(1 + O\!\left(\frac{m^3}{n}\right)\right) \qquad \text{khi } m \le n^{1/3}.$$

- **35.** [*HM21*] Trong phân phối xác suất Erdös–Lehner (43), giá trị nào của $x$ là (a) có khả năng xảy ra cao nhất (mode)? (b) trung vị (median)? (c) kỳ vọng (mean)? (d) Độ lệch chuẩn là bao nhiêu?
- **36.** [*HM24*] Chứng minh ước lượng then chốt (47) cần thiết trong Định lý E.
- **37.** [*M22*] Chứng minh bổ đề kẹp bù trừ (48), bằng cách phân tích xem một phân hoạch có đúng $q$ phần khác nhau vượt quá $m$ được đếm bao nhiêu lần trong tổng riêng thứ $r$.
- **38.** [*M20*] Cho các số nguyên dương $l$ và $m$, hàm sinh nào liệt kê các phân hoạch có đúng $m$ phần, và có phần lớn nhất bằng $l$? (Xem Công thức (51).)
- **39.** [*M20*] (A. Cauchy.) Tiếp tục bài tập 38, hàm sinh cho số lượng các phân hoạch thành $m$ phần, tất cả đều *phân biệt* và nhỏ hơn $l$, là gì?
- **► 40.** [*M25*] (F. Franklin.) Tổng quát hóa Định lý C, hãy chỉ ra rằng, với $0 \le k \le m$,

$$[z^n] \frac{(1 - z^{l+1})\dots(1 - z^{l+k})}{(1 - z)(1 - z^2)\dots(1 - z^m)}$$

là số lượng các phân hoạch $a_1 a_2 \dots$ của $n$ thành $m$ phần hoặc ít hơn với tính chất là $a_1 \le a_{k+1} + l$.

- **41.** [*HM42*] Mở rộng công thức Hardy–Ramanujan–Rademacher (32) để thu được một chuỗi hội tụ cho các phân hoạch của $n$ thành nhiều nhất $m$ phần, với không có phần nào vượt quá $l$.
- **42.** [*HM42*] Hãy tìm hình dạng giới hạn, tương tự như (49), cho các phân hoạch ngẫu nhiên của $n$ thành nhiều nhất $\theta\sqrt{n}$ phần, với không có phần nào vượt quá $\varphi\sqrt{n}$, giả sử rằng $\theta\varphi > 1$.
- **43.** [*M18*] Cho trước $n$ và $k$, có bao nhiêu phân hoạch của $n$ có $a_1 > a_2 > \cdots > a_k$?
- **► 44.** [*M22*] Có bao nhiêu phân hoạch của $n$ có hai phần nhỏ nhất bằng nhau?
- **45.** [*HM21*] Tính giá trị tiệm cận của $p(n - 1)/p(n)$, với sai số tương đối $O(n^{-2})$.
- **46.** [*M20*] Trong phân tích của văn bản chính về Thuật toán P, đại lượng nào lớn hơn, $T'_2(n)$ hay $T''_2(n)$?
- **► 47.** [*HM22*] (A. Nijenhuis và H. S. Wilf, 1975.) Thuật toán đơn giản sau đây, dựa trên một bảng các số phân hoạch $p(0)$, $p(1)$, $\dots$, $p(n)$, sinh một phân hoạch ngẫu nhiên của $n$ sử dụng biểu diễn đếm phần $c_1 \dots c_n$ của (8). Hãy chứng minh rằng nó tạo ra mỗi phân hoạch với xác suất bằng nhau.
  - **N1.** [Khởi tạo.] Đặt $m \leftarrow n$ và $c_1 \dots c_n \leftarrow 0\dots 0$.
  - **N2.** [Xong chưa?] Kết thúc nếu $m = 0$.
  - **N3.** [Sinh.] Sinh một số nguyên ngẫu nhiên $M$ trong khoảng $0 \le M < mp(m)$.
  - **N4.** [Chọn các phần.] Đặt $s \leftarrow 0$. Sau đó với $j = 1$, $2$, $\dots$, và với $k = 1$, $2$, $\dots$, $\lfloor m/j \rfloor$, lặp đi lặp lại việc đặt $s \leftarrow s + kp(m - jk)$ cho đến khi $s > M$.
  - **N5.** [Cập nhật.] Đặt $c_k \leftarrow c_k + j$, $m \leftarrow m - jk$, và quay lại N2. $\blacksquare$

*Gợi ý:* Bước N4, vốn dựa trên đồng nhất thức

$$\sum_{j=1}^\infty \sum_{k=1}^{\lfloor m/j \rfloor} kp(m - jk) = mp(m),$$

chọn mỗi cặp giá trị cụ thể $(j, k)$ với xác suất $kp(m - jk)/\bigl(mp(m)\bigr)$.

<!-- [Vol. 4A | Book Page 412 | PDF Page 429] -->
<a id="page-412"></a>

- **48.** [*HM40*] Phân tích thời gian chạy của thuật toán trong bài tập trước.
- **► 49.** [*HM26*] (a) Hàm sinh $F(z)$ cho tổng các phần nhỏ nhất của tất cả các phân hoạch của $n$ là gì? (Chuỗi bắt đầu bằng $z + 3z^2 + 5z^3 + 9z^4 + 12z^5 + \cdots$.)
  (b) Hãy tìm giá trị tiệm cận của $[z^n]\,F(z)$, với sai số tương đối $O(n^{-1})$.
- **50.** [*HM33*] Đặt $c(m) = c_m(2m)$ trong hệ thức truy hồi (56), (57).
  - a) Chứng minh rằng $c_m(m + k) = m - k + c(k)$ với $0 \le k \le m$.
  - b) Hệ quả là (58) đúng với $m \le n \le 2m$, nếu $c(m) < 3p(m)$ với mọi $m \ge 0$.
  - c) Chỉ ra rằng $c(m) - m$ là tổng của các phần nhỏ thứ hai của tất cả các phân hoạch của $m$.
  - d) Tìm một tương ứng một-một giữa tất cả các phân hoạch của $n$ có phần nhỏ thứ hai là $k$ và tất cả các phân hoạch của các số $\le n$ có phần nhỏ nhất là $k + 1$.
  - e) Mô tả hàm sinh $\sum_{m \ge 0} c(m) z^m$.
  - f) Kết luận rằng $c(m) < 3p(m)$ với mọi $m \ge 0$.
- **51.** [*M46*] Thực hiện một phân tích chi tiết cho Thuật toán H.
- **► 52.** [*M21*] Phân hoạch thứ một triệu được sinh bởi Thuật toán P khi $n = 64$ là gì?
  *Gợi ý:* $p(64) = 1741630 = 1000000 + \left|\begin{smallmatrix} 77 \\ 13 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 60 \\ 10 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 47 \\ 8 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 35 \\ 5 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 27 \\ 3 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 22 \\ 2 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 18 \\ 1 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 15 \\ 0 \end{smallmatrix}\right|$.
- **► 53.** [*M21*] Phân hoạch thứ một triệu được sinh bởi Thuật toán H khi $m = 32$ và $n = 100$ là gì? *Gợi ý:* $999999 = \left|\begin{smallmatrix} 80 \\ 12 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 66 \\ 11 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 50 \\ 7 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 41 \\ 6 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 33 \\ 5 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 26 \\ 4 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 21 \\ 4 \end{smallmatrix}\right|$.
- **► 54.** [*M30*] Cho $\alpha = a_1 a_2 \dots$ và $\beta = b_1 b_2 \dots$ là các phân hoạch của $n$. Ta nói rằng $\alpha$ *trội hơn* (majorizes) $\beta$, viết là $\alpha \succeq \beta$ hoặc $\beta \preceq \alpha$, nếu $a_1 + \cdots + a_k \ge b_1 + \cdots + b_k$ với mọi $k \ge 0$.
  - a) Đúng hay sai: $\alpha \succeq \beta$ kéo theo $\alpha \ge \beta$ (theo thứ tự từ điển).
  - b) Đúng hay sai: $\alpha \succeq \beta$ kéo theo $\beta^T \succeq \alpha^T$.
  - c) Chỉ ra rằng hai phân hoạch bất kỳ của $n$ có một cận dưới lớn nhất $\alpha \land \beta$ sao cho $\alpha \succeq \gamma$ và $\beta \succeq \gamma$ khi và chỉ khi $\alpha \land \beta \succeq \gamma$. Hãy giải thích cách tính $\alpha \land \beta$.
  - d) Tương tự, hãy giải thích cách tính một cận trên nhỏ nhất $\alpha \lor \beta$ sao cho $\gamma \succeq \alpha$ và $\gamma \succeq \beta$ khi và chỉ khi $\gamma \succeq \alpha \lor \beta$.
  - e) Nếu $\alpha$ có $l$ phần và $\beta$ có $m$ phần, thì $\alpha \land \beta$ và $\alpha \lor \beta$ có bao nhiêu phần?
  - f) Đúng hay sai: Nếu $\alpha$ có các phần phân biệt và $\beta$ có các phần phân biệt, thì $\alpha \land \beta$ và $\alpha \lor \beta$ cũng vậy.
- **► 55.** [*M37*] Tiếp tục bài tập trước, ta nói rằng $\alpha$ *phủ* (covers) $\beta$ nếu $\alpha \succeq \beta$ và $\alpha \ne \beta$, đồng thời nếu $\alpha \succeq \gamma \succeq \beta$ kéo theo $\gamma = \alpha$ hoặc $\gamma = \beta$. Ví dụ, Hình 52 minh họa các quan hệ phủ giữa các phân hoạch của số $12$.
  - a) Hãy viết $\alpha \mathrel{\blacktriangleright\!\!\!-} \beta$ nếu $\alpha = a_1 a_2 \dots$ và $\beta = b_1 b_2 \dots$ là các phân hoạch mà đối với chúng $b_k = a_k - [k = l] + [k = l + 1]$ với mọi $k \ge 1$ và một $l \ge 1$ nào đó. Chứng minh rằng $\alpha$ phủ $\beta$ khi và chỉ khi $\alpha \mathrel{\blacktriangleright\!\!\!-} \beta$ hoặc $\beta^T \mathrel{\blacktriangleright\!\!\!-} \alpha^T$.
  - b) Chỉ ra rằng có một cách dễ dàng để nhận biết liệu $\alpha$ có phủ $\beta$ hay không bằng cách nhìn vào các biểu diễn vành của $\alpha$ và $\beta$.
  - c) Đặt $n = \binom{n_2}{2} + \binom{n_1}{1}$ trong đó $n_2 > n_1 \ge 0$ và $n_2 > 2$. Chỉ ra rằng không có phân hoạch nào của $n$ phủ nhiều hơn $n_2 - 2$ phân hoạch.
  - d) Ta nói rằng phân hoạch $\mu$ là *cực tiểu* (minimal) nếu không có phân hoạch $\lambda$ nào thỏa mãn $\mu \mathrel{\blacktriangleright\!\!\!-} \lambda$. Chứng minh rằng $\mu$ là cực tiểu khi và chỉ khi $\mu^T$ có các phần phân biệt.
  - e) Giả sử $\alpha = \alpha_0 \mathrel{\blacktriangleright\!\!\!-} \alpha_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \alpha_k$ và $\alpha = \alpha'_0 \mathrel{\blacktriangleright\!\!\!-} \alpha'_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \alpha'_{k'}$, trong đó $\alpha_k$ và $\alpha'_{k'}$ là các phân hoạch cực tiểu. Chứng minh rằng $k = k'$ và $\alpha_k = \alpha'_{k'}$.
  - f) Giải thích cách tính phân hoạch nhỏ nhất theo thứ tự từ điển gồm các phần phân biệt mà trội hơn một phân hoạch cho trước $\alpha$.
  - g) Mô tả $\lambda_n$, phân hoạch nhỏ nhất theo thứ tự từ điển của $n$ thành các phần phân biệt. Độ dài của tất cả các đường đi $n^1 = \alpha_0 \mathrel{\blacktriangleright\!\!\!-} \alpha_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \lambda_n^T$ là bao nhiêu?

<!-- [Vol. 4A | Book Page 413 | PDF Page 430] -->
<a id="page-413"></a>

![Fig. 52. The majorization lattice for partitions of 12. (See exercises 54–58.)](../../assets/vol4a/fig_07_52_majorization_lattice.png)

**Hình 52.** Dàn trội (majorization lattice) cho các phân hoạch của $12$. (Xem các bài tập 54–58.)

  - h) Độ dài của các đường đi dài nhất và ngắn nhất có dạng $n^1 = \alpha_0$, $\alpha_1$, $\dots$, $\alpha_l = 1^n$, trong đó $\alpha_j$ phủ $\alpha_{j+1}$ với $0 \le j < l$, là bao nhiêu?
- **► 56.** [*M32*] Hãy thiết kế một thuật toán để sinh tất cả các phân hoạch $\alpha$ sao cho $\lambda \preceq \alpha \preceq \mu$, khi biết các phân hoạch $\lambda$ và $\mu$ với $\lambda \preceq \mu$.
  *Ghi chú:* Một thuật toán như vậy có vô số ứng dụng. Ví dụ, để sinh tất cả các phân hoạch có $m$ phần và không có phần nào vượt quá $l$, ta có thể đặt $\lambda$ là phân hoạch nhỏ nhất như vậy, tức là $\lceil n/m \rceil \dots \lfloor n/m \rfloor$ như trong bài tập 3, và đặt $\mu$ là phân hoạch lớn nhất, tức là $\bigl((n - m + 1)1^{m-1}\bigr) \land \bigl(l^{\lfloor n/l \rfloor}(n \bmod l)\bigr)$. Tương tự, theo một định lý nổi tiếng của H. G. Landau [*Bull. Math. Biophysics* **15** (1953), 143–148], các phân hoạch của $\binom{m}{2}$ sao cho

$$\left\lfloor \frac{m}{2} \right\rfloor^{\lfloor m/2 \rfloor} \left\lfloor \frac{m - 1}{2} \right\rfloor^{\lceil m/2 \rceil} \preceq \alpha \preceq (m - 1)(m - 2)\dots 2\,1$$

là các "vectơ điểm số" (score vectors) khả dĩ của một giải đấu vòng tròn một lượt, tức là các phân hoạch $a_1 \dots a_m$ sao cho đấu thủ mạnh thứ $j$ thắng $a_j$ ván.

<!-- [Vol. 4A | Book Page 414 | PDF Page 431] -->
<a id="page-414"></a>

- **57.** [*M22*] Giả sử một ma trận $(a_{ij})$ gồm các số $0$ và $1$ có các tổng hàng $r_i = \sum_j a_{ij}$ và các tổng cột $c_j = \sum_i a_{ij}$. Bằng cách hoán vị các hàng và các cột, ta có thể giả sử rằng $r_1 \ge r_2 \ge \cdots$ và $c_1 \ge c_2 \ge \cdots$. Khi đó $\lambda = r_1 r_2 \dots$ và $\mu = c_1 c_2 \dots$ là các phân hoạch của $n = \sum_{i, j} a_{ij}$. Chứng minh rằng một ma trận như vậy tồn tại khi và chỉ khi $\lambda \preceq \mu^T$.
- **58.** [*M23*] (*Trung bình đối xứng.*) Cho $\alpha = a_1 \dots a_m$ và $\beta = b_1 \dots b_m$ là các phân hoạch của $n$. Chứng minh rằng bất đẳng thức

$$\frac{1}{m!} \sum x_{p_1}^{a_1} \dots x_{p_m}^{a_m} \ge \frac{1}{m!} \sum x_{p_1}^{b_1} \dots x_{p_m}^{b_m}$$

đúng với mọi giá trị không âm của các biến $(x_1, \dots, x_m)$, trong đó các tổng chạy qua tất cả $m!$ hoán vị của $\{1, \dots, m\}$, khi và chỉ khi $\alpha \succeq \beta$. (Ví dụ, bất đẳng thức này rút gọn về $(y_1 + \cdots + y_n)/n \ge (y_1 \dots y_n)^{1/n}$ trong trường hợp đặc biệt $m = n$, $\alpha = n0\dots 0$, $\beta = 11\dots 1$, $x_j = y_j^{1/n}$.)

- **59.** [*M22*] Đường đi Gray (59) có tính đối xứng theo nghĩa là dãy đảo ngược $6$, $51$, $\dots$, $111111$ trùng với dãy liên hợp $(111111)^T$, $(21111)^T$, $\dots$, $(6)^T$. Hãy tìm tất cả các đường đi Gray $\alpha_1$, $\dots$, $\alpha_{p(n)}$ có tính đối xứng theo cách này.
- **60.** [*23*] Hoàn tất chứng minh của Định lý S bằng cách sửa đổi các định nghĩa của $L(m, n)$ và $M(m, n)$ tại tất cả những nơi mà $L(4, 6)$ được gọi trong (62) và (63).
- **61.** [*26*] Cài đặt một lược đồ sinh phân hoạch dựa trên Định lý S, luôn chỉ rõ hai phần đã thay đổi giữa các lần thăm.
- **62.** [*46*] Chứng minh hoặc bác bỏ: Với mọi số nguyên đủ lớn $n$ và $3 \le m < n$ sao cho $n \bmod m \ne 0$, và với mọi phân hoạch $\alpha$ của $n$ có $a_1 \le m$, tồn tại một đường đi Gray đi qua tất cả các phân hoạch có các phần $\le m$, bắt đầu tại $1^n$ và kết thúc tại $\alpha$, trừ khi $\alpha = 1^n$ hoặc $\alpha = 21^{n-2}$.
- **63.** [*47*] Với những phân hoạch $\lambda$ và $\mu$ nào thì tồn tại một mã Gray đi qua tất cả các phân hoạch $\alpha$ sao cho $\lambda \preceq \alpha \preceq \mu$?
- **► 64.** [*32*] (*Các phân hoạch nhị phân.*) Hãy thiết kế một thuật toán không vòng lặp (loopless algorithm) duyệt qua tất cả các phân hoạch của $n$ thành các lũy thừa của $2$, trong đó mỗi bước thay thế $2^k + 2^k$ bằng $2^{k+1}$ hoặc ngược lại.
- **65.** [*23*] Người ta đã biết rõ rằng mọi nhóm giao hoán gồm $m$ phần tử đều có thể được biểu diễn như một hình xuyến rời rạc $T(m_1, \dots, m_n)$ với phép toán cộng của 7.2.1.3–(66), trong đó $m = m_1 \dots m_n$ và $m_j$ là một bội số của $m_{j+1}$ với $1 \le j < n$. Ví dụ, khi $m = 360 = 2^3 \cdot 3^2 \cdot 5^1$ có sáu nhóm như vậy, tương ứng với các phân tích thành nhân tử $(m_1, m_2, m_3) = (30, 6, 2)$, $(60, 6, 1)$, $(90, 2, 2)$, $(120, 3, 1)$, $(180, 2, 1)$, và $(360, 1, 1)$.
  Hãy giải thích cách sinh tất cả các phân tích thành nhân tử như vậy một cách có hệ thống bằng một thuật toán làm thay đổi đúng hai trong số các nhân tử $m_j$ ở mỗi bước.
- **► 66.** [*M25*] (*Các $P$-phân hoạch.*) Thay vì khăng khăng đòi hỏi rằng $a_1 \ge a_2 \ge \cdots$, giả sử ta muốn xét tất cả các phân tích (compositions) không âm của $n$ thỏa mãn một thứ tự *bộ phận* cho trước. Ví dụ, P. A. MacMahon đã nhận xét rằng mọi nghiệm của các bất đẳng thức "lên-xuống" $a_4 \le a_2 \ge a_3 \le a_1$ có thể được chia thành năm loại không giao nhau:

$$\begin{gathered}
a_1 \ge a_2 \ge a_3 \ge a_4; \qquad a_1 \ge a_2 \ge a_4 > a_3; \\
a_2 > a_1 \ge a_3 \ge a_4; \qquad a_2 > a_1 \ge a_4 > a_3; \qquad a_2 \ge a_4 > a_1 \ge a_3.
\end{gathered}$$

Mỗi loại trong số này đều dễ dàng được liệt kê vì, chẳng hạn, $a_2 > a_1 \ge a_4 > a_3$ tương đương với $a_2 - 2 \ge a_1 - 1 \ge a_4 - 1 \ge a_3$; số nghiệm với $a_3 \ge 0$ và $a_1 + a_2 + a_3 + a_4 = n$ là số phân hoạch của $n - 1 - 2 - 0 - 1$ thành nhiều nhất bốn phần.
  Hãy giải thích cách giải một bài toán tổng quát thuộc loại này: Cho trước bất kỳ quan hệ thứ tự bộ phận $\prec$ nào trên $m$ phần tử, hãy xét tất cả các bộ $m$ phần tử $a_1 \dots a_m$ có tính chất là $a_j \ge a_k$

<!-- [Vol. 4A | Book Page 415 | PDF Page 432] -->
<a id="page-415"></a>

khi $j \prec k$. Giả sử rằng các chỉ số đã được chọn sao cho $j \prec k$ kéo theo $j \le k$, hãy chỉ ra rằng tất cả các bộ $m$ phần tử mong muốn rơi vào đúng $N$ lớp, mỗi lớp ứng với một đầu ra của thuật toán sắp xếp tôpô 7.2.1.2V. Hàm sinh cho tất cả các $a_1 \dots a_m$ không âm và có tổng bằng $n$ như vậy là gì? Làm thế nào bạn có thể sinh tất cả chúng?

- **67.** [*M25*] (P. A. MacMahon, 1886.) Một *phân hoạch hoàn hảo* (perfect partition) của $n$ là một đa tập hợp có đúng $n + 1$ đa tập hợp con, và các đa tập hợp này là các phân hoạch của các số nguyên $0$, $1$, $\dots$, $n$. Ví dụ, các đa tập hợp $\{1, 1, 1, 1, 1\}$, $\{2, 2, 1\}$, và $\{3, 1, 1\}$ là các phân hoạch hoàn hảo của $5$.
  Hãy giải thích cách xây dựng các phân hoạch hoàn hảo của $n$ có ít phần tử nhất.
- **68.** [*M23*] Phân hoạch nào của $n$ thành $m$ phần có tích $a_1 \dots a_m$ lớn nhất, khi (a) $m$ cho trước; (b) $m$ tùy ý?
- **69.** [*M30*] Tìm tất cả các $n < 10^9$ sao cho phương trình $x_1 + x_2 + \cdots + x_n = x_1 x_2 \dots x_n$ chỉ có duy nhất một nghiệm nguyên dương $x_1 \ge x_2 \ge \cdots \ge x_n$. (Chẳng hạn, chỉ có một nghiệm khi $n = 2$, $3$, hoặc $4$; nhưng $5 + 2 + 1 + 1 + 1 = 5 \cdot 2 \cdot 1 \cdot 1 \cdot 1$ và $3 + 3 + 1 + 1 + 1 = 3 \cdot 3 \cdot 1 \cdot 1 \cdot 1$ và $2 + 2 + 2 + 1 + 1 = 2 \cdot 2 \cdot 2 \cdot 1 \cdot 1$.)
- **70.** [*M30*] ("Trò chơi bài solitaire Bulgaria.") Lấy $n$ lá bài và chia chúng một cách tùy ý thành một hoặc nhiều chồng. Sau đó lặp đi lặp lại việc lấy ra một lá bài từ mỗi chồng và tạo thành một chồng mới.
  Hãy chỉ ra rằng nếu $n = 1 + 2 + \cdots + m$, quá trình này luôn đạt tới một trạng thái tự lặp lại với các chồng có kích thước $\{m, m - 1, \dots, 1\}$. Ví dụ, nếu $n = 10$ và nếu ta bắt đầu với các chồng có kích thước $\{3, 3, 2, 2\}$, ta thu được dãy các phân hoạch

$$3322 \to 42211 \to 5311 \to 442 \to 3331 \to 4222 \to 43111 \to 532 \to 4321 \to 4321 \to \cdots.$$

  Những chu trình trạng thái nào có thể xảy ra đối với các giá trị khác của $n$?
- **71.** [*M46*] Tiếp tục bài toán trước, số bước tối đa có thể xảy ra trước khi trò chơi bài solitaire Bulgaria $n$-lá đạt tới một trạng thái tuần hoàn là bao nhiêu?
- **72.** [*M30*] Có bao nhiêu phân hoạch của $n$ không có phần tử đứng liền trước (predecessor) trong trò chơi bài solitaire Bulgaria?
- **73.** [*M25*] Giả sử ta viết ra tất cả các phân hoạch của $n$, chẳng hạn

$$6,\ 51,\ 42,\ 411,\ 33,\ 321,\ 3111,\ 222,\ 2211,\ 21111,\ 111111$$

khi $n = 6$, và đổi mỗi lần xuất hiện thứ $j$ của $k$ thành $j$ trong từng phân hoạch:

$$1,\ 11,\ 11,\ 112,\ 12,\ 111,\ 1123,\ 123,\ 1212,\ 11234,\ 123456.$$

  - a) Chứng minh rằng thao tác này mang lại một hoán vị của các phần tử riêng lẻ.
  - b) Phần tử $k$ xuất hiện tổng cộng bao nhiêu lần?
