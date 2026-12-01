<!-- [Vol. 3 | Book Page 288 | PDF Page 299] -->

### \*5.4.3. Phép trộn thác nước (The Cascade Merge)

Một mẫu cơ bản khác, được gọi là "phép trộn thác nước" (cascade merge), thực ra đã được khám phá trước cả phương pháp đa pha [B. K. Betz và W. C. Carter, *ACM National Conf.* **14** (1959), Paper 14]. Cách tiếp cận này được minh họa cho sáu băng và $190$ mạch ban đầu trong bảng dưới đây, sử dụng ký hiệu đã được phát triển ở Mục 5.4.2:

| | T1 | T2 | T3 | T4 | T5 | T6 | Số mạch ban đầu được xử lý |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Lượt 1 | $1^{55}$ | $1^{50}$ | $1^{41}$ | $1^{29}$ | $1^{15}$ | — | $190$ |
| Lượt 2 | — | $*1^5$ | $2^9$ | $3^{12}$ | $4^{14}$ | $5^{15}$ | $190$ |
| Lượt 3 | $15^5$ | $14^4$ | $12^3$ | $9^2$ | $*5^1$ | — | $190$ |
| Lượt 4 | — | $*15^1$ | $29^1$ | $41^1$ | $50^1$ | $55^1$ | $190$ |
| Lượt 5 | $190^1$ | — | — | — | — | — | $190$ |

Một phép trộn thác nước, giống như trộn đa pha, bắt đầu với một "phân phối hoàn hảo" của các mạch trên các băng, mặc dù quy tắc cho các phân phối hoàn hảo hơi khác so với những quy tắc trong Mục 5.4.2. Mỗi dòng trong bảng biểu diễn một lượt hoàn chỉnh đi qua *toàn bộ* dữ liệu. Chẳng hạn, Lượt 2 thu được bằng cách thực hiện một phép trộn năm đường từ $\{\text{T1}, \text{T2}, \text{T3}, \text{T4}, \text{T5}\}$ sang T6, cho đến khi T5 rỗng (việc này đặt $15$ mạch có độ dài tương đối bằng $5$ lên T6), sau đó thực hiện một phép trộn bốn đường từ $\{\text{T1}, \text{T2}, \text{T3}, \text{T4}\}$ sang T5, rồi một phép trộn ba đường sang T4, một phép trộn hai đường sang T3, và cuối cùng là một phép trộn một đường (một thao tác sao chép) từ T1 sang T2. Lượt 3 thu được theo cùng cách đó, trước tiên thực hiện một phép trộn năm đường cho đến khi một băng trở nên rỗng, sau đó là một phép trộn bốn đường, v.v. (Có lẽ mục hiện tại của cuốn sách này nên được đánh số là 5.4.3.2.1 thay vì 5.4.3!)

Rõ ràng là các thao tác sao chép là không cần thiết, và chúng có thể được lược bỏ. Tuy nhiên, trên thực tế, trong trường hợp sáu băng, việc sao chép này chỉ chiếm một tỷ lệ phần trăm nhỏ trong tổng thời gian. Các mục được đánh dấu hoa thị trong bảng ở trên là những mục chỉ đơn thuần được sao chép; chỉ có $25$ trong tổng số $950$ mạch được xử lý là thuộc loại này. Phần lớn thời gian được dành cho việc trộn năm đường và trộn bốn đường.

**Bảng 1**
HÀNH VI XẤP XỈ CỦA SẮP XẾP TRỘN THÁC NƯỚC

| Số băng | Số lượt (có sao chép) | Số lượt (không sao chép) | Tỷ số tăng trưởng |
| :---: | :---: | :---: | :---: |
| $3$ | $2.078\ln S + 0.672$ | $1.504\ln S + 0.992$ | $1.6180340$ |
| $4$ | $1.235\ln S + 0.754$ | $1.102\ln S + 0.820$ | $2.2469796$ |
| $5$ | $0.946\ln S + 0.796$ | $0.897\ln S + 0.800$ | $2.8793852$ |
| $6$ | $0.796\ln S + 0.821$ | $0.773\ln S + 0.808$ | $3.5133371$ |
| $7$ | $0.703\ln S + 0.839$ | $0.691\ln S + 0.822$ | $4.1481149$ |
| $8$ | $0.639\ln S + 0.852$ | $0.632\ln S + 0.834$ | $4.7833861$ |
| $9$ | $0.592\ln S + 0.861$ | $0.587\ln S + 0.845$ | $5.4189757$ |
| $10$ | $0.555\ln S + 0.869$ | $0.552\ln S + 0.854$ | $6.0547828$ |
| $20$ | $0.397\ln S + 0.905$ | $0.397\ln S + 0.901$ | $12.4174426$ |

Thoạt nhìn, có vẻ như mẫu thác nước là một lựa chọn khá tồi khi so sánh với trộn đa pha, bởi vì trộn đa pha tiêu chuẩn sử dụng phép trộn $(T - 1)$ đường

<!-- [Vol. 3 | Book Page 289 | PDF Page 300] -->

xuyên suốt trong khi trộn thác nước lại sử dụng phép trộn $(T - 1)$ đường, $(T - 2)$ đường, $(T - 3)$ đường, v.v. Nhưng trên thực tế, về mặt tiệm cận, nó lại *tốt hơn* trộn đa pha khi có từ sáu băng trở lên! Như chúng ta đã nhận xét trong Mục 5.4.2, bậc trộn cao không phải là một sự bảo đảm cho tính hiệu quả. Bảng 1 cho thấy các đặc trưng hiệu năng của phép trộn thác nước, tương tự như những bảng cùng loại trong Mục 5.4.2.

Các "phân phối hoàn hảo" cho một phép trộn thác nước được suy ra dễ dàng bằng cách tính ngược từ trạng thái cuối cùng $(1, 0, \dots, 0)$. Với sáu băng, chúng là

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} \\[4pt]
0 & 1 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 1 & 1 \\
2 & 5 & 4 & 3 & 2 & 1 \\
3 & 15 & 14 & 12 & 9 & 5 \\
4 & 55 & 50 & 41 & 29 & 15 \\
5 & 190 & 175 & 146 & 105 & 55 \\
\multicolumn{6}{c}{\dotfill} \\
n & a_n & b_n & c_n & d_n & e_n \\
n + 1 & a_n + b_n + c_n + d_n + e_n & a_n + b_n + c_n + d_n & a_n + b_n + c_n & a_n + b_n & a_n
\end{array} \tag{1}$$

Thật thú vị khi lưu ý rằng độ lớn tương đối của những con số này cũng xuất hiện trong các đường chéo của một đa giác đều $(2T - 1)$ cạnh. Chẳng hạn, năm đường chéo trong hình thập nhất giác (hendecagon) của Hình 73 có độ dài tương đối xấp xỉ rất sát với $190$, $175$, $146$, $105$, và $55$! Chúng ta sẽ chứng minh sự kiện đáng kinh ngạc này ở phần sau của mục này, và chúng ta cũng sẽ thấy rằng lượng thời gian tương đối dành cho việc trộn $(T - 1)$ đường, trộn $(T - 2)$ đường, $\dots$, trộn $1$ đường tỷ lệ xấp xỉ với *bình phương* độ dài của các đường chéo này.

![Hình 73. Ý nghĩa hình học của các số thác nước.](../../assets/vol3/fig73_cascade_numbers_polygon.png)

**Hình 73.** Ý nghĩa hình học của các số thác nước.

**Phân phối ban đầu của các mạch.** Khi số lượng thực tế của các mạch ban đầu không phải là hoàn hảo, ta có thể chèn thêm các mạch giả như thường lệ. Một phân tích hời hợt về tình huống này sẽ cho rằng phương pháp gán mạch giả là không quan trọng,

<!-- [Vol. 3 | Book Page 290 | PDF Page 301] -->

![Hình 74. Hiệu suất của phép trộn thác nước với cách phân phối của Thuật toán D.](../../assets/vol3/fig74_cascade_efficiency.png)

**Hình 74.** Hiệu suất của phép trộn thác nước với cách phân phối của Thuật toán D.

bởi vì trộn thác nước hoạt động theo từng lượt hoàn chỉnh; nếu ta có $190$ mạch ban đầu, mỗi bản ghi được xử lý năm lần như trong ví dụ ở trên, nhưng nếu có $191$ mạch thì dường như ta buộc phải nâng lên một mức khiến cho mọi bản ghi đều bị xử lý sáu lần. May mắn thay, sự thay đổi đột ngột này trên thực tế là không cần thiết; David E. Ferguson đã tìm ra một cách phân phối các mạch ban đầu sao cho nhiều thao tác trong lượt trộn đầu tiên rút gọn về việc sao chép nội dung của một băng. Khi các quan hệ sao chép như vậy được bỏ qua (bằng cách đơn giản thay đổi số thứ tự ổ băng "logic" tương ứng với số thứ tự "vật lý" giống như trong Thuật toán 5.4.2D), ta thu được một sự chuyển tiếp tương đối trơn tru từ mức này sang mức khác, như được thể hiện trong Hình 74.

Giả sử rằng $(a, b, c, d, e)$ là một phân phối hoàn hảo, trong đó $a \ge b \ge c \ge d \ge e$. Bằng cách định nghĩa lại sự tương ứng giữa các ổ băng logic và vật lý, ta có thể hình dung rằng phân phối thực sự là $(e, d, c, b, a)$, với $a$ mạch trên T5, $b$ mạch trên T4, v.v. Phân phối hoàn hảo tiếp theo là $(a + b + c + d + e, a + b + c + d, a + b + c, a + b, a)$; và nếu dữ liệu đầu vào bị cạn trước khi ta đạt tới mức tiếp theo này, hãy giả sử rằng các băng chứa tương ứng $(D_1, D_2, D_3, D_4, D_5)$ mạch giả, trong đó
$$\begin{gathered}
D_1 \le a + b + c + d, \quad D_2 \le a + b + c, \quad D_3 \le a + b, \quad D_4 \le a, \quad D_5 = 0; \\
D_1 \ge D_2 \ge D_3 \ge D_4 \ge D_5.
\end{gathered} \tag{2}$$

<!-- [Vol. 3 | Book Page 291 | PDF Page 302] -->

Chúng ta hoàn toàn tự do hình dung rằng các mạch giả xuất hiện ở bất kỳ vị trí thuận tiện nào trên các băng. Lượt trộn đầu tiên theo dự kiến sẽ tạo ra $a$ mạch bằng cách trộn năm đường, sau đó tạo ra $b$ mạch bằng cách trộn bốn đường, v.v., và mục tiêu của chúng ta là bố trí các mạch giả sao cho thay thế được việc trộn bằng việc sao chép. Thật thuận tiện khi thực hiện lượt trộn đầu tiên như sau:

**1.** Nếu $D_4 = a$, trừ $a$ khỏi mỗi giá trị $D_1, D_2, D_3, D_4$ và giả vờ rằng T5 chính là kết quả của phép trộn. Nếu $D_4 < a$, trộn $a$ mạch từ các băng từ T1 đến T5, sử dụng số lượng mạch giả tối thiểu có thể trên các băng từ T1 đến T5 sao cho các giá trị mới của $D_1, D_2, D_3, D_4$ sẽ thỏa mãn
$$\begin{gathered}
D_1 \le b + c + d, \quad D_2 \le b + c, \quad D_3 \le b, \quad D_4 = 0; \\
D_1 \ge D_2 \ge D_3 \ge D_4.
\end{gathered} \tag{3}$$
Như vậy, nếu ban đầu $D_2 \le b + c$, ta không sử dụng mạch giả nào từ nó ở bước này, trong khi nếu $b + c < D_2 \le a + b + c$ thì ta sử dụng đúng $D_2 - b - c$ mạch giả trong số đó.

**2.** (Bước này tương tự như bước 1, nhưng "dịch đi một vị trí".) Nếu $D_3 = b$, trừ $b$ khỏi mỗi giá trị $D_1, D_2, D_3$ và giả vờ rằng T4 chính là kết quả của phép trộn. Nếu $D_3 < b$, trộn $b$ mạch từ các băng từ T1 đến T4, giảm số lượng mạch giả nếu cần thiết nhằm làm cho
$$D_1 \le b + c, \quad D_2 \le b, \quad D_3 = 0; \qquad D_1 \ge D_2 \ge D_3.$$

**3.** Và cứ thế tiếp tục.

**Bảng 2**
VÍ DỤ VỀ CÁC BƯỚC PHÂN PHỐI THÁC NƯỚC

| | Thêm vào T1 | Thêm vào T2 | Thêm vào T3 | Thêm vào T4 | Thêm vào T5 | "Lượng tiết kiệm được" |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Bước (1,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 14 + 12 + 5$ |
| Bước (2,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $15 + 14 + 9 + 5$ |
| Bước (2,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 14 + 5$ |
| Bước (3,3) | $2$ | $2$ | $14$ | $0$ | $0$ | $15 + 12 + 5$ |
| Bước (3,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $15 + 9 + 5$ |
| Bước (3,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 5$ |
| Bước (4,4) | $1$ | $1$ | $1$ | $15$ | $0$ | $14 + 5$ |
| Bước (4,3) | $2$ | $2$ | $14$ | $0$ | $0$ | $12 + 5$ |
| Bước (4,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $9 + 5$ |
| Bước (4,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $5$ |

Phương pháp phân phối các mạch lên các băng của Ferguson có thể được minh họa bằng cách xét quá trình đi từ mức 3 lên mức 4 trong (1). Giả sử rằng các băng "logic" $(\text{T1}, \dots, \text{T5})$ chứa tương ứng $(5, 9, 12, 14, 15)$ mạch và rốt cuộc ta muốn nâng con số này lên thành $(55, 50, 41, 29, 15)$. Thủ tục có thể được tóm tắt như trong Bảng 2. Trước tiên ta đặt chín mạch lên T1, sau đó đặt $(3, 12)$ lên T1 và T2, v.v. Nếu dữ liệu đầu vào bị cạn trong, chẳng hạn, Bước (3,2), thì "lượng tiết kiệm được" là $15 + 9 + 5$, nghĩa là phép trộn năm đường của $15$ mạch, phép trộn hai đường của $9$ mạch, và phép trộn một đường của $5$ mạch đã được tránh khỏi nhờ cách gán mạch giả. Nói cách khác, $15 + 9 + 5$ mạch có mặt ở mức 3 không bị đem ra xử lý trong pha trộn đầu tiên.

<!-- [Vol. 3 | Book Page 292 | PDF Page 303] -->

Thuật toán dưới đây định nghĩa chi tiết quá trình này.

**Thuật toán C** (*Sắp xếp trộn thác nước với phân phối đặc biệt*). Thuật toán này lấy các mạch ban đầu và phân tán chúng lên các băng, mỗi lần một mạch, cho đến khi nguồn cung cấp mạch ban đầu bị cạn. Sau đó nó chỉ định cách thức trộn các băng, giả sử rằng có $T \ge 3$ ổ băng sẵn dùng, sử dụng tối đa phép trộn $(T - 1)$ đường và tránh các phép trộn một đường không cần thiết. Băng $T$ có thể được dùng để chứa dữ liệu đầu vào, bởi vì nó không nhận bất kỳ mạch ban đầu nào. Các bảng sau đây được duy trì:
- `A`[$j$], $1 \le j \le T$: Phân phối thác nước hoàn hảo mà ta vừa đạt tới gần đây nhất.
- `AA`[$j$], $1 \le j \le T$: Phân phối thác nước hoàn hảo mà ta đang phấn đấu đạt tới.
- `D`[$j$], $1 \le j \le T$: Số lượng mạch giả được giả sử là đang có mặt trên ổ băng logic số $j$.
- `M`[$j$], $1 \le j < T$: Số lượng mạch giả tối đa mong muốn trên ổ băng logic số $j$.
- `TAPE`[$j$], $1 \le j \le T$: Số thứ tự của ổ băng vật lý tương ứng với ổ băng logic số $j$.

- **C1.** [Khởi tạo.] Đặt $\text{A}[k] \leftarrow \text{AA}[k] \leftarrow \text{D}[k] \leftarrow 0$ với $2 \le k \le T$; và đặt $\text{A}[1] \leftarrow 0$, $\text{AA}[1] \leftarrow 1$, $\text{D}[1] \leftarrow 1$. Đặt $\text{TAPE}[k] \leftarrow k$ với $1 \le k \le T$. Cuối cùng đặt $i \leftarrow T - 2$, $j \leftarrow 1$, $k \leftarrow 1$, $l \leftarrow 0$, $m \leftarrow 1$, và chuyển sang bước C5. (Thao tác xoay xở này là một cách để khởi động mọi thứ, bằng cách nhảy thẳng vào vòng lặp bên trong với các thiết lập thích hợp của những biến điều khiển.)
- **C2.** [Bắt đầu mức mới.] (Ta vừa đạt tới một phân phối hoàn hảo, và vì vẫn còn dữ liệu đầu vào nên ta phải chuẩn bị sẵn sàng cho mức tiếp theo.) Tăng $l$ thêm $1$. Đặt $\text{A}[k] \leftarrow \text{AA}[k]$, với $1 \le k \le T$; sau đó đặt $\text{AA}[T - k] \leftarrow \text{AA}[T - k + 1] + \text{A}[k]$, với $k = 1, 2, \dots, T - 1$ theo đúng thứ tự này. Đặt $(\text{TAPE}[1], \dots, \text{TAPE}[T - 1]) \leftarrow (\text{TAPE}[T - 1], \dots, \text{TAPE}[1])$, và đặt $\text{D}[k] \leftarrow \text{AA}[k + 1]$ với $1 \le k < T$. Cuối cùng đặt $i \leftarrow 1$.
- **C3.** [Bắt đầu mức con thứ $i$.] Đặt $j \leftarrow i$. (Các biến $i$ và $j$ đại diện cho "Bước $(i, j)$" trong ví dụ được thể hiện ở Bảng 2.)
- **C4.** [Bắt đầu Bước $(i, j)$.] Đặt $k \leftarrow j$ và $m \leftarrow \text{A}[T - j - 1]$. Nếu $m = 0$ và $i = j$, đặt $i \leftarrow T - 2$ và quay lại C3; nếu $m = 0$ và $i \ne j$, quay lại C2. (Biến $m$ biểu diễn số lượng mạch sẽ được ghi lên $\text{TAPE}[k]$; $m = 0$ chỉ xảy ra khi $l = 1$.)
- **C5.** [Đưa đầu vào lên $\text{TAPE}[k]$.] Ghi một mạch lên băng mang số $\text{TAPE}[k]$, và giảm $\text{D}[k]$ đi $1$. Sau đó nếu dữ liệu đầu vào đã cạn, tua lại tất cả các băng và chuyển sang bước C7.
- **C6.** [Tiến lên.] Giảm $m$ đi $1$. Nếu $m > 0$, quay lại C5. Ngược lại giảm $k$ đi $1$; nếu $k > 0$, đặt $m \leftarrow \text{A}[T - j - 1] - \text{A}[T - j]$ và quay lại C5 nếu $m > 0$. Ngược lại giảm $j$ đi $1$; nếu $j > 0$, chuyển sang C4. Ngược lại tăng $i$ thêm $1$; nếu $i < T - 1$, quay lại C3. Ngược lại chuyển sang C2.

<!-- [Vol. 3 | Book Page 293 | PDF Page 304] -->

![Hình 75. Phép trộn thác nước, với phân phối đặc biệt.](../../assets/vol3/fig75_cascade_merge_flowchart.png)

**Hình 75.** Phép trộn thác nước, với phân phối đặc biệt.

- **C7.** [Chuẩn bị trộn.] (Tại thời điểm này việc phân phối ban đầu đã hoàn tất, và các bảng `AA`, `D`, cùng `TAPE` mô tả trạng thái hiện tại của các băng.) Đặt $\text{M}[k] \leftarrow \text{AA}[k + 1]$ với $1 \le k < T$, và đặt $\text{FIRST} \leftarrow 1$. (Biến `FIRST` chỉ khác không trong suốt lượt trộn đầu tiên.)
- **C8.** [Trộn thác nước.] Nếu $l = 0$, dừng lại; việc sắp xếp đã hoàn tất và đầu ra nằm trên $\text{TAPE}[1]$. Ngược lại, với $p = T - 1, T - 2, \dots, 1$, theo đúng thứ tự này, thực hiện một phép trộn $p$ đường từ $\text{TAPE}[1], \dots, \text{TAPE}[p]$ sang $\text{TAPE}[p + 1]$ như sau:

  Nếu $p = 1$, mô phỏng phép trộn một đường bằng cách đơn giản tua lại $\text{TAPE}[2]$, sau đó hoán đổi $\text{TAPE}[1] \leftrightarrow \text{TAPE}[2]$.

  Ngược lại, nếu $\text{FIRST} = 1$ và $\text{D}[p - 1] = \text{M}[p - 1]$, mô phỏng phép trộn $p$ đường bằng cách đơn giản hoán đổi $\text{TAPE}[p] \leftrightarrow \text{TAPE}[p + 1]$, tua lại $\text{TAPE}[p]$, và trừ $\text{M}[p - 1]$ khỏi mỗi phần tử $\text{D}[1], \dots, \text{D}[p - 1], \text{M}[1], \dots, \text{M}[p - 1]$.

  Ngược lại, trừ $\text{M}[p - 1]$ khỏi mỗi phần tử $\text{M}[1], \dots, \text{M}[p - 1]$. Sau đó trộn một mạch từ mỗi $\text{TAPE}[j]$ nào thỏa mãn $1 \le j \le p$ và $\text{D}[j] \le \text{M}[j]$; trừ $1$ khỏi mỗi $\text{D}[j]$ nào thỏa mãn $1 \le j \le p$ và $\text{D}[j] > \text{M}[j]$; rồi đặt mạch đầu ra lên $\text{TAPE}[p + 1]$. Tiếp tục làm điều này cho đến khi $\text{TAPE}[p]$ trở nên rỗng. Sau đó tua lại $\text{TAPE}[p]$ và $\text{TAPE}[p + 1]$.
- **C9.** [Hạ xuống một mức.] Giảm $l$ đi $1$, đặt $\text{FIRST} \leftarrow 0$, và đặt $(\text{TAPE}[1], \dots, \text{TAPE}[T]) \leftarrow (\text{TAPE}[T], \dots, \text{TAPE}[1])$. (Tại thời điểm này tất cả các phần tử của `D` và `M` đều bằng không và sẽ giữ nguyên như vậy.) Quay lại C8. $\blacksquare$

Các bước C1–C6 của thuật toán này thực hiện việc phân phối, còn các bước C7–C9 thực hiện việc trộn; hai phần này khá độc lập với nhau, và ta có thể lưu trữ $\text{M}[k]$ cùng $\text{AA}[k + 1]$ trong cùng các vị trí bộ nhớ.

<!-- [Vol. 3 | Book Page 294 | PDF Page 305] -->

**Phân tích phép trộn thác nước.** Phép trộn thác nước hơi khó phân tích hơn một chút so với trộn đa pha, nhưng việc phân tích lại đặc biệt thú vị bởi sự hiện diện của rất nhiều công thức đáng kinh ngạc. Những độc giả yêu thích toán học rời rạc được khuyến khích tự mình nghiên cứu phân phối thác nước, *trước khi đọc tiếp*, bởi vì các con số này có những tính chất phi thường mà việc tự khám phá ra chúng là một niềm vui thực sự. Ở đây chúng ta sẽ thảo luận một trong nhiều cách tiếp cận việc phân tích, nhấn mạnh vào con đường mà qua đó các kết quả có thể được tìm ra.

Để thuận tiện, chúng ta hãy xét trường hợp sáu băng, tìm kiếm những công thức có thể tổng quát hóa cho mọi $T$. Các hệ thức (1) dẫn đến khuôn mẫu cơ bản đầu tiên:
$$\begin{aligned}
a_n &= a_n &&= \binom{0}{0}a_n, \\
b_n &= a_n - e_{n-1} \\
    &= a_n - a_{n-2} &&= \binom{1}{0}a_n - \binom{2}{2}a_{n-2}, \\
c_n &= b_n - d_{n-1} \\
    &= b_n - a_{n-2} - b_{n-2} &&= \binom{2}{0}a_n - \binom{3}{2}a_{n-2} + \binom{4}{4}a_{n-4}, \\
d_n &= c_n - e_{n-1} \\
    &= c_n - a_{n-2} - b_{n-2} - c_{n-2} &&= \binom{3}{0}a_n - \binom{4}{2}a_{n-2} + \binom{5}{4}a_{n-4} - \binom{6}{6}a_{n-6}, \\
e_n &= d_n - b_{n-1} \\
    &= d_n - a_{n-2} - b_{n-2} - c_{n-2} - d_{n-2} &&= \binom{4}{0}a_n - \binom{5}{2}a_{n-2} + \binom{6}{4}a_{n-4} - \binom{7}{6}a_{n-6} + \binom{8}{8}a_{n-8}.
\end{aligned} \tag{4}$$
Đặt $A(z) = \sum_{n \ge 0} a_n z^n, \dots, E(z) = \sum_{n \ge 0} e_n z^n$, và định nghĩa các đa thức
$$\begin{aligned}
q_m(z) &= \binom{m}{0} - \binom{m+1}{2}z^2 + \binom{m+2}{4}z^4 - \dots \\
&= \sum_k \binom{m+k}{2k}(-1)^k z^{2k} = \sum_{k=0}^m \binom{2m-k}{k}(-1)^{m-k}z^{2m-2k}.
\end{aligned} \tag{5}$$

Kết quả của (4) có thể được tóm tắt bằng cách nói rằng các hàm sinh $B(z) - q_1(z)A(z)$, $C(z) - q_2(z)A(z)$, $D(z) - q_3(z)A(z)$, và $E(z) - q_4(z)A(z)$ đều rút gọn về những tổng hữu hạn, tương ứng với các giá trị của $a_{-1}, a_{-2}, a_{-3}, \dots$ xuất hiện trong (4) với $n$ nhỏ nhưng không xuất hiện trong $A(z)$. Để cung cấp các điều kiện biên thích hợp, chúng ta hãy chạy ngược hệ thức truy hồi về các mức âm, cho đến mức $-8$:
$$\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r}
n & a_n & b_n & c_n & d_n & e_n \\[3pt]
0 & 1 & 0 & 0 & 0 & 0 \\
-1 & 0 & 0 & 0 & 0 & 1 \\
-2 & 1 & -1 & 0 & 0 & 0 \\
-3 & 0 & 0 & 0 & -1 & 2 \\
-4 & 2 & -3 & 1 & 0 & 0 \\
-5 & 0 & 0 & 1 & -4 & 5 \\
-6 & 5 & -9 & 5 & -1 & 0 \\
-7 & 0 & -1 & 6 & -14 & 14 \\
-8 & 14 & -28 & 20 & -7 & 1
\end{array}$$

<!-- [Vol. 3 | Book Page 295 | PDF Page 306] -->

(Trên bảy băng, bảng cũng sẽ tương tự, với các mục ứng với $n$ lẻ được dịch sang phải một cột.) Dãy $a_0, a_{-2}, a_{-4}, \dots = 1, 1, 2, 5, 14, \dots$ là một dấu hiệu lộ tẩy rõ mồn một đối với các nhà khoa học máy tính, bởi vì nó xuất hiện trong mối liên hệ với biết bao thuật toán đệ quy (xem, chẳng hạn, bài tập 2.2.1–4 và phương trình 2.3.4.4–(14)); do đó chúng ta phỏng đoán rằng trong trường hợp $T$ băng,
$$\begin{aligned}
a_{-2n} &= \binom{2n}{n}\frac{1}{n+1}, \qquad \text{với } 0 \le n \le T - 2; \\
a_{-2n-1} &= 0, \qquad\qquad\qquad\,\text{với } 0 \le n \le T - 3.
\end{aligned} \tag{6}$$
Để kiểm chứng rằng lựa chọn này là đúng đắn, chỉ cần chỉ ra rằng (6) và (4) mang lại các kết quả đúng cho các mức $0$ và $1$. Ở mức $1$ điều này là hiển nhiên, còn ở mức $0$ ta phải kiểm chứng rằng
$$\begin{aligned}
\binom{m}{0}a_0 - \binom{m+1}{2}a_{-2} &+ \binom{m+2}{4}a_{-4} - \binom{m+3}{6}a_{-6} + \dots \\
&= \sum_{k \ge 0} \binom{m+k}{2k}\binom{2k}{k}\frac{(-1)^k}{k+1} = \delta_{m0}
\end{aligned} \tag{7}$$
với $0 \le m \le T - 2$. May mắn thay, tổng này có thể được tính bằng các kỹ thuật tiêu chuẩn; trên thực tế, nó chính là Ví dụ 2 trong Mục 1.2.6.

Bây giờ chúng ta có thể tính các hệ số của $B(z) - q_1(z)A(z)$, v.v. Chẳng hạn, hãy xét hệ số của $z^{2m}$ trong $D(z) - q_3(z)A(z)$: Nó bằng
$$\begin{aligned}
\sum_{k \ge 0} \binom{3+m+k}{2m+2k}(-1)^{m+k}a_{-2k} &= \sum_{k \ge 0} \binom{3+m+k}{2m+2k}\binom{2k}{k}\frac{(-1)^{m+k}}{k+1} \\
&= (-1)^m \left(\binom{2+m}{2m-1} - \binom{3+m}{2m}\right) \\
&= (-1)^{m+1}\binom{2+m}{2m},
\end{aligned}$$
theo kết quả của Ví dụ 3 trong Mục 1.2.6. Do đó chúng ta đã suy ra được rằng
$$\begin{aligned}
A(z) &= q_0(z)A(z), \\
B(z) &= q_1(z)A(z) - q_0(z), & C(z) &= q_2(z)A(z) - q_1(z), \\
D(z) &= q_3(z)A(z) - q_2(z), & E(z) &= q_4(z)A(z) - q_3(z).
\end{aligned} \tag{8}$$
Hơn nữa ta có $e_{n+1} = a_n$; do đó $zA(z) = E(z)$, và
$$A(z) = q_3(z)/\bigl(q_4(z) - z\bigr). \tag{9}$$

Các hàm sinh giờ đây đã được thiết lập theo các đa thức $q$, và vì vậy chúng ta muốn hiểu rõ hơn về các đa thức $q$ này. Bài tập 1.2.9–15 rất hữu ích về phương diện này, bởi vì nó cho chúng ta một dạng đóng có thể được viết thành
$$q_m(z) = \frac{\bigl((\sqrt{4-z^2} + iz)/2\bigr)^{2m+1} + \bigl((\sqrt{4-z^2} - iz)/2\bigr)^{2m+1}}{\sqrt{4-z^2}}. \tag{10}$$

<!-- [Vol. 3 | Book Page 296 | PDF Page 307] -->

Mọi thứ sẽ trở nên đơn giản nếu bây giờ ta đặt $z = 2\sin\theta$:
$$q_m(2\sin\theta) = \frac{(\cos\theta + i\sin\theta)^{2m+1} + (\cos\theta - i\sin\theta)^{2m+1}}{2\cos\theta} = \frac{\cos(2m+1)\theta}{\cos\theta}. \tag{11}$$
(Sự trùng hợp này dẫn chúng ta đến chỗ nghi ngờ rằng đa thức $q_m(z)$ đã được biết đến rộng rãi trong toán học; và quả thực, chỉ cần liếc qua các bảng công thức thích hợp sẽ thấy rằng $q_m(z)$ về bản chất là một đa thức Chebyshev loại hai, cụ thể là $(-1)^m U_{2m}(z/2)$ theo ký hiệu thông thường.)

Bây giờ chúng ta có thể xác định các nghiệm của mẫu số trong (9): Phương trình $q_4(2\sin\theta) = 2\sin\theta$ rút gọn về
$$\cos 9\theta = 2\sin\theta\cos\theta = \sin 2\theta.$$
Ta có thể thu được các nghiệm cho hệ thức này bất cứ khi nào $\pm 9\theta = 2\theta + (2n - \frac{1}{2})\pi$; và mọi $\theta$ như vậy đều mang lại nghiệm của mẫu số trong (9) miễn là $\cos\theta \ne 0$. (Khi $\cos\theta = 0$, $q_m(\pm 2) = (2m + 1)$ không bao giờ bằng $\pm 2$.) Do đó, tám nghiệm phân biệt sau đây của phương trình $q_4(z) - z = 0$ sẽ thu được:
$$2\sin\frac{-5}{14}\pi, \; 2\sin\frac{-1}{14}\pi, \; 2\sin\frac{3}{14}\pi; \; 2\sin\frac{-7}{22}\pi, \; 2\sin\frac{-3}{22}\pi, \; 2\sin\frac{1}{22}\pi, \; 2\sin\frac{5}{22}\pi, \; 2\sin\frac{9}{22}\pi.$$
Vì $q_4(z)$ là một đa thức bậc $8$, nên tám giá trị này đã vét hết tất cả các nghiệm. Ba giá trị đầu tiên trong số này làm cho $q_3(z) = 0$, nên $q_3(z)$ và $q_4(z) - z$ có một nhân tử chung là một đa thức bậc ba. Năm nghiệm còn lại chi phối dáng điệu tiệm cận của các hệ số của $A(z)$, nếu ta khai triển (9) thành các phân thức đơn giản.

Xét trường hợp tổng quát có $T$ băng, đặt $\theta_k = (4k + 1)\pi/(4T - 2)$. Hàm sinh $A(z)$ cho các số phân phối thác nước $T$ băng có dạng
$$\frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \frac{\cos^2\theta_k}{1 - z/(2\sin\theta_k)} \tag{12}$$
(xem bài tập 8); do đó
$$a_n = \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos^2\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n. \tag{13}$$
Các phương trình (8) giờ đây dẫn đến những công thức tương tự
$$\begin{aligned}
b_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 3\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n, \\
c_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 5\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n, \\
d_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 7\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n,
\end{aligned} \tag{14}$$
và cứ thế tiếp tục. Bài tập 9 chỉ ra rằng các phương trình này đúng với mọi $n \ge 0$, chứ không chỉ với $n$ lớn. Trong mỗi tổng, số hạng ứng với $k = 0$ trội hơn tất cả các số hạng khác, đặc biệt là

<!-- [Vol. 3 | Book Page 297 | PDF Page 308] -->

khi $n$ tương đối lớn; do đó "tỷ số tăng trưởng" là
$$\frac{1}{2\sin\theta_0} = \frac{2}{\pi}T - \frac{1}{\pi} + \frac{\pi}{48T} + O(T^{-2}). \tag{15}$$

Sắp xếp thác nước được phân tích lần đầu tiên bởi W. C. Carter [*Proc. IFIP Congress* (1962), 62–66], người đã thu được các kết quả bằng số cho $T$ nhỏ, và bởi David E. Ferguson [xem *CACM* **7** (1964), 297], người đã khám phá ra hai số hạng đầu tiên trong dáng điệu tiệm cận (15) của tỷ số tăng trưởng. Vào mùa hè năm 1964, R. W. Floyd đã khám phá ra dạng tường minh $1/(2\sin\theta_0)$ của tỷ số tăng trưởng, nhờ đó các công thức chính xác có thể được sử dụng cho mọi $T$. Một phân tích chuyên sâu về các số thác nước cũng đã được thực hiện một cách độc lập bởi G. N. Raney [*Canadian J. Math.* **18** (1966), 332–349], người tình cờ bắt gặp chúng theo một con đường hoàn toàn khác chẳng liên quan gì đến việc sắp xếp. Raney đã nhận ra nguyên lý "tỷ số các đường chéo" của Hình 73, và suy ra nhiều tính chất thú vị khác của những con số này. Floyd và Raney đã sử dụng các phép biến đổi ma trận trong những phép chứng minh của họ (xem bài tập 6).

**Các biến thể của sắp xếp thác nước.** Nếu thêm vào một băng nữa, ta có thể gối đầu gần như toàn bộ thời gian tua lại trong suốt quá trình sắp xếp thác nước. Chẳng hạn, ta có thể trộn T1–T5 sang T7, sau đó trộn T1–T4 sang T6, rồi trộn T1–T3 sang T5 (mà tính đến lúc này đã được tua xong), tiếp theo trộn T1–T2 sang T4, và lượt kế tiếp có thể bắt đầu ngay khi phần dữ liệu tương đối ngắn trên T4 vừa được tua lại xong. Hiệu suất của quá trình này có thể được dự đoán từ việc phân tích phép trộn thác nước. (Xem Mục 5.4.6 để biết thêm thông tin.)

Một sơ đồ "trộn thỏa hiệp" (compromise merge), bao hàm cả trộn đa pha lẫn trộn thác nước như những trường hợp đặc biệt, đã được gợi ý bởi D. E. Knuth trên tờ *CACM* **6** (1963), 585–587. Mỗi pha bao gồm các phép trộn $(T - 1)$ đường, $(T - 2)$ đường, $\dots$, $P$ đường, trong đó $P$ là một số cố định bất kỳ nằm giữa $1$ và $T - 1$. Khi $P = T - 1$, đây chính là trộn đa pha, còn khi $P = 1$ thì nó là trộn thác nước thuần túy; khi $P = 2$, nó là trộn thác nước không có các pha sao chép. Các phân tích về sơ đồ này đã được thực hiện bởi C. E. Radke [*IBM Systems J.* **5** (1966), 226–247] và bởi W. H. Burge [*Proc. IFIP Congress* (1971), **1**, 454–459]. Burge đã tìm ra hàm sinh $\sum T_n(x)z^n$ cho mỗi phép trộn thỏa hiệp $(P, T)$, tổng quát hóa phương trình 5.4.2–(16); ông chỉ ra rằng giá trị tốt nhất của $P$, xét trên phương diện xử lý ít mạch ban đầu nhất như một hàm của $S$ khi $S \to \infty$ (sử dụng một sơ đồ phân phối trực tiếp và bỏ qua thời gian tua lại), lần lượt là $(2, 3, 3, 4, 4, 4, 3, 3, 4)$ ứng với $T = (3, 4, 5, 6, 7, 8, 9, 10, 11)$. Các giá trị này của $P$ nghiêng nhiều về phía thác nước hơn là đa pha khi $T$ tăng lên; và hóa ra phép trộn thỏa hiệp không bao giờ tốt hơn đáng kể so với bản thân phép trộn thác nước. Mặt khác, với cách chọn mức tối ưu và phân phối mạch giả tối ưu, như đã mô tả trong Mục 5.4.2, trộn đa pha thuần túy dường như lại là tốt nhất trong tất cả các phép trộn thỏa hiệp; đáng tiếc là cách phân phối tối ưu lại tương đối khó cài đặt.

Th. L. Johnsen [*BIT* **6** (1966), 129–143] đã nghiên cứu một sự kết hợp giữa trộn cân bằng và trộn đa pha; một biến thể gối đầu thời gian tua lại của trộn cân bằng đã được đề xuất bởi M. A. Goetz [*Digital Computer User's Handbook*, do M. Klerer và G. A. Korn biên tập (New York: McGraw–Hill, 1967), 1.311–1.312]; và nhiều sơ đồ lai ghép khác cũng có thể được hình dung ra.

<!-- [Vol. 3 | Book Page 298 | PDF Page 309] -->

### BÀI TẬP

**1.** $[10]$ Sử dụng Bảng 1, hãy so sánh phép trộn thác nước với phiên bản tách băng của trộn đa pha được mô tả trong Mục 5.4.2. Phương pháp nào tốt hơn? (Bỏ qua thời gian tua lại.)

**2.** $► [22]$ Hãy so sánh sắp xếp thác nước trên ba băng, sử dụng Thuật toán C, với sắp xếp đa pha trên ba băng, sử dụng Thuật toán 5.4.2D. Bạn có thể tìm thấy những điểm tương đồng và khác biệt nào?

**3.** $[23]$ Hãy lập một bảng cho thấy những gì diễn ra khi $100$ mạch ban đầu được sắp xếp trên sáu băng bằng cách sử dụng Thuật toán C.

**4.** $[M20]$ (G. N. Raney.) Một "phân phối thác nước mức thứ $n$" là một đa tập hợp được định nghĩa như sau (trong trường hợp sáu băng): $\{1, 0, 0, 0, 0\}$ là một phân phối thác nước mức thứ $0$; và nếu $\{a, b, c, d, e\}$ là một phân phối thác nước mức thứ $n$, thì $\{a + b + c + d + e, a + b + c + d, a + b + c, a + b, a\}$ là một phân phối thác nước mức thứ $(n + 1)$. (Một đa tập hợp là không có thứ tự, do đó có tới $5!$ phân phối mức thứ $(n + 1)$ khác nhau có thể được tạo thành từ một phân phối mức thứ $n$ duy nhất.)
- **a)** Chứng minh rằng *bất kỳ* đa tập hợp $\{a, b, c, d, e\}$ nào gồm các số nguyên nguyên tố cùng nhau đều là một phân phối thác nước mức thứ $n$, với một $n$ nào đó.
- **b)** Chứng minh rằng phân phối được định nghĩa cho sắp xếp thác nước là *tối ưu*, theo nghĩa là, nếu $\{a, b, c, d, e\}$ là bất kỳ phân phối mức thứ $n$ nào với $a \ge b \ge c \ge d \ge e$, thì ta có $a \le a_n$, $b \le b_n$, $c \le c_n$, $d \le d_n$, $e \le e_n$, trong đó $(a_n, b_n, c_n, d_n, e_n)$ là phân phối được định nghĩa trong (1).

**5.** $► [20]$ Chứng minh rằng các số thác nước được định nghĩa trong (1) thỏa mãn quy luật
$$a_k a_{n-k} + b_k b_{n-k} + c_k c_{n-k} + d_k d_{n-k} + e_k e_{n-k} = a_n, \qquad \text{với } 0 \le k \le n.$$
[*Gợi ý:* Hãy giải thích hệ thức này bằng cách xét xem có bao nhiêu mạch với những độ dài khác nhau được xuất ra trong lượt thứ $k$ của một quá trình sắp xếp thác nước hoàn chỉnh.]

**6.** $[M20]$ Tìm một ma trận $5 \times 5$ $Q$ sao cho hàng đầu tiên của $Q^n$ chứa các số thác nước sáu băng $a_n\,b_n\,c_n\,d_n\,e_n$ với mọi $n \ge 0$.

**7.** $[M20]$ Cho biết phép trộn thác nước đang được áp dụng cho một phân phối hoàn hảo gồm $a_n$ mạch ban đầu, hãy tìm một công thức cho khối lượng xử lý tiết kiệm được khi triệt tiêu phép trộn một đường.

**8.** $[HM23]$ Thiết lập (12).

**9.** $[HM26]$ Thiết lập (14).

**10.** $► [M28]$ Thay vì sử dụng khuôn mẫu (4) để bắt đầu nghiên cứu các số thác nước, hãy xuất phát từ các đồng nhất thức
$$\begin{aligned}
e_n &= a_{n-1} &&= \binom{1}{1}a_{n-1}, \\
d_n &= 2a_{n-1} - e_{n-2} &&= \binom{2}{1}a_{n-1} - \binom{3}{3}a_{n-3}, \\
c_n &= 3a_{n-1} - d_{n-2} - 2e_{n-2} &&= \binom{3}{1}a_{n-1} - \binom{4}{3}a_{n-3} - \binom{5}{5}a_{n-5},
\end{aligned}$$
v.v. Đặt
$$r_m(z) = \binom{m}{1}z - \binom{m+1}{3}z^3 + \binom{m+2}{5}z^5 - \dots,$$
hãy biểu diễn $A(z)$, $B(z)$, v.v. theo các đa thức $r$ này.

**11.** $[M38]$ Đặt
$$f_m(z) = \sum_{k=0}^m \binom{\lfloor (m+k)/2 \rfloor}{k}(-1)^{\lceil k/2 \rceil}z^k.$$

<!-- [Vol. 3 | Book Page 299 | PDF Page 310] -->

Chứng minh rằng hàm sinh $A(z)$ cho các số thác nước $T$ băng bằng $f_{T-3}(z)/f_{T-1}(z)$, trong đó tử số và mẫu số trong biểu thức này không có nhân tử chung.

**12.** $[M40]$ Chứng minh rằng sơ đồ phân phối của Ferguson là tối ưu, theo nghĩa là không có phương pháp đặt các mạch giả nào thỏa mãn (2) lại làm cho số mạch ban đầu được xử lý trong lượt đầu tiên ít hơn, *với điều kiện* là chiến lược của các bước C7–C9 được sử dụng trong lượt này.

**13.** $[40]$ Nội dung chính văn gợi ý việc gối đầu phần lớn thời gian tua lại bằng cách thêm vào một băng phụ. Hãy khảo sát ý tưởng này. (Chẳng hạn, sơ đồ trong chính văn đòi hỏi phải chờ T4 tua lại; liệu có tốt hơn không nếu bỏ T4 ra khỏi pha trộn đầu tiên của lượt kế tiếp?)
