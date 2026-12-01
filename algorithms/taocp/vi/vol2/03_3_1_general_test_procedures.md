<!-- [Vol. 2 | Book Page 41 | PDF Page 53] -->

## 3.3. CÁC KIỂM ĐỊNH THỐNG KÊ (STATISTICAL TESTS)

MỤC ĐÍCH CHÍNH CỦA CHÚNG TA là thu được các dãy số hành xử như thể chúng là ngẫu nhiên. Cho đến nay chúng ta đã thấy cách làm cho chu kỳ của một dãy đủ dài để trong thực tế nó sẽ không bao giờ lặp lại; đây là một tiêu chuẩn quan trọng, nhưng hoàn toàn không đảm bảo rằng dãy đó sẽ hữu ích trong các ứng dụng. Vậy thì làm thế nào chúng ta có thể quyết định xem một dãy có đủ ngẫu nhiên hay không?

Nếu chúng ta đưa cho một người được chọn ngẫu nhiên một cây bút chì và tờ giấy rồi yêu cầu anh ta viết ra 100 chữ số thập phân ngẫu nhiên, cơ hội để anh ta tạo ra một kết quả thỏa đáng là rất mong manh. Con người có xu hướng tránh những thứ có vẻ không ngẫu nhiên, chẳng hạn như các cặp chữ số liền kề bằng nhau (mặc dù cứ khoảng 10 chữ số thì phải có một chữ số bằng với chữ số đứng ngay trước nó). Và nếu chúng ta cho chính người đó xem một bảng các chữ số thực sự ngẫu nhiên, rất có thể anh ta sẽ bảo chúng ta rằng chúng chẳng ngẫu nhiên chút nào; mắt anh ta sẽ phát hiện ra một số tính quy luật bề ngoài nào đó.

Theo Tiến sĩ I. J. Matrix (được Martin Gardner trích dẫn trên tạp chí *Scientific American*, tháng 1 năm 1965), “Các nhà toán học coi khai triển thập phân của $\pi$ là một chuỗi ngẫu nhiên, nhưng đối với một nhà thần số học hiện đại thì nó lại giàu những khuôn mẫu đáng kinh ngạc.” Chẳng hạn, Tiến sĩ Matrix đã chỉ ra rằng số có hai chữ số đầu tiên được lặp lại trong khai triển của $\pi$ là 26, và lần xuất hiện thứ hai của nó nằm ngay chính giữa một khuôn mẫu lặp lại kỳ lạ:

![Khuôn mẫu lặp lại trong khai triển thập phân của pi](../../assets/vol2/pi_pattern_3_3_eq1.png)

$$3.14159\overbrace{26}53589\underbrace{79}\underbrace{32}\underbrace{38}46\overbrace{26}43\underbrace{38}\underbrace{32}\underbrace{79}50 \tag{1}$$

Sau khi liệt kê thêm khoảng một tá tính chất nữa của các chữ số này, ông nhận xét rằng $\pi$, khi được giải mã đúng đắn, sẽ truyền tải toàn bộ lịch sử của nhân loại!

Tất cả chúng ta đều nhận thấy các khuôn mẫu trong số điện thoại, biển số xe, v.v. của mình để hỗ trợ trí nhớ. Ý chính của những nhận xét này là chúng ta không thể tin cậy vào sự phán đoán chủ quan của bản thân để kết luận xem một dãy số có ngẫu nhiên hay không. Phải áp dụng một số phép kiểm định cơ học không thiên lệch.

Lý thuyết thống kê cung cấp cho chúng ta một số độ đo định lượng cho tính ngẫu nhiên. Theo đúng nghĩa đen, có vô số phép kiểm định có thể được nghĩ ra; chúng ta sẽ thảo luận những phép kiểm định đã được chứng minh là hữu ích nhất, giàu tính gợi mở nhất và dễ dàng thích nghi nhất với việc tính toán bằng máy tính.

Nếu một dãy hành xử ngẫu nhiên đối với các phép kiểm định $T_1$, $T_2$, $\dots$, $T_n$, thì nói chung chúng ta không thể *chắc chắn* rằng nó sẽ không thất bại thảm hại khi phải chịu thêm một phép kiểm định $T_{n+1}$ nữa. Tuy nhiên, mỗi phép kiểm định lại mang đến cho chúng ta ngày càng nhiều sự tin tưởng hơn vào tính ngẫu nhiên của dãy. Trong thực tế, chúng ta áp dụng khoảng nửa tá các loại kiểm định thống kê khác nhau cho một dãy, và nếu nó vượt qua chúng một cách thỏa đáng thì chúng ta coi nó là ngẫu nhiên — khi đó nó được suy đoán là vô tội cho đến khi bị chứng minh là có tội.

Mỗi dãy số dự kiến được sử dụng rộng rãi đều cần phải được kiểm định cẩn thận, vì vậy các mục tiếp theo sẽ giải thích cách thức tiến hành các phép kiểm định một cách thích hợp. Có hai loại kiểm định được phân biệt: *kiểm định thực nghiệm* (empirical tests), trong đó máy tính thao tác trên các nhóm số của dãy và tính giá trị của một số đại lượng thống kê nhất định; và *kiểm định lý thuyết* (theoretical tests), trong đó chúng ta thiết lập các đặc trưng của dãy bằng cách

<!-- [Vol. 2 | Book Page 42 | PDF Page 54] -->

sử dụng các phương pháp số học dựa trên quy tắc truy hồi được dùng để tạo thành dãy đó.

Nếu bằng chứng không diễn ra như mong muốn, độc giả có thể thử các kỹ thuật trong cuốn *How to Lie With Statistics* (Làm thế nào để nói dối bằng thống kê) của Darrell Huff (Norton, 1954).

### 3.3.1. Các thủ tục kiểm định tổng quát để nghiên cứu dữ liệu ngẫu nhiên (General Test Procedures for Studying Random Data)

**A. Các kiểm định “Khi bình phương” (“Chi-square” tests).** Kiểm định khi bình phương (kiểm định $\chi^2$) có lẽ là phép kiểm định được biết đến nhiều nhất trong tất cả các kiểm định thống kê, và nó là một phương pháp cơ bản được sử dụng kết hợp với nhiều phép kiểm định khác. Trước khi xem xét ý tưởng tổng quát, chúng ta hãy xét một ví dụ cụ thể của kiểm định khi bình phương khi được áp dụng vào việc gieo xúc xắc. Sử dụng hai con xúc xắc “chuẩn” (mỗi con, một cách độc lập, được giả sử là cho ra các giá trị $1$, $2$, $3$, $4$, $5$, hoặc $6$ với xác suất bằng nhau), bảng sau đây cho biết xác suất thu được một tổng cho trước, $s$, trong một lần gieo:
$$\begin{array}{rccccccccccc}
\text{giá trị của } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{xác suất, } p_s = & \frac{1}{36} & \frac{1}{18} & \frac{1}{12} & \frac{1}{9} & \frac{5}{36} & \frac{1}{6} & \frac{5}{36} & \frac{1}{9} & \frac{1}{12} & \frac{1}{18} & \frac{1}{36}
\end{array} \tag{1}$$
Ví dụ, giá trị $4$ có thể được gieo theo ba cách: $1 + 3$, $2 + 2$, $3 + 1$; điều này chiếm $\frac{3}{36} = \frac{1}{12} = p_4$ trong số $36$ kết quả có thể xảy ra.

Nếu chúng ta gieo xúc xắc $n$ lần, trung bình chúng ta sẽ nhận được giá trị $s$ xấp xỉ $np_s$ lần. Chẳng hạn, trong $144$ lần gieo chúng ta sẽ nhận được giá trị $4$ khoảng $12$ lần. Bảng dưới đây cho thấy những kết quả *thực tế* đã thu được trong một chuỗi cụ thể gồm $144$ lần gieo xúc xắc:
$$\begin{array}{rccccccccccc}
\text{giá trị của } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{số quan sát được, } Y_s = & 2 & 4 & 10 & 12 & 22 & 29 & 21 & 15 & 14 & 9 & 6 \\[4pt]
\text{số kỳ vọng, } np_s = & 4 & 8 & 12 & 16 & 20 & 24 & 20 & 16 & 12 & 8 & 4
\end{array} \tag{2}$$
Hãy chú ý rằng số quan sát được đều khác với số kỳ vọng trong mọi trường hợp; trên thực tế, các lần gieo xúc xắc ngẫu nhiên sẽ hầu như chẳng bao giờ cho ra tần số *chính xác* như lý thuyết. Có $36^{144}$ chuỗi khả dĩ của $144$ lần gieo, tất cả đều có khả năng xảy ra ngang nhau. Một trong các chuỗi này bao gồm toàn các tổng bằng 2 (“mắt rắn” — snake eyes), và bất kỳ ai gieo ra $144$ lần mắt rắn liên tiếp đều sẽ tin chắc rằng cặp xúc xắc đã bị gắn chì (gian lận). Thế nhưng chuỗi gồm toàn các số 2 cũng có xác suất xảy ra đúng bằng bất kỳ chuỗi cụ thể nào khác nếu chúng ta chỉ định kết quả của từng lần gieo trên từng con xúc xắc.

Trước thực tế này, làm sao chúng ta có thể kiểm định xem một cặp xúc xắc cho trước có bị gắn chì hay không? Câu trả lời là chúng ta không thể đưa ra một khẳng định có-không dứt khoát, nhưng chúng ta có thể đưa ra một câu trả lời *mang tính xác suất*. Chúng ta có thể nói được một số loại biến cố nhất định là có khả năng cao hay thấp đến mức nào.

Một cách tiến hành khá tự nhiên trong ví dụ trên là xét bình phương của độ lệch giữa các số quan sát được $Y_s$ và các số kỳ vọng $np_s$. Chúng ta có thể cộng chúng lại với nhau, thu được
$$V = (Y_2 - np_2)^2 + (Y_3 - np_3)^2 + \cdots + (Y_{12} - np_{12})^2. \tag{3}$$
Một cặp xúc xắc tồi sẽ dẫn đến một giá trị $V$ tương đối cao; và với bất kỳ giá trị cho trước nào của $V$, chúng ta đều có thể hỏi, “Xác suất để $V$ đạt mức cao như thế này khi sử dụng xúc xắc chuẩn là bao nhiêu?”

<!-- [Vol. 2 | Book Page 43 | PDF Page 55] -->

Nếu xác suất này rất nhỏ, chẳng hạn $\frac{1}{100}$, chúng ta sẽ biết rằng chỉ khoảng một lần trong $100$ lần thì xúc xắc chuẩn mới cho ra các kết quả lệch xa khỏi các con số kỳ vọng đến thế, và chúng ta sẽ có cơ sở rõ ràng để nghi ngờ. (Tuy nhiên, hãy nhớ rằng ngay cả xúc xắc *tốt* cũng sẽ cho ra một giá trị $V$ cao như vậy khoảng một lần trong một trăm lần, vì vậy một người thận trọng sẽ lặp lại thí nghiệm để xem liệu giá trị cao của $V$ có lặp lại hay không.)

Thống kê $V$ trong (3) gán trọng số ngang nhau cho $(Y_7 - np_7)^2$ và $(Y_2 - np_2)^2$, mặc dù $(Y_7 - np_7)^2$ có khả năng cao hơn khá nhiều so với $(Y_2 - np_2)^2$ vì tổng 7 xuất hiện thường xuyên gấp khoảng sáu lần so với tổng 2. Hóa ra thống kê “đúng đắn”, ít nhất là thống kê đã được chứng minh là quan trọng nhất, sẽ chỉ gán cho $(Y_7 - np_7)^2$ trọng số bằng $\frac{1}{6}$ so với $(Y_2 - np_2)^2$, và chúng ta cần đổi (3) thành công thức sau đây:
$$V = \frac{(Y_2 - np_2)^2}{np_2} + \frac{(Y_3 - np_3)^2}{np_3} + \cdots + \frac{(Y_{12} - np_{12})^2}{np_{12}}. \tag{4}$$
Đại lượng này được gọi là thống kê “khi bình phương” của các đại lượng quan sát được $Y_2, \dots, Y_{12}$ trong thí nghiệm gieo xúc xắc. Đối với dữ liệu trong (2), ta tìm được
$$V = \frac{(2 - 4)^2}{4} + \frac{(4 - 8)^2}{8} + \cdots + \frac{(9 - 8)^2}{8} + \frac{(6 - 4)^2}{4} = 7\frac{7}{48}. \tag{5}$$
Tất nhiên, câu hỏi quan trọng lúc này là: “Liệu $7\frac{7}{48}$ có phải là một giá trị cao đến mức khó tin mà $V$ nhận lấy hay không?” Trước khi trả lời câu hỏi này, chúng ta hãy xét ứng dụng tổng quát của phương pháp khi bình phương.

Tổng quát, giả sử rằng mỗi quan sát có thể rơi vào một trong $k$ phân loại (categories). Chúng ta lấy $n$ *quan sát độc lập*; điều này có nghĩa là kết quả của một quan sát hoàn toàn không có ảnh hưởng gì đến kết quả của bất kỳ quan sát nào khác. Gọi $p_s$ là xác suất để mỗi quan sát rơi vào phân loại $s$, và gọi $Y_s$ là số quan sát *thực sự* rơi vào phân loại $s$. Chúng ta lập đại lượng thống kê
$$V = \sum_{s=1}^k \frac{(Y_s - np_s)^2}{np_s}. \tag{6}$$
Trong ví dụ của chúng ta ở trên, có mười một kết quả khả dĩ cho mỗi lần gieo xúc xắc, vì vậy $k = 11$. (Phương trình (6) là một sự thay đổi ký hiệu nhỏ so với phương trình (4), bởi vì chúng ta đang đánh số các khả năng từ $1$ đến $k$ thay vì từ $2$ đến $12$.)

Bằng cách khai triển $(Y_s - np_s)^2 = Y_s^2 - 2np_s Y_s + n^2 p_s^2$ trong (6), và sử dụng các sự kiện là
$$\begin{aligned}
Y_1 + Y_2 + \cdots + Y_k &= n, \\
p_1 + p_2 + \cdots + p_k &= 1,
\end{aligned} \tag{7}$$
chúng ta đi đến công thức
$$V = \frac{1}{n} \sum_{s=1}^k \left(\frac{Y_s^2}{p_s}\right) - n, \tag{8}$$
thường giúp cho việc tính toán $V$ trở nên dễ dàng hơn đôi chút.

<!-- [Vol. 2 | Book Page 44 | PDF Page 56] -->

**Bảng 1**
MỘT SỐ ĐIỂM PHẦN TRĂM CHỌN LỌC CỦA PHÂN PHỐI KHI BÌNH PHƯƠNG

| | $p = 1\%$ | $p = 5\%$ | $p = 25\%$ | $p = 50\%$ | $p = 75\%$ | $p = 95\%$ | $p = 99\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\nu = 1$ | $0.00016$ | $0.00393$ | $0.1015$ | $0.4549$ | $1.323$ | $3.841$ | $6.635$ |
| $\nu = 2$ | $0.02010$ | $0.1026$ | $0.5754$ | $1.386$ | $2.773$ | $5.991$ | $9.210$ |
| $\nu = 3$ | $0.1148$ | $0.3518$ | $1.213$ | $2.366$ | $4.108$ | $7.815$ | $11.34$ |
| $\nu = 4$ | $0.2971$ | $0.7107$ | $1.923$ | $3.357$ | $5.385$ | $9.488$ | $13.28$ |
| $\nu = 5$ | $0.5543$ | $1.1455$ | $2.675$ | $4.351$ | $6.626$ | $11.07$ | $15.09$ |
| $\nu = 6$ | $0.8721$ | $1.635$ | $3.455$ | $5.348$ | $7.841$ | $12.59$ | $16.81$ |
| $\nu = 7$ | $1.239$ | $2.167$ | $4.255$ | $6.346$ | $9.037$ | $14.07$ | $18.48$ |
| $\nu = 8$ | $1.646$ | $2.733$ | $5.071$ | $7.344$ | $10.22$ | $15.51$ | $20.09$ |
| $\nu = 9$ | $2.088$ | $3.325$ | $5.899$ | $8.343$ | $11.39$ | $16.92$ | $21.67$ |
| $\nu = 10$ | $2.558$ | $3.940$ | $6.737$ | $9.342$ | $12.55$ | $18.31$ | $23.21$ |
| $\nu = 11$ | $3.053$ | $4.575$ | $7.584$ | $10.34$ | $13.70$ | $19.68$ | $24.72$ |
| $\nu = 12$ | $3.571$ | $5.226$ | $8.438$ | $11.34$ | $14.85$ | $21.03$ | $26.22$ |
| $\nu = 15$ | $5.229$ | $7.261$ | $11.04$ | $14.34$ | $18.25$ | $25.00$ | $30.58$ |
| $\nu = 20$ | $8.260$ | $10.85$ | $15.45$ | $19.34$ | $23.83$ | $31.41$ | $37.57$ |
| $\nu = 30$ | $14.95$ | $18.49$ | $24.48$ | $29.34$ | $34.80$ | $43.77$ | $50.89$ |
| $\nu = 50$ | $29.71$ | $34.76$ | $42.94$ | $49.33$ | $56.33$ | $67.50$ | $76.15$ |
| $\nu > 30$ | \multicolumn{7}{c}{$\nu + \sqrt{2\nu}\,x_p + \frac{2}{3}x_p^2 - \frac{2}{3} + O(1/\sqrt{\nu}\,)$} |
| $x_p =$ | $-2.33$ | $-1.64$ | $-.674$ | $0.00$ | $0.674$ | $1.64$ | $2.33$ |

*(Để xem thêm các giá trị khác, hãy tra cứu* Handbook of Mathematical Functions*, do M. Abramowitz và I. A. Stegun biên tập (Washington, D.C.: U.S. Government Printing Office, 1964), Bảng 26.8. Xem thêm phương trình (22) và bài tập 16.)*

Bây giờ chúng ta chuyển sang câu hỏi quan trọng: “Giá trị như thế nào của $V$ được coi là hợp lý?” Điều này được tìm thấy bằng cách tham chiếu một bảng chẳng hạn như Bảng 1, nơi cung cấp các giá trị của “phân phối khi bình phương với $\nu$ bậc tự do” cho các giá trị khác nhau của $\nu$. Dòng của bảng ứng với $\nu = k - 1$ sẽ được sử dụng; *số “bậc tự do” là $k - 1$, ít hơn một đơn vị so với số phân loại.* (Về mặt trực giác, điều này có nghĩa là $Y_1, Y_2, \dots, Y_k$ không hoàn toàn độc lập với nhau, bởi vì phương trình (7) cho thấy rằng $Y_k$ có thể được tính nếu biết $Y_1, \dots, Y_{k-1}$; do đó, có mặt $k - 1$ bậc tự do. Lập luận này không chặt chẽ, nhưng lý thuyết bên dưới sẽ biện minh cho nó.)

Nếu mục bảng ở hàng $\nu$ dưới cột $p$ là $x$, điều đó có nghĩa là: “Đại lượng $V$ trong phương trình (8) sẽ nhỏ hơn hoặc bằng $x$ với xác suất xấp xỉ $p$, nếu $n$ đủ lớn.” Ví dụ, mục $95$ phần trăm ở hàng $10$ là $18.31$; chúng ta sẽ chỉ có $V > 18.31$ khoảng $5$ phần trăm số lần.

<!-- [Vol. 2 | Book Page 45 | PDF Page 57] -->

Chúng ta hãy giả sử rằng thí nghiệm gieo xúc xắc của chúng ta đã được mô phỏng trên máy tính bằng cách sử dụng một dãy số nào đó được cho là ngẫu nhiên, với các kết quả sau:
$$\begin{array}{rccccccccccc}
\text{giá trị của } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{Thí nghiệm 1,}\quad Y_s = & 4 & 10 & 10 & 13 & 20 & 18 & 18 & 11 & 13 & 14 & 13 \\[4pt]
\text{Thí nghiệm 2,}\quad Y_s = & 3 & 7 & 11 & 15 & 19 & 24 & 21 & 17 & 13 & 9 & 5
\end{array} \tag{9}$$
Chúng ta có thể tính thống kê khi bình phương trong trường hợp thứ nhất, nhận được giá trị $V_1 = 29\frac{59}{120}$, và trong trường hợp thứ hai ta nhận được $V_2 = 1\frac{17}{120}$. Tham chiếu các mục bảng cho $10$ bậc tự do, ta thấy rằng $V_1$ là *quá cao*; $V$ sẽ chỉ lớn hơn $23.21$ khoảng một phần trăm số lần! (Bằng cách sử dụng các bảng chi tiết hơn, trên thực tế ta tìm thấy rằng $V$ sẽ đạt mức cao như $V_1$ chỉ $0.1$ phần trăm số lần.) Do đó Thí nghiệm 1 biểu thị một sự chệch hướng đáng kể khỏi hành vi ngẫu nhiên.

Mặt khác, $V_2$ lại khá thấp, bởi vì các giá trị quan sát được $Y_s$ trong Thí nghiệm 2 khá gần với các giá trị kỳ vọng $np_s$ trong (2). Trên thực tế, bảng khi bình phương cho chúng ta biết rằng $V_2$ là *quá thấp*: Các giá trị quan sát được gần với các giá trị kỳ vọng đến mức chúng ta không thể coi kết quả đó là ngẫu nhiên! (Thật vậy, việc tham chiếu các bảng khác cho thấy một giá trị thấp như vậy của $V$ chỉ xảy ra $0.03$ phần trăm số lần khi có $10$ bậc tự do.) Cuối cùng, giá trị $V = 7\frac{7}{48}$ được tính trong (5) cũng có thể được kiểm tra với Bảng 1. Nó rơi vào giữa các mục của $25$ phần trăm và $50$ phần trăm, nên chúng ta không thể coi nó là cao đáng kể hay thấp đáng kể; như vậy các quan sát trong (2) là ngẫu nhiên một cách thỏa đáng đối với phép kiểm định này.

Có một điều hơi đáng ngạc nhiên là cùng những mục bảng đó lại được sử dụng bất kể giá trị của $n$ là bao nhiêu, và bất kể các xác suất $p_s$ là gì. Chỉ có con số $\nu = k - 1$ là ảnh hưởng đến kết quả. Tuy nhiên, trên thực tế các mục bảng không hoàn toàn chính xác: *Phân phối khi bình phương là một xấp xỉ chỉ có hiệu lực đối với các giá trị đủ lớn của $n$.* Vậy $n$ cần lớn đến mức nào? Một quy tắc kinh nghiệm phổ biến là lấy $n$ đủ lớn sao cho mỗi giá trị kỳ vọng $np_s$ đều từ năm trở lên; tuy nhiên, tốt hơn hết là nên lấy $n$ lớn hơn mức này nhiều để có được một phép kiểm định mạnh hơn. Trong các ví dụ của chúng ta ở trên, chúng ta đã lấy $n = 144$, nên $np_2$ chỉ bằng $4$, vi phạm quy tắc kinh nghiệm đã nêu. Điều này chỉ được thực hiện bởi vì tác giả đã mỏi tay khi gieo xúc xắc; nó làm cho các mục trong Bảng 1 kém chính xác hơn đối với ứng dụng của chúng ta. Các thí nghiệm chạy trên máy tính, với $n = 1000$, hoặc $10000$, hoặc thậm chí $100000$, sẽ tốt hơn thế này rất nhiều. Chúng ta cũng có thể gộp dữ liệu của $s = 2$ và $s = 12$; khi đó phép kiểm định sẽ chỉ có chín bậc tự do nhưng xấp xỉ khi bình phương sẽ chính xác hơn.

Chúng ta có thể hình dung được phép xấp xỉ liên quan thô đến mức nào bằng cách xét trường hợp chỉ có hai phân loại, với các xác suất $p_1$ và $p_2$. Giả sử $p_1 = \frac{1}{4}$ và $p_2 = \frac{3}{4}$. Theo quy tắc kinh nghiệm đã nêu, chúng ta cần có $n \ge 20$ để có một xấp xỉ thỏa đáng, vậy hãy kiểm tra điều đó xem sao. Khi $n = 20$, các giá trị khả dĩ của $V$ là $(Y_1 - 5)^2/5 + (5 - Y_1)^2/15 = \frac{4}{15}r^2$ với $-5 \le r \le 15$; chúng ta muốn biết hàng $\nu = 1$ của Bảng 1 mô tả phân phối của $V$ tốt đến mức nào. Phân phối khi bình phương biến thiên liên tục, trong khi phân phối thực tế của $V$ lại có những bước nhảy khá lớn, vì vậy chúng ta cần một quy ước nào đó để

<!-- [Vol. 2 | Book Page 46 | PDF Page 58] -->

biểu diễn phân phối chính xác. Nếu các kết quả khả dĩ phân biệt của thí nghiệm dẫn đến các giá trị $V_0 \le V_1 \le \cdots \le V_n$ với các xác suất tương ứng $\pi_0, \pi_1, \dots, \pi_n$, giả sử rằng một tỷ lệ phần trăm cho trước $p$ rơi vào khoảng $\pi_0 + \cdots + \pi_{j-1} < p < \pi_0 + \cdots + \pi_{j-1} + \pi_j$. Chúng ta muốn biểu diễn $p$ bằng một “điểm phần trăm” $x$ sao cho $V$ nhỏ hơn $x$ với xác suất $\le p$ và $V$ lớn hơn $x$ với xác suất $\le 1 - p$. Không khó để thấy rằng con số duy nhất như vậy là $x = V_j$. Trong ví dụ của chúng ta với $n = 20$ và $\nu = 1$, hóa ra các điểm phần trăm của phân phối chính xác, tương ứng với các xấp xỉ trong Bảng 1 cho $p = 1\%, 5\%, 25\%, 50\%, 75\%, 95\%$, và $99\%$ lần lượt là
$$0,\quad 0,\quad .27,\quad .27,\quad 1.07,\quad 4.27,\quad 6.67$$
(lấy đến hai chữ số thập phân). Ví dụ, điểm phần trăm cho $p = 95\%$ là $4.27$, trong khi Bảng 1 đưa ra ước lượng $3.841$. Giá trị sau là quá thấp; nó bảo chúng ta (một cách sai lầm) phải bác bỏ giá trị $V = 4.27$ ở mức $95\%$, trong khi thực tế xác suất để $V \ge 4.27$ là hơn $6.5\%$. Khi $n = 21$, tình hình thay đổi đôi chút bởi vì các giá trị kỳ vọng $np_1 = 5.25$ và $np_2 = 15.75$ không bao giờ có thể đạt được một cách chính xác; các điểm phần trăm cho $n = 21$ là
$$.02,\quad .02,\quad .14,\quad .40,\quad 1.29,\quad 3.57,\quad 5.73.$$
Chúng ta hẳn sẽ kỳ vọng Bảng 1 là một xấp xỉ tốt hơn khi $n = 50$, nhưng bảng giá trị tương ứng thực sự lại hóa ra xa Bảng 1 hơn ở một số khía cạnh so với khi $n = 20$:
$$.03,\quad .03,\quad .03,\quad .67,\quad 1.31,\quad 3.23,\quad 6.$$
Đây là các giá trị khi $n = 300$:
$$0,\quad 0,\quad .07,\quad .44,\quad 1.44,\quad 4,\quad 6.42.$$
Ngay cả trong trường hợp này, khi $np_s$ đã $\ge 75$ ở mỗi phân loại, các mục trong Bảng 1 cũng chỉ chuẩn xác đến khoảng một chữ số có nghĩa.

Việc lựa chọn $n$ sao cho thích hợp có phần không rõ ràng. Nếu cặp xúc xắc thực sự bị lệch, sự thật đó sẽ bị phát hiện khi $n$ ngày càng lớn hơn. (Xem bài tập 12.) Nhưng các giá trị lớn của $n$ sẽ có xu hướng làm trơn đi hành vi không ngẫu nhiên *cục bộ*, khi các khối số có độ chệch mạnh theo một hướng được nối tiếp bởi các khối số có độ chệch theo hướng ngược lại. Hành vi không ngẫu nhiên cục bộ không phải là vấn đề khi gieo những con xúc xắc thực tế, bởi vì cùng những con xúc xắc đó được sử dụng xuyên suốt quá trình kiểm định, nhưng một dãy số được sinh bởi máy tính lại rất có thể bộc lộ những sự bất thường như vậy. Có lẽ một phép kiểm định khi bình phương nên được thực hiện cho vài giá trị khác nhau của $n$. Dù sao đi nữa, $n$ phải luôn luôn khá lớn.

Chúng ta có thể tóm tắt kiểm định khi bình phương như sau. Một số lượng khá lớn, $n$, các quan sát độc lập được thực hiện. (Điều quan trọng là tránh sử dụng phương pháp khi bình phương trừ khi các quan sát là độc lập. Xem chẳng hạn bài tập 10, nơi khảo sát trường hợp một nửa số quan sát phụ thuộc vào nửa còn lại.) Chúng ta đếm số lượng quan sát rơi vào từng phân loại trong $k$ phân loại và tính đại lượng $V$ được cho trong các phương trình (6) và (8). Sau đó $V$ được so sánh với các số trong Bảng 1, với $\nu = k - 1$. Nếu $V$ nhỏ hơn mục $1\%$ hoặc lớn hơn mục $99\%$, chúng ta bác bỏ các con số vì không đủ ngẫu nhiên. Nếu $V$ nằm

<!-- [Vol. 2 | Book Page 47 | PDF Page 59] -->

![Hình 2. Các chỉ báo về những độ lệch “đáng kể” trong 90 kiểm định khi bình phương (xem thêm Hình 5).](../../assets/vol2/fig_3_3_1_fig2.png)

giữa mục $1\%$ và $5\%$ hoặc giữa mục $95\%$ và $99\%$, các con số bị coi là “đáng ngờ” (suspect); nếu (bằng cách nội suy trong bảng) $V$ nằm giữa mục $5\%$ và $10\%$, hoặc mục $90\%$ và $95\%$, các con số có thể là “gần như đáng ngờ” (almost suspect). Kiểm định khi bình phương thường được thực hiện ít nhất ba lần trên các tập dữ liệu khác nhau, và nếu ít nhất hai trong ba kết quả là đáng ngờ thì các con số được xem là không đủ ngẫu nhiên.

Ví dụ, hãy xem Hình 2, nơi biểu diễn dưới dạng sơ đồ kết quả của việc áp dụng năm loại kiểm định khi bình phương khác nhau trên mỗi dãy trong sáu dãy số ngẫu nhiên. Mỗi phép kiểm định trong hình minh họa này đã được áp dụng cho ba khối số khác nhau của dãy. Bộ sinh A là phương pháp MacLaren–Marsaglia (Thuật toán 3.2.2M áp dụng cho các dãy trong 3.2.2–(13)); Bộ sinh E là phương pháp Fibonacci, 3.2.2–(5); và các bộ sinh khác là những dãy đồng dư tuyến tính với các tham số sau đây:
$$\begin{aligned}
\text{Bộ sinh B:}\quad & X_0 = 0,\quad a = 3141592653,\quad c = 2718281829,\quad m = 2^{35}. \\
\text{Bộ sinh C:}\quad & X_0 = 0,\quad a = 2^7 + 1,\quad c = 1,\quad m = 2^{35}. \\
\text{Bộ sinh D:}\quad & X_0 = 47594118,\quad a = 23,\quad c = 0,\quad m = 10^8 + 1. \\
\text{Bộ sinh F:}\quad & X_0 = 314159265,\quad a = 2^{18} + 1,\quad c = 1,\quad m = 2^{35}.
\end{aligned}$$
Từ Hình 2 chúng ta kết luận rằng (trong phạm vi các phép kiểm định này) các Bộ sinh A, B, D là thỏa đáng, Bộ sinh C nằm ở ranh giới và có lẽ nên bị loại bỏ, các Bộ sinh E và F chắc chắn không đạt yêu cầu. Tất nhiên, Bộ sinh F có tiềm lực (potency) thấp; các Bộ sinh C và D đã từng được thảo luận trong các tài liệu khoa học, nhưng thừa số nhân của chúng quá nhỏ. (Bộ sinh D là bộ sinh nhân tính nguyên thủy được Lehmer đề xuất vào năm 1948; Bộ sinh C là bộ sinh đồng dư tuyến tính nguyên thủy với $c \ne 0$ được Rotenberg đề xuất vào năm 1960.)

Thay vì sử dụng các tiêu chuẩn “đáng ngờ”, “gần như đáng ngờ”, v.v. để đánh giá kết quả của các phép kiểm định khi bình phương, người ta có thể sử dụng một thủ tục ít mang tính *tình thế* (*ad hoc*) hơn được thảo luận ở phần sau của mục này.

<!-- [Vol. 2 | Book Page 48 | PDF Page 60] -->

![Hình 3. Các ví dụ về hàm phân phối.](../../assets/vol2/fig_3_3_1_fig3.png)

**B. Kiểm định Kolmogorov–Smirnov (The Kolmogorov–Smirnov test).** Như chúng ta đã thấy, kiểm định khi bình phương áp dụng cho tình huống khi các quan sát có thể rơi vào một số hữu hạn các phân loại. Tuy nhiên, không hiếm khi người ta phải xét các đại lượng ngẫu nhiên biến thiên trên vô hạn giá trị, chẳng hạn như một phân số ngẫu nhiên (một số thực ngẫu nhiên nằm giữa $0$ và $1$). Mặc dù chỉ có hữu hạn số thực có thể được biểu diễn trong máy tính, chúng ta vẫn muốn các giá trị ngẫu nhiên của mình về cơ bản hành xử như thể mọi số thực trong $[0\,..\,1)$ đều có khả năng xảy ra ngang nhau.

Một ký hiệu tổng quát để chỉ định các phân phối xác suất, dù chúng là hữu hạn hay vô hạn, thường được sử dụng trong nghiên cứu xác suất và thống kê. Giả sử chúng ta muốn chỉ định phân phối của các giá trị của một đại lượng ngẫu nhiên, $X$; chúng ta làm điều này thông qua *hàm phân phối* (distribution function) $F(x)$, trong đó
$$F(x) = \Pr(X \le x) = \text{xác suất để }(X \le x).$$
Ba ví dụ được hiển thị trong Hình 3. Đầu tiên chúng ta thấy hàm phân phối cho một *bit ngẫu nhiên*, cụ thể là cho trường hợp khi $X$ chỉ nhận hai giá trị $0$ và $1$, mỗi giá trị với xác suất $\frac{1}{2}$. Phần (b) của hình cho thấy hàm phân phối cho một *số thực ngẫu nhiên có phân phối đều* giữa không và một; ở đây xác suất để $X \le x$ đơn giản là bằng $x$ khi $0 \le x \le 1$. Ví dụ, xác suất để $X \le \frac{2}{3}$ tất nhiên là $\frac{2}{3}$. Và phần (c) cho thấy phân phối giới hạn của giá trị $V$ trong kiểm định khi bình phương (được hiển thị ở đây với $10$ bậc tự do); đây là một phân phối mà chúng ta đã thấy được biểu diễn theo một cách khác trong Bảng 1. Hãy chú ý rằng $F(x)$ luôn tăng từ $0$ đến $1$ khi $x$ tăng từ $-\infty$ đến $+\infty$.

<!-- [Vol. 2 | Book Page 49 | PDF Page 61] -->

Nếu chúng ta thực hiện $n$ quan sát độc lập của đại lượng ngẫu nhiên $X$, qua đó thu được các giá trị $X_1, X_2, \dots, X_n$, chúng ta có thể lập *hàm phân phối thực nghiệm* (empirical distribution function) $F_n(x)$, trong đó
$$F_n(x) = \frac{\text{số lượng các phần tử trong } X_1, X_2, \dots, X_n \text{ mà } \le x}{n}. \tag{10}$$
Hình 4 minh họa ba hàm phân phối thực nghiệm (được hiển thị dưới dạng các đường gấp khúc, mặc dù nói một cách chặt chẽ thì các đoạn thẳng đứng không phải là một phần của đồ thị của $F_n(x)$), được chồng lên trên đồ thị của hàm phân phối thực tế giả định $F(x)$. Khi $n$ trở nên lớn, $F_n(x)$ phải là một xấp xỉ ngày càng tốt hơn cho $F(x)$.

![Hình 4. Các ví dụ về phân phối thực nghiệm.](../../assets/vol2/fig_3_3_1_fig4.png)

Kiểm định Kolmogorov–Smirnov (kiểm định KS) có thể được sử dụng khi $F(x)$ không có các bước nhảy. Nó dựa trên *độ lệch giữa $F(x)$ và $F_n(x)$*. Một nguồn số ngẫu nhiên tồi sẽ cho ra các hàm phân phối thực nghiệm không xấp xỉ đủ tốt hàm $F(x)$. Hình 4(b) cho thấy một ví dụ trong đó các $X_i$ liên tục quá cao, vì vậy hàm phân phối thực nghiệm bị quá thấp. Phần (c) của hình cho thấy một ví dụ thậm chí còn tệ hơn; rõ ràng là những độ lệch lớn đến vậy giữa $F_n(x)$ và $F(x)$ là cực kỳ khó xảy ra, và kiểm định KS được sử dụng để cho chúng ta biết chúng khó xảy ra đến mức nào.

<!-- [Vol. 2 | Book Page 50 | PDF Page 62] -->

Để thực hiện kiểm định KS, chúng ta lập các đại lượng thống kê sau đây:
$$\begin{aligned}
K_n^+ &= \sqrt{n} \max_{-\infty < x < +\infty} \bigl(F_n(x) - F(x)\bigr); \\
K_n^- &= \sqrt{n} \max_{-\infty < x < +\infty} \bigl(F(x) - F_n(x)\bigr).
\end{aligned} \tag{11}$$
Ở đây $K_n^+$ đo lượng độ lệch lớn nhất khi $F_n$ lớn hơn $F$, và $K_n^-$ đo độ lệch cực đại khi $F_n$ nhỏ hơn $F$. Các đại lượng thống kê cho các ví dụ của Hình 4 là
$$\begin{array}{cccc}
& \text{Hình 4(a)} & \text{Hình 4(b)} & \text{Hình 4(c)} \\[4pt]
K_{20}^+ & 0.492 & 0.134 & 0.313 \\[2pt]
K_{20}^- & 0.536 & 1.027 & 2.101
\end{array} \tag{12}$$
(*Lưu ý:* Thừa số $\sqrt{n}$ xuất hiện trong các phương trình (11) thoạt nhìn có vẻ gây khó hiểu. Bài tập 6 chỉ ra rằng, với $x$ cố định, độ lệch chuẩn của $F_n(x)$ tỷ lệ với $1/\sqrt{n}$; do đó thừa số $\sqrt{n}$ phóng đại các thống kê $K_n^+$ và $K_n^-$ theo cách sao cho độ lệch chuẩn này không phụ thuộc vào $n$.)

Giống như trong kiểm định khi bình phương, bây giờ chúng ta có thể tra cứu các giá trị $K_n^+$, $K_n^-$ trong một bảng phân vị (percentile table) để xác định xem chúng có cao hay thấp một cách đáng kể hay không. Bảng 2 có thể được sử dụng cho mục đích này, cho cả $K_n^+$ lẫn $K_n^-$. Ví dụ, xác suất là $75$ phần trăm để $K_{20}^-$ sẽ bằng $0.7975$ hoặc nhỏ hơn. Không giống như kiểm định khi bình phương, các mục bảng *không* chỉ đơn thuần là các xấp xỉ đúng cho các giá trị lớn của $n$; Bảng 2 đưa ra các giá trị chính xác (tất nhiên là ngoại trừ sai số làm tròn), và kiểm định KS có thể được sử dụng một cách đáng tin cậy cho bất kỳ giá trị nào của $n$.

Nếu để nguyên như vậy, các công thức (11) không dễ dàng thích nghi với việc tính toán trên máy tính, bởi vì chúng ta đang yêu cầu tìm giá trị cực đại trên vô hạn giá trị của $x$. Nhưng từ sự kiện $F(x)$ là hàm tăng và sự kiện $F_n(x)$ chỉ tăng theo các bước nhảy hữu hạn, chúng ta có thể suy ra một thủ tục đơn giản để tính giá trị các thống kê $K_n^+$ và $K_n^-$:

- **Bước 1.** Thu thập các quan sát độc lập $X_1, X_2, \dots, X_n$.
- **Bước 2.** Sắp xếp lại các quan sát sao cho chúng được xếp theo thứ tự tăng dần, $X_1 \le X_2 \le \cdots \le X_n$. (Các thuật toán sắp xếp hiệu quả là chủ đề của Chương 5. Nhưng có thể tránh việc sắp xếp trong trường hợp này, như được chỉ ra trong bài tập 23.)
- **Bước 3.** Các đại lượng thống kê mong muốn lúc này được cho bởi các công thức
$$\begin{aligned}
K_n^+ &= \sqrt{n} \max_{1 \le j \le n} \left(\frac{j}{n} - F(X_j)\right); \\
K_n^- &= \sqrt{n} \max_{1 \le j \le n} \left(F(X_j) - \frac{j - 1}{n}\right).
\end{aligned} \tag{13}$$

Việc lựa chọn một số lượng quan sát thích hợp, $n$, là hơi dễ dàng hơn đôi chút đối với phép kiểm định này so với kiểm định $\chi^2$, mặc dù một số cân nhắc là tương tự nhau. Nếu các biến ngẫu nhiên $X_j$ thực sự thuộc về phân phối xác suất $G(x)$, trong khi chúng lại được giả định là thuộc về phân phối cho bởi $F(x)$, chúng ta muốn $n$ tương đối lớn để bác bỏ giả thuyết rằng $G(x) = F(x)$; bởi vì chúng ta cần $n$ đủ lớn để các phân phối thực nghiệm

<!-- [Vol. 2 | Book Page 51 | PDF Page 63] -->

**Bảng 2**
MỘT SỐ ĐIỂM PHẦN TRĂM CHỌN LỌC CỦA CÁC PHÂN PHỐI $K_n^+$ VÀ $K_n^-$

| | $p = 1\%$ | $p = 5\%$ | $p = 25\%$ | $p = 50\%$ | $p = 75\%$ | $p = 95\%$ | $p = 99\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $n = 1$ | $0.01000$ | $0.05000$ | $0.2500$ | $0.5000$ | $0.7500$ | $0.9500$ | $0.9900$ |
| $n = 2$ | $0.01400$ | $0.06749$ | $0.2929$ | $0.5176$ | $0.7071$ | $1.0980$ | $1.2728$ |
| $n = 3$ | $0.01699$ | $0.07919$ | $0.3112$ | $0.5147$ | $0.7539$ | $1.1017$ | $1.3589$ |
| $n = 4$ | $0.01943$ | $0.08789$ | $0.3202$ | $0.5110$ | $0.7642$ | $1.1304$ | $1.3777$ |
| $n = 5$ | $0.02152$ | $0.09471$ | $0.3249$ | $0.5245$ | $0.7674$ | $1.1392$ | $1.4024$ |
| $n = 6$ | $0.02336$ | $0.1002$ | $0.3272$ | $0.5319$ | $0.7703$ | $1.1463$ | $1.4144$ |
| $n = 7$ | $0.02501$ | $0.1048$ | $0.3280$ | $0.5364$ | $0.7755$ | $1.1537$ | $1.4246$ |
| $n = 8$ | $0.02650$ | $0.1086$ | $0.3280$ | $0.5392$ | $0.7797$ | $1.1586$ | $1.4327$ |
| $n = 9$ | $0.02786$ | $0.1119$ | $0.3274$ | $0.5411$ | $0.7825$ | $1.1624$ | $1.4388$ |
| $n = 10$ | $0.02912$ | $0.1147$ | $0.3297$ | $0.5426$ | $0.7845$ | $1.1658$ | $1.4440$ |
| $n = 11$ | $0.03028$ | $0.1172$ | $0.3330$ | $0.5439$ | $0.7863$ | $1.1688$ | $1.4484$ |
| $n = 12$ | $0.03137$ | $0.1193$ | $0.3357$ | $0.5453$ | $0.7880$ | $1.1714$ | $1.4521$ |
| $n = 15$ | $0.03424$ | $0.1244$ | $0.3412$ | $0.5500$ | $0.7926$ | $1.1773$ | $1.4606$ |
| $n = 20$ | $0.03807$ | $0.1298$ | $0.3461$ | $0.5547$ | $0.7975$ | $1.1839$ | $1.4698$ |
| $n = 30$ | $0.04354$ | $0.1351$ | $0.3509$ | $0.5605$ | $0.8036$ | $1.1916$ | $1.4801$ |
| $n > 30$ | \multicolumn{7}{c}{$y_p - \frac{1}{6}n^{-1/2} + O(1/n),\text{ trong đó } y_p^2 = \frac{1}{2}\ln(1/(1 - p))$} |
| $y_p =$ | $0.07089$ | $0.1601$ | $0.3793$ | $0.5887$ | $0.8326$ | $1.2239$ | $1.5174$ |

*(Để mở rộng bảng này, hãy xem các phương trình (25) và (26), cùng lời giải bài tập 20.)*

$G_n(x)$ và $F_n(x)$ được kỳ vọng là khác biệt một cách có thể quan sát được. Mặt khác, các giá trị lớn của $n$ sẽ có xu hướng san bằng hành vi không ngẫu nhiên cục bộ, và hành vi không mong muốn như vậy là một mối nguy hiểm đáng kể trong hầu hết các ứng dụng máy tính của số ngẫu nhiên; điều này tạo ra lý lẽ ủng hộ cho các giá trị *nhỏ hơn* của $n$. Một sự thỏa hiệp tốt sẽ là lấy $n$ bằng, chẳng hạn, $1000$, và thực hiện một số lượng khá lớn các phép tính $K_{1000}^+$ trên các phần khác nhau của một dãy ngẫu nhiên, qua đó thu được các giá trị
$$K_{1000}^+(1),\qquad K_{1000}^+(2),\qquad \dots,\qquad K_{1000}^+(r). \tag{14}$$
Chúng ta cũng có thể áp dụng kiểm định KS *một lần nữa* cho *những* kết quả này: Bây giờ hãy đặt $F(x)$ là hàm phân phối cho $K_{1000}^+$, và xác định phân phối thực nghiệm $F_r(x)$ thu được từ các giá trị quan sát được trong (14). May mắn thay, hàm $F(x)$ trong trường hợp này rất đơn giản; đối với một giá trị lớn của $n$ như $n = 1000$, phân phối của $K_n^+$ được xấp xỉ rất sát bởi
$$F_\infty(x) = 1 - e^{-2x^2}, \qquad x \ge 0. \tag{15}$$

<!-- [Vol. 2 | Book Page 52 | PDF Page 64] -->

Những nhận xét tương tự cũng áp dụng cho $K_n^-$, bởi vì $K_n^+$ và $K_n^-$ có cùng hành vi kỳ vọng. *Phương pháp sử dụng nhiều phép kiểm định cho $n$ lớn vừa phải, sau đó kết hợp các quan sát lại trong một kiểm định KS khác như thế này, sẽ có xu hướng phát hiện cả hành vi không ngẫu nhiên cục bộ lẫn toàn cục.*

Ví dụ, tác giả đã tiến hành thí nghiệm đơn giản sau đây trong khi viết chương này: Phép kiểm định “cực đại của 5” (maximum-of-5 test) được mô tả trong mục tiếp theo đã được áp dụng cho một tập hợp gồm $1000$ số ngẫu nhiên đều, mang lại $200$ quan sát $X_1$, $X_2$, $\dots$, $X_{200}$ được cho là thuộc về phân phối $F(x) = x^5$ với $0 \le x \le 1$. Các quan sát được chia thành $20$ nhóm, mỗi nhóm gồm $10$ phần tử, và thống kê $K_{10}^+$ được tính cho từng nhóm. $20$ giá trị của $K_{10}^+$ thu được theo cách đó đã dẫn đến các phân phối thực nghiệm hiển thị trong Hình 4. Đường cong trơn được hiển thị trong mỗi biểu đồ ở Hình 4 là phân phối thực tế mà thống kê $K_{10}^+$ cần phải có. Hình 4(a) cho thấy phân phối thực nghiệm của $K_{10}^+$ thu được từ dãy
$$Y_{n+1} = (3141592653Y_n + 2718281829) \bmod 2^{35}, \qquad U_n = Y_n / 2^{35},$$
và nó ngẫu nhiên một cách thỏa đáng. Phần (b) của hình đến từ phương pháp Fibonacci; dãy này có hành vi không ngẫu nhiên *toàn cục* — nghĩa là, có thể chứng minh rằng các quan sát $X_n$ trong kiểm định cực đại của 5 không có phân phối đúng $F(x) = x^5$. Phần (c) đến từ dãy đồng dư tuyến tính khét tiếng và có tiềm lực yếu $Y_{n+1} = \bigl((2^{18} + 1)Y_n + 1\bigr) \bmod 2^{35}$, $U_n = Y_n / 2^{35}$.

Kiểm định KS áp dụng cho dữ liệu trong Hình 4 cho ra các kết quả hiển thị trong (12). Tham chiếu Bảng 2 với $n = 20$, ta thấy rằng các giá trị của $K_{20}^+$ và $K_{20}^-$ đối với Hình 4(b) là gần như đáng ngờ (chúng nằm ở khoảng mức $5$ phần trăm và $88$ phần trăm), nhưng chúng chưa tệ đến mức bị bác bỏ ngay lập tức. Giá trị của $K_{20}^-$ đối với Hình 4(c), tất nhiên, hoàn toàn vượt quá giới hạn, vì vậy kiểm định cực đại của 5 cho thấy một sự thất bại rõ rệt của bộ sinh số ngẫu nhiên đó.

Chúng ta hẳn sẽ kỳ vọng kiểm định KS trong thí nghiệm này gặp nhiều khó khăn hơn trong việc định vị tính không ngẫu nhiên toàn cục so với tính không ngẫu nhiên cục bộ, bởi vì các quan sát cơ sở trong Hình 4 được thực hiện trên các mẫu chỉ gồm $10$ số mỗi mẫu. Nếu chúng ta lấy $20$ nhóm gồm $1000$ số mỗi nhóm, phần (b) sẽ cho thấy một độ lệch đáng kể hơn nhiều. Để minh họa điểm này, một kiểm định KS *đơn lẻ* đã được áp dụng cho toàn bộ $200$ quan sát đã dẫn đến Hình 4, và thu được các kết quả sau đây:
$$\begin{array}{cccc}
& \text{Hình 4(a)} & \text{Hình 4(b)} & \text{Hình 4(c)} \\[4pt]
K_{200}^+ & 0.477 & 1.537 & 2.819 \\[2pt]
K_{200}^- & 0.817 & 0.194 & 0.058
\end{array} \tag{16}$$
Tính không ngẫu nhiên toàn cục của bộ sinh Fibonacci chắc chắn đã bị phát hiện tại đây.

Chúng ta có thể tóm tắt kiểm định Kolmogorov–Smirnov như sau. Chúng ta được cho $n$ *quan sát độc lập* $X_1, \dots, X_n$ được lấy từ một phân phối nào đó được xác định bởi một hàm *liên tục* $F(x)$. Nghĩa là, $F(x)$ phải giống như các hàm được hiển thị trong Hình 3(b) và 3(c), không có các bước nhảy như trong Hình 3(a). Thủ tục được giải thích ngay trước các phương trình (13) được tiến hành trên các quan sát này, và chúng ta thu được

<!-- [Vol. 2 | Book Page 53 | PDF Page 65] -->

các đại lượng thống kê $K_n^+$ và $K_n^-$. Các đại lượng thống kê này cần phải có phân phối tuân theo Bảng 2.

Bây giờ có thể đưa ra một số so sánh giữa kiểm định KS và kiểm định $\chi^2$. Trước hết, chúng ta nên nhận xét rằng kiểm định KS có thể được sử dụng kết hợp với kiểm định $\chi^2$, nhằm đưa ra một thủ tục tốt hơn so với phương pháp *tình thế* (*ad hoc*) mà chúng ta đã đề cập khi tóm tắt kiểm định $\chi^2$. (Nghĩa là, có một cách tiến hành tốt hơn so với việc thực hiện ba phép kiểm định rồi xem xét có bao nhiêu kết quả là “đáng ngờ”.) Giả sử chúng ta đã thực hiện, chẳng hạn, $10$ phép kiểm định $\chi^2$ độc lập trên các phần khác nhau của một dãy ngẫu nhiên, sao cho thu được các giá trị $V_1, V_2, \dots, V_{10}$. Việc chỉ đơn giản đếm xem có bao nhiêu giá trị $V$ là quá lớn hoặc quá nhỏ một cách đáng ngờ không phải là một chủ trương tốt. Thủ tục này sẽ hoạt động trong các trường hợp cực đoan, và các giá trị rất lớn hoặc rất nhỏ có thể có nghĩa là dãy có quá nhiều tính không ngẫu nhiên cục bộ; nhưng một phương pháp tổng quát tốt hơn sẽ là vẽ đồ thị phân phối thực nghiệm của $10$ giá trị này và so sánh nó với phân phối đúng, vốn có thể lấy được từ Bảng 1. Phân phối thực nghiệm mang lại một bức tranh rõ ràng hơn về kết quả của các phép kiểm định $\chi^2$, và trên thực tế các thống kê $K_{10}^+$ và $K_{10}^-$ có thể được xác định từ các giá trị $\chi^2$ thực nghiệm như một chỉ báo về sự thành công hay thất bại. Với chỉ $10$ giá trị hoặc thậm chí lên tới $100$ giá trị, tất cả việc này có thể được thực hiện dễ dàng bằng tay, sử dụng các phương pháp đồ thị; với một số lượng lớn hơn các giá trị $V$, một chương trình con máy tính để tính phân phối khi bình phương sẽ là cần thiết. Hãy chú ý rằng *cả 20 quan sát trong Hình 4(c) đều rơi vào giữa mức 5 và 95 phần trăm*, vì vậy nếu xét riêng lẻ từng cái thì chúng ta sẽ chẳng coi *bất kỳ* cái nào trong số chúng là đáng ngờ; thế nhưng khi xét tập thể thì phân phối thực nghiệm lại cho thấy rằng các quan sát này hoàn toàn không ổn chút nào.

Một sự khác biệt quan trọng giữa kiểm định KS và kiểm định khi bình phương là kiểm định KS áp dụng cho các phân phối $F(x)$ không có bước nhảy, trong khi kiểm định khi bình phương áp dụng cho các phân phối chỉ toàn những bước nhảy (bởi vì mọi quan sát đều được chia thành $k$ phân loại). Do đó hai phép kiểm định này được nhắm tới những loại ứng dụng khác nhau. Tuy nhiên, vẫn có thể áp dụng kiểm định $\chi^2$ ngay cả khi $F(x)$ là liên tục, nếu chúng ta chia miền xác định của $F(x)$ thành $k$ phần và bỏ qua mọi sự biến thiên bên trong từng phần. Ví dụ, nếu chúng ta muốn kiểm định xem liệu $U_1, U_2, \dots, U_n$ có thể được coi là đến từ phân phối đều giữa không và một hay không, chúng ta muốn kiểm định xem chúng có phân phối $F(x) = x$ với $0 \le x \le 1$ hay không. Đây là một ứng dụng tự nhiên cho kiểm định KS. Nhưng chúng ta cũng có thể chia khoảng từ $0$ đến $1$ thành $k = 100$ phần bằng nhau, đếm xem có bao nhiêu phần tử $U$ rơi vào mỗi phần, và áp dụng kiểm định khi bình phương với $99$ bậc tự do. Hiện tại không có nhiều kết quả lý thuyết sẵn có để so sánh tính hiệu quả của kiểm định KS với kiểm định khi bình phương. Tác giả đã tìm thấy một số ví dụ trong đó kiểm định KS chỉ ra tính không ngẫu nhiên rõ ràng hơn so với kiểm định $\chi^2$, và những ví dụ khác trong đó kiểm định $\chi^2$ lại cho kết quả có ý nghĩa hơn. Chẳng hạn, nếu $100$ phân loại nói trên được đánh số $0, 1, \dots, 99$, và nếu độ lệch so với các giá trị kỳ vọng là dương trong các ngăn từ $0$ đến $49$ nhưng lại âm trong các ngăn từ $50$ đến $99$, thì hàm phân phối thực nghiệm sẽ nằm xa $F(x)$ hơn nhiều so với mức mà giá trị $\chi^2$ chỉ ra; nhưng nếu các độ lệch dương xảy ra ở các ngăn $0, 2, \dots, 98$ và các độ lệch âm xảy ra ở $1, 3, \dots, 99$, hàm phân phối thực nghiệm sẽ có xu hướng bám sát $F(x)$ chặt hơn nhiều. Do đó

<!-- [Vol. 2 | Book Page 54 | PDF Page 66] -->

![Hình 5. Các kiểm định KS được áp dụng cho cùng dữ liệu như Hình 2.](../../assets/vol2/fig_3_3_1_fig5.png)

các kiểu độ lệch được đo lường là hơi khác nhau. Một phép kiểm định $\chi^2$ đã được áp dụng cho $200$ quan sát dẫn đến Hình 4, với $k = 10$, và các giá trị tương ứng của $V$ là $9.4$, $17.7$, và $39.3$; vì vậy trong trường hợp cụ thể này các giá trị khá tương đồng với các giá trị KS được cho trong (16). Bởi vì kiểm định $\chi^2$ về bản chất là kém chính xác hơn, và bởi vì nó đòi hỏi các giá trị tương đối lớn của $n$, nên kiểm định KS có một số ưu điểm khi cần kiểm định một phân phối liên tục.

Một ví dụ nữa cũng sẽ rất đáng quan tâm. Dữ liệu dẫn đến Hình 2 là các thống kê khi bình phương dựa trên $n = 200$ quan sát của tiêu chuẩn cực đại của $t$ với $1 \le t \le 5$, với miền giá trị được chia thành $10$ phần có xác suất bằng nhau. Các thống kê KS $K_{200}^+$ và $K_{200}^-$ có thể được tính từ chính xác cùng các tập hợp gồm $200$ quan sát đó, và kết quả có thể được lập bảng theo đúng cách như chúng ta đã làm trong Hình 2 (cho thấy những giá trị KS nào vượt quá mức $99$ phần trăm, v.v.); kết quả trong trường hợp này được hiển thị ở Hình 5. Hãy chú ý rằng Bộ sinh D (phương pháp ban đầu của Lehmer) lộ rõ vẻ rất tệ trong Hình 5, trong khi các kiểm định khi bình phương *trên chính cùng dữ liệu đó* lại không phát hiện ra khó khăn nào trong Hình 2; ngược lại, Bộ sinh E (phương pháp Fibonacci) trông không đến nỗi quá tệ trong Hình 5. Các bộ sinh tốt, A và B, đã vượt qua mọi phép kiểm định một cách thỏa đáng. Nguyên nhân dẫn đến sự khác biệt giữa Hình 2 và Hình 5 chủ yếu là vì (a) số lượng quan sát, $200$, thực sự chưa đủ lớn cho một phép kiểm định mạnh, và (b) bản thân tiêu chuẩn xếp hạng “bác bỏ”, “đáng ngờ”, “gần như đáng ngờ” cũng đã đáng ngờ rồi.

(Nhân tiện, thật không công bằng nếu trách Lehmer vì đã sử dụng một bộ sinh số ngẫu nhiên “tồi” vào những năm 1940, bởi vì cách ông thực sự sử dụng Bộ sinh D là hoàn toàn hợp lệ. Máy tính ENIAC là một cỗ máy có tính song song cao, được lập trình bằng bảng cắm dây (plugboard); Lehmer đã thiết lập nó sao cho một trong các thanh ghi tích lũy (accumulator) của nó liên tục nhân nội dung của chính nó với $23$ (modulo $10^8 + 1$), tạo ra một giá trị mới cứ sau vài micro-giây. Bởi vì thừa số nhân $23$ này quá nhỏ, chúng ta

<!-- [Vol. 2 | Book Page 55 | PDF Page 67] -->

biết rằng mỗi giá trị thu được bằng một quá trình như vậy đều có mối liên hệ quá chặt với giá trị đứng ngay trước đó nên không thể được coi là đủ ngẫu nhiên; nhưng khoảng thời gian giữa những lần chương trình đi kèm thực sự *sử dụng* các giá trị trong thanh ghi tích lũy đặc biệt đó lại tương đối dài và chịu một số biến động. Vì vậy thừa số nhân hiệu dụng là $23^k$ với các giá trị $k$ lớn và *biến thiên*.)

**C. Lịch sử, thư mục tài liệu và lý thuyết (History, bibliography, and theory).** Kiểm định khi bình phương được Karl Pearson giới thiệu vào năm 1900 [*Philosophical Magazine*, Series 5, **50**, 157–175]. Bài báo quan trọng của Pearson được coi là một trong những nền tảng của thống kê học hiện đại, bởi vì trước thời điểm đó người ta chỉ đơn giản vẽ đồ thị các kết quả thực nghiệm rồi khẳng định rằng chúng đúng. Trong bài báo của mình, Pearson đã đưa ra một số ví dụ thú vị về việc lạm dụng thống kê trước đây; và ông cũng chứng minh rằng một số chuỗi kết quả tại bàn roulette (mà ông đã chứng kiến trong hai tuần ở Monte Carlo vào năm 1892) nằm xa các tần số kỳ vọng đến mức tỷ lệ cược chống lại giả định về một bánh xe trung thực là khoảng $10^{29}$ ăn một! Một cuộc thảo luận tổng quát về kiểm định khi bình phương cùng một danh mục tài liệu tham khảo phong phú xuất hiện trong bài báo tổng quan của William G. Cochran, *Annals Math. Stat.* **23** (1952), 315–345.

Bây giờ chúng ta hãy xét một cách thiết lập ngắn gọn cho lý thuyết đằng sau kiểm định khi bình phương. Xác suất chính xác để $Y_1 = y_1, \dots, Y_k = y_k$ dễ dàng được thấy là
$$\frac{n!}{y_1!\dots y_k!} p_1^{y_1}\dots p_k^{y_k}. \tag{17}$$
Nếu chúng ta giả sử rằng $Y_s$ nhận giá trị $y_s$ với xác suất Poisson
$$\frac{e^{-np_s}(np_s)^{y_s}}{y_s!},$$
và các $Y$ là độc lập, thì $(Y_1, \dots, Y_k)$ sẽ bằng $(y_1, \dots, y_k)$ với xác suất
$$\prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!},$$
và $Y_1 + \cdots + Y_k$ sẽ bằng $n$ với xác suất
$$\sum_{\substack{y_1 + \cdots + y_k = n \\ y_1, \dots, y_k \ge 0}} \prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!} = \frac{e^{-n}n^n}{n!}.$$
Nếu chúng ta giả sử rằng chúng độc lập *ngoại trừ* điều kiện $Y_1 + \cdots + Y_k = n$, thì xác suất để $(Y_1, \dots, Y_k) = (y_1, \dots, y_k)$ là thương số
$$\left(\prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!}\right) \bigg/ \left(\frac{e^{-n}n^n}{n!}\right),$$
vốn đúng bằng (17). *Do đó chúng ta có thể coi các $Y$ là có phân phối Poisson độc lập với nhau, ngoại trừ sự kiện là chúng có một tổng cố định.*

<!-- [Vol. 2 | Book Page 56 | PDF Page 68] -->

Sẽ rất thuận tiện nếu thực hiện một phép đổi biến,
$$Z_s = \frac{Y_s - np_s}{\sqrt{np_s}}, \tag{18}$$
sao cho $V = Z_1^2 + \cdots + Z_k^2$. Điều kiện $Y_1 + \cdots + Y_k = n$ tương đương với việc đòi hỏi rằng
$$\sqrt{p_1}\,Z_1 + \cdots + \sqrt{p_k}\,Z_k = 0. \tag{19}$$
Chúng ta hãy xét không gian $(k - 1)$ chiều $S$ gồm tất cả các vector $(Z_1, \dots, Z_k)$ sao cho (19) thỏa mãn. Đối với các giá trị lớn của $n$, mỗi $Z_s$ có phân phối xấp xỉ chuẩn (xem bài tập 1.2.10–15); do đó các điểm trong một thể tích vi phân $dz_2\dots dz_k$ của $S$ xuất hiện với xác suất *xấp xỉ* tỷ lệ với $\exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)$. (Chính tại điểm này trong quá trình suy diễn mà phương pháp khi bình phương trở thành chỉ là một phép xấp xỉ cho $n$ lớn.) Xác suất để $V \le v$ lúc này là
$$\frac{\int_{(z_1, \dots, z_k)\text{ thuộc }S\text{ và }z_1^2 + \cdots + z_k^2 \le v} \exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)\,dz_2\dots dz_k}{\int_{(z_1, \dots, z_k)\text{ thuộc }S} \exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)\,dz_2\dots dz_k}. \tag{20}$$
Bởi vì siêu phẳng (19) đi qua gốc tọa độ của không gian $k$ chiều, tử số trong (20) là một tích phân trên phần trong của một siêu cầu $(k - 1)$ chiều có tâm tại gốc tọa độ. Một phép biến đổi thích hợp sang tọa độ cực suy rộng với bán kính $\chi$ và các góc $\omega_1, \dots, \omega_{k-2}$ sẽ biến đổi (20) thành
$$\frac{\int_{\chi^2 \le v} e^{-\chi^2/2} \chi^{k-2} f(\omega_1, \dots, \omega_{k-2})\,d\chi\,d\omega_1\dots d\omega_{k-2}}{\int e^{-\chi^2/2} \chi^{k-2} f(\omega_1, \dots, \omega_{k-2})\,d\chi\,d\omega_1\dots d\omega_{k-2}}$$
với một hàm $f$ nào đó (xem bài tập 15); sau đó việc lấy tích phân theo các góc $\omega_1, \dots, \omega_{k-2}$ cho ra một thừa số hằng số triệt tiêu nhau giữa tử số và mẫu số. Cuối cùng chúng ta thu được công thức
$$\frac{\int_0^{\sqrt{v}} e^{-\chi^2/2} \chi^{k-2}\,d\chi}{\int_0^\infty e^{-\chi^2/2} \chi^{k-2}\,d\chi} \tag{21}$$
cho xác suất xấp xỉ để $V \le v$.

Cách thiết lập (21) của chúng ta sử dụng ký hiệu $\chi$ để đại diện cho độ dài bán kính, giống hệt như Pearson đã làm trong bài báo gốc của ông; đây là cách mà kiểm định $\chi^2$ có được tên gọi của nó. Thay thế $t = \chi^2/2$, các tích phân có thể được biểu diễn thông qua hàm gamma không đầy đủ, mà chúng ta đã thảo luận trong Mục 1.2.11.3:
$$\lim_{n\to\infty} \Pr(V \le v) = \gamma\Bigl(\frac{k - 1}{2}, \frac{v}{2}\Bigr) \Big/ \Gamma\Bigl(\frac{k - 1}{2}\Bigr). \tag{22}$$
Đây là định nghĩa của phân phối khi bình phương với $k - 1$ bậc tự do.

Bây giờ chúng ta chuyển sang kiểm định KS. Vào năm 1933, A. N. Kolmogorov đã đề xuất một phép kiểm định dựa trên đại lượng thống kê
$$K_n = \sqrt{n} \max_{-\infty < x < +\infty} \bigl|F_n(x) - F(x)\bigr| = \max(K_n^+, K_n^-). \tag{23}$$

<!-- [Vol. 2 | Book Page 57 | PDF Page 69] -->

N. V. Smirnov đã thảo luận một số cải biên của phép kiểm định này vào năm 1939, bao gồm việc khảo sát riêng rẽ $K_n^+$ và $K_n^-$ như chúng ta đã gợi ý ở trên. Có một họ lớn các phép kiểm định tương tự, nhưng hai thống kê $K_n^+$ và $K_n^-$ dường như thuận tiện nhất cho ứng dụng máy tính. Một bài tổng quan toàn diện về các tài liệu khoa học liên quan đến các kiểm định KS và các tổng quát hóa của chúng, bao gồm một danh mục tài liệu tham khảo phong phú, xuất hiện trong chuyên khảo của J. Durbin, *Regional Conf. Series on Applied Math.* **9** (SIAM, 1973).

Để nghiên cứu phân phối của $K_n^+$ và $K_n^-$, chúng ta bắt đầu với sự kiện cơ bản sau đây: *Nếu $X$ là một biến ngẫu nhiên có phân phối liên tục $F(x)$, thì $F(X)$ là một số thực có phân phối đều giữa $0$ và $1$.* Để chứng minh điều này, chúng ta chỉ cần kiểm tra rằng nếu $0 \le y \le 1$ thì ta có $F(X) \le y$ với xác suất $y$. Bởi vì $F$ liên tục, $F(x_0) = y$ với một $x_0$ nào đó; do đó xác suất để $F(X) \le y$ là xác suất để $X \le x_0$. Theo định nghĩa, xác suất sau chính là $F(x_0)$, nghĩa là nó bằng $y$.

Đặt $Y_j = nF(X_j)$, với $1 \le j \le n$, trong đó các $X$ đã được sắp xếp như trong Bước 2 phía trước phương trình (13). Khi đó các biến $Y_j$ về bản chất là giống hệt như các số ngẫu nhiên độc lập, có phân phối đều giữa $0$ và $n$ đã được sắp xếp theo thứ tự không giảm, $Y_1 \le Y_2 \le \cdots \le Y_n$; và phương trình đầu tiên của (13) có thể được biến đổi thành
$$K_n^+ = \frac{1}{\sqrt{n}} \max(1 - Y_1, 2 - Y_2, \dots, n - Y_n).$$
Nếu $0 \le t \le n$, xác suất để $K_n^+ \le t/\sqrt{n}$ do đó là xác suất để $Y_j \ge j - t$ với $1 \le j \le n$. Điều này không khó để biểu diễn thông qua các tích phân $n$ chiều,
$$\frac{\int_{\alpha_n}^n dy_n \int_{\alpha_{n-1}}^{y_n} dy_{n-1} \dots \int_{\alpha_1}^{y_2} dy_1}{\int_0^n dy_n \int_0^{y_n} dy_{n-1} \dots \int_0^{y_2} dy_1}, \qquad \text{trong đó} \qquad \alpha_j = \max(j - t, 0). \tag{24}$$
Mẫu số ở đây được tính ngay lập tức: Người ta tìm thấy nó bằng $n^n / n!$, điều này hoàn toàn hợp lý bởi vì siêu lập phương gồm tất cả các vector $(y_1, y_2, \dots, y_n)$ với $0 \le y_j < n$ có thể tích $n^n$, và nó có thể được chia thành $n!$ phần bằng nhau tương ứng với mỗi cách sắp thứ tự khả dĩ của các $y$. Tích phân ở tử số hơi khó hơn một chút, nhưng nó chịu khuất phục trước hướng tấn công được gợi ý trong bài tập 17, và chúng ta nhận được các công thức tổng quát
$$\begin{aligned}
\Pr\Bigl(K_n^+ \le \frac{t}{\sqrt{n}}\Bigr) &= \frac{t}{n^n} \sum_{0 \le k \le t} \binom{n}{k} (k - t)^k (t + n - k)^{n-k-1} \tag{25} \\[4pt]
&= 1 - \frac{t}{n^n} \sum_{t < k \le n} \binom{n}{k} (k - t)^k (t + n - k)^{n-k-1}. \tag{26}
\end{aligned}$$
Phân phối của $K_n^-$ là hoàn toàn giống hệt. Phương trình (26) lần đầu tiên thu được bởi N. V. Smirnov [*Uspekhi Mat. Nauk* **10** (1944), 176–206]; xem thêm Z. W. Birnbaum và Fred H. Tingey, *Annals Math. Stat.* **22** (1951), 592–596. Smirnov

<!-- [Vol. 2 | Book Page 58 | PDF Page 70] -->

đã suy ra công thức tiệm cận
$$\Pr(K_n^+ \le s) = 1 - e^{-2s^2}\Bigl(1 - \frac{2}{3}s/\sqrt{n} + O(1/n)\Bigr) \tag{27}$$
cho mọi $s \ge 0$ cố định; điều này mang lại các xấp xỉ cho $n$ lớn xuất hiện trong Bảng 2.

Định lý nhị thức Abel, phương trình 1.2.6–(16), cho thấy sự tương đương của (25) và (26). Chúng ta có thể mở rộng Bảng 2 bằng cách sử dụng một trong hai công thức, nhưng có một sự đánh đổi thú vị: Mặc dù tổng trong (25) chỉ có khoảng $s\sqrt{n}$ số hạng, khi $s = t/\sqrt{n}$ được cho trước, nó phải được tính bằng số học đa chính xác (multiple-precision arithmetic), bởi vì các số hạng đều lớn và các chữ số có nghĩa cao nhất của chúng triệt tiêu lẫn nhau. Không có vấn đề nào như vậy nảy sinh trong (26), bởi vì các số hạng của nó đều dương; nhưng (26) lại có tới $n - s\sqrt{n}$ số hạng.

### BÀI TẬP (EXERCISES)

**1.** [*00*] Dòng nào của bảng khi bình phương cần được sử dụng để kiểm tra xem giá trị $V = 7\frac{7}{48}$ của phương trình (5) có cao đến mức khó tin hay không?

**2.** [*20*] Nếu hai con xúc xắc bị “gắn chì” sao cho, trên một con xúc xắc, giá trị $1$ sẽ xuất hiện thường xuyên gấp đúng hai lần so với bất kỳ giá trị nào khác, và con xúc xắc kia cũng bị lệch tương tự về phía mặt $6$, hãy tính xác suất $p_s$ để tổng bằng đúng $s$ sẽ xuất hiện trên hai con xúc xắc, với $2 \le s \le 12$.

▶ **3.** [*23*] Một cặp xúc xắc bị gắn chì như mô tả trong bài tập trước đã được gieo $144$ lần, và quan sát được các giá trị sau đây:
$$\begin{array}{rccccccccccc}
\text{giá trị của } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[2pt]
\text{số quan sát được, } Y_s = & 2 & 6 & 10 & 16 & 18 & 32 & 20 & 13 & 16 & 9 & 2
\end{array}$$
Hãy áp dụng kiểm định khi bình phương cho *những* giá trị này, sử dụng các xác suất trong (1), giả vờ rằng cặp xúc xắc thực ra không bị biết trước là có lỗi. Kiểm định khi bình phương có phát hiện ra cặp xúc xắc tồi đó không? Nếu không, hãy giải thích tại sao.

▶ **4.** [*23*] Tác giả thực sự đã thu được dữ liệu trong thí nghiệm 1 của (9) bằng cách mô phỏng cặp xúc xắc trong đó một con là bình thường, còn con kia bị gắn chì sao cho nó luôn luôn ngửa mặt $1$ hoặc $6$. (Hai khả năng sau có xác suất ngang nhau.) Hãy tính các xác suất thay thế cho (1) trong trường hợp này, và bằng cách sử dụng một kiểm định khi bình phương hãy quyết định xem kết quả của thí nghiệm đó có nhất quán với việc cặp xúc xắc bị gắn chì theo cách này hay không.

**5.** [*22*] Cho $F(x)$ là phân phối đều, Hình 3(b). Hãy tìm $K_{20}^+$ và $K_{20}^-$ cho $20$ quan sát sau đây:
$$\begin{array}{cccccccccc}
0.414, & 0.732, & 0.236, & 0.162, & 0.259, & 0.442, & 0.189, & 0.693, & 0.098, & 0.302, \\
0.442, & 0.434, & 0.141, & 0.017, & 0.318, & 0.869, & 0.772, & 0.678, & 0.354, & 0.718,
\end{array}$$
và cho biết liệu các quan sát này có khác biệt đáng kể so với hành vi kỳ vọng đối với một trong hai phép kiểm định này hay không.

**6.** [*M20*] Xét $F_n(x)$, như được cho trong phương trình (10), với $x$ cố định. Xác suất để $F_n(x) = s/n$ là bao nhiêu, khi cho trước một số nguyên $s$? Giá trị trung bình của $F_n(x)$ là bao nhiêu? Độ lệch chuẩn là bao nhiêu?

**7.** [*M15*] Chứng minh rằng $K_n^+$ và $K_n^-$ không bao giờ có thể âm. Giá trị lớn nhất có thể mà $K_n^+$ có thể nhận là bao nhiêu?

**8.** [*00*] Nội dung chính văn có mô tả một thí nghiệm trong đó $20$ giá trị của thống kê $K_{10}^+$ đã thu được khi nghiên cứu một dãy ngẫu nhiên. Các giá trị này đã được vẽ đồ thị để thu được

<!-- [Vol. 2 | Book Page 59 | PDF Page 71] -->

Hình 4, và một thống kê KS đã được tính từ đồ thị thu được. Tại sao các mục bảng cho $n = 20$ lại được sử dụng để nghiên cứu thống kê thu được, thay vì các mục bảng cho $n = 10$?

▶ **9.** [*20*] Thí nghiệm được mô tả trong chính văn bao gồm việc vẽ đồ thị $20$ giá trị của $K_{10}^+$, được tính từ kiểm định cực đại của 5 áp dụng cho các phần khác nhau của một dãy ngẫu nhiên. Chúng ta cũng có thể đã tính $20$ giá trị tương ứng của $K_{10}^-$; bởi vì $K_{10}^-$ có cùng phân phối với $K_{10}^+$, chúng ta có thể gộp chung $40$ giá trị thu được như vậy (tức là $20$ giá trị của $K_{10}^+$ và $20$ giá trị của $K_{10}^-$), và một kiểm định KS có thể được áp dụng để chúng ta nhận được các giá trị mới $K_{40}^+$, $K_{40}^-$. Hãy thảo luận về ưu nhược điểm của ý tưởng này.

▶ **10.** [*20*] Giả sử một kiểm định khi bình phương được thực hiện bằng cách lấy $n$ quan sát, và thu được giá trị $V$. Bây giờ chúng ta lặp lại phép kiểm định trên chính $n$ quan sát này một lần nữa (tất nhiên là nhận được cùng các kết quả đó), rồi chúng ta gộp dữ liệu từ cả hai lần kiểm định lại với nhau, coi nó như một kiểm định khi bình phương duy nhất với $2n$ quan sát. (Thủ tục này vi phạm quy định của chính văn rằng tất cả các quan sát phải độc lập với nhau.) Giá trị thứ hai của $V$ có mối liên hệ như thế nào với giá trị thứ nhất?

**11.** [*10*] Giải bài tập 10 khi thay kiểm định khi bình phương bằng kiểm định KS.

**12.** [*M28*] Giả sử một kiểm định khi bình phương được thực hiện trên một tập hợp gồm $n$ quan sát, với giả định rằng $p_s$ là xác suất để mỗi quan sát rơi vào phân loại $s$; nhưng giả sử rằng trên thực tế các quan sát có xác suất $q_s \ne p_s$ rơi vào phân loại $s$. (Xem bài tập 3.) Tất nhiên, chúng ta muốn kiểm định khi bình phương phát hiện ra sự thật rằng giả định $p_s$ là không chính xác. Hãy chứng minh rằng điều này *sẽ* xảy ra, nếu $n$ đủ lớn. Hãy chứng minh cả kết quả tương tự cho kiểm định KS.

**13.** [*M24*] Chứng minh rằng các phương trình (13) tương đương với các phương trình (11).

▶ **14.** [*HM26*] Cho $Z_s$ được xác định bởi phương trình (18). Hãy chứng minh trực tiếp bằng cách sử dụng xấp xỉ Stirling rằng xác suất đa thức (multinomial probability)
$$n!\,p_1^{Y_1}\dots p_k^{Y_k}/Y_1!\dots Y_k! = e^{-V/2}/\sqrt{(2n\pi)^{k-1}p_1\dots p_k} + O(n^{-k/2}),$$
nếu $Z_1, Z_2, \dots, Z_k$ bị chặn khi $n \to \infty$. (Ý tưởng này dẫn đến một phép chứng minh cho kiểm định khi bình phương gần với “các nguyên lý đầu tiên” hơn nhiều, và đòi hỏi ít sự lập luận đại khái hơn, so với cách thiết lập trong chính văn.)

**15.** [*HM24*] Tọa độ cực trong hai chiều theo quy ước được định nghĩa bởi các phương trình $x = r\cos\theta$ và $y = r\sin\theta$. Phục vụ cho mục đích lấy tích phân, ta có $dx\,dy = r\,dr\,d\theta$. Tổng quát hơn, trong không gian $n$ chiều chúng ta có thể đặt
$$x_k = r\sin\theta_1\dots\sin\theta_{k-1}\cos\theta_k, \quad 1 \le k < n, \qquad \text{và} \qquad x_n = r\sin\theta_1\dots\sin\theta_{n-1}.$$
Chứng minh rằng trong trường hợp này
$$dx_1\,dx_2\dots dx_n = |r^{n-1}\sin^{n-2}\theta_1\dots\sin\theta_{n-2}\,dr\,d\theta_1\dots d\theta_{n-1}|.$$

▶ **16.** [*HM35*] Tổng quát hóa Định lý 1.2.11.3A để tìm giá trị của
$$\gamma(x + 1, x + z\sqrt{2x} + y)/\Gamma(x + 1),$$
cho $x$ lớn và $y, z$ cố định. Bỏ qua các số hạng của câu trả lời có bậc $O(1/x)$. Sử dụng kết quả này để tìm nghiệm xấp xỉ, $t$, cho phương trình
$$\gamma\Bigl(\frac{\nu}{2}, \frac{t}{2}\Bigr) \Big/ \Gamma\Bigl(\frac{\nu}{2}\Bigr) = p,$$
cho $\nu$ lớn và $p$ cố định, qua đó giải thích cho các công thức tiệm cận được chỉ ra trong Bảng 1. [*Gợi ý:* Xem bài tập 1.2.11.3–8.]

<!-- [Vol. 2 | Book Page 60 | PDF Page 72] -->

**17.** [*HM26*] Cho $t$ là một số thực cố định. Với $0 \le k \le n$, đặt
$$P_{nk}(x) = \int_{n-t}^x dx_n \int_{n-1-t}^{x_n} dx_{n-1} \dots \int_{k+1-t}^{x_{k+2}} dx_{k+1} \int_0^{x_{k+1}} dx_k \dots \int_0^{x_2} dx_1;$$
theo quy ước, đặt $P_{00}(x) = 1$. Chứng minh các hệ thức sau đây:
- a) $\displaystyle P_{nk}(x) = \int_n^{x+t} dx_n \int_{n-1}^{x_n} dx_{n-1} \dots \int_{k+1}^{x_{k+2}} dx_{k+1} \int_t^{x_{k+1}} dx_k \dots \int_t^{x_2} dx_1$.
- b) $P_{n0}(x) = (x + t)^n/n! - (x + t)^{n-1}/(n - 1)!$.
- c) $\displaystyle P_{nk}(x) - P_{n(k-1)}(x) = \frac{(k - t)^k}{k!} P_{(n-k)0}(x - k)$, nếu $1 \le k \le n$.
- d) Thu thập một công thức tổng quát cho $P_{nk}(x)$, và áp dụng nó vào việc tính giá trị của phương trình (24).

**18.** [*M20*] Đưa ra một lý do “đơn giản” giải thích tại sao $K_n^-$ lại có cùng phân phối xác suất như $K_n^+$.

**19.** [*HM48*] Phát triển các phép kiểm định, tương tự như kiểm định Kolmogorov–Smirnov, để sử dụng với các phân phối nhiều chiều $F(x_1, \dots, x_r) = \Pr(X_1 \le x_1, \dots, X_r \le x_r)$. (Các thủ tục như vậy có thể được sử dụng, chẳng hạn, để thay thế cho “kiểm định nối tiếp” (serial test) trong mục tiếp theo.)

**20.** [*HM41*] Suy ra các số hạng tiếp theo của dáng điệu tiệm cận của phân phối KS, mở rộng (27).

**21.** [*M40*] Mặc dù chính văn phát biểu rằng kiểm định KS chỉ nên được áp dụng khi $F(x)$ là một hàm phân phối liên tục, tất nhiên người ta vẫn có thể thử tính $K_n^+$ và $K_n^-$ ngay cả khi phân phối có các bước nhảy. Hãy phân tích hành vi có khả năng xảy ra của $K_n^+$ và $K_n^-$ đối với các phân phối gián đoạn $F(x)$ khác nhau. So sánh tính hiệu quả của phép kiểm định thống kê thu được với kiểm định khi bình phương trên một số mẫu số ngẫu nhiên.

**22.** [*HM46*] Khảo sát kiểm định KS “cải tiến” được gợi ý trong lời giải của bài tập 6.

**23.** [*M22*] (T. Gonzalez, S. Sahni, và W. R. Franta.) (a) Giả sử rằng giá trị cực đại trong công thức (13) cho thống kê KS $K_n^+$ đạt được tại một chỉ số cho trước $j$ mà $\lfloor nF(X_j) \rfloor = k$. Chứng minh rằng $F(X_j) = \max_{1 \le i \le n}\{F(X_i) \mid \lfloor nF(X_i) \rfloor = k\}$. (b) Thiết kế một thuật toán tính $K_n^+$ và $K_n^-$ trong $O(n)$ bước (mà không cần sắp xếp).

▶ **24.** [*40*] Thử nghiệm với các phân phối xác suất khác nhau $(p, q, r)$ trên ba phân loại, trong đó $p + q + r = 1$, bằng cách tính phân phối chính xác của thống kê khi bình phương $V$ cho các giá trị $n$ khác nhau, qua đó xác định xem phân phối khi bình phương với hai bậc tự do thực sự là một phép xấp xỉ chính xác đến mức nào.

**25.** [*HM26*] Giả sử $Y_i = \sum_{j=1}^n a_{ij}X_j + \mu_i$ với $1 \le i \le m$, trong đó $X_1, \dots, X_n$ là các biến ngẫu nhiên độc lập có kỳ vọng bằng không và phương sai đơn vị, và ma trận $A = (a_{ij})$ có hạng $n$.
- a) Biểu diễn ma trận hiệp phương sai $C = (c_{ij})$, trong đó $c_{ij} = \text{E}(Y_i - \mu_i)(Y_j - \mu_j)$, theo ma trận $A$.
- b) Chứng minh rằng nếu $\bar{C} = (\bar{c}_{ij})$ là bất kỳ ma trận nào sao cho $C\bar{C}C = C$, thì đại lượng thống kê
$$W = \sum_{i=1}^m \sum_{j=1}^m (Y_i - \mu_i)(Y_j - \mu_j)\bar{c}_{ij}$$
bằng $X_1^2 + \cdots + X_n^2$. [Hệ quả là, nếu các $X_j$ có phân phối chuẩn, $W$ sẽ có phân phối khi bình phương với $n$ bậc tự do.]
