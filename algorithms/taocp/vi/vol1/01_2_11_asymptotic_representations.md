<!-- [Vol. 1 | Book Page 107 | PDF Page 123] -->

### \*1.2.11. Biểu diễn tiệm cận

Ta thường muốn biết giá trị xấp xỉ của một đại lượng, thay vì giá trị chính xác, để so sánh nó với một đại lượng khác. Chẳng hạn, xấp xỉ Stirling cho $n!$ là một biểu diễn hữu ích thuộc loại này khi $n$ lớn, và ta cũng đã sử dụng thực tế rằng $H_n \approx \ln n + \gamma$. Việc suy ra các *công thức tiệm cận* như vậy nhìn chung đòi hỏi toán học cao cấp, mặc dù trong các tiểu mục tiếp theo ta sẽ không dùng gì hơn ngoài giải tích sơ cấp để thu được các kết quả cần thiết.

---

#### \*1.2.11.1. Ký hiệu $O$.

Paul Bachmann đã giới thiệu một ký hiệu rất thuận tiện cho các phép xấp xỉ trong cuốn sách *Analytische Zahlentheorie* (1894) của ông. Đó là ký hiệu $O$, cho phép ta thay dấu "$\approx$" bằng dấu "$=$" và định lượng mức độ chính xác; ví dụ,

$$H_n = \ln n + \gamma + O\left(\frac{1}{n}\right). \tag{1}$$

(Đọc là, "$H$ dưới $n$ bằng lôgarit tự nhiên của $n$ cộng hằng số Euler [đọc là Oiler] cộng O-lớn của một phần $n$.")

Tổng quát, ký hiệu $O\bigl(f(n)\bigr)$ có thể được dùng bất cứ khi nào $f(n)$ là một hàm của số nguyên dương $n$; nó đại diện cho một *đại lượng không được biết một cách tường minh*, ngoại trừ việc độ lớn của nó không quá lớn. Mỗi lần xuất hiện của $O\bigl(f(n)\bigr)$ có nghĩa chính xác như sau: Tồn tại các hằng số dương $M$ và $n_0$ sao cho số $x_n$ được biểu diễn bởi $O\bigl(f(n)\bigr)$ thỏa mãn điều kiện $|x_n| \le M|f(n)|$, với mọi số nguyên $n \ge n_0$. Ta không nói các hằng số $M$ và $n_0$ *là gì*, và thực ra những hằng số đó thường khác nhau ở mỗi lần xuất hiện của $O$.

Ví dụ, Công thức $(1)$ có nghĩa là $|H_n - \ln n - \gamma| \le M/n$ khi $n \ge n_0$. Mặc dù các hằng số $M$ và $n_0$ không được nêu rõ, ta có thể chắc chắn rằng đại lượng $O(1/n)$ sẽ nhỏ tùy ý nếu $n$ đủ lớn.

Hãy xét thêm một vài ví dụ nữa. Ta biết rằng

$$1^2 + 2^2 + \dots + n^2 = \frac{1}{3}n\left(n + \frac{1}{2}\right)(n + 1) = \frac{1}{3}n^3 + \frac{1}{2}n^2 + \frac{1}{6}n;$$

do đó suy ra rằng

$$\begin{aligned}
1^2 + 2^2 + \dots + n^2 &= O(n^4), \tag{2} \\
1^2 + 2^2 + \dots + n^2 &= O(n^3), \tag{3} \\
1^2 + 2^2 + \dots + n^2 &= \frac{1}{3}n^3 + O(n^2). \tag{4}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 108 | PDF Page 124] -->

Công thức $(2)$ khá thô, nhưng không sai; Công thức $(3)$ là một khẳng định mạnh hơn; và Công thức $(4)$ lại càng mạnh hơn nữa. Để chứng minh các đẳng thức này, ta sẽ chứng minh rằng *nếu $P(n) = a_0 + a_1 n + \dots + a_m n^m$ là một đa thức bất kỳ có bậc không quá $m$, thì $P(n) = O(n^m)$*. Điều này suy ra vì

$$\begin{aligned}
|P(n)| \le |a_0| + |a_1|n + \dots + |a_m|n^m &= \bigl(|a_0|/n^m + |a_1|/n^{m-1} + \dots + |a_m|\bigr)n^m \\
&\le \bigl(|a_0| + |a_1| + \dots + |a_m|\bigr)n^m,
\end{aligned}$$

khi $n \ge 1$. Vậy ta có thể chọn $M = |a_0| + |a_1| + \dots + |a_m|$ và $n_0 = 1$. Hoặc ta cũng có thể chọn, chẳng hạn, $M = |a_0|/2^m + |a_1|/2^{m-1} + \dots + |a_m|$ và $n_0 = 2$.

Ký hiệu $O$ giúp ích rất lớn trong các tính toán xấp xỉ, vì nó mô tả ngắn gọn một khái niệm thường gặp và lược bỏ những thông tin chi tiết thường không liên quan. Hơn nữa, nó có thể được biến đổi đại số theo những cách quen thuộc, mặc dù cần phải ghi nhớ một số khác biệt quan trọng. Lưu ý quan trọng nhất là ý tưởng về *các đẳng thức một chiều*: Ta viết $\frac{1}{2}n^2 + n = O(n^2)$, nhưng ta *không bao giờ* viết $O(n^2) = \frac{1}{2}n^2 + n$. (Bởi nếu không, vì $\frac{1}{4}n^2 = O(n^2)$, ta có thể đi đến hệ thức vô lý $\frac{1}{4}n^2 = \frac{1}{2}n^2 + n$.) Ta luôn dùng quy ước rằng *vế phải của một đẳng thức không cung cấp nhiều thông tin hơn vế trái*; vế phải là sự "làm thô hóa" của vế trái.

Quy ước này về việc sử dụng dấu "$=$" có thể được phát biểu chính xác hơn như sau: Các công thức có chứa ký hiệu $O\bigl(f(n)\bigr)$ có thể được xem như các tập hợp hàm theo $n$. Ký hiệu $O\bigl(f(n)\bigr)$ đại diện cho tập hợp tất cả các hàm $g$ trên tập số nguyên sao cho tồn tại các hằng số $M$ và $n_0$ thỏa mãn $|g(n)| \le M|f(n)|$ với mọi số nguyên $n \ge n_0$. Nếu $S$ và $T$ là các tập hợp hàm, thì $S + T$ ký hiệu tập hợp $\{g + h \mid g \in S \text{ và } h \in T\}$; ta định nghĩa $S + c$, $S - T$, $S \cdot T$, $\log S$, v.v. theo cách tương tự. Nếu $\alpha(n)$ và $\beta(n)$ là các công thức có chứa ký hiệu $O$, thì cách viết $\alpha(n) = \beta(n)$ có nghĩa là tập hợp các hàm được biểu thị bởi $\alpha(n)$ *nằm trong* (là tập con của) tập hợp được biểu thị bởi $\beta(n)$.

Do đó ta có thể thực hiện hầu hết các phép toán mà ta vẫn quen làm với dấu "$=$": Nếu $\alpha(n) = \beta(n)$ và $\beta(n) = \gamma(n)$, thì $\alpha(n) = \gamma(n)$. Ngoài ra, nếu $\alpha(n) = \beta(n)$ và nếu $\delta(n)$ là công thức thu được từ việc thay thế $\beta(n)$ cho một lần xuất hiện nào đó của $\alpha(n)$ trong công thức $\gamma(n)$, thì $\gamma(n) = \delta(n)$. Hai mệnh đề này hàm ý, chẳng hạn, rằng nếu $g(x_1, x_2, \dots, x_m)$ là một hàm thực bất kỳ, và nếu $\alpha_k(n) = \beta_k(n)$ với $1 \le k \le m$, thì $g\bigl(\alpha_1(n), \alpha_2(n), \dots, \alpha_m(n)\bigr) = g\bigl(\beta_1(n), \beta_2(n), \dots, \beta_m(n)\bigr)$.

Dưới đây là một số phép toán đơn giản mà ta có thể thực hiện với ký hiệu $O$:

$$\begin{aligned}
f(n) &= O\bigl(f(n)\bigr), \tag{5} \\
c \cdot O\bigl(f(n)\bigr) &= O\bigl(f(n)\bigr), \qquad\text{nếu } c \text{ là một hằng số,} \tag{6} \\
O\bigl(f(n)\bigr) + O\bigl(f(n)\bigr) &= O\bigl(f(n)\bigr), \tag{7} \\
O\bigl(O\bigl(f(n)\bigr)\bigr) &= O\bigl(f(n)\bigr), \tag{8} \\
O\bigl(f(n)\bigr)O\bigl(g(n)\bigr) &= O\bigl(f(n)g(n)\bigr), \tag{9} \\
O\bigl(f(n)g(n)\bigr) &= f(n)O\bigl(g(n)\bigr). \tag{10}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 109 | PDF Page 125] -->

Ký hiệu $O$ cũng thường xuyên được sử dụng với các hàm của biến phức $z$, trong lân cận của $z = 0$. Ta viết $O\bigl(f(z)\bigr)$ để chỉ bất kỳ đại lượng $g(z)$ nào sao cho $|g(z)| \le M|f(z)|$ mỗi khi $|z| < r$. (Như trước, $M$ và $r$ là các hằng số không được chỉ rõ, mặc dù ta có thể chỉ rõ chúng nếu muốn.) Ngữ cảnh của ký hiệu $O$ luôn phải xác định rõ biến số đang xét và miền giá trị của biến số đó. Khi biến số được gọi là $n$, ta ngầm hiểu rằng $O\bigl(f(n)\bigr)$ nói đến các hàm của số nguyên lớn $n$; khi biến số được gọi là $z$, ta ngầm hiểu rằng $O\bigl(f(z)\bigr)$ nói đến các hàm của số phức nhỏ $z$.

Giả sử $g(z)$ là một hàm được cho bởi chuỗi lũy thừa vô hạn

$$g(z) = \sum_{k \ge 0} a_k z^k$$

hội tụ tại $z = z_0$. Khi đó tổng các giá trị tuyệt đối $\sum_{k \ge 0} |a_k z^k|$ cũng hội tụ mỗi khi $|z| < |z_0|$. Do đó, nếu $z_0 \ne 0$, ta luôn có thể viết

$$g(z) = a_0 + a_1 z + \dots + a_m z^m + O(z^{m+1}). \tag{11}$$

Bởi lẽ ta có $g(z) = a_0 + a_1 z + \dots + a_m z^m + z^{m+1}(a_{m+1} + a_{m+2}z + \dots)$; ta chỉ cần chứng minh rằng đại lượng trong ngoặc bị chặn khi $|z| \le r$, với một số dương $r$ nào đó, và dễ thấy rằng $|a_{m+1}| + |a_{m+2}|r + |a_{m+3}|r^2 + \dots$ là một cận trên mỗi khi $|z| \le r < |z_0|$.

Ví dụ, các hàm sinh được liệt kê trong Mục 1.2.9 cho ta nhiều công thức tiệm cận quan trọng đúng khi $z$ đủ nhỏ, bao gồm

$$\begin{aligned}
e^z &= 1 + z + \frac{1}{2!}z^2 + \dots + \frac{1}{m!}z^m + O(z^{m+1}), \tag{12} \\
\ln(1 + z) &= z - \frac{1}{2}z^2 + \dots + \frac{(-1)^{m+1}}{m}z^m + O(z^{m+1}), \tag{13} \\
(1 + z)^\alpha &= 1 + \alpha z + \binom{\alpha}{2}z^2 + \dots + \binom{\alpha}{m}z^m + O(z^{m+1}), \tag{14} \\
\frac{1}{1 - z}\ln\frac{1}{1 - z} &= z + H_2 z^2 + \dots + H_m z^m + O(z^{m+1}), \tag{15}
\end{aligned}$$

với mọi số nguyên không âm $m$. Điều quan trọng cần lưu ý là các hằng số ẩn $M$ và $r$ ngầm hiểu trong bất kỳ ký hiệu $O$ cụ thể nào đều có liên hệ với nhau. Chẳng hạn, hàm $e^z$ hiển nhiên là $O(1)$ khi $|z| \le r$, với mọi $r$ cố định, vì $|e^z| \le e^{|z|}$; nhưng không tồn tại hằng số $M$ nào sao cho $|e^z| \le M$ với mọi giá trị của $z$. Do đó ta cần dùng các cận $M$ ngày càng lớn hơn khi bán kính miền $r$ tăng lên.

Đôi khi một chuỗi tiệm cận vẫn đúng mặc dù nó không tương ứng với một chuỗi vô hạn hội tụ. Chẳng hạn, các công thức cơ bản biểu diễn lũy thừa giai thừa qua lũy thừa thông thường,

$$\begin{aligned}
n^{\overline{r}} &= \sum_{k=0}^m \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k} + O(n^{r-m-1}), \tag{16} \\
n^{\underline{r}} &= \sum_{k=0}^m (-1)^k \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k} + O(n^{r-m-1}), \tag{17}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 110 | PDF Page 126] -->

đều đúng secara tiệm cận với mọi số thực $r$ và mọi số nguyên cố định $m \ge 0$, thế nhưng tổng

$$\sum_{k=0}^\infty \left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] n^{1/2 - k}$$

lại phân kỳ với mọi $n$. (Xem bài tập 12.) Tất nhiên, khi $r$ là một số nguyên không âm, $n^{\overline{r}}$ và $n^{\underline{r}}$ đơn giản là các đa thức bậc $r$, và $(17)$ về bản chất giống với 1.2.6–$(44)$. Khi $r$ là một số nguyên âm và $|n| > |r|$, tổng vô hạn $\sum_{k=0}^\infty \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k}$ thực sự hội tụ về $n^{\overline{r}} = 1/(n - 1)^{\underline{-r}}$; tổng này cũng có thể được viết dưới dạng tự nhiên hơn là $\sum_{k=0}^\infty \left\{\begin{matrix} k - r \\ -r \end{matrix}\right\} n^{r-k}$, nhờ sử dụng Công thức 1.2.6–$(58)$.

Hãy đưa ra một ví dụ đơn giản cho các khái niệm mà ta đã giới thiệu từ đầu đến giờ. Xét đại lượng $\sqrt[n]{n}$; khi $n$ lớn dần, phép lấy căn bậc $n$ có xu hướng làm giảm giá trị, nhưng không dễ thấy ngay liệu $\sqrt[n]{n}$ giảm hay tăng. Hóa ra là $\sqrt[n]{n}$ giảm dần về $1$. Hãy xét đại lượng phức tạp hơn một chút là $n(\sqrt[n]{n} - 1)$. Bây giờ $(\sqrt[n]{n} - 1)$ nhỏ dần khi $n$ lớn lên; vậy điều gì xảy ra với $n(\sqrt[n]{n} - 1)$?

Bài toán này được giải quyết dễ dàng bằng cách áp dụng các công thức ở trên. Ta có

$$\sqrt[n]{n} = e^{\ln n / n} = 1 + (\ln n / n) + O\bigl((\ln n / n)^2\bigr), \tag{18}$$

bởi vì $\ln n / n \to 0$ khi $n \to \infty$; xem bài tập 8 và 11. Đẳng thức này chứng minh khẳng định trước đó của ta rằng $\sqrt[n]{n} \to 1$. Hơn nữa, nó cho ta biết rằng

$$n(\sqrt[n]{n} - 1) = n\bigl(\ln n / n + O\bigl((\ln n / n)^2\bigr)\bigr) = \ln n + O\bigl((\ln n)^2 / n\bigr). \tag{19}$$

Nói cách khác, $n(\sqrt[n]{n} - 1)$ xấp xỉ bằng $\ln n$; hiệu số giữa chúng là $O\bigl((\ln n)^2 / n\bigr)$, tiến về $0$ khi $n$ tiến ra vô cùng.

Người ta thường lạm dụng ký hiệu $O$ khi cho rằng nó đưa ra bậc tăng trưởng chính xác; họ dùng nó như thể nó chỉ định cả cận dưới lẫn cận trên. Ví dụ, một thuật toán sắp xếp $n$ số có thể bị gọi là kém hiệu quả "bởi vì thời gian chạy của nó là $O(n^2)$." Nhưng thời gian chạy $O(n^2)$ không nhất thiết hàm ý rằng thời gian chạy đó không đồng thời là $O(n)$. Có một ký hiệu khác, Omega Lớn ($\Omega$), dành cho các cận dưới: Mệnh đề

$$g(n) = \Omega\bigl(f(n)\bigr) \tag{20}$$

có nghĩa là tồn tại các hằng số dương $L$ và $n_0$ sao cho

$$|g(n)| \ge L|f(n)| \quad\text{với mọi } n \ge n_0.$$

Sử dụng ký hiệu này, ta có thể kết luận một cách chính xác rằng một thuật toán sắp xếp có thời gian chạy $\Omega(n^2)$ sẽ không hiệu quả bằng một thuật toán có thời gian chạy $O(n\log n)$, nếu $n$ đủ lớn. Tuy nhiên, nếu không biết các hệ số hằng ngầm định bởi $O$ và $\Omega$, ta không thể nói gì về việc $n$ phải lớn đến mức nào trước khi phương pháp $O(n\log n)$ bắt đầu chiến thắng.

Cuối cùng, nếu muốn phát biểu bậc tăng trưởng chính xác mà không cần chỉ rõ các hệ số hằng, ta có thể dùng ký hiệu Theta Lớn ($\Theta$):

$$g(n) = \Theta\bigl(f(n)\bigr) \qquad\Longleftrightarrow\qquad g(n) = O\bigl(f(n)\bigr) \text{ và } g(n) = \Omega\bigl(f(n)\bigr). \tag{21}$$

<!-- [Vol. 1 | Book Page 111 | PDF Page 127] -->

##### BÀI TẬP

**1.** $[HM01]$ $\lim_{n \to \infty} O(n^{-1/3})$ bằng bao nhiêu?

**► 2.** $[M10]$ Anh B. C. Dull đã thu được những kết quả đáng kinh ngạc nhờ sử dụng công thức "hiển nhiên" $O\bigl(f(n)\bigr) - O\bigl(f(n)\bigr) = 0$. Sai lầm của anh ta là gì, và vế phải của công thức đó lẽ ra phải là gì?

**3.** $[M15]$ Nhân $\bigl(\ln n + \gamma + O(1/n)\bigr)$ với $\bigl(n + O(\sqrt{n})\bigr)$, và biểu diễn kết quả của bạn bằng ký hiệu $O$.

**► 4.** $[M15]$ Hãy đưa ra khai triển tiệm cận của $n(\sqrt[n]{a} - 1)$, nếu $a > 0$, đến các số hạng cỡ $O(1/n^3)$.

**5.** $[M20]$ Chứng minh hoặc bác bỏ: $O\bigl(f(n) + g(n)\bigr) = f(n) + O\bigl(g(n)\bigr)$, nếu $f(n)$ và $g(n)$ đều dương với mọi $n$. (So sánh với $(10)$.)

**► 6.** $[M20]$ Lập luận sau đây có điểm gì sai? "Vì $n = O(n)$, và $2n = O(n)$, $\dots$, nên ta có

$$\sum_{k=1}^n kn = \sum_{k=1}^n O(n) = O(n^2).\text{"}$$

**7.** $[HM15]$ Chứng minh rằng nếu $m$ là một số nguyên bất kỳ, không tồn tại $M$ nào sao cho $e^x \le Mx^m$ với các giá trị $x$ lớn tùy ý.

**8.** $[HM20]$ Chứng minh rằng khi $n \to \infty$, $(\ln n)^m / n \to 0$.

**9.** $[HM20]$ Chỉ ra rằng $e^{O(z^m)} = 1 + O(z^m)$, với mọi $m \ge 0$ cố định.

**10.** $[HM22]$ Hãy đưa ra một khẳng định tương tự như trong bài tập 9 cho $\ln\bigl(1 + O(z^m)\bigr)$.

**► 11.** $[M11]$ Giải thích tại sao Công thức $(18)$ lại đúng.

**12.** $[HM25]$ Chứng minh rằng $\left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] n^{-k}$ không tiến về $0$ khi $k \to \infty$ với bất kỳ số nguyên $n$ nào, bằng cách sử dụng thực tế rằng $\left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] = \bigl(-\frac{1}{2}\bigr)^{\underline{k}} [z^k]\,\bigl(ze^z / (e^z - 1)\bigr)^{1/2}$.

**► 13.** $[M10]$ Chứng minh hoặc bác bỏ: $g(n) = \Omega\bigl(f(n)\bigr)$ khi và chỉ khi $f(n) = O\bigl(g(n)\bigr)$.

---

#### \*1.2.11.2. Công thức lấy tổng của Euler.

Một trong những cách hữu hiệu nhất để thu được các xấp xỉ tốt cho một tổng là phương pháp của Leonhard Euler. Phương pháp của ông xấp xỉ một tổng hữu hạn bằng một tích phân, và cung cấp cho ta phương tiện để đạt được các xấp xỉ ngày càng tốt hơn trong nhiều trường hợp. [*Commentarii Academiæ Scientiarum Petropolitanæ* **6** (1732), 68–97.]

![Hình 12. So sánh một tổng với một tích phân.](../../assets/vol1/fig_01_12_sum_and_integral.png)

Hình 12 minh họa sự so sánh giữa $\int_1^n f(x)\,dx$ và $\sum_{k=1}^{n-1} f(k)$, khi $n = 7$. Chiến lược của Euler dẫn đến một công thức hữu ích cho hiệu số giữa hai đại lượng này, với giả thiết rằng $f(x)$ là một hàm khả vi.

<!-- [Vol. 1 | Book Page 112 | PDF Page 128] -->

Để thuận tiện, ta sẽ sử dụng ký hiệu

$$\{x\} = x \bmod 1 = x - \lfloor x \rfloor. \tag{1}$$

Cách suy diễn của ta bắt đầu bằng đồng nhất thức sau:

$$\begin{aligned}
\int_k^{k+1} \left(\{x\} - \tfrac{1}{2}\right) f'(x)\,dx &= \left.\left(x - k - \tfrac{1}{2}\right) f(x)\right|_k^{k+1} - \int_k^{k+1} f(x)\,dx \\
&= \tfrac{1}{2}\bigl(f(k + 1) + f(k)\bigr) - \int_k^{k+1} f(x)\,dx.
\end{aligned} \tag{2}$$

(Điều này suy ra từ phép lấy tích phân từng phần.) Cộng hai vế của đẳng thức này theo $1 \le k < n$, ta tìm được

$$\int_1^n \left(\{x\} - \tfrac{1}{2}\right) f'(x)\,dx = \sum_{1 \le k < n} f(k) + \tfrac{1}{2}\bigl(f(n) - f(1)\bigr) - \int_1^n f(x)\,dx;$$

tức là,

$$\sum_{1 \le k < n} f(k) = \int_1^n f(x)\,dx - \tfrac{1}{2}\bigl(f(n) - f(1)\bigr) + \int_1^n B_1(\{x\}) f'(x)\,dx, \tag{3}$$

trong đó $B_1(x)$ là đa thức $x - \frac{1}{2}$. Đây chính là mối liên hệ mong muốn giữa tổng và tích phân.

Phép xấp xỉ có thể được đẩy xa hơn nếu ta tiếp tục lấy tích phân từng phần. Tuy nhiên, trước khi làm điều đó, ta sẽ thảo luận về *các số Bernoulli*, vốn là các hệ số trong chuỗi vô hạn sau đây:

$$\frac{z}{e^z - 1} = B_0 + B_1 z + \frac{B_2 z^2}{2!} + \dots = \sum_{k \ge 0} \frac{B_k z^k}{k!}. \tag{4}$$

Các hệ số của chuỗi này, vốn xuất hiện trong rất nhiều bài toán đa dạng, đã được Jacques Bernoulli giới thiệu trong tác phẩm *Ars Conjectandi* của ông, xuất bản sau khi ông qua đời vào năm 1713. Kỳ lạ thay, chúng cũng được khám phá vào khoảng cùng thời gian đó bởi Takakazu Seki ở Nhật Bản — và được xuất bản lần đầu vào năm 1712, ngay sau khi *ông* qua đời. [Xem *Takakazu Seki's Collected Works* (Osaka: 1974), 39–42.]

Ta có

$$B_0 = 1, \quad B_1 = -\tfrac{1}{2}, \quad B_2 = \tfrac{1}{6}, \quad B_3 = 0, \quad B_4 = -\tfrac{1}{30}; \tag{5}$$

các giá trị tiếp theo xuất hiện trong Phụ lục A. Vì

$$\frac{z}{e^z - 1} + \frac{z}{2} = \frac{z}{2}\frac{e^z + 1}{e^z - 1} = -\frac{z}{2}\frac{e^{-z} + 1}{e^{-z} - 1}$$

là một hàm chẵn, nên ta thấy rằng

$$B_3 = B_5 = B_7 = B_9 = \dots = 0. \tag{6}$$

<!-- [Vol. 1 | Book Page 113 | PDF Page 129] -->

Nếu nhân cả hai vế của phương trình định nghĩa $(4)$ với $e^z - 1$, rồi đồng nhất hệ số của các lũy thừa cùng bậc của $z$, ta thu được công thức

$$\sum_k \binom{n}{k} B_k = B_n + \delta_{n1}. \tag{7}$$

(Xem bài tập 1.) Bây giờ ta định nghĩa *đa thức Bernoulli*

$$B_m(x) = \sum_k \binom{m}{k} B_k x^{m-k}. \tag{8}$$

Nếu $m = 1$, thì $B_1(x) = B_0 x + B_1 = x - \frac{1}{2}$, tương ứng với đa thức được dùng ở trên trong Công thức $(3)$. Nếu $m > 1$, ta có $B_m(1) = B_m = B_m(0)$, theo $(7)$; nói cách khác, $B_m(\{x\})$ không có điểm gián đoạn nào tại các điểm nguyên $x$.

Sự liên quan của các đa thức Bernoulli và các số Bernoulli đối với bài toán của ta sẽ sớm trở nên rõ ràng. Lấy đạo hàm Công thức $(8)$, ta tìm được

$$\begin{aligned}
B'_m(x) &= \sum_k \binom{m}{k} (m - k) B_k x^{m-k-1} \\
&= m \sum_k \binom{m - 1}{k} B_k x^{m-1-k} \\
&= m B_{m-1}(x),
\end{aligned} \tag{9}$$

và do đó khi $m \ge 1$, ta có thể lấy tích phân từng phần như sau:

$$\begin{aligned}
\frac{1}{m!} \int_1^n B_m(\{x\}) f^{(m)}(x)\,dx &= \frac{1}{(m + 1)!}\bigl(B_{m+1}(1) f^{(m)}(n) - B_{m+1}(0) f^{(m)}(1)\bigr) \\
&\qquad - \frac{1}{(m + 1)!} \int_1^n B_{m+1}(\{x\}) f^{(m+1)}(x)\,dx.
\end{aligned}$$

Từ kết quả này ta có thể tiếp tục cải thiện phép xấp xỉ ở Công thức $(3)$, và thu được công thức tổng quát của Euler:

$$\begin{aligned}
\sum_{1 \le k < n} f(k) &= \int_1^n f(x)\,dx - \frac{1}{2}\bigl(f(n) - f(1)\bigr) + \frac{B_2}{2!}\bigl(f'(n) - f'(1)\bigr) + \dots \\
&\qquad + \frac{(-1)^m B_m}{m!}\bigl(f^{(m-1)}(n) - f^{(m-1)}(1)\bigr) + R_{mn} \\
&= \int_1^n f(x)\,dx + \sum_{k=1}^m \frac{B_k}{k!}\bigl(f^{(k-1)}(n) - f^{(k-1)}(1)\bigr) + R_{mn},
\end{aligned} \tag{10}$$

nhờ sử dụng $(6)$, trong đó

$$R_{mn} = \frac{(-1)^{m+1}}{m!} \int_1^n B_m(\{x\}) f^{(m)}(x)\,dx. \tag{11}$$

Phần dư $R_{mn}$ sẽ nhỏ khi $B_m(\{x\}) f^{(m)}(x) / m!$ rất nhỏ, và trên thực tế, người ta có thể chứng minh rằng

$$\left|\frac{B_m(\{x\})}{m!}\right| \le \frac{|B_m|}{m!} < \frac{4}{(2\pi)^m} \tag{12}$$

<!-- [Vol. 1 | Book Page 114 | PDF Page 130] -->

khi $m$ chẵn. [Xem *CMath*, §9.5.] Mặt khác, thông thường độ lớn của $f^{(m)}(x)$ lại tăng lên khi $m$ tăng, vì vậy sẽ có một giá trị $m$ "tốt nhất" mà tại đó $|R_{mn}|$ đạt giá trị nhỏ nhất khi $n$ cho trước.

Người ta biết rằng, khi $m$ chẵn, tồn tại một số $\theta$ sao cho

$$R_{mn} = \theta \frac{B_{m+2}}{(m + 2)!}\bigl(f^{(m+1)}(n) - f^{(m+1)}(1)\bigr), \qquad 0 < \theta < 1, \tag{13}$$

*miễn là* $f^{(m+2)}(x) f^{(m+4)}(x) > 0$ với $1 < x < n$. Vì vậy trong những hoàn cảnh này, phần dư có cùng dấu và có độ lớn nhỏ hơn số hạng đầu tiên bị lược bỏ. Một phiên bản đơn giản hơn của kết quả này được chứng minh trong bài tập 3.

Bây giờ ta hãy áp dụng công thức Euler vào một số ví dụ quan trọng. Trước hết, đặt $f(x) = 1/x$. Các đạo hàm là $f^{(m)} = (-1)^m m! / x^{m+1}$, nên theo Công thức $(10)$ ta có

$$H_{n-1} = \ln n + \sum_{k=1}^m \frac{B_k}{k} (-1)^{k-1}\left(\frac{1}{n^k} - 1\right) + R_{mn}. \tag{14}$$

Bây giờ ta tìm được

$$\gamma = \lim_{n \to \infty} (H_{n-1} - \ln n) = \sum_{k=1}^m \frac{B_k}{k} (-1)^k + \lim_{n \to \infty} R_{mn}. \tag{15}$$

Việc $\lim_{n \to \infty} R_{mn} = \pm \int_1^\infty B_m(\{x\})\,dx / x^{m+1}$ tồn tại chứng tỏ rằng hằng số $\gamma$ thực sự tồn tại. Do đó ta có thể kết hợp hai Công thức $(14)$ và $(15)$ lại với nhau để suy ra một xấp xỉ tổng quát cho các số điều hòa:

$$\begin{aligned}
H_{n-1} &= \ln n + \gamma + \sum_{k=1}^m \frac{(-1)^{k-1} B_k}{kn^k} + \int_n^\infty \frac{B_m(\{x\})\,dx}{x^{m+1}} \\
&= \ln n + \gamma + \sum_{k=1}^{m-1} \frac{(-1)^{k-1} B_k}{kn^k} + O\left(\frac{1}{n^m}\right).
\end{aligned}$$

Thay $m$ bởi $m + 1$ ta được

$$H_{n-1} = \ln n + \gamma + \sum_{k=1}^m \frac{(-1)^{k-1} B_k}{kn^k} + O\left(\frac{1}{n^{m+1}}\right). \tag{16}$$

Hơn nữa, theo Công thức $(13)$ ta thấy rằng sai số nhỏ hơn số hạng đầu tiên bị lược bỏ. Trong trường hợp riêng, ta có (cộng thêm $1/n$ vào cả hai vế)

$$H_n = \ln n + \gamma + \frac{1}{2n} - \frac{1}{12n^2} + \frac{1}{120n^4} - \epsilon, \qquad 0 < \epsilon < \frac{B_6}{6n^6} = \frac{1}{252n^6}.$$

Đây chính là Công thức 1.2.7–$(3)$. Các số Bernoulli $B_k$ với $k$ lớn tăng lên rất nhanh (xấp xỉ $(-1)^{1+k/2} 2\bigl(k! / (2\pi)^k\bigr)$ khi $k$ chẵn), nên Công thức $(16)$ không thể mở rộng thành một chuỗi vô hạn hội tụ với bất kỳ giá trị cố định nào của $n$.

<!-- [Vol. 1 | Book Page 115 | PDF Page 131] -->

Cùng kỹ thuật đó có thể được áp dụng để suy ra xấp xỉ Stirling. Lần này ta đặt $f(x) = \ln x$, và Công thức $(10)$ cho ta

$$\ln(n - 1)! = n\ln n - n + 1 - \tfrac{1}{2}\ln n + \sum_{1 < k \le m} \frac{B_k (-1)^k}{k(k - 1)}\left(\frac{1}{n^{k-1}} - 1\right) + R_{mn}. \tag{17}$$

Tiến hành tương tự như trên, ta thấy rằng giới hạn

$$\lim_{n \to \infty}\left(\ln n! - n\ln n + n - \tfrac{1}{2}\ln n\right) = 1 + \sum_{1 < k \le m} \frac{B_k (-1)^{k+1}}{k(k - 1)} + \lim_{n \to \infty} R_{mn}$$

tồn tại; tạm thời hãy gọi nó là $\sigma$ ("hằng số Stirling"). Ta thu được kết quả của Stirling

$$\ln n! = \left(n + \tfrac{1}{2}\right)\ln n - n + \sigma + \sum_{1 < k \le m} \frac{B_k (-1)^k}{k(k - 1)n^{k-1}} + O\left(\frac{1}{n^m}\right). \tag{18}$$

Cụ thể, cho $m = 5$; ta có

$$\ln n! = \left(n + \tfrac{1}{2}\right)\ln n - n + \sigma + \frac{1}{12n} - \frac{1}{360n^3} + O\left(\frac{1}{n^5}\right).$$

Bây giờ ta có thể lấy hàm mũ cả hai vế:

$$n! = e^\sigma \sqrt{n}\left(\frac{n}{e}\right)^n \exp\left(\frac{1}{12n} - \frac{1}{360n^3} + O\left(\frac{1}{n^5}\right)\right).$$

Sử dụng thực tế rằng $e^\sigma = \sqrt{2\pi}$ (xem bài tập 5), và khai triển hàm mũ, ta thu được kết quả cuối cùng:

$$n! = \sqrt{2\pi n}\left(\frac{n}{e}\right)^n \left(1 + \frac{1}{12n} + \frac{1}{288n^2} - \frac{139}{51840n^3} - \frac{571}{2488320n^4} + O\left(\frac{1}{n^5}\right)\right). \tag{19}$$

##### BÀI TẬP

**1.** $[M18]$ Chứng minh Công thức $(7)$.

**2.** $[HM20]$ Lưu ý rằng Công thức $(9)$ suy ra từ Công thức $(8)$ với *bất kỳ* dãy $B_n$ nào, chứ không chỉ với dãy được định nghĩa bởi Công thức $(4)$. Hãy giải thích tại sao dãy ở $(4)$ lại cần thiết cho tính đúng đắn của Công thức $(10)$.

**3.** $[HM20]$ Gọi $C_{mn} = \bigl((-1)^m B_m / m!\bigr)\bigl(f^{(m-1)}(n) - f^{(m-1)}(1)\bigr)$ là số hạng hiệu chỉnh thứ $m$ trong công thức lấy tổng của Euler. Giả sử rằng $f^{(m)}(x)$ giữ nguyên một dấu không đổi trên $1 \le x \le n$, hãy chứng minh rằng $|R_{mn}| \le |C_{mn}|$ khi $m = 2k > 0$; nói cách khác, hãy chỉ ra rằng phần dư có giá trị tuyệt đối không lớn hơn số hạng cuối cùng được tính.

**► 4.** $[HM20]$ (*Tổng các lũy thừa.*) Khi $f(x) = x^m$, các đạo hàm bậc cao của $f$ đều bằng $0$, nên công thức lấy tổng của Euler cho một giá trị *chính xác* cho tổng

$$S_m(n) = \sum_{0 \le k < n} k^m$$

theo các số Bernoulli. (Chính việc nghiên cứu $S_m(n)$ với $m = 1, 2, 3, \dots$ đã dẫn dắt Bernoulli và Seki khám phá ra những con số đó ngay từ đầu.) Hãy biểu diễn $S_m(n)$ theo *các đa thức* Bernoulli. Kiểm tra lại đáp án của bạn với $m = 0$, $1$, và $2$. (Lưu ý rằng tổng cần tìm được lấy theo $0 \le k < n$ thay vì $1 \le k < n$; công thức lấy tổng của Euler có thể được áp dụng bằng cách thay $1$ bởi $0$ ở khắp mọi nơi.)

<!-- [Vol. 1 | Book Page 116 | PDF Page 132] -->

**5.** $[HM30]$ Cho biết rằng

$$n! = \kappa\sqrt{n}\left(\frac{n}{e}\right)^n \left(1 + O\left(\frac{1}{n}\right)\right),$$

hãy chỉ ra rằng $\kappa = \sqrt{2\pi}$ bằng cách sử dụng tích Wallis (bài tập 1.2.5–18). [*Gợi ý:* Xét $\binom{2n}{n}$ với các giá trị lớn của $n$.]

**► 6.** $[HM30]$ Chỉ ra rằng xấp xỉ Stirling cũng đúng cho cả $n$ không nguyên:

$$\Gamma(x + 1) = \sqrt{2\pi x}\left(\frac{x}{e}\right)^x \left(1 + O\left(\frac{1}{x}\right)\right), \qquad x \ge a > 0.$$

[*Gợi ý:* Đặt $f(x) = \ln(x + c)$ trong công thức lấy tổng của Euler, và áp dụng định nghĩa của $\Gamma(x)$ đã cho trong Mục 1.2.5.]

**► 7.** $[HM32]$ Giá trị xấp xỉ của $1^1 2^2 3^3 \dots n^n$ là bao nhiêu?

**8.** $[M23]$ Tìm giá trị tiệm cận của $\ln(an^2 + bn)!$ với sai số tuyệt đối $O(n^{-2})$. Sử dụng nó để tính giá trị tiệm cận của $\binom{cn^2}{n} / c^n \binom{n^2}{n}$ với sai số tương đối $O(n^{-2})$, khi $c$ là một hằng số dương. Ở đây *sai số tuyệt đối* $\epsilon$ có nghĩa là $(\text{giá trị thực}) = (\text{xấp xỉ}) + \epsilon$; *sai số tương đối* $\epsilon$ có nghĩa là $(\text{giá trị thực}) = (\text{xấp xỉ})(1 + \epsilon)$.

**► 9.** $[M25]$ Tìm giá trị tiệm cận của $\binom{2n}{n}$ với sai số tương đối $O(n^{-3})$, theo hai cách: (a) thông qua xấp xỉ Stirling; (b) thông qua bài tập 1.2.6–47 và Công thức 1.2.11.1–$(16)$.

---

#### \*1.2.11.3. Một số tính toán tiệm cận.

Trong tiểu mục này ta sẽ khảo sát ba tổng đầy thú vị sau đây nhằm suy ra giá trị xấp xỉ của chúng:

$$\begin{aligned}
P(n) &= 1 + \frac{n - 1}{n} + \frac{n - 2}{n}\frac{n - 2}{n - 1} + \dots = \sum_{k=0}^n \frac{(n - k)^k (n - k)!}{n!}, \tag{1} \\
Q(n) &= 1 + \frac{n - 1}{n} + \frac{n - 1}{n}\frac{n - 2}{n} + \dots = \sum_{k=1}^n \frac{n!}{(n - k)!\,n^k}, \tag{2} \\
R(n) &= 1 + \frac{n}{n + 1} + \frac{n}{n + 1}\frac{n}{n + 2} + \dots = \sum_{k \ge 0} \frac{n!\,n^k}{(n + k)!}. \tag{3}
\end{aligned}$$

Các hàm này, vốn có vẻ ngoài tương tự nhưng bản chất lại khác nhau, xuất hiện trong một số thuật toán mà ta sẽ gặp sau này. Cả $P(n)$ và $Q(n)$ đều là các tổng hữu hạn, trong khi $R(n)$ là một tổng vô hạn. Có vẻ như khi $n$ lớn, cả ba tổng sẽ gần bằng nhau, mặc dù không dễ thấy ngay giá trị xấp xỉ của *bất kỳ* hàm nào trong số chúng sẽ là bao nhiêu. Hành trình đi tìm giá trị xấp xỉ của các hàm này sẽ dẫn ta đi qua một loạt kết quả phụ rất bổ ích. (Bạn có thể muốn tạm dừng đọc và tự mình thử nghiên cứu các hàm này trước khi đọc tiếp để xem chúng được giải quyết như thế nào ở đây.)

Trước tiên, ta nhận thấy một mối liên hệ quan trọng giữa $Q(n)$ và $R(n)$:

$$\begin{aligned}
Q(n) + R(n) &= \frac{n!}{n^n}\left(\left(1 + n + \dots + \frac{n^{n-1}}{(n - 1)!}\right) + \left(\frac{n^n}{n!} + \frac{n^{n+1}}{(n + 1)!} + \dots\right)\right) \\
&= \frac{n!\,e^n}{n^n}.
\end{aligned} \tag{4}$$

<!-- [Vol. 1 | Book Page 117 | PDF Page 133] -->

Công thức Stirling cho ta biết rằng $n!\,e^n / n^n$ xấp xỉ bằng $\sqrt{2\pi n}$, nên ta có thể đoán rằng $Q(n)$ và $R(n)$ mỗi hàm sẽ có giá trị đại khái bằng $\sqrt{\pi n / 2}$.

Để tiến xa hơn nữa, ta phải xét các tổng riêng của chuỗi cho $e^n$. Bằng cách sử dụng công thức Taylor với phần dư,

$$f(x) = f(0) + f'(0)x + \dots + \frac{f^{(n)}(0)x^n}{n!} + \int_0^x \frac{t^n}{n!} f^{(n+1)}(x - t)\,dt, \tag{5}$$

ta sớm được dẫn tới một hàm quan trọng được gọi là *hàm gamma không đầy đủ* (incomplete gamma function):

$$\gamma(a, x) = \int_0^x e^{-t} t^{a-1}\,dt. \tag{6}$$

Ta sẽ giả sử rằng $a > 0$. Theo bài tập 1.2.5–20, ta có $\gamma(a, \infty) = \Gamma(a)$; điều này giải thích cho tên gọi "hàm gamma không đầy đủ." Nó có hai khai triển chuỗi hữu ích theo lũy thừa của $x$ (xem bài tập 2 và 3):

$$\begin{aligned}
\gamma(a, x) &= \frac{x^a}{a} - \frac{x^{a+1}}{a + 1} + \frac{x^{a+2}}{2!\,(a + 2)} - \dots &&= \sum_{k \ge 0} \frac{(-1)^k x^{k+a}}{k!\,(k + a)}, \tag{7} \\
e^x \gamma(a, x) &= \frac{x^a}{a} + \frac{x^{a+1}}{a(a + 1)} + \frac{x^{a+2}}{a(a + 1)(a + 2)} + \dots &&= \sum_{k \ge 0} \frac{x^{k+a}}{a(a + 1)\dots(a + k)}. \tag{8}
\end{aligned}$$

Từ công thức thứ hai, ta thấy mối liên hệ với $R(n)$:

$$R(n) = \frac{n!\,e^n}{n^n}\left(\frac{\gamma(n, n)}{(n - 1)!}\right). \tag{9}$$

Đẳng thức này cố tình được viết dưới dạng phức tạp hơn mức cần thiết, bởi vì $\gamma(n, n)$ là một phần của $\gamma(n, \infty) = \Gamma(n) = (n - 1)!$, còn $n!\,e^n / n^n$ là đại lượng trong $(4)$.

Bài toán quy về việc tìm các ước lượng tốt cho $\gamma(n, n) / (n - 1)!$. Bây giờ ta sẽ xác định giá trị xấp xỉ của $\gamma(x + 1, x + y) / \Gamma(x + 1)$, khi $y$ cố định và $x$ lớn. Các phương pháp được sử dụng ở đây quan trọng hơn bản thân kết quả, vì vậy độc giả nên nghiên cứu kỹ lưỡng cách suy diễn dưới đây.

Theo định nghĩa, ta có

$$\begin{aligned}
\frac{\gamma(x + 1, x + y)}{\Gamma(x + 1)} &= \frac{1}{\Gamma(x + 1)} \int_0^{x+y} e^{-t} t^x\,dt \\
&= 1 - \frac{1}{\Gamma(x + 1)} \int_x^\infty e^{-t} t^x\,dt + \frac{1}{\Gamma(x + 1)} \int_x^{x+y} e^{-t} t^x\,dt.
\end{aligned} \tag{10}$$

Hãy đặt

$$\begin{aligned}
I_1 &= \int_x^\infty e^{-t} t^x\,dt, \\
I_2 &= \int_x^{x+y} e^{-t} t^x\,dt,
\end{aligned}$$

và lần lượt xét từng tích phân một.

<!-- [Vol. 1 | Book Page 118 | PDF Page 134] -->

*Ước lượng $I_1$:* Ta chuyển $I_1$ thành một tích phân từ $0$ đến vô cùng bằng phép đổi biến $t = x(1 + u)$; tiếp theo ta lại đổi biến $v = u - \ln(1 + u)$, $dv = \bigl(1 - 1/(1 + u)\bigr)\,du$, phép đổi biến này hợp lệ vì $v$ là một hàm đơn điệu theo $u$:

$$I_1 = e^{-x} x^x \int_0^\infty x e^{-xu} (1 + u)^x\,du = e^{-x} x^x \int_0^\infty x e^{-xv} \left(1 + \frac{1}{u}\right) dv. \tag{11}$$

Trong tích phân cuối cùng, ta sẽ thay $1 + 1/u$ bằng một chuỗi lũy thừa theo $v$. Ta có

$$v = \tfrac{1}{2}u^2 - \tfrac{1}{3}u^3 + \tfrac{1}{4}u^4 - \tfrac{1}{5}u^5 + \dots = (u^2/2)\bigl(1 - \tfrac{2}{3}u + \tfrac{1}{2}u^2 - \tfrac{2}{5}u^3 + \dots\bigr).$$

Đặt $w = \sqrt{2v}$, do đó ta có

$$w = u\bigl(1 - \tfrac{2}{3}u + \tfrac{1}{2}u^2 - \tfrac{2}{5}u^3 + \dots\bigr)^{1/2} = u - \tfrac{1}{3}u^2 + \tfrac{7}{36}u^3 - \tfrac{73}{540}u^4 + \tfrac{1331}{12960}u^5 + O(u^6).$$

(Khai triển này có thể thu được bằng định lý nhị thức; các phương pháp hiệu quả để thực hiện những phép biến đổi như vậy, cũng như để thực hiện các thao tác chuỗi lũy thừa khác cần dùng dưới đây, sẽ được xét trong Mục 4.7.) Bây giờ ta có thể giải tìm $u$ dưới dạng một chuỗi lũy thừa theo $w$:

$$\begin{aligned}
u &= w + \frac{1}{3}w^2 + \frac{1}{36}w^3 - \frac{1}{270}w^4 + \frac{1}{4320}w^5 + O(w^6); \\
1 + \frac{1}{u} &= 1 + \frac{1}{w} - \frac{1}{3} + \frac{1}{12}w - \frac{2}{135}w^2 + \frac{1}{864}w^3 + O(w^4) \\
&= \frac{1}{\sqrt{2}}v^{-1/2} + \frac{2}{3} + \frac{\sqrt{2}}{12}v^{1/2} - \frac{4}{135}v + \frac{\sqrt{2}}{432}v^{3/2} + O(v^2).
\end{aligned} \tag{12}$$

Trong tất cả các công thức này, ký hiệu $O$ nói đến các giá trị nhỏ của đối số, tức là $|u| \le r$, $|v| \le r$, $|w| \le r$ với $r$ dương đủ nhỏ. Như vậy đã đủ tốt chưa? Phép thay thế $1 + 1/u$ theo $v$ trong Công thức $(11)$ lẽ ra phải đúng với $0 \le v < \infty$, chứ không chỉ với $|v| \le r$. May mắn thay, hóa ra giá trị của tích phân từ $0$ đến $\infty$ phụ thuộc gần như hoàn toàn vào các giá trị của hàm dưới dấu tích phân ở gần điểm $0$. Thực vậy, ta có (xem bài tập 4)

$$\int_r^\infty x e^{-xv} \left(1 + \frac{1}{u}\right) dv = O(e^{-rx}) \tag{13}$$

với mọi $r > 0$ cố định và với $x$ lớn. Ta đang quan tâm đến một phép xấp xỉ đến các số hạng cỡ $O(x^{-m})$, và vì $O\bigl((1/e^r)^x\bigr)$ nhỏ hơn rất nhiều so với $O(x^{-m})$ với mọi $r$ và $m$ dương, nên ta chỉ cần lấy tích phân từ $0$ đến $r$, với $r$ dương cố định bất kỳ. Do đó ta chọn $r$ đủ nhỏ sao cho mọi phép biến đổi chuỗi lũy thừa thực hiện ở trên đều hợp lệ (xem các Công thức 1.2.11.1–$(11)$ và 1.2.11.3–$(13)$).

Bây giờ

$$\int_0^\infty x e^{-xv} v^\alpha\,dv = \frac{1}{x^\alpha} \int_0^\infty e^{-q} q^\alpha\,dq = \frac{1}{x^\alpha} \Gamma(\alpha + 1), \qquad\text{nếu } \alpha > -1; \tag{14}$$

nên bằng cách thay chuỗi $(12)$ vào tích phân $(11)$, cuối cùng ta có

$$I_1 = e^{-x} x^x \left(\sqrt{\frac{\pi}{2}}x^{1/2} + \frac{2}{3} + \frac{\sqrt{2\pi}}{24}x^{-1/2} - \frac{4}{135}x^{-1} + \frac{\sqrt{2\pi}}{576}x^{-3/2} + O(x^{-2})\right). \tag{15}$$

<!-- [Vol. 1 | Book Page 119 | PDF Page 135] -->

*Ước lượng $I_2$:* Trong tích phân $I_2$, ta đổi biến $t = u + x$ và thu được

$$I_2 = e^{-x} x^x \int_0^y e^{-u} \left(1 + \frac{u}{x}\right)^x du. \tag{16}$$

Bây giờ

$$\begin{aligned}
e^{-u}\left(1 + \frac{u}{x}\right)^x = \exp\left(-u + x\ln\left(1 + \frac{u}{x}\right)\right) &= \exp\left(\frac{-u^2}{2x} + \frac{u^3}{3x^2} + O(x^{-3})\right) \\
&= 1 - \frac{u^2}{2x} + \frac{u^4}{8x^2} + \frac{u^3}{3x^2} + O(x^{-3})
\end{aligned}$$

với $0 \le u \le y$ và $x$ lớn. Do đó ta tìm được

$$I_2 = e^{-x} x^x \left(y - \frac{y^3}{6}x^{-1} + \left(\frac{y^4}{12} + \frac{y^5}{40}\right)x^{-2} + O(x^{-3})\right). \tag{17}$$

Cuối cùng, ta phân tích hệ số $e^{-x} x^x / \Gamma(x + 1)$ xuất hiện khi nhân các Công thức $(15)$ và $(17)$ với thừa số $1 / \Gamma(x + 1)$ trong $(10)$. Theo xấp xỉ Stirling, vốn áp dụng được cho hàm gamma theo bài tập 1.2.11.2–6, ta có

$$\begin{aligned}
\frac{e^{-x} x^x}{\Gamma(x + 1)} &= \frac{e^{-1/12x + O(x^{-3})}}{\sqrt{2\pi x}} \\
&= \frac{1}{\sqrt{2\pi}}x^{-1/2} - \frac{1}{12\sqrt{2\pi}}x^{-3/2} + \frac{1}{288\sqrt{2\pi}}x^{-5/2} + O(x^{-7/2}).
\end{aligned} \tag{18}$$

Và bây giờ là bước tổng kết lớn: Các Công thức $(10)$, $(15)$, $(17)$, và $(18)$ cho ta

**Định lý A.** *Với các giá trị lớn của $x$, và $y$ cố định,*

$$\begin{aligned}
\frac{\gamma(x + 1, x + y)}{\Gamma(x + 1)} &= \frac{1}{2} + \left(\frac{y - 2/3}{\sqrt{2\pi}}\right)x^{-1/2} + \frac{1}{\sqrt{2\pi}}\left(\frac{23}{270} - \frac{y}{12} - \frac{y^3}{6}\right)x^{-3/2} \\
&\qquad + O(x^{-5/2}). \quad \blacksquare
\end{aligned} \tag{19}$$

Phương pháp ta vừa sử dụng chỉ ra cách mở rộng xấp xỉ này tới các lũy thừa cao hơn nữa của $x$ xa đến bất cứ mức nào ta muốn.

Định lý A có thể được dùng để thu được các giá trị xấp xỉ của $R(n)$ và $Q(n)$, bằng cách sử dụng các Công thức $(4)$ và $(9)$, nhưng ta sẽ hoãn phép tính đó lại sau. Bây giờ ta hãy chuyển sang $P(n)$, hàm mà có vẻ đòi hỏi những phương pháp hơi khác một chút. Ta có

$$P(n) = \sum_{k=0}^n \frac{k^{n-k} k!}{n!} = \frac{\sqrt{2\pi}}{n!} \sum_{k=0}^n k^{n+1/2} e^{-k} \left(1 + \frac{1}{12k} + O(k^{-2})\right). \tag{20}$$

Như vậy, để tìm giá trị của $P(n)$, ta phải nghiên cứu các tổng có dạng

$$\sum_{k=0}^n k^{n+1/2} e^{-k}.$$

<!-- [Vol. 1 | Book Page 120 | PDF Page 136] -->

Đặt $f(x) = x^{n+1/2} e^{-x}$ và áp dụng công thức lấy tổng của Euler:

$$\sum_{k=0}^n k^{n+1/2} e^{-k} = \int_0^n x^{n+1/2} e^{-x}\,dx + \tfrac{1}{2}n^{n+1/2} e^{-n} + \tfrac{1}{24}n^{n-1/2} e^{-n} - R. \tag{21}$$

Một phân tích thô cho phần dư (xem bài tập 5) chỉ ra rằng $R = O(n^n e^{-n})$; và vì tích phân trên là một hàm gamma không đầy đủ, ta có

$$\sum_{k=0}^n k^{n+1/2} e^{-k} = \gamma\left(n + \tfrac{3}{2}, n\right) + \tfrac{1}{2}n^{n+1/2} e^{-n} + O(n^n e^{-n}). \tag{22}$$

Công thức $(20)$ của ta cũng đòi hỏi một ước lượng cho tổng

$$\sum_{k=0}^n k^{n-1/2} e^{-k} = \sum_{0 \le k \le n-1} k^{(n-1)+1/2} e^{-k} + n^{n-1/2} e^{-n},$$

và tổng này cũng có thể thu được nhờ Công thức $(22)$.

Bây giờ ta đã có trong tay đủ các công thức để xác định giá trị xấp xỉ của $P(n)$, $Q(n)$, và $R(n)$, và công việc chỉ còn là thay thế, nhân vào, v.v. Trong quá trình này ta sẽ có dịp sử dụng khai triển

$$(n + \alpha)^{n+\beta} = n^{n+\beta} e^\alpha \left(1 + \alpha\left(\beta - \frac{\alpha}{2}\right)\frac{1}{n} + O(n^{-2})\right), \tag{23}$$

được chứng minh trong bài tập 6. Phương pháp của $(21)$ chỉ mang lại hai số hạng đầu tiên trong chuỗi tiệm cận của $P(n)$; các số hạng tiếp theo có thể thu được bằng cách sử dụng kỹ thuật bổ ích được mô tả trong bài tập 14.

Kết quả của tất cả các tính toán này cho ta những công thức tiệm cận mong muốn:

$$\begin{aligned}
P(n) &= \sqrt{\frac{\pi n}{2}} - \frac{2}{3} + \frac{11}{24}\sqrt{\frac{\pi}{2n}} + \frac{4}{135n} - \frac{71}{1152}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}), \tag{24} \\
Q(n) &= \sqrt{\frac{\pi n}{2}} - \frac{1}{3} + \frac{1}{12}\sqrt{\frac{\pi}{2n}} - \frac{4}{135n} + \frac{1}{288}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}), \tag{25} \\
R(n) &= \sqrt{\frac{\pi n}{2}} + \frac{1}{3} + \frac{1}{12}\sqrt{\frac{\pi}{2n}} + \frac{4}{135n} + \frac{1}{288}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}). \tag{26}
\end{aligned}$$

Các hàm được nghiên cứu ở đây mới chỉ nhận được sự quan tâm sơ lược trong các tài liệu đã xuất bản. Số hạng đầu tiên $\sqrt{\pi n / 2}$ trong khai triển của $P(n)$ đã được đưa ra bởi H. B. Demuth [Luận án Tiến sĩ (Đại học Stanford, tháng 10 năm 1956), 67–68]. Sử dụng kết quả này, một bảng giá trị của $P(n)$ với $n \le 2000$, cùng một chiếc thước tính lôga tốt, vào năm 1963 tác giả đã tiến hành suy ra ước lượng thực nghiệm $P(n) \approx \sqrt{\pi n / 2} - 0.6667 + 0.575/\sqrt{n}$. Rất tự nhiên khi phỏng đoán rằng $0.6667$ thực chất là xấp xỉ của $2/3$, và rằng $0.575$ biết đâu sẽ hóa ra là xấp xỉ của $\gamma = 0.57721\dots$ (tại sao lại không lạc quan chứ?). Sau đó, khi mục này đang được viết, khai triển đúng của $P(n)$ đã được xây dựng, và phỏng đoán $2/3$ đã được xác nhận; còn đối với hệ số kia $0.575$, ta không có $\gamma$ mà là $\frac{11}{24}\sqrt{\pi/2} \approx 0.5744$. Điều này xác nhận một cách đẹp đẽ cả lý thuyết lẫn các ước lượng thực nghiệm.

<!-- [Vol. 1 | Book Page 121 | PDF Page 137] -->

Các công thức tương đương với giá trị tiệm cận của $Q(n)$ và $R(n)$ lần đầu tiên được xác định bởi nhà toán học tự học lỗi lạc người Ấn Độ S. Ramanujan, người đã đặt ra bài toán ước lượng $n!\,e^n / 2n^n - Q(n)$ trong *J. Indian Math. Soc.* **3** (1911), 128; **4** (1912), 151–152. Trong lời giải cho bài toán đó, ông đã đưa ra chuỗi tiệm cận $\frac{1}{3} + \frac{4}{135}n^{-1} - \frac{8}{2835}n^{-2} - \frac{1}{8505}n^{-3} + \dots$, tiến xa hơn đáng kể so với Công thức $(25)$. Cách suy diễn của ông thanh lịch hơn đôi chút so với phương pháp mô tả ở trên; để ước lượng $I_1$, ông đổi biến $t = x + u\sqrt{2x}$, và biểu diễn hàm dưới dấu tích phân thành tổng của các số hạng có dạng $c_{jk} \int_0^\infty \exp(-u^2) u^j x^{-k/2}\,du$. Tích phân $I_2$ có thể tránh được hoàn toàn, vì $a\gamma(a, x) = x^a e^{-x} + \gamma(a + 1, x)$ khi $a > 0$; xem $(8)$. Một cách tiếp cận thậm chí còn đơn giản hơn nữa cho tính chất tiệm cận của $Q(n)$, có lẽ là đơn giản nhất có thể, xuất hiện trong bài tập 20. Cách suy diễn mà ta đã sử dụng, vốn rất bổ ích bất chấp những phức tạp không cần thiết của nó, là của R. Furch [*Zeitschrift für Physik* **112** (1939), 92–95], người chủ yếu quan tâm đến giá trị của $y$ làm cho $\gamma(x + 1, x + y) = \Gamma(x + 1)/2$. Các tính chất tiệm cận của hàm gamma không đầy đủ sau đó đã được mở rộng sang đối số phức bởi F. G. Tricomi [*Math. Zeitschrift* **53** (1950), 136–148]. Xem thêm N. M. Temme, *Math. Comp.* **29** (1975), 1109–1114; *SIAM J. Math. Anal.* **10** (1979), 757–766. H. W. Gould đã liệt kê các tài liệu tham khảo tới một số nghiên cứu khác về $Q(n)$ trong *AMM* **75** (1968), 1019–1021.

Các suy diễn của ta cho chuỗi tiệm cận của $P(n)$, $Q(n)$, và $R(n)$ chỉ sử dụng những kỹ thuật đơn giản của giải tích sơ cấp; hãy lưu ý rằng ta đã dùng các phương pháp khác nhau cho mỗi hàm! Thực ra ta có thể giải cả ba bài toán bằng cách sử dụng các kỹ thuật của bài tập 14, vốn sẽ được giải thích kỹ hơn trong các Mục 5.1.4 và 5.2.2. Cách đó sẽ thanh lịch hơn nhưng lại ít mang tính sư phạm hơn.

Để biết thêm thông tin, các độc giả quan tâm nên tham khảo cuốn sách tuyệt đẹp *Asymptotic Methods in Analysis* của N. G. de Bruijn (Amsterdam: North-Holland, 1961). Xem thêm bài tổng quan gần đây hơn của A. M. Odlyzko [*Handbook of Combinatorics* **2** (MIT Press, 1995), 1063–1229], trong đó bao gồm 65 ví dụ chi tiết và một danh mục tài liệu tham khảo đồ sộ.

##### BÀI TẬP

**1.** $[HM20]$ Chứng minh Công thức $(5)$ bằng quy nạp theo $n$.

**2.** $[HM20]$ Suy ra Công thức $(7)$ từ Công thức $(6)$.

**3.** $[M20]$ Suy ra Công thức $(8)$ từ Công thức $(7)$.

**► 4.** $[HM10]$ Chứng minh Công thức $(13)$.

**5.** $[HM24]$ Chỉ ra rằng $R$ trong Công thức $(21)$ là $O(n^n e^{-n})$.

**► 6.** $[HM20]$ Chứng minh Công thức $(23)$.

**► 7.** $[HM30]$ Trong quá trình tính $I_2$, ta đã phải xét $\int_0^y e^{-u}\bigl(1 + \frac{u}{x}\bigr)^x\,du$. Hãy đưa ra biểu diễn tiệm cận của

$$\int_0^{yx^{1/4}} e^{-u}\left(1 + \frac{u}{x}\right)^x du$$

đến các số hạng cỡ $O(x^{-2})$, khi $y$ cố định và $x$ lớn.

<!-- [Vol. 1 | Book Page 122 | PDF Page 138] -->

**8.** $[HM30]$ Nếu $f(x) = O(x^r)$ khi $x \to \infty$ và $0 \le r < 1$, hãy chỉ ra rằng

$$\int_0^{f(x)} e^{-u}\left(1 + \frac{u}{x}\right)^x du = \int_0^{f(x)} \exp\left(\frac{-u^2}{2x} + \frac{u^3}{3x^2} - \dots + \frac{(-1)^{m-1} u^m}{mx^{m-1}}\right) du + O(x^{-s})$$

nếu $m = \lceil (s + 2r)/(1 - r) \rceil$. [Điều này nói riêng chứng minh một kết quả của Tricomi: Nếu $f(x) = O(\sqrt{x})$, thì

$$\int_0^{f(x)} e^{-u}\left(1 + \frac{u}{x}\right)^x du = \sqrt{2x} \int_0^{f(x)/\sqrt{2x}} e^{-t^2}\,dt + O(1).\text{]}$$

**► 9.** $[HM36]$ Dáng điệu của $\gamma(x + 1, px) / \Gamma(x + 1)$ khi $x$ lớn là như thế nào? (Ở đây $p$ là một hằng số thực; và nếu $p < 0$, ta giả sử rằng $x$ là một số nguyên, sao cho $t^x$ được xác định tốt với $t$ âm.) Hãy tìm ít nhất hai số hạng của khai triển tiệm cận trước khi dùng đến các số hạng $O$.

**10.** $[HM34]$ Dưới các giả thiết của bài toán trước, với $p \ne 1$, hãy tìm khai triển tiệm cận của $\gamma\bigl(x + 1, px + py/(p - 1)\bigr) - \gamma(x + 1, px)$, với $y$ cố định, đến các số hạng có cùng bậc như đã thu được trong bài tập trước.

**► 11.** $[HM35]$ Hãy tổng quát hóa các hàm $Q(n)$ và $R(n)$ bằng cách đưa thêm một tham số $x$:

$$\begin{aligned}
Q_x(n) &= 1 + \frac{n - 1}{n}x + \frac{n - 1}{n}\frac{n - 2}{n}x^2 + \dots, \\
R_x(n) &= 1 + \frac{n}{n + 1}x + \frac{n}{n + 1}\frac{n}{n + 2}x^2 + \dots.
\end{aligned}$$

Hãy khảo sát tình huống này và tìm các công thức tiệm cận khi $x \ne 1$.

**12.** $[HM20]$ Hàm $\int_0^x e^{-t^2/2}\,dt$ xuất hiện trong mối liên hệ với phân phối chuẩn (xem Mục 1.2.10) có thể được biểu diễn như một trường hợp riêng của hàm gamma không đầy đủ. Hãy tìm các giá trị của $a$, $b$, và $y$ sao cho $b\gamma(a, y)$ bằng $\int_0^x e^{-t^2/2}\,dt$.

**13.** $[HM42]$ (S. Ramanujan.) Chứng minh rằng $R(n) - Q(n) = \frac{2}{3} + 8/\bigl(135(n + \theta(n))\bigr)$, trong đó $\frac{2}{21} \le \theta(n) \le \frac{8}{45}$. (Điều này suy ra kết quả yếu hơn nhiều là $R(n + 1) - Q(n + 1) < R(n) - Q(n)$.)

**► 14.** $[HM39]$ (N. G. de Bruijn.) Mục đích của bài tập này là tìm khai triển tiệm cận của $\sum_{k=0}^n k^{n+\alpha} e^{-k}$ với $\alpha$ cố định, khi $n \to \infty$.
- a) Thay $k$ bởi $n - k$, hãy chỉ ra rằng tổng đã cho bằng $n^{n+\alpha} e^{-n} \sum_{k=0}^n e^{-k^2/2n} f(k, n)$, trong đó

$$f(k, n) = \left(1 - \frac{k}{n}\right)^\alpha \exp\left(-\frac{k^3}{3n^2} - \frac{k^4}{4n^3} - \dots\right).$$

- b) Chỉ ra rằng với mọi $m \ge 0$ và $\epsilon > 0$, đại lượng $f(k, n)$ có thể được viết dưới dạng

$$\sum_{0 \le i \le j \le m} c_{ij} k^{2i+j} n^{-i-j} + O\bigl(n^{(m+1)(-1/2 + 3\epsilon)}\bigr), \qquad\text{nếu } 0 \le k \le n^{1/2 + \epsilon}.$$

- c) Chứng minh rằng hệ quả của (b) là ta có

$$\sum_{k=0}^n e^{-k^2/2n} f(k, n) = \sum_{0 \le i \le j \le m} c_{ij} n^{-i-j} \sum_{k \ge 0} k^{2i+j} e^{-k^2/2n} + O(n^{-m/2 + \delta}),$$

với mọi $\delta > 0$. [*Gợi ý:* Các tổng lấy trên miền $n^{1/2+\epsilon} < k < \infty$ đều là $O(n^{-r})$ với mọi $r$.]

<!-- [Vol. 1 | Book Page 123 | PDF Page 139] -->

- d) Chỉ ra rằng khai triển tiệm cận của $\sum_{k \ge 0} k^t e^{-k^2/2n}$ với $t \ge 0$ cố định có thể thu được bằng công thức lấy tổng của Euler.
- e) Do đó cuối cùng

$$\sum_{k=0}^n k^{n+\alpha} e^{-k} = n^{n+\alpha} e^{-n}\left(\sqrt{\frac{\pi n}{2}} - \frac{1}{6} - \alpha + \left(\frac{1}{12} + \frac{1}{2}\alpha + \frac{1}{2}\alpha^2\right)\sqrt{\frac{\pi}{2n}} + O(n^{-1})\right);$$

về nguyên tắc, phép tính này có thể được mở rộng tới $O(n^{-r})$ với bất kỳ $r$ mong muốn nào.

**15.** $[HM20]$ Chỉ ra rằng tích phân sau đây có liên hệ với $Q(n)$:

$$\int_0^\infty \left(1 + \frac{z}{n}\right)^n e^{-z}\,dz.$$

**16.** $[M24]$ Chứng minh đồng nhất thức

$$\sum_k (-1)^k \binom{n}{k} k^{n-1} Q(k) = (-1)^n (n - 1)!, \qquad\text{khi } n > 0.$$

**17.** $[HM29]$ (K. W. Miller.) Tính đối xứng đòi hỏi ta cũng phải xét một chuỗi thứ tư, có vai trò đối với $P(n)$ giống như vai trò của $R(n)$ đối với $Q(n)$:

$$S(n) = 1 + \frac{n}{n + 1} + \frac{n}{n + 2}\frac{n + 1}{n + 2} + \dots = \sum_{0 \le k} \frac{(n + k - 1)!}{(n - 1)!\,(n + k)^k}.$$

Dáng điệu tiệm cận của hàm này là gì?

**18.** $[M25]$ Chỉ ra rằng các tổng $\sum \binom{n}{k} k^k (n - k)^{n-k}$ và $\sum \binom{n}{k} (k + 1)^k (n - k)^{n-k}$ có thể được biểu diễn rất đơn giản theo hàm $Q$.

**19.** $[HM30]$ (*Bổ đề Watson.*) Chỉ ra rằng nếu tích phân $C_n = \int_0^\infty e^{-nx} f(x)\,dx$ tồn tại với mọi $n$ lớn, và nếu $f(x) = O(x^\alpha)$ với $0 \le x \le r$, trong đó $r > 0$ và $\alpha > -1$, thì $C_n = O(n^{-1-\alpha})$.

**► 20.** $[HM30]$ Gọi $u = w + \frac{1}{3}w^2 + \frac{1}{36}w^3 - \frac{1}{270}w^4 + \dots = \sum_{k=1}^\infty c_k w^k$ là nghiệm chuỗi lũy thừa của phương trình $w = \bigl(u^2 - \frac{2}{3}u^3 + \frac{2}{4}u^4 - \frac{2}{5}u^5 + \dots\bigr)^{1/2}$, như trong $(12)$. Hãy chỉ ra rằng

$$Q(n) + 1 = \sum_{k=1}^{m-1} k c_k \Gamma(k/2)\left(\frac{n}{2}\right)^{1 - k/2} + O(n^{1 - m/2})$$

với mọi $m \ge 1$. [*Gợi ý:* Áp dụng bổ đề Watson cho đồng nhất thức ở bài tập 15.]

> *Tôi cảm thấy như thể mình sẽ thành công trong việc làm được điều gì đó trong toán học, mặc dù tôi không thể hiểu tại sao nó lại quan trọng đến thế.*
> — HELEN KELLER (1898)
