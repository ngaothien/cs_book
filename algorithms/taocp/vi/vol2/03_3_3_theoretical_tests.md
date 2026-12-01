<!-- [Vol. 2 | Book Page 80 | PDF Page 92] -->

# \*3.3.3. Các kiểm định lý thuyết (Theoretical Tests)

Mặc dù lúc nào cũng có thể kiểm định một bộ sinh số ngẫu nhiên bằng cách sử dụng các phương pháp trong mục trước, nhưng sẽ tốt hơn rất nhiều nếu có được các phép kiểm định *tiên nghiệm* (*a priori* tests): những kết quả lý thuyết cho chúng ta biết trước các phép kiểm định đó sẽ cho ra kết quả tốt đến mức nào. Những kết quả lý thuyết như vậy mang lại cho chúng ta sự thấu hiểu sâu sắc hơn nhiều về các phương pháp sinh số so với những kết quả thực nghiệm mang tính thử-và-sai. Trong mục này chúng ta sẽ nghiên cứu chi tiết hơn về các dãy đồng dư tuyến tính; nếu chúng ta biết trước kết quả của một số phép kiểm định sẽ ra sao trước khi thực sự sinh các con số, chúng ta sẽ có cơ hội tốt hơn để chọn $a$, $m$, và $c$ một cách thích hợp.

Việc phát triển loại lý thuyết này là khá khó khăn, mặc dù đã đạt được một số tiến bộ. Các kết quả thu được cho đến nay nhìn chung là dành cho *các kiểm định thống kê được thực hiện trên toàn bộ chu kỳ*. Không phải mọi kiểm định thống kê đều có ý nghĩa khi được áp dụng trên toàn bộ một chu kỳ — chẳng hạn, kiểm định phân phối đều sẽ cho ra kết quả quá hoàn hảo — nhưng kiểm định nối tiếp, kiểm định khoảng trống, kiểm định hoán vị, kiểm định cực đại, v.v., có thể được phân tích một cách hiệu quả theo cách này. Những nghiên cứu như vậy sẽ phát hiện ra tính không ngẫu nhiên *toàn cục* của một dãy, tức là hành vi không thỏa đáng trong các mẫu rất lớn.

Lý thuyết mà chúng ta sắp thảo luận rất giàu tính khai sáng, nhưng nó không loại bỏ sự cần thiết của việc kiểm định tính không ngẫu nhiên cục bộ bằng các phương pháp của Mục 3.3.2. Thật vậy, nhiệm vụ chứng minh bất cứ điều gì hữu ích về các dãy con ngắn dường như là rất khó. Chỉ có một vài kết quả lý thuyết được biết về hành vi của các dãy đồng dư tuyến tính trên phạm vi nhỏ hơn một chu kỳ đầy đủ; chúng sẽ được thảo luận ở cuối Mục 3.3.4. (Xem thêm bài tập 18.)

Chúng ta hãy bắt đầu với phép chứng minh của một quy luật *tiên nghiệm* đơn giản, cho trường hợp ít phức tạp nhất của kiểm định hoán vị. Ý chính của định lý đầu tiên của chúng ta là ta có $X_{n+1} < X_n$ trong khoảng một nửa số lần, miễn là dãy có tiềm lực (potency) cao.

**Định lý P.** *Cho $a$, $c$, và $m$ sinh ra một dãy đồng dư tuyến tính có chu kỳ cực đại; đặt $b = a - 1$ và gọi $d$ là ước số chung lớn nhất của $m$ và $b$. Xác suất để $X_{n+1} < X_n$ là bằng $\frac{1}{2} + r$, trong đó*
$$r = (2(c \bmod d) - d)/2m; \tag{1}$$
*do đó $|r| < d/2m$.*

<!-- [Vol. 2 | Book Page 81 | PDF Page 93] -->

*Chứng minh.* Phép chứng minh của định lý này liên quan đến một số kỹ thuật mà bản thân chúng cũng rất đáng quan tâm. Đầu tiên chúng ta định nghĩa
$$s(x) = (ax + c) \bmod m. \tag{2}$$
Như vậy, $X_{n+1} = s(X_n)$, và định lý quy về việc đếm số lượng các số nguyên $x$ sao cho $0 \le x < m$ và $s(x) < x$, bởi vì mọi số nguyên như vậy đều xuất hiện ở đâu đó trong chu kỳ. Chúng ta muốn chứng minh rằng con số này là
$$\frac{1}{2}(m + 2(c \bmod d) - d). \tag{3}$$

Hàm $\lceil (x - s(x))/m \rceil$ bằng $1$ khi $x > s(x)$, và nó bằng $0$ trong trường hợp ngược lại; do đó số đếm mà chúng ta muốn thu được có thể được viết đơn giản là
$$\begin{aligned}
\sum_{0 \le x < m} \left\lceil \frac{x - s(x)}{m} \right\rceil &= \sum_{0 \le x < m} \left\lceil \frac{x}{m} - \left( \frac{ax + c}{m} - \left\lfloor \frac{ax + c}{m} \right\rfloor \right) \right\rceil \\
&= \sum_{0 \le x < m} \left( \left\lfloor \frac{ax + c}{m} \right\rfloor - \left\lfloor \frac{bx + c}{m} \right\rfloor \right).
\end{aligned} \tag{4}$$
(Hãy nhớ lại rằng $\lceil -y \rceil = -\lfloor y \rfloor$ và $b = a - 1$.) Các tổng như vậy có thể được tính bằng phương pháp của bài tập 1.2.4–37, nơi chúng ta đã chứng minh rằng
$$\sum_{0 \le j < k} \left\lfloor \frac{hj + c}{k} \right\rfloor = \frac{(h - 1)(k - 1)}{2} + \frac{g - 1}{2} + g\lfloor c/g \rfloor, \qquad g = \gcd(h, k), \tag{5}$$
bất cứ khi nào $h$ và $k$ là các số nguyên và $k > 0$. Bởi vì $a$ nguyên tố cùng nhau với $m$, công thức này mang lại
$$\begin{aligned}
\sum_{0 \le x < m} \left\lfloor \frac{ax + c}{m} \right\rfloor &= \frac{(a - 1)(m - 1)}{2} + c, \\
\sum_{0 \le x < m} \left\lfloor \frac{bx + c}{m} \right\rfloor &= \frac{(b - 1)(m - 1)}{2} + \frac{d - 1}{2} + c - (c \bmod d),
\end{aligned}$$
và (3) suy ra ngay lập tức. $\blacksquare$

Phép chứng minh của Định lý P chỉ ra rằng các kiểm định *tiên nghiệm* quả thực có thể được tiến hành, miễn là chúng ta có khả năng xử lý thỏa đáng các tổng liên quan đến các hàm $\lfloor\ \rfloor$ và $\lceil\ \rceil$. Trong nhiều trường hợp, kỹ thuật mạnh nhất để xử lý các hàm sàn (floor) và trần (ceiling) là thay thế chúng bằng hai phép toán có phần đối xứng hơn:
$$\begin{aligned}
\delta(x) &= \lfloor x \rfloor + 1 - \lceil x \rceil = [x\text{ là số nguyên}]; \\
((x)) &= x - \lfloor x \rfloor - \tfrac{1}{2} + \tfrac{1}{2}\delta(x) = x - \lceil x \rceil + \tfrac{1}{2} - \tfrac{1}{2}\delta(x) = x - \tfrac{1}{2}(\lfloor x \rfloor + \lceil x \rceil).
\end{aligned} \tag{7}$$
Hàm thứ hai là một hàm “răng cưa” (sawtooth function) quen thuộc trong nghiên cứu chuỗi Fourier; đồ thị của nó được hiển thị trong Hình 7. Lý do lựa chọn làm việc với $((x))$ thay vì $\lfloor x \rfloor$ hay $\lceil x \rceil$ là vì $((x))$ sở hữu một số tính chất rất hữu ích:
$$((-x)) = -((x)); \tag{8}$$

<!-- [Vol. 2 | Book Page 82 | PDF Page 94] -->

![Hình 7. Hàm răng cưa $((x))$.](../../assets/vol2/fig_03_07_sawtooth_function.png)

$$\begin{aligned}
((x + n)) &= ((x)), \qquad \text{số nguyên } n; \tag{9} \\
((nx)) &= ((x)) + \left(\left(x + \frac{1}{n}\right)\right) + \cdots + \left(\left(x + \frac{n - 1}{n}\right)\right), \qquad \text{số nguyên } n \ge 1. \tag{10}
\end{aligned}$$
(Xem bài tập 2.)

Để thực hành làm việc với các hàm này, chúng ta hãy chứng minh lại Định lý P một lần nữa, lần này không dựa vào bài tập 1.2.4–37. Với sự trợ giúp của các phương trình (7), (8), (9), chúng ta có thể chỉ ra rằng
$$\begin{aligned}
\left\lceil \frac{x - s(x)}{m} \right\rceil &= \frac{x - s(x)}{m} - \left(\left(\frac{x - s(x)}{m}\right)\right) + \frac{1}{2} - \frac{1}{2}\delta\left(\frac{x - s(x)}{m}\right) \\
&= \frac{x - s(x)}{m} - \left(\left(\frac{x - (ax + c)}{m}\right)\right) + \frac{1}{2} \\
&= \frac{x - s(x)}{m} + \left(\left(\frac{bx + c}{m}\right)\right) + \frac{1}{2}
\end{aligned} \tag{11}$$
bởi vì $(x - s(x))/m$ không bao giờ là một số nguyên. Bây giờ
$$\sum_{0 \le x < m} \frac{x - s(x)}{m} = 0$$
bởi vì cả $x$ và $s(x)$ đều nhận mỗi giá trị của $\{0, 1, \ldots, m - 1\}$ đúng một lần; do đó (11) mang lại
$$\sum_{0 \le x < m} \left\lceil \frac{x - s(x)}{m} \right\rceil = \sum_{0 \le x < m} \left(\left(\frac{bx + c}{m}\right)\right) + \frac{m}{2}. \tag{12}$$
Đặt $b = b_0 d$, $m = m_0 d$, trong đó $b_0$ và $m_0$ nguyên tố cùng nhau. Chúng ta biết rằng $(b_0 x) \bmod m_0$ nhận các giá trị $\{0, 1, \ldots, m_0 - 1\}$ theo một thứ tự nào đó khi $x$ biến thiên từ $0$ đến $m_0 - 1$. Theo (9) và (10) cùng sự kiện là
$$\left(\left(\frac{b(x + m_0) + c}{m}\right)\right) = \left(\left(\frac{bx + c}{m}\right)\right)$$
ta có
$$\sum_{0 \le x < m} \left(\left(\frac{bx + c}{m}\right)\right) = d \sum_{0 \le x < m_0} \left(\left(\frac{bx + c}{m}\right)\right)$$

<!-- [Vol. 2 | Book Page 83 | PDF Page 95] -->

$$= d \sum_{0 \le x < m_0} \left(\left(\frac{c}{m} + \frac{b_0 x}{m_0}\right)\right) = d \left(\left(\frac{c}{d}\right)\right). \tag{13}$$
Định lý P suy ra ngay lập tức từ (12) và (13).

Một hệ quả của Định lý P là trên thực tế *bất kỳ* cách chọn nào của $a$ và $c$ cũng sẽ cho một xác suất hợp lý để $X_{n+1} < X_n$, ít nhất là trên toàn bộ chu kỳ, ngoại trừ những cách chọn có $d$ lớn. Một giá trị lớn của $d$ tương ứng với tiềm lực thấp, và chúng ta đã biết rằng các bộ sinh có tiềm lực thấp là không đáng mong muốn.

Định lý tiếp theo mang lại cho chúng ta một điều kiện nghiêm ngặt hơn cho việc lựa chọn $a$ và $c$; chúng ta sẽ xét *kiểm định tương quan nối tiếp* được áp dụng trên toàn bộ chu kỳ. Đại lượng $C$ được định nghĩa trong Mục 3.3.2, phương trình (23), là
$$C = \left( m \sum_{0 \le x < m} x s(x) - \left( \sum_{0 \le x < m} x \right)^2 \right) \bigg/ \left( m \sum_{0 \le x < m} x^2 - \left( \sum_{0 \le x < m} x \right)^2 \right). \tag{14}$$
Gọi $x'$ là phần tử sao cho $s(x') = 0$. Ta có
$$s(x) = m \left(\left(\frac{ax + c}{m}\right)\right) + \frac{m}{2}[x \ne x']. \tag{15}$$
Các công thức mà chúng ta sắp suy ra có thể được biểu diễn dễ dàng nhất thông qua tổng
$$\sigma(h, k, c) = 12 \sum_{0 \le j < k} \left(\left(\frac{j}{k}\right)\right) \left(\left(\frac{hj + c}{k}\right)\right), \tag{16}$$
một hàm quan trọng nảy sinh trong một số bài toán toán học. Nó được gọi là một *tổng Dedekind suy rộng* (generalized Dedekind sum), bởi vì Richard Dedekind đã giới thiệu hàm $\sigma(h, k, 0)$ vào năm 1876 khi bình luận về một trong những bản thảo chưa hoàn thành của Riemann. [Xem *Gesammelte math. Werke* của B. Riemann, ấn bản lần thứ 2 (1892), 466–478.]

Sử dụng các công thức quen thuộc
$$\sum_{0 \le x < m} x = \frac{m(m - 1)}{2} \qquad\text{và}\qquad \sum_{0 \le x < m} x^2 = \frac{m(m - \frac{1}{2})(m - 1)}{3},$$
việc biến đổi phương trình (14) thành
$$C = \frac{m\sigma(a, m, c) - 3 + 6(m - x' - c)}{m^2 - 1} \tag{17}$$
là hoàn toàn trực tiếp. (Xem bài tập 5.) Bởi vì $m$ thường rất lớn, chúng ta có thể lược bỏ các số hạng cỡ $1/m$, và ta có xấp xỉ
$$C \approx \sigma(a, m, c)/m, \tag{18}$$
với sai số nhỏ hơn $6/m$ về giá trị tuyệt đối.

Kiểm định tương quan nối tiếp lúc này quy về việc xác định giá trị của tổng Dedekind $\sigma(a, m, c)$. Việc tính $\sigma(a, m, c)$ trực tiếp từ định nghĩa (16) của nó hầu như chẳng dễ hơn việc tính trực tiếp chính hệ số tương quan đó, nhưng may mắn thay lại có sẵn những phương pháp đơn giản để tính các tổng Dedekind khá nhanh chóng.

<!-- [Vol. 2 | Book Page 84 | PDF Page 96] -->

**Bổ đề B** (“Luật thuận nghịch” cho các tổng Dedekind — “Reciprocity law” for Dedekind sums). *Cho $h$, $k$, $c$ là các số nguyên. Nếu $0 \le c < k$, $0 < h \le k$, và nếu $h$ nguyên tố cùng nhau với $k$, thì*
$$\sigma(h, k, c) + \sigma(k, h, c) = \frac{h}{k} + \frac{k}{h} + \frac{1}{hk} + \frac{6c^2}{hk} - 6\left\lfloor \frac{c}{h} \right\rfloor - 3e(h, c), \tag{19}$$
*trong đó*
$$e(h, c) = [c = 0] + [c \bmod h \ne 0]. \tag{20}$$

*Chứng minh.* Chúng ta dành lại cho độc giả việc chứng minh rằng, dưới các giả thiết này,
$$\sigma(h, k, c) + \sigma(k, h, c) = \sigma(h, k, 0) + \sigma(k, h, 0) + \frac{6c^2}{hk} - 6\left\lfloor \frac{c}{h} \right\rfloor - 3e(h, c) + 3. \tag{21}$$
(Xem bài tập 6.) Bổ đề lúc này chỉ cần phải được chứng minh trong trường hợp $c = 0$.

Phép chứng minh mà chúng ta sẽ đưa ra, dựa trên các căn phức của đơn vị, về cơ bản là của L. Carlitz. Thực ra có một phép chứng minh đơn giản hơn chỉ sử dụng các biến đổi sơ cấp trên các tổng (xem bài tập 7) — nhưng phương pháp sau đây hé lộ nhiều hơn về các công cụ toán học sẵn có cho những bài toán thuộc loại này và do đó giàu tính gợi mở hơn nhiều.

Cho $f(x)$ và $g(x)$ là các đa thức được định nghĩa như sau:
$$\begin{aligned}
f(x) &= 1 + x + \cdots + x^{k-1} = (x^k - 1)/(x - 1) \\
g(x) &= x + 2x^2 + \cdots + (k - 1)x^{k-1} \\
&= x f'(x) = k x^k/(x - 1) - x(x^k - 1)/(x - 1)^2.
\end{aligned} \tag{22}$$
Nếu $\omega$ là căn phức bậc $k$ của đơn vị $e^{2\pi i/k}$, ta có theo phương trình 1.2.9–(13)
$$\frac{1}{k} \sum_{0 \le j < k} \omega^{-jr} g(\omega^j x) = r x^r, \qquad \text{nếu } 0 \le r < k. \tag{23}$$
Đặt $x = 1$; khi đó $g(\omega^j x) = k/(\omega^j - 1)$ nếu $j \ne 0$, ngược lại nó bằng $k(k - 1)/2$. Do đó
$$r \bmod k = \sum_{0 < j < k} \frac{\omega^{-jr}}{\omega^j - 1} + \frac{1}{2}(k - 1), \qquad \text{nếu } r \text{ là một số nguyên}.$$
(Phương trình (23) chỉ ra rằng vế phải bằng $r$ khi $0 \le r < k$, và nó không đổi khi cộng thêm các bội của $k$ vào $r$.) Vì thế
$$\left(\left(\frac{r}{k}\right)\right) = \frac{1}{k} \sum_{0 < j < k} \frac{\omega^{-jr}}{\omega^j - 1} - \frac{1}{2k} + \frac{1}{2}\delta\left(\frac{r}{k}\right). \tag{24}$$
Công thức quan trọng này, vốn đúng bất cứ khi nào $r$ là một số nguyên, cho phép chúng ta quy nhiều phép tính liên quan đến $((r/k))$ về các tổng liên quan đến căn bậc $k$ của đơn vị, và nó đưa cả một loạt kỹ thuật hoàn toàn mới vào bức tranh. Đặc biệt, chúng ta nhận được công thức sau đây khi $h \perp k$:
$$\sigma(h, k, 0) + \frac{3(k - 1)}{k^2} = \frac{12}{k^2} \sum_{0 < r < k} \sum_{0 < i < k} \sum_{0 < j < k} \frac{\omega^{-ir}}{\omega^i - 1} \frac{\omega^{-jhr}}{\omega^j - 1}. \tag{25}$$

<!-- [Vol. 2 | Book Page 85 | PDF Page 97] -->

Vế phải của công thức này có thể được rút gọn bằng cách thực hiện phép lấy tổng theo $r$; ta có $\sum_{0 \le r < k} \omega^{rs} = f(\omega^s) = 0$ nếu $s \bmod k \ne 0$. Phương trình (25) lúc này rút gọn thành
$$\sigma(h, k, 0) + \frac{3(k - 1)}{k} = \frac{12}{k} \sum_{0 < j < k} \frac{1}{(\omega^{-jh} - 1)(\omega^j - 1)}. \tag{26}$$
Một công thức tương tự cũng thu được cho $\sigma(k, h, 0)$, với $\zeta = e^{2\pi i/h}$ thay thế cho $\omega$.

Không dễ thấy ngay chúng ta có thể làm gì với tổng trong (26), nhưng có một cách tiến hành thanh lịch, dựa trên sự kiện là mỗi số hạng của tổng là một hàm của $\omega^j$, trong đó $0 < j < k$; do đó tổng này về cơ bản được lấy trên các căn bậc $k$ của đơn vị khác $1$. Bất cứ khi nào $x_1, x_2, \ldots, x_n$ là các số phức phân biệt, ta đều có đồng nhất thức
$$\sum_{j=1}^n \frac{1}{(x_j - x_1)\ldots(x_j - x_{j-1})(x - x_j)(x_j - x_{j+1})\ldots(x_j - x_n)} = \frac{1}{(x - x_1)\ldots(x - x_n)}, \tag{27}$$
suy ra từ phương pháp thông thường khi khai triển vế phải thành các phân thức đơn giản. Hơn nữa, nếu $q(x) = (x - y_1)(x - y_2)\ldots(x - y_m)$, ta có
$$q'(y_j) = (y_j - y_1)\ldots(y_j - y_{j-1})(y_j - y_{j+1})\ldots(y_j - y_m); \tag{28}$$
đồng nhất thức này thường có thể được sử dụng để rút gọn các biểu thức giống như những biểu thức ở vế trái của (27). Khi $h$ và $k$ nguyên tố cùng nhau, các số $\omega, \omega^2, \ldots, \omega^{k-1}, \zeta, \zeta^2, \ldots, \zeta^{h-1}$ đều phân biệt nhau; do đó chúng ta có thể xét công thức (27) trong trường hợp đặc biệt của đa thức $(x - \omega)\ldots(x - \omega^{k-1})(x - \zeta)\ldots(x - \zeta^{h-1}) = (x^k - 1)(x^h - 1)/(x - 1)^2$, thu được đồng nhất thức sau đây theo $x$:
$$\frac{1}{h} \sum_{0 < j < h} \frac{\zeta^j(\zeta^j - 1)^2}{(\zeta^{jk} - 1)(x - \zeta^j)} + \frac{1}{k} \sum_{0 < j < k} \frac{\omega^j(\omega^j - 1)^2}{(\omega^{jh} - 1)(x - \omega^j)} = \frac{(x - 1)^2}{(x^h - 1)(x^k - 1)}. \tag{29}$$
Đồng nhất thức này có nhiều hệ quả thú vị, và nó dẫn đến vô số công thức thuận nghịch cho các tổng thuộc dạng được cho trong phương trình (26). Ví dụ, nếu chúng ta lấy đạo hàm (29) hai lần theo $x$ và cho $x \to 1$, ta tìm thấy rằng
$$\frac{2}{h} \sum_{0 < j < h} \frac{\zeta^j(\zeta^j - 1)^2}{(\zeta^{jk} - 1)(1 - \zeta^j)^3} + \frac{2}{k} \sum_{0 < j < k} \frac{\omega^j(\omega^j - 1)^2}{(\omega^{jh} - 1)(1 - \omega^j)^3} = \frac{1}{6}\left(\frac{h}{k} + \frac{k}{h} + \frac{1}{hk}\right) + \frac{1}{2} - \frac{1}{2h} - \frac{1}{2k}.$$
Thay $j$ bởi $h - j$ và bởi $k - j$ trong các tổng này và sử dụng (26) để nhận được
$$\frac{1}{6}\left(\sigma(k, h, 0) + \frac{3(h - 1)}{h}\right) + \frac{1}{6}\left(\sigma(h, k, 0) + \frac{3(k - 1)}{k}\right) = \frac{1}{6}\left(\frac{h}{k} + \frac{k}{h} + \frac{1}{hk}\right) + \frac{1}{2} - \frac{1}{2h} - \frac{1}{2k},$$
vốn tương đương với kết quả mong muốn. $\blacksquare$

<!-- [Vol. 2 | Book Page 86 | PDF Page 98] -->

Bổ đề B cung cấp cho chúng ta một hàm tường minh $f(h, k, c)$ sao cho
$$\sigma(h, k, c) = f(h, k, c) - \sigma(k, h, c) \tag{30}$$
bất cứ khi nào $0 < h \le k$, $0 \le c < k$, và $h$ nguyên tố cùng nhau với $k$. Từ định nghĩa (16), rõ ràng là
$$\sigma(k, h, c) = \sigma(k \bmod h,\, h,\, c \bmod h). \tag{31}$$
Do đó chúng ta có thể sử dụng (30) một cách lặp đi lặp lại để tính $\sigma(h, k, c)$, sử dụng một quá trình làm giảm các tham số giống như trong thuật toán Euclid.

Những sự rút gọn xa hơn nữa xảy ra khi chúng ta khảo sát kỹ hơn thủ tục lặp này. Chúng ta hãy đặt $m_1 = k$, $m_2 = h$, $c_1 = c$, và lập bảng sau đây:
$$\begin{aligned}
m_1 &= a_1 m_2 + m_3 & c_1 &= b_1 m_2 + c_2 \\
m_2 &= a_2 m_3 + m_4 & c_2 &= b_2 m_3 + c_3 \\
m_3 &= a_3 m_4 + m_5 & c_3 &= b_3 m_4 + c_4 \\
m_4 &= a_4 m_5 & c_4 &= b_4 m_5 + c_5
\end{aligned} \tag{32}$$
Ở đây
$$\begin{aligned}
a_j &= \lfloor m_j / m_{j+1} \rfloor, & b_j &= \lfloor c_j / m_{j+1} \rfloor, \\
m_{j+2} &= m_j \bmod m_{j+1}, & c_{j+1} &= c_j \bmod m_{j+1},
\end{aligned} \tag{33}$$
và từ đó suy ra rằng
$$0 \le m_{j+1} < m_j, \qquad 0 \le c_j < m_j. \tag{34}$$
Để thuận tiện, chúng ta đã giả sử rằng thuật toán Euclid dừng lại trong (32) sau bốn bước lặp; giả định này sẽ làm bộc lộ khuôn mẫu vốn đúng trong trường hợp tổng quát. Bởi vì ngay từ đầu $h$ và $k$ đã nguyên tố cùng nhau, chúng ta phải có $m_5 = 1$ và $c_5 = 0$ trong (32).

Chúng ta cũng hãy giả sử rằng $c_3 \ne 0$ nhưng $c_4 = 0$, nhằm cảm nhận được tác động của điều này lên hệ thức truy hồi. Các phương trình (30) và (31) mang lại
$$\begin{aligned}
\sigma(h, k, c) &= \sigma(m_2, m_1, c_1) \\
&= f(m_2, m_1, c_1) - \sigma(m_3, m_2, c_2) \\
&= \cdots \\
&= f(m_2, m_1, c_1) - f(m_3, m_2, c_2) + f(m_4, m_3, c_3) - f(m_5, m_4, c_4).
\end{aligned}$$
Phần thứ nhất, $h/k + k/h$, của công thức cho $f(h, k, c)$ trong (19) đóng góp
$$\frac{m_2}{m_1} + \frac{m_1}{m_2} - \frac{m_3}{m_2} - \frac{m_2}{m_3} + \frac{m_4}{m_3} + \frac{m_3}{m_4} - \frac{m_5}{m_4} - \frac{m_4}{m_5}$$
vào tổng chung, và biểu thức này rút gọn thành
$$\frac{h}{k} + \frac{m_1 - m_3}{m_2} - \frac{m_2 - m_4}{m_3} + \frac{m_3 - m_5}{m_4} - \frac{m_4}{m_5} = \frac{h}{k} + a_1 - a_2 + a_3 - a_4.$$
Phần tiếp theo của (19), $1/hk$, cũng dẫn đến một đóng góp đơn giản; theo phương trình 4.5.3–(9) và các công thức khác trong Mục 4.5.3, ta có
$$\frac{1}{m_1 m_2} - \frac{1}{m_2 m_3} + \frac{1}{m_3 m_4} - \frac{1}{m_4 m_5} = \frac{h'}{k} - 1, \tag{35}$$

<!-- [Vol. 2 | Book Page 87 | PDF Page 99] -->

trong đó $h'$ là số nguyên duy nhất thỏa mãn
$$h'h \equiv 1 \ (\text{modulo } k), \qquad 0 < h' \le k. \tag{36}$$
Cộng tất cả các phần đóng góp lại, và nhớ tới giả định của chúng ta rằng $c_4 = 0$ (sao cho $e(m_4, c_3) = 0$, xem (20)), chúng ta tìm thấy rằng
$$\begin{aligned}
\sigma(h, k, c) &= \frac{h + h'}{k} + (a_1 - a_2 + a_3 - a_4) - 6(b_1 - b_2 + b_3 - b_4) \\
&\qquad + 6\left(\frac{c_1^2}{m_1 m_2} - \frac{c_2^2}{m_2 m_3} + \frac{c_3^2}{m_3 m_4} - \frac{c_4^2}{m_4 m_5}\right) + 2,
\end{aligned}$$
theo bảng giả định (32). Các kết quả tương tự cũng đúng trong trường hợp tổng quát:

**Định lý D.** *Cho $h$, $k$, $c$ là các số nguyên với $0 < h \le k$, $0 \le c < k$, và $h$ nguyên tố cùng nhau với $k$. Hãy lập “bảng Euclid” như được định nghĩa trong (33) ở trên, và giả sử rằng quá trình dừng lại sau $t$ bước với $m_{t+1} = 1$. Gọi $s$ là chỉ số dưới nhỏ nhất sao cho $c_s = 0$, và gọi $h'$ được định nghĩa bởi (36). Khi đó*
$$\begin{aligned}
\sigma(h, k, c) &= \frac{h + h'}{k} + \sum_{1 \le j \le t} (-1)^{j+1} \left(a_j - 6b_j + 6\frac{c_j^2}{m_j m_{j+1}}\right) \\
&\qquad\qquad\qquad\qquad + 3\big((-1)^s + \delta_{s1}\big) - 2 + (-1)^t. \quad \blacksquare
\end{aligned}$$

Thuật toán Euclid được phân tích cẩn thận trong Mục 4.5.3; các đại lượng $a_1, a_2, \ldots, a_t$ được gọi là các *thương bộ phận* (partial quotients) của $h/k$. Định lý 4.5.3F cho chúng ta biết rằng số bước lặp, $t$, sẽ không bao giờ vượt quá $\log_\phi k$; do đó các tổng Dedekind có thể được tính rất nhanh. Các số hạng $c_j^2 / m_j m_{j+1}$ có thể được rút gọn hơn nữa, và một thuật toán hiệu quả để tính $\sigma(h, k, c)$ xuất hiện trong bài tập 17.

Bây giờ khi đã phân tích xong các tổng Dedekind suy rộng, chúng ta hãy áp dụng kiến thức của mình vào việc xác định các hệ số tương quan nối tiếp.

**Ví dụ 1.** *Tìm tương quan nối tiếp khi $m = 2^{35}$, $a = 2^{34} + 1$, $c = 1$.*

*Lời giải.* Ta có
$$C = \big(2^{35}\sigma(2^{34} + 1, 2^{35}, 1) - 3 + 6(2^{35} - (2^{34} - 1) - 1)\big)/(2^{70} - 1),$$
theo phương trình (17). Để tính $\sigma(2^{34} + 1, 2^{35}, 1)$, chúng ta có thể lập bảng
$$\begin{array}{llll}
m_1 = 2^{35} & & c_1 = 1 & \\
m_2 = 2^{34} + 1 & a_1 = 1 & c_2 = 1 & b_1 = 0 \\
m_3 = 2^{34} - 1 & a_2 = 1 & c_3 = 1 & b_2 = 0 \\
m_4 = 2 & a_3 = 2^{33} - 1 & c_4 = 1 & b_3 = 0 \\
m_5 = 1 & a_4 = 2 & c_5 = 0 & b_4 = 1
\end{array}$$
Bởi vì $h' = 2^{34} + 1$, giá trị theo Định lý D tính ra bằng $2^{33} - 3 + 2^{-32}$. Như vậy
$$C = (2^{68} + 5)/(2^{70} - 1) = \tfrac{1}{4} + \epsilon, \qquad |\epsilon| < 2^{-67}. \tag{37}$$
Một tương quan như vậy là quá, quá cao đối với tính ngẫu nhiên. Tất nhiên, bộ sinh này có tiềm lực rất thấp, và chúng ta đã bác bỏ nó vì không ngẫu nhiên rồi.

<!-- [Vol. 2 | Book Page 88 | PDF Page 100] -->

**Ví dụ 2.** *Tìm tương quan nối tiếp xấp xỉ khi $m = 10^{10}$, $a = 10001$, $c = 2113248653$.*

*Lời giải.* Ta có $C \approx \sigma(a, m, c)/m$, và phép tính diễn ra như sau:
$$\begin{array}{r@{\;=\;}lr@{\;=\;}lr@{\;=\;}lr@{\;=\;}l}
m_1 & 10000000000 & \multicolumn{2}{l}{} & c_1 & 2113248653 & \multicolumn{2}{l}{} \\
m_2 & 10001 & a_1 & 999900 & c_2 & 7350 & b_1 & 211303 \\
m_3 & 100 & a_2 & 100 & c_3 & 50 & b_2 & 73 \\
m_4 & 1 & a_3 & 100 & c_4 & 0 & b_3 & 50
\end{array}$$
$$\sigma(m_2, m_1, c_1) = -31.6926653544; \qquad C \approx -3 \cdot 10^{-9}. \tag{38}$$
Đây quả thực là một giá trị rất đáng nể của $C$. Nhưng bộ sinh này lại chỉ có tiềm lực bằng $3$, *vì vậy nó không thực sự là một nguồn số ngẫu nhiên tốt cho lắm bất chấp sự thật là nó có tương quan nối tiếp thấp*. Việc có tương quan nối tiếp thấp là điều kiện cần, nhưng chưa đủ.

**Ví dụ 3.** *Ước lượng tương quan nối tiếp cho $a$, $m$, và $c$ tổng quát.*

*Lời giải.* Nếu chúng ta chỉ xét một lần áp dụng (30), ta có
$$\sigma(a, m, c) \approx \frac{m}{a} + 6\frac{c^2}{am} - 6\frac{c}{a} - \sigma(m, a, c).$$
Bây giờ $|\sigma(m, a, c)| < a$ theo bài tập 12, và do đó
$$C \approx \frac{\sigma(a, m, c)}{m} \approx \frac{1}{a}\left(1 - 6\frac{c}{m} + 6\left(\frac{c}{m}\right)^2\right). \tag{39}$$
Sai số trong xấp xỉ này nhỏ hơn $(a + 6)/m$ về giá trị tuyệt đối.

Ước lượng trong (39) là kết quả lý thuyết đầu tiên được biết đến về tính ngẫu nhiên của các bộ sinh đồng dư. R. R. Coveyou [*JACM* **7** (1960), 72–74] đã thu được nó bằng cách lấy trung bình trên tất cả các số *thực* $x$ giữa $0$ và $m$ thay vì chỉ xét các giá trị nguyên (xem bài tập 21); sau đó Martin Greenberger [*Math. Comp.* **15** (1961), 383–389] đã đưa ra một phép thiết lập chặt chẽ bao gồm cả ước lượng cho số hạng sai số.

Thế là bắt đầu một trong những chương buồn nhất trong lịch sử khoa học máy tính! Mặc dù phép xấp xỉ ở trên là hoàn toàn đúng đắn, nó đã bị áp dụng sai lầm một cách tai hại trong thực tế; người ta đã từ bỏ những bộ sinh hoàn toàn tốt mà họ đang sử dụng và thay thế chúng bằng những bộ sinh tồi tệ vốn chỉ trông có vẻ tốt dưới góc nhìn của (39). Trong hơn một thập kỷ, những bộ sinh số ngẫu nhiên phổ biến nhất được sử dụng hàng ngày đều mang khiếm khuyết nghiêm trọng, chỉ vì một bước tiến lý thuyết.

> *Một chút Học vấn là một Thứ nguy hiểm.*
> (*A little Learning is a dang'rous Thing.*)
> — ALEXANDER POPE, *An Essay on Criticism*, 215 (1711)

Nếu chúng ta muốn rút kinh nghiệm từ những sai lầm trong quá khứ, tốt hơn hết chúng ta nên xem xét cẩn thận cách mà (39) đã bị lạm dụng. Trước hết, người ta đã giả định một cách thiếu phê phán rằng một tương quan nối tiếp nhỏ trên toàn bộ chu kỳ sẽ là một sự đảm bảo khá tốt cho

<!-- [Vol. 2 | Book Page 89 | PDF Page 101] -->

tính ngẫu nhiên; nhưng trên thực tế nó thậm chí còn chẳng đảm bảo nổi một tương quan nối tiếp nhỏ cho $1000$ phần tử liên tiếp của dãy (xem bài tập 14).

Thứ hai, (39) và số hạng sai số của nó sẽ chỉ đảm bảo một giá trị tương đối nhỏ của $C$ khi $a \approx \sqrt{m}$; do đó người ta đã gợi ý chọn các thừa số nhân gần $\sqrt{m}$. Trên thực tế, chúng ta sẽ thấy rằng hầu như mọi thừa số nhân đều cho một giá trị của $C$ nhỏ hơn đáng kể so với $1/\sqrt{m}$, do đó (39) không phải là một xấp xỉ tốt cho lắm đối với hành vi thực sự. Việc cực tiểu hóa một cận trên thô của $C$ không làm cực tiểu hóa $C$.

Thứ ba, người ta đã nhận xét rằng (39) mang lại ước lượng tốt nhất của nó khi
$$c/m \approx \tfrac{1}{2} \pm \tfrac{1}{6}\sqrt{3}, \tag{40}$$
bởi vì các giá trị này là nghiệm của $1 - 6x + 6x^2 = 0$. “Khi thiếu vắng bất kỳ tiêu chuẩn nào khác để chọn $c$, chúng ta cứ việc dùng tiêu chuẩn này cũng được.” Phát biểu sau không phải là sai, nhưng cùng lắm nó chỉ gây hiểu lầm, bởi vì kinh nghiệm đã chỉ ra rằng giá trị của $c$ hầu như chẳng có chút ảnh hưởng nào đến giá trị thực sự của tương quan nối tiếp khi $a$ là một thừa số nhân tốt; cách chọn (40) chỉ làm giảm đáng kể $C$ trong những trường hợp giống như Ví dụ 2 ở trên. Và chúng ta đang tự lừa dối chính mình trong những trường hợp như vậy, bởi vì thừa số nhân tồi đó sẽ bộc lộ những khiếm khuyết của nó theo những cách khác.

Rõ ràng chúng ta cần một ước lượng tốt hơn (39); và một ước lượng như vậy hiện nay đã sẵn có nhờ vào Định lý D, vốn bắt nguồn chủ yếu từ công trình của Ulrich Dieter [*Math. Comp.* **25** (1971), 855–883]. Định lý D hàm ý rằng $\sigma(a, m, c)$ *sẽ nhỏ nếu các thương bộ phận của $a/m$ là nhỏ*. Thật vậy, bằng cách phân tích kỹ hơn nữa các tổng Dedekind suy rộng, có thể thu được một ước lượng khá sắc bén:

**Định lý K.** *Dưới các giả định của Định lý D, ta luôn có*
$$-\frac{1}{2}\sum_{\substack{1 \le j \le t \\ j\text{ lẻ}}} a_j - \sum_{\substack{1 \le j \le t \\ j\text{ chẵn}}} a_j \le \sigma(h, k, c) \le \sum_{\substack{1 \le j \le t \\ j\text{ lẻ}}} a_j + \frac{1}{2}\sum_{\substack{1 \le j \le t \\ j\text{ chẵn}}} a_j - \frac{1}{2}. \tag{41}$$

*Chứng minh.* Xem D. E. Knuth, *Acta Arithmetica* **33** (1978), 297–325, nơi chứng minh thêm rằng các cận này về cơ bản là tốt nhất có thể khi có mặt các thương bộ phận lớn. $\blacksquare$

**Ví dụ 4.** *Ước lượng tương quan nối tiếp cho $a = 3141592621$, $m = 2^{35}$, $c$ lẻ.*

*Lời giải.* Các thương bộ phận của $a/m$ là $10, 1, 14, 1, 7, 1, 1, 1, 3, 3, 3, 5, 2, 1, 8, 7, 1, 4, 1, 2, 4, 2$; do đó theo Định lý K
$$-55 \le \sigma(a, m, c) \le 67.5,$$
và tương quan nối tiếp được đảm bảo là cực kỳ thấp đối với mọi $c$.

Hãy lưu ý rằng cận này tốt hơn đáng kể so với những gì chúng ta có thể thu được từ (39), bởi vì sai số trong (39) có cỡ $a/m$; thừa số nhân “ngẫu nhiên” của chúng ta hóa ra lại tốt hơn nhiều so với một thừa số nhân được chọn riêng để trông có vẻ tốt trên cơ sở của (39). Trên thực tế, có thể chứng minh rằng giá trị *trung bình* của $\sum_{j=1}^t a_j$, tính trên tất cả

<!-- [Vol. 2 | Book Page 90 | PDF Page 102] -->

các thừa số nhân $a$ nguyên tố cùng nhau với $m$, là
$$\frac{6}{\pi^2}(\ln m)^2 + O\big((\log m)(\log\log m)^4\big)$$
(xem bài tập 4.5.3–35). Do đó xác suất để một thừa số nhân ngẫu nhiên có $\sum_{j=1}^t a_j$ lớn, chẳng hạn lớn hơn $(\log m)^{2+\epsilon}$ với một $\epsilon > 0$ cố định nào đó, tiến về không khi $m \to \infty$. Điều này củng cố bằng chứng thực nghiệm rằng hầu hết mọi dãy đồng dư tuyến tính đều có tương quan nối tiếp cực kỳ thấp trên toàn bộ chu kỳ.

Các bài tập bên dưới chỉ ra rằng các kiểm định *tiên nghiệm* khác, chẳng hạn như kiểm định nối tiếp trên toàn bộ chu kỳ, cũng có thể được biểu diễn thông qua một vài tổng Dedekind suy rộng. Từ Định lý K suy ra rằng các dãy đồng dư tuyến tính sẽ vượt qua các phép kiểm định đó miễn là một số phân số được chỉ định (phụ thuộc vào $a$ và $m$ nhưng không phụ thuộc vào $c$) có các thương bộ phận nhỏ. Đặc biệt, kết quả của bài tập 19 hàm ý rằng *kiểm định nối tiếp trên các cặp sẽ được vượt qua một cách thỏa đáng khi và chỉ khi $a/m$ không có các thương bộ phận lớn*.

Cuốn sách *Dedekind Sums* của Hans Rademacher và Emil Grosswald (Math. Assoc. of America, Carus Monograph No. 16, 1972) thảo luận về lịch sử và các tính chất của các tổng Dedekind cùng những tổng quát hóa của chúng. Các kiểm định lý thuyết xa hơn nữa, bao gồm kiểm định nối tiếp trong số chiều cao hơn, được thảo luận trong Mục 3.3.4.

## BÀI TẬP — Bộ thứ nhất (EXERCISES — First Set)

**1.** [*M10*] Biểu diễn $x \bmod y$ thông qua hàm răng cưa và hàm $\delta$.

**2.** [*M20*] Chứng minh “luật nhân bản” (replicative law), phương trình (10).

**3.** [*HM22*] Khai triển chuỗi Fourier (theo các hàm sin và cosin) của hàm $((x))$ là gì?

► **4.** [*M19*] Nếu $m = 10^{10}$, giá trị cao nhất có thể của $d$ (theo ký hiệu của Định lý P) là bao nhiêu, biết rằng tiềm lực của bộ sinh là $10$?

**5.** [*M21*] Thực hiện việc thiết lập phương trình (17).

**6.** [*M27*] Giả sử rằng $hh' + kk' = 1$.
- a) Chứng minh, mà không sử dụng Bổ đề B, rằng
$$\sigma(h, k, c) = \sigma(h, k, 0) + 12 \sum_{0 < j < c} \left(\left(\frac{h'j}{k}\right)\right) + 6\left(\left(\frac{h'c}{k}\right)\right)$$
với mọi số nguyên $c \ge 0$.
- b) Chứng minh rằng $\left(\left(\dfrac{h'j}{k}\right)\right) + \left(\left(\dfrac{k'j}{h}\right)\right) = \dfrac{j}{hk} - \dfrac{1}{2}\delta\left(\dfrac{j}{h}\right)$ nếu $0 < j < k$.
- c) Dưới các giả định của Bổ đề B, hãy chứng minh phương trình (21).

► **7.** [*M24*] Đưa ra một phép chứng minh cho luật thuận nghịch (19), khi $c = 0$, bằng cách sử dụng luật thuận nghịch tổng quát của bài tập 1.2.4–45.

► **8.** [*M34*] (L. Carlitz.) Đặt
$$\rho(p, q, r) = 12 \sum_{0 \le j < r} \left(\left(\frac{jp}{r}\right)\right) \left(\left(\frac{jq}{r}\right)\right).$$

<!-- [Vol. 2 | Book Page 91 | PDF Page 103] -->

Bằng cách tổng quát hóa phương pháp chứng minh được sử dụng trong Bổ đề B, hãy chứng minh đồng nhất thức tuyệt đẹp sau đây của H. Rademacher: Nếu mỗi số trong $p, q, r$ đều nguyên tố cùng nhau với hai số còn lại,
$$\rho(p, q, r) + \rho(q, r, p) + \rho(r, p, q) = \frac{p}{qr} + \frac{q}{rp} + \frac{r}{pq} - 3.$$
(Luật thuận nghịch cho các tổng Dedekind, với $c = 0$, là trường hợp đặc biệt $r = 1$.)

**9.** [*M40*] Có tồn tại một phép chứng minh đơn giản cho đồng nhất thức Rademacher (bài tập 8) đi theo hướng chứng minh trong bài tập 7 của một trường hợp đặc biệt hay không?

**10.** [*M20*] Chứng minh rằng khi $0 < h < k$, có thể biểu diễn $\sigma(k - h, k, c)$ và $\sigma(h, k, -c)$ một cách dễ dàng thông qua $\sigma(h, k, c)$.

**11.** [*M30*] Các công thức được cho trong chính văn chỉ cho chúng ta cách tính $\sigma(h, k, c)$ khi $h$ và $k$ nguyên tố cùng nhau và $c$ là một số nguyên. Đối với trường hợp tổng quát, hãy chứng minh rằng
- a) $\sigma(dh, dk, dc) = \sigma(h, k, c)$, với số nguyên $d > 0$;
- b) $\sigma(h, k, c + \theta) = \sigma(h, k, c) + 6((h'c/k))$, với số nguyên $c$, số thực $0 < \theta < 1$, $h \perp k$, và $hh' \equiv 1$ (modulo $k$).

**12.** [*M24*] Chứng minh rằng nếu $h$ nguyên tố cùng nhau với $k$ và $c$ là một số nguyên, thì $|\sigma(h, k, c)| \le (k - 1)(k - 2)/k$.

**13.** [*M24*] Tổng quát hóa phương trình (26) sao cho nó đưa ra một biểu thức cho $\sigma(h, k, c)$.

► **14.** [*M20*] Bộ sinh đồng dư tuyến tính có $m = 2^{35}$, $a = 2^{18} + 1$, $c = 1$, đã được đưa vào kiểm định tương quan nối tiếp trên ba lô gồm $1000$ số liên tiếp, và kết quả là một tương quan rất cao, nằm giữa $0.2$ và $0.3$, trong mỗi trường hợp. Tương quan nối tiếp của bộ sinh này, tính trên tất cả $2^{35}$ số của chu kỳ, là bao nhiêu?

**15.** [*M21*] Tổng quát hóa Bổ đề B sao cho nó áp dụng cho mọi giá trị *thực* của $c$, $0 \le c < k$.

**16.** [*M24*] Cho trước bảng Euclid được định nghĩa trong (33), đặt $p_0 = 1$, $p_1 = a_1$, và $p_j = a_j p_{j-1} + p_{j-2}$ với $1 < j \le t$. Chứng minh rằng phần phức tạp của tổng trong Định lý D có thể được viết lại như sau, giúp tránh các phép tính không nguyên:
$$\sum_{1 \le j \le t} (-1)^{j+1} \frac{c_j^2}{m_j m_{j+1}} = \frac{1}{m_1} \sum_{1 \le j \le t} (-1)^{j+1} b_j (c_j + c_{j+1}) p_{j-1}.$$
[*Gợi ý:* Chứng minh rằng $\sum_{1 \le j \le r} (-1)^{j+1} / m_j m_{j+1} = (-1)^{r+1} p_{r-1} / m_1 m_{r+1}$ với $1 \le r \le t$.]

**17.** [*M22*] Thiết kế một thuật toán tính $\sigma(h, k, c)$ cho các số nguyên $h, k, c$ thỏa mãn các giả thiết của Định lý D. Thuật toán của bạn chỉ được sử dụng số học nguyên (với độ chính xác không giới hạn), và nó phải tạo ra câu trả lời dưới dạng $A + B/k$ trong đó $A$ và $B$ là các số nguyên. (Xem bài tập 16.) Nếu có thể, chỉ sử dụng một số hữu hạn các biến để lưu trữ tạm thời, thay vì duy trì các mảng như $a_1, a_2, \ldots, a_t$.

► **18.** [*M23*] (U. Dieter.) Cho trước các số nguyên dương $h, k, z$, đặt
$$S(h, k, c, z) = \sum_{0 \le j < z} \left(\left(\frac{hj + c}{k}\right)\right).$$
Chứng minh rằng tổng này có thể được tính dưới dạng đóng, thông qua các tổng Dedekind suy rộng và hàm răng cưa. [*Gợi ý:* Khi $z \le k$, đại lượng $\lfloor j/k \rfloor - \lfloor (j - z)/k \rfloor$ bằng $1$ với $0 \le j < z$, và nó bằng $0$ với $z \le j < k$, vì vậy chúng ta có thể đưa thừa số này vào và lấy tổng trên $0 \le j < k$.]

<!-- [Vol. 2 | Book Page 92 | PDF Page 104] -->

► **19.** [*M23*] Chứng minh rằng *kiểm định nối tiếp* có thể được phân tích trên toàn bộ chu kỳ, thông qua các tổng Dedekind suy rộng, bằng cách tìm một công thức cho xác suất để $\alpha \le X_n < \beta$ và $\alpha' \le X_{n+1} < \beta'$ khi $\alpha, \beta, \alpha', \beta'$ là các số nguyên cho trước với $0 \le \alpha < \beta \le m$ và $0 \le \alpha' < \beta' \le m$. [*Gợi ý:* Xét đại lượng $\lfloor (x - \alpha)/m \rfloor - \lfloor (x - \beta)/m \rfloor$.]

**20.** [*M29*] (U. Dieter.) Mở rộng Định lý P bằng cách thu thập một công thức cho xác suất để $X_n > X_{n+1} > X_{n+2}$, thông qua các tổng Dedekind suy rộng.

## BÀI TẬP — Bộ thứ hai (EXERCISES — Second Set)

Trong nhiều trường hợp, các phép tính chính xác với các số nguyên là khá khó thực hiện, nhưng chúng ta có thể thử nghiên cứu các xác suất nảy sinh khi lấy trung bình trên tất cả các giá trị thực của $x$ thay vì giới hạn phép tính ở các giá trị nguyên. Mặc dù những kết quả này chỉ là xấp xỉ, chúng vẫn làm sáng tỏ phần nào chủ đề này.

Sẽ rất thuận tiện nếu làm việc với các số $U_n$ giữa không và một; đối với các dãy đồng dư tuyến tính, $U_n = X_n/m$, và ta có $U_{n+1} = \{a U_n + \theta\}$, trong đó $\theta = c/m$ và $\{x\}$ ký hiệu $x \bmod 1$. Ví dụ, công thức cho tương quan nối tiếp lúc này trở thành
$$C = \left(\int_0^1 x\{ax + \theta\}\,dx - \left(\int_0^1 x\,dx\right)^2\right) \bigg/ \left(\int_0^1 x^2\,dx - \left(\int_0^1 x\,dx\right)^2\right).$$

► **21.** [*HM23*] (R. R. Coveyou.) Giá trị của $C$ trong công thức vừa cho là bao nhiêu?

► **22.** [*M22*] Cho $a$ là một số nguyên, và cho $0 \le \theta < 1$. Nếu $x$ là một số thực giữa $0$ và $1$, và nếu $s(x) = \{ax + \theta\}$, xác suất để $s(x) < x$ là bao nhiêu? (Đây là tương tự “số thực” của Định lý P.)

**23.** [*28*] Bài tập trước cho biết xác suất để $U_{n+1} < U_n$. Xác suất để $U_{n+2} < U_{n+1} < U_n$ là bao nhiêu, giả sử rằng $U_n$ là một số thực ngẫu nhiên giữa không và một?

**24.** [*M29*] Dưới các giả định của bài toán trước, ngoại trừ việc lấy $\theta = 0$, hãy chứng minh rằng $U_n > U_{n+1} > \cdots > U_{n+t-1}$ xảy ra với xác suất
$$\frac{1}{t!}\left(1 + \frac{1}{a}\right)\ldots\left(1 + \frac{t - 2}{a}\right).$$
Độ dài trung bình của một mạch giảm bắt đầu tại $U_n$ là bao nhiêu, giả sử rằng $U_n$ được chọn ngẫu nhiên giữa không và một?

► **25.** [*M25*] Cho $\alpha, \beta, \alpha', \beta'$ là các số thực với $0 \le \alpha < \beta \le 1$, $0 \le \alpha' < \beta' \le 1$. Dưới các giả định của bài tập 22, xác suất để $\alpha \le x < \beta$ và $\alpha' \le s(x) < \beta'$ là bao nhiêu? (Đây là tương tự “số thực” của bài tập 19.)

**26.** [*M21*] Xét một bộ sinh “Fibonacci”, trong đó $U_{n+1} = \{U_n + U_{n-1}\}$. Giả sử rằng $U_1$ và $U_2$ được chọn ngẫu nhiên một cách độc lập giữa $0$ và $1$, hãy tìm xác suất để $U_1 < U_2 < U_3$, $U_1 < U_3 < U_2$, $U_2 < U_1 < U_3$, v.v. [*Gợi ý:* Chia hình vuông đơn vị $\{(x, y) \mid 0 \le x, y < 1\}$ thành sáu phần, tùy thuộc vào thứ tự tương đối của $x$, $y$, và $\{x + y\}$, rồi xác định diện tích của từng phần.]

**27.** [*M32*] Trong bộ sinh Fibonacci của bài tập trước, giả sử $U_0$ và $U_1$ được chọn độc lập trong hình vuông đơn vị ngoại trừ điều kiện $U_0 > U_1$. Hãy xác định xác suất để $U_1$ là điểm bắt đầu của một mạch tăng có độ dài $k$, sao cho $U_0 > U_1 < \cdots < U_k > U_{k+1}$. So sánh kết quả này với các xác suất tương ứng cho một dãy ngẫu nhiên.

**28.** [*M35*] Theo phương trình 3.2.1.3–(5), một bộ sinh đồng dư tuyến tính có tiềm lực $2$ thỏa mãn điều kiện $X_{n-1} - 2X_n + X_{n+1} \equiv (a - 1)c$ (modulo $m$). Hãy xét một bộ sinh

<!-- [Vol. 2 | Book Page 93 | PDF Page 105] -->

trừu tượng hóa tình huống này: Đặt $U_{n+1} = \{\alpha + 2U_n - U_{n-1}\}$. Giống như trong bài tập 26, hãy chia hình vuông đơn vị thành các phần chỉ ra thứ tự tương đối của $U_1$, $U_2$, và $U_3$ cho mỗi cặp $(U_1, U_2)$. Có tồn tại bất kỳ giá trị nào của $\alpha$ mà tại đó cả sáu thứ tự khả dĩ đều đạt được với xác suất $\frac{1}{6}$, giả sử rằng $U_1$ và $U_2$ được chọn ngẫu nhiên trong hình vuông đơn vị hay không?
