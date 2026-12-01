<!-- [Vol. 4A | Book Page 1 | PDF Page 18] -->
<a id="page-1"></a>

# CHƯƠNG BẢY

# TÌM KIẾM TỔ HỢP

> *Anh sẽ phải tìm kiếm suốt cả ngày trước khi thấy chúng,*
> *& khi đã có được rồi, chúng chẳng đáng công tìm kiếm.*
> — BASSANIO, trong vở *Người lái buôn thành Venice* (Hồi I, Cảnh 1, Dòng 117)
>
> *Giữa những tác động và phản tác động của một đám đông nhân loại dày đặc đến thế,*
> *mọi tổ hợp sự kiện khả dĩ đều có thể được kỳ vọng sẽ diễn ra,*
> *và biết bao bài toán nhỏ sẽ xuất hiện, có thể đầy bất ngờ và kỳ quặc.*
> — SHERLOCK HOLMES, trong *Cuộc phiêu lưu của viên ngọc hồng lựu xanh* (1892)
>
> *Lĩnh vực thuật toán tổ hợp quá rộng lớn để có thể bao quát*
> *trong một bài báo đơn lẻ hay thậm chí trong một cuốn sách đơn lẻ.*
> — ROBERT E. TARJAN (1976)
>
> *Khi chen chúc giữa đủ mọi hạng người,*
> *tâm trí tôi đã khắc sâu ấn tượng rằng những người thành công*
> *là những người có năng khiếu bẩm sinh trong việc giải các câu đố.*
> *Cuộc đời đầy rẫy những câu đố, và chúng ta được kêu gọi*
> *phải giải quyết bất cứ câu đố nào mà số phận ném vào đường đi của mình.*
> — SAM LOYD, JR. (1927)

TỔ HỢP HỌC (combinatorics) là ngành nghiên cứu những cách thức mà các đối tượng rời rạc có thể được sắp xếp thành nhiều kiểu khuôn mẫu (patterns) khác nhau. Chẳng hạn, các đối tượng có thể là $2n$ con số $\{1, 1, 2, 2, \dots, n, n\}$, và chúng ta có thể muốn xếp chúng thành một hàng sao cho có đúng $k$ con số nằm giữa hai lần xuất hiện của mỗi chữ số $k$. Khi $n = 3$, về bản chất chỉ có duy nhất một cách để sắp xếp các "cặp Langford" như vậy, cụ thể là $231213$ (và ảnh đảo ngược trái-phải của nó); tương tự, cũng có một nghiệm duy nhất khi $n = 4$. Nhiều kiểu khuôn mẫu tổ hợp khác sẽ được thảo luận dưới đây.

Năm dạng câu hỏi cơ bản thường nảy sinh khi nghiên cứu các bài toán tổ hợp, trong đó một số câu hỏi khó hơn những câu hỏi khác.

- i) Sự tồn tại (Existence): Có bất kỳ cách sắp xếp $X$ nào tuân theo khuôn mẫu đã cho hay không?
- ii) Sự kiến tạo (Construction): Nếu có, liệu có thể tìm thấy một cách sắp xếp $X$ như vậy một cách nhanh chóng hay không?
- iii) Sự liệt kê đếm (Enumeration): Có bao nhiêu cách sắp xếp $X$ khác nhau tồn tại?
- iv) Sự sinh (Generation): Liệu tất cả các cách sắp xếp $X_1, X_2, \dots$ có thể được duyệt qua một cách có hệ thống hay không?
- v) Sự tối ưu hóa (Optimization): Những cách sắp xếp nào làm cực đại hóa hoặc cực tiểu hóa $f(X)$, với một hàm mục tiêu $f$ cho trước?

Mỗi câu hỏi trong số này hóa ra đều rất thú vị đối với các cặp Langford.

<!-- [Vol. 4A | Book Page 2 | PDF Page 19] -->
<a id="page-2"></a>

Ví dụ, hãy xét câu hỏi về sự tồn tại. Việc thử và sai nhanh chóng cho thấy rằng, khi $n = 5$, chúng ta không thể đặt $\{1, 1, 2, 2, \dots, 5, 5\}$ một cách hợp lệ vào mười vị trí. Hai chữ số $1$ phải cùng đi vào các ô đánh số chẵn, hoặc cùng đi vào các ô đánh số lẻ; tương tự, các chữ số $3$ và $5$ phải chọn giữa hai ô chẵn hoặc hai ô lẻ; nhưng các chữ số $2$ và $4$ lại sử dụng một ô mỗi loại. Do đó chúng ta không thể lấp đầy đúng năm ô cho mỗi tính chẵn lẻ. Lập luận này cũng chứng minh rằng bài toán không có nghiệm khi $n = 6$, hoặc tổng quát hơn là bất cứ khi nào số lượng các giá trị lẻ trong $\{1, 2, \dots, n\}$ là một số lẻ.

Nói cách khác, các cách ghép cặp Langford chỉ có thể tồn tại khi $n = 4m - 1$ hoặc $n = 4m$, với một số nguyên $m$ nào đó. Ngược lại, khi $n$ thực sự có dạng này, Roy O. Davies đã tìm ra một cách thanh lịch để kiến tạo một phép đặt phù hợp (xem bài tập 1).

Có bao nhiêu cách ghép cặp khác nhau về bản chất, ký hiệu là $L_n$, tồn tại? Rất nhiều, khi $n$ tăng lên:

$$\begin{aligned}
L_3 &= 1; & L_4 &= 1; \\
L_7 &= 26; & L_8 &= 150; \\
L_{11} &= 17{,}792; & L_{12} &= 108{,}144; \\
L_{15} &= 39{,}809{,}640; & L_{16} &= 326{,}721{,}800; \\
L_{19} &= 256{,}814{,}891{,}280; & L_{20} &= 2{,}636{,}337{,}861{,}200; \\
L_{23} &= 3{,}799{,}455{,}942{,}515{,}488; \quad & L_{24} &= 46{,}845{,}158{,}056{,}515{,}936.
\end{aligned} \tag{1}$$

[Các giá trị của $L_{23}$ và $L_{24}$ đã được xác định bởi M. Krajecki, C. Jaillet, và A. Bui vào năm 2004 và 2005; xem *Studia Informatica Universalis* **4** (2005), 151–190.] Một phép tính ước lượng sơ bộ gợi ý rằng $L_n$ có thể xấp xỉ cỡ $(4n/e^3)^{n+1/2}$ khi nó khác không (xem bài tập 5); và trên thực tế dự đoán này hóa ra về cơ bản là đúng trong tất cả các trường hợp đã biết. Nhưng không có công thức đơn giản nào là hiển nhiên cả.

Bài toán sắp xếp Langford là một trường hợp đặc biệt đơn giản của một lớp tổng quát các thách thức tổ hợp được gọi là *các bài toán phủ chính xác* (exact cover problems). Trong Mục 7.2.2.1 chúng ta sẽ nghiên cứu một thuật toán gọi là "liên kết nhảy múa" (dancing links), vốn là một cách thuận tiện để sinh tất cả các nghiệm cho những bài toán như vậy. Chẳng hạn, khi $n = 16$, phương pháp đó chỉ cần thực hiện khoảng $3200$ lần truy cập bộ nhớ cho mỗi cách sắp xếp cặp Langford mà nó tìm thấy. Do đó giá trị của $L_{16}$ có thể được tính trong một khoảng thời gian hợp lý bằng cách đơn giản là sinh tất cả các cách ghép cặp và đếm chúng.

Tuy nhiên, hãy lưu ý rằng $L_{24}$ là một con số *khổng lồ*—xấp xỉ $5 \times 10^{16}$, hay khoảng $1500$ MIP-năm. (Hãy nhớ lại rằng một "MIP-năm" là số lượng lệnh được thực thi mỗi năm bởi một cỗ máy thực hiện một triệu lệnh mỗi giây, cụ thể là $31{,}556{,}952{,}000{,}000$.) Vì vậy, rõ ràng là giá trị chính xác của $L_{24}$ đã được xác định bởi một kỹ thuật nào đó *không* liên quan đến việc sinh tất cả các cách sắp xếp. Thật vậy, có một cách nhanh hơn rất, rất nhiều để tính $L_n$, sử dụng đại số đa thức. Phương pháp giàu tính gợi mở được mô tả trong bài tập 6 cần $O(4^n n)$ phép toán, nghe có vẻ kém hiệu quả; nhưng nó đánh bại phương pháp sinh-và-đếm tới một hệ số khổng lồ cỡ $\Theta((n/e^3)^{n-1/2})$, và ngay cả khi $n = 16$ nó cũng chạy nhanh hơn khoảng $20$ lần. Mặt khác, giá trị chính xác của $L_{100}$ có lẽ sẽ không bao giờ được biết đến, ngay cả khi máy tính ngày càng trở nên nhanh hơn.

Chúng ta cũng có thể xét các cách ghép cặp Langford *tối ưu* theo nhiều nghĩa khác nhau. Chẳng hạn, có thể sắp xếp mười sáu cặp quả cân $\{1, 1, 2, 2, \dots, 16, 16\}$ thỏa mãn điều kiện của Langford và có thêm tính chất là "cân bằng

<!-- [Vol. 4A | Book Page 3 | PDF Page 20] -->
<a id="page-3"></a>

tốt" (well-balanced), theo nghĩa là chúng sẽ không làm nghiêng thanh đòn cân khi được đặt theo thứ tự thích hợp:

![Cách ghép cặp Langford cân bằng cho n=16](../../assets/vol4a/eq_07_0_02_langford_balance.png)

$$\tag{2}$$

Nói cách khác, $15.5 \cdot 16 + 14.5 \cdot 6 + \dots + 0.5 \cdot 8 = 0.5 \cdot 11 + \dots + 14.5 \cdot 4 + 15.5 \cdot 7$; và trong ví dụ cụ thể này chúng ta còn có một kiểu cân bằng khác nữa, $16 + 6 + \dots + 8 = 11 + 16 + \dots + 7$, do đó cũng có $16 \cdot 16 + 15 \cdot 6 + \dots + 1 \cdot 8 = 1 \cdot 11 + \dots + 15 \cdot 4 + 16 \cdot 7$.

Hơn nữa, cách sắp xếp trong (2) có *bề rộng cực tiểu* (minimum width) trong số tất cả các cách ghép cặp Langford bậc $16$: Các đường nối ở phía dưới sơ đồ cho thấy không có quá bảy cặp nào chưa hoàn chỉnh tại bất kỳ điểm nào, khi chúng ta đọc từ trái sang phải; và người ta có thể chứng minh rằng bề rộng bằng sáu là bất khả thi. (Xem bài tập 7.)

Những cách sắp xếp $a_1 a_2 \dots a_{32}$ nào của $\{1, 1, \dots, 16, 16\}$ là *kém cân bằng nhất*, theo nghĩa làm cực đại hóa $\sum_{k=1}^{32} k a_k$? Giá trị cực đại có thể đạt được hóa ra là $5268$. Một cách ghép cặp như vậy—có tất cả $12{,}016$ cách như thế—là

$$2 \; 3 \; 4 \; 2 \; 1 \; 3 \; 1 \; 4 \; 16 \; 13 \; 15 \; 5 \; 14 \; 7 \; 9 \; 6 \; 11 \; 5 \; 12 \; 10 \; 8 \; 7 \; 6 \; 13 \; 9 \; 16 \; 15 \; 14 \; 11 \; 8 \; 10 \; 12. \tag{3}$$

Một câu hỏi thú vị hơn là tìm các cách ghép cặp Langford nhỏ nhất và lớn nhất theo thứ tự từ điển (lexicographic order). Câu trả lời cho $n = 24$ là

$$\begin{aligned}
\{&\mathtt{abacbdecfgdoersfpgqtuwxvjklonhmirpsjqkhltiunmwvx},\\
&\mathtt{xvwsquntkigrdapaodgiknqsvxwutmrpohljcfbecbhmfejl}\}
\end{aligned} \tag{4}$$

nếu chúng ta dùng các chữ cái $\mathtt{a}, \mathtt{b}, \dots, \mathtt{w}, \mathtt{x}$ thay cho các con số $1, 2, \dots, 23, 24$.

Chúng ta sẽ thảo luận nhiều kỹ thuật tối ưu hóa tổ hợp trong các mục sau của chương này. Mục tiêu của chúng ta, tất nhiên, sẽ là giải quyết những bài toán như vậy mà không cần phải kiểm tra quá một phần nhỏ xíu của không gian tất cả các cách sắp xếp khả dĩ.

**Hình vuông Latin trực giao.** Hãy cùng nhìn lại một chút về những ngày đầu của tổ hợp học. Một ấn bản di cảo của cuốn *Recreations mathematiques et physiques* (Paris: 1725) của Jacques Ozanam có đưa vào một câu đố vui ở tập 4, trang 434: "Hãy lấy tất cả các quân Át (A), Già (K), Đầm (Q), và Bồi (J) từ một bộ bài tây thông thường và xếp chúng thành một hình vuông sao cho mỗi hàng và mỗi cột đều chứa đủ cả bốn giá trị và cả bốn chất." Bạn có làm được không? Lời giải của Ozanam, được minh họa trong Hình 1 ở trang sau, thậm chí còn làm được nhiều hơn thế: Nó phô diễn đầy đủ các giá trị và các chất trên cả hai đường chéo chính. (Xin đừng lật trang cho đến khi bạn đã thử sức với bài toán này.)

Đến năm 1779, một câu đố tương tự đã lan truyền khắp St. Petersburg, và nó thu hút sự chú ý của nhà toán học vĩ đại Leonhard Euler. "Ba mươi sáu sĩ quan thuộc sáu cấp bậc khác nhau, được lấy từ sáu trung đoàn khác nhau, muốn diễu hành trong một đội hình $6 \times 6$ sao cho mỗi hàng và mỗi cột sẽ chứa một sĩ quan của mỗi cấp bậc và một sĩ quan của mỗi trung đoàn. Họ có thể làm điều đó bằng cách nào?" Không một ai có thể

<!-- [Vol. 4A | Book Page 4 | PDF Page 21] -->
<a id="page-4"></a>

![Hình 1. Sự hỗn loạn trong các quân bài hoàng gia: Không có sự trùng lặp nào trên bất kỳ đường bốn quân nào.](../../assets/vol4a/fig_07_01_court_cards.png)

**Hình 1.** Sự hỗn loạn trong các quân bài hoàng gia: Không có sự trùng lặp nào trên bất kỳ đường bốn quân nào. (Cấu hình này là một trong nhiều cách để giải một bài toán phổ biến ở thế kỷ mười tám.)

tìm ra một thứ tự diễu hành thỏa đáng. Vì vậy Euler quyết định giải quyết câu đố này—mặc dù ông đã gần như mù hoàn toàn vào năm 1771 và phải đọc chính tả toàn bộ công trình của mình cho các trợ lý chép lại. Ông đã viết một bài báo lớn về chủ đề này [cuối cùng được xuất bản trong *Verhandelingen uitgegeven door het Zeeuwsch Genootschap der Wetenschappen te Vlissingen* **9** (1782), 85–239], trong đó ông đã kiến tạo các cách sắp xếp phù hợp cho bài toán tương tự với $n$ cấp bậc và $n$ trung đoàn khi $n = 1, 3, 4, 5, 7, 8, 9, 11, 12, 13, 15, 16, \dots$; chỉ có các trường hợp với $n \bmod 4 = 2$ là vượt khỏi tầm tay của ông.

Hiển nhiên là không có nghiệm khi $n = 2$. Nhưng Euler đã bó tay khi $n = 6$, sau khi đã kiểm tra một "số lượng rất đáng kể" các cách sắp xếp hình vuông không thành công. Ông chỉ ra rằng bất kỳ nghiệm thực sự nào cũng sẽ dẫn đến nhiều nghiệm khác trông có vẻ khác biệt, và ông không thể tin rằng tất cả các nghiệm như vậy đều đã lọt khỏi sự chú ý của mình. Do đó ông nói, "Tôi không ngần ngại kết luận rằng người ta không thể tạo ra một hình vuông hoàn chỉnh gồm 36 ô, và rằng cùng sự bất khả thi đó mở rộng cho các trường hợp $n = 10$, $n = 14 \dots$ nói chung là cho tất cả các số chẵn lẻ (oddly even numbers)."

Euler đặt tên cho 36 sĩ quan là $a\alpha$, $a\beta$, $a\gamma$, $a\delta$, $a\epsilon$, $a\zeta$, $b\alpha$, $b\beta$, $b\gamma$, $b\delta$, $b\epsilon$, $b\zeta$, $c\alpha$, $c\beta$, $c\gamma$, $c\delta$, $c\epsilon$, $c\zeta$, $d\alpha$, $d\beta$, $d\gamma$, $d\delta$, $d\epsilon$, $d\zeta$, $e\alpha$, $e\beta$, $e\gamma$, $e\delta$, $e\epsilon$, $e\zeta$, $f\alpha$, $f\beta$, $f\gamma$, $f\delta$, $f\epsilon$, $f\zeta$, dựa trên trung đoàn và cấp bậc của họ. Ông nhận thấy rằng bất kỳ nghiệm nào cũng sẽ tương đương với việc có hai hình vuông *riêng biệt*, một cho các chữ cái Latin và một cho các chữ cái Hy Lạp. Mỗi hình vuông đó được cho là phải có các phần tử phân biệt trong các hàng và các cột; vì vậy ông bắt đầu bằng việc nghiên cứu các cấu hình khả dĩ cho $\{a, b, c, d, e, f\}$, thứ mà ông gọi là *các hình vuông Latin* (Latin squares). Một hình vuông Latin chỉ có thể được ghép cặp với một hình vuông Hy Lạp để tạo thành một "hình vuông Hy Lạp-Latin" (Græco-Latin square) nếu hai hình vuông đó *trực giao* (orthogonal) với nhau, nghĩa là không có cặp chữ cái $(\text{Latin}, \text{Hy Lạp})$ nào có thể được tìm thấy cùng nhau tại nhiều hơn một vị trí khi chồng hai hình vuông lên nhau. Chẳng hạn, nếu ta đặt $a = \mathtt{A}$, $b = \mathtt{K}$, $c = \mathtt{Q}$, $d = \mathtt{J}$, $\alpha = \clubsuit$, $\beta = \spadesuit$, $\gamma = \diamondsuit$, và $\delta = \heartsuit$, thì Hình 1 tương đương

<!-- [Vol. 4A | Book Page 5 | PDF Page 22] -->
<a id="page-5"></a>

với các hình vuông Latin, Hy Lạp, và Hy Lạp-Latin sau:

$$\begin{pmatrix}
d & a & b & c \\
c & b & a & d \\
a & d & c & b \\
b & c & d & a
\end{pmatrix}, \quad
\begin{pmatrix}
\gamma & \delta & \beta & \alpha \\
\beta & \alpha & \gamma & \delta \\
\alpha & \beta & \delta & \gamma \\
\delta & \gamma & \alpha & \beta
\end{pmatrix}, \quad \text{và} \quad
\begin{pmatrix}
d\gamma & a\delta & b\beta & c\alpha \\
c\beta & b\alpha & a\gamma & d\delta \\
a\alpha & d\beta & c\delta & b\gamma \\
b\delta & c\gamma & d\alpha & a\beta
\end{pmatrix}. \tag{5}$$

Tất nhiên chúng ta có thể sử dụng *bất kỳ* $n$ ký hiệu phân biệt nào trong một hình vuông Latin $n \times n$; tất cả những gì quan trọng là không có ký hiệu nào xuất hiện hai lần trong bất kỳ hàng nào hoặc hai lần trong bất kỳ cột nào. Vì vậy chúng ta cũng có thể sử dụng các giá trị số $\{0, 1, \dots, n - 1\}$ cho các phần tử. Hơn nữa chúng ta sẽ chỉ gọi đơn giản là "các hình vuông latin" (với chữ "l" viết thường trong nguyên bản tiếng Anh), thay vì phân loại một hình vuông là Latin hay Hy Lạp, bởi vì tính trực giao là một quan hệ đối xứng.

Khẳng định của Euler rằng hai hình vuông latin $6 \times 6$ không thể trực giao đã được kiểm chứng bởi Thomas Clausen, người đã quy bài toán về việc kiểm tra 17 trường hợp khác nhau về cơ bản, theo một bức thư từ H. C. Schumacher gửi cho C. F. Gauss đề ngày 10 tháng 8 năm 1842. Nhưng Clausen đã không công bố phân tích của mình. Phép chứng minh đầu tiên xuất hiện trên ấn phẩm in là của G. Tarry [*Comptes rendus, Association française pour l'avancement des sciences* **29**, phần 2 (1901), 170–203], người đã khám phá theo cách riêng của mình rằng các hình vuông latin $6 \times 6$ có thể được phân loại thành 17 họ khác nhau. (Trong Mục 7.2.3 chúng ta sẽ nghiên cứu cách phân rã một bài toán thành các lớp sắp xếp không tương đương về mặt tổ hợp.)

Giả thuyết của Euler về các trường hợp còn lại $n = 10$, $n = 14$, $\dots$ đã được "chứng minh" ba lần, bởi J. Petersen [*Annuaire des mathématiciens* (Paris: 1902), 413–427], bởi P. Wernicke [*Jahresbericht der Deutschen Math.-Vereinigung* **19** (1910), 264–267], và bởi H. F. MacNeish [*Annals of Math.* (2) **23** (1922), 221–227]. Tuy nhiên, những sai sót trong cả ba lập luận đều đã bị phát hiện; và câu hỏi vẫn chưa được giải quyết khi máy tính ra đời nhiều năm sau đó. Do đó, một trong những bài toán tổ hợp đầu tiên được giải quyết bằng máy tính chính là bí ẩn về các hình vuông Hy Lạp-Latin $10 \times 10$: Chúng có tồn tại hay không?

Vào năm 1957, L. J. Paige và C. B. Tompkins đã lập trình cho máy tính SWAC để tìm kiếm một phản ví dụ cho dự đoán của Euler. Họ đã chọn một hình vuông latin $10 \times 10$ cụ thể "gần như ngẫu nhiên", và chương trình của họ cố gắng tìm một hình vuông khác trực giao với nó. Nhưng kết quả thật đáng nản lòng, và họ quyết định tắt máy sau năm giờ đồng hồ. Khi đó chương trình đã sinh đủ dữ liệu để họ dự đoán rằng sẽ cần ít nhất $4.8 \times 10^{11}$ giờ máy tính để hoàn thành lần chạy này!

Ngay sau đó, ba nhà toán học đã tạo ra một bước đột phá đưa các hình vuông latin lên trang nhất của các tờ báo lớn trên thế giới: R. C. Bose, S. S. Shrikhande, và E. T. Parker đã tìm ra một chuỗi các phép kiến tạo đáng kinh ngạc mang lại các hình vuông $n \times n$ trực giao cho mọi $n > 6$ [*Proc. Nat. Acad. Sci.* **45** (1959), 734–737, 859–862; *Canadian J. Math.* **12** (1960), 189–203]. Như vậy, sau khi chống trả mọi cuộc tấn công suốt 180 năm, giả thuyết của Euler hóa ra lại sai gần như hoàn toàn.

Khám phá của họ được thực hiện mà không có sự trợ giúp của máy tính. Nhưng Parker làm việc cho UNIVAC, và ông sớm đưa các kỹ năng lập trình vào cuộc bằng cách giải quyết bài toán của Paige và Tompkins trong chưa đầy một giờ đồng hồ, trên máy tính quân sự UNIVAC 1206. [Xem *Proc. Symp. Applied Math.* **10** (1960), 71–83; **15** (1963), 73–81.]

<!-- [Vol. 4A | Book Page 6 | PDF Page 23] -->
<a id="page-6"></a>

Hãy cùng xem xét kỹ hơn những gì các lập trình viên trước đó đã làm, và cách Parker đã vượt qua phương pháp tiếp cận của họ một cách ngoạn mục như thế nào. Paige và Tompkins bắt đầu với hình vuông $10 \times 10$ $L$ sau đây cùng (các) bạn ghép trực giao (orthogonal mate) chưa biết $M$ của nó:

$$L = \begin{pmatrix}
0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\
1 & 8 & 3 & 2 & 5 & 4 & 7 & 6 & 9 & 0 \\
2 & 9 & 5 & 6 & 3 & 0 & 8 & 4 & 7 & 1 \\
3 & 7 & 0 & 9 & 8 & 6 & 1 & 5 & 2 & 4 \\
4 & 6 & 7 & 5 & 2 & 9 & 0 & 8 & 1 & 3 \\
5 & 0 & 9 & 4 & 7 & 8 & 3 & 1 & 6 & 2 \\
6 & 5 & 4 & 7 & 1 & 3 & 2 & 9 & 0 & 8 \\
7 & 4 & 1 & 8 & 0 & 2 & 9 & 3 & 5 & 6 \\
8 & 3 & 6 & 0 & 9 & 1 & 5 & 2 & 4 & 7 \\
9 & 2 & 8 & 1 & 6 & 7 & 4 & 0 & 3 & 5
\end{pmatrix} \quad \text{và} \quad M = \begin{pmatrix}
0 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
1 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
2 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
3 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
4 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
5 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
6 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
7 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
8 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup \\
9 & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup & \sqcup
\end{pmatrix}. \tag{6}$$

Chúng ta có thể giả sử không mất tính tổng quát rằng các hàng của $M$ bắt đầu bằng $0, 1, \dots, 9$, như đã hiển thị. Bài toán đặt ra là điền vào 90 ô trống còn lại, và chương trình SWAC ban đầu đã tiến hành từ trên xuống dưới, từ trái sang phải. Ô trống $\sqcup$ trên cùng bên trái không thể điền số $0$, vì số $0$ đã xuất hiện ở hàng trên cùng của $M$. Và nó cũng không thể là $1$, bởi vì cặp $(1, 1)$ đã xuất hiện ở bên trái của hàng kế tiếp trong $(L, M)$. Tuy nhiên, chúng ta có thể tạm thời điền số $2$. Chữ số $1$ có thể được đặt tiếp theo; và chẳng mấy chốc chúng ta tìm thấy hàng trên cùng nhỏ nhất theo thứ tự từ điển có thể dùng được cho $M$, cụ thể là $0214365897$. Tương tự, các hàng nhỏ nhất khớp được vào bên dưới $0214365897$ là $1023456789$ và $2108537946$; và hàng hợp lệ nhỏ nhất bên dưới chúng là $3540619278$. Bây giờ, thật không may, mọi chuyện trở nên khó khăn hơn: Không có cách nào để hoàn thành thêm một hàng nữa mà không dẫn đến xung đột với một lựa chọn trước đó. Vì vậy chúng ta đổi $3540619278$ thành $3540629178$ (nhưng cách đó cũng không hoạt động), rồi thành $3540698172$, và cứ thế qua vài bước nữa, cho đến khi cuối cùng $3546109278$ có thể được nối tiếp bởi $4397028651$ trước khi chúng ta lại bị mắc kẹt.

Trong Mục 7.2.3, chúng ta sẽ nghiên cứu các cách ước lượng hành vi của những phép tìm kiếm như vậy, mà không cần thực sự thực hiện chúng. Trong trường hợp này, các ước lượng đó cho chúng ta biết rằng phương pháp Paige–Tompkins về bản chất duyệt qua một cây tìm kiếm ngầm định chứa khoảng $2.5 \times 10^{18}$ nút. Hầu hết các nút đó chỉ thuộc về một vài mức của cây; hơn một nửa trong số chúng xử lý các lựa chọn ở nửa bên phải của hàng thứ sáu của $M$, sau khi khoảng 50 trong số 90 ô trống đã được tạm thời điền vào. Một nút điển hình của cây tìm kiếm có lẽ đòi hỏi khoảng $75$ mem (lần truy cập bộ nhớ) để xử lý nhằm kiểm tra tính hợp lệ. Do đó tổng thời gian chạy trên một máy tính hiện đại sẽ xấp xỉ thời gian cần thiết để thực hiện $2 \times 10^{20}$ mem.

Mặt khác, Parker đã quay trở lại với phương pháp mà Euler ban đầu đã sử dụng để tìm kiếm các bạn ghép trực giao vào năm 1779. Đầu tiên ông tìm tất cả cái gọi là *các đường cắt ngang* (transversals) của $L$, tức là tất cả các cách chọn một số phần tử của nó sao cho có đúng một phần tử trong mỗi hàng, một phần tử trong mỗi cột, và một phần tử cho mỗi giá trị. Ví dụ, một đường cắt ngang là $0859734216$, theo ký hiệu của Euler, nghĩa là chúng ta chọn số $0$ ở cột $0$, số $8$ ở cột $1$, $\dots$, số $6$ ở cột $9$. Mỗi đường cắt ngang bao gồm số $k$ ở cột ngoài cùng bên trái của $L$ biểu diễn một cách hợp lệ để đặt mười chữ số $k$ vào hình vuông $M$. Công việc tìm các đường cắt ngang, trên thực tế, khá dễ dàng, và ma trận $L$ đã cho hóa ra có đúng $808$ đường cắt ngang như vậy; có lần lượt $(79, 96, 76, 87, 70, 84, 83, 75, 95, 63)$ đường cắt ngang cho $k = (0, 1, \dots, 9)$.

<!-- [Vol. 4A | Book Page 7 | PDF Page 24] -->
<a id="page-7"></a>

Một khi các đường cắt ngang đã được biết, chúng ta chỉ còn lại một bài toán phủ chính xác gồm 10 bước, đơn giản hơn rất nhiều so với bài toán 90 bước ban đầu trong (6). Tất cả những gì chúng ta cần làm là phủ hình vuông bằng mười đường cắt ngang không giao nhau—bởi vì mỗi tập hợp gồm mười đường như vậy tương đương với một hình vuông latin $M$ trực giao với $L$.

Hình vuông cụ thể $L$ trong (6), trên thực tế, có duy nhất một bạn ghép trực giao:

$$\begin{pmatrix}
0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\
1 & 8 & 3 & 2 & 5 & 4 & 7 & 6 & 9 & 0 \\
2 & 9 & 5 & 6 & 3 & 0 & 8 & 4 & 7 & 1 \\
3 & 7 & 0 & 9 & 8 & 6 & 1 & 5 & 2 & 4 \\
4 & 6 & 7 & 5 & 2 & 9 & 0 & 8 & 1 & 3 \\
5 & 0 & 9 & 4 & 7 & 8 & 3 & 1 & 6 & 2 \\
6 & 5 & 4 & 7 & 1 & 3 & 2 & 9 & 0 & 8 \\
7 & 4 & 1 & 8 & 0 & 2 & 9 & 3 & 5 & 6 \\
8 & 3 & 6 & 0 & 9 & 1 & 5 & 2 & 4 & 7 \\
9 & 2 & 8 & 1 & 6 & 7 & 4 & 0 & 3 & 5
\end{pmatrix} \;\perp\; \begin{pmatrix}
0 & 2 & 8 & 5 & 9 & 4 & 7 & 3 & 6 & 1 \\
1 & 7 & 4 & 9 & 3 & 6 & 5 & 0 & 2 & 8 \\
2 & 5 & 6 & 4 & 8 & 7 & 0 & 1 & 9 & 3 \\
3 & 6 & 9 & 0 & 4 & 5 & 8 & 2 & 1 & 7 \\
4 & 8 & 1 & 7 & 5 & 3 & 6 & 9 & 0 & 2 \\
5 & 1 & 7 & 8 & 0 & 2 & 9 & 4 & 3 & 6 \\
6 & 9 & 0 & 2 & 7 & 1 & 3 & 8 & 4 & 5 \\
7 & 3 & 5 & 1 & 2 & 0 & 4 & 6 & 8 & 9 \\
8 & 0 & 2 & 3 & 6 & 9 & 1 & 7 & 5 & 4 \\
9 & 4 & 3 & 6 & 1 & 8 & 2 & 5 & 7 & 0
\end{pmatrix}. \tag{7}$$

Thuật toán liên kết nhảy múa (dancing links) tìm ra nó, và chứng minh tính duy nhất của nó, chỉ sau khi thực hiện khoảng $1.7 \times 10^8$ mem tính toán, khi đã cho trước $808$ đường cắt ngang. Hơn nữa, chi phí của pha tìm đường cắt ngang, khoảng $5$ triệu mem, là không đáng kể khi so sánh. Như vậy thời gian chạy ban đầu là $2 \times 10^{20}$ mem—vốn từng được coi là cái giá tất yếu phải trả để giải một bài toán có tới $10^{90}$ cách điền vào chỗ trống—đã được giảm thêm một hệ số hơn $10^{12}$ lần(!).

Chúng ta sẽ thấy ở phần sau rằng những tiến bộ cũng đã được thực hiện trong các phương pháp giải các bài toán 90 mức như (6). Thật vậy, (6) hóa ra có thể được biểu diễn trực tiếp dưới dạng một bài toán phủ chính xác (xem bài tập 17), mà thủ tục liên kết nhảy múa của Mục 7.2.2.1 giải được chỉ sau khi tiêu tốn $1.3 \times 10^{11}$ mem. Dù vậy, cách tiếp cận Euler–Parker vẫn tốt hơn khoảng một nghìn lần so với cách tiếp cận Paige–Tompkins. Bằng cách "phân tích nhân tử" (factoring) bài toán thành hai pha riêng biệt, một pha tìm đường cắt ngang và một pha tổ hợp các đường cắt ngang, Euler và Parker về bản chất đã giảm chi phí tính toán từ một tích, $T_1 T_2$, xuống thành một tổng, $T_1 + T_2$.

Bài học rút ra từ câu chuyện này rất rõ ràng: Các bài toán tổ hợp có thể đặt chúng ta trước một vũ trụ khổng lồ các khả năng, nhưng chúng ta không nên bỏ cuộc quá dễ dàng. Chỉ một ý tưởng tốt thôi cũng có thể làm giảm khối lượng tính toán đi nhiều bậc độ lớn.

**Câu đố so với thế giới thực.** Nhiều bài toán tổ hợp mà chúng ta sẽ nghiên cứu trong chương này, giống như bài toán các cặp số của Langford hay bài toán mười sáu quân bài hình (honor cards) của Ozanam, bắt nguồn từ những câu đố vui hay những "trò vắt óc" (brain twisters). Một số độc giả có thể cảm thấy không hài lòng trước sự nhấn mạnh vào các chủ đề giải trí này, thứ mà họ coi là sự lãng phí thời gian phù phiếm. Chẳng phải máy tính thực sự nên làm những công việc hữu ích hay sao? Và chẳng phải sách giáo khoa về máy tính trước hết nên quan tâm đến những ứng dụng có ý nghĩa cho ngành công nghiệp và/hoặc sự tiến bộ của thế giới hay sao?

Vâng, tác giả của cuốn sách giáo khoa mà bạn đang đọc hoàn toàn không có chút phản đối nào đối với công việc hữu ích và sự tiến bộ của nhân loại. Nhưng ông tin tưởng mạnh mẽ rằng một cuốn sách như thế này nên nhấn mạnh vào *các phương pháp* giải quyết vấn đề, cùng với các ý tưởng và *mô hình* toán học giúp giải quyết nhiều bài toán khác nhau, hơn là tập trung vào những lý do tại sao các phương pháp và mô hình đó lại có thể hữu ích. Chúng ta sẽ học nhiều cách đẹp đẽ và mạnh mẽ để tấn công các bài toán tổ hợp, và sự thanh lịch

<!-- [Vol. 4A | Book Page 8 | PDF Page 25] -->
<a id="page-8"></a>

của những phương pháp đó sẽ là động lực chính để chúng ta nghiên cứu chúng. Các thách thức tổ hợp nảy sinh ở khắp mọi nơi, và những cách mới để áp dụng các kỹ thuật thảo luận trong chương này xuất hiện mỗi ngày. Vì vậy, chúng ta đừng tự giới hạn tầm nhìn của mình bằng cách cố gắng liệt kê trước xem những ý tưởng đó có ích vào việc gì.

Chẳng hạn, hóa ra các hình vuông latin trực giao lại vô cùng hữu ích, đặc biệt là trong việc thiết kế thí nghiệm (design of experiments). Ngay từ năm 1788, François Cretté de Palluel đã sử dụng một hình vuông latin $4 \times 4$ để nghiên cứu điều gì xảy ra khi mười sáu con cừu—mỗi giống bốn con từ bốn giống khác nhau—được cho ăn bốn chế độ ăn khác nhau và được thu hoạch vào bốn thời điểm khác nhau. [*Mémoires d'Agriculture* (Paris: Société Royale d'Agriculture, trimestre d'été, 1788), 17–23.] Hình vuông latin cho phép ông làm điều này với 16 con cừu thay vì 64 con; với một hình vuông Hy Lạp-Latin ông còn có thể làm biến thiên thêm một tham số nữa bằng cách thử, chẳng hạn, bốn lượng thức ăn khác nhau hoặc bốn mô hình chăn thả khác nhau.

Nhưng nếu chúng ta tập trung cuộc thảo luận của mình vào cách tiếp cận của ông đối với nghề chăn nuôi, chúng ta rất có thể đã bị sa lầy vào những chi tiết về nhân giống, về củ quả so với ngũ cốc và chi phí trồng trọt chúng, v.v. Những độc giả không phải là nông dân do đó có thể đã quyết định bỏ qua toàn bộ chủ đề này, mặc dù các thiết kế hình vuông latin áp dụng được cho một phạm vi nghiên cứu rộng lớn. (Hãy nghĩ về việc thử nghiệm năm loại thuốc viên, trên các bệnh nhân ở năm giai đoạn của một căn bệnh nào đó, năm nhóm tuổi, và năm nhóm cân nặng.) Hơn nữa, việc quá tập trung vào thiết kế thí nghiệm có thể khiến độc giả bỏ lỡ sự thật rằng các hình vuông latin còn có những ứng dụng quan trọng trong hình học rời rạc và mã sửa sai (xem các bài tập 18–24).

Ngay cả chủ đề ghép cặp Langford, thứ thoạt nhìn có vẻ thuần túy là để giải trí, hóa ra cũng có tầm quan trọng thực tiễn. T. Skolem đã sử dụng các dãy Langford để kiến tạo các hệ bộ ba Steiner (Steiner triple systems), thứ mà chúng ta đã áp dụng cho các truy vấn cơ sở dữ liệu trong Mục 6.5 [xem *Math. Scandinavica* **6** (1958), 273–280]; và vào những năm 1960, E. J. Groth của Tập đoàn Motorola đã áp dụng các cặp Langford vào việc thiết kế các mạch nhân. Hơn nữa, các thuật toán tìm kiếm hiệu quả các cặp Langford và các đường cắt ngang của hình vuông latin, chẳng hạn như phương pháp liên kết nhảy múa, còn áp dụng được cho các bài toán phủ chính xác nói chung; và bài toán phủ chính xác có sự liên quan to lớn đến các bài toán thiết yếu như việc phân bổ công bằng các khu vực bỏ phiếu vào các đơn vị bầu cử, v.v.

Các ứng dụng không phải là điều quan trọng nhất, và các câu đố cũng vậy. Mục tiêu hàng đầu của chúng ta đúng hơn là đưa các khái niệm cơ bản vào trong não bộ của mình, giống như các khái niệm về hình vuông latin và phủ chính xác. Những khái niệm như vậy cung cấp cho chúng ta các viên gạch nền tảng, vốn từ vựng, và những thấu hiểu sâu sắc mà các bài toán của *ngày mai* sẽ cần đến.

Dù vậy, thật ngốc nghếch nếu thảo luận về việc giải quyết vấn đề mà lại không thực sự giải bất kỳ bài toán nào. Chúng ta cần những bài toán hay để kích thích dòng chảy sáng tạo của mình, để thắp sáng các tế bào chất xám theo một cách ít nhiều có tổ chức, và để làm cho các khái niệm cơ bản trở nên quen thuộc. Những câu đố hóc búa thường lý tưởng cho mục đích này, bởi vì chúng có thể được trình bày chỉ trong vài từ, không đòi hỏi kiến thức nền tảng phức tạp nào.

Václav Havel từng nhận xét rằng sự phức tạp của cuộc sống là mênh mông: "Có quá nhiều điều để biết ... Chúng ta phải từ bỏ niềm tin kiêu ngạo rằng thế giới chỉ đơn thuần là một câu đố cần được giải, một cỗ máy với bản hướng dẫn sử dụng đang chờ được khám phá, một khối thông tin để nạp vào máy tính." Ông kêu gọi

<!-- [Vol. 4A | Book Page 9 | PDF Page 26] -->
<a id="page-9"></a>

một ý thức cao hơn về công lý và trách nhiệm; về khiếu thẩm mỹ, lòng dũng cảm, và lòng trắc ẩn. Những lời của ông chứa đựng sự thông tuệ sâu sắc. Thế nhưng ơn trời là chúng ta cũng có những câu đố *có thể* giải được! Các câu đố xứng đáng được tính vào hàng những niềm vui lớn của cuộc sống, để được thưởng thức một cách điều độ giống như mọi món quà thú vị khác.

Tất nhiên, Langford và Ozanam hướng các câu đố của họ tới con người, chứ không phải tới máy tính. Chẳng phải chúng ta đang đi chệch trọng tâm nếu chỉ đơn thuần đẩy những câu hỏi như vậy sang cho máy móc, để giải bằng vét cạn (brute force) thay vì bằng tư duy lý tính hay sao? George Brewster, khi viết thư cho Martin Gardner vào năm 1963, đã bày tỏ một quan điểm được nhiều người đồng tình như sau: "Việc nạp một câu đố giải trí vào máy tính chẳng khác nào hành động chỉ cao hơn việc đánh thuốc nổ một dòng suối câu cá hồi đúng một bậc. Đó là sự đầu hàng trước thú giải trí ăn liền."

Đúng vậy, nhưng quan điểm đó đã bỏ lỡ một điểm quan trọng khác: Những câu đố đơn giản thường có những sự tổng quát hóa vượt quá khả năng của con người và khơi dậy trí tò mò của chúng ta. Việc nghiên cứu những sự tổng quát hóa đó thường gợi mở những phương pháp giàu tính giáo dục áp dụng được cho vô số bài toán khác và mang lại những hệ quả đáng ngạc nhiên. Thật vậy, nhiều kỹ thuật then chốt mà chúng ta sẽ nghiên cứu đã ra đời khi người ta cố gắng giải các câu đố khác nhau. Trong khi viết chương này, tác giả không thể không thích thú trước thực tế rằng các câu đố giờ đây còn vui hơn bao giờ hết, khi máy tính ngày càng nhanh hơn, bởi vì chúng ta ngày càng có thêm nhiều thuốc nổ mạnh hơn để đùa nghịch. [Những bình luận sâu hơn xuất hiện trong bài tiểu luận của tác giả, "Can toy problems be useful?" (Các bài toán đồ chơi có thể hữu ích không?), được viết lần đầu vào năm 1976; xem *Selected Papers on Computer Science* (1996), 169–183.]

Các câu đố quả thực có một mối nguy là chúng có thể *quá* thanh lịch. Những câu đố hay có xu hướng sạch sẽ về mặt toán học và có cấu trúc tốt, nhưng chúng ta cũng cần học cách đối phó một cách có hệ thống với những thứ lộn xộn, hỗn độn, tự nhiên đang bao quanh chúng ta hàng ngày. Thật vậy, một số kỹ thuật tính toán trở nên quan trọng chủ yếu bởi vì chúng cung cấp những cách thức mạnh mẽ để đương đầu với những sự phức tạp như thế. Đó là lý do tại sao, chẳng hạn, các quy tắc bí hiểm của việc xếp thứ tự bảng chữ cái cho thẻ thư viện đã được trình bày ở đầu Chương 5, và một hệ thống thang máy thực tế đã được thảo luận chi tiết để minh họa các kỹ thuật mô phỏng trong Mục 2.2.5.

Một bộ sưu tập các chương trình và dữ liệu có tên là Stanford GraphBase (SGB) đã được chuẩn bị để các thử nghiệm với thuật toán tổ hợp có thể dễ dàng được thực hiện trên nhiều ví dụ thế giới thực đa dạng. Chẳng hạn, SGB bao gồm dữ liệu về các đường cao tốc của Hoa Kỳ, và một mô hình đầu vào-đầu ra của nền kinh tế Hoa Kỳ; nó ghi lại danh sách các nhân vật trong sử thi *Iliad* của Homer, tiểu thuyết *Anna Karenina* của Tolstoy, và một số tiểu thuyết khác; nó gói gọn cấu trúc của cuốn từ điển *Thesaurus* năm 1879 của Roget; nó lưu giữ hàng trăm tỷ số bóng bầu dục đại học; nó chỉ định các điểm ảnh độ xám của bức *Gioconda* (Mona Lisa) của Leonardo da Vinci. Và có lẽ quan trọng nhất, SGB chứa một bộ sưu tập các từ năm chữ cái, thứ mà chúng ta sẽ thảo luận ngay sau đây.

**Các từ năm chữ cái trong tiếng Anh.** Nhiều ví dụ trong chương này sẽ dựa trên danh sách các từ năm chữ cái sau đây:

$$\mathtt{aargh},\; \mathtt{abaca},\; \mathtt{abaci},\; \mathtt{aback},\; \mathtt{abaft},\; \mathtt{abase},\; \mathtt{abash},\; \dots,\; \mathtt{zooms},\; \mathtt{zowie}. \tag{8}$$

(Có tất cả 5757 từ—quá nhiều để hiển thị ở đây; nhưng những từ còn khuyết có thể dễ dàng hình dung được.) Đây là một danh sách cá nhân, được tác giả thu thập trong khoảng thời gian từ năm 1972 đến năm 1992, bắt đầu khi ông nhận ra rằng những từ như vậy sẽ tạo nên dữ liệu **lý tưởng** (`ideal`) để kiểm thử nhiều loại thuật toán tổ hợp.

<!-- [Vol. 4A | Book Page 10 | PDF Page 27] -->
<a id="page-10"></a>

Danh sách này đã được chủ ý giới hạn ở những từ **thực sự** (`truly`) là một phần của ngôn ngữ tiếng Anh, theo nghĩa là tác giả đã bắt gặp chúng trong cách sử dụng thực tế. Các từ điển không rút gọn chứa hàng ngàn mục từ mang tính chuyên biệt hoặc cổ hiếm hơn nhiều, như $\mathtt{aalii}$, $\mathtt{abamp}$, $\dots$, $\mathtt{zymin}$, và $\mathtt{zyxst}$; những từ như thế chủ yếu chỉ hữu ích cho những người chơi Scrabble$^{\circledR}$. Nhưng những từ xa lạ có xu hướng **làm hỏng** (`spoil`) niềm vui của bất kỳ ai không biết chúng. Do đó, trong suốt hai mươi năm, tác giả đã ghi chép lại một cách có hệ thống tất cả **các từ** (`words`) có vẻ **phù hợp** (`right`) cho **các mục tiêu** (`goals`) trình bày của bộ sách *The Art of Computer Programming*.

Cuối cùng, cần phải đóng băng bộ sưu tập này, nhằm có một **điểm** (`point`) **cố định** (`fixed`) cho các thử nghiệm có thể tái lập. Ngôn ngữ tiếng Anh sẽ luôn tiến hóa, nhưng 5757 từ SGB do đó sẽ luôn giữ nguyên như vậy—mặc dù đôi lúc tác giả đã bị cám dỗ muốn thêm vào một vài từ mà ông chưa biết vào năm 1992, chẳng hạn như $\mathtt{chads}$, $\mathtt{stent}$, $\mathtt{blogs}$, $\mathtt{ditzy}$, $\mathtt{phish}$, $\mathtt{bling}$, và có thể cả $\mathtt{tetch}$. Không; $\mathtt{noway}$ (không đời nào). Thời điểm cho bất kỳ thay đổi nào đối với SGB đã **kết thúc** (`ended`) từ lâu rồi: **finis** (`finis` — hết).

> *Bảng thuật ngữ sau đây được dự định chứa tất cả các từ tiếng Anh quen thuộc*
> *$\dots$ có thể được sử dụng trong xã hội thượng lưu, và có thể đóng vai trò làm các Mắt xích (Links).*
> *$\dots$ Phải có một giới hạn (stent) cho việc chấp nhận các từ hoàn toàn mới (spick words).*
> — LEWIS CARROLL, *Doublets: A Word-Puzzle* (1879)
>
> *Nếu có một động từ như là to tetch [cáu kỉnh], thì ông Lillywaite đã tetched.*
> — ROBERT BARNARD, *Corpse in a Gilded Cage* (1984)

Các danh từ riêng như $\mathtt{Knuth}$ không được coi là những từ hợp lệ. Nhưng $\mathtt{gauss}$ và $\mathtt{hardy}$ là **hợp lệ** (`valid`), bởi vì "gauss" là một đơn vị cảm ứng từ và "hardy" (bền bỉ/dẻo dai) là một tính từ thông dụng. Trên thực tế, các từ SGB được cấu tạo hoàn toàn từ các chữ cái viết thường thông thường; danh sách không chứa các từ có gạch nối, các từ viết tắt rút gọn, hoặc các thuật ngữ như $\mathtt{blas\acute{e}}$ đòi hỏi dấu phụ. Do đó mỗi từ cũng có thể được xem như một vectơ có năm thành phần nằm trong miền $[0 \mathinner{.\,.} 26)$. Theo nghĩa vectơ, hai từ $\mathtt{yucca}$ và $\mathtt{abuzz}$ là cách xa nhau nhất: Khoảng cách Euclid giữa chúng là

$$\|(24, 20, 2, 2, 0) - (0, 1, 20, 25, 25)\|_2 = \sqrt{24^2 + 19^2 + 18^2 + 23^2 + 25^2} = \sqrt{2415}.$$

Toàn bộ Stanford GraphBase, bao gồm tất cả các chương trình và tập dữ liệu của nó, rất dễ tải xuống từ trang web của tác giả (xem trang ii). Và danh sách tất cả các từ SGB lại càng dễ lấy hơn nữa, bởi vì nó nằm trong tệp `sgb-words.txt` tại cùng địa chỉ đó. Tệp đó chứa 5757 dòng với mỗi từ trên một dòng, bắt đầu bằng `which` và kết thúc bằng `pupal`. Các từ xuất hiện theo một thứ tự mặc định, tương ứng với tần suất sử dụng; chẳng hạn, các từ ở hạng 1000, 2000, 3000, 4000, và 5000 lần lượt là $\mathtt{ditch}$, $\mathtt{galls}$, $\mathtt{visas}$, $\mathtt{faker}$, và $\mathtt{pismo}$. Ký hiệu `WORDS(n)` sẽ được sử dụng trong chương này để đại diện cho $n$ từ phổ biến nhất, theo bảng xếp hạng này.

Nhân tiện, các từ năm chữ cái bao gồm nhiều dạng số nhiều của *các từ bốn chữ cái* (four-letter words — thường chỉ các từ tục trong tiếng Anh), và cần lưu ý rằng không có sự kiểm duyệt kiểu thời Victoria nào được thực hiện. Từ vựng có khả năng gây phản cảm đã bị lược bỏ khỏi *Từ điển chính thức cho người chơi Scrabble$^{\circledR}$* (*The Official Scrabble$^{\circledR}$ Players Dictionary*), nhưng không bị lược bỏ khỏi SGB. Một cách để đảm bảo rằng các thuật ngữ không phù hợp về mặt ngữ nghĩa

<!-- [Vol. 4A | Book Page 11 | PDF Page 28] -->
<a id="page-11"></a>

sẽ không xuất hiện trong một bài báo chuyên môn dựa trên danh sách từ SGB là giới hạn việc xem xét trong tập $\mathtt{WORDS}(n)$ với $n$, chẳng hạn, bằng $3000$.

Các bài tập 26–37 dưới đây có thể được sử dụng làm bài khởi động cho những khám phá ban đầu về các từ SGB, thứ mà chúng ta sẽ bắt gặp trong nhiều ngữ cảnh tổ hợp khác nhau xuyên suốt chương này. Ví dụ, trong khi các bài toán phủ vẫn còn đang trong tâm trí chúng ta, ta cũng có thể lưu ý rằng bốn từ `third flock began jumps` phủ 20 trong số 21 chữ cái đầu tiên của bảng chữ cái. Tuy nhiên, năm từ chỉ có thể phủ tối đa 24 chữ cái khác nhau, như trong $\{\mathtt{becks}, \mathtt{fjord}, \mathtt{glitz}, \mathtt{nymph}, \mathtt{squaw}\}$—trừ khi chúng ta dùng đến một từ hiếm không thuộc SGB như $\mathtt{waqfs}$ (các quỹ hiến tặng Hồi giáo), từ này có thể kết hợp với $\{\mathtt{gyved}, \mathtt{bronx}, \mathtt{chimp}, \mathtt{klutz}\}$ để phủ được 25 chữ cái.

Các từ đơn giản từ $\mathtt{WORDS}(400)$ đã đủ để tạo thành một *hình vuông từ* (word square):

$$\begin{matrix}
\mathtt{class} \\
\mathtt{light} \\
\mathtt{agree} \\
\mathtt{sheep} \\
\mathtt{steps}
\end{matrix}\;. \tag{9}$$

Tuy nhiên, chúng ta cần đi tới gần $\mathtt{WORDS}(3000)$ mới thu được một *khối lập phương từ* (word cube),

$$\begin{matrix}
\mathtt{types} & \mathtt{yeast} & \mathtt{pasta} & \mathtt{ester} & \mathtt{start} \\
\mathtt{yeast} & \mathtt{earth} & \mathtt{armor} & \mathtt{stove} & \mathtt{three} \\
\mathtt{pasta} & \mathtt{armor} & \mathtt{smoke} & \mathtt{token} & \mathtt{arena} \\
\mathtt{ester} & \mathtt{stove} & \mathtt{token} & \mathtt{event} & \mathtt{rents} \\
\mathtt{start} & \mathtt{three} & \mathtt{arena} & \mathtt{rents} & \mathtt{tease}
\end{matrix}\;, \tag{10}$$

trong đó mỗi "lát cắt" $5 \times 5$ là một hình vuông từ. Với một mở rộng đơn giản của thuật toán liên kết nhảy múa cơ bản (xem Mục 7.2.2.2), người ta có thể chứng minh sau khi thực hiện khoảng $390$ tỷ mem tính toán rằng $\mathtt{WORDS}(3000)$ chỉ hỗ trợ ba khối lập phương từ đối xứng như (10); bài tập 36 tiết lộ hai khối còn lại. Đáng ngạc nhiên là có tới $83{,}576$ khối lập phương đối xứng có thể được tạo ra từ tập hợp đầy đủ, $\mathtt{WORDS}(5757)$.

**Đồ thị từ các từ.** Việc sắp xếp các đối tượng thành các hàng, hình vuông, khối lập phương, và các thiết kế khác là rất thú vị và quan trọng; nhưng trong các ứng dụng thực tế, một loại cấu trúc tổ hợp khác thậm chí còn thú vị và quan trọng *hơn nữa*, đó chính là *đồ thị* (graph). Hãy nhớ lại từ Mục 2.3.4.1 rằng một đồ thị là một tập hợp các điểm được gọi là *các đỉnh* (vertices), cùng với một tập hợp các đường được gọi là *các cạnh* (edges) nối một số cặp đỉnh nhất định. Đồ thị có mặt ở khắp mọi nơi, và nhiều thuật toán đồ thị đẹp đẽ đã được khám phá, vì vậy đồ thị đương nhiên sẽ là trọng tâm chính của nhiều mục trong chương này. Trên thực tế, Stanford GraphBase chủ yếu nói về các đồ thị, đúng như tên gọi của nó; và các từ SGB được thu thập chủ yếu bởi vì chúng có thể được sử dụng để định nghĩa các đồ thị thú vị và giàu tính giáo dục.

Lewis Carroll đã tiên phong mở đường bằng việc phát minh ra một trò chơi mà ông gọi là Word-Links (Liên kết từ) hay Doublets (Cặp đôi), vào cuối năm 1877. [Xem Martin Gardner, *The Universe in a Handkerchief* (1996), Chương 6.] Ý tưởng của Carroll, vốn nhanh chóng trở nên khá phổ biến, là biến đổi một từ thành một từ khác bằng cách thay đổi từng chữ cái một:

$$\mathtt{tears} \relbar \mathtt{sears} \relbar \mathtt{stars} \relbar \mathtt{stare} \relbar \mathtt{stale} \relbar \mathtt{stile} \relbar \mathtt{smile}. \tag{11}$$

<!-- [Vol. 4A | Book Page 12 | PDF Page 29] -->
<a id="page-12"></a>

Phép biến đổi ngắn nhất như vậy chính là *đường đi* (path) ngắn nhất trong một đồ thị, trong đó các đỉnh của đồ thị là các từ tiếng Anh và các cạnh nối các cặp từ có "khoảng cách Hamming bằng $1$" (nghĩa là chúng chỉ khác nhau ở đúng một vị trí).

Khi giới hạn trong các từ SGB, quy tắc của Carroll tạo ra một đồ thị của Stanford GraphBase có tên chính thức là $\textit{words}(5757, 0, 0, 0)$. Mỗi đồ thị được định nghĩa bởi SGB có một định danh duy nhất được gọi là *id* của nó, và các đồ thị được dẫn xuất theo kiểu Carroll từ các từ SGB được xác định bởi các *id* có dạng $\textit{words}(n, l, t, s)$. Ở đây $n$ là số lượng đỉnh; $l$ hoặc bằng $0$ hoặc là một danh sách các trọng số, được dùng để nhấn mạnh các loại từ vựng khác nhau; $t$ là một ngưỡng để các từ có trọng số thấp có thể bị loại bỏ; và $s$ là hạt giống (seed) cho bất kỳ số giả ngẫu nhiên nào có thể cần đến để phân định khi các từ có trọng số bằng nhau. Chi tiết đầy đủ không cần làm chúng ta bận tâm, nhưng một vài ví dụ sẽ cho thấy ý tưởng chung:

- $\textit{words}(n, 0, 0, 0)$ chính xác là đồ thị nảy sinh khi ý tưởng của Carroll được áp dụng cho $\mathtt{WORDS}(n)$, với $1 \le n \le 5757$.
- $\textit{words}(1000, \{0, 0, 0, 0, 0, 0, 0, 0, 0\}, 0, s)$ chứa $1000$ từ SGB được chọn ngẫu nhiên, thường khác nhau đối với các giá trị khác nhau của $s$.
- $\textit{words}(766, \{0, 0, 0, 0, 0, 0, 0, 1, 0\}, 1, 0)$ chứa tất cả các từ năm chữ cái xuất hiện trong các cuốn sách của tác giả viết về $\TeX$ và $\textsf{METAFONT}$.

Chỉ có $766$ từ trong đồ thị cuối này, vì vậy chúng ta không thể tạo ra quá nhiều đường đi dài như (11), mặc dù

$$\begin{aligned}
\mathtt{basic} \relbar \mathtt{basis} \relbar \mathtt{bases} \relbar \mathtt{based} & \\
\relbar \mathtt{baked} &\relbar \mathtt{naked} \relbar \mathtt{named} \relbar \mathtt{names} \relbar \mathtt{games}
\end{aligned} \tag{12}$$

là một ví dụ đáng chú ý.

Tất nhiên có nhiều cách khác để định nghĩa các cạnh của một đồ thị khi các đỉnh biểu diễn các từ năm chữ cái. Chẳng hạn, chúng ta có thể yêu cầu khoảng cách Euclid phải nhỏ, thay vì khoảng cách Hamming. Hoặc chúng ta có thể tuyên bố hai từ là kề nhau bất cứ khi nào chúng có chung một từ con (subword) độ dài bốn; chiến lược đó sẽ làm phong phú đồ thị lên đáng kể, giúp cho $\mathtt{chaos}$ (hỗn loạn) có thể dẫn tới $\mathtt{peace}$ (hòa bình), ngay cả khi bị giới hạn trong $766$ từ có liên quan đến $\TeX$:

$$\begin{aligned}
\mathtt{chaos} \relbar \mathtt{chose} \relbar \mathtt{whose} &\relbar \mathtt{whole} \relbar \mathtt{holes} \relbar \mathtt{hopes} \relbar \mathtt{copes} \relbar \mathtt{scope} \\
\relbar \mathtt{score} &\relbar \mathtt{store} \relbar \mathtt{stare} \relbar \mathtt{spare} \relbar \mathtt{space} \relbar \mathtt{paces} \relbar \mathtt{peace}.
\end{aligned} \tag{13}$$

(Theo quy tắc này chúng ta xóa đi một chữ cái, sau đó chèn vào một chữ cái khác, có thể ở một vị trí khác.) Hoặc chúng ta có thể chọn một chiến lược hoàn toàn khác, như đặt một cạnh giữa hai vectơ từ $a_1 a_2 a_3 a_4 a_5$ và $b_1 b_2 b_3 b_4 b_5$ khi và chỉ khi tích vô hướng của chúng $a_1 b_1 + a_2 b_2 + a_3 b_3 + a_4 b_4 + a_5 b_5$ là bội số của một tham số $m$ nào đó. Các thuật toán đồ thị phát triển mạnh mẽ trên những loại dữ liệu khác nhau.

Các từ SGB cũng dẫn đến một họ thú vị gồm các đồ thị *có hướng* (directed graphs), nếu chúng ta viết $a_1 a_2 a_3 a_4 a_5 \to b_1 b_2 b_3 b_4 b_5$ khi $\{a_2, a_3, a_4, a_5\} \subseteq \{b_1, b_2, b_3, b_4, b_5\}$ xét như các đa tập hợp (multisets). (Xóa chữ cái đầu tiên, chèn một chữ cái khác, và sắp xếp lại.) Với quy tắc này, chẳng hạn, chúng ta có thể biến đổi $\mathtt{words}$ thành $\mathtt{graph}$ thông qua một đường đi định hướng ngắn nhất có độ dài sáu:

$$\mathtt{words} \to \mathtt{dross} \to \mathtt{soars} \to \mathtt{orcas} \to \mathtt{crash} \to \mathtt{sharp} \to \mathtt{graph}. \tag{14}$$

<!-- [Vol. 4A | Book Page 13 | PDF Page 30] -->
<a id="page-13"></a>

> *Lý thuyết là số hạng đầu tiên trong chuỗi Taylor của thực hành.*
> — THOMAS M. COVER (1992)
>
> *Số lượng các hệ thống thuật ngữ hiện đang được sử dụng trong lý thuyết đồ thị*
> *xấp xỉ gần đúng bằng số lượng các nhà lý thuyết đồ thị.*
> — RICHARD P. STANLEY (1986)

**Lý thuyết đồ thị: Những điều cơ bản.** Một đồ thị $G$ bao gồm một tập hợp $V$ gồm các đỉnh cùng với một tập hợp $E$ gồm các cạnh, vốn là các cặp đỉnh phân biệt. Chúng ta sẽ giả sử rằng $V$ và $E$ là các tập hợp *hữu hạn* trừ khi được chỉ định khác. Chúng ta viết $u \relbar v$ nếu $u$ và $v$ là các đỉnh có $\{u, v\} \in E$, và $u \not\relbar v$ nếu $u$ và $v$ là các đỉnh có $\{u, v\} \notin E$. Các đỉnh có $u \relbar v$ được gọi là "các đỉnh láng giềng" (neighbors), và chúng cũng được gọi là "kề nhau" (adjacent) trong $G$. Một hệ quả của định nghĩa này là chúng ta có $u \relbar v$ khi và chỉ khi $v \relbar u$. Một hệ quả khác là $v \not\relbar v$, với mọi $v \in V$; tức là không có đỉnh nào kề với chính nó. (Tuy nhiên, bên dưới chúng ta sẽ thảo luận về đa đồ thị, trong đó các khuyên từ một đỉnh tới chính nó được cho phép.)

Đồ thị $G' = (V', E')$ là một *đồ thị con* (subgraph) của $G = (V, E)$ nếu $V' \subseteq V$ và $E' \subseteq E$. Nó là một đồ thị con *bao trùm* (spanning subgraph) của $G$ nếu, trên thực tế, $V' = V$. Và nó là một đồ thị con *cảm sinh* (induced subgraph) của $G$ nếu $E'$ có nhiều cạnh nhất có thể, khi $V'$ là một tập con cho trước của các đỉnh. Nói cách khác, khi $V' \subseteq V$ thì đồ thị con của $G = (V, E)$ cảm sinh bởi $V'$ là $G' = (V', E')$, trong đó

$$E' = \bigl\{\, \{u, v\} \;\big|\; u \in V',\; v \in V',\; \text{và}\; \{u, v\} \in E \,\bigr\}. \tag{15}$$

Đồ thị con $G'$ này được ký hiệu là $G \mid V'$, và thường được gọi là "$G$ thu hẹp trên $V'$." Trong trường hợp phổ biến khi $V' = V \setminus \{v\}$, chúng ta viết đơn giản là $G \setminus v$ ("$G$ trừ đỉnh $v$") như một cách viết tắt cho $G \mid (V \setminus \{v\})$. Ký hiệu tương tự $G \setminus e$ được sử dụng khi $e \in E$ để biểu thị đồ thị con $G' = (V, E \setminus \{e\})$, thu được bằng cách loại bỏ một cạnh thay vì một đỉnh. Lưu ý rằng tất cả các đồ thị SGB được biết đến dưới tên $\textit{words}(n, l, t, s)$, được mô tả trước đó, đều là các đồ thị con cảm sinh của đồ thị chính $\textit{words}(5757, 0, 0, 0)$; chỉ có từ vựng là thay đổi trong các đồ thị đó, chứ không phải quy tắc kề nhau.

Một đồ thị có $n$ đỉnh và $e$ cạnh được gọi là có *cấp $n$* (order $n$) và *kích thước $e$* (size $e$). Các đồ thị đơn giản nhất và quan trọng nhất có cấp $n$ là *đồ thị đầy đủ* (complete graph) $K_n$, *đường đi* (path) $P_n$, và *chu trình* (cycle) $C_n$. Giả sử các đỉnh là $V = \{1, 2, \dots, n\}$. Khi đó

- $K_n$ có $\binom{n}{2} = \frac{1}{2}n(n - 1)$ cạnh $u \relbar v$ với $1 \le u < v \le n$; mọi đồ thị $n$ đỉnh đều là một đồ thị con bao trùm của $K_n$.
- $P_n$ có $n - 1$ cạnh $v \relbar (v + 1)$ với $1 \le v < n$, khi $n \ge 1$; nó là một đường đi có độ dài $n - 1$ từ $1$ đến $n$.
- $C_n$ có $n$ cạnh $v \relbar ((v \bmod n) + 1)$ với $1 \le v \le n$, khi $n \ge 1$; nó chỉ là một đồ thị khi $n \ge 3$ (nhưng $C_1$ và $C_2$ là các đa đồ thị).

Thực ra chúng ta có thể định nghĩa $K_n$, $P_n$, và $C_n$ trên các đỉnh $\{0, 1, \dots, n - 1\}$, hoặc trên *bất kỳ* tập hợp $n$ phần tử $V$ nào thay vì $\{1, 2, \dots, n\}$, bởi vì hai đồ thị chỉ khác nhau ở tên các đỉnh của chúng chứ không khác nhau ở cấu trúc các cạnh thì tương đương nhau về mặt tổ hợp.

Một cách hình thức, chúng ta nói rằng các đồ thị $G = (V, E)$ và $G' = (V', E')$ là *đẳng cấu* (isomorphic) nếu có một tương ứng một-một $\varphi$ từ $V$ sang $V'$ sao cho $u \relbar v$ trong $G$ khi

<!-- [Vol. 4A | Book Page 14 | PDF Page 31] -->
<a id="page-14"></a>

và chỉ khi $\varphi(u) \relbar \varphi(v)$ trong $G'$. Ký hiệu $G \cong G'$ thường được sử dụng để chỉ ra rằng $G$ và $G'$ là đẳng cấu; nhưng chúng ta sẽ thường ít chặt chẽ hơn, bằng cách đối xử với các đồ thị đẳng cấu như thể chúng bằng nhau, và thỉnh thoảng viết $G = G'$ ngay cả khi các tập đỉnh của $G$ và $G'$ không hoàn toàn giống hệt nhau.

Các đồ thị nhỏ có thể được định nghĩa bằng cách đơn giản là vẽ một sơ đồ, trong đó các đỉnh là các vòng tròn nhỏ và các cạnh là các đường nối giữa chúng. Hình 2 minh họa một số ví dụ quan trọng, mà các tính chất của chúng sẽ được chúng ta nghiên cứu sau. Đồ thị Petersen trong Hình 2(e) được đặt theo tên của Julius Petersen, một nhà lý thuyết đồ thị thời kỳ đầu đã sử dụng nó để bác bỏ một giả thuyết nghe có vẻ hợp lý [*L'Intermédiaire des Mathématiciens* **5** (1898), 225–227]; trên thực tế, nó là một cấu hình đáng kinh ngạc đóng vai trò làm phản ví dụ cho nhiều dự đoán lạc quan về những gì có thể đúng cho đồ thị nói chung. Đồ thị Chvátal, Hình 2(f), được Václav Chvátal giới thiệu trong *J. Combinatorial Theory* **9** (1970), 93–94.

![Hình 2. Sáu đồ thị ví dụ, có lần lượt (5, 5, 5, 8, 10, 12) đỉnh và (4, 5, 10, 12, 15, 24) cạnh.](../../assets/vol4a/fig_07_02_six_example_graphs.png)

**Hình 2.** Sáu đồ thị ví dụ, có lần lượt $(5, 5, 5, 8, 10, 12)$ đỉnh và $(4, 5, 10, 12, 15, 24)$ cạnh.

Các đường của một sơ đồ đồ thị được phép cắt nhau tại những điểm không phải là đỉnh. Ví dụ, điểm chính giữa của Hình 2(f) *không* phải là một đỉnh của đồ thị Chvátal. Một đồ thị được gọi là *phẳng* (planar) nếu có một cách để vẽ nó mà không có bất kỳ giao điểm nào. Rõ ràng $P_n$ và $C_n$ luôn phẳng; Hình 2(d) cho thấy khối lập phương 3 chiều (3-cube) cũng phẳng. Nhưng $K_5$ có quá nhiều cạnh để có thể là đồ thị phẳng (xem bài tập 46).

*Bậc* (degree) của một đỉnh là số lượng đỉnh láng giềng mà nó có. Nếu tất cả các đỉnh đều có cùng bậc, đồ thị được gọi là *chính quy* (regular). Chẳng hạn, trong Hình 2, $P_5$ là không chính quy bởi vì nó có hai đỉnh bậc 1 và ba đỉnh bậc 2. Nhưng năm đồ thị còn lại đều là chính quy, có bậc lần lượt là $(2, 4, 3, 3, 4)$. Một đồ thị chính quy bậc 3 thường được gọi là đồ thị "bậc ba" (cubic hoặc trivalent).

Có nhiều cách để vẽ một đồ thị cho trước, một số cách trong đó dễ nhìn và sáng tỏ hơn nhiều so với những cách khác. Ví dụ, mỗi sơ đồ trong sáu sơ đồ sau

![Sáu cách vẽ của khối lập phương 3 chiều](../../assets/vol4a/eq_07_0_16_cube_drawings.png)

$$\tag{16}$$

đều đẳng cấu với khối lập phương 3 chiều, Hình 2(d). Cách bố trí đồ thị Chvátal xuất hiện trong Hình 2(f) đã được khám phá bởi Adrian Bondy nhiều năm sau khi bài báo của Chvátal được công bố, qua đó hé lộ những tính đối xứng bất ngờ.

Các phép đối xứng của một đồ thị, còn được gọi là *các tự đẳng cấu* (automorphisms) của nó, là các phép hoán vị các đỉnh của nó mà bảo toàn quan hệ kề. Nói cách khác, phép hoán vị $\varphi$ là một tự đẳng cấu của $G$ nếu chúng ta có $\varphi(u) \relbar \varphi(v)$ bất cứ khi nào $u \relbar v$ trong $G$. Một

<!-- [Vol. 4A | Book Page 15 | PDF Page 32] -->
<a id="page-15"></a>

bản vẽ được lựa chọn khéo léo như Hình 2(f) có thể làm lộ ra tính đối xứng ngầm ẩn, nhưng một sơ đồ đơn lẻ không phải lúc nào cũng có khả năng hiển thị tất cả các phép đối xứng hiện có. Chẳng hạn, khối lập phương 3 chiều có 48 tự đẳng cấu, và đồ thị Petersen có 120 tự đẳng cấu. Chúng ta sẽ nghiên cứu các thuật toán xử lý các phép đẳng cấu và tự đẳng cấu trong Mục 7.2.3. Các tính đối xứng thường có thể được khai thác để tránh những tính toán không cần thiết, làm cho một thuật toán chạy nhanh hơn gần $k$ lần khi nó hoạt động trên một đồ thị có $k$ tự đẳng cấu.

Các đồ thị hình thành trong thế giới thực có xu hướng khá khác biệt so với các đồ thị thuần khiết về mặt toán học trong Hình 2. Chẳng hạn, dưới đây là một đồ thị quen thuộc hoàn toàn không có bất kỳ tính đối xứng nào, mặc dù nó có ưu điểm là đồ thị phẳng:

![Đồ thị của phần lục địa liền kề thuộc Hợp chúng quốc Hoa Kỳ](../../assets/vol4a/eq_07_0_17_usa_graph.png)

$$\tag{17}$$

Nó biểu diễn phần lục địa liền kề của Hợp chúng quốc Hoa Kỳ, và chúng ta sẽ sử dụng nó sau này trong một số ví dụ. 49 đỉnh của sơ đồ này đã được gán nhãn bằng mã bưu điện hai chữ cái để thuận tiện, thay vì bị rút gọn thành các vòng tròn rỗng.

**Đường đi và chu trình.** Một đường đi bao trùm của một đồ thị được gọi là *đường đi Hamilton* (Hamiltonian path), và một chu trình bao trùm được gọi là *chu trình Hamilton* (Hamiltonian cycle), bởi vì W. R. Hamilton đã phát minh ra một câu đố vào năm 1856 với mục tiêu là tìm những đường đi và chu trình như vậy trên các cạnh của một khối mười hai mặt đều (dodecahedron). T. P. Kirkman đã nghiên cứu độc lập bài toán này cho các khối đa diện nói chung, trong *Philosophical Transactions* **146** (1856), 413–418; **148** (1858), 145–161. [Xem *Graph Theory 1736–1936* của N. L. Biggs, E. K. Lloyd, và R. J. Wilson (1998), Chương 2.] Tuy nhiên, nhiệm vụ tìm một đường đi hoặc chu trình bao trùm còn cổ xưa hơn thế nhiều—thật vậy, chúng ta hoàn toàn có thể coi nó là bài toán tổ hợp cổ xưa nhất trong tất cả, bởi vì các đường đi và hành trình của quân mã trên bàn cờ vua có một lịch sử liên tục bắt nguồn từ Ấn Độ thế kỷ thứ chín (xem Mục 7.3.3). Một đồ thị được gọi là *đồ thị Hamilton* (Hamiltonian) nếu nó có một chu trình Hamilton. (Nhân tiện, đồ thị Petersen là đồ thị 3-chính quy nhỏ nhất vừa không phẳng vừa không phải là đồ thị Hamilton; xem C. de Polignac, *Bull. Soc. Math. de France* **27** (1899), 142–145.)

*Chu vi* (girth — độ dài chu trình ngắn nhất) của một đồ thị là độ dài của chu trình ngắn nhất của nó; chu vi bằng vô cực nếu đồ thị là phi chu trình (acyclic — không chứa chu trình nào). Ví dụ, sáu đồ thị của Hình 2 có chu vi lần lượt là $(\infty, 5, 3, 4, 5, 4)$. Không khó để chứng minh rằng một đồ thị có bậc cực tiểu $k$ và chu vi bằng 5 phải có ít nhất $k^2 + 1$ đỉnh. Phân tích sâu hơn cho thấy trên thực tế giá trị cực tiểu này chỉ có thể đạt được nếu $k = 2$ ($C_5$), $k = 3$ (Petersen), $k = 7$, hoặc có lẽ là $k = 57$. (Xem các bài tập 63 và 65.)

<!-- [Vol. 4A | Book Page 16 | PDF Page 33] -->
<a id="page-16"></a>

*Khoảng cách* (distance) $d(u, v)$ giữa hai đỉnh $u$ và $v$ là độ dài cực tiểu của một đường đi từ $u$ đến $v$ trong đồ thị; nó bằng vô cực nếu không có đường đi nào như vậy. Rõ ràng $d(v, v) = 0$, và $d(u, v) = d(v, u)$. Chúng ta cũng có bất đẳng thức tam giác

$$d(u, v) + d(v, w) \;\ge\; d(u, w). \tag{18}$$

Bởi vì nếu $d(u, v) = p$ và $d(v, w) = q$ và $p < \infty$ và $q < \infty$, thì có các đường đi

$$u = u_0 \relbar u_1 \relbar \dots \relbar u_p = v \quad \text{và} \quad v = v_0 \relbar v_1 \relbar \dots \relbar v_q = w, \tag{19}$$

và chúng ta có thể tìm chỉ số $r$ nhỏ nhất sao cho $u_r = v_s$ với một $s$ nào đó. Khi đó

$$u_0 \relbar u_1 \relbar \dots \relbar u_{r-1} \relbar v_s \relbar v_{s+1} \relbar \dots \relbar v_q \tag{20}$$

là một đường đi có độ dài $\le p + q$ từ $u$ đến $w$.

*Đường kính* (diameter) của một đồ thị là giá trị cực đại của $d(u, v)$, lấy trên tất cả các đỉnh $u$ và $v$. Đồ thị là *liên thông* (connected) nếu đường kính của nó là hữu hạn. Các đỉnh của một đồ thị luôn có thể được phân hoạch thành *các thành phần* (components) liên thông, trong đó hai đỉnh $u$ và $v$ thuộc cùng một thành phần khi và chỉ khi $d(u, v) < \infty$.

Chẳng hạn, trong đồ thị $\textit{words}(5757, 0, 0, 0)$, chúng ta có $d(\mathtt{tears}, \mathtt{smile}) = 6$, bởi vì (11) là một đường đi ngắn nhất từ $\mathtt{tears}$ đến $\mathtt{smile}$. Cũng vậy, $d(\mathtt{tears}, \mathtt{happy}) = 6$, và $d(\mathtt{smile}, \mathtt{happy}) = 10$, và $d(\mathtt{world}, \mathtt{court}) = 6$. Nhưng $d(\mathtt{world}, \mathtt{happy}) = \infty$; đồ thị không liên thông. Trên thực tế, nó chứa 671 từ như $\mathtt{aloof}$, vốn không có đỉnh láng giềng nào và tự mình tạo thành các thành phần liên thông cấp 1. Các cặp từ như $\mathtt{alpha} \relbar \mathtt{aloha}$, $\mathtt{droid} \relbar \mathtt{druid}$, và $\mathtt{opium} \relbar \mathtt{odium}$ chiếm thêm 103 thành phần cấp 2 nữa. Một số thành phần cấp 3, như $\mathtt{chain} \relbar \mathtt{chair} \relbar \mathtt{choir}$, là các đường đi; những thành phần khác, như $\{\mathtt{getup}, \mathtt{letup}, \mathtt{setup}\}$, là các chu trình. Một vài thành phần nhỏ khác cũng có mặt, như đường đi kỳ lạ

$$\mathtt{login} \relbar \mathtt{logic} \relbar \mathtt{yogic} \relbar \mathtt{yogis} \relbar \mathtt{yogas} \relbar \mathtt{togas}, \tag{21}$$

mà các từ của nó không có đỉnh láng giềng nào khác. Nhưng đại đa số tất cả các từ năm chữ cái đều thuộc về một thành phần khổng lồ (giant component) có cấp 4493. Nếu bạn có thể đi ra xa hai bước từ một từ cho trước, thì tỷ lệ cược là cao hơn 15 ăn 1 rằng từ của bạn được kết nối với mọi thứ trong thành phần khổng lồ đó.

Tương tự, đồ thị $\textit{words}(n, 0, 0, 0)$ có một thành phần khổng lồ cấp $(3825, 2986, 2056, 1198, 224)$ khi $n = (5000, 4000, 3000, 2000, 1000)$, tương ứng. Nhưng nếu $n$ nhỏ, không có đủ các cạnh để cung cấp nhiều tính liên thông. Chẳng hạn, $\textit{words}(500, 0, 0, 0)$ có 327 thành phần khác nhau, không có thành phần nào có cấp từ 15 trở lên.

Khái niệm khoảng cách có thể được tổng quát hóa thành $d(v_1, v_2, \dots, v_k)$ cho bất kỳ giá trị nào của $k$, mang ý nghĩa là số lượng cạnh cực tiểu trong một đồ thị con liên thông chứa các đỉnh $\{v_1, v_2, \dots, v_k\}$. Ví dụ, $d(\mathtt{blood}, \mathtt{sweat}, \mathtt{tears})$ hóa ra bằng 15, bởi vì đồ thị con

$$\begin{array}{c@{}c@{}c@{}c@{}c@{}c@{}c@{}c@{}c@{}c@{}c@{}c@{}c}
\mathtt{blood} & \relbar & \mathtt{brood} & \relbar & \mathtt{broad} & \relbar & \mathtt{bread} & \relbar & \mathtt{tread} & \relbar & \mathtt{treed} & \relbar & \mathtt{tweed} \\
& & & & & & & & & & \big| & & \\
\mathtt{tears} & \relbar & \mathtt{teams} & \relbar & \mathtt{trams} & \relbar & \mathtt{trims} & \relbar & \mathtt{tries} & \relbar & \mathtt{trees} & & \mathtt{tweet} \\
& & & & & & & & & & & & \big| \\
& & & & & & & & & & \mathtt{sweat} & \relbar & \mathtt{sweet}
\end{array} \tag{22}$$

có 15 cạnh, và không có đồ thị con 14 cạnh nào phù hợp.

<!-- [Vol. 4A | Book Page 17 | PDF Page 34] -->
<a id="page-17"></a>

Chúng ta đã lưu ý trong Mục 2.3.4.1 rằng một đồ thị liên thông có ít cạnh nhất được gọi là một *cây tự do* (free tree). Một đồ thị con tương ứng với khoảng cách suy rộng $d(v_1, \dots, v_k)$ sẽ luôn là một cây tự do. Nó bị gọi một cách dễ gây hiểu lầm là *cây Steiner* (Steiner tree), bởi vì Jacob Steiner từng nhắc đến trường hợp $k = 3$ cho các điểm $\{v_1, v_2, v_3\}$ trong mặt phẳng Euclid [*Crelle* **13** (1835), 362–363]. Franz Heinen đã giải bài toán đó trong *Über Systeme von Kräften* (1834); Gauss đã mở rộng phân tích sang $k = 4$ trong một bức thư gửi Schumacher (ngày 21 tháng 3 năm 1836).

**Tô màu.** Một đồ thị được gọi là *$k$-phân* ($k$-partite) hay *tô màu được bằng $k$ màu* ($k$-colorable) nếu các đỉnh của nó có thể được phân hoạch thành $k$ hoặc ít hơn các bộ phận, sao cho hai đầu mút của mỗi cạnh thuộc về các bộ phận khác nhau—hoặc tương đương, nếu có một cách sơn các đỉnh của nó bằng tối đa $k$ màu khác nhau, không bao giờ gán cùng một màu cho hai đỉnh kề nhau. Định lý Bốn Màu nổi tiếng, được F. Guthrie phỏng đoán vào năm 1852 và cuối cùng được chứng minh với sự trợ giúp khổng lồ của máy tính bởi K. Appel, W. Haken, và J. Koch [*Illinois J. Math.* **21** (1977), 429–567], phát biểu rằng *mọi đồ thị phẳng đều tô màu được bằng $4$ màu*. Chưa có chứng minh đơn giản nào được biết đến, nhưng các trường hợp đặc biệt như (17) có thể được tô màu ngay bằng mắt thường (xem bài tập 45); và $O(n^2)$ bước là đủ để tô 4 màu một đồ thị phẳng nói chung [N. Robertson, D. P. Sanders, P. Seymour, và R. Thomas, *STOC* **28** (1996), 571–575].

Trường hợp các đồ thị tô màu được bằng 2 màu là đặc biệt quan trọng trong thực tế. Một đồ thị 2-phân thường được gọi là *đồ thị hai phía* (bipartite, hay *đồ thị lưỡng phân*), hoặc đơn giản là một "bigraph"; mỗi cạnh của một đồ thị như vậy có một đầu mút nằm ở mỗi phía.

**Định lý B.** *Một đồ thị là hai phía khi và chỉ khi nó không chứa chu trình nào có độ dài lẻ.*

*Chứng minh.* [Xem D. König, *Math. Annalen* **77** (1916), 453–454.] Mọi đồ thị con của một đồ thị $k$-phân đều là $k$-phân. Do đó chu trình $C_n$ chỉ có thể là một đồ thị con của một đồ thị hai phía nếu bản thân $C_n$ là một đồ thị hai phía, và trong trường hợp đó $n$ phải là số chẵn.

Ngược lại, nếu một đồ thị không chứa các chu trình lẻ, chúng ta có thể tô màu các đỉnh của nó bằng hai màu $\{0, 1\}$ bằng cách thực hiện thủ tục sau đây: Bắt đầu với tất cả các đỉnh chưa được tô màu. Nếu tất cả các đỉnh láng giềng của các đỉnh đã được tô màu đều đã được tô màu, hãy chọn một đỉnh chưa được tô màu $w$, và tô nó màu 0. Ngược lại, hãy chọn một đỉnh đã được tô màu $u$ có một đỉnh láng giềng chưa được tô màu $v$; gán cho $v$ màu đối lập. Bài tập 48 chứng minh rằng cuối cùng sẽ thu được một phép tô 2 màu hợp lệ. $\blacksquare$

*Đồ thị hai phía đầy đủ* (complete bipartite graph) $K_{m,n}$ là đồ thị hai phía lớn nhất có các đỉnh gồm hai bộ phận có kích thước $m$ và $n$. Chúng ta có thể định nghĩa nó trên tập đỉnh $\{1, 2, \dots, m + n\}$ bằng cách nói rằng $u \relbar v$ bất cứ khi nào $1 \le u \le m < v \le m + n$. Nói cách khác, $K_{m,n}$ có $mn$ cạnh, mỗi cạnh ứng với một cách chọn một đỉnh ở bộ phận thứ nhất và một đỉnh ở bộ phận thứ hai. Tương tự, *đồ thị $k$-phân đầy đủ* (complete $k$-partite graph) $K_{n_1, \dots, n_k}$ có $N = n_1 + \dots + n_k$ đỉnh được phân hoạch thành các bộ phận có kích thước $\{n_1, \dots, n_k\}$, và nó có các cạnh nối giữa hai đỉnh bất kỳ không thuộc cùng một bộ phận. Dưới đây là một số ví dụ khi $N = 6$:

![Các đồ thị k-phân đầy đủ K_{1,5}, K_{3,3}, K_{2,2,2}](../../assets/vol4a/eq_07_0_23_complete_k_partite.png)

$$\tag{23}$$

Lưu ý rằng $K_{1,n}$ là một cây tự do; nó thường được gọi là *đồ thị hình sao* (star graph) cấp $n + 1$.

<!-- [Vol. 4A | Book Page 18 | PDF Page 35] -->
<a id="page-18"></a>

> *Từ giờ trở đi hãy nói "digraph" thay cho "directed graph" [đồ thị có hướng].*
> *Nó rõ ràng, ngắn gọn và sẽ trở nên phổ biến.*
> — GEORGE PÓLYA, thư gửi Frank Harary (khoảng 1954)

**Đồ thị có hướng.** Trong Mục 2.3.4.2 chúng ta đã định nghĩa *các đồ thị có hướng* (directed graphs hay *digraphs*), vốn rất giống với đồ thị ngoại trừ việc chúng có *các cung* (arcs) thay vì các cạnh. Một cung $u \longrightarrow v$ chạy từ đỉnh này sang đỉnh khác, trong khi một cạnh $u \relbar v$ nối hai đỉnh mà không phân biệt giữa chúng. Hơn nữa, đồ thị có hướng được phép có các khuyên tự nối (self-loops) $v \longrightarrow v$ từ một đỉnh tới chính nó, và có thể có nhiều hơn một cung $u \longrightarrow v$ hiện diện giữa cùng các đỉnh $u$ và $v$.

Một cách hình thức, một đồ thị có hướng $D = (V, A)$ có cấp $n$ và kích thước $m$ là một tập hợp $V$ gồm $n$ đỉnh và một đa tập hợp $A$ gồm $m$ cặp có thứ tự $(u, v)$, trong đó $u \in V$ và $v \in V$. Các cặp có thứ tự được gọi là các cung, và chúng ta viết $u \longrightarrow v$ khi $(u, v) \in A$. Đồ thị có hướng được gọi là *đơn* (simple) nếu $A$ thực sự là một tập hợp thay vì một đa tập hợp tổng quát—cụ thể là, nếu có tối đa một cung $(u, v)$ với mọi $u$ và $v$. Mỗi cung $(u, v)$ có một đỉnh đầu (initial vertex) $u$ và một đỉnh cuối (final vertex) $v$, còn được gọi là "đầu mút mũi tên" (tip) của nó. Mỗi đỉnh có một *bán bậc ra* (out-degree) $d^+(v)$, là số lượng cung mà $v$ là đỉnh đầu, và một *bán bậc vào* (in-degree) $d^-(v)$, là số lượng cung mà $v$ là đỉnh cuối. Một đỉnh có bán bậc vào bằng 0 được gọi là một "nguồn" (source); một đỉnh có bán bậc ra bằng 0 được gọi là một "đích" hay "bể" (sink). Lưu ý rằng $\sum_{v \in V} d^+(v) = \sum_{v \in V} d^-(v)$, bởi vì cả hai tổng đều bằng $m$, tổng số lượng các cung.

Hầu hết các khái niệm chúng ta đã định nghĩa cho đồ thị đều chuyển sang đồ thị có hướng một cách tự nhiên, nếu chúng ta chỉ cần chèn thêm từ "có hướng" (directed) hoặc "định hướng" (oriented) (hoặc âm tiết "di" trong tiếng Anh) khi cần phân biệt giữa các cạnh và các cung. Chẳng hạn, các đồ thị có hướng có các đồ thị con có hướng (subdigraphs), có thể là bao trùm hoặc cảm sinh hoặc không thuộc loại nào trong hai loại đó. Một phép đẳng cấu giữa các đồ thị có hướng $D = (V, A)$ và $D' = (V', A')$ là một tương ứng một-một $\varphi$ từ $V$ sang $V'$ sao cho số lượng cung $u \longrightarrow v$ trong $D$ bằng số lượng cung $\varphi(u) \longrightarrow \varphi(v)$ trong $D'$, với mọi $u, v \in V$.

Sơ đồ cho đồ thị có hướng sử dụng các mũi tên giữa các đỉnh, thay vì các đường thẳng không trang trí. Các đồ thị có hướng đơn giản nhất và quan trọng nhất có cấp $n$ là các biến thể có hướng của các đồ thị $K_n$, $P_n$, và $C_n$, cụ thể là *đồ thị đấu loại bắc cầu* (transitive tournament) $K_n^{\to}$, *đường đi định hướng* (oriented path) $P_n^{\to}$, và *chu trình định hướng* (oriented cycle) $C_n^{\to}$. Chúng có thể được chỉ ra một cách sơ lược bằng các sơ đồ sau đây cho $n = 5$:

![Các đồ thị có hướng K_5^to, P_5^to, C_5^to](../../assets/vol4a/eq_07_0_24_digraphs.png)

$$\tag{24}$$

Ngoài ra còn có *đồ thị có hướng đầy đủ* (complete digraph) $J_n$, là đồ thị có hướng đơn lớn nhất trên $n$ đỉnh; nó có $n^2$ cung $u \longrightarrow v$, một cung cho mỗi cách chọn $u$ và $v$.

Hình 3 cho thấy một sơ đồ phức tạp hơn, cho một đồ thị có hướng cấp 17 mà chúng ta có thể chơi chữ gọi là "định hướng tốc hành" (expressly oriented): Đó là đồ thị có hướng được Hercule Poirot mô tả trong cuốn tiểu thuyết *Án mạng trên chuyến tàu tốc hành Phương Đông* (*Murder on the Orient Express*, 1934) của Agatha Christie. Các đỉnh tương ứng với các giường ngủ của toa tàu Stamboul–Calais trong câu chuyện đó, và một cung $u \longrightarrow v$ có nghĩa là hành khách ở giường $u$ đã xác nhận bằng chứng ngoại phạm cho người ở giường $v$. Ví dụ này có sáu thành phần liên thông, cụ thể là $\{0, 1, 3, 6, 8, 12, 13, 14, 15, 16\}$, $\{2\}$, $\{4, 5\}$, $\{7\}$, $\{9\}$, và $\{10, 11\}$, bởi vì tính liên thông trong một đồ thị có hướng được xác định bằng cách coi các cung như các cạnh.

<!-- [Vol. 4A | Book Page 19 | PDF Page 36] -->
<a id="page-19"></a>

![Hình 3. Một đồ thị có hướng cấp 17 và kích thước 18, được nghĩ ra bởi Agatha Christie.](../../assets/vol4a/fig_07_03_orient_express_digraph.png)

$$\begin{array}{r@{\;:\;\;}l}
\multicolumn{2}{l}{\text{CHÚ GIẢI}} \\
0 & \text{Pierre Michel, người trưởng tàu người Pháp} \\
1 & \text{Hercule Poirot, thám tử người Bỉ} \\
2 & \text{Samuel Edward Ratchett, người Mỹ đã chết} \\
3 & \text{Caroline Martha Hubbard, mệnh phụ người Mỹ} \\
4 & \text{Edward Henry Masterman, người hầu nam người Anh} \\
5 & \text{Antonio Foscarelli, nhân viên bán ô tô người Ý} \\
6 & \text{Hector MacQueen, thư ký người Mỹ} \\
7 & \text{Harvey Harris, người đàn ông Anh đã không xuất hiện} \\
8 & \text{Hildegarde Schmidt, nữ hầu phòng người Đức} \\
9 & \text{(giường trống)} \\
10 & \text{Greta Ohlsson, nữ y tá người Thụy Điển} \\
11 & \text{Mary Hermione Debenham, nữ gia sư người Anh} \\
12 & \text{Helena Maria Andrenyi, nữ bá tước xinh đẹp} \\
13 & \text{Rudolph Andrenyi, bá tước/nhà ngoại giao người Hungary} \\
14 & \text{Natalia Dragomiroff, thái công chúa người Nga} \\
15 & \text{Đại tá Arbuthnot, sĩ quan người Anh từ Ấn Độ} \\
16 & \text{Cyrus Bettman Hardman, thám tử người Mỹ}
\end{array}$$

**Hình 3.** Một đồ thị có hướng cấp 17 và kích thước 18, được nghĩ ra bởi Agatha Christie.

Hai cung là *liên tiếp* (consecutive) nếu đỉnh cuối của cung thứ nhất là đỉnh đầu của cung thứ hai. Một dãy các cung liên tiếp $(a_1, a_2, \dots, a_k)$ được gọi là một *hành trình* (walk) có độ dài $k$; nó có thể được ký hiệu bằng cách chỉ ra cả các đỉnh lẫn các cung:

$$v_0 \xrightarrow{\;a_1\;} v_1 \xrightarrow{\;a_2\;} v_2 \;\cdots\; v_{k-1} \xrightarrow{\;a_k\;} v_k. \tag{25}$$

Trong một đồ thị có hướng đơn, chỉ cần chỉ định các đỉnh là đủ; chẳng hạn, $1 \longrightarrow 0 \longrightarrow 8 \longrightarrow 14 \longrightarrow 8 \longrightarrow 3$ là một hành trình trong Hình 3. Hành trình trong (25) là một đường đi định hướng khi các đỉnh $\{v_0, v_1, \dots, v_k\}$ là phân biệt; nó là một chu trình định hướng khi chúng phân biệt ngoại trừ việc $v_k = v_0$.

Trong một đồ thị có hướng, khoảng cách có hướng $d(u, v)$ là số lượng cung trong đường đi *định hướng* ngắn nhất từ $u$ đến $v$, đồng thời cũng là độ dài của hành trình ngắn nhất từ $u$ đến $v$. Nó có thể khác với $d(v, u)$; nhưng bất đẳng thức tam giác (18) vẫn còn hiệu lực.

Mọi đồ thị đều có thể được xem như một đồ thị có hướng, bởi vì một cạnh $u \relbar v$ về bản chất tương đương với một cặp cung ghép đôi, $u \longrightarrow v$ và $v \longrightarrow u$. Đồ thị có hướng thu được theo cách này giữ lại tất cả các tính chất của đồ thị ban đầu; chẳng hạn, bậc của mỗi đỉnh trong đồ thị trở thành bán bậc ra của nó trong đồ thị có hướng, và cũng là bán bậc vào của nó trong đồ thị có hướng. Hơn nữa, các khoảng cách vẫn giữ nguyên.

Một *đa đồ thị* (multigraph) $(V, E)$ giống như một đồ thị ngoại trừ việc các cạnh $E$ của nó có thể là bất kỳ *đa tập hợp* nào của các cặp $\{u, v\}$; các cạnh $v \relbar v$ tạo khuyên nối từ một đỉnh tới chính nó, tương ứng với các "đa cặp" (multipairs) $\{v, v\}$, cũng được cho phép. Ví dụ,

![Đa đồ thị cấp 3 với sáu cạnh](../../assets/vol4a/eq_07_0_26_multigraph.png)

$$\tag{26}$$

là một đa đồ thị cấp 3 với sáu cạnh, $\{1, 1\}$, $\{1, 2\}$, $\{2, 3\}$, $\{2, 3\}$, $\{3, 3\}$, và $\{3, 3\}$. Bậc của các đỉnh trong ví dụ này là $d(1) = d(2) = 3$ và $d(3) = 6$, bởi vì mỗi khuyên đóng góp 2 vào bậc của đỉnh của nó. Một khuyên cạnh $v \relbar v$ trở thành *hai* khuyên cung $v \longrightarrow v$ khi một đa đồ thị được xem như một đồ thị có hướng.

**Biểu diễn đồ thị và đồ thị có hướng.** Bất kỳ đồ thị có hướng nào, và do đó bất kỳ đồ thị hay đa đồ thị nào, đều được mô tả hoàn toàn bởi *ma trận kề* (adjacency matrix) $A = (a_{uv})$ của nó, có $n$ hàng và $n$ cột khi có $n$ đỉnh. Mỗi phần tử $a_{uv}$ của ma trận này chỉ định số lượng cung từ $u$ đến $v$. Ví dụ, các ma trận kề cho $K_3^{\to}$, $P_3^{\to}$, $C_3^{\to}$, $J_3$, và (26) lần lượt là

$$K_3^{\to} = \begin{pmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}, \; P_3^{\to} = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}, \; C_3^{\to} = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}, \; J_3 = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \; A = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 4 \end{pmatrix}. \tag{27}$$

<!-- [Vol. 4A | Book Page 20 | PDF Page 37] -->
<a id="page-20"></a>

Các công cụ toán học mạnh mẽ của lý thuyết ma trận làm cho việc chứng minh nhiều kết quả không tầm thường về đồ thị trở nên khả thi bằng cách nghiên cứu các ma trận kề của chúng; bài tập 65 cung cấp một ví dụ đặc biệt ấn tượng về những gì có thể làm được. Một trong những lý do chính là phép nhân ma trận có một cách diễn giải đơn giản trong ngữ cảnh đồ thị có hướng. Hãy xét bình phương của $A$, trong đó phần tử ở hàng $u$ và cột $v$ là

$$(A^2)_{uv} \;=\; \sum_{w \in V} a_{uw} a_{wv}, \tag{28}$$

theo định nghĩa. Vì $a_{uw}$ là số lượng cung từ $u$ đến $w$, ta thấy rằng $a_{uw} a_{wv}$ là số lượng hành trình có dạng $u \longrightarrow w \longrightarrow v$. Do đó $(A^2)_{uv}$ là tổng số hành trình có độ dài 2 từ $u$ đến $v$. Tương tự, các phần tử của $A^k$ cho chúng ta biết tổng số hành trình có độ dài $k$ giữa bất kỳ cặp đỉnh có thứ tự nào, với mọi $k \ge 0$. Chẳng hạn, ma trận $A$ trong (27) thỏa mãn

$$A = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 4 \end{pmatrix}, \qquad A^2 = \begin{pmatrix} 5 & 2 & 2 \\ 2 & 5 & 8 \\ 2 & 8 & 20 \end{pmatrix}, \qquad A^3 = \begin{pmatrix} 12 & 9 & 12 \\ 9 & 18 & 42 \\ 12 & 42 & 96 \end{pmatrix}; \tag{29}$$

có 12 hành trình độ dài 3 từ đỉnh 1 của đa đồ thị (26) đến đỉnh 3, và 18 hành trình như vậy từ đỉnh 2 tới chính nó.

Việc sắp xếp lại thứ tự các đỉnh làm thay đổi một ma trận kề từ $A$ thành $P^- A P$, trong đó $P$ là một ma trận hoán vị (một ma trận 0–1 có đúng một số 1 trên mỗi hàng và mỗi cột), và $P^- = P^T$ là ma trận cho phép hoán vị ngược. Do đó

$$\begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 4 \end{pmatrix}, \quad \begin{pmatrix} 2 & 0 & 1 \\ 0 & 4 & 2 \\ 1 & 2 & 0 \end{pmatrix}, \quad \begin{pmatrix} 0 & 1 & 2 \\ 1 & 2 & 0 \\ 2 & 0 & 4 \end{pmatrix}, \quad \begin{pmatrix} 0 & 2 & 1 \\ 2 & 4 & 0 \\ 1 & 0 & 2 \end{pmatrix}, \quad \begin{pmatrix} 4 & 0 & 2 \\ 0 & 2 & 1 \\ 2 & 1 & 0 \end{pmatrix}, \quad \text{và} \quad \begin{pmatrix} 4 & 2 & 0 \\ 2 & 0 & 1 \\ 0 & 1 & 2 \end{pmatrix} \tag{30}$$

đều là các ma trận kề cho (26), và không còn ma trận nào khác nữa.

Có nhiều hơn $2^{n(n-1)/2}/n!$ đồ thị cấp $n$, khi $n > 1$, và hầu như tất cả chúng đều đòi hỏi $\Omega(n^2)$ bit dữ liệu trong cách mã hóa tiết kiệm nhất của chúng. Hệ quả là cách tốt nhất để biểu diễn đại đa số tất cả các đồ thị khả dĩ bên trong máy tính, xét trên phương diện sử dụng bộ nhớ, về bản chất là làm việc với các ma trận kề của chúng.

Nhưng những đồ thị thực sự nảy sinh trong các bài toán thực tế lại có những đặc trưng khá khác biệt so với những đồ thị được chọn ngẫu nhiên từ tập hợp tất cả các khả năng. Một đồ thị trong đời thực thường hóa ra là "thưa" (sparse), có khoảng $O(n \log n)$ cạnh thay vì $\Omega(n^2)$, trừ khi $n$ khá nhỏ, bởi vì $\Omega(n^2)$ bit dữ liệu rất khó để sinh ra. Ví dụ, giả sử các đỉnh tương ứng với con người, và các cạnh tương ứng với tình bạn. Nếu chúng ta xét 5 tỷ người, rất ít người trong số họ sẽ có nhiều hơn 10000 người bạn. Nhưng ngay cả khi trung bình mỗi người đều có 10000 người bạn, đồ thị cũng sẽ chỉ có $2.5 \times 10^{13}$ cạnh, trong khi hầu như tất cả các đồ thị cấp 5 tỷ đều có xấp xỉ $6.25 \times 10^{18}$ cạnh.

Vì vậy, cách tốt nhất để biểu diễn một đồ thị bên trong máy tính thường hóa ra khá khác với việc ghi lại $n^2$ giá trị $a_{uv}$ của các phần tử ma trận kề. Thay vào đó, các thuật toán của Stanford GraphBase đã được phát triển với một cấu trúc dữ liệu gần giống với cách biểu diễn liên kết của các ma trận thưa được thảo luận trong Mục 2.2.6, mặc dù được đơn giản hóa đôi chút. Cách tiếp cận đó đã chứng tỏ không chỉ linh hoạt và hiệu quả, mà còn dễ sử dụng.

<!-- [Vol. 4A | Book Page 21 | PDF Page 38] -->
<a id="page-21"></a>

Cách biểu diễn SGB của một đồ thị có hướng là sự kết hợp giữa cấp phát tuần tự và cấp phát liên kết, sử dụng các nút thuộc hai kiểu cơ bản. Một số nút biểu diễn các đỉnh, những nút khác biểu diễn các cung. (Ngoài ra còn có một kiểu nút thứ ba, biểu diễn toàn bộ một đồ thị, dành cho các thuật toán xử lý nhiều đồ thị cùng lúc. Nhưng mỗi đồ thị chỉ cần một nút đồ thị, vì vậy các nút đỉnh và nút cung chiếm ưu thế.)

Cách hoạt động của nó như sau: Mọi đồ thị có hướng SGB cấp $n$ và kích thước $m$ đều được xây dựng dựa trên một mảng tuần tự gồm $n$ nút đỉnh, giúp cho việc truy cập đỉnh $k$ với $0 \le k < n$ trở nên dễ dàng. Trái lại, $m$ nút cung được liên kết với nhau bên trong một vùng nhớ chung về bản chất là phi cấu trúc. Mỗi nút đỉnh thường chiếm 32 byte, và mỗi nút cung chiếm 20 byte (và nút đồ thị chiếm 220 byte); nhưng kích thước các nút có thể được sửa đổi mà không gặp khó khăn gì. Một vài trường của mỗi nút có một ý nghĩa cố định, xác định trong mọi trường hợp; các trường còn lại có thể được sử dụng cho các mục đích khác nhau trong các thuật toán khác nhau hoặc trong các pha khác nhau của cùng một thuật toán. Các phần có mục đích cố định của một nút được gọi là "các trường chuẩn" (standard fields) của nó, và các phần đa mục đích được gọi là "các trường tiện ích" (utility fields) của nó.

Mỗi nút đỉnh có hai trường chuẩn được gọi là $\mathtt{NAME}$ và $\mathtt{ARCS}$. Nếu $v$ là một biến trỏ tới một nút đỉnh, chúng ta sẽ gọi nó là một *biến đỉnh* (vertex variable). Khi đó $\mathtt{NAME}(v)$ trỏ tới một xâu ký tự có thể được dùng để nhận diện đỉnh tương ứng trong kết quả đầu ra hướng tới con người; ví dụ, 49 đỉnh của đồ thị (17) có những cái tên như $\mathtt{CA}$, $\mathtt{WA}$, $\mathtt{OR}$, $\dots$, $\mathtt{RI}$. Trường chuẩn còn lại, $\mathtt{ARCS}(v)$, quan trọng hơn rất nhiều trong các thuật toán: Nó trỏ tới một nút cung, là nút đầu tiên trong một danh sách liên kết đơn có độ dài $d^+(v)$, với một nút cho mỗi cung xuất phát từ đỉnh $v$.

Mỗi nút cung có hai trường chuẩn được gọi là $\mathtt{TIP}$ và $\mathtt{NEXT}$; một biến $a$ trỏ tới một nút cung được gọi là một *biến cung* (arc variable). $\mathtt{TIP}(a)$ trỏ tới nút đỉnh biểu diễn đỉnh cuối của cung $a$; $\mathtt{NEXT}(a)$ trỏ tới nút cung biểu diễn cung tiếp theo có đỉnh đầu trùng với đỉnh đầu của $a$.

Một đỉnh $v$ có bán bậc ra bằng 0 được biểu diễn bằng cách đặt $\mathtt{ARCS}(v) = \Lambda$ (con trỏ rỗng). Ngược lại nếu, chẳng hạn, bán bậc ra bằng 3, cấu trúc dữ liệu chứa ba nút cung với $\mathtt{ARCS}(v) = a_1$, $\mathtt{NEXT}(a_1) = a_2$, $\mathtt{NEXT}(a_2) = a_3$, và $\mathtt{NEXT}(a_3) = \Lambda$; và ba cung từ $v$ dẫn tới $\mathtt{TIP}(a_1)$, $\mathtt{TIP}(a_2)$, $\mathtt{TIP}(a_3)$.

Giả sử, chẳng hạn, chúng ta muốn tính bán bậc ra của đỉnh $v$, và lưu nó vào một trường tiện ích có tên là $\mathtt{ODEG}$. Điều đó rất dễ:

$$\begin{aligned}
&\text{Đặt } a \leftarrow \mathtt{ARCS}(v) \text{ và } d \leftarrow 0. \\
&\text{Trong khi } a \ne \Lambda, \text{ đặt } d \leftarrow d + 1 \text{ và } a \leftarrow \mathtt{NEXT}(a). \\
&\text{Đặt } \mathtt{ODEG}(v) \leftarrow d.
\end{aligned} \tag{31}$$

Khi một đồ thị hoặc một đa đồ thị được xem là một đồ thị có hướng, như đã đề cập ở trên, mỗi cạnh $u \relbar v$ của nó tương đương với hai cung, $u \longrightarrow v$ và $v \longrightarrow u$. Các cung này được gọi là "các cung bạn ghép" (mates); và chúng chiếm hai nút cung, giả sử là $a$ và $a'$, trong đó $a$ xuất hiện trong danh sách các cung từ $u$ và $a'$ xuất hiện trong danh sách các cung từ $v$. Khi đó $\mathtt{TIP}(a) = v$ và $\mathtt{TIP}(a') = u$. Chúng ta cũng sẽ viết

$$\mathtt{MATE}(a) = a' \qquad \text{và} \qquad \mathtt{MATE}(a') = a, \tag{32}$$

trong các thuật toán muốn di chuyển nhanh chóng từ danh sách này sang danh sách khác. Tuy nhiên, chúng ta thường sẽ không cần lưu trữ một con trỏ tường minh từ một cung tới cung bạn ghép của nó, hoặc phải có

<!-- [Vol. 4A | Book Page 22 | PDF Page 39] -->
<a id="page-22"></a>

một trường tiện ích tên là $\mathtt{MATE}$ bên trong mỗi nút cung, bởi vì liên kết cần thiết có thể được suy ra *một cách ngầm định* khi cấu trúc dữ liệu đã được xây dựng một cách khéo léo.

Mẹo cung bạn ghép ngầm định (implicit-mate trick) hoạt động như sau: Trong khi tạo mỗi cạnh $u \relbar v$ của một đồ thị vô hướng hoặc đa đồ thị, chúng ta đưa vào các nút cung *liên tiếp nhau* cho $u \longrightarrow v$ và $v \longrightarrow u$. Ví dụ, nếu có 20 byte cho mỗi nút cung, chúng ta sẽ dành riêng 40 byte liên tiếp cho mỗi cặp mới. Chúng ta cũng có thể đảm bảo rằng địa chỉ bộ nhớ của byte đầu tiên là một bội số của 8. Khi đó nếu nút cung $a$ nằm ở vị trí bộ nhớ $\alpha$, thì cung bạn ghép của nó nằm ở vị trí

$$\left\{\begin{matrix} \alpha + 20, & \text{nếu } \alpha \bmod 8 = 0 \\ \alpha - 20, & \text{nếu } \alpha \bmod 8 = 4 \end{matrix}\right\} \;=\; \alpha - 20 + \bigl(40 \mathbin{\&} ((\alpha \mathbin{\&} 4) - 1)\bigr). \tag{33}$$

Những mẹo như vậy rất có giá trị trong các bài toán tổ hợp, khi các phép toán có thể được thực hiện tới một nghìn tỷ lần, bởi vì mọi cách tiết kiệm được 3.6 nano giây trên mỗi phép toán sẽ làm cho một phép tính như vậy kết thúc sớm hơn một giờ đồng hồ. Nhưng (33) không trực tiếp "khả chuyển" (portable) từ cài đặt này sang cài đặt khác. Nếu kích thước của một nút cung được thay đổi từ 20 thành 24, chẳng hạn, chúng ta sẽ phải thay đổi các con số 40, 20, 8, và 4 trong (33) thành 48, 24, 16, và 8.

Các thuật toán trong cuốn sách này sẽ không đưa ra giả định nào về kích thước của nút. Thay vào đó, chúng ta sẽ áp dụng một quy ước của ngôn ngữ lập trình C và các ngôn ngữ hậu duệ của nó, sao cho nếu $a$ trỏ tới một nút cung, thì '$a + 1$' biểu thị một con trỏ trỏ tới nút cung nối tiếp nó trong bộ nhớ. Và tổng quát là

$$\mathtt{LOC}(\mathtt{NODE}(a + k)) \;=\; \mathtt{LOC}(\mathtt{NODE}(a)) + kc, \tag{34}$$

khi có $c$ byte trong mỗi nút cung. Tương tự, nếu $v$ là một biến đỉnh, '$v + k$' sẽ đại diện cho nút đỉnh thứ $k$ đứng sau nút $v$; vị trí bộ nhớ thực sự của nút đó sẽ là $v$ cộng với $k$ nhân với kích thước của một nút đỉnh.

Các trường chuẩn của một nút đồ thị $g$ bao gồm $\mathtt{M}(g)$, tổng số lượng cung; $\mathtt{N}(g)$, tổng số lượng đỉnh; $\mathtt{VERTICES}(g)$, một con trỏ trỏ tới nút đỉnh đầu tiên trong danh sách tuần tự của tất cả các nút đỉnh; $\mathtt{ID}(g)$, định danh của đồ thị, vốn là một xâu như `words(5757,0,0,0)`; và một số trường khác cần thiết cho việc cấp phát và tái chế bộ nhớ khi đồ thị nở rộng ra hoặc co nhỏ lại, hoặc để xuất một đồ thị sang các định dạng bên ngoài nhằm giao tiếp với những người dùng khác và các hệ thống thao tác đồ thị khác. Nhưng chúng ta sẽ hiếm khi cần tham chiếu tới bất kỳ trường nút đồ thị nào trong số này, và cũng không cần thiết phải đưa ra một mô tả hoàn chỉnh về định dạng SGB tại đây, bởi vì chúng ta sẽ mô tả hầu hết tất cả các thuật toán đồ thị trong chương này bằng cách bám sát cách mô tả bằng ngôn ngữ tự nhiên ở mức độ khá trừu tượng thay vì đi sâu xuống mức bit của các chương trình máy.

**Một thuật toán đồ thị đơn giản.** Để minh họa một thuật toán mức trung-cao thuộc kiểu sẽ xuất hiện sau này, hãy chuyển đổi phép chứng minh của Định lý B thành một thủ tục từng bước sơn các đỉnh của một đồ thị cho trước bằng hai màu bất cứ khi nào đồ thị đó là đồ thị hai phía.

**Thuật toán B** (*Kiểm tra tính hai phía*). Cho một đồ thị được biểu diễn dưới định dạng SGB, thuật toán này hoặc tìm ra một phép tô 2 màu với $\mathtt{COLOR}(v) \in \{0, 1\}$ tại mỗi đỉnh $v$, hoặc kết thúc không thành công khi không thể có phép tô 2 màu hợp lệ nào. Ở đây $\mathtt{COLOR}$ là một trường tiện ích trong mỗi nút đỉnh. Một trường tiện ích đỉnh khác, $\mathtt{LINK}(v)$, là một

<!-- [Vol. 4A | Book Page 23 | PDF Page 40] -->
<a id="page-23"></a>

con trỏ đỉnh được dùng để duy trì một ngăn xếp (stack) chứa tất cả các đỉnh đã được tô màu nhưng các đỉnh láng giềng của chúng chưa được kiểm tra. Một biến đỉnh phụ trợ $s$ trỏ tới đỉnh của ngăn xếp này. Thuật toán cũng sử dụng các biến $u$, $v$, $w$ cho các đỉnh và $a$ cho các cung. Các nút đỉnh được giả sử là $v_0 + k$ với $0 \le k < n$.

- **B1.** [Khởi tạo.] Đặt $\mathtt{COLOR}(v_0 + k) \leftarrow -1$ với $0 \le k < n$. (Lúc này tất cả các đỉnh đều chưa được tô màu.) Sau đó đặt $w \leftarrow v_0 + n$.
- **B2.** [Hoàn tất?] (Tại thời điểm này tất cả các đỉnh $\ge w$ đều đã được tô màu, và các đỉnh láng giềng của tất cả các đỉnh đã tô màu cũng vậy.) Kết thúc thuật toán thành công nếu $w = v_0$. Ngược lại, đặt $w \leftarrow w - 1$, nút đỉnh thấp hơn kế tiếp.
- **B3.** [Tô màu $w$ nếu cần.] Nếu $\mathtt{COLOR}(w) \ge 0$, quay lại bước B2. Ngược lại, đặt $\mathtt{COLOR}(w) \leftarrow 0$, $\mathtt{LINK}(w) \leftarrow \Lambda$, và $s \leftarrow w$.
- **B4.** [$\text{Stack} \Rightarrow u$.] Đặt $u \leftarrow s$, $s \leftarrow \mathtt{LINK}(s)$, $a \leftarrow \mathtt{ARCS}(u)$. (Chúng ta sẽ kiểm tra tất cả các đỉnh láng giềng của đỉnh đã tô màu $u$.)
- **B5.** [Xong với $u$?] Nếu $a = \Lambda$, chuyển sang B8. Ngược lại, đặt $v \leftarrow \mathtt{TIP}(a)$.
- **B6.** [Xử lý $v$.] Nếu $\mathtt{COLOR}(v) < 0$, đặt $\mathtt{COLOR}(v) \leftarrow 1 - \mathtt{COLOR}(u)$, $\mathtt{LINK}(v) \leftarrow s$, và $s \leftarrow v$. Ngược lại, nếu $\mathtt{COLOR}(v) = \mathtt{COLOR}(u)$, kết thúc không thành công.
- **B7.** [Lặp trên $a$.] Đặt $a \leftarrow \mathtt{NEXT}(a)$ và quay lại B5.
- **B8.** [Ngăn xếp khác rỗng?] Nếu $s \ne \Lambda$, quay lại B4. Ngược lại, quay lại B2. $\blacksquare$

Thuật toán này là một biến thể của một thủ tục duyệt đồ thị tổng quát được gọi là "tìm kiếm theo chiều sâu" (depth-first search), thứ mà chúng ta sẽ nghiên cứu chi tiết trong Mục 7.4.1. Thời gian chạy của nó là $O(m + n)$ khi có $m$ cung và $n$ đỉnh (xem bài tập 70); do đó nó rất thích hợp cho trường hợp phổ biến của các đồ thị thưa. Với những thay đổi nhỏ, chúng ta có thể làm cho nó xuất ra một chu trình độ dài lẻ bất cứ khi nào nó kết thúc không thành công, qua đó chứng minh tính bất khả thi của việc tô 2 màu (xem bài tập 72).

**Các ví dụ về đồ thị.** Stanford GraphBase bao gồm một thư viện hơn ba tá các thủ tục sinh (generator routines), có khả năng tạo ra vô số các đồ thị và đồ thị có hướng đa dạng để sử dụng trong các thử nghiệm. Chúng ta đã thảo luận về *words*; bây giờ hãy nhìn vào một vài thủ tục khác, nhằm có được cảm nhận về một số khả năng.

- $\textit{roget}(1022, 0, 0, 0)$ là một đồ thị có hướng với 1022 đỉnh và 5075 cung. Các đỉnh biểu diễn các phạm trù từ ngữ hoặc khái niệm mà P. M. Roget và J. L. Roget đã đưa vào cuốn từ điển đồng nghĩa *Thesaurus* nổi tiếng thế kỷ 19 của họ (London: Longmans, Green, 1879). Các cung là các tham chiếu chéo giữa các phạm trù, như được tìm thấy trong cuốn sách đó. Chẳng hạn, các cung điển hình là $\mathtt{water} \longrightarrow \mathtt{moisture}$ (nước $\longrightarrow$ độ ẩm), $\mathtt{discovery} \longrightarrow \mathtt{truth}$ (khám phá $\longrightarrow$ sự thật), $\mathtt{preparation} \longrightarrow \mathtt{learning}$ (chuẩn bị $\longrightarrow$ học tập), $\mathtt{vulgarity} \longrightarrow \mathtt{ugliness}$ (thô tục $\longrightarrow$ xấu xí), $\mathtt{wit} \longrightarrow \mathtt{amusement}$ (hóm hỉnh $\longrightarrow$ giải trí).
- $\textit{book}(\mathtt{"jean"}, 80, 0, 1, 356, 0, 0, 0)$ là một đồ thị với 80 đỉnh và 254 cạnh. Các đỉnh biểu diễn các nhân vật trong tiểu thuyết *Những người khốn khổ* (*Les Misérables*) của Victor Hugo; các cạnh kết nối những nhân vật chạm trán nhau trong cuốn tiểu thuyết đó. Các cạnh điển hình là $\mathtt{Fantine} \relbar \mathtt{Javert}$, $\mathtt{Cosette} \relbar \mathtt{Th\acute{e}nardier}$.
- $\textit{bi\_book}(\mathtt{"jean"}, 80, 0, 1, 356, 0, 0, 0)$ là một đồ thị hai phía với $80 + 356$ đỉnh và 727 cạnh. Các đỉnh biểu diễn các nhân vật hoặc các chương trong *Les Misérables*; các cạnh kết nối các nhân vật với các chương mà họ xuất hiện (chẳng hạn, $\mathtt{Napoleon} \relbar \mathtt{2.1.8}$, $\mathtt{Marius} \relbar \mathtt{4.14.4}$).

<!-- [Vol. 4A | Book Page 24 | PDF Page 41] -->
<a id="page-24"></a>

- $\textit{plane\_miles}(128, 0, 0, 0, 1, 0, 0)$ là một đồ thị phẳng với 129 đỉnh và 381 cạnh. Các đỉnh biểu diễn 128 thành phố ở Hoa Kỳ hoặc Canada, cộng thêm một đỉnh đặc biệt $\mathtt{INF}$ cho "điểm ở vô cực". Các cạnh định nghĩa cái gọi là *phép tam giác phân Delaunay* (Delaunay triangulation) của các thành phố đó, dựa trên vĩ độ và kinh độ trong một mặt phẳng; điều này có nghĩa là $u \relbar v$ khi và chỉ khi có một đường tròn đi qua $u$ và $v$ mà không bao quanh bất kỳ đỉnh nào khác. Các cạnh cũng chạy giữa $\mathtt{INF}$ và tất cả các đỉnh nằm trên bao lồi (convex hull) của tất cả các vị trí thành phố. Các cạnh điển hình là $\mathtt{Seattle, WA} \relbar \mathtt{Vancouver, BC} \relbar \mathtt{INF}$; $\mathtt{Toronto, ON} \relbar \mathtt{Rochester, NY}$.
- $\textit{plane\_lisa}(360, 250, 15, 0, 360, 0, 250, 0, 0, 2295000)$ là một đồ thị phẳng có 3027 đỉnh và 5967 cạnh. Nó thu được bằng cách bắt đầu với một bức ảnh số hóa của bức họa *Mona Lisa* của Leonardo da Vinci, có 360 hàng và 250 cột điểm ảnh (pixel), sau đó làm tròn cường độ điểm ảnh thành 16 mức độ xám từ 0 (đen) đến 15 (trắng). 3027 miền liên thông theo kiểu quân xe (rookwise connected regions) có độ sáng không đổi thu được sau đó được coi là các đỉnh láng giềng khi chúng có chung một đường biên điểm ảnh. (Xem Hình 4.)

![Hình 4. Một bản dựng kỹ thuật số của bức Mona Lisa, cùng một chi tiết phóng cận (nhìn đẹp nhất từ xa).](../../assets/vol4a/fig_07_04_mona_lisa.png)

**Hình 4.** Một bản dựng kỹ thuật số của bức *Mona Lisa*, cùng một chi tiết phóng cận (nhìn đẹp nhất từ xa).

- $\textit{bi\_lisa}(360, 250, 0, 360, 0, 250, 8192, 0)$ là một đồ thị hai phía với $360 + 250 = 610$ đỉnh và 40923 cạnh. Đây là một biến tấu khác dựa trên bức tranh nổi tiếng của Leonardo, lần này liên kết các hàng và các cột tại những nơi có mức độ sáng ít nhất bằng $1/8$. Ví dụ, cạnh $\mathtt{r102} \relbar \mathtt{c113}$ xuất hiện ngay chính giữa "nụ cười" của nàng Lisa.
- $\textit{raman}(31, 23, 3, 1)$ là một đồ thị có bản chất khá khác biệt so với các đồ thị SGB trong những ví dụ trước. Thay vì gắn liền với ngôn ngữ, văn học, hay các sản phẩm khác của văn hóa nhân loại, nó là cái gọi là "đồ thị giãn nở Ramanujan" (Ramanujan expander graph), dựa trên các nguyên lý toán học nghiêm ngặt. Mỗi đỉnh trong số $(23^3 - 23)/2 = 6072$ đỉnh của nó có bậc 32; do đó nó có 97152 cạnh. Các đỉnh tương ứng với các lớp tương đương của các ma trận $2 \times 2$ không suy biến theo modulo 23; một cạnh điển hình là $\mathtt{(2,7;1,1)} \relbar \mathtt{(4,6;1,3)}$. Các đồ thị Ramanujan quan trọng chủ yếu bởi vì chúng có chu vi cao bất thường và đường kính thấp so với kích thước và bậc của chúng. Đồ thị này có chu vi bằng 4 và đường kính bằng 4.

<!-- [Vol. 4A | Book Page 25 | PDF Page 42] -->
<a id="page-25"></a>

- $\textit{raman}(5, 37, 4, 1)$, tương tự, là một đồ thị chính quy bậc 6 với 50616 đỉnh và 151848 cạnh. Nó có chu vi bằng 10, đường kính bằng 10, và tình cờ cũng là đồ thị hai phía.
- $\textit{random\_graph}(1000, 5000, 0, 0, 0, 0, 0, 0, 0, s)$ là một đồ thị với 1000 đỉnh, 5000 cạnh, và hạt giống $s$. Nó "tiến hóa" bằng cách bắt đầu mà không có cạnh nào, sau đó lặp đi lặp lại việc chọn các chỉ số đỉnh giả ngẫu nhiên $0 \le u, v < 1000$ và thêm cạnh $u \relbar v$, trừ khi $u = v$ hoặc cạnh đó đã hiện diện rồi. Khi $s = 0$, tất cả các đỉnh đều thuộc về một thành phần khổng lồ cấp 999, ngoại trừ đỉnh cô lập 908.
- $\textit{random\_graph}(1000, 5000, 0, 0, 1, 0, 0, 0, 0, 0)$ là một đồ thị có hướng với 1000 đỉnh và 5000 cung, thu được thông qua một kiểu tiến hóa tương tự. (Trên thực tế, mỗi cung của nó tình cờ cũng là một phần của $\textit{random\_graph}(1000, 5000, 0, 0, 0, 0, 0, 0, 0, 0)$.)
- $\textit{subsets}(5, 1, -10, 0, 0, 0, {}^\#\mathtt{1}, 0)$ là một đồ thị với $\binom{11}{5} = 462$ đỉnh, mỗi đỉnh ứng với một tập con năm phần tử của $\{0, 1, \dots, 10\}$. Hai đỉnh kề nhau bất cứ khi nào các tập con tương ứng rời nhau; do đó, đồ thị là chính quy bậc 6, và nó có 1386 cạnh. Chúng ta có thể coi nó là một sự tổng quát hóa của đồ thị Petersen, vốn có $\textit{subsets}(2, 1, -4, 0, 0, 0, {}^\#\mathtt{1}, 0)$ là một trong các tên SGB của nó.
- $\textit{subsets}(5, 1, -10, 0, 0, 0, {}^\#\mathtt{10}, 0)$ có cùng 462 đỉnh đó, nhưng bây giờ chúng kề nhau nếu các tập con tương ứng có bốn phần tử chung. Đồ thị này là chính quy bậc 30, và nó có 6930 cạnh.
- $\textit{parts}(30, 10, 30, 0)$ là một đồ thị SGB khác có nền tảng toán học. Nó có 3590 đỉnh, mỗi đỉnh ứng với một phân hoạch của 30 thành tối đa 10 phần. Hai phân hoạch kề nhau khi một phân hoạch thu được bằng cách chia nhỏ một phần của phân hoạch kia; quy tắc này định nghĩa 31377 cạnh. Đồ thị có hướng $\textit{parts}(30, 10, 30, 1)$ cũng tương tự, nhưng 31377 cung của nó hướng từ các phân hoạch ngắn hơn sang các phân hoạch dài hơn (ví dụ, $\mathtt{13+7+7+3} \longrightarrow \mathtt{7+7+7+6+3}$).
- $\textit{simplex}(10, 10, 10, 10, 10, 0, 0)$ là một đồ thị với 286 đỉnh và 1320 cạnh. Các đỉnh của nó là các nghiệm nguyên của $x_1 + x_2 + x_3 + x_4 = 10$ với $x_i \ge 0$, cụ thể là "các phân tích có thứ tự (compositions) của 10 thành bốn phần không âm"; chúng cũng có thể được xem là các tọa độ trọng tâm (barycentric coordinates) cho các điểm bên trong một tứ diện. Các cạnh, chẳng hạn như $\mathtt{3,1,4,2} \relbar \mathtt{3,0,4,3}$, kết nối các phân tích nằm gần nhau nhất có thể.
- $\textit{board}(8, 8, 0, 0, 5, 0, 0)$ và $\textit{board}(8, 8, 0, 0, -2, 0, 0)$ là các đồ thị trên 64 đỉnh mà 168 hoặc 280 cạnh của chúng tương ứng với các nước đi của quân mã hoặc quân tượng trong cờ vua.

Và vô số các ví dụ khác nữa có thể thu được bằng cách làm biến thiên các tham số cho các bộ sinh đồ thị SGB. Chẳng hạn, Hình 5 cho thấy hai biến thể đơn giản của $\textit{board}$ và $\textit{simplex}$; các quy tắc hơi bí hiểm của $\textit{board}$ được giải thích trong bài tập 75.

![Hình 5. Các mẫu đồ thị SGB liên quan đến các trò chơi bàn cờ.](../../assets/vol4a/fig_07_05_board_simplex_graphs.png)

**Hình 5.** Các mẫu đồ thị SGB liên quan đến các trò chơi bàn cờ.

<!-- [Vol. 4A | Book Page 26 | PDF Page 43] -->
<a id="page-26"></a>

**Đại số đồ thị.** Chúng ta cũng có thể thu được các đồ thị mới bằng cách thực hiện các phép toán trên các đồ thị mà chúng ta đã có. Chẳng hạn, nếu $G = (V, E)$ là một đồ thị bất kỳ, *phần bù* (complement) của nó là $\overline{G} = (V, \overline{E})$ thu được bằng cách đặt

$$u \relbar v \text{ trong } \overline{G} \qquad\Longleftrightarrow\qquad u \ne v \text{ và } u \not\relbar v \text{ trong } G. \tag{35}$$

Như vậy, các cặp không phải cạnh trở thành cạnh, và ngược lại. Lưu ý rằng $\overline{\overline{G}} = G$, và rằng $\overline{K_n}$ không có cạnh nào. Các ma trận kề tương ứng $A$ và $\overline{A}$ thỏa mãn

$$A + \overline{A} \;=\; J - I; \tag{36}$$

ở đây $J$ là ma trận gồm toàn các số $1$, và $I$ là ma trận đơn vị, vì vậy $J$ và $J - I$ lần lượt là các ma trận kề của $J_n$ và $K_n$ khi $G$ có cấp $n$.

Hơn nữa, mọi đồ thị $G = (V, E)$ đều dẫn đến một *đồ thị đường* hay *đồ thị cạnh* (line graph) $L(G)$, có các đỉnh là các cạnh $E$; hai cạnh là kề nhau trong $L(G)$ nếu chúng có một đỉnh chung. Do đó, ví dụ, đồ thị cạnh $L(K_n)$ có $\binom{n}{2}$ đỉnh, và nó là chính quy bậc $2n - 4$ khi $n \ge 2$ (xem bài tập 82). Một đồ thị được gọi là *tô màu cạnh được bằng $k$ màu* ($k$-edge-colorable) khi đồ thị cạnh của nó tô màu được bằng $k$ màu.

Cho hai đồ thị $G = (U, E)$ và $H = (V, F)$, *hợp* (union) của chúng $G \cup H$ là đồ thị $(U \cup V, E \cup F)$ thu được bằng cách gộp các đỉnh và các cạnh lại. Chẳng hạn, giả sử $G$ và $H$ là các đồ thị nước đi của quân xe và quân tượng trong cờ vua; khi đó $G \cup H$ là đồ thị các nước đi của quân hậu, và tên SGB chính thức của nó là

$$\textit{gunion}\bigl(\textit{board}(8, 8, 0, 0, -1, 0, 0),\, \textit{board}(8, 8, 0, 0, -2, 0, 0),\, 0,\, 0\bigr). \tag{37}$$

Trong trường hợp đặc biệt khi các tập đỉnh $U$ và $V$ rời nhau, hợp $G \cup H$ không đòi hỏi các đỉnh phải được đồng nhất theo bất kỳ cách nhất quán nào để tương quan chéo; chúng ta nhận được một sơ đồ cho $G \cup H$ bằng cách đơn giản là vẽ một sơ đồ của $G$ bên cạnh một sơ đồ của $H$. Trường hợp đặc biệt này được gọi là "sự đặt cạnh nhau" (juxtaposition) hay *tổng trực tiếp* (direct sum) của $G$ và $H$, và chúng ta sẽ ký hiệu nó là $G \oplus H$. Chẳng hạn, dễ thấy rằng

$$K_m \oplus K_n \;\cong\; \overline{K_{m,n}}\,, \tag{38}$$

và rằng mọi đồ thị đều là tổng trực tiếp của các thành phần liên thông của nó.

Phương trình (38) là một trường hợp đặc biệt của công thức tổng quát

$$K_{n_1} \oplus K_{n_2} \oplus \dots \oplus K_{n_k} \;\cong\; \overline{K_{n_1, n_2, \dots, n_k}}\,, \tag{39}$$

vốn đúng cho các đồ thị $k$-phân đầy đủ bất cứ khi nào $k \ge 2$. Nhưng (39) lại sai khi $k = 1$, bởi vì một sự thật gây tai tiếng: Ký hiệu lý thuyết đồ thị tiêu chuẩn cho các đồ thị đầy đủ là không nhất quán! Thật vậy, $K_{m,n}$ biểu thị một đồ thị 2-phân đầy đủ, nhưng $K_n$ lại *không* biểu thị một đồ thị 1-phân đầy đủ. Bằng cách nào đó các nhà lý thuyết đồ thị đã có thể chung sống với sự bất thường này suốt nhiều thập kỷ mà không phát điên.

Một cách quan trọng khác để kết hợp các đồ thị rời nhau $G$ và $H$ là tạo thành *tổng nối* (join) của chúng, $G \relbar H$, bao gồm $G \oplus H$ cùng với tất cả các cạnh $u \relbar v$ với $u \in U$ và $v \in V$. [Xem A. A. Zykov, *Mat. Sbornik* **24** (1949), 163–188, §I.3.] Và nếu $G$ và $H$ là các *đồ thị có hướng* rời nhau, *tổng nối có hướng* (directed join) của chúng $G \longrightarrow H$ cũng tương tự, nhưng nó bổ sung vào $G \oplus H$ bằng cách chỉ thêm các cung một chiều $u \longrightarrow v$ từ $U$ sang $V$.

<!-- [Vol. 4A | Book Page 27 | PDF Page 44] -->
<a id="page-27"></a>

Tổng trực tiếp của hai ma trận $A$ và $B$ thu được bằng cách đặt $B$ theo đường chéo ở phía dưới và bên phải của $A$:

$$A \oplus B \;=\; \begin{pmatrix} A & O \\ O & B \end{pmatrix}, \tag{40}$$

trong đó mỗi $O$ trong ví dụ này là một ma trận gồm toàn các số không, với số lượng hàng và cột thích hợp để làm cho mọi thứ thẳng hàng một cách chính xác. Ký hiệu $G \oplus H$ của chúng ta cho tổng trực tiếp của các đồ thị rất dễ nhớ bởi vì ma trận kề cho $G \oplus H$ chính xác là tổng trực tiếp của các ma trận kề tương ứng $A$ và $B$ cho $G$ và $H$. Tương tự, các ma trận kề cho $G \relbar H$, $G \longrightarrow H$, và $G \longleftarrow H$ lần lượt là

$$A \relbar B = \begin{pmatrix} A & J \\ J & B \end{pmatrix}, \qquad A \longrightarrow B = \begin{pmatrix} A & J \\ O & B \end{pmatrix}, \qquad A \longleftarrow B = \begin{pmatrix} A & O \\ J & B \end{pmatrix}, \tag{41}$$

trong đó $J$ là một ma trận gồm toàn các số $1$ như trong (36). Các phép toán này có tính kết hợp, và có liên hệ với nhau qua phép lấy phần bù:

$$\begin{align}
A \oplus (B \oplus C) &= (A \oplus B) \oplus C, & A \relbar (B \relbar C) &= (A \relbar B) \relbar C; \tag{42} \\
A \longrightarrow (B \longrightarrow C) &= (A \longrightarrow B) \longrightarrow C, & A \longleftarrow (B \longleftarrow C) &= (A \longleftarrow B) \longleftarrow C; \tag{43} \\
\overline{A \oplus B} &= \overline{A} \relbar \overline{B}, & \overline{A \relbar B} &= \overline{A} \oplus \overline{B}; \tag{44} \\
\overline{A \longrightarrow B} &= \overline{A} \longleftarrow \overline{B}, & \overline{A \longleftarrow B} &= \overline{A} \longrightarrow \overline{B}; \tag{45} \\
\multicolumn{4}{c}{(A \oplus B) + (A \relbar B) \;=\; (A \longrightarrow B) + (A \longleftarrow B).} \tag{46}
\end{align}$$

Lưu ý rằng, bằng cách kết hợp (39) với (42) và (44), chúng ta có

$$K_{n_1, n_2, \dots, n_k} \;=\; \overline{K_{n_1}} \relbar \overline{K_{n_2}} \relbar \dots \relbar \overline{K_{n_k}} \tag{47}$$

khi $k \ge 2$. Cũng vậy,

$$K_n = K_1 \relbar K_1 \relbar \dots \relbar K_1 \quad \text{và} \quad K_n^{\to} = K_1 \longrightarrow K_1 \longrightarrow \dots \longrightarrow K_1\,, \tag{48}$$

với $n$ bản sao của $K_1$, cho thấy rằng $K_n = K_{1, 1, \dots, 1}$ là một đồ thị $n$-phân đầy đủ.

Các tổng trực tiếp và tổng nối là tương tự với phép cộng, bởi vì chúng ta có $\overline{K_m} \oplus \overline{K_n} = \overline{K_{m+n}}$ và $K_m \relbar K_n = K_{m+n}$. Chúng ta cũng có thể kết hợp các đồ thị bằng các phép toán đại số tương tự với phép nhân. Chẳng hạn, phép toán *tích Descartes* (Cartesian product) tạo thành một đồ thị $G \mathbin{\square} H$ cấp $mn$ từ một đồ thị $G = (U, E)$ cấp $m$ và một đồ thị $H = (V, F)$ cấp $n$. Các đỉnh của $G \mathbin{\square} H$ là các cặp có thứ tự $(u, v)$, trong đó $u \in U$ và $v \in V$; các cạnh là $(u, v) \relbar (u', v)$ khi $u \relbar u'$ trong $G$, cùng với $(u, v) \relbar (u, v')$ khi $v \relbar v'$ trong $H$. Nói cách khác, $G \mathbin{\square} H$ được tạo thành bằng cách thay thế mỗi đỉnh của $G$ bằng một bản sao của $H$, và thay thế mỗi cạnh của $G$ bằng các cạnh nối giữa các đỉnh tương ứng của các bản sao thích hợp:

![Tích Descartes của hai đồ thị](../../assets/vol4a/eq_07_0_49_cartesian_product.png)

$$\tag{49}$$

<!-- [Vol. 4A | Book Page 28 | PDF Page 45] -->
<a id="page-28"></a>

Như thường lệ, các trường hợp đặc biệt đơn giản nhất của phép kiến tạo tổng quát này hóa ra lại đặc biệt quan trọng trong thực tế. Khi cả $G$ và $H$ đều là các đường đi hoặc chu trình, chúng ta nhận được "các đồ thị giấy kẻ ô vuông", cụ thể là *lưới* (grid) $m \times n$ $P_m \mathbin{\square} P_n$, *hình trụ* (cylinder) $m \times n$ $P_m \mathbin{\square} C_n$, và *hình xuyến* (torus) $m \times n$ $C_m \mathbin{\square} C_n$, được minh họa dưới đây cho $m = 3$ và $n = 4$:

![Các đồ thị lưới, hình trụ, và hình xuyến](../../assets/vol4a/eq_07_0_50_grid_cylinder_torus.png)

$$\tag{50}$$

Bốn cách đáng chú ý khác để định nghĩa tích của các đồ thị cũng đã chứng tỏ là hữu ích. Trong mỗi trường hợp, các đỉnh của đồ thị tích là các cặp có thứ tự $(u, v)$.

- *Tích trực tiếp* (direct product) $G \otimes H$, còn được gọi là "hội" (conjunction) của $G$ và $H$, hoặc "tích phạm trù" (categorical product) của chúng, có $(u, v) \relbar (u', v')$ khi $u \relbar u'$ trong $G$ và $v \relbar v'$ trong $H$.
- *Tích mạnh* (strong product) $G \boxtimes H$ kết hợp các cạnh của $G \mathbin{\square} H$ với các cạnh của $G \otimes H$.
- *Tích lẻ* (odd product) $G \mathbin{\triangle} H$ có $(u, v) \relbar (u', v')$ khi chúng ta có hoặc $u \relbar u'$ trong $G$ hoặc $v \relbar v'$ trong $H$, nhưng không xảy ra đồng thời cả hai.
- *Tích từ điển* (lexicographic product) $G \circ H$, còn được gọi là "hợp thành" (composition) của $G$ và $H$, có $(u, v) \relbar (u', v')$ khi $u \relbar u'$ trong $G$, và $(u, v) \relbar (u, v')$ khi $v \relbar v'$ trong $H$.

Cả năm phép toán này đều mở rộng một cách tự nhiên sang tích của $k \ge 2$ đồ thị $G_1 = (V_1, E_1)$, $\dots$, $G_k = (V_k, E_k)$, có các đỉnh là các bộ $k$ có thứ tự $(v_1, \dots, v_k)$ với $v_j \in V_j$ cho $1 \le j \le k$. Chẳng hạn, khi $k = 3$, các tích Descartes $G_1 \mathbin{\square} (G_2 \mathbin{\square} G_3)$ và $(G_1 \mathbin{\square} G_2) \mathbin{\square} G_3$ là đẳng cấu, nếu chúng ta coi các đỉnh phức hợp $(v_1, (v_2, v_3))$ và $((v_1, v_2), v_3)$ là giống như $(v_1, v_2, v_3)$. Do đó chúng ta có thể viết tích Descartes này mà không cần dấu ngoặc đơn, dưới dạng $G_1 \mathbin{\square} G_2 \mathbin{\square} G_3$. Ví dụ quan trọng nhất của một tích Descartes có $k$ nhân tử là khối siêu lập phương $k$ chiều ($k$-cube),

$$P_2 \mathbin{\square} P_2 \mathbin{\square} \dots \mathbin{\square} P_2; \tag{51}$$

$2^k$ đỉnh $(v_1, \dots, v_k)$ của nó kề nhau khi khoảng cách Hamming của chúng bằng 1.

Tổng quát, giả sử $v = (v_1, \dots, v_k)$ và $v' = (v'_1, \dots, v'_k)$ là các bộ $k$ đỉnh, trong đó chúng ta có $v_j \relbar v'_j$ trong $G_j$ tại đúng $a$ chỉ số $j$, và $v_j = v'_j$ tại đúng $b$ chỉ số. Khi đó chúng ta có:

- $v \relbar v'$ trong $G_1 \mathbin{\square} \dots \mathbin{\square} G_k$ khi và chỉ khi $a = 1$ và $b = k - 1$;
- $v \relbar v'$ trong $G_1 \otimes \dots \otimes G_k$ khi và chỉ khi $a = k$ và $b = 0$;
- $v \relbar v'$ trong $G_1 \boxtimes \dots \boxtimes G_k$ khi và chỉ khi $a + b = k$ và $a > 0$;
- $v \relbar v'$ trong $G_1 \mathbin{\triangle} \dots \mathbin{\triangle} G_k$ khi và chỉ khi $a$ là số lẻ.

Tích từ điển hơi khác một chút, bởi vì nó không có tính giao hoán; trong $G_1 \circ \dots \circ G_k$ chúng ta có $v \relbar v'$ với $v \ne v'$ khi và chỉ khi $v_j \relbar v'_j$, trong đó $j$ là chỉ số nhỏ nhất mà $v_j \ne v'_j$.

Các bài tập 91–102 khám phá một số tính chất cơ bản của các tích đồ thị. Xem thêm cuốn sách *Product Graphs* của Wilfried Imrich và Sandi Klavžar (2000), trong đó chứa phần giới thiệu toàn diện về lý thuyết tổng quát, bao gồm cả các thuật toán phân tích nhân tử một đồ thị cho trước thành các đồ thị con "nguyên tố" (prime subgraphs).

<!-- [Vol. 4A | Book Page 29 | PDF Page 46] -->
<a id="page-29"></a>

**\*Các dãy bậc đồ thị hóa được (Graphical degree sequences).** Một dãy $d_1 d_2 \dots d_n$ gồm các số nguyên không âm được gọi là *đồ thị hóa được* hay *khả đồ thị* (graphical) nếu có ít nhất một đồ thị trên các đỉnh $\{1, 2, \dots, n\}$ sao cho đỉnh $k$ có bậc $d_k$. Chúng ta có thể giả sử rằng $d_1 \ge d_2 \ge \dots \ge d_n$. Rõ ràng $d_1 < n$ trong bất kỳ đồ thị nào như vậy; và tổng $m = d_1 + d_2 + \dots + d_n$ của bất kỳ dãy đồ thị hóa được nào cũng luôn là số chẵn, bởi vì nó bằng hai lần số lượng cạnh. Hơn nữa, dễ thấy rằng dãy $3311$ không phải là dãy đồ thị hóa được; do đó các dãy đồ thị hóa được còn phải thỏa mãn thêm những điều kiện bổ sung. Chúng là gì?

Một cách đơn giản để quyết định xem một dãy cho trước $d_1 d_2 \dots d_n$ có đồ thị hóa được hay không, và để kiến tạo một đồ thị như vậy nếu nó tồn tại, đã được khám phá bởi V. Havel [*Časopis pro Pěstování Matematiky* **80** (1955), 477–479]. Chúng ta bắt đầu với một bảng hình bậc thang (tableau) rỗng, có $d_k$ ô ở hàng $k$; các ô này biểu diễn "các khe trống" mà chúng ta sẽ đặt các đỉnh láng giềng của đỉnh $k$ vào đó trong đồ thị được kiến tạo. Gọi $c_j$ là số lượng ô trong cột $j$; do đó $c_1 \ge c_2 \ge \dots$, và khi $1 \le k \le n$ chúng ta có $c_j \ge k$ khi và chỉ khi $d_k \ge j$. Chẳng hạn, giả sử $n = 8$ và $d_1 \dots d_8 = 55544322$; khi đó

$$\begin{array}{r|c|c|c|c|c|}
\cline{2-6}
1 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \cline{2-6}
2 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \cline{2-6}
3 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \cline{2-6}
4 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{1}{c}{} \\ \cline{2-5}
5 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{1}{c}{} \\ \cline{2-5}
6 & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{2}{c}{} \\ \cline{2-4}
7 & \phantom{0} & \phantom{0} & \multicolumn{3}{c}{} \\ \cline{2-3}
8 & \phantom{0} & \phantom{0} & \multicolumn{3}{c}{} \\ \cline{2-3}
\end{array} \tag{52}$$

là bảng ban đầu, và chúng ta có $c_1 \dots c_5 = 88653$. Ý tưởng của Havel là ghép cặp đỉnh $n$ với $d_n$ đỉnh có bậc cao nhất. Trong trường hợp này, ví dụ, chúng ta tạo hai cạnh $8 \relbar 3$ và $8 \relbar 2$, và bảng mang hình thức sau đây:

$$\begin{array}{r|c|c|c|c|c|}
\cline{2-6}
1 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \cline{2-6}
2 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & 8 \\ \cline{2-6}
3 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & 8 \\ \cline{2-6}
4 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{1}{c}{} \\ \cline{2-5}
5 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{1}{c}{.} \\ \cline{2-5}
6 & \phantom{0} & \phantom{0} & \phantom{0} & \multicolumn{2}{c}{} \\ \cline{2-4}
7 & \phantom{0} & \phantom{0} & \multicolumn{3}{c}{} \\ \cline{2-3}
8 & 2 & 3 & \multicolumn{3}{c}{} \\ \cline{2-3}
\end{array} \tag{53}$$

(Chúng ta không muốn $8 \relbar 1$, bởi vì các ô trống cần tiếp tục tạo thành một hình dạng bảng bậc thang; các ô của mỗi cột phải được điền từ dưới lên trên.) Tiếp theo chúng ta đặt $n \leftarrow 7$ và tạo thêm hai cạnh nữa, $7 \relbar 1$ và $7 \relbar 5$. Và sau đó là thêm ba cạnh nữa, $6 \relbar 4$, $6 \relbar 3$, $6 \relbar 2$, làm cho bảng đầy gần một nửa:

$$\begin{array}{r|c|c|c|c|c|}
\cline{2-6}
1 & \phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} & 7 \\ \cline{2-6}
2 & \phantom{0} & \phantom{0} & \phantom{0} & 6 & 8 \\ \cline{2-6}
3 & \phantom{0} & \phantom{0} & \phantom{0} & 6 & 8 \\ \cline{2-6}
4 & \phantom{0} & \phantom{0} & \phantom{0} & 6 & \multicolumn{1}{c}{} \\ \cline{2-5}
5 & \phantom{0} & \phantom{0} & \phantom{0} & 7 & \multicolumn{1}{c}{.} \\ \cline{2-5}
6 & 2 & 3 & 4 & \multicolumn{2}{c}{} \\ \cline{2-4}
7 & 5 & 1 & \multicolumn{3}{c}{} \\ \cline{2-3}
8 & 2 & 3 & \multicolumn{3}{c}{} \\ \cline{2-3}
\end{array} \tag{54}$$

<!-- [Vol. 4A | Book Page 30 | PDF Page 47] -->
<a id="page-30"></a>

Chúng ta đã quy bài toán về việc tìm một đồ thị có dãy bậc $d_1 \dots d_5 = 43333$; tại thời điểm này chúng ta cũng có $c_1 \dots c_4 = 5551$. Độc giả được khuyến khích tự điền vào các ô trống còn lại, trước khi xem đáp án trong bài tập 103.

**Thuật toán H** (*Bộ sinh đồ thị cho các bậc được chỉ định*). Cho $d_1 \ge \dots \ge d_n \ge d_{n+1} = 0$, thuật toán này tạo ra các cạnh giữa các đỉnh $\{1, \dots, n\}$ theo một cách sao cho có đúng $d_k$ cạnh chạm tới đỉnh $k$, với $1 \le k \le n$, trừ khi dãy $d_1 \dots d_n$ không đồ thị hóa được. Một mảng $c_1 \dots c_{d_1}$ được sử dụng làm bộ nhớ phụ trợ.

- **H1.** [Thiết lập các giá trị $c$.] Bắt đầu với $k \leftarrow d_1$ và $j \leftarrow 0$. Sau đó trong khi $k > 0$ thực hiện các thao tác sau: Đặt $j \leftarrow j + 1$; trong khi $k > d_{j+1}$, đặt $c_k \leftarrow j$ và $k \leftarrow k - 1$. Kết thúc thành công nếu $j = 0$ (tất cả các $d$ đều bằng không).
- **H2.** [Tìm $n$.] Đặt $n \leftarrow c_1$. Kết thúc thành công nếu $n = 0$; kết thúc không thành công nếu $d_1 \ge n > 0$.
- **H3.** [Bắt đầu vòng lặp trên $j$.] Đặt $i \leftarrow 1$, $t \leftarrow d_1$, $r \leftarrow c_t$, và $j \leftarrow d_n$.
- **H4.** [Sinh một cạnh mới.] Đặt $c_j \leftarrow c_j - 1$ và $m \leftarrow c_t$. Tạo cạnh $n \relbar m$, và đặt $d_m \leftarrow d_m - 1$, $c_t \leftarrow m - 1$, $j \leftarrow j - 1$. Nếu $j = 0$, quay lại bước H2. Ngược lại, nếu $m = i$, đặt $i \leftarrow r + 1$, $t \leftarrow d_i$, và $r \leftarrow c_t$ (xem bài tập 104); lặp lại bước H4. $\blacksquare$

Khi Thuật toán H thành công, nó chắc chắn đã kiến tạo được một đồ thị với các bậc mong muốn. Nhưng khi nó thất bại, làm sao chúng ta có thể chắc chắn rằng nhiệm vụ của nó là bất khả thi? Sự kiện then chốt dựa trên một khái niệm quan trọng gọi là "sự trội hóa" (majorization): Nếu $d_1 \dots d_n$ và $d'_1 \dots d'_n$ là hai phân hoạch của cùng một số nguyên (tức là, nếu $d_1 \ge \dots \ge d_n$ và $d'_1 \ge \dots \ge d'_n$ và $d_1 + \dots + d_n = d'_1 + \dots + d'_n$), chúng ta nói rằng $d_1 \dots d_n$ *trội hơn* (majorizes) $d'_1 \dots d'_n$ nếu $d_1 + \dots + d_k \ge d'_1 + \dots + d'_k$ với $1 \le k \le n$.

**Bổ đề M.** *Nếu $d_1 \dots d_n$ đồ thị hóa được và $d_1 \dots d_n$ trội hơn $d'_1 \dots d'_n$, thì $d'_1 \dots d'_n$ cũng đồ thị hóa được.*

*Chứng minh.* Chỉ cần chứng minh khẳng định khi $d_1 \dots d_n$ và $d'_1 \dots d'_n$ chỉ khác nhau ở đúng hai vị trí,

$$d'_k \;=\; d_k - [k = i] + [k = j] \qquad \text{trong đó } i < j, \tag{55}$$

bởi vì bất kỳ dãy nào bị trội bởi $d_1 \dots d_n$ đều có thể thu được bằng cách lặp đi lặp lại việc thực hiện các bước trội hóa nhỏ (mini-majorizations) như thế này. (Bài tập 7.2.1.4–55 thảo luận chi tiết về sự trội hóa.)

Điều kiện (55) kéo theo rằng $d_i > d'_i \ge d'_{i+1} \ge d'_j > d_j$. Vì vậy bất kỳ đồ thị nào có dãy bậc $d_1 \dots d_n$ đều chứa một đỉnh $v$ sao cho $v \relbar i$ và $v \not\relbar j$. Việc xóa cạnh $v \relbar i$ và thêm cạnh $v \relbar j$ mang lại một đồ thị có dãy bậc $d'_1 \dots d'_n$, đúng như mong muốn. $\blacksquare$

**Hệ quả H.** *Thuật toán H thành công bất cứ khi nào $d_1 \dots d_n$ đồ thị hóa được.*

*Chứng minh.* Chúng ta có thể giả sử rằng $n > 1$. Giả sử $G$ là một đồ thị bất kỳ trên $\{1, \dots, n\}$ có dãy bậc $d_1 \dots d_n$, và gọi $G'$ là đồ thị con cảm sinh bởi $\{1, \dots, n - 1\}$; nói cách khác, thu được $G'$ bằng cách loại bỏ đỉnh $n$ và $d_n$ cạnh mà nó chạm tới. Dãy bậc $d'_1 \dots d'_{n-1}$ của $G'$ thu được từ $d_1 \dots d_{n-1}$ bằng cách giảm một số lượng $d_n$ phần tử nào đó đi 1 và sắp xếp chúng theo thứ tự không tăng. Theo

<!-- [Vol. 4A | Book Page 31 | PDF Page 48] -->
<a id="page-31"></a>

định nghĩa, $d'_1 \dots d'_{n-1}$ đồ thị hóa được. Dãy bậc mới $d''_1 \dots d''_{n-1}$ được tạo ra bởi chiến lược của các bước H3 và H4 được thiết kế để bị trội bởi mọi dãy $d'_1 \dots d'_{n-1}$ như vậy, bởi vì nó giảm $d_n$ phần tử lớn nhất có thể đi 1. Do đó dãy $d''_1 \dots d''_{n-1}$ mới cũng đồ thị hóa được. Thuật toán H, vốn đặt $d_1 \dots d_{n-1} \leftarrow d''_1 \dots d''_{n-1}$, vì thế sẽ thành công theo quy nạp trên $n$. $\blacksquare$

Thời gian chạy của Thuật toán H tỷ lệ xấp xỉ với số lượng cạnh được sinh ra, vốn có thể cỡ $n^2$. Bài tập 105 trình bày một phương pháp nhanh hơn, quyết định trong $O(n)$ bước xem một dãy cho trước $d_1 \dots d_n$ có đồ thị hóa được hay không (mà không cần kiến tạo bất kỳ đồ thị nào).

**Vượt ra ngoài đồ thị.** Khi các đỉnh và/hoặc các cung của một đồ thị hoặc đồ thị có hướng được trang trí thêm dữ liệu bổ sung, chúng ta gọi nó là một *mạng* (network). Chẳng hạn, mỗi đỉnh của $\textit{words}(5757, 0, 0, 0)$ có một thứ hạng đi kèm, tương ứng với mức độ phổ biến của từ năm chữ cái tương ứng. Mỗi đỉnh của $\textit{plane\_lisa}(360, 250, 15, 0, 360, 0, 250, 0, 0, 2295000)$ có một mật độ điểm ảnh đi kèm, nằm giữa 0 và 15. Mỗi cung của $\textit{board}(8, 8, 0, 0, -2, 0, 0)$ có một độ dài đi kèm, phản ánh khoảng cách di chuyển của một quân cờ trên bàn cờ: Nước đi của một quân tượng từ góc này sang góc kia có độ dài bằng 7. Stanford GraphBase bao gồm một số bộ sinh khác chưa được nhắc đến ở trên, bởi vì chúng chủ yếu được dùng để sinh các mạng thú vị, hơn là để sinh các đồ thị có cấu trúc thú vị:

- $\textit{miles}(128, 0, 0, 0, 0, 127, 0)$ là một mạng với 128 đỉnh, tương ứng với cùng các thành phố Bắc Mỹ như đồ thị $\textit{plane\_miles}$ được mô tả trước đó. Nhưng $\textit{miles}$, không giống như $\textit{plane\_miles}$, là một đồ thị đầy đủ với $\binom{128}{2}$ cạnh. Mỗi cạnh có một độ dài nguyên, biểu diễn khoảng cách mà một chiếc ô tô hoặc xe tải đã cần phải di chuyển vào năm 1949 khi đi từ một thành phố đã cho tới một thành phố khác. Ví dụ, `Vancouver, BC` cách `West Palm Beach, FL` 3496 dặm trong mạng $\textit{miles}$.
- $\textit{econ}(81, 0, 0, 0)$ là một mạng với 81 đỉnh và 4902 cung. Các đỉnh của nó biểu diễn các khu vực (ngành) của nền kinh tế Hoa Kỳ, và các cung của nó biểu diễn dòng tiền chảy từ khu vực này sang khu vực khác trong suốt năm 1985, được đo bằng đơn vị triệu đô la. Chẳng hạn, giá trị luồng từ $\mathtt{Apparel}$ (May mặc) tới $\mathtt{Household\ furniture}$ (Nội thất gia đình) là 44, nghĩa là ngành công nghiệp nội thất đã trả $\$44{,}000{,}000$ cho ngành công nghiệp may mặc trong năm đó. Tổng các luồng đi vào mỗi đỉnh bằng tổng các luồng đi ra. Một cung chỉ xuất hiện khi luồng khác không. Một đỉnh đặc biệt có tên là $\mathtt{Users}$ (Người dùng) nhận các luồng biểu diễn tổng cầu đối với một sản phẩm; một vài trong số các luồng người dùng cuối này mang giá trị âm, do cách thức mà hàng hóa nhập khẩu được xử lý bởi các nhà kinh tế học của chính phủ.
- $\textit{games}(120, 0, 0, 0, 0, 0, 128, 0)$ là một mạng với 120 đỉnh và 1276 cung. Các đỉnh của nó biểu diễn các đội bóng bầu dục tại các trường cao đẳng và đại học Hoa Kỳ. Các cung chạy giữa các đội đã thi đấu với nhau trong suốt mùa giải 1990 đầy sôi động, và chúng được gán nhãn bằng số điểm ghi được. Ví dụ, cung $\mathtt{Stanford} \longrightarrow \mathtt{California}$ có giá trị 27, và cung $\mathtt{California} \longrightarrow \mathtt{Stanford}$ có giá trị 25, bởi vì đội Stanford Cardinal đã đánh bại đội U. C. Berkeley Golden Bears với tỷ số 27–25 vào ngày 17 tháng 11 năm 1990.
- $\textit{risc}(16)$ là một mạng thuộc một kiểu hoàn toàn khác. Nó có 3240 đỉnh và 7878 cung, định nghĩa một *đồ thị có hướng phi chu trình* (directed acyclic graph hay "dag")—cụ thể là, một đồ thị có hướng

<!-- [Vol. 4A | Book Page 32 | PDF Page 49] -->
<a id="page-32"></a>

không chứa bất kỳ chu trình định hướng nào. Các đỉnh biểu diễn các cổng (gates) mang giá trị Boole; một cung như $\mathtt{Z45} \longrightarrow \mathtt{R0:7\char`\~}$ có nghĩa là giá trị của cổng $\mathtt{Z45}$ là một đầu vào cho cổng $\mathtt{R0:7\char`\~}$. Mỗi cổng có một mã kiểu ($\text{AND}$, $\text{OR}$, $\text{XOR}$, $\text{NOT}$, chốt (latch), hoặc đầu vào ngoài); mỗi cung có một độ dài, biểu thị một lượng trễ (delay). Mạng này chứa toàn bộ mạch logic cho một con chip RISC thu nhỏ có khả năng tuân theo các lệnh đơn giản điều khiển mười sáu thanh ghi, mỗi thanh ghi rộng 16 bit.

Chi tiết đầy đủ về tất cả các bộ sinh SGB có thể được tìm thấy trong cuốn sách *The Stanford GraphBase* của tác giả (New York: ACM Press, 1994), cùng với hàng tá chương trình ví dụ ngắn giải thích cách thao tác trên các đồ thị và mạng mà các bộ sinh tạo ra. Chẳng hạn, một chương trình có tên là $\text{LADDERS}$ chỉ ra cách tìm một đường đi ngắn nhất giữa một từ năm chữ cái này và một từ khác. Một chương trình có tên là $\text{TAKE\_RISC}$ trình diễn cách đưa một máy tính siêu nhỏ (nanocomputer) vào thử nghiệm bằng cách mô phỏng hoạt động của một mạng được xây dựng từ các cổng của $\textit{risc}(16)$.

**Siêu đồ thị (Hypergraphs).** Các đồ thị và mạng có thể vô cùng cuốn hút, nhưng dù thế nào đi nữa chúng cũng chưa phải là cái kết của câu chuyện. Rất nhiều thuật toán tổ hợp quan trọng được thiết kế để làm việc với *các siêu đồ thị* (hypergraphs), vốn tổng quát hơn đồ thị bởi vì các cạnh của chúng được phép là các tập con *tùy ý* của các đỉnh.

Ví dụ, chúng ta có thể có bảy đỉnh, được nhận diện bởi các xâu nhị phân khác không $v = a_1 a_2 a_3$, cùng với bảy cạnh, được nhận diện bởi các xâu nhị phân khác không đặt trong ngoặc vuông $e = [b_1 b_2 b_3]$, với $v \in e$ khi và chỉ khi $(a_1 b_1 + a_2 b_2 + a_3 b_3) \bmod 2 = 0$. Mỗi cạnh trong số này chứa đúng ba đỉnh:

$$\begin{gathered}
[001] = \{010, 100, 110\}; \quad [010] = \{001, 100, 101\}; \quad [011] = \{011, 100, 111\}; \\
[100] = \{001, 010, 011\}; \quad [101] = \{010, 101, 111\}; \\
[110] = \{001, 110, 111\}; \quad [111] = \{011, 101, 110\}.
\end{gathered} \tag{56}$$

Và do tính đối xứng, mỗi đỉnh thuộc về đúng ba cạnh. (Các cạnh chứa từ ba đỉnh trở lên đôi khi được gọi là "các siêu cạnh" (hyperedges), để phân biệt chúng với các cạnh của một đồ thị thông thường. Nhưng gọi chúng đơn giản là "các cạnh" cũng hoàn toàn ổn.)

Một siêu đồ thị được gọi là *$r$-đồng nhất* ($r$-uniform) nếu mỗi cạnh chứa đúng $r$ đỉnh. Do đó (56) là một siêu đồ thị 3-đồng nhất, và một siêu đồ thị 2-đồng nhất là một đồ thị thông thường. Siêu đồ thị $r$-đồng nhất đầy đủ $K_n^{(r)}$ có $n$ đỉnh và $\binom{n}{r}$ cạnh.

Hầu hết các khái niệm cơ bản của lý thuyết đồ thị đều có thể được mở rộng sang siêu đồ thị một cách tự nhiên. Chẳng hạn, nếu $H = (V, E)$ là một siêu đồ thị và nếu $U \subseteq V$, thì siêu đồ thị con $H \mid U$ cảm sinh bởi $U$ có các cạnh $\{e \mid e \in E \text{ và } e \subseteq U\}$. Phần bù $\overline{H}$ của một siêu đồ thị $r$-đồng nhất có các cạnh của $K_n^{(r)}$ mà không phải là cạnh của $H$. Một phép tô $k$ màu của một siêu đồ thị là một phép gán màu cho các đỉnh sao cho không có cạnh nào là đơn sắc (monochromatic). Và cứ thế tiếp tục.

Siêu đồ thị còn được gọi bằng nhiều cái tên khác, bởi vì cùng những tính chất đó có thể được phát biểu theo nhiều cách khác nhau. Ví dụ, mỗi siêu đồ thị $H = (V, E)$ về bản chất là một *họ các tập hợp* (family of sets), bởi vì mỗi cạnh là một tập con của $V$. Một siêu đồ thị 3-đồng nhất còn được gọi là một *hệ bộ ba* (triple system). Một siêu đồ thị cũng tương đương với một ma trận $B$ gồm các số $0$ và $1$, với một hàng cho mỗi đỉnh $v$ và một cột cho mỗi cạnh $e$; hàng $v$ và cột $e$ của ma trận này chứa giá trị $b_{ve} = [v \in e]$.

<!-- [Vol. 4A | Book Page 33 | PDF Page 50] -->
<a id="page-33"></a>

Ma trận $B$ được gọi là *ma trận liên thuộc* (incidence matrix) của $H$, và chúng ta nói rằng "$v$ liên thuộc với $e$" khi $v \in e$. Hơn nữa, một siêu đồ thị tương đương với một *đồ thị hai phía*, với tập đỉnh $V \cup E$ và với cạnh $v \relbar e$ bất cứ khi nào $v$ liên thuộc với $e$. Siêu đồ thị được gọi là *liên thông* khi và chỉ khi đồ thị hai phía tương ứng là liên thông. Một *chu trình* có độ dài $k$ trong một siêu đồ thị được định nghĩa là một chu trình có độ dài $2k$ trong đồ thị hai phía tương ứng.

Chẳng hạn, siêu đồ thị (56) có thể được định nghĩa bởi một ma trận liên thuộc tương đương hoặc một đồ thị hai phía tương đương như sau:

$$\begin{array}{r@{\quad}c}
& \begin{matrix} \scriptstyle [001] & \scriptstyle [010] & \scriptstyle [011] & \scriptstyle [100] & \scriptstyle [101] & \scriptstyle [110] & \scriptstyle [111] \end{matrix} \\
\begin{matrix} \scriptstyle 001 \\ \scriptstyle 010 \\ \scriptstyle 011 \\ \scriptstyle 100 \\ \scriptstyle 101 \\ \scriptstyle 110 \\ \scriptstyle 111 \end{matrix} &
\left(\begin{matrix}
\phantom{[}0\phantom{]} & \phantom{[}1\phantom{]} & \phantom{[}0\phantom{]} & \phantom{[}1\phantom{]} & \phantom{[}0\phantom{]} & \phantom{[}1\phantom{]} & \phantom{[}0\phantom{]} \\
1 & 0 & 0 & 1 & 1 & 0 & 0 \\
0 & 0 & 1 & 1 & 0 & 0 & 1 \\
1 & 1 & 1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 1 & 0 & 1 \\
1 & 0 & 0 & 0 & 0 & 1 & 1 \\
0 & 0 & 1 & 0 & 1 & 1 & 0
\end{matrix}\right)
\end{array} \tag{57}$$

![Đồ thị hai phía cho siêu đồ thị (56)](../../assets/vol4a/eq_07_0_57_hypergraph_bipartite.png)

Nó chứa 28 chu trình độ dài 3, chẳng hạn như

$$[101] \relbar 101 \relbar [010] \relbar 001 \relbar [100] \relbar 010 \relbar [101]. \tag{58}$$

*Đối ngẫu* (dual) $H^T$ của một siêu đồ thị $H$ thu được bằng cách hoán đổi vai trò của các đỉnh và các cạnh, nhưng vẫn giữ nguyên quan hệ liên thuộc. Nói cách khác, nó tương ứng với việc chuyển vị ma trận liên thuộc. Hãy lưu ý, chẳng hạn, rằng đối ngẫu của một đồ thị $r$-chính quy là một siêu đồ thị $r$-đồng nhất.

Các ma trận liên thuộc và các đồ thị hai phía có thể tương ứng với các siêu đồ thị trong đó một số cạnh xuất hiện nhiều hơn một lần, bởi vì các cột phân biệt của ma trận có thể bằng nhau. Khi một siêu đồ thị $H = (V, E)$ không có bất kỳ cạnh lặp lại nào, nó còn tương ứng với một đối tượng tổ hợp khác nữa, cụ thể là một *hàm Boole* (Boolean function). Bởi vì nếu, giả sử, tập đỉnh $V$ là $\{1, 2, \dots, n\}$, thì hàm

$$h(x_1, x_2, \dots, x_n) \;=\; \bigl[\, \{j \mid x_j = 1\} \in E \,\bigr] \tag{59}$$

đặc trưng cho các cạnh của $H$. Ví dụ, công thức Boole

$$\begin{aligned}
(x_1 \oplus x_2 \oplus x_3) \land (x_2 \oplus x_4 \oplus x_6) &\land (x_3 \oplus x_4 \oplus x_7) \\
&\land (x_3 \oplus x_5 \oplus x_6) \land (\bar{x}_1 \lor \bar{x}_2 \lor \bar{x}_4)
\end{aligned} \tag{60}$$

là một cách khác để mô tả siêu đồ thị của (56) và (57).

Thực tế là các đối tượng tổ hợp có thể được nhìn nhận theo quá nhiều cách như vậy có thể làm ta choáng ngợp. Nhưng nó cũng cực kỳ hữu ích, bởi vì nó gợi ý những cách khác nhau để giải các bài toán tương đương. Khi chúng ta nhìn một bài toán từ những góc độ khác nhau, bộ não của chúng ta tự nhiên nghĩ ra những cách khác nhau để tấn công nó. Đôi khi chúng ta có được những thấu hiểu sâu sắc nhất bằng cách suy nghĩ về việc làm thế nào để thao tác các hàng và các cột trong một ma trận. Đôi khi chúng ta đạt được tiến bộ bằng cách tưởng tượng ra các đỉnh và các đường đi, hoặc bằng cách hình dung các cụm điểm trong không gian. Đôi khi đại số Boole lại chính là thứ cần tìm. Nếu chúng ta bị mắc kẹt trong một miền, một miền khác có thể đến giải cứu chúng ta.

<!-- [Vol. 4A | Book Page 34 | PDF Page 51] -->
<a id="page-34"></a>

**Phủ và độc lập.** Nếu $H = (V, E)$ là một đồ thị hoặc siêu đồ thị, một tập hợp $U$ gồm các đỉnh được gọi là *phủ* (cover) $H$ nếu mỗi cạnh chứa ít nhất một phần tử của $U$. Một tập hợp $W$ gồm các đỉnh được gọi là *độc lập* (independent, hay "ổn định" — stable) trong $H$ nếu không có cạnh nào nằm trọn hoàn toàn trong $W$.

Xét trên phương diện ma trận liên thuộc, một tập phủ là một tập hợp các hàng có tổng khác không trên mỗi cột. Và trong trường hợp đặc biệt khi $H$ là một đồ thị, mỗi cột của ma trận chỉ chứa đúng hai số $1$; do đó một tập độc lập trong một đồ thị tương ứng với một tập hợp các hàng trực giao từng đôi một—tức là một tập hợp mà tích vô hướng của bất kỳ hai hàng khác nhau nào cũng bằng không.

Các khái niệm này là hai mặt đối lập của cùng một đồng xu. Nếu $U$ phủ $H$, thì $W = V \setminus U$ là độc lập trong $H$; ngược lại, nếu $W$ là độc lập trong $H$, thì $U = V \setminus W$ phủ $H$. Cả hai phát biểu đều tương đương với việc nói rằng siêu đồ thị cảm sinh $H \mid W$ không có cạnh nào.

Mối quan hệ đối ngẫu này giữa tính phủ và tính độc lập, có lẽ được lưu ý lần đầu tiên bởi Claude Berge [*Proc. National Acad. Sci.* **43** (1957), 842–844], mang tính hơi nghịch lý. Mặc dù nó hiển nhiên về mặt logic và dễ kiểm chứng, nó lại gây ngạc nhiên về mặt trực giác. Khi chúng ta nhìn vào một đồ thị và cố gắng tìm một tập độc lập lớn, chúng ta có xu hướng nảy sinh những suy nghĩ khá khác biệt so với khi chúng ta nhìn vào cùng đồ thị đó và cố gắng tìm một tập phủ đỉnh nhỏ; thế nhưng cả hai mục tiêu đều là một.

Một tập phủ $U$ là *cực tiểu* (minimal — cực tiểu địa phương) nếu $U \setminus u$ không còn là một tập phủ với mọi $u \in U$. Tương tự, một tập độc lập $W$ là *cực đại* (maximal — cực đại địa phương) nếu $W \cup w$ không còn độc lập với mọi $w \notin W$. Chẳng hạn, dưới đây là một tập phủ cực tiểu của đồ thị 49 đỉnh của phần lục địa liền kề Hoa Kỳ, (17), và tập độc lập cực đại tương ứng:

![Tập phủ đỉnh cực tiểu và tập độc lập cực đại](../../assets/vol4a/eq_07_0_61_minimal_cover.png)

$$\tag{61}$$

Một tập phủ được gọi là *nhỏ nhất* (minimum — cực tiểu toàn cục) nếu nó có kích thước nhỏ nhất có thể, và một tập độc lập được gọi là *lớn nhất* (maximum — cực đại toàn cục) nếu nó có kích thước lớn nhất có thể. Ví dụ, với đồ thị (17) chúng ta có thể làm tốt hơn nhiều so với (61):

![Tập phủ đỉnh nhỏ nhất và tập độc lập lớn nhất](../../assets/vol4a/eq_07_0_62_minimum_cover.png)

$$\tag{62}$$

Hãy lưu ý sự phân biệt tinh tế giữa "minimal" (cực tiểu địa phương) và "minimum" (nhỏ nhất / cực tiểu toàn cục) tại đây: Nói chung (nhưng trái ngược với hầu hết các từ điển tiếng Anh), những người làm việc với các thuật toán tổ hợp sử dụng các từ có đuôi '-al' như "minimal" hoặc "optimal" để chỉ

<!-- [Vol. 4A | Book Page 35 | PDF Page 52] -->
<a id="page-35"></a>

các cấu hình tổ hợp tốt nhất *về mặt địa phương* (locally), theo nghĩa là những thay đổi nhỏ không cải thiện được chúng. Các từ có đuôi '-um' tương ứng, "minimum" hoặc "optimum", được dành riêng cho các cấu hình tốt nhất *về mặt toàn cục* (globally), xét trên tất cả các khả năng. Rất dễ để tìm ra các nghiệm cho bất kỳ bài toán tối ưu hóa nào mà chỉ dừng ở mức tối ưu địa phương (optimal), theo nghĩa địa phương yếu, bằng cách leo lặp đi lặp lại cho đến khi chạm tới đỉnh của một ngọn đồi. Nhưng thường khó hơn rất nhiều để tìm ra các nghiệm thực sự tối ưu toàn cục (optimum). Chẳng hạn, chúng ta sẽ thấy trong Mục 7.9 rằng bài toán tìm một tập độc lập lớn nhất trong một đồ thị cho trước thuộc về một lớp các bài toán khó được gọi là *NP-đầy đủ* (NP-complete).

Ngay cả khi một bài toán là NP-đầy đủ, chúng ta cũng không cần phải tuyệt vọng. Chúng ta sẽ thảo luận các kỹ thuật tìm các tập phủ nhỏ nhất trong một số phần của chương này, và những phương pháp đó hoạt động tốt trên các bài toán cỡ vừa và nhỏ; nghiệm tối ưu toàn cục trong (62) đã được tìm thấy trong chưa đầy một giây, sau khi chỉ kiểm tra một phần nhỏ xíu của $2^{49}$ khả năng. Hơn nữa, các trường hợp đặc biệt của các bài toán NP-đầy đủ thường hóa ra đơn giản hơn so với trường hợp tổng quát. Trong Mục 7.5.1 chúng ta sẽ thấy rằng một tập phủ đỉnh nhỏ nhất có thể được khám phá nhanh chóng trong bất kỳ đồ thị hai phía nào, hoặc trong bất kỳ siêu đồ thị nào là đối ngẫu của một đồ thị. Và trong Mục 7.5.5 chúng ta sẽ nghiên cứu các cách hiệu quả để tìm ra một *cặp ghép* (matching) lớn nhất, vốn là một tập độc lập lớn nhất trong đồ thị cạnh của một đồ thị cho trước.

Bài toán cực đại hóa kích thước của một tập độc lập xuất hiện đủ thường xuyên đến mức nó đã có một ký hiệu đặc biệt: Nếu $H$ là một siêu đồ thị bất kỳ, con số

$$\alpha(H) \;=\; \max\bigl\{\, |W| \;\big|\; W \text{ là một tập đỉnh độc lập trong } H \,\bigr\} \tag{63}$$

được gọi là *số độc lập* (independence number, hay số ổn định — stability number) của $H$. Tương tự,

$$\chi(H) \;=\; \min\bigl\{\, k \;\big|\; H \text{ tô màu được bằng } k \text{ màu} \,\bigr\} \tag{64}$$

được gọi là *sắc số* (chromatic number) của $H$. Lưu ý rằng $\chi(H)$ là kích thước của một phép phủ nhỏ nhất của $H$ bằng các tập độc lập, bởi vì các đỉnh nhận bất kỳ màu cụ thể nào đều phải độc lập theo định nghĩa của chúng ta.

Các định nghĩa này của $\alpha(H)$ và $\chi(H)$ áp dụng cụ thể cho trường hợp khi $H$ là một đồ thị thông thường, nhưng tất nhiên chúng ta thường viết $\alpha(G)$ và $\chi(G)$ trong những tình huống như vậy. Các đồ thị còn có một con số quan trọng khác được gọi là *số clique* (clique number) của chúng,

$$\omega(G) \;=\; \max\bigl\{\, |X| \;\big|\; X \text{ là một clique trong } G \,\bigr\}, \tag{65}$$

trong đó một "clique" (bè) là một tập hợp các đỉnh kề nhau từng đôi một. Rõ ràng

$$\omega(G) \;=\; \alpha(\overline{G}), \tag{66}$$

bởi vì một clique trong $G$ là một tập độc lập trong đồ thị bù. Tương tự, chúng ta có thể thấy rằng $\chi(\overline{G})$ là kích thước nhỏ nhất của một "phủ clique" (clique cover), vốn là một tập hợp các clique phủ chính xác tất cả các đỉnh.

Một số trường hợp của "các bài toán phủ chính xác" (exact cover problems) đã được nhắc đến ở phần trước của mục này, mà chưa có lời giải thích chính xác xem một bài toán như vậy thực sự có ý nghĩa gì. Cuối cùng thì chúng ta đã sẵn sàng cho định nghĩa: Cho ma trận liên thuộc của một siêu đồ thị $H$, một *phủ chính xác* (exact cover) của $H$ là một tập hợp các hàng có tổng bằng $(1\; 1\; \dots\; 1)$. Nói cách khác, một phủ chính xác là một tập hợp các đỉnh chạm tới mỗi siêu cạnh đúng một lần; một phủ thông thường chỉ được yêu cầu chạm tới mỗi siêu cạnh *ít nhất* một lần.

<!-- [Vol. 4A | Book Page 36 | PDF Page 53] -->
<a id="page-36"></a>

## BÀI TẬP

**1.** *[25]* Giả sử $n = 4m - 1$. Hãy kiến tạo các cách sắp xếp cặp Langford cho các số $\{1, 1, \dots, n, n\}$, có tính chất là chúng ta cũng thu được một nghiệm cho $n = 4m$ bằng cách đổi số '$2m - 1$' đầu tiên thành '$4m$' và nối thêm '$2m - 1\;\; 4m$' vào bên phải. *Gợi ý:* Đặt $m - 1$ số chẵn $4m - 4$, $4m - 6$, $\dots$, $2m$ ở bên trái.

**2.** *[20]* Với những giá trị $n$ nào thì $\{0, 0, 1, 1, \dots, n - 1, n - 1\}$ có thể được sắp xếp thành các cặp Langford?

**3.** *[22]* Giả sử chúng ta sắp xếp các số $\{0, 0, 1, 1, \dots, n - 1, n - 1\}$ thành một *vòng tròn*, thay vì một đường thẳng, với khoảng cách $k$ giữa hai số $k$. Chúng ta có nhận được các nghiệm khác biệt về bản chất so với các nghiệm của bài tập 2 hay không?

**4.** *[M20]* (T. Skolem, 1957.) Chứng minh rằng xâu Fibonacci $S_\infty = babbababbabba\dots$ của bài tập 1.2.8–36 dẫn trực tiếp tới một dãy vô hạn $0012132453674\dots$ gồm các cặp Langford cho tập hợp *tất cả* các số nguyên không âm, nếu chúng ta đơn giản thay thế các chữ $a$ và các chữ $b$ một cách độc lập bằng $0$, $1$, $2$, v.v., từ trái sang phải.

**► 5.** *[HM22]* Nếu một hoán vị của $\{1, 1, 2, 2, \dots, n, n\}$ được chọn ngẫu nhiên, xác suất để hai số $k$ nằm cách nhau đúng $k$ vị trí là bao nhiêu, khi cho trước $k$? Hãy sử dụng công thức này để dự đoán độ lớn của các số Langford $L_n$ trong (1).

**► 6.** *[M28]* (M. Godfrey, 2002.) Đặt $f(x_1, \dots, x_{2n}) = \prod_{k=1}^n \bigl(x_k x_{n+k} \sum_{j=1}^{2n-k-1} x_j x_{j+k+1}\bigr)$.
- a) Chứng minh rằng $\sum_{x_1, \dots, x_{2n} \in \{-1, +1\}} f(x_1, \dots, x_{2n}) = 2^{2n+1} L_n$.
- b) Giải thích cách tính tổng này trong $O(4^n n)$ bước. Cần bao nhiêu bit độ chính xác cho các phép tính số học?
- c) Đạt mức tăng tốc gấp tám lần bằng cách khai thác các đồng nhất thức

$$f(x_1, \dots, x_{2n}) = f(-x_1, \dots, -x_{2n}) = f(x_{2n}, \dots, x_1) = f(x_1, -x_2, \dots, x_{2n-1}, -x_{2n}).$$

**7.** *[M22]* Chứng minh rằng mọi cách ghép cặp Langford của $\{1, 1, \dots, 16, 16\}$ đều phải có bảy cặp chưa hoàn thành tại một thời điểm nào đó, khi đọc từ trái sang phải.

**8.** *[23]* Dãy Langford đơn giản nhất không những cân bằng tốt; nó còn *phẳng* (planar), theo nghĩa là các cặp của nó có thể được nối với nhau mà không có các đường cắt nhau như trong (2):

![Cách ghép cặp Langford phẳng 2 3 1 2 1 3](../../assets/vol4a/fig_07_0_ex08_planar_langford.png)

Hãy tìm tất cả các cách ghép cặp Langford phẳng mà $n \le 8$.

**9.** *[24]* (*Bộ ba Langford.*) Có bao nhiêu cách sắp xếp $\{1, 1, 1, 2, 2, 2, \dots, 9, 9, 9\}$ thành một hàng sao cho các số $k$ liên tiếp cách nhau $k$ vị trí, với $1 \le k \le 9$?

**10.** *[M20]* Giải thích cách kiến tạo một *ma phương* (magic square) trực tiếp từ Hình 1. (Chuyển đổi mỗi quân bài thành một con số nằm giữa 1 và 16, theo cách sao cho các hàng, các cột, và các đường chéo chính đều có tổng bằng 34.)

**11.** *[20]* Mở rộng (5) thành một hình vuông "Do Thái-Hy Lạp-Latin" (Hebraic-Græco-Latin) bằng cách nối thêm một trong các chữ cái $\{\text{א}, \text{ב}, \text{ג}, \text{ד}\}$ vào xâu hai chữ cái trong mỗi ô. Không có cặp chữ cái (Latin, Hy Lạp), (Latin, Do Thái), hoặc (Hy Lạp, Do Thái) nào được phép xuất hiện ở nhiều hơn một vị trí.

**► 12.** *[M21]* (L. Euler.) Đặt $L_{ij} = (i + j) \bmod n$ với $0 \le i, j < n$ là bảng cộng cho các số nguyên mod $n$. Chứng minh rằng một hình vuông latin trực giao với $L$ tồn tại khi và chỉ khi $n$ là số lẻ.

**13.** *[M25]* Một hình vuông $10 \times 10$ có thể được chia thành bốn góc phần tư có kích thước $5 \times 5$. Một hình vuông latin $10 \times 10$ được tạo thành từ các chữ số $\{0, 1, \dots, 9\}$ có $k$ "kẻ xâm nhập" (intruders) nếu góc phần tư phía trên bên trái của nó có đúng $k$ phần tử $\ge 5$. (Xem bài tập 14(e) để biết một ví dụ với $k = 3$.) Chứng minh rằng hình vuông không có bạn ghép trực giao trừ khi có ít nhất ba kẻ xâm nhập.

<!-- [Vol. 4A | Book Page 37 | PDF Page 54] -->
<a id="page-37"></a>

**14.** *[29]* Tìm tất cả các bạn ghép trực giao của các hình vuông latin sau đây:

$$\begin{array}{ccccc}
\text{(a)} & \text{(b)} & \text{(c)} & \text{(d)} & \text{(e)} \\[3pt]
\begin{matrix}
3145926870 \\
2819763504 \\
9452307168 \\
6208451793 \\
8364095217 \\
5981274036 \\
4627530981 \\
0576148329 \\
1730689452 \\
7093812645
\end{matrix}\;, &
\begin{matrix}
2718459036 \\
0287135649 \\
7524093168 \\
1435962780 \\
6390718425 \\
4069271853 \\
3102684597 \\
9871546302 \\
8956307214 \\
5643820971
\end{matrix}\;, &
\begin{matrix}
0572164938 \\
6051298473 \\
4867039215 \\
1439807652 \\
8324756091 \\
7203941586 \\
5610473829 \\
9148625307 \\
2795380164 \\
3986512740
\end{matrix}\;, &
\begin{matrix}
1680397425 \\
8346512097 \\
9805761342 \\
2754689130 \\
0538976214 \\
4963820571 \\
7192034658 \\
6219405783 \\
3471258906 \\
5027143869
\end{matrix}\;, &
\begin{matrix}
7823456019 \\
8234067195 \\
2340178956 \\
3401289567 \\
4012395678 \\
5678912340 \\
6789523401 \\
0195634782 \\
1956740823 \\
9567801234
\end{matrix}\;.
\end{array}$$

**15.** *[50]* Tìm ba hình vuông latin $10 \times 10$ đôi một trực giao với nhau.

**16.** *[48]* (H. J. Ryser, 1967.) Một hình vuông latin được gọi là có "cấp $n$" nếu nó có $n$ hàng, $n$ cột, và $n$ ký hiệu. Có phải mọi hình vuông latin cấp lẻ đều có một đường cắt ngang (transversal) hay không?

**17.** *[25]* Cho $L$ là một hình vuông latin với các phần tử $L_{ij}$ với $0 \le i, j < n$. Chứng minh rằng các bài toán (a) tìm tất cả các đường cắt ngang của $L$, và (b) tìm tất cả các bạn ghép trực giao của $L$, là những trường hợp đặc biệt của bài toán phủ chính xác tổng quát.

**18.** *[M26]* Xâu $x_1 x_2 \dots x_N$ được gọi là "$n$-phân" ($n$-ary) nếu mỗi phần tử $x_j$ thuộc về tập hợp $\{0, 1, \dots, n - 1\}$ gồm các chữ số $n$-phân. Hai xâu $x_1 x_2 \dots x_N$ và $y_1 y_2 \dots y_N$ được gọi là *trực giao* nếu $N$ cặp $(x_j, y_j)$ là phân biệt với $1 \le j \le N$. (Hệ quả là, hai xâu $n$-phân không thể trực giao nếu độ dài $N$ của chúng vượt quá $n^2$.) Một ma trận $n$-phân có $m$ hàng và $n^2$ cột mà các hàng của nó trực giao với nhau được gọi là một *mảng trực giao* (orthogonal array) cấp $n$ và độ sâu $m$.

Hãy tìm một tương ứng giữa các mảng trực giao độ sâu $m$ và các danh sách gồm $m - 2$ hình vuông latin đôi một trực giao. Mảng trực giao nào tương ứng với bài tập 11?

**► 19.** *[M25]* Tiếp tục bài tập 18, hãy chứng minh rằng một mảng trực giao cấp $n > 1$ và độ sâu $m$ chỉ khả thi nếu $m \le n + 1$. Chứng minh rằng giới hạn trên này có thể đạt được khi $n$ là một số nguyên tố $p$. Hãy viết tường minh một ví dụ khi $p = 5$.

**20.** *[HM20]* Chứng minh rằng nếu mỗi phần tử $k$ trong một mảng trực giao được thay thế bởi $e^{2\pi k i / n}$, thì các hàng trở thành các vectơ trực giao theo nghĩa thông thường (tích vô hướng của chúng bằng không).

**► 21.** *[M21]* Một *lưới hình học* (geometric net) là một hệ thống các điểm và các đường thẳng tuân theo ba tiên đề:
- i) Mỗi đường thẳng là một tập hợp các điểm.
- ii) Các đường thẳng phân biệt có tối đa một điểm chung.
- iii) Nếu $p$ là một điểm và $L$ là một đường thẳng với $p \notin L$, thì có đúng một đường thẳng $M$ sao cho $p \in M$ và $L \cap M = \emptyset$.

Nếu $L \cap M = \emptyset$ chúng ta nói rằng $L$ *song song* với $M$, và viết $L \parallel M$.
- a) Chứng minh rằng các đường thẳng của một lưới hình học có thể được phân hoạch thành các lớp tương đương, với hai đường thẳng nằm trong cùng một lớp khi và chỉ khi chúng bằng nhau hoặc song song.
- b) Chứng minh rằng nếu có ít nhất hai lớp đường thẳng song song, thì mọi đường thẳng đều chứa cùng một số lượng điểm như các đường thẳng khác trong lớp của nó.
- c) Hơn nữa, nếu có ít nhất ba lớp, thì có các số $m$ và $n$ sao cho tất cả các điểm đều thuộc về đúng $m$ đường thẳng và tất cả các đường thẳng đều chứa đúng $n$ điểm.

**► 22.** *[M22]* Chứng minh rằng mọi mảng trực giao đều có thể được xem như một lưới hình học.iều ngược lại có đúng không?

**23.** *[M23]* (*Mã sửa sai.*) "Khoảng cách Hamming" $d(x, y)$ giữa hai xâu $x = x_1 \dots x_N$ và $y = y_1 \dots y_N$ là số lượng vị trí $j$ mà tại đó $x_j \ne y_j$. Một

<!-- [Vol. 4A | Book Page 38 | PDF Page 55] -->
<a id="page-38"></a>

*mã $b$-phân với $n$ chữ số thông tin và $r$ chữ số kiểm tra* là một tập hợp $C(b, n, r)$ gồm $b^n$ xâu $x = x_1 \dots x_{n+r}$, trong đó $0 \le x_j < b$ với $1 \le j \le n + r$. Khi một từ mã (codeword) $x$ được truyền đi và thông điệp $y$ được nhận về, $d(x, y)$ là số lượng lỗi truyền tin. Bộ mã được gọi là *sửa được $t$ lỗi* ($t$-error correcting) nếu chúng ta có thể khôi phục giá trị của $x$ bất cứ khi nào một thông điệp $y$ được nhận về với $d(x, y) \le t$. *Khoảng cách* của bộ mã là giá trị cực tiểu của $d(x, x')$, lấy trên tất cả các cặp từ mã $x \ne x'$.
- a) Chứng minh rằng một bộ mã sửa được $t$ lỗi khi và chỉ khi khoảng cách của nó lớn hơn $2t$.
- b) Chứng minh rằng một mã $b$-phân sửa lỗi đơn với 2 chữ số thông tin và 2 chữ số kiểm tra là tương đương với một cặp hình vuông latin trực giao cấp $b$.
- c) Hơn nữa, một mã $C(b, 2, r)$ có khoảng cách $r + 1$ là tương đương với một tập hợp gồm $r$ hình vuông latin đôi một trực giao cấp $b$.

**► 24.** *[M30]* Một lưới hình học với $N$ điểm và $R$ đường thẳng dẫn một cách tự nhiên tới mã nhị phân $C(2, N, R)$ với các từ mã $x_1 \dots x_N x_{N+1} \dots x_{N+R}$ được xác định bởi các bit chẵn lẻ

$$x_{N+k} = f_k(x_1, \dots, x_N) = \bigl(\sum \{x_j \mid \text{điểm } j \text{ nằm trên đường thẳng } k\}\bigr) \bmod 2.$$

- a) Nếu lưới có $m$ lớp đường thẳng song song, hãy chứng minh rằng bộ mã này có khoảng cách $m + 1$.
- b) Tìm một cách hiệu quả để sửa tối đa $t$ lỗi bằng bộ mã này, giả sử rằng $m = 2t$. Minh họa quá trình giải mã trong trường hợp $N = 25$, $R = 30$, $t = 3$.

**25.** *[27]* Tìm một hình vuông latin có các hàng và các cột là các từ năm chữ cái. (Đối với bài tập này bạn sẽ cần lục tìm trong những cuốn từ điển lớn.)

**► 26.** *[25]* Hãy đặt một câu tiếng Anh có nghĩa chỉ chứa toàn các từ năm chữ cái.

**27.** *[20]* Có bao nhiêu từ SGB chứa đúng $k$ chữ cái phân biệt, với $1 \le k \le 5$?

**28.** *[20]* Có bất kỳ cặp vectơ từ SGB nào sai khác nhau $\pm 1$ ở mỗi thành phần hay không?

**29.** *[20]* Tìm tất cả các từ SGB là *xâu đối xứng* (palindromes — bằng với hình ảnh phản chiếu của chính nó), hoặc các cặp gương (như $\mathtt{regal}$ $\mathtt{lager}$).

**► 30.** *[20]* Các chữ cái của $\mathtt{first}$ nằm theo thứ tự bảng chữ cái từ trái sang phải. Từ năm chữ cái *đầu tiên* theo thứ tự từ điển có tính chất như vậy là từ nào? Từ cuối cùng là từ nào?

**31.** *[21]* (C. McManus.) Tìm tất cả các tập hợp gồm ba từ SGB lập thành một cấp số cộng nhưng không có chữ cái chung nào ở bất kỳ vị trí cố định nào. (Một ví dụ như vậy là $\{\mathtt{power}, \mathtt{slugs}, \mathtt{visit}\}$.)

**32.** *[23]* Ngôn ngữ tiếng Anh có chứa bất kỳ từ 10 chữ cái $a_0 a_1 \dots a_9$ nào mà cả $a_0 a_2 a_4 a_6 a_8$ và $a_1 a_3 a_5 a_7 a_9$ đều là các từ SGB hay không?

**33.** *[20]* (Scot Morris.) Hoàn thành danh sách gồm 26 từ SGB thú vị sau đây:

$$\mathtt{about},\; \mathtt{bacon},\; \mathtt{faced},\; \mathtt{under},\; \mathtt{chief},\; \dots,\; \mathtt{pizza}.$$

**► 34.** *[21]* Với mỗi từ SGB không chứa chữ cái $\mathtt{y}$, hãy thu lấy một số nhị phân 5 bit bằng cách đổi các nguyên âm $\{\mathtt{a}, \mathtt{e}, \mathtt{i}, \mathtt{o}, \mathtt{u}\}$ thành $1$ và các chữ cái khác thành $0$. Những từ phổ biến nhất cho mỗi kết quả trong số 32 kết quả nhị phân là gì?

**► 35.** *[26]* Mười sáu phần tử được chọn khéo léo của $\mathtt{WORDS}(1000)$ dẫn đến khuôn mẫu phân nhánh

![Cây trie nhị phân đầy đủ gồm 16 từ bắt đầu bằng chữ s](../../assets/vol4a/fig_07_0_ex35_word_trie.png)

<!-- [Vol. 4A | Book Page 39 | PDF Page 56] -->
<a id="page-39"></a>

vốn là một cây trie nhị phân đầy đủ gồm các từ bắt đầu bằng chữ cái $\mathtt{s}$. Nhưng không có khuôn mẫu nào như vậy cho các từ bắt đầu bằng $\mathtt{a}$, ngay cả khi chúng ta xét toàn bộ bộ sưu tập $\mathtt{WORDS}(5757)$.

Những chữ cái nào trong bảng chữ cái có thể được dùng làm chữ cái bắt đầu của mười sáu từ tạo thành một cây trie nhị phân đầy đủ bên trong $\mathtt{WORDS}(n)$, khi cho trước $n$?

**36.** *[M17]* Giải thích các tính đối xứng xuất hiện trong khối lập phương từ (10). Đồng thời chứng minh rằng có thể thu được thêm hai khối lập phương như vậy nữa bằng cách chỉ thay đổi hai từ $\{\mathtt{stove}, \mathtt{event}\}$.

**37.** *[20]* Những đỉnh nào của đồ thị $\textit{words}(5757, 0, 0, 0)$ có bậc lớn nhất?

**38.** *[22]* Sử dụng quy tắc đồ thị có hướng trong (14), hãy biến đổi $\mathtt{tears}$ thành $\mathtt{smile}$ chỉ trong ba bước, *mà không có sự trợ giúp của máy tính*.

**39.** *[M00]* $G \setminus e$ có phải là một đồ thị con cảm sinh của $G$ không? Nó có phải là một đồ thị con bao trùm không?

**40.** *[M15]* Một đồ thị $G = (V, E)$ có bao nhiêu (a) đồ thị con bao trùm (b) đồ thị con cảm sinh, khi $|V| = n$ và $|E| = e$?

**41.** *[M10]* Với những số nguyên $n$ nào thì chúng ta có (a) $K_n = P_n$? (b) $K_n = C_n$?

**42.** *[15]* (D. H. Lehmer.) Cho $G$ là một đồ thị có 13 đỉnh, trong đó mọi đỉnh đều có bậc 5. Hãy đưa ra một phát biểu không tầm thường về $G$.

**43.** *[23]* Có đồ thị nào trong số các đồ thị sau đây là giống với đồ thị Petersen hay không?

![Bốn đồ thị để so sánh với đồ thị Petersen](../../assets/vol4a/fig_07_0_ex43_petersen_variants.png)

**44.** *[M23]* Đồ thị Chvátal có bao nhiêu phép đối xứng? (Xem Hình 2(f).)

**45.** *[20]* Tìm một cách dễ dàng để tô 4 màu cho đồ thị phẳng (17). Liệu 3 màu có đủ không?

**46.** *[M25]* Cho $G$ là một đồ thị có $n \ge 3$ đỉnh, được xác định bởi một sơ đồ phẳng là "cực đại" (maximal), theo nghĩa là không có đường bổ sung nào có thể được vẽ thêm giữa các đỉnh không kề nhau mà không cắt một cạnh hiện có.
- a) Chứng minh rằng sơ đồ phân hoạch mặt phẳng thành các miền mà mỗi miền có đúng ba đỉnh trên biên của nó. (Một trong các miền này là tập hợp tất cả các điểm nằm bên ngoài sơ đồ.)
- b) Do đó $G$ có đúng $3n - 6$ cạnh.

**47.** *[M22]* Chứng minh rằng đồ thị hai phía đầy đủ $K_{3,3}$ không phẳng.

**48.** *[M25]* Hoàn tất phép chứng minh của Định lý B bằng cách chỉ ra rằng thủ tục đã nêu không bao giờ gán cùng một màu cho hai đỉnh kề nhau.

**49.** *[18]* Vẽ sơ đồ của tất cả các đồ thị bậc ba (cubic graphs) có tối đa 6 đỉnh.

**50.** *[M24]* Tìm tất cả các đồ thị hai phía có thể được tô 3 màu theo đúng 24 cách.

**► 51.** *[M22]* Cho một lưới hình học như được mô tả trong bài tập 21, hãy kiến tạo đồ thị hai phía có các đỉnh là các điểm $p$ và các đường thẳng $L$ của lưới, với $p \relbar L$ khi và chỉ khi $p \in L$. *Chu vi* (girth) của đồ thị này bằng bao nhiêu?

**52.** *[M16]* Tìm một bất đẳng thức đơn giản liên hệ đường kính của một đồ thị với chu vi của nó. (Đường kính có thể nhỏ đến mức nào, nếu chu vi lớn?)

**53.** *[15]* Từ nào trong hai từ $\mathtt{world}$ và $\mathtt{happy}$ thuộc về thành phần khổng lồ của đồ thị $\textit{words}(5757, 0, 0, 0)$?

<!-- [Vol. 4A | Book Page 40 | PDF Page 57] -->
<a id="page-40"></a>

**► 54.** *[21]* 49 mã bưu điện trong đồ thị (17) là $\mathtt{AL}$, $\mathtt{AR}$, $\mathtt{AZ}$, $\mathtt{CA}$, $\mathtt{CO}$, $\mathtt{CT}$, $\mathtt{DC}$, $\mathtt{DE}$, $\mathtt{FL}$, $\mathtt{GA}$, $\mathtt{IA}$, $\mathtt{ID}$, $\mathtt{IL}$, $\mathtt{IN}$, $\mathtt{KS}$, $\mathtt{KY}$, $\mathtt{LA}$, $\mathtt{MA}$, $\mathtt{MD}$, $\mathtt{ME}$, $\mathtt{MI}$, $\mathtt{MN}$, $\mathtt{MO}$, $\mathtt{MS}$, $\mathtt{MT}$, $\mathtt{NC}$, $\mathtt{ND}$, $\mathtt{NE}$, $\mathtt{NH}$, $\mathtt{NJ}$, $\mathtt{NM}$, $\mathtt{NV}$, $\mathtt{NY}$, $\mathtt{OH}$, $\mathtt{OK}$, $\mathtt{OR}$, $\mathtt{PA}$, $\mathtt{RI}$, $\mathtt{SC}$, $\mathtt{SD}$, $\mathtt{TN}$, $\mathtt{TX}$, $\mathtt{UT}$, $\mathtt{VA}$, $\mathtt{VT}$, $\mathtt{WA}$, $\mathtt{WI}$, $\mathtt{WV}$, $\mathtt{WY}$, theo thứ tự bảng chữ cái.
- a) Giả sử chúng ta coi hai tiểu bang là kề nhau nếu mã bưu điện của chúng trùng nhau ở một vị trí (cụ thể là $\mathtt{AL} \relbar \mathtt{AR} \relbar \mathtt{OR} \relbar \mathtt{OH}$, v.v.). Các thành phần liên thông của đồ thị này là gì?
- b) Bây giờ hãy tạo thành một đồ thị có hướng với $\mathtt{XY} \longrightarrow \mathtt{YZ}$ (chẳng hạn, $\mathtt{AL} \longrightarrow \mathtt{LA} \longrightarrow \mathtt{AR}$, v.v.). *Các thành phần liên thông mạnh* (strongly connected components) của đồ thị có hướng này là gì? (Xem Mục 2.3.4.2.)
- c) Hoa Kỳ còn có các mã bưu điện bổ sung $\mathtt{AA}$, $\mathtt{AE}$, $\mathtt{AK}$, $\mathtt{AP}$, $\mathtt{AS}$, $\mathtt{FM}$, $\mathtt{GU}$, $\mathtt{HI}$, $\mathtt{MH}$, $\mathtt{MP}$, $\mathtt{PW}$, $\mathtt{PR}$, $\mathtt{VI}$, bên cạnh những mã trong (17). Hãy xét lại câu hỏi (b), sử dụng toàn bộ 62 mã.

**55.** *[M20]* Có bao nhiêu cạnh trong đồ thị $k$-phân đầy đủ $K_{n_1, \dots, n_k}$?

**► 56.** *[M10]* Đúng hay sai: Một đa đồ thị là một đồ thị khi và chỉ khi đồ thị có hướng tương ứng là đơn.

**57.** *[M10]* Đúng hay sai: Hai đỉnh $u$ và $v$ nằm trong cùng một thành phần liên thông của một đồ thị có hướng khi và chỉ khi hoặc $d(u, v) < \infty$ hoặc $d(v, u) < \infty$.

**58.** *[M17]* Mô tả tất cả (a) các đồ thị (b) các đa đồ thị chính quy bậc 2.

**► 59.** *[M23]* Một *đồ thị đấu loại* (tournament) cấp $n$ là một đồ thị có hướng trên $n$ đỉnh có đúng $\binom{n}{2}$ cung, hoặc $u \longrightarrow v$ hoặc $v \longrightarrow u$ cho mỗi cặp đỉnh phân biệt $\{u, v\}$.
- a) Chứng minh rằng mọi đồ thị đấu loại đều chứa một đường đi bao trùm định hướng $v_1 \longrightarrow \dots \longrightarrow v_n$.
- b) Xét đồ thị đấu loại trên các đỉnh $\{0, 1, 2, 3, 4\}$ sao cho $u \longrightarrow v$ khi và chỉ khi $(u - v) \bmod 5 \ge 3$. Nó có bao nhiêu đường đi bao trùm định hướng?
- c) Có phải $K_n^{\to}$ là đồ thị đấu loại cấp $n$ duy nhất có một đường đi bao trùm định hướng duy nhất hay không?

**► 60.** *[M22]* Cho $u$ là một đỉnh có bán bậc ra lớn nhất trong một đồ thị đấu loại, và gọi $v$ là một đỉnh bất kỳ khác. Chứng minh rằng $d(u, v) \le 2$.

**61.** *[M16]* Kiến tạo một đồ thị có hướng có $k$ hành trình độ dài $k$ từ đỉnh 1 đến đỉnh 2.

**62.** *[M21]* Một *đồ thị có hướng hoán vị* (permutation digraph) là một đồ thị có hướng trong đó mọi đỉnh đều có bán bậc ra bằng 1 và bán bậc vào bằng 1; do đó các thành phần của nó là các chu trình định hướng. Nếu nó có $n$ đỉnh và $k$ thành phần, chúng ta gọi nó là *chẵn* nếu $n - k$ là chẵn, *lẻ* nếu $n - k$ là lẻ.
- a) Cho $G$ là một đồ thị có hướng với ma trận kề $A$. Chứng minh rằng số lượng đồ thị có hướng hoán vị bao trùm của $G$ là $\operatorname{per} A$, định thức dương (permanent) của $A$.
- b) Diễn giải định thức, $\det A$, theo các đồ thị có hướng hoán vị bao trùm.

**63.** *[M23]* Cho $G$ là một đồ thị có chu vi $g$ trong đó mỗi đỉnh có ít nhất $d$ đỉnh láng giềng. Chứng minh rằng $G$ có ít nhất $N$ đỉnh, trong đó

$$N = \begin{cases}
1 + \sum_{0 \le k < t} d(d - 1)^k, & \text{nếu } g = 2t + 1; \\
1 + (d - 1)^t + \sum_{0 \le k < t} d(d - 1)^k, & \text{nếu } g = 2t + 2.
\end{cases}$$

**► 64.** *[M21]* Tiếp tục bài tập 63, hãy chứng minh rằng có một đồ thị *duy nhất* có chu vi bằng 4, bậc cực tiểu $d$, và cấp $2d$, với mỗi $d \ge 2$.

**► 65.** *[HM31]* Giả sử đồ thị $G$ có chu vi bằng 5, bậc cực tiểu $d$, và $N = d^2 + 1$ đỉnh.
- a) Chứng minh rằng ma trận kề $A$ của $G$ thỏa mãn phương trình $A^2 + A = (d - 1)I + J$.
- b) Vì $A$ là một ma trận đối xứng, nó có $N$ vectơ riêng trực giao $x_j$, với các trị riêng tương ứng $\lambda_j$, sao cho $A x_j = \lambda_j x_j$ với $1 \le j \le N$. Chứng minh rằng mỗi $\lambda_j$ hoặc bằng $d$ hoặc bằng $(-1 \pm \sqrt{4d - 3})/2$.
- c) Chứng minh rằng nếu $\sqrt{4d - 3}$ là số vô tỷ, thì $d = 2$. *Gợi ý:* $\lambda_1 + \dots + \lambda_N = \operatorname{trace}(A) = 0$.
- d) Và nếu $\sqrt{4d - 3}$ là số hữu tỷ, thì $d \in \{3, 7, 57\}$.

**66.** *[M30]* Tiếp tục bài tập 65, hãy kiến tạo một đồ thị như vậy khi $d = 7$.

<!-- [Vol. 4A | Book Page 41 | PDF Page 58] -->
<a id="page-41"></a>

**67.** *[M48]* Có tồn tại một đồ thị chính quy bậc 57, cấp 3250, và chu vi bằng 5 hay không?

**68.** *[M20]* Một đồ thị $G$ trên $n$ đỉnh có bao nhiêu ma trận kề khác nhau?

**► 69.** *[20]* Mở rộng (31), hãy giải thích cách tính cả bán bậc ra $\mathtt{ODEG}(v)$ lẫn bán bậc vào $\mathtt{IDEG}(v)$ cho *tất cả* các đỉnh $v$ trong một đồ thị được biểu diễn dưới định dạng SGB.

**► 70.** *[M20]* Mỗi bước của Thuật toán B được thực hiện bao nhiêu lần, khi thuật toán đó tô 2 màu thành công một đồ thị có $m$ cung và $n$ đỉnh?

**71.** *[26]* Cài đặt Thuật toán B cho máy tính $\text{MMIX}$, sử dụng hợp ngữ $\text{MMIXAL}$. Giả sử rằng, khi chương trình của bạn bắt đầu, thanh ghi $\mathtt{v0}$ trỏ tới nút đỉnh đầu tiên và thanh ghi $\mathtt{n}$ chứa số lượng đỉnh.

**► 72.** *[M22]* Khi $\mathtt{COLOR}(v)$ được thiết lập ở bước B6, hãy gọi $u$ là *cha* (parent) của $v$; nhưng khi $\mathtt{COLOR}(w)$ được thiết lập ở bước B3, ta nói rằng $w$ không có cha. Định nghĩa một cách đệ quy *các tổ tiên* (ancestors — tính cả chính nó) của đỉnh $v$ là $v$ cùng với các tổ tiên của cha của $v$ (nếu có).
- a) Chứng minh rằng nếu $v$ nằm bên dưới $u$ trong ngăn xếp trong suốt quá trình chạy Thuật toán B, thì cha của $v$ là một tổ tiên của $u$.
- b) Hơn nữa, nếu $\mathtt{COLOR}(v) = \mathtt{COLOR}(u)$ ở bước B6, thì $v$ hiện đang nằm trong ngăn xếp.
- c) Sử dụng các sự kiện này để mở rộng Thuật toán B sao cho, nếu đồ thị đã cho không phải là đồ thị hai phía, tên của các đỉnh trong một chu trình độ dài lẻ sẽ được xuất ra.

**73.** *[15]* Một cái tên khác cho $\textit{random\_graph}(10, 45, 0, 0, 0, 0, 0, 0, 0, 0)$ là gì?

**74.** *[21]* Đỉnh nào của $\textit{roget}(1022, 0, 0, 0)$ có bán bậc ra lớn nhất?

**75.** *[22]* Bộ sinh đồ thị SGB $\textit{board}(n_1, n_2, n_3, n_4, p, w, o)$ tạo ra một đồ thị có các đỉnh là các vectơ nguyên $t$ chiều $(x_1, \dots, x_t)$ với $0 \le x_i < b_i$, được xác định bởi bốn tham số đầu tiên $(n_1, n_2, n_3, n_4)$ như sau: Đặt $n_5 \leftarrow 0$ và gọi $j \ge 0$ là chỉ số nhỏ nhất sao cho $n_{j+1} \le 0$. Nếu $j = 0$, đặt $b_1 \leftarrow b_2 \leftarrow 8$ và $t \leftarrow 2$; đây là bàn cờ $8 \times 8$ mặc định. Ngược lại nếu $n_{j+1} = 0$, đặt $b_i \leftarrow n_i$ với $1 \le i \le j$ và $t \leftarrow j$. Cuối cùng, nếu $n_{j+1} < 0$, đặt $t \leftarrow |n_{j+1}|$, và đặt $b_i$ bằng phần tử thứ $i$ của dãy tuần hoàn $(n_1, \dots, n_j, n_1, \dots, n_j, n_1, \dots)$. (Chẳng hạn, đặc tả $(n_1, n_2, n_3, n_4) = (2, 3, 5, -7)$ phức tạp gần như hết mức có thể; nó tạo ra một bàn cờ 7 chiều với $(b_1, \dots, b_7) = (2, 3, 5, 2, 3, 5, 2)$, do đó tạo ra một đồ thị có $2 \cdot 3 \cdot 5 \cdot 2 \cdot 3 \cdot 5 \cdot 2 = 1800$ đỉnh.)

Các tham số còn lại $(p, w, o)$, đại diện cho "quân cờ (piece), cuộn vòng (wrap), và định hướng (orientation)", xác định các cung của đồ thị. Trước hết giả sử rằng $w = o = 0$. Nếu $p > 0$, chúng ta có $(x_1, \dots, x_t) \longrightarrow (y_1, \dots, y_t)$ khi và chỉ khi $y_i = x_i + \delta_i$ với $1 \le i \le t$, trong đó $(\delta_1, \dots, \delta_t)$ là một nghiệm nguyên của phương trình $\delta_1^2 + \dots + \delta_t^2 = |p|$. Và nếu $p < 0$, chúng ta còn cho phép $y_i = x_i + k\delta_i$ với $k \ge 1$, tương ứng với $k$ bước đi theo cùng một hướng.

Nếu $w \ne 0$, đặt $w = (w_t \dots w_1)_2$ trong ký hiệu nhị phân. Khi đó chúng ta cho phép "cuộn vòng" (wraparound), $y_i = (x_i + \delta_i) \bmod b_i$ hoặc $y_i = (x_i + k\delta_i) \bmod b_i$, ở mỗi tọa độ $i$ mà $w_i = 1$.

Nếu $o \ne 0$, đồ thị là có hướng; các độ lệch $(\delta_1, \dots, \delta_t)$ chỉ tạo ra các cung khi chúng lớn hơn $(0, \dots, 0)$ theo thứ tự từ điển. Nhưng nếu $o = 0$, đồ thị là vô hướng.

Hãy tìm các thiết lập của $(n_1, n_2, n_3, n_4, p, w, o)$ để $\textit{board}$ tạo ra các đồ thị cơ bản sau đây: (a) đồ thị đầy đủ $K_n$; (b) đường đi $P_n$; (c) chu trình $C_n$; (d) đồ thị đấu loại bắc cầu $K_n^{\to}$; (e) đường đi định hướng $P_n^{\to}$; (f) chu trình định hướng $C_n^{\to}$; (g) lưới $m \times n$ $P_m \mathbin{\square} P_n$; (h) hình trụ $m \times n$ $P_m \mathbin{\square} C_n$; (i) hình xuyến $m \times n$ $C_m \mathbin{\square} C_n$; (j) đồ thị quân xe $m \times n$ $K_m \mathbin{\square} K_n$; (k) hình xuyến có hướng $m \times n$ $C_m^{\to} \mathbin{\square} C_n^{\to}$; (l) đồ thị rỗng $\overline{K_n}$; (m) khối siêu lập phương $n$ chiều $P_2 \mathbin{\square} \dots \mathbin{\square} P_2$ với $2^n$ đỉnh.

**76.** *[20]* Liệu $\textit{board}(n_1, n_2, n_3, n_4, p, w, o)$ có thể tạo ra các khuyên, hoặc các cạnh song song (lặp lại) hay không?

**77.** *[M20]* Nếu đồ thị $G$ có đường kính $\ge 3$, hãy chứng minh rằng $\overline{G}$ có đường kính $\le 3$.

<!-- [Vol. 4A | Book Page 42 | PDF Page 59] -->
<a id="page-42"></a>

**78.** *[M27]* Cho $G = (V, E)$ là một đồ thị với $|V| = n$ và $G \cong \overline{G}$. (Nói cách khác, $G$ là *tự bù* (self-complementary): Có một phép hoán vị $\varphi$ của $V$ sao cho $u \relbar v$ khi và chỉ khi $\varphi(u) \not\relbar \varphi(v)$ và $u \ne v$. Chúng ta có thể tưởng tượng rằng các cạnh của $K_n$ đã được sơn màu đen hoặc trắng; các cạnh trắng xác định một đồ thị đẳng cấu với đồ thị của các cạnh đen.)
- a) Chứng minh rằng $n \bmod 4 = 0$ hoặc $1$. Vẽ sơ đồ cho tất cả các đồ thị như vậy với $n < 8$.
- b) Chứng minh rằng nếu $n \bmod 4 = 0$, mọi chu trình của phép hoán vị $\varphi$ đều có độ dài là một bội số của 4.
- c) Ngược lại, mọi phép hoán vị $\varphi$ có các chu trình như vậy đều nảy sinh trong một đồ thị $G$ nào đó như thế.
- d) Mở rộng các kết quả này sang trường hợp $n \bmod 4 = 1$.

**► 79.** *[M22]* Cho $k \ge 0$, hãy kiến tạo một đồ thị trên các đỉnh $\{0, 1, \dots, 4k\}$ vừa chính quy vừa tự bù.

**► 80.** *[M22]* Một đồ thị tự bù phải có đường kính bằng 2 hoặc 3, theo bài tập 77. Cho $k \ge 2$, hãy kiến tạo các đồ thị tự bù có cả hai đường kính khả dĩ đó, khi (a) $V = \{1, 2, \dots, 4k\}$; (b) $V = \{0, 1, 2, \dots, 4k\}$.

**81.** *[20]* Phần bù của một đồ thị có hướng đơn không có khuyên được định nghĩa bằng cách mở rộng (35) và (36), sao cho chúng ta có $u \to v$ trong $\overline{D}$ khi và chỉ khi $u \ne v$ và $u \not\to v$ trong $D$. Các đồ thị có hướng tự bù cấp 3 là những đồ thị nào?

**82.** *[M21]* Các phát biểu sau đây về đồ thị cạnh (line graphs) là đúng hay sai?
- a) Nếu $G$ được chứa trong $G'$, thì $L(G)$ là một đồ thị con cảm sinh của $L(G')$.
- b) Nếu $G$ là một đồ thị chính quy, thì $L(G)$ cũng vậy.
- c) $L(K_{m,n})$ là chính quy, với mọi $m, n > 0$.
- d) $L(K_{m,n,r})$ là chính quy, với mọi $m, n, r > 0$.
- e) $L(K_{m,n}) \cong K_m \mathbin{\square} K_n$.
- f) $L(K_4) \cong K_{2,2,2}$.
- g) $L(P_{n+1}) \cong P_n$.
- h) Hai đồ thị $G$ và $L(G)$ đều có cùng số lượng thành phần liên thông.

**83.** *[16]* Vẽ đồ thị $\overline{L(K_5)}$.

**► 84.** *[M21]* $L(K_{3,3})$ có tự bù hay không?

**85.** *[M22]* (O. Ore, 1962.) Với những đồ thị $G$ nào thì chúng ta có $G \cong L(G)$?

**86.** *[M20]* (R. J. Wilson.) Tìm một đồ thị $G$ cấp 6 sao cho $\overline{G} \cong L(G)$.

**87.** *[20]* Đồ thị Petersen có (a) tô màu được bằng 3 màu không? (b) tô màu cạnh được bằng 3 màu không?

**88.** *[M20]* Đồ thị $W_n = K_1 \relbar C_{n-1}$ được gọi là *đồ thị bánh xe* (wheel) cấp $n$, khi $n \ge 4$. Nó chứa bao nhiêu chu trình dưới dạng các đồ thị con?

![Đồ thị bánh xe W_8](../../assets/vol4a/fig_07_0_ex88_wheel_w8.png)

**89.** *[M20]* Chứng minh các luật kết hợp, (42) và (43).

**► 90.** *[M24]* Một đồ thị được gọi là một *cograph* nếu nó có thể được kiến tạo một cách đại số từ các đồ thị 1 phần tử thông qua các phép toán lấy phần bù và/hoặc tổng trực tiếp. Ví dụ, có bốn đồ thị không đẳng cấu cấp 3, và tất cả chúng đều là cograph: $\overline{K_3} = K_1 \oplus K_1 \oplus K_1$ và phần bù của nó, $K_3$; $\overline{K_{1,2}} = K_1 \oplus K_2$ và phần bù của nó, $K_{1,2}$, trong đó $K_2 = \overline{K_1 \oplus K_1}$.

Phép liệt kê vét cạn cho thấy có 11 đồ thị không đẳng cấu cấp 4. Hãy đưa ra các công thức đại số để chứng minh rằng 10 trong số chúng là cograph. Đồ thị nào không phải là cograph?

**► 91.** *[20]* Vẽ sơ đồ cho các đồ thị 4 đỉnh (a) $K_2 \mathbin{\square} K_2$; (b) $K_2 \otimes K_2$; (c) $K_2 \boxtimes K_2$; (d) $K_2 \mathbin{\triangle} K_2$; (e) $K_2 \circ K_2$; (f) $\overline{K_2} \circ K_2$; (g) $K_2 \circ \overline{K_2}$.

**92.** *[21]* Năm kiểu tích đồ thị được định nghĩa trong bài viết hoạt động tốt cho cả các đồ thị có hướng đơn cũng như cho các đồ thị thông thường. Hãy vẽ sơ đồ cho các đồ thị có hướng 4 đỉnh (a) $K_2^{\to} \mathbin{\square} K_2^{\to}$; (b) $K_2^{\to} \otimes K_2^{\to}$; (c) $K_2^{\to} \boxtimes K_2^{\to}$; (d) $K_2^{\to} \mathbin{\triangle} K_2^{\to}$; (e) $K_2^{\to} \circ K_2^{\to}$.

<!-- [Vol. 4A | Book Page 43 | PDF Page 60] -->
<a id="page-43"></a>

**93.** *[15]* Phép tích nào trong năm phép tích đồ thị biến $K_m$ và $K_n$ thành $K_{mn}$?

**94.** *[10]* Các đồ thị *words* của SGB có phải là các đồ thị con cảm sinh của $P_{26} \mathbin{\square} P_{26} \mathbin{\square} P_{26} \mathbin{\square} P_{26} \mathbin{\square} P_{26}$ hay không?

**95.** *[M20]* Nếu đỉnh $u$ của $G$ có bậc $d_u$ và đỉnh $v$ của $H$ có bậc $d_v$, thì bậc của đỉnh $(u, v)$ trong (a) $G \mathbin{\square} H$? (b) $G \otimes H$? (c) $G \boxtimes H$? (d) $G \mathbin{\triangle} H$? (e) $G \circ H$ là bao nhiêu?

**► 96.** *[M22]* Cho $A$ là một ma trận $m \times m'$ với phần tử $a_{uu'}$ ở hàng $u$ và cột $u'$; cho $B$ là một ma trận $n \times n'$ với phần tử $b_{vv'}$ ở hàng $v$ và cột $v'$. *Tích trực tiếp* $A \otimes B$ là một ma trận $mn \times m'n'$ với phần tử $a_{uu'} b_{vv'}$ ở hàng $(u, v)$ và cột $(u', v')$. Do đó $A \otimes B$ là ma trận kề của $G \otimes H$, nếu $A$ và $B$ là các ma trận kề của $G$ và $H$.

Hãy tìm các công thức tương tự cho các ma trận kề của (a) $G \mathbin{\square} H$; (b) $G \boxtimes H$; (c) $G \mathbin{\triangle} H$; (d) $G \circ H$.

**97.** *[M25]* Hãy tìm nhiều hệ thức đại số thú vị nhất có thể giữa các tổng và tích đồ thị. (Chẳng hạn, luật phân phối $(A \oplus B) \otimes C = (A \otimes C) \oplus (B \otimes C)$ đối với các tổng trực tiếp và tích trực tiếp của ma trận kéo theo rằng $(G \oplus G') \otimes H = (G \otimes H) \oplus (G' \otimes H)$. Chúng ta cũng có $\overline{K_m} \mathbin{\square} H = H \oplus \dots \oplus H$, với $m$ bản sao của $H$, v.v.)

**98.** *[M20]* Nếu đồ thị $G$ có $k$ thành phần liên thông và đồ thị $H$ có $l$ thành phần liên thông, thì có bao nhiêu thành phần liên thông trong các đồ thị $G \mathbin{\square} H$ và $G \boxtimes H$?

**99.** *[M20]* Gọi $d_G(u, u')$ là khoảng cách từ đỉnh $u$ đến đỉnh $u'$ trong đồ thị $G$. Chứng minh rằng $d_{G \mathbin{\square} H}((u, v), (u', v')) = d_G(u, u') + d_H(v, v')$, và tìm một công thức tương tự cho $d_{G \boxtimes H}((u, v), (u', v'))$.

**100.** *[M21]* Đối với những đồ thị liên thông nào thì $G \otimes H$ là liên thông?

**► 101.** *[M25]* Tìm tất cả các đồ thị liên thông $G$ và $H$ sao cho $G \mathbin{\square} H \cong G \otimes H$.

**102.** *[M20]* Công thức đại số đơn giản cho đồ thị *các nước đi của quân vua* (di chuyển một bước theo chiều ngang, dọc, hoặc chéo) trên bàn cờ $m \times n$ là gì?

**103.** *[20]* Hoàn thành bảng (54). Đồng thời áp dụng Thuật toán H cho dãy $866444444$.

**104.** *[18]* Giải thích việc thao tác trên các biến $i$, $t$, và $r$ trong các bước H3 và H4.

**105.** *[M38]* Giả sử $d_1 \ge \dots \ge d_n \ge 0$, và gọi $c_1 \ge \dots \ge c_{d_1}$ là phân hoạch liên hợp (conjugate) của nó như trong Thuật toán H. Chứng minh rằng $d_1 \dots d_n$ đồ thị hóa được khi và chỉ khi $d_1 + \dots + d_n$ là số chẵn và $d_1 + \dots + d_k \le c_1 + \dots + c_k - k$ với $1 \le k \le s$, trong đó $s$ là chỉ số lớn nhất sao cho $d_s \ge s$.

**106.** *[20]* Đúng hay sai: Nếu $d_1 = \dots = d_n = d < n$ và $nd$ là chẵn, Thuật toán H kiến tạo một đồ thị *liên thông*.

**107.** *[M21]* Chứng minh rằng dãy bậc $d_1 \dots d_n$ của một đồ thị tự bù thỏa mãn $d_j + d_{n+1-j} = n - 1$ và $d_{2j-1} = d_{2j}$ với $1 \le j \le n/2$.

**► 108.** *[M23]* Thiết kế một thuật toán tương tự với Thuật toán H để kiến tạo một *đồ thị có hướng đơn* trên các đỉnh $\{1, \dots, n\}$, có các giá trị được chỉ định $d_k^-$ và $d_k^+$ cho bán bậc vào và bán bậc ra của mỗi đỉnh $k$, bất cứ khi nào có ít nhất một đồ thị như vậy tồn tại.

**109.** *[M20]* Thiết kế một thuật toán tương tự với Thuật toán H để kiến tạo một *đồ thị hai phía* trên các đỉnh $\{1, \dots, m + n\}$, có các bậc được chỉ định $d_k$ cho mỗi đỉnh $k$ khi có thể; tất cả các cạnh $j \relbar k$ phải có $j \le m$ và $k > m$.

**110.** *[M22]* Không sử dụng Thuật toán H, hãy chỉ ra bằng một phép kiến tạo trực tiếp rằng dãy $d_1 \dots d_n$ đồ thị hóa được khi $n > d_1 \ge \dots \ge d_n \ge d_1 - 1$ và $d_1 + \dots + d_n$ là số chẵn.

**► 111.** *[25]* Cho $G$ là một đồ thị trên các đỉnh $V = \{1, \dots, n\}$, với $d_k$ là bậc của $k$ và $\max(d_1, \dots, d_n) = d$. Chứng minh rằng có một số nguyên $N$ với $n \le N \le 2n$ và một đồ thị $H$ trên các đỉnh $\{1, \dots, N\}$, sao cho $H$ là chính quy bậc $d$ và $H \mid V = G$. Giải thích cách kiến tạo một đồ thị chính quy như vậy với $N$ nhỏ nhất có thể.

<!-- [Vol. 4A | Book Page 44 | PDF Page 61] -->
<a id="page-44"></a>

**► 112.** *[20]* Mạng $\textit{miles}(128, 0, 0, 0, 0, 127, 0)$ có ba thành phố cách đều nhau hay không? Nếu không, ba thành phố nào tiến gần nhất tới một tam giác đều?

**113.** *[05]* Khi $H$ là một siêu đồ thị có $m$ cạnh và $n$ đỉnh, ma trận liên thuộc của nó có bao nhiêu hàng và bao nhiêu cột?

**114.** *[M20]* Giả sử đa đồ thị (26) được xem như một siêu đồ thị. Ma trận liên thuộc tương ứng là gì? Đồ thị hai phía tương ứng là gì?

**► 115.** *[M20]* Khi $B$ là ma trận liên thuộc của một đồ thị $G$, hãy giải thích ý nghĩa của các ma trận đối xứng $B^T B$ và $B B^T$.

**116.** *[M17]* Mô tả các cạnh của siêu đồ thị $r$-đồng nhất hai phía đầy đủ $K_{m,n}^{(r)}$.

**117.** *[M22]* Có bao nhiêu siêu đồ thị 1-đồng nhất không đẳng cấu có $m$ cạnh và $n$ đỉnh? (Các cạnh có thể được lặp lại.) Hãy liệt kê tất cả chúng khi $m = 4$ và $n = 3$.

**118.** *[M20]* Một "siêu rừng" (hyperforest) là một siêu đồ thị không chứa chu trình nào. Nếu một siêu rừng có $m$ cạnh, $n$ đỉnh, và $p$ thành phần liên thông, thì tổng các bậc của các đỉnh của nó bằng bao nhiêu?

**119.** *[M18]* Siêu đồ thị nào tương ứng với (60) khi bỏ đi hạng tử cuối cùng $(\bar{x}_1 \lor \bar{x}_2 \lor \bar{x}_4)$?

**120.** *[M20]* Hãy định nghĩa *các siêu đồ thị có hướng* (directed hypergraphs), bằng cách tổng quát hóa khái niệm đồ thị có hướng.

**121.** *[M19]* Cho một siêu đồ thị $H = (V, E)$, đặt $I(H) = (V, F)$, trong đó $F$ là họ tất cả các tập độc lập cực đại của $H$. Hãy biểu diễn $\chi(H)$ theo $|V|$, $|F|$, và $\alpha(I(H)^T)$.

**► 122.** *[M24]* Tìm một tập độc lập lớn nhất và một phép tô màu nhỏ nhất của các hệ bộ ba sau đây: (a) siêu đồ thị (56); (b) đối ngẫu của đồ thị Petersen.

**123.** *[17]* Chứng minh rằng các phép tô màu tối ưu toàn cục của $K_n \mathbin{\square} K_n$ tương đương với các nghiệm của một bài toán tổ hợp nổi tiếng.

**124.** *[M22]* Sắc số của đồ thị Chvátal, Hình 2(f), bằng bao nhiêu?

**125.** *[M48]* Với những giá trị nào của $g$ thì tồn tại một đồ thị 4-chính quy, có sắc số bằng 4 và có chu vi $g$?

**► 126.** *[M22]* Tìm các phép tô màu tối ưu toàn cục của "hình xuyến theo nước đi quân vua" (kingwise torus), $C_m \boxtimes C_n$, khi $m, n \ge 3$.

**127.** *[M22]* Chứng minh rằng (a) $\chi(G) + \chi(\overline{G}) \le n + 1$ và (b) $\chi(G)\chi(\overline{G}) \ge n$ khi $G$ là một đồ thị cấp $n$, và tìm các đồ thị để dấu đẳng thức xảy ra.

**128.** *[M18]* Biểu diễn $\chi(G \mathbin{\square} H)$ theo $\chi(G)$ và $\chi(H)$, khi $G$ và $H$ là các đồ thị.

**129.** *[23]* Mô tả các clique cực đại của đồ thị quân hậu $8 \times 8$ (37).

**130.** *[M20]* Có bao nhiêu clique cực đại trong một đồ thị $k$-phân đầy đủ?

**131.** *[M30]* Gọi $N(n)$ là số lượng lớn nhất các clique cực đại mà một đồ thị $n$ đỉnh có thể có. Chứng minh rằng $3^{\lfloor n/3 \rfloor} \le N(n) \le 3^{\lceil n/3 \rceil}$.

**► 132.** *[M20]* Chúng ta gọi $G$ là *tô màu chặt được* (tightly colorable) nếu $\chi(G) = \omega(G)$. Chứng minh rằng $\chi(G \boxtimes H) = \chi(G)\chi(H)$ bất cứ khi nào $G$ và $H$ tô màu chặt được.

**133.** *[21]* "Đồ thị âm nhạc" (musical graph) được minh họa ở đây cung cấp một cách thú vị để ôn lại vô số định nghĩa đã được đưa ra trong mục này, bởi vì các tính chất của nó rất dễ phân tích. Hãy xác định (a) cấp; (b) kích thước; (c) chu vi; (d) đường kính; (e) số độc lập, $\alpha(G)$; (f) sắc số, $\chi(G)$; (g) sắc số cạnh, $\chi(L(G))$; (h) số clique, $\omega(G)$; (i) công thức đại số dưới dạng một tích của các đồ thị nhỏ hơn quen thuộc. Kích thước của (j) một tập phủ đỉnh nhỏ nhất là bao nhiêu? (k) một cặp ghép lớn nhất là bao nhiêu? Đồ thị $G$ có (l) chính quy không? (m) phẳng không? (n) liên thông không? (o) có hướng không? (p) là một cây tự do không? (q) là đồ thị Hamilton không?

![Đồ thị âm nhạc](../../assets/vol4a/fig_07_0_ex133_musical_graph.png)

<!-- [Vol. 4A | Book Page 45 | PDF Page 62] -->
<a id="page-45"></a>

**134.** *[M22]* Đồ thị âm nhạc có bao nhiêu tự đẳng cấu?

**► 135.** *[HM26]* Giả sử một nhà soạn nhạc thực hiện một bước đi ngẫu nhiên (random walk) trong đồ thị âm nhạc, bắt đầu tại đỉnh $\text{C}$ và sau đó đưa ra năm lựa chọn có khả năng ngang nhau tại mỗi bước. Chứng minh rằng sau một số chẵn bước, hành trình có khả năng kết thúc tại đỉnh $\text{C}$ cao hơn so với tại bất kỳ đỉnh nào khác. Xác suất chính xác để đi từ $\text{C}$ đến $\text{C}$ trong một hành trình 12 bước là bao nhiêu?

**136.** *[HM23]* Một *đồ thị có hướng Cayley* (Cayley digraph) là một đồ thị có hướng có các đỉnh $V$ là các phần tử của một nhóm và có các cung là $v \longrightarrow v\alpha_j$ với $1 \le j \le d$ và mọi đỉnh $v$, trong đó $(\alpha_1, \dots, \alpha_d)$ là các phần tử cố định của nhóm. Một *đồ thị Cayley* (Cayley graph) là một đồ thị có hướng Cayley mà đồng thời cũng là một đồ thị. Đồ thị Petersen có phải là một đồ thị Cayley hay không?

![Hai phép lát mặt phẳng cho một hình xuyến 3x4](../../assets/vol4a/fig_07_0_ex137_torus_tilings_1.png)

**► 137.** *[M25]* (*Các hình xuyến suy rộng.*) Một hình xuyến $m \times n$ có thể được xem như một phép lát (tiling) mặt phẳng. Ví dụ, chúng ta có thể tưởng tượng rằng vô số bản sao của hình xuyến $3 \times 4$ trong (50) đã được đặt cạnh nhau theo dạng lưới, như được chỉ ra trong hình minh họa bên trái ở trên; từ mỗi đỉnh chúng ta có thể di chuyển lên phía bắc, nam, đông, hoặc tây để tới một đỉnh khác của hình xuyến. Các đỉnh đã được đánh số ở đây sao cho một bước di chuyển về phía bắc từ $v$ sẽ đi tới $(v + 4) \bmod 12$, và một bước di chuyển về phía đông sẽ đi tới $(v + 3) \bmod 12$, v.v. Hình minh họa bên phải cho thấy cùng hình xuyến đó, nhưng với một viên gạch lát có hình dạng khác; *bất kỳ* cách nào để chọn mười hai ô được đánh số $\{0, 1, \dots, 11\}$ đều sẽ lát kín mặt phẳng, với cùng một đồ thị nền tảng giống hệt nhau.

Các bản sao dịch chuyển của một hình dạng đơn lẻ cũng sẽ lát kín mặt phẳng nếu chúng tạo thành một hình xuyến *suy rộng* (generalized torus), trong đó ô $(x, y)$ tương ứng với cùng một đỉnh như các ô $(x + a, y + b)$ và $(x + c, y + d)$, với $(a, b)$ và $(c, d)$ là các vectơ nguyên và $n = ad - bc > 0$. Hình xuyến suy rộng khi đó sẽ có $n$ điểm. Các vectơ $(a, b)$ và $(c, d)$ này là $(4, 0)$ và $(0, 3)$ trong ví dụ $3 \times 4$ ở trên; và khi chúng lần lượt là $(5, 2)$ và $(1, 3)$ chúng ta nhận được

![Phép lát hình xuyến suy rộng cho n=13](../../assets/vol4a/fig_07_0_ex137_torus_tilings_2.png)

Ở đây $n = 13$, và một bước di chuyển về phía bắc từ $v$ sẽ đi tới $(v + 4) \bmod 13$; một bước di chuyển về phía đông sẽ đi tới $(v + 1) \bmod 13$.

Chứng minh rằng nếu $\gcd(a, b, c, d) = 1$, các đỉnh của một hình xuyến suy rộng như vậy luôn có thể được gán các nhãn nguyên $\{0, 1, \dots, n - 1\}$ theo một cách sao cho các đỉnh láng giềng của $v$ là $(v \pm p) \bmod n$ và $(v \pm q) \bmod n$, với hai số nguyên $p$ và $q$ nào đó.

<!-- [Vol. 4A | Book Page 46 | PDF Page 63] -->
<a id="page-46"></a>

**138.** *[HM27]* Tiếp tục bài tập 137, đâu là một cách tốt để gán nhãn các đỉnh $k$ chiều $x = (x_1, \dots, x_k)$, khi cho trước các vectơ nguyên $\alpha_j$ sao cho mỗi đỉnh $x$ tương đương với $x + \alpha_j$ với $1 \le j \le k$? Hãy minh họa phương pháp của bạn trong trường hợp $k = 3$, $\alpha_1 = (3, 1, 1)$, $\alpha_2 = (1, 3, 1)$, $\alpha_3 = (1, 1, 3)$.

**► 139.** *[M22]* Cho $H$ là một đồ thị cố định cấp $h$, và gọi $\#(H{:}G)$ là số lần mà $H$ xuất hiện dưới dạng một đồ thị con cảm sinh của một đồ thị cho trước $G$. Nếu $G$ được chọn ngẫu nhiên từ tập hợp tất cả $2^{n(n-1)/2}$ đồ thị trên các đỉnh $V = \{1, 2, \dots, n\}$, thì giá trị trung bình của $\#(H{:}G)$ là bao nhiêu khi $H$ là (a) $K_h$; (b) $P_h$, với $h > 1$; (c) $C_h$, với $h > 2$; (d) tùy ý?

**140.** *[M30]* Một đồ thị $G$ được gọi là *tỷ lệ* (proportional) nếu các số đếm đồ thị con cảm sinh $\#(K_3{:}G)$, $\#(\overline{K_3}{:}G)$, và $\#(P_3{:}G)$ của nó đều khớp với các giá trị kỳ vọng được suy ra trong bài tập 139.
- a) Chứng minh rằng đồ thị bánh xe $W_8$ của bài tập 88 là tỷ lệ theo nghĩa này.
- b) Chứng minh rằng $G$ là tỷ lệ khi và chỉ khi $\#(K_3{:}G) = \frac{1}{8}\binom{n}{3}$ và dãy bậc $d_1 \dots d_n$ của các đỉnh của nó thỏa mãn các đồng nhất thức

$$d_1 + \dots + d_n = \binom{n}{2}, \qquad\qquad d_1^2 + \dots + d_n^2 = \frac{n}{2}\binom{n}{2}. \tag{*}$$

**141.** *[26]* Các điều kiện của bài tập 140(b) chỉ có thể nghiệm đúng nếu $n \bmod 16 \in \{0, 1, 8\}$. Hãy viết một chương trình để tìm tất cả các đồ thị tỷ lệ có $n = 8$ đỉnh.

**142.** *[M30]* (S. Janson và J. Kratochvíl, 1991.) Chứng minh rằng không có đồ thị $G$ nào trên 4 đỉnh trở lên có thể là "siêu tỷ lệ" (extraproportional), theo nghĩa là các số đếm đồ thị con $\#(H{:}G)$ của nó khớp với các giá trị kỳ vọng trong bài tập 139 cho mỗi đồ thị trong số mười một đồ thị không đẳng cấu $H$ cấp 4. *Gợi ý:* $(n - 3)\#(K_3{:}G) = 4\#(K_4{:}G) + 2\#(K_{1,1,2}{:}G) + \#(K_1 \oplus K_3{:}G)$.

**► 143.** *[M25]* Cho $A$ là một ma trận bất kỳ có $m > 1$ hàng phân biệt, và $n \ge m$ cột. Chứng minh rằng ít nhất một cột của $A$ có thể bị xóa đi, mà không làm cho bất kỳ hai hàng nào trở nên bằng nhau.

**► 144.** *[21]* Cho $X$ là một ma trận $m \times n$ có các phần tử $x_{ij}$ hoặc bằng $0$, $1$, hoặc $*$. Một "phép hoàn thiện" (completion) của $X$ là một ma trận $X^*$ trong đó mỗi dấu $*$ đã được thay thế bởi hoặc $0$ hoặc $1$. Chứng minh rằng bài toán tìm một phép hoàn thiện có ít hàng phân biệt nhất tương đương với bài toán tìm sắc số của một đồ thị.

**► 145.** *[25]* (R. S. Boyer và J. S. Moore, 1980.) Giả sử mảng $a_1 \dots a_n$ chứa một *phần tử đa số* (majority element), cụ thể là một giá trị xuất hiện nhiều hơn $n/2$ lần. Hãy thiết kế một thuật toán tìm ra nó sau khi thực hiện ít hơn $n$ phép so sánh. *Gợi ý:* Nếu $n \ge 3$ và $a_{n-1} \ne a_n$, thì phần tử đa số của $a_1 \dots a_n$ cũng là phần tử đa số của $a_1 \dots a_{n-2}$.
