<!-- [Vol. 1 | Book Page 254 | PDF Page 270] -->

### 2.2.3. Cấp phát liên kết

Thay vì lưu giữ một danh sách tuyến tính trong các vị trí bộ nhớ tuần tự, chúng ta có thể tận dụng một cơ chế linh hoạt hơn nhiều, trong đó mỗi nút chứa một liên kết trỏ tới nút tiếp theo của danh sách.

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Cấp phát tuần tự:} & \text{Cấp phát liên kết:} \\[4pt]
\begin{array}{l|c|}
\multicolumn{1}{c}{\text{Địa chỉ}} & \multicolumn{1}{c}{\text{Nội dung}} \\[2pt]
\cline{2-2}
L_0 + c\text{:} & \text{Mục 1} \\
\cline{2-2}
L_0 + 2c\text{:} & \text{Mục 2} \\
\cline{2-2}
L_0 + 3c\text{:} & \text{Mục 3} \\
\cline{2-2}
L_0 + 4c\text{:} & \text{Mục 4} \\
\cline{2-2}
L_0 + 5c\text{:} & \text{Mục 5} \\
\cline{2-2}
\end{array}
&
\begin{array}{l|c|c|}
\multicolumn{1}{c}{\text{Địa chỉ}} & \multicolumn{2}{c}{\text{Nội dung}} \\[2pt]
\cline{2-3}
\text{A:} & \text{Mục 1} & \text{B} \\
\cline{2-3}
\text{B:} & \text{Mục 2} & \text{C} \\
\cline{2-3}
\text{C:} & \text{Mục 3} & \text{D} \\
\cline{2-3}
\text{D:} & \text{Mục 4} & \text{E} \\
\cline{2-3}
\text{E:} & \text{Mục 5} & \Lambda \\
\cline{2-3}
\end{array}
\end{array}$$

<!-- [Vol. 1 | Book Page 255 | PDF Page 271] -->

Ở đây A, B, C, D, và E là các vị trí tùy ý trong bộ nhớ, và $\Lambda$ là liên kết rỗng (xem Mục 2.1). Chương trình sử dụng bảng này trong trường hợp cấp phát tuần tự sẽ có thêm một biến hoặc hằng số mà giá trị của nó cho biết bảng dài năm mục, hoặc nếu không thì thông tin này sẽ được chỉ định bởi một mã cầm canh (*sentinel code*) nằm bên trong mục 5 hoặc ở vị trí tiếp theo. Một chương trình dùng cấp phát liên kết sẽ có một biến liên kết hoặc hằng liên kết trỏ tới A; tất cả các mục khác của danh sách đều có thể được tìm thấy từ địa chỉ A.

Hãy nhớ lại từ Mục 2.1 rằng các liên kết thường được hiển thị đơn giản bằng các mũi tên, vì những vị trí bộ nhớ thực tế bị chiếm giữ thường không quan trọng. Do đó, bảng liên kết ở trên có thể được biểu diễn như sau:

![Danh sách liên kết (1)](../../assets/vol1/eq_02_2_3_01_linked_list.png)

Ở đây `FIRST` là một biến liên kết trỏ tới nút đầu tiên của danh sách.

Chúng ta có thể đưa ra một số so sánh hiển nhiên giữa hai hình thức lưu trữ cơ bản này:

1) Cấp phát liên kết tốn thêm không gian bộ nhớ cho các liên kết. Đây có thể là yếu tố chi phối trong một số tình huống. Tuy nhiên, chúng ta thường thấy rằng đằng nào thông tin trong một nút cũng không chiếm hết cả một từ nhớ, vì vậy đã có sẵn chỗ cho một trường liên kết. Ngoài ra, trong nhiều ứng dụng, người ta có thể gộp một số mục vào chung một nút sao cho chỉ cần một liên kết cho nhiều mục thông tin (xem bài tập 2.5–2). Nhưng quan trọng hơn cả, phương pháp bộ nhớ liên kết thường mang lại một sự *tiết kiệm* ngầm về dung lượng lưu trữ, bởi vì các bảng có thể chồng lên nhau, chia sẻ các phần chung; và trong nhiều trường hợp, cấp phát tuần tự sẽ không hiệu quả bằng cấp phát liên kết trừ phi một số lượng khá lớn các vị trí bộ nhớ bổ sung đằng nào cũng bị bỏ trống. Chẳng hạn, cuộc thảo luận ở cuối mục trước đã giải thích tại sao các hệ thống được mô tả ở đó tất yếu lại kém hiệu quả khi bộ nhớ bị lấp đầy dày đặc.

2) Rất dễ xóa một mục khỏi bên trong một danh sách liên kết. Chẳng hạn, để xóa mục 3, chúng ta chỉ cần thay đổi liên kết gắn với mục 2. Nhưng với cấp phát tuần tự, một phép xóa như vậy nhìn chung đòi hỏi phải di chuyển một phần lớn danh sách lên các vị trí khác.

3) Rất dễ chèn một mục vào giữa một danh sách khi sử dụng cơ chế liên kết. Chẳng hạn, để chèn một mục $2\frac{1}{2}$ vào $(1)$, chúng ta chỉ cần thay đổi hai liên kết:

![Chèn vào danh sách liên kết (2)](../../assets/vol1/eq_02_2_3_02_linked_insert.png)

Để so sánh, thao tác này sẽ cực kỳ tốn thời gian trong một bảng tuần tự dài.

4) Các tham chiếu tới những phần ngẫu nhiên của danh sách thì nhanh hơn nhiều trong trường hợp tuần tự. Để truy cập tới mục thứ $k$ trong danh sách, khi $k$ là một biến, chỉ mất một khoảng thời gian cố định trong trường hợp tuần tự, nhưng chúng ta cần $k$ bước lặp để duyệt xuống đúng

<!-- [Vol. 1 | Book Page 256 | PDF Page 272] -->

vị trí trong trường hợp liên kết. Như vậy, tính hữu ích của bộ nhớ liên kết dựa trên thực tế là trong đại đa số các ứng dụng, chúng ta muốn duyệt qua các danh sách một cách tuần tự chứ không phải ngẫu nhiên; nếu cần tới các mục ở giữa hoặc ở cuối danh sách, chúng ta cố gắng giữ thêm một biến liên kết hoặc một danh sách các biến liên kết trỏ tới những vị trí thích hợp.

5) Cơ chế liên kết giúp việc nối hai danh sách lại với nhau, hoặc tách một danh sách thành hai danh sách sẽ phát triển độc lập, trở nên dễ dàng hơn.

6) Cơ chế liên kết thích ứng ngay lập tức với những cấu trúc phức tạp hơn so với các danh sách tuyến tính đơn giản. Chúng ta có thể có một số lượng biến đổi các danh sách có kích thước thay đổi; bất kỳ nút nào của danh sách cũng có thể là điểm bắt đầu cho một danh sách khác; các nút có thể đồng thời được liên kết với nhau theo nhiều thứ tự tương ứng với các danh sách khác nhau; v.v.

7) Các thao tác đơn giản, chẳng hạn như duyệt tuần tự qua một danh sách, nhanh hơn một chút đối với các danh sách tuần tự trên nhiều máy tính. Đối với `MIX`, phép so sánh là giữa "`INC1` $c$" và "`LD1 0,1(LINK)`", chỉ chênh nhau một chu kỳ, nhưng nhiều máy tính không có được tính chất có thể nạp một thanh ghi chỉ số từ một vị trí được đánh chỉ số. Nếu các phần tử của một danh sách liên kết thuộc về các trang khác nhau trong một bộ nhớ dung lượng lớn, các lần truy cập bộ nhớ có thể mất nhiều thời gian hơn đáng kể.

Như vậy chúng ta thấy rằng kỹ thuật liên kết, vốn giải phóng chúng ta khỏi mọi ràng buộc do bản chất liên tiếp của bộ nhớ máy tính áp đặt, mang lại cho chúng ta hiệu quả cao hơn nhiều trong một số thao tác, đồng thời làm chúng ta mất đi một số khả năng trong những trường hợp khác. Thông thường, không khó để nhận ra kỹ thuật cấp phát nào sẽ thích hợp nhất trong một tình huống cho trước, và cả hai phương pháp thường được sử dụng ở các danh sách khác nhau của cùng một chương trình.

Trong một vài ví dụ tiếp theo, để thuận tiện chúng ta sẽ giả sử rằng mỗi nút có một từ nhớ và nó được chia thành hai trường `INFO` và `LINK`:

$$\begin{array}{|ccc|cc|}
\hline
& \texttt{INFO} & & \texttt{LINK} & \\
\hline
\end{array}\,. \tag{3}$$

Việc sử dụng cấp phát liên kết nhìn chung hàm ý sự tồn tại của một cơ chế nào đó để tìm không gian trống có sẵn cho một nút mới, khi chúng ta muốn chèn một thông tin vừa mới tạo vào một danh sách. Việc này thường được thực hiện bằng cách duy trì một danh sách đặc biệt gọi là *danh sách không gian khả dụng* (*list of available space*). Chúng ta sẽ gọi nó là danh sách `AVAIL` (hoặc ngăn xếp `AVAIL`, vì nó thường được xử lý theo kiểu vào-sau-ra-trước). Tập hợp tất cả các nút hiện không được sử dụng được liên kết lại với nhau thành một danh sách giống hệt như bất kỳ danh sách nào khác; biến liên kết `AVAIL` quy chiếu tới phần tử trên đỉnh của danh sách này. Do đó, nếu chúng ta muốn đặt biến liên kết `X` bằng địa chỉ của một nút mới, và dành riêng nút đó để sử dụng về sau, chúng ta có thể tiến hành như sau:

$$\texttt{X} \leftarrow \texttt{AVAIL}, \qquad \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}. \tag{4}$$

Thao tác này thực chất lấy phần tử trên đỉnh của ngăn xếp `AVAIL` ra và làm cho `X` trỏ tới nút vừa được lấy ra. *Thao tác $(4)$ xảy ra thường xuyên đến mức chúng ta có một ký hiệu đặc biệt dành cho nó: "$\texttt{X} \Leftarrow \texttt{AVAIL}$" sẽ có nghĩa là $\texttt{X}$ được đặt trỏ tới một nút mới.*

Khi một nút bị xóa và không còn cần đến nữa, quá trình $(4)$ có thể được đảo ngược:

$$\texttt{LINK(X)} \leftarrow \texttt{AVAIL}, \qquad \texttt{AVAIL} \leftarrow \texttt{X}. \tag{5}$$

<!-- [Vol. 1 | Book Page 257 | PDF Page 273] -->

Thao tác này đưa nút có địa chỉ `X` trở lại danh sách nguyên liệu thô; chúng ta ký hiệu $(5)$ bởi "$\texttt{AVAIL} \Leftarrow \texttt{X}$".

Có một vài điều quan trọng đã bị lược bỏ khỏi cuộc thảo luận này về ngăn xếp `AVAIL`. Chúng ta chưa nói làm thế nào để thiết lập nó ở đầu chương trình; rõ ràng việc này có thể được thực hiện bằng cách (a) liên kết tất cả các nút sẽ được dùng cho bộ nhớ liên kết lại với nhau, (b) đặt `AVAIL` bằng địa chỉ của nút đầu tiên trong số các nút này, và (c) làm cho nút cuối cùng liên kết tới $\Lambda$. Tập hợp tất cả các nút có thể được cấp phát được gọi là *kho lưu trữ* (*storage pool*).

Một thiếu sót quan trọng hơn trong cuộc thảo luận của chúng ta là phép kiểm tra tràn bộ nhớ (*overflow*): Chúng ta đã quên kiểm tra trong $(4)$ xem toàn bộ không gian bộ nhớ khả dụng đã bị lấy hết hay chưa. Thao tác $\texttt{X} \Leftarrow \texttt{AVAIL}$ thực ra phải được định nghĩa như sau:

$$\begin{aligned}
&\text{nếu } \texttt{AVAIL} = \Lambda\text{, thì } \texttt{OVERFLOW}; \\
&\qquad\text{ngược lại } \texttt{X} \leftarrow \texttt{AVAIL},\; \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}.
\end{aligned} \tag{6}$$

Khả năng xảy ra tràn luôn phải được tính đến. Ở đây `OVERFLOW` nhìn chung có nghĩa là chúng ta đành nuối tiếc kết thúc chương trình; hoặc nếu không thì chúng ta có thể chuyển sang một thủ tục "thu gom rác" (*garbage collection*) nhằm cố gắng tìm thêm không gian khả dụng. Việc thu gom rác được thảo luận trong Mục 2.3.5.

Có một kỹ thuật quan trọng khác để xử lý ngăn xếp `AVAIL`: Chúng ta thường không biết trước cần sử dụng bao nhiêu không gian bộ nhớ cho kho lưu trữ. Có thể có một bảng tuần tự có kích thước thay đổi muốn cùng tồn tại trong bộ nhớ với các bảng liên kết; trong trường hợp như vậy, chúng ta không muốn vùng nhớ liên kết chiếm nhiều không gian hơn mức tối cần thiết. Vì vậy, giả sử rằng chúng ta muốn đặt vùng nhớ liên kết ở các vị trí tăng dần bắt đầu từ $L_0$ và vùng này không bao giờ được vượt quá giá trị của biến `SEQMIN` (biểu diễn cận dưới hiện tại của bảng tuần tự). Khi đó chúng ta có thể tiến hành như sau, sử dụng một biến mới `POOLMAX`:

a) Ban đầu đặt $\texttt{AVAIL} \leftarrow \Lambda$ và $\texttt{POOLMAX} \leftarrow L_0$.
b) Thao tác $\texttt{X} \Leftarrow \texttt{AVAIL}$ trở thành như sau:

$$\begin{aligned}
&\text{"Nếu } \texttt{AVAIL} \ne \Lambda\text{, thì } \texttt{X} \leftarrow \texttt{AVAIL},\; \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}. \\
&\text{Ngược lại đặt } \texttt{X} \leftarrow \texttt{POOLMAX} \text{ và } \texttt{POOLMAX} \leftarrow \texttt{X} + c\text{, trong đó } c \text{ là} \\
&\qquad\text{kích thước nút; } \texttt{OVERFLOW} \text{ nay xảy ra nếu } \texttt{POOLMAX} > \texttt{SEQMIN}\text{."}
\end{aligned} \tag{7}$$

c) Khi các phần khác của chương trình tìm cách giảm giá trị của `SEQMIN`, chúng phải phát tín hiệu báo động `OVERFLOW` nếu $\texttt{SEQMIN} < \texttt{POOLMAX}$.
d) Thao tác $\texttt{AVAIL} \Leftarrow \texttt{X}$ không thay đổi so với $(5)$.

Ý tưởng này thực chất chỉ hơn phương pháp trước một chút ở chỗ có thêm một thủ tục phục hồi đặc biệt được thay thế cho tình huống `OVERFLOW` trong $(6)$. Hiệu quả chung cuộc là giữ cho kho lưu trữ nhỏ nhất có thể. Nhiều người thích sử dụng ý tưởng này ngay cả khi *tất cả* các danh sách đều chiếm vùng kho lưu trữ (sao cho `SEQMIN` là hằng số), bởi vì nó tránh được thao tác khá tốn thời gian là ban đầu phải liên kết tất cả các ô nhớ khả dụng lại với nhau, đồng thời nó tạo thuận lợi cho việc gỡ lỗi. Dĩ nhiên, chúng ta có thể đặt danh sách tuần tự ở dưới đáy và kho lưu trữ ở trên đỉnh, sử dụng `POOLMIN` và `SEQMAX` thay cho `POOLMAX` và `SEQMIN`.

<!-- [Vol. 1 | Book Page 258 | PDF Page 274] -->

Như vậy, khá dễ dàng để duy trì một kho gồm các nút khả dụng, theo cách sao cho các nút tự do có thể được tìm thấy một cách hiệu quả và sau đó được hoàn trả lại. Những phương pháp này cung cấp cho chúng ta một nguồn nguyên liệu thô để sử dụng trong các bảng liên kết. Cuộc thảo luận của chúng ta dựa trên giả định ngầm rằng tất cả các nút đều có kích thước cố định $c$; những trường hợp nảy sinh khi có mặt các nút có kích thước khác nhau là rất quan trọng, nhưng chúng ta sẽ hoãn cuộc thảo luận đó lại cho đến Mục 2.5. Bây giờ chúng ta sẽ xem xét một vài thao tác danh sách phổ biến nhất trong trường hợp đặc biệt liên quan đến các ngăn xếp và hàng đợi.

Loại danh sách liên kết đơn giản nhất là một ngăn xếp. Hình 5 cho thấy một ngăn xếp điển hình, với một con trỏ `T` trỏ tới đỉnh của ngăn xếp. Khi ngăn xếp rỗng, con trỏ này sẽ có giá trị $\Lambda$.

![Hình 5. Một ngăn xếp liên kết.](../../assets/vol1/fig_02_05_linked_stack.png)

Cách chèn ("đẩy xuống") thông tin mới `Y` lên đỉnh của một ngăn xếp như vậy rất rõ ràng, sử dụng một biến con trỏ phụ trợ `P`:

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \qquad \texttt{INFO(P)} \leftarrow \texttt{Y}, \qquad \texttt{LINK(P)} \leftarrow \texttt{T}, \qquad \texttt{T} \leftarrow \texttt{P}. \tag{8}$$

Ngược lại, để đặt `Y` bằng thông tin ở đỉnh ngăn xếp và "bật lên" ngăn xếp:

$$\begin{aligned}
&\text{Nếu } \texttt{T} = \Lambda\text{, thì } \texttt{UNDERFLOW}; \\
&\qquad\text{ngược lại đặt } \texttt{P} \leftarrow \texttt{T},\; \texttt{T} \leftarrow \texttt{LINK(P)},\; \texttt{Y} \leftarrow \texttt{INFO(P)},\; \texttt{AVAIL} \Leftarrow \texttt{P}.
\end{aligned} \tag{9}$$

Các thao tác này nên được so sánh với những cơ chế tương tự dành cho các ngăn xếp được cấp phát tuần tự, $(2\text{a})$ và $(3\text{a})$ trong Mục 2.2.2. Độc giả nên nghiên cứu kỹ $(8)$ và $(9)$, vì chúng là những thao tác cực kỳ quan trọng.

Trước khi xem xét trường hợp của hàng đợi, chúng ta hãy xem làm thế nào để biểu diễn thuận tiện các thao tác ngăn xếp trong các chương trình cho máy `MIX`. Một chương trình cho phép chèn, với $\texttt{P} \equiv \text{rI1}$, có thể được viết như sau:

$$\begin{array}{lll}
\left.\begin{array}{lll}
\texttt{INFO} & \texttt{EQU} & \texttt{0:3} & \text{Định nghĩa trường \texttt{INFO}} \\
\texttt{LINK} & \texttt{EQU} & \texttt{4:5} & \text{Định nghĩa trường \texttt{LINK}}
\end{array}\quad\right. \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LD1} & \texttt{AVAIL} & \texttt{P} \leftarrow \texttt{AVAIL}. \\
& \texttt{J1Z} & \texttt{OVERFLOW} & \text{Có phải } \texttt{AVAIL} = \Lambda\text{?} \\
& \texttt{LDA} & \texttt{0,1(LINK)} & \\
& \texttt{STA} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{LINK(P)}.
\end{array}\right\} \; \texttt{P} \Leftarrow \texttt{AVAIL} \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LDA} & \texttt{Y} & \\
& \texttt{STA} & \texttt{0,1(INFO)} & \texttt{INFO(P)} \leftarrow \texttt{Y}. \\
& \texttt{LDA} & \texttt{T} & \\
& \texttt{STA} & \texttt{0,1(LINK)} & \texttt{LINK(P)} \leftarrow \texttt{T}. \\
& \texttt{ST1} & \texttt{T} & \texttt{T} \leftarrow \texttt{P}. \qquad\qquad\qquad\qquad\blacksquare
\end{array}\right.
\end{array} \tag{10}$$

Đoạn mã này mất 17 chu kỳ, so với 12 chu kỳ cho thao tác tương đương với một bảng tuần tự (mặc dù `OVERFLOW` trong trường hợp tuần tự ở nhiều tình huống sẽ mất thời gian lâu hơn đáng kể). Trong chương trình này, cũng như trong các chương trình khác tiếp theo ở chương này, `OVERFLOW` biểu thị một thủ tục kết thúc hoặc một chương trình con tìm thêm không gian trống rồi quay về vị trí $\text{rJ} - 2$.

<!-- [Vol. 1 | Book Page 259 | PDF Page 275] -->

Một chương trình cho phép xóa cũng đơn giản không kém:

$$\begin{array}{lll}
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LD1} & \texttt{T} & \texttt{P} \leftarrow \texttt{T}. \\
& \texttt{J1Z} & \texttt{UNDERFLOW} & \text{Có phải } \texttt{T} = \Lambda\text{?} \\
& \texttt{LDA} & \texttt{0,1(LINK)} & \\
& \texttt{STA} & \texttt{T} & \texttt{T} \leftarrow \texttt{LINK(P)}. \\
& \texttt{LDA} & \texttt{0,1(INFO)} & \\
& \texttt{STA} & \texttt{Y} & \texttt{Y} \leftarrow \texttt{INFO(P)}.
\end{array}\right. \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LDA} & \texttt{AVAIL} & \\
& \texttt{STA} & \texttt{0,1(LINK)} & \texttt{LINK(P)} \leftarrow \texttt{AVAIL}. \\
& \texttt{ST1} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{P}.
\end{array}\right\} \; \begin{array}{c} \texttt{AVAIL} \Leftarrow \texttt{P} \\ \blacksquare \end{array}
\end{array} \tag{11}$$

Thật thú vị khi quan sát thấy rằng mỗi thao tác trong số này đều bao hàm một phép hoán vị vòng quanh của ba liên kết. Chẳng hạn, trong thao tác chèn, gọi `P` là giá trị của `AVAIL` trước khi chèn; nếu $\texttt{P} \ne \Lambda$, ta thấy rằng sau thao tác đó:

- giá trị của `AVAIL` đã trở thành giá trị trước đó của `LINK(P)`,
- giá trị của `LINK(P)` đã trở thành giá trị trước đó của `T`, và
- giá trị của `T` đã trở thành giá trị trước đó của `AVAIL`.

Vì vậy, quá trình chèn (ngoại trừ việc đặt $\texttt{INFO(P)} \leftarrow \texttt{Y}$) chính là phép hoán vị vòng quanh

![Hoán vị vòng quanh cho phép chèn](../../assets/vol1/diag_02_2_3_cyclic_insert.png)

Tương tự trong trường hợp xóa, trong đó `P` mang giá trị của `T` trước thao tác và chúng ta giả sử rằng $\texttt{P} \ne \Lambda$, ta có $\texttt{Y} \leftarrow \texttt{INFO(P)}$ và

![Hoán vị vòng quanh cho phép xóa](../../assets/vol1/diag_02_2_3_cyclic_delete.png)

Thực tế rằng phép hoán vị có tính chất vòng quanh không thực sự là một vấn đề đáng bận tâm, bởi vì *bất kỳ* hoán vị nào của ba phần tử mà làm dịch chuyển mọi phần tử thì đều là hoán vị vòng quanh. Điểm quan trọng đúng hơn nằm ở chỗ có đúng ba liên kết được hoán vị trong những thao tác này.

Các thuật toán chèn và xóa của $(8)$ và $(9)$ đã được mô tả cho các ngăn xếp, nhưng chúng áp dụng tổng quát hơn nhiều cho việc chèn và xóa trong *bất kỳ* danh sách tuyến tính nào. Chẳng hạn, phép chèn được thực hiện ngay trước nút được trỏ tới bởi biến liên kết `T`. Việc chèn mục $2\frac{1}{2}$ trong $(2)$ ở trên sẽ được thực hiện bằng cách sử dụng thao tác $(8)$ với $\texttt{T} = \texttt{LINK(LINK(FIRST))}$.

Cấp phát liên kết áp dụng một cách đặc biệt thuận tiện cho các hàng đợi. Trong trường hợp này, dễ thấy rằng các liên kết nên chạy từ đầu hàng đợi về phía cuối hàng đợi, sao cho khi một nút bị lấy ra khỏi đầu hàng đợi, nút đầu hàng mới sẽ được chỉ định trực tiếp. Chúng ta sẽ sử dụng các con trỏ `F` và `R`, trỏ tới đầu và cuối hàng đợi:

![Hàng đợi liên kết (12)](../../assets/vol1/eq_02_2_3_12_linked_queue.png)

Ngoại trừ `R`, sơ đồ này về mặt trừu tượng giống hệt với Hình 5 ở trang 258.

<!-- [Vol. 1 | Book Page 260 | PDF Page 276] -->

Bất cứ khi nào thiết kế cách bố trí của một danh sách, điều quan trọng là phải chỉ định cẩn thận tất cả các điều kiện, đặc biệt là cho trường hợp khi danh sách rỗng. Một trong những lỗi lập trình phổ biến nhất liên quan đến cấp phát liên kết là không xử lý đúng đắn các danh sách rỗng; lỗi phổ biến còn lại là quên thay đổi một số liên kết khi một cấu trúc đang được thao tác. Để tránh loại lỗi thứ nhất, chúng ta phải luôn kiểm tra kỹ các "điều kiện biên". Để tránh mắc loại lỗi thứ hai, sẽ rất hữu ích nếu vẽ các sơ đồ "trước và sau" rồi so sánh chúng, nhằm thấy rõ những liên kết nào phải thay đổi.

Chúng ta hãy minh họa những nhận xét của đoạn văn trên bằng cách áp dụng chúng vào trường hợp của hàng đợi. Trước hết hãy xét thao tác chèn: Nếu $(12)$ là tình huống trước khi chèn, thì bức tranh sau khi chèn vào cuối hàng đợi phải là

![Chèn vào hàng đợi (13)](../../assets/vol1/eq_02_2_3_13_queue_insert.png)

(Ký hiệu được dùng ở đây ngụ ý rằng một nút mới đã được lấy từ danh sách `AVAIL`.) Việc so sánh $(12)$ và $(13)$ chỉ cho chúng ta cách tiến hành khi chèn thông tin `Y` vào cuối hàng đợi:

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \quad \texttt{INFO(P)} \leftarrow \texttt{Y}, \quad \texttt{LINK(P)} \leftarrow \Lambda, \quad \texttt{LINK(R)} \leftarrow \texttt{P}, \quad \texttt{R} \leftarrow \texttt{P}. \tag{14}$$

Bây giờ chúng ta hãy xét tình huống "biên" khi hàng đợi rỗng: Trong trường hợp này, tình huống trước khi chèn vẫn chưa được xác định, còn tình huống "sau khi chèn" là

![Hàng đợi sau khi chèn vào hàng đợi rỗng (15)](../../assets/vol1/eq_02_2_3_15_queue_empty_insert.png)

Rất mong muốn làm sao để các thao tác $(14)$ cũng áp dụng được trong trường hợp này, ngay cả khi việc chèn vào một hàng đợi rỗng có nghĩa là chúng ta phải thay đổi *cả* `F` lẫn `R`, chứ không chỉ `R`. Chúng ta thấy rằng $(14)$ sẽ hoạt động đúng đắn nếu $\texttt{R} = \texttt{LOC(F)}$ khi hàng đợi rỗng, *giả sử rằng $\texttt{F} \equiv \texttt{LINK(LOC(F))}$; giá trị của biến $\texttt{F}$ phải được lưu trữ trong trường $\texttt{LINK}$ của vị trí của nó* thì ý tưởng này mới hoạt động được. Để giúp cho việc kiểm tra một hàng đợi rỗng đạt hiệu quả cao nhất có thể, chúng ta sẽ đặt $\texttt{F} = \Lambda$ trong trường hợp này. Do đó, chính sách của chúng ta là

$$\textit{một hàng đợi rỗng được biểu diễn bởi } \texttt{F} = \Lambda \textit{ và } \texttt{R} = \texttt{LOC(F)}.$$

Nếu các thao tác $(14)$ được áp dụng dưới những hoàn cảnh này, chúng ta sẽ thu được $(15)$.

Thao tác xóa cho hàng đợi được suy ra theo cách tương tự. Nếu $(12)$ là tình huống trước khi xóa, thì tình huống sau đó là

![Xóa khỏi hàng đợi (16)](../../assets/vol1/eq_02_2_3_16_queue_delete.png)

Đối với các điều kiện biên, chúng ta phải đảm bảo rằng thao tác xóa hoạt động đúng khi hàng đợi rỗng cả trước hoặc sau thao tác đó. Những

<!-- [Vol. 1 | Book Page 261 | PDF Page 277] -->

cân nhắc này dẫn chúng ta tới cách thức sau đây để thực hiện việc xóa khỏi hàng đợi nói chung:

$$\begin{aligned}
&\text{Nếu } \texttt{F} = \Lambda\text{, thì } \texttt{UNDERFLOW}; \\
&\text{ngược lại đặt } \texttt{P} \leftarrow \texttt{F},\; \texttt{F} \leftarrow \texttt{LINK(P)},\; \texttt{Y} \leftarrow \texttt{INFO(P)},\; \texttt{AVAIL} \Leftarrow \texttt{P}, \\
&\qquad\qquad\qquad\qquad\qquad\qquad\text{và nếu } \texttt{F} = \Lambda\text{, thì đặt } \texttt{R} \leftarrow \texttt{LOC(F)}.
\end{aligned} \tag{17}$$

Hãy chú ý rằng `R` phải được thay đổi khi hàng đợi trở nên rỗng; đây chính xác là kiểu "điều kiện biên" mà chúng ta phải luôn lưu tâm theo dõi.

Những gợi ý này không phải là cách duy nhất để biểu diễn các hàng đợi theo kiểu liên kết tuyến tính; bài tập 30 mô tả một phương án thay thế có phần tự nhiên hơn, và chúng ta sẽ đưa ra các phương pháp khác ở phần sau của chương này. Thật vậy, không có thao tác nào ở trên được quy định như là cách thức duy nhất để làm một việc gì đó; chúng được đưa ra làm ví dụ về những phương tiện cơ bản khi thao tác với các danh sách liên kết. Độc giả nào mới chỉ có một chút kinh nghiệm trước đó với những kỹ thuật như vậy sẽ thấy rất hữu ích nếu đọc lại mục này từ đầu cho tới đây trước khi đi tiếp.

Cho đến lúc này trong chương này, chúng ta đã thảo luận cách thực hiện một số thao tác nhất định trên các bảng, nhưng các cuộc thảo luận của chúng ta luôn mang tính "trừu tượng", theo nghĩa là chúng ta chưa từng trưng ra các chương trình thực tế mà trong đó những kỹ thuật cụ thể này tỏ ra hữu ích. Người ta thường không có động lực để nghiên cứu sự trừu tượng hóa của một bài toán cho đến khi họ đã thấy đủ nhiều các trường hợp cụ thể của bài toán đó để khơi dậy sự quan tâm của mình. Các thao tác được thảo luận cho đến nay — thao tác trên các danh sách thông tin có kích thước thay đổi bằng cách chèn và xóa, cùng việc sử dụng các bảng như ngăn xếp hoặc hàng đợi — có phạm vi ứng dụng rộng rãi đến mức hy vọng rằng độc giả đã bắt gặp chúng đủ thường xuyên để công nhận tầm quan trọng của chúng. Nhưng bây giờ chúng ta sẽ rời khỏi lãnh địa của sự trừu tượng khi bắt đầu nghiên cứu một loạt các ví dụ thực tế quan trọng về những kỹ thuật của chương này.

Ví dụ đầu tiên của chúng ta là một bài toán được gọi là *sắp xếp tôpô* (*topological sorting*), vốn là một quá trình quan trọng cần thiết trong mối liên hệ với các bài toán mạng, với cái gọi là biểu đồ PERT, và thậm chí với cả ngôn ngữ học; trên thực tế, nó có tiềm năng ứng dụng bất cứ khi nào chúng ta gặp một bài toán liên quan đến một *thứ tự bộ phận* (*partial ordering*). Một thứ tự bộ phận của một tập hợp $S$ là một quan hệ giữa các đối tượng của $S$, mà chúng ta có thể ký hiệu bằng biểu tượng "$\preceq$", thỏa mãn các tính chất sau đây đối với mọi đối tượng $x$, $y$, và $z$ (không nhất thiết phân biệt) trong $S$:

- i) Nếu $x \preceq y$ và $y \preceq z$, thì $x \preceq z$. (Tính bắc cầu.)
- ii) Nếu $x \preceq y$ và $y \preceq x$, thì $x = y$. (Tính phản đối xứng.)
- iii) $x \preceq x$. (Tính phản xạ.)

Ký hiệu $x \preceq y$ có thể được đọc là "$x$ đi trước hoặc bằng $y$." Nếu $x \preceq y$ và $x \ne y$, ta viết $x \prec y$ và nói "$x$ đi trước $y$." Dễ thấy từ (i), (ii), và (iii) rằng ta luôn có

- $\text{i}')$ Nếu $x \prec y$ và $y \prec z$, thì $x \prec z$. (Tính bắc cầu.)
- $\text{ii}')$ Nếu $x \prec y$, thì $y \not\prec x$. (Tính bất đối xứng.)
- $\text{iii}')$ $x \not\prec x$. (Tính hoàn toàn không phản xạ.)

<!-- [Vol. 1 | Book Page 262 | PDF Page 278] -->

Quan hệ được ký hiệu bởi $y \not\prec x$ có nghĩa là "$y$ không đi trước $x$." Nếu chúng ta bắt đầu với một quan hệ $\prec$ thỏa mãn các tính chất $(\text{i}')$, $(\text{ii}')$, và $(\text{iii}')$, chúng ta có thể đảo ngược quá trình ở trên và định nghĩa $x \preceq y$ nếu $x \prec y$ hoặc $x = y$; khi đó các tính chất (i), (ii), và (iii) đều đúng. Do đó chúng ta có thể coi các tính chất (i), (ii), (iii) hoặc các tính chất $(\text{i}')$, $(\text{ii}')$, $(\text{iii}')$ là định nghĩa của thứ tự bộ phận. Hãy chú ý rằng tính chất $(\text{ii}')$ thực chất là một hệ quả của $(\text{i}')$ và $(\text{iii}')$, mặc dù (ii) không suy ra được từ (i) và (iii).

Các thứ tự bộ phận xuất hiện khá thường xuyên trong đời sống hàng ngày cũng như trong toán học. Lấy ví dụ từ toán học, chúng ta có thể kể đến quan hệ $x \le y$ giữa các số thực $x$ và $y$; quan hệ $x \subseteq y$ giữa các tập hợp đối tượng; quan hệ $x \backslash y$ ($x$ là ước của $y$) giữa các số nguyên dương. Trong trường hợp của các mạng PERT, $S$ là một tập hợp các công việc phải được thực hiện, và quan hệ "$x \prec y$" có nghĩa là "$x$ phải được làm xong trước $y$."

![Hình 6. Một thứ tự bộ phận.](../../assets/vol1/fig_02_06_partial_ordering.png)

Tự nhiên chúng ta sẽ giả sử rằng $S$ là một tập hợp hữu hạn, vì chúng ta muốn làm việc với $S$ bên trong máy tính. Một thứ tự bộ phận trên một tập hợp hữu hạn luôn có thể được minh họa bằng cách vẽ một sơ đồ chẳng hạn như Hình 6, trong đó các đối tượng được biểu diễn bằng những chiếc hộp nhỏ và quan hệ được biểu diễn bằng các mũi tên nối giữa những chiếc hộp này; $x \prec y$ có nghĩa là có một đường đi từ hộp mang nhãn $x$ tới hộp $y$ đi theo chiều của các mũi tên. Tính chất (ii) của thứ tự bộ phận có nghĩa là *không có các chu trình khép kín* (không có các đường đi tự khép kín lại chính nó) trong sơ đồ. Nếu vẽ thêm một mũi tên từ 4 tới 1 trong Hình 6, chúng ta sẽ không còn có một thứ tự bộ phận nữa.

Bài toán sắp xếp tôpô là *nhúng thứ tự bộ phận vào trong một thứ tự tuyến tính*; nghĩa là sắp xếp các đối tượng thành một dãy tuyến tính $a_1 a_2 \dots a_n$ sao cho bất cứ khi nào $a_j \prec a_k$, ta đều có $j < k$. Về mặt đồ họa, điều này có nghĩa là các hộp phải được sắp xếp lại thành một hàng sao cho tất cả các mũi tên đều hướng sang bên phải (xem Hình 7). Không phải hiển nhiên ngay lập tức mà thấy được rằng một sự sắp xếp lại như vậy luôn khả thi trong mọi trường hợp, mặc dù chắc chắn không thể thực hiện được sự sắp xếp lại đó nếu có mặt bất kỳ chu trình nào. Do đó, thuật toán mà chúng ta sắp đưa ra thú vị không chỉ bởi vì nó thực hiện một thao tác hữu ích, mà còn bởi vì nó chứng minh rằng thao tác này *luôn thực hiện được* đối với mọi thứ tự bộ phận.

Lấy một ví dụ về sắp xếp tôpô, hãy tưởng tượng một bảng thuật ngữ lớn chứa định nghĩa của các thuật ngữ kỹ thuật. Chúng ta có thể viết $w_2 \prec w_1$ nếu định nghĩa của từ $w_1$

<!-- [Vol. 1 | Book Page 263 | PDF Page 279] -->

![Hình 7. Quan hệ thứ tự của Hình 6 sau khi sắp xếp tôpô.](../../assets/vol1/fig_02_07_topological_order.png)

phụ thuộc trực tiếp hoặc gián tiếp vào định nghĩa của từ $w_2$. Quan hệ này là một thứ tự bộ phận miễn là không có những định nghĩa "vòng quanh". Bài toán sắp xếp tôpô trong trường hợp này là *tìm một cách sắp xếp các từ trong bảng thuật ngữ sao cho không có thuật ngữ nào được sử dụng trước khi nó được định nghĩa*. Những bài toán tương tự cũng nảy sinh khi viết các chương trình xử lý các khai báo trong một số hợp ngữ và ngôn ngữ biên dịch; chúng cũng nảy sinh khi viết sổ tay hướng dẫn sử dụng mô tả một ngôn ngữ máy tính hoặc khi viết sách giáo khoa về các cấu trúc thông tin.

Có một cách rất đơn giản để thực hiện việc sắp xếp tôpô: Chúng ta bắt đầu bằng cách lấy một đối tượng không có bất kỳ đối tượng nào khác đi trước nó trong thứ tự. Đối tượng này có thể được đặt ở vị trí đầu tiên trong đầu ra. Bây giờ chúng ta xóa đối tượng này khỏi tập hợp $S$; tập hợp còn lại vẫn được sắp thứ tự bộ phận, và quá trình đó có thể được lặp lại cho đến khi toàn bộ tập hợp đã được sắp xếp xong. Chẳng hạn, trong Hình 6 chúng ta có thể bắt đầu bằng cách lấy ra 1 hoặc 9; sau khi 1 đã được lấy ra, 3 có thể được lấy tiếp, và cứ thế. Cách duy nhất mà thuật toán này có thể thất bại là khi có một tập hợp khác rỗng được sắp thứ tự bộ phận mà trong đó mọi phần tử đều có một phần tử khác đi trước nó; bởi vì trong một trường hợp như vậy, thuật toán sẽ không tìm thấy gì để làm. Nhưng nếu mọi phần tử đều có một phần tử khác đi trước, thì chúng ta có thể xây dựng một dãy dài tùy ý $b_1, b_2, b_3, \dots$ trong đó $b_{j+1} \prec b_j$. Vì $S$ hữu hạn, ta buộc phải có $b_j = b_k$ với $j < k$ nào đó; nhưng điều này kéo theo $b_k \preceq b_{j+1}$, mâu thuẫn với (ii).

Để cài đặt quá trình này một cách hiệu quả bằng máy tính, chúng ta cần sẵn sàng thực hiện các thao tác đã mô tả ở trên, cụ thể là xác định vị trí của những đối tượng không có đối tượng nào khác đi trước, và xóa chúng khỏi tập hợp. Việc cài đặt của chúng ta cũng chịu ảnh hưởng bởi các đặc tính vào và ra mong muốn. Chương trình tổng quát nhất sẽ chấp nhận các tên bằng chữ cái cho các đối tượng và cho phép sắp xếp những tập hợp đối tượng khổng lồ — nhiều hơn mức có thể chứa vừa trong bộ nhớ máy tính cùng một lúc. Tuy nhiên, những sự phức tạp như vậy sẽ làm lu mờ những điểm chính mà chúng ta đang cố gắng trình bày ở đây; việc xử lý dữ liệu chữ cái có thể được thực hiện hiệu quả bằng cách sử dụng các phương pháp của Chương 6, còn việc xử lý các mạng lớn được để lại như một dự án thú vị dành cho độc giả.

Do đó, chúng ta sẽ giả sử rằng các đối tượng cần sắp xếp được đánh số từ $1$ đến $n$ theo thứ tự bất kỳ. Đầu vào của chương trình sẽ nằm trên ổ băng từ 1: Mỗi bản ghi băng từ chứa 50 cặp số, trong đó cặp $(j, k)$ có nghĩa là đối tượng $j$ đi trước đối tượng $k$. Tuy nhiên, cặp đầu tiên là $(0, n)$, trong đó $n$ là số lượng đối tượng. Cặp $(0, 0)$ kết thúc dữ liệu đầu vào. Chúng ta sẽ giả sử rằng $n$ cộng với số lượng các cặp quan hệ sẽ nằm vừa vặn thoải mái trong bộ nhớ; và chúng ta sẽ giả sử rằng không cần phải kiểm tra tính hợp lệ của dữ liệu đầu vào. Đầu ra sẽ là các số hiệu của các đối tượng theo thứ tự đã sắp xếp, theo sau bởi số 0, trên ổ băng từ 2.

<!-- [Vol. 1 | Book Page 264 | PDF Page 280] -->

Lấy một ví dụ về dữ liệu đầu vào, chúng ta có thể có các cặp

$$9 \prec 2, \; 3 \prec 7, \; 7 \prec 5, \; 5 \prec 8, \; 8 \prec 6, \; 4 \prec 6, \; 1 \prec 3, \; 7 \prec 4, \; 9 \prec 5, \; 2 \prec 8. \tag{18}$$

Không cần thiết phải đưa ra nhiều cặp hơn số lượng cần để đặc trưng hóa thứ tự bộ phận mong muốn. Như vậy, các quan hệ bổ sung chẳng hạn như $9 \prec 8$ (vốn có thể được suy ra từ $9 \prec 5$ và $5 \prec 8$) có thể được lược bỏ hoặc thêm vào dữ liệu đầu vào mà không gây hại gì. Nhìn chung, chỉ cần đưa ra các cặp tương ứng với các mũi tên trên một sơ đồ như Hình 6 là đủ.

Thuật toán dưới đây sử dụng một bảng tuần tự $\texttt{X}[1], \texttt{X}[2], \dots, \texttt{X}[n]$, và mỗi nút $\texttt{X}[k]$ có dạng

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{COUNT}[k] & \texttt{TOP}[k] \\
\hline
\end{array}\,.$$

Ở đây $\texttt{COUNT}[k]$ là *số lượng các phần tử tiền nhiệm trực tiếp* của đối tượng $k$ (số lượng các cặp $j \prec k$ đã xuất hiện trong đầu vào), và $\texttt{TOP}[k]$ là một liên kết trỏ tới điểm bắt đầu của *danh sách các phần tử kế nhiệm trực tiếp* của đối tượng $k$. Danh sách sau này chứa các mục có định dạng

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{SUC} & \texttt{NEXT} \\
\hline
\end{array}\,,$$

trong đó `SUC` là một phần tử kế nhiệm trực tiếp của $k$ và `NEXT` là mục tiếp theo của danh sách. Để minh họa cho các quy ước này, Hình 8 hiển thị sơ đồ nội dung của bộ nhớ tương ứng với đầu vào $(18)$.

![Hình 8. Biểu diễn máy tính của Hình 6 tương ứng với các quan hệ (18).](../../assets/vol1/fig_02_08_computer_rep_fig6.png)

Sử dụng cách bố trí bộ nhớ này, không khó để xây dựng nên thuật toán. Chúng ta muốn xuất ra các nút có trường `COUNT` bằng không, sau đó giảm trường `COUNT` của tất cả các phần tử kế nhiệm của những nút đó đi một đơn vị. Mẹo ở đây là tránh thực hiện bất kỳ việc "tìm kiếm" nào đối với các nút có trường `COUNT` bằng không, và điều này có thể làm được bằng cách duy trì một hàng đợi chứa những nút đó. Các liên kết cho hàng đợi này được giữ ngay trong trường `COUNT`, vốn đến lúc này đã hoàn thành mục đích trước đó của nó; để rõ ràng trong thuật toán dưới đây, chúng ta sử dụng ký hiệu $\texttt{QLINK}[k]$ để thay cho $\texttt{COUNT}[k]$ khi trường đó không còn được dùng để lưu số đếm nữa.

<!-- [Vol. 1 | Book Page 265 | PDF Page 281] -->

**Thuật toán T** (*Sắp xếp tôpô*). Thuật toán này đọc vào các cặp quan hệ $j \prec k$, cho biết rằng đối tượng $j$ đi trước đối tượng $k$ trong một thứ tự bộ phận nào đó, giả sử rằng $1 \le j, k \le n$. Đầu ra là tập hợp $n$ đối tượng được nhúng vào thứ tự tuyến tính. Các bảng nội bộ được sử dụng là: $\texttt{QLINK}[0]$, $\texttt{COUNT}[1] = \texttt{QLINK}[1]$, $\texttt{COUNT}[2] = \texttt{QLINK}[2]$, $\dots$, $\texttt{COUNT}[n] = \texttt{QLINK}[n]$; $\texttt{TOP}[1], \texttt{TOP}[2], \dots, \texttt{TOP}[n]$; một kho lưu trữ với một nút cho mỗi quan hệ đầu vào cùng các trường `SUC` và `NEXT` như đã hiển thị ở trên; `P`, một biến liên kết dùng để quy chiếu tới các nút trong kho lưu trữ; `F` và `R`, các biến nhận giá trị nguyên dùng để quy chiếu tới đầu và cuối của một hàng đợi mà các liên kết của nó nằm trong bảng `QLINK`; và `N`, một biến đếm xem còn bao nhiêu đối tượng chưa được xuất ra.

- **T1.** [Khởi tạo.] Đọc vào giá trị của $n$. Đặt $\texttt{COUNT}[k] \leftarrow 0$ và $\texttt{TOP}[k] \leftarrow \Lambda$ với $1 \le k \le n$. Đặt $\texttt{N} \leftarrow n$.
- **T2.** [Quan hệ tiếp theo.] Lấy quan hệ tiếp theo "$j \prec k$" từ đầu vào; tuy nhiên, nếu đầu vào đã hết, chuyển sang T4.
- **T3.** [Ghi nhận quan hệ.] Tăng $\texttt{COUNT}[k]$ thêm một đơn vị. Đặt

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \quad \texttt{SUC(P)} \leftarrow k, \quad \texttt{NEXT(P)} \leftarrow \texttt{TOP}[j], \quad \texttt{TOP}[j] \leftarrow \texttt{P}.$$

(Đây là thao tác $(8)$.) Quay lại bước T2.

- **T4.** [Quét tìm các số không.] (Tại thời điểm này, chúng ta đã hoàn thành pha nhập dữ liệu; đầu vào $(18)$ giờ đây đã được biến đổi thành biểu diễn máy tính như trong Hình 8. Công việc tiếp theo là khởi tạo hàng đợi đầu ra, được liên kết với nhau trong trường `QLINK`.) Đặt $\texttt{R} \leftarrow 0$ và $\texttt{QLINK}[0] \leftarrow 0$. Với $1 \le k \le n$, kiểm tra $\texttt{COUNT}[k]$, và nếu nó bằng không, đặt $\texttt{QLINK}[\texttt{R}] \leftarrow k$ và $\texttt{R} \leftarrow k$. Sau khi đã thực hiện việc này cho mọi $k$, đặt $\texttt{F} \leftarrow \texttt{QLINK}[0]$ (nơi sẽ chứa giá trị $k$ đầu tiên bắt gặp mà tại đó $\texttt{COUNT}[k]$ bằng không).
- **T5.** [Xuất phần tử đầu hàng đợi.] Xuất giá trị của `F`. Nếu $\texttt{F} = 0$, chuyển sang T8; ngược lại, đặt $\texttt{N} \leftarrow \texttt{N} - 1$, và đặt $\texttt{P} \leftarrow \texttt{TOP}[\texttt{F}]$. (Vì hai bảng `QLINK` và `COUNT` chồng lên nhau, ta có $\texttt{QLINK}[\texttt{R}] = 0$; do đó điều kiện $\texttt{F} = 0$ xảy ra khi hàng đợi rỗng.)
- **T6.** [Xóa bỏ các quan hệ.] Nếu $\texttt{P} = \Lambda$, chuyển sang T7. Ngược lại, giảm $\texttt{COUNT}[\texttt{SUC(P)}]$ đi một đơn vị, và nếu nhờ đó nó giảm xuống bằng không, đặt $\texttt{QLINK}[\texttt{R}] \leftarrow \texttt{SUC(P)}$ và $\texttt{R} \leftarrow \texttt{SUC(P)}$. Đặt $\texttt{P} \leftarrow \texttt{NEXT(P)}$ và lặp lại bước này. (Chúng ta đang loại bỏ mọi quan hệ có dạng "$\texttt{F} \prec k$" với $k$ nào đó ra khỏi hệ thống, và đưa các nút mới vào hàng đợi khi tất cả các phần tử tiền nhiệm của chúng đã được xuất ra.)
- **T7.** [Lấy ra khỏi hàng đợi.] Đặt $\texttt{F} \leftarrow \texttt{QLINK}[\texttt{F}]$ và quay lại bước T5.
- **T8.** [Kết thúc quá trình.] Thuật toán kết thúc. Nếu $\texttt{N} = 0$, chúng ta đã xuất ra tất cả các số hiệu đối tượng theo đúng "thứ tự tôpô" mong muốn, theo sau bởi một số không. Ngược lại, `N` số hiệu đối tượng vẫn chưa được xuất ra có chứa một chu trình, vi phạm giả thuyết về thứ tự bộ phận. (Xem bài tập 23 về một thuật toán in ra nội dung của một chu trình như vậy.) $\blacksquare$

Độc giả sẽ thấy rất hữu ích nếu chạy thử bằng tay thuật toán này trên đầu vào $(18)$. Thuật toán T cho thấy sự phối hợp nhịp nhàng giữa kỹ thuật bộ nhớ tuần tự và kỹ thuật

<!-- [Vol. 1 | Book Page 266 | PDF Page 282] -->

bộ nhớ liên kết. Bộ nhớ tuần tự được sử dụng cho bảng chính $\texttt{X}[1], \dots, \texttt{X}[n]$, nơi chứa các mục $\texttt{COUNT}[k]$ và $\texttt{TOP}[k]$, bởi vì chúng ta muốn thực hiện các tham chiếu tới những phần "ngẫu nhiên" của bảng này ở bước T3. (Tuy nhiên, nếu đầu vào là chữ cái, một kiểu bảng khác sẽ được sử dụng để tìm kiếm nhanh hơn, như trong Chương 6.) Bộ nhớ liên kết được sử dụng cho các bảng "phần tử kế nhiệm trực tiếp", vì những mục bảng đó không có thứ tự cụ thể nào trong đầu vào. Hàng đợi gồm các nút đang chờ được xuất ra được lưu giữ ngay bên trong bảng tuần tự bằng cách liên kết các nút lại với nhau theo thứ tự xuất ra. Việc liên kết này được thực hiện bằng chỉ số bảng thay vì bằng địa chỉ; nói cách khác, khi phần tử đầu hàng đợi là $\texttt{X}[k]$, ta có $\texttt{F} = k$ thay vì $\texttt{F} = \texttt{LOC(X}[k]\texttt{)}$. Các thao tác hàng đợi được sử dụng trong các bước T4, T6, và T7 không giống hệt với các thao tác trong $(14)$ và $(17)$, vì chúng ta đang tận dụng các tính chất đặc biệt của hàng đợi trong hệ thống này; không có nút nào cần phải được tạo mới hoặc hoàn trả về không gian khả dụng trong suốt phần này của thuật toán.

Việc viết mã cho Thuật toán T bằng hợp ngữ `MIX` có thêm một vài điểm đáng chú ý. Vì không có phép xóa nào khỏi các bảng được thực hiện trong thuật toán (bởi không có vùng lưu trữ nào cần phải được giải phóng để dùng lại về sau), nên thao tác $\texttt{P} \Leftarrow \texttt{AVAIL}$ có thể được thực hiện theo một cách cực kỳ đơn giản, như được hiển thị ở dòng 19 và 32 dưới đây; chúng ta không cần duy trì bất kỳ kho bộ nhớ liên kết nào, và có thể chọn các nút mới một cách liên tiếp. Chương trình bao gồm đầy đủ việc nhập và xuất với băng từ, tuân theo các quy ước đã nêu ở trên, nhưng kỹ thuật đệm (*buffering*) được lược bỏ để cho đơn giản. Độc giả sẽ không thấy quá khó khăn khi theo dõi chi tiết mã lệnh trong chương trình này, vì nó tương ứng trực tiếp với Thuật toán T. Việc sử dụng hiệu quả các thanh ghi chỉ số, vốn là một khía cạnh quan trọng của xử lý bộ nhớ liên kết, được minh họa rõ nét tại đây.

**Chương trình T** (*Sắp xếp tôpô*). Trong chương trình này, cần lưu ý các tương đương sau đây: $\text{rI6} \equiv \texttt{N}$, $\text{rI5} \equiv \text{con trỏ vùng đệm}$, $\text{rI4} \equiv k$, $\text{rI3} \equiv j \text{ và } \texttt{R}$, $\text{rI2} \equiv \texttt{AVAIL} \text{ và } \texttt{P}$, $\text{rI1} \equiv \texttt{F}$, $\texttt{TOP}[j] \equiv \texttt{X} + j\text{(4:5)}$, $\texttt{COUNT}[j] \equiv \texttt{QLINK}[k] \equiv \texttt{X} + k\text{(2:3)}$.

```mixal
01 * VÙNG ĐỆM VÀ ĐỊNH NGHĨA CÁC TRƯỜNG
02 COUNT    EQU  2:3                    Định nghĩa tên ký hiệu
03 QLINK    EQU  2:3                      của các trường
04 TOP      EQU  4:5
05 SUC      EQU  2:3
06 NEXT     EQU  4:5
07 TAPEIN   EQU  1                      Đầu vào nằm trên ổ băng từ 1
08 TAPEOUT  EQU  2                      Đầu ra nằm trên ổ băng từ 2
09 BUFFER   ORIG *+100                  Vùng đệm băng từ
10          CON  -1                     Phần tử cầm canh ở cuối vùng đệm
11 * PHA NHẬP DỮ LIỆU
12 TOPSORT  IN   BUFFER(TAPEIN)   1     T1. Khởi tạo. Đọc vào khối băng từ
13          JBUS *(TAPEIN)                đầu tiên; chờ hoàn tất.
14 1H       LD6  BUFFER+1         1     N <- n.
15          ENT4 0,6              1
16          STZ  X,4              n+1   Đặt COUNT[k] <- 0 và TOP[k] <- Lambda,
17          DEC4 1                n+1     với 0 <= k <= n.
18          J4NN *-2              n+1   (Chuẩn bị trước QLINK[0] <- 0 ở bước T4.)
19          ENT2 X,6              1     Kho lưu trữ khả dụng bắt đầu sau X[n].
```

<!-- [Vol. 1 | Book Page 267 | PDF Page 283] -->

![Hình 9. Sắp xếp tôpô.](../../assets/vol1/fig_02_09_topological_sorting.png)

```mixal
20          ENT5 BUFFER+2         1     Chuẩn bị đọc cặp đầu tiên (j, k).
21 2H       LD3  0,5              m+b   T2. Quan hệ tiếp theo.
22          J3P  3F               m+b   Có phải j > 0?
23          J3Z  4F               b     Đầu vào đã hết chưa?
24          IN   BUFFER(TAPEIN)   b-1   Gặp cầm canh; đọc khối băng từ
25          JBUS *(TAPEIN)                khác, chờ hoàn tất.
26          ENT5 BUFFER           b-1   Đặt lại con trỏ vùng đệm.
27          JMP  2B               b-1
28 3H       LD4  1,5              m     T3. Ghi nhận quan hệ.
29          LDA  X,4(COUNT)       m     COUNT[k]
30          INCA 1                m       + 1
31          STA  X,4(COUNT)       m       -> COUNT[k].
32          INC2 1                m     AVAIL <- AVAIL + 1.
33          LDA  X,3(TOP)         m     TOP[j]
34          STA  0,2(NEXT)        m       -> NEXT(P).
35          ST4  0,2(SUC)         m     k -> SUC(P).
36          ST2  X,3(TOP)         m     P -> TOP[j].
37          INC5 2                m     Tăng con trỏ vùng đệm.
38          JMP  2B               m
39 4H       IOC  0(TAPEIN)        1     Tua lại băng từ đầu vào.
40          ENT4 0,6              1     T4. Quét tìm các số không. k <- n.
41          ENT5 -100             1     Đặt lại con trỏ vùng đệm cho đầu ra.
42          ENT3 0                1     R <- 0.
43 4H       LDA  X,4(COUNT)       n     Kiểm tra COUNT[k].
44          JAP  *+3              n     Nó có khác không?
45          ST4  X,3(QLINK)       a     QLINK[R] <- k.
46          ENT3 0,4              a     R <- k.
47          DEC4 1                n
48          J4P  4B               n     n >= k >= 1.
```

<!-- [Vol. 1 | Book Page 268 | PDF Page 284] -->

```mixal
49 * PHA SẮP XẾP
50          LD1  X(QLINK)         1     F <- QLINK[0].
51 5H       JBUS *(TAPEOUT)             T5. Xuất phần tử đầu hàng đợi.
52          ST1  BUFFER+100,5     n+1   Lưu F vào vùng đệm.
53          J1Z  8F               n+1   Có phải F bằng không?
54          INC5 1                n     Tiến con trỏ vùng đệm.
55          J5N  *+3              n     Kiểm tra xem vùng đệm đã đầy chưa.
56          OUT  BUFFER(TAPEOUT)  c-1   Nếu đầy, xuất một khối băng từ.
57          ENT5 -100             c-1   Đặt lại con trỏ vùng đệm.
58          DEC6 1                n     N <- N - 1.
59          LD2  X,1(TOP)         n     P <- TOP[F].
60          J2Z  7F               n     T6. Xóa bỏ các quan hệ.
61 6H       LD4  0,2(SUC)         m     rI4 <- SUC(P).
62          LDA  X,4(COUNT)       m     COUNT[rI4]
63          DECA 1                m       - 1
64          STA  X,4(COUNT)       m       -> COUNT[rI4].
65          JAP  *+3              m     Đã giảm về không chưa?
66          ST4  X,3(QLINK)       n-a   Nếu rồi, đặt QLINK[R] <- rI4.
67          ENT3 0,4              n-a   R <- rI4.
68          LD2  0,2(NEXT)        m     P <- NEXT(P).
69          J2P  6B               m     Nếu P != Lambda, lặp lại.
70 7H       LD1  X,1(QLINK)       n     T7. Lấy ra khỏi hàng đợi.
71          JMP  5B               n     F <- QLINK(F), chuyển sang T5.
72 8H       OUT  BUFFER(TAPEOUT)  1     T8. Kết thúc quá trình.
73          IOC  0(TAPEOUT)       1     Xuất khối cuối cùng và tua lại.
74          HLT  0,6              1     Dừng, hiển thị N trên bảng điều khiển.
75 X        END  TOPSORT                Điểm bắt đầu vùng bảng  _
```

Việc phân tích Thuật toán T khá đơn giản với sự trợ giúp của định luật Kirchhoff; thời gian thực thi có dạng xấp xỉ $c_1 m + c_2 n$, trong đó $m$ là số lượng quan hệ đầu vào, $n$ là số lượng đối tượng, còn $c_1$ và $c_2$ là các hằng số. Thật khó tưởng tượng ra một thuật toán nào nhanh hơn cho bài toán này! Các đại lượng chính xác trong phép phân tích được cho kèm theo Chương trình T ở trên, trong đó $a =$ số lượng đối tượng không có phần tử tiền nhiệm, $b =$ số lượng bản ghi băng từ ở đầu vào $= \lceil (m + 2)/50 \rceil$, và $c =$ số lượng bản ghi băng từ ở đầu ra $= \lceil (n + 1)/100 \rceil$. Không tính các thao tác vào-ra, tổng thời gian chạy trong trường hợp này chỉ là $(32m + 24n + 7b + 2c + 16)u$.

Một kỹ thuật sắp xếp tôpô tương tự như Thuật toán T (nhưng không có tính năng quan trọng là các liên kết hàng đợi) được công bố lần đầu tiên bởi A. B. Kahn, *CACM* **5** (1962), 558–562. Sự kiện rằng việc sắp xếp tôpô của một thứ tự bộ phận luôn thực hiện được đã được chứng minh lần đầu tiên trên ấn phẩm bởi E. Szpilrajn, *Fundamenta Mathematicæ* **16** (1930), 386–389; ông đã chứng minh điều đó cho cả các tập hợp vô hạn lẫn các tập hợp hữu hạn, đồng thời đề cập rằng kết quả này vốn đã được một số đồng nghiệp của ông biết đến từ trước.

Mặc dù Thuật toán T hiệu quả như vậy, chúng ta sẽ còn nghiên cứu một thuật toán thậm chí còn tốt hơn nữa cho việc sắp xếp tôpô trong Mục 7.4.1.

---

#### BÀI TẬP

**► 1.** $[10]$ Thao tác $(9)$ để bật một ngăn xếp lên có đề cập tới khả năng xảy ra `UNDERFLOW`; tại sao thao tác $(8)$, đẩy xuống một ngăn xếp, lại không đề cập tới khả năng xảy ra `OVERFLOW`?

<!-- [Vol. 1 | Book Page 269 | PDF Page 285] -->

**2.** $[22]$ Hãy viết một chương trình con `MIX` "đa năng" để thực hiện thao tác chèn, $(10)$. Chương trình con này cần có các đặc tả sau đây (giống như trong Mục 1.4.1):

$$\begin{array}{lll}
\text{Trình tự gọi:} & \texttt{JMP} & \texttt{INSERT} & \text{Nhảy tới chương trình con.} \\
& \texttt{NOP} & \texttt{T} & \text{Vị trí của biến con trỏ} \\
\text{Điều kiện vào:} & \multicolumn{3}{l}{\text{rA} = \text{thông tin sẽ được đưa vào trường \texttt{INFO} của một nút mới.}} \\
\text{Điều kiện thoát:} & \multicolumn{3}{l}{\text{Ngăn xếp có con trỏ là biến liên kết \texttt{T} có nút mới nằm ở}} \\
& \multicolumn{3}{l}{\text{trên đỉnh; } \text{rI1} = \texttt{T}\text{; rI2, rI3 bị thay đổi.}}
\end{array}$$

**3.** $[22]$ Hãy viết một chương trình con `MIX` "đa năng" để thực hiện thao tác xóa, $(11)$. Chương trình con này cần có các đặc tả sau đây:

$$\begin{array}{lll}
\text{Trình tự gọi:} & \texttt{JMP} & \texttt{DELETE} & \text{Nhảy tới chương trình con.} \\
& \texttt{NOP} & \texttt{T} & \text{Vị trí của biến con trỏ} \\
& \texttt{JMP} & \texttt{UNDERFLOW} & \text{Lối thoát thứ nhất, nếu phát hiện \texttt{UNDERFLOW}} \\
\text{Điều kiện vào:} & \multicolumn{3}{l}{\text{Không có}} \\
\text{Điều kiện thoát:} & \multicolumn{3}{l}{\text{Nếu ngăn xếp có con trỏ là biến liên kết \texttt{T} bị rỗng, lối thoát thứ nhất}} \\
& \multicolumn{3}{l}{\text{được chọn; ngược lại nút trên đỉnh của ngăn xếp đó bị xóa, và thoát}} \\
& \multicolumn{3}{l}{\text{tới vị trí thứ ba ngay sau "\texttt{JMP DELETE}". Trong trường hợp sau,}} \\
& \multicolumn{3}{l}{\text{rI1} = \texttt{T} \text{ và rA là nội dung của trường \texttt{INFO} của nút vừa bị xóa.}} \\
& \multicolumn{3}{l}{\text{Trong cả hai trường hợp, rI2 và rI3 đều được chương trình con này sử dụng.}}
\end{array}$$

**4.** $[22]$ Chương trình trong $(10)$ dựa trên thao tác $\texttt{P} \Leftarrow \texttt{AVAIL}$, như đã cho trong $(6)$. Hãy chỉ ra cách viết một chương trình con `OVERFLOW` sao cho, mà không cần *bất kỳ* thay đổi nào trong đoạn mã $(10)$, thao tác $\texttt{P} \Leftarrow \texttt{AVAIL}$ tận dụng được `SEQMIN`, như đã cho bởi $(7)$. Để sử dụng cho mục đích tổng quát, chương trình con của bạn không được làm thay đổi nội dung của bất kỳ thanh ghi nào, ngoại trừ rJ và có thể cả bộ chỉ báo so sánh. Nó phải thoát về vị trí $\text{rJ} - 2$, thay vì rJ như thông thường.

**5.** $[24]$ Các thao tác $(14)$ và $(17)$ mang lại hiệu ứng của một hàng đợi; hãy chỉ ra cách định nghĩa thêm thao tác "chèn vào đầu" để thu được đầy đủ các hành động của một hàng đợi hai đầu hạn chế đầu ra. Làm thế nào có thể định nghĩa thao tác "xóa khỏi cuối" (để chúng ta có được một hàng đợi hai đầu tổng quát)?

**6.** $[21]$ Trong thao tác $(14)$, chúng ta đặt $\texttt{LINK(P)} \leftarrow \Lambda$, trong khi ngay ở lần chèn tiếp theo vào cuối hàng đợi, giá trị của chính trường liên kết này sẽ bị thay đổi. Hãy chỉ ra cách tránh việc đặt $\texttt{LINK(P)}$ trong $(14)$ nếu chúng ta thực hiện một thay đổi đối với phép kiểm tra "$\texttt{F} = \Lambda$" trong $(17)$.

**7.** $[23]$ Hãy thiết kế một thuật toán để "đảo ngược" một danh sách tuyến tính liên kết chẳng hạn như $(1)$, nghĩa là thay đổi các liên kết của nó sao cho các mục xuất hiện theo thứ tự ngược lại. [Chẳng hạn, nếu danh sách $(1)$ bị đảo ngược, chúng ta sẽ có `FIRST` liên kết tới nút chứa mục 5; nút đó sẽ liên kết tới nút chứa mục 4; v.v.] Giả sử rằng các nút có dạng $(3)$.

**8.** $[24]$ Hãy viết một chương trình `MIX` cho bài toán của bài tập 7, cố gắng thiết kế chương trình của bạn hoạt động nhanh nhất có thể.

**9.** $[20]$ Quan hệ nào trong các quan hệ sau đây là một thứ tự bộ phận trên tập hợp $S$ được chỉ định? [*Lưu ý:* Nếu quan hệ "$x \prec y$" được định nghĩa dưới đây, ý định là định nghĩa quan hệ "$x \preceq y \equiv (x \prec y \text{ hoặc } x = y)$," và sau đó xác định xem $\preceq$ có phải là một thứ tự bộ phận hay không.] (a) $S = \text{tất cả các số hữu tỷ}$, $x \prec y$ có nghĩa là $x > y$. (b) $S = \text{tất cả mọi người}$, $x \prec y$ có nghĩa là $x$ là tổ tiên của $y$. (c) $S = \text{tất cả các số nguyên}$, $x \preceq y$ có nghĩa là $x$ là bội của $y$ (tức là $x \bmod y = 0$). (d) $S = \text{tất cả các kết quả toán học được chứng minh trong cuốn sách này}$, $x \prec y$ có nghĩa là phép chứng minh của $y$ phụ thuộc vào tính đúng đắn của $x$. (e) $S = \text{tất cả các số nguyên dương}$, $x \preceq y$ có nghĩa là $x + y$ chẵn. (f) $S = \text{một tập hợp các chương trình con}$, $x \prec y$ có nghĩa là "$x$ gọi $y$," tức là $y$ có thể đang hoạt động trong khi $x$ đang hoạt động, với đệ quy không được phép.

<!-- [Vol. 1 | Book Page 270 | PDF Page 286] -->

**10.** $[M21]$ Cho biết "$\subset$" là một quan hệ thỏa mãn các tính chất (i) và (ii) của một thứ tự bộ phận, hãy chứng minh rằng quan hệ "$\preceq$", được định nghĩa bởi quy tắc "$x \preceq y$ khi và chỉ khi $x = y$ hoặc $x \subset y$," thỏa mãn cả ba tính chất của một thứ tự bộ phận.

**► 11.** $[24]$ Kết quả của việc sắp xếp tôpô không phải lúc nào cũng hoàn toàn xác định duy nhất, vì có thể có nhiều cách sắp xếp các nút mà vẫn thỏa mãn các điều kiện của thứ tự tôpô. Hãy tìm tất cả các cách khả dĩ để sắp xếp các nút của Hình 6 thành thứ tự tôpô.

**12.** $[M20]$ Có $2^n$ tập hợp con của một tập hợp gồm $n$ phần tử, và các tập hợp con này được sắp thứ tự bộ phận bởi quan hệ bao hàm tập hợp. Hãy đưa ra hai cách thú vị để sắp xếp các tập hợp con này theo thứ tự tôpô.

**13.** $[M48]$ Có bao nhiêu cách để sắp xếp $2^n$ tập hợp con được mô tả trong bài tập 12 thành thứ tự tôpô? (Hãy đưa ra câu trả lời dưới dạng một hàm của $n$.)

**14.** $[M21]$ Một *thứ tự tuyến tính* (*linear ordering*) của một tập hợp $S$, còn được gọi là một *thứ tự toàn phần* (*total ordering*), là một thứ tự bộ phận thỏa mãn thêm điều kiện "so sánh được"

$$\text{(iv)} \qquad \text{Với hai đối tượng bất kỳ } x, y \text{ trong } S\text{, hoặc } x \preceq y \text{ hoặc } y \preceq x.$$

Hãy chứng minh trực tiếp từ các định nghĩa đã cho rằng một phép sắp xếp tôpô chỉ có thể cho ra một kết quả đầu ra khả dĩ duy nhất khi và chỉ khi quan hệ $\preceq$ là một thứ tự tuyến tính. (Bạn có thể giả sử rằng tập hợp $S$ là hữu hạn.)

**15.** $[M25]$ Hãy chứng minh rằng đối với bất kỳ thứ tự bộ phận nào trên một tập hợp hữu hạn $S$, luôn tồn tại một tập hợp *duy nhất* gồm các cặp quan hệ không dư thừa đặc trưng cho thứ tự này, giống như trong $(18)$ và Hình 6. Sự kiện tương tự có còn đúng khi $S$ là một tập hợp vô hạn hay không?

**16.** $[M22]$ Cho trước một thứ tự bộ phận bất kỳ trên một tập hợp $S = \{x_1, \dots, x_n\}$, chúng ta có thể xây dựng *ma trận liên thuộc* (*incidence matrix*) $(a_{ij})$ của nó, trong đó $a_{ij} = 1$ nếu $x_i \preceq x_j$, và $a_{ij} = 0$ trong trường hợp ngược lại. Hãy chứng minh rằng có một cách hoán vị các hàng và các cột của ma trận này sao cho tất cả các phần tử nằm dưới đường chéo chính đều bằng không.

**► 17.** $[21]$ Thuật toán T tạo ra kết quả đầu ra nào nếu nó được cung cấp đầu vào $(18)$?

**18.** $[20]$ Ý nghĩa (nếu có) của các giá trị $\texttt{QLINK}[0], \texttt{QLINK}[1], \dots, \texttt{QLINK}[n]$ khi Thuật toán T kết thúc là gì?

**19.** $[18]$ Trong Thuật toán T, chúng ta kiểm tra vị trí đầu của hàng đợi ở bước T5, nhưng chưa lấy phần tử đó ra khỏi hàng đợi cho đến bước T7. Điều gì sẽ xảy ra nếu chúng ta đặt $\texttt{F} \leftarrow \texttt{QLINK}[\texttt{F}]$ ở cuối bước T5, thay vì ở bước T7?

**► 20.** $[24]$ Thuật toán T sử dụng `F`, `R`, và bảng `QLINK` để thu được hiệu ứng của một hàng đợi chứa những nút mà trường `COUNT` của chúng đã trở về không nhưng các quan hệ kế nhiệm của chúng vẫn chưa bị xóa bỏ. Liệu có thể sử dụng một ngăn xếp cho mục đích này thay vì một hàng đợi hay không? Nếu có, hãy so sánh thuật toán thu được với Thuật toán T.

**21.** $[21]$ Liệu Thuật toán T có còn thực hiện một phép sắp xếp tôpô hợp lệ hay không nếu một trong các quan hệ "$j \prec k$" bị lặp lại nhiều lần trong dữ liệu đầu vào? Điều gì sẽ xảy ra nếu đầu vào chứa một quan hệ có dạng "$j \prec j$"?

**22.** $[23]$ Chương trình T giả sử rằng băng từ đầu vào của nó chứa thông tin hợp lệ, nhưng một chương trình được dự định dùng cho mục đích tổng quát phải luôn thực hiện các phép kiểm tra cẩn thận trên dữ liệu đầu vào của nó để có thể phát hiện các lỗi ghi chép, và để chương trình không thể "tự hủy hoại chính nó". Chẳng hạn, nếu một trong các quan hệ đầu vào có $k$ âm, Chương trình T có thể làm thay đổi nhầm một trong các lệnh của chính nó khi lưu vào $\texttt{X}[k]$. Hãy đề xuất những cách sửa đổi Chương trình T sao cho nó phù hợp để sử dụng tổng quát.

<!-- [Vol. 1 | Book Page 271 | PDF Page 287] -->

**► 23.** $[27]$ Khi thuật toán sắp xếp tôpô không thể tiếp tục vì đã phát hiện ra một chu trình trong dữ liệu đầu vào (xem bước T8), việc dừng lại và chỉ báo rằng "Có một chu trình" thường chẳng giúp ích được gì nhiều. Sẽ hữu ích hơn nếu in ra một trong các chu trình đó, qua đó chỉ rõ một phần dữ liệu đầu vào bị lỗi. Hãy mở rộng Thuật toán T sao cho nó thực hiện thêm việc in ra một chu trình này khi cần thiết. [*Gợi ý:* Nội dung bài học có đưa ra một phép chứng minh cho sự tồn tại của một chu trình khi $\texttt{N} > 0$ ở bước T8; phép chứng minh đó gợi ý một thuật toán.]

**24.** $[24]$ Hãy đưa những phần mở rộng của Thuật toán T đã thực hiện trong bài tập 23 vào Chương trình T.

**25.** $[47]$ Hãy thiết kế một thuật toán hiệu quả nhất có thể để thực hiện sắp xếp tôpô cho những tập hợp $S$ rất lớn có số lượng nút nhiều hơn đáng kể so với sức chứa của bộ nhớ máy tính. Giả sử rằng đầu vào, đầu ra và không gian làm việc tạm thời được thực hiện bằng băng từ. [*Gợi ý khả dĩ:* Một phép sắp xếp thông thường đối với dữ liệu đầu vào cho phép chúng ta giả sử rằng mọi quan hệ của một nút cho trước đều xuất hiện cùng nhau. Nhưng sau đó có thể làm gì tiếp? Đặc biệt, chúng ta phải xét trường hợp xấu nhất trong đó thứ tự cho trước vốn đã là một thứ tự tuyến tính nhưng lại bị hoán vị một cách hỗn loạn; bài tập 24 trong phần giới thiệu Chương 5 giải thích cách xử lý trường hợp này với $O(\log n)^2$ lượt duyệt qua dữ liệu.]

**26.** $[29]$ (*Cấp phát chương trình con.*) Giả sử rằng chúng ta có một cuộn băng từ chứa thư viện chương trình con chính ở dạng có thể định vị lại (*relocatable form*), cho một hệ thống máy tính kiểu những năm 1960. Thủ tục nạp (*loading routine*) muốn xác định lượng dịch chuyển địa chỉ (*relocation*) cho mỗi chương trình con được sử dụng, để nó có thể thực hiện một lượt duyệt duy nhất qua băng từ nhằm nạp các chương trình con cần thiết. Vấn đề nằm ở chỗ một số chương trình con đòi hỏi những chương trình con khác cũng phải có mặt trong bộ nhớ. Các chương trình con ít được sử dụng (vốn xuất hiện ở gần cuối băng từ) có thể gọi tới các chương trình con thường xuyên được sử dụng (vốn xuất hiện ở gần đầu băng từ), và chúng ta muốn biết toàn bộ các chương trình con nào là cần thiết, trước khi duyệt qua băng từ.

Một cách để giải quyết bài toán này là có một "danh bạ băng từ" (*tape directory*) nằm vừa trong bộ nhớ. Thủ tục nạp có quyền truy cập vào hai bảng:

a) Danh bạ băng từ. Bảng này bao gồm các nút có độ dài thay đổi mang dạng

$$\begin{array}{c@{\quad\text{hoặc}\quad}c}
\begin{array}{|c|c|c|}
\hline
\texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
\hline
\texttt{B} & \texttt{SUB1} & \texttt{SUB2} \\
\hline
\multicolumn{3}{c}{\vdots} \\
\hline
\texttt{B} & \texttt{SUB}n & \texttt{0} \\
\hline
\end{array}
&
\begin{array}{|c|c|c|}
\hline
\texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
\hline
\texttt{B} & \texttt{SUB1} & \texttt{SUB2} \\
\hline
\multicolumn{3}{c}{\vdots} \\
\hline
\texttt{B} & \texttt{SUB}(n-1) & \texttt{SUB}n \\
\hline
\end{array}
\end{array}$$

trong đó `SPACE` là số lượng từ nhớ mà chương trình con yêu cầu; `LINK` là một liên kết trỏ tới mục danh bạ của chương trình con xuất hiện ngay sau chương trình con này trên băng từ; `SUB1`, `SUB2`, $\dots$, `SUB`$n$ ($n \ge 0$) là các liên kết trỏ tới các mục danh bạ của bất kỳ chương trình con nào khác mà chương trình con này yêu cầu; $\texttt{B} = 0$ ở mọi từ nhớ ngoại trừ từ nhớ cuối cùng, $\texttt{B} = -1$ ở từ nhớ cuối cùng của một nút. Địa chỉ của mục danh bạ cho chương trình con đầu tiên trên băng từ thư viện được chỉ định bởi biến liên kết `FIRST`.

b) Danh sách các chương trình con được tham chiếu trực tiếp bởi chương trình cần nạp. Danh sách này được lưu trữ tại các vị trí liên tiếp $\texttt{X}[1], \texttt{X}[2], \dots, \texttt{X}[\texttt{N}]$, trong đó $\texttt{N} \ge 0$ là một biến đã biết đối với thủ tục nạp. Mỗi mục trong danh sách này là một liên kết trỏ tới mục danh bạ của chương trình con mong muốn.

Thủ tục nạp cũng biết `MLOC`, lượng dịch chuyển địa chỉ sẽ được sử dụng cho chương trình con đầu tiên được nạp.

<!-- [Vol. 1 | Book Page 272 | PDF Page 288] -->

Lấy một ví dụ nhỏ, hãy xét cấu hình sau đây:

$$\begin{array}{c@{\qquad\qquad}c}
\text{Danh bạ băng từ} & \text{Danh sách các chương trình con cần thiết} \\[4pt]
\begin{array}{rrrr}
& \texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
1000\text{:} & 0 & 20 & 1005 \\
1001\text{:} & -1 & 1002 & 0 \\
1002\text{:} & -1 & 30 & 1010 \\
1003\text{:} & 0 & 200 & 1007 \\
1004\text{:} & -1 & 1000 & 1006 \\
1005\text{:} & -1 & 100 & 1003 \\
1006\text{:} & -1 & 60 & 1000 \\
1007\text{:} & 0 & 200 & 0 \\
1008\text{:} & 0 & 1005 & 1002 \\
1009\text{:} & -1 & 1006 & 0 \\
1010\text{:} & -1 & 20 & 1006
\end{array}
&
\begin{array}{c}
\texttt{X[1]} = 1003 \\
\texttt{X[2]} = 1010 \\[10pt]
\texttt{N} = 2 \\
\texttt{FIRST} = 1002 \\
\texttt{MLOC} = 2400
\end{array}
\end{array}$$

Danh bạ băng từ trong trường hợp này cho thấy các chương trình con trên băng từ lần lượt là $1002$, $1010$, $1006$, $1000$, $1005$, $1003$, và $1007$ theo đúng thứ tự đó. Chương trình con $1007$ chiếm $200$ vị trí và kéo theo việc sử dụng các chương trình con $1005$, $1002$, và $1006$; v.v. Chương trình cần nạp đòi hỏi hai chương trình con $1003$ và $1010$, vốn sẽ được đặt vào các vị trí $\ge 2400$. Đến lượt mình, các chương trình con này lại kéo theo rằng $1000$, $1006$, và $1002$ cũng phải được nạp.

Bộ cấp phát chương trình con phải thay đổi bảng `X` sao cho mỗi mục $\texttt{X}[1], \texttt{X}[2], \dots$ có dạng

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{BASE} & \texttt{SUB} \\
\hline
\end{array}$$

(ngoại trừ mục cuối cùng, sẽ được giải thích dưới đây), trong đó `SUB` là một chương trình con cần nạp, và `BASE` là lượng dịch chuyển địa chỉ. Các mục này phải nằm theo đúng thứ tự mà các chương trình con xuất hiện trên băng từ. Một câu trả lời khả dĩ cho ví dụ trên sẽ là

$$\begin{array}{lrr@{\qquad\qquad}lrr}
& \texttt{BASE} & \texttt{SUB} & & \texttt{BASE} & \texttt{SUB} \\[2pt]
\texttt{X[1]:} & 2400 & 1002 & \texttt{X[4]:} & 2510 & 1000 \\
\texttt{X[2]:} & 2430 & 1010 & \texttt{X[5]:} & 2530 & 1003 \\
\texttt{X[3]:} & 2450 & 1006 & \texttt{X[6]:} & 2730 & 0
\end{array}$$

Mục cuối cùng chứa địa chỉ bộ nhớ đầu tiên chưa được sử dụng.

(Rõ ràng đây không phải là cách duy nhất để xử lý một thư viện chương trình con. Cách thiết kế đúng đắn một thư viện phụ thuộc rất nhiều vào máy tính được sử dụng và các ứng dụng cần xử lý. Những máy tính hiện đại cỡ lớn đòi hỏi một cách tiếp cận hoàn toàn khác đối với thư viện chương trình con. Nhưng dù sao đây cũng là một bài tập hay, bởi vì nó bao hàm những thao tác thú vị trên cả dữ liệu tuần tự lẫn dữ liệu liên kết.)

Bài toán đặt ra trong bài tập này là thiết kế một thuật toán cho nhiệm vụ đã nêu. Bộ cấp phát của bạn có thể biến đổi danh bạ băng từ theo bất kỳ cách nào trong khi chuẩn bị câu trả lời, vì danh bạ băng từ có thể được đọc lại từ đầu bởi bộ cấp phát chương trình con ở nhiệm vụ tiếp theo của nó, và danh bạ băng từ không cần dùng đến bởi các phần khác của thủ tục nạp.

**27.** $[25]$ Hãy viết một chương trình `MIX` cho thuật toán cấp phát chương trình con của bài tập 26.

**28.** $[40]$ Cách xây dựng sau đây chỉ ra làm thế nào để "giải" một loại trò chơi hai người khá tổng quát, bao gồm cờ vua, trò chơi nim, và nhiều trò chơi đơn giản hơn: Xét một tập hợp hữu hạn các nút, mỗi nút biểu diễn một thế cờ khả dĩ trong trò chơi. Tại mỗi thế cờ, có không hoặc nhiều nước đi làm biến đổi thế cờ đó thành một thế cờ khác. Chúng ta nói rằng thế cờ $x$ là một tiền nhiệm của thế cờ $y$ (và $y$ là một kế nhiệm của $x$) nếu có một nước đi từ $x$ sang $y$. Một số thế cờ không có kế nhiệm được phân loại là các thế cờ *thắng* hoặc

<!-- [Vol. 1 | Book Page 273 | PDF Page 289] -->

*thua*. Người chơi đến lượt đi ở thế cờ $x$ là đối thủ của người chơi đến lượt đi ở các thế cờ kế nhiệm của thế cờ $x$.

Cho trước một cấu hình các thế cờ như vậy, chúng ta có thể tính toán tập hợp đầy đủ của các thế cờ thắng (những thế cờ mà tại đó người chơi có lượt đi tiếp theo có thể ép buộc một chiến thắng) và tập hợp đầy đủ của các thế cờ thua (những thế cờ mà tại đó người chơi chắc chắn phải thua trước một đối thủ lão luyện) bằng cách lặp đi lặp lại thao tác sau đây cho đến khi nó không tạo ra thay đổi nào nữa: Đánh dấu một thế cờ là "thua" nếu tất cả các thế cờ kế nhiệm của nó đều được đánh dấu là "thắng"; đánh dấu một thế cờ là "thắng" nếu ít nhất một trong các thế cờ kế nhiệm của nó được đánh dấu là "thua."

Sau khi thao tác này đã được lặp lại nhiều lần nhất có thể, có thể vẫn còn một số thế cờ chưa được đánh dấu gì cả; một người chơi ở vào thế cờ như vậy không thể ép buộc một chiến thắng mà cũng không thể bị buộc phải thua.

Quy trình tìm tập hợp đầy đủ của các thế cờ thắng và thua này có thể được điều chỉnh thành một thuật toán hiệu quả cho máy tính, có nét rất giống với Thuật toán T. Tại mỗi thế cờ, chúng ta có thể lưu giữ một số đếm cho biết số lượng các thế cờ kế nhiệm của nó vẫn chưa được đánh dấu là "thắng", cùng một danh sách tất cả các thế cờ tiền nhiệm của nó.

Bài toán đặt ra trong bài tập này là xây dựng chi tiết thuật toán vừa mới được mô tả sơ lược ở trên, và áp dụng nó vào một số trò chơi thú vị không có quá nhiều thế cờ khả dĩ [chẳng hạn như "trò chơi quân sự" (*military game*): E. Lucas, *Récréations Mathématiques* **3** (Paris: 1893) 105–116; E. R. Berlekamp, J. H. Conway, và R. K. Guy, *Winning Ways* **2** (Academic Press, 1982), Chương 21].

**► 29.** $[21]$ (a) Hãy đưa ra một thuật toán để "xóa sạch" toàn bộ một danh sách giống như $(1)$, bằng cách đưa tất cả các nút của nó vào ngăn xếp `AVAIL`, khi chỉ cho trước giá trị của `FIRST`. Thuật toán phải hoạt động nhanh nhất có thể. (b) Lặp lại phần (a) cho một danh sách giống như $(12)$, khi cho trước các giá trị của `F` và `R`.

**30.** $[17]$ Giả sử rằng các hàng đợi được biểu diễn như trong $(12)$, nhưng với một hàng đợi rỗng được biểu diễn bởi $\texttt{F} = \Lambda$ còn `R` *không xác định*. Những thủ tục chèn và xóa nào sẽ thay thế cho $(14)$ và $(17)$?
