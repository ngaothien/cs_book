<!-- [Vol. 1 | Book Page 334 | PDF Page 350] -->

### 2.3.2. Biểu diễn cây bằng cây nhị phân

Bây giờ ta chuyển từ cây nhị phân sang các cây thông thường. Hãy nhắc lại những điểm khác biệt cơ bản giữa cây và cây nhị phân theo như ta đã định nghĩa chúng:

1) Một cây luôn có một nút gốc, vì vậy nó không bao giờ rỗng; mỗi nút của một cây có thể có $0, 1, 2, 3, \dots$ nút con.
2) Một cây nhị phân có thể rỗng, và mỗi nút của nó có thể có $0$, $1$, hoặc $2$ nút con; ta phân biệt giữa một nút con "trái" và một nút con "phải".

Cũng xin nhắc lại rằng một rừng (forest) là một tập hợp có thứ tự gồm không hoặc nhiều cây. Các cây con nằm ngay bên dưới bất kỳ nút nào của một cây tạo thành một rừng.

Có một cách tự nhiên để biểu diễn bất kỳ rừng nào dưới dạng một cây nhị phân. Hãy xét rừng gồm hai cây sau đây:

![Phương trình (1): Rừng gồm hai cây.](../../assets/vol1/fig_02_03_02_eq01.png)

$$\tag{1}$$

Cây nhị phân tương ứng thu được bằng cách liên kết các nút con của mỗi gia đình lại với nhau và xóa bỏ các liên kết dọc ngoại trừ liên kết từ nút cha tới nút con đầu tiên:

![Phương trình (2): Liên kết các nút con và xóa bỏ các liên kết dọc.](../../assets/vol1/fig_02_03_02_eq02.png)

$$\tag{2}$$

<!-- [Vol. 1 | Book Page 335 | PDF Page 351] -->

Sau đó, nghiêng sơ đồ đi một góc $45^\circ$ và tinh chỉnh nhẹ, ta thu được một cây nhị phân:

![Phương trình (3): Cây nhị phân tương ứng với rừng (1).](../../assets/vol1/fig_02_03_02_eq03.png)

$$\tag{3}$$

Ngược lại, dễ thấy rằng bất kỳ cây nhị phân nào cũng tương ứng với một rừng duy nhất gồm các cây bằng cách đảo ngược quy trình trên.

Phép biến đổi từ $(1)$ sang $(3)$ cực kỳ quan trọng; nó được gọi là *tương ứng tự nhiên* (natural correspondence) giữa rừng và cây nhị phân. Cụ thể, nó cho ta một tương ứng giữa các cây và một lớp đặc biệt các cây nhị phân, đó là những cây nhị phân có nút gốc nhưng không có cây con phải. (Ta cũng có thể thay đổi góc nhìn đôi chút và cho nút gốc của một cây tương ứng với đầu danh sách của một cây nhị phân, từ đó thu được một tương ứng một-một giữa các cây có $n + 1$ nút và các cây nhị phân có $n$ nút.)

Giả sử $F = (T_1, T_2, \dots, T_n)$ là một rừng gồm các cây. Cây nhị phân $B(F)$ tương ứng với $F$ có thể được định nghĩa một cách chặt chẽ như sau:

- **a)** Nếu $n = 0$, $B(F)$ rỗng.
- **b)** Nếu $n > 0$, nút gốc của $B(F)$ là $\text{root}(T_1)$; cây con trái của $B(F)$ là $B(T_{11}, T_{12}, \dots, T_{1m})$, trong đó $T_{11}, T_{12}, \dots, T_{1m}$ là các cây con của $\text{root}(T_1)$; và cây con phải của $B(F)$ là $B(T_2, \dots, T_n)$.

Các quy tắc này xác định phép biến đổi từ $(1)$ sang $(3)$ một cách chính xác.

Đôi khi sẽ rất thuận tiện nếu vẽ sơ đồ cây nhị phân của chúng ta như trong $(2)$, mà không xoay góc $45^\circ$. Cây nhị phân *nối chỉ* tương ứng với $(1)$ là

![Phương trình (4): Cây nhị phân nối chỉ tương ứng với (1).](../../assets/vol1/fig_02_03_02_eq04.png)

$$\tag{4}$$

(hãy so sánh với Hình 24, khi thay đổi hướng của hình đó một góc $45^\circ$). Hãy chú ý rằng *các liên kết chỉ phải đi từ nút con ngoài cùng bên phải của một gia đình lên nút cha*.

<!-- [Vol. 1 | Book Page 336 | PDF Page 352] -->

Các liên kết chỉ trái không có được một cách giải thích tự nhiên như thế, do sự thiếu đối xứng giữa trái và phải.

Những ý tưởng về phép duyệt đã được khám phá ở mục trước có thể được diễn đạt lại theo ngôn ngữ của rừng (và do đó, của cây). Không có tương tự đơn giản nào cho dãy thứ tự giữa, vì không có vị trí hiển nhiên nào để chèn một nút gốc vào giữa các hậu duệ của nó; nhưng thứ tự trước và thứ tự sau thì chuyển sang một cách hiển nhiên. Cho bất kỳ một rừng khác rỗng nào, hai cách cơ bản để duyệt nó có thể được định nghĩa như sau:

| Duyệt theo thứ tự trước | Duyệt theo thứ tự sau |
| :--- | :--- |
| Thăm nút gốc của cây đầu tiên | Duyệt các cây con của cây đầu tiên |
| Duyệt các cây con của cây đầu tiên | Thăm nút gốc của cây đầu tiên |
| Duyệt các cây còn lại | Duyệt các cây còn lại |

Để hiểu ý nghĩa của hai phương pháp duyệt này, hãy xét ký pháp sau đây dùng để biểu thị cấu trúc cây bằng các dấu ngoặc đơn lồng nhau:

$$(A(B, C(K)),\, D(E(H), F(J), G)). \tag{5}$$

Ký pháp này tương ứng với rừng $(1)$: Ta biểu diễn một cây bằng thông tin được viết trong nút gốc của nó, theo sau là biểu diễn của các cây con của nó; ta biểu diễn một rừng khác rỗng bằng một danh sách đặt trong ngoặc đơn gồm các biểu diễn của các cây thuộc rừng đó, phân cách nhau bởi dấu phẩy.

Nếu $(1)$ được duyệt theo thứ tự trước, ta thăm các nút theo dãy $A\,B\,C\,K\,D\,E\,H\,F\,J\,G$; đây đơn giản là $(5)$ sau khi đã lược bỏ các dấu ngoặc đơn và dấu phẩy. Thứ tự trước là một cách tự nhiên để liệt kê các nút của một cây: Ta liệt kê nút gốc trước tiên, rồi đến các hậu duệ. Nếu một cấu trúc cây được biểu diễn bằng cách thụt lề như trong Hình 20(c), các hàng sẽ xuất hiện theo thứ tự trước. Bản thân các số hiệu mục của cuốn sách này (xem Hình 22) cũng xuất hiện theo thứ tự trước; chẳng hạn, theo sau Mục 2.3 là Mục 2.3.1, tiếp đến là các Mục 2.3.2, 2.3.3, 2.3.4, 2.3.4.1, $\dots$, 2.3.4.6, 2.3.5, 2.4, v.v.

Thật thú vị khi lưu ý rằng thứ tự trước là một khái niệm lâu đời mà ta có thể gọi một cách đầy ý nghĩa là *thứ tự triều đại* (dynastic order). Khi một vị vua, công tước hay bá tước băng hà, tước vị sẽ được truyền cho người con trai trưởng, rồi đến các hậu duệ của người con trai trưởng đó, và cuối cùng nếu tất cả những người này đều qua đời thì tước vị mới chuyển sang những người con trai khác trong gia đình theo cùng quy tắc ấy. (Phong tục Anh cũng đưa các con gái trong gia đình vào cùng nguyên tắc như các con trai, chỉ trừ việc họ đứng sau tất cả các con trai.) Về mặt lý thuyết, ta có thể lấy một biểu đồ gia phả của toàn bộ giới quý tộc và viết ra các nút theo thứ tự trước; khi đó nếu ta chỉ xét những người hiện còn sống, ta sẽ thu được *thứ tự kế vị ngai vàng* (ngoại trừ những trường hợp được sửa đổi bởi các Đạo luật Thoái vị).

Thứ tự sau đối với các nút trong $(1)$ là $B\,K\,C\,A\,H\,E\,J\,F\,G\,D$; thứ tự này tương tự như thứ tự trước, ngoại trừ việc nó tương ứng với ký pháp dấu ngoặc tương tự là

$$((B, (K)C)A,\, ((H)E, (J)F, G)D), \tag{6}$$

trong đó một nút xuất hiện ngay *sau* các hậu duệ của nó thay vì ngay trước.

Các định nghĩa về thứ tự trước và thứ tự sau ăn khớp rất đẹp với phép tương ứng tự nhiên giữa cây và cây nhị phân, bởi lẽ các cây con của cây đầu tiên tương ứng với cây con nhị phân bên trái, và các cây còn lại tương ứng với cây con nhị phân bên phải. Bằng cách so sánh các định nghĩa này với các định nghĩa tương ứng

<!-- [Vol. 1 | Book Page 337 | PDF Page 353] -->

ở trang 319, ta thấy rằng việc duyệt một rừng theo thứ tự trước là *hoàn toàn giống hệt* với việc duyệt cây nhị phân tương ứng theo thứ tự trước. Việc duyệt một rừng theo thứ tự sau hoàn toàn giống hệt với việc duyệt cây nhị phân tương ứng theo *thứ tự giữa*. Do đó, các thuật toán được xây dựng trong Mục 2.3.1 có thể được sử dụng mà không cần sửa đổi gì. (Lưu ý rằng thứ tự sau đối với cây tương ứng với thứ tự giữa, *chứ không phải* thứ tự sau, đối với cây nhị phân. Đây là một điều may mắn, vì ta đã thấy rằng việc duyệt cây nhị phân theo thứ tự sau là tương đối khó.) Nhờ sự tương đương này, ta sử dụng ký hiệu $\text{P\$}$ cho nút kế tiếp theo *thứ tự sau* của nút `P` trong một cây, trong khi nó biểu thị nút kế tiếp theo *thứ tự giữa* trong một cây nhị phân.

Để lấy ví dụ về việc áp dụng các phương pháp này vào một bài toán thực tế, ta sẽ xét việc thao tác trên các công thức đại số. Những công thức như vậy được xem xét thỏa đáng nhất dưới dạng các biểu diễn của cấu trúc cây, chứ không phải những cấu hình ký hiệu một chiều hay hai chiều, và thậm chí cũng không phải là các cây nhị phân. Chẳng hạn, công thức $y = 3\ln(x + 1) - a/x^2$ có biểu diễn cây là

![Phương trình (7): Biểu diễn cây và cây nhị phân nối chỉ phải cho y = 3 ln(x+1) - a/x^2.](../../assets/vol1/fig_02_03_02_eq07.png)

$$\tag{7}$$

Ở đây hình minh họa bên trái là một sơ đồ cây thông thường giống như Hình 21, trong đó các toán tử hai ngôi $+$, $-$, $\times$, $/$, và $\uparrow$ (toán tử cuối ký hiệu phép lũy thừa) có hai cây con tương ứng với các toán hạng của chúng; toán tử một ngôi "$\ln$" có một cây con; các biến và hằng số là các nút tận cùng. Hình minh họa bên phải cho thấy cây nhị phân nối chỉ phải tương đương, bao gồm thêm một nút bổ sung $y$ đóng vai trò là đầu danh sách cho cây. Đầu danh sách có dạng được mô tả trong 2.3.1–(8).

Điều quan trọng cần lưu ý là, mặc dù cây bên trái trong $(7)$ có vẻ ngoài na ná một cây nhị phân, ở đây ta đang đối xử với nó như một *cây* tổng quát, và biểu diễn nó bằng một cây nhị phân hoàn toàn khác được hiển thị ở bên phải trong $(7)$. Mặc dù ta có thể xây dựng các thường trình thao tác đại số dựa trực tiếp trên cấu trúc cây nhị phân — cái gọi là các biểu diễn "mã ba địa chỉ" (three-address code) của các công thức đại số — nhưng trên thực tế sẽ có một số sự đơn giản hóa nếu ta sử dụng biểu diễn cây tổng quát của các công thức đại số như trong $(7)$, bởi vì việc duyệt theo thứ tự sau trên một cây dễ dàng hơn.

<!-- [Vol. 1 | Book Page 338 | PDF Page 354] -->

Các nút của cây bên trái trong $(7)$ là

$$\begin{array}{*{13}{c}@{\qquad}l}
- & \times & 3 & \ln & + & x & 1 & / & a & \uparrow & x & 2 & \text{theo thứ tự trước;} \\
3 & x & 1 & + & \ln & \times & a & x & 2 & \uparrow & / & - & \text{theo thứ tự sau.}
\end{array} \begin{aligned} \tag{8} \\ \tag{9} \end{aligned}$$

Các biểu thức đại số như $(8)$ và $(9)$ rất quan trọng, và chúng được biết đến với tên gọi "ký pháp Ba Lan" (Polish notations) vì dạng $(8)$ được giới thiệu bởi nhà lôgic học người Ba Lan, Jan Łukasiewicz. Biểu thức $(8)$ là *ký pháp tiền tố* (prefix notation) cho công thức $(7)$, và $(9)$ là *ký pháp hậu tố* (postfix notation) tương ứng. Ta sẽ quay lại chủ đề thú vị về ký pháp Ba Lan ở các chương sau; hiện tại ta hãy tạm hài lòng với hiểu biết rằng ký pháp Ba Lan có liên hệ trực tiếp với các thứ tự cơ bản của phép duyệt cây.

Ta sẽ giả sử rằng các cấu trúc cây cho những công thức đại số mà ta sắp xử lý có các nút mang dạng sau đây trong các chương trình `MIX`:

![Phương trình (10): Định dạng nút hai từ trong MIX.](../../assets/vol1/fig_02_03_02_eq10.png)

$$\tag{10}$$

Ở đây `RLINK` và `LLINK` mang ý nghĩa thông thường, còn `RTAG` mang dấu âm đối với các liên kết chỉ (tương ứng với $\text{`RTAG`} = 1$ trong các phát biểu thuật toán). Trường `TYPE` được dùng để phân biệt các loại nút khác nhau: $\text{`TYPE`} = 0$ có nghĩa là nút biểu diễn một hằng số, và `INFO` là giá trị của hằng số đó. $\text{`TYPE`} = 1$ có nghĩa là nút biểu diễn một biến, và `INFO` là tên chữ cái gồm năm ký tự của biến này. $\text{`TYPE`} \ge 2$ có nghĩa là nút biểu diễn một toán tử; `INFO` là tên chữ cái của toán tử và giá trị $\text{`TYPE`} = 2, 3, 4, \dots$ được dùng để phân biệt các toán tử khác nhau $+, -, \times, /$, v.v. Ở đây ta sẽ không bận tâm đến việc làm thế nào mà cấu trúc cây đã được thiết lập bên trong bộ nhớ máy tính ngay từ đầu, bởi vì chủ đề này được phân tích rất chi tiết trong Chương 10; ta hãy chỉ đơn thuần giả sử rằng cây đã xuất hiện sẵn trong bộ nhớ máy tính của chúng ta, và gác lại các câu hỏi về nhập và xuất dữ liệu sang phần sau.

Bây giờ ta sẽ thảo luận về ví dụ kinh điển của thao tác đại số, đó là tìm *đạo hàm* của một công thức theo biến $x$. Các chương trình lấy đạo hàm đại số nằm trong số những thường trình thao tác ký hiệu đầu tiên từng được viết cho máy tính; chúng đã được sử dụng từ tận năm 1952. Quy trình lấy đạo hàm minh họa nhiều kỹ thuật thao tác đại số, và nó có giá trị thực tiễn đáng kể trong các ứng dụng khoa học.

Những độc giả chưa quen thuộc với giải tích toán học có thể xem bài toán này như một bài tập trừu tượng về thao tác công thức, được định nghĩa bởi các quy tắc sau đây:

$$\begin{aligned}
D(x) &= 1 \tag{11} \\
D(a) &= 0, \qquad \text{nếu } a \text{ là một hằng số hoặc một biến } \ne x \tag{12} \\
D(\ln u) &= D(u)/u, \qquad \text{nếu } u \text{ là một công thức bất kỳ} \tag{13} \\
D(-u) &= -D(u) \tag{14} \\
D(u + v) &= D(u) + D(v) \tag{15} \\
D(u - v) &= D(u) - D(v) \tag{16} \\
D(u \times v) &= D(u) \times v + u \times D(v) \tag{17}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 339 | PDF Page 355] -->

$$\begin{aligned}
D(u / v) &= D(u)/v - (u \times D(v))/(v \uparrow 2) \tag{18} \\
D(u \uparrow v) &= D(u) \times (v \times (u \uparrow (v - 1))) + ((\ln u) \times D(v)) \times (u \uparrow v) \tag{19}
\end{aligned}$$

Các quy tắc này cho phép ta tính đạo hàm $D(y)$ cho bất kỳ công thức $y$ nào được tạo thành từ các toán tử được liệt kê. Dấu "$-$" trong quy tắc $(14)$ là một toán tử một ngôi, khác với dấu "$-$" hai ngôi trong $(16)$; ta sẽ dùng "$\text{neg}$" để chỉ phép đổi dấu một ngôi trong các nút cây dưới đây.

Đáng tiếc là các quy tắc $(11)$–$(19)$ chưa nói lên toàn bộ câu chuyện. Nếu ta áp dụng chúng một cách máy móc mù quáng vào một công thức khá đơn giản như

$$y = 3\ln(x + 1) - a/x^2,$$

ta sẽ nhận được

$$\begin{aligned}
D(y) &= 0 \cdot \ln(x + 1) + 3((1 + 0)/(x + 1)) \\
&\qquad - (0/x^2 - (a(1(2x^{2-1}) + ((\ln x) \cdot 0)x^2))/(x^2)^2),
\end{aligned} \tag{20}$$

một kết quả tuy đúng nhưng hoàn toàn không thể chấp nhận được. Để tránh quá nhiều phép toán dư thừa như vậy trong câu trả lời, ta phải nhận diện các trường hợp đặc biệt của việc cộng hoặc nhân với $0$, nhân với $1$, hoặc nâng lên lũy thừa bậc nhất. Những phép rút gọn này thu gọn $(20)$ thành

$$D(y) = 3(1/(x + 1)) - ((-(a(2x)))/(x^2)^2), \tag{21}$$

một kết quả dễ chấp nhận hơn nhưng vẫn chưa lý tưởng. Khái niệm về một câu trả lời thực sự thỏa đáng không được định nghĩa thật rõ ràng, bởi vì các nhà toán học khác nhau sẽ thích các công thức được biểu diễn theo những cách khác nhau; tuy nhiên, rõ ràng là $(21)$ vẫn chưa đơn giản hết mức có thể. Để đạt được tiến bộ đáng kể so với công thức $(21)$, cần phải phát triển các thường trình rút gọn đại số (xem bài tập 17), chẳng hạn nhằm thu gọn $(21)$ thành

$$D(y) = 3(x + 1)^{-1} + 2ax^{-3}. \tag{22}$$

Ở đây ta sẽ tạm bằng lòng với các thường trình có thể tạo ra $(21)$, chứ chưa phải $(22)$.

Mối quan tâm chính của chúng ta đối với thuật toán này, như thường lệ, nằm ở các chi tiết về cách thức tiến hành quy trình đó bên trong máy tính. Nhiều ngôn ngữ bậc cao và các thường trình chuyên dụng hiện có sẵn tại hầu hết các cơ sở máy tính, với những tiện ích tích hợp sẵn nhằm đơn giản hóa các thao tác đại số kiểu này; nhưng mục đích của ví dụ hiện tại là nhằm tích lũy thêm kinh nghiệm về các phép toán cơ bản trên cây.

Ý tưởng đằng sau thuật toán dưới đây là duyệt cây theo thứ tự sau, lập đạo hàm của mỗi nút trong lúc đi qua, cho đến khi cuối cùng toàn bộ đạo hàm đã được tính xong. Việc sử dụng thứ tự sau có nghĩa là ta sẽ đi tới một nút toán tử (như "$+$") *sau khi* các toán hạng của nó đã được lấy đạo hàm. Các quy tắc từ $(11)$ đến $(19)$ ngụ ý rằng mọi công thức con của công thức ban đầu sớm hay muộn cũng sẽ phải được lấy đạo hàm, vì vậy ta cứ việc thực hiện các phép lấy đạo hàm theo thứ tự sau.

Bằng cách sử dụng một cây nối chỉ phải, ta tránh được nhu cầu dùng một ngăn xếp trong quá trình hoạt động của thuật toán. Mặt khác, biểu diễn cây nối chỉ có nhược điểm là ta sẽ cần phải tạo các bản sao của những cây con; chẳng hạn, trong quy tắc cho $D(u \uparrow v)$ ta có thể cần phải sao chép $u$ và $v$ mỗi thứ ba lần. Nếu ta

<!-- [Vol. 1 | Book Page 340 | PDF Page 356] -->

chọn sử dụng biểu diễn Danh sách (List) như trong Mục 2.3.5 thay vì một cây, ta đã có thể tránh được việc sao chép như vậy.

**Thuật toán D** (*Lấy đạo hàm*). Nếu `Y` là địa chỉ của một đầu danh sách trỏ tới một công thức được biểu diễn như mô tả ở trên, và nếu `DY` là địa chỉ của đầu danh sách cho một cây rỗng, thuật toán này làm cho `NODE(DY)` trỏ tới một cây biểu diễn đạo hàm giải tích của `Y` theo biến "`X`".

- **D1.** [Khởi tạo.] Đặt $\text{`P`} \leftarrow \text{`Y`$}$ (tức là nút đầu tiên của cây theo thứ tự sau, vốn là nút đầu tiên của cây nhị phân tương ứng theo thứ tự giữa).
- **D2.** [Lấy đạo hàm.] Đặt $\text{`P1`} \leftarrow \text{`LLINK(P)`}$; và nếu $\text{`P1`} \ne \Lambda$, đặt thêm $\text{`Q1`} \leftarrow \text{`RLINK(P1)`}$. Sau đó thực hiện thường trình `DIFF[TYPE(P)]`, được mô tả dưới đây. (Các thường trình `DIFF[0]`, `DIFF[1]`, v.v., sẽ lập đạo hàm của cây có gốc `P`, và sẽ đặt biến con trỏ `Q` bằng địa chỉ nút gốc của đạo hàm đó. Các biến `P1` và `Q1` được thiết lập trước nhằm làm đơn giản hóa việc đặc tả các thường trình `DIFF`.)
- **D3.** [Khôi phục liên kết.] Nếu `TYPE(P)` biểu thị một toán tử hai ngôi, đặt $\text{`RLINK(P1)`} \leftarrow \text{`P2`}$. (Xem bước tiếp theo để biết lời giải thích.)
- **D4.** [Tiến tới $\text{`P`$}$.] Đặt $\text{`P2`} \leftarrow \text{`P`}$, $\text{`P`} \leftarrow \text{`P`$}$. Bây giờ nếu $\text{`RTAG(P2)`} = 0$ (tức là nếu `NODE(P2)` có một nút anh em ở bên phải), đặt $\text{`RLINK(P2)`} \leftarrow \text{`Q`}$. (Đây là phần khéo léo của thuật toán: Ta tạm thời phá hủy cấu trúc của cây `Y`, để một liên kết trỏ tới đạo hàm của `P2` được lưu lại cho việc sử dụng về sau. Liên kết bị mất này sẽ được khôi phục lại sau đó ở bước D3. Xem bài tập 21 để thảo luận sâu hơn về mẹo này.)
- **D5.** [Xong chưa?] Nếu $\text{`P`} \ne \text{`Y`}$, quay lại bước D2. Ngược lại, đặt $\text{`LLINK(DY)`} \leftarrow \text{`Q`}$ và $\text{`RLINK(Q)`} \leftarrow \text{`DY`}$, $\text{`RTAG(Q)`} \leftarrow 1$. $\blacksquare$

Thủ tục được mô tả trong Thuật toán D chỉ là thường trình nền cho các phép toán lấy đạo hàm vốn được thực hiện bởi các thường trình xử lý `DIFF[0]`, `DIFF[1]`, $\dots$, được gọi ở bước D2. Về nhiều mặt, Thuật toán D giống như thường trình điều khiển cho một hệ thống thông dịch hoặc trình mô phỏng máy, như đã thảo luận trong Mục 1.4.3, nhưng nó duyệt một cây thay vì một dãy lệnh đơn giản.

Để hoàn thiện Thuật toán D, ta phải định nghĩa các thường trình thực hiện việc lấy đạo hàm thực sự. Trong cuộc thảo luận dưới đây, phát biểu "`P` trỏ tới một cây" có nghĩa là `NODE(P)` là nút gốc của một cây được lưu trữ dưới dạng một cây nhị phân nối chỉ phải, mặc dù cả `RLINK(P)` và `RTAG(P)` đều sẽ vô nghĩa xét trong phạm vi cây này. Ta sẽ sử dụng một *hàm dựng cây* (tree construction function) để tạo ra các cây mới bằng cách ghép các cây nhỏ hơn lại với nhau: Giả sử $x$ ký hiệu một loại nút nào đó, hoặc là một hằng số, một biến, hoặc một toán tử, và giả sử `U` và `V` ký hiệu các con trỏ trỏ tới các cây; khi đó

- `TREE(`$x$`,U,V)` tạo một cây mới với $x$ ở nút gốc của nó và với `U` cùng `V` là các cây con của nút gốc đó: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \text{`U`}$, $\text{`RLINK(U)`} \leftarrow \text{`V`}$, $\text{`RTAG(U)`} \leftarrow 0$, $\text{`RLINK(V)`} \leftarrow \text{`W`}$, $\text{`RTAG(V)`} \leftarrow 1$.
- `TREE(`$x$`,U)` tương tự tạo một cây mới chỉ có một cây con: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \text{`U`}$, $\text{`RLINK(U)`} \leftarrow \text{`W`}$, $\text{`RTAG(U)`} \leftarrow 1$.
- `TREE(`$x$`)` tạo một cây mới với $x$ là một nút gốc tận cùng: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \Lambda$.

<!-- [Vol. 1 | Book Page 341 | PDF Page 357] -->

Hơn nữa `TYPE(W)` được thiết lập một cách thích hợp, tùy thuộc vào $x$. Trong mọi trường hợp, giá trị của `TREE` là `W`, tức là một con trỏ trỏ tới cây vừa được dựng. Độc giả nên nghiên cứu kỹ ba định nghĩa này, vì chúng minh họa cách biểu diễn cây bằng cây nhị phân. Một hàm khác, `COPY(U)`, tạo ra một bản sao của cây được trỏ bởi `U` và nhận giá trị là một con trỏ trỏ tới cây vừa được tạo ra đó. Các hàm cơ bản `TREE` và `COPY` giúp cho việc xây dựng một cây cho đạo hàm của một công thức, từng bước một, trở nên dễ dàng.

**Các toán tử không ngôi** (*hằng số và biến*). Đối với các phép toán này, `NODE(P)` là một nút tận cùng, và các giá trị của `P1`, `P2`, `Q1`, và `Q` trước phép toán là không liên quan.

- `DIFF[0]`: (`NODE(P)` là một hằng số.) Đặt $\text{`Q`} \leftarrow \text{`TREE(0)`}$.
- `DIFF[1]`: (`NODE(P)` là một biến.) Nếu $\text{`INFO(P)`} = \text{"`X`"}$, đặt $\text{`Q`} \leftarrow \text{`TREE(1)`}$; ngược lại đặt $\text{`Q`} \leftarrow \text{`TREE(0)`}$.

**Các toán tử một ngôi** (*lôgarit và đổi dấu*). Đối với các phép toán này, `NODE(P)` có một nút con, $U$, được trỏ bởi `P1`, và `Q` trỏ tới $D(U)$. Các giá trị của `P2` và `Q1` trước phép toán là không liên quan.

- `DIFF[2]`: (`NODE(P)` là "$\ln$".) Nếu $\text{`INFO(Q)`} \ne 0$, đặt $\text{`Q`} \leftarrow \text{`TREE("/",Q,COPY(P1))`}$.
- `DIFF[3]`: (`NODE(P)` là "$\text{neg}$".) Nếu $\text{`INFO(Q)`} \ne 0$, đặt $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$.

**Các toán tử hai ngôi** (*cộng, trừ, nhân, chia, lũy thừa*). Đối với các phép toán này, `NODE(P)` có hai nút con, $U$ và $V$, được trỏ tương ứng bởi `P1` và `P2`; `Q1` và `Q` trỏ tương ứng tới $D(U)$ và $D(V)$.

- `DIFF[4]`: (Phép toán "$+$".) Nếu $\text{`INFO(Q1)`} = 0$, đặt $\text{`AVAIL`} \Leftarrow \text{`Q1`}$. Ngược lại, nếu $\text{`INFO(Q)`} = 0$, đặt $\text{`AVAIL`} \Leftarrow \text{`Q`}$ và $\text{`Q`} \leftarrow \text{`Q1`}$; ngược lại đặt $\text{`Q`} \leftarrow \text{`TREE("+",Q1,Q)`}$.
- `DIFF[5]`: (Phép toán "$-$".) Nếu $\text{`INFO(Q)`} = 0$, đặt $\text{`AVAIL`} \Leftarrow \text{`Q`}$ và $\text{`Q`} \leftarrow \text{`Q1`}$. Ngược lại, nếu $\text{`INFO(Q1)`} = 0$, đặt $\text{`AVAIL`} \Leftarrow \text{`Q1`}$ và đặt $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$; ngược lại đặt $\text{`Q`} \leftarrow \text{`TREE("-",Q1,Q)`}$.
- `DIFF[6]`: (Phép toán "$\times$".) Nếu $\text{`INFO(Q1)`} \ne 0$, đặt $\text{`Q1`} \leftarrow \text{`MULT(Q1,COPY(P2))`}$. Sau đó nếu $\text{`INFO(Q)`} \ne 0$, đặt $\text{`Q`} \leftarrow \text{`MULT(COPY(P1),Q)`}$. Rồi chuyển sang `DIFF[4]`.

Ở đây `MULT(U,V)` là một hàm mới dựng một cây cho $\text{`U`} \times \text{`V`}$ nhưng đồng thời cũng thực hiện kiểm tra xem `U` hoặc `V` có bằng $1$ hay không:

$$\begin{aligned}
&\text{nếu } \text{`INFO(U)`} = 1 \text{ và } \text{`TYPE(U)`} = 0, \text{ đặt } \text{`AVAIL`} \Leftarrow \text{`U`} \text{ và } \text{`MULT(U,V)`} \leftarrow \text{`V`}; \\
&\text{nếu } \text{`INFO(V)`} = 1 \text{ và } \text{`TYPE(V)`} = 0, \text{ đặt } \text{`AVAIL`} \Leftarrow \text{`V`} \text{ và } \text{`MULT(U,V)`} \leftarrow \text{`U`}; \\
&\qquad \text{ngược lại đặt } \text{`MULT(U,V)`} \leftarrow \text{`TREE("}\times\text{",U,V)`}.
\end{aligned}$$

- `DIFF[7]`: (Phép toán "$/$".) Nếu $\text{`INFO(Q1)`} \ne 0$, đặt

$$\text{`Q1`} \leftarrow \text{`TREE("/",Q1,COPY(P2))`}.$$

Sau đó nếu $\text{`INFO(Q)`} \ne 0$, đặt

$$\text{`Q`} \leftarrow \text{`TREE("/",MULT(COPY(P1),Q),TREE("}\uparrow\text{", COPY(P2),TREE(2)))`}.$$

Rồi chuyển sang `DIFF[5]`.

- `DIFF[8]`: (Phép toán "$\uparrow$".) Xem bài tập 12.

<!-- [Vol. 1 | Book Page 342 | PDF Page 358] -->

Ta kết thúc mục này bằng việc chỉ ra cách mà tất cả các phép toán ở trên được chuyển đổi một cách dễ dàng thành một chương trình máy tính, bắt đầu "từ con số không" chỉ với ngôn ngữ máy `MIX` làm nền tảng.

**Chương trình D** (*Lấy đạo hàm*). Chương trình `MIXAL` sau đây thực hiện Thuật toán D, với $\text{rI1} \equiv \text{`P`}$ (trong bước D2/D5, và $\text{rI2} \equiv \text{`P`}$ trong vòng lặp chính), $\text{rI3} \equiv \text{`P2`}$, $\text{rI4} \equiv \text{`P1`}$, $\text{rI5} \equiv \text{`Q`}$, $\text{rI6} \equiv \text{`Q1`}$. Thứ tự của các phép tính đã được sắp xếp lại đôi chút cho thuận tiện.

| Dòng | LOC | OP | ADDRESS | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *001* | `*` | `DIFFERENTIATION IN A RIGHT-THREADED TREE` | | |
| *002* | `LLINK` | `EQU` | `4:5` | Định nghĩa các trường, xem $(10)$ |
| *003* | `RLINK` | `EQU` | `1:2` | |
| *004* | `RLINKT` | `EQU` | `0:2` | |
| *005* | `TYPE` | `EQU` | `3:3` | |
| *006* | `*` | `MAIN CONTROL ROUTINE` | | *D1. Khởi tạo.* |
| *007* | `D1` | `STJ` | `9F` | Xem toàn bộ thủ tục như một chương trình con. |
| *008* | | `LD4` | `Y(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(Y)`}$, chuẩn bị tìm $\text{`Y`$}$. |
| *009* | `1H` | `ENT2` | `0,4` | $\text{`P`} \leftarrow \text{`P1`}$. |
| *010* | `2H` | `LD4` | `0,2(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(P)`}$. |
| *011* | | `J4NZ` | `1B` | Nếu $\text{`P1`} \ne \Lambda$, lặp lại. |
| *012* | `D2` | `LD1` | `0,2(TYPE)` | *D2. Lấy đạo hàm.* |
| *013* | | `JMP` | `*+1,1` | Nhảy tới `DIFF[TYPE(P)]`. |
| *014* | | `JMP` | `CONSTANT` | Chuyển tới mục bảng cho `DIFF[0]`. |
| *015* | | `JMP` | `VARIABLE` | `DIFF[1]`. |
| *016* | | `JMP` | `LN` | `DIFF[2]`. |
| *017* | | `JMP` | `NEG` | `DIFF[3]`. |
| *018* | | `JMP` | `ADD` | `DIFF[4]`. |
| *019* | | `JMP` | `SUB` | `DIFF[5]`. |
| *020* | | `JMP` | `MUL` | `DIFF[6]`. |
| *021* | | `JMP` | `DIV` | `DIFF[7]`. |
| *022* | | `JMP` | `PWR` | `DIFF[8]`. |
| *023* | `D3` | `ST3` | `0,4(RLINK)` | *D3. Khôi phục liên kết.* $\text{`RLINK(P1)`} \leftarrow \text{`P2`}$. |
| *024* | `D4` | `ENT3` | `0,2` | *D4. Tiến tới $\text{`P`$}$.* $\text{`P2`} \leftarrow \text{`P`}$. |
| *025* | | `LD2` | `0,2(RLINKT)` | $\text{`P`} \leftarrow \text{`RLINKT(P)`}$. |
| *026* | | `J2N` | `1F` | Nhảy nếu $\text{`RTAG(P)`} = 1$; |
| *027* | | `ST5` | `0,3(RLINK)` | $\quad$ ngược lại đặt $\text{`RLINK(P2)`} \leftarrow \text{`Q`}$. |
| *028* | | `JMP` | `2B` | Lưu ý rằng `NODE(P$)` sẽ là nút tận cùng. |
| *029* | `1H` | `ENN2` | `0,2` | |
| *030* | `D5` | `ENT1` | `-Y,2` | *D5. Xong chưa?* |
| *031* | | `LD4` | `0,2(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(P)`}$, chuẩn bị cho bước D2. |
| *032* | | `LD6` | `0,4(RLINK)` | $\text{`Q1`} \leftarrow \text{`RLINK(P1)`}$. |
| *033* | | `J1NZ` | `D2` | Nhảy tới D2 nếu $\text{`P`} \ne \text{`Y`}$; |
| *034* | | `ST5` | `DY(LLINK)` | $\quad$ ngược lại đặt $\text{`LLINK(DY)`} \leftarrow \text{`Q`}$. |
| *035* | | `ENNA` | `DY` | |
| *036* | | `STA` | `0,5(RLINKT)` | $\text{`RLINK(Q)`} \leftarrow \text{`DY`}$, $\text{`RTAG(Q)`} \leftarrow 1$. |
| *037* | `9H` | `JMP` | `*` | Thoát khỏi chương trình con lấy đạo hàm. $\blacksquare$ |

Phần tiếp theo của chương trình chứa các chương trình con cơ bản `TREE` và `COPY`. Chương trình con đầu có ba lối vào `TREE0`, `TREE1`, và `TREE2`, tùy theo số lượng cây con của cây đang được dựng. Bất kể lối vào nào của chương trình con được sử dụng, $\text{rA}$ sẽ chứa địa chỉ của một hằng số đặc biệt cho biết

<!-- [Vol. 1 | Book Page 343 | PDF Page 359] -->

loại nút nào tạo nên nút gốc của cây đang được dựng; các hằng số đặc biệt này xuất hiện ở các dòng 105–124.

| Dòng | LOC | OP | ADDRESS | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *038* | `*` | `BASIC SUBROUTINES FOR TREE CONSTRUCTION` | | |
| *039* | `TREE0` | `STJ` | `9F` | Hàm `TREE(rA)`: |
| *040* | | `JMP` | `2F` | |
| *041* | `TREE1` | `ST1` | `3F(0:2)` | Hàm `TREE(rA,rI1)`: |
| *042* | | `JSJ` | `1F` | |
| *043* | `TREE2` | `STX` | `3F(0:2)` | Hàm `TREE(rA,rX,rI1)`: |
| *044* | `3H` | `ST1` | `*(RLINKT)` | $\text{`RLINK(rX)`} \leftarrow \text{rI1}$, $\text{`RTAG(rX)`} \leftarrow 0$. |
| *045* | `1H` | `STJ` | `9F` | |
| *046* | | `LDXN` | `AVAIL` | |
| *047* | | `JXZ` | `OVERFLOW` | |
| *048* | | `STX` | `0,1(RLINKT)` | $\text{`RLINK(rI1)`} \leftarrow \text{`AVAIL`}$, $\text{`RTAG(rI1)`} \leftarrow 1$. |
| *049* | | `LDX` | `3B(0:2)` | |
| *050* | | `STA` | `*+1(0:2)` | |
| *051* | | `STX` | `*(LLINK)` | Đặt `LLINK` của nút gốc tiếp theo. |
| *052* | `2H` | `LD1` | `AVAIL` | $\text{rI1} \Leftarrow \text{`AVAIL`}$. |
| *053* | | `J1Z` | `OVERFLOW` | |
| *054* | | `LDX` | `0,1(LLINK)` | |
| *055* | | `STX` | `AVAIL` | |
| *056* | | `STA` | `*+1(0:2)` | Sao chép thông tin gốc vào nút mới. |
| *057* | | `MOVE` | `*(2)` | |
| *058* | | `DEC1` | `2` | Đặt lại $\text{rI1}$ để trỏ tới nút gốc mới. |
| *059* | `9H` | `JMP` | `*` | Thoát khỏi `TREE`, $\text{rI1}$ trỏ tới cây mới. |
| *060* | `COPYP1` | `ENT1` | `0,4` | `COPY(P1)`, lối vào đặc biệt tới `COPY` |
| *061* | | `JSJ` | `COPY` | |
| *062* | `COPYP2` | `ENT1` | `0,3` | `COPY(P2)`, lối vào đặc biệt tới `COPY` |
| *063* | `COPY` | `STJ` | `9F` | Hàm `COPY(rI1)`: |
| $\vdots$ | | $\vdots$ | | (xem bài tập 13) |
| *104* | `9H` | `JMP` | `*` | Thoát khỏi `COPY`, $\text{rI1}$ trỏ tới cây mới. |
| *105* | `CON0` | `CON` | `0` | Nút biểu diễn hằng số "$0$" |
| *106* | | `CON` | `0` | |
| *107* | `CON1` | `CON` | `0` | Nút biểu diễn "$1$" |
| *108* | | `CON` | `1` | |
| *109* | `CON2` | `CON` | `0` | Nút biểu diễn "$2$" |
| *110* | | `CON` | `2` | |
| *111* | `LOG` | `CON` | `2(TYPE)` | Nút biểu diễn "$\ln$" |
| *112* | | `ALF` | `   LN` | |
| *113* | `NEGOP` | `CON` | `3(TYPE)` | Nút biểu diễn "$\text{neg}$" |
| *114* | | `ALF` | `  NEG` | |
| *115* | `PLUS` | `CON` | `4(TYPE)` | Nút biểu diễn "$+$" |
| *116* | | `ALF` | `    +` | |
| *117* | `MINUS` | `CON` | `5(TYPE)` | Nút biểu diễn "$-$" |
| *118* | | `ALF` | `    -` | |
| *119* | `TIMES` | `CON` | `6(TYPE)` | Nút biểu diễn "$\times$" |
| *120* | | `ALF` | `    *` | |
| *121* | `SLASH` | `CON` | `7(TYPE)` | Nút biểu diễn "$/$" |
| *122* | | `ALF` | `    /` | |

<!-- [Vol. 1 | Book Page 344 | PDF Page 360] -->

| Dòng | LOC | OP | ADDRESS | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *123* | `UPARROW` | `CON` | `8(TYPE)` | Nút biểu diễn "$\uparrow$" |
| *124* | | `ALF` | `   **` | $\blacksquare$ |

Phần còn lại của chương trình tương ứng với các thường trình lấy đạo hàm `DIFF[0]`, `DIFF[1]`, $\dots$; các thường trình này được viết để trả quyền điều khiển về bước D3 sau khi xử lý một toán tử hai ngôi, còn trong các trường hợp khác chúng trả về bước D4.

| Dòng | LOC | OP | ADDRESS | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *125* | `*` | `DIFFERENTIATION ROUTINES` | | |
| *126* | `VARIABLE` | `LDX` | `1,2` | |
| *127* | | `ENTA` | `CON1` | |
| *128* | | `CMPX` | `2F` | Có phải $\text{`INFO(P)`} = \text{"`X`"}$ không? |
| *129* | | `JE` | `*+2` | Nếu đúng, gọi `TREE(1)`. |
| *130* | `CONSTANT` | `ENTA` | `CON0` | Gọi `TREE(0)`. |
| *131* | | `JMP` | `TREE0` | |
| *132* | `1H` | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{địa chỉ}$ của cây mới. |
| *133* | | `JMP` | `D4` | Quay về thường trình điều khiển. |
| *134* | `2H` | `ALF` | `    X` | |
| *135* | `LN` | `LDA` | `1,5` | |
| *136* | | `JAZ` | `D4` | Quay về thường trình điều khiển nếu $\text{`INFO(Q)`} = 0$; |
| *137* | | `JMP` | `COPYP1` | $\quad$ ngược lại đặt $\text{rI1} \leftarrow \text{`COPY(P1)`}$. |
| *138* | | `ENTX` | `0,5` | |
| *139* | | `ENTA` | `SLASH` | |
| *140* | | `JMP` | `TREE2` | $\text{rI1} \leftarrow \text{`TREE("/",Q,rI1)`}$. |
| *141* | | `JMP` | `1B` | $\text{`Q`} \leftarrow \text{rI1}$, quay về điều khiển. |
| *142* | `NEG` | `LDA` | `1,5` | |
| *143* | | `JAZ` | `D4` | Quay về nếu $\text{`INFO(Q)`} = 0$. |
| *144* | | `ENTA` | `NEGOP` | |
| *145* | | `ENT1` | `0,5` | |
| *146* | | `JMP` | `TREE1` | $\text{rI1} \leftarrow \text{`TREE("neg",Q)`}$. |
| *147* | | `JMP` | `1B` | $\text{`Q`} \leftarrow \text{rI1}$, quay về điều khiển. |
| *148* | `ADD` | `LDA` | `1,6` | |
| *149* | | `JANZ` | `1F` | Nhảy trừ phi $\text{`INFO(Q1)`} = 0$. |
| *150* | `3H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`Q1`}$. |
| *151* | | `STA` | `0,6(LLINK)` | |
| *152* | | `ST6` | `AVAIL` | |
| *153* | | `JMP` | `D3` | Quay về điều khiển, toán tử hai ngôi. |
| *154* | `1H` | `LDA` | `1,5` | |
| *155* | | `JANZ` | `1F` | Nhảy trừ phi $\text{`INFO(Q)`} = 0$. |
| *156* | `2H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`Q`}$. |
| *157* | | `STA` | `0,5(LLINK)` | |
| *158* | | `ST5` | `AVAIL` | |
| *159* | | `ENT5` | `0,6` | $\text{`Q`} \leftarrow \text{`Q1`}$. |
| *160* | | `JMP` | `D3` | Quay về điều khiển. |
| *161* | `1H` | `ENTA` | `PLUS` | Chuẩn bị gọi `TREE("+",Q1,Q)`. |
| *162* | `4H` | `ENTX` | `0,6` | |
| *163* | | `ENT1` | `0,5` | |
| *164* | | `JMP` | `TREE2` | |
| *165* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{`TREE("}\pm\text{",Q1,Q)`}$. |
| *166* | | `JMP` | `D3` | Quay về điều khiển. |
| *167* | `SUB` | `LDA` | `1,5` | |
| *168* | | `JAZ` | `2B` | Nhảy nếu $\text{`INFO(Q)`} = 0$. |

<!-- [Vol. 1 | Book Page 345 | PDF Page 361] -->

| Dòng | LOC | OP | ADDRESS | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *169* | | `LDA` | `1,6` | |
| *170* | | `JANZ` | `1F` | Nhảy trừ phi $\text{`INFO(Q1)`} = 0$. |
| *171* | | `ENTA` | `NEGOP` | |
| *172* | | `ENT1` | `0,5` | |
| *173* | | `JMP` | `TREE1` | |
| *174* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$. |
| *175* | | `JMP` | `3B` | $\text{`AVAIL`} \Leftarrow \text{`Q1`}$ và quay về. |
| *176* | `1H` | `ENTA` | `MINUS` | Chuẩn bị gọi `TREE("-",Q1,Q)`. |
| *177* | | `JMP` | `4B` | |
| *178* | `MUL` | `LDA` | `1,6` | |
| *179* | | `JAZ` | `1F` | Nhảy nếu $\text{`INFO(Q1)`} = 0$; |
| *180* | | `JMP` | `COPY2` | $\quad$ ngược lại đặt $\text{rI1} \leftarrow \text{`COPY(P2)`}$. |
| *181* | | `ENTA` | `0,6` | |
| *182* | | `JMP` | `MULT` | $\text{rI1} \leftarrow \text{`MULT(Q1,COPY(P2))`}$. |
| *183* | | `ENT6` | `0,1` | $\text{`Q1`} \leftarrow \text{rI1}$. |
| *184* | `1H` | `LDA` | `1,5` | |
| *185* | | `JAZ` | `ADD` | Nhảy nếu $\text{`INFO(Q)`} = 0$; |
| *186* | | `JMP` | `COPYP1` | $\quad$ ngược lại đặt $\text{rI1} \leftarrow \text{`COPY(P1)`}$. |
| *187* | | `ENTA` | `0,1` | |
| *188* | | `ENT1` | `0,5` | |
| *189* | | `JMP` | `MULT` | $\text{rI1} \leftarrow \text{`MULT(COPY(P1),Q)`}$. |
| *190* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{rI1}$. |
| *191* | | `JMP` | `ADD` | |
| *192* | `MULT` | `STJ` | `9F` | Chương trình con `MULT(rA,rI1)`: |
| *193* | | `STA` | `1F(0:2)` | Đặt $\text{rA} \equiv \text{`U`}$, $\text{rI1} \equiv \text{`V`}$. |
| *194* | | `ST2` | `8F(0:2)` | Lưu $\text{rI2}$. |
| *195* | `1H` | `ENT2` | `*` | $\text{rI2} \leftarrow \text{`U`}$. |
| *196* | | `LDA` | `1,2` | Kiểm tra xem $\text{`INFO(U)`} = 1$ |
| *197* | | `DECA` | `1` | |
| *198* | | `JANZ` | `1F` | |
| *199* | | `LDA` | `0,2(TYPE)` | $\quad$ và xem $\text{`TYPE(U)`} = 0$. |
| *200* | | `JAZ` | `2F` | |
| *201* | `1H` | `LDA` | `1,1` | Nếu không, kiểm tra xem $\text{`INFO(V)`} = 1$ |
| *202* | | `DECA` | `1` | |
| *203* | | `JANZ` | `1F` | |
| *204* | | `LDA` | `0,1(TYPE)` | $\quad$ và xem $\text{`TYPE(V)`} = 0$. |
| *205* | | `JANZ` | `1F` | |
| *206* | | `ST1` | `*+2(0:2)` | Nếu đúng, hoán đổi $\text{`U`} \leftrightarrow \text{`V`}$. |
| *207* | | `ENT1` | `0,2` | |
| *208* | | `ENT2` | `*` | |
| *209* | `2H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`U`}$. |
| *210* | | `STA` | `0,2(LLINK)` | |
| *211* | | `ST2` | `AVAIL` | |
| *212* | | `JMP` | `8F` | Kết quả là `V`. |
| *213* | `1H` | `ENTA` | `TIMES` | |
| *214* | | `ENTX` | `0,2` | |
| *215* | | `JMP` | `TREE2` | Kết quả là `TREE("`$\times$`",U,V)`. |
| *216* | `8H` | `ENT2` | `*` | Khôi phục thiết lập $\text{rI2}$. |
| *217* | `9H` | `JMP` | `*` | Thoát khỏi `MULT` với kết quả trong $\text{rI1}$. $\blacksquare$ |

<!-- [Vol. 1 | Book Page 346 | PDF Page 362] -->

Hai thường trình còn lại `DIV` và `PWR` cũng tương tự và được để lại làm bài tập (xem bài tập 15 và 16).

### BÀI TẬP

1. ► $[20]$ Nội dung chính đã đưa ra một định nghĩa hình thức cho $B(F)$, cây nhị phân tương ứng với một rừng $F$. Hãy đưa ra một định nghĩa hình thức đảo ngược quá trình đó; nói cách khác, hãy định nghĩa $F(B)$, rừng tương ứng với một cây nhị phân $B$.

2. ► $[20]$ Ta đã định nghĩa ký pháp thập phân Dewey cho rừng trong Mục 2.3, và cho cây nhị phân trong bài tập 2.3.1–5. Như vậy nút "$J$" trong $(1)$ được biểu diễn bởi "$2.2.1$", và trong cây nhị phân tương đương $(3)$ nó được biểu diễn bởi "$11010$". Nếu có thể, hãy đưa ra một quy tắc biểu thị trực tiếp phép tương ứng tự nhiên giữa cây và cây nhị phân dưới dạng một tương ứng giữa các ký pháp thập phân Dewey.

3. $[22]$ Mối quan hệ giữa ký pháp thập phân Dewey cho các nút của một rừng với thứ tự trước và thứ tự sau của các nút đó là gì?

4. $[19]$ Phát biểu sau đây là đúng hay sai? "Các nút tận cùng của một cây xuất hiện ở cùng vị trí tương đối trong thứ tự trước và thứ tự sau."

5. $[23]$ Một tương ứng khác giữa rừng và cây nhị phân có thể được định nghĩa bằng cách cho `RLINK(P)` trỏ tới nút con ngoài cùng bên phải của `NODE(P)`, và `LLINK(P)` trỏ tới nút anh em gần nhất ở bên trái. Giả sử $F$ là một rừng tương ứng theo cách này với một cây nhị phân $B$. Thứ tự nào trên các nút của $B$ tương ứng với (a) thứ tự trước (b) thứ tự sau trên $F$?

6. $[25]$ Giả sử $T$ là một cây nhị phân khác rỗng trong đó mỗi nút có $0$ hoặc $2$ nút con. Nếu ta coi $T$ như một cây thông thường, nó tương ứng (thông qua phép tương ứng tự nhiên) với một cây nhị phân *khác* $T'$. Có mối liên hệ đơn giản nào giữa thứ tự trước, thứ tự giữa và thứ tự sau của các nút của $T$ (như được định nghĩa cho cây nhị phân) và cùng ba thứ tự đó đối với các nút của $T'$ hay không?

7. $[M20]$ Một rừng có thể được coi như một tập hợp sắp thứ tự bộ phận, nếu ta nói rằng mỗi nút đi trước các hậu duệ của nó trong cây. Các nút có được sắp xếp tôpô (như định nghĩa trong Mục 2.2.3) hay không khi chúng được liệt kê theo (a) thứ tự trước? (b) thứ tự sau? (c) thứ tự trước đảo ngược? (d) thứ tự sau đảo ngược?

8. $[M20]$ Bài tập 2.3.1–25 chỉ ra cách mà một thứ tự giữa các thông tin lưu trữ trong từng nút riêng lẻ của một cây nhị phân có thể được mở rộng thành một thứ tự tuyến tính trên tất cả các cây nhị phân. Cùng cách xây dựng đó dẫn đến một thứ tự trên tất cả các cây, dưới phép tương ứng tự nhiên. Hãy phát biểu lại định nghĩa của bài tập đó theo ngôn ngữ của cây.

9. $[M21]$ Hãy chứng minh rằng tổng số nút không tận cùng trong một rừng có mối liên hệ đơn giản với tổng số liên kết phải bằng $\Lambda$ trong cây nhị phân không nối chỉ tương ứng.

10. $[M23]$ Giả sử $F$ là một rừng gồm các cây có các nút theo thứ tự trước là $u_1, u_2, \dots, u_n$, và giả sử $F'$ là một rừng có các nút theo thứ tự trước là $u_1', u_2', \dots, u_{n'}'$. Gọi $d(u)$ là bậc (số nút con) của nút $u$. Dựa theo những ý tưởng này, hãy phát biểu và chứng minh một định lý tương tự như Định lý 2.3.1A.

11. $[15]$ Hãy vẽ các cây tương tự như những cây được hiển thị trong $(7)$, tương ứng với công thức $y = e^{-x^2}$.

12. $[M21]$ Hãy đưa ra các đặc tả cho thường trình `DIFF[8]` (phép toán "$\uparrow$"), phần đã được lược bỏ khỏi thuật toán trong nội dung chính.

<!-- [Vol. 1 | Book Page 347 | PDF Page 363] -->

13. ► $[26]$ Hãy viết một chương trình `MIX` cho chương trình con `COPY` (khớp vào chương trình trong nội dung chính ở khoảng giữa các dòng 063–104). [*Gợi ý:* Điều chỉnh Thuật toán 2.3.1C cho phù hợp với trường hợp cây nhị phân nối chỉ phải, với các điều kiện ban đầu thích hợp.]

14. ► $[M21]$ Chương trình ở bài tập 13 mất bao lâu để sao chép một cây có $n$ nút?

15. $[23]$ Hãy viết một chương trình `MIX` cho thường trình `DIV`, tương ứng với `DIFF[7]` như được đặc tả trong nội dung chính. (Thường trình này cần được thêm vào chương trình trong nội dung chính sau dòng 217.)

16. $[24]$ Hãy viết một chương trình `MIX` cho thường trình `PWR`, tương ứng với `DIFF[8]` như được đặc tả trong bài tập 12. (Thường trình này cần được thêm vào chương trình trong nội dung chính sau lời giải của bài tập 15.)

17. $[M40]$ Hãy viết một chương trình thực hiện việc rút gọn đại số có khả năng thu gọn, chẳng hạn, $(20)$ hoặc $(21)$ về $(22)$. [*Gợi ý:* Đưa thêm một trường mới vào mỗi nút, biểu diễn hệ số của nó (đối với các số hạng trong tổng) hoặc số mũ của nó (đối với các thừa số trong một tích). Áp dụng các đồng nhất thức đại số, chẳng hạn thay $\ln(u \uparrow v)$ bằng $v \ln u$; loại bỏ các phép toán $-$, $/$, $\uparrow$, và $\text{neg}$ khi có thể bằng cách sử dụng các phép toán cộng hoặc nhân tương đương. Biến $+$ và $\times$ thành các toán tử $n$-ngôi thay vì hai ngôi; gom các số hạng đồng dạng bằng cách sắp xếp các toán hạng của chúng theo thứ tự cây (bài tập 8); một số tổng và tích lúc này sẽ triệt tiêu về $0$ hoặc $1$, có thể mở ra những sự rút gọn sâu hơn nữa. Những điều chỉnh khác, như thay một tổng các lôgarit bằng lôgarit của một tích, cũng tự nhiên xuất hiện.]

18. ► $[25]$ Một cây định hướng được xác định bởi $n$ liên kết $\text{`PARENT`}[j]$ với $1 \le j \le n$ ngầm định nghĩa một cây có thứ tự nếu các nút trong mỗi gia đình được sắp thứ tự theo vị trí của chúng. Hãy thiết kế một thuật toán hiệu quả dựng một danh sách vòng liên kết đôi chứa các nút của cây có thứ tự này theo thứ tự trước. Ví dụ, cho

$$\begin{aligned}
j &= 1 \ \ 2 \ \ 3 \ \ 4 \ \ 5 \ \ 6 \ \ 7 \ \ 8 \\
\text{`PARENT`}[j] &= 3 \ \ 8 \ \ 4 \ \ 0 \ \ 4 \ \ 8 \ \ 3 \ \ 4
\end{aligned}$$

thuật toán của bạn phải tạo ra

$$\begin{aligned}
\text{`LLINK`}[j] &= 3 \ \ 8 \ \ 4 \ \ 6 \ \ 7 \ \ 2 \ \ 1 \ \ 5 \\
\text{`RLINK`}[j] &= 7 \ \ 6 \ \ 1 \ \ 3 \ \ 8 \ \ 4 \ \ 5 \ \ 2
\end{aligned}$$

và nó cũng phải báo cáo rằng nút gốc là $4$.

19. $[M35]$ Một *dàn tự do* (free lattice) là một hệ thống toán học mà (vì mục đích của bài tập này) có thể được định nghĩa đơn giản là tập hợp tất cả các công thức được tạo thành từ các biến và hai toán tử hai ngôi trừu tượng "$\lor$" và "$\land$". Một quan hệ "$X \succeq Y$" được định nghĩa giữa những công thức $X$ và $Y$ nhất định trong dàn tự do theo các quy tắc sau đây:
    - **i)** $X \lor Y \succeq W \land Z$ khi và chỉ khi $X \lor Y \succeq W$ hoặc $X \lor Y \succeq Z$ hoặc $X \succeq W \land Z$ hoặc $Y \succeq W \land Z$;
    - **ii)** $X \land Y \succeq Z$ khi và chỉ khi $X \succeq Z$ và $Y \succeq Z$;
    - **iii)** $X \succeq Y \lor Z$ khi và chỉ khi $X \succeq Y$ và $X \succeq Z$;
    - **iv)** $x \succeq Y \land Z$ khi và chỉ khi $x \succeq Y$ hoặc $x \succeq Z$, khi $x$ là một biến;
    - **v)** $X \lor Y \succeq z$ khi và chỉ khi $X \succeq z$ hoặc $Y \succeq z$, khi $z$ là một biến;
    - **vi)** $x \succeq y$ khi và chỉ khi $x = y$, khi $x$ và $y$ là các biến.

Chẳng hạn, ta tìm được $a \land (b \lor c) \succeq (a \land b) \lor (a \land c) \not\succeq a \land (b \lor c)$.

Hãy thiết kế một thuật toán kiểm tra xem $X \succeq Y$ có đúng hay không, khi biết hai công thức $X$ và $Y$ trong dàn tự do.

<!-- [Vol. 1 | Book Page 348 | PDF Page 364] -->

20. ► $[M22]$ Hãy chứng minh rằng nếu $u$ và $v$ là các nút của một rừng, thì $u$ là một tổ tiên của $v$ khi và chỉ khi $u$ đi trước $v$ trong thứ tự trước và $u$ đi sau $v$ trong thứ tự sau.

21. $[25]$ Thuật toán D điều khiển hoạt động lấy đạo hàm cho các toán tử hai ngôi, toán tử một ngôi, và toán tử không ngôi, tức là cho các cây mà các nút của chúng có bậc $2$, $1$, và $0$; nhưng nó không chỉ ra một cách tường minh việc điều khiển sẽ được xử lý như thế nào đối với các toán tử ba ngôi và các nút có bậc cao hơn. (Chẳng hạn, bài tập 17 gợi ý biến phép cộng và phép nhân thành các toán tử với số lượng toán hạng bất kỳ.) Có thể mở rộng Thuật toán D theo một cách đơn giản để nó xử lý được các toán tử có bậc lớn hơn $2$ hay không?

22. ► $[M26]$ Nếu $T$ và $T'$ là các cây, ta nói $T$ *có thể nhúng được vào* $T'$, ký hiệu là $T \subseteq T'$, nếu tồn tại một ánh xạ một-một $f$ từ các nút của $T$ vào các nút của $T'$ sao cho $f$ bảo toàn cả thứ tự trước lẫn thứ tự sau. (Nói cách khác, $u$ đi trước $v$ trong thứ tự trước đối với $T$ khi và chỉ khi $f(u)$ đi trước $f(v)$ trong thứ tự trước đối với $T'$, và điều tương tự cũng đúng với thứ tự sau. Xem Hình 25.)

![Hình 25. Một cây được nhúng trong một cây khác (xem bài tập 22).](../../assets/vol1/fig_02_03_02_25.png)

Nếu $T$ có nhiều hơn một nút, gọi $l(T)$ là cây con ngoài cùng bên trái của $\text{root}(T)$ và gọi $r(T)$ là phần còn lại của $T$, tức là $T$ sau khi đã xóa bỏ $l(T)$. Hãy chứng minh rằng $T$ có thể nhúng được vào $T'$ nếu (i) $T$ chỉ có một nút, hoặc (ii) cả $T$ và $T'$ đều có nhiều hơn một nút và hoặc $T \subseteq l(T')$, hoặc $T \subseteq r(T')$, hoặc ($l(T) \subseteq l(T')$ và $r(T) \subseteq r(T')$). Điều ngược lại có đúng không?
