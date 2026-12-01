<!-- [Vol. 4B | Book Page 281 | PDF Page 301] -->
<a id="page-281"></a>

thường cố gắng khử bằng hợp giải bất cứ khi nào $\min(p, q) \le 10$, chẳng hạn, và chỉ từ bỏ nỗ lực đó khi có nhiều hơn $p + q$ mệnh đề hợp giải được sinh ra.

Nhiều phép biến đổi khác cũng có thể thực hiện được, mặc dù bốn phép biến đổi được liệt kê ở trên đã chứng tỏ là hiệu quả nhất trong thực tế. Chẳng hạn, chúng ta có thể tìm kiếm các *literal thất bại* (failed literals): Nếu việc lan truyền đơn vị dẫn đến mâu thuẫn khi ta giả sử rằng một literal $l$ nào đó là đúng (cụ thể là khi $F \wedge (l) \vdash_1 \epsilon$), thì ta được phép giả sử rằng $l$ là sai (bởi vì mệnh đề đơn vị $(\bar{l})$ là có thể chứng thực được). Nhận xét này cùng một vài nhận xét khác liên quan đến nó đã được khai thác trong các cơ chế nhìn trước của Thuật toán Y ở trên. Nhưng Thuật toán C nhìn chung không gặp khó khăn gì trong việc tự mình tìm ra các literal thất bại, như một sản phẩm phụ tự nhiên từ cơ chế phân giải xung đột của nó. Các bài tập 378–384 thảo luận những kỹ thuật khác đã được đề xuất cho việc tiền xử lý.

Đôi khi việc tiền xử lý hóa ra lại thành công một cách ngoạn mục. Ví dụ, các mệnh đề chống phần tử cực đại của bài tập 228 có thể được chứng minh là không thỏa mãn được thông qua các phép biến đổi 1–4 chỉ sau khoảng 400 megamem công việc khi $m = 50$. Thế nhưng Thuật toán C phải mất tới 3 gigamem trên bài toán chưa biến đổi đó khi $m$ mới chỉ bằng 14; và nó cần $11\text{ G}\mu$ khi $m = 15$, $\ldots$, thất bại hoàn toàn trước khi đạt tới $m = 20$.

Một ví dụ điển hình hơn phát sinh liên quan đến Hình 78 ở trên: Bài toán chỉ ra rằng không có đường đi 4 bước nào dẫn tới **LIFE** bao gồm 8725 biến, 33769 mệnh đề, và 84041 literal, và Thuật toán C đòi hỏi khoảng 6 gigamem để chứng minh rằng các mệnh đề đó là không thỏa mãn được. Việc tiền xử lý cần chưa đến 10 *mega*mem để rút gọn bài toán đó xuống chỉ còn 3263 biến, 19778 mệnh đề, và 56552 literal; sau đó Thuật toán C có thể xử lý chúng với $5\text{ G}\mu$ công việc tiếp theo.

Mặt khác, việc tiền xử lý có thể mất quá nhiều thời gian, hoặc nó có thể tạo ra các mệnh đề còn khó xử lý hơn cả các mệnh đề ban đầu. Nó hoàn toàn vô dụng đối với các bài toán *waerden* hoặc *langford*. (Các ví dụ khác được thảo luận bên dưới.)

### Mã hóa các ràng buộc thành các mệnh đề

Một số bài toán, chẳng hạn như *waerden*$(j, k; n)$, vốn dĩ mang bản chất Boole, và về cơ bản chúng được trao cho chúng ta dưới dạng các phép AND của các phép OR bẩm sinh. Nhưng trong hầu hết các trường hợp, chúng ta có thể biểu diễn một bài toán tổ hợp thông qua các mệnh đề theo nhiều cách khác nhau, không hiển nhiên ngay lập tức, và cách mã hóa cụ thể mà chúng ta chọn có thể có tác động khổng lồ đến tốc độ mà một bộ giải SAT có thể cho ra câu trả lời. Do đó, nghệ thuật mã hóa bài toán hóa ra cũng quan trọng không kém gì nghệ thuật thiết kế các thuật toán cho tính thỏa mãn được.

Nghiên cứu của chúng ta về các thực thể SAT đã giới thiệu cho chúng ta hàng tá cách mã hóa thú vị; và các ứng dụng mới thường dẫn đến những ý tưởng xa hơn, bởi vì đại số Boole vô cùng linh hoạt. Mỗi bài toán thoạt nhìn có vẻ như cần những thủ thuật đặc biệt của riêng nó. Nhưng chúng ta sẽ thấy rằng có sẵn một vài nguyên lý tổng quát để định hướng.

Trước hết, các bộ giải khác nhau có xu hướng ưa thích các cách mã hóa khác nhau: Một cách mã hóa tốt cho thuật toán này lại có thể tồi đối với thuật toán khác.

Hãy xét, chẳng hạn, ràng buộc *nhiều nhất một* (at-most-one constraint), $y_1 + \cdots + y_p \le 1$, vốn xuất hiện trong rất nhiều ứng dụng. Cách hiển nhiên để áp đặt điều kiện này là khẳng định $\binom{p}{2}$ mệnh đề nhị phân $(\bar{y}_i \vee \bar{y}_j)$, với $1 \le i < j \le p$, sao cho $y_i = y_j = 1$ bị cấm; nhưng các mệnh đề đó trở nên cồng kềnh khi $p$ lớn. Cách mã hóa thay thế trong bài tập 12, do Marijn Heule đưa ra, thực hiện cùng công việc đó chỉ với $3p - 6$ ràng buộc nhị phân khi $p \ge 3$, bằng cách đưa thêm vào một vài biến phụ trợ

<!-- [Vol. 4B | Book Page 282 | PDF Page 302] -->
<a id="page-282"></a>

$a_1$, $\ldots$, $a_{\lfloor(p-3)/2\rfloor}$. Khi chúng ta phát biểu bài toán Langford theo các mệnh đề, thông qua (12), (13), và (14) ở trên, do đó chúng ta đã xem xét hai biến thể gọi là *langford*$(n)$ và *langford*$'(n)$, trong đó biến thể trước sử dụng cách mã hóa hiển nhiên cho các ràng buộc nhiều nhất một và biến thể sau sử dụng phương pháp của Heule. Hơn nữa, bài tập 7.1.1–55(b) đã mã hóa các ràng buộc nhiều nhất một theo một cách khác nữa, có cùng số lượng mệnh đề nhị phân nhưng có số biến phụ trợ nhiều gấp khoảng hai lần; hãy đặt tên *langford*$''(n)$ cho các mệnh đề mà ta thu được từ lược đồ đó.

Chúng ta chưa sẵn sàng thảo luận xem cách mã hóa nào hoạt động tốt hơn trong thực tế, khi ta giới thiệu *langford*$(n)$ và *langford*$'(n)$ ở trên, bởi vì lúc đó chúng ta chưa khảo sát bất kỳ thuật toán giải SAT nào. Nhưng bây giờ chúng ta đã sẵn sàng tiết lộ câu trả lời; và câu trả lời là: "Còn tùy." Đôi khi *langford*$'(n)$ thắng *langford*$(n)$; đôi khi nó lại thua. Nó dường như luôn đánh bại *langford*$''(n)$. Ví dụ, dưới đây là các số liệu thống kê điển hình, với thời gian chạy được làm tròn đến megamem ($\text{M}\mu$) hoặc kilomem ($\text{K}\mu$):

| | biến | mệnh đề | Thuật toán D | Thuật toán L | Thuật toán C | |
|---:|---:|---:|---:|---:|---:|:---:|
| *langford*$(9)$ | 104 | 1722 | $23\text{ M}\mu$ | $16\text{ M}\mu$ | $15\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$'(9)$ | 213 | 801 | $82\text{ M}\mu$ | $16\text{ M}\mu$ | $21\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$''(9)$ | 335 | 801 | $139\text{ M}\mu$ | $20\text{ M}\mu$ | $24\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$(13)$ | 228 | 5875 | $71685\text{ M}\mu$ | $45744\text{ M}\mu$ | $295571\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$'(13)$ | 502 | 1857 | $492992\text{ M}\mu$ | $38589\text{ M}\mu$ | $677815\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$''(13)$ | 795 | 1857 | $950719\text{ M}\mu$ | $46398\text{ M}\mu$ | $792757\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$(16)$ | 352 | 11494 | $5\text{ M}\mu$ | $52\text{ M}\mu$ | $301\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$'(16)$ | 796 | 2928 | $12\text{ M}\mu$ | $31\text{ M}\mu$ | $418\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$''(16)$ | 1264 | 2928 | $20\text{ M}\mu$ | $38\text{ M}\mu$ | $510\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$(64)$ | 6016 | 869650 | (khổng lồ) | (lớn hơn) | $35\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$'(64)$ | 14704 | 53184 | (khổng lồ hơn) | (lớn) | $73\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$''(64)$ | 23488 | 53184 | (khổng lồ nhất) | (lớn nhất) | $304\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |

Thuật toán D thích *langford* hơn *langford*$'$, bởi vì nó không thực hiện việc lan truyền đơn vị thật sự hiệu quả. Thuật toán L, vốn xuất sắc trong việc lan truyền đơn vị, lại thích *langford*$'$ hơn. Thuật toán C cũng xuất sắc trong việc lan truyền đơn vị, nhưng nó lại bộc lộ hành vi kỳ lạ: Nó thích *langford* hơn, và trên các thực thể thỏa mãn được nó lao thẳng rất nhanh tới việc tìm ra một nghiệm; nhưng vì một lý do nào đó nó lại chạy *rất* chậm trên các thực thể không thỏa mãn được khi $n \ge 10$.

Một nguyên lý tổng quát khác là các cách mã hóa ngắn—các cách mã hóa có ít biến và/hoặc ít mệnh đề—*không* nhất thiết tốt hơn các cách mã hóa dài hơn. Ví dụ, chúng ta thường cần sử dụng các biến Boole để mã hóa giá trị của một biến $x$ thực sự biến thiên trên $d > 2$ giá trị khác nhau, chẳng hạn $0 \le x < d$. Trong những trường hợp như vậy, thật tự nhiên khi sử dụng biểu diễn nhị phân $x = (x_{l-1} \ldots x_0)_2$, trong đó $l = \lceil\lg d\rceil$, và xây dựng các mệnh đề dựa trên các bit độc lập $x_j$; nhưng cách biểu diễn đó, được gọi là *mã hóa lôgarit* (log encoding), đáng ngạc nhiên là hóa ra lại là một ý tưởng tồi trong nhiều trường hợp trừ phi $d$ lớn. Một *mã hóa trực tiếp* (direct encoding) với $d$ biến nhị phân $x_0$, $x_1$, $\ldots$, $x_{d-1}$, trong đó $x_j = [x = j]$, thường tốt hơn nhiều. Và *mã hóa thứ tự* (order encoding) với $d - 1$ biến nhị phân $x^1$, $\ldots$, $x^{d-1}$, trong đó $x^j = [x \ge j]$, thường còn tốt hơn nữa; cách mã hóa này đã được giới thiệu vào năm 1994 bởi J. M. Crawford và A. B. Baker [*AAAI Conf.* **12** (1994), 1092–1097]. Trên thực tế, bài tập 408 trình bày một ứng dụng quan trọng

<!-- [Vol. 4B | Book Page 283 | PDF Page 303] -->
<a id="page-283"></a>

trong đó mã hóa thứ tự là phương pháp được lựa chọn ngay cả khi $d$ bằng 1000 hoặc lớn hơn! Mã hóa thứ tự lớn hơn theo hàm mũ so với mã hóa lôgarit, nhưng nó lại chiến thắng trong ứng dụng này bởi vì nó cho phép bộ giải SAT suy diễn các hệ quả một cách nhanh chóng thông qua lan truyền đơn vị.

Các bài toán tô màu đồ thị minh họa nguyên lý này rất đẹp. Khi chúng ta thử tô màu một đồ thị bằng $d$ màu ở phần đầu mục này, chúng ta đã mã hóa màu của mỗi đỉnh bằng một biểu diễn trực tiếp, (15); nhưng lẽ ra chúng ta đã có thể sử dụng ký hiệu nhị phân cho các màu đó. Và chúng ta cũng có thể đã sử dụng mã hóa thứ tự, mặc dù thứ tự bằng số của các màu không liên quan gì trong bản thân bài toán. Với mã hóa lôgarit, bài tập 391 chỉ ra ba cách phân biệt để áp đặt ràng buộc rằng các đỉnh kề nhau có màu khác nhau. Với mã hóa thứ tự, bài tập 395 giải thích rằng việc xử lý tô màu đồ thị là rất dễ dàng. Và cũng có bốn cách để làm việc với mã hóa trực tiếp, cụ thể là (a) kiên quyết đòi hỏi một màu cho mỗi đỉnh bằng cách đưa vào các mệnh đề loại trừ nhiều nhất một (17); hoặc (b) cho phép các đỉnh đa trị (nhiều màu) bằng cách lược bỏ các mệnh đề đó; hoặc (c) thực sự *chào đón* các đỉnh nhiều màu, bằng cách lược bỏ (17) và ép buộc mỗi lớp màu phải là một hạt nhân (kernel), như được gợi ý trong lời giải 14; hoặc (d) đưa vào (17) nhưng thay thế các mệnh đề "ngăn ngừa" (preclusion clauses) (16) bằng các mệnh đề gọi là "hỗ trợ" (support clauses) như được giải thích trong bài tập 399.

Tám tùy chọn này có thể được so sánh bằng thực nghiệm thông qua việc cố gắng sắp xếp 64 quân hậu có màu trên một bàn cờ vua sao cho không có hai quân hậu nào cùng màu xuất hiện trên cùng một hàng, cột, hoặc đường chéo. Nhiệm vụ đó khả thi với 9 màu, nhưng không khả thi với 8 màu. Nhờ tính đối xứng, chúng ta có thể chỉ định trước màu của tất cả các quân hậu ở hàng trên cùng.

| mã hóa | số màu | biến | mệnh đề | Thuật toán L | Thuật toán C | |
|---:|---:|---:|---:|---:|---:|:---:|
| đơn trị | 8 | 512 | 7688 | $3333\text{ M}\mu$ | $9813\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| đa trị | 8 | 512 | 5896 | $1330\text{ M}\mu$ | $11997\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| hạt nhân | 8 | 512 | 6408 | $4196\text{ M}\mu$ | $12601\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| hỗ trợ | 8 | 512 | 13512 | $16796\text{ M}\mu$ | $20990\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(a) | 8 | 2376 | 5120 | (mênh mông) | $20577\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(b) | 8 | 192 | 5848 | (to lớn) | $15033\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(c) | 8 | 192 | 5848 | (to lớn) | $15033\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| thứ tự | 8 | 448 | 6215 | $43615\text{ M}\mu$ | $5122\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| đơn trị | 9 | 576 | 8928 | $2907\text{ M}\mu$ | $464\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| đa trị | 9 | 576 | 6624 | $104\text{ M}\mu$ | $401\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| hạt nhân | 9 | 576 | 7200 | $93\text{ M}\mu$ | $87\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| hỗ trợ | 9 | 576 | 15480 | $2103\text{ M}\mu$ | $613\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(a) | 9 | 3168 | 6776 | (khổng lồ) | $1761\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(b) | 9 | 256 | 6776 | (đồ sộ) | $1107\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(c) | 9 | 256 | 6584 | (vĩ đại) | $555\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| thứ tự | 9 | 512 | 7008 | (quái vật) | $213\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |

(Mỗi thời gian chạy hiển thị ở đây là trung vị của chín lần chạy, được thực hiện với các mầm ngẫu nhiên khác nhau.) Từ dữ liệu này, rõ ràng là các cách mã hóa lôgarit hoàn toàn không phù hợp với Thuật toán L; và ngay cả mã hóa thứ tự cũng làm bối rối các heuristic của thuật toán đó. Nhưng Thuật toán L lại tỏa sáng vượt trội so với Thuật toán C đối với hầu hết các cách mã hóa trực tiếp. Mặt khác, Thuật toán C lại rất chuộng mã hóa thứ tự, đặc biệt là trong trường hợp không thỏa mãn được đầy khó khăn.

<!-- [Vol. 4B | Book Page 284 | PDF Page 304] -->
<a id="page-284"></a>

Và đó vẫn chưa phải là hồi kết của câu chuyện. H. Tajima [Luận văn Thạc sĩ, Đại học Kobe (2008)] và N. Tamura nhận thấy rằng mã hóa thứ tự còn có một tính chất khác, đánh bại mọi cách mã hóa khác đối với việc tô màu đồ thị: Mỗi $k$-clique gồm các đỉnh $\{v_1, \ldots, v_k\}$ trong một đồ thị cho phép chúng ta nối thêm hai "mệnh đề gợi ý" (hint clauses) bổ sung
$$
(\bar{v}_1^{d-k+1} \vee \cdots \vee \bar{v}_k^{d-k+1}) \wedge (v_1^{k-1} \vee \cdots \vee v_k^{k-1}) \tag{162}
$$
vào các mệnh đề cho việc tô $d$ màu—bởi vì một đỉnh nào đó của clique phải có màu $\le d - k$, và một đỉnh nào đó phải có màu $\ge k - 1$. Với các mệnh đề bổ sung này, thời gian chạy để chứng minh tính không thỏa mãn được của bài toán tô 8 màu giảm mạnh xuống chỉ còn $60\text{ M}\mu$ với Thuật toán L, và xuống chỉ còn $13\text{ M}\mu$ với Thuật toán C. Chúng ta thậm chí có thể giảm nó xuống chỉ còn $2\text{ M}\mu$(!) bằng cách sử dụng ý tưởng đó *hai lần* (xem bài tập 396).

Mã hóa thứ tự có một vài tính chất đẹp đẽ khác, nên nó xứng đáng được xem xét kỹ hơn. Khi chúng ta biểu diễn một giá trị $x$ trong phạm vi $0 \le x < d$ bằng các biến nhị phân $x^j = [x \ge j]$ với $1 \le j < d$, ta luôn có
$$
x = x^1 + x^2 + \cdots + x^{d-1}; \tag{163}
$$
do đó mã hóa thứ tự thường được gọi là *biểu diễn nhất phân* (unary representation). Các mệnh đề tiên đề
$$
(\bar{x}^{j+1} \vee x^j) \qquad \text{với } 1 \le j < d - 1 \tag{164}
$$
luôn được đưa vào, biểu thị sự kiện rằng $x \ge j + 1$ kéo theo $x \ge j$ với mỗi $j$; các mệnh đề này ép tất cả các bit 1 sang bên trái và tất cả các bit 0 sang bên phải. Khi $d = 2$, biểu diễn nhất phân rút gọn thành mã hóa một bit bằng chính $x$; khi $d = 3$, nó là một mã hóa hai bit với 00, 10, và 11 biểu diễn cho 0, 1, và 2.

Chúng ta có thể không biết tất cả các bit $x^j$ trong mã hóa nhất phân của $x$ khi bài toán đang trong quá trình được giải. Nhưng nếu chúng ta biết rằng, chẳng hạn, $x^3 = 1$ và $x^7 = 0$, thì ta biết rằng $x$ thuộc về nửa khoảng $[3 \mathinner{\ldotp\ldotp} 7)$.

Giả sử chúng ta biết biểu diễn nhất phân của $x$. Khi đó không cần bất kỳ phép tính nào nếu chúng ta muốn biết biểu diễn nhất phân của $y = x + a$, khi $a$ là một hằng số, bởi vì $y^j = x^{j-a}$. Tương tự, $z = a - x$ tương đương với $z^j = \bar{x}^{a+1-j}$; và $w = \lfloor x/a\rfloor$ tương đương với $w^j = x^{aj}$. Các chỉ số trên vượt ngoài phạm vi rất dễ xử lý trong các công thức như thế này, bởi vì $x^i = 1$ khi $i \le 0$ và $x^i = 0$ khi $i \ge d$. Trường hợp đặc biệt $\bar{x} = d - 1 - x$ thu được bằng cách phản xạ trái-phải của $\bar{x}^1 \ldots \bar{x}^{j-1}$:
$$
(d - 1 - x)^j = (\bar{x})^j = \overline{x^{d-j}}. \tag{165}
$$

Nếu chúng ta đang sử dụng mã hóa thứ tự cho hai biến độc lập $x$ và $y$, với $0 \le x, y < d$, việc mã hóa thêm quan hệ $x \le y + a$ cũng dễ dàng tương tự:
$$
x - y \le a \iff x \le y + a \iff \bigwedge_{j=\max(0, a+1)}^{\min(d-1, d+a)} (\bar{x}^j \vee y^{j-a}). \tag{166}
$$
Và có những cách tương tự để đặt các cận cho tổng, $x + y$:
$$
x + y \le a \iff x \le \bar{y} + a + 1 - d \iff \bigwedge_{j=\max(0, a+2-d)}^{\min(d-1, a+1)} (\bar{x}^j \vee \bar{y}^{a+1-j}); \tag{167}
$$

<!-- [Vol. 4B | Book Page 285 | PDF Page 305] -->
<a id="page-285"></a>

$$
x + y \ge a \iff \bar{x} \le y - a - 1 + d \iff \bigwedge_{j=\max(1, a+1-d)}^{\min(d, a)} (x^j \vee y^{a+1-j}). \tag{168}
$$
Thực tế, bài tập 405 chỉ ra rằng điều kiện tổng quát $ax + by \le c$ có thể được áp đặt bằng nhiều nhất $d$ mệnh đề nhị phân, khi $a$, $b$, và $c$ là hằng số. Do đó, bất kỳ tập hợp các quan hệ nào như vậy, có liên quan đến nhiều nhất hai biến trong mỗi ràng buộc, đều là một bài toán 2SAT.

Các quan hệ giữa ba biến trở lên được mã hóa thứ tự cũng có thể được xử lý không mấy khó khăn, miễn là $d$ không quá lớn. Ví dụ, các điều kiện như $x + y \le z$ và $x + y \ge z$ có thể được biểu diễn bằng $O(d\log d)$ mệnh đề có độ dài $\le 3$ (xem bài tập 407). Các bất đẳng thức tuyến tính tùy ý về nguyên tắc cũng có thể được biểu diễn. Nhưng tất nhiên chúng ta không nên kỳ vọng các bộ giải SAT có thể cạnh tranh với các phương pháp đại số trên những bài toán vốn dĩ mang bản chất số học.

Một ràng buộc khác có tầm quan trọng lớn trong việc mã hóa các bài toán tổ hợp là quan hệ *thứ tự từ điển* (lexicographic order): Cho hai vectơ bit $x_1 \ldots x_n$ và $y_1 \ldots y_n$, chúng ta muốn mã hóa điều kiện $(x_1 \ldots x_n)_2 \le (y_1 \ldots y_n)_2$ thành một phép hội của các mệnh đề. May mắn thay, có một cách rất hay để làm việc này chỉ với $3n - 2$ mệnh đề bậc ba liên quan đến $n - 1$ biến phụ trợ $a_1$, $\ldots$, $a_{n-1}$, cụ thể là
$$
\bigwedge_{k=1}^{n-1} \bigl((\bar{x}_k \vee y_k \vee \bar{a}_{k-1}) \wedge (\bar{x}_k \vee a_k \vee \bar{a}_{k-1}) \wedge (y_k \vee a_k \vee \bar{a}_{k-1})\bigr) \wedge (\bar{x}_n \vee y_n \vee \bar{a}_{n-1}), \tag{169}
$$
trong đó '$\bar{a}_0$' được lược bỏ. Ví dụ, các mệnh đề
$$
(\bar{x}_1 \vee y_1) \wedge (\bar{x}_1 \vee a_1) \wedge (y_1 \vee a_1) \wedge (\bar{x}_2 \vee y_2 \vee \bar{a}_1) \wedge (\bar{x}_2 \vee a_2 \vee \bar{a}_1) \wedge (y_2 \vee a_2 \vee \bar{a}_1) \wedge (\bar{x}_3 \vee y_3 \vee \bar{a}_2)
$$
khẳng định rằng $x_1 x_2 x_3 \le y_1 y_2 y_3$. Và cùng công thức đó, nhưng với hạng tử cuối cùng $(\bar{x}_n \vee y_n \vee \bar{a}_{n-1})$ được thay bằng $(\bar{x}_n \vee \bar{a}_{n-1}) \wedge (y_n \vee \bar{a}_{n-1})$, hoạt động tốt cho phép so sánh *ngặt* $x_1 \ldots x_n < y_1 \ldots y_n$. Những công thức này nảy sinh bằng cách xét các số nhớ (carries) xuất hiện khi cộng $(\bar{x}_1 \ldots \bar{x}_n)_2 + (1\text{ hoặc }0)$ vào $(y_1 \ldots y_n)_2$. (Xem bài tập 415.)

Bài toán *tổng quát* của việc mã hóa một ràng buộc trên các biến Boole $x_1$, $\ldots$, $x_n$ là câu hỏi tìm một họ mệnh đề $F$ thỏa mãn được khi và chỉ khi $f(x_1, \ldots, x_n)$ là đúng, trong đó $f$ là một hàm Boole cho trước. Chúng ta thường đưa các biến phụ trợ $a_1$, $\ldots$, $a_m$ vào các mệnh đề của $F$, trừ phi $f$ có thể được biểu diễn trực tiếp bằng một công thức CNF ngắn; do đó bài toán mã hóa là tìm một họ $F$ "tốt" sao cho ta có
$$
f(x_1, \ldots, x_n) = 1 \iff \exists a_1 \ldots \exists a_m \bigwedge_{C\in F} C, \tag{170}
$$
trong đó mỗi $C$ là một mệnh đề trên các biến $\{a_1, \ldots, a_m, x_1, \ldots, x_n\}$. Các biến $a_1$, $\ldots$, $a_m$ có thể được khử bằng hợp giải như trong (112), ít nhất là về nguyên tắc, để lại cho chúng ta một dạng CNF cho $f$—mặc dù dạng CNF đó có thể khổng lồ. (Xem bài tập 248.)

Nếu có một mạch đơn giản tính được $f$, chúng ta biết từ (24) và bài tập 42 rằng có một "mã hóa Tseytin" $F$ đơn giản không kém, với một biến phụ trợ cho mỗi cổng trong mạch. Ví dụ, giả sử chúng ta muốn mã hóa điều kiện $x_1 \ldots x_n \ne y_1 \ldots y_n$. Biểu thức CNF ngắn nhất cho hàm $f(x_1, \ldots, x_n, y_1, \ldots, y_n)$ này có $2^n$ mệnh đề (xem bài tập 413); nhưng có một

<!-- [Vol. 4B | Book Page 286 | PDF Page 306] -->
<a id="page-286"></a>

mạch (chuỗi Boole) đơn giản chỉ với $n + 1$ cổng:
$$
a_1 \leftarrow x_1 \oplus y_1, \quad \ldots, \quad a_n \leftarrow x_n \oplus y_n, \quad f \leftarrow a_1 \vee \cdots \vee a_n.
$$
Sử dụng (24) chúng ta thu được $4n$ mệnh đề
$$
\bigwedge_{j=1}^n \bigl((\bar{x}_j \vee y_j \vee a_j) \wedge (x_j \vee \bar{y}_j \vee a_j) \wedge (x_j \vee y_j \vee \bar{a}_j) \wedge (\bar{x}_j \vee \bar{y}_j \vee \bar{a}_j)\bigr), \tag{171}
$$
cùng với $(a_1 \vee \cdots \vee a_n)$, làm một biểu diễn cho '$x_1 \ldots x_n \ne y_1 \ldots y_n$'.

Nhưng làm thế là quá mức cần thiết; D. A. Plaisted và S. Greenbaum đã chỉ ra [*Journal of Symbolic Computation* **2** (1986), 293–304] rằng chúng ta thường có thể tránh được khoảng một nửa số mệnh đề trong những tình huống như vậy. Thực vậy, chỉ có $2n$ mệnh đề trong số các mệnh đề (171) là cần thiết (và đủ), cụ thể là những mệnh đề có chứa $\bar{a}_j$:
$$
\bigwedge_{j=1}^n \bigl((x_j \vee y_j \vee \bar{a}_j) \wedge (\bar{x}_j \vee \bar{y}_j \vee \bar{a}_j)\bigr). \tag{172}
$$
Các mệnh đề còn lại là "bị chặn" (blocked — xem bài tập 378) và không giúp ích gì. Do đó, việc kiểm tra xem liệu tất cả các mệnh đề trong một mã hóa Tseytin có thực sự cần thiết hay không là một ý tưởng hay. Bài tập 416 minh họa một trường hợp thú vị khác.

Một cách mã hóa hiệu quả cũng khả thi khi $f$ có một BDD nhỏ, và nói chung bất cứ khi nào $f$ có thể được tính bởi một chương trình phân nhánh (branching program) ngắn. Hãy nhớ lại ví dụ "hàm Pi" được giới thiệu trong 7.1.1–(22); chúng ta đã nhận xét trong 7.1.2–(6) rằng nó có thể được viết thành $\bigl(((x_2 \wedge \bar{x}_4) \oplus \bar{x}_3) \wedge \bar{x}_1\bigr) \oplus x_2$. Do đó nó có một mã hóa Tseytin gồm 12 mệnh đề
$$
\begin{aligned}
&(x_2 \vee \bar{a}_1) \wedge (\bar{x}_4 \vee \bar{a}_1) \wedge (\bar{x}_2 \vee x_4 \vee a_1) \wedge (x_3 \vee a_1 \vee a_2) \wedge (\bar{x}_3 \vee \bar{a}_1 \vee a_2) \wedge (\bar{x}_3 \vee a_1 \vee \bar{a}_2) \\
&\qquad\qquad \wedge (x_3 \vee \bar{a}_1 \vee \bar{a}_2) \wedge (\bar{x}_1 \vee \bar{a}_3) \wedge (a_2 \vee \bar{a}_3) \wedge (x_1 \vee \bar{a}_2 \vee a_3) \wedge (x_2 \vee a_3) \wedge (\bar{x}_2 \vee \bar{a}_3).
\end{aligned}
$$
Hàm Pi cũng có một chương trình phân nhánh ngắn, 7.1.4–(8), cụ thể là
$$
\begin{aligned}
I_8 = (\bar{1}?\ 7: 6),\, I_7 = (\bar{2}?\ 5: 4),\, I_6 &= (\bar{2}?\ 0: 1),\, I_5 = (\bar{3}?\ 1: 0), \\
I_4 &= (\bar{3}?\ 3: 2),\, I_3 = (\bar{4}?\ 1: 0),\, I_2 = (\bar{4}?\ 0: 1),
\end{aligned}
$$
trong đó lệnh '$(\bar{v}?\ l: h)$' có nghĩa là "Nếu $x_v = 0$, chuyển tới $I_l$, ngược lại chuyển tới $I_h$," ngoại trừ việc $I_0$ và $I_1$ sản sinh vô điều kiện các giá trị $0$ và $1$. Chúng ta có thể chuyển đổi bất kỳ chương trình phân nhánh nào như vậy thành một dãy các mệnh đề, bằng cách dịch '$I_j = (\bar{v}?\ l: h)$' thành
$$
(\bar{a}_j \vee x_v \vee a_l) \;\wedge\; (\bar{a}_j \vee \bar{x}_v \vee a_h), \tag{173}
$$
trong đó $a_0$ được lược bỏ, và bất kỳ mệnh đề nào chứa $a_1$ đều được bỏ qua. Chúng ta cũng lược bỏ $\bar{a}_t$, trong đó $I_t$ là lệnh đầu tiên; trong ví dụ này $t = 8$. (Những phép rút gọn này tương ứng với việc khẳng định các mệnh đề đơn vị $(\bar{a}_0) \wedge (a_1) \wedge (a_t)$.) Do đó chương trình phân nhánh ở trên mang lại mười mệnh đề,
$$
\begin{aligned}
&(x_1 \vee a_7) \wedge (\bar{x}_1 \vee a_6) \wedge (\bar{a}_7 \vee x_2 \vee a_5) \wedge (\bar{a}_7 \vee \bar{x}_2 \vee a_4) \wedge (\bar{a}_6 \vee x_2) \\
&\qquad\qquad\qquad \wedge (\bar{a}_5 \vee \bar{x}_3) \wedge (\bar{a}_4 \vee x_3 \vee a_3) \wedge (\bar{a}_4 \vee \bar{x}_3 \vee a_2) \wedge (\bar{a}_3 \vee \bar{x}_4) \wedge (\bar{a}_2 \vee x_4).
\end{aligned}
$$
Chúng ta có thể dễ dàng khử $a_6$, $a_5$, $a_3$, $a_2$, qua đó thu được biểu thức tương đương gồm sáu mệnh đề
$$
(x_1 \vee a_7) \wedge (\bar{x}_1 \vee x_2) \wedge (\bar{a}_7 \vee x_2 \vee \bar{x}_3) \wedge (\bar{a}_7 \vee \bar{x}_2 \vee a_4) \wedge (\bar{a}_4 \vee x_3 \vee \bar{x}_4) \wedge (\bar{a}_4 \vee \bar{x}_3 \vee x_4);
$$

<!-- [Vol. 4B | Book Page 287 | PDF Page 307] -->
<a id="page-287"></a>

và một bộ tiền xử lý sẽ rút gọn biểu thức này thành dạng CNF gồm bốn mệnh đề
$$
(\bar{x}_1 \vee x_2) \wedge (x_2 \vee \bar{x}_3) \wedge (x_1 \vee \bar{x}_2 \vee x_3 \vee \bar{x}_4) \wedge (x_1 \vee \bar{x}_3 \vee x_4), \tag{174}
$$
vốn đã xuất hiện trong bài tập 7.1.1–19.

Bài tập 417 giải thích tại sao lược đồ dịch này là hợp lệ. Phương pháp này áp dụng được cho *bất kỳ* chương trình phân nhánh nào: Các biến $x$ có thể được kiểm tra theo bất kỳ thứ tự nào—nghĩa là, các chỉ số $v$ không nhất thiết phải giảm dần như trong một BDD; hơn nữa, một biến có thể được kiểm tra nhiều hơn một lần.

### Lan truyền đơn vị và tính ép buộc

Tính hiệu quả của một cách mã hóa phụ thuộc phần lớn vào mức độ mà cách mã hóa đó tránh được các phép gán bộ phận xấu cho các biến. Nếu chúng ta đang cố gắng mã hóa một điều kiện Boole $f(x_1, x_2, \ldots, x_n)$, và nếu các phép gán thử $x_1 \leftarrow 1$ và $x_2 \leftarrow 0$ làm cho $f$ bị sai bất kể giá trị của các biến từ $x_3$ đến $x_n$, chúng ta muốn bộ giải suy diễn ra sự kiện này ngay lập tức mà không cần rườm rà thêm, lý tưởng nhất là bằng lan truyền đơn vị ngay khi $x_1$ và $\bar{x}_2$ vừa được khẳng định. Với một bộ giải CDCL như Thuật toán C, một xung đột được nhận diện nhanh chóng đồng nghĩa với một mệnh đề học được tương đối ngắn—và đó là dấu ấn của sự tiến bộ. Thậm chí còn tốt hơn nữa sẽ là một tình huống trong đó việc lan truyền đơn vị, sau khi khẳng định $x_1$, đã ép buộc ngay $x_2$ phải đúng; và hơn thế nữa nếu lan truyền đơn vị sau $\bar{x}_2$ cũng sẽ ép buộc $\bar{x}_1$.

Những kịch bản như vậy không tương đương với nhau. Ví dụ, hãy xét các mệnh đề $F = (\bar{x}_1 \vee x_3) \wedge (\bar{x}_1 \vee x_2 \vee \bar{x}_3)$. Khi đó, sử dụng ký hiệu '$F \vdash_1 l$' để biểu thị rằng $F$ dẫn tới $l$ thông qua lan truyền đơn vị, ta có $F \mid x_1 \vdash_1 x_2$, nhưng $F \mid \bar{x}_2 \not\vdash_1 \bar{x}_1$. Và với các mệnh đề $G = (\bar{x}_1 \vee x_2 \vee x_3) \wedge (\bar{x}_1 \vee x_2 \vee \bar{x}_3)$ ta có $G \mid x_1 \mid \bar{x}_2 \vdash_1 \epsilon$ (xem Công thức (119)), nhưng $G \mid x_1 \not\vdash_1 x_2$ và $G \mid \bar{x}_2 \not\vdash_1 \bar{x}_1$.

Bây giờ hãy xét ràng buộc nhiều nhất một đơn giản trên chỉ ba biến: $f(x_1, x_2, x_3) = [x_1 + x_2 + x_3 \le 1]$. Chúng ta có thể cố gắng biểu diễn $f$ bằng cách tiến hành một cách bài bản theo các phương pháp được gợi ý ở trên, hoặc bằng cách xây dựng một mạch cho $f$ hoặc bằng cách xây dựng BDD của $f$. Phương án đầu tiên (xem bài tập 420) mang lại
$$
F = (x_1 \vee \bar{x}_2 \vee a_1) \wedge (\bar{x}_1 \vee x_2 \vee a_1) \wedge (x_1 \vee x_2 \vee \bar{a}_1) \wedge (\bar{x}_1 \vee \bar{x}_2) \wedge (\bar{x}_3 \vee \bar{a}_1); \tag{175}
$$
cách tiếp cận thứ hai (xem bài tập 421) dẫn đến một lời giải hơi khác một chút,
$$
G = (x_1 \vee a_4) \wedge (\bar{x}_1 \vee a_3) \wedge (\bar{a}_4 \vee \bar{x}_2 \vee a_2) \wedge (\bar{a}_3 \vee x_2 \vee a_2) \wedge (\bar{a}_3 \vee \bar{x}_2) \wedge (\bar{a}_2 \vee \bar{x}_3). \tag{176}
$$
Nhưng không có cách mã hóa nào trong hai cách này thực sự tốt, bởi vì $F \mid x_3 \not\vdash_1 \bar{x}_1$ và $G \mid x_3 \not\vdash_1 \bar{x}_1$. Tốt hơn nhiều là cách mã hóa mà chúng ta thu được từ lược đồ tổng quát của (18) và (19) trong trường hợp $n = 3$, $r = 1$, cụ thể là
$$
S = (\bar{a}_1 \vee a_2) \wedge (\bar{x}_1 \vee a_1) \wedge (\bar{x}_2 \vee a_2) \wedge (\bar{x}_2 \vee \bar{a}_1) \wedge (\bar{x}_3 \vee \bar{a}_2), \tag{177}
$$
trong đó $a_1$ và $a_2$ đại diện cho $s_1^1$ và $s_2^1$; hoặc cách mã hóa thu được từ (20) và (21),
$$
B = (\bar{x}_3 \vee a_1) \wedge (\bar{x}_2 \vee a_1) \wedge (\bar{x}_2 \vee \bar{x}_3) \wedge (\bar{a}_1 \vee \bar{x}_1), \tag{178}
$$
trong đó $a_1$ đại diện cho $b_1^2$. Với (177) hoặc (178), ta đều có $S \mid x_i \vdash_1 \bar{x}_j$ và $B \mid x_i \vdash_1 \bar{x}_j$ bằng lan truyền đơn vị bất cứ khi nào $i \ne j$. Và tất nhiên cách mã hóa hiển nhiên cho hàm $f$ cụ thể này là tốt nhất trong tất cả, bởi vì $n$ quá nhỏ:
$$
O = (\bar{x}_1 \vee \bar{x}_2) \wedge (\bar{x}_1 \vee \bar{x}_3) \wedge (\bar{x}_2 \vee \bar{x}_3). \tag{179}
$$

<!-- [Vol. 4B | Book Page 288 | PDF Page 308] -->
<a id="page-288"></a>

Giả sử $f(x_1, \ldots, x_n)$ là một hàm Boole được biểu diễn bởi một họ mệnh đề $F$, có thể liên quan đến các biến phụ trợ $\{a_1, \ldots, a_m\}$, như trong (170). Ta nói rằng $F$ là một biểu diễn *ép buộc* (forcing representation) nếu ta có
$$
F \mid L \vdash l \qquad \text{kéo theo} \qquad F \mid L \vdash_1 l \tag{180}
$$
bất cứ khi nào $L \cup l$ là một tập hợp các literal phân biệt ngặt nằm trong $\{x_1, \ldots, x_n, \bar{x}_1, \ldots, \bar{x}_n\}$. Nói cách khác, nếu phép gán bộ phận được biểu diễn bởi $L$ kéo theo một cách logic tính đúng của một literal khác $l$ nào đó, chúng ta đòi hỏi rằng chỉ riêng việc lan truyền đơn vị thôi cũng phải có khả năng suy diễn ra $l$ từ $F \mid L$. Các biến phụ trợ $\{a_1, \ldots, a_m\}$ được miễn trừ khỏi yêu cầu này; chỉ những sự ép buộc tiềm năng giữa các biến *chính* (primary variables) $\{x_1, \ldots, x_n\}$ mới được đòi hỏi là phải dễ dàng nhận diện khi chúng xảy ra.

(*Điểm kỹ thuật:* Nếu $F \mid L \vdash \epsilon$, nghĩa là $F \mid L$ không thỏa mãn được, thì ta ngầm có $F \mid L \vdash l$ đối với *mọi* literal $l$. Trong trường hợp như vậy (180) cho chúng ta biết rằng cả $F \mid L \vdash_1 l$ lẫn $F \mid L \vdash_1 \bar{l}$ đều đúng; do đó khi ấy $F \mid L$ có thể được chứng minh là không thỏa mãn được chỉ bằng lan truyền đơn vị.)

Chúng ta đã thấy rằng các mệnh đề $S$ và $B$ trong (177) và (178) có tính ép buộc đối với ràng buộc $[x_1 + x_2 + x_3 \le 1]$, nhưng các mệnh đề $F$ và $G$ trong (175) và (176) thì không. Thực tế, các mệnh đề của (18) và (19) vốn dẫn tới (177) *luôn luôn* có tính ép buộc, đối với ràng buộc lực lượng tổng quát $[x_1 + \cdots + x_n \le r]$; và các mệnh đề của (20) và (21) vốn dẫn tới (178) cũng vậy. (Xem các bài tập 429 và 430.) Hơn nữa, ràng buộc nhiều nhất một tổng quát $[x_1 + \cdots + x_n \le 1]$ có thể được biểu diễn hiệu quả hơn bằng $3(n - 2)$ mệnh đề nhị phân và $\lfloor(n - 3)/2\rfloor$ biến phụ trợ của Heule (bài tập 12), hoặc bằng khoảng $n\lg n$ mệnh đề nhị phân và chỉ $\lceil\lg n\rceil$ biến phụ trợ (bài tập 394); cả hai biểu diễn đó đều có tính ép buộc.

Nói chung, chúng ta rất vui khi biết càng sớm càng tốt thời điểm mà giá trị của một biến đã bị ép buộc bởi các giá trị khác, bởi vì các biến của một bài toán lớn thường tham gia vào nhiều ràng buộc cùng một lúc. Nếu chúng ta biết rằng $x$ không thể bằng 0 trong ràng buộc $f$, thì chúng ta thường có thể kết luận rằng một biến khác $y$ không thể bằng 1 trong một ràng buộc khác $g$, nếu $x$ xuất hiện trong cả $f$ lẫn $g$. Có rất nhiều sự phản hồi qua lại.

Mặt khác, việc sử dụng một biểu diễn lớn $F$ có tính ép buộc có thể còn tệ hơn so với việc sử dụng một biểu diễn nhỏ $G$ không có tính ép buộc, bởi vì các mệnh đề bổ sung có thể khiến một bộ giải SAT phải làm việc vất vả hơn. Sự đánh đổi ở đây rất tinh tế, và rất khó để dự đoán trước.

Mọi ràng buộc Boole $f(x_1, \ldots, x_n)$ đều có ít nhất một biểu diễn ép buộc không sử dụng biến phụ trợ nào. Thực vậy, thật dễ thấy rằng *dạng nguyên tố hội* (conjunctive prime form) $F$ của $f$—tức phép AND của tất cả các mệnh đề nguyên tố của $f$—có tính ép buộc.

Các biểu diễn nhỏ hơn cũng thường có tính ép buộc, ngay cả khi không có các biến phụ trợ. Ví dụ, ràng buộc đơn giản $[x_1 \ge x_2 \ge \cdots \ge x_n]$ có $\binom{n}{2}$ mệnh đề nguyên tố, cụ thể là $(x_j \vee \bar{x}_k)$ với $1 \le j < k \le n$; nhưng chỉ $n - 1$ trong số các mệnh đề đó, tức các trường hợp khi $k = j + 1$ như trong (164), là cần và đủ cho tính ép buộc. Bài tập 424 trình bày một ví dụ khác, ít nhiều mang tính ngẫu nhiên.

Trong trường hợp xấu nhất, mọi biểu diễn ép buộc của một số ràng buộc nhất định được biết là đều khổng lồ, ngay cả khi đưa thêm các biến phụ trợ vào (xem bài tập 428). Nhưng các bài tập 431–441 thảo luận nhiều ví dụ về các biểu diễn ép buộc hữu ích và giàu tính gợi mở mà chỉ đòi hỏi tương đối ít mệnh đề.

<!-- [Vol. 4B | Book Page 289 | PDF Page 309] -->
<a id="page-289"></a>

Tuy nhiên, chúng ta đã lướt qua một chi tiết kỹ thuật thú vị trong định nghĩa (180): Một kẻ láu cá thực sự có thể xây dựng một biểu diễn $F$ hoàn toàn vô dụng trong thực tế, mặc dù nó đáp ứng tất cả các tiêu chí đó về tính ép buộc. Ví dụ, giả sử $G(a_1, \ldots, a_m)$ là một họ mệnh đề thỏa mãn được—nhưng chỉ khi các biến phụ trợ $a_j$ được đặt thành những giá trị cực kỳ khó tìm. Khi đó ta có thể có $f(x_1) = x_1$ và $F = (x_1) \wedge G(a_1, \ldots, a_m)$(!). Khiếm khuyết này trong định nghĩa (180) lần đầu tiên được chỉ ra bởi M. Gwynne và O. Kullmann [arXiv:1406.7398 [cs.CC] (2014), 67 trang], những người cũng đã lần theo lịch sử của chủ đề này.

Để tránh một trục trặc như vậy, chúng ta ngầm giả sử rằng $F$ là một biểu diễn *trung thực* (honest representation) của $f$, theo nghĩa sau đây: Bất cứ khi nào $L$ là một tập hợp gồm $n$ literal đặc trưng đầy đủ cho một nghiệm $x_1 \ldots x_n$ của ràng buộc $f(x_1, \ldots, x_n) = 1$, *các mệnh đề $F \mid L$ phải dễ thỏa mãn*, khi sử dụng thuật toán SLUR của bài tập 444. Thuật toán đó hiệu quả bởi vì nó không quay lui. Tất cả các ví dụ trong các bài tập 439–444 đều vượt qua phép kiểm tra tính trung thực này; thực vậy, phép kiểm tra này tự động được vượt qua bất cứ khi nào mỗi mệnh đề của $F$ chứa nhiều nhất một biến phụ trợ bị phủ định.

Một số tác giả đã gợi ý rằng một bộ giải SAT chỉ nên phân nhánh trên các biến chính $x_i$, thay vì trên các biến phụ trợ $a_j$, bất cứ khi nào có thể. Nhưng một nghiên cứu sâu rộng của M. Järvisalo và I. Niemelä [*LNCS* **4741** (2007), 348–363; *J. Algorithms* **63** (2008), 90–113] đã chỉ ra rằng một sự hạn chế như vậy là không nên đối với Thuật toán C, và nó có thể dẫn đến sự suy giảm tốc độ nghiêm trọng.

### Phá vỡ đối xứng

Đôi khi chúng ta có thể đạt được sự tăng tốc khổng lồ bằng cách khai thác các tính đối xứng. Hãy xét, chẳng hạn, các mệnh đề cho việc xếp $m + 1$ con chim bồ câu vào $m$ cái chuồng, (106)–(107). Chúng ta đã thấy trong Bổ đề B và Định lý B rằng Thuật toán C và các phương pháp liên quan đến hợp giải khác không thể chứng minh tính không thỏa mãn được của các mệnh đề đó mà không thực hiện một số bước tăng theo hàm mũ khi $m$ tăng. Tuy nhiên, các mệnh đề này đối xứng đối với các con chim bồ câu; một cách độc lập, chúng cũng đối xứng đối với các cái chuồng: Nếu $\pi$ là một hoán vị bất kỳ của $\{0, 1, \ldots, m\}$ và nếu $\rho$ là một hoán vị bất kỳ của $\{1, 2, \ldots, m\}$, phép biến đổi $x_{jk} \mapsto x_{(j\pi)(k\rho)}$ với $0 \le j \le m$ và $1 \le k \le m$ giữ nguyên không đổi tập hợp các mệnh đề (106)–(107). Như vậy bài toán chuồng bồ câu có $(m + 1)!\,m!$ phép đối xứng.

Chúng ta sẽ chứng minh ở bên dưới rằng các phép đối xứng trên các cái chuồng cho phép ta giả sử một cách an toàn rằng các vectơ chiếm chỗ của chuồng được sắp thứ tự từ điển, cụ thể là
$$
x_{0k} x_{1k} \ldots x_{mk} \le x_{0(k+1)} x_{1(k+1)} \ldots x_{m(k+1)}, \quad \text{với } 1 \le k < m. \tag{181}
$$
Các ràng buộc này bảo toàn tính thỏa mãn được; và ta biết từ (169) rằng chúng dễ dàng được biểu diễn dưới dạng các mệnh đề. Nếu không có sự trợ giúp của các mệnh đề bổ sung như vậy, thời gian chạy của Thuật toán C tăng từ 19 megamem với $m = 7$ lên $177\text{ M}\mu$ với $m = 8$, rồi lên 3.5 gigamem và $86\text{ G}\mu$ với $m = 9$ và $10$. Nhưng với (181), cùng thuật toán đó chỉ ra tính không thỏa mãn được cho $m = 10$ chỉ sau 1 megamem; và cho $m = 20$ và $m = 30$ chỉ sau tương ứng $284\text{ M}\mu$ và $3.6\text{ G}\mu$.

Những kết quả thậm chí còn tốt hơn nữa xảy ra khi chúng ta sắp thứ tự các vectơ chiếm chỗ của *chim bồ câu*:
$$
x_{j1} x_{j2} \ldots x_{jm} \le x_{(j+1)1} x_{(j+1)2} \ldots x_{(j+1)m}, \quad \text{với } 0 \le j < m. \tag{182}
$$
Khi thêm các ràng buộc này vào (106) và (107), Thuật toán C giải quyết gọn trường hợp $m = 10$ chỉ trong 69 *kilo*mem. Nó thậm chí có thể xử lý $m = 100$ trong $133\text{ M}\mu$. Sự

<!-- [Vol. 4B | Book Page 290 | PDF Page 310] -->
<a id="page-290"></a>

cải tiến đáng kinh ngạc này đã đạt được bằng cách chỉ thêm $m^2 - m$ biến mới và $3m^2 - 2m$ mệnh đề mới vào $m^2 + m$ biến và $(m + 1) + (m^3 + m^2)/2$ mệnh đề ban đầu của (106) và (107). (Hơn nữa, lập luận biện minh cho (182) không hề "ăn gian" bằng cách viện dẫn nguyên lý chuồng bồ câu toán học ở phía sau hậu trường.)

Thực ra đó vẫn chưa phải là tất cả. Lý thuyết về đối xứng theo cột (xem bài tập 498) cũng cho chúng ta biết rằng ta được phép thêm $\binom{m}{2}$ mệnh đề nhị phân đơn giản
$$
(x_{(j-1)j} \vee \bar{x}_{(j-1)k}) \quad \text{với } 1 \le j < k \le m \tag{183}
$$
vào (106) và (107), thay cho (182). Nguyên lý này nhìn chung khá yếu; nhưng nó hóa ra lại phù hợp lý tưởng với những chú chim bồ câu: Nó làm giảm thời gian chạy cho $m = 100$ xuống chỉ còn 21 megamem, mặc dù nó không cần bất kỳ biến phụ trợ nào cả!

Tất nhiên trạng thái của (106)–(107) chưa bao giờ là điều đáng nghi ngờ. Các mệnh đề đó chỉ đóng vai trò như những bánh xe tập đi bởi sự đơn giản của chúng; chúng minh họa cho thực tế rằng tồn tại nhiều chiến lược phá vỡ đối xứng. Bây giờ chúng ta hãy chuyển sang một bài toán thú vị hơn, về cơ bản có cùng các phép đối xứng, nhưng với vai trò của chim bồ câu và chuồng được thay thế bởi "các điểm" và "các đường thẳng". Hãy xét một tập hợp gồm $m$ điểm và $n$ đường thẳng, trong đó mỗi đường thẳng là một tập con của các điểm; chúng ta sẽ yêu cầu không có hai điểm nào cùng xuất hiện trên nhiều hơn một đường thẳng. (Một cách tương đương, không có hai đường thẳng nào được cắt nhau tại nhiều hơn một điểm.) Một cấu hình như vậy có thể được gọi là *không chứa tứ giác* (quad-free), bởi vì nó tương đương với một ma trận nhị phân $m \times n$ $(x_{ij})$ không chứa "tứ giác" (quad) nào, cụ thể là không có ma trận con $2 \times 2$ nào gồm toàn các số 1; phần tử $x_{ij}$ có nghĩa là điểm $i$ thuộc đường thẳng $j$. Các ma trận không chứa tứ giác hiển nhiên được đặc trưng bởi $\binom{m}{2}\binom{n}{2}$ mệnh đề,
$$
(\bar{x}_{ij} \vee \bar{x}_{ij'} \vee \bar{x}_{i'j} \vee \bar{x}_{i'j'}), \quad \text{với } 1 \le i < i' \le m \text{ và } 1 \le j < j' \le n. \tag{184}
$$

Số lượng số 1 cực đại trong một ma trận $m \times n$ không chứa tứ giác là bao nhiêu? [Câu hỏi này, khi $m = n$, đã được đặt ra bởi K. Zarankiewicz, *Colloquium Mathematicæ* **2** (1951), 301, người cũng đã xem xét làm thế nào để tránh các ma trận con gồm toàn số 1 tổng quát hơn.] Hãy gọi giá trị đó là $Z(m, n) - 1$; khi đó $Z(m, n)$ là số $r$ nhỏ nhất sao cho mọi ma trận $m \times n$ có $r$ phần tử khác không đều chứa một tứ giác.

Thực ra chúng ta đã từng bắt gặp các ví dụ của bài toán này trước đây, nhưng dưới một hình thức ngụy trang. Ví dụ (xem bài tập 448), một hệ bộ ba Steiner trên $v$ đối tượng tồn tại khi và chỉ khi $v$ lẻ và có một ma trận không chứa tứ giác với $m = v$, $n = v(v - 1)/6$, và $r = v(v - 1)/2$. Các thiết kế khối tổ hợp khác cũng có những đặc trưng tương tự.

Bảng 5 hiển thị các giá trị của $Z(m, n)$ cho các trường hợp nhỏ. Những giá trị này đã được khám phá bằng các lập luận tổ hợp tinh tế, không có sự trợ giúp của máy tính; vì vậy thật bổ ích khi xem một bộ giải SAT có thể cạnh tranh tốt đến mức nào trước trí thông minh thực sự.

Trường hợp thú vị đầu tiên xảy ra khi $m = n = 8$: Người ta có thể đặt 24 quân đánh dấu lên một bàn cờ vua mà không tạo thành một tứ giác, nhưng $Z(8, 8) = 25$ quân đánh dấu là quá nhiều. Nếu chúng ta chỉ đơn giản thêm các ràng buộc lực lượng $\sum_{i=1}^m \sum_{j=1}^n x_{ij} \ge r$ vào (184), Thuật toán C sẽ nhanh chóng tìm thấy một nghiệm khi $m = n = 8$ và $r = 24$. Nhưng nó bị sa lầy khi $r = 25$, đòi hỏi khoảng 10 teramem để chỉ ra tính không thỏa mãn được.

May mắn thay, chúng ta có thể tận dụng $m!\,n!$ phép đối xứng, giúp hoán vị các hàng và các cột mà không làm ảnh hưởng đến các tứ giác. Bài tập 495 chỉ ra rằng những phép đối xứng đó

<!-- [Vol. 4B | Book Page 291 | PDF Page 311] -->
<a id="page-291"></a>

### Bảng 5
$Z(m, n)$, SỐ LƯỢNG SỐ 1 TỐI THIỂU LÀM CHO (184) KHÔNG THỎA MÃN ĐƯỢC

| | $n=2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ | $21$ | $22$ | $23$ | $24$ | $25$ | $26$ | $27$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $m=2$: | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 |
| $m=3$: | 5 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 |
| $m=4$: | 6 | 8 | 10 | 11 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 |
| $m=5$: | 7 | 9 | 11 | 13 | 15 | 16 | 18 | 19 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 |
| $m=6$: | 8 | 10 | 13 | 15 | 17 | 19 | 20 | 22 | 23 | 25 | 26 | 28 | 29 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 |
| $m=7$: | 9 | 11 | 14 | 16 | 19 | 22 | 23 | 25 | 26 | 28 | 29 | 31 | 32 | 34 | 35 | 37 | 38 | 40 | 41 | 43 | 44 | 45 | 46 | 47 | 48 | 49 |
| $m=8$: | 10 | 12 | 15 | 18 | 20 | 23 | 25 | 27 | 29 | 31 | 33 | 34 | 36 | 37 | 39 | 40 | 42 | 43 | 45 | 46 | 48 | 49 | 51 | 52 | 54 | 55 |
| $m=9$: | 11 | 13 | 16 | 19 | 22 | 25 | 27 | 30 | 32 | 34 | 37 | 38 | 40 | 41 | 43 | 44 | 46 | 47 | 49 | 50 | 52 | 53 | 55 | 56 | 58 | 59 |
| $m=10$: | 12 | 14 | 17 | 21 | 23 | 26 | 29 | 32 | 35 | 37 | 40 | 41 | 43 | 45 | 47 | 48 | 50 | 52 | 53 | 55 | 56 | 58 | 59 | 61 | 62 | 64 |
| $m=11$: | 13 | 15 | 18 | 22 | 25 | 28 | 31 | 34 | 37 | 40 | 43 | 45 | 46 | 48 | 51 | 52 | 54 | 56 | 58 | 60 | 61 | 63 | 64 | 66 | 67 | 69 |
| $m=12$: | 14 | 16 | 19 | 23 | 26 | 29 | 33 | 37 | 40 | 43 | 46 | 49 | 50 | 52 | 54 | 56 | 58 | 61 | 62 | 64 | 66 | 67 | 69 | 71 | 73 | 74 |
| $m=13$: | 15 | 17 | 20 | 24 | 28 | 31 | 34 | 38 | 41 | 45 | 49 | 53 | 54 | 56 | 58 | 60 | 62 | 65 | 67 | 68 | 80 | 72 | 74 | 76 | 79 | 80 |
| $m=14$: | 16 | 18 | 21 | 25 | 29 | 32 | 36 | 40 | 43 | 46 | 50 | 54 | 57 | 59 | 61 | 64 | 66 | 69 | 71 | 73 | 74 | 76 | 79 | 81 | 83 | 85 |
| $m=15$: | 17 | 19 | 22 | 26 | 31 | 34 | 37 | 41 | 45 | 48 | 52 | 56 | 59 | 62 | 65 | 68 | 70 | 73 | 76 | 78 | 79 | 81 | 83 | 86 | 87 | 89 |
| $m=16$: | 18 | 20 | 23 | 27 | 32 | 35 | 39 | 43 | 47 | 51 | 54 | 58 | 61 | 65 | 68 | 71 | 74 | 77 | 81 | 82 | 84 | 86 | 88 | 91 | 92 | 94 |

[*Tài liệu tham khảo:* R. K. Guy, trong *Theory of Graphs*, Tihany 1966, biên tập bởi Erdős và Katona (Academic Press, 1968), 119–150; R. J. Nowakowski, Luận án Tiến sĩ (Univ. of Calgary, 1978), 202.]

cho phép chúng ta thêm các ràng buộc từ điển
$$
\begin{aligned}
x_{i1} x_{i2} \ldots x_{in} &\ge x_{(i+1)1} x_{(i+1)2} \ldots x_{(i+1)n}, \quad \text{với } 1 \le i < m; \tag{185} \\
x_{1j} x_{2j} \ldots x_{mj} &\ge x_{1(j+1)} x_{2(j+1)} \ldots x_{m(j+1)}, \quad \text{với } 1 \le j < n. \tag{186}
\end{aligned}
$$
(Thứ tự tăng dần, với '$\le$' thay cho '$\ge$', cũng có thể được sử dụng, nhưng thứ tự giảm dần hóa ra lại tốt hơn; xem bài tập 497.) Thời gian chạy để chứng minh tính không thỏa mãn được khi $r = 25$ giờ đây giảm đi một cách ngoạn mục, xuống chỉ còn khoảng 50 megamem. Và nó giảm xuống còn $48\text{ M}\mu$ nếu các ràng buộc từ điển được rút ngắn để chỉ xét 4 phần tử đầu tiên của một hàng hoặc một cột, thay vì kiểm tra cả 8 phần tử.

Các ràng buộc của (185) và (186) cũng hữu ích trong các bài toán thỏa mãn được—không phải trong trường hợp dễ $m = n = 8$, khi chúng không cần thiết, mà chẳng hạn trong trường hợp $m = n = 13$ khi $r = 52$: Khi đó chúng dẫn dắt Thuật toán C tới một nghiệm sau khoảng 200 gigamem, trong khi nó cần hơn 18 teramem để tìm ra một nghiệm nếu không có sự trợ giúp như vậy. (Xem bài tập 449.)

### Các ánh xạ bảo toàn tính thỏa mãn được

Bây giờ chúng ta hãy tiến tới lý thuyết phá vỡ đối xứng đã hứa. Trên thực tế, chúng ta sẽ làm nhiều hơn thế: Đối xứng nói về các *hoán vị* bảo toàn các tính chất cấu trúc, nhưng thay vào đó chúng ta sẽ xem xét các *ánh xạ* tùy ý. Các ánh xạ tổng quát hơn các hoán vị, bởi vì chúng không nhất thiết phải khả nghịch. Nếu $x = x_1 \ldots x_n$ là một nghiệm tiềm năng bất kỳ cho một bài toán thỏa mãn được, lý thuyết của chúng ta dựa trên các phép biến đổi $\tau$ ánh xạ $x \mapsto x\tau = x'_1 \ldots x'_n$, trong đó $x\tau$ được yêu cầu phải là một nghiệm bất cứ khi nào $x$ là một nghiệm.

Nói cách khác, nếu $F$ là một họ mệnh đề trên $n$ biến và nếu $f(x) = [x\text{ thỏa mãn }F]$, thì chúng ta quan tâm đến tất cả các ánh xạ $\tau$ mà đối với chúng $f(x) \le f(x\tau)$. Một ánh xạ như vậy theo quy ước được gọi là một *tự đồng cấu* (endomorphism) của các nghiệm.\* Nếu một

---
\* Từ này trong tiếng Anh ("endomorphism") hơi dài dòng khó đọc một chút. Nhưng nói "tự đồng cấu" vẫn dễ hơn là nói "phép biến đổi bảo toàn tính thỏa mãn được", và bạn có thể dùng nó để gây ấn tượng với bạn bè. Thuật ngữ "đối xứng có điều kiện" (conditional symmetry) cũng đã được một vài tác giả sử dụng trong các trường hợp đặc biệt.

<!-- [Vol. 4B | Book Page 292 | PDF Page 312] -->
<a id="page-292"></a>

tự đồng cấu $\tau$ thực sự là một hoán vị, nó được gọi là một *tự đẳng cấu* (automorphism). Do đó, nếu có $K$ nghiệm cho bài toán, trong tổng số $N = 2^n$ khả năng, thì tổng số ánh xạ là $N^N$; tổng số tự đồng cấu là $K^K N^{N-K}$; và tổng số tự đẳng cấu là $K!\,(N - K)!$.

Lưu ý rằng chúng ta không yêu cầu $f(x)$ phải hoàn toàn bằng $f(x\tau)$. Một tự đồng cấu được phép ánh xạ một cấu hình không phải nghiệm thành một nghiệm, và chỉ có $K^K (N - K)^{N-K}$ ánh xạ thỏa mãn tính chất mạnh hơn kia. Mặt khác, các tự đẳng cấu luôn luôn *thực sự* thỏa mãn $f(x) = f(x\tau)$; xem bài tập 454.

Chẳng hạn, dưới đây là một ánh xạ ít nhiều mang tính ngẫu nhiên khi $n = 4$:

![Equation (187): Random mapping when n = 4](../../assets/vol4b/eq_7_2_2_2_187.png)
$$
\tag{187}
$$

Các bài tập 455 và 456 thảo luận các tự đồng cấu tiềm năng của ánh xạ này.

Nói chung sẽ có một hoặc nhiều *chu trình* (cycles), và mỗi phần tử của một chu trình là gốc của một cây định hướng dẫn tới nó. Ví dụ, các chu trình của (187) là $(0011)$, $(1010\ 0101\ 0110)$, và $(1000)$.

Một vài tự đồng cấu khác nhau $\tau_1$, $\tau_2$, $\ldots$, $\tau_p$ thường được biết trước. Trong những trường hợp như vậy, thật hữu ích khi hình dung đồ thị có hướng với $2^n$ đỉnh có các cung đi từ mỗi đỉnh $x$ tới các đỉnh kế tiếp của nó là $x\tau_1$, $x\tau_2$, $\ldots$, $x\tau_p$. Đồ thị có hướng này sẽ có một hoặc nhiều *thành phần đích* (sink components), tức là các thành phần liên thông mạnh $Y$ mà từ đó không có lối thoát: Nếu $x \in Y$ thì $x\tau_k \in Y$ với $1 \le k \le p$. (Trong trường hợp đặc biệt khi mỗi $\tau_k$ là một tự đẳng cấu, các thành phần đích theo truyền thống được gọi là các *quỹ đạo* (orbits) của nhóm tự đẳng cấu.) Khi $p = 1$, một thành phần đích chính là một chu trình.

Các mệnh đề $F$ là thỏa mãn được khi và chỉ khi $f(x) = 1$ với ít nhất một $x$. Một $x$ như vậy sẽ dẫn tới ít nhất một thành phần đích $Y$, mà tất cả các phần tử của nó đều sẽ thỏa mãn $f(y) = 1$. Do đó chỉ cần kiểm tra tính thỏa mãn được bằng cách kiểm tra duy nhất một phần tử $y$ trong mỗi thành phần đích $Y$, để xem liệu $f(y) = 1$ hay không.

Hãy xét một bài toán đơn giản dựa trên "độ quét" (sweep) của một ma trận $m \times n$ $X = (x_{ij})$, tức là tổng đường chéo lớn nhất của bất kỳ ma trận con $t \times t$ nào:
$$
\operatorname{sweep}(X) = \max_{\substack{1 \le i_1 < i_2 < \cdots < i_t \le m \\ 1 \le j_1 < j_2 < \cdots < j_t \le n}} (x_{i_1 j_1} + x_{i_2 j_2} + \cdots + x_{i_t j_t}). \tag{188}
$$
Khi $X$ là ma trận nhị phân, $\operatorname{sweep}(X)$ là độ dài của đường đi xuống dưới và sang phải dài nhất đi qua các số 1 của nó. Chúng ta có thể sử dụng tính thỏa mãn được để quyết định xem liệu một ma trận như vậy có tồn tại với $\operatorname{sweep}(X) \le k$ và $\sum_{i=1}^m \sum_{j=1}^n x_{ij} \ge r$ hay không, khi biết $m$, $n$, $k$, và $r$; các mệnh đề phù hợp được chỉ ra trong bài tập 460. Một nghiệm với $m = n = 10$, $k = 3$, và $r = 51$ xuất hiện ở bên phải: Nó có 51 số 1, nhưng không có bốn số 1 nào trong số chúng nằm trên một đường đi đơn điệu theo hướng đông nam.

```text
0000111111
0000100011
0000100111
0001101101
0111111001
1111100001
1010000011
1010000010
1110111110
1111100000
```

Bài toán này có $2^{mn}$ ma trận ứng cử viên $X$, và các thử nghiệm với $m$ và $n$ nhỏ gợi ý một vài tự đồng cấu có thể được áp dụng cho các ứng cử viên như vậy mà không làm tăng độ quét.
- $\tau_1$: Nếu $x_{ij} = 1$ và $x_{i(j+1)} = 0$, và nếu $x_{i'j} = 0$ với $1 \le i' < i$, chúng ta có thể đặt $x_{ij} \leftarrow 0$ và $x_{i(j+1)} \leftarrow 1$.
- $\tau_2$: Nếu $x_{ij} = 1$ và $x_{(i+1)j} = 0$, và nếu $x_{ij'} = 0$ với $1 \le j' < j$, chúng ta có thể đặt $x_{ij} \leftarrow 0$ và $x_{(i+1)j} \leftarrow 1$.

<!-- [Vol. 4B | Book Page 293 | PDF Page 313] -->
<a id="page-293"></a>

- $\tau_3$: Nếu ma trận con $2 \times 2$ ở các hàng $\{i, i + 1\}$ và các cột $\{j, j + 1\}$ là $\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}$, chúng ta có thể đổi nó thành $\begin{smallmatrix} 0 & 1 \\ 1 & 1 \end{smallmatrix}$.

Các phép biến đổi này được chứng minh là đúng đắn trong bài tập 462. Đôi khi chúng có thể áp dụng được cho một vài $i$ và $j$ khác nhau; chẳng hạn, $\tau_3$ có thể được sử dụng để thay đổi bất kỳ ma trận con nào trong tám ma trận con $2 \times 2$ khác nhau ở nghiệm ví dụ. Trong những trường hợp như vậy, chúng ta đưa ra một quyết định tùy ý, bằng cách chọn (chẳng hạn) $i$ và $j$ nhỏ nhất có thể theo thứ tự từ điển.

Các mệnh đề mã hóa bài toán này có các biến phụ trợ bên cạnh $x_{ij}$; nhưng chúng ta có thể bỏ qua các biến phụ trợ khi lập luận về các tự đồng cấu.

Mỗi tự đồng cấu trong số này hoặc giữ nguyên $X$ không đổi hoặc thay thế nó bằng một ma trận *nhỏ hơn* theo thứ tự từ điển. *Do đó các thành phần đích của $\{\tau_1, \tau_2, \tau_3\}$ bao gồm các ma trận $X$ là điểm bất động của cả ba phép biến đổi.* Vì vậy chúng ta được phép nối thêm các mệnh đề bổ sung, phát biểu rằng không có phép biến đổi nào trong $\tau_1$, $\tau_2$, hay $\tau_3$ là có thể áp dụng được. Chẳng hạn, phép biến đổi $\tau_3$ bị loại trừ bởi các mệnh đề
$$
\bigwedge_{i=1}^{m-1} \bigwedge_{j=1}^{n-1} (\bar{x}_{ij} \vee \bar{x}_{i(j+1)} \vee \bar{x}_{(i+1)j} \vee x_{(i+1)(j+1)}), \tag{189}
$$
vốn phát biểu rằng ma trận con $\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}$ không xuất hiện. Các mệnh đề cho $\tau_1$ và $\tau_2$ chỉ phức tạp hơn một chút (xem bài tập 461).

Các mệnh đề bổ sung này mang lại những câu trả lời thú vị trong các thực thể thỏa mãn được, mặc dù chúng không thực sự giúp ích về mặt thời gian chạy. Mặt khác, chúng lại thành công một cách ngoạn mục khi bài toán là *không* thỏa mãn được.

Ví dụ, chúng ta có thể chỉ ra, mà không cần đến các tự đồng cấu, rằng trường hợp $m = n = 10$, $k = 3$, $r = 52$ là bất khả thi, và do đó bất kỳ nghiệm nào cho $r = 51$ đều là tối ưu; Thuật toán C chứng minh điều này sau khoảng 16 gigamem công việc. Việc thêm các mệnh đề cho $\tau_1$ và $\tau_2$, nhưng không thêm $\tau_3$, làm tăng thời gian chạy lên $23\text{ G}\mu$; mặt khác, các mệnh đề cho $\tau_3$ mà không có $\tau_1$ hay $\tau_2$ lại làm giảm nó xuống còn $6\text{ G}\mu$. Tuy nhiên, khi chúng ta sử dụng đồng thời cả ba tự đồng cấu, thời gian chạy để chứng minh tính không thỏa mãn được giảm xuống chỉ còn 3.5 *mega*mem, tức là tăng tốc hơn 4500 lần.

Thậm chí còn tuyệt vời hơn nữa là thực tế rằng các điểm bất động của $\{\tau_1, \tau_2, \tau_3\}$ thực sự có một dạng cực kỳ đơn giản—xem bài tập 463—mà từ đó chúng ta có thể dễ dàng xác định câu trả lời bằng tay, mà không cần chạy máy chút nào! Các thử nghiệm máy tính đã giúp chúng ta đoán ra kết quả này; nhưng một khi đã chứng minh được nó, chúng ta đã giải quyết được vô hạn trường hợp chỉ trong một nhát cắt. Lý thuyết và thực hành có tính cộng hưởng với nhau.

Một ví dụ thú vị khác nảy sinh khi chúng ta muốn kiểm tra xem một đồ thị cho trước có *ghép cặp hoàn hảo* (perfect matching) hay không, tức là một tập hợp các cạnh không chồng lấn chạm vào mỗi đỉnh đúng một lần. Chúng ta sẽ thảo luận các thuật toán đẹp đẽ và hiệu quả cho bài toán này trong các Mục 7.5.1 và 7.5.5; nhưng thật thú vị khi xem một bộ giải SAT ngây thơ có thể cạnh tranh tốt đến mức nào với những phương pháp đó.

Ghép cặp hoàn hảo có thể dễ dàng biểu diễn thành một bài toán SAT mà các biến của nó được gọi là '$uv$', một biến cho mỗi cạnh $u \mathrel{\text{---}} v$. Các biến '$uv$' và '$vu$' là đồng nhất với nhau. Bất cứ khi nào đồ thị chứa một chu trình độ dài 4 là $v_0 \mathrel{\text{---}} v_1 \mathrel{\text{---}} v_2 \mathrel{\text{---}} v_3 \mathrel{\text{---}} v_0$, chúng ta có thể đưa hai cạnh của nó $\{v_0 v_1, v_2 v_3\}$ vào bộ ghép cặp; nhưng chúng ta cũng hoàn toàn có thể đưa $\{v_1 v_2, v_3 v_0\}$ vào để thay thế. Như vậy có một tự đồng cấu nói rằng, "Nếu $v_0 v_1 = v_2 v_3 = 1$ (do đó $v_1 v_2 = v_3 v_0 = 0$), hãy đặt $v_0 v_1 \leftarrow v_2 v_3 \leftarrow 0$ và $v_1 v_2 \leftarrow v_3 v_0 \leftarrow 1$."

<!-- [Vol. 4B | Book Page 294 | PDF Page 314] -->
<a id="page-294"></a>

Và chúng ta có thể đẩy ý tưởng này đi xa hơn: Giả sử các cạnh được sắp thứ tự toàn phần theo một kiểu tùy ý nào đó, và với mỗi cạnh $uv$ hãy xét tất cả các chu trình độ dài 4 mà trong đó $uv$ là cạnh lớn nhất. Nói cách khác, chúng ta xét tất cả các chu trình có dạng $u \mathrel{\text{---}} v \mathrel{\text{---}} u' \mathrel{\text{---}} v' \mathrel{\text{---}} u$ trong đó $vu'$, $u'v'$, $v'u$ đều đứng trước $uv$ trong thứ tự đó. Nếu có bất kỳ chu trình nào như vậy tồn tại, hãy chọn tùy ý một chu trình trong số chúng, và đặt $\tau_{uv}$ là một trong hai tự đồng cấu:
$$
\begin{aligned}
\tau_{uv}^-&:\ \text{"Nếu } uv = u'v' = 1\text{, đặt } uv \leftarrow u'v' \leftarrow 0 \text{ và } vu' \leftarrow v'u \leftarrow 1\text{."} \\
\tau_{uv}^+&:\ \text{"Nếu } vu' = v'u = 1\text{, đặt } uv \leftarrow u'v' \leftarrow 1 \text{ và } vu' \leftarrow v'u \leftarrow 0\text{."}
\end{aligned}
$$
Hoặc $\tau_{uv}^-$ hoặc $\tau_{uv}^+$ được quy định cho mỗi $uv$. Bài tập 465 chứng minh rằng một ghép cặp hoàn hảo nằm trong thành phần đích của bất kỳ họ tự đồng cấu nào như vậy khi và chỉ khi nó là điểm bất động của tất cả chúng. Do đó chúng ta chỉ cần tìm kiếm các điểm bất động.

Ví dụ, hãy xét bài toán lát kín một bảng $m \times n$ bằng các quân đôminô. Đây là bài toán tìm một ghép cặp hoàn hảo trên đồ thị lưới $P_m \mathbin{\square} P_n$. Đồ thị có $mn$ đỉnh $(i, j)$, với $m(n - 1)$ cạnh "ngang" $h_{ij}$ nối từ $(i, j)$ tới $(i, j + 1)$ và $(m - 1)n$ cạnh "dọc" $v_{ij}$ nối từ $(i, j)$ tới $(i + 1, j)$. Nó có đúng $(m - 1)(n - 1)$ chu trình độ dài 4; và nếu chúng ta đánh số các cạnh từ trái sang phải, không có hai chu trình độ dài 4 nào có cùng cạnh lớn nhất. Do đó chúng ta có thể xây dựng $(m - 1)(n - 1)$ tự đồng cấu, trong mỗi tự đồng cấu đó ta tự do quyết định xem có cho phép một chu trình cụ thể được lấp đầy bởi hai quân đôminô nằm ngang hay bởi hai quân đôminô nằm dọc.

Hãy quy định rằng $h_{ij}$ và $h_{(i+1)j}$ chỉ được phép đi cùng nhau khi $i + j$ lẻ; $v_{ij}$ và $v_{i(j+1)}$ chỉ được phép đi cùng nhau khi $i + j$ chẵn. Chín tự đồng cấu khi $m = n = 4$ lúc này là

![Equation (190): Nine endomorphisms for 4x4 domino coverings](../../assets/vol4b/eq_7_2_2_2_190.png)
$$
\tag{190}
$$

Và không khó để thấy rằng chỉ có *một* cách lát đôminô $4 \times 4$ là bất động dưới cả chín phép biến đổi. Thực vậy (bài tập 466), nghiệm hóa ra là duy nhất đối với *mọi* $m$ và $n$.

Bài toán nổi tiếng về "bàn cờ bị cắt xén" (mutilated chessboard) yêu cầu tìm một cách lát đôminô khi hai ô ở hai góc đối diện đã bị cắt bỏ. Bài toán này là không thỏa mãn được khi $m$ và $n$ đều chẵn, theo bài tập 7.1.4–213. Nhưng một bộ giải SAT không thể phát hiện ra sự kiện này một cách nhanh chóng chỉ từ các mệnh đề, bởi vì có rất nhiều cách để tiến tới khá gần một nghiệm; xem phần thảo luận ngay sau 7.1.4–(130). [Thực tế, S. Dantchev và S. Riis, trong *FOCS* **42** (2001), 220–229, đã chứng minh rằng mọi bác bỏ hợp giải của các mệnh đề này đều đòi hỏi $2^{\Omega(n)}$ bước.]

Khi Thuật toán C được giao các bàn cờ bị cắt xén có kích thước $6 \times 6$, $8 \times 8$, $10 \times 10$, $\ldots$, $16 \times 16$, nó cần tương ứng khoảng $55\text{ K}\mu$, $1.4\text{ M}\mu$, $31\text{ M}\mu$, $668\text{ M}\mu$, $16.5\text{ G}\mu$, và $.91\text{ T}\mu$ (tức là *tera*mem) để chứng minh tính không thỏa mãn được. Tuy nhiên, các tự đồng cấu chẵn-lẻ được đại diện bởi (190) đã đến giải cứu chúng ta: Chúng thu hẹp không gian tìm kiếm một cách ngoạn mục, làm giảm các thời gian chạy tương ứng xuống chỉ còn $15\text{ K}\mu$, $60\text{ K}\mu$, $135\text{ K}\mu$, $250\text{ K}\mu$, $470\text{ K}\mu$, $690\text{ K}\mu$ (tức là *kilo*mem). Chúng thậm chí có thể kiểm chứng tính không thỏa mãn được của một cách phủ đôminô trên bàn cờ $256 \times 256$ bị cắt xén sau chưa đầy $4.2\text{ G}\mu$ tính toán, thể hiện tốc độ tăng trưởng xấp xỉ $O(n^3)$.

<!-- [Vol. 4B | Book Page 295 | PDF Page 315] -->
<a id="page-295"></a>

Các tự đồng cấu cũng có thể tăng tốc việc giải SAT theo một cách quan trọng khác:

**Định lý E.** *Cho $p_1 p_2 \ldots p_n$ là một hoán vị bất kỳ của $\{1, 2, \ldots, n\}$. Nếu hàm Boole $f(x_1, x_2, \ldots, x_n)$ là thỏa mãn được, thì nó có một nghiệm sao cho $x_{p_1} x_{p_2} \ldots x_{p_n}$ nhỏ hơn hoặc bằng $x'_{p_1} x'_{p_2} \ldots x'_{p_n}$ theo thứ tự từ điển đối với mọi tự đồng cấu của $f$ biến $x_1 x_2 \ldots x_n \mapsto x'_1 x'_2 \ldots x'_n$.*

*Chứng minh.* Nghiệm nhỏ nhất theo thứ tự từ điển của $f$ có tính chất này. $\blacksquare$

Có lẽ chúng ta không nên gọi đây là một "định lý"; nó là một hệ quả hiển nhiên của việc các tự đồng cấu luôn ánh xạ các nghiệm thành các nghiệm. Nhưng nó xứng đáng được ghi nhớ và đặt lên một vị trí trang trọng nào đó, bởi vì chúng ta sẽ thấy rằng nó có nhiều ứng dụng hữu ích.

Định lý E là một tin cực kỳ tốt lành, ít nhất là về mặt tiềm năng, bởi vì mọi hàm Boole đều có một số lượng *khổng lồ* các tự đồng cấu. (Xem bài tập 457.) Mặt khác, có một điểm vướng mắc: Chúng ta hầu như không bao giờ *biết* bất kỳ tự đồng cấu nào trong số đó cho đến tận sau khi chúng ta đã giải xong bài toán! Tuy vậy, bất cứ khi nào chúng ta *tình cờ* biết được một trong vô số các tự đồng cấu không tầm thường đang tồn tại, chúng ta đều được phép thêm các mệnh đề giúp thu hẹp việc tìm kiếm. Luôn luôn có một nghiệm "dẫn đầu từ điển" (lex-leader) thỏa mãn $x_1 x_2 \ldots x_n \le x'_1 x'_2 \ldots x'_n$, nếu thực sự có ít nhất một nghiệm.

Một khó khăn thứ hai làm giảm bớt phần nào hào quang của Định lý E là thực tế rằng hầu hết các tự đồng cấu đều quá phức tạp để có thể biểu diễn gọn gàng dưới dạng các mệnh đề. Thứ mà chúng ta thực sự mong muốn là một tự đồng cấu vừa đẹp lại vừa đơn giản, sao cho việc sắp thứ tự từ điển cũng đơn giản tương đương.

May mắn thay, những tự đồng cấu như vậy thường có sẵn; trên thực tế, chúng thường là các *tự đẳng cấu*—các phép đối xứng của bài toán—được định nghĩa bởi các *hoán vị có dấu* (signed permutations) của các biến. Một hoán vị có dấu biểu diễn phép toán hoán vị các biến và/hoặc lấy phần bù của chúng; ví dụ, hoán vị có dấu '$\bar{4} 1 3 \bar{2}$' đại diện cho ánh xạ $(x_1, x_2, x_3, x_4) \mapsto (x_{\bar{4}}, x_1, x_3, x_{\bar{2}}) = (\bar{x}_4, x_1, x_3, \bar{x}_2)$. Phép toán này biến đổi các trạng thái theo một cách đều đặn hơn nhiều so với (187):

![Equation (191): State transformation under signed permutation](../../assets/vol4b/eq_7_2_2_2_191.png)
$$
\tag{191}
$$

Nếu $\sigma$ đưa literal $u$ thành $v$, ta viết $u\sigma = v$; và trong những trường hợp như vậy $\sigma$ cũng đưa $\bar{u}$ thành $\bar{v}$. Như vậy ta luôn có $\bar{u}\sigma = \overline{u\sigma}$. Chúng ta cũng viết $x\sigma$ cho kết quả của việc áp dụng $\sigma$ lên một dãy $x$ gồm các literal; ví dụ, $(x_1, x_2, x_3, x_4)\sigma = (\bar{x}_4, x_1, x_3, \bar{x}_2)$. Ánh xạ này là một phép đối xứng hay tự đẳng cấu của $f(x)$ khi và chỉ khi $f(x) = f(x\sigma)$ với mọi $x$. Các bài tập 474 và 475 thảo luận các tính chất cơ bản của những phép đối xứng như vậy; xem thêm bài tập 7.2.1.2–20.

Lưu ý rằng một hoán vị có dấu có thể được xem như một hoán vị không dấu của $2n$ literal $\{x_1, \ldots, x_n, \bar{x}_1, \ldots, \bar{x}_n\}$, và với tư cách đó nó có thể được viết thành tích của các chu trình. Chẳng hạn, phép đối xứng $\bar{4} 1 3 \bar{2}$ tương ứng với các chu trình $(1 \bar{4} 2)(\bar{1} 4 \bar{2})(3)(\bar{3})$. Chúng ta có thể nhân các hoán vị có dấu bằng cách nhân các chu trình này theo cách thông thường, giống hệt như trong Mục 1.3.3.

Tích $\sigma\tau$ của hai phép đối xứng $\sigma$ và $\tau$ luôn là một phép đối xứng. Do đó nói riêng, nếu $\sigma$ là một phép đối xứng bất kỳ, thì các lũy thừa của nó là $\sigma^2$, $\sigma^3$, v.v. cũng vậy. Ta nói rằng $\sigma$ có cấp $r$ nếu $\sigma$, $\sigma^2$, $\ldots$, $\sigma^r$ phân biệt và $\sigma^r$ là phép đồng nhất. Một hoán vị có dấu

<!-- [Vol. 4B | Book Page 296 | PDF Page 316] -->
<a id="page-296"></a>

có cấp 1 hoặc 2 được gọi là một *phép đối hợp có dấu* (signed involution); trường hợp đặc biệt quan trọng này nảy sinh khi và chỉ khi $\sigma$ là nghịch đảo của chính nó ($\sigma^2 = 1$).

Rõ ràng làm việc với các hoán vị của $2n$ literal sẽ dễ hơn là làm việc với các hoán vị của $2^n$ trạng thái $x_1 \ldots x_n$. Ưu điểm chính của một hoán vị có dấu $\sigma$ là chúng ta có thể kiểm tra xem liệu $\sigma$ có bảo toàn họ mệnh đề $F$ trong một bài toán thỏa mãn được hay không. Nếu có, chúng ta có thể chắc chắn rằng $\sigma$ cũng là một tự đẳng cấu khi nó tác động lên tất cả $2^n$ trạng thái. (Xem bài tập 492.)

Hãy quay lại ví dụ *waerden*$(3, 10; 97)$ mà chúng ta đã thường xuyên thảo luận ở trên. Các mệnh đề này có một phép đối xứng hiển nhiên, biến $x_1 x_2 \ldots x_{97} \mapsto x_{97} x_{96} \ldots x_1$. Nếu chúng ta không phá vỡ đối xứng này, Thuật toán C thường kiểm chứng tính không thỏa mãn được sau khoảng $530\text{ M}\mu$ tính toán. Bây giờ Định lý E cho chúng ta biết rằng ta cũng có thể khẳng định rằng $x_1 x_2 x_3 \le x_{97} x_{96} x_{95}$, chẳng hạn; nhưng bộ phá vỡ đối xứng đó thực sự chẳng giúp ích được gì cả, bởi vì $x_1$ có rất ít ảnh hưởng lên $x_{97}$. Tuy nhiên, may mắn thay, Định lý E cho phép chúng ta chọn *bất kỳ* hoán vị $p_1 p_2 \ldots p_n$ nào để làm cơ sở cho các phép so sánh từ điển. Ví dụ, chúng ta có thể khẳng định rằng $x_{48} x_{47} x_{46} \ldots \le x_{50} x_{51} x_{52} \ldots$—miễn là chúng ta không *đồng thời* yêu cầu $x_1 x_2 x_3 \ldots \le x_{97} x_{96} x_{95} \ldots\,$. (Phải sử dụng một thứ tự toàn cục cố định duy nhất, nhưng các tự đồng cấu thì có thể tùy ý.)

Ngay cả khẳng định đơn giản rằng $x_{48} \le x_{50}$, tức là mệnh đề '$\overline{48}\ 50$', cũng đã cắt giảm thời gian chạy xuống còn khoảng $410\text{ M}\mu$, bởi vì mệnh đề mới này kết hợp rất ăn ý với các mệnh đề hiện có $46\ 48\ 50$, $48\ 49\ 50$, $48\ 50\ 52$ để tạo ra các mệnh đề nhị phân hữu ích $46\ 50$, $49\ 50$, $50\ 52$. Nếu chúng ta đi xa hơn và khẳng định rằng $x_{48} x_{47} \le x_{50} x_{51}$, thời gian chạy cải thiện xuống còn $345\text{ M}\mu$. Và các bước tiếp theo $x_{48} x_{47} x_{46} \le x_{50} x_{51} x_{52}$, $\ldots$, $x_{48} x_{47} x_{46} x_{45} x_{44} x_{43} \le x_{50} x_{51} x_{52} x_{53} x_{54} x_{55}$ đưa chúng ta xuống $290\text{ M}\mu$, rồi $260\text{ M}\mu$, $235\text{ M}\mu$, $220\text{ M}\mu$; chúng ta đã tiết kiệm được hơn một nửa thời gian chạy nhờ khai thác một phép đối xứng phản xạ duy nhất! Chỉ cần thêm 16 mệnh đề bổ sung đơn giản, cụ thể là
$$
\overline{48}\ 50,\; \overline{48}\ a_1,\; 50\ a_1,\; \overline{47}\ 51\ \bar{a}_1,\; \overline{47}\ a_2\ \bar{a}_1,\; 51\ a_2\ \bar{a}_1,\; \overline{46}\ 52\ \bar{a}_2,\; \ldots,\; \overline{43}\ 55\ \bar{a}_5
$$
để có được sự tăng tốc này, bằng cách sử dụng cách mã hóa hiệu quả cho thứ tự từ điển trong (169).

Tất nhiên mọi điều tốt đẹp đều đi đến hồi kết, và giờ đây chúng ta đã chạm tới điểm lợi suất giảm dần: Việc thêm các mệnh đề tiếp theo để khẳng định rằng $x_{48} x_{47} \ldots x_{42} \le x_{50} x_{51} \ldots x_{56}$ trong bài toán *waerden*$(3, 10; 97)$ hóa ra lại phản tác dụng.

Một sự rút gọn tuyệt vời xảy ra khi một phép đối xứng $\sigma$ là một phép đối hợp có dấu có tương đối ít chu trình độ dài 2. Giả sử, chẳng hạn, rằng $\sigma = 5 \bar{3} \bar{2} 4 1 \bar{6} \bar{9} \bar{8} \bar{7}$; ở dạng chu trình thì đây là $(1 5)(\bar{1} \bar{5})(2 \bar{3})(\bar{2} 3)(4)(\bar{4})(6 \bar{6})(7 \bar{9})(\bar{7} 9)(8 \bar{8})$. Khi đó quan hệ từ điển $x = x_1 \ldots x_9 \le x'_1 \ldots x'_9 = x\sigma$ nghiệm đúng khi và chỉ khi $x_1 x_2 x_6 \le x_5 \bar{x}_3 \bar{x}_6$. Lý do trở nên rõ ràng một khi chúng ta nhìn kỹ hơn (xem F. A. Aloul, A. Ramani, I. L. Markov, và K. A. Sakallah, *IEEE Trans.* **CAD-22** (2003), 1117–1137, §III.C): Quan hệ $x_1 \ldots x_9 \le x'_1 \ldots x'_9$ trong trường hợp này có nghĩa là, "$x_1 \le x_5$; nếu $x_1 = x_5$ thì $x_2 \le \bar{x}_3$; nếu $x_1 = x_5$ và $x_2 = \bar{x}_3$ thì $x_3 \le \bar{x}_2$; nếu $x_1 = x_5$, $x_2 = \bar{x}_3$, và $x_3 = \bar{x}_2$ thì $x_4 \le x_4$; nếu $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, và $x_4 = x_4$ thì $x_5 \le x_1$; nếu $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, $x_4 = x_4$, và $x_5 = x_1$ thì $x_6 \le \bar{x}_6$; nếu $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, $x_4 = x_4$, $x_5 = x_1$, và $x_6 = \bar{x}_6$ thì chúng ta tiêu đời rồi." Với mô tả khai triển này, các phép rút gọn là hoàn toàn hiển nhiên.

Nói chung, lập luận này cho phép chúng ta cải tiến Định lý E như sau:

<!-- [Vol. 4B | Book Page 297 | PDF Page 317] -->
<a id="page-297"></a>

**Hệ quả E.** *Cho $p_1 p_2 \ldots p_n$ là một hoán vị bất kỳ của $\{1, 2, \ldots, n\}$. Đối với mọi phép đối hợp có dấu $\sigma$ là một phép đối xứng của các mệnh đề $F$, chúng ta có thể viết $\sigma$ dưới dạng chu trình*
$$
(p_{i_1}\ \pm p_{j_1})(\bar{p}_{i_1}\ \mp p_{j_1})(p_{i_2}\ \pm p_{j_2})(\bar{p}_{i_2}\ \mp p_{j_2}) \ldots (p_{i_t}\ \pm p_{j_t})(\bar{p}_{i_t}\ \mp p_{j_t}) \tag{192}
$$
*với $i_1 \le j_1$, $i_2 \le j_2$, $\ldots$, $i_t \le j_t$, $i_1 < i_2 < \cdots < i_t$, và với $(\bar{p}_{i_k}\ \mp p_{j_k})$ được lược bỏ khi $i_k = j_k$; và chúng ta được phép nối thêm các mệnh đề vào $F$ nhằm khẳng định quan hệ từ điển $x_{p_{i_1}} x_{p_{i_2}} \ldots x_{p_{i_q}} \le x_{\pm p_{j_1}} x_{\pm p_{j_2}} \ldots x_{\pm p_{j_q}}$, trong đó $q = t$ hoặc $q$ là chỉ số $k$ nhỏ nhất thỏa mãn $i_k = j_k$.* $\blacksquare$

Trong trường hợp phổ biến khi $\sigma$ là một phép đối hợp không dấu thông thường, tất cả các dấu đều có thể được loại bỏ ở đây; chúng ta chỉ đơn giản khẳng định rằng $x_{p_{i_1}} \ldots x_{p_{i_t}} \le x_{p_{j_1}} \ldots x_{p_{j_t}}$.

Nguyên lý đối hợp này biện minh cho tất cả các kỹ thuật phá vỡ đối xứng mà chúng ta đã sử dụng ở trên trong bài toán chuồng bồ câu và bài toán ma trận không chứa tứ giác. Xem, chẳng hạn, các chi tiết được thảo luận trong bài tập 495.

Ý tưởng phá vỡ đối xứng bằng cách nối thêm các mệnh đề đã được tiên phong bởi J.-F. Puget [*LNCS* **689** (1993), 350–361], sau đó bởi J. Crawford, M. Ginsberg, E. Luks, và A. Roy [*Int. Conf. Knowledge Representation and Reasoning* **5** (1998), 148–159], những người chỉ xem xét các hoán vị không dấu. Họ cũng đã cố gắng phát hiện các phép đối xứng bằng thuật toán từ các mệnh đề được đưa vào làm đầu vào. Tuy nhiên, kinh nghiệm đã chỉ ra rằng các phép đối xứng hữu ích hầu như luôn có thể được cung cấp tốt hơn bởi một người hiểu rõ cấu trúc của bài toán nền tảng.

Thực vậy, các phép đối xứng thường mang tính "ngữ nghĩa" (semantic) hơn là "cú pháp" (syntactic). Nghĩa là, chúng là các phép đối xứng của hàm Boole nền tảng, chứ không phải của bản thân các mệnh đề. Chẳng hạn, trong bài toán Zarankiewicz về các ma trận không chứa tứ giác, chúng ta đã nối thêm các mệnh đề lực lượng hiệu quả để đảm bảo rằng $\sum x_{ij} \ge r$; điều kiện đó đối xứng dưới các phép hoán đổi hàng và cột, nhưng bản thân các mệnh đề thì không.

Liên quan đến vấn đề này, việc nhắc tới *nguyên lý chiếc cờ lê phá bĩnh* (monkey wrench principle) cũng có thể sẽ hữu ích: Tất cả các kỹ thuật mà nhờ đó chúng ta đã chứng minh nhanh chóng rằng các mệnh đề chuồng bồ câu là không thỏa mãn được sẽ trở nên vô dụng nếu có thêm chỉ một mệnh đề nữa chẳng hạn như $(x_{01} \vee x_{11} \vee \bar{x}_{22})$; mệnh đề đó sẽ phá hủy tính đối xứng!

Chúng ta kết luận rằng ta được phép *loại bỏ* các mệnh đề khỏi $F$ cho đến khi đạt tới một tập con các mệnh đề $F_0$ mà đối với nó các bộ phá vỡ đối xứng $S$ có thể được thêm vào. Nếu $F = F_0 \cup F_1$, và nếu $F_0$ thỏa mãn được $\iff F_0 \cup S$ thỏa mãn được, thì $F_0 \cup S \vdash \epsilon \implies F \vdash \epsilon$.

### Một trăm ca kiểm thử

Và bây giờ—ta đa!—hãy tiến tới cao trào của câu chuyện dài này, bằng cách nhìn vào cách các bộ giải SAT của chúng ta thể hiện khi được giao 100 thực thể có độ thử thách vừa phải của bài toán thỏa mãn được. 100 tập mệnh đề được tóm tắt trên hai trang tiếp theo đến từ một kho tàng phong phú các ứng dụng khác nhau, nhiều ứng dụng trong số đó đã được thảo luận ở gần đầu mục này, trong khi những ứng dụng khác xuất hiện trong các bài tập bên dưới.

Mỗi ca kiểm thử có một tên mã, bao gồm một chữ cái và một chữ số. Bảng 6 mô tả đặc điểm của từng bài toán và đồng thời chỉ ra chính xác có bao nhiêu biến, mệnh đề, và tổng số literal có liên quan. Ví dụ, phần mô tả của bài toán A1 kết thúc bằng '${}_{2043|\underline{24772}|55195|\text{U}}$'; điều này có nghĩa là A1 bao gồm 24772 mệnh đề trên 2043 biến, có tổng cộng 55195 literal, và các mệnh đề đó là không thỏa mãn được (Unsatisfiable). Hơn nữa, vì '24772' được gạch chân, tất cả các mệnh đề của A1 đều có độ dài từ 3 trở xuống.

<!-- [Vol. 4B | Book Page 298 | PDF Page 318] -->
<a id="page-298"></a>

### Bảng 6
TÓM TẮT NGẮN GỌN MỘT TRĂM CA KIỂM THỬ

- **A1.** Tìm $x = x_1 x_2 \ldots x_{99}$ với $\nu x = 27$ và không có ba số 1 nào cách đều nhau. (Xem bài tập 31.) $\hfill {}_{2043|\underline{24772}|55195|\text{U}}$
- **A2.** Giống như A1, nhưng là $x_1 x_2 \ldots x_{100}$. $\hfill {}_{2071|\underline{25197}|56147|\text{S}}$
- **B1.** Lát kín một bàn cờ $10 \times 10$ bị cắt xén bằng 49 quân đôminô, *mà không* sử dụng các mệnh đề phụ để phá vỡ đối xứng. $\hfill {}_{176|572|1300|\text{U}}$
- **B2.** Giống như B1, nhưng là bàn cờ $12 \times 12$ với 71 quân đôminô. $\hfill {}_{260|856|1948|\text{U}}$
- **C1.** Tìm một chuỗi Boole 8 bước tính $(z_2 z_1 z_0)_2 = x_1 + x_2 + x_3 + x_4$. (Xem bài tập 479(a).) $\hfill {}_{384|16944|66336|\text{U}}$
- **C2.** Tìm một chuỗi Boole 7 bước tính các hàm bộ cộng đầy đủ cải biên $z_1$, $z_2$, $z_3$ trong bài tập 481(b). $\hfill {}_{469|26637|100063|\text{U}}$
- **C3.** Giống như C2, nhưng với 8 bước. $\hfill {}_{572|33675|134868|\text{S}}$
- **C4.** Tìm một chuỗi Boole 9 bước tính $z_l$ và $z_r$ trong bài toán cộng mod-3 của bài tập 480(b). $\hfill {}_{678|45098|183834|\text{S}}$
- **C5.** Nối `A` với `A`, $\ldots$, `J` với `J` trong câu đố của Dudeney ở bài tập 392, (*iv*). $\hfill {}_{1980|22518|70356|\text{U}}$
- **C6.** Giống như C5, nhưng chuyển chữ `J` ở hàng 8 từ cột 4 sang cột 5. $\hfill {}_{1980|22518|70356|\text{U}}$
- **C7.** Cho các xâu nhị phân $s_1$, $\ldots$, $s_{50}$ có độ dài 200, được sinh ngẫu nhiên ở các khoảng cách $\le r_j$ tính từ một xâu $x$ nào đó, hãy tìm $x$ (xem bài tập 502). $\hfill {}_{65719|\underline{577368}|1659623|\text{S}}$
- **C8.** Cho các xâu nhị phân $s_1$, $\ldots$, $s_{40}$ có độ dài 500, lấy cảm hứng từ dữ liệu sinh học, hãy tìm một xâu ở khoảng cách $\le 42$ tính từ mỗi xâu trong số chúng. $\hfill {}_{123540|\underline{909120}|2569360|\text{U}}$
- **C9.** Giống như C8, nhưng ở khoảng cách $\le 43$. $\hfill {}_{124100|\underline{926200}|2620160|\text{S}}$
- **D1.** Thỏa mãn *factor\_fifo*$(18, 19, 111111111111)$. (Xem bài tập 41.) $\hfill {}_{1940|\underline{6374}|16498|\text{U}}$
- **D2.** Giống như D1, nhưng là *factor\_lifo*. $\hfill {}_{1940|\underline{6374}|16498|\text{U}}$
- **D3.** Giống như D1, nhưng là $(19, 19, 111111111111)$. $\hfill {}_{2052|\underline{6745}|17461|\text{S}}$
- **D4.** Giống như D2, nhưng là $(19, 19, 111111111111)$. $\hfill {}_{2052|\underline{6745}|17461|\text{S}}$
- **D5.** Giải $(x_1 \ldots x_9)_2 \times (y_1 \ldots y_9)_2 \ne (x_1 \ldots x_9)_2 \times (y_1 \ldots y_9)_2$, với hai bản sao của *cùng* một mạch nhân Dadda. $\hfill {}_{864|\underline{2791}|7236|\text{U}}$
- **E0.** Tìm một mẫu độ lệch Erdős $x_1 \ldots x_{500}$ (xem bài tập 482). $\hfill {}_{1603|\underline{9157}|27469|\text{S}}$
- **E1.** Giống như E0, nhưng là $x_1 \ldots x_{750}$. $\hfill {}_{2556|\underline{14949}|44845|\text{S}}$
- **E2.** Giống như E0, nhưng là $x_1 \ldots x_{1000}$. $\hfill {}_{3546|\underline{21035}|63103|\text{S}}$
- **F1.** Thỏa mãn *fsnark*$(99)$. (Xem bài tập 176.) $\hfill {}_{1782|\underline{4161}|8913|\text{U}}$
- **F2.** Giống như F1, nhưng không có các mệnh đề $(\bar{e}_{1,3} \vee \bar{f}_{99,3}) \wedge (\bar{f}_{1,1} \vee \bar{e}_{2,1})$. $\hfill {}_{1782|\underline{4159}|8909|\text{S}}$
- **G1.** Thắng trò chơi Late Binding Solitaire với "ván chia bài có thể thắng khó nhất" trong lời giải 486. $\hfill {}_{1242|22617|65593|\text{S}}$
- **G2.** Giống như G1, nhưng với ván chia bài *không thể thắng* khó nhất. $\hfill {}_{1242|22612|65588|\text{U}}$
- **G3.** Tìm một mẫu kiểm thử cho lỗi "$B_{43}^{43}$ bị kẹt ở 0" trong *prod*$(16, 32)$. $\hfill {}_{3498|\underline{11337}|29097|\text{S}}$
- **G4.** Giống như G3, nhưng cho lỗi "$D_{34}^{13,9}$ bị kẹt ở 0." $\hfill {}_{3502|\underline{11349}|29127|\text{S}}$
- **G5.** Tìm một mảng $7 \times 15$ $X_0$ dẫn tới $X_3 = \textbf{LIFE}$ như trong Hình 78, có nhiều nhất 38 ô sống. $\hfill {}_{7150|\underline{28508}|71873|\text{U}}$
- **G6.** Giống như G5, nhưng có nhiều nhất 39 ô sống. $\hfill {}_{7152|\underline{28536}|71956|\text{S}}$
- **G7.** Giống như G5, nhưng $X_4 = \textbf{LIFE}$ và $X_0$ có thể tùy ý. $\hfill {}_{8725|\underline{33769}|84041|\text{U}}$
- **G8.** Tìm một cấu hình trong Trò chơi Sự sống (Game of Life) chứng minh $f^*(7, 7) = 28$ (xem bài tập 83). $\hfill {}_{97909|\underline{401836}|1020174|\text{S}}$
- **K0.** Tô màu đồ thị quân hậu $8 \times 8$ bằng 8 màu, sử dụng mã hóa trực tiếp (15) và (16), đồng thời ép buộc màu của tất cả các đỉnh ở hàng trên cùng. $\hfill {}_{512|5896|12168|\text{U}}$
- **K1.** Giống như K0, nhưng có thêm cả các mệnh đề loại trừ (17). $\hfill {}_{512|7688|15752|\text{U}}$
- **K2.** Giống như K1, nhưng với các mệnh đề hạt nhân thay cho (17) (xem lời giải 14). $\hfill {}_{512|6408|24328|\text{U}}$
- **K3.** Giống như K1, nhưng với các mệnh đề hỗ trợ thay cho (16) (xem bài tập 399). $\hfill {}_{512|13512|97288|\text{U}}$
- **K4.** Giống như K1, nhưng sử dụng mã hóa thứ tự cho các màu. $\hfill {}_{448|6215|21159|\text{U}}$
- **K5.** Giống như K4, nhưng có nối thêm các mệnh đề gợi ý (162). $\hfill {}_{448|6299|21663|\text{U}}$
- **K6.** Giống như K5, nhưng với các gợi ý clique kép (bài tập 396). $\hfill {}_{896|8559|27927|\text{U}}$
- **K7.** Giống như K1, nhưng với mã hóa lôgarit của bài tập 391(a). $\hfill {}_{2376|\underline{5120}|15312|\text{U}}$
- **K8.** Giống như K1, nhưng với mã hóa lôgarit của bài tập 391(b). $\hfill {}_{192|5848|34968|\text{U}}$
- **L1.** Thỏa mãn *langford*$(10)$. $\hfill {}_{130|2437|5204|\text{U}}$
- **L2.** Thỏa mãn *langford*$'(10)$. $\hfill {}_{273|1020|2370|\text{U}}$
- **L3.** Thỏa mãn *langford*$(13)$. $\hfill {}_{228|5875|12356|\text{U}}$
- **L4.** Thỏa mãn *langford*$'(13)$. $\hfill {}_{502|1857|4320|\text{U}}$
- **L5.** Thỏa mãn *langford*$(32)$. $\hfill {}_{1472|102922|210068|\text{S}}$
- **L6.** Thỏa mãn *langford*$'(32)$. $\hfill {}_{3512|12768|29760|\text{S}}$
- **L7.** Thỏa mãn *langford*$(64)$. $\hfill {}_{6016|869650|1756964|\text{S}}$
- **L8.** Thỏa mãn *langford*$'(64)$. $\hfill {}_{14704|53184|124032|\text{S}}$
- **M1.** Tô màu đồ thị McGregor bậc 10 (Hình 76) bằng 4 màu, sử dụng một màu nhiều nhất 6 lần, thông qua các ràng buộc lực lượng (18) và (19). $\hfill {}_{1064|2752|6244|\text{U}}$

<!-- [Vol. 4B | Book Page 299 | PDF Page 319] -->
<a id="page-299"></a>

- **M2.** Giống như M1, nhưng thông qua (20) và (21). $\hfill {}_{814|2502|5744|\text{U}}$
- **M3.** Giống như M1, nhưng nhiều nhất 7 lần. $\hfill {}_{1161|2944|6726|\text{S}}$
- **M4.** Giống như M2, nhưng nhiều nhất 7 lần. $\hfill {}_{864|2647|6226|\text{S}}$
- **M5.** Giống như M4, nhưng bậc 16 và nhiều nhất 11 lần. $\hfill {}_{2256|7801|18756|\text{U}}$
- **M6.** Giống như M5, nhưng nhiều nhất 12 lần. $\hfill {}_{2288|8080|19564|\text{S}}$
- **M7.** Tô màu đồ thị McGregor bậc 9 bằng 4 màu, và với ít nhất 18 miền được tô hai màu (xem bài tập 19). $\hfill {}_{952|4539|13875|\text{S}}$
- **M8.** Giống như M7, nhưng với ít nhất 19 miền. $\hfill {}_{952|4540|13877|\text{U}}$
- **N1.** Đặt 100 quân hậu không ăn nhau lên một bàn cờ $100 \times 100$. $\hfill {}_{10000|1151800|2313400|\text{S}}$
- **O1.** Giải một bài toán lập lịch xưởng mở (open shop scheduling) ngẫu nhiên với 8 máy và 8 công việc, trong 1058 đơn vị thời gian. $\hfill {}_{50846|\underline{557823}|1621693|\text{U}}$
- **O2.** Giống như O1, nhưng trong 1059 đơn vị thời gian. $\hfill {}_{50901|\underline{558534}|1623771|\text{S}}$
- **P0.** Thỏa mãn (99), (100), và (101) với $m = 20$, qua đó chỉ ra một tập sắp thứ tự bộ phận có kích thước 20 mà không có phần tử cực đại. $\hfill {}_{400|7260|22080|\text{U}}$
- **P1.** Giống như P0, nhưng với $m = 14$ và chỉ sử dụng các mệnh đề của bài tập 228. $\hfill {}_{196|\underline{847}|2667|\text{U}}$
- **P2.** Giống như P0, nhưng với $m = 12$ và chỉ sử dụng các mệnh đề của bài tập 229. $\hfill {}_{144|\underline{530}|1674|\text{U}}$
- **P3.** Giống như P2, nhưng lược bỏ mệnh đề $(\bar{x}_{31} \vee \bar{x}_{16} \vee x_{36})$. $\hfill {}_{144|\underline{529}|1671|\text{S}}$
- **P4.** Giống như P3, nhưng với $m = 20$. $\hfill {}_{400|\underline{2509}|7827|\text{S}}$
- **Q0.** Giống như K0, nhưng với 9 màu. $\hfill {}_{576|6624|13688|\text{S}}$
- **Q1.** Giống như K1, nhưng với 9 màu. $\hfill {}_{576|8928|18296|\text{S}}$
- **Q2.** Giống như K2, nhưng với 9 màu. $\hfill {}_{576|7200|27368|\text{S}}$
- **Q3.** Giống như K3, nhưng với 9 màu. $\hfill {}_{576|15480|123128|\text{S}}$
- **Q4.** Giống như K4, nhưng với 9 màu. $\hfill {}_{512|7008|24200|\text{S}}$
- **Q5.** Giống như K5, nhưng với 9 màu. $\hfill {}_{512|7092|24704|\text{S}}$
- **Q6.** Giống như K6, nhưng với 9 màu. $\hfill {}_{1024|9672|31864|\text{S}}$
- **Q7.** Giống như K7, nhưng với 9 màu. $\hfill {}_{3168|\underline{6776}|20800|\text{S}}$
- **Q8.** Giống như K8, nhưng với 9 màu. $\hfill {}_{256|6776|52832|\text{S}}$
- **Q9.** Giống như Q8, nhưng với mã hóa lôgarit của bài tập 391(c). $\hfill {}_{256|6584|42256|\text{S}}$
- **R1.** Thỏa mãn *rand*$(3, 1061, 250, 314159)$. $\hfill {}_{250|\underline{1061}|3183|\text{S}}$
- **R2.** Thỏa mãn *rand*$(3, 1062, 250, 314159)$. $\hfill {}_{250|\underline{1062}|3186|\text{U}}$
- **S1.** Tìm một dạng chuẩn tắc tuyển 4-hạng tử trên $\{x_1, \ldots, x_{20}\}$ khác với (27) nhưng thống nhất với nó tại 108 điểm huấn luyện ngẫu nhiên. $\hfill {}_{356|4229|16596|\text{S}}$
- **S2.** Giống như S1, nhưng tại 109 điểm. $\hfill {}_{360|4310|16760|\text{U}}$
- **S3.** Tìm một mạng sắp xếp trên chín phần tử bắt đầu bằng các bộ so sánh $[1{:}6][2{:}7][3{:}8][4{:}9]$ và hoàn tất trong năm vòng song song nữa. (Xem bài tập 64.) $\hfill {}_{5175|85768|255421|\text{U}}$
- **S4.** Giống như S3, nhưng trong sáu vòng nữa. $\hfill {}_{6444|107800|326164|\text{S}}$
- **T1.** Tìm một cách lát tatami $24 \times 100$ đánh vần chữ '`TATAMI`' như trong bài tập 118. $\hfill {}_{2874|10527|26112|\text{S}}$
- **T2.** Giống như T1, nhưng là $24 \times 106$ và chữ '`I`' phải có chân (serifs). $\hfill {}_{3048|11177|27724|\text{U}}$
- **T3.** Giải bài toán TAOCP của bài tập 389 chỉ với 4 nước đi quân mã. $\hfill {}_{3752|12069|27548|\text{U}}$
- **T4.** Giống như T3, nhưng với 5 nước đi quân mã. $\hfill {}_{3756|12086|27598|\text{S}}$
- **T5.** Tìm điểm ảnh ở hàng 5, cột 18 của Hình 80(c), tức nghiệm cuối cùng theo thứ tự từ điển của bài toán Chú mèo Cheshire Tom. $\hfill {}_{8837|\underline{39954}|100314|\text{S}}$
- **T6.** Giống như T5, nhưng ở cột 19. $\hfill {}_{8837|\underline{39955}|100315|\text{U}}$
- **T7.** Giải phần mở rộng đếm đoạn chạy (run-count) của bài toán Chú mèo Cheshire Tom (xem bài tập 117). $\hfill {}_{25734|65670|167263|\text{S}}$
- **T8.** Giống như T7, nhưng tìm một nghiệm khác với Hình 79. $\hfill {}_{25734|65671|167749|\text{U}}$
- **W1.** Thỏa mãn *waerden*$(3, 10; 97)$. $\hfill {}_{97|\underline{2779}|11662|\text{U}}$
- **W2.** Thỏa mãn *waerden*$(3, 13; 159)$. $\hfill {}_{159|\underline{7216}|31398|\text{S}}$
- **W3.** Thỏa mãn *waerden*$(5, 5; 177)$. $\hfill {}_{177|7656|38280|\text{S}}$
- **W4.** Thỏa mãn *waerden*$(5, 5; 178)$. $\hfill {}_{178|7744|38720|\text{U}}$
- **X1.** Chứng minh rằng giao thức "luân phiên" (43) mang lại sự loại trừ tương hỗ trong ít nhất 100 bước. $\hfill {}_{1010|3612|10614|\text{U}}$
- **X2.** Chứng minh rằng các khẳng định $\Phi$ cho giao thức bốn bit của bài tập 101, tương tự như (50), là bất biến. $\hfill {}_{129|354|926|\text{U}}$
- **X3.** Chứng minh rằng Bob sẽ không bị đói tài nguyên trong 36 bước, giả sử $\Phi$ của X2. $\hfill {}_{1652|10552|28971|\text{U}}$
- **X4.** Chứng minh rằng có một đường đi đơn giản gồm 36 bước với giao thức bốn bit, giả sử $\Phi$ của X2. $\hfill {}_{22199|50264|130404|\text{S}}$
- **X5.** Giống như X4, nhưng là 37 bước. $\hfill {}_{23388|52822|137034|\text{U}}$
- **X6.** Giống như X1, nhưng với giao thức Peterson (49) thay vì (43). $\hfill {}_{2218|8020|23222|\text{U}}$
- **X7.** Chứng minh rằng có một đường đi đơn giản gồm 54 bước với giao thức (49). $\hfill {}_{26450|56312|147572|\text{S}}$
- **X8.** Giống như X7, nhưng là 55 bước. $\hfill {}_{27407|58317|152807|\text{U}}$

<!-- [Vol. 4B | Book Page 300 | PDF Page 320] -->
<a id="page-300"></a>

![Fig. 95 (Part 1). Variable interaction graphs for A1, G4, B2, K6, C5.](../../assets/vol4b/fig_7_2_2_2_95a.png)

<!-- [Vol. 4B | Book Page 301 | PDF Page 321] -->
<a id="page-301"></a>

![Fig. 95 (Part 2). The clauses of these test cases bind the variables together in significantly different ways. (Illustrations by Carsten Sinz.)](../../assets/vol4b/fig_7_2_2_2_95b.png)

**Hình 95.** Các mệnh đề của những ca kiểm thử này gắn kết các biến lại với nhau theo những cách khác biệt đáng kể. (Hình minh họa bởi Carsten Sinz.)

<!-- [Vol. 4B | Book Page 302 | PDF Page 322] -->
<a id="page-302"></a>

Tất nhiên chúng ta không thể phân biệt các bài toán khó với các bài toán dễ chỉ bằng cách đếm số lượng biến, mệnh đề, và literal. Sự linh hoạt tuyệt vời mà nhờ đó các mệnh đề có thể nắm bắt các mối quan hệ logic có nghĩa là các tập mệnh đề khác nhau có thể dẫn đến những hiện tượng khác nhau một trời một vực. Một phần của sự đa dạng mênh mông này được chỉ ra trong Hình 95, mô tả mười "đồ thị tương tác biến" (variable interaction graphs) giàu tính gợi mở. Mỗi biến được biểu diễn bằng một quả cầu, và hai biến được nối với nhau khi chúng cùng xuất hiện trong ít nhất một mệnh đề. (Một số cạnh sẫm màu hơn những cạnh khác; xem bài tập 506. Để xem thêm các ví dụ về những hình ảnh trực quan hóa 3D như vậy, được trình bày cả bằng màu sắc, xem Carsten Sinz, *Journal of Automated Reasoning* **39** (2007), 219–243.)

Không thể kỳ vọng một bộ giải SAT đơn lẻ nào lại xuất sắc trên tất cả các chủng loại bài toán đa dạng đó. Hơn nữa, gần như tất cả 100 thực thể trong Bảng 6 đều vượt xa khả năng của những thuật toán đơn giản mà chúng ta đã bắt đầu: Các Thuật toán A, B, và D không thể giải quyết *bất kỳ* ca kiểm thử nào trong số đó mà không cần tới hơn năm mươi gigamem tính toán, ngoại trừ những ví dụ đơn giản nhất—L1, L2, L5, P3, P4, và X2. Thuật toán L, phiên bản tinh chỉnh tăng cường của Thuật toán D, cũng gặp rất nhiều khó khăn với hầu hết chúng. Mặt khác, Thuật toán C lại hoạt động cực kỳ tốt. Nó giải quyết gọn 79 trong số các bài toán đã cho trong chưa đầy *mười* $\text{G}\mu$.

Như vậy các ca kiểm thử của Bảng 6 tuy hóc búa, nhưng vẫn nằm trong tầm tay. Hầu hết tất cả chúng đều có thể được giải quyết trong khoảng hai phút, là nhiều nhất, bằng các phương pháp được biết đến ngày nay.

Chi tiết đầy đủ có thể được tìm thấy trong tệp `SATexamples.tgz` trên trang web của tác giả, cùng với nhiều bài toán liên quan cả lớn lẫn nhỏ.

Có đúng 50 trong số 100 ca này là thỏa mãn được. Vì vậy chúng ta tự nhiên tự hỏi liệu Thuật toán W ("WalkSAT") có xử lý tốt những trường hợp như vậy hay không. Câu trả lời là Thuật toán W đôi khi thành công một cách rực rỡ—đặc biệt là trên các bài toán C7, C9, L5, L7, M3, M4, M6, P3, P4, Q0, Q1, R1, S1, nơi nó thường vượt trội hơn tất cả các phương pháp khác mà chúng ta đã thảo luận. Nói riêng, nó đã giải xong S1 chỉ trong $1\text{ M}\mu$, trong các thử nghiệm của tác giả với $N = 50n$ và $p = .4$, so với $25\text{ M}\mu$ của phương pháp tốt thứ nhì là Thuật toán C; nó đã thắng với $15\text{ M}\mu$ so với $83\text{ M}\mu$ của Thuật toán C trên M3, với $83\text{ M}\mu$ so với $104\text{ M}\mu$ của Thuật toán L trên Q0, với $95\text{ M}\mu$ so với $464\text{ M}\mu$ của Thuật toán C trên Q1, và một chiến thắng áp đảo $104\text{ M}\mu$ so với $7036\text{ M}\mu$ của Thuật toán C trên C7. Đó là một sự bất ngờ. WalkSAT cũng có sức cạnh tranh tương đối trên bài toán N1. Nhưng trong tất cả các trường hợp khác, nó còn lâu mới là phương pháp được lựa chọn. Do đó chúng ta sẽ chỉ xem xét hai Thuật toán L và C trong phần còn lại của cuộc thảo luận này.\*

Khi nào thì một thuật toán nhìn trước như Thuật toán L vượt trội hơn một thuật toán học mệnh đề như Thuật toán C? Hình 96 cho thấy sự so sánh giữa chúng trên 100 ca kiểm thử của chúng ta: Mỗi bài toán được vẽ điểm với thời gian chạy của Thuật toán C trên trục tung và thời gian chạy của Thuật toán L trên trục hoành. Như vậy Thuật toán L là người chiến thắng đối với các bài toán xuất hiện ở phía trên đường chấm chấm. (Đường chấm chấm này "uốn lượn" bởi vì thời gian không được vẽ theo đúng tỷ lệ: Thời gian chạy nhanh thứ $k$ được hiển thị ở vị trí cách mép trái của trang hoặc cách đáy $k$ đơn vị.)

---
\* Thực ra có *hai* biến thể của Thuật toán L, bởi vì các heuristic thay thế của bài tập 143 phải được sử dụng cho việc nhìn trước khi có mặt các mệnh đề có độ dài từ 4 trở lên. Chúng ta có thể sử dụng bài tập 143 ngay cả khi được cho các mệnh đề toàn là bậc ba; nhưng kinh nghiệm cho thấy rằng làm như vậy thường sẽ bị thiệt mất một hệ số từ 2 trở lên. Do đó, các tham chiếu của chúng ta tới Thuật toán L ngầm giả định rằng bài tập 143 chỉ được áp dụng khi cần thiết.

<!-- [Vol. 4B | Book Page 303 | PDF Page 323] -->
<a id="page-303"></a>

![Fig. 96. Comparison of Algorithms C and L on 100 moderately difficult satisfiability problems.](../../assets/vol4b/fig_7_2_2_2_96.png)

**Hình 96.** So sánh các Thuật toán C và L trên 100 bài toán thỏa mãn được có độ khó vừa phải.

<!-- [Vol. 4B | Book Page 304 | PDF Page 324] -->
<a id="page-304"></a>

Tất cả các thử nghiệm này đều bị hủy bỏ sau $50\text{ G}\mu$, nếu cần thiết, vì nhiều bài toán trong số này về mặt tiềm năng có thể mất hàng thế kỷ trước khi chạy đến lúc hoàn tất. Do đó, các ca kiểm thử mà Thuật toán L bị hết thời gian (timed out) xuất hiện ở mép bên phải của Hình 96, và các ca khó đối với Thuật toán C xuất hiện ở trên đỉnh. Chỉ có E2 và X8 là quá khó để cả hai thuật toán có thể xử lý trong thời gian giới hạn đã định.

Thuật toán L là tất định: Nó không sử dụng các biến ngẫu nhiên. Tuy nhiên, một thay đổi nhỏ (xem bài tập 505) sẽ ngẫu nhiên hóa nó, bởi vì các đầu vào có thể được xáo trộn giống như trong Thuật toán C; và chúng ta cứ giả sử rằng thay đổi này đã được thực hiện. Khi đó cả hai Thuật toán L và C đều có thời gian chạy biến thiên. Chúng sẽ tìm ra nghiệm hoặc chứng minh tính không thỏa mãn được nhanh hơn ở một số lần chạy so với các lần chạy khác, như chúng ta đã thấy đối với Thuật toán C trong Hình 92.

Để bù trừ cho sự biến thiên này, mỗi thời gian chạy được báo cáo trong Hình 96 là *trung vị* của chín lần chạy thử độc lập. Hình 97 hiển thị toàn bộ $9 \times 100$ thời gian chạy thực nghiệm thu được với Thuật toán C, được sắp xếp theo các giá trị trung vị của chúng. Chúng ta có thể thấy rằng nhiều bài toán có hành vi gần như không đổi; thực vậy, tỷ số $\max/\min$ nhỏ hơn 2 trong 38 trường hợp. Nhưng 10 trường hợp hóa ra lại biến động hết sức thất thường trong các thử nghiệm này, với $\max/\min > 100$; bài toán P4 thực tế đã có một lần được giải xong chỉ sau 323 *kilo*mem, trong khi một lần chạy khác lại kéo dài tới 339 *giga*mem!

Người ta có thể kỳ vọng các bài toán thỏa mãn được, chẳng hạn như P4, sẽ hưởng lợi từ những lần đoán may mắn nhiều hơn so với các bài toán không thỏa mãn được; và những thử nghiệm này củng cố mạnh mẽ giả thuyết đó: Trong số 21 bài toán có $\max/\min > 30$, tất cả ngoại trừ P0 đều là thỏa mãn được, và cả 32 bài toán có $\max/\min < 1.7$ đều là không thỏa mãn được. Người ta cũng có thể kỳ vọng thời gian chạy trung bình (trung bình cộng) sẽ vượt quá thời gian chạy trung vị, trong những bài toán như thế này—bởi vì sự xui xẻo có thể tồi tệ một cách đáng kể, dù hy vọng là hiếm khi xảy ra. Ấy vậy mà giá trị trung bình thực tế lại *nhỏ hơn* giá trị trung vị trong 30 trường hợp, phân bố xấp xỉ ngang nhau giữa thỏa mãn được và không thỏa mãn được.

Trung vị là một thước đo tốt bởi vì nó vẫn có ý nghĩa ngay cả khi thỉnh thoảng có những lần hết thời gian. Nó cũng công bằng, bởi vì số lần chúng ta có thể đạt được thời gian trung vị, hoặc tốt hơn, chiếm đa số.

Chúng ta nên chỉ ra rằng việc nhập/xuất dữ liệu đã được loại trừ khỏi các phép so sánh thời gian này. Mỗi bài toán thỏa mãn được được giả định là xuất hiện bên trong bộ nhớ máy tính dưới dạng một danh sách các mệnh đề đơn giản, sau đó việc đếm số mem mới thực sự bắt đầu. Chúng ta tính cả chi phí khởi tạo các cấu trúc dữ liệu và giải bài toán, nhưng sau đó ta dừng đếm trước khi thực sự xuất ra một nghiệm.

Một số ca kiểm thử trong Bảng 6 và Hình 96 biểu diễn các cách mã hóa khác nhau của cùng một bài toán. Ví dụ, các bài toán K0–K8 đều chứng minh rằng đồ thị quân hậu $8 \times 8$ không thể tô được bằng 8 màu. Tương tự, các bài toán Q0–Q9 đều chỉ ra rằng 9 màu sẽ là đủ. Chúng ta đã thảo luận các ví dụ này ở trên khi xem xét các cách mã hóa thay thế; và ta đã lưu ý rằng những lời giải tốt nhất, K6 và Q5, thu được bằng một mã hóa thứ tự mở rộng và bằng Thuật toán C. Do đó thực tế rằng Thuật toán L đánh bại Thuật toán C trên các bài toán K0, K1, K2, và K3 là phần nào không mấy liên quan; những bài toán đó sẽ không xảy ra trong thực tế.

Các bài toán L5 và L6 so sánh những cách khác nhau để xử lý ràng buộc nhiều nhất một. L6 tốt hơn một chút đối với Thuật toán L, nhưng Thuật toán C lại thích L5 hơn. Tương tự, M1 và M2 so sánh những cách khác nhau để giải quyết một ràng buộc

<!-- [Vol. 4B | Book Page 305 | PDF Page 325] -->
<a id="page-305"></a>

![Fig. 97. Nine random running times of Algorithm C, sorted by their medians. (Unsatisfiable cases have solid dots or squares; satisfiable cases are hollow.)](../../assets/vol4b/fig_7_2_2_2_97.png)

**Hình 97.** Chín thời gian chạy ngẫu nhiên của Thuật toán C, được sắp xếp theo trung vị của chúng. (Các trường hợp không thỏa mãn được có các chấm tròn đặc hoặc hình vuông đặc; các trường hợp thỏa mãn được thì rỗng ruột.)

lực lượng tổng quát hơn. Ở đây M2 hóa ra lại tốt hơn, mặc dù cả hai đều khá dễ đối với Thuật toán C và khó đối với Thuật toán L.

Chúng ta đã lưu ý rằng Thuật toán L tỏa sáng đối với các bài toán ngẫu nhiên như R1 và R2, và nó thống trị tất cả các đối thủ cạnh tranh thậm chí còn mạnh mẽ hơn nữa khi các bài toán 3SAT ngẫu nhiên không thỏa mãn được trở nên lớn hơn. Các phương pháp nhìn trước cũng thành công trong các bài toán *waerden* như W1–W4.

Các bài toán Langford không thỏa mãn được như L3 và L4 chắc chắn là những *cơn ác mộng* (*bêtes noires*) đối với Thuật toán C, mặc dù không quá tệ đối với Thuật toán L. Ngay cả bộ giải CDCL nhanh nhất thế giới, "Treengeling," cũng đã không thể bác bỏ các mệnh đề của *langford*$(17)$ vào năm 2013 cho đến khi nó đã học tới 26.7 tỷ mệnh đề; quá trình này mất hơn một tuần, sử dụng một cụm gồm 24 máy tính làm việc cùng nhau. Ngược lại, phương pháp quay lui của bài tập 7.2.2–21 đã có thể chứng minh tính không thỏa mãn được sau chưa đầy $4\text{ T}\mu$ tính toán—tức là khoảng 50 phút trên một CPU đơn lẻ đời 2013.

Đến đây chúng ta đã thảo luận mọi trường hợp mà Thuật toán L đè bẹp Thuật toán C, *ngoại trừ* D5; và D5 thực sự là một điều hơi đáng hổ thẹn! Đó là một bài toán vốn dĩ đơn giản mà các nhà thiết kế phần cứng gọi là một "mạch ghép đối chứng" (miter): Hãy hình dung hai mạch *giống hệt nhau* cùng tính một hàm $f(x_1, \ldots, x_n)$ nào đó, một mạch với các cổng $g_1$, $\ldots$, $g_m$ và mạch kia với các cổng tương ứng $g'_1$, $\ldots$, $g'_m$, tất cả đều được biểu diễn như trong (24). Bài toán là tìm $x_1 \ldots x_n$ sao cho các kết quả cuối cùng $g_m$ và $g'_m$ không bằng nhau. Nó hiển nhiên là không thỏa mãn được. Hơn nữa, có một cách hiển nhiên để bác bỏ nó, bằng cách lần lượt học các mệnh đề $(\bar{g}_1 \vee g'_1)$, $(\bar{g}'_1 \vee g_1)$, $(\bar{g}_2 \vee g'_2)$, $(\bar{g}'_2 \vee g_2)$, v.v. Do đó về mặt lý thuyết, Thuật toán C hầu như chắc chắn sẽ hoàn thành trong thời gian đa thức (xem bài tập 386). Nhưng trong thực tế, thuật toán sẽ không phát hiện ra các mệnh đề đó nếu không loay hoay vẫy vùng khá nhiều, trừ phi các kỹ thuật chuyên dụng được đưa vào để giúp nó phát hiện ra các cổng đẳng cấu.

<!-- [Vol. 4B | Book Page 306 | PDF Page 326] -->
<a id="page-306"></a>

Như vậy Thuật toán C thực sự có một hoặc hai gót chân Achilles. Mặt khác, nó rõ ràng là phương pháp được lựa chọn trong đại đa số các ca kiểm thử của chúng ta, và chúng ta có thể kỳ vọng nó là con ngựa thồ chủ lực cho hầu hết các bài toán thỏa mãn được mà ta bắt gặp trong công việc hàng ngày. Vì thế, chúng ta cần phải hiểu hành vi của nó ở mức độ chi tiết nhất định, chứ không chỉ nhìn vào tổng chi phí được đo bằng mem của nó.

### Bảng 7
HÀNH VI THỰC NGHIỆM CỦA THUẬT TOÁN C TRÊN MỘT TRĂM CA KIỂM THỬ

| tên | thời gian chạy | byte | ô nhớ | nút | đã học | kích thước | tầm thường | loại bỏ | bao hàm | lần xả | sat? |
|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|---:|:---:|
| X2 | $0{+}2\text{ M}\mu$ | $57\text{ K}$ | $9\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $32.0 \to 12.0$ | $50\%$ | $6\%$ | $1\%$ | 30 | U |
| K6 | $0{+}2\text{ M}\mu$ | $314\text{ K}$ | $46\text{ K}$ | $1\text{ K}$ | $0\text{ K}$ | $15.8 \to 11.8$ | $22\%$ | $4\%$ | $3\%$ | 6 | U |
| L5 | $1{+}1\text{ M}\mu$ | $1841\text{ K}$ | $210\text{ K}$ | $0\text{ K}$ | $0\text{ K}$ | $146.1 \to 38.4$ | $51\%$ | $23\%$ | $0\%$ | 0 | S |
| P3 | $0{+}2\text{ M}\mu$ | $96\text{ K}$ | $19\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $18.4 \to 12.6$ | $4\%$ | $11\%$ | $1\%$ | 45 | S |
| T1 | $0{+}6\text{ M}\mu$ | $541\text{ K}$ | $35\text{ K}$ | $3\text{ K}$ | $1\text{ K}$ | $7.4 \to 6.8$ | $3\%$ | $2\%$ | $6\%$ | 9 | S |
| T2 | $0{+}7\text{ M}\mu$ | $574\text{ K}$ | $37\text{ K}$ | $4\text{ K}$ | $1\text{ K}$ | $7.2 \to 6.8$ | $1\%$ | $2\%$ | $4\%$ | 6 | U |
| L6 | $0{+}8\text{ M}\mu$ | $672\text{ K}$ | $39\text{ K}$ | $1\text{ K}$ | $0\text{ K}$ | $195.9 \to 67.8$ | $86\%$ | $0\%$ | $0\%$ | 0 | S |
| P0 | $0{+}11\text{ M}\mu$ | $376\text{ K}$ | $81\text{ K}$ | $8\text{ K}$ | $4\text{ K}$ | $17.8 \to 14.7$ | $3\%$ | $10\%$ | $10\%$ | 28 | U |
| K5 | $0{+}13\text{ M}\mu$ | $294\text{ K}$ | $55\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $18.6 \to 12.4$ | $33\%$ | $1\%$ | $1\%$ | 14 | U |
| X1 | $0{+}13\text{ M}\mu$ | $284\text{ K}$ | $38\text{ K}$ | $29\text{ K}$ | $4\text{ K}$ | $6.3 \to 5.8$ | $0\%$ | $3\%$ | $8\%$ | 53 | U |
| M4 | $0{+}24\text{ M}\mu$ | $308\text{ K}$ | $47\text{ K}$ | $6\text{ K}$ | $4\text{ K}$ | $20.5 \to 16.3$ | $14\%$ | $2\%$ | $1\%$ | 3 | S |
| S1 | $0{+}25\text{ M}\mu$ | $366\text{ K}$ | $72\text{ K}$ | $9\text{ K}$ | $4\text{ K}$ | $34.0 \to 26.7$ | $22\%$ | $4\%$ | $1\%$ | 14 | S |
| G4 | $0{+}29\text{ M}\mu$ | $759\text{ K}$ | $76\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $37.1 \to 24.2$ | $26\%$ | $0\%$ | $0\%$ | 1 | S |
| N1 | $16{+}14\text{ M}\mu$ | $19644\text{ K}$ | $2314\text{ K}$ | $41\text{ K}$ | $0\text{ K}$ | $629.3 \to 291.7$ | $44\%$ | $6\%$ | $0\%$ | 15 | S |
| B1 | $0{+}31\text{ M}\mu$ | $251\text{ K}$ | $55\text{ K}$ | $10\text{ K}$ | $7\text{ K}$ | $13.5 \to 11.3$ | $3\%$ | $5\%$ | $4\%$ | 14 | U |
| M2 | $0{+}32\text{ M}\mu$ | $326\text{ K}$ | $53\text{ K}$ | $7\text{ K}$ | $5\text{ K}$ | $18.2 \to 12.8$ | $20\%$ | $1\%$ | $1\%$ | 6 | U |
| L7 | $12{+}23\text{ M}\mu$ | $14695\text{ K}$ | $1758\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $411.2 \to 107.6$ | $66\%$ | $4\%$ | $0\%$ | 0 | S |
| E0 | $0{+}40\text{ M}\mu$ | $571\text{ K}$ | $95\text{ K}$ | $5\text{ K}$ | $3\text{ K}$ | $30.2 \to 19.3$ | $14\%$ | $11\%$ | $0\%$ | 6 | S |
| S4 | $1{+}69\text{ M}\mu$ | $3291\text{ K}$ | $600\text{ K}$ | $6\text{ K}$ | $2\text{ K}$ | $17.2 \to 12.6$ | $19\%$ | $1\%$ | $1\%$ | 8 | S |
| L8 | $1{+}72\text{ M}\mu$ | $3047\text{ K}$ | $224\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $547.9 \to 169.1$ | $87\%$ | $0\%$ | $0\%$ | 0 | S |
| M3 | $0{+}83\text{ M}\mu$ | $493\text{ K}$ | $84\text{ K}$ | $13\text{ K}$ | $9\text{ K}$ | $28.4 \to 19.2$ | $31\%$ | $0\%$ | $1\%$ | 1 | S |
| Q2 | $0{+}87\text{ M}\mu$ | $885\text{ K}$ | $190\text{ K}$ | $11\text{ K}$ | $8\text{ K}$ | $61.7 \to 45.8$ | $36\%$ | $0\%$ | $0\%$ | 11 | S |
| X6 | $0{+}93\text{ M}\mu$ | $775\text{ K}$ | $122\text{ K}$ | $86\text{ K}$ | $17\text{ K}$ | $13.5 \to 11.4$ | $0\%$ | $3\%$ | $3\%$ | 32 | U |
| F2 | $0{+}95\text{ M}\mu$ | $714\text{ K}$ | $118\text{ K}$ | $42\text{ K}$ | $22\text{ K}$ | $14.3 \to 13.1$ | $0\%$ | $2\%$ | $4\%$ | 5 | S |
| X4 | $1{+}98\text{ M}\mu$ | $3560\text{ K}$ | $158\text{ K}$ | $24\text{ K}$ | $3\text{ K}$ | $16.2 \to 11.4$ | $9\%$ | $2\%$ | $3\%$ | 623 | S |
| X5 | $1{+}106\text{ M}\mu$ | $3747\text{ K}$ | $166\text{ K}$ | $23\text{ K}$ | $3\text{ K}$ | $16.5 \to 11.0$ | $11\%$ | $3\%$ | $3\%$ | 726 | U |
| M1 | $0{+}131\text{ M}\mu$ | $483\text{ K}$ | $84\text{ K}$ | $16\text{ K}$ | $12\text{ K}$ | $23.2 \to 13.4$ | $33\%$ | $1\%$ | $0\%$ | 1 | U |
| Q5 | $0{+}143\text{ M}\mu$ | $708\text{ K}$ | $157\text{ K}$ | $13\text{ K}$ | $11\text{ K}$ | $28.8 \to 23.6$ | $21\%$ | $2\%$ | $2\%$ | 6 | S |
| L1 | $0{+}157\text{ M}\mu$ | $597\text{ K}$ | $139\text{ K}$ | $21\text{ K}$ | $18\text{ K}$ | $36.7 \to 19.0$ | $60\%$ | $3\%$ | $0\%$ | 30 | U |
| S2 | $0{+}176\text{ M}\mu$ | $722\text{ K}$ | $161\text{ K}$ | $29\text{ K}$ | $17\text{ K}$ | $37.5 \to 27.5$ | $33\%$ | $3\%$ | $1\%$ | 8 | U |
| S3 | $1{+}201\text{ M}\mu$ | $2624\text{ K}$ | $471\text{ K}$ | $12\text{ K}$ | $6\text{ K}$ | $14.5 \to 9.8$ | $21\%$ | $1\%$ | $2\%$ | 1 | U |
| Q4 | $0{+}213\text{ M}\mu$ | $781\text{ K}$ | $175\text{ K}$ | $19\text{ K}$ | $16\text{ K}$ | $29.2 \to 23.3$ | $25\%$ | $3\%$ | $1\%$ | 6 | S |
| L2 | $0{+}216\text{ M}\mu$ | $588\text{ K}$ | $136\text{ K}$ | $23\text{ K}$ | $20\text{ K}$ | $36.2 \to 17.4$ | $75\%$ | $1\%$ | $0\%$ | 6 | U |
| X3 | $0{+}235\text{ M}\mu$ | $1000\text{ K}$ | $191\text{ K}$ | $61\text{ K}$ | $25\text{ K}$ | $37.7 \to 19.3$ | $34\%$ | $1\%$ | $2\%$ | 14 | U |
| G3 | $0{+}251\text{ M}\mu$ | $1035\text{ K}$ | $145\text{ K}$ | $12\text{ K}$ | $9\text{ K}$ | $57.9 \to 28.1$ | $42\%$ | $1\%$ | $0\%$ | 0 | S |
| Q0 | $0{+}401\text{ M}\mu$ | $1493\text{ K}$ | $342\text{ K}$ | $37\text{ K}$ | $28\text{ K}$ | $63.3 \to 40.0$ | $50\%$ | $0\%$ | $0\%$ | 14 | S |
| Q1 | $0{+}464\text{ M}\mu$ | $1516\text{ K}$ | $343\text{ K}$ | $41\text{ K}$ | $33\text{ K}$ | $63.0 \to 41.0$ | $45\%$ | $0\%$ | $0\%$ | 14 | S |
| T4 | $0{+}546\text{ M}\mu$ | $2716\text{ K}$ | $544\text{ K}$ | $202\text{ K}$ | $18\text{ K}$ | $218.3 \to 61.5$ | $83\%$ | $1\%$ | $0\%$ | 3018 | S |
| Q9 | $0{+}555\text{ M}\mu$ | $1409\text{ K}$ | $343\text{ K}$ | $152\text{ K}$ | $71\text{ K}$ | $26.7 \to 20.6$ | $3\%$ | $5\%$ | $2\%$ | 99 | S |
| Q3 | $0{+}613\text{ M}\mu$ | $1883\text{ K}$ | $448\text{ K}$ | $27\text{ K}$ | $22\text{ K}$ | $60.1 \to 40.3$ | $41\%$ | $1\%$ | $1\%$ | 7 | S |
| W1 | $0{+}626\text{ M}\mu$ | $848\text{ K}$ | $208\text{ K}$ | $71\text{ K}$ | $63\text{ K}$ | $20.8 \to 13.4$ | $5\%$ | $14\%$ | $1\%$ | 28 | U |
| Q6 | $0{+}646\text{ M}\mu$ | $1211\text{ K}$ | $266\text{ K}$ | $40\text{ K}$ | $35\text{ K}$ | $30.4 \to 23.2$ | $30\%$ | $1\%$ | $1\%$ | 2 | S |
| M6 | $0{+}660\text{ M}\mu$ | $1378\text{ K}$ | $266\text{ K}$ | $80\text{ K}$ | $52\text{ K}$ | $34.0 \to 22.2$ | $33\%$ | $1\%$ | $1\%$ | 59 | S |
| B2 | $0{+}668\text{ M}\mu$ | $906\text{ K}$ | $216\text{ K}$ | $96\text{ K}$ | $75\text{ K}$ | $17.1 \to 13.2$ | $4\%$ | $5\%$ | $2\%$ | 16 | U |
| T6 | $1{+}668\text{ M}\mu$ | $2355\text{ K}$ | $291\text{ K}$ | $34\text{ K}$ | $25\text{ K}$ | $41.4 \to 19.1$ | $57\%$ | $0\%$ | $1\%$ | 11 | U |
| D4 | $0{+}669\text{ M}\mu$ | $1009\text{ K}$ | $186\text{ K}$ | $35\text{ K}$ | $28\text{ K}$ | $55.7 \to 15.9$ | $70\%$ | $0\%$ | $0\%$ | 2 | S |
| M5 | $0{+}677\text{ M}\mu$ | $1183\text{ K}$ | $219\text{ K}$ | $73\text{ K}$ | $48\text{ K}$ | $32.6 \to 20.2$ | $37\%$ | $1\%$ | $1\%$ | 139 | U |
| R1 | $0{+}756\text{ M}\mu$ | $913\text{ K}$ | $220\text{ K}$ | $87\text{ K}$ | $74\text{ K}$ | $17.3 \to 12.4$ | $3\%$ | $8\%$ | $0\%$ | 9 | S |
| F1 | $0{+}859\text{ M}\mu$ | $1485\text{ K}$ | $311\text{ K}$ | $218\text{ K}$ | $135\text{ K}$ | $17.6 \to 15.1$ | $1\%$ | $3\%$ | $3\%$ | 6 | U |
| O2 | $7{+}1069\text{ M}\mu$ | $18951\text{ K}$ | $3144\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $17.0 \to 9.5$ | $35\%$ | $0\%$ | $0\%$ | 1 | S |
| Q8 | $0{+}1107\text{ M}\mu$ | $1786\text{ K}$ | $437\text{ K}$ | $184\text{ K}$ | $109\text{ K}$ | $29.4 \to 20.2$ | $6\%$ | $6\%$ | $1\%$ | 109 | S |

<!-- [Vol. 4B | Book Page 307 | PDF Page 327] -->
<a id="page-307"></a>

| tên | thời gian chạy | byte | ô nhớ | nút | đã học | kích thước | tầm thường | loại bỏ | bao hàm | lần xả | sat? |
|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|---:|:---:|
| C5 | $0{+}1127\text{ M}\mu$ | $1987\text{ K}$ | $419\text{ K}$ | $159\text{ K}$ | $104\text{ K}$ | $24.4 \to 16.5$ | $12\%$ | $2\%$ | $1\%$ | 776 | S |
| D2 | $0{+}1159\text{ M}\mu$ | $962\text{ K}$ | $177\text{ K}$ | $54\text{ K}$ | $45\text{ K}$ | $51.8 \to 11.5$ | $73\%$ | $0\%$ | $0\%$ | 2 | U |
| C3 | $0{+}1578\text{ M}\mu$ | $2375\text{ K}$ | $571\text{ K}$ | $190\text{ K}$ | $96\text{ K}$ | $49.7 \to 23.4$ | $39\%$ | $3\%$ | $2\%$ | 11 | S |
| D1 | $0{+}1707\text{ M}\mu$ | $1172\text{ K}$ | $230\text{ K}$ | $76\text{ K}$ | $62\text{ K}$ | $45.1 \to 11.6$ | $73\%$ | $0\%$ | $0\%$ | 2 | U |
| T5 | $1{+}1735\text{ M}\mu$ | $3658\text{ K}$ | $617\text{ K}$ | $80\text{ K}$ | $59\text{ K}$ | $72.5 \to 40.9$ | $50\%$ | $0\%$ | $0\%$ | 43 | S |
| Q7 | $0{+}1761\text{ M}\mu$ | $2055\text{ K}$ | $419\text{ K}$ | $515\text{ K}$ | $118\text{ K}$ | $33.9 \to 20.3$ | $9\%$ | $7\%$ | $0\%$ | 12 | S |
| D3 | $0{+}1807\text{ M}\mu$ | $1283\text{ K}$ | $254\text{ K}$ | $77\text{ K}$ | $64\text{ K}$ | $57.3 \to 14.0$ | $80\%$ | $0\%$ | $0\%$ | 1 | S |
| R2 | $0{+}1886\text{ M}\mu$ | $1220\text{ K}$ | $296\text{ K}$ | $173\text{ K}$ | $149\text{ K}$ | $17.0 \to 11.8$ | $3\%$ | $9\%$ | $0\%$ | 14 | U |
| O1 | $7{+}2212\text{ M}\mu$ | $18928\text{ K}$ | $3140\text{ K}$ | $5\text{ K}$ | $3\text{ K}$ | $17.3 \to 8.9$ | $39\%$ | $0\%$ | $0\%$ | 4 | U |
| W3 | $0{+}2422\text{ M}\mu$ | $1819\text{ K}$ | $448\text{ K}$ | $191\text{ K}$ | $174\text{ K}$ | $19.3 \to 15.5$ | $2\%$ | $12\%$ | $1\%$ | 18 | S |
| P2 | $0{+}2435\text{ M}\mu$ | $2039\text{ K}$ | $504\text{ K}$ | $378\text{ K}$ | $301\text{ K}$ | $20.9 \to 13.7$ | $3\%$ | $11\%$ | $1\%$ | 45 | U |
| C6 | $0{+}2792\text{ M}\mu$ | $2551\text{ K}$ | $560\text{ K}$ | $305\text{ K}$ | $217\text{ K}$ | $27.0 \to 17.0$ | $20\%$ | $2\%$ | $1\%$ | 492 | U |
| E1 | $0{+}2902\text{ M}\mu$ | $2116\text{ K}$ | $453\text{ K}$ | $180\text{ K}$ | $144\text{ K}$ | $38.0 \to 20.5$ | $21\%$ | $18\%$ | $0\%$ | 2 | S |
| P1 | $0{+}3280\text{ M}\mu$ | $2726\text{ K}$ | $674\text{ K}$ | $819\text{ K}$ | $549\text{ K}$ | $18.2 \to 14.4$ | $0\%$ | $9\%$ | $3\%$ | 45 | U |
| G6 | $1{+}3941\text{ M}\mu$ | $3523\text{ K}$ | $647\text{ K}$ | $380\text{ K}$ | $253\text{ K}$ | $31.0 \to 17.8$ | $31\%$ | $0\%$ | $0\%$ | 0 | S |
| C9 | $13{+}4220\text{ M}\mu$ | $35486\text{ K}$ | $4923\text{ K}$ | $116\text{ K}$ | $32\text{ K}$ | $11.8 \to 9.9$ | $5\%$ | $1\%$ | $1\%$ | 4986 | S |
| C2 | $0{+}4625\text{ M}\mu$ | $2942\text{ K}$ | $712\text{ K}$ | $442\text{ K}$ | $255\text{ K}$ | $46.1 \to 18.8$ | $42\%$ | $4\%$ | $1\%$ | 15 | U |
| K4 | $0{+}5122\text{ M}\mu$ | $1858\text{ K}$ | $446\text{ K}$ | $267\text{ K}$ | $241\text{ K}$ | $19.6 \to 13.7$ | $19\%$ | $2\%$ | $1\%$ | 5 | U |
| C1 | $0{+}5178\text{ M}\mu$ | $2532\text{ K}$ | $613\text{ K}$ | $510\text{ K}$ | $311\text{ K}$ | $48.9 \to 17.0$ | $48\%$ | $6\%$ | $1\%$ | 20 | U |
| G7 | $1{+}6070\text{ M}\mu$ | $4227\text{ K}$ | $771\text{ K}$ | $546\text{ K}$ | $369\text{ K}$ | $32.5 \to 17.6$ | $35\%$ | $0\%$ | $0\%$ | 0 | U |
| C8 | $13{+}6081\text{ M}\mu$ | $35014\text{ K}$ | $4823\text{ K}$ | $151\text{ K}$ | $58\text{ K}$ | $15.3 \to 10.7$ | $15\%$ | $1\%$ | $1\%$ | 8067 | U |
| T7 | $1{+}6467\text{ M}\mu$ | $5428\text{ K}$ | $544\text{ K}$ | $333\text{ K}$ | $108\text{ K}$ | $26.8 \to 15.3$ | $32\%$ | $1\%$ | $1\%$ | 14565 | S |
| C7 | $8{+}7029\text{ M}\mu$ | $20971\text{ K}$ | $3174\text{ K}$ | $908\text{ K}$ | $32\text{ K}$ | $9.5 \to 8.4$ | $0\%$ | $3\%$ | $0\%$ | 4965 | S |
| T8 | $1{+}7046\text{ M}\mu$ | $5322\text{ K}$ | $517\text{ K}$ | $356\text{ K}$ | $117\text{ K}$ | $26.9 \to 15.0$ | $33\%$ | $0\%$ | $1\%$ | 15026 | U |
| W2 | $0{+}7785\text{ M}\mu$ | $3561\text{ K}$ | $884\text{ K}$ | $501\text{ K}$ | $432\text{ K}$ | $34.7 \to 21.3$ | $13\%$ | $17\%$ | $1\%$ | 28 | S |
| G5 | $1{+}7799\text{ M}\mu$ | $4312\text{ K}$ | $844\text{ K}$ | $642\text{ K}$ | $446\text{ K}$ | $33.4 \to 17.4$ | $39\%$ | $0\%$ | $0\%$ | 0 | U |
| G1 | $0{+}8681\text{ M}\mu$ | $5052\text{ K}$ | $1221\text{ K}$ | $631\text{ K}$ | $350\text{ K}$ | $61.1 \to 34.1$ | $38\%$ | $1\%$ | $2\%$ | 55 | S |
| K1 | $0{+}9813\text{ M}\mu$ | $2864\text{ K}$ | $685\text{ K}$ | $405\text{ K}$ | $360\text{ K}$ | $36.2 \to 18.4$ | $53\%$ | $2\%$ | $0\%$ | 13 | U |
| X7 | $1{+}11857\text{ M}\mu$ | $6235\text{ K}$ | $697\text{ K}$ | $1955\text{ K}$ | $224\text{ K}$ | $40.6 \to 23.7$ | $35\%$ | $0\%$ | $1\%$ | 31174 | S |
| K0 | $0{+}11997\text{ M}\mu$ | $3034\text{ K}$ | $731\text{ K}$ | $493\text{ K}$ | $421\text{ K}$ | $35.6 \to 19.4$ | $45\%$ | $2\%$ | $0\%$ | 14 | U |
| K2 | $0{+}12601\text{ M}\mu$ | $3028\text{ K}$ | $729\text{ K}$ | $500\text{ K}$ | $427\text{ K}$ | $34.8 \to 18.0$ | $46\%$ | $2\%$ | $0\%$ | 12 | U |
| A2 | $0{+}13947\text{ M}\mu$ | $3766\text{ K}$ | $843\text{ K}$ | $645\text{ K}$ | $585\text{ K}$ | $34.4 \to 15.9$ | $32\%$ | $1\%$ | $0\%$ | 0 | S |
| K8 | $0{+}15033\text{ M}\mu$ | $2748\text{ K}$ | $680\text{ K}$ | $821\text{ K}$ | $699\text{ K}$ | $21.2 \to 13.1$ | $8\%$ | $15\%$ | $1\%$ | 93 | U |
| P4 | $0{+}16907\text{ M}\mu$ | $6936\text{ K}$ | $1721\text{ K}$ | $1676\text{ K}$ | $1314\text{ K}$ | $36.5 \to 24.0$ | $5\%$ | $11\%$ | $1\%$ | 33 | S |
| A1 | $0{+}17073\text{ M}\mu$ | $3647\text{ K}$ | $815\text{ K}$ | $763\text{ K}$ | $701\text{ K}$ | $30.7 \to 14.7$ | $29\%$ | $2\%$ | $0\%$ | 0 | U |
| T3 | $0{+}19266\text{ M}\mu$ | $10034\text{ K}$ | $2373\text{ K}$ | $2663\text{ K}$ | $323\text{ K}$ | $291.8 \to 72.9$ | $86\%$ | $1\%$ | $0\%$ | 34265 | U |
| K7 | $0{+}20577\text{ M}\mu$ | $3168\text{ K}$ | $721\text{ K}$ | $1286\text{ K}$ | $828\text{ K}$ | $23.3 \to 13.5$ | $9\%$ | $15\%$ | $0\%$ | 9 | U |
| K3 | $0{+}20990\text{ M}\mu$ | $3593\text{ K}$ | $878\text{ K}$ | $453\text{ K}$ | $407\text{ K}$ | $36.7 \to 19.0$ | $55\%$ | $2\%$ | $0\%$ | 6 | U |
| W4 | $0{+}21295\text{ M}\mu$ | $3362\text{ K}$ | $834\text{ K}$ | $977\text{ K}$ | $899\text{ K}$ | $19.0 \to 14.1$ | $4\%$ | $15\%$ | $0\%$ | 21 | U |
| M8 | $0{+}22281\text{ M}\mu$ | $4105\text{ K}$ | $994\text{ K}$ | $992\text{ K}$ | $785\text{ K}$ | $37.3 \to 20.5$ | $43\%$ | $1\%$ | $1\%$ | 6 | U |
| G2 | $0{+}23424\text{ M}\mu$ | $6910\text{ K}$ | $1685\text{ K}$ | $1198\text{ K}$ | $701\text{ K}$ | $68.8 \to 34.3$ | $47\%$ | $1\%$ | $1\%$ | 120 | U |
| D5 | $0{+}24141\text{ M}\mu$ | $3232\text{ K}$ | $779\text{ K}$ | $787\text{ K}$ | $654\text{ K}$ | $63.5 \to 13.4$ | $78\%$ | $0\%$ | $0\%$ | 2 | U |
| M7 | $0{+}24435\text{ M}\mu$ | $4438\text{ K}$ | $1077\text{ K}$ | $1047\text{ K}$ | $819\text{ K}$ | $40.6 \to 23.3$ | $42\%$ | $1\%$ | $1\%$ | 6 | S |
| C4 | $1{+}31898\text{ M}\mu$ | $8541\text{ K}$ | $2108\text{ K}$ | $1883\text{ K}$ | $1148\text{ K}$ | $60.6 \to 25.7$ | $42\%$ | $4\%$ | $1\%$ | 12 | S |
| G8 | $7{+}35174\text{ M}\mu$ | $24854\text{ K}$ | $2992\text{ K}$ | $4350\text{ K}$ | $1101\text{ K}$ | $48.0 \to 34.7$ | $9\%$ | $0\%$ | $0\%$ | 1523 | S |
| E2 | $0{+}53739\text{ M}\mu$ | $5454\text{ K}$ | $1258\text{ K}$ | $2020\text{ K}$ | $1658\text{ K}$ | $41.5 \to 20.8$ | $25\%$ | $21\%$ | $0\%$ | 3 | S |
| X8 | $2{+}248789\text{ M}\mu$ | $12814\text{ K}$ | $2311\text{ K}$ | $17005\text{ K}$ | $3145\text{ K}$ | $56.4 \to 22.5$ | $63\%$ | $0\%$ | $0\%$ | 330557 | U |
| L3 | $0{+}295571\text{ M}\mu$ | $19653\text{ K}$ | $4894\text{ K}$ | $7402\text{ K}$ | $6886\text{ K}$ | $70.7 \to 31.0$ | $63\%$ | $8\%$ | $0\%$ | 30 | U |
| L4 | $0{+}677815\text{ M}\mu$ | $22733\text{ K}$ | $5664\text{ K}$ | $8545\text{ K}$ | $7931\text{ K}$ | $78.6 \to 35.4$ | $86\%$ | $0\%$ | $0\%$ | 5 | U |
| tên | thời gian chạy | byte | ô nhớ | nút | đã học | kích thước | tầm thường | loại bỏ | bao hàm | lần xả | sat? |

Bảng 7 tóm tắt các số liệu thống kê nổi bật, một lần nữa liệt kê tất cả các trường hợp theo thứ tự thời gian chạy trung vị của chúng (không tính nhập và xuất). Mỗi thời gian chạy thực chất được chia thành hai phần, '$x{+}y$', trong đó $x$ là thời gian để khởi tạo các cấu trúc dữ liệu ở bước C1 và $y$ là thời gian cho các bước còn lại, cả hai đều được làm tròn đến megamem. Ví dụ, thời gian xử lý trung vị chính xác cho trường hợp L5 là $1{,}484{,}489\mu$ để khởi tạo, sau đó là $655{,}728\mu$ để tìm một nghiệm; con số này được hiển thị là '$1{+}1\text{ M}\mu$' ở dòng thứ ba của bảng. Thời gian khởi tạo thường không đáng kể ngoại trừ khi có nhiều mệnh đề, như trong bài toán N1.

<!-- [Vol. 4B | Book Page 308 | PDF Page 328] -->
<a id="page-308"></a>

Lần chạy trung vị của bài toán L5 cũng đã cấp phát 1,841,372 byte bộ nhớ cho dữ liệu; tổng số này bao gồm không gian cần thiết cho 210,361 ô trong mảng `MEM`, ở mức 4 byte mỗi ô, cùng với các mảng khác như `VAL`, `OVAL`, `HEAP`, v.v. Bản cài đặt được xem xét ở đây giữ các mệnh đề nhị phân chưa học trong một bảng `BIMP` riêng biệt, như được giải thích trong lời giải cho bài tập 267.

Lần chạy này của L5 đã tìm thấy một nghiệm sau khi ngầm duyệt qua một cây tìm kiếm với 138 "nút". Số lượng nút, hay "các quyết định", là số lần bước C6 của thuật toán đi tới bước C3. Nó được hiển thị là '$0\text{ K}$' trong Bảng 7, bởi vì số đếm nút, số đếm byte, và số đếm ô nhớ đều được làm tròn đến hàng nghìn gần nhất.

Số lượng nút luôn lớn hơn hoặc bằng số lượng mệnh đề đã học, tức là số lượng xung đột được phát hiện ở các mức $d > 0$. (Xem bước C7.) Trong trường hợp của bài toán L5, chỉ có 84 mệnh đề được học; vì vậy một lần nữa bảng báo cáo là '$0\text{ K}$'. 84 mệnh đề này có độ dài trung bình $r + 1 = 146.1$; sau đó quá trình rút gọn của bài tập 257 đã làm giảm mức trung bình này xuống chỉ còn $38.4$. Tuy nhiên, các mệnh đề đã rút gọn thu được vẫn còn đủ dài đến mức các mệnh đề "tầm thường" được thảo luận trong bài tập 269 đôi khi đã được sử dụng để thay thế; phép thế này đã xảy ra 43 lần ($51\%$). Hơn nữa, 19 trong số các mệnh đề đã học ($23\%$) đã bị loại bỏ ngay lập tức, bằng cách sử dụng phương pháp của bài tập 271. Các tỷ lệ phần trăm này xuất hiện ở các cột 'tầm thường' (triv) và 'loại bỏ' (disc) của bảng.

Đôi khi, như trong các bài toán D1–D5, phần lớn các mệnh đề đã học được thay thế bằng các mệnh đề tầm thường; mặt khác, 27 trong số 100 trường hợp hóa ra có tỷ lệ tầm thường ít hơn $10\%$ theo nghĩa này. Bảng 7 cũng cho thấy tỷ lệ loại bỏ là từ $5\%$ trở lên trong 26 trường hợp. Cột 'bao hàm' (sub) đề cập đến các mệnh đề đã học bị "bao hàm ngay trên đường bay" (subsumed on the fly) bởi kỹ thuật của bài tập 270; phép tối ưu hóa này ít phổ biến hơn, nhưng nó vẫn xảy ra đủ thường xuyên để trở nên đáng giá.

Sự đa dạng lớn trong các ví dụ của chúng ta được phản ánh qua sự đa dạng của các hành vi thể hiện trong Bảng 7, mặc dù một vài xu hướng thú vị cũng có thể được nhận thấy. Ví dụ, số lượng nút có tương quan tự nhiên với số lượng mệnh đề đã học, và cả hai số liệu thống kê này đều có xu hướng tăng lên khi tổng thời gian chạy tăng. Nhưng có những ngoại lệ đáng kể: Hai phần tử ngoại lai, O1 và O2, có tỷ số mem trên mỗi mệnh đề học được cao đến kinh ngạc, do dữ liệu đồ sộ của chúng.

Cột áp chót của Bảng 7 đếm tần suất Thuật toán C quyết định tự khởi động lại sau khi xả các literal không hiệu quả khỏi vết hiện tại của nó. Đại lượng này không đơn thuần biểu thị số lần bước C5 phát hiện ra rằng $M \ge M_{\text{f}}$; nó còn phụ thuộc vào mức độ linh hoạt hiện tại (xem (127)) và vào tham số $\psi$ trong Bảng 4. Một số bài toán, như A1 và A2, có độ linh hoạt cao đến mức chúng đã được giải quyết thỏa đáng mà không cần khởi động lại lần nào cả; nhưng một bài toán khác, T4, đã hoàn thành trong khoảng 500 megamem sau khi khởi động lại hơn 3000 lần.

Số lượng các đợt "thanh lọc" (các pha tái chế) không được hiển thị, nhưng nó có thể được ước lượng từ số lượng các mệnh đề đã học (xem bài tập 508). Một chính sách thanh lọc quyết liệt đã giữ cho tổng số ô nhớ nhỏ một cách thoải mái.

### Tinh chỉnh các tham số

Bảng 7 cho thấy bài toán khó nhất trong tất cả đối với Thuật toán C trong những thử nghiệm này, L4, đã tự thấy mình phải thay thế bằng các mệnh đề tầm thường trong $86\%$ thời gian nhưng chỉ thực hiện 5 lần khởi động lại. Ca kiểm thử đó có lẽ sẽ

<!-- [Vol. 4B | Book Page 309 | PDF Page 329] -->
<a id="page-309"></a>

được giải nhanh hơn nhiều nếu các tham số của thuật toán được điều chỉnh đặc biệt cho các thực thể của bài toán Langford.

Thuật toán C, như được cài đặt trong các thử nghiệm ở trên, có mười tham số chính có thể được người dùng sửa đổi trong mỗi lần chạy:
- $\alpha$, sự đánh đổi giữa $p$ và $q$ trong điểm `RANGE` của mệnh đề (xem Công thức (123));
- $\rho$, hệ số suy giảm trong điểm `ACT` của biến (xem đoạn sau (118));
- $\varrho$, hệ số suy giảm trong điểm `ACT` của mệnh đề (xem Công thức (125));
- $\Delta_{\text{p}}$, giá trị ban đầu của ngưỡng thanh lọc $M_{\text{p}}$ (xem đoạn sau (125));
- $\delta_{\text{p}}$, lượng tăng dần của $M_{\text{p}}$ (xem đoạn sau (125));
- $\tau$, ngưỡng được sử dụng để ưu tiên các mệnh đề tầm thường (xem lời giải bài tập 269);
- $w$, các lần chạy "khởi động" (warmup) đầy đủ được thực hiện sau một lần khởi động lại (xem lời giải bài tập 287);
- $p$, xác suất chọn ngẫu nhiên một biến quyết định (xem bài tập 266);
- $P$, xác suất để `OVAL`$(k)$ ban đầu là số chẵn;
- $\psi$, ngưỡng độ linh hoạt cho việc xả (xem Bảng 4).

Các giá trị cho những tham số này ban đầu đến từ những phỏng đoán theo cảm tính kinh nghiệm
$$
\begin{aligned}
\alpha = 0.2,\;\; \rho = 0.95,\;\; \varrho &= 0.999,\;\; \Delta_{\text{p}} = 20000,\;\; \delta_{\text{p}} = 500, \\
\tau = 1,\;\; w &= 0,\;\; p = 0.02,\;\; P = 0,\;\; \psi = 0.166667;
\end{aligned} \tag{193}
$$
và các giá trị mặc định đó đã mang lại kết quả tương đối tốt, nên chúng đã được sử dụng một cách vui vẻ trong nhiều tháng (mặc dù không có lý do chính đáng nào để tin rằng chúng không thể được cải thiện). Rồi cuối cùng, sau khi tác giả đã tập hợp xong bộ 100 ca kiểm thử trong Bảng 6, đã đến lúc quyết định xem nên khuyến nghị các giá trị mặc định (193) hay tìm ra một bộ số tốt hơn.

Việc tối ưu hóa tham số cho mục đích sử dụng phổ rộng tổng quát là một nhiệm vụ đầy thách thức, không chỉ vì những sự khác biệt đáng kể giữa các chủng loại thực thể SAT mà còn vì sự biến thiên do các lựa chọn ngẫu nhiên khi giải bất kỳ thực thể cụ thể nào. Thật khó để biết liệu một sự thay đổi tham số sẽ có lợi hay có hại, khi thời gian chạy lại thất thường đến mức như vậy. Ái chà—Hình 97 minh họa những biến động kịch tính ngay cả khi cả mười tham số được giữ cố định, và chỉ có mầm cho các số ngẫu nhiên là thay đổi! Hơn nữa, mười tham số này hoàn toàn không độc lập với nhau: Việc tăng $\rho$, chẳng hạn, có thể là một điều tốt, nhưng chỉ khi chín tham số còn lại cũng được sửa đổi một cách thích hợp. Vậy thì làm thế nào mà *bất kỳ* bộ giá trị mặc định nào có thể được khuyến nghị, mà không tiêu tốn một khoản chi phí khổng lồ về thời gian và tiền bạc?

May mắn thay, có một lối thoát cho tình thế tiến thoái lưỡng nan này, nhờ vào những tiến bộ trong lý thuyết học máy. F. Hutter, H. H. Hoos, K. Leyton-Brown, và T. Stützle đã phát triển một công cụ tên là ParamILS dành riêng cho việc thực hiện những tinh chỉnh như vậy [*J. Artificial Intelligence Research* **36** (2009), 267–306]; chữ 'ILS' trong cái tên này là viết tắt của "tìm kiếm cục bộ lặp" (iterated local search). Ý tưởng cơ bản là bắt đầu với một tập huấn luyện đại diện gồm các bài toán không quá khó, và thực hiện các bước đi ngẫu nhiên trong không gian tham số 10 chiều bằng cách sử dụng những sự tinh chỉnh tinh vi của các nguyên lý kiểu WalkSAT. Các tham số tốt nhất được phát hiện trong phiên huấn luyện này sau đó sẽ được đánh giá trên những bài toán khó hơn nằm ngoài tập huấn luyện.

<!-- [Vol. 4B | Book Page 310 | PDF Page 330] -->
<a id="page-310"></a>

Vào tháng 3 năm 2015, Holger Hoos đã giúp tác giả tinh chỉnh Thuật toán C bằng ParamILS. Các tham số thu được sau đó đã mang lại Hình 97, và Bảng 7, cùng nhiều giá trị thời gian chạy khác được thảo luận ở trên và ở dưới. Tập huấn luyện của chúng tôi bao gồm 17 bài toán thường tốn ít hơn $200\text{ M}\mu$ với các tham số ban đầu (193), cụ thể là $\{\text{K5}, \text{K6}, \text{M2}, \text{M4}, \text{N1}, \text{S1}, \text{S4}, \text{X4}, \text{X6}\}$ cùng với các phiên bản rút gọn của $\{\text{A1}, \text{C2}, \text{C3}, \text{D1}, \text{D2}, \text{D3}, \text{D4}, \text{K0}\}$. Ví dụ, thay vì vectơ $x_1 \ldots x_{100}$ được yêu cầu bởi bài toán A1, chúng tôi chỉ tìm một vectơ ngắn hơn $x = x_1 \ldots x_{62}$, lúc này với $\nu x = 20$; thay vì D1 và D2 chúng tôi tìm các ước số 13-bit của 31415926; thay vì K0 chúng tôi thử tô 9 màu cho đồ thị SGB `jean`.

Mười lần chạy huấn luyện độc lập với ParamILS đã cho ra mười thiết lập tham số tiềm năng $(\alpha_i, \rho_i, \ldots, \psi_i)$. Chúng tôi đã đánh giá chúng trên 17 bài toán chuẩn ban đầu của mình, cùng với 25 bài toán khác khó hơn một chút: $\{\text{F1}, \text{F2}, \text{S2}, \text{S3}, \text{T4}, \text{X5}\}$, cộng thêm các biến thể ít bị rút gọn hơn của $\{\text{A1}, \text{A2}, \text{A2}, \text{C7}, \text{C7}, \text{D3}, \text{D4}, \text{F1}, \text{F2}, \text{G1}, \text{G1}, \text{G2}, \text{G2}, \text{G8}, \text{K0}, \text{O1}, \text{O2}, \text{Q0}, \text{Q2}\}$. Đối với mỗi thiết lập trong số mười thiết lập tham số lọt vào vòng chung khảo, chúng tôi đã chạy từng bài toán trong số $17 + 25$ bài toán này với từng mầm ngẫu nhiên trong $\{1, 2, \ldots, 25\}$. Cuối cùng, hoan hô, chúng tôi đã có người chiến thắng: Các tham số $(\alpha, \rho, \ldots, \psi)$ có tổng thời gian chạy nhỏ nhất trong thử nghiệm này là
$$
\begin{aligned}
\alpha = 0.4,\;\; \rho = 0.9,\;\; \varrho &= 0.9995,\;\; \Delta_{\text{p}} = 1000,\;\; \delta_{\text{p}} = 500, \\
\tau = 10,\;\; w &= 0,\;\; p = 0.02,\;\; P = 0.5,\;\; \psi = 0.05.
\end{aligned} \tag{194}
$$
Và đây hiện là các giá trị mặc định được khuyến nghị cho việc sử dụng đa mục đích.

Qua đó chúng ta đã thu lợi được bao nhiêu? Hình 98 so sánh thời gian chạy của 100 ví dụ của chúng ta, trước và sau khi tinh chỉnh. Nó cho thấy rằng đại đa số—77 ví dụ trong số chúng—giờ đây chạy nhanh hơn; đây là những trường hợp nằm ở bên phải của đường chấm chấm nối từ $(1\text{ M}\mu, 1\text{ M}\mu)$ tới $(1\text{ T}\mu, 1\text{ T}\mu)$. Một nửa số trường hợp đạt được mức tăng tốc vượt quá $1.455$; 27 trường hợp trong số đó giờ đây chạy nhanh hơn gấp đôi so với trước kia.

Tất nhiên mọi quy tắc đều có ngoại lệ. Hành vi của trường hợp P4 đã trở nên tồi tệ hơn một cách ngoạn mục, chậm hơn gần ba bậc độ lớn! Thực vậy, trước đó chúng ta đã thấy trong Hình 97 rằng trường hợp này có thời gian chạy không ổn định đến kinh ngạc; những điểm kỳ lạ thêm nữa của P4 được thảo luận trong bài tập 511.

Bộ giải SAT chính còn lại của chúng ta, Thuật toán L, cũng có các tham số, đáng chú ý là
- $\alpha$, hệ số đánh đổi kỳ diệu trong điểm heuristic (xem Công thức (64));
- $\beta$, hệ số suy giảm cho việc kích hoạt nhìn trước kép (xem bước Y1);
- $\gamma$, trọng số mệnh đề trên mỗi literal trong điểm heuristic (xem bài tập 175);
- $\varepsilon$, độ dịch trong điểm heuristic (xem lời giải bài tập 146);
- $\Theta$, ngưỡng điểm heuristic cực đại (xem lời giải bài tập 145);
- $Y$, độ sâu cực đại của việc nhìn trước kép (xem bước Y1).

ParamILS gợi ý các giá trị mặc định sau đây, vốn đã được sử dụng trong Hình 96:
$$
\alpha = 3.5,\;\; \beta = 0.9998,\;\; \gamma = 0.2,\;\; \varepsilon = 0.001,\;\; \Theta = 20.0,\;\; Y = 1. \tag{195}
$$

Quay trở lại Hình 98, lưu ý rằng sự thay đổi từ (193) sang (194) đã cản trở đáng kể các trường hợp G3 và G4, vốn là các ví dụ về việc sinh mẫu kiểm thử. Hiển nhiên những mệnh đề như vậy có các đặc tính riêng khiến chúng ưa thích những

<!-- [Vol. 4B | Book Page 311 | PDF Page 331] -->
<a id="page-311"></a>

![Fig. 98. Median running times of Algorithm C, before and after its parameters were tuned.](../../assets/vol4b/fig_7_2_2_2_98.png)

**Hình 98.** Thời gian chạy trung vị của Thuật toán C, trước và sau khi các tham số của nó được tinh chỉnh.

thiết lập đặc biệt của các tham số. Tất nhiên, lý do chính để chúng ta đưa các tham số vào ngay từ đầu là để cho phép vi chỉnh đối với các họ mệnh đề khác nhau.

Thay vì tìm các giá trị của $(\alpha, \rho, \ldots, \psi)$ mang lại kết quả tốt trong một phổ rộng các ứng dụng, rõ ràng chúng ta có thể sử dụng một hệ thống như ParamILS để tìm các giá trị được thiết kế chuyên biệt cho một lớp bài toán cụ thể. Trên thực tế, nhiệm vụ này còn dễ hơn. Ví dụ, Hoos và tác giả đã yêu cầu tìm các thiết lập của mười tham số có xu hướng làm cho Thuật toán C hoạt động tốt nhất có thể trên các bài toán có dạng *waerden*$(3, k; n)$. Một cặp lần chạy ParamILS, chỉ dựa trên các ca huấn luyện dễ là *waerden*$(3, 9; 77)$ và *waerden*$(3, 10; 95)$, đã gợi ý các tham số
$$
\begin{aligned}
\alpha = 0.5,\;\; \rho = 0.9995,\;\; \varrho &= 0.99,\;\; \Delta_{\text{p}} = 100,\;\; \delta_{\text{p}} = 10, \\
\tau = 10,\;\; w &= 8,\;\; p = 0.01,\;\; P = 0.5,\;\; \psi = 0.15,
\end{aligned} \tag{196}
$$
và bộ tham số này thực sự hoạt động rất tốt. Hình 99 hiển thị các chi tiết điển hình, với $7 \le k \le 14$ và với chín lần chạy mẫu độc lập cho mỗi lựa chọn của $k$ và $n$. Mỗi thực thể không thỏa mãn được có $n = W(3, k)$, như được cho trong bảng ngay sau (10) ở trên; mỗi thực thể thỏa mãn được có $n = W(3, k) - 1$. Lần chạy nhanh nhất sử dụng các tham số mặc định

<!-- [Vol. 4B | Book Page 312 | PDF Page 332] -->
<a id="page-312"></a>

![Fig. 99. Running times of Algorithm C on clauses waerden(3, k; n), with and without special tuning.](../../assets/vol4b/fig_7_2_2_2_99.png)

**Hình 99.** Thời gian chạy của Thuật toán C trên các mệnh đề *waerden*$(3, k; n)$, khi có và không có sự tinh chỉnh đặc biệt.

(194) đã được ghép cặp trong Hình 99 với lần chạy nhanh nhất sử dụng các tham số đã tinh chỉnh cho *waerden* (196); tương tự, các lần chạy nhanh thứ nhì, $\ldots$, chậm thứ nhì, và chậm nhất cũng đã được ghép cặp. Lưu ý rằng các thực thể thỏa mãn được có xu hướng mất một lượng thời gian không thể đoán trước, như trong Hình 97. Mặc dù các tham số mới (196) đã được tìm ra bằng việc nghiên cứu cẩn thận chỉ hai thực thể đơn giản, chúng rõ ràng mang lại sự tiết kiệm đáng kể khi được áp dụng cho những bài toán có bản chất tương tự nhưng khó hơn rất, rất nhiều. (Xem bài tập 512 để biết thêm một ví dụ giàu tính gợi mở khác.)

### Khai thác tính song song

Trọng tâm của chúng ta trong cuốn sách hiện tại hầu như hoàn toàn đặt vào các thuật toán tuần tự, nhưng chúng ta nên nhận thức được rằng những thực thể thực sự hóc búa của SAT được giải tốt nhất bằng các phương pháp song song.

Các bài toán thích hợp với việc quay lui có thể dễ dàng được phân rã thành các bài toán con phân hoạch không gian nghiệm. Ví dụ, nếu chúng ta có sẵn 16 bộ xử lý, ta có thể cho chúng xuất phát trên các thực thể SAT độc lập trong đó các biến $x_1 x_2 x_3 x_4$ đã bị ép phải bằng $0000$, $0001$, $\ldots$, $1111$.

Tuy nhiên, một sự phân rã ngây thơ thuộc loại đó hiếm khi là chiến lược tốt nhất. Biết đâu chỉ có một trong mười sáu trường hợp kia là thực sự thách thức. Biết đâu một số

<!-- [Vol. 4B | Book Page 313 | PDF Page 333] -->
<a id="page-313"></a>

bộ xử lý lại chậm hơn các bộ xử lý khác. Biết đâu một vài bộ xử lý sẽ học được những mệnh đề mới mà các bộ xử lý khác cần phải biết. Hơn nữa, việc chia tách thành các bài toán con không nhất thiết chỉ xảy ra tại gốc của cây tìm kiếm. Việc cân bằng tải cẩn thận và chia sẻ thông tin sẽ làm tốt hơn nhiều. Những thách thức này đã được giải quyết bởi một hệ thống tiên phong tên là PSATO [H. Zhang, M. P. Bonacina, và J. Hsiang, *Journal of Symbolic Computation* **21** (1996), 543–560].

Một cách tiếp cận đơn giản hơn nhiều cũng cần được nhắc tới: Chúng ta có thể khởi chạy nhiều bộ giải khác nhau, hoặc nhiều bản sao của cùng một bộ giải, với các nguồn số ngẫu nhiên khác nhau. Ngay khi một bộ giải vừa hoàn thành, chúng ta có thể kết thúc các bộ giải còn lại.

Các bộ giải SAT song song hóa tốt nhất hiện có dựa trên mô hình "khối lập phương và chinh phục" (cube and conquer), kết hợp việc học mệnh đề hướng xung đột với các kỹ thuật nhìn trước giúp chọn các biến phân nhánh để phân hoạch; xem M. J. H. Heule, O. Kullmann, S. Wieringa, và A. Biere, *LNCS* **7261** (2012), 50–65. Nói riêng, cách tiếp cận này cực kỳ xuất sắc cho các bài toán *waerden*.

> *Hôm nay đã chứng tỏ là một kỷ nguyên mới trong công trình Logic của tôi.*
> *. . . Tôi nghĩ đến việc gọi nó là 'Phương pháp Phả hệ.'*
>
> — CHARLES L. DODGSON, *Nhật ký (Diary)* (16 tháng 7 năm 1894)

> *Phương pháp để chỉ ra một phát biểu là hằng đúng*
> *chỉ đơn thuần bao gồm việc xây dựng một bảng ở bên dưới nó theo cách thông thường*
> *và quan sát thấy rằng cột nằm dưới phép nối chính*
> *bao gồm toàn các chữ 'T'.*
>
> — W. V. O. QUINE, *Logic Toán học (Mathematical Logic)* (1940)

### Lược sử

Tam đoạn luận kinh điển "Mọi người đều phải chết; Socrates là người; do đó Socrates phải chết" cho thấy rằng khái niệm *hợp giải* (resolution) đã có từ khá xa xưa:
$$
\neg\text{Người} \vee \text{Phải chết}; \quad \neg\text{Socrates} \vee \text{Người}; \quad \therefore\ \neg\text{Socrates} \vee \text{Phải chết}.
$$
Tất nhiên, các chứng minh đại số rằng $(\neg x \vee y) \wedge (\neg z \vee x)$ kéo theo $(\neg z \vee y)$, khi $x$, $y$, và $z$ là các biểu thức Boole tùy ý, đã phải chờ cho đến khi Boole cùng những người kế tục ông ở thế kỷ 19 đưa toán học vào áp dụng cho chủ đề này. Người đóng góp đáng chú ý nhất, xét về mặt hợp giải, có lẽ là C. L. Dodgson, người đã dành những năm cuối đời để tìm tòi các lý thuyết suy luận mà nhờ đó các chuỗi lập luận phức tạp có thể được phân tích bằng tay. Ông đã xuất bản cuốn *Symbolic Logic* (Logic Biểu tượng), Phần I, vào năm 1896, hướng tới độc giả là trẻ em và những người có tâm hồn trẻ thơ bằng cách sử dụng bút danh nổi tiếng Lewis Carroll của mình. Mục VII.II.§3 của cuốn sách đó giải thích và minh họa cách khử các biến bằng hợp giải, mà ông gọi là Phương pháp Gạch chân (Method of Underscoring).

Khi Dodgson đột ngột qua đời vào đầu năm 1898, bản thảo gần như hoàn chỉnh của ông cho cuốn *Symbolic Logic*, Phần II, đã biến mất cho đến khi W. W. Bartley III có thể phục hồi lại nó vào năm 1977. Phần II được phát hiện là có chứa những ý tưởng mới lạ đến kinh ngạc—đặc biệt là Phương pháp Cây (Method of Trees) của nó, thứ lẽ ra đã làm thay đổi hoàn toàn lịch sử của việc chứng minh định lý tự động nếu nó được đưa ra ánh sáng sớm hơn. Trong phương pháp này, vốn được Carroll ghi chép rất chi tiết theo một cách rõ ràng và thú vị đáng ngạc nhiên, ông đã xây dựng các cây tìm kiếm về cơ bản giống như Hình 82, sau đó chuyển đổi chúng thành các chứng minh bằng hợp giải. Thay vì quay lui như trong Thuật toán D,

<!-- [Vol. 4B | Book Page 314 | PDF Page 334] -->
<a id="page-314"></a>

vốn là một phương pháp đệ quy tìm kiếm theo chiều sâu, ông đã làm việc theo chiều rộng: Bắt đầu từ gốc, ông khai thác các mệnh đề đơn vị khi có thể, và phân nhánh trên các mệnh đề nhị phân (hoặc thậm chí bậc ba) khi cần thiết, lần lượt điền đầy tất cả các nhánh chưa hoàn thành theo từng mức một với hy vọng có thể tái sử dụng các phép tính.

Các nhà logic học của thế kỷ 20 đã đi theo một hướng khác. Về cơ bản họ giải quyết bài toán thỏa mãn được ở dạng đối ngẫu tương đương của nó là bài toán hằng đúng (tautology problem), cụ thể là quyết định xem khi nào một công thức Boole luôn đúng. Nhưng họ gạt việc kiểm tra hằng đúng sang một bên như một điều tầm thường, bởi vì nó luôn có thể được giải trong một số hữu hạn bước bằng cách chỉ việc nhìn vào bảng chân trị. Các nhà logic học quan tâm nhiều hơn đến những bài toán có thể chứng minh được là *không giải được* trong thời gian hữu hạn, chẳng hạn như bài toán dừng—câu hỏi xem liệu một thuật toán có kết thúc hay không. Chẳng ai bận tâm đến thực tế rằng một hàm $n$ biến có một bảng chân trị dài $2^n$, vốn vượt quá kích thước của vũ trụ ngay cả khi $n$ còn khá nhỏ.

Các phép tính thực tiễn với dạng chuẩn tắc tuyển đã được tiên phong bởi Archie Blake vào năm 1937, người đã đưa ra "nhân tử chung" (consensus) của hai nguyên nhân (implicants), vốn đối ngẫu với mệnh đề hợp giải của hai mệnh đề. Tuy nhiên, công trình của Blake đã sớm bị lãng quên; E. W. Samson, B. E. Mills, và (một cách độc lập) W. V. O. Quine đã tái khám phá phép toán nhân tử chung vào những năm 1950, như đã thảo luận trong bài tập 7.1.1–31.

Bước tiến quan trọng tiếp theo được thực hiện bởi E. W. Samson và R. K. Mueller [Báo cáo AFCRC-TR-55-118 (Cambridge, Mass.: Air Force Cambridge Research Center, 1955), 16 trang], những người đã trình bày một thuật toán cho bài toán hằng đúng sử dụng nhân tử chung để khử từng biến một. Do đó thuật toán của họ tương đương với việc giải SAT bằng cách lần lượt khử các biến thông qua hợp giải. Samson và Mueller đã minh họa thuật toán của mình bằng cách áp dụng nó cho các mệnh đề không thỏa mãn được mà chúng ta đã xem xét trong (112) ở trên.

Một cách độc lập, Martin Davis và Hilary Putnam đã bắt đầu làm việc trên bài toán thỏa mãn được, được thúc đẩy bởi việc tìm kiếm các thuật toán để suy diễn các công thức trong logic vị từ cấp một—không giống như Samson, Mills, và Mueller, những người chủ yếu quan tâm đến việc tổng hợp các mạch hiệu quả. Davis và Putnam đã viết một báo cáo dài 62 trang chưa xuất bản "Các phương pháp tính toán khả thi trong phép tính mệnh đề" (Học viện Bách khoa Rensselaer, tháng 10 năm 1958) trong đó nhiều cách tiếp cận khác nhau đã được xem xét, chẳng hạn như việc loại bỏ các mệnh đề đơn vị và các literal thuần khiết, cũng như "phân tích trường hợp", tức là quay lui đối với các bài toán con $F \mid x$ và $F \mid \bar{x}$. Như một phương án thay thế cho phân tích trường hợp, họ cũng thảo luận việc khử biến $x$ bằng hợp giải. Bài tường thuật về công trình này khi được xuất bản chính thức [*JACM* **7** (1960), 201–215] đã tập trung vào việc tính toán bằng tay, và lược bỏ phân tích trường hợp để ưu tiên hợp giải; nhưng khi quy trình này về sau được cài đặt trên máy tính, phối hợp cùng George Logemann và Donald Loveland [*CACM* **5** (1962), 394–397], phương pháp quay lui qua các trường hợp khác nhau lại được phát hiện là hoạt động tốt hơn xét về mặt yêu cầu bộ nhớ. (Xem bài tường thuật của Davis về những bước phát triển này trong *Handbook of Automated Reasoning* (2001), 3–15.)

Tuy nhiên, công trình thời kỳ đầu này thực sự vẫn chưa làm cho bài toán thỏa mãn được xuất hiện trên màn hình ra-đa tâm trí của nhiều người. Còn lâu mới được như vậy; mười năm đã trôi qua trước khi SAT trở thành một từ khóa thông dụng quan trọng. Bức tranh đã thay đổi vào năm 1971, khi Stephen A. Cook chỉ ra rằng tính thỏa mãn được là chìa khóa để giải các bài toán NP-

<!-- [Vol. 4B | Book Page 315 | PDF Page 335] -->
<a id="page-315"></a>

đầy đủ (NP-complete): Ông đã chứng minh rằng bất kỳ thuật toán nào giải một bài toán quyết định trong thời gian đa thức không tất định đều có thể được biểu diễn hiệu quả dưới dạng một phép hội của các mệnh đề bậc ba cần được thỏa mãn. (Xem *STOC* **3** (1971), 151–158. Chúng ta sẽ nghiên cứu tính NP-đầy đủ trong Mục 7.9.) Như vậy, vô số bài toán cực kỳ quan trọng đều có thể được giải khá nhanh chóng, chỉ cần chúng ta có thể thiết kế được một thuật toán kha khá cho một bài toán *duy nhất*, 3SAT; và 3SAT dường như đơn giản đến mức gần như vô lý để giải.

Một năm lạc quan ngất ngây sau khi bài báo của Cook được công bố đã sớm nhường chỗ cho sự nhận thức rằng, than ôi, 3SAT xét cho cùng có lẽ không dễ đến thế. Những ý tưởng trông đầy hứa hẹn trong các trường hợp nhỏ đã không mở rộng quy mô tốt khi kích thước bài toán tăng lên. Do đó, trọng tâm chính của các công trình về tính thỏa mãn được phần lớn đã rút lui vào các lãnh địa lý thuyết, không liên quan đến thực tiễn lập trình, ngoại trừ những nghiên cứu không thường xuyên sử dụng SAT như một mô hình đơn giản cho hành vi của các thuật toán quay lui nói chung. Các ví dụ về những khảo sát như vậy, được tiên phong bởi A. T. Goldberg, P. W. Purdom, Jr., C. A. Brown, J. V. Franco, và những người khác, xuất hiện trong các bài tập 213–216. Xem P. W. Purdom, Jr., và G. N. Haven, *SICOMP* **26** (1997), 456–483, để có một bài tổng quan về những tiến bộ tiếp theo đối với các câu hỏi thuộc loại đó.

Trình độ nghệ thuật giải SAT vào đầu những năm 90 được đại diện rõ nét qua một cuộc thi lập trình quốc tế tổ chức vào năm 1992 [xem M. Buro và H. Kleine Büning, *Bulletin EATCS* **49** (February 1993), 143–151]. Các chương trình chiến thắng trong cuộc thi đó có thể được xem là những bộ giải nhìn trước thành công đầu tiên trên con đường từ Thuật toán A tới Thuật toán L. Max Böhm đã "giành huy chương vàng" bằng cách chọn biến phân nhánh tiếp theo dựa trên bộ $(H_1(x), \ldots, H_n(x))$ lớn nhất theo thứ tự từ điển, trong đó
$$
H_k(x) = h_k(x) + h_k(\bar{x}) + \min\bigl(h_k(x), h_k(\bar{x})\bigr), \quad h_k(x) = \bigl\lvert \{C \in F \mid x \in C,\, \lvert C\rvert = k\}\bigr\rvert.
$$
[Xem M. Böhm và E. Speckenmeyer, *Ann. Math. Artif. Intelligence* **17** (1996), 381–400. A. Rauzy đã độc lập đề xuất một tiêu chí phân nhánh phần nào tương tự vào năm 1988; xem *Revue d'intelligence artificielle* **2** (1988), 41–60.] Huy chương bạc thuộc về Hermann Stamm, người đã sử dụng các thành phần liên thông mạnh của đồ thị phụ thuộc có hướng để thu hẹp phạm vi tìm kiếm tại mỗi nút nhánh.

Những tiến bộ trong các thuật toán thực tiễn cho tính thỏa mãn được giờ đây bắt đầu cất cánh. Các bài toán chuẩn của năm 1992 đã được chọn ngẫu nhiên, nhưng Thử thách Cài đặt DIMACS năm 1993 còn có sự góp mặt của một số lượng lớn các thực thể SAT có cấu trúc. Mục đích chính của "thử thách" này không phải là để trao vương miện cho một người chiến thắng, mà là để quy tụ hơn 100 nhà nghiên cứu lại với nhau trong một hội thảo kéo dài ba ngày, nơi họ có thể so sánh và chia sẻ các kết quả. Nhìn lại, hiệu năng tổng thể tốt nhất vào thời điểm đó có thể nói là đã đạt được bởi một bộ giải nhìn trước công phu tên là C-SAT, vốn đã giới thiệu các kỹ thuật khảo sát chi tiết những hiệu ứng bậc nhất của các literal ứng cử viên [xem O. Dubois, P. Andre, Y. Boufkhad, và J. Carlier, *DIMACS* **26** (1996), 415–436]. Những sự tinh chỉnh tiếp theo dẫn tới các ý tưởng trong Thuật toán L đã xuất hiện trong luận án Tiến sĩ của Jon W. Freeman (Đại học Pennsylvania, 1995), và trong công trình của Chu Min Li, người đã giới thiệu kỹ thuật nhìn trước kép [xem *Information Processing Letters* **71** (1999), 75–80]. Heuristic nhị phân có trọng số (67) đã được đề xuất bởi O. Dubois và G. Dequen, *Proc. International Joint Conference on Artificial Intelligence* **17** (2001), 248–253.

<!-- [Vol. 4B | Book Page 316 | PDF Page 336] -->
<a id="page-316"></a>

Trong khi đó, những ý tưởng làm nền tảng cho Thuật toán C bắt đầu lộ diện. Matthew L. Ginsberg [*J. Artificial Intelligence Research* **1** (1993), 25–46] đã chỉ ra rằng việc nhảy lùi hiệu quả là khả thi trong khi chỉ cần ghi nhớ nhiều nhất hai mệnh đề đã học cho mỗi biến. João P. Marques-Silva, trong luận án năm 1995 của mình dưới sự hướng dẫn của Karem A. Sakallah, đã phát hiện ra cách biến các xung đột lan truyền đơn vị thành một hoặc nhiều mệnh đề học được tại "các điểm kéo theo duy nhất" (unique implication points), qua đó nâng cao tiềm năng nhảy lùi vượt qua các quyết định không ảnh hưởng đến xung đột. [Xem *IEEE Trans.* **C48** (1999), 506–521.] Các phương pháp tương tự đã được phát triển độc lập bởi Roberto J. Bayardo, Jr., và Robert C. Schrag [*AAAI Conf.* **14** (1997), 203–208], những người chỉ xem xét trường hợp đặc biệt của các mệnh đề mới có bao gồm literal quyết định hiện tại, nhưng đã giới thiệu các kỹ thuật thanh lọc một mệnh đề đã học khi một trong các literal của nó bị ép phải lật giá trị. Những phương pháp mới này đã mang lại sự tăng tốc đáng kể trên các bài toán chuẩn liên quan đến các ứng dụng công nghiệp.

Sự tồn tại của các bộ giải SAT nhanh, kết hợp với những ý tưởng mới của Gunnar Stålmarck về việc áp dụng logic vào thiết kế máy tính [xem bằng sáng chế Thụy Điển 467076 (1992)], đã dẫn đến sự ra đời của các kỹ thuật kiểm tra mô hình có cận (bounded model checking) bởi Armin Biere, Alessandro Cimatti, Edmund Clarke, và Yunshan Zhu [*LNCS* **1579** (1999), 193–207]. Các kỹ thuật thỏa mãn được cũng đã được đưa vào để giải các bài toán lập kế hoạch cổ điển trong trí tuệ nhân tạo [Henry Kautz và Bart Selman, *Proc. European Conf. Artificial Intelligence* **10** (1992), 359–363]. Các nhà thiết kế giờ đây đã có thể kiểm chứng những mô hình lớn hơn nhiều so với những gì từng khả thi bằng các phương pháp BDD.

Những đột phá lớn đã xuất hiện trong một bộ giải tên là Chaff [M. W. Moskewicz, C. F. Madigan, Y. Zhao, L. Zhang, và S. Malik, *ACM/IEEE Design Automation Conf.* **38** (2001), 530–535], có hai đổi mới đặc biệt đáng chú ý: (i) "VSIDS" (heuristic Tổng suy giảm độc lập trạng thái biến — Variable State Independent Decaying Sum), một cách chọn các literal quyết định hiệu quả đến kinh ngạc, đồng thời hoạt động tốt với việc khởi động lại, và đã gợi ý ra heuristic `ACT` thậm chí còn tốt hơn nữa của Thuật toán C vốn đã sớm thay thế nó; cùng với (ii) các cấu trúc dữ liệu lười với hai literal được canh cho mỗi mệnh đề, giúp làm cho việc lan truyền đơn vị nhanh hơn nhiều đối với các mệnh đề học được có kích thước lớn. (Một lược đồ canh phần nào tương tự, được giới thiệu sớm hơn bởi H. Zhang và M. Stickel [*J. Automated Reasoning* **24** (2000), 277–296], có nhược điểm là cần phải được cập nhật lùi khi quay lui.)

Những bước phát triển đầy hào hứng này đã châm ngòi cho sự hồi sinh của các cuộc thi SAT quốc tế, vốn được tổ chức hàng năm kể từ năm 2002. Nhà vô địch năm 2002, BerkMin của E. Goldberg và Y. Novikov, đã được mô tả rất hay trong *Discrete Applied Mathematics* **155** (2007), 1549–1561. Và năm này qua năm khác, những cuộc tranh tài đầy thử thách này đã tiếp tục sản sinh ra những tiến bộ xa hơn. Đến năm 2010, số lượng bài toán chuẩn có thể giải được trong một khoảng thời gian cho trước đã tăng hơn gấp đôi so với năm 2002, khi chạy các chương trình của năm 2002 và năm 2010 trên cùng các máy tính của năm 2010 [xem M. Järvisalo, D. Le Berre, O. Roussel, và L. Simon, *AI Magazine* **33**,1 (Spring 2012), 89–94].

Nhà vô địch toàn diện vào năm 2007 là `SATzilla`, thực chất không phải là một bộ giải SAT riêng biệt mà đúng hơn là một chương trình biết cách lựa chọn thông minh giữa các bộ giải *khác* trên bất kỳ thực thể cho trước nào. `SATzilla` trước tiên sẽ dành ra vài giây để tính toán các đặc trưng cơ bản của một bài toán: phân phối của các literal trên mỗi mệnh đề và các mệnh đề trên mỗi literal, sự cân bằng giữa các lần xuất hiện khẳng định và phủ định của
