<!-- [Vol. 1 | Book Page 39 | PDF Page 55] -->

### 1.2.4. Các hàm nguyên và Lý thuyết số sơ cấp (Integer Functions and Elementary Number Theory)

Nếu $x$ là một số thực bất kỳ, ta viết

- $\lfloor x \rfloor =$ số nguyên lớn nhất nhỏ hơn hoặc bằng $x$ (*sàn* — *floor* của $x$, hay phần nguyên dưới);
- $\lceil x \rceil =$ số nguyên nhỏ nhất lớn hơn hoặc bằng $x$ (*trần* — *ceiling* của $x$, hay phần nguyên trên).

Trước năm 1970, ký hiệu $[x]$ thường được dùng cho một trong hai hàm này, thông thường là hàm đầu; nhưng các ký hiệu ở trên, do K. E. Iverson đưa ra vào thập niên 1960, hữu ích hơn nhiều, bởi vì cả $\lfloor x \rfloor$ lẫn $\lceil x \rceil$ đều xuất hiện với tần suất ngang nhau trong thực tế. Hàm $\lfloor x \rfloor$ đôi khi còn được gọi là hàm *entier*, bắt nguồn từ chữ tiếng Pháp có nghĩa là "số nguyên".

Các công thức và ví dụ sau đây có thể dễ dàng kiểm chứng:

$$\lfloor \sqrt{2} \rfloor = 1, \quad \lceil \sqrt{2} \rceil = 2, \quad \bigl\lfloor +\tfrac{1}{2} \bigr\rfloor = 0, \quad \bigl\lceil -\tfrac{1}{2} \bigr\rceil = 0, \quad \bigl\lfloor -\tfrac{1}{2} \bigr\rfloor = -1 \text{ (\emph{không phải} bằng 0!)};$$

$$\begin{aligned}
\lceil x \rceil &= \lfloor x \rfloor &&\text{khi và chỉ khi } x \text{ là một số nguyên,} \\
\lceil x \rceil &= \lfloor x \rfloor + 1 &&\text{khi và chỉ khi } x \text{ không phải là số nguyên;}
\end{aligned}$$

$$\lfloor -x \rfloor = -\lceil x \rceil; \qquad x - 1 < \lfloor x \rfloor \le x \le \lceil x \rceil < x + 1.$$

Các bài tập ở cuối mục này liệt kê thêm những công thức quan trọng khác liên quan đến hai phép toán sàn và trần.

Nếu $x$ và $y$ là hai số thực bất kỳ, ta định nghĩa phép toán hai ngôi sau đây:

$$x \bmod y = x - y\lfloor x/y \rfloor, \quad \text{nếu } y \ne 0; \qquad x \bmod 0 = x. \tag{1}$$

Từ định nghĩa này ta có thể thấy rằng, khi $y \ne 0$,

$$0 \le \frac{x}{y} - \biggl\lfloor \frac{x}{y} \biggr\rfloor = \frac{x \bmod y}{y} < 1. \tag{2}$$

Hệ quả là

- a) nếu $y > 0$, thì $0 \le x \bmod y < y$;
- b) nếu $y < 0$, thì $0 \ge x \bmod y > y$;

<!-- [Vol. 1 | Book Page 40 | PDF Page 56] -->

- c) đại lượng $x - (x \bmod y)$ là một bội nguyên của $y$.

Ta gọi $x \bmod y$ là *số dư* (*remainder*) khi chia $x$ cho $y$; tương tự, ta gọi $\lfloor x/y \rfloor$ là *thương số* (*quotient*).

Khi $x$ và $y$ là các số nguyên, "$\bmod$" do đó là một phép toán quen thuộc:

$$5 \bmod 3 = 2, \qquad 18 \bmod 3 = 0, \qquad -2 \bmod 3 = 1. \tag{3}$$

Ta có $x \bmod y = 0$ khi và chỉ khi $x$ là một bội số của $y$, nghĩa là khi và chỉ khi $x$ chia hết cho $y$. Ký hiệu $y \backslash x$, đọc là "$y$ là ước của $x$" ("$y$ divides $x$"), có nghĩa là $y$ là một số nguyên dương và $x \bmod y = 0$.

Phép toán "$\bmod$" cũng rất hữu ích khi $x$ và $y$ nhận các giá trị thực tùy ý. Ví dụ, với các hàm lượng giác ta có thể viết

$$\tan x = \tan(x \bmod \pi).$$

Đại lượng $x \bmod 1$ là *phần lẻ* (*fractional part*) của $x$; theo Phương trình $(1)$, ta có

$$x = \lfloor x \rfloor + (x \bmod 1). \tag{4}$$

Các tác giả viết về lý thuyết số thường sử dụng chữ viết tắt "$\bmod$" theo một nghĩa khác nhưng có mối liên hệ mật thiết. Chúng ta sẽ sử dụng dạng thức sau đây để diễn đạt khái niệm lý thuyết số về *đồng dư* (*congruence*): Mệnh đề

$$x \equiv y \pmod z \tag{5}$$

có nghĩa là $x \bmod z = y \bmod z$; điều này cũng giống như nói rằng $x - y$ là một bội nguyên của $z$. Biểu thức $(5)$ được đọc là "$x$ đồng dư với $y$ theo môđun $z$" ("$x$ is congruent to $y$ modulo $z$").

Bây giờ chúng ta hãy chuyển sang các tính chất sơ cấp cơ bản của đồng dư thức sẽ được sử dụng trong các lập luận lý thuyết số của bộ sách này. Mọi biến trong các công thức dưới đây đều được giả thiết là số nguyên. Hai số nguyên $x$ và $y$ được gọi là *nguyên tố cùng nhau* (*relatively prime*) nếu chúng không có ước số chung nào lớn hơn $1$, tức là nếu ước số chung lớn nhất của chúng bằng $1$; trong trường hợp như vậy ta viết $x \perp y$. Khái niệm hai số nguyên tố cùng nhau rất quen thuộc, vì theo thông lệ ta vẫn nói một phân số là "tối giản" ("lowest terms") khi tử số nguyên tố cùng nhau với mẫu số.

**Luật A.** Nếu $a \equiv b$ và $x \equiv y$, thì $a \pm x \equiv b \pm y$ và $ax \equiv by \pmod m$.

**Luật B.** Nếu $ax \equiv by$ và $a \equiv b$, đồng thời nếu $a \perp m$, thì $x \equiv y \pmod m$.

**Luật C.** $a \equiv b \pmod m$ khi và chỉ khi $an \equiv bn \pmod{mn}$, khi $n \ne 0$.

**Luật D.** Nếu $r \perp s$, thì $a \equiv b \pmod{rs}$ khi và chỉ khi $a \equiv b \pmod r$ và $a \equiv b \pmod s$.

Luật A phát biểu rằng chúng ta có thể thực hiện phép cộng, phép trừ và phép nhân theo môđun $m$ giống hệt như khi thực hiện phép cộng, phép trừ và phép nhân thông thường. Luật B xét phép toán chia và chỉ ra rằng, khi số chia nguyên tố cùng nhau với môđun, ta cũng có thể giản ước các thừa số chung. Luật C và Luật D xét điều xảy ra khi môđun thay đổi. Các quy luật này được chứng minh trong phần bài tập bên dưới.

Định lý quan trọng sau đây là một hệ quả của Luật A và Luật B.

<!-- [Vol. 1 | Book Page 41 | PDF Page 57] -->

**Định lý F** (*Định lý Fermat — Fermat's theorem*, 1640). *Nếu $p$ là một số nguyên tố, thì $a^p \equiv a \pmod p$ với mọi số nguyên $a$.*

*Chứng minh.* Nếu $a$ là một bội số của $p$, hiển nhiên $a^p \equiv 0 \equiv a \pmod p$. Vì vậy ta chỉ cần xét trường hợp $a \bmod p \ne 0$. Do $p$ là một số nguyên tố, điều này có nghĩa là $a \perp p$. Hãy xét các số

$$0 \bmod p, \quad a \bmod p, \quad 2a \bmod p, \quad \dots, \quad (p - 1)a \bmod p. \tag{6}$$

Cả $p$ số này đều *phân biệt*, bởi vì nếu $ax \bmod p = ay \bmod p$, thì theo định nghĩa $(5)$ ta có $ax \equiv ay \pmod p$; do đó theo Luật B, $x \equiv y \pmod p$.

Vì $(6)$ cho ta $p$ số phân biệt, tất cả đều không âm và nhỏ hơn $p$, ta thấy rằng số đầu tiên bằng $0$ và các số còn lại chính là các số nguyên $1, 2, \dots, p - 1$ theo một thứ tự nào đó. Do đó theo Luật A,

$$(a)(2a)\dots((p - 1)a) \equiv 1 \cdot 2 \dots (p - 1) \pmod p. \tag{7}$$

Nhân cả hai vế của đồng dư thức này với $a$, ta thu được

$$a^p \bigl(1 \cdot 2 \dots (p - 1)\bigr) \equiv a \bigl(1 \cdot 2 \dots (p - 1)\bigr) \pmod p; \tag{8}$$

và điều này chứng minh định lý, bởi vì mỗi thừa số $1, 2, \dots, p - 1$ đều nguyên tố cùng nhau với $p$ và có thể được giản ước theo Luật B. $\blacksquare$

### BÀI TẬP (EXERCISES)

**1.** $[00]$ Giá trị của $\lfloor 1.1 \rfloor$, $\lfloor -1.1 \rfloor$, $\lceil -1.1 \rceil$, $\lfloor 0.99999 \rfloor$, và $\lfloor \lg 35 \rfloor$ là bao nhiêu?

**► 2.** $[01]$ $\lceil \lfloor x \rfloor \rceil$ bằng gì?

**3.** $[M10]$ Cho $n$ là một số nguyên, và $x$ là một số thực. Chứng minh rằng
- a) $\lfloor x \rfloor < n$ khi và chỉ khi $x < n$;
- b) $n \le \lfloor x \rfloor$ khi và chỉ khi $n \le x$;
- c) $\lceil x \rceil \le n$ khi và chỉ khi $x \le n$;
- d) $n < \lceil x \rceil$ khi và chỉ khi $n < x$;
- e) $\lfloor x \rfloor = n$ khi và chỉ khi $x - 1 < n \le x$, và khi và chỉ khi $n \le x < n + 1$;
- f) $\lceil x \rceil = n$ khi và chỉ khi $x \le n < x + 1$, và khi và chỉ khi $n - 1 < x \le n$.

[Những công thức này là các công cụ quan trọng nhất để chứng minh các tính chất về $\lfloor x \rfloor$ và $\lceil x \rceil$.]

**► 4.** $[M10]$ Sử dụng bài tập trước, hãy chứng minh rằng $\lfloor -x \rfloor = -\lceil x \rceil$.

**5.** $[16]$ Cho $x$ là một số thực dương, hãy nêu một công thức đơn giản biểu diễn $x$ *được làm tròn tới số nguyên gần nhất*. Quy tắc làm tròn mong muốn là cho ra $\lfloor x \rfloor$ khi $x \bmod 1 < \frac{1}{2}$, và cho ra $\lceil x \rceil$ khi $x \bmod 1 \ge \frac{1}{2}$. Đáp số của bạn phải là một công thức duy nhất bao quát cả hai trường hợp. Hãy thảo luận kết quả làm tròn thu được từ công thức của bạn khi $x$ là số âm.

**► 6.** $[20]$ Những phương trình nào sau đây đúng với mọi số thực dương $x$? (a) $\lfloor \sqrt{\lfloor x \rfloor} \rfloor = \lfloor \sqrt{x} \rfloor$; (b) $\lceil \sqrt{\lceil x \rceil} \rceil = \lceil \sqrt{x} \rceil$; (c) $\lceil \sqrt{\lfloor x \rfloor} \rceil = \lceil \sqrt{x} \rceil$.

**7.** $[M15]$ Chỉ ra rằng $\lfloor x \rfloor + \lfloor y \rfloor \le \lfloor x + y \rfloor$ và dấu bằng xảy ra khi và chỉ khi $x \bmod 1 + y \bmod 1 < 1$. Liệu có một công thức tương tự nghiệm đúng cho hàm trần hay không?

**8.** $[00]$ Giá trị của $100 \bmod 3$, $100 \bmod 7$, $-100 \bmod 7$, $-100 \bmod 0$ là bao nhiêu?

**9.** $[05]$ Giá trị của $5 \bmod -3$, $18 \bmod -3$, $-2 \bmod -3$ là bao nhiêu?

**► 10.** $[10]$ Giá trị của $1.1 \bmod 1$, $0.11 \bmod .1$, $0.11 \bmod -.1$ là bao nhiêu?

**11.** $[00]$ Theo các quy ước của chúng ta, "$x \equiv y \pmod 0$" có nghĩa là gì?

<!-- [Vol. 1 | Book Page 42 | PDF Page 58] -->

**12.** $[00]$ Những số nguyên nào nguyên tố cùng nhau với $1$?

**13.** $[M00]$ Theo quy ước, ta nói rằng ước số chung lớn nhất của $0$ và $n$ là $|n|$. Những số nguyên nào nguyên tố cùng nhau với $0$?

**► 14.** $[12]$ Nếu $x \bmod 3 = 2$ và $x \bmod 5 = 3$, thì $x \bmod 15$ bằng bao nhiêu?

**15.** $[10]$ Chứng minh rằng $z(x \bmod y) = (zx) \bmod (zy)$. [Luật C là hệ quả trực tiếp của luật phân phối này.]

**16.** $[M10]$ Giả sử $y > 0$. Chỉ ra rằng nếu $(x - z)/y$ là một số nguyên và nếu $0 \le z < y$, thì $z = x \bmod y$.

**17.** $[M15]$ Chứng minh Luật A trực tiếp từ định nghĩa đồng dư, đồng thời chứng minh một nửa của Luật D: Nếu $a \equiv b \pmod{rs}$, thì $a \equiv b \pmod r$ và $a \equiv b \pmod s$. (Ở đây $r$ và $s$ là các số nguyên tùy ý.)

**18.** $[M15]$ Sử dụng Luật B, hãy chứng minh nửa còn lại của Luật D: Nếu $a \equiv b \pmod r$ và $a \equiv b \pmod s$, thì $a \equiv b \pmod{rs}$, miễn là $r \perp s$.

**► 19.** $[M10]$ (*Luật nghịch đảo — Law of inverses.*) Nếu $n \perp m$, tồn tại một số nguyên $n'$ sao cho $nn' \equiv 1 \pmod m$. Hãy chứng minh điều này bằng cách sử dụng thuật toán Euclid mở rộng (Thuật toán 1.2.1E).

**20.** $[M15]$ Sử dụng luật nghịch đảo và Luật A để chứng minh Luật B.

**21.** $[M22]$ (*Định lý cơ bản của số học — Fundamental theorem of arithmetic.*) Sử dụng Luật B và bài tập 1.2.1–5 để chứng minh rằng mọi số nguyên $n > 1$ đều có một biểu diễn *duy nhất* dưới dạng tích của các số nguyên tố, nếu không kể đến thứ tự của các thừa số. Nói cách khác, hãy chỉ ra rằng có đúng một cách để viết $n = p_1 p_2 \dots p_k$, trong đó mỗi $p_j$ là một số nguyên tố và $p_1 \le p_2 \le \dots \le p_k$.

**► 22.** $[M10]$ Hãy đưa ra một ví dụ để chỉ ra rằng Luật B không phải lúc nào cũng đúng nếu $a$ không nguyên tố cùng nhau với $m$.

**23.** $[M10]$ Hãy đưa ra một ví dụ để chỉ ra rằng Luật D không phải lúc nào cũng đúng nếu $r$ không nguyên tố cùng nhau với $s$.

**► 24.** $[M20]$ Các Luật A, B, C, và D có thể được tổng quát hóa đến mức độ nào để áp dụng cho các số thực tùy ý thay vì số nguyên?

**25.** $[M02]$ Chỉ ra rằng, theo Định lý F, $a^{p-1} \bmod p = [a \text{ không phải là bội số của } p]$, bất cứ khi nào $p$ là một số nguyên tố.

**26.** $[M15]$ Cho $p$ là một số nguyên tố lẻ, $a$ là một số nguyên bất kỳ, và đặt $b = a^{(p-1)/2}$. Chỉ ra rằng $b \bmod p$ hoặc bằng $0$, hoặc bằng $1$, hoặc bằng $p - 1$. [*Gợi ý:* Xét $(b + 1)(b - 1)$.]

**27.** $[M15]$ Cho $n$ là một số nguyên dương, gọi $\varphi(n)$ là số lượng các giá trị trong tập $\{0, 1, \dots, n - 1\}$ nguyên tố cùng nhau với $n$. Như vậy $\varphi(1) = 1$, $\varphi(2) = 1$, $\varphi(3) = 2$, $\varphi(4) = 2$, v.v. Hãy chỉ ra rằng $\varphi(p) = p - 1$ nếu $p$ là một số nguyên tố; và hãy tính $\varphi(p^e)$ khi $e$ là một số nguyên dương.

**► 28.** $[M25]$ Chỉ ra rằng phương pháp dùng để chứng minh Định lý F có thể được sử dụng để chứng minh sự mở rộng sau đây, được gọi là *định lý Euler* (*Euler's theorem*): $a^{\varphi(m)} \equiv 1 \pmod m$, với *mọi* số nguyên dương $m$, khi $a \perp m$. (Nói riêng, số $n'$ trong bài tập 19 có thể được chọn là $n^{\varphi(m)-1} \bmod m$.)

**29.** $[M22]$ Một hàm $f(n)$ của các số nguyên dương $n$ được gọi là *hàm nhân tính* (*multiplicative*) nếu $f(rs) = f(r)f(s)$ bất cứ khi nào $r \perp s$. Hãy chỉ ra rằng mỗi hàm sau đây là hàm nhân tính: (a) $f(n) = n^c$, trong đó $c$ là một hằng số bất kỳ; (b) $f(n) = [n \text{ không chia hết cho } k^2 \text{ với bất kỳ số nguyên } k > 1 \text{ nào}]$; (c) $f(n) = c^k$, trong đó $k$ là số lượng các ước nguyên tố phân biệt của $n$; (d) tích của hai hàm nhân tính bất kỳ.

<!-- [Vol. 1 | Book Page 43 | PDF Page 59] -->

**30.** $[M30]$ Chứng minh rằng hàm $\varphi(n)$ của bài tập 27 là hàm nhân tính. Sử dụng sự kiện này, hãy tính $\varphi(1000000)$, và đưa ra một phương pháp tính $\varphi(n)$ một cách đơn giản một khi $n$ đã được phân tích thành thừa số nguyên tố.

**31.** $[M22]$ Chứng minh rằng nếu $f(n)$ là hàm nhân tính, thì $g(n) = \sum_{d \backslash n} f(d)$ cũng là hàm nhân tính.

**32.** $[M18]$ Chứng minh đồng nhất thức tổng kép

$$\sum_{d \backslash n} \sum_{c \backslash d} f(c, d) = \sum_{c \backslash n} \sum_{d \backslash (n/c)} f(c, cd),$$

với mọi hàm $f(x, y)$.

**33.** $[M18]$ Cho $m$ và $n$ là các số nguyên, hãy tính (a) $\lfloor \frac{1}{2}(n + m) \rfloor + \lfloor \frac{1}{2}(n - m + 1) \rfloor$; (b) $\lceil \frac{1}{2}(n + m) \rceil + \lceil \frac{1}{2}(n - m + 1) \rceil$. (Trường hợp đặc biệt $m = 0$ rất đáng lưu ý.)

**► 34.** $[M21]$ Những điều kiện nào đối với số thực $b > 1$ là cần và đủ để đảm bảo rằng $\lfloor \log_b x \rfloor = \lfloor \log_b \lfloor x \rfloor \rfloor$ với mọi số thực $x \ge 1$?

**► 35.** $[M20]$ Cho $m$ và $n$ là các số nguyên và $n > 0$, hãy chứng minh rằng

$$\lfloor (x + m)/n \rfloor = \lfloor (\lfloor x \rfloor + m)/n \rfloor$$

với mọi số thực $x$. (Khi $m = 0$, ta có một trường hợp đặc biệt quan trọng.) Một kết quả tương tự có nghiệm đúng cho hàm trần hay không?

**36.** $[M23]$ Chứng minh rằng $\sum_{k=1}^n \lfloor k/2 \rfloor = \lfloor n^2/4 \rfloor$; đồng thời hãy tính $\sum_{k=1}^n \lceil k/2 \rceil$.

**► 37.** $[M30]$ Cho $m$ và $n$ là các số nguyên, $n > 0$. Chỉ ra rằng

$$\sum_{0 \le k < n} \biggl\lfloor \frac{mk + x}{n} \biggr\rfloor = \frac{(m - 1)(n - 1)}{2} + \frac{d - 1}{2} + d\lfloor x/d \rfloor,$$

trong đó $d$ là ước số chung lớn nhất của $m$ và $n$, còn $x$ là một số thực bất kỳ.

**38.** $[M26]$ (E. Busche, 1909.) Chứng minh rằng, với mọi số thực $x$ và $y$ mà $y > 0$,

$$\sum_{0 \le k < y} \biggl\lfloor x + \frac{k}{y} \biggr\rfloor = \bigl\lfloor xy + \lfloor x + 1 \rfloor (\lceil y \rceil - y) \bigr\rfloor.$$

Nói riêng, khi $y$ là một số nguyên dương $n$, ta có công thức quan trọng

$$\lfloor x \rfloor + \biggl\lfloor x + \frac{1}{n} \biggr\rfloor + \dots + \biggl\lfloor x + \frac{n - 1}{n} \biggr\rfloor = \lfloor nx \rfloor.$$

**39.** $[HM35]$ Một hàm $f$ thỏa mãn $f(x) + f(x + \frac{1}{n}) + \dots + f(x + \frac{n-1}{n}) = f(nx)$ bất cứ khi nào $n$ là một số nguyên dương được gọi là một *hàm tự sao* (*replicative function*). Bài tập trước đã xác lập sự kiện rằng $\lfloor x \rfloor$ là hàm tự sao. Hãy chỉ ra rằng các hàm sau đây đều là hàm tự sao:
- a) $f(x) = x - \frac{1}{2}$;
- b) $f(x) = [x \text{ là một số nguyên}]$;
- c) $f(x) = [x \text{ là một số nguyên dương}]$;
- d) $f(x) = [\text{tồn tại một số hữu tỉ } r \text{ và một số nguyên } m \text{ sao cho } x = r\pi + m]$;
- e) ba hàm khác giống như hàm ở câu (d), với $r$ và/hoặc $m$ bị giới hạn trong các giá trị dương;
- f) $f(x) = \log|2 \sin \pi x|$, nếu giá trị $f(x) = -\infty$ được chấp nhận;
- g) tổng của hai hàm tự sao bất kỳ;
- h) tích của một hằng số với một hàm tự sao;
- i) hàm $g(x) = f(x - \lfloor x \rfloor)$, trong đó $f(x)$ là hàm tự sao.

<!-- [Vol. 1 | Book Page 44 | PDF Page 60] -->

**40.** $[HM46]$ Hãy nghiên cứu lớp các hàm tự sao; xác định tất cả các hàm tự sao thuộc một dạng đặc biệt nào đó. Chẳng hạn, liệu hàm ở câu (a) của bài tập 39 có phải là hàm tự sao liên tục duy nhất hay không? Sẽ rất thú vị nếu nghiên cứu cả lớp hàm tổng quát hơn thỏa mãn

$$f(x) + f\biggl(x + \frac{1}{n}\biggr) + \dots + f\biggl(x + \frac{n - 1}{n}\biggr) = a_n f(nx) + b_n.$$

Ở đây $a_n$ và $b_n$ là các số phụ thuộc vào $n$ nhưng không phụ thuộc vào $x$. Đạo hàm và (nếu $b_n = 0$) tích phân của những hàm này cũng thuộc cùng loại. Nếu ta đòi hỏi $b_n = 0$, ta có chẳng hạn các đa thức Bernoulli, các hàm lượng giác $\cot \pi x$ và $\csc^2 \pi x$, cũng như hàm zeta suy rộng của Hurwitz $\zeta(s, x) = \sum_{k \ge 0} 1/(k + x)^s$ với $s$ cố định. Với $b_n \ne 0$, ta lại có những hàm nổi tiếng khác nữa, chẳng hạn như hàm psi ($\psi$).

**41.** $[M23]$ Cho $a_1, a_2, a_3, \dots$ là dãy $1, 2, 2, 3, 3, 3, 4, 4, 4, 4, \dots$; hãy tìm một biểu thức cho $a_n$ theo $n$, sử dụng hàm sàn và/hoặc hàm trần.

**42.** $[M24]$ (a) Chứng minh rằng

$$\sum_{k=1}^n a_k = na_n - \sum_{k=1}^{n-1} k(a_{k+1} - a_k), \qquad \text{nếu } n > 0.$$

(b) Công thức trên rất hữu ích để tính một số tổng có chứa hàm sàn. Hãy chứng minh rằng, nếu $b$ là một số nguyên $\ge 2$,

$$\sum_{k=1}^n \lfloor \log_b k \rfloor = (n + 1)\lfloor \log_b n \rfloor - (b^{\lfloor \log_b n \rfloor + 1} - b)/(b - 1).$$

**43.** $[M23]$ Hãy tính $\sum_{k=1}^n \lfloor \sqrt{k} \rfloor$.

**44.** $[M24]$ Chỉ ra rằng $\sum_{k \ge 0} \sum_{1 \le j < b} \lfloor (n + jb^k)/b^{k+1} \rfloor = n$, nếu $b$ và $n$ là các số nguyên, $n \ge 0$, và $b \ge 2$. Giá trị của tổng này là bao nhiêu khi $n < 0$?

**► 45.** $[M28]$ Kết quả của bài tập 37 có phần đáng ngạc nhiên, vì nó hàm ý rằng

$$\sum_{0 \le k < n} \biggl\lfloor \frac{mk + x}{n} \biggr\rfloor = \sum_{0 \le k < m} \biggl\lfloor \frac{nk + x}{m} \biggr\rfloor.$$

"Hệ thức thuận nghịch" ("reciprocity relationship") này là một trong nhiều công thức tương tự (xem Mục 3.3.3). Hãy chỉ ra rằng với mọi hàm $f$, ta có

$$\sum_{0 \le j < n} f\biggl(\biggl\lfloor \frac{mj}{n} \biggr\rfloor\biggr) = \sum_{0 \le r < m} \biggl\lceil \frac{rn}{m} \biggr\rceil \bigl(f(r - 1) - f(r)\bigr) + nf(m - 1).$$

Nói riêng, hãy chứng minh rằng

$$\sum_{0 \le j < n} \binom{\lfloor mj/n \rfloor + 1}{k} + \sum_{0 \le j < m} \biggl\lceil \frac{jn}{m} \biggr\rceil \binom{j}{k - 1} = n \binom{m}{k}.$$

[*Gợi ý:* Xét phép đổi biến $r = \lfloor mj/n \rfloor$. Các hệ số nhị thức $\binom{m}{k}$ được thảo luận trong Mục 1.2.6.]

**46.** $[M29]$ (*Luật thuận nghịch tổng quát — General reciprocity law.*) Hãy mở rộng công thức của bài tập 45 để thu được một biểu thức cho $\sum_{0 \le j < \alpha n} f(\lfloor mj/n \rfloor)$, trong đó $\alpha$ là một số thực dương *bất kỳ*.

<!-- [Vol. 1 | Book Page 45 | PDF Page 61] -->

**► 47.** $[M31]$ Khi $p$ là một số nguyên tố lẻ, *ký hiệu Legendre* (*Legendre symbol*) $\bigl(\frac{q}{p}\bigr)$ được định nghĩa là bằng $+1$, $0$, hoặc $-1$, tùy thuộc vào việc $q^{(p-1)/2} \bmod p$ bằng $1$, $0$, hay $p - 1$. (Bài tập 26 chứng minh rằng đây là những giá trị khả dĩ duy nhất.)

- a) Cho biết $q$ không phải là bội số của $p$, hãy chỉ ra rằng các số

$$(-1)^{\lfloor 2kq/p \rfloor}(2kq \bmod p), \qquad 0 < k < p/2,$$

đồng dư theo một thứ tự nào đó với các số $2, 4, \dots, p - 1 \pmod p$. Từ đó suy ra $\bigl(\frac{q}{p}\bigr) = (-1)^\sigma$ trong đó $\sigma = \sum_{0 \le k < p/2} \lfloor 2kq/p \rfloor$.
- b) Sử dụng kết quả của câu (a) để tính $\bigl(\frac{2}{p}\bigr)$.
- c) Cho biết $q$ là số lẻ, hãy chỉ ra rằng $\sum_{0 \le k < p/2} \lfloor 2kq/p \rfloor \equiv \sum_{0 \le k < p/2} \lfloor kq/p \rfloor \pmod 2$. [*Gợi ý:* Xét đại lượng $\lfloor (p - 1 - 2k)q/p \rfloor$.]
- d) Sử dụng công thức thuận nghịch tổng quát ở bài tập 46 để thu được *luật thuận nghịch bậc hai* (*law of quadratic reciprocity*), $\bigl(\frac{q}{p}\bigr)\bigl(\frac{p}{q}\bigr) = (-1)^{(p-1)(q-1)/4}$, biết rằng $p$ và $q$ là hai số nguyên tố lẻ phân biệt.

**48.** $[M26]$ Chứng minh hoặc bác bỏ các đồng nhất thức sau đây, với các số nguyên $m$ và $n$:

$$\text{(a)} \ \biggl\lfloor \frac{m + n - 1}{n} \biggr\rfloor = \biggl\lceil \frac{m}{n} \biggr\rceil; \qquad \text{(b)} \ \biggl\lfloor \frac{n + 2 - \lfloor n/25 \rfloor}{3} \biggr\rfloor = \biggl\lfloor \frac{8n + 24}{25} \biggr\rfloor.$$

**49.** $[M30]$ Giả sử hàm $f(x)$ thỏa mãn hai quy luật (i) $f(x + 1) = f(x) + 1$; (ii) $f(x) = f(f(nx)/n)$ với mọi số nguyên dương $n$. Hãy chứng minh rằng hoặc $f(x) = \lfloor x \rfloor$ với mọi số hữu tỉ $x$, hoặc $f(x) = \lceil x \rceil$ với mọi số hữu tỉ $x$.
