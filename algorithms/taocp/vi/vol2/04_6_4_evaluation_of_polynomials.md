<!-- [Vol. 2 | Book Page 485 | PDF Page 497] -->

### 4.6.4. Tính giá trị đa thức

Giờ đây khi chúng ta đã biết những cách thức hiệu quả để tính giá trị của đa thức đặc biệt $x^n$, hãy cùng xét bài toán tổng quát về việc tính một đa thức bậc $n$
$$
u(x) = u_n x^n + u_{n-1} x^{n-1} + \cdots + u_1 x + u_0, \qquad u_n \ne 0, \tag{1}
$$
tại các giá trị cho trước của $x$. Bài toán này nảy sinh rất thường xuyên trong thực tế.

Trong phần thảo luận dưới đây, chúng ta sẽ tập trung vào việc cực tiểu hóa số lượng phép toán cần thiết để tính giá trị các đa thức bằng máy tính, đồng thời vô tư giả định rằng mọi phép toán số học đều là chính xác. Các đa thức thường được tính giá trị nhất bằng cách sử dụng số học dấu phẩy động vốn không chính xác, và những sơ đồ tính toán khác nhau nhìn chung sẽ cho ra những kết quả khác nhau. Một sự phân tích giải tích số về độ chính xác đạt được phụ thuộc vào các hệ số của đa thức cụ thể đang xét, và nằm ngoài phạm vi của cuốn sách này; độc giả cần cẩn trọng khảo sát độ chính xác của bất kỳ tính toán nào được thực hiện với số học dấu phẩy động. Trong hầu hết các trường hợp, những phương pháp mà chúng ta sắp mô tả hóa ra đều thỏa đáng một cách hợp lý dưới góc độ giải tích số, nhưng nhiều ví dụ tồi tệ cũng có thể được chỉ ra. [Xem Webb Miller, *SICOMP* **4** (1975), 105–107, về một bài tổng quan tài liệu xoay quanh tính ổn định của việc tính nhanh giá trị đa thức, và về một chứng minh cho thấy những kiểu ổn định số nhất định không thể được bảo đảm đối với một số họ thuật toán tốc độ cao.]

<!-- [Vol. 2 | Book Page 486 | PDF Page 498] -->
Xuyên suốt mục này, chúng ta sẽ hành xử như thể biến $x$ là một con số đơn lẻ. Nhưng điều quan trọng cần ghi nhớ là hầu hết các phương pháp mà chúng ta sẽ thảo luận vẫn giữ nguyên hiệu lực ngay cả khi các biến là những đối tượng lớn như các số đa chính xác, các đa thức, hoặc các ma trận. Trong những trường hợp như vậy, các công thức hiệu quả lại càng mang lại lợi ích to lớn hơn nữa, đặc biệt là khi chúng ta có thể cắt giảm số lượng phép nhân.

Một lập trình viên mới vào nghề thường sẽ tính giá trị đa thức (1) theo một cách thức tương ứng trực tiếp với dạng sách giáo khoa thông thường của nó: Trước hết $u_n x^n$ được tính, tiếp theo là $u_{n-1} x^{n-1}$, $\ldots$, $u_1 x$, và cuối cùng tất cả các số hạng của (1) được cộng lại với nhau. Nhưng ngay cả khi các phương pháp hiệu quả của Mục 4.6.3 được sử dụng để tính các lũy thừa của $x$ theo cách tiếp cận này, phép tính thu được vẫn chậm chạp một cách không cần thiết trừ phi gần như tất cả các hệ số $u_k$ đều bằng không. Nếu tất cả các hệ số đều khác không, một phương án thay thế hiển nhiên sẽ là tính giá trị (1) từ phải sang trái, tính các giá trị của $x^k$ và $u_k x^k + \cdots + u_0$ với $k = 1$, $\ldots$, $n$. Một quá trình như vậy bao gồm $2n - 1$ phép nhân và $n$ phép cộng, và nó cũng có thể đòi hỏi thêm các lệnh để lưu trữ và truy xuất các kết quả trung gian từ bộ nhớ.

**Quy tắc Horner.** Một trong những điều đầu tiên mà một lập trình viên mới vào nghề thường được dạy là một cách thức thanh lịch để sắp xếp lại phép tính này, bằng cách tính giá trị $u(x)$ như sau:
$$
u(x) = \bigl(\ldots (u_n x + u_{n-1})x + \cdots\bigr)x + u_0. \tag{2}
$$
Bắt đầu với $u_n$, nhân với $x$, cộng $u_{n-1}$, nhân với $x$, $\ldots$, nhân với $x$, cộng $u_0$. Dạng tính toán này thường được gọi là "quy tắc Horner"; chúng ta đã thấy nó được sử dụng trong mối liên hệ với việc chuyển đổi cơ số ở Mục 4.4. Toàn bộ quá trình đòi hỏi $n$ phép nhân và $n$ phép cộng, trừ đi một phép cộng cho mỗi hệ số bằng không. Hơn nữa, không cần phải lưu trữ các kết quả từng phần, bởi vì mỗi đại lượng phát sinh trong quá trình tính toán đều được sử dụng ngay lập tức sau khi nó vừa được tính xong.

W. G. Horner đã đưa ra quy tắc này vào đầu thế kỷ mười chín [*Philosophical Transactions*, Royal Society of London **109** (1819), 308–335] trong mối liên hệ với một thủ tục tính nghiệm của đa thức. Sự nổi tiếng của phương pháp vừa nêu [xem J. L. Coolidge, *Mathematics of Great Amateurs* (Oxford, 1949), Chương 15] giải thích cho thực tế là tên của Horner đã được gắn liền với (2); nhưng thực ra Isaac Newton đã sử dụng cùng ý tưởng đó từ hơn 150 năm trước. Chẳng hạn, trong một công trình nổi tiếng có tựa đề *De Analysi per Æquationes Infinitas*, nguyên bản được viết vào năm 1669, Newton đã viết
$$
\overline{\overline{\overline{y - 4} \times y : + \,5} \times y : - \,12} \times y : + \,17
$$
cho đa thức $y^4 - 4y^3 + 5y^2 - 12y + 17$, khi minh họa cho điều mà về sau được biết đến như là phương pháp Newton để tìm nghiệm. Điều này thể hiện rõ ràng ý tưởng của (2), vì ông thường ký hiệu việc nhóm các biểu thức bằng cách sử dụng các gạch ngang và dấu hai chấm thay vì dấu ngoặc đơn. Newton đã sử dụng ý tưởng này trong nhiều năm ở các ghi chép chưa công bố. [Xem *The Mathematical Papers of Isaac Newton*, do D. T. Whiteside biên tập, **1** (1967), 490, 531; **2** (1968), 222.] Một cách độc lập, một phương pháp tương đương với phương pháp của Horner trên thực tế đã được sử dụng tại Trung Quốc vào thế kỷ 13 bởi Tần Cửu Thiều (Ch'in Chiu Shao) [xem Y. Mikami, *The Development of Mathematics in China and Japan* (1913), 73–77].

<!-- [Vol. 2 | Book Page 487 | PDF Page 499] -->
Nhiều sự tổng quát hóa của quy tắc Horner đã được đề xuất. Trước hết chúng ta hãy xét việc tính giá trị $u(z)$ khi $z$ là một số phức, trong khi các hệ số $u_k$ là thực. Cụ thể, khi $z = e^{i\theta} = \cos\theta + i\sin\theta$, đa thức $u(z)$ về bản chất là hai chuỗi Fourier,
$$
(u_0 + u_1 \cos\theta + \cdots + u_n \cos n\theta) + i(u_1 \sin\theta + \cdots + u_n \sin n\theta).
$$
Phép cộng và phép nhân phức hiển nhiên có thể được quy về một dãy các phép toán thông thường trên các số thực:
$$
\begin{array}{lll}
\text{thực} + \text{phức} & \text{đòi hỏi} & 1\text{ phép cộng} \\
\text{phức} + \text{phức} & \text{đòi hỏi} & 2\text{ phép cộng} \\
\text{thực} \times \text{phức} & \text{đòi hỏi} & 2\text{ phép nhân} \\
\text{phức} \times \text{phức} & \text{đòi hỏi} & 4\text{ phép nhân, } 2\text{ phép cộng} \\
& \multicolumn{1}{r}{\text{hoặc}} & 3\text{ phép nhân, } 5\text{ phép cộng}
\end{array}
$$
(Xem bài tập 41. Phép trừ ở đây được xem như thể tương đương với phép cộng.) Do đó quy tắc Horner (2) sử dụng hoặc $4n - 2$ phép nhân và $3n - 2$ phép cộng, hoặc $3n - 1$ phép nhân và $6n - 5$ phép cộng để tính giá trị $u(z)$ khi $z = x + iy$ là số phức. Thực ra $2n - 4$ phép cộng trong số này có thể được tiết kiệm, bởi vì mỗi lần chúng ta đều nhân với cùng một số $z$. Một thủ tục thay thế để tính giá trị $u(x + iy)$ là đặt
$$
\begin{alignedat}{4}
a_1 &= u_n, &\qquad b_1 &= u_{n-1}, &\qquad r &= x + x, &\qquad s &= x^2 + y^2; \\
a_j &= b_{j-1} + r a_{j-1}, &\qquad b_j &= u_{n-j} - s a_{j-1}, &\qquad 1 &< j \le n.
\end{alignedat}
\tag{3}
$$
Khi đó dễ dàng chứng minh bằng quy nạp rằng $u(z) = z a_n + b_n$. Sơ đồ này [*BIT* **5** (1965), 142; xem thêm G. Goertzel, *AMM* **65** (1958), 34–35] chỉ đòi hỏi $2n + 2$ phép nhân và $2n + 1$ phép cộng, nên nó là một sự cải tiến so với quy tắc Horner khi $n \ge 3$. Trong trường hợp chuỗi Fourier, khi $z = e^{i\theta}$, ta có $s = 1$, nên số lượng phép nhân giảm xuống còn $n + 1$. Bài học rút ra từ câu chuyện này là một lập trình viên giỏi không sử dụng một cách bừa bãi các tính năng số học phức được dựng sẵn của các ngôn ngữ lập trình bậc cao.

Hãy xét quá trình chia đa thức $u(x)$ cho $x - x_0$, sử dụng Thuật toán 4.6.1D để thu được $u(x) = (x - x_0)q(x) + r(x)$; ở đây $\deg(r) < 1$, nên $r(x)$ là một hằng số độc lập với $x$, và $u(x_0) = 0 \cdot q(x_0) + r = r$. Một sự khảo sát quá trình chia này tiết lộ rằng phép tính về bản chất giống hệt như quy tắc Horner để tính giá trị $u(x_0)$. Tương tự, nếu ta chia $u(z)$ cho đa thức $(z - z_0)(z - \bar{z}_0) = z^2 - 2x_0 z + x_0^2 + y_0^2$, phép tính thu được hóa ra lại tương đương với (3); ta thu được $u(z) = (z - z_0)(z - \bar{z}_0)q(z) + a_n z + b_n$, suy ra $u(z_0) = a_n z_0 + b_n$.

Tổng quát, nếu ta chia $u(x)$ cho $f(x)$ để thu được $u(x) = f(x)q(x) + r(x)$, và nếu $f(x_0) = 0$, ta có $u(x_0) = r(x_0)$; nhận xét này dẫn đến những sự tổng quát hóa xa hơn của quy tắc Horner. Chẳng hạn, ta có thể đặt $f(x) = x^2 - x_0^2$; điều này mang lại quy tắc Horner "bậc hai"
$$
\begin{aligned}
u(x) &= \bigl(\ldots (u_{2\lfloor n/2 \rfloor} x^2 + u_{2\lfloor n/2 \rfloor - 2})x^2 + \cdots\bigr)x^2 + u_0 \\
&\qquad + \bigl((\ldots (u_{2\lceil n/2 \rceil - 1} x^2 + u_{2\lceil n/2 \rceil - 3})x^2 + \cdots)x^2 + u_1\bigr)x.
\end{aligned}
\tag{4}
$$

<!-- [Vol. 2 | Book Page 488 | PDF Page 500] -->
Quy tắc bậc hai sử dụng $n + 1$ phép nhân và $n$ phép cộng (xem bài tập 5); vì vậy nó không phải là một sự cải tiến so với quy tắc Horner dưới góc độ này. Nhưng có ít nhất hai tình huống mà trong đó (4) tỏ ra hữu ích: Nếu chúng ta muốn tính giá trị của cả $u(x)$ lẫn $u(-x)$, cách tiếp cận này mang lại $u(-x)$ chỉ với một phép toán cộng thêm vào; hai giá trị có thể thu được với chi phí gần như chỉ bằng một giá trị. Hơn nữa, nếu chúng ta có một máy tính cho phép tính toán song song, hai dòng của (4) có thể được tính giá trị một cách độc lập, nhờ đó ta tiết kiệm được khoảng một nửa thời gian chạy.

Khi máy tính của chúng ta cho phép tính toán song song trên $k$ bộ số học cùng một lúc, một quy tắc Horner "bậc $k$" (thu được theo cách tương tự từ $f(x) = x^k - x_0^k$) có thể được sử dụng. Một phương pháp hấp dẫn khác dành cho tính toán song song đã được G. Estrin đề xuất [*Proc. Western Joint Computing Conf.* **17** (1960), 33–40]; với $n = 7$, phương pháp của Estrin là:
$$
\begin{array}{ccccc}
\text{Bộ xử lý 1} & \text{Bộ xử lý 2} & \text{Bộ xử lý 3} & \text{Bộ xử lý 4} & \text{Bộ xử lý 5} \\[4pt]
a_1 = u_7 x + u_6 & b_1 = u_5 x + u_4 & c_1 = u_3 x + u_2 & d_1 = u_1 x + u_0 & x^2 \\
a_2 = a_1 x^2 + b_1 & & c_2 = c_1 x^2 + d_1 & & x^4 \\
a_3 = a_2 x^4 + c_2 & & & &
\end{array}
$$
Ở đây $a_3 = u(x)$. Tuy nhiên, một phân tích thú vị của W. S. Dorn [*IBM J. Res. and Devel.* **6** (1962), 239–245] chỉ ra rằng những phương pháp này có thể thực sự không phải là một sự cải tiến so với quy tắc bậc hai, nếu mỗi bộ số học phải truy cập vào một bộ nhớ vốn chỉ giao tiếp với một bộ xử lý tại một thời điểm.

**Lập bảng giá trị đa thức.** Nếu chúng ta muốn tính giá trị một đa thức bậc $n$ tại nhiều điểm trong một cấp số cộng (tức là, nếu ta muốn tính $u(x_0)$, $u(x_0 + h)$, $u(x_0 + 2h)$, $\ldots$), quá trình này có thể được rút gọn về việc chỉ dùng phép cộng, sau một vài bước đầu tiên. Bởi vì nếu ta bắt đầu với một dãy số bất kỳ $(\alpha_0, \alpha_1, \ldots, \alpha_n)$ và áp dụng phép biến đổi
$$
\alpha_0 \leftarrow \alpha_0 + \alpha_1, \quad \alpha_1 \leftarrow \alpha_1 + \alpha_2, \quad \ldots, \quad \alpha_{n-1} \leftarrow \alpha_{n-1} + \alpha_n, \tag{5}
$$
ta thấy rằng $k$ lần áp dụng (5) sẽ mang lại
$$
\alpha_j^{(k)} = \binom{k}{0}\beta_j + \binom{k}{1}\beta_{j+1} + \binom{k}{2}\beta_{j+2} + \cdots, \qquad 0 \le j \le n,
$$
trong đó $\beta_j$ ký hiệu giá trị ban đầu của $\alpha_j$ và $\beta_j = 0$ với $j > n$. Cụ thể,
$$
\alpha_0^{(k)} = \binom{k}{0}\beta_0 + \binom{k}{1}\beta_1 + \cdots + \binom{k}{n}\beta_n \tag{6}
$$
là một đa thức bậc $n$ theo $k$. Bằng cách chọn các $\beta$ một cách thích hợp, như được chỉ ra trong bài tập 7, chúng ta có thể thiết lập mọi thứ sao cho đại lượng $\alpha_0^{(k)}$ này chính là giá trị mong muốn $u(x_0 + kh)$, với mọi $k$. Nói cách khác, mỗi lần thực hiện $n$ phép cộng trong (5) sẽ tạo ra giá trị kế tiếp của đa thức đã cho.

*Cảnh báo:* Các sai số làm tròn có thể tích lũy sau nhiều lần lặp lại (5), và một sai số trong $\alpha_j$ sẽ tạo ra một sai số tương ứng trong các hệ số của $x^0$, $\ldots$, $x^j$ ở đa thức đang được tính. Do đó các giá trị của các $\alpha$ cần được "làm mới" sau một số lượng lớn các bước lặp.

<!-- [Vol. 2 | Book Page 489 | PDF Page 501] -->
**Đạo hàm và đổi biến.** Đôi khi chúng ta muốn tìm các hệ số của $u(x + x_0)$, khi biết một hằng số $x_0$ và các hệ số của $u(x)$. Chẳng hạn, nếu $u(x) = 3x^2 + 2x - 1$, thì $u(x - 2) = 3x^2 - 10x + 7$. Điều này tương tự với một bài toán chuyển đổi cơ số, chuyển từ cơ số $x$ sang cơ số $x + 2$. Theo định lý Taylor, các hệ số mới được cho bởi các đạo hàm của $u(x)$ tại $x = x_0$, cụ thể là
$$
u(x + x_0) = u(x_0) + u'(x_0)x + \bigl(u''(x_0)/2!\bigr)x^2 + \cdots + \bigl(u^{(n)}(x_0)/n!\bigr)x^n, \tag{7}
$$
nên bài toán tương đương với việc tính giá trị $u(x)$ cùng tất cả các đạo hàm của nó.

Nếu ta viết $u(x) = q(x)(x - x_0) + r$, thì $u(x + x_0) = q(x + x_0)x + r$; vì vậy $r$ là hệ số tự do của $u(x + x_0)$, và bài toán quy về việc tìm các hệ số của $q(x + x_0)$, trong đó $q(x)$ là một đa thức đã biết có bậc $n - 1$. Như vậy thuật toán sau đây được gợi mở:

- **H1.** Đặt $v_j \leftarrow u_j$ với $0 \le j \le n$.
- **H2.** Với $k = 0, 1, \ldots, n - 1$ (theo thứ tự này), đặt $v_j \leftarrow v_j + x_0 v_{j+1}$ với $j = n - 1, \ldots, k + 1, k$ (theo thứ tự này). $\blacksquare$

Khi kết thúc bước H2, ta có $u(x + x_0) = v_n x^n + \cdots + v_1 x + v_0$. Thủ tục này từng là một phần chủ yếu trong phương pháp tìm nghiệm của Horner, và khi $k = 0$ nó chính xác là quy tắc (2) để tính giá trị $u(x_0)$.

Phương pháp của Horner đòi hỏi $(n^2 + n)/2$ phép nhân và $(n^2 + n)/2$ phép cộng; nhưng hãy lưu ý rằng nếu $x_0 = 1$ thì ta tránh được tất cả các phép nhân. May mắn thay, chúng ta có thể quy bài toán tổng quát về trường hợp $x_0 = 1$ bằng cách đưa vào tương đối ít phép nhân và phép chia:

- **S1.** Tính và lưu trữ các giá trị $x_0^2, \ldots, x_0^n$.
- **S2.** Đặt $v_j \leftarrow u_j x_0^j$ với $0 \le j \le n$. (Lúc này $v(x) = u(x_0 x)$.)
- **S3.** Thực hiện bước H2 nhưng với $x_0 = 1$. (Lúc này $v(x) = u\bigl(x_0(x + 1)\bigr) = u(x_0 x + x_0)$.)
- **S4.** Đặt $v_j \leftarrow v_j / x_0^j$ với $0 < j \le n$. (Lúc này $v(x) = u(x + x_0)$ đúng như mong muốn.) $\blacksquare$

Ý tưởng này, do M. Shaw và J. F. Traub đề xuất [*JACM* **21** (1974), 161–167], có cùng số lượng phép cộng và cùng tính ổn định số như phương pháp của Horner, nhưng nó chỉ cần $2n - 1$ phép nhân và $n - 1$ phép chia. Khoảng $\frac{1}{2}n$ phép nhân trong số này đến lượt mình lại có thể tránh được (xem bài tập 6).

Nếu chúng ta chỉ muốn một vài đạo hàm đầu tiên hoặc một vài đạo hàm cuối cùng, Shaw và Traub đã nhận thấy rằng có những cách thức xa hơn nữa để tiết kiệm thời gian. Chẳng hạn, nếu ta chỉ muốn tính giá trị $u(x)$ và $u'(x)$, ta có thể hoàn thành công việc với $2n - 1$ phép cộng và khoảng $n + \sqrt{2n}$ phép nhân/chia như sau:

- **D1.** Tính và lưu trữ các giá trị $x^2, x^3, \ldots, x^t, x^{2t}$, trong đó $t = \lceil \sqrt{n/2}\,\rceil$.
- **D2.** Đặt $v_j \leftarrow u_j x^{f(j)}$ với $0 \le j \le n$, trong đó $f(j) = t - 1 - ((n - 1 - j) \bmod 2t)$ với $0 \le j < n$, và $f(n) = t$.
- **D3.** Đặt $v_j \leftarrow v_j + v_{j+1} x^{g(j)}$ với $j = n - 1, \ldots, 1, 0$; ở đây $g(j) = 2t$ khi $n - 1 - j$ là một bội dương của $2t$, ngược lại $g(j) = 0$ và phép nhân với $x^{g(j)}$ không cần phải thực hiện.
- **D4.** Đặt $v_j \leftarrow v_j + v_{j+1} x^{g(j)}$ với $j = n - 1, \ldots, 2, 1$. Lúc này $v_0 / x^{f(0)} = u(x)$ và $v_1 / x^{f(1)} = u'(x)$. $\blacksquare$

<!-- [Vol. 2 | Book Page 490 | PDF Page 502] -->
**Làm thích nghi các hệ số.** Bây giờ chúng ta hãy quay trở lại bài toán ban đầu về việc tính giá trị một đa thức cho trước $u(x)$ càng nhanh càng tốt, tại các giá trị "ngẫu nhiên" của $x$. Tầm quan trọng của bài toán này một phần xuất phát từ thực tế là các hàm chuẩn như $\sin x$, $\cos x$, $e^x$, v.v., thường được tính bởi các chương trình con dựa trên việc tính giá trị của những đa thức nhất định; các đa thức như vậy được tính giá trị thường xuyên đến mức người ta rất mong muốn tìm ra cách thức nhanh nhất có thể để thực hiện phép tính.

Các đa thức tùy ý bậc năm trở lên có thể được tính giá trị với ít phép toán hơn so với mức mà quy tắc Horner đòi hỏi, nếu trước hết chúng ta "làm thích nghi" (adapt) hay "tiền điều kiện hóa" (precondition) các hệ số $u_0$, $u_1$, $\ldots$, $u_n$. Quá trình làm thích nghi này có thể bao gồm rất nhiều công sức, như sẽ được giải thích dưới đây; nhưng phép tính sơ bộ đó không hề lãng phí, bởi vì nó chỉ phải thực hiện một lần duy nhất trong khi đa thức sẽ được tính giá trị rất nhiều lần. Để xem các ví dụ về những đa thức "đã thích nghi" dành cho các hàm chuẩn, hãy tham khảo V. Y. Pan, *USSR Computational Math. and Math. Physics* **2** (1963), 137–146.

Trường hợp đơn giản nhất mà việc làm thích nghi các hệ số tỏ ra hữu ích xảy ra đối với một đa thức bậc bốn:
$$
u(x) = u_4 x^4 + u_3 x^3 + u_2 x^2 + u_1 x + u_0, \qquad u_4 \ne 0. \tag{8}
$$
Phương trình này có thể được viết lại dưới một dạng được đề xuất ban đầu bởi T. S. Motzkin,
$$
y = (x + \alpha_0)x + \alpha_1, \qquad u(x) = \bigl((y + x + \alpha_2)y + \alpha_3\bigr)\alpha_4, \tag{9}
$$
với các hệ số $\alpha_0$, $\alpha_1$, $\alpha_2$, $\alpha_3$, $\alpha_4$ đã được "làm thích nghi" một cách phù hợp. Phép tính trong sơ đồ này bao gồm ba phép nhân, năm phép cộng, và (trên một máy một thanh ghi tích lũy như `MIX`) một lệnh để lưu kết quả từng phần $y$ vào bộ nhớ tạm. So với quy tắc Horner, chúng ta đã đánh đổi một phép nhân lấy một phép cộng và một lệnh lưu trữ có thể cần đến. Ngay cả khoản tiết kiệm tương đối nhỏ này cũng đáng giá nếu đa thức cần được tính giá trị thường xuyên. (Tất nhiên, nếu thời gian cho phép nhân xấp xỉ bằng thời gian cho phép cộng, thì (9) không mang lại sự cải tiến nào; chúng ta sẽ thấy rằng một đa thức bậc bốn tổng quát luôn đòi hỏi ít nhất tám phép toán số học để tính giá trị của nó.)

Bằng cách đồng nhất các hệ số trong (8) và (9), ta thu được các công thức để tính các $\alpha_j$ theo các $u_k$:
$$
\begin{alignedat}{3}
\alpha_0 &= \tfrac{1}{2}(u_3/u_4 - 1), &\qquad \beta &= u_2/u_4 - \alpha_0(\alpha_0 + 1), &\qquad \alpha_1 &= u_1/u_4 - \alpha_0\beta, \\
\alpha_2 &= \beta - 2\alpha_1, &\qquad \alpha_3 &= u_0/u_4 - \alpha_1(\alpha_1 + \alpha_2), &\qquad \alpha_4 &= u_4.
\end{alignedat}
\tag{10}
$$
Một sơ đồ tương tự, tính giá trị một đa thức bậc bốn với cùng số bước như (9), xuất hiện trong bài tập 18; phương pháp thay thế này sẽ cho độ chính xác số lớn hơn so với (9) trong một số trường hợp nhất định, mặc dù nó lại cho độ chính xác kém hơn trong những trường hợp khác.

Các đa thức nảy sinh trong thực tế thường có hệ số cao nhất khá nhỏ, khiến cho phép chia cho $u_4$ trong (10) dẫn đến sự mất ổn định. Trong một trường hợp như vậy, người ta thường ưa chuộng việc thay thế $x$ bằng $|u_4|^{1/4}x$ như là bước đầu tiên, đưa (8) về một đa thức có hệ số cao nhất là $\pm 1$. Một phép biến đổi tương tự cũng áp dụng được cho các đa thức bậc cao hơn. Ý tưởng này là của C. T. Fike [*CACM* **10** (1967), 175–178], người đã trình bày một số ví dụ thú vị.

<!-- [Vol. 2 | Book Page 491 | PDF Page 503] -->
Mọi đa thức bậc năm đều có thể được tính giá trị bằng cách sử dụng bốn phép nhân, sáu phép cộng, và một phép lưu trữ, nhờ áp dụng quy tắc $u(x) = U(x)x + u_0$, trong đó $U(x) = u_5 x^4 + u_4 x^3 + u_3 x^2 + u_2 x + u_1$ được tính giá trị như trong (9). Một cách khác, ta có thể thực hiện việc tính giá trị với bốn phép nhân, năm phép cộng, và ba phép lưu trữ, nếu các phép tính có dạng
$$
y = (x + \alpha_0)^2, \qquad u(x) = \bigl(((y + \alpha_1)y + \alpha_2)(x + \alpha_3) + \alpha_4\bigr)\alpha_5. \tag{11}
$$
Việc xác định các $\alpha$ lần này đòi hỏi phải giải một phương trình bậc ba (xem bài tập 19).

Trên nhiều máy tính, số lượng các phép toán "lưu trữ" mà (11) đòi hỏi là nhỏ hơn $3$; chẳng hạn, ta có thể tính $(x + \alpha_0)^2$ mà không cần lưu trữ $x + \alpha_0$. Trên thực tế, hầu hết các máy tính ngày nay đều có nhiều hơn một thanh ghi số học dành cho các tính toán dấu phẩy động, nên ta có thể tránh hoàn toàn việc lưu trữ. Do sự đa dạng phong phú của các tính năng sẵn có cho số học trên các máy tính khác nhau, từ đây trở đi trong mục này chúng ta sẽ chỉ đếm các phép toán số học, chứ không đếm các phép toán lưu trữ và nạp một thanh ghi tích lũy. Các sơ đồ tính toán thường có thể được làm thích nghi với bất kỳ máy tính cụ thể nào theo một cách thức trực tiếp, sao cho cần rất ít các phép toán phụ trợ này; mặt khác, cần phải ghi nhớ rằng các chi phí phụ trội rất có thể làm lu mờ thực tế là chúng ta đang tiết kiệm được một hoặc hai phép nhân, đặc biệt là khi mã máy đang được sinh ra bởi một trình biên dịch không tối ưu hóa.

Một đa thức $u(x) = u_6 x^6 + \cdots + u_1 x + u_0$ bậc sáu luôn có thể được tính giá trị bằng cách sử dụng bốn phép nhân và bảy phép cộng, với sơ đồ
$$
\begin{gathered}
z = (x + \alpha_0)x + \alpha_1, \qquad w = (x + \alpha_2)z + \alpha_3, \\
u(x) = \bigl((w + z + \alpha_4)w + \alpha_5\bigr)\alpha_6.
\end{gathered}
\tag{12}
$$
[Xem D. E. Knuth, *CACM* **5** (1962), 595–599.] Điều này tiết kiệm được hai trong số sáu phép nhân mà quy tắc Horner đòi hỏi. Ở đây một lần nữa chúng ta lại phải giải một phương trình bậc ba: Vì $\alpha_6 = u_6$, ta có thể giả sử rằng $u_6 = 1$. Dưới giả thiết này, đặt
$$
\begin{gathered}
\beta_1 = (u_5 - 1)/2, \qquad \beta_2 = u_4 - \beta_1(\beta_1 + 1), \\
\beta_3 = u_3 - \beta_1\beta_2, \qquad \beta_4 = \beta_1 - \beta_2, \qquad \beta_5 = u_2 - \beta_1\beta_3.
\end{gathered}
$$
Gọi $\beta_6$ là một nghiệm thực của phương trình bậc ba
$$
2y^3 + (2\beta_4 - \beta_2 + 1)y^2 + (2\beta_5 - \beta_2\beta_4 - \beta_3)y + (u_1 - \beta_2\beta_5) = 0. \tag{13}
$$
(Phương trình này luôn có một nghiệm thực, vì đa thức ở vế trái tiến tới $+\infty$ khi $y$ dương lớn, và tiến tới $-\infty$ khi $y$ âm lớn; nó buộc phải nhận giá trị không ở đâu đó nằm giữa.) Bây giờ nếu ta định nghĩa
$$
\beta_7 = \beta_6^2 + \beta_4\beta_6 + \beta_5, \qquad \beta_8 = \beta_3 - \beta_6 - \beta_7,
$$
thì cuối cùng ta có
$$
\begin{alignedat}{3}
\alpha_0 &= \beta_2 - 2\beta_6, &\qquad \alpha_2 &= \beta_1 - \alpha_0, &\qquad \alpha_1 &= \beta_6 - \alpha_0\alpha_2, \\
\alpha_3 &= \beta_7 - \alpha_1\alpha_2, &\qquad \alpha_4 &= \beta_8 - \beta_7 - \alpha_1, &\qquad \alpha_5 &= u_0 - \beta_7\beta_8.
\end{alignedat}
\tag{14}
$$

<!-- [Vol. 2 | Book Page 492 | PDF Page 504] -->
Chúng ta có thể minh họa thủ tục này bằng một ví dụ tự tạo: Giả sử rằng ta muốn tính giá trị $x^6 + 13x^5 + 49x^4 + 33x^3 - 61x^2 - 37x + 3$. Ta thu được $\alpha_6 = 1$, $\beta_1 = 6$, $\beta_2 = 7$, $\beta_3 = -9$, $\beta_4 = -1$, $\beta_5 = -7$, và do đó ta bắt gặp phương trình bậc ba
$$
2y^3 - 8y^2 + 2y + 12 = 0. \tag{15}
$$
Phương trình này có $\beta_6 = 2$ là một nghiệm, và ta tiếp tục tìm được
$$
\begin{gathered}
\beta_7 = -5, \qquad \beta_8 = -6, \\
\alpha_0 = 3, \quad \alpha_2 = 3, \quad \alpha_1 = -7, \quad \alpha_3 = 16, \quad \alpha_4 = 6, \quad \alpha_5 = -27.
\end{gathered}
$$
Sơ đồ thu được do đó là
$$
z = (x + 3)x - 7, \qquad w = (x + 3)z + 16, \qquad u(x) = (w + z + 6)w - 27.
$$
Do một sự trùng hợp hoàn toàn ngẫu nhiên, đại lượng $x + 3$ xuất hiện hai lần ở đây, nên chúng ta đã tìm ra một phương pháp sử dụng ba phép nhân và sáu phép cộng.

Một phương pháp khác để xử lý các phương trình bậc sáu đã được V. Y. Pan đề xuất [*Problemy Kibernetiki* **5** (1961), 17–29]. Phương pháp của ông đòi hỏi nhiều hơn một phép toán cộng, nhưng nó chỉ bao gồm các phép toán hữu tỉ trong các bước sơ bộ; không cần phải giải bất kỳ phương trình bậc ba nào. Chúng ta có thể tiến hành như sau:
$$
\begin{gathered}
z = (x + \alpha_0)x + \alpha_1, \qquad w = z + x + \alpha_2, \\
u(x) = \bigl(((z - x + \alpha_3)w + \alpha_4)z + \alpha_5\bigr)\alpha_6.
\end{gathered}
\tag{16}
$$
Để xác định các $\alpha$, một lần nữa ta lại chia đa thức cho $u_6 = \alpha_6$ để $u(x)$ trở thành đa thức khởi một (monic). Khi đó có thể kiểm chứng được rằng $\alpha_0 = u_5/3$ và rằng
$$
\alpha_1 = (u_1 - \alpha_0 u_2 + \alpha_0^2 u_3 - \alpha_0^3 u_4 + 2\alpha_0^5)/(u_3 - 2\alpha_0 u_4 + 5\alpha_0^3). \tag{17}
$$
Lưu ý rằng phương pháp của Pan đòi hỏi mẫu số trong (17) không bị triệt tiêu. Nói cách khác, (16) chỉ có thể được sử dụng khi
$$
27u_3 u_6^2 - 18u_6 u_5 u_4 + 5u_5^3 \ne 0; \tag{18}
$$
trên thực tế, đại lượng này không nên nhỏ đến mức khiến cho $\alpha_1$ trở nên quá lớn. Một khi $\alpha_1$ đã được xác định, các $\alpha$ còn lại có thể được xác định từ các phương trình
$$
\begin{aligned}
\beta_1 &= 2\alpha_0, & \beta_2 &= u_4 - \alpha_0\beta_1 - \alpha_1, \\
\beta_3 &= u_3 - \alpha_0\beta_2 - \alpha_1\beta_1, & \beta_4 &= u_2 - \alpha_0\beta_3 - \alpha_1\beta_2, \\
\alpha_3 &= \tfrac{1}{2}\bigl(\beta_3 - (\alpha_0 - 1)\beta_2 + (\alpha_0 - 1)(\alpha_0^2 - 1)\bigr) - \alpha_1, \span\span \\
\alpha_2 &= \beta_2 - (\alpha_0^2 - 1) - \alpha_3 - 2\alpha_1, & \alpha_4 &= \beta_4 - (\alpha_2 + \alpha_1)(\alpha_3 + \alpha_1), \\
\alpha_5 &= u_0 - \alpha_1\beta_4.
\end{aligned}
\tag{19}
$$

Chúng ta đã thảo luận chi tiết các trường hợp bậc $n = 4$, $5$, $6$ bởi vì các giá trị nhỏ hơn của $n$ nảy sinh thường xuyên nhất trong các ứng dụng. Bây giờ chúng ta hãy xét một sơ đồ tính giá trị tổng quát cho các đa thức bậc $n$, một phương pháp bao gồm nhiều nhất là $\lfloor n/2 \rfloor + 2$ phép nhân và $n$ phép cộng.

<!-- [Vol. 2 | Book Page 493 | PDF Page 505] -->
**Định lý E.** *Mọi đa thức bậc $n$ (1) với các hệ số thực, $n \ge 3$, đều có thể được tính giá trị bằng sơ đồ*
$$
\begin{gathered}
y = x + c, \qquad w = y^2; \qquad z = \begin{cases}
(u_n y + \alpha_0)y + \beta_0, & n\text{ chẵn,} \\
u_n y + \beta_0, & n\text{ lẻ,}
\end{cases} \\
u(x) = \bigl(\ldots \bigl((z(w - \alpha_1) + \beta_1)(w - \alpha_2) + \beta_2\bigr) \ldots\bigr)(w - \alpha_m) + \beta_m,
\end{gathered}
\tag{20}
$$
*với các tham số thực phù hợp $c$, $\alpha_k$ và $\beta_k$, trong đó $m = \lceil n/2 \rceil - 1$. Trên thực tế, có thể chọn các tham số này sao cho $\beta_m = 0$.*

*Chứng minh.* Trước hết chúng ta hãy khảo sát những điều kiện mà dưới đó các $\alpha$ và $\beta$ có thể được chọn trong (20), nếu $c$ được cố định. Đặt
$$
p(x) = u(x - c) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0. \tag{21}
$$
Ta muốn chỉ ra rằng $p(x)$ có dạng $p_1(x)(x^2 - \alpha_m) + \beta_m$ với một đa thức $p_1(x)$ nào đó và các hằng số $\alpha_m$, $\beta_m$ nào đó. Nếu ta chia $p(x)$ cho $x^2 - \alpha_m$, ta có thể thấy rằng phần dư $\beta_m$ là một hằng số chỉ khi đa thức phụ trợ
$$
q(x) = a_{2m+1} x^m + a_{2m-1} x^{m-1} + \cdots + a_1, \tag{22}
$$
được lập từ mọi hệ số mang chỉ số lẻ của $p(x)$, là một bội của $x - \alpha_m$. Ngược lại, nếu $q(x)$ có $x - \alpha_m$ là một nhân tử, thì $p(x) = p_1(x)(x^2 - \alpha_m) + \beta_m$, với một hằng số $\beta_m$ nào đó có thể được xác định bằng phép chia.

Tương tự, ta muốn $p_1(x)$ có dạng $p_2(x)(x^2 - \alpha_{m-1}) + \beta_{m-1}$, và điều này cũng giống như nói rằng $q(x)/(x - \alpha_m)$ là một bội của $x - \alpha_{m-1}$; bởi vì nếu $q_1(x)$ là đa thức tương ứng với $p_1(x)$ giống như $q(x)$ tương ứng với $p(x)$, thì ta có $q_1(x) = q(x)/(x - \alpha_m)$. Tiếp tục theo cùng cách đó, ta thấy rằng các tham số $\alpha_1$, $\beta_1$, $\ldots$, $\alpha_m$, $\beta_m$ sẽ tồn tại khi và chỉ khi
$$
q(x) = a_{2m+1}(x - \alpha_1) \ldots (x - \alpha_m). \tag{23}
$$
Nói cách khác, hoặc $q(x)$ đồng nhất bằng không (và điều này chỉ có thể xảy ra khi $n$ chẵn), hoặc $q(x)$ là một đa thức bậc $m$ có tất cả các nghiệm đều là thực.

Bây giờ chúng ta có một sự kiện đáng ngạc nhiên được J. Eve khám phá [*Numer. Math.* **6** (1964), 17–21]: *Nếu $p(x)$ có ít nhất $n - 1$ nghiệm phức mà các phần thực của chúng đều không âm, hoặc đều không dương, thì đa thức tương ứng $q(x)$ đồng nhất bằng không hoặc có tất cả các nghiệm đều là thực.* (Xem bài tập 23.) Vì $u(x) = 0$ khi và chỉ khi $p(x + c) = 0$, ta chỉ đơn thuần cần chọn tham số $c$ đủ lớn sao cho ít nhất $n - 1$ nghiệm của $u(x) = 0$ có phần thực $\ge -c$, và (20) sẽ áp dụng được bất cứ khi nào $a_{n-1} = u_{n-1} - nc u_n \ne 0$.

Chúng ta cũng có thể xác định $c$ sao cho các điều kiện này được thỏa mãn và đồng thời $\beta_m = 0$. Trước hết $n$ nghiệm của $u(x) = 0$ được xác định. Nếu $a + bi$ là một nghiệm có phần thực lớn nhất hoặc nhỏ nhất, và nếu $b \ne 0$, hãy đặt $c = -a$ và $\alpha_m = -b^2$; khi đó $x^2 - \alpha_m$ là một nhân tử của $u(x - c)$. Nếu nghiệm có phần thực nhỏ nhất hoặc lớn nhất là số thực, nhưng nghiệm có phần thực nhỏ *thứ nhì* (hoặc lớn thứ nhì) là không thực, thì cùng phép biến đổi đó vẫn áp dụng được. Nếu hai nghiệm có phần thực nhỏ nhất (hoặc lớn nhất) đều là số thực, chúng có thể được biểu diễn dưới dạng $a - b$ và $a + b$ tương ứng; hãy đặt $c = -a$ và $\alpha_m = b^2$. Một lần nữa $x^2 - \alpha_m$ lại là một nhân tử của $u(x - c)$. (Vẫn còn những giá trị khác

<!-- [Vol. 2 | Book Page 494 | PDF Page 506] -->
của $c$ thường có thể dùng được; xem bài tập 24.) Hệ số $a_{n-1}$ sẽ khác không đối với ít nhất một trong các phương án này, trừ phi $q(x)$ đồng nhất bằng không. $\blacksquare$

Lưu ý rằng phương pháp chứng minh này thường cho ít nhất hai giá trị của $c$, và chúng ta cũng có cơ hội hoán vị $\alpha_1$, $\ldots$, $\alpha_{m-1}$ theo $(m - 1)!$ cách. Một số phương án trong số này có thể mang lại độ chính xác số đáng mong muốn hơn những phương án khác.

Các câu hỏi về độ chính xác số tất nhiên không nảy sinh khi chúng ta làm việc với các số nguyên modulo $m$ thay vì với các số thực. Sơ đồ (9) hoạt động với $n = 4$ khi $m$ nguyên tố cùng nhau với $2u_4$, và (16) hoạt động với $n = 6$ khi $m$ nguyên tố cùng nhau với $6u_6$ và với mẫu số của (17). Bài tập 44 chỉ ra rằng $n/2 + O(\log n)$ phép nhân và $O(n)$ phép cộng là đủ cho bất kỳ đa thức khởi một bậc $n$ nào theo modulo $m$ bất kỳ.

**\*Chuỗi đa thức.** Bây giờ chúng ta hãy xét các câu hỏi về tính tối ưu. Đâu là những sơ đồ *tốt nhất có thể* để tính giá trị các đa thức có bậc khác nhau, xét theo số lượng phép toán số học tối thiểu có thể? Câu hỏi này được phân tích lần đầu tiên bởi A. M. Ostrowski trong trường hợp không cho phép làm thích nghi sơ bộ các hệ số [*Studies in Mathematics and Mechanics Presented to R. von Mises* (New York: Academic Press, 1954), 40–48], và bởi T. S. Motzkin trong trường hợp các hệ số được làm thích nghi [xem *Bull. Amer. Math. Soc.* **61** (1955), 163].

Để khảo sát câu hỏi này, chúng ta có thể mở rộng khái niệm chuỗi cộng của Mục 4.6.3 sang khái niệm *chuỗi đa thức* (polynomial chains). Một chuỗi đa thức là một dãy có dạng
$$
x = \lambda_0, \quad \lambda_1, \quad \ldots, \quad \lambda_r = u(x), \tag{24}
$$
trong đó $u(x)$ là một đa thức nào đó theo $x$, và với $1 \le i \le r$
$$
\begin{alignedat}{2}
\text{hoặc }\lambda_i &= (\pm \lambda_j) \circ \lambda_k, &\qquad 0 &\le j, k < i, \\
\text{hoặc }\lambda_i &= \alpha_j \circ \lambda_k, &\qquad 0 &\le k < i.
\end{alignedat}
\tag{25}
$$
Ở đây "$\circ$" ký hiệu một trong ba phép toán "$+$", "$-$", hoặc "$\times$", và $\alpha_j$ ký hiệu một đại lượng gọi là tham số. Các bước thuộc loại thứ nhất được gọi là *các bước chuỗi* (chain steps), và các bước thuộc loại thứ hai được gọi là *các bước tham số* (parameter steps). Chúng ta sẽ giả sử rằng một tham số $\alpha_j$ khác nhau được sử dụng trong mỗi bước tham số; nếu có $s$ bước tham số, chúng sẽ bao gồm $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ theo đúng thứ tự này.

Từ đó suy ra rằng đa thức $u(x)$ ở cuối chuỗi có dạng
$$
u(x) = q_n x^n + \cdots + q_1 x + q_0, \tag{26}
$$
trong đó $q_n$, $\ldots$, $q_1$, $q_0$ là các đa thức theo $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ với các hệ số nguyên. Chúng ta sẽ diễn giải các tham số $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ như là các số thực, và do đó chúng ta sẽ tự giới hạn mình vào việc xét sự tính giá trị của các đa thức với hệ số thực. *Tập kết quả* (result set) $R$ của một chuỗi đa thức được định nghĩa là tập hợp tất cả các véc-tơ $(q_n, \ldots, q_1, q_0)$ gồm các số thực xuất hiện khi $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ nhận một cách độc lập mọi giá trị thực có thể.

Nếu ứng với mỗi cách chọn $t + 1$ số nguyên phân biệt $j_0$, $\ldots$, $j_t \in \{0, 1, \ldots, n\}$ đều tồn tại một đa thức nhiều biến khác không $f_{j_0\ldots j_t}$ với các hệ số nguyên sao cho $f_{j_0\ldots j_t}(q_{j_0}, \ldots, q_{j_t}) = 0$ với mọi $(q_n, \ldots, q_1, q_0)$ thuộc $R$, thì ta hãy nói rằng tập kết quả

<!-- [Vol. 2 | Book Page 495 | PDF Page 507] -->
$R$ có *nhiều nhất là $t$ bậc tự do*, và rằng chuỗi (24) có nhiều nhất là $t$ bậc tự do. Ta cũng nói rằng chuỗi (24) *tính* một đa thức cho trước $u(x) = u_n x^n + \cdots + u_1 x + u_0$ nếu $(u_n, \ldots, u_1, u_0)$ nằm trong $R$. Từ đó suy ra rằng một chuỗi đa thức có nhiều nhất $n$ bậc tự do không thể tính được tất cả các đa thức bậc $n$ (xem bài tập 27).

Để làm ví dụ về một chuỗi đa thức, hãy xét chuỗi sau đây tương ứng với Định lý E, khi $n$ lẻ:
$$
\left.
\begin{aligned}
\lambda_0 &= x \\
\lambda_1 &= \alpha_1 + \lambda_0 \\
\lambda_2 &= \lambda_1 \times \lambda_1 \\
\lambda_3 &= \alpha_2 \times \lambda_1 \\
\lambda_{1+3i} &= \alpha_{1+2i} + \lambda_{3i} \\
\lambda_{2+3i} &= \alpha_{2+2i} + \lambda_2 \\
\lambda_{3+3i} &= \lambda_{1+3i} \times \lambda_{2+3i}
\end{aligned}
\quad\right\}\quad 1 \le i < n/2. \tag{27}
$$
Có $\lfloor n/2 \rfloor + 2$ phép nhân và $n$ phép cộng; $\lfloor n/2 \rfloor + 1$ bước chuỗi và $n + 1$ bước tham số. Theo Định lý E, tập kết quả $R$ bao hàm tập hợp tất cả các $(u_n, \ldots, u_1, u_0)$ với $u_n \ne 0$, nên (27) tính được tất cả các đa thức bậc $n$. Chúng ta không thể chứng minh rằng $R$ có nhiều nhất $n$ bậc tự do, bởi vì tập kết quả có $n + 1$ thành phần độc lập.

*Một chuỗi đa thức với $s$ bước tham số có nhiều nhất là $s$ bậc tự do.* Theo một nghĩa nào đó, điều này là hiển nhiên: Chúng ta không thể tính một hàm có $t$ bậc tự do bằng cách sử dụng ít hơn $t$ tham số tùy ý. Nhưng sự thật trực quan này không dễ chứng minh một cách hình thức; chẳng hạn, có những hàm liên tục ("các đường cong lấp đầy không gian") ánh xạ đường thẳng thực lên một mặt phẳng, và những hàm như vậy ánh xạ một tham số đơn lẻ thành hai tham số độc lập. Phục vụ cho mục đích của chúng ta, ta cần kiểm chứng rằng không một hàm đa thức nào với hệ số nguyên có thể có một tính chất như vậy; một phép chứng minh xuất hiện trong bài tập 28.

Khi đã có sự kiện này, chúng ta có thể tiến hành chứng minh các kết quả mà mình tìm kiếm:

**Định lý M** (T. S. Motzkin, 1954). *Một chuỗi đa thức với $m > 0$ phép nhân có nhiều nhất là $2m$ bậc tự do.*

*Chứng minh.* Gọi $\mu_1$, $\mu_2$, $\ldots$, $\mu_m$ là các $\lambda_i$ của chuỗi vốn là các phép toán nhân. Khi đó
$$
\mu_i = S_{2i-1} \times S_{2i} \quad\text{với } 1 \le i \le m \qquad\text{và}\qquad u(x) = S_{2m+1}, \tag{28}
$$
trong đó mỗi $S_j$ là một tổng nào đó của các $\mu$, các $x$, và các $\alpha$. Viết $S_j = T_j + \beta_j$, trong đó $T_j$ là một tổng của các $\mu$ và các $x$ còn $\beta_j$ là một tổng của các $\alpha$.

Bây giờ $u(x)$ biểu diễn được như là một đa thức theo $x$, $\beta_1$, $\ldots$, $\beta_{2m+1}$ với các hệ số nguyên. Vì các $\beta$ biểu diễn được như là các hàm tuyến tính của $\alpha_1$, $\ldots$, $\alpha_s$, nên tập hợp các giá trị được biểu diễn bởi mọi giá trị thực của $\beta_1$, $\ldots$, $\beta_{2m+1}$ chứa tập kết quả của chuỗi. Do đó có nhiều nhất là $2m + 1$ bậc tự do; con số này có thể được cải thiện thành $2m$ khi $m > 0$, như được chỉ ra trong bài tập 30. $\blacksquare$

<!-- [Vol. 2 | Book Page 496 | PDF Page 508] -->
Một ví dụ về phép dựng trong chứng minh của Định lý M xuất hiện ở bài tập 25. Một kết quả tương tự có thể được chứng minh đối với các phép cộng:

**Định lý A** (É. G. Belaga, 1958). *Một chuỗi đa thức chứa $q$ phép cộng và phép trừ có nhiều nhất là $q + 1$ bậc tự do.*

*Chứng minh.* [*Problemy Kibernetiki* **5** (1961), 7–15.] Gọi $\kappa_1$, $\ldots$, $\kappa_q$ là các $\lambda_i$ của chuỗi tương ứng với các phép toán cộng hoặc trừ. Khi đó
$$
\kappa_i = \pm T_{2i-1} \pm T_{2i} \quad\text{với } 1 \le i \le q \qquad\text{và}\qquad u(x) = T_{2q+1}, \tag{29}
$$
trong đó mỗi $T_j$ là một tích của các $\kappa$, các $x$, và các $\alpha$. Ta có thể viết $T_j = A_j B_j$, trong đó $A_j$ là một tích của các $\alpha$ còn $B_j$ là một tích của các $\kappa$ và các $x$. Phép biến đổi sau đây giờ có thể được thực hiện lên chuỗi, lần lượt với $i = 1$, $2$, $\ldots$, $q$: Đặt $\beta_i = A_{2i} / A_{2i-1}$, sao cho $\kappa_i = A_{2i-1}(\pm B_{2i-1} \pm \beta_i B_{2i})$. Sau đó đổi $\kappa_i$ thành $\pm B_{2i-1} \pm \beta_i B_{2i}$, và thay thế mỗi lần xuất hiện của $\kappa_i$ trong các công thức về sau $T_{2i+1}$, $T_{2i+2}$, $\ldots$, $T_{2q+1}$ bằng $A_{2i-1}\kappa_i$. (Sự thay thế này có thể làm thay đổi giá trị của $A_{2i+1}$, $A_{2i+2}$, $\ldots$, $A_{2q+1}$.)

Sau khi phép biến đổi đã được thực hiện cho mọi $i$, hãy đặt $\beta_{q+1} = A_{2q+1}$; khi đó $u(x)$ có thể được biểu diễn như một đa thức theo $\beta_1$, $\ldots$, $\beta_{q+1}$, và $x$, với các hệ số nguyên. Chúng ta đã gần như sẵn sàng để hoàn tất phép chứng minh, nhưng ta phải cẩn thận bởi vì các đa thức thu được khi $\beta_1$, $\ldots$, $\beta_{q+1}$ biến thiên khắp mọi giá trị thực có thể không bao hàm tất cả các đa thức biểu diễn được bởi chuỗi ban đầu (xem bài tập 26); có khả năng xảy ra $A_{2i-1} = 0$, đối với một số giá trị của các $\alpha$, và điều này làm cho $\beta_i$ không xác định.

Để hoàn tất phép chứng minh, chúng ta hãy nhận xét rằng tập kết quả $R$ của chuỗi ban đầu có thể được viết thành $R = R_1 \cup R_2 \cup \cdots \cup R_q \cup R'$, trong đó $R_i$ là tập hợp các véc-tơ kết quả khả dĩ khi $A_{2i-1} = 0$, và trong đó $R'$ là tập hợp các véc-tơ kết quả khả dĩ khi tất cả các $\alpha$ đều khác không. Phần thảo luận ở trên chứng minh rằng $R'$ có nhiều nhất là $q + 1$ bậc tự do. Nếu $A_{2i-1} = 0$, thì $T_{2i-1} = 0$, nên bước cộng $\kappa_i$ có thể được lược bỏ để thu được một chuỗi khác tính tập kết quả $R_i$; bằng quy nạp ta thấy rằng mỗi $R_i$ có nhiều nhất là $q$ bậc tự do. Suy ra theo bài tập 29, $R$ có nhiều nhất là $q + 1$ bậc tự do. $\blacksquare$

**Định lý C.** *Nếu một chuỗi đa thức (24) tính tất cả các đa thức bậc $n$ dạng $u(x) = u_n x^n + \cdots + u_0$, với $n \ge 2$ nào đó, thì nó bao gồm ít nhất $\lfloor n/2 \rfloor + 1$ phép nhân và ít nhất $n$ phép cộng-trừ.*

*Chứng minh.* Giả sử có $m$ bước nhân. Theo Định lý M, chuỗi có nhiều nhất là $2m$ bậc tự do, nên $2m \ge n + 1$. Tương tự, theo Định lý A có $\ge n$ phép cộng-trừ. $\blacksquare$

Định lý này phát biểu rằng không một phương pháp *đơn lẻ* nào có ít hơn $\lfloor n/2 \rfloor + 1$ phép nhân hoặc ít hơn $n$ phép cộng lại có thể tính giá trị tất cả các đa thức bậc $n$ khả dĩ. Kết quả của bài tập 29 cho phép chúng ta làm mạnh thêm điều này và khẳng định rằng không một họ hữu hạn các chuỗi đa thức như vậy nào là đủ cho mọi đa thức của một bậc cho trước. Một số đa thức đặc biệt tất nhiên có thể được tính giá trị hiệu quả hơn; tất cả những gì chúng ta thực sự đã chứng minh là các đa thức mà các hệ số của chúng *độc lập đại số*, theo nghĩa là chúng không thỏa mãn bất kỳ phương trình đa thức không tầm thường nào,

<!-- [Vol. 2 | Book Page 497 | PDF Page 509] -->
đòi hỏi $\lfloor n/2 \rfloor + 1$ phép nhân và $n$ phép cộng. Đáng tiếc là các hệ số mà chúng ta xử lý trong máy tính lại luôn là các số hữu tỉ, nên các định lý ở trên không thực sự áp dụng được; trên thực tế, bài tập 42 chỉ ra rằng chúng ta luôn có thể xoay xở chỉ với $O(\sqrt{n}\,)$ phép nhân (và một số lượng phép cộng có thể khổng lồ). Dưới góc độ thực tiễn, các cận của Định lý C áp dụng cho "hầu hết tất cả" các hệ số, và chúng dường như áp dụng cho mọi sơ đồ tính giá trị hợp lý. Hơn nữa, người ta có thể thu được các cận dưới tương ứng với các cận của Định lý C ngay cả trong trường hợp hữu tỉ: Bằng cách làm mạnh thêm các phép chứng minh ở trên, V. Strassen đã chỉ ra, chẳng hạn, rằng đa thức
$$
u(x) = \sum_{k=0}^n 2^{2^{k n^3}} x^k \tag{30}
$$
không thể được tính giá trị bởi bất kỳ chuỗi đa thức nào có độ dài $< n^2/\lg n$ trừ phi chuỗi đó có ít nhất $\frac{1}{2}n - 2$ phép nhân và $n - 4$ phép cộng [*SICOMP* **3** (1974), 128–149]. Các hệ số của (30) là rất lớn; nhưng cũng có thể tìm được các đa thức mà các hệ số của chúng chỉ là các số $0$ và $1$, sao cho mọi chuỗi đa thức tính chúng đều bao gồm ít nhất $\sqrt{n}/(4 \lg n)$ phép nhân chuỗi, với mọi $n$ đủ lớn, ngay cả khi các tham số $\alpha_j$ được phép là các số phức tùy ý. [Xem R. J. Lipton, *SICOMP* **7** (1978), 61–69; C.-P. Schnorr, *Lecture Notes in Comp. Sci.* **53** (1977), 135–147.] Jean-Paul van de Wiele đã chỉ ra rằng việc tính giá trị những đa thức $0$–$1$ nhất định đòi hỏi tổng cộng ít nhất $cn / \log n$ phép toán số học, với một $c > 0$ nào đó [*FOCS* **19** (1978), 159–165].

Một khoảng cách vẫn còn tồn tại giữa các cận dưới của Định lý C và số lượng phép toán thực tế được biết là có thể đạt tới, ngoại trừ trong trường hợp tầm thường $n = 2$. Định lý E cho $\lfloor n/2 \rfloor + 2$ phép nhân, chứ không phải $\lfloor n/2 \rfloor + 1$, mặc dù nó thực sự đạt được số lượng phép cộng tối thiểu. Các phương pháp đặc biệt của chúng ta cho $n = 4$ và $n = 6$ có số lượng phép nhân tối thiểu, nhưng lại dư ra một phép cộng. Khi $n$ lẻ, không khó để chứng minh rằng các cận dưới của Định lý C không thể đạt được đồng thời cho cả phép nhân lẫn phép cộng; xem bài tập 33. Với $n = 3$, $5$, và $7$, có thể chỉ ra rằng ít nhất $\lfloor n/2 \rfloor + 2$ phép nhân là cần thiết. Các bài tập 35 và 36 chỉ ra rằng các cận dưới của Định lý C không thể cùng đạt được khi $n = 4$ hoặc $n = 6$; như vậy các phương pháp mà chúng ta đã thảo luận là tốt nhất có thể, với $n < 8$. Khi $n$ chẵn, Motzkin đã chứng minh rằng $\lfloor n/2 \rfloor + 1$ phép nhân là đủ, nhưng phép dựng của ông bao gồm một số lượng không xác định các phép cộng (xem bài tập 39). Một sơ đồ tối ưu cho $n = 8$ đã được tìm ra bởi V. Y. Pan, người đã chỉ ra rằng $n + 1$ phép cộng là cần và đủ cho trường hợp này khi có $\lfloor n/2 \rfloor + 1$ phép nhân; ông cũng đã chỉ ra rằng $\lfloor n/2 \rfloor + 1$ phép nhân và $n + 2$ phép cộng sẽ là đủ cho mọi $n \ge 10$ chẵn. Bài báo của Pan [*STOC* **10** (1978), 162–172] cũng thiết lập số lượng tối thiểu chính xác các phép nhân và phép cộng cần thiết khi các phép tính được thực hiện hoàn toàn với các số phức thay vì số thực, cho mọi bậc $n$. Bài tập 40 thảo luận tình huống thú vị nảy sinh đối với các giá trị lẻ của $n \ge 9$.

Rõ ràng là những kết quả mà chúng ta vừa thu được về các chuỗi cho đa thức một biến có thể được mở rộng mà không gặp khó khăn gì sang các đa thức nhiều biến.

<!-- [Vol. 2 | Book Page 498 | PDF Page 510] -->
Chẳng hạn, nếu chúng ta muốn tìm một sơ đồ tối ưu cho việc tính giá trị đa thức *mà không có* sự làm thích nghi các hệ số, ta có thể xem $u(x)$ như là một đa thức theo $n + 2$ biến $x$, $u_n$, $\ldots$, $u_1$, $u_0$; bài tập 38 chỉ ra rằng $n$ phép nhân và $n$ phép cộng là cần thiết trong trường hợp này. Thực vậy, A. Borodin [*Theory of Machines and Computations*, do Z. Kohavi và A. Paz biên tập (New York: Academic Press, 1971), 45–58] đã chứng minh rằng quy tắc Horner (2) về bản chất là cách *duy nhất* để tính $u(x)$ trong $2n$ phép toán mà không cần tiền điều kiện hóa.

Với những biến thể nhỏ, các phương pháp ở trên có thể được mở rộng sang các chuỗi bao gồm cả phép chia, tức là sang các hàm hữu tỉ cũng như các đa thức. Kỳ lạ thay, dạng tương tự phân số liên tục của quy tắc Horner giờ đây hóa ra lại là tối ưu dưới góc độ đếm số phép toán, nếu tốc độ nhân và chia là bằng nhau, ngay cả khi cho phép tiền điều kiện hóa (xem bài tập 37).

Đôi khi phép chia lại tỏ ra hữu ích trong quá trình tính giá trị các đa thức, mặc dù các đa thức chỉ được định nghĩa theo phép nhân và phép cộng; chúng ta đã thấy những ví dụ về điều này trong các thuật toán Shaw–Traub cho đạo hàm đa thức. Một ví dụ khác là đa thức
$$
x^n + \cdots + x + 1;
$$
vì đa thức này có thể được viết thành $(x^{n+1} - 1)/(x - 1)$, ta có thể tính giá trị của nó với $l(n + 1)$ phép nhân (xem Mục 4.6.3), hai phép trừ, và một phép chia, trong khi các kỹ thuật tránh phép chia dường như đòi hỏi số lượng phép toán nhiều gấp khoảng ba lần (xem bài tập 43).

**Các đa thức nhiều biến đặc biệt.** *Định thức* (determinant) của một ma trận $n \times n$ có thể được xem là một đa thức theo $n^2$ biến $x_{ij}$, $1 \le i, j \le n$. Nếu $x_{11} \ne 0$, ta có
$$
\det\begin{pmatrix}
x_{11} & x_{12} & \dots & x_{1n} \\
x_{21} & x_{22} & \dots & x_{2n} \\
x_{31} & x_{32} & \dots & x_{3n} \\
\vdots & \vdots & & \vdots \\
x_{n1} & x_{n2} & \dots & x_{nn}
\end{pmatrix} = x_{11} \det\begin{pmatrix}
x_{22} - (x_{21}/x_{11})x_{12} & \dots & x_{2n} - (x_{21}/x_{11})x_{1n} \\
x_{32} - (x_{31}/x_{11})x_{12} & \dots & x_{3n} - (x_{31}/x_{11})x_{1n} \\
\vdots & & \vdots \\
x_{n2} - (x_{n1}/x_{11})x_{12} & \dots & x_{nn} - (x_{n1}/x_{11})x_{1n}
\end{pmatrix}. \tag{31}
$$
Định thức của một ma trận $n \times n$ do đó có thể được tính bằng cách tính định thức của một ma trận $(n - 1) \times (n - 1)$ và thực hiện thêm $(n - 1)^2 + 1$ phép nhân, $(n - 1)^2$ phép cộng, và $n - 1$ phép chia. Vì một định thức $2 \times 2$ có thể được tính với hai phép nhân và một phép cộng, ta thấy rằng định thức của hầu hết mọi ma trận (cụ thể là những ma trận mà không cần đến phép chia cho không nào) có thể được tính với nhiều nhất là $(2n^3 - 3n^2 + 7n - 6)/6$ phép nhân, $(2n^3 - 3n^2 + n)/6$ phép cộng, và $(n^2 - n - 2)/2$ phép chia.

Khi số không xuất hiện, định thức thậm chí còn dễ tính hơn nữa. Chẳng hạn, nếu $x_{11} = 0$ nhưng $x_{21} \ne 0$, ta có
$$
\det\begin{pmatrix}
0 & x_{12} & \dots & x_{1n} \\
x_{21} & x_{22} & \dots & x_{2n} \\
x_{31} & x_{32} & \dots & x_{3n} \\
\vdots & \vdots & & \vdots \\
x_{n1} & x_{n2} & \dots & x_{nn}
\end{pmatrix} = -x_{21} \det\begin{pmatrix}
x_{12} & \dots & x_{1n} \\
x_{32} - (x_{31}/x_{21})x_{22} & \dots & x_{3n} - (x_{31}/x_{21})x_{2n} \\
\vdots & & \vdots \\
x_{n2} - (x_{n1}/x_{21})x_{22} & \dots & x_{nn} - (x_{n1}/x_{21})x_{2n}
\end{pmatrix}. \tag{32}
$$

<!-- [Vol. 2 | Book Page 499 | PDF Page 511] -->
Ở đây việc quy về một định thức $(n - 1) \times (n - 1)$ tiết kiệm được $n - 1$ phép nhân và $n - 1$ phép cộng được sử dụng trong (31), bù đắp cho công việc quản lý sổ sách bổ sung cần thiết để nhận diện trường hợp này. Như vậy mọi định thức đều có thể được tính giá trị với xấp xỉ $\frac{2}{3}n^3$ phép toán số học (kể cả phép chia); điều này thật đáng kinh ngạc, bởi vì nó là một đa thức có tới $n!$ số hạng và $n$ biến trong mỗi số hạng.

Nếu chúng ta muốn tính định thức của một ma trận có các phần tử *nguyên*, thủ tục của (31) và (32) dường như kém hấp dẫn vì nó đòi hỏi số học hữu tỉ. Tuy nhiên, ta có thể sử dụng phương pháp đó để tính định thức $\bmod p$, với bất kỳ số nguyên tố $p$ nào, vì phép chia $\bmod p$ là khả thi (bài tập 4.5.2–16). Nếu điều này được thực hiện cho đủ nhiều số nguyên tố, giá trị chính xác của định thức có thể được tìm thấy như đã giải thích trong Mục 4.3.2, bởi vì bất đẳng thức Hadamard 4.6.1–(25) cung cấp một cận trên cho độ lớn.

Các hệ số của *đa thức đặc trưng* (characteristic polynomial) $\det(xI - X)$ của một ma trận $n \times n$ $X$ cũng có thể được tính trong $O(n^3)$ bước; xem J. H. Wilkinson, *The Algebraic Eigenvalue Problem* (Oxford: Clarendon Press, 1965), 353–355, 410–411. Bài tập 70 thảo luận một phương pháp thú vị không dùng phép chia bao gồm $O(n^4)$ bước.

*Định thức dương* (permanent) của một ma trận là một đa thức rất giống với định thức; sự khác biệt duy nhất là tất cả các hệ số khác không của nó đều bằng $+1$. Như vậy ta có
$$
\operatorname{per}\begin{pmatrix}
x_{11} & \dots & x_{1n} \\
\vdots & & \vdots \\
x_{n1} & \dots & x_{nn}
\end{pmatrix} = \sum x_{1j_1} x_{2j_2} \ldots x_{nj_n}, \tag{33}
$$
 lấy tổng trên mọi hoán vị $j_1 j_2 \ldots j_n$ của $\{1, 2, \ldots, n\}$. Có vẻ như hàm này hẳn phải dễ tính hơn cả người anh em họ trông phức tạp hơn của nó, thế nhưng người ta lại chưa biết một cách thức nào để tính giá trị định thức dương hiệu quả như định thức. Các bài tập 9 và 10 chỉ ra rằng ít hơn đáng kể so với $n!$ phép toán sẽ là đủ, với $n$ lớn, nhưng thời gian thực thi của tất cả các phương pháp đã biết vẫn tăng theo hàm mũ theo kích thước của ma trận. Trên thực tế, Leslie G. Valiant đã chỉ ra rằng việc tính định thức dương của một ma trận $0$–$1$ cho trước cũng khó ngang với việc đếm số lượng các tính toán chấp nhận của một máy Turing đơn định thời gian đa thức, nếu ta bỏ qua các nhân tử đa thức trong thời gian chạy của phép tính. Do đó một thuật toán tính giá trị trong thời gian đa thức cho định thức dương sẽ kéo theo hệ quả là hàng loạt bài toán nổi tiếng khác vốn lâu nay chống lại các lời giải hiệu quả cũng sẽ giải được trong thời gian đa thức. Mặt khác, Valiant đã chứng minh rằng định thức dương của một ma trận nguyên $n \times n$ có thể được tính giá trị theo modulo $2^k$ trong $O(n^{4k-3})$ bước với mọi $k \ge 2$. [Xem *Theoretical Comp. Sci.* **8** (1979), 189–201.]

Một phép toán cơ bản khác liên quan đến các ma trận tất nhiên là *phép nhân ma trận*: Nếu $X = (x_{ij})$ là một ma trận $m \times n$, $Y = (y_{jk})$ là một ma trận $n \times s$, và $Z = (z_{ik})$ là một ma trận $m \times s$, thì công thức $Z = XY$ có nghĩa là
$$
z_{ik} = \sum_{j=1}^n x_{ij} y_{jk}, \qquad 1 \le i \le m, \qquad 1 \le k \le s. \tag{34}
$$
Phương trình này có thể được xem như là việc tính đồng thời $ms$ đa thức theo $mn + ns$ biến; mỗi đa thức là "tích vô hướng" của hai véc-tơ $n$-thành phần.

<!-- [Vol. 2 | Book Page 500 | PDF Page 512] -->
Một phép tính trực tiếp sẽ bao gồm $mns$ phép nhân và $ms(n - 1)$ phép cộng; nhưng S. Winograd đã khám phá ra vào năm 1967 rằng có một cách để đánh đổi khoảng một nửa số phép nhân lấy các phép cộng:
$$
\begin{gathered}
z_{ik} = \sum_{1 \le j \le n/2} (x_{i,2j} + y_{2j-1,k})(x_{i,2j-1} + y_{2j,k}) - a_i - b_k + x_{in} y_{nk}[n\text{ lẻ}]; \\
a_i = \sum_{1 \le j \le n/2} x_{i,2j} x_{i,2j-1}; \qquad b_k = \sum_{1 \le j \le n/2} y_{2j-1,k} y_{2j,k}.
\end{gathered}
\tag{35}
$$
Sơ đồ này sử dụng $\lceil n/2 \rceil ms + \lfloor n/2 \rfloor (m + s)$ phép nhân và $(n + 2)ms + (\lfloor n/2 \rfloor - 1)(ms + m + s)$ phép cộng hoặc phép trừ; tổng số phép toán đã tăng lên đôi chút, nhưng số lượng phép nhân đã giảm đi khoảng một nửa. [Xem *IEEE Trans.* **C-17** (1968), 693–694.] Phép dựng đáng ngạc nhiên của Winograd đã dẫn dắt nhiều người xem xét kỹ lưỡng hơn bài toán nhân ma trận, và nó đã châm ngòi cho sự phỏng đoán rộng rãi rằng $n^3/2$ phép nhân có thể là cần thiết để nhân các ma trận $n \times n$, do một cận dưới phần nào tương tự vốn đã được biết là đúng đối với các đa thức một biến.

Một sơ đồ thậm chí còn tốt hơn nữa cho $n$ lớn đã được khám phá bởi Volker Strassen vào năm 1968; ông đã tìm ra một cách để tính tích của các ma trận $2 \times 2$ chỉ với bảy phép nhân, mà không dựa vào tính giao hoán của phép nhân như trong (35). Vì các ma trận $2n \times 2n$ có thể được phân hoạch thành bốn ma trận $n \times n$, ý tưởng của ông có thể được sử dụng một cách đệ quy để thu được tích của các ma trận $2^k \times 2^k$ chỉ với $7^k$ phép nhân thay vì $(2^k)^3 = 8^k$. Số lượng phép cộng cũng tăng theo cỡ $7^k$. Đồng nhất thức $2 \times 2$ ban đầu của Strassen [*Numer. Math.* **13** (1969), 354–356] sử dụng $7$ phép nhân và $18$ phép cộng; S. Winograd về sau đã khám phá ra công thức tiết kiệm hơn sau đây:
$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} A & C \\ B & D \end{pmatrix} = \begin{pmatrix} aA + bB & w + v + (a + b - c - d)D \\ w + u + d(B + C - A - D) & w + u + v \end{pmatrix}, \tag{36}
$$
trong đó $u = (c - a)(C - D)$, $v = (c + d)(C - A)$, $w = aA + (c + d - a)(A + D - C)$. Nếu các kết quả trung gian được lưu giữ một cách thích hợp, công thức này bao gồm $7$ phép nhân và chỉ $15$ phép cộng; bằng quy nạp theo $k$, ta có thể nhân các ma trận $2^k \times 2^k$ với $7^k$ phép nhân và $5(7^k - 4^k)$ phép cộng. Tổng số phép toán cần thiết để nhân các ma trận $n \times n$ do đó đã được giảm từ cỡ $n^3$ xuống còn $O(n^{\lg 7}) = O(n^{2.8074})$. Một sự cắt giảm tương tự cũng áp dụng cho việc tính định thức và nghịch đảo ma trận; xem J. R. Bunch và J. E. Hopcroft, *Math. Comp.* **28** (1974), 231–236.

Số mũ $\lg 7$ của Strassen đã đứng vững trước vô số nỗ lực cải thiện cho đến năm 1978, khi Viktor Pan khám phá ra rằng nó có thể được hạ xuống thành $\log_{70} 143640 \approx 2.795$ (xem bài tập 60). Bước đột phá mới này đã dẫn đến sự phân tích chuyên sâu hơn nữa về bài toán, và những nỗ lực kết hợp của D. Bini, M. Capovani, D. Coppersmith, G. Lotti, F. Romani, A. Schönhage, V. Pan, và S. Winograd, đã tạo ra một sự cắt giảm ngoạn mục trong thời gian chạy tiệm cận. Các bài tập 60–67 thảo luận một số kỹ thuật thú vị mà qua đó các cận trên như vậy đã được thiết lập; cụ thể, bài tập 66 chứa một chứng minh tương đối đơn giản cho thấy $O(n^{2.55})$

<!-- [Vol. 2 | Book Page 501 | PDF Page 513] -->
phép toán là đủ. Cận trên tốt nhất được biết tính đến năm 1997 là $O(n^{2.376})$, của Coppersmith và Winograd [*J. Symbolic Comp.* **9** (1990), 251–280]. Ngược lại, cận dưới hiện tại tốt nhất là $2n^2 - 1$ (xem bài tập 12).

Những kết quả lý thuyết này khá ấn tượng, nhưng dưới góc độ thực tiễn thì chúng ít có giá trị sử dụng bởi vì $n$ phải rất lớn trước khi chúng ta khắc phục được hiệu ứng của các chi phí quản lý sổ sách bổ sung. Richard Brent [báo cáo Khoa học Máy tính Stanford CS157 (tháng 3 năm 1970), xem thêm *Numer. Math.* **16** (1970), 145–156] đã nhận thấy rằng một sự cài đặt cẩn thận sơ đồ (35) của Winograd, với phép co giãn thích hợp để đảm bảo tính ổn định số, chỉ trở nên tốt hơn phương pháp thông thường khi $n \ge 40$, và nó chỉ tiết kiệm được khoảng $7$ phần trăm thời gian chạy khi $n = 100$. Đối với số học phức thì tình hình có phần khác biệt; sơ đồ (35) trở nên có lợi với $n > 20$, và tiết kiệm được $18$ phần trăm khi $n = 100$. Ông ước tính rằng sơ đồ (36) của Strassen sẽ không bắt đầu vượt trội hơn (35) cho đến khi $n \approx 250$; và những ma trận khổng lồ như vậy hiếm khi xuất hiện trong thực tế trừ phi chúng rất thưa, mà khi đó thì những kỹ thuật khác lại được áp dụng. Hơn nữa, các phương pháp đã biết có cỡ $n^\omega$ trong đó $\omega < 2.7$ lại có các hằng số tỉ lệ lớn đến mức chúng đòi hỏi hơn $10^{23}$ phép nhân trước khi bắt đầu đánh bại được (36).

Ngược lại, các phương pháp mà chúng ta sắp thảo luận tiếp theo đây lại vô cùng thiết thực và đã được ứng dụng rộng rãi. *Biến đổi Fourier rời rạc* (discrete Fourier transform) $f$ của một hàm giá trị phức $F$ gồm $n$ biến, trên các miền tương ứng gồm $m_1$, $\ldots$, $m_n$ phần tử, được định nghĩa bởi phương trình
$$
f(s_1, \ldots, s_n) = \sum_{\substack{0 \le t_1 < m_1 \\ \dots \\ 0 \le t_n < m_n}} \exp\left(2\pi i\left(\frac{s_1 t_1}{m_1} + \cdots + \frac{s_n t_n}{m_n}\right)\right) F(t_1, \ldots, t_n) \tag{37}
$$
với $0 \le s_1 < m_1$, $\ldots$, $0 \le s_n < m_n$; tên gọi "biến đổi" là hoàn toàn xác đáng bởi vì chúng ta có thể khôi phục các giá trị $F(t_1, \ldots, t_n)$ từ các giá trị $f(s_1, \ldots, s_n)$, như được chỉ ra trong bài tập 13. Trong trường hợp đặc biệt quan trọng khi tất cả các $m_j = 2$, ta có
$$
f(s_1, \ldots, s_n) = \sum_{0 \le t_1, \ldots, t_n \le 1} (-1)^{s_1 t_1 + \cdots + s_n t_n} F(t_1, \ldots, t_n) \tag{38}
$$
với $0 \le s_1, \ldots, s_n \le 1$, và điều này có thể được xem như là việc tính giá trị đồng thời của $2^n$ đa thức tuyến tính theo $2^n$ biến $F(t_1, \ldots, t_n)$. Một kỹ thuật nổi tiếng của F. Yates [*The Design and Analysis of Factorial Experiments* (Harpenden: Imperial Bureau of Soil Sciences, 1937)] có thể được sử dụng để giảm số lượng phép cộng ngầm định trong (38) từ $2^n(2^n - 1)$ xuống còn $n2^n$. Phương pháp của Yates có thể được hiểu thông qua việc xét trường hợp $n = 3$: Đặt $x_{t_1 t_2 t_3} = F(t_1, t_2, t_3)$.
$$
\begin{array}{cccc}
\text{Cho trước} & \text{Bước thứ nhất} & \text{Bước thứ hai} & \text{Bước thứ ba} \\[4pt]
x_{000} & x_{000} + x_{001} & x_{000} + x_{001} + x_{010} + x_{011} & x_{000} + x_{001} + x_{010} + x_{011} + x_{100} + x_{101} + x_{110} + x_{111} \\
x_{001} & x_{010} + x_{011} & x_{100} + x_{101} + x_{110} + x_{111} & x_{000} - x_{001} + x_{010} - x_{011} + x_{100} - x_{101} + x_{110} - x_{111} \\
x_{010} & x_{100} + x_{101} & x_{000} - x_{001} + x_{010} - x_{011} & x_{000} + x_{001} - x_{010} - x_{011} + x_{100} + x_{101} - x_{110} - x_{111} \\
x_{011} & x_{110} + x_{111} & x_{100} - x_{101} + x_{110} - x_{111} & x_{000} - x_{001} - x_{010} + x_{011} + x_{100} - x_{101} - x_{110} + x_{111} \\
x_{100} & x_{000} - x_{001} & x_{000} + x_{001} - x_{010} - x_{011} & x_{000} + x_{001} + x_{010} + x_{011} - x_{100} - x_{101} - x_{110} - x_{111} \\
x_{101} & x_{010} - x_{011} & x_{100} + x_{101} - x_{110} - x_{111} & x_{000} - x_{001} + x_{010} - x_{011} - x_{100} + x_{101} - x_{110} + x_{111} \\
x_{110} & x_{100} - x_{101} & x_{000} - x_{001} - x_{010} + x_{011} & x_{000} + x_{001} - x_{010} - x_{011} - x_{100} - x_{101} + x_{110} + x_{111} \\
x_{111} & x_{110} - x_{111} & x_{100} - x_{101} - x_{110} + x_{111} & x_{000} - x_{001} - x_{010} + x_{011} - x_{100} + x_{101} + x_{110} - x_{111}
\end{array}
$$

<!-- [Vol. 2 | Book Page 502 | PDF Page 514] -->
Để đi từ cột "Cho trước" sang "Bước thứ nhất" đòi hỏi bốn phép cộng và bốn phép trừ; và nét đặc sắc thú vị của phương pháp Yates là chính phép biến đổi đưa ta từ "Cho trước" sang "Bước thứ nhất" cũng sẽ đưa ta từ "Bước thứ nhất" sang "Bước thứ hai" và từ "Bước thứ hai" sang "Bước thứ ba". Trong mỗi trường hợp, ta thực hiện bốn phép cộng, rồi bốn phép trừ; và sau ba bước, một cách kỳ diệu, ta có được biến đổi Fourier mong muốn $f(s_1, s_2, s_3)$ ngay tại vị trí vốn được chiếm giữ ban đầu bởi $F(s_1, s_2, s_3)$.

Trường hợp đặc biệt này thường được gọi là *biến đổi Walsh* (Walsh transform) của $2^n$ phần tử dữ liệu, bởi vì khuôn mẫu dấu tương ứng đã được nghiên cứu bởi J. L. Walsh [*Amer. J. Math.* **45** (1923), 5–24]. Hãy lưu ý rằng số lần đổi dấu từ trái sang phải trong "Bước thứ ba" nhận các giá trị tương ứng là
$$
0, 7, 3, 4, 1, 6, 2, 5;
$$
đây là một hoán vị của các số $\{0, 1, 2, 3, 4, 5, 6, 7\}$. Walsh đã nhận xét rằng sẽ có đúng $0$, $1$, $\ldots$, $2^n - 1$ lần đổi dấu trong trường hợp tổng quát, nếu ta hoán vị các phần tử đã biến đổi một cách thích hợp, nên các hệ số cung cấp những xấp xỉ rời rạc cho các sóng hình sin với những tần số khác nhau. (Xem H. F. Harmuth, *IEEE Spectrum* **6**, 11 (November 1969), 82–91, về các ứng dụng của tính chất này; và xem Mục 7.2.1 để có thảo luận sâu hơn về các hệ số Walsh.)

Phương pháp của Yates có thể được tổng quát hóa cho việc tính bất kỳ biến đổi Fourier rời rạc nào, và trên thực tế là cho việc tính bất kỳ họ các tổng nào có thể viết được dưới dạng tổng quát
$$
\begin{aligned}
f(s_1, s_2, \ldots, s_n) &= \\
\sum_{\substack{0 \le t_1 < m_1 \\ \dots \\ 0 \le t_n < m_n}} &g_1(s_1, s_2, \ldots, s_n, t_1) g_2(s_2, \ldots, s_n, t_2) \ldots g_n(s_n, t_n) F(t_1, t_2, \ldots, t_n)
\end{aligned}
\tag{39}
$$
với $0 \le s_j < m_j$, khi biết các hàm $g_j(s_j, \ldots, s_n, t_j)$. Chúng ta tiến hành như sau.
$$
\begin{aligned}
f_0(t_1, t_2, t_3, \ldots, t_n) &= F(t_1, t_2, t_3, \ldots, t_n); \\
f_1(s_n, t_1, t_2, \ldots, t_{n-1}) &= \sum_{0 \le t_n < m_n} g_n(s_n, t_n) f_0(t_1, t_2, \ldots, t_n); \\
f_2(s_{n-1}, s_n, t_1, \ldots, t_{n-2}) &= \sum_{0 \le t_{n-1} < m_{n-1}} g_{n-1}(s_{n-1}, s_n, t_{n-1}) f_1(s_n, t_1, \ldots, t_{n-1}); \\
&\;\;\vdots \\
f_n(s_1, s_2, s_3, \ldots, s_n) &= \sum_{0 \le t_1 < m_1} g_1(s_1, \ldots, s_n, t_1) f_{n-1}(s_2, s_3, \ldots, s_n, t_1); \\
f(s_1, s_2, s_3, \ldots, s_n) &= f_n(s_1, s_2, s_3, \ldots, s_n).
\end{aligned}
\tag{40}
$$
Đối với phương pháp của Yates như được trình bày ở trên, $g_j(s_j, \ldots, s_n, t_j) = (-1)^{s_j t_j}$; $f_0(t_1, t_2, t_3)$ biểu diễn cột "Cho trước"; $f_1(s_3, t_1, t_2)$ biểu diễn "Bước thứ nhất"; và cứ thế tiếp tục. Bất cứ khi nào một họ các tổng mong muốn có thể đưa được về dạng của (39), với các hàm

<!-- [Vol. 2 | Book Page 503 | PDF Page 515] -->
$g_j(s_j, \ldots, s_n, t_j)$ đủ đơn giản, sơ đồ (40) sẽ làm giảm khối lượng tính toán từ cỡ $N^2$ xuống cỡ $N \log N$ hoặc xấp xỉ mức đó, trong đó $N = m_1 \ldots m_n$ là số lượng điểm dữ liệu; hơn nữa sơ đồ này lại phù hợp một cách lý tưởng với tính toán song song. Trường hợp đặc biệt quan trọng của các biến đổi Fourier một chiều được thảo luận trong các bài tập 14 và 53; chúng ta cũng đã xét trường hợp một chiều trong Mục 4.3.3C.

Hãy xét thêm một trường hợp đặc biệt nữa của việc tính giá trị đa thức. *Đa thức nội suy Lagrange* (Lagrange's interpolation polynomial) cấp $n$, mà chúng ta sẽ viết là
$$
\begin{aligned}
u_{[n]}(x) &= y_0 \frac{(x - x_1)(x - x_2) \ldots (x - x_n)}{(x_0 - x_1)(x_0 - x_2) \ldots (x_0 - x_n)} + y_1 \frac{(x - x_0)(x - x_2) \ldots (x - x_n)}{(x_1 - x_0)(x_1 - x_2) \ldots (x_1 - x_n)} \\
&\qquad\qquad\qquad\qquad + \cdots + y_n \frac{(x - x_0)(x - x_1) \ldots (x - x_{n-1})}{(x_n - x_0)(x_n - x_1) \ldots (x_n - x_{n-1})},
\end{aligned}
\tag{41}
$$
là đa thức duy nhất có bậc $\le n$ theo $x$ nhận các giá trị tương ứng $y_0$, $y_1$, $\ldots$, $y_n$ tại $n + 1$ điểm phân biệt $x = x_0$, $x_1$, $\ldots$, $x_n$. (Bởi vì hiển nhiên từ (41) ta có $u_{[n]}(x_k) = y_k$ với $0 \le k \le n$. Nếu $f(x)$ là một đa thức bất kỳ như vậy có bậc $\le n$, thì $g(x) = f(x) - u_{[n]}(x)$ có bậc $\le n$, và $g(x)$ bằng không tại $x = x_0$, $x_1$, $\ldots$, $x_n$; do đó $g(x)$ phải là một bội của đa thức $(x - x_0)(x - x_1) \ldots (x - x_n)$. Bậc của đa thức sau lớn hơn $n$, nên $g(x) = 0$.) Nếu chúng ta giả sử rằng các giá trị của một hàm trong một bảng nào đó được xấp xỉ tốt bởi một đa thức, thì công thức (41) do đó có thể được sử dụng để "nội suy" các giá trị của hàm tại những điểm $x$ không xuất hiện trong bảng. Lagrange đã trình bày (41) trước lớp học của ông tại trường École Normale ở Paris vào năm 1795 [xem bộ *Œuvres* **7** (Paris: 1877), 286 của ông]; nhưng Edward Waring thuộc Đại học Cambridge mới thực sự xứng đáng nhận được công trạng này, bởi vì ông đã trình bày cùng công thức đó một cách khá rõ ràng và tường minh trong *Philosophical Transactions* **69** (1779), 59–67.

Dường như có khá nhiều phép cộng, phép trừ, phép nhân, và phép chia trong công thức của Waring và Lagrange; trên thực tế, có đúng $n$ phép cộng, $2n^2 + 2n$ phép trừ, $2n^2 + n - 1$ phép nhân, và $n + 1$ phép chia. Nhưng may mắn thay (như chúng ta hẳn đã quen nghi ngờ vào lúc này), sự cải tiến là hoàn toàn khả thi.

Ý tưởng cơ bản để đơn giản hóa (41) là khai thác sự kiện rằng
$$
u_{[n]}(x) - u_{[n-1]}(x) = 0 \qquad\text{với } x = x_0, \ldots, x_{n-1};
$$
như vậy $u_{[n]}(x) - u_{[n-1]}(x)$ là một đa thức bậc $n$ hoặc nhỏ hơn, và là một bội của $(x - x_0) \ldots (x - x_{n-1})$. Ta kết luận rằng $u_{[n]}(x) = \alpha_n(x - x_0) \ldots (x - x_{n-1}) + u_{[n-1]}(x)$, trong đó $\alpha_n$ là một hằng số. Điều này dẫn chúng ta đến *công thức nội suy Newton* (Newton's interpolation formula)
$$
\begin{aligned}
u_{[n]}(x) &= \alpha_n(x - x_0)(x - x_1) \ldots (x - x_{n-1}) + \cdots \\
&\qquad + \alpha_2(x - x_0)(x - x_1) + \alpha_1(x - x_0) + \alpha_0,
\end{aligned}
\tag{42}
$$
trong đó các $\alpha$ là những hệ số nào đó mà ta muốn xác định từ các số đã cho $x_0$, $x_1$, $\ldots$, $x_n$, $y_0$, $y_1$, $\ldots$, $y_n$. Hãy lưu ý rằng công thức này đúng với mọi $n$; hệ số $\alpha_k$ không phụ thuộc vào $x_{k+1}$, $\ldots$, $x_n$, hay vào $y_{k+1}$, $\ldots$, $y_n$. Một khi

<!-- [Vol. 2 | Book Page 504 | PDF Page 516] -->
các $\alpha$ đã được biết, công thức nội suy Newton rất thuận tiện cho việc tính toán, bởi vì chúng ta có thể tổng quát hóa quy tắc Horner thêm một lần nữa và viết
$$
u_{[n]}(x) = \bigl((\ldots (\alpha_n(x - x_{n-1}) + \alpha_{n-1})(x - x_{n-2}) + \cdots)(x - x_0) + \alpha_0\bigr). \tag{43}
$$
Điều này đòi hỏi $n$ phép nhân và $2n$ phép cộng. Một cách khác, ta có thể tính giá trị từng số hạng riêng lẻ của (42) từ phải sang trái; với $2n - 1$ phép nhân và $2n$ phép cộng, qua đó ta tính được tất cả các giá trị $u_{[0]}(x)$, $u_{[1]}(x)$, $\ldots$, $u_{[n]}(x)$, và điều này cho biết liệu một quá trình nội suy có đang hội tụ hay không.

Các hệ số $\alpha_k$ trong công thức của Newton có thể được tìm thấy bằng cách tính các *tỷ sai phân* (divided differences) trong bảng sau đây (được minh họa cho $n = 3$):
$$
\begin{array}{cccc}
y_0 & & & \\[-4pt]
& (y_1 - y_0)/(x_1 - x_0) = y_1' & & \\[-4pt]
y_1 & & (y_2' - y_1')/(x_2 - x_0) = y_2'' & \\[-4pt]
& (y_2 - y_1)/(x_2 - x_1) = y_2' & & (y_3'' - y_2'')/(x_3 - x_0) = y_3''' \\[-4pt]
y_2 & & (y_3' - y_2')/(x_3 - x_1) = y_3'' & \\[-4pt]
& (y_3 - y_2)/(x_3 - x_2) = y_3' & & \\[-4pt]
y_3 & & &
\end{array}
\tag{44}
$$
Có thể chứng minh rằng $\alpha_0 = y_0$, $\alpha_1 = y_1'$, $\alpha_2 = y_2''$, v.v., và chỉ ra rằng các tỷ sai phân có những mối liên hệ quan trọng với các đạo hàm của hàm đang được nội suy; xem bài tập 15. Do đó phép tính sau đây (tương ứng với (44)) có thể được sử dụng để thu được các $\alpha$:

> Bắt đầu với $(\alpha_0, \alpha_1, \ldots, \alpha_n) \leftarrow (y_0, y_1, \ldots, y_n)$;
> sau đó, với $k = 1$, $2$, $\ldots$, $n$ (theo thứ tự này),
> $\quad$ đặt $\alpha_j \leftarrow (\alpha_j - \alpha_{j-1})/(x_j - x_{j-k})$ với $j = n$, $n - 1$, $\ldots$, $k$ (theo thứ tự này).

Quá trình này đòi hỏi $\frac{1}{2}(n^2 + n)$ phép chia và $n^2 + n$ phép trừ, nên khoảng ba phần tư công sức ngầm định trong (41) đã được tiết kiệm.

Chẳng hạn, giả sử rằng chúng ta muốn ước lượng $1.5!$ từ các giá trị của $0!$, $1!$, $2!$, và $3!$, bằng cách sử dụng một đa thức bậc ba. Các tỷ sai phân là
$$
\begin{array}{c|cccc}
x & y & y' & y'' & y''' \\[2pt]
0 & 1 & & & \\[-4pt]
& & 0 & & \\[-4pt]
1 & 1 & & \frac{1}{2} & \\[-4pt]
& & 1 & & \frac{1}{3} \\[-4pt]
2 & 2 & & \frac{3}{2} & \\[-4pt]
& & 4 & & \\[-4pt]
3 & 6 & & &
\end{array}
$$
nên $u_{[0]}(x) = u_{[1]}(x) = 1$, $u_{[2]}(x) = \frac{1}{2}x(x - 1) + 1$, $u_{[3]}(x) = \frac{1}{3}x(x - 1)(x - 2) + \frac{1}{2}x(x - 1) + 1$. Đặt $x = 1.5$ trong $u_{[3]}(x)$ cho ta $-.125 + .375 + 1 = 1.25$; có lẽ giá trị "đúng" là $\Gamma(2.5) = \frac{3}{4}\sqrt{\pi} \approx 1.33$. (Nhưng tất nhiên có nhiều dãy số khác cũng bắt đầu bằng các số $1$, $1$, $2$, và $6$.)

Nếu chúng ta muốn nội suy nhiều đa thức có cùng các điểm nội suy $x_0$, $x_1$, $\ldots$, $x_n$ nhưng có các giá trị $y_0$, $y_1$, $\ldots$, $y_n$ thay đổi, thì việc viết lại (41) dưới một dạng do W. J. Taylor đề xuất [*J. Research Nat. Bur. Standards* **35** (1945), 151–155] là rất đáng mong muốn:
$$
u_{[n]}(x) = \left(\frac{y_0 w_0}{x - x_0} + \cdots + \frac{y_n w_n}{x - x_n}\right) \bigg/ \left(\frac{w_0}{x - x_0} + \cdots + \frac{w_n}{x - x_n}\right), \tag{45}
$$

<!-- [Vol. 2 | Book Page 505 | PDF Page 517] -->
khi $x \notin \{x_0, x_1, \ldots, x_n\}$, trong đó
$$
w_k = 1/(x_k - x_0) \ldots (x_k - x_{k-1})(x_k - x_{k+1}) \ldots (x_k - x_n). \tag{46}
$$
Dạng này cũng được khuyên dùng vì tính ổn định số của nó [xem P. Henrici, *Essentials of Numerical Analysis* (New York: Wiley, 1982), 237–243]. Mẫu số của (45) là khai triển phân thức tối giản của $1/(x - x_0)(x - x_1) \ldots (x - x_n)$.

Một ứng dụng quan trọng và phần nào đáng ngạc nhiên của nội suy đa thức đã được khám phá bởi Adi Shamir [*CACM* **22** (1979), 612–613], người đã nhận xét rằng các đa thức $\bmod p$ có thể được sử dụng để "chia sẻ một bí mật". Điều này có nghĩa là chúng ta có thể thiết kế một hệ thống các khóa bí mật hoặc mật khẩu sao cho việc biết bất kỳ $n + 1$ khóa nào trong số đó đều cho phép tính toán hiệu quả một con số ma thuật $N$ dùng để mở một cánh cửa (chẳng hạn), nhưng việc biết bất kỳ $n$ khóa nào lại không cung cấp một chút thông tin nào về $N$. Lời giải giản dị đến kinh ngạc của Shamir cho bài toán này là chọn một đa thức ngẫu nhiên $u(x) = u_n x^n + \cdots + u_1 x + u_0$, trong đó $0 \le u_i < p$ và $p$ là một số nguyên tố lớn. Mỗi phần của bí mật là một số nguyên $x$ nằm trong khoảng $0 < x < p$, đi kèm với giá trị của $u(x) \bmod p$; và con số tuyệt mật $N$ chính là số hạng tự do $u_0$. Khi biết $n + 1$ giá trị $u(x_i)$, ta có thể suy ra $N$ bằng nội suy. Nhưng nếu chỉ biết $n$ giá trị của $u(x_i)$, thì ứng với mỗi số hạng tự do cho trước bất kỳ đều tồn tại duy nhất một đa thức $u(x)$ có số hạng tự do đó và nhận cùng các giá trị tại $x_1$, $\ldots$, $x_n$; như vậy $n$ giá trị đó không làm cho một số $N$ cụ thể nào trở nên có khả năng xảy ra cao hơn bất kỳ số nào khác.

Thật bổ ích khi lưu ý rằng việc tính giá trị đa thức nội suy chỉ là một trường hợp đặc biệt của thuật toán số dư Trung Hoa ở Mục 4.3.2 và bài tập 4.6.2–3, bởi vì chúng ta biết các giá trị của $u_{[n]}(x)$ theo modulo các đa thức nguyên tố cùng nhau từng đôi $x - x_0$, $\ldots$, $x - x_n$. (Như chúng ta đã thấy trong Mục 4.6.2 và trong phần thảo luận ngay sau (3), $f(x) \bmod (x - x_0) = f(x_0)$.) Dưới cách diễn giải này, công thức (42) của Newton chính xác là "biểu diễn cơ số hỗn hợp" của Công thức 4.3.2–(25); và 4.3.2–(24) mang lại một cách khác để tính $\alpha_0$, $\ldots$, $\alpha_n$ sử dụng cùng số lượng phép toán như (44).

Bằng cách áp dụng các biến đổi Fourier nhanh, người ta có thể giảm thời gian chạy cho phép nội suy xuống còn $O\bigl(n(\log n)^2\bigr)$, và một sự cắt giảm tương tự cũng có thể được thực hiện cho các thuật toán liên quan chẳng hạn như lời giải cho bài toán số dư Trung Hoa và việc tính giá trị một đa thức bậc $n$ tại $n$ điểm khác nhau. [Xem E. Horowitz, *Inf. Proc. Letters* **1** (1972), 157–163; A. Borodin và R. Moenck, *J. Comp. Syst. Sci.* **8** (1974), 336–385; A. Borodin, *Complexity of Sequential and Parallel Numerical Algorithms*, do J. F. Traub biên tập (New York: Academic Press, 1973), 149–180; D. Bini và V. Pan, *Polynomial and Matrix Computations* **1** (Boston: Birkhäuser, 1994), Chương 1.] Tuy nhiên, những nhận xét này chủ yếu mang ý nghĩa lý thuyết, bởi vì các thuật toán đã biết có hệ số chi phí phụ trội khá lớn khiến chúng trở nên kém hấp dẫn trừ phi $n$ khá lớn.

Một sự mở rộng đáng chú ý của phương pháp tỷ sai phân, áp dụng được cho thương của các đa thức cũng như cho các đa thức, đã được T. N. Thiele giới thiệu vào năm 1909. Phương pháp "sai phân nghịch đảo" (reciprocal differences) của Thiele được thảo luận trong cuốn *Calculus of Finite Differences* của L. M. Milne-Thompson (London: MacMillan, 1933), Chương 5; xem thêm R. W. Floyd, *CACM* **3** (1960), 508.

<!-- [Vol. 2 | Book Page 506 | PDF Page 518] -->
**\*Các dạng song tuyến tính.** Nhiều bài toán mà chúng ta đã xét trong mục này là những trường hợp đặc biệt của bài toán tổng quát về việc tính giá trị một họ các *dạng song tuyến tính* (bilinear forms)
$$
z_k = \sum_{i=1}^m \sum_{j=1}^n t_{ijk} x_i y_j, \qquad\text{với } 1 \le k \le s, \tag{47}
$$
trong đó các $t_{ijk}$ là những hệ số cụ thể thuộc về một trường cho trước nào đó. Mảng ba chiều $(t_{ijk})$ được gọi là một *ten-xơ* (tensor) $m \times n \times s$, và chúng ta có thể biểu diễn nó bằng cách viết ra $s$ ma trận kích thước $m \times n$, mỗi ma trận ứng với một giá trị của $k$. Chẳng hạn, bài toán nhân các số phức, cụ thể là bài toán tính giá trị
$$
z_1 + iz_2 = (x_1 + ix_2)(y_1 + iy_2) = (x_1 y_1 - x_2 y_2) + i(x_1 y_2 + x_2 y_1), \tag{48}
$$
là bài toán tính dạng song tuyến tính được xác định bởi ten-xơ $2 \times 2 \times 2$
$$
\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.
$$
Phép nhân ma trận như được định nghĩa trong (34) là bài toán tính giá trị một họ các dạng song tuyến tính tương ứng với một ten-xơ $mn \times ns \times ms$ cụ thể. Các biến đổi Fourier (37) cũng có thể được đúc vào khuôn mẫu này, mặc dù chúng là tuyến tính thay vì song tuyến tính, nếu ta cho các $x$ là hằng số thay vì biến số.

Việc tính giá trị các dạng song tuyến tính được nghiên cứu dễ dàng nhất nếu chúng ta tự giới hạn mình vào những gì có thể được gọi là các sơ đồ tính giá trị *chuẩn tắc* (normal), trong đó mọi phép nhân chuỗi đều diễn ra giữa một tổ hợp tuyến tính của các $x$ và một tổ hợp tuyến tính của các $y$. Như vậy, ta lập $r$ tích
$$
w_l = (a_{1l} x_1 + \cdots + a_{ml} x_m)(b_{1l} y_1 + \cdots + b_{nl} y_n), \qquad\text{với } 1 \le l \le r, \tag{49}
$$
và thu được các $z$ như là những tổ hợp tuyến tính của các tích này,
$$
z_k = c_{k1} w_1 + \cdots + c_{kr} w_r, \qquad\text{với } 1 \le k \le s. \tag{50}
$$
Ở đây tất cả các $a$, $b$, và $c$ đều thuộc về một trường hệ số cho trước. Bằng cách so sánh (50) với (47), ta thấy rằng một sơ đồ tính giá trị chuẩn tắc là đúng đắn đối với ten-xơ $(t_{ijk})$ khi và chỉ khi
$$
t_{ijk} = a_{i1} b_{j1} c_{k1} + \cdots + a_{ir} b_{jr} c_{kr} \tag{51}
$$
với $1 \le i \le m$, $1 \le j \le n$, và $1 \le k \le s$.

Một ten-xơ khác không $(t_{ijk})$ được gọi là có *hạng một* (rank one) nếu tồn tại ba véc-tơ $(a_1, \ldots, a_m)$, $(b_1, \ldots, b_n)$, $(c_1, \ldots, c_s)$ sao cho $t_{ijk} = a_i b_j c_k$ với mọi $i$, $j$, $k$. Chúng ta có thể mở rộng định nghĩa này cho mọi ten-xơ bằng cách nói rằng *hạng của $(t_{ijk})$ là số $r$ nhỏ nhất sao cho $(t_{ijk})$ biểu diễn được dưới dạng tổng của $r$ ten-xơ hạng một* trong trường đã cho. Việc so sánh định nghĩa này với Công thức (51) chỉ ra rằng hạng của một ten-xơ chính là số lượng tối thiểu các phép nhân chuỗi trong một phép tính giá trị chuẩn tắc của các dạng song tuyến tính tương ứng. Nhân tiện, khi $s = 1$ thì ten-xơ $(t_{ijk})$ chỉ là một ma trận thông thường, và hạng của $(t_{ij1})$ xét như một ten-xơ trùng với hạng của nó xét như một ma trận (xem bài tập 49). Khái niệm hạng của ten-xơ đã được F. L. Hitchcock giới thiệu trong *J. Math. and Physics* **6** (1927), 164–189;

<!-- [Vol. 2 | Book Page 507 | PDF Page 519] -->
ứng dụng của nó vào độ phức tạp của việc tính giá trị đa thức đã được chỉ ra trong một bài báo quan trọng của V. Strassen, *Crelle* **264** (1973), 184–202.

Sơ đồ (35) của Winograd cho phép nhân ma trận là "bất chuẩn tắc" (abnormal) bởi vì nó trộn lẫn các $x$ và các $y$ trước khi nhân chúng. Ngược lại, sơ đồ Strassen–Winograd (36) không dựa vào tính giao hoán của phép nhân, nên nó là chuẩn tắc. Trên thực tế, (36) tương ứng với cách thức sau đây để biểu diễn ten-xơ $4 \times 4 \times 4$ cho phép nhân ma trận $2 \times 2$ thành một tổng của bảy ten-xơ hạng một:
$$
\begin{aligned}
&\begin{pmatrix} 1&0&0&0 \\ 0&1&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 1&0&0&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&0&0&1 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&1&0 \\ 0&0&0&1 \end{pmatrix}
=
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&1&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&\bar{1}&1 \\ 0&0&0&0 \\ 0&0&1&\bar{1} \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&\bar{1}&1 \\ 0&0&0&0 \\ 0&0&1&\bar{1} \\ 0&0&0&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&1&1&\bar{1} \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&0&1&0 \\ \bar{1}&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&0&1&0 \\ \bar{1}&0&1&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&0&1 \\ 0&0&0&\bar{1} \\ 0&0&0&\bar{1} \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}.
\end{aligned}
\tag{52}
$$
(Ở đây $\bar{1}$ viết thay cho $-1$.)

Sự kiện (51) đối xứng theo $i$, $j$, $k$ và bất biến dưới nhiều phép biến đổi khác nhau làm cho việc nghiên cứu hạng của ten-xơ trở nên dễ xử lý về mặt toán học, đồng thời nó cũng dẫn đến một số hệ quả đáng ngạc nhiên về các dạng song tuyến tính. Chúng ta có thể hoán vị các chỉ số $i$, $j$, $k$ để thu được các dạng song tuyến tính "chuyển vị", và ten-xơ chuyển vị hiển nhiên có cùng hạng; thế nhưng các dạng song tuyến tính tương ứng lại khá khác biệt về mặt ý niệm. Chẳng hạn, một sơ đồ chuẩn tắc để tính tích ma trận $(m \times n)$ nhân $(n \times s)$ kéo theo sự tồn tại của một sơ đồ chuẩn tắc để tính tích ma trận $(n \times s)$ nhân $(s \times m)$, sử dụng cùng số lượng phép nhân chuỗi. Dưới góc độ ma trận, hai bài toán này dường như chẳng mấy liên quan đến nhau — chúng bao gồm những số lượng tích vô hướng khác nhau, trên các véc-tơ có kích thước khác nhau — nhưng dưới góc độ ten-xơ thì chúng lại tương đương. [Xem V. Y. Pan, *Uspekhi Mat. Nauk* **27**, 5 (September–October 1972), 249–250; J. E. Hopcroft và J. Musinski, *SICOMP* **2** (1973), 159–173.]

Khi ten-xơ $(t_{ijk})$ có thể được biểu diễn như một tổng (51) của $r$ ten-xơ hạng một, hãy gọi $A$, $B$, $C$ là các ma trận $(a_{il})$, $(b_{jl})$, $(c_{kl})$ có kích thước tương ứng là $m \times r$, $n \times r$, $s \times r$; chúng ta sẽ nói rằng $(A, B, C)$ là một *thực hiện* (realization) của ten-xơ $(t_{ijk})$. Chẳng hạn, thực hiện của phép nhân ma trận $2 \times 2$ trong (52) có thể được xác định bởi các ma trận
$$
A = \begin{pmatrix}
1 & 0 & \bar{1} & 0 & 0 & 1 & \bar{1} \\
0 & 1 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 1 & 0 & 1 & \bar{1} & 1 \\
0 & 0 & 0 & 1 & 1 & \bar{1} & 1
\end{pmatrix}, \quad
B = \begin{pmatrix}
1 & 0 & 0 & \bar{1} & \bar{1} & 0 & 1 \\
0 & 1 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & \bar{1} \\
0 & 0 & \bar{1} & \bar{1} & 0 & 1 & 1
\end{pmatrix}, \quad
C = \begin{pmatrix}
1 & 1 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 1 & 1 & 1 \\
1 & 0 & 1 & 0 & 1 & 0 & 1
\end{pmatrix}. \tag{53}
$$

<!-- [Vol. 2 | Book Page 508 | PDF Page 520] -->
Một ten-xơ $m \times n \times s$ $(t_{ijk})$ cũng có thể được biểu diễn như một ma trận bằng cách nhóm các chỉ số dưới của nó lại với nhau. Chúng ta sẽ viết $(t_{(ij)k})$ cho ma trận $mn \times s$ có các hàng được đánh chỉ số bởi cặp chỉ số dưới $\langle i, j \rangle$ và các cột được đánh chỉ số bởi $k$. Tương tự, $(t_{k(ij)})$ biểu thị ma trận $s \times mn$ chứa $t_{ijk}$ ở hàng $k$ và cột $\langle i, j \rangle$; $(t_{(ik)j})$ là một ma trận $ms \times n$, và cứ thế tiếp tục. Các chỉ số của một mảng không nhất thiết phải là các số nguyên, và ở đây chúng ta đang sử dụng các cặp có thứ tự làm chỉ số. Ta có thể sử dụng ký hiệu này để suy ra cận dưới đơn giản nhưng hữu ích sau đây cho hạng của một ten-xơ.

**Bổ đề T.** *Giả sử $(A, B, C)$ là một thực hiện của một ten-xơ $m \times n \times s$ $(t_{ijk})$. Khi đó $\operatorname{rank}(A) \ge \operatorname{rank}(t_{i(jk)})$, $\operatorname{rank}(B) \ge \operatorname{rank}(t_{j(ik)})$, và $\operatorname{rank}(C) \ge \operatorname{rank}(t_{k(ij)})$; hệ quả là*
$$
\operatorname{rank}(t_{ijk}) \ge \max\bigl(\operatorname{rank}(t_{i(jk)}),\, \operatorname{rank}(t_{j(ik)}),\, \operatorname{rank}(t_{k(ij)})\bigr).
$$

*Chứng minh.* Do tính đối xứng, chỉ cần chỉ ra rằng $r \ge \operatorname{rank}(A) \ge \operatorname{rank}(t_{i(jk)})$ là đủ. Vì $A$ là một ma trận $m \times r$, hiển nhiên $A$ không thể có hạng lớn hơn $r$. Hơn nữa, theo (51), ma trận $(t_{i(jk)})$ bằng $AQ$, trong đó $Q$ là ma trận $r \times ns$ được định nghĩa bởi $Q_{l\langle j, k \rangle} = b_{jl} c_{kl}$. Nếu $x$ là một véc-tơ hàng bất kỳ sao cho $xA = 0$ thì $xAQ = 0$, suy ra mọi sự phụ thuộc tuyến tính trong $A$ cũng xảy ra trong $AQ$. Từ đó suy ra rằng $\operatorname{rank}(AQ) \le \operatorname{rank}(A)$. $\blacksquare$

Để làm ví dụ về việc sử dụng Bổ đề T, chúng ta hãy xét bài toán nhân đa thức. Giả sử ta muốn nhân một đa thức tổng quát bậc $2$ với một đa thức tổng quát bậc $3$, thu được các hệ số của tích:
$$
(x_0 + x_1 u + x_2 u^2)(y_0 + y_1 u + y_2 u^2 + y_3 u^3) = z_0 + z_1 u + z_2 u^2 + z_3 u^3 + z_4 u^4 + z_5 u^5. \tag{54}
$$
Đây là bài toán tính giá trị sáu dạng song tuyến tính tương ứng với ten-xơ $3 \times 4 \times 6$
$$
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&1 \end{pmatrix}. \tag{55}
$$
Để ngắn gọn, ta có thể viết (54) thành $x(u)y(u) = z(u)$, cho $x(u)$ ký hiệu đa thức $x_0 + x_1 u + x_2 u^2$, v.v. (Chúng ta đã đi trọn một vòng kể từ cách chúng ta bắt đầu mục này, bởi vì Công thức (1) nói tới $u(x)$ chứ không phải $x(u)$; ký hiệu đã thay đổi bởi vì *các hệ số* của các đa thức giờ đây mới là những biến số mà chúng ta quan tâm.)

Nếu mỗi một trong sáu ma trận ở (55) được xem như là một véc-tơ có độ dài $12$ được đánh chỉ số bởi $\langle i, j \rangle$, thì rõ ràng là các véc-tơ này độc lập tuyến tính, vì chúng khác không tại những vị trí khác nhau; suy ra hạng của (55) ít nhất là $6$ theo Bổ đề T. Ngược lại, có thể thu được các hệ số $z_0$, $z_1$, $\ldots$, $z_5$ bằng cách chỉ thực hiện sáu phép nhân chuỗi, chẳng hạn bằng cách tính
$$
x(0)y(0),\; x(1)y(1),\; \ldots,\; x(5)y(5); \tag{56}
$$
điều này cho ta các giá trị của $z(0)$, $z(1)$, $\ldots$, $z(5)$, và các công thức đã được phát triển ở trên cho phép nội suy sẽ mang lại các hệ số của $z(u)$. Việc tính giá trị của $x(j)$

<!-- [Vol. 2 | Book Page 509 | PDF Page 521] -->
và $y(j)$ có thể được tiến hành hoàn toàn dựa trên các phép cộng và/hoặc các phép nhân tham số, còn công thức nội suy chỉ đơn thuần lấy các tổ hợp tuyến tính của những giá trị này. Như vậy, tất cả các phép nhân chuỗi đều được thể hiện trong (56), và hạng của (55) là $6$. (Về bản chất chúng ta đã sử dụng chính kỹ thuật này khi nhân các số có độ chính xác cao trong Thuật toán 4.3.3T.)

Thực hiện $(A, B, C)$ của (55) được phác thảo trong đoạn văn trên hóa ra là
$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 \\
0 & 1 & 2 & 3 & 4 & 5 \\
0 & 1 & 4 & 9 & 16 & 25
\end{pmatrix}, \;
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 \\
0 & 1 & 2 & 3 & 4 & 5 \\
0 & 1 & 4 & 9 & 16 & 25 \\
0 & 1 & 8 & 27 & 64 & 125
\end{pmatrix}, \;
\begin{pmatrix}
120 & 0 & 0 & 0 & 0 & 0 \\
-274 & 600 & -600 & 400 & -150 & 24 \\
225 & -770 & 1070 & -780 & 305 & -50 \\
-85 & 355 & -590 & 490 & -205 & 35 \\
15 & -70 & 130 & -120 & 55 & -10 \\
-1 & 5 & -10 & 10 & -5 & 1
\end{pmatrix} \times \frac{1}{120}. \tag{57}
$$
Như vậy, sơ đồ này thực sự đạt được số lượng tối thiểu các phép nhân chuỗi, nhưng nó hoàn toàn phi thực tế bởi vì nó bao gồm quá nhiều phép cộng và phép nhân tham số. Bây giờ chúng ta sẽ nghiên cứu một cách tiếp cận thiết thực để sinh ra những sơ đồ hiệu quả hơn, do S. Winograd giới thiệu.

Trước hết, để tính các hệ số của $x(u)y(u)$ khi $\deg(x) = m$ và $\deg(y) = n$, ta có thể sử dụng đồng nhất thức
$$
x(u)y(u) = \bigl(x(u)y(u) \bmod p(u)\bigr) + x_m y_n p(u), \tag{58}
$$
khi $p(u)$ là một đa thức khởi một bất kỳ có bậc $m + n$. Đa thức $p(u)$ nên được chọn sao cho các hệ số của $x(u)y(u) \bmod p(u)$ dễ tính.

Thứ hai, để tính các hệ số của $x(u)y(u) \bmod p(u)$, khi đa thức $p(u)$ có thể phân tích thành nhân tử $q(u)r(u)$ trong đó $\gcd\bigl(q(u), r(u)\bigr) = 1$, ta có thể sử dụng đồng nhất thức
$$
\begin{aligned}
x(u)y(u) \bmod q(u)r(u) = \bigl(&a(u)r(u)\bigl(x(u)y(u) \bmod q(u)\bigr) \\
&+ b(u)q(u)\bigl(x(u)y(u) \bmod r(u)\bigr)\bigr) \bmod q(u)r(u)
\end{aligned}
\tag{59}
$$
trong đó $a(u)r(u) + b(u)q(u) = 1$; về bản chất đây là định lý số dư Trung Hoa được áp dụng cho các đa thức.

Thứ ba, ta luôn có thể tính các hệ số của đa thức $x(u)y(u) \bmod p(u)$ bằng cách sử dụng đồng nhất thức tầm thường
$$
x(u)y(u) \bmod p(u) = \bigl(x(u) \bmod p(u)\bigr)\bigl(y(u) \bmod p(u)\bigr) \bmod p(u). \tag{60}
$$
Việc áp dụng lặp đi lặp lại (58), (59), và (60) có xu hướng tạo ra những sơ đồ hiệu quả, như chúng ta sẽ thấy.

Đối với bài toán ví dụ (54) của chúng ta, hãy chọn $p(u) = u^5 - u$ và áp dụng (58); lý do cho cách chọn $p(u)$ này sẽ lộ rõ khi chúng ta tiến hành. Viết $p(u) = u(u^4 - 1)$, quy tắc (59) rút gọn thành
$$
\begin{aligned}
x(u)y(u) \bmod u(u^4 - 1) = \bigl(-(u^4 - 1)x_0 y_0 + u^4\bigl(x(u)y(u) &\bmod (u^4 - 1)\bigr)\bigr) \\
&\bmod (u^5 - u).
\end{aligned}
\tag{61}
$$
Ở đây ta đã sử dụng sự kiện $x(u)y(u) \bmod u = x_0 y_0$; nhìn chung sẽ là một ý tưởng tốt nếu chọn $p(u)$ theo cách sao cho $p(0) = 0$, để phép rút gọn này có thể được

<!-- [Vol. 2 | Book Page 510 | PDF Page 522] -->
sử dụng. Nếu bây giờ ta có thể xác định được các hệ số $w_0$, $w_1$, $w_2$, $w_3$ của đa thức $x(u)y(u) \bmod (u^4 - 1) = w_0 + w_1 u + w_2 u^2 + w_3 u^3$, bài toán của chúng ta sẽ được giải quyết, bởi vì
$$
u^4\bigl(x(u)y(u) \bmod (u^4 - 1)\bigr) \bmod (u^5 - u) = w_0 u^4 + w_1 u + w_2 u^2 + w_3 u^3,
$$
và sự kết hợp của (58) cùng (61) sẽ rút gọn thành
$$
x(u)y(u) = x_0 y_0 + (w_1 - x_2 y_3)u + w_2 u^2 + w_3 u^3 + (w_0 - x_0 y_0)u^4 + x_2 y_3 u^5. \tag{62}
$$
(Công thức này tất nhiên có thể được kiểm chứng trực tiếp.)

Bài toán còn lại cần giải quyết là tính $x(u)y(u) \bmod (u^4 - 1)$; và bản thân bài toán con này cũng rất thú vị. Tạm thời chúng ta hãy cho phép $x(u)$ có bậc $3$ thay vì bậc $2$. Khi đó các hệ số của $x(u)y(u) \bmod (u^4 - 1)$ lần lượt là
$$
\begin{aligned}
x_0 y_0 + x_1 y_3 + x_2 y_2 + x_3 y_1, &\qquad x_0 y_1 + x_1 y_0 + x_2 y_3 + x_3 y_2, \\
x_0 y_2 + x_1 y_1 + x_2 y_0 + x_3 y_3, &\qquad x_0 y_3 + x_1 y_2 + x_2 y_1 + x_3 y_0,
\end{aligned}
$$
và ten-xơ tương ứng là
$$
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&1 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \end{pmatrix}. \tag{63}
$$
Tổng quát khi $\deg(x) = \deg(y) = n - 1$, các hệ số của $x(u)y(u) \bmod (u^n - 1)$ được gọi là *tích chập vòng* (cyclic convolution) của $(x_0, x_1, \ldots, x_{n-1})$ và $(y_0, y_1, \ldots, y_{n-1})$. Hệ số thứ $k$ $w_k$ là dạng song tuyến tính $\sum x_i y_j$ lấy tổng trên mọi $i$ và $j$ với $i + j \equiv k$ (modulo $n$).

Tích chập vòng bậc $4$ có thể thu được bằng cách áp dụng quy tắc (59). Bước đầu tiên là tìm các nhân tử của $u^4 - 1$, cụ thể là $(u - 1)(u + 1)(u^2 + 1)$. Ta có thể viết biểu thức này thành $(u^2 - 1)(u^2 + 1)$, rồi áp dụng quy tắc (59), sau đó lại dùng (59) một lần nữa trên phần modulo $(u^2 - 1) = (u - 1)(u + 1)$; nhưng sẽ dễ dàng hơn nếu tổng quát hóa trực tiếp quy tắc số dư Trung Hoa (59) sang trường hợp có nhiều nhân tử nguyên tố cùng nhau từng đôi. Chẳng hạn, ta có
$$
\begin{aligned}
&x(u)y(u) \bmod q_1(u)q_2(u)q_3(u) \\
&\quad = \bigl(a_1(u)q_2(u)q_3(u)\bigl(x(u)y(u) \bmod q_1(u)\bigr) + a_2(u)q_1(u)q_3(u)\bigl(x(u)y(u) \bmod q_2(u)\bigr) \\
&\qquad\qquad + a_3(u)q_1(u)q_2(u)\bigl(x(u)y(u) \bmod q_3(u)\bigr)\bigr) \bmod q_1(u)q_2(u)q_3(u),
\end{aligned}
\tag{64}
$$
trong đó $a_1(u)q_2(u)q_3(u) + a_2(u)q_1(u)q_3(u) + a_3(u)q_1(u)q_2(u) = 1$. (Phương trình này cũng có thể được hiểu theo một cách khác, bằng cách lưu ý rằng khai triển phân thức tối giản của $1/q_1(u)q_2(u)q_3(u)$ là $a_1(u)/q_1(u) + a_2(u)/q_2(u) + a_3(u)/q_3(u)$.) Từ (64) ta thu được
$$
\begin{aligned}
x(u)y(u) \bmod (u^4 - 1) = \bigl(\tfrac{1}{4}(u^3 + u^2 + u + 1)&x(1)y(1) - \tfrac{1}{4}(u^3 - u^2 + u - 1)x(-1)y(-1) \\
&- \tfrac{1}{2}(u^2 - 1)\bigl(x(u)y(u) \bmod (u^2 + 1)\bigr)\bigr) \bmod (u^4 - 1).
\end{aligned}
\tag{65}
$$

Bài toán còn lại là tính $x(u)y(u) \bmod (u^2 + 1)$, và đã đến lúc viện dẫn quy tắc (60). Trước hết ta rút gọn $x(u)$ và $y(u)$ $\bmod (u^2 + 1)$, thu được

<!-- [Vol. 2 | Book Page 511 | PDF Page 523] -->
$X(u) = (x_0 - x_2) + (x_1 - x_3)u$, $Y(u) = (y_0 - y_2) + (y_1 - y_3)u$. Khi đó (60) bảo chúng ta tính $X(u)Y(u) = Z_0 + Z_1 u + Z_2 u^2$, và đến lượt nó lại rút gọn tích này theo modulo $(u^2 + 1)$, thu được $(Z_0 - Z_2) + Z_1 u$. Công việc tính $X(u)Y(u)$ rất đơn giản; ta có thể sử dụng quy tắc (58) với $p(u) = u(u + 1)$ và ta nhận được
$$
Z_0 = X_0 Y_0, \qquad Z_1 = X_0 Y_0 - (X_0 - X_1)(Y_0 - Y_1) + X_1 Y_1, \qquad Z_2 = X_1 Y_1.
$$
(Qua đó chúng ta đã tái khám phá mẹo của Công thức 4.3.3–(2) theo một cách có hệ thống hơn.) Ghép tất cả mọi thứ lại với nhau mang lại thực hiện $(A, B, C)$ sau đây của tích chập vòng bậc $4$:
$$
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 2 & \bar{2} & 0 \\
1 & \bar{1} & 2 & 2 & \bar{2} \\
1 & 1 & \bar{2} & 2 & 0 \\
1 & \bar{1} & \bar{2} & \bar{2} & 2
\end{pmatrix} \times \frac{1}{4}. \tag{66}
$$
Ở đây $\bar{1}$ viết thay cho $-1$ và $\bar{2}$ viết thay cho $-2$.

Ten-xơ cho tích chập vòng bậc $n$ thỏa mãn
$$
t_{i,j,k} = t_{k,-j,i}, \tag{67}
$$
khi xem các chỉ số dưới theo modulo $n$, bởi vì $t_{ijk} = 1$ khi và chỉ khi $i + j \equiv k$ (modulo $n$). Như vậy nếu $(a_{il})$, $(b_{jl})$, $(c_{kl})$ là một thực hiện của tích chập vòng, thì $(c_{kl})$, $(b_{-j,l})$, $(a_{il})$ cũng vậy; cụ thể, ta có thể thực hiện (63) bằng cách biến đổi (66) thành
$$
\begin{pmatrix}
1 & 1 & 2 & \bar{2} & 0 \\
1 & \bar{1} & 2 & 2 & \bar{2} \\
1 & 1 & \bar{2} & 2 & 0 \\
1 & \bar{1} & \bar{2} & \bar{2} & 2
\end{pmatrix} \times \frac{1}{4}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & \bar{1} & 1 \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & 1 & \bar{1}
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}. \tag{68}
$$
Bây giờ tất cả các vô hướng phức tạp đều xuất hiện trong ma trận $A$. Điều này rất quan trọng trong thực tế, bởi vì chúng ta thường muốn tính tích chập cho nhiều giá trị của $y_0$, $y_1$, $y_2$, $y_3$ nhưng ứng với một cách chọn cố định của $x_0$, $x_1$, $x_2$, $x_3$. Trong một tình huống như vậy, các phép toán số học trên các $x$ có thể được thực hiện một lần cho mãi mãi, và ta không cần phải đếm chúng. Như vậy (68) dẫn đến sơ đồ sau đây để tính tích chập vòng $w_0$, $w_1$, $w_2$, $w_3$ khi $x_0$, $x_1$, $x_2$, $x_3$ đã được biết trước:
$$
\begin{gathered}
s_1 = y_0 + y_2, \quad s_2 = y_1 + y_3, \quad s_3 = s_1 + s_2, \quad s_4 = s_1 - s_2, \\
s_5 = y_0 - y_2, \quad s_6 = y_3 - y_1, \quad s_7 = s_5 - s_6; \\
m_1 = \tfrac{1}{4}(x_0 + x_1 + x_2 + x_3) \cdot s_3, \quad m_2 = \tfrac{1}{4}(x_0 - x_1 + x_2 - x_3) \cdot s_4, \\
m_3 = \tfrac{1}{2}(x_0 + x_1 - x_2 - x_3) \cdot s_5, \quad m_4 = \tfrac{1}{2}(-x_0 + x_1 + x_2 - x_3) \cdot s_6, \quad m_5 = \tfrac{1}{2}(x_3 - x_1) \cdot s_7; \\
t_1 = m_1 + m_2, \quad t_2 = m_3 + m_5, \quad t_3 = m_1 - m_2, \quad t_4 = m_4 - m_5; \\
w_0 = t_1 + t_2, \quad w_1 = t_3 + t_4, \quad w_2 = t_1 - t_2, \quad w_3 = t_3 - t_4.
\end{gathered}
\tag{69}
$$
Có $5$ phép nhân và $15$ phép cộng, trong khi định nghĩa của tích chập vòng bao gồm $16$ phép nhân và $12$ phép cộng. Chúng ta sẽ chứng minh ở phần sau rằng $5$ phép nhân là cần thiết.

<!-- [Vol. 2 | Book Page 512 | PDF Page 524] -->
Quay trở lại bài toán nhân ban đầu (54) của chúng ta, bằng cách sử dụng (62), ta đã suy ra được thực hiện
$$
\begin{pmatrix}
4 & 0 & 1 & 1 & 2 & \bar{2} & 0 \\
0 & 0 & 1 & \bar{1} & 2 & 2 & \bar{2} \\
0 & 4 & 1 & 1 & \bar{2} & 2 & 0
\end{pmatrix} \times \frac{1}{4}, \qquad
\begin{pmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 1 \\
0 & 0 & 1 & \bar{1} & 0 & \bar{1} & 1 \\
0 & 0 & 1 & 1 & \bar{1} & 0 & \bar{1} \\
0 & 1 & 1 & \bar{1} & 0 & 1 & \bar{1}
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & \bar{1} & 1 & \bar{1} & 0 & 1 & \bar{1} \\
0 & 0 & 1 & 1 & \bar{1} & 0 & \bar{1} \\
0 & 0 & 1 & \bar{1} & 0 & \bar{1} & 1 \\
\bar{1} & 0 & 1 & 1 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}. \tag{70}
$$
Sơ đồ này sử dụng nhiều hơn một phép nhân so với số lượng tối thiểu các phép nhân chuỗi, nhưng nó đòi hỏi ít phép nhân tham số hơn rất nhiều so với (57). Tất nhiên, phải thừa nhận rằng sơ đồ này vẫn còn khá phức tạp: Nếu mục tiêu của chúng ta chỉ đơn giản là tính các hệ số $z_0$, $z_1$, $\ldots$, $z_5$ của tích hai đa thức cho trước $(x_0 + x_1 u + x_2 u^2)(y_0 + y_1 u + y_2 u^2 + y_3 u^3)$, như một bài toán làm một lần rồi thôi, thì lựa chọn tốt nhất của chúng ta rất có thể là sử dụng phương pháp hiển nhiên vốn thực hiện $12$ phép nhân và $6$ phép cộng — trừ phi (chẳng hạn) các $x$ và các $y$ là những ma trận. Một sơ đồ khá hấp dẫn khác, đòi hỏi $8$ phép nhân và $18$ phép cộng, xuất hiện trong bài tập 58(b). Hãy lưu ý rằng nếu các $x$ được cố định khi các $y$ thay đổi, thì (70) thực hiện việc tính giá trị với $7$ phép nhân và $17$ phép cộng. Mặc dù sơ đồ này tự bản thân nó không đặc biệt hữu ích, nhưng phép suy diễn của chúng ta đã minh họa những kỹ thuật quan trọng vốn rất hữu ích trong nhiều tình huống khác nhau. Chẳng hạn, Winograd đã sử dụng cách tiếp cận này để tính các biến đổi Fourier với ít phép nhân hơn đáng kể so với mức mà thuật toán biến đổi Fourier nhanh cần đến (xem bài tập 53).

Chúng ta hãy kết thúc mục này bằng cách xác định hạng chính xác của ten-xơ $n \times n \times n$ tương ứng với phép nhân hai đa thức theo modulo một đa thức thứ ba,
$$
\begin{aligned}
z_0 + z_1 u + \cdots &+ z_{n-1} u^{n-1} \\
&= (x_0 + x_1 u + \cdots + x_{n-1} u^{n-1})(y_0 + y_1 u + \cdots + y_{n-1} u^{n-1}) \bmod p(u).
\end{aligned}
\tag{71}
$$
Ở đây $p(u)$ biểu thị một đa thức khởi một cho trước bất kỳ có bậc $n$; cụ thể, $p(u)$ có thể là $u^n - 1$, nên một trong những kết quả từ sự khảo sát của chúng ta sẽ là suy ra hạng của ten-xơ tương ứng với tích chập vòng bậc $n$. Sẽ rất thuận tiện nếu viết $p(u)$ dưới dạng
$$
p(u) = u^n - p_{n-1} u^{n-1} - \cdots - p_1 u - p_0, \tag{72}
$$
sao cho $u^n \equiv p_0 + p_1 u + \cdots + p_{n-1} u^{n-1}$ (modulo $p(u)$).

Phần tử ten-xơ $t_{ijk}$ là hệ số của $u^k$ trong $u^{i+j} \bmod p(u)$; và đây chính là phần tử ở hàng $i$, cột $k$ của ma trận $P^j$, trong đó
$$
P = \begin{pmatrix}
0 & 1 & 0 & \dots & 0 \\
0 & 0 & 1 & \dots & 0 \\
\vdots & \vdots & \vdots & & \vdots \\
0 & 0 & 0 & \dots & 1 \\
p_0 & p_1 & p_2 & \dots & p_{n-1}
\end{pmatrix} \tag{73}
$$
được gọi là *ma trận đồng hành* (companion matrix) của $p(u)$. (Các chỉ số $i$, $j$, $k$ trong phần thảo luận của chúng ta sẽ chạy từ $0$ đến $n - 1$ thay vì từ $1$ đến $n$.) Thật thuận tiện khi chuyển vị

<!-- [Vol. 2 | Book Page 513 | PDF Page 525] -->
ten-xơ này, bởi vì nếu $T_{ijk} = t_{ikj}$ thì các lớp riêng lẻ của $(T_{ijk})$ ứng với $k = 0$, $1$, $2$, $\ldots$, $n - 1$ được cho một cách đơn giản bởi các ma trận
$$
I \qquad P \qquad P^2 \qquad \dots \qquad P^{n-1}. \tag{74}
$$

Các hàng đầu tiên của những ma trận trong (74) lần lượt là các véc-tơ đơn vị $(1, 0, 0, \ldots, 0)$, $(0, 1, 0, \ldots, 0)$, $(0, 0, 1, \ldots, 0)$, $\ldots$, $(0, 0, 0, \ldots, 1)$, suy ra một tổ hợp tuyến tính $\sum_{k=0}^{n-1} v_k P^k$ sẽ là ma trận không khi và chỉ khi các hệ số $v_k$ đều bằng không. Hơn nữa, hầu hết các tổ hợp tuyến tính này thực ra đều là những ma trận không suy biến, bởi vì ta có
$$
\begin{gathered}
(w_0, w_1, \ldots, w_{n-1}) \sum_{k=0}^{n-1} v_k P^k = (0, 0, \ldots, 0) \\
\text{khi và chỉ khi} \qquad v(u)w(u) \equiv 0 \pmod{p(u)},
\end{gathered}
$$
trong đó $v(u) = v_0 + v_1 u + \cdots + v_{n-1} u^{n-1}$ và $w(u) = w_0 + w_1 u + \cdots + w_{n-1} u^{n-1}$. Như vậy, $\sum_{k=0}^{n-1} v_k P^k$ là một ma trận suy biến khi và chỉ khi đa thức $v(u)$ là một bội của một nhân tử nào đó của $p(u)$. Bây giờ chúng ta đã sẵn sàng để chứng minh kết quả mong muốn.

**Định lý W** (S. Winograd, 1975). *Giả sử $p(u)$ là một đa thức khởi một bậc $n$ có phân tích nhân tử đầy đủ trên một trường vô hạn cho trước là*
$$
p(u) = p_1(u)^{e_1} \ldots p_q(u)^{e_q}. \tag{75}
$$
*Khi đó hạng của ten-xơ (74) tương ứng với các dạng song tuyến tính (71) là $2n - q$ trên trường này.*

*Chứng minh.* Các dạng song tuyến tính có thể được tính giá trị chỉ với $2n - q$ phép nhân chuỗi bằng cách sử dụng các quy tắc (58), (59), (60) theo một cách thức thích hợp, nên chúng ta chỉ cần chứng minh rằng hạng $r$ là $\ge 2n - q$. Phần thảo luận ở trên thiết lập sự kiện rằng $\operatorname{rank}(T_{(ij)k}) = n$; suy ra theo Bổ đề T, mọi thực hiện $n \times r$ $(A, B, C)$ của $(T_{ijk})$ đều có $\operatorname{rank}(C) = n$. Chiến lược của chúng ta sẽ là sử dụng Bổ đề T thêm một lần nữa, bằng cách tìm một véc-tơ $(v_0, v_1, \ldots, v_{n-1})$ có hai tính chất sau đây:
- **i)** Véc-tơ $(v_0, v_1, \ldots, v_{n-1})C$ có nhiều nhất là $q + r - n$ hệ số khác không.
- **ii)** Ma trận $v(P) = \sum_{k=0}^{n-1} v_k P^k$ là không suy biến.

Điều này cùng với Bổ đề T sẽ chứng minh rằng $q + r - n \ge n$, bởi vì đồng nhất thức
$$
\sum_{l=1}^r a_{il} b_{jl} \left(\sum_{k=0}^{n-1} v_k c_{kl}\right) = v(P)_{ij}
$$
chỉ ra cách thực hiện ten-xơ $n \times n \times 1$ $v(P)$ có hạng $n$ với $q + r - n$ phép nhân chuỗi.

Để thuận tiện, ta có thể giả sử rằng $n$ cột đầu tiên của $C$ là độc lập tuyến tính. Gọi $D$ là ma trận $n \times n$ sao cho $n$ cột đầu tiên của $DC$ bằng ma trận đơn vị. Mục tiêu của chúng ta sẽ đạt được nếu tồn tại một tổ hợp tuyến tính $(v_0, v_1, \ldots, v_{n-1})$ của nhiều nhất là $q$ hàng của $D$, sao cho $v(P)$ không suy biến; một véc-tơ như vậy sẽ thỏa mãn các điều kiện (i) và (ii).

<!-- [Vol. 2 | Book Page 514 | PDF Page 526] -->
Vì các hàng của $D$ là độc lập tuyến tính, không một nhân tử bất khả quy $p_\lambda(u)$ nào có thể chia hết các đa thức tương ứng với mọi hàng. Khi biết một véc-tơ
$$
w = (w_0, w_1, \ldots, w_{n-1}),
$$
hãy gọi $\operatorname{covered}(w)$ là tập hợp tất cả các $\lambda$ sao cho $w(u)$ không phải là một bội của $p_\lambda(u)$. Từ hai véc-tơ $v$ và $w$ ta có thể tìm được một tổ hợp tuyến tính $v + \alpha w$ sao cho
$$
\operatorname{covered}(v + \alpha w) = \operatorname{covered}(v) \cup \operatorname{covered}(w), \tag{76}
$$
với một $\alpha$ nào đó trong trường. Lý do là nếu $\lambda$ được phủ bởi $v$ hoặc $w$ nhưng không phải bởi cả hai, thì $\lambda$ được phủ bởi $v + \alpha w$ với mọi $\alpha$ khác không; nếu $\lambda$ được phủ bởi cả $v$ lẫn $w$ nhưng $\lambda$ lại không được phủ bởi $v + \alpha w$, thì $\lambda$ được phủ bởi $v + \beta w$ với mọi $\beta \ne \alpha$. Bằng cách thử $q + 1$ giá trị khác nhau của $\alpha$, ít nhất một giá trị phải mang lại (76). Bằng cách này ta có thể xây dựng một cách có hệ thống một tổ hợp tuyến tính của nhiều nhất là $q$ hàng của $D$, phủ tất cả các $\lambda$ với $1 \le \lambda \le q$. $\blacksquare$

Một trong những hệ quả quan trọng nhất của Định lý W là hạng của một ten-xơ có thể phụ thuộc vào trường mà từ đó chúng ta rút ra các phần tử của thực hiện $(A, B, C)$. Chẳng hạn, hãy xét ten-xơ tương ứng với tích chập vòng bậc $5$; điều này tương đương với phép nhân các đa thức $\bmod p(u) = u^5 - 1$. Trên trường số hữu tỉ, phân tích nhân tử đầy đủ của $p(u)$ là $(u - 1) \times (u^4 + u^3 + u^2 + u + 1)$ theo bài tập 4.6.2–32, nên hạng của ten-xơ là $10 - 2 = 8$. Mặt khác, phân tích nhân tử đầy đủ trên trường số thực, viết theo số $\phi = \frac{1}{2}(1 + \sqrt{5}\,)$, là $(u - 1)(u^2 + \phi u + 1)(u^2 - \phi^{-1} u + 1)$; như vậy, hạng chỉ còn là $7$, nếu ta cho phép các số thực tùy ý xuất hiện trong $A$, $B$, $C$. Trên trường số phức thì hạng là $5$. Hiện tượng này không xảy ra ở các ten-xơ hai chiều (các ma trận), nơi mà hạng có thể được xác định bằng cách tính định thức của các ma trận con và kiểm tra xem có bằng $0$ hay không. Hạng của một ma trận không thay đổi khi trường chứa các phần tử của nó được nhúng vào một trường lớn hơn, nhưng hạng của một ten-xơ *có thể* giảm xuống khi trường trở nên lớn hơn.

Trong bài báo giới thiệu Định lý W [*Math. Systems Theory* **10** (1977), 169–180], Winograd đã tiếp tục chỉ ra rằng *mọi* thực hiện của (71) trong $2n - q$ phép nhân chuỗi đều tương ứng với việc sử dụng (59), khi $q$ lớn hơn $1$. Hơn nữa ông đã chỉ ra rằng cách duy nhất để tính các hệ số của $x(u)y(u)$ trong $\deg(x) + \deg(y) + 1$ phép nhân chuỗi là sử dụng phép nội suy hoặc sử dụng (58) với một đa thức tách thành các nhân tử bậc nhất phân biệt trong trường. Cuối cùng ông đã chứng minh rằng cách duy nhất để tính $x(u)y(u) \bmod p(u)$ trong $2n - 1$ phép nhân chuỗi khi $q = 1$ về bản chất là sử dụng (60). Những kết quả này đúng cho *mọi* chuỗi đa thức, chứ không chỉ những chuỗi "chuẩn tắc". Ông đã mở rộng các kết quả này sang đa thức nhiều biến trong *SICOMP* **9** (1980), 225–229.

Hạng ten-xơ của một ten-xơ $m \times n \times 2$ tùy ý trong một trường đủ lớn đã được xác định bởi Joseph Ja'Ja', *SICOMP* **8** (1979), 443–462; *JACM* **27** (1980), 822–830. Xem thêm phần thảo luận thú vị của ông về các dạng song tuyến tính giao hoán trong *SICOMP* **9** (1980), 713–728. Tuy nhiên, bài toán tính hạng ten-xơ của một ten-xơ $n \times n \times n$ tùy ý trên bất kỳ trường hữu hạn nào là NP-đầy đủ [J. Håstad, *Journal of Algorithms* **11** (1990), 644–654].

<!-- [Vol. 2 | Book Page 515 | PDF Page 527] -->
**Tài liệu đọc thêm.** Trong mục này chúng ta mới chỉ chạm tới bề nổi của một chủ đề vô cùng rộng lớn mà trong đó nhiều lý thuyết đẹp đẽ đang dần hé lộ. Những sự trình bày toàn diện hơn đáng kể có thể được tìm thấy trong các cuốn sách *Computational Complexity of Algebraic and Numeric Problems* của A. Borodin và I. Munro (New York: American Elsevier, 1975); *Polynomial and Matrix Computations* **1** của D. Bini và V. Pan (Boston: Birkhäuser, 1994); *Algebraic Complexity Theory* của P. Bürgisser, M. Clausen, và M. Amin Shokrollahi (Heidelberg: Springer, 1997).

### BÀI TẬP

**1.** $[15]$ Đâu là một cách tốt để tính giá trị một đa thức "lẻ"
$$
u(x) = u_{2n+1} x^{2n+1} + u_{2n-1} x^{2n-1} + \cdots + u_1 x?
$$

**► 2.** $[M20]$ Thay vì tính $u(x + x_0)$ bằng các bước H1 và H2 như trong nội dung chính, hãy thảo luận việc áp dụng quy tắc Horner (2) khi phép nhân và phép cộng *đa thức* được sử dụng thay cho số học trong miền của các hệ số.

**3.** $[20]$ Đưa ra một phương pháp tương tự như quy tắc Horner, để tính giá trị một đa thức theo hai biến $\sum_{i+j \le n} u_{ij} x^i y^j$. (Đa thức này có $(n + 1)(n + 2)/2$ hệ số, và "tổng bậc" của nó là $n$.) Hãy đếm số lượng phép cộng và phép nhân mà bạn sử dụng.

**4.** $[M20]$ Nội dung chính chỉ ra rằng sơ đồ (3) vượt trội hơn quy tắc Horner khi chúng ta tính giá trị một đa thức với các hệ số thực tại một điểm phức $z$. Hãy so sánh (3) với quy tắc Horner khi *cả* các hệ số lẫn biến $z$ đều là các số phức; có bao nhiêu phép nhân và phép cộng-trừ (thực) được đòi hỏi bởi mỗi phương pháp?

**5.** $[M15]$ Đếm số lượng phép nhân và phép cộng mà quy tắc bậc hai (4) đòi hỏi.

**6.** $[22]$ (L. de Jong và J. van Leeuwen.) Chỉ ra cách cải tiến các bước S1, $\ldots$, S4 của thuật toán Shaw–Traub bằng cách chỉ tính khoảng $\frac{1}{2}n$ lũy thừa của $x_0$.

**7.** $[M25]$ Các số $\beta_0$, $\ldots$, $\beta_n$ có thể được tính như thế nào để (6) có giá trị bằng $u(x_0 + kh)$ với mọi số nguyên $k$?

**8.** $[M20]$ Lũy thừa giai thừa $x^{\underline{k}}$ được định nghĩa là $k!\binom{x}{k} = x(x - 1) \ldots (x - k + 1)$. Hãy giải thích cách tính giá trị $u_n x^{\underline{n}} + \cdots + u_1 x^{\underline{1}} + u_0$ với nhiều nhất là $n$ phép nhân và $2n - 1$ phép cộng, bắt đầu với $x$ và $n + 3$ hằng số $u_n$, $\ldots$, $u_0$, $1$, $n - 1$.

**9.** $[M25]$ (H. J. Ryser.) Chỉ ra rằng nếu $X = (x_{ij})$ là một ma trận $n \times n$, thì
$$
\operatorname{per}(X) = \sum (-1)^{n - \epsilon_1 - \cdots - \epsilon_n} \prod_{1 \le i \le n} \sum_{1 \le j \le n} \epsilon_j x_{ij}
$$
lấy tổng trên tất cả $2^n$ cách chọn $\epsilon_1$, $\ldots$, $\epsilon_n$ bằng $0$ hoặc $1$ một cách độc lập. Hãy đếm số lượng phép toán cộng và nhân cần thiết để tính giá trị $\operatorname{per}(X)$ bằng công thức này.

**10.** $[M21]$ Định thức dương của một ma trận $n \times n$ $X = (x_{ij})$ có thể được tính như sau: Bắt đầu với $n$ đại lượng $x_{11}$, $x_{12}$, $\ldots$, $x_{1n}$. Với $1 \le k < n$, giả sử rằng $\binom{n}{k}$ đại lượng $A_{kS}$ đã được tính, cho mọi tập con $k$-phần tử $S$ của $\{1, 2, \ldots, n\}$, trong đó $A_{kS} = \sum x_{1j_1} \ldots x_{kj_k}$ lấy tổng trên tất cả $k!$ hoán vị $j_1 \ldots j_k$ của các phần tử thuộc $S$; sau đó lập tất cả các tổng
$$
A_{(k+1)S} = \sum_{j \in S} A_{k(S \setminus \{j\})} x_{(k+1)j}.
$$
Ta có $\operatorname{per}(X) = A_{n\{1,\ldots,n\}}$. Phương pháp này đòi hỏi bao nhiêu phép cộng và phép nhân? Cần bao nhiêu bộ nhớ tạm thời?

<!-- [Vol. 2 | Book Page 516 | PDF Page 528] -->

**11.** $[M46]$ Có cách nào để tính giá trị định thức dương của một ma trận $n \times n$ tổng quát bằng cách sử dụng ít hơn $2^n$ phép toán số học hay không?

**12.** $[M50]$ Số lượng phép nhân tối thiểu cần thiết để lập tích của hai ma trận $n \times n$ là bao nhiêu? Số mũ $\omega$ nhỏ nhất sao cho $O(n^{\omega+\epsilon})$ phép nhân là đủ với mọi $\epsilon > 0$ là bao nhiêu? (Hãy tìm các cận trên và cận dưới tốt cho $n$ nhỏ cũng như $n$ lớn.)

**13.** $[M23]$ Tìm biến đổi ngược của biến đổi Fourier rời rạc tổng quát (37), bằng cách biểu diễn $F(t_1, \ldots, t_n)$ theo các giá trị của $f(s_1, \ldots, s_n)$. [*Gợi ý:* Xem Công thức 1.2.9–(13).]

**► 14.** $[HM28]$ (*Các biến đổi Fourier nhanh.*) Chỉ ra rằng sơ đồ (40) có thể được sử dụng để tính biến đổi Fourier rời rạc một chiều
$$
f(s) = \sum_{0 \le t < 2^n} F(t)\,\omega^{st}, \qquad \omega = e^{2\pi i/2^n}, \qquad 0 \le s < 2^n,
$$
bằng cách sử dụng số học trên các số phức. Hãy ước lượng số lượng phép toán số học được thực hiện.

**► 15.** $[HM28]$ *Tỷ sai phân* (divided difference) cấp $n$ $f(x_0, x_1, \ldots, x_n)$ của một hàm $f(x)$ tại $n + 1$ điểm phân biệt $x_0$, $x_1$, $\ldots$, $x_n$ được định nghĩa bởi công thức
$$
f(x_0, x_1, \ldots, x_n) = \bigl(f(x_0, x_1, \ldots, x_{n-1}) - f(x_1, \ldots, x_{n-1}, x_n)\bigr) / (x_0 - x_n),
$$
với $n > 0$. Như vậy $f(x_0, x_1, \ldots, x_n) = \sum_{k=0}^n f(x_k) / \prod_{0 \le j \le n,\, j \ne k} (x_k - x_j)$ là một hàm đối xứng của $n + 1$ đối số của nó. (a) Chứng minh rằng $f(x_0, \ldots, x_n) = f^{(n)}(\theta)/n!$, với một $\theta$ nào đó nằm giữa $\min(x_0, \ldots, x_n)$ và $\max(x_0, \ldots, x_n)$, nếu đạo hàm cấp $n$ $f^{(n)}(x)$ tồn tại và liên tục. [*Gợi ý:* Chứng minh đồng nhất thức
$$
\begin{aligned}
f(x_0, x_1, \ldots, x_n) = \int_0^1 dt_1 \int_0^{t_1} dt_2 \ldots \int_0^{t_{n-1}} dt_n\, f^{(n)}\bigl(x_0(1 - t_1) &+ x_1(t_1 - t_2) + \cdots \\
&+ x_{n-1}(t_{n-1} - t_n) + x_n(t_n - 0)\bigr).
\end{aligned}
$$
Công thức này cũng định nghĩa $f(x_0, x_1, \ldots, x_n)$ theo một cách thức hữu ích khi các $x_j$ không phân biệt.] (b) Nếu $y_j = f(x_j)$, hãy chỉ ra rằng $\alpha_j = f(x_0, \ldots, x_j)$ trong đa thức nội suy Newton (42).

**16.** $[M22]$ Làm thế nào chúng ta có thể dễ dàng tính được các hệ số của $u_{[n]}(x) = u_n x^n + \cdots + u_0$, nếu ta được cho các giá trị của $x_0$, $x_1$, $\ldots$, $x_{n-1}$, $\alpha_0$, $\alpha_1$, $\ldots$, $\alpha_n$ trong đa thức nội suy Newton (42)?

**17.** $[M20]$ Chỉ ra rằng công thức nội suy (45) rút gọn về một biểu thức rất đơn giản liên quan đến các hệ số nhị thức khi $x_k = x_0 + kh$ với $0 \le k \le n$. [*Gợi ý:* Xem bài tập 1.2.6–48.]

**18.** $[M20]$ Nếu sơ đồ bậc bốn (9) được đổi thành
$$
y = (x + \alpha_0)x + \alpha_1, \qquad u(x) = \bigl((y - x + \alpha_2)y + \alpha_3\bigr)\alpha_4,
$$
thì những công thức nào để tính các $\alpha_j$ theo các $u_k$ sẽ thay thế chỗ của (10)?

**► 19.** $[M24]$ Giải thích cách xác định các hệ số thích nghi $\alpha_0$, $\alpha_1$, $\ldots$, $\alpha_5$ trong (11) từ các hệ số $u_5$, $\ldots$, $u_1$, $u_0$ của $u(x)$, và tìm các $\alpha$ cho đa thức cụ thể $u(x) = x^5 + 5x^4 - 10x^3 - 50x^2 + 13x + 60$.

**► 20.** $[21]$ Viết một chương trình `MIX` tính giá trị một đa thức bậc năm theo sơ đồ (11); hãy cố gắng làm cho chương trình hiệu quả nhất có thể, bằng cách thực hiện những điều chỉnh nhỏ đối với (11). Sử dụng các toán tử số học dấu phẩy động `FADD` và `FMUL` của `MIX`, vốn được mô tả trong Mục 4.2.1.

<!-- [Vol. 2 | Book Page 517 | PDF Page 529] -->

**21.** $[20]$ Tìm thêm hai cách nữa để tính giá trị đa thức $x^6 + 13x^5 + 49x^4 + 33x^3 - 61x^2 - 37x + 3$ bằng sơ đồ (12), sử dụng hai nghiệm của (15) vốn chưa được xét trong nội dung chính.

**22.** $[18]$ Sơ đồ để tính giá trị $x^6 - 3x^5 + x^4 - 2x^3 + x^2 - 3x - 1$, bằng cách sử dụng phương pháp của Pan (16), là gì?

**23.** $[HM30]$ (J. Eve.) Giả sử $f(z) = a_n z^n + a_{n-1} z^{n-1} + \cdots + a_0$ là một đa thức bậc $n$ với các hệ số thực, có ít nhất $n - 1$ nghiệm với phần thực không âm. Đặt
$$
\begin{aligned}
g(z) &= a_n z^n + a_{n-2} z^{n-2} + \cdots + a_{n \bmod 2} z^{n \bmod 2}, \\
h(z) &= a_{n-1} z^{n-1} + a_{n-3} z^{n-3} + \cdots + a_{(n-1) \bmod 2} z^{(n-1) \bmod 2}.
\end{aligned}
$$
Giả sử rằng $h(z)$ không đồng nhất bằng không.
- **a)** Chỉ ra rằng $g(z)$ có ít nhất $n - 2$ nghiệm thuần ảo (tức là các nghiệm có phần thực bằng không), và $h(z)$ có ít nhất $n - 3$ nghiệm thuần ảo. [*Gợi ý:* Xét số lần đường đi $f(z)$ quay quanh gốc tọa độ khi $z$ đi vòng quanh đường đi được minh họa trong Hình 16, ứng với một bán kính $R$ đủ lớn.]
- **b)** Chứng minh rằng bình phương của các nghiệm của $g(z) = 0$ và $h(z) = 0$ đều là số thực.

![Hình 16. Chứng minh định lý của Eve.](../../assets/vol2/fig_04_16_eves_theorem.png)

**Hình 16.** Chứng minh định lý của Eve.

**► 24.** $[M24]$ Tìm các giá trị của $c$ và $\alpha_k$, $\beta_k$ thỏa mãn các điều kiện của Định lý E, đối với đa thức $u(x) = (x + 7)(x^2 + 6x + 10)(x^2 + 4x + 5)(x + 1)$. Hãy chọn các giá trị này sao cho $\beta_2 = 0$. Đưa ra hai lời giải khác nhau.

**25.** $[M20]$ Khi phép dựng trong chứng minh của Định lý M được áp dụng cho chuỗi đa thức (kém hiệu quả)
$$
\begin{gathered}
\lambda_1 = \alpha_1 + \lambda_0, \qquad \lambda_2 = -\lambda_0 - \lambda_0, \qquad \lambda_3 = \lambda_1 + \lambda_1, \qquad \lambda_4 = \alpha_2 \times \lambda_3, \\
\lambda_5 = \lambda_0 - \lambda_0, \qquad \lambda_6 = \alpha_6 - \lambda_5, \qquad \lambda_7 = \alpha_7 \times \lambda_6, \qquad \lambda_8 = \lambda_7 \times \lambda_7, \\
\lambda_9 = \lambda_1 \times \lambda_4, \qquad \lambda_{10} = \alpha_8 - \lambda_9, \qquad \lambda_{11} = \lambda_3 - \lambda_{10},
\end{gathered}
$$
thì $\beta_1$, $\beta_2$, $\ldots$, $\beta_9$ có thể được biểu diễn theo $\alpha_1$, $\ldots$, $\alpha_8$ như thế nào?

**► 26.** $[M21]$ (a) Đưa ra chuỗi đa thức tương ứng với quy tắc Horner để tính giá trị các đa thức bậc $n = 3$. (b) Sử dụng phép dựng xuất hiện trong chứng minh Định lý A của nội dung chính, hãy biểu diễn $\kappa_1$, $\kappa_2$, $\kappa_3$, và đa thức kết quả $u(x)$ theo $\beta_1$, $\beta_2$, $\beta_3$, $\beta_4$, và $x$. (c) Chỉ ra rằng tập kết quả thu được trong (b), khi $\beta_1$, $\beta_2$, $\beta_3$, và $\beta_4$ nhận một cách độc lập mọi giá trị thực, bỏ sót một số véc-tơ nhất định trong tập kết quả của (a).

**27.** $[M22]$ Giả sử $R$ là một tập hợp bao hàm tất cả các bộ $(n + 1)$ số thực $(q_n, \ldots, q_1, q_0)$ sao cho $q_n \ne 0$; hãy chứng minh rằng $R$ không thể có nhiều nhất là $n$ bậc tự do.

<!-- [Vol. 2 | Book Page 518 | PDF Page 530] -->

**28.** $[HM20]$ Chỉ ra rằng nếu $f_0(\alpha_1, \ldots, \alpha_s)$, $\ldots$, $f_s(\alpha_1, \ldots, \alpha_s)$ là các đa thức nhiều biến với hệ số nguyên, thì tồn tại một đa thức khác không $g(x_0, \ldots, x_s)$ với hệ số nguyên sao cho $g\bigl(f_0(\alpha_1, \ldots, \alpha_s), \ldots, f_s(\alpha_1, \ldots, \alpha_s)\bigr) = 0$ với mọi số thực $\alpha_1$, $\ldots$, $\alpha_s$. (Suy ra mọi chuỗi đa thức với $s$ tham số đều có nhiều nhất là $s$ bậc tự do.) [*Gợi ý:* Sử dụng các định lý về "sự phụ thuộc đại số" được tìm thấy, chẳng hạn, trong cuốn *Modern Algebra* của B. L. van der Waerden, bản dịch của Fred Blum (New York: Ungar, 1949), Mục 64.]

**► 29.** $[M20]$ Giả sử $R_1$, $R_2$, $\ldots$, $R_m$ đều là các tập hợp gồm những bộ $(n + 1)$ số thực có nhiều nhất là $t$ bậc tự do. Hãy chỉ ra rằng hợp $R_1 \cup R_2 \cup \cdots \cup R_m$ cũng có nhiều nhất là $t$ bậc tự do.

**► 30.** $[M28]$ Chứng minh rằng một chuỗi đa thức với $m_c$ phép nhân chuỗi và $m_p$ phép nhân tham số có nhiều nhất là $2m_c + m_p + \delta_{0m_c}$ bậc tự do. [*Gợi ý:* Tổng quát hóa Định lý M, chỉ ra rằng phép nhân chuỗi đầu tiên và mỗi phép nhân tham số về bản chất chỉ có thể đưa thêm một tham số mới vào tập kết quả.]

**31.** $[M23]$ Chứng minh rằng một chuỗi đa thức có khả năng tính tất cả các đa thức *khởi một* bậc $n$ có ít nhất $\lfloor n/2 \rfloor$ phép nhân và ít nhất $n$ phép cộng-trừ.

**32.** $[M24]$ Tìm một chuỗi đa thức có độ dài ngắn nhất có thể mà tính được tất cả các đa thức có dạng $u_4 x^4 + u_2 x^2 + u_0$; và chứng minh rằng độ dài của nó là tối thiểu.

**► 33.** $[M25]$ Giả sử $n \ge 3$ là số lẻ. Chứng minh rằng một chuỗi đa thức với $\lfloor n/2 \rfloor + 1$ bước nhân không thể tính được tất cả các đa thức bậc $n$ trừ phi nó có ít nhất $n + 2$ bước cộng-trừ. [*Gợi ý:* Xem bài tập 30.]

**34.** $[M26]$ Giả sử $\lambda_0$, $\lambda_1$, $\ldots$, $\lambda_r$ là một chuỗi đa thức mà trong đó tất cả các bước cộng và trừ đều là các bước tham số, và trong đó có ít nhất một phép nhân tham số. Giả sử rằng sơ đồ này có $m$ phép nhân và $k = r - m$ phép cộng-trừ, đồng thời đa thức được tính bởi chuỗi có bậc tối đa là $n$. Hãy chứng minh rằng mọi đa thức tính được bởi chuỗi này, mà hệ số của $x^n$ khác không, đều có thể được tính bởi một chuỗi khác có nhiều nhất là $m$ phép nhân và nhiều nhất là $k$ phép cộng, và không có phép trừ nào; hơn nữa bước cuối cùng của chuỗi mới là phép nhân tham số duy nhất.

**► 35.** $[M25]$ Chỉ ra rằng bất kỳ chuỗi đa thức nào tính một đa thức bậc bốn tổng quát bằng cách sử dụng ba phép nhân đều phải có ít nhất năm phép cộng-trừ. [*Gợi ý:* Giả sử rằng chỉ có bốn phép cộng-trừ, và chỉ ra rằng bài tập 34 áp dụng được; do đó sơ đồ phải có một dạng cụ thể vốn không có khả năng biểu diễn tất cả các đa thức bậc bốn.]

**36.** $[M27]$ Tiếp tục bài tập trước, hãy chỉ ra rằng bất kỳ chuỗi đa thức nào tính một đa thức bậc sáu tổng quát bằng cách chỉ sử dụng bốn phép nhân đều phải có ít nhất bảy phép cộng-trừ.

**37.** $[M21]$ (T. S. Motzkin.) Chỉ ra rằng "hầu hết tất cả" các hàm hữu tỉ có dạng
$$
(u_n x^n + u_{n-1} x^{n-1} + \cdots + u_1 x + u_0)/(x^n + v_{n-1} x^{n-1} + \cdots + v_1 x + v_0),
$$
với các hệ số trong một trường $S$, đều có thể được tính giá trị bằng cách sử dụng sơ đồ
$$
\alpha_1 + \beta_1/\bigl(x + \alpha_2 + \beta_2/\bigl(x + \cdots + \beta_n/(x + \alpha_{n+1})\ldots\bigr)\bigr),
$$
với các $\alpha_j$, $\beta_j$ phù hợp trong $S$. (Sơ đồ phân số liên tục này có $n$ phép chia và $2n$ phép cộng; cụm từ "hầu hết tất cả" các hàm hữu tỉ có nghĩa là tất cả ngoại trừ những hàm mà các hệ số của chúng thỏa mãn một phương trình đa thức không tầm thường nào đó.) Hãy xác định các $\alpha$ và $\beta$ cho hàm hữu tỉ $(x^2 + 10x + 29)/(x^2 + 8x + 19)$.

<!-- [Vol. 2 | Book Page 519 | PDF Page 531] -->

**► 38.** $[HM32]$ (V. Y. Pan, 1962.) Mục đích của bài tập này là chứng minh rằng quy tắc Horner thực sự là tối ưu nếu không thực hiện việc làm thích nghi sơ bộ các hệ số; chúng ta cần $n$ phép nhân và $n$ phép cộng để tính $u_n x^n + \cdots + u_1 x + u_0$, nếu các biến $u_n$, $\ldots$, $u_1$, $u_0$, $x$, và các hằng số tùy ý được cho trước. Hãy xét các chuỗi giống như trước ngoại trừ việc $u_n$, $\ldots$, $u_1$, $u_0$, $x$ mỗi đại lượng đều được xem là các biến; chẳng hạn, ta có thể nói rằng $\lambda_{-j-1} = u_j$, $\lambda_0 = x$. Để chỉ ra rằng quy tắc Horner là tốt nhất, sẽ rất thuận tiện nếu chứng minh một định lý có phần tổng quát hơn: Giả sử $A = (a_{ij})$, $0 \le i \le m$, $0 \le j \le n$, là một ma trận $(m + 1) \times (n + 1)$ gồm các số thực, có hạng $n + 1$; và giả sử $B = (b_0, \ldots, b_m)$ là một véc-tơ gồm các số thực. *Hãy chứng minh rằng bất kỳ chuỗi đa thức nào tính*
$$
P(x; u_0, \ldots, u_n) = \sum_{i=0}^m (a_{i0} u_0 + \cdots + a_{in} u_n + b_i)x^i
$$
*đều bao gồm ít nhất $n$ phép nhân chuỗi.* (Lưu ý rằng điều này không chỉ có nghĩa là chúng ta đang xét một chuỗi cố định nào đó mà trong đó các tham số $\alpha_j$ được gán các giá trị phụ thuộc vào $A$ và $B$; nó có nghĩa là cả bản thân chuỗi *lẫn* các giá trị của các $\alpha$ đều có thể phụ thuộc vào ma trận $A$ và véc-tơ $B$ đã cho. Bất kể $A$, $B$, và các giá trị của $\alpha_j$ được chọn như thế nào, cũng không thể tính được $P(x; u_0, \ldots, u_n)$ mà không thực hiện $n$ phép nhân "bước chuỗi".) Giả thiết $A$ có hạng $n + 1$ kéo theo $m \ge n$. [*Gợi ý:* Chỉ ra rằng từ bất kỳ sơ đồ nào như vậy ta đều có thể suy ra một sơ đồ khác có ít phép nhân chuỗi hơn và có $n$ giảm đi một.]

**39.** $[M29]$ (T. S. Motzkin, 1954.) Chỉ ra rằng các sơ đồ có dạng
$$
w_1 = x(x + \alpha_1) + \beta_1, \qquad w_k = w_{k-1}(w_1 + \gamma_k x + \alpha_k) + \delta_k x + \beta_k \quad\text{với } 1 < k \le m,
$$
trong đó các $\alpha_k$, $\beta_k$ là số thực còn các $\gamma_k$, $\delta_k$ là số nguyên, có thể được sử dụng để tính giá trị tất cả các đa thức khởi một bậc $2m$ trên trường số thực. (Chúng ta có thể phải chọn $\alpha_k$, $\beta_k$, $\gamma_k$, và $\delta_k$ khác nhau cho các đa thức khác nhau.) Hãy cố gắng đặt $\delta_k = 0$ bất cứ khi nào có thể.

**40.** $[M41]$ Cận dưới của số lượng phép nhân trong Định lý C có thể được nâng từ $\lfloor n/2 \rfloor + 1$ lên $\lceil n/2 \rceil + 1$ hay không? (Xem bài tập 33.)

**41.** $[22]$ Chỉ ra rằng phần thực và phần ảo của $(a + bi)(c + di)$ có thể thu được bằng cách thực hiện $3$ phép nhân và $5$ phép cộng các số thực, trong đó hai phép cộng chỉ liên quan đến $a$ và $b$.

**42.** $[36]$ (M. Paterson và L. Stockmeyer.) (a) Chứng minh rằng một chuỗi đa thức với $m \ge 2$ phép nhân chuỗi có nhiều nhất là $m^2 + 1$ bậc tự do. (b) Chỉ ra rằng với mọi $n \ge 2$ đều tồn tại các đa thức bậc $n$, có tất cả các hệ số đều bằng $0$ hoặc $1$, không thể được tính giá trị bởi bất kỳ chuỗi đa thức nào với ít hơn $\lfloor \sqrt{n}\,\rfloor$ phép nhân, nếu ta đòi hỏi mọi tham số $\alpha_j$ đều phải là các số nguyên. (c) Chỉ ra rằng mọi đa thức bậc $n$ với hệ số nguyên đều có thể được tính giá trị bởi một thuật toán thuần số nguyên thực hiện nhiều nhất là $2\lfloor \sqrt{n}\,\rfloor$ phép nhân, nếu ta không bận tâm đến việc mình thực hiện bao nhiêu phép cộng.

**43.** $[22]$ Giải thích cách tính giá trị $x^n + \cdots + x + 1$ với $2l(n + 1) - 2$ phép nhân và $l(n + 1)$ phép cộng (không có phép chia hay phép trừ nào), trong đó $l(n)$ là hàm được nghiên cứu ở Mục 4.6.3.

**► 44.** $[M25]$ Chỉ ra rằng mọi đa thức khởi một $u(x) = x^n + u_{n-1} x^{n-1} + \cdots + u_0$ đều có thể được tính giá trị với $\frac{1}{2}n + O(\log n)$ phép nhân và $\le \frac{5}{4}n$ phép cộng, bằng cách sử dụng các tham số $\alpha_1$, $\alpha_2$, $\ldots$ vốn là những đa thức theo $u_{n-1}$, $u_{n-2}$, $\ldots$ với các hệ số nguyên. [*Gợi ý:* Trước hết hãy xét trường hợp $n = 2^l$.]

<!-- [Vol. 2 | Book Page 520 | PDF Page 532] -->

**► 45.** $[HM22]$ Giả sử $(t_{ijk})$ là một ten-xơ $m \times n \times s$, và giả sử $F$, $G$, $H$ là các ma trận không suy biến có kích thước tương ứng là $m \times m$, $n \times n$, $s \times s$. Nếu
$$
T_{ijk} = \sum_{i'=1}^m \sum_{j'=1}^n \sum_{k'=1}^s F_{ii'} G_{jj'} H_{kk'} t_{i'j'k'}
$$
với mọi $i$, $j$, $k$, hãy chứng minh rằng ten-xơ $(T_{ijk})$ có cùng hạng với $(t_{ijk})$. [*Gợi ý:* Xét xem điều gì xảy ra khi $F^{-1}$, $G^{-1}$, $H^{-1}$ được áp dụng theo cùng cách đó cho $(T_{ijk})$.]

**46.** $[M28]$ Chứng minh rằng mọi cặp $(z_1, z_2)$ gồm các dạng song tuyến tính theo $(x_1, x_2)$ và $(y_1, y_2)$ đều có thể được tính giá trị với nhiều nhất là ba phép nhân chuỗi. Nói cách khác, hãy chỉ ra rằng mọi ten-xơ $2 \times 2 \times 2$ đều có hạng $\le 3$.

**47.** $[M25]$ Chứng minh rằng với mọi $m$, $n$, và $s$ đều tồn tại một ten-xơ $m \times n \times s$ có hạng ít nhất là $\lceil mns/(m + n + s) \rceil$. Ngược lại, hãy chỉ ra rằng mọi ten-xơ $m \times n \times s$ đều có hạng nhiều nhất là $mns/\max(m, n, s)$.

**48.** $[M21]$ Nếu $(t_{ijk})$ và $(t'_{ijk})$ là các ten-xơ có kích thước tương ứng là $m \times n \times s$ và $m' \times n' \times s'$, thì *tổng trực tiếp* (direct sum) $(t_{ijk}) \oplus (t'_{ijk}) = (t''_{ijk})$ của chúng là ten-xơ $(m + m') \times (n + n') \times (s + s')$ được định nghĩa bởi $t''_{ijk} = t_{ijk}$ nếu $i \le m$, $j \le n$, $k \le s$; $t''_{ijk} = t'_{i-m,j-n,k-s}$ nếu $i > m$, $j > n$, $k > s$; và $t''_{ijk} = 0$ trong các trường hợp còn lại. *Tích trực tiếp* (direct product) $(t_{ijk}) \otimes (t'_{ijk}) = (t'''_{ijk})$ của chúng là ten-xơ $mm' \times nn' \times ss'$ được định nghĩa bởi $t_{\langle ii' \rangle \langle jj' \rangle \langle kk' \rangle} = t_{ijk} t'_{i'j'k'}$. Hãy suy ra các cận trên $\operatorname{rank}(t''_{ijk}) \le \operatorname{rank}(t_{ijk}) + \operatorname{rank}(t'_{ijk})$ và $\operatorname{rank}(t'''_{ijk}) \le \operatorname{rank}(t_{ijk}) \cdot \operatorname{rank}(t'_{ijk})$.

**► 49.** $[HM25]$ Chỉ ra rằng hạng của một ten-xơ $m \times n \times 1$ $(t_{ijk})$ trùng với hạng của nó khi xét như một ma trận $m \times n$ $(t_{ij1})$, theo định nghĩa truyền thống của hạng ma trận là số lượng tối đa các hàng độc lập tuyến tính.

**50.** $[HM20]$ (S. Winograd.) Giả sử $(t_{ijk})$ là ten-xơ $mn \times n \times m$ tương ứng với phép nhân một ma trận $m \times n$ với một véc-tơ cột $n \times 1$. Hãy chứng minh rằng hạng của $(t_{ijk})$ là $mn$.

**► 51.** $[M24]$ (S. Winograd.) Hãy thiết kế một thuật toán cho tích chập vòng bậc $2$ sử dụng $2$ phép nhân và $4$ phép cộng, không tính các phép toán trên các $x_i$. Tương tự, hãy thiết kế một thuật toán cho bậc $3$, sử dụng $4$ phép nhân và $11$ phép cộng. (Xem (69), vốn giải quyết bài toán tương tự cho bậc $4$.)

**52.** $[M25]$ (S. Winograd.) Giả sử $n = n'n''$ trong đó $n' \perp n''$. Khi biết các sơ đồ chuẩn tắc cho các tích chập vòng bậc $n'$ và $n''$, sử dụng tương ứng $(m', m'')$ phép nhân chuỗi, $(p', p'')$ phép nhân tham số, và $(a', a'')$ phép cộng, hãy chỉ ra cách xây dựng một sơ đồ chuẩn tắc cho tích chập vòng bậc $n$ sử dụng $m'm''$ phép nhân chuỗi, $p'n'' + m'p''$ phép nhân tham số, và $a'n'' + m'a''$ phép cộng.

**53.** $[HM40]$ (S. Winograd.) Giả sử $\omega$ là một căn đơn vị phức bậc $m$, và xét biến đổi Fourier rời rạc một chiều
$$
f(s) = \sum_{t=1}^m F(t)\,\omega^{st}, \qquad\text{với } 1 \le s \le m.
$$
- **a)** Khi $m = p^e$ là một lũy thừa của một số nguyên tố lẻ, hãy chỉ ra rằng các sơ đồ chuẩn tắc hiệu quả để tính các tích chập vòng bậc $(p - 1)p^k$, với $0 \le k < e$, sẽ dẫn đến những thuật toán hiệu quả để tính biến đổi Fourier trên $m$ số phức. Hãy đưa ra một phép dựng tương tự cho trường hợp $p = 2$.
- **b)** Khi $m = m'm''$ và $m' \perp m''$, hãy chỉ ra rằng các thuật toán biến đổi Fourier cho $m'$ và $m''$ có thể được kết hợp lại để mang lại một thuật toán biến đổi Fourier cho $m$ phần tử.

<!-- [Vol. 2 | Book Page 521 | PDF Page 533] -->

**54.** $[M23]$ Định lý W nói tới một trường vô hạn. Một trường hữu hạn phải có bao nhiêu phần tử để chứng minh của Định lý W vẫn giữ nguyên hiệu lực?

**55.** $[HM22]$ Xác định hạng của ten-xơ (74) khi $P$ là một ma trận $n \times n$ *tùy ý*.

**56.** $[M32]$ (V. Strassen.) Chỉ ra rằng bất kỳ chuỗi đa thức nào tính giá trị một họ các *dạng toàn phương* (quadratic forms) $\sum_{i=1}^n \sum_{j=1}^n \tau_{ijk} x_i x_k$ với $1 \le k \le s$ đều phải sử dụng tổng cộng ít nhất là $\frac{1}{2}\operatorname{rank}(\tau_{ijk} + \tau_{jik})$ phép nhân chuỗi. [*Gợi ý:* Chỉ ra rằng số lượng tối thiểu các phép nhân chuỗi là hạng nhỏ nhất của $(t_{ijk})$ lấy trên mọi ten-xơ $(t_{ijk})$ sao cho $t_{ijk} + t_{jik} = \tau_{ijk} + \tau_{jik}$ với mọi $i$, $j$, $k$.] Hãy sử dụng điều này để chứng minh rằng bất kỳ chuỗi đa thức nào tính giá trị một họ các dạng song tuyến tính (47) tương ứng với một ten-xơ $(t_{ijk})$, dù là chuẩn tắc hay bất chuẩn tắc, đều phải sử dụng ít nhất là $\frac{1}{2}\operatorname{rank}(t_{ijk})$ phép nhân chuỗi.

**57.** $[M20]$ Chỉ ra rằng các biến đổi Fourier nhanh có thể được sử dụng để tính các hệ số của tích $x(u)y(u)$ của hai đa thức bậc $n$ cho trước, bằng cách sử dụng $O(n \log n)$ phép toán cộng và nhân (chính xác) các số phức. [*Gợi ý:* Xét tích các biến đổi Fourier của các hệ số.]

**58.** $[HM28]$ (a) Chỉ ra rằng bất kỳ thực hiện $(A, B, C)$ nào của ten-xơ nhân đa thức (55) đều phải có tính chất sau đây: Mọi tổ hợp tuyến tính khác không của ba hàng trong $A$ đều phải là một véc-tơ có ít nhất bốn phần tử khác không; và mọi tổ hợp tuyến tính khác không của bốn hàng trong $B$ đều phải có ít nhất ba phần tử khác không. (b) Tìm một thực hiện $(A, B, C)$ của (55) chỉ sử dụng $0$, $+1$, và $-1$ làm các phần tử, trong đó $r = 8$. Hãy cố gắng sử dụng càng nhiều số $0$ càng tốt.

**► 59.** $[M40]$ (H. J. Nussbaumer, 1980.) Nội dung chính định nghĩa tích chập vòng của hai dãy $(x_0, x_1, \ldots, x_{n-1})$ và $(y_0, y_1, \ldots, y_{n-1})$ là dãy $(z_0, z_1, \ldots, z_{n-1})$ trong đó $z_k = x_0 y_k + \cdots + x_k y_0 + x_{k+1} y_{n-1} + \cdots + x_{n-1} y_{k+1}$. Chúng ta hãy định nghĩa *tích chập phản vòng* (negacyclic convolution) một cách tương tự, nhưng với
$$
z_k = x_0 y_k + \cdots + x_k y_0 - (x_{k+1} y_{n-1} + \cdots + x_{n-1} y_{k+1}).
$$
Hãy xây dựng các thuật toán hiệu quả cho tích chập vòng và tích chập phản vòng trên tập số nguyên khi $n$ là một lũy thừa của $2$. Các thuật toán của bạn phải xử lý hoàn toàn bằng số nguyên, và chúng chỉ được thực hiện nhiều nhất là $O(n \log n)$ phép nhân cùng nhiều nhất là $O(n \log n \log\log n)$ phép cộng hoặc phép trừ hoặc phép chia các số chẵn cho $2$. [*Gợi ý:* Một tích chập vòng cấp $2n$ có thể được quy về tích chập vòng và tích chập phản vòng cấp $n$, bằng cách sử dụng (59).]

**60.** $[M27]$ (V. Y. Pan.) Bài toán nhân ma trận $(m \times n)$ nhân $(n \times s)$ tương ứng với một ten-xơ $mn \times ns \times sm$ $(t_{\langle i,j' \rangle \langle j,k' \rangle \langle k,i' \rangle})$ trong đó $t_{\langle i,j' \rangle \langle j,k' \rangle \langle k,i' \rangle} = 1$ khi và chỉ khi $i' = i$ và $j' = j$ và $k' = k$. Hạng của ten-xơ $T(m, n, s)$ này là số $r$ nhỏ nhất sao cho tồn tại các số $a_{ij'l}$, $b_{jk'l}$, $c_{ki'l}$ thỏa mãn
$$
\sum_{\substack{1 \le i \le m \\ 1 \le j \le n \\ 1 \le k \le s}} x_{ij} y_{jk} z_{ki} = \sum_{1 \le l \le r} \left(\sum_{\substack{1 \le i \le m \\ 1 \le j' \le n}} a_{ij'l} x_{ij'}\right) \left(\sum_{\substack{1 \le j \le n \\ 1 \le k' \le s}} b_{jk'l} y_{jk'}\right) \left(\sum_{\substack{1 \le k \le s \\ 1 \le i' \le m}} c_{ki'l} z_{ki'}\right).
$$
Gọi $M(n)$ là hạng của $T(n, n, n)$. Mục đích của bài tập này là khai thác tính đối xứng của một biểu diễn tam tuyến tính như vậy, thu được những thực hiện hiệu quả của phép nhân ma trận trên tập số nguyên khi $m = n = s = 2\nu$. Để thuận tiện, ta chia tập chỉ số $\{1, \ldots, n\}$ thành hai tập con $O = \{1, 3, \ldots, n - 1\}$ và $E = \{2, 4, \ldots, n\}$ gồm $\nu$ phần tử mỗi tập, và ta thiết lập một tương ứng một-một giữa $O$ và $E$ bằng quy tắc $\tilde{\imath} = i + 1$ nếu $i \in O$; $\tilde{\imath} = i - 1$ nếu $i \in E$. Như vậy ta có $\tilde{\tilde{\imath}} = i$ với mọi chỉ số $i$.

<!-- [Vol. 2 | Book Page 522 | PDF Page 534] -->

- **a)** Đồng nhất thức
$$
abc + ABC = (a + A)(b + B)(c + C) - (a + A)bC - A(b + B)c - aB(c + C)
$$
kéo theo rằng
$$
\sum_{1 \le i,j,k \le n} x_{ij} y_{jk} z_{ki} = \sum_{(i,j,k) \in S} (x_{ij} + x_{\tilde{\kappa}\tilde{\imath}})(y_{jk} + y_{\tilde{\imath}\tilde{\jmath}})(z_{ki} + z_{\tilde{\jmath}\tilde{\kappa}}) - \Sigma_1 - \Sigma_2 - \Sigma_3,
$$
trong đó $S = E \times E \times E \cup E \times E \times O \cup E \times O \times E \cup O \times E \times E$ là tập hợp tất cả các bộ ba chỉ số chứa nhiều nhất một chỉ số lẻ; $\Sigma_1$ là tổng của tất cả các số hạng có dạng $(x_{ij} + x_{\tilde{\kappa}\tilde{\imath}}) y_{jk} z_{\tilde{\jmath}\tilde{\kappa}}$ với $(i, j, k) \in S$; và $\Sigma_2$, $\Sigma_3$ tương tự là các tổng của những số hạng $x_{\tilde{\kappa}\tilde{\imath}}(y_{jk} + y_{\tilde{\imath}\tilde{\jmath}})z_{ki}$, $x_{ij} y_{\tilde{\imath}\tilde{\jmath}}(z_{ki} + z_{\tilde{\jmath}\tilde{\kappa}})$. Hiển nhiên $S$ có $4\nu^3 = \frac{1}{2}n^3$ số hạng. Hãy chỉ ra rằng mỗi tổng trong $\Sigma_1$, $\Sigma_2$, $\Sigma_3$ đều có thể được thực hiện như là tổng của $3\nu^2$ số hạng tam tuyến tính; hơn nữa, nếu $3\nu$ bộ ba có các dạng $(i, i, \tilde{\imath})$ và $(i, \tilde{\imath}, i)$ và $(\tilde{\imath}, i, i)$ bị loại bỏ khỏi $S$, ta có thể điều chỉnh $\Sigma_1$, $\Sigma_2$, và $\Sigma_3$ theo một cách sao cho đồng nhất thức vẫn giữ nguyên hiệu lực, mà không cần thêm vào bất kỳ số hạng tam tuyến tính mới nào. Như vậy $M(n) \le \frac{1}{2}n^3 + \frac{9}{4}n^2 - \frac{3}{2}n$ khi $n$ chẵn.
- **b)** Áp dụng phương pháp của phần (a) để chỉ ra rằng hai bài toán nhân ma trận *độc lập* có kích thước $m \times n \times s$ có thể được thực hiện với $mns + mn + ns + sm$ phép nhân không giao hoán.

**61.** $[M26]$ Giả sử $(t_{ijk})$ là một ten-xơ trên một trường tùy ý. Ta định nghĩa $\operatorname{rank}_d(t_{ijk})$ là giá trị nhỏ nhất của $r$ sao cho tồn tại một thực hiện có dạng
$$
\sum_{l=1}^r a_{il}(u) b_{jl}(u) c_{kl}(u) = t_{ijk} u^d + O(u^{d+1}),
$$
trong đó $a_{il}(u)$, $b_{jl}(u)$, $c_{kl}(u)$ là các đa thức theo $u$ trên trường đó. Như vậy $\operatorname{rank}_0$ là hạng thông thường của một ten-xơ. Hãy chứng minh rằng
- **a)** $\operatorname{rank}_{d+1}(t_{ijk}) \le \operatorname{rank}_d(t_{ijk})$;
- **b)** $\operatorname{rank}(t_{ijk}) \le \binom{d+2}{2} \operatorname{rank}_d(t_{ijk})$;
- **c)** $\operatorname{rank}_d\bigl((t_{ijk}) \oplus (t'_{ijk})\bigr) \le \operatorname{rank}_d(t_{ijk}) + \operatorname{rank}_d(t'_{ijk})$, theo nghĩa của bài tập 48;
- **d)** $\operatorname{rank}_{d+d'}\bigl((t_{ijk}) \otimes (t'_{ijk})\bigr) \le \operatorname{rank}_d(t_{ijk}) \cdot \operatorname{rank}_{d'}(t'_{ijk})$;
- **e)** $\operatorname{rank}_{d+d'}\bigl((t_{ijk}) \otimes (t'_{ijk})\bigr) \le \operatorname{rank}_{d'}\bigl(r(t'_{ijk})\bigr)$, trong đó $r = \operatorname{rank}_d(t_{ijk})$ và $rT$ ký hiệu tổng trực tiếp $T \oplus \cdots \oplus T$ của $r$ bản sao của $T$.

**62.** $[M24]$ *Hạng biên* (border rank) của $(t_{ijk})$, ký hiệu bởi $\underline{\operatorname{rank}}(t_{ijk})$, là $\min_{d \ge 0} \operatorname{rank}_d(t_{ijk})$, trong đó $\operatorname{rank}_d$ được định nghĩa ở bài tập 61. Hãy chứng minh rằng ten-xơ $\bigl(\begin{smallmatrix} 1 & 0 \\ 0 & 1 \end{smallmatrix}\bigr)\bigl(\begin{smallmatrix} 0 & 1 \\ 0 & 0 \end{smallmatrix}\bigr)$ có hạng bằng $3$ nhưng có hạng biên bằng $2$, trên mọi trường.

**63.** $[HM30]$ Giả sử $T(m, n, s)$ là ten-xơ cho phép nhân ma trận như trong bài tập 60, và gọi $M(N)$ là hạng của $T(N, N, N)$.
- **a)** Chỉ ra rằng $T(m, n, s) \otimes T(M, N, S) = T(mM, nN, sS)$.
- **b)** Chỉ ra rằng $\operatorname{rank}_d\bigl(T(mN, nN, sN)\bigr) \le \operatorname{rank}_d\bigl(M(N)T(m, n, s)\bigr)$ (xem bài tập 61(e)).
- **c)** Nếu $T(m, n, s)$ có hạng $\le r$, hãy chỉ ra rằng $M(N) = O\bigl(N^{\omega(m,n,s,r)}\bigr)$ khi $N \to \infty$, trong đó $\omega(m, n, s, r) = 3 \log r / \log mns$.
- **d)** Nếu $T(m, n, s)$ có hạng biên $\le r$, hãy chỉ ra rằng $M(N) = O\bigl(N^{\omega(m,n,s,r)}(\log N)^2\bigr)$.

**64.** $[M30]$ (A. Schönhage.) Chỉ ra rằng $\operatorname{rank}_2\bigl(T(3, 3, 3)\bigr) \le 21$, nên $M(N) = O(N^{2.78})$.

**► 65.** $[M27]$ (A. Schönhage.) Chỉ ra rằng $\operatorname{rank}_2\bigl(T(m, 1, n) \oplus T(1, (m - 1)(n - 1), 1)\bigr) = mn + 1$. *Gợi ý:* Xét dạng tam tuyến tính
$$
\sum_{i=1}^m \sum_{j=1}^n (x_i + u X_{ij})(y_j + u Y_{ij})(Z + u^2 z_{ij}) - (x_1 + \cdots + x_m)(y_1 + \cdots + y_n)Z
$$

<!-- [Vol. 2 | Book Page 523 | PDF Page 535] -->
khi $\sum_{i=1}^m X_{ij} = \sum_{j=1}^n Y_{ij} = 0$.

**66.** $[HM33]$ Bây giờ chúng ta có thể sử dụng kết quả của bài tập 65 để làm sắc nét hơn các cận tiệm cận của bài tập 63.
- **a)** Chứng minh rằng giới hạn $\omega = \lim_{n \to \infty} \log M(n) / \log n$ tồn tại.
- **b)** Chứng minh rằng $(mns)^{\omega/3} \le \underline{\operatorname{rank}}\bigl(T(m, n, s)\bigr)$.
- **c)** Gọi $t$ là ten-xơ $T(m, n, s) \oplus T(M, N, S)$. Chứng minh rằng $(mns)^{\omega/3} + (MNS)^{\omega/3} \le \underline{\operatorname{rank}}(t)$. *Gợi ý:* Xét các tích trực tiếp của $t$ với chính nó.
- **d)** Do đó $16^{\omega/3} + 9^{\omega/3} \le 17$, và ta có $\omega < 2.55$.

**67.** $[HM40]$ (D. Coppersmith và S. Winograd.) Bằng cách tổng quát hóa các bài tập 65 và 66 chúng ta có thể thu được những cận trên thậm chí còn tốt hơn nữa cho $\omega$.
- **a)** Ta nói rằng ten-xơ $(t_{ijk})$ là *không suy biến* (nondegenerate) nếu $\operatorname{rank}(t_{i(jk)}) = m$, $\operatorname{rank}(t_{j(ki)}) = n$, và $\operatorname{rank}(t_{k(ij)}) = s$, theo ký hiệu của Bổ đề T. Hãy chứng minh rằng ten-xơ $T(m, n, s)$ cho phép nhân ma trận $mn \times ns$ là không suy biến.
- **b)** Chỉ ra rằng tổng trực tiếp của các ten-xơ không suy biến là không suy biến.
- **c)** Một ten-xơ $m \times n \times s$ $t$ với thực hiện $(A, B, C)$ có độ dài $r$ được gọi là *cải thiện được* (improvable) nếu nó không suy biến và tồn tại các phần tử khác không $d_1$, $\ldots$, $d_r$ sao cho $\sum_{l=1}^r a_{il} b_{jl} d_l = 0$ với $1 \le i \le m$ và $1 \le j \le n$. Hãy chứng minh rằng trong một trường hợp như vậy $t \oplus T(1, q, 1)$ có hạng biên $\le r$, trong đó $q = r - m - n$. *Gợi ý:* Tồn tại các ma trận $q \times r$ $V$ và $W$ sao cho $\sum_{l=1}^r v_{il} b_{jl} d_l = \sum_{l=1}^r a_{il} w_{jl} d_l = 0$ và $\sum_{l=1}^r v_{il} w_{jl} d_l = \delta_{ij}$ với mọi $i$ và $j$ có liên quan.
- **d)** Giải thích tại sao kết quả của bài tập 65 lại là một trường hợp đặc biệt của (c).
- **e)** Chứng minh rằng $\operatorname{rank}\bigl(T(m, n, s)\bigr) \le r$ kéo theo
$$
\operatorname{rank}_2\bigl(T(m, n, s) \oplus T(1, r - n(m + s - 1), 1)\bigr) \le r + n.
$$
- **f)** Do đó $\omega$ nhỏ hơn thực sự so với $\log M(n)/\log n$ với mọi $n > 1$.
- **g)** Tổng quát hóa (c) sang trường hợp trong đó $(A, B, C)$ chỉ thực hiện $t$ theo nghĩa yếu hơn của bài tập 61.
- **h)** Từ (d) ta có $\underline{\operatorname{rank}}\bigl(T(3, 1, 3) \oplus T(1, 4, 1)\bigr) \le 10$; như vậy theo bài tập 61(d) ta cũng có $\underline{\operatorname{rank}}\bigl(T(9, 1, 9) \oplus 2T(3, 4, 3) \oplus T(1, 16, 1)\bigr) \le 100$. Hãy chứng minh rằng nếu ta chỉ đơn giản xóa đi các hàng của $A$ và $B$ tương ứng với $16 + 16$ biến của $T(1, 16, 1)$, ta sẽ thu được một thực hiện của $T(9, 1, 9) \oplus 2T(3, 4, 3)$ vốn là cải thiện được. Do đó trên thực tế ta có $\underline{\operatorname{rank}}\bigl(T(9, 1, 9) \oplus 2T(3, 4, 3) \oplus T(1, 34, 1)\bigr) \le 100$.
- **i)** Tổng quát hóa bài tập 66(c), hãy chỉ ra rằng
$$
\sum_{p=1}^t (m_p n_p s_p)^{\omega/3} \le \underline{\operatorname{rank}}\left(\bigoplus_{p=1}^t T(m_p, n_p, s_p)\right).
$$
- **j)** Do đó $\omega < 2.5$.

**68.** $[M45]$ Có cách nào để tính giá trị đa thức
$$
\sum_{1 \le i < j \le n} x_i x_j = x_1 x_2 + \cdots + x_{n-1} x_n
$$
với ít hơn $n - 1$ phép nhân và $2n - 4$ phép cộng hay không? (Có $\binom{n}{2}$ số hạng.)

**► 69.** $[HM27]$ (V. Strassen, 1973.) Chỉ ra rằng định thức (31) của một ma trận $n \times n$ có thể được tính giá trị bằng cách thực hiện $O(n^5)$ phép nhân và $O(n^5)$ phép cộng hoặc phép trừ, mà không có phép chia nào. [*Gợi ý:* Xét $\det(I + Y)$ trong đó $Y = X - I$.]

<!-- [Vol. 2 | Book Page 524 | PDF Page 536] -->

**► 70.** $[HM25]$ *Đa thức đặc trưng* $f_X(\lambda)$ của một ma trận $X$ được định nghĩa là $\det(\lambda I - X)$. Hãy chứng minh rằng nếu $X = \bigl(\begin{smallmatrix} x & u \\ v & Y \end{smallmatrix}\bigr)$, trong đó $X$, $u$, $v$, và $Y$ có kích thước tương ứng là $n \times n$, $1 \times (n - 1)$, $(n - 1) \times 1$, và $(n - 1) \times (n - 1)$, thì ta có
$$
f_X(\lambda) = f_Y(\lambda)\left(\lambda - x - \frac{uv}{\lambda} - \frac{uYv}{\lambda^2} - \frac{uY^2v}{\lambda^3} - \cdots\right).
$$
Chỉ ra rằng hệ thức này cho phép chúng ta tính các hệ số của $f_X$ với khoảng $\frac{1}{4}n^4$ phép nhân, $\frac{1}{4}n^4$ phép cộng-trừ, và không có phép chia nào. *Gợi ý:* Sử dụng đồng nhất thức
$$
\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \begin{pmatrix} I & 0 \\ 0 & D \end{pmatrix} \begin{pmatrix} A - BD^{-1}C & B \\ 0 & I \end{pmatrix} \begin{pmatrix} I & 0 \\ D^{-1}C & I \end{pmatrix},
$$
đúng với mọi ma trận $A$, $B$, $C$, và $D$ có kích thước tương ứng là $l \times l$, $l \times m$, $m \times l$, và $m \times m$ khi $D$ không suy biến.

**► 71.** $[HM30]$ Một *chuỗi thương-đa thức* (quolynomial chain) giống như một chuỗi đa thức ngoại trừ việc nó cho phép cả phép chia cũng như phép cộng, phép trừ, và phép nhân. Hãy chứng minh rằng nếu $f(x_1, \ldots, x_n)$ có thể được tính bởi một chuỗi thương-đa thức có $m$ phép nhân chuỗi và $d$ phép chia, thì $f(x_1, \ldots, x_n)$ cùng tất cả $n$ đạo hàm riêng của nó $\partial f(x_1, \ldots, x_n)/\partial x_k$ với $1 \le k \le n$ có thể được tính bởi một chuỗi thương-đa thức đơn lẻ có nhiều nhất là $3m + d$ phép nhân chuỗi và $2d$ phép chia. (Hệ quả là, chẳng hạn, bất kỳ phương pháp hiệu quả nào để tính định thức của một ma trận cũng đều dẫn đến một phương pháp hiệu quả để tính tất cả các phần phụ đại số của nó, suy ra một phương pháp hiệu quả để tính ma trận nghịch đảo.)

**72.** $[M48]$ Liệu có thể xác định được hạng của một ten-xơ cho trước bất kỳ $(t_{ijk})$ trên, chẳng hạn, trường số hữu tỉ, sau một số hữu hạn bước hay không?

**73.** $[HM25]$ (J. Morgenstern, 1973.) Chứng minh rằng bất kỳ chuỗi đa thức nào cho biến đổi Fourier rời rạc (37) cũng đều có ít nhất $\frac{1}{2}m_1 \ldots m_n \lg m_1 \ldots m_n$ phép cộng-trừ, nếu không có phép nhân chuỗi nào và nếu mỗi phép nhân tham số đều là nhân với một hằng số giá trị phức có $|\alpha_j| \le 1$. *Gợi ý:* Xét các ma trận của những phép biến đổi tuyến tính được tính bởi $k$ bước đầu tiên.

**74.** $[HM35]$ (A. Nozaki, 1978.) Hầu hết lý thuyết về việc tính giá trị đa thức đều quan tâm đến các cận trên số phép nhân chuỗi, nhưng phép nhân với các hằng số không nguyên cũng có thể mang tính thiết yếu. Mục đích của bài tập này là phát triển một lý thuyết thích hợp về các hằng số. Ta hãy nói rằng các véc-tơ $v_1$, $\ldots$, $v_s$ gồm những số thực là *Z-phụ thuộc* (Z-dependent) nếu tồn tại các số nguyên $(k_1, \ldots, k_s)$ sao cho $\gcd(k_1, \ldots, k_s) = 1$ và $k_1 v_1 + \cdots + k_s v_s$ là một véc-tơ thuần nguyên. Nếu không tồn tại bộ $(k_1, \ldots, k_s)$ nào như vậy, các véc-tơ $v_1$, $\ldots$, $v_s$ được gọi là *Z-độc lập* (Z-independent).
- **a)** Chứng minh rằng nếu các cột của một ma trận $r \times s$ $V$ là Z-độc lập, thì các cột của $VU$ cũng vậy, khi $U$ là một ma trận đơn mô-đun (unimodular matrix — một ma trận gồm các số nguyên có định thức bằng $\pm 1$) kích thước $s \times s$ bất kỳ.
- **b)** Giả sử $V$ là một ma trận $r \times s$ có các cột Z-độc lập. Chứng minh rằng một chuỗi đa thức để tính giá trị các phần tử của $Vx$ từ các đầu vào $x_1$, $\ldots$, $x_s$, trong đó $x = (x_1, \ldots, x_s)^T$, cần ít nhất $s$ phép nhân.
- **c)** Giả sử $V$ là một ma trận $r \times t$ có $s$ cột Z-độc lập. Chứng minh rằng một chuỗi đa thức để tính giá trị các phần tử của $Vx$ từ các đầu vào $x_1$, $\ldots$, $x_t$, trong đó $x = (x_1, \ldots, x_t)^T$, cần ít nhất $s$ phép nhân.
- **d)** Chỉ ra cách tính cặp giá trị $\{x/2 + y,\, x + y/3\}$ từ $x$ và $y$ bằng cách chỉ sử dụng một phép nhân, mặc dù cần tới hai phép nhân để tính cặp giá trị $\{x/2 + y,\, x + y/2\}$.
