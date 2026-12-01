<!-- [Vol. 4A | Book Page 133 | PDF Page 150] -->
<a id="page-133"></a>

> Phu nhân Caroline $\qquad\qquad\qquad\qquad\qquad\qquad$ *Xì! Đó chỉ là một mẹo vặt thôi mà!*
> Ngài Simon $\qquad\qquad\qquad\qquad\qquad$ *Một mẹo vặt, thưa Phu nhân Caroline, mà*
> $\qquad\qquad\qquad\qquad\qquad$ *những người am hiểu đã bảo chứng là vững chắc.*
> — GEORGE COLMAN, *John Bull*, Hồi 3, Cảnh 1 (1803)

## 7.1.3. Các mẹo và kỹ thuật thao tác bit

Bây giờ đến phần thú vị: Chúng ta sẽ sử dụng các phép toán Boole trong các chương trình của mình.

Mọi người quen thuộc với các phép toán số học như cộng, trừ và nhân hơn là với các phép toán thao tác trên từng bit (bitwise) như "và" (and), "hoặc loại trừ" (exclusive-or), v.v., bởi vì số học có một lịch sử rất lâu đời. Nhưng chúng ta sẽ thấy rằng các phép toán Boole trên các số nhị phân xứng đáng được biết đến rộng rãi hơn nhiều. Thật vậy, chúng là một thành phần quan trọng trong bộ công cụ của mọi lập trình viên giỏi.

Các nhà thiết kế máy tính thời kỳ đầu đã cung cấp các phép toán thao tác bit trên toàn từ máy (fullword) trong máy tính của họ trước hết là vì các lệnh như vậy có thể được đưa vào tập lệnh của máy gần như miễn phí. Logic nhị phân dường như có tiềm năng hữu ích, mặc dù

<!-- [Vol. 4A | Book Page 134 | PDF Page 151] -->
<a id="page-134"></a>

ban đầu người ta chỉ lường trước được một vài ứng dụng. Ví dụ, máy tính EDSAC, hoàn thành năm 1949, bao gồm một lệnh "đối chiếu" (collate) về cơ bản thực hiện phép toán $z \leftarrow z + (x \mathbin{\&} y)$, trong đó $z$ là thanh ghi tích lũy, $x$ là thanh ghi số nhân, và $y$ là một từ được chỉ định trong bộ nhớ; nó được dùng để giải nén dữ liệu. Máy tính Manchester Mark I, được chế tạo vào khoảng cùng thời gian đó, bao gồm không chỉ phép AND thao tác bit, mà cả OR và XOR. Khi Alan Turing viết cuốn cẩm nang lập trình đầu tiên cho máy Mark I vào năm 1950, ông nhận xét rằng phép NOT thao tác bit có thể thu được bằng cách sử dụng XOR (ký hiệu là '$\not\equiv$') kết hợp với một dãy các bit 1. R. A. Brooker, người mở rộng cẩm nang của Turing vào năm 1952 khi máy tính Mark II đang được thiết kế, đã nhận xét thêm rằng phép OR có thể được dùng "để làm tròn một số bằng cách ép bit 1 vào vị trí chữ số có trọng số nhỏ nhất của nó." Vào thời điểm này, máy Mark II, vốn sẽ trở thành nguyên mẫu của máy Ferranti Mercury, cũng đã có thêm các lệnh mới cho phép cộng ngang (sideways addition) và tìm vị trí của bit 1 có trọng số lớn nhất.

Keith Tocher đã công bố một ứng dụng khác thường của AND và OR vào năm 1954, mà sau đó đã được tái khám phá nhiều lần (xem bài tập 85). Và trong suốt những thập kỷ tiếp theo, các lập trình viên đã dần dần khám phá ra rằng các phép toán thao tác bit có thể hữu ích đến kinh ngạc. Nhiều mẹo trong số này vẫn chỉ được truyền miệng trong dân gian; giờ đây thời điểm đã chín muồi để tận dụng những gì đã học được.

Một *mẹo* (trick) là một ý tưởng thông minh có thể dùng một lần, trong khi một *kỹ thuật* (technique) là một mẹo có thể dùng ít nhất hai lần. Trong mục này chúng ta sẽ thấy rằng các mẹo có xu hướng tiến hóa một cách tự nhiên thành các kỹ thuật.

**Số học được làm giàu.** Hãy bắt đầu bằng việc định nghĩa chính thức các phép toán thao tác bit trên các số nguyên sao cho, nếu $x = (\dots x_2 x_1 x_0)_2$, $y = (\dots y_2 y_1 y_0)_2$, và $z = (\dots z_2 z_1 z_0)_2$ trong ký hiệu nhị phân, ta có

$$\begin{align}
x \mathbin{\&} y = z \quad &\Longleftrightarrow \quad x_k \land y_k = z_k, \qquad \text{với mọi } k \ge 0; \tag{1} \\
x \mathbin{|} y = z \quad &\Longleftrightarrow \quad x_k \lor y_k = z_k, \qquad \text{với mọi } k \ge 0; \tag{2} \\
x \oplus y = z \quad &\Longleftrightarrow \quad x_k \oplus y_k = z_k, \qquad \text{với mọi } k \ge 0. \tag{3}
\end{align}$$

(Sẽ rất cám dỗ nếu viết '$x \land y$' thay vì $x \mathbin{\&} y$, và '$x \lor y$' thay vì $x \mathbin{|} y$; nhưng khi nghiên cứu các bài toán tối ưu hóa, chúng ta sẽ thấy tốt hơn là nên dành các ký hiệu $x \land y$ và $x \lor y$ lần lượt cho $\min(x, y)$ và $\max(x, y)$.) Do đó, chẳng hạn,

$$5 \mathbin{\&} 11 = 1, \qquad 5 \mathbin{|} 11 = 15, \qquad \text{và} \qquad 5 \oplus 11 = 14,$$

vì $5 = (0101)_2$, $11 = (1011)_2$, $1 = (0001)_2$, $15 = (1111)_2$, và $14 = (1110)_2$. Các số nguyên âm trong mối liên hệ này được coi là các số có độ chính xác vô hạn trong ký hiệu bù hai, có vô hạn các bit 1 ở bên trái; ví dụ, $-5$ là $(\dots 1111011)_2$. Các số có độ chính xác vô hạn như vậy là một trường hợp đặc biệt của *các số nguyên 2-adic*, được thảo luận trong bài tập 4.1–31, và trên thực tế các toán tử $\&$, $|$, $\oplus$ hoàn toàn có nghĩa khi chúng được áp dụng cho các số 2-adic tùy ý.

Các nhà toán học chưa bao giờ chú ý nhiều đến các tính chất của $\&$ và $|$ như những phép toán trên các số nguyên. Nhưng phép toán thứ ba, $\oplus$, lại có một lịch sử đáng kính, bởi vì nó mô tả một chiến lược chiến thắng trong trò chơi nim (xem các bài tập 8–16). Vì lý do này $x \oplus y$ thường được gọi là "tổng nim" của hai số nguyên $x$ và $y$.

<!-- [Vol. 4A | Book Page 135 | PDF Page 152] -->
<a id="page-135"></a>

Cả ba phép toán thao tác bit cơ bản hóa ra đều có nhiều tính chất hữu ích. Ví dụ, mọi hệ thức giữa $\land$, $\lor$, và $\oplus$ mà chúng ta đã nghiên cứu trong Mục 7.1.1 đều được kế thừa tự động bởi $\&$, $|$, và $\oplus$ trên các số nguyên, vì hệ thức đó đúng ở mọi vị trí bit. Chúng ta cũng nên tóm tắt lại các đồng nhất thức chính tại đây:

$$\begin{align}
x \mathbin{\&} y = y \mathbin{\&} x, \qquad x \mathbin{|} y &= y \mathbin{|} x, \qquad x \oplus y = y \oplus x; \tag{4} \\
(x \mathbin{\&} y) \mathbin{\&} z = x \mathbin{\&} (y \mathbin{\&} z), \quad (x \mathbin{|} y) \mathbin{|} z &= x \mathbin{|} (y \mathbin{|} z), \quad (x \oplus y) \oplus z = x \oplus (y \oplus z); \tag{5} \\
(x \mathbin{|} y) \mathbin{\&} z = (x \mathbin{\&} z) \mathbin{|} (y \mathbin{\&} z), \qquad &(x \mathbin{\&} y) \mathbin{|} z = (x \mathbin{|} z) \mathbin{\&} (y \mathbin{|} z); \tag{6} \\
(x \oplus y) \mathbin{\&} z = (x \mathbin{\&} z) \oplus (y \mathbin{\&} z); \quad & \tag{7} \\
(x \mathbin{\&} y) \mathbin{|} x = x, \qquad (x \mathbin{|} y) \mathbin{\&} x &= x; \tag{8} \\
(x \mathbin{\&} y) \oplus (x \mathbin{|} y) = x \oplus y; \qquad & \tag{9} \\
x \mathbin{\&} 0 = 0, \qquad x \mathbin{|} 0 = x, \qquad &x \oplus 0 = x; \tag{10} \\
x \mathbin{\&} x = x, \qquad x \mathbin{|} x = x, \qquad &x \oplus x = 0; \tag{11} \\
x \mathbin{\&} -1 = x, \qquad x \mathbin{|} -1 = -1, \qquad &x \oplus -1 = \bar{x}; \tag{12} \\
x \mathbin{\&} \bar{x} = 0, \qquad x \mathbin{|} \bar{x} = -1, \qquad &x \oplus \bar{x} = -1; \tag{13} \\
\overline{x \mathbin{\&} y} = \bar{x} \mathbin{|} \bar{y}, \qquad \overline{x \mathbin{|} y} = \bar{x} \mathbin{\&} \bar{y}, \qquad &\overline{x \oplus y} = \bar{x} \oplus y = x \oplus \bar{y}. \tag{14}
\end{align}$$

Ký hiệu $\bar{x}$ trong (12), (13), và (14) biểu thị *phép lấy phần bù* theo từng bit của $x$, cụ thể là $(\dots \bar{x}_2 \bar{x}_1 \bar{x}_0)_2$, cũng được viết là ${\sim}x$. Lưu ý rằng (12) và (13) không hoàn toàn giống với 7.1.1–(10) và 7.1.1–(18); bây giờ chúng ta phải dùng $-1 = (\dots 1111)_2$ thay vì $1 = (\dots 0001)_2$ để làm cho các công thức đúng theo từng bit.

Ta nói rằng $x$ *được chứa trong* $y$, viết là $x \subseteq y$ hoặc $y \supseteq x$, nếu các bit riêng lẻ của $x$ và $y$ thỏa mãn $x_k \le y_k$ với mọi $k \ge 0$. Do đó

$$x \subseteq y \quad \Longleftrightarrow \quad x \mathbin{\&} y = x \quad \Longleftrightarrow \quad x \mathbin{|} y = y \quad \Longleftrightarrow \quad x \mathbin{\&} \bar{y} = 0. \tag{15}$$

Tất nhiên chúng ta không nhất thiết chỉ sử dụng các phép toán thao tác bit trong mối liên hệ với nhau; chúng ta có thể kết hợp chúng với tất cả các phép toán số học thông thường. Ví dụ, từ hệ thức $x + \overline{x} = (\dots 1111)_2 = -1$ ta có thể suy ra công thức

$$-x = \overline{x} + 1, \tag{16}$$

vốn hóa ra lại cực kỳ quan trọng. Thay $x$ bằng $x - 1$ cũng cho ta

$$-x = \overline{x - 1}; \tag{17}$$

và tổng quát ta có thể quy phép trừ về phép lấy phần bù và phép cộng:

$$\overline{x - y} = \overline{x} + y. \tag{18}$$

Chúng ta thường muốn dịch (shift) các số nhị phân sang trái hoặc sang phải. Các phép toán này tương đương với phép nhân và phép chia cho lũy thừa của 2, với cách làm tròn thích hợp, nhưng sẽ rất thuận tiện nếu có các ký hiệu đặc biệt cho chúng:

$$\begin{align}
x \ll k &= x \text{ dịch trái } k \text{ bit} &= \lfloor 2^k x \rfloor; \tag{19} \\
x \gg k &= x \text{ dịch phải } k \text{ bit} &= \lfloor 2^{-k} x \rfloor. \tag{20}
\end{align}$$

Ở đây $k$ có thể là bất kỳ số nguyên nào, kể cả số âm. Đặc biệt ta có

$$x \ll (-k) = x \gg k \qquad \text{và} \qquad x \gg (-k) = x \ll k, \tag{21}$$

<!-- [Vol. 4A | Book Page 136 | PDF Page 153] -->
<a id="page-136"></a>

với mọi số có độ chính xác vô hạn $x$. Đồng thời $(x \mathbin{\&} y) \ll k = (x \ll k) \mathbin{\&} (y \ll k)$, v.v.

Khi các phép toán thao tác bit được kết hợp với phép cộng, trừ, nhân, và/hoặc dịch bit, những kết quả vô cùng phức tạp có thể nảy sinh, ngay cả khi các công thức khá ngắn. Một chút hương vị về các khả năng này có thể được thấy, chẳng hạn, trong Hình 11. Hơn nữa, những công thức như vậy không chỉ tạo ra hành vi hỗn loạn, vô mục đích: Một dây chuyền các phép toán nổi tiếng được biết đến với tên gọi "mẹo của Gosper" (Gosper's hack), được công bố lần đầu vào năm 1972, đã mở mang tầm mắt cho mọi người về thực tế rằng một số lượng lớn các hàm hữu ích và không tầm thường có thể được tính toán một cách nhanh chóng (xem bài tập 20). Mục tiêu của chúng ta trong mục này là khám phá xem làm thế nào có thể tìm ra những cách xây dựng hiệu quả như vậy.

![Hình 11. Một phần nhỏ của tấm chăn ghép được xác định bởi hàm thao tác bit $f(x, y) = ((x \oplus \bar{y}) \mathbin{\&} ((x - 350) \gg 3))^2$; ô vuông ở hàng $x$ và cột $y$ được tô màu trắng hoặc đen tùy theo giá trị của $((f(x, y) \gg 12) \mathbin{\&} 1)$ là 0 hay 1. (Thiết kế bởi D. Sleator, 1976; xem thêm bài tập 18.)](../../assets/vol4a/fig_7_1_3_11.png)

**Hình 11.** Một phần nhỏ của tấm chăn ghép được xác định bởi hàm thao tác bit $f(x, y) = ((x \oplus \bar{y}) \mathbin{\&} ((x - 350) \gg 3))^2$; ô vuông ở hàng $x$ và cột $y$ được tô màu trắng hoặc đen tùy theo giá trị của $((f(x, y) \gg 12) \mathbin{\&} 1)$ là 0 hay 1. (Thiết kế bởi D. Sleator, 1976; xem thêm bài tập 18.)

**Đóng gói và giải nén.** Chúng ta đã nghiên cứu các thuật toán cho số học đa chính xác trong Mục 4.3.1, giải quyết các tình huống trong đó các số nguyên quá lớn để chứa vừa trong một từ nhớ đơn lẻ hoặc một thanh ghi máy tính đơn lẻ. Nhưng tình huống ngược lại, khi các số nguyên *nhỏ hơn* đáng kể so với sức chứa của một từ máy tính, trên thực tế lại phổ biến hơn nhiều; D. H. Lehmer gọi đây là "độ chính xác phân số" (fractional precision). Chúng ta thường có thể xử lý nhiều số nguyên cùng một lúc, bằng cách đóng gói chúng vào một từ duy nhất.

Ví dụ, một ngày tháng $x$ bao gồm số năm $y$, số tháng $m$, và số ngày $d$, có thể được biểu diễn bằng cách dùng 4 bit cho $m$ và 5 bit cho $d$:

$$x = (((y \ll 4) + m) \ll 5) + d. \tag{22}$$

Chúng ta sẽ thấy bên dưới rằng nhiều phép toán có thể được thực hiện trực tiếp trên các ngày tháng ở dạng đóng gói này. Ví dụ, $x < x'$ khi ngày $x$ đứng trước ngày $x'$. Nhưng nếu cần, các thành phần riêng lẻ $(y, m, d)$ có thể dễ dàng được giải nén khi biết $x$:

$$d = x \bmod 32, \qquad m = (x \gg 5) \bmod 16, \qquad y = x \gg 9. \tag{23}$$

Và các phép toán "$\bmod$" này không đòi hỏi phép chia, nhờ quy tắc quan trọng

$$x \bmod 2^n = x \mathbin{\&} (2^n - 1) \tag{24}$$

với mọi số nguyên $n \ge 0$. Chẳng hạn, ta có $d = x \mathbin{\&} 31$ trong (22) và (23).

Việc đóng gói dữ liệu như vậy hiển nhiên tiết kiệm không gian trong bộ nhớ, và nó cũng tiết kiệm thời gian: Chúng ta có thể di chuyển hoặc sao chép các mục dữ liệu từ nơi này sang nơi khác nhanh hơn khi

<!-- [Vol. 4A | Book Page 137 | PDF Page 154] -->
<a id="page-137"></a>

chúng đã được đóng gói cùng nhau. Hơn nữa, máy tính chạy nhanh hơn đáng kể khi chúng thao tác trên các số nằm gọn trong bộ nhớ đệm (cache) có kích thước giới hạn.

Mật độ đóng gói tối đa đạt được khi chúng ta có các mục dữ liệu 1-bit, bởi vì khi đó ta có thể nhồi 64 mục như vậy vào một từ 64-bit duy nhất. Giả sử, chẳng hạn, chúng ta muốn có một bảng gồm tất cả các số nguyên tố lẻ nhỏ hơn 1024, để có thể dễ dàng quyết định tính nguyên tố của một số nguyên nhỏ. Không thành vấn đề; chỉ cần tám số 64-bit:

$$\begin{aligned}
P_0 &= 0111011011010011001011010010011001011001010010001011011010000001, \\
P_1 &= 01001100001100100101001001100001101100000010000010110100110000100, \\
P_2 &= 1001001100101100001000000101101000000100100001101001000100100101, \\
P_3 &= 0010001010001000011000011001010010001011010000010001010001010010, \\
P_4 &= 0000110000000010010000100100110010000100100110010010110000010000, \\
P_5 &= 1101001001100000101001000100001000100001000100100101000100101000, \\
P_6 &= 1010000001000010000011000011011000010000001011010000001011010000, \\
P_7 &= 0000010100010000100010100100100000010100100100010010000010100110.
\end{aligned}$$

Để kiểm tra xem $2k + 1$ có phải là số nguyên tố hay không, với $0 \le k < 512$, ta chỉ việc tính

$$P_{\lfloor k/64 \rfloor} \ll (k \mathbin{\&} 63) \tag{25}$$

trong một thanh ghi 64-bit, và xem bit ngoài cùng bên trái có bằng 1 hay không. Ví dụ, các lệnh `MMIX` sau đây sẽ thực hiện công việc đó, nếu thanh ghi `pbase` giữ địa chỉ của $P_0$:

$$\begin{array}{lll}
\texttt{SRU} & \texttt{\$0,k,3} & \texttt{\$0} \leftarrow \lfloor k/8 \rfloor \text{ (tức là, } k \gg 3\text{).} \\
\texttt{LDOU} & \texttt{\$1,pbase,\$0} & \texttt{\$1} \leftarrow P_{\lfloor \texttt{\$0}/8 \rfloor} \text{ (tức là, } P_{\lfloor k/64 \rfloor}\text{).} \\
\texttt{AND} & \texttt{\$0,k,\#3f} & \texttt{\$0} \leftarrow k \bmod 64 \text{ (tức là, } k \mathbin{\&} {^\#\texttt{3f}}\text{).} \\
\texttt{SLU} & \texttt{\$1,\$1,\$0} & \texttt{\$1} \leftarrow (\texttt{\$1} \ll \texttt{\$0}) \bmod 2^{64}. \\
\texttt{BN} & \texttt{\$1,PRIME} & \text{Rẽ nhánh tới }\texttt{PRIME}\text{ nếu }\mathrm{s}(\texttt{\$1}) < 0. \quad \blacksquare
\end{array} \tag{26}$$

Lưu ý rằng bit ngoài cùng bên trái của một thanh ghi bằng 1 khi và chỉ khi nội dung của thanh ghi là số âm.

Chúng ta cũng có thể đóng gói các bit từ phải sang trái trong mỗi từ một cách tốt đẹp không kém:

$$\begin{aligned}
Q_0 &= 1000000101101101000100101001101001100100101101001100101101101110, \\
Q_1 &= 00100001100101101000001000000110110000110010010100100110000110010, \\
Q_2 &= 1010010010001001011000010010000001011010000001000011010011001001, \\
Q_3 &= 0100101000101000100000101101000100101001100001100001000101000100, \\
Q_4 &= 0000100000110100100110010010000100110010010000100100000000110000, \\
Q_5 &= 0001010010001010010010001000010001000010001001010000011001001011, \\
Q_6 &= 0000101101000000101101000000100001101100001100000100001000000101, \\
Q_7 &= 0110010100000100100010010010100000010010010100010000100010100000;
\end{aligned}$$

ở đây $Q_j = P_j^R$. Thay vì dịch trái như trong (25), bây giờ ta dịch phải,

$$Q_{\lfloor k/64 \rfloor} \gg (k \mathbin{\&} 63), \tag{27}$$

và nhìn vào bit *ngoài cùng bên phải* của kết quả. Hai dòng cuối của (26) trở thành

$$\begin{array}{lll}
\texttt{SRU} & \texttt{\$1,\$1,\$0} & \texttt{\$1} \leftarrow \texttt{\$1} \gg \texttt{\$0}. \\
\texttt{BOD} & \texttt{\$1,PRIME} & \text{Rẽ nhánh tới }\texttt{PRIME}\text{ nếu }\texttt{\$1}\text{ là số lẻ.} \quad \blacksquare
\end{array} \tag{28}$$

(Và tất nhiên ta dùng `qbase` thay vì `pbase`.) Dù theo cách nào, *sàng Eratosthenes* cổ điển cũng sẽ dễ dàng thiết lập các mục bảng cơ bản $P_j$ hoặc $Q_j$ (xem bài tập 24).

<!-- [Vol. 4A | Book Page 138 | PDF Page 155] -->
<a id="page-138"></a>

**Bảng 1**
GÓC NHÌN ĐẦU LỚN (BIG-ENDIAN) CỦA MỘT BỘ NHỚ 32-BYTE

![Bảng 1. Góc nhìn đầu lớn (big-endian) của một bộ nhớ 32-byte](../../assets/vol4a/table_7_1_3_1.png)

**Quy ước đầu lớn (big-endian) và đầu nhỏ (little-endian).** Bất cứ khi nào đóng gói các bit hoặc các byte vào các từ, chúng ta phải quyết định xem nên đặt chúng từ trái sang phải hay từ phải sang trái. Quy ước từ trái sang phải được gọi là "đầu lớn" (big-endian), bởi vì các mục ban đầu đi vào các vị trí có trọng số lớn nhất; do đó chúng sẽ có trọng số lớn hơn các mục kế tiếp khi các số được so sánh. Quy ước từ phải sang trái được gọi là "đầu nhỏ" (little-endian); nó đặt các mục đầu tiên vào nơi dành cho các số nhỏ.

Cách tiếp cận big-endian có vẻ tự nhiên hơn trong nhiều trường hợp, bởi vì chúng ta đã quen với việc đọc và viết từ trái sang phải. Nhưng cách sắp đặt little-endian cũng có những ưu điểm. Ví dụ, hãy xét lại bài toán số nguyên tố; đặt $a_k = [2k + 1 \text{ là số nguyên tố}]$. Các mục bảng $\{P_0, P_1, \dots, P_7\}$ của chúng ta là big-endian, và ta có thể coi chúng như biểu diễn của một số nguyên đa chính xác duy nhất dài 512 bit:

$$(P_0 P_1 \dots P_7)_{2^{64}} = (a_0 a_1 \dots a_{511})_2. \tag{29}$$

Tương tự, các mục bảng little-endian của chúng ta biểu diễn số nguyên đa chính xác

$$(Q_7 \dots Q_1 Q_0)_{2^{64}} = (a_{511} \dots a_1 a_0)_2. \tag{30}$$

Số nguyên sau đẹp hơn về mặt toán học so với số nguyên trước, bởi vì nó là

$$\sum_{k=0}^{511} 2^k a_k = \sum_{k=0}^{511} 2^k [2k + 1 \text{ là số nguyên tố}] = \left( \sum_{k=0}^\infty 2^k [2k + 1 \text{ là số nguyên tố}] \right) \bmod 2^{512}. \tag{31}$$

<!-- [Vol. 4A | Book Page 139 | PDF Page 156] -->
<a id="page-139"></a>

**Bảng 2**
GÓC NHÌN ĐẦU NHỎ (LITTLE-ENDIAN) CỦA MỘT BỘ NHỚ 32-BYTE

![Bảng 2. Góc nhìn đầu nhỏ (little-endian) của một bộ nhớ 32-byte](../../assets/vol4a/table_7_1_3_2.png)

Tuy nhiên, lưu ý rằng chúng ta đã dùng $(Q_7 \dots Q_1 Q_0)_{2^{64}}$ để có được kết quả đơn giản này, chứ không phải $(Q_0 Q_1 \dots Q_7)_{2^{64}}$. Con số kia,

$$(Q_0 Q_1 \dots Q_7)_{2^{64}} = (a_{63} \dots a_1 a_0 a_{127} \dots a_{65} a_{64} a_{191} \dots a_{385} a_{384} a_{511} \dots a_{449} a_{448})_2$$

trên thực tế khá kỳ quặc, và nó không có công thức nào thực sự đẹp. (Xem bài tập 25.)

Thứ tự đầu bit/byte (endianness) có những hệ quả quan trọng, bởi vì hầu hết các máy tính đều cho phép định địa chỉ từng byte riêng lẻ của bộ nhớ cũng như các đơn vị có kích thước bằng thanh ghi. `MMIX` có kiến trúc big-endian; do đó nếu thanh ghi `x` chứa số 64-bit ${^\#\texttt{0123456789abcdef}}$, và nếu ta dùng các lệnh '`STOU x,0; LDBU y,1`' để lưu `x` vào vị trí octabyte 0 rồi đọc lại byte ở vị trí 1, kết quả trong thanh ghi `y` sẽ là ${^\#\texttt{23}}$. Trên các máy có kiến trúc little-endian, các lệnh tương tự sẽ đặt $\texttt{y} \leftarrow {^\#\texttt{cd}}$; ${^\#\texttt{23}}$ sẽ là byte 6.

Bảng 1 và Bảng 2 minh họa hai "thế giới quan" cạnh tranh nhau của những người hâm mộ big-endian và little-endian. Cách tiếp cận big-endian về cơ bản là từ trên xuống, với bit 0 và byte 0 ở phía trên bên trái; cách tiếp cận little-endian về cơ bản là từ dưới lên, với bit 0 và byte 0 ở phía dưới bên phải. Do sự khác biệt này, cần hết sức cẩn thận khi truyền dữ liệu từ loại máy tính này sang loại máy tính khác, hoặc khi viết các chương trình được kỳ vọng sẽ cho kết quả tương đương trong cả hai trường hợp. Mặt khác, ví dụ của chúng ta về bảng $Q$ cho các số nguyên tố cho thấy rằng ta hoàn toàn có thể sử dụng quy ước đóng gói little-endian trên một máy tính big-endian

<!-- [Vol. 4A | Book Page 140 | PDF Page 157] -->
<a id="page-140"></a>

như `MMIX`, hoặc ngược lại. Sự khác biệt chỉ dễ nhận thấy khi dữ liệu được nạp và lưu theo các khối có kích thước khác nhau, hoặc được truyền giữa các máy.

**Làm việc với các bit ngoài cùng bên phải.** Nhìn chung, các cách tiếp cận big-endian và little-endian không dễ dàng hoán đổi cho nhau, bởi vì các quy luật số học gửi tín hiệu sang trái từ các bit "có trọng số nhỏ nhất". Một số kỹ thuật thao tác bit quan trọng nhất dựa trên thực tế này.

Nếu $x$ là hầu như bất kỳ số nguyên 2-adic khác không nào, ta có thể viết các bit của nó dưới dạng

$$x = (\alpha\,01^a 10^b)_2; \tag{32}$$

nói cách khác, $x$ bao gồm một xâu nhị phân tùy ý (nhưng vô hạn) $\alpha$ nào đó, theo sau là một bit 0, tiếp theo là $a + 1$ bit 1, và theo sau là $b$ bit 0, với $a \ge 0$ và $b \ge 0$ nào đó. (Các ngoại lệ xảy ra khi $x = -2^b$; khi đó $a = \infty$.) Hệ quả là

$$\begin{align}
\bar{x} &= (\bar{\alpha}\,10^a 01^b)_2, \tag{33} \\
x - 1 &= (\alpha\,01^a 01^b)_2, \tag{34} \\
-x &= (\bar{\alpha}\,10^a 10^b)_2; \tag{35}
\end{align}$$

và ta thấy rằng $\bar{x} + 1 = -x = \overline{x - 1}$, khớp với (16) và (17). Do đó, với hai phép toán, ta có thể tính các giá trị họ hàng của $x$ theo một số cách hữu ích:

$$\begin{align}
x \mathbin{\&} (x - 1) &= (\;\alpha\,01^a 00^b)_2 && [\text{loại bỏ bit 1 ngoài cùng bên phải}]; \tag{36} \\
x \mathbin{\&} {-x} &= (0^\infty 00^a 10^b)_2 && [\text{trích xuất bit 1 ngoài cùng bên phải}]; \tag{37} \\
x \mathbin{|} {-x} &= (1^\infty 11^a 10^b)_2 && [\text{trải bit 1 ngoài cùng bên phải sang trái}]; \tag{38} \\
x \oplus {-x} &= (1^\infty 11^a 00^b)_2 && [\text{loại bỏ và trải nó sang trái}]; \tag{39} \\
x \mathbin{|} (x - 1) &= (\;\alpha\,01^a 11^b)_2 && [\text{trải bit 1 ngoài cùng bên phải sang phải}]; \tag{40} \\
x \oplus (x - 1) &= (0^\infty 00^a 11^b)_2 && [\text{trích xuất và trải nó sang phải}]; \tag{41} \\
\bar{x} \mathbin{\&} (x - 1) &= (0^\infty 00^a 01^b)_2 && [\text{trích xuất, loại bỏ, và trải nó sang phải}]. \tag{42}
\end{align}$$

Và thêm hai phép toán nữa sẽ tạo ra một biến thể khác:

$$((x \mathbin{|} (x - 1)) + 1) \mathbin{\&} x = (\;\alpha\,00^a 00^b)_2 \quad [\text{loại bỏ dãy bit 1 ngoài cùng bên phải}]. \tag{43}$$

Khi $x = 0$, năm trong số các công thức này cho kết quả $0$, ba công thức còn lại cho $-1$. [Công thức (36) là của Peter Wegner, *CACM* **3** (1960), 322; và (43) là của H. Tim Gladwin, *CACM* **14** (1971), 407–408. Xem thêm Henry S. Warren, Jr., *CACM* **20** (1977), 439–441.]

Đại lượng $b$ trong các công thức này, vốn chỉ định số lượng bit 0 ở tận cùng bên phải của $x$, được gọi là *hàm thước kẻ* (ruler function) của $x$ và được viết là $\rho x$, bởi vì nó liên quan đến độ dài của các vạch chia thường được dùng để chỉ các phân số của một inch: '$\lvert\overline{\,\shortmid\,\lvert\,\shortmid\,\big\vert\,\shortmid\,\lvert\,\shortmid\,\Big\vert\,\shortmid\,\lvert\,\shortmid\,\big\vert\,\shortmid\,\lvert\,\shortmid\,}\rvert$'. Tổng quát, $\rho x$ là số nguyên lớn nhất $k$ sao cho $2^k$ là ước của $x$, khi $x \ne 0$; và ta định nghĩa $\rho 0 = \infty$. Các hệ thức truy hồi

$$\rho(2x + 1) = 0, \qquad \rho(2x) = \rho(x) + 1 \tag{44}$$

cũng dùng để định nghĩa $\rho x$ với $x$ khác không. Một hệ thức tiện dụng khác cũng đáng lưu ý,

$$\rho(x - y) = \rho(x \oplus y). \tag{45}$$

<!-- [Vol. 4A | Book Page 141 | PDF Page 158] -->
<a id="page-141"></a>

Công thức thanh lịch $x \mathbin{\&} {-x}$ trong (37) cho phép chúng ta *trích xuất* bit 1 ngoài cùng bên phải rất đẹp mắt, nhưng chúng ta thường muốn xác định chính xác đó là bit thứ mấy. Hàm thước kẻ có thể được tính theo nhiều cách, và phương pháp tốt nhất thường phụ thuộc nặng nề vào chiếc máy tính đang được sử dụng. Ví dụ, một dãy hai lệnh của J. Dallos thực hiện công việc này một cách nhanh chóng và dễ dàng trên `MMIX` (xem (42)):

$$\texttt{SUBU t,x,1; SADD rho,t,x.} \tag{46}$$

(Xem bài tập 30 cho trường hợp $x = 0$.) Ở đây chúng ta sẽ thảo luận hai cách tiếp cận không dựa vào các lệnh đặc biệt như `SADD`; và sau đó, sau khi học thêm một vài kỹ thuật nữa, chúng ta sẽ xét cách thứ ba.

Phương pháp đa dụng đầu tiên sử dụng các hằng số "mặt nạ ma thuật" (magic mask) $\mu_k$ vốn tỏ ra hữu ích trong nhiều ứng dụng khác, cụ thể là

$$\begin{aligned}
\mu_0 &= (\dots 101010101010101010101010101010101)_2 = -1/3, \\
\mu_1 &= (\dots 100110011001100110011001100110011)_2 = -1/5, \\
\mu_2 &= (\dots 100001111000011110000111100001111)_2 = -1/17,
\end{aligned} \tag{47}$$

v.v. Tổng quát, $\mu_k$ là phân số 2-adic vô hạn $-1/(2^{2^k} + 1)$, bởi vì $(2^{2^k} + 1)\mu_k = (\mu_k \ll 2^k) + \mu_k = (\dots 11111)_2 = -1$. Trên một máy tính có các thanh ghi $2^d$-bit, tất nhiên chúng ta không cần độ chính xác vô hạn, vì vậy ta sử dụng các hằng số bị cắt cụt

$$\mu_{d,k} = (2^{2^d} - 1)/(2^{2^k} + 1) \qquad \text{với } 0 \le k < d. \tag{48}$$

Các hằng số này đã quen thuộc từ nghiên cứu của chúng ta về tính giá trị biểu thức Boole, bởi vì chúng là bảng chân trị của các hàm chiếu $x_{d-k}$ (xem, chẳng hạn, 7.1.2–(7)).

Khi $x$ là một lũy thừa của 2, ta có thể dùng các mặt nạ này để tính

$$\rho x = [x \mathbin{\&} \mu_0 = 0] + 2[x \mathbin{\&} \mu_1 = 0] + 4[x \mathbin{\&} \mu_2 = 0] + 8[x \mathbin{\&} \mu_3 = 0] + \cdots, \tag{49}$$

bởi vì $[2^j \mathbin{\&} \mu_k = 0] = j_k$ khi $j = (\dots j_3 j_2 j_1 j_0)_2$. Do đó, trên một máy tính $2^d$-bit, ta có thể bắt đầu với $\rho \leftarrow 0$ và $y \leftarrow x \mathbin{\&} {-x}$; sau đó đặt $\rho \leftarrow \rho + 2^k$ nếu $y \mathbin{\&} \mu_{d,k} = 0$, với $0 \le k < d$. Thủ tục này cho $\rho = \rho x$ khi $x \ne 0$. (Nó cũng cho $\rho 0 = 2^d - 1$, một giá trị dị biệt có thể cần được hiệu chỉnh; xem bài tập 30.)

Ví dụ, chương trình `MMIX` tương ứng có thể trông như thế này:

$$\begin{array}{l}
\texttt{m0 GREG \#5555555555555555 ;m1 GREG \#3333333333333333;} \\
\texttt{m2 GREG \#0f0f0f0f0f0f0f0f ;m3 GREG \#00ff00ff00ff00ff;} \\
\texttt{m4 GREG \#0000ffff0000ffff ;m5 GREG \#00000000ffffffff;} \\
\texttt{ NEGU y,x; AND y,x,y; AND q,y,m5; ZSZ rho,q,32;} \\
\texttt{ AND q,y,m4; ADD t,rho,16; CSZ rho,q,t;} \\
\texttt{ AND q,y,m3; ADD t,rho,8;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m2; ADD t,rho,4;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m1; ADD t,rho,2;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m0; ADD t,rho,1;  CSZ rho,q,t;}
\end{array} \tag{50}$$

tổng thời gian $= 19\upsilon$. Hoặc ta có thể thay ba dòng cuối bằng

$$\texttt{SRU y,y,rho; LDB t,rhotab,y; ADD rho,rho,t} \tag{51}$$

trong đó `rhotab` trỏ tới đầu một bảng 129-byte thích hợp (mà thực tế chỉ có tám mục trong đó được sử dụng). Khi đó tổng thời gian sẽ là $\mu + 13\upsilon$.

<!-- [Vol. 4A | Book Page 142 | PDF Page 159] -->
<a id="page-142"></a>

Cách tiếp cận đa dụng thứ hai để tính $\rho x$ lại hoàn toàn khác. Trên máy 64-bit, nó bắt đầu giống như trước, với $y \leftarrow x \mathbin{\&} {-x}$; nhưng sau đó nó chỉ đơn giản đặt

$$\rho \leftarrow \mathit{decode}\bigl[((a \cdot y) \bmod 2^{64}) \gg 58\bigr], \tag{52}$$

trong đó $a$ là một số nhân thích hợp và $\mathit{decode}$ là một bảng 64-byte thích hợp. Hằng số $a = (a_{63}\dots a_1 a_0)_2$ phải có tính chất là 64 xâu con của nó

$$a_{63}a_{62}\dots a_{58},\; a_{62}a_{61}\dots a_{57},\; \dots,\; a_5 a_4\dots a_0,\; a_4 a_3 a_2 a_1 a_0 0,\; \dots,\; a_0 00000$$

đôi một phân biệt. Bài tập 2.3.4.2–23 chỉ ra rằng tồn tại nhiều "chu trình de Bruijn" như vậy; ví dụ, ta có thể dùng hằng số của M. H. Martin là ${^\#\texttt{03f79d71b4ca8b09}}$, được thảo luận trong bài tập 3.2.2–17. Bảng giải mã $\mathit{decode}[0], \dots, \mathit{decode}[63]$ khi đó là

$$\begin{matrix}
00, 01, 56, 02, 57, 49, 28, 03, 61, 58, 42, 50, 38, 29, 17, 04, \\
62, 47, 59, 36, 45, 43, 51, 22, 53, 39, 33, 30, 24, 18, 12, 05, \\
63, 55, 48, 27, 60, 41, 37, 16, 46, 35, 44, 21, 52, 32, 23, 11, \\
54, 26, 40, 15, 34, 20, 31, 10, 25, 14, 19, 09, 13, 08, 07, 06.
\end{matrix} \tag{53}$$

[Kỹ thuật này được nghĩ ra vào năm 1967 bởi Luther Woodrum thuộc Bộ phận Phát triển Hệ thống của IBM (chưa công bố); nhiều lập trình viên khác sau đó đã khám phá lại nó một cách độc lập.]

**Làm việc với các bit ngoài cùng bên trái.** Hàm $\lambda x = \lfloor \lg x \rfloor$, đối ngẫu với $\rho x$ vì nó định vị bit 1 *ngoài cùng bên trái* khi $x > 0$, đã được giới thiệu trong công thức 4.6.3–(6). Nó thỏa mãn hệ thức truy hồi

$$\lambda 1 = 0; \qquad \lambda(2x) = \lambda(2x + 1) = \lambda(x) + 1 \quad \text{với } x > 0; \tag{54}$$

và nó không xác định khi $x$ không phải là số nguyên dương. Đâu là cách tốt để tính nó? Một lần nữa `MMIX` lại cung cấp một lời giải nhanh-nhưng-khéo:

$$\texttt{FLOTU y,ROUND\_DOWN,x; SUB y,y,fone; SR lam,y,52} \tag{55}$$

trong đó $\texttt{fone} = {^\#\texttt{3ff0000000000000}}$ là biểu diễn dấu phẩy động của $1.0$. (Tổng thời gian $6\upsilon$.) Đoạn mã này chuyển $x$ sang số dấu phẩy động, rồi trích xuất phần mũ.

Nhưng nếu phép chuyển đổi sang dấu phẩy động không có sẵn một cách thuận tiện, chiến lược thu gọn nhị phân hoạt động khá tốt trên máy $2^d$-bit. Ta có thể bắt đầu với $\lambda \leftarrow 0$ và $y \leftarrow x$; sau đó đặt $\lambda \leftarrow \lambda + 2^k$ và $y \leftarrow y \gg 2^k$ nếu $y \gg 2^k \ne 0$, với $k = d - 1, \dots, 1, 0$ (hoặc cho đến khi $k$ giảm xuống tới mức có thể dùng một bảng tra ngắn để hoàn tất). Mã `MMIX` tương tự với (50) và (51) bây giờ là

$$\begin{array}{l}
\texttt{SRU y,x,32; ZSNZ lam,y,32;} \\
\texttt{ADD t,lam,16; SRU y,x,t; CSNZ lam,y,t;} \\
\texttt{ADD t,lam,8;  SRU y,x,t; CSNZ lam,y,t;} \\
\texttt{SRU y,x,lam;  LDB t,lamtab,y; ADD lam,lam,t;}
\end{array} \tag{56}$$

và tổng thời gian là $\mu + 11\upsilon$. Trong trường hợp này bảng `lamtab` có 256 mục, cụ thể là $\lambda x$ với $0 \le x < 256$. Lưu ý rằng các lệnh "gán có điều kiện" (`CS`) và "gán không hoặc gán giá trị" (`ZS`) đã được sử dụng ở đây và trong (50) thay cho các lệnh rẽ nhánh.

<!-- [Vol. 4A | Book Page 143 | PDF Page 160] -->
<a id="page-143"></a>

Dường như không có cách đơn giản nào để trích xuất bit 1 ngoài cùng bên trái xuất hiện trong một thanh ghi, tương tự như mẹo mà chúng ta đã dùng để trích xuất bit 1 ngoài cùng bên phải trong (37). Cho mục đích này ta có thể tính $y \leftarrow \lambda x$ và sau đó $1 \ll y$, nếu $x \ne 0$; nhưng phương pháp nhị phân "trải sang phải" (smearing right) ngắn hơn và nhanh hơn đôi chút:

$$\begin{gathered}
\text{Đặt } y \leftarrow x, \text{ sau đó } y \leftarrow y \mathbin{|} (y \gg 2^k) \text{ với } 0 \le k < d. \\
\text{Bit 1 ngoài cùng bên trái của } x \text{ khi đó là } y - (y \gg 1).
\end{gathered} \tag{57}$$

[Các phương pháp không dùng dấu phẩy động này được đề xuất bởi H. S. Warren, Jr.]

Các phép toán khác ở phía bên trái của thanh ghi, chẳng hạn như loại bỏ dãy bit 1 ngoài cùng bên trái, thậm chí còn khó hơn; xem bài tập 39. Nhưng có một cách đơn giản đến kinh ngạc, độc lập với máy tính, để xác định xem có $\lambda x = \lambda y$ hay không, khi biết hai số nguyên không dấu $x$ và $y$, bất chấp thực tế là ta không thể tính $\lambda x$ hay $\lambda y$ một cách nhanh chóng:

$$\lambda x = \lambda y \qquad \text{khi và chỉ khi} \qquad x \oplus y \le x \mathbin{\&} y. \tag{58}$$

[Xem bài tập 40. Hệ thức thanh lịch này được khám phá bởi W. C. Lynch vào năm 2006.] Chúng ta sẽ sử dụng (58) ở bên dưới để nghĩ ra một cách khác nhằm tính $\lambda x$.

**Phép cộng ngang (Sideways addition).** Các số nhị phân $n$-bit $x = (x_{n-1}\dots x_1 x_0)_2$ thường được dùng để biểu diễn các tập con $X$ của vũ trụ $n$ phần tử $\{0, 1, \dots, n - 1\}$, với $k \in X$ khi và chỉ khi $2^k \subseteq x$. Khi đó các hàm $\lambda x$ và $\rho x$ biểu diễn phần tử lớn nhất và nhỏ nhất của $X$. Hàm

$$\nu x = x_{n-1} + \dots + x_1 + x_0, \tag{59}$$

được gọi là "tổng ngang" (sideways sum) hay "đếm dân số" (population count) của $x$, cũng có tầm quan trọng hiển nhiên trong mối liên hệ này, bởi vì nó biểu diễn lực lượng $|X|$, tức là số phần tử trong $X$. Hàm này, mà chúng ta đã xét trong 4.6.3–(7), thỏa mãn hệ thức truy hồi

$$\nu 0 = 0; \qquad \nu(2x) = \nu(x) \quad \text{và} \quad \nu(2x + 1) = \nu(x) + 1, \quad \text{với } x \ge 0. \tag{60}$$

Nó cũng có một mối liên hệ thú vị với hàm thước kẻ (bài tập 1.2.5–11),

$$\rho x = 1 + \nu(x - 1) - \nu x; \qquad \text{tương đương,} \quad \sum_{k=1}^n \rho k = n - \nu n. \tag{61}$$

Cuốn sách giáo khoa đầu tiên về lập trình, *The Preparation of Programs for an Electronic Digital Computer* của Wilkes, Wheeler, và Gill, ấn bản lần thứ hai (Reading, Mass.: Addison–Wesley, 1957), 155, 191–193, đã trình bày một chương trình con thú vị cho phép cộng ngang của D. B. Gillies và J. C. P. Miller. Phương pháp của họ được nghĩ ra cho các số 35-bit của máy EDSAC, nhưng nó dễ dàng được chuyển đổi thành thủ tục 64-bit sau đây cho $\nu x$ khi $x = (x_{63}\dots x_1 x_0)_2$:

$$\begin{aligned}
&\text{Đặt } y \leftarrow x - ((x \gg 1) \mathbin{\&} \mu_0). \;\; (\text{Lúc này } y = (u_{31}\dots u_1 u_0)_4,\text{ trong đó } u_j = x_{2j+1} + x_{2j}.) \\
&\text{Đặt } y \leftarrow (y \mathbin{\&} \mu_1) + ((y \gg 2) \mathbin{\&} \mu_1). \;\; (\text{Lúc này } y = (v_{15}\dots v_1 v_0)_{16},\; v_j = u_{2j+1} + u_{2j}.) \\
&\text{Đặt } y \leftarrow (y + (y \gg 4)) \mathbin{\&} \mu_2. \;\; (\text{Lúc này } y = (w_7\dots w_1 w_0)_{256},\; w_j = v_{2j+1} + v_{2j}.) \\
&\text{Cuối cùng } \nu \leftarrow ((a \cdot y) \bmod 2^{64}) \gg 56,\text{ trong đó } a = (11111111)_{256}.
\end{aligned} \tag{62}$$

Bước cuối cùng tính một cách khéo léo $y \bmod 255 = w_7 + \dots + w_1 + w_0$ thông qua phép nhân, sử dụng thực tế là tổng này nằm gọn thoải mái trong tám bit. [David Muller đã lập trình một phương pháp tương tự cho máy ILLIAC I vào năm 1954.]

<!-- [Vol. 4A | Book Page 144 | PDF Page 161] -->
<a id="page-144"></a>

Nếu $x$ được kỳ vọng là "thưa" (sparse), chỉ có tối đa một vài bit 1, ta có thể dùng một phương pháp nhanh hơn [P. Wegner, *CACM* **3** (1960), 322]:

$$\text{Đặt } \nu \leftarrow 0,\; y \leftarrow x.\text{ Sau đó chừng nào } y \ne 0,\text{ đặt } \nu \leftarrow \nu + 1,\; y \leftarrow y \mathbin{\&} (y - 1). \tag{63}$$

Một cách tiếp cận tương tự, sử dụng $y \leftarrow y \mathbin{|} (y + 1)$, hoạt động tốt khi $x$ được kỳ vọng là "dày đặc" (dense).

**Đảo ngược bit (Bit reversal).** Cho mẹo tiếp theo của chúng ta, hãy đổi $x = (x_{63}\dots x_1 x_0)_2$ thành ảnh phản chiếu gương trái-phải của nó, $x^R = (x_0 x_1\dots x_{63})_2$. Bất kỳ ai đã theo dõi những bước phát triển từ đầu đến giờ, khi thấy các phương pháp như (50), (56), (57), và (62), có lẽ sẽ nghĩ, "À há — một lần nữa chúng ta lại có thể chia cho 2 để trị! Nếu chúng ta đã khám phá ra cách đảo ngược các số 32-bit, chúng ta có thể đảo ngược các số 64-bit gần như nhanh tương đương, bởi vì $(xy)^R = y^R x^R$. Tất cả những gì ta phải làm là áp dụng phương pháp 32-bit song song cho cả hai nửa của thanh ghi, rồi hoán đổi nửa bên trái với nửa bên phải."

Đúng vậy. Ví dụ, ta có thể đảo ngược một xâu 8-bit trong ba bước dễ dàng:

$$\begin{array}{ll}
\text{Cho trước} & x_7 x_6 x_5 x_4 x_3 x_2 x_1 x_0 \\
\text{Hoán đổi các bit} & x_6 x_7 x_4 x_5 x_2 x_3 x_0 x_1 \\
\text{Hoán đổi các cặp 2-bit (nyps)} & x_4 x_5 x_6 x_7 x_0 x_1 x_2 x_3 \\
\text{Hoán đổi các cụm 4-bit (nybbles)} & x_0 x_1 x_2 x_3 x_4 x_5 x_6 x_7
\end{array} \tag{64}$$

Và sáu bước dễ dàng như vậy sẽ đảo ngược được 64 bit. May mắn thay, mỗi phép hoán đổi hóa ra lại khá đơn giản với sự trợ giúp của các mặt nạ ma thuật $\mu_k$:

$$\begin{aligned}
y &\leftarrow (x \gg 1) \mathbin{\&} \mu_0, \quad z \leftarrow (x \mathbin{\&} \mu_0) \ll 1, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 2) \mathbin{\&} \mu_1, \quad z \leftarrow (x \mathbin{\&} \mu_1) \ll 2, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 4) \mathbin{\&} \mu_2, \quad z \leftarrow (x \mathbin{\&} \mu_2) \ll 4, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 8) \mathbin{\&} \mu_3, \quad z \leftarrow (x \mathbin{\&} \mu_3) \ll 8, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 16) \mathbin{\&} \mu_4, \quad z \leftarrow (x \mathbin{\&} \mu_4) \ll 16, \quad x \leftarrow y \mathbin{|} z; \\
x &\leftarrow (x \gg 32) \mathbin{|} ((x \ll 32) \bmod 2^{64}).
\end{aligned} \tag{65}$$

[Christopher Strachey đã lường trước một số khía cạnh của cách xây dựng này trong *CACM* **4** (1961), 146, và một phương pháp *tam phân* tương tự đã được Bruce Baumgart nghĩ ra vào năm 1973 (xem bài tập 49). Thuật toán hoàn chỉnh (65) được trình bày bởi Henry S. Warren, Jr., trong *Hacker's Delight* (Addison–Wesley, 2002), 102.]

Nhưng `MMIX` một lần nữa lại có thể vượt mặt kỹ thuật đa dụng này bằng những lệnh ít truyền thống hơn vốn thực hiện công việc nhanh hơn rất nhiều. Hãy xét

$$\texttt{rev GREG \#0102040810204080; MOR x,x,rev; MOR x,rev,x;} \tag{66}$$

lệnh `MOR` đầu tiên đảo ngược các byte của $x$ từ big-endian sang little-endian hoặc ngược lại, trong khi lệnh thứ hai đảo ngược các bit bên trong mỗi byte.

**Hoán đổi bit (Bit swapping).** Giả sử chúng ta chỉ muốn đổi chỗ hai bit bên trong một thanh ghi, $x_i \leftrightarrow x_j$, trong đó $i > j$. Đâu sẽ là một cách tốt để tiến hành? (Bạn đọc thân mến, xin hãy dừng lại một chút và giải bài toán này trong đầu, hoặc với bút chì và giấy — mà không nhìn vào câu trả lời bên dưới.)

Đặt $\delta = i - j$. Đây là một lời giải (nhưng đừng nhìn trộm cho đến khi bạn đã sẵn sàng):

$$y \leftarrow (x \gg \delta) \mathbin{\&} 2^j, \;\; z \leftarrow (x \mathbin{\&} 2^j) \ll \delta, \;\; x \leftarrow (x \mathbin{\&} m) \mathbin{|} y \mathbin{|} z, \;\text{ trong đó } \overline{m} = 2^i \mathbin{|} 2^j. \tag{67}$$

<!-- [Vol. 4A | Book Page 145 | PDF Page 162] -->
<a id="page-145"></a>

Nó sử dụng hai phép dịch và năm phép toán Boole thao tác bit, giả sử rằng $i$ và $j$ là các hằng số cho trước. Nó giống như mỗi dòng đầu tiên của (65), ngoại trừ việc cần có một mặt nạ mới $m$ bởi vì $y$ và $z$ không bao quát hết tất cả các bit của $x$.

Tuy nhiên, chúng ta có thể làm tốt hơn, tiết kiệm được một phép toán và một hằng số:

$$y \leftarrow (x \oplus (x \gg \delta)) \mathbin{\&} 2^j, \qquad x \leftarrow x \oplus y \oplus (y \ll \delta). \tag{68}$$

Phép gán đầu tiên bây giờ đưa $x_i \oplus x_j$ vào vị trí $j$; phép gán thứ hai đổi $x_i$ thành $x_i \oplus (x_i \oplus x_j)$ và $x_j$ thành $x_j \oplus (x_i \oplus x_j)$, như mong muốn. Nhìn chung, thường sẽ rất khôn ngoan nếu chuyển một bài toán có dạng "đổi $x$ thành $f(x)$" sang bài toán có dạng "đổi $x$ thành $x \oplus g(x)$," vì hiệu các bit $g(x)$ có thể dễ tính toán.

Mặt khác, theo một nghĩa nào đó thì (67) có thể được ưa chuộng hơn (68), bởi vì các phép gán cho $y$ và $z$ trong (67) đôi khi có thể được thực hiện đồng thời. Khi được biểu diễn dưới dạng mạch, (67) có độ sâu là 4 trong khi (68) có độ sâu là 5.

Phép toán (68) tất nhiên có thể được dùng để hoán đổi nhiều cặp bit đồng thời, khi ta sử dụng một mặt nạ $\theta$ tổng quát hơn $2^j$:

$$y \leftarrow (x \oplus (x \gg \delta)) \mathbin{\&} \theta, \qquad x \leftarrow x \oplus y \oplus (y \ll \delta). \tag{69}$$

Hãy gọi phép toán này là một "phép hoán đổi-$\delta$" ($\delta$-swap), bởi vì nó cho phép ta hoán đổi bất kỳ các cặp bit không giao nhau nào cách nhau $\delta$ vị trí. Mặt nạ $\theta$ có bit 1 ở vị trí bên phải của mỗi cặp cần được hoán đổi. Ví dụ, (69) sẽ hoán đổi 25 bit ngoài cùng bên trái của một từ 64-bit với 25 bit ngoài cùng bên phải, trong khi giữ nguyên 14 bit ở giữa không đổi, nếu ta đặt $\delta = 39$ và $\theta = 2^{25} - 1 = {^\#\texttt{1ffffff}}$.

Thật vậy, có một cách đáng kinh ngạc để đảo ngược 64 bit bằng cách sử dụng các phép hoán đổi-$\delta$, cụ thể là

$$\begin{aligned}
y &\leftarrow (x \gg 1) \mathbin{\&} \mu_0, \quad z \leftarrow (x \mathbin{\&} \mu_0) \ll 1, \quad x \leftarrow y \mathbin{|} z, \\
y &\leftarrow (x \oplus (x \gg 4)) \mathbin{\&} {^\#\texttt{0300c0303030c303}}, \quad x \leftarrow x \oplus y \oplus (y \ll 4), \\
y &\leftarrow (x \oplus (x \gg 8)) \mathbin{\&} {^\#\texttt{00c0300c03f0003f}}, \quad x \leftarrow x \oplus y \oplus (y \ll 8), \\
y &\leftarrow (x \oplus (x \gg 20)) \mathbin{\&} {^\#\texttt{00000ffc00003fff}}, \quad x \leftarrow x \oplus y \oplus (y \ll 20), \\
x &\leftarrow (x \gg 34) \mathbin{|} ((x \ll 30) \bmod 2^{64}),
\end{aligned} \tag{70}$$

tiết kiệm được hai trong số các phép toán thao tác bit trong (65) mặc dù (65) trông có vẻ đã "tối ưu".

**\*Hoán vị bit tổng quát.** Các phương pháp chúng ta vừa thấy có thể được mở rộng để thu được một phép hoán vị *tùy ý* của các bit trong một thanh ghi. Trên thực tế, luôn tồn tại các mặt nạ $\theta_0, \dots, \theta_5, \hat{\theta}_4, \dots, \hat{\theta}_0$ sao cho các phép toán sau đây biến đổi $x = (x_{63}\dots x_1 x_0)_2$ thành bất kỳ sự sắp xếp lại mong muốn nào $x^\pi = (x_{63\pi}\dots x_{1\pi} x_{0\pi})_2$ của các bit của nó:

$$\begin{aligned}
x &\leftarrow \text{phép hoán đổi-}2^k \text{ của } x \text{ với mặt nạ } \theta_k, \text{ cho } k = 0, 1, 2, 3, 4, 5; \\
x &\leftarrow \text{phép hoán đổi-}2^k \text{ của } x \text{ với mặt nạ } \hat{\theta}_k, \text{ cho } k = 4, 3, 2, 1, 0.
\end{aligned} \tag{71}$$

Tổng quát, một phép hoán vị của $2^d$ bit có thể đạt được với $2d - 1$ bước như vậy, sử dụng các mặt nạ thích hợp $\theta_k$ và $\hat{\theta}_k$, trong đó các khoảng cách hoán đổi lần lượt là $2^0, 2^1, \dots, 2^{d-1}, \dots, 2^1, 2^0$.

Để chứng minh sự kiện này, chúng ta có thể sử dụng một trường hợp đặc biệt của các mạng hoán vị được khám phá độc lập bởi A. M. Duguid và J. Le Corre vào năm 1959, dựa trên công trình trước đó của D. Slepian [xem V. E. Benes, *Mathematical Theory of Connecting Networks and Telephone Traffic* (New York: Academic Press, 1965), Mục 3.3].

<!-- [Vol. 4A | Book Page 146 | PDF Page 163] -->
<a id="page-146"></a>

Hình 12 biểu diễn một mạng hoán vị $P(2n)$ cho $2n$ phần tử được xây dựng từ hai mạng hoán vị cho $n$ phần tử, khi $n = 4$. Mỗi kết nối '$\raisebox{-2pt}{\circ}\!\!-\!\!\raisebox{2pt}{\circ}$' giữa hai đường biểu diễn một *mô-đun thanh ngang* (crossbar module) vốn hoặc giữ nguyên nội dung của hai đường hoặc đổi chỗ chúng, khi dữ liệu chảy từ trái sang phải. Để bắt đầu đệ quy khi $n = 1$, ta cho $P(2)$ bao gồm một thanh ngang duy nhất. Mọi cách thiết lập của các thanh ngang riêng lẻ rõ ràng đều làm cho $P(2n)$ tạo ra một hoán vị của các đầu vào của nó; ngược lại, chúng ta sẽ chỉ ra rằng bất kỳ hoán vị nào của $2n$ đầu vào đều có thể đạt được nếu ta đủ khéo léo để thiết lập các thanh ngang một cách thích hợp.

Cách xây dựng của Hình 12 được hiểu rõ nhất bằng cách xét một ví dụ. Giả sử chúng ta muốn định tuyến các đầu vào $(0, 1, 2, 3, 4, 5, 6, 7)$ tới $(3, 2, 4, 1, 6, 0, 5, 7)$, tương ứng. Công việc đầu tiên là xác định nội dung của các đường ngay sau cột thanh ngang đầu tiên và ngay trước cột cuối cùng, vì sau đó ta có thể dùng một phương pháp tương tự để thiết lập các thanh ngang trong các mạng $P(4)$ bên trong. Do đó, trong mạng

![Phương trình (72): Mạng hoán vị 8 đường](../../assets/vol4a/eq_7_1_3_72.png)

$$\tag{72}$$

chúng ta muốn tìm các hoán vị `abcdefgh` và `ABCDEFGH` sao cho $\{\texttt{a}, \texttt{b}\} = \{0, 1\}$, $\{\texttt{c}, \texttt{d}\} = \{2, 3\}$, $\dots$, $\{\texttt{g}, \texttt{h}\} = \{6, 7\}$, $\{\texttt{a}, \texttt{c}, \texttt{e}, \texttt{g}\} = \{\texttt{A}, \texttt{C}, \texttt{E}, \texttt{G}\}$, $\{\texttt{b}, \texttt{d}, \texttt{f}, \texttt{h}\} = \{\texttt{B}, \texttt{D}, \texttt{F}, \texttt{H}\}$, $\{\texttt{A}, \texttt{B}\} = \{3, 2\}$, $\{\texttt{C}, \texttt{D}\} = \{4, 1\}$, $\dots$, $\{\texttt{G}, \texttt{H}\} = \{5, 7\}$. Bắt đầu từ dưới cùng, hãy chọn $\texttt{h} = 7$, bởi vì ta không muốn làm xáo trộn nội dung của đường đó trừ khi cần thiết. Khi đó các lựa chọn sau đây là *bắt buộc*:

$$\texttt{H} = 7;\; \texttt{G} = 5;\; \texttt{e} = 5;\; \texttt{f} = 4;\; \texttt{D} = 4;\; \texttt{C} = 1;\; \texttt{a} = 1;\; \texttt{b} = 0;\; \texttt{F} = 0;\; \texttt{E} = 6;\; \texttt{g} = 6. \tag{73}$$

Nếu ta đã chọn $\texttt{h} = 6$, khuôn mẫu bắt buộc sẽ tương tự nhưng theo chiều ngược lại,

$$\texttt{F} = 6;\; \texttt{E} = 0;\; \texttt{a} = 0;\; \texttt{b} = 1;\; \texttt{D} = 1;\; \texttt{C} = 4;\; \texttt{e} = 4;\; \texttt{f} = 5;\; \texttt{H} = 5;\; \texttt{G} = 7;\; \texttt{g} = 7. \tag{74}$$

Cả hai phương án (73) và (74) đều có thể được hoàn tất bằng cách chọn hoặc $\texttt{d} = 3$ (suy ra $\texttt{B} = 3$, $\texttt{A} = 2$, $\texttt{c} = 2$) hoặc $\texttt{d} = 2$ (suy ra $\texttt{B} = 2$, $\texttt{A} = 3$, $\texttt{c} = 3$).

Tổng quát, khuôn mẫu bắt buộc sẽ đi theo các chu trình, bất kể ta bắt đầu với hoán vị nào. Để thấy điều này, hãy xét đồ thị trên tám đỉnh $\{\texttt{ab}, \texttt{cd}, \texttt{ef}, \texttt{gh}, \texttt{AB}, \texttt{CD}, \texttt{EF}, \texttt{GH}\}$ có một cạnh nối từ $\texttt{uv}$ tới $\texttt{UV}$ bất cứ khi nào cặp đầu vào được kết nối với $\texttt{uv}$ có một phần tử chung với cặp đầu ra được kết nối với $\texttt{UV}$. Do đó, trong ví dụ của chúng ta, các cạnh là $\texttt{ab} \mathrel{—} \texttt{EF}$, $\texttt{ab} \mathrel{—} \texttt{CD}$, $\texttt{cd} \mathrel{—} \texttt{AB}$, $\texttt{cd} \mathrel{—} \texttt{AB}$, $\texttt{ef} \mathrel{—} \texttt{CD}$, $\texttt{ef} \mathrel{—} \texttt{GH}$, $\texttt{gh} \mathrel{—} \texttt{EF}$, $\texttt{gh} \mathrel{—} \texttt{GH}$. Ta có một "liên kết đôi" giữa $\texttt{cd}$ và $\texttt{AB}$, vì các đầu vào nối với $\texttt{c}$ và $\texttt{d}$ chính xác là các đầu ra nối với $\texttt{A}$ và $\texttt{B}$; nếu chấp nhận sự nới lỏng nhỏ này đối với định nghĩa chặt chẽ của một đồ thị, ta thấy rằng mỗi đỉnh kề với đúng hai đỉnh khác, và các đỉnh chữ thường luôn kề với các đỉnh chữ hoa. Do đó đồ thị

<!-- [Vol. 4A | Book Page 147 | PDF Page 164] -->
<a id="page-147"></a>

![Hình 12. Bên trong một hộp đen $P(2n)$ hoán vị $2n$ phần tử theo mọi cách có thể, khi $n > 1$. (Minh họa cho $n = 4$.)](../../assets/vol4a/fig_7_1_3_12.png)

**Hình 12.** Bên trong một hộp đen $P(2n)$ hoán vị $2n$ phần tử theo mọi cách có thể, khi $n > 1$. (Minh họa cho $n = 4$.)

luôn bao gồm các chu trình rời nhau có độ dài chẵn. Trong ví dụ của chúng ta, các chu trình là

$$\begin{array}{ccccc}
 & \texttt{EF} \mathrel{—} \texttt{gh} & \\
\texttt{ab} \!\begin{array}{c} \diagup \\ \diagdown \end{array}\! & & \!\begin{array}{c} \diagdown \\ \diagup \end{array}\! \texttt{GH} & \qquad \texttt{cd} \mathrel{=} \texttt{AB}, \\
 & \texttt{CD} \mathrel{—} \texttt{ef} &
\end{array} \tag{75}$$

trong đó chu trình dài hơn tương ứng với (73) và (74). Nếu có $k$ chu trình khác nhau, sẽ có $2^k$ cách khác nhau để chỉ định hành vi của cột thanh ngang đầu tiên và cột thanh ngang cuối cùng.

Để hoàn tất mạng, ta có thể xử lý các phép hoán vị 4 phần tử bên trong theo cùng một cách; và *bất kỳ* phép hoán vị $2^d$ phần tử nào cũng có thể đạt được theo cùng kiểu đệ quy này. Các thiết lập thanh ngang thu được sẽ xác định các mặt nạ $\theta_j$ và $\hat{\theta}_j$ của (71). Một số lựa chọn thanh ngang có thể dẫn đến một mặt nạ hoàn toàn bằng không; khi đó ta có thể loại bỏ tầng tính toán tương ứng.

Nếu đầu vào và đầu ra giống hệt nhau trên các đường dưới cùng của mạng, cách xây dựng của chúng ta chỉ ra cách đảm bảo rằng không có thanh ngang nào chạm vào các đường đó được kích hoạt. Ví dụ, thuật toán 64-bit trong (71) cũng có thể được dùng với một thanh ghi 60-bit, mà không cần bốn bit phụ thêm cho bất kỳ kết quả trung gian nào.

Tất nhiên chúng ta thường có thể đánh bại thủ tục tổng quát của (71) trong các trường hợp đặc biệt. Ví dụ, bài tập 52 chỉ ra rằng phương pháp (71) cần chín bước hoán đổi để chuyển vị một ma trận $8 \times 8$, nhưng trên thực tế chỉ cần ba phép hoán đổi là đủ:

$$\begin{array}{cccc}
\text{Cho trước} & \text{Hoán đổi-7} & \text{Hoán đổi-14} & \text{Hoán đổi-28} \\[2pt]
\begin{smallmatrix}
00 & 01 & 02 & 03 & 04 & 05 & 06 & 07 \\
10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 \\
30 & 31 & 32 & 33 & 34 & 35 & 36 & 37 \\
40 & 41 & 42 & 43 & 44 & 45 & 46 & 47 \\
50 & 51 & 52 & 53 & 54 & 55 & 56 & 57 \\
60 & 61 & 62 & 63 & 64 & 65 & 66 & 67 \\
70 & 71 & 72 & 73 & 74 & 75 & 76 & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & \mathbf{10} & 02 & \mathbf{12} & 04 & \mathbf{14} & 06 & \mathbf{16} \\
\mathbf{01} & 11 & \mathbf{03} & 13 & \mathbf{05} & 15 & \mathbf{07} & 17 \\
20 & \mathbf{30} & 22 & \mathbf{32} & 24 & \mathbf{34} & 26 & \mathbf{36} \\
\mathbf{21} & 31 & \mathbf{23} & 33 & \mathbf{25} & 35 & \mathbf{27} & 37 \\
40 & \mathbf{50} & 42 & \mathbf{52} & 44 & \mathbf{54} & 46 & \mathbf{56} \\
\mathbf{41} & 51 & \mathbf{43} & 53 & \mathbf{45} & 55 & \mathbf{47} & 57 \\
60 & \mathbf{70} & 62 & \mathbf{72} & 64 & \mathbf{74} & 66 & \mathbf{76} \\
\mathbf{61} & 71 & \mathbf{63} & 73 & \mathbf{65} & 75 & \mathbf{67} & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & 10 & \mathbf{20} & \mathbf{30} & 04 & 14 & \mathbf{24} & \mathbf{34} \\
01 & 11 & \mathbf{21} & \mathbf{31} & 05 & 15 & \mathbf{25} & \mathbf{35} \\
\mathbf{02} & \mathbf{12} & 22 & 32 & \mathbf{06} & \mathbf{16} & 26 & 36 \\
\mathbf{03} & \mathbf{13} & 23 & 33 & \mathbf{07} & \mathbf{17} & 27 & 37 \\
40 & 50 & \mathbf{60} & \mathbf{70} & 44 & 54 & \mathbf{64} & \mathbf{74} \\
41 & 51 & \mathbf{61} & \mathbf{71} & 45 & 55 & \mathbf{65} & \mathbf{75} \\
\mathbf{42} & \mathbf{52} & 62 & 72 & \mathbf{46} & \mathbf{56} & 66 & 76 \\
\mathbf{43} & \mathbf{53} & 63 & 73 & \mathbf{47} & \mathbf{57} & 67 & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & 10 & 20 & 30 & \mathbf{40} & \mathbf{50} & \mathbf{60} & \mathbf{70} \\
01 & 11 & 21 & 31 & \mathbf{41} & \mathbf{51} & \mathbf{61} & \mathbf{71} \\
02 & 12 & 22 & 32 & \mathbf{42} & \mathbf{52} & \mathbf{62} & \mathbf{72} \\
03 & 13 & 23 & 33 & \mathbf{43} & \mathbf{53} & \mathbf{63} & \mathbf{73} \\
\mathbf{04} & \mathbf{14} & \mathbf{24} & \mathbf{34} & 44 & 54 & 64 & 74 \\
\mathbf{05} & \mathbf{15} & \mathbf{25} & \mathbf{35} & 45 & 55 & 65 & 75 \\
\mathbf{06} & \mathbf{16} & \mathbf{26} & \mathbf{36} & 46 & 56 & 66 & 76 \\
\mathbf{07} & \mathbf{17} & \mathbf{27} & \mathbf{37} & 47 & 57 & 67 & 77
\end{smallmatrix}
\end{array}$$

Phép "trộn bài hoàn hảo" (perfect shuffle) là một phép hoán vị bit khác thường xuyên phát sinh trong thực tế. Nếu $x = (\dots x_2 x_1 x_0)_2$ và $y = (\dots y_2 y_1 y_0)_2$ là các số nguyên 2-adic bất kỳ, ta định nghĩa $x \mathbin{\ddagger} y$ ("$x$ zip $y$," *hàm khóa kéo* (zipper function) của $x$ và $y$) bằng cách đan xen các bit của chúng:

$$x \mathbin{\ddagger} y = (\dots x_2 y_2 x_1 y_1 x_0 y_0)_2. \tag{76}$$

<!-- [Vol. 4A | Book Page 148 | PDF Page 165] -->
<a id="page-148"></a>

Phép toán này có những ứng dụng quan trọng trong việc biểu diễn dữ liệu 2 chiều, bởi vì một thay đổi nhỏ ở $x$ hoặc $y$ thường chỉ gây ra một thay đổi nhỏ ở $x \mathbin{\ddagger} y$ (xem bài tập 86). Lưu ý thêm rằng các hằng số mặt nạ ma thuật (47) thỏa mãn

$$\mu_k \mathbin{\ddagger} \mu_k = \mu_{k+1}. \tag{77}$$

Nếu $x$ xuất hiện ở nửa bên trái của một thanh ghi và $y$ xuất hiện ở nửa bên phải, phép trộn bài hoàn hảo là phép hoán vị làm thay đổi nội dung thanh ghi thành $x \mathbin{\ddagger} y$.

Một dãy gồm $d - 1$ bước hoán đổi sẽ trộn hoàn hảo một thanh ghi $2^d$-bit; trên thực tế, bài tập 53 chỉ ra rằng có một số cách để đạt được điều này. Do đó, một lần nữa chúng ta lại có thể cải tiến phương pháp $(2d - 1)$ bước của (71) và Hình 12.

Ngược lại, giả sử ta được cho giá trị đã trộn $z = x \mathbin{\ddagger} y$ trong một thanh ghi $2^d$-bit; liệu có cách hiệu quả nào để trích xuất giá trị ban đầu của $y$ không? Chắc chắn rồi: Nếu $d - 1$ phép hoán đổi thực hiện trộn bài hoàn hảo được thực hiện theo thứ tự ngược lại, chúng sẽ hoàn tác phép trộn và khôi phục cả $x$ lẫn $y$. Nhưng nếu chỉ cần tìm $y$, ta có thể tiết kiệm một nửa công sức: Bắt đầu với $y \leftarrow z \mathbin{\&} \mu_0$; sau đó đặt $y \leftarrow (y + (y \gg 2^{k-1})) \mathbin{\&} \mu_k$ với $k = 1, \dots, d - 1$. Ví dụ, khi $d = 3$ thủ tục này đi từ $(0 y_3 0 y_2 0 y_1 0 y_0)_2 \mapsto (00 y_3 y_2 00 y_1 y_0)_2 \mapsto (0000 y_3 y_2 y_1 y_0)_2$. Tư tưởng "chia để trị" lại chiến thắng một lần nữa.

Bây giờ hãy xét một bài toán tổng quát hơn, trong đó chúng ta muốn trích xuất và nén một tập con *tùy ý* các bit của một thanh ghi. Giả sử ta được cho một từ $2^d$-bit $z = (z_{2^d-1}\dots z_1 z_0)_2$ và một mặt nạ $\chi = (\chi_{2^d-1}\dots \chi_1 \chi_0)_2$ có $s$ bit 1; tức là $\nu\chi = s$. Bài toán đặt ra là lắp ghép từ con thu gọn

$$y = (y_{s-1}\dots y_1 y_0)_2 = (z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2, \tag{78}$$

trong đó $j_{s-1} > \dots > j_1 > j_0$ là các chỉ số mà tại đó $\chi_j = 1$. Ví dụ, nếu $d = 3$ và $\chi = (10110010)_2$, ta muốn biến đổi $z = (y_3 x_3 y_2 y_1 x_2 x_1 y_0 x_0)_2$ thành $y = (y_3 y_2 y_1 y_0)_2$. (Bài toán đi từ $x \mathbin{\ddagger} y$ tới $y$, được xét ở trên, là trường hợp đặc biệt $\chi = \mu_0$.) Ta biết từ (71) rằng $y$ có thể được tìm thấy bằng phép hoán đổi-$\delta$, tối đa $2d - 1$ lần; nhưng trong bài toán này dữ liệu liên quan luôn di chuyển sang phải, vì vậy ta có thể tăng tốc bằng cách thực hiện *các phép dịch* thay vì các phép hoán đổi.

Hãy nói rằng một phép dịch-$\delta$ ($\delta$-shift) của $x$ với mặt nạ $\theta$ là phép toán

$$x \leftarrow x \oplus \bigl((x \oplus (x \gg \delta)) \mathbin{\&} \theta\bigr), \tag{79}$$

vốn đổi bit $x_j$ thành $x_{j+\delta}$ nếu $\theta$ có bit 1 ở vị trí $j$ nhưng giữ nguyên $x_j$ trong trường hợp ngược lại. Guy Steele đã khám phá ra rằng luôn tồn tại các mặt nạ $\theta_0, \theta_1, \dots, \theta_{d-1}$ sao cho bài toán trích xuất tổng quát (78) có thể được giải bằng một vài phép dịch-$\delta$:

$$\begin{gathered}
\text{Bắt đầu với } x \leftarrow z;\text{ sau đó thực hiện một phép dịch-}2^k \text{ của } x \text{ với mặt nạ } \theta_k, \\
\text{với } k = 0, 1, \dots, d - 1;\text{ cuối cùng đặt } y \leftarrow x.
\end{gathered} \tag{80}$$

Trên thực tế, ý tưởng để tìm các mặt nạ thích hợp lại đơn giản đến ngạc nhiên. Mọi bit muốn di chuyển tổng cộng đúng $l = (l_{d-1}\dots l_1 l_0)_2$ vị trí sang phải cần được vận chuyển trong các phép dịch-$2^k$ mà tại đó $l_k = 1$.

Ví dụ, giả sử $d = 3$ và $\chi = (10110010)_2$. (Ta phải giả sử rằng $\chi \ne 0$.) Nhớ rằng một số bit 0 cần được dịch vào từ bên trái, ta có thể đặt $\theta_0 = (00011001)_2$, $\theta_1 = (00000110)_2$, $\theta_2 = (11111000)_2$; khi đó (80) ánh xạ

$$(y_3 x_3 y_2 y_1 x_2 x_1 y_0 x_0)_2 \mapsto (y_3 x_3 y_2 y_2 y_1 x_1 y_0 y_0)_2 \mapsto (y_3 x_3 y_2 y_2 y_1 y_2 y_1 y_0)_2 \mapsto (0000 y_3 y_2 y_1 y_0)_2.$$

<!-- [Vol. 4A | Book Page 149 | PDF Page 166] -->
<a id="page-149"></a>

Bài tập 69 chứng minh rằng các bit đang được trích xuất sẽ không bao giờ cản trở lẫn nhau trong suốt hành trình của chúng. Hơn nữa, có một cách rất khéo léo để tính động các mặt nạ thích hợp $\theta_k$ từ $\chi$, trong $O(d^2)$ bước (xem bài tập 70).

Một phép toán "cừu và dê" (sheep-and-goats) hay "gom nhóm" (grouping) đã được đề xuất cho phần cứng máy tính, mở rộng (78) để tạo ra từ hủy trộn (unshuffled word) tổng quát

$$(x_{r-1}\dots x_1 x_0 y_{s-1}\dots y_1 y_0)_2 = (z_{i_{r-1}}\dots z_{i_1} z_{i_0} z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2; \tag{81}$$

ở đây $i_{r-1} > \dots > i_1 > i_0$ là các chỉ số mà tại đó $\chi_i = 0$. Nhưng một phép toán khác được gọi là "gom-lật" (gather-flip), vốn đảo ngược thứ tự của các bit không thuộc mặt nạ và cho kết quả

$$(x_0 x_1\dots x_{r-1} y_{s-1}\dots y_1 y_0)_2 = (z_{i_0} z_{i_1}\dots z_{i_{r-1}} z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2, \tag{81'}$$

hóa ra lại hữu ích hơn và dễ cài đặt hơn. Bất kỳ phép hoán vị nào của $2^d$ bit đều có thể đạt được bằng cách sử dụng một trong hai phép toán này, tối đa $d$ lần (xem các bài tập 72 và 73).

Phép dịch cũng cho phép chúng ta vượt ra ngoài các phép hoán vị, để tiến tới *các ánh xạ* tùy ý của các bit bên trong một thanh ghi. Giả sử ta muốn biến đổi

$$x = (x_{2^d-1}\dots x_1 x_0)_2 \quad \mapsto \quad x^\varphi = (x_{(2^d-1)\varphi}\dots x_{1\varphi} x_{0\varphi})_2, \tag{82}$$

trong đó $\varphi$ là bất kỳ hàm nào trong số $(2^d)^{2^d}$ hàm từ tập hợp $\{0, 1, \dots, 2^d - 1\}$ vào chính nó. K. M. Chung và C. K. Wong [*IEEE Transactions* **C-29** (1980), 1029–1032] đã giới thiệu một cách hấp dẫn để thực hiện điều này trong $O(d)$ bước bằng cách sử dụng các phép dịch-$\delta$ *vòng quanh* (cyclic $\delta$-shifts), vốn giống như (79) ngoại trừ việc ta đặt

$$x \leftarrow x \oplus \bigl((x \oplus (x \gg \delta) \oplus (x \ll (2^d - \delta))) \mathbin{\&} \theta\bigr). \tag{83}$$

Ý tưởng của họ là đặt $c_l$ làm số lượng các chỉ số $j$ sao cho $j\varphi = l$, với $0 \le l < 2^d$. Sau đó họ tìm các mặt nạ $\theta_0, \theta_1, \dots, \theta_{d-1}$ có tính chất là một phép dịch-$2^k$ vòng quanh của $x$ với mặt nạ $\theta_k$, được thực hiện liên tiếp với $0 \le k < d$, sẽ biến đổi $x$ thành một số $x'$ chứa đúng $c_l$ bản sao của bit $x_l$ với mỗi $l$. Cuối cùng thủ tục hoán vị tổng quát (71) có thể được dùng để đổi $x' \mapsto x^\varphi$.

Ví dụ, giả sử $d = 3$ và $x^\varphi = (x_3 x_1 x_1 x_0 x_3 x_7 x_5 x_5)_2$. Khi đó ta có $(c_0, c_1, c_2, c_3, c_4, c_5, c_6, c_7) = (1, 2, 0, 2, 0, 2, 0, 1)$. Sử dụng các mặt nạ $\theta_0 = (00011100)_2$, $\theta_1 = (00001000)_2$, và $\theta_2 = (01100000)_2$, ba phép dịch-$2^k$ vòng quanh bây giờ đưa $x = (x_7 x_6 x_5 x_4 x_3 x_2 x_1 x_0)_2 \mapsto (x_7 x_6 x_5 x_5 x_4 x_3 x_1 x_0)_2 \mapsto (x_7 x_6 x_5 x_5 x_5 x_3 x_1 x_0)_2 \mapsto (x_7 x_3 x_1 x_5 x_5 x_3 x_1 x_0)_2 = x'$. Tiếp theo là một vài phép hoán đổi-$\delta$: $x' \mapsto (x_3 x_7 x_5 x_1 x_3 x_5 x_1 x_0)_2 \mapsto (x_3 x_1 x_5 x_7 x_3 x_5 x_1 x_0)_2 \mapsto (x_3 x_1 x_1 x_0 x_3 x_5 x_5 x_7)_2 \mapsto (x_3 x_1 x_1 x_0 x_3 x_7 x_5 x_5)_2 = x^\varphi$; thế là xong! Tất nhiên bất kỳ ánh xạ 8-bit nào cũng có thể đạt được nhanh hơn bằng cách vét cạn, từng bit một; phương pháp của Chung và Wong trở nên ấn tượng hơn nhiều trong một thanh ghi 256-bit. Ngay cả với các thanh ghi 64-bit của `MMIX`, nó cũng khá tốt, chỉ cần tối đa 96 chu kỳ trong trường hợp xấu nhất.

Để tìm $\theta_0$, ta sử dụng thực tế là $\sum c_l = 2^d$, và ta nhìn vào $\Sigma_{\text{chẵn}} = \sum c_{2l}$ cùng $\Sigma_{\text{lẻ}} = \sum c_{2l+1}$. Nếu $\Sigma_{\text{chẵn}} = \Sigma_{\text{lẻ}} = 2^{d-1}$, ta có thể đặt $\theta_0 = 0$ và bỏ qua phép dịch-1 vòng quanh. Nhưng nếu, chẳng hạn, $\Sigma_{\text{chẵn}} < \Sigma_{\text{lẻ}}$, ta tìm một chỉ số chẵn $l$ với $c_l = 0$. Dịch vòng quanh vào các bit $l, l + 1, \dots, l + t$ (modulo $2^d$) với $t$ nào đó sẽ tạo ra các số đếm mới $(c'_0, \dots, c'_{2^d-1})$ sao cho $\Sigma'_{\text{chẵn}} = \Sigma'_{\text{lẻ}} = 2^{d-1}$; vì vậy $\theta_0 = 2^l + \dots + 2^{(l+t) \bmod 2^d}$. Sau đó ta có thể xử lý các bit ở vị trí chẵn và vị trí lẻ một cách riêng rẽ, sử dụng cùng phương pháp đó, cho đến khi xuống tới các từ con 1-bit. Bài tập 74 có các chi tiết cụ thể.

<!-- [Vol. 4A | Book Page 150 | PDF Page 167] -->
<a id="page-150"></a>

**Làm việc với các trường bị phân mảnh.** Thay vì trích xuất các bit từ nhiều phần khác nhau của một từ và gom chúng lại với nhau, chúng ta thường có thể thao tác trực tiếp trên các bit đó ngay tại vị trí ban đầu của chúng.

Ví dụ, giả sử ta muốn duyệt qua tất cả các tập con của một tập hợp cho trước $U$, trong đó (như thường lệ) tập hợp được chỉ định bởi một mặt nạ $\chi$ sao cho $[k \in U] = (\chi \gg k) \mathbin{\&} 1$. Nếu $x \subseteq \chi$ và $x \ne \chi$, có một cách dễ dàng để tính tập con lớn hơn kế tiếp của $U$ theo thứ tự từ điển, cụ thể là số nguyên nhỏ nhất $x' > x$ sao cho $x' \subseteq \chi$:

$$x' = (x - \chi) \mathbin{\&} \chi. \tag{84}$$

Trong trường hợp đặc biệt khi $x = 0$ và $\chi \ne 0$, chúng ta đã thấy trong (37) rằng công thức này tạo ra bit ngoài cùng bên phải của $\chi$, tương ứng với tập con khác rỗng nhỏ nhất theo thứ tự từ điển của $U$.

Tại sao công thức (84) lại hoạt động? Hãy tưởng tượng cộng thêm 1 vào số $x \mathbin{|} \bar{\chi}$, vốn có các bit 1 ở bất cứ nơi nào $\chi$ bằng 0. Một số nhớ sẽ lan truyền qua các bit 1 đó cho đến khi nó chạm tới vị trí bit ngoài cùng bên phải mà tại đó $x$ có bit 0 và $\chi$ có bit 1; hơn nữa tất cả các bit ở bên phải vị trí đó sẽ trở thành 0. Do đó $x' = ((x \mathbin{|} \bar{\chi}) + 1) \mathbin{\&} \chi$. Nhưng ta có $(x \mathbin{|} \bar{\chi}) + 1 = (x + \bar{\chi}) + 1 = x + (\bar{\chi} + 1) = x - \chi$ khi $x \subseteq \chi$. Điều phải chứng minh.

Lưu ý thêm rằng $x' = 0$ khi và chỉ khi $x = \chi$. Vì vậy chúng ta sẽ biết khi nào mình đã tìm thấy tập con lớn nhất. Bài tập 79 chỉ ra cách quay lui về $x$, khi biết $x'$.

Chúng ta cũng có thể muốn duyệt qua tất cả các phần tử của một *siêu lập phương con* (subcube) — ví dụ, để tìm tất cả các mẫu bit khớp với một đặc tả như $\texttt{*10*1*01}$, bao gồm các ký tự 0, 1, và $\texttt{*}$ (tùy định). Một đặc tả như vậy có thể được biểu diễn bằng các mã dấu sao $a = (a_{n-1}\dots a_0)_2$ và các mã bit $b = (b_{n-1}\dots b_0)_2$, như trong bài tập 7.1.1–30; ví dụ của chúng ta tương ứng với $a = (10010100)_2$, $b = (01001001)_2$. Bài toán liệt kê tất cả các tập con của một tập hợp là trường hợp đặc biệt trong đó $a = \chi$ và $b = 0$. Trong bài toán siêu lập phương con tổng quát hơn, phần tử kế tiếp của một mẫu bit cho trước $x$ là

$$x' = \bigl((x - (a + b)) \mathbin{\&} a\bigr) + b. \tag{85}$$

Giả sử các bit của $z = (z_{n-1}\dots z_0)_2$ đã được khâu lại với nhau từ hai từ con $x = (x_{r-1}\dots x_0)_2$ và $y = (y_{s-1}\dots y_0)_2$, trong đó $r + s = n$, sử dụng một mặt nạ tùy ý $\chi$ có $\nu\chi = s$ để điều khiển việc khâu. Ví dụ, $z = (y_2 x_4 x_3 y_1 x_2 y_0 x_1 x_0)_2$ khi $n = 8$ và $\chi = (10010100)_2$. Ta có thể hình dung $z$ như một "thanh ghi tích lũy phân tán" (scattered accumulator), trong đó các bit ngoại lai $x_i$ ẩn nấp giữa các bit thân thiện $y_j$. Từ góc nhìn này, bài toán tìm các phần tử kế tiếp nhau của một siêu lập phương con về cơ bản là bài toán tính $y + 1$ bên trong một thanh ghi tích lũy phân tán $z$, mà không làm thay đổi giá trị của $x$. Phép toán cừu-và-dê (81) sẽ gỡ rối $x$ và $y$; nhưng nó tốn kém, và (85) chỉ ra rằng ta có thể giải quyết bài toán mà không cần đến nó. Trên thực tế, ta có thể tính $y + y'$ khi $y' = (y'_{s-1}\dots y'_0)_2$ là giá trị *bất kỳ* bên trong một thanh ghi tích lũy phân tán $z'$, nếu cả $y$ và $y'$ đều xuất hiện tại các vị trí được chỉ định bởi $\chi$: Hãy xét $t = z \mathbin{\&} \chi$ và $t' = z' \mathbin{\&} \chi$. Nếu ta lập tổng $(t \mathbin{|} \bar{\chi}) + t'$, tất cả các số nhớ xảy ra trong phép cộng thông thường $y + y'$ sẽ lan truyền qua các khối bit 1 trong $\bar{\chi}$, hệt như thể các bit phân tán đó nằm kề nhau. Do đó

$$\bigl((z \mathbin{\&} \chi) + (z' \mathbin{|} \bar{\chi})\bigr) \mathbin{\&} \chi \tag{86}$$

là tổng của $y$ và $y'$, modulo $2^s$, được phân tán theo mặt nạ $\chi$.

<!-- [Vol. 4A | Book Page 151 | PDF Page 168] -->
<a id="page-151"></a>

**Tinh chỉnh nhiều byte cùng một lúc.** Thay vì tập trung vào dữ liệu trong một trường bên trong một từ, chúng ta thường muốn xử lý đồng thời hai hoặc nhiều từ con, thực hiện các tính toán trên từng từ con đó một cách song song. Ví dụ, nhiều ứng dụng cần xử lý các dãy byte dài, và ta có thể tăng tốc bằng cách tác động lên tám byte cùng một lúc; ta nên tận dụng hết cả 64 bit mà máy tính cung cấp. Các kỹ thuật đa byte tổng quát đã được giới thiệu bởi Leslie Lamport trong *CACM* **18** (1975), 471–475, và sau đó được mở rộng bởi nhiều lập trình viên.

Trước hết giả sử rằng chúng ta chỉ đơn giản muốn lấy hai dãy byte và tìm tổng của chúng, coi chúng như tọa độ của các vectơ, thực hiện số học modulo 256 trong mỗi byte. Nói một cách đại số, ta được cho hai vectơ 8-byte $x = (x_7\dots x_1 x_0)_{256}$ và $y = (y_7\dots y_1 y_0)_{256}$; ta muốn tính $z = (z_7\dots z_1 z_0)_{256}$, trong đó $z_j = (x_j + y_j) \bmod 256$ với $0 \le j < 8$. Phép cộng thông thường của $x$ với $y$ không hoàn toàn hoạt động được, bởi vì ta cần ngăn các số nhớ lan truyền giữa các byte. Vì vậy ta trích xuất các bit bậc cao và xử lý chúng riêng rẽ:

$$\begin{aligned}
z &\leftarrow (x \oplus y) \mathbin{\&} h, \qquad \text{trong đó } h = {^\#\texttt{8080808080808080}}; \\
z &\leftarrow \bigl((x \mathbin{\&} \bar{h}) + (y \mathbin{\&} \bar{h})\bigr) \oplus z.
\end{aligned} \tag{87}$$

Tổng thời gian để `MMIX` thực hiện việc này là $6\upsilon$, cộng thêm $3\mu + 3\upsilon$ nếu ta tính cả thời gian để nạp $x$, nạp $y$, và lưu $z$. Ngược lại, tám phép cộng một-byte (`LDBU`, `LDBU`, `ADDU`, và `STBU`, lặp lại tám lần) sẽ tốn $8 \times (3\mu + 4\upsilon) = 24\mu + 32\upsilon$. Phép *trừ* song song các byte cũng dễ dàng như vậy (xem bài tập 88).

Chúng ta cũng có thể tính *trung bình cộng* theo từng byte, với $z_j = \lfloor (x_j + y_j)/2 \rfloor$ cho mỗi $j$:

$$\begin{aligned}
z &\leftarrow \bigl((x \oplus y) \mathbin{\&} \bar{l}\bigr) \gg 1, \qquad \text{trong đó } l = {^\#\texttt{0101010101010101}}; \\
z &\leftarrow (x \mathbin{\&} y) + z.
\end{aligned} \tag{88}$$

Mẹo thanh lịch này, được đề xuất bởi H. G. Dietz, dựa trên công thức nổi tiếng

$$x + y = (x \oplus y) + \bigl((x \mathbin{\&} y) \ll 1\bigr) \tag{89}$$

cho phép cộng cơ số 2. (Ta có thể cài đặt (88) bằng bốn lệnh `MMIX`, chứ không phải năm, bởi vì một phép toán `MOR` duy nhất sẽ đổi $x \oplus y$ thành $((x \oplus y) \mathbin{\&} \bar{l}) \gg 1$.)

Các bài tập 88–93 và 100–104 phát triển những ý tưởng này xa hơn nữa, chỉ ra cách thực hiện số học cơ số hỗn hợp, cũng như những việc như cộng và trừ các vectơ mà các thành phần của chúng được xử lý modulo $m$ khi $m$ không nhất thiết là một lũy thừa của 2.

Về bản chất, chúng ta có thể coi các bit, các byte, hoặc các trường con khác của một thanh ghi như thể chúng là các phần tử của một mảng gồm các bộ vi xử lý độc lập, hoạt động độc lập trên các bài toán con của riêng chúng nhưng được đồng bộ hóa chặt chẽ, và giao tiếp với nhau thông qua các lệnh dịch và các bit nhớ. Các nhà thiết kế máy tính trong nhiều năm đã quan tâm đến việc phát triển các bộ xử lý song song với kiến trúc gọi là SIMD, cụ thể là "Một luồng lệnh với Nhiều luồng dữ liệu" (Single Instruction stream with Multiple Data streams); xem, chẳng hạn, S. H. Unger, *Proc. IRE* **46** (1958), 1744–1750. Sự phổ biến ngày càng tăng của các thanh ghi 64-bit có nghĩa là các lập trình viên của các máy tính tuần tự thông thường giờ đây đã có thể nếm trải hương vị của xử lý SIMD. Thật vậy, các tính toán như (87), (88), và (89) được gọi là các phương pháp SWAR — "SIMD Bên trong Một Thanh ghi" (SIMD Within A Register), một cái tên do R. J. Fisher và H. G. Dietz đặt ra [xem *Lecture Notes in Computer Science* **1656** (1999), 290–305]. Xem thêm R. B. Lee, *IEEE Micro* **16**, 4 (August 1996), 51–59.

<!-- [Vol. 4A | Book Page 152 | PDF Page 169] -->
<a id="page-152"></a>

Tất nhiên các byte thường chứa dữ liệu chữ cái cũng như các con số, và một trong những tác vụ lập trình phổ biến nhất là tìm kiếm dọc theo một xâu ký tự dài nhằm tìm ra lần xuất hiện đầu tiên của một giá trị byte cụ thể nào đó. Ví dụ, các xâu thường được biểu diễn dưới dạng một dãy các byte khác không được kết thúc bằng byte 0. Để định vị điểm kết thúc của một xâu một cách nhanh chóng, ta cần một cách nhanh để xác định xem liệu tất cả tám byte của một từ cho trước $x$ có đều khác không hay không (bởi vì chúng thường như vậy). Một số lời giải khá tốt cho bài toán này đã được tìm ra bởi Lamport và những người khác; nhưng Alan Mycroft đã khám phá ra vào năm 1987 rằng thực ra chỉ cần *ba* lệnh là đủ:

$$t \leftarrow h \mathbin{\&} (x - l) \mathbin{\&} \bar{x}, \tag{90}$$

trong đó $h$ và $l$ xuất hiện trong (87) và (88). Nếu mỗi byte $x_j$ đều khác không, $t$ sẽ bằng không; vì $(x_j - 1) \mathbin{\&} \bar{x}_j$ sẽ bằng $2^{\rho x_j} - 1$, vốn luôn nhỏ hơn ${^\#\texttt{80}} = 2^7$. Nhưng nếu $x_j = 0$, trong khi các láng giềng bên phải của nó $x_{j-1}, \dots, x_0$ (nếu có) đều khác không, phép trừ $x - l$ sẽ tạo ra ${^\#\texttt{ff}}$ ở byte $j$, và $t$ sẽ khác không. Trên thực tế, $\rho t$ sẽ bằng $8j + 7$.

*Thận trọng:* Mặc dù phép tính trong (90) chỉ ra chính xác byte bằng không *ngoài cùng bên phải* của $x$, ta không thể suy ra vị trí của byte bằng không *ngoài cùng bên trái* chỉ từ giá trị của $t$. (Xem bài tập 94.) Về phương diện này, quy ước little-endian tỏ ra đáng ưa chuộng hơn so với hành vi big-endian tương ứng. Một ứng dụng cần định vị byte bằng không ngoài cùng bên trái có thể dùng (90) để nhảy nhanh qua các từ khác không, nhưng sau đó nó phải quay về một phương pháp chậm hơn khi cuộc tìm kiếm đã được thu hẹp xuống còn tám ứng viên cuối cùng. Công thức 4 phép toán sau đây tạo ra một giá trị kiểm tra hoàn toàn chính xác $t = (t_7\dots t_1 t_0)_{256}$, trong đó $t_j = 128[x_j = 0]$ với mỗi $j$:

$$t \leftarrow h \mathbin{\&} {\sim}\bigl(x \mathbin{|} ((x \mathbin{|} h) - l)\bigr). \tag{91}$$

Byte bằng không ngoài cùng bên trái của $x$ lúc này là $x_j$, trong đó $\lambda t = 8j + 7$.

Nhân tiện, lệnh `MMIX` đơn lẻ '`BDIF t,l,x`' giải quyết bài toán tìm byte bằng không ngay lập tức bằng cách đặt mỗi byte $t_j$ của $t$ thành $[x_j = 0]$, bởi vì $1 \mathbin{\dot{-}} x = [x = 0]$. Nhưng ở đây chúng ta chủ yếu quan tâm đến các kỹ thuật mang tính phổ quát cao không phụ thuộc vào phần cứng đặc biệt; các tính năng đặc biệt của `MMIX` sẽ được thảo luận sau.

Bây giờ khi đã biết một cách nhanh chóng để tìm số 0 đầu tiên, chúng ta có thể dùng cùng những ý tưởng đó để tìm kiếm *bất kỳ* giá trị byte mong muốn nào. Ví dụ, để kiểm tra xem có byte nào của $x$ là ký tự xuống dòng (${^\#\texttt{a}}$) hay không, ta chỉ việc tìm một byte bằng không trong $x \oplus {^\#\texttt{0a0a0a0a0a0a0a0a}}$.

Và những kỹ thuật này cũng mở ra nhiều cánh cửa khác. Giả sử, chẳng hạn, chúng ta muốn tính $z = (z_7\dots z_1 z_0)_{256}$ từ $x$ và $y$, trong đó $z_j = x_j$ khi $x_j = y_j$ nhưng $z_j = \texttt{'*'}$ khi $x_j \ne y_j$. (Do đó nếu $x = \texttt{"beaching"}$ và $y = \texttt{"belching"}$, ta cần đặt $z \leftarrow \texttt{"be*ching"}$.) Việc này rất dễ:

$$\begin{aligned}
t &\leftarrow h \mathbin{\&} \bigl((x \oplus y) \mathbin{|} (((x \oplus y) \mathbin{|} h) - l)\bigr); \\
m &\leftarrow (t \ll 1) - (t \gg 7); \\
z &\leftarrow x \oplus \bigl((x \oplus \texttt{"********"}) \mathbin{\&} m\bigr).
\end{aligned} \tag{92}$$

Bước đầu tiên sử dụng một biến thể của (91) để gắn cờ các bit bậc cao trong mỗi byte mà tại đó $x_j \ne y_j$. Bước tiếp theo tạo ra một mặt nạ để làm nổi bật các byte đó: ${^\#\texttt{00}}$ nếu $x_j = y_j$, ngược lại là ${^\#\texttt{ff}}$. Và bước cuối cùng, vốn cũng có thể được viết là $z \leftarrow (x \mathbin{\&} \overline{m}) \mathbin{|} (\texttt{"********"} \mathbin{\&} m)$, đặt $z_j \leftarrow x_j$ hoặc $z_j \leftarrow \texttt{'*'}$, tùy thuộc vào mặt nạ.

<!-- [Vol. 4A | Book Page 153 | PDF Page 170] -->
<a id="page-153"></a>

Các phép toán (90) và (91) ban đầu được thiết kế làm các phép kiểm tra cho các byte bằng không; nhưng khi nhìn kỹ hơn, ta thấy rằng sẽ khôn ngoan hơn nếu coi chúng là các phép kiểm tra cho các byte nhỏ hơn 1. Thật vậy, nếu ta thay $l$ bằng $c \cdot l = (cccccccc)_{256}$ trong một trong hai công thức, trong đó $c$ là bất kỳ hằng số dương nào $\le 128$, ta có thể dùng (90) hoặc (91) để xem liệu $x$ có chứa bất kỳ byte nào nhỏ hơn $c$ hay không. Hơn nữa, các giá trị so sánh $c$ không nhất thiết phải giống nhau ở mọi vị trí byte; và chỉ cần tốn thêm chút ít công sức, ta cũng có thể thực hiện so sánh theo từng byte trong các trường hợp $c > 128$. Đây là một công thức 8 bước đặt $t_j \leftarrow 128[x_j < y_j]$ cho mỗi vị trí byte $j$ trong từ kiểm tra $t$:

$$t \leftarrow h \mathbin{\&} {\sim}\langle x \bar{y} z \rangle, \qquad \text{trong đó } z = (x \mathbin{|} h) - (y \mathbin{\&} \bar{h}). \tag{93}$$

(Xem bài tập 96.) Phép toán trung vị trong công thức tổng quát này thường có thể được rút gọn; ví dụ, (93) rút gọn về (91) khi $y = l$, bởi vì $\langle x (-1) z \rangle = x \mathbin{|} z$.

Một khi đã tìm thấy $t$ khác không trong (90) hoặc (91) hoặc (93), chúng ta có thể muốn tính $\rho t$ hoặc $\lambda t$ để tìm ra chỉ số $j$ của byte ngoài cùng bên phải hoặc ngoài cùng bên trái đã được gắn cờ. Bài toán tính $\rho$ hoặc $\lambda$ lúc này đơn giản hơn trước, vì $t$ chỉ có thể nhận 256 giá trị khác nhau. Thật vậy, phép toán

$$j \leftarrow \mathit{table}\bigl[((a \cdot t) \bmod 2^{64}) \gg 56\bigr], \quad \text{trong đó } a = \frac{2^{56} - 1}{2^7 - 1}, \tag{94}$$

giờ đây là đủ để tính $j$, khi được cho một bảng 256-byte thích hợp. Và phép nhân ở đây thường có thể được thực hiện nhanh hơn bằng cách làm ba phép dịch-và-cộng, "$t \leftarrow t + (t \ll 7)$, $t \leftarrow t + (t \ll 14)$, $t \leftarrow t + (t \ll 28)$," để thay thế.

**Tính toán từ rộng (Broadword computing).** Đến nay chúng ta đã thấy hơn một tá cách mà qua đó các phép toán thao tác bit của máy tính có thể tạo ra những kết quả đáng kinh ngạc ở tốc độ cao, và các bài tập bên dưới còn chứa nhiều điều bất ngờ như vậy hơn nữa.

Elwyn Berlekamp từng nhận xét rằng các vi mạch máy tính chứa $N$ mạch lật (flip-flop) tiếp tục được chế tạo với các giá trị $N$ ngày càng lớn hơn, thế nhưng trong thực tế chỉ có $O(\log N)$ các linh kiện đó là đang lật qua lật lại tại bất kỳ thời điểm cho trước nào. Hiệu quả đáng kinh ngạc của các phép toán thao tác bit gợi ý rằng máy tính trong tương lai có thể tận dụng tiềm năng chưa được khai thác này bằng cách có các đơn vị bộ nhớ tăng cường có khả năng thực hiện các tính toán $n$-bit hiệu quả cho các giá trị $n$ khá lớn. Để chuẩn bị cho ngày đó, chúng ta nên có một cái tên hay cho khái niệm thao tác trên "các từ rộng". Lyle Ramshaw đã gợi ý thuật ngữ dễ chịu *từ rộng* (broadword), để ta có thể nói về các đại lượng $n$-bit như là các từ rộng có độ rộng $n$.

Nhiều phương pháp mà chúng ta đã thảo luận có bản chất *2-adic*, theo nghĩa là chúng hoạt động chính xác với các số nhị phân có độ chính xác tùy ý (thậm chí vô hạn). Ví dụ, phép toán $x \mathbin{\&} {-x}$ luôn trích xuất $2^{\rho x}$, bit 1 có trọng số nhỏ nhất của bất kỳ số nguyên 2-adic khác không $x$ nào. Nhưng các phương pháp khác lại mang bản chất từ rộng cố hữu, chẳng hạn như các phương pháp sử dụng $O(d)$ bước để thực hiện phép cộng ngang hoặc hoán vị bit của các từ $2^d$-bit. Tính toán từ rộng là nghệ thuật xử lý các từ $n$-bit, khi $n$ là một tham số không quá nhỏ.

Một số thuật toán từ rộng chỉ có ý nghĩa lý thuyết, bởi vì chúng chỉ hiệu quả theo nghĩa tiệm cận khi $n$ vượt quá kích thước của vũ trụ. Nhưng những thuật toán khác lại cực kỳ thực tế ngay cả khi $n = 64$. Và nhìn chung, tư duy từ rộng thường gợi mở ra những kỹ thuật tốt.

<!-- [Vol. 4A | Book Page 154 | PDF Page 171] -->
<a id="page-154"></a>

Một sự thật hấp-dẫn-nhưng-phi-thực-tế về các phép toán từ rộng là khám phá của M. L. Fredman và D. E. Willard rằng chỉ cần $O(1)$ bước từ rộng là đủ để tính giá trị hàm $\lambda x = \lfloor \lg x \rfloor$ cho bất kỳ số $n$-bit khác không $x$ nào, bất kể $n$ lớn đến đâu. Đây là sơ đồ đáng chú ý của họ, khi $n = g^2$ và $g$ là một lũy thừa của 2:

$$\begin{aligned}
t_1 &\leftarrow h \mathbin{\&} \bigl(x \mathbin{|} ((x \mathbin{|} h) - l)\bigr), \quad \text{trong đó } h = 2^{g-1}l \text{ và } l = (2^n - 1)/(2^g - 1); \\
y &\leftarrow \bigl(((a \cdot t_1) \bmod 2^n) \gg (n - g)\bigr) \cdot l, \quad \text{trong đó } a = (2^{n-g} - 1)/(2^{g-1} - 1); \\
t_2 &\leftarrow h \mathbin{\&} \bigl(y \mathbin{|} ((y \mathbin{|} h) - b)\bigr), \quad \text{trong đó } b = (2^{n+g} - 1)/(2^{g+1} - 1); \\
m &\leftarrow (t_2 \ll 1) - (t_2 \gg (g - 1)), \;\; m \leftarrow m \oplus (m \gg g); \\
z &\leftarrow \bigl(((l \cdot (x \mathbin{\&} m)) \bmod 2^n) \gg (n - g)\bigr) \cdot l; \\
t_3 &\leftarrow h \mathbin{\&} \bigl(z \mathbin{|} ((z \mathbin{|} h) - b)\bigr); \\
\lambda &\leftarrow \Bigl(\bigl(l \cdot \bigl((t_2 \gg (2g - \lg g - 1)) + (t_3 \gg (2g - 1))\bigr)\bigr) \bmod 2^n\Bigr) \gg (n - g).
\end{aligned} \tag{95}$$

(Xem bài tập 106.) Phương pháp này không thực tế bởi vì năm trong số 29 bước này là các phép nhân, nên chúng không thực sự là các phép toán "thao tác bit". Trên thực tế, lát nữa chúng ta sẽ chứng minh rằng phép nhân với một hằng số đòi hỏi ít nhất $\Omega(\log n)$ bước thao tác bit.

Một cách không dùng phép nhân để tìm $\lambda x$, chỉ với $O(\log \log n)$ phép toán từ rộng thao tác bit, đã được khám phá vào năm 1997 bởi Gerth Brodal, người có phương pháp thậm chí còn đáng chú ý hơn cả (95). Nó dựa trên một công thức tương tự như (49),

$$\lambda x = \bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_0)\bigr] + 2\bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_1)\bigr] + 4\bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_2)\bigr] + \cdots, \tag{96}$$

và thực tế là hệ thức $\lambda x = \lambda y$ dễ dàng được kiểm tra (xem (58)):

**Thuật toán B** (*Logarit nhị phân*). Thuật toán này sử dụng các phép toán $n$-bit để tính $\lambda x = \lfloor \lg x \rfloor$, giả sử rằng $0 < x < 2^n$ và $n = d \cdot 2^d$.
- **B1.** [Thu nhỏ tỷ lệ.] Đặt $\lambda \leftarrow 0$. Sau đó đặt $\lambda \leftarrow \lambda + 2^k$ và $x \leftarrow x \gg 2^k$ nếu $x \ge 2^{2^k}$, với $k = \lceil \lg n \rceil - 1, \lceil \lg n \rceil - 2, \dots, d$.
- **B2.** [Nhân bản.] (Tại thời điểm này $0 < x < 2^{2^d}$; công việc còn lại là tăng $\lambda$ thêm $\lfloor \lg x \rfloor$. Ta sẽ thay $x$ bằng $d$ bản sao của chính nó, trong các trường $2^d$-bit.) Đặt $x \leftarrow x \mathbin{|} (x \ll 2^{d+k})$ với $0 \le k < \lceil \lg d \rceil$.
- **B3.** [Thay đổi các bit dẫn đầu.] Đặt $y \leftarrow x \mathbin{\&} {\sim}(\mu_{d,d-1}\dots \mu_{d,1}\mu_{d,0})_{2^{2^d}}$. (Xem (48).)
- **B4.** [So sánh tất cả các trường.] Đặt $t \leftarrow h \mathbin{\&} \bigl(y \mathbin{|} ((y \mathbin{|} h) - (x \oplus y))\bigr)$, trong đó $h = (2^{2^d-1}\dots 2^{2^d-1} 2^{2^d-1})_{2^{2^d}}$.
- **B5.** [Nén các bit.] Đặt $t \leftarrow \bigl(t + (t \ll (2^{d+k} - 2^k))\bigr) \bmod 2^n$ với $0 \le k < \lceil \lg d \rceil$.
- **B6.** [Hoàn tất.] Cuối cùng, đặt $\lambda \leftarrow \lambda + (t \gg (n - d))$. $\blacksquare$

Thuật toán này gần như có thể cạnh tranh được với (56) khi $n = 64$ (xem bài tập 107).

Một thuật toán từ rộng hiệu quả đến ngạc nhiên khác đã được khám phá vào năm 2006 bởi M. S. Paterson và tác giả, khi xét bài toán xác định tất cả các lần xuất hiện của mẫu $01^r$ trong một xâu nhị phân $n$-bit cho trước. Bài toán này, vốn liên quan đến việc tìm $r$ khối trống liên tiếp khi cấp phát bộ nhớ, tương đương với việc tính

$$q = \bar{x} \mathbin{\&} (x \ll 1) \mathbin{\&} (x \ll 2) \mathbin{\&} (x \ll 3) \mathbin{\&} \cdots \mathbin{\&} (x \ll r) \tag{97}$$

<!-- [Vol. 4A | Book Page 155 | PDF Page 172] -->
<a id="page-155"></a>

khi $x = (x_{n-1}\dots x_1 x_0)_2$ được cho trước. Ví dụ, khi $n = 16$, $r = 3$, và $x = (1110111101100111)_2$, ta có $q = (0001000000001000)_2$. Theo trực giác, người ta có thể kỳ vọng rằng sẽ cần đến $\Omega(\log r)$ phép toán thao tác bit. Nhưng trên thực tế phép tính 20 bước sau đây hoàn thành công việc cho mọi $n > r > 0$: Đặt $s = \lceil r/2 \rceil$, $l = \sum_{k \ge 0} 2^{ks} \bmod 2^n$, $h = (2^{s-1}l) \bmod 2^n$, và $a = (\sum_{k \ge 0} (-1)^{k+1} 2^{2ks}) \bmod 2^n$.

$$\begin{aligned}
y &\leftarrow h \mathbin{\&} x \mathbin{\&} ((x \mathbin{\&} \bar{h}) + l); \\
t &\leftarrow (x + y) \mathbin{\&} \bar{x} \mathbin{\&} {-2^r}; \\
u &\leftarrow t \mathbin{\&} a, \;\; v \leftarrow t \mathbin{\&} \bar{a}; \\
m &\leftarrow (u - (u \gg r)) \mathbin{|} (v - (v \gg r)); \\
q &\leftarrow t \mathbin{\&} \bigl((x \mathbin{\&} m) + ((t \gg r) \mathbin{\&} {\sim}(m \ll 1))\bigr).
\end{aligned} \tag{98}$$

Bài tập 111 giải thích tại sao những bước tính toán khéo léo này lại hợp lệ. Phương pháp này có rất ít hoặc không có giá trị thực tiễn; có một cách dễ dàng để tính (97) trong $2\lfloor \lg r \rfloor + 2$ bước, vì vậy (98) không có lợi thế cho đến khi $r > 512$. Nhưng (98) là một minh chứng khác cho sức mạnh bất ngờ của các phương pháp từ rộng.

**\*Các cận dưới.** Thật vậy, sự tồn tại của quá nhiều mẹo và kỹ thuật khiến ta tự nhiên tự hỏi liệu có phải chúng ta mới chỉ chạm tới bề nổi hay không. Liệu còn có nhiều phương pháp nhanh đến khó tin hơn nữa vẫn đang chờ được khám phá? Một vài kết quả lý thuyết đã được biết đến mà nhờ đó ta có thể suy ra những giới hạn nhất định về những gì có thể làm được, mặc dù những nghiên cứu như vậy vẫn còn đang ở giai đoạn trứng nước.

Hãy nói rằng một *dây chuyền 2-adic* (2-adic chain) là một dãy $(x_0, x_1, \dots, x_r)$ gồm các số nguyên 2-adic trong đó mỗi phần tử $x_i$ với $i > 0$ thu được từ các phần tử đi trước nó thông qua thao tác bit. Chính xác hơn, chúng ta muốn các bước của dây chuyền được xác định bởi các phép toán hai ngôi

$$x_i = x_{j(i)} \mathbin{\circ_i} x_{k(i)} \quad \text{hoặc} \quad c_i \mathbin{\circ_i} x_{k(i)} \quad \text{hoặc} \quad x_{j(i)} \mathbin{\circ_i} c_i, \tag{99}$$

trong đó mỗi $\circ_i$ là một trong các toán tử $\{+, -, \&, |, \oplus, \equiv, \subset, \supset, \overline{\subset}, \overline{\supset}, \overline{\land}, \overline{\lor}, \ll, \gg\}$ và mỗi $c_i$ là một hằng số. Hơn nữa, khi toán tử $\circ_i$ là phép dịch trái hoặc dịch phải, lượng dịch phải là một hằng số nguyên dương; các phép toán như $x_{j(i)} \ll x_{k(i)}$ hoặc $c_i \gg x_{k(i)}$ *không* được phép. (Nếu không có hạn chế sau này, chúng ta sẽ không thể suy ra các cận dưới có ý nghĩa, bởi vì *mọi* hàm nhận giá trị 0–1 của một số nguyên không âm $x$ đều sẽ tính được trong hai bước dưới dạng "$(c \gg x) \mathbin{\&} 1$" với hằng số $c$ nào đó.)

Tương tự, một *dây chuyền từ rộng* (broadword chain) có độ rộng $n$, còn gọi là dây chuyền từ rộng $n$-bit, là một dãy $(x_0, x_1, \dots, x_r)$ gồm các số $n$-bit tuân theo về cơ bản cùng các hạn chế đó, trong đó $n$ là một tham số và tất cả các phép toán được thực hiện modulo $2^n$. Các dây chuyền từ rộng hoạt động giống như các dây chuyền 2-adic theo nhiều cách, nhưng những khác biệt tinh tế có thể nảy sinh do sự mất mát thông tin xảy ra ở phía bên trái của các phép tính $n$-bit (xem bài tập 113).

Cả hai loại dây chuyền đều tính một hàm $f(x) = x_r$ khi ta khởi đầu chúng với một giá trị cho trước $x = x_0$. Bài tập 114 chỉ ra rằng một dây chuyền từ rộng $mn$-bit có khả năng thực hiện $m$ phép tính giá trị về cơ bản là đồng thời của bất kỳ hàm nào tính được bằng một dây chuyền $n$-bit. Mục tiêu của chúng ta là nghiên cứu các dây chuyền *ngắn nhất* có khả năng tính giá trị một hàm cho trước $f$.

<!-- [Vol. 4A | Book Page 156 | PDF Page 173] -->
<a id="page-156"></a>

Bất kỳ dây chuyền 2-adic hoặc dây chuyền từ rộng $(x_0, x_1, \dots, x_r)$ nào cũng có một dãy các "tập dịch" (shift sets) $(S_0, S_1, \dots, S_r)$ và "các cận" (bounds) $(B_0, B_1, \dots, B_r)$, được định nghĩa như sau: Bắt đầu với $S_0 = \{0\}$ và $B_0 = 1$; sau đó với $i \ge 1$, đặt

$$S_i = \begin{cases}
S_{j(i)} \cup S_{k(i)}, \\
S_{k(i)}, \\
S_{j(i)}, \\
S_{j(i)} + c_i, \\
S_{j(i)} - c_i,
\end{cases} \quad \text{và} \quad B_i = \begin{cases}
M_i B_{j(i)} B_{k(i)}, & \text{nếu } x_i = x_{j(i)} \mathbin{\circ_i} x_{k(i)}, \\
M_i B_{k(i)}, & \text{nếu } x_i = c_i \mathbin{\circ_i} x_{k(i)}, \\
M_i B_{j(i)}, & \text{nếu } x_i = x_{j(i)} \mathbin{\circ_i} c_i, \\
B_{j(i)}, & \text{nếu } x_i = x_{j(i)} \gg c_i, \\
B_{j(i)}, & \text{nếu } x_i = x_{j(i)} \ll c_i,
\end{cases} \tag{100}$$

trong đó $M_i = 2$ nếu $\circ_i \in \{+, -\}$ và $M_i = 1$ trong trường hợp ngược lại, và các công thức này giả định rằng $\circ_i \notin \{\ll, \gg\}$. Ví dụ, hãy xét dây chuyền 7 bước sau đây:

$$\begin{array}{lcc}
\multicolumn{1}{c}{x_i} & S_i & B_i \\[2pt]
x_0 = x & \{0\} & 1 \\
x_1 = x_0 \mathbin{\&} -2 & \{0\} & 1 \\
x_2 = x_1 + 2 & \{0\} & 2 \\
x_3 = x_2 \gg 1 & \{1\} & 2 \\
x_4 = x_2 + x_3 & \{0, 1\} & 8 \\
x_5 = x_4 \gg 4 & \{4, 5\} & 8 \\
x_6 = x_4 + x_5 & \{0, 1, 4, 5\} & 128 \\
x_7 = x_6 \gg 4 & \{4, 5, 8, 9\} & 128
\end{array} \tag{101}$$

(Chúng ta đã bắt gặp dây chuyền này trong bài tập 4.4–9, nơi đã chứng minh rằng các phép toán này sẽ cho kết quả $x_7 = \lfloor x/10 \rfloor$ với $0 \le x < 160$ khi được thực hiện bằng số học 8-bit.)

Để bắt đầu một lý thuyết về các cận dưới, trước hết hãy lưu ý rằng các bit bậc cao của $x = x_0$ không thể ảnh hưởng đến bất kỳ bit bậc thấp nào trừ khi chúng ta dịch chúng sang phải.

**Bổ đề A.** *Cho một dây chuyền 2-adic hoặc dây chuyền từ rộng, giả sử biểu diễn nhị phân của $x_i$ là $(\dots x_{i2} x_{i1} x_{i0})_2$. Khi đó bit $x_{ip}$ chỉ có thể phụ thuộc vào bit $x_{0q}$ nếu $q \le p + \max S_i$.*

*Chứng minh.* Bằng quy nạp theo $i$, trên thực tế ta có thể chỉ ra rằng, nếu $B_i = 1$, bit $x_{ip}$ chỉ có thể phụ thuộc vào bit $x_{0q}$ nếu $q - p \in S_i$. Phép cộng và phép trừ, vốn buộc $B_i > 1$, cho phép bất kỳ bit cụ thể nào của các toán hạng của chúng làm ảnh hưởng đến tất cả các bit nằm ở bên trái trong tổng hoặc hiệu, nhưng không ảnh hưởng đến các bit nằm ở bên phải. $\blacksquare$

**Hệ quả I.** *Hàm $x \mathbin{\dot{-}} 1$ không thể được tính bởi một dây chuyền 2-adic, và bất kỳ hàm nào có ít nhất một bit của $f(x)$ phụ thuộc vào một số lượng không bị chặn các bit của $x$ cũng vậy.* $\blacksquare$

**Hệ quả W.** *Một hàm $n$-bit $f(x)$ có thể được tính bởi một dây chuyền từ rộng $n$-bit không dùng phép dịch khi và chỉ khi $x \equiv y$ (modulo $2^p$) kéo theo $f(x) \equiv f(y)$ (modulo $2^p$) với $0 \le p < n$.*

*Chứng minh.* Nếu không có các phép dịch thì ta có $S_i = \{0\}$ với mọi $i$. Do đó bit $x_{rp}$ không thể phụ thuộc vào bit $x_{0q}$ trừ khi $q \le p$. Nói cách khác ta phải có $x_r \equiv y_r$ (modulo $2^p$) bất cứ khi nào $x_0 \equiv y_0$ (modulo $2^p$).

Ngược lại, tất cả các hàm như vậy đều đạt được bằng một dây chuyền đủ dài. Bài tập 119 đưa ra các dây chuyền $n$-bit không dùng phép dịch cho các hàm

$$f_{py}(x) = 2^p [x \bmod 2^{p+1} = y], \qquad \text{khi } 0 \le p < n \text{ và } 0 \le y < 2^{p+1}, \tag{102}$$

<!-- [Vol. 4A | Book Page 157 | PDF Page 174] -->
<a id="page-157"></a>

mà từ đó tất cả các hàm liên quan đều phát sinh thông qua phép cộng. [H. S. Warren, Jr., đã tổng quát hóa kết quả này cho các hàm $m$ biến trong *CACM* **20** (1977), 439–441.] $\blacksquare$

Các tập dịch $S_i$ và các cận $B_i$ quan trọng chủ yếu là nhờ một bổ đề cơ bản vốn là công cụ chính của chúng ta để chứng minh các cận dưới:

**Bổ đề B.** *Đặt $X_{pqr} = \{x_r \mathbin{\&} \lfloor 2^p - 2^q \rfloor \mid x_0 \in V_{pqr}\}$ trong một dây chuyền từ rộng $n$-bit, trong đó*

$$V_{pqr} = \bigl\{x \;\big|\; x \mathbin{\&} \lfloor 2^{p+s} - 2^{q+s} \rfloor = 0 \text{ với mọi } s \in S_r\bigr\} \tag{103}$$

*và $p > q$. Khi đó $|X_{pqr}| \le B_r$.* (Ở đây $p$ và $q$ là các số nguyên, có thể âm.)

Bổ đề này phát biểu rằng có tối đa $B_r$ mẫu bit khác nhau $x_{r(p-1)}\dots x_{rq}$ có thể xuất hiện bên trong $f(x)$, khi các khoảng bit nhất định trong $x$ bị ràng buộc phải bằng không.

*Chứng minh.* Kết quả chắc chắn đúng khi $r = 0$. Ngược lại nếu, chẳng hạn, $x_r = x_j + x_k$, ta biết theo quy nạp rằng $|X_{pqj}| \le B_j$ và $|X_{pqk}| \le B_k$. Hơn nữa $V_{pqr} = V_{pqj} \cap V_{pqk}$, vì $S_r = S_j \cup S_k$. Do đó có tối đa $B_j B_k$ khả năng cho $(x_j + x_k) \mathbin{\&} \lfloor 2^p - 2^q \rfloor$ nảy sinh khi không có số nhớ đi vào vị trí $q$, và tối đa $B_j B_k$ khả năng khi có số nhớ, tạo thành tổng cộng tối đa $B_r = 2 B_j B_k$ khả năng tất cả. Bài tập 122 xét các trường hợp còn lại. $\blacksquare$

Bây giờ chúng ta có thể chứng minh rằng hàm thước kẻ cần $\Omega(\log \log n)$ bước.

**Định lý R.** *Nếu $n = d \cdot 2^d$, mọi dây chuyền từ rộng $n$-bit tính $\rho x$ với $0 < x < 2^n$ đều có nhiều hơn $\lg d$ bước không phải là phép dịch.*

*Chứng minh.* Nếu có $l$ bước không phải phép dịch, ta có $|S_r| \le 2^l$ và $B_r \le 2^{2^l - 1}$. Áp dụng Bổ đề B với $p = d$ và $q = 0$, và giả sử $|X_{d0r}| = 2^d - t$. Khi đó có $t$ giá trị của $k < 2^d$ sao cho

$$\bigl\{2^k, 2^{k+2^d}, 2^{k+2\cdot 2^d}, \dots, 2^{k+(d-1)2^d}\bigr\} \nsubseteq V_{d0r}.$$

Nhưng $V_{d0r}$ loại trừ tối đa $2^l d$ trong số $n$ lũy thừa có thể có của 2; vì vậy $t \le 2^l$.

Nếu $l \le \lg d$, Bổ đề B cho ta biết rằng $2^d - t \le B_r \le 2^{d-1}$; suy ra $2^{d-1} \le t \le 2^l \le d$. Nhưng điều này là không thể trừ khi $d \le 2$, mà khi đó định lý hiển nhiên đúng. $\blacksquare$

Cùng phép chứng minh đó cũng hoạt động cho hàm logarit nhị phân:

**Hệ quả L.** *Nếu $n = d \cdot 2^d > 2$, mọi dây chuyền từ rộng $n$-bit tính $\lambda x$ với $0 < x < 2^n$ đều có nhiều hơn $\lg d$ bước không phải là phép dịch.* $\blacksquare$

Bằng cách sử dụng Bổ đề B với $q > 0$, ta có thể suy ra cận dưới mạnh hơn $\Omega(\log n)$ cho phép đảo ngược bit, và do đó cho phép hoán vị bit nói chung.

**Định lý P.** *Nếu $2 \le g \le n$, mọi dây chuyền từ rộng $n$-bit tính phép đảo ngược $g$-bit $x^R$ với $0 \le x < 2^g$ đều có ít nhất $\lfloor \frac{1}{3} \lg g \rfloor$ bước không phải là phép dịch.*

*Chứng minh.* Giả sử như trên rằng có $l$ bước không phải phép dịch. Đặt $h = \lfloor \sqrt[3]{g}\,\rfloor$ và giả sử rằng $l < \lfloor \lg(h + 1) \rfloor$. Khi đó $S_r$ là một tập hợp gồm tối đa $2^l \le \frac{1}{2}(h + 1)$ lượng dịch $s$. Ta sẽ áp dụng Bổ đề B với $p = q + h$, trong đó $p \le g$ và $q \ge 0$, tức là trong tất cả $g - h + 1$ trường hợp. Nhận xét then chốt là $x^R \mathbin{\&} \lfloor 2^p - 2^q \rfloor$ độc lập với $x \mathbin{\&} \lfloor 2^{p+s} - 2^{q+s} \rfloor$ bất cứ khi nào không có các chỉ số $j$ và $k$ sao cho $0 \le j, k < h$ và $g - 1 - q - j = q + s + k$. Số lượng các lựa chọn "xấu" của $q$ mà với chúng tồn tại các

<!-- [Vol. 4A | Book Page 158 | PDF Page 175] -->
<a id="page-158"></a>

chỉ số như vậy là tối đa $\frac{1}{2}(h + 1)h^2 \le g - h$; do đó ít nhất một lựa chọn "tốt" của $q$ cho $|X_{pqr}| = 2^h$. Nhưng khi đó Bổ đề B dẫn đến mâu thuẫn, bởi vì ta hiển nhiên không thể có $2^h \le B_r \le 2^{(h-1)/2}$. $\blacksquare$

**Hệ quả M.** *Phép nhân với những hằng số nhất định, modulo $2^n$, đòi hỏi $\Omega(\log n)$ bước trong một dây chuyền từ rộng $n$-bit.*

*Chứng minh.* Trong Mẹo 167 của bản ghi nhớ kinh điển HAKMEM (Phòng thí nghiệm Trí tuệ Nhân tạo M.I.T., 1972), Richard Schroeppel đã nhận xét rằng các phép toán

$$t \leftarrow ((ax) \bmod 2^n) \mathbin{\&} b, \qquad y \leftarrow ((ct) \bmod 2^n) \gg (n - g) \tag{104}$$

tính $y = x^R$ bất cứ khi nào $n = g^2$ và $0 \le x < 2^g$, sử dụng các hằng số $a = (2^{n+g} - 1)/(2^{g+1} - 1)$, $b = 2^{g-1}(2^n - 1)/(2^g - 1)$, và $c = (2^{n-g} - 1)/(2^{g-1} - 1)$. (Xem bài tập 123.) $\blacksquare$

Tại thời điểm này, độc giả rất có thể đang nghĩ, "Được thôi, tôi đồng ý rằng các dây chuyền từ rộng đôi khi phải dài về mặt tiệm cận. Nhưng các lập trình viên không cần phải bị trói buộc bởi những dây chuyền như vậy; chúng ta có thể sử dụng các kỹ thuật khác, như rẽ nhánh có điều kiện hoặc tham chiếu đến các bảng được tính sẵn, vượt ra ngoài những hạn chế đó."

Đúng vậy. Và chúng ta gặp may, bởi vì lý thuyết từ rộng cũng có thể được mở rộng sang các mô hình tính toán tổng quát hơn. Hãy xét, chẳng hạn, sự lý tưởng hóa sau đây của một máy tính tập lệnh rút gọn trừu tượng, được gọi là *máy RAM cơ sở* (basic RAM): Máy có các thanh ghi $n$-bit $r_1, \dots, r_l$, và các từ nhớ $n$-bit $\{M[0], \dots, M[2^m - 1]\}$. Nó có thể thực hiện các lệnh

$$\begin{gathered}
r_i \leftarrow r_j \pm r_k, \qquad r_i \leftarrow r_j \mathbin{\circ} r_k, \qquad r_i \leftarrow r_j \gg r_k, \qquad r_i \leftarrow c, \\
r_i \leftarrow M[r_j \bmod 2^m], \qquad M[r_j \bmod 2^m] \leftarrow r_i,
\end{gathered} \tag{105}$$

trong đó $\circ$ là bất kỳ toán tử Boole thao tác bit nào, và trong đó $r_k$ trong lệnh dịch được xử lý như một số nguyên có dấu trong ký hiệu bù hai. Máy cũng có khả năng rẽ nhánh nếu $r_i \le r_j$, xử lý $r_i$ và $r_j$ như các số nguyên không dấu. *Trạng thái* của nó là toàn bộ nội dung của tất cả các thanh ghi và bộ nhớ, cùng với một "bộ đếm chương trình" trỏ tới lệnh hiện tại. Chương trình của nó bắt đầu ở một trạng thái được chỉ định, có thể bao gồm các bảng được tính sẵn trong bộ nhớ, và với một giá trị đầu vào $n$-bit $x$ trong thanh ghi $r_1$. Trạng thái ban đầu này được gọi là $Q(x, 0)$, và $Q(x, t)$ ký hiệu trạng thái sau khi $t$ lệnh đã được thực hiện. Khi máy dừng, $r_1$ sẽ chứa một giá trị $n$-bit $f(x)$ nào đó. Cho trước một hàm $f(x)$, chúng ta muốn tìm một cận dưới cho giá trị $t$ nhỏ nhất sao cho $r_1$ bằng $f(x)$ ở trạng thái $Q(x, t)$, với $0 \le x < 2^n$.

**Định lý $\text{R}'$.** *Đặt $\epsilon = 2^{-e}$. Một máy RAM cơ sở $n$-bit với tham số bộ nhớ $m \le n^{1-\epsilon}$ đòi hỏi ít nhất $\lg \lg n - e$ bước để tính giá trị hàm thước kẻ $\rho x$, khi $n \to \infty$.*

*Chứng minh.* Đặt $n = 2^{2^{e+f}}$, sao cho $m \le 2^{2^{e+f} - 2^f}$. Bài tập 124 giải thích cách một người quan sát toàn tri có thể xây dựng một dây chuyền từ rộng từ một lớp các đầu vào $x$ nhất định, theo cách sao cho mỗi $x$ đều làm cho máy RAM đi theo cùng các nhánh, sử dụng cùng các lượng dịch, và tham chiếu đến cùng các vị trí bộ nhớ. Khi đó các phương pháp trước đây của chúng ta có thể được dùng để chỉ ra rằng dây chuyền này có độ dài $\ge f$. $\blacksquare$

Một độc giả hoài nghi vẫn có thể phản bác rằng Định lý $\text{R}'$ không có giá trị thực tiễn, bởi vì $\lg \lg n$ không bao giờ vượt quá 6 trong thế giới thực. Đối với lập luận này thì không có lời phản biện nào. Nhưng kết quả sau đây có phần thiết thực hơn đôi chút:

<!-- [Vol. 4A | Book Page 159 | PDF Page 176] -->
<a id="page-159"></a>

**Định lý $\text{P}'$.** *Một máy RAM cơ sở $n$-bit đòi hỏi ít nhất $\frac{1}{3} \lg g$ bước để tính phép đảo ngược $g$-bit $x^R$ với $0 \le x < 2^g$, nếu $g \le n$ và*

$$\max(m, 1 + \lg n) < \frac{h + 1}{2\lfloor \lg(h + 1) \rfloor - 2}, \qquad h = \lfloor \sqrt[3]{g}\,\rfloor. \tag{106}$$

*Chứng minh.* Một lập luận giống như chứng minh của Định lý $\text{R}'$ xuất hiện trong bài tập 125. $\blacksquare$

Bổ đề B và các Định lý R, P, $\text{R}'$, $\text{P}'$ cùng các hệ quả của chúng là của A. Brodnik, P. B. Miltersen, và J. I. Munro, *Lecture Notes in Comp. Sci.* **1272** (1997), 426–439, dựa trên công trình trước đó của Miltersen trong *Lecture Notes in Comp. Sci.* **1099** (1996), 442–453.

Nhiều câu hỏi chưa có lời giải vẫn còn đó (xem các bài tập 126–130). Ví dụ, liệu phép cộng ngang có đòi hỏi $\Omega(\log n)$ bước trong một dây chuyền từ rộng $n$-bit hay không? Liệu hàm chẵn lẻ $(\nu x) \bmod 2$, hoặc hàm đa số $[\nu x > n/2]$, có thể được tính nhanh hơn đáng kể so với bản thân $\nu x$, theo kiểu từ rộng hay không?

**Một ứng dụng cho đồ thị có hướng.** Bây giờ hãy sử dụng một số điều chúng ta đã học được, bằng cách cài đặt một thuật toán đơn giản. Cho một đồ thị có hướng trên một tập đỉnh $V$, ta viết $u \longrightarrow v$ khi có một cung từ $u$ tới $v$. *Bài toán khả đạt* (reachability problem) là tìm tất cả các đỉnh nằm trên các đường đi có hướng bắt đầu từ một tập hợp được chỉ định $Q \subseteq V$; nói cách khác, ta tìm tập hợp

$$R = \bigl\{v \;\big|\; u \longrightarrow^* v \text{ với } u \in Q \text{ nào đó}\bigr\}, \tag{107}$$

trong đó $u \longrightarrow^* v$ có nghĩa là có một dãy gồm $t$ cung

$$u = u_0 \longrightarrow u_1 \longrightarrow \cdots \longrightarrow u_t = v, \qquad \text{với } t \ge 0 \text{ nào đó}. \tag{108}$$

Bài toán này phát sinh thường xuyên trong thực tế. Ví dụ, chúng ta đã bắt gặp nó trong Mục 2.3.5 khi đánh dấu tất cả các phần tử của các Danh sách (Lists) không phải là "rác" (garbage).

Nếu số lượng đỉnh nhỏ, chẳng hạn $|V| \le 64$, chúng ta có thể muốn tiếp cận bài toán khả đạt theo một cách hoàn toàn khác so với trước đây, bằng cách làm việc trực tiếp với các tập con của các đỉnh. Đặt

$$S[u] = \{v \mid u \longrightarrow v\} \tag{109}$$

là tập hợp các đỉnh kế tiếp (successors) của đỉnh $u$, với mọi $u \in V$. Khi đó thuật toán sau đây gần như khác biệt hoàn toàn với Thuật toán 2.3.5E, nhưng lại giải quyết cùng một bài toán trừu tượng:

**Thuật toán R** (*Tính khả đạt*). Cho một đồ thị có hướng đơn, được biểu diễn bởi các tập đỉnh kế tiếp $S[u]$ trong (109), thuật toán này tính các phần tử $R$ có thể đi tới được từ một tập hợp cho trước $Q$.
- **R1.** [Khởi tạo.] Đặt $R \leftarrow Q$ và $X \leftarrow \emptyset$. (Trong các bước tiếp theo, $X$ là tập con gồm các đỉnh $u \in R$ mà ta đã xem xét $S[u]$.)
- **R2.** [Đã xong?] Nếu $X = R$, thuật toán kết thúc.
- **R3.** [Xem xét một đỉnh khác.] Gọi $u$ là một phần tử của $R \setminus X$. Đặt $X \leftarrow X \cup u$, $R \leftarrow R \cup S[u]$, và quay lại bước R2. $\blacksquare$

Thuật toán này đúng bởi vì (i) mọi phần tử được đưa vào $R$ đều có thể đi tới được; (ii) mọi phần tử có thể đi tới được $u_j$ trong (108) đều có mặt trong $R$, bằng quy nạp theo $j$; và (iii) sự kết thúc cuối cùng sẽ xảy ra, bởi vì bước R3 luôn làm tăng $|X|$.

<!-- [Vol. 4A | Book Page 160 | PDF Page 177] -->
<a id="page-160"></a>

Để cài đặt Thuật toán R, chúng ta sẽ giả sử rằng $V = \{0, 1, \dots, n - 1\}$, với $n \le 64$. Tập hợp $X$ được biểu diễn một cách thuận tiện bởi số nguyên $\sigma(X) = \sum \{2^u \mid u \in X\}$, và cùng quy ước đó hoạt động tốt đẹp cho các tập hợp khác $Q$, $R$, và $S[u]$. Lưu ý rằng các bit của $S[0], S[1], \dots, S[n - 1]$ về cơ bản là *ma trận kề* (adjacency matrix) của đồ thị có hướng đã cho, như được giải thích trong Mục 7, nhưng theo thứ tự little-endian: Các phần tử "đường chéo", vốn cho ta biết liệu $u \in S[u]$ hay không, đi từ phải sang trái. Ví dụ, nếu $n = 3$ và các cung là $\{0 \to 0, 0 \to 1, 1 \to 0, 2 \to 0\}$, ta có $S[0] = (011)_2$ và $S[1] = S[2] = (001)_2$, trong khi ma trận kề là $\bigl(\begin{smallmatrix} 1 & 1 & 0 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{smallmatrix}\bigr)$.

Bước R3 cho phép ta chọn bất kỳ phần tử nào của $R \setminus X$, vì vậy ta sử dụng hàm thước kẻ $u \leftarrow \rho(\sigma(R) - \sigma(X))$ để chọn phần tử nhỏ nhất. Các phép toán thao tác bit không đòi hỏi thêm mẹo lắt léo nào nữa khi ta chuyển thể thuật toán sang `MMIX`:

**Chương trình R** (*Tính khả đạt*). Tập hợp đầu vào $Q$ được cho trong thanh ghi `q`, và mỗi tập đỉnh kế tiếp $S[u]$ xuất hiện trong octabyte $\mathrm{M}_8[\texttt{suc} + 8u]$. Tập hợp đầu ra $R$ sẽ xuất hiện trong thanh ghi `r`; các thanh ghi khác `s`, `t`, `tt`, `u`, và `x` giữ các kết quả trung gian.

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `1H` | `SET` | `r,q` | $1$ | **R1. Khởi tạo.** $\texttt{r} \leftarrow \sigma(Q)$. |
| *02* | | `SET` | `x,0` | $1$ | $\texttt{x} \leftarrow \sigma(\emptyset)$. |
| *03* | | `JMP` | `2F` | $1$ | Tới R2. |
| *04* | `3H` | `SUBU` | `tt,t,1` | $|R|$ | **R3. Xem xét một đỉnh khác.** $\texttt{tt} \leftarrow \texttt{t} - 1$. |
| *05* | | `SADD` | `u,tt,t` | $|R|$ | $u \leftarrow \rho(\texttt{t})$ [xem (46)]. |
| *06* | | `SLU` | `s,u,3` | $|R|$ | $\texttt{s} \leftarrow 8u$. |
| *07* | | `LDOU` | `s,suc,s` | $|R|$ | $\texttt{s} \leftarrow \sigma(S[u])$. |
| *08* | | `ANDN` | `tt,t,tt` | $|R|$ | $\texttt{tt} \leftarrow \texttt{t} \mathbin{\&} {\sim}\texttt{tt} = 2^u$. |
| *09* | | `OR` | `x,x,tt` | $|R|$ | $X \leftarrow X \cup u$; tức là, $\texttt{x} \leftarrow \texttt{x} \mathbin{|} 2^u$, vì $\texttt{x} = \sigma(X)$. |
| *10* | | `OR` | `r,r,s` | $|R|$ | $R \leftarrow R \cup S[u]$; tức là, $\texttt{r} \leftarrow \texttt{r} \mathbin{|} \texttt{s}$, vì $\texttt{r} = \sigma(R)$. |
| *11* | `2H` | `SUBU` | `t,r,x` | $|R| + 1$ | **R2. Đã xong?** $\texttt{t} \leftarrow \texttt{r} - \texttt{x} = \sigma(R \setminus X)$, vì $X \subseteq R$. |
| *12* | | `PBNZ` | `t,3B` | $|R| + 1$ | Tới R3 nếu $R \ne X$. $\blacksquare$ |

Tổng thời gian chạy là $(\mu + 9\upsilon)|R| + 7\upsilon$. Ngược lại, bài tập 131 cài đặt Thuật toán R bằng danh sách liên kết; tổng thời gian thực thi khi đó tăng lên thành $(3S + 4|R| - 2|Q| + 1)\mu + (5S + 12|R| - 5|Q| + 4)\upsilon$, trong đó $S = \sum_{u \in R} |S[u]|$. (Nhưng tất nhiên chương trình đó cũng có khả năng xử lý các đồ thị có hàng triệu đỉnh.)

Bài tập 132 trình bày một thuật toán giàu tính hướng dẫn khác trong đó các phép toán thao tác bit hoạt động rất đẹp trên các đồ thị không quá lớn.

**Ứng dụng vào biểu diễn dữ liệu.** Máy tính có bản chất nhị phân, nhưng (than ôi?) thế giới thì không. Chúng ta thường phải tìm cách mã hóa dữ liệu phi nhị phân thành các bit 0 và 1. Một trong những bài toán phổ biến nhất thuộc loại này là chọn một cách biểu diễn hiệu quả cho các mục dữ liệu có thể ở đúng ba trạng thái khác nhau.

Giả sử ta biết rằng $x \in \{a, b, c\}$, và ta muốn biểu diễn $x$ bằng hai bit $x_l x_r$. Ta có thể, chẳng hạn, ánh xạ $a \mapsto 00$, $b \mapsto 01$, và $c \mapsto 10$. Nhưng có nhiều khả năng khác — trên thực tế, có 4 lựa chọn cho $a$, sau đó 3 lựa chọn cho $b$, và 2 cho $c$, tạo thành tất cả 24 cách. Một số ánh xạ trong số này có thể dễ xử lý hơn nhiều so với những ánh xạ khác, tùy thuộc vào việc ta muốn làm gì với $x$.

Cho hai phần tử $x, y \in \{a, b, c\}$, ta thường muốn tính $z = x \circ y$, đối với một phép toán hai ngôi $\circ$ nào đó. Nếu $x = x_l x_r$ và $y = y_l y_r$ thì $z = z_l z_r$, trong đó

$$z_l = f_l(x_l, x_r, y_l, y_r) \qquad \text{và} \qquad z_r = f_r(x_l, x_r, y_l, y_r); \tag{110}$$

<!-- [Vol. 4A | Book Page 161 | PDF Page 178] -->
<a id="page-161"></a>

các hàm Boole bốn biến $f_l$ và $f_r$ này phụ thuộc vào $\circ$ và cách biểu diễn được chọn. Chúng ta tìm kiếm một cách biểu diễn làm cho $f_l$ và $f_r$ dễ tính toán.

Giả sử, chẳng hạn, rằng $\{a, b, c\} = \{-1, 0, +1\}$ và $\circ$ là phép nhân. Nếu ta quyết định sử dụng ánh xạ tự nhiên $x \mapsto x \bmod 3$, cụ thể là

$$0 \mapsto 00, \qquad +1 \mapsto 01, \qquad -1 \mapsto 10, \tag{111}$$

sao cho $x = x_r - x_l$, thì bảng chân trị cho $f_l$ và $f_r$ lần lượt là

$$f_l \leftrightarrow 000{*}001{*}010{*****}\qquad \text{và} \qquad f_r \leftrightarrow 000{*}010{*}001{*****}. \tag{112}$$

(Có bảy vị trí "tùy định", ứng với các trường hợp trong đó $x_l x_r = 11$ và/hoặc $y_l y_r = 11$.) Các phương pháp của Mục 7.1.2 cho ta biết cách tính $z_l$ và $z_r$ một cách tối ưu, cụ thể là

$$z_l = (x_l \oplus y_l) \land (x_r \oplus y_r), \qquad z_r = (x_l \oplus y_r) \land (x_r \oplus y_l); \tag{113}$$

đáng tiếc là hai hàm $f_l$ và $f_r$ trong (112) độc lập với nhau, theo nghĩa là cả hai không thể cùng được tính trong ít hơn $C(f_l) + C(f_r) = 6$ bước.

Mặt khác, sơ đồ ánh xạ có phần ít tự nhiên hơn

$$+1 \mapsto 00, \qquad 0 \mapsto 01, \qquad -1 \mapsto 10 \tag{114}$$

dẫn đến các hàm biến đổi

$$f_l \leftrightarrow 001{*}000{*}100{*****}\qquad \text{và} \qquad f_r \leftrightarrow 010{*}111{*}010{*****}, \tag{115}$$

và lúc này chỉ cần ba phép toán là đủ để thực hiện việc tính giá trị mong muốn:

$$z_r = x_r \lor y_r, \qquad z_l = (x_l \oplus y_l) \land \bar{z}_r. \tag{116}$$

Liệu có cách dễ dàng nào để khám phá ra những cải tiến như vậy không? May mắn thay, chúng ta không cần phải thử tất cả 24 khả năng, bởi vì nhiều khả năng trong số đó về cơ bản là giống nhau. Ví dụ, ánh xạ $x \mapsto x_r x_l$ tương đương với $x \mapsto x_l x_r$, bởi vì biểu diễn mới $x'_l x'_r = x_r x_l$ thu được bằng cách hoán đổi các tọa độ làm cho

$$f'_l(x'_l, x'_r, y'_l, y'_r) = z'_l = z_r = f_r(x_l, x_r, y_l, y_r);$$

các hàm biến đổi mới $f'_l$ và $f'_r$ được xác định bởi

$$f'_l(x_l, x_r, y_l, y_r) = f_r(x_r, x_l, y_r, y_l), \qquad f'_r(x_l, x_r, y_l, y_r) = f_l(x_r, x_l, y_r, y_l) \tag{117}$$

có cùng độ phức tạp như $f_l$ và $f_r$. Tương tự, ta có thể lấy phần bù một tọa độ, đặt $x'_l x'_r = \bar{x}_l x_r$; khi đó các hàm biến đổi hóa ra là

$$f'_l(x_l, x_r, y_l, y_r) = \bar{f}_l(\bar{x}_l, x_r, \bar{y}_l, y_r), \qquad f'_r(x_l, x_r, y_l, y_r) = f_r(\bar{x}_l, x_r, \bar{y}_l, y_r), \tag{118}$$

và một lần nữa độ phức tạp về cơ bản không thay đổi.

Việc sử dụng lặp đi lặp lại phép hoán đổi và/hoặc phép lấy phần bù dẫn đến tám ánh xạ tương đương với bất kỳ ánh xạ cho trước nào. Vì vậy 24 khả năng rút gọn xuống chỉ còn ba lớp, mà chúng ta sẽ gọi là các lớp I, II, và III:

$$\begin{array}{r@{\;\mapsto\;}c@{\;\;}c@{\;\;}c}
\multicolumn{1}{c}{} & \text{Lớp I} & \text{Lớp II} & \text{Lớp III} \\
\multicolumn{1}{c}{} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11}\rlap{;} \\[-3pt]
a & \phantom{00\;01\;10\;11\;00\;10\;01\;11} & \phantom{00\;01\;10\;11\;00\;10\;01\;11} & \phantom{00\;01\;10\;11\;00\;10\;01\;11} \\[-12pt]
b & 01\;00\;11\;10\;10\;00\;11\;01 & 01\;00\;11\;10\;10\;00\;11\;01 & 11\;10\;01\;00\;11\;01\;10\;00\rlap{;} \\
c & 10\;11\;00\;01\;01\;11\;00\;10 & 11\;10\;01\;00\;11\;01\;10\;00 & 01\;00\;11\;10\;10\;00\;11\;01\rlap{.}
\end{array} \tag{119}$$

<!-- [Vol. 4A | Book Page 162 | PDF Page 179] -->
<a id="page-162"></a>

Để chọn một cách biểu diễn, ta chỉ cần xét một đại diện của mỗi lớp. Ví dụ, nếu $a = +1$, $b = 0$, và $c = -1$, biểu diễn (111) thuộc về lớp II, và (114) thuộc về lớp I. Lớp III hóa ra có chi phí là 3, giống như lớp I. Vì vậy có vẻ như biểu diễn (114) là tốt không kém bất kỳ biểu diễn nào khác, với $z$ được tính bởi (116), cho bài toán nhân 3 phần tử mà chúng ta đang nghiên cứu.

Tuy nhiên, vẻ bề ngoài có thể đánh lừa chúng ta, bởi vì ta không nhất thiết phải ánh xạ $\{a, b, c\}$ thành các mã hai-bit *duy nhất*. Hãy xét ánh xạ một-nhiều

$$+1 \mapsto 00, \qquad 0 \mapsto 01 \text{ hoặc } 11, \qquad -1 \mapsto 10, \tag{120}$$

trong đó cả $01$ lẫn $11$ đều được cho phép làm biểu diễn của số không. Bảng chân trị cho $f_l$ và $f_r$ bây giờ hoàn toàn khác với (112) và (115), bởi vì tất cả các đầu vào đều hợp lệ nhưng một số đầu ra có thể tùy ý:

$$f_l \leftrightarrow 0{*}1{*****}1{*}0{*****}\qquad \text{và} \qquad f_r \leftrightarrow 0101111101011111. \tag{121}$$

Và trên thực tế, cách tiếp cận này chỉ cần hai phép toán, thay vì ba phép toán như trong (116):

$$z_l = x_l \oplus y_l, \qquad z_r = x_r \lor y_r. \tag{122}$$

Chỉ cần suy nghĩ một chút là thấy ngay rằng quả thực các phép toán này hiển nhiên cho ra tích $z = x \cdot y$ khi ba phần tử $\{+1, 0, -1\}$ được biểu diễn như trong (120).

Những ánh xạ không duy nhất như vậy bổ sung thêm 36 khả năng nữa vào 24 khả năng mà ta đã có trước đó. Nhưng một lần nữa, dưới "tương đương siêu lập phương 2 chiều" (2-cube equivalence), chúng rút gọn về một số lượng nhỏ các lớp tương đương. Đầu tiên có ba lớp mà ta gọi là $\text{IV}_a$, $\text{IV}_b$, và $\text{IV}_c$, tùy thuộc vào việc phần tử nào có biểu diễn nhập nhằng:

$$\begin{array}{r@{\;\mapsto\;}c@{\;\;}c@{\;\;}c}
\multicolumn{1}{c}{} & \text{Lớp IV}_a & \text{Lớp IV}_b & \text{Lớp IV}_c \\
\multicolumn{1}{c}{} & \overbrace{0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1} & \overbrace{11\;10\;01\;00\;11\;01\;10\;00} & \overbrace{10\;11\;00\;01\;01\;11\;00\;10}\rlap{;} \\[-12pt]
a & \phantom{0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1} & \phantom{11\;10\;01\;00\;11\;01\;10\;00} & \phantom{10\;11\;00\;01\;01\;11\;00\;10} \\
b & 10\;11\;00\;01\;01\;11\;00\;10 & 0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1 & 11\;10\;01\;00\;11\;01\;10\;00\rlap{;} \\
c & 11\;10\;01\;00\;11\;01\;10\;00 & 10\;11\;00\;01\;01\;11\;00\;10 & 0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1\rlap{.}
\end{array} \tag{123}$$

(Biểu diễn (120) thuộc về lớp $\text{IV}_b$. Các lớp $\text{IV}_a$ và $\text{IV}_c$ không hoạt động tốt cho $z = x \cdot y$.) Sau đó có thêm ba lớp nữa, mỗi lớp chỉ có bốn ánh xạ:

$$\begin{array}{r@{\;\mapsto\;}c@{\quad}c@{\quad}c}
\multicolumn{1}{c}{} & \text{Lớp V}_a & \text{Lớp V}_b & \text{Lớp V}_c \\
\multicolumn{1}{c}{} & \overbrace{\begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix}} & \overbrace{\begin{matrix} 10 & 11 & 00 & 01 \end{matrix}} & \overbrace{\begin{matrix} 01 & 00 & 11 & 10; \end{matrix}} \\[-12pt]
a & \phantom{\begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix}} & \phantom{\begin{matrix} 10 & 11 & 00 & 01 \end{matrix}} & \phantom{\begin{matrix} 01 & 00 & 11 & 10; \end{matrix}} \\
b & \begin{matrix} 01 & 00 & 11 & 10 \end{matrix} & \begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix} & \begin{matrix} 10 & 11 & 00 & 01; \end{matrix} \\
c & \begin{matrix} 10 & 11 & 00 & 01 \end{matrix} & \begin{matrix} 01 & 00 & 11 & 10 \end{matrix} & \begin{matrix} tt & t\bar{t} & t\bar{t} & tt. \end{matrix}
\end{array} \tag{124}$$

Các lớp này hơi phiền phức một chút, bởi vì sự bất định trong bảng chân trị của chúng không thể được biểu diễn đơn giản theo các giá trị tùy định như chúng ta đã làm trong (121). Ví dụ, nếu ta thử

$$+1 \mapsto 00 \text{ hoặc } 11, \qquad 0 \mapsto 01, \qquad -1 \mapsto 10, \tag{125}$$

vốn là ánh xạ đầu tiên trong lớp $\text{V}_a$, sẽ có các biến nhị phân $pqrst$ sao cho

$$f_l \leftrightarrow p01q000010r1s01t \qquad \text{và} \qquad f_r \leftrightarrow p10q111101r0s10t. \tag{126}$$

<!-- [Vol. 4A | Book Page 163 | PDF Page 180] -->
<a id="page-163"></a>

Hơn nữa, các ánh xạ của các lớp $\text{V}_a$, $\text{V}_b$, và $\text{V}_c$ hầu như không bao giờ tỏ ra tốt hơn các ánh xạ của sáu lớp kia (xem bài tập 138). Tuy vậy, các đại diện của cả chín lớp vẫn phải được xem xét trước khi ta có thể chắc chắn rằng một ánh xạ tối ưu đã được tìm thấy.

Trong thực tế, chúng ta thường muốn thực hiện một số phép toán khác nhau trên các biến nhận giá trị tam phân, chứ không chỉ một phép toán đơn lẻ như phép nhân. Ví dụ, ta có thể muốn tính $\max(x, y)$ cũng như $x \cdot y$. Với biểu diễn (120), điều tốt nhất ta có thể làm là $z_l = x_l \land y_l$, $z_r = (x_l \land y_r) \lor (x_r \land (y_l \lor y_r))$; nhưng ánh xạ "tự nhiên" (111) bây giờ lại tỏa sáng, với $z_l = x_l \land y_l$, $z_r = x_r \lor y_r$. Lớp III hóa ra có chi phí là 4; các lớp khác đều kém hơn. Để chọn giữa các lớp II, III, và $\text{IV}_b$ trong trường hợp này, ta cần biết tần suất tương đối của $x \cdot y$ và $\max(x, y)$. Và nếu ta thêm $\min(x, y)$ vào hỗn hợp, các lớp II, III, và $\text{IV}_b$ tính nó với chi phí lần lượt là 2, 5, 5; do đó (111) lại càng có vẻ tốt hơn nữa.

Các phép toán $\max$ và $\min$ tam phân cũng phát sinh trong các ngữ cảnh khác, chẳng hạn như logic ba giá trị được phát triển bởi Jan Łukasiewicz vào năm 1917. [Xem cuốn *Selected Works* của ông, do L. Borkowski biên tập (1970), 84–88, 153–178.] Hãy xét các giá trị logic "đúng" (true), "sai" (false), và "có thể" (maybe), được ký hiệu lần lượt bởi $1$, $0$, và $*$. Łukasiewicz đã định nghĩa ba phép toán cơ bản gồm phép hội, phép tuyển, và phép kéo theo trên các giá trị này bằng cách chỉ định các bảng

$$x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
0 & 0 & 0 \\
0 & * & * \\
0 & * & 1 \\
\hline
\end{array}} \\
x \land y
\end{array}\,, \qquad\quad
x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
0 & * & 1 \\
* & * & 1 \\
1 & 1 & 1 \\
\hline
\end{array}} \\
x \lor y
\end{array}\,, \qquad\quad
x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
1 & 1 & 1 \\
* & 1 & 1 \\
0 & * & 1 \\
\hline
\end{array}} \\
x \Rightarrow y
\end{array}\,. \tag{127}$$

Đối với các phép toán này, các phương pháp ở trên chỉ ra rằng biểu diễn nhị phân

$$0 \mapsto 00, \qquad * \mapsto 01, \qquad 1 \mapsto 11 \tag{128}$$

hoạt động tốt, bởi vì ta có thể tính các phép toán logic như sau:

$$\begin{gathered}
x_l x_r \land y_l y_r = (x_l \land y_l)(x_r \land y_r), \qquad x_l x_r \lor y_l y_r = (x_l \lor y_l)(x_r \lor y_r), \\
x_l x_r \Rightarrow y_l y_r = \bigl((\bar{x}_l \lor y_l) \land (\bar{x}_r \lor y_r)\bigr)(\bar{x}_l \lor y_r).
\end{gathered} \tag{129}$$

Tất nhiên $x$ không nhất thiết phải là một giá trị tam phân cô lập trong cuộc thảo luận này; chúng ta thường muốn xử lý *các vectơ* tam phân $x = x_1 x_2\dots x_n$, trong đó mỗi $x_j$ là $a$, $b$, hoặc $c$. Các vectơ tam phân như vậy được biểu diễn một cách thuận tiện bởi hai vectơ nhị phân

$$x_l = x_{1l} x_{2l}\dots x_{nl} \qquad \text{và} \qquad x_r = x_{1r} x_{2r}\dots x_{nr}, \tag{130}$$

trong đó $x_j \mapsto x_{jl} x_{jr}$ như trên. Ta cũng có thể đóng gói các giá trị tam phân vào các trường hai-bit của một vectơ duy nhất,

$$x = x_{1l} x_{1r} x_{2l} x_{2r}\dots x_{nl} x_{nr}; \tag{131}$$

cách đó sẽ hoạt động tốt nếu, chẳng hạn, ta đang làm logic Łukasiewicz với các phép toán $\land$ và $\lor$ nhưng không có $\Rightarrow$. Tuy nhiên, thông thường cách tiếp cận hai vectơ của (130) tốt hơn, bởi vì nó cho phép chúng ta thực hiện các phép tính thao tác bit mà không cần dịch và che mặt nạ.

<!-- [Vol. 4A | Book Page 164 | PDF Page 181] -->
<a id="page-164"></a>

**Các ứng dụng vào cấu trúc dữ liệu.** Các phép toán thao tác bit cung cấp nhiều cách hiệu quả để biểu diễn các phần tử dữ liệu và mối quan hệ giữa chúng. Ví dụ, các chương trình chơi cờ vua thường sử dụng một "bàn cờ bit" (bit board) để biểu diễn vị trí của các quân cờ (xem bài tập 143).

Trong Chương 8 chúng ta sẽ thảo luận một cấu trúc dữ liệu quan trọng được phát triển bởi Peter van Emde Boas để biểu diễn một tập con thay đổi động của các số nguyên nằm giữa $0$ và $N$. Các phép chèn, xóa, và các phép toán khác như "tìm phần tử lớn nhất nhỏ hơn $x$" có thể được thực hiện trong $O(\log \log N)$ bước bằng phương pháp của ông; ý tưởng chung là tổ chức cấu trúc đầy đủ một cách đệ quy thành $\sqrt{N}$ cấu trúc con cho các tập con của các khoảng có kích thước $\sqrt{N}$, cùng với một cấu trúc phụ trợ cho biết khoảng nào trong số đó đang có phần tử. [Xem *Information Processing Letters* **6** (1977), 80–82; xem thêm P. van Emde Boas, R. Kaas, và E. Zijlstra, *Math. Systems Theory* **10** (1977), 99–127.] Các phép toán thao tác bit làm cho những tính toán đó trở nên nhanh chóng.

Dữ liệu phân cấp đôi khi có thể được sắp xếp sao cho các liên kết giữa các phần tử là ngầm định thay vì tường minh. Ví dụ, chúng ta đã nghiên cứu "đống" (heaps) trong Mục 5.2.3, nơi $n$ phần tử của một mảng tuần tự có cấu trúc cây nhị phân ngầm định như

![Phương trình (132): Cấu trúc cây đống nhị phân trong ký hiệu thập phân và nhị phân](../../assets/vol4a/eq_7_1_3_132.png)

$$\tag{132}$$

khi, chẳng hạn, $n = 10$. (Số thứ tự các nút được hiển thị ở đây bằng cả ký hiệu thập phân lẫn nhị phân.) Không cần phải lưu trữ các con trỏ trong bộ nhớ để liên hệ nút $j$ của một đống với nút cha của nó (là nút $j \gg 1$ nếu $j \ne 1$), hoặc với nút anh em của nó (là nút $j \oplus 1$ nếu $j \ne 1$), hoặc với các nút con của nó (là các nút $j \ll 1$ và $(j \ll 1) + 1$ nếu các số đó không vượt quá $n$), bởi vì một phép tính đơn giản dẫn trực tiếp từ $j$ tới bất kỳ nút láng giềng mong muốn nào.

Tương tự, một *đống ngang* (sideways heap) cung cấp các liên kết ngầm định cho một họ hữu ích khác gồm các cấu trúc cây nhị phân $n$ nút, được minh họa điển hình bởi

![Phương trình (133): Cấu trúc cây đống ngang trong ký hiệu thập phân và nhị phân](../../assets/vol4a/eq_7_1_3_133.png)

$$\tag{133}$$

khi $n = 10$. (Đôi khi chúng ta cần vượt quá $n$ khi di chuyển từ một nút lên nút cha của nó, như trên đường đi từ 10 tới 12 tới 8 được hiển thị ở đây.) Cả đống thông thường lẫn đống ngang đều có thể được coi là các nút từ 1 đến $n$ của các cấu trúc cây nhị phân *vô hạn*: Đống với $n = \infty$ có gốc tại nút 1 và không có lá; ngược lại, đống ngang với $n = \infty$ có vô hạn lá $1, 3, 5, \dots$, nhưng không có gốc(!).

Các lá của một đống ngang là các số lẻ, và cha của chúng là các bội lẻ của 2. Ông của các lá, tương tự, là các bội lẻ của 4; v.v. Do đó hàm thước kẻ $\rho j$ cho biết nút $j$ nằm cao hơn mức lá bao nhiêu.

Nút cha của nút $j$ trong đống ngang vô hạn dễ dàng được thấy là nút

$$(j - k) \mathbin{|} (k \ll 1), \qquad \text{trong đó } k = j \mathbin{\&} {-j}; \tag{134}$$

<!-- [Vol. 4A | Book Page 165 | PDF Page 182] -->
<a id="page-165"></a>

công thức này làm tròn $j$ tới bội lẻ gần nhất của $2^{1+\rho j}$. Và các nút con là

$$j - (k \gg 1) \qquad \text{và} \qquad j + (k \gg 1) \tag{135}$$

khi $j$ là số chẵn. Tổng quát, các hậu duệ của nút $j$ tạo thành một khoảng đóng

$$\bigl[j - 2^{\rho j} + 1 \mathrel{..} j + 2^{\rho j} - 1\bigr], \tag{136}$$

được sắp xếp như một cây nhị phân đầy đủ gồm $2^{1+\rho j} - 1$ nút. (Đây là các hậu duệ "bao hàm", tính cả chính $j$.) Tổ tiên của nút $j$ ở độ cao $h$ là nút

$$\bigl(j \mathbin{|} (1 \ll h)\bigr) \mathbin{\&} {-(1 \ll h)} = \bigl((j \gg h) \mathbin{|} 1\bigr) \ll h \tag{137}$$

khi $h \ge \rho j$. Lưu ý rằng thứ tự đối xứng của các nút, còn gọi là thứ tự giữa (inorder), chính là thứ tự tự nhiên $1, 2, 3, \dots\,$.

Dov Harel đã ghi nhận những tính chất này trong luận án Tiến sĩ của mình (Đại học California, Irvine, 1980), và nhận xét rằng tổ tiên chung *gần nhất* (nearest common ancestor) của bất kỳ hai nút nào của một đống ngang cũng có thể dễ dàng được tính toán. Thật vậy, nếu nút $l$ là tổ tiên chung gần nhất của hai nút $i$ và $j$, trong đó $i \le j$, thì có một đồng nhất thức đáng chú ý

$$\rho l = \max\{\rho x \mid i \le x \le j\} = \lambda(j \mathbin{\&} {-i}), \tag{138}$$

liên hệ hai hàm $\rho$ và $\lambda$. (Xem bài tập 146.) Do đó chúng ta có thể sử dụng công thức (137) với $h = \lambda(j \mathbin{\&} {-i})$ để tính $l$.

Những mở rộng tinh tế của cách tiếp cận này dẫn đến một thuật toán hiệu quả về mặt tiệm cận nhằm tìm tổ tiên chung gần nhất trong *bất kỳ* rừng có hướng nào mà các cung của nó phát triển động [D. Harel và R. E. Tarjan, *SICOMP* **13** (1984), 338–355]. Baruch Schieber và Uzi Vishkin [*SICOMP* **17** (1988), 1253–1262] sau đó đã khám phá ra một cách đơn giản hơn nhiều để tính tổ tiên chung gần nhất trong một rừng có hướng tùy ý (nhưng cố định), bằng cách sử dụng sự pha trộn hấp dẫn và giàu tính hướng dẫn giữa các kỹ thuật thao tác bit và thuật toán mà chúng ta sẽ xem xét tiếp theo.

Nhắc lại rằng một rừng có hướng với $m$ cây và $n$ đỉnh là một đồ thị có hướng không có chu trình với $n - m$ cung. Có tối đa một cung đi ra từ mỗi đỉnh; các đỉnh có bán bậc ra bằng không là gốc của các cây. Ta nói rằng $v$ là *cha* của $u$ khi $u \longrightarrow v$, và $v$ là một *tổ tiên* (bao hàm) của $u$ khi $u \longrightarrow^* v$. Hai đỉnh có một tổ tiên chung khi và chỉ khi chúng thuộc về cùng một cây. Đỉnh $w$ được gọi là tổ tiên chung gần nhất của $u$ và $v$ khi ta có

$$u \longrightarrow^* z \text{ và } v \longrightarrow^* z \quad \text{khi và chỉ khi} \quad w \longrightarrow^* z. \tag{139}$$

Schieber và Vishkin tiền xử lý rừng đã cho, ánh xạ các đỉnh của nó vào một đống ngang $S$ có kích thước $n$ bằng cách tính ba đại lượng cho mỗi đỉnh $v$:

$$\begin{aligned}
\pi v,&\text{ hạng của } v \text{ theo thứ tự trước (preorder) } (1 \le \pi v \le n); \\
\beta v,&\text{ một nút của đống ngang } S \text{ } (1 \le \beta v \le n); \\
\alpha v,&\text{ một mã định tuyến } (1 + \lambda n)\text{-bit } (1 \le \alpha v < 2^{1+\lambda n}).
\end{aligned}$$

Nếu $u \longrightarrow v$ thì ta có $\pi u > \pi v$ theo định nghĩa của thứ tự trước. Nút $\beta v$ được định nghĩa là tổ tiên chung gần nhất của tất cả các nút đống ngang $\pi u$ sao cho $v$ là một tổ tiên của đỉnh $u$ (luôn hiểu theo nghĩa là một tổ tiên *bao hàm*). Và ta định nghĩa

$$\alpha v = \sum \bigl\{2^{\rho \beta w} \;\big|\; v \longrightarrow^* w\bigr\}. \tag{140}$$

<!-- [Vol. 4A | Book Page 166 | PDF Page 183] -->
<a id="page-166"></a>

Ví dụ, đây là một rừng có hướng với mười đỉnh và hai cây:

![Phương trình (141): Rừng có hướng với mười đỉnh và hai cây](../../assets/vol4a/eq_7_1_3_141.png)

$$\tag{141}$$

Mỗi nút đã được gán nhãn bằng hạng thứ tự trước của nó, mà từ đó ta có thể tính các mã $\beta$ và $\alpha$:

$$\begin{array}{r@{\;=\;}cccccccccc}
v & A & B & C & D & E & F & G & H & I & J \\
\pi v & 0001 & 1000 & 0010 & 0100 & 1001 & 0011 & 0101 & 0111 & 1010 & 0110 \\
\beta v & 0100 & 1000 & 0010 & 0100 & 1010 & 0011 & 0110 & 0111 & 1010 & 0110 \\
\alpha v & 0100 & 1000 & 0110 & 0100 & 1010 & 0111 & 0110 & 0101 & 1010 & 0110
\end{array}$$

Lưu ý rằng, chẳng hạn, $\beta A = 4 = 0100$ bởi vì hạng thứ tự trước của các hậu duệ của $A$ là $\{1, 2, 3, 4, 5, 6, 7\}$. Và $\alpha H = 0101$ bởi vì các tổ tiên của $H$ có các mã $\beta$ là $\{\beta H, \beta D, \beta A\} = \{0111, 0100\}$. Người ta có thể chứng minh không mấy khó khăn rằng ánh xạ $v \mapsto \beta v$ thỏa mãn các tính chất then chốt sau đây:
- i) Nếu $u \longrightarrow v$ trong rừng, thì $\beta u$ là một hậu duệ của $\beta v$ trong $S$.
- ii) Nếu một số đỉnh có cùng giá trị của $\beta v$, chúng tạo thành một đường đi trong rừng.

Tính chất (ii) đúng bởi vì có đúng một con $u$ của $v$ có $\beta u = \beta v$ khi $\beta v \ne \pi v$.

Bây giờ hãy tưởng tượng đặt mọi đỉnh $v$ của rừng vào nút $\beta v$ của $S$:

![Phương trình (142): Đống ngang S với các đỉnh được ánh xạ vào các nút](../../assets/vol4a/eq_7_1_3_142.png)

$$\tag{142}$$

Nếu có $k$ đỉnh cùng ánh xạ vào nút $j$, ta có thể sắp xếp chúng thành một đường đi

$$v_0 \longrightarrow v_1 \longrightarrow \cdots \longrightarrow v_{k-1} \longrightarrow v_k, \qquad \text{trong đó } \beta v_0 = \beta v_1 = \cdots = \beta v_{k-1} = j. \tag{143}$$

Các đường đi này được minh họa trong (142); ví dụ, $J \longrightarrow G \longrightarrow D$ là một đường đi trong (141), và '$\scriptstyle J \to G \to D$' xuất hiện cùng với nút $0110 = \beta J = \beta G$.

Thuật toán tiền xử lý cũng tính một bảng $\tau j$ cho tất cả các nút $j$ của $S$, chứa các con trỏ tới các đỉnh $v_k$ ở đầu mút cuối của (143):

$$\begin{array}{r@{\;=\;}cccccccccc}
j & 0001 & 0010 & 0011 & 0100 & 0101 & 0110 & 0111 & 1000 & 1001 & 1010 \\
\tau j & \Lambda & A & C & \Lambda & \Lambda & D & D & \Lambda & \Lambda & B
\end{array}$$

Bài tập 149 chỉ ra rằng cả bốn bảng $\pi v$, $\beta v$, $\alpha v$, và $\tau j$ đều có thể được chuẩn bị trong $O(n)$ bước. Và một khi các bảng đó đã sẵn sàng, chúng chứa vừa đủ thông tin để xác định tổ tiên chung gần nhất của bất kỳ hai đỉnh cho trước nào một cách nhanh chóng:

**Thuật toán V** (*Tổ tiên chung gần nhất*). Giả sử $\pi v$, $\beta v$, $\alpha v$, và $\tau j$ đã được biết cho tất cả $n$ đỉnh $v$ của một rừng có hướng, và cho $1 \le j \le n$. Một đỉnh giả $\Lambda$ cũng được giả định là có mặt, với $\pi\Lambda = \beta\Lambda = \alpha\Lambda = 0$. Thuật toán này tính tổ tiên chung gần nhất $z$ của hai đỉnh cho trước bất kỳ $x$ và $y$, trả về $z = \Lambda$ nếu $x$ và $y$ thuộc về hai cây khác nhau. Ta giả sử rằng các giá trị $\lambda j = \lfloor \lg j \rfloor$ đã được tính sẵn cho $1 \le j \le n$, và $\lambda 0 = \lambda n$.

<!-- [Vol. 4A | Book Page 167 | PDF Page 184] -->
<a id="page-167"></a>

- **V1.** [Tìm độ cao chung.] Nếu $\beta x \le \beta y$, đặt $h \leftarrow \lambda(\beta y \mathbin{\&} {-\beta x})$; ngược lại đặt $h \leftarrow \lambda(\beta x \mathbin{\&} {-\beta y})$. (Xem (138).)
- **V2.** [Tìm độ cao thực.] Đặt $k \leftarrow \alpha x \mathbin{\&} \alpha y \mathbin{\&} {-(1 \ll h)}$, sau đó $h \leftarrow \lambda(k \mathbin{\&} {-k})$.
- **V3.** [Tìm $\beta z$.] Đặt $j \leftarrow \bigl((\beta x \gg h) \mathbin{|} 1\bigr) \ll h$. (Lúc này $j = \beta z$, nếu $z \ne \Lambda$.)
- **V4.** [Tìm $\hat{x}$ và $\hat{y}$.] (Bây giờ ta tìm các tổ tiên thấp nhất của $x$ và $y$ trong nút $j$.) Nếu $j = \beta x$, đặt $\hat{x} \leftarrow x$; ngược lại đặt $l \leftarrow \lambda\bigl(\alpha x \mathbin{\&} ((1 \ll h) - 1)\bigr)$ và $\hat{x} \leftarrow \tau\bigl(((\beta x \gg l) \mathbin{|} 1) \ll l\bigr)$. Tương tự, nếu $j = \beta y$, đặt $\hat{y} \leftarrow y$; ngược lại đặt $l \leftarrow \lambda\bigl(\alpha y \mathbin{\&} ((1 \ll h) - 1)\bigr)$ và $\hat{y} \leftarrow \tau\bigl(((\beta y \gg l) \mathbin{|} 1) \ll l\bigr)$.
- **V5.** [Tìm $z$.] Đặt $z \leftarrow \hat{x}$ nếu $\pi\hat{x} \le \pi\hat{y}$, ngược lại $z \leftarrow \hat{y}$. $\blacksquare$

Những mẹo khéo léo này hiển nhiên khai thác (137); bài tập 152 giải thích tại sao chúng lại hoạt động.

Đống ngang cũng có thể được sử dụng để cài đặt một loại hàng đợi ưu tiên thú vị mà J. Katajainen và F. Vitale gọi là "cọc điều hướng" (navigation pile), được minh họa ở đây với $n = 10$:

![Phương trình (144): Cọc điều hướng cho n = 10](../../assets/vol4a/eq_7_1_3_144.png)

$$\tag{144}$$

Các phần tử dữ liệu đi vào các vị trí lá $1, 3, \dots, 2n - 1$ của đống ngang; chúng có thể rộng nhiều bit, và có thể xuất hiện theo bất kỳ thứ tự nào. Ngược lại, mỗi vị trí nhánh $2, 4, 6, \dots$ chứa một con trỏ tới hậu duệ lớn nhất của nó. Và điểm mới lạ ở đây là các con trỏ này hầu như không chiếm thêm không gian phụ — trung bình ít hơn hai bit trên mỗi mục dữ liệu — bởi vì chỉ cần một bit cho các con trỏ $2, 6, 10, \dots$, chỉ cần hai bit cho các con trỏ $4, 12, 20, \dots$, và tổng quát chỉ cần $\rho j$ bit cho con trỏ $j$. (Xem bài tập 153.) Do đó cọc điều hướng đòi hỏi rất ít bộ nhớ, và nó hoạt động rất tốt xét về hiệu năng bộ nhớ đệm trên một máy tính điển hình.

![Hình 13. Hai góc nhìn của năm đường thẳng trong mặt phẳng hyperbol.](../../assets/vol4a/fig_7_1_3_13.png)

**Hình 13.** Hai góc nhìn của năm đường thẳng trong mặt phẳng hyperbol.

**\*Các ô trong mặt phẳng hyperbol.** Hình học hyperbol gợi ý một cấu trúc dữ liệu ngầm định giàu tính hướng dẫn mang một sắc thái khá khác biệt. *Mặt phẳng hyperbol* là một ví dụ hấp dẫn của hình học phi Euclid vốn được quan sát một cách thuận tiện bằng cách chiếu các điểm của nó vào miền trong của một đường tròn. Khi đó các đường thẳng của nó trở thành các cung tròn gặp vành đường tròn dưới các góc vuông. Ví dụ, các đường thẳng $PP'$, $QQ'$, và $RR'$ trong Hình 13 cắt nhau tại các điểm $O$, $A$, $B$, và các điểm đó tạo thành một tam giác. Hai đường thẳng $SQ'$ và $QQ'$ là *song song*: Chúng không bao giờ chạm nhau, nhưng các điểm của chúng ngày càng tiến lại gần nhau hơn. Đường thẳng $QT$ cũng song song với $QQ'$.
