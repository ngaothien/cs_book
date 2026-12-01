<!-- [Vol. 4A | Book Page 47 | PDF Page 64] -->
<a id="page-47"></a>

> *Thế nhưng đôi lúc những bậc tài trí của các vị*
> *Cũng sẽ hạ mình mà nhận lấy một mẩu nhỏ (bit).*
> — JONATHAN SWIFT, *Cadenus and Vanessa* (1713)
>
> *Nếu cơ số 2 được sử dụng thì các đơn vị thu được có thể được gọi là các chữ số nhị phân (binary digits),*
> *hoặc ngắn gọn hơn là* các bit, *một từ được đề xuất bởi J. W. Tukey.*
> — CLAUDE E. SHANNON, trong *Bell System Technical Journal* (1948)
>
> bit (*bit*), d. $\dots$ *[Một] mũi khoan $\dots$ [hoặc công cụ nhàm chán — chơi chữ 'boring']*
> — *Random House Dictionary of the English Language* (1987)

# 7.1. SỐ KHÔNG VÀ SỐ MỘT

CÁC THUẬT TOÁN TỔ HỢP thường đòi hỏi sự chú ý đặc biệt đến tính hiệu quả, và cách biểu diễn dữ liệu thích hợp là một phương thức quan trọng để đạt được tốc độ cần thiết. Do đó, thật khôn ngoan khi củng cố kiến thức của chúng ta về các kỹ thuật biểu diễn sơ cấp trước khi bắt tay vào nghiên cứu chi tiết các thuật toán tổ hợp.

Hầu hết các máy tính ngày nay đều dựa trên hệ thống số nhị phân, thay vì làm việc trực tiếp với các số thập phân mà con người ưa thích, bởi vì máy móc đặc biệt giỏi trong việc xử lý các đại lượng đóng-mở hai trạng thái mà chúng ta thường ký hiệu bằng các chữ số $0$ và $1$. Nhưng trong các Chương từ 1 đến 6, chúng ta chưa tận dụng nhiều thực tế là máy tính nhị phân có thể thực hiện nhanh chóng một số việc mà máy tính thập phân không thể làm được. Một cỗ máy nhị phân thường có thể thực hiện các phép toán "logic" hay "theo từng bit" (bitwise) dễ dàng chẳng kém gì khi nó cộng hoặc trừ; thế nhưng chúng ta lại hiếm khi khai thác khả năng đó. Chúng ta đã thấy rằng máy tính nhị phân và máy tính thập phân không khác biệt đáng kể đối với nhiều mục đích, nhưng theo một nghĩa nào đó chúng ta đã yêu cầu một máy tính nhị phân hoạt động với một tay bị trói sau lưng.

Khả năng đáng kinh ngạc của các số $0$ và $1$ trong việc mã hóa thông tin cũng như mã hóa các quan hệ logic giữa các mục dữ liệu, và thậm chí mã hóa cả các thuật toán xử lý thông tin, làm cho việc nghiên cứu các chữ số nhị phân trở nên đặc biệt phong phú. Thật vậy, chúng ta không chỉ sử dụng các phép toán trên bit để nâng cao hiệu năng của các thuật toán tổ hợp, mà còn nhận thấy rằng các tính chất của logic nhị phân dẫn dắt một cách tự nhiên tới những bài toán tổ hợp mới hết sức thú vị tự thân chúng.

Các nhà khoa học máy tính đã dần dần trở nên ngày một giỏi hơn trong việc thuần hóa những con số $0$ và $1$ hoang dã của vũ trụ và bắt chúng thực hiện những trò khéo léo hữu ích. Nhưng với tư cách là những người chơi với các bit (bit players — cũng có nghĩa là diễn viên vai phụ) trên sân khấu thế giới, tốt hơn hết chúng ta nên có một sự hiểu biết thấu đáo về các tính chất mức thấp của các đại lượng nhị phân trước khi lao vào nghiên cứu các khái niệm và kỹ thuật ở mức cao hơn. Vì vậy chúng ta sẽ bắt đầu bằng việc khảo sát những cách thức cơ bản để kết hợp các bit riêng lẻ và các dãy bit.

## 7.1.1. Những điều cơ bản về đại số Boole

Có $16$ hàm khả dĩ $f(x, y)$ biến đổi hai bit cho trước $x$ và $y$ thành một bit thứ ba $z = f(x, y)$, vì có hai lựa chọn cho mỗi giá trị trong số $f(0, 0)$, $f(0, 1)$, $f(1, 0)$, và $f(1, 1)$. Bảng 1 chỉ ra các tên gọi và ký hiệu theo truyền thống được gắn liền với các hàm này trong các nghiên cứu về logic hình thức, giả sử rằng $1$ tương ứng với "đúng" (true) và $0$ tương ứng với "sai" (false). Dãy bốn giá trị $f(0, 0)f(0, 1)f(1, 0)f(1, 1)$ theo thông lệ được gọi là *bảng chân trị* (truth table) của hàm $f$.

<!-- [Vol. 4A | Book Page 48 | PDF Page 65] -->
<a id="page-48"></a>

> *Vậy thì, chúng ta hãy hình dung về một Đại số*
> *trong đó các ký hiệu $x$, $y$, $z$, v.v. nhận một cách không phân biệt*
> *các giá trị $0$ và $1$, và chỉ những giá trị này mà thôi.*
> — GEORGE BOOLE, *An Investigation of the Laws of Thought* (1854)
>
> *'Ngược lại,' Tweedledee tiếp tục, 'nếu nó đã là như thế, nó có thể là thế;*
> *và giá như nó là như thế, nó hẳn sẽ là thế;*
> *nhưng vì nó không phải thế, nên nó chẳng phải thế. Logic là đấy chứ đâu.'*
> — LEWIS CARROLL, *Through the Looking Glass* (1871)

Những hàm như vậy thường được gọi là "các phép toán Boole" để vinh danh George Boole, người đầu tiên khám phá ra rằng các phép toán đại số trên các số $0$ và $1$ có thể được sử dụng để xây dựng một phép tính cho suy luận logic [*The Mathematical Analysis of Logic* (Cambridge: 1847); *An Investigation of the Laws of Thought* (London: 1854)]. Nhưng Boole chưa bao giờ thực sự làm việc với phép toán "hoặc logic" (logical or) $\lor$; ông tự giới hạn mình một cách nghiêm ngặt trong các phép toán số học thông thường trên các số $0$ và $1$. Do đó ông sẽ viết $x + y$ để đại diện cho phép tuyển (disjunction), nhưng ông rất cẩn trọng không bao giờ sử dụng ký hiệu này trừ khi $x$ và $y$ loại trừ lẫn nhau (không cùng bằng $1$). Nếu cần thiết, ông viết $x + (1 - x)y$ để đảm bảo rằng kết quả của một phép tuyển sẽ không bao giờ bằng $2$.

Khi diễn đạt phép toán $+$ bằng tiếng Anh, Boole đôi khi gọi nó là "và" (and), đôi khi gọi là "hoặc" (or). Cách làm này có vẻ kỳ lạ đối với các nhà toán học hiện đại cho đến khi chúng ta nhận ra rằng cách dùng từ của ông trên thực tế là tiếng Anh bình thường; chẳng hạn, chúng ta nói rằng "các bé trai và các bé gái là trẻ em", nhưng "trẻ em là các bé trai hoặc các bé gái".

Phép tính của Boole đã được mở rộng để bao gồm quy tắc khác thường $x + x = x$ bởi W. Stanley Jevons [*Pure Logic* (London: Edward Stanford, 1864), §69], người đã chỉ ra rằng $(x + y)z$ bằng với $xz + yz$ khi sử dụng phép toán $+$ mới của ông. Nhưng Jevons đã không biết tới luật phân phối còn lại $xy + z = (x + z)(y + z)$. Có lẽ ông đã bỏ lỡ điều này do ký hiệu mà ông đang sử dụng, bởi vì luật phân phối thứ hai không có đối trọng quen thuộc nào trong số học; các ký hiệu đối xứng hơn $x \land y$, $x \lor y$ trong Bảng 1 giúp chúng ta dễ dàng ghi nhớ cả hai luật phân phối:
$$\begin{aligned}
(x \lor y) \land z &= (x \land z) \lor (y \land z); \tag{1} \\
(x \land y) \lor z &= (x \lor z) \land (y \lor z). \tag{2}
\end{aligned}$$
Luật thứ hai (2) được giới thiệu bởi C. S. Peirce, người đã khám phá ra một cách độc lập cách mở rộng phép tính của Boole [*Proc. Amer. Acad. Arts and Sciences* **7** (1867), 250–261]. Nhân tiện, khi Peirce thảo luận về những phát triển ban đầu này vài năm sau đó [*Amer. J. Math.* **3** (1880), 32], ông đã nhắc đến "đại số Boolian (Boolian algebra), với phép cộng của Jevons"; cách đánh vần nay đã trở nên xa lạ của ông cho từ "Boolean" đã được sử dụng trong nhiều năm, xuất hiện trong cuốn từ điển không rút gọn Funk and Wagnalls mãi tận năm 1963.

Khái niệm kết hợp giá trị chân trị thực ra cổ xưa hơn đại số Boole rất nhiều. Thật vậy, logic mệnh đề đã được các triết gia Hy Lạp phát triển ngay từ thế kỷ thứ tư trước Công nguyên. Đã có những cuộc tranh luận đáng kể vào thời đó về cách gán một giá trị đúng-hoặc-sai thích hợp cho mệnh đề "nếu $x$ thì $y$" khi $x$ và $y$ là các mệnh đề; Philo xứ Megara, vào khoảng năm 300 TCN, đã định nghĩa

<!-- [Vol. 4A | Book Page 49 | PDF Page 66] -->
<a id="page-49"></a>

**Bảng 1**
MƯỜI SÁU PHÉP TOÁN LOGIC TRÊN HAI BIẾN

| Bảng chân trị | (Các) ký hiệu mới và cũ | Ký hiệu toán tử $\circ$ | (Các) tên gọi |
| :---: | :---: | :---: | :--- |
| $0000$ | $0$ | $\bot$ | Mâu thuẫn (Contradiction); hằng sai (falsehood); phản hằng đúng (antilogy); hằng số $0$ |
| $0001$ | $xy,\ x \land y,\ x \,\&\, y$ | $\land$ | Hội (Conjunction); và (and) |
| $0010$ | $x \land \bar{y},\ x \not\supset y,\ [x > y],\ x \mathbin{\dot{-}} y$ | $\overline{\supset}$ | Không kéo theo (Nonimplication); hiệu (difference); nhưng không (but not) |
| $0011$ | $x$ | $\mathsf{L}$ | Phép chiếu trái (Left projection); kẻ độc tài thứ nhất (first dictator) |
| $0100$ | $\bar{x} \land y,\ x \not\subset y,\ [x < y],\ y \mathbin{\dot{-}} x$ | $\overline{\subset}$ | Không kéo theo đảo (Converse nonimplication); không $\dots$ nhưng (not $\dots$ but) |
| $0101$ | $y$ | $\mathsf{R}$ | Phép chiếu phải (Right projection); kẻ độc tài thứ hai (second dictator) |
| $0110$ | $x \oplus y,\ x \not\equiv y,\ x \text{\texttt{\^}} y$ | $\oplus$ | Tuyển loại trừ (Exclusive disjunction); không tương đương (nonequivalence); “xor” |
| $0111$ | $x \lor y,\ x \mid y$ | $\lor$ | Tuyển (bao hàm) ((Inclusive) disjunction); hoặc (or); và/hoặc (and/or) |
| $1000$ | $\bar{x} \land \bar{y},\ \overline{x \lor y},\ x \mathbin{\overline{\lor}} y,\ x \downarrow y$ | $\overline{\lor}$ | Không tuyển (Nondisjunction); phủ định chung (joint denial); không $\dots$ cũng không (neither $\dots$ nor) |
| $1001$ | $x \equiv y,\ x \leftrightarrow y,\ x \Leftrightarrow y$ | $\equiv$ | Tương đương (Equivalence); khi và chỉ khi (if and only if); “iff” |
| $1010$ | $\bar{y},\ \neg y,\ !y,\ \sim y$ | $\overline{\mathsf{R}}$ | Phép lấy phần bù phải (Right complementation) |
| $1011$ | $x \lor \bar{y},\ x \subset y,\ x \Leftarrow y,\ [x \ge y],\ x^y$ | $\subset$ | Kéo theo đảo (Converse implication); nếu (if) |
| $1100$ | $\bar{x},\ \neg x,\ !x,\ \sim x$ | $\overline{\mathsf{L}}$ | Phép lấy phần bù trái (Left complementation) |
| $1101$ | $\bar{x} \lor y,\ x \supset y,\ x \Rightarrow y,\ [x \le y],\ y^x$ | $\supset$ | Kéo theo (Implication); chỉ khi (only if); nếu $\dots$ thì (if $\dots$ then) |
| $1110$ | $\bar{x} \lor \bar{y},\ \overline{x \land y},\ x \mathbin{\overline{\land}} y,\ x \mid y$ | $\overline{\land}$ | Không hội (Nonconjunction); không cùng $\dots$ và (not both $\dots$ and); “nand” |
| $1111$ | $1$ | $\top$ | Khẳng định (Affirmation); tính hợp lệ (validity); hằng đúng (tautology); hằng số $1$ |

nó bằng bảng chân trị được hiển thị trong Bảng 1, trong đó phát biểu cụ thể rằng phép kéo theo là đúng khi cả $x$ và $y$ đều sai. Phần lớn công trình thời kỳ đầu này đã bị thất truyền, nhưng có những đoạn văn trong các tác phẩm của Galen (thế kỷ thứ 2 SCN) đề cập đến cả phép tuyển bao hàm lẫn phép tuyển loại trừ của các mệnh đề. [Xem I. M. Bocheński, *Formale Logik* (1956), bản dịch tiếng Anh của Ivo Thomas (1961), để có một khảo cứu xuất sắc về sự phát triển của logic học từ thời cổ đại cho tới thế kỷ 20.]

Một hàm hai biến thường được viết là $x \circ y$ thay vì $f(x, y)$, sử dụng một ký hiệu toán tử $\circ$ thích hợp nào đó. Bảng 1 cho thấy mười sáu ký hiệu toán tử mà chúng ta sẽ áp dụng cho các hàm Boole hai biến; chẳng hạn, $\bot$ tượng trưng cho hàm có bảng chân trị là $0000$, $\land$ là ký hiệu cho $0001$, $\overline{\supset}$ là ký hiệu cho $0010$, và cứ thế tiếp tục. Chúng ta có $x \mathbin{\bot} y = 0$, $x \land y = xy$, $x \mathbin{\overline{\supset}} y = x \mathbin{\dot{-}} y$, $x \mathbin{\mathsf{L}} y = x$, $\dots$, $x \mathbin{\overline{\land}} y = \bar{x} \lor \bar{y}$, $x \mathbin{\top} y = 1$.

Tất nhiên các phép toán trong Bảng 1 không phải đều có tầm quan trọng ngang nhau. Ví dụ, trường hợp đầu tiên và trường hợp cuối cùng là tầm thường, vì chúng có một giá trị hằng không phụ thuộc vào $x$ và $y$. Bốn trong số chúng là các hàm chỉ phụ thuộc vào riêng $x$ hoặc riêng $y$. Chúng ta viết $\bar{x}$ cho $1 - x$, *phần bù* (complement, hay phủ định) của $x$.

Bốn phép toán có bảng chân trị chỉ chứa duy nhất một số $1$ dễ dàng được biểu diễn theo toán tử AND $\land$, cụ thể là $x \land y$, $x \land \bar{y}$, $\bar{x} \land y$, $\bar{x} \land \bar{y}$. Những phép toán có ba số $1$ dễ dàng được viết theo toán tử OR $\lor$, cụ thể là $x \lor y$, $x \lor \bar{y}$, $\bar{x} \lor y$, $\bar{x} \lor \bar{y}$. Các hàm cơ bản $x \land y$ và $x \lor y$ đã chứng tỏ là hữu ích hơn trong thực tế so với những người anh em lấy phần bù hoặc lấy nửa phần bù của chúng, mặc dù các phép toán NOR và NAND $x \mathbin{\overline{\lor}} y = \bar{x} \land \bar{y}$ và $x \mathbin{\overline{\land}} y = \bar{x} \lor \bar{y}$ cũng rất đáng quan tâm bởi vì chúng dễ dàng được hiện thực hóa trong các mạch bán dẫn (transistor).

<!-- [Vol. 4A | Book Page 50 | PDF Page 67] -->
<a id="page-50"></a>

Vào năm 1913, H. M. Sheffer đã chứng minh rằng cả $16$ hàm đều có thể được biểu diễn chỉ theo duy nhất một hàm, bắt đầu với hoặc $\overline{\lor}$ hoặc $\overline{\land}$ làm phép toán cho trước (xem bài tập 4). Thực ra C. S. Peirce đã thực hiện cùng khám phá đó vào khoảng năm 1880, nhưng công trình của ông về chủ đề này vẫn chưa được công bố cho tới sau khi ông qua đời [*Collected Papers of Charles Sanders Peirce* **4** (1933), §§12–20, 264]. Bảng 1 chỉ ra rằng NAND và NOR đôi khi được viết là $x \mid y$ và $x \downarrow y$; đôi lúc chúng được gọi là "vạch Sheffer" (Sheffer's stroke) và "mũi tên Peirce" (Peirce arrow). Ngày nay tốt nhất là *không* nên dùng vạch thẳng đứng của Sheffer cho NAND, bởi vì $x \mid y$ biểu thị phép toán theo bit $x \lor y$ trong các ngôn ngữ lập trình như C.

Cho đến nay chúng ta đã thảo luận tất cả trừ hai hàm trong Bảng 1. Hai hàm còn lại là $x \equiv y$ và $x \oplus y$, "tương đương" (equivalence) và "hoặc loại trừ" (exclusive-or), có liên hệ với nhau qua các đồng nhất thức
$$\begin{aligned}
x \equiv y &= \bar{x} \oplus y = x \oplus \bar{y} = 1 \oplus x \oplus y; \tag{3} \\
x \oplus y &= \bar{x} \equiv y = x \equiv \bar{y} = 0 \equiv x \equiv y. \tag{4}
\end{aligned}$$
Cả hai phép toán đều có tính kết hợp (xem bài tập 6). Trong logic mệnh đề, khái niệm tương đương quan trọng hơn khái niệm hoặc loại trừ (vốn có nghĩa là không tương đương); nhưng khi chúng ta xét các phép toán theo bit trên toàn bộ các từ máy (computer words), chúng ta sẽ thấy trong Mục 7.1.3 rằng tình thế lại đảo ngược: Phép hoặc loại trừ hóa ra lại hữu ích hơn phép tương đương, trong các chương trình điển hình. Lý do chủ yếu giải thích tại sao $x \oplus y$ có những ứng dụng quan trọng, ngay cả trong trường hợp một bit, là thực tế rằng
$$x \oplus y = (x + y) \bmod 2. \tag{5}$$
Do đó $x \oplus y$ và $x \land y$ biểu thị phép cộng và phép nhân trong trường hai phần tử (xem Mục 4.6), và $x \oplus y$ tự nhiên thừa hưởng nhiều tính chất toán học "gọn đẹp".

**Các đồng nhất thức cơ bản.** Bây giờ hãy cùng nhìn vào các tương tác giữa các toán tử cơ bản $\land$, $\lor$, $\oplus$, và $\bar{\phantom{x}}$, bởi vì các phép toán khác đều dễ dàng được biểu diễn theo bốn toán tử này. Mỗi toán tử trong $\land$, $\lor$, $\oplus$ đều có tính kết hợp và giao hoán. Bên cạnh các luật phân phối (1) và (2), chúng ta còn có
$$(x \oplus y) \land z = (x \land z) \oplus (y \land z), \tag{6}$$
cũng như *các luật hấp thụ* (absorption laws)
$$(x \land y) \lor x = (x \lor y) \land x = x. \tag{7}$$
Một trong những đồng nhất thức đơn giản nhất, nhưng lại hữu ích nhất, là
$$x \oplus x = 0, \tag{8}$$
bởi vì ngoài những điều khác, nó kéo theo rằng
$$(x \oplus y) \oplus x = y, \qquad (x \oplus y) \oplus y = x, \tag{9}$$
khi chúng ta sử dụng sự kiện hiển nhiên rằng $x \oplus 0 = x$. Nói cách khác, khi biết $x \oplus y$ và một trong hai giá trị $x$ hoặc $y$, rất dễ để xác định giá trị còn lại. Và chúng ta cũng đừng bỏ qua *luật lấy phần bù* đơn giản
$$\bar{x} = x \oplus 1. \tag{10}$$

<!-- [Vol. 4A | Book Page 51 | PDF Page 68] -->
<a id="page-51"></a>

Một cặp đồng nhất thức quan trọng khác được biết đến dưới tên *các luật De Morgan* để vinh danh Augustus De Morgan, người đã phát biểu rằng "Cái đối lập của một tổng hợp là hợp thành của các cái đối lập của các phần tử tổng hợp; cái đối lập của một hợp thành là tổng hợp của các cái đối lập của các phần tử thành phần. Do đó $(A, B)$ và $AB$ có $ab$ và $(a, b)$ làm các cái đối lập." [*Trans. Cambridge Philos. Soc.* **10** (1858), 208.] Trong ký hiệu hiện đại hơn, đây là các quy tắc mà chúng ta đã suy ra một cách ngầm định thông qua các bảng chân trị gắn với các phép toán NAND và NOR trong Bảng 1, cụ thể là
$$\begin{aligned}
\overline{x \land y} &= \bar{x} \lor \bar{y}; \tag{11} \\
\overline{x \lor y} &= \bar{x} \land \bar{y}. \tag{12}
\end{aligned}$$
Nhân tiện, W. S. Jevons biết (12) nhưng không biết (11); ông luôn nhất quán viết $\bar{A}B + \bar{B}A + \bar{A}\bar{B}$ thay vì $\bar{A} + \bar{B}$ cho phần bù của $AB$. Thế nhưng De Morgan không phải là người Anh đầu tiên phát biểu các định luật trên. Cả (11) và (12) đều có thể được tìm thấy trong các trước tác đầu thế kỷ 14 của hai triết gia kinh viện, William xứ Ockham [*Summa Logicæ* **2** (1323)] và Walter Burley [*De Puritate Artis Logicæ* (khoảng 1330)].

Các luật De Morgan và một vài đồng nhất thức khác có thể được dùng để biểu diễn $\land$, $\lor$, và $\oplus$ theo nhau:
$$\begin{aligned}
x \land y &= \overline{\bar{x} \lor \bar{y}} = x \oplus y \oplus (x \lor y); \tag{13} \\
x \lor y &= \overline{\bar{x} \land \bar{y}} = x \oplus y \oplus (x \land y); \tag{14} \\
x \oplus y &= (x \lor y) \land \overline{x \land y} = (x \land \bar{y}) \lor (\bar{x} \land y). \tag{15}
\end{aligned}$$
Theo bài tập 7.1.2–77, tất cả các phép tính $x_1 \oplus x_2 \oplus \dots \oplus x_n$ chỉ sử dụng các phép toán $\land$, $\lor$, và $\bar{\phantom{x}}$ đều phải dài ít nhất $4(n - 1)$ bước; do đó, ba phép toán kia không phải là một sự thay thế đặc biệt tốt cho $\oplus$.

**Các hàm $n$ biến.** Một hàm Boole $f(x, y, z)$ của ba biến Boole $x, y, z$ có thể được định nghĩa bởi bảng chân trị $8$ bit của nó là $f(0, 0, 0)f(0, 0, 1)\dots f(1, 1, 1)$; và tổng quát, mỗi hàm Boole $n$ ngôi $f(x_1, \dots, x_n)$ tương ứng với một bảng chân trị $2^n$ bit liệt kê các giá trị liên tiếp của $f(0, \dots, 0, 0)$, $f(0, \dots, 0, 1)$, $f(0, \dots, 1, 0)$, $\dots$, $f(1, \dots, 1, 1)$.

Chúng ta không cần phải nghĩ ra những tên gọi và ký hiệu đặc biệt cho tất cả các hàm này, bởi vì tất cả chúng đều có thể được biểu diễn theo các hàm hai ngôi mà chúng ta đã học. Chẳng hạn, như được nhận xét bởi I. I. Zhegalkin [*Matematicheskiĭ Sbornik* **35** (1928), 311–369], chúng ta luôn có thể viết
$$f(x_1, \dots, x_n) = g(x_1, \dots, x_{n-1}) \oplus h(x_1, \dots, x_{n-1}) \land x_n \tag{16}$$
khi $n > 0$, với các hàm thích hợp $g$ và $h$, bằng cách đặt
$$\begin{aligned}
g(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0); \\
h(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0) \oplus f(x_1, \dots, x_{n-1}, 1).
\end{aligned} \tag{17}$$
(Theo quy ước, phép toán $\land$ có độ ưu tiên cao hơn $\oplus$, vì vậy chúng ta không cần dùng dấu ngoặc đơn để bao quanh công thức con '$h(x_1, \dots, x_{n-1}) \land x_n$' ở vế phải của (16).) Việc lặp lại quá trình này một cách đệ quy trên $g$ và $h$ cho đến khi chúng ta giảm xuống

<!-- [Vol. 4A | Book Page 52 | PDF Page 69] -->
<a id="page-52"></a>

các hàm $0$ ngôi để lại cho chúng ta một biểu thức chỉ liên quan đến các toán tử $\oplus$, $\land$, và một dãy gồm $2^n$ hằng số. Hơn nữa, các hằng số đó thường có thể được rút gọn đi, bởi vì chúng ta có
$$x \land 0 = 0 \qquad\text{và}\qquad x \land 1 = x \oplus 0 = x. \tag{18}$$
Sau khi áp dụng các luật kết hợp và phân phối, cuối cùng chúng ta chỉ cần đến hằng số $0$ nếu $f(x_1, \dots, x_n)$ đồng nhất bằng không, và chỉ cần đến hằng số $1$ nếu $f(0, \dots, 0) = 1$.

Chẳng hạn, chúng ta có thể có
$$\begin{aligned}
f(x, y, z) &= \bigl((1 \oplus 0 \land x) \oplus (0 \oplus 1 \land x) \land y\bigr) \oplus \bigl((0 \oplus 1 \land x) \oplus (1 \oplus 1 \land x) \land y\bigr) \land z \\
&= (1 \oplus x \land y) \oplus (x \oplus y \oplus x \land y) \land z \\
&= 1 \oplus x \land y \oplus x \land z \oplus y \land z \oplus x \land y \land z.
\end{aligned}$$
Và theo quy tắc (5), ta thấy rằng chúng ta đơn giản chỉ còn lại đa thức
$$f(x, y, z) = (1 + xy + xz + yz + xyz) \bmod 2, \tag{19}$$
bởi vì $x \land y = xy$. Lưu ý rằng đa thức này là tuyến tính (có bậc $\le 1$) theo từng biến của nó. Tổng quát, một phép tính tương tự sẽ chỉ ra rằng *bất kỳ* hàm Boole $f(x_1, \dots, x_n)$ nào cũng có một biểu diễn duy nhất như thế này, được gọi là *biểu diễn đa tuyến tính* (multilinear representation) hay *dạng chuẩn tắc loại trừ* (exclusive normal form, hay đa thức Zhegalkin) của nó, vốn là một tổng (theo modulo $2$) của không hoặc nhiều hơn trong số $2^n$ hạng tử khả dĩ $1$, $x_1$, $x_2$, $x_1x_2$, $x_3$, $x_1x_3$, $x_2x_3$, $x_1x_2x_3$, $\dots$, $x_1x_2\dots x_n$.

George Boole đã phân rã các hàm Boole theo một cách khác, thường đơn giản hơn đối với những loại hàm nảy sinh trong thực tế. Thay vì (16), về bản chất ông đã viết
$$f(x_1, \dots, x_n) = \bigl(g(x_1, \dots, x_{n-1}) \land \bar{x}_n\bigr) \lor \bigl(h(x_1, \dots, x_{n-1}) \land x_n\bigr) \tag{20}$$
và gọi nó là "luật khai triển" (law of development — nay thường gọi là khai triển Boole hay khai triển Shannon), trong đó bây giờ chúng ta có đơn giản là
$$\begin{aligned}
g(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0), \\
h(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 1),
\end{aligned} \tag{21}$$
thay vì (17). Việc lặp đi lặp lại thủ tục của Boole, sử dụng luật phân phối (1), và khử các hằng số, để lại cho chúng ta một công thức là một phép tuyển của không hoặc nhiều hơn *các hội sơ cấp đầy đủ* (*minterms*), trong đó mỗi minterm là một phép hội chẳng hạn như $x_1 \land \bar{x}_2 \land \bar{x}_3 \land x_4 \land x_5$ mà trong đó mọi biến hoặc phần bù của nó đều có mặt. Lưu ý rằng một minterm là một hàm Boole chỉ đúng tại đúng một điểm duy nhất.

Ví dụ, hãy xét hàm ít nhiều ngẫu nhiên $f(w, x, y, z)$ có bảng chân trị là
$$1100\,1001\,0000\,1111. \tag{22}$$
Khi hàm này được khai triển bằng cách áp dụng lặp đi lặp lại luật của Boole (20), chúng ta nhận được một phép tuyển gồm tám minterm, một minterm cho mỗi số $1$ trong bảng chân trị:
$$\begin{aligned}
f(w, x, y, z) = (\bar{w} \land \bar{x} \land \bar{y} \land \bar{z}) &\lor (\bar{w} \land \bar{x} \land \bar{y} \land z) \lor (\bar{w} \land x \land \bar{y} \land \bar{z}) \lor (\bar{w} \land x \land y \land z) \\
\lor (w \land x \land \bar{y} \land \bar{z}) &\lor (w \land x \land \bar{y} \land z) \lor (w \land x \land y \land \bar{z}) \lor (w \land x \land y \land z).
\end{aligned} \tag{23}$$

<!-- [Vol. 4A | Book Page 53 | PDF Page 70] -->
<a id="page-53"></a>

Tổng quát, một phép tuyển của các minterm được gọi là một *dạng chuẩn tắc tuyển đầy đủ* (full disjunctive normal form). Mọi hàm Boole đều có thể được biểu diễn theo cách này, và kết quả là duy nhất — tất nhiên là ngoại trừ thứ tự của các minterm. *Chi tiết tỉ mỉ:* Một trường hợp đặc biệt nảy sinh khi $f(x_1, \dots, x_n)$ đồng nhất bằng không. Chúng ta coi '$0$' là một phép tuyển rỗng, không có hạng tử nào, và chúng ta cũng coi '$1$' là một phép hội rỗng, vì cùng những lý do như khi chúng ta đã định nghĩa $\sum_{k=1}^0 a_k = 0$ và $\prod_{k=1}^0 a_k = 1$ trong Mục 1.2.3.

C. S. Peirce đã nhận xét, trong *Amer. J. Math.* **3** (1880), 37–39, rằng mọi hàm Boole cũng có một *dạng chuẩn tắc hội đầy đủ* (full conjunctive normal form), vốn là một phép hội của các "mệnh đề tuyển đầy đủ" ("minclauses" — hay *maxterms*) như $\bar{x}_1 \lor x_2 \lor \bar{x}_3 \lor \bar{x}_4 \lor \bar{x}_5$. Một minclause chỉ bằng $0$ tại duy nhất một điểm; vì vậy mỗi mệnh đề (clause) trong một phép hội như thế giải thích cho một vị trí mà bảng chân trị có giá trị $0$. Chẳng hạn, dạng chuẩn tắc hội đầy đủ của hàm của chúng ta trong (22) và (23) là
$$\begin{aligned}
f(w, x, y, z) = (w \lor x \lor \bar{y} \lor z) &\land (w \lor x \lor \bar{y} \lor \bar{z}) \land (w \lor \bar{x} \lor y \lor \bar{z}) \land (w \lor \bar{x} \lor \bar{y} \lor z) \\
\land (\bar{w} \lor x \lor y \lor z) &\land (\bar{w} \lor x \lor y \lor \bar{z}) \land (\bar{w} \lor x \lor \bar{y} \lor z) \land (\bar{w} \lor x \lor \bar{y} \lor \bar{z}).
\end{aligned} \tag{24}$$

Tuy nhiên, không có gì đáng ngạc nhiên khi chúng ta thường muốn làm việc với các phép tuyển và các phép hội *không* nhất thiết liên quan đến các minterm hoặc minclause đầy đủ. Do đó, tuân theo hệ danh pháp được Paul Bernays giới thiệu trong luận án *Habilitationsschrift* (1918) của ông, nói chung chúng ta gọi một *dạng chuẩn tắc tuyển* (disjunctive normal form) hay "DNF" là *bất kỳ* phép tuyển nào của các phép hội,
$$\bigvee_{j=1}^m \bigwedge_{k=1}^{s_j} u_{jk} = (u_{11} \land \dots \land u_{1s_1}) \lor \dots \lor (u_{m1} \land \dots \land u_{ms_m}), \tag{25}$$
trong đó mỗi $u_{jk}$ là một *chữ* (literal — hay biến đơn/phủ định), cụ thể là một biến $x_i$ hoặc phần bù của nó. Tương tự, bất kỳ phép hội nào của các phép tuyển của các chữ,
$$\bigwedge_{j=1}^m \bigvee_{k=1}^{s_j} u_{jk} = (u_{11} \lor \dots \lor u_{1s_1}) \land \dots \land (u_{m1} \lor \dots \lor u_{ms_m}), \tag{26}$$
được gọi là một *dạng chuẩn tắc hội* (conjunctive normal form), hay viết tắt là "CNF".

Rất nhiều mạch điện được nhúng bên trong các con chip máy tính ngày nay được cấu thành từ "các mảng logic khả trình" (programmable logic arrays — PLA), vốn là các cổng OR của các cổng AND của các tín hiệu đầu vào có thể đã lấy phần bù. Nói cách khác, một PLA về cơ bản tính toán một hoặc nhiều dạng chuẩn tắc tuyển. Những khối lắp ghép như vậy rất nhanh, đa năng, và tương đối rẻ tiền; và thật vậy, các dạng DNF đã đóng một vai trò nổi bật trong kỹ thuật điện kể từ những năm 1950, khi các mạch chuyển mạch được hiện thực hóa bằng các thiết bị tương đối cổ lỗ như rơ-le hoặc đèn chân không. Do đó người ta từ lâu đã quan tâm đến việc tìm các DNF đơn giản nhất cho các lớp hàm Boole, và chúng ta có thể kỳ vọng rằng sự hiểu biết về các dạng chuẩn tắc tuyển sẽ tiếp tục giữ vai trò quan trọng khi công nghệ tiếp tục tiến hóa.

Các hạng tử của một DNF thường được gọi là *các tích kéo theo* (*implicants*), bởi vì tính đúng của bất kỳ hạng tử nào trong một phép tuyển đều kéo theo tính đúng của toàn bộ công thức. Trong một công thức như
$$f(x, y, z) = (x \land \bar{y} \land z) \lor (y \land z) \lor (\bar{x} \land y \land \bar{z}),$$
chẳng hạn, chúng ta biết rằng $f$ đúng khi $x \land \bar{y} \land z$ đúng, cụ thể là khi $(x, y, z) = (1, 0, 1)$. Nhưng hãy lưu ý rằng trong ví dụ này, hạng tử ngắn hơn $x \land z$ hóa ra cũng

<!-- [Vol. 4A | Book Page 54 | PDF Page 71] -->
<a id="page-54"></a>

là một implicant của $f$, mặc dù không được viết ra một cách tường minh, bởi vì hạng tử bổ sung $y \land z$ làm cho hàm nhận giá trị đúng bất cứ khi nào $x = z = 1$, bất kể giá trị của $y$. Tương tự, $\bar{x} \land y$ là một implicant của hàm cụ thể này. Vì vậy chúng ta cũng có thể làm việc với công thức đơn giản hơn là
$$f(x, y, z) = (x \land z) \lor (y \land z) \lor (\bar{x} \land y). \tag{27}$$
Tại thời điểm này, không thể xóa thêm gì nữa bên trong các implicant, bởi vì cả $x$, $y$, $z$ lẫn $\bar{x}$ đều không phải là một điều kiện đủ mạnh để kéo theo tính đúng của $f$.

Một implicant không thể được rút gọn thêm nữa bằng cách loại bỏ bất kỳ chữ (literal) nào của nó mà không làm cho nó trở nên quá yếu được gọi là một *tích kéo theo nguyên tố* (*prime implicant* — hay *hạng tử nguyên tố*), theo thuật ngữ của W. V. Quine trong *AMM* **59** (1952), 521–531.

Các khái niệm cơ bản này có lẽ có thể được hiểu dễ dàng nhất nếu chúng ta đơn giản hóa ký hiệu và áp dụng một góc nhìn hình học hơn. Chúng ta có thể viết đơn giản là '$f(x)$' thay vì $f(x_1, \dots, x_n)$, và xem $x$ như một vectơ, hoặc như một xâu nhị phân $x_1\dots x_n$ có độ dài $n$. Ví dụ, các xâu $wxyz$ mà tại đó hàm của (22) nhận giá trị đúng là
$$\{0000, 0001, 0100, 0111, 1100, 1101, 1110, 1111\}, \tag{28}$$
và chúng ta có thể hình dung chúng như tám điểm trong khối siêu lập phương $4$ chiều $2 \times 2 \times 2 \times 2$. Tám điểm trong (28) tương ứng với các implicant minterm hiện diện tường minh trong dạng chuẩn tắc tuyển đầy đủ (23); nhưng không có implicant nào trong số đó thực sự là nguyên tố. Chẳng hạn, hai điểm đầu tiên của (28) tạo thành khối siêu lập phương con (subcube) $000{*}$, và bốn điểm cuối cùng cấu thành khối siêu lập phương con $11{*}{*}$, nếu chúng ta sử dụng các dấu hoa thị để biểu thị "các ký tự đại diện" (wild cards) giống như chúng ta đã làm khi thảo luận về các truy vấn cơ sở dữ liệu trong Mục 6.5; do đó $\bar{w} \land \bar{x} \land \bar{y}$ là một implicant của $f$, và $w \land x$ cũng vậy. Tương tự, chúng ta có thể thấy rằng khối siêu lập phương con $0{*}00$ chiếm hai trong số tám điểm trong (28), làm cho $\bar{w} \land \bar{y} \land \bar{z}$ trở thành một implicant.

Tổng quát, mỗi prime implicant tương ứng theo cách này với một khối siêu lập phương con *cực đại* (maximal subcube) nằm trọn bên trong tập hợp các điểm làm cho $f$ đúng. (Khối siêu lập phương con là cực đại theo nghĩa là nó không được chứa trong bất kỳ khối siêu lập phương con lớn hơn nào có cùng tính chất; chúng ta không thể thay thế bất kỳ bit tường minh nào của nó bằng một dấu hoa thị. Một khối siêu lập phương con cực đại có số lượng dấu hoa thị cực đại, do đó có số lượng tọa độ bị ràng buộc cực tiểu, và vì thế có số lượng biến cực tiểu trong implicant tương ứng.) Các khối siêu lập phương con cực đại của tám điểm trong (28) là
$$000{*},\ 0{*}00,\ {*}100,\ {*}111,\ 11{*}{*}; \tag{29}$$
vì vậy các prime implicant của hàm $f(w, x, y, z)$ trong (23) là
$$(\bar{w} \land \bar{x} \land \bar{y}) \lor (\bar{w} \land \bar{y} \land \bar{z}) \lor (x \land \bar{y} \land \bar{z}) \lor (x \land y \land z) \lor (w \land x). \tag{30}$$
*Dạng nguyên tố tuyển* (disjunctive prime form) của một hàm Boole là phép tuyển của tất cả các prime implicant của nó. Bài tập 30 chứa một thuật toán tìm tất cả các prime implicant của một hàm cho trước, dựa trên một danh sách các điểm mà tại đó hàm nhận giá trị đúng.

Chúng ta có thể định nghĩa một *mệnh đề nguyên tố* (*prime clause* — hay *prime implicate*) theo một cách hoàn toàn tương tự: Nó là một mệnh đề tuyển được kéo theo bởi $f$, không có mệnh đề con nào có cùng tính chất. Và *dạng nguyên tố hội* (conjunctive prime form) của $f$ là phép hội của tất cả các mệnh đề nguyên tố của nó. (Một ví dụ xuất hiện trong bài tập 19.)

<!-- [Vol. 4A | Book Page 55 | PDF Page 72] -->
<a id="page-55"></a>

Trong nhiều trường hợp đơn giản, dạng nguyên tố tuyển chính là dạng chuẩn tắc tuyển ngắn nhất có thể mà một hàm có thể có. Nhưng chúng ta thường có thể làm tốt hơn, bởi vì chúng ta có thể phủ tất cả các điểm cần thiết chỉ bằng một vài khối siêu lập phương con cực đại. Ví dụ, prime implicant $(y \land z)$ là không cần thiết trong (27). Và trong biểu thức (30) chúng ta không cần cả hai hạng tử $(\bar{w} \land \bar{y} \land \bar{z})$ và $(x \land \bar{y} \land \bar{z})$; chỉ một trong hai là đủ, khi có mặt các hạng tử còn lại.

Thật không may, chúng ta sẽ thấy trong Mục 7.9 rằng nhiệm vụ tìm một dạng chuẩn tắc tuyển ngắn nhất là bài toán NP-khó (NP-hard), do đó khá khó khăn trong trường hợp tổng quát. Nhưng nhiều lối tắt hữu ích đã được phát triển cho các bài toán đủ nhỏ, và chúng được giải thích rất rõ trong cuốn sách *Introduction to the Theory of Switching Circuits* của E. J. McCluskey (New York: McGraw–Hill, 1965). Về những phát triển sau này, xem Petr Fišer và Jan Hlavička, *Computing and Informatics* **22** (2003), 19–51.

Tuy nhiên, có một trường hợp đặc biệt quan trọng mà đối với nó DNF ngắn nhất dễ dàng được đặc trưng hóa. Một hàm Boole được gọi là *đơn điệu* (monotone) hay *dương* (positive) nếu giá trị của nó không thay đổi từ $1$ sang $0$ khi bất kỳ biến nào của nó thay đổi từ $0$ sang $1$. Nói cách khác, $f$ là đơn điệu khi và chỉ khi $f(x) \le f(y)$ bất cứ khi nào $x \subseteq y$, trong đó xâu bit $x = x_1\dots x_n$ được xem là được chứa trong hoặc bằng xâu bit $y = y_1\dots y_n$ khi và chỉ khi $x_j \le y_j$ với mọi $j$. Một điều kiện tương đương (xem bài tập 21) là hàm $f$ hoặc là hàm hằng hoặc có thể được biểu diễn hoàn toàn theo $\land$ và $\lor$, mà không có phép lấy phần bù.

**Định lý Q.** *Dạng chuẩn tắc tuyển ngắn nhất của một hàm Boole đơn điệu là dạng nguyên tố tuyển của nó.*

*Chứng minh.* [W. V. Quine, *Boletín de la Sociedad Matemática Mexicana* **10** (1953), 64–70.] Giả sử $f(x_1, \dots, x_n)$ là đơn điệu, và gọi $u_1 \land \dots \land u_s$ là một trong các prime implicant của nó. Chúng ta không thể có, chẳng hạn, $u_1 = \bar{x}_i$, bởi vì trong trường hợp đó hạng tử ngắn hơn $u_2 \land \dots \land u_s$ cũng sẽ là một implicant, do tính đơn điệu. Vì vậy không có prime implicant nào chứa một chữ lấy phần bù.

Bây giờ nếu chúng ta đặt $u_1 \leftarrow \dots \leftarrow u_s \leftarrow 1$ và tất cả các biến khác bằng $0$, giá trị của $f$ sẽ bằng $1$, nhưng tất cả các prime implicant khác của $f$ đều sẽ triệt tiêu. Do đó $u_1 \land \dots \land u_s$ phải nằm trong mọi DNF ngắn nhất, bởi vì mọi implicant của một DNF ngắn nhất hiển nhiên đều là nguyên tố. $\blacksquare$

**Hệ quả Q.** *Một dạng chuẩn tắc tuyển là dạng nguyên tố tuyển của một hàm Boole đơn điệu khi và chỉ khi nó không có chữ lấy phần bù nào và không có implicant nào của nó được chứa trong một implicant khác.* $\blacksquare$

**Tính thỏa mãn được (Satisfiability).** Một hàm Boole được gọi là *thỏa mãn được* (satisfiable) nếu nó không đồng nhất bằng không — tức là, nếu nó có ít nhất một implicant. Bài toán mở nổi tiếng nhất trong toàn bộ ngành khoa học máy tính là tìm một cách hiệu quả để quyết định xem một hàm Boole cho trước là thỏa mãn được hay không thỏa mãn được (unsatisfiable). Chính xác hơn, chúng ta đặt câu hỏi: Có tồn tại một thuật toán nhận đầu vào là một công thức Boole có độ dài $N$ và kiểm tra tính thỏa mãn được của nó, luôn đưa ra câu trả lời đúng sau khi thực hiện tối đa $N^{O(1)}$ bước hay không?

Khi bạn nghe về bài toán này lần đầu tiên, bạn có thể bị cám dỗ hỏi ngược lại một câu hỏi của riêng mình: "Cái gì cơ? Ông nói nghiêm túc đấy à, rằng các nhà khoa học máy tính vẫn chưa tìm ra cách để làm một việc đơn giản như vậy sao?"

<!-- [Vol. 4A | Book Page 56 | PDF Page 73] -->
<a id="page-56"></a>

Vâng, nếu bạn nghĩ việc kiểm tra tính thỏa mãn được là tầm thường, xin hãy cho chúng tôi biết phương pháp của bạn. Chúng tôi đồng ý rằng bài toán không phải lúc nào cũng khó; chẳng hạn, nếu công thức đã cho chỉ liên quan đến $30$ biến Boole, một phép thử vét cạn gồm $2^{30}$ trường hợp — tức là khoảng một tỷ trường hợp — quả thực sẽ giải quyết xong vấn đề. Nhưng một số lượng khổng lồ các bài toán thực tế hiện vẫn đang chờ lời giải có thể được phát biểu dưới dạng các hàm Boole với, giả sử, $100$ biến, bởi vì logic toán học là một cách thức vô cùng mạnh mẽ để diễn đạt các khái niệm. Và các nghiệm cho những bài toán đó tương ứng với các vectơ $x = x_1\dots x_{100}$ sao cho $f(x) = 1$. Vì vậy một lời giải thực sự hiệu quả cho bài toán thỏa mãn được sẽ là một thành tựu tuyệt vời.

Có ít nhất một nghĩa mà theo đó việc kiểm tra tính thỏa mãn được là chuyện dễ như trở bàn tay: Nếu hàm $f(x_1, \dots, x_n)$ được chọn ngẫu nhiên, sao cho tất cả các bảng chân trị $2^n$ bit đều có khả năng xảy ra ngang nhau, thì $f$ hầu như chắc chắn là thỏa mãn được, và chúng ta có thể tìm thấy một $x$ với $f(x) = 1$ sau khi thực hiện ít hơn $2$ phép thử (xét trung bình). Nó giống như việc tung một đồng xu cho đến khi xuất hiện mặt ngửa; chúng ta hiếm khi phải đợi lâu. Nhưng cái bẫy, tất nhiên, nằm ở chỗ các bài toán thực tế không có bảng chân trị ngẫu nhiên.

Được rồi, cứ cho là việc kiểm tra tính thỏa mãn được quả thực có vẻ khó nhằn, trong trường hợp tổng quát. Trên thực tế, tính thỏa mãn được hóa ra vẫn khó ngay cả khi chúng ta cố gắng đơn giản hóa nó bằng cách yêu cầu hàm Boole phải được trình bày dưới dạng một "công thức ở dạng 3CNF" — cụ thể là một dạng chuẩn tắc hội chỉ có *ba* chữ (literals) trong mỗi mệnh đề:
$$f(x_1, \dots, x_n) = (t_1 \lor u_1 \lor v_1) \land (t_2 \lor u_2 \lor v_2) \land \dots \land (t_m \lor u_m \lor v_m). \tag{31}$$
Ở đây mỗi $t_j$, $u_j$, và $v_j$ là $x_k$ hoặc $\bar{x}_k$ với một $k$ nào đó. Bài toán quyết định tính thỏa mãn được cho các công thức ở dạng 3CNF được gọi là "3SAT", và bài tập 39 giải thích tại sao nó không thực sự dễ hơn bài toán thỏa mãn được nói chung.

Chúng ta sẽ bắt gặp nhiều ví dụ về các bài toán 3SAT hóc búa, đặc biệt là trong Mục 7.9, nơi việc kiểm tra tính thỏa mãn được sẽ được thảo luận hết sức chi tiết. Tuy nhiên, tình huống có một chút kỳ lạ, bởi vì một công thức cần phải tương đối dài trước khi chúng ta cần phải đắn đo suy nghĩ về tính thỏa mãn được của nó. Chẳng hạn, công thức không thỏa mãn được ngắn nhất ở dạng 3CNF là $(x \lor x \lor x) \land (\bar{x} \lor \bar{x} \lor \bar{x})$; nhưng nó hiển nhiên chẳng phải là thử thách gì đối với trí tuệ. Chúng ta sẽ không gặp sóng gió trừ khi ba chữ $t_j$, $u_j$, $v_j$ của một mệnh đề tương ứng với ba biến khác nhau. Và trong trường hợp đó, mỗi mệnh đề loại trừ đúng $1/8$ số khả năng, bởi vì bảy thiết lập khác nhau của $(t_j, u_j, v_j)$ sẽ làm cho nó đúng. Hệ quả là mọi công thức 3CNF như vậy có tối đa bảy mệnh đề đều tự động thỏa mãn được, và một thiết lập ngẫu nhiên cho các biến của nó sẽ thành công với xác suất $\ge 1 - 7/8 = 1/8$.

Do đó, công thức thú vị ngắn nhất ở dạng 3CNF có ít nhất tám mệnh đề. Và trên thực tế, một công thức $8$ mệnh đề thú vị thực sự tồn tại, dựa trên thiết kế khối kết hợp (associative block design) của R. L. Rivest mà chúng ta đã xem xét trong 6.5–(13):
$$\begin{aligned}
(x_2 \lor x_3 \lor \bar{x}_4) &\land (x_1 \lor x_3 \lor x_4) \land (\bar{x}_1 \lor x_2 \lor x_4) \land (\bar{x}_1 \lor \bar{x}_2 \lor x_3) \\
&\land (\bar{x}_2 \lor \bar{x}_3 \lor x_4) \land (\bar{x}_1 \lor \bar{x}_3 \lor \bar{x}_4) \land (x_1 \lor \bar{x}_2 \lor \bar{x}_4) \land (x_1 \lor x_2 \lor \bar{x}_3).
\end{aligned} \tag{32}$$
Bất kỳ bảy mệnh đề nào trong số tám mệnh đề này đều thỏa mãn được, theo đúng hai cách, và chúng ép buộc giá trị của ba biến; chẳng hạn, bảy mệnh đề đầu tiên kéo theo rằng chúng ta có $x_1x_2x_3 = 001$. Nhưng tập hợp đầy đủ gồm tám mệnh đề không thể được thỏa mãn đồng thời.

<!-- [Vol. 4A | Book Page 57 | PDF Page 74] -->
<a id="page-57"></a>

**Các trường hợp đặc biệt đơn giản.** Hai lớp công thức Boole quan trọng đã được xác định mà đối với chúng bài toán thỏa mãn được hóa ra lại khá dễ. Các trường hợp đặc biệt này nảy sinh khi dạng chuẩn tắc hội đang được kiểm tra bao gồm hoàn toàn "các mệnh đề Horn" (Horn clauses) hoặc hoàn toàn "các mệnh đề Krom" (Krom clauses). Một *mệnh đề Horn* là một phép OR của các chữ trong đó tất cả hoặc gần như tất cả các chữ đều lấy phần bù — tối đa một trong các chữ của nó là một biến thuần túy, không có gạch ngang trên đầu. Một *mệnh đề Krom* là một phép OR của đúng hai chữ. Do đó, ví dụ,
$$\bar{x} \lor \bar{y}, \qquad w \lor \bar{y} \lor \bar{z}, \qquad \bar{u} \lor \bar{v} \lor \bar{w} \lor \bar{x} \lor \bar{y} \lor z, \qquad\text{và}\qquad x$$
là các ví dụ về các mệnh đề Horn; và
$$x \lor x, \qquad \bar{x} \lor \bar{x}, \qquad \bar{x} \lor \bar{y}, \qquad x \lor \bar{y}, \qquad \bar{x} \lor y, \qquad\text{và}\qquad x \lor y$$
là các ví dụ về các mệnh đề Krom, trong đó chỉ có ví dụ cuối cùng là không đồng thời là một mệnh đề Horn. (Ví dụ đầu tiên đủ tiêu chuẩn bởi vì $x \lor x = x$.) Lưu ý rằng một mệnh đề Horn được phép chứa số lượng chữ tùy ý, nhưng khi chúng ta tự giới hạn mình trong các mệnh đề Krom thì về bản chất chúng ta đang xét bài toán 2SAT. Trong cả hai trường hợp chúng ta sẽ thấy rằng tính thỏa mãn được có thể được quyết định trong thời gian tuyến tính — tức là, bằng cách chỉ thực hiện $O(N)$ bước đơn giản, khi cho trước một công thức có độ dài $N$.

Hãy xét các mệnh đề Horn trước. Tại sao chúng lại dễ xử lý đến vậy? Lý do chính là một mệnh đề như $\bar{u} \lor \bar{v} \lor \bar{w} \lor \bar{x} \lor \bar{y} \lor z$ có thể được viết lại dưới dạng $\neg(u \land v \land w \land x \land y) \lor z$, vốn tương đương với
$$u \land v \land w \land x \land y \implies z.$$
Nói cách khác, nếu $u$, $v$, $w$, $x$, và $y$ đều đúng, thì $z$ cũng phải đúng. Vì lý do này, các mệnh đề Horn tham số hóa đã được chọn làm cơ chế nền tảng cơ bản của ngôn ngữ lập trình có tên là Prolog. Hơn nữa có một cách dễ dàng để đặc trưng hóa chính xác những hàm Boole nào có thể được biểu diễn hoàn toàn bằng các mệnh đề Horn:

**Định lý H.** *Hàm Boole $f(x_1, \dots, x_n)$ biểu diễn được dưới dạng một phép hội của các mệnh đề Horn khi và chỉ khi*
$$f(x_1, \dots, x_n) = f(y_1, \dots, y_n) = 1 \quad\text{kéo theo}\quad f(x_1 \land y_1, \dots, x_n \land y_n) = 1 \tag{33}$$
*với mọi giá trị Boole $x_j$ và $y_j$.*

*Chứng minh.* [Alfred Horn, *J. Symbolic Logic* **16** (1951), 14–21, Bổ đề 7.] Nếu chúng ta có $x_0 \lor \bar{x}_1 \lor \dots \lor \bar{x}_k = 1$ và $y_0 \lor \bar{y}_1 \lor \dots \lor \bar{y}_k = 1$, thì
$$\begin{aligned}
(x_0 \land y_0) &\lor \overline{x_1 \land y_1} \lor \dots \lor \overline{x_k \land y_k} \\
&= (x_0 \lor \bar{x}_1 \lor \bar{y}_1 \lor \dots \lor \bar{x}_k \lor \bar{y}_k) \land (y_0 \lor \bar{x}_1 \lor \bar{y}_1 \lor \dots \lor \bar{x}_k \lor \bar{y}_k) \\
&\ge (x_0 \lor \bar{x}_1 \lor \dots \lor \bar{x}_k) \land (y_0 \lor \bar{y}_1 \lor \dots \lor \bar{y}_k) = 1;
\end{aligned}$$
và một phép tính tương tự (nhưng đơn giản hơn) áp dụng khi các chữ không gạch đầu $x_0$ và $y_0$ không có mặt. Do đó mọi phép hội của các mệnh đề Horn đều thỏa mãn (33).

Ngược lại, điều kiện (33) kéo theo rằng mọi mệnh đề nguyên tố của $f$ đều là một mệnh đề Horn (xem bài tập 44). $\blacksquare$

<!-- [Vol. 4A | Book Page 58 | PDF Page 75] -->
<a id="page-58"></a>

Chúng ta hãy nói rằng một *hàm Horn* (Horn function) là một hàm Boole thỏa mãn điều kiện (33), và hãy gọi nó là *xác định* (definite) nếu nó thỏa mãn thêm điều kiện $f(1, \dots, 1) = 1$. Dễ thấy rằng một phép hội của các mệnh đề Horn là xác định khi và chỉ khi mỗi mệnh đề có *đúng* một chữ không gạch đầu, bởi vì chỉ có một mệnh đề hoàn toàn âm như $\bar{x} \lor \bar{y}$ mới bị sai nếu tất cả các biến đều đúng. Các hàm Horn xác định hơi đơn giản hơn một chút để làm việc so với các hàm Horn nói chung, bởi vì chúng hiển nhiên luôn thỏa mãn được. Do đó, theo Định lý H, chúng có một vectơ nhỏ nhất duy nhất $x$ sao cho $f(x) = 1$, cụ thể là phép AND theo từng bit của tất cả các vectơ thỏa mãn tất cả các mệnh đề. *Lõi* (core) của một hàm Horn xác định là tập hợp tất cả các biến $x_j$ nhận giá trị đúng trong vectơ nhỏ nhất $x$ này. Lưu ý rằng các biến trong lõi phải đúng bất cứ khi nào $f$ đúng, vì vậy về bản chất chúng ta có thể tách chúng ra làm nhân tử chung.

Các hàm Horn xác định nảy sinh theo nhiều cách, chẳng hạn như trong việc phân tích các trò chơi (xem các bài tập 51 và 52). Một ví dụ thú vị khác đến từ công nghệ trình biên dịch. Hãy xét văn phạm điển hình (nhưng đã được đơn giản hóa) sau đây cho các biểu thức đại số trong một ngôn ngữ lập trình:
$$\begin{aligned}
\langle\text{expression}\rangle &\to \langle\text{term}\rangle \mid \langle\text{expression}\rangle\,\texttt{+}\,\langle\text{term}\rangle \mid \langle\text{expression}\rangle\,\texttt{-}\,\langle\text{term}\rangle \\
\langle\text{term}\rangle &\to \langle\text{factor}\rangle \mid \texttt{-}\,\langle\text{factor}\rangle \mid \langle\text{term}\rangle\,\texttt{*}\;\langle\text{factor}\rangle \mid \langle\text{term}\rangle\,\texttt{/}\,\langle\text{factor}\rangle \\
\langle\text{factor}\rangle &\to \langle\text{variable}\rangle \mid \langle\text{constant}\rangle \mid \texttt{(}\,\langle\text{expression}\rangle\,\texttt{)} \\
\langle\text{variable}\rangle &\to \langle\text{letter}\rangle \mid \langle\text{variable}\rangle\langle\text{letter}\rangle \mid \langle\text{variable}\rangle\langle\text{digit}\rangle \\
\langle\text{letter}\rangle &\to \texttt{a} \mid \texttt{b} \mid \texttt{c} \\
\langle\text{constant}\rangle &\to \langle\text{digit}\rangle \mid \langle\text{constant}\rangle\langle\text{digit}\rangle \\
\langle\text{digit}\rangle &\to \texttt{0} \mid \texttt{1}
\end{aligned} \tag{34}$$
Chẳng hạn, xâu `\texttt{a/(-b0-10)+cc*cc}` đáp ứng cú pháp cho $\langle\text{expression}\rangle$ (biểu thức) và sử dụng mỗi quy tắc văn phạm ít nhất một lần.

Giả sử chúng ta muốn biết những cặp ký tự nào có thể xuất hiện cạnh nhau trong các biểu thức như vậy. Các mệnh đề Horn xác định cung cấp câu trả lời, bởi vì chúng ta có thể thiết lập bài toán như sau: Cho các đại lượng `\texttt{Xx}`, `\texttt{xX}`, và `\texttt{xy}` biểu thị các "mệnh đề" Boole, trong đó `\texttt{X}` là một trong các ký hiệu $\{\texttt{E}, \texttt{T}, \texttt{F}, \texttt{V}, \texttt{L}, \texttt{C}, \texttt{D}\}$ đại diện lần lượt cho $\langle\text{expression}\rangle, \langle\text{term}\rangle, \dots, \langle\text{digit}\rangle$, và trong đó `\texttt{x}` và `\texttt{y}` là các ký hiệu trong tập hợp $\{\texttt{+}, \texttt{-}, \texttt{*}, \texttt{/}, \texttt{(}, \texttt{)}, \texttt{a}, \texttt{b}, \texttt{c}, \texttt{0}, \texttt{1}\}$. Mệnh đề `\texttt{Xx}` có nghĩa là, "`\texttt{X}` có thể kết thúc bằng `\texttt{x}`"; tương tự, `\texttt{xX}` có nghĩa là, "`\texttt{X}` có thể bắt đầu bằng `\texttt{x}`"; và `\texttt{xy}` có nghĩa là, "Ký tự `\texttt{x}` có thể được theo sau ngay lập tức bởi `\texttt{y}` trong một biểu thức." (Có tất cả $7 \times 11 + 11 \times 7 + 11 \times 11 = 275$ mệnh đề.) Khi đó chúng ta có thể viết
$$\begin{alignedat}{5}
\texttt{xT} &\implies \texttt{xE} &\qquad &\implies \texttt{-T} &\qquad \texttt{xC} &\implies \texttt{xF} &\qquad \texttt{Vx} \land \texttt{yL} &\implies \texttt{xy} &\qquad &\implies \texttt{Lc} \\
\texttt{Tx} &\implies \texttt{Ex} &\qquad \texttt{xF} &\implies \texttt{-x} &\qquad \texttt{Cx} &\implies \texttt{Fx} &\qquad \texttt{Vx} \land \texttt{yD} &\implies \texttt{xy} &\qquad \texttt{xD} &\implies \texttt{xC} \\
\texttt{Ex} &\implies \texttt{x+} &\qquad \texttt{Tx} &\implies \texttt{x*} &\qquad &\implies \texttt{(F} &\qquad \texttt{Dx} &\implies \texttt{Vx} &\qquad \texttt{Dx} &\implies \texttt{Cx} \\
\texttt{xT} &\implies \texttt{+x} &\qquad \texttt{xF} &\implies \texttt{*x} &\qquad \texttt{xE} &\implies \texttt{(x} &\qquad &\implies \texttt{aL} &\qquad \texttt{Cx} \land \texttt{yD} &\implies \texttt{xy} \\
\texttt{Ex} &\implies \texttt{x-} &\qquad \texttt{Tx} &\implies \texttt{x/} &\qquad \texttt{Ex} &\implies \texttt{x)} &\qquad &\implies \texttt{La} &\qquad &\implies \texttt{0D} \\
\texttt{xT} &\implies \texttt{-x} &\qquad \texttt{xF} &\implies \texttt{/x} &\qquad &\implies \texttt{F)} &\qquad &\implies \texttt{bL} &\qquad &\implies \texttt{D0} \\
\texttt{xF} &\implies \texttt{xT} &\qquad \texttt{xV} &\implies \texttt{xF} &\qquad \texttt{xL} &\implies \texttt{xV} &\qquad &\implies \texttt{Lb} &\qquad &\implies \texttt{1D} \\
\texttt{Fx} &\implies \texttt{Tx} &\qquad \texttt{Vx} &\implies \texttt{Fx} &\qquad \texttt{Lx} &\implies \texttt{Vx} &\qquad &\implies \texttt{cL} &\qquad &\implies \texttt{D1}
\end{alignedat} \tag{35}$$
trong đó `\texttt{x}` và `\texttt{y}` chạy qua mười một ký hiệu kết thúc $\{\texttt{+}, \dots, \texttt{1}\}$. Đặc tả sơ lược này cung cấp cho chúng ta tổng cộng $24 \times 11 + 3 \times 11 \times 11 + 13 \times 1 = 640$ mệnh đề

<!-- [Vol. 4A | Book Page 59 | PDF Page 76] -->
<a id="page-59"></a>

Horn xác định, mà chúng ta có thể viết tường minh một cách hình thức là
$$(\overline{\texttt{+T}} \lor \texttt{+E}) \land (\overline{\texttt{-T}} \lor \texttt{-E}) \land \dots \land (\overline{\texttt{V+}} \lor \overline{\texttt{0L}} \lor \texttt{+0}) \land \dots \land (\texttt{D1})$$
nếu chúng ta thích ký hiệu khó hiểu của đại số Boole hơn quy ước $\implies$ của (35).

Tại sao chúng ta lại làm điều này? Bởi vì *lõi của tất cả các mệnh đề này chính là tập hợp tất cả các mệnh đề nhận giá trị đúng trong văn phạm cụ thể này*. Ví dụ, người ta có thể kiểm chứng rằng `\texttt{-E}` là đúng, do đó các ký hiệu `\texttt{(-}` có thể xuất hiện cạnh nhau bên trong một biểu thức; nhưng các cặp ký hiệu `\texttt{++}` và `\texttt{*-}` thì không thể (xem bài tập 46).

Hơn nữa, chúng ta có thể tìm lõi của bất kỳ tập hợp các mệnh đề Horn xác định cho trước nào mà không gặp nhiều khó khăn. Chúng ta chỉ cần bắt đầu với các mệnh đề xuất hiện một mình ở vế phải của $\implies$ khi vế trái rỗng; mười ba mệnh đề thuộc loại đó xuất hiện trong (35). Và một khi chúng ta khẳng định tính đúng của các mệnh đề đó, chúng ta có thể tìm thấy một hoặc nhiều mệnh đề mà vế trái của chúng nay đã được biết là đúng. Do đó vế phải của chúng cũng thuộc về lõi, và chúng ta có thể tiếp tục theo cùng cách như vậy. Toàn bộ thủ tục khá giống với việc để nước chảy xuống đồi cho đến khi nó tìm được mức cân bằng thích hợp của mình. Trên thực tế, khi chúng ta chọn các cấu trúc dữ liệu thích hợp, quá trình chảy xuôi đồi này diễn ra khá nhanh, chỉ đòi hỏi $O(N + n)$ bước, khi $N$ biểu thị tổng độ dài của các mệnh đề và $n$ là số lượng biến mệnh đề. (Ở đây chúng ta giả sử rằng tất cả các mệnh đề đã được khai triển tường minh, chứ không viết tắt theo các tham số như `\texttt{x}` và `\texttt{y}` ở trên. Các kỹ thuật chứng minh định lý tinh vi hơn hiện có sẵn để xử lý các mệnh đề tham số hóa, nhưng chúng nằm ngoài phạm vi cuộc thảo luận hiện tại của chúng ta.)

**Thuật toán C** (*Tính toán lõi cho các mệnh đề Horn xác định*). Cho một tập hợp $P$ gồm các biến mệnh đề và một tập hợp $C$ gồm các mệnh đề, mỗi mệnh đề có dạng
$$u_1 \land \dots \land u_k \implies v \qquad\text{trong đó } k \ge 0\text{ và }\{u_1, \dots, u_k, v\} \subseteq P, \tag{36}$$
thuật toán này tìm tập hợp $Q \subseteq P$ gồm tất cả các biến mệnh đề nhất thiết phải đúng bất cứ khi nào tất cả các mệnh đề đều đúng.

Chúng ta sử dụng các cấu trúc dữ liệu sau đây cho các mệnh đề $c$, các biến mệnh đề $p$, và các giả thiết $h$, trong đó một "giả thiết" (hypothesis) là sự xuất hiện của một biến mệnh đề ở vế trái của một mệnh đề:
- `CONCLUSION(c)` là biến mệnh đề ở bên phải của mệnh đề $c$;
- `COUNT(c)` là số lượng giả thiết của $c$ chưa được khẳng định;
- `TRUTH(p)` bằng $1$ nếu $p$ đã được biết là đúng, ngược lại bằng $0$;
- `LAST(p)` là giả thiết cuối cùng mà trong đó $p$ xuất hiện;
- `CLAUSE(h)` là mệnh đề mà $h$ xuất hiện ở bên trái;
- `PREV(h)` là giả thiết trước đó chứa biến mệnh đề của $h$.

Chúng ta cũng duy trì một ngăn xếp $S_0, S_1, \dots, S_{s-1}$ chứa tất cả các biến mệnh đề đã được biết là đúng nhưng chưa được khẳng định (asserted).

- **C1.** [Khởi tạo.] Đặt $\text{LAST}(p) \leftarrow \Lambda$ và $\text{TRUTH}(p) \leftarrow 0$ cho mỗi biến mệnh đề $p$. Đồng thời đặt $s \leftarrow 0$, để ngăn xếp rỗng. Sau đó với mỗi mệnh đề $c$, có dạng (36), đặt $\text{CONCLUSION}(c) \leftarrow v$ và $\text{COUNT}(c) \leftarrow k$. Nếu $k = 0$ và

<!-- [Vol. 4A | Book Page 60 | PDF Page 77] -->
<a id="page-60"></a>

  $\text{TRUTH}(v) = 0$, đặt $\text{TRUTH}(v) \leftarrow 1$, $S_s \leftarrow v$, và $s \leftarrow s + 1$. Ngược lại, với $1 \le j \le k$, tạo một bản ghi giả thiết $h$ và đặt $\text{CLAUSE}(h) \leftarrow c$, $\text{PREV}(h) \leftarrow \text{LAST}(u_j)$, $\text{LAST}(u_j) \leftarrow h$.
- **C2.** [Chuẩn bị khẳng định $p$.] Kết thúc thuật toán nếu $s = 0$; lõi mong muốn lúc này bao gồm tất cả các biến mệnh đề có `TRUTH` đã được đặt bằng $1$. Ngược lại, đặt $s \leftarrow s - 1$, $p \leftarrow S_s$, và $h \leftarrow \text{LAST}(p)$.
- **C3.** [Xong với các giả thiết?] Nếu $h = \Lambda$, quay lại C2.
- **C4.** [Xác nhận $h$.] Đặt $c \leftarrow \text{CLAUSE}(h)$ và $\text{COUNT}(c) \leftarrow \text{COUNT}(c) - 1$. Nếu giá trị mới của $\text{COUNT}(c)$ vẫn khác không, chuyển sang bước C6.
- **C5.** [Suy ra $\text{CONCLUSION}(c)$.] Đặt $p \leftarrow \text{CONCLUSION}(c)$. Nếu $\text{TRUTH}(p) = 0$, đặt $\text{TRUTH}(p) \leftarrow 1$, $S_s \leftarrow p$, $s \leftarrow s + 1$.
- **C6.** [Lặp trên $h$.] Đặt $h \leftarrow \text{PREV}(h)$ và quay lại C3. $\blacksquare$

Hãy lưu ý cách các cấu trúc dữ liệu phối hợp với nhau mượt mà như thế nào, tránh mọi nhu cầu phải tìm kiếm một vị trí để tạo tiến triển trong quá trình tính toán. Thuật toán C tương tự ở nhiều khía cạnh với Thuật toán 2.2.3T (sắp xếp tôpô), vốn là ví dụ đầu tiên về cấu trúc dữ liệu đa liên kết mà chúng ta đã thảo luận từ lâu trong Chương 2; trên thực tế, chúng ta có thể xem Thuật toán 2.2.3T như trường hợp đặc biệt của Thuật toán C trong đó mỗi biến mệnh đề xuất hiện ở vế phải của đúng một mệnh đề. (Xem bài tập 47.)

Bài tập 48 chỉ ra rằng một sửa đổi nhỏ của Thuật toán C giải quyết được bài toán thỏa mãn được cho các mệnh đề Horn nói chung. Thảo luận sâu hơn có thể được tìm thấy trong các bài báo của W. F. Dowling và J. H. Gallier, *J. Logic Programming* **1** (1984), 267–284; M. G. Scutellà, *J. Logic Programming* **8** (1990), 265–273.

Bây giờ chúng ta chuyển sang các hàm Krom và bài toán 2SAT. Một lần nữa lại có một thuật toán thời gian tuyến tính; nhưng một lần nữa, có lẽ chúng ta có thể cảm nhận giá trị của nó tốt nhất nếu trước hết nhìn vào một ứng dụng đã được đơn giản hóa nhưng mang tính thực tế. Hãy giả sử rằng bảy diễn viên hài độc thoại mỗi người đã đồng ý thực hiện các buổi biểu diễn một đêm tại hai trong số năm khách sạn trong suốt một lễ hội kéo dài ba ngày, nhưng mỗi người trong số họ chỉ rảnh vào hai trong số các ngày đó vì những lịch trình bận rộn khác:
$$\begin{aligned}
&\text{Tomlin phải biểu diễn ở Aladdin và Caesars vào ngày 1 và ngày 2;} \\
&\text{Unwin phải biểu diễn ở Bellagio và Excalibur vào ngày 1 và ngày 2;} \\
&\text{Vegas phải biểu diễn ở Desert và Excalibur vào ngày 2 và ngày 3;} \\
&\text{Williams phải biểu diễn ở Aladdin và Desert vào ngày 1 và ngày 3;} \\
&\text{Xie phải biểu diễn ở Caesars và Excalibur vào ngày 1 và ngày 3;} \\
&\text{Yankovic phải biểu diễn ở Bellagio và Desert vào ngày 2 và ngày 3;} \\
&\text{Zany phải biểu diễn ở Bellagio và Caesars vào ngày 1 và ngày 2.}
\end{aligned} \tag{37}$$
Liệu có thể xếp lịch cho tất cả họ mà không xảy ra xung đột hay không?

Để giải bài toán này, chúng ta có thể đưa vào bảy biến Boole $\{t, u, v, w, x, y, z\}$, trong đó $t$ (chẳng hạn) có nghĩa là Tomlin biểu diễn ở Aladdin vào ngày 1 và ở Caesars vào ngày 2 trong khi $\bar{t}$ có nghĩa là các ngày đặt lịch cho các khách sạn đó diễn ra theo thứ tự ngược lại. Khi đó chúng ta có thể thiết lập các ràng buộc để đảm bảo rằng không có hai diễn viên hài nào

<!-- [Vol. 4A | Book Page 61 | PDF Page 78] -->
<a id="page-61"></a>

được đặt lịch tại cùng một khách sạn vào cùng một ngày:
$$\begin{alignedat}{4}
&\neg(t \land w) \text{ [A1]} &\qquad &\neg(y \land \bar{z}) \text{ [B2]} &\qquad &\neg(t \land z) \text{ [C2]} &\qquad &\neg(w \land y) \text{ [D3]} \\
&\neg(u \land z) \text{ [B1]} &\qquad &\neg(\bar{t} \land x) \text{ [C1]} &\qquad &\neg(v \land \bar{y}) \text{ [D2]} &\qquad &\neg(\bar{u} \land \bar{x}) \text{ [E1]} \\
&\neg(\bar{u} \land y) \text{ [B2]} &\qquad &\neg(\bar{t} \land \bar{z}) \text{ [C1]} &\qquad &\neg(\bar{v} \land w) \text{ [D3]} &\qquad &\neg(u \land \bar{v}) \text{ [E2]} \\
&\neg(\bar{u} \land \bar{z}) \text{ [B2]} &\qquad &\neg(x \land \bar{z}) \text{ [C1]} &\qquad &\neg(\bar{v} \land y) \text{ [D3]} &\qquad &\neg(v \land x) \text{ [E3]}
\end{alignedat} \tag{38}$$
Mỗi ràng buộc trong số này, tất nhiên, là một mệnh đề Krom; chúng ta phải thỏa mãn
$$\begin{aligned}
(\bar{t} \lor \bar{w}) &\land (\bar{u} \lor \bar{z}) \land (u \lor \bar{y}) \land (u \lor z) \land (\bar{y} \lor z) \land (t \lor \bar{x}) \land (t \lor z) \land (\bar{x} \lor z) \\
&\land (\bar{t} \lor \bar{z}) \land (\bar{v} \lor y) \land (v \lor \bar{w}) \land (v \lor \bar{y}) \land (\bar{w} \lor \bar{y}) \land (u \lor x) \land (\bar{u} \lor v) \land (\bar{v} \lor \bar{x}).
\end{aligned} \tag{39}$$
Hơn nữa, các mệnh đề Krom (giống như các mệnh đề Horn) có thể được viết dưới dạng các phép kéo theo:
$$\begin{aligned}
t \implies \bar{w}, \quad u \implies \bar{z}, \quad \bar{u} \implies \bar{y}, \quad \bar{u} \implies z, \quad y \implies z, \quad \bar{t} \implies \bar{x}, \quad \bar{t} \implies z, \quad x \implies z, \\
t \implies \bar{z}, \quad v \implies y, \quad \bar{v} \implies \bar{w}, \quad \bar{v} \implies \bar{y}, \quad w \implies \bar{y}, \quad \bar{u} \implies x, \quad u \implies v, \quad v \implies \bar{x}.
\end{aligned} \tag{40}$$
Và mỗi phép kéo theo như vậy cũng có một dạng thay thế là dạng "phản đảo" (contrapositive):
$$\begin{aligned}
w \implies \bar{t}, \quad z \implies \bar{u}, \quad y \implies u, \quad \bar{z} \implies u, \quad \bar{z} \implies \bar{y}, \quad x \implies t, \quad \bar{z} \implies t, \quad \bar{z} \implies \bar{x}, \\
z \implies \bar{t}, \quad \bar{y} \implies \bar{v}, \quad w \implies v, \quad y \implies v, \quad y \implies \bar{w}, \quad \bar{x} \implies u, \quad \bar{v} \implies \bar{u}, \quad x \implies \bar{v}.
\end{aligned} \tag{41}$$
Nhưng ôi thôi — than ôi — có một vòng luẩn quẩn (vicious cycle),
$$u \underset{\text{[B1]}}{\implies} \bar{z} \underset{\text{[B2]}}{\implies} \bar{y} \underset{\text{[D2]}}{\implies} \bar{v} \underset{\text{[E2]}}{\implies} \bar{u} \underset{\text{[B2]}}{\implies} z \underset{\text{[C2]}}{\implies} \bar{t} \underset{\text{[C1]}}{\implies} \bar{x} \underset{\text{[E1]}}{\implies} u. \tag{42}$$
Chu trình này cho biết rằng $u$ và $\bar{u}$ phải cùng nhận một giá trị như nhau; vì vậy không có cách nào để đáp ứng tất cả các điều kiện trong (37). Ban tổ chức lễ hội sẽ phải đàm phán lại thỏa thuận của họ với ít nhất một trong sáu diễn viên hài $\{t, u, v, x, y, z\}$, nếu muốn đạt được một lịch trình khả thi. (Xem bài tập 53.)

![Hình 6. Đồ thị có hướng tương ứng với tất cả các phép kéo theo của (40) và (41) không liên quan đến v hoặc \bar{v}. Việc gán các giá trị thích hợp cho các chữ trong mỗi thành phần liên thông mạnh sẽ giải quyết một bài toán lập lịch nhị phân vốn là một trường hợp của 2SAT.](../../assets/vol4a/fig_07_06_2sat_digraph.png)

Chẳng hạn, ban tổ chức có thể thử tạm thời gạt $v$ ra khỏi bức tranh. Khi đó năm trong số mười sáu ràng buộc trong (38) sẽ biến mất và chỉ còn lại $22$ phép kéo theo từ (40) và (41), để lại đồ thị có hướng được minh họa trong Hình 6. Đồ thị có hướng này thực sự có chứa các chu trình, như $z \implies \bar{u} \implies x \implies z$ và $t \implies \bar{z} \implies t$; nhưng không có chu trình nào chứa cả một biến lẫn phần bù của nó. Thật vậy,

<!-- [Vol. 4A | Book Page 62 | PDF Page 79] -->
<a id="page-62"></a>

chúng ta có thể thấy từ Hình 6 rằng các giá trị $tuwxyz = 110000$ thực sự thỏa mãn mọi mệnh đề của (39) không liên quan đến $v$ hoặc $\bar{v}$. Các giá trị này mang lại cho chúng ta một lịch trình thỏa mãn sáu trong số bảy quy định ban đầu trong (37), bắt đầu với (Tomlin, Unwin, Zany, Williams, Xie) tại (Aladdin, Bellagio, Caesars, Desert, Excalibur) vào ngày 1.

Tổng quát, với bất kỳ bài toán 2SAT cho trước nào có $m$ mệnh đề Krom liên quan đến $n$ biến Boole, chúng ta có thể tạo thành một đồ thị có hướng theo cùng cách như vậy. Có $2n$ đỉnh $\{x_1, \bar{x}_1, \dots, x_n, \bar{x}_n\}$, mỗi đỉnh cho một chữ (literal) khả dĩ; và có $2m$ cung có dạng $\bar{u} \to v$ và $\bar{v} \to u$, hai cung cho mỗi mệnh đề $u \lor v$. Hai chữ $u$ và $v$ thuộc về cùng một *thành phần liên thông mạnh* (strong component) của đồ thị có hướng này khi và chỉ khi có các đường đi định hướng từ $u$ đến $v$ và từ $v$ đến $u$. Ví dụ, sáu thành phần liên thông mạnh của đồ thị có hướng trong Hình 6 được chỉ ra bởi các đường viền chấm chấm. Tất cả các chữ trong một thành phần liên thông mạnh phải có cùng giá trị Boole, trong bất kỳ nghiệm nào của bài toán 2SAT tương ứng.

**Định lý K.** *Một dạng chuẩn tắc hội có hai chữ trên mỗi mệnh đề là thỏa mãn được khi và chỉ khi không có thành phần liên thông mạnh nào của đồ thị có hướng đi kèm chứa cả một biến lẫn phần bù của nó.*

*Chứng minh.* [Melven Krom, *Zeitschrift für mathematische Logik und Grundlagen der Mathematik* **13** (1967), 15–20, Hệ quả 2.2.] Nếu có các đường đi từ $x$ đến $\bar{x}$ và từ $\bar{x}$ đến $x$, công thức chắc chắn không thỏa mãn được.

Ngược lại, giả sử rằng không có những đường đi như vậy tồn tại. Bất kỳ đồ thị có hướng nào cũng có ít nhất một thành phần liên thông mạnh $S$ là một "nguồn" (source), không có các cung đi vào từ các đỉnh thuộc bất kỳ thành phần liên thông mạnh nào khác. Hơn nữa, đồ thị có hướng của chúng ta luôn có một tính phản đối xứng hấp dẫn, được minh họa trong Hình 6: Chúng ta có $u \to v$ khi và chỉ khi $\bar{v} \to \bar{u}$. Do đó các phần bù của các chữ trong $S$ tạo thành một thành phần liên thông mạnh khác $\overline{S} \ne S$ là một "đích" (sink), không có các cung *đi ra* tới các thành phần liên thông mạnh khác. Vì thế chúng ta có thể gán giá trị $0$ cho tất cả các chữ trong $S$ và giá trị $1$ cho tất cả các chữ trong $\overline{S}$, sau đó loại bỏ chúng khỏi đồ thị có hướng và tiếp tục theo cùng cách như vậy cho đến khi tất cả các chữ đều đã nhận được một giá trị. Các giá trị thu được thỏa mãn $u \le v$ bất cứ khi nào $u \to v$ trong đồ thị có hướng; do đó chúng thỏa mãn $\bar{u} \lor v$ bất cứ khi nào $\bar{u} \lor v$ là một mệnh đề của công thức. $\blacksquare$

Định lý K dẫn ngay lập tức tới một lời giải hiệu quả cho bài toán 2SAT, nhờ một thuật toán của R. E. Tarjan tìm các thành phần liên thông mạnh trong thời gian tuyến tính. [Xem *SICOMP* **1** (1972), 146–160; D. E. Knuth, *The Stanford GraphBase* (1994), 512–519.] Chúng ta sẽ nghiên cứu chi tiết thuật toán của Tarjan trong Mục 7.4.1. Bài tập 54 chỉ ra rằng điều kiện của Định lý K dễ dàng được kiểm tra bất cứ khi nào thuật toán phát hiện ra một thành phần liên thông mạnh mới. Hơn nữa, thuật toán phát hiện các "đích" trước tiên; do đó, như một sản phẩm phụ đơn giản của thủ tục của Tarjan, chúng ta có thể gán các giá trị thiết lập tính thỏa mãn được bằng cách chọn giá trị $1$ cho mỗi chữ trong một thành phần liên thông mạnh xuất hiện trước phần bù của nó.

**Các trung vị (Medians).** Chúng ta vừa tập trung vào các phép toán hai ngôi Boole như $x \lor y$ hoặc $x \oplus y$. Nhưng còn có một phép toán *ba ngôi* (ternary operation) đầy ý nghĩa $\langle xyz \rangle$, được gọi là *trung vị* (median) của $x$, $y$, và $z$:
$$\langle xyz \rangle = (x \land y) \lor (y \land z) \lor (x \land z) = (x \lor y) \land (y \lor z) \land (x \lor z). \tag{43}$$

<!-- [Vol. 4A | Book Page 63 | PDF Page 80] -->
<a id="page-63"></a>

Trên thực tế, $\langle xyz \rangle$ có lẽ là phép toán ba ngôi quan trọng nhất trong toàn bộ vũ trụ, bởi vì nó có những tính chất đáng kinh ngạc liên tục được khám phá và tái khám phá.

Trước hết, chúng ta có thể thấy dễ dàng rằng công thức này cho $\langle xyz \rangle$ mô tả giá trị *đa số* (majority) của ba đại lượng Boole bất kỳ $x$, $y$, và $z$: $\langle 000 \rangle = \langle 001 \rangle = 0$ và $\langle 011 \rangle = \langle 111 \rangle = 1$. Chúng ta gọi $\langle xyz \rangle$ là "trung vị" thay vì "đa số" bởi vì, nếu $x$, $y$, và $z$ là các số *thực* tùy ý, và nếu các phép toán $\land$ và $\lor$ biểu thị $\min$ và $\max$ trong (43), thì
$$\langle xyz \rangle = y \qquad\text{khi } x \le y \le z. \tag{44}$$

Thứ hai, các phép toán hai ngôi cơ bản $\land$ và $\lor$ là những trường hợp đặc biệt của trung vị:
$$x \land y = \langle x0y \rangle; \qquad\qquad x \lor y = \langle x1y \rangle. \tag{45}$$
Do đó *bất kỳ* hàm Boole đơn điệu nào cũng có thể được biểu diễn hoàn toàn theo toán tử trung vị ba ngôi và các hằng số $0$ và $1$. Trên thực tế, nếu chúng ta sống trong một thế giới chỉ có trung vị, chúng ta có thể cho $\land$ đại diện cho hằng sai và $\lor$ đại diện cho hằng đúng; khi đó $x \land y = \langle x \land y \rangle$ và $x \lor y = \langle x \lor y \rangle$ sẽ là những biểu thức hoàn toàn tự nhiên, và chúng ta thậm chí có thể sử dụng ký hiệu Ba Lan như $\langle \land xy \rangle$ và $\langle \lor xy \rangle$ nếu muốn! Cùng ý tưởng đó áp dụng được cho tập số thực mở rộng dưới cách diễn giải min-max của $\land$ và $\lor$, nếu chúng ta lấy các trung vị đối với các hằng số $\land = -\infty$ và $\lor = +\infty$.

Một hàm Boole $f(x_1, x_2, \dots, x_n)$ được gọi là *tự đối ngẫu* (self-dual) khi nó thỏa mãn
$$\overline{f(x_1, x_2, \dots, x_n)} = f(\bar{x}_1, \bar{x}_2, \dots, \bar{x}_n). \tag{46}$$
Chúng ta đã lưu ý rằng một hàm Boole là đơn điệu khi và chỉ khi nó có thể được biểu diễn theo $\land$ và $\lor$; theo các luật De Morgan (11) và (12), một công thức đơn điệu là tự đối ngẫu khi và chỉ khi các ký hiệu $\land$ và $\lor$ có thể được hoán đổi cho nhau mà không làm thay đổi giá trị của công thức. Do đó phép toán trung vị được định nghĩa trong (43) vừa đơn điệu vừa tự đối ngẫu. Trên thực tế, nó là hàm không tầm thường đơn giản nhất thuộc loại đó, vì không có phép toán hai ngôi nào trong Bảng 1 vừa đơn điệu vừa tự đối ngẫu ngoại trừ các phép chiếu $\mathsf{L}$ và $\mathsf{R}$.

Hơn nữa, *bất kỳ* biểu thức nào được tạo thành hoàn toàn bằng toán tử trung vị, không sử dụng các hằng số, đều vừa đơn điệu vừa tự đối ngẫu. Ví dụ, hàm $\langle w \langle xyz \rangle \langle w \langle uvw \rangle x \rangle \rangle$ là tự đối ngẫu bởi vì
$$\begin{aligned}
\overline{\langle w \langle xyz \rangle \langle w \langle uvw \rangle x \rangle \rangle} &= \langle \bar{w} \overline{\langle xyz \rangle} \overline{\langle w \langle uvw \rangle x \rangle} \rangle \\
&= \langle \bar{w} \langle \bar{x}\bar{y}\bar{z} \rangle \langle \bar{w} \overline{\langle uvw \rangle} \bar{x} \rangle \rangle = \langle \bar{w} \langle \bar{x}\bar{y}\bar{z} \rangle \langle \bar{w} \langle \bar{u}\bar{v}\bar{w} \rangle \bar{x} \rangle \rangle.
\end{aligned}$$
Emil Post, trong khi làm luận án Tiến sĩ của mình (Đại học Columbia, 1920), đã chứng minh rằng phát biểu đảo lại cũng đúng:

**Định lý P.** *Mọi hàm Boole đơn điệu, tự đối ngẫu $f(x_1, \dots, x_n)$ đều có thể được biểu diễn hoàn toàn theo phép toán trung vị $\langle xyz \rangle$.*

<!-- [Vol. 4A | Book Page 64 | PDF Page 81] -->
<a id="page-64"></a>

*Chứng minh.* [*Annals of Mathematics Studies* **5** (1941), 74–75.] Trước hết hãy nhận xét rằng
$$\begin{aligned}
\langle x_1 y \langle x_2 y \dots y \langle x_{s-1} y x_s \rangle \dots \rangle \rangle \\
= \bigl((x_1 \lor x_2 \lor \dots \lor x_{s-1} \lor x_s) \land y\bigr) \lor (x_1 \land x_2 \land \dots \land x_{s-1} \land x_s);
\end{aligned} \tag{47}$$
công thức lấy trung vị lặp đi lặp lại này dễ dàng được chứng minh bằng quy nạp theo $s$.

Bây giờ giả sử $f(x_1, \dots, x_n)$ là đơn điệu, tự đối ngẫu, và có dạng nguyên tố tuyển
$$f(x_1, \dots, x_n) = t_1 \lor \dots \lor t_m, \qquad t_j = x_{j1} \land \dots \land x_{js_j},$$
trong đó không có prime implicant $t_j$ nào được chứa trong một prime implicant khác (Hệ quả Q). Hai prime implicant bất kỳ phải có ít nhất một biến chung. Bởi vì nếu chúng ta có, chẳng hạn, $t_1 = x \land y$ và $t_2 = u \land v \land w$, thì giá trị của $f$ sẽ bằng $1$ khi $x = y = 1$ và $u = v = w = 0$, cũng như khi $x = y = 0$ và $u = v = w = 1$, mâu thuẫn với tính tự đối ngẫu. Do đó nếu bất kỳ $t_j$ nào chỉ bao gồm một biến đơn lẻ $x$, nó phải là prime implicant duy nhất — và trong trường hợp đó $f$ là hàm tầm thường $f(x_1, \dots, x_n) = x = \langle xxx \rangle$.

Định nghĩa các hàm $g_0, g_1, \dots, g_m$ bằng cách hợp thành các trung vị như sau:
$$\begin{aligned}
g_0(x_1, \dots, x_n) &= x_1; \\
g_j(x_1, \dots, x_n) &= h(x_{j1}, \dots, x_{js_j}; g_{j-1}(x_1, \dots, x_n)), \quad\text{với } 1 \le j \le m;
\end{aligned} \tag{48}$$
ở đây $h(x_1, \dots, x_s; y)$ biểu thị hàm ở dòng trên của (47). Bằng quy nạp theo $j$, chúng ta có thể chứng minh từ (47) và (48) rằng $g_j(x_1, \dots, x_n) = 1$ bất cứ khi nào chúng ta có $t_1 \lor \dots \lor t_j = 1$, bởi vì $(x_{j1} \lor \dots \lor x_{js_j}) \land t_k = t_k$ khi $k < j$.

Cuối cùng, $f(x_1, \dots, x_n)$ phải bằng $g_m(x_1, \dots, x_n)$, bởi vì cả hai hàm đều đơn điệu và tự đối ngẫu, và chúng ta đã chỉ ra rằng $f(x_1, \dots, x_n) \le g_m(x_1, \dots, x_n)$ với mọi tổ hợp của các số $0$ và $1$. Bất đẳng thức này đủ để chứng minh đẳng thức, bởi vì một hàm tự đối ngẫu nhận giá trị bằng $1$ trong đúng một nửa của $2^n$ trường hợp khả dĩ. $\blacksquare$

Một hệ quả của Định lý P là chúng ta có thể biểu diễn trung vị của năm phần tử thông qua các trung vị của ba phần tử, bởi vì trung vị của một số lẻ bất kỳ các biến Boole hiển nhiên là một hàm Boole đơn điệu và tự đối ngẫu. Hãy viết $\langle x_1\dots x_{2k-1} \rangle$ cho một trung vị như vậy. Khi đó dạng nguyên tố tuyển của $\langle vwxyz \rangle$ là
$$\begin{aligned}
(v \land w \land x) &\lor (v \land w \land y) \lor (v \land w \land z) \lor (v \land x \land y) \lor (v \land x \land z) \\
&\lor (v \land y \land z) \lor (w \land x \land y) \lor (w \land x \land z) \lor (w \land y \land z) \lor (x \land y \land z);
\end{aligned}$$
vì vậy phép kiến tạo trong chứng minh của Định lý P biểu diễn $\langle vwxyz \rangle$ dưới dạng một công thức khổng lồ $g_{10}(v, w, x, y, z)$ bao gồm $2{,}046$ phép toán trung vị của $3$ phần tử. Tất nhiên biểu thức này không phải là biểu thức ngắn nhất có thể; thực ra chúng ta có
$$\langle vwxyz \rangle = \bigl\langle v \langle xyz \rangle \langle wx \langle wyz \rangle \rangle \bigr\rangle. \tag{49}$$
[Xem H. S. Miiller và R. O. Winder, *IRE Transactions* **EC-11** (1962), 89–90.]

**\*Đại số trung vị và đồ thị trung vị.** Chúng ta đã lưu ý trước đó rằng phép toán ba ngôi $\langle xyz \rangle$ rất hữu ích khi $x$, $y$, và $z$ thuộc về bất kỳ tập có thứ tự nào như tập các số thực, khi $\land$ và $\lor$ được xem như các toán tử $\min$ và $\max$. Trên thực tế, phép toán $\langle xyz \rangle$ còn đóng một vai trò hữu ích trong những hoàn cảnh tổng quát hơn thế rất nhiều.

<!-- [Vol. 4A | Book Page 65 | PDF Page 82] -->
<a id="page-65"></a>

Một *đại số trung vị* (median algebra) là một tập hợp $M$ bất kỳ mà trên đó một phép toán ba ngôi $\langle xyz \rangle$ được định nghĩa sao cho nó biến các phần tử của $M$ thành các phần tử của $M$ và tuân theo ba tiên đề sau đây:
$$\begin{aligned}
\langle xxy \rangle &= x \quad\text{(luật đa số)}; \tag{50} \\
\langle xyz \rangle &= \langle xzy \rangle = \langle yxz \rangle = \langle yzx \rangle = \langle zxy \rangle = \langle zyx \rangle \quad\text{(luật giao hoán)}; \tag{51} \\
\langle xw \langle ywz \rangle \rangle &= \langle \langle xwy \rangle wz \rangle \quad\text{(luật kết hợp)}. \tag{52}
\end{aligned}$$
Chẳng hạn, trong trường hợp Boole, luật kết hợp (52) nghiệm đúng cho $w = 0$ và $w = 1$ bởi vì $\land$ và $\lor$ có tính kết hợp. Các bài tập 75 và 76 chứng minh rằng ba tiên đề này còn kéo theo một *luật phân phối* cho các trung vị, có cả một dạng ngắn
$$\bigl\langle \langle xyz \rangle uv \bigr\rangle = \bigl\langle x \langle yuv \rangle \langle zuv \rangle \bigr\rangle \tag{53}$$
lẫn một dạng dài đối xứng hơn
$$\bigl\langle \langle xyz \rangle uv \bigr\rangle = \bigl\langle \langle xuv \rangle \langle yuv \rangle \langle zuv \rangle \bigr\rangle. \tag{54}$$
Không có chứng minh đơn giản nào cho sự kiện này được biết đến, nhưng ít nhất chúng ta có thể kiểm chứng trường hợp đặc biệt của (53) và (54) khi $y = u$ và $z = v$: Chúng ta có
$$\bigl\langle \langle xyz \rangle yz \bigr\rangle = \langle xyz \rangle \tag{55}$$
bởi vì cả hai vế đều bằng $\langle xy \langle zyz \rangle \rangle$. Trên thực tế, luật kết hợp (52) chỉ là trường hợp đặc biệt $y = u$ của (53). Và với (55) và (52) chúng ta cũng có thể kiểm chứng trường hợp $x = u$: $\langle \langle uyz \rangle uv \rangle = \langle vu \langle yuz \rangle \rangle = \langle \langle vuy \rangle uz \rangle = \langle \langle yuv \rangle uz \rangle = \langle \langle \langle yuv \rangle uv \rangle uz \rangle = \langle \langle yuv \rangle u \langle vuz \rangle \rangle = \langle u \langle yuv \rangle \langle zuv \rangle \rangle$.

Một *i-đê-an* (ideal) trong một đại số trung vị $M$ là một tập hợp $C \subseteq M$ mà đối với nó chúng ta có
$$\langle xyz \rangle \in C \qquad\text{bất cứ khi nào } x \in C,\ y \in C,\text{ và } z \in M. \tag{56}$$
Nếu $u$ và $v$ là các phần tử bất kỳ của $M$, *khoảng* (interval) $[u\,..\,v]$ được định nghĩa như sau:
$$[u\,..\,v] = \bigl\{\, \langle xuv \rangle \bigm| x \in M \,\bigr\}. \tag{57}$$
Chúng ta nói rằng "$x$ nằm giữa $u$ và $v$" khi và chỉ khi $x \in [u\,..\,v]$. Theo các định nghĩa này, bản thân $u$ và $v$ luôn thuộc về khoảng $[u\,..\,v]$.

**Bổ đề M.** *Mọi khoảng $[u\,..\,v]$ đều là một i-đê-an, và $x \in [u\,..\,v] \iff x = \langle uxv \rangle$.*

*Chứng minh.* Giả sử $\langle xuv \rangle$ và $\langle yuv \rangle$ là các phần tử tùy ý của $[u\,..\,v]$. Khi đó
$$\bigl\langle \langle xuv \rangle \langle yuv \rangle z \bigr\rangle = \bigl\langle \langle xyz \rangle uv \bigr\rangle \in [u\,..\,v]$$
với mọi $z \in M$, theo (51) và (53), vì vậy $[u\,..\,v]$ là một i-đê-an. Hơn nữa mọi phần tử $\langle xuv \rangle \in [u\,..\,v]$ đều thỏa mãn $\langle xuv \rangle = \langle u \langle xuv \rangle v \rangle$ theo (51) và (55). $\blacksquare$

Các khoảng $[u\,..\,v]$ của chúng ta có những tính chất đẹp đẽ, nhờ các luật trung vị:
$$\begin{aligned}
v \in [u\,..\,u] &\implies u = v; \tag{58} \\
x \in [u\,..\,v]\text{ và }y \in [u\,..\,x] &\implies y \in [u\,..\,v]; \tag{59} \\
x \in [u\,..\,v]\text{ và }y \in [u\,..\,z]\text{ và }y \in [v\,..\,z] &\implies y \in [x\,..\,z]. \tag{60}
\end{aligned}$$
Một cách tương đương, $[u\,..\,u] = \{u\}$; nếu $x \in [u\,..\,v]$ thì $[u\,..\,x] \subseteq [u\,..\,v]$; và $x \in [u\,..\,v]$ cũng kéo theo rằng $[u\,..\,z] \cap [v\,..\,z] \subseteq [x\,..\,z]$ với mọi $z$. (Xem bài tập 72.)

<!-- [Vol. 4A | Book Page 66 | PDF Page 83] -->
<a id="page-66"></a>

Bây giờ hãy định nghĩa một đồ thị trên tập đỉnh $M$, với các cạnh sau đây:
$$u \mathrel{\text{---}} v \quad\iff\quad u \ne v\text{ và }\langle xuv \rangle \in \{u, v\}\text{ với mọi } x \in M. \tag{61}$$
Nói cách khác, $u$ và $v$ kề nhau khi và chỉ khi khoảng $[u\,..\,v]$ chỉ bao gồm đúng hai điểm $u$ và $v$.

**Định lý G.** *Nếu $M$ là một đại số trung vị hữu hạn bất kỳ, đồ thị được định nghĩa bởi (61) là liên thông. Hơn nữa, đỉnh $x$ thuộc về khoảng $[u\,..\,v]$ khi và chỉ khi $x$ nằm trên một đường đi ngắn nhất từ $u$ đến $v$.*

*Chứng minh.* Nếu $M$ không liên thông, hãy chọn $u$ và $v$ sao cho không có đường đi nào từ $u$ đến $v$ và khoảng $[u\,..\,v]$ có ít phần tử nhất có thể. Gọi $x \in [u\,..\,v]$ là một phần tử phân biệt với $u$ và $v$. Khi đó $\langle xuv \rangle = x \ne v$, vì vậy $v \notin [u\,..\,x]$; tương tự $u \notin [x\,..\,v]$. Nhưng $[u\,..\,x]$ và $[x\,..\,v]$ được chứa trong $[u\,..\,v]$, theo (59). Vì vậy chúng là các khoảng nhỏ hơn, và phải có một đường đi từ $u$ đến $x$ và từ $x$ đến $v$. Mâu thuẫn.

Nửa còn lại của định lý được chứng minh trong bài tập 73. $\blacksquare$

Định nghĩa về các khoảng của chúng ta kéo theo rằng $\langle xyz \rangle \in [x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$, bởi vì $\langle xyz \rangle = \langle \langle xyz \rangle xy \rangle = \langle \langle xyz \rangle xz \rangle = \langle \langle xyz \rangle yz \rangle$ theo (55). Ngược lại, nếu $w \in [x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$, bài tập 74 chứng minh rằng $w = \langle xyz \rangle$. Nói cách khác, *giao $[x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$ luôn chứa đúng một điểm*, bất cứ khi nào $x$, $y$, và $z$ là các điểm của $M$.

Hình 7 minh họa nguyên lý này trong một khối lập phương $4 \times 4 \times 4$, trong đó mỗi điểm $x$ có tọa độ $(x_1, x_2, x_3)$ với $0 \le x_1, x_2, x_3 < 4$. Các đỉnh của khối lập phương này tạo thành một đại số trung vị bởi vì $\langle xyz \rangle = \bigl(\langle x_1y_1z_1 \rangle, \langle x_2y_2z_2 \rangle, \langle x_3y_3z_3 \rangle\bigr)$; hơn nữa, các cạnh của đồ thị trong Hình 7 là những cạnh được định nghĩa trong (61), chạy giữa các đỉnh có tọa độ trùng nhau ngoại trừ việc có một tọa độ thay đổi một lượng $\pm 1$. Ba khoảng điển hình $[x\,..\,y]$, $[x\,..\,z]$, và $[y\,..\,z]$ được hiển thị; điểm duy nhất chung cho cả ba khoảng là đỉnh $\langle xyz \rangle = (2, 2, 1)$.

![Hình 7. Các khoảng giữa các đỉnh x = (0, 2, 1), y = (3, 3, 3), và z = (2, 0, 0) trong một khối lập phương 4 x 4 x 4.](../../assets/vol4a/fig_07_07_intervals_4x4x4_cube.png)

<!-- [Vol. 4A | Book Page 67 | PDF Page 84] -->
<a id="page-67"></a>

Cho đến nay chúng ta đã bắt đầu với một đại số trung vị và sử dụng nó để định nghĩa một đồ thị có những tính chất nhất định. Nhưng chúng ta cũng có thể bắt đầu với một đồ thị có những tính chất đó và sử dụng nó để định nghĩa một đại số trung vị. Nếu $u$ và $v$ là các đỉnh của *bất kỳ* đồ thị nào, hãy định nghĩa khoảng $[u\,..\,v]$ là tập hợp tất cả các điểm nằm trên các đường đi ngắn nhất giữa $u$ và $v$. Một đồ thị hữu hạn được gọi là một *đồ thị trung vị* (median graph) nếu có đúng một đỉnh nằm trong giao $[x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$ của ba khoảng gắn kết ba đỉnh cho trước bất kỳ $x$, $y$, và $z$ lại với nhau; và chúng ta ký hiệu đỉnh đó là $\langle xyz \rangle$. Bài tập 75 chứng minh rằng phép toán ba ngôi thu được thỏa mãn các tiên đề trung vị.

Nhiều đồ thị quan trọng hóa ra là đồ thị trung vị theo định nghĩa này. Chẳng hạn, bất kỳ cây tự do nào cũng dễ dàng được thấy là một đồ thị trung vị; và một đồ thị như khối siêu hộp chữ nhật (hyperrectangle) $n_1 \times n_2 \times \dots \times n_m$ cung cấp một ví dụ đơn giản khác. Tích Descartes của các đồ thị trung vị tùy ý cũng thỏa mãn điều kiện đòi hỏi.

**\*Các nhãn trung vị (Median labels).** Nếu $u$ và $v$ là các phần tử bất kỳ của một đại số trung vị, ánh xạ $f(x)$ biến $x \mapsto \langle xuv \rangle$ là một *đồng cấu* (homomorphism); tức là, nó thỏa mãn
$$f\bigl(\langle xyz \rangle\bigr) = \bigl\langle f(x)f(y)f(z) \bigr\rangle, \tag{62}$$
nhờ luật phân phối dài (54). Hàm $\langle xuv \rangle$ này "chiếu" bất kỳ điểm cho trước $x$ nào vào khoảng $[u\,..\,v]$, theo (57). Và nó đặc biệt thú vị trong trường hợp khi $u \mathrel{\text{---}} v$ là một cạnh của đồ thị tương ứng, bởi vì $f(x)$ khi đó chỉ nhận hai giá trị, về bản chất là một ánh xạ Boole.

Ví dụ, hãy xét cây tự do điển hình được hiển thị bên dưới, với tám đỉnh và bảy cạnh. Chúng ta có thể chiếu mỗi đỉnh $x$ lên từng khoảng cạnh $[u\,..\,v]$ bằng cách quyết định xem $x$ gần với $u$ hơn hay gần với $v$ hơn:

![Phương trình (63): Cây tự do và các phép chiếu lên khoảng cạnh](../../assets/vol4a/fig_07_1_1_eq63_tree_labels.png)

$$\begin{array}{r@{\;\mapsto\;}ccccccc@{\qquad}l}
\multicolumn{1}{r}{} & ac & bc & cd & de & ef & eg & dh & \\
a & a & c & c & d & e & e & d & 0000000 \\
b & c & b & c & d & e & e & d & 1100000 \\
c & c & c & c & d & e & e & d & 1000000 \\
d & c & c & d & d & e & e & d & 1010000 \\
e & c & c & d & e & e & e & d & 1011000 \\
f & c & c & d & e & f & e & d & 1011100 \\
g & c & c & d & e & e & g & d & 1011010 \\
h & c & c & d & d & e & e & h & 1010001
\end{array} \tag{63}$$

Ở bên phải chúng ta đã rút gọn các phép chiếu thành các số $0$ và $1$, quyết định một cách tùy ý rằng $a \mapsto 0000000$. Các xâu bit thu được được gọi là *các nhãn* (labels) của các đỉnh, và chúng ta viết, chẳng hạn, $l(b) = 1100000$. Vì mỗi phép chiếu là một đồng cấu, chúng ta có thể tính trung vị của ba điểm bất kỳ bằng cách đơn giản lấy các trung vị Boole ở từng thành phần trong nhãn của chúng. Ví dụ, để tính $\langle bgh \rangle$ chúng ta tìm trung vị theo từng bit của $l(b) = 1100000$, $l(g) = 1011010$, và $l(h) = 1010001$, cụ thể là $1010000 = l(d)$.

Khi chúng ta chiếu lên tất cả các cạnh của một đồ thị trung vị, chúng ta có thể thấy rằng hai cột của các nhãn nhị phân là giống hệt nhau. Tình huống này không thể xảy ra với một cây tự do, nhưng hãy xét điều gì sẽ xảy ra nếu cạnh $g \mathrel{\text{---}} h$ được thêm vào cây trong (63): Đồ thị thu được sẽ vẫn là một đồ thị trung vị, nhưng

<!-- [Vol. 4A | Book Page 68 | PDF Page 85] -->
<a id="page-68"></a>

các cột cho $eg$ và $dh$ sẽ trở nên giống hệt nhau (ngoại trừ việc $e \leftrightarrow d$ và $g \leftrightarrow h$). Hơn nữa, cột mới cho $gh$ hóa ra sẽ tương đương với cột cho $de$. Các thành phần dư thừa cần được lược bỏ khỏi các nhãn trong những trường hợp như vậy; do đó các đỉnh của đồ thị mở rộng sẽ có các nhãn sáu bit, như $l(g) = 101101$ và $l(h) = 101001$, thay vì các nhãn bảy bit.

Các phần tử của bất kỳ đại số trung vị nào cũng luôn có thể được biểu diễn bằng các nhãn theo cách này. Do đó *bất kỳ đồng nhất thức nào đúng trong trường hợp Boole sẽ đúng trong mọi đại số trung vị*. "Nguyên lý không-một" (zero-one principle) này làm cho việc kiểm tra xem hai biểu thức cho trước bất kỳ được xây dựng từ phép toán ba ngôi $\langle xyz \rangle$ có thể được chứng minh là bằng nhau như một hệ quả của các tiên đề (50), (51), và (52) hay không trở nên khả thi — mặc dù chúng ta thực sự phải kiểm tra $2^{n-1} - 1$ trường hợp khi kiểm tra các biểu thức $n$ biến bằng phương pháp này.

Chẳng hạn, luật kết hợp $\langle xw \langle ywz \rangle \rangle = \langle \langle xwy \rangle wz \rangle$ gợi ý rằng cần phải có một cách diễn giải đối xứng cho cả hai vế mà không liên quan đến các dấu ngoặc lồng nhau. Và quả thực, có một công thức như vậy:
$$\bigl\langle xw \langle ywz \rangle \bigr\rangle = \bigl\langle \langle xwy \rangle wz \bigr\rangle = \langle xwywz \rangle, \tag{64}$$
trong đó $\langle xwywz \rangle$ biểu thị trung vị của đa tập hợp năm phần tử $\{x, w, y, w, z\} = \{w, w, x, y, z\}$. Chúng ta có thể chứng minh công thức này bằng cách sử dụng nguyên lý không-một, đồng thời lưu ý rằng trung vị cũng chính là đa số trong trường hợp Boole. Theo một cách tương tự, chúng ta có thể chứng minh (49), và chúng ta có thể chỉ ra rằng hàm được Post sử dụng trong (47) có thể được đơn giản hóa thành
$$\bigl\langle x_1 y \langle x_2 y \dots y \langle x_{s-1} y x_s \rangle \dots \rangle \bigr\rangle = \langle x_1 y x_2 y \dots y x_{s-1} y x_s \rangle; \tag{65}$$
đó là một trung vị của $2s - 1$ đại lượng, trong đó gần một nửa trong số chúng bằng $y$.

Một tập hợp $C$ gồm các đỉnh trong một đồ thị được gọi là *lồi* (convex) nếu $[u\,..\,v] \subseteq C$ bất cứ khi nào $u \in C$ và $v \in C$. Nói cách khác, bất cứ khi nào các đầu mút của một đường đi ngắn nhất thuộc về $C$, tất cả các đỉnh của đường đi đó cũng phải có mặt trong $C$. (Một tập lồi do đó giống hệt với thứ mà chúng ta đã gọi là một "i-đê-an" cách đây vài trang; giờ đây ngôn ngữ của chúng ta đã trở nên mang tính hình học thay vì đại số.) *Bao lồi* (convex hull) của $\{v_1, \dots, v_m\}$ được định nghĩa là tập lồi nhỏ nhất chứa mỗi đỉnh trong số các đỉnh $v_1, \dots, v_m$. Các kết quả lý thuyết ở trên của chúng ta đã chỉ ra rằng mọi khoảng $[u\,..\,v]$ đều lồi; do đó $[u\,..\,v]$ là bao lồi của tập hợp hai điểm $\{u, v\}$. Nhưng trên thực tế còn nhiều điều hơn thế nữa là đúng:

**Định lý C.** *Bao lồi của $\{v_1, v_2, \dots, v_m\}$ trong một đồ thị trung vị là tập hợp tất cả các điểm*
$$C = \bigl\{\, \langle v_1 x v_2 x \dots x v_m \rangle \bigm| x \in M \,\bigr\}. \tag{66}$$
*Hơn nữa, $x$ nằm trong $C$ khi và chỉ khi $x = \langle v_1 x v_2 x \dots x v_m \rangle$.*

*Chứng minh.* Rõ ràng $v_j \in C$ với $1 \le j \le m$. Mọi điểm của $C$ đều phải thuộc về bao lồi, bởi vì điểm $x' = \langle v_2 x \dots x v_m \rangle$ nằm trong bao lồi (theo quy nạp trên $m$), và bởi vì $\langle v_1 x \dots x v_m \rangle \in [v_1\,..\,x']$. Nguyên lý không-một chứng minh rằng
$$\bigl\langle x \langle v_1 y v_2 y \dots y v_m \rangle \langle v_1 z v_2 z \dots z v_m \rangle \bigr\rangle = \bigl\langle v_1 \langle xyz \rangle v_2 \langle xyz \rangle \dots \langle xyz \rangle v_m \bigr\rangle; \tag{67}$$
do đó $C$ là lồi. Đặt $x = y$ trong công thức này chứng minh rằng $\langle v_1 x v_2 x \dots x v_m \rangle$ là điểm của $C$ gần với $x$ nhất, và rằng $\langle v_1 x v_2 x \dots x v_m \rangle \in [x\,..\,z]$ với mọi $z \in C$. $\blacksquare$

<!-- [Vol. 4A | Book Page 69 | PDF Page 86] -->
<a id="page-69"></a>

**Hệ quả C.** *Giả sử nhãn của $v_j$ là $v_{j1}\dots v_{jt}$ với $1 \le j \le m$. Khi đó bao lồi của $\{v_1, \dots, v_m\}$ là tập hợp tất cả các $x \in M$ có nhãn $x_1\dots x_t$ thỏa mãn $x_j = c_j$ bất cứ khi nào $v_{1j} = v_{2j} = \dots = v_{mj} = c_j$.* $\blacksquare$

Chẳng hạn, bao lồi của $\{c, g, h\}$ trong (63) bao gồm tất cả các phần tử có nhãn khớp với khuôn mẫu $10{*}{*}0{*}{*}$, cụ thể là $\{c, d, e, g, h\}$.

Khi một đồ thị trung vị chứa một chu trình độ dài $4$ ($4$-cycle) $u \mathrel{\text{---}} x \mathrel{\text{---}} v \mathrel{\text{---}} y \mathrel{\text{---}} u$, hai cạnh $u \mathrel{\text{---}} x$ và $v \mathrel{\text{---}} y$ là tương đương nhau, theo nghĩa là phép chiếu lên $[u\,..\,x]$ và phép chiếu lên $[v\,..\,y]$ đều mang lại cùng các tọa độ nhãn. Lý do là, với bất kỳ $z$ nào có $\langle zux \rangle = u$, chúng ta có
$$\begin{aligned}
y = \langle uvy \rangle &= \bigl\langle \langle zux \rangle vy \bigr\rangle \\
&= \bigl\langle \langle zvy \rangle \langle uvy \rangle \langle xvy \rangle \bigr\rangle \\
&= \bigl\langle \langle zvy \rangle yv \bigr\rangle,
\end{aligned}$$
do đó $\langle zvy \rangle = y$; tương tự $\langle zux \rangle = x$ kéo theo $\langle zvy \rangle = v$. Hai cạnh $x \mathrel{\text{---}} v$ và $y \mathrel{\text{---}} u$ cũng tương đương vì cùng những lý do đó. Bài tập 77 chỉ ra, ngoài những điều khác, rằng hai cạnh mang lại các phép chiếu tương đương khi và chỉ khi chúng có thể được chứng minh là tương đương bởi một dây chuyền các phép tương đương thu được từ các chu trình độ dài $4$ theo cách này. Do đó số lượng bit trong mỗi nhãn đỉnh bằng số lượng các lớp tương đương của các cạnh cảm sinh bởi các chu trình độ dài $4$; và từ đó suy ra rằng các nhãn rút gọn cho các đỉnh được xác định một cách duy nhất, một khi chúng ta chỉ định một đỉnh có nhãn là $00\dots 0$.

Một cách hay để tìm các nhãn đỉnh của bất kỳ đồ thị trung vị nào đã được khám phá bởi P. K. Jha và G. Slutzki [*Ars Combin.* **34** (1992), 75–92] và được cải tiến bởi J. Hagauer, W. Imrich, và S. Klavžar [*Theor. Comp. Sci.* **215** (1999), 123–136]:

**Thuật toán H** (*Các nhãn trung vị*). Cho một đồ thị trung vị $G$ và một đỉnh nguồn $a$, thuật toán này xác định các lớp tương đương được định nghĩa bởi các chu trình độ dài $4$ của $G$, và tính toán các nhãn $l(v) = v_1\dots v_t$ của mỗi đỉnh, trong đó $t$ là số lượng các lớp và $l(a) = 0\dots 0$.

- **H1.** [Khởi tạo.] Tiền xử lý $G$ bằng cách thăm tất cả các đỉnh theo thứ tự khoảng cách của chúng tính từ $a$. Với mỗi cạnh $u \mathrel{\text{---}} v$, chúng ta nói rằng $u$ là một *đỉnh láng giềng sớm* (early neighbor) của $v$ nếu $a$ gần với $u$ hơn so với $v$, ngược lại $u$ là một *đỉnh láng giềng muộn* (late neighbor); nói cách khác, các đỉnh láng giềng sớm của $v$ sẽ đã được thăm rồi khi bắt gặp $v$, nhưng các đỉnh láng giềng muộn sẽ vẫn đang chờ tới lượt của chúng. Sắp xếp lại tất cả các danh sách kề sao cho các đỉnh láng giềng sớm được liệt kê trước. Đặt mỗi cạnh ban đầu vào trong lớp tương đương của riêng nó; một "thuật toán hợp-tìm" (union-find algorithm) như Thuật toán 2.3.3E sẽ được sử dụng để hợp nhất các lớp khi thuật toán biết được rằng chúng tương đương.
- **H2.** [Gọi chương trình con.] Đặt $j \leftarrow 0$ và gọi Chương trình con I với tham số $a$. (Chương trình con I xuất hiện bên dưới. Biến toàn cục $j$ sẽ được dùng để tạo một danh sách chính (master list) gồm các cạnh $r_j \mathrel{\text{---}} s_j$ với $1 \le j < n$, trong đó $n$ là tổng số lượng đỉnh; sẽ có một mục với $s_j = v$, cho mỗi đỉnh $v \ne a$.)
- **H3.** [Gán các nhãn.] Đánh số các lớp tương đương từ $1$ đến $t$. Sau đó đặt $l(a)$ bằng xâu $t$ bit $0\dots 0$. Với $j = 1, 2, \dots, n - 1$ (theo thứ tự này), đặt $l(s_j)$ bằng $l(r_j)$ với bit $k$ được đổi từ $0$ thành $1$, trong đó $k$ là lớp tương đương của cạnh $r_j \mathrel{\text{---}} s_j$. $\blacksquare$

<!-- [Vol. 4A | Book Page 70 | PDF Page 87] -->
<a id="page-70"></a>

**Chương trình con I** (*Xử lý các hậu duệ của $r$*). Chương trình con đệ quy này, với tham số $r$ và biến toàn cục $j$, thực hiện công việc chính của Thuật toán H trên đồ thị của tất cả các đỉnh hiện có thể đi tới được từ đỉnh $r$. Trong quá trình xử lý, tất cả các đỉnh như vậy sẽ được ghi vào danh sách chính, ngoại trừ bản thân $r$, và tất cả các cạnh giữa chúng sẽ bị loại bỏ khỏi đồ thị hiện tại. Mỗi đỉnh có bốn trường được gọi là `LINK`, `MARK`, `RANK`, và `MATE` của nó, ban đầu rỗng.

- **I1.** [Lặp qua $s$.] Chọn một đỉnh $s$ có $r \mathrel{\text{---}} s$. Nếu không có đỉnh nào như vậy, quay về từ chương trình con.
- **I2.** [Ghi nhận cạnh.] Đặt $j \leftarrow j + 1$, $r_j \leftarrow r$, và $s_j \leftarrow s$.
- **I3.** [Bắt đầu tìm kiếm theo chiều rộng.] (Bây giờ chúng ta muốn tìm và xóa tất cả các cạnh của đồ thị hiện tại tương đương với $r \mathrel{\text{---}} s$.) Đặt $\text{MARK}(s) \leftarrow s$, $\text{RANK}(s) \leftarrow 1$, $\text{LINK}(s) \leftarrow \Lambda$, và $v \leftarrow q \leftarrow s$.
- **I4.** [Tìm bạn ghép của $v$.] Tìm đỉnh láng giềng sớm $u$ của $v$ sao cho $\text{MARK}(u) \ne s$. (Sẽ có đúng một đỉnh $u$ như vậy. Hãy nhớ rằng các đỉnh láng giềng sớm đã được đặt lên đầu, ở bước H1.) Đặt $\text{MATE}(v) \leftarrow u$.
- **I5.** [Xóa $u \mathrel{\text{---}} v$.] Làm cho hai cạnh $u \mathrel{\text{---}} v$ và $r \mathrel{\text{---}} s$ tương đương bằng cách hợp nhất các lớp tương đương của chúng. Loại bỏ $u$ và $v$ khỏi danh sách kề của nhau.
- **I6.** [Phân loại các đỉnh láng giềng của $v$.] Với mỗi đỉnh láng giềng sớm $u$ của $v$, thực hiện bước I7; với mỗi đỉnh láng giềng muộn $u$ của $v$, thực hiện bước I8. Sau đó chuyển sang bước I9.
- **I7.** [Ghi nhận một sự tương đương khả dĩ.] Nếu $\text{MARK}(u) = s$ và $\text{RANK}(u) = 1$, làm cho cạnh $u \mathrel{\text{---}} v$ tương đương với cạnh $\text{MATE}(u) \mathrel{\text{---}} \text{MATE}(v)$. Quay lại I6.
- **I8.** [Xếp hạng $u$.] Nếu $\text{MARK}(u) = s$ và $\text{RANK}(u) = 1$, quay lại I6. Ngược lại, đặt $\text{MARK}(u) \leftarrow s$ và $\text{RANK}(u) \leftarrow 2$. Đặt $w$ bằng đỉnh láng giềng đầu tiên của $u$ (nó sẽ là một đỉnh láng giềng sớm). Nếu $w = v$, đặt lại $w$ bằng đỉnh láng giềng sớm thứ hai của $u$; nhưng quay lại I6 nếu $u$ chỉ có một đỉnh láng giềng sớm. Nếu $\text{MARK}(w) \ne s$ hoặc $\text{RANK}(w) \ne 2$, đặt $\text{RANK}(u) \leftarrow 1$, $\text{LINK}(u) \leftarrow \Lambda$, $\text{LINK}(q) \leftarrow u$, và $q \leftarrow u$. Quay lại I6.
- **I9.** [Tiếp tục tìm kiếm theo chiều rộng.] Đặt $v \leftarrow \text{LINK}(v)$. Quay lại I4 nếu $v \ne \Lambda$.
- **I10.** [Xử lý đồ thị con $s$.] Gọi đệ quy Chương trình con I với tham số $s$. Sau đó quay lại I1. $\blacksquare$

Thuật toán và chương trình con này đã được mô tả theo các cấu trúc dữ liệu ở mức tương đối cao; các chi tiết sâu hơn xin dành cho độc giả. Chẳng hạn, các danh sách kề nên được liên kết kép, để các cạnh có thể dễ dàng bị xóa đi ở bước I5. Bất kỳ phương pháp thuận tiện nào để hợp nhất các lớp tương đương đều có thể được sử dụng ở bước đó.

Bài tập 77 giải thích lý thuyết làm cho thuật toán này hoạt động đúng, và bài tập 78 chứng minh rằng mỗi đỉnh được bắt gặp tối đa $\lg n$ lần ở bước I4. Hơn nữa, bài tập 79 chỉ ra rằng một đồ thị trung vị có tối đa $O(n \log n)$ cạnh. Do đó tổng thời gian chạy của Thuật toán H là $O\bigl(n(\log n)^2\bigr)$, có chăng là ngoại trừ việc thiết lập các bit ở bước H3.

Độc giả có thể muốn chạy thử bằng tay Thuật toán H trên đồ thị trung vị trong Bảng 2, nơi các đỉnh của nó biểu diễn mười hai hàm Boole đơn điệu tự đối ngẫu của bốn biến $\{w, x, y, z\}$. Tất cả những hàm như vậy mà thực sự liên quan đến cả bốn biến đều có thể được biểu diễn dưới dạng một trung vị của năm đại lượng, giống như (64). Với

<!-- [Vol. 4A | Book Page 71 | PDF Page 88] -->
<a id="page-71"></a>

**Bảng 2**
CÁC NHÃN CHO ĐẠI SỐ TRUNG VỊ TỰ DO TRÊN BỐN PHẦN TỬ SINH

![Bảng 2: Các nhãn cho đại số trung vị tự do trên bốn phần tử sinh](../../assets/vol4a/fig_07_1_1_table2_median_graph.png)

| $j$ | $r_j$ | $s_j$ | $l(s_j)$ |
| :---: | :---: | :---: | :---: |
| | | $w$ | $0000000$ |
| $1$ | $w$ | $\langle wwxyz \rangle$ | $0000001$ |
| $2$ | $\langle wwxyz \rangle$ | $\langle wyz \rangle$ | $0010001$ |
| $3$ | $\langle wyz \rangle$ | $\langle wxyzz \rangle$ | $0010101$ |
| $4$ | $\langle wxyzz \rangle$ | $\langle xyz \rangle$ | $0010111$ |
| $5$ | $\langle wxyzz \rangle$ | $z$ | $1010101$ |
| $6$ | $\langle wyz \rangle$ | $\langle wxyyz \rangle$ | $0010011$ |
| $7$ | $\langle wxyyz \rangle$ | $y$ | $0110011$ |
| $8$ | $\langle wwxyz \rangle$ | $\langle wxz \rangle$ | $0000101$ |
| $9$ | $\langle wxz \rangle$ | $\langle wxxyz \rangle$ | $0000111$ |
| $10$ | $\langle wxxyz \rangle$ | $x$ | $0001111$ |
| $11$ | $\langle wwxyz \rangle$ | $\langle wxy \rangle$ | $0000011$ |

đỉnh xuất phát $a = w$, thuật toán tính toán danh sách chính gồm các cạnh $r_j \mathrel{\text{---}} s_j$ và các nhãn nhị phân được hiển thị trong bảng. (Thứ tự xử lý thực tế phụ thuộc vào thứ tự mà các đỉnh xuất hiện trong các danh sách kề. Nhưng các nhãn cuối cùng sẽ giống nhau dưới bất kỳ thứ tự nào, ngoại trừ các phép hoán vị của các cột.)

Lưu ý rằng số lượng bit $1$ trong mỗi nhãn $l(v)$ chính là khoảng cách của $v$ tính từ đỉnh xuất phát $a$. Trên thực tế, tính duy nhất của các nhãn cho chúng ta biết rằng *khoảng cách giữa hai đỉnh bất kỳ bằng số lượng vị trí bit mà tại đó nhãn của chúng khác nhau*, bởi vì chúng ta hoàn toàn có thể bắt đầu tại bất kỳ đỉnh cụ thể nào.

Đồ thị trung vị đặc biệt trong Bảng 2 thực ra có thể được xử lý theo một cách hoàn toàn khác, mà không cần sử dụng Thuật toán H chút nào, bởi vì các nhãn trong trường hợp này về bản chất giống hệt như *các bảng chân trị* của các hàm tương ứng. Lý do là như sau: Chúng ta có thể nói rằng các hàm đơn giản $w$, $x$, $y$, $z$ có các bảng chân trị tương ứng là $t(w) = 0000000011111111$, $t(x) = 0000111100001111$, $t(y) = 0011001100110011$, $t(z) = 0101010101010101$. Khi đó bảng chân trị của $\langle wwxyz \rangle$ là hàm đa số theo từng bit $\bigl\langle t(w)t(w)t(x)t(y)t(z) \bigr\rangle$, cụ thể là xâu $0000000101111111$; và một phép tính tương tự mang lại các bảng chân trị của tất cả các đỉnh khác.

Nửa sau của bảng chân trị của bất kỳ hàm tự đối ngẫu nào cũng giống như nửa đầu, nhưng được lấy phần bù và đảo ngược lại, vì vậy chúng ta có thể loại bỏ nó. Hơn nữa bit ngoài cùng bên trái trong mỗi bảng chân trị của chúng ta luôn bằng không. Chúng ta còn lại các nhãn bảy bit được hiển thị trong Bảng 2; và tính chất duy nhất đảm bảo rằng Thuật toán H sẽ tạo ra cùng kết quả đó, ngoại trừ phép hoán vị khả dĩ của các cột, khi nó được cung cấp đồ thị cụ thể này.

Lập luận này cho chúng ta biết rằng các cạnh của đồ thị trong Bảng 2 tương ứng với các cặp hàm có bảng chân trị gần như giống hệt nhau. Chúng ta di chuyển giữa các đỉnh láng giềng bằng cách chỉ chuyển đổi hai bit bù nhau trong bảng chân trị của chúng. Trên thực tế, bậc của mỗi đỉnh hóa ra bằng đúng số lượng prime implicant trong dạng nguyên tố tuyển của hàm đơn điệu tự đối ngẫu được biểu diễn bởi đỉnh đó (xem các bài tập 70 và 84).

<!-- [Vol. 4A | Book Page 72 | PDF Page 89] -->
<a id="page-72"></a>

**\*Các tập trung vị (Median sets).** Một *tập trung vị* (median set) là một bộ sưu tập $X$ gồm các vectơ nhị phân có tính chất là $\langle xyz \rangle \in X$ bất cứ khi nào $x \in X$, $y \in X$, và $z \in X$, trong đó các trung vị được tính theo từng thành phần giống như chúng ta đã làm với các nhãn trung vị. Thomas Schaefer đã nhận thấy vào năm 1978 rằng các tập trung vị cung cấp cho chúng ta một đối trọng hấp dẫn với đặc trưng hóa của các hàm Horn trong Định lý H:

**Định lý S.** *Hàm Boole $f(x_1, \dots, x_n)$ biểu diễn được dưới dạng một phép hội của các mệnh đề Krom khi và chỉ khi*
$$\begin{aligned}
f(x_1, \dots, x_n) &= f(y_1, \dots, y_n) = f(z_1, \dots, z_n) = 1 \\
&\quad\text{kéo theo}\quad f\bigl(\langle x_1y_1z_1 \rangle, \dots, \langle x_ny_nz_n \rangle\bigr) = 1
\end{aligned} \tag{68}$$
*với mọi giá trị Boole $x_j$, $y_j$, và $z_j$.*

*Chứng minh.* [*STOC* **10** (1978), 216–226, Bổ đề 3.1B.] Nếu chúng ta có $x_1 \lor x_2 = y_1 \lor y_2 = z_1 \lor z_2 = 1$, chẳng hạn, với $x_1 \le y_1 \le z_1$, thì $\langle x_1y_1z_1 \rangle \lor \langle x_2y_2z_2 \rangle = y_1 \lor \langle x_2y_2z_2 \rangle = 1$, vì $y_1 = 0$ kéo theo rằng $x_2 = y_2 = 1$. Do đó (68) là điều kiện cần.

Ngược lại, nếu (68) nghiệm đúng, gọi $u_1 \lor \dots \lor u_k$ là một mệnh đề nguyên tố của $f$, trong đó mỗi $u_j$ là một chữ. Khi đó, với $1 \le j \le k$, mệnh đề $u_1 \lor \dots \lor u_{j-1} \lor u_{j+1} \lor \dots \lor u_k$ không phải là một mệnh đề của $f$; vì vậy có một vectơ $x^{(j)}$ với $f\bigl(x^{(j)}\bigr) = 1$ nhưng với $u_i^{(j)} = 0$ cho mọi $i \ne j$. Nếu $k \ge 3$, trung vị $\bigl\langle x^{(1)}x^{(2)}x^{(3)} \bigr\rangle$ có $u_i = 0$ với $1 \le i \le k$; nhưng điều đó là bất khả thi, bởi vì $u_1 \lor \dots \lor u_k$ theo giả thiết là một mệnh đề. Do đó $k \le 2$. $\blacksquare$

Như vậy các tập trung vị cũng chính là "các trường hợp 2SAT" (2SAT instances), tức các tập hợp điểm thỏa mãn một công thức $f$ nào đó ở dạng 2CNF.

Một tập trung vị được gọi là *rút gọn* (reduced) nếu các vectơ $x = x_1\dots x_t$ của nó không chứa thành phần dư thừa nào. Nói cách khác, đối với mỗi vị trí tọa độ $k$, một tập trung vị rút gọn có ít nhất hai vectơ $x^{(k)}$ và $y^{(k)}$ có tính chất là $x_k^{(k)} = 0$ và $y_k^{(k)} = 1$ nhưng $x_i^{(k)} = y_i^{(k)}$ với mọi $i \ne k$. Chúng ta đã thấy rằng các nhãn của một đồ thị trung vị thỏa mãn điều kiện này; trên thực tế, nếu tọa độ $k$ tương ứng với cạnh $u \mathrel{\text{---}} v$ trong đồ thị, chúng ta có thể cho $x^{(k)}$ và $y^{(k)}$ là các nhãn của $u$ và $v$. Ngược lại, bất kỳ tập trung vị rút gọn $X$ nào cũng định nghĩa một đồ thị trung vị, với một đỉnh cho mỗi phần tử của $X$ và với quan hệ kề được định nghĩa bởi sự bằng nhau ở tất cả trừ một tọa độ. Các nhãn trung vị của các đỉnh này phải giống hệt như các vectơ ban đầu trong $X$, bởi vì chúng ta biết rằng các nhãn trung vị về bản chất là duy nhất.

Các nhãn trung vị và các tập trung vị rút gọn còn có thể được đặc trưng hóa theo một cách giàu tính gợi mở khác nữa, gợi nhớ lại các mạng gồm *các mô-đun so sánh* (comparator modules) mà chúng ta đã nghiên cứu trong Mục 5.3.4. Chúng ta đã lưu ý trong mục đó rằng những mạng như vậy rất hữu ích cho "việc sắp xếp không phụ thuộc dữ liệu" (oblivious sorting) của các con số, và chúng ta đã lưu ý trong Định lý 5.3.4Z rằng một mạng các bộ so sánh sẽ sắp xếp tất cả $n!$ hoán vị đầu vào khả dĩ khi và chỉ khi nó sắp xếp đúng tất cả $2^n$ tổ hợp của các số $0$ và $1$. Khi một mô-đun so sánh được gắn vào hai đường nằm ngang, với các đầu vào $x$ và $y$ đi vào từ bên trái, nó xuất ra cùng hai giá trị đó ở bên phải, nhưng với $\min(x, y) = x \land y$ ở đường phía trên và $\max(x, y) = x \lor y$ ở đường phía dưới. Bây giờ hãy mở rộng khái niệm này một chút bằng cách cho phép thêm *các mô-đun đảo* (inverter modules), vốn biến đổi $0$ thành $1$ và ngược lại. Chẳng hạn, dưới đây là một mạng bộ so sánh-bộ đảo (comparator-inverter network, hay viết tắt là CI-net),

<!-- [Vol. 4A | Book Page 73 | PDF Page 90] -->
<a id="page-73"></a>

biến đổi giá trị nhị phân $0010$ thành $0111$:

![Phương trình (69): Mạng bộ so sánh-bộ đảo biến đổi 0010 thành 0111](../../assets/vol4a/fig_07_1_1_eq69_ci_net.png)

$$\text{CI-net biến đổi } 0010 \mapsto 0001 \mapsto 0101 \mapsto 0111 \mapsto 0111 \mapsto 1000 \mapsto 0010 \mapsto 1110 \mapsto 0111 \tag{69}$$

(Một dấu chấm đơn biểu thị một bộ đảo.) Thật vậy, mạng này biến đổi
$$\begin{alignedat}{4}
0000 &\mapsto 0110; &\qquad 0100 &\mapsto 0111; &\qquad 1000 &\mapsto 0111; &\qquad 1100 &\mapsto 0110; \\
0001 &\mapsto 0111; &\qquad 0101 &\mapsto 1111; &\qquad 1001 &\mapsto 0101; &\qquad 1101 &\mapsto 0111; \\
0010 &\mapsto 0111; &\qquad 0110 &\mapsto 1111; &\qquad 1010 &\mapsto 0101; &\qquad 1110 &\mapsto 0111; \\
0011 &\mapsto 0110; &\qquad 0111 &\mapsto 0111; &\qquad 1011 &\mapsto 0111; &\qquad 1111 &\mapsto 0110.
\end{alignedat} \tag{70}$$
Giả sử một CI-net biến đổi xâu bit $x = x_1\dots x_t$ thành xâu bit $x'_1\dots x'_t = f(x)$. Hàm $f$ này, vốn ánh xạ khối siêu lập phương $t$ chiều ($t$-cube) vào chính nó, trên thực tế là một *đồng cấu đồ thị* (graph homomorphism). Nói cách khác, chúng ta có $f(x) \mathrel{\text{---}} f(y)$ bất cứ khi nào $x \mathrel{\text{---}} y$ trong khối siêu lập phương $t$ chiều: Việc thay đổi một bit của $x$ luôn làm cho đúng một bit của $f(x)$ thay đổi, bởi vì mọi mô-đun trong mạng đều có hành vi này. Hơn nữa, các mạng CI-net có một mối liên hệ đáng chú ý với các nhãn trung vị:

**Định lý F.** *Mọi tập hợp $X$ gồm các nhãn trung vị $t$ bit đều có thể được biểu diễn bởi một mạng bộ so sánh-bộ đảo tính toán một hàm Boole $f(x)$ có tính chất là $f(x) \in X$ với mọi vectơ bit $x_1\dots x_t$, và $f(x) = x$ với mọi $x \in X$.*

*Chứng minh.* [Tomás Feder, *Memoirs Amer. Math. Soc.* **555** (1995), 1–223, Bổ đề 3.37; xem thêm luận án Tiến sĩ của D. H. Wiedemann (Đại học Waterloo, 1986).] Xét hai cột $i$ và $j$ của các nhãn trung vị, trong đó $1 \le i < j \le t$. Bất kỳ cặp cột nào như vậy cũng chứa ít nhất ba trong bốn khả năng $\{00, 01, 10, 11\}$, nếu chúng ta nhìn xuyên suốt toàn bộ tập hợp các nhãn, bởi vì các nhãn trung vị không có cột dư thừa nào. Hãy viết $\bar{\jmath} \to i$, $j \to i$, $i \to j$, hoặc $i \to \bar{\jmath}$ nếu giá trị $00$, $01$, $10$, hoặc $11$ (tương ứng) bị khuyết khỏi hai cột đó; chúng ta cũng có thể ghi nhận các quan hệ tương đương $\bar{\imath} \to j$, $\bar{\imath} \to \bar{\jmath}$, $\bar{\jmath} \to \bar{\imath}$, hoặc $j \to \bar{\imath}$, tương ứng, vốn liên quan đến $\bar{\imath}$ thay vì $i$. Ví dụ, các nhãn trong Bảng 2 mang lại cho chúng ta các quan hệ
$$\begin{alignedat}{2}
1 &\to \bar{2}, 3, \bar{4}, 5, \bar{6}, 7 &\qquad 2, \bar{3}, 4, \bar{5}, 6, \bar{7} &\to \bar{1}; \\
2 &\to 3, \bar{4}, \bar{5}, 6, 7 &\qquad \bar{3}, 4, 5, \bar{6}, \bar{7} &\to \bar{2}; \\
3 &\to \bar{4}, 7 &\qquad 4, \bar{7} &\to \bar{3}; \\
4 &\to 5, 6, 7 &\qquad \bar{5}, \bar{6}, \bar{7} &\to \bar{4}; \\
5 &\to 7 &\qquad \bar{7} &\to \bar{5}; \\
6 &\to 7 &\qquad \bar{7} &\to \bar{6}.
\end{alignedat} \tag{71}$$
(Không có quan hệ nào giữa $3$ và $5$ bởi vì cả bốn khả năng đều xuất hiện ở hai cột đó. Nhưng chúng ta có $3 \to \bar{4}$ bởi vì $11$ không xuất hiện ở các cột $3$ và $4$. Các đỉnh có nhãn chứa số $1$ ở cột $3$ là những đỉnh gần với $\langle wyz \rangle$ hơn so với $\langle wwxyz \rangle$ trong Bảng 2; chúng tạo thành một tập lồi mà trong đó cột $4$ của các nhãn luôn bằng $0$, bởi vì chúng cũng gần với $\langle wxxyz \rangle$ hơn so với $x$.)

Các quan hệ này giữa các chữ $\{1, \bar{1}, 2, \bar{2}, \dots, t, \bar{t}\}$ không chứa chu trình nào, vì vậy chúng luôn có thể được sắp xếp tôpô thành một dãy phản đối xứng

<!-- [Vol. 4A | Book Page 74 | PDF Page 91] -->
<a id="page-74"></a>

$u_1\,u_2\,\dots\,u_{2t}$ trong đó $u_j$ là phần bù của $u_{2t+1-j}$. Chẳng hạn,
$$1\ \bar{7}\ 4\ 2\ \bar{3}\ \bar{5}\ \bar{6}\ 6\ 5\ 3\ \bar{2}\ \bar{4}\ 7\ \bar{1} \tag{72}$$
là một cách như vậy để sắp xếp tôpô các quan hệ trong (71).

Bây giờ chúng ta tiến hành kiến tạo mạng, bằng cách bắt đầu với $t$ đường trống và lần lượt kiểm tra các phần tử $u_k$ và $u_{k+d}$ trong dãy tôpô, với $d = 2t - 2, 2t - 3, \dots, 1$ (theo thứ tự này), và với $k = 1, 2, \dots, t - \lceil d/2 \rceil$. Nếu $u_k \le u_{k+d}$ là một quan hệ giữa hai cột $i$ và $j$, trong đó $i < j$, chúng ta nối thêm các mô-đun mới vào các đường $i$ và $j$ của mạng như sau:

![Phương trình (73): Các cụm mô-đun bộ so sánh-bộ đảo cho các quan hệ giữa i và j](../../assets/vol4a/fig_07_1_1_eq73_ci_clusters.png)

$$\text{Nếu } i \to j \qquad \text{Nếu } i \to \bar{\jmath} \qquad \text{Nếu } \bar{\imath} \to j \qquad \text{Nếu } \bar{\imath} \to \bar{\jmath} \tag{73}$$

Ví dụ, từ (71) và (72) trước hết chúng ta áp đặt $1 \to 7$, sau đó là $1 \to \bar{4}$, rồi $1 \to \bar{2}$, rồi $\bar{7} \to \bar{4}$ (tức là $4 \to 7$), v.v., thu được mạng sau đây:

![Phương trình (74): Mạng bộ so sánh-bộ đảo hoàn chỉnh cho các nhãn trung vị của Bảng 2](../../assets/vol4a/fig_07_1_1_eq74_ci_network.png)

$$\text{CI-net áp đặt các quan hệ của (71) theo thứ tự được chỉ định bởi (72)} \tag{74}$$

(Thật đáng ngạc nhiên. Không có mô-đun nào được đóng góp thêm khi, chẳng hạn, $u_k$ là $\bar{7}$ và $u_{k+d}$ là $3$, bởi vì quan hệ $\bar{3} \to 7$ không xuất hiện trong (71).)

Bài tập 89 chứng minh rằng mỗi cụm mô-đun mới (73) bảo toàn tất cả các bất đẳng thức trước đó và áp đặt một bất đẳng thức mới. Do đó, nếu $x$ là một vectơ đầu vào bất kỳ, $f(x)$ thỏa mãn tất cả các bất đẳng thức; vì vậy $f(x) \in X$ theo Định lý S. Ngược lại, nếu $x \in X$, mọi cụm mô-đun trong mạng đều giữ nguyên $x$ không đổi. $\blacksquare$

**Hệ quả F.** *Giả sử các nhãn trung vị trong Định lý F đóng kín dưới các phép toán AND và OR theo từng bit, sao cho $x \,\&\, y \in X$ và $x \mid y \in X$ bất cứ khi nào $x \in X$ và $y \in X$. Khi đó có một phép hoán vị các tọa độ mà dưới phép hoán vị đó các nhãn có thể được biểu diễn bởi một mạng chỉ gồm các mô-đun so sánh.*

*Chứng minh.* Phép AND theo từng bit của tất cả các nhãn là $0\dots 0$, và phép OR theo từng bit là $1\dots 1$. Vì vậy các quan hệ khả dĩ duy nhất giữa các cột là $i \to j$ và $j \to i$. Bằng cách sắp xếp tôpô và đổi tên các cột, chúng ta có thể đảm bảo rằng chỉ có $i \to j$ xảy ra khi $i < j$; và trong trường hợp này phép kiến tạo trong chứng minh không bao giờ sử dụng đến một bộ đảo nào. $\blacksquare$

Tổng quát, nếu $G$ là một đồ thị bất kỳ, một đồng cấu $f$ ánh xạ các đỉnh của $G$ lên một tập con $X$ của các đỉnh đó được gọi là một *phép co rút* (retraction) nếu nó thỏa mãn $f(x) = x$ với mọi $x \in X$; và chúng ta gọi $X$ là một *ảnh co rút* (retract) của $G$ khi một $f$ như vậy tồn tại. Tầm quan trọng của khái niệm này trong lý thuyết đồ thị lần đầu tiên được chỉ ra bởi Pavol Hell [xem *Lecture Notes in Math.* **406** (1974), 291–301]. Chẳng hạn, một hệ quả là khoảng cách giữa các đỉnh trong $X$ — số lượng cạnh trên một đường đi ngắn nhất — vẫn giữ nguyên không đổi ngay cả khi chúng ta giới hạn việc xem xét trong các đường đi nằm hoàn toàn trong $X$. (Xem bài tập 93.)

Định lý F chứng tỏ rằng mọi tập hợp $t$ chiều gồm các nhãn trung vị đều là một ảnh co rút của khối siêu lập phương $t$ chiều. Ngược lại, bài tập 94 chỉ ra rằng các ảnh co rút của khối siêu lập phương luôn là các đồ thị trung vị.

<!-- [Vol. 4A | Book Page 75 | PDF Page 92] -->
<a id="page-75"></a>

**Các hàm ngưỡng (Threshold functions).** Một lớp đặc biệt hấp dẫn và quan trọng gồm các hàm Boole $f(x_1, x_2, \dots, x_n)$ nảy sinh khi $f$ có thể được định nghĩa bởi công thức
$$f(x_1, x_2, \dots, x_n) = [w_1x_1 + w_2x_2 + \dots + w_nx_n \ge t], \tag{75}$$
trong đó các hằng số $w_1, w_2, \dots, w_n$ là "các trọng số" (weights) nguyên và $t$ là một giá trị "ngưỡng" (threshold) nguyên. Chẳng hạn, các hàm ngưỡng đã rất quan trọng ngay cả khi tất cả các trọng số đều bằng một: Chúng ta có
$$\begin{aligned}
x_1 \land x_2 \land \dots \land x_n &= [x_1 + x_2 + \dots + x_n \ge n]; \tag{76} \\
x_1 \lor x_2 \lor \dots \lor x_n &= [x_1 + x_2 + \dots + x_n \ge 1]; \tag{77} \\
\text{và}\qquad \langle x_1 x_2 \dots x_{2t-1} \rangle &= [x_1 + x_2 + \dots + x_{2t-1} \ge t], \tag{78}
\end{aligned}$$
trong đó $\langle x_1 x_2 \dots x_{2t-1} \rangle$ đại diện cho giá trị trung vị (hay đa số) của một đa tập hợp bao gồm một số lẻ bất kỳ các giá trị Boole $\{x_1, x_2, \dots, x_{2t-1}\}$. Cụ thể, các ánh xạ cơ bản $x \land y$, $x \lor y$, và $\langle xyz \rangle$ đều là các hàm ngưỡng, và hàm sau cũng vậy:
$$\bar{x} = [-x \ge 0]. \tag{79}$$

Với các trọng số tổng quát hơn, chúng ta nhận được nhiều hàm đáng quan tâm khác, chẳng hạn như
$$\bigl[2^{n-1}x_1 + 2^{n-2}x_2 + \dots + x_n \ge (t_1t_2\dots t_n)_2\bigr], \tag{80}$$
hàm này đúng khi và chỉ khi xâu nhị phân $x_1x_2\dots x_n$ lớn hơn hoặc bằng một xâu nhị phân cho trước $t_1t_2\dots t_n$ theo thứ tự từ điển. Cho một tập hợp gồm $n$ đồ vật có kích thước $w_1, w_2, \dots, w_n$, một tập con của các đồ vật đó sẽ xếp vừa vào một chiếc ba lô (knapsack) có kích thước $t - 1$ khi và chỉ khi $f(x_1, x_2, \dots, x_n) = 0$, trong đó $x_j = 1$ biểu diễn sự hiện diện của đồ vật $j$ trong tập con. Các mô hình đơn giản của tế bào thần kinh (neuron), được đề xuất ban đầu bởi W. McCulloch và W. Pitts trong *Bull. Math. Biophysics* **5** (1943), 115–133, đã dẫn đến hàng ngàn bài báo nghiên cứu về "các mạng nơ-ron" (neural networks) được xây dựng từ các hàm ngưỡng.

Chúng ta có thể loại bỏ bất kỳ trọng số âm $w_j$ nào bằng cách đặt $x_j \leftarrow \bar{x}_j$, $w_j \leftarrow -w_j$, và $t \leftarrow t + |w_j|$. Do đó một hàm ngưỡng tổng quát có thể được quy về một hàm ngưỡng dương trong đó tất cả các trọng số đều không âm. Hơn nữa, bất kỳ hàm ngưỡng dương (75) nào cũng có thể được biểu diễn như một trường hợp đặc biệt của hàm trung vị/đa số của một số lẻ phần tử, bởi vì chúng ta có
$$\bigl\langle 0^a 1^b x_1^{w_1} x_2^{w_2} \dots x_n^{w_n} \bigr\rangle = [b + w_1x_1 + w_2x_2 + \dots + w_nx_n \ge b + t], \tag{81}$$
trong đó $x^m$ đại diện cho $m$ bản sao của $x$, và trong đó $a$ và $b$ được định nghĩa bởi các quy tắc
$$a = \max(0, 2t - 1 - w), \qquad b = \max(0, w + 1 - 2t), \qquad w = w_1 + w_2 + \dots + w_n. \tag{82}$$
Ví dụ, khi tất cả các trọng số đều bằng $1$, chúng ta có
$$\langle 0^{n-1} x_1 \dots x_n \rangle = x_1 \land \dots \land x_n \quad\text{và}\quad \langle 1^{n-1} x_1 \dots x_n \rangle = x_1 \lor \dots \lor x_n; \tag{83}$$
chúng ta đã thấy các công thức này trong (45) khi $n = 2$. Tổng quát, hoặc $a$ hoặc $b$ bằng không, và vế trái của (81) chỉ định một trung vị của $2T - 1$ phần tử, trong đó
$$T = b + t = \max(t, w_1 + w_2 + \dots + w_n + 1 - t). \tag{84}$$

<!-- [Vol. 4A | Book Page 76 | PDF Page 93] -->
<a id="page-76"></a>

Sẽ chẳng có ý nghĩa gì nếu để cả $a$ và $b$ cùng lớn hơn không, bởi vì hàm đa số hiển nhiên thỏa mãn luật giản ước
$$\langle 0 1 x_1 x_2 \dots x_{2t-1} \rangle = \langle x_1 x_2 \dots x_{2t-1} \rangle. \tag{85}$$

Một hệ quả quan trọng của (81) là mọi hàm ngưỡng dương đều xuất phát từ hàm đa số thuần túy
$$g(x_0, x_1, x_2, \dots, x_n) = \bigl\langle x_0^{a+b} x_1^{w_1} x_2^{w_2} \dots x_n^{w_n} \bigr\rangle \tag{86}$$
bằng cách đặt $x_0 = 0$ hoặc $1$. Nói cách khác, chúng ta biết tất cả các hàm ngưỡng của $n$ biến khi và chỉ khi chúng ta biết tất cả các hàm trung vị-của-số-lẻ phân biệt của $n + 1$ hoặc ít hơn các biến (không chứa hằng số nào). Mọi hàm đa số thuần túy đều đơn điệu và tự đối ngẫu; do đó chúng ta đã thấy các hàm đa số thuần túy của bốn biến $\{w, x, y, z\}$ trong cột $s_j$ của Bảng 2 ở trang 71, cụ thể là $\langle w \rangle$, $\langle wwxyz \rangle$, $\langle wyz \rangle$, $\langle wxyzz \rangle$, $\langle xyz \rangle$, $\langle z \rangle$, $\langle wxyyz \rangle$, $\langle y \rangle$, $\langle wxz \rangle$, $\langle wxxyz \rangle$, $\langle x \rangle$, $\langle wxy \rangle$. Bằng cách đặt $w = 0$ hoặc $1$, chúng ta thu được tất cả các hàm ngưỡng dương $f(x, y, z)$ của ba biến:
$$\begin{aligned}
&\langle 0 \rangle, \langle 1 \rangle, \langle 00xyz \rangle, \langle 11xyz \rangle, \langle 0yz \rangle, \langle 1yz \rangle, \langle 0xyzz \rangle, \langle 1xyzz \rangle, \langle xyz \rangle, \langle z \rangle, \\
&\quad \langle 0xyyz \rangle, \langle 1xyyz \rangle, \langle y \rangle, \langle 0xz \rangle, \langle 1xz \rangle, \langle 0xxyz \rangle, \langle 1xxyz \rangle, \langle x \rangle, \langle 0xy \rangle, \langle 1xy \rangle.
\end{aligned} \tag{87}$$
Tất cả $150$ hàm ngưỡng dương của bốn biến có thể thu được theo một cách tương tự từ các hàm đa số tự đối ngẫu trong lời giải của bài tập 84.

Có vô số dãy trọng số $(w_1, w_2, \dots, w_n)$, nhưng chỉ có hữu hạn các hàm ngưỡng cho bất kỳ giá trị $n$ cho trước nào. Vì vậy rõ ràng là nhiều dãy trọng số khác nhau lại tương đương với nhau. Chẳng hạn, hãy xét hàm đa số thuần túy
$$\bigl\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} \bigr\rangle,$$
trong đó các số nguyên tố đã được sử dụng làm các trọng số. Một phép kiểm tra vét cạn trên $2^6$ trường hợp cho thấy rằng
$$\bigl\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} \bigr\rangle = \bigl\langle x_1 x_2^2 x_3^2 x_4^3 x_5^4 x_6^5 \bigr\rangle; \tag{88}$$
như vậy chúng ta có thể biểu diễn cùng hàm đó với các trọng số nhỏ hơn đáng kể. Tương tự, hàm ngưỡng
$$\bigl[(x_1 x_2 \dots x_{20})_2 \ge (01100100100001111110)_2\bigr] = \bigl\langle 1^{225028} x_1^{524288} x_2^{262144} \dots x_{20} \bigr\rangle,$$
vốn là một trường hợp đặc biệt của (80), hóa ra đơn giản chỉ là
$$\bigl\langle 1^{323} x_1^{764} x_2^{323} x_3^{323} x_4^{118} x_5^{118} x_6^{87} x_7^{31} x_8^{31} x_9^{25} x_{10}^6 x_{11}^6 x_{12}^6 x_{13}^6 x_{14} x_{15} x_{16} x_{17} x_{18} x_{19} \bigr\rangle. \tag{89}$$
Bài tập 103 giải thích cách tìm một tập trọng số nhỏ nhất mà không cần dùng đến một phép tìm kiếm vét cạn khổng lồ, bằng cách sử dụng quy hoạch tuyến tính.

Một lược đồ đánh chỉ số đẹp đẽ mà nhờ đó một định danh duy nhất có thể được gán cho bất kỳ hàm ngưỡng nào đã được khám phá bởi C. K. Chow [*FOCS* **2** (1961), 34–38]. Cho một hàm Boole bất kỳ $f(x_1, \dots, x_n)$, gọi $N(f)$ là số lượng vectơ $x = (x_1, \dots, x_n)$ sao cho $f(x) = 1$, và gọi $\Sigma(f)$ là tổng của tất cả các vectơ đó. Ví dụ, nếu $f(x_1, x_2) = x_1 \lor x_2$, chúng ta có $N(f) = 3$ và $\Sigma(f) = (0, 1) + (1, 0) + (1, 1) = (2, 2)$.

<!-- [Vol. 4A | Book Page 77 | PDF Page 94] -->
<a id="page-77"></a>

**Định lý T.** *Cho $f(x_1, \dots, x_n)$ và $g(x_1, \dots, x_n)$ là các hàm Boole với $N(f) = N(g)$ và $\Sigma(f) = \Sigma(g)$, trong đó $f$ là một hàm ngưỡng. Khi đó $f = g$.*

*Chứng minh.* Giả sử có đúng $k$ vectơ $x^{(1)}, \dots, x^{(k)}$ sao cho $f\bigl(x^{(j)}\bigr) = 1$ và $g\bigl(x^{(j)}\bigr) = 0$. Vì $N(f) = N(g)$, phải có đúng $k$ vectơ $y^{(1)}, \dots, y^{(k)}$ sao cho $f\bigl(y^{(j)}\bigr) = 0$ và $g\bigl(y^{(j)}\bigr) = 1$. Và vì $\Sigma(f) = \Sigma(g)$, chúng ta cũng phải có $x^{(1)} + \dots + x^{(k)} = y^{(1)} + \dots + y^{(k)}$.

Bây giờ giả sử $f$ là hàm ngưỡng (75); khi đó chúng ta có $w \cdot x^{(j)} \ge t$ và $w \cdot y^{(j)} < t$ với $1 \le j \le k$. Nhưng nếu $f \ne g$ thì chúng ta có $k > 0$, và $w \cdot (x^{(1)} + \dots + x^{(k)}) \ge kt > w \cdot (y^{(1)} + \dots + y^{(k)})$, một sự mâu thuẫn. $\blacksquare$

Các hàm ngưỡng có nhiều tính chất kỳ lạ, một số trong đó được khám phá trong các bài tập bên dưới. Lý thuyết cổ điển của chúng được tóm tắt rất tốt trong cuốn sách *Threshold Logic and its Applications* của Saburo Muroga (Wiley, 1971).

**Các hàm Boole đối xứng.** Một hàm $f(x_1, \dots, x_n)$ được gọi là *đối xứng* (symmetric) nếu $f(x_1, \dots, x_n)$ bằng $f(x_{p(1)}, \dots, x_{p(n)})$ với mọi phép hoán vị $p(1)\dots p(n)$ của $\{1, \dots, n\}$. Khi tất cả các $x_j$ đều bằng $0$ hoặc $1$, điều kiện này có nghĩa là $f$ chỉ phụ thuộc vào số lượng các số $1$ hiện diện trong các đối số, cụ thể là "tổng ngang" (sideways sum) $\nu x = \nu(x_1, \dots, x_n) = x_1 + \dots + x_n$. Ký hiệu $S_{k_1, k_2, \dots, k_r}(x_1, \dots, x_n)$ thường được sử dụng để đại diện cho hàm Boole nhận giá trị đúng khi và chỉ khi $\nu x$ bằng hoặc $k_1$ hoặc $k_2$ hoặc $\dots$ hoặc $k_r$. Ví dụ, $S_{1,3,5}(v, w, x, y, z) = v \oplus w \oplus x \oplus y \oplus z$; $S_{3,4,5}(v, w, x, y, z) = \langle vwxyz \rangle$; $S_{4,5}(v, w, x, y, z) = \langle 00vwxyz \rangle$.

Nhiều ứng dụng của tính đối xứng liên quan đến các hàm cơ bản $S_k(x_1, \dots, x_n)$ vốn chỉ đúng khi $\nu x = k$. Chẳng hạn, $S_3(x_1, x_2, x_3, x_4, x_5, x_6)$ đúng khi và chỉ khi đúng một nửa trong số các đối số $\{x_1, \dots, x_6\}$ là đúng và nửa còn lại là sai. Trong những trường hợp như vậy chúng ta hiển nhiên có
$$S_k(x_1, \dots, x_n) = S_{\ge k}(x_1, \dots, x_n) \land \overline{S_{\ge k+1}(x_1, \dots, x_n)}, \tag{90}$$
trong đó $S_{\ge k}(x_1, \dots, x_n)$ là cách viết tắt cho $S_{k, k+1, \dots, n}(x_1, \dots, x_n)$. Các hàm $S_{\ge k}(x_1, \dots, x_n)$, tất nhiên, chính là các hàm ngưỡng $[x_1 + \dots + x_n \ge k]$ mà chúng ta đã nghiên cứu.

Các trường hợp phức tạp hơn có thể được xử lý như các hàm ngưỡng của các hàm ngưỡng. Chẳng hạn, chúng ta có
$$\begin{aligned}
S_{2,3,6,8,9}(x_1, \dots, x_{12}) &= \bigl[\nu x \ge 2 + 4[\nu x \ge 4] + 2[\nu x \ge 7] + 5[\nu x \ge 10]\bigr] \\
&= \bigl\langle 00x_1\dots x_{12} \langle 0^5 \bar{x}_1\dots \bar{x}_{12} \rangle^4 \langle 1\bar{x}_1\dots \bar{x}_{12} \rangle^2 \langle 1^7 \bar{x}_1\dots \bar{x}_{12} \rangle^5 \bigr\rangle,
\end{aligned} \tag{91}$$
bởi vì số lượng các số $1$ trong phép lấy đa số-của-$25$ ngoài cùng hóa ra lần lượt bằng $(11, 12, 13, 14, 11, 12, 13, 12, 13, 14, 10, 11, 12)$ khi $x_1 + \dots + x_{12} = (0, 1, \dots, 12)$. Một lược đồ hai mức tương tự hoạt động đúng trong trường hợp tổng quát [R. C. Minnick, *IRE Trans.* **EC-10** (1961), 6–16]; và với từ ba mức logic trở lên, chúng ta có thể giảm số lượng các phép lấy ngưỡng xuống hơn nữa. (Xem bài tập 113.)

Nhiều mẹo tài tình đa dạng đã được khám phá để tính giá trị các hàm Boole đối xứng. Ví dụ, S. Muroga ghi nhận dãy công thức đáng kinh ngạc sau đây là của F. Sasaki:
$$\begin{aligned}
x_0 \oplus x_1 \oplus \dots \oplus x_{2m} &= \langle \bar{x}_0 s_1 s_2 \dots s_{2m} \rangle, \\
\text{trong đó}\quad s_j &= \langle x_0 x_j x_{j+1} \dots x_{j+m-1} \bar{x}_{j+m} \bar{x}_{j+m+1} \dots \bar{x}_{j+2m-1} \rangle,
\end{aligned} \tag{92}$$

<!-- [Vol. 4A | Book Page 78 | PDF Page 95] -->
<a id="page-78"></a>

nếu $m > 0$ và nếu chúng ta coi $x_{2m+k}$ là giống như $x_k$ với $k \ge 1$. Cụ thể, khi $m = 1$ và $m = 2$ chúng ta có các đồng nhất thức
$$\begin{aligned}
x_0 \oplus x_1 \oplus x_2 &= \bigl\langle \bar{x}_0 \langle x_0 x_1 \bar{x}_2 \rangle \langle x_0 x_2 \bar{x}_1 \rangle \bigr\rangle; \tag{93} \\
x_0 \oplus \dots \oplus x_4 &= \bigl\langle \bar{x}_0 \langle x_0 x_1 x_2 \bar{x}_3 \bar{x}_4 \rangle \langle x_0 x_2 x_3 \bar{x}_4 \bar{x}_1 \rangle \langle x_0 x_3 x_4 \bar{x}_1 \bar{x}_2 \rangle \langle x_0 x_4 x_1 \bar{x}_2 \bar{x}_3 \rangle \bigr\rangle. \tag{94}
\end{aligned}$$
Các vế phải là hoàn toàn đối xứng, nhưng điều đó lại không hề hiển nhiên! (Xem bài tập 115.)

**Các hàm dẫn kênh (Canalizing functions).** Một hàm Boole $f(x_1, \dots, x_n)$ được gọi là *dẫn kênh* (canalizing) hay "ép buộc" (forcing) nếu chúng ta có khả năng suy ra giá trị của nó bằng cách kiểm tra tối đa một trong các biến của nó. Chính xác hơn, $f$ là dẫn kênh nếu $n = 0$ hoặc nếu có một chỉ số $j$ mà đối với nó $f(x)$ hoặc nhận một giá trị hằng khi chúng ta đặt $x_j = 0$ hoặc nhận một giá trị hằng khi chúng ta đặt $x_j = 1$. Chẳng hạn, $f(x, y, z) = (x \oplus z) \lor \bar{y}$ là dẫn kênh bởi vì nó luôn bằng $1$ khi $y = 0$. (Khi $y = 1$ chúng ta không biết giá trị của $f$ nếu không kiểm tra thêm cả $x$ và $z$; nhưng có một nửa ổ bánh mì vẫn còn hơn không có gì.) Những hàm như vậy, được giới thiệu bởi Stuart Kauffman [*Lectures on Mathematics in the Life Sciences* **3** (1972), 63–116; *J. Theoretical Biology* **44** (1974), 167–190], đã chứng tỏ là quan trọng trong nhiều ứng dụng, đặc biệt là trong hóa học và sinh học. Một số tính chất của chúng được khảo sát trong các bài tập 125–129.

**Các xem xét định lượng.** Chúng ta đã nghiên cứu nhiều loại hàm Boole khác nhau, vì vậy thật tự nhiên khi đặt câu hỏi: Có bao nhiêu hàm $n$ biến thuộc mỗi loại thực sự tồn tại? Các Bảng 3, 4, và 5 cung cấp các câu trả lời, ít nhất là đối với các giá trị nhỏ của $n$.

Tất cả các hàm được đếm trong Bảng 3. Có $2^{2^n}$ khả năng cho mỗi $n$, vì có $2^{2^n}$ bảng chân trị khả dĩ. Một số trong các hàm này là tự đối ngẫu, một số là đơn điệu; một số vừa đơn điệu vừa tự đối ngẫu, như trong Định lý P. Một số là các hàm Horn như trong Định lý H; một số là các hàm Krom như trong Định lý S; và cứ thế tiếp tục.

Nhưng trong Bảng 4, hai hàm được coi là giống hệt nhau nếu chúng chỉ khác nhau do tên của các biến đã thay đổi. Do đó chỉ có $12$ trường hợp khác nhau nảy sinh khi $n = 2$, bởi vì (chẳng hạn) $x \lor \bar{y}$ và $\bar{x} \lor y$ về bản chất là như nhau.

Bảng 5 còn tiến thêm một bước nữa: Nó cho phép chúng ta lấy phần bù từng biến riêng lẻ, và thậm chí lấy phần bù toàn bộ hàm, mà về bản chất không làm thay đổi nó. Từ góc nhìn này, $256$ hàm Boole của $(x, y, z)$ chỉ rơi vào $14$ lớp tương đương khác nhau:
$$\begin{array}{c@{\quad}r@{\qquad\qquad}c@{\quad}r}
\text{Đại diện} & \text{Kích thước lớp} & \text{Đại diện} & \text{Kích thước lớp} \\[2pt]
0 & 2 & x \land (y \oplus z) & 24 \\
x & 6 & x \oplus (y \land z) & 24 \\
x \land y & 24 & (x \land y) \lor (\bar{x} \land z) & 24 \\
x \oplus y & 6 & (x \lor y) \land (x \oplus z) & 48 \\
x \land y \land z & 16 & (x \oplus y) \lor (x \oplus z) & 8 \\
x \oplus y \oplus z & 2 & \langle xyz \rangle & 8 \\
x \land (y \lor z) & 48 & S_1(x, y, z) & 16
\end{array} \tag{95}$$
Chúng ta sẽ nghiên cứu các cách đếm và liệt kê các đối tượng tổ hợp không tương đương trong Mục 7.2.3.

<!-- [Vol. 4A | Book Page 79 | PDF Page 96] -->
<a id="page-79"></a>

**Bảng 3**
CÁC HÀM BOOLE CỦA $n$ BIẾN

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| tùy ý (arbitrary) | $2$ | $4$ | $16$ | $256$ | $65{,}536$ | $4{,}294{,}967{,}296$ | $18{,}446{,}744{,}073{,}709{,}551{,}616$ |
| tự đối ngẫu (self-dual) | $0$ | $2$ | $4$ | $16$ | $256$ | $65{,}536$ | $4{,}294{,}967{,}296$ |
| đơn điệu (monotone) | $2$ | $3$ | $6$ | $20$ | $168$ | $7{,}581$ | $7{,}828{,}354$ |
| cả hai (both) | $0$ | $1$ | $2$ | $4$ | $12$ | $81$ | $2{,}646$ |
| Horn | $2$ | $4$ | $14$ | $122$ | $4{,}960$ | $2{,}771{,}104$ | $151{,}947{,}502{,}948$ |
| Krom | $2$ | $4$ | $16$ | $166$ | $4{,}170$ | $224{,}716$ | $24{,}445{,}368$ |
| ngưỡng (threshold) | $2$ | $4$ | $14$ | $104$ | $1{,}882$ | $94{,}572$ | $15{,}028{,}134$ |
| đối xứng (symmetric) | $2$ | $4$ | $8$ | $16$ | $32$ | $64$ | $128$ |
| dẫn kênh (canalizing) | $2$ | $4$ | $14$ | $120$ | $3{,}514$ | $1{,}292{,}276$ | $103{,}071{,}426{,}294$ |

**Bảng 4**
CÁC HÀM BOOLE PHÂN BIỆT DƯỚI PHÉP HOÁN VỊ CÁC BIẾN

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| tùy ý (arbitrary) | $2$ | $4$ | $12$ | $80$ | $3{,}984$ | $37{,}333{,}248$ | $25{,}626{,}412{,}338{,}274{,}304$ |
| tự đối ngẫu (self-dual) | $0$ | $2$ | $2$ | $8$ | $32$ | $1{,}088$ | $6{,}385{,}408$ |
| đơn điệu (monotone) | $2$ | $3$ | $5$ | $10$ | $30$ | $210$ | $16{,}353$ |
| cả hai (both) | $0$ | $1$ | $1$ | $2$ | $3$ | $7$ | $30$ |
| Horn | $2$ | $4$ | $10$ | $38$ | $368$ | $29{,}328$ | $216{,}591{,}692$ |
| Krom | $2$ | $4$ | $12$ | $48$ | $308$ | $3{,}028$ | $49{,}490$ |
| ngưỡng (threshold) | $2$ | $4$ | $10$ | $34$ | $178$ | $1{,}720$ | $590{,}440$ |
| dẫn kênh (canalizing) | $2$ | $4$ | $10$ | $38$ | $294$ | $15{,}774$ | $149{,}325{,}022$ |

**Bảng 5**
CÁC HÀM BOOLE PHÂN BIỆT DƯỚI PHÉP LẤY PHẦN BÙ/HOÁN VỊ

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| tùy ý (arbitrary) | $1$ | $2$ | $4$ | $14$ | $222$ | $616{,}126$ | $200{,}253{,}952{,}527{,}184$ |
| tự đối ngẫu (self-dual) | $0$ | $1$ | $1$ | $3$ | $7$ | $83$ | $109{,}950$ |
| ngưỡng (threshold) | $1$ | $2$ | $3$ | $6$ | $15$ | $63$ | $567$ |
| cả hai (both) | $0$ | $1$ | $1$ | $2$ | $3$ | $7$ | $21$ |
| dẫn kênh (canalizing) | $1$ | $2$ | $3$ | $6$ | $22$ | $402$ | $1{,}228{,}158$ |

### BÀI TẬP

**1.** $[15]$ (Lewis Carroll.) Hãy giải thích ý nghĩa câu bình luận của Tweedledee, được trích dẫn ở gần đầu mục này. [*Gợi ý:* Xem Bảng 1.]

**2.** $[17]$ Các nhà logic học trên hành tinh Pincus xa xôi sử dụng ký hiệu $1$ để biểu diễn "sai" và $0$ để biểu diễn "đúng". Do đó, chẳng hạn, họ có một phép toán hai ngôi gọi là "or" (hoặc) mà các tính chất của nó
$$1 \text{ or } 1 = 1, \qquad 1 \text{ or } 0 = 0, \qquad 0 \text{ or } 1 = 0, \qquad 0 \text{ or } 0 = 0$$
được chúng ta gắn với $\land$. Chúng ta sẽ gắn những phép toán nào với $16$ toán tử logic mà người Pincus lần lượt gọi là "hằng sai" (falsehood), "và" (and), $\dots$, "nand", "tính hợp lệ" (validity) (xem Bảng 1)?

<!-- [Vol. 4A | Book Page 80 | PDF Page 97] -->
<a id="page-80"></a>

► **3.** $[13]$ Giả sử các giá trị logic lần lượt là $-1$ cho hằng sai và $+1$ cho hằng đúng, thay vì $0$ và $1$. Khi đó những phép toán $\circ$ nào trong Bảng 1 sẽ tương ứng với (a) $\max(x, y)$? (b) $\min(x, y)$? (c) $-x$? (d) $x \cdot y$?

**4.** $[24]$ (H. M. Sheffer.) Mục đích của bài tập này là chỉ ra rằng tất cả các phép toán trong Bảng 1 đều có thể được biểu diễn theo NAND. (a) Với mỗi toán tử trong số $16$ toán tử $\circ$ trong bảng đó, hãy tìm một công thức tương đương với $x \circ y$ mà chỉ sử dụng $\overline{\land}$ làm toán tử. Công thức của bạn cần phải ngắn nhất có thể. Ví dụ, câu trả lời cho phép toán $\mathsf{L}$ đơn giản là "$x$", nhưng câu trả lời cho $\overline{\mathsf{L}}$ là "$x \mathbin{\overline{\land}} x$". Không sử dụng các hằng số $0$ hoặc $1$ trong các công thức của bạn. (b) Tương tự, hãy tìm $16$ công thức ngắn khi các hằng số *được* cho phép. Chẳng hạn, $x \mathbin{\overline{\mathsf{L}}} y$ bây giờ còn có thể được biểu diễn là "$x \mathbin{\overline{\land}} 1$".

**5.** $[24]$ Xét bài tập 4 với $\overline{\subset}$ làm phép toán cơ bản thay vì $\overline{\land}$.

**6.** $[21]$ (E. Schröder.) (a) Những phép toán nào trong số $16$ phép toán ở Bảng 1 có tính kết hợp — nói cách khác, những phép toán nào trong số chúng thỏa mãn $x \circ (y \circ z) = (x \circ y) \circ z$? (b) Những phép toán nào trong số chúng thỏa mãn đồng nhất thức $(x \circ y) \circ (y \circ z) = x \circ z$?

**7.** $[20]$ Những phép toán nào trong Bảng 1 có tính chất là $x \circ y = z$ khi và chỉ khi $y \circ z = x$?

**8.** $[24]$ Những cặp phép toán $(\circ, \mathbin{\square})$ nào trong số $16^2$ cặp thỏa mãn luật phân phối trái $x \circ (y \mathbin{\square} z) = (x \circ y) \mathbin{\square} (x \circ z)$?

**9.** $[16]$ Đúng hay sai? (a) $(x \oplus y) \lor z = (x \lor z) \oplus (y \lor z)$; (b) $(w \oplus x \oplus y) \lor z = (w \lor z) \oplus (x \lor z) \oplus (y \lor z)$; (c) $(x \oplus y) \lor (y \oplus z) = (x \oplus z) \lor (y \oplus z)$.

**10.** $[17]$ Biểu diễn đa tuyến tính của hàm "ngẫu nhiên" (22) là gì?

**11.** $[M25]$ Có cách trực quan nào để hiểu chính xác khi nào biểu diễn đa tuyến tính của $f(x_1, \dots, x_n)$ chứa, chẳng hạn, hạng tử $x_2 x_3 x_6 x_8$ hay không? (Xem (19).)

► **12.** $[M23]$ *Biểu diễn đa tuyến tính nguyên* (integer multilinear representation) của một hàm Boole mở rộng các biểu diễn như (19) thành một đa thức $f(x_1, \dots, x_n)$ với các hệ số nguyên, theo cách sao cho $f(x_1, \dots, x_n)$ có giá trị đúng ($0$ hoặc $1$) cho tất cả $2^n$ vectơ $0$–$1$ khả dĩ $(x_1, \dots, x_n)$, mà *không* cần lấy số dư $\bmod 2$. Ví dụ, biểu diễn đa tuyến tính nguyên tương ứng với (19) là $1 - xy - xz - yz + 3xyz$.
- a) Biểu diễn đa tuyến tính nguyên của hàm "ngẫu nhiên" (22) là gì?
- b) Các hệ số của một biểu diễn $f(x_1, \dots, x_n)$ như vậy có thể lớn đến mức nào?
- c) Chứng minh rằng, trong mọi biểu diễn đa tuyến tính nguyên, $0 \le f(x_1, \dots, x_n) \le 1$ bất cứ khi nào $x_1, \dots, x_n$ là các số thực với $0 \le x_1, \dots, x_n \le 1$.
- d) Tương tự, nếu $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ bất cứ khi nào $\{x_1, \dots, x_n\} \subseteq \{0, 1\}$, thì $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ bất cứ khi nào $\{x_1, \dots, x_n\} \subseteq [0\,..\,1]$.
- e) Nếu $f$ là đơn điệu và $0 \le x_j \le y_j \le 1$ với $1 \le j \le n$, hãy chứng minh rằng $f(x) \le f(y)$.

► **13.** $[20]$ Xét một hệ thống bao gồm $n$ bộ phận (units), mỗi bộ phận có thể đang "hoạt động" hoặc "hỏng". Nếu $x_j$ biểu diễn điều kiện "bộ phận $j$ đang hoạt động", thì một hàm Boole như $x_1 \land (\bar{x}_2 \lor \bar{x}_3)$ biểu diễn phát biểu "bộ phận $1$ đang hoạt động, nhưng hoặc bộ phận $2$ hoặc bộ phận $3$ đang bị hỏng"; và $S_3(x_1, \dots, x_n)$ có nghĩa là "có đúng ba bộ phận đang hoạt động".

Giả sử mỗi bộ phận $j$ ở trong trạng thái hoạt động tốt với xác suất $p_j$, độc lập với các bộ phận khác. Chứng minh rằng hàm Boole $f(x_1, \dots, x_n)$ nhận giá trị đúng với xác suất $F(p_1, \dots, p_n)$, trong đó $F$ là một đa thức theo các biến $p_1, \dots, p_n$.

**14.** $[20]$ Hàm xác suất $F(p_1, \dots, p_n)$ trong bài tập 13 thường được gọi là *độ sẵn sàng* (availability) của hệ thống. Tìm hàm tự đối ngẫu $f(x_1, x_2, x_3)$ có độ sẵn sàng cực đại khi các xác suất $(p_1, p_2, p_3)$ là (a) $(.9, .8, .7)$; (b) $(.8, .6, .4)$; (c) $(.8, .6, .1)$.

<!-- [Vol. 4A | Book Page 81 | PDF Page 98] -->
<a id="page-81"></a>

► **15.** $[M20]$ Nếu $f(x_1, \dots, x_n)$ là một hàm Boole bất kỳ, hãy chứng minh rằng có một đa thức $F(x)$ có tính chất là $F(x)$ là một số nguyên khi $x$ là một số nguyên, và $f(x_1, \dots, x_n) = F\bigl((x_n\dots x_1)_2\bigr) \bmod 2$. *Gợi ý:* Xét $\binom{x}{k} \bmod 2$.

**16.** $[13]$ Chúng ta có thể thay thế mỗi phép $\lor$ bằng $\oplus$ trong một dạng chuẩn tắc tuyển đầy đủ hay không?

**17.** $[10]$ Theo các luật De Morgan, một dạng chuẩn tắc tuyển tổng quát như (25) không chỉ là một phép OR của các phép AND, mà còn là một phép NAND của các phép NAND:
$$\overline{\overline{(u_{11} \land \dots \land u_{1s_1})} \land \dots \land \overline{(u_{m1} \land \dots \land u_{ms_m})}}.$$
Do đó cả hai mức logic đều có thể được coi là giống hệt nhau.

Một sinh viên tên là J. H. Quick đã viết lại biểu thức này dưới dạng
$$(u_{11} \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} u_{1s_1}) \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} (u_{m1} \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} u_{ms_m}).$$
Đó có phải là một ý tưởng hay không?

► **18.** $[20]$ Cho $u_1 \land \dots \land u_s$ là một implicant trong một dạng chuẩn tắc tuyển cho một hàm Boole $f$, và cho $v_1 \lor \dots \lor v_t$ là một mệnh đề trong một dạng chuẩn tắc hội cho cùng hàm đó. Chứng minh rằng $u_i = v_j$ với một cặp $i$ và $j$ nào đó.

**19.** $[20]$ Dạng nguyên tố hội của hàm "ngẫu nhiên" trong (22) là gì?

**20.** $[M21]$ Đúng hay sai: Mọi prime implicant của $f \land g$ đều có thể được viết dưới dạng $f' \land g'$, trong đó $f'$ là một prime implicant của $f$ và $g'$ là một prime implicant của $g$.

**21.** $[M20]$ Chứng minh rằng một hàm Boole khác hằng là đơn điệu khi và chỉ khi nó có thể được biểu diễn hoàn toàn theo các phép toán $\land$ và $\lor$.

**22.** $[20]$ Giả sử $f(x_1, \dots, x_n) = g(x_1, \dots, x_{n-1}) \oplus h(x_1, \dots, x_{n-1}) \land x_n$ như trong (16). Những điều kiện nào trên các hàm $g$ và $h$ là cần và đủ để $f$ là hàm đơn điệu?

**23.** $[15]$ Dạng nguyên tố hội của $(v \land w \land x) \lor (v \land x \land z) \lor (x \land y \land z)$ là gì?

**24.** $[M20]$ Xét cây nhị phân đầy đủ có $2^k$ lá, được minh họa ở đây cho $k = 3$. Thực hiện xen kẽ phép toán $\land$ hoặc $\lor$ ở mỗi mức, sử dụng $\land$ tại gốc, thu được chẳng hạn như $\bigl((x_0 \land x_1) \lor (x_2 \land x_3)\bigr) \land \bigl((x_4 \land x_5) \lor (x_6 \land x_7)\bigr)$. Hàm thu được chứa bao nhiêu prime implicant?

![Bài tập 24 cây nhị phân đầy đủ với các mức AND/OR xen kẽ](../../assets/vol4a/fig_07_1_1_ex24_tree.png)

**25.** $[M21]$ Hàm $(x_1 \lor x_2) \land (x_2 \lor x_3) \land \dots \land (x_{n-1} \lor x_n)$ có bao nhiêu prime implicant?

**26.** $[M23]$ Cho $\mathcal{F}$ và $\mathcal{G}$ là các họ tập chỉ số cho các mệnh đề nguyên tố và các prime implicant của một CNF đơn điệu và một DNF đơn điệu:
$$f(x) = \bigwedge_{I \in \mathcal{F}} \bigvee_{i \in I} x_i; \qquad\qquad g(x) = \bigvee_{J \in \mathcal{G}} \bigwedge_{j \in J} x_j.$$
Hãy chỉ ra một $x$ sao cho $f(x) \ne g(x)$ nếu bất kỳ điều kiện nào sau đây xảy ra:
- a) Có một $I \in \mathcal{F}$ và một $J \in \mathcal{G}$ với $I \cap J = \emptyset$.
- b) $\bigcup_{I \in \mathcal{F}} I \ne \bigcup_{J \in \mathcal{G}} J$.
- c) Có một $I \in \mathcal{F}$ với $|I| > |\mathcal{G}|$, hoặc một $J \in \mathcal{G}$ với $|J| > |\mathcal{F}|$.
- d) $\sum_{I \in \mathcal{F}} 2^{n - |I|} + \sum_{J \in \mathcal{G}} 2^{n - |J|} < 2^n$, trong đó $n = \bigl|\bigcup_{I \in \mathcal{F}} I\bigr|$.

**27.** $[M31]$ Tiếp tục bài tập trước, hãy xét thuật toán sau đây $\text{X}(\mathcal{F}, \mathcal{G})$, thuật toán này hoặc trả về một vectơ $x$ với $f(x) \ne g(x)$, hoặc trả về $\Lambda$ nếu $f = g$:

<!-- [Vol. 4A | Book Page 82 | PDF Page 99] -->
<a id="page-82"></a>

- **X1.** [Kiểm tra các điều kiện cần.] Trả về một giá trị $x$ thích hợp nếu điều kiện (a), (b), (c), hoặc (d) trong bài tập 26 áp dụng được.
- **X2.** [Hoàn tất?] Nếu $|\mathcal{F}||\mathcal{G}| \le 1$, trả về $\Lambda$.
- **X3.** [Đệ quy.] Tính các họ rút gọn sau đây, cho một chỉ số "tốt nhất" $k$:
  $$\begin{aligned}
  \mathcal{F}_1 &= \{I \mid I \in \mathcal{F},\ k \notin I\}, &\qquad \mathcal{F}_0 &= \mathcal{F}_1 \cup \{I \mid k \notin I,\ I \cup \{k\} \in \mathcal{F}\}; \\
  \mathcal{G}_0 &= \{J \mid J \in \mathcal{G},\ k \notin J\}, &\qquad \mathcal{G}_1 &= \mathcal{G}_0 \cup \{J \mid k \notin J,\ J \cup \{k\} \in \mathcal{G}\}.
  \end{aligned}$$
  Xóa bất kỳ phần tử nào của $\mathcal{F}_0$ hoặc $\mathcal{G}_1$ mà chứa một phần tử khác của cùng họ đó. Chỉ số $k$ cần được chọn sao cho tỷ số $\rho = \min\bigl(|\mathcal{F}_1|/|\mathcal{F}|, |\mathcal{G}_0|/|\mathcal{G}|\bigr)$ nhỏ nhất có thể. Nếu $\text{X}(\mathcal{F}_0, \mathcal{G}_0)$ trả về một vectơ $x$, trả về cùng vectơ đó được mở rộng thêm $x_k = 0$. Ngược lại nếu $\text{X}(\mathcal{F}_1, \mathcal{G}_1)$ trả về một vectơ $x$, trả về cùng vectơ đó được mở rộng thêm $x_k = 1$. Ngược lại trả về $\Lambda$. $\blacksquare$

Nếu $N = |\mathcal{F}| + |\mathcal{G}|$, hãy chứng minh rằng bước X1 được thực thi tối đa $N^{O(\log N)^2}$ lần. *Gợi ý:* Chứng minh rằng chúng ta luôn có $\rho \le 1 - 1/\lg N$ ở bước X3.

**28.** $[21]$ (W. V. Quine, 1952.) Nếu $f(x_1, \dots, x_n)$ là một hàm Boole với các prime implicant $p_1, \dots, p_q$, đặt $g(y_1, \dots, y_q) = \bigwedge_{f(x)=1} \bigvee \{y_j \mid p_j(x) = 1\}$. Chẳng hạn, hàm "ngẫu nhiên" (22) đúng tại tám điểm (28), và nó có năm prime implicant được cho bởi (29) và (30); vì vậy $g(y_1, \dots, y_5)$ là
$$\begin{aligned}
(y_1 \lor y_2) &\land (y_1) \land (y_2 \lor y_3) \land (y_4) \land (y_3 \lor y_5) \land (y_5) \land (y_5) \land (y_4 \lor y_5) \\
&= (y_1 \land y_2 \land y_4 \land y_5) \lor (y_1 \land y_3 \land y_4 \land y_5)
\end{aligned}$$
trong trường hợp này. Chứng minh rằng mọi biểu thức DNF ngắn nhất cho $f$ đều tương ứng với một prime implicant của hàm đơn điệu $g$.

**29.** $[22]$ (Một vài bài tập tiếp theo được dành cho các thuật toán xử lý các implicant của các hàm Boole bằng cách biểu diễn các điểm của khối siêu lập phương $n$ chiều dưới dạng các số $n$ bit $(b_{n-1}\dots b_1b_0)_2$, thay vì dưới dạng các xâu bit $x_1\dots x_n$.) Cho trước một vị trí bit $j$, và cho trước các giá trị $n$ bit $v_0 < v_1 < \dots < v_{m-1}$, hãy giải thích cách tìm tất cả các cặp $(k, k')$ sao cho $0 \le k < k' < m$ và $v_{k'} = v_k \oplus 2^j$, theo thứ tự tăng dần của $k$. Thời gian chạy của thủ tục của bạn phải là $O(m)$, nếu các phép toán theo từng bit trên các từ $n$ bit tốn thời gian hằng số.

► **30.** $[27]$ Bài viết đã chỉ ra rằng một implicant của một hàm Boole có thể được xem như một khối siêu lập phương con chẳng hạn như $01{*}0{*}$, nằm trong tập hợp $V$ gồm tất cả các điểm mà tại đó hàm nhận giá trị đúng. Mọi khối siêu lập phương con đều có thể được biểu diễn dưới dạng một cặp số nhị phân $a = (a_{n-1}\dots a_0)_2$ và $b = (b_{n-1}\dots b_0)_2$, trong đó $a$ ghi lại vị trí của các dấu hoa thị và $b$ ghi lại các bit ở các vị trí không phải $*$. Ví dụ, các số $a = (00101)_2$ và $b = (01000)_2$ biểu diễn khối siêu lập phương con $c = 01{*}0{*}$. Chúng ta luôn có $a \,\&\, b = 0$.

"Bạn đồng hành thứ $j$" ($j$-buddy) của một khối siêu lập phương con được định nghĩa bất cứ khi nào $a_j = 0$, bằng cách đổi $b$ thành $b \oplus 2^j$. Chẳng hạn, $01{*}0{*}$ có ba bạn đồng hành, cụ thể là bạn đồng hành thứ $4$ của nó là $11{*}0{*}$, bạn đồng hành thứ $3$ của nó là $00{*}0{*}$, và bạn đồng hành thứ $1$ của nó là $01{*}1{*}$. Mọi khối siêu lập phương con $c \subseteq V$ có thể được gán một giá trị thẻ (tag) $(t_{n-1}\dots t_0)_2$, trong đó $t_j = 1$ khi và chỉ khi bạn đồng hành thứ $j$ của $c$ được định nghĩa và được chứa trong $V$. Với định nghĩa này, $c$ biểu diễn một khối siêu lập phương con cực đại (do đó là một prime implicant) khi và chỉ khi thẻ của nó bằng không.

Hãy sử dụng các khái niệm này để thiết kế một thuật toán tìm tất cả các khối siêu lập phương con cực đại $(a, b)$ của một tập hợp cho trước $V$, trong đó $V$ được biểu diễn bởi các số $n$ bit $v_0 < v_1 < \dots < v_{m-1}$.

► **31.** $[28]$ Thuật toán trong bài tập 30 đòi hỏi một danh sách đầy đủ gồm tất cả các điểm mà tại đó một hàm Boole nhận giá trị đúng, và danh sách đó có thể khá dài. Do đó chúng ta có thể thích làm việc trực tiếp với các khối siêu lập phương con hơn, không bao giờ đi xuống mức của các bộ $n$ tường minh trừ khi

<!-- [Vol. 4A | Book Page 83 | PDF Page 100] -->
<a id="page-83"></a>

cần thiết. Chìa khóa cho những phương pháp mức cao hơn như vậy là khái niệm *đồng thuận* (consensus) giữa hai khối siêu lập phương con $c$ và $c'$, được ký hiệu là $c \sqcup c'$ và được định nghĩa là khối siêu lập phương con lớn nhất $c''$ sao cho
$$c'' \subseteq c \cup c', \qquad c'' \not\subseteq c, \quad\text{và}\quad c'' \not\subseteq c'.$$
Một $c''$ như vậy không phải lúc nào cũng tồn tại. Ví dụ, nếu $c = 000{*}$ và $c' = {*}111$, mọi khối siêu lập phương con được chứa trong $c \cup c'$ đều được chứa hoặc trong $c$ hoặc trong $c'$.
- a) Chứng minh rằng phần đồng thuận, khi nó tồn tại, có thể được tính theo từng thành phần bằng cách sử dụng các công thức sau đây ở mỗi vị trí tọa độ:
  $$x \sqcup x = x \sqcup {*} = {*} \sqcup x = x \quad\text{và}\quad x \sqcup \bar{x} = {*} \sqcup {*} = {*}, \qquad\text{với } x = 0\text{ và } x = 1.$$
  Hơn nữa, $c \sqcup c'$ tồn tại khi và chỉ khi quy tắc $x \sqcup \bar{x} = {*}$ được sử dụng ở đúng một thành phần.
- b) Một khối siêu lập phương con có $k$ dấu hoa thị được gọi là một khối lập phương $k$ chiều ($k$-cube). Chứng minh rằng, nếu $c$ là một $k$-cube và $c'$ là một $k'$-cube, và nếu phần đồng thuận $c'' = c \sqcup c'$ tồn tại, thì $c''$ là một $k''$-cube trong đó $1 \le k'' \le \min(k, k') + 1$.
- c) Nếu $C$ và $C'$ là các họ khối siêu lập phương con, đặt
  $$C \sqcup C' = \{\, c \sqcup c' \mid c \in C,\ c' \in C',\text{ và } c \sqcup c'\text{ tồn tại}\,\}.$$
  Giải thích tại sao thuật toán sau đây hoạt động đúng.

**Thuật toán E** (*Tìm các khối siêu lập phương con cực đại*). Cho một họ $C$ gồm các khối siêu lập phương con của khối siêu lập phương $n$ chiều, thuật toán này xuất ra các khối siêu lập phương con cực đại của $V = \bigcup_{c \in C} c$, mà không thực sự tính toán bản thân tập hợp $V$.
- **E1.** [Khởi tạo.] Đặt $j \leftarrow 0$. Xóa bất kỳ khối siêu lập phương con $c$ nào của $C$ được chứa trong một khối khác.
- **E2.** [Hoàn tất?] (Tại thời điểm này, mọi $j$-cube $\subseteq V$ đều được chứa trong một phần tử nào đó của $C$, và $C$ không chứa bất kỳ $k$-cube nào với $k < j$.) Nếu $C$ rỗng, thuật toán kết thúc.
- **E3.** [Lấy các phần đồng thuận.] Đặt $C' \leftarrow C \sqcup C$, và loại bỏ tất cả các khối siêu lập phương con khỏi $C'$ mà là các $k$-cube với $k \le j$. Trong khi thực hiện phép tính này, đồng thời xuất ra bất kỳ $j$-cube $c \in C$ nào mà đối với nó $c \sqcup C$ không tạo ra một $(j + 1)$-cube của $C'$.
- **E4.** [Tiến lên.] Đặt $C \leftarrow C \cup C'$, nhưng xóa tất cả các $j$-cube khỏi hợp này. Sau đó xóa bất kỳ khối siêu lập phương con $c \in C$ nào được chứa trong một khối khác. Đặt $j \leftarrow j + 1$ và chuyển sang E2. $\blacksquare$

(Xem bài tập 7.1.3–142 để biết một cách hiệu quả nhằm thực hiện các phép tính này.)

► **32.** $[M29]$ Cho $c_1, \dots, c_m$ là các khối siêu lập phương con của khối siêu lập phương $n$ chiều.
- a) Chứng minh rằng $c_1 \cup \dots \cup c_m$ chứa tối đa một khối siêu lập phương con cực đại $c$ mà không được chứa trong $c_1 \cup \dots \cup c_{j-1} \cup c_{j+1} \cup \dots \cup c_m$ với bất kỳ $j \in \{1, \dots, m\}$ nào. (Nếu $c$ tồn tại, chúng ta gọi nó là *đồng thuận suy rộng* (generalized consensus) của $c_1, \dots, c_m$, bởi vì $c = c_1 \sqcup c_2$ theo ký hiệu của bài tập 31 khi $m = 2$.)
- b) Tìm một tập hợp gồm $m$ khối siêu lập phương con mà đối với nó mỗi tập con trong số $2^m - 1$ tập con khác rỗng của $\{c_1, \dots, c_m\}$ đều có một đồng thuận suy rộng.
- c) Chứng minh rằng một DNF có $m$ implicant có tối đa $2^m - 1$ prime implicant.
- d) Tìm một DNF có $m$ implicant và $2^m - 1$ prime implicant.

**33.** $[M21]$ Cho $f(x_1, \dots, x_n)$ là một trong số $\binom{2^n}{m}$ hàm Boole nhận giá trị đúng tại đúng $m$ điểm. Nếu $f$ được chọn ngẫu nhiên, xác suất để $x_1 \land \dots \land x_k$ là (a) một implicant của $f$? (b) một prime implicant của $f$ là bao nhiêu? [Hãy đưa ra câu trả lời cho phần (b) dưới dạng một tổng; nhưng hãy tính nó dưới dạng đóng khi $k = n$.]

<!-- [Vol. 4A | Book Page 84 | PDF Page 101] -->
<a id="page-84"></a>

► **34.** $[HM37]$ Tiếp tục bài tập 33, gọi $c(m, n)$ là tổng số implicant trung bình, và gọi $p(m, n)$ là tổng số prime implicant trung bình.
- a) Nếu $0 \le m \le 2^n/n$, hãy chứng minh rằng $m \le c(m, n) \le \frac{3}{2}m + O(m/n)$ và $p(m, n) \ge m e^{-1} + O(m/n)$; do đó $p(m, n) = \Theta\bigl(c(m, n)\bigr)$ trong phạm vi này.
- b) Bây giờ giả sử $2^n/n \le m \le (1 - \epsilon)2^n$, trong đó $\epsilon$ là một hằng số dương cố định. Định nghĩa các số $t$ và $\alpha_{mn}$ bởi các hệ thức
  $$n^{-4/3} \le \left(\frac{m}{2^n}\right)^{2^t} = \alpha_{mn} < n^{-2/3}, \qquad t \text{ nguyên}.$$
  Biểu diễn các giá trị tiệm cận của $c(m, n)$ và $p(m, n)$ theo $n$, $t$, và $\alpha_{mn}$. [*Gợi ý:* Chứng minh rằng hầu như tất cả các implicant đều có đúng $n - t$ hoặc $n - t - 1$ chữ.]
- c) Ước lượng $c(m, n)/p(m, n)$ khi $m = 2^{n-1}$ và $n = \bigl\lfloor (\ln t - \ln \ln t)2^{2^t} \bigr\rfloor$, $t$ nguyên.
- d) Chứng minh rằng $c(m, n)/p(m, n) = O(\log \log n / \log \log \log n)$ khi $m \le (1 - \epsilon)2^n$.

► **35.** $[M25]$ Một DNF được gọi là *trực giao* (orthogonal) nếu các implicant của nó tương ứng với các khối siêu lập phương con rời nhau. Các dạng chuẩn tắc tuyển trực giao đặc biệt hữu ích khi đa thức độ tin cậy (reliability polynomial) của bài tập 13 đang được tính toán hoặc ước lượng.

DNF đầy đủ của mọi hàm hiển nhiên là trực giao, bởi vì các khối siêu lập phương con của nó là các điểm đơn lẻ. Nhưng chúng ta thường có thể tìm thấy một DNF trực giao có ít implicant hơn đáng kể, đặc biệt là khi hàm là đơn điệu. Chẳng hạn, hàm $(x_1 \land x_2) \lor (x_2 \land x_3) \lor (x_3 \land x_4)$ đúng tại tám điểm, và nó có DNF trực giao là
$$(x_1 \land x_2) \lor (\bar{x}_1 \land x_2 \land x_3) \lor (\bar{x}_2 \land x_3 \land x_4).$$
Nói cách khác, các khối siêu lập phương con chồng lấp nhau $11{*}{*}$, ${*}11{*}$, ${*}{*}11$ có thể được thay thế bằng các khối siêu lập phương con rời nhau $11{*}{*}$, $011{*}$, ${*}011$. Sử dụng ký hiệu nhị phân cho các khối siêu lập phương con trong bài tập 30, các khối siêu lập phương con này có các mã hoa thị là $0011$, $0001$, $1000$ và các mã bit là $1100$, $0110$, $0011$.

Mọi hàm đơn điệu đều có thể được định nghĩa bởi một danh sách các mã bit $B_1, \dots, B_p$, khi các mã hoa thị lần lượt là $\bar{B}_1, \dots, \bar{B}_p$. Cho một danh sách như vậy, gọi "bóng" (shadow) $S_k$ của $B_k$ là phép OR theo từng bit của $B_j \,\&\, \bar{B}_k$, với mọi $1 \le j < k$ sao cho $\nu(B_j \,\&\, \bar{B}_k) = 1$:
$$S_k = \beta_{1k} \mid \dots \mid \beta_{(k-1)k}, \qquad \beta_{jk} = \bigl((B_j \,\&\, \bar{B}_k) \oplus ((B_j \,\&\, \bar{B}_k) - 1)\bigr) \mathbin{\dot{-}} \bigl((B_j \,\&\, \bar{B}_k) - 1\bigr).$$
Ví dụ, khi các mã bit là $(B_1, B_2, B_3) = (1100, 0110, 0011)$, chúng ta nhận được các mã bóng $(S_1, S_2, S_3) = (0000, 1000, 0100)$.
- a) Chứng minh rằng các mã hoa thị $A'_j = \bar{B}_j - S_j$ và các mã bit $B_j$ định nghĩa các khối siêu lập phương con phủ cùng các điểm như các khối siêu lập phương con có mã hoa thị $A_j = \bar{B}_j$.
- b) Một danh sách các mã bit $B_1, \dots, B_p$ được gọi là một *phép bóc vỏ* (shelling) nếu $B_j \,\&\, S_k$ khác không với mọi $1 \le j < k \le p$. Chẳng hạn, $(1100, 0110, 0011)$ là một phép bóc vỏ; nhưng nếu chúng ta sắp xếp các mã bit đó theo thứ tự $(1100, 0011, 0110)$ thì điều kiện bóc vỏ bị vi phạm khi $j = 1$ và $k = 2$, mặc dù chúng ta thực sự có $S_3 = 1001$. Chứng minh rằng các khối siêu lập phương con trong phần (a) rời nhau khi và chỉ khi danh sách các mã bit là một phép bóc vỏ.
- c) Theo Định lý Q, mọi prime implicant đều phải xuất hiện trong số các $B$ khi chúng ta biểu diễn một hàm Boole đơn điệu theo cách này. Nhưng đôi khi chúng ta cần thêm các implicant bổ sung nếu muốn các khối siêu lập phương con rời nhau. Ví dụ, không có phép bóc vỏ nào cho các mã bit $1100$ và $0011$. Tuy nhiên, hãy chỉ ra rằng chúng ta có thể thu được một phép bóc vỏ cho hàm $(x_1 \land x_2) \lor (x_3 \land x_4)$ này bằng cách thêm một mã bit nữa. DNF trực giao thu được là gì?
- d) Hoán vị các mã bit $\{11000, 01100, 00110, 00011, 11010\}$ để thu được một phép bóc vỏ.
- e) Thêm hai mã bit vào tập hợp $\{110000, 011000, 001100, 000110, 000011\}$ nhằm tạo thành một danh sách bóc vỏ được (shellable list).

<!-- [Vol. 4A | Book Page 85 | PDF Page 102] -->
<a id="page-85"></a>

**36.** $[M21]$ Tiếp tục bài tập 35, cho $f$ là một hàm đơn điệu bất kỳ, không đồng nhất bằng $1$. Chứng minh rằng tập hợp các vectơ bit
$$B = \{\, x \mid f(x) = 1\text{ và }f(x') = 0\,\}, \qquad x' = x \,\&\, (x - 1),$$
luôn bóc vỏ được khi được liệt kê theo thứ tự từ điển giảm dần. (Vectơ $x'$ thu được từ $x$ bằng cách xóa số $1$ ngoài cùng bên phải thành $0$.) Ví dụ, phương pháp này tạo ra một DNF trực giao cho $(x_1 \land x_2) \lor (x_3 \land x_4)$ từ danh sách $(1100, 1011, 0111, 0011)$.

► **37.** $[M31]$ Tìm một DNF bóc vỏ được cho $(x_1 \land x_2) \lor (x_3 \land x_4) \lor \dots \lor (x_{2n-1} \land x_{2n})$ có $2^n - 1$ implicant, và chứng minh rằng không có DNF trực giao nào cho hàm này có ít implicant hơn.

**38.** $[05]$ Có khó để kiểm tra tính thỏa mãn được của các hàm ở dạng chuẩn tắc *tuyển* hay không?

► **39.** $[25]$ Cho $f(x_1, \dots, x_n)$ là một công thức Boole được biểu diễn dưới dạng một cây nhị phân mở rộng với $N$ nút trong và $N + 1$ lá. Mỗi lá được gán nhãn bằng một biến $x_k$, và mỗi nút trong được gán nhãn bằng một trong mười sáu toán tử hai ngôi trong Bảng 1; việc áp dụng các toán tử từ dưới lên trên mang lại $f(x_1, \dots, x_n)$ làm giá trị của gốc.

Hãy giải thích cách kiến tạo một công thức $F(x_1, \dots, x_n, y_1, \dots, y_N)$ ở dạng 3CNF, có đúng $4N + 1$ mệnh đề, sao cho $f(x_1, \dots, x_n) = \exists y_1 \dots \exists y_N F(x_1, \dots, x_n, y_1, \dots, y_N)$. (Do đó $f$ thỏa mãn được khi và chỉ khi $F$ thỏa mãn được.)

**40.** $[23]$ Cho một đồ thị vô hướng $G$, hãy kiến tạo các mệnh đề sau đây trên các biến Boole $\{p_{uv} \mid u \ne v\} \cup \{q_{uvw} \mid u \ne v,\ u \ne w,\ v \ne w,\ u \not\mathrel{\text{---}} w\}$, trong đó $u$, $v$, và $w$ biểu thị các đỉnh của $G$:
$$\begin{aligned}
A &= \bigwedge \{\, (p_{uv} \lor p_{vu}) \land (\bar{p}_{uv} \lor \bar{p}_{vu}) \mid u \ne v \,\}; \\
B &= \bigwedge \{\, (\bar{p}_{uv} \lor \bar{p}_{vw} \lor p_{uw}) \mid u \ne v,\ u \ne w,\ v \ne w \,\}; \\
C &= \bigwedge \{\, (\bar{q}_{uvw} \lor p_{uv}) \land (\bar{q}_{uvw} \lor p_{vw}) \land (q_{uvw} \lor \bar{p}_{uv} \lor \bar{p}_{vw}) \mid u \ne v,\ u \ne w,\ v \ne w,\ u \not\mathrel{\text{---}} w \,\}; \\
D &= \bigwedge \bigl\{\, \bigl(\bigvee_{v \notin \{u, w\}} (q_{uvw} \lor q_{wvu})\bigr) \bigm| u \ne w,\ u \not\mathrel{\text{---}} w \,\bigr\}.
\end{aligned}$$
Chứng minh rằng công thức $A \land B \land C \land D$ thỏa mãn được khi và chỉ khi $G$ có một đường đi Hamilton. *Gợi ý:* Hãy nghĩ về $p_{uv}$ như phát biểu '$u < v$'.

**41.** $[20]$ (*Nguyên lý chuồng bồ câu.*) Hòn đảo San Serriffe có $m$ con chim bồ câu và $n$ cái chuồng. Tìm một dạng chuẩn tắc hội thỏa mãn được khi và chỉ khi mỗi con chim bồ câu có thể là kẻ cư ngụ duy nhất của ít nhất một cái chuồng.

**42.** $[20]$ Tìm một CNF ngắn, không thỏa mãn được mà không hoàn toàn tầm thường, mặc dù nó bao gồm toàn các mệnh đề Horn đồng thời cũng là các mệnh đề Krom.

**43.** $[20]$ Có cách hiệu quả nào để quyết định tính thỏa mãn được của một dạng chuẩn tắc hội bao gồm hoàn toàn các mệnh đề Horn và/hoặc các mệnh đề Krom (có thể trộn lẫn nhau) hay không?

**44.** $[M23]$ Hoàn tất phép chứng minh của Định lý H bằng cách nghiên cứu các hệ quả của (33).

**45.** $[M20]$ (a) Chứng minh rằng đúng một nửa số hàm Horn của $n$ biến là xác định. (b) Đồng thời chứng minh rằng có nhiều hàm Horn của $n$ biến hơn các hàm đơn điệu của $n$ biến (trừ khi $n = 0$).

**46.** $[20]$ Những cặp ký tự nào trong số $11 \times 11$ cặp ký tự `\texttt{xy}` có thể xuất hiện cạnh nhau trong văn phạm phi ngữ cảnh (34)?

**47.** $[20]$ Cho một dãy các quan hệ $j \prec k$ với $1 \le j, k \le n$ như trong Thuật toán 2.2.3T (sắp xếp tôpô), hãy xét các mệnh đề
$$x_{j_1} \land \dots \land x_{j_t} \implies x_k \qquad\text{với } 1 \le k \le n,$$
trong đó $\{j_1, \dots, j_t\}$ là tập hợp các phần tử sao cho $j_i \prec k$. So sánh hành vi của Thuật toán C trên các mệnh đề này với hành vi của Thuật toán 2.2.3T.

<!-- [Vol. 4A | Book Page 86 | PDF Page 103] -->
<a id="page-86"></a>

► **48.** $[21]$ Đâu là một cách tốt để kiểm tra tính thỏa mãn được của một tập hợp các mệnh đề Horn?

**49.** $[22]$ Chứng minh rằng, nếu $f(x_1, \dots, x_n)$ và $g(x_1, \dots, x_n)$ đều được định nghĩa bởi các mệnh đề Horn ở dạng CNF, thì có một cách dễ dàng để kiểm tra xem $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ với mọi $x_1, \dots, x_n$ hay không.

**50.** $[HM42]$ Có $(n + 2)2^{n-1}$ mệnh đề Horn khả dĩ trên $n$ biến. Chọn ngẫu nhiên $c \cdot 2^n$ mệnh đề trong số chúng, cho phép lặp lại, trong đó $c > 0$; và gọi $P_n(c)$ là xác suất để tất cả các mệnh đề được chọn đều đồng thời thỏa mãn được. Chứng minh rằng
$$\lim_{n \to \infty} P_n(c) = 1 - (1 - e^{-c})(1 - e^{-2c})(1 - e^{-4c})(1 - e^{-8c})\dots\,.$$

► **51.** $[22]$ Rất nhiều trò chơi hai người có thể được định nghĩa bằng cách chỉ định một đồ thị có hướng trong đó mỗi đỉnh biểu diễn một thế cờ (game position). Có hai người chơi, Alice và Bob, cùng xây dựng một đường đi định hướng bằng cách bắt đầu tại một đỉnh cụ thể và lần lượt mở rộng đường đi, mỗi lần một cung. Trước khi trò chơi bắt đầu, mỗi đỉnh hoặc đã được đánh dấu A (nghĩa là Alice thắng), hoặc được đánh dấu B (nghĩa là Bob thắng), hoặc được đánh dấu C (nghĩa là con mèo thắng — tức hòa cờ), hoặc được để trống không đánh dấu.

Khi đường đi chạm tới một đỉnh $v$ được đánh dấu A hoặc B, người chơi đó thắng. Trò chơi dừng lại mà không có người thắng nếu $v$ đã được thăm trước đó, với cùng người chơi tới lượt đi. Nếu $v$ được đánh dấu C, người chơi đang tới lượt có quyền chọn chấp nhận một ván hòa; ngược lại người đó phải chọn một cung đi ra để mở rộng đường đi, và người chơi kia trở thành người tới lượt. (Nếu $v$ là một đỉnh không được đánh dấu có bán bậc ra bằng không, người chơi đang tới lượt bị thua.)

Gắn bốn biến mệnh đề $A^+(v)$, $A^-(v)$, $B^+(v)$, và $B^-(v)$ với mỗi đỉnh $v$ của đồ thị, hãy giải thích cách kiến tạo một tập hợp các mệnh đề Horn xác định sao cho $A^+(v)$ nằm trong lõi khi và chỉ khi Alice có thể ép thắng khi đường đi bắt đầu tại $v$ và cô ấy đi trước; $A^-(v)$ nằm trong lõi khi và chỉ khi Bob có thể ép cô ấy thua trong ván chơi đó; $B^+(v)$ và $B^-(v)$ tương tự với $A^+(v)$ và $A^-(v)$, nhưng đổi ngược vai trò.

**52.** $[25]$ (*Các trò chơi Boole.*) Bất kỳ hàm Boole $f(x_1, \dots, x_n)$ nào cũng dẫn đến một trò chơi gọi là "tiến hai bước hoặc lùi một bước", theo cách sau đây: Có hai người chơi, $0$ và $1$, lặp đi lặp lại việc gán giá trị cho các biến $x_j$; người chơi $y$ cố gắng làm cho $f(x_1, \dots, x_n)$ bằng $y$. Ban đầu tất cả các biến đều chưa được gán giá trị, và con trỏ vị trí $m$ bằng không. Hai người chơi thay phiên nhau, và người chơi đang tới lượt hoặc đặt $m \leftarrow m + 2$ (nếu $m + 2 \le n$) hoặc đặt $m \leftarrow m - 1$ (nếu $m - 1 \ge 1$), sau đó đặt
$$\begin{cases}
x_m \leftarrow 0 \text{ hoặc } 1, & \text{nếu } x_m \text{ trước đó chưa được gán giá trị}; \\
x_m \leftarrow \bar{x}_m, & \text{nếu } x_m \text{ trước đó đã được gán giá trị}.
\end{cases}$$
Trò chơi kết thúc ngay khi một giá trị đã được gán cho tất cả các biến; khi đó $f(x_1, \dots, x_n)$ là người chiến thắng. Một kết quả hòa được tuyên bố nếu cùng một trạng thái (bao gồm cả giá trị của $m$) đạt tới hai lần. Lưu ý rằng có tối đa bốn nước đi khả dĩ tại bất kỳ thời điểm nào.

Hãy nghiên cứu các ví dụ của trò chơi này khi $2 \le n \le 9$, trong bốn trường hợp sau đây:
- a) $f(x_1, \dots, x_n) = [x_1\dots x_n < x_n\dots x_1]$ (theo thứ tự từ điển);
- b) $f(x_1, \dots, x_n) = x_1 \oplus \dots \oplus x_n$;
- c) $f(x_1, \dots, x_n) = [x_1\dots x_n \text{ không chứa hai số } 1\text{ liên tiếp nào}]$;
- d) $f(x_1, \dots, x_n) = [(x_1\dots x_n)_2 \text{ là số nguyên tố}]$.

**53.** $[23]$ Chứng minh rằng lễ hội hài kịch bất khả thi của (37) *có thể* được xếp lịch nếu thực hiện một sự thay đổi đối với các yêu cầu của chỉ riêng (a) Tomlin; (b) Unwin; (c) Vegas; (d) Xie; (e) Yankovic; (f) Zany.

**54.** $[20]$ Cho $S = \{u_1, u_2, \dots, u_k\}$ là tập hợp các chữ trong một thành phần liên thông mạnh nào đó của một đồ thị có hướng tương ứng với một công thức 2CNF như trong Hình 6. Chứng minh rằng $S$ chứa cả một biến lẫn phần bù của nó khi và chỉ khi $u_j = \bar{u}_1$ với một $j$ nào đó có $2 \le j \le k$.

<!-- [Vol. 4A | Book Page 87 | PDF Page 104] -->
<a id="page-87"></a>

► **55.** $[30]$ Gọi $f(x_1, \dots, x_n)$ là một *hàm Horn đổi tên* (renamed Horn function) nếu có các hằng số Boole $y_1, \dots, y_n$ sao cho $f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ là một hàm Horn.
- a) Cho $f(x_1, \dots, x_n)$ ở dạng CNF, hãy giải thích cách kiến tạo $g(y_1, \dots, y_n)$ ở dạng 2CNF sao cho các mệnh đề của $f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ là các mệnh đề Horn khi và chỉ khi $g(y_1, \dots, y_n) = 1$.
- b) Thiết kế một thuật toán quyết định trong $O(m)$ bước xem tất cả các mệnh đề của một CNF cho trước có độ dài $m$ có thể được chuyển đổi thành các mệnh đề Horn bằng cách lấy phần bù một tập con nào đó của các biến hay không.

► **56.** $[20]$ Bài toán thỏa mãn được cho một hàm Boole $f(x_1, x_2, \dots, x_n)$ có thể được phát biểu một cách hình thức như câu hỏi xem công thức lượng từ hóa
$$\exists x_1\,\exists x_2\dots \exists x_n\, f(x_1, x_2, \dots, x_n)$$
có đúng hay không; ở đây '$\exists x_j\, \alpha$' có nghĩa là, "tồn tại một giá trị Boole $x_j$ sao cho $\alpha$ đúng".

Một bài toán tính giá trị tổng quát hơn nhiều nảy sinh khi chúng ta thay thế một hoặc nhiều lượng từ tồn tại $\exists x_j$ bằng lượng từ phổ dụng $\forall x_j$, trong đó '$\forall x_j\, \alpha$' có nghĩa là, "với mọi giá trị Boole $x_j$, $\alpha$ đúng".

Những công thức nào trong tám công thức lượng từ hóa $\exists x\,\exists y\,\exists z\, f(x, y, z)$, $\exists x\,\exists y\,\forall z\, f(x, y, z)$, $\dots$, $\forall x\,\forall y\,\forall z\, f(x, y, z)$ là đúng khi $f(x, y, z) = (x \lor y) \land (\bar{x} \lor z) \land (y \lor \bar{z})$?

► **57.** $[30]$ (B. Aspvall, M. F. Plass, và R. E. Tarjan.) Tiếp tục bài tập 56, hãy thiết kế một thuật toán quyết định trong thời gian tuyến tính xem một công thức đã lượng từ hóa đầy đủ cho trước $f(x_1, \dots, x_n)$ có đúng hay không, khi $f$ là một công thức bất kỳ ở dạng 2CNF (bất kỳ phép hội nào của các mệnh đề Krom).

► **58.** $[37]$ Tiếp tục bài tập 57, hãy thiết kế một thuật toán hiệu quả quyết định xem một phép hội đã lượng từ hóa đầy đủ cho trước của các mệnh đề *Horn* có đúng hay không.

► **59.** $[M20]$ (D. Pehoushek và R. Fraer, 1997.) Nếu bảng chân trị cho $f(x_1, x_2, \dots, x_n)$ có số $1$ tại đúng $k$ vị trí, hãy chứng minh rằng có đúng $k$ công thức lượng từ hóa đầy đủ $\mathsf{Q}x_1\,\mathsf{Q}x_2\dots \mathsf{Q}x_n\, f(x_1, x_2, \dots, x_n)$ là đúng, khi mỗi $\mathsf{Q}$ là hoặc $\exists$ hoặc $\forall$.

**60.** $[12]$ Những biểu thức nào sau đây mang lại trung vị $\langle xyz \rangle$, như được định nghĩa trong (43)?
- (a) $(x \land y) \oplus (y \land z) \oplus (x \land z)$.
- (b) $(x \lor y) \oplus (y \lor z) \oplus (x \lor z)$.
- (c) $(x \oplus y) \land (y \oplus z) \land (x \oplus z)$.
- (d) $(x \equiv y) \oplus (y \equiv z) \oplus (x \equiv z)$.
- (e) $(x \mathbin{\overline{\land}} y) \land (y \mathbin{\overline{\land}} z) \land (x \mathbin{\overline{\land}} z)$.
- (f) $(x \mathbin{\overline{\land}} y) \lor (y \mathbin{\overline{\land}} z) \lor (x \mathbin{\overline{\land}} z)$.

**61.** $[13]$ Đúng hay sai: Nếu $\circ$ là một phép toán bất kỳ trong số các phép toán hai ngôi Boole trong Bảng 1, chúng ta có luật phân phối $w \circ \langle xyz \rangle = \bigl\langle (w \circ x)(w \circ y)(w \circ z) \bigr\rangle$.

**62.** $[25]$ (C. Schensted.) Nếu $f(x_1, \dots, x_n)$ là một hàm Boole đơn điệu và $n \ge 3$, hãy chứng minh công thức khai triển trung vị
$$f(x_1, \dots, x_n) = \bigl\langle f(x_1, x_1, x_3, x_4, \dots, x_n) f(x_1, x_2, x_2, x_4, \dots, x_n) f(x_3, x_2, x_3, x_4, \dots, x_n) \bigr\rangle.$$

**63.** $[20]$ Phương trình (49) chỉ ra cách tính trung vị của năm phần tử thông qua các trung vị của ba phần tử. Ngược lại, chúng ta có thể tính $\langle xyz \rangle$ bằng một chương trình con tính các trung vị của năm phần tử hay không?

**64.** $[23]$ (S. B. Akers, Jr.) (a) Chứng minh rằng một hàm Boole $f(x_1, \dots, x_n)$ là đơn điệu và tự đối ngẫu khi và chỉ khi nó thỏa mãn điều kiện sau đây:
$$\text{Với mọi } x = x_1\dots x_n \text{ và } y = y_1\dots y_n \text{ tồn tại } k \text{ sao cho } f(x) = x_k \text{ và } f(y) = y_k.$$
(b) Giả sử $f$ không xác định đối với một số giá trị nhất định, nhưng điều kiện đã nêu nghiệm đúng bất cứ khi nào cả $f(x)$ và $f(y)$ đều xác định. Chứng minh rằng có một hàm Boole đơn điệu tự đối ngẫu $g$ sao cho $g(x) = f(x)$ bất cứ khi nào $f(x)$ xác định.

► **65.** $[M21]$ Bất kỳ tập con $X$ nào của $\{1, 2, \dots, n\}$ đều tương ứng với một vectơ nhị phân $x = x_1 x_2 \dots x_n$ thông qua quy tắc $x_j = [j \in X]$. Và bất kỳ họ $\mathcal{F}$ nào gồm các tập con như vậy cũng tương ứng với một hàm Boole $f(x) = f(x_1, x_2, \dots, x_n)$ của $n$ biến, thông qua quy tắc $f(x) = [X \in \mathcal{F}]$. Do đó

<!-- [Vol. 4A | Book Page 88 | PDF Page 105] -->
<a id="page-88"></a>

mọi phát biểu về các họ tập con đều tương ứng với một phát biểu về các hàm Boole, và ngược lại.

Một họ $\mathcal{F}$ được gọi là *giao nhau* (intersecting) nếu $X \cap Y \ne \emptyset$ bất cứ khi nào $X, Y \in \mathcal{F}$. Một họ giao nhau bị mất đi tính chất này bất cứ khi nào chúng ta cố gắng thêm vào một tập con khác được gọi là *cực đại* (maximal). Chứng minh rằng $\mathcal{F}$ là một họ giao nhau cực đại khi và chỉ khi hàm Boole tương ứng $f$ là đơn điệu và tự đối ngẫu.

► **66.** $[M25]$ Một *nhóm nghị sự* (*coterie*) của $\{1, \dots, n\}$ là một họ $\mathcal{C}$ gồm các tập con được gọi là *các túc số* (*quorums*), có các tính chất sau đây bất cứ khi nào $Q \in \mathcal{C}$ và $Q' \in \mathcal{C}$: (i) $Q \cap Q' \ne \emptyset$; (ii) $Q \subseteq Q'$ kéo theo $Q = Q'$. Coterie $\mathcal{C}$ *thống trị* (dominates) coterie $\mathcal{C}'$ nếu $\mathcal{C} \ne \mathcal{C}'$ và nếu, với mọi $Q' \in \mathcal{C}'$, có một $Q \in \mathcal{C}$ với $Q \subseteq Q'$. Ví dụ, coterie $\{\{1, 2\}, \{2, 3\}\}$ bị thống trị bởi $\{\{1, 2\}, \{1, 3\}, \{2, 3\}\}$ và cũng bị thống trị bởi $\{\{2\}\}$. [Các coterie được giới thiệu trong các bài báo kinh điển của L. Lamport, *CACM* **21** (1978), 558–565; H. Garcia-Molina và D. Barbara, *JACM* **32** (1985), 841–860. Chúng có vô số ứng dụng trong các giao thức hệ thống phân tán, bao gồm loại trừ tương hỗ (mutual exclusion), nhân bản dữ liệu, và máy chủ tên miền. Trong các ứng dụng này $\mathcal{C}$ được ưa chuộng hơn bất kỳ coterie nào mà nó thống trị.]

Chứng minh rằng $\mathcal{C}$ là một coterie không bị thống trị khi và chỉ khi các túc số (quorums) của nó là các tập chỉ số của các biến trong các prime implicant của một hàm Boole đơn điệu tự đối ngẫu $f(x_1, \dots, x_n)$. (Do đó Bảng 2 minh họa các coterie không bị thống trị trên $\{1, 2, 3, 4\}$.)

► **67.** $[M30]$ (J. W. Milnor và C. Schensted.) Một lưới tam giác cấp $n$, được minh họa ở đây cho $n = 3$, chứa $(n + 2)(n + 1)/2$ điểm với "tọa độ trọng tâm" không âm $xyz$, trong đó $x + y + z = n$. Hai điểm là kề nhau nếu chúng sai khác nhau $\pm 1$ ở đúng hai vị trí tọa độ. Một điểm được gọi là nằm trên cạnh $x$ nếu tọa độ $x$ của nó bằng không, trên cạnh $y$ nếu tọa độ $y$ của nó bằng không, hoặc trên cạnh $z$ nếu tọa độ $z$ của nó bằng không; do đó mỗi cạnh chứa $n + 1$ điểm. Nếu $n > 0$, một điểm nằm trên hai cạnh khác nhau khi và chỉ khi nó chiếm một trong ba vị trí góc.

![Lưới tam giác cấp 3 với các tọa độ trọng tâm](../../assets/vol4a/fig_07_1_1_ex67_grid.png)

Một hình "Y" là một tập hợp điểm liên thông có ít nhất một điểm trên mỗi cạnh. Giả sử mỗi đỉnh của một lưới tam giác được phủ bằng một quân cờ trắng hoặc một quân cờ đen. Chẳng hạn, $52$ quân cờ đen trong

![Lưới tam giác gồm các quân cờ đen và trắng chứa một hình Y](../../assets/vol4a/fig_07_1_1_ex67_stones.png)

chứa một hình Y (hơi biến dạng một chút); nhưng nếu bất kỳ quân cờ nào trong số chúng bị đổi từ đen sang trắng, thì lại có một hình Y trắng thay thế. Suy nghĩ một lát sẽ thấy rõ ràng về mặt trực giác rằng, trong bất kỳ cách đặt quân nào, các quân cờ đen chứa một hình Y khi và chỉ khi các quân cờ trắng không chứa hình Y nào.

Chúng ta có thể biểu diễn màu của mỗi quân cờ bằng một biến Boole, với $0$ cho màu trắng và $1$ cho màu đen. Đặt $Y(t) = 1$ khi và chỉ khi có một hình Y đen, trong đó $t$ là một lưới tam giác bao gồm tất cả các biến Boole. Hàm $Y$ này hiển nhiên là đơn điệu; và khẳng định trực giác được đưa ra trong đoạn văn trước tương đương với việc nói rằng $Y$ cũng tự đối ngẫu. Mục đích của bài tập này là chứng minh khẳng định đó một cách chặt chẽ, sử dụng đại số trung vị.

Cho $a, b, c \ge 0$, gọi $t_{abc}$ là lưới tam giác con chứa tất cả các điểm có tọa độ $xyz$ thỏa mãn $x \ge a$, $y \ge b$, $z \ge c$. Ví dụ, $t_{001}$ biểu thị tất cả các điểm ngoại trừ những điểm nằm trên cạnh $z$ (hàng dưới cùng). Lưu ý rằng, nếu $a + b + c = n$, $t_{abc}$ là điểm đơn lẻ có tọa độ $abc$; và tổng quát, $t_{abc}$ là một lưới tam giác cấp $n - a - b - c$.

<!-- [Vol. 4A | Book Page 89 | PDF Page 106] -->
<a id="page-89"></a>

- **a)** Chứng minh rằng, nếu $n > 0$, $Y(t) = \langle Y(t_{100}) Y(t_{010}) Y(t_{001})\rangle$.
- **b)** Nếu $n > 0$, gọi $t^*$ là lưới tam giác cấp $n - 1$ được định nghĩa bởi quy tắc

$$t_{xyz}^* = \langle t_{(x+1)yz} t_{x(y+1)z} t_{xy(z+1)}\rangle, \qquad \text{với } x + y + z = n - 1.$$

  Chứng minh rằng $Y(t) = Y(t^*)$. [Nói cách khác, $t^*$ cô đọng mỗi hình tam giác nhỏ các quân cờ bằng cách lấy trung vị màu của chúng. Việc lặp lại quá trình này định nghĩa một *kim tự tháp* các quân cờ, với quân cờ trên đỉnh có màu đen khi và chỉ khi có một hình Y đen ở đáy. Thật thú vị khi áp dụng nguyên lý cô đọng này cho hình Y xoắn ở trên.]

**68.** *[46]* Cấu hình vừa-đủ-tạo-hình-Y được hiển thị trong bài tập trước có 52 quân cờ đen. Số lượng quân cờ đen lớn nhất có thể trong một cấu hình như vậy là bao nhiêu? (Tức là, có thể có bao nhiêu biến trong một prime implicant của hàm $Y(t)$?)

▶ **69.** *[M26]* (C. Schensted.) Bài tập 67 biểu diễn hàm $Y$ theo các trung vị. Ngược lại, cho $f(x_1, \dots, x_n)$ là một hàm Boole đơn điệu tự đối ngẫu bất kỳ với $m + 1$ prime implicant $p_0$, $p_1$, $\dots$, $p_m$. Chứng minh rằng $f(x_1, \dots, x_n) = Y(T)$, trong đó $T$ là một lưới tam giác bất kỳ cấp $m - 1$ mà trong đó $T_{abc}$ là một biến chung của $p_a$ và $p_{a+b+1}$, với $a + b + c = m - 1$. Chẳng hạn, khi $f(w, x, y, z) = \langle xwywz\rangle$ chúng ta có $m = 3$ và

$$f(w, x, y, z) = (w \land x) \lor (w \land y) \lor (w \land z) \lor (x \land y \land z) = Y\left(\begin{smallmatrix} w \\ w\ w \\ x\ y\ z \end{smallmatrix}\right).$$

▶ **70.** *[M20]* (A. Meyerowitz, 1989.) Cho một hàm Boole đơn điệu tự đối ngẫu bất kỳ $f(x) = f(x_1, \dots, x_n)$, chọn một prime implicant bất kỳ $x_{j_1} \land \dots \land x_{j_s}$ và đặt

$$g(x) = \bigl(f(x) \land [x \ne t]\bigr) \lor [x = \bar{t}],$$

trong đó $t = t_1 \dots t_n$ là vectơ bit có các số $1$ tại các vị trí $\{j_1, \dots, j_s\}$. Chứng minh rằng $g(x)$ cũng đơn điệu và tự đối ngẫu. (Lưu ý rằng $g(x)$ bằng với $f(x)$ ngoại trừ tại hai điểm $t$ và $\bar{t}$.)

▶ **71.** *[M21]* Cho các tiên đề (50), (51), và (52) của một đại số trung vị, hãy chứng minh rằng luật phân phối dài (54) là một hệ quả của luật ngắn hơn (53).

**72.** *[M22]* Suy ra (58), (59), và (60) từ các luật trung vị (50)–(53).

**73.** *[M32]* (S. P. Avann.) Cho một đại số trung vị $M$, có các khoảng được định nghĩa bởi (57) và đồ thị trung vị tương ứng được định nghĩa bởi (61), gọi $d(u, v)$ là khoảng cách từ $u$ đến $v$. Đồng thời cho '$[uxv]$' đại diện cho phát biểu "$x$ nằm trên một đường đi ngắn nhất từ $u$ đến $v$".
- **a)** Chứng minh rằng $[uxv]$ đúng khi và chỉ khi $d(u, v) = d(u, x) + d(x, v)$.
- **b)** Giả sử $x \in [u \mathinner{\ldotp\ldotp} v]$ và $u \in [x \mathinner{\ldotp\ldotp} y]$, trong đó $x \ne u$ và $y \text{ --- } v$ là một cạnh của đồ thị. Chứng minh rằng $x \text{ --- } u$ cũng là một cạnh.
- **c)** Nếu $x \in [u \mathinner{\ldotp\ldotp} v]$, hãy chứng minh $[uxv]$, bằng quy nạp theo $d(u, v)$.
- **d)** Ngược lại, chứng minh rằng $[uxv]$ kéo theo $x \in [u \mathinner{\ldotp\ldotp} v]$.

**74.** *[M21]* Trong một đại số trung vị, hãy chứng minh rằng $w = \langle xyz\rangle$ bất cứ khi nào chúng ta có $w \in [x \mathinner{\ldotp\ldotp} y]$, $w \in [x \mathinner{\ldotp\ldotp} z]$, và $w \in [y \mathinner{\ldotp\ldotp} z]$ theo định nghĩa (57).

▶ **75.** *[M36]* (M. Sholander, 1954.) Giả sử $M$ là một tập hợp các điểm với một quan hệ nằm giữa "$x$ nằm giữa $u$ và $v$", được ký hiệu bởi $[uxv]$, thỏa mãn ba tiên đề sau đây:
- **i)** Nếu $[uvu]$ thì $u = v$.
- **ii)** Nếu $[uxv]$ và $[xyu]$ thì $[vyu]$.
- **iii)** Cho $x$, $y$, và $z$, có đúng một điểm $w = \langle xyz\rangle$ thỏa mãn $[xwy]$, $[xwz]$, và $[ywz]$.

Mục tiêu của bài tập này là chứng minh rằng $M$ là một đại số trung vị.
- **a)** Chứng minh luật đa số $\langle xxy\rangle = x$, Phương trình (50).

<!-- [Vol. 4A | Book Page 90 | PDF Page 107] -->
<a id="page-90"></a>

- **b)** Chứng minh luật giao hoán $\langle xyz\rangle = \langle xzy\rangle = \dots = \langle zyx\rangle$, Phương trình (51).
- **c)** Chứng minh rằng $[uxv]$ khi và chỉ khi $x = \langle uxv\rangle$.
- **d)** Nếu $[uxy]$ và $[uyv]$, hãy chứng minh rằng $[xyv]$.
- **e)** Nếu $[uxv]$ và $[uyz]$ và $[vyz]$, hãy chứng minh rằng $[xyz]$. *Gợi ý:* Kiến tạo các điểm $w = \langle yuv\rangle$, $p = \langle wux\rangle$, $q = \langle wvx\rangle$, $r = \langle pxz\rangle$, $s = \langle qxz\rangle$, và $t = \langle rsz\rangle$.
- **f)** Cuối cùng, suy ra luật phân phối ngắn, Phương trình (53): $\langle\langle xyz\rangle uv\rangle = \langle x\langle yuv\rangle\langle zuv\rangle\rangle$.

**76.** *[M33]* Suy ra các tiên đề nằm giữa (i), (ii), và (iii) của bài tập 75, bắt đầu từ ba tiên đề trung vị (50), (51), và (52), cho $[uxv]$ là cách viết tắt của "$x = \langle uxv\rangle$". Không sử dụng luật phân phối (53). *Gợi ý:* Xem bài tập 74.

**77.** *[M28]* Cho $G$ là một đồ thị trung vị chứa cạnh $r \text{ --- } s$. Với mỗi cạnh $u \text{ --- } v$, gọi $u$ là một *đỉnh láng giềng sớm* của $v$ khi và chỉ khi $r$ gần với $u$ hơn so với $v$. Phân hoạch các đỉnh thành các phần "trái" và "phải", trong đó các đỉnh trái gần với $r$ hơn so với $s$ và các đỉnh phải gần với $s$ hơn so với $r$. Mỗi đỉnh phải $v$ có một *hạng* (rank), là khoảng cách ngắn nhất từ $v$ tới một đỉnh trái. Tương tự, mỗi đỉnh trái $u$ có hạng $1 - d$, trong đó $d$ là khoảng cách ngắn nhất từ $u$ tới một đỉnh phải. Do đó $u$ có hạng bằng không nếu nó kề với một đỉnh phải, ngược lại hạng của nó là âm. Đỉnh $r$ hiển nhiên có hạng $0$, và $s$ có hạng $1$.
- **a)** Chứng minh rằng mọi đỉnh có hạng $1$ đều kề với đúng một đỉnh có hạng $0$.
- **b)** Chứng minh rằng tập hợp tất cả các đỉnh phải là lồi.
- **c)** Chứng minh rằng tập hợp tất cả các đỉnh có hạng $1$ là lồi.
- **d)** Chứng minh rằng các bước I3–I9 của Chương trình con I đánh dấu đúng tất cả các đỉnh có hạng $1$ và $2$.
- **e)** Chứng minh rằng Thuật toán H là đúng đắn.

▶ **78.** *[M26]* Nếu đỉnh $v$ được kiểm tra $k$ lần ở bước I4 trong quá trình thực thi Thuật toán H, hãy chứng minh rằng đồ thị có ít nhất $2^k$ đỉnh. *Gợi ý:* Có $k$ cách để bắt đầu một đường đi ngắn nhất từ $v$ đến $a$; do đó có ít nhất $k$ số $1$ xuất hiện trong $l(v)$.

▶ **79.** *[M27]* (R. L. Graham.) Một *đồ thị con của một khối siêu lập phương* cảm sinh là một đồ thị có các đỉnh $v$ có thể được gán nhãn bằng các xâu bit $l(v)$ theo cách sao cho $u \text{ --- } v$ khi và chỉ khi $l(u)$ và $l(v)$ khác nhau ở đúng một vị trí bit. (Mỗi nhãn có cùng độ dài.)
- **a)** Một cách để định nghĩa một đồ thị con $n$ đỉnh của một khối siêu lập phương là cho $l(v)$ là biểu diễn nhị phân của $v$, với $0 \le v < n$. Chứng minh rằng đồ thị con này có đúng $f(n) = \sum_{k=0}^{n-1} \nu(k)$ cạnh, trong đó $\nu(k)$ là hàm cộng ngang (tổng các bit).
- **b)** Chứng minh rằng $f(n) \le n \lceil\lg n\rceil / 2$.
- **c)** Chứng minh rằng không có đồ thị con $n$ đỉnh nào của một khối siêu lập phương có nhiều hơn $f(n)$ cạnh.

**80.** *[27]* Một *khối lập phương từng phần* (partial cube) là một đồ thị con "đẳng cự" (isometric) của một khối siêu lập phương, cụ thể là một đồ thị con trong đó các khoảng cách giữa các đỉnh bằng với khoảng cách của chúng trong đồ thị đầy đủ. Các đỉnh của một khối lập phương từng phần do đó có thể được gán nhãn theo cách sao cho khoảng cách từ $u$ đến $v$ là "khoảng cách Hamming" giữa $l(u)$ và $l(v)$, cụ thể là $\nu(l(u) \oplus l(v))$. Thuật toán H chỉ ra rằng mọi đồ thị trung vị đều là một khối lập phương từng phần.
- **a)** Tìm một đồ thị con cảm sinh của khối siêu lập phương 4 chiều mà không phải là một khối lập phương từng phần.
- **b)** Đưa ra một ví dụ về một khối lập phương từng phần mà không phải là một đồ thị trung vị.

**81.** *[16]* Có phải mọi đồ thị trung vị đều là đồ thị hai phía hay không?

**82.** *[25]* (*Những thay đổi tăng dần trong dịch vụ.*) Cho một dãy các đỉnh $(v_0, v_1, \dots, v_t)$ trong một đồ thị $G$, hãy xét bài toán tìm một dãy khác $(u_0, u_1, \dots, u_t)$ sao cho $u_0 = v_0$ và tổng

$$\bigl(d(u_0, u_1) + d(u_1, u_2) + \dots + d(u_{t-1}, u_t)\bigr) + \bigl(d(u_1, v_1) + d(u_2, v_2) + \dots + d(u_t, v_t)\bigr)$$

<!-- [Vol. 4A | Book Page 91 | PDF Page 108] -->
<a id="page-91"></a>

đạt cực tiểu, trong đó $d(u, v)$ biểu thị khoảng cách từ $u$ đến $v$. (Mỗi $v_k$ có thể được xem như một yêu cầu đối với một tài nguyên cần thiết tại đỉnh đó; một máy chủ di chuyển tới $u_k$ khi các yêu cầu đó được xử lý lần lượt.) Chứng minh rằng nếu $G$ là một đồ thị trung vị, chúng ta nhận được một nghiệm tối ưu toàn cục bằng cách chọn $u_k = \langle u_{k-1} v_k v_{k+1}\rangle$ với $0 < k < t$, và $u_t = v_t$.

▶ **83.** *[38]* Tổng quát hóa bài tập 82, hãy tìm một cách hiệu quả để cực tiểu hóa

$$\bigl(d(u_0, u_1) + d(u_1, u_2) + \dots + d(u_{t-1}, u_t)\bigr) + \rho\bigl(d(u_1, v_1) + d(u_2, v_2) + \dots + d(u_t, v_t)\bigr)$$

trong một đồ thị trung vị, với một tỷ số dương $\rho$ bất kỳ cho trước.

**84.** *[30]* Viết một chương trình tìm tất cả các hàm Boole đơn điệu tự đối ngẫu của năm biến. Các cạnh của đồ thị trung vị tương ứng là gì? (Bảng 2 minh họa trường hợp bốn biến.)

▶ **85.** *[M22]* Định lý S cho chúng ta biết rằng mọi công thức ở dạng 2CNF đều tương ứng với một tập trung vị; do đó mọi đồ thị có hướng phản đối xứng như Hình 6 cũng tương ứng với một tập trung vị. Chính xác thì những đồ thị có hướng nào trong số đó tương ứng với các tập trung vị *rút gọn*?

**86.** *[15]* Nếu $v$, $w$, $x$, $y$, và $z$ thuộc về một tập trung vị $X$, thì trung vị năm phần tử của chúng $\langle vwxyz\rangle$, được tính theo từng thành phần, có luôn thuộc về $X$ hay không?

**87.** *[24]* Phép chứng minh của Định lý F kiến tạo mạng CI-net nào cho cây tự do (63)?

**88.** *[M21]* Chúng ta có thể sử dụng tính toán song song để cô đọng mạng (74) thành

![Bài tập 88 mạng CI-net đã cô đọng](../../assets/vol4a/fig_07_1_1_ex88_ci_condensed.png)

bằng cách cho mỗi mô-đun hoạt động tại thời điểm sớm nhất có thể. Chứng minh rằng, mặc dù mạng được kiến tạo trong chứng minh của Định lý F có thể chứa $\Omega(t^2)$ mô-đun, nó luôn đòi hỏi tối đa $O(t \log t)$ mức trễ (levels of delay).

**89.** *[24]* Khi phép kiến tạo (73) nối thêm một cụm mô-đun mới để áp đặt điều kiện $u \to v$, với các chữ $u$ và $v$ nào đó, hãy chứng minh rằng nó bảo toàn tất cả các điều kiện $u' \to v'$ đã được áp đặt trước đó.

▶ **90.** *[21]* Kiến tạo một mạng CI-net với các bit đầu vào $x_1 \dots x_t$ và các bit đầu ra $y_1 \dots y_t$, trong đó $y_1 = \dots = y_{t-1} = 0$ và $y_t = x_1 \oplus \dots \oplus x_t$. Hãy cố gắng chỉ dùng $O(\log t)$ mức trễ.

**91.** *[46]* Liệu một ánh xạ co rút cho các nhãn của mọi đồ thị trung vị có số chiều $t$ có thể được tính bởi một mạng CI-net chỉ có $O(\log t)$ mức trễ hay không? [Câu hỏi này được thúc đẩy bởi sự tồn tại của các mạng tối ưu tiệm cận cho bài toán tương tự là bài toán sắp xếp; xem M. Ajtai, J. Komlós, và E. Szemerédi, *Combinatorica* **3** (1983), 1–19.]

**92.** *[46]* Liệu một mạng CI-net có thể sắp xếp $n$ đầu vào Boole với ít mô-đun hơn một mạng sắp xếp "thuần túy" không có các bộ đảo hay không?

**93.** *[M20]* Chứng minh rằng mọi ảnh co rút $X$ của một đồ thị $G$ đều là một đồ thị con đẳng cự của $G$. (Nói cách khác, các khoảng cách trong $X$ cũng giống như trong $G$; xem bài tập 80.)

**94.** *[M21]* Chứng minh rằng mọi ảnh co rút $X$ của một khối siêu lập phương đều là một tập hợp các nhãn trung vị, nếu chúng ta loại bỏ các tọa độ mang giá trị hằng đối với mọi $x \in X$.

**95.** *[M25]* Đúng hay sai: Tập hợp tất cả các đầu ra được tạo bởi một mạng bộ so sánh-bộ đảo, khi các đầu vào biến thiên trên tất cả các xâu bit khả dĩ, luôn là một tập trung vị.

**96.** *[HM25]* Thay vì khăng khăng rằng các hằng số $w_1$, $w_2$, $\dots$, $w_n$, và $t$ trong (75) phải là các số nguyên, chúng ta có thể cho phép chúng là các số thực tùy ý. Điều đó có làm tăng số lượng các hàm ngưỡng hay không?

<!-- [Vol. 4A | Book Page 92 | PDF Page 109] -->
<a id="page-92"></a>

**97.** *[10]* Những hàm trung vị/đa số nào nảy sinh trong (81) khi $n = 2$, $w_1 = w_2 = 1$, và $t = -1$, $0$, $1$, $2$, $3$, hoặc $4$?

**98.** *[M23]* Chứng minh rằng bất kỳ hàm ngưỡng tự đối ngẫu nào cũng có thể được biểu diễn dưới dạng

$$f(x_1, x_2, \dots, x_n) = [v_1 y_1 + \dots + v_n y_n > 0],$$

trong đó mỗi $y_j$ là hoặc $x_j$ hoặc $\bar{x}_j$. Ví dụ, $2x_1 + 3x_2 + 5x_3 + 7x_4 + 11x_5 + 13x_6 \ge 21$ khi và chỉ khi $2x_1 + 3x_2 + 5x_3 - 7\bar{x}_4 + 11x_5 - 13\bar{x}_6 > 0$.

▶ **99.** *[20]* (J. E. Mezei, 1961.) Chứng minh rằng

$$\bigl\langle\langle x_1 \dots x_{2s-1}\rangle y_1 \dots y_{2t-2}\bigr\rangle = \langle x_1 \dots x_{2s-1} y_1^s \dots y_{2t-2}^s\rangle.$$

**100.** *[20]* Đúng hay sai: Nếu $f(x_1, \dots, x_n)$ là một hàm ngưỡng, thì các hàm $f(x_1, \dots, x_n) \land x_{n+1}$ và $f(x_1, \dots, x_n) \lor x_{n+1}$ cũng vậy.

**101.** *[M23]* *Hàm ngưỡng Fibonacci* $F_n(x_1, \dots, x_n)$ được định nghĩa bởi công thức $\langle x_1^{F_1} x_2^{F_2} \dots x_{n-1}^{F_{n-1}} x_n^{F_{n-2}}\rangle$ khi $n \ge 3$; chẳng hạn, $F_7(x_1, \dots, x_7) = \langle x_1 x_2 x_3^2 x_4^3 x_5^5 x_6^8 x_7^5\rangle$.
- **a)** Các prime implicant của $F_n(x_1, \dots, x_n)$ là gì?
- **b)** Tìm một DNF trực giao cho $F_n(x_1, \dots, x_n)$ (xem bài tập 35).
- **c)** Biểu diễn $F_n(x_1, \dots, x_n)$ theo hàm $Y$ (xem các bài tập 67 và 69).

**102.** *[M21]* *Sự tự đối ngẫu hóa* (self-dualization) của một hàm Boole được định nghĩa bởi các công thức

$$\begin{aligned}
\hat{f}(x_0, x_1, \dots, x_n) &= \bigl(x_0 \land f(x_1, \dots, x_n)\bigr) \lor \bigl(\bar{x}_0 \land \overline{f(\bar{x}_1, \dots, \bar{x}_n)}\bigr) \\
&= \bigl(\bar{x}_0 \lor f(x_1, \dots, x_n)\bigr) \land \bigl(x_0 \lor \overline{f(\bar{x}_1, \dots, \bar{x}_n)}\bigr).
\end{aligned}$$

- **a)** Nếu $f(x_1, \dots, x_n)$ là một hàm Boole bất kỳ, hãy chứng minh rằng $\hat{f}$ là tự đối ngẫu.
- **b)** Chứng minh rằng $\hat{f}$ là một hàm ngưỡng khi và chỉ khi $f$ là một hàm ngưỡng.

**103.** *[HM25]* Giải thích cách sử dụng quy hoạch tuyến tính để kiểm tra xem một hàm Boole đơn điệu, tự đối ngẫu có phải là một hàm ngưỡng hay không, khi cho trước một danh sách các prime implicant của nó. Đồng thời, nếu nó là một hàm ngưỡng, hãy giải thích cách cực tiểu hóa kích thước biểu diễn của nó dưới dạng một hàm đa số $\langle x_1^{w_1} \dots x_n^{w_n}\rangle$.

**104.** *[25]* Áp dụng phương pháp của bài tập 103 để tìm các biểu diễn ngắn nhất của các hàm ngưỡng sau đây dưới dạng các hàm đa số: (a) $\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} x_7^{17} x_8^{19}\rangle$; (b) $[(x_1 x_2 x_3 x_4)_2 \ge t]$, với $0 \le t \le 16$ (17 trường hợp); (c) $\langle x_1^{29} x_2^{25} x_3^{19} x_4^{15} x_5^{12} x_6^8 x_7^8 x_8^3 x_9^3 x_{10}\rangle$.

**105.** *[M25]* Chứng minh rằng hàm ngưỡng Fibonacci trong bài tập 101 không có biểu diễn nào ngắn hơn dưới dạng một hàm đa số so với biểu diễn được dùng để định nghĩa nó.

▶ **106.** *[M25]* Phép toán trung vị-của-ba $\langle x\bar{y}\bar{z}\rangle$ nhận giá trị đúng khi và chỉ khi $x \ge y + z$.
- **a)** Tổng quát hóa, hãy chỉ ra rằng chúng ta có thể kiểm tra điều kiện $(x_1 x_2 \dots x_n)_2 \ge (y_1 y_2 \dots y_n)_2 + z$ bằng cách thực hiện một trung vị của $2^{n+1} - 1$ biến Boole.
- **b)** Chứng minh rằng không có trung vị nào của ít hơn $2^{n+1} - 1$ biến là đủ cho bài toán này.

**107.** *[17]* Tính $N(f)$ và $\Sigma(f)$ cho 16 hàm trong Bảng 1. (Xem Định lý T.)

**108.** *[M21]* Cho $g(x_0, x_1, \dots, x_n)$ là một hàm tự đối ngẫu; do đó $N(g) = 2^n$ theo ký hiệu của Định lý T. Hãy biểu diễn $N(f)$ và $\Sigma(f)$ theo $\Sigma(g)$, khi $f(x_1, \dots, x_n)$ là (a) $g(0, x_1, \dots, x_n)$; (b) $g(1, x_1, \dots, x_n)$.

**109.** *[M25]* Xâu nhị phân $\alpha = a_1 \dots a_n$ được gọi là *trội hơn* (majorizes) xâu nhị phân $\beta = b_1 \dots b_n$, viết là $\alpha \succeq \beta$ hoặc $\beta \preceq \alpha$, nếu $a_1 + \dots + a_k \ge b_1 + \dots + b_k$ với $0 \le k \le n$.
- **a)** Đặt $\bar{\alpha} = \bar{a}_1 \dots \bar{a}_n$. Chứng minh rằng $\alpha \succeq \beta$ khi và chỉ khi $\bar{\beta} \succeq \bar{\alpha}$.

<!-- [Vol. 4A | Book Page 93 | PDF Page 110] -->
<a id="page-93"></a>

![Hình 8. Dàn trội hóa nhị phân cho các xâu có độ dài 5. (Xem bài tập 109.)](../../assets/vol4a/fig_07_08_majorization_lattice.png)

**Hình 8.** Dàn trội hóa nhị phân (binary majorization lattice) cho các xâu có độ dài 5. (Xem bài tập 109.)

- **b)** Chứng minh rằng hai xâu nhị phân bất kỳ có độ dài $n$ đều có một cận dưới lớn nhất $\alpha \land \beta$, có tính chất là $\alpha \succeq \gamma$ và $\beta \succeq \gamma$ khi và chỉ khi $\alpha \land \beta \succeq \gamma$. Giải thích cách tính $\alpha \land \beta$, khi cho trước $\alpha$ và $\beta$.
- **c)** Tương tự, hãy giải thích cách tính một cận trên nhỏ nhất $\alpha \lor \beta$, có tính chất là $\gamma \succeq \alpha$ và $\gamma \succeq \beta$ khi và chỉ khi $\gamma \succeq \alpha \lor \beta$.
- **d)** Đúng hay sai: $\alpha \land (\beta \lor \gamma) = (\alpha \land \beta) \lor (\alpha \land \gamma)$; $\alpha \lor (\beta \land \gamma) = (\alpha \lor \beta) \land (\alpha \lor \gamma)$.
- **e)** Nói rằng $\alpha$ *phủ trực tiếp* (covers) $\beta$ nếu $\alpha \succeq \beta$ và $\alpha \ne \beta$, và nếu $\alpha \succeq \gamma \succeq \beta$ kéo theo rằng chúng ta có hoặc $\gamma = \alpha$ hoặc $\gamma = \beta$. Ví dụ, Hình 8 minh họa các quan hệ phủ trực tiếp giữa các xâu nhị phân có độ dài 5. Hãy tìm một cách đơn giản để mô tả các xâu bị phủ trực tiếp bởi một xâu nhị phân cho trước.
- **f)** Chứng minh rằng mọi đường đi $\alpha = \alpha_0, \alpha_1, \dots, \alpha_r = 0 \dots 0$ từ một xâu cho trước $\alpha$ tới $0 \dots 0$, trong đó $\alpha_{j-1}$ phủ trực tiếp $\alpha_j$ với $1 \le j \le r$, đều có cùng độ dài $r = r(\alpha)$.
- **g)** Gọi $m(\alpha)$ là số lượng xâu nhị phân $\beta$ có $\beta \succeq \alpha$. Chứng minh rằng $m(1\alpha) = m(\alpha)$ và $m(0\alpha) = m(\alpha) + m(\alpha')$, trong đó $\alpha'$ là $\alpha$ với số $1$ ngoài cùng bên trái của nó (nếu có) được đổi thành $0$.
- **h)** Có bao nhiêu xâu $\alpha$ độ dài $n$ thỏa mãn $\bar{\alpha} \succeq \alpha$?

**110.** *[M23]* Một hàm Boole được gọi là *chính quy* (regular) nếu $x \preceq y$ kéo theo $f(x) \le f(y)$ với mọi vectơ $x$ và $y$, trong đó $\preceq$ là quan hệ trội hóa trong bài tập 109. Hãy chứng minh hoặc bác bỏ các phát biểu sau đây:
- **a)** Mọi hàm chính quy đều đơn điệu.
- **b)** Nếu $f$ là một hàm ngưỡng (75) mà đối với nó $w_1 \ge w_2 \ge \dots \ge w_n$, thì $f$ là chính quy.
- **c)** Nếu $f$ như trong (b) và $\Sigma(f) = (s_1, \dots, s_n)$, thì $s_1 \ge s_2 \ge \dots \ge s_n$.
- **d)** Nếu $f$ là một hàm ngưỡng (75) với $s_1 \ge s_2 \ge \dots \ge s_n$, thì $w_1 \ge w_2 \ge \dots \ge w_n$.

**111.** *[M36]* Một *coterie tối ưu toàn cục* (optimum coterie) cho một hệ thống với các xác suất hoạt động $(p_1, \dots, p_n)$ là một coterie tương ứng với một hàm đơn điệu tự đối ngẫu có độ sẵn sàng cực đại, trong số tất cả các hàm đơn điệu tự đối ngẫu có $n$ biến. (Xem các bài tập 14 và 66.)
- **a)** Chứng minh rằng nếu $1 \ge p_1 \ge \dots \ge p_n \ge \frac{1}{2}$, ít nhất một hàm tự đối ngẫu có độ sẵn sàng cực đại là một hàm chính quy. Hãy mô tả một hàm như vậy.
- **b)** Hơn nữa, chỉ cần kiểm tra tính tối ưu của một hàm tự đối ngẫu chính quy $f$ tại các điểm $y$ của dàn trội hóa nhị phân mà tại đó $f(y) = 1$ nhưng $f(x) = 0$ với mọi $x$ bị phủ trực tiếp bởi $y$.
- **c)** Coterie nào là tối ưu toàn cục khi một số xác suất $< \frac{1}{2}$?

<!-- [Vol. 4A | Book Page 94 | PDF Page 111] -->
<a id="page-94"></a>

▶ **112.** *[M37]* (J. Håstad.) Nếu $f(x_1, x_2, \dots, x_m)$ là một hàm Boole, gọi $M(f)$ là biểu diễn của nó dưới dạng một đa thức đa tuyến tính với các hệ số nguyên (xem bài tập 12). Sắp xếp các hạng tử trong đa thức này bằng cách sử dụng dãy Chase $\alpha_0 = 00\dots 0$, $\alpha_1 = 10\dots 0$, $\dots$, $\alpha_{2^m-1} = 11\dots 1$ để xếp thứ tự các số mũ; dãy Chase, thu được bằng cách ghép nối các dãy $A_{n0}$, $A_{(n-1)1}$, $\dots$, $A_{0n}$ của 7.2.1.3–(35), có tính chất đẹp là $\alpha_j$ giống hệt với $\alpha_{j+1}$ ngoại trừ một thay đổi nhỏ, hoặc $0 \to 1$ hoặc $01 \to 10$ hoặc $001 \to 100$ hoặc $10 \to 01$ hoặc $100 \to 001$. Ví dụ, dãy Chase là

$$0000, 1000, 0010, 0001, 0100, 1100, 1010, 1001, 0011, 0101, 0110, 1110, 1101, 1011, 0111, 1111$$

khi $m = 4$, tương ứng với các hạng tử lần lượt là $1$, $x_1$, $x_3$, $x_4$, $x_2$, $x_1x_2$, $\dots$, $x_2x_3x_4$, $x_1x_2x_3x_4$; vì vậy biểu diễn liên quan của, chẳng hạn, $((x_1 \oplus \bar{x}_2) \land x_3) \lor (x_1 \land \bar{x}_3 \land x_4)$ là

$$x_3 - x_1x_3 + x_1x_4 - x_2x_3 + 2x_1x_2x_3 - x_1x_3x_4$$

khi các hạng tử đã được sắp xếp theo thứ tự này. Bây giờ đặt

$$F(f) = [\text{hệ số có trọng số lớn nhất của } M(f) \text{ là dương}].$$

Chẳng hạn, hạng tử khác không có trọng số lớn nhất (cuối cùng) của $((x_1 \oplus \bar{x}_2) \land x_3) \lor (x_1 \land \bar{x}_3 \land x_4)$ là $-x_1x_3x_4$ trong thứ tự của Chase, vì vậy $F(f) = 0$ trong trường hợp này.
- **a)** Xác định $F(f)$ cho mỗi hàm trong số 16 hàm ở Bảng 1.
- **b)** Chứng minh rằng $F(f)$ là một hàm ngưỡng của $n = 2^m$ phần tử $\{f_{0\dots 00}, f_{0\dots 01}, \dots, f_{1\dots 11}\}$ thuộc bảng chân trị của $f$. Viết tường minh hàm này khi $m = 2$.
- **c)** Chứng minh rằng, khi $m$ lớn, tất cả các trọng số trong bất kỳ biểu diễn ngưỡng nào của $F$ đều phải khổng lồ: Giá trị tuyệt đối của chúng đều phải vượt quá

$$\frac{3^{\binom{m}{3}} 7^{\binom{m}{4}} 15^{\binom{m}{5}} \dots (2^{m-1} - 1)^{\binom{m}{m}}}{n}\bigl(1 - O(n^{-1})\bigr) = 2^{mn/2 - n - 2(3/2)^m/\ln 2 + O((5/4)^m)}.$$

  *Gợi ý:* Xét các biến đổi Fourier rời rạc của các phần tử bảng chân trị.

**113.** *[24]* Chứng minh rằng ba phép toán ngưỡng sau đây là đủ để tính giá trị hàm $S_{2,3,6,8,9}(x_1, \dots, x_{12})$ trong (91):

$$\begin{aligned}
g_1(x_1, \dots, x_{12}) &= [\nu x \ge 6] = \langle 1 x_1 \dots x_{12}\rangle; \\
g_2(x_1, \dots, x_{12}) &= [\nu x - 6g_1 \ge 2] = \langle 1^3 x_1 \dots x_{12} \bar{g}_1^6\rangle; \\
g_3(x_1, \dots, x_{12}) &= [-2\nu x + 13g_1 + 7g_2 \ge 1] = \langle 0^5 \bar{x}_1^2 \dots \bar{x}_{12}^2 g_1^{13} g_2^7\rangle.
\end{aligned}$$

Đồng thời tìm một lược đồ bốn ngưỡng để tính giá trị $S_{1,3,5,8}(x_1, \dots, x_{12})$.

**114.** *[20]* (D. A. Huffman.) Hàm $S_{3,6}(x, x, x, x, y, y, z)$ là hàm gì?

**115.** *[M22]* Giải thích tại sao (92) tính đúng hàm chẵn lẻ $x_0 \oplus x_1 \oplus \dots \oplus x_{2m}$.

▶ **116.** *[HM28]* (B. Dunham và R. Fridshal, 1957.) Bằng cách xét các hàm đối xứng, người ta có thể chứng minh rằng các hàm Boole của $n$ biến có thể có rất nhiều prime implicant.
- **a)** Giả sử $0 \le j \le k \le n$. Đối với những hàm đối xứng $f(x_1, \dots, x_n)$ nào thì hạng tử $x_1 \land \dots \land x_j \land \bar{x}_{j+1} \land \dots \land \bar{x}_k$ là một prime implicant?
- **b)** Hàm $S_{3,4,5,6}(x_1, \dots, x_9)$ có bao nhiêu prime implicant?
- **c)** Gọi $\hat{b}(n)$ là số lượng prime implicant lớn nhất, lấy trên tất cả các hàm Boole đối xứng của $n$ biến. Tìm một công thức truy hồi cho $\hat{b}(n)$, và tính $\hat{b}(9)$.
- **d)** Chứng minh rằng $\hat{b}(n) = \Theta(3^n/n)$.
- **e)** Chứng minh rằng, hơn thế nữa, có những hàm đối xứng $f(x_1, \dots, x_n)$ mà cả $f$ lẫn $\bar{f}$ đều có $\Theta(2^{3n/2}/n)$ prime implicant.

<!-- [Vol. 4A | Book Page 95 | PDF Page 112] -->
<a id="page-95"></a>

**117.** *[M26]* Một dạng chuẩn tắc tuyển được gọi là *không dư thừa* (irredundant) nếu không có implicant nào của nó kéo theo một implicant khác. Gọi $b^*(n)$ là số lượng implicant lớn nhất trong một DNF không dư thừa, lấy trên tất cả các hàm Boole của $n$ biến. Tìm một công thức đơn giản cho $b^*(n)$, và xác định giá trị tiệm cận của nó.

**118.** *[29]* Có bao nhiêu hàm Boole $f(x_1, x_2, x_3, x_4)$ có đúng $m$ prime implicant, với $m = 0$, $1$, $\dots$?

**119.** *[M48]* Tiếp tục các bài tập trước, gọi $b(n)$ là số lượng prime implicant lớn nhất trong một hàm Boole của $n$ biến. Rõ ràng $\hat{b}(n) \le b(n) < b^*(n)$; giá trị tiệm cận của $b(n)$ là gì?

**120.** *[23]* DNF ngắn nhất cho các hàm đối xứng (a) $x_1 \oplus x_2 \oplus \dots \oplus x_n$? (b) $S_{0,1,3,4,6,7}(x_1, \dots, x_7)$ là gì? (c) Chứng minh rằng mọi hàm Boole của $n$ biến đều có thể được biểu diễn dưới dạng một DNF với tối đa $2^{n-1}$ prime implicant.

▶ **121.** *[M23]* Hàm $\langle 1(x_1 \oplus x_2) y_1 y_2 y_3\rangle$ là đối xứng từng phần, vì nó đối xứng theo $\{x_1, x_2\}$ và theo $\{y_1, y_2, y_3\}$, nhưng không đối xứng theo cả năm biến $\{x_1, x_2, y_1, y_2, y_3\}$.
- **a)** Có chính xác bao nhiêu hàm Boole $f(x_1, \dots, x_m, y_1, \dots, y_n)$ là đối xứng theo $\{x_1, \dots, x_m\}$ và $\{y_1, \dots, y_n\}$?
- **b)** Có bao nhiêu hàm trong số đó là đơn điệu?
- **c)** Có bao nhiêu hàm trong số đó là tự đối ngẫu?
- **d)** Có bao nhiêu hàm trong số đó vừa đơn điệu vừa tự đối ngẫu?

**122.** *[M25]* Tiếp tục các bài tập 110 và 121, hãy tìm tất cả các hàm Boole $f(x_1, x_2, x_3, y_1, y_2, y_3, y_4, y_5, y_6)$ đồng thời đối xứng theo $\{x_1, x_2, x_3\}$, đối xứng theo $\{y_1, y_2, \dots, y_6\}$, tự đối ngẫu, và chính quy. Những hàm nào trong số chúng là các hàm ngưỡng?

**123.** *[46]* Xác định số lượng chính xác các hàm Boole tự đối ngẫu của mười biến mà là các hàm ngưỡng.

**124.** *[20]* Tìm một hàm Boole của bốn biến tương đương với 767 hàm khác, theo các quy tắc nền tảng của Bảng 5.

**125.** *[18]* Những lớp hàm nào trong (95) là dẫn kênh (canalizing)?

**126.** *[23]* (a) Chứng minh rằng một hàm Boole là dẫn kênh khi và chỉ khi các tập hợp gồm các prime implicant và các mệnh đề nguyên tố của nó có một tính chất đơn giản nhất định. (b) Chứng minh rằng một hàm Boole là dẫn kênh khi và chỉ khi các tham số Chow $N(f)$ và $\Sigma(f)$ của nó có một tính chất đơn giản nhất định (xem Định lý T). (c) Định nghĩa các vectơ Boole

$$\lor(f) = \bigvee \{x \mid f(x) = 1\} \qquad \text{và} \qquad \land(f) = \bigwedge \{x \mid f(x) = 1\};$$

tương tự như vectơ nguyên $\Sigma(f)$. Chứng minh rằng có thể quyết định xem $f$ có dẫn kênh hay không, khi chỉ biết bốn vectơ $\lor(f)$, $\lor(\bar{f})$, $\land(f)$, và $\land(\bar{f})$.

**127.** *[M25]* Những hàm dẫn kênh nào là (a) tự đối ngẫu? (b) các hàm Horn xác định?

▶ **128.** *[20]* Tìm một hàm không dẫn kênh $f(x_1, \dots, x_n)$ nhận giá trị đúng tại đúng hai điểm.

**129.** *[M25]* Có bao nhiêu hàm dẫn kênh khác nhau của $n$ biến tồn tại?

**130.** *[M21]* Theo Bảng 3, có 168 hàm Boole đơn điệu của bốn biến. Nhưng một số trong chúng, như $x \land y$, chỉ phụ thuộc vào ba biến hoặc ít hơn.
- **a)** Có bao nhiêu hàm Boole đơn điệu 4 biến thực sự phụ thuộc vào từng biến?
- **b)** Có bao nhiêu hàm trong số đó là phân biệt dưới phép hoán vị, như trong Bảng 4?

**131.** *[HM42]* Bảng 3 cho thấy rõ rằng có nhiều hàm Horn hơn hẳn các hàm Krom. Số lượng tiệm cận là bao nhiêu, khi $n \to \infty$?

<!-- [Vol. 4A | Book Page 96 | PDF Page 113] -->
<a id="page-96"></a>

▶ **132.** *[HM30]* Hàm Boole $g(x) = g(x_1, \dots, x_n)$ được gọi là *afin* (affine) nếu nó có thể được viết dưới dạng $y_0 \oplus (x_1 \land y_1) \oplus \dots \oplus (x_n \land y_n) = (y_0 + x \cdot y) \bmod 2$ với các hằng số Boole $y_0$, $y_1$, $\dots$, $y_n$ nào đó.
- **a)** Cho một hàm Boole bất kỳ $f(x)$, hãy chứng minh rằng có một hàm afin nào đó trùng với $f(x)$ tại $2^{n-1} + 2^{n/2-1}$ điểm $x$ trở lên. *Gợi ý:* Đặt $s(y) = \sum_x (-1)^{f(x) + x \cdot y}$, và chứng minh rằng $\sum_y s(y)s(y \oplus z) = 2^{2n}[z = 0\dots 0]$ với mọi vectơ $z$.
- **b)** Hàm Boole $f(x)$ được gọi là *hàm uốn* (bent function) nếu không có hàm afin nào trùng với nó tại nhiều hơn $2^{n-1} + 2^{n/2-1}$ điểm. Chứng minh rằng

$$(x_1 \land x_2) \oplus (x_3 \land x_4) \oplus \dots \oplus (x_{n-1} \land x_n) \oplus h(x_2, x_4, \dots, x_n)$$

  là một hàm uốn, khi $n$ chẵn và $h(y_1, y_2, \dots, y_{n/2})$ là tùy ý.
- **c)** Chứng minh rằng $f(x)$ là một hàm uốn khi và chỉ khi

$$\sum_x \bigl(f(x) \oplus f(x \oplus y)\bigr) = 2^{n-1} \qquad \text{với mọi } y \ne 0\dots 0.$$

- **d)** Nếu một hàm uốn $f(x_1, \dots, x_n)$ được biểu diễn bởi một đa thức đa tuyến tính mod $2$ như trong (19), hãy chứng minh rằng nó không bao giờ chứa hạng tử $x_1 \dots x_r$ khi $r > n/2 > 1$.

▶ **133.** *[20]* (Mark A. Smith, 1990.) Giả sử chúng ta tung $n$ đồng xu độc lập để nhận được $n$ bit ngẫu nhiên, trong đó đồng xu thứ $k$ tạo ra bit $1$ với xác suất $p_k$. Hãy tìm một cách chọn $(p_1, \dots, p_n)$ sao cho $f(x_1, \dots, x_n) = 1$ với xác suất $(t_0 t_1 \dots t_{2^n-1})_2 / (2^{2^n} - 1)$, trong đó $t_0 t_1 \dots t_{2^n-1}$ là bảng chân trị của hàm Boole $f$. (Như vậy, $n$ đồng xu ngẫu nhiên thích hợp có thể sinh ra một xác suất với độ chính xác $2^n$ bit.)

> *Nhìn chung, việc cực tiểu hóa các linh kiện chuyển mạch*  
> *nặng ký hơn tất cả các cân nhắc kỹ thuật khác*  
> *trong việc thiết kế các mạch logic kinh tế.*  
> — H. A. CURTIS, *A New Approach to the Design of Switching Circuits* (1962)

> *Quả thực phải là một nhà tính toán vĩ đại mới có thể thành công.*  
> *Hãy đơn giản hóa, đơn giản hóa.*  
> — HENRY D. THOREAU, *Walden; or, Life in the Woods* (1854)
