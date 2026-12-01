<!-- [Vol. 1 | Book Page 164 | PDF Page 180] -->

### 1.3.3. Ứng dụng vào Hoán vị

Trong mục này chúng ta sẽ đưa ra thêm một số ví dụ về các chương trình `MIX`, đồng thời giới thiệu một số tính chất quan trọng của các phép hoán vị. Những khảo sát này cũng sẽ làm nổi bật một số khía cạnh thú vị của việc lập trình máy tính nói chung.

Các hoán vị đã được thảo luận trước đó ở Mục 1.2.5; tại đó ta đã xem hoán vị $c\,d\,f\,b\,e\,a$ như một *cách sắp xếp* (*arrangement*) sáu đối tượng $a$, $b$, $c$, $d$, $e$, $f$ trên một đường thẳng. Một cách nhìn khác cũng hoàn toàn khả dĩ: Ta có thể hình dung một hoán vị như một *sự sắp xếp lại* (*rearrangement*) hay sự đổi tên của các đối tượng. Với cách hiểu này, người ta thường sử dụng ký hiệu hai dòng, chẳng hạn,

$$\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix}, \tag{1}$$

để chỉ rằng "$a$ trở thành $c$, $b$ trở thành $d$, $c$ trở thành $f$, $d$ trở thành $b$, $e$ trở thành $e$, $f$ trở thành $a$." Nếu coi là một sự sắp xếp lại, điều này có nghĩa là đối tượng $c$ di chuyển tới vị trí trước đây vốn do đối tượng $a$ chiếm giữ; nếu coi là một sự đổi tên, điều này có nghĩa là đối tượng $a$ được đổi tên thành $c$. Ký hiệu hai dòng không bị ảnh hưởng khi ta thay đổi thứ tự của các cột; chẳng hạn, hoán vị $(1)$ cũng có thể được viết là

$$\begin{pmatrix} c & d & f & b & a & e \\ f & b & a & d & c & e \end{pmatrix}$$

và theo $718$ cách khác nữa.

Một *ký hiệu chu trình* (*cycle notation*) thường được sử dụng gắn liền với cách hiểu này. Hoán vị $(1)$ có thể được viết là

$$(a\,c\,f)(b\,d), \tag{2}$$

vẫn mang ý nghĩa "$a$ trở thành $c$, $c$ trở thành $f$, $f$ trở thành $a$, $b$ trở thành $d$, $d$ trở thành $b$." Một chu trình $(x_1\,x_2\,\dots\,x_n)$ có nghĩa là "$x_1$ trở thành $x_2$, $\dots$, $x_{n-1}$ trở thành $x_n$, $x_n$ trở thành $x_1$." Vì $e$ giữ nguyên (bất động) dưới phép hoán vị này, nó không xuất hiện trong ký hiệu chu trình; nghĩa là, các chu trình đơn (singleton cycles) chỉ gồm một phần tử như "$(e)$" theo quy ước sẽ không được viết ra. Nếu một hoán vị giữ nguyên *tất cả* các phần tử, tức là chỉ có toàn các chu trình đơn hiện diện, thì nó được gọi là *hoán vị đồng nhất* (*identity permutation*), và ta ký hiệu nó bởi "$()$".

Ký hiệu chu trình không phải là duy nhất. Chẳng hạn,

$$(b\,d)\,(a\,c\,f), \qquad (c\,f\,a)\,(b\,d), \qquad (d\,b)\,(f\,a\,c), \tag{3}$$

v.v., đều tương đương với $(2)$. Tuy nhiên, "$(a\,f\,c)\,(b\,d)$" thì không giống như vậy, bởi vì nó nói rằng $a$ chuyển thành $f$.

Thật dễ thấy tại sao ký hiệu chu trình luôn luôn thực hiện được. Xuất phát từ một phần tử bất kỳ $x_1$, phép hoán vị biến $x_1$ thành $x_2$ chẳng hạn, rồi biến $x_2$ thành $x_3$, v.v., cho đến khi cuối cùng (do chỉ có hữu hạn phần tử) ta đi tới một phần tử $x_{n+1}$ nào đó đã từng xuất hiện trong số $x_1, \dots, x_n$. Khi đó $x_{n+1}$ bắt buộc phải bằng $x_1$. Bởi lẽ nếu nó bằng $x_3$ chẳng hạn, thì ta đã biết từ trước rằng $x_2$ chuyển thành $x_3$; nhưng theo giả thiết, $x_n \ne x_2$ lại chuyển thành $x_{n+1}$. Vậy nên $x_{n+1} = x_1$, và ta có một chu trình $(x_1\,x_2\,\dots\,x_n)$ như một phần của hoán vị đang xét, với $n \ge 1$ nào đó. Nếu chu trình này chưa bao quát hết toàn bộ hoán vị, ta có thể tìm một phần tử khác $y_1$ và thu được một chu trình khác $(y_1\,y_2\,\dots\,y_m)$

<!-- [Vol. 1 | Book Page 165 | PDF Page 181] -->

theo cùng cách thức đó. Không có phần tử $y$ nào có thể bằng bất kỳ phần tử $x$ nào, bởi vì $x_i = y_j$ kéo theo $x_{i+1} = y_{j+1}$, v.v., và rốt cuộc ta sẽ tìm thấy $x_k = y_1$ với $k$ nào đó, mâu thuẫn với cách chọn $y_1$. Tất cả các chu trình cuối cùng sẽ đều được tìm thấy.

Một ứng dụng của các khái niệm này vào lập trình nảy sinh bất cứ khi nào một tập hợp gồm $n$ đối tượng cần được xếp vào một thứ tự khác. Nếu muốn sắp xếp lại các đối tượng ngay tại chỗ mà không di chuyển chúng sang vùng nhớ khác, về bản chất ta phải đi theo cấu trúc chu trình. Chẳng hạn, để thực hiện sự sắp xếp lại $(1)$, tức là để gán

$$(a, b, c, d, e, f) \leftarrow (c, d, f, b, e, a),$$

về bản chất ta sẽ đi theo cấu trúc chu trình $(2)$ và lần lượt gán

$$t \leftarrow a, \quad a \leftarrow c, \quad c \leftarrow f, \quad f \leftarrow t; \quad t \leftarrow b, \quad b \leftarrow d, \quad d \leftarrow t.$$

Việc nhận thức được rằng mọi phép biến đổi như vậy đều diễn ra theo các chu trình rời nhau thường mang lại rất nhiều lợi ích.

**Tích của các hoán vị.** Chúng ta có thể nhân hai hoán vị với nhau, với cách hiểu rằng phép nhân có nghĩa là áp dụng hoán vị này tiếp nối ngay sau hoán vị kia. Chẳng hạn, nếu hoán vị $(1)$ được theo sau bởi hoán vị

$$\begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix},$$

ta có $a$ trở thành $c$, rồi sau đó trở thành $c$; $b$ trở thành $d$, rồi trở thành $a$; v.v.:

$$\begin{aligned}
\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \times \begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix} \\
&= \begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \times \begin{pmatrix} c & d & f & b & e & a \\ c & a & e & d & f & b \end{pmatrix} \\
&= \begin{pmatrix} a & b & c & d & e & f \\ c & a & e & d & f & b \end{pmatrix}.
\end{aligned} \tag{4}$$

Rõ ràng phép nhân các hoán vị không có tính giao hoán; nói cách khác, $\pi_1 \times \pi_2$ không nhất thiết bằng $\pi_2 \times \pi_1$ khi $\pi_1$ và $\pi_2$ là các hoán vị. Độc giả có thể kiểm tra lại rằng tích trong $(4)$ sẽ cho một kết quả khác nếu ta đổi chỗ hai nhân tử (xem bài tập 3).

Một số người nhân các hoán vị theo thứ tự từ phải sang trái thay vì thứ tự từ trái sang phải có phần tự nhiên hơn được thể hiện trong $(4)$. Thực tế, giới toán học chia thành hai trường phái về vấn đề này; kết quả của việc áp dụng phép biến đổi $T_1$, rồi sau đó áp dụng $T_2$, nên được ký hiệu là $T_1 T_2$ hay $T_2 T_1$? Ở đây chúng ta dùng $T_1 T_2$.

Phương trình $(4)$ sẽ được viết như sau khi sử dụng ký hiệu chu trình:

$$(a\,c\,f)\,(b\,d)\,(a\,b\,d)\,(e\,f) = (a\,c\,e\,f\,b). \tag{5}$$

Lưu ý rằng dấu nhân "$\times$" theo quy ước được lược bỏ; điều này không gây xung đột gì với ký hiệu chu trình vì dễ thấy rằng bản thân hoán vị $(a\,c\,f)(b\,d)$ thực chất chính là tích của hai hoán vị $(a\,c\,f)$ và $(b\,d)$.

<!-- [Vol. 1 | Book Page 166 | PDF Page 182] -->

Phép nhân các hoán vị có thể được thực hiện trực tiếp thông qua ký hiệu chu trình. Chẳng hạn, để tính tích của một số hoán vị

$$(a\,c\,f\,g)\,(b\,c\,d)\,(a\,e\,d)\,(f\,a\,d\,e)(b\,g\,f\,a\,e), \tag{6}$$

ta nhận thấy (khi đi từ trái sang phải) rằng "$a$ chuyển thành $c$, sau đó $c$ chuyển thành $d$, sau đó $d$ chuyển thành $a$, sau đó $a$ chuyển thành $d$, sau đó $d$ giữ nguyên không đổi"; vì vậy kết quả chung cuộc là $a$ chuyển thành $d$ dưới tích $(6)$, và ta viết xuống "$(a\,d$" làm kết quả từng phần. Bây giờ ta xét tác động lên $d$: "$d$ chuyển thành $b$ rồi chuyển thành $g$"; ta có kết quả từng phần "$(a\,d\,g$". Xét tới $g$, ta thấy rằng "$g$ chuyển thành $a$, thành $e$, thành $f$, thành $a$", và như vậy chu trình đầu tiên đã khép lại: "$(a\,d\,g)$". Bây giờ ta chọn một phần tử mới chưa từng xuất hiện, chẳng hạn $c$; ta tìm được $c$ chuyển thành $e$, và độc giả có thể kiểm nghiệm rằng rốt cuộc ta thu được đáp số "$(a\,d\,g)(c\,e\,b)$" cho tích $(6)$.

Bây giờ chúng ta hãy thử thực hiện quá trình này bằng máy tính. Thuật toán dưới đây hình thức hóa phương pháp vừa mô tả ở đoạn trên theo một cách thức phù hợp với tính toán bằng máy.

![Hình 20. Thuật toán A để nhân các hoán vị.](../../assets/vol1/fig_01_03_03_20.png)

**Thuật toán A** (*Nhân các hoán vị ở dạng chu trình*). Thuật toán này nhận một tích của các chu trình, chẳng hạn như $(6)$, và tính hoán vị kết quả dưới dạng một tích của các chu trình rời nhau. Để cho đơn giản, việc loại bỏ các chu trình đơn không được mô tả ở đây; đó sẽ là một phần mở rộng khá dễ dàng của thuật toán. Trong quá trình thực hiện thuật toán này, ta lần lượt "đánh dấu" ("tag") các phần tử của công thức đầu vào; tức là ta đánh dấu bằng một cách nào đó những ký hiệu của công thức đầu vào đã được xử lý xong.

- **A1.** [Lượt duyệt đầu tiên.] Đánh dấu tất cả các dấu ngoặc mở, và thay thế mỗi dấu ngoặc đóng bằng một bản sao đã được đánh dấu của phần tử đứng ngay sau dấu ngoặc mở tương ứng với nó. (Xem ví dụ trong Bảng 1.)
- **A2.** [Mở chu trình.] Tìm kiếm từ trái sang phải, tìm phần tử đầu tiên chưa được đánh dấu của đầu vào. (Nếu tất cả các phần tử đều đã được đánh dấu, thuật toán kết thúc.) Đặt `START` bằng phần tử đó; xuất ra một dấu ngoặc mở; xuất ra phần tử đó; và đánh dấu nó.
- **A3.** [Đặt `CURRENT`.] Đặt `CURRENT` bằng phần tử kế tiếp của công thức.
- **A4.** [Quét công thức.] Tiến dần sang bên phải cho đến khi hoặc chạm tới điểm cuối của công thức, hoặc tìm thấy một phần tử bằng `CURRENT`; trong trường hợp thứ hai, hãy đánh dấu nó và quay lại bước A3.

<!-- [Vol. 1 | Book Page 167 | PDF Page 183] -->

**Bảng 1**
THUẬT TOÁN A ÁP DỤNG CHO $(6)$

| Sau bước | `START` | `CURRENT` | $( \ a \ c \ f \ g \ a \ ( \ b \ c \ d \ b \ ( \ a \ e \ d \ a \ ( \ f \ a \ d \ e \ f \ ( \ b \ g \ f \ a \ e \ b$ | Kết quả xuất |
| :--- | :---: | :---: | :--- | :---: |
| A1 | | | $\color{gray}{(}\ \color{black}{a\ c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| A2 | $a$ | | $\color{gray}{(}\ \color{gray}{a}\vert\color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | $(a$ |
| A3 | $a$ | $c$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c}\vert\color{black}{f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| A4 | $a$ | $c$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\vert\color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A4 | $a$ | $d$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d}\vert\color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A4 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\vert\color{black}{d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A5 | $a$ | $d$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\ \color{black}{d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}\vert$ | $d$ |
| $\cdots$ | | | | |
| A5 | $a$ | $g$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\ \color{black}{d\ e}\ \color{gray}{f\ (}\ \color{gray}{b}\ \color{black}{g\ f\ a\ e}\ \color{gray}{b}\vert$ | $g$ |
| $\cdots$ | | | | |
| A5 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}\vert$ | |
| A6 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}\vert$ | $)$ |
| $\cdots$ | | | | |
| A2 | $c$ | $a$ | $\color{gray}{(}\ \color{gray}{a\ c}\vert\color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}$ | $(c$ |
| $\cdots$ | | | | |
| A5 | $c$ | $e$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a\ d}\ \color{black}{e}\ \color{gray}{f\ (}\ \color{gray}{b\ g\ f\ a}\ \color{black}{e}\ \color{gray}{b}\vert$ | $e$ |
| $\cdots$ | | | | |
| A5 | $c$ | $b$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $b$ |
| $\cdots$ | | | | |
| A6 | $c$ | $c$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $)$ |
| $\cdots$ | | | | |
| A6 | $f$ | $f$ | $\color{gray}{(}\ \color{gray}{a\ c\ f\ g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $(f)$ |

Ở đây $\vert$ biểu thị một con trỏ đứng ngay sau phần tử vừa được quét; các phần tử đã được đánh dấu có màu xám nhạt.

- **A5.** [`CURRENT` = `START`?] Nếu $\text{`CURRENT`} \ne \text{`START`}$, xuất `CURRENT` ra và quay lại bước A4 bắt đầu lại từ phía bên trái của công thức (qua đó tiếp tục phát triển một chu trình ở đầu ra).
- **A6.** [Đóng chu trình.] (Một chu trình hoàn chỉnh ở đầu ra đã được tìm thấy.) Xuất ra một dấu ngoặc đóng, và quay lại bước A2. $\blacksquare$

Chẳng hạn, hãy xét công thức $(6)$; Bảng 1 cho thấy các giai đoạn kế tiếp nhau trong quá trình xử lý nó. Dòng đầu tiên của bảng đó thể hiện công thức sau khi các dấu ngoặc đóng đã được thay thế bởi phần tử đứng đầu của chu trình tương ứng; các dòng tiếp theo cho thấy tiến trình đạt được khi ngày càng có nhiều phần tử được đánh dấu. Một con trỏ chỉ ra vị trí đang được quan tâm hiện tại trong công thức. Kết quả xuất ra là "$(a\,d\,g)(c\,e\,b)(f)$"; lưu ý rằng các chu trình đơn cũng sẽ xuất hiện ở đầu ra.

**Một chương trình `MIX`.** Để cài đặt thuật toán này cho `MIX`, việc "đánh dấu" có thể được thực hiện bằng cách sử dụng dấu của một từ nhớ. Giả sử dữ liệu đầu vào của chúng ta được đục lỗ lên các tấm phiếu theo định dạng sau: Một tấm phiếu 80 cột được chia thành 16 trường, mỗi trường năm ký tự. Mỗi trường là một trong các dạng: (a) "`␣␣␣␣(`", biểu diễn dấu ngoặc mở bắt đầu một chu trình; (b) "`)␣␣␣␣`", biểu diễn dấu ngoặc đóng kết thúc một chu trình; (c) "`␣␣␣␣␣`", toàn khoảng trắng, có thể được chèn vào bất cứ đâu để lấp chỗ trống; hoặc (d) bất kỳ nội dung nào khác, biểu diễn một phần tử cần được hoán vị. Tấm phiếu cuối cùng của đầu vào được nhận diện nhờ có các cột 76–80 bằng "`␣␣␣␣=`". Chẳng hạn, $(6)$ có thể được đục lỗ

<!-- [Vol. 1 | Book Page 168 | PDF Page 184] -->

trên hai tấm phiếu như sau:

```text
    (    A    C    F    G )         (    B    C    D )         (    A    E    D )
    (    F    A    D    E )         (    B    G    F    A    E )                    =
```

Kết quả đầu ra của chương trình sẽ bao gồm một bản sao nguyên văn của dữ liệu đầu vào, theo sau bởi đáp số về cơ bản có cùng định dạng.

**Chương trình A** (*Nhân các hoán vị ở dạng chu trình*). Chương trình này cài đặt Thuật toán A, đồng thời bao gồm cả phần xử lý nhập, xuất dữ liệu và loại bỏ các chu trình đơn.

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `MAXWDS` | `EQU` | `1200` | | Độ dài tối đa của đầu vào |
| *02* | `PERM` | `ORIG` | `*+MAXWDS` | | Hoán vị đầu vào |
| *03* | `ANS` | `ORIG` | `*+MAXWDS` | | Vùng nhớ chứa đáp số |
| *04* | `OUTBUF` | `ORIG` | `*+24` | | Vùng đệm để in |
| *05* | `CARDS` | `EQU` | `16` | | Số hiệu thiết bị của máy đọc phiếu |
| *06* | `PRINTER` | `EQU` | `18` | | Số hiệu thiết bị của máy in |
| *07* | `BEGIN` | `IN` | `PERM(CARDS)` | | Đọc tấm phiếu đầu tiên. |
| *08* | | `ENT2` | `0` | | |
| *09* | | `LDA` | `EQUALS` | | |
| *10* | `1H` | `JBUS` | `*(CARDS)` | | Chờ chu trình đọc hoàn tất. |
| *11* | | `CMPA` | `PERM+15,2` | | |
| *12* | | `JE` | `*+2` | | Có phải tấm phiếu cuối cùng không? |
| *13* | | `IN` | `PERM+16,2(CARDS)` | | Không phải, đọc thêm phiếu nữa. |
| *14* | | `ENT1` | `OUTBUF` | | |
| *15* | | `JBUS` | `*(PRINTER)` | | In một bản sao của |
| *16* | | `MOVE` | `PERM,2(16)` | | $\quad$ tấm phiếu đầu vào. |
| *17* | | `OUT` | `OUTBUF(PRINTER)` | | |
| *18* | | `JE` | `1F` | | |
| *19* | | `INC2` | `16` | | |
| *20* | | `CMP2` | `=MAXWDS-16=` | | |
| *21* | | `JLE` | `1B` | | Lặp lại cho đến khi nhập xong dữ liệu. |
| *22* | | `HLT` | `666` | | Quá nhiều dữ liệu đầu vào! |
| *23* | `1H` | `INC2` | `15` | $1$ | Tại thời điểm này, $\text{rI2}$ từ nhớ của |
| *24* | | `ST2` | `SIZE` | $1$ | $\quad$ đầu vào đang nằm tại `PERM`, $\text{`PERM`} + 1, \dots$ |
| *25* | | `ENT3` | `0` | $1$ | *A1. Lượt duyệt đầu tiên.* |
| *26* | `2H` | `LDAN` | `PERM,3` | $A$ | Lấy phần tử kế tiếp của đầu vào. |
| *27* | | `CMPA` | `LPREN(1:5)` | $A$ | Nó có phải là "`(`" không? |
| *28* | | `JNE` | `1F` | $A$ | |
| *29* | | `STA` | `PERM,3` | $B$ | Nếu phải, đánh dấu nó. |
| *30* | | `INC3` | `1` | $B$ | Đưa phần tử khác khoảng trắng kế tiếp |
| *31* | | `LDXN` | `PERM,3` | $B$ | $\quad$ vào $\text{rX}$. |
| *32* | | `JXZ` | `*-2` | $B$ | |
| *33* | `1H` | `CMPA` | `RPREN(1:5)` | $C$ | |
| *34* | | `JNE` | `*+2` | $C$ | |
| *35* | | `STX` | `PERM,3` | $D$ | Thay "`)`" bằng $\text{rX}$ đã đánh dấu. |
| *36* | | `INC3` | `1` | $C$ | |
| *37* | | `CMP3` | `SIZE` | $C$ | Đã xử lý hết tất cả các phần tử chưa? |
| *38* | | `JL` | `2B` | $C$ | |

<!-- [Vol. 1 | Book Page 169 | PDF Page 185] -->

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *39* | | `LDA` | `LPREN` | $1$ | Chuẩn bị cho chương trình chính. |
| *40* | | `ENT1` | `ANS` | $1$ | $\text{rI1} = \text{nơi}$ lưu đáp số kế tiếp |
| *41* | `OPEN` | `ENT3` | `0` | $E$ | *A2. Mở chu trình.* |
| *42* | `1H` | `LDXN` | `PERM,3` | $F$ | Tìm phần tử chưa được đánh dấu. |
| *43* | | `JXN` | `GO` | $F$ | |
| *44* | | `INC3` | `1` | $G$ | |
| *45* | | `CMP3` | `SIZE` | $G$ | |
| *46* | | `JL` | `1B` | $G$ | |
| *47* | `*` | | | | Tất cả đã được đánh dấu. Bây giờ xuất kết quả. |
| *48* | `DONE` | `CMP1` | `=ANS=` | | |
| *49* | | `JNE` | `*+2` | | Đáp số có phải là hoán vị đồng nhất không? |
| *50* | | `MOVE` | `LPREN(2)` | | Nếu phải, đổi thành "`()`". |
| *51* | | `MOVE` | `=0=` | | Đặt 23 từ nhớ khoảng trắng vào sau đáp số. |
| *52* | | `MOVE` | `-1,1(22)` | | |
| *53* | | `ENT3` | `0` | | |
| *54* | | `OUT` | `ANS,3(PRINTER)` | | |
| *55* | | `INC3` | `24` | | |
| *56* | | `LDX` | `ANS,3` | | In ra số dòng cần thiết. |
| *57* | | `JXNZ` | `*-3` | | |
| *58* | | `HLT` | | | |
| *59* | `*` | | | | |
| *60* | `LPREN` | `ALF` | `    (` | | Các hằng số dùng trong chương trình |
| *61* | `RPREN` | `ALF` | `)    ` | | |
| *62* | `EQUALS` | `ALF` | `    =` | | |
| *63* | `*` | | | | |
| *64* | `GO` | `MOVE` | `LPREN` | $H$ | Mở một chu trình ở đầu ra. |
| *65* | | `MOVE` | `PERM,3` | $H$ | |
| *66* | | `STX` | `START` | $H$ | |
| *67* | `SUCC` | `STX` | `PERM,3` | $J$ | Đánh dấu một phần tử. |
| *68* | | `INC3` | `1` | $J$ | Tiến một bước sang phải. |
| *69* | | `LDXN` | `PERM,3(1:5)` | $J$ | *A3. Đặt `CURRENT`* (tức là $\text{rX}$). |
| *70* | | `JXN` | `1F` | $J$ | Bỏ qua các khoảng trắng. |
| *71* | | `JMP` | `*-3` | $0$ | |
| *72* | `5H` | `STX` | `0,1` | $Q$ | Xuất `CURRENT`. |
| *73* | | `INC1` | `1` | $Q$ | |
| *74* | | `ENT3` | `0` | $Q$ | Quét lại công thức lần nữa. |
| *75* | `4H` | `CMPX` | `PERM,3(1:5)` | $K$ | *A4. Quét công thức.* |
| *76* | | `JE` | `SUCC` | $K$ | $\text{Phần tử} = \text{`CURRENT`}$? |
| *77* | `1H` | `INC3` | `1` | $L$ | Tiến sang phải. |
| *78* | | `CMP3` | `SIZE` | $L$ | Đã tới cuối công thức chưa? |
| *79* | | `JL` | `4B` | $L$ | |
| *80* | | `CMPX` | `START(1:5)` | $P$ | *A5. `CURRENT` = `START`?* |
| *81* | | `JNE` | `5B` | $P$ | |
| *82* | `CLOSE` | `MOVE` | `RPREN` | $R$ | *A6. Đóng chu trình.* |
| *83* | | `CMPA` | `-3,1` | $R$ | Lưu ý: $\text{rA} = \text{"`(`"}$. |
| *84* | | `JNE` | `OPEN` | $R$ | |
| *85* | | `INC1` | `-3` | $S$ | Triệt tiêu các chu trình đơn. |
| *86* | | `JMP` | `OPEN` | $S$ | |
| *87* | | `END` | `BEGIN` | | $\blacksquare$ |

<!-- [Vol. 1 | Book Page 170 | PDF Page 186] -->

Chương trình gồm khoảng 75 lệnh này dài hơn khá nhiều so với các chương trình ở mục trước, và quả thực nó cũng dài hơn hầu hết các chương trình mà chúng ta sẽ bắt gặp trong cuốn sách này. Tuy nhiên, độ dài của nó không có gì đáng ngại, bởi vì nó chia thành một số phần nhỏ khá độc lập với nhau. Các dòng 07–22 đọc các phiếu đầu vào và in ra một bản sao của mỗi phiếu; các dòng 23–38 thực hiện bước A1 của thuật toán, tức là bước tiền xử lý đầu vào; các dòng 39–46 và 64–86 thực hiện công việc chính của Thuật toán A; và các dòng 48–57 xuất đáp số ra. Độc giả sẽ thấy rất bổ ích khi nghiên cứu càng nhiều chương trình `MIX` trong cuốn sách này càng tốt — việc rèn luyện kỹ năng đọc hiểu các chương trình máy tính của người khác là vô cùng quan trọng, thế nhưng sự đào tạo như vậy lại đáng buồn thay bị sao nhãng ở quá nhiều khóa học máy tính và điều đó đã dẫn tới những cách sử dụng máy móc tính toán kém hiệu quả một cách khủng khiếp.

**Phân tích thời gian chạy.** Các phần của Chương trình A không liên quan tới việc nhập-xuất dữ liệu đã được gắn thêm các số đếm tần suất, giống như chúng ta đã làm đối với Chương trình 1.3.2M; như vậy, dòng 30 được giả định là thực thi $B$ lần. Để thuận tiện, ta giả sử rằng không có từ nhớ trống nào xuất hiện trong đầu vào ngoại trừ ở tận cùng bên phải; dưới giả thiết này, dòng 71 không bao giờ được thực thi và bước nhảy ở dòng 32 không bao giờ xảy ra.

Bằng phép cộng đơn giản, tổng thời gian để thực thi chương trình là

$$(7 + 5A + 6B + 7C + 2D + E + 3F + 4G + 8H + 6J + 3K + 4L + 3P + 4Q + 6R + 2S)u, \tag{7}$$

cộng với thời gian dành cho việc nhập và xuất dữ liệu. Để hiểu được ý nghĩa của công thức $(7)$, chúng ta cần khảo sát mười lăm ẩn số $A$, $B$, $C$, $D$, $E$, $F$, $G$, $H$, $J$, $K$, $L$, $P$, $Q$, $R$, $S$ và phải liên hệ chúng với các đặc trưng thích hợp của dữ liệu đầu vào. Bây giờ chúng ta sẽ minh họa các nguyên lý tổng quát để giải quyết những bài toán thuộc dạng này.

Trước hết ta áp dụng "định luật Kirchhoff thứ nhất" trong lý thuyết mạch điện: Số lần một lệnh được thực thi phải bằng số lần luồng điều khiển chuyển tới lệnh đó. Quy tắc tưởng chừng hiển nhiên này thường gắn kết nhiều đại lượng với nhau theo một cách không hề hiển nhiên chút nào. Phân tích luồng chạy của Chương trình A, ta thu được các phương trình sau đây.

| Từ các dòng | Ta suy ra |
| :--- | :--- |
| 26, 38 | $A = 1 + (C - 1)$ |
| 33, 28 | $C = B + (A - B)$ |
| 41, 84, 86 | $E = 1 + R$ |
| 42, 46 | $F = E + (G - 1)$ |
| 64, 43 | $H = F - G$ |
| 67, 70, 76 | $J = H + (K - (L - J))$ |
| 75, 79 | $K = Q + (L - P)$ |
| 82, 72 | $R = P - Q$ |

Các phương trình thu được từ định luật Kirchhoff sẽ không độc lập toàn bộ với nhau; chẳng hạn, trong trường hợp hiện tại, ta thấy ngay phương trình thứ nhất và phương trình thứ hai hiển nhiên là tương đương. Hơn nữa, phương trình cuối cùng có thể được suy ra từ các phương trình còn lại,

<!-- [Vol. 1 | Book Page 171 | PDF Page 187] -->

vì phương trình thứ ba, thứ tư và thứ năm kéo theo $H = R$; do đó phương trình thứ sáu nói rằng $K = L - R$. Dù sao đi nữa, chúng ta cũng đã khử được sáu trong số mười lăm ẩn số:

$$A = C, \quad E = R + 1, \quad F = R + G, \quad H = R, \quad K = L - R, \quad Q = P - R. \tag{8}$$

Định luật Kirchhoff thứ nhất là một công cụ hữu hiệu sẽ được phân tích kỹ hơn ở Mục 2.3.4.1.

Bước tiếp theo là cố gắng đối sánh các biến số với những đặc trưng quan trọng của dữ liệu. Từ các dòng 24, 25, 30 và 36, ta tìm được

$$B + C = \text{số từ nhớ của đầu vào} = 16X - 1, \tag{9}$$

trong đó $X$ là số lượng phiếu đầu vào. Từ dòng 28,

$$B = \text{số dấu "`(`" trong đầu vào} = \text{số chu trình trong đầu vào.} \tag{10}$$

Tương tự, từ dòng 34,

$$D = \text{số dấu "`)`" trong đầu vào} = \text{số chu trình trong đầu vào.} \tag{11}$$

Bây giờ $(10)$ và $(11)$ mang lại cho chúng ta một sự kiện không thể suy ra được từ định luật Kirchhoff:

$$B = D. \tag{12}$$

Từ dòng 64,

$$H = \text{số chu trình trong đầu ra (tính cả các chu trình đơn).} \tag{13}$$

Dòng 82 nói rằng $R$ cũng bằng đúng đại lượng này; sự kiện $H = R$ trong trường hợp này *đã* có thể suy ra được từ định luật Kirchhoff, vì nó đã xuất hiện sẵn trong $(8)$.

Sử dụng sự kiện là mỗi từ nhớ khác khoảng trắng rốt cuộc đều được đánh dấu, cùng với các dòng 29, 35 và 67, ta tìm được

$$J = Y - 2B, \tag{14}$$

trong đó $Y$ là số từ nhớ khác khoảng trắng xuất hiện trong các hoán vị đầu vào. Từ sự kiện là mỗi phần tử *phân biệt* xuất hiện trong hoán vị đầu vào chỉ được ghi ra đầu ra đúng một lần, hoặc tại dòng 65 hoặc tại dòng 72, ta có

$$P = H + Q = \text{số phần tử phân biệt trong đầu vào.} \tag{15}$$

(Xem các phương trình $(8)$.) Ngẫm nghĩ một chút ta cũng thấy điều này rõ ràng từ dòng 80. Cuối cùng, ta thấy từ dòng 85 rằng

$$S = \text{số chu trình đơn trong đầu ra.} \tag{16}$$

Rõ ràng các đại lượng $B$, $C$, $H$, $J$, $P$, và $S$ mà chúng ta vừa diễn giải về bản chất là các tham số độc lập được kỳ vọng sẽ tham gia vào công thức tính thời gian của Chương trình A.

Những kết quả mà chúng ta thu được cho đến lúc này chỉ còn để lại hai ẩn số $G$ và $L$ cần phân tích. Đối với hai ẩn số này, ta phải vận dụng thêm một chút khéo léo. Các lượt quét đầu vào bắt đầu tại dòng 41 và dòng 74 luôn kết thúc hoặc tại dòng 47 (ở lần cuối cùng) hoặc tại dòng 80. Trong mỗi vòng lặp trong số $P + 1$ vòng lặp này, lệnh

<!-- [Vol. 1 | Book Page 172 | PDF Page 188] -->

"`INC3 1`" được thực hiện $B + C$ lần; việc này chỉ diễn ra tại các dòng 44, 68 và 77, nên ta thu được hệ thức không tầm thường

$$G + J + L = (B + C)(P + 1) \tag{17}$$

liên kết hai ẩn số $G$ và $L$ của chúng ta. May mắn thay, thời gian chạy $(7)$ lại là một hàm của $G + L$ (nó chứa $\cdots + 3F + 4G \cdots + 3K + 4L + \cdots = \cdots + 7G + \cdots + 7L + \cdots$), cho nên ta không cần phải cố công phân tích riêng lẻ từng đại lượng $G$ và $L$ thêm nữa.

Tổng hợp tất cả các kết quả này lại, ta tìm được tổng thời gian không tính phần nhập-xuất dữ liệu là

$$(112NX + 304X - 2M - Y + 11U + 2V - 11)u; \tag{18}$$

trong công thức này, các tên mới cho các đặc trưng dữ liệu đã được sử dụng như sau:

$$\begin{aligned}
X &= \text{số lượng phiếu của đầu vào,} \\
Y &= \text{số trường khác khoảng trắng trong đầu vào (không tính dấu "`=`" ở cuối),} \\
M &= \text{số chu trình trong đầu vào,} \\
N &= \text{số tên phần tử phân biệt trong đầu vào,} \\
U &= \text{số chu trình trong đầu ra (tính cả các chu trình đơn),} \\
V &= \text{số chu trình đơn trong đầu ra.}
\end{aligned} \tag{19}$$

Bằng cách này, chúng ta nhận thấy việc phân tích một chương trình như Chương trình A về nhiều mặt giống như việc giải một câu đố thú vị.

Chúng ta sẽ chứng minh ở bên dưới rằng, nếu hoán vị đầu ra được giả sử là ngẫu nhiên, thì các đại lượng $U$ và $V$ tính trung bình sẽ lần lượt bằng $H_N$ và $1$.

**Một cách tiếp cận khác.** Thuật toán A nhân các hoán vị với nhau khá giống với cách con người vẫn thường làm công việc đó. Khá thường xuyên, chúng ta nhận thấy các bài toán cần giải bằng máy tính rất giống với những bài toán mà con người đã phải đối mặt từ nhiều năm qua; do đó các phương pháp giải quyết đã được kiểm nghiệm qua thời gian, vốn được phát triển để những người phàm trần như chúng ta sử dụng, cũng là những thủ tục thích hợp cho các thuật toán máy tính.

Tuy nhiên, cũng thường xuyên không kém, chúng ta bắt gặp những phương pháp mới tỏ ra ưu việt hơn hẳn đối với máy tính, mặc dù chúng lại hoàn toàn không phù hợp cho con người sử dụng. Lý do cốt lõi là máy tính "suy nghĩ" theo cách khác; nó có một kiểu trí nhớ khác dành cho các sự kiện. Một ví dụ của sự khác biệt này có thể thấy ngay trong bài toán nhân hoán vị của chúng ta: Sử dụng thuật toán dưới đây, một máy tính có thể thực hiện phép nhân chỉ trong một lượt quét qua công thức, bằng cách ghi nhớ toàn bộ trạng thái hiện tại của phép hoán vị khi các chu trình của nó đang được nhân vào. Thuật toán A hướng con người phải quét qua công thức nhiều lần, mỗi lần cho một phần tử của đầu ra, nhưng thuật toán mới xử lý mọi thứ chỉ trong một lượt quét. Đây là một kỳ công mà loài người (*homo sapiens*) không thể nào thực hiện một cách đáng tin cậy được.

Phương pháp nhân hoán vị hướng máy tính này là gì? Bảng 2 minh họa ý tưởng cơ bản. Cột nằm bên dưới mỗi ký tự của dạng chu trình trong bảng đó cho biết hoán vị nào được biểu diễn bởi các chu trình bộ phận *nằm ở bên phải*; chẳng hạn, mảnh công thức "$\dots\,d\,e)(b\,g\,f\,a\,e)$" biểu diễn

<!-- [Vol. 1 | Book Page 173 | PDF Page 189] -->

**Bảng 2**
NHÂN CÁC HOÁN VỊ TRONG MỘT LƯỢT DUYỆT

$$\begin{array}{r@{\quad}*{29}{c}}
\hline
& ( & a & c & f & g & ) & ( & b & c & d & ) & ( & a & e & d & ) & ( & f & a & d & e & ) & ( & b & g & f & a & e & ) \\
a \rightarrow & d & d & a & a & a & a & a & a & a & a & a & a & d & d & d & d & d & e & e & e & e & e & e & e & e & e & e & a & a \\
b \rightarrow & c & c & c & c & c & c & c & g & g & g & g & g & g & g & g & g & g & g & g & g & g & g & g & b & b & b & b & b & b \\
c \rightarrow & e & e & e & d & d & d & d & d & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c \\
d \rightarrow & g & g & g & g & g & g & g & ) & ) & ) & d & d & ) & ) & ) & b & b & b & b & b & d & d & d & d & d & d & d & d & d \\
e \rightarrow & b & b & b & b & b & b & b & b & b & b & b & b & b & a & a & a & ) & ) & ) & ) & ) & b & b & ) & ) & ) & ) & ) & e \\
f \rightarrow & f & f & f & f & e & e & e & e & e & e & e & e & e & e & e & e & e & e & a & a & a & a & a & a & a & a & f & f & f \\
g \rightarrow & a & ) & ) & ) & ) & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & g & g & g & g \\
\hline
\end{array}$$

hoán vị

$$\begin{pmatrix} a & b & c & d & e & f & g \\ e & g & c & b & ? & a & f \end{pmatrix},$$

xuất hiện bên dưới chữ $d$ ngoài cùng bên phải của bảng.

Quan sát Bảng 2 cho thấy nó có thể được tạo lập một cách có hệ thống, nếu ta bắt đầu với hoán vị đồng nhất ở phía bên phải và làm ngược từ phải sang trái. Cột bên dưới chữ cái $x$ chỉ khác với cột ngay bên phải nó (vốn ghi lại trạng thái trước đó) ở hàng $x$; và giá trị mới ở hàng $x$ chính là giá trị vừa biến mất trong lần thay đổi ngay trước đó. Chính xác hơn, ta có thuật toán sau đây:

**Thuật toán B** (*Nhân các hoán vị ở dạng chu trình*). Thuật toán này đạt được kết quả về bản chất giống hệt như Thuật toán A. Giả sử rằng các phần tử được hoán vị có tên là $x_1, x_2, \dots, x_n$. Ta sử dụng một bảng phụ trợ $T[1], T[2], \dots, T[n]$; khi thuật toán này kết thúc, $x_i$ chuyển thành $x_j$ dưới hoán vị đầu vào khi và chỉ khi $T[i] = j$.

- **B1.** [Khởi tạo.] Đặt $T[k] \leftarrow k$ với $1 \le k \le n$. Đồng thời, chuẩn bị quét đầu vào từ phải sang trái.
- **B2.** [Phần tử kế tiếp.] Kiểm tra phần tử kế tiếp của đầu vào (từ phải sang trái). Nếu đầu vào đã cạn hết, thuật toán kết thúc. Nếu phần tử đó là một dấu "`)`", đặt $Z \leftarrow 0$ và lặp lại bước B2; nếu nó là một dấu "`(`", chuyển sang B4. Ngược lại, phần tử đó là $x_i$ với $i$ nào đó; đi tiếp sang B3.
- **B3.** [Đổi $T[i]$.] Hoán đổi $Z \leftrightarrow T[i]$. Nếu việc này làm cho $T[i] = 0$, đặt $j \leftarrow i$. Quay lại bước B2.
- **B4.** [Đổi $T[j]$.] Đặt $T[j] \leftarrow Z$. (Tại thời điểm này, $j$ là hàng hiển thị một mục "`)`" theo ký hiệu của Bảng 2, tương ứng với dấu ngoặc đóng bắt cặp với dấu ngoặc mở vừa được quét.) Quay lại bước B2. $\blacksquare$

Tất nhiên, sau khi thuật toán này đã được thực hiện xong, chúng ta vẫn phải xuất nội dung của bảng $T$ ra dưới dạng chu trình; việc này được thực hiện dễ dàng bằng một phương pháp "đánh dấu", như chúng ta sẽ thấy ở bên dưới.

<!-- [Vol. 1 | Book Page 174 | PDF Page 190] -->

![Hình 21. Thuật toán B để nhân các hoán vị.](../../assets/vol1/fig_01_03_03_21.png)

Bây giờ chúng ta hãy viết một chương trình `MIX` dựa trên thuật toán mới này. Chúng ta muốn sử dụng cùng các quy tắc nền tảng như trong Chương trình A, với đầu vào và đầu ra có cùng định dạng như trước. Một vấn đề nhỏ nảy sinh; cụ thể là, làm thế nào ta có thể cài đặt Thuật toán B mà không biết trước các phần tử $x_1, x_2, \dots, x_n$ là gì? Ta không biết $n$, và ta cũng không biết liệu phần tử có tên $b$ sẽ là $x_1$, hay $x_2$, v.v. Một cách đơn giản để giải quyết vấn đề này là duy trì một bảng lưu các tên phần tử đã bắt gặp cho đến lúc đó, và tìm kiếm tên hiện tại mỗi lần (xem các dòng 35–44 trong chương trình dưới đây).

**Chương trình B** (*Cùng tác dụng như Chương trình A*). $\text{rX} \equiv Z$; $\text{rI4} \equiv i$; $\text{rI1} \equiv j$; $\text{rI3} = n$, số lượng tên phân biệt đã gặp.

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `MAXWDS` | `EQU` | `1200` | | Độ dài tối đa của đầu vào |
| *02* | `X` | `ORIG` | `*+MAXWDS` | | Bảng các tên |
| *03* | `T` | `ORIG` | `*+MAXWDS` | | Bảng trạng thái phụ trợ |
| *04* | `PERM` | `ORIG` | `*+MAXWDS` | | Hoán vị đầu vào |
| *05* | `ANS` | `EQU` | `PERM` | | Vùng nhớ chứa đáp số |
| *06* | `OUTBUF` | `ORIG` | `*+24` | | Vùng đệm để in |
| *07* | `CARDS` | `EQU` | `16` | | $\Biggl.\Biggr\}$ Giống các dòng 05–22 của Chương trình A |
| $\dots$ | | | | | |
| *24* | | `HLT` | `666` | | Tại thời điểm này, $\text{rI2}$ từ nhớ của |
| *25* | `1H` | `INC2` | `15` | $1$ | $\quad$ đầu vào đang nằm tại `PERM`, $\text{`PERM`} + 1, \dots$ |
| *26* | | `ENT3` | `1` | $1$ | $\quad$ và ta chưa gặp bất kỳ tên nào. |
| *27* | `RIGHT` | `ENTX` | `0` | $A$ | Đặt $Z \leftarrow 0$. |
| *28* | `SCAN` | `DEC2` | `1` | $B$ | *B2. Phần tử kế tiếp.* |
| *29* | | `LDA` | `PERM,2` | $B$ | |
| *30* | | `JAZ` | `CYCLE` | $B$ | Bỏ qua các khoảng trắng. |
| *31* | | `CMPA` | `RPREN` | $C$ | |
| *32* | | `JE` | `RIGHT` | $C$ | Phần tử kế tiếp có phải là "`)`" không? |
| *33* | | `CMPA` | `LPREN` | $D$ | |
| *34* | | `JE` | `LEFT` | $D$ | Nó có phải là "`(`" không? |
| *35* | | `ENT4` | `1,3` | $E$ | Chuẩn bị cho việc tìm kiếm. |
| *36* | | `STA` | `X` | $E$ | Lưu vào đầu bảng. |
| *37* | `2H` | `DEC4` | `1` | $F$ | Tìm kiếm dọc theo bảng tên. |
| *38* | | `CMPA` | `X,4` | $F$ | |
| *39* | | `JNE` | `2B` | $F$ | Lặp lại cho đến khi tìm thấy phần tử khớp. |
| *40* | | `J4P` | `FOUND` | $G$ | Tên này đã xuất hiện trước đó chưa? |
| *41* | | `INC3` | `1` | $H$ | Chưa; tăng kích thước bảng. |
| *42* | | `STA` | `X,3` | $H$ | Chèn tên mới $x_n$. |

<!-- [Vol. 1 | Book Page 175 | PDF Page 191] -->

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *43* | | `ST3` | `T,3` | $H$ | Đặt $T[n] \leftarrow n$, |
| *44* | | `ENT4` | `0,3` | $H$ | $\quad i \leftarrow n$. |
| *45* | `FOUND` | `LDA` | `T,4` | $J$ | *B3. Đổi $T[i]$.* |
| *46* | | `STX` | `T,4` | $J$ | Lưu $Z$. |
| *47* | | `SRC` | `5` | $J$ | Đặt $Z$. |
| *48* | | `JANZ` | `SCAN` | $J$ | |
| *49* | | `ENT1` | `0,4` | $K$ | Nếu $Z$ bằng không, đặt $j \leftarrow i$. |
| *50* | | `JMP` | `SCAN` | $K$ | |
| *51* | `LEFT` | `STX` | `T,1` | $L$ | *B4. Đổi $T[j]$.* |
| *52* | `CYCLE` | `J2P` | `SCAN` | $P$ | Quay lại B2, trừ khi đã hoàn tất. |
| *53* | `*` | | | | |
| *54* | `OUTPUT` | `ENT1` | `ANS` | $1$ | Toàn bộ đầu vào đã được quét xong. |
| *55* | | `J3Z` | `DONE` | $1$ | Hai bảng $x$ và $T$ đang chứa đáp số. |
| *56* | `1H` | `LDAN` | `X,3` | $Q$ | Bây giờ ta dựng ký hiệu chu trình. |
| *57* | | `JAP` | `SKIP` | $Q$ | Tên đã được đánh dấu chưa? |
| *58* | | `CMP3` | `T,3` | $R$ | Có phải là một chu trình đơn không? |
| *59* | | `JE` | `SKIP` | $R$ | |
| *60* | | `MOVE` | `LPREN` | $S$ | Mở một chu trình. |
| *61* | `2H` | `MOVE` | `X,3` | $T$ | |
| *62* | | `STA` | `X,3` | $T$ | Đánh dấu tên đó. |
| *63* | | `LD3` | `T,3` | $T$ | Tìm phần tử kế tiếp của phần tử đang xét. |
| *64* | | `LDAN` | `X,3` | $T$ | |
| *65* | | `JAN` | `2B` | $T$ | Nó đã được đánh dấu sẵn chưa? |
| *66* | | `MOVE` | `RPREN` | $W$ | Rồi, chu trình khép lại. |
| *67* | `SKIP` | `DEC3` | `1` | $Z$ | Chuyển sang tên kế tiếp. |
| *68* | | `J3P` | `1B` | $Z$ | |
| *69* | `*` | | | | |
| *70* | `DONE` | `CMP1` | `=ANS=` | | $\Biggl.\Biggr\}$ Giống các dòng 48–62 của Chương trình A |
| $\dots$ | | | | | |
| *84* | `EQUALS` | `ALF` | `    =` | | |
| *85* | | `END` | `BEGIN` | | $\blacksquare$ |

Các dòng 54–68, dùng để dựng ký hiệu chu trình từ bảng $T$ và bảng tên, tạo thành một thuật toán nhỏ khá đẹp mắt rất đáng để nghiên cứu. Các đại lượng $A, B, \dots, R, S, T, W, Z$ tham gia vào việc tính thời gian chạy của chương trình này tất nhiên là khác với các đại lượng cùng tên trong phần phân tích Chương trình A. Độc giả sẽ thấy việc phân tích các số lần thực thi này là một bài tập thú vị (xem bài tập 10).

Thực tế cho thấy phần lớn thời gian thực thi của Chương trình B sẽ được tiêu tốn vào việc tìm kiếm trong bảng tên — đây chính là đại lượng $F$ trong phần tính thời gian. Hiện có những thuật toán tốt hơn rất nhiều để tìm kiếm và xây dựng từ điển các tên; chúng được gọi là *các thuật toán bảng ký hiệu* (*symbol table algorithms*), và đóng vai trò hết sức quan trọng trong các ứng dụng máy tính. Chương 6 chứa một cuộc thảo luận toàn diện về các thuật toán bảng ký hiệu hiệu quả.

**Hoán vị nghịch đảo.** Nghịch đảo $\pi^-$ của một hoán vị $\pi$ là sự sắp xếp lại nhằm hoàn tác tác động của $\pi$; nếu $i$ chuyển thành $j$ dưới $\pi$, thì $j$ chuyển thành $i$ dưới $\pi^-$. Như vậy tích $\pi\pi^-$ bằng hoán vị đồng nhất, và tích $\pi^-\pi$ cũng vậy.

<!-- [Vol. 1 | Book Page 176 | PDF Page 192] -->

Người ta thường ký hiệu hoán vị nghịch đảo bởi $\pi^{-1}$ thay vì $\pi^-$, nhưng số mũ $1$ là dư thừa (vì cùng lý do mà $x^1 = x$).

Mọi hoán vị đều có một nghịch đảo. Chẳng hạn, nghịch đảo của

$$\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \qquad \text{là} \qquad \begin{pmatrix} c & d & f & b & e & a \\ a & b & c & d & e & f \end{pmatrix} = \begin{pmatrix} a & b & c & d & e & f \\ f & d & a & b & e & c \end{pmatrix}.$$

Bây giờ chúng ta sẽ xem xét một số thuật toán đơn giản để tính nghịch đảo của một hoán vị.

Trong phần còn lại của mục này, ta hãy giả sử rằng chúng ta đang làm việc với các hoán vị của các số $\{1, 2, \dots, n\}$. Nếu $X[1]\,X[2]\,\dots\,X[n]$ là một hoán vị như vậy, có một phương pháp đơn giản để tính nghịch đảo của nó: Đặt $Y[X[k]] \leftarrow k$ với $1 \le k \le n$. Khi đó $Y[1]\,Y[2]\,\dots\,Y[n]$ chính là nghịch đảo mong muốn. Phương pháp này sử dụng $2n$ ô nhớ, cụ thể là $n$ ô cho $X$ và $n$ ô cho $Y$.

Tuy nhiên, để cho vui, chúng ta hãy giả sử rằng $n$ rất lớn và giả sử thêm rằng ta muốn tính nghịch đảo của $X[1]\,X[2]\,\dots\,X[n]$ mà không sử dụng nhiều không gian bộ nhớ phụ thêm. Ta muốn tính nghịch đảo "ngay tại chỗ" ("in place"), sao cho sau khi thuật toán kết thúc thì bản thân mảng $X[1]\,X[2]\,\dots\,X[n]$ sẽ là nghịch đảo của hoán vị ban đầu. Nếu chỉ đơn thuần gán $X[X[k]] \leftarrow k$ với $1 \le k \le n$ thì chắc chắn sẽ thất bại, nhưng bằng cách xét cấu trúc chu trình ta có thể rút ra thuật toán đơn giản sau đây:

**Thuật toán I** (*Nghịch đảo tại chỗ*). Thay thế $X[1]X[2]\dots X[n]$, một hoán vị của $\{1, 2, \dots, n\}$, bởi nghịch đảo của nó. Thuật toán này là của Bing-Chao Huang [*Inf. Proc. Letters* **12** (1981), 237–238].

- **I1.** [Khởi tạo.] Đặt $m \leftarrow n$, $j \leftarrow -1$.
- **I2.** [Phần tử kế tiếp.] Đặt $i \leftarrow X[m]$. Nếu $i < 0$, chuyển sang bước I5 (phần tử này đã được xử lý rồi).
- **I3.** [Nghịch đảo một bước.] (Tại thời điểm này $j < 0$ và $i = X[m]$. Nếu $m$ không phải là phần tử lớn nhất trong chu trình của nó, thì hoán vị ban đầu có $X[-j] = m$.) Đặt $X[m] \leftarrow j$, $j \leftarrow -m$, $m \leftarrow i$, $i \leftarrow X[m]$.
- **I4.** [Kết thúc chu trình?] Nếu $i > 0$, quay lại I3 (chu trình vẫn chưa kết thúc); ngược lại đặt $i \leftarrow j$. (Trong trường hợp thứ hai, hoán vị ban đầu có $X[-j] = m$, và $m$ là phần tử lớn nhất trong chu trình của nó.)
- **I5.** [Lưu giá trị cuối cùng.] Đặt $X[m] \leftarrow -i$. (Ban đầu $X[i]$ bằng $m$.)
- **I6.** [Lặp theo $m$.] Giảm $m$ đi $1$. Nếu $m > 0$, quay lại I2; ngược lại thuật toán kết thúc. $\blacksquare$

Xem Bảng 3 để biết một ví dụ về thuật toán này. Phương pháp này dựa trên việc đảo ngược lần lượt các chu trình của hoán vị, đánh dấu các phần tử đã được đảo ngược bằng cách đổi chúng thành số âm, rồi sau đó khôi phục lại dấu đúng.

Thuật toán I giống với một số phần của Thuật toán A, và nó cực kỳ giống với thuật toán tìm chu trình trong Chương trình B (các dòng 54–68). Do đó nó mang tính điển hình cho một loạt các thuật toán liên quan tới việc sắp xếp lại dữ liệu. Khi chuẩn bị một cài đặt bằng `MIX`, ta nhận thấy thuận tiện nhất là lưu giữ giá trị của $-i$ trong một thanh ghi thay vì bản thân $i$:

<!-- [Vol. 1 | Book Page 177 | PDF Page 193] -->

**Bảng 3**
TÍNH NGHỊCH ĐẢO CỦA $6\,2\,1\,5\,4\,3$ BẰNG THUẬT TOÁN I

$$\begin{array}{r*{15}{r}}
\hline
\text{Sau bước:} & \text{I2} & \text{I3} & \text{I3} & \text{I3} & \text{I5*} & \text{I2} & \text{I3} & \text{I3} & \text{I5} & \text{I2} & \text{I5} & \text{I5} & \text{I3} & \text{I5} & \text{I5} \\
X[1] & 6 & 6 & 6 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & 3 \\
X[2] & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & -4 & 2 & 2 \\
X[3] & 1 & 1 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & 6 & 6 & 6 & 6 \\
X[4] & 5 & 5 & 5 & 5 & 5 & 5 & 5 & -5 & -5 & -5 & 5 & 5 & 5 & 5 & 5 \\
X[5] & 4 & 4 & 4 & 4 & 4 & 4 & -1 & -1 & 4 & 4 & 4 & 4 & 4 & 4 & 4 \\
X[6] & 3 & -1 & -1 & -1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
m & 6 & 3 & 1 & 6 & 6 & 5 & 4 & 5 & 5 & 4 & 4 & 3 & 2 & 2 & 1 \\
j & -1 & -6 & -3 & -1 & -1 & -1 & -5 & -4 & -4 & -4 & -4 & -4 & -2 & -2 & -2 \\
i & 3 & 1 & 6 & -1 & -1 & 4 & 5 & -1 & -4 & -5 & -5 & -6 & -4 & -2 & -3 \\
\hline
\end{array}$$

Hãy đọc các cột từ trái sang phải. Tại điểm `*`, chu trình $(1\,6\,3)$ đã được đảo ngược xong.

**Chương trình I** (*Nghịch đảo tại chỗ*). $\text{rI1} \equiv m$; $\text{rI2} \equiv -i$; $\text{rI3} \equiv j$; và $n = \text{`N`}$, một ký hiệu sẽ được định nghĩa khi chương trình này được hợp dịch như một phần của một thủ tục lớn hơn.

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `INVERT` | `ENT1` | `N` | $1$ | *I1. Khởi tạo.* $m \leftarrow n$. |
| *02* | | `ENT3` | `-1` | $1$ | $j \leftarrow -1$. |
| *03* | `2H` | `LD2N` | `X,1` | $N$ | *I2. Phần tử kế tiếp.* $i \leftarrow X[m]$. |
| *04* | | `J2P` | `5F` | $N$ | Tới I5 nếu $i < 0$. |
| *05* | `3H` | `ST3` | `X,1` | $N$ | *I3. Nghịch đảo một bước.* $X[m] \leftarrow j$. |
| *06* | | `ENN3` | `0,1` | $N$ | $j \leftarrow -m$. |
| *07* | | `ENN1` | `0,2` | $N$ | $m \leftarrow i$. |
| *08* | | `LD2N` | `X,1` | $N$ | $i \leftarrow X[m]$. |
| *09* | `4H` | `J2N` | `3B` | $N$ | *I4. Kết thúc chu trình?* Tới I3 nếu $i > 0$. |
| *10* | | `ENN2` | `0,3` | $C$ | Ngược lại đặt $i \leftarrow j$. |
| *11* | `5H` | `ST2` | `X,1` | $N$ | *I5. Lưu giá trị cuối cùng.* $X[m] \leftarrow -i$. |
| *12* | `6H` | `DEC1` | `1` | $N$ | *I6. Lặp theo $m$.* |
| *13* | | `J1P` | `2B` | $N$ | Tới I2 nếu $m > 0$. $\blacksquare$ |

Thời gian chạy của chương trình này được tính toán dễ dàng theo cách đã trình bày trước đó; mỗi phần tử $X[m]$ ban đầu được đặt thành một giá trị âm ở bước I3 và về sau được đặt thành một giá trị dương ở bước I5. Tổng thời gian bằng $(14N + C + 2)u$, trong đó $N$ là kích thước của mảng và $C$ là tổng số chu trình. Hành vi của $C$ trong một hoán vị ngẫu nhiên được phân tích ở bên dưới.

Hầu như lúc nào cũng có nhiều hơn một thuật toán để thực hiện bất kỳ tác vụ cho trước nào, cho nên ta có thể kỳ vọng rằng sẽ có một cách khác để nghịch đảo một hoán vị. Thuật toán tài tình sau đây là của J. Boothroyd:

**Thuật toán J** (*Nghịch đảo tại chỗ*). Thuật toán này có cùng tác dụng như Thuật toán I nhưng sử dụng một phương pháp khác.

- **J1.** [Đổi dấu tất cả.] Đặt $X[k] \leftarrow -X[k]$, với $1 \le k \le n$. Đồng thời đặt $m \leftarrow n$.
- **J2.** [Khởi tạo $j$.] Đặt $j \leftarrow m$.
- **J3.** [Tìm mục âm.] Đặt $i \leftarrow X[j]$. Nếu $i > 0$, đặt $j \leftarrow i$ và lặp lại bước này.
- **J4.** [Nghịch đảo.] Đặt $X[j] \leftarrow X[-i]$, $X[-i] \leftarrow m$.
- **J5.** [Lặp theo $m$.] Giảm $m$ đi $1$; nếu $m > 0$, quay lại J2. Ngược lại thuật toán kết thúc. $\blacksquare$

<!-- [Vol. 1 | Book Page 178 | PDF Page 194] -->

**Bảng 4**
TÍNH NGHỊCH ĐẢO CỦA $6\,2\,1\,5\,4\,3$ BẰNG THUẬT TOÁN J

$$\begin{array}{r*{13}{r}}
\hline
\text{Sau bước:} & \text{J2} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} \\
X[1] & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & 3 & 3 & 3 & 3 & 3 \\
X[2] & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & 2 & 2 & 2 \\
X[3] & -1 & -1 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 \\
X[4] & -5 & -5 & -5 & -5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 \\
X[5] & -4 & -4 & -4 & -4 & -5 & -5 & 4 & 4 & 4 & 4 & 4 & 4 & 4 \\
X[6] & -3 & -3 & -1 & -1 & -1 & -1 & -1 & -1 & -6 & -6 & -6 & -6 & 1 \\
m & 6 & 6 & 5 & 5 & 4 & 4 & 3 & 3 & 2 & 2 & 1 & 1 & 0 \\
i & & -3 & -3 & -4 & -4 & -5 & -5 & -1 & -1 & -2 & -2 & -6 & -6 \\
j & 6 & 6 & 6 & 5 & 5 & 5 & 5 & 6 & 6 & 2 & 2 & 6 & 6 \\
\hline
\end{array}$$

Xem Bảng 4 để biết một ví dụ về thuật toán của Boothroyd. Một lần nữa, phương pháp này về bản chất vẫn dựa trên cấu trúc chu trình, nhưng lần này việc thuật toán thực sự hoạt động đúng lại ít hiển nhiên hơn! Việc kiểm chứng được dành cho độc giả (xem bài tập 13).

**Chương trình J** (*Tương tự Chương trình I*). $\text{rI1} \equiv m$; $\text{rI2} \equiv j$; $\text{rI3} \equiv -i$.

| Dòng | LOC | OP | ADDRESS | Tần suất | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `INVERT` | `ENN1` | `N` | $1$ | *J1. Đổi dấu tất cả.* |
| *02* | | `ST1` | `X+N+1,1(0:0)` | $N$ | Đặt dấu thành âm. |
| *03* | | `INC1` | `1` | $N$ | |
| *04* | | `J1N` | `*-2` | $N$ | Còn nữa không? |
| *05* | | `ENT1` | `N` | $1$ | $m \leftarrow n$. |
| *06* | `2H` | `ENN3` | `0,1` | $N$ | *J2. Khởi tạo $j$.* $i \leftarrow m$. |
| *07* | | `ENN2` | `0,3` | $A$ | $j \leftarrow i$. |
| *08* | | `LD3N` | `X,2` | $A$ | *J3. Tìm mục âm.* |
| *09* | | `J3N` | `*-2` | $A$ | $i > 0$? |
| *10* | | `LDA` | `X,3` | $N$ | *J4. Nghịch đảo.* |
| *11* | | `STA` | `X,2` | $N$ | $X[j] \leftarrow X[-i]$. |
| *12* | | `ST1` | `X,3` | $N$ | $X[-i] \leftarrow m$. |
| *13* | | `DEC1` | `1` | $N$ | *J5. Lặp theo $m$.* |
| *14* | | `J1P` | `2B` | $N$ | Tới J2 nếu $m > 0$. $\blacksquare$ |

Để xác định xem chương trình này chạy nhanh đến đâu, ta cần biết đại lượng $A$; đại lượng này thú vị và mang tính gợi mở đến mức nó đã được để lại làm một bài tập (xem bài tập 14).

Mặc dù Thuật toán J khéo léo một cách đáng kinh ngạc, việc phân tích cho thấy Thuật toán I rõ ràng ưu việt hơn. Thực tế, thời gian chạy trung bình của Thuật toán J hóa ra về cơ bản tỷ lệ với $n \ln n$, trong khi thời gian chạy trung bình của Thuật toán I về cơ bản chỉ tỷ lệ với $n$. Có lẽ một ngày nào đó sẽ có người tìm ra công dụng cho Thuật toán J (hoặc một biến thể liên quan nào đó); nó quá đẹp để bị lãng quên hoàn toàn.

**Một tương ứng khác thường.** Chúng ta đã nhận xét rằng ký hiệu chu trình cho một hoán vị không phải là duy nhất; hoán vị sáu phần tử $(1\,6\,3)(4\,5)$ có thể được viết thành $(5\,4)(3\,1\,6)$, v.v. Sẽ rất hữu ích nếu ta xét một *dạng chính tắc* (*canonical form*) cho ký hiệu chu trình; dạng chính tắc này *là* duy nhất. Để thu được dạng chính tắc, ta tiến hành như sau:

a) Viết tường minh tất cả các chu trình đơn.

<!-- [Vol. 1 | Book Page 179 | PDF Page 195] -->

b) Bên trong mỗi chu trình, đặt số nhỏ nhất lên đầu tiên.

c) Sắp xếp các chu trình theo thứ tự *giảm dần* của số đầu tiên trong chu trình.

Chẳng hạn, bắt đầu với $(3\,1\,6)(5\,4)$ ta sẽ thu được

$$\text{(a): } (3\,1\,6)\,(5\,4)\,(2); \quad \text{(b): } (1\,6\,3)\,(4\,5)\,(2); \quad \text{(c): } (4\,5)\,(2)\,(1\,6\,3). \tag{20}$$

Tính chất quan trọng của dạng chính tắc này là các dấu ngoặc đơn có thể được lược bỏ đi mà vẫn khôi phục lại được một cách duy nhất. Như vậy chỉ có duy nhất một cách chèn các dấu ngoặc đơn vào "$4\,5\,2\,1\,6\,3$" để thu được một dạng chu trình chính tắc: Ta phải chèn một dấu ngoặc mở ngay trước mỗi *cực tiểu từ trái sang phải* (*left-to-right minimum*, tức là ngay trước mỗi phần tử mà đứng trước nó không có phần tử nào nhỏ hơn nó).

Việc chèn và gỡ bỏ các dấu ngoặc đơn như vậy mang lại cho chúng ta một tương ứng một-một khác thường giữa tập hợp tất cả các hoán vị được biểu diễn ở dạng chu trình và tập hợp tất cả các hoán vị được biểu diễn ở dạng tuyến tính. Chẳng hạn, hoán vị $6\,2\,1\,5\,4\,3$ ở dạng chu trình chính tắc là $(4\,5)\,(2)\,(1\,6\,3)$; bỏ dấu ngoặc đơn đi ta được $4\,5\,2\,1\,6\,3$, mà viết ở dạng chu trình là $(2\,5\,6\,3)\,(1\,4)$; bỏ dấu ngoặc đơn đi ta được $2\,5\,6\,3\,1\,4$, mà viết ở dạng chu trình là $(3\,6\,4)\,(1\,2\,5)$; v.v.

Phép tương ứng này có vô số ứng dụng trong việc nghiên cứu các hoán vị thuộc nhiều kiểu khác nhau. Chẳng hạn, chúng ta hãy đặt câu hỏi "Trung bình một hoán vị của $n$ phần tử có bao nhiêu chu trình?" Để trả lời câu hỏi này, ta xét tập hợp tất cả $n!$ hoán vị được biểu diễn ở dạng chính tắc, rồi bỏ các dấu ngoặc đơn đi; ta còn lại tập hợp tất cả $n!$ hoán vị theo một thứ tự nào đó. Câu hỏi ban đầu của chúng ta do vậy tương đương với câu hỏi, "Trung bình một hoán vị của $n$ phần tử có bao nhiêu cực tiểu từ trái sang phải?" Chúng ta đã trả lời câu hỏi thứ hai này ở Mục 1.2.10; đây chính là đại lượng $(A + 1)$ trong phần phân tích Thuật toán 1.2.10M, mà đối với nó ta đã tìm được các số liệu thống kê

$$\min 1, \quad \text{ave } H_n, \quad \max n, \quad \text{dev } \sqrt{H_n - H_n^{(2)}}. \tag{21}$$

(Thực ra, ở đó chúng ta đã thảo luận số lượng trung bình các cực đại từ phải sang trái, nhưng điều đó hiển nhiên giống hệt với số lượng các cực tiểu từ trái sang phải.) Hơn nữa, về bản chất chúng ta đã chứng minh rằng một hoán vị của $n$ đối tượng có $k$ cực tiểu từ trái sang phải với xác suất $\left[\begin{matrix} n \\ k \end{matrix}\right]/n!$; do đó *một hoán vị của $n$ đối tượng có $k$ chu trình với xác suất $\left[\begin{matrix} n \\ k \end{matrix}\right]/n!$.*

Chúng ta cũng có thể hỏi về khoảng cách trung bình *giữa* các cực tiểu từ trái sang phải, điều này trở nên tương đương với độ dài trung bình của một chu trình. Theo $(21)$, *tổng* số chu trình trong tất cả $n!$ hoán vị là $n!\,H_n$, bởi vì nó bằng $n!$ nhân với số lượng chu trình *trung bình*. Nếu ta chọn ngẫu nhiên một trong các chu trình này, thì độ dài trung bình của nó là bao nhiêu?

Hãy tưởng tượng tất cả $n!$ hoán vị của $\{1, 2, \dots, n\}$ được viết xuống dưới dạng ký hiệu chu trình; có bao nhiêu chu trình độ dài ba (3-cycles) hiện diện ở đó? Để trả lời câu hỏi này, ta hãy xét xem một chu trình độ dài ba cụ thể $(x\,y\,z)$ xuất hiện bao nhiêu lần: Nó hiển nhiên xuất hiện trong đúng $(n - 3)!$ hoán vị, bởi vì đây là số cách hoán vị $n - 3$ phần tử còn lại. Mà số lượng các chu trình độ dài ba $(x\,y\,z)$ khác nhau có thể có là $n(n - 1)(n - 2)/3$, bởi vì có $n$ cách chọn cho $x$, $(n - 1)$ cách chọn cho $y$, $(n - 2)$ cách chọn cho $z$, và trong số $n(n - 1)(n - 2)$ cách chọn này mỗi chu trình độ dài ba khác nhau

<!-- [Vol. 1 | Book Page 180 | PDF Page 196] -->

đã xuất hiện dưới ba dạng $(x\,y\,z)$, $(y\,z\,x)$, $(z\,x\,y)$. Do đó tổng số chu trình độ dài ba trong tất cả $n!$ hoán vị là $n(n - 1)(n - 2)/3$ nhân với $(n - 3)!$, tức là $n!/3$. Một cách tương tự, tổng số chu trình độ dài $m$ ($m$-cycles) là $n!/m$, với $1 \le m \le n$. (Điều này cung cấp thêm một phép chứng minh đơn giản nữa cho sự kiện tổng số chu trình là $n!\,H_n$; suy ra số chu trình trung bình trong một hoán vị ngẫu nhiên là $H_n$, như ta đã biết.) Bài tập 17 chỉ ra rằng độ dài trung bình của một chu trình được chọn ngẫu nhiên là $n/H_n$, nếu ta coi tất cả $n!\,H_n$ *chu trình* đều có xác suất được chọn như nhau; nhưng nếu ta chọn ngẫu nhiên một *phần tử* trong một hoán vị ngẫu nhiên, thì độ dài trung bình của chu trình chứa phần tử đó lại lớn hơn $n/H_n$ một chút.

Để hoàn tất việc phân tích Thuật toán A và B, chúng ta muốn biết số lượng trung bình các *chu trình đơn* trong một hoán vị ngẫu nhiên. Đây là một bài toán thú vị. Giả sử ta viết ra tất cả $n!$ hoán vị, liệt kê trước hết những hoán vị không có chu trình đơn nào, sau đó đến những hoán vị có đúng một chu trình đơn, v.v.; chẳng hạn, nếu $n = 4$,

$$\begin{array}{r@{\quad}l}
\text{không có phần tử bất động:} & 2143 \ \ 2341 \ \ 2413 \ \ 3142 \ \ 3412 \ \ 3421 \ \ 4123 \ \ 4312 \ \ 4321 \\
\text{một phần tử bất động:} & \underline{\overline{1}}342 \ \ \underline{\overline{1}}423 \ \ 3\underline{\overline{2}}41 \ \ 4\underline{\overline{2}}13 \ \ 24\underline{\overline{3}}1 \ \ 41\underline{\overline{3}}2 \ \ 231\underline{\overline{4}} \ \ 312\underline{\overline{4}} \\
\text{hai phần tử bất động:} & \underline{\overline{12}}43 \ \ \underline{\overline{1}}4\underline{\overline{3}}2 \ \ \underline{\overline{1}}32\underline{\overline{4}} \ \ 4\underline{\overline{23}}1 \ \ 3\underline{\overline{2}}1\underline{\overline{4}} \ \ 21\underline{\overline{34}} \\
\text{ba phần tử bất động:} & \\
\text{bốn phần tử bất động:} & \underline{\overline{1234}}
\end{array}$$

(Các chu trình đơn, tức là các phần tử giữ nguyên bất động dưới phép hoán vị, đã được đánh dấu đặc biệt trong danh sách này.) Các hoán vị không có phần tử bất động nào được gọi là *các mất thứ tự* (*derangements*); số lượng các mất thứ tự chính là số cách bỏ $n$ lá thư vào $n$ phong bì sao cho tất cả các lá thư đều bị bỏ nhầm phong bì.

Gọi $P_{nk}$ là số hoán vị của $n$ đối tượng có đúng $k$ phần tử bất động, chẳng hạn như,

$$P_{40} = 9, \quad P_{41} = 8, \quad P_{42} = 6, \quad P_{43} = 0, \quad P_{44} = 1.$$

Việc xem xét danh sách ở trên làm lộ rõ mối liên hệ chính yếu giữa các con số này: Ta có thể thu được tất cả các hoán vị có $k$ phần tử bất động bằng cách trước hết chọn ra $k$ phần tử sẽ được giữ bất động (việc này có thể làm theo $\binom{n}{k}$ cách) và sau đó hoán vị $n - k$ phần tử còn lại theo tất cả $P_{(n-k)0}$ cách sao cho không còn phần tử nào khác bị giữ bất động thêm nữa. Suy ra

$$P_{nk} = \binom{n}{k} P_{(n-k)0}. \tag{22}$$

Ta cũng có quy tắc "cái toàn thể bằng tổng các bộ phận của nó":

$$n! = P_{nn} + P_{n(n-1)} + P_{n(n-2)} + P_{n(n-3)} + \cdots. \tag{23}$$

Kết hợp các phương trình $(22)$ và $(23)$ rồi viết lại kết quả một chút, ta tìm được

$$n! = \frac{P_{00}}{0!} + n\frac{P_{10}}{1!} + n(n-1)\frac{P_{20}}{2!} + n(n-1)(n-2)\frac{P_{30}}{3!} + \cdots, \tag{24}$$

một phương trình phải đúng với mọi số nguyên dương $n$. Phương trình này đã từng xuất hiện trước mặt chúng ta rồi — nó xuất hiện ở Mục 1.2.5 gắn liền với

<!-- [Vol. 1 | Book Page 181 | PDF Page 197] -->

nỗ lực của Stirling nhằm tổng quát hóa hàm giai thừa — và chúng ta đã tìm thấy một cách suy dẫn đơn giản cho các hệ số của nó ở Mục 1.2.6 (Ví dụ 5). Ta kết luận rằng

$$\frac{P_{m0}}{m!} = 1 - \frac{1}{1!} + \frac{1}{2!} - \cdots + (-1)^m \frac{1}{m!}. \tag{25}$$

Bây giờ gọi $p_{nk}$ là xác suất để một hoán vị của $n$ đối tượng có đúng $k$ chu trình đơn. Vì $p_{nk} = P_{nk}/n!$, từ các phương trình $(22)$ và $(25)$ ta có

$$p_{nk} = \frac{1}{k!}\left(1 - \frac{1}{1!} + \frac{1}{2!} - \cdots + (-1)^{n-k}\frac{1}{(n-k)!}\right). \tag{26}$$

Hàm sinh $G_n(z) = p_{n0} + p_{n1}z + p_{n2}z^2 + \cdots$ do đó bằng

$$G_n(z) = 1 + \frac{1}{1!}(z - 1) + \cdots + \frac{1}{n!}(z - 1)^n = \sum_{0 \le j \le n} \frac{1}{j!}(z - 1)^j. \tag{27}$$

Từ công thức này suy ra $G_n'(z) = G_{n-1}(z)$, và bằng các phương pháp của Mục 1.2.10 ta thu được các số liệu thống kê sau đây về số lượng các chu trình đơn:

$$(\min 0, \quad \text{ave } 1, \quad \max n, \quad \text{dev } 1), \qquad \text{nếu } n \ge 2. \tag{28}$$

Một cách trực tiếp hơn đôi chút để đếm số lượng các hoán vị không có chu trình đơn nào được suy ra từ *nguyên lý bù trừ* (*principle of inclusion and exclusion*), vốn là một phương pháp quan trọng cho nhiều bài toán đếm. Nguyên lý bù trừ tổng quát có thể được phát biểu như sau: Chúng ta được cho $N$ phần tử, và $M$ tập hợp con, $S_1, S_2, \dots, S_M$, của các phần tử này; và mục tiêu của chúng ta là đếm xem có bao nhiêu phần tử không nằm trong bất kỳ tập hợp con nào. Ký hiệu $|S|$ là số lượng phần tử trong một tập hợp $S$; khi đó số lượng đối tượng mong muốn không thuộc bất kỳ tập hợp $S_j$ nào là

$$N - \sum_{1 \le j \le M} |S_j| + \sum_{1 \le j < k \le M} |S_j \cap S_k| - \sum_{1 \le i < j < k \le M} |S_i \cap S_j \cap S_k| + \cdots + (-1)^M |S_1 \cap \cdots \cap S_M|. \tag{29}$$

(Như vậy trước hết ta lấy tổng số phần tử $N$ trừ đi số phần tử trong $S_1, \dots, S_M$; nhưng việc này lại ước lượng thấp hơn tổng số mong muốn. Vì thế ta cộng bù lại số phần tử chung của các cặp tập hợp, $S_j \cap S_k$, cho mỗi cặp $S_j$ và $S_k$; tuy nhiên, việc này lại dẫn đến ước lượng cao hơn thực tế. Do đó ta lại trừ đi số phần tử chung của các bộ ba tập hợp, v.v.) Có một số cách để chứng minh công thức này, và xin mời độc giả tự khám phá ra một trong những cách đó. (Xem bài tập 25.)

Để đếm số lượng các hoán vị trên $n$ phần tử không có chu trình đơn nào, ta xét $N = n!$ hoán vị và gọi $S_j$ là tập hợp các hoán vị mà trong đó phần tử $j$ tạo thành một chu trình đơn. Nếu $1 \le j_1 < j_2 < \cdots < j_k \le n$, số phần tử trong $S_{j_1} \cap S_{j_2} \cap \cdots \cap S_{j_k}$ chính là số hoán vị mà trong đó $j_1, \dots, j_k$ đều là các chu trình đơn, và con số này hiển nhiên bằng $(n - k)!$. Do đó công thức $(29)$ trở thành

$$n! - \binom{n}{1}(n - 1)! + \binom{n}{2}(n - 2)! - \binom{n}{3}(n - 3)! + \cdots + (-1)^n\binom{n}{n}0!,$$

hoàn toàn khớp với $(25)$.

<!-- [Vol. 1 | Book Page 182 | PDF Page 198] -->

Nguyên lý bù trừ là của A. De Moivre [xem cuốn *Doctrine of Chances* của ông (London: 1718), 61–63; ấn bản lần thứ 3 (1756, được Chelsea tái bản, 1957), 110–112], nhưng tầm quan trọng của nó đã không được đánh giá đúng mức một cách rộng rãi cho đến khi nó được phổ biến và phát triển xa hơn bởi W. A. Whitworth trong cuốn sách nổi tiếng *Choice and Chance* (Cambridge: 1867).

Các tính chất tổ hợp của hoán vị sẽ được khám phá sâu hơn ở Mục 5.1.

### BÀI TẬP

1. $[02]$ Xét phép biến đổi trên $\{0, 1, 2, 3, 4, 5, 6\}$ thay thế $x$ bởi $2x \bmod 7$. Hãy chỉ ra rằng phép biến đổi này là một hoán vị, và viết nó dưới dạng chu trình.

2. $[10]$ Nội dung trong mục đã chỉ ra cách chúng ta có thể gán $(a, b, c, d, e, f) \leftarrow (c, d, f, b, e, a)$ bằng cách sử dụng một chuỗi các phép gán thay thế ($x \leftarrow y$) và một biến phụ trợ $t$. Hãy chỉ ra cách thực hiện công việc đó bằng cách sử dụng một chuỗi các phép *hoán đổi* ($x \leftrightarrow y$) mà không dùng biến phụ trợ nào.

3. $[03]$ Tính tích $\begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix} \times \begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix}$, và biểu diễn đáp số theo ký hiệu hai dòng. (Hãy so sánh với phương trình $(4)$.)

4. $[10]$ Biểu diễn $(a\,b\,d)(e\,f)(a\,c\,f)(b\,d)$ thành một tích của các chu trình rời nhau.

5. ► $[M10]$ Phương trình $(3)$ cho thấy một số cách tương đương để biểu diễn cùng một hoán vị dưới dạng chu trình. Có bao nhiêu cách khác nhau để viết hoán vị đó, nếu tất cả các chu trình đơn đều bị lược bỏ?

6. $[M23]$ Những thay đổi nào sẽ diễn ra đối với công thức tính thời gian chạy của Chương trình A nếu ta gỡ bỏ giả thiết rằng tất cả các từ nhớ trống đều nằm ở tận cùng bên phải?

7. $[10]$ Nếu Chương trình A được cung cấp đầu vào $(6)$, thì các đại lượng $X$, $Y$, $M$, $N$, $U$, và $V$ của $(19)$ bằng bao nhiêu? Thời gian đòi hỏi bởi Chương trình A (không tính phần nhập-xuất dữ liệu) là bao nhiêu?

8. ► $[23]$ Liệu có khả thi không nếu sửa đổi Thuật toán B để đi từ trái sang phải thay vì từ phải sang trái xuyên suốt đầu vào?

9. $[10]$ Cả hai Chương trình A và B đều nhận cùng một đầu vào và đưa ra đáp số về cơ bản có cùng dạng. Kết quả đầu ra có *giống hệt* nhau một cách chính xác dưới cả hai chương trình hay không?

10. ► $[M28]$ Hãy khảo sát các đặc trưng thời gian của Chương trình B, cụ thể là các đại lượng $A, B, \dots, Z$ được chỉ ra ở đó; hãy biểu diễn tổng thời gian theo các đại lượng $X$, $Y$, $M$, $N$, $U$, $V$ được định nghĩa trong $(19)$, và theo $F$. Hãy so sánh tổng thời gian của Chương trình B với tổng thời gian của Chương trình A trên đầu vào $(6)$ đã tính ở bài tập 7.

11. $[15]$ Tìm một quy tắc đơn giản để viết $\pi^{-1}$ ở dạng chu trình, nếu hoán vị $\pi$ được cho ở dạng chu trình.

12. $[M27]$ (*Chuyển vị một ma trận chữ nhật.*) Giả sử một ma trận $m \times n$ là $(a_{ij})$, với $m \ne n$, được lưu trữ trong bộ nhớ theo kiểu giống như ở bài tập 1.3.2–10, sao cho giá trị của $a_{ij}$ xuất hiện tại ô nhớ $L + n(i - 1) + (j - 1)$, trong đó $L$ là vị trí ô nhớ của $a_{11}$. Bài toán đặt ra là tìm một cách *chuyển vị* (*transpose*) ma trận này, thu được một ma trận $n \times m$ là $(b_{ij})$, trong đó $b_{ij} = a_{ji}$ được lưu trữ tại ô nhớ $L + m(i - 1) + (j - 1)$. Như vậy ma trận cần được chuyển vị "ngay trên chính nó". (a) Chứng minh rằng phép biến đổi chuyển vị di chuyển giá trị xuất hiện ở ô nhớ $L + x$ sang ô nhớ $L + (mx \bmod N)$, với mọi $x$ trong phạm vi $0 \le x < N = mn - 1$. (b) Thảo luận các phương pháp để thực hiện phép chuyển vị này bằng máy tính.

13. ► $[M24]$ Chứng minh rằng Thuật toán J là đúng đắn.

14. ► $[M34]$ Tìm giá trị trung bình của đại lượng $A$ trong phần phân tích thời gian của Thuật toán J.

15. $[M12]$ Có tồn tại một hoán vị nào biểu diễn chính xác cùng một phép biến đổi ở cả dạng chu trình chính tắc không có dấu ngoặc lẫn ở dạng tuyến tính hay không?

<!-- [Vol. 1 | Book Page 183 | PDF Page 199] -->

16. $[M15]$ Bắt đầu với hoán vị $1324$ trong ký hiệu tuyến tính; chuyển đổi nó sang dạng chu trình chính tắc rồi bỏ các dấu ngoặc đơn đi; lặp lại quá trình này cho đến khi quay trở về hoán vị ban đầu. Những hoán vị nào xuất hiện trong suốt quá trình này?

17. $[M24]$ (a) Nội dung trong mục đã chỉ ra rằng có tổng cộng $n!\,H_n$ chu trình trong tất cả các hoán vị trên $n$ phần tử. Nếu các chu trình này (bao gồm cả các chu trình đơn) được viết riêng lẻ lên $n!\,H_n$ mảnh giấy, và nếu ta chọn ngẫu nhiên một trong các mảnh giấy đó, thì độ dài trung bình của chu trình được chọn ra là bao nhiêu? (b) Nếu ta viết $n!$ hoán vị lên $n!$ mảnh giấy, rồi chọn ngẫu nhiên một con số $k$ đồng thời chọn ngẫu nhiên một trong các mảnh giấy đó, thì xác suất để chu trình chứa phần tử $k$ là một chu trình độ dài $m$ bằng bao nhiêu? Độ dài trung bình của chu trình chứa $k$ là bao nhiêu?

18. ► $[M27]$ Đại lượng $p_{nkm}$, xác suất để một hoán vị của $n$ đối tượng có đúng $k$ chu trình độ dài $m$, bằng bao nhiêu? Hàm sinh tương ứng $G_{nm}(z)$ là gì? Số lượng trung bình các chu trình độ dài $m$ và độ lệch chuẩn bằng bao nhiêu? (Trong bài chỉ mới xét trường hợp $m = 1$.)

19. $[HM21]$ Chứng minh rằng, theo ký hiệu của phương trình $(25)$, số lượng $P_{n0}$ các mất thứ tự *bằng chính xác* $n!/e$ *được làm tròn tới số nguyên gần nhất*, với mọi $n \ge 1$.

20. $[M20]$ Giả sử tất cả các chu trình đơn đều được viết ra tường minh, có bao nhiêu cách khác nhau để viết ký hiệu chu trình của một hoán vị có $\alpha_1$ chu trình độ dài một, $\alpha_2$ chu trình độ dài hai, $\dots$? (Xem bài tập 5.)

21. $[M22]$ Xác suất $P(n; \alpha_1, \alpha_2, \dots)$ để một hoán vị của $n$ đối tượng có đúng $\alpha_1$ chu trình độ dài một, $\alpha_2$ chu trình độ dài hai, v.v. là bao nhiêu?

22. ► $[HM34]$ (Cách tiếp cận sau đây, của L. Shepp và S. P. Lloyd, mang lại một phương pháp thuận tiện và mạnh mẽ để giải các bài toán liên quan tới cấu trúc chu trình của các hoán vị ngẫu nhiên.) Thay vì coi số lượng đối tượng $n$ là cố định còn hoán vị là biến thiên, ta hãy giả sử rằng ta chọn độc lập các đại lượng $\alpha_1, \alpha_2, \alpha_3 \dots$ xuất hiện trong bài tập 20 và 21 theo một phân phối xác suất nào đó. Gọi $w$ là một số thực bất kỳ nằm giữa $0$ và $1$.
    - **a)** Giả sử rằng ta chọn các biến ngẫu nhiên $\alpha_1, \alpha_2, \alpha_3, \dots$ theo quy tắc "xác suất để $\alpha_m = k$ bằng $f(w, m, k)$," với một hàm $f(w, m, k)$ nào đó. Hãy xác định giá trị của $f(w, m, k)$ sao cho hai điều kiện sau đây thỏa mãn: (i) $\sum_{k \ge 0} f(w, m, k) = 1$, với $0 < w < 1$ và $m \ge 1$; (ii) xác suất để $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots = n$ *và* $\alpha_1 = k_1$, $\alpha_2 = k_2$, $\alpha_3 = k_3$, $\dots$ bằng $(1 - w)w^n P(n; k_1, k_2, k_3, \dots)$, trong đó $P(n : k_1, k_2, k_3, \dots)$ được định nghĩa ở bài tập 21.
    - **b)** Một hoán vị có cấu trúc chu trình là $\alpha_1, \alpha_2, \alpha_3, \dots$ hiển nhiên hoán vị đúng $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots$ đối tượng. Hãy chứng minh rằng nếu các $\alpha$ được chọn ngẫu nhiên theo phân phối xác suất ở phần (a), thì xác suất để $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots = n$ bằng $(1 - w)w^n$; còn xác suất để $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots$ bằng *vô cùng* là bằng không.
    - **c)** Gọi $\phi(\alpha_1, \alpha_2, \dots)$ là một hàm bất kỳ của vô hạn các số $\alpha_1, \alpha_2, \dots$. Hãy chứng minh rằng nếu các $\alpha$ được chọn theo phân phối xác suất ở phần (a), thì giá trị trung bình của $\phi$ bằng $(1 - w)\sum_{n \ge 0} w^n \phi_n$; ở đây $\phi_n$ biểu thị giá trị trung bình của $\phi$ tính trên tất cả các hoán vị của $n$ đối tượng, trong đó biến $\alpha_j$ biểu diễn số lượng chu trình độ dài $j$ của một hoán vị. [Chẳng hạn, nếu $\phi(\alpha_1, \alpha_2, \dots) = \alpha_1$, giá trị của $\phi_n$ là số lượng trung bình các chu trình đơn trong một hoán vị ngẫu nhiên của $n$ đối tượng; chúng ta đã chỉ ra ở $(28)$ rằng $\phi_n = 1$ với mọi $n$.]
    - **d)** Sử dụng phương pháp này để tìm số lượng trung bình các chu trình có độ dài *chẵn* trong một hoán vị ngẫu nhiên của $n$ đối tượng.
    - **e)** Sử dụng phương pháp này để giải bài tập 18.

<!-- [Vol. 1 | Book Page 184 | PDF Page 200] -->

23. $[HM42]$ (Golomb, Shepp, Lloyd.) Nếu $l_n$ biểu thị độ dài trung bình của chu trình *dài nhất* trong một hoán vị của $n$ đối tượng, hãy chứng minh rằng $l_n \approx \lambda n + \frac{1}{2}\lambda$, trong đó $\lambda \approx 0.62433$ là một hằng số. Thậm chí hãy chứng minh rằng $\lim_{n \rightarrow \infty} (l_n - \lambda n - \frac{1}{2}\lambda) = 0$.

24. $[M41]$ Tìm phương sai của đại lượng $A$ tham gia vào phần tính thời gian chạy của Thuật toán J. (Xem bài tập 14.)

25. $[M22]$ Chứng minh phương trình $(29)$.

26. ► $[M24]$ Mở rộng nguyên lý bù trừ để thu được một công thức tính số lượng phần tử thuộc đúng $r$ tập hợp con trong số các tập hợp con $S_1, S_2, \dots, S_M$. (Trong bài chỉ mới xét trường hợp $r = 0$.)

27. $[M20]$ Sử dụng nguyên lý bù trừ để đếm số lượng các số nguyên $n$ nằm trong phạm vi $0 \le n < am_1 m_2 \dots m_t$ không chia hết cho bất kỳ số nào trong $m_1, m_2, \dots, m_t$. Ở đây $m_1, m_2, \dots, m_t$, và $a$ là các số nguyên dương, với $m_j \perp m_k$ khi $j \ne k$.

28. $[M21]$ (I. Kaplansky.) Nếu "hoán vị Josephus" được định nghĩa trong bài tập 1.3.2–22 được biểu diễn ở dạng chu trình, ta thu được $(1\,5\,3\,6\,8\,2\,4)(7)$ khi $n = 8$ và $m = 4$. Hãy chứng minh rằng hoán vị này trong trường hợp tổng quát là tích $(n \ n{-}1 \ \dots \ 2 \ 1)^{m-1} \times (n \ n{-}1 \ \dots \ 2)^{m-1} \dots (n \ n{-}1)^{m-1}$.

29. $[M25]$ Chứng minh rằng dạng chu trình của hoán vị Josephus khi $m = 2$ có thể thu được bằng cách trước hết biểu diễn hoán vị "nhân đôi" của $\{1, 2, \dots, 2n\}$, vốn biến $j$ thành $(2j) \bmod (2n + 1)$, ở dạng chu trình, sau đó đảo ngược trái-phải và xóa bỏ tất cả các số lớn hơn $n$. Chẳng hạn, khi $n = 11$ hoán vị nhân đôi là $(1\,2\,4\,8\,16\,9\,18\,13\,3\,6\,12)(5\,10\,20\,17\,11\,22\,21\,19\,15\,7\,14)$ và hoán vị Josephus là $(7\,11\,10\,5)(6\,3\,9\,8\,4\,2\,1)$.

30. $[M24]$ Sử dụng bài tập 29 để chứng minh rằng các phần tử bất động của hoán vị Josephus khi $m = 2$ chính xác là các số $(2^{d-1} - 1)(2n + 1)/(2^d - 1)$ với mọi số nguyên dương $d$ sao cho biểu thức này nhận giá trị nguyên.

31. $[HM33]$ Tổng quát hóa bài tập 29 và 30, hãy chứng minh rằng người thứ $k$ bị hành quyết, với $m$ và $n$ tổng quát, nằm ở vị trí $x$, trong đó $x$ có thể được tính như sau: Đặt $x \leftarrow km$, sau đó lặp đi lặp lại việc gán $x \leftarrow \lfloor(m(x - n) - 1)/(m - 1)\rfloor$ cho đến khi $x \le n$. Hệ quả là số lượng trung bình các phần tử bất động, với $1 \le n \le N$ và $m$ cố định khi $N \rightarrow \infty$, tiến tới $\sum_{k \ge 1} (m - 1)^k / (m^{k+1} - (m - 1))^k$. [Vì giá trị này nằm giữa $(m - 1)/m$ và $1$, các hoán vị Josephus có ít phần tử bất động hơn đôi chút so với các hoán vị ngẫu nhiên.]

32. $[M25]$ (a) Chứng minh rằng mọi hoán vị $\pi = \pi_1 \pi_2 \dots \pi_{2m+1}$ có dạng

$$\pi = (2\ 3)^{e_2}(4\ 5)^{e_4}\dots(2m\ 2m{+}1)^{e_{2m}}(1\ 2)^{e_1}(3\ 4)^{e_3}\dots(2m{-}1\ 2m)^{e_{2m-1}},$$

trong đó mỗi $e_k$ bằng $0$ hoặc $1$, đều thỏa mãn $|\pi_k - k| \le 2$ với $1 \le k \le 2m + 1$.

(b) Cho trước một hoán vị $\rho$ bất kỳ của $\{1, 2, \dots, n\}$, hãy dựng một hoán vị $\pi$ có dạng đã nêu sao cho $\rho\pi$ là một chu trình duy nhất. Như vậy mọi hoán vị đều nằm "gần" một chu trình.

33. $[M33]$ Nếu $m = 2^{2^l}$ và $n = 2^{2l+1}$, hãy chỉ ra cách dựng các dãy hoán vị $(\alpha_{j1}, \alpha_{j2}, \dots, \alpha_{jn}; \beta_{j1}, \beta_{j2}, \dots, \beta_{jn})$ với $0 \le j < m$ có tính chất "trực giao" sau đây:

$$\alpha_{i1}\beta_{j1}\alpha_{i2}\beta_{j2}\dots\alpha_{in}\beta_{jn} = \begin{cases} (1\,2\,3\,4\,5), & \text{nếu } i = j; \\ (), & \text{nếu } i \ne j. \end{cases}$$

Mỗi $\alpha_{jk}$ và $\beta_{jk}$ phải là một hoán vị của $\{1, 2, 3, 4, 5\}$.

34. ► $[M25]$ (*Chuyển vị các khối dữ liệu.*) Một trong những phép hoán vị thường gặp nhất cần dùng trong thực tế là việc đổi từ $\alpha\beta$ sang $\beta\alpha$, trong đó $\alpha$ và $\beta$ là các chuỗi con của một mảng.

<!-- [Vol. 1 | Book Page 185 | PDF Page 201] -->

Nói cách khác, nếu $x_0 x_1 \dots x_{m-1} = \alpha$ và $x_m x_{m+1} \dots x_{m+n-1} = \beta$, ta muốn đổi mảng $x_0 x_1 \dots x_{m+n-1} = \alpha\beta$ thành mảng $x_m x_{m+1} \dots x_{m+n-1} x_0 x_1 \dots x_{m-1} = \beta\alpha$; đây chính là phép hoán vị trên $\{0, 1, \dots, m + n - 1\}$ biến $k$ thành $(k + m) \bmod (m + n)$. Hãy chỉ ra rằng mọi phép hoán vị "dịch vòng" ("cyclic-shift") như vậy đều có một cấu trúc chu trình đơn giản, và khai thác cấu trúc đó để thiết kế một thuật toán đơn giản cho việc sắp xếp lại như mong muốn.

35. $[M30]$ Tiếp nối bài tập trước, gọi $x_0 x_1 \dots x_{l+m+n-1} = \alpha\beta\gamma$ trong đó $\alpha$, $\beta$, và $\gamma$ là các chuỗi có độ dài tương ứng là $l$, $m$, và $n$, và giả sử rằng ta muốn đổi $\alpha\beta\gamma$ thành $\gamma\beta\alpha$. Hãy chỉ ra rằng phép hoán vị tương ứng có một cấu trúc chu trình thuận tiện dẫn tới một thuật toán hiệu quả. [Bài tập 34 đã xét trường hợp đặc biệt $m = 0$.] *Gợi ý:* Hãy xét việc đổi $(\alpha\beta)(\gamma\beta)$ thành $(\gamma\beta)(\alpha\beta)$.

36. $[27]$ Hãy viết một chương trình con `MIX` cho thuật toán trong lời giải của bài tập 35, và phân tích thời gian chạy của nó. Hãy so sánh nó với phương pháp đơn giản hơn đi từ $\alpha\beta\gamma$ sang $(\alpha\beta\gamma)^R = \gamma^R \beta^R \alpha^R$ rồi sang $\gamma\beta\alpha$, trong đó $\sigma^R$ biểu thị sự đảo ngược trái-phải của chuỗi $\sigma$.
