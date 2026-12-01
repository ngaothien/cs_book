<!-- [Vol. 4A | Book Page 415 | PDF Page 432] -->
<a id="page-415"></a>

#### 7.2.1.5. Sinh tất cả các phân hoạch tập hợp (Generating all set partitions)

Bây giờ chúng ta hãy chuyển hướng và tập trung vào một loại phân hoạch khá khác biệt. *Các phân hoạch của một tập hợp* là những cách coi tập hợp đó như hợp của các tập con khác rỗng, rời nhau được gọi là *các khối* (blocks). Ví dụ, chúng ta đã liệt kê năm phân hoạch khác nhau về bản chất của $\{1, 2, 3\}$ ở đầu mục trước, trong 7.2.1.4–(2) và 7.2.1.4–(4). Năm phân hoạch đó cũng có thể được viết gọn hơn dưới dạng

$$123, \quad 12|3, \quad 13|2, \quad 1|23, \quad 1|2|3, \tag{1}$$

sử dụng một vạch thẳng đứng để ngăn cách khối này với khối khác. Trong danh sách này, các phần tử của mỗi khối lẽ ra có thể được viết theo bất kỳ thứ tự nào, và bản thân các khối cũng vậy, bởi vì '$13|2$' và '$31|2$' và '$2|13$' và '$2|31$' đều biểu diễn cùng một phân hoạch. Nhưng ta có thể chuẩn hóa cách biểu diễn bằng cách thống nhất, chẳng hạn,

<!-- [Vol. 4A | Book Page 416 | PDF Page 433] -->
<a id="page-416"></a>

liệt kê các phần tử của mỗi khối theo thứ tự tăng dần, và sắp xếp các khối theo thứ tự tăng dần của các phần tử nhỏ nhất của chúng. Với quy ước này, các phân hoạch của $\{1, 2, 3, 4\}$ là

$$\begin{gathered}
1234,\;\; 123|4,\;\; 124|3,\;\; 12|34,\;\; 12|3|4,\;\; 134|2,\;\; 13|24,\;\; 13|2|4, \\
14|23,\;\; 1|234,\;\; 1|23|4,\;\; 14|2|3,\;\; 1|24|3,\;\; 1|2|34,\;\; 1|2|3|4,
\end{gathered} \tag{2}$$

thu được bằng cách đặt $4$ vào giữa các khối của (1) theo mọi cách có thể.

Các phân hoạch tập hợp nảy sinh trong nhiều ngữ cảnh khác nhau. Các nhà khoa học chính trị và các nhà kinh tế học, chẳng hạn, thường nhìn nhận chúng như những "liên minh" (coalitions); các nhà thiết kế hệ thống máy tính có thể coi chúng là những "mẫu trúng bộ nhớ đệm" (cache hit patterns) cho các lần truy cập bộ nhớ; các nhà thơ biết đến chúng như những "cấu trúc vần" (rhyme schemes; xem các bài tập 34–37). Chúng ta đã thấy trong Mục 2.3.3 rằng bất kỳ *quan hệ tương đương* nào giữa các đối tượng — tức là bất kỳ quan hệ hai ngôi nào có tính phản xạ, đối xứng, và bắc cầu — đều xác định một phân hoạch các đối tượng đó thành những cái gọi là "các lớp tương đương". Ngược lại, mọi phân hoạch tập hợp đều xác định một quan hệ tương đương: Nếu $\Pi$ là một phân hoạch của $\{1, 2, \dots, n\}$ ta có thể viết

$$j \equiv k \quad (\text{modulo } \Pi) \tag{3}$$

bất cứ khi nào $j$ và $k$ thuộc cùng một khối của $\Pi$.

Một trong những cách thuận tiện nhất để biểu diễn một phân hoạch tập hợp bên trong máy tính là mã hóa nó thành một *xâu tăng trưởng hạn chế* (restricted growth string), tức là thành một xâu $a_1 a_2 \dots a_n$ gồm các số nguyên không âm trong đó ta có

$$a_1 = 0 \quad\text{và}\quad a_{j+1} \le 1 + \max(a_1, \dots, a_j) \text{ với } 1 \le j < n. \tag{4}$$

Ý tưởng là đặt $a_j = a_k$ khi và chỉ khi $j \equiv k$, và chọn số nhỏ nhất còn trống cho $a_j$ bất cứ khi nào $j$ là phần tử nhỏ nhất trong khối của nó. Ví dụ, các xâu tăng trưởng hạn chế cho mười lăm phân hoạch trong (2) lần lượt là

$$\begin{gathered}
0000,\;\; 0001,\;\; 0010,\;\; 0011,\;\; 0012,\;\; 0100,\;\; 0101,\;\; 0102, \\
0110,\;\; 0111,\;\; 0112,\;\; 0120,\;\; 0121,\;\; 0122,\;\; 0123.
\end{gathered} \tag{5}$$

Quy ước này gợi ý lược đồ sinh đơn giản sau đây, của George Hutchinson [*CACM* **6** (1963), 613–614]:

**Thuật toán H** (*Các xâu tăng trưởng hạn chế theo thứ tự từ điển*). Cho $n \ge 2$, thuật toán này sinh tất cả các phân hoạch của $\{1, 2, \dots, n\}$ bằng cách duyệt tất cả các xâu $a_1 a_2 \dots a_n$ thỏa mãn điều kiện tăng trưởng hạn chế (4). Ta duy trì một mảng phụ trợ $b_1 b_2 \dots b_n$, trong đó $b_{j+1} = 1 + \max(a_1, \dots, a_j)$; giá trị của $b_n$ thực ra được giữ trong một biến riêng biệt, $m$, để tăng hiệu quả.

- **H1.** [Khởi tạo.] Đặt $a_1 \dots a_n \leftarrow 0\dots 0$, $b_1 \dots b_{n-1} \leftarrow 1\dots 1$, và $m \leftarrow 1$.
- **H2.** [Thăm.] Thăm xâu tăng trưởng hạn chế $a_1 \dots a_n$, biểu diễn một phân hoạch thành $m + [a_n = m]$ khối. Sau đó nhảy tới H4 nếu $a_n = m$.
- **H3.** [Tăng $a_n$.] Đặt $a_n \leftarrow a_n + 1$ và quay lại H2.
- **H4.** [Tìm $j$.] Đặt $j \leftarrow n - 1$; sau đó, chừng nào $a_j = b_j$, đặt $j \leftarrow j - 1$.

<!-- [Vol. 4A | Book Page 417 | PDF Page 434] -->
<a id="page-417"></a>

- **H5.** [Tăng $a_j$.] Kết thúc nếu $j = 1$. Ngược lại đặt $a_j \leftarrow a_j + 1$.
- **H6.** [Đặt $a_{j+1} \dots a_n$ về $0$.] Đặt $m \leftarrow b_j + [a_j = b_j]$ và $j \leftarrow j + 1$. Sau đó, chừng nào $j < n$, đặt $a_j \leftarrow 0$, $b_j \leftarrow m$, và $j \leftarrow j + 1$. Cuối cùng đặt $a_n \leftarrow 0$ và quay lại H2. $\blacksquare$

Bài tập 47 chứng minh rằng các bước H4–H6 hiếm khi cần đến, và các vòng lặp trong H4 và H6 hầu như luôn ngắn. Một biến thể danh sách liên kết của thuật toán này xuất hiện trong bài tập 2.

**Các mã Gray cho các phân hoạch tập hợp.** Một cách để duyệt nhanh qua tất cả các phân hoạch tập hợp là chỉ thay đổi đúng một chữ số của xâu tăng trưởng hạn chế $a_1 \dots a_n$ ở mỗi bước, bởi vì một thay đổi đối với $a_j$ đơn giản có nghĩa là phần tử $j$ di chuyển từ một khối sang một khối khác. Một cách thanh lịch để sắp xếp một danh sách như vậy đã được đề xuất bởi Gideon Ehrlich [*JACM* **20** (1973), 507–508]: Ta có thể lần lượt nối thêm các chữ số

$$0,\; m,\; m - 1,\; \dots,\; 1 \qquad\text{hoặc}\qquad 1,\; \dots,\; m - 1,\; m,\; 0 \tag{6}$$

vào mỗi xâu $a_1 \dots a_{n-1}$ trong danh sách cho các phân hoạch của $n - 1$ phần tử, trong đó $m = 1 + \max(a_1, \dots, a_{n-1})$, luân phiên giữa hai trường hợp. Như vậy danh sách '$00$, $01$' cho $n = 2$ trở thành '$000$, $001$, $011$, $012$, $010$' cho $n = 3$; và danh sách đó trở thành

$$\begin{gathered}
0000,\;\; 0001,\;\; 0011,\;\; 0012,\;\; 0010,\;\; 0110,\;\; 0112,\;\; 0111, \\
0121,\;\; 0122,\;\; 0123,\;\; 0120,\;\; 0100,\;\; 0102,\;\; 0101
\end{gathered} \tag{7}$$

khi ta mở rộng nó sang trường hợp $n = 4$. Bài tập 14 chỉ ra rằng lược đồ của Ehrlich dẫn tới một thuật toán đơn giản đạt được thứ tự mã Gray này mà không phải thực hiện nhiều việc hơn đáng kể so với Thuật toán H.

Tuy nhiên, giả sử rằng ta không quan tâm đến *tất cả* các phân hoạch; ta có thể chỉ muốn những phân hoạch có đúng $m$ khối. Liệu ta có thể chạy qua bộ sưu tập nhỏ hơn gồm các xâu tăng trưởng hạn chế này, mà vẫn chỉ thay đổi một chữ số tại mỗi thời điểm hay không? Có; một cách rất đẹp để sinh một danh sách như vậy đã được khám phá bởi Frank Ruskey [*Lecture Notes in Comp. Sci.* **762** (1993), 205–206]. Ông đã định nghĩa hai dãy như vậy, $A_{mn}$ và $A'_{mn}$, cả hai đều bắt đầu bằng xâu $m$-khối nhỏ nhất theo thứ tự từ điển $0^{n-m}01\dots(m-1)$. Sự khác biệt giữa chúng, nếu $n > m + 1$, là $A_{mn}$ kết thúc bằng $01\dots(m-1)0^{n-m}$ trong khi $A'_{mn}$ kết thúc bằng $0^{n-m-1}01\dots(m-1)0$. Dưới đây là các quy tắc đệ quy của Ruskey, khi $1 < m < n$:

$$A_{m(n+1)} = \begin{cases}
A_{(m-1)n}(m - 1),\, A_{mn}^R(m - 1),\, \dots,\, A_{mn}^R 1,\, A_{mn}0, & \text{nếu } m \text{ chẵn;} \\
A'_{(m-1)n}(m - 1),\, A_{mn}(m - 1),\, \dots,\, A_{mn}^R 1,\, A_{mn}0, & \text{nếu } m \text{ lẻ;}
\end{cases} \tag{8}$$

$$A'_{m(n+1)} = \begin{cases}
A'_{(m-1)n}(m - 1),\, A_{mn}(m - 1),\, \dots,\, A_{mn} 1,\, A_{mn}^R 0, & \text{nếu } m \text{ chẵn;} \\
A_{(m-1)n}(m - 1),\, A_{mn}^R(m - 1),\, \dots,\, A_{mn} 1,\, A_{mn}^R 0, & \text{nếu } m \text{ lẻ.}
\end{cases} \tag{9}$$

(Nói cách khác, ta bắt đầu với $A_{(m-1)n}(m - 1)$ hoặc $A'_{(m-1)n}(m - 1)$ rồi sau đó sử dụng $A_{mn}^R j$ hoặc $A_{mn} j$, một cách luân phiên, khi $j$ giảm từ $m - 1$ xuống $0$.) Tất nhiên các trường hợp cơ sở chỉ đơn giản là các danh sách một phần tử,

$$A_{1n} = A'_{1n} = \{0^n\} \qquad\text{và}\qquad A_{nn} = \{01\dots(n - 1)\}. \tag{10}$$

<!-- [Vol. 4A | Book Page 418 | PDF Page 435] -->
<a id="page-418"></a>

Với những định nghĩa này, $\left\{\begin{smallmatrix} 5 \\ 3 \end{smallmatrix}\right\} = 25$ phân hoạch của $\{1, 2, 3, 4, 5\}$ thành ba khối là

$$\begin{gathered}
00012,\;\; 00112,\;\; 01112,\;\; 01012,\;\; 01002,\;\; 01102,\;\; 00102, \\
00122,\;\; 01122,\;\; 01022,\;\; 01222,\;\; 01212,\;\; 01202, \\
01201,\;\; 01211,\;\; 01221,\;\; 01021,\;\; 01121,\;\; 00121, \\
00120,\;\; 01120,\;\; 01020,\;\; 01220,\;\; 01210,\;\; 01200.
\end{gathered} \tag{11}$$

(Xem bài tập 17 để có một cách cài đặt hiệu quả.)

Trong lược đồ của Ehrlich (7), các chữ số ngoài cùng bên phải của $a_1 \dots a_n$ biến thiên nhanh nhất, nhưng trong lược đồ của Ruskey hầu hết các thay đổi lại xảy ra ở gần phía bên trái. Tuy nhiên, trong cả hai trường hợp, mỗi bước chỉ tác động tới đúng một chữ số $a_j$, và những thay đổi là khá đơn giản: Hoặc $a_j$ thay đổi một lượng $\pm 1$, hoặc nó nhảy giữa hai giá trị cực trị $0$ và $1 + \max(a_1, \dots, a_{j-1})$. Dưới cùng những ràng buộc đó, dãy $A'_{1n}$, $A'_{2n}$, $\dots$, $A'_{nn}$ chạy qua *tất cả* các phân hoạch, theo thứ tự tăng dần của số lượng các khối.

**Số lượng các phân hoạch tập hợp.** Chúng ta đã thấy rằng có $5$ phân hoạch của $\{1, 2, 3\}$ và $15$ phân hoạch của $\{1, 2, 3, 4\}$. Một cách nhanh chóng để tính các số đếm này đã được khám phá bởi C. S. Peirce, người đã trình bày tam giác số sau đây trong *American Journal of Mathematics* **3** (1880), trang 48:

$$\begin{array}{cccccc}
1 \\
2 & 1 \\
5 & 3 & 2 \\
15 & 10 & 7 & 5 \\
52 & 37 & 27 & 20 & 15 \\
203 & 151 & 114 & 87 & 67 & 52
\end{array} \tag{12}$$

Ở đây các phần tử $\varpi_{n1}$, $\varpi_{n2}$, $\dots$, $\varpi_{nn}$ của hàng thứ $n$ tuân theo hệ thức truy hồi đơn giản

$$\varpi_{nk} = \varpi_{(n-1)k} + \varpi_{n(k+1)} \text{ nếu } 1 \le k < n; \qquad \varpi_{nn} = \varpi_{(n-1)1} \text{ nếu } n > 1; \tag{13}$$

và $\varpi_{11} = 1$. Tam giác Peirce có nhiều tính chất đáng chú ý, một số trong đó được khảo sát trong các bài tập 26–31. Ví dụ, $\varpi_{nk}$ là số phân hoạch của $\{1, 2, \dots, n\}$ trong đó $k$ là phần tử nhỏ nhất trong khối của nó.

Các phần tử trên đường chéo và ở cột đầu tiên của tam giác Peirce, vốn cho ta biết tổng số các phân hoạch tập hợp, thường được biết đến với tên gọi *các số Bell* (Bell numbers), bởi vì E. T. Bell đã viết một số bài báo có tầm ảnh hưởng lớn về chúng [*AMM* **41** (1934), 411–419; *Annals of Math.* (2) **35** (1934), 258–277; **39** (1938), 539–557]. Chúng ta sẽ ký hiệu các số Bell bởi $\varpi_n$, theo gương của Louis Comtet, nhằm tránh nhầm lẫn với các số Bernoulli $B_n$. Một vài trường hợp đầu tiên là

$$\begin{array}{rccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
\varpi_n = & 1 & 1 & 2 & 5 & 15 & 52 & 203 & 877 & 4140 & 21147 & 115975 & 678570 & 4213597
\end{array}$$

Lưu ý rằng dãy này tăng nhanh, nhưng không nhanh bằng $n!$; dưới đây ta sẽ chứng minh rằng $\varpi_n = \Theta(n / \log n)^n$.

Các số Bell $\varpi_n = \varpi_{n1}$ với $n \ge 0$ phải thỏa mãn công thức truy hồi

$$\varpi_{n+1} = \varpi_n + \binom{n}{1}\varpi_{n-1} + \binom{n}{2}\varpi_{n-2} + \cdots = \sum_k \binom{n}{k}\varpi_{n-k}, \tag{14}$$

<!-- [Vol. 4A | Book Page 419 | PDF Page 436] -->
<a id="page-419"></a>

bởi vì mọi phân hoạch của $\{1, \dots, n + 1\}$ đều thu được bằng cách chọn $k$ phần tử của $\{1, \dots, n\}$ để đưa vào khối chứa $n + 1$ và bằng cách phân hoạch các phần tử còn lại theo $\varpi_{n-k}$ cách, với $k$ nào đó. Hệ thức truy hồi này, được tìm ra bởi Yoshisuke Matsunaga vào thế kỷ 18 (xem Mục 7.2.1.7), dẫn tới một hàm sinh đẹp mắt,

$$\Pi(z) = \sum_{n=0}^\infty \varpi_n \frac{z^n}{n!} = e^{e^z - 1}, \tag{15}$$

được khám phá bởi W. A. Whitworth [*Choice and Chance*, ấn bản lần thứ 3 (1878), 3.XXIV]. Thật vậy, nếu ta nhân cả hai vế của (14) với $z^n/n!$ và lấy tổng theo $n$ ta thu được

$$\Pi'(z) = \sum_{n=0}^\infty \varpi_{n+1} \frac{z^n}{n!} = \left(\sum_{k=0}^\infty \frac{z^k}{k!}\right)\left(\sum_{m=0}^\infty \varpi_m \frac{z^m}{m!}\right) = e^z \Pi(z),$$

và (15) là nghiệm của phương trình vi phân này với $\Pi(0) = 1$.

Các số $\varpi_n$ đã được nghiên cứu trong nhiều năm vì những tính chất kỳ lạ của chúng liên quan đến công thức này, từ rất lâu trước khi Whitworth chỉ ra mối liên hệ tổ hợp của chúng với các phân hoạch tập hợp. Ví dụ, ta có

$$\varpi_n = \frac{n!}{e}\,[z^n]\,e^{e^z} = \frac{n!}{e}\,[z^n]\sum_{k=0}^\infty \frac{e^{kz}}{k!} = \frac{1}{e}\sum_{k=0}^\infty \frac{k^n}{k!} \tag{16}$$

[*Mat. Sbornik* **3** (1868), 62; **4** (1869), 39; G. Dobiński, *Archiv der Math. und Physik* **61** (1877), 333–336; **63** (1879), 108–110]. Christian Kramp đã thảo luận về khai triển của $e^{e^z}$ trong *Der polynomische Lehrsatz*, do C. F. Hindenburg biên tập (Leipzig: 1796), 112–113; ông đã đề cập tới hai cách để tính các hệ số, đó là hoặc sử dụng (14) hoặc sử dụng một phép lấy tổng gồm $p(n)$ số hạng, mỗi số hạng ứng với một phân hoạch thông thường của $n$. (Xem công thức Arbogast, bài tập 1.2.5–21. Kramp, người đã tiến rất gần tới việc khám phá ra công thức đó, dường như lại thích phương pháp dựa trên phân hoạch của mình hơn, mà không nhận ra rằng nó sẽ đòi hỏi thời gian lớn hơn đa thức khi $n$ ngày càng lớn; và ông đã tính ra $116015$, chứ không phải $115975$, cho hệ số của $z^{10}$.)

**\*Các ước lượng tiệm cận.** Ta có thể biết được $\varpi_n$ tăng nhanh như thế nào bằng cách sử dụng một trong những nguyên lý cơ bản nhất của lý thuyết thặng dư phức: Nếu chuỗi lũy thừa $\sum_{k=0}^\infty a_k z^k$ hội tụ bất cứ khi nào $|z| < r$, thì

$$a_{n-1} = \frac{1}{2\pi i} \oint \frac{a_0 + a_1 z + a_2 z^2 + \cdots}{z^n}\,dz, \tag{17}$$

nếu tích phân được lấy dọc theo một đường cong kín đơn đi ngược chiều kim đồng hồ quanh gốc tọa độ và nằm bên trong đường tròn $|z| = r$. Đặt $f(z) = \sum_{k=0}^\infty a_k z^{k-n}$ là hàm dưới dấu tích phân. Ta tự do chọn bất kỳ đường đi nào như vậy, nhưng các kỹ thuật đặc biệt thường áp dụng được khi đường đi đi qua một điểm $z_0$ mà tại đó đạo hàm $f'(z_0)$ bằng không, bởi vì ta có

$$f(z_0 + \epsilon e^{i\theta}) = f(z_0) + \frac{f''(z_0)}{2} \epsilon^2 e^{2i\theta} + O(\epsilon^3) \tag{18}$$

trong lân cận của một điểm như vậy. Chẳng hạn, nếu $f(z_0)$ và $f''(z_0)$ là thực và dương, giả sử $f(z_0) = u$ và $f''(z_0) = 2v$, công thức này nói rằng giá trị của

<!-- [Vol. 4A | Book Page 420 | PDF Page 437] -->
<a id="page-420"></a>

![Fig. 53. The behavior of an analytic function near a saddle point.](../../assets/vol4a/fig_07_53_saddle_point.png)

**Hình 53.** Hành vi của một hàm giải tích gần một điểm yên ngựa.

$f(z_0 \pm \epsilon)$ xấp xỉ bằng $u + v\epsilon^2$ trong khi $f(z_0 \pm i\epsilon)$ xấp xỉ bằng $u - v\epsilon^2$. Nếu $z$ di chuyển từ $z_0 - i\epsilon$ tới $z_0 + i\epsilon$, giá trị của $f(z)$ dâng lên tới một giá trị cực đại $u$, rồi lại hạ xuống; nhưng giá trị lớn hơn $u + v\epsilon^2$ lại xuất hiện ở cả bên trái lẫn bên phải của đường đi này. Nói cách khác, một người leo núi đi bộ đường dài trên mặt phẳng phức, khi độ cao tại điểm $z$ là $\Re f(z)$, sẽ bắt gặp một "đèo" (pass) tại $z_0$; địa hình trông giống như một chiếc yên ngựa tại điểm đó. Tích phân tổng thể của $f(z)$ sẽ như nhau nếu được lấy quanh bất kỳ đường đi nào, nhưng một đường đi không đi qua đèo sẽ không đẹp bằng bởi vì nó sẽ phải triệt tiêu một số giá trị cao hơn của $f(z)$ mà lẽ ra đã có thể tránh được. Do đó ta có xu hướng thu được những kết quả tốt nhất bằng cách chọn một đường đi đi qua $z_0$, theo hướng tăng của phần ảo. Kỹ thuật quan trọng này, của P. Debye [*Math. Annalen* **67** (1909), 535–558], được gọi là "phương pháp điểm yên ngựa" (saddle point method).

Hãy làm quen với phương pháp điểm yên ngựa bằng cách bắt đầu với một ví dụ mà ta đã biết sẵn đáp số:

$$\frac{1}{(n - 1)!} = \frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz. \tag{19}$$

Mục tiêu của chúng ta là tìm một xấp xỉ tốt cho giá trị của tích phân ở vế phải khi $n$ lớn. Sẽ rất thuận tiện để xử lý $f(z) = e^z / z^n$ bằng cách viết nó dưới dạng $e^{g(z)}$ trong đó $g(z) = z - n \ln z$; khi đó điểm yên ngựa xảy ra tại nơi $g'(z_0) = 1 - n/z_0$ bằng không, tức là tại $z_0 = n$. Nếu $z = n + it$ ta có

$$\begin{aligned}
g(z) &= g(n) + \sum_{k=2}^\infty \frac{g^{(k)}(n)}{k!} (it)^k \\
&= n - n \ln n - \frac{t^2}{2n} + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{it^5}{5n^4} + \cdots
\end{aligned}$$

bởi vì $g^{(k)}(z) = (-1)^k (k - 1)!\,n / z^k$ khi $k \ge 2$. Hãy lấy tích phân $f(z)$ trên một đường đi hình chữ nhật từ $n - im$ tới $n + im$ tới $-n + im$ tới $-n - im$ tới $n - im$:

$$\begin{aligned}
\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz &= \frac{1}{2\pi} \int_{-m}^m f(n + it)\,dt + \frac{1}{2\pi i} \int_n^{-n} f(t + im)\,dt \\
&\qquad\qquad + \frac{1}{2\pi} \int_m^{-m} f(-n + it)\,dt + \frac{1}{2\pi i} \int_{-n}^n f(t - im)\,dt.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 421 | PDF Page 438] -->
<a id="page-421"></a>

Rõ ràng $|f(z)| \le 2^{-n} f(n)$ trên ba cạnh cuối của đường đi này nếu ta chọn $m = 2n$, bởi vì $|e^z| = e^{\Re z}$ và $|z| \ge \max(|\Re z|, |\Im z|)$; do đó ta chỉ còn lại

$$\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz = \frac{1}{2\pi} \int_{-m}^m e^{g(n + it)}\,dt + O\!\left(\frac{n e^n}{2^n n^n}\right).$$

Bây giờ ta quay về với một kỹ thuật mà ta đã sử dụng vài lần trước đây — chẳng hạn để suy ra Công thức 5.1.4–(53): Nếu $\hat{f}(t)$ là một xấp xỉ tốt cho $f(t)$ khi $t \in A$, và nếu các tổng $\sum_{t \in B} |f(t)|$ và $\sum_{t \in C} |\hat{f}(t)|$ đều nhỏ, thì $\sum_{t \in A \cup C} \hat{f}(t)$ là một xấp xỉ tốt cho $\sum_{t \in A \cup B} f(t)$. Cùng ý tưởng đó áp dụng được cho cả các tích phân cũng như các tổng. [Phương pháp tổng quát này, do Laplace giới thiệu vào năm 1782, thường được gọi là "đánh đổi đuôi" (trading tails); xem *CMath* §9.4.] Nếu $|t| \le n^{1/2+\epsilon}$ ta có

$$\begin{aligned}
e^{g(n + it)} &= \exp\!\left(g(n) - \frac{t^2}{2n} + \frac{it^3}{3n^2} + \cdots\right) \\
&= \frac{e^n}{n^n} \exp\!\left(-\frac{t^2}{2n} + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} + O(n^{5\epsilon - 3/2})\right) \\
&= \frac{e^n}{n^n} e^{-t^2/(2n)} \left(1 + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{t^6}{18n^4} + O(n^{9\epsilon - 3/2})\right).
\end{aligned}$$

Và khi $|t| > n^{1/2+\epsilon}$ ta có

$$|e^{g(n + it)}| < |f(n + i n^{1/2+\epsilon})| = \frac{e^n}{n^n} \exp\!\left(-\frac{n}{2} \ln(1 + n^{2\epsilon - 1})\right) = O\!\left(\frac{e^{n - n^{2\epsilon}/2}}{n^n}\right).$$

Hơn nữa hàm gamma không đầy đủ

$$\int_{n^{1/2+\epsilon}}^\infty e^{-t^2/(2n)} t^k\,dt = 2^{(k-1)/2} n^{(k+1)/2}\,\Gamma\!\left(\frac{k + 1}{2},\, \frac{n^{2\epsilon}}{2}\right) = O(n^{O(1)} e^{-n^{2\epsilon}/2})$$

là không đáng kể. Như vậy ta có thể đánh đổi đuôi và thu được xấp xỉ

$$\begin{aligned}
\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz &= \frac{e^n}{2\pi n^n} \int_{-\infty}^\infty e^{-t^2/(2n)} \left(1 + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{t^6}{18n^4} + O(n^{9\epsilon - 3/2})\right) dt \\
&= \frac{e^n}{2\pi n^n} \left(I_0 + \frac{i}{3n^2} I_3 + \frac{1}{4n^3} I_4 - \frac{1}{18n^4} I_6 + O(n^{9\epsilon - 3/2})\right),
\end{aligned}$$

trong đó $I_k = \int_{-\infty}^\infty e^{-t^2/(2n)} t^k\,dt$. Tất nhiên $I_k = 0$ khi $k$ lẻ. Ngược lại ta có thể tính $I_k$ bằng cách sử dụng sự kiện đã biết rõ rằng

$$\int_{-\infty}^\infty e^{-at^2} t^{2l}\,dt = \frac{\Gamma\bigl((2l + 1)/2\bigr)}{a^{(2l+1)/2}} = \frac{\sqrt{2\pi}}{(2a)^{(2l+1)/2}} \prod_{j=1}^l (2j - 1) \tag{20}$$

khi $a > 0$; xem bài tập 39. Ghép tất cả mọi thứ lại với nhau cho chúng ta, với mọi $\epsilon > 0$, ước lượng tiệm cận

$$\frac{1}{(n - 1)!} = \frac{e^n}{\sqrt{2\pi}\,n^{n-1/2}} \left(1 + 0 + \frac{3}{4n} - \frac{15}{18n} + O(n^{9\epsilon - 2})\right); \tag{21}$$

kết quả này hoàn toàn khớp với xấp xỉ Stirling, vốn đã được chúng ta suy ra bằng những phương pháp khá khác biệt trong 1.2.11.2–(19). Các số hạng xa hơn trong khai triển của

<!-- [Vol. 4A | Book Page 422 | PDF Page 439] -->
<a id="page-422"></a>

$g(n + it)$ sẽ cho phép ta chứng minh rằng sai số thực sự trong (21) chỉ là $O(n^{-2})$, bởi vì cùng thủ tục đó mang lại một chuỗi tiệm cận có dạng tổng quát $e^n / (\sqrt{2\pi}\,n^{n-1/2})\bigl(1 + c_1/n + c_2/n^2 + \cdots + c_m/n^m + O(n^{-m-1})\bigr)$ với mọi $m$.

Quá trình suy diễn kết quả này của chúng ta đã lướt qua một chi tiết kỹ thuật quan trọng: Hàm $\ln z$ không phải là hàm đơn trị dọc theo đường lấy tích phân, bởi vì nó tăng thêm $2\pi i$ khi ta đi vòng quanh gốc tọa độ. Quả thực, sự kiện này nằm dưới cơ chế cơ bản làm cho định lý thặng dư hoạt động. Nhưng lập luận của chúng ta vẫn hợp lệ bởi vì sự nhập nhằng của logarit không làm ảnh hưởng tới hàm dưới dấu tích phân $f(z) = e^z / z^n$ khi $n$ là một số nguyên. Hơn nữa, nếu $n$ không phải là một số nguyên, ta vẫn có thể điều chỉnh lập luận và giữ cho nó chặt chẽ bằng cách chọn thực hiện tích phân (19) dọc theo một đường đi bắt đầu tại $-\infty$, đi vòng quanh gốc tọa độ ngược chiều kim đồng hồ và quay trở về $-\infty$. Việc đó sẽ cho chúng ta tích phân Hankel cho hàm gamma, Công thức 1.2.5–(17); qua đó ta có thể suy ra công thức tiệm cận

$$\frac{1}{\Gamma(x)} = \frac{1}{2\pi i} \oint \frac{e^z}{z^x}\,dz = \frac{e^x}{\sqrt{2\pi}\,x^{x-1/2}} \left(1 - \frac{1}{12x} + O(x^{-2})\right), \tag{22}$$

hợp lệ với mọi số thực $x$ khi $x \to \infty$.

Như vậy phương pháp điểm yên ngựa dường như hoạt động tốt — mặc dù nó không phải là cách đơn giản nhất để có được kết quả cụ thể này. Bây giờ hãy áp dụng nó để suy ra độ lớn xấp xỉ của các số Bell:

$$\frac{\varpi_{n-1}}{(n - 1)!} = \frac{1}{2\pi i e} \oint e^{g(z)}\,dz, \qquad g(z) = e^z - n \ln z. \tag{23}$$

Một điểm yên ngựa cho hàm dưới dấu tích phân mới xảy ra tại điểm $z_0 = \xi > 0$, trong đó

$$\xi e^\xi = n. \tag{24}$$

(Thực ra ta nên viết $\xi(n)$ để chỉ rõ rằng $\xi$ phụ thuộc vào $n$; nhưng làm vậy sẽ gây rối mắt cho các công thức bên dưới.) Hãy tạm thời giả sử rằng có một chú chim nhỏ đã mách cho chúng ta biết giá trị của $\xi$. Khi đó ta muốn lấy tích phân trên một đường đi nơi mà $z = \xi + it$, và ta có

$$g(\xi + it) = e^\xi - n\left(\ln\xi - \frac{(it)^2}{2!} \frac{\xi + 1}{\xi^2} - \frac{(it)^3}{3!} \frac{\xi^2 - 2!}{\xi^3} - \frac{(it)^4}{4!} \frac{\xi^3 + 3!}{\xi^4} + \cdots\right).$$

Bằng cách lấy tích phân trên một đường đi hình chữ nhật thích hợp, ta có thể chứng minh như ở trên rằng tích phân trong (23) được xấp xỉ tốt bởi

$$\int_{-n^{\epsilon - 1/2}}^{n^{\epsilon - 1/2}} e^{g(\xi) - na_2 t^2 - nia_3 t^3 + na_4 t^4 + \cdots}\,dt, \qquad a_k = \frac{\xi^{k-1} + (-1)^k (k - 1)!}{k!\,\xi^k}; \tag{25}$$

xem bài tập 43. Lưu ý rằng $a_k t^k$ là $O(n^{k\epsilon - k/2})$ bên trong tích phân này, ta thu được một khai triển tiệm cận có dạng

$$\varpi_{n-1} = \frac{e^{e^\xi - 1}(n - 1)!}{\xi^{n-1}\sqrt{2\pi n(\xi + 1)}} \left(1 + \frac{b_1}{n} + \frac{b_2}{n^2} + \cdots + \frac{b_m}{n^m} + O\!\left(\frac{\log n}{n}\right)^{m+1}\right), \tag{26}$$

<!-- [Vol. 4A | Book Page 423 | PDF Page 440] -->
<a id="page-423"></a>

trong đó $(\xi + 1)^{3k} b_k$ là một đa thức bậc $4k$ theo $\xi$. (Xem bài tập 44.) Ví dụ,

$$b_1 = -\frac{2\xi^4 - 3\xi^3 - 20\xi^2 - 18\xi + 2}{24(\xi + 1)^3}; \tag{27}$$

$$b_2 = \frac{4\xi^8 - 156\xi^7 - 695\xi^6 - 696\xi^5 + 1092\xi^4 + 2916\xi^3 + 1972\xi^2 - 72\xi + 4}{1152(\xi + 1)^6}. \tag{28}$$

Xấp xỉ Stirling (21) có thể được sử dụng trong (26) để chứng minh rằng

$$\varpi_{n-1} = \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \xi - \frac{1}{2}\ln(\xi + 1) - 1 - \frac{\xi}{12n} + O\!\left(\frac{\log n}{n}\right)^2\right); \tag{29}$$

và bài tập 45 chứng minh công thức tương tự

$$\varpi_n = \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{1}{2}\ln(\xi + 1) - 1 - \frac{\xi}{12n} + O\!\left(\frac{\log n}{n}\right)^2\right). \tag{30}$$

Hệ quả là ta có $\varpi_n / \varpi_{n-1} \approx e^\xi = n/\xi$. Chính xác hơn,

$$\frac{\varpi_{n-1}}{\varpi_n} = \frac{\xi}{n}\left(1 + O\!\left(\frac{1}{n}\right)\right). \tag{31}$$

Nhưng giá trị tiệm cận của $\xi$ là gì? Định nghĩa (24) suy ra rằng

$$\begin{aligned}
\xi = \ln n - \ln\xi &= \ln n - \ln(\ln n - \ln\xi) \\
&= \ln n - \ln\ln n + O\!\left(\frac{\log\log n}{\log n}\right);
\end{aligned} \tag{32}$$

và ta có thể tiếp tục theo hướng này, như được chỉ ra trong bài tập 49. Nhưng chuỗi tiệm cận cho $\xi$ được phát triển theo cách này không bao giờ cho độ chính xác tốt hơn $O\bigl(1/(\log n)^m\bigr)$ với $m$ ngày càng lớn; do đó nó cực kỳ thiếu chính xác khi được nhân với $n$ trong công thức (29) cho $\varpi_{n-1}$ hoặc công thức (30) cho $\varpi_n$.

Như vậy nếu ta muốn sử dụng (29) hoặc (30) để tính các xấp xỉ số tốt cho các số Bell, chiến lược tốt nhất của chúng ta là bắt đầu bằng việc tính một giá trị số tốt cho $\xi$, mà không sử dụng một chuỗi hội tụ chậm. Phương pháp tìm nghiệm của Newton, được thảo luận trong phần nhận xét ngay trước Thuật toán 4.7N, mang lại lược đồ lặp hiệu quả

$$\xi_0 = \ln n, \qquad \xi_{k+1} = \frac{\xi_k}{\xi_k + 1}(1 + \xi_0 - \ln\xi_k), \tag{33}$$

vốn hội tụ nhanh chóng về giá trị đúng. Ví dụ, khi $n = 100$ giá trị lặp thứ năm

$$\xi_5 = 3.38563\,01402\,90050\,18488\,82443\,64529\,72686\,74917- \tag{34}$$

đã chính xác tới 40 chữ số thập phân. Sử dụng giá trị này trong (29) cho chúng ta các xấp xỉ liên tiếp

$$(1.6176088053\dots,\, 1.6187421339\dots,\, 1.6187065391\dots,\, 1.6187060254\dots) \times 10^{114}$$

khi ta tính đến các số hạng tới $1$, $b_1/n$, $b_2/n^2$, $b_3/n^3$; giá trị thực sự của $\varpi_{99}$ là số nguyên 115 chữ số $16187060274460\dots 20741$.

<!-- [Vol. 4A | Book Page 424 | PDF Page 441] -->
<a id="page-424"></a>

![Fig. 54. The Stirling numbers {100 m} are greatest near m = 28 and m = 29.](../../assets/vol4a/fig_07_54_stirling_histogram.png)

**Hình 54.** Các số Stirling $\left\{\begin{smallmatrix} 100 \\ m \end{smallmatrix}\right\}$ lớn nhất ở gần $m = 28$ và $m = 29$.

Giờ đây khi đã biết số lượng các phân hoạch tập hợp $\varpi_n$, hãy thử tìm hiểu xem có bao nhiêu phân hoạch trong số đó có đúng $m$ khối. Hóa ra là gần như tất cả các phân hoạch của $\{1, \dots, n\}$ đều có đại khái $n/\xi = e^\xi$ khối, với khoảng $\xi$ phần tử trên mỗi khối. Ví dụ, Hình 54 hiển thị biểu đồ tần suất (histogram) của các số Stirling $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ khi $n = 100$; trong trường hợp đó $e^\xi \approx 29.54$.

Ta có thể khảo sát độ lớn của $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ bằng cách áp dụng phương pháp điểm yên ngựa cho công thức 1.2.9–(23), vốn phát biểu rằng

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{n!}{m!}\,[z^n]\,(e^z - 1)^m = \frac{n!}{m!} \frac{1}{2\pi i} \oint e^{m \ln(e^z - 1) - (n + 1)\ln z}\,dz. \tag{35}$$

Đặt $\alpha = (n + 1)/m$. Hàm $g(z) = \alpha^{-1}\ln(e^z - 1) - \ln z$ có một điểm yên ngựa tại $\sigma > 0$ khi

$$\frac{\sigma}{1 - e^{-\sigma}} = \alpha. \tag{36}$$

Lưu ý rằng $\alpha > 1$ với $1 \le m \le n$. Giá trị đặc biệt $\sigma$ này được cho bởi

$$\sigma = \alpha - \beta, \qquad \beta = T(\alpha e^{-\alpha}), \tag{37}$$

trong đó $T$ là hàm cây (tree function) của Công thức 2.3.4.4–(30). Quả thực, $\beta$ là giá trị nằm giữa $0$ và $1$ mà đối với nó ta có

$$\beta e^{-\beta} = \alpha e^{-\alpha}; \tag{38}$$

hàm $x e^{-x}$ tăng từ $0$ tới $e^{-1}$ khi $x$ tăng từ $0$ tới $1$, sau đó nó lại giảm về $0$. Do đó $\beta$ được xác định duy nhất, và ta có

$$e^\sigma = \frac{\alpha}{\beta}. \tag{39}$$

Tất cả các cặp $\alpha$ và $\beta$ như vậy đều có thể thu được bằng cách sử dụng các công thức ngược

$$\alpha = \frac{\sigma e^\sigma}{e^\sigma - 1}, \qquad \beta = \frac{\sigma}{e^\sigma - 1}; \tag{40}$$

ví dụ, các giá trị $\alpha = \ln 4$ và $\beta = \ln 2$ tương ứng với $\sigma = \ln 2$.

Ta có thể chỉ ra như ở trên rằng tích phân trong (35) tương đương tiệm cận với một tích phân của $e^{(n+1)g(z)}\,dz$ trên đường đi $z = \sigma + it$. (Xem bài tập 58.) Bài tập 56

<!-- [Vol. 4A | Book Page 425 | PDF Page 442] -->
<a id="page-425"></a>

chứng minh rằng chuỗi Taylor quanh $z = \sigma$,

$$g(\sigma + it) = g(\sigma) - \frac{t^2(1 - \beta)}{2\sigma^2} - \sum_{k=3}^\infty \frac{(it)^k}{k!} g^{(k)}(\sigma), \tag{41}$$

có tính chất là

$$|g^{(k)}(\sigma)| < 2(k - 1)!\,(1 - \beta)/\sigma^k \qquad \text{với mọi } k > 0. \tag{42}$$

Do đó ta có thể thuận tiện rút một nhân tử $N = (n + 1)(1 - \beta)$ ra khỏi chuỗi lũy thừa $(n + 1)g(z)$, và phương pháp điểm yên ngựa dẫn tới công thức

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{n!}{m!} \frac{1}{(\alpha - \beta)^{n-m} \beta^m \sqrt{2\pi N}} \left(1 + \frac{b_1}{N} + \frac{b_2}{N^2} + \cdots + \frac{b_l}{N^l} + O\!\left(\frac{1}{N^{l+1}}\right)\right) \tag{43}$$

khi $N \to \infty$, trong đó $(1 - \beta)^{2k} b_k$ là một đa thức theo $\alpha$ và $\beta$. (Đại lượng $(\alpha - \beta)^{n-m}\beta^m$ ở mẫu số đến từ sự kiện là $(e^\sigma - 1)^m / \sigma^n = (\alpha/\beta - 1)^m / (\alpha - \beta)^n$, theo (37) và (39).) Ví dụ,

$$b_1 = \frac{6 - \beta^3 - 4\alpha\beta^2 - \alpha^2\beta}{8(1 - \beta)} - \frac{5(2 - \beta^2 - \alpha\beta)^2}{24(1 - \beta)^2}. \tag{44}$$

Bài tập 57 chứng minh rằng $N \to \infty$ khi và chỉ khi $n - m \to \infty$. Một khai triển tiệm cận cho $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ tương tự như (43), nhưng phức tạp hơn đôi chút, đã thu được lần đầu tiên bởi Leo Moser và Max Wyman, *Duke Math. J.* **25** (1957), 29–43.

Công thức (43) trông hơi đáng sợ bởi vì nó được thiết kế để áp dụng trên toàn bộ miền giá trị của số lượng khối $m$. Những sự đơn giản hóa đáng kể có thể thực hiện được khi $m$ tương đối nhỏ hoặc tương đối lớn (xem các bài tập 60 và 61); nhưng các công thức đơn giản hóa lại không cho kết quả chính xác trong những trường hợp quan trọng khi $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ lớn nhất. Bây giờ hãy xem xét kỹ hơn những trường hợp cốt tử đó, để ta có thể giải thích được đỉnh nhọn minh họa trong Hình 54.

Đặt $\xi e^\xi = n$ như trong (24), và giả sử $m = \exp(\xi + r/\sqrt{n}) = n e^{r/\sqrt{n}}/\xi$; ta sẽ giả sử rằng $|r| \le n^\epsilon$, sao cho $m$ ở gần $e^\xi$. Số hạng dẫn đầu của (43) có thể được viết lại thành

$$\begin{aligned}
&\frac{n!}{m!} \frac{1}{(\alpha - \beta)^{n-m} \beta^m \sqrt{2\pi(n + 1)(1 - \beta)}} = \\
&\qquad\qquad\qquad \frac{m^n}{m!} \frac{(n + 1)!}{(n + 1)^{n+1}} \frac{e^{n+1}}{\sqrt{2\pi(n + 1)}} \left(1 - \frac{\beta}{\alpha}\right)^{m-n} \frac{e^{-\beta m}}{\sqrt{1 - \beta}},
\end{aligned} \tag{45}$$

và xấp xỉ Stirling cho $(n + 1)!$ rõ ràng đã chín muồi để triệt tiêu ngay giữa biểu thức này. Với sự trợ giúp của đại số máy tính, ta tìm được

$$\begin{aligned}
\frac{m^n}{m!} &= \frac{1}{\sqrt{2\pi}} \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{1}{2}\left(\xi + r^2 + \frac{r^2}{\xi}\right)\right. \\
&\qquad\qquad\qquad\qquad\qquad \left. - \left(\frac{r}{2} + \frac{r^3}{6} + \frac{r^3}{3\xi}\right)\frac{1}{\sqrt{n}} + O(n^{4\epsilon - 1})\right);
\end{aligned}$$

<!-- [Vol. 4A | Book Page 426 | PDF Page 443] -->
<a id="page-426"></a>

và các đại lượng liên quan tới $\alpha$ và $\beta$ là

$$\begin{aligned}
\frac{\beta}{\alpha} &= \frac{\xi}{n} + \frac{r\xi^2}{n\sqrt{n}} + O(\xi^3 n^{2\epsilon - 2}); \\
e^{-\beta m} &= \exp\!\left(-\xi - \frac{r\xi^2}{\sqrt{n}} + O(\xi^3 n^{2\epsilon - 1})\right); \\
\left(1 - \frac{\beta}{\alpha}\right)^{m-n} &= \exp\!\left(\xi - 1 + \frac{r(\xi^2 - \xi - 1)}{\sqrt{n}} + O(\xi^3 n^{2\epsilon - 1})\right).
\end{aligned}$$

Do đó kết quả tổng thể là

$$\begin{aligned}
\left\{ \begin{matrix} n \\ e^{\xi + r/\sqrt{n}} \end{matrix} \right\} &= \frac{1}{\sqrt{2\pi}} \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{\xi}{2} - 1\right. \\
&\qquad \left. - \frac{\xi + 1}{2\xi} \left(r + \frac{3\xi(2\xi + 3) + (\xi + 2)r^2}{6(\xi + 1)\sqrt{n}}\right)^2 + O(\xi^3 n^{4\epsilon - 1})\right).
\end{aligned} \tag{46}$$

Biểu thức bình phương ở dòng cuối cùng bằng không khi

$$r = -\frac{\xi(2\xi + 3)}{2(\xi + 1)\sqrt{n}} + O(\xi^2 n^{-3/2});$$

như vậy cực đại xảy ra khi số lượng các khối là

$$m = \frac{n}{\xi} - \frac{3 + 2\xi}{2 + 2\xi} + O\!\left(\frac{\xi}{n}\right). \tag{47}$$

Bằng cách so sánh (46) với (30) ta thấy rằng số Stirling lớn nhất $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ ứng với một giá trị cho trước của $n$ xấp xỉ bằng $\xi \varpi_n / \sqrt{2\pi n}$.

Phương pháp điểm yên ngựa áp dụng được cho những bài toán khó hơn đáng kể so với những bài toán mà chúng ta vừa xét ở đây. Những trình bày xuất sắc về các kỹ thuật nâng cao có thể được tìm thấy trong một số cuốn sách: N. G. de Bruijn, *Asymptotic Methods in Analysis* (1958), Chương 5 và 6; F. W. J. Olver, *Asymptotics and Special Functions* (1974), Chương 4; R. Wong, *Asymptotic Approximations of Integrals* (2001), Chương 2 và 7.

**\*Các phân hoạch tập hợp ngẫu nhiên.** Kích thước của các khối trong một phân hoạch của $\{1, \dots, n\}$ tự thân chúng tạo thành một phân hoạch thông thường của số $n$. Do đó ta có thể tự hỏi chúng có khả năng là loại phân hoạch như thế nào. Hình 50 trong Mục 7.2.1.4 đã cho thấy kết quả của việc chồng các sơ đồ Ferrers của tất cả $p(25) = 1958$ phân hoạch của $25$ lên nhau; những phân hoạch đó có xu hướng đi theo đường cong đối xứng của Công thức 7.2.1.4–(49). Ngược lại, Hình 55 cho thấy điều gì xảy ra khi ta chồng các sơ đồ tương ứng của tất cả $\varpi_{25} \approx 4.6386 \times 10^{18}$ phân hoạch của tập hợp $\{1, \dots, 25\}$ lên nhau. Rõ ràng "hình dạng" của một phân hoạch tập hợp ngẫu nhiên khá khác biệt so với hình dạng của một phân hoạch số nguyên ngẫu nhiên.

Sự thay đổi này là do sự kiện một số phân hoạch số nguyên chỉ xuất hiện một vài lần dưới dạng kích thước các khối của các phân hoạch tập hợp, trong khi những phân hoạch khác lại cực kỳ phổ biến. Ví dụ, phân hoạch $n = 1 + 1 + \cdots + 1$ chỉ nảy sinh theo duy nhất một cách, nhưng nếu $n$ là

<!-- [Vol. 4A | Book Page 427 | PDF Page 444] -->
<a id="page-427"></a>

![Fig. 55. The shape of a random set partition when n = 25.](../../assets/vol4a/fig_07_55_random_set_partition_shape.png)

**Hình 55.** Hình dạng của một phân hoạch tập hợp ngẫu nhiên khi $n = 25$.

số chẵn thì phân hoạch $n = 2 + 2 + \cdots + 2$ lại nảy sinh theo $(n - 1)(n - 3)\dots(1)$ cách. Khi $n = 25$, phân hoạch số nguyên

$$25 = 4 + 4 + 3 + 3 + 3 + 2 + 2 + 2 + 1 + 1$$

thực sự xuất hiện trong hơn $2\%$ tất cả các phân hoạch tập hợp khả dĩ. (Phân hoạch cụ thể này hóa ra là phổ biến nhất trong trường hợp $n = 25$. Lời giải cho bài tập 1.2.5–21 giải thích rằng có đúng

$$\frac{n!}{c_1!\,1!^{c_1}\,c_2!\,2!^{c_2}\dots c_n!\,n!^{c_n}} \tag{48}$$

phân hoạch tập hợp tương ứng với phân hoạch số nguyên $n = c_1 \cdot 1 + c_2 \cdot 2 + \cdots + c_n \cdot n$.)

Ta có thể dễ dàng xác định số lượng trung bình của các khối-$k$ trong một phân hoạch ngẫu nhiên của $\{1, \dots, n\}$: Nếu ta viết ra tất cả $\varpi_n$ khả năng, mỗi khối $k$-phần tử cụ thể xuất hiện đúng $\varpi_{n-k}$ lần. Do đó số lượng trung bình là

$$\binom{n}{k} \frac{\varpi_{n-k}}{\varpi_n}. \tag{49}$$

Một mở rộng của Công thức (31) ở trên, được chứng minh trong bài tập 64, hơn nữa chỉ ra rằng

$$\frac{\varpi_{n-k}}{\varpi_n} = \left(\frac{\xi}{n}\right)^k \left(1 + \frac{k\xi(k\xi + k + 1)}{2(\xi + 1)^2 n} + O\!\left(\frac{k^3}{n^2}\right)\right) \qquad \text{nếu } k \le n^{2/3}, \tag{50}$$

trong đó $\xi$ được định nghĩa trong (24). Do đó nếu, chẳng hạn, $k \le n^\epsilon$, công thức (49) rút gọn thành

$$\frac{n^{\underline{k}}}{k!} \left(\frac{\xi}{n}\right)^k \left(1 + O\!\left(\frac{1}{n}\right)\right) = \frac{\xi^k}{k!} \bigl(1 + O(n^{2\epsilon - 1})\bigr). \tag{51}$$

Trung bình có khoảng $\xi$ khối có kích thước $1$, và $\xi^2/2!$ khối có kích thước $2$, v.v.

Phương sai của các đại lượng này là nhỏ (xem bài tập 65), và hóa ra là một phân hoạch ngẫu nhiên cư xử về cơ bản như thể số lượng các khối-$k$ là một biến ngẫu nhiên Poisson với kỳ vọng $\xi^k/k!$. Đường cong trơn hiển thị trong Hình 55 chạy qua các điểm $\bigl(f(k), k\bigr)$ trong hệ tọa độ kiểu Ferrers, trong đó

$$f(k) = \xi^{k+1}/(k + 1)! + \xi^{k+2}/(k + 2)! + \xi^{k+3}/(k + 3)! + \cdots \tag{52}$$

<!-- [Vol. 4A | Book Page 428 | PDF Page 445] -->
<a id="page-428"></a>

là khoảng cách xấp xỉ tính từ đường trên cùng tương ứng với kích thước khối $k \ge 0$. (Đường cong này càng trở nên gần như thẳng đứng hơn khi $n$ lớn hơn.)

Khối lớn nhất có xu hướng chứa xấp xỉ $e\xi$ phần tử. Hơn nữa, xác suất để khối chứa phần tử $1$ có kích thước nhỏ hơn $\xi + a\sqrt{\xi}$ tiến tới xác suất để một biến ngẫu nhiên chuẩn chuẩn tắc nhỏ hơn $a$. [Xem John Haigh, *J. Combinatorial Theory* **A13** (1972), 287–295; V. N. Sachkov, *Probabilistic Methods in Combinatorial Analysis* (1997), Chương 4, dịch từ một cuốn sách tiếng Nga xuất bản năm 1978; Yu. Yakubovich, *J. Mathematical Sciences* **87** (1997), 4124–4137, dịch từ một bài báo tiếng Nga xuất bản năm 1995; B. Pittel, *J. Combinatorial Theory* **A79** (1997), 326–359.]

Một cách hay để sinh các phân hoạch ngẫu nhiên của $\{1, 2, \dots, n\}$ đã được giới thiệu bởi A. J. Stam trong *Journal of Combinatorial Theory* **A35** (1983), 231–240: Gọi $M$ là một số nguyên ngẫu nhiên nhận giá trị $m$ với xác suất

$$p_m = \frac{m^n}{e\,m!\,\varpi_n}; \tag{53}$$

các xác suất này có tổng bằng $1$ nhờ (16). Một khi $M$ đã được chọn, hãy sinh một bộ $n$ ngẫu nhiên $X_1 X_2 \dots X_n$, trong đó mỗi $X_j$ được phân phối đều và độc lập giữa $0$ và $M - 1$. Sau đó đặt $i \equiv j$ trong phân hoạch khi và chỉ khi $X_i = X_j$. Thủ tục này hoạt động đúng bởi vì mỗi phân hoạch tập hợp có $k$ khối đều thu được với xác suất $\sum_{m \ge 0} (m^{\underline{k}} / m^n) p_m = 1/\varpi_n$.

Ví dụ, nếu $n = 25$ ta có

$$\begin{array}{llll}
p_4 \approx .00000372 & p_9 \approx .15689865 & p_{14} \approx .04093663 & p_{19} \approx .00006068 \\
p_5 \approx .00019696 & p_{10} \approx .21855285 & p_{15} \approx .01531445 & p_{20} \approx .00001094 \\
p_6 \approx .00313161 & p_{11} \approx .21526871 & p_{16} \approx .00480507 & p_{21} \approx .00000176 \\
p_7 \approx .02110279 & p_{12} \approx .15794784 & p_{17} \approx .00128669 & p_{22} \approx .00000026 \\
p_8 \approx .07431024 & p_{13} \approx .08987171 & p_{18} \approx .00029839 & p_{23} \approx .00000003
\end{array}$$

và các xác suất khác là không đáng kể. Vì vậy ta thường có thể thu được một phân hoạch ngẫu nhiên của $25$ phần tử bằng cách nhìn vào một số nguyên ngẫu nhiên 25-chữ số trong cơ số $9$, $10$, $11$, hoặc $12$. Số $M$ có thể được sinh bằng cách sử dụng 3.4.1–(3); nó có xu hướng xấp xỉ bằng $n/\xi = e^\xi$ (xem bài tập 67).

**\*Các phân hoạch của một đa tập hợp.** Các phân hoạch của một số nguyên và các phân hoạch của một tập hợp chỉ là hai trường hợp cực đoan của một bài toán tổng quát hơn rất nhiều, đó là các phân hoạch của một đa tập hợp. Quả thực, các phân hoạch của $n$ về cơ bản giống hệt như các phân hoạch của $\{1, 1, \dots, 1\}$, trong đó có $n$ số $1$.

Từ góc độ này, về cơ bản có $p(n)$ loại đa tập hợp gồm $n$ phần tử. Ví dụ, năm trường hợp khác nhau của các phân hoạch đa tập hợp nảy sinh khi $n = 4$:

$$\begin{aligned}
&1234,\ 123|4,\ 124|3,\ 12|34,\ 12|3|4,\ 134|2,\ 13|24,\ 13|2|4, \\
&\qquad\qquad\qquad\qquad\qquad\qquad 14|23,\ 14|2|3,\ 1|234,\ 1|23|4,\ 1|24|3,\ 1|2|34,\ 1|2|3|4; \\
&1123,\ 112|3,\ 113|2,\ 11|23,\ 11|2|3,\ 123|1,\ 12|13,\ 12|1|3,\ 13|1|2,\ 1|1|23,\ 1|1|2|3; \\
&\qquad\qquad 1122,\ 112|2,\ 11|22,\ 11|2|2,\ 122|1,\ 12|12,\ 12|1|2,\ 1|1|22,\ 1|1|2|2; \\
&\qquad\qquad\qquad\qquad 1112,\ 111|2,\ 112|1,\ 11|12,\ 11|1|2,\ 12|1|1,\ 1|1|1|2; \\
&\qquad\qquad\qquad\qquad\qquad\qquad 1111,\ 111|1,\ 11|11,\ 11|1|1,\ 1|1|1|1.
\end{aligned} \tag{54}$$

<!-- [Vol. 4A | Book Page 429 | PDF Page 446] -->
<a id="page-429"></a>

Khi đa tập hợp chứa $m$ phần tử phân biệt, với $n_1$ phần tử thuộc loại thứ nhất, $n_2$ phần tử thuộc loại thứ hai, $\dots$, và $n_m$ phần tử thuộc loại cuối cùng, ta viết $p(n_1, n_2, \dots, n_m)$ cho tổng số các phân hoạch. Như vậy các ví dụ trong (54) chỉ ra rằng

$$p(1, 1, 1, 1) = 15, \quad p(2, 1, 1) = 11, \quad p(2, 2) = 9, \quad p(3, 1) = 7, \quad p(4) = 5. \tag{55}$$

Các phân hoạch với $m = 2$ thường được gọi là "các phân hoạch đôi" (bipartitions); những phân hoạch với $m = 3$ là "các phân hoạch ba" (tripartitions); và nhìn chung các đối tượng tổ hợp này được biết đến với tên gọi *các đa phân hoạch* (multipartitions). Việc nghiên cứu các đa phân hoạch đã được mở đầu từ rất lâu bởi P. A. MacMahon [*Philosophical Transactions* **181** (1890), 481–536; **217** (1917), 81–113; *Proc. Cambridge Philos. Soc.* **22** (1925), 951–963]; nhưng chủ đề này rộng lớn đến mức vẫn còn nhiều bài toán chưa có lời giải. Trong phần còn lại của mục này và trong các bài tập dưới đây, chúng ta sẽ điểm qua một số khía cạnh thú vị và giàu tính sư phạm nhất của lý thuyết đã được khám phá cho đến nay.

Trước hết, điều quan trọng cần lưu ý là các đa phân hoạch về cơ bản là các phân hoạch của *các vectơ* có các thành phần nguyên không âm, tức là những cách phân rã một vectơ như vậy thành một tổng của những vectơ như vậy. Ví dụ, chín phân hoạch của $\{1, 1, 2, 2\}$ được liệt kê trong (54) cũng giống như chín phân hoạch của vectơ cột hai thành phần $\begin{smallmatrix} 2 \\ 2 \end{smallmatrix}$, đó là

$$\begin{matrix} 2 \\ 2 \end{matrix},\quad \begin{matrix} 2\,0 \\ 1\,1 \end{matrix},\quad \begin{matrix} 2\,0 \\ 0\,2 \end{matrix},\quad \begin{matrix} 2\,0\,0 \\ 0\,1\,1 \end{matrix},\quad \begin{matrix} 1\,1 \\ 2\,0 \end{matrix},\quad \begin{matrix} 1\,1 \\ 1\,1 \end{matrix},\quad \begin{matrix} 1\,1\,0 \\ 1\,0\,1 \end{matrix},\quad \begin{matrix} 1\,1\,0 \\ 0\,0\,2 \end{matrix},\quad \begin{matrix} 1\,1\,0\,0 \\ 0\,0\,1\,1 \end{matrix}. \tag{56}$$

(Ta lược bỏ các dấu $+$ cho ngắn gọn, giống như trong trường hợp các phân hoạch số nguyên một chiều.) Mỗi phân hoạch có thể được viết ở dạng chính tắc nếu ta liệt kê các phần của nó theo thứ tự từ điển không tăng.

Một thuật toán khá đơn giản là đủ để sinh các phân hoạch của bất kỳ đa tập hợp cho trước nào. Trong thủ tục sau đây, ta biểu diễn các phân hoạch trên một ngăn xếp chứa các bộ ba phần tử $(c, u, v)$, trong đó $c$ biểu thị chỉ số thành phần, $u > 0$ biểu thị lượng chưa được phân hoạch còn lại trong thành phần $c$, và $v$ biểu thị thành phần $c$ của phần hiện tại, với $0 \le v \le u$. Các bộ ba thực ra được lưu trong ba mảng $(c_0, c_1, \dots)$, $(u_0, u_1, \dots)$, và $(v_0, v_1, \dots)$ cho thuận tiện, và một mảng "khung ngăn xếp" (stack frame) $(f_0, f_1, \dots)$ cũng được duy trì sao cho vectơ thứ $(l + 1)$ của phân hoạch bao gồm các phần tử từ $f_l$ đến $f_{l+1} - 1$ trong các mảng $c$, $u$, và $v$. Ví dụ, các mảng sau đây sẽ biểu diễn phân hoạch đôi $\begin{smallmatrix} 3 & 2 & 2 & 1 & 1 & 0 & 0 \\ 1 & 2 & 0 & 1 & 1 & 3 & 1 \end{smallmatrix}$:

$$\begin{array}{r|cc|cc|cc|cc|cc|c|c|c}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & \\
c_j & 1 & 2 & 1 & 2 & 1 & 2 & 1 & 2 & 1 & 2 & 2 & 2 & \\
u_j & 9 & 9 & 6 & 8 & 4 & 6 & 2 & 6 & 1 & 5 & 4 & 1 & \\
v_j & 3 & 1 & 2 & 2 & 2 & 0 & 1 & 1 & 1 & 1 & 3 & 1 & \\[4pt]
& \multicolumn{2}{|l|}{f_0 = 0} & \multicolumn{2}{l|}{f_1 = 2} & \multicolumn{2}{l|}{f_2 = 4} & \multicolumn{2}{l|}{f_3 = 6} & \multicolumn{2}{l|}{f_4 = 8} & f_5 = 10 & f_6 = 11 & f_7 = 12
\end{array} \tag{57}$$

**Thuật toán M** (*Các đa phân hoạch theo thứ tự từ điển giảm dần*). Cho một đa tập hợp $\{n_1 \cdot 1, \dots, n_m \cdot m\}$, thuật toán này duyệt tất cả các phân hoạch của nó bằng cách sử dụng các mảng $f_0 f_1 \dots f_n$, $c_0 c_1 \dots c_{mn}$, $u_0 u_1 \dots u_{mn}$, và $v_0 v_1 \dots v_{mn}$ như đã mô tả ở trên, trong đó $n = n_1 + \cdots + n_m$. Ta giả sử rằng $m > 0$ và $n_1, \dots, n_m > 0$.

<!-- [Vol. 4A | Book Page 430 | PDF Page 447] -->
<a id="page-430"></a>

- **M1.** [Khởi tạo.] Đặt $c_j \leftarrow j + 1$ và $u_j \leftarrow v_j \leftarrow n_{j+1}$ với $0 \le j < m$; đồng thời đặt $f_0 \leftarrow a \leftarrow l \leftarrow 0$ và $f_1 \leftarrow b \leftarrow m$. (Trong các bước tiếp theo, khung ngăn xếp hiện tại chạy từ $a$ đến $b - 1$, tính cả hai đầu.)
- **M2.** [Trừ $v$ khỏi $u$.] (Tại thời điểm này ta muốn tìm tất cả các phân hoạch của vectơ $u$ trong khung hiện tại, thành các phần $\le v$ theo thứ tự từ điển. Trước tiên ta sẽ sử dụng chính $v$.) Đặt $j \leftarrow a$, $k \leftarrow b$, và $x \leftarrow 0$. Sau đó chừng nào $j < b$ hãy thực hiện các việc sau: Đặt $u_k \leftarrow u_j - v_j$. Nếu $u_k = 0$, chỉ cần đặt $x \leftarrow 1$ và $j \leftarrow j + 1$. Ngược lại nếu $x = 0$, đặt $c_k \leftarrow c_j$, $v_k \leftarrow \min(v_j, u_k)$, $x \leftarrow [u_k < v_j]$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. Ngược lại đặt $c_k \leftarrow c_j$, $v_k \leftarrow u_k$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. (Lưu ý rằng $x = [v \text{ đã thay đổi}]$.)
- **M3.** [Đẩy vào ngăn xếp nếu khác không.] Nếu $k > b$, đặt $a \leftarrow b$, $b \leftarrow k$, $l \leftarrow l + 1$, $f_{l+1} \leftarrow b$, và quay lại M2.
- **M4.** [Thăm một phân hoạch.] Thăm phân hoạch được biểu diễn bởi $l + 1$ vectơ hiện đang nằm trong ngăn xếp. (Với $0 \le k \le l$, vectơ có $v_j$ ở thành phần $c_j$, với $f_k \le j < f_{k+1}$.)
- **M5.** [Giảm $v$.] Đặt $j \leftarrow b - 1$; chừng nào $v_j = 0$, đặt $j \leftarrow j - 1$. Sau đó nếu $j = a$ và $v_j = 1$, nhảy tới M6. Ngược lại đặt $v_j \leftarrow v_j - 1$, và $v_k \leftarrow u_k$ với $j < k < b$. Quay lại M2.
- **M6.** [Quay lui.] Kết thúc nếu $l = 0$. Ngược lại đặt $l \leftarrow l - 1$, $b \leftarrow a$, $a \leftarrow f_l$, và quay lại M5. $\blacksquare$

Chìa khóa của thuật toán này là bước M2, bước làm giảm vectơ phần dư hiện tại, $u$, đi một lượng bằng phần lớn nhất được phép, $v$; bước đó cũng làm giảm $v$, nếu cần thiết, xuống thành vectơ lớn nhất theo thứ tự từ điển $\le v$ mà nhỏ hơn hoặc bằng lượng phần dư mới ở mọi thành phần. (Xem bài tập 68.)

Hãy kết thúc mục này bằng cách thảo luận về một mối liên hệ thú vị giữa các đa phân hoạch và thủ tục ưu tiên chữ số có trọng số nhỏ nhất trước cho sắp xếp theo cơ số (Thuật toán 5.2.5R). Ý tưởng sẽ được hiểu rõ nhất thông qua việc xét một ví dụ. Xem Bảng 1, trong đó Bước (0) hiển thị chín vectơ cột 4-thành phần theo thứ tự từ điển. Các số thứ tự $\textcircled{\scriptsize 1}$–$\textcircled{\scriptsize 9}$ đã được gắn ở dưới đáy để nhận diện. Bước (1) thực hiện một phép sắp xếp ổn định trên các vectơ, đưa các phần tử thứ tư (có trọng số nhỏ nhất) của chúng về thứ tự giảm dần; tương tự, các Bước (2), (3), và (4) thực hiện sắp xếp ổn định trên hàng thứ ba, hàng thứ hai, và hàng trên cùng. Lý thuyết sắp xếp theo cơ số cho ta biết rằng thứ tự từ điển ban đầu nhờ đó được khôi phục lại.

Giả sử các dãy số thứ tự sau những phép toán sắp xếp ổn định này lần lượt là $\alpha_4$, $\alpha_3\alpha_4$, $\alpha_2\alpha_3\alpha_4$, và $\alpha_1\alpha_2\alpha_3\alpha_4$, trong đó các $\alpha$ là những hoán vị; Bảng 1 hiển thị các giá trị của $\alpha_4$, $\alpha_3$, $\alpha_2$, và $\alpha_1$ trong ngoặc đơn. Và bây giờ là điểm mấu chốt: Bất cứ nơi nào hoán vị $\alpha_j$ có một bước giảm (descent), các số ở hàng $j$ sau khi sắp xếp cũng phải có một bước giảm, bởi vì phép sắp xếp là ổn định. (Những bước giảm này được chỉ ra bằng các dấu mũ $\land$ trong bảng.) Ví dụ, tại nơi $\alpha_3$ có $8$ theo sau bởi $7$, ta có $5$ theo sau bởi $3$ ở hàng $3$. Do đó các phần tử $a_1 \dots a_9$ ở hàng $3$ sau Bước (2) không phải là một phân hoạch tùy ý của tổng của chúng; chúng phải thỏa mãn

$$a_1 \ge a_2 \ge a_3 \ge a_4 > a_5 \ge a_6 > a_7 \ge a_8 \ge a_9. \tag{58}$$


<!-- [Vol. 4A | Book Page 431 | PDF Page 448] -->
<a id="page-431"></a>

**Bảng 1**
SẮP XẾP THEO CƠ SỐ VÀ ĐA PHÂN HOẠCH (RADIX SORTING AND MULTIPARTITIONS)

$$\begin{array}{ccc}
\text{Bước (0): Phân hoạch ban đầu} & \text{Bước (1): Sắp xếp hàng 4} & \text{Bước (2): Sắp xếp hàng 3} \\
\begin{array}{ccccccccc}
6 & 5 & 5 & 4 & 3 & 2 & 1 & 0 & 0 \\
3 & 2 & 1 & 0 & 4 & 5 & 6 & 4 & 2 \\
6 & 6 & 3 & 1 & 1 & 5 & 2 & 0 & 7 \\
4 & 2 & 1 & 3 & 3 & 1 & 1 & 2 & 5 \\
\textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 9}
\end{array} &
\begin{array}{ccccccccc}
0 & 6 & 4 & 3 & 5 & 0 & 5 & 2 & 1 \\
2 & 3 & 0 & 4 & 2 & 4 & 1 & 5 & 6 \\
7 & 6 & 1 & 1 & 6 & 0 & 3 & 5 & 2 \\
5_{\land} & 4 & 3 & 3_{\land} & 2 & 2_{\land} & 1 & 1 & 1 \\
\textcircled{\scriptsize 9} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7}
\end{array} &
\begin{array}{ccccccccc}
0 & 6 & 5 & 2 & 5 & 1 & 4 & 3 & 0 \\
2 & 3 & 2 & 5 & 1 & 6 & 0 & 4 & 4 \\
7 & 6 & 6 & 5_{\land} & 3 & 2_{\land} & 1 & 1 & 0 \\
5 & 4 & 2 & 1 & 1 & 1 & 3 & 3 & 2 \\
\textcircled{\scriptsize 9} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 8}
\end{array} \\
& \alpha_4 = (\;9_{\land} 1\;\; 4\;\; 5_{\land} 2\;\; 8_{\land} 3\;\; 6\;\; 7\;) & \alpha_3 = (\;1\;\; 2\;\; 5\;\; 8_{\land} 7\;\; 9_{\land} 3\;\; 4\;\; 6\;)
\end{array}$$

$$\begin{array}{cc}
\text{Bước (3): Sắp xếp hàng 2} & \text{Bước (4): Sắp xếp hàng 1} \\
\begin{array}{ccccccccc}
1 & 2 & 3 & 0 & 6 & 0 & 5 & 5 & 4 \\
6_{\land} & 5 & 4 & 4_{\land} & 3_{\land} & 2 & 2 & 1 & 0 \\
2 & 5 & 1 & 0 & 6 & 7 & 6 & 3 & 1 \\
1 & 1 & 3 & 2 & 4 & 5 & 2 & 1 & 3 \\
\textcircled{\scriptsize 7} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 9} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4}
\end{array} &
\begin{array}{ccccccccc}
6 & 5 & 5 & 4_{\land} & 3_{\land} & 2_{\land} & 1 & 0 & 0 \\
3 & 2 & 1 & 0 & 4 & 5 & 6 & 4 & 2 \\
6 & 6 & 3 & 1 & 1 & 5 & 2 & 0 & 7 \\
4 & 2 & 1 & 3 & 3 & 1 & 1 & 2 & 5 \\
\textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 9}
\end{array} \\
\alpha_2 = (\;6_{\land} 4\;\; 8\;\; 9_{\land} 2_{\land} 1\;\; 3\;\; 5\;\; 7\;) & \alpha_1 = (\;5\;\; 7\;\; 8\;\; 9_{\land} 3_{\land} 2_{\land} 1\;\; 4\;\; 6\;)
\end{array}$$

Nhưng các số $(a_1 - 2, a_2 - 2, a_3 - 2, a_4 - 2, a_5 - 1, a_6 - 1, a_7, a_8, a_9)$ lại thực sự tạo thành một phân hoạch về cơ bản là tùy ý của tổng ban đầu, trừ đi $(4 + 6)$. Lượng giảm đi, $4 + 6$, là tổng của các chỉ số nơi xảy ra các bước giảm; con số này chính là cái mà chúng ta đã gọi là $\operatorname{ind}\alpha_3$, "chỉ số" (index) của $\alpha_3$, trong Mục 5.1.1.

Như vậy ta thấy rằng bất kỳ phân hoạch cho trước nào của một số $m$-thành phần thành nhiều nhất $r$ phần, với các số không được thêm vào để số cột bằng đúng $r$, đều có thể được mã hóa thành một dãy các hoán vị $\alpha_1$, $\dots$, $\alpha_m$ của $\{1, \dots, r\}$ sao cho tích $\alpha_1 \dots \alpha_m$ là hoán vị đồng nhất, cùng với một dãy các phân hoạch một chiều thông thường của các số $(n_1 - \operatorname{ind}\alpha_1, \dots, n_m - \operatorname{ind}\alpha_m)$ thành nhiều nhất $r$ phần. Ví dụ, các vectơ trong Bảng 1 biểu diễn một phân hoạch của $(26, 27, 31, 22)$ thành $9$ phần; các hoán vị $\alpha_1$, $\dots$, $\alpha_4$ xuất hiện trong bảng, và ta có $(\operatorname{ind}\alpha_1, \dots, \operatorname{ind}\alpha_4) = (15, 10, 10, 11)$; các phân hoạch lần lượt là

$$\begin{aligned}
26 - 15 &= (322111100), & 27 - 10 &= (332222210), \\
31 - 10 &= (544321110), & 22 - 11 &= (221111111).
\end{aligned}$$

Ngược lại, bất kỳ các hoán vị và phân hoạch nào như vậy cũng sẽ mang lại một đa phân hoạch của $(n_1, \dots, n_m)$. Nếu $r$ và $m$ nhỏ, sẽ rất hữu ích nếu xét $r!^{m-1}$ dãy gồm các phân hoạch một chiều này khi liệt kê hoặc lập luận về các đa phân hoạch, đặc biệt là trong trường hợp hai thành phần. [Phép dựng này là của Basil Gordon, *J. London Math. Soc.* **38** (1963), 459–464.]

Một bản tóm tắt tốt về các công trình ban đầu liên quan đến đa phân hoạch, bao gồm các nghiên cứu về các phân hoạch thành các phần phân biệt và/hoặc các phần dương ngặt, xuất hiện trong một bài báo của M. S. Cheema và T. S. Motzkin, *Proc. Symp. Pure Math.* **19** (Amer. Math. Soc., 1971), 39–70.

### BÀI TẬP (EXERCISES)

- **1.** [*20*] (G. Hutchinson.) Hãy chỉ ra rằng một sửa đổi đơn giản đối với Thuật toán H sẽ sinh tất cả các phân hoạch của $\{1, \dots, n\}$ thành *nhiều nhất* $r$ khối, khi biết $n$ và $r \ge 2$.

<!-- [Vol. 4A | Book Page 432 | PDF Page 449] -->
<a id="page-432"></a>

- **► 2.** [*22*] Khi các phân hoạch tập hợp được sử dụng trong thực tế, ta thường muốn liên kết các phần tử của mỗi khối lại với nhau. Do đó sẽ rất thuận tiện nếu có một mảng các liên kết $l_1 \dots l_n$ và một mảng các đầu danh sách (headers) $h_1 \dots h_t$ sao cho các phần tử của khối thứ $j$ của một phân hoạch $t$-khối là $i_1 > \cdots > i_k$, trong đó

$$i_1 = h_j, \quad i_2 = l_{i_1}, \quad \dots, \quad i_k = l_{i_{k-1}}, \quad\text{và}\quad l_{i_k} = 0.$$

Ví dụ, biểu diễn của $137|25|489|6$ sẽ có $t = 4$, $l_1 \dots l_9 = 001020348$, và $h_1 \dots h_4 = 7596$.
  Hãy thiết kế một biến thể của Thuật toán H sinh các phân hoạch sử dụng cách biểu diễn này.

- **3.** [*M23*] Phân hoạch thứ một triệu của $\{1, \dots, 12\}$ được sinh bởi Thuật toán H là gì?
- **► 4.** [*21*] Nếu $x_1 \dots x_n$ là một xâu bất kỳ, gọi $\rho(x_1 \dots x_n)$ là xâu tăng trưởng hạn chế tương ứng với quan hệ tương đương $j \equiv k \iff x_j = x_k$. Hãy phân loại từng từ tiếng Anh gồm năm chữ cái trong Stanford GraphBase bằng cách áp dụng hàm $\rho$ này; ví dụ, $\rho(\text{\tt tooth}) = 01102$. Có bao nhiêu trong số $52$ phân hoạch tập hợp của năm phần tử có thể được biểu diễn bởi các từ tiếng Anh theo cách này? Từ phổ biến nhất thuộc mỗi loại là từ nào?
- **5.** [*22*] Hãy đoán các phần tử tiếp theo của hai dãy sau đây: (a) $0$, $1$, $1$, $1$, $12$, $12$, $12$, $12$, $12$, $12$, $100$, $121$, $122$, $123$, $123$, $\dots$; (b) $0$, $1$, $12$, $100$, $112$, $121$, $122$, $123$, $\dots$.
- **► 6.** [*25*] Hãy đề xuất một thuật toán để sinh tất cả các phân hoạch của $\{1, \dots, n\}$ trong đó có đúng $c_1$ khối có kích thước $1$, $c_2$ khối có kích thước $2$, v.v.
- **7.** [*M20*] Có bao nhiêu hoán vị $a_1 \dots a_n$ của $\{1, \dots, n\}$ có tính chất là $a_{k-1} > a_k > a_j$ kéo theo $j > k$?
- **8.** [*20*] Hãy đề xuất một cách để sinh tất cả các hoán vị của $\{1, \dots, n\}$ có đúng $m$ cực tiểu từ trái sang phải.
- **9.** [*M20*] Có bao nhiêu xâu tăng trưởng hạn chế $a_1 \dots a_n$ chứa đúng $k_j$ lần xuất hiện của $j$, khi biết các số nguyên $k_0$, $k_1$, $\dots$, $k_{n-1}$?
- **10.** [*25*] Một *cây bán nhãn* (semilabeled tree) là một cây có hướng trong đó các lá được gán nhãn bằng các số nguyên $\{1, \dots, k\}$, nhưng các nút khác không được gán nhãn. Như vậy có $15$ cây bán nhãn với $5$ đỉnh:

![15 semilabeled trees with 5 vertices](../../assets/vol4a/ex_07_2_1_5_10_semilabeled_trees.png)

Hãy tìm một tương ứng một-một giữa các phân hoạch của $\{1, \dots, n\}$ và các cây bán nhãn có $n + 1$ đỉnh.

- **► 11.** [*28*] Chúng ta đã nhận xét trong Mục 7.2.1.2 rằng bài toán nổi tiếng $\text{\tt send} + \text{\tt more} = \text{\tt money}$ của Dudeney là một bài toán số học chữ (alphametic) "thuần túy", tức là một alphametic có nghiệm duy nhất. Câu đố của ông tương ứng với một phân hoạch tập hợp trên $13$ vị trí chữ số, mà đối với nó xâu tăng trưởng hạn chế $\rho(\text{\tt sendmoremoney})$ là $0123456145217$; và ta có thể tự hỏi ông đã phải may mắn đến mức nào mới nghĩ ra được một cấu trúc như vậy. Có bao nhiêu xâu tăng trưởng hạn chế có độ dài $13$ xác định các alphametic thuần túy có dạng $a_1 a_2 a_3 a_4 + a_5 a_6 a_7 a_8 = a_9 a_{10} a_{11} a_{12} a_{13}$?
- **12.** [*M31*] (*Dàn phân hoạch.*) Nếu $\Pi$ và $\Pi'$ là các phân hoạch của cùng một tập hợp, ta viết $\Pi \preceq \Pi'$ nếu $x \equiv y\ (\text{modulo }\Pi)$ bất cứ khi nào $x \equiv y\ (\text{modulo }\Pi')$. Nói cách khác, $\Pi \preceq \Pi'$ có nghĩa là $\Pi'$ là một "làm mịn" (refinement) của $\Pi$, thu được bằng cách phân hoạch không hoặc nhiều khối của $\Pi$; và $\Pi$ là một "làm thô" (crudification) hay *hợp nhất* (coalescence) của $\Pi'$, thu được bằng cách gộp không hoặc nhiều khối lại với nhau. Thứ tự bộ phận này dễ dàng được thấy là một dàn (lattice), với

<!-- [Vol. 4A | Book Page 433 | PDF Page 450] -->
<a id="page-433"></a>

$\Pi \lor \Pi'$ là làm mịn chung lớn nhất của $\Pi$ và $\Pi'$, và với $\Pi \land \Pi'$ là hợp nhất chung nhỏ nhất của chúng. Ví dụ, dàn các phân hoạch của $\{1, 2, 3, 4\}$ là

![The lattice of partitions of {1, 2, 3, 4}](../../assets/vol4a/ex_07_2_1_5_12_partition_lattice.png)

nếu ta biểu diễn các phân hoạch bằng các xâu tăng trưởng hạn chế $a_1 a_2 a_3 a_4$; các đường đi đi lên trong sơ đồ này đưa mỗi phân hoạch tới các làm mịn của nó. Các phân hoạch có $t$ khối xuất hiện ở mức thứ $t$ tính từ dưới lên, và các hậu duệ của chúng tạo thành dàn phân hoạch của $\{1, \dots, t\}$.
  - a) Giải thích cách tính $\Pi \lor \Pi'$, khi biết $a_1 \dots a_n$ và $a'_1 \dots a'_n$.
  - b) Giải thích cách tính $\Pi \land \Pi'$, khi biết $a_1 \dots a_n$ và $a'_1 \dots a'_n$.
  - c) Khi nào thì $\Pi'$ phủ $\Pi$ trong dàn này? (Xem bài tập 7.2.1.4–55.)
  - d) Nếu $\Pi$ có $t$ khối có kích thước $s_1$, $\dots$, $s_t$, nó phủ bao nhiêu phân hoạch?
  - e) Nếu $\Pi$ có $t$ khối có kích thước $s_1$, $\dots$, $s_t$, có bao nhiêu phân hoạch phủ nó?
  - f) Đúng hay sai: Nếu $\Pi \lor \Pi'$ phủ $\Pi$, thì $\Pi'$ phủ $\Pi \land \Pi'$.
  - g) Đúng hay sai: Nếu $\Pi'$ phủ $\Pi \land \Pi'$, thì $\Pi \lor \Pi'$ phủ $\Pi$.
  - h) Gọi $b(\Pi)$ là số khối của $\Pi$. Chứng minh rằng

$$b(\Pi) + b(\Pi') \le b(\Pi \lor \Pi') + b(\Pi \land \Pi').$$

- **13.** [*M28*] (Stephen C. Milne, 1977.) Nếu $A$ là một tập hợp các phân hoạch của $\{1, \dots, n\}$, *bóng* (shadow) của nó $\partial A$ là tập hợp tất cả các phân hoạch $\Pi'$ sao cho $\Pi$ phủ $\Pi'$ với một $\Pi \in A$ nào đó. (Chúng ta đã xét khái niệm tương tự cho dàn các tập con trong 7.2.1.3–(54).)
  Gọi $\Pi_1$, $\Pi_2$, $\dots$ là các phân hoạch của $\{1, \dots, n\}$ thành $t$ khối, theo thứ tự từ điển của các xâu tăng trưởng hạn chế của chúng; và gọi $\Pi'_1$, $\Pi'_2$, $\dots$ là các phân hoạch $(t - 1)$-khối, cũng theo thứ tự từ điển. Chứng minh rằng tồn tại một hàm $f_{nt}(N)$ sao cho

$$\partial\{\Pi_1, \dots, \Pi_N\} = \{\Pi'_1, \dots, \Pi'_{f_{nt}(N)}\} \qquad \text{với } 0 \le N \le \left\{ \begin{matrix} n \\ t \end{matrix} \right\}.$$

*Gợi ý:* Sơ đồ trong bài tập 12 chỉ ra rằng $\bigl(f_{43}(0), \dots, f_{43}(6)\bigr) = (0, 3, 5, 7, 7, 7, 7)$.

- **14.** [*23*] Hãy thiết kế một thuật toán để sinh các phân hoạch tập hợp theo thứ tự mã Gray giống như (7).
- **15.** [*M21*] Phân hoạch cuối cùng được sinh bởi thuật toán của bài tập 14 là gì?
- **16.** [*16*] Danh sách (11) là $A_{35}$ của Ruskey; vậy $A'_{35}$ là gì?
- **17.** [*26*] Cài đặt mã Gray của Ruskey (8) cho tất cả các phân hoạch $m$-khối của $\{1, \dots, n\}$.
- **18.** [*M46*] Với những giá trị nào của $n$ thì có thể sinh tất cả các xâu tăng trưởng hạn chế $a_1 \dots a_n$ sao cho một $a_j$ nào đó thay đổi một lượng $\pm 1$ ở mỗi bước?
- **19.** [*28*] Chứng minh rằng có một mã Gray cho các xâu tăng trưởng hạn chế trong đó, ở mỗi bước, một $a_j$ nào đó thay đổi một lượng $\pm 1$ hoặc $\pm 2$, khi (a) ta muốn sinh tất cả $\varpi_n$ xâu $a_1 \dots a_n$; hoặc (b) ta chỉ muốn sinh $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ trường hợp với $\max(a_1, \dots, a_n) = m - 1$.

<!-- [Vol. 4A | Book Page 434 | PDF Page 451] -->
<a id="page-434"></a>

- **20.** [*17*] Nếu $\Pi$ là một phân hoạch của $\{1, \dots, n\}$, liên hợp của nó $\Pi^T$ được định nghĩa bởi quy tắc

$$j \equiv k \quad (\text{modulo }\Pi^T) \qquad\Longleftrightarrow\qquad n + 1 - j \equiv n + 1 - k \quad (\text{modulo }\Pi).$$

Giả sử $\Pi$ có xâu tăng trưởng hạn chế $001010202013$; xâu tăng trưởng hạn chế của $\Pi^T$ là gì?

- **21.** [*M27*] Có bao nhiêu phân hoạch của $\{1, \dots, n\}$ là tự liên hợp?
- **22.** [*M23*] Nếu $X$ là một biến ngẫu nhiên với một phân phối cho trước, giá trị kỳ vọng của $X^n$ được gọi là *mômen* (moment) bậc $n$ của phân phối đó. Mômen bậc $n$ là gì khi $X$ là (a) một biến ngẫu nhiên Poisson với kỳ vọng $1$ (Công thức 3.4.1–(40))? (b) số điểm bất động của một hoán vị ngẫu nhiên của $\{1, \dots, m\}$, khi $m \ge n$ (Công thức 1.3.3–(27))?
- **23.** [*HM30*] Nếu $f(x) = \sum a_k x^k$ là một đa thức, hãy để $f(\varpi)$ viết tắt cho $\sum a_k \varpi_k$.
  - a) Chứng minh công thức ký hiệu $f(\varpi + 1) = \varpi f(\varpi)$. (Ví dụ, nếu $f(x)$ là đa thức $x^2$, công thức này phát biểu rằng $\varpi_2 + 2\varpi_1 + \varpi_0 = \varpi_3$.)
  - b) Tương tự, chứng minh rằng $f(\varpi + k) = \varpi^{\underline{k}} f(\varpi)$ với mọi số nguyên dương $k$.
  - c) Nếu $p$ là số nguyên tố, chứng minh rằng $\varpi_{n+p} \equiv \varpi_n + \varpi_{n+1}\ (\text{modulo }p)$. *Gợi ý:* Trước hết hãy chỉ ra rằng $x^{\underline{p}} \equiv x^p - x$.
  - d) Hệ quả là $\varpi_{n+N} \equiv \varpi_n\ (\text{modulo }p)$ khi $N = p^{p-1} + p^{p-2} + \cdots + p + 1$.
- **24.** [*HM35*] Tiếp tục bài tập trước, hãy chứng minh rằng các số Bell thỏa mãn quy luật tuần hoàn $\varpi_{n + p^{e-1}N} \equiv \varpi_n\ (\text{modulo }p^e)$, nếu $p$ là một số nguyên tố lẻ. *Gợi ý:* Hãy chỉ ra rằng

$$x^{\underline{p^e}} \equiv g_e(x) + 1 \quad\bigl(\text{modulo } p^e,\, p^{e-1}g_1(x),\, \dots,\, \text{và } pg_{e-1}(x)\bigr), \quad\text{trong đó } g_j(x) = (x^p - x - 1)^{p^j}.$$

- **25.** [*M27*] Chứng minh rằng $\varpi_n / \varpi_{n-1} \le \varpi_{n+1} / \varpi_n \le \varpi_n / \varpi_{n-1} + 1$.
- **► 26.** [*M22*] Theo các phương trình truy hồi (13), các số $\varpi_{nk}$ trong tam giác Peirce đếm các đường đi từ $\textcircled{\scriptsize $nk$}$ tới $\textcircled{\scriptsize $11$}$ trong đồ thị có hướng vô hạn

![Infinite directed graph for Peirce's triangle](../../assets/vol4a/ex_07_2_1_5_26_peirce_digraph.png)

Hãy giải thích tại sao mỗi đường đi từ $\textcircled{\scriptsize $n1$}$ tới $\textcircled{\scriptsize $11$}$ lại tương ứng với một phân hoạch của $\{1, \dots, n\}$.

- **► 27.** [*M35*] Một "vòng bảng Young dao động" (vacillating tableau loop) cấp $n$ là một dãy các phân hoạch số nguyên $\lambda_k = a_{k1} a_{k2} a_{k3}\dots$ với $a_{k1} \ge a_{k2} \ge a_{k3} \ge \cdots$ cho $0 \le k \le 2n$, sao cho $\lambda_0 = \lambda_{2n} = e_0$ và $\lambda_k = \lambda_{k-1} + (-1)^k e_{t_k}$ với $1 \le k \le 2n$ và với một $t_k$ nào đó thỏa mãn $0 \le t_k \le n$; ở đây $e_t$ ký hiệu vectơ đơn vị $0^{t-1} 1 0^{n-t}$ khi $0 < t \le n$, và $e_0$ gồm toàn các số không.
  - a) Liệt kê tất cả các vòng bảng Young dao động cấp $4$. [*Gợi ý:* Có tất cả $15$ vòng.]
  - b) Chứng minh rằng có đúng $\varpi_{nk}$ vòng bảng Young dao động cấp $n$ có $t_{2k-1} = 0$.
- **► 28.** [*M25*] (*Các đa thức quân xe tổng quát.*) Xét một cách sắp xếp gồm $a_1 + \cdots + a_m$ ô vuông thành các hàng và các cột, trong đó hàng $k$ chứa các ô ở các cột $1$, $\dots$, $a_k$. Đặt không hoặc nhiều "quân xe" (rooks) vào các ô, với nhiều nhất một quân xe trên mỗi hàng và nhiều nhất một quân xe trên mỗi cột. Một ô trống được gọi là "tự do" (free) nếu không có quân xe nào ở bên phải nó và không có quân xe nào ở bên dưới nó. Ví dụ, Hình 56 hiển thị hai cách đặt như vậy, một cách với bốn quân xe trên các hàng có độ dài $(3, 1, 4, 1, 5, 9, 2, 6, 5)$, và một cách khác với chín quân xe trên một bàn cờ vuông $9 \times 9$. Các quân xe được biểu thị bằng các hình tròn đặc; các hình tròn rỗng đã được đặt ở phía trên và

<!-- [Vol. 4A | Book Page 435 | PDF Page 452] -->
<a id="page-435"></a>

phía bên trái của mỗi quân xe, nhờ đó để lại các ô tự do hoàn toàn trống.

![Fig. 56. Rook placements and free cells.](../../assets/vol4a/fig_07_56_rook_placements.png)

**Hình 56.** Các cách đặt quân xe và các ô tự do.

  Gọi $R(a_1, \dots, a_m)$ là đa thức theo $x$ và $y$ thu được bằng cách lấy tổng $x^r y^f$ trên tất cả các cách đặt quân xe hợp lệ, trong đó $r$ là số quân xe và $f$ là số ô tự do; ví dụ, cách đặt ở bên trái trong Hình 56 đóng góp $x^4 y^{17}$ vào đa thức $R(3, 1, 4, 1, 5, 9, 2, 6, 5)$.
  - a) Chứng minh rằng ta có $R(a_1, \dots, a_m) = R(a_1, \dots, a_{j-1}, a_{j+1}, a_j, a_{j+2}, \dots, a_m)$; nói cách khác, thứ tự của độ dài các hàng là không quan trọng, và ta có thể giả sử rằng $a_1 \ge \cdots \ge a_m$ như trong một hình dạng bảng Young giống 7.2.1.4–(13).
  - b) Nếu $a_1 \ge \cdots \ge a_m$ và nếu $b_1 \dots b_n = (a_1 \dots a_m)^T$ là phân hoạch liên hợp, hãy chứng minh rằng $R(a_1, \dots, a_m) = R(b_1, \dots, b_n)$.
  - c) Tìm một hệ thức truy hồi để tính $R(a_1, \dots, a_m)$ và sử dụng nó để tính $R(3, 2, 1)$.
  - d) Tổng quát hóa tam giác Peirce (12) bằng cách đổi quy tắc cộng (13) thành

$$\varpi_{nk}(x, y) = x\varpi_{(n-1)k}(x, y) + y\varpi_{n(k+1)}(x, y), \qquad 1 \le k < n.$$

    Như vậy $\varpi_{21}(x, y) = x + y$, $\varpi_{32}(x, y) = x + xy + y^2$, $\varpi_{31}(x, y) = x^2 + 2xy + xy^2 + y^3$, v.v. Chứng minh rằng đại lượng thu được $\varpi_{nk}(x, y)$ là đa thức quân xe $R(a_1, \dots, a_{n-1})$ trong đó $a_j = n - j - [j < k]$.
  - e) Đa thức $\varpi_{n1}(x, y)$ trong phần (d) có thể được coi là một số Bell tổng quát $\varpi_n(x, y)$, biểu diễn các đường đi từ $\textcircled{\scriptsize $n1$}$ tới $\textcircled{\scriptsize $11$}$ trong đồ thị có hướng của bài tập 26 có một số lượng cho trước các "bước $x$" đi về hướng đông bắc và một số lượng cho trước các "bước $y$" đi về hướng đông. Chứng minh rằng

$$\varpi_n(x, y) = \sum_{a_1 \dots a_n} x^{n - 1 - \max(a_1, \dots, a_n)} y^{a_1 + \cdots + a_n}$$

    lấy tổng trên tất cả các xâu tăng trưởng hạn chế $a_1 \dots a_n$ có độ dài $n$.

- **29.** [*M26*] Tiếp tục bài tập trước, đặt $R_r(a_1, \dots, a_m) = [x^r]\,R(a_1, \dots, a_m)$ là đa thức theo $y$ liệt kê các ô tự do khi $r$ quân xe được đặt.
  - a) Chỉ ra rằng số cách đặt $n$ quân xe trên một bàn cờ $n \times n$, để lại $f$ ô tự do, bằng số hoán vị của $\{1, \dots, n\}$ có $f$ nghịch thế. Như vậy, theo Công thức 5.1.1–(8) và bài tập 5.1.2–16, ta có

$$R_n(\overbrace{n, \dots, n}^n) = n!_y = \prod_{k=1}^n (1 + y + \cdots + y^{k-1}).$$

  - b) $R_r(\overbrace{n, \dots, n}^m)$, hàm sinh cho $r$ quân xe trên một bàn cờ $m \times n$, là gì?
  - c) Nếu $a_1 \ge \cdots \ge a_m \ge 0$ và $t$ là một số nguyên không âm, hãy chứng minh công thức tổng quát

$$\prod_{j=1}^m \frac{1 - y^{a_j + j - m + t}}{1 - y} = \sum_{k=0}^m \frac{t!_y}{(t - k)!_y} R_{m-k}(a_1, \dots, a_m).$$

<!-- [Vol. 4A | Book Page 436 | PDF Page 453] -->
<a id="page-436"></a>

    [*Ghi chú:* Đại lượng $t!_y / (t - k)!_y = \prod_{j=0}^{k-1} \bigl((1 - y^{t-j})/(1 - y)\bigr)$ bằng không khi $k > t \ge 0$. Như vậy, chẳng hạn, khi $t = 0$ vế phải rút gọn về $R_m(a_1, \dots, a_m)$. Ta có thể tính $R_m$, $R_{m-1}$, $\dots$, $R_0$ bằng cách lần lượt đặt $t = 0$, $1$, $\dots$, $m$.]
  - d) Nếu $a_1 \ge a_2 \ge \cdots \ge a_m \ge 0$ và $a'_1 \ge a'_2 \ge \cdots \ge a'_m \ge 0$, hãy chỉ ra rằng ta có $R(a_1, a_2 \dots, a_m) = R(a'_1, a'_2, \dots, a'_m)$ khi và chỉ khi các đa tập hợp liên kết $\{a_1 + 1, a_2 + 2, \dots, a_m + m\}$ và $\{a'_1 + 1, a'_2 + 2, \dots, a'_m + m\}$ là giống nhau.

- **30.** [*HM30*] Số Stirling tổng quát $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$ được định nghĩa bởi hệ thức truy hồi

$$\left\{ \begin{matrix} n + 1 \\ m \end{matrix} \right\}_q = (1 + q + \cdots + q^{m-1}) \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_q + \left\{ \begin{matrix} n \\ m - 1 \end{matrix} \right\}_q; \qquad \left\{ \begin{matrix} 0 \\ m \end{matrix} \right\}_q = \delta_{m0}.$$

Như vậy $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$ là một đa thức theo $q$; và $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_1$ là số Stirling thông thường $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$, bởi vì nó thỏa mãn hệ thức truy hồi trong Công thức 1.2.6–(46).
  - a) Chứng minh rằng số Bell tổng quát $\varpi_n(x, y) = R(n - 1, \dots, 1)$ của bài tập 28(e) có dạng tường minh

$$\varpi_n(x, y) = \sum_{m=0}^n x^{n-m} y^{\binom{m}{2}} \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_y.$$

  - b) Chỉ ra rằng các số Stirling tổng quát cũng tuân theo hệ thức truy hồi

$$q^m \left\{ \begin{matrix} n + 1 \\ m + 1 \end{matrix} \right\}_q = q^n \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_q + \binom{n}{1} q^{n-1} \left\{ \begin{matrix} n - 1 \\ m \end{matrix} \right\}_q + \cdots = \sum_k \binom{n}{k} q^k \left\{ \begin{matrix} k \\ m \end{matrix} \right\}_q.$$

  - c) Tìm các hàm sinh cho $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$, tổng quát hóa 1.2.9–(23) và 1.2.9–(28).

- **31.** [*HM23*] Tổng quát hóa (15), hãy chỉ ra rằng các phần tử của tam giác Peirce có một hàm sinh đơn giản, nếu ta tính tổng

$$\sum_{n, k} \varpi_{nk} \frac{w^{n-k}}{(n - k)!} \frac{z^{k-1}}{(k - 1)!}.$$

- **32.** [*M22*] Gọi $\delta_n$ là số lượng các xâu tăng trưởng hạn chế $a_1 \dots a_n$ có tổng $a_1 + \cdots + a_n$ chẵn trừ đi số lượng các xâu có tổng $a_1 + \cdots + a_n$ lẻ. Chứng minh rằng

$$\delta_n = (1, 0, -1, -1, 0, 1) \qquad \text{khi} \qquad n \bmod 6 = (1, 2, 3, 4, 5, 0).$$

*Gợi ý:* Xem bài tập 28(e).

- **33.** [*M21*] Có bao nhiêu phân hoạch của $\{1, 2, \dots, n\}$ có $1 \not\equiv 2$, $2 \not\equiv 3$, $\dots$, $k - 1 \not\equiv k$?
- **34.** [*14*] Nhiều thể thơ liên quan đến *các cấu trúc vần* (rhyme schemes), vốn là các phân hoạch của các dòng trong một khổ thơ với tính chất là $j \equiv k$ khi và chỉ khi dòng $j$ gieo vần với dòng $k$. Ví dụ, một bài thơ "limerick" nhìn chung là một bài thơ 5 dòng với những ràng buộc nhịp điệu nhất định và với một cấu trúc vần được mô tả bởi xâu tăng trưởng hạn chế $00110$.
  Những cấu trúc vần nào đã được sử dụng trong các bài thơ *sonnet* cổ điển của (a) Guittone d'Arezzo (khoảng 1270)? (b) Petrarch (khoảng 1350)? (c) Spenser (1595)? (d) Shakespeare (1609)? (e) Elizabeth Barrett Browning (1850)?
- **35.** [*M21*] Gọi $\varpi'_n$ là số lượng các cấu trúc cho các bài thơ $n$-dòng "được gieo vần hoàn toàn", theo nghĩa là mọi dòng đều gieo vần với ít nhất một dòng khác. Như vậy ta có $\langle \varpi'_0, \varpi'_1, \varpi'_2, \dots \rangle = \langle 1, 0, 1, 1, 4, 11, 41, \dots \rangle$. Hãy đưa ra một chứng minh tổ hợp cho sự kiện $\varpi'_n + \varpi'_{n+1} = \varpi_n$.
- **36.** [*M22*] Tiếp tục bài tập 35, hàm sinh $\sum_n \varpi'_n z^n / n!$ là gì?

<!-- [Vol. 4A | Book Page 437 | PDF Page 454] -->
<a id="page-437"></a>

- **37.** [*M18*] Alexander Pushkin đã áp dụng một cấu trúc tinh vi trong tiểu thuyết bằng thơ *Eugene Onegin* (1833) của mình, dựa không chỉ trên các vần "nam" (masculine rhymes) trong đó âm của các âm tiết cuối mang trọng âm khớp với nhau (pain–gain, form–warm, pun–fun, bucks–crux), mà còn trên các vần "nữ" (feminine rhymes) trong đó một hoặc hai âm tiết không mang trọng âm cũng tham gia vào (humor–tumor, tetrameter–pentameter, lecture–conjecture, iguana–piranha). Mỗi khổ thơ của *Eugene Onegin* là một bài sonnet với cấu trúc nghiêm ngặt $01012233455477$, trong đó vần là nữ hay nam tùy theo chữ số là chẵn hay lẻ. Một số dịch giả hiện đại của cuốn tiểu thuyết của Pushkin cũng đã thành công trong việc giữ nguyên cấu trúc đó trong tiếng Anh và tiếng Đức.

> *How do I justify this stanza? / These feminine rhymes? My wrinkled muse?*
> *This whole passe extravaganza? / How can I (careless of time) use*
> *The dusty bread molds of Onegin / In the brave bakery of Reagan?*
> *The loaves will surely fail to rise / Or else go stale before my eyes.*
> *The truth is, I can't justify it. / But as no shroud of critical terms*
> *Can save my corpse from boring worms, / I may as well have fun and try it.*
> *If it works, good; and if not, well, / A theory won't postpone its knell.*
> — VIKRAM SETH, *The Golden Gate* (1986)

  Một bài thơ 14 dòng có thể có bất kỳ cấu trúc nào trong số $\varpi'_{14} = 24{,}011{,}157$ cấu trúc vần hoàn toàn, theo bài tập 35. Nhưng có bao nhiêu cấu trúc khả dĩ nếu ta được phép chỉ định, đối với mỗi khối, xem vần của nó là vần nữ hay vần nam?

- **► 38.** [*M30*] Gọi $\sigma_k$ là hoán vị vòng quanh $(1, 2, \dots, k)$. Mục đích của bài tập này là nghiên cứu các dãy $k_1 k_2 \dots k_n$, được gọi là *các $\sigma$-chu trình* ($\sigma$-cycles), mà đối với chúng $\sigma_{k_1}\sigma_{k_2}\dots\sigma_{k_n}$ là hoán vị đồng nhất. Ví dụ, khi $n = 4$ có đúng $15$ $\sigma$-chu trình, đó là

$$1111,\ 1122,\ 1212,\ 1221,\ 1333,\ 2112,\ 2121,\ 2211,\ 2222,\ 2323,\ 3133,\ 3232,\ 3313,\ 3331,\ 4444.$$

  - a) Tìm một tương ứng một-một giữa các phân hoạch của $\{1, 2, \dots, n\}$ và các $\sigma$-chu trình có độ dài $n$.
  - b) Có bao nhiêu $\sigma$-chu trình có độ dài $n$ thỏa mãn $1 \le k_1, \dots, k_n \le m$, khi biết $m$ và $n$?
  - c) Có bao nhiêu $\sigma$-chu trình có độ dài $n$ thỏa mãn $k_i = j$, khi biết $i$, $j$, và $n$?
  - d) Có bao nhiêu $\sigma$-chu trình có độ dài $n$ thỏa mãn $k_1, \dots, k_n \ge 2$?
  - e) Có bao nhiêu phân hoạch của $\{1, \dots, n\}$ có $1 \not\equiv 2$, $2 \not\equiv 3$, $\dots$, $n - 1 \not\equiv n$, và $n \not\equiv 1$?

- **39.** [*HM16*] Tính $\int_0^\infty e^{-t^{p+1}} t^q\,dt$ khi $p$ và $q$ là các số nguyên không âm. *Gợi ý:* Xem bài tập 1.2.5–20.
- **40.** [*HM20*] Giả sử phương pháp điểm yên ngựa được sử dụng để ước lượng $[z^{n-1}]\,e^{cz}$. Cách suy diễn (21) từ (19) trong văn bản chính xử lý trường hợp $c = 1$; cách suy diễn đó cần thay đổi như thế nào nếu $c$ là một hằng số dương tùy ý?
- **41.** [*HM21*] Giải bài tập trước khi $c = -1$.
- **42.** [*HM23*] Sử dụng phương pháp điểm yên ngựa để ước lượng $[z^{n-1}]\,e^{z^2}$ với sai số tương đối $O(1/n^2)$.
- **43.** [*HM22*] Hãy biện minh cho việc thay thế tích phân trong (23) bằng (25).
- **44.** [*HM22*] Giải thích cách tính $b_1$, $b_2$, $\dots$ trong (26) từ $a_2$, $a_3$, $\dots$ trong (25).
- **► 45.** [*HM23*] Chỉ ra rằng, ngoài (26), ta còn có khai triển

$$\varpi_n = \frac{e^{e^\xi - 1} n!}{\xi^n \sqrt{2\pi n(\xi + 1)}} \left(1 + \frac{b'_1}{n} + \frac{b'_2}{n^2} + \cdots + \frac{b'_m}{n^m} + O\!\left(\frac{1}{n^{m+1}}\right)\right),$$

trong đó $b'_1 = -(2\xi^4 + 9\xi^3 + 16\xi^2 + 6\xi + 2)/\bigl(24(\xi + 1)^3\bigr)$.

<!-- [Vol. 4A | Book Page 438 | PDF Page 455] -->
<a id="page-438"></a>

- **46.** [*HM25*] Ước lượng giá trị của $\varpi_{nk}$ trong tam giác Peirce khi $n \to \infty$.
- **47.** [*M21*] Phân tích thời gian chạy của Thuật toán H.
- **48.** [*HM25*] Nếu $n$ không phải là một số nguyên, tích phân trong (23) có thể được lấy trên một chu tuyến Hankel để định nghĩa một số Bell tổng quát $\varpi_x$ cho mọi số thực $x > 0$. Hãy chỉ ra rằng, giống như trong (16),

$$\varpi_x = \frac{1}{e}\sum_{k=0}^\infty \frac{k^x}{k!}.$$

- **► 49.** [*HM35*] Chứng minh rằng, với $n$ lớn, số $\xi$ được định nghĩa trong Công thức (24) bằng

$$\ln n - \ln\ln n + \sum_{j, k \ge 0} \left[ \begin{matrix} j + k \\ j + 1 \end{matrix} \right] \alpha^j \frac{\beta^k}{k!}, \qquad \alpha = -\frac{1}{\ln n}, \quad \beta = \frac{\ln\ln n}{\ln n}.$$

- **► 50.** [*HM21*] Nếu $\xi(n) e^{\xi(n)} = n$ và $\xi(n) > 0$, thì $\xi(n + k)$ liên hệ như thế nào với $\xi(n)$?
- **51.** [*HM27*] Sử dụng phương pháp điểm yên ngựa để ước lượng $t_n = n!\,[z^n]\,e^{z + z^2/2}$, số lượng *các phép đối hợp* (involutions) trên $n$ phần tử (còn gọi là các phân hoạch của $\{1, \dots, n\}$ thành các khối có kích thước $\le 2$).
- **52.** [*HM22*] *Các bán bất biến* (cumulants) của một phân phối xác suất được định nghĩa trong Công thức 1.2.10–(23). Các bán bất biến là gì, khi xác suất để một số nguyên ngẫu nhiên bằng $k$ là (a) $e^{1 - e^\xi} \varpi_k \xi^k / k!$? (b) $\sum_j \left\{\begin{smallmatrix} k \\ j \end{smallmatrix}\right\} e^{e^{-1} - 1 - j} / k!$?
- **► 53.** [*HM30*] Gọi $G(z) = \sum_{k=0}^\infty p_k z^k$ là hàm sinh cho một phân phối xác suất rời rạc, hội tụ với $|z| < 1 + \delta$; như vậy các hệ số $p_k$ là không âm, $G(1) = 1$, và kỳ vọng cùng phương sai lần lượt là $\mu = G'(1)$ và $\sigma^2 = G''(1) + G'(1) - G'(1)^2$. Nếu $X_1$, $\dots$, $X_n$ là các biến ngẫu nhiên độc lập có phân phối này, xác suất để $X_1 + \cdots + X_n = m$ là $[z^m]\,G(z)^n$, và ta thường muốn ước lượng xác suất này khi $m$ ở gần giá trị kỳ vọng $\mu n$.
  Giả sử rằng $p_0 \ne 0$ và không có số nguyên $d > 1$ nào là ước chung của tất cả các chỉ số $k$ có $p_k \ne 0$; giả thiết này có nghĩa là $m$ không phải thỏa mãn bất kỳ điều kiện đồng dư đặc biệt nào $\bmod d$ khi $n$ lớn. Chứng minh rằng

$$[z^{\mu n + r}]\,G(z)^n = \frac{e^{-r^2 / (2\sigma^2 n)}}{\sigma\sqrt{2\pi n}} + O\!\left(\frac{1}{n}\right) \qquad \text{khi } n \to \infty,$$

khi $\mu n + r$ là một số nguyên. *Gợi ý:* Lấy tích phân $G(z)^n / z^{\mu n + r}$ trên đường tròn $|z| = 1$.

- **54.** [*HM20*] Nếu $\alpha$ và $\beta$ được định nghĩa bởi (40), hãy chỉ ra rằng trung bình cộng và trung bình nhân của chúng lần lượt là $\frac{\alpha + \beta}{2} = s \coth s$ và $\sqrt{\alpha\beta} = s \operatorname{csch} s$, trong đó $s = \sigma/2$.
- **55.** [*HM20*] Hãy đề xuất một cách tốt để tính số $\beta$ cần thiết trong (43).
- **► 56.** [*HM26*] Đặt $g(z) = \alpha^{-1}\ln(e^z - 1) - \ln z$ và $\sigma = \alpha - \beta$ như trong (37).
  - a) Chứng minh rằng $(-\sigma)^{n+1} g^{(n+1)}(\sigma) = n! - \sum_{k=0}^n \left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle \alpha^k \beta^{n-k}$, trong đó các số Euler $\left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle$ được định nghĩa trong Mục 5.1.3.
  - b) Chứng minh rằng $\frac{\beta}{\alpha} n! < \sum_{k=0}^n \left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle \alpha^k \beta^{n-k} < n!$ với mọi $\sigma > 0$. *Gợi ý:* Xem bài tập 5.1.3–25.
  - c) Bây giờ hãy kiểm chứng bất đẳng thức (42).
- **57.** [*HM22*] Theo ký hiệu của (43), hãy chứng minh rằng (a) $n + 1 - m < 2N$; (b) $N < 2(n + 1 - m)$.
- **58.** [*HM31*] Hoàn tất chứng minh của (43) như sau.
  - a) Chỉ ra rằng với mọi $\sigma > 0$ tồn tại một số $\tau \ge 2\sigma$ sao cho $\tau$ là một bội số của $2\pi$ và $|e^{\sigma + it} - 1| / |\sigma + it|$ đơn điệu giảm với $0 \le t \le \tau$.
  - b) Chứng minh rằng $\int_{-\tau}^\tau \exp\bigl((n + 1)g(\sigma + it)\bigr)\,dt$ dẫn tới (43).
  - c) Chỉ ra rằng các tích phân tương ứng trên các đường thẳng $z = t \pm i\tau$ với $-n \le t \le \sigma$ và $z = -n \pm it$ với $-\tau \le t \le \tau$ là không đáng kể.

<!-- [Vol. 4A | Book Page 439 | PDF Page 456] -->
<a id="page-439"></a>

- **► 59.** [*HM23*] Công thức (43) dự đoán điều gì về giá trị xấp xỉ của $\left\{\begin{smallmatrix} n \\ n \end{smallmatrix}\right\}$?
- **60.** [*HM25*] (a) Chỉ ra rằng các tổng riêng trong đồng nhất thức

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{m^n}{m!} - \frac{(m - 1)^n}{1!\,(m - 1)!} + \frac{(m - 2)^n}{2!\,(m - 2)!} - \cdots + (-1)^m \frac{0^n}{m!\,0!}$$

luân phiên ước lượng quá cao và ước lượng quá thấp giá trị cuối cùng. (b) Kết luận rằng

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{m^n}{m!} \bigl(1 - O(n e^{-n^\epsilon})\bigr) \qquad \text{khi } m \le n^{1-\epsilon}.$$

  (c) Suy ra một kết quả tương tự từ (43).

- **61.** [*HM26*] Chứng minh rằng nếu $m = n - r$ trong đó $r \le n^\epsilon$ và $\epsilon \le n^{1/2}$, Công thức (43) mang lại

$$\left\{ \begin{matrix} n \\ n - r \end{matrix} \right\} = \frac{n^{2r}}{2^r r!} \left(1 + O(n^{2\epsilon - 1}) + O\!\left(\frac{1}{r}\right)\right).$$

- **62.** [*HM40*] Chứng minh một cách chặt chẽ rằng nếu $\xi e^\xi = n$, thì giá trị lớn nhất của $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ xảy ra hoặc khi $m = \lfloor e^\xi - 1 \rfloor$ hoặc khi $m = \lceil e^\xi - 1 \rceil$.
- **► 63.** [*M35*] (J. Pitman.) Chứng minh rằng có một cách sơ cấp để xác định vị trí của các số Stirling lớn nhất, và nhiều đại lượng tương tự, như sau: Giả sử $0 \le p_j \le 1$.
  - a) Đặt $f(z) = \bigl(1 + p_1(z - 1)\bigr)\dots\bigl(1 + p_n(z - 1)\bigr)$ và $a_k = [z^k]\,f(z)$; như vậy $a_k$ là xác suất xuất hiện $k$ mặt ngửa sau $n$ lần tung đồng xu độc lập với các xác suất tương ứng là $p_1$, $\dots$, $p_n$. Chứng minh rằng $a_{k-1} < a_k$ bất cứ khi nào $k \le \mu = p_1 + \cdots + p_n$, $a_k \ne 0$.
  - b) Tương tự, chứng minh rằng $a_{k+1} < a_k$ bất cứ khi nào $k \ge \mu$ và $a_k \ne 0$.
  - c) Nếu $f(x) = a_0 + a_1 x + \cdots + a_n x^n$ là bất kỳ đa thức khác không nào có các hệ số không âm và có $n$ nghiệm thực, hãy chứng minh rằng $a_{k-1} < a_k$ khi $k \le \mu$ và $a_{k+1} < a_k$ khi $k \ge \mu$, trong đó $\mu = f'(1)/f(1)$. Do đó nếu $a_m = \max(a_0, \dots, a_n)$ ta phải có hoặc $m = \lfloor\mu\rfloor$ hoặc $m = \lceil\mu\rceil$.
  - d) Dưới các giả thiết của (c), và với $a_j = 0$ khi $j < 0$ hoặc $j > n$, hãy chỉ ra rằng tồn tại các chỉ số $s \le t$, sao cho $a_{k+1} - a_k < a_k - a_{k-1}$ khi và chỉ khi $s \le k \le t$. (Như vậy, biểu đồ tần suất của dãy $(a_0, a_1, \dots, a_n)$ luôn có "hình quả chuông".)
  - e) Những kết quả này cho chúng ta biết điều gì về các số Stirling?
- **64.** [*HM21*] Chứng minh tỷ số xấp xỉ (50), sử dụng (30) và bài tập 50.
- **► 65.** [*HM22*] Phương sai của số lượng các khối có kích thước $k$ trong một phân hoạch ngẫu nhiên của $\{1, \dots, n\}$ là bao nhiêu?
- **66.** [*M46*] Phân hoạch nào của $n$ dẫn tới nhiều phân hoạch nhất của $\{1, \dots, n\}$?
- **67.** [*HM20*] Kỳ vọng và phương sai của $M$ trong phương pháp của Stam (53) là bao nhiêu?
- **68.** [*21*] Các biến $l$ và $b$ trong Thuật toán M có thể lớn tới mức nào, khi thuật toán đó đang sinh tất cả $p(n_1, \dots, n_m)$ phân hoạch của $\{n_1 \cdot 1, \dots, n_m \cdot m\}$?
- **► 69.** [*22*] Sửa đổi Thuật toán M sao cho nó chỉ tạo ra các phân hoạch thành nhiều nhất $r$ phần.
- **► 70.** [*M22*] Phân tích số lượng các phân hoạch $r$-khối khả dĩ trong các đa tập hợp $n$-phần tử (a) $\{0, \dots, 0, 1\}$; (b) $\{1, 2, \dots, n - 1, n - 1\}$. Tổng số, khi lấy tổng theo $r$, là bao nhiêu?
- **71.** [*M20*] Có bao nhiêu phân hoạch của $\{n_1 \cdot 1, \dots, n_m \cdot m\}$ có đúng $2$ phần?
- **72.** [*M26*] Liệu có thể tính $p(n, n)$ trong thời gian đa thức hay không?
- **► 73.** [*M32*] Liệu có thể tính $p(2, \dots, 2)$ trong thời gian đa thức khi có $n$ số $2$ hay không?
- **74.** [*M46*] Liệu có thể tính $p(n, \dots, n)$ trong thời gian đa thức khi có $n$ số $n$ hay không?
- **75.** [*HM41*] Tìm giá trị tiệm cận của $p(n, n)$.
- **76.** [*HM36*] Tìm giá trị tiệm cận của $p(2, \dots, 2)$ khi có $n$ số $2$.
- **77.** [*HM46*] Tìm giá trị tiệm cận của $p(n, \dots, n)$ khi có $n$ số $n$.

<!-- [Vol. 4A | Book Page 440 | PDF Page 457] -->
<a id="page-440"></a>

- **78.** [*20*] Phân hoạch nào của $(15, 10, 10, 11)$ dẫn tới các hoán vị $\alpha_1$, $\alpha_2$, $\alpha_3$, và $\alpha_4$ được hiển thị trong Bảng 1?
- **79.** [*22*] Một dãy $u_1$, $u_2$, $u_3$, $\dots$ được gọi là *phổ dụng* (universal) cho các phân hoạch của $\{1, \dots, n\}$ nếu các dãy con của nó $(u_{m+1}, u_{m+2}, \dots, u_{m+n})$ với $0 \le m < \varpi_n$ biểu diễn tất cả các phân hoạch tập hợp khả dĩ theo quy ước "$j \equiv k$ khi và chỉ khi $u_{m+j} = u_{m+k}$." Ví dụ, $(0, 0, 0, 1, 0, 2, 2)$ là một dãy phổ dụng cho các phân hoạch của $\{1, 2, 3\}$.
  Hãy viết một chương trình để tìm tất cả các dãy phổ dụng cho các phân hoạch của $\{1, 2, 3, 4\}$ với các tính chất (i) $u_1 = u_2 = u_3 = u_4 = 0$; (ii) dãy có sự tăng trưởng hạn chế; (iii) $0 \le u_j \le 3$; và (iv) $u_{16} = u_{17} = u_{18} = 0$ (do đó dãy về cơ bản là *xoay vòng*).
- **80.** [*M28*] Chứng minh rằng các chu trình phổ dụng cho các phân hoạch của $\{1, 2, \dots, n\}$ tồn tại theo nghĩa của bài tập trước bất cứ khi nào $n \ge 4$.
- **81.** [*29*] Hãy tìm một cách sắp xếp một bộ bài tây thông thường gồm $52$ lá sao cho trò ảo thuật sau đây có thể thực hiện được: Năm người chơi mỗi người kinh bài (áp dụng một phép hoán vị vòng quanh) bao nhiêu lần tùy thích. Sau đó mỗi người chơi lấy một lá bài từ trên cùng. Một nhà ảo thuật bảo họ nhìn vào lá bài của mình và lập thành các nhóm đồng chất, tập hợp cùng với những người khác có cùng chất bài: Tất cả những người có bài chuồn (clubs) tụ tập lại với nhau, tất cả những người có bài rô (diamonds) tạo thành một nhóm khác, v.v. (Tuy nhiên, lá J Bích được coi là một "quân phăng teo" (joker); người giữ nó, nếu có, phải đứng tách biệt một mình.)
  Quan sát các nhóm đồng chất đó, nhưng không được cho biết bất kỳ chất bài nào, nhà ảo thuật có thể gọi tên cả năm lá bài, nếu các lá bài đã được sắp xếp một cách thích hợp ngay từ đầu.
- **82.** [*22*] Có bao nhiêu cách để phân hoạch $15$ quân cờ đôminô sau đây, có thể xoay tùy ý, thành ba tập hợp mỗi tập hợp gồm năm quân có cùng tổng khi được coi như các phân số?

![15 dominoes equation](../../assets/vol4a/ex_07_2_1_5_82_dominoes.png)

> *Cũng giống như trong một cơ thể duy nhất có những cặp bộ phận riêng lẻ,*
> *được gọi bằng cùng một tên nhưng được phân biệt thành phải và trái,*
> *khi các bài diễn thuyết của tôi đưa ra tiền đề về khái niệm sự điên rồ,*
> *như một khía cạnh chung duy nhất của bản tính con người,*
> *bài diễn thuyết phân chia phần bên trái*
> *đã lặp đi lặp lại việc chia nhỏ nó thành những phần ngày càng nhỏ hơn.*
> — SOCRATES, *Phædrus* 266A (khoảng 370 TCN)
