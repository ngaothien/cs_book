<!-- [Vol. 1 | Book Page 21 | PDF Page 37] -->

### 1.2.2. Các con số, Lũy thừa và Logarit (Numbers, Powers, and Logarithms)

Bây giờ chúng ta hãy bắt đầu nghiên cứu toán học số bằng cách quan sát kỹ những con số mà chúng ta đang làm việc. Các *số nguyên* (*integers*) là các số nguyên vẹn

$$\dots, -3, -2, -1, 0, 1, 2, 3, \dots$$

(âm, không, hoặc dương). Một *số hữu tỉ* (*rational number*) là tỉ số (thương) của hai số nguyên, $p/q$, trong đó $q$ là số nguyên dương. Một *số thực* (*real number*) là một đại lượng $x$ có *khai triển thập phân* (*decimal expansion*)

$$x = n + 0.d_1 d_2 d_3 \dots, \tag{1}$$

trong đó $n$ là một số nguyên, mỗi $d_i$ là một chữ số nằm giữa $0$ và $9$, và dãy các chữ số này không kết thúc bằng vô hạn chữ số $9$. Biểu diễn $(1)$ có nghĩa là

$$n + \frac{d_1}{10} + \frac{d_2}{100} + \dots + \frac{d_k}{10^k} \le x < n + \frac{d_1}{10} + \frac{d_2}{100} + \dots + \frac{d_k}{10^k} + \frac{1}{10^k}, \tag{2}$$

với mọi số nguyên dương $k$. Những ví dụ về các số thực không phải là số hữu tỉ gồm có

$$\begin{aligned}
\pi &= 3.14159265358979\dots, && \text{tỉ số giữa chu vi và đường kính của một hình tròn;} \\
\phi &= 1.61803398874989\dots, && \text{\textit{tỉ lệ vàng} (\textit{golden ratio}) $(1 + \sqrt{5})/2$ (xem Mục 1.2.8).}
\end{aligned}$$

Một bảng các hằng số quan trọng, với độ chính xác tới bốn mươi chữ số thập phân, xuất hiện trong Phụ lục A. Chúng ta không cần thảo luận lại các tính chất quen thuộc của phép cộng, phép trừ, phép nhân, phép chia và phép so sánh các số thực.

Những bài toán khó về số nguyên thường được giải bằng cách làm việc với các số thực, và những bài toán khó về số thực lại thường được giải bằng cách làm việc với một lớp giá trị còn tổng quát hơn nữa gọi là số phức. Một *số phức* (*complex number*) là một đại lượng $z$ có dạng $z = x + iy$, trong đó $x$ và $y$ là các số thực còn $i$ là một đại lượng đặc biệt thỏa mãn phương trình $i^2 = -1$. Ta gọi $x$ và $y$ lần lượt là *phần thực* (*real part*) và *phần ảo* (*imaginary part*) của $z$, đồng thời định nghĩa giá trị tuyệt đối (môđun) của $z$ là

$$|z| = \sqrt{x^2 + y^2}. \tag{3}$$

*Số phức liên hợp* (*complex conjugate*) của $z$ là $\bar{z} = x - iy$, và ta có $z\bar{z} = x^2 + y^2 = |z|^2$. Lý thuyết số phức xét trên nhiều phương diện còn đơn giản và đẹp đẽ hơn cả lý thuyết số thực, nhưng nó thường được xem là một chủ đề nâng cao. Do đó chúng ta sẽ tập trung vào các số thực trong bộ sách này, ngoại trừ những khi số thực tỏ ra phức tạp một cách không cần thiết.

Nếu $u$ và $v$ là các số thực với $u \le v$, thì *đoạn đóng* (*closed interval*) $[u \mathinner{..} v]$ là tập hợp các số thực $x$ sao cho $u \le x \le v$. *Khoảng mở* (*open interval*) $(u \mathinner{..} v)$, một cách tương tự, là tập hợp các $x$ sao cho $u < x < v$. Và *các khoảng nửa mở* (*half-open intervals*) $[u \mathinner{..} v)$ hoặc $(u \mathinner{..} v]$ được định nghĩa theo cách tương tự. Chúng ta cũng cho phép $u$ là $-\infty$ hoặc $v$ là $\infty$ tại một đầu mút mở, mang ý nghĩa là không có cận dưới hoặc cận trên; như vậy $(-\infty \mathinner{..} \infty)$ biểu thị tập hợp tất cả các số thực, còn $[0 \mathinner{..} \infty)$ ký hiệu tập hợp các số thực không âm.

<!-- [Vol. 1 | Book Page 22 | PDF Page 38] -->

Xuyên suốt mục này, hãy để chữ cái $b$ đại diện cho một số thực dương. Nếu $n$ là một số nguyên, thì $b^n$ được định nghĩa theo các quy tắc quen thuộc

$$b^0 = 1, \qquad b^n = b^{n-1}b \quad\text{nếu}\quad n > 0, \qquad b^n = b^{n+1}/b \quad\text{nếu}\quad n < 0. \tag{4}$$

Rất dễ chứng minh bằng quy nạp rằng *các quy tắc số mũ* (*laws of exponents*) là hợp lệ:

$$b^{x+y} = b^x b^y, \qquad (b^x)^y = b^{xy}, \tag{5}$$

bất cứ khi nào $x$ và $y$ là các số nguyên.

Nếu $u$ là một số thực dương và nếu $m$ là một số nguyên dương, thì luôn tồn tại duy nhất một số thực dương $v$ sao cho $v^m = u$; nó được gọi là *căn bậc $m$* (*$m$th root*) của $u$, và được ký hiệu là $v = \sqrt[m]{u}$.

Bây giờ chúng ta định nghĩa $b^r$ cho các số hữu tỉ $r$ như sau:

$$b^{p/q} = \sqrt[q]{b^p}. \tag{6}$$

Định nghĩa này, do Oresme đưa ra (khoảng năm 1360), là một định nghĩa tốt, bởi vì $b^{ap/aq} = b^{p/q}$, và bởi vì các quy tắc số mũ vẫn đúng ngay cả khi $x$ và $y$ là các số hữu tỉ tùy ý (xem bài tập 9).

Cuối cùng, chúng ta định nghĩa $b^x$ cho mọi giá trị thực của $x$. Trước hết giả sử rằng $b > 1$; nếu $x$ được cho bởi Phương trình $(1)$, ta muốn

$$b^{n + d_1/10 + \dots + d_k/10^k} \le b^x < b^{n + d_1/10 + \dots + d_k/10^k + 1/10^k}. \tag{7}$$

Điều này *định nghĩa* $b^x$ như một số thực dương duy nhất, bởi vì hiệu số giữa hai đầu mút phải và trái trong Phương trình $(7)$ là $b^{n + d_1/10 + \dots + d_k/10^k}(b^{1/10^k} - 1)$; theo bài tập 13 dưới đây, hiệu số này nhỏ hơn $b^{n+1}(b - 1)/10^k$, và do đó nếu lấy $k$ đủ lớn, ta có thể đạt được bất kỳ độ chính xác mong muốn nào cho $b^x$.

Ví dụ, ta tìm được rằng

$$10^{0.30102999} = 1.9999999739\dots, \qquad 10^{0.30103000} = 2.0000000199\dots; \tag{8}$$

do đó nếu $b = 10$ và $x = 0.30102999\dots$, ta biết được giá trị của $10^x$ với độ chính xác tốt hơn một phần 10 triệu (mặc dù ta vẫn chưa biết liệu khai triển thập phân của $10^x$ là $1.999\dots$ hay $2.000\dots$).

Khi $b < 1$, ta định nghĩa $b^x = (1/b)^{-x}$; và khi $b = 1$, $1^x = 1$. Với những định nghĩa này, có thể chứng minh được rằng các quy tắc số mũ $(5)$ nghiệm đúng với mọi giá trị *thực* của $x$ và $y$. Những ý tưởng nhằm định nghĩa $b^x$ này được John Wallis (1655) và Isaac Newton (1669) xây dựng lần đầu tiên.

Bây giờ chúng ta đi đến một câu hỏi quan trọng. Giả sử cho trước một số thực dương $y$; liệu ta có thể tìm được một số thực $x$ sao cho $y = b^x$ hay không? Câu trả lời là "có" (miễn là $b \ne 1$), vì ta chỉ việc sử dụng Phương trình $(7)$ *theo chiều ngược lại* để xác định $n$ và $d_1, d_2, \dots$ khi biết trước $b^x = y$. Con số $x$ thu được gọi là *logarit của $y$ theo cơ số $b$* (*logarithm of $y$ to the base $b$*), và ta viết là $x = \log_b y$. Theo định nghĩa này ta có

$$x = b^{\log_b x} = \log_b(b^x). \tag{9}$$

Làm ví dụ, các Phương trình $(8)$ cho thấy rằng

$$\log_{10} 2 = 0.30102999\dots\,. \tag{10}$$

<!-- [Vol. 1 | Book Page 23 | PDF Page 39] -->

Từ các quy tắc số mũ, suy ra rằng

$$\log_b(xy) = \log_b x + \log_b y, \quad\text{nếu}\quad x > 0,\; y > 0 \tag{11}$$

và

$$\log_b(c^y) = y \log_b c, \quad\text{nếu}\quad c > 0. \tag{12}$$

Phương trình $(10)$ minh họa cái gọi là *logarit thập phân* (*common logarithms*), thứ chúng ta nhận được khi cơ số là $10$. Người ta có thể kỳ vọng rằng trong công việc máy tính, *logarit nhị phân* (*binary logarithms* — theo cơ số $2$) sẽ hữu ích hơn, bởi vì hầu hết máy tính đều thực hiện số học nhị phân. Thực tế, chúng ta sẽ thấy rằng logarit nhị phân quả thực rất hữu ích, nhưng không chỉ vì lý do đó; lý do chủ yếu là bởi một thuật toán máy tính thường xuyên thực hiện các phép rẽ nhánh hai chiều. Logarit nhị phân xuất hiện thường xuyên đến mức sẽ rất khôn ngoan nếu có một ký hiệu ngắn gọn hơn cho chúng. Do đó chúng ta sẽ viết

$$\lg x = \log_2 x, \tag{13}$$

theo một đề xuất của Edward M. Reingold.

Bây giờ câu hỏi nảy sinh là liệu có mối liên hệ nào giữa $\lg x$ và $\log_{10} x$ hay không; may mắn thay là có,

$$\log_{10} x = \log_{10}(2^{\lg x}) = (\lg x)(\log_{10} 2),$$

theo các Phương trình $(9)$ và $(12)$. Do đó $\lg x = \log_{10} x / \log_{10} 2$, và một cách tổng quát ta tìm được rằng

$$\log_c x = \frac{\log_b x}{\log_b c}. \tag{14}$$

Các Phương trình $(11)$, $(12)$, và $(14)$ là những quy tắc cơ bản để biến đổi logarit.

Hóa ra cả cơ số $10$ lẫn cơ số $2$ đều không thực sự là cơ số thuận tiện nhất để làm việc trong hầu hết các trường hợp. Có một số thực, được ký hiệu bởi $e = 2.718281828459045\dots$, mà đối với nó các logarit có những tính chất đơn giản hơn. Logarit theo cơ số $e$ theo quy ước được gọi là *logarit tự nhiên* (*natural logarithms*), và ta viết

$$\ln x = \log_e x. \tag{15}$$

![Fig. 6. Natural logarithm.](../../assets/vol1/fig_01_06_natural_logarithm.png)

Định nghĩa có vẻ khá tùy tiện này (thực tế, chúng ta thậm chí còn chưa định nghĩa $e$) có lẽ không khiến người đọc cảm thấy nó là một logarit lấy gì làm "tự nhiên" cho lắm; thế nhưng chúng ta sẽ thấy rằng $\ln x$ càng ngày càng trở nên tự nhiên hơn khi chúng ta làm việc với nó nhiều hơn. John Napier thực chất đã khám phá ra logarit tự nhiên (với những sửa đổi nhỏ, và chưa gắn kết chúng với lũy thừa) từ trước năm 1590, nhiều năm trước khi bất kỳ loại logarit nào khác được biết đến. Hai ví dụ sau đây, được chứng minh trong mọi giáo trình giải tích, sẽ làm sáng tỏ đôi chút lý do tại sao logarit của Napier xứng đáng được gọi là "tự nhiên": (a) Trong Hình 6, diện tích của phần được tô đậm chính là $\ln x$. (b) Nếu một ngân hàng trả lãi kép ở mức lãi suất $r$, ghép lãi nửa năm một lần, thì số tiền thu về trên mỗi đô-la là $(1 + r/2)^2$

<!-- [Vol. 1 | Book Page 24 | PDF Page 40] -->

đô-la; nếu ghép lãi hàng quý, bạn nhận được $(1 + r/4)^4$ đô-la; và nếu ghép lãi hàng ngày, có lẽ bạn sẽ nhận được $(1 + r/365)^{365}$ đô-la. Bây giờ nếu tiền lãi được ghép *liên tục*, bạn sẽ nhận được chính xác $e^r$ đô-la trên mỗi đô-la (bỏ qua sai số làm tròn). Trong thời đại máy tính ngày nay, nhiều chủ ngân hàng thực sự đã áp dụng tới công thức giới hạn này.

Lịch sử thú vị của các khái niệm logarit và hàm mũ đã được kể lại trong loạt bài báo của F. Cajori, *AMM* **20** (1913), 5–14, 35–47, 75–84, 107–117, 148–151, 173–182, 205–210.

Chúng ta khép lại mục này bằng việc xem xét làm thế nào để *tính* logarit. Một phương pháp được gợi ý ngay lập tức bởi Phương trình $(7)$: Nếu ta đặt $b^x = y$ và nâng tất cả các vế của phương trình đó lên lũy thừa bậc $10^k$, ta thấy rằng

$$b^m \le y^{10^k} < b^{m+1}, \tag{16}$$

với một số nguyên $m$ nào đó. Tất cả những gì chúng ta phải làm để tìm logarit của $y$ là nâng $y$ lên lũy thừa khổng lồ này rồi tìm xem kết quả nằm giữa hai lũy thừa $(m, m + 1)$ nào của $b$; khi đó $m/10^k$ chính là đáp số tính đến $k$ chữ số thập phân.

Một sự điều chỉnh nhỏ đối với phương pháp tưởng chừng phi thực tế này lại dẫn đến một quy trình đơn giản và hợp lý. Chúng ta sẽ chỉ ra cách tính $\log_{10} x$ và biểu diễn đáp số trong hệ *nhị phân*, dưới dạng

$$\log_{10} x = n + b_1/2 + b_2/4 + b_3/8 + \dots\,. \tag{17}$$

Trước tiên, ta dịch chuyển dấu chấm thập phân của $x$ sang trái hoặc sang phải sao cho có $1 \le x/10^n < 10$; việc này xác định phần nguyên, $n$. Để thu được $b_1, b_2, \dots$, bây giờ ta đặt $x_0 = x/10^n$ và, với $k \ge 1$,

$$\begin{aligned}
b_k &= 0, & x_k &= x_{k-1}^2, && \text{nếu}\quad x_{k-1}^2 < 10; \\
b_k &= 1, & x_k &= x_{k-1}^2/10, && \text{nếu}\quad x_{k-1}^2 \ge 10.
\end{aligned} \tag{18}$$

Tính đúng đắn của quy trình này suy ra từ sự kiện là

$$1 \le x_k = x^{2^k} / 10^{2^k(n + b_1/2 + \dots + b_k/2^k)} < 10, \tag{19}$$

với $k = 0, 1, 2, \dots$, như có thể dễ dàng chứng minh bằng quy nạp.

Tất nhiên, trong thực tế chúng ta chỉ có thể làm việc với độ chính xác hữu hạn, nên không thể đặt $x_k = x_{k-1}^2$ một cách tuyệt đối chính xác. Thay vào đó, ta đặt $x_k = x_{k-1}^2$ đã được *làm tròn* (*rounded*) hoặc *cắt cụt* (*truncated*) tới một số chữ số thập phân nhất định. Ví dụ, dưới đây là quá trình tính $\log_{10} 2$ được làm tròn tới bốn chữ số có nghĩa:

$$\begin{aligned}
x_0 &= 2.000; \\
x_1 &= 4.000, & b_1 &= 0; \qquad & x_6 &= 1.845, & b_6 &= 1; \\
x_2 &= 1.600, & b_2 &= 1; \qquad & x_7 &= 3.404, & b_7 &= 0; \\
x_3 &= 2.560, & b_3 &= 0; \qquad & x_8 &= 1.159, & b_8 &= 1; \\
x_4 &= 6.554, & b_4 &= 0; \qquad & x_9 &= 1.343, & b_9 &= 0; \\
x_5 &= 4.295, & b_5 &= 1; \qquad & x_{10} &= 1.804, & b_{10} &= 0; \qquad \text{v.v.}
\end{aligned}$$

Sai số tính toán đã khiến cho sai số lan truyền; giá trị làm tròn đúng của $x_{10}$ phải là $1.798$. Điều này rốt cuộc sẽ dẫn đến việc $b_{19}$ bị tính sai, và

<!-- [Vol. 1 | Book Page 25 | PDF Page 41] -->

chúng ta nhận được giá trị nhị phân $0.0100110100010000011\dots$, tương ứng với giá trị thập phân $0.301031\dots$ thay vì giá trị đúng được cho trong Phương trình $(10)$.

Với bất kỳ phương pháp nào như thế này, việc khảo sát lượng sai số tính toán do các giới hạn đặt ra là hết sức cần thiết. Bài tập 27 thiết lập một cận trên cho sai số đó; khi tính toán với bốn chữ số có nghĩa như trên, ta thấy rằng sai số trong giá trị của logarit được đảm bảo nhỏ hơn $0.00044$. Sở dĩ đáp số ở trên của chúng ta chính xác hơn mức này chủ yếu là vì $x_0$, $x_1$, $x_2$, và $x_3$ đã thu được một cách *chính xác tuyệt đối*.

Phương pháp này đơn giản và khá thú vị, nhưng có lẽ nó không phải là cách tốt nhất để tính logarit trên máy tính. Một phương pháp khác được đưa ra trong bài tập 25.

---

### BÀI TẬP (EXERCISES)

**1.** $[00]$ Số hữu tỉ dương nhỏ nhất là số nào?

**2.** $[00]$ $1 + 0.239999999\dots$ có phải là một khai triển thập phân hay không?

**3.** $[02]$ $(-3)^{-3}$ bằng bao nhiêu?

**► 4.** $[05]$ $(0.125)^{-2/3}$ bằng bao nhiêu?

**5.** $[05]$ Chúng ta đã định nghĩa các số thực thông qua khai triển thập phân. Hãy thảo luận xem chúng ta có thể định nghĩa chúng thông qua khai triển nhị phân như thế nào, và đưa ra một định nghĩa để thay thế Phương trình $(2)$.

**6.** $[10]$ Cho $x = m + 0.d_1 d_2 \dots$ và $y = n + 0.e_1 e_2 \dots$ là các số thực. Hãy đưa ra một quy tắc để xác định xem $x = y$, $x < y$, hay $x > y$, dựa trên biểu diễn thập phân của chúng.

**7.** $[M23]$ Cho $x$ và $y$ là các số nguyên, hãy chứng minh các quy tắc số mũ, xuất phát từ định nghĩa được cho bởi Phương trình $(4)$.

**8.** $[25]$ Cho $m$ là một số nguyên dương. Hãy *chứng minh* rằng mọi số thực dương $u$ đều có một căn bậc $m$ dương duy nhất, bằng cách đưa ra một phương pháp kiến thiết lần lượt các giá trị $n, d_1, d_2, \dots$ trong khai triển thập phân của căn đó.

**9.** $[M23]$ Cho $x$ và $y$ là các số hữu tỉ, hãy chứng minh các quy tắc số mũ dưới giả thiết rằng các quy tắc đó đã nghiệm đúng khi $x$ và $y$ là các số nguyên.

**10.** $[18]$ Chứng minh rằng $\log_{10} 2$ không phải là một số hữu tỉ.

**► 11.** $[10]$ Nếu $b = 10$ và $x \approx \log_{10} 2$, ta sẽ cần biết giá trị của $x$ chính xác tới bao nhiêu chữ số thập phân để xác định được ba chữ số thập phân đầu tiên trong khai triển thập phân của $b^x$? (*Ghi chú:* Bạn có thể sử dụng kết quả của bài tập 10 trong phần thảo luận của mình.)

**12.** $[02]$ Giải thích tại sao Phương trình $(10)$ lại suy ra được từ các Phương trình $(8)$.

**► 13.** $[M23]$ (a) Cho $x$ là một số thực dương và $n$ là một số nguyên dương, hãy chứng minh bất đẳng thức $\sqrt[n]{1 + x} - 1 \le x/n$. (b) Sử dụng sự kiện này để giải thích hợp thức hóa các nhận xét ngay sau $(7)$.

**14.** $[15]$ Chứng minh Phương trình $(12)$.

**15.** $[10]$ Chứng minh hoặc bác bỏ:

$$\log_b x/y = \log_b x - \log_b y, \quad\text{nếu}\quad x, y > 0.$$

**16.** $[00]$ Có thể biểu diễn $\log_{10} x$ theo $\ln x$ và $\ln 10$ như thế nào?

**► 17.** $[05]$ Giá trị của $\lg 32$ là bao nhiêu? $\log_\pi \pi$? $\ln e$? $\log_b 1$? $\log_b(-1)$?

<!-- [Vol. 1 | Book Page 26 | PDF Page 42] -->

**18.** $[10]$ Chứng minh hoặc bác bỏ: $\log_8 x = \frac{1}{2}\lg x$.

**► 19.** $[20]$ Nếu $n$ là một số nguyên có biểu diễn thập phân dài $14$ chữ số, liệu giá trị của $n$ có chứa vừa trong một từ máy tính (*computer word*) có dung lượng $47$ bit và một bit dấu hay không?

**20.** $[10]$ Có mối liên hệ đơn giản nào giữa $\log_{10} 2$ và $\log_2 10$ hay không?

**21.** $[15]$ (*Logarit của logarit — Logs of logs.*) Hãy biểu diễn $\log_b \log_b x$ theo $\ln \ln x$, $\ln \ln b$, và $\ln b$.

**► 22.** $[20]$ (R. W. Hamming.) Chứng minh rằng

$$\lg x \approx \ln x + \log_{10} x,$$

với sai số nhỏ hơn $1\%$! (Nhờ vậy một bảng logarit tự nhiên và một bảng logarit thập phân có thể được kết hợp sử dụng để tìm giá trị xấp xỉ của cả logarit nhị phân.)

**23.** $[M25]$ Hãy đưa ra một chứng minh *hình học* rằng $\ln xy = \ln x + \ln y$, dựa trên Hình 6.

**24.** $[15]$ Giải thích cách sửa đổi phương pháp tính logarit cơ số $10$ ở cuối mục này để tạo ra logarit cơ số $2$.

**25.** $[22]$ Giả sử chúng ta có một máy tính nhị phân và một số $x$, $1 \le x < 2$. Hãy chỉ ra rằng thuật toán sau đây — vốn chỉ sử dụng các phép dịch bit, cộng, và trừ với số lượng tỉ lệ thuận với số chữ số chính xác mong muốn — có thể được dùng để tính một giá trị xấp xỉ cho $y = \log_b x$:

- **L1.** [Khởi tạo.] Đặt $y \leftarrow 0$, $z \leftarrow x$ dịch phải $1$ vị trí, $k \leftarrow 1$.
- **L2.** [Kiểm tra kết thúc.] Nếu $x = 1$, dừng lại.
- **L3.** [So sánh.] Nếu $x - z < 1$, đặt $z \leftarrow z$ dịch phải $1$ vị trí, $k \leftarrow k + 1$, và lặp lại bước này.
- **L4.** [Giảm giá trị.] Đặt $x \leftarrow x - z$, $z \leftarrow x$ dịch phải $k$ vị trí, $y \leftarrow y + \log_b(2^k/(2^k - 1))$, và quay lại bước L2. $\blacksquare$

[*Ghi chú:* Phương pháp này rất giống với phương pháp được dùng cho phép chia trong phần cứng máy tính. Ý tưởng này về bản chất bắt nguồn từ Henry Briggs, người đã sử dụng nó (ở dạng thập phân thay vì nhị phân) để tính các bảng logarit được xuất bản vào năm 1624. Chúng ta cần một bảng phụ chứa các hằng số $\log_b 2$, $\log_b(4/3)$, $\log_b(8/7)$, v.v., với số lượng giá trị bằng độ chính xác của máy tính. Thuật toán có bao hàm các sai số tính toán chủ đích khi các con số bị dịch sang phải, nhờ đó rốt cuộc $x$ sẽ được giảm về $1$ và thuật toán sẽ kết thúc. Mục đích của bài tập này là giải thích tại sao nó sẽ kết thúc và tại sao nó tính được một giá trị xấp xỉ của $\log_b x$.]

**26.** $[M27]$ Hãy xác định các cận trên cho độ chính xác của thuật toán trong bài tập trước, dựa trên độ chính xác được sử dụng trong các phép toán số học.

**► 27.** $[M25]$ Xét phương pháp tính $\log_{10} x$ đã thảo luận trong phần văn bản chính. Gọi $x'_k$ là giá trị xấp xỉ tính được của $x_k$, được xác định như sau: $x(1 - \delta) \le 10^n x'_0 \le x(1 + \epsilon)$; và khi xác định $x'_k$ theo các Phương trình $(18)$, đại lượng $y_k$ được dùng thay cho $(x'_{k-1})^2$, trong đó $(x'_{k-1})^2(1 - \delta) \le y_k \le (x'_{k-1})^2(1 + \epsilon)$ và $1 \le y_k < 100$. Ở đây $\delta$ và $\epsilon$ là các hằng số nhỏ phản ánh sai số cận trên và cận dưới do việc làm tròn hoặc cắt cụt. Nếu $\log' x$ ký hiệu kết quả của các phép tính đó, hãy chỉ ra rằng sau $k$ bước ta có

$$\log_{10} x + 2\log_{10}(1 - \delta) - 1/2^k < \log' x \le \log_{10} x + 2\log_{10}(1 + \epsilon).$$

**28.** $[M30]$ (R. Feynman.) Hãy phát triển một phương pháp tính $b^x$ khi $0 \le x < 1$, chỉ sử dụng các phép dịch bit, cộng, và trừ (tương tự như thuật toán trong bài tập 25), đồng thời phân tích độ chính xác của nó.

<!-- [Vol. 1 | Book Page 27 | PDF Page 43] -->

**29.** $[HM20]$ Cho $x$ là một số thực lớn hơn $1$. (a) Với số thực $b > 1$ nào thì $b \log_b x$ đạt giá trị nhỏ nhất? (b) Với *số nguyên* $b > 1$ nào thì nó đạt giá trị nhỏ nhất? (c) Với số nguyên $b > 1$ nào thì $(b + 1)\log_b x$ đạt giá trị nhỏ nhất?
