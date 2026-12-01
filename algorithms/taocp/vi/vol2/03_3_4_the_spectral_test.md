<!-- [Vol. 2 | Book Page 93 | PDF Page 105] -->

# 3.3.4. Kiểm định phổ (The Spectral Test)

Trong mục này chúng ta sẽ nghiên cứu một cách đặc biệt quan trọng để kiểm tra chất lượng của các bộ sinh số ngẫu nhiên đồng dư tuyến tính. Không những mọi bộ sinh tốt đều vượt qua phép kiểm định này, mà tất cả các bộ sinh hiện được biết là tồi đều thực sự *thất bại* trước nó. Do đó đây là phép kiểm định mạnh nhất được biết đến tính cho tới nay, và nó xứng đáng nhận được sự quan tâm đặc biệt. Cuộc thảo luận của chúng ta cũng sẽ làm sáng tỏ một số giới hạn căn bản về mức độ ngẫu nhiên mà chúng ta có thể kỳ vọng từ các dãy đồng dư tuyến tính và những tổng quát hóa của chúng.

Kiểm định phổ hàm chứa các khía cạnh của cả kiểm định thực nghiệm lẫn kiểm định lý thuyết đã được nghiên cứu trong các mục trước: Nó giống các kiểm định lý thuyết bởi vì nó xử lý các tính chất của toàn bộ chu kỳ của dãy, và nó giống các kiểm định thực nghiệm bởi vì nó đòi hỏi một chương trình máy tính để xác định kết quả.

**A. Những ý tưởng làm nền tảng cho phép kiểm định (Ideas underlying the test).** Các tiêu chuẩn ngẫu nhiên quan trọng nhất dường như dựa vào các tính chất của phân phối đồng thời của $t$ phần tử liên tiếp của dãy, và kiểm định phổ làm việc trực tiếp với phân phối này. Nếu chúng ta có một dãy $\langle U_n \rangle$ có chu kỳ $m$, ý tưởng cơ bản là phân tích tập hợp gồm tất cả $m$ điểm
$$\big\{\, (U_n, U_{n+1}, \ldots, U_{n+t-1}) \;\big|\; 0 \le n < m \,\big\} \tag{1}$$
trong không gian $t$ chiều.

Để đơn giản, chúng ta sẽ giả sử rằng chúng ta có một dãy đồng dư tuyến tính $(X_0, a, c, m)$ có độ dài chu kỳ cực đại $m$ (sao cho $c \ne 0$), hoặc $m$ là số nguyên tố và $c = 0$ và độ dài chu kỳ là $m - 1$. Trong trường hợp sau, chúng ta sẽ bổ sung điểm $(0, 0, \ldots, 0)$ vào tập hợp (1), sao cho luôn có tổng cộng $m$ điểm; điểm phụ thêm này có ảnh hưởng không đáng kể khi $m$ lớn, và nó làm cho lý thuyết trở nên đơn giản hơn nhiều. Dưới các giả định này, (1) có thể được viết lại thành
$$\left\{\, \frac{1}{m}\big(x, s(x), s(s(x)), \ldots, s^{[t-1]}(x)\big) \;\middle|\; 0 \le x < m \,\right\}, \tag{2}$$
trong đó
$$s(x) = (ax + c) \bmod m \tag{3}$$
là phần tử kế tiếp của $x$. Chúng ta chỉ đang xét tập hợp của tất cả các điểm như vậy trong $t$ chiều, chứ không xét thứ tự mà các điểm đó thực sự được sinh ra. Nhưng thứ tự sinh lại được phản ánh trong sự phụ thuộc giữa các thành phần của các vector; và kiểm định phổ nghiên cứu sự phụ thuộc như vậy đối với các số chiều $t$ khác nhau bằng cách xử lý toàn bộ tập hợp các điểm (2).

Ví dụ, Hình 8 cho thấy một trường hợp nhỏ điển hình trong $2$ và $3$ chiều, đối với bộ sinh có
$$s(x) = (137x + 187) \bmod 256. \tag{4}$$

<!-- [Vol. 2 | Book Page 94 | PDF Page 106] -->

![Hình 8. (a) Lưới hai chiều được tạo bởi tất cả các cặp điểm liên tiếp $(X_n, X_{n+1})$, khi $X_{n+1} = (137X_n + 187) \bmod 256$. (b) Lưới ba chiều của các bộ ba $(X_n, X_{n+1}, X_{n+2})$.](../../assets/vol2/fig_03_08_spectral_grid_2d_3d.png)

**Hình 8.** (a) Lưới hai chiều được tạo bởi tất cả các cặp điểm liên tiếp $(X_n, X_{n+1})$, khi $X_{n+1} = (137X_n + 187) \bmod 256$. (b) Lưới ba chiều của các bộ ba $(X_n, X_{n+1}, X_{n+2})$.

Tất nhiên một bộ sinh với độ dài chu kỳ $256$ sẽ hầu như chẳng ngẫu nhiên chút nào, nhưng $256$ đủ nhỏ để chúng ta có thể vẽ biểu đồ và thu nhận một số sự thấu hiểu trước khi chuyển sang các giá trị $m$ lớn hơn vốn được quan tâm trong thực tế.

Có lẽ điều gây ấn tượng mạnh nhất về khuôn mẫu của các ô vuông trong Hình 8(a) là chúng ta có thể phủ tất cả chúng bằng một số lượng khá nhỏ các đường thẳng song song; thật vậy, có nhiều họ đường thẳng song song khác nhau sẽ đi qua tất cả các điểm. Chẳng hạn, một tập hợp gồm $20$ đường thẳng gần như thẳng đứng sẽ làm được việc đó, cũng giống như một tập hợp gồm $21$ đường thẳng nghiêng lên trên theo một góc xấp xỉ $30^\circ$. Chúng ta thường quan sát thấy những khuôn mẫu tương tự khi lái xe ngang qua những cánh đồng nông trại đã được gieo trồng theo một cách có hệ thống.

Nếu xét cùng bộ sinh đó trong ba chiều, chúng ta thu được $256$ điểm trong một hình lập phương, nhận được bằng cách ghép thêm một thành phần “độ cao” $s(s(x))$ vào mỗi điểm trong số $256$ điểm $(x, s(x))$ trên mặt phẳng của Hình 8(a), như được hiển thị trong Hình 8(b). Hãy tưởng tượng rằng cấu trúc tinh thể 3-D này đã được chế tạo thành một mô hình vật lý, một khối lập phương mà chúng ta có thể xoay trong lòng bàn tay; khi xoay nó, chúng ta sẽ nhận thấy các họ mặt phẳng song song khác nhau bao trùm toàn bộ các điểm. Theo lời của Wallace Givens, các số ngẫu nhiên nằm “chủ yếu trên các mặt phẳng” (“mainly in the planes”).

Thoạt nhìn, chúng ta có thể nghĩ rằng hành vi có hệ thống như vậy là quá thiếu ngẫu nhiên đến mức làm cho các bộ sinh đồng dư trở nên hoàn toàn vô giá trị; nhưng suy ngẫm cẩn thận hơn, đồng thời ghi nhớ rằng $m$ là khá lớn trong thực tế, sẽ mang lại một cái nhìn sâu sắc hơn. Cấu trúc đều đặn trong Hình 8 về bản chất là “độ hạt” (grain) mà chúng ta nhìn thấy khi soi các số ngẫu nhiên của mình dưới một kính hiển vi có độ phóng đại cao. Nếu chúng ta lấy các số thực sự ngẫu nhiên giữa $0$ và $1$, rồi làm tròn hoặc chặt cụt chúng tới độ chính xác hữu hạn sao cho mỗi số là một bội nguyên của $1/\nu$ với một số $\nu$ cho trước nào đó, thì các điểm $t$ chiều (1) mà chúng ta thu được sẽ có một tính chất cực kỳ đều đặn khi được nhìn qua kính hiển vi.

Gọi $1/\nu_2$ là khoảng cách cực đại giữa các đường thẳng, lấy trên tất cả các họ đường thẳng song song phủ kín các điểm $\big\{(x/m, s(x)/m)\big\}$ trong hai

<!-- [Vol. 2 | Book Page 95 | PDF Page 107] -->

chiều. Chúng ta sẽ gọi $\nu_2$ là *độ chính xác* (accuracy) hai chiều của bộ sinh số ngẫu nhiên, bởi vì các cặp số liên tiếp có một cấu trúc tinh vi về cơ bản là mịn đến mức một phần $\nu_2$. Tương tự, gọi $1/\nu_3$ là khoảng cách cực đại giữa các mặt phẳng, lấy trên tất cả các họ mặt phẳng song song phủ kín mọi điểm $\big\{(x/m, s(x)/m, s(s(x))/m)\big\}$; chúng ta sẽ gọi $\nu_3$ là độ chính xác trong ba chiều. Độ chính xác $t$ chiều $\nu_t$ là nghịch đảo của khoảng cách cực đại giữa các siêu phẳng, lấy trên tất cả các họ siêu phẳng $(t - 1)$ chiều song song phủ kín mọi điểm $\big\{(x/m, s(x)/m, \ldots, s^{[t-1]}(x)/m)\big\}$.

Sự khác biệt cốt lõi giữa các dãy tuần hoàn và các dãy thực sự ngẫu nhiên đã bị chặt cụt thành các bội của $1/\nu$ là ở chỗ độ chính xác của các dãy thực sự ngẫu nhiên là như nhau trong mọi số chiều, trong khi độ chính xác của các dãy tuần hoàn lại giảm đi khi $t$ tăng lên. Thật vậy, bởi vì chỉ có $m$ điểm trong khối lập phương $t$ chiều khi $m$ là độ dài chu kỳ, chúng ta không thể đạt được một độ chính xác $t$ chiều vượt quá khoảng $m^{1/t}$.

Khi xét tính độc lập của $t$ giá trị liên tiếp, các số ngẫu nhiên sinh bởi máy tính về cơ bản sẽ hành xử như thể chúng ta lấy các số thực sự ngẫu nhiên rồi chặt cụt chúng xuống còn $\lg \nu_t$ bit, trong đó $\nu_t$ giảm dần khi $t$ tăng lên. Trong thực tế, độ chính xác biến thiên như vậy thường là tất cả những gì chúng ta cần. Chúng ta không khăng khăng đòi hỏi rằng độ chính xác 10 chiều phải là $2^{32}$, theo nghĩa là tất cả $(2^{32})^{10}$ bộ 10 khả dĩ $(U_n, U_{n+1}, \ldots, U_{n+9})$ đều phải có khả năng xảy ra ngang nhau trên một máy 32-bit; đối với những giá trị lớn như vậy của $t$, chúng ta chỉ muốn một vài bit đầu của $(U_n, U_{n+1}, \ldots, U_{n+t-1})$ hành xử như thể chúng là ngẫu nhiên một cách độc lập.

Mặt khác, khi một ứng dụng đòi hỏi độ phân giải cao của dãy số ngẫu nhiên, các dãy đồng dư tuyến tính đơn giản tất yếu sẽ không đáp ứng đủ. Thay vào đó cần phải sử dụng một bộ sinh có chu kỳ dài hơn, ngay cả khi chỉ một phần nhỏ của chu kỳ thực sự sẽ được sinh ra. Việc bình phương độ dài chu kỳ về cơ bản sẽ bình phương độ chính xác trong các số chiều cao hơn; nghĩa là, nó sẽ nhân đôi số bit chính xác hiệu dụng.

Kiểm định phổ dựa trên các giá trị của $\nu_t$ với $t$ nhỏ, chẳng hạn $2 \le t \le 6$. Các số chiều $2$, $3$, và $4$ dường như đã đủ để phát hiện những khiếm khuyết quan trọng trong một dãy, nhưng bởi vì chúng ta đang xét toàn bộ chu kỳ nên sẽ là khôn ngoan nếu thận trọng đôi chút và tăng thêm một hoặc hai chiều nữa; mặt khác, các giá trị của $\nu_t$ với $t \ge 10$ dường như chẳng có bất kỳ ý nghĩa thực tế nào. (Đây là một điều may mắn, bởi vì dường như khá khó để tính thật chính xác độ chính xác $\nu_t$ khi $t \ge 10$.)

Có một mối liên hệ mơ hồ giữa kiểm định phổ và kiểm định nối tiếp; ví dụ, một trường hợp đặc biệt của kiểm định nối tiếp, lấy trên toàn bộ chu kỳ như trong bài tập 3.3.3–19, đếm số lượng các ô vuông trong mỗi hình vuông con trong số $64$ hình vuông con của Hình 8(a). Sự khác biệt chính là kiểm định phổ xoay các chấm điểm sao cho khám phá ra được hướng bất lợi nhất. Chúng ta sẽ quay trở lại với kiểm định nối tiếp ở phần sau của mục này.

Thoạt nhìn có thể dường như chúng ta chỉ nên áp dụng kiểm định phổ cho một giá trị đủ cao nào đó của $t$; nếu một bộ sinh vượt qua phép kiểm định trong ba chiều, có vẻ hợp lý là nó cũng phải vượt qua phép kiểm định 2-D, do đó chúng ta cứ việc bỏ qua phép kiểm định sau. Ngụy biện trong lập luận này xảy ra bởi vì chúng ta áp dụng những điều kiện nghiêm ngặt hơn ở các số chiều thấp hơn. Một tình huống tương tự cũng xảy ra với kiểm định nối tiếp:

<!-- [Vol. 2 | Book Page 96 | PDF Page 108] -->

Hãy xét một bộ sinh (một cách hoàn toàn đúng đắn) có số lượng điểm gần như nhau trong mỗi khối lập phương con của khối lập phương đơn vị, khi khối lập phương đơn vị được chia thành $64$ khối lập phương con có kích thước $\frac{1}{4} \times \frac{1}{4} \times \frac{1}{4}$; chính bộ sinh này có thể tạo ra những hình vuông con hoàn toàn *trống rỗng* của hình vuông đơn vị, khi hình vuông đơn vị được chia thành $64$ hình vuông con có kích thước $\frac{1}{8} \times \frac{1}{8}$. Bởi vì chúng ta nâng cao kỳ vọng của mình ở các số chiều thấp hơn, một phép kiểm định riêng biệt cho từng số chiều là điều bắt buộc.

Không phải lúc nào cũng đúng là $\nu_t \le m^{1/t}$, mặc dù cận trên này có hiệu lực khi các điểm tạo thành một lưới chữ nhật. Ví dụ, hóa ra là $\nu_2 = \sqrt{274} > \sqrt{256}$ trong Hình 8, bởi vì một cấu trúc gần như lục giác đưa $m$ điểm lại gần nhau hơn so với mức có thể đạt được trong một cách sắp xếp thuần túy chữ nhật.

Để phát triển một thuật toán tính $\nu_t$ một cách hiệu quả, chúng ta phải nhìn sâu hơn vào lý thuyết toán học đi kèm. Do đó một độc giả không có thiên hướng toán học được khuyên nên nhảy sang phần D của mục này, nơi kiểm định phổ được trình bày như một phương pháp “lắp vào dùng ngay” kèm theo một số ví dụ. Tuy nhiên phần toán học đằng sau kiểm định phổ chỉ đòi hỏi một số thao tác sơ cấp trên các vector.

Một số tác giả đã gợi ý sử dụng số lượng tối thiểu $N_t$ các đường thẳng hoặc siêu phẳng phủ song song làm tiêu chuẩn, thay vì khoảng cách cực đại $1/\nu_t$ giữa chúng. Tuy nhiên, con số $N_t$ này dường như không quan trọng bằng khái niệm độ chính xác được định nghĩa ở trên, bởi vì nó bị làm lệch bởi mức độ gần nhau giữa độ dốc của các đường thẳng hoặc siêu phẳng với các trục tọa độ của khối lập phương. Ví dụ, $20$ đường thẳng gần như thẳng đứng phủ kín tất cả các điểm của Hình 8(a) thực ra cách nhau $1/\sqrt{328}$ đơn vị, theo phương trình (14) bên dưới với $(u_1, u_2) = (18, -2)$; điều này có thể hàm ý một cách sai lầm về độ chính xác một phần $\sqrt{328}$, hoặc thậm chí có lẽ là độ chính xác một phần $20$. Độ chính xác thực sự chỉ ở mức một phần $\sqrt{274}$ chỉ được hiện thực hóa đối với họ lớn hơn gồm $21$ đường thẳng có hệ số góc $7/15$; một họ khác gồm $24$ đường thẳng, với hệ số góc $-11/13$, cũng có khoảng cách giữa các đường thẳng lớn hơn so với họ 20 đường thẳng, bởi vì $1/\sqrt{290} > 1/\sqrt{328}$. Cách thức chính xác mà các họ đường thẳng hành xử tại biên của siêu lập phương đơn vị dường như không phải là một tiêu chuẩn đặc biệt “gọn đẹp” hay có ý nghĩa. Tuy nhiên, đối với những người thích đếm các siêu phẳng, vẫn có thể tính $N_t$ bằng cách sử dụng một phương pháp khá giống với cách mà chúng ta sẽ tính $\nu_t$ (xem bài tập 16).

**\*B. Lý thuyết đằng sau phép kiểm định (Theory behind the test).** Để phân tích tập hợp cơ sở (2), chúng ta bắt đầu với nhận xét rằng
$$\frac{1}{m} s^{[j]}(x) = \left( \frac{a^j x + (1 + a + \cdots + a^{j-1})c}{m} \right) \bmod 1. \tag{5}$$
Chúng ta có thể loại bỏ phép toán “$\bmod 1$” bằng cách mở rộng tập hợp một cách tuần hoàn, tạo ra vô hạn bản sao của siêu lập phương $t$ chiều ban đầu, trải rộng ra theo mọi hướng. Điều này mang lại cho chúng ta tập hợp
$$\begin{aligned}
L &= \left\{\, \left( \frac{x}{m} + k_1,\, \frac{s(x)}{m} + k_2,\, \ldots,\, \frac{s^{[t-1]}(x)}{m} + k_t \right) \;\middle|\; \text{các số nguyên } x, k_1, k_2, \ldots, k_t \,\right\} \\
&= \left\{\, V_0 + \left( \frac{x}{m} + k_1,\, \frac{ax}{m} + k_2,\, \ldots,\, \frac{a^{t-1}x}{m} + k_t \right) \;\middle|\; \text{các số nguyên } x, k_1, k_2, \ldots, k_t \,\right\},
\end{aligned}$$

<!-- [Vol. 2 | Book Page 97 | PDF Page 109] -->

trong đó
$$V_0 = \frac{1}{m}\big(0, c, (1 + a)c, \ldots, (1 + a + \cdots + a^{t-2})c\big) \tag{6}$$
là một vector hằng. Biến $k_1$ là dư thừa trong biểu diễn này của $L$, bởi vì chúng ta có thể đổi $(x, k_1, k_2, \ldots, k_t)$ thành $(x + k_1 m, 0, k_2 - a k_1, \ldots, k_t - a^{t-1} k_1)$, đưa $k_1$ về không mà không làm mất tính tổng quát. Do đó chúng ta thu được công thức tương đối đơn giản
$$L = \{\, V_0 + y_1 V_1 + y_2 V_2 + \cdots + y_t V_t \mid \text{các số nguyên } y_1, y_2, \ldots, y_t \,\}, \tag{7}$$
trong đó
$$\begin{aligned}
V_1 &= \frac{1}{m}(1, a, a^2, \ldots, a^{t-1}); \tag{8} \\
V_2 &= (0, 1, 0, \ldots, 0), \quad V_3 = (0, 0, 1, \ldots, 0), \quad \ldots, \quad V_t = (0, 0, 0, \ldots, 1). \tag{9}
\end{aligned}$$
Các điểm $(x_1, x_2, \ldots, x_t)$ của $L$ thỏa mãn $0 \le x_j < 1$ với mọi $j$ chính là $m$ điểm của tập hợp ban đầu (2) của chúng ta.

Hãy chú ý rằng số gia $c$ chỉ xuất hiện trong $V_0$, và tác động của $V_0$ chỉ đơn thuần là dịch chuyển tất cả các phần tử của $L$ mà không làm thay đổi khoảng cách tương đối giữa chúng; do đó *$c$ không ảnh hưởng đến kiểm định phổ theo bất kỳ cách nào*, và chúng ta hoàn toàn có thể giả sử rằng $V_0 = (0, 0, \ldots, 0)$ khi tính $\nu_t$. Khi $V_0$ là vector không, chúng ta có một *mạng* (lattice) các điểm
$$L_0 = \{\, y_1 V_1 + y_2 V_2 + \cdots + y_t V_t \mid \text{các số nguyên } y_1, y_2, \ldots, y_t \,\}, \tag{10}$$
và mục tiêu của chúng ta là nghiên cứu khoảng cách giữa các siêu phẳng $(t - 1)$ chiều liền kề nhau, trong các họ siêu phẳng song song phủ kín tất cả các điểm của $L_0$.

Một họ các siêu phẳng $(t - 1)$ chiều song song có thể được xác định bởi một vector khác không $U = (u_1, \ldots, u_t)$ vuông góc với tất cả chúng; và tập hợp các điểm trên một siêu phẳng cụ thể khi đó là
$$\{\, (x_1, \ldots, x_t) \mid x_1 u_1 + \cdots + x_t u_t = q \,\}, \tag{11}$$
trong đó $q$ là một hằng số khác nhau cho mỗi siêu phẳng trong họ. Nói cách khác, mỗi siêu phẳng là tập hợp tất cả các vector $X$ mà tại đó *tích vô hướng* (dot product) $X \cdot U$ có một giá trị cho trước $q$. Trong trường hợp của chúng ta, các siêu phẳng đều cách nhau một khoảng cố định, và một trong số chúng chứa $(0, 0, \ldots, 0)$; do đó chúng ta có thể điều chỉnh độ lớn của $U$ sao cho tập hợp của tất cả các giá trị *nguyên* $q$ cho ra toàn bộ các siêu phẳng trong họ. Khi đó khoảng cách giữa các siêu phẳng lân cận là khoảng cách cực tiểu từ $(0, 0, \ldots, 0)$ đến siêu phẳng ứng với $q = 1$, cụ thể là
$$\min_{\text{các số thực } x_1, \ldots, x_t} \left\{\, \sqrt{x_1^2 + \cdots + x_t^2} \;\middle|\; x_1 u_1 + \cdots + x_t u_t = 1 \,\right\}. \tag{12}$$
Bất đẳng thức Cauchy (xem bài tập 1.2.3–30) cho chúng ta biết rằng
$$(x_1 u_1 + \cdots + x_t u_t)^2 \le (x_1^2 + \cdots + x_t^2)(u_1^2 + \cdots + u_t^2), \tag{13}$$

<!-- [Vol. 2 | Book Page 98 | PDF Page 110] -->

do đó giá trị cực tiểu trong (12) xảy ra khi mỗi $x_j = u_j / (u_1^2 + \cdots + u_t^2)$; khoảng cách giữa các siêu phẳng lân cận là
$$1 \Big/ \sqrt{u_1^2 + \cdots + u_t^2} = 1/\text{length}(U). \tag{14}$$
Nói cách khác, đại lượng $\nu_t$ mà chúng ta tìm kiếm chính là độ dài của vector ngắn nhất $U$ xác định một họ các siêu phẳng $\{\, X \cdot U = q \mid \text{số nguyên } q \,\}$ chứa tất cả các phần tử của $L_0$.

Một vector $U = (u_1, \ldots, u_t)$ như vậy phải khác không, và nó phải thỏa mãn $V \cdot U = \text{số nguyên}$ với mọi $V$ thuộc $L_0$. Đặc biệt, bởi vì các điểm $(1, 0, \ldots, 0)$, $(0, 1, \ldots, 0)$, $\ldots$, $(0, 0, \ldots, 1)$ đều thuộc $L_0$, tất cả các $u_j$ đều phải là số nguyên. Hơn nữa, bởi vì $V_1$ thuộc $L_0$, chúng ta phải có $\frac{1}{m}(u_1 + a u_2 + \cdots + a^{t-1} u_t) = \text{số nguyên}$, tức là,
$$u_1 + a u_2 + \cdots + a^{t-1} u_t \equiv 0 \ (\text{modulo } m). \tag{15}$$
Ngược lại, bất kỳ vector nguyên khác không nào $U = (u_1, \ldots, u_t)$ thỏa mãn (15) đều xác định một họ siêu phẳng có các tính chất được yêu cầu, bởi vì toàn bộ $L_0$ sẽ được phủ kín: Tích vô hướng $(y_1 V_1 + \cdots + y_t V_t) \cdot U$ sẽ là một số nguyên đối với mọi số nguyên $y_1, \ldots, y_t$. Chúng ta đã chứng minh được rằng
$$\begin{aligned}
\nu_t^2 &= \min_{(u_1, \ldots, u_t) \ne (0, \ldots, 0)} \big\{\, u_1^2 + \cdots + u_t^2 \;\big|\; u_1 + a u_2 + \cdots + a^{t-1} u_t \equiv 0 \ (\text{modulo } m) \,\big\} \\
&= \min_{(x_1, \ldots, x_t) \ne (0, \ldots, 0)} \big((m x_1 - a x_2 - a^2 x_3 - \cdots - a^{t-1} x_t)^2 + x_2^2 + x_3^2 + \cdots + x_t^2\big).
\end{aligned} \tag{16}$$

**C. Thiết lập một phương pháp tính toán (Deriving a computational method).** Bây giờ chúng ta đã quy kiểm định phổ về bài toán tìm giá trị cực tiểu (16); nhưng làm thế nào trên đời này chúng ta có thể xác định được giá trị cực tiểu đó trong một khoảng thời gian hợp lý? Việc tìm kiếm vét cạn (brute-force search) là điều không tưởng, bởi vì $m$ rất lớn trong các trường hợp được quan tâm trong thực tế.

Sẽ rất thú vị và có lẽ hữu ích hơn nếu chúng ta phát triển một phương pháp tính toán để giải một bài toán thậm chí còn tổng quát hơn: *Tìm giá trị cực tiểu của đại lượng*
$$f(x_1, \ldots, x_t) = (u_{11} x_1 + \cdots + u_{t1} x_t)^2 + \cdots + (u_{1t} x_1 + \cdots + u_{tt} x_t)^2 \tag{17}$$
*trên tất cả các vector nguyên khác không $(x_1, \ldots, x_t)$, khi cho trước một ma trận hệ số không suy biến bất kỳ $U = (u_{ij})$.* Biểu thức (17) được gọi là một “dạng toàn phương xác định dương” (positive definite quadratic form) theo $t$ biến. Bởi vì $U$ không suy biến, (17) không thể bằng không trừ khi các $x_j$ đều bằng không.

Chúng ta hãy viết $U_1, \ldots, U_t$ cho các hàng của $U$. Khi đó (17) có thể được viết thành
$$f(x_1, \ldots, x_t) = (x_1 U_1 + \cdots + x_t U_t) \cdot (x_1 U_1 + \cdots + x_t U_t), \tag{18}$$
bình phương độ dài của vector $x_1 U_1 + \cdots + x_t U_t$. Ma trận không suy biến $U$ có ma trận nghịch đảo, điều này có nghĩa là chúng ta có thể tìm được các vector xác định duy nhất $V_1, \ldots, V_t$ sao cho
$$U_i \cdot V_j = \delta_{ij}, \qquad 1 \le i, j \le t. \tag{19}$$

<!-- [Vol. 2 | Book Page 99 | PDF Page 111] -->

Ví dụ, trong dạng đặc biệt (16) nảy sinh ở kiểm định phổ, ta có
$$\begin{aligned}
U_1 &= (\phantom{-a^{t-1}}m, 0, 0, \ldots, 0), & V_1 &= \tfrac{1}{m}(1, a, a^2, \ldots, a^{t-1}), \\
U_2 &= (\phantom{-a^{t-1}}{-a}, 1, 0, \ldots, 0), & V_2 &= \phantom{\tfrac{1}{m}}(0, 1, \phantom{a}0, \ldots, \phantom{a^{t-1}}0), \\
U_3 &= (\phantom{a^{t-1}}{-a^2}, 0, 1, \ldots, 0), & V_3 &= \phantom{\tfrac{1}{m}}(0, 0, \phantom{a}1, \ldots, \phantom{a^{t-1}}0), \\
&\;\;\vdots & &\;\;\vdots \\
U_t &= (-a^{t-1}, 0, 0, \ldots, 1), & V_t &= \phantom{\tfrac{1}{m}}(0, 0, \phantom{a}0, \ldots, \phantom{a^{t-1}}1).
\end{aligned} \tag{20}$$
Các $V_j$ này chính là các vector (8), (9) mà chúng ta đã sử dụng để định nghĩa mạng ban đầu $L_0$ của mình. Như độc giả hẳn đã nghi ngờ, đây không phải là một sự trùng hợp ngẫu nhiên — thật vậy, nếu chúng ta bắt đầu với một mạng tùy ý $L_0$, được xác định bởi một tập hợp bất kỳ các vector độc lập tuyến tính $V_1, \ldots, V_t$, thì lập luận mà chúng ta đã sử dụng ở trên có thể được tổng quát hóa để chỉ ra rằng khoảng cách tách biệt cực đại giữa các siêu phẳng trong một họ phủ là tương đương với việc cực tiểu hóa (17), trong đó các hệ số $u_{ij}$ được định nghĩa bởi (19). (Xem bài tập 2.)

Bước đầu tiên của chúng ta trong việc cực tiểu hóa (18) là quy nó về một bài toán hữu hạn, cụ thể là chỉ ra rằng chúng ta sẽ không cần phải kiểm tra vô hạn vector $(x_1, \ldots, x_t)$ khi tìm giá trị cực tiểu. Đây chính là lúc các vector $V_1, \ldots, V_t$ phát huy tác dụng; ta có
$$x_k = (x_1 U_1 + \cdots + x_t U_t) \cdot V_k,$$
và bất đẳng thức Cauchy cho chúng ta biết rằng
$$\big((x_1 U_1 + \cdots + x_t U_t) \cdot V_k\big)^2 \le f(x_1, \ldots, x_t)(V_k \cdot V_k).$$
Do đó chúng ta đã suy ra được một cận trên hữu ích cho mỗi tọa độ $x_k$:

**Bổ đề A.** *Cho $(x_1, \ldots, x_t)$ là một vector khác không làm cực tiểu hóa (18) và cho $(y_1, \ldots, y_t)$ là một vector nguyên khác không bất kỳ. Khi đó*
$$x_k^2 \le f(y_1, \ldots, y_t)(V_k \cdot V_k), \qquad \text{với } 1 \le k \le t. \tag{21}$$
*Đặc biệt, đặt $y_i = \delta_{ij}$ với mọi $i$,*
$$x_k^2 \le (U_j \cdot U_j)(V_k \cdot V_k), \qquad \text{với } 1 \le j, k \le t. \quad \blacksquare \tag{22}$$

Bổ đề A quy bài toán về một phép tìm kiếm hữu hạn, nhưng vế phải của (21) thường quá lớn nên không thể thực hiện tìm kiếm vét cạn một cách khả thi; chúng ta cần ít nhất một ý tưởng nữa. Trong những dịp như vậy, một châm ngôn cổ xưa mang lại lời khuyên sáng suốt: “Nếu bạn không thể giải một bài toán theo cách nó được phát biểu, hãy biến đổi nó thành một bài toán đơn giản hơn có cùng câu trả lời.” Ví dụ, thuật toán Euclid có dạng này; nếu chúng ta không biết $\gcd$ của các số đầu vào, chúng ta biến đổi chúng thành các số nhỏ hơn có cùng $\gcd$. (Trên thực tế, một cách tiếp cận hơi tổng quát hơn có lẽ nằm bên dưới sự khám phá của hầu hết mọi thuật toán: “Nếu bạn không thể giải trực tiếp một bài toán, hãy biến đổi nó thành một hoặc nhiều bài toán đơn giản hơn, mà từ lời giải của chúng bạn có thể giải được bài toán ban đầu.”)

Trong trường hợp của chúng ta, một bài toán đơn giản hơn là một bài toán đòi hỏi ít sự tìm kiếm hơn bởi vì vế phải của (22) nhỏ hơn. Ý tưởng then chốt mà chúng ta sẽ sử dụng là có thể biến đổi một dạng toàn phương thành một dạng toàn phương khác tương đương về mọi phương diện

<!-- [Vol. 2 | Book Page 100 | PDF Page 112] -->

thực tế. Cho $j$ là một chỉ số dưới cố định bất kỳ, $1 \le j \le t$; cho $(q_1, \ldots, q_{j-1}, q_{j+1}, \ldots, q_t)$ là một dãy bất kỳ gồm $t - 1$ số nguyên; và xét phép biến đổi các vector sau đây:
$$\begin{aligned}
V'_i &= V_i - q_i V_j, & x'_i &= x_i - q_i x_j, & U'_i &= U_i, \qquad \text{với } i \ne j; \\
V'_j &= V_j, & x'_j &= x_j, & U'_j &= U_j + \sum_{i \ne j} q_i U_i.
\end{aligned} \tag{23}$$
Dễ thấy rằng các vector mới $U'_1, \ldots, U'_t$ xác định một dạng toàn phương $f'$ mà tại đó $f'(x'_1, \ldots, x'_t) = f(x_1, \ldots, x_t)$; hơn nữa điều kiện trực giao cơ bản (19) vẫn giữ nguyên hiệu lực, bởi vì dễ dàng kiểm tra được rằng $U'_i \cdot V'_j = \delta_{ij}$. Khi $(x_1, \ldots, x_t)$ chạy khắp tất cả các vector nguyên khác không, thì $(x'_1, \ldots, x'_t)$ cũng vậy; do đó dạng mới $f'$ có cùng giá trị cực tiểu như $f$.

Mục tiêu của chúng ta là sử dụng phép biến đổi (23), thay thế $U_i$ bằng $U'_i$ và $V_i$ bằng $V'_i$ với mọi $i$, nhằm làm cho vế phải của (22) trở nên nhỏ; và vế phải của (22) sẽ nhỏ khi cả $U_j \cdot U_j$ lẫn $V_k \cdot V_k$ đều nhỏ. Do đó, thật tự nhiên khi đặt ra hai câu hỏi sau đây về phép biến đổi (23):
- a) *Cách chọn nào của $q_i$ làm cho $V'_i \cdot V'_i$ nhỏ nhất có thể?*
- b) *Cách chọn nào của $q_1, \ldots, q_{j-1}, q_{j+1}, \ldots, q_t$ làm cho $U'_j \cdot U'_j$ nhỏ nhất có thể?*

Dễ nhất là giải các câu hỏi này trước tiên cho các giá trị *thực* của các $q_i$. Câu hỏi (a) khá đơn giản, bởi vì
$$\begin{aligned}
(V_i - q_i V_j) \cdot (V_i - q_i V_j) &= V_i \cdot V_i - 2 q_i V_i \cdot V_j + q_i^2 V_j \cdot V_j \\
&= (V_j \cdot V_j)\big(q_i - (V_i \cdot V_j / V_j \cdot V_j)\big)^2 + V_i \cdot V_i - (V_i \cdot V_j)^2 / V_j \cdot V_j,
\end{aligned}$$
và giá trị cực tiểu đạt được khi
$$q_i = V_i \cdot V_j \big/ V_j \cdot V_j. \tag{24}$$
Về mặt hình học, chúng ta đang hỏi cần phải trừ đi bội nào của $V_j$ khỏi $V_i$ để vector thu được $V'_i$ có độ dài cực tiểu, và câu trả lời là chọn $q_i$ sao cho $V'_i$ vuông góc với $V_j$ (nghĩa là làm cho $V'_i \cdot V_j = 0$); sơ đồ sau đây làm cho điều này trở nên hiển nhiên.

![Phương trình (25) Sơ đồ phép chiếu trực giao vector](../../assets/vol2/eq_03_3_4_25_vector_projection.png)
$$\tag{25}$$

Chuyển sang câu hỏi (b), chúng ta muốn chọn các $q_i$ sao cho $U_j + \sum_{i \ne j} q_i U_i$ có độ dài cực tiểu; về mặt hình học, chúng ta muốn bắt đầu với $U_j$ và cộng thêm một vector nào đó nằm trong siêu phẳng $(t - 1)$ chiều mà các điểm của nó là tổng của các bội của $\{U_i \mid i \ne j\}$. Một lần nữa, lời giải tốt nhất là chọn mọi thứ sao cho $U'_j$ vuông góc với siêu phẳng đó, làm cho $U'_j \cdot U_k = 0$ với mọi $k \ne j$:
$$U_j \cdot U_k + \sum_{i \ne j} q_i (U_i \cdot U_k) = 0, \qquad 1 \le k \le t, \quad k \ne j. \tag{26}$$

<!-- [Vol. 2 | Book Page 101 | PDF Page 113] -->

(Xem bài tập 12 để biết một phép chứng minh chặt chẽ rằng một lời giải cho câu hỏi (b) phải thỏa mãn $t - 1$ phương trình này.)

Bây giờ khi đã trả lời xong hai câu hỏi (a) và (b), chúng ta rơi vào một tình thế hơi khó xử; chúng ta nên chọn các $q_i$ theo (24), để các $V'_i \cdot V'_i$ được cực tiểu hóa, hay theo (26), để $U'_j \cdot U'_j$ được cực tiểu hóa? Một trong hai phương án này đều tạo ra sự cải thiện ở vế phải của (22), vì vậy không rõ ngay lập tức là cách chọn nào nên được ưu tiên. May mắn thay, có một câu trả lời rất đơn giản cho tình thế tiến thoái lưỡng nan này: Hai điều kiện (24) và (26) là hoàn toàn giống hệt nhau! (Xem bài tập 7.) Do đó hai câu hỏi (a) và (b) có cùng câu trả lời; chúng ta có một cục diện tuyệt vời trong đó chúng ta có thể làm giảm độ dài của cả các vector $U$ lẫn các vector $V$ một cách đồng thời. Thật vậy, chúng ta vừa mới tái khám phá *quá trình trực giao hóa Gram–Schmidt* [xem *Crelle* **94** (1883), 41–73].

Niềm vui của chúng ta phải được tiết chế lại trước nhận thức rằng chúng ta mới chỉ giải quyết hai câu hỏi (a) và (b) cho các giá trị *thực* của các $q_i$. Ứng dụng của chúng ta giới hạn chúng ta ở các giá trị nguyên, vì vậy chúng ta không thể làm cho $V'_i$ vuông góc hoàn toàn với $V_j$. Điều tốt nhất chúng ta có thể làm cho câu hỏi (a) là đặt $q_i$ bằng *số nguyên gần nhất* với $V_i \cdot V_j / V_j \cdot V_j$ (xem (25)). Hóa ra đây *không* phải lúc nào cũng là lời giải tốt nhất cho câu hỏi (b); trên thực tế đôi khi $U'_j$ có thể dài hơn $U_j$. Tuy nhiên, cận (21) không bao giờ bị tăng lên, bởi vì chúng ta có thể ghi nhớ giá trị nhỏ nhất của $f(y_1, \ldots, y_t)$ tìm được cho đến lúc đó. Như vậy một cách chọn $q_i$ chỉ dựa trên câu hỏi (a) là hoàn toàn thỏa đáng.

Nếu chúng ta áp dụng phép biến đổi (23) lặp đi lặp lại theo cách sao cho không có vector nào trong số các vector $V_i$ trở nên dài hơn và ít nhất một vector trở nên ngắn hơn, chúng ta sẽ không bao giờ rơi vào một vòng lặp vô hạn; nghĩa là, chúng ta sẽ không bao giờ xét lại cùng dạng toàn phương đó một lần nữa sau một chuỗi các phép biến đổi không tầm thường thuộc loại này. Nhưng rốt cuộc chúng ta sẽ bị mắc kẹt, theo nghĩa là không có phép biến đổi nào trong các phép biến đổi (23) với $1 \le j \le t$ có thể làm ngắn thêm bất kỳ vector nào trong $V_1, \ldots, V_t$. Tại thời điểm đó chúng ta có thể quay về với phép tìm kiếm vét cạn, sử dụng các cận của Bổ đề A, vốn lúc này sẽ khá nhỏ trong hầu hết các trường hợp. Đôi khi các cận (21) này sẽ kém, và một loại biến đổi khác thường sẽ giúp thuật toán thoát khỏi chỗ tắc nghẽn và làm giảm các cận (xem bài tập 18). Tuy nhiên, một mình phép biến đổi (23) đã tỏ ra hoàn toàn đủ cho kiểm định phổ; trên thực tế, nó đã tỏ ra mạnh mẽ một cách đáng kinh ngạc khi các phép tính được sắp xếp như trong thuật toán được thảo luận dưới đây.

**\*D. Cách thức thực hiện kiểm định phổ (How to perform the spectral test).** Bây giờ đây là một thủ tục tính toán hiệu quả suy ra từ những cân nhắc của chúng ta. R. W. Gosper và U. Dieter đã nhận xét rằng có thể sử dụng kết quả của các số chiều thấp hơn để làm cho kiểm định phổ nhanh hơn đáng kể ở các số chiều cao hơn. Sự tinh chỉnh này đã được đưa vào thuật toán sau đây, cùng với sự đơn giản hóa quan trọng của Gauss cho trường hợp hai chiều (bài tập 5).

**Thuật toán S** (*Kiểm định phổ — The spectral test*). Thuật toán này xác định giá trị của
$$\nu_t = \min\left\{\, \sqrt{x_1^2 + \cdots + x_t^2} \;\middle|\; x_1 + a x_2 + \cdots + a^{t-1} x_t \equiv 0 \ (\text{modulo } m) \,\right\} \tag{27}$$
với $2 \le t \le T$, khi cho trước $a$, $m$, và $T$, trong đó $0 < a < m$ và $a$ nguyên tố cùng nhau với $m$. (Giá trị cực tiểu được lấy trên tất cả các vector nguyên khác không $(x_1, \ldots, x_t)$, và con

<!-- [Vol. 2 | Book Page 102 | PDF Page 114] -->

số $\nu_t$ đo độ chính xác $t$ chiều của các bộ sinh số ngẫu nhiên, như đã thảo luận trong chính văn ở trên.) Mọi phép tính số học bên trong thuật toán này đều được thực hiện trên các số nguyên có độ lớn hiếm khi, nếu có bao giờ, vượt quá $m^2$, ngoại trừ ở bước S7; trên thực tế, hầu như tất cả các biến nguyên sẽ nhỏ hơn $m$ về giá trị tuyệt đối trong suốt quá trình tính toán.

Khi $\nu_t$ đang được tính cho $t \ge 3$, thuật toán làm việc với hai ma trận $t \times t$ là $U$ và $V$, có các vector hàng được ký hiệu bởi $U_i = (u_{i1}, \ldots, u_{it})$ và $V_i = (v_{i1}, \ldots, v_{it})$ với $1 \le i \le t$. Các vector này thỏa mãn các điều kiện
$$\begin{aligned}
u_{i1} + a u_{i2} + \cdots + a^{t-1} u_{it} &\equiv 0 \ (\text{modulo } m), \qquad 1 \le i \le t; \tag{28} \\
U_i \cdot V_j &= m \delta_{ij}, \qquad 1 \le i, j \le t. \tag{29}
\end{aligned}$$
(Như vậy các vector $V_j$ trong cuộc thảo luận trước của chúng ta đã được nhân với $m$, nhằm đảm bảo rằng các thành phần của chúng là các số nguyên.) Có ba vector phụ trợ khác, $X = (x_1, \ldots, x_t)$, $Y = (y_1, \ldots, y_t)$, và $Z = (z_1, \ldots, z_t)$. Trong suốt toàn bộ thuật toán, $r$ sẽ ký hiệu $a^{t-1} \bmod m$ và $s$ sẽ ký hiệu cận trên nhỏ nhất cho $\nu_t^2$ đã được khám phá cho đến thời điểm đó.

- **S1.** [Khởi tạo.] Đặt $t \leftarrow 2$, $h \leftarrow a$, $h' \leftarrow m$, $p \leftarrow 1$, $p' \leftarrow 0$, $r \leftarrow a$, $s \leftarrow 1 + a^2$. (Các bước đầu tiên của thuật toán này xử lý trường hợp $t = 2$ bằng một phương pháp đặc biệt, rất giống với thuật toán Euclid; chúng ta sẽ có
$$h - ap \equiv h' - ap' \equiv 0 \ (\text{modulo } m) \qquad\text{và}\qquad hp' - h'p = \pm m \tag{30}$$
trong suốt pha này của phép tính.)
- **S2.** [Bước Euclid.] Đặt $q \leftarrow \lfloor h'/h \rfloor$, $u \leftarrow h' - qh$, $v \leftarrow p' - qp$. Nếu $u^2 + v^2 < s$, đặt $s \leftarrow u^2 + v^2$, $h' \leftarrow h$, $h \leftarrow u$, $p' \leftarrow p$, $p \leftarrow v$, và lặp lại bước S2.
- **S3.** [Tính $\nu_2$.] Đặt $u \leftarrow u - h$, $v \leftarrow v - p$; và nếu $u^2 + v^2 < s$, đặt $s \leftarrow u^2 + v^2$, $h' \leftarrow u$, $p' \leftarrow v$. Sau đó xuất ra $\sqrt{s} = \nu_2$. (Tính hợp lệ của phép tính này cho trường hợp hai chiều được chứng minh trong bài tập 5. Bây giờ chúng ta sẽ thiết lập các ma trận $U$ và $V$ thỏa mãn (28) và (29), để chuẩn bị cho các phép tính ở những số chiều cao hơn.) Đặt
$$U \leftarrow \begin{pmatrix} -h & p \\ -h' & p' \end{pmatrix}, \qquad V \leftarrow \pm \begin{pmatrix} p' & h' \\ -p & -h \end{pmatrix},$$
trong đó dấu $-$ được chọn cho $V$ khi và chỉ khi $p' > 0$.
- **S4.** [Tăng $t$.] Nếu $t = T$, thuật toán kết thúc. (Ngược lại chúng ta muốn tăng $t$ thêm $1$. Tại thời điểm này $U$ và $V$ là các ma trận $t \times t$ thỏa mãn (28) và (29), và chúng ta phải mở rộng chúng bằng cách thêm vào một hàng mới và một cột mới thích hợp.) Đặt $t \leftarrow t + 1$ và $r \leftarrow (ar) \bmod m$. Đặt $U_t$ thành hàng mới $(-r, 0, 0, \ldots, 0, 1)$ gồm $t$ phần tử, và đặt $u_{it} \leftarrow 0$ với $1 \le i < t$. Đặt $V_t$ thành hàng mới $(0, 0, 0, \ldots, 0, m)$. Cuối cùng, với $1 \le i < t$, đặt $q \leftarrow \text{round}(v_{i1} r / m)$, $v_{it} \leftarrow v_{i1} r - qm$, và $U_t \leftarrow U_t + q U_i$. (Ở đây “$\text{round}(x)$” ký hiệu số nguyên gần nhất với $x$, chẳng hạn $\lfloor x + 1/2 \rfloor$. Về cơ bản chúng ta đang đặt $v_{it} \leftarrow v_{i1} r$ và áp dụng ngay lập tức phép biến đổi (23) với $j = t$, bởi vì các số $|v_{i1} r|$ quá lớn nên chúng cần được rút gọn ngay tức khắc.) Cuối cùng đặt $s \leftarrow \min(s, U_t \cdot U_t)$, $k \leftarrow t$, và $j \leftarrow 1$. (Trong các bước tiếp theo, $j$ ký hiệu

<!-- [Vol. 2 | Book Page 103 | PDF Page 115] -->

chỉ số hàng hiện tại cho phép biến đổi (23), và $k$ ký hiệu chỉ số cuối cùng như vậy mà tại đó phép biến đổi đã làm ngắn đi ít nhất một trong các $V_i$.)
- **S5.** [Biến đổi.] Với $1 \le i \le t$, thực hiện các thao tác sau đây: Nếu $i \ne j$ và $2|V_i \cdot V_j| > V_j \cdot V_j$, đặt $q \leftarrow \text{round}(V_i \cdot V_j / V_j \cdot V_j)$, $V_i \leftarrow V_i - q V_j$, $U_j \leftarrow U_j + q U_i$, $s \leftarrow \min(s, U_j \cdot U_j)$, và $k \leftarrow j$. (Chúng ta bỏ qua phép biến đổi khi $2|V_i \cdot V_j|$ đúng bằng $V_j \cdot V_j$; bài tập 19 chỉ ra rằng biện pháp phòng ngừa này giữ cho thuật toán không bị lặp vô tận.)
- **S6.** [Tăng $j$.] Nếu $j = t$, đặt $j \leftarrow 1$; ngược lại đặt $j \leftarrow j + 1$. Bây giờ nếu $j \ne k$, quay lại bước S5. (Nếu $j = k$, chúng ta đã đi qua $t - 1$ chu trình liên tiếp không có phép biến đổi nào, vì vậy quá trình biến đổi đã bị mắc kẹt.)
- **S7.** [Chuẩn bị tìm kiếm.] (Bây giờ giá trị cực tiểu tuyệt đối sẽ được xác định, sử dụng một phép tìm kiếm vét cạn trên tất cả các $(x_1, \ldots, x_t)$ thỏa mãn điều kiện (21) của Bổ đề A.) Đặt $X \leftarrow Y \leftarrow (0, \ldots, 0)$, đặt $k \leftarrow t$, và đặt
$$z_j \leftarrow \left\lfloor \sqrt{\lfloor (V_j \cdot V_j) s / m^2 \rfloor} \right\rfloor, \qquad \text{với } 1 \le j \le t. \tag{31}$$
(Chúng ta sẽ khảo sát tất cả các $X = (x_1, \ldots, x_t)$ với $|x_j| \le z_j$ cho $1 \le j \le t$. Trong hàng trăm lần áp dụng thuật toán này, chưa có $z_j$ nào từng hóa ra lớn hơn $1$; nhưng các giá trị $z$ lớn hơn có lẽ vẫn có thể xảy ra trong những trường hợp kỳ dị, đặc biệt là ở các số chiều cao hơn. Trong suốt quá trình tìm kiếm vét cạn, vector $Y$ sẽ luôn luôn bằng $x_1 U_1 + \cdots + x_t U_t$, sao cho $f(x_1, \ldots, x_t) = Y \cdot Y$. Bởi vì $f(-x_1, \ldots, -x_t) = f(x_1, \ldots, x_t)$, chúng ta sẽ chỉ khảo sát các vector có thành phần khác không đầu tiên là dương. Phương pháp này về cơ bản là phép đếm từng bước một, coi $(x_1, \ldots, x_t)$ như các chữ số trong một hệ đếm cân bằng với các cơ số hỗn hợp $(2z_1 + 1, \ldots, 2z_t + 1)$; xem Mục 4.1.)
- **S8.** [Tăng $x_k$.] Nếu $x_k = z_k$, chuyển sang S10. Ngược lại tăng $x_k$ thêm $1$ và đặt $Y \leftarrow Y + U_k$.
- **S9.** [Tăng $k$.] Đặt $k \leftarrow k + 1$. Sau đó nếu $k \le t$, đặt $x_k \leftarrow -z_k$, $Y \leftarrow Y - 2z_k U_k$, và lặp lại bước S9. Nhưng nếu $k > t$, đặt $s \leftarrow \min(s, Y \cdot Y)$.
- **S10.** [Giảm $k$.] Đặt $k \leftarrow k - 1$. Nếu $k \ge 1$, quay lại S8. Ngược lại xuất ra $\nu_t = \sqrt{s}$ (việc tìm kiếm vét cạn đã hoàn tất) và quay lại S4. $\blacksquare$

Trong thực tế Thuật toán S được áp dụng cho $T = 5$ hoặc $6$, chẳng hạn; nó thường hoạt động khá tốt khi $T = 7$ hoặc $8$, nhưng nó có thể chậm khủng khiếp khi $T \ge 9$ bởi vì phép tìm kiếm vét cạn có xu hướng làm cho thời gian chạy tăng theo hàm $3^T$. (Nếu giá trị cực tiểu $\nu_t$ đạt được tại nhiều điểm khác nhau, phép tìm kiếm vét cạn sẽ chạm tới tất cả các điểm đó; do đó chúng ta thường thấy rằng mọi $z_k = 1$ đối với $t$ lớn. Như đã nhận xét ở trên, các giá trị của $\nu_t$ nhìn chung không có ý nghĩa thực tế khi $t$ lớn.)

Một ví dụ sẽ giúp làm rõ Thuật toán S. Hãy xét dãy đồng dư tuyến tính được xác định bởi
$$m = 10^{10}, \qquad a = 3141592621, \qquad c = 1, \qquad X_0 = 0. \tag{32}$$
Sáu chu trình của thuật toán Euclid trong các bước S2 và S3 là đủ để chứng minh rằng giá trị khác không cực tiểu của $x_1^2 + x_2^2$ với
$$x_1 + 3141592621 x_2 \equiv 0 \ (\text{modulo } 10^{10})$$

<!-- [Vol. 2 | Book Page 104 | PDF Page 116] -->

xảy ra tại $x_1 = 67654$, $x_2 = 226$; do đó độ chính xác hai chiều của bộ sinh này là
$$\nu_2 = \sqrt{67654^2 + 226^2} \approx 67654.37748.$$
Chuyển sang ba chiều, chúng ta tìm kiếm giá trị khác không cực tiểu của $x_1^2 + x_2^2 + x_3^2$ sao cho
$$x_1 + 3141592621 x_2 + 3141592621^2 x_3 \equiv 0 \ (\text{modulo } 10^{10}). \tag{33}$$
Bước S4 thiết lập các ma trận
$$U = \begin{pmatrix} -67654 & -226 & 0 \\ -44190611 & \phantom{-}191 & 0 \\ \phantom{-}5793866 & \phantom{-0}33 & 1 \end{pmatrix}, \quad V = \begin{pmatrix} -191 & -44190611 & 2564918569 \\ -226 & \phantom{-000}67654 & 1307181134 \\ \phantom{-00}0 & \phantom{-0000000}0 & 10000000000 \end{pmatrix}.$$
Bước lặp đầu tiên của bước S5, với $q = 1$ cho $i = 2$ và $q = 4$ cho $i = 3$, biến đổi chúng thành
$$U = \begin{pmatrix} -21082801 & \phantom{0}97 & 4 \\ -44190611 & 191 & 0 \\ \phantom{-0}5793866 & \phantom{0}33 & 1 \end{pmatrix}, \quad V = \begin{pmatrix} -191 & -44190611 & \phantom{-}2564918569 \\ \phantom{0}{-35} & \phantom{-}44258265 & -1257737435 \\ \phantom{-}764 & 176762444 & -259674276 \end{pmatrix}.$$
(Hàng thứ nhất $U_1$ thực ra đã trở nên dài hơn trong phép biến đổi này, mặc dù rốt cuộc các hàng của $U$ sẽ trở nên ngắn hơn.)

Mười bốn bước lặp tiếp theo của bước S5 có $(j, q_1, q_2, q_3) = (2, -2, *, 0)$, $(3, 0, 3, *)$, $(1, *, -10, -1)$, $(2, -1, *, -6)$, $(3, -1, 0, *)$, $(1, *, 0, 2)$, $(2, 0, *, -1)$, $(3, 3, 4, *)$, $(1, *, 0, 0)$, $(2, -5, *, 0)$, $(3, 1, 0, *)$, $(1, *, -3, -1)$, $(2, 0, *, 0)$, $(3, 0, 0, *)$. Lúc này quá trình biến đổi bị mắc kẹt, nhưng các hàng của hai ma trận đã trở nên ngắn hơn đáng kể:
$$U = \begin{pmatrix} -1479 & \phantom{-}616 & -2777 \\ -3022 & \phantom{-}104 & \phantom{-0}918 \\ \phantom{0}{-227} & -983 & \phantom{0}{-130} \end{pmatrix}, \quad V = \begin{pmatrix} \phantom{0}{-888874} & \phantom{-0}601246 & -2994234 \\ -2809871 & \phantom{-0}438109 & \phantom{-}1593689 \\ \phantom{0}{-854296} & -9749816 & -1707736 \end{pmatrix}. \tag{34}$$
Các giới hạn tìm kiếm $(z_1, z_2, z_3)$ ở bước S7 hóa ra là $(0, 0, 1)$, vì vậy $U_3$ là nghiệm ngắn nhất của (33); ta có
$$\nu_3 = \sqrt{227^2 + 983^2 + 130^2} \approx 1017.21089.$$
Chỉ cần một vài bước lặp để tìm ra giá trị này, mặc dù điều kiện (33) thoạt nhìn trông khá đáng gờm. Phép tính của chúng ta đã chứng minh rằng tất cả các điểm $(U_n, U_{n+1}, U_{n+2})$ được tạo ra bởi bộ sinh số ngẫu nhiên (32) đều nằm trên một họ các mặt phẳng song song cách nhau khoảng $0.001$ đơn vị, nhưng không nằm trên bất kỳ họ mặt phẳng nào cách nhau nhiều hơn $0.001$ đơn vị.

Phép tìm kiếm vét cạn trong các bước S8–S10 hiếm khi làm giảm giá trị của $s$. Một trường hợp như vậy, được R. Carling và K. Levine tìm ra vào năm 1982, xảy ra khi $a = 464680339$, $m = 2^{29}$, và $t = 5$; một trường hợp khác đã nảy sinh khi tác giả tính $\nu_6^2$ cho dòng 21 của Bảng 1, ở phần sau của mục này.

**E. Xếp hạng cho các bộ sinh khác nhau (Ratings for various generators).** Cho đến nay chúng ta chưa thực sự đưa ra một tiêu chuẩn cho biết liệu một bộ sinh số ngẫu nhiên cụ thể có vượt qua hay trượt kiểm định phổ hay không. Trên thực tế, sự thành công về mặt phổ phụ thuộc vào ứng dụng, bởi vì một số ứng dụng đòi hỏi độ phân giải cao hơn những ứng dụng khác. Dường như là

<!-- [Vol. 2 | Book Page 105 | PDF Page 117] -->

$\nu_t \ge 2^{30/t}$ với $2 \le t \le 6$ sẽ là hoàn toàn thỏa đáng cho hầu hết các mục đích (mặc dù tác giả phải thú nhận rằng việc chọn tiêu chuẩn này một phần là bởi vì $30$ chia hết một cách thuận tiện cho $2, 3, 5,$ và $6$).

Đối với một số mục đích, chúng ta muốn có một tiêu chuẩn tương đối độc lập với $m$, để chúng ta có thể nói rằng một thừa số nhân cụ thể là tốt hay xấu so với tập hợp của tất cả các thừa số nhân khác ứng với giá trị $m$ cho trước, mà không cần khảo sát bất kỳ thừa số nhân nào khác. Một chỉ số chất lượng (figure of merit) hợp lý để đánh giá độ tốt của một thừa số nhân cụ thể dường như là thể tích của hình elipsoid trong không gian $t$ chiều được xác định bởi hệ thức
$$(x_1 m - x_2 a - \cdots - x_t a^{t-1})^2 + x_2^2 + \cdots + x_t^2 \le \nu_t^2,$$
bởi vì thể tích này có xu hướng chỉ ra khả năng cao hay thấp để các điểm *nguyên* khác không $(x_1, \ldots, x_t)$ — tương ứng với các nghiệm của (15) — nằm trong hình elipsoid đó. Do đó chúng ta đề xuất tính thể tích này, cụ thể là
$$\mu_t = \frac{\pi^{t/2} \nu_t^t}{(t/2)!\, m}, \tag{35}$$
như một chỉ báo về tính hiệu quả của thừa số nhân $a$ đối với giá trị $m$ cho trước. Trong công thức này,
$$\left(\frac{t}{2}\right)! = \left(\frac{t}{2}\right)\left(\frac{t}{2} - 1\right)\ldots\left(\frac{1}{2}\right)\sqrt{\pi}, \qquad \text{với } t \text{ lẻ}. \tag{36}$$
Như vậy, trong sáu chiều hoặc ít hơn, chỉ số chất lượng được tính như sau:
$$\begin{gathered}
\mu_2 = \pi \nu_2^2 / m, \qquad \mu_3 = \tfrac{4}{3} \pi \nu_3^3 / m, \qquad \mu_4 = \tfrac{1}{2} \pi^2 \nu_4^4 / m, \\
\mu_5 = \tfrac{8}{15} \pi^2 \nu_5^5 / m, \qquad \mu_6 = \tfrac{1}{6} \pi^3 \nu_6^6 / m.
\end{gathered}$$
Chúng ta có thể nói rằng thừa số nhân $a$ vượt qua kiểm định phổ nếu $\mu_t$ từ $0.1$ trở lên với $2 \le t \le 6$, và nó “vượt qua một cách xuất sắc” (passes with flying colors) nếu $\mu_t \ge 1$ với tất cả các giá trị $t$ này. Một giá trị thấp của $\mu_t$ có nghĩa là có lẽ chúng ta đã chọn phải một thừa số nhân rất không may mắn, bởi vì rất ít mạng có các điểm nguyên nằm gần gốc tọa độ đến thế. Ngược lại, một giá trị cao của $\mu_t$ có nghĩa là chúng ta đã tìm thấy một thừa số nhân tốt một cách khác thường cho giá trị $m$ đã cho; nhưng điều đó không có nghĩa là các số ngẫu nhiên nhất thiết phải rất tốt, bởi vì $m$ có thể quá nhỏ. Chỉ có các giá trị $\nu_t$ mới thực sự chỉ ra mức độ ngẫu nhiên.

Bảng 1 cho thấy những loại giá trị nào xuất hiện trong các dãy điển hình. Mỗi dòng của bảng xét một bộ sinh cụ thể, và liệt kê $\nu_t^2$, $\mu_t$, cùng “số bit chính xác” $\lg \nu_t$. Các dòng từ 1 đến 4 hiển thị những bộ sinh vốn là chủ đề của Hình 2 và Hình 5 trong Mục 3.3.1. Các bộ sinh ở dòng 1 và 2 chịu cảnh có thừa số nhân quá nhỏ; một sơ đồ giống như Hình 8 sẽ có $a$ “vạch sọc” gần như thẳng đứng khi $a$ nhỏ. Bộ sinh tồi tệ ở dòng 3 có $\mu_2$ tốt nhưng $\mu_3$ và $\mu_4$ lại rất kém; giống như hầu hết các bộ sinh có tiềm lực $2$, nó có $\nu_3 = \sqrt{6}$ và $\nu_4 = 2$ (xem bài tập 3). Dòng 4 cho thấy một thừa số nhân “ngẫu nhiên”; bộ sinh này đã vượt qua một cách thỏa đáng vô số kiểm định thực nghiệm về tính ngẫu nhiên, nhưng nó không có các giá trị đặc biệt cao của $\mu_2, \ldots, \mu_6$. Trên thực tế, giá trị của $\mu_5$ bị trượt theo tiêu chuẩn của chúng ta.

Dòng 5 cho thấy bộ sinh của Hình 8. Nó vượt qua kiểm định phổ một cách cực kỳ xuất sắc khi xét từ $\mu_2$ đến $\mu_6$, nhưng tất nhiên $m$ nhỏ đến mức các con số khó lòng có thể được gọi là ngẫu nhiên; các giá trị $\nu_t$ là cực kỳ thấp.

<!-- [Vol. 2 | Book Page 106 | PDF Page 118] -->

**Bảng 1**
MỘT SỐ KẾT QUẢ MẪU CỦA KIỂM ĐỊNH PHỔ

| Dòng | $a$ | $m$ | $\nu_2^2$ | $\nu_3^2$ | $\nu_4^2$ | $\nu_5^2$ | $\nu_6^2$ |
|---:|:---:|:---:|---:|---:|---:|---:|---:|
| 1 | $23$ | $10^8 + 1$ | $530$ | $530$ | $530$ | $530$ | $447$ |
| 2 | $2^7 + 1$ | $2^{35}$ | $16642$ | $16642$ | $16642$ | $15602$ | $252$ |
| 3 | $2^{18} + 1$ | $2^{35}$ | $34359738368$ | $6$ | $4$ | $4$ | $4$ |
| 4 | $3141592653$ | $2^{35}$ | $2997222016$ | $1026050$ | $27822$ | $1118$ | $1118$ |
| 5 | $137$ | $256$ | $274$ | $30$ | $14$ | $6$ | $4$ |
| 6 | $3141592621$ | $10^{10}$ | $4577114792$ | $1034718$ | $62454$ | $1776$ | $542$ |
| 7 | $3141592221$ | $10^{10}$ | $4293881050$ | $276266$ | $97450$ | $3366$ | $2382$ |
| 8 | $4219755981$ | $10^{10}$ | $10721093248$ | $2595578$ | $49362$ | $5868$ | $820$ |
| 9 | $4160984121$ | $10^{10}$ | $9183801602$ | $4615650$ | $16686$ | $6840$ | $1344$ |
| 10 | $2^{24} + 2^{13} + 5$ | $2^{35}$ | $8364058$ | $8364058$ | $21476$ | $16712$ | $1496$ |
| 11 | $5^{13}$ | $2^{35}$ | $33161885770$ | $2925242$ | $113374$ | $13070$ | $2256$ |
| 12 | $2^{16} + 3$ | $2^{29}$ | $536936458$ | $118$ | $116$ | $116$ | $116$ |
| 13 | $1812433253$ | $2^{32}$ | $4326934538$ | $1462856$ | $15082$ | $4866$ | $906$ |
| 14 | $1566083941$ | $2^{32}$ | $4659748970$ | $2079590$ | $44902$ | $4652$ | $662$ |
| 15 | $69069$ | $2^{32}$ | $4243209856$ | $2072544$ | $52804$ | $6990$ | $242$ |
| 16 | $1664525$ | $2^{32}$ | $4938916874$ | $2322494$ | $63712$ | $4092$ | $1038$ |
| 17 | $314159269$ | $2^{31} - 1$ | $1432232969$ | $899290$ | $36985$ | $3427$ | $1144$ |
| 18 | $62089911$ | $2^{31} - 1$ | $1977289717$ | $1662317$ | $48191$ | $6101$ | $1462$ |
| 19 | $16807$ | $2^{31} - 1$ | $282475250$ | $408197$ | $21682$ | $4439$ | $895$ |
| 20 | $48271$ | $2^{31} - 1$ | $1990735345$ | $1433881$ | $47418$ | $4404$ | $1402$ |
| 21 | $40692$ | $2^{31} - 249$ | $1655838865$ | $1403422$ | $42475$ | $6507$ | $1438$ |
| 22 | $44485709377909$ | $2^{46}$ | $5.6 \times 10^{13}$ | $1180915002$ | $1882426$ | $279928$ | $26230$ |
| 23 | $31167285$ | $2^{48}$ | $3.2 \times 10^{14}$ | $4111841446$ | $17341510$ | $306326$ | $59278$ |
| 24 | xem (38) | | $2.4 \times 10^{18}$ | $4.7 \times 10^{11}$ | $1.9 \times 10^9$ | $3194548$ | $1611610$ |
| 25 | xem (39) | | $(2^{31} - 1)^2$ | $1.4 \times 10^{12}$ | $643578623$ | $12930027$ | $837632$ |
| 26 | xem chính văn | $2^{64}$ | $8.8 \times 10^{18}$ | $6.4 \times 10^{12}$ | $4.1 \times 10^9$ | $45662836$ | $1846368$ |
| 27 | xem chính văn | $\approx 2^{78}$ | $2^{62} + 1$ | $4281084902$ | $2.2 \times 10^9$ | $1.8 \times 10^9$ | $1862407$ |
| 28 | $2^{-24 \cdot 389}$ | $\approx 2^{576}$ | $1.8 \times 10^{173}$ | $3.5 \times 10^{115}$ | $4.4 \times 10^{86}$ | $2 \times 10^{69}$ | $5 \times 10^{57}$ |
| 29 | $(2^{32} - 5)^{-400}$ | $\approx 2^{1376}$ | $1.6 \times 10^{414}$ | $8.6 \times 10^{275}$ | $1 \times 10^{207}$ | $2 \times 10^{165}$ | $8 \times 10^{137}$ |

Dòng 6 là bộ sinh đã được thảo luận trong (32) ở trên. Dòng 7 là một ví dụ tương tự, có một giá trị thấp bất thường của $\mu_3$. Dòng 8 cho thấy một thừa số nhân không ngẫu nhiên cho cùng modulo $m$; tất cả các thương bộ phận của nó đều là $1$, $2$, hoặc $3$. Những thừa số nhân như vậy đã được I. Borosh và H. Niederreiter gợi ý bởi vì các tổng Dedekind có khả năng sẽ đặc biệt nhỏ và bởi vì chúng tạo ra các kết quả tốt nhất trong kiểm định nối tiếp hai chiều (xem Mục 3.3.3 và bài tập 30). Ví dụ cụ thể ở dòng 8 chỉ có duy nhất một số ‘$3$’ làm thương bộ phận; không có thừa số nhân nào đồng dư với $1$ modulo $20$ mà các thương bộ phận của nó đối với $10^{10}$ chỉ gồm toàn các số $1$ và $2$. Bộ sinh ở dòng 9 cho thấy một thừa số nhân khác được chọn có chủ đích trước, tuân theo một gợi ý của A. G. Waterman vốn đảm bảo một giá trị khá cao của $\mu_2$ (xem bài tập 11). Dòng 10 rất thú vị bởi vì nó có $\mu_3$ cao bất chấp $\mu_2$ rất thấp (xem bài tập 8).

Dòng 11 của Bảng 1 là một lời nhắc nhớ về những ngày xưa tươi đẹp — nó đã từng có thời được sử dụng rộng rãi, theo một gợi ý của O. Taussky vào đầu những năm 1950. Nhưng những chiếc máy tính mà đối với chúng $2^{35}$ là một modulo thích hợp đã bắt đầu phai nhạt tầm quan trọng trong

<!-- [Vol. 2 | Book Page 107 | PDF Page 119] -->

$$\big(\epsilon = \tfrac{1}{10}\big)$$

| $\lg \nu_2$ | $\lg \nu_3$ | $\lg \nu_4$ | $\lg \nu_5$ | $\lg \nu_6$ | $\mu_2$ | $\mu_3$ | $\mu_4$ | $\mu_5$ | $\mu_6$ | Dòng |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $4.5$ | $4.5$ | $4.5$ | $4.5$ | $4.4$ | $2\epsilon^5$ | $5\epsilon^4$ | $0.01$ | $0.34$ | $4.62$ | 1 |
| $7.0$ | $7.0$ | $7.0$ | $7.0$ | $4.0$ | $2\epsilon^6$ | $3\epsilon^4$ | $0.04$ | $4.66$ | $2\epsilon^3$ | 2 |
| $17.5$ | $1.3$ | $1.0$ | $1.0$ | $1.0$ | $3.14$ | $2\epsilon^9$ | $2\epsilon^9$ | $5\epsilon^9$ | $\epsilon^8$ | 3 |
| $15.7$ | $10.0$ | $7.4$ | $5.1$ | $5.1$ | $0.27$ | $0.13$ | $0.11$ | $0.01$ | $0.21$ | 4 |
| $4.0$ | $2.5$ | $1.9$ | $1.3$ | $1.0$ | $3.36$ | $2.69$ | $3.78$ | $1.81$ | $1.29$ | 5 |
| $16.0$ | $10.0$ | $8.0$ | $5.4$ | $4.5$ | $1.44$ | $0.44$ | $1.92$ | $0.07$ | $0.08$ | 6 |
| $16.0$ | $9.0$ | $8.3$ | $5.9$ | $5.6$ | $1.35$ | $0.06$ | $4.69$ | $0.35$ | $6.98$ | 7 |
| $16.7$ | $10.7$ | $7.8$ | $6.3$ | $4.8$ | $3.37$ | $1.75$ | $1.20$ | $1.39$ | $0.28$ | 8 |
| $16.5$ | $11.1$ | $7.0$ | $6.4$ | $5.2$ | $2.89$ | $4.15$ | $0.14$ | $2.04$ | $1.25$ | 9 |
| $11.5$ | $11.5$ | $7.2$ | $7.0$ | $5.3$ | $8\epsilon^4$ | $2.95$ | $0.07$ | $5.53$ | $0.50$ | 10 |
| $17.5$ | $10.7$ | $8.4$ | $6.8$ | $5.6$ | $3.03$ | $0.61$ | $1.85$ | $2.99$ | $1.73$ | 11 |
| $14.5$ | $3.4$ | $3.4$ | $3.4$ | $3.4$ | $3.14$ | $\epsilon^5$ | $\epsilon^4$ | $\epsilon^3$ | $0.02$ | 12 |
| $16.0$ | $10.2$ | $6.9$ | $6.1$ | $4.9$ | $3.16$ | $1.73$ | $0.26$ | $2.02$ | $0.89$ | 13 |
| $16.1$ | $10.5$ | $7.7$ | $6.1$ | $4.7$ | $3.41$ | $2.92$ | $2.32$ | $1.81$ | $0.35$ | 14 |
| $16.0$ | $10.5$ | $7.8$ | $6.4$ | $4.0$ | $3.10$ | $2.91$ | $3.20$ | $5.01$ | $0.02$ | 15 |
| $16.1$ | $10.6$ | $8.0$ | $6.0$ | $5.0$ | $3.61$ | $3.45$ | $4.66$ | $1.31$ | $1.35$ | 16 |
| $15.2$ | $9.9$ | $7.6$ | $5.9$ | $5.1$ | $2.10$ | $1.66$ | $3.14$ | $1.69$ | $3.60$ | 17 |
| $15.4$ | $10.3$ | $7.8$ | $6.3$ | $5.3$ | $2.89$ | $4.18$ | $5.34$ | $7.13$ | $7.52$ | 18 |
| $14.0$ | $9.3$ | $7.2$ | $6.1$ | $4.9$ | $0.41$ | $0.51$ | $1.08$ | $3.22$ | $1.73$ | 19 |
| $15.4$ | $10.2$ | $7.8$ | $6.1$ | $5.2$ | $2.91$ | $3.35$ | $5.17$ | $3.15$ | $6.63$ | 20 |
| $15.3$ | $10.2$ | $7.7$ | $6.3$ | $5.2$ | $2.42$ | $3.24$ | $4.15$ | $8.37$ | $7.16$ | 21 |
| $22.8$ | $15.1$ | $10.4$ | $9.0$ | $7.3$ | $2.48$ | $2.42$ | $0.25$ | $3.10$ | $1.33$ | 22 |
| $24.1$ | $16.0$ | $12.0$ | $9.1$ | $7.9$ | $3.60$ | $3.92$ | $5.27$ | $0.97$ | $3.82$ | 23 |
| $30.5$ | $19.4$ | $15.4$ | $10.8$ | $10.3$ | $1.65$ | $0.29$ | $3.88$ | $0.02$ | $4.69$ | 24 |
| $31.0$ | $20.2$ | $15.6$ | $11.8$ | $9.8$ | $3.14$ | $1.49$ | $0.44$ | $0.69$ | $0.66$ | 25 |
| $31.5$ | $21.3$ | $16.0$ | $12.7$ | $10.4$ | $1.50$ | $3.68$ | $4.52$ | $4.02$ | $1.76$ | 26 |
| $31.0$ | $16.0$ | $15.5$ | $15.4$ | $10.4$ | $5\epsilon^5$ | $4\epsilon^9$ | $8\epsilon^5$ | $2.56$ | $\epsilon^4$ | 27 |
| $288.$ | $192.$ | $144.$ | $115.$ | $95.9$ | $2.27$ | $3.46$ | $3.92$ | $2.49$ | $2.98$ | 28 |
| $688.$ | $458.$ | $344.$ | $275.$ | $229.$ | $3.10$ | $2.04$ | $2.85$ | $1.15$ | $1.33$ | 29 |
| \multicolumn{5}{r}{\text{các cận trên từ (40):}} | $3.63$ | $5.92$ | $9.87$ | $14.89$ | $23.87$ | |

cuối những năm 60, và chúng biến mất gần như hoàn toàn vào những năm 80, khi các máy tính với số học 32-bit bắt đầu sinh sôi nảy nở. Sự thay đổi sang một kích thước từ máy tương đối nhỏ này đòi hỏi sự cẩn trọng lớn hơn tương ứng. Than ôi, dòng 12 lại chính là bộ sinh thực sự được sử dụng trên những cỗ máy như vậy tại hầu hết các trung tâm tính toán khoa học trên thế giới trong hơn một thập kỷ; chỉ riêng cái tên `RANDU` của nó thôi cũng đủ mang lại nỗi kinh hoàng trong ánh mắt và dạ dày của biết bao nhà khoa học máy tính! Bộ sinh thực tế được định nghĩa bởi
$$X_0\text{ lẻ}, \qquad X_{n+1} = (65539 X_n) \bmod 2^{31}, \tag{37}$$
và bài tập 20 chỉ ra rằng $2^{29}$ là modulo thích hợp cho kiểm định phổ. Bởi vì $9 X_n - 6 X_{n+1} + X_{n+2} \equiv 0$ (modulo $2^{31}$), bộ sinh này thất bại trước hầu hết các tiêu chuẩn ba chiều về tính ngẫu nhiên, và lẽ ra nó không bao giờ nên được sử dụng. Hầu như bất kỳ thừa số nhân nào $\equiv 5$ (modulo $8$) cũng sẽ tốt hơn. (Một sự thật kỳ lạ về `RANDU`, được R. W. Gosper nhận thấy, là $\nu_4 = \nu_5 = \nu_6 = \nu_7 = \nu_8 = \nu_9 = \sqrt{116}$, do đó $\mu_9$ đạt mức ngoạn mục là $11.98$.) Các dòng 13 và 14 là các thừa số nhân Borosh–Niederreiter và Waterman cho modulo $2^{32}$. Các dòng 16 và 23 đã được tìm ra bởi

<!-- [Vol. 2 | Book Page 108 | PDF Page 120] -->

M. Lavaux và F. Janssens trong một cuộc tìm kiếm bằng máy tính nhằm tìm các thừa số nhân tốt về mặt phổ có $\mu_2$ rất cao; dòng 22 dành cho thừa số nhân được sử dụng với $c = 0$ và $m = 2^{48}$ trong thư viện Cray X-MP; dòng 26 (có thừa số nhân xuất sắc $6364136223846793005$ quá lớn không vừa cột) là của C. E. Haynes. Dòng 15 được George Marsaglia đề cử làm “một ứng cử viên cho danh hiệu thừa số nhân tốt nhất trong mọi thừa số nhân”, sau một cuộc tìm kiếm bằng máy tính cho các mạng gần như lập phương trong các số chiều từ $2$ đến $5$, một phần bởi vì nó rất dễ nhớ [*Applications of Number Theory to Numerical Analysis*, do S. K. Zaremba biên tập (New York: Academic Press, 1972), 275].

Dòng 17 sử dụng một căn nguyên thủy ngẫu nhiên, modulo số nguyên tố $2^{31} - 1$, làm thừa số nhân. Dòng 18 cho thấy căn nguyên thủy tốt nhất về mặt phổ cho $2^{31} - 1$, được tìm thấy trong một cuộc tìm kiếm vét cạn bởi G. S. Fishman và L. R. Moore III [*SIAM J. Sci. Stat. Comput.* **7** (1986), 24–45]. Thừa số nhân đạt yêu cầu nhưng kém nổi bật hơn là $16807 = 7^5$ ở dòng 19 trên thực tế lại được sử dụng thường xuyên nhất cho modulo đó, sau khi được đề xuất bởi Lewis, Goodman, và Miller trong *IBM Systems J.* **8** (1969), 136–146; nó đã là một trong những bộ sinh chính trong thư viện chương trình con IMSL phổ biến kể từ năm 1971. Lý do chính cho việc tiếp tục sử dụng $a = 16807$ là vì $a^2$ nhỏ hơn modulo $m$, do đó $ax \bmod m$ có thể được cài đặt với hiệu quả hợp lý trong các ngôn ngữ bậc cao bằng cách sử dụng kỹ thuật của bài tập 3.2.1.1–9. Tuy nhiên, những thừa số nhân nhỏ như vậy có những khiếm khuyết đã được biết rõ. S. K. Park và K. W. Miller nhận thấy rằng cùng kỹ thuật cài đặt đó cũng áp dụng được cho một số thừa số nhân lớn hơn $\sqrt{m}$, vì vậy họ đã nhờ G. S. Fishman tìm thừa số nhân “khả chuyển hiệu quả” (efficiently portable) tốt nhất trong lớp rộng hơn này; kết quả xuất hiện ở dòng 20 [*CACM* **31** (1988), 1192–1201]. Dòng 21 cho thấy một thừa số nhân tốt khác, của P. L'Ecuyer [*CACM* **31** (1988), 742–749, 774]; bộ sinh này sử dụng một modulo nguyên tố nhỏ hơn một chút.

Khi các bộ sinh của dòng 20 và 21 được kết hợp bằng phép trừ như được gợi ý trong phương trình 3.2.2–(15), sao cho các số được sinh ra $\langle Z_n \rangle$ thỏa mãn
$$\begin{gathered}
X_{n+1} = 48271 X_n \bmod (2^{31} - 1), \qquad Y_{n+1} = 40692 Y_n \bmod (2^{31} - 249), \\
Z_n = (X_n - Y_n) \bmod (2^{31} - 1),
\end{gathered} \tag{38}$$
bài tập 32 chỉ ra rằng hoàn toàn hợp lý khi đánh giá $\langle Z_n \rangle$ bằng kiểm định phổ cho $m = (2^{31} - 1)(2^{31} - 249)$ và $a = 1431853894371298687$. (Giá trị này của $a$ thỏa mãn $a \bmod (2^{31} - 1) = 48271$ và $a \bmod (2^{31} - 249) = 40692$.) Kết quả xuất hiện ở dòng 24. Chúng ta không cần quá lo lắng về giá trị thấp của $\mu_5$, bởi vì $\nu_5 > 1000$. Bộ sinh (38) có một chu kỳ với độ dài $(2^{31} - 2)(2^{31} - 250)/62 \approx 7 \times 10^{16}$.

Dòng 25 của bảng biểu diễn dãy
$$X_n = (271828183 X_{n-1} - 314159269 X_{n-2}) \bmod (2^{31} - 1), \tag{39}$$
vốn có thể được chứng minh là có độ dài chu kỳ $(2^{31} - 1)^2 - 1$; nó đã được phân tích bằng kiểm định phổ suy rộng của bài tập 24.

Ba dòng cuối cùng của Bảng 1 dựa trên các phương pháp cộng-có-nhớ và trừ-có-mượn, mô phỏng các dãy đồng dư tuyến tính có modulo cực kỳ lớn (xem bài tập 3.2.1.1–14). Dòng 27 dành cho bộ sinh
$$\begin{aligned}
X_n &= (X_{n-1} + 65430 X_{n-2} + C_n) \bmod 2^{31}, \\
C_{n+1} &= \lfloor (X_{n-1} + 65430 X_{n-2} + C_n)/2^{31} \rfloor,
\end{aligned}$$

<!-- [Vol. 2 | Book Page 109 | PDF Page 121] -->

tương ứng với $\mathcal{X}_{n+1} = (65430 \cdot 2^{31} + 1)\mathcal{X}_n \bmod (65430 \cdot 2^{62} + 2^{31} - 1)$; các con số trong bảng đề cập đến các “siêu giá trị” (super-values)
$$\mathcal{X}_n = (65430 \cdot 2^{31} + 1)X_{n-1} + 65430 X_{n-2} + C_n$$
hơn là các giá trị $X_n$ thực sự được tính và sử dụng làm số ngẫu nhiên. Dòng 28 biểu diễn một bộ sinh trừ-có-mượn điển hình hơn
$$X_n = (X_{n-10} - X_{n-24} - C_n) \bmod 2^{24}, \qquad C_{n+1} = [X_{n-10} < X_{n-24} + C_n],$$
nhưng được sửa đổi bằng cách sinh $389$ phần tử của dãy rồi chỉ sử dụng $24$ phần tử đầu tiên (hoặc cuối cùng). Bộ sinh này, được gọi là `RANLUX`, đã được Martin Lüscher khuyến nghị sau khi nó vượt qua nhiều phép kiểm định nghiêm ngặt mà các bộ sinh trước đó đã thất bại [*Computer Physics Communications* **79** (1994), 100–110]. Một dãy tương tự,
$$X_n = (X_{n-22} - X_{n-43} - C_n) \bmod (2^{32} - 5), \qquad C_{n+1} = [X_{n-22} < X_{n-43} + C_n],$$
với $43$ phần tử được sử dụng sau khi $400$ phần tử được sinh ra, xuất hiện ở dòng 29; dãy này được thảo luận trong lời giải bài tập 3.2.1.2–22. Trong cả hai trường hợp, các mục bảng đều đề cập đến kiểm định phổ trên các số đa chính xác $\mathcal{X}_n$ thay vì trên từng “chữ số” riêng lẻ $X_n$, nhưng các giá trị $\mu$ cao chỉ ra rằng quá trình sinh $389$ hoặc $400$ số trước khi chọn lấy $24$ hoặc $43$ số là một cách tuyệt vời để loại bỏ những độ chệch do sự đơn giản cực độ của sơ đồ sinh số gây ra.

Các cận trên lý thuyết của $\mu_t$, vốn không bao giờ có thể bị vượt qua đối với bất kỳ $m$ nào, được hiển thị ngay bên dưới Bảng 1; người ta đã biết rằng mọi mạng có $m$ điểm trên một đơn vị thể tích đều có
$$\nu_t \le \gamma_t^{1/2} m^{1/t}, \tag{40}$$
trong đó $\gamma_t$ nhận các giá trị tương ứng là
$$(4/3)^{1/2}, \quad 2^{1/3}, \quad 2^{1/2}, \quad 2^{3/5}, \quad (64/3)^{1/6}, \quad 4^{3/7}, \quad 2 \tag{41}$$
với $t = 2, \ldots, 8$. [Xem bài tập 9 và J. W. S. Cassels, *Introduction to the Geometry of Numbers* (Berlin: Springer, 1959), tr. 332; J. H. Conway và N. J. A. Sloane, *Sphere Packings, Lattices and Groups* (New York: Springer, 1988), 20.] Các cận này đúng cho các mạng được sinh bởi các vector có tọa độ thực tùy ý. Ví dụ, mạng tối ưu cho $t = 2$ có dạng lục giác, và nó được sinh bởi các vector có độ dài $2/\sqrt{3m}$ tạo thành hai cạnh của một tam giác đều. Trong ba chiều, mạng tối ưu được sinh bởi các vector $V_1, V_2, V_3$ có thể được xoay về dạng $(v, v, -v)$, $(v, -v, v)$, $(-v, v, v)$, trong đó $v = 1/\sqrt[3]{4m}$.

**\*F. Mối liên hệ với kiểm định nối tiếp (Relation to the serial test).** Trong một loạt bài báo quan trọng được công bố suốt những năm 1970, Harald Niederreiter đã chỉ ra cách phân tích phân phối của các vector $t$ chiều (1) bằng các tổng hàm mũ (exponential sums). Một trong những hệ quả chính của lý thuyết của ông là kiểm định nối tiếp trong nhiều chiều sẽ được vượt qua bởi bất kỳ bộ sinh nào vượt qua kiểm định phổ, ngay cả khi chúng ta chỉ xét một phần đủ lớn của chu kỳ thay vì toàn bộ chu kỳ. Bây giờ chúng ta sẽ chuyển sang nghiên cứu ngắn gọn các phương pháp thú vị của ông, trong trường hợp các dãy đồng dư tuyến tính $(X_0, a, c, m)$ có độ dài chu kỳ $m$.

<!-- [Vol. 2 | Book Page 110 | PDF Page 122] -->

Ý tưởng đầu tiên chúng ta cần là khái niệm *độ chênh lệch* (discrepancy) trong $t$ chiều, một đại lượng mà chúng ta sẽ định nghĩa là hiệu số giữa số lượng kỳ vọng và số lượng thực tế các vector $t$ chiều $(x_n, x_{n+1}, \ldots, x_{n+t-1})$ rơi vào một miền siêu hộp chữ nhật, được lấy cực đại trên tất cả các miền như vậy. Để chính xác, cho $\langle x_n \rangle$ là một dãy các số nguyên trong phạm vi $0 \le x_n < m$. Chúng ta định nghĩa
$$D_N^{(t)} = \max_R \left| \frac{\text{số lượng các bộ }(x_n, \ldots, x_{n+t-1})\text{ thuộc }R\text{ với }0 \le n < N}{N} - \frac{\text{thể tích của }R}{m^t} \right| \tag{42}$$
trong đó $R$ biến thiên trên tất cả các tập hợp điểm có dạng
$$R = \{\, (y_1, \ldots, y_t) \mid \alpha_1 \le y_1 < \beta_1, \ldots, \alpha_t \le y_t < \beta_t \,\}; \tag{43}$$
ở đây $\alpha_j$ và $\beta_j$ là các số nguyên trong phạm vi $0 \le \alpha_j < \beta_j \le m$, với $1 \le j \le t$. Thể tích của $R$ rõ ràng là $(\beta_1 - \alpha_1)\ldots(\beta_t - \alpha_t)$. Để thu được độ chênh lệch $D_N^{(t)}$, chúng ta tưởng tượng việc nhìn vào tất cả các tập hợp $R$ này và tìm ra tập hợp có lượng dư thừa hoặc thiếu hụt các điểm $(x_n, \ldots, x_{n+t-1})$ lớn nhất.

Một cận trên cho độ chênh lệch có thể được tìm thấy bằng cách sử dụng các tổng hàm mũ. Cho $\omega = e^{2\pi i/m}$ là một căn nguyên thủy bậc $m$ của đơn vị. Nếu $(x_1, \ldots, x_t)$ và $(y_1, \ldots, y_t)$ là hai vector với tất cả các thành phần nằm trong phạm vi $0 \le x_j, y_j < m$, ta có
$$\sum_{0 \le u_1, \ldots, u_t < m} \omega^{(x_1 - y_1)u_1 + \cdots + (x_t - y_t)u_t} = \begin{cases} m^t & \text{nếu }(x_1, \ldots, x_t) = (y_1, \ldots, y_t), \\ 0 & \text{nếu }(x_1, \ldots, x_t) \ne (y_1, \ldots, y_t). \end{cases}$$
Do đó số lượng các vector $(x_n, \ldots, x_{n+t-1})$ thuộc $R$ với $0 \le n < N$, khi $R$ được định nghĩa bởi (43), có thể được biểu diễn là
$$\frac{1}{m^t} \sum_{0 \le n < N} \sum_{0 \le u_1, \ldots, u_t < m} \omega^{x_n u_1 + \cdots + x_{n+t-1} u_t} \sum_{\alpha_1 \le y_1 < \beta_1} \cdots \sum_{\alpha_t \le y_t < \beta_t} \omega^{-(y_1 u_1 + \cdots + y_t u_t)}.$$
Khi $u_1 = \cdots = u_t = 0$ trong tổng này, chúng ta nhận được $N/m^t$ nhân với thể tích của $R$; do đó chúng ta có thể biểu diễn $D_N^{(t)}$ như là giá trị cực đại trên $R$ của
$$\left| \frac{1}{N m^t} \sum_{0 \le n < N} \sum_{\substack{0 \le u_1, \ldots, u_t < m \\ (u_1, \ldots, u_t) \ne (0, \ldots, 0)}} \omega^{x_n u_1 + \cdots + x_{n+t-1} u_t} \sum_{\alpha_1 \le y_1 < \beta_1} \cdots \sum_{\alpha_t \le y_t < \beta_t} \omega^{-(y_1 u_1 + \cdots + y_t u_t)} \right|.$$
Bởi vì các số phức thỏa mãn $|w + z| \le |w| + |z|$ và $|wz| = |w||z|$, từ đó suy ra rằng
$$\begin{aligned}
D_N^{(t)} &\le \max_R \frac{1}{m^t} \sum_{\substack{0 \le u_1, \ldots, u_t < m \\ (u_1, \ldots, u_t) \ne (0, \ldots, 0)}} \left| \sum_{\alpha_1 \le y_1 < \beta_1} \cdots \sum_{\alpha_t \le y_t < \beta_t} \omega^{-(y_1 u_1 + \cdots + y_t u_t)} \right| g(u_1, \ldots, u_t) \\
&\le \frac{1}{m^t} \sum_{\substack{0 \le u_1, \ldots, u_t < m \\ (u_1, \ldots, u_t) \ne (0, \ldots, 0)}} \max_R \left| \sum_{\alpha_1 \le y_1 < \beta_1} \cdots \sum_{\alpha_t \le y_t < \beta_t} \omega^{-(y_1 u_1 + \cdots + y_t u_t)} \right| g(u_1, \ldots, u_t)
\end{aligned}$$

<!-- [Vol. 2 | Book Page 111 | PDF Page 123] -->

$$= \sum_{\substack{0 \le u_1, \ldots, u_t < m \\ (u_1, \ldots, u_t) \ne (0, \ldots, 0)}} f(u_1, \ldots, u_t)\, g(u_1, \ldots, u_t), \tag{44}$$
trong đó
$$\begin{aligned}
g(u_1, \ldots, u_t) &= \left| \frac{1}{N} \sum_{0 \le n < N} \omega^{x_n u_1 + \cdots + x_{n+t-1} u_t} \right|; \\
f(u_1, \ldots, u_t) &= \max_R \frac{1}{m^t} \left| \sum_{\alpha_1 \le y_1 < \beta_1} \cdots \sum_{\alpha_t \le y_t < \beta_t} \omega^{-(y_1 u_1 + \cdots + y_t u_t)} \right| \\
&= \max_R \left| \frac{1}{m} \sum_{\alpha_1 \le y_1 < \beta_1} \omega^{-u_1 y_1} \right| \cdots \left| \frac{1}{m} \sum_{\alpha_t \le y_t < \beta_t} \omega^{-u_t y_t} \right|.
\end{aligned}$$
Cả $f$ và $g$ đều có thể được rút gọn hơn nữa nhằm thu được một cận trên tốt cho $D_N^{(t)}$. Ta có
$$\left| \frac{1}{m} \sum_{\alpha \le y < \beta} \omega^{-uy} \right| = \left| \frac{1}{m} \frac{\omega^{-\beta u} - \omega^{-\alpha u}}{\omega^{-u} - 1} \right| \le \frac{2}{m|\omega^u - 1|} = \frac{1}{m\sin(\pi u/m)}$$
khi $u \ne 0$, và tổng đó $\le 1$ khi $u = 0$; do đó
$$f(u_1, \ldots, u_t) \le r(u_1, \ldots, u_t), \tag{45}$$
trong đó
$$r(u_1, \ldots, u_t) = \prod_{\substack{1 \le k \le t \\ u_k \ne 0}} \frac{1}{m\sin(\pi u_k/m)}. \tag{46}$$
Hơn nữa, khi $\langle x_n \rangle$ được sinh modulo $m$ bởi một dãy đồng dư tuyến tính, ta có
$$\begin{aligned}
x_n u_1 + \cdots + x_{n+t-1} u_t &= x_n u_1 + (a x_n + c)u_2 + \cdots + \big(a^{t-1} x_n + c(a^{t-2} + \cdots + 1)\big)u_t \\
&= (u_1 + a u_2 + \cdots + a^{t-1} u_t)x_n + h(u_1, \ldots, u_t)
\end{aligned}$$
trong đó $h(u_1, \ldots, u_t)$ không phụ thuộc vào $n$; do đó
$$g(u_1, \ldots, u_t) = \left| \frac{1}{N} \sum_{0 \le n < N} \omega^{q(u_1, \ldots, u_t)x_n} \right|, \tag{47}$$
trong đó
$$q(u_1, \ldots, u_t) = u_1 + a u_2 + \cdots + a^{t-1} u_t. \tag{48}$$

Bây giờ đây chính là chỗ xuất hiện mối liên hệ với kiểm định phổ: Chúng ta sẽ chỉ ra rằng tổng $g(u_1, \ldots, u_t)$ là khá nhỏ trừ khi $q(u_1, \ldots, u_t) \equiv 0$ (modulo $m$); nói cách khác, những phần đóng góp vào (44) nảy sinh chủ yếu từ các nghiệm của (15). Hơn nữa bài tập 27 chỉ ra rằng $r(u_1, \ldots, u_t)$ là khá nhỏ khi $(u_1, \ldots, u_t)$ là một nghiệm “lớn” của (15). Do đó độ chênh lệch $D_N^{(t)}$ sẽ khá nhỏ

<!-- [Vol. 2 | Book Page 112 | PDF Page 124] -->

khi (15) chỉ có các nghiệm “lớn”, cụ thể là khi kiểm định phổ được vượt qua. Nhiệm vụ còn lại của chúng ta là định lượng hóa những phát biểu định tính này bằng cách thực hiện các phép tính cẩn thận.

Trước hết, hãy xét kích thước của $g(u_1, \ldots, u_t)$. Khi $N = m$, sao cho tổng (47) được lấy trên toàn bộ một chu kỳ, ta có $g(u_1, \ldots, u_t) = 0$ ngoại trừ khi $(u_1, \ldots, u_t)$ thỏa mãn (15), vì vậy độ chênh lệch bị chặn trên trong trường hợp này bởi tổng của $r(u_1, \ldots, u_t)$ lấy trên tất cả các nghiệm khác không của (15). Nhưng hãy xét cả những gì xảy ra trong một tổng giống như (47) khi $N$ nhỏ hơn $m$ và $q(u_1, \ldots, u_t)$ không phải là một bội của $m$. Ta có
$$\begin{aligned}
\frac{1}{N} \sum_{0 \le n < N} \omega^{x_n} &= \frac{1}{N} \sum_{0 \le n < N} \frac{1}{m} \sum_{0 \le k < m} \omega^{-nk} \sum_{0 \le j < m} \omega^{x_j + jk} \\
&= \frac{1}{N} \sum_{0 \le k < m} \left( \frac{1}{m} \sum_{0 \le n < N} \omega^{-nk} \right) S_{k0},
\end{aligned} \tag{49}$$
trong đó
$$S_{kl} = \sum_{0 \le j < m} \omega^{x_{j+l} + jk}. \tag{50}$$
Bây giờ $S_{kl} = \omega^{-lk} S_{k0}$, nên $|S_{kl}| = |S_{k0}|$ với mọi $l$, và chúng ta có thể tính giá trị chung này bằng thêm một chút phép biến đổi tổng hàm mũ nữa:
$$\begin{aligned}
|S_{k0}|^2 &= \frac{1}{m} \sum_{0 \le l < m} |S_{kl}|^2 \\
&= \frac{1}{m} \sum_{0 \le l < m} \sum_{0 \le j < m} \omega^{x_{j+l} + jk} \sum_{0 \le i < m} \omega^{-x_{i+l} - ik} \\
&= \frac{1}{m} \sum_{0 \le i, j < m} \omega^{(j-i)k} \sum_{0 \le l < m} \omega^{x_{j+l} - x_{i+l}} \\
&= \frac{1}{m} \sum_{0 \le i < m} \sum_{i \le j < m+i} \omega^{(j-i)k} \sum_{0 \le l < m} \omega^{(a^{j-i} - 1)x_{i+l} + (a^{j-i} - 1)c/(a - 1)}.
\end{aligned}$$
Gọi $s$ là số nhỏ nhất sao cho $a^s \equiv 1$ (modulo $m$), và đặt
$$s' = (a^s - 1)c/(a - 1) \bmod m.$$
Khi đó $s$ là một ước số của $m$ (xem Bổ đề 3.2.1.2P), và $x_{n+js} \equiv x_n + js'$ (modulo $m$). Tổng theo $l$ triệt tiêu trừ khi $j - i$ là một bội của $s$, vì vậy chúng ta tìm thấy rằng
$$|S_{k0}|^2 = m \sum_{0 \le j < m/s} \omega^{jsk + js'}.$$
Ta có $s' = q's$ trong đó $q'$ nguyên tố cùng nhau với $m$ (xem bài tập 3.2.1.2–21), vì vậy hóa ra là
$$|S_{k0}| = \begin{cases} 0 & \text{nếu } k + q' \not\equiv 0 \ (\text{modulo } m/s), \\ m/\sqrt{s} & \text{nếu } k + q' \equiv 0 \ (\text{modulo } m/s). \end{cases} \tag{51}$$

<!-- [Vol. 2 | Book Page 113 | PDF Page 125] -->

Đưa thông tin này trở lại vào (49), và nhớ lại cách thiết lập (45), ta thấy rằng
$$\left| \frac{1}{N} \sum_{0 \le n < N} \omega^{x_n} \right| \le \frac{m}{N\sqrt{s}} \sum_k r(k), \tag{52}$$
trong đó tổng được lấy trên $0 < k < m$ sao cho $k + q' \equiv 0$ (modulo $m/s$). Bài tập 25 lúc này có thể được sử dụng để ước lượng tổng còn lại, và ta tìm thấy rằng
$$\left| \frac{1}{N} \sum_{0 \le n < N} \omega^{x_n} \right| \le \frac{2}{\pi}\frac{\sqrt{s}}{N}\ln s + O\left(\frac{m}{N\sqrt{s}}\right). \tag{53}$$
Cùng cận đó có thể được sử dụng để ước lượng $\big| N^{-1} \sum_{0 \le n < N} \omega^{q x_n} \big|$ cho bất kỳ $q \not\equiv 0$ (modulo $m$) nào, bởi vì tác động của việc này là thay thế $m$ trong cách thiết lập trên bằng một ước số của $m$. Trên thực tế, cận trên thậm chí còn trở nên nhỏ hơn nữa khi $q$ có một ước số chung với $m$, bởi vì $s$ và $m/\sqrt{s}$ nhìn chung trở nên nhỏ hơn. (Xem bài tập 26.)

Bây giờ chúng ta đã chứng minh được rằng phần $g(u_1, \ldots, u_t)$ trong cận trên (44) của chúng ta cho độ chênh lệch là nhỏ, nếu $N$ đủ lớn và nếu $(u_1, \ldots, u_t)$ không thỏa mãn đồng dư thức kiểm định phổ (15). Bài tập 27 chứng minh rằng phần $f(u_1, \ldots, u_t)$ trong cận trên của chúng ta là nhỏ, khi được lấy tổng trên tất cả các vector khác không $(u_1, \ldots, u_t)$ thỏa mãn (15), miễn là mọi vector như vậy đều nằm xa $(0, \ldots, 0)$. Ghép các kết quả này lại với nhau dẫn đến định lý sau đây của Niederreiter:

**Định lý N.** *Cho $\langle X_n \rangle$ là một dãy đồng dư tuyến tính $(X_0, a, c, m)$ có độ dài chu kỳ $m$, và gọi $s$ là số nguyên dương nhỏ nhất sao cho $a^s \equiv 1$ (modulo $m$). Khi đó độ chênh lệch $t$ chiều $D_N^{(t)}$ tương ứng với $N$ giá trị đầu tiên của $\langle X_n \rangle$, như được định nghĩa trong (42), thỏa mãn*
$$\begin{aligned}
D_N^{(t)} &= O\left(\frac{\sqrt{s}\log s\,(\log m)^t}{N}\right) + O\left(\frac{m(\log m)^t}{N\sqrt{s}}\right) + O\big((\log m)^t\, r_{\max}\big); \tag{54} \\
D_m^{(t)} &= O\big((\log m)^t\, r_{\max}\big). \tag{55}
\end{aligned}$$
*Ở đây $r_{\max}$ là giá trị cực đại của đại lượng $r(u_1, \ldots, u_t)$ được định nghĩa trong (46), lấy trên tất cả các vector nguyên khác không $(u_1, \ldots, u_t)$ thỏa mãn (15).*

*Chứng minh.* Hai số hạng $O$ đầu tiên trong (54) đến từ các vector $(u_1, \ldots, u_t)$ trong (44) không thỏa mãn (15), bởi vì bài tập 25 chứng minh rằng $f(u_1, \ldots, u_t)$ khi lấy tổng trên *tất cả* các $(u_1, \ldots, u_t)$ có bậc $O(((2/\pi)\ln m)^t)$ và bài tập 26 chặn từng $g(u_1, \ldots, u_t)$. (Các số hạng này vắng mặt trong (55) bởi vì $g(u_1, \ldots, u_t) = 0$ trong trường hợp đó.) Số hạng $O$ còn lại trong (54) và (55) đến từ các vector khác không $(u_1, \ldots, u_t)$ có thỏa mãn (15), sử dụng cận được thiết lập trong bài tập 27. (Bằng cách khảo sát kỹ phép chứng minh này, chúng ta có thể thay thế mỗi ký hiệu $O$ trong các công thức này bằng một hàm tường minh của $t$.) $\blacksquare$

Phương trình (55) liên hệ với kiểm định nối tiếp trong $t$ chiều trên toàn bộ chu kỳ, trong khi phương trình (54) cung cấp cho chúng ta thông tin hữu ích về phân phối của $N$ giá trị được sinh đầu tiên khi $N$ nhỏ hơn $m$, miễn là $N$ không quá nhỏ.

<!-- [Vol. 2 | Book Page 114 | PDF Page 126] -->

Hãy chú ý rằng (54) sẽ chỉ đảm bảo độ chênh lệch thấp khi $s$ đủ lớn, ngược lại số hạng $m/\sqrt{s}$ sẽ lấn át. Nếu $m = p_1^{e_1}\ldots p_r^{e_r}$ và $\gcd(a - 1, m) = p_1^{f_1}\ldots p_r^{f_r}$, thì $s$ bằng $p_1^{e_1 - f_1}\ldots p_r^{e_r - f_r}$ theo Bổ đề 3.2.1.2P; như vậy, các giá trị lớn nhất của $s$ tương ứng với tiềm lực cao. Trong trường hợp phổ biến $m = 2^e$ và $a \equiv 5$ (modulo $8$), ta có $s = \frac{1}{4}m$, vì vậy $D_N^{(t)}$ có bậc $O\big(\sqrt{m}\,(\log m)^{t+1}/N\big) + O\big((\log m)^t\, r_{\max}\big)$. Không khó để chứng minh rằng
$$r_{\max} \le \frac{1}{\sqrt{8}\,\nu_t} \tag{56}$$
(xem bài tập 29). Do đó phương trình (54) đặc biệt nói rằng độ chênh lệch sẽ thấp trong $t$ chiều nếu kiểm định phổ được vượt qua và nếu $N$ hơi lớn hơn $\sqrt{m}\,(\log m)^{t+1}$.

Theo một nghĩa nào đó, Định lý N gần như là quá mạnh, bởi vì kết quả trong bài tập 30 chỉ ra rằng các dãy đồng dư tuyến tính giống như những dãy ở dòng 8 và 13 của Bảng 1 có độ chênh lệch cỡ $(\log m)^2/m$ trong hai chiều. Độ chênh lệch trong trường hợp này là cực kỳ nhỏ bất chấp sự thật là có những miền hình bình hành có diện tích $\approx 1/\sqrt{m}$ không chứa bất kỳ điểm $(U_n, U_{n+1})$ nào. Sự kiện là độ chênh lệch có thể thay đổi dữ dội đến vậy khi các điểm được xoay đi cảnh báo chúng ta rằng kiểm định nối tiếp có thể không phải là một độ đo có ý nghĩa về tính ngẫu nhiên bằng kiểm định phổ bất biến qua phép quay.

**G. Nhận xét lịch sử (Historical remarks).** Vào năm 1959, trong khi thiết lập các cận trên cho sai số trong việc tính các tích phân $t$ chiều bằng phương pháp Monte Carlo, N. M. Korobov đã nghĩ ra một cách để đánh giá thừa số nhân của một dãy đồng dư tuyến tính. Công thức khá phức tạp của ông có liên hệ với kiểm định phổ, bởi vì nó chịu ảnh hưởng mạnh bởi các nghiệm “nhỏ” của (15); nhưng nó không hoàn toàn giống hệt. Phép kiểm định của Korobov đã trở thành chủ đề của một khối lượng tài liệu phong phú, được Kuipers và Niederreiter tổng quan trong cuốn *Uniform Distribution of Sequences* (New York: Wiley, 1974), §2.5.

Kiểm định phổ ban đầu được xây dựng bởi R. R. Coveyou và R. D. MacPherson [*JACM* **14** (1967), 100–119], những người đã giới thiệu nó theo một cách gián tiếp đầy thú vị. Thay vì làm việc với cấu trúc lưới của các điểm liên tiếp, họ coi các bộ sinh số ngẫu nhiên như những nguồn phát “sóng” $t$ chiều. Các số $\sqrt{x_1^2 + \cdots + x_t^2}$ sao cho $x_1 + \cdots + a^{t-1} x_t \equiv 0$ (modulo $m$) trong cách xử lý ban đầu của họ là các “tần số” sóng, hay các điểm trong “phổ” (spectrum) được xác định bởi bộ sinh số ngẫu nhiên, với các sóng tần số thấp là có hại nhất đối với tính ngẫu nhiên; từ đó mà có tên gọi *kiểm định phổ* (spectral test). Coveyou và MacPherson đã giới thiệu một thủ tục tương tự như Thuật toán S để thực hiện phép kiểm định của họ, dựa trên nguyên lý của Bổ đề A. Tuy nhiên, thủ tục ban đầu của họ (vốn sử dụng các ma trận $U U^T$ và $V V^T$ thay vì $U$ và $V$) phải làm việc với những con số cực kỳ lớn; ý tưởng làm việc trực tiếp với $U$ và $V$ đã được F. Janssens và U. Dieter đề xuất một cách độc lập. [Xem *Math. Comp.* **29** (1975), 827–833.]

Một số tác giả khác đã chỉ ra rằng kiểm định phổ có thể được hiểu bằng những thuật ngữ cụ thể hơn nhiều; bằng cách đưa vào việc nghiên cứu các cấu trúc lưới và mạng tương ứng với các dãy đồng dư tuyến tính, những giới hạn căn bản đối với tính ngẫu nhiên đã trở nên rõ ràng một cách trực quan bằng hình ảnh. Xem G. Marsaglia, *Proc. Nat. Acad. Sci.*

<!-- [Vol. 2 | Book Page 115 | PDF Page 127] -->

**61** (1968), 25–28; W. W. Wood, *J. Chem. Phys.* **48** (1968), 427; R. R. Coveyou, *Studies in Applied Math.* **3** (Philadelphia: SIAM, 1969), 70–111; W. A. Beyer, R. B. Roof, và D. Williamson, *Math. Comp.* **25** (1971), 345–360; G. Marsaglia và W. A. Beyer, *Applications of Number Theory to Numerical Analysis*, do S. K. Zaremba biên tập (New York: Academic Press, 1972), 249–285, 361–370.

R. G. Stoneham đã chứng minh, bằng cách sử dụng các ước lượng của tổng hàm mũ, rằng từ $p^{1/2+\epsilon}$ phần tử trở lên của dãy $a^k X_0 \bmod p$ có độ chênh lệch nhỏ một cách tiệm cận, khi $a$ là một căn nguyên thủy modulo số nguyên tố $p$ [*Acta Arithmetica* **22** (1973), 371–389]. Công trình này đã được mở rộng như giải thích ở trên trong một số bài báo của Harald Niederreiter [*Math. Comp.* **28** (1974), 1117–1132; **30** (1976), 571–597; *Advances in Math.* **26** (1977), 99–181; *Bull. Amer. Math. Soc.* **84** (1978), 957–1041]. Xem thêm cuốn sách của Niederreiter, *Random Number Generation and Quasi-Monte Carlo Methods* (Philadelphia: SIAM, 1992).

## BÀI TẬP (EXERCISES)

**1.** [*M10*] Kiểm định phổ suy biến thành gì trong *một* chiều? (Nói cách khác, điều gì xảy ra khi $t = 1$?)

**2.** [*HM20*] Cho $V_1, \ldots, V_t$ là các vector độc lập tuyến tính trong không gian $t$ chiều, gọi $L_0$ là mạng các điểm được định nghĩa bởi (10), và gọi $U_1, \ldots, U_t$ được định nghĩa bởi (19). Chứng minh rằng khoảng cách cực đại giữa các siêu phẳng $(t - 1)$ chiều, lấy trên tất cả các họ siêu phẳng song song phủ kín $L_0$, là $1 \big/ \min\{\, f(x_1, \ldots, x_t)^{1/2} \mid (x_1, \ldots, x_t) \ne (0, \ldots, 0) \,\}$, trong đó $f$ được định nghĩa trong (17).

**3.** [*M24*] Xác định $\nu_3$ và $\nu_4$ cho tất cả các bộ sinh đồng dư tuyến tính có tiềm lực $2$ và độ dài chu kỳ $m$.

► **4.** [*M23*] Cho $u_{11}, u_{12}, u_{21}, u_{22}$ là các phần tử của một ma trận nguyên $2 \times 2$ sao cho $u_{11} + a u_{12} \equiv u_{21} + a u_{22} \equiv 0$ (modulo $m$) và $u_{11} u_{22} - u_{21} u_{12} = m$.
- a) Chứng minh rằng mọi nghiệm nguyên $(y_1, y_2)$ của đồng dư thức $y_1 + a y_2 \equiv 0$ (modulo $m$) đều có dạng $(y_1, y_2) = (x_1 u_{11} + x_2 u_{21}, x_1 u_{12} + x_2 u_{22})$ với các số nguyên $x_1, x_2$.
- b) Nếu có thêm điều kiện $2|u_{11} u_{21} + u_{12} u_{22}| \le u_{11}^2 + u_{12}^2 \le u_{21}^2 + u_{22}^2$, hãy chứng minh rằng $(y_1, y_2) = (u_{11}, u_{12})$ làm cực tiểu hóa $y_1^2 + y_2^2$ trên tất cả các nghiệm khác không của đồng dư thức.

**5.** [*M30*] Chứng minh rằng các bước từ S1 đến S3 của Thuật toán S thực hiện chính xác kiểm định phổ trong hai chiều. [*Gợi ý:* Xem bài tập 4, và chứng minh rằng $(h' + h)^2 + (p' + p)^2 \ge h^2 + p^2$ tại thời điểm bắt đầu bước S2.]

**6.** [*M30*] Cho $a_0, a_1, \ldots, a_{t-1}$ là các thương bộ phận của $a/m$ như được định nghĩa trong Mục 3.3.3, và đặt $A = \max_{0 \le j < t} a_j$. Chứng minh rằng $\mu_2 > 2\pi/(A + 1 + 1/A)$.

**7.** [*HM22*] Chứng minh rằng hai câu hỏi (a) và (b) ngay sau phương trình (23) có cùng nghiệm đối với các giá trị thực của $q_1, \ldots, q_{j-1}, q_{j+1}, \ldots, q_t$ (xem (24) và (26)).

**8.** [*M16*] Dòng 18 của Bảng 1 có một giá trị rất thấp của $\mu_2$, thế nhưng $\mu_3$ lại hoàn toàn thỏa đáng. Giá trị cao nhất có thể của $\mu_3$ khi $\mu_2 = 10^{-6}$ và $m = 10^{10}$ là bao nhiêu?

**9.** [*HM32*] (C. Hermite, 1846.) Cho $f(x_1, \ldots, x_t)$ là một dạng toàn phương xác định dương, được xác định bởi ma trận $U$ như trong (17), và gọi $\theta$ là giá trị cực tiểu của $f$ tại các điểm nguyên khác không. Chứng minh rằng $\theta \le \left(\frac{4}{3}\right)^{(t-1)/2} |\det U|^{2/t}$. [*Gợi ý:* Nếu $W$ là một ma trận nguyên bất kỳ có định thức bằng $1$, ma trận $W U$ xác định một dạng tương đương với $f$; và nếu $S$ là một ma trận trực giao bất kỳ (tức là nếu $S^{-1} = S^T$), ma trận $U S$ xác định một dạng đồng nhất bằng $f$. Hãy chứng minh rằng tồn tại một dạng tương đương $g$ có giá trị cực tiểu $\theta$ đạt được tại

<!-- [Vol. 2 | Book Page 116 | PDF Page 128] -->

$(1, 0, \ldots, 0)$. Sau đó chứng minh kết quả tổng quát bằng quy nạp theo $t$, viết $g(x_1, \ldots, x_t) = \theta(x_1 + \beta_2 x_2 + \cdots + \beta_t x_t)^2 + h(x_2, \ldots, x_t)$ trong đó $h$ là một dạng toàn phương xác định dương theo $t - 1$ biến.]

**10.** [*M28*] Cho $y_1$ và $y_2$ là các số nguyên nguyên tố cùng nhau sao cho $y_1 + a y_2 \equiv 0$ (modulo $m$) và $y_1^2 + y_2^2 < \sqrt{4/3}\,m$. Chứng minh rằng tồn tại các số nguyên $u_1$ và $u_2$ sao cho $u_1 + a u_2 \equiv 0$ (modulo $m$), $u_1 y_2 - u_2 y_1 = m$, $2|u_1 y_1 + u_2 y_2| \le \min(u_1^2 + u_2^2, y_1^2 + y_2^2)$, và $(u_1^2 + u_2^2) \times (y_1^2 + y_2^2) \ge m^2$. (Do đó $\nu_2^2 = \min(u_1^2 + u_2^2, y_1^2 + y_2^2)$ theo bài tập 4.)

► **11.** [*HM30*] (Alan G. Waterman, 1974.) Hãy phát minh một thủ tục có hiệu quả hợp lý để tính các thừa số nhân $a \equiv 1$ (modulo $4$) mà đối với chúng tồn tại một nghiệm nguyên tố cùng nhau của đồng dư thức $y_1 + a y_2 \equiv 0$ (modulo $m$) với $y_1^2 + y_2^2 = \sqrt{4/3}\,m - \epsilon$, trong đó $\epsilon > 0$ nhỏ nhất có thể, khi cho trước $m = 2^e$. (Theo bài tập 10, cách chọn $a$ này sẽ đảm bảo rằng $\nu_2^2 \ge m^2/(y_1^2 + y_2^2) > \sqrt{3/4}\,m$, và có cơ hội để $\nu_2^2$ nằm gần giá trị tối ưu $\sqrt{4/3}\,m$ của nó. Trong thực tế chúng ta sẽ tính một số thừa số nhân như vậy có $\epsilon$ nhỏ, rồi chọn ra thừa số nhân có các giá trị phổ $\nu_2, \nu_3, \ldots$ tốt nhất.)

**12.** [*HM23*] Chứng minh, mà không dùng sự lập luận hình học đại khái, rằng bất kỳ nghiệm nào của câu hỏi (b) ngay sau phương trình (23) cũng phải thỏa mãn hệ phương trình (26).

**13.** [*HM22*] Bổ đề A sử dụng sự kiện $U$ không suy biến để chứng minh rằng một dạng toàn phương xác định dương đạt được một giá trị cực tiểu xác định, khác không tại các điểm nguyên khác không. Hãy chứng minh rằng giả thiết này là cần thiết, bằng cách chỉ ra một dạng toàn phương (19) có ma trận hệ số bị suy biến, và các giá trị của $f(x_1, \ldots, x_t)$ tiến gần đến không một cách tùy ý (nhưng không bao giờ chạm tới không) tại các điểm nguyên khác không $(x_1, \ldots, x_t)$.

**14.** [*24*] Thực hiện Thuật toán S bằng tay, cho $m = 100$, $a = 41$, $T = 3$.

► **15.** [*M20*] Cho $U$ là một vector nguyên thỏa mãn (15). Có bao nhiêu siêu phẳng $(t - 1)$ chiều được xác định bởi $U$ cắt siêu lập phương đơn vị $\{\, (x_1, \ldots, x_t) \mid 0 \le x_j < 1 \text{ với } 1 \le j \le t \,\}$? (Đây là xấp xỉ số lượng các siêu phẳng trong họ đủ để phủ kín $L_0$.)

**16.** [*M30*] (U. Dieter.) Chỉ ra cách sửa đổi Thuật toán S nhằm tính số lượng tối thiểu $N_t$ các siêu phẳng song song cắt siêu lập phương đơn vị như trong bài tập 15, lấy trên tất cả các $U$ thỏa mãn (15). [*Gợi ý:* Những tương tự thích hợp cho các dạng toàn phương xác định dương và cho Bổ đề A là gì?]

**17.** [*20*] Sửa đổi Thuật toán S sao cho, bên cạnh việc tính các đại lượng $\nu_t$, nó còn xuất ra tất cả các vector nguyên $(u_1, \ldots, u_t)$ thỏa mãn (15) sao cho $u_1^2 + \cdots + u_t^2 = \nu_t^2$, với $2 \le t \le T$.

**18.** [*M30*] Bài tập này bàn về trường hợp xấu nhất của Thuật toán S.
- a) Bằng cách xét các “ma trận tổ hợp”, có các phần tử mang dạng $y + x\delta_{ij}$ (xem bài tập 1.2.3–39), hãy tìm các ma trận nguyên $3 \times 3$ là $U$ và $V$ thỏa mãn (29) sao cho phép biến đổi ở bước S5 không làm gì cả đối với bất kỳ $j$ nào, nhưng các giá trị tương ứng của $z_k$ trong (31) lại khổng lồ đến mức việc tìm kiếm vét cạn là điều không tưởng. (Ma trận $U$ không cần phải thỏa mãn (28); ở đây chúng ta quan tâm đến các dạng toàn phương xác định dương *tùy ý* có định thức $m$.)
- b) Mặc dù phép biến đổi (23) không có tác dụng gì đối với các ma trận được xây dựng trong (a), hãy tìm một phép biến đổi khác thực sự tạo ra một sự rút gọn đáng kể.

► **19.** [*HM25*] Giả sử bước S5 được thay đổi đôi chút, sao cho một phép biến đổi với $q = 1$ sẽ được thực hiện khi $2 V_i \cdot V_j = V_j \cdot V_j$. (Như vậy, $q = \lfloor (V_i \cdot V_j / V_j \cdot V_j) + \frac{1}{2} \rfloor$ bất cứ khi nào $i \ne j$.) Liệu Thuật toán S có thể rơi vào một vòng lặp vô hạn hay không?

<!-- [Vol. 2 | Book Page 117 | PDF Page 129] -->

**20.** [*M23*] Thảo luận cách tiến hành một kiểm định phổ thích hợp cho các dãy đồng dư tuyến tính có $c = 0$, $X_0$ lẻ, $m = 2^e$, $a \bmod 8 = 3$ hoặc $5$. (Xem bài tập 3.2.1.2–9.)

**21.** [*M20*] (R. W. Gosper.) Một ứng dụng nọ sử dụng các số ngẫu nhiên theo từng lô bốn số, nhưng lại “vứt bỏ” số thứ hai của mỗi bộ. Làm thế nào chúng ta có thể nghiên cứu cấu trúc lưới của $\big\{\frac{1}{m}(X_{4n}, X_{4n+2}, X_{4n+3})\big\}$, khi cho trước một bộ sinh đồng dư tuyến tính có chu kỳ $m = 2^e$?

**22.** [*M46*] Cận trên tốt nhất cho $\mu_3$ là bao nhiêu, biết rằng $\mu_2$ nằm rất gần giá trị cực đại $\sqrt{4/3}\,\pi$ của nó? Cận trên tốt nhất cho $\mu_2$ là bao nhiêu, biết rằng $\mu_3$ nằm rất gần giá trị cực đại $\frac{4}{3}\pi\sqrt{2}$ của nó?

**23.** [*M46*] Cho $U_i, V_j$ là các vector số thực với $U_i \cdot V_j = \delta_{ij}$ cho $1 \le i, j \le t$, và sao cho $U_i \cdot U_i = 1$, $2|U_i \cdot U_j| \le 1$, $2|V_i \cdot V_j| \le V_j \cdot V_j$ với $i \ne j$. $V_1 \cdot V_1$ có thể lớn đến mức nào? (Câu hỏi này liên hệ với các cận ở bước S7, nếu cả (23) lẫn phép biến đổi của bài tập 18(b) đều thất bại trong việc tạo ra bất kỳ sự rút gọn nào. Giá trị cực đại được biết là có thể đạt được là $(t + 2)/3$, xảy ra khi $U_1 = I_1$, $U_j = \frac{1}{2} I_1 + \frac{1}{2}\sqrt{3}\, I_j$, $V_1 = I_1 - (I_2 + \cdots + I_t)/\sqrt{3}$, $V_j = 2 I_j / \sqrt{3}$, với $2 \le j \le t$, trong đó $(I_1, \ldots, I_t)$ là ma trận đơn vị; cách xây dựng này là của B. V. Alekseev.)

► **24.** [*M28*] Tổng quát hóa kiểm định phổ cho các dãy bậc hai có dạng $X_n = (a X_{n-1} + b X_{n-2}) \bmod p$, với độ dài chu kỳ $p^2 - 1$. (Xem phương trình 3.2.2–(8).) Thuật toán S cần được sửa đổi như thế nào?

**25.** [*HM24*] Cho $d$ là một ước số của $m$ và cho $0 \le q < d$. Chứng minh rằng $\sum r(k)$, lấy tổng trên tất cả các $0 \le k < m$ sao cho $k \bmod d = q$, nhiều nhất là $(2/d\pi)\ln(m/d) + O(1)$. (Ở đây $r(k)$ được định nghĩa trong phương trình (46) khi $t = 1$.)

**26.** [*M22*] Giải thích tại sao cách thiết lập (53) lại dẫn đến một cận tương tự cho
$$\left| N^{-1} \sum_{0 \le n < N} \omega^{q x_n} \right|$$
với $0 < q < m$. Cách thiết lập (53) bị đổ vỡ ở chỗ nào khi $m = 1$?

**27.** [*HM39*] (E. Hlawka, H. Niederreiter.) Cho $r(u_1, \ldots, u_t)$ là hàm được định nghĩa trong (46). Chứng minh rằng $\sum r(u_1, \ldots, u_t)$, lấy tổng trên tất cả các $0 \le u_1, \ldots, u_t < m$ sao cho $(u_1, \ldots, u_t) \ne (0, \ldots, 0)$ và (15) thỏa mãn, nhiều nhất là $2\big((\pi + 2\pi\lg m)^t\, r_{\max}\big)$, trong đó $r_{\max}$ là số hạng cực đại $r(u_1, \ldots, u_t)$ trong tổng.

► **28.** [*M28*] (H. Niederreiter.) Tìm một tương tự của Định lý N cho trường hợp $m = \text{số nguyên tố}$, $c = 0$, $a = \text{căn nguyên thủy modulo } m$, $X_0 \not\equiv 0$ (modulo $m$). [*Gợi ý:* Các tổng hàm mũ của bạn cần liên quan đến $\zeta = e^{2\pi i/(m-1)}$ cũng như $\omega$.] Chứng minh rằng trong trường hợp này căn nguyên thủy “trung bình” có độ chênh lệch $D_{m-1}^{(t)} = O\big(t(\log m)^t / \varphi(m - 1)\big)$, do đó luôn tồn tại các căn nguyên thủy tốt cho mọi $m$.

**29.** [*HM22*] Chứng minh rằng đại lượng $r_{\max}$ của bài tập 27 không bao giờ lớn hơn $1/\sqrt{8}\,\nu_t$.

**30.** [*M33*] (S. K. Zaremba.) Chứng minh rằng $r_{\max} = O\big(\max(a_1, \ldots, a_s)/m\big)$ trong hai chiều, trong đó $a_1, \ldots, a_s$ là các thương bộ phận thu được khi áp dụng thuật toán Euclid cho $m$ và $a$. [*Gợi ý:* Ta có $a/m = /\!/a_1, \ldots, a_s/\!/$, theo ký hiệu của Mục 4.5.3; hãy áp dụng bài tập 4.5.3–42.]

**31.** [*HM47*] (I. Borosh.) Chứng minh rằng với mọi $m$ đủ lớn luôn tồn tại một số $a$ nguyên tố cùng nhau với $m$ sao cho mọi thương bộ phận của $a/m$ đều $\le 3$. Hơn nữa tập hợp tất cả các $m$ thỏa mãn điều kiện này nhưng với mọi thương bộ phận đều $\le 2$ có mật độ dương.

<!-- [Vol. 2 | Book Page 118 | PDF Page 130] -->

► **32.** [*M21*] Cho $m_1 = 2^{31} - 1$ và $m_2 = 2^{31} - 249$ là các modulo của bộ sinh (38).
- a) Chứng minh rằng nếu $U_n = (X_n/m_1 - Y_n/m_2) \bmod 1$, ta có $U_n \approx Z_n/m_1$.
- b) Đặt $W_0 = (X_0 m_2 - Y_0 m_1) \bmod m$ và $W_{n+1} = a W_n \bmod m$, trong đó $a$ và $m$ có các giá trị đã nêu trong chính văn ngay sau (38). Chứng minh rằng có một hệ thức đơn giản giữa $W_n$ và $U_n$.

> 🚧 *Trong ấn bản tiếp theo của cuốn sách này, tôi dự định giới thiệu một Mục 3.3.5 mới, có tựa đề “Thuật toán $L^3$” (“The $L^3$ Algorithm”). Đó sẽ là một phần tản mạn rời khỏi chủ đề chung về Các số ngẫu nhiên, nhưng nó sẽ tiếp nối cuộc thảo luận về rút gọn cơ sở mạng trong Mục 3.3.4. Chủ đề chính của nó sẽ là thuật toán nay đã trở thành kinh điển của A. K. Lenstra, H. W. Lenstra, Jr., và L. Lovász [Math. Annalen **261** (1982), 515–534] để tìm một tập hợp gần tối ưu các vector cơ sở, cùng những cải tiến cho thuật toán đó được thực hiện về sau bởi các nhà nghiên cứu khác. Các ví dụ về những cải tiến sau có thể được tìm thấy trong các bài báo dưới đây cùng thư mục tài liệu tham khảo của chúng: M. Seysen, Combinatorica **13** (1993), 363–375; C. P. Schnorr và H. H. Hörner, Lecture Notes in Comp. Sci. **921** (1995), 1–12.*
