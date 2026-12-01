<!-- [Vol. 3 | Book Page 11 | PDF Page 22] -->

# \*5.1. CÁC TÍNH CHẤT TỔ HỢP CỦA HOÁN VỊ

MỘT HOÁN VỊ của một tập hợp hữu hạn là một cách sắp xếp các phần tử của nó thành một hàng. Các hoán vị có tầm quan trọng đặc biệt trong việc nghiên cứu các thuật toán sắp xếp, vì chúng biểu diễn dữ liệu đầu vào chưa được sắp xếp. Để nghiên cứu hiệu quả của các phương pháp sắp xếp khác nhau, chúng ta sẽ muốn đếm được số lượng các hoán vị khiến cho một bước nhất định của một thủ tục sắp xếp phải thực thi một số lần nhất định.

Tất nhiên, chúng ta đã gặp các hoán vị thường xuyên trong các chương trước. Ví dụ, trong Mục 1.2.5 chúng ta đã thảo luận hai phương pháp lý thuyết cơ bản để xây dựng $n!$ hoán vị của $n$ đối tượng; trong Mục 1.3.3 chúng ta đã phân tích một số thuật toán xử lý cấu trúc chu trình và các tính chất nhân của các hoán vị; trong Mục 3.3.2 chúng ta đã nghiên cứu các "mạch tăng" ("runs up") và "mạch giảm" ("runs down") của chúng. Mục đích của mục hiện tại là nghiên cứu một số tính chất khác của các hoán vị, và xem xét trường hợp tổng quát khi các phần tử bằng nhau được phép xuất hiện. Trong quá trình nghiên cứu này, chúng ta sẽ học được rất nhiều điều về toán học tổ hợp.

Các tính chất của hoán vị đủ đẹp đẽ để tự thân chúng đã rất thú vị, và sẽ rất thuận tiện nếu phát triển chúng một cách có hệ thống tại một nơi thay vì rải rác tài liệu khắp chương này. Nhưng những độc giả không có thiên hướng toán học và những độc giả đang nóng lòng muốn đi ngay vào các kỹ thuật sắp xếp được khuyên nên chuyển thẳng sang Mục 5.2 ngay lập tức, vì mục hiện tại thực chất có rất ít mối liên hệ *trực tiếp* với việc sắp xếp.

## \*5.1.1. Nghịch thế

Cho $a_1 a_2 \dots a_n$ là một hoán vị của tập hợp $\{1, 2, \dots, n\}$. Nếu $i < j$ và $a_i > a_j$, thì cặp $(a_i, a_j)$ được gọi là một *nghịch thế* (*inversion*) của hoán vị; ví dụ, hoán vị $3\,1\,4\,2$ có ba nghịch thế: $(3, 1)$, $(3, 2)$, và $(4, 2)$. Mỗi nghịch thế là một cặp phần tử nằm sai thứ tự, vì vậy hoán vị duy nhất không có nghịch thế nào là hoán vị đã được sắp xếp $1\,2\dots n$. Mối liên hệ này với việc sắp xếp là lý do chính khiến chúng ta quan tâm nhiều đến các nghịch thế như vậy, mặc dù chúng ta đã từng sử dụng khái niệm này để phân tích một thuật toán cấp phát bộ nhớ động (xem bài tập 2.2.2–9).

Khái niệm nghịch thế đã được G. Cramer giới thiệu vào năm 1750 [*Intr. à l'Analyse des Lignes Courbes Algébriques* (Geneva: 1750), 657–659; xem Thomas Muir, *Theory of Determinants* **1** (1906), 11–14], liên quan đến quy tắc nổi tiếng của ông để giải các phương trình tuyến tính. Về bản chất, Cramer đã định nghĩa định thức của một ma trận $n \times n$ theo cách sau đây:

$$\det \begin{pmatrix} x_{11} & x_{12} & \dots & x_{1n} \\ \vdots & \vdots & & \vdots \\ x_{n1} & x_{n2} & \dots & x_{nn} \end{pmatrix} = \sum (-1)^{\operatorname{inv}(a_1 a_2 \dots a_n)} x_{1 a_1} x_{2 a_2} \dots x_{n a_n},$$

lấy tổng trên tất cả các hoán vị $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$, trong đó $\operatorname{inv}(a_1 a_2 \dots a_n)$ là số lượng nghịch thế của hoán vị đó.

*Bảng nghịch thế* (*inversion table*) $b_1 b_2 \dots b_n$ của hoán vị $a_1 a_2 \dots a_n$ thu được bằng cách đặt $b_j$ là số lượng các phần tử nằm ở bên trái của $j$ mà lớn hơn $j$.

<!-- [Vol. 3 | Book Page 12 | PDF Page 23] -->

Nói cách khác, $b_j$ là số lượng các nghịch thế có thành phần thứ hai là $j$. Chẳng hạn, từ đó suy ra rằng hoán vị

$$5\,9\,1\,8\,2\,6\,4\,7\,3 \tag{1}$$

có bảng nghịch thế là

$$2\,3\,6\,4\,0\,2\,2\,1\,0, \tag{2}$$

vì $5$ và $9$ nằm ở bên trái của $1$; $5, 9, 8$ nằm ở bên trái của $2$; v.v. Hoán vị này có tổng cộng $20$ nghịch thế. Theo định nghĩa, các số $b_j$ sẽ luôn thỏa mãn

$$0 \le b_1 \le n - 1, \quad 0 \le b_2 \le n - 2, \quad \dots, \quad 0 \le b_{n-1} \le 1, \quad b_n = 0. \tag{3}$$

Có lẽ sự kiện quan trọng nhất về các nghịch thế là nhận xét của Marshall Hall rằng *một bảng nghịch thế xác định duy nhất hoán vị tương ứng*. [Xem *Proc. Symp. Applied Math.* **6** (American Math. Society, 1956), 203.] Chúng ta có thể đi ngược từ bất kỳ bảng nghịch thế $b_1 b_2 \dots b_n$ nào thỏa mãn $(3)$ về lại hoán vị duy nhất tạo ra nó, bằng cách lần lượt xác định vị trí tương đối của các phần tử $n, n - 1, \dots, 1$ (theo đúng thứ tự này). Ví dụ, chúng ta có thể xây dựng hoán vị tương ứng với $(2)$ như sau: Viết số $9$ ra; sau đó đặt $8$ vào sau $9$, vì $b_8 = 1$. Tương tự, đặt $7$ vào sau cả $8$ và $9$, vì $b_7 = 2$. Tiếp theo, $6$ phải đi sau hai trong số các số đã được viết ra, bởi vì $b_6 = 2$; do đó kết quả từng phần cho đến lúc này là

$$9\,8\,6\,7.$$

Tiếp tục bằng cách đặt $5$ ở bên trái, vì $b_5 = 0$; đặt $4$ vào sau bốn số; và đặt $3$ vào sau sáu số (tức là ở tận cùng bên phải), thu được

$$5\,9\,8\,6\,4\,7\,3.$$

Việc chèn $2$ và $1$ theo cách tương tự sẽ mang lại $(1)$.

Sự tương ứng này rất quan trọng bởi vì chúng ta thường có thể chuyển dịch một bài toán được phát biểu theo ngôn ngữ của các hoán vị thành một bài toán tương đương được phát biểu theo ngôn ngữ của các bảng nghịch thế, và bài toán sau có thể dễ giải hơn. Ví dụ, hãy xét câu hỏi đơn giản nhất trong tất cả: Có thể có bao nhiêu hoán vị của $\{1, 2, \dots, n\}$? Câu trả lời phải là số lượng các bảng nghịch thế khả dĩ, và chúng dễ dàng được đếm vì có $n$ cách chọn cho $b_1$, độc lập với nó là $n - 1$ cách chọn cho $b_2$, $\dots$, $1$ cách chọn cho $b_n$, tạo thành tổng cộng $n(n - 1)\dots 1 = n!$ cách chọn. Các nghịch thế rất dễ đếm, bởi vì các số $b$ hoàn toàn độc lập với nhau, trong khi các số $a$ phải đôi một phân biệt.

Trong Mục 1.2.10, chúng ta đã phân tích số lượng các cực đại cục bộ xuất hiện khi một hoán vị được đọc từ phải sang trái; nói cách khác, chúng ta đã đếm xem có bao nhiêu phần tử lớn hơn tất cả các phần tử đứng sau chúng. (Chẳng hạn, các cực đại từ phải sang trái trong $(1)$ là $3$, $7$, $8$, và $9$.) Đây chính là số lượng các chỉ số $j$ sao cho $b_j$ đạt giá trị lớn nhất của nó là $n - j$. Vì $b_1$ sẽ bằng $n - 1$ với xác suất $1/n$, và (một cách độc lập) $b_2$ sẽ bằng $n - 2$ với xác suất $1/(n - 1)$, v.v., nên bằng cách xét các nghịch thế, rõ ràng là số lượng trung bình các cực đại từ phải sang trái

<!-- [Vol. 3 | Book Page 13 | PDF Page 24] -->

![Hình 1. Khối tám mặt cụt, biểu diễn sự thay đổi về số nghịch thế khi các phần tử kề nhau của một hoán vị được đổi chỗ cho nhau.](../../assets/vol3/fig_5_1_1_1.png)

**Hình 1.** Khối tám mặt cụt, biểu diễn sự thay đổi về số nghịch thế khi các phần tử kề nhau của một hoán vị được đổi chỗ cho nhau.

là

$$\frac{1}{n} + \frac{1}{n - 1} + \dots + \frac{1}{1} = H_n.$$

Hàm sinh tương ứng cũng dễ dàng được suy ra theo một cách tương tự.

Nếu chúng ta đổi chỗ hai phần tử *kề nhau* của một hoán vị, dễ thấy rằng tổng số nghịch thế sẽ tăng lên hoặc giảm đi một đơn vị. Hình 1 hiển thị 24 hoán vị của $\{1, 2, 3, 4\}$, với các đoạn thẳng nối các hoán vị khác nhau bởi một phép đổi chỗ hai phần tử kề nhau; việc đi theo bất kỳ đoạn thẳng nào hướng xuống dưới sẽ đảo ngược đúng một cặp mới. Do đó số lượng nghịch thế của một hoán vị $\pi$ chính là độ dài của một đường đi hướng xuống từ $1234$ đến $\pi$ trong Hình 1; tất cả các đường đi như vậy đều phải có cùng độ dài.

Nhân tiện, sơ đồ trong Hình 1 có thể được xem như một khối hình học ba chiều, "khối tám mặt cụt" ("truncated octahedron"), có 8 mặt lục giác và 6 mặt vuông. Đây là một trong những khối đa diện đều cổ điển được quy cho Archimedes (xem bài tập 10).

Độc giả không nên nhầm lẫn các nghịch thế (inversions) của một hoán vị với *nghịch đảo* (*inverse*) của một hoán vị. Hãy nhớ lại rằng chúng ta có thể viết một hoán vị dưới dạng hai dòng

$$\begin{pmatrix} 1 & 2 & 3 & \dots & n \\ a_1 & a_2 & a_3 & \dots & a_n \end{pmatrix}; \tag{4}$$

nghịch đảo $a'_1 a'_2 a'_3 \dots a'_n$ của hoán vị này là hoán vị thu được bằng cách đổi chỗ hai dòng rồi sau đó sắp xếp các cột theo thứ tự tăng dần

<!-- [Vol. 3 | Book Page 14 | PDF Page 25] -->

của dòng trên cùng mới:

$$\begin{pmatrix} a_1 & a_2 & a_3 & \dots & a_n \\ 1 & 2 & 3 & \dots & n \end{pmatrix} = \begin{pmatrix} 1 & 2 & 3 & \dots & n \\ a'_1 & a'_2 & a'_3 & \dots & a'_n \end{pmatrix}. \tag{5}$$

Ví dụ, nghịch đảo của $5\,9\,1\,8\,2\,6\,4\,7\,3$ là $3\,5\,9\,7\,1\,6\,8\,4\,2$, vì

$$\begin{pmatrix} 5 & 9 & 1 & 8 & 2 & 6 & 4 & 7 & 3 \\ 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \end{pmatrix} = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\ 3 & 5 & 9 & 7 & 1 & 6 & 8 & 4 & 2 \end{pmatrix}.$$

Một cách khác để định nghĩa hoán vị nghịch đảo là nói rằng $a'_j = k$ khi và chỉ khi $a_k = j$.

Nghịch đảo của một hoán vị đã được định nghĩa lần đầu tiên bởi H. A. Rothe [trong *Sammlung combinatorisch-analytischer Abhandlungen*, biên tập bởi K. F. Hindenburg, **2** (Leipzig: 1800), 263–305], người đã nhận thấy một mối liên hệ thú vị giữa hoán vị nghịch đảo và nghịch thế: *Nghịch đảo của một hoán vị có số lượng nghịch thế đúng bằng số lượng nghịch thế của chính hoán vị đó.* Phép chứng minh của Rothe cho sự kiện này không phải là phép chứng minh đơn giản nhất có thể, nhưng dù sao nó cũng rất bổ ích và khá đẹp mắt. Chúng ta dựng một bàn cờ $n \times n$ có một dấu chấm ở cột $j$ của hàng $i$ bất cứ khi nào $a_i = j$. Sau đó chúng ta đặt các dấu $\times$ vào tất cả các ô vuông có các dấu chấm nằm ở cả phía dưới (trong cùng một cột) lẫn phía bên phải của chúng (trong cùng một hàng). Ví dụ, sơ đồ cho $5\,9\,1\,8\,2\,6\,4\,7\,3$ là

![Sơ đồ của Rothe cho 5 9 1 8 2 6 4 7 3](../../assets/vol3/fig_5_1_1_rothe_diagram.png)

Số lượng các dấu $\times$ chính là số lượng nghịch thế, vì dễ thấy rằng $b_j$ là số lượng các dấu $\times$ trong cột $j$. Bây giờ nếu chúng ta chuyển vị sơ đồ này — đổi chỗ các hàng và các cột — chúng ta sẽ thu được sơ đồ tương ứng với nghịch đảo của hoán vị ban đầu. Do đó số lượng các dấu $\times$ (số lượng các nghịch thế) là như nhau trong cả hai trường hợp. Rothe đã sử dụng sự kiện này để chứng minh rằng định thức của một ma trận không thay đổi khi ma trận đó được chuyển vị.

Việc phân tích một số thuật toán sắp xếp liên quan đến việc biết có bao nhiêu hoán vị của $n$ phần tử có đúng $k$ nghịch thế. Ta hãy ký hiệu số lượng đó là $I_n(k)$; Bảng 1 liệt kê một vài giá trị đầu tiên của hàm này.

Bằng cách xét bảng nghịch thế $b_1 b_2 \dots b_n$, hiển nhiên ta có $I_n(0) = 1$, $I_n(1) = n - 1$, và có một tính chất đối xứng

$$I_n\left(\binom{n}{2} - k\right) = I_n(k). \tag{6}$$

<!-- [Vol. 3 | Book Page 15 | PDF Page 26] -->

**Bảng 1**  
CÁC HOÁN VỊ CÓ $k$ NGHỊCH THẾ

| $n$ | $I_n(0)$ | $I_n(1)$ | $I_n(2)$ | $I_n(3)$ | $I_n(4)$ | $I_n(5)$ | $I_n(6)$ | $I_n(7)$ | $I_n(8)$ | $I_n(9)$ | $I_n(10)$ | $I_n(11)$ |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 1 | 3 | 5 | 6 | 5 | 3 | 1 | 0 | 0 | 0 | 0 | 0 |
| 5 | 1 | 4 | 9 | 15 | 20 | 22 | 20 | 15 | 9 | 4 | 1 | 0 |
| 6 | 1 | 5 | 14 | 29 | 49 | 71 | 90 | 101 | 101 | 90 | 71 | 49 |

*(Ghi chú: Trong Bảng 1, một đường zíc-zắc bậc thang ngăn cách các mục $I_n(k)$ có $k < n$ ở bên trái với các mục có $k \ge n$ ở bên phải.)*

Hơn nữa, vì mỗi số $b$ có thể được chọn độc lập với các số khác, không khó để thấy rằng hàm sinh

$$G_n(z) = I_n(0) + I_n(1)z + I_n(2)z^2 + \dots \tag{7}$$

thỏa mãn $G_n(z) = (1 + z + \dots + z^{n-1}) G_{n-1}(z)$; do đó nó có dạng tương đối đơn giản đã được O. Rodriguez nhận thấy [*J. de Math.* **4** (1839), 236–240]:

$$(1 + z + \dots + z^{n-1}) \dots (1 + z)(1) = (1 - z^n) \dots (1 - z^2)(1 - z) / (1 - z)^n. \tag{8}$$

Từ hàm sinh này, chúng ta có thể dễ dàng mở rộng Bảng 1, và chúng ta có thể kiểm chứng rằng các số nằm bên dưới đường zíc-zắc trong bảng đó thỏa mãn

$$I_n(k) = I_n(k - 1) + I_{n-1}(k), \qquad \text{với} \quad k < n. \tag{9}$$

(Hệ thức này *không* đúng ở *phía trên* đường zíc-zắc.) Một lập luận phức tạp hơn (xem bài tập 14) chỉ ra rằng, trên thực tế, chúng ta có các công thức

$$\begin{aligned}
I_n(2) &= \binom{n}{2} - 1, && n \ge 2; \\
I_n(3) &= \binom{n + 1}{3} - \binom{n}{1}, && n \ge 3; \\
I_n(4) &= \binom{n + 2}{4} - \binom{n + 1}{2}, && n \ge 4; \\
I_n(5) &= \binom{n + 3}{5} - \binom{n + 2}{3} + 1, && n \ge 5;
\end{aligned}$$

tổng quát, công thức cho $I_n(k)$ chứa khoảng $1.6\sqrt{k}$ số hạng:

$$\begin{aligned}
I_n(k) &= \binom{n + k - 2}{k} - \binom{n + k - 3}{k - 2} + \binom{n + k - 6}{k - 5} + \binom{n + k - 8}{k - 7} - \dots \\
&\quad + (-1)^j \left( \binom{n + k - u_j - 1}{k - u_j} + \binom{n + k - u_j - j - 1}{k - u_j - j} \right) + \dots, \quad n \ge k,
\end{aligned} \tag{10}$$

trong đó $u_j = (3j^2 - j)/2$ là một số được gọi là "số ngũ giác" ("pentagonal number").

Nếu ta chia $G_n(z)$ cho $n!$, ta sẽ thu được hàm sinh $g_n(z)$ cho phân phối xác suất của số lượng nghịch thế trong một hoán vị ngẫu nhiên

<!-- [Vol. 3 | Book Page 16 | PDF Page 27] -->

của $n$ phần tử. Đây là tích

$$g_n(z) = h_1(z) h_2(z) \dots h_n(z), \tag{11}$$

trong đó $h_k(z) = (1 + z + \dots + z^{k-1})/k$ là hàm sinh cho phân phối đều của một số nguyên không âm ngẫu nhiên nhỏ hơn $k$. Từ đó suy ra rằng

$$\begin{aligned}
\operatorname{mean}(g_n) &= \operatorname{mean}(h_1) + \operatorname{mean}(h_2) + \dots + \operatorname{mean}(h_n) \\
&= 0 + \frac{1}{2} + \dots + \frac{n - 1}{2} = \frac{n(n - 1)}{4}; \tag{12} \\
\operatorname{var}(g_n) &= \operatorname{var}(h_1) + \operatorname{var}(h_2) + \dots + \operatorname{var}(h_n) \\
&= 0 + \frac{1}{4} + \dots + \frac{n^2 - 1}{12} = \frac{n(2n + 5)(n - 1)}{72}. \tag{13}
\end{aligned}$$

Vì vậy số lượng nghịch thế trung bình là khá lớn, khoảng $\frac{1}{4}n^2$; độ lệch chuẩn cũng khá lớn, khoảng $\frac{1}{6}n^{3/2}$.

Một khám phá đáng kinh ngạc về phân phối của các nghịch thế đã được thực hiện bởi P. A. MacMahon [*Amer. J. Math.* **35** (1913), 281–322]. Ta hãy định nghĩa *chỉ số* (*index*) của hoán vị $a_1 a_2 \dots a_n$ là tổng của tất cả các chỉ số dưới $j$ sao cho $a_j > a_{j+1}$, $1 \le j < n$. Ví dụ, chỉ số của $5\,9\,1\,8\,2\,6\,4\,7\,3$ là $2 + 4 + 6 + 8 = 20$. Thật trùng hợp là chỉ số lại bằng đúng số lượng nghịch thế trong trường hợp này. Nếu chúng ta liệt kê 24 hoán vị của $\{1, 2, 3, 4\}$, cụ thể là

| Hoán vị | Chỉ số | Số nghịch thế | Hoán vị | Chỉ số | Số nghịch thế |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $1\ 2\ 3\ 4$ | 0 | 0 | $3 \mid 1\ 2\ 4$ | 1 | 2 |
| $1\ 2\ 4 \mid 3$ | 3 | 1 | $3 \mid 1\ 4 \mid 2$ | 4 | 3 |
| $1\ 3 \mid 2\ 4$ | 2 | 1 | $3 \mid 2 \mid 1\ 4$ | 3 | 3 |
| $1\ 3\ 4 \mid 2$ | 3 | 2 | $3 \mid 2\ 4 \mid 1$ | 4 | 4 |
| $1\ 4 \mid 2\ 3$ | 2 | 2 | $3\ 4 \mid 1\ 2$ | 2 | 4 |
| $1\ 4 \mid 3 \mid 2$ | 5 | 3 | $3\ 4 \mid 2 \mid 1$ | 5 | 5 |
| $2 \mid 1\ 3\ 4$ | 1 | 1 | $4 \mid 1\ 2\ 3$ | 1 | 3 |
| $2 \mid 1\ 4 \mid 3$ | 4 | 2 | $4 \mid 1\ 3 \mid 2$ | 4 | 4 |
| $2\ 3 \mid 1\ 4$ | 2 | 2 | $4 \mid 2 \mid 1\ 3$ | 3 | 4 |
| $2\ 3\ 4 \mid 1$ | 3 | 3 | $4 \mid 2\ 3 \mid 1$ | 4 | 5 |
| $2\ 4 \mid 1\ 3$ | 2 | 3 | $4 \mid 3 \mid 1\ 2$ | 3 | 5 |
| $2\ 4 \mid 3 \mid 1$ | 5 | 4 | $4 \mid 3 \mid 2 \mid 1$ | 6 | 6 |

chúng ta thấy rằng *số lượng các hoán vị có một chỉ số cho trước, $k$, bằng đúng số lượng các hoán vị có $k$ nghịch thế.*

Thoạt nhìn sự kiện này có vẻ gần như hiển nhiên, nhưng khi xem xét kỹ hơn thì nó lại trở nên vô cùng bí ẩn. MacMahon đã đưa ra một phép chứng minh gián tiếp đầy tài tình, như sau: Gọi $\operatorname{ind}(a_1 a_2 \dots a_n)$ là chỉ số của hoán vị $a_1 a_2 \dots a_n$, và đặt

$$H_n(z) = \sum z^{\operatorname{ind}(a_1 a_2 \dots a_n)} \tag{14}$$

là hàm sinh tương ứng; tổng trong $(14)$ được lấy trên tất cả các hoán vị của $\{1, 2, \dots, n\}$. Chúng ta muốn chỉ ra rằng $H_n(z) = G_n(z)$. Vì mục đích này, chúng ta sẽ

<!-- [Vol. 3 | Book Page 17 | PDF Page 28] -->

định nghĩa một sự tương ứng một-một giữa một bên là các bộ $n$ phần tử tùy ý $(q_1, q_2, \dots, q_n)$ gồm các số nguyên không âm, và bên kia là các cặp có thứ tự gồm các bộ $n$ phần tử

$$((a_1 a_2 \dots a_n), (p_1, p_2, \dots, p_n)),$$

trong đó $a_1 a_2 \dots a_n$ là một hoán vị của các chỉ số $\{1, 2, \dots, n\}$ và $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$. Sự tương ứng này sẽ thỏa mãn điều kiện

$$q_1 + q_2 + \dots + q_n = \operatorname{ind}(a_1, a_2, \dots, a_n) + (p_1 + p_2 + \dots + p_n). \tag{15}$$

Hàm sinh $\sum z^{q_1 + q_2 + \dots + q_n}$, lấy tổng trên tất cả các bộ $n$ phần tử gồm các số nguyên không âm $(q_1, q_2, \dots, q_n)$, là $Q_n(z) = 1/(1 - z)^n$; và hàm sinh $\sum z^{p_1 + p_2 + \dots + p_n}$, lấy tổng trên tất cả các bộ $n$ phần tử gồm các số nguyên $(p_1, p_2, \dots, p_n)$ sao cho $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$, là

$$P_n(z) = 1 / (1 - z)(1 - z^2) \dots (1 - z^n), \tag{16}$$

như được chỉ ra trong bài tập 15. Xét theo $(15)$, sự tương ứng một-một mà chúng ta sắp thiết lập sẽ chứng minh rằng $Q_n(z) = H_n(z) P_n(z)$, nghĩa là,

$$H_n(z) = Q_n(z) / P_n(z). \tag{17}$$

Nhưng $Q_n(z) / P_n(z)$ chính là $G_n(z)$, theo $(8)$.

Sự tương ứng mong muốn được định nghĩa bởi một thủ tục sắp xếp đơn giản: Bất kỳ bộ $n$ phần tử $(q_1, q_2, \dots, q_n)$ nào cũng có thể được sắp xếp lại theo thứ tự không tăng $q_{a_1} \ge q_{a_2} \ge \dots \ge q_{a_n}$ một cách *ổn định*, trong đó $a_1 a_2 \dots a_n$ là một hoán vị sao cho $q_{a_j} = q_{a_{j+1}}$ kéo theo $a_j < a_{j+1}$. Chúng ta đặt $(p_1, p_2, \dots, p_n) = (q_{a_1}, q_{a_2}, \dots, q_{a_n})$ rồi sau đó, với $1 \le j < n$, trừ đi $1$ khỏi mỗi số $p_1, \dots, p_j$ ứng với mỗi chỉ số $j$ sao cho $a_j > a_{j+1}$. Chúng ta vẫn có $p_1 \ge p_2 \ge \dots \ge p_n$, bởi vì $p_j$ đã lớn hơn thực sự so với $p_{j+1}$ bất cứ khi nào $a_j > a_{j+1}$. Cặp kết quả $((a_1, a_2, \dots, a_n), (p_1, p_2, \dots, p_n))$ thỏa mãn $(15)$, bởi vì tổng lượng giảm đi của các số $p$ chính là $\operatorname{ind}(a_1 a_2 \dots a_n)$. Ví dụ, nếu $n = 9$ và $(q_1, \dots, q_9) = (3, 1, 4, 1, 5, 9, 2, 6, 5)$, ta tìm được $a_1 \dots a_9 = 6\,8\,5\,9\,3\,1\,7\,2\,4$ và $(p_1, \dots, p_9) = (5, 2, 2, 2, 2, 2, 1, 1, 1)$.

Ngược lại, chúng ta có thể dễ dàng quay trở lại $(q_1, q_2, \dots, q_n)$ khi biết $a_1 a_2 \dots a_n$ và $(p_1, p_2, \dots, p_n)$. (Xem bài tập 17.) Như vậy sự tương ứng mong muốn đã được thiết lập, và định lý về chỉ số của MacMahon đã được chứng minh.

D. Foata và M. P. Schützenberger đã khám phá ra một sự mở rộng đáng ngạc nhiên của định lý MacMahon, khoảng 65 năm sau công bố ban đầu của MacMahon: *Số lượng các hoán vị của $n$ phần tử có $k$ nghịch thế và chỉ số $l$ bằng đúng số lượng các hoán vị có $l$ nghịch thế và chỉ số $k$.* Trên thực tế, Foata và Schützenberger đã tìm ra một sự tương ứng một-một đơn giản giữa các hoán vị thuộc loại thứ nhất và các hoán vị thuộc loại thứ hai (xem bài tập 25).

### BÀI TẬP

- **1.** $[10]$ Bảng nghịch thế của hoán vị $2\,7\,1\,8\,4\,5\,9\,3\,6$ là gì? Hoán vị nào có bảng nghịch thế là $5\,0\,1\,2\,1\,2\,0\,0$?

- **2.** $[M20]$ Trong bài toán Josephus cổ điển (bài tập 1.3.2–22), $n$ người ban đầu được xếp thành một vòng tròn; người thứ $m$ bị xử tử, vòng tròn khép lại, và cứ mỗi người thứ $m$ lại liên tục bị loại bỏ cho đến khi tất cả đều chết. Thứ tự xử tử thu được là một hoán vị

<!-- [Vol. 3 | Book Page 18 | PDF Page 29] -->

  của $\{1, 2, \dots, n\}$. Ví dụ, khi $n = 8$ và $m = 4$, thứ tự là $5\,4\,6\,1\,3\,8\,7\,2$; bảng nghịch thế tương ứng với hoán vị này là $3\,6\,3\,1\,0\,0\,1\,0$.

  Hãy đưa ra một hệ thức truy hồi đơn giản cho các phần tử $b_1 b_2 \dots b_n$ của bảng nghịch thế trong bài toán Josephus tổng quát cho $n$ người, khi cứ mỗi người thứ $m$ bị xử tử.

- **3.** $[18]$ Nếu hoán vị $a_1 a_2 \dots a_n$ tương ứng với bảng nghịch thế $b_1 b_2 \dots b_n$, thì hoán vị $\bar{a}_1 \bar{a}_2 \dots \bar{a}_n$ tương ứng với bảng nghịch thế

$$(n - 1 - b_1)(n - 2 - b_2) \dots (0 - b_n)$$

  là gì?

- ► **4.** $[20]$ Hãy thiết kế một thuật toán phù hợp để cài đặt trên máy tính nhằm xây dựng hoán vị $a_1 a_2 \dots a_n$ tương ứng với một bảng nghịch thế cho trước $b_1 b_2 \dots b_n$ thỏa mãn $(3)$. [*Gợi ý:* Hãy xét một kỹ thuật bộ nhớ liên kết.]

- **5.** $[35]$ Thuật toán của bài tập 4 đòi hỏi thời gian thực thi tỷ lệ xấp xỉ với $n + b_1 + \dots + b_n$ trên các máy tính điển hình, và con số này trung bình là $\Theta(n^2)$. Có tồn tại thuật toán nào mà thời gian chạy trong trường hợp xấu nhất tốt hơn đáng kể so với bậc $n^2$ hay không?

- ► **6.** $[26]$ Hãy thiết kế một thuật toán tính bảng nghịch thế $b_1 b_2 \dots b_n$ tương ứng với một hoán vị cho trước $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$, trong đó thời gian chạy về cơ bản tỷ lệ với $n \log n$ trên các máy tính điển hình.

- **7.** $[20]$ Có thể định nghĩa một vài loại bảng nghịch thế khác, tương ứng với một hoán vị cho trước $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$, bên cạnh bảng cụ thể $b_1 b_2 \dots b_n$ được định nghĩa trong văn bản; trong bài tập này chúng ta sẽ xét ba loại bảng nghịch thế khác nảy sinh trong các ứng dụng.

  Gọi $c_j$ là số lượng các nghịch thế có thành phần *thứ nhất* là $j$, tức là số lượng các phần tử nằm ở *bên phải* của $j$ mà nhỏ hơn $j$. [Tương ứng với $(1)$, ta có bảng $0\,0\,0\,1\,4\,2\,1\,5\,7$; rõ ràng $0 \le c_j < j$.] Đặt $B_j = b_{a_j}$ và $C_j = c_{a_j}$.

  Hãy chỉ ra rằng $0 \le B_j < j$ và $0 \le C_j \le n - j$, với $1 \le j \le n$; hơn nữa hãy chỉ ra rằng hoán vị $a_1 a_2 \dots a_n$ có thể được xác định duy nhất khi biết một trong các bảng $c_1 c_2 \dots c_n$ hoặc $B_1 B_2 \dots B_n$ hoặc $C_1 C_2 \dots C_n$.

- **8.** $[M24]$ Tiếp tục ký hiệu của bài tập 7, gọi $a'_1 a'_2 \dots a'_n$ là nghịch đảo của hoán vị $a_1 a_2 \dots a_n$, và gọi các bảng nghịch thế tương ứng là $b'_1 b'_2 \dots b'_n$, $c'_1 c'_2 \dots c'_n$, $B'_1 B'_2 \dots B'_n$, và $C'_1 C'_2 \dots C'_n$. Hãy tìm nhiều hệ thức thú vị nhất có thể giữa các số $a_j$, $b_j$, $c_j$, $B_j$, $C_j$, $a'_j$, $b'_j$, $c'_j$, $B'_j$, $C'_j$.

- ► **9.** $[M21]$ Chứng minh rằng, theo ký hiệu của bài tập 7, hoán vị $a_1 a_2 \dots a_n$ là một phép đối hợp (involution — tức là nghịch đảo của chính nó) khi và chỉ khi $b_j = C_j$ với $1 \le j \le n$.

- **10.** $[HM20]$ Xét Hình 1 như một khối đa diện trong không gian ba chiều. Đường kính của khối tám mặt cụt (khoảng cách giữa đỉnh $1234$ và đỉnh $4321$) là bao nhiêu, nếu tất cả các cạnh của nó đều có độ dài đơn vị?

- **11.** $[M25]$ Nếu $\pi = a_1 a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$, đặt

$$E(\pi) = \{ (a_i, a_j) \mid i < j,\, a_i > a_j \}$$

  là tập hợp các nghịch thế của nó, và đặt

$$\bar{E}(\pi) = \{ (a_i, a_j) \mid i > j,\, a_i > a_j \}$$

  là các phi-nghịch thế.
  - **a)** Chứng minh rằng $E(\pi)$ và $\bar{E}(\pi)$ có tính bắc cầu. (Một tập hợp $S$ gồm các cặp có thứ tự được gọi là *bắc cầu* nếu $(a, c)$ thuộc $S$ bất cứ khi nào cả $(a, b)$ và $(b, c)$ đều thuộc $S$.)

<!-- [Vol. 3 | Book Page 19 | PDF Page 30] -->

  - **b)** Ngược lại, cho $E$ là một tập con có tính bắc cầu bất kỳ của $T = \{ (x, y) \mid 1 \le y < x \le n \}$ mà phần bù của nó $\bar{E} = T \setminus E$ cũng có tính bắc cầu. Chứng minh rằng tồn tại một hoán vị $\pi$ sao cho $E(\pi) = E$.

- **12.** $[M28]$ Tiếp tục ký hiệu của bài tập trước, chứng minh rằng nếu $\pi_1$ và $\pi_2$ là các hoán vị và nếu $E$ là tập hợp bắc cầu nhỏ nhất chứa $E(\pi_1) \cup E(\pi_2)$, thì $\bar{E}$ có tính bắc cầu. [Do đó, nếu ta nói $\pi_1$ nằm "phía trên" $\pi_2$ bất cứ khi nào $E(\pi_1) \subseteq E(\pi_2)$, thì một *dàn* (*lattice*) các hoán vị được xác định; có một hoán vị "thấp nhất" duy nhất nằm "phía trên" hai hoán vị cho trước. Hình 1 là sơ đồ dàn khi $n = 4$.]

- **13.** $[M23]$ Người ta đã biết rõ rằng một nửa số hạng trong khai triển của một định thức mang dấu cộng, và một nửa mang dấu trừ. Nói cách khác, có số lượng bằng nhau các hoán vị có số nghịch thế *chẵn* và số nghịch thế *lẻ*, khi $n \ge 2$. Hãy chỉ ra rằng, một cách tổng quát, số lượng các hoán vị có số nghịch thế đồng dư với $t$ modulo $m$ là $n!/m$, bất kể số nguyên $t$ là gì, bất cứ khi nào $n \ge m$.

- **14.** $[M24]$ (F. Franklin.) Một *phân hoạch* (*partition*) của $n$ thành $k$ phần phân biệt là một biểu diễn $n = p_1 + p_2 + \dots + p_k$, trong đó $p_1 > p_2 > \dots > p_k > 0$. Ví dụ, các phân hoạch của $7$ thành các phần phân biệt là $7$, $6 + 1$, $5 + 2$, $4 + 3$, $4 + 2 + 1$. Gọi $f_k(n)$ là số lượng các phân hoạch của $n$ thành $k$ phần phân biệt; hãy chứng minh rằng $\sum_k (-1)^k f_k(n) = 0$, trừ khi $n$ có dạng $(3j^2 \pm j)/2$, với một số nguyên không âm $j$ nào đó; trong trường hợp sau thì tổng bằng $(-1)^j$. Ví dụ, khi $n = 7$ tổng là $-1 + 3 - 1 = 1$, và $7 = (3 \cdot 2^2 + 2)/2$. [*Gợi ý:* Biểu diễn một phân hoạch dưới dạng một mảng các dấu chấm, đặt $p_i$ dấu chấm ở hàng thứ $i$, với $1 \le i \le k$. Tìm chỉ số $j$ nhỏ nhất sao cho $p_{j+1} < p_j - 1$, và khoanh tròn các dấu chấm ở ngoài cùng bên phải trong $j$ hàng đầu tiên. Nếu $j < p_k$, $j$ dấu chấm này thường có thể được lấy ra, xoay nghiêng $45^\circ$, và đặt làm một hàng thứ $(k+1)$ mới. Mặt khác, nếu $j \ge p_k$, hàng thứ $k$ gồm các dấu chấm thường có thể được lấy ra, xoay nghiêng $45^\circ$, và đặt vào bên phải của các dấu chấm được khoanh tròn. (Xem Hình 2.) Quá trình này ghép cặp các phân hoạch có số hàng lẻ với các phân hoạch có số hàng chẵn trong hầu hết các trường hợp, nên chỉ những phân hoạch không được ghép cặp mới cần phải xét trong tổng.]

![Hình 2. Sự tương ứng của Franklin giữa các phân hoạch có các phần phân biệt.](../../assets/vol3/fig_5_1_1_2.png)

**Hình 2.** Sự tương ứng của Franklin giữa các phân hoạch có các phần phân biệt.

  *Ghi chú:* Như một hệ quả, chúng ta thu được công thức của Euler

$$\begin{aligned}
(1 - z)(1 - z^2)(1 - z^3) \dots &= 1 - z - z^2 + z^5 + z^7 - z^{12} - z^{15} + \dots \\
&= \sum_{-\infty < j < \infty} (-1)^j z^{(3j^2 + j)/2}.
\end{aligned}$$

  Hàm sinh cho các phân hoạch thông thường (mà các phần của chúng không nhất thiết phân biệt) là $\sum p(n) z^n = 1 / (1 - z)(1 - z^2)(1 - z^3)\dots$; do đó ta thu được một hệ thức truy hồi không hiển nhiên cho các số phân hoạch,

$$p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \dots\,.$$

<!-- [Vol. 3 | Book Page 20 | PDF Page 31] -->

- **15.** $[M23]$ Chứng minh rằng $(16)$ là hàm sinh cho các phân hoạch thành nhiều nhất là $n$ phần; nghĩa là, chứng minh rằng hệ số của $z^m$ trong $1 / (1 - z)(1 - z^2)\dots(1 - z^n)$ là số cách viết $m = p_1 + p_2 + \dots + p_n$ với $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$. [*Gợi ý:* Vẽ các dấu chấm như trong bài tập 14, chỉ ra rằng có một sự tương ứng một-một giữa các bộ $n$ phần tử $(p_1, p_2, \dots, p_n)$ sao cho $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$ và các dãy $(P_1, P_2, P_3, \dots)$ sao cho $n \ge P_1 \ge P_2 \ge P_3 \ge \dots \ge 0$, với tính chất là $p_1 + p_2 + \dots + p_n = P_1 + P_2 + P_3 + \dots$. Nói cách khác, các phân hoạch thành nhiều nhất $n$ phần tương ứng với các phân hoạch thành các phần không vượt quá $n$.]

- **16.** $[M25]$ (L. Euler.) Hãy chứng minh các đồng nhất thức sau đây bằng cách diễn giải cả hai vế của các phương trình theo ngôn ngữ của các phân hoạch:

$$\begin{aligned}
\prod_{k \ge 0} \frac{1}{(1 - q^k z)} &= \frac{1}{(1 - z)(1 - qz)(1 - q^2 z)\dots} \\
&= 1 + \frac{z}{1 - q} + \frac{z^2}{(1 - q)(1 - q^2)} + \dots = \sum_{n \ge 0} z^n \bigg/ \prod_{1 \le k \le n} (1 - q^k). \\[6pt]
\prod_{k \ge 0} (1 + q^k z) &= (1 + z)(1 + qz)(1 + q^2 z)\dots \\
&= 1 + \frac{z}{1 - q} + \frac{z^2 q}{(1 - q)(1 - q^2)} + \dots = \sum_{n \ge 0} z^n q^{n(n-1)/2} \bigg/ \prod_{1 \le k \le n} (1 - q^k).
\end{aligned}$$

- **17.** $[20]$ Trong sự tương ứng của MacMahon được định nghĩa ở cuối mục này, 24 bộ bốn $(q_1, q_2, q_3, q_4)$ mà tại đó $(p_1, p_2, p_3, p_4) = (0, 0, 0, 0)$ là những bộ nào?

- **18.** $[M30]$ (T. Hibbard, *CACM* **6** (1963), 210.) Cho $n > 0$, và giả sử rằng một dãy gồm $2^n$ số nguyên $n$-bit $X_0, \dots, X_{2^n - 1}$ đã được sinh ngẫu nhiên, trong đó mỗi bit của mỗi số bằng $1$ một cách độc lập với xác suất $p$. Xét dãy $X_0 \oplus 0$, $X_1 \oplus 1$, $\dots$, $X_{2^n - 1} \oplus (2^n - 1)$, trong đó $\oplus$ ký hiệu phép toán "hoặc loại trừ" (XOR) trên các biểu diễn nhị phân. Như vậy nếu $p = 0$, dãy là $0, 1, \dots, 2^n - 1$, và nếu $p = 1$ thì nó là $2^n - 1, \dots, 1, 0$; và khi $p = \frac{1}{2}$, mỗi phần tử của dãy là một số nguyên ngẫu nhiên nằm giữa $0$ và $2^n - 1$. Với $p$ tổng quát, đây là một cách hữu ích để sinh một dãy các số nguyên ngẫu nhiên có số lượng nghịch thế bị thiên lệch, mặc dù phân phối của các phần tử của dãy xét trên tổng thể là đều theo nghĩa mỗi số nguyên $n$-bit đều có cùng phân phối. Số lượng nghịch thế trung bình trong một dãy như vậy là bao nhiêu, tính như một hàm của xác suất $p$?

- **19.** $[M28]$ (C. Meyer.) Khi $m$ nguyên tố cùng nhau với $n$, ta biết rằng dãy $(m \bmod n)(2m \bmod n) \dots ((n - 1)m \bmod n)$ là một hoán vị của $\{1, 2, \dots, n - 1\}$. Hãy chỉ ra rằng số lượng nghịch thế của hoán vị này có thể được biểu diễn theo các tổng Dedekind (xem Mục 3.3.3).

- **20.** $[M43]$ Đồng nhất thức nổi tiếng sau đây của Jacobi [*Fundamenta Nova Theoriæ Functionum Ellipticarum* (1829), §64] là cơ sở của nhiều mối liên hệ đáng chú ý liên quan đến các hàm elliptic:

$$\begin{aligned}
\prod_{k \ge 1} (1 - u^k v^{k-1})(1 - u^{k-1} v^k)(1 - u^k v^k) \\
&= (1 - u)(1 - v)(1 - uv)(1 - u^2 v)(1 - u v^2)(1 - u^2 v^2)\dots \\
&= 1 - (u + v) + (u^3 v + u v^3) - (u^6 v^3 + u^3 v^6) + \dots \\
&= \sum_{-\infty < j < +\infty} (-1)^j u^{\binom{j}{2}} v^{\binom{j+1}{2}}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 21 | PDF Page 32] -->

  Ví dụ, nếu ta đặt $u = z$, $v = z^2$, ta thu được công thức của Euler ở bài tập 14. Nếu ta đặt $z = \sqrt{u/v}$, $q = \sqrt{uv}$, ta thu được

$$\prod_{k \ge 1} (1 - q^{2k-1} z)(1 - q^{2k-1} z^{-1})(1 - q^{2k}) = \sum_{-\infty < n < \infty} (-1)^n z^n q^{n^2}.$$

  Có tồn tại một phép chứng minh tổ hợp cho đồng nhất thức của Jacobi, tương tự như phép chứng minh của Franklin cho trường hợp đặc biệt trong bài tập 14 hay không? (Như vậy ta muốn xét các "phân hoạch phức"

$$m + ni = (p_1 + q_1 i) + (p_2 + q_2 i) + \dots + (p_k + q_k i)$$

  trong đó các $p_j + q_j i$ là các số phức khác không phân biệt, $p_j$ và $q_j$ là các số nguyên không âm với $|p_j - q_j| \le 1$. Đồng nhất thức của Jacobi nói rằng số lượng các biểu diễn như vậy với $k$ chẵn bằng số lượng biểu diễn với $k$ lẻ, ngoại trừ khi $m$ và $n$ là hai số tam giác liên tiếp.) Các phân hoạch phức còn có những tính chất đáng chú ý nào khác?

- ► **21.** $[M25]$ (G. D. Knott.) Hãy chỉ ra rằng hoán vị $a_1 \dots a_n$ có thể thu được bằng một ngăn xếp, theo nghĩa của bài tập 2.2.1–5 hoặc 2.3.1–6, khi và chỉ khi $C_j \le C_{j+1} + 1$ với $1 \le j < n$ theo ký hiệu của bài tập 7.

- **22.** $[M26]$ Cho trước một hoán vị $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$, gọi $h_j$ là số lượng các chỉ số $i < j$ sao cho $a_i \in \{a_j + 1, a_j + 2, \dots, a_{j+1}\}$. (Nếu $a_{j+1} < a_j$, các phần tử của tập hợp này "cuộn vòng" từ $n$ sang $1$. Khi $j = n$ ta sử dụng tập hợp $\{a_n + 1, a_n + 2, \dots, n\}$.) Ví dụ, hoán vị $5\,9\,1\,8\,2\,6\,4\,7\,3$ dẫn đến $h_1 \dots h_9 = 0\,0\,1\,2\,1\,4\,2\,4\,6$.
  - **a)** Chứng minh rằng $a_1 a_2 \dots a_n$ có thể được khôi phục lại từ các số $h_1 h_2 \dots h_n$.
  - **b)** Chứng minh rằng $h_1 + h_2 + \dots + h_n$ là chỉ số của $a_1 a_2 \dots a_n$.

- ► **23.** $[M27]$ (*Cò quay Nga.*) Một nhóm gồm $n$ tử tù yêu thích lý thuyết xác suất hơn lý thuyết số có thể chọn cách tự sát bằng cách ngồi thành một vòng tròn và sửa đổi phương pháp của Josephus (bài tập 2) như sau: Người tù thứ nhất cầm một khẩu súng và chĩa vào đầu mình; với xác suất $p$ anh ta chết và rời khỏi vòng tròn. Sau đó người thứ hai cầm lấy khẩu súng và tiến hành theo cùng cách như vậy. Trò chơi tiếp tục xoay vòng, với xác suất không đổi $p > 0$, cho đến khi tất cả mọi người đều chết.

  Đặt $a_j = k$ nếu người thứ $k$ là người thứ $j$ phải chết. Chứng minh rằng thứ tự chết $a_1 a_2 \dots a_n$ xảy ra với một xác suất chỉ là hàm của $n$, $p$, và chỉ số của hoán vị đối ngẫu $(n + 1 - a_n)\dots(n + 1 - a_2)(n + 1 - a_1)$. Thứ tự chết nào ít có khả năng xảy ra nhất?

- **24.** $[M26]$ Cho trước các số nguyên $t(1)\, t(2) \dots t(n)$ với $t(j) \ge j$, *chỉ số suy rộng* (*generalized index*) của một hoán vị $a_1 a_2 \dots a_n$ là tổng của tất cả các chỉ số dưới $j$ sao cho $a_j > t(a_{j+1})$, cộng với tổng số các nghịch thế sao cho $i < j$ và $t(a_j) \ge a_i > a_j$. Như vậy khi $t(j) = j$ với mọi $j$, chỉ số suy rộng trùng với chỉ số thông thường; nhưng khi $t(j) \ge n$ với mọi $j$ thì nó là số lượng nghịch thế. Chứng minh rằng số lượng các hoán vị có chỉ số suy rộng bằng $k$ bằng đúng số lượng các hoán vị có $k$ nghịch thế. [*Gợi ý:* Hãy chỉ ra rằng, nếu ta lấy bất kỳ hoán vị $a_1 \dots a_{n-1}$ nào của $\{1, \dots, n - 1\}$ và chèn số $n$ vào tất cả các vị trí có thể, ta sẽ làm tăng chỉ số suy rộng thêm các số $\{0, 1, \dots, n - 1\}$ theo một thứ tự nào đó.]

- ► **25.** $[M30]$ (Foata và Schützenberger.) Nếu $\alpha = a_1 \dots a_n$ là một hoán vị, gọi $\operatorname{ind}(\alpha)$ là chỉ số của nó, và gọi $\operatorname{inv}(\alpha)$ đếm số nghịch thế của nó.
  - **a)** Hãy định nghĩa một sự tương ứng một-một biến mỗi hoán vị $\alpha$ của $\{1, \dots, n\}$ thành một hoán vị $f(\alpha)$ có hai tính chất sau đây: (i) $\operatorname{ind}(f(\alpha)) = \operatorname{inv}(\alpha)$; (ii) với $1 \le j < n$, số $j$ xuất hiện ở bên trái của $j + 1$ trong $f(\alpha)$ khi và chỉ khi nó xuất hiện ở bên trái của $j + 1$ trong $\alpha$. Phép dựng của bạn gán hoán vị nào

<!-- [Vol. 3 | Book Page 22 | PDF Page 33] -->

    cho $f(\alpha)$ khi $\alpha = 1\,9\,8\,2\,6\,3\,7\,4\,5$? Với hoán vị $\alpha$ nào thì $f(\alpha) = 1\,9\,8\,2\,6\,3\,7\,4\,5$? [*Gợi ý:* Nếu $n > 1$, hãy viết $\alpha = x_1 \alpha_1 x_2 \alpha_2 \dots x_k \alpha_k a_n$, trong đó $x_1, \dots, x_k$ là tất cả các phần tử $< a_n$ nếu $a_1 < a_n$, ngược lại $x_1, \dots, x_k$ là tất cả các phần tử $> a_n$; các phần tử khác xuất hiện trong các xâu (có thể rỗng) $\alpha_1, \dots, \alpha_k$. Hãy so sánh số lượng nghịch thế của $h(\alpha) = \alpha_1 x_1 \alpha_2 x_2 \dots \alpha_k x_k$ với $\operatorname{inv}(\alpha)$; trong phép dựng này, số $a_n$ không xuất hiện trong $h(\alpha)$.]
  - **b)** Sử dụng $f$ để định nghĩa một sự tương ứng một-một khác là $g$ có hai tính chất sau đây: (i) $\operatorname{ind}(g(\alpha)) = \operatorname{inv}(\alpha)$; (ii) $\operatorname{inv}(g(\alpha)) = \operatorname{ind}(\alpha)$. [*Gợi ý:* Hãy xét các hoán vị nghịch đảo.]

- **26.** $[M25]$ Hệ số tương quan thống kê giữa số lượng nghịch thế và chỉ số của một hoán vị ngẫu nhiên là bao nhiêu? (Xem công thức 3.3.2–(24).)

- **27.** $[M37]$ Chứng minh rằng, ngoài $(15)$, còn có một mối quan hệ đơn giản giữa $\operatorname{inv}(a_1 a_2 \dots a_n)$ và bộ $n$ phần tử $(q_1, q_2, \dots, q_n)$. Sử dụng sự kiện này để tổng quát hóa việc suy ra $(17)$, thu được một đặc trưng đại số của hàm sinh hai biến

$$H_n(w, z) = \sum w^{\operatorname{inv}(a_1 a_2 \dots a_n)} z^{\operatorname{ind}(a_1 a_2 \dots a_n)},$$

  trong đó tổng được lấy trên tất cả $n!$ hoán vị $a_1 a_2 \dots a_n$.

- ► **28.** $[25]$ (R. W. Floyd, 1983.) Nếu $a_1 a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$, *tổng độ dịch chuyển* (*total displacement*) của nó được định nghĩa là $\sum_{j=1}^n |a_j - j|$. Hãy tìm các cận trên và cận dưới cho tổng độ dịch chuyển theo số lượng nghịch thế.

- **29.** $[28]$ Nếu $\pi = a_1 a_2 \dots a_n$ và $\pi' = a'_1 a'_2 \dots a'_n$ là các hoán vị của $\{1, 2, \dots, n\}$, tích của chúng $\pi \pi'$ là $a'_{a_1} a'_{a_2} \dots a'_{a_n}$. Gọi $\operatorname{inv}(\pi)$ ký hiệu số lượng nghịch thế, như trong bài tập 25. Hãy chỉ ra rằng $\operatorname{inv}(\pi \pi') \le \operatorname{inv}(\pi) + \operatorname{inv}(\pi')$, và dấu bằng xảy ra khi và chỉ khi $\pi \pi'$ nằm "phía dưới" $\pi'$ theo nghĩa của bài tập 12.
