<!-- [Vol. 4A | Book Page 168 | PDF Page 185] -->
<a id="page-168"></a>

Chúng ta thu được các góc nhìn khác nhau bằng cách tập trung vào những điểm tâm khác nhau. Chẳng hạn, góc nhìn thứ hai trong Hình 13 đặt $O$ ngay chính giữa tâm. Lưu ý rằng nếu một đường thẳng đi qua đúng tâm, nó vẫn giữ nguyên là đường thẳng sau khi được chiếu; các dây cung đi qua đường kính như vậy là trường hợp đặc biệt của một "cung tròn" có bán kính bằng vô cực.

Hầu hết các tiên đề của Euclid cho hình học phẳng vẫn đúng trong mặt phẳng hyperbol. Ví dụ, có đúng một đường thẳng đi qua hai điểm phân biệt bất kỳ; và nếu điểm $A$ nằm trên đường thẳng $PP'$ thì có đúng một đường thẳng $QQ'$ sao cho góc $PAQ$ nhận giá trị $\theta$ cho trước bất kỳ, với $0 < \theta < 180^\circ$. Nhưng định đề thứ năm nổi tiếng của Euclid lại *không* còn đúng: Nếu điểm $C$ *không* nằm trên đường thẳng $QQ'$, thì luôn có *hai* đường thẳng đi qua $C$ song song với $QQ'$. Hơn nữa, có rất nhiều cặp đường thẳng, như $RR'$ và $SQ'$ trong Hình 13, hoàn toàn rời nhau hay *siêu song song* (*ultraparallel*), theo nghĩa là các điểm của chúng không bao giờ tiến lại gần nhau tùy ý. [Những tính chất này của mặt phẳng hyperbol đã được G. Saccheri phát hiện vào đầu những năm 1700, và được N. I. Lobachevsky, J. Bolyai cùng C. F. Gauss xây dựng chặt chẽ một thế kỷ sau đó.]

Nói một cách định lượng, khi các điểm được chiếu lên đĩa đơn vị $|z| < 1$, cung tròn gặp đường tròn tại $e^{i\theta}$ và $e^{-i\theta}$ có tâm tại $\sec\theta$ và bán kính $\tan\theta$. Khoảng cách thực tế giữa hai điểm có hình chiếu $z$ và $z'$ là $d(z, z') = \ln\bigl(|1 - \bar{z}z'| + |z - z'|\bigr) - \ln\bigl(|1 - \bar{z}z'| - |z - z'|\bigr)$. Do đó, các vật thể ở xa tâm trông co nhỏ lại một cách đáng kể khi ta nhìn thấy chúng ở gần vành đường tròn.

Tổng các góc của một tam giác hyperbol luôn *nhỏ hơn* $180^\circ$. Chẳng hạn, các góc tại $O$, $A$ và $B$ trong Hình 13 lần lượt là $90^\circ$, $45^\circ$ và $36^\circ$. Mười tam giác $36^\circ$-$45^\circ$-$90^\circ$ như vậy có thể được ghép lại với nhau để tạo thành một ngũ giác đều với góc $90^\circ$ ở mỗi đỉnh. Và bốn ngũ giác như thế khớp khít với nhau tại các đỉnh của chúng, cho phép ta lát kín toàn bộ mặt phẳng hyperbol bằng các ngũ giác đều vuông góc (xem Hình 14). Các cạnh của những ngũ giác này tạo thành một họ đường thẳng thú vị, trong đó cứ mỗi hai đường thẳng thì hoặc là siêu song song hoặc là vuông góc với nhau; vì vậy ta có một cấu trúc lưới tương tự như các hình vuông đơn vị của mặt phẳng thông thường. Ta gọi nó là *lưới ngũ giác* (*pentagrid*), bởi vì mỗi ô giờ đây có năm ô lân cận thay vì bốn.

Có một cách rất đẹp để điều hướng trong lưới ngũ giác bằng cách sử dụng các số Fibonacci, dựa trên ý tưởng của Maurice Margenstern [xem F. Herrmann và M. Margenstern, *Theoretical Comp. Sci.* **296** (2003), 345–351]. Tuy nhiên, thay vì dãy Fibonacci thông thường $\langle F_n \rangle$, chúng ta sẽ sử dụng các số *negaFibonacci* $\langle F_{-n} \rangle$, cụ thể là

$$F_{-1} = 1, \ F_{-2} = -1, \ F_{-3} = 2, \ F_{-4} = -3, \ \dots, \ F_{-n} = (-1)^{n-1}F_n. \tag{145}$$

Bài tập 1.2.8–34 đã giới thiệu hệ đếm Fibonacci, trong đó mọi số nguyên không âm $x$ đều có thể được viết một cách duy nhất dưới dạng

$$x = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad \text{với } k_1 \succ\!\!\succ k_2 \succ\!\!\succ \cdots \succ\!\!\succ k_r \succ\!\!\succ 0; \tag{146}$$

ở đây '$j \succ\!\!\succ k$' có nghĩa là '$j \ge k + 2$'. Nhưng cũng có một *hệ đếm negaFibonacci*, phù hợp với mục đích của chúng ta hơn: *Mọi số nguyên $x$, dù dương, âm hay bằng không, đều có thể được viết một cách duy nhất dưới dạng*

$$x = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad \text{với } k_1 \prec\!\!\prec k_2 \prec\!\!\prec \cdots \prec\!\!\prec k_r \prec\!\!\prec 1. \tag{147}$$

Ví dụ, $4 = 5 - 1 = F_{-5} + F_{-2}$ và $-2 = -3 + 1 = F_{-4} + F_{-1}$. Biểu diễn này có thể được diễn đạt một cách thuận tiện dưới dạng mã nhị phân $\alpha = \dots a_3 a_2 a_1$,

<!-- [Vol. 4A | Book Page 169 | PDF Page 186] -->
<a id="page-169"></a>

![Hình 14. Lưới ngũ giác, trong đó các ngũ giác giống hệt nhau lát kín mặt phẳng hyperbol.](../../assets/vol4a/fig14_pentagrid.png)

> *Một phép lát đều hình tròn, được giới hạn ở mọi phía*
> *bởi những hình dạng nhỏ vô cùng tận, thực sự là điều kỳ diệu.*
> — M. C. ESCHER, thư gửi George Escher (9 tháng 11 năm 1958)

đại diện cho $N(\alpha) = \sum_k a_k F_{-k}$, không có hai chữ số 1 nào đứng liền nhau. Ví dụ, dưới đây là các mã biểu diễn negaFibonacci của tất cả các số nguyên từ $-14$ đến $+15$:

$$\begin{array}{r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll}
-14 & 10010100 & & -8 & 100000 & & -2 & 1001 & & 4 & 10010 & & 10 & 1001000 \\
-13 & 10010101 & & -7 & 100001 & & -1 & 10 & & 5 & 10000 & & 11 & 1001001 \\
-12 & 101010 & & -6 & 100100 & & 0 & 0 & & 6 & 10001 & & 12 & 1000010 \\
-11 & 101000 & & -5 & 100101 & & 1 & 1 & & 7 & 10100 & & 13 & 1000000 \\
-10 & 101001 & & -4 & 1010 & & 2 & 100 & & 8 & 10101 & & 14 & 1000001 \\
-9 & 100010 & & -3 & 1000 & & 3 & 101 & & 9 & 1001010 & & 15 & 1000100
\end{array}$$

Giống như trong hệ cơ số âm mười (xem 4.1–(6) và (7)), ta có thể biết $x$ có âm hay không bằng cách xem biểu diễn của nó có một số chẵn hay một số lẻ các chữ số.

Phần tử liền trước $\alpha-$ và phần tử liền sau $\alpha+$ của một mã nhị phân negaFibonacci $\alpha$ bất kỳ có thể được tính đệ quy bằng cách sử dụng các quy tắc

$$\begin{aligned}
(\alpha 01)- &= \alpha 00, & (\alpha 000)- &= \alpha 010, & (\alpha 100)- &= \alpha 001, & (\alpha 10)- &= (\alpha-)01, \\
&& (\alpha 10)+ &= \alpha 00, & (\alpha 00)+ &= \alpha 01, & (\alpha 1)+ &= (\alpha-)0.
\end{aligned} \tag{148}$$

(Xem bài tập 157.) Nhưng mười bước 2-adic thanh lịch sẽ thực hiện phép tính này một cách trực tiếp:

$$\begin{aligned}
y &\leftarrow x \oplus \bar{\mu}_0, \ \ z \leftarrow y \oplus (y \pm 1), \ \text{với } x = (\alpha)_2; \\
z &\leftarrow z \mid \bigl(x \mathbin{\&} (z \ll 1)\bigr); \\
w &\leftarrow x \oplus z \oplus \bigl((z + 1) \gg 2\bigr); \ \text{khi đó } w = (\alpha\pm)_2.
\end{aligned} \tag{149}$$

Ta chỉ việc dùng $y - 1$ ở dòng đầu để lấy phần tử liền trước, và $y + 1$ để lấy phần tử liền sau.

<!-- [Vol. 4A | Book Page 170 | PDF Page 187] -->
<a id="page-170"></a>

Và giờ đây là điểm mấu chốt: Một mã negaFibonacci có thể được gán cho mỗi ô của lưới ngũ giác sao cho mã của năm ô lân cận với nó đều dễ dàng tính được. Hãy gọi các ô lân cận là $n, s, e, w,$ và $o$, viết tắt cho "bắc" ("north"), "nam" ("south"), "đông" ("east"), "tây" ("west"), và "khác" ("other"). Nếu $\alpha$ là mã được gán cho một ô cho trước, ta định nghĩa

$$\alpha_n = \alpha \gg 2, \qquad \alpha_s = \alpha \ll 2, \qquad \alpha_e = \alpha_s+, \qquad \alpha_w = \alpha_s-; \tag{150}$$

như vậy $\alpha_{sn} = \alpha$, và đồng thời $\alpha_{en} = (\alpha 01)_n = \alpha$. Hướng "khác" thì lắt léo hơn:

$$\alpha_o = \begin{cases} \alpha_n+, & \text{nếu } \alpha \mathbin{\&} 1 = 1; \\ \alpha_w-, & \text{nếu } \alpha \mathbin{\&} 1 = 0. \end{cases} \tag{151}$$

Ví dụ, $1000_o = 101001$ và $101001_o = 1000$. Kẻ xâm nhập bí ẩn này nằm giữa hướng bắc và hướng đông khi $\alpha$ kết thúc bằng $1$, nhưng lại nằm giữa hướng bắc và hướng tây khi $\alpha$ kết thúc bằng $0$.

Nếu ta chọn một ô bất kỳ và gán nhãn cho nó bằng mã $0$, đồng thời chọn một định hướng sao cho các ô lân cận của nó lần lượt là $n, e, s, w,$ và $o$ theo chiều kim đồng hồ, thì các quy tắc (150) và (151) sẽ gán các nhãn nhất quán cho mọi ô của lưới ngũ giác. (Xem bài tập 160.) Chẳng hạn, vùng lân cận của một ô có nhãn $1000$ sẽ trông như thế này:

![Vùng lân cận trên lưới ngũ giác của ô 1000 (152)](../../assets/vol4a/fig_p170_eq152.png)

$$\tag{152}$$

Tuy nhiên, các nhãn mã này không xác định duy nhất từng ô, bởi vì có vô số ô nhận cùng một nhãn. (Thật vậy, rõ ràng ta có $0_n = 0_s = 0$ và $1_w = 1_o = 1$.) Để có được một định danh duy nhất, ta gắn thêm một tọa độ thứ hai sao cho tên đầy đủ của mỗi ô có dạng $(\alpha, y)$, trong đó $y$ là một số nguyên. Khi $y$ không đổi và $\alpha$ chạy khắp tất cả các mã negaFibonacci, các ô $(\alpha, y)$ tạo thành một dải có hình dáng đại khái giống chiếc móc câu mà các cạnh của nó rẽ một góc $90^\circ$ ngay cạnh ô $(0, y)$. Tổng quát, năm ô lân cận của $(\alpha, y)$ là $(\alpha, y)_n = (\alpha_n, y + \delta_n(\alpha))$, $(\alpha, y)_s = (\alpha_s, y + \delta_s(\alpha))$,

<!-- [Vol. 4A | Book Page 171 | PDF Page 188] -->
<a id="page-171"></a>

$(\alpha, y)_e = (\alpha_e, y + \delta_e(\alpha))$, $(\alpha, y)_w = (\alpha_w, y + \delta_w(\alpha))$, và $(\alpha, y)_o = (\alpha_o, y + \delta_o(\alpha))$, trong đó

$$\begin{gathered}
\delta_n(\alpha) = [\alpha = 0], \quad \delta_s(\alpha) = -[\alpha = 0], \quad \delta_e(\alpha) = 0, \quad \delta_w(\alpha) = -[\alpha = 1]; \\[4pt]
\delta_o(\alpha) = \begin{cases} \operatorname{sign}(\alpha_o - \alpha_n)[\alpha_o \mathbin{\&} \alpha_n = 0], & \text{nếu } \alpha \mathbin{\&} 1 = 1; \\ \operatorname{sign}(\alpha_o - \alpha_w)[\alpha_o \mathbin{\&} \alpha_w = 0], & \text{nếu } \alpha \mathbin{\&} 1 = 0. \end{cases}
\end{gathered} \tag{153}$$

(Xem hình minh họa bên dưới.) Các phép toán trên bit giờ đây cho phép ta lướt khắp toàn bộ mặt phẳng hyperbol một cách dễ dàng. Mặt khác, ta cũng có thể bỏ qua các tọa độ $y$ khi di chuyển, qua đó cuộn quanh một "hình trụ hyperbol" gồm các ngũ giác; các tọa độ $\alpha$ xác định một đa đồ thị thú vị trên tập hợp tất cả các mã negaFibonacci, trong đó mọi đỉnh đều có bậc bằng $5$.

![Mặt phẳng hyperbol với các tọa độ (alpha, y) (154)](../../assets/vol4a/fig_p171_eq154.png)

$$\tag{154}$$

### Đồ họa bitmap.

Viết những chương trình xử lý hình ảnh và hình khối là một việc rất thú vị, bởi vì chúng huy động cả bán cầu não trái lẫn bán cầu não phải của chúng ta cùng một lúc. Khi làm việc với dữ liệu hình ảnh, kết quả thu được có thể vô cùng cuốn hút ngay cả khi trong mã nguồn của chúng ta đang có lỗi.

Cuốn sách mà bạn đang đọc được sắp chữ bởi phần mềm xử lý mỗi trang như một ma trận khổng lồ gồm các số 0 và 1, được gọi là "raster" hay "bitmap", chứa hàng triệu phần tử ảnh hình vuông gọi là "pixel" (điểm ảnh). Các raster này được truyền tới máy in, làm cho những chấm mực nhỏ li ti được đặt vào bất cứ nơi nào xuất hiện số 1 trong ma trận. Các tính chất vật lý của mực và giấy khiến cho những cụm chấm nhỏ đó trông giống như những đường cong mượt mà; nhưng độ vuông vức cơ bản của mỗi pixel sẽ lộ rõ nếu ta phóng đại hình ảnh lên mười lần, như ở chữ cái 'A' được thể hiện trong Hình 15(a).

Với các phép toán trên bit, ta có thể tạo ra những hiệu ứng đặc biệt như "custering" (khoét rỗng kiểu Custer), trong đó các pixel đen biến mất khi chúng bị bao vây ở mọi phía:

![Hình 15. Chữ cái A, trước và sau khi thực hiện custering.](../../assets/vol4a/fig15_custering_a.png)

<!-- [Vol. 4A | Book Page 172 | PDF Page 189] -->
<a id="page-172"></a>

Phép toán này, được giới thiệu bởi R. A. Kirsch, L. Cahn, C. Ray, và G. H. Urban [*Proc. Eastern Joint Computer Conf.* **12** (1957), 221–229], có thể được biểu diễn dưới dạng

$$\operatorname{custer}(X) \;=\; X \mathbin{\&} {\sim}\bigl((X \mathbin{\lor\!\!\!\lor} 1) \mathbin{\&} (X \gg 1) \mathbin{\&} (X \ll 1) \mathbin{\&} (X \mathbin{\land\!\!\!\land} 1)\bigr), \tag{155}$$

trong đó '$X \mathbin{\lor\!\!\!\lor} 1$' và '$X \mathbin{\land\!\!\!\land} 1$' lần lượt biểu thị kết quả của việc dịch bitmap $X$ xuống dưới hoặc lên trên một hàng. Ta hãy viết

$$X_{\text{N}} = X \mathbin{\lor\!\!\!\lor} 1, \quad X_{\text{W}} = X \gg 1, \quad X_{\text{E}} = X \ll 1, \quad X_{\text{S}} = X \mathbin{\land\!\!\!\land} 1 \tag{156}$$

cho các phép dịch 1 pixel của một bitmap $X$. Khi đó, chẳng hạn, biểu thức ký hiệu '$X_{\text{N}} \mathbin{\&} (X_{\text{S}} \mid \overline{X_{\text{E}}})$' có giá trị bằng 1 tại những vị trí pixel có ô lân cận phía bắc màu đen, và đồng thời có hoặc một ô lân cận màu đen ở phía nam hoặc một ô lân cận màu trắng ở phía đông. Với các ký hiệu viết tắt này, (155) có dạng

$$\operatorname{custer}(X) \;=\; X \mathbin{\&} {\sim}(X_{\text{N}} \mathbin{\&} X_{\text{W}} \mathbin{\&} X_{\text{E}} \mathbin{\&} X_{\text{S}}), \tag{157}$$

cũng có thể được viết là $X \mathbin{\&} (\overline{X_{\text{N}}} \mid \overline{X_{\text{W}}} \mid \overline{X_{\text{E}}} \mid \overline{X_{\text{S}}})$.

Mỗi pixel có bốn "ô lân cận kiểu xe" ("rook-neighbors"), cùng chung với nó một cạnh ở phía trên, bên trái, bên phải hoặc phía dưới. Nó cũng có tám "ô lân cận kiểu vua" ("king-neighbors"), cùng chung với nó ít nhất một điểm góc. Ví dụ, các ô lân cận kiểu vua nằm ở phía đông bắc của tất cả các pixel trong một bitmap $X$ có thể được ký hiệu là $X_{\text{NE}}$, tương đương với $(X_{\text{N}})_{\text{E}}$ trong đại số pixel. Lưu ý rằng ta cũng có $X_{\text{NE}} = (X_{\text{E}})_{\text{N}}$.

Một *ô-tô-mát tế bào* (*cellular automaton*) $3 \times 3$ là một mảng các pixel biến đổi động thông qua một dãy các phép biến đổi cục bộ, tất cả được thực hiện đồng thời: Trạng thái của mỗi pixel tại thời điểm $t + 1$ phụ thuộc hoàn toàn vào trạng thái của nó tại thời điểm $t$ và trạng thái của các ô lân cận kiểu vua của nó tại thời điểm đó. Như vậy, ô-tô-mát xác định một dãy các bitmap $X^{(0)}, X^{(1)}, X^{(2)}, \dots$ xuất phát từ một trạng thái ban đầu cho trước bất kỳ $X^{(0)}$, trong đó

$$X^{(t+1)} \;=\; f\bigl(X_{\text{NW}}^{(t)}, X_{\text{N}}^{(t)}, X_{\text{NE}}^{(t)}, X_{\text{W}}^{(t)}, X^{(t)}, X_{\text{E}}^{(t)}, X_{\text{SW}}^{(t)}, X_{\text{S}}^{(t)}, X_{\text{SE}}^{(t)}\bigr) \tag{158}$$

và $f$ là một hàm Boole trên bit bất kỳ của chín biến. Những mẫu hình kỳ thú thường nảy sinh theo cách này. Chẳng hạn, sau khi Martin Gardner giới thiệu trò chơi Life của John Conway với thế giới vào năm 1970, có lẽ thời gian máy tính được dành để nghiên cứu các hệ quả của nó còn nhiều hơn bất kỳ tác vụ tính toán nào khác trong suốt vài năm tiếp theo — mặc dù những người thanh toán hóa đơn máy tính hiếm khi được biết điều đó! (Xem bài tập 167.)

Có $2^{512}$ hàm Boole của chín biến, do đó có $2^{512}$ ô-tô-mát tế bào $3 \times 3$ khác nhau. Nhiều ô-tô-mát trong số đó là tầm thường, nhưng hầu hết chúng có lẽ có hành vi phức tạp đến mức con người không tài nào hiểu nổi. May mắn thay, cũng có nhiều trường hợp tỏ ra hữu ích trong thực tế — và dễ biện minh về mặt kinh tế hơn nhiều so với việc mô phỏng một trò chơi.

Ví dụ, các thuật toán nhận dạng ký tự chữ cái, dấu vân tay, hoặc các mẫu hình tương tự thường sử dụng một quy trình "làm mảnh" ("thinning"), giúp loại bỏ các pixel đen dư thừa và rút gọn mỗi thành phần của hình ảnh về một khung xương cơ sở tương đối đơn giản để phân tích. Nhiều tác giả đã đề xuất các ô-tô-mát tế bào cho bài toán này, bắt đầu từ D. Rutovitz [*J. Royal Stat. Society* **A129** (1966), 512–513], người đã gợi ý một sơ đồ $4 \times 4$. Nhưng các thuật toán song song vốn nổi tiếng là tinh vi và dễ sai sót, nên các khiếm khuyết thường lộ ra sau khi nhiều phương pháp đã

<!-- [Vol. 4A | Book Page 173 | PDF Page 190] -->
<a id="page-173"></a>

![Hình 16. Ví dụ về kết quả của ô-tô-mát 3x3 của Guo và Hall để làm mảnh các thành phần của một bitmap. (Các pixel "rỗng" ban đầu có màu đen.)](../../assets/vol4a/fig16_guo_hall_thinning.png)

được công bố. Chẳng hạn, ít nhất hai trong số các pixel đen trong một thành phần như $\boxdot$ cần phải được loại bỏ, thế nhưng một sơ đồ đối xứng sẽ xóa nhầm cả bốn pixel.

Một lời giải thỏa đáng cho bài toán làm mảnh cuối cùng đã được tìm ra bởi Z. Guo và R. W. Hall [*CACM* **32** (1989), 359–373, 759], sử dụng một ô-tô-mát $3 \times 3$ áp dụng luân phiên các quy tắc khác nhau ở các bước lẻ và bước chẵn. Xét hàm

$$f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}) = x \land \lnot g(x_{\text{NW}}, \dots, x_{\text{W}}, x_{\text{E}}, \dots, x_{\text{SE}}), \tag{159}$$

trong đó $g = 1$ chỉ ở 37 cấu hình sau đây bao quanh một pixel đen:

![37 cấu hình bao quanh một pixel đen](../../assets/vol4a/fig_p173_37_configs.png)

Sau đó ta sử dụng (158), nhưng thay $f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$ bằng phép quay $180^\circ$ của nó là $f(x_{\text{SE}}, x_{\text{S}}, x_{\text{SW}}, x_{\text{E}}, x, x_{\text{W}}, x_{\text{NE}}, x_{\text{N}}, x_{\text{NW}})$ ở các bước đánh số chẵn. Quy trình dừng lại khi hai chu kỳ liên tiếp không tạo ra sự thay đổi nào.

Với quy tắc này, Guo và Hall đã chứng minh rằng ô-tô-mát $3 \times 3$ sẽ bảo toàn cấu trúc liên thông của hình ảnh, theo một nghĩa mạnh mà ta sẽ thảo luận dưới đây. Hơn nữa, thuật toán của họ hiển nhiên giữ nguyên một hình ảnh nếu nó đã mảnh đến mức không chứa ba pixel nào đôi một là ô lân cận kiểu vua của nhau. Mặt khác, nó thường thành công trong việc "lọc bỏ phần thịt khỏi phần xương" của mỗi thành phần đen, như được minh họa trong Hình 16. Kết quả làm mảnh thậm chí còn mảnh hơn một chút trong một số trường hợp nhất định nếu ta thêm bốn cấu hình bổ sung

![Bốn cấu hình bổ sung (160)](../../assets/vol4a/fig_p173_eq160.png)

$$\tag{160}$$

vào 37 cấu hình liệt kê ở trên. Trong cả hai trường hợp, hàm $g$ đều có thể được tính bằng một chuỗi Boole có độ dài 25. (Xem các bài tập 170–172.)

Tổng quát, các pixel đen của một hình ảnh có thể được nhóm thành các phân đoạn hoặc các thành phần *liên thông kiểu vua* (*kingwise connected*), theo nghĩa là bất kỳ pixel đen nào cũng có thể đi tới được từ bất kỳ pixel nào khác trong cùng thành phần của nó qua một dãy các nước đi của quân vua đi qua các pixel đen. Các pixel trắng cũng tạo thành các thành phần, nhưng là *liên thông kiểu xe* (*rookwise connected*): Hai ô trắng bất kỳ của một thành phần đều có thể đi tới nhau qua các nước đi của quân xe mà không chạm vào bất cứ ô đen nào. Tốt nhất là nên sử dụng hai kiểu liên thông khác nhau cho màu trắng và màu đen, nhằm bảo toàn các khái niệm tôpô "bên trong" và "bên ngoài" quen thuộc trong hình học liên tục [xem A. Rosenfeld, *JACM* **17** (1970), 146–160]. Nếu ta tưởng tượng rằng các điểm góc của một raster có màu đen, thì một đường cong màu đen mỏng vô hạn có thể băng qua giữa các pixel tại một góc, nhưng một đường cong màu trắng thì không thể. (Ta cũng có thể tưởng tượng các điểm góc có màu trắng, điều đó sẽ dẫn đến tính liên thông kiểu xe cho màu đen và tính liên thông kiểu vua cho màu trắng.)

<!-- [Vol. 4A | Book Page 174 | PDF Page 191] -->
<a id="page-174"></a>

![Hình 17. Sự co nhỏ của chú mèo Cheshire (a)-(c)](../../assets/vol4a/fig17_abc_cheshire_cat.png)

Một thuật toán thú vị để thu nhỏ một bức ảnh trong khi vẫn bảo toàn tính liên thông của nó, ngoại trừ việc các pixel đen hoặc trắng cô lập sẽ biến mất, đã được trình bày bởi S. Levialdi trong *CACM* **15** (1972), 7–10; một thuật toán tương đương, nhưng đảo ngược hai màu đen và trắng, cũng đã xuất hiện trong luận án Tiến sĩ của T. Beyer (M.I.T., 1969). Ý tưởng là sử dụng một ô-tô-mát tế bào với hàm chuyển trạng thái đơn giản

$$f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}) = \bigl(x \land (x_{\text{W}} \lor x_{\text{SW}} \lor x_{\text{S}})\bigr) \lor (x_{\text{W}} \land x_{\text{S}}) \tag{161}$$

tại mỗi bước. Công thức này thực chất là một quy tắc $2 \times 2$, nhưng ta vẫn cần một cửa sổ $3 \times 3$ nếu muốn theo dõi các trường hợp khi một thành phần chỉ gồm một pixel biến mất.

Ví dụ, bức ảnh $25 \times 30$ vẽ chú mèo Cheshire trong Hình 17(a) có bảy thành phần đen liên thông kiểu vua: đường viền đầu, hai lỗ tai, hai con mắt, cái mũi và nụ cười. Kết quả sau một lần áp dụng (161) được thể hiện trong Hình 17(b): Bảy thành phần vẫn còn đó, nhưng có một điểm cô lập ở một bên tai, và lỗ tai bên kia sẽ trở nên cô lập sau bước tiếp theo. Do đó Hình 17(c) chỉ còn năm thành phần. Sau sáu bước chú mèo mất đi cái mũi, và ngay cả nụ cười cũng sẽ biến mất tại thời điểm 14. Đáng buồn thay, mẩu cuối cùng của chú mèo sẽ tan biến trong bước thứ 46.

Nhiều nhất là $M + N - 1$ bước chuyển sẽ xóa sạch bất kỳ bức ảnh $M \times N$ nào, bởi vì đường chéo tây bắc–đông nam thấp nhất còn nhìn thấy được luôn dịch chuyển không ngừng lên phía trên sau mỗi lần biến đổi. Các bài tập 176 và 177 chứng minh rằng các thành phần khác nhau sẽ không bao giờ nhập vào nhau hay gây nhiễu lẫn nhau.

Tất nhiên phương pháp tế bào với thời gian bậc ba này không phải là cách nhanh nhất để đếm hoặc nhận diện các thành phần của một bức ảnh. Thực tế ta có thể thực hiện công việc đó một cách "trực tuyến" ("online"), trong khi chỉ xem xét một hình ảnh lớn từng hàng một, mà không cần bận tâm lưu giữ toàn bộ các hàng đã xem trước đó trong bộ nhớ nếu ta không có ý định nhìn lại chúng nữa.

Trong khi phân tích các thành phần, ta cũng có thể tiện thể ghi nhận luôn mối quan hệ giữa chúng. Hãy giả sử rằng chỉ có hữu hạn pixel đen xuất hiện. Khi đó có một thành phần vô hạn các pixel trắng được gọi là *nền* (*background*). Các thành phần đen kề với nền tạo nên các *đối tượng* (*objects*) chính của hình ảnh. Và đến lượt mình, các đối tượng này có thể có các *lỗ thủng* (*holes*), đóng vai trò làm nền cho một mức các đối tượng khác, và cứ thế tiếp tục. Như vậy, các thành phần liên thông của bất kỳ bức ảnh hữu hạn nào cũng tạo thành một hệ phân cấp — một cây có hướng, có gốc tại nền. Các thành phần đen xuất hiện ở các mức đánh số lẻ của cây này, còn các thành phần trắng xuất hiện ở các mức đánh số chẵn, luân phiên giữa

<!-- [Vol. 4A | Book Page 175 | PDF Page 192] -->
<a id="page-175"></a>

![Hình 17. Sự co nhỏ của chú mèo Cheshire (d)-(f) bằng cách lặp lại phép biến đổi của Levialdi.](../../assets/vol4a/fig17_def_cheshire_cat.png)

tính liên thông kiểu vua và kiểu xe. Mỗi thành phần ngoại trừ nền đều bị *bao quanh* (*surrounded*) bởi nút cha của nó. Các thành phần không có nút con được gọi là *đơn liên* (*simply connected*).

Ví dụ, dưới đây là các thành phần của chú mèo Cheshire, được gán nhãn bằng các chữ số cho các pixel trắng và bằng các chữ cái cho các pixel đen, cùng với cây có hướng tương ứng:

![Các thành phần của chú mèo Cheshire và cây có hướng (162)](../../assets/vol4a/fig_p175_eq162.png)

$$\tag{162}$$

Trong suốt quá trình co nhỏ ở Hình 17, các thành phần biến mất theo thứ tự $\mathbf{C}, \{\mathbf{B}, \text{2}, \text{3}\}$ (tất cả cùng ở thời điểm 3), $\mathbf{F}, \mathbf{E}, \mathbf{D}, \mathbf{G}, \text{1}, \mathbf{A}$.

Giả sử ta muốn phân tích các thành phần của một bức ảnh như vậy bằng cách đọc từng hàng một. Sau khi ta đã xem qua bốn hàng, kết quả tạm thời tính đến lúc đó sẽ là

![Bốn hàng đầu tiên của các thành phần chú mèo Cheshire và cây (163)](../../assets/vol4a/fig_p175_eq163.png)

$$\tag{163}$$

và ta đã sẵn sàng để quét hàng thứ năm. Một phép so sánh giữa hàng bốn và hàng năm khi đó sẽ cho thấy rằng $\mathbf{B}$ và $\mathbf{C}$ cần phải hợp nhất vào $\mathbf{A}$, nhưng đồng thời các thành phần mới $\mathbf{B}$ và $\text{3}$ cũng cần được khởi tạo. Bài tập 179 chứa đầy đủ chi tiết về một thuật toán giàu tính gợi mở giúp cập nhật chính xác cây hiện hành khi các hàng mới được đưa vào. Các thông tin bổ sung cũng có thể được tính toán ngay trong lúc chạy: Chẳng hạn, ta có thể xác định diện tích của mỗi thành phần, vị trí của pixel đầu tiên và pixel cuối cùng của nó, hình chữ nhật bao nhỏ nhất, và/hoặc trọng tâm của nó.

<!-- [Vol. 4A | Book Page 176 | PDF Page 193] -->
<a id="page-176"></a>

### \*Tô đặc vùng (Filling).

Hãy hoàn tất chuyến dạo chơi nhanh qua đồ họa raster bằng cách xem xét làm thế nào để tô đặc các miền được giới hạn bởi các đường thẳng và/hoặc các đường cong đơn giản. Những thuật toán đặc biệt hiệu quả luôn sẵn có khi các đường cong được xây dựng từ các "thiết diện conic" ("conic sections") — đường tròn, elip, parabol, hoặc hyperbol, giống như trong hình học cổ điển.

Để giữ đúng truyền thống hình học, chúng ta sẽ sử dụng hệ tọa độ Descartes $(x, y)$ trong phần thảo luận tiếp theo, thay vì nói về các hàng hay các cột pixel: Tăng $x$ có nghĩa là di chuyển sang phải, trong khi tăng $y$ sẽ di chuyển lên trên. Quan trọng hơn, ta sẽ tập trung vào các *cạnh* nằm giữa các pixel hình vuông, thay vì vào bản thân các pixel. Các cạnh chạy giữa các điểm nguyên $(x, y)$ và $(x', y')$ của mặt phẳng khi $|x - x'| + |y - y'| = 1$. Mỗi pixel được bao bởi bốn cạnh $(x, y) \text{ --- } (x - 1, y) \text{ --- } (x - 1, y - 1) \text{ --- } (x, y - 1) \text{ --- } (x, y)$. Kinh nghiệm đã chỉ ra rằng các thuật toán tô đặc đường viền trở nên đơn giản hơn và nhanh hơn khi ta tập trung vào các bước chuyển qua cạnh giữa màu trắng và màu đen, thay vì vào các pixel đen của một đường biên đã qua bước custer hóa. (Xem, chẳng hạn, phần thảo luận của B. D. Ackland và N. Weste trong *IEEE Trans.* **C-30** (1981), 41–48.)

Xét một đường cong liên tục $z(t) = \bigl(x(t), y(t)\bigr)$ được vạch ra khi $t$ biến thiên từ $0$ đến $1$. Ta giả sử rằng đường cong không tự cắt chính nó với $0 \le t < 1$, và $z(0) = z(1)$. Định lý đường cong Jordan nổi tiếng [C. Jordan, *Cours d'analyse* **3** (1887), 587–594; O. Veblen, *Trans. Amer. Math. Soc.* **6** (1905), 83–98] phát biểu rằng mọi đường cong như vậy đều chia mặt phẳng thành hai miền, được gọi là miền trong và miền ngoài. Ta có thể "số hóa" ("digitize") $z(t)$ bằng cách buộc nó phải đi dọc theo các cạnh nằm giữa các pixel; khi đó ta thu được một xấp xỉ trong đó các pixel bên trong có màu đen còn các pixel bên ngoài có màu trắng. Quá trình số hóa này về bản chất thay thế đường cong ban đầu bằng dãy các điểm nguyên

$$\operatorname{round}\bigl(z(t)\bigr) \;=\; \bigl(\lfloor x(t) + \tfrac{1}{2} \rfloor, \lfloor y(t) + \tfrac{1}{2} \rfloor\bigr), \qquad \text{với } 0 \le t \le 1. \tag{164}$$

Đường cong có thể được làm nhiễu đi một chút, nếu cần, sao cho $z(t)$ không bao giờ đi qua *đúng chính xác* tâm của một pixel. Khi đó đường cong đã số hóa sẽ thực hiện các bước rời rạc dọc theo các cạnh pixel khi $t$ tăng lên; và một pixel nằm bên trong hình số hóa khi và chỉ khi tâm của nó nằm bên trong đường cong liên tục ban đầu $\{z(t) \mid 0 \le t \le 1\}$.

Ví dụ, các phương trình $x(t) = 20 \cos 2\pi t$ và $y(t) = 10 \sin 2\pi t$ xác định một đường elip. Hình số hóa của nó, $\operatorname{round}\bigl(z(t)\bigr)$, bắt đầu tại $(20, 0)$ khi $t = 0$, sau đó nhảy sang $(20, 1)$ khi $t \approx .008$ và $10 \sin 2\pi t = 0.5$. Tiếp theo nó tiến tới các điểm $(20, 2)$, $(19, 2)$, $(19, 3)$, $(19, 4)$, $(18, 4)$, $\dots$, $(20, -1)$, $(20, 0)$, khi $t$ tăng qua các giá trị $.024, .036, .040, .057, .062, \dots, .976, .992$:

![Elip đã số hóa (165)](../../assets/vol4a/fig_p176_eq165.png)

$$\tag{165}$$

Các cạnh ngang của một đường biên như vậy được biểu diễn một cách thuận tiện bởi các véctơ bit $H(y)$ ứng với mỗi $y$; chẳng hạn, $H(10) = \dots 000000111111111111000000 \dots$ và $H(9) = \dots 011111000000000000111110 \dots$ trong (165). Nếu hình elip được tô đặc

<!-- [Vol. 4A | Book Page 177 | PDF Page 194] -->
<a id="page-177"></a>

bằng màu đen để thu được một bitmap $B$, thì các véctơ $H$ đánh dấu các chỗ chuyển tiếp giữa màu đen và màu trắng, vì vậy ta có hệ thức ký hiệu

$$H \;=\; B \oplus (B \mathbin{\land\!\!\!\land} 1). \tag{166}$$

Ngược lại, rất dễ để thu được $B$ khi biết trước các véctơ $H$:

$$\begin{aligned}
B(y) &= H(y_{\max}) \oplus H(y_{\max - 1}) \oplus \cdots \oplus H(y + 1) \\
&= H(y_{\min}) \oplus H(y_{\min + 1}) \oplus \cdots \oplus H(y).
\end{aligned} \tag{167}$$

Lưu ý rằng $H(y_{\min}) \oplus H(y_{\min + 1}) \oplus \cdots \oplus H(y_{\max})$ là véctơ không, bởi vì mỗi bitmap đều có màu trắng ở cả phía trên cùng lẫn phía dưới cùng. Lưu ý thêm rằng các véctơ cạnh *dọc* tương tự $V(x)$ là dư thừa: Chúng thỏa mãn các công thức $V = B \oplus (B \ll 1)$ và $B = V^\oplus$ (xem bài tập 36), nhưng ta không cần bận tâm theo dõi chúng.

Các thiết diện conic dễ xử lý hơn hầu hết các đường cong khác, bởi vì ta có thể dễ dàng khử tham số $t$. Chẳng hạn, đường elip dẫn tới (165) có thể được xác định bởi phương trình $(x/20)^2 + (y/10)^2 = 1$, thay vì sử dụng các hàm sin và cosin. Do đó pixel $(x, y)$ sẽ có màu đen khi và chỉ khi điểm tâm $(x - \frac{1}{2}, y - \frac{1}{2})$ của nó nằm bên trong elip, tức là khi và chỉ khi $(x - \frac{1}{2})^2 / 400 + (y - \frac{1}{2})^2 / 100 - 1 < 0$.

Tổng quát, mọi thiết diện conic đều là tập hợp các điểm mà tại đó $F(x, y) = 0$, với $F$ là một dạng toàn phương thích hợp. Vì thế luôn có một dạng toàn phương

$$Q(x, y) \;=\; F(x - \tfrac{1}{2}, y - \tfrac{1}{2}) \;=\; ax^2 + bxy + cy^2 + dx + ey + f \tag{168}$$

nhận giá trị âm tại điểm nguyên $(x, y)$ khi và chỉ khi pixel $(x, y)$ nằm về một phía cho trước của đường cong đã số hóa.

Vì mục đích thực hành, ta có thể giả sử rằng các hệ số $(a, b, \dots, f)$ của $Q$ là các số nguyên không quá lớn. Khi đó ta gặp may, bởi vì giá trị chính xác của $Q(x, y)$ rất dễ tính. Thực vậy, như đã được chỉ ra bởi M. L. V. Pitteway [*Comp. J.* **10** (1967), 282–289], có một "thuật toán ba thanh ghi" rất đẹp giúp ta có thể nhanh chóng lần theo các điểm biên: Giả sử $x$ và $y$ là các số nguyên, và giả sử ta đã có các giá trị của $Q(x, y)$, $Q_x(x, y)$, và $Q_y(x, y)$ trong ba thanh ghi $(Q, Q_x, Q_y)$, trong đó

$$Q_x(x, y) = 2ax + by + d \qquad \text{và} \qquad Q_y(x, y) = bx + 2cy + e \tag{169}$$

là $\frac{\partial}{\partial x}Q$ và $\frac{\partial}{\partial y}Q$. Khi đó ta có thể di chuyển sang bất kỳ điểm nguyên kề cạnh nào, bởi vì

$$\begin{aligned}
Q(x \pm 1, y) &= Q(x, y) \pm Q_x(x, y) + a, & Q(x, y \pm 1) &= Q(x, y) \pm Q_y(x, y) + c, \\
Q_x(x \pm 1, y) &= Q_x(x, y) \pm 2a, & Q_x(x, y \pm 1) &= Q_x(x, y) \pm b, \\
Q_y(x \pm 1, y) &= Q_y(x, y) \pm b; & Q_y(x, y \pm 1) &= Q_y(x, y) \pm 2c.
\end{aligned} \tag{170}$$

Hơn nữa, ta có thể chia đường viền thành các mảnh riêng biệt, mà trên mỗi mảnh đó $x(t)$ và $y(t)$ đều đơn điệu. Ví dụ, khi đường elip (165) đi từ $(20, 0)$ đến $(0, 10)$, giá trị của $x$ giảm xuống trong khi $y$ tăng lên; do đó ta chỉ cần di chuyển từ $(x, y)$ sang $(x - 1, y)$ hoặc sang $(x, y + 1)$. Nếu các thanh ghi $(Q, R, S)$ lần lượt lưu giữ $(Q, Q_x - a, Q_y + c)$, thì một bước di chuyển sang $(x - 1, y)$ chỉ đơn giản là đặt $Q \leftarrow Q - R$, $R \leftarrow R - 2a$, và $S \leftarrow S - b$; một bước di chuyển sang $(x, y + 1)$ cũng nhanh y hệt như vậy. Nếu làm cẩn thận, ý tưởng này dẫn tới một cách nhanh đến chóng mặt để tìm ra các cạnh đã số hóa chính xác của hầu như bất kỳ đường cong conic nào.


<!-- [Vol. 4A | Book Page 178 | PDF Page 195] -->
<a id="page-178"></a>

Ví dụ, dạng toàn phương $Q(x, y)$ cho elip (165) là $4x^2 + 16y^2 - (4x + 16y + 1595)$, khi ta quy nguyên các hệ số của nó. Ta có $Q(20, 0) = F(19.5, -0.5) = -75$ và $Q(21, 0) = +85$; do đó pixel $(20, 0)$, có tâm là $(19.5, -0.5)$, nằm bên trong elip, nhưng pixel $(21, 0)$ thì không. Hãy phóng to lại gần hơn:

![Lưới phóng to với các giá trị Q cho elip (171)](../../assets/vol4a/fig_p178_eq171.png)

$$\tag{171}$$

Đường biên có thể được suy ra mà không cần kiểm tra $Q$ tại quá nhiều điểm. Thực tế, ta không cần nhìn vào $Q(21, 0)$, bởi vì ta biết rằng tất cả các cạnh giữa $(20, 0)$ và $(0, 10)$ đều phải đi lên trên hoặc sang bên trái. Trước hết ta kiểm tra $Q(20, 1)$ và thấy nó âm ($-75$); vì vậy ta đi lên trên. Đồng thời $Q(20, 2)$ cũng âm ($-43$), nên ta lại đi lên trên lần nữa. Sau đó ta kiểm tra $Q(20, 3)$, và thấy nó dương ($21$); vì vậy ta đi sang trái. Và cứ thế tiếp tục. Chỉ có các giá trị $Q$ là $-75, -43, 21, -131, -35, 93, -51, \dots$ mới thực sự cần được kiểm tra, nếu ta đã thiết lập phương pháp ba thanh ghi một cách hợp lý.

**Thuật toán T** (*Thuật toán ba thanh ghi cho các đường conic*). Cho hai điểm nguyên $(x, y)$ và $(x', y')$, cùng một dạng toàn phương nguyên $Q$ như trong (168), thuật toán này quyết định cách số hóa một phần của thiết diện conic xác định bởi $F(x, y) = 0$, trong đó $F(x, y) = Q(x + \frac{1}{2}, y + \frac{1}{2})$. Nó tạo ra $|x' - x|$ cạnh ngang và $|y' - y|$ cạnh dọc, hợp thành một đường đi từ $(x, y)$ đến $(x', y')$. Ta giả sử rằng
- i) Tồn tại các điểm giá trị thực $(\xi, \eta)$ và $(\xi', \eta')$ sao cho $F(\xi, \eta) = F(\xi', \eta') = 0$.
- ii) Đường cong đi từ $(\xi, \eta)$ đến $(\xi', \eta')$ một cách đơn điệu theo cả hai tọa độ.
- iii) $x = \lfloor \xi + \frac{1}{2} \rfloor$, $y = \lfloor \eta + \frac{1}{2} \rfloor$, $x' = \lfloor \xi' + \frac{1}{2} \rfloor$, và $y' = \lfloor \eta' + \frac{1}{2} \rfloor$.
- iv) Nếu ta đi dọc theo đường cong từ $(\xi, \eta)$ đến $(\xi', \eta')$, ta thấy $F < 0$ ở phía bên trái của mình.
- v) Không có cạnh nào của lưới nguyên chứa hai nghiệm của $Q$ (xem bài tập 183).

- **T1.** [Khởi tạo.] Nếu $x = x'$, chuyển sang bước T11; nếu $y = y'$, chuyển sang bước T10. Nếu $x < x'$ và $y < y'$, đặt $Q \leftarrow Q(x + 1, y + 1)$, $R \leftarrow Q_x(x + 1, y + 1) + a$, $S \leftarrow Q_y(x + 1, y + 1) + c$, rồi chuyển sang bước T2. Nếu $x < x'$ và $y > y'$, đặt $Q \leftarrow Q(x + 1, y)$, $R \leftarrow Q_x(x + 1, y) + a$, $S \leftarrow Q_y(x + 1, y) - c$, rồi chuyển sang bước T3. Nếu $x > x'$ và $y < y'$, đặt $Q \leftarrow Q(x, y + 1)$, $R \leftarrow Q_x(x, y + 1) - a$, $S \leftarrow Q_y(x, y + 1) + c$, rồi chuyển sang bước T4. Nếu $x > x'$ và $y > y'$, đặt $Q \leftarrow Q(x, y)$, $R \leftarrow Q_x(x, y) - a$, $S \leftarrow Q_y(x, y) - c$, rồi chuyển sang bước T5.
- **T2.** [Sang phải hoặc lên trên.] Nếu $Q < 0$, thực hiện T9; ngược lại thực hiện T6. Lặp lại cho đến khi bị ngắt.
- **T3.** [Xuống dưới hoặc sang phải.] Nếu $Q < 0$, thực hiện T7; ngược lại thực hiện T9. Lặp lại cho đến khi bị ngắt.

<!-- [Vol. 4A | Book Page 179 | PDF Page 196] -->
<a id="page-179"></a>

- **T4.** [Lên trên hoặc sang trái.] Nếu $Q < 0$, thực hiện T6; ngược lại thực hiện T8. Lặp lại cho đến khi bị ngắt.
- **T5.** [Sang trái hoặc xuống dưới.] Nếu $Q < 0$, thực hiện T8; ngược lại thực hiện T7. Lặp lại cho đến khi bị ngắt.
- **T6.** [Di chuyển lên trên.] Tạo cạnh $(x, y) \text{ --- } (x, y + 1)$, sau đó đặt $y \leftarrow y + 1$. Ngắt sang bước T10 nếu $y = y'$; ngược lại đặt $Q \leftarrow Q + S$, $R \leftarrow R + b$, $S \leftarrow S + 2c$.
- **T7.** [Di chuyển xuống dưới.] Tạo cạnh $(x, y) \text{ --- } (x, y - 1)$, sau đó đặt $y \leftarrow y - 1$. Ngắt sang bước T10 nếu $y = y'$; ngược lại đặt $Q \leftarrow Q - S$, $R \leftarrow R - b$, $S \leftarrow S - 2c$.
- **T8.** [Di chuyển sang trái.] Tạo cạnh $(x, y) \text{ --- } (x - 1, y)$, sau đó đặt $x \leftarrow x - 1$. Ngắt sang bước T11 nếu $x = x'$; ngược lại đặt $Q \leftarrow Q - R$, $R \leftarrow R - 2a$, $S \leftarrow S - b$.
- **T9.** [Di chuyển sang phải.] Tạo cạnh $(x, y) \text{ --- } (x + 1, y)$, sau đó đặt $x \leftarrow x + 1$. Ngắt sang bước T11 nếu $x = x'$; ngược lại đặt $Q \leftarrow Q + R$, $R \leftarrow R + 2a$, $S \leftarrow S + b$.
- **T10.** [Hoàn tất theo phương ngang.] Trong khi $x < x'$, tạo cạnh $(x, y) \text{ --- } (x + 1, y)$ và đặt $x \leftarrow x + 1$. Trong khi $x > x'$, tạo cạnh $(x, y) \text{ --- } (x - 1, y)$ và đặt $x \leftarrow x - 1$. Kết thúc thuật toán.
- **T11.** [Hoàn tất theo phương dọc.] Trong khi $y < y'$, tạo cạnh $(x, y) \text{ --- } (x, y + 1)$ và đặt $y \leftarrow y + 1$. Trong khi $y > y'$, tạo cạnh $(x, y) \text{ --- } (x, y - 1)$ và đặt $y \leftarrow y - 1$. Kết thúc thuật toán. $\blacksquare$

Ví dụ, khi thuật toán này được gọi với $(x, y) = (20, 0)$, $(x', y') = (0, 10)$, và $Q(x, y) = 4x^2 + 16y^2 - 4x - 16y - 1595$, nó sẽ tạo ra các cạnh $(20, 0) \text{ --- } (20, 1) \text{ --- } (20, 2) \text{ --- } (19, 2) \text{ --- } (19, 3) \text{ --- } (19, 4) \text{ --- } (18, 4) \text{ --- } (18, 5) \text{ --- } (17, 5) \text{ --- } (17, 6) \text{ --- } \cdots \text{ --- } (6, 9) \text{ --- } (6, 10)$, sau đó tiến thẳng một mạch tới $(0, 10)$. (Xem (165) và (171).) Bài tập 182 giải thích tại sao thuật toán hoạt động đúng.

Việc di chuyển sang trái ở bước T8 được cài đặt một cách thuận tiện bằng cách đặt $H(y) \leftarrow H(y) \oplus (1 \ll (x_{\max} - x))$, sử dụng các véctơ $H$ của (166) và (167). Việc di chuyển sang phải cũng tương tự, nhưng ta đặt $x \leftarrow x + 1$ trước. Bước T10 có thể đặt

$$H(y) \leftarrow H(y) \oplus \Bigl(\bigl(1 \ll (x_{\max} - \min(x, x'))\bigr) - \bigl(1 \ll (x_{\max} - \max(x, x'))\bigr)\Bigr); \tag{172}$$

nhưng đi từng bước một có lẽ cũng tốt không kém, bởi vì $|x' - x|$ thường nhỏ. Việc di chuyển lên trên hoặc xuống dưới không cần thực hiện thao tác nào, bởi vì các cạnh dọc là dư thừa.

Lưu ý rằng thuật toán chạy nhanh hơn đôi chút trong trường hợp đặc biệt khi $b = 0$; các đường tròn luôn thuộc về trường hợp này. Trường hợp thậm chí còn đặc biệt hơn nữa của các đường thẳng, khi $a = b = c = 0$, tất nhiên lại càng nhanh hơn; khi đó ta có một thuật toán *một thanh ghi* đơn giản (xem bài tập 185).

![Hình 18. Các pixel đổi từ trắng sang đen và ngược lại, tại các cạnh của các đường tròn đã số hóa.](../../assets/vol4a/fig18_digitized_circles.png)

Khi nhiều đường viền được tô đặc trong cùng một hình ảnh, sử dụng các véctơ $H$, giá trị của các pixel sẽ đổi giữa đen và trắng bất cứ khi nào ta đi cắt qua một số lẻ các cạnh. Hình 18 minh họa một phép lát mặt phẳng hyperbol bằng các tam giác đều $45^\circ$-$45^\circ$-$45^\circ$, thu được bằng cách chồng chập kết quả của hàng trăm lần áp dụng Thuật toán T.

<!-- [Vol. 4A | Book Page 180 | PDF Page 197] -->
<a id="page-180"></a>

![Hình 19. Các đường squine xác định đường viền bao ngoài của một chữ 'S'.](../../assets/vol4a/fig19_squines_s.png)

Thuật toán T chỉ áp dụng cho các đường cong conic. Nhưng đó không thực sự là một hạn chế trong thực tế, bởi vì hầu như mọi hình dạng mà ta từng cần vẽ đều có thể được xấp xỉ tốt bởi các "đường conic từng khúc" ("piecewise conics") được gọi là các spline Bézier bậc hai hay *squine*. Ví dụ, Hình 19 cho thấy một đường cong squine điển hình với 40 điểm $(z_0, z_1, \dots, z_{39}, z_{40})$, trong đó $z_{40} = z_0$. Các điểm đánh số chẵn $(z_0, z_2, \dots, z_{40})$ nằm trên đường cong; các điểm còn lại, $(z_1, z_3, \dots, z_{39})$, được gọi là các "điểm điều khiển" ("control points"), bởi vì chúng điều chỉnh độ uốn và độ cong cục bộ. Mỗi đoạn $S(z_{2j}, z_{2j+1}, z_{2j+2})$ bắt đầu tại điểm $z_{2j}$, đi theo hướng $z_{2j+1} - z_{2j}$. Nó kết thúc tại điểm $z_{2j+2}$, đi theo hướng $z_{2j+2} - z_{2j+1}$. Do đó nếu $z_{2j}$ nằm trên đường thẳng nối từ $z_{2j-1}$ đến $z_{2j+1}$, đường squine sẽ đi qua điểm $z_{2j}$ một cách trơn tru mà không đổi hướng.

Bài tập 186 định nghĩa chính xác $S(z_{2j}, z_{2j+1}, z_{2j+2})$, và bài tập 187 giải thích cách số hóa bất kỳ đường cong squine nào bằng cách sử dụng Thuật toán T. Miền bên trong các cạnh đã số hóa sau đó có thể được tô đặc bằng các pixel đen.

Nhân tiện, tác vụ *vẽ* các đường thẳng và đường cong trên một bitmap hóa ra lại khó hơn nhiều so với tác vụ *tô đặc* một đường viền đã số hóa, bởi vì ta muốn các nét chéo có cùng độ dày biểu kiến giống như các nét dọc và nét ngang. Một lời giải xuất sắc cho bài toán vẽ đường đã được tìm ra bởi John D. Hobby, *JACM* **36** (1989), 209–229.

### \*Tính toán không rẽ nhánh (Branchless computation).

Các máy tính hiện đại thường có xu hướng chậm lại khi một chương trình chứa các lệnh rẽ nhánh có điều kiện, bởi vì một luồng điều khiển không chắc chắn có thể gây cản trở cho mạch điện dự đoán nhìn trước (predictive lookahead circuitry). Do đó chúng ta đã sử dụng các lệnh gán có điều kiện của `MMIX` như `CSNZ` trong các chương trình kiểu như (56). Thật vậy, bốn lệnh như '`ADD z,y,1; SR t,u,2; CSNZ x,q,z; CSNZ v,q,t`' có lẽ chạy nhanh hơn so với đoạn mã tương đương chỉ gồm ba lệnh của chúng là

$$\texttt{BZ q,@+12; \ ADD x,y,1; \ SR v,u,2} \tag{173}$$

khi thời gian chạy thực tế được đo trên một cỗ máy có kiến trúc đường ống (pipeline) cao, mặc dù chi phí ước lượng theo quy tắc ngón tay cái của (173) chỉ là $3\upsilon$ theo Bảng 1.3.1$'$-1.

<!-- [Vol. 4A | Book Page 181 | PDF Page 198] -->
<a id="page-181"></a>

Các phép toán trên bit có thể giúp giảm bớt nhu cầu sử dụng các lệnh rẽ nhánh đắt đỏ. Ví dụ, nếu `MMIX` không có lệnh `CSNZ` thì ta có thể viết

$$\begin{array}{l}
\texttt{NEGU m,q; \ OR m,m,q; \ SR m,m,63;} \\
\texttt{ADD t,y,1; \ XOR t,t,x; \ AND t,t,m; \ XOR x,x,t;} \\
\texttt{SR t,u,2; \ XOR t,t,v; \ AND t,t,m; \ XOR v,v,t;}
\end{array} \tag{174}$$

ở đây dòng đầu tiên tạo ra mặt nạ $\texttt{m} = -[\texttt{q} \ne 0]$. Trên một số máy tính, mười một lệnh không rẽ nhánh này vẫn sẽ chạy nhanh hơn ba lệnh trong (173).

Vòng lặp bên trong của một thuật toán sắp xếp trộn cung cấp một ví dụ giàu tính minh họa. Giả sử ta muốn thực hiện lặp đi lặp lại các thao tác sau:

$$\begin{array}{l}
\text{Nếu } x_i < y_j\text{, đặt } z_k \leftarrow x_i,\ i \leftarrow i + 1\text{, và chuyển tới \textit{x\_done} nếu } i = i_{\max}. \\
\text{Ngược lại đặt } z_k \leftarrow y_j,\ j \leftarrow j + 1\text{, và chuyển tới \textit{y\_done} nếu } j = j_{\max}. \\
\text{Sau đó đặt } k \leftarrow k + 1\text{ và chuyển tới \textit{z\_done} nếu } k = k_{\max}.
\end{array}$$

Nếu ta cài đặt chúng theo cách "hiển nhiên", sẽ có bốn lệnh rẽ nhánh có điều kiện tham gia, trong đó có ba lệnh hoạt động trên mỗi đường đi qua vòng lặp:

$$\begin{array}{lll}
\texttt{1H} & \texttt{CMP \ t,xi,yj; BNN t,2F} & \text{Rẽ nhánh nếu } x_i \ge y_j. \\
& \texttt{STO \ xi,zbase,kk} & z_k \leftarrow x_i. \\
& \texttt{ADD \ ii,ii,8} & i \leftarrow i + 1. \\
& \texttt{BZ \ \ ii,X\_Done} & \text{Tới \textit{x\_done} nếu } i = i_{\max}. \\
& \texttt{LDO \ xi,xbase,ii} & \text{Nạp } x_i \text{ vào thanh ghi }\texttt{xi}. \\
& \texttt{JMP \ 3F} & \text{Nhập vào nhánh bên kia.} \\
\texttt{2H} & \texttt{STO \ yj,zbase,kk} & z_k \leftarrow y_j. \\
& \texttt{ADD \ jj,jj,8} & j \leftarrow j + 1. \\
& \texttt{BZ \ \ jj,Y\_Done} & \text{Tới \textit{y\_done} nếu } j = j_{\max}. \\
& \texttt{LDO \ yj,ybase,jj} & \text{Nạp } y_j \text{ vào thanh ghi }\texttt{yj}. \\
\texttt{3H} & \texttt{ADD \ kk,kk,8} & k \leftarrow k + 1. \\
& \texttt{PBNZ kk,1B} & \text{Lặp lại nếu } k \ne k_{\max}. \\
& \texttt{JMP \ Z\_Done} & \text{Tới \textit{z\_done}.} \quad \blacksquare
\end{array}$$

(Ở đây $\texttt{ii} = 8(i - i_{\max})$, $\texttt{jj} = 8(j - j_{\max})$, và $\texttt{kk} = 8(k - k_{\max})$; thừa số $8$ là cần thiết bởi vì $x_i$, $y_j$, và $z_k$ là các octabyte.) Bốn lệnh rẽ nhánh đó có thể được rút gọn xuống chỉ còn một:

$$\begin{array}{lll}
\texttt{1H} & \texttt{CMP \ t,xi,yj} & t \leftarrow \operatorname{sign}(x_i - y_j). \\
& \texttt{CSN \ yj,t,xi} & \texttt{yj} \leftarrow \min(x_i, y_j). \\
& \texttt{STO \ yj,zbase,kk} & z_k \leftarrow \texttt{yj}. \\
& \texttt{AND \ t,t,8} & t \leftarrow 8[x_i < y_j]. \\
& \texttt{ADD \ ii,ii,t} & i \leftarrow i + [x_i < y_j]. \\
& \texttt{LDO \ xi,xbase,ii} & \text{Nạp } x_i \text{ vào thanh ghi }\texttt{xi}. \\
& \texttt{XOR \ t,t,8} & t \leftarrow t \oplus 8. \\
& \texttt{ADD \ jj,jj,t} & j \leftarrow j + [x_i \ge y_j]. \\
& \texttt{LDO \ yj,ybase,jj} & \text{Nạp } y_j \text{ vào thanh ghi }\texttt{yj}. \\
& \texttt{ADD \ kk,kk,8} & k \leftarrow k + 1. \\
& \texttt{AND \ u,ii,jj; AND u,u,kk} & u \leftarrow \texttt{ii} \mathbin{\&} \texttt{jj} \mathbin{\&} \texttt{kk}. \\
& \texttt{PBN \ u,1B} & \text{Lặp lại nếu } i < i_{\max},\ j < j_{\max},\text{ và } k < k_{\max}. \quad \blacksquare
\end{array}$$

Khi vòng lặp dừng lại trong phiên bản này, ta có thể dễ dàng quyết định xem nên tiếp tục tại *x\_done*, *y\_done*, hay *z\_done*. Các lệnh này nạp cả $x_i$ lẫn $y_j$ từ bộ nhớ ở mỗi lần lặp, nhưng giá trị bị nạp dư thừa sẽ luôn có sẵn trong bộ nhớ đệm (cache).

<!-- [Vol. 4A | Book Page 182 | PDF Page 199] -->
<a id="page-182"></a>

### \*Các ứng dụng khác của MOR và MXOR.

Hãy khép lại phần nghiên cứu về các thao tác trên bit bằng cách xem xét hai phép toán được thiết kế chuyên biệt cho xử lý 64-bit. Hai lệnh `MOR` và `MXOR` của `MMIX`, mà về bản chất thực hiện phép nhân ma trận trên các ma trận Boole $8 \times 8$, hóa ra lại cực kỳ linh hoạt và mạnh mẽ, cả khi đứng độc lập lẫn khi kết hợp với các phép toán trên bit khác.

Nếu $x = (x_7\dots x_1 x_0)_{256}$ là một octabyte và $a = (a_7\dots a_1 a_0)_2$ là một byte đơn, thì lệnh `MOR t,x,a` đặt $t \leftarrow a_7 x_7 \mid \cdots \mid a_1 x_1 \mid a_0 x_0$, trong khi `MXOR t,x,a` đặt $t \leftarrow a_7 x_7 \oplus \cdots \oplus a_1 x_1 \oplus a_0 x_0$. Ví dụ, `MOR t,x,2` và `MXOR t,x,2` đều đặt $t \leftarrow x_1$; `MOR t,x,3` đặt $t \leftarrow x_1 \mid x_0$; và `MXOR t,x,3` đặt $t \leftarrow x_1 \oplus x_0$.

Tất nhiên, trong trường hợp tổng quát, `MOR` và `MXOR` là các hàm của các octabyte. Khi $y = (y_7\dots y_1 y_0)_{256}$ là một octabyte tổng quát, lệnh `MOR t,x,y` tạo ra octabyte $t$ mà byte thứ $j$ của nó là $t_j$ chính là kết quả của `MOR` khi áp dụng cho $x$ và $y_j$.

Giả sử $x = -1 = \texttt{\#ffffffffffffffff}$. Khi đó `MOR t,x,y` tính ra mặt nạ $t$ trong đó byte $t_j$ bằng `#ff` bất cứ khi nào $y_j \ne 0$, trong khi $t_j$ bằng không khi $y_j = 0$. Trường hợp đặc biệt đơn giản này khá hữu ích, bởi vì chỉ bằng một lệnh duy nhất nó đã hoàn thành được điều mà trước đây ta cần tới bảy phép toán mới đạt được trong những tình huống như (92).

Ta đã nhận xét trong (66) rằng hai lệnh `MOR` là đủ để đảo ngược các bit của bất kỳ từ 64-bit nào, và nhiều phép hoán vị bit quan trọng khác cũng trở nên dễ dàng khi `MOR` có mặt trong tập lệnh của máy tính. Giả sử $\pi$ là một phép hoán vị của $\{0, 1, \dots, 7\}$ biến $0 \mapsto 0\pi$, $1 \mapsto 1\pi$, $\dots$, $7 \mapsto 7\pi$. Khi đó octabyte $p = (2^{7\pi}\dots 2^{1\pi}2^{0\pi})_{256}$ tương ứng với một ma trận hoán vị khiến `MOR` thực hiện được những thủ thuật rất đẹp: `MOR t,x,p` sẽ *hoán vị các byte* của $x$, đặt $t_j \leftarrow x_{j\pi}$. Hơn nữa, `MOR u,p,y` sẽ *hoán vị các bit* của từng byte trong $y$, theo phép hoán vị *ngược*; nó đặt $u_j \leftarrow (a_7\dots a_1 a_0)_2$ khi $y_j = (a_{7\pi}\dots a_{1\pi}a_{0\pi})_2$.

Chỉ cần thêm một chút tiểu xảo nữa, ta cũng có thể tăng tốc các phép hoán vị khác như phép trộn bài hoàn hảo (perfect shuffle) (76), biến đổi một octabyte cho trước $z = 2^{32}x + y = (x_{31}\dots x_1 x_0 y_{31}\dots y_1 y_0)_2$ thành octabyte "kéo khóa" ("zippered")

$$w \;=\; x \ddagger y \;=\; (x_{31}y_{31}\dots x_1 y_1 x_0 y_0)_2. \tag{175}$$

Với các ma trận hoán vị thích hợp $p$, $q$, và $r$, các kết quả trung gian

$$\begin{aligned}
t = (x_{31}x_{27}x_{30}x_{26}x_{29}x_{25}x_{28}x_{24}y_{31}y_{27}y_{30}y_{26}y_{29}y_{25}y_{28}y_{24}\dots \qquad & \\
x_7 x_3 x_6 x_2 x_5 x_1 x_4 x_0 y_7 y_3 y_6 y_2 y_5 y_1 y_4 y_0)_2, \tag{176} \\
u = (y_{27}y_{31}y_{26}y_{30}y_{25}y_{29}y_{24}y_{28}x_{27}x_{31}x_{26}x_{30}x_{25}x_{29}x_{24}x_{28}\dots \qquad & \\
y_3 y_7 y_2 y_6 y_1 y_5 y_0 y_4 x_3 x_7 x_2 x_6 x_1 x_5 x_0 x_4)_2 \tag{177}
\end{aligned}$$

có thể được tính nhanh chóng thông qua bốn lệnh

$$\texttt{MOR t,z,p; \ MOR t,q,t; \ MOR u,t,r; \ MOR u,r,u;} \tag{178}$$

xem bài tập 204. Vì vậy có một mặt nạ $m$ mà với nó '`PUT rM,m; MUX w,t,u`' hoàn tất phép trộn bài hoàn hảo chỉ trong tổng cộng sáu chu kỳ. Ngược lại, phương pháp truyền thống trong bài tập 53 đòi hỏi tới 30 chu kỳ (năm phép $\delta$-swap).

Lệnh tương tự `MXOR` đặc biệt hữu ích khi có sự tham gia của đại số tuyến tính nhị phân. Ví dụ, bài tập 1.3.1$'$-37 chỉ ra rằng `XOR` và `MXOR` cài đặt trực tiếp phép cộng và phép nhân trong một trường hữu hạn gồm $2^k$ phần tử, với $k \le 8$.

<!-- [Vol. 4A | Book Page 183 | PDF Page 200] -->
<a id="page-183"></a>

Bài toán *kiểm tra dư thừa vòng* (*cyclic redundancy checking* — CRC) cung cấp một ví dụ minh họa bổ ích về một trường hợp khác nơi `MXOR` tỏa sáng. Các luồng dữ liệu thường được đi kèm với các "byte CRC" nhằm phát hiện các kiểu lỗi truyền tin phổ biến [xem W. W. Peterson và D. T. Brown, *Proc. IRE* **49** (1961), 228–235]. Một phương pháp phổ biến, được sử dụng chẳng hạn trong các tệp âm thanh MP3, là xem mỗi byte $\alpha = (a_7\dots a_1 a_0)_2$ như thể nó là đa thức

$$\alpha(x) \;=\; (a_7\dots a_1 a_0)_x \;=\; a_7 x^7 + \cdots + a_1 x + a_0. \tag{179}$$

Khi truyền đi $n$ byte $\alpha_{n-1}\dots \alpha_1\alpha_0$, ta tính phần dư

$$\beta \;=\; \bigl(\alpha_{n-1}(x)x^{8(n-1)} + \cdots + \alpha_1(x)x^8 + \alpha_0(x)\bigr)x^{16} \bmod p(x), \tag{180}$$

trong đó $p(x) = x^{16} + x^{15} + x^2 + 1$, sử dụng số học đa thức $\bmod 2$, rồi nối thêm các hệ số của $\beta$ làm mã kiểm tra dư thừa 16-bit.

Cách thông thường để tính $\beta$ là xử lý từng byte một, theo các phương pháp cổ điển như Thuật toán 4.6.1D. Ý tưởng cơ bản là định nghĩa kết quả từng phần $\beta_m = \bigl(\alpha_{n-1}(x)x^{8(n-1-m)} + \cdots + \alpha_{m+1}(x)x^8 + \alpha_m(x)\bigr)x^{16} \bmod p(x)$ sao cho $\beta_n = 0$, và sau đó sử dụng công thức đệ quy

$$\beta_m = \bigl((\beta_{m+1} \ll 8) \mathbin{\&} \texttt{\#ff00}\bigr) \oplus \textit{crc\_table}\bigl[(\beta_{m+1} \gg 8) \oplus \alpha_m\bigr] \tag{181}$$

để giảm $m$ đi $1$ cho đến khi $m = 0$. Ở đây $\textit{crc\_table}[\alpha]$ là một phần tử bảng 16-bit lưu giữ phần dư của $\alpha(x)x^{16}$, theo modulo $p(x)$ và $\bmod 2$, với $0 \le \alpha < 256$. [Xem A. Perez, *IEEE Micro* **3**, 3 (June 1983), 40–50.]

Nhưng tất nhiên ta muốn xử lý 64 bit cùng một lúc thay vì 8 bit. Giải pháp là tìm các ma trận $8 \times 8$ là $A$ và $B$ sao cho

$$\alpha(x)x^{64} \equiv (\alpha A)(x) + (\alpha B)(x)x^{-8} \quad (\text{modulo } p(x) \text{ và } 2), \tag{182}$$

với các byte $\alpha$ tùy ý, khi xem $\alpha$ là một véctơ $1 \times 8$ gồm các bit. Khi đó ta có thể đệm thêm các số không ở đầu vào các byte dữ liệu cho trước $\alpha_{n-1}\dots \alpha_1\alpha_0$ sao cho $n$ là một bội của $8$, rồi sử dụng phương pháp rút gọn hiệu quả sau đây:

$$\begin{array}{l}
\text{Bắt đầu với } c \leftarrow 0,\ n \leftarrow n - 8,\text{ và } t \leftarrow (\alpha_{n+7}\dots \alpha_n)_{256}. \\
\text{Trong khi } n > 0,\text{ đặt } u \leftarrow t \cdot A,\ v \leftarrow t \cdot B,\ n \leftarrow n - 8, \\
\qquad t \leftarrow (\alpha_{n+7}\dots \alpha_n)_{256} \oplus u \oplus (v \gg 8) \oplus (c \ll 56),\text{ và } c \leftarrow v \mathbin{\&} \texttt{\#ff}.
\end{array} \tag{183}$$

Ở đây $t \cdot A$ và $t \cdot B$ ký hiệu phép nhân ma trận thông qua `MXOR`. Các byte CRC cần tìm, $(tx^{16} + cx^8) \bmod p(x)$, sau đó dễ dàng thu được từ đại lượng 64-bit $t$ và đại lượng 8-bit $c$. Bài tập 213 chứa đầy đủ chi tiết; tổng thời gian chạy cho $n$ byte chỉ là $(\mu + 10\upsilon)n/8 + O(1)$.

Các bài tập dưới đây chứa nhiều ví dụ khác nữa mà ở đó `MOR` và `MXOR` mang lại sự tiết kiệm đáng kể. Chắc chắn vẫn còn những thủ thuật mới đang chờ được khám phá.

### Tài liệu đọc thêm.

Cuốn sách *Hacker's Delight* của Henry S. Warren, Jr. (Addison–Wesley, 2002) thảo luận sâu về các phép toán trên bit, nhấn mạnh vào sự đa dạng phong phú của các tùy chọn hiện có trên các máy tính thực tế vốn không được lý tưởng như `MMIX`.

<!-- [Vol. 4A | Book Page 184 | PDF Page 201] -->
<a id="page-184"></a>

## BÀI TẬP

1. ► $[15]$ Hiệu quả ròng của việc đặt $x \leftarrow x \oplus y$, $y \leftarrow y \oplus (x \mathbin{\&} m)$, $x \leftarrow x \oplus y$ là gì?

2. $[16]$ (H. S. Warren, Jr.) Có hệ thức nào trong các hệ thức sau đây đúng với mọi số nguyên $x$ và $y$ không? (i) $x \oplus y \le x \mid y$; (ii) $x \mathbin{\&} y \le x \mid y$; (iii) $|x - y| \le x \oplus y$.

3. $[M20]$ Nếu $x = (x_{n-1}\dots x_1 x_0)_2$ với $x_{n-1} = 1$, đặt $x^M = (\bar{x}_{n-1}\dots \bar{x}_1\bar{x}_0)_2$. Như vậy ta có $0^M, 1^M, 2^M, 3^M, \dots = -1, 0, 1, 0, 3, 2, 1, 0, 7, 6, \dots$, nếu ta quy ước $0^M = -1$. Chứng minh rằng $(x \oplus y)^M < |x - y| \le x \oplus y$ với mọi $x, y \ge 0$.

4. ► $[M16]$ Gọi $x^C = \bar{x}$, $x^N = -x$, $x^S = x + 1$, và $x^P = x - 1$ lần lượt là phần bù, số đối, số liền sau, và số liền trước của một số nguyên có độ chính xác vô hạn $x$. Khi đó ta có $x^{CC} = x^{NN} = x^{SP} = x^{PS} = x$. Hỏi $x^{CN}$ và $x^{NC}$ bằng gì?

5. $[M21]$ Chứng minh hoặc bác bỏ các quy luật phỏng đoán sau đây liên quan đến các phép dịch nhị phân:
   - a) $(x \ll j) \ll k = x \ll (j + k)$;
   - b) $(x \gg j) \mathbin{\&} (y \ll k) = \bigl((x \gg (j + k)) \mathbin{\&} y\bigr) \ll k = \bigl(x \mathbin{\&} (y \ll (j + k))\bigr) \gg j$.

6. $[M22]$ Tìm tất cả các số nguyên $x$ và $y$ sao cho (a) $x \gg y = y \gg x$; (b) $x \ll y = y \ll x$.

7. $[M22]$ (R. Schroeppel, 1972.) Tìm một cách nhanh chóng để chuyển đổi số nhị phân $x = (\dots x_2 x_1 x_0)_2$ sang biểu diễn nhị phân âm tương ứng của nó là $x = (\dots x'_2 x'_1 x'_0)_{-2}$, và ngược lại. *Gợi ý:* Chỉ cần hai phép toán trên bit!

8. ► $[M22]$ Cho một tập hợp hữu hạn $S$ gồm các số nguyên không âm, "phần tử ngoại trừ nhỏ nhất" ("minimal excludant") của $S$ được định nghĩa là

$$\operatorname{mex}(S) = \min\{\,k \mid k \ge 0 \text{ và } k \notin S\,\}.$$

Gọi $x \oplus S$ là tập hợp $\{x \oplus y \mid y \in S\}$, và gọi $S \oplus y$ là $\{x \oplus y \mid x \in S\}$. Chứng minh rằng nếu $x = \operatorname{mex}(S)$ và $y = \operatorname{mex}(T)$ thì $x \oplus y = \operatorname{mex}\bigl((S \oplus y) \cup (x \oplus T)\bigr)$.

9. $[M26]$ (*Trò chơi Nim.*) Hai người chơi một trò chơi với $k$ đống que, trong đó có $a_j$ que ở đống thứ $j$. Nếu $a_1 = \cdots = a_k = 0$ khi đến lượt một người chơi đi nước của mình, thì người chơi đó thua; ngược lại, người chơi đó làm giảm một trong các đống đi một số lượng que tùy ý muốn bốc, vứt bỏ các que đã lấy ra, rồi đến lượt người chơi kia. Chứng minh rằng người chơi đến lượt đi có thể ép buộc một chiến thắng khi và chỉ khi $a_1 \oplus \cdots \oplus a_k \ne 0$. [*Gợi ý:* Sử dụng bài tập 8.]

10. $[HM40]$ (*Các số Nim* (*Nimbers*), còn được gọi là *trường của Conway*.) Tiếp tục bài tập 8, định nghĩa phép toán $x \otimes y$ của "phép nhân nim" một cách đệ quy bởi công thức

$$x \otimes y = \operatorname{mex}\{\,(x \otimes j) \oplus (i \otimes y) \oplus (i \otimes j) \mid 0 \le i < x,\ 0 \le j < y\,\}.$$

Chứng minh rằng $\oplus$ và $\otimes$ xác định một *trường* trên tập hợp tất cả các số nguyên không âm. Chứng minh thêm rằng nếu $0 \le x, y < 2^{2^n}$ thì $x \otimes y < 2^{2^n}$, và $2^{2^n} \otimes y = 2^{2^n} y$. (Đặc biệt, trường này chứa các trường con có kích thước $2^{2^n}$ với mọi $n \ge 0$.) Giải thích cách tính $x \otimes y$ một cách hiệu quả.

11. ► $[M26]$ (H. W. Lenstra, 1978.) Tìm một cách đơn giản để đặc trưng hóa tất cả các cặp số nguyên dương $(m, n)$ sao cho $m \otimes n = mn$ trong trường của Conway.

12. $[M26]$ Hãy nghĩ ra một thuật toán cho *phép chia* các số nim. *Gợi ý:* Nếu $x < 2^{2^{n+1}}$ thì ta có $x \otimes \bigl(x \oplus (x \gg 2^n)\bigr) < 2^{2^n}$.

13. $[M32]$ (*Trò chơi nim bậc hai.*) Mở rộng trò chơi ở bài tập 9 bằng cách cho phép hai kiểu nước đi: Hoặc $a_j$ bị giảm đi với một $j$ nào đó, giống như trước; hoặc $a_j$ bị giảm đi đồng thời $a_i$ được thay bằng một số nguyên không âm tùy ý, với một $i < j$ nào đó. Chứng minh rằng người chơi đến lượt đi giờ đây có thể ép buộc một chiến thắng khi và chỉ khi kích thước các đống thỏa mãn hoặc $a_2 \ne a_3 \oplus \cdots \oplus a_k$ hoặc $a_1 \ne a_3 \oplus (2 \otimes a_4) \oplus \cdots \oplus \bigl((k - 2) \otimes a_k\bigr)$. Ví dụ, khi $k = 4$ và $(a_1, a_2, a_3, a_4) = (7, 5, 0, 5)$, nước đi chiến thắng duy nhất là đi tới $(7, 5, 6, 3)$.

<!-- [Vol. 4A | Book Page 185 | PDF Page 202] -->
<a id="page-185"></a>

14. $[M30]$ Giả sử mỗi nút của một cây nhị phân vô hạn đầy đủ đã được gán nhãn bằng $0$ hoặc $1$. Một phép gán nhãn như vậy được biểu diễn một cách thuận tiện dưới dạng một dãy $T = (t, t_0, t_1, t_{00}, t_{01}, t_{10}, t_{11}, t_{000}, \dots)$, với một bit $t_\alpha$ cho mỗi xâu nhị phân $\alpha$; nút gốc có nhãn là $t$, các nhãn của cây con trái là $T_0 = (t_0, t_{00}, t_{01}, t_{000}, \dots)$, và các nhãn của cây con phải là $T_1 = (t_1, t_{10}, t_{11}, t_{100}, \dots)$. Bất kỳ phép gán nhãn nào như vậy đều có thể được dùng để biến đổi một số nguyên 2-adic $x = (\dots x_2 x_1 x_0)_2$ thành số nguyên 2-adic $y = (\dots y_2 y_1 y_0)_2 = T(x)$ bằng cách đặt $y_0 = t$, $y_1 = t_{x_0}$, $y_2 = t_{x_0 x_1}$, v.v., sao cho $T(x) = 2T_{x_0}(\lfloor x/2 \rfloor) + t$. (Nói cách khác, $x$ xác định một đường đi vô hạn trong cây nhị phân, và $y$ tương ứng với các nhãn trên đường đi đó, theo thứ tự từ phải sang trái trong các xâu bit khi ta đi từ trên xuống dưới trong cây.)

Một *hàm phân nhánh* (*branching function*) là ánh xạ $x^T = x \oplus T(x)$ được xác định bởi một phép gán nhãn như vậy. Ví dụ, nếu $t_{01} = 1$ và tất cả các $t_\alpha$ khác đều bằng $0$, ta có $x^T = x \oplus 4[x \bmod 4 = 2]$.
   - a) Chứng minh rằng mọi hàm phân nhánh đều là một phép hoán vị của các số nguyên 2-adic.
   - b) Với những số nguyên $k$ nào thì $x \oplus (x \ll k)$ là một hàm phân nhánh?
   - c) Giả sử $x \mapsto x^T$ là một ánh xạ từ các số nguyên 2-adic vào các số nguyên 2-adic. Chứng minh rằng $x^T$ là một hàm phân nhánh khi và chỉ khi $\rho(x \oplus y) = \rho(x^T \oplus y^T)$ với mọi số 2-adic $x$ và $y$.
   - d) Chứng minh rằng hợp thành và ánh xạ ngược của các hàm phân nhánh cũng là các hàm phân nhánh. (Do đó tập hợp $\mathcal{B}$ gồm tất cả các hàm phân nhánh là một nhóm hoán vị.)
   - e) Một hàm phân nhánh được gọi là *cân bằng* (*balanced*) nếu các nhãn thỏa mãn $t_\alpha = t_{\alpha 0} \oplus t_{\alpha 1}$ với mọi $\alpha$. Chỉ ra rằng tập hợp tất cả các hàm phân nhánh cân bằng là một nhóm con của $\mathcal{B}$.

15. ► $[M26]$ J. H. Quick nhận thấy rằng $((x + 2) \oplus 3) - 2 = ((x - 2) \oplus 3) + 2$ với mọi $x$. Tìm tất cả các hằng số $a$ và $b$ sao cho $((x + a) \oplus b) - a = ((x - a) \oplus b) + a$ là một đồng nhất thức.

16. $[M31]$ Một hàm của $x$ được gọi là *hàm hoạt hóa* (*animating*) nếu nó có thể được viết dưới dạng

$$\bigl((\dots(((x + a_1) \oplus b_1) + a_2) \oplus b_2) + \cdots + a_m\bigr) \oplus b_m$$

với các hằng số nguyên $a_1, b_1, a_2, b_2, \dots, a_m, b_m$ nào đó, với $m > 0$.
   - a) Chứng minh rằng mọi hàm hoạt hóa đều là một hàm phân nhánh (xem bài tập 14).
   - b) Hơn nữa, chứng minh rằng nó cân bằng khi và chỉ khi $b_1 \oplus b_2 \oplus \cdots \oplus b_m = 0$. *Gợi ý:* Phép gán nhãn cây nhị phân nào tương ứng với hàm hoạt hóa $((x \oplus c) - 1) \oplus c$?
   - c) Đặt $\lfloor x \rceil = x \oplus (x - 1) = 2^{\rho(x) + 1} - 1$. Chỉ ra rằng mọi hàm hoạt hóa cân bằng đều có thể được viết dưới dạng

$$x \oplus \lfloor x \oplus p_1 \rceil \oplus \lfloor x \oplus p_2 \rceil \oplus \cdots \oplus \lfloor x \oplus p_l \rceil, \qquad p_1 < p_2 < \cdots < p_l,$$

với các số nguyên $\{p_1, p_2, \dots, p_l\}$ nào đó, trong đó $l \ge 0$, và biểu diễn này là duy nhất.
   - d) Ngược lại, hãy chỉ ra rằng mọi biểu thức như vậy đều xác định một hàm hoạt hóa cân bằng.

17. $[HM36]$ Kết quả của bài tập 16 giúp ta có thể quyết định xem hai hàm hoạt hóa cho trước bất kỳ có bằng nhau hay không. Liệu có thuật toán nào quyết định được xem một biểu thức cho trước *bất kỳ* có đồng nhất bằng không hay không, khi biểu thức đó được xây dựng từ một số hữu hạn các biến nguyên và hằng số nguyên chỉ sử dụng các phép toán hai ngôi $+$ và $\oplus$? Điều gì xảy ra nếu ta cho phép dùng thêm cả $\mathbin{\&}$?

18. $[M25]$ Mẫu hình pixel kỳ lạ được hiển thị ở đây có giá trị $(x^2 y \gg 11) \mathbin{\&} 1$ tại hàng $x$ và cột $y$, với $1 \le x, y \le 256$. Có cách đơn giản nào để giải thích một số đặc trưng chính của nó về mặt toán học không?

![Mẫu hình pixel bài tập 18](../../assets/vol4a/fig_p185_ex18_pixel_pattern.png)

<!-- [Vol. 4A | Book Page 186 | PDF Page 203] -->
<a id="page-186"></a>

19. ► $[M37]$ (*Định lý sắp xếp lại của Paley.*) Cho ba véctơ $A = (a_0, \dots, a_{2^n - 1})$, $B = (b_0, \dots, b_{2^n - 1})$, và $C = (c_0, \dots, c_{2^n - 1})$ gồm các số không âm, đặt

$$f(A, B, C) \;=\; \sum_{j \oplus k \oplus l = 0} a_j b_k c_l.$$

Ví dụ, nếu $n = 2$ ta có $f(A, B, C) = a_0 b_0 c_0 + a_0 b_1 c_1 + a_0 b_2 c_2 + a_0 b_3 c_3 + a_1 b_0 c_1 + a_1 b_1 c_0 + a_1 b_2 c_3 + \cdots + a_3 b_3 c_0$; tổng quát có $2^{2n}$ số hạng, mỗi số hạng ứng với một cách chọn $j$ và $k$. Mục tiêu của chúng ta là chứng minh rằng $f(A, B, C) \le f(A^*, B^*, C^*)$, trong đó $A^*$ ký hiệu véctơ $A$ đã được sắp xếp theo thứ tự không tăng: $a_0^* \ge a_1^* \ge \cdots \ge a_{2^n - 1}^*$.
   - a) Chứng minh kết quả khi tất cả các phần tử của $A$, $B$, và $C$ đều là các số $0$ và $1$.
   - b) Chỉ ra rằng do đó kết quả cũng đúng trong trường hợp tổng quát.
   - c) Tương tự, $f(A, B, C, D) = \sum_{j \oplus k \oplus l \oplus m = 0} a_j b_k c_l d_m \le f(A^*, B^*, C^*, D^*)$.

20. ► $[21]$ (*Thủ thuật của Gosper* — *Gosper's hack*.) Bảy phép toán sau đây tạo ra một hàm hữu ích $y$ theo $x$, khi $x$ là một số nguyên dương. Hãy giải thích hàm này là gì và tại sao nó lại hữu ích.

$$u \leftarrow x \mathbin{\&} -x; \qquad v \leftarrow x + u; \qquad y \leftarrow v + \bigl(((v \oplus x) / u) \gg 2\bigr).$$

21. $[22]$ Xây dựng *chiều ngược* cho thủ thuật của Gosper: Chỉ ra cách tính $x$ từ $y$.

22. $[21]$ Cài đặt thủ thuật của Gosper một cách hiệu quả bằng mã `MMIX`, giả sử rằng $x < 2^{64}$, mà không sử dụng phép chia.

23. ► $[27]$ Một dãy các dấu ngoặc lồng nhau có thể được biểu diễn dưới dạng một số nhị phân bằng cách đặt một số $1$ vào vị trí của mỗi dấu ngoặc đóng. Ví dụ, '`(()())()`' tương ứng theo cách này với $(001101)_2$, tức là số $13$. Hãy gọi một số như vậy là một *vết dấu ngoặc* (*parenthesis trace*).
   - a) Vết dấu ngoặc nhỏ nhất và lớn nhất có đúng $m$ chữ số $1$ là gì?
   - b) Giả sử $x$ là một vết dấu ngoặc và $y$ là vết dấu ngoặc lớn hơn kế tiếp có cùng số lượng chữ số $1$. Chỉ ra rằng $y$ có thể được tính từ $x$ bằng một chuỗi ngắn các phép toán tương tự như thủ thuật của Gosper.
   - c) Cài đặt phương pháp của bạn trên `MMIX`, giả sử rằng $\nu x \le 32$.

24. ► $[M30]$ Chương trình 1.3.2$'$P đã chỉ dẫn cho `MMIX` tạo ra một bảng gồm năm trăm số nguyên tố đầu tiên, sử dụng phép chia thử để xác lập tính nguyên tố. Hãy viết một chương trình `MMIX` sử dụng "sàng Eratosthenes" (bài tập 4.5.4–8) để xây dựng một bảng gồm tất cả các số nguyên tố lẻ nhỏ hơn $N$, được đóng gói vào các octabyte $Q_0, Q_1, \dots, Q_{N/128 - 1}$ như trong (27). Giả sử rằng $N \le 2^{32}$, và nó là một bội của $128$. Thời gian chạy khi $N = 3584$ là bao nhiêu?

25. ► $[15]$ Bốn tập sách đặt cạnh nhau trên một giá sách. Mỗi tập chứa đúng 500 trang, được in trên 250 tờ giấy dày $0.1\text{ mm}$; mỗi cuốn sách cũng có một bìa trước và một bìa sau với độ dày mỗi bìa là $1\text{ mm}$. Một con mọt sách gặm xuyên từ trang 1 của Tập 1 đến trang 500 của Tập 4. Hỏi nó đã đi được quãng đường bao xa khi làm việc đó?

26. $[22]$ Giả sử ta muốn truy cập ngẫu nhiên vào một bảng gồm 12 triệu mục dữ liệu 5-bit. Ta có thể đóng gói 12 mục như vậy vào một từ 64-bit, qua đó đưa vừa bảng vào 8 megabyte bộ nhớ. Nhưng khi đó việc truy cập ngẫu nhiên dường như đòi hỏi phép chia cho $12$, vốn khá chậm; do đó ta có thể muốn để mỗi mục chiếm trọn một byte, tức là dùng tổng cộng 12 megabyte.

Tuy nhiên, hãy chỉ ra rằng có một cách tiếp cận tiết kiệm bộ nhớ mà lại tránh được phép chia.

27. $[21]$ Theo ký hiệu của các công thức (32)–(43), bạn sẽ tính như thế nào các đại lượng: (a) $(\alpha 10^a 01^b)_2$? (b) $(\alpha 10^a 11^b)_2$? (c) $(\alpha 00^a 01^b)_2$? (d) $(0^\infty 11^a 00^b)_2$? (e) $(0^\infty 01^a 00^b)_2$? (f) $(0^\infty 11^a 11^b)_2$?

28. $[16]$ Phép toán $(x + 1) \mathbin{\&} \bar{x}$ tạo ra kết quả gì?

29. $[20]$ (V. R. Pratt.) Biểu diễn mặt nạ ma thuật $\mu_k$ của (47) theo $\mu_{k+1}$.

<!-- [Vol. 4A | Book Page 187 | PDF Page 204] -->
<a id="page-187"></a>

30. $[20]$ Nếu $x = 0$, các lệnh `MMIX` (46) sẽ đặt $\rho \leftarrow 64$ (một xấp xỉ đủ gần với $\infty$). Những thay đổi nào đối với (50) và (51) sẽ cho ra cùng kết quả đó?

31. ► $[20]$ Một nhà toán học tên là Tiến sĩ L. I. Presume đã quyết định tính hàm thước kẻ bằng một vòng lặp đơn giản như sau: "Đặt $\rho \leftarrow 0$; sau đó trong khi $x \mathbin{\&} 1 = 0$, đặt $\rho \leftarrow \rho + 1$ và $x \leftarrow x \gg 1$." Ông lập luận rằng, khi $x$ là một số nguyên ngẫu nhiên, số lần dịch phải trung bình chính là giá trị trung bình của $\rho$, bằng $1$; và độ lệch chuẩn chỉ là $\sqrt{2}$, nên vòng lặp hầu như luôn luôn kết thúc nhanh chóng. Hãy phê bình quyết định của ông.

32. $[20]$ Thời gian thực thi để tính $\rho x$ khi (52) được lập trình cho `MMIX` là bao nhiêu?

33. ► $[26]$ (Leiserson, Prokop, và Randall, 1998.) Chỉ ra rằng nếu thay '`58`' bằng '`49`' trong (52), ta có thể sử dụng phương pháp đó để nhận diện nhanh *cả hai* bit của số $y = 2^j + 2^k$, khi $64 > j > k \ge 0$. (Có tất cả $\binom{64}{2} = 2016$ trường hợp cần được phân biệt.)

34. $[M23]$ Giả sử $x$ và $y$ là các số nguyên 2-adic. Đúng hay sai: (a) $\rho(x \mathbin{\&} y) = \max(\rho x, \rho y)$; (b) $\rho(x \mid y) = \min(\rho x, \rho y)$; (c) $\rho x = \rho y$ khi và chỉ khi $x \oplus y = (x - 1) \oplus (y - 1)$.

35. ► $[M26]$ Theo định lý Reitwiesner, bài tập 4.1–34, mọi số nguyên $n$ đều có một biểu diễn duy nhất $n = n^+ - n^-$ sao cho $n^+ \mathbin{\&} n^- = (n^+ \mid n^-) \mathbin{\&} \bigl((n^+ \mid n^-) \gg 1\bigr) = 0$. Chỉ ra rằng $n^+$ và $n^-$ có thể được tính nhanh chóng bằng các phép toán trên bit. *Gợi ý:* Chứng minh đồng nhất thức $(x \oplus 3x) \mathbin{\&} \bigl((x \oplus 3x) \gg 1\bigr) = 0$.

36. $[20]$ Cho $x = (x_{63}\dots x_1 x_0)_2$, hãy gợi ý những cách hiệu quả để tính các đại lượng
   - i) $x^\oplus = (x_{63}^\oplus\dots x_1^\oplus x_0^\oplus)_2$, trong đó $x_k^\oplus = x_k \oplus \cdots \oplus x_1 \oplus x_0$ với $0 \le k < 64$;
   - ii) $x^{\&} = (x_{63}^{\&}\dots x_1^{\&} x_0^{\&})_2$, trong đó $x_k^{\&} = x_k \land \cdots \land x_1 \land x_0$ với $0 \le k < 64$.

37. $[16]$ Những thay đổi nào đối với (55) và (56) sẽ làm cho $\lambda 0$ nhận giá trị bằng $-1$?

38. $[17]$ Thủ tục trích xuất bit ngoài cùng bên trái (57) mất bao lâu khi được cài đặt trên `MMIX`?

39. ► $[20]$ Công thức (43) chỉ ra cách loại bỏ dãy bit $1$ liên tiếp ngoài cùng bên phải khỏi một số cho trước $x$. Bạn sẽ làm thế nào để loại bỏ dãy bit $1$ liên tiếp *ngoài cùng bên trái*?

40. ► $[21]$ Chứng minh (58), và tìm một cách đơn giản để quyết định xem $\lambda x < \lambda y$ hay không, khi biết $x$ và $y \ge 0$.

41. $[M22]$ Các hàm sinh của các dãy số nguyên (a) $\rho n$, (b) $\lambda n$, và (c) $\nu n$ là gì?

42. $[M21]$ Nếu $n = 2^{e_1} + \cdots + 2^{e_r}$, với $e_1 > \cdots > e_r \ge 0$, hãy biểu diễn tổng $\sum_{k=0}^{n-1} \nu k$ theo các số mũ $e_1, \dots, e_r$.

43. ► $[20]$ $x$ cần phải thưa đến mức nào để (63) chạy nhanh hơn (62) trên `MMIX`?

44. ► $[23]$ (E. Freed, 1983.) Cách nhanh chóng để tính tổng bit *có trọng số* $\sum j x_j$ là gì?

45. ► $[20]$ (T. Rokicki, 1999.) Giải thích cách kiểm tra xem $x^R < y^R$ hay không, mà không cần đảo ngược $x$ và $y$.

46. $[22]$ Phương pháp (68) sử dụng sáu phép toán để đổi chỗ hai bit $x_i \leftrightarrow x_j$ của một thanh ghi. Chỉ ra rằng việc đổi chỗ này thực chất có thể được thực hiện chỉ với *ba* lệnh `MMIX`.

47. $[10]$ Liệu phép $\delta$-swap tổng quát (69) có thể được thực hiện bằng một phương pháp giống như (67) hay không?

48. $[M21]$ Có bao nhiêu phép $\delta$-swap khác nhau có thể thực hiện trong một thanh ghi $n$-bit? (Khi $n = 4$, một phép $\delta$-swap có thể biến đổi $1234$ thành $1234, 1243, 1324, 1432, 2134, 2143, 3214, 3412, 4231$.)

49. ► $[M30]$ Gọi $s(n)$ là số phép $\delta$-swap ít nhất đủ để đảo ngược một số $n$-bit.
   - a) Chứng minh rằng $s(n) \ge \lceil \log_3 n \rceil$ khi $n$ lẻ, $s(n) \ge \lceil \log_3 3n/2 \rceil$ khi $n$ chẵn.
   - b) Tính $s(n)$ khi $n = 3^m$, $2 \cdot 3^m$, $(3^m + 1)/2$, và $(3^m - 1)/2$.
   - c) $s(32)$ và $s(64)$ bằng bao nhiêu? *Gợi ý:* Chỉ ra rằng $s(5n + 2) \le s(n) + 2$.

50. $[M37]$ Tiếp tục bài tập 49, chứng minh rằng $s(n) = \log_3 n + O(\log\log n)$.

<!-- [Vol. 4A | Book Page 188 | PDF Page 205] -->
<a id="page-188"></a>

51. $[23]$ Giả sử $c$ là một hằng số, $0 \le c < 2^d$. Tìm tất cả các dãy mặt nạ $(\theta_0, \theta_1, \dots, \theta_{d-1}, \hat{\theta}_{d-2}, \dots, \hat{\theta}_1, \hat{\theta}_0)$ sao cho sơ đồ hoán vị tổng quát (71) biến $x \mapsto x^\pi$, trong đó phép hoán vị bit $\pi$ được định nghĩa bởi hoặc (a) $j\pi = j \oplus c$; hoặc (b) $j\pi = (j + c) \bmod 2^d$. [Các mặt nạ phải thỏa mãn $\theta_k \subseteq \mu_{d,k}$ và $\hat{\theta}_k \subseteq \mu_{d,k}$, sao cho (71) tương ứng với Hình 12; xem (48). Lưu ý rằng phép đảo ngược, $x^\pi = x^R$, là trường hợp đặc biệt $c = 2^d - 1$ của phần (a), trong khi phần (b) tương ứng với phép dịch phải vòng quanh $x^\pi = (x \gg c) + (x \ll (2^d - c))$.]

52. $[22]$ Tìm các hằng số hệ thập lục phân $(\theta_0, \theta_1, \theta_2, \theta_3, \theta_4, \theta_5, \hat{\theta}_4, \hat{\theta}_3, \hat{\theta}_2, \hat{\theta}_1, \hat{\theta}_0)$ làm cho (71) tạo ra các phép hoán vị 64-bit quan trọng sau đây, dựa trên biểu diễn nhị phân $j = (j_5 j_4 j_3 j_2 j_1 j_0)_2$: (a) $j\pi = (j_0 j_5 j_4 j_3 j_2 j_1)_2$; (b) $j\pi = (j_2 j_1 j_0 j_5 j_4 j_3)_2$; (c) $j\pi = (j_1 j_0 j_5 j_4 j_3 j_2)_2$; (d) $j\pi = (j_0 j_1 j_2 j_3 j_4 j_5)_2$. [Trường hợp (a) là "phép trộn bài hoàn hảo" (175) biến $(x_{63}\dots x_{33} x_{32} x_{31}\dots x_1 x_0)_2$ thành $(x_{63} x_{31}\dots x_{33} x_1 x_{32} x_0)_2$; trường hợp (b) chuyển vị một ma trận bit $8 \times 8$; trường hợp (c), tương tự, chuyển vị một ma trận $4 \times 16$; và trường hợp (d) nảy sinh trong mối liên hệ với "biến đổi Fourier nhanh", xem bài tập 4.6.4–14.]

53. ► $[M25]$ Các phép hoán vị trong bài tập 52 được gọi là "được cảm sinh bởi một phép hoán vị các chữ số chỉ số", bởi vì ta thu được $j\pi$ bằng cách hoán vị các chữ số nhị phân của $j$. Giả sử $j\pi = (j_{(d-1)\psi}\dots j_{1\psi} j_{0\psi})_2$, trong đó $\psi$ là một phép hoán vị của $\{0, 1, \dots, d - 1\}$. Chứng minh rằng nếu $\psi$ có $t$ chu trình, thì phép hoán vị $2^d$-bit $x \mapsto x^\pi$ có thể thu được chỉ với $d - t$ phép đổi chỗ (swap). Đặc biệt, hãy chỉ ra rằng nhận xét này làm tăng tốc cả bốn trường hợp của bài tập 52.

54. $[22]$ (R. W. Gosper, 1985.) Nếu một ma trận bit $m \times m$ được lưu trữ trong $m^2$ bit ngoài cùng bên phải của một thanh ghi, hãy chỉ ra rằng nó có thể được chuyển vị bằng cách thực hiện các phép $(2^k(m - 1))$-swap với $0 \le k < \lceil \lg m \rceil$. Hãy viết chi tiết phương pháp này khi $m = 7$.

55. ► $[26]$ Giả sử một ma trận bit $n \times n$ được lưu trữ trong $n^2$ bit ngoài cùng bên phải của một thanh ghi $n^3$-bit. Chứng minh rằng $18d + 2$ phép toán trên bit là đủ để nhân hai ma trận như vậy, khi $n = 2^d$; phép nhân ma trận có thể là phép nhân Boole (giống như `MOR`) hoặc theo $\bmod 2$ (giống như `MXOR`).

56. $[24]$ Hãy gợi ý một cách để chuyển vị một ma trận bit $7 \times 9$ trong một thanh ghi 64-bit.

57. $[22]$ Mạng $P(2^d)$ ở Hình 12 có tổng cộng $(2d - 1)2^{d-1}$ bộ chuyển mạch chéo (crossbar). Chứng minh rằng mọi phép hoán vị của $2^d$ phần tử đều có thể được thực hiện bởi một cách thiết lập nào đó mà trong đó có nhiều nhất $d 2^{d-1}$ bộ chuyển mạch chéo hoạt động.

58. ► $[M32]$ $d$ cột đầu tiên gồm các mô-đun chuyển mạch chéo trong mạng hoán vị $P(2^d)$ thực hiện một phép 1-swap, tiếp theo là một phép 2-swap, $\dots$, và cuối cùng là một phép $2^{d-1}$-swap, khi các dây dẫn của mạng được kéo căng thành các đường nằm ngang như hình vẽ ở đây với $d = 3$. Đặt $N = 2^d$. $N$ đường dây này, cùng với $Nd/2$ bộ chuyển mạch chéo, tạo thành một mạng được gọi là "bộ định tuyến Omega" ("Omega router") hay "mạng cánh bướm ngược" ("inverse butterfly"). Mục đích của bài tập này là nghiên cứu tập hợp $\Omega$ gồm tất cả các phép hoán vị $\varphi$ sao cho ta có thể thu được $(0\varphi, 1\varphi, \dots, (N - 1)\varphi)$ làm đầu ra ở bên phải của một bộ định tuyến Omega khi các đầu vào ở bên trái là $(0, 1, \dots, N - 1)$.

![Bộ định tuyến Omega bài tập 58](../../assets/vol4a/fig_p188_ex58_omega_router.png)

   - a) Chứng minh rằng $|\Omega| = 2^{Nd/2}$. (Do đó $\lg |\Omega| = Nd/2 \sim \frac{1}{2}\lg N!$.)
   - b) Chứng minh rằng một phép hoán vị $\varphi$ của $\{0, 1, \dots, N - 1\}$ thuộc $\Omega$ khi và chỉ khi

$$i \bmod 2^k = j \bmod 2^k \text{ và } i\varphi \gg k = j\varphi \gg k \quad \text{suy ra} \quad i\varphi = j\varphi \tag{*}$$

với mọi $0 \le i, j < N$ và mọi $0 \le k \le d$.
   - c) Rút gọn điều kiện $(*)$ về dạng sau đây, với mọi $0 \le i, j < N$:

$$\lambda(i\varphi \oplus j\varphi) < \rho(i \oplus j) \quad \text{suy ra} \quad i = j.$$

   - d) Gọi $T$ là tập hợp tất cả các phép hoán vị $\tau$ của $\{0, 1, \dots, N - 1\}$ sao cho $\rho(i \oplus j) = \rho(i\tau \oplus j\tau)$ với mọi $i$ và $j$. (Đây là tập hợp các hàm phân nhánh được xét trong bài tập 14, theo modulo $2^d$; vì vậy nó có $2^{N-1}$ phần tử, trong đó có $2^{N/2 + d - 1}$ phần tử là các hàm hoạt hóa theo modulo $2^d$.) Chứng minh rằng $\varphi \in \Omega$ khi và chỉ khi $\tau\varphi \in \Omega$ với mọi $\tau \in T$.

<!-- [Vol. 4A | Book Page 189 | PDF Page 206] -->
<a id="page-189"></a>

   - e) Giả sử $\varphi$ và $\psi$ là các phép hoán vị thuộc $\Omega$ tác động lên các phần tử khác nhau; nghĩa là, $j\varphi \ne j$ suy ra $j\psi = j$, với $0 \le j < N$. Chứng minh rằng $\varphi\psi \in \Omega$.
   - f) Chứng minh rằng phép hoán vị $0\varphi\dots(N - 1)\varphi$ là định tuyến được bằng mạng Omega (Omega-routable) khi và chỉ khi nó được sắp xếp bởi mạng sắp xếp bitonic của Batcher cấp $N$. (Xem Mục 5.3.4.)

59. $[M30]$ Cho $0 \le a < b < N = 2^d$, có bao nhiêu phép hoán vị định tuyến được bằng mạng Omega chỉ tác động trên đoạn $[a\,..\,b]$? (Như vậy ta muốn đếm số lượng $\varphi \in \Omega$ sao cho $j\varphi \ne j$ suy ra $a \le j \le b$. Bài tập 58(a) là trường hợp đặc biệt $a = 0$, $b = N - 1$.)

60. $[HM28]$ Cho một phép hoán vị ngẫu nhiên của $\{0, 1, \dots, 2n - 1\}$, gọi $p_{nk}$ là xác suất để có $2^k$ cách thiết lập các bộ chuyển mạch chéo ở cột đầu tiên và cột cuối cùng của mạng hoán vị $P(2n)$ khi thực hiện phép hoán vị này. Nói cách khác, $p_{nk}$ là xác suất để đồ thị liên kết có $k$ chu trình (xem (75)). Hàm sinh $\sum_{k \ge 0} p_{nk} z^k$ là gì? Kỳ vọng và phương sai của $2^k$ là bao nhiêu?

61. $[46]$ Bài toán quyết định xem một phép hoán vị cho trước có thể thực hiện được với ít nhất một mặt nạ $\theta_j = 0$, sử dụng phương pháp đệ quy của Hình 12 như được cài đặt trong (71), có phải là NP-khó hay không?

62. ► $[22]$ Đặt $N = 2^d$. Hiển nhiên ta có thể biểu diễn một phép hoán vị $\pi$ của $\{0, 1, \dots, N - 1\}$ bằng cách lưu trữ một bảng gồm $N$ số, mỗi số $d$ bit. Với cách biểu diễn này, ta có thể truy cập tức thời tới $y = x\pi$, khi biết $x$; nhưng phải mất $\Omega(N)$ bước để tìm $x = y\pi^-$ khi biết $y$.

Hãy chỉ ra rằng, với cùng dung lượng bộ nhớ đó, ta có thể biểu diễn một phép hoán vị tùy ý sao cho cả $x\pi$ lẫn $y\pi^-$ đều có thể tính được trong $O(d)$ bước.

63. $[19]$ Với những số nguyên $w, x, y,$ và $z$ nào thì hàm kéo khóa (zipper function) thỏa mãn (i) $x \ddagger y = y \ddagger x$? (ii) $(x \ddagger y) \gg z = (x \gg \lceil z/2 \rceil) \ddagger (y \gg \lfloor z/2 \rfloor)$? (iii) $(w \ddagger x) \mathbin{\&} (y \ddagger z) = (w \mathbin{\&} y) \ddagger (x \mathbin{\&} z)$?

64. $[22]$ Tìm một biểu thức "đơn giản" cho phép kéo khóa của các tổng $(x + x') \ddagger (y + y')$, như một hàm của $z = x \ddagger y$ và $z' = x' \ddagger y'$.

65. $[M16]$ Đa thức nhị phân $u(x) = u_0 + u_1 x + \cdots + u_{n-1}x^{n-1} \pmod 2$ có thể được biểu diễn bởi số nguyên $u = (u_{n-1}\dots u_1 u_0)_2$. Nếu $u(x)$ và $v(x)$ tương ứng với các số nguyên $u$ và $v$ theo cách này, thì đa thức nào tương ứng với $u \ddagger v$?

66. ► $[M26]$ Giả sử đa thức $u(x)$ đã được biểu diễn dưới dạng một số nguyên $n$-bit $u$ như trong bài tập 65, và đặt $v = u \oplus (u \ll \delta) \oplus (u \ll 2\delta) \oplus (u \ll 3\delta) \oplus \cdots$ với một số nguyên $\delta$ nào đó.
   - a) Cách đơn giản để mô tả đa thức $v(x)$ là gì?
   - b) Giả sử $n$ lớn, và các bit của $u$ đã được đóng gói vào các từ 64-bit. Bạn sẽ tính $v$ như thế nào khi $\delta = 1$, sử dụng các phép toán trên bit trong các thanh ghi 64-bit?
   - c) Xét câu hỏi tương tự như (b), nhưng khi $\delta = 64$.
   - d) Xét câu hỏi tương tự như (b), nhưng khi $\delta = 3$.
   - e) Xét câu hỏi tương tự như (b), nhưng khi $\delta = 67$.

67. $[M31]$ Nếu $u(x)$ là một đa thức có bậc $< n$, được biểu diễn như trong bài tập 65, hãy thảo luận việc tính $v(x) = u(x)^2 \bmod (x^n + x^m + 1)$, khi $0 < m < n$ và cả $m$ lẫn $n$ đều là số lẻ. *Gợi ý:* Bài toán này có một mối liên hệ thú vị với phép trộn bài hoàn hảo.

68. $[20]$ Ba lệnh `MMIX` nào cài đặt phép toán $\delta$-shift, (79)?

69. $[25]$ Chứng minh rằng phương pháp (80) luôn trích xuất đúng các bit khi các mặt nạ $\theta_k$ đã được thiết lập đúng đắn: Ta không bao giờ ghi đè làm hỏng bất kỳ bit trọng yếu $y_j$ nào.

70. ► $[31]$ (Guy L. Steele Jr., 1994.) Cách tốt để tính các mặt nạ $\theta_0, \theta_1, \dots, \theta_{d-1}$ cần dùng trong thủ tục nén tổng quát (80), khi biết $\chi \ne 0$, là gì?

71. $[17]$ Giải thích cách *đảo ngược* thủ tục của (80), đi từ giá trị đã nén gọn $y = (y_{r-1}\dots y_1 y_0)_2$ tới một số $z = (z_{63}\dots z_1 z_0)_2$ có $z_{j_i} = y_i$ với $0 \le i < r$.

72. $[25]$ (Y. Hilewitz và R. B. Lee.) Chứng minh rằng phép toán gom-lật (gather-flip) (81$'$) là định tuyến được bằng mạng Omega theo nghĩa của bài tập 58.

<!-- [Vol. 4A | Book Page 190 | PDF Page 207] -->
<a id="page-190"></a>

73. $[22]$ Chứng minh rằng $d$ bước được chọn khéo léo của (a) phép toán cừu-và-dê (sheep-and-goats) (81) hoặc (b) phép toán gom-lật (81$'$) sẽ cài đặt được bất kỳ phép hoán vị $2^d$-bit mong muốn nào.

74. $[22]$ Cho các số đếm $(c_0, c_1, \dots, c_{2^{d-1}})$ đối với thủ tục Chung–Wong, hãy giải thích tại sao một phép dịch vòng 1-bit (cyclic 1-shift) thích hợp luôn có thể tạo ra các số đếm mới $(c'_0, c'_1, \dots, c'_{2^{d-1}})$ thỏa mãn $\sum c'_{2l} = \sum c'_{2l+1}$, qua đó cho phép quá trình đệ quy tiếp tục.

75. ► $[32]$ Phương pháp của Chung và Wong nhân bản bit thứ $l$ của một thanh ghi đúng $c_l$ lần, nhưng nó lại tạo ra kết quả theo thứ tự bị xáo trộn. Ví dụ, trường hợp $(c_0, \dots, c_7) = (1, 2, 0, 2, 0, 2, 0, 1)$ được minh họa trong bài tạo ra $(x_7 x_3 x_1 x_5 x_5 x_3 x_1 x_0)_2$. Trong một số ứng dụng, đây có thể là một nhược điểm; ta có thể muốn các bit giữ nguyên thứ tự ban đầu của chúng, cụ thể là $(x_7 x_5 x_5 x_3 x_3 x_1 x_1 x_0)_2$ trong ví dụ đó.

Hãy chứng minh rằng mạng hoán vị $P(2^d)$ ở Hình 12 có thể được sửa đổi để đạt được mục tiêu này, với bất kỳ dãy số đếm cho trước nào $(c_0, c_1, \dots, c_{2^{d-1}})$, nếu ta thay thế $d \cdot 2^{d-1}$ mô-đun chuyển mạch chéo ở nửa bên phải bằng các *mô-đun ánh xạ* (*mapping modules*) $2 \times 2$ tổng quát. (Một mô-đun chuyển mạch chéo với đầu vào $(a, b)$ tạo ra hoặc $(a, b)$ hoặc $(b, a)$ làm đầu ra; một mô-đun ánh xạ còn có thể tạo ra $(a, a)$ hoặc $(b, b)$.)

76. $[47]$ Một *mạng ánh xạ* (*mapping network*) tương tự như một mạng sắp xếp hay một mạng hoán vị, nhưng nó sử dụng các mô-đun ánh xạ $2 \times 2$ thay vì các bộ so sánh hay các bộ chuyển mạch chéo, và nó được đòi hỏi phải có khả năng xuất ra tất cả $n^n$ ánh xạ khả dĩ của $n$ đầu vào của nó. Bài tập 75, kết hợp với Hình 12, chỉ ra rằng tồn tại một mạng ánh xạ cho $n = 2^d$ chỉ với $4d - 2$ mức trễ, và với $n/2$ mô-đun trên mỗi mức; hơn nữa, cách xây dựng này chỉ cần đến các mô-đun ánh xạ $2 \times 2$ tổng quát (thay vì các bộ chuyển mạch chéo đơn giản) ở đúng $d$ mức trong số đó.

Sai khác trong khoảng $O(n)$, số lượng nhỏ nhất $G(n)$ các mô-đun đủ để cài đặt một mạng ánh xạ $n$ phần tử tổng quát là bao nhiêu?

77. $[26]$ (R. W. Floyd và V. R. Pratt.) Thiết kế một thuật toán kiểm tra xem một mạng chuẩn $n$ dây (standard $n$-network) cho trước có phải là một mạng sắp xếp hay không, như được định nghĩa trong các bài tập của Mục 5.3.4. Khi mạng cho trước có $r$ mô-đun so sánh, thuật toán của bạn cần sử dụng $O(r)$ phép toán trên bit trên các từ có độ dài $2^n$.

78. $[M27]$ (*Kiểm tra tính rời nhau.*) Giả sử các số nhị phân $x_1, x_2, \dots, x_m$ mỗi số biểu diễn các tập hợp trong một vũ trụ gồm $n - k$ phần tử, sao cho mỗi $x_j$ đều nhỏ hơn $2^{n-k}$. J. H. Quick (một sinh viên) đã quyết định kiểm tra xem các tập hợp có đôi một rời nhau hay không bằng cách kiểm tra điều kiện

$$x_1 \mid x_2 \mid \cdots \mid x_m \;=\; (x_1 + x_2 + \cdots + x_m) \bmod 2^n.$$

Chứng minh hoặc bác bỏ: Phép kiểm tra của Quick là đúng đắn khi và chỉ khi $k \ge \lg(m - 1)$.

79. ► $[20]$ Nếu $x \ne 0$ và $x \subseteq \chi$, cách dễ dàng để xác định số nguyên lớn nhất $x_\prime < x$ sao cho $x_\prime \subseteq \chi$ là gì? (Như vậy $(x_\prime)' = (x')_\prime = x$, trong mối liên hệ với (84).)

80. $[20]$ Gợi ý một cách nhanh chóng để tìm tất cả các tập con thực sự cực đại của một tập hợp. Chính xác hơn, cho $\chi$ với $\nu\chi = m$, ta muốn tìm tất cả các $x \subseteq \chi$ sao cho $\nu x = m - 1$.

81. $[21]$ Tìm một công thức cho "hiệu phân tán" ("scattered difference"), để đi đôi với "tổng phân tán" ("scattered sum") (86).

82. $[21]$ Có dễ dàng dịch một bộ tích lũy phân tán (scattered accumulator) sang trái đi $1$ vị trí hay không, chẳng hạn để đổi $(y_2 x_4 x_3 y_1 x_2 y_0 x_1 x_0)_2$ thành $(y_1 x_4 x_3 y_0 x_2 0 x_1 x_0)_2$?

83. ► $[33]$ Tiếp tục bài tập 82, hãy tìm một cách để dịch một bộ tích lũy phân tán $2^d$-bit sang *phải* đi $1$ vị trí, khi biết $z$ và $\chi$, trong $O(d)$ bước.

84. $[25]$ Cho các số $n$-bit $z = (z_{n-1}\dots z_1 z_0)_2$ và $\chi = (\chi_{n-1}\dots \chi_1 \chi_0)_2$, hãy giải thích cách tính các đại lượng "kéo giãn" ("stretched") $z \leftharpoondown \chi = (z_{(n-1)\leftharpoondown\chi}\dots z_{1\leftharpoondown\chi} z_{0\leftharpoondown\chi})_2$ và

<!-- [Vol. 4A | Book Page 191 | PDF Page 208] -->
<a id="page-191"></a>

$z \rightharpoondown \chi = (z_{(n-1)\rightharpoondown\chi}\dots z_{1\rightharpoondown\chi} z_{0\rightharpoondown\chi})_2$, trong đó

$$j \leftharpoondown \chi = \max\{\,k \mid k \le j \text{ và } \chi_k = 1\,\}, \qquad j \rightharpoondown \chi = \min\{\,k \mid k \ge j \text{ và } \chi_k = 1\,\};$$

ta đặt $z_{j\leftharpoondown\chi} = 0$ nếu $\chi_k = 0$ với $0 \le k \le j$, và $z_{j\rightharpoondown\chi} = 0$ nếu $\chi_k = 0$ với $n > k \ge j$. Ví dụ, nếu $n = 11$ và $\chi = (01101110010)_2$, thì $z \leftharpoondown \chi = (z_9 z_9 z_8 z_6 z_6 z_5 z_4 z_1 z_1 z_1 0)_2$ và $z \rightharpoondown \chi = (0 z_9 z_8 z_8 z_6 z_5 z_4 z_4 z_4 z_1 z_1)_2$.

85. $[22]$ (K. D. Tocher, 1954.) Hãy tưởng tượng rằng bạn có một chiếc máy tính cổ điển từ thập niên 1950 với bộ nhớ trống từ (drum memory) để lưu trữ dữ liệu, và bạn cần thực hiện một số tính toán với một mảng $32 \times 32 \times 32$ là $a[i, j, k]$, có các chỉ số dưới là các số nguyên 5-bit nằm trong phạm vi $0 \le i, j, k < 32$. Không may là cỗ máy của bạn chỉ có một bộ nhớ tốc độ cao rất nhỏ: Bạn chỉ có thể truy cập 128 phần tử liên tiếp của mảng trong bộ nhớ nhanh tại mỗi thời điểm. Vì ứng dụng của bạn thường di chuyển từ $a[i, j, k]$ sang một vị trí lân cận $a[i', j', k']$, với $|i - i'| + |j - j'| + |k - k'| = 1$, nên bạn đã quyết định cấp phát mảng sao cho, nếu $i = (i_4 i_3 i_2 i_1 i_0)_2$, $j = (j_4 j_3 j_2 j_1 j_0)_2$, và $k = (k_4 k_3 k_2 k_1 k_0)_2$, thì phần tử mảng $a[i, j, k]$ được lưu trữ tại vị trí trống từ $(k_4 j_4 i_4 k_3 j_3 i_3 k_2 j_2 i_2 k_1 j_1 i_1 k_0 j_0 i_0)_2$. Bằng cách đan xen các bit theo cách này, một thay đổi nhỏ đối với $i, j,$ hoặc $k$ sẽ chỉ gây ra một thay đổi nhỏ trong địa chỉ.

Hãy thảo luận việc cài đặt hàm tính địa chỉ này: (a) Nó thay đổi như thế nào khi $i, j,$ hoặc $k$ thay đổi đi $\pm 1$? (b) Bạn sẽ xử lý một truy cập ngẫu nhiên tới $a[i, j, k]$ như thế nào, khi biết $i, j,$ và $k$? (c) Bạn sẽ phát hiện một "lỗi trang" ("page fault" — cụ thể là điều kiện mà một phân đoạn mới gồm 128 phần tử phải được tráo đổi vào bộ nhớ nhanh từ trống từ) như thế nào?

86. $[M27]$ Một mảng gồm $2^p \times 2^q \times 2^r$ phần tử cần được cấp phát bằng cách đặt $a[i, j, k]$ vào một vị trí mà các bit địa chỉ của nó là $p + q + r$ bit của $(i, j, k)$, được hoán vị theo một cách nào đó. Hơn nữa, mảng này sẽ được lưu trữ trong một bộ nhớ ngoài sử dụng các trang có kích thước $2^s$. (Bài tập 85 xét trường hợp $p = q = r = 5$ và $s = 7$.) Chiến lược cấp phát thuộc loại này như thế nào sẽ làm cực tiểu hóa số lần mà $a[i, j, k]$ nằm trên một trang khác với $a[i', j', k']$, lấy tổng trên tất cả các $i, j, k, i', j',$ và $k'$ sao cho $|i - i'| + |j - j'| + |k - k'| = 1$?

87. ► $[20]$ Giả sử mỗi byte của một từ 64-bit $x$ chứa một mã ASCII biểu diễn một chữ cái, một chữ số, hoặc một khoảng trắng. Ba phép toán trên bit nào sẽ chuyển đổi tất cả các chữ cái thường thành chữ cái hoa?

88. $[20]$ Cho $x = (x_7\dots x_0)_{256}$ và $y = (y_7\dots y_0)_{256}$, hãy tính $z = (z_7\dots z_0)_{256}$, trong đó $z_j = (x_j - y_j) \bmod 256$ với $0 \le j < 8$. (Xem phép toán cộng trong (87).)

89. $[23]$ Cho $x = (x_{31}\dots x_1 x_0)_4$ và $y = (y_{31}\dots y_1 y_0)_4$, hãy tính $z = (z_{31}\dots z_1 z_0)_4$, trong đó $z_j = \lfloor x_j / y_j \rfloor$ với $0 \le j < 32$, giả sử rằng không có $y_j$ nào bằng không.

90. $[20]$ Quy tắc lấy trung bình theo từng byte (88) luôn làm tròn xuống khi $x_j + y_j$ là số lẻ. Hãy làm cho nó ít thiên lệch hơn bằng cách làm tròn tới số nguyên lẻ gần nhất trong những trường hợp như vậy.

91. ► $[26]$ (*Các kênh alpha.*) Công thức (88) là một cách tốt để tính trung bình theo từng byte, nhưng các ứng dụng trong đồ họa máy tính thường đòi hỏi một phép pha trộn tổng quát hơn đối với các giá trị 8-bit. Cho ba octabyte $x = (x_7\dots x_0)_{256}$, $y = (y_7\dots y_0)_{256}$, $\alpha = (a_7\dots a_0)_{256}$, hãy chỉ ra rằng các phép toán trên bit cho phép ta tính $z = (z_7\dots z_0)_{256}$, trong đó mỗi byte $z_j$ là một xấp xỉ tốt của $((255 - a_j)x_j + a_j y_j)/255$, mà *không* cần thực hiện bất kỳ phép nhân nào. Hãy cài đặt phương pháp của bạn bằng các lệnh `MMIX`.

92. ► $[21]$ Điều gì xảy ra nếu dòng thứ hai của (88) được đổi thành '$z \leftarrow (x \mid y) - z$'?

93. $[18]$ Công thức cơ bản nào cho phép trừ là tương tự với công thức (89) cho phép cộng?

94. $[21]$ Đặt $x = (x_7\dots x_1 x_0)_{256}$ và $t = (t_7\dots t_1 t_0)_{256}$ trong (90). Liệu $t_j$ có thể khác không khi $x_j$ khác không hay không? Liệu $t_j$ có thể bằng không khi $x_j$ bằng không hay không?

95. $[22]$ Cách dùng phép toán trên bit để biết liệu tất cả các byte của $x = (x_7\dots x_1 x_0)_{256}$ có đôi một phân biệt hay không là gì?

<!-- [Vol. 4A | Book Page 192 | PDF Page 209] -->
<a id="page-192"></a>

96. $[21]$ Giải thích (93), và tìm một công thức tương tự đặt các cờ kiểm tra $t_j \leftarrow 128[x_j \le y_j]$.

97. $[23]$ Bài báo năm 1975 của Leslie Lamport đã trình bày "bài toán được lấy từ một thuật toán tối ưu hóa trình biên dịch thực tế" sau đây: Cho các octabyte $x = (x_7\dots x_0)_{256}$ và $y = (y_7\dots y_0)_{256}$, hãy tính $t = (t_7\dots t_0)_{256}$ và $z = (z_7\dots z_0)_{256}$ sao cho $t_j \ne 0$ khi và chỉ khi $x_j \ne 0$, $x_j \ne \texttt{'*'}$, và $x_j \ne y_j$; đồng thời $z_j = (x_j = 0 \mathbin{?} y_j \mathbin{:} (x_j \ne \texttt{'*'} \land x_j \ne y_j \mathbin{?} \texttt{'*'} \mathbin{:} x_j))$.

98. $[20]$ Cho $x = (x_7\dots x_0)_{256}$ và $y = (y_7\dots y_0)_{256}$, hãy tính $z = (z_7\dots z_0)_{256}$ và $w = (w_7\dots w_0)_{256}$, trong đó $z_j = \max(x_j, y_j)$ và $w_j = \min(x_j, y_j)$ với $0 \le j < 8$.

99. ► $[28]$ Tìm các hằng số hệ thập lục phân $a, b, c, d, e$ sao cho sáu phép toán trên bit

$$y \leftarrow x \oplus a, \qquad t \leftarrow \bigl((((y \mathbin{\&} b) + c) \mid y) \oplus d\bigr) \mathbin{\&} e$$

sẽ tính các cờ $t = (f_7\dots f_1 f_0)_{256} \ll 7$ từ các byte bất kỳ $x = (x_7\dots x_1 x_0)_{256}$, trong đó

$$\begin{aligned}
f_0 &= [x_0 = \texttt{'!'}], \ f_1 = [x_1 \ne \texttt{'*'}], \ f_2 = [x_2 < \texttt{'A'}], \ f_3 = [x_3 > \texttt{'z'}], \ f_4 = [x_4 \ge \texttt{'a'}], \\
f_5 &= [x_5 \in \{\texttt{'0'}, \texttt{'1'}, \dots, \texttt{'9'}\}], \ f_6 = [x_6 \le 168], \ f_7 = [x_7 \in \{\texttt{'<'}, \texttt{'='}, \texttt{'>'}, \texttt{'?'}\}].
\end{aligned}$$

100. $[25]$ Giả sử $x = (x_{15}\dots x_1 x_0)_{16}$ và $y = (y_{15}\dots y_1 y_0)_{16}$ là các số *thập phân mã hóa nhị phân* (*binary-coded decimal* — BCD), trong đó $0 \le x_j, y_j < 10$ với mỗi $j$. Hãy giải thích cách tính tổng $u = (u_{15}\dots u_1 u_0)_{16}$ và hiệu $v = (v_{15}\dots v_1 v_0)_{16}$ của chúng, trong đó $0 \le u_j, v_j < 10$ và

$$\begin{aligned}
(u_{15}\dots u_1 u_0)_{10} &= \bigl((x_{15}\dots x_1 x_0)_{10} + (y_{15}\dots y_1 y_0)_{10}\bigr) \bmod 10^{16}, \\
(v_{15}\dots v_1 v_0)_{10} &= \bigl((x_{15}\dots x_1 x_0)_{10} - (y_{15}\dots y_1 y_0)_{10}\bigr) \bmod 10^{16},
\end{aligned}$$

mà không cần bận tâm thực hiện bất kỳ phép chuyển đổi cơ số nào.

101. ► $[22]$ Hai octabyte $x$ và $y$ chứa các khoảng thời gian, được biểu diễn trong năm trường lần lượt biểu thị ngày (3 byte), giờ (1 byte), phút (1 byte), giây (1 byte), và mili-giây (2 byte). Bạn có thể cộng và trừ chúng một cách nhanh chóng, mà không cần chuyển đổi từ biểu diễn cơ số hỗn hợp này sang nhị phân rồi chuyển ngược lại hay không?

102. $[25]$ Thảo luận các thủ tục cộng và trừ các đa thức theo modulo $5$, khi (a) $16$ hệ số 4-bit hoặc (b) $21$ hệ số 3-bit được đóng gói vào một từ 64-bit.

103. ► $[22]$ Đôi khi thật thuận tiện khi biểu diễn các số nhỏ bằng ký hiệu *một ngôi* (*unary*), sao cho $0, 1, 2, 3, \dots, k$ xuất hiện lần lượt dưới dạng $(0)_2, (1)_2, (11)_2, (111)_2, \dots, 2^k - 1$ bên trong máy tính. Khi đó $\max$ và $\min$ dễ dàng được cài đặt bằng $\mid$ và $\mathbin{\&}$.

Giả sử các byte của $x = (x_7\dots x_0)_{256}$ là những số một ngôi như vậy, trong khi các byte của $y = (y_7\dots y_0)_{256}$ đều chỉ bằng $0$ hoặc $1$. Hãy giải thích cách "cộng" $y$ vào $x$ hoặc "trừ" $y$ khỏi $x$, cho ra $u = (u_7\dots u_0)_{256}$ và $v = (v_7\dots v_0)_{256}$ trong đó

$$u_j = 2^{\min(8, \lg(x_j + 1) + y_j)} - 1 \qquad \text{và} \qquad v_j = 2^{\max(0, \lg(x_j + 1) - y_j)} - 1.$$

104. $[22]$ Sử dụng các phép toán trên bit để kiểm tra tính hợp lệ của một ngày tháng được biểu diễn trong các trường "năm-tháng-ngày" $(y, m, d)$ như trong (22). Bạn cần tính một giá trị $t$ bằng không khi và chỉ khi $1900 < y < 2100$, $1 \le m \le 12$, và $1 \le d \le \textit{max\_day}(m)$, trong đó tháng $m$ có nhiều nhất là $\textit{max\_day}(m)$ ngày. Liệu việc đó có thể thực hiện được với ít hơn 20 phép toán hay không?

105. $[30]$ Cho $x = (x_7\dots x_0)_{256}$ và $y = (y_7\dots y_0)_{256}$, hãy thảo luận các phép toán trên bit giúp *sắp xếp* các byte theo thứ tự, sao cho $x_0 \le y_0 \le \cdots \le x_7 \le y_7$ sau khi thực hiện xong.

106. $[27]$ Giải thích thủ tục Fredman–Willard (95). Đồng thời chỉ ra rằng một sửa đổi đơn giản đối với phương pháp của họ sẽ tính được $2^{\lambda x}$ mà không cần thực hiện bất kỳ phép dịch trái nào.

107. ► $[22]$ Cài đặt Thuật toán B trên `MMIX` khi $d = 4$, và so sánh nó với (56).

108. $[26]$ Điều chỉnh Thuật toán B cho những trường hợp trong đó $n$ không có dạng $d \cdot 2^d$.


<!-- [Vol. 4A | Book Page 193 | PDF Page 210] -->
<a id="page-193"></a>

109. $[20]$ Tính $\rho x$ cho các số $n$-bit $x$ trong $O(\log\log n)$ bước từ rộng (broadword steps).

110. ► $[30]$ Giả sử $n = 2^{2^e}$ và $0 \le x < n$. Chỉ ra cách tính $1 \ll x$ trong $O(e)$ bước từ rộng, chỉ sử dụng các lệnh dịch với lượng dịch là hằng số. (Do đó khi kết hợp với Thuật toán B, ta có thể trích xuất bit có trọng số lớn nhất của một số $n$-bit trong $O(\log\log n)$ bước như vậy.)

111. $[23]$ Giải thích bộ nhận dạng mẫu $01^r$, (98).

112. $[46]$ Liệu tất cả các lần xuất hiện của mẫu $1^r 0$ có thể được nhận diện trong $O(1)$ bước từ rộng hay không?

113. $[23]$ Một *chuỗi từ rộng mạnh* (*strong broadword chain*) là một chuỗi từ rộng có độ rộng xác định $n$ đồng thời cũng là một chuỗi 2-adic, đối với mọi cách chọn $n$-bit của $x_0$. Ví dụ, chuỗi từ rộng 2-bit $(x_0, x_1)$ với $x_1 = x_0 + 1$ không phải là mạnh bởi vì $x_0 = (11)_2$ làm cho $x_1 = (00)_2$. Nhưng $(x_0, x_1, \dots, x_4)$ là một chuỗi từ rộng mạnh tính $(x_0 + 1) \bmod 4$ với mọi $0 \le x_0 < 4$ nếu ta đặt $x_1 = x_0 \oplus 1$, $x_2 = x_0 \mathbin{\&} 1$, $x_3 = x_2 \ll 1$, và $x_4 = x_1 \oplus x_3$.

Cho một chuỗi từ rộng $(x_0, x_1, \dots, x_r)$ có độ rộng $n$, hãy xây dựng một chuỗi từ rộng mạnh $(x'_0, x'_1, \dots, x'_{r'})$ có cùng độ rộng, sao cho $r' = O(r)$ và $(x_0, x_1, \dots, x_r)$ là một dãy con của $(x'_0, x'_1, \dots, x'_{r'})$.

114. $[16]$ Giả sử $(x_0, x_1, \dots, x_r)$ là một chuỗi từ rộng mạnh có độ rộng $n$ tính giá trị $f(x) = x_r$ bất cứ khi nào một số $n$-bit $x = x_0$ được cho trước. Hãy xây dựng một chuỗi từ rộng $(X_0, X_1, \dots, X_r)$ có độ rộng $mn$ tính $X_r = \bigl(f(\xi_1)\dots f(\xi_m)\bigr)_{2^n}$ cho bất kỳ giá trị $mn$-bit cho trước nào $X_0 = (\xi_1\dots \xi_m)_{2^n}$, trong đó $0 \le \xi_1, \dots, \xi_m < 2^n$.

115. ► $[24]$ Cho một số nguyên 2-adic $x = (\dots x_2 x_1 x_0)_2$, ta có thể muốn tính $y = (\dots y_2 y_1 y_0)_2 = f(x)$ từ $x$ bằng cách xóa về không tất cả các khối gồm các chữ số $1$ liên tiếp mà (a) không có ngay theo sau là hai chữ số $0$; hoặc (b) có theo sau là một số lẻ các chữ số $0$ trước khi khối chữ số $1$ tiếp theo bắt đầu; hoặc (c) chứa một số lẻ các chữ số $1$. Ví dụ, nếu $x$ là $(\dots 01110111001101000110)_2$ thì $y$ là (a) $(\dots 00000111000001000110)_2$; (b) $(\dots 00000111000000000110)_2$; (c) $(\dots 00000000001100000110)_2$. (Giả thiết rằng có vô hạn chữ số $0$ xuất hiện ở bên phải của $x_0$. Như vậy, trong trường hợp (a) ta có

$$y_j = x_j \land \bigl((\bar{x}_{j-1} \land \bar{x}_{j-2}) \lor (x_{j-1} \land \bar{x}_{j-2} \land \bar{x}_{j-3}) \lor (x_{j-1} \land x_{j-2} \land \bar{x}_{j-3} \land \bar{x}_{j-4}) \lor \cdots\bigr)$$

với mọi $j$, trong đó $x_k = 0$ với $k < 0$.) Hãy tìm các chuỗi 2-adic cho $y$ trong từng trường hợp.

116. $[HM30]$ Giả sử $x = (\dots x_2 x_1 x_0)_2$ và $y = (\dots y_2 y_1 y_0)_2 = f(x)$, trong đó $y$ có thể tính được bằng một chuỗi 2-adic không có các phép toán dịch bit. Gọi $L$ là tập hợp tất cả các xâu nhị phân sao cho $y_j = [x_j\dots x_1 x_0 \in L]$, và giả sử rằng tất cả các hằng số được sử dụng trong chuỗi đều là các số 2-adic hữu tỷ. Chứng minh rằng $L$ là một ngôn ngữ chính quy (regular language). Những ngôn ngữ $L$ nào tương ứng với các hàm trong bài tập 115(a) và 115(b)?

117. $[HM46]$ Tiếp tục bài tập 116, liệu có cách đơn giản nào để đặc trưng hóa các ngôn ngữ chính quy $L$ nảy sinh trong các chuỗi 2-adic không có phép dịch hay không? (Ngôn ngữ $L = 0^*(10^*10^*)^*$ dường như không tương ứng với bất kỳ chuỗi nào như vậy.)

118. $[30]$ Theo Bổ đề A, ta không thể tính được hàm $x \gg 1$ cho mọi số $n$-bit $x$ nếu chỉ sử dụng các phép cộng, phép trừ, và các phép toán Boole trên bit (không có phép dịch hay rẽ nhánh). Tuy nhiên, hãy chỉ ra rằng $O(n)$ phép toán như vậy là cần và đủ nếu ta đưa thêm cả toán tử "monus" (trừ cụt) $y \mathbin{\dot{-}} z$ vào tập lệnh của mình.

119. $[20]$ Tính hàm $f_{py}(x)$ trong (102) bằng bốn bước từ rộng.

120. ► $[M25]$ Có $2^{n 2^{mn}}$ hàm biến các số $n$-bit $(x_1, \dots, x_m)$ thành một số $n$-bit $f(x_1, \dots, x_m)$. Có bao nhiêu hàm trong số đó có thể được cài đặt bằng phép cộng, phép trừ, phép nhân, và các phép toán Boole trên bit không dịch (theo modulo $2^n$)?

<!-- [Vol. 4A | Book Page 194 | PDF Page 211] -->
<a id="page-194"></a>

121. ► $[M25]$ Theo bài tập 3.1–6, một hàm từ $[0\,..\,2^n)$ vào chính nó sẽ tuần hoàn kể từ một lúc nào đó (eventually periodic).
   - a) Chứng minh rằng nếu $f$ là một hàm từ rộng $n$-bit bất kỳ có thể cài đặt mà không cần các lệnh dịch, thì độ dài các chu kỳ của nó luôn là lũy thừa của $2$.
   - b) Tuy nhiên, với mỗi $p$ nằm giữa $1$ và $n$, có một chuỗi từ rộng $n$-bit có độ dài $3$ có chu kỳ với độ dài bằng $p$.

122. $[M22]$ Hoàn tất chứng minh của Bổ đề B.

123. $[M23]$ Đặt $a_q$ là hằng số $1 + 2^q + 2^{2q} + \cdots + 2^{(q-1)q} = (2^{q^2} - 1)/(2^q - 1)$. Sử dụng (104), hãy chỉ ra rằng có vô hạn số $q$ sao cho phép toán nhân với $a_q$, theo modulo $2^{q^2}$, đòi hỏi $\Omega(\log q)$ bước trong bất kỳ chuỗi từ rộng $n$-bit nào với $n \ge q^2$.

124. $[M38]$ Hoàn tất chứng minh của Định lý $\text{R}'$ bằng cách định nghĩa một chuỗi từ rộng $n$-bit $(x_0, x_1, \dots, x_f)$ và các tập hợp $(U_0, U_1, \dots, U_f)$ sao cho, với $0 \le t \le f$, mọi đầu vào $x \in U_t$ đều dẫn tới một trạng thái tương tự về bản chất $Q(x, t)$, theo nghĩa sau đây: (i) Lệnh hiện hành trong $Q(x, t)$ không phụ thuộc vào $x$. (ii) Nếu thanh ghi $r_j$ có một giá trị đã biết trong $Q(x, t)$, thì nó lưu giữ $x_{j'}$ với một chỉ số xác định $j' \le t$ nào đó. (iii) Nếu ô nhớ $M[z]$ đã bị thay đổi, thì nó lưu giữ $x_{z''}$ với một chỉ số xác định $z'' \le t$ nào đó. (Các giá trị của $j'$ và $z''$ phụ thuộc vào $j$, $z$, và $t$, nhưng không phụ thuộc vào $x$.) Hơn nữa $|U_t| \ge n / 2^{2^t - 1}$, và chương trình không thể đảm bảo rằng $r_1 = \rho x$ khi $t < f$. *Gợi ý:* Bổ đề B suy ra rằng chỉ cần xét một số lượng hạn chế các lượng dịch và các địa chỉ bộ nhớ khi $t$ nhỏ.

125. $[M33]$ Chứng minh Định lý $\text{P}'$. *Gợi ý:* Bổ đề B vẫn đúng nếu ta thay '$= 0$' bằng '$= \alpha_s$' trong (103), với các giá trị $\alpha_s$ bất kỳ.

126. $[M46]$ Liệu phép toán trích xuất bit có trọng số lớn nhất, $2^{\lambda x}$, có đòi hỏi $\Omega(\log\log n)$ bước trong một máy RAM cơ bản $n$-bit hay không? (Xem bài tập 110.)

127. $[HM40]$ Chứng minh rằng cần ít nhất $\Omega(\log n / \log\log n)$ bước từ rộng để tính hàm chẵn lẻ (parity function), $(\nu x) \bmod 2$, bằng cách sử dụng lý thuyết độ phức tạp mạch. [*Gợi ý:* Mọi phép toán từ rộng đều thuộc lớp độ phức tạp $\text{AC}_0$.]

128. $[M46]$ Liệu $(\nu x) \bmod 2$ có thể được tính trong $O(\log n / \log\log n)$ bước từ rộng hay không?

129. $[M46]$ Liệu phép cộng ngang (sideways addition) có đòi hỏi $\Omega(\log n)$ bước từ rộng hay không?

130. $[M46]$ Liệu có tồn tại một hằng số $n$-bit $a$ sao cho hàm $(a \ll x) \bmod 2^n$ đòi hỏi $\Omega(\log n)$ bước từ rộng $n$-bit hay không?

131. ► $[23]$ Viết một chương trình `MMIX` cho Thuật toán R khi đồ thị được biểu diễn bằng các danh sách cung. Các nút đỉnh có ít nhất hai trường, được gọi là `LINK` và `ARCS`, và các nút cung có các trường `TIP` và `NEXT`, như đã giải thích trong Mục 7. Ban đầu tất cả các trường `LINK` đều bằng không, ngoại trừ ở tập hợp các đỉnh cho trước $Q$, vốn được biểu diễn dưới dạng một danh sách vòng. Chương trình của bạn cần thay đổi danh sách vòng đó sao cho nó biểu diễn tập hợp $R$ gồm tất cả các đỉnh đi tới được.

132. ► $[M27]$ Một *clique* (đồ thị con đầy đủ) trong một đồ thị là một tập hợp các đỉnh đôi một kề nhau; một clique được gọi là *cực đại* (*maximal*) nếu nó không bị chứa trong bất kỳ clique nào khác. Mục đích của bài tập này là thảo luận một thuật toán của J. K. M. Moody và J. Hollis, cung cấp một cách thuận tiện để tìm mọi clique cực đại của một đồ thị không quá lớn, sử dụng các phép toán trên bit.

Giả sử $G$ là một đồ thị có $n$ đỉnh $V = \{0, 1, \dots, n - 1\}$. Đặt $\rho_v = \sum\{\,2^u \mid u \text{ --- } v \text{ hoặc } u = v\,\}$ là hàng thứ $v$ của ma trận kề phản xạ của $G$, và đặt $\delta_v = \sum\{\,2^u \mid u \ne v\,\} = 2^n - 1 - 2^v$. Mọi tập con $U \subseteq V$ đều biểu diễn được dưới dạng một số nguyên $n$-bit $\sigma(U) = \sum_{u \in U} 2^u$; chẳng hạn, $\delta_v = \sigma(V \setminus v)$. Ta cũng định nghĩa phép giao trên bit

$$\tau(U) \;=\; \operatorname*{\&}_{0 \le u < n} (u \in U \mathbin{?} \rho_u \mathbin{:} \delta_u).$$

Ví dụ, nếu $n = 5$ ta có $\tau(\{0, 2\}) = \rho_0 \mathbin{\&} \delta_1 \mathbin{\&} \rho_2 \mathbin{\&} \delta_3 \mathbin{\&} \delta_4$.

<!-- [Vol. 4A | Book Page 195 | PDF Page 212] -->
<a id="page-195"></a>

   - a) Chứng minh rằng $U$ là một clique khi và chỉ khi $\tau(U) = \sigma(U)$.
   - b) Chỉ ra rằng nếu $\tau(U) = \sigma(T)$ thì $T$ là một clique.
   - c) Với $1 \le k \le n$, xét $2^k$ phép giao trên bit

$$C_k \;=\; \Bigl\{\, \operatorname*{\&}_{0 \le u < k} (u \in U \mathbin{?} \rho_u \mathbin{:} \delta_u) \;\Big|\; U \subseteq \{0, 1, \dots, k - 1\} \,\Bigr\},$$

và gọi $C_k^+$ là các phần tử cực đại của $C_k$. Chứng minh rằng $U$ là một clique cực đại khi và chỉ khi $\sigma(U) \in C_n^+$.
   - d) Giải thích cách tính $C_k^+$ từ $C_{k-1}^+$, bắt đầu với $C_0^+ = \{2^n - 1\}$.

133. ► $[20]$ Cho một đồ thị $G$, làm thế nào để có thể sử dụng thuật toán của bài tập 132 nhằm tìm (a) tất cả các tập đỉnh độc lập cực đại? (b) tất cả các phủ đỉnh cực tiểu (các tập hợp chạm tới mọi cạnh)?

134. $[15]$ Chín lớp ánh xạ cho các giá trị tam phân xuất hiện trong (119), (123), và (124). Biểu diễn (128) thuộc về lớp nào, nếu $a = 0$, $b = *$, $c = 1$?

135. $[22]$ Łukasiewicz đã đưa thêm một vài phép toán ngoài (127) vào logic ba giá trị của ông: $\lnot x$ (phủ định) đổi chỗ $0$ với $1$ nhưng giữ nguyên $*$; $\diamond x$ (khả năng) được định nghĩa là $\lnot x \Rightarrow x$; $\boxdot x$ (tất yếu) được định nghĩa là $\lnot\diamond\lnot x$; và $x \Leftrightarrow y$ (tương đương) được định nghĩa là $(x \Rightarrow y) \land (y \Rightarrow x)$. Hãy giải thích cách thực hiện các phép toán này bằng cách sử dụng biểu diễn (128).

136. $[29]$ Hãy gợi ý các cách mã hóa hai bit cho các phép toán hai ngôi trên tập hợp $\{a, b, c\}$ được xác định bởi các "bảng nhân" sau đây:

$$\text{(a)} \ \begin{pmatrix} a & b & c \\ b & c & c \\ c & c & c \end{pmatrix}; \qquad \text{(b)} \ \begin{pmatrix} a & c & b \\ c & b & a \\ b & a & c \end{pmatrix}; \qquad \text{(c)} \ \begin{pmatrix} a & b & a \\ a & a & c \\ a & b & c \end{pmatrix}.$$

137. $[21]$ Chỉ ra rằng phép toán trong bài tập 136(c) đơn giản hơn khi dùng các véctơ đóng gói như (131) so với khi dùng dạng không đóng gói (130).

138. $[24]$ Tìm một ví dụ về cách mã hóa ba-trạng-thái-thành-hai-bit mà trong đó lớp $\text{V}_a$ là tốt nhất.

139. $[25]$ Nếu $x$ và $y$ là các bit có dấu $0$, $+1$, hoặc $-1$, thì cách mã hóa 2-bit nào là tốt để tính tổng của chúng $(z_1 z_2)_3 = x + y$, trong đó $z_1$ và $z_2$ cũng được đòi hỏi phải là các bit có dấu? (Đây là một "bộ bán tổng" — "half adder" — cho các số tam phân cân bằng.)

140. $[27]$ Thiết kế một *bộ tổng đầy đủ* (*full adder*) tiết kiệm cho các số tam phân cân bằng: Chỉ ra cách tính các bit có dấu $u$ và $v$ sao cho $3u + v = x + y + z$ khi $x, y, z \in \{0, +1, -1\}$.

141. ► $[30]$ *Các số Ulam* $\langle U_1, U_2, \dots \rangle = \langle 1, 2, 3, 4, 6, 8, 11, 13, 16, 18, 26, \dots \rangle$ được định nghĩa với $n \ge 3$ bằng cách đặt $U_n$ là số nguyên nhỏ nhất $> U_{n-1}$ có một biểu diễn *duy nhất* $U_n = U_j + U_k$ với $0 < j < k < n$. Hãy chỉ ra rằng một triệu số Ulam có thể được tính nhanh chóng với sự trợ giúp của các kỹ thuật trên bit.

142. ► $[33]$ Một hình lập phương con như ${*}10{*}1{*}01$ có thể được biểu diễn bằng mã dấu sao $10010100$ và mã bit $01001001$, như trong (85); nhưng nhiều cách mã hóa khác cũng khả dĩ. Sơ đồ biểu diễn nào cho các hình lập phương con hoạt động tốt nhất, để tìm các nguyên nhân nguyên tố (prime implicants) bằng thuật toán dựa trên hợp giải (consensus) của bài tập 7.1.1–31?

143. $[20]$ Giả sử $x$ là một số 64-bit biểu diễn một bàn cờ vua $8 \times 8$, với một bit $1$ tại mỗi vị trí có mặt một quân mã. Hãy tìm một công thức cho số 64-bit $f(x)$ có một số $1$ tại mọi vị trí mà một quân mã của $x$ có thể đi tới sau một nước đi. Ví dụ, các quân mã trắng ở thời điểm bắt đầu ván cờ tương ứng với $x = \texttt{\#42}$; khi đó $f(x) = \texttt{\#a51800}$.

144. $[16]$ Nút nào là nút anh em (sibling) của nút $j$ trong một đống nằm ngang (sideways heap)? (Xem (134).)

145. $[17]$ Hãy giải thích ý nghĩa của (137) khi $h$ *nhỏ hơn* chiều cao của $j$.

<!-- [Vol. 4A | Book Page 196 | PDF Page 213] -->
<a id="page-196"></a>

146. ► $[M20]$ Chứng minh công thức (138), liên hệ giữa hai hàm $\rho$ và $\lambda$.

147. ► $[M20]$ Những giá trị nào của $\pi v$, $\beta v$, $\alpha v$, và $\tau j$ xuất hiện trong Thuật toán V khi rừng là
   - a) đồ thị có hướng rỗng với các đỉnh $\{v_1, \dots, v_n\}$ và không có cung nào?
   - b) đường đi có hướng $v_n \longrightarrow \cdots \longrightarrow v_2 \longrightarrow v_1$?

148. $[M21]$ Khi tiền xử lý cho Thuật toán V, liệu có thể xảy ra trường hợp $\beta x_3 \longrightarrow^* \beta y_2 \longrightarrow^* \beta x_2 \longrightarrow^* \beta y_1 \longrightarrow^* \beta x_1$ trong $S$ khi $x_3 \longrightarrow x_2 \longrightarrow x_1 \longrightarrow \Lambda$ và $y_2 \longrightarrow y_1 \longrightarrow \Lambda$ trong rừng hay không? (Nếu có, hai cây khác nhau bị "vướng vào nhau" trong $S$.)

149. ► $[23]$ Thiết kế một thủ tục tiền xử lý cho Thuật toán V.

150. ► $[25]$ Cho một mảng gồm các phần tử $A_1, \dots, A_n$, bài toán *truy vấn giá trị nhỏ nhất trên đoạn* (*range minimum query* — RMQ) là xác định $k(i, j)$ sao cho $A_{k(i,j)} = \min(A_i, \dots, A_j)$ với bất kỳ cặp chỉ số cho trước nào $i$ và $j$ thỏa mãn $1 \le i \le j \le n$. Chứng minh rằng Thuật toán V sẽ giải được bài toán này, sau khi $O(n)$ bước tiền xử lý trên mảng $A$ đã chuẩn bị xong các bảng cần thiết $(\pi, \beta, \alpha, \tau)$. *Gợi ý:* Xét cây tìm kiếm nhị phân được xây dựng từ dãy khóa $(p(1), p(2), \dots, p(n))$, trong đó $p$ là một phép hoán vị của $\{1, 2, \dots, n\}$ sao cho $A_{p(1)} \le A_{p(2)} \le \cdots \le A_{p(n)}$.

151. $[22]$ Ngược lại, hãy chỉ ra rằng bất kỳ thuật toán nào cho bài toán truy vấn giá trị nhỏ nhất trên đoạn cũng đều có thể được dùng để tìm tổ tiên chung gần nhất, với hiệu quả về bản chất là tương đương.

152. $[M21]$ Chứng minh rằng Thuật toán V là đúng đắn.

153. ► $[M20]$ Các con trỏ trong một chồng điều hướng (navigation pile) như (144) có thể được đóng gói vào một xâu nhị phân chẳng hạn như

![Xâu nhị phân chồng điều hướng bài tập 153](../../assets/vol4a/fig_p196_ex153_nav_pile.png)

Con trỏ cho nút $j$ kết thúc tại vị trí bit nào (tính từ bên trái)?

154. $[20]$ Các đường màu xám trong Hình 14 cho thấy mỗi ngũ giác được hợp thành từ mười hình tam giác như thế nào. Phép phân rã nào của mặt phẳng hyperbol được xác định bởi riêng những đường màu xám đó, khi bỏ đi các cạnh ngũ giác màu đen?

155. ► $[M21]$ Chứng minh rằng $(x\phi) \bmod 1 = (\alpha 0)_{1/\phi}$ khi $\alpha$ là mã negaFibonacci của $x$.

156. $[21]$ Thiết kế các thuật toán (a) để chuyển đổi một số nguyên cho trước $x$ sang mã negaFibonacci $\alpha$ của nó, và (b) để chuyển đổi một mã negaFibonacci cho trước $\alpha$ sang $x = N(\alpha)$.

157. $[M21]$ Giải thích công thức đệ quy (148) cho số liền trước và số liền sau negaFibonacci.

158. $[M26]$ Giả sử $\alpha = a_n\dots a_1$ là mã nhị phân cho $F(\alpha 0) = a_n F_{n+1} + \cdots + a_1 F_2$ trong hệ đếm Fibonacci chuẩn (146). Hãy phát triển các phương pháp tương tự như (148) và (149) để tăng và giảm các từ mã như vậy.

159. $[M34]$ Bài tập 7 chỉ ra rằng việc chuyển đổi qua lại giữa hệ đếm nhị phân âm và hệ đếm nhị phân là rất dễ dàng. Hãy thảo luận việc chuyển đổi giữa các từ mã negaFibonacci và các mã Fibonacci thông thường trong bài tập 158.

160. $[M29]$ Chứng minh rằng (150) và (151) mang lại các nhãn mã nhất quán cho lưới ngũ giác.

161. $[20]$ Các ô của một bàn cờ vua có thể được tô hai màu đen và trắng, sao cho các ô kề nhau có màu khác nhau. Lưới ngũ giác có tính chất này hay không?

162. ► $[HM37]$ Giải thích cách vẽ lưới ngũ giác ở Hình 14. Những đường tròn nào có mặt trong hình?

163. $[HM41]$ Hãy nghĩ ra một cách để điều hướng qua các hình tam giác trong phép lát ở Hình 18.

164. $[23]$ Định nghĩa gốc của phép custer hóa vào năm 1957 không phải là (157) mà là

$$\operatorname{custer}'(X) = X \mathbin{\&} {\sim}(X_{\text{NW}} \mathbin{\&} X_{\text{N}} \mathbin{\&} X_{\text{NE}} \mathbin{\&} X_{\text{W}} \mathbin{\&} X_{\text{E}} \mathbin{\&} X_{\text{SW}} \mathbin{\&} X_{\text{S}} \mathbin{\&} X_{\text{SE}}).$$

Tại sao (157) lại được ưa chuộng hơn?

<!-- [Vol. 4A | Book Page 197 | PDF Page 214] -->
<a id="page-197"></a>

165. $[21]$ (R. A. Kirsch.) Thảo luận việc tính toán của ô-tô-mát tế bào $3 \times 3$ với

$$X^{(t+1)} = \operatorname{custer}(\overline{X}^{(t)}) = {\sim}X^{(t)} \mathbin{\&} (X_{\text{N}}^{(t)} \mid X_{\text{W}}^{(t)} \mid X_{\text{E}}^{(t)} \mid X_{\text{S}}^{(t)}).$$

166. $[M23]$ Gọi $f(M, N)$ là số lượng tối đa các pixel đen trong một bitmap $M \times N$ là $X$ sao cho $X = \operatorname{custer}(X)$. Chứng minh rằng $f(M, N) = \frac{4}{5}MN + O(M + N)$.

167. $[24]$ (*Trò chơi Life.*) Nếu bitmap $X$ biểu diễn một mảng các tế bào đang chết ($0$) hoặc đang sống ($1$), thì hàm Boole

$$f(x_{\text{NW}}, \dots, x, \dots, x_{\text{SE}}) = \bigl[2 < x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + \tfrac{1}{2}x + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}} < 4\bigr]$$

có thể dẫn tới những lịch sử sự sống đáng kinh ngạc khi nó chi phối một ô-tô-mát tế bào như trong (158).
   - a) Tìm một cách để tính $f$ bằng một chuỗi Boole gồm 26 bước hoặc ít hơn.
   - b) Gọi $X_j^{(t)}$ là hàng thứ $j$ của $X$ tại thời điểm $t$. Chỉ ra rằng $X_j^{(t+1)}$ có thể được tính trong nhiều nhất 23 bước từ rộng, như một hàm của ba hàng $X_{j-1}^{(t)}$, $X_j^{(t)}$, và $X_{j+1}^{(t)}$.

168. ► $[23]$ Để giữ cho một hình ảnh là hữu hạn, ta có thể quy định rằng một ô-tô-mát tế bào $3 \times 3$ xử lý một bitmap $M \times N$ như một *mặt xuyến* (*torus*), cuộn tròn liền mạch giữa cạnh trên với cạnh dưới và giữa cạnh trái với cạnh phải. Tác vụ mô phỏng hoạt động của nó một cách hiệu quả bằng các phép toán trên bit hơi lắt léo: Ta muốn cực tiểu hóa số lần truy cập bộ nhớ, thế nhưng mỗi giá trị pixel mới lại phụ thuộc vào các giá trị cũ nằm ở mọi phía. Hơn nữa việc dịch các bit giữa các từ kề nhau thường khá bất tiện, gây quá tải sức chứa của một thanh ghi.

Hãy chỉ ra rằng những khó khăn như vậy có thể được khắc phục bằng cách duy trì một mảng gồm các từ $n$-bit $A_{jk}$ với $0 \le j \le M$ và $0 \le k \le N' = \lceil N/(n - 2) \rceil$. Nếu $j \ne M$ và $k \ne 0$, từ $A_{jk}$ sẽ chứa các pixel của hàng $j$ và các cột từ $(k - 1)(n - 2)$ đến hết $k(n - 2) + 1$; các từ còn lại $A_{Mk}$ và $A_{j0}$ cung cấp không gian đệm phụ trợ. (Lưu ý rằng một số bit của raster xuất hiện hai lần.)

169. $[22]$ Tiếp tục hai bài tập trước, điều gì xảy ra với chú mèo Cheshire ở Hình 17(a) khi nó phải trải qua những thăng trầm của trò chơi Life, trong một mặt xuyến $26 \times 31$?

170. ► $[21]$ Ô-tô-mát làm mảnh Guo–Hall tạo ra kết quả gì khi đầu vào là một hình chữ nhật đen đặc gồm $M$ hàng và $N$ cột? Quá trình đó mất bao lâu?

171. $[24]$ Tìm một chuỗi Boole có độ dài $\le 25$ để tính hàm làm mảnh cục bộ $g(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$ của (159), có hoặc không có các trường hợp bổ sung trong (160).

172. $[M29]$ Chứng minh hoặc bác bỏ: Nếu một mẫu hình chứa ba pixel đen đôi một là ô lân cận kiểu vua của nhau, thì thủ tục Guo–Hall được mở rộng bởi (160) sẽ làm giảm bớt nó, trừ phi không có pixel nào trong số đó có thể bị loại bỏ mà không phá hủy tính liên thông.

173. ► $[M30]$ Các hình ảnh raster thường cần được làm sạch nếu chúng chứa dữ liệu nhiễu. Ví dụ, những chấm đen hoặc trắng vô tình xuất hiện rất có thể sẽ làm hỏng kết quả khi một thuật toán làm mảnh được sử dụng để nhận dạng ký tự quang học.

Ta nói rằng một bitmap $X$ là *đóng* (*closed*) nếu mọi pixel trắng đều là một phần của một hình vuông $2 \times 2$ gồm các pixel trắng, và là *mở* (*open*) nếu mọi pixel đen đều là một phần của một hình vuông $2 \times 2$ gồm các pixel đen. Đặt

$$X^D = \operatorname*{\&}\{\,Y \mid Y \supseteq X \text{ và } Y \text{ là đóng}\,\}; \qquad X^L = \operatorname*{\mathbf{|}}\{\,Y \mid Y \subseteq X \text{ và } Y \text{ là mở}\,\}.$$

Một bitmap được gọi là *sạch* (*clean*) nếu nó bằng $X^{DL}$ với một $X$ nào đó. Chẳng hạn, ta có thể có

![Các bitmap sạch bài tập 173](../../assets/vol4a/fig_p197_ex173_clean.png)

Tổng quát $X^D$ "sẫm hơn" ("darker") so với $X$, trong khi $X^L$ "sáng hơn" ("lighter"): $X^D \supseteq X \supseteq X^L$.
   - a) Chứng minh rằng $(X^{DL})^{DL} = X^{DL}$. *Gợi ý:* $X \subseteq Y$ suy ra $X^D \subseteq Y^D$ và $X^L \subseteq Y^L$.
   - b) Chỉ ra rằng $X^D$ có thể được tính bằng một bước của một ô-tô-mát tế bào $3 \times 3$.

<!-- [Vol. 4A | Book Page 198 | PDF Page 215] -->
<a id="page-198"></a>

174. $[M46]$ (M. Minsky và S. Papert.) Liệu có một thuật toán co nhỏ ba chiều nào bảo toàn tính liên thông, tương tự như (161) hay không?

175. $[15]$ Chú mèo Cheshire có bao nhiêu thành phần đen liên thông *kiểu xe*?

176. $[M24]$ Gọi $G$ là đồ thị có các đỉnh là các pixel đen của một bitmap cho trước $X$, với $u \text{ --- } v$ khi $u$ và $v$ cách nhau một nước đi của quân vua. Gọi $G'$ là đồ thị tương ứng sau khi phép biến đổi co nhỏ (161) đã được áp dụng. Mục đích của bài tập này là chỉ ra rằng số thành phần liên thông của $G'$ bằng số thành phần của $G$ trừ đi số đỉnh cô lập của $G$.

Đặt $N_{(i,j)} = \{(i, j), (i - 1, j), (i - 1, j + 1), (i, j + 1)\}$ là pixel $(i, j)$ cùng với các ô lân cận phía bắc và/hoặc phía đông của nó. Với mỗi $v \in G$ đặt $S(v) = \{v' \in G' \mid v' \in N_v\}$.
   - a) Chứng minh rằng $S(v)$ rỗng khi và chỉ khi $v$ là đỉnh cô lập trong $G$.
   - b) Nếu $u \text{ --- } v$ trong $G$, $u' \in S(u)$, và $v' \in S(v)$, hãy chứng minh rằng $u' \text{ ---}^* v'$ trong $G'$.
   - c) Với mỗi $v' \in G'$ đặt $S'(v') = \{v \in G \mid v' \in N_v\}$. Tập $S'(v')$ có luôn khác rỗng hay không?
   - d) Nếu $u' \text{ --- } v'$ trong $G'$, $u \in S'(u')$, và $v \in S'(v')$, hãy chứng minh rằng $u \text{ ---}^* v$ trong $G$.
   - e) Do đó có một tương ứng một-một giữa các thành phần không tầm thường của $G$ và các thành phần của $G'$.

177. $[M22]$ Tiếp tục bài tập 176, hãy chứng minh một kết quả tương tự cho các pixel trắng.

178. $[20]$ Nếu $X$ là một bitmap $M \times N$, gọi $X^*$ là bitmap $M \times (2N + 1)$ được xác định bởi $X \ddagger \bigl(X \mid (X \ll 1)\bigr)$. Chỉ ra rằng các thành phần liên thông kiểu vua của $X^*$ cũng đồng thời liên thông kiểu xe, và bitmap $X^*$ có cùng "cây bao quanh" ("surroundedness tree") (162) giống như $X$.

![Chú mèo Cheshire kéo giãn bài tập 178](../../assets/vol4a/fig_p198_ex178_stretched_cat.png)

179. ► $[34]$ Thiết kế một thuật toán xây dựng cây bao quanh của một bitmap $M \times N$ cho trước, quét hình ảnh từng hàng một như đã thảo luận trong bài. (Xem (162) và (163).)

180. ► $[M24]$ Hãy số hóa đường hyperbol $y^2 = x^2 + 13$ bằng tay, với $0 < y \le 7$.

181. $[HM20]$ Giải thích cách chia nhỏ một đường conic tổng quát (168) với các hệ số hữu tỷ thành các phần đơn điệu sao cho có thể áp dụng Thuật toán T.

182. $[M31]$ Tại sao phương pháp ba thanh ghi (Thuật toán T) lại số hóa chính xác?

183. ► $[M29]$ (G. Rote.) Giải thích tại sao Thuật toán T có thể thất bại nếu điều kiện (v) bị vi phạm.

184. ► $[M22]$ Tìm một dạng toàn phương $Q'(x, y)$ sao cho, khi áp dụng Thuật toán T cho $(x', y')$, $(x, y)$, và $Q'$, nó tạo ra đúng các cạnh giống hệt như khi áp dụng cho $(x, y)$, $(x', y')$, và $Q$, nhưng theo thứ tự ngược lại.

185. ► $[22]$ Thiết kế một thuật toán số hóa đúng đắn một đoạn thẳng nối từ $(\xi, \eta)$ đến $(\xi', \eta')$, khi $\xi$, $\eta$, $\xi'$, và $\eta'$ là các số hữu tỷ, bằng cách đơn giản hóa Thuật toán T.

186. $[HM22]$ Cho ba số phức $(z_0, z_1, z_2)$, xét đường cong được vạch ra bởi

$$B(t) \;=\; (1 - t)^2 z_0 + 2(1 - t)t z_1 + t^2 z_2, \qquad \text{với } 0 \le t \le 1.$$

   - a) Hành vi xấp xỉ của $B(t)$ khi $t$ ở gần $0$ hoặc $1$ là gì?
   - b) Đặt $S(z_0, z_1, z_2) = \{B(t) \mid 0 \le t \le 1\}$. Chứng minh rằng mọi điểm của $S(z_0, z_1, z_2)$ đều nằm trên hoặc bên trong tam giác có các đỉnh là $z_0, z_1,$ và $z_2$.
   - c) Đúng hay sai? $S(w + \zeta z_0, w + \zeta z_1, w + \zeta z_2) = w + \zeta S(z_0, z_1, z_2)$.
   - d) Chứng minh rằng $S(z_0, z_1, z_2)$ là một phần của một đường thẳng khi và chỉ khi $z_0, z_1,$ và $z_2$ thẳng hàng; ngược lại nó là một phần của một đường parabol.

<!-- [Vol. 4A | Book Page 199 | PDF Page 216] -->
<a id="page-199"></a>

   - e) Chứng minh rằng nếu $0 \le \theta \le 1$, ta có hệ thức truy hồi

$$S(z_0, z_1, z_2) \;=\; S\bigl(z_0, (1 - \theta)z_0 + \theta z_1, B(\theta)\bigr) \cup S\bigl(B(\theta), (1 - \theta)z_1 + \theta z_2, z_2\bigr).$$

187. $[M29]$ Tiếp tục bài tập 186, hãy chỉ ra cách số hóa $S(z_0, z_1, z_2)$ bằng phương pháp ba thanh ghi (Thuật toán T). Để có kết quả tốt nhất, các bản số hóa của $S(z_2, z_1, z_0)$ và $S(z_0, z_1, z_2)$ phải tạo ra cùng các cạnh như nhau, nhưng theo thứ tự ngược lại.

188. ► $[25]$ Các hình ảnh bitmap thường có thể được xem một cách thuận tiện bằng cách sử dụng các pixel mang *các sắc độ xám* (*shades of gray*) thay vì chỉ đen hoặc trắng. Các mức xám như vậy thường là các giá trị 8-bit nằm trong khoảng từ $0$ (đen) đến $255$ (trắng); lưu ý rằng quy ước đen/trắng theo truyền thống bị *đảo ngược* so với trường hợp 1-bit. Một bitmap $m \times n$ có độ phân giải 600 chấm trên một inch (dpi) tương ứng rất đẹp với hình ảnh đa mức xám $(m/8) \times (n/8)$ có độ phân giải 75 pixel trên một inch thu được bằng cách ánh xạ mỗi mảng con $8 \times 8$ gồm các pixel 1-bit thành mức xám $\lfloor 255(1 - k/64)^{1/\gamma} + \frac{1}{2} \rfloor$, trong đó $\gamma = 1.3$ và $k$ là số lượng bit $1$ trong mảng con đó.

Hãy viết một thủ tục `MMIX` chuyển đổi một mảng $m \times n$ cho trước `BITMAP` thành hình ảnh $(m/8) \times (n/8)$ tương ứng `GRAYMAP`, giả sử rằng $m = 8m'$ và $n = 64n'$.

189. $[25]$ Cho một bitmap $64 \times 64$, cách tốt để (a) chuyển vị nó, hoặc (b) quay nó đi một góc $90^\circ$, bằng cách sử dụng các phép toán trên các số 64-bit là gì?

190. $[23]$ Một *mẫu hình chẵn lẻ* (*parity pattern*) có chiều dài $m$ và chiều rộng $n$ là một ma trận $m \times n$ gồm các số $0$ và $1$ với tính chất là mỗi phần tử đều bằng tổng của các ô lân cận kiểu xe của nó, theo $\bmod 2$. Ví dụ,

$$\begin{matrix} 1 & 1 \\ 0 & 0 \\ 1 & 1 \end{matrix}, \qquad \begin{matrix} 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 1 \\ 0 & 1 & 0 & 1 \end{matrix}, \qquad \begin{matrix} 0 & 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 & 1 \\ 0 & 1 & 0 & 1 & 0 \end{matrix}, \qquad \begin{matrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{matrix}, \qquad \text{và} \qquad \begin{matrix} 0 & 1 & 1 & 1 & 0 \\ 1 & 0 & 1 & 0 & 1 \\ 1 & 1 & 0 & 1 & 1 \\ 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 \end{matrix}$$

là các mẫu hình chẵn lẻ có kích thước $3 \times 2$, $4 \times 4$, $3 \times 5$, $5 \times 3$, và $5 \times 5$.
   - a) Nếu các véctơ nhị phân $\alpha_1, \alpha_2, \dots, \alpha_m$ là các hàng của một mẫu hình chẵn lẻ, hãy chỉ ra rằng $\alpha_2, \dots, \alpha_m$ đều có thể được tính từ hàng đầu tiên $\alpha_1$ bằng cách sử dụng các phép toán trên bit. Do đó có nhiều nhất một mẫu hình chẵn lẻ $m \times n$ có thể bắt đầu bằng một véctơ bit cho trước bất kỳ.
   - b) Đúng hay sai: Tổng ($\bmod 2$) của hai mẫu hình chẵn lẻ $m \times n$ là một mẫu hình chẵn lẻ.
   - c) Một mẫu hình chẵn lẻ được gọi là *hoàn hảo* (*perfect*) nếu nó không chứa hàng hay cột nào gồm toàn số không. Ví dụ, ba trong số các ma trận ở trên là hoàn hảo, nhưng các ví dụ $3 \times 2$ và $3 \times 5$ thì không. Chỉ ra rằng mọi mẫu hình chẵn lẻ $m \times n$ đều chứa một mẫu hình chẵn lẻ hoàn hảo làm ma trận con. Hơn nữa, tất cả các ma trận con như vậy đều có cùng kích thước, $m' \times n'$, trong đó $m' + 1$ là một ước của $m + 1$ và $n' + 1$ là một ước của $n + 1$.
   - d) Có một mẫu hình chẵn lẻ hoàn hảo có hàng đầu tiên là $0011$, nhưng không có mẫu hình nào như vậy bắt đầu bằng $01010$. Liệu có một cách đơn giản nào để quyết định xem một véctơ nhị phân cho trước có phải là hàng trên cùng của một mẫu hình chẵn lẻ hoàn hảo hay không?
   - e) Chứng minh rằng có một mẫu hình chẵn lẻ hoàn hảo duy nhất bắt đầu bằng $1\overbrace{0\dots 0}^{n-1}$.

191. $[M30]$ Một *mẫu hình chẵn lẻ cuộn vòng* (*wraparound parity pattern*) tương tự như các mẫu hình chẵn lẻ ở bài tập 190, ngoại trừ việc phần tử ngoài cùng bên trái và ngoài cùng bên phải của mỗi hàng cũng là các ô lân cận của nhau.
   - a) Tìm một mối liên hệ đơn giản giữa mẫu hình chẵn lẻ có chiều rộng $n$ bắt đầu bằng $\alpha$ và mẫu hình chẵn lẻ cuộn vòng có chiều rộng $2n + 2$ bắt đầu bằng $0\alpha 0\alpha^R$.
   - b) Các đa thức Fibonacci $F_j(x)$ được định nghĩa bởi hệ thức truy hồi

$$F_0(x) = 0, \qquad F_1(x) = 1, \qquad \text{và} \qquad F_{j+1}(x) = x F_j(x) + F_{j-1}(x) \quad \text{với } j \ge 1.$$

Chỉ ra rằng có một mối liên hệ đơn giản giữa các mẫu hình chẵn lẻ cuộn vòng bắt đầu bằng $10\dots 0$ ($N - 1$ số không) và các đa thức Fibonacci theo modulo $x^N + 1$. *Gợi ý:* Xét $F_j(x^{-1} + 1 + x)$, và thực hiện số học theo $\bmod 2$ cũng như $\bmod (x^N + 1)$.

<!-- [Vol. 4A | Book Page 200 | PDF Page 217] -->
<a id="page-200"></a>

   - c) Nếu $\alpha$ là xâu nhị phân $a_1\dots a_n$, đặt $f_\alpha(x) = a_1 x + \cdots + a_n x^n$. Chỉ ra rằng

$$f_{(\alpha_j 0 \alpha_j^R)}(x) \;=\; \bigl(f_\alpha(x) + f_\alpha(x^{-1})\bigr) F_j(x^{-1} + 1 + x) \bmod (x^N + 1) \text{ và } \bmod 2,$$

khi $N = 2n + 2$ và $\alpha_j$ là hàng thứ $j$ của một mẫu hình chẵn lẻ có chiều rộng $n$ bắt đầu bằng $\alpha$.
   - d) Hệ quả là ta có thể tính $\alpha_j$ từ $\alpha$ chỉ trong $O(n^2 \log j)$ bước. *Gợi ý:* Xem bài tập 4.6.3–26; và sử dụng đồng nhất thức $F_{m+n}(x) = F_m(x) F_{n+1}(x) + F_{m-1}(x) F_n(x)$, tổng quát hóa công thức 1.2.8–(6).

192. $[HM38]$ Mẫu hình chẵn lẻ ngắn nhất bắt đầu bằng một xâu cho trước có thể khá dài; chẳng hạn, hóa ra mẫu hình hoàn hảo có chiều rộng $120$ mà hàng đầu tiên là $10\dots 0$ có chiều dài tới $36{,}028{,}797{,}018{,}963{,}966$(!). Mục đích của bài tập này là xem xét cách tính hàm số thú vị

$$c(q) = 1 + \max\{\,m \mid \text{tồn tại một mẫu hình chẵn lẻ hoàn hảo có chiều dài } m \text{ và chiều rộng } q - 1\,\},$$

mà các giá trị ban đầu của nó là $(1, 3, 4, 6, 5, 24, 9, 12, 28)$ với $1 \le q \le 9$ dễ dàng tính được bằng tay.
   - a) Đặc trưng hóa $c(q)$ về mặt đại số, sử dụng các đa thức Fibonacci của bài tập 191.
   - b) Giải thích cách tính $c(q)$ nếu ta biết một số $M$ sao cho $c(q)$ là ước của $M$, và đồng thời ta cũng biết các thừa số nguyên tố của $M$.
   - c) Chứng minh rằng $c(2^e) = 3 \cdot 2^{e-1}$ khi $e > 0$. *Gợi ý:* $F_{2^e}(y)$ có dạng đơn giản, theo $\bmod 2$.
   - d) Chứng minh rằng khi $q$ là số lẻ và không phải là bội của $3$, thì $c(q)$ là một ước của $2^{2e} - 1$, trong đó $e$ là cấp của $2$ theo modulo $q$. *Gợi ý:* $F_{2^e - 1}(y)$ có dạng đơn giản, theo $\bmod 2$.
   - e) Điều gì xảy ra khi $q$ là một bội lẻ của $3$?
   - f) Cuối cùng, hãy giải thích cách xử lý trường hợp khi $q$ là số chẵn.

193. ► $[M21]$ Nếu tồn tại một mẫu hình chẵn lẻ hoàn hảo $m \times n$, khi $m$ và $n$ là số lẻ, hãy chỉ ra rằng cũng tồn tại một mẫu hình chẵn lẻ hoàn hảo $(2m + 1) \times (2n + 1)$. (Những hình fractal tinh xảo sẽ xuất hiện khi nhận xét này được áp dụng lặp đi lặp lại; ví dụ, mẫu hình $5 \times 5$ trong bài tập 190 dẫn tới Hình 20.)

194. $[M24]$ Tìm tất cả các $n \le 383$ mà với đó tồn tại một mẫu hình chẵn lẻ hoàn hảo $n \times n$ có tính đối xứng bậc 8, chẳng hạn như ví dụ trong Hình 20. *Gợi ý:* Các phần tử trên đường chéo của mọi mẫu hình như vậy đều phải bằng không.

![Hình 20. Một mẫu hình chẵn lẻ hoàn hảo 383x383.](../../assets/vol4a/fig20_parity_pattern.png)

195. ► $[HM25]$ Giả sử $A$ là một ma trận nhị phân có các hàng $\alpha_1, \dots, \alpha_m$ với độ dài $n$. Hãy giải thích cách sử dụng các phép toán trên bit để tính hạng $m - r$ của $A$ trên trường nhị phân $\{0, 1\}$, và để tìm các véctơ nhị phân độc lập tuyến tính $\theta_1, \dots, \theta_r$ có độ dài $m$ sao cho $\theta_j A = 0\dots 0$ với $1 \le j \le r$. *Gợi ý:* Xem thuật toán "tam giác hóa" cho không gian hạch (null space), Thuật toán 4.6.2N.

196. $[21]$ (K. Thompson, 1992.) Các số nguyên trong phạm vi $0 \le x < 2^{31}$ có thể được mã hóa thành một xâu gồm tối đa sáu byte $\alpha(x) = \alpha_1\dots \alpha_l$ theo cách sau đây: Nếu $x < 2^7$, đặt $l \leftarrow 1$ và $\alpha_1 \leftarrow x$. Ngược lại viết $x = (x_5\dots x_1 x_0)_{64}$; đặt $l \leftarrow \lceil (\lambda x)/5 \rceil$, $\alpha_1 \leftarrow 2^8 - 2^{8-l} + x_{l-1}$, và $\alpha_j = 2^7 + x_{l-j}$ với $2 \le j \le l$. Lưu ý rằng $\alpha(x)$ chứa một byte bằng không khi và chỉ khi $x = 0$.
   - a) Mã hóa của `#a`, `#3a3`, `#7b97`, và `#1d141` là gì?
   - b) Nếu $x \le x'$, hãy chứng minh rằng $\alpha(x) \le \alpha(x')$ theo thứ tự từ điển.
   - c) Giả sử một dãy các giá trị $x^{(1)}x^{(2)}\dots x^{(n)}$ đã được mã hóa thành một xâu byte $\alpha(x^{(1)})\alpha(x^{(2)})\dots \alpha(x^{(n)})$, và gọi $\alpha_k$ là byte thứ $k$ trong xâu đó. Hãy chỉ ra rằng rất dễ xác định giá trị $x^{(i)}$ đã sinh ra $\alpha_k$, bằng cách nhìn vào một vài byte lân cận nếu cần.

<!-- [Vol. 4A | Book Page 201 | PDF Page 218] -->
<a id="page-201"></a>

197. $[22]$ Bộ Ký tự Vạn năng (Universal Character Set — UCS), còn được gọi là Unicode, là một ánh xạ chuẩn từ các ký tự sang các điểm mã (codepoint) nguyên $x$ nằm trong phạm vi $0 \le x < 2^{20} + 2^{16}$. Một cách mã hóa gọi là UTF-16 biểu diễn các số nguyên như vậy bằng một hoặc hai wyde $\beta(x) = \beta_1$ hoặc $\beta(x) = \beta_1\beta_2$, theo cách sau đây: Nếu $x < 2^{16}$ thì $\beta(x) = x$; ngược lại

$$\beta_1 = \texttt{\#d800} + \lfloor y/2^{10} \rfloor \text{ và } \beta_2 = \texttt{\#dc00} + (y \bmod 2^{10}), \text{ trong đó } y = x - 2^{16}.$$

Hãy trả lời các câu hỏi (a), (b), và (c) của bài tập 196 cho cách mã hóa này.

198. ► $[21]$ Các ký tự Unicode thường được biểu diễn dưới dạng các xâu byte sử dụng một sơ đồ gọi là UTF-8, chính là cách mã hóa của bài tập 196 khi thu hẹp trên các số nguyên nằm trong phạm vi $0 \le x < 2^{20} + 2^{16}$. Lưu ý rằng UTF-8 bảo toàn một cách hiệu quả bộ ký tự ASCII chuẩn (các điểm mã với $x < 2^7$), và nó khá khác biệt so với UTF-16.

Gọi $\alpha_1$ là byte đầu tiên của một xâu UTF-8 $\alpha(x)$. Hãy chỉ ra rằng có các hằng số nguyên tương đối nhỏ $a$, $b$, và $c$ sao cho chỉ cần bốn phép toán trên bit

$$\bigl(a \gg ((\alpha_1 \gg b) \mathbin{\&} c)\bigr) \mathbin{\&} 3$$

là đủ để xác định số lượng $l - 1$ byte nằm giữa $\alpha_1$ và điểm kết thúc của $\alpha(x)$.

199. ► $[23]$ Một người nào đó có thể cố tình mã hóa `#a` thành `#c08a` hoặc `#e0808a` hoặc `#f080808a` trong UTF-8, bởi vì thuật toán giải mã hiển nhiên đều cho ra cùng một kết quả trong mỗi trường hợp. Nhưng những dạng dài một cách không cần thiết như vậy là bất hợp lệ, bởi vì chúng có thể dẫn tới các lỗ hổng bảo mật.

Giả sử $\alpha_1$ và $\alpha_2$ là các byte sao cho $\alpha_1 \ge \texttt{\#80}$ và $\texttt{\#80} \le \alpha_2 < \texttt{\#c0}$. Hãy tìm một cách không rẽ nhánh để quyết định xem liệu $\alpha_1$ và $\alpha_2$ có phải là hai byte đầu tiên của ít nhất một xâu UTF-8 hợp lệ $\alpha(x)$ hay không.

200. $[20]$ Hãy giải thích nội dung của thanh ghi `$3` sau khi ba lệnh `MMIX` sau đây được thực thi: `MOR $1,$0,#94; MXOR $2,$0,#94; SUBU $3,$1,$2`.

201. $[20]$ Giả sử $x = (x_{15}\dots x_1 x_0)_{16}$ có mười sáu chữ số hệ thập lục phân. Một lệnh `MMIX` duy nhất nào sẽ biến mỗi chữ số khác không thành `f`, trong khi vẫn giữ nguyên các chữ số không?

202. $[20]$ Hai lệnh nào sẽ biến các wyde khác không của một octabyte thành `#ffff`?

203. $[22]$ Giả sử ta muốn chuyển đổi một tetrabyte $x = (x_7\dots x_1 x_0)_{16}$ thành octabyte $y = (y_7\dots y_1 y_0)_{256}$, trong đó $y_j$ là mã ASCII cho chữ số hệ thập lục phân $x_j$. Ví dụ, nếu $x = \texttt{\#1234abcd}$, thì $y$ phải biểu diễn xâu 8 ký tự `"1234abcd"`. Những cách chọn khéo léo nào cho năm hằng số `a`, `b`, `c`, `d`, và `e` sẽ làm cho các lệnh `MMIX` sau đây thực hiện được công việc đó?

$$\begin{array}{l}
\texttt{MOR t,x,a; \ SLU s,t,4; \ XOR t,s,t; \ AND t,t,b} \\
\texttt{ADD t,t,c; \ MOR s,d,t; \ ADD t,t,e; \ ADD y,t,s}
\end{array}$$

204. ► $[22]$ Các hằng số kỳ diệu $p, q, r, m$ giúp thực hiện được phép trộn bài hoàn hảo chỉ với sáu lệnh `MMIX` là gì? (Xem (175)–(178).)

205. ► $[22]$ Bạn sẽ *tách bài* (*unshuffle*) một cách hoàn hảo trên `MMIX` như thế nào, để đi từ $w$ trong (175) quay trở lại $z$?

206. $[20]$ Phép trộn bài hoàn hảo (175) đôi khi được gọi là một "phép trộn ngoài" ("outshuffle"), để đối chiếu với "phép trộn trong" ("inshuffle") biến $z \mapsto y \ddagger x = (y_{31} x_{31}\dots y_1 x_1 y_0 x_0)_2$; phép trộn ngoài giữ nguyên bit ngoài cùng bên trái và ngoài cùng bên phải của $z$, nhưng phép trộn trong không có điểm bất động nào. Liệu một phép trộn trong có thể được thực hiện hiệu quả ngang bằng một phép trộn ngoài hay không?

207. $[22]$ Sử dụng `MOR` để thực hiện một phép trộn bài hoàn hảo 3-đường hay "kéo khóa ba" ("triple zip"), biến $(x_{63}\dots x_0)_2$ thành $(x_{21} x_{42} x_{63} x_{20}\dots x_2 x_{23} x_{44} x_1 x_{22} x_{43} x_0)_2$, cũng như phép biến đổi ngược của phép trộn này.

208. ► $[23]$ Cách nhanh chóng để `MMIX` chuyển vị một ma trận Boole $8 \times 8$ là gì?

209. ► $[21]$ Phép toán chẵn lẻ hậu tố (suffix parity) $x^\oplus$ của bài tập 36 có dễ tính bằng `MXOR` hay không?

<!-- [Vol. 4A | Book Page 202 | PDF Page 219] -->
<a id="page-202"></a>

210. $[22]$ Một câu đố: Thanh ghi `x` chứa một số $8j + k$, trong đó $0 \le j, k < 8$. Các thanh ghi `a` và `b` chứa các octabyte tùy ý $(a_7\dots a_1 a_0)_{256}$ và $(b_7\dots b_1 b_0)_{256}$. Hãy tìm một dãy gồm bốn lệnh `MMIX` để đưa $a_j \mathbin{\&} b_k$ vào thanh ghi `x`.

211. ► $[M25]$ Bảng chân trị của một hàm Boole $f(x_1, \dots, x_6)$ về bản chất là một số 64-bit $f = \bigl(f(0, 0, 0, 0, 0, 0)\dots f(1, 1, 1, 1, 1, 0) f(1, 1, 1, 1, 1, 1)\bigr)_2$. Hãy chỉ ra rằng hai lệnh `MOR` sẽ chuyển đổi $f$ thành bảng chân trị của hàm Boole đơn điệu nhỏ nhất, $\hat{f}$, lớn hơn hoặc bằng $f$ tại mỗi điểm.

212. $[M32]$ Giả sử $a = (a_{63}\dots a_1 a_0)_2$ biểu diễn đa thức

$$a(x) = (a_{63}\dots a_1 a_0)_x = a_{63} x^{63} + \cdots + a_1 x + a_0.$$

Hãy thảo luận việc sử dụng `MXOR` để tính tích $c(x) = a(x)b(x)$, theo modulo $x^{64}$ và $\bmod 2$.

213. ► $[HM26]$ Cài đặt thủ tục CRC (183) trên `MMIX`.

214. ► $[HM28]$ (R. W. Gosper.) Tìm một đoạn tính toán `MMIX` ngắn, không rẽ nhánh, tính ma trận nghịch đảo của một ma trận $8 \times 8$ cho trước bất kỳ $X$ gồm các số $0$ và $1$, theo modulo $2$, nếu $\det X$ là số lẻ.

215. ► $[21]$ Cách nhanh chóng để `MMIX` kiểm tra xem một số 64-bit có phải là bội của $3$ hay không là gì?

216. ► $[M26]$ Cho các số nguyên $n$-bit $x_1, \dots, x_m \ge 0$, $n \ge \lambda m$, hãy tính trong $O(m)$ bước số nhỏ nhất $y > 0$ sao cho $y \notin \{a_1 x_1 + \cdots + a_m x_m \mid a_1, \dots, a_m \in \{0, 1\}\}$, nếu việc tính $\lambda x$ mất thời gian đơn vị.

217. $[40]$ Khám phá việc xử lý các xâu văn bản dài bằng cách đóng gói chúng theo kiểu "chuyển vị" ("transposed") hay "cắt lát" ("sliced"): Biểu diễn $64$ ký tự liên tiếp dưới dạng một dãy gồm tám octabyte $w_0\dots w_7$, trong đó $w_k$ chứa tất cả $64$ bit thứ $k$ của chúng.

218. ► $[M30]$ (Hans Petter Selasky, 2009.) Với $d \ge 3$ cố định, hãy thiết kế một thuật toán để tính $a \cdot x^y \bmod 2^d$, khi biết các số nguyên $a$, $x$, và $y$, trong đó $x$ là số lẻ, sử dụng $O(d)$ phép cộng và phép toán trên bit cùng với một phép nhân duy nhất với $y$.

> *Theo cách dùng phổ biến, thuật ngữ BDD hầu như luôn nói tới*
> *Biểu đồ Quyết định Nhị phân Có Thứ tự Rút gọn (ROBDD trong các tài liệu khoa học,*
> *được dùng khi các khía cạnh thứ tự và rút gọn cần được nhấn mạnh).*
> — WIKIPEDIA, *Bách khoa toàn thư mở* (7 tháng 7 năm 2007)
