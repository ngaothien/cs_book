<!-- [Vol. 1 | Book Page 186 | PDF Page 202] -->

## 1.4. MỘT SỐ KỸ THUẬT LẬP TRÌNH CƠ BẢN

### 1.4.1. Chương trình con (Subroutines)

KHI MỘT TÁC VỤ nào đó cần được thực hiện tại nhiều vị trí khác nhau trong một chương trình, người ta thường không muốn lặp lại đoạn mã đó ở từng nơi. Để tránh tình trạng này, đoạn mã (được gọi là *chương trình con* — *subroutine*) có thể chỉ cần đặt tại một nơi duy nhất, và thêm vào một vài lệnh phụ trợ để khởi động lại chương trình bên ngoài một cách hợp lý sau khi chương trình con hoàn tất. Việc chuyển quyền điều khiển qua lại giữa các chương trình con và chương trình chính được gọi là *liên kết chương trình con* (*subroutine linkage*).

Mỗi máy tính đều có cách thức đặc thù riêng để thực hiện liên kết chương trình con một cách hiệu quả, thường sử dụng các lệnh đặc biệt. Trong `MIX`, thanh ghi J được dùng cho mục đích này; phần thảo luận của chúng ta sẽ dựa trên ngôn ngữ máy `MIX`, nhưng những nhận xét tương tự cũng áp dụng cho việc liên kết chương trình con trên các máy tính khác.

Chương trình con được dùng để tiết kiệm không gian bộ nhớ trong chương trình; chúng không tiết kiệm thời gian chạy, ngoại trừ phần thời gian được tiết kiệm gián tiếp nhờ chiếm ít không gian hơn — chẳng hạn như tốn ít thời gian nạp chương trình hơn, cần ít lượt duyệt (pass) hơn trong chương trình, hoặc tận dụng tốt hơn bộ nhớ tốc độ cao trên những máy tính có nhiều cấp bộ nhớ. Thời gian phụ trội để đi vào và thoát ra khỏi một chương trình con thường không đáng kể.

Chương trình con còn có nhiều ưu điểm khác. Chúng giúp ta dễ hình dung cấu trúc của một chương trình lớn và phức tạp hơn; chúng tạo nên sự phân đoạn hợp lý cho toàn bộ bài toán, và điều này thường giúp việc gỡ lỗi (debugging) chương trình trở nên dễ dàng hơn. Nhiều chương trình con còn mang lại giá trị gia tăng vì chúng có thể được tái sử dụng bởi những người khác ngoài chính người đã viết ra chương trình con đó.

Hầu hết các trung tâm máy tính đều đã xây dựng một thư viện lớn gồm các chương trình con hữu ích, và một thư viện như vậy tạo điều kiện thuận lợi rất lớn cho việc lập trình các ứng dụng máy tính tiêu chuẩn thường gặp. Tuy nhiên, người lập trình không nên nghĩ rằng đây là mục đích *duy nhất* của chương trình con; không phải lúc nào chương trình con cũng được xem là các chương trình đa dụng dành cho cả cộng đồng cùng dùng. Các chương trình con chuyên dụng cũng quan trọng không kém, ngay cả khi chúng chỉ được dự định xuất hiện trong một chương trình duy nhất. Mục 1.4.3.1 chứa một số ví dụ điển hình.

Những chương trình con đơn giản nhất là những chương trình con chỉ có một lối vào (entrance) và một lối ra (exit), chẳng hạn như chương trình con `MAXIMUM` mà chúng ta đã xét (xem Mục 1.3.2, Chương trình M). Để tiện tham khảo, chúng ta sẽ chép lại chương trình đó tại đây, có sửa đổi đôi chút để tìm giá trị lớn nhất trên một số lượng ô nhớ cố định là 100:

$$
\begin{array}{llll}
\texttt{*} & \multicolumn{3}{l}{\texttt{MAXIMUM OF X[1..100]}} \\
\texttt{MAX100} & \texttt{STJ} & \texttt{EXIT} & \text{Liên kết chương trình con} \\
& \texttt{ENT3} & \texttt{100} & \underline{\text{M1. Khởi tạo.}} \\
& \texttt{JMP} & \texttt{2F} & \\
\texttt{1H} & \texttt{CMPA} & \texttt{X,3} & \underline{\text{M3. So sánh.}} \\
& \texttt{JGE} & \texttt{*+3} & \\
\texttt{2H} & \texttt{ENT2} & \texttt{0,3} & \underline{\text{M4. Thay đổi $m$.}} \\
& \texttt{LDA} & \texttt{X,3} & \text{Tìm thấy giá trị lớn nhất mới} \\
& \texttt{DEC3} & \texttt{1} & \underline{\text{M5. Giảm $k$.}} \\
& \texttt{J3P} & \texttt{1B} & \underline{\text{M2. Đã kiểm tra hết?}} \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*} & \text{Quay về chương trình chính.}\quad\blacksquare
\end{array}
\tag{1}
$$

<!-- [Vol. 1 | Book Page 187 | PDF Page 203] -->

Trong một chương trình lớn hơn chứa đoạn mã này dưới dạng chương trình con, chỉ một lệnh duy nhất “`JMP MAX100`” sẽ làm cho thanh ghi A được gán giá trị lớn nhất hiện thời của các ô nhớ từ $\texttt{X} + 1$ đến $\texttt{X} + 100$, và vị trí của giá trị lớn nhất đó sẽ xuất hiện trong $\text{rI2}$. Liên kết chương trình con trong trường hợp này đạt được nhờ lệnh “`MAX100 STJ EXIT`” và, ở cuối, lệnh “`EXIT JMP *`”. Do cách thức hoạt động của thanh ghi J, lệnh thoát khi đó sẽ nhảy tới ô nhớ nằm ngay sau vị trí mà lời gọi ban đầu tới `MAX100` được thực hiện.

> *Các máy tính mới hơn, chẳng hạn như máy `MMIX` được định sẵn để thay thế `MIX`, có những cách tốt hơn để ghi nhớ địa chỉ quay về. Điểm khác biệt chính là các lệnh chương trình không còn bị sửa đổi trực tiếp trong bộ nhớ nữa; thông tin liên quan được lưu giữ trong các thanh ghi hoặc trong một mảng đặc biệt, chứ không nằm ngay bên trong bản thân chương trình. (Xem bài tập 7.) Ấn bản tiếp theo của cuốn sách này sẽ áp dụng quan điểm hiện đại đó, nhưng hiện tại chúng ta vẫn sẽ giữ thông lệ xưa là mã tự sửa đổi (self-modifying code).*

Không khó để đưa ra những nhận định *định lượng* về lượng mã tiết kiệm được và lượng thời gian mất thêm khi sử dụng chương trình con. Giả sử một đoạn mã đòi hỏi $k$ ô nhớ và nó xuất hiện tại $m$ vị trí trong chương trình. Khi viết lại đoạn mã này thành một chương trình con, chúng ta cần thêm một lệnh `STJ` và một dòng lệnh thoát cho chương trình con, cộng với một lệnh `JMP` duy nhất tại mỗi vị trí trong số $m$ vị trí gọi chương trình con. Tổng cộng ta tốn $m + k + 2$ ô nhớ, thay vì $mk$, do đó lượng không gian tiết kiệm được là

$$
(m - 1)(k - 1) - 3. \tag{2}
$$

Nếu $k$ bằng 1 hoặc $m$ bằng 1 thì chúng ta không thể nào tiết kiệm được chút không gian nào bằng việc dùng chương trình con; điều này tất nhiên là hiển nhiên. Nếu $k$ bằng 2, thì $m$ phải lớn hơn 4 mới có lợi, v.v.

Lượng thời gian mất thêm chính là thời gian dành cho các lệnh phụ trội `JMP`, `STJ`, và `JMP`, vốn không xuất hiện nếu không dùng chương trình con; vì vậy nếu chương trình con được gọi $t$ lần trong suốt quá trình chạy chương trình, sẽ cần thêm $4t$ chu kỳ máy.

Những ước lượng này chỉ nên được xem xét một cách tương đối, bởi vì chúng được đưa ra cho một tình huống lý tưởng hóa. Nhiều chương trình con không thể được gọi chỉ đơn giản bằng một lệnh `JMP` duy nhất. Hơn nữa, nếu đoạn mã được lặp lại ở nhiều phần của chương trình mà không dùng cách tiếp cận chương trình con, thì mã cho từng phần có thể được tùy biến để tận dụng các đặc điểm riêng của phần chương trình cụ thể chứa nó. Ngược lại, với chương trình con, mã lệnh phải được viết cho trường hợp tổng quát nhất chứ không phải một trường hợp cụ thể, và điều này thường sẽ làm phát sinh thêm một số lệnh bổ sung.

Khi một chương trình con được viết để xử lý một trường hợp tổng quát, nó được biểu diễn thông qua các *tham số* (*parameters*). Tham số là những giá trị chi phối hoạt động của chương trình con; chúng có thể thay đổi từ lần gọi này sang lần gọi khác của chương trình con.

Đoạn mã ở chương trình bên ngoài dùng để chuyển quyền điều khiển vào chương trình con và giúp nó khởi동 đúng cách được gọi là *chuỗi lệnh gọi* (*calling sequence*). Các giá trị cụ thể của tham số, được cung cấp khi chương trình con được gọi, được gọi là các *đối số* (*arguments*). Với chương trình con `MAX100` của chúng ta, chuỗi lệnh gọi chỉ đơn giản là “`JMP MAX100`”, nhưng

<!-- [Vol. 1 | Book Page 188 | PDF Page 204] -->

một chuỗi lệnh gọi dài hơn thường là cần thiết khi phải cung cấp các đối số. Chẳng hạn, Chương trình 1.3.2M là một sự tổng quát hóa của `MAX100` nhằm tìm giá trị lớn nhất trong $n$ phần tử đầu tiên của bảng. Tham số $n$ xuất hiện trong thanh ghi chỉ số 1, và chuỗi lệnh gọi của nó

$$
\begin{array}{ll}
\texttt{LD1} & \texttt{=}n\texttt{=} \\
\texttt{JMP} & \texttt{MAXIMUM}
\end{array}
\qquad \text{hoặc} \qquad
\begin{array}{ll}
\texttt{ENT1} & n \\
\texttt{JMP} & \texttt{MAXIMUM}
\end{array}
$$

bao gồm hai bước.

Nếu chuỗi lệnh gọi chiếm $c$ ô nhớ, thì công thức (2) tính lượng không gian tiết kiệm được sẽ đổi thành

$$
(m - 1)(k - c) - \text{hằng số} \tag{3}
$$

và thời gian mất thêm cho việc liên kết chương trình con cũng tăng lên đôi chút.

Một sự hiệu chỉnh nữa đối với các công thức trên có thể cần đến bởi vì một số thanh ghi có thể cần được lưu lại và khôi phục. Ví dụ, trong chương trình con `MAX100`, chúng ta phải nhớ rằng khi viết “`JMP MAX100`”, chúng ta không chỉ nhận được giá trị lớn nhất trong thanh ghi A và vị trí của nó trong thanh ghi I2; mà chúng ta còn đặt thanh ghi I3 về không. Một chương trình con có thể làm mất nội dung của các thanh ghi, và điều này cần phải được lưu tâm. Để ngăn không cho `MAX100` làm thay đổi giá trị của $\text{rI3}$, ta cần phải đưa thêm các lệnh bổ sung. Cách ngắn gọn và nhanh nhất để làm điều này với `MIX` là chèn lệnh “`ST3 3F(0:2)`” ngay sau `MAX100` rồi đặt “`3H ENT3 *`” ngay trước `EXIT`. Chi phí ròng sẽ là thêm hai dòng mã lệnh, cộng với ba chu kỳ máy trong mỗi lần gọi chương trình con.

Một chương trình con có thể được xem như một *sự mở rộng* của ngôn ngữ máy của máy tính. Với chương trình con `MAX100` nằm trong bộ nhớ, giờ đây chúng ta có một lệnh duy nhất (đó là “`JMP MAX100`”) đóng vai trò là lệnh tìm giá trị lớn nhất. Điều quan trọng là phải định nghĩa tác동 của mỗi chương trình con cẩn thận không kém gì cách các toán tử ngôn ngữ máy đã được định nghĩa; do đó người lập trình cần chắc chắn rằng mình đã ghi chép lại các đặc trưng của từng chương trình con, ngay cả khi sẽ chẳng có ai khác sử dụng chương trình con hay đặc tả của nó. Trong trường hợp của `MAXIMUM` như đã nêu ở Mục 1.3.2, các đặc trưng đó như sau:

$$
\left.\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP MAXIMUM}. \\
\text{Điều kiện đầu vào:} &\quad \text{rI1} = n;\quad \text{giả sử rằng } n \ge 1. \\
\text{Điều kiện đầu ra:} &\quad \text{rA} = \max_{1 \le k \le n} \texttt{CONTENTS(X}+k\texttt{)} = \texttt{CONTENTS(X}+\text{rI2}\texttt{)}; \\
&\quad \text{rI3} = 0;\text{ rJ và CI cũng bị ảnh hưởng.}
\end{aligned}\quad\right\} \tag{4}
$$

(Thông thường chúng ta sẽ lược bỏ việc nhắc đến chuyện thanh ghi J và bộ chỉ báo so sánh bị ảnh hưởng bởi một chương trình con; điều đó được nêu ra ở đây chỉ để đảm bảo tính đầy đủ.) Lưu ý rằng $\text{rX}$ và $\text{rI1}$ không bị ảnh hưởng bởi hoạt động của chương trình con, vì nếu có thì các thanh ghi này đã được nhắc tới trong điều kiện đầu ra. Một bản đặc tả cũng cần nêu rõ mọi ô nhớ nằm ngoài chương trình con có thể bị ảnh hưởng; trong trường hợp này bản đặc tả cho phép ta kết luận rằng không có gì bị ghi vào bộ nhớ, bởi lẽ (4) không hề nói gì về những thay đổi đối với bộ nhớ.

<!-- [Vol. 1 | Book Page 189 | PDF Page 205] -->

Bây giờ chúng ta hãy xét các *đa lối vào* (*multiple entrances*) của chương trình con. Giả sử chúng ta có một chương trình đòi hỏi chương trình con tổng quát `MAXIMUM`, nhưng thông thường nó lại muốn dùng trường hợp đặc biệt `MAX100` trong đó $n = 100$. Hai chương trình con này có thể được kết hợp như sau:

$$
\begin{array}{llll}
\texttt{MAX100} & \texttt{ENT3} & \texttt{100} & \text{Lối vào thứ nhất} \\
\texttt{MAXN} & \texttt{STJ} & \texttt{EXIT} & \text{Lối vào thứ hai} \\
& \texttt{JMP} & \texttt{2F} & \text{Tiếp tục như trong (1).} \\
\cdots & & & \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*} & \text{Quay về chương trình chính.}\quad\blacksquare
\end{array}
\tag{5}
$$

Chương trình con (5) về cơ bản giống hệt như (1), chỉ có hai lệnh đầu tiên được đổi chỗ cho nhau; chúng ta đã sử dụng sự kiện là lệnh “`ENT3`” không làm thay đổi giá trị của thanh ghi J. Nếu muốn thêm một lối vào *thứ ba*, `MAX50`, vào chương trình con này, chúng ta có thể chèn đoạn mã

$$
\begin{array}{lll}
\texttt{MAX50} & \texttt{ENT3} & \texttt{50} \\
& \texttt{JSJ} & \texttt{MAXN}
\end{array}
\tag{6}
$$

vào phần đầu. (Hãy nhớ lại rằng “`JSJ`” có nghĩa là nhảy mà không làm thay đổi thanh ghi J.)

Khi số lượng tham số ít, người ta thường muốn truyền chúng vào chương trình con bằng cách đặt chúng trong các thanh ghi thuận tiện (như cách chúng ta đã dùng $\text{rI3}$ để giữ tham số $n$ trong `MAXN` và dùng $\text{rI1}$ để giữ tham số $n$ trong `MAXIMUM`), hoặc bằng cách lưu chúng vào các ô nhớ cố định.

Một cách thuận tiện khác để cung cấp đối số là chỉ việc liệt kê chúng *ngay sau* lệnh `JMP`; chương trình con có thể tham chiếu tới các tham số của nó vì nó biết giá trị của thanh ghi J. Chẳng hạn, nếu chúng ta muốn chuỗi lệnh gọi cho `MAXN` có dạng

$$
\begin{array}{ll}
\texttt{JMP} & \texttt{MAXN} \\
\texttt{CON} & n
\end{array}
\tag{7}
$$

thì chương trình con có thể được viết như sau:

$$
\begin{array}{llll}
\texttt{MAXN} & \texttt{STJ} & \texttt{*+1} & \\
& \texttt{ENT1} & \texttt{*} & \text{rI1} \leftarrow \text{rJ}. \\
& \texttt{LD3} & \texttt{0,1} & \text{rI3} \leftarrow n. \\
& \texttt{JMP} & \texttt{2F} & \text{Tiếp tục như trong (1).} \\
\cdots & & & \\
& \texttt{J3P} & \texttt{1B} & \\
& \texttt{JMP} & \texttt{1,1} & \text{Quay về.}\quad\blacksquare
\end{array}
\tag{8}
$$

Trên những máy tính như System/360, vốn thường thực hiện liên kết bằng cách đặt địa chỉ thoát vào một thanh ghi chỉ số, một quy ước như thế này đặc biệt tiện lợi. Nó cũng hữu ích khi chương trình con cần nhiều đối số, hoặc khi chương trình được sinh ra bởi một trình biên dịch. Tuy nhiên, kỹ thuật đa lối vào mà chúng ta dùng ở trên thường thất bại trong trường hợp này. Chúng ta có thể “chữa cháy” bằng cách viết

$$
\begin{array}{lll}
\texttt{MAX100} & \texttt{STJ} & \texttt{1F} \\
& \texttt{JMP} & \texttt{MAXN} \\
& \texttt{CON} & \texttt{100} \\
\texttt{1H} & \texttt{JMP} & \texttt{*}
\end{array}
$$

nhưng cách này không đẹp bằng (5).

<!-- [Vol. 1 | Book Page 190 | PDF Page 206] -->

Một kỹ thuật tương tự với việc liệt kê các đối số ngay sau lệnh nhảy thường được áp dụng cho các chương trình con có *đa lối ra* (*multiple exits*). Đa lối ra có nghĩa là chúng ta muốn chương trình con quay về một trong số nhiều vị trí khác nhau, tùy thuộc vào các điều kiện được phát hiện bởi chương trình con. Theo nghĩa chặt chẽ nhất, vị trí mà một chương trình con thoát về chính là một tham số; vì vậy nếu có nhiều nơi mà nó có thể thoát về tùy theo hoàn cảnh, thì những nơi đó cần được cung cấp như các đối số. Ví dụ cuối cùng của chúng ta về chương trình con tìm “giá trị lớn nhất” sẽ có hai lối vào và hai lối ra. Chuỗi lệnh gọi như sau:

$$
\begin{array}{l@{\qquad\qquad}l}
\multicolumn{1}{c}{\text{Cho } n \text{ tổng quát}} & \multicolumn{1}{c}{\text{Cho } n = 100} \\[4pt]
\texttt{ENT3}\quad n & \\
\texttt{JMP}\quad\ \texttt{MAXN} & \texttt{JMP}\quad\ \texttt{MAX100} \\
\text{Thoát về đây nếu } \max \le 0 \text{ hoặc } \max \ge \text{rX}. & \text{Thoát về đây nếu } \max \le 0 \text{ hoặc } \max \ge \text{rX}. \\
\text{Thoát về đây nếu } 0 < \max < \text{rX}. & \text{Thoát về đây nếu } 0 < \max < \text{rX}.
\end{array}
$$

(Nói cách khác, chương trình con sẽ thoát về ô nhớ cách lệnh nhảy *hai* vị trí khi giá trị lớn nhất là số dương và nhỏ hơn nội dung của thanh ghi X.) Chương trình con cho các điều kiện này được viết một cách dễ dàng:

$$
\begin{array}{llll}
\texttt{MAX100} & \texttt{ENT3} & \texttt{100} & \text{Lối vào cho } n = 100 \\
\texttt{MAXN} & \texttt{STJ} & \texttt{EXIT} & \text{Lối vào cho } n \text{ tổng quát} \\
& \texttt{JMP} & \texttt{2F} & \text{Tiếp tục như trong (1).} \\
\cdots & & & \\
& \texttt{J3P} & \texttt{1B} & \\
& \texttt{JANP} & \texttt{EXIT} & \text{Đi theo lối ra thông thường nếu max } \le 0. \\
& \texttt{STX} & \texttt{TEMP} & \\
& \texttt{CMPA} & \texttt{TEMP} & \\
& \texttt{JGE} & \texttt{EXIT} & \text{Đi theo lối ra thông thường nếu max } \ge \text{rX}. \\
& \texttt{ENT3} & \texttt{1} & \text{Ngược lại đi theo lối ra thứ hai.} \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*,3} & \text{Quay về đúng vị trí.}\quad\blacksquare
\end{array}
\tag{9}
$$

Các chương trình con có thể gọi các chương trình con khác; trong những chương trình phức tạp, việc các lời gọi chương trình con lồng nhau sâu hơn năm tầng không phải là điều hiếm gặp. Ràng buộc duy nhất phải tuân thủ khi sử dụng cơ chế liên kết mô tả ở đây là không một chương trình con nào được phép gọi bất kỳ chương trình con nào khác đang (trực tiếp hoặc gián tiếp) gọi chính nó. Chẳng hạn, hãy xét kịch bản sau:

$$
\begin{array}{c|c|c|c}
\text{[Chương trình chính]} & \text{[Chương trình con A]} & \text{[Chương trình con B]} & \text{[Chương trình con C]} \\[4pt]
\begin{array}{ll}
& \\
\vdots & \\
\texttt{JMP} & \texttt{A} \\
\vdots & \\
&
\end{array} &
\begin{array}{lll}
\texttt{A} & \texttt{STJ} & \texttt{EXITA} \\
& \vdots & \\
& \texttt{JMP} & \texttt{B} \\
& \vdots & \\
\texttt{EXITA} & \texttt{JMP} & \texttt{*}
\end{array} &
\begin{array}{lll}
\texttt{B} & \texttt{STJ} & \texttt{EXITB} \\
& \vdots & \\
& \texttt{JMP} & \texttt{C} \\
& \vdots & \\
\texttt{EXITB} & \texttt{JMP} & \texttt{*}
\end{array} &
\begin{array}{lll}
\texttt{C} & \texttt{STJ} & \texttt{EXIT C} \\
& \vdots & \\
& \texttt{JMP} & \texttt{A} \\
& \vdots & \\
\texttt{EXITC} & \texttt{JMP} & \texttt{*}
\end{array}
\end{array}
\tag{10}
$$

Nếu chương trình chính gọi `A`, `A` gọi `B`, `B` gọi `C`, và rồi `C` lại gọi `A`, thì địa chỉ trong `EXITA` đang trỏ về chương trình chính sẽ bị ghi đè, và không còn cách nào để quay trở về chương trình chính đó nữa. Một nhận xét tương tự cũng áp dụng cho tất cả các ô nhớ tạm và thanh ghi được dùng bởi mỗi chương trình con. Không khó

<!-- [Vol. 1 | Book Page 191 | PDF Page 207] -->

để thiết kế các quy ước liên kết chương trình con có khả năng xử lý thỏa đáng những tình huống đệ quy như vậy; Chương 8 sẽ xem xét đệ quy một cách chi tiết.

Chúng ta kết thúc mục này bằng việc thảo luận ngắn gọn về cách thức mà chúng ta có thể tiến hành khi viết một chương trình dài và phức tạp. Làm thế nào để quyết định xem chúng ta sẽ cần những loại chương trình con nào, và nên sử dụng các chuỗi lệnh gọi ra sao? Một cách hiệu quả để xác định điều này là sử dụng một quy trình lặp:

**Bước 0** (Ý tưởng ban đầu). Trước hết chúng ta quyết định sơ bộ về kế hoạch tiếp cận tổng thể mà chương trình sẽ sử dụng.

**Bước 1** (Phác thảo thô chương trình). Bây giờ chúng ta bắt đầu bằng cách viết các “tầng ngoài” của chương trình bằng bất kỳ ngôn ngữ thuận tiện nào. Một cách làm khá hệ thống cho bước này đã được mô tả rất hay bởi E. W. Dijkstra, *Structured Programming* (Academic Press, 1972), Chương 1, và bởi N. Wirth, *CACM* **14** (1971), 221–227. Chúng ta có thể bắt đầu bằng việc chia toàn bộ chương trình thành một số lượng nhỏ các mảnh, mà tạm thời có thể hình dung như các chương trình con, mặc dù chúng chỉ được gọi đúng một lần. Những mảnh này tiếp tục được tinh chỉnh dần thành các phần ngày càng nhỏ hơn, đảm nhận những công việc đơn giản hơn tương ứng. Bất cứ khi nào nảy sinh một tác vụ tính toán nào đó có vẻ như sẽ xuất hiện ở nơi khác hoặc đã từng xuất hiện ở nơi khác rồi, chúng ta liền định nghĩa một chương trình con (một chương trình con thực thụ) để làm công việc đó. Chúng ta chưa viết chương trình con đó ngay tại thời điểm này; chúng ta cứ tiếp tục viết chương trình chính, với giả định rằng chương trình con kia đã hoàn thành nhiệm vụ của nó. Cuối cùng, khi chương trình chính đã được phác thảo xong, chúng ta mới lần lượt giải quyết các chương trình con, cố gắng xử lý các chương trình con phức tạp nhất trước rồi đến các chương trình con cấp thấp hơn của chúng, v.v. Bằng cách này chúng ta sẽ thu được một danh sách các chương trình con. Chức năng thực sự của mỗi chương trình con có lẽ đã thay đổi vài lần, khiến cho những phần đầu trong bản phác thảo của chúng ta đến lúc này không còn chính xác nữa; nhưng điều đó chẳng thành vấn đề, vì đây mới chỉ là một bản phác thảo. Đối với mỗi chương trình con, giờ đây chúng ta đã có một hình dung khá rõ về cách nó sẽ được gọi cũng như mức độ tổng quát mà nó cần có. Thông thường, việc mở rộng thêm một chút tính tổng quát cho mỗi chương trình con luôn mang lại lợi ích.

**Bước 2** (Chương trình chạy được đầu tiên). Bước này đi theo chiều ngược lại với bước 1. Bây giờ chúng ta viết bằng ngôn ngữ máy tính, chẳng hạn `MIXAL` hoặc `PL/MIX` hoặc một ngôn ngữ bậc cao hơn; lần này chúng ta bắt đầu từ các chương trình con ở tầng thấp nhất, và làm chương trình chính sau cùng. Trong chừng mực có thể, chúng ta cố gắng không bao giờ viết bất kỳ lệnh nào gọi tới một chương trình con trước khi bản thân chương trình con đó được viết mã xong. (Ở bước 1, chúng ta đã làm điều ngược lại, không bao giờ xét đến một chương trình con cho tới khi mọi lời gọi tới nó đã được viết ra.)

Khi ngày càng có nhiều chương trình con được viết xong trong quá trình này, sự tự tin của chúng ta cũng lớn dần lên, bởi lẽ chúng ta đang không ngừng mở rộng sức mạnh của cỗ máy mà mình đang lập trình. Sau khi một chương trình con riêng lẻ được viết mã xong, chúng ta nên lập tức chuẩn bị một bản mô tả hoàn chỉnh về những gì nó làm cũng như các chuỗi lệnh gọi của nó, giống như trong (4). Một điều cũng rất quan trọng là không được để các ô nhớ tạm thời chồng lấp lên nhau; hậu quả có thể vô cùng tai hại nếu mọi chương trình con đều tham chiếu tới ô nhớ `TEMP`, mặc dù khi chuẩn bị bản phác thảo ở bước 1, việc tạm gác lại những mối bận tâm như thế là khá tiện lợi. Một cách hiển nhiên để khắc phục nỗi lo chồng lấp bộ nhớ tạm là cho mỗi chương trình con chỉ sử dụng vùng nhớ tạm của riêng nó, nhưng nếu cách này quá lãng phí

<!-- [Vol. 1 | Book Page 192 | PDF Page 208] -->

không gian, thì một phương án khác hoạt động khá tốt là đặt tên các ô nhớ là `TEMP1`, `TEMP2`, v.v.; việc đánh số bên trong một chương trình con sẽ bắt đầu từ $\texttt{TEMP}j$, trong đó $j$ lớn hơn một đơn vị so với số thứ tự lớn nhất được dùng bởi bất kỳ chương trình con cấp dưới nào của chương trình con này.

**Bước 3** (Xem xét lại). Kết quả của bước 2 hẳn đã gần như là một chương trình hoạt động được, nhưng vẫn có thể cải tiến thêm. Một cách hay là lại đảo ngược chiều một lần nữa, nghiên cứu *tất cả* các lời gọi tới từng chương trình con. Rất có thể chương trình con đó nên được mở rộng để đảm nhận luôn một số công việc phổ biến vốn luôn được chương trình bên ngoài thực hiện ngay trước hoặc ngay sau khi gọi nó. Có lẽ vài chương trình con nên được gộp lại làm một; hoặc có lẽ một chương trình con nào đó chỉ được gọi đúng một lần và hoàn toàn không nên tách thành chương trình con. (Thậm chí có lẽ một chương trình con nào đó chẳng bao giờ được gọi tới và có thể được loại bỏ hoàn toàn.)

Tại thời điểm này, việc vứt bỏ tất cả và bắt đầu lại từ đầu ở bước 1 thường lại là một ý kiến hay! Đây hoàn toàn không phải là một lời nói đùa; thời gian bỏ ra để đi đến bước này không hề uổng phí, bởi chúng ta đã học được rất nhiều điều về bài toán. Khi nhìn lại, hẳn chúng ta sẽ phát hiện ra nhiều điểm cải tiến có thể thực hiện đối với cách tổ chức tổng thể của chương trình. Chẳng có lý do gì phải ngại quay lại bước 1 — việc đi qua các bước 2 và 3 một lần nữa sẽ dễ dàng hơn rất nhiều khi một chương trình tương tự đã từng được thực hiện rồi. Hơn thế nữa, rất có khả năng chúng ta sẽ tiết kiệm được lượng thời gian gỡ lỗi về sau nhiều không kém thời gian bỏ ra để viết lại toàn bộ. Một số chương trình máy tính xuất sắc nhất từng được viết nên đã có được phần lớn thành công là nhờ toàn bộ công sức trước đó vô tình bị mất sạch vào khoảng giai đoạn này, buộc các tác giả phải bắt đầu lại từ đầu.

Mặt khác, có lẽ chẳng bao giờ có thời điểm mà một chương trình máy tính phức tạp lại không thể cải tiến thêm bằng cách này hay cách khác, vì thế các bước 1 và 2 không nên được lặp lại vô tận. Khi thấy rõ ràng là có thể tạo ra sự cải tiến đáng kể, việc bỏ thêm thời gian để làm lại từ đầu là hoàn toàn xứng đáng, nhưng rồi cuối cùng cũng sẽ chạm tới ngưỡng hiệu suất giảm dần.

**Bước 4** (Gỡ lỗi). Sau khi trau chuốt chương trình lần cuối, bao gồm có lẽ cả việc cấp phát bộ nhớ và các chi tiết phút chót khác, đã đến lúc nhìn nhận chương trình theo một hướng khác nữa so với ba hướng đã dùng ở các bước 1, 2, và 3 — bây giờ chúng ta nghiên cứu chương trình theo đúng trình tự mà máy tính sẽ *thực thi* nó. Việc này có thể được làm bằng tay hoặc, tất nhiên, bằng máy. Tác giả nhận thấy tại thời điểm này, việc sử dụng các chương trình hệ thống để vết (trace) từng lệnh trong hai lần thực thi đầu tiên của nó là vô cùng hữu ích; điều quan trọng là phải suy ngẫm lại các ý tưởng nền tảng của chương trình và kiểm tra xem mọi thứ có thực sự diễn ra đúng như dự kiến hay không.

Gỡ lỗi là một nghệ thuật cần được nghiên cứu thêm rất nhiều, và cách tiếp cận nó phụ thuộc rất lớn vào các phương tiện sẵn có tại mỗi trung tâm máy tính. Một khởi đầu tốt hướng tới việc gỡ lỗi hiệu quả thường là chuẩn bị bộ dữ liệu kiểm thử thích hợp. Những kỹ thuật gỡ lỗi hiệu quả nhất dường như là những kỹ thuật được thiết kế và tích hợp ngay vào trong chính chương trình — nhiều lập trình viên giỏi nhất hiện nay sẵn sàng dành gần một nửa chương trình của họ để hỗ trợ quá trình gỡ lỗi cho nửa còn lại; nửa đầu tiên này, vốn thường bao gồm các thủ tục khá đơn giản dùng để hiển thị thông tin liên quan ở định dạng dễ đọc, cuối cùng sẽ được loại bỏ, nhưng kết quả thu lại là sự gia tăng năng suất đáng kinh ngạc.

<!-- [Vol. 1 | Book Page 193 | PDF Page 209] -->

Một thói quen gỡ lỗi tốt khác là ghi chép lại mọi sai lầm đã mắc phải. Mặc dù việc này có thể khá ngượng ngùng, nhưng những thông tin như vậy lại vô giá đối với bất kỳ ai đang nghiên cứu về bài toán gỡ lỗi, đồng thời nó cũng sẽ giúp chính bạn học được cách giảm thiểu số lượng lỗi trong tương lai.

*Ghi chú:* Tác giả đã viết phần lớn những nhận xét trên vào năm 1964, sau khi ông hoàn thành tốt đẹp một số dự án phần mềm cỡ vừa nhưng trước khi ông định hình được một phong cách lập trình chín muồi. Về sau, trong suốt thập niên 1980, ông nhận ra rằng một kỹ thuật bổ sung, được gọi là *tài liệu hóa có cấu trúc* (*structured documentation*) hay *lập trình văn chương* (*literate programming*), có lẽ còn quan trọng hơn nữa. Tóm tắt những quan niệm hiện tại của ông về cách tốt nhất để viết đủ mọi thể loại chương trình xuất hiện trong cuốn sách *Literate Programming* (Cambridge Univ. Press, xuất bản lần đầu năm 1992). Nhân tiện, Chương 11 của cuốn sách đó chứa bản ghi chép chi tiết về toàn bộ các lỗi (bug) đã được loại bỏ khỏi chương trình $\text{\TeX}$ trong giai đoạn 1978–1991.

> *Cho đến một chừng mực nào đó, thà cứ để các trục trặc [lỗi] tồn tại ở đấy*
> *còn hơn là tốn quá nhiều thời gian thiết kế để không có lấy một lỗi nào*
> *(hướng đi đó sẽ mất bao nhiêu thập kỷ đây?).*
> — A. M. TURING, Proposals for ACE (1945)

### BÀI TẬP

**1.** $[10]$ Hãy phát biểu các đặc trưng của chương trình con (5), giống như cách (4) đưa ra các đặc trưng của Chương trình con 1.3.2M.

**2.** $[10]$ Hãy đề xuất đoạn mã thay thế cho (6) mà không sử dụng lệnh `JSJ`.

**3.** $[M15]$ Hãy hoàn thiện thông tin trong (4) bằng cách phát biểu chính xác điều gì xảy ra với thanh ghi J và bộ chỉ báo so sánh sau khi thực hiện chương trình con; đồng thời cho biết điều gì xảy ra nếu thanh ghi I1 không phải là số dương.

► **4.** $[21]$ Hãy viết một chương trình con tổng quát hóa `MAXN` bằng cách tìm giá trị lớn nhất trong $\texttt{X[}a\texttt{]}, \texttt{X[}a+r\texttt{]}, \texttt{X[}a+2r\texttt{]}, \dots, \texttt{X[}n\texttt{]}$, trong đó $r$ và $n$ là các tham số và $a$ là số nguyên dương nhỏ nhất thỏa mãn $a \equiv n$ (modulo $r$), tức là $a = 1 + (n - 1) \bmod r$. Hãy cung cấp một lối vào đặc biệt cho trường hợp $r = 1$. Liệt kê các đặc trưng của chương trình con của bạn, giống như trong (4).

**5.** $[21]$ Giả sử `MIX` không có thanh ghi J. Hãy phát minh một phương thức liên kết chương trình con không sử dụng thanh ghi J, và minh họa phát minh của bạn bằng cách viết một chương trình con `MAX100` tương đương về mặt hiệu quả với (1). Phát biểu các đặc trưng của chương trình con này theo cách tương tự như (4). (Giữ nguyên các quy ước về mã tự sửa đổi của `MIX`.)

► **6.** $[26]$ Giả sử `MIX` không có toán tử `MOVE`. Hãy viết một chương trình con mang tên `MOVE` sao cho chuỗi lệnh gọi “`JMP MOVE; NOP A,I(F)`” có tác dụng giống hệt như “`MOVE A,I(F)`” nếu như lệnh sau được phép dùng. Những điểm khác biệt duy nhất chỉ nên là tác động lên thanh ghi J và việc thời gian thực thi chương trình con sẽ lâu hơn đôi chút.

► **7.** $[20]$ Tại sao mã tự sửa đổi ngày nay lại không còn được khuyến khích?
