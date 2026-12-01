<!-- [Vol. 2 | Book Page 229 | PDF Page 241] -->

> *Những con số làm tròn luôn luôn sai.*
> — SAMUEL JOHNSON (1750)

> *Tôi sẽ nói bằng những con số làm tròn, tuy không chính xác tuyệt đối,*
> *nhưng cũng không cách quá xa sự thật đến mức làm thay đổi đáng kể kết quả.*
> — THOMAS JEFFERSON (1824)

## 4.2.2. Độ chính xác của số học dấu phẩy động

Tính toán dấu phẩy động về bản chất là không chính xác, và người lập trình rất dễ sử dụng sai nó khiến cho các kết quả tính ra hầu như chỉ toàn là "nhiễu" (noise). Một trong những bài toán chính của giải tích số là xác định xem kết quả của những phương pháp số nhất định sẽ chính xác đến mức nào. Ở đây tồn tại một khoảng cách về độ tin cậy: Chúng ta không biết nên tin vào câu trả lời của máy tính đến đâu. Những người mới sử dụng máy tính giải quyết vấn đề này bằng cách ngầm tin tưởng máy tính như một thẩm quyền không bao giờ sai; họ có xu hướng tin rằng tất cả các chữ số của một kết quả in ra đều có nghĩa. Những người dùng máy tính đã vỡ mộng lại có cách tiếp cận hoàn toàn trái ngược; họ luôn nơm nớp lo sợ rằng các kết quả của mình hầu như vô nghĩa. Nhiều nhà toán học nghiêm túc đã cố gắng phân tích một dãy các phép toán dấu phẩy động một cách chặt chẽ, nhưng lại thấy nhiệm vụ này nan giải đến mức họ đành cố gắng bằng lòng với những lập luận hợp lý (plausibility arguments) để thay thế.

Một sự khảo sát thấu đáo các kỹ thuật phân tích sai số nằm ngoài phạm vi của cuốn sách này, nhưng trong mục hiện tại chúng ta sẽ nghiên cứu một số đặc tính mức thấp của sai số số học dấu phẩy động. Mục tiêu của chúng ta là khám phá cách thức thực hiện số học dấu phẩy động sao cho tạo điều kiện thuận lợi nhất có thể cho những phân tích hợp lý về sự lan truyền sai số.

Một cách sơ bộ (nhưng khá hữu ích) để biểu thị hành vi của số học dấu phẩy động có thể dựa trên khái niệm "chữ số có nghĩa" (significant figures) hay *sai số tương đối* (relative error). Nếu ta biểu diễn một số thực chính xác $x$ bên trong máy tính bằng cách sử dụng xấp xỉ $\hat{x} = x(1 + \epsilon)$, thì đại lượng $\epsilon = (\hat{x} - x)/x$ được gọi là sai số tương đối của phép xấp xỉ. Nói một cách đại khái, các phép toán nhân và chia dấu phẩy động không làm phóng đại sai số tương đối lên quá nhiều; nhưng phép trừ dấu phẩy động của hai đại lượng gần bằng nhau (và phép cộng dấu phẩy động, $u \oplus v$, trong đó $u$ gần bằng $-v$) có thể làm tăng sai số tương đối lên rất lớn. Vì vậy ta có một quy tắc kinh nghiệm tổng quát, đó là sự mất mát đáng kể về độ chính xác thường được dự kiến ở những phép cộng và phép trừ như vậy, chứ không phải ở các phép nhân và phép chia. Mặt khác, tình huống này có phần nghịch lý và cần được hiểu cho đúng, bởi lẽ những phép cộng và phép trừ "xấu" đó lại luôn được thực hiện với độ chính xác hoàn hảo! (Xem bài tập 25.)

Một trong những hệ quả của sự thiếu tin cậy có thể xảy ra ở phép cộng dấu phẩy động là luật kết hợp bị phá vỡ:

$$(u \oplus v) \oplus w \ne u \oplus (v \oplus w), \qquad \text{với nhiều bộ } u, v, w. \tag{1}$$

Ví dụ,

$$\begin{aligned}
(11111113. \oplus -11111111.) \oplus 7.5111111 &= 2.0000000 \oplus 7.5111111 = 9.5111111; \\
11111113. \oplus (-11111111. \oplus 7.5111111) &= 11111113. \oplus -11111103. = 10.000000.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 230 | PDF Page 242] -->

(Tất cả các ví dụ trong mục này đều được cho trong số học thập phân dấu phẩy động tám chữ số, với các số mũ được chỉ ra bằng một dấu thập phân tường minh. Hãy nhớ lại rằng, giống như trong Mục 4.2.1, các ký hiệu $\oplus$, $\ominus$, $\otimes$, $\oslash$ được dùng để chỉ các phép toán dấu phẩy động tương ứng với các phép toán chính xác $+$, $-$, $\times$, $/$.)

Trước sự thất bại của luật kết hợp, lời bình luận của bà La Touche xuất hiện ở đầu chương này lại rất có lý khi xét đối với số học dấu phẩy động. Các ký hiệu toán học như "$a_1 + a_2 + a_3$" hay "$\sum_{k=1}^n a_k$" về bản chất dựa trên giả định về tính kết hợp, vì vậy một lập trình viên phải đặc biệt cẩn thận để không ngầm giả định rằng luật kết hợp là đúng.

### A. Cách tiếp cận tiên đề hóa.

Mặc dù luật kết hợp không còn hiệu lực, luật giao hoán

$$u \oplus v = v \oplus u \tag{2}$$

vẫn nghiệm đúng, và quy luật này có thể là một tài sản khái niệm quý giá trong lập trình cũng như trong việc phân tích chương trình. Phương trình (2) gợi ý rằng ta nên tìm kiếm thêm các ví dụ về những quy luật quan trọng *được* thỏa mãn bởi $\oplus$, $\ominus$, $\otimes$, và $\oslash$; hoàn toàn hợp lý khi nói rằng *các thường trình dấu phẩy động nên được thiết kế sao cho bảo toàn càng nhiều quy luật toán học thông thường càng tốt.* Nếu có nhiều tiên đề nghiệm đúng hơn, việc viết các chương trình tốt sẽ trở nên dễ dàng hơn, và các chương trình cũng trở nên dễ chuyển đổi (portable) hơn từ máy này sang máy khác.

Do đó, ta hãy xét một số quy luật cơ bản khác vẫn nghiệm đúng đối với các phép toán dấu phẩy động chuẩn hóa như được mô tả ở mục trước. Trước hết ta có

$$\begin{align}
u \ominus v &= u \oplus -v; \tag{3} \\
-(u \oplus v) &= -u \oplus -v; \tag{4} \\
u \oplus v &= 0 \qquad \text{khi và chỉ khi} \qquad v = -u; \tag{5} \\
u \oplus 0 &= u. \tag{6}
\end{align}$$

Từ các quy luật này ta có thể suy ra những đồng nhất thức khác; chẳng hạn (bài tập 1),

$$u \ominus v = -(v \ominus u). \tag{7}$$

Các đồng nhất thức từ (2) đến (6) dễ dàng được suy ra từ các thuật toán trong Mục 4.2.1. Quy tắc dưới đây ít hiển nhiên hơn một chút:

$$\text{nếu} \qquad u \le v \qquad \text{thì} \qquad u \oplus w \le v \oplus w. \tag{8}$$

Thay vì cố gắng chứng minh quy tắc này bằng cách phân tích Thuật toán 4.2.1A, ta hãy quay trở lại nguyên lý cơ bản mà dựa vào đó thuật toán kia đã được thiết kế. (Các chứng minh bằng thuật toán không phải lúc nào cũng dễ hơn các chứng minh toán học.) Ý tưởng của chúng ta là các phép toán dấu phẩy động phải thỏa mãn

$$\begin{aligned}
u \oplus v &= \operatorname{round}(u + v), &\qquad u \ominus v &= \operatorname{round}(u - v), \\
u \otimes v &= \operatorname{round}(u \times v), &\qquad u \oslash v &= \operatorname{round}(u / v),
\end{aligned} \tag{9}$$

<!-- [Vol. 2 | Book Page 231 | PDF Page 243] -->

trong đó $\operatorname{round}(x)$ ký hiệu xấp xỉ dấu phẩy động tốt nhất của $x$ như được định nghĩa trong Thuật toán 4.2.1N. Ta có

$$\begin{align}
\operatorname{round}(-x) &= -\operatorname{round}(x), \tag{10} \\
x \le y \qquad &\text{kéo theo} \qquad \operatorname{round}(x) \le \operatorname{round}(y), \tag{11}
\end{align}$$

và các hệ thức nền tảng này mang lại ngay lập tức các tính chất từ (2) đến (8). Ta cũng có thể viết ra thêm một số đồng nhất thức nữa:

$$\begin{gathered}
u \otimes v = v \otimes u, \qquad (-u) \otimes v = -(u \otimes v), \qquad 1 \otimes v = v; \\
u \otimes v = 0 \qquad \text{khi và chỉ khi} \qquad u = 0 \text{ hoặc } v = 0; \\
(-u) \oslash v = u \oslash (-v) = -(u \oslash v); \\
0 \oslash v = 0, \qquad u \oslash 1 = u, \qquad u \oslash u = 1.
\end{gathered}$$

Nếu $u \le v$ và $w > 0$, thì $u \otimes w \le v \otimes w$ và $u \oslash w \le v \oslash w$; ngoài ra $w \oslash u \ge w \oslash v$ khi $v \ge u > 0$. Nếu $u \oplus v = u + v$, thì $(u \oplus v) \ominus v = u$; và nếu $u \otimes v = u \times v \ne 0$, thì $(u \otimes v) \oslash v = u$. Ta thấy rằng vẫn có mặt một mức độ quy củ đáng kể bất chấp sự thiếu chính xác của các phép toán dấu phẩy động, một khi mọi thứ đã được định nghĩa đúng đắn.

Tất nhiên, một số quy tắc quen thuộc của đại số vẫn vắng bóng một cách rõ rệt trong bộ sưu tập các đồng nhất thức ở trên. Luật kết hợp cho phép nhân dấu phẩy động không hoàn toàn đúng tuyệt đối, như được chỉ ra trong bài tập 3, còn luật phân phối giữa $\otimes$ và $\oplus$ có thể thất bại khá nặng nề: Đặt $u = 20000.000$, $v = -6.0000000$, và $w = 6.0000003$; khi đó

$$\begin{aligned}
(u \otimes v) \oplus (u \otimes w) &= -120000.00 \oplus 120000.01 = .010000000 \\
u \otimes (v \oplus w) &= 20000.000 \otimes .00000030000000 = .0060000000
\end{aligned}$$

nên

$$u \otimes (v \oplus w) \ne (u \otimes v) \oplus (u \otimes w). \tag{12}$$

Mặt khác, ta thực sự có $b \otimes (v \oplus w) = (b \otimes v) \oplus (b \otimes w)$, khi $b$ là cơ số dấu phẩy động, bởi vì

$$\operatorname{round}(bx) = b\operatorname{round}(x). \tag{13}$$

(Nói một cách chặt chẽ, các đồng nhất thức và bất đẳng thức mà ta đang xem xét trong mục này ngầm giả sử rằng hiện tượng tràn mũ dưới và tràn mũ trên không xảy ra. Hàm $\operatorname{round}(x)$ không xác định khi $\lvert x \rvert$ quá nhỏ hoặc quá lớn, và các phương trình như (13) chỉ nghiệm đúng khi cả hai vế đều xác định.)

Sự thất bại của bất đẳng thức cơ bản Cauchy

$$(x_1^2 + \dots + x_n^2)(y_1^2 + \dots + y_n^2) \ge (x_1 y_1 + \dots + x_n y_n)^2$$

là một ví dụ quan trọng khác về sự đổ vỡ của đại số truyền thống khi có mặt số học dấu phẩy động. Bài tập 7 chỉ ra rằng bất đẳng thức Cauchy có thể thất bại ngay cả trong trường hợp đơn giản $n = 2$, $x_1 = x_2 = 1$. Những lập trình viên mới vào nghề khi

<!-- [Vol. 2 | Book Page 232 | PDF Page 244] -->

tính độ lệch chuẩn của một số quan sát bằng cách sử dụng công thức sách giáo khoa

$$\sigma = \sqrt{\biggl( n \sum_{1 \le k \le n} x_k^2 - \biggl(\sum_{1 \le k \le n} x_k\biggr)^2 \biggr) \bigg/ n(n - 1)} \tag{14}$$

thường thấy mình rơi vào cảnh khai căn bậc hai của một số âm! Một cách tốt hơn nhiều để tính kỳ vọng (trung bình) và độ lệch chuẩn bằng số học dấu phẩy động là sử dụng các công thức truy hồi

$$\begin{align}
M_1 &= x_1, &\qquad M_k &= M_{k-1} \oplus (x_k \ominus M_{k-1}) \oslash k, \tag{15} \\
S_1 &= 0, &\qquad S_k &= S_{k-1} \oplus (x_k \ominus M_{k-1}) \otimes (x_k \ominus M_k), \tag{16}
\end{align}$$

với $2 \le k \le n$, trong đó $\sigma = \sqrt{S_n / (n - 1)}$. [Xem B. P. Welford, *Technometrics* **4** (1962), 419–420.] Với phương pháp này $S_n$ không bao giờ có thể âm, và ta tránh được những vấn đề nghiêm trọng khác gặp phải bởi phương pháp cộng dồn tổng ngây thơ, như được chỉ ra trong bài tập 16. (Xem bài tập 19 để biết một kỹ thuật tính tổng cung cấp sự đảm bảo thậm chí còn tốt hơn nữa về độ chính xác.)

Mặc dù các quy luật đại số không phải lúc nào cũng nghiệm đúng một cách tuyệt đối, ta thường có thể chỉ ra rằng chúng không lệch đi quá xa. Khi $b^{e-1} \le x < b^e$, ta có $\operatorname{round}(x) = x + \rho(x)$, trong đó $\lvert \rho(x) \rvert \le \frac{1}{2}b^{e-p}$; suy ra

$$\operatorname{round}(x) = x\bigl(1 + \delta(x)\bigr), \tag{17}$$

trong đó sai số tương đối bị chặn độc lập với $x$:

$$\lvert \delta(x) \rvert = \frac{\lvert \rho(x) \rvert}{\lvert x \rvert} \le \frac{\lvert \rho(x) \rvert}{b^{e-1} + \lvert \rho(x) \rvert} \le \frac{\frac{1}{2}b^{e-p}}{b^{e-1} + \frac{1}{2}b^{e-p}} < \tfrac{1}{2}b^{1-p}. \tag{18}$$

Ta có thể sử dụng bất đẳng thức này để ước lượng sai số tương đối của các phép tính dấu phẩy động chuẩn hóa theo một cách đơn giản, bởi vì $u \oplus v = (u + v)(1 + \delta(u + v))$, v.v.

Để lấy ví dụ về các thủ tục ước lượng sai số điển hình, ta hãy xét luật kết hợp đối với phép nhân. Bài tập 3 chỉ ra rằng $(u \otimes v) \otimes w$ nhìn chung không bằng $u \otimes (v \otimes w)$; nhưng tình hình trong trường hợp này tốt hơn nhiều so với trường hợp của luật kết hợp đối với phép cộng (1) và luật phân phối (12). Trên thực tế, ta có

$$\begin{aligned}
(u \otimes v) \otimes w &= \bigl((uv)(1 + \delta_1)\bigr) \otimes w = uvw(1 + \delta_1)(1 + \delta_2), \\
u \otimes (v \otimes w) &= u \otimes \bigl((vw)(1 + \delta_3)\bigr) = uvw(1 + \delta_3)(1 + \delta_4),
\end{aligned}$$

với $\delta_1, \delta_2, \delta_3, \delta_4$ nào đó, miễn là không xảy ra tràn mũ dưới hay tràn mũ trên, trong đó $\lvert \delta_j \rvert < \frac{1}{2}b^{1-p}$ với mỗi $j$. Suy ra

$$\frac{(u \otimes v) \otimes w}{u \otimes (v \otimes w)} = \frac{(1 + \delta_1)(1 + \delta_2)}{(1 + \delta_3)(1 + \delta_4)} = 1 + \delta,$$

trong đó

$$\lvert \delta \rvert < 2b^{1-p} / \bigl(1 - \tfrac{1}{2}b^{1-p}\bigr)^2. \tag{19}$$

Con số $b^{1-p}$ xuất hiện thường xuyên đến mức trong các phân tích như vậy, nó đã được đặt cho một cái tên đặc biệt, một *ulp*, viết tắt của "unit in the last place" (một đơn vị ở vị trí cuối cùng của phần phân số). Các phép toán dấu phẩy

<!-- [Vol. 2 | Book Page 233 | PDF Page 245] -->

động chính xác trong phạm vi nửa ulp, và việc tính $uvw$ bằng hai phép nhân dấu phẩy động sẽ chính xác trong phạm vi khoảng một ulp (bỏ qua các số hạng bậc hai). Do đó luật kết hợp cho phép nhân nghiệm đúng trong phạm vi khoảng hai ulp sai số tương đối.

Ta đã chỉ ra rằng $(u \otimes v) \otimes w$ xấp xỉ bằng $u \otimes (v \otimes w)$, ngoại trừ khi tràn mũ trên hoặc tràn mũ dưới gây ra vấn đề. Rất đáng để nghiên cứu kỹ hơn ý tưởng trực giác về sự bằng nhau xấp xỉ này; liệu ta có thể làm cho một phát biểu như vậy trở nên chính xác hơn theo một cách hợp lý hay không?

Những lập trình viên sử dụng số học dấu phẩy động hầu như không bao giờ muốn kiểm tra xem hai giá trị tính ra có bằng nhau tuyệt đối hay không (hoặc ít nhất là họ hầu như không bao giờ nên cố làm như vậy), bởi vì đây là một sự kiện cực kỳ khó xảy ra. Chẳng hạn, nếu một hệ thức truy hồi

$$x_{n+1} = f(x_n)$$

đang được sử dụng, trong đó lý thuyết ở một cuốn sách giáo khoa nào đó nói rằng $x_n$ tiến tới một giới hạn khi $n \to \infty$, thì thường sẽ là một sai lầm nếu chờ cho đến khi $x_{n+1} = x_n$ với một $n$ nào đó, bởi lẽ dãy $x_n$ có thể tuần hoàn với một chu kỳ dài hơn do việc làm tròn các kết quả trung gian. Thủ tục đúng đắn là chờ cho đến khi $\lvert x_{n+1} - x_n \rvert < \delta$, với một số $\delta$ được chọn thích hợp nào đó; nhưng vì ta không nhất thiết biết trước bậc độ lớn của $x_n$, nên thậm chí còn tốt hơn nữa nếu chờ cho đến khi

$$\lvert x_{n+1} - x_n \rvert \le \epsilon\lvert x_n \rvert; \tag{20}$$

lúc này $\epsilon$ là một con số dễ chọn hơn nhiều. Hệ thức (20) là một cách nói khác rằng $x_{n+1}$ và $x_n$ xấp xỉ bằng nhau; và cuộc thảo luận của chúng ta chỉ ra rằng một quan hệ "xấp xỉ bằng" sẽ hữu ích hơn quan hệ bằng nhau truyền thống khi liên quan đến các tính toán dấu phẩy động, giá như ta có thể định nghĩa được một quan hệ xấp xỉ thích hợp.

Nói cách khác, sự kiện là tính bằng nhau nghiêm ngặt của các giá trị dấu phẩy động có rất ít tầm quan trọng ngụ ý rằng ta cần phải có một phép toán mới, *so sánh dấu phẩy động* (floating point comparison), nhằm giúp đánh giá các giá trị tương đối của hai đại lượng dấu phẩy động. Các định nghĩa dưới đây dường như thích hợp cho các số dấu phẩy động cơ số $b$, quá $q$, $u = (e_u, f_u)$ và $v = (e_v, f_v)$:

$$\begin{align}
u &\prec v \quad (\epsilon) \qquad \text{khi và chỉ khi} \qquad v - u > \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{21} \\
u &\sim v \quad (\epsilon) \qquad \text{khi và chỉ khi} \qquad \lvert v - u \rvert \le \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{22} \\
u &\succ v \quad (\epsilon) \qquad \text{khi và chỉ khi} \qquad u - v > \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{23} \\
u &\approx v \quad (\epsilon) \qquad \text{khi và chỉ khi} \qquad \lvert v - u \rvert \le \epsilon \min(b^{e_u - q}, b^{e_v - q}). \tag{24}
\end{align}$$

Các định nghĩa này áp dụng được cho cả các giá trị chưa chuẩn hóa cũng như các giá trị đã chuẩn hóa. Hãy chú ý rằng luôn có đúng một trong ba điều kiện $u \prec v$ (chắc chắn nhỏ hơn), $u \sim v$ (xấp xỉ bằng), hoặc $u \succ v$ (chắc chắn lớn hơn) phải nghiệm đúng với bất kỳ cặp giá trị cho trước $u$ và $v$ nào. Quan hệ $u \approx v$ mạnh hơn đôi chút so với $u \sim v$, và nó có thể được đọc là "$u$ về bản chất bằng $v$" (essentially equal). Tất cả các quan hệ đều được đặc tả thông qua một số thực dương $\epsilon$ đo mức độ xấp xỉ đang được xét.

<!-- [Vol. 2 | Book Page 234 | PDF Page 246] -->

Một cách để nhìn nhận các định nghĩa ở trên là gắn một tập hợp "lân cận" $N(u) = \{x \mid \lvert x - u \rvert \le \epsilon b^{e_u - q}\}$ với mỗi số dấu phẩy động $u$; như vậy, $N(u)$ biểu diễn một tập hợp các giá trị nằm gần $u$ dựa trên số mũ của biểu diễn dấu phẩy động của $u$. Theo cách diễn đạt này, ta có $u \prec v$ khi và chỉ khi $N(u) < v$ và $u < N(v)$; $u \sim v$ khi và chỉ khi $u \in N(v)$ hoặc $v \in N(u)$; $u \succ v$ khi và chỉ khi $u > N(v)$ và $N(u) > v$; $u \approx v$ khi và chỉ khi $u \in N(v)$ và $v \in N(u)$. (Ở đây ta đang giả sử rằng tham số $\epsilon$, vốn đo mức độ xấp xỉ, là một hằng số; một ký pháp đầy đủ hơn sẽ chỉ rõ sự phụ thuộc của $N(u)$ vào $\epsilon$.)

Dưới đây là một số hệ quả đơn giản của các định nghĩa (21)–(24):

$$\begin{align}
\text{nếu} \qquad u \prec v \quad (\epsilon) \qquad &\text{thì} \qquad v \succ u \quad (\epsilon); \tag{25} \\
\text{nếu} \qquad u \approx v \quad (\epsilon) \qquad &\text{thì} \qquad u \sim v \quad (\epsilon); \tag{26} \\
u &\approx u \quad (\epsilon); \tag{27} \\
\text{nếu} \qquad u \prec v \quad (\epsilon) \qquad &\text{thì} \qquad u < v; \tag{28} \\
\text{nếu} \qquad u \prec v \quad (\epsilon_1) \quad \text{và} \quad \epsilon_1 \ge \epsilon_2 \qquad &\text{thì} \qquad u \prec v \quad (\epsilon_2); \tag{29} \\
\text{nếu} \qquad u \sim v \quad (\epsilon_1) \quad \text{và} \quad \epsilon_1 \le \epsilon_2 \qquad &\text{thì} \qquad u \sim v \quad (\epsilon_2); \tag{30} \\
\text{nếu} \qquad u \approx v \quad (\epsilon_1) \quad \text{và} \quad \epsilon_1 \le \epsilon_2 \qquad &\text{thì} \qquad u \approx v \quad (\epsilon_2); \tag{31} \\
\text{nếu} \qquad u \prec v \quad (\epsilon_1) \quad \text{và} \quad v \prec w \quad (\epsilon_2) \qquad &\text{thì} \qquad u \prec w \quad \bigl(\min(\epsilon_1, \epsilon_2)\bigr); \tag{32} \\
\text{nếu} \qquad u \approx v \quad (\epsilon_1) \quad \text{và} \quad v \approx w \quad (\epsilon_2) \qquad &\text{thì} \qquad u \sim w \quad (\epsilon_1 + \epsilon_2). \tag{33}
\end{align}$$

Hơn nữa, ta có thể chứng minh không mấy khó khăn rằng

$$\begin{align}
\lvert u - v \rvert &\le \epsilon \lvert u \rvert \quad \text{và} \quad \lvert u - v \rvert \le \epsilon \lvert v \rvert \qquad \text{kéo theo} \qquad u \approx v \quad (\epsilon); \tag{34} \\
\lvert u - v \rvert &\le \epsilon \lvert u \rvert \quad \text{hoặc} \quad \lvert u - v \rvert \le \epsilon \lvert v \rvert \qquad \text{kéo theo} \qquad u \sim v \quad (\epsilon); \tag{35}
\end{align}$$

và ngược lại, đối với các số dấu phẩy động *đã chuẩn hóa* $u$ và $v$, khi $\epsilon < 1$,

$$\begin{align}
u \approx v \quad (\epsilon) \qquad &\text{kéo theo} \qquad \lvert u - v \rvert \le b\epsilon \lvert u \rvert \quad \text{và} \quad \lvert u - v \rvert \le b\epsilon \lvert v \rvert; \tag{36} \\
u \sim v \quad (\epsilon) \qquad &\text{kéo theo} \qquad \lvert u - v \rvert \le b\epsilon \lvert u \rvert \quad \text{hoặc} \quad \lvert u - v \rvert \le b\epsilon \lvert v \rvert. \tag{37}
\end{align}$$

Đặt $\epsilon_0 = b^{1-p}$ là một ulp. Cách suy dẫn ra (17) thiết lập bất đẳng thức $\lvert x - \operatorname{round}(x) \rvert = \lvert \rho(x) \rvert < \frac{1}{2}\epsilon_0 \min(\lvert x \rvert, \lvert \operatorname{round}(x) \rvert)$, suy ra

$$x \approx \operatorname{round}(x) \quad (\tfrac{1}{2}\epsilon_0); \tag{38}$$

từ đó suy ra rằng $u \oplus v \approx u + v \quad (\tfrac{1}{2}\epsilon_0)$, v.v. Luật kết hợp xấp xỉ cho phép nhân đã được suy ra ở trên có thể được diễn đạt lại như sau: Ta có

$$\bigl\lvert (u \otimes v) \otimes w - u \otimes (v \otimes w) \bigr\rvert < \frac{2\epsilon_0}{(1 - \frac{1}{2}\epsilon_0)^2} \bigl\lvert u \otimes (v \otimes w) \bigr\rvert$$

theo (19), và cùng bất đẳng thức đó vẫn đúng khi đổi chỗ $(u \otimes v) \otimes w$ và $u \otimes (v \otimes w)$. Do đó theo (34),

$$(u \otimes v) \otimes w \approx u \otimes (v \otimes w) \quad (\epsilon) \tag{39}$$

bất cứ khi nào $\epsilon \ge 2\epsilon_0 / (1 - \frac{1}{2}\epsilon_0)^2$. Chẳng hạn, nếu $b = 10$ và $p = 8$ ta có thể lấy $\epsilon = 0.00000021$.

<!-- [Vol. 2 | Book Page 235 | PDF Page 247] -->

Các quan hệ $\prec$, $\sim$, $\succ$, và $\approx$ rất hữu ích bên trong các thuật toán số, và vì thế việc cung cấp các thường trình để so sánh các số dấu phẩy động cũng như để thực hiện số học trên chúng là một ý tưởng tốt.

Bây giờ ta hãy chuyển sự chú ý quay trở lại câu hỏi tìm các hệ thức *chính xác* được thỏa mãn bởi các phép toán dấu phẩy động. Thật thú vị khi lưu ý rằng phép cộng và phép trừ dấu phẩy động không hoàn toàn bất trị dưới góc nhìn tiên đề hóa, bởi lẽ chúng thực sự thỏa mãn những đồng nhất thức không tầm thường được phát biểu trong các định lý dưới đây.

**Định lý A.** *Giả sử $u$ và $v$ là các số dấu phẩy động đã chuẩn hóa. Khi đó*

$$\bigl((u \oplus v) \ominus u\bigr) + \Bigl((u \oplus v) \ominus \bigl((u \oplus v) \ominus u\bigr)\Bigr) = u \oplus v, \tag{40}$$

*miễn là không xảy ra tràn mũ trên hoặc tràn mũ dưới.*

Đồng nhất thức trông khá cồng kềnh này có thể được viết lại theo một cách đơn giản hơn: Đặt

$$\begin{aligned}
u' &= (u \oplus v) \ominus v, &\qquad v' &= (u \oplus v) \ominus u; \\
u'' &= (u \oplus v) \ominus v', &\qquad v'' &= (u \oplus v) \ominus u'.
\end{aligned} \tag{41}$$

Về mặt trực giác, $u'$ và $u''$ sẽ là những xấp xỉ của $u$, còn $v'$ và $v''$ sẽ là những xấp xỉ của $v$. Định lý A cho ta biết rằng

$$u \oplus v = u' + v'' = u'' + v'. \tag{42}$$

Đây là một khẳng định mạnh hơn đồng nhất thức

$$u \oplus v = u' \oplus v'' = u'' \oplus v', \tag{43}$$

vốn được suy ra bằng cách làm tròn (42).

*Chứng minh.* Ta nói rằng $t$ là một *phần đuôi* (tail) của $x$ theo modulo $b^e$ nếu

$$t \equiv x \pmod{b^e}, \qquad \lvert t \rvert \le \tfrac{1}{2}b^e; \tag{44}$$

như vậy, $x - \operatorname{round}(x)$ luôn là một phần đuôi của $x$. Chứng minh của Định lý A dựa phần lớn vào sự kiện đơn giản sau đây được chứng minh trong bài tập 11:

**Bổ đề T.** *Nếu $t$ là một phần đuôi của số dấu phẩy động $x$, thì $x \ominus t = x - t$.* $\blacksquare$

Đặt $w = u \oplus v$. Định lý A hiển nhiên đúng khi $w = 0$. Bằng cách nhân tất cả các biến với một lũy thừa thích hợp của $b$, không mất tính tổng quát ta có thể giả sử rằng $e_w = p$. Khi đó $u + v = w + r$, trong đó $r$ là một phần đuôi của $u + v$ theo modulo $1$. Hơn nữa $u' = \operatorname{round}(w - v) = \operatorname{round}(u - r) = u - r - t$, trong đó $t$ là một phần đuôi của $u - r$ theo modulo $b^e$ và $e = e_{u'} - p$.

Nếu $e \le 0$, thì $t \equiv u - r \equiv -v \pmod{b^e}$, suy ra $t$ là một phần đuôi của $-v$ và $v'' = \operatorname{round}(w - u') = \operatorname{round}(v + t) = v + t$; điều này chứng minh (40). Nếu $e > 0$, thì $\lvert u - r \rvert \ge b^p - \frac{1}{2}$; và vì $\lvert r \rvert \le \frac{1}{2}$, ta có $\lvert u \rvert \ge b^p - 1$. Suy ra $u$ là một số nguyên, nên $r$ là một phần đuôi của $v$ theo modulo $1$. Nếu $u' = u$, thì $t = -r$ là một phần đuôi của $-v$. Ngược lại, hệ thức $\operatorname{round}(u - r) \ne u$ kéo theo $\lvert u \rvert = b^p - 1$, $\lvert r \rvert = \frac{1}{2}$, $\lvert u' \rvert = b^p$, $t = r$; một lần nữa $t$ lại là một phần đuôi của $-v$. $\blacksquare$

<!-- [Vol. 2 | Book Page 236 | PDF Page 248] -->

Định lý A thể hiện một tính chất quy củ của phép cộng dấu phẩy động, nhưng nó dường như chưa phải là một kết quả đặc biệt hữu ích. Đồng nhất thức sau đây có ý nghĩa hơn:

**Định lý B.** *Dưới các giả thiết của Định lý A và* (41),

$$u + v = (u \oplus v) + \bigl((u \ominus u') \oplus (v \ominus v'')\bigr). \tag{45}$$

*Chứng minh.* Trên thực tế, ta có thể chỉ ra rằng $u \ominus u' = u - u'$, $v \ominus v'' = v - v''$, và $(u - u') \oplus (v - v'') = (u - u') + (v - v'')$, do đó (45) sẽ được suy ra từ Định lý A. Sử dụng ký hiệu của phép chứng minh liền trước, các hệ thức này tương đương lần lượt với

$$\operatorname{round}(t + r) = t + r, \qquad \operatorname{round}(t) = t, \qquad \operatorname{round}(r) = r. \tag{46}$$

Bài tập 12 thiết lập định lý trong trường hợp đặc biệt $\lvert e_u - e_v \rvert \ge p$. Ngược lại, $u + v$ có tối đa $2p$ chữ số có nghĩa và dễ thấy rằng $\operatorname{round}(r) = r$. Bây giờ nếu $e > 0$, chứng minh của Định lý A chỉ ra rằng $t = -r$ hoặc $t = r = \pm\frac{1}{2}$. Nếu $e \le 0$ ta có $t + r \equiv u$ và $t \equiv -v \pmod{b^e}$; bấy nhiêu là đủ để chứng minh rằng $t + r$ và $t$ làm tròn về chính chúng, miễn là $e_u \ge e$ và $e_v \ge e$. Nhưng hoặc $e_u < 0$ hoặc $e_v < 0$ sẽ mâu thuẫn với giả thiết của chúng ta rằng $\lvert e_u - e_v \rvert < p$, bởi vì $e_w = p$. $\blacksquare$

Định lý B cung cấp *một công thức tường minh cho hiệu số* giữa $u + v$ và $u \oplus v$, thông qua các đại lượng có thể được tính trực tiếp bằng năm phép toán số học dấu phẩy động. Nếu cơ số $b$ là 2 hoặc 3, ta có thể cải thiện kết quả này, thu được giá trị chính xác của số hạng hiệu chỉnh chỉ bằng hai phép toán dấu phẩy động và một phép so sánh (dấu phẩy tĩnh) các giá trị tuyệt đối:

**Định lý C.** *Nếu $b \le 3$ và $\lvert u \rvert \ge \lvert v \rvert$, thì*

$$u + v = (u \oplus v) + \bigl(u \ominus (u \oplus v)\bigr) \oplus v. \tag{47}$$

*Chứng minh.* Tiếp tục tuân theo các quy ước của những chứng minh trước, ta muốn chỉ ra rằng $v \ominus v' = r$. Chỉ cần chỉ ra rằng $v' = w - u$, bởi vì khi đó (46) sẽ cho $v \ominus v' = \operatorname{round}(v - v') = \operatorname{round}(u + v - w) = \operatorname{round}(r) = r$.

Trên thực tế, ta sẽ chứng minh (47) bất cứ khi nào $b \le 3$ và $e_u \ge e_v$. Nếu $e_u \ge p$, thì $r$ là một phần đuôi của $v$ theo modulo $1$, suy ra $v' = w \ominus u = v \ominus r = v - r = w - u$ như mong muốn. Nếu $e_u < p$, thì ta buộc phải có $e_u = p - 1$, và $w - u$ là một bội số của $b^{-1}$; do đó nó sẽ làm tròn về chính nó nếu độ lớn của nó nhỏ hơn $b^{p-1} + b^{-1}$. Vì $b \le 3$, quả thực ta có $\lvert w - u \rvert \le \lvert w - u - v \rvert + \lvert v \rvert \le \frac{1}{2} + (b^{p-1} - b^{-1}) < b^{p-1} + b^{-1}$. Chứng minh hoàn tất. $\blacksquare$

Các chứng minh của Định lý A, B và C không phụ thuộc vào định nghĩa chính xác của $\operatorname{round}(x)$ trong những trường hợp nhập nhằng khi $x$ nằm chính giữa hai số dấu phẩy động liên tiếp; bất kỳ cách giải quyết sự nhập nhằng nào cũng đều đủ cho tính đúng đắn của mọi thứ mà chúng ta đã chứng minh cho đến nay.

Không có quy tắc làm tròn nào có thể là tốt nhất cho mọi ứng dụng. Chẳng hạn, ta thường muốn có một quy tắc đặc biệt khi tính thuế thu nhập của mình. Nhưng đối với hầu hết các tính toán số, chính sách tốt nhất dường như là lược đồ làm tròn được đặc tả trong Thuật toán 4.2.1N, vốn đòi hỏi rằng chữ số có trọng số nhỏ nhất luôn phải

<!-- [Vol. 2 | Book Page 237 | PDF Page 249] -->

được làm thành số chẵn (hoặc luôn là số lẻ) khi một giá trị nhập nhằng được làm tròn. Đây không phải là một chi tiết kỹ thuật vụn vặt chỉ dành cho những người thích bắt bẻ; nó là một cân nhắc thực tiễn quan trọng, bởi lẽ trường hợp nhập nhằng phát sinh thường xuyên một cách đáng ngạc nhiên và một quy tắc làm tròn thiên lệch sẽ tạo ra những kết quả kém đi rõ rệt. Chẳng hạn, hãy xét số học thập phân và giả sử rằng các phần dư bằng 5 luôn được làm tròn lên. Khi đó nếu $u = 1.0000000$ và $v = 0.55555555$ ta có $u \oplus v = 1.5555556$; và nếu ta lấy kết quả này trừ dấu phẩy động đi $v$, ta nhận được $u' = 1.0000001$. Cộng rồi trừ $v$ khỏi $u'$ cho ra $1.0000002$, và lần tiếp theo ta nhận được $1.0000003$, v.v.; kết quả cứ thế lớn dần lên mặc dù ta đang cộng và trừ cùng một giá trị.

Hiện tượng này, được gọi là *sự trôi* (drift), sẽ không xảy ra khi ta sử dụng một quy tắc làm tròn ổn định dựa trên tính chẵn lẻ của chữ số có trọng số nhỏ nhất. Chính xác hơn:

**Định lý D.** $\Bigl(\bigl((u \oplus v) \ominus v\bigr) \oplus v\Bigr) \ominus v = (u \oplus v) \ominus v$.

Ví dụ, nếu $u = 1.2345679$ và $v = -0.23456785$, ta tìm được

$$\begin{aligned}
u \oplus v &= 1.0000000, &\qquad (u \oplus v) \ominus v &= 1.2345678, \\
\bigl((u \oplus v) \ominus v\bigr) \oplus v &= 0.99999995, &\qquad \Bigl(\bigl((u \oplus v) \ominus v\bigr) \oplus v\Bigr) \ominus v &= 1.2345678.
\end{aligned}$$

Chứng minh cho $u$ và $v$ tổng quát dường như đòi hỏi việc phân tích trường hợp còn chi tiết hơn cả trong các định lý ở trên; xem các tài liệu tham khảo bên dưới. $\blacksquare$

Định lý D nghiệm đúng cho cả "làm tròn về số chẵn" (round to even) lẫn "làm tròn về số lẻ" (round to odd); ta nên chọn như thế nào giữa hai khả năng này? Khi cơ số $b$ là số lẻ, các trường hợp nhập nhằng không bao giờ phát sinh ngoại trừ trong phép chia dấu phẩy động, và việc làm tròn trong những trường hợp đó là tương đối không quan trọng. Đối với các cơ số *chẵn*, có lý do để ưu tiên quy tắc sau đây: "Làm tròn về số chẵn khi $b/2$ là số lẻ, làm tròn về số lẻ khi $b/2$ là số chẵn." Chữ số có trọng số nhỏ nhất của một phân số dấu phẩy động thường xuyên xuất hiện như một phần dư cần được làm tròn trong các phép tính tiếp theo, và quy tắc này tránh việc tạo ra chữ số $b/2$ ở vị trí có trọng số nhỏ nhất bất cứ khi nào có thể; tác dụng của nó là cung cấp một sự ghi nhớ nhất định về một phép làm tròn nhập nhằng sao cho phép làm tròn tiếp theo sẽ có xu hướng không bị nhập nhằng. Chẳng hạn, nếu ta làm tròn về số lẻ trong hệ thập phân, việc làm tròn lặp đi lặp lại con số 2.44445 giảm đi mỗi lần một vị trí sẽ dẫn đến dãy 2.4445, 2.445, 2.45, 2.5, 3; nếu ta làm tròn về số chẵn, những tình huống như vậy không xảy ra, mặc dù việc làm tròn lặp đi lặp lại một số như 2.5454 cũng sẽ dẫn đến lượng sai số gần như tương đương. [Xem Roy A. Keir, *Inf. Proc. Letters* **3** (1975), 188–189.] Một số người thích làm tròn về số chẵn trong mọi trường hợp, để chữ số có trọng số nhỏ nhất sẽ có xu hướng bằng 0 thường xuyên hơn. Bài tập 23 minh họa ưu điểm này của việc làm tròn về số chẵn. Không có phương án nào áp đảo hoàn toàn phương án kia; may mắn thay cơ số thường là $b = 2$ hoặc $b = 10$, khi mà tất cả mọi người đều đồng ý rằng làm tròn về số chẵn là tốt nhất.

Một độc giả đã kiểm tra một số chi tiết của các chứng minh ở trên sẽ nhận ra sự đơn giản hóa to lớn có được nhờ quy tắc đơn giản $u \oplus v = \operatorname{round}(u + v)$. Nếu thường trình cộng dấu phẩy động của chúng ta không đưa ra được kết quả này dù chỉ trong một vài trường hợp hiếm hoi, thì các chứng minh sẽ trở nên phức tạp hơn gấp bội và có lẽ chúng thậm chí sẽ hoàn toàn sụp đổ.

Định lý B thất bại nếu số học chặt cụt (truncation arithmetic) được sử dụng thay cho làm tròn, tức là nếu ta đặt $u \oplus v = \operatorname{trunc}(u + v)$ và $u \ominus v = \operatorname{trunc}(u - v)$, trong đó $\operatorname{trunc}(x)$ đối với một

<!-- [Vol. 2 | Book Page 238 | PDF Page 250] -->

số thực dương $x$ là số dấu phẩy động lớn nhất $\le x$. Khi đó một ngoại lệ đối với Định lý B sẽ xảy ra cho những trường hợp như $(20, +.10000001) \oplus (10, -.10000001) = (20, +.10000000)$, khi hiệu số giữa $u + v$ và $u \oplus v$ không thể được biểu thị chính xác dưới dạng một số dấu phẩy động; và cả cho những trường hợp như $12345678 \oplus .012345678$, khi nó có thể biểu thị được.

Nhiều người cảm thấy rằng, vì số học dấu phẩy động về bản chất là không chính xác, nên chẳng có hại gì nếu làm cho nó kém chính xác đi một chút xíu trong một số trường hợp khá hiếm gặp, nếu làm vậy là thuận tiện. Chính sách này tiết kiệm được vài xu trong việc thiết kế phần cứng máy tính, hoặc một tỷ lệ phần trăm nhỏ trong thời gian chạy trung bình của một chương trình con. Nhưng cuộc thảo luận của chúng ta cho thấy rằng một chính sách như vậy là sai lầm. Ta có thể tiết kiệm được khoảng năm phần trăm thời gian chạy của chương trình con $\mathtt{FADD}$, Chương trình 4.2.1A, và khoảng 25 phần trăm không gian của nó, nếu ta tự cho phép mình làm tròn không đúng trong một vài trường hợp, nhưng tốt hơn hết là ta nên giữ nguyên nó như hiện tại. Lý do không phải là để tôn vinh việc "chẻ sợi tóc làm tư với từng bit" (bit chasing); ở đây có một vấn đề nền tảng hơn nhiều đang bị đặt lên bàn cân: *Các chương trình con số học phải trả về những kết quả thỏa mãn các quy luật toán học đơn giản, hữu ích bất cứ khi nào có thể.* Công thức then chốt $u \oplus v = \operatorname{round}(u + v)$ là một tính chất quy củ tạo nên sự khác biệt rất lớn giữa việc phân tích toán học các thuật toán tính toán có đáng để thực hiện hay chỉ đáng để né tránh. Nếu không có bất kỳ tính chất đối xứng nền tảng nào, công việc chứng minh các kết quả thú vị sẽ trở nên cực kỳ khổ sở. *Sự yêu thích đối với công cụ của mình là một thành phần thiết yếu của một công việc thành công.*

### B. Số học dấu phẩy động không chuẩn hóa.

Chính sách chuẩn hóa tất cả các số dấu phẩy động có thể được hiểu theo hai cách: Ta có thể nhìn nhận nó một cách tích cực bằng cách nói rằng đó là một nỗ lực nhằm đạt được độ chính xác tối đa có thể thu được với một mức độ chi tiết (precision) cho trước, hoặc ta có thể coi nó là tiềm ẩn nguy hiểm vì nó có xu hướng ngụ ý rằng các kết quả chính xác hơn so với thực tế. Khi ta chuẩn hóa kết quả của $(1, +.31428571) \ominus (1, +.31415927)$ thành $(-2, +.12644000)$, ta đang triệt tiêu thông tin về sự thiếu chính xác có khả năng lớn hơn nhiều của đại lượng sau. Thông tin như vậy sẽ được giữ lại nếu kết quả được giữ nguyên là $(1, +.00012644)$.

Dữ liệu đầu vào của một bài toán thường không được biết chính xác đến mức mà biểu diễn dấu phẩy động cho phép. Chẳng hạn, giá trị của số Avogadro và hằng số Planck không được biết tới tám chữ số có nghĩa, và có lẽ sẽ thích hợp hơn nếu ký hiệu chúng, tương ứng, bởi

$$(27, +.00060225) \qquad \text{và} \qquad (-23, +.00066256)$$

thay vì bởi $(24, +.60225200)$ và $(-26, +.66256000)$. Sẽ thật tuyệt nếu ta có thể đưa dữ liệu đầu vào cho mỗi bài toán dưới một dạng không chuẩn hóa nhằm biểu thị mức độ chính xác được giả định, và nếu đầu ra chỉ rõ có bao nhiêu độ chính xác được biết trong câu trả lời. Đáng tiếc thay, đây là một bài toán vô cùng khó, mặc dù việc sử dụng số học không chuẩn hóa có thể giúp đưa ra một số chỉ báo nhất định. Chẳng hạn, ta có thể nói với mức độ chắc chắn khá cao rằng tích của số Avogadro với hằng số Planck là $(1, +.00039903)$, và tổng của chúng là $(27, +.00060225)$. (Mục đích của ví dụ này không phải là gợi ý rằng

<!-- [Vol. 2 | Book Page 239 | PDF Page 251] -->

cần gắn bất kỳ ý nghĩa vật lý quan trọng nào cho tổng và tích của hai hằng số cơ bản này; vấn đề cốt lõi là ta có thể bảo toàn một chút thông tin về độ chính xác trong kết quả của các phép tính với những đại lượng không thật chính xác, khi các toán hạng ban đầu độc lập với nhau.)

Các quy tắc cho số học không chuẩn hóa đơn giản là như sau: Gọi $l_u$ là số lượng các số không đứng đầu trong phần phân số của $u = (e_u, f_u)$, sao cho $l_u$ là số nguyên lớn nhất $\le p$ thỏa mãn $\lvert f_u \rvert < b^{-l_u}$. Khi đó phép cộng và phép trừ được thực hiện giống hệt như trong Thuật toán 4.2.1A, ngoại trừ việc mọi phép dịch tỷ lệ sang trái đều bị hủy bỏ. Phép nhân và phép chia được thực hiện như trong Thuật toán 4.2.1M, ngoại trừ việc kết quả được dịch tỷ lệ sang phải hoặc sang trái sao cho có đúng $\max(l_u, l_v)$ chữ số không đứng đầu xuất hiện. Về cơ bản, các quy tắc tương tự đã được sử dụng trong tính toán thủ công suốt nhiều năm.

Từ đó suy ra rằng, đối với các tính toán không chuẩn hóa,

$$\begin{align}
e_{u\oplus v},\, e_{u\ominus v} &= \max(e_u, e_v) + (0 \text{ hoặc } 1) \tag{48} \\
e_{u\otimes v} &= e_u + e_v - q - \min(l_u, l_v) - (0 \text{ hoặc } 1) \tag{49} \\
e_{u\oslash v} &= e_u - e_v + q - l_u + l_v + \max(l_u, l_v) + (0 \text{ hoặc } 1). \tag{50}
\end{align}$$

Khi kết quả của một phép tính bằng không, một số không chưa chuẩn hóa (thường được gọi là "số không bậc độ lớn" — order of magnitude zero) được đưa ra làm câu trả lời; điều này chỉ ra rằng kết quả có thể không thực sự bằng không, chẳng qua ta không biết bất kỳ chữ số có nghĩa nào của nó mà thôi.

Phân tích sai số mang một hình thức hơi khác đối với số học dấu phẩy động không chuẩn hóa. Ta hãy định nghĩa

$$\delta_u = \tfrac{1}{2}b^{e_u - q - p} \qquad \text{nếu } u = (e_u, f_u). \tag{51}$$

Đại lượng này phụ thuộc vào biểu diễn của $u$, chứ không chỉ phụ thuộc vào giá trị $b^{e_u - q} f_u$. Quy tắc làm tròn của chúng ta cho biết rằng

$$\begin{aligned}
\bigl\lvert u \oplus v - (u + v) \bigr\rvert &\le \delta_{u\oplus v}, &\qquad \bigl\lvert u \ominus v - (u - v) \bigr\rvert &\le \delta_{u\ominus v}, \\
\bigl\lvert u \otimes v - (u \times v) \bigr\rvert &\le \delta_{u\otimes v}, &\qquad \bigl\lvert u \oslash v - (u / v) \bigr\rvert &\le \delta_{u\oslash v}.
\end{aligned}$$

Các bất đẳng thức này áp dụng cho cả số học chuẩn hóa cũng như không chuẩn hóa; sự khác biệt chính giữa hai kiểu phân tích sai số là định nghĩa về số mũ của kết quả của mỗi phép toán (các Phương trình từ (48) đến (50)).

Ta đã nhận xét rằng các quan hệ $\prec$, $\sim$, $\succ$, và $\approx$ được định nghĩa ở phần trước của mục này là hợp lệ và có ý nghĩa đối với các số không chuẩn hóa cũng như đối với các số đã chuẩn hóa. Để lấy ví dụ về việc sử dụng các quan hệ này, ta hãy chứng minh một luật kết hợp xấp xỉ cho phép cộng không chuẩn hóa, tương tự như (39):

$$(u \oplus v) \oplus w \approx u \oplus (v \oplus w) \quad (\epsilon), \tag{52}$$

với $\epsilon$ thích hợp. Ta có

$$\begin{aligned}
\bigl\lvert (u \oplus v) \oplus w - (u + v + w) \bigr\rvert &\le \Bigl\lvert (u \oplus v) \oplus w - \bigl((u \oplus v) + w\bigr) \Bigr\rvert + \bigl\lvert u \oplus v - (u + v) \bigr\rvert \\
&\le \delta_{(u\oplus v)\oplus w} + \delta_{u\oplus v} \\
&\le 2\delta_{(u\oplus v)\oplus w}.
\end{aligned}$$

Một công thức tương tự cũng nghiệm đúng cho $\lvert u \oplus (v \oplus w) - (u + v + w) \rvert$. Bây giờ vì $e_{(u\oplus v)\oplus w} = \max(e_u, e_v, e_w) + (0, 1, \text{ hoặc } 2)$, ta có $\delta_{(u\oplus v)\oplus w} \le b^2 \delta_{u\oplus(v\oplus w)}$. Do đó ta

<!-- [Vol. 2 | Book Page 240 | PDF Page 252] -->

thấy rằng (52) nghiệm đúng khi $\epsilon \ge b^{2-p} + b^{-p}$; phép cộng không chuẩn hóa không thất thường như phép cộng chuẩn hóa khi xét đối với luật kết hợp.

Cần phải nhấn mạnh rằng số học không chuẩn hóa hoàn toàn không phải là một liều thuốc vạn năng. Có những ví dụ mà ở đó nó chỉ ra độ chính xác cao hơn so với thực tế hiện có (chẳng hạn, phép cộng của rất nhiều đại lượng nhỏ có cùng bậc độ lớn, hoặc việc tính $x^n$ với $n$ lớn); và có nhiều ví dụ hơn nữa khi nó chỉ ra độ chính xác kém trong khi số học chuẩn hóa thực sự lại tạo ra các kết quả tốt. Có một lý do quan trọng giải thích tại sao không một phương pháp phân tích sai số từng-phép-toán-một trực tiếp nào có thể hoàn toàn thỏa đáng, đó là sự kiện các toán hạng thường không độc lập với nhau. Điều này có nghĩa là các sai số có xu hướng triệt tiêu hoặc cộng hưởng với nhau theo những cách thức kỳ lạ. Chẳng hạn, giả sử rằng $x$ xấp xỉ bằng $1/2$, và giả sử rằng ta có một xấp xỉ $y = x + \delta$ với sai số tuyệt đối $\delta$. Nếu bây giờ ta muốn tính $x(1 - x)$, ta có thể lập $y(1 - y)$; nếu $x = \frac{1}{2} + \epsilon$ ta tìm được $y(1 - y) = x(1 - x) - 2\epsilon\delta - \delta^2$, nên sai số tuyệt đối đã giảm đi đáng kể: Nó đã được nhân với một hệ số $2\epsilon + \delta$. Đây chỉ là một trường hợp mà ở đó phép nhân các đại lượng không chính xác có thể dẫn đến một kết quả khá chính xác khi các toán hạng không độc lập với nhau. Một ví dụ hiển nhiên hơn nữa là việc tính $x \ominus x$, vốn có thể thu được với độ chính xác hoàn hảo bất kể xấp xỉ ban đầu của $x$ mà ta xuất phát có tệ đến đâu.

Thông tin bổ sung mà số học không chuẩn hóa mang lại cho chúng ta thường có thể quan trọng hơn thông tin mà nó làm mất đi trong suốt một phép tính kéo dài, nhưng (như thường lệ) ta phải sử dụng nó một cách cẩn trọng. Các ví dụ về việc sử dụng đúng đắn số học không chuẩn hóa được thảo luận bởi R. L. Ashenhurst và N. Metropolis trong *Computers and Computing*, *AMM*, Slaught Memorial Papers **10** (February 1965), 47–59; bởi N. Metropolis trong *Numer. Math.* **7** (1965), 104–112; và bởi R. L. Ashenhurst trong *Error in Digital Computation* **2**, do L. B. Rall biên tập (New York: Wiley, 1965), 3–37. Các phương pháp thích hợp để tính những hàm toán học tiêu chuẩn với cả đầu vào và đầu ra ở dạng không chuẩn hóa được đưa ra bởi R. L. Ashenhurst trong *JACM* **11** (1964), 168–187. Một mở rộng của số học không chuẩn hóa, có ghi nhớ rằng những giá trị nhất định được biết là *chính xác*, đã được thảo luận bởi N. Metropolis trong *IEEE Trans.* **C-22** (1973), 573–576.

### C. Số học khoảng.

Một cách tiếp cận khác cho bài toán xác định sai số là cái gọi là số học khoảng (interval arithmetic) hay số học phạm vi (range arithmetic), trong đó các cận trên và cận dưới chặt chẽ cho mỗi con số được duy trì trong suốt quá trình tính toán. Như vậy, chẳng hạn, nếu ta biết rằng $u_0 \le u \le u_1$ và $v_0 \le v \le v_1$, ta biểu diễn điều này bằng ký pháp khoảng $u = [u_0 \mathinner{.\,.} u_1]$, $v = [v_0 \mathinner{.\,.} v_1]$. Tổng $u \oplus v$ là $[u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle+$}} v_0 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle+$}} v_1]$, trong đó $\mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle+$}}$ ký hiệu "phép cộng dấu phẩy động cận dưới", tức là số biểu diễn được lớn nhất nhỏ hơn hoặc bằng tổng thực sự, và $\mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle+$}}$ được định nghĩa tương tự (xem bài tập 4.2.1–13). Hơn nữa $u \ominus v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle-$}} v_1 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle-$}} v_0]$; và nếu $u_0$ cùng $v_0$ đều dương, ta có $u \otimes v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle\times$}} v_0, u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle\times$}} v_1]$, $u \oslash v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle/$}} v_1 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle/$}} v_0]$. Ví dụ, ta có thể biểu diễn số Avogadro và hằng số Planck dưới dạng

$$\begin{aligned}
N &= \bigl[(24, +.60222400),\, (24, +.60228000)\bigr], \\
h &= \bigl[(-26, +.66252000),\, (-26, +.66261000)\bigr];
\end{aligned}$$

<!-- [Vol. 2 | Book Page 241 | PDF Page 253] -->

khi đó tổng và tích của chúng sẽ trở thành

$$\begin{aligned}
N \oplus h &= \bigl[(24, +.60222400) \mathinner{.\,.} (24, +.60228001)\bigr], \\
N \otimes h &= \bigl[(-2, +.39898544) \mathinner{.\,.} (-2, +.39907676)\bigr].
\end{aligned}$$

Nếu ta cố chia cho $[v_0 \mathinner{.\,.} v_1]$ khi $v_0 < 0 < v_1$, sẽ có khả năng chia cho không. Vì triết lý nằm ở nền tảng của số học khoảng là cung cấp các ước lượng sai số chặt chẽ, một lỗi chia cho không cần phải được báo hiệu trong trường hợp này. Tuy nhiên, tràn trên và tràn dưới không nhất thiết phải được xử lý như những lỗi nghiêm trọng làm dừng chương trình trong số học khoảng, nếu các quy ước đặc biệt được đưa vào như thảo luận trong bài tập 24.

Số học khoảng chỉ tốn thời gian gấp khoảng hai lần so với số học thông thường, và nó cung cấp những ước lượng sai số thực sự đáng tin cậy. Xét đến độ khó của việc phân tích sai số bằng toán học, đây quả thực là một cái giá rất nhỏ phải trả. Vì các giá trị trung gian trong một phép tính thường phụ thuộc lẫn nhau, như đã giải thích ở trên, các ước lượng cuối cùng thu được bằng số học khoảng sẽ có xu hướng bi quan (rộng hơn thực tế); và các phương pháp số lặp thường phải được thiết kế lại nếu ta muốn làm việc với các khoảng. Tuy nhiên, triển vọng sử dụng hiệu quả số học khoảng có vẻ rất sáng sủa, vì vậy cần có những nỗ lực nhằm gia tăng mức độ sẵn có của nó và làm cho nó thân thiện với người dùng nhất có thể.

### D. Lịch sử và thư mục.

Chuyên luận kinh điển của Jules Tannery về các phép tính thập phân, *Leçons d'Arithmétique* (Paris: Colin, 1894), phát biểu rằng các số dương nên được làm tròn lên nếu chữ số bị loại bỏ đầu tiên bằng 5 hoặc lớn hơn; vì có đúng một nửa số chữ số thập phân bằng 5 hoặc lớn hơn, ông cảm thấy rằng quy tắc này tính trung bình sẽ làm tròn lên trong đúng một nửa số trường hợp, nên nó sẽ tạo ra các sai số tự bù trừ nhau. Ý tưởng "làm tròn về số chẵn" trong những trường hợp nhập nhằng dường như được nhắc đến lần đầu tiên bởi James B. Scarborough trong ấn bản đầu tiên của cuốn sách tiên phong *Numerical Mathematical Analysis* của ông (Baltimore: Johns Hopkins Press, 1930), trang 2; trong ấn bản thứ hai (1950) ông đã mở rộng các nhận xét trước đó của mình, phát biểu rằng "Đối với bất kỳ người biết suy nghĩ nào, hẳn phải hiển nhiên rằng khi một chữ số 5 bị cắt bỏ, chữ số đứng liền trước chỉ nên được tăng thêm 1 trong *một nửa* số trường hợp", và ông đã khuyên dùng việc làm tròn về số chẵn để đạt được điều này.

Phân tích đầu tiên về số học dấu phẩy động đã được đưa ra bởi F. L. Bauer và K. Samelson, *Zeitschrift für angewandte Math. und Physik* **4** (1953), 312–316. Ấn phẩm tiếp theo phải hơn năm năm sau mới xuất hiện: J. W. Carr III, *CACM* **2**, 5 (May 1959), 10–15. Xem thêm P. C. Fischer, *Proc. ACM Nat. Meeting* **13** (1958), Paper 39. Cuốn sách *Rounding Errors in Algebraic Processes* (Englewood Cliffs: Prentice–Hall, 1963), của J. H. Wilkinson, chỉ ra cách áp dụng phân tích sai số của từng phép toán số học riêng lẻ vào việc phân tích sai số của các bài toán quy mô lớn; xem thêm chuyên luận của ông về *The Algebraic Eigenvalue Problem* (Oxford: Clarendon Press, 1965).

Các công trình thời kỳ đầu khác về độ chính xác dấu phẩy động được tóm tắt trong hai bài báo quan trọng đặc biệt đáng đọc để nghiên cứu sâu hơn: W. M. Kahan, *Proc. IFIP Congress* (1971), **2**, 1214–1239; R. P. Brent, *IEEE Trans.* **C-22** (1973), 601–607. Cả hai bài báo đều bao gồm lý thuyết hữu ích và chứng minh rằng nó mang lại hiệu quả thiết thực trong thực tế.

<!-- [Vol. 2 | Book Page 242 | PDF Page 254] -->

Các quan hệ $\prec$, $\sim$, $\succ$, $\approx$ được giới thiệu trong mục này tương tự với những ý tưởng được công bố bởi A. van Wijngaarden trong *BIT* **6** (1966), 66–81. Định lý A và B ở trên được lấy cảm hứng từ một số công trình liên quan của Ole Møller, *BIT* **5** (1965), 37–50, 251–255; Định lý C là của T. J. Dekker, *Numer. Math.* **18** (1971), 224–242. Các mở rộng và làm mịn của cả ba định lý đã được công bố bởi S. Linnainmaa, *BIT* **14** (1974), 167–202. W. M. Kahan đã giới thiệu Định lý D trong một số ghi chép chưa xuất bản; để xem một chứng minh đầy đủ và bình luận sâu hơn, hãy xem J. F. Reiser và D. E. Knuth, *Inf. Proc. Letters* **3** (1975), 84–87, 164.

Số học dấu phẩy động không chuẩn hóa đã được F. L. Bauer và K. Samelson khuyên dùng trong bài báo được trích dẫn ở trên, và nó cũng được sử dụng một cách độc lập bởi J. W. Carr III tại Đại học Michigan vào năm 1953. Vài năm sau, máy tính MANIAC III đã được thiết kế để bao gồm cả hai loại số học trong phần cứng của nó; xem R. L. Ashenhurst và N. Metropolis, *JACM* **6** (1959), 415–428, *IEEE Trans.* **EC-12** (1963), 896–901; R. L. Ashenhurst, *Proc. Spring Joint Computer Conf.* **21** (1962), 195–202. Xem thêm H. L. Gray và C. Harrison, Jr., *Proc. Eastern Joint Computer Conf.* **16** (1959), 244–248, và W. G. Wadey, *JACM* **7** (1960), 129–139, để biết thêm các cuộc thảo luận thời kỳ đầu về số học không chuẩn hóa.

Về những bước phát triển ban đầu trong số học khoảng, cùng một số sửa đổi, hãy xem A. Gibb, *CACM* **4** (1961), 319–320; B. A. Chartres, *JACM* **13** (1966), 386–403; và cuốn sách *Interval Analysis* của Ramon E. Moore (Prentice–Hall, 1966). Sự phát triển rực rỡ tiếp theo của chủ đề này được mô tả trong cuốn sách sau đó của Moore, *Methods and Applications of Interval Analysis* (SIAM, 1979).

Một mở rộng của ngôn ngữ Pascal cho phép các biến thuộc kiểu "interval" (khoảng) đã được phát triển tại Đại học Karlsruhe vào đầu những năm 1980. Để xem mô tả về ngôn ngữ này, vốn cũng bao gồm vô số tính năng khác phục vụ tính toán khoa học, hãy xem *Pascal-SC* của Bohlender, Ullrich, Wolff von Gudenberg và Rall (Academic Press, 1987).

Cuốn sách *Grundlagen des numerischen Rechnens: Mathematische Begründung der Rechnerarithmetik* của Ulrich Kulisch (Mannheim: Bibl. Inst., 1976) được dành trọn vẹn cho việc nghiên cứu các hệ thống số học dấu phẩy động. Xem thêm bài báo của Kulisch trong *IEEE Trans.* **C-26** (1977), 610–621, và cuốn sách gần đây hơn của ông viết chung với W. L. Miranker, có tựa đề *Computer Arithmetic in Theory and Practice* (New York: Academic Press, 1981).

Một bản tóm tắt xuất sắc về các công trình gần đây hơn liên quan đến phân tích sai số dấu phẩy động xuất hiện trong cuốn sách *Accuracy and Stability of Numerical Algorithms* của N. J. Higham (Philadelphia: SIAM, 1996).

## BÀI TẬP

*Lưu ý:* Số học dấu phẩy động chuẩn hóa được giả định trừ phi có quy định ngược lại.

**1.** [*M18*] Hãy chứng minh rằng đồng nhất thức (7) là một hệ quả của các đồng nhất thức từ (2) đến (6).

**2.** [*M20*] Hãy sử dụng các đồng nhất thức từ (2) đến (8) để chứng minh rằng $(u \oplus x) \oplus (v \oplus y) \ge u \oplus v$ bất cứ khi nào $x \ge 0$ và $y \ge 0$.

**3.** [*M20*] Hãy tìm các số thập phân dấu phẩy động tám chữ số $u$, $v$ và $w$ sao cho

$$u \otimes (v \otimes w) \ne (u \otimes v) \otimes w,$$

và sao cho không xảy ra tràn mũ trên hay tràn mũ dưới trong quá trình tính toán.

<!-- [Vol. 2 | Book Page 243 | PDF Page 255] -->

**4.** [*10*] Liệu có thể có các số dấu phẩy động $u$, $v$ và $w$ mà hiện tượng tràn mũ trên xảy ra trong quá trình tính $u \otimes (v \otimes w)$ nhưng lại không xảy ra trong quá trình tính $(u \otimes v) \otimes w$ hay không?

**5.** [*M20*] $u \oslash v = u \otimes (1 \oslash v)$ có phải là một đồng nhất thức với mọi số dấu phẩy động $u$ và $v \ne 0$ sao cho không xảy ra tràn mũ trên hay tràn mũ dưới hay không?

**6.** [*M22*] Có đồng nhất thức nào trong hai đồng nhất thức sau đây nghiệm đúng với mọi số dấu phẩy động $u$ hay không? (a) $0 \ominus (0 \ominus u) = u$; (b) $1 \oslash (1 \oslash u) = u$.

**7.** [*M21*] Giả sử $u^{\text{②}}$ đại diện cho $u \otimes u$. Hãy tìm các số nhị phân dấu phẩy động $u$ và $v$ sao cho $(u \oplus v)^{\text{②}} > 2(u^{\text{②}} + v^{\text{②}})$.

► **8.** [*20*] Đặt $\epsilon = 0.0001$; những quan hệ nào trong số các quan hệ

$$u \prec v \quad (\epsilon), \qquad u \sim v \quad (\epsilon), \qquad u \succ v \quad (\epsilon), \qquad u \approx v \quad (\epsilon)$$

nghiệm đúng cho các cặp số dấu phẩy động cơ số 10, quá 0, tám chữ số sau đây?
- a) $u = (1, +.31415927)$, $v = (1, +.31416000)$;
- b) $u = (0, +.99997000)$, $v = (1, +.10000039)$;
- c) $u = (24, +.60225200)$, $v = (27, +.00060225)$;
- d) $u = (24, +.60225200)$, $v = (31, +.00000006)$;
- e) $u = (24, +.60225200)$, $v = (32, +.00000000)$.

**9.** [*M22*] Hãy chứng minh (33), và giải thích tại sao kết luận không thể được làm mạnh lên thành quan hệ $u \approx w \quad (\epsilon_1 + \epsilon_2)$.

► **10.** [*M25*] (W. M. Kahan.) Một máy tính nọ thực hiện số học dấu phẩy động mà không làm tròn đúng đắn, và, trên thực tế, thường trình nhân dấu phẩy động của nó bỏ qua tất cả ngoại trừ $p$ chữ số có trọng số lớn nhất đầu tiên của tích $2p$ chữ số $f_u f_v$. (Như vậy khi $f_u f_v < 1/b$, chữ số có trọng số nhỏ nhất của $u \otimes v$ luôn bằng không, do quá trình chuẩn hóa tiếp theo.) Hãy chỉ ra rằng điều này làm cho tính đơn điệu của phép nhân bị thất bại; nói cách khác, hãy chỉ ra các số dấu phẩy động dương đã chuẩn hóa $u$, $v$ và $w$ sao cho $u < v$ nhưng $u \otimes w > v \otimes w$ trên cỗ máy này.

**11.** [*M20*] Hãy chứng minh Bổ đề T.

**12.** [*M24*] Hãy thực hiện chứng minh Định lý B và (46) khi $\lvert e_u - e_v \rvert \ge p$.

► **13.** [*M25*] Một số ngôn ngữ lập trình (và thậm chí một số máy tính) chỉ sử dụng số học dấu phẩy động, mà không có cơ chế cho các tính toán chính xác với số nguyên. Nếu muốn thực hiện các phép toán trên số nguyên, tất nhiên ta có thể biểu diễn một số nguyên dưới dạng một số dấu phẩy động; và khi các phép toán dấu phẩy động thỏa mãn các định nghĩa cơ bản trong (9), ta biết rằng mọi phép toán dấu phẩy động sẽ đều chính xác, miễn là các toán hạng và kết quả đều có thể được biểu diễn chính xác với $p$ chữ số có nghĩa. Do đó — chừng nào ta còn biết rằng các con số không quá lớn — ta có thể cộng, trừ hoặc nhân các số nguyên mà không bị mất chính xác do sai số làm tròn.

Nhưng giả sử rằng một lập trình viên muốn xác định xem $m$ có phải là một bội số đúng của $n$ hay không, khi $m$ và $n \ne 0$ là các số nguyên. Giả sử thêm rằng có sẵn một chương trình con để tính đại lượng $\operatorname{round}(u \bmod 1) = u \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1$ cho bất kỳ số dấu phẩy động $u$ đã cho nào, như trong bài tập 4.2.1–15. Một cách tốt để xác định xem $m$ có phải là bội số của $n$ hay không có thể là kiểm tra xem $(m \oslash n) \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1 = 0$ có đúng hay không, bằng cách sử dụng chương trình con đã giả định; nhưng biết đâu sai số làm tròn trong các phép tính dấu phẩy động sẽ làm mất hiệu lực phép kiểm tra này trong những trường hợp nhất định.

Hãy tìm các điều kiện thích hợp trên phạm vi của các giá trị nguyên $n \ne 0$ và $m$, sao cho $m$ là một bội số của $n$ khi và chỉ khi $(m \oslash n) \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1 = 0$. Nói cách khác, hãy chỉ ra rằng nếu $m$ và $n$ không quá lớn, thì phép kiểm tra này là hợp lệ.

<!-- [Vol. 2 | Book Page 244 | PDF Page 256] -->

**14.** [*M27*] Hãy tìm một số $\epsilon$ thích hợp sao cho $(u \otimes v) \otimes w \approx u \otimes (v \otimes w) \quad (\epsilon)$, khi phép nhân *không chuẩn hóa* đang được sử dụng. (Bài tập này tổng quát hóa (39), bởi lẽ phép nhân không chuẩn hóa hoàn toàn giống hệt như phép nhân chuẩn hóa khi các toán hạng đầu vào $u$, $v$ và $w$ đã được chuẩn hóa.)

► **15.** [*M24*] (H. Björk.) Điểm chính giữa được tính ra của một khoảng có luôn nằm giữa hai đầu mút hay không? (Nói cách khác, $u \le v$ có kéo theo $u \le (u \oplus v) \oslash 2 \le v$ hay không?)

**16.** [*M28*] (a) Giá trị của $\bigl(\dots((x_1 \oplus x_2) \oplus x_3) \oplus \dots \oplus x_n\bigr)$ là bao nhiêu khi $n = 10^6$ và $x_k = 1.1111111$ với mọi $k$, sử dụng số học thập phân dấu phẩy động tám chữ số? (b) Điều gì xảy ra khi Phương trình (14) được dùng để tính độ lệch chuẩn của những giá trị $x_k$ cụ thể này? Điều gì xảy ra khi các Phương trình (15) và (16) được sử dụng thay thế? (c) Hãy chứng minh rằng $S_k \ge 0$ trong (16), với mọi cách chọn $x_1, \dots, x_k$.

**17.** [*28*] Hãy viết một chương trình con $\mathtt{MIX}$, $\mathtt{FCMP}$, so sánh số dấu phẩy động $u$ trong ô nhớ $\mathtt{ACC}$ với số dấu phẩy động $v$ trong thanh ghi A, đặt bộ chỉ báo so sánh thành $\mathtt{LESS}$, $\mathtt{EQUAL}$, hoặc $\mathtt{GREATER}$ tùy theo $u \prec v$, $u \sim v$, hay $u \succ v \quad (\epsilon)$; ở đây $\epsilon$ được lưu trong ô nhớ $\mathtt{EPSILON}$ dưới dạng một đại lượng dấu phẩy tĩnh không âm với dấu cơ số được giả định nằm ở bên trái của từ máy. Giả sử các đầu vào đã được chuẩn hóa.

**18.** [*M40*] Trong số học không chuẩn hóa, có tồn tại một số $\epsilon$ thích hợp sao cho

$$u \otimes (v \oplus w) \approx (u \otimes v) \oplus (u \otimes w) \quad (\epsilon)$$

hay không?

► **19.** [*M30*] (W. M. Kahan.) Xét thủ tục sau đây để tính tổng dấu phẩy động của $x_1, \dots, x_n$:

$$\begin{aligned}
s_0 &= c_0 = 0; \\
y_k &= x_k \ominus c_{k-1}, \qquad s_k = s_{k-1} \oplus y_k, \qquad c_k = (s_k \ominus s_{k-1}) \ominus y_k, \qquad \text{với } 1 \le k \le n.
\end{aligned}$$

Giả sử các sai số tương đối trong những phép toán này được xác định bởi các phương trình

$$\begin{gathered}
y_k = (x_k - c_{k-1})(1 + \eta_k), \qquad s_k = (s_{k-1} + y_k)(1 + \sigma_k), \\
c_k = \bigl((s_k - s_{k-1})(1 + \gamma_k) - y_k\bigr)(1 + \delta_k),
\end{gathered}$$

trong đó $\lvert \eta_k \rvert, \lvert \sigma_k \rvert, \lvert \gamma_k \rvert, \lvert \delta_k \rvert \le \epsilon$. Hãy chứng minh rằng $s_n = \sum_{k=1}^n (1 + \theta_k) x_k$, trong đó $\lvert \theta_k \rvert \le 2\epsilon + O(n\epsilon^2)$. [Định lý C nói rằng nếu $b = 2$ và $\lvert s_{k-1} \rvert \ge \lvert y_k \rvert$ thì ta có $s_{k-1} + y_k = s_k - c_k$ một cách chính xác. Nhưng trong bài tập này ta muốn thu được một ước lượng vẫn còn hiệu lực *ngay cả khi các phép toán dấu phẩy động không được làm tròn cẩn thận*, chỉ giả sử rằng mỗi phép toán có sai số tương đối bị chặn.]

**20.** [*25*] (S. Linnainmaa.) Hãy tìm tất cả $u$ và $v$ mà đối với chúng $\lvert u \rvert \ge \lvert v \rvert$ và (47) bị sai.

**21.** [*M35*] (T. J. Dekker.) Định lý C chỉ ra cách thực hiện phép cộng chính xác các số nhị phân dấu phẩy động. Hãy giải thích cách thực hiện *phép nhân chính xác*: Biểu thị tích $uv$ dưới dạng $w + w'$, trong đó $w$ và $w'$ được tính từ hai số nhị phân dấu phẩy động cho trước $u$ và $v$, chỉ sử dụng các phép toán $\oplus$, $\ominus$ và $\otimes$.

**22.** [*M30*] Hiện tượng trôi (drift) có thể xảy ra trong phép nhân/chia dấu phẩy động hay không? Xét dãy $x_0 = u$, $x_{2n+1} = x_{2n} \otimes v$, $x_{2n+2} = x_{2n+1} \oslash v$, với $u$ và $v \ne 0$ cho trước; chỉ số dưới $k$ lớn nhất sao cho $x_k \ne x_{k+2}$ có thể xảy ra là bao nhiêu?

► **23.** [*M26*] Hãy chứng minh hoặc bác bỏ: $u \ominus (u \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1) = \lfloor u \rfloor$, với mọi số dấu phẩy động $u$.

**24.** [*M27*] Xét tập hợp tất cả các khoảng $[u_l \mathinner{.\,.} u_r]$, trong đó $u_l$ và $u_r$ hoặc là các số dấu phẩy động khác không hoặc là các ký hiệu đặc biệt $+0$, $-0$, $+\infty$, $-\infty$; mỗi khoảng phải

<!-- [Vol. 2 | Book Page 245 | PDF Page 257] -->

có $u_l \le u_r$, và $u_l = u_r$ chỉ được phép khi $u_l$ hữu hạn và khác không. Khoảng $[u_l \mathinner{.\,.} u_r]$ đại diện cho mọi số dấu phẩy động $x$ sao cho $u_l \le x \le u_r$, trong đó ta quy ước rằng

$$-\infty < -x < -0 < +0 < +x < +\infty$$

với mọi $x$ dương. (Như vậy, $[1 \mathinner{.\,.} 2]$ có nghĩa là $1 \le x \le 2$; $[+0 \mathinner{.\,.} 1]$ có nghĩa là $0 < x \le 1$; $[-0 \mathinner{.\,.} 1]$ có nghĩa là $0 \le x \le 1$; $[-0 \mathinner{.\,.} +0]$ biểu thị giá trị đơn lẻ $0$; và $[-\infty \mathinner{.\,.} +\infty]$ đại diện cho mọi thứ.) Hãy chỉ ra cách định nghĩa các phép toán số học thích hợp trên tất cả những khoảng như vậy, mà không cần dùng đến báo hiệu tràn trên, tràn dưới hay các chỉ báo bất thường khác ngoại trừ khi chia cho một khoảng có chứa số không.

► **25.** [*15*] Khi người ta nói về sự thiếu chính xác trong số học dấu phẩy động, họ thường quy sai số cho "sự triệt tiêu" (cancellation) xảy ra trong phép trừ các đại lượng gần bằng nhau. Nhưng khi $u$ và $v$ xấp xỉ bằng nhau, hiệu số $u \ominus v$ lại thu được *một cách chính xác*, không hề có sai số. Những người đó thực sự muốn nói điều gì?

**26.** [*M21*] Biết rằng $u$, $u'$, $v$ và $v'$ là các số dấu phẩy động dương thỏa mãn $u \sim u' \quad (\epsilon)$ và $v \sim v' \quad (\epsilon)$, hãy chứng minh rằng tồn tại một số $\epsilon'$ nhỏ sao cho $u \oplus v \sim u' \oplus v' \quad (\epsilon')$, giả sử số học chuẩn hóa.

**27.** [*M27*] (W. M. Kahan.) Hãy chứng minh rằng $1 \oslash \bigl(1 \oslash (1 \oslash u)\bigr) = 1 \oslash u$ với mọi $u \ne 0$.

**28.** [*HM30*] (H. G. Diamond.) Giả sử $f(x)$ là một hàm tăng thực sự trên một khoảng $[x_0 \mathinner{.\,.} x_1]$ nào đó, và gọi $g(x)$ là hàm ngược. (Ví dụ, $f$ và $g$ có thể là "$\exp$" và "$\ln$", hoặc "$\tan$" và "$\arctan$".) Nếu $x$ là một số dấu phẩy động sao cho $x_0 \le x \le x_1$, đặt $\hat{f}(x) = \operatorname{round}(f(x))$, và nếu $y$ là một số khác sao cho $f(x_0) \le y \le f(x_1)$, đặt $\hat{g}(y) = \operatorname{round}(g(y))$; hơn nữa, đặt $h(x) = \hat{g}(\hat{f}(x))$, bất cứ khi nào giá trị này xác định. Mặc dù $h(x)$ không phải lúc nào cũng bằng $x$, do việc làm tròn, ta kỳ vọng $h(x)$ sẽ khá gần $x$.

Hãy chứng minh rằng nếu độ chính xác $b^p$ ít nhất bằng 3, và nếu $f$ lõm thực sự hoặc lồi thực sự (tức là $f''(x)$ có cùng dấu với mọi $x$ trong $[x_0 \mathinner{.\,.} x_1]$), thì việc áp dụng lặp đi lặp lại hàm $h$ sẽ *ổn định* theo nghĩa là

$$h\bigl(h(h(x))\bigr) = h\bigl(h(x)\bigr),$$

với mọi $x$ sao cho cả hai vế của phương trình này đều xác định. Nói cách khác, sẽ không có hiện tượng "trôi" nếu các chương trình con được cài đặt đúng đắn.

► **29.** [*M25*] Hãy đưa ra một ví dụ để chỉ ra rằng điều kiện $b^p \ge 3$ là cần thiết trong bài tập liền trước.

► **30.** [*M30*] (W. M. Kahan.) Đặt $f(x) = 1 + x + \dots + x^{106} = (1 - x^{107}) / (1 - x)$ với $x < 1$, và đặt $g(y) = f\bigl((\frac{1}{3} - y^2)(3 + 3.45y^2)\bigr)$ với $0 < y < 1$. Hãy tính $g(y)$ trên một hoặc nhiều máy tính bỏ túi, với $y = 10^{-3}$, $10^{-4}$, $10^{-5}$, $10^{-6}$, và giải thích mọi sự thiếu chính xác trong các kết quả mà bạn thu được. (Vì hầu hết các máy tính bỏ túi hiện nay không làm tròn đúng đắn, các kết quả thường gây ngạc nhiên. Lưu ý rằng $g(\epsilon) = 107 - 10491.35\epsilon^2 + 659749.9625\epsilon^4 - 30141386.26625\epsilon^6 + O(\epsilon^8)$.)

**31.** [*M25*] (U. Kulisch.) Khi đa thức $2y^2 + 9x^4 - y^4$ được tính giá trị tại $x = 408855776$ và $y = 708158977$ bằng số học dấu phẩy động độ chính xác kép 53-bit tiêu chuẩn, kết quả là $\approx -3.7 \times 10^{19}$. Tính giá trị nó ở dạng thay thế $2y^2 + (3x^2 - y^2)(3x^2 + y^2)$ cho ra $\approx +1.0 \times 10^{18}$. Tuy nhiên, đáp số thực sự lại là $1.0$ (chính xác tuyệt đối). Hãy giải thích cách xây dựng những ví dụ tương tự về tính mất ổn định số (numerical instability).
