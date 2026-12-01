<!-- [Vol. 4B | Book Page 156 | PDF Page 176] -->
<a id="page-156"></a>

### BÀI TẬP — Bộ thứ hai

Hàng ngàn bài toán giải trí hấp dẫn đã được xây dựng dựa trên các polyomino và những người anh em đa hình (polyform) của chúng (các polycube, polyiamond, polyhex, polystick, $\dots$). Các bài tập sau đây khám phá "những tinh hoa chọn lọc nhất" của các câu đố kinh điển như vậy, cũng như một vài viên ngọc quý chỉ mới được phát hiện gần đây.

Trong hầu hết các trường hợp, mục đích của bài tập là tìm ra một cách tốt để khám phá tất cả các nghiệm, thường bằng cách thiết lập một bài toán phủ chính xác thích hợp có thể giải được mà không tốn một lượng thời gian khổng lồ.

► **266.** *[25]* Hãy phác thảo thiết kế của một chương trình tiện ích tạo ra các tập tùy chọn mà nhờ đó một bộ giải phủ chính xác sẽ lấp đầy một hình dạng cho trước bằng một tập hợp các polyomino cho trước.

**267.** *[18]* Sử dụng tên các mảnh ghép của Conway, hãy xếp năm pentomino vào hình dưới đây sao cho chúng đánh vần thành một từ tiếng Anh thông dụng khi đọc từ trái sang phải.

![Exercise 267 25-cell shape](../../assets/vol4b/fig_07_2_2_1_ex267_shape.png)

► **268.** *[21]* Có 1010 cách xếp chặt mười hai pentomino vào một hộp $5 \times 12$, không tính các ảnh đối xứng gương. Đâu là một cách tốt để tìm tất cả chúng, sử dụng Thuật toán X?

**269.** *[21]* Có bao nhiêu trong số 1010 cách xếp đó phân rã được thành $5 \times k$ và $5 \times (12 - k)$?

**270.** *[21]* Có bao nhiêu cách xếp chặt mười một pentomino không thẳng vào một hộp $5 \times 11$, không coi các ảnh đối xứng gương là khác nhau? (Hãy khéo léo giảm bớt tính đối xứng.)

**271.** *[20]* Có 2339 cách xếp chặt mười hai pentomino vào một hộp $6 \times 10$, không tính các ảnh đối xứng gương. Đâu là một cách tốt để tìm tất cả chúng, sử dụng Thuật toán X?

**272.** *[23]* Tiếp tục bài tập 271, hãy giải thích cách tìm các kiểu xếp chặt đặc biệt sau:
- **a)** Những cách xếp phân rã được thành $6 \times k$ và $6 \times (10 - k)$.
- **b)** Những cách xếp có cả mười hai pentomino đều chạm vào đường biên ngoài.
- **c)** Những cách xếp có tất cả các pentomino đều chạm vào đường biên đó *ngoại trừ* $\text{V}$ thì không chạm.
- **d)** Giống như (c), với từng hình trong số mười một pentomino còn lại thay cho $\text{V}$.
- **e)** Những cách xếp có số lượng pentomino chạm vào đường biên ngoài là *ít nhất*.
- **f)** Những cách xếp được đặc trưng bởi mô tả của Arthur C. Clarke, như được trích dẫn dưới đây. Tức là, pentomino $\text{X}$ chỉ được chạm vào $\text{F}$ (tức $\text{R}$), $\text{N}$ (tức $\text{S}$), $\text{U}$, và $\text{V}$ — không chạm vào hình nào khác.

> *Rất nhẹ nhàng, anh đặt lại chữ thập titanit*  
> *vào khung của nó nằm giữa các pentomino F, N, U, và V.*  
> — ARTHUR C. CLARKE, *Imperial Earth* (1976)

**273.** *[25]* Cả mười hai pentomino chỉ vừa khít vào một hộp $3 \times 20$ theo hai cách, được hiển thị trong (36).
- **a)** Có bao nhiêu cách xếp *mười một* hình trong số chúng vào chiếc hộp đó?
- **b)** Trong bao nhiêu nghiệm của (a) thì năm lỗ trống là *không kề nhau* theo nước đi quân vua?
- **c)** Có bao nhiêu cách xếp chặt mười một pentomino vào một hộp $3 \times 19$?

**274.** *[21]* Có năm *tetromino* khác nhau, cụ thể là

![Exercise 274 five tetrominoes: square, straight, skew, ell, tee](../../assets/vol4b/fig_07_2_2_1_ex274_tetrominoes.png)

Với mỗi hình trong số chúng, có bao nhiêu cách thực chất khác nhau để xếp chặt nó vào một hình vuông $8 \times 8$ cùng với mười hai pentomino?

**275.** *[21]* Nếu một bàn cờ $8 \times 8$ được cắt thành mười ba mảnh, biểu diễn mười hai pentomino cùng với một trong các tetromino, một số pentomino sẽ có nhiều ô đen hơn ô trắng. Có thể thực hiện điều này sao cho $\text{U}$, $\text{V}$, $\text{W}$, $\text{X}$, $\text{Y}$, $\text{Z}$ có đa số là ô đen trong khi các hình còn lại thì không được không?

**276.** *[18]* Hãy thiết kế một mẫu lát gạch đẹp và đơn giản dựa trên năm tetromino.

<!-- [Vol. 4B | Book Page 157 | PDF Page 177] -->
<a id="page-157"></a>

**277.** *[25]* Có bao nhiêu cách xếp pentomino $6 \times 10$ là *tô được mạnh bằng ba màu* (strongly three-colorable), theo nghĩa là mỗi mảnh riêng lẻ có thể được tô màu đỏ, trắng, hoặc xanh dương sao cho không có hai pentomino nào cùng màu chạm vào nhau — kể cả tại các điểm góc?

► **278.** *[32]* Sử dụng danh mục các cặp song đôi trong bài tập 217 để giảm số lượng các cách xếp pentomino $6 \times 10$, chỉ liệt kê các nghiệm mạnh (xem Định lý S). Tiết kiệm được bao nhiêu thời gian?

**279.** *[40]* (H. D. Benjamin, 1948.) Chứng minh rằng mười hai pentomino có thể được bọc quanh một hình lập phương có kích thước $\sqrt{10} \times \sqrt{10} \times \sqrt{10}$. Chẳng hạn, dưới đây là hình chiếu mặt trước và mặt sau của một hình lập phương như vậy, được làm từ mười hai mảnh vải sặc sỡ bởi phu nhân của tác giả vào năm 1993:

![Exercise 279 front and back views of a pentomino cube (Photos by Héctor García)](../../assets/vol4b/fig_07_2_2_1_ex279_cubes.png)

Đâu là cách tốt nhất để thực hiện điều này, làm giảm thiểu các biến dạng không mong muốn ở các góc?

► **280.** *[M26]* Hãy sắp xếp mười hai pentomino thành một dải Möbius có chiều rộng 4. Mẫu hình phải "không có đường đứt gãy" (faultfree): Mọi đường thẳng đều phải cắt qua một mảnh nào đó.

► **281.** *[20]* Các ô trắng của một bàn cờ $(2n + 1) \times (2n + 1)$, với các góc màu đen, tạo thành một đồ thị thú vị gọi là *viên kim cương Aztec* (Aztec diamond) cấp $n$; và các ô đen tạo thành viên kim cương Aztec cấp $n + 1/2$. Chẳng hạn, các viên kim cương cấp $11/2$ và $13/2$ là

![Exercise 281 Aztec diamonds (i) and (ii)](../../assets/vol4b/fig_07_2_2_1_ex281_aztec.png)

ngoại trừ việc (ii) có một "lỗ thủng" cấp $3/2$. Do đó (i) có 61 ô, và (ii) có 80 ô.
- **a)** Tìm tất cả các cách xếp chặt (i) bằng mười hai pentomino và một monomino.
- **b)** Tìm tất cả các cách xếp chặt (ii) bằng 12 pentomino và 5 tetromino.

Hãy tăng tốc quá trình bằng cách không sinh ra các nghiệm đối xứng với nhau.

► **282.** *[22]* (Craig S. Kaplan.) Một polyomino đôi khi có thể được bao quanh bởi các bản sao không chồng lấn của chính nó tạo thành một *hàng rào* (fence): Mọi ô chạm vào polyomino đó — kể cả tại một góc — đều là một phần của hàng rào; ngược lại, mọi mảnh của hàng rào đều chạm vào polyomino bên trong. Hơn nữa, các mảnh không được phép bao vây bất kỳ "lỗ trống" không có mảnh ghép nào.

Hãy tìm các hàng rào (a) nhỏ nhất và (b) lớn nhất cho từng hình trong số mười hai pentomino. (Một số mẫu hình này là duy nhất và khá đẹp mắt.)

**283.** *[22]* Giải bài tập 282 cho các hàng rào thỏa mãn điều kiện *tatami* của bài tập 7.1.4–215: Không có bốn cạnh nào của các viên gạch được phép hội tụ tại bất kỳ "ngã tư" nào.

► **284.** *[27]* Solomon Golomb đã khám phá ra vào năm 1965 rằng chỉ có duy nhất một cách đặt hai pentomino vào một hình vuông $5 \times 5$ làm chặn đứng việc đặt tất cả các pentomino còn lại.

Hãy đặt (a) $\{\text{O}, \text{P}, \text{U}, \text{V}\}$ và (b) $\{\text{P}, \text{R}, \text{T}, \text{U}\}$ vào một hình vuông $7 \times 7$ sao cho không có hình nào trong tám hình còn lại có thể vừa với các khoảng trống còn dư.

![Exercise 284 Golomb 5x5 blocking placement](../../assets/vol4b/fig_07_2_2_1_ex284_block.png)

<!-- [Vol. 4B | Book Page 158 | PDF Page 178] -->
<a id="page-158"></a>

**285.** *[21]* (T. H. O'Beirne, 1961.) *Các pentomino một mặt* (one-sided pentominoes) là mười tám mảnh 5 ô phân biệt có thể xuất hiện nếu ta không được phép lật mặt các mảnh ghép:

![Exercise 285 eighteen one-sided pentominoes](../../assets/vol4b/fig_07_2_2_1_ex285_onesided.png)

Hãy để ý rằng bây giờ có hai phiên bản của $\text{P}$, $\text{Q}$, $\text{R}$, $\text{S}$, $\text{Y}$, và $\text{Z}$.

Có bao nhiêu cách xếp chặt tất cả mười tám mảnh trong số chúng vào các hình chữ nhật?

**286.** *[21]* Nếu bạn muốn xếp chặt mười hai pentomino vào một hộp $6 \times 10$ *mà không* lật mặt bất kỳ mảnh nào, sẽ có $2^6$ bài toán khác nhau phát sinh, tùy thuộc vào định hướng của các mảnh một mặt. Bài toán nào trong số 64 bài toán đó có (a) ít nghiệm nhất (b) nhiều nghiệm nhất?

► **287.** *[23]* Một nàng công chúa yêu cầu bạn xếp chặt các pentomino vào một hộp $m \times n$, thưởng cho bạn $\$c \cdot (ni + j)$ nếu bạn phủ ô $(i, j)$ bằng mảnh $c$, trong đó $c = (1, 2, \dots, 12)$ ứng với các mảnh $(\text{O}, \text{P}, \dots, \text{Z})$. (Cách xếp có giá trị lớn nhất sẽ "gần với thứ tự bảng chữ cái nhất".)

Hãy sử dụng Thuật toán $\text{X}^{\$}$ để cực đại hóa tiền thưởng của bạn khi xếp các hộp có kích thước $4 \times 15$, $5 \times 12$, $6 \times 10$, $10 \times 6$, $12 \times 5$, và $15 \times 4$. Hãy xét cả tập con hình tròn của nàng công chúa trong một hộp $9 \times 9$, nơi bạn chỉ phải phủ 60 ô có khoảng cách từ tâm nằm giữa $1$ và $\sqrt{18}$. Thời gian chạy của Thuật toán $\text{X}^{\$}$ so với lượng thời gian mà Thuật toán X sẽ mất để tìm *tất cả* các nghiệm như thế nào?

**288.** *[21]* Tương tự, hãy xếp các pentomino một mặt một cách tối ưu vào hộp $9 \times 10$ và $10 \times 9$.

► **289.** *[29]* (*Pentomino của các pentomino.*) Hãy phóng đại cách xếp pentomino $3 \times 20$ (36) bằng cách thay thế mỗi ô đơn vị của nó bằng (a) các hình chữ nhật $3 \times 4$; (b) các hình chữ nhật $4 \times 3$. Có bao nhiêu cách để hình dạng 720 ô thu được có thể được xếp chặt bằng mười hai bộ đầy đủ gồm mười hai pentomino, sử dụng một bộ cho mỗi vùng pentomino ban đầu?

(c) Đồng thời hãy phân hoạch hình dạng 720 ô dưới đây thành $3 \times 20$ vùng 12 ô *xấp xỉ hình vuông*, bằng cách gán mỗi ô màu xám cho một vùng kề nó. (Hình dạng này đã được đặt chồng lên một lưới có các vùng $\sqrt{12} \times \sqrt{12}$ là hình vuông *hoàn hảo*.) Hãy cực tiểu hóa tổng chu vi của 60 vùng thu được, và cố gắng tìm một nghiệm đối xứng đẹp mắt.

![Exercise 289 720-cell shape superimposed on a grid](../../assets/vol4b/fig_07_2_2_1_ex289_scaled.png)

Sử dụng phân hoạch của bạn để trình bày một phiên bản phóng đại của (36), cũng lại với 12 bộ đầy đủ.

**290.** *[21]* Khi các tetromino vừa được tô kiểu bàn cờ vừa là một mặt (xem các bài tập 275 và 285), sẽ có mười mảnh khả dĩ xuất hiện. Có bao nhiêu cách để cả mười mảnh trong số chúng lấp đầy một hình chữ nhật?

**291.** *[24]* (*Mỗi ngày một câu đố — A puzzle a day.*) Sử dụng hai tromino, năm tetromino, và ba trong số các pentomino, người ta có thể che đi 11 trong số 12 "tháng" và 30 trong số 31 "ngày" trong cặp sơ đồ sau đây, qua đó để lộ ra tháng và ngày hiện tại:

![Exercise 291 A puzzle a day month and day boards](../../assets/vol4b/fig_07_2_2_1_ex291_calendar.png)

$$\begin{array}{|c|c|c|c|}
\hline
\text{I} & \text{II} & \text{III} & \text{IV} \\ \hline
\text{V} & \text{VI} & \text{VII} & \text{VIII} \\ \hline
\text{IX} & \text{X} & \text{XI} & \text{XII} \\ \hline
\end{array}
\qquad\qquad
\begin{array}{|c|c|c|c|c|c|c|}
\hline
1 & 2 & 3 & 4 & 5 & 6 & 7 \\ \hline
8 & 9 & 10 & 11 & 12 & 13 & 14 \\ \hline
15 & 16 & 17 & 18 & 19 & 20 & 21 \\ \hline
22 & 23 & 24 & 25 & 26 & 27 & 28 \\ \hline
29 & 30 & 31 & \multicolumn{4}{c}{} \\ \cline{1-3}
\end{array}$$

Những bộ nào trong số $\binom{12}{3}$ bộ gồm ba pentomino luôn cho phép thực hiện được điều này?

<!-- [Vol. 4B | Book Page 159 | PDF Page 179] -->
<a id="page-159"></a>

**292.** *[20]* Có 35 *hexomino*, được liệt kê lần đầu tiên vào năm 1934 bởi bậc thầy giải đố H. D. Benjamin. Vào dịp Giáng sinh năm đó, ông đã treo giải mười shilling cho người đầu tiên có thể xếp chặt chúng vào một hình chữ nhật $14 \times 15$ — mặc dù ông không chắc liệu điều đó có thể làm được hay không. Giải thưởng đã thuộc về F. Kadner, nhưng không như dự kiến: Kadner đã chứng minh rằng các hexomino thực chất *không thể* xếp chặt vào *bất kỳ* hình chữ nhật nào! Tuy nhiên, Benjamin vẫn tiếp tục chơi đùa với chúng, và rốt cuộc khám phá ra rằng chúng vừa vặn một cách đẹp mắt trong hình tam giác hiển thị ở đây.

Hãy chứng minh định lý của Kadner. *Gợi ý:* Xem bài tập 275.

![Exercise 292 Benjamin's triangle of 35 hexominoes](../../assets/vol4b/fig_07_2_2_1_ex292_triangle.png)

**293.** *[24]* (Frans Hansson, 1947.) Sự kiện $35 = 1^2 + 3^2 + 5^2$ gợi ý rằng ta có thể xếp chặt các hexomino vào ba chiếc hộp biểu diễn một hình dạng hexomino *duy nhất* ở ba mức phóng đại, chẳng hạn như

![Exercise 293 hexomino at three levels of magnification](../../assets/vol4b/fig_07_2_2_1_ex293_magnified.png)

Điều này có thể thực hiện được đối với những hexomino nào?

► **294.** *[30]* Chứng minh rằng 35 hexomino có thể được xếp chặt vào năm "tòa lâu đài":

![Exercise 294 five castles for 35 hexominoes](../../assets/vol4b/fig_07_2_2_1_ex294_castles.png)

Có bao nhiêu cách để thực hiện điều này?

**295.** *[41]* Với những giá trị nào của $m$ thì các hexomino có thể được xếp chặt vào một chiếc hộp như thế này?

![Exercise 295 hexomino box with parameter m](../../assets/vol4b/fig_07_2_2_1_ex295_box.png)

**296.** *[41]* Có lẽ cách xếp hexomino đẹp nhất sử dụng một hình chữ nhật $5 \times 45$ có 15 lỗ trống

![Exercise 296 Stead's 5x45 rectangle with 15 holes](../../assets/vol4b/fig_07_2_2_1_ex296_stead.png)

được đề xuất bởi W. Stead vào năm 1954. Có bao nhiêu cách để 35 hexomino lấp đầy nó?

**297.** *[24]* (P. Torbijn, 1989.) Liệu 35 hexomino có thể được xếp chặt vào sáu hình vuông $6 \times 6$ không?

► **298.** *[22]* Có bao nhiêu cách đặt mười hai pentomino vào một hình chữ nhật $8 \times 10$, để lại các lỗ trống có hình dạng của năm tetromino? (Các lỗ trống không được chạm vào đường biên, cũng không được chạm vào nhau, kể cả tại các góc; một ví dụ được hiển thị ở bên phải.) Hãy giải thích cách mã hóa câu đố này thành một bài toán XCC.

![Exercise 298 8x10 rectangle with five tetromino holes](../../assets/vol4b/fig_07_2_2_1_ex298_holes.png)

**299.** *[39]* Nếu có thể, hãy giải bài toán tương tự với bài tập 298 cho trường hợp 35 *hexomino* trong một hình chữ nhật $5 \times 54$, để lại các lỗ trống có hình dạng của mười hai *pentomino*.

► **300.** *[23]* Có bao nhiêu cách sắp xếp mười hai pentomino trong một hình vuông $10 \times 10$, lấp đầy đúng sáu ô trong mỗi hàng và đúng sáu ô trong mỗi cột, nếu ta còn yêu cầu thêm rằng (a) các ô trên cả hai đường chéo chính đều hoàn toàn trống? (b) các ô trên cả hai đường chéo chính đều hoàn toàn được lấp đầy? (c) thiết kế thực sự thú vị?

<!-- [Vol. 4B | Book Page 160 | PDF Page 180] -->
<a id="page-160"></a>

**301.** *[25]* Dưới đây là một cách đặt mười hai pentomino vào một hình vuông $5 \times 5$, phủ các ô của các hàng $(1, 2, 3, 4, 5)$ đúng $(2, 3, 2, 3, 2)$ lần:

![Exercise 301 5x5 multi-covered square](../../assets/vol4b/fig_07_2_2_1_ex301_square.png)

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{QY} & \texttt{SX} & \texttt{ST} & \texttt{ST} & \texttt{RT} \\ \hline
\texttt{QXY} & \texttt{XYZ} & \texttt{RXZ} & \texttt{RST} & \texttt{RSV} \\ \hline
\texttt{QY} & \texttt{XZ} & \texttt{UW} & \texttt{RT} & \texttt{UV} \\ \hline
\texttt{QYZ} & \texttt{QWZ} & \texttt{UVW} & \texttt{PUV} & \texttt{PUV} \\ \hline
\texttt{OW} & \texttt{OW} & \texttt{OP} & \texttt{OP} & \texttt{OP} \\ \hline
\end{array}$$

- **a)** Có bao nhiêu cách đặt như vậy là khả dĩ?
- **b)** Giả sử ta đã đặt $\texttt{O}$ đầu tiên, tiếp theo là $\texttt{P}$, tiếp theo là $\texttt{Q}$, $\dots$, và $\texttt{Z}$ cuối cùng, khi tạo ra cách sắp xếp ở trên. Khi đó $\texttt{Z}$ nằm trên $\texttt{W}$, $\texttt{W}$ nằm trên $\texttt{V}$, $\texttt{V}$ nằm trên $\texttt{U}$, $\texttt{U}$ nằm trên $\texttt{P}$, $\texttt{P}$ nằm trên $\texttt{O}$; do đó các pentomino đã được xếp chồng lên nhau thành sáu tầng. Hãy chứng minh rằng một thứ tự đặt khác sẽ chỉ đòi hỏi bốn tầng.
- **c)** Tìm một nghiệm cho (a) chỉ cần ba tầng.
- **d)** Tìm một nghiệm cho (a) không thể đạt được nếu chỉ dùng bốn tầng.

**302.** *[26]* Ta gọi một $n$-omino là "nhỏ" (small) nếu nó nằm vừa trong một hộp $(\sqrt{n} + 1) \times (\sqrt{n} + 1)$, và "mảnh" (slim) nếu nó không chứa bất kỳ tetromino $2 \times 2$ nào. Như vậy, chẳng hạn, các pentomino $\text{O}$, $\text{Q}$, $\text{S}$, $\text{Y}$ không nhỏ; $\text{P}$ không mảnh.
- **a)** Có bao nhiêu nonomino vừa nhỏ vừa mảnh?
- **b)** Hãy xếp vừa chín nonomino vừa-nhỏ-vừa-mảnh khác nhau vào một hộp $9 \times 9$.
- **c)** Sử dụng một nghiệm của (b) làm cơ sở cho một câu đố sudoku ghép hình có nghiệm duy nhất. Các gợi ý của câu đố của bạn phải là những chữ số đầu tiên của số $\pi$.

► **303.** *[HM35]* Một *polyomino hình bình hành* (parallelogram polyomino), hay gọi tắt là "parallomino", là một polyomino có đường biên bao gồm hai đường đi mà mỗi đường chỉ đi về hướng bắc và/hoặc hướng đông. (Một cách tương đương, nó là một "đa giác bậc thang", "bảng Young lệch" (skew Young tableau), hoặc "bàn cờ Ferrers lệch" (skew Ferrers board), tức hiệu giữa sơ đồ của hai bảng hoặc hai phân hoạch; xem các Mục 5.1.4 và 7.2.1.4.) Chẳng hạn, có năm parallomino có các đường đi biên mang độ dài 4:

![Exercise 303 five parallominoes of boundary path length 4](../../assets/vol4b/fig_07_2_2_1_ex303_parallominoes.png)

- **a)** Tìm một tương ứng một-một ánh xạ tập hợp các cây có thứ tự có $m$ lá và $n$ nút vào tập hợp các parallomino có chiều rộng $m$ và chiều cao $n - m$. Diện tích của mỗi parallomino phải bằng tổng độ dài đường đi của cây tương ứng với nó.
- **b)** Hãy nghiên cứu hàm sinh $G(w, x, y) = \sum_{\text{parallomino}} w^{\text{diện tích}} x^{\text{chiều rộng}} y^{\text{chiều cao}}$.
- **c)** Chứng minh rằng các parallomino có chiều-rộng-cộng-chiều-cao bằng $n$ có tổng diện tích là $4^{n-2}$.
- **d)** Phần (c) gợi ý rằng ta có thể xếp chặt tất cả các parallomino đó vào một hình vuông $2^{n-2} \times 2^{n-2}$, *mà không* xoay chúng hoặc lật mặt chúng. Một cách xếp chặt như vậy rõ ràng là bất khả thi khi $n = 3$ hoặc $n = 4$; nhưng liệu nó có khả thi khi $n = 5$ hoặc $n = 6$ không?

**304.** *[M25]* Chứng minh rằng việc quyết định xem $n$ polyomino cho trước, mà mỗi hình nằm vừa trong một hình vuông $\Theta(\log n) \times \Theta(\log n)$, có thể được xếp chặt chính xác vào một hình vuông hay không là bài toán NP-đầy đủ.

**305.** *[25]* Khi một lưới ô vuông được co giãn theo tỷ lệ $1/\sqrt{2}$ và xoay $45^\circ$, ta có thể đặt một nửa số đỉnh của nó chồng lên trên các đỉnh ban đầu; các đỉnh có "tính chẵn lẻ lẻ" còn lại khi đó sẽ tương ứng với tâm của các ô vuông ban đầu.

Sử dụng ý tưởng này, ta có thể dán một quân domino nhỏ có diện tích 1 lên trên các phần của một quân domino thông thường có diện tích 2, qua đó thu được mười mảnh hai lớp phân biệt gọi là *các quân domino cối xay gió* (windmill dominoes):

![Exercise 305 rotated grid](../../assets/vol4b/fig_07_2_2_1_ex305_grid.png)

<!-- [Vol. 4B | Book Page 161 | PDF Page 181] -->
<a id="page-161"></a>

![Exercise 305 ten windmill dominoes](../../assets/vol4b/fig_07_2_2_1_ex305_windmills.png)

- **a)** Sắp xếp bốn quân domino cối xay gió sao cho lớp phía trên trông giống như một chiếc cối xay gió.
- **b)** Đặt tất cả mười quân domino cối xay gió vào bên trong một hộp $4 \times 5$, không chồng lấn lên nhau.
- **c)** Tương tự, hãy xếp chặt tất cả chúng vào một hộp $2 \times 10$.
- **d)** Đặt chúng sao cho lớp phía trên lấp đầy một hình chữ nhật $(4/\sqrt{2}) \times (5/\sqrt{2})$.
- **e)** Tương tự, hãy xếp vừa lớp phía trên vào một hình chữ nhật $(2/\sqrt{2}) \times (10/\sqrt{2})$.

Trong mỗi trường hợp (a)–(e), hãy sử dụng Thuật toán X để đếm tổng số cách đặt khả dĩ. Đồng thời hãy quan sát kết quả đầu ra và chọn những cách sắp xếp đặc biệt đẹp mắt.

► **306.** *[30]* (S. Grabarchuk, 1996.) Có bao nhiêu cách sắp xếp mười quân domino cối xay gió sao cho 20 hình vuông lớn xác định một chu trình rắn-trong-hộp, theo nghĩa của bài tập 172(b), và 20 hình vuông nhỏ cũng vậy? (Chẳng hạn, những cách sắp xếp như

![Exercise 306 windmill domino snake-in-the-box examples](../../assets/vol4b/fig_07_2_2_1_ex306_snakes.png)

thỏa mãn một điều kiện rắn-trong-hộp nhưng không thỏa mãn điều kiện kia.)

**307.** *[M21]* Nếu một hộp $(3m + 1) \times (3n + 2)$ được xếp chặt bằng $3mn + 2m + n$ tromino thẳng và một domino, thì quân domino đó phải được đặt ở đâu?

**308.** *[22]* Một *polyiamond* là một tập hợp liên thông gồm các hình tam giác trong một lưới tam giác, lấy cảm hứng từ hình thoi (diamond) $\lozenge$ — giống hệt như một polyomino là một tập hợp liên thông gồm các hình vuông trong một lưới vuông, lấy cảm hứng từ quân domino $\boxminus$. Do đó ta có thể nói về các moniamond, diamond, triamond, v.v.
- **a)** Mở rộng bài tập 266 cho lưới tam giác, sử dụng hệ tọa độ của bài tập 124. Mỗi tetriamond có bao nhiêu vị trí đặt cơ sở (base placements)?
- **b)** Tìm tất cả các cách xếp chặt các pentiamond vào một đa giác lồi (xem bài tập 143).
- **c)** Tương tự, hãy tìm tất cả các cách như vậy để xếp chặt các pentiamond *một mặt*.

**309.** *[24]* *Các hexiamond* đặc biệt cuốn hút, bởi vì — giống như các pentomino — có 12 hình tất cả. Dưới đây là hình ảnh của chúng, cùng với tên bằng chữ cái do J. H. Conway đề xuất:

![Exercise 309 twelve hexiamonds A through L](../../assets/vol4b/fig_07_2_2_1_ex309_hexiamonds.png)

- **a)** *Chúng* có bao nhiêu vị trí đặt cơ sở?
- **b)** Có bao nhiêu cách để *chúng* có thể được xếp chặt vào các đa giác lồi, như trong bài tập 308?

**310.** *[23]* Giá trị $m$ nhỏ nhất để 12 hexiamond vừa khít mà không chồng lấn trong hình dưới đây là bao nhiêu?

![Exercise 310 hexiamond box of length m](../../assets/vol4b/fig_07_2_2_1_ex310_box.png)

Hãy tìm một cách đẹp mắt để đặt chúng vào bên trong chiếc hộp nhỏ nhất đó.

<!-- [Vol. 4B | Book Page 162 | PDF Page 182] -->
<a id="page-162"></a>

► **311.** *[30]* (*Giấy dán tường hexiamond.*) Hãy đặt mười hai hexiamond vào một vùng gồm $N$ hình tam giác, sao cho (i) các bản sao dịch chuyển của vùng đó lấp đầy mặt phẳng; (ii) các hexiamond của mẫu hình vô hạn thu được không chạm vào nhau, kể cả tại các đỉnh; (iii) $N$ đạt giá trị nhỏ nhất.

**312.** *[22]* Hình dạng sau đây có thể được gấp lại để phủ kín các mặt của một hình bát diện đều:

![Exercise 312 octahedron net](../../assets/vol4b/fig_07_2_2_1_ex312_octahedron.png)

Hãy lấp đầy nó bằng các hexiamond sao cho chúng cắt qua các cạnh gấp càng ít càng tốt.

► **313.** *[29]* (*Hexiamond của các hexiamond.*) Một "xoáy lốc" (whirl), được hiển thị ở đây, là một dodeciamond thú vị có thể lát kín mặt phẳng theo một cách đẹp đẽ đáng kinh ngạc.

![Exercise 313 whirl dodeciamond](../../assets/vol4b/fig_07_2_2_1_ex313_whirl.png)

Nếu mỗi hình tam giác '$\triangle$' của một hexiamond được thay thế bằng một xoáy lốc, thì có bao nhiêu cách để hình dạng 72 tam giác thu được có thể được xếp chặt bằng bộ đầy đủ các hexiamond? (Bài tập 289 thảo luận về bài toán tương tự cho các pentomino.)

Hãy xét cả việc sử dụng "các xoáy lốc bị lật", tức các ảnh đối xứng gương trái-phải của mỗi xoáy lốc.

► **314.** *[28]* (G. Sicherman, 2008.) Liệu bốn pentiamond có thể được dùng để tạo thành hai 10-iamond có cùng hình dạng không? Hãy phát biểu câu hỏi này thành một bài toán phủ chính xác.

**315.** *[20]* Một *polyhex* là một hình dạng liên thông được tạo thành bằng cách dán các hình lục giác lại với nhau tại các cạnh của chúng, giống hệt như các polyomino được tạo từ các hình vuông và các polyiamond được tạo từ các hình tam giác. Chẳng hạn, có một monohex và một dihex, nhưng có ba trihex. Các nhà hóa học đã nghiên cứu các polyhex từ thế kỷ 19, và đặt tên cho những hình nhỏ:

![Exercise 315 benzene, naphthalene, anthracene, phenalene, phenanthrene](../../assets/vol4b/fig_07_2_2_1_ex315_polyhexes.png)

(Các nhóm gồm sáu nguyên tử cacbon có thể liên kết với nhau theo kiểu gần như phẳng, tạo thành các chuỗi dài gồm những hình lục giác, với các nguyên tử hiđrô gắn vào. Nhưng sự tương ứng giữa các polyhex và các hiđrôcacbon thơm đa vòng là không hoàn toàn chính xác.)

Hãy biểu diễn các hình lục giác riêng lẻ của một lưới vô hạn bằng các tọa độ kiểu Đề-các

![Exercise 315 hexagon grid coordinates](../../assets/vol4b/fig_07_2_2_1_ex315_coords.png)

trong đó $\bar{1} = -1$, $\bar{2} = -2$, v.v. Mở rộng các bài tập 266 và 308(a), hãy giải thích cách tìm các vị trí đặt cơ sở của một polyhex, khi biết tọa độ các ô của nó lúc được đặt trên lưới này.

**316.** *[20]* Chứng minh rằng bộ đầy đủ các trihex và tetrahex có thể được xếp chặt một cách đẹp mắt vào một hình hoa thị (rosette) bao gồm 37 hình lục giác đồng tâm. Có bao nhiêu cách để thực hiện điều đó?

**317.** *[22]* (*Tetrahex của các tetrahex.*) Nếu ta thay thế mỗi hình lục giác của một tetrahex bằng một hình hoa thị gồm bảy hình lục giác, ta thu được một 28-hex. Có bao nhiêu cách để hình dạng phóng đại đó có thể được xếp chặt bằng bảy tetrahex phân biệt? (Xem các bài tập 289 và 313.)

<!-- [Vol. 4B | Book Page 163 | PDF Page 183] -->
<a id="page-163"></a>

► **318.** *[20]* Ta hãy gọi *lưới-T* (T-grid) là tập hợp tất cả các hình lục giác $xy$ có $x \not\equiv y$ (modulo $3$):

![Exercise 318 T-grid of hexagons](../../assets/vol4b/fig_07_2_2_1_ex318_tgrid.png)

Hãy chỉ ra rằng có một tương ứng một-một giữa các hình lục giác của lưới-T và các hình tam giác của lưới tam giác vô hạn, trong đó mỗi polyiamond tương ứng với một polyhex. (Do đó việc nghiên cứu các polyiamond là một trường hợp đặc biệt của việc nghiên cứu các polyhex!) *Gợi ý:* Bài tập 124 thảo luận về một hệ tọa độ để biểu diễn các hình tam giác.

**319.** *[21]* Sau các polyomino, polyiamond, và polyhex, họ đa hình phổ biến tiếp theo là *các polyabolo*, được đề xuất lần đầu bởi S. J. Collins vào năm 1961. Đây là những hình dạng thu được bằng cách ghép các tam giác vuông cân tại các cạnh của chúng; chẳng hạn, có ba diabolo: $\{\square, \lozenge, \triangle\}$. Hãy để ý rằng bất kỳ $n$-abolo nào cũng tương ứng với một $2n$-abolo, khi nó được phóng đại lên theo tỷ lệ $\sqrt{2}$.

14 tetrabolo có thể được đặt tên bằng cách sử dụng những nét giống nhau đại khái với các hexiamond:

![Exercise 319 fourteen tetraboloes A through N](../../assets/vol4b/fig_07_2_2_1_ex319_tetraboloes.png)

Hãy chỉ ra rằng việc nghiên cứu các polyabolo có thể được quy về việc nghiên cứu các polyomino (được tổng quát hóa đôi chút), giống hệt như bài tập 318 quy các polyiamond về các polyhex.

► **320.** *[M28]* Giải thích cách liệt kê tất cả các $N$-abolo là *lồi*. Có bao nhiêu trong số các 56-abolo lồi có thể được xếp chặt bằng mười bốn tetrabolo?

**321.** *[24]* (T. H. O'Beirne, 1962.) Có bao nhiêu cách tạo thành một hình vuông từ tám *tetrabolo một mặt* và các ảnh gương của chúng?

**322.** *[23]* *Các polystick* cung cấp cho chúng ta một họ hình dạng hấp dẫn khác có thể được kết hợp theo những cách thú vị. Một "$n$-stick" được tạo thành bằng cách nối $n$ đoạn thẳng đơn vị nằm ngang và/hoặc thẳng đứng lại với nhau gần các điểm lưới. Chẳng hạn, có hai distick và năm tristick; và tất nhiên chỉ có một monostick. Chúng được hiển thị ở đây bằng màu trắng, bao quanh bởi mười sáu tetrastick màu đen.

![Exercise 322 polysticks](../../assets/vol4b/fig_07_2_2_1_ex322_polysticks.png)

Các polystick đưa thêm một nét lắt léo nữa vào các câu đố đa hình, bởi vì ta không được phép để các mảnh khác nhau cắt ngang qua nhau khi xếp chặt chúng vào một vật chứa. Hãy mở rộng bài tập 266 cho các polystick, sao cho Thuật toán X có thể xử lý chúng một cách thuận tiện.

**323.** *[M25]* Đến đây chúng ta đã thấy các polyomino, polyiamond, polyhex, $\dots$, polystick, mỗi loại đều đóng góp những hiểu biết sâu sắc mới; và trên thực tế nhiều họ "đa hình" khác cũng đã được nghiên cứu. Hãy khép lại cuộc khảo sát của chúng ta bằng *các polyskew*, một họ tương đối mới có vẻ đáng được khám phá thêm. Các polyskew là những hình dạng xuất hiện khi ta nối các hình vuông xen kẽ với các hình thoi, theo kiểu bàn cờ. Chẳng hạn, dưới đây là mười tetraskew:

![Exercise 323 ten tetraskews](../../assets/vol4b/fig_07_2_2_1_ex323_tetraskews.png)

<!-- [Vol. 4B | Book Page 164 | PDF Page 184] -->
<a id="page-164"></a>

Có hai monoskew, một diskew, và năm triskew.
- **a)** Giải thích cách vẽ những sơ đồ điểm ảnh xiên (skewed pixel diagrams) như vậy.
- **b)** Chứng minh rằng các polyskew, giống như các polyabolo, có thể được quy về các polyomino.
- **c)** Có bao nhiêu cách để các tetraskew tạo thành một hình chữ nhật xiên?

► **324.** *[20]* Mở rộng bài tập 266 lên ba chiều. Mỗi mảnh trong số bảy mảnh Soma có bao nhiêu vị trí đặt cơ sở?

**325.** *[27]* *Somap* là đồ thị có các đỉnh là 240 nghiệm phân biệt của bài toán khối lập phương Soma, với $u \text{ --- } v$ khi và chỉ khi $u$ có thể thu được từ một nghiệm tương đương của $v$ bằng cách thay đổi vị trí của nhiều nhất ba mảnh. Somap *mạnh* (strong Somap) cũng tương tự, nhưng chỉ có $u \text{ --- } v$ khi việc thay đổi đúng *hai* mảnh đưa ta từ nghiệm này sang nghiệm kia.
- **a)** Các dãy bậc của các đồ thị Somap là gì?
- **b)** Chúng có bao nhiêu thành phần liên thông? Bao nhiêu thành phần song liên thông (bicomponents)?

► **326.** *[M25]* Sử dụng phép phân tích nhân tử để chứng minh rằng bức tường chữ W (W-wall) của Hình 75 không thể xây dựng được.

**327.** *[24]* Hình 75(a) cho thấy một số trong rất nhiều hình dạng "thấp tầng" (2 tầng) có thể được xây dựng từ bảy mảnh Soma. Hình nào trong số chúng là khó nhất (có ít nghiệm nhất)? Hình nào là dễ nhất? Hãy trả lời những câu hỏi đó cho cả các hình lăng trụ 3 tầng trong Hình 75(b).

► **328.** *[M23]* Tổng quát hóa bốn ví dụ đầu tiên của Hình 75, hãy nghiên cứu tập hợp *tất cả* các hình dạng thu được bằng cách xóa đi ba khối lập phương con (cubies) khỏi một hộp $3 \times 5 \times 2$. (Hai ví dụ được hiển thị ở đây.) Có bao nhiêu hình dạng thực chất khác nhau là khả dĩ? Hình dạng nào là dễ nhất? Hình dạng nào là khó nhất?

**329.** *[22]* Tương tự, hãy xét (a) tất cả các hình dạng bao gồm một hộp $3 \times 4 \times 3$ với chỉ ba khối lập phương con ở tầng trên cùng; (b) tất cả các hình lăng trụ 3 tầng nằm vừa trong một hộp $3 \times 4 \times 3$.

![Exercises 328 and 329 Soma shapes](../../assets/vol4b/fig_07_2_2_1_ex328_329_soma.png)

**330.** *[25]* Có bao nhiêu trong số 1285 *nonomino* xác định một hình lăng trụ có thể được hiện thực hóa bởi các mảnh Soma? Có bài toán xếp hình nào trong số đó có nghiệm duy nhất không?

**331.** *[M40]* Hãy thực hiện các kiểm nghiệm thực nghiệm đối với niềm tin của Piet Hein cho rằng số lượng các hình dạng đạt được bằng bảy mảnh Soma xấp xỉ bằng số lượng các polycube gồm 27 khối lập phương con.

**332.** *[20]* (B. L. Schwartz, 1969.) Chứng minh rằng các mảnh Soma có thể tạo ra những hình dạng trông có vẻ như có nhiều hơn 27 khối lập phương con, do các lỗ trống bị che khuất ở bên trong hoặc ở dưới đáy:

![Exercise 332 staircase, penthouse, pyramid](../../assets/vol4b/fig_07_2_2_1_ex332_trick.png)

Mỗi hình trong số ba hình đánh lừa thị giác này có thể được xây dựng theo bao nhiêu cách?

**333.** *[22]* Chứng minh rằng bảy mảnh Soma cũng có thể tạo ra các cấu trúc chẳng hạn như

![Exercise 333 casserole, cot, vulture, mushroom, cantilever](../../assets/vol4b/fig_07_2_2_1_ex333_gravity.png)

vốn có khả năng "tự đứng vững" dưới tác dụng của trọng lực. (Bạn có thể cần đặt một cuốn sách nhỏ lên trên đỉnh.)

<!-- [Vol. 4B | Book Page 165 | PDF Page 185] -->
<a id="page-165"></a>

![Fig. 75. Gallery of noteworthy polycubes that contain 27 cubies.](../../assets/vol4b/fig_07_75_soma_gallery.png)

**Hình 75.** Phòng trưng bày các polycube đáng chú ý chứa 27 khối lập phương con. Tất cả chúng đều có thể được xây dựng từ bảy mảnh Soma, ngoại trừ bức tường chữ W (W-wall). Nhiều cấu trúc cũng đứng vững khi được dựng nghiêng trên cạnh và/hoặc khi bị lật ngược. (Xem các bài tập 326–334.)

<!-- [Vol. 4B | Book Page 166 | PDF Page 186] -->
<a id="page-166"></a>

► **334.** *[M32]* Những cấu trúc bất khả thi *vẫn có thể* được xây dựng, nếu ta chỉ khăng khăng đòi hỏi rằng chúng trông như thật khi nhìn từ phía trước (giống như các mặt tiền giả trong phim trường Hollywood)! Hãy tìm tất cả các nghiệm cho

![Exercise 334 W-wall, X-wall, cube façades](../../assets/vol4b/fig_07_2_2_1_ex334_facades.png)

mà đúng về mặt thị giác. (Để giải bài tập này, bạn cần biết rằng các hình minh họa ở đây sử dụng phép chiếu không đẳng cự $(x, y, z) \mapsto (30x - 42y, 14x + 10y + 45z)u$ từ ba chiều xuống hai chiều, trong đó $u$ là một hệ số tỷ lệ.) Cả bảy mảnh Soma đều phải được sử dụng.

**335.** *[30]* Ví dụ sớm nhất được biết đến của một câu đố polycube là "Cube Diabolique" (Khối lập phương Quỷ quyệt), được sản xuất tại Pháp vào cuối thế kỷ 19 bởi Charles Watilliaux; nó bao gồm sáu mảnh phẳng có kích thước $2$, $3$, $\dots$, $7$:

![Exercise 335 Cube Diabolique pieces](../../assets/vol4b/fig_07_2_2_1_ex335_diabolique.png)

- **a)** Có bao nhiêu cách để các mảnh này tạo thành một khối lập phương $3 \times 3 \times 3$?
- **b)** Có tồn tại sáu polycube, có kích thước $2$, $3$, $\dots$, $7$, tạo thành một khối lập phương chỉ theo *đúng một* cách không?

**336.** *[21]* (*The L-bert Hall.*) Lấy hai khối lập phương con và khoan ba lỗ xuyên qua mỗi khối; sau đó dán chúng lại với nhau và gắn thêm một khối lập phương con đặc cùng một chốt gỗ tròn, như hình vẽ. Hãy chứng minh rằng chỉ có duy nhất một cách xếp chặt chín mảnh như vậy vào một hộp $3 \times 3 \times 3$.

![Exercise 336 L-bert Hall piece](../../assets/vol4b/fig_07_2_2_1_ex336_lbert.png)

**337.** *[29]* (Angus Lavery, 1989.) Hãy thiết kế một câu đố bao gồm chín tricube gấp khúc, có các ô vuông trên mặt hoặc để trống hoặc được tô bằng một chấm đỏ hay xanh lá cây. Mục tiêu là lắp ghép các mảnh thành một khối lập phương $3 \times 3 \times 3$ theo hai cách: (i) Không có chấm xanh lá cây nào nhìn thấy được, và các chấm đỏ khớp với một con xúc xắc thuận tay trái. (ii) Không có chấm đỏ nào nhìn thấy được, và các chấm xanh lá cây khớp với một con xúc xắc thuận tay phải.

![Exercise 337 red and green dice](../../assets/vol4b/fig_07_2_2_1_ex337_dice.png)

**338.** *[22]* Chứng minh rằng có đúng tám *tetracube* khác nhau — tức các polycube kích thước 4. Chúng có thể tạo ra những hình dạng nào sau đây, khi tuân thủ trọng lực? Có bao nhiêu nghiệm khả dĩ?

![Exercise 338 tetracube shapes: twin towers, double claw, cannon, up 3, up 4, up 5](../../assets/vol4b/fig_07_2_2_1_ex338_tetracubes.png)

**339.** *[25]* Có bao nhiêu trong số 369 *octomino* xác định một hình lăng trụ 4 tầng có thể được hiện thực hóa bởi các tetracube? Có bài toán xếp hình nào trong số đó có nghiệm duy nhất không?

**340.** *[30]* Có 29 *pentacube*, được nhận diện một cách thuận tiện bằng các mã một chữ cái:

![Exercise 340 pentacubes a-f, A-F, j-n](../../assets/vol4b/fig_07_2_2_1_ex340_pentacubes_1.png)

<!-- [Vol. 4B | Book Page 167 | PDF Page 187] -->
<a id="page-167"></a>

![Exercise 340 pentacubes o-z](../../assets/vol4b/fig_07_2_2_1_ex340_pentacubes_2.png)

Các mảnh từ $\text{o}$ đến $\text{z}$, không có gì đáng ngạc nhiên, được gọi là *các pentomino khối đặc* (solid pentominoes) hay *các pentacube phẳng* (flat pentacubes).
- **a)** Các ảnh gương của $\text{a}$, $\text{b}$, $\text{c}$, $\text{d}$, $\text{e}$, $\text{f}$, $\text{A}$, $\text{B}$, $\text{C}$, $\text{D}$, $\text{E}$, $\text{F}$, $\text{j}$, $\text{k}$, $\text{l}$, $\dots$, $\text{z}$ là gì?
- **b)** Có bao nhiêu cách xếp chặt các pentomino khối đặc vào một hình hộp chữ nhật $a \times b \times c$?
- **c)** Tập hợp "tự nhiên" nào gồm 25 pentacube có khả năng lấp đầy khối lập phương $5 \times 5 \times 5$?

► **341.** *[25]* Bộ đầy đủ gồm 29 pentacube có thể xây dựng được vô số cấu trúc thanh lịch, bao gồm một ví dụ đặc biệt ngoạn mục được gọi là "Chiếc hộp của Dowler" (Dowler's Box). Vật chứa $7 \times 7 \times 5$ này, được R. W. M. Dowler xem xét lần đầu tiên vào năm 1979, được tạo thành từ năm tấm phẳng. Tuy nhiên chỉ có 12 trong số các pentacube là nằm phẳng; 17 mảnh còn lại bằng cách nào đó phải được lồng ghép vào các cạnh và các góc.

![Exercise 341 Dowler's Box](../../assets/vol4b/fig_07_2_2_1_ex341_dowler_box.png)

Bất chấp những khó khăn này, Chiếc hộp của Dowler có nhiều nghiệm đến mức ta thực sự có thể áp đặt thêm nhiều điều kiện nữa lên việc xây dựng nó:
- **a)** Hãy xây dựng Chiếc hộp của Dowler sao cho các mảnh bất đối xứng gương (chiral) $\text{a}$, $\text{b}$, $\text{c}$, $\text{d}$, $\text{e}$, $\text{f}$ và các ảnh gương của chúng $\text{A}$, $\text{B}$, $\text{C}$, $\text{D}$, $\text{E}$, $\text{F}$ đều xuất hiện ở các vị trí đối xứng gương theo phương ngang.

![Exercise 341 horizontally symmetric and diagonally symmetric c and C](../../assets/vol4b/fig_07_2_2_1_ex341_symmetric.png)

- **b)** Hoặc cách khác, hãy xây dựng nó sao cho các cặp đó đối xứng gương *theo đường chéo*.
- **c)** Hoặc cách khác, hãy đặt mảnh $\text{x}$ ở chính giữa, và xây dựng phần cấu trúc còn lại từ bốn mảnh đồng dạng mà mỗi mảnh gồm bảy pentacube.

**342.** *[25]* 29 pentacube cũng có thể được dùng để tạo ra hình dạng hiển thị ở đây, khai thác sự kiện kỳ thú là $3^4 + 4^3 = 29 \cdot 5$. Nhưng Thuật toán X sẽ mất một khoảng thời gian rất, rất dài trước khi cho chúng ta biết cách xây dựng nó, trừ khi chúng ta gặp may, bởi vì không gian các khả năng là khổng lồ. Làm thế nào ta có thể tìm ra một nghiệm một cách nhanh chóng?

![Exercise 342 145-cubie shape](../../assets/vol4b/fig_07_2_2_1_ex342_shape.png)

**343.** *[40]* (T. Sillke, 1995.) Với mỗi hình dạng trong số mười hai hình dạng pentomino, hãy xây dựng tòa tháp cao nhất có thể có các bức tường thẳng đứng và có các tầng đều mang hình dạng đã cho, sử dụng các pentacube phân biệt. *Gợi ý:* Việc phân tích nhân tử khéo léo sẽ mang lại sự tăng tốc cực lớn.

**344.** *[20]* Có bao nhiêu cách phân biệt để một khối lập phương $5 \times 5 \times 5$ có thể được xếp chặt bằng 25 pentomino $\text{Y}$ khối đặc? (Xem Hình 73.) Hãy thảo luận cách loại bỏ 48 phép đối xứng của bài toán này.

**345.** *[20]* Hãy xếp chặt mười hai dodecacube hình chữ U vào một hộp $4 \times 6 \times 6$ mà không để bất kỳ hai hình nào trong số chúng tạo thành một "chữ thập".

**346.** *[M30]* Một *kiềng ba chân* $(l, m, n)$ ($(l, m, n)$-tripod) là một cụm gồm $l + m + n + 1$ khối lập phương con trong đó ba "chân" có độ dài $l$, $m$, và $n$ được gắn vào một khối lập phương con ở góc, như trong kiềng ba chân $(1, 2, 3)$ được hiển thị ở đây. Một "chân đế" (pod) là trường hợp đặc biệt khi kiềng ba chân là

![Exercises 345 and 346 dodecacube cross and (1,2,3)-tripod](../../assets/vol4b/fig_07_2_2_1_ex345_346_tripod.png)

$$(l, m, n) \cup \{(l', m, n) \mid 0 \le l' < l\} \cup \{(l, m', n) \mid 0 \le m' < m\} \cup \{(l, m, n') \mid 0 \le n' < n\}.$$

- **a)** Chứng minh rằng, với mọi $m, n \ge 0$, các bản sao dịch chuyển của các kiềng ba chân $(1, m, n)$ không chồng lấn có khả năng lấp đầy toàn bộ không gian 3 chiều, mà không cần xoay hay lấy đối xứng gương. *Gợi ý:* Hãy xếp chặt $N^2$ hình trong số chúng vào một hình xuyến $N \times N \times N$, trong đó $N = m + n + 2$.

<!-- [Vol. 4B | Book Page 168 | PDF Page 188] -->
<a id="page-168"></a>

- **b)** Chứng minh rằng $7/9$ không gian 3 chiều có thể được xếp chặt bằng các kiềng ba chân $(2, 2, 2)$ dịch chuyển.
- **c)** Tương tự, ít nhất $65/108$ không gian 3D có thể được xếp chặt bằng các kiềng ba chân $(3, 3, 3)$ dịch chuyển.
- **d)** Gọi $r(l, m, n)$ là số lượng tối đa các chân đế có thể được xếp chặt trong một hình hộp chữ nhật $l \times m \times n$. Hãy chứng minh rằng ít nhất $(1 + l + m + n)r(l, m, n)/(4lmn)$ không gian 3 chiều có thể được xếp chặt bằng các kiềng ba chân $(l, m, n)$ dịch chuyển.
- **e)** Sử dụng Thuật toán M để tính giá trị $r(l, m, n)$ với $4 \le l \le m \le n \le 6$.

► **347.** *[M21]* (N. G. de Bruijn, 1961.) Chứng minh rằng một hộp $l \times m \times n$ chỉ có thể được lấp đầy hoàn toàn bằng các viên gạch $1 \times 1 \times k$ nếu $k$ là một ước số của $l$, $m$, hoặc $n$. (Hệ quả là, nó chỉ có thể được lấp đầy hoàn toàn bằng các viên gạch $a \times b \times c$ nếu cả $a$, $b$, và $c$ đều thỏa mãn điều kiện này.)

**348.** *[M41]* Tìm số lượng tối đa "các viên gạch chính tắc" ($1 \times 2 \times 4$) có thể được xếp chặt vào một hộp $l \times m \times n$, để lại càng ít ô trống càng tốt.

► **349.** *[M27]* (D. Hoffman.) Chứng minh rằng 27 viên gạch kích thước $a \times b \times c$ luôn có thể được xếp chặt vào một khối lập phương $s \times s \times s$, trong đó $s = a + b + c$. Nhưng nếu $s/4 < a < b < c$, thì 28 viên gạch sẽ không thể vừa được.

**350.** *[22]* Liệu 28 viên gạch kích thước $3 \times 4 \times 5$ có thể được xếp chặt vào một khối lập phương $12 \times 12 \times 12$ không?

**351.** *[M46]* Liệu $5^5$ siêu hình hộp kích thước $a \times b \times c \times d \times e$ có luôn xếp chặt được vào một siêu lập phương 5 chiều có kích thước $(a + b + c + d + e) \times \dots \times (a + b + c + d + e)$ không?

**352.** *[21]* Có bao nhiêu cách xếp chặt 12 pentomino vào một hộp $2 \times 2 \times 3 \times 5$?

**353.** *[20]* Một *polycube yếu* (weak polycube) là một tập hợp các khối lập phương con được kết nối lỏng lẻo thông qua các cạnh chung, không nhất thiết qua các mặt chung. Nói cách khác, ta coi các khối lập phương con là kề nhau khi tâm của chúng cách nhau nhiều nhất $\sqrt{2}$ đơn vị; có thể có tối đa 18 khối lân cận. Hãy tìm tất cả các polycube yếu có kích thước 3, và xếp chặt chúng vào một vật chứa đối xứng.

► **354.** *[M30]* Một *polysphere* là một tập hợp liên thông gồm các ô hình cầu thuộc về "mạng tinh thể lập phương tâm mặt" (face-centered cubic lattice), vốn là một trong hai cách chính để xếp chặt các quả đạn đại bác (hoặc những quả cam) với hiệu suất tối đa. Mạng tinh thể đó được xem một cách thuận tiện như tập hợp $S$ gồm tất cả các bộ bốn số nguyên $(w, x, y, z)$ sao cho $w + x + y + z = 0$. Mỗi ô của $S$ có 12 ô lân cận, thu được bằng cách cộng $1$ vào một tọa độ và trừ $1$ khỏi một tọa độ khác.

Rất bổ ích khi quan sát $S$ theo hai cách khác nhau, bằng cách cắt nó thành các lớp phẳng hoặc có $x + y + z$ không đổi (do đó $w$ không đổi) hoặc có $y + z$ không đổi (do đó $w + x$ không đổi):

![Exercise 354 single plane layers of face-centered cubic lattice](../../assets/vol4b/fig_07_2_2_1_ex354_layers_1.png)

(Ở đây $\fbox{$\begin{smallmatrix} w\,x \\ y\,z \end{smallmatrix}$}$ viết tắt cho $(w, x, y, z)$.) Nếu ta gộp thêm các lớp ở phía trên và phía dưới, ta thu được

![Exercise 354 stacked hex layers and quad layers](../../assets/vol4b/fig_07_2_2_1_ex354_layers_2.png)

với mỗi hình cầu nằm gọn trong hốc giữa ba hoặc bốn hình cầu bên dưới nó. Trong "các lớp lục giác" (hex layers) ở bên trái, $(w, x, y, z)$ nằm ngay phía trên $(w + 3, x - 1, y - 1, z - 1)$,

<!-- [Vol. 4B | Book Page 169 | PDF Page 189] -->
<a id="page-169"></a>

nhưng không chạm vào nó; trong "các lớp tứ giác" (quad layers) ở bên phải, $(w, x, y, z)$ nằm ngay phía trên $(w + 1, x + 1, y - 1, z - 1)$, nhưng không chạm vào nó.
- **a)** Chứng minh rằng mọi polyomino, và mọi polyhex, đều có thể được xem như một polysphere:

![Exercise 354a polyomino and polyhex as polyspheres](../../assets/vol4b/fig_07_2_2_1_ex354a_planar.png)

- **b)** Ngược lại, mọi polysphere *phẳng* đều trông giống như hoặc một polyomino hoặc một polyhex.
- **c)** Mọi polysphere $\{(w_1, x_1, y_1, z_1), \dots, (w_n, x_n, y_n, z_n)\}$ đều có một *vị trí đặt cơ sở* duy nhất $\{(w_1', x_1', y_1', z_1'), \dots, (w_n', x_n', y_n', z_n')\}$ thu được bằng cách trừ $(w', x', y', z')$ khỏi mỗi $(w_k, x_k, y_k, z_k)$, trong đó $x' = \min\{x_1, \dots, x_n\}$, $y' = \min\{y_1, \dots, y_n\}$, $z' = \min\{z_1, \dots, z_n\}$, và $w' + x' + y' + z' = 0$. Hãy chứng minh rằng $x_k' + y_k' + z_k' < n$.
- **d)** Giống như đối với các polycube, ta nói rằng các polysphere $v$ và $v'$ là *tương đương* nếu vị trí đặt cơ sở của $v$ cũng là một vị trí đặt cơ sở của một phép quay nào đó của $v'$ trong không gian ba chiều. (Các ảnh đối xứng gương của những polysphere "bất đối xứng gương" không được coi là tương đương.) Nói một cách hình thức, một phép quay của $S$ quanh một đường thẳng đi qua gốc tọa độ là một ma trận trực giao $4 \times 4$ có định thức bằng $1$ và bảo toàn $w + x + y + z$. Hãy tìm các ma trận như vậy cho (i) phép quay các lớp lục giác một góc $120^\circ$; (ii) phép quay các lớp tứ giác một góc $90^\circ$.
- **e)** Một polysphere phẳng thì tương đương với ảnh đối xứng gương của nó, bởi vì ta có thể quay $180^\circ$ quanh một đường thẳng nằm trong mặt phẳng của nó. Hãy tìm các ma trận $4 \times 4$ thích hợp mà nhờ đó ta có thể lấy đối xứng gương một cách hợp lệ các polysphere tương đương với (i) các polyomino; (ii) các polyhex.
- **f)** Chứng minh rằng mọi phép quay biến một polysphere thành một polysphere khác đều có thể thu được dưới dạng một tích của các ma trận được chỉ ra trong (d) và (e).

**355.** *[25]* Lý thuyết trong bài tập 354 cho phép ta biểu diễn các ô polysphere bằng ba tọa độ nguyên $xyz$, bởi vì $x$, $y$, và $z$ đều không âm trong các vị trí đặt cơ sở. Biến còn lại, $w$, là dư thừa (nhưng đáng để ghi nhớ trong đầu); nó luôn bằng $-x - y - z$.
- **a)** Đâu là một cách tốt để tìm tất cả các vị trí đặt cơ sở của một polysphere cho trước $\{x_1 y_1 z_1, x_2 y_2 z_2, \dots, x_n y_n z_n\}$? *Gợi ý:* Sử dụng bài tập 354 để tinh chỉnh phương pháp của bài tập 324.
- **b)** Bất kỳ ba điểm nào của không gian ba chiều cũng cùng nằm trong một mặt phẳng. Vì vậy bài tập 354(b) cho ta biết rằng chỉ có đúng bốn trisphere: một tromino, hai trihex, và một hình vừa là tromino vừa là trihex:

![Exercise 355b four trispheres: bent trisphere, straight trisphere (anthracene), phenalene, phenanthrene](../../assets/vol4b/fig_07_2_2_1_ex355b_trispheres.png)

  Các vị trí đặt cơ sở của chúng là gì?
- **c)** Theo bài tập 354(c), mọi vị trí đặt cơ sở của một tetrasphere đều xuất hiện trong đồ thị SGB $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$. Hãy sử dụng bài tập 7.2.2–75 để tìm tất cả các tập con liên thông bốn phần tử của đồ thị đó, và nhận diện tất cả các tetrasphere phân biệt. Mỗi tetrasphere xuất hiện bao nhiêu lần trong đồ thị đó?

**356.** *[23]* Các câu đố polysphere thường liên quan đến việc xây dựng ba loại hình dạng:

![Exercise 356 n-tetrahedron, m x n roof, stretched m x n roof](../../assets/vol4b/fig_07_2_2_1_ex356_roofs.png)

(Một mái nhà $n \times n$ hoặc mái nhà kéo giãn $n \times n$ được gọi là một "kim tự tháp bậc $n$" ($n$-pyramid) hoặc một "kim tự tháp kéo giãn bậc $n$".)
- **a)** Hãy định nghĩa mỗi cấu hình này bằng cách chỉ định một vị trí đặt cơ sở thích hợp.
- **b)** Mỗi hình dạng được minh họa đều được tạo từ 20 hình cầu, và mái nhà kéo giãn $4 \times 3$ cũng vậy. Hãy tìm tất cả các đa tập hợp gồm năm *tetrasphere* đủ để tạo nên các hình dạng này.

<!-- [Vol. 4B | Book Page 170 | PDF Page 190] -->
<a id="page-170"></a>

- **c)** Kim tự tháp bậc 4 và kim tự tháp kéo giãn bậc 4 liên quan đến 30 hình cầu. Những đa tập hợp gồm mười *trisphere* nào có khả năng tạo nên chúng?
- **d)** *Hình bát diện cụt* (truncated octahedron), biểu diễn tất cả các hoán vị của $\{1, 2, 3, 4\}$, là một tập con 24 ô đáng chú ý của $S$ (xem bài tập 5.1.1–10). Những đa tập hợp gồm sáu tetrasphere nào có thể xây dựng được nó?

**357.** *[M40]* Hãy khảo sát "các polysplatt", là các tập hợp những hình bát diện cụt có thể được xây dựng bằng cách dán các mặt kề nhau lại với nhau (hoặc mặt hình vuông hoặc mặt hình lục giác).

**358.** *[HM41]* Hãy khảo sát "các polyhexasphere", là các tập hợp liên thông gồm những hình cầu trong *cách xếp chặt lục giác* (hexagonal close packing). (Cách xếp chặt này khác với cách xếp chặt của bài tập 354 bởi vì mỗi hình cầu của một lớp lục giác nằm ngay phía trên một hình cầu ở cách nó 2 lớp, chứ không phải 3 lớp, về phía dưới.)

**359.** *[29]* Nick Baxter đã nghĩ ra một câu đố "Phân cắt hình vuông" (Square Dissection) trông có vẻ vô hại nhưng lại khó đến phát điên cho sự kiện Bữa tiệc Giải đố Quốc tế (International Puzzle Party) vào năm 2014, yêu cầu đặt phẳng chín mảnh

![Exercise 359 Nick Baxter's nine Square Dissection pieces](../../assets/vol4b/fig_07_2_2_1_ex359_baxter.png)

vào một hình vuông $65 \times 65$. Người ta nhanh chóng kiểm tra được rằng $17 \times 20 + 18 \times 20 + \dots + 24 \times 25 = 65^2$; thế nhưng dường như chẳng có cách xếp nào hiệu quả cả! Hãy giải câu đố của ông với sự trợ giúp của Thuật toán X.

► **360.** *[20]* Nhóm bài tập tiếp theo được dành cho việc phân rã các hình chữ nhật thành các hình chữ nhật, như trong mẫu hình mang phong cách Mondrian được hiển thị ở đây. *Dạng rút gọn* (reduction) của một mẫu hình như vậy thu được bằng cách làm biến dạng nó, nếu cần, sao cho nó khớp vào một lưới $m \times n$, với mỗi tọa độ dọc $\{0, 1, \dots, m\}$ được sử dụng trong ít nhất một đường ranh giới ngang và mỗi tọa độ ngang $\{0, 1, \dots, n\}$ được sử dụng trong ít nhất một đường ranh giới dọc. Chẳng hạn, mẫu hình được minh họa rút gọn về $\boxplus$, trong đó $m = 3$ và $n = 5$. (Hãy để ý rằng các hình chữ nhật ban đầu không nhất thiết phải có chiều rộng hay chiều cao là số hữu tỉ.)

![Exercise 360 Mondrianesque rectangle decomposition](../../assets/vol4b/fig_07_2_2_1_ex360_mondrian.png)

Một mẫu hình được gọi là *đã rút gọn* (reduced) nếu nó bằng với chính dạng rút gọn của nó. Hãy thiết kế một bài toán phủ chính xác mà nhờ đó Thuật toán M sẽ khám phá tất cả các phân rã đã rút gọn của một hình chữ nhật $m \times n$, khi biết $m$ và $n$. Có bao nhiêu phân rã như vậy là khả dĩ khi $(m, n) = (3, 5)$?

**361.** *[M25]* Số lượng tối đa các hình chữ nhật con trong một mẫu hình $m \times n$ đã rút gọn hiển nhiên là $mn$. Số lượng *tối thiểu* là bao nhiêu?

**362.** *[10]* Một mẫu hình đã rút gọn được gọi là *rút gọn nghiêm ngặt* (strictly reduced) nếu mỗi hình chữ nhật con $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ của nó có $(a, b) \ne (0, m)$ và $(c, d) \ne (0, n)$ — nói cách khác, nếu không có hình chữ nhật con nào "cắt xuyên suốt từ bên này sang bên kia". Hãy sửa đổi cách xây dựng của bài tập 360 sao cho nó chỉ tạo ra các nghiệm rút gọn nghiêm ngặt. Có bao nhiêu mẫu hình $3 \times 5$ là rút gọn nghiêm ngặt?

**363.** *[20]* Một phân rã hình chữ nhật được gọi là *không có đường đứt gãy* (faultfree) nếu nó không thể bị tách thành hai hay nhiều hình chữ nhật. Chẳng hạn, $\boxplus$ là *có* đường đứt gãy, bởi vì nó có một đường đứt gãy nằm giữa hàng 2 và hàng 3. (Dễ thấy rằng mọi mẫu hình đã rút gọn không có đường đứt gãy đều là rút gọn *nghiêm ngặt*, trừ khi $m = n = 1$.) Hãy sửa đổi cách xây dựng của bài tập 360 sao cho nó chỉ tạo ra các nghiệm không có đường đứt gãy. Có bao nhiêu mẫu hình $3 \times 5$ đã rút gọn là không có đường đứt gãy?

**364.** *[23]* Đúng hay sai: Mọi cách xếp chặt không có đường đứt gãy của một hình chữ nhật $m \times n$ bằng các tromino $1 \times 3$ đều là đã rút gọn, ngoại trừ trong các trường hợp tầm thường $(m, n) = (1, 3)$ hoặc $(3, 1)$.

**365.** *[22]* (*Các phân cắt pha tạp — Motley dissections.*) Nhiều phân rã thú vị nhất của một hình chữ nhật $m \times n$ liên quan đến các mẫu hình rút gọn nghiêm ngặt có các hình chữ nhật con $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i)$ thỏa mãn thêm điều kiện phụ

$$(a_i, b_i) \ne (a_j, b_j) \quad \text{và} \quad (c_i, d_i) \ne (c_j, d_j) \quad \text{khi } i \ne j.$$

<!-- [Vol. 4B | Book Page 171 | PDF Page 191] -->
<a id="page-171"></a>

Như vậy không có hai hình chữ nhật con nào bị cắt ra bởi cùng một cặp đường thẳng ngang hoặc dọc. Những "phân cắt pha tạp" (motley dissections) nhỏ nhất như vậy là các chong chóng $3 \times 3$, $\boxplus$ và $\boxplus$, được coi là về bản chất giống nhau bởi vì chúng là ảnh gương của nhau. Có tám hình chữ nhật pha tạp thực chất phân biệt có kích thước $4 \times n$, cụ thể là

![Exercise 365 eight essentially distinct motley rectangles of size 4 x n](../../assets/vol4b/fig_07_2_2_1_ex365_motley.png)

Hai hình $4 \times 4$ mỗi hình có thể được vẽ theo 8 cách khác nhau, dưới các phép xoay và lấy đối xứng gương. Tương tự, hầu hết các hình $4 \times 5$ có thể được vẽ theo 4 cách khác nhau. Nhưng hai hình cuối cùng chỉ có hai dạng, bởi vì chúng đối xứng dưới phép xoay $180^\circ$. (Và hai hình cuối cùng thực chất là tương đương, nếu ta tráo đổi hai tọa độ $x$ ở chính giữa.)

Hãy thiết kế một bài toán phủ chính xác mà nhờ đó Thuật toán M sẽ khám phá tất cả các phân cắt pha tạp của một hình chữ nhật $m \times n$, khi biết $m$ và $n$. (Khi $m = n = 4$ thuật toán phải tìm thấy $8 + 8$ nghiệm; khi $m = 4$ và $n = 5$ nó phải tìm thấy $4 + 4 + 4 + 4 + 2 + 2$ nghiệm.)

► **366.** *[25]* Cải tiến cách xây dựng của bài tập trước bằng cách tận dụng tính đối xứng để cắt giảm một nửa số lượng nghiệm. (Khi $m = 4$ bây giờ sẽ có $4 + 4$ nghiệm khi $n = 4$, và $2 + 2 + 2 + 2 + 1 + 1$ nghiệm khi $n = 5$.) *Gợi ý:* Một phân cắt pha tạp không bao giờ trùng hệt với ảnh đối xứng gương trái-phải của nó, vì vậy ta không cần thăm cả hai.

**367.** *[20]* *Bậc* (order) của một phân cắt pha tạp là số lượng hình chữ nhật con mà nó có. Không có phân cắt pha tạp nào có bậc sáu. Tuy nhiên, hãy chứng minh rằng có các phân cắt pha tạp $m \times m$ bậc $2m - 1$ và các phân cắt pha tạp $m \times (m + 1)$ bậc $2m$, với mọi $m > 3$.

**368.** *[M21]* (H. Postl, 2017.) Chứng minh rằng một phân cắt pha tạp $m \times n$ bậc $t$ chỉ có thể tồn tại nếu $n < 2t/3$. *Gợi ý:* Hãy xét các hình chữ nhật con kề nhau.

**369.** *[21]* Một phân cắt pha tạp $m \times n$ phải có bậc nhỏ hơn $\binom{m+1}{2}$, bởi vì chỉ có $\binom{m+1}{2} - 1$ khoảng $[a_i \mathinner{\ldotp\ldotp} b_i)$ được phép xuất hiện. Bậc tối đa thực sự có thể đạt được bởi một phân cắt pha tạp $m \times n$, với $m = 5$, $6$, và $7$, là bao nhiêu?

► **370.** *[23]* Giải thích cách sinh tất cả các phân cắt pha tạp $m \times n$ có tính đối xứng xoay $180^\circ$, như trong hai ví dụ cuối cùng của bài tập 365, bằng cách sửa đổi cách xây dựng của bài tập 366. (Nói cách khác, nếu $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ là một hình chữ nhật con của phân cắt, thì phần bù đối tâm của nó $[m - b \mathinner{\ldotp\ldotp} m - a) \times [n - d \mathinner{\ldotp\ldotp} n - c)$ cũng phải là một trong các hình chữ nhật con, có thể là chính hình đó.) Có bao nhiêu phân cắt như vậy có kích thước $8 \times 16$?

**371.** *[24]* Tính đối xứng cao hơn nữa có thể xảy ra khi $m = n$ (như trong hình chong chóng của bài tập 365).
- **a)** Giải thích cách sinh tất cả các phân cắt pha tạp $n \times n$ có tính đối xứng xoay $90^\circ$. Điều này có nghĩa là $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ kéo theo $[c \mathinner{\ldotp\ldotp} d) \times [n - b \mathinner{\ldotp\ldotp} n - a)$.
- **b)** Giải thích cách sinh tất cả các phân cắt pha tạp $n \times n$ đối xứng dưới phép phản xạ qua cả hai đường chéo chính. Điều này có nghĩa là $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ kéo theo $[c \mathinner{\ldotp\ldotp} d) \times [a \mathinner{\ldotp\ldotp} b)$ và $[n - d \mathinner{\ldotp\ldotp} n - c) \times [n - b \mathinner{\ldotp\ldotp} n - a)$, do đó kéo theo $[n - b \mathinner{\ldotp\ldotp} n - a) \times [n - d \mathinner{\ldotp\ldotp} n - c)$.
- **c)** Giá trị $n$ nhỏ nhất mà các nghiệm đối xứng thuộc kiểu (b) tồn tại là bao nhiêu?

► **372.** *[M35]* (*Sơ đồ mặt bằng — Floorplans.*) Nếu một phân rã hình chữ nhật thỏa mãn điều kiện tatami — "không có bốn hình chữ nhật nào gặp nhau tại một điểm" — thì nó thường được gọi là một *sơ đồ mặt bằng* (floorplan), và các hình chữ nhật con của nó được gọi là *các căn phòng* (rooms). Các đoạn thẳng giới hạn các căn phòng được gọi là *các đường ranh giới* (bounds). Có bốn khả năng xảy ra khi căn phòng $r$ tiếp giáp với đường ranh giới $s$: Hoặc $s \downarrow r$, $r \to s$, $r \downarrow s$, hoặc $s \to r$, lần lượt có nghĩa là biên trên, biên phải, biên dưới, hoặc biên trái của $r$ là một phần của $s$.

Chẳng hạn, các sơ đồ mặt bằng hiển thị ở trang kế tiếp có 10 căn phòng $\{\text{A}, \text{B}, \dots, \text{J}\}$, $7 + 6$ đường ranh giới $\{h_0, \dots, h_6, v_0, \dots, v_5\}$, và các quan hệ tiếp giáp sau đây: $h_0 \downarrow \text{A} \downarrow h_3 \downarrow \text{D} \downarrow h_5 \downarrow \text{E} \downarrow h_6$, $h_0 \downarrow \text{B} \downarrow h_1 \downarrow \text{C} \downarrow h_3 \downarrow \text{F} \downarrow h_6$, $h_1 \downarrow \text{G} \downarrow h_2 \downarrow \text{H} \downarrow h_4 \downarrow \text{I} \downarrow h_6$, $h_2 \downarrow \text{J} \downarrow h_6$; $v_0 \to \text{A} \to v_1 \to \text{B} \to v_5$, $v_1 \to \text{C} \to v_3 \to \text{H} \to v_4$, $v_0 \to \text{D} \to v_2 \to \text{F} \to v_3 \to \text{G} \to v_5$, $v_0 \to \text{E} \to v_2$, $v_3 \to \text{I} \to v_4 \to \text{J} \to v_5$.

<!-- [Vol. 4B | Book Page 172 | PDF Page 192] -->
<a id="page-172"></a>

![Exercise 372 four equivalent floorplans](../../assets/vol4b/fig_07_2_2_1_ex372_floorplans.png)

Hai sơ đồ mặt bằng có cùng các quan hệ tiếp giáp được coi là tương đương. Như vậy, cả bốn sơ đồ mặt bằng ở trên về bản chất là giống nhau, mặc dù chúng trông khá khác nhau: Đặc biệt, căn phòng $\text{C}$ không nhất thiết phải chồng lấn theo phương ngang với căn phòng $\text{D}$; ta chỉ yêu cầu $\text{C} \downarrow h_3 \downarrow \text{D}$.
- **a)** Ký hiệu $r \Downarrow r'$ có nghĩa là $r = r_0 \downarrow s_0 \downarrow r_1 \downarrow \dots \downarrow s_{k-1} \downarrow r_k = r'$ với một $k > 0$ nào đó; định nghĩa $r \Rightarrow r'$ một cách tương tự. Hãy chứng minh rằng $[r \Downarrow r'] + [r \Rightarrow r'] + [r' \Downarrow r] + [r' \Rightarrow r] = 1$, khi $r \ne r'$. *Gợi ý:* Mọi sơ đồ mặt bằng đều có các sơ đồ tương đương đường chéo và đường đối chéo duy nhất, như hình vẽ.
- **b)** Một *cây song sinh* (twin tree) là một cấu trúc dữ liệu có các nút $v$ mang bốn trường con trỏ, $\texttt{L0}(v)$, $\texttt{R0}(v)$, $\texttt{L1}(v)$, $\texttt{R1}(v)$. Nó xác định hai cây nhị phân $T_0$ và $T_1$ trên các nút đó, trong đó $T_\theta$ có gốc tại $\texttt{ROOT}\theta$ và có các liên kết con $(\texttt{L}\theta, \texttt{R}\theta)$. Hai cây này thỏa mãn $\text{inorder}(T_0) = \text{inorder}(T_1) = v_1\dots v_n$; $\texttt{R0}(v_k) = \Lambda \Longleftrightarrow \texttt{R1}(v_k) \ne \Lambda$, với $1 \le k < n$.

  Với mỗi căn phòng $r$, nếu góc trên bên trái của $r$ là một giao điểm chữ $\top$, hãy đặt $\texttt{L0}(r) \leftarrow \Lambda$ và $\texttt{L1}(r) \leftarrow r'$, trong đó $r'$ là căn phòng đối diện với $r$ tại góc đó; ngược lại hãy đảo vai trò của $\texttt{L0}$ và $\texttt{L1}$. Tương tự, đặt $\texttt{R0}(r) \leftarrow \Lambda$ và $\texttt{R1}(r) \leftarrow r'$ nếu góc dưới bên phải của $r$ là một giao điểm chữ $\dashv$, hoặc ngược lại trong trường hợp khác. (Sử dụng $r' = \Lambda$ tại các góc ngoài cùng.) Đồng thời đặt $\texttt{ROOT0}$ và $\texttt{ROOT1}$ là các căn phòng ở góc dưới bên trái và góc trên bên phải. Hãy chứng minh rằng một cây song sinh được tạo thành, rất thuận tiện cho việc biểu diễn sơ đồ mặt bằng này.

**373.** *[26]* Một "hình chữ nhật được phân rã hoàn hảo" (perfectly decomposed rectangle) bậc $t$ là một phân cắt không có đường đứt gãy của một hình chữ nhật thành $t$ hình chữ nhật con $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i)$ sao cho $2t$ kích thước chiều $b_1 - a_1$, $d_1 - c_1$, $\dots$, $b_t - a_t$, $d_t - c_t$ đều phân biệt. Chẳng hạn, năm hình chữ nhật có kích thước $1 \times 2$, $3 \times 7$, $4 \times 6$, $5 \times 10$, và $8 \times 9$ có thể được ghép lại để tạo thành hình vuông $13 \times 13$ được phân rã hoàn hảo như hiển thị ở đây. Các hình vuông được phân rã hoàn hảo *nhỏ nhất có thể* ở các bậc $5$, $6$, $7$, $8$, $9$, và $10$, có kích thước nguyên, là gì?

![Exercise 373 perfectly decomposed 13 x 13 square](../../assets/vol4b/fig_07_2_2_1_ex373_square.png)

**374.** *[M28]* Một "phân cắt không so sánh được" (incomparable dissection) bậc $t$ là một phân rã của một hình chữ nhật thành $t$ hình chữ nhật con, mà không có hình nào trong số đó có thể nằm vừa bên trong một hình khác. Nói cách khác, nếu chiều cao và chiều rộng của các hình chữ nhật con lần lượt là $h_1 \times w_1$, $\dots$, $h_t \times w_t$, thì ta không có cả $(h_i \le h_j \text{ và } w_i \le w_j)$ lẫn $(h_i \le w_j \text{ và } w_i \le h_j)$ khi $i \ne j$.
- **a)** Đúng hay sai: Một phân cắt không so sánh được thì được phân rã hoàn hảo.
- **b)** Đúng hay sai: Dạng rút gọn của một phân cắt không so sánh được là pha tạp (motley).
- **c)** Đúng hay sai: Dạng rút gọn của một phân cắt không so sánh được không thể là một hình chong chóng (pinwheel).
- **d)** Chứng minh rằng mọi phân cắt không so sánh được có bậc $\le 7$ đều rút gọn về phân cắt pha tạp $4 \times 4$ đầu tiên trong bài tập 365; và bảy vùng của nó có thể được gán nhãn như hình vẽ, với $h_7 < h_6 < \dots < h_2 < h_1$ và $w_1 < w_2 < \dots < w_6 < w_7$.

![Exercise 374d 7-region motley dissection](../../assets/vol4b/fig_07_2_2_1_ex374d_motley.png)

- **e)** Giả sử dạng rút gọn của một phân cắt không so sánh được là $m \times n$, và giả sử các vùng của nó đã được gán nhãn $\{1, \dots, t\}$. Khi đó có các số $x_1$, $\dots$, $x_n$, $y_1$, $\dots$, $y_m$ sao cho các chiều rộng là những tổng của các $x$ và các chiều cao là những tổng của các $y$. (Chẳng hạn, trong (d) ta có $w_2 = x_1$, $h_2 = y_1 + y_2 + y_3$, $w_7 = x_2 + x_3 + x_4$, $h_7 = y_1$, v.v.) Hãy chứng minh rằng một phân cắt như vậy tồn tại với $w_1 < w_2 < \dots < w_t$ khi và chỉ khi các bất đẳng thức tuyến tính $w_1 < w_2 < \dots < w_t$ có một nghiệm dương $(x_1, \dots, x_n)$ và các bất đẳng thức tuyến tính $h_1 > h_2 > \dots > h_t$ có một nghiệm dương $(y_1, \dots, y_m)$.

<!-- [Vol. 4B | Book Page 173 | PDF Page 193] -->
<a id="page-173"></a>

**375.** *[M29]* Trong tất cả các phân cắt không so sánh được ở bậc (a) bảy và (b) tám, giới hạn ở các kích thước nguyên, hãy tìm các hình chữ nhật có nửa chu vi (chiều cao cộng chiều rộng) nhỏ nhất có thể. Đồng thời hãy tìm *các hình vuông* nhỏ nhất có thể có các phân cắt không so sánh được theo số nguyên. *Gợi ý:* Chứng minh rằng có $2^t$ cách tiềm năng để trộn lẫn các $h$ với các $w$, bảo toàn thứ tự của chúng; và tìm nửa chu vi nhỏ nhất cho từng trường hợp trong số đó.

► **376.** *[M25]* Tìm bảy hình chữ nhật *khác nhau* có cùng diện tích $1/7$ có thể được ghép lại thành một hình vuông diện tích $1$, và chứng minh rằng đáp án là duy nhất.

**377.** *[M28]* Hai hình chữ nhật có hình dạng $h \times w$ và $h' \times w'$ có thể được *ghép nối* (concatenated) để tạo thành một hình chữ nhật lớn hơn có kích thước $(h + h') \times w$ nếu $w = w'$, hoặc có kích thước $h \times (w + w')$ nếu $h = h'$.
- **a)** Cho một tập hợp $S$ gồm các hình dạng hình chữ nhật, gọi $\Lambda(S)$ là tập hợp tất cả các hình dạng có thể được tạo ra từ các phần tử của $S$ bằng cách ghép nối lặp đi lặp lại. Hãy mô tả $\Lambda(\{1 \times 2, 3 \times 1\})$.
- **b)** Tìm $S \subseteq T$ nhỏ nhất sao cho $T \subseteq \Lambda(S)$, trong đó $T = \{h \times w \mid 1 < h < w\}$.
- **c)** Tập $S$ nhỏ nhất có $\Lambda(S) = \{h \times w \mid h, w > 1 \text{ và } hw \bmod 8 = 0\}$ là gì?
- **d)** Cho $m$ và $n$, hãy giải (c) với $\Lambda(S) = \{h \times w \mid h, w > m \text{ và } hw \bmod n = 0\}$.

► **378.** *[M30]* (*Định lý cơ sở hữu hạn.*) Tiếp tục bài tập 377, hãy chứng minh rằng *bất kỳ* tập hợp $T$ nào gồm các hình dạng hình chữ nhật cũng đều chứa một tập con hữu hạn $S$ sao cho $T \subseteq \Lambda(S)$.

► **379.** *[23]* Những hình chữ nhật $h \times w$ nào có thể được xếp chặt bằng các bản sao của pentomino $\text{Q}$? *Gợi ý:* Chỉ cần tìm một cơ sở hữu hạn cho tất cả các hình chữ nhật như vậy, sử dụng bài tập trước đó.

**380.** *[35]* Giải bài tập 379 cho pentomino $\text{Y}$.

**381.** *[20]* Chứng minh rằng $3n$ bản sao của hình dạng *không liên thông* '$\square\quad\square\!\square\quad\square$' có thể xếp chặt một hình chữ nhật $12 \times n$ với mọi giá trị $n$ đủ lớn.

► **382.** *[18]* Có một cách tự nhiên để mở rộng ý tưởng về phân cắt pha tạp lên ba chiều, bằng cách chia nhỏ một hình hộp chữ nhật $l \times m \times n$ thành các hình hộp con $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i) \times [e_i \mathinner{\ldotp\ldotp} f_i)$ không có các khoảng lặp lại $[a_i \mathinner{\ldotp\ldotp} b_i)$ hay $[c_i \mathinner{\ldotp\ldotp} d_i)$ hay $[e_i \mathinner{\ldotp\ldotp} f_i)$.

Chẳng hạn, Scott Kim đã khám phá ra một khối lập phương pha tạp $7 \times 7 \times 7$ đáng kinh ngạc bao gồm 23 khối riêng biệt, 11 khối trong số đó được minh họa ở đây. (Hai khối trong số đó bị khuất phía sau các khối khác.) Khối lập phương đầy đủ thu được bằng cách đặt một cách thích hợp ảnh gương của những mảnh này ở phía trước, cùng với một khối lập phương con $1 \times 1 \times 1$ ở chính giữa.

![Exercise 382 Scott Kim's motley 7x7x7 cube](../../assets/vol4b/fig_07_2_2_1_ex382_kim_cube.png)

Bằng cách nghiên cứu bức hình này, hãy chỉ ra rằng cấu trúc của Kim có thể được xác định bởi các khoảng tọa độ $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i) \times [e_i \mathinner{\ldotp\ldotp} f_i)$, với $0 \le a_i, b_i, c_i, d_i, e_i, f_i \le 7$ cho $1 \le i \le 23$, sao cho mẫu hình đối xứng dưới phép biến đổi $xyz \mapsto \bar{y}\bar{z}\bar{x}$. Nói cách khác, nếu $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d) \times [e \mathinner{\ldotp\ldotp} f)$ là một trong các hình hộp con, thì $[7 - d \mathinner{\ldotp\ldotp} 7 - c) \times [7 - f \mathinner{\ldotp\ldotp} 7 - e) \times [7 - b \mathinner{\ldotp\ldotp} 7 - a)$ cũng vậy.

**383.** *[29]* Sử dụng bài tập 382 để xây dựng một khối lập phương $92 \times 92 \times 92$ được phân rã hoàn hảo, bao gồm 23 hình hộp con có 69 kích thước nguyên phân biệt. (Xem bài tập 373.)

**384.** *[24]* Bằng cách tổng quát hóa các bài tập 365 và 366, hãy giải thích cách tìm *mọi* phân cắt pha tạp của một hình hộp chữ nhật $l \times m \times n$, sử dụng Thuật toán M. *Lưu ý:* Trong không gian ba chiều, điều kiện nghiêm ngặt '$(a_i, b_i) \ne (0, m)$ và $(c_i, d_i) \ne (0, n)$' của bài tập 362 phải trở thành

$$[(a_i, b_i) = (0, l)] + [(c_i, d_i) = (0, m)] + [(e_i, f_i) = (0, n)] \le 1.$$

Kết quả là gì khi $l = m = n = 7$?

**385.** *[M36]* (H. Postl, 2017.) Các hình hộp chữ nhật pha tạp lớn tùy ý có thể được xây dựng bằng cách lồng lặp đi lặp lại một hình hộp pha tạp vào bên trong một hình hộp khác (xem lời giải 367). Ta nói rằng một hình hộp pha tạp là *nguyên thủy* (primitive) nếu nó không chứa một hình hộp con pha tạp nào được lồng bên trong.

Có phải các hình hộp chữ nhật pha tạp nguyên thủy kích thước $l \times m \times n$ chỉ tồn tại khi $l = m = n = 7$ không?

<!-- [Vol. 4B | Book Page 174 | PDF Page 194] -->
<a id="page-174"></a>

► **386.** *[M34]* Một polyomino có thể có tám kiểu đối xứng khác nhau:

![Exercise 386 eight types of polyomino symmetry](../../assets/vol4b/fig_07_2_2_1_ex386_symmetry.png)

(Trường hợp (i) thường được gọi là đối xứng bậc 8; trường hợp (iii) thường được gọi là đối xứng tâm; trường hợp (vi) thường được gọi là đối xứng trái-phải. Các trường hợp (ii), (iv), (v) là đối xứng bậc 4; các trường hợp (ii) và (iii) là đối xứng xoay; các trường hợp (iv)–(vii) là đối xứng gương.) Trong mỗi trường hợp, một $n$-omino thuộc kiểu đối xứng đó đã được hiển thị, với $n$ nhỏ nhất.

Một polyiamond hoặc polyhex có thể có bao nhiêu kiểu đối xứng? Hãy đưa ra các ví dụ $n$-iamond và $n$-hex thuộc mỗi kiểu, với $n$ nhỏ nhất.

► **387.** *[M36]* Tiếp tục bài tập 386, một polycube có thể có bao nhiêu kiểu đối xứng? Hãy đưa ra một ví dụ cho mỗi kiểu, sử dụng số lượng khối lập phương con nhỏ nhất. (Lưu ý rằng phép phản xạ gương *không* phải là một phép đối xứng hợp lệ đối với một polycube; $\text{xoắn-trái} \ne \text{xoắn-phải}$!)

### BÀI TẬP — Bộ thứ ba

Các bài tập sau đây dựa trên một số câu đố logic hấp dẫn mới trở nên phổ biến gần đây: futoshiki, kenken, masyu, slitherlink, kakuro, v.v. Giống như sudoku, những câu đố này thường liên quan đến một mẫu hình ẩn giấu mà chỉ có thông tin bộ phận được tiết lộ. Mục đích của mỗi bài tập thường là thiết lập một bài toán phủ chính xác thích hợp, và sử dụng nó hoặc để giải một câu đố như vậy hoặc để sáng tạo ra những câu đố mới.

► **388.** *[21]* Mục tiêu của một câu đố *futoshiki* là suy luận ra các phần tử của một hình vuông Latinh bí mật, khi chỉ biết hai loại gợi ý: Một "gợi ý mạnh" (strong clue) là một phần tử tường minh; một "gợi ý yếu" (weak clue) là một quan hệ lớn-hơn giữa các phần tử lân cận. Các phần tử là những con số từ $1$ đến $n$, trong đó $n$ thường bằng $5$ như trong các ví dụ sau đây:

![Exercise 388 futoshiki puzzles (a), (b), (c)](../../assets/vol4b/fig_07_2_2_1_ex388_futoshiki.png)

Hãy giải các câu đố này bằng tay, sử dụng những nguyên lý kiểu sudoku.

**389.** *[20]* Hãy phác thảo một thuật toán đơn giản tìm các cận dưới và cận trên đơn giản cho mỗi phần tử là một phần của một gợi ý yếu trong một câu đố futoshiki, bằng cách sử dụng lặp đi lặp lại quy tắc là $a \le x < y \le b$ kéo theo $x \le b - 1$ và $y \ge a + 1$. (Thuật toán của bạn không nên cố gắng đưa ra các cận tốt nhất có thể; làm thế sẽ giải luôn cả câu đố! Nhưng nó phải suy ra được giá trị của năm phần tử trong câu đố (a) của bài tập 388, cũng như phần tử $(4, 2)$ của câu đố (b).)

► **390.** *[21]* Chứng minh rằng mọi câu đố futoshiki đều là một trường hợp đặc biệt của một bài toán phủ chính xác. Trên thực tế, hãy chỉ ra rằng mọi câu đố như vậy đều có thể được phát biểu theo ít nhất hai cách khác nhau:
- **a)** Sử dụng một *mẹo sắp thứ tự từng cặp* tương tự như (25) hoặc (26), để mã hóa các gợi ý yếu.
- **b)** Sử dụng *các điều khiển màu* để phát biểu một bài toán XCC thích hợp cho Thuật toán C.

**391.** *[20]* Một câu đố futoshiki được gọi là *hợp lệ* (valid) nếu nó có đúng một nghiệm. Hãy sử dụng Thuật toán X để sinh tất cả các hình vuông Latinh $5 \times 5$ khả dĩ. Giải thích tại sao nhiều hình trong số đó không thể là nghiệm của một câu đố futoshiki hợp lệ trừ khi câu đố đó có ít nhất một gợi ý mạnh.

<!-- [Vol. 4B | Book Page 175 | PDF Page 195] -->
<a id="page-175"></a>

► **392.** *[25]* Có $2^6 \binom{40}{6} = 245656320$ cách xây dựng một câu đố futoshiki $5 \times 5$ có sáu gợi ý yếu và không có gợi ý mạnh nào. Có bao nhiêu trong số chúng (a) là hợp lệ? (b) vô nghiệm? (c) có nhiều hơn một nghiệm? Đồng thời hãy làm mịn các số đếm đó, bằng cách xét xem có bao nhiêu câu đố như vậy thuộc các kiểu (a), (b), và (c) có ít nhất một "đường đi dài" $p < q < r < s < t$ (giống như đường đi hiện diện trong bài tập 388(a)). Hãy đưa ra một ví dụ cho mỗi trường hợp.

**393.** *[25]* Có $5^6 \binom{25}{6} = 2767187500$ cách xây dựng một câu đố futoshiki $5 \times 5$ có sáu gợi ý mạnh và không có gợi ý yếu nào. Có bao nhiêu trong số chúng (a) là hợp lệ? (b) vô nghiệm? (c) có nhiều hơn một nghiệm? Hãy đưa ra một ví dụ cho mỗi trường hợp.

**394.** *[29]* Chứng minh rằng mọi câu đố futoshiki $5 \times 5$ chỉ có năm gợi ý — mạnh, yếu, hoặc hỗn hợp cả hai — đều có ít nhất bốn nghiệm. Những câu đố nào đạt được giá trị tối thiểu này?

**395.** *[25]* Tiếp tục bài tập 391, hãy tìm một hình vuông Latinh $5 \times 5$ không thể là nghiệm của một câu đố futoshiki hợp lệ trừ khi có ít nhất *ba* gợi ý mạnh đã được cho.

► **396.** *[25]* Lấy cảm hứng từ bài tập 388(c), hãy xây dựng một câu đố futoshiki $9 \times 9$ hợp lệ có đường chéo chính chứa các gợi ý mạnh $(3, 1, 4, 1, 5, 9, 2, 6, 5)$ theo đúng thứ tự đó. Mọi gợi ý *khác* đều phải là một dấu '$<$' yếu — không phải dấu '$>$', không phải dấu '$\wedge$', không phải dấu '$\vee$'.

► **397.** *[30]* (*Giải cứu đàn cừu — Save the sheep.*) Cho một lưới trong đó một số ô đang có cừu đứng, mục tiêu của câu đố này là xây dựng một hàng rào giữ tất cả đàn cừu ở cùng một phía. Hàng rào phải bắt đầu và kết thúc tại mép ngoài của lưới, và nó phải đi theo các đường lưới mà không đi qua bất kỳ điểm nào hai lần. Hơn nữa, *đúng hai cạnh của mỗi ô vuông có cừu phải là một phần của hàng rào*. Chẳng hạn, hãy xét các lưới $5 \times 5$ sau đây:

![Exercise 397 Save the sheep 5x5 grids](../../assets/vol4b/fig_07_2_2_1_ex397_sheep.png)

Bốn con cừu ở bên trái chỉ có thể được "giải cứu" bằng hàng rào hiển thị ở chính giữa. Một khi bạn đã hiểu tại sao, bạn sẽ sẵn sàng giải cứu bốn con cừu ở bên phải.
- **a)** Giải thích làm thế nào Thuật toán C có thể giúp giải các câu đố như thế này, bằng cách chỉ ra rằng mọi nghiệm đều thỏa mãn một bài toán XCC nhất định. *Gợi ý:* Hãy tưởng tượng việc "tô màu" mỗi ô vuông bằng $0$ hoặc $1$, với $1$ biểu thị các ô nằm ở phía có cừu của hàng rào.
- **b)** Hãy nghĩ ra một câu đố $8 \times 8$ thú vị có nghiệm duy nhất và có nhiều nhất 10 con cừu.

**398.** *[23]* (*KenKen*®.) Một hình vuông Latinh bí mật có các phần tử là $\{1, 2, \dots, n\}$ thường có thể được suy luận ra thông qua số học. Một câu đố kenken chỉ định tổng, hiệu, tích, hoặc thương của các phần tử trong mỗi "lồng" (cage) của nó, vốn là các nhóm ô được biểu thị bằng những đường kẻ đậm, như trong các ví dụ sau đây:

![Exercise 398 KenKen puzzles (a), (b), (c)](../../assets/vol4b/fig_07_2_2_1_ex398_kenken.png)

(Khi phép toán là '$-$' hoặc '$\div$', lồng bắt buộc chỉ được có hai ô. Một lồng một ô chỉ đơn giản nêu nội dung của nó, không kèm theo phép toán nào; do đó lời giải cho ô đó là hiển nhiên không cần suy nghĩ.)

Các lồng trông khá giống các khối hộp của sudoku ghép hình (xem (34)); nhưng trên thực tế các quy tắc lại hoàn toàn khác: Hai phần tử của cùng một lồng có thể bằng nhau, nếu chúng thuộc về

<!-- [Vol. 4B | Book Page 176 | PDF Page 196] -->
<a id="page-176"></a>

các hàng khác nhau và các cột khác nhau. Chẳng hạn, gợi ý '$9\times$' trong (a) chỉ có thể đạt được bằng cách nhân ba phần tử $\{1, 3, 3\}$; do đó chỉ có đúng một cách điền vào lồng đó.

Hãy giải (a), (b), (c) bằng tay. Chỉ ra rằng một trong số chúng thực chất *không* phải là một câu đố hợp lệ.

► **399.** *[22]* Làm thế nào có thể thu được tất cả các nghiệm của một câu đố kenken bằng Thuật toán C?

**400.** *[21]* Nhiều gợi ý của một câu đố kenken thường hóa ra lại là dư thừa, theo nghĩa là nội dung của một lồng có thể đã được xác định hoàn toàn bởi các gợi ý từ những lồng khác. Chẳng hạn, hóa ra là bất kỳ gợi ý đơn lẻ nào trong câu đố 398(a) thực chất đều có thể được lược bỏ mà không làm phát sinh nghiệm mới.

Hãy tìm tất cả các tập con của 11 gợi ý đó đủ để xác định một hình vuông Latinh duy nhất.

**401.** *[22]* Tìm tất cả các câu đố kenken $4 \times 4$ có nghiệm duy nhất là hình vuông Latinh hiển thị ở bên phải, và có các lồng đều gồm hai ô. Hơn nữa, phải có đúng hai lồng cho mỗi phép toán trong bốn phép toán $+$, $-$, $\times$, $\div$.

$$\begin{matrix}
1234 \\
2143 \\
4312 \\
3421
\end{matrix}$$

**402.** *[24]* Giải câu đố kenken $12 \times 12$ này, sử dụng các chữ số thập lục phân từ $\texttt{1}$ đến $\texttt{C}$:

Các lồng năm ô của câu đố này có các gợi ý phép nhân, gắn liền với tên của mười hai pentomino:

$$\begin{aligned}
\text{O},\;& 9240\times \\
\text{P},\;& 5184\times \\
\text{Q},\;& 3168\times \\
\text{R},\;& 720\times \\
\text{S},\;& 15840\times \\
\text{T},\;& 19800\times \\
\text{U},\;& 10560\times \\
\text{V},\;& 4032\times \\
\text{W},\;& 1620\times \\
\text{X},\;& 5040\times \\
\text{Y},\;& 576\times \\
\text{Z},\;& 17248\times
\end{aligned}$$

![Exercise 402 12x12 hexadecimal kenken puzzle](../../assets/vol4b/fig_07_2_2_1_ex402_kenken12.png)

► **403.** *[31]* Lấy cảm hứng từ các bài tập 398(a) và 398(c), hãy xây dựng một câu đố kenken $9 \times 9$ hợp lệ có các gợi ý khớp chính xác với các chữ số thập phân của số $\pi$, tới nhiều chữ số nhất mà bạn có thể.

► **404.** *[25]* (*Hidato*®.) Một "nghiệm hidato" là một ma trận $m \times n$ có các phần tử là một hoán vị của $\{1, 2, \dots, mn\}$ sao cho các ô chứa $k$ và $k + 1$ nằm cạnh nhau, theo chiều ngang, chiều dọc, hoặc đường chéo, với $1 \le k < mn$. (Nói cách khác, nó chỉ định một đường đi Hamilton theo nước đi quân vua trên một bàn cờ $m \times n$.) Một "câu đố hidato" là một tập con của những con số đó, xác định duy nhất các số còn lại; người giải cần phải tái tạo toàn bộ đường đi từ các gợi ý đã cho.

![Exercise 404 Hidato puzzle steps (i), (ii), (iii), (iv)](../../assets/vol4b/fig_07_2_2_1_ex404_hidato.png)

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
\phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
\phantom{0} & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
\phantom{0} & 4 & 2 & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
\phantom{0} & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
4 & \phantom{0} & 2 & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
6 & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
16 & 3 & 14 & 1 \\ \hline
4 & 15 & 2 & 13 \\ \hline
5 & 9 & 10 & 12 \\ \hline
6 & 7 & 8 & 11 \\ \hline
\end{array} \\[24pt]
\text{(i)} & \text{(ii)} & \text{(iii)} & \text{(iv)}
\end{array}$$

Chẳng hạn, xét câu đố $4 \times 4$ (i). Chỉ có duy nhất một vị trí để đặt '$2$'. Sau đó có hai lựa chọn cho '$4$'; nhưng một trong hai lựa chọn đó làm bít góc trên bên trái (xem (ii)), vì vậy ta phải chọn vị trí kia. Tương tự, '$6$' không được phép làm bít bất kỳ góc nào. Do đó (iii) là bắt buộc; và rất dễ điền vào tất cả các ô trống còn lại, qua đó thu được nghiệm (iv).

Hãy giải thích cách mã hóa những câu đố như vậy để giải bằng Thuật toán C.

<!-- [Vol. 4B | Book Page 177 | PDF Page 197] -->
<a id="page-177"></a>

**405.** *[21]* Bài tập trước cần một chương trình con để xác định các đầu mút của tất cả các đường đi đơn có độ dài $1$, $2$, $\dots$, $L$ xuất phát từ một đỉnh $v$ cho trước trong một đồ thị cho trước. Bài toán đó là NP-khó; nhưng hãy phác thảo một thuật toán hoạt động tốt với $L$ nhỏ trong các đồ thị nhỏ.

**406.** *[16]* Hãy chỉ ra rằng câu đố hidato sau đây không khó như vẻ bề ngoài thoạt nhìn của nó:

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
19 & 52 & 53 & 54 & 4 & 62 & 63 & 64 \\ \hline
20 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 1 \\ \hline
21 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 60 \\ \hline
41 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 59 \\ \hline
31 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 58 \\ \hline
32 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 9 \\ \hline
33 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 10 \\ \hline
35 & 34 & 37 & 28 & 27 & 26 & 11 & 12 \\ \hline
\end{array}$$

► **407.** *[20]* Dưới đây là một mảng $4 \times 8$ kỳ lạ tương thích với 52 nghiệm hidato:

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
\phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} \\ \hline
22 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 12 \\ \hline
\phantom{00} & 29 & \phantom{00} & 26 & 16 & 8 & 3 & \phantom{00} \\ \hline
\phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} \\ \hline
\end{array}$$

Hãy biến nó thành một câu đố hidato hợp lệ bằng cách thêm đúng một gợi ý nữa.

**408.** *[28]* (N. Beluhov.) Xây dựng các câu đố hidato $6 \times 6$ có (a) chỉ năm gợi ý; (b) ít nhất mười tám gợi ý mà tất cả đều cần thiết.

► **409.** *[30]* Liệu 10 gợi ý đầu tiên của một câu đố hidato $10 \times 10$ có thể là 20 chữ số đầu tiên của số $\pi$ không?

**410.** *[22]* (*Slitherlink.*) Một lớp câu đố gây nghiện khác dựa trên việc tìm các đường đi khép kín hay "các vòng lặp" (loops) trong một đồ thị cho trước, khi các chu trình được phép phải thỏa mãn những ràng buộc nhất định. Chẳng hạn, một câu đố slitherlink quy định *số lượng cạnh của vòng lặp* bao quanh những ô cụ thể của một lưới hình chữ nhật, như trong sơ đồ (i) dưới đây.

Bước đầu tiên khi giải câu đố (i) là ghi nhận những nơi mà các cạnh bí mật chắc chắn vắng mặt hoặc chắc chắn có mặt. Các số $\texttt{0}$ không chỉ cấm các cạnh nằm ngay sát chúng mà còn cấm thêm một vài cạnh nữa, bởi vì đường đi không thể đi vào ngõ cụt. Ngược lại, số $\texttt{3}$ buộc đường đi phải đi qua góc trên bên trái; ta đi đến tình huống (ii):

![Exercise 410 Slitherlink steps (i)-(v)](../../assets/vol4b/fig_07_2_2_1_ex410_slitherlink_steps.png)

Một chút thử nghiệm bây giờ sẽ cho ta biết cạnh nào phải đi kèm với số $\texttt{1}$ ở phía dưới. Ta không được phép tạo thành hai vòng lặp rời nhau, như trong (iii) hoặc (iv). Và tuyệt vời thay: Có một nghiệm duy nhất, (v).

Những sơ đồ nào trong số các sơ đồ slitherlink $5 \times 5$ sau đây là những câu đố hợp lệ? Hãy giải chúng.

![Exercise 410 5x5 Slitherlink diagrams (a)-(d)](../../assets/vol4b/fig_07_2_2_1_ex410_slitherlink_abcd.png)

**411.** *[20]* Đúng hay sai: Một sơ đồ slitherlink có một gợi ý số được cho ở mọi ô luôn có nhiều nhất một nghiệm. *Gợi ý:* Hãy xét trường hợp $2 \times 2$.

<!-- [Vol. 4B | Book Page 178 | PDF Page 198] -->
<a id="page-178"></a>

► **412.** *[22]* Một "nghiệm yếu" (weak solution) của một sơ đồ slitherlink là một tập hợp các cạnh tuân thủ các ràng buộc số, và chạm vào mỗi đỉnh của lưới hoặc đúng hai lần hoặc không lần nào; nhưng nó có thể tạo thành bao nhiêu vòng lặp tùy ý. Chẳng hạn, sơ đồ của bài tập 410(i) có sáu nghiệm yếu, ba trong số đó được hiển thị ở 410(iii), (iv), và (v).

Hãy chỉ ra rằng có một cách rất đẹp để thu được tất cả các nghiệm yếu của một sơ đồ cho trước, bằng cách phát biểu một bài toán XCC thích hợp. *Gợi ý:* Hãy hình dung các cạnh như được tạo thành từ những viên gạch có tâm đặt tại các đỉnh, và sử dụng các tọa độ chẵn/lẻ như trong lời giải 133.

► **413.** *[30]* Giải thích cách sửa đổi Thuật toán C sao cho cách xây dựng của bài tập 412 sẽ chỉ tạo ra các nghiệm "một vòng duy nhất" thực thụ. Thuật toán sửa đổi của bạn không nên mang tính đặc thù riêng cho slitherlink; nó phải áp dụng được cho cả masyu và các câu đố khám phá vòng lặp khác.

**414.** *[25]* Lời giải "mạnh nhất có thể" cho bài tập 413 sẽ khiến Thuật toán C đã sửa đổi quay lui ngay khi lựa chọn hiện tại của màu các cạnh không tương thích với bất kỳ vòng lặp đơn nào. Hãy chỉ ra rằng thuật toán trong lời giải đó *không* mạnh nhất có thể, bằng cách kiểm tra hành vi của nó trên câu đố ở bên phải.

![Exercise 414 Slitherlink puzzle](../../assets/vol4b/fig_07_2_2_1_ex414_slitherlink.png)

► **415.** *[M33]* Có đúng $5 \cdot (2^{25} - 1)$ sơ đồ slitherlink khác rỗng kích thước $5 \times 5$ là "thuần nhất" (homogeneous), theo nghĩa là tất cả các gợi ý của chúng đều chỉ liên quan đến cùng một chữ số $d \in \{0, 1, 2, 3, 4\}$. (Xem bài tập 410(a)–(d).) Có bao nhiêu trong số chúng là các câu đố hợp lệ? Số lượng gợi ý tối thiểu và tối đa, đối với mỗi $d$, trong các câu đố không chứa gợi ý dư thừa là bao nhiêu?

**416.** *[M30]* Với mỗi $d \in \{0, 1, 2, 3, 4\}$, hãy xây dựng các sơ đồ slitherlink $n \times n$ hợp lệ có các gợi ý khác trống đều bằng $d$, cho vô số giá trị $n$.

**417.** *[M46]* (N. Beluhov, 2018.) Bài tập 410(a, b, d) minh họa ba câu đố slitherlink thuần nhất cùng hợp lệ trên chính xác cùng một mẫu bố trí các gợi ý khác trống. Có tồn tại vô số câu đố hình vuông như vậy không?

**418.** *[M29]* Một sơ đồ slitherlink $m \times n$ được gọi là *đối xứng* nếu các ô $(i, j)$ và $(m - 1 - i, n - 1 - j)$ cùng để trống hoặc cùng khác trống, với $0 \le i < m$ và $0 \le j < n$. (Nhiều câu đố trên lưới tuân theo quy tắc bất thành văn này.)
- **a)** Có đúng $6^{25} \approx 2.8 \times 10^{19}$ sơ đồ slitherlink kích thước $5 \times 5$, vì mỗi ô trong số 25 ô có thể chứa hoặc '$\texttt{0}$', '$\texttt{1}$', '$\texttt{2}$', '$\texttt{3}$', '$\texttt{4}$', hoặc '$\texttt{ }$'. Có bao nhiêu sơ đồ trong số đó là đối xứng?
- **b)** Có bao nhiêu sơ đồ đối xứng trong (a) là những câu đố hợp lệ?
- **c)** Có bao nhiêu câu đố hợp lệ trong số đó là *tối tiểu*, theo nghĩa là việc xóa đi các gợi ý khác trống tại $(i, j)$ và $(4 - i, 4 - j)$ sẽ làm cho nghiệm không còn duy nhất?
- **d)** Số lượng gợi ý tối thiểu trong một câu đố đối xứng $5 \times 5$ hợp lệ là bao nhiêu?
- **e)** Số lượng gợi ý tối đa trong một câu đố đối xứng $5 \times 5$ tối tiểu là bao nhiêu?

**419.** *[30]* Điều bất ngờ nào được ẩn giấu trong câu đố slitherlink đối xứng sau đây?

![Exercise 419 symmetrical Slitherlink puzzle](../../assets/vol4b/fig_07_2_2_1_ex419_slitherlink.png)

<!-- [Vol. 4B | Book Page 179 | PDF Page 199] -->
<a id="page-179"></a>

**420.** *[M22]* Xét một câu đố slitherlink $m \times n$ với $m$ và $n$ lẻ, có các số $\texttt{2}$ theo mẫu hình

![Exercise 420 Slitherlink pattern of 2s](../../assets/vol4b/fig_07_2_2_1_ex420_slitherlink2s.png)

(và có thể có các gợi ý khác). Hãy chứng minh rằng bài toán vô nghiệm nếu $m \bmod 4 = n \bmod 4 = 1$.

► **421.** *[20]* (*Masyu.*) Một câu đố masyu ("ảnh hưởng xấu"), giống như slitherlink, ẩn giấu một vòng lặp khép kín gồm các đoạn thẳng. Nhưng có hai điểm khác biệt quan trọng. Thứ nhất, vòng lặp đi qua *tâm* của các ô lưới, thay vì đi theo các cạnh. Thứ hai, không có đại lượng số nào liên quan cả; các gợi ý hoàn toàn mang tính trực quan và hình học.

Các gợi ý xuất hiện dưới dạng *các vòng tròn* mà vòng lặp bắt buộc phải đi qua: (i) Đường đi phải *rẽ góc* $90^\circ$ tại mỗi vòng tròn đen; nhưng nó phải đi *thẳng* qua hai ô lân cận ngay trước và ngay sau khi rẽ. (ii) Đường đi *không được* rẽ góc $90^\circ$ khi đi qua một vòng tròn trắng; và nó *không được* đi thẳng qua cả hai ô lân cận ngay trước và ngay sau khi đi thẳng qua đó. (Như vậy nó thực sự phải rẽ góc tại một hoặc cả hai ô lân cận đó. Ta có ít nhất một chỗ rẽ và ít nhất một đoạn thẳng cho mỗi gợi ý.)

Chẳng hạn, hãy xét một câu đố $5 \times 5$ với một gợi ý đen ở ô 02, và với các gợi ý trắng ở các ô 13, 30, 32, và 43 như hình vẽ. Vòng lặp rõ ràng sẽ phải bao gồm các đường đi con $20 \text{ --- } 30 \text{ --- } 40 \text{ --- } 41$ và $42 \text{ --- } 43 \text{ --- } 44 \text{ --- } 34$ theo một thứ tự nào đó. Nó cũng phải bao gồm hoặc $00 \text{ --- } 01 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$ hoặc $04 \text{ --- } 03 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$, do gợi ý đen. Nhưng phương án thứ hai là bất khả thi, bởi vì nó không để lại cách nào để đi thẳng qua gợi ý trắng ở ô 13. Do đó $10 \text{ --- } 00 \text{ --- } 01 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$ là bắt buộc; và cả $23 \text{ --- } 13 \text{ --- } 03 \text{ --- } 04 \text{ --- } 14 \text{ --- } 24 \text{ --- } 34$ nữa. (Ta không thể đi $24 \text{ --- } 23$, bởi vì làm vậy sẽ khép kín vòng lặp quá sớm.) Phần còn lại của đường đi bây giờ tự khắc khớp vào vị trí.

![Exercise 421 5x5 Masyu puzzle and partial loop](../../assets/vol4b/fig_07_2_2_1_ex421_masyu.png)

Hãy chỉ ra rằng một trong các gợi ý trong câu đố ví dụ này thực chất là dư thừa. Nhưng nếu bất kỳ gợi ý nào trong bốn gợi ý còn lại vắng mặt, hãy chỉ ra rằng sẽ có các nghiệm thay thế khả dĩ.

**422.** *[21]* Chứng minh rằng "các nghiệm yếu" của bất kỳ câu đố masyu cho trước nào cũng là các nghiệm của một bài toán XCC dễ dàng xây dựng được, bằng cách điều chỉnh lời giải của bài tập 412.

► **423.** *[M25]* Với mỗi cạnh trong số $(m - 1)n + m(n - 1)$ cạnh tiềm năng $e$ trong nghiệm của một câu đố masyu $m \times n$, gọi $x_e$ là biến Boole '$[e \text{ có mặt}]$'. Bài toán XCC được xây dựng trong bài tập 422 về bản chất là một tập hợp các ràng buộc trên những biến đó.

Hãy giải thích cách cải tiến mạnh mẽ cách xây dựng đó, bằng cách khai thác tính chất đặc biệt sau đây mà các câu đố masyu có được: Gọi $N$, $S$, $E$, và $W$ là các cạnh dẫn ra khỏi một ô chứa gợi ý. Nếu gợi ý có màu đen, ta có $N = {\sim}S$ và $E = {\sim}W$; nếu gợi ý có màu trắng, ta có $N = S$, $E = W$, và $E = {\sim}N$. (Như vậy mỗi gợi ý làm giảm số lượng các biến độc lập đi ít nhất là 2.)

► **424.** *[36]* Hãy thực hiện một nghiên cứu vét cạn về masyu $6 \times 6$, và thu thập bất kỳ số liệu thống kê nào mà bạn cho là đặc biệt thú vị. Chẳng hạn, có bao nhiêu trong số $3^{36} \approx 1.5 \times 10^{17}$ cách đặt các gợi ý trắng hoặc đen dẫn đến một câu đố hợp lệ? Những câu đố hợp lệ nào có ít gợi ý nhất? nhiều gợi ý nhất? vòng lặp ngắn nhất? vòng lặp dài nhất? chỉ toàn gợi ý trắng? chỉ toàn gợi ý đen? Có bao nhiêu câu đố trong số đó là *tối tiểu*, theo nghĩa là không có gợi ý nào của chúng có thể bị loại bỏ mà không làm xuất hiện thêm một nghiệm mới?

Có bao nhiêu trong số $2^{36} \approx 6.9 \times 10^{10}$ cách chiếm giữ các ô xuất hiện dưới dạng mẫu bố trí của các gợi ý trắng trong một câu đố hợp lệ? Có bao nhiêu trong số chúng xuất hiện dưới dạng mẫu bố trí của các gợi ý đen? Có bao nhiêu câu đố vẫn giữ nguyên tính hợp lệ khi đổi chỗ màu trắng và màu đen cho nhau? Bạn nghĩ câu đố masyu $6 \times 6$ nào là khó giải nhất?

<!-- [Vol. 4B | Book Page 180 | PDF Page 200] -->
<a id="page-180"></a>

**425.** *[28]* Nghiệm của một câu đố masyu được cấu thành từ năm loại "viên gạch": '$\ominus$', '$\bullet$', '$\boxminus$', '$\boxplus$', và ô trống. Chẳng hạn, nghiệm $3 \times 3$ hiển thị ở đây chứa hai viên gạch thuộc mỗi loại khác trống.

![Exercise 425 3x3 Masyu solution](../../assets/vol4b/fig_07_2_2_1_ex425_masyu_tiles.png)

Hãy tìm các câu đố $4 \times 4$, $5 \times 5$, và $6 \times 6$ có nghiệm duy nhất chứa đúng $k$ viên gạch thuộc mỗi loại khác trống, với mọi $k$ khả dĩ.

► **426.** *[31]* Hãy thu được một câu đố masyu hợp lệ từ sơ đồ (i) dưới đây bằng cách biến đổi mỗi gợi ý '$\circ$' thành hoặc '$\bigcirc$' hoặc '$\bullet$'.

![Exercise 426 Masyu diagrams (i) and (ii)](../../assets/vol4b/fig_07_2_2_1_ex426_masyu_pi.png)

► **427.** *[25]* Thiết kế một câu đố masyu $25 \times 25$ bằng cách chỉ thêm các gợi ý trắng vào sơ đồ (ii) ở trên. Tất cả các gợi ý của bạn phải bảo toàn tính đối xứng bậc 8 của mẫu hình này.

**428.** *[M28]* Với vô số giá trị $n$, hãy xây dựng một câu đố masyu $n \times n$ hợp lệ với $O(n)$ gợi ý mà vòng lặp của nó đi qua cả bốn ô ở góc, trong đó tất cả các gợi ý đều là (a) đen; (b) trắng.

**429.** *[21]* Một đường đi khép kín trên một lưới tam giác có thể có "các khúc cua gắt" (sharp turns), làm đổi hướng đi một góc $120^\circ$, hoặc "các khúc cua thoai thoải" (slack turns), làm đổi hướng đi một góc $60^\circ$, hoặc cả hai. Do đó *masyu tam giác* (triangular masyu) có ba loại gợi ý: '$\bullet$' cho các khúc cua gắt, '$\circ$' cho các khúc cua thoai thoải, và tất nhiên '$\bigcirc$' cho những chỗ đi thẳng không cua.
- **a)** Hãy giải các câu đố masyu tam giác thuần nhất sau đây:

![Exercise 429a homogeneous triangular masyu puzzles](../../assets/vol4b/fig_07_2_2_1_ex429a_trimasyu.png)

- **b)** Các mẫu hình sau đây cho masyu tam giác rõ ràng là không thể giải được. Nhưng hãy chỉ ra rằng mỗi mẫu hình trong số chúng *đều* giải được nếu các màu $\{\bigcirc, \circ, \bullet\}$ được hoán vị một cách thích hợp:

![Exercise 429b triangular masyu patterns with permuted colors](../../assets/vol4b/fig_07_2_2_1_ex429b_trimasyu.png)

► **430.** *[26]* (*Kakuro.*) Một câu đố kakuro giống như một câu đố ô chữ, ngoại trừ việc "các từ" của nó là các khối gồm hai hay nhiều chữ số khác không $\{1, 2, \dots, 9\}$, chứ không phải các xâu chữ cái. Các chữ số của mỗi khối phải phân biệt, và *tổng* của chúng được cho làm gợi ý. Mỗi ô cần điền thuộc về đúng một khối ngang và một khối dọc.

Chẳng hạn, câu đố mini-kakuro hiển thị ở đây chỉ có ba khối ngang và ba khối dọc. Hãy để ý rằng các tổng mong muốn được ghi ngay bên trái hoặc ngay phía trên mỗi khối; như vậy khối ngang đầu tiên cần được điền bằng hai chữ số có tổng bằng $5$, do đó có bốn khả năng: $14$, $23$, $32$, $41$. Khối dọc đầu tiên phải có tổng bằng $6$; lại có bốn khả năng, lần này là $15$, $24$, $42$, $51$ (bởi vì $33$ bị cấm). Khối ngang thứ hai có ba chữ số phải có tổng bằng $19$; nó ít bị ràng buộc hơn đáng kể. Thật vậy, có ba mươi cách để thu được tổng-19-trong-ba-ô, cụ thể là các hoán vị của $\{2, 8, 9\}$ hoặc $\{3, 7, 9\}$ hoặc $\{4, 6, 9\}$ hoặc $\{4, 7, 8\}$ hoặc $\{5, 6, 8\}$.

![Exercise 430 mini-kakuro puzzle](../../assets/vol4b/fig_07_2_2_1_ex430_minikakuro.png)

<!-- [Vol. 4B | Book Page 181 | PDF Page 201] -->
<a id="page-181"></a>

- **a)** Hãy giải câu đố trên. *Gợi ý:* Chỉ có duy nhất một khả năng cho góc dưới bên phải.
- **b)** Phác thảo một cách đơn giản để xây dựng một bảng gồm tất cả các tổ hợp thích hợp của tổng-$n$-trong-$k$-ô ($n$-in-$k$), với $2 \le k \le 9$ và $2 \le n \le 45$. Những giá trị $n$ và $k$ nào có nhiều tổ hợp nhất? *Gợi ý:* Sử dụng các bitmap.
- **c)** *Kakuro suy rộng* (Generalized kakuro) là một câu đố có liên quan, trong đó mỗi khối độ dài $k$ có một tập hợp các tổ hợp được chỉ định trước, được chọn từ $\binom{9}{k}$ khả năng (bất kể tổng của chúng là bao nhiêu). Chẳng hạn, giả sử ba khối ngang của mini-kakuro phải được điền lần lượt bằng các hoán vị của $\{1, 3\}$, $\{3, 5\}$, hoặc $\{5, 7\}$; $\{1, 3, 5\}$, $\{1, 7, 9\}$, $\{2, 4, 6\}$, $\{6, 8, 9\}$, hoặc $\{7, 8, 9\}$; $\{2, 4\}$, $\{4, 6\}$, hoặc $\{6, 8\}$; và yêu cầu tương tự cho ba khối dọc. Hãy tìm nghiệm duy nhất cho câu đố đó.
- **d)** Sẽ rất dễ để phát biểu kakuro thành một bài toán XCC, giống như ta đã làm với các hình vuông từ trong bài tập 87, bằng cách chỉ đơn giản đưa ra một tùy chọn cho mỗi cách điền khả dĩ của một khối. Nhưng bài toán thu được có thể khổng lồ: Chẳng hạn, các khối dài không phải là hiếm trong kakuro, và mỗi khối 9 chữ số sẽ có tới $9! = 362{,}880$ tùy chọn(!). Hãy chỉ ra rằng kakuro suy rộng *có thể* được phát biểu một cách hiệu quả thành một bài toán XCC.

► **431.** *[30]* Người phát minh ra kakuro, Jacob E. Funk ở Manitoba (người luôn gọi các câu đố của mình là "Cross Sums" — Tổng Đan Chéo), đã công bố thử thách sau đây trên các trang 50 và 66 của tạp chí *Dell Official Crossword Puzzles* số tháng 8/tháng 9 năm 1950:

![Exercise 431 Jacob E. Funk's 1950 Kakuro puzzle](../../assets/vol4b/fig_07_2_2_1_ex431_funk_kakuro.png)

Có rất nhiều cấu trúc tài tình hiện diện ở đây; nhưng thật không may, ông đã không nhận ra rằng có nhiều hơn một nghiệm. Hãy tìm tất cả các nghiệm, và thu được một câu đố hợp lệ bằng cách sửa lại một số gợi ý ban đầu của ông.

► **432.** *[M25]* Ta không thể chỉ đơn giản thiết kế các câu đố kakuro mới bằng cách điền ngẫu nhiên vào các ô trống rồi dùng các tổng thu được làm các ràng buộc, bởi vì đại đa số các tổng khả thi đều dẫn đến các nghiệm không duy nhất. Hãy kiểm chứng điều này bằng thực nghiệm cho các sơ đồ tổng quát

![Exercise 432 generic Kakuro diagrams (a) and (b)](../../assets/vol4b/fig_07_2_2_1_ex432_generic_kakuro.png)

Trong mỗi trường hợp, hãy xác định số lượng chính xác các cách điền vào những ô trống mà không lặp lại các chữ số trong bất kỳ hàng hay cột nào, cũng như chính xác có bao nhiêu sơ đồ đã điền như vậy có thể được khôi phục duy nhất từ các tổng khối của chúng. Hãy xét cả tính đối xứng.

<!-- [Vol. 4B | Book Page 182 | PDF Page 202] -->
<a id="page-182"></a>

**433.** *[26]* Sáu trong số các gợi ý tổng trong sơ đồ kakuro nhỏ này chưa được chỉ định:

![Exercise 433 Kakuro diagram with six unspecified clues](../../assets/vol4b/fig_07_2_2_1_ex433_kakuro_stars.png)

Có bao nhiêu cách để bạn có thể thu được các câu đố hợp lệ bằng cách chỉ định chúng?

**434.** *[30]* Chính xác có bao nhiêu sơ đồ kakuro khả dĩ trong một lưới $9 \times 9$? (Mỗi hàng và mỗi cột phải chứa ít nhất một khối gồm các ô trống, ngoại trừ hàng trên cùng và cột ngoài cùng bên trái hoàn toàn màu đen. Tất cả các khối phải có độ dài $\ge 2$. Các ô trống không nhất thiết phải liên thông theo nước đi quân xe.) Số lượng khối tối đa là bao nhiêu?

**435.** *[31]* Hãy thiết kế một câu đố kakuro hình chữ nhật sao cho các khối ở phía trên cùng của nghiệm là $31$, $41$, $59$, $26$, $53$, $58$, $97$ (mười bốn chữ số đầu tiên của số $\pi$).

► **436.** *[20]* (*Hitori.*) Hãy khép lại tuyển tập đa dạng các ví dụ này bằng cách xem xét một thử thách tổ hợp hoàn toàn khác. Một câu đố hitori ("một mình") là một mảng $m \times n$ trong đó ta cần phải gạch bỏ các phần tử cho đến khi đạt được ba điều kiện:
- **i)** Không có hàng hay cột nào chứa các phần tử lặp lại.
- **ii)** Các phần tử kề nhau không được cùng bị gạch bỏ.
- **iii)** Các phần tử còn lại liên thông theo nước đi quân xe.

Chẳng hạn, xét hình chữ nhật từ $4 \times 5$ ($\alpha$). Các điều kiện (i) và (ii) có thể được thỏa mãn theo mười sáu cách, chẳng hạn như ($\beta$) và ($\gamma$). Nhưng chỉ có ($\delta$) thỏa mãn thêm cả (iii).

![Exercise 436 Hitori word rectangle examples (alpha), (beta), (gamma), (delta)](../../assets/vol4b/fig_07_2_2_1_ex436_hitori_skiff.png)

Một ô bị gạch bỏ được gọi là ô đen; các ô còn lại là ô trắng. Trong khi giải một câu đố hitori, rất hữu ích khi *khoanh tròn* một phần tử chắc chắn sẽ trở thành ô trắng. Ban đầu ta có thể khoanh tròn tất cả "các hạt giống" (seeds) — tức những phần tử không trùng với bất kỳ phần tử nào khác trong cùng hàng hoặc cùng cột của chúng.

Chẳng hạn, câu đố ($\alpha$) có tám hạt giống. Nếu ta quyết định tô đen một ô, ta lập tức khoanh tròn các ô lân cận của nó (bởi vì chúng không thể cũng có màu đen). Như vậy, chẳng hạn, ta không nên gạch bỏ chữ $\texttt{E}$ ở ô $(2, 4)$: Làm vậy sẽ khoanh tròn chữ $\texttt{L}$ ở $(2, 3)$, buộc chữ $\texttt{L}$ kia phải có màu đen và cô lập chữ $\texttt{E}$ ở góc như trong ($\beta$).

![Exercise 436 Hitori seeds circled](../../assets/vol4b/fig_07_2_2_1_ex436_hitori_seeds.png)

Giá trị chính xác của một hạt giống không quan trọng đối với câu đố; nó có thể được thay thế bằng bất kỳ ký hiệu nào khác miễn là khác với mọi thứ khác trong hàng hoặc cột của nó.

Như thường lệ, ta nói rằng một câu đố hitori là *hợp lệ* nếu nó có đúng một nghiệm. Hãy giải thích tại sao (a) một câu đố hitori hợp lệ có đúng một nghiệm với tất cả các hạt giống đều màu trắng; (b) một câu đố hitori có nghiệm duy nhất với tất cả các hạt giống đều màu trắng là hợp lệ khi và chỉ khi tất cả các ô hạt giống *không* kề với ô đen trong nghiệm đó đều là "các điểm khớp" (articulation points) đối với tập hợp các ô trắng — tức là, việc loại bỏ chúng sẽ làm mất tính liên thông của các ô trắng. (Xem $(3, 1)$ và $(3, 2)$ trong ($\delta$).)

► **437.** *[21]* Một *nghiệm yếu* (weak solution) của một câu đố hitori là một nghiệm mà tất cả các hạt giống đều màu trắng, và thỏa mãn các tính chất (i) và (ii) của bài tập 436. Cho một câu đố hitori, hãy định nghĩa một bài toán XCC có các nghiệm chính là các nghiệm yếu của nó.

<!-- [Vol. 4B | Book Page 183 | PDF Page 203] -->
<a id="page-183"></a>

**438.** *[30]* Giải thích cách sửa đổi Thuật toán C sao cho, khi được cho một bài toán XCC từ cách xây dựng trong lời giải 437, nó sẽ chỉ tạo ra các nghiệm thỏa mãn thêm cả điều kiện liên thông (iii). *Gợi ý:* Xem bài tập 413; đồng thời hãy xét tính khả đạt (reachability).

**439.** *[M20]* Cho $G$ là một đồ thị trên tập đỉnh $V$. Một *lớp phủ hitori* (hitori cover) của $G$ là một tập hợp $U \subseteq V$ sao cho (i) $G \mid U$ liên thông; (ii) nếu $v \notin U$ và $u \text{ --- } v$ thì $u \in U$; (iii) nếu $u \in U$ và nếu $v \in U$ với mọi $u \text{ --- } v$, thì $G \mid (U \setminus u)$ không liên thông.
- **a)** Hãy mô tả một lớp phủ hitori theo thuật ngữ lý thuyết đồ thị tiêu chuẩn.
- **b)** Chứng minh rằng nghiệm của một câu đố hitori hợp lệ là một lớp phủ hitori của $P_m \mathbin{\square} P_n$.

**440.** *[21]* Đúng hay sai: Nếu chữ cái $\texttt{A}$ xuất hiện đúng hai lần ở hàng trên cùng của một câu đố hitori hợp lệ, thì đúng một trong hai lần xuất hiện đó sẽ sống sót trong nghiệm.

**441.** *[18]* Hãy mô tả mọi câu đố hitori hợp lệ có kích thước $1 \times n$ trên một bảng chữ cái gồm $d$ chữ cái.

► **442.** *[M33]* Liệt kê tất cả các lớp phủ hitori của $P_m \mathbin{\square} P_n$, với $1 \le m \le n \le 9$.

► **443.** *[M30]* Chứng minh rằng một lớp phủ hitori $m \times n$ có nhiều nhất $(mn + 2)/3$ ô đen.

**444.** *[M27]* Liệu một câu đố hitori $n \times n$ hợp lệ có thể liên quan đến ít hơn $2n/3$ phần tử phân biệt không? Hãy xây dựng một câu đố hợp lệ có kích thước $3k \times 3k$, chỉ sử dụng các phần tử $\{0, 1, \dots, 2k\}$.

► **445.** *[M22]* Thật đáng ngạc nhiên là rất khó xây dựng một câu đố hitori hợp lệ mà không có hạt giống nào. Trên thực tế, không có ví dụ $n \times n$ nào với $n \le 9$ ngoại trừ khi $n = 6$. Nhưng hóa ra lại có khá nhiều câu đố hitori $6 \times 6$ không hạt giống tồn tại.

Hãy xét năm lớp phủ hitori dưới đây. Xác định, cho mỗi lớp phủ trong số chúng, số lượng chính xác các câu đố hitori hợp lệ không có hạt giống nhận mẫu bố trí các ô trắng và đen đó làm nghiệm. *Gợi ý:* Trong một số trường hợp, câu trả lời là bằng không.

![Exercise 445 five 6x6 hitori covers (i)-(v)](../../assets/vol4b/fig_07_2_2_1_ex445_hitori_covers.png)

► **446.** *[24]* Các chữ số của số $e$, $2.718281828459045\dots$, nổi tiếng là có một mẫu lặp lại kỳ lạ. Trên thực tế, 25 chữ số đầu tiên thực sự xác định một câu đố hitori $5 \times 5$ hợp lệ! Xác suất để một mảng $5 \times 5$ ngẫu nhiên gồm các chữ số thập phân có tính chất đó là bao nhiêu? Thế còn các chữ số bát phân thì sao? Các chữ số thập lục phân thì sao?

**447.** *[22]* (Johan de Ruiter.) Có tồn tại bất kỳ giá trị nào của $m > 1$ và $n > 1$ mà $mn$ chữ số đầu tiên của số $\pi$ xác định một câu đố hitori $m \times n$ hợp lệ không?

**448.** *[22]* Có hình vuông nào trong số 31344 hình vuông từ kép được tạo từ $\texttt{WORDS}(3000)$ tạo thành các câu đố hitori hợp lệ không? (Xem bài tập 87.)

**449.** *[40]* (*Những viên ngọc ẩn giấu.*) Johan de Ruiter đã nhận thấy vào năm 2017 rằng George Orwell đã đưa một câu đố hitori hợp lệ vào cuốn tiểu thuyết *Nineteen Eighty-Four* (*1984*, phần 2, chương 9) của ông:

![Exercise 449 Orwell's 5x9 hitori puzzle](../../assets/vol4b/fig_07_2_2_1_ex449_orwell_hitori.png)

$$\begin{array}{|c|c|c|c|c|c|c|c|c|}
\hline
\texttt{B} & \texttt{E} & \texttt{I} & \texttt{N} & \texttt{G} & \texttt{I} & \texttt{N} & \texttt{A} & \texttt{M} & \texttt{I} \\ \hline
\texttt{N} & \texttt{O} & \texttt{R} & \texttt{I} & \texttt{T} & \texttt{Y} & \texttt{E} & \texttt{V} & \texttt{E} & \texttt{N} \\ \hline
\texttt{A} & \texttt{M} & \texttt{I} & \texttt{N} & \texttt{O} & \texttt{R} & \texttt{I} & \texttt{T} & \texttt{Y} & \texttt{O} \\ \hline
\texttt{F} & \texttt{O} & \texttt{N} & \texttt{E} & \texttt{D} & \texttt{I} & \texttt{D} & \texttt{N} & \texttt{O} & \texttt{T} \\ \hline
\texttt{M} & \texttt{A} & \texttt{K} & \texttt{E} & \texttt{Y} & \texttt{O} & \texttt{U} & \texttt{M} & \texttt{A} & \texttt{D} \\ \hline
\end{array}$$

Liệu Homer, Shakespeare, Tolstoy, và những tác giả khác có vô tình tạo ra các câu đố hitori không?

**450.** *[22]* Sử dụng Thuật toán X để giải bài toán "tot tibi sunt dotes" của Mục 7.2.1.7.

<!-- [Vol. 4B | Book Page 184 | PDF Page 204] -->
<a id="page-184"></a>

> *Chúng ta nên "đề cao" vai trò của sự vui chơi.*  
> — FRANCIS EDWARD SU, "Mathematics for Human Flourishing" (2017)
