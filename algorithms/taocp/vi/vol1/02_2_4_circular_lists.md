<!-- [Vol. 1 | Book Page 273 | PDF Page 289] -->

### 2.2.4. Danh sách vòng

Một thay đổi nhỏ trong cách thức liên kết sẽ mang lại cho chúng ta một phương án thay thế quan trọng cho các phương pháp của mục trước.

Một *danh sách liên kết vòng* (gọi tắt là: danh sách vòng) có tính chất là nút cuối cùng của nó liên kết ngược trở lại nút đầu tiên thay vì trỏ tới $\Lambda$. Nhờ đó, ta có thể truy cập toàn bộ danh sách xuất phát từ bất kỳ điểm cho trước nào; ta cũng đạt được một mức độ đối xứng cao hơn, và nếu muốn, ta không cần phải coi danh sách là có nút cuối hay nút đầu.

Tình huống dưới đây là điển hình:

![Danh sách vòng (1)](../../assets/vol1/eq_02_2_4_01_circular_list.png)

Giả sử rằng các nút có hai trường, `INFO` và `LINK`, giống như trong mục trước. Có một biến liên kết `PTR` trỏ tới nút ngoài cùng bên phải của danh sách, và `LINK(PTR)` là địa chỉ của nút ngoài cùng bên trái. Các phép toán cơ sở sau đây là quan trọng nhất:

- a) Chèn `Y` vào bên trái: $\texttt{P} \Leftarrow \texttt{AVAIL}$, $\texttt{INFO(P)} \leftarrow \texttt{Y}$, $\texttt{LINK(P)} \leftarrow \texttt{LINK(PTR)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{P}$.
- b) Chèn `Y` vào bên phải: Chèn `Y` vào bên trái, sau đó $\texttt{PTR} \leftarrow \texttt{P}$.
- c) Đặt `Y` bằng nút bên trái và xóa: $\texttt{P} \leftarrow \texttt{LINK(PTR)}$, $\texttt{Y} \leftarrow \texttt{INFO(P)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{LINK(P)}$, $\texttt{AVAIL} \Leftarrow \texttt{P}$.

<!-- [Vol. 1 | Book Page 274 | PDF Page 290] -->

Phép toán (b) thoạt nhìn có vẻ hơi bất ngờ; phép toán $\texttt{PTR} \leftarrow \texttt{LINK(PTR)}$ thực chất dịch chuyển nút ngoài cùng bên trái sang bên phải trong sơ đồ $(1)$, và điều này rất dễ hiểu nếu ta coi danh sách như một vòng tròn thay vì một đường thẳng có hai đầu nối với nhau.

Độc giả tinh ý sẽ nhận thấy rằng chúng ta đã mắc một sai lầm nghiêm trọng trong các phép toán (a), (b) và (c). Đó là gì? *Trả lời:* Chúng ta đã quên xét đến khả năng danh sách *rỗng*. Chẳng hạn, nếu áp dụng phép toán (c) năm lần lên danh sách $(1)$, ta sẽ có `PTR` trỏ tới một nút nằm trong danh sách `AVAIL`, và điều này có thể dẫn đến những rắc rối nghiêm trọng; ví dụ, hãy tưởng tượng việc áp dụng phép toán (c) thêm một lần nữa! Nếu ta chọn quy ước rằng `PTR` bằng $\Lambda$ trong trường hợp danh sách rỗng, ta có thể khắc phục các phép toán bằng cách chèn thêm các chỉ thị bổ sung "nếu $\texttt{PTR} = \Lambda$, thì $\texttt{PTR} \leftarrow \texttt{LINK(P)} \leftarrow \texttt{P}$; ngược lại $\dots$" ngay sau "$\texttt{INFO(P)} \leftarrow \texttt{Y}$" trong (a); đặt trước (c) phép kiểm tra "nếu $\texttt{PTR} = \Lambda$, thì `UNDERFLOW`"; và đặt sau (c) lệnh "nếu $\texttt{PTR} = \texttt{P}$, thì $\texttt{PTR} \leftarrow \Lambda$".

Lưu ý rằng các phép toán (a), (b) và (c) cung cấp cho ta các tác vụ của một hàng đợi hai đầu hạn chế đầu ra (output-restricted deque), theo nghĩa của Mục 2.2.1. Do đó, nói riêng, ta thấy rằng một danh sách vòng có thể được sử dụng làm ngăn xếp hoặc hàng đợi. Các phép toán (a) và (c) kết hợp với nhau cho ta một ngăn xếp; các phép toán (b) và (c) cho ta một hàng đợi. Các phép toán này chỉ kém trực tiếp hơn một chút so với các phép toán tương ứng ở mục trước, nơi ta đã thấy rằng các phép toán (a), (b) và (c) có thể được thực hiện trên danh sách tuyến tính bằng cách dùng hai con trỏ `F` và `R`.

Các phép toán quan trọng khác cũng trở nên hiệu quả với danh sách vòng. Ví dụ, việc "xóa trắng" một danh sách, tức là đưa toàn bộ một danh sách vòng vào ngăn xếp `AVAIL` cùng một lúc, là rất thuận tiện:

$$\text{Nếu } \texttt{PTR} \ne \Lambda\text{, thì } \texttt{AVAIL} \leftrightarrow \texttt{LINK(PTR)}. \tag{2}$$

[Hãy nhớ rằng phép toán "$\leftrightarrow$" biểu thị sự hoán đổi: $\texttt{P} \leftarrow \texttt{AVAIL}$, $\texttt{AVAIL} \leftarrow \texttt{LINK(PTR)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{P}$.] Phép toán $(2)$ hiển nhiên hợp lệ nếu `PTR` trỏ tới *bất kỳ đâu* trong danh sách vòng. Tất nhiên, sau đó ta cần đặt $\texttt{PTR} \leftarrow \Lambda$.

Bằng kỹ thuật tương tự, nếu $\texttt{PTR}_1$ và $\texttt{PTR}_2$ lần lượt trỏ tới hai danh sách vòng rời nhau $\texttt{L}_1$ và $\texttt{L}_2$, ta có thể chèn toàn bộ danh sách $\texttt{L}_2$ vào bên phải của $\texttt{L}_1$:

$$\begin{aligned}
&\text{Nếu } \texttt{PTR}_2 \ne \Lambda\text{, thì} \\
&\qquad\bigl(\text{nếu } \texttt{PTR}_1 \ne \Lambda\text{, thì } \texttt{LINK(PTR}_1\texttt{)} \leftrightarrow \texttt{LINK(PTR}_2\texttt{)}; \\
&\qquad\;\text{đặt } \texttt{PTR}_1 \leftarrow \texttt{PTR}_2,\; \texttt{PTR}_2 \leftarrow \Lambda\bigr).
\end{aligned} \tag{3}$$

Việc tách một danh sách vòng thành hai danh sách, theo nhiều cách khác nhau, là một phép toán đơn giản khác có thể thực hiện được. Các phép toán này tương ứng với việc ghép nối (concatenation) và tách (deconcatenation) các xâu.

Như vậy, ta thấy rằng một danh sách vòng không chỉ dùng để biểu diễn các cấu trúc mang bản chất vòng, mà còn dùng để biểu diễn các cấu trúc tuyến tính; một danh sách vòng với một con trỏ trỏ tới nút cuối về cơ bản tương đương với một danh sách tuyến tính thẳng với hai con trỏ trỏ tới đầu và cuối. Câu hỏi tự nhiên đặt ra liên quan đến nhận xét này là: "Làm thế nào để tìm thấy điểm kết thúc của danh sách khi có tính đối xứng vòng?" Không hề có liên kết $\Lambda$ nào để báo hiệu điểm kết thúc! Câu trả lời là khi chúng ta

<!-- [Vol. 1 | Book Page 275 | PDF Page 291] -->

thao tác trên toàn bộ danh sách, di chuyển từ nút này sang nút tiếp theo, ta sẽ dừng lại khi quay trở về đúng điểm xuất phát ban đầu (tất nhiên là giả sử điểm xuất phát đó vẫn còn nằm trong danh sách).

Một giải pháp thay thế cho vấn đề vừa nêu là đưa một nút đặc biệt, có thể nhận diện được, vào mỗi danh sách vòng để làm điểm dừng thuận tiện. Nút đặc biệt này được gọi là *đầu danh sách* (list head), và trong các ứng dụng, ta thường thấy rất thuận tiện khi quy định rằng mọi danh sách vòng đều có đúng một nút làm đầu danh sách của nó. Một ưu điểm là khi đó danh sách vòng sẽ không bao giờ rỗng. Với một đầu danh sách, sơ đồ $(1)$ trở thành

![Danh sách vòng có đầu danh sách (4)](../../assets/vol1/eq_02_2_4_04_circular_list_head.png)

Việc tham chiếu tới các danh sách như $(4)$ thường được thực hiện thông qua đầu danh sách, vốn thường nằm ở một ô nhớ cố định. Nhược điểm của đầu danh sách là ta không có con trỏ trỏ tới đầu bên phải, vì vậy ta phải hy sinh phép toán (b) đã nêu ở trên.

Sơ đồ $(4)$ có thể được so sánh với 2.2.3–$(1)$ ở đầu mục trước, trong đó liên kết gắn với "item 5" nay trỏ tới `LOC(FIRST)` thay vì $\Lambda$; biến `FIRST` giờ đây được xem như một liên kết nằm bên trong một nút, cụ thể là liên kết nằm trong `NODE(LOC(FIRST))`. Sự khác biệt chính giữa $(4)$ và 2.2.3–$(1)$ là $(4)$ cho phép (dù không nhất thiết hiệu quả) đi tới bất kỳ điểm nào của danh sách từ bất kỳ điểm nào khác.

Để làm ví dụ về việc sử dụng danh sách vòng, chúng ta sẽ thảo luận về *số học trên các đa thức* theo các biến $x$, $y$ và $z$, với các hệ số nguyên. Có rất nhiều bài toán mà trong đó nhà khoa học muốn thao tác trên các đa thức thay vì chỉ trên các con số; chúng ta đang nghĩ tới những phép toán như nhân

$$(x^4 + 2x^3 y + 3x^2 y^2 + 4xy^3 + 5y^4) \qquad\text{với}\qquad (x^2 - 2xy + y^2)$$

để thu được

$$(x^6 - 6xy^5 + 5y^6).$$

Cấp phát liên kết là một công cụ tự nhiên cho mục đích này, bởi vì các đa thức có thể phát triển tới kích thước không lường trước được và ta có thể muốn biểu diễn nhiều đa thức trong bộ nhớ cùng một lúc.

Ở đây chúng ta sẽ xét hai phép toán cộng và nhân. Giả sử rằng một đa thức được biểu diễn dưới dạng một danh sách mà mỗi nút đại diện cho một hạng tử khác không, và có dạng hai từ máy:

$$\begin{array}{|c|c|c|c|c|}
\hline
\multicolumn{5}{|c|}{\texttt{COEF}} \\
\hline
\pm & \texttt{A} & \texttt{B} & \texttt{C} & \texttt{LINK} \\
\hline
\end{array}\,. \tag{5}$$

Ở đây `COEF` là hệ số của hạng tử chứa $x^{\texttt{A}} y^{\texttt{B}} z^{\texttt{C}}$. Ta sẽ giả sử rằng các hệ số và số mũ luôn nằm trong phạm vi cho phép của định dạng này, và không cần phải kiểm tra phạm vi trong quá trình tính toán. Ký hiệu `ABC` sẽ được dùng để chỉ các trường $\pm\,\texttt{A}\,\texttt{B}\,\texttt{C}$ của nút $(5)$, được coi như một khối thống nhất. Dấu của `ABC`, tức là dấu của từ máy thứ hai trong $(5)$, sẽ luôn là

<!-- [Vol. 1 | Book Page 276 | PDF Page 292] -->

dấu cộng, ngoại trừ việc có một *nút đặc biệt* ở cuối mỗi đa thức mang giá trị $\texttt{ABC} = -1$ và $\texttt{COEF} = 0$. Nút đặc biệt này mang lại sự thuận tiện rất lớn, tương tự như cuộc thảo luận của chúng ta về đầu danh sách ở trên, bởi vì nó cung cấp một phần tử cầm canh (sentinel) tiện lợi và tránh được vấn đề danh sách rỗng (tương ứng với đa thức $0$). Các nút của danh sách luôn xuất hiện theo *thứ tự giảm dần* của trường `ABC` nếu ta đi theo chiều của các liên kết, ngoại trừ việc nút đặc biệt (vốn có $\texttt{ABC} = -1$) liên kết tới giá trị lớn nhất của `ABC`. Ví dụ, đa thức $x^6 - 6xy^5 + 5y^6$ sẽ được biểu diễn như sau:

![Biểu diễn danh sách của đa thức](../../assets/vol1/diag_02_2_4_poly_example.png)

**Thuật toán A** (*Cộng hai đa thức*). Thuật toán này cộng $\text{polynomial(P)}$ vào $\text{polynomial(Q)}$, giả sử rằng `P` và `Q` là các biến con trỏ trỏ tới các đa thức có dạng như trên. Danh sách `P` sẽ được giữ nguyên; danh sách `Q` sẽ lưu giữ tổng. Các biến con trỏ `P` và `Q` quay trở về điểm xuất phát của chúng khi thuật toán kết thúc; các biến con trỏ phụ trợ `Q1` và `Q2` cũng được sử dụng.

- **A1.** [Khởi tạo.] Đặt $\texttt{P} \leftarrow \texttt{LINK(P)}$, $\texttt{Q1} \leftarrow \texttt{Q}$, $\texttt{Q} \leftarrow \texttt{LINK(Q)}$. (Lúc này cả `P` và `Q` đều trỏ tới các hạng tử dẫn đầu của đa thức tương ứng. Trong hầu hết quá trình thực hiện thuật toán này, biến `Q1` sẽ đi sau `Q` một bước, theo nghĩa là $\texttt{Q} = \texttt{LINK(Q1)}$.)
- **A2.** [$\texttt{ABC(P)} : \texttt{ABC(Q)}$.] Nếu $\texttt{ABC(P)} < \texttt{ABC(Q)}$, đặt $\texttt{Q1} \leftarrow \texttt{Q}$ và $\texttt{Q} \leftarrow \texttt{LINK(Q)}$ rồi lặp lại bước này. Nếu $\texttt{ABC(P)} = \texttt{ABC(Q)}$, chuyển sang bước A3. Nếu $\texttt{ABC(P)} > \texttt{ABC(Q)}$, chuyển sang bước A5.
- **A3.** [Cộng hệ số.] (Ta đã tìm thấy các hạng tử có số mũ bằng nhau.) Nếu $\texttt{ABC(P)} < 0$, thuật toán kết thúc. Ngược lại, đặt $\texttt{COEF(Q)} \leftarrow \texttt{COEF(Q)} + \texttt{COEF(P)}$. Bây giờ nếu $\texttt{COEF(Q)} = 0$, chuyển sang A4; ngược lại, đặt $\texttt{P} \leftarrow \texttt{LINK(P)}$, $\texttt{Q1} \leftarrow \texttt{Q}$, $\texttt{Q} \leftarrow \texttt{LINK(Q)}$, và chuyển sang A2. (Thú vị thay, các thao tác sau cùng này giống hệt với bước A1.)
- **A4.** [Xóa hạng tử bằng không.] Đặt $\texttt{Q2} \leftarrow \texttt{Q}$, $\texttt{LINK(Q1)} \leftarrow \texttt{Q} \leftarrow \texttt{LINK(Q)}$, và $\texttt{AVAIL} \Leftarrow \texttt{Q2}$. (Một hạng tử bằng không được tạo ra ở bước A3 đã bị loại bỏ khỏi $\text{polynomial(Q)}$.) Đặt $\texttt{P} \leftarrow \texttt{LINK(P)}$ và quay lại A2.
- **A5.** [Chèn hạng tử mới.] ($\text{Polynomial(P)}$ chứa một hạng tử không có mặt trong $\text{polynomial(Q)}$, vì vậy ta chèn nó vào $\text{polynomial(Q)}$.) Đặt $\texttt{Q2} \Leftarrow \texttt{AVAIL}$, $\texttt{COEF(Q2)} \leftarrow \texttt{COEF(P)}$, $\texttt{ABC(Q2)} \leftarrow \texttt{ABC(P)}$, $\texttt{LINK(Q2)} \leftarrow \texttt{Q}$, $\texttt{LINK(Q1)} \leftarrow \texttt{Q2}$, $\texttt{Q1} \leftarrow \texttt{Q2}$, $\texttt{P} \leftarrow \texttt{LINK(P)}$, và quay lại bước A2. $\blacksquare$

Một trong những đặc điểm đáng chú ý nhất của Thuật toán A là cách mà biến con trỏ `Q1` bám theo con trỏ `Q` đi vòng quanh danh sách. Điều này rất điển hình cho các thuật toán xử lý danh sách, và chúng ta sẽ còn gặp hàng tá thuật toán khác có cùng đặc điểm này. Độc giả có nhận ra tại sao ý tưởng này lại được sử dụng trong Thuật toán A không?

Một độc giả có ít kinh nghiệm trước đó về danh sách liên kết sẽ thấy rất bổ ích khi nghiên cứu kỹ Thuật toán A; để làm trường hợp thử nghiệm, hãy thử cộng $x + y + z$ vào $x^2 - 2y - z$.

<!-- [Vol. 1 | Book Page 277 | PDF Page 293] -->

Khi đã có Thuật toán A, phép toán nhân trở nên dễ dàng đến bất ngờ:

**Thuật toán M** (*Nhân các đa thức*). Thuật toán này, tương tự như Thuật toán A, thay thế $\text{polynomial(Q)}$ bằng

$$\text{polynomial(Q)} + \text{polynomial(M)} \times \text{polynomial(P)}.$$

- **M1.** [Hệ số nhân tiếp theo.] Đặt $\texttt{M} \leftarrow \texttt{LINK(M)}$. Nếu $\texttt{ABC(M)} < 0$, thuật toán kết thúc.
- **M2.** [Chu trình nhân.] Thực hiện Thuật toán A, ngoại trừ việc bất cứ nơi nào ký hiệu "$\texttt{ABC(P)}$" xuất hiện trong thuật toán đó, hãy thay nó bằng "nếu $\texttt{ABC(P)} < 0$ thì $-1$, ngược lại $\texttt{ABC(P)} + \texttt{ABC(M)}$"; bất cứ nơi nào "$\texttt{COEF(P)}$" xuất hiện trong thuật toán đó, hãy thay nó bằng "$\texttt{COEF(P)} \times \texttt{COEF(M)}$". Sau đó quay lại bước M1. $\blacksquare$

Việc lập trình Thuật toán A bằng ngôn ngữ `MIX` một lần nữa cho thấy sự dễ dàng khi thao tác với danh sách liên kết trong máy tính. Trong đoạn mã dưới đây, ta giả sử rằng `OVERFLOW` là một chương trình con hoặc sẽ kết thúc chương trình (do thiếu dung lượng bộ nhớ) hoặc tìm thêm không gian khả dụng rồi thoát về $\text{rJ} - 2$.

**Chương trình A** (*Cộng hai đa thức*). Đây là một chương trình con được viết sao cho có thể dùng kết hợp với một chương trình con thực hiện phép nhân (xem bài tập 15).

$$\begin{array}{ll}
\text{Trình tự gọi:} & \texttt{JMP ADD} \\
\text{Điều kiện đầu vào:} & \text{rI1} = \texttt{P},\; \text{rI2} = \texttt{Q}. \\
\text{Điều kiện đầu ra:} & \text{polynomial(Q) đã được thay thế bằng } \text{polynomial(Q)} + \text{poly-} \\
& \text{nomial(P); rI1 và rI2 không đổi; tất cả các thanh ghi khác có} \\
& \text{nội dung không xác định.}
\end{array}$$

Trong đoạn mã dưới đây, $\texttt{P} \equiv \text{rI1}$, $\texttt{Q} \equiv \text{rI2}$, $\texttt{Q1} \equiv \text{rI3}$, và $\texttt{Q2} \equiv \text{rI6}$, theo ký hiệu của Thuật toán A.

```mixal
01 LINK EQU  4:5                  Định nghĩa trường LINK
02 ABC  EQU  0:3                  Định nghĩa trường ABC
03 ADD  STJ  3F             1     Điểm vào chương trình con
04 1H   ENT3 0,2            1+m'' A1. Khởi tạo. Đặt Q1 <- Q.
05      LD2  1,3(LINK)      1+m'' Q <- LINK(Q1).
06 0H   LD1  1,1(LINK)      1+p   P <- LINK(P).
07 SW1  LDA  1,1            1+p   rA(0:3) <- ABC(P).
08 2H   CMPA 1,2(ABC)       x     A2. ABC(P):ABC(Q).
09      JE   3F             x     Nếu bằng nhau, chuyển tới A3.
10      JG   5F             p'+q' Nếu lớn hơn, chuyển tới A5.
11      ENT3 0,2            q'    Nếu nhỏ hơn, đặt Q1 <- Q.
12      LD2  1,3(LINK)      q'    Q <- LINK(Q1).
13      JMP  2B             q'    Lặp lại.
14 3H   JAN  *              m+1   A3. Cộng hệ số.
15 SW2  LDA  0,1            m     COEF(P)
16      ADD  0,2            m       + COEF(Q)
17      STA  0,2            m       -> COEF(Q).
18      JANZ 1B             m     Nhảy nếu khác không.
```

<!-- [Vol. 1 | Book Page 278 | PDF Page 294] -->

```mixal
19      ENT6 0,2            m'    A4. Xóa hạng tử bằng không. Q2 <- Q.
20      LD2  1,2(LINK)      m'    Q <- LINK(Q).
21      LDX  AVAIL          m'    \
22      STX  1,6(LINK)      m'     | AVAIL <= Q2.
23      ST6  AVAIL          m'    /
24      ST2  1,3(LINK)      m'    LINK(Q1) <- Q.
25      JMP  0B             m'    Chuyển tới tăng P.
26 5H   LD6  AVAIL          p'    \ A5. Chèn hạng tử mới.
27      J6Z  OVERFLOW       p'     |
28      LDX  1,6(LINK)      p'     | Q2 <= AVAIL.
29      STX  AVAIL          p'    /
30      STA  1,6            p'    ABC(Q2) <- ABC(P).
31 SW3  LDA  0,1            p'    rA <- COEF(P).
32      STA  0,6            p'    COEF(Q2) <- rA.
33      ST2  1,6(LINK)      p'    LINK(Q2) <- Q.
34      ST6  1,3(LINK)      p'    LINK(Q1) <- Q2.
35      ENT3 0,6            p'    Q1 <- Q2.
36      JMP  0B             p'    Chuyển tới tăng P.  _
```

Lưu ý rằng Thuật toán A duyệt qua mỗi danh sách trong hai danh sách đúng một lần; không cần phải lặp vòng quanh nhiều lần. Sử dụng định luật Kirchhoff, ta thấy rằng việc phân tích số lần thực hiện lệnh không gặp bất kỳ khó khăn nào; thời gian thực thi phụ thuộc vào bốn đại lượng:

$$\begin{aligned}
m' &= \text{số hạng tử khớp nhau và triệt tiêu lẫn nhau;} \\
m'' &= \text{số hạng tử khớp nhau nhưng không triệt tiêu;} \\
p' &= \text{số hạng tử không khớp trong polynomial(P);} \\
q' &= \text{số hạng tử không khớp trong polynomial(Q).}
\end{aligned}$$

Phân tích đi kèm với Chương trình A sử dụng các ký hiệu viết tắt:

$$m = m' + m'', \qquad p = m + p', \qquad q = m + q', \qquad x = 1 + m + p' + q';$$

thời gian chạy trên máy `MIX` là $(27m' + 18m'' + 27p' + 8q' + 13)u$. Tổng số nút trong kho lưu trữ cần thiết trong suốt quá trình thực thi thuật toán ít nhất là $2 + p + q$, và nhiều nhất là $2 + p + q + p'$.

---

#### BÀI TẬP

**1.** $[21]$ Nội dung ở đầu mục này gợi ý rằng một danh sách vòng rỗng có thể được biểu diễn bởi $\texttt{PTR} = \Lambda$. Có lẽ sẽ nhất quán hơn với triết lý của danh sách vòng nếu để $\texttt{PTR} = \texttt{LOC(PTR)}$ biểu thị một danh sách rỗng. Quy ước này có giúp tạo thuận lợi cho các phép toán (a), (b) hoặc (c) được mô tả ở đầu mục này hay không?

**2.** $[20]$ Hãy vẽ các sơ đồ "trước và sau" minh họa hiệu ứng của phép toán ghép nối $(3)$, giả sử rằng $\texttt{PTR}_1$ và $\texttt{PTR}_2$ đều $\ne \Lambda$.

**► 3.** $[20]$ Phép toán $(3)$ sẽ làm gì nếu cả $\texttt{PTR}_1$ và $\texttt{PTR}_2$ đều đang trỏ tới các nút nằm trong *cùng một* danh sách vòng?

**4.** $[20]$ Hãy phát biểu các phép toán chèn và xóa mang lại hiệu ứng của một *ngăn xếp*, sử dụng cách biểu diễn $(4)$.

<!-- [Vol. 1 | Book Page 279 | PDF Page 295] -->

![Hình 10. Cộng hai đa thức.](../../assets/vol1/fig_02_10_addition_of_polynomials.png)

**► 5.** $[21]$ Hãy thiết kế một thuật toán nhận đầu vào là một danh sách vòng như $(1)$ và đảo ngược chiều của tất cả các mũi tên.

**6.** $[18]$ Hãy vẽ sơ đồ biểu diễn danh sách cho các đa thức (a) $xz - 3$; (b) $0$.

**7.** $[10]$ Tại sao việc giả sử rằng các trường `ABC` của một danh sách đa thức xuất hiện theo thứ tự giảm dần lại hữu ích?

**► 8.** $[10]$ Tại sao việc để `Q1` đi sau `Q` một bước trong Thuật toán A lại hữu ích?

**► 9.** $[23]$ Thuật toán A có hoạt động đúng không nếu $\texttt{P} = \texttt{Q}$ (tức là cả hai biến con trỏ cùng trỏ vào một đa thức)? Thuật toán M có hoạt động đúng không nếu $\texttt{P} = \texttt{M}$, nếu $\texttt{P} = \texttt{Q}$, hoặc nếu $\texttt{M} = \texttt{Q}$?

**► 10.** $[20]$ Các thuật toán trong mục này giả sử rằng ta đang sử dụng ba biến $x$, $y$ và $z$ trong các đa thức, và số mũ của từng biến riêng lẻ không bao giờ vượt quá $b - 1$ (trong đó $b$ là kích thước byte trong trường hợp của `MIX`). Giả sử ngược lại rằng ta muốn thực hiện phép cộng và nhân các đa thức chỉ theo một biến duy nhất là $x$, và cho phép số mũ của nó nhận giá trị lên tới $b^3 - 1$. Cần phải thực hiện những thay đổi gì đối với Thuật toán A và M?

**11.** $[24]$ (Mục đích của bài tập này và nhiều bài tập tiếp theo là xây dựng một gói các chương trình con hữu ích cho số học đa thức, kết hợp với Chương trình A.) Vì các Thuật toán A và M làm thay đổi giá trị của $\text{polynomial(Q)}$, đôi khi ta mong muốn có một chương trình con tạo ra một bản sao của một đa thức cho trước. Hãy viết một chương trình con `MIX` với các đặc tả sau:

$$\begin{array}{ll}
\text{Trình tự gọi:} & \texttt{JMP COPY} \\
\text{Điều kiện đầu vào:} & \text{rI1} = \texttt{P} \\
\text{Điều kiện đầu ra:} & \text{rI2 trỏ tới một đa thức mới được tạo ra và bằng polynomial(P);} \\
& \text{rI1 không đổi; các thanh ghi khác không xác định.}
\end{array}$$

**12.** $[21]$ Hãy so sánh thời gian chạy của chương trình ở bài tập 11 với thời gian chạy của Thuật toán A khi $\text{polynomial(Q)} = 0$.

**13.** $[20]$ Hãy viết một chương trình con `MIX` với các đặc tả sau:

$$\begin{array}{ll}
\text{Trình tự gọi:} & \texttt{JMP ERASE} \\
\text{Điều kiện đầu vào:} & \text{rI1} = \texttt{P} \\
\text{Điều kiện đầu ra:} & \text{polynomial(P) đã được đưa thêm vào danh sách \texttt{AVAIL}; nội dung mọi} \\
& \text{thanh ghi đều không xác định.}
\end{array}$$

[*Ghi chú:* Chương trình con này có thể được dùng kết hợp với chương trình con của bài tập 11 trong chuỗi lệnh "`LD1 Q; JMP ERASE; LD1 P; JMP COPY; ST2 Q`" để đạt được hiệu ứng "$\text{polynomial(Q)} \leftarrow \text{polynomial(P)}$".]

<!-- [Vol. 1 | Book Page 280 | PDF Page 296] -->

**14.** $[22]$ Hãy viết một chương trình con `MIX` với các đặc tả sau:

$$\begin{array}{ll}
\text{Trình tự gọi:} & \texttt{JMP ZERO} \\
\text{Điều kiện đầu vào:} & \text{Không có} \\
\text{Điều kiện đầu ra:} & \text{rI2 trỏ tới một đa thức mới được tạo ra và bằng } 0\text{; nội dung các thanh ghi} \\
& \text{khác không xác định.}
\end{array}$$

**15.** $[24]$ Hãy viết một chương trình con `MIX` để thực hiện Thuật toán M, có các đặc tả sau:

$$\begin{array}{ll}
\text{Trình tự gọi:} & \texttt{JMP MULT} \\
\text{Điều kiện đầu vào:} & \text{rI1} = \texttt{P},\; \text{rI2} = \texttt{Q},\; \text{rI4} = \texttt{M}. \\
\text{Điều kiện đầu ra:} & \text{polynomial(Q)} \leftarrow \text{polynomial(Q)} + \text{polynomial(M)} \times \text{polynomial(P)}; \\
& \text{rI1, rI2, rI4 không đổi; các thanh ghi khác không xác định.}
\end{array}$$

(*Ghi chú:* Hãy sử dụng Chương trình A làm chương trình con, thay đổi thiết lập của `SW1`, `SW2` và `SW3`.)

**16.** $[M28]$ Hãy ước lượng thời gian chạy của chương trình con trong bài tập 15 theo một số tham số liên quan.

**► 17.** $[22]$ Có ưu điểm gì khi biểu diễn các đa thức bằng một danh sách vòng như trong mục này, thay vì bằng một danh sách liên kết tuyến tính thẳng kết thúc bởi $\Lambda$ như trong mục trước?

**► 18.** $[25]$ Hãy nghĩ ra một cách biểu diễn danh sách vòng bên trong máy tính sao cho danh sách có thể được duyệt hiệu quả theo cả hai chiều, nhưng chỉ sử dụng một trường liên kết trên mỗi nút. [*Gợi ý:* Nếu ta được cho hai con trỏ trỏ tới hai nút liên tiếp $x_{i-1}$ và $x_i$, ta cần có khả năng xác định được vị trí của cả $x_{i+1}$ lẫn $x_{i-2}$.]
