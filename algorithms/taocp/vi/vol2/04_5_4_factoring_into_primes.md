<!-- [Vol. 2 | Book Page 379 | PDF Page 391] -->
# 4.5.4. Phân tích ra thừa số nguyên tố

Nhiều phương pháp tính toán mà chúng ta đã gặp trong cuốn sách này dựa trên sự kiện là mọi số nguyên dương $n$ đều có thể được biểu diễn theo một cách duy nhất dưới

<!-- [Vol. 2 | Book Page 380 | PDF Page 392] -->
dạng
$$n = p_1 p_2 \ldots p_t, \qquad p_1 \le p_2 \le \cdots \le p_t, \tag{1}$$
trong đó mỗi $p_k$ là một số nguyên tố. (Khi $n = 1$, phương trình này đúng với $t = 0$.) Đáng tiếc là việc tìm phân tích ra thừa số nguyên tố này của $n$, hay việc xác định xem $n$ có phải là số nguyên tố hay không, lại không phải là một vấn đề đơn giản. Theo những gì con người biết được cho đến nay, việc phân tích một số lớn $n$ ra thừa số khó hơn rất nhiều so với việc tính ước số chung lớn nhất của hai số lớn $m$ và $n$; do đó chúng ta nên tránh phân tích các số lớn ra thừa số bất cứ khi nào có thể. Tuy nhiên, một số cách thức tài tình nhằm tăng tốc quá trình phân tích ra thừa số đã được khám phá, và bây giờ chúng ta sẽ khảo sát một vài cách trong số đó. [Một lịch sử toàn diện về việc phân tích ra thừa số trước năm 1950 đã được biên soạn bởi H. C. Williams và J. O. Shallit, *Proc. Symp. Applied Math.* **48** (1993), 481–531.]

**Chia và phân tích ra thừa số.** Trước hết chúng ta hãy xét thuật toán hiển nhiên nhất để phân tích ra thừa số: Nếu $n > 1$, ta có thể chia $n$ cho các số nguyên tố liên tiếp $p = 2, 3, 5, \ldots$ cho đến khi tìm ra số $p$ nhỏ nhất mà $n \bmod p = 0$. Khi đó $p$ là thừa số nguyên tố nhỏ nhất của $n$, và quá trình tương tự có thể được áp dụng cho $n \leftarrow n/p$ nhằm thử chia giá trị mới này của $n$ cho $p$ và cho các số nguyên tố lớn hơn. Nếu ở bất kỳ giai đoạn nào ta thấy rằng $n \bmod p \ne 0$ nhưng $\lfloor n/p \rfloor \le p$, ta có thể kết luận rằng $n$ là số nguyên tố; bởi vì nếu $n$ không phải là số nguyên tố, thì theo (1) ta phải có $n \ge p_1^2$, nhưng $p_1 > p$ kéo theo $p_1^2 \ge (p + 1)^2 > p(p + 1) > p^2 + (n \bmod p) \ge \lfloor n/p \rfloor p + (n \bmod p) = n$. Điều này dẫn chúng ta đến quy trình sau đây:

**Thuật toán A** (*Phân tích ra thừa số bằng phép chia*). Cho một số nguyên dương $N$, thuật toán này tìm các thừa số nguyên tố $p_1 \le p_2 \le \cdots \le p_t$ của $N$ như trong Phương trình (1). Phương pháp này sử dụng một dãy phụ gồm các ước số thử
$$2 = d_0 < d_1 < d_2 < d_3 < \cdots, \tag{2}$$
bao gồm tất cả các số nguyên tố $\le \sqrt{N}$ (và có thể cả những giá trị *không* nguyên tố, nếu thuận tiện). Dãy các số $d$ cũng phải bao gồm ít nhất một giá trị sao cho $d_k \ge \sqrt{N}$.

- **A1.** [Khởi tạo.] Đặt $t \leftarrow 0$, $k \leftarrow 0$, $n \leftarrow N$. (Trong suốt thuật toán này, các biến $t, k, n$ liên hệ với nhau qua điều kiện sau: "$n = N/p_1 \ldots p_t$, và $n$ không có thừa số nguyên tố nào nhỏ hơn $d_k$.")
- **A2.** [$n = 1$?] Nếu $n = 1$, thuật toán kết thúc.
- **A3.** [Chia.] Đặt $q \leftarrow \lfloor n/d_k \rfloor$, $r \leftarrow n \bmod d_k$. (Ở đây $q$ và $r$ là thương số và số dư thu được khi chia $n$ cho $d_k$.)
- **A4.** [Số dư bằng không?] Nếu $r \ne 0$, chuyển sang bước A6.
- **A5.** [Tìm thấy thừa số.] Tăng $t$ thêm $1$, và đặt $p_t \leftarrow d_k$, $n \leftarrow q$. Quay lại bước A2.
- **A6.** [Thương số nhỏ?] Nếu $q > d_k$, tăng $k$ thêm $1$ và quay lại bước A3.
- **A7.** [$n$ là số nguyên tố.] Tăng $t$ thêm $1$, đặt $p_t \leftarrow n$, và kết thúc thuật toán. $\blacksquare$

Để làm ví dụ cho Thuật toán A, hãy xét việc phân tích số $N = 25852$ ra thừa số. Ta thấy ngay rằng $N = 2 \cdot 12926$; do đó $p_1 = 2$. Hơn nữa, $12926 = 2 \cdot 6463$, nên $p_2 = 2$. Nhưng bây giờ $n = 6463$ không chia hết cho $2, 3, 5, \ldots, 19$;

<!-- [Vol. 2 | Book Page 381 | PDF Page 393] -->
![Hình 11. Một thuật toán phân tích ra thừa số đơn giản.](../../assets/vol2/fig_4_5_4_11.png)

ta thấy rằng $n = 23 \cdot 281$, do đó $p_3 = 23$. Cuối cùng $281 = 12 \cdot 23 + 5$ và $12 \le 23$; do đó $p_4 = 281$. Như vậy việc xác định các thừa số của $25852$ bao gồm tổng cộng $12$ phép chia; mặt khác, nếu ta thử phân tích số nhỏ hơn một chút là $25849$ (vốn là số nguyên tố), thì ít nhất $38$ phép chia sẽ phải được thực hiện. Điều này minh họa thực tế rằng Thuật toán A đòi hỏi thời gian chạy đại khái tỷ lệ thuận với $\max(p_{t-1}, \sqrt{p_t}\,)$. (Nếu $t = 1$, công thức này vẫn đúng nếu ta chấp nhận quy ước $p_0 = 1$.)

Dãy $d_0, d_1, d_2, \ldots$ gồm các ước số thử được sử dụng trong Thuật toán A có thể được lấy đơn giản là $2, 3, 5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35, \ldots$, trong đó ta luân phiên cộng thêm $2$ và $4$ sau ba số hạng đầu tiên. Dãy này chứa tất cả các số không phải là bội của $2$ hoặc $3$; nó cũng bao gồm những số như $25, 35, 49$, v.v., vốn không phải là số nguyên tố, nhưng thuật toán vẫn sẽ cho kết quả đúng. Ta có thể tiết kiệm thêm $20$ phần trăm thời gian tính toán bằng cách loại bỏ các số $30m \pm 5$ khỏi danh sách với $m \ge 1$, qua đó loại bỏ tất cả các bội số giả tạo của $5$. Việc loại trừ các bội số của $7$ làm rút ngắn danh sách thêm $14$ phần trăm nữa, v.v. Một bảng bit nhỏ gọn có thể được sử dụng để điều khiển việc lựa chọn các ước số thử.

Nếu biết trước $N$ nhỏ, sẽ rất hợp lý nếu đưa một bảng gồm tất cả các số nguyên tố cần thiết vào làm một phần của chương trình. Ví dụ, nếu $N$ nhỏ hơn một triệu, ta chỉ cần đưa vào $168$ số nguyên tố nhỏ hơn một nghìn (theo sau là giá trị $d_{168} = 1000$, để kết thúc danh sách trong trường hợp $N$ là một số nguyên tố lớn hơn $997^2$). Một bảng như vậy có thể được thiết lập bằng một chương trình phụ ngắn; xem, chẳng hạn, Thuật toán 1.3.2P hoặc bài tập 8.

Cần bao nhiêu phép chia thử trong Thuật toán A? Gọi $\pi(x)$ là số các số nguyên tố $\le x$, sao cho $\pi(2) = 1$, $\pi(10) = 4$; hành vi tiệm cận của hàm này đã được nghiên cứu sâu rộng bởi nhiều nhà toán học vĩ đại nhất thế giới, bắt đầu với Legendre vào năm 1798. Vô số tiến bộ đạt được trong suốt thế kỷ mười chín đã lên đến đỉnh điểm vào năm 1899, khi Charles de La Vallée Poussin chứng minh rằng, với một $A > 0$ nào đó,
$$\pi(x) = \int_2^x \frac{dt}{\ln t} + O\bigl(x e^{-A\sqrt{\log x}}\,\bigr). \tag{3}$$

<!-- [Vol. 2 | Book Page 382 | PDF Page 394] -->
[*Mém. Couronnés Acad. Roy. Belgique* **59** (1899), 1–74; xem thêm J. Hadamard, *Bull. Soc. Math. France* **24** (1896), 199–220.] Tích phân từng phần mang lại
$$\pi(x) = \frac{x}{\ln x} + \frac{x}{(\ln x)^2} + \frac{2!\,x}{(\ln x)^3} + \cdots + \frac{r!\,x}{(\ln x)^{r+1}} + O\left(\frac{x}{(\log x)^{r+2}}\right) \tag{4}$$
với mọi $r \ge 0$ cố định. Số hạng sai số trong (3) sau đó đã được cải thiện; chẳng hạn, nó có thể được thay thế bằng $O\bigl(x \exp\bigl(-A(\log x)^{3/5} / (\log\log x)^{1/5}\bigr)\bigr)$. [Xem A. Walfisz, *Weyl'sche Exponentialsummen in der neueren Zahlentheorie* (Berlin: 1963), Chương 5.] Bernhard Riemann đã phỏng đoán vào năm 1859 rằng
$$\pi(x) = \sum_{k=1}^{\lg x} \frac{\mu(k)}{k} L(\sqrt[k]{x}\,) + O(1) = L(x) - \frac{1}{2} L(\sqrt{x}\,) - \frac{1}{3} L(\sqrt[3]{x}\,) + \cdots + O(1) \tag{5}$$
trong đó $L(x) = \int_2^x dt/\ln t$, và công thức của ông khớp rất tốt với số đếm thực tế khi $x$ có độ lớn vừa phải:
$$\begin{array}{lrrr}
x & \pi(x) & L(x) & \text{Công thức Riemann} \\[2pt]
10^3 & 168 & 176.6 & 168.3 \\
10^6 & 78498 & 78626.5 & 78527.4 \\
10^9 & 50847534 & 50849233.9 & 50847455.4 \\
10^{12} & 37607912018 & 37607950279.8 & 37607910542.2 \\
10^{15} & 29844570422669 & 29844571475286.5 & 29844570495886.9 \\
10^{18} & 24739954287740860 & 24739954309690414.0 & 24739954284239494.4
\end{array}$$
(Xem bài tập 41.) Tuy nhiên, sự phân bố của các số nguyên tố lớn không đơn giản như vậy, và phỏng đoán (5) của Riemann đã bị bác bỏ bởi J. E. Littlewood vào năm 1914; xem Hardy và Littlewood, *Acta Math.* **41** (1918), 119–196, nơi chỉ ra rằng tồn tại một hằng số dương $C$ sao cho
$$\pi(x) > L(x) + C\sqrt{x} \log\log\log x / \log x$$
với vô hạn giá trị $x$. Kết quả của Littlewood cho thấy rằng các số nguyên tố về bản chất có phần bí ẩn, và sẽ cần phải phát triển những tính chất sâu sắc của toán học trước khi sự phân bố của chúng thực sự được hiểu rõ. Riemann đã đưa ra một phỏng đoán khác hợp lý hơn nhiều, tức "giả thuyết Riemann" nổi tiếng, phát biểu rằng hàm phức $\zeta(z)$ chỉ bằng không khi phần thực của $z$ bằng $1/2$, ngoại trừ các trường hợp tầm thường khi $z$ là một số nguyên chẵn âm. Giả thuyết này, nếu đúng, sẽ hàm ý rằng $\pi(x) = L(x) + O(\sqrt{x} \log x)$; xem bài tập 25. Richard Brent đã sử dụng một phương pháp của D. H. Lehmer để kiểm chứng giả thuyết Riemann bằng tính toán cho mọi giá trị "nhỏ" của $z$, bằng cách chỉ ra rằng $\zeta(z)$ có đúng $75{,}000{,}000$ không điểm mà phần ảo của chúng nằm trong khoảng $0 < \Im z < 32585736.4$; tất cả các không điểm này đều có $\Re z = \frac{1}{2}$ và $\zeta'(z) \ne 0$. [*Math. Comp.* **33** (1979), 1361–1372.]

Để phân tích hành vi trung bình của Thuật toán A, chúng ta muốn biết thừa số nguyên tố lớn nhất $p_t$ có xu hướng lớn đến mức nào. Câu hỏi này lần đầu tiên được khảo sát bởi Karl Dickman [*Arkiv för Mat., Astron. och Fys.* **22A**, 10 (1930), 1–14], người đã nghiên cứu xác suất để một số nguyên ngẫu nhiên giữa $1$ và $x$ có thừa số nguyên tố lớn nhất $\le x^\alpha$. Dickman đã đưa ra một lập luận gợi mở (heuristic) để chỉ ra

<!-- [Vol. 2 | Book Page 383 | PDF Page 395] -->
rằng xác suất này tiến tới giá trị giới hạn $F(\alpha)$ khi $x \to \infty$, trong đó $F$ có thể được tính từ phương trình hàm
$$F(\alpha) = \int_0^\alpha F\left(\frac{t}{1 - t}\right) \frac{dt}{t}, \quad \text{với } 0 \le \alpha \le 1; \qquad F(\alpha) = 1 \quad \text{với } \alpha \ge 1. \tag{6}$$
Lập luận của ông về cơ bản là như sau: Với $0 < t < 1$ cho trước, số các số nguyên nhỏ hơn $x$ có thừa số nguyên tố lớn nhất nằm giữa $x^t$ và $x^{t+dt}$ là $x F'(t)\,dt$. Số các số nguyên tố $p$ trong khoảng đó là $\pi(x^{t+dt}) - \pi(x^t) = \pi\bigl(x^t + (\ln x) x^t\,dt\bigr) - \pi(x^t) = x^t\,dt/t$. Với mỗi số nguyên tố $p$ như vậy, số các số nguyên $n$ sao cho "$np \le x$ và thừa số nguyên tố lớn nhất của $n$ nhỏ hơn hoặc bằng $p$" chính là số các số $n \le x^{1-t}$ có thừa số nguyên tố lớn nhất $\le (x^{1-t})^{t/(1-t)}$, tức là $x^{1-t} F\bigl(t/(1 - t)\bigr)$. Do đó $x F'(t)\,dt = (x^t\,dt/t)\bigl(x^{1-t} F(t/(1 - t))\bigr)$, và (6) suy ra bằng cách lấy tích phân. Lập luận gợi mở này có thể được làm cho chặt chẽ; V. Ramaswami [*Bull. Amer. Math. Soc.* **55** (1949), 1122–1127] đã chỉ ra rằng xác suất đang xét ứng với $\alpha$ cố định tiệm cận bằng $F(\alpha) + O(1/\log x)$, khi $x \to \infty$, và nhiều tác giả khác đã mở rộng phân tích này [xem bài khảo sát của Karl K. Norton, *Memoirs Amer. Math. Soc.* **106** (1971), 9–27].

Nếu $\frac{1}{2} \le \alpha \le 1$, công thức (6) rút gọn thành
$$F(\alpha) = 1 - \int_\alpha^1 F\left(\frac{t}{1 - t}\right) \frac{dt}{t} = 1 - \int_\alpha^1 \frac{dt}{t} = 1 + \ln \alpha.$$
Do đó, chẳng hạn, xác suất để một số nguyên dương ngẫu nhiên $\le x$ có một thừa số nguyên tố $> \sqrt{x}$ là $1 - F(\frac{1}{2}) = \ln 2$, tức khoảng $69$ phần trăm. Trong tất cả những trường hợp như vậy, Thuật toán A phải làm việc vất vả.

Kết quả chung cuộc của cuộc thảo luận này là Thuật toán A sẽ cho câu trả lời khá nhanh nếu ta muốn phân tích một số có sáu chữ số; nhưng đối với $N$ lớn thì lượng thời gian máy tính cần để phân tích ra thừa số bằng phép chia thử sẽ nhanh chóng vượt quá giới hạn thực tế, trừ khi chúng ta may mắn một cách khác thường.

Ở phần sau của mục này, chúng ta sẽ thấy rằng có những cách khá tốt để xác định xem một số tương đối lớn $n$ có phải là số nguyên tố hay không, mà không cần thử mọi ước số cho đến $\sqrt{n}$. Do đó Thuật toán A thường sẽ chạy nhanh hơn nếu ta chèn một phép kiểm tra tính nguyên tố vào giữa bước A2 và bước A3; thời gian chạy của thuật toán cải tiến này khi đó sẽ đại khái tỷ lệ thuận với $p_{t-1}$, thừa số nguyên tố *lớn thứ hai* của $N$, thay vì với $\max(p_{t-1}, \sqrt{p_t}\,)$. Bằng một lập luận tương tự như của Dickman (xem bài tập 18), ta có thể chỉ ra rằng thừa số nguyên tố lớn thứ hai của một số nguyên ngẫu nhiên $\le x$ sẽ $\le x^\beta$ với xác suất xấp xỉ $G(\beta)$, trong đó
$$G(\beta) = \int_0^\beta \left(G\left(\frac{t}{1 - t}\right) - F\left(\frac{t}{1 - t}\right)\right) \frac{dt}{t}, \qquad \text{với } 0 \le \beta \le \tfrac{1}{2}. \tag{7}$$
Rõ ràng $G(\beta) = 1$ với $\beta \ge \frac{1}{2}$. (Xem Hình 12.) Tính toán số cho (6) và (7) mang lại các "điểm phân vị" sau:
$$\begin{array}{rccccccccccc}
F(\alpha), G(\beta) = & .01 & .05 & .10 & .20 & .35 & .50 & .65 & .80 & .90 & .95 & .99 \\[2pt]
\alpha = & .2697 & .3348 & .3785 & .4430 & .5220 & .6065 & .7047 & .8187 & .9048 & .9512 & .9900 \\[2pt]
\beta = & .0056 & .0273 & .0531 & .1003 & .1611 & .2117 & .2582 & .3104 & .3590 & .3967 & .4517
\end{array}$$
Như vậy, thừa số nguyên tố lớn thứ hai sẽ $\le x^{.2117}$ trong khoảng một nửa số trường hợp, v.v.

<!-- [Vol. 2 | Book Page 384 | PDF Page 396] -->
![Hình 12. Các hàm phân phối xác suất cho hai thừa số nguyên tố lớn nhất của một số nguyên ngẫu nhiên <= x.](../../assets/vol2/fig_4_5_4_12.png)

*Tổng số các thừa số nguyên tố*, $t$, cũng đã được phân tích kỹ lưỡng. Hiển nhiên $1 \le t \le \lg N$, nhưng các cận dưới và cận trên này hiếm khi đạt tới. Có thể chứng minh rằng nếu $N$ được chọn ngẫu nhiên giữa $1$ và $x$, xác suất để $t \le \ln\ln x + c\sqrt{\ln\ln x}$ tiến tới
$$\frac{1}{\sqrt{2\pi}} \int_{-\infty}^c e^{-u^2/2}\,du \tag{8}$$
khi $x \to \infty$, với bất kỳ $c$ cố định nào. Nói cách khác, phân phối của $t$ về cơ bản là phân phối chuẩn, với kỳ vọng và phương sai $\ln\ln x$; khoảng $99.73$ phần trăm tất cả các số nguyên lớn $\le x$ có $|t - \ln\ln x| \le 3\sqrt{\ln\ln x}$. Hơn nữa, giá trị trung bình của $t - \ln\ln x$ với $1 \le N \le x$ được biết là tiến tới
$$\begin{aligned}
\gamma + \sum_{p \text{ nguyên tố}} \bigl(\ln(1 - 1/p) + 1/(p - 1)\bigr) &= \gamma + \sum_{n \ge 2} \frac{\varphi(n) \ln \zeta(n)}{n} \\
&= 1.03465\,38818\,97437\,91161\,97942\,98464\,63825\,46703 + .
\end{aligned} \tag{9}$$
[Xem G. H. Hardy và E. M. Wright, *An Introduction to the Theory of Numbers*, ấn bản lần thứ 5 (Oxford, 1979), §22.11; xem thêm P. Erdős và M. Kac, *Amer. J. Math.* **26** (1940), 738–742.]

Kích thước của các thừa số nguyên tố có một mối liên hệ đáng kinh ngạc với các hoán vị: Số bit trung bình trong thừa số nguyên tố lớn thứ $k$ của một số nguyên $n$ bit ngẫu nhiên tiệm cận bằng độ dài trung bình của chu trình lớn thứ $k$ của một hoán vị $n$ phần tử ngẫu nhiên, khi $n \to \infty$. [Xem D. E. Knuth và L. Trabb Pardo, *Theoretical Comp. Sci.* **3** (1976), 321–348; A. M. Vershik, *Soviet Math. Doklady* **34** (1987), 57–61.] Suy ra rằng Thuật toán A thường tìm thấy một vài thừa số nhỏ rồi sau đó bắt đầu một cuộc tìm kiếm kéo dài lê thê cho những thừa số lớn còn lại.

Một bài trình bày xuất sắc về phân phối xác suất của các thừa số nguyên tố của một số nguyên ngẫu nhiên đã được đưa ra bởi Patrick Billingsley, *AMM* **80** (1973), 1099–1115; xem thêm bài báo của ông trong *Annals of Probability* **2** (1974), 749–791.

**Phân tích ra thừa số bằng các chu trình giả ngẫu nhiên.** Gần đầu Chương 3, chúng ta đã nhận xét rằng "một bộ sinh số ngẫu nhiên được chọn ngẫu nhiên thì không ngẫu nhiên cho lắm." Nguyên lý này, vốn gây bất lợi cho chúng ta trong chương đó, lại có ưu điểm bù đắp

<!-- [Vol. 2 | Book Page 385 | PDF Page 397] -->
là nó dẫn đến một phương pháp phân tích ra thừa số hiệu quả đáng ngạc nhiên, được khám phá bởi J. M. Pollard [*BIT* **15** (1975), 331–334]. Số bước tính toán trong phương pháp của Pollard có cấp cỡ $\sqrt{p_{t-1}}$, nên nó nhanh hơn đáng kể so với Thuật toán A khi $N$ lớn. Theo (7) và Hình 12, thời gian chạy thường sẽ thấp hơn nhiều so với $N^{1/4}$.

Cho $f(x)$ là một đa thức bất kỳ với hệ số nguyên, và xét hai dãy được định nghĩa bởi
$$x_0 = y_0 = A; \qquad x_{m+1} = f(x_m) \bmod N, \qquad y_{m+1} = f(y_m) \bmod p, \tag{10}$$
trong đó $p$ là một thừa số nguyên tố bất kỳ của $N$. Suy ra rằng
$$y_m = x_m \bmod p, \qquad \text{với } m \ge 1. \tag{11}$$
Bây giờ bài tập 3.1–7 chỉ ra rằng ta sẽ có $y_m = y_{\ell(m)-1}$ với một $m \ge 1$ nào đó, trong đó $\ell(m)$ là lũy thừa lớn nhất của $2$ nhỏ hơn hoặc bằng $m$. Như vậy $x_m - x_{\ell(m)-1}$ sẽ là một bội của $p$. Hơn nữa, nếu $f(y) \bmod p$ hoạt động như một ánh xạ ngẫu nhiên từ tập hợp $\{0, 1, \ldots, p - 1\}$ vào chính nó, bài tập 3.1–12 chỉ ra rằng giá trị trung bình của số $m$ nhỏ nhất như vậy sẽ có cấp $\sqrt{p}$. Thật vậy, bài tập 4 dưới đây chỉ ra rằng giá trị trung bình này đối với các ánh xạ ngẫu nhiên nhỏ hơn $1.625\,Q(p)$, trong đó hàm $Q(p) \approx \sqrt{\pi p/2}$ đã được định nghĩa ở Mục 1.2.11.3. Nếu các ước số nguyên tố khác nhau của $N$ tương ứng với các giá trị khác nhau của $m$ (như gần như chắc chắn sẽ xảy ra khi $N$ lớn), ta sẽ có thể tìm thấy chúng bằng cách tính $\gcd(x_m - x_{\ell(m)-1}, N)$ với $m = 1, 2, 3, \ldots$, cho đến khi phần dư chưa phân tích là số nguyên tố. Pollard gọi kỹ thuật của mình là "phương pháp rho", bởi vì một dãy tuần hoàn kể từ một lúc nào đó như $y_0, y_1, \ldots$ gợi nhớ đến chữ cái Hy Lạp $\rho$.

Từ lý thuyết trong Chương 3, ta biết rằng một đa thức tuyến tính $f(x) = ax + c$ sẽ không đủ ngẫu nhiên cho mục đích của chúng ta. Trường hợp đơn giản tiếp theo là đa thức bậc hai, chẳng hạn $f(x) = x^2 + 1$. Ta không *biết* chắc rằng hàm này đủ ngẫu nhiên, nhưng sự thiếu hiểu biết của chúng ta có xu hướng ủng hộ giả thuyết về tính ngẫu nhiên, và các thử nghiệm thực nghiệm cho thấy hàm $f$ này thực sự hoạt động về cơ bản đúng như dự đoán. Trên thực tế, $f$ có lẽ còn *tốt hơn* một chút so với ngẫu nhiên, vì $x^2 + 1$ chỉ nhận $\frac{1}{2}(p + 1)$ giá trị phân biệt $\bmod p$. Do đó quy trình sau đây là hợp lý:

**Thuật toán B** (*Phân tích ra thừa số bằng phương pháp rho*). Thuật toán này xuất ra các thừa số nguyên tố của một số nguyên cho trước $N \ge 2$, với xác suất cao, mặc dù vẫn có khả năng nó sẽ thất bại.

- **B1.** [Khởi tạo.] Đặt $x \leftarrow 5$, $x' \leftarrow 2$, $k \leftarrow 1$, $l \leftarrow 1$, $n \leftarrow N$. (Trong suốt thuật toán này, $n$ là phần chưa phân tích của $N$, và các biến $x$ và $x'$ biểu diễn các đại lượng $x_m \bmod n$ và $x_{\ell(m)-1} \bmod n$ trong (10), với $f(x) = x^2 + 1$, $A = 2$, $l = \ell(m)$, và $k = 2l - m$.)
- **B2.** [Kiểm tra tính nguyên tố.] Nếu $n$ là số nguyên tố (xem thảo luận bên dưới), xuất ra $n$; thuật toán kết thúc.
- **B3.** [Tìm thấy thừa số?] Đặt $g \leftarrow \gcd(x' - x, n)$. Nếu $g = 1$, chuyển tiếp sang bước B4; ngược lại xuất ra $g$. Bây giờ nếu $g = n$, thuật toán kết thúc (và nó đã thất bại, bởi vì

<!-- [Vol. 2 | Book Page 386 | PDF Page 398] -->
  ta biết rằng $n$ không phải là số nguyên tố). Ngược lại, đặt $n \leftarrow n/g$, $x \leftarrow x \bmod n$, $x' \leftarrow x' \bmod n$, và quay lại bước B2. (Lưu ý rằng $g$ có thể không phải là số nguyên tố; điều này cần được kiểm tra. Trong trường hợp hiếm hoi khi $g$ không phải là số nguyên tố, các thừa số nguyên tố của nó sẽ không thể xác định được bằng thuật toán này.)
- **B4.** [Tiến lên.] Đặt $k \leftarrow k - 1$. Nếu $k = 0$, đặt $x' \leftarrow x$, $l \leftarrow 2l$, $k \leftarrow l$. Đặt $x \leftarrow (x^2 + 1) \bmod n$ và quay lại B3. $\blacksquare$

Để làm ví dụ cho Thuật toán B, chúng ta hãy thử phân tích lại $N = 25852$. Lần thực thi thứ ba của bước B3 sẽ xuất ra $g = 4$ (không phải là số nguyên tố). Sau sáu bước lặp nữa, thuật toán tìm thấy thừa số $g = 23$. Thuật toán B chưa thể hiện được sự vượt trội trong ví dụ này, nhưng tất nhiên nó được thiết kế để phân tích các số *lớn*. Thuật toán A mất nhiều thời gian hơn hẳn để tìm các thừa số nguyên tố lớn, nhưng không gì đánh bại được nó khi nói đến việc loại bỏ các thừa số nhỏ. Trong thực tế, ta nên chạy Thuật toán A một lúc trước khi chuyển sang Thuật toán B.

Ta có thể hình dung rõ hơn về sức mạnh của Thuật toán B bằng cách xét mười số nguyên tố lớn nhất có sáu chữ số. Số bước lặp, $m(p)$, mà Thuật toán B cần để tìm ra thừa số $p$ được cho trong bảng sau:
$$\begin{array}{rcccccccccc}
p = & 999863 & 999883 & 999907 & 999917 & 999931 & 999953 & 999959 & 999961 & 999979 & 999983 \\
m(p) = & 276 & 409 & 2106 & 1561 & 1593 & 1091 & 474 & 1819 & 395 & 814
\end{array}$$
Các thử nghiệm chỉ ra rằng $m(p)$ có giá trị trung bình vào khoảng $2\sqrt{p}$, và nó không bao giờ vượt quá $12\sqrt{p}$ khi $p < 1000000$. Giá trị lớn nhất của $m(p)$ với $p < 10^6$ là $m(874771) = 7685$; và giá trị lớn nhất của $m(p)/\sqrt{p}$ xảy ra khi $p = 290047$, $m(p) = 6251$. Theo các kết quả thực nghiệm này, hầu hết mọi số có $12$ chữ số đều có thể được phân tích ra thừa số với ít hơn $2000$ bước lặp của Thuật toán B (so với khoảng $75{,}000$ phép chia trong Thuật toán A).

Các phép toán tốn thời gian trong mỗi bước lặp của Thuật toán B là phép nhân và phép chia độ chính xác bội ở bước B4, cùng phép tính gcd ở bước B3. Kỹ thuật "nhân Montgomery" (bài tập 4.3.1–41) sẽ giúp tăng tốc việc này. Hơn nữa, nếu phép tính gcd chậm, Pollard đề nghị tăng tốc độ bằng cách tích lũy tích $\bmod n$ của, chẳng hạn, mười giá trị $(x' - x)$ liên tiếp trước khi lấy mỗi gcd; điều này thay thế $90$ phần trăm số phép toán gcd bằng một phép nhân đơn lẻ $\bmod N$ trong khi chỉ làm tăng nhẹ khả năng thất bại. Ông cũng đề nghị bắt đầu với $m = q$ thay vì $m = 1$ ở bước B1, trong đó $q$ chẳng hạn bằng một phần mười số bước lặp mà bạn dự định sử dụng.

Trong những trường hợp hiếm hoi khi xảy ra thất bại đối với $N$ lớn, ta có thể thử sử dụng $f(x) = x^2 + c$ với một $c \ne 0$ hoặc $1$ nào đó. Giá trị $c = -2$ cũng nên tránh, vì hệ thức truy hồi $x_{m+1} = x_m^2 - 2$ có các nghiệm dạng $x_m = r^{2^m} + r^{-2^m}$. Các giá trị khác của $c$ dường như không dẫn đến những mối quan hệ đơn giản $\bmod p$, và tất cả chúng đều sẽ hoạt động tốt khi được dùng với các giá trị khởi đầu thích hợp.

Richard Brent đã sử dụng một biến thể của Thuật toán B để khám phá ra thừa số nguyên tố $1238926361552897$ của $2^{256} + 1$. [Xem *Math. Comp.* **36** (1981), 627–630; **38** (1982), 253–255.]

**Phương pháp Fermat.** Một cách tiếp cận khác cho bài toán phân tích ra thừa số, được Pierre de Fermat sử dụng vào năm 1643, phù hợp để tìm các thừa số lớn hơn là các thừa số nhỏ.

<!-- [Vol. 2 | Book Page 387 | PDF Page 399] -->
[Mô tả gốc của Fermat về phương pháp của ông, được dịch sang tiếng Anh, có thể được tìm thấy trong bộ sách đồ sộ của L. E. Dickson, *History of the Theory of Numbers* **1** (Carnegie Inst. of Washington, 1919), 357.]

Giả sử rằng $N = uv$, trong đó $u \le v$. Cho các mục đích thực tế, ta có thể giả sử rằng $N$ là số lẻ; điều này có nghĩa là $u$ và $v$ đều lẻ, và ta có thể đặt
$$\begin{aligned}
x &= (u + v)/2, & y &= (v - u)/2, \tag{12} \\
N &= x^2 - y^2, & 0 &\le y < x \le N. \tag{13}
\end{aligned}$$
Phương pháp của Fermat bao gồm việc tìm kiếm một cách có hệ thống các giá trị của $x$ và $y$ thỏa mãn Phương trình (13). Thuật toán sau đây cho thấy nhờ đó việc phân tích ra thừa số có thể được thực hiện *mà không cần dùng bất kỳ phép chia nào* như thế nào:

**Thuật toán C** (*Phân tích ra thừa số bằng phép cộng và phép trừ*). Cho một số lẻ $N$, thuật toán này xác định thừa số lớn nhất của $N$ nhỏ hơn hoặc bằng $\sqrt{N}$.

- **C1.** [Khởi tạo.] Đặt $x \leftarrow 2\lfloor\sqrt{N}\,\rfloor + 1$, $y \leftarrow 1$, $r \leftarrow \lfloor\sqrt{N}\,\rfloor^2 - N$. (Trong suốt thuật toán này $x, y, r$ tương ứng với $2x + 1$, $2y + 1$, $x^2 - y^2 - N$ khi ta tìm kiếm một nghiệm cho (13); ta sẽ có $|r| < x$ và $y < x$.)
- **C2.** [Xong chưa?] Nếu $r = 0$, thuật toán kết thúc; ta có
$$N = \bigl((x - y)/2\bigr)\bigl((x + y - 2)/2\bigr),$$
và $(x - y)/2$ là thừa số lớn nhất của $N$ nhỏ hơn hoặc bằng $\sqrt{N}$.
- **C3.** [Tăng bước $x$.] Đặt $r \leftarrow r + x$ và $x \leftarrow x + 2$.
- **C4.** [Tăng bước $y$.] Đặt $r \leftarrow r - y$ và $y \leftarrow y + 2$.
- **C5.** [Kiểm tra $r$.] Quay lại bước C3 nếu $r > 0$, ngược lại quay về C2. $\blacksquare$

Độc giả có thể sẽ thấy thú vị khi tự tìm bằng tay các thừa số của $377$, sử dụng thuật toán này. Số bước cần thiết để tìm các thừa số $u$ và $v$ của $N = uv$ về cơ bản tỷ lệ thuận với $(x + y - 2)/2 - \lfloor\sqrt{N}\,\rfloor = v - \lfloor\sqrt{N}\,\rfloor$; đây tất nhiên có thể là một con số rất lớn, mặc dù mỗi bước có thể được thực hiện rất nhanh trên hầu hết các máy tính. Một cải tiến chỉ đòi hỏi $O(N^{1/3})$ phép toán trong trường hợp xấu nhất đã được phát triển bởi R. S. Lehman [*Math. Comp.* **28** (1974), 637–646].

Gọi Thuật toán C là "phương pháp Fermat" thì không hoàn toàn chính xác, vì Fermat đã sử dụng một cách tiếp cận tinh gọn hơn đôi chút. Vòng lặp chính của Thuật toán C khá nhanh trên máy tính, nhưng lại không mấy phù hợp để tính tay. Fermat thực ra không duy trì giá trị chạy của $y$; ông nhìn vào $x^2 - N$ và đoán xem đại lượng này có phải là một số chính phương hay không bằng cách nhìn vào các chữ số có trọng số thấp nhất của nó. (Hai chữ số cuối cùng của một số chính phương phải là $00$, $e1$, $e4$, $25$, $o6$, hoặc $e9$, trong đó $e$ là một chữ số chẵn và $o$ là một chữ số lẻ.) Do đó ông đã tránh được các phép toán của các bước C4 và C5, thay thế chúng bằng việc thỉnh thoảng xác định rằng một số nào đó không phải là số chính phương.

Phương pháp nhìn vào các chữ số ngoài cùng bên phải của Fermat tất nhiên có thể được tổng quát hóa bằng cách sử dụng các modulo khác. Để cho rõ ràng, giả sử rằng $N = 8616460799$, một con số

<!-- [Vol. 2 | Book Page 388 | PDF Page 400] -->
mà ý nghĩa lịch sử của nó được giải thích bên dưới, và hãy xét bảng sau đây:
$$\begin{array}{rlll}
m & \text{nếu } x \bmod m \text{ là} & \text{thì } x^2 \bmod m \text{ là} & \text{và } (x^2 - N) \bmod m \text{ là} \\[2pt]
3 & 0, 1, 2 & 0, 1, 1 & 1, 2, 2 \\
5 & 0, 1, 2, 3, 4 & 0, 1, 4, 4, 1 & 1, 2, 0, 0, 2 \\
7 & 0, 1, 2, 3, 4, 5, 6 & 0, 1, 4, 2, 2, 4, 1 & 5, 6, 2, 0, 0, 2, 6 \\
8 & 0, 1, 2, 3, 4, 5, 6, 7 & 0, 1, 4, 1, 0, 1, 4, 1 & 1, 2, 5, 2, 1, 2, 5, 2 \\
11 & 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 & 0, 1, 4, 9, 5, 3, 3, 5, 9, 4, 1 & 10, 0, 3, 8, 4, 2, 2, 4, 8, 3, 0
\end{array}$$
Nếu $x^2 - N$ là một số chính phương $y^2$, nó phải có thặng dư $\bmod m$ nhất quán với sự kiện này, đối với mọi $m$. Ví dụ, nếu $N = 8616460799$ và $x \bmod 3 \ne 0$, thì $(x^2 - N) \bmod 3 = 2$, nên $x^2 - N$ không thể là số chính phương; do đó $x$ phải là bội của $3$ bất cứ khi nào $N = x^2 - y^2$. Thật vậy, bảng trên cho ta biết rằng
$$\begin{aligned}
x \bmod 3\phantom{1} &= 0; \\
x \bmod 5\phantom{1} &= 0, 2, \text{ hoặc } 3; \\
x \bmod 7\phantom{1} &= 2, 3, 4, \text{ hoặc } 5; \\
x \bmod 8\phantom{1} &= 0 \text{ hoặc } 4 \text{ (do đó } x \bmod 4 = 0\text{)}; \\
x \bmod 11 &= 1, 2, 4, 7, 9, \text{ hoặc } 10.
\end{aligned} \tag{14}$$
Điều này thu hẹp đáng kể phạm vi tìm kiếm $x$. Chẳng hạn, $x$ phải là bội của $12$. Ta phải có $x \ge \lceil\sqrt{N}\,\rceil = 92825$, và bội số nhỏ nhất như vậy của $12$ là $92832$. Giá trị này có các thặng dư $(2, 5, 3)$ tương ứng theo modulo $(5, 7, 11)$, nên nó không thỏa mãn (14) đối với modulo $11$. Tăng $x$ thêm $12$ làm thay đổi thặng dư $\bmod 5$ thêm $2$, $\bmod 7$ thêm $5$, và $\bmod 11$ thêm $1$; vì vậy dễ thấy rằng giá trị đầu tiên của $x \ge 92825$ thỏa mãn tất cả các điều kiện trong (14) là $x = 92880$. Bây giờ $92880^2 - N = 10233601$, và phương pháp tính căn bậc hai trên giấy nháp cho ta biết rằng $10233601 = 3199^2$ quả thực là một số chính phương. Do đó ta đã tìm được nghiệm mong muốn $x = 92880$, $y = 3199$, và phép phân tích ra thừa số là
$$8616460799 = (x - y)(x + y) = 89681 \cdot 96079.$$

Giá trị này của $N$ rất thú vị bởi vì nhà kinh tế học và logic học người Anh W. S. Jevons đã giới thiệu nó như sau trong một cuốn sách nổi tiếng: "Cho hai số bất kỳ, bằng một quá trình đơn giản và không thể sai sót, ta có thể tìm được tích của chúng, nhưng lại là một chuyện hoàn toàn khác khi cho trước một số lớn và phải xác định các thừa số của nó. Liệu độc giả có thể cho biết hai số nào nhân với nhau sẽ tạo ra số $8{,}616{,}460{,}799$ hay không? Tôi nghĩ rằng khó có ai ngoài bản thân tôi sẽ bao giờ biết được." [*The Principles of Science* (Macmillan, 1874), Chương 7.] Tuy nhiên, chúng ta vừa thấy rằng Fermat có thể phân tích được $N$ ra thừa số trong chưa đầy $10$ phút, ngay trên mặt sau của một chiếc phong bì! Luận điểm chính của Jevons về độ khó của việc phân tích ra thừa số so với việc nhân là hoàn toàn xác đáng, nhưng chỉ khi ta lập tích của những số không nằm quá gần nhau như vậy.

Thay cho các modulo được xét trong (14), ta có thể sử dụng các lũy thừa bất kỳ của các số nguyên tố phân biệt. Ví dụ, nếu sử dụng $25$ thay cho $5$, ta sẽ thấy rằng các giá trị được phép duy nhất của $x \bmod 25$ là $0, 5, 7, 10, 15, 18$, và $20$. Điều này cung cấp nhiều thông tin hơn (14). Tổng quát, ta sẽ thu được nhiều thông tin hơn theo modulo $p^2$ so với theo modulo $p$, đối với các số nguyên tố lẻ $p$, bất cứ khi nào $x^2 - N \equiv 0$ (modulo $p$) có nghiệm $x$.

<!-- [Vol. 2 | Book Page 389 | PDF Page 401] -->
Phương pháp modulo vừa sử dụng được gọi là một *quy trình sàng* (sieve procedure), vì ta có thể hình dung việc cho tất cả các số nguyên đi qua một "cái sàng" mà chỉ những giá trị có $x \bmod 3 = 0$ mới lọt qua, sau đó lại sàng tiếp những số này qua một cái sàng khác chỉ cho phép các số có $x \bmod 5 = 0, 2$, hoặc $3$ đi qua, v.v. Bản thân mỗi cái sàng sẽ loại bỏ khoảng một nửa số giá trị còn lại (xem bài tập 6); và khi ta sàng theo các modulo nguyên tố cùng nhau từng đôi một, mỗi cái sàng sẽ độc lập với các cái sàng khác nhờ định lý thặng dư Trung Hoa (Định lý 4.3.2C). Vì vậy, nếu ta sàng theo khoảng $30$ số nguyên tố khác nhau, thì cứ trong mỗi $2^{30}$ giá trị chỉ có khoảng một giá trị cần phải được kiểm tra xem $x^2 - N$ có phải là một số chính phương $y^2$ hay không.

**Thuật toán D** (*Phân tích ra thừa số bằng sàng*). Cho một số lẻ $N$, thuật toán này xác định thừa số lớn nhất của $N$ nhỏ hơn hoặc bằng $\sqrt{N}$. Quy trình sử dụng các modulo $m_1, m_2, \ldots, m_r$ nguyên tố cùng nhau từng đôi một và nguyên tố cùng nhau với $N$. Ta giả sử rằng ta có quyền truy cập vào $r$ *bảng sàng* $S[i, j]$ với $0 \le j < m_i$, $1 \le i \le r$, trong đó
$$S[i, j] = \bigl[j^2 - N \equiv y^2 \text{ (modulo $m_i$) có nghiệm } y\bigr].$$

- **D1.** [Khởi tạo.] Đặt $x \leftarrow \lceil\sqrt{N}\,\rceil$, và đặt $k_i \leftarrow (-x) \bmod m_i$ với $1 \le i \le r$. (Trong suốt thuật toán này, các biến chỉ số $k_1, k_2, \ldots, k_r$ sẽ được đặt sao cho $k_i = (-x) \bmod m_i$.)
- **D2.** [Sàng.] Nếu $S[i, k_i] = 1$ với $1 \le i \le r$, chuyển sang bước D4.
- **D3.** [Tăng bước $x$.] Đặt $x \leftarrow x + 1$, và đặt $k_i \leftarrow (k_i - 1) \bmod m_i$ với $1 \le i \le r$. Quay lại bước D2.
- **D4.** [Kiểm tra $x^2 - N$.] Đặt $y \leftarrow \lfloor\sqrt{x^2 - N}\,\rfloor$ hoặc $\lceil\sqrt{x^2 - N}\,\rceil$. Nếu $y^2 = x^2 - N$, thì $(x - y)$ là thừa số mong muốn, và thuật toán kết thúc. Ngược lại quay về bước D3. $\blacksquare$

Có một số cách để làm cho quy trình này chạy nhanh. Ví dụ, ta đã thấy rằng nếu $N \bmod 3 = 2$, thì $x$ phải là bội của $3$; ta có thể đặt $x = 3x'$, và sử dụng một cái sàng khác tương ứng với $x'$, giúp tăng tốc độ lên gấp ba lần. Nếu $N \bmod 9 = 1, 4$, hoặc $7$, thì $x$ phải đồng dư tương ứng với $\pm 1$, $\pm 2$, hoặc $\pm 4$ (modulo $9$); do đó ta chạy hai cái sàng (một cho $x'$ và một cho $x''$, trong đó $x = 9x' + a$ và $x = 9x'' - a$) để tăng tốc độ lên gấp $4\frac{1}{2}$ lần. Nếu $N \bmod 4 = 3$, thì $x \bmod 4$ đã biết và tốc độ được tăng thêm một hệ số là $4$; trong trường hợp kia, khi $N \bmod 4 = 1$, $x$ phải là số lẻ nên tốc độ có thể được nhân đôi. Một cách khác để nhân đôi tốc độ của thuật toán (với cái giá phải trả là không gian lưu trữ) là kết hợp từng cặp modulo, sử dụng $m_{r-k} m_k$ thay cho $m_k$ với $1 \le k < \frac{1}{2}r$.

Một phương pháp thậm chí còn quan trọng hơn để tăng tốc Thuật toán D là sử dụng các phép toán Boole có trên hầu hết các máy tính nhị phân. Chẳng hạn, ta hãy giả sử rằng `MIX` là một máy tính nhị phân với $30$ bit mỗi từ nhớ. Các bảng $S[i, k_i]$ có thể được lưu trong bộ nhớ với một bit cho mỗi mục; như vậy $30$ giá trị có thể được lưu trữ trong một từ nhớ duy nhất. Phép toán `AND`, vốn thay thế bit thứ $k$ của thanh ghi tích lũy bằng số không nếu bit thứ $k$ của một từ nhớ được chỉ định trong bộ nhớ bằng không, với $1 \le k \le 30$, có thể được sử dụng để xử lý $30$ giá trị của $x$ cùng một lúc! Để thuận tiện,

<!-- [Vol. 2 | Book Page 390 | PDF Page 402] -->
ta có thể tạo ra nhiều bản sao của các bảng $S[i, j]$ sao cho các mục bảng của $m_i$ bao gồm $\operatorname{lcm}(m_i, 30)$ bit; khi đó các bảng sàng cho mỗi modulo sẽ lấp đầy một số nguyên lần các từ nhớ. Dưới những giả thiết này, $30$ lần thực thi vòng lặp chính trong Thuật toán D tương đương với đoạn mã có dạng sau:
```mixal
D2  LD1   K1      rI1 <- k'_1.
    LDA   S1,1    rA <- S'[1, rI1].
    DEC1  1       rI1 <- rI1 - 1.
    J1NN  *+2
    INC1  M1      Nếu rI1 < 0, đặt rI1 <- rI1 + lcm(m_1, 30).
    ST1   K1      k'_1 <- rI1.
    LD1   K2      rI1 <- k'_2.
    AND   S2,1    rA <- rA ^ S'[2, rI1].
    DEC1  1       rI1 <- rI1 - 1.
    J1NN  *+2
    INC1  M2      Nếu rI1 < 0, đặt rI1 <- rI1 + lcm(m_2, 30).
    ST1   K2      k'_2 <- rI1.
    LD1   K3      rI1 <- k'_3.
    ...           (m_3 đến m_r tương tự như m_2)
    ST1   Kr      k'_r <- rI1.
    INCX  30      x <- x + 30.
    JAZ   D2      Lặp lại nếu tất cả đều bị sàng loại.  ■
```
Số chu kỳ cho $30$ bước lặp về cơ bản là $2 + 8r$; nếu $r = 11$, điều này có nghĩa là có ba chu kỳ được sử dụng trong mỗi bước lặp, giống hệt như trong Thuật toán C, mà Thuật toán C lại phải thực hiện nhiều hơn $y = \frac{1}{2}(v - u)$ bước lặp.

Nếu các mục bảng cho $m_i$ không vừa khít một số nguyên lần các từ nhớ, sẽ cần phải dịch bit thêm cho các mục bảng ở mỗi bước lặp để căn chỉnh các bit cho đúng. Điều này sẽ làm tăng thêm khá nhiều mã lệnh vào vòng lặp chính và có lẽ sẽ làm cho chương trình quá chậm để cạnh tranh với Thuật toán C trừ khi $v/u \le 100$ (xem bài tập 7).

Các quy trình sàng có thể được áp dụng cho nhiều bài toán khác nhau, không nhất thiết phải liên quan nhiều đến số học. Một bài tổng quan về các kỹ thuật này đã được biên soạn bởi Marvin C. Wunderlich, *JACM* **14** (1967), 10–19.

F. W. Lawrence đã đề xuất việc chế tạo các cỗ máy sàng chuyên dụng để phân tích ra thừa số vào thế kỷ 19 [*Quart. J. of Pure and Applied Math.* **28** (1896), 285–311], và E. O. Carissan đã hoàn thành một thiết bị như vậy với $14$ modulo vào năm 1919. [Xem Shallit, Williams, và Morain, *Math. Intelligencer* **17**, 3 (1995), 41–47, để biết câu chuyện thú vị về cách chiếc máy sàng thất lạc từ lâu của Carissan được tìm thấy lại và bảo tồn cho hậu thế.] D. H. Lehmer và các cộng sự của ông đã chế tạo và sử dụng nhiều thiết bị sàng khác nhau trong giai đoạn 1926–1989, bắt đầu bằng xích xe đạp và sau đó sử dụng tế bào quang điện cùng các loại công nghệ khác; xem, chẳng hạn, *AMM* **40** (1933), 401–406. Máy sàng dây trễ điện tử (electronic delay-line sieve) của Lehmer, bắt đầu hoạt động vào năm 1965, xử lý một triệu số mỗi giây. Đến năm 1995, người ta đã có thể chế tạo một cỗ máy sàng được $6144$ triệu số mỗi giây, thực hiện $256$ bước lặp của các bước D2 và D3 trong khoảng $5.2$ nano giây [xem Lukes, Patterson, và Williams, *Nieuw Archief voor Wiskunde* (4) **13** (1995),

<!-- [Vol. 2 | Book Page 391 | PDF Page 403] -->
113–139]. Một cách khác để phân tích ra thừa số bằng sàng đã được D. H. và Emma Lehmer mô tả trong *Math. Comp.* **28** (1974), 625–635.

**Kiểm tra tính nguyên tố.** Không có thuật toán nào mà chúng ta đã thảo luận từ đầu đến giờ là một cách hiệu quả để xác định xem một số lớn $n$ có phải là số nguyên tố hay không. May mắn thay, có những phương pháp khác sẵn dùng để giải quyết câu hỏi này; các kỹ thuật hiệu quả đã được phát minh bởi É. Lucas và những người khác, đáng chú ý là D. H. Lehmer [xem *Bull. Amer. Math. Soc.* **33** (1927), 327–340].

Theo định lý Fermat (Định lý 1.2.4F), ta có
$$x^{p-1} \bmod p = 1$$
bất cứ khi nào $p$ là số nguyên tố và $x$ không phải là bội của $p$. Hơn nữa, có những cách hiệu quả để tính $x^{n-1} \bmod n$, chỉ đòi hỏi $O(\log n)$ phép toán nhân $\bmod n$. (Chúng ta sẽ nghiên cứu chúng ở Mục 4.6.3 bên dưới.) Do đó, ta thường có thể xác định được rằng $n$ *không* phải là số nguyên tố khi hệ thức này không thỏa mãn.

Ví dụ, Fermat từng kiểm chứng rằng các số $2^1 + 1$, $2^2 + 1$, $2^4 + 1$, $2^8 + 1$, và $2^{16} + 1$ là các số nguyên tố. Trong một bức thư gửi Mersenne viết năm 1640, Fermat đã phỏng đoán rằng $2^{2^n} + 1$ luôn là số nguyên tố, nhưng nói rằng ông không thể xác định chắc chắn liệu số $4294967297 = 2^{32} + 1$ có phải là số nguyên tố hay không. Cả Fermat lẫn Mersenne đều chưa bao giờ giải quyết được bài toán này, mặc dù họ hoàn toàn có thể làm điều đó như sau: Số $3^{2^{32}} \bmod (2^{32} + 1)$ có thể được tính bằng cách thực hiện $32$ phép bình phương modulo $2^{32} + 1$, và kết quả là $3029026160$; do đó (theo chính định lý của Fermat, mà ông đã khám phá ra trong cùng năm 1640!) số $2^{32} + 1$ *không* phải là số nguyên tố. Lập luận này hoàn toàn không cho chúng ta biết chút gì về việc các thừa số là gì, nhưng nó trả lời được câu hỏi của Fermat.

Định lý Fermat là một phép thử mạnh mẽ để chỉ ra tính không nguyên tố của một số cho trước. Khi $n$ không phải là số nguyên tố, ta luôn có thể tìm được một giá trị $x < n$ sao cho $x^{n-1} \bmod n \ne 1$; kinh nghiệm cho thấy rằng, trên thực tế, một giá trị như vậy hầu như luôn có thể được tìm thấy rất nhanh. Có một số giá trị hiếm gặp của $n$ mà tại đó $x^{n-1} \bmod n$ thường xuyên bằng đơn vị, dù điều đó có vẻ thừa thãi, khi $n$ có một thừa số nhỏ hơn $\sqrt[3]{n}$; xem bài tập 9.

Cùng phương pháp đó có thể được mở rộng để chứng minh rằng một số nguyên tố lớn $n$ thực sự *là* số nguyên tố, bằng cách sử dụng ý tưởng sau đây: *Nếu có một số $x$ mà cấp của $x$ modulo $n$ bằng $n - 1$, thì $n$ là số nguyên tố.* (Cấp của $x$ modulo $n$ là số nguyên dương nhỏ nhất $k$ sao cho $x^k \bmod n = 1$; xem Mục 3.2.1.2.) Bởi vì điều kiện này hàm ý rằng các số $x^1 \bmod n$, $\ldots$, $x^{n-1} \bmod n$ là phân biệt và nguyên tố cùng nhau với $n$, nên chúng ắt phải là các số $1, 2, \ldots, n - 1$ theo một thứ tự nào đó; như vậy $n$ không có ước số thực sự nào. Nếu $n$ là số nguyên tố, một số $x$ như vậy (được gọi là một *căn nguyên thủy* của $n$) sẽ luôn tồn tại; xem bài tập 3.2.1.2–16. Trên thực tế, các căn nguyên thủy có khá nhiều. Có $\varphi(n - 1)$ căn nguyên thủy như vậy, và đây là một con số khá lớn, vì $n/\varphi(n - 1) = O(\log\log n)$.

Không cần thiết phải tính $x^k \bmod n$ với mọi $k \le n - 1$ để xác định xem cấp của $x$ có bằng $n - 1$ hay không. Cấp của $x$ sẽ bằng $n - 1$ khi và chỉ khi
- i) $x^{n-1} \bmod n = 1$;
- ii) $x^{(n-1)/p} \bmod n \ne 1$ với mọi số nguyên tố $p$ chia hết $n - 1$.

<!-- [Vol. 2 | Book Page 392 | PDF Page 404] -->
Bởi vì $x^s \bmod n = 1$ khi và chỉ khi $s$ là một bội của cấp của $x$ modulo $n$. Nếu hai điều kiện trên thỏa mãn, và nếu $k$ là cấp của $x$ modulo $n$, thì ta biết rằng $k$ là một ước số của $n - 1$, nhưng không phải là ước số của $(n - 1)/p$ với bất kỳ thừa số nguyên tố $p$ nào của $n - 1$; khả năng duy nhất còn lại là $k = n - 1$. Điều này hoàn tất chứng minh rằng các điều kiện (i) và (ii) là đủ để thiết lập tính nguyên tố của $n$.

Bài tập 10 chỉ ra rằng trên thực tế ta có thể sử dụng các giá trị khác nhau của $x$ cho mỗi số nguyên tố $p$, và $n$ vẫn sẽ là số nguyên tố. Ta có thể giới hạn việc xem xét ở các giá trị nguyên tố của $x$, vì cấp của $uv$ modulo $n$ chia hết bội số chung nhỏ nhất của các cấp của $u$ và $v$ theo bài tập 3.2.1.2–15. Các điều kiện (i) và (ii) có thể được kiểm tra một cách hiệu quả bằng cách sử dụng các phương pháp tính nhanh lũy thừa của các số được thảo luận trong Mục 4.6.3. Nhưng ta cần phải biết các thừa số nguyên tố của $n - 1$, vì vậy ta có một tình huống thú vị trong đó việc phân tích $n$ ra thừa số phụ thuộc vào việc phân tích $n - 1$.

**Một ví dụ.** Việc nghiên cứu một phép phân tích số lớn tương đối điển hình sẽ giúp củng cố những ý tưởng mà chúng ta đã thảo luận cho đến nay. Chúng ta hãy thử tìm các thừa số nguyên tố của $2^{214} + 1$, một số có $65$ chữ số. Việc phân tích ra thừa số có thể được bắt đầu với một chút nhãn quan tinh tường nếu ta nhận thấy rằng
$$2^{214} + 1 = (2^{107} - 2^{54} + 1)(2^{107} + 2^{54} + 1); \tag{15}$$
đây là một trường hợp đặc biệt của phép phân tích $4x^4 + 1 = (2x^2 + 2x + 1)(2x^2 - 2x + 1)$, mà Euler đã gửi cho Goldbach vào năm 1742 [P. H. Fuss, *Correspondance Math. et Physique* **1** (1843), 145]. Bài toán bây giờ quy về việc khảo sát từng thừa số $33$ chữ số trong (15).

Một chương trình máy tính dễ dàng phát hiện ra rằng $2^{107} - 2^{54} + 1 = 5 \cdot 857 \cdot n_0$, trong đó
$$n_0 = 37866809061660057264219253397 \tag{16}$$
là một số có $29$ chữ số không có thừa số nguyên tố nào nhỏ hơn $1000$. Một phép tính độ chính xác bội sử dụng Thuật toán 4.6.3A chỉ ra rằng
$$3^{n_0-1} \bmod n_0 = 1,$$
nên ta nghi ngờ rằng $n_0$ là số nguyên tố. Chắc chắn là không thể chứng minh $n_0$ là số nguyên tố bằng cách thử khoảng $10$ triệu triệu ước số tiềm năng, nhưng phương pháp thảo luận ở trên mang lại một phép kiểm tra khả thi cho tính nguyên tố: Mục tiêu tiếp theo của chúng ta là phân tích $n_0 - 1$ ra thừa số. Không mấy khó khăn, máy tính của chúng ta sẽ cho biết rằng
$$n_0 - 1 = 2 \cdot 2 \cdot 19 \cdot 107 \cdot 353 \cdot n_1, \qquad n_1 = 13191270754108226049301.$$
Ở đây $3^{n_1-1} \bmod n_1 \ne 1$, nên $n_1$ không phải là số nguyên tố; bằng cách tiếp tục Thuật toán A hoặc Thuật toán B ta thu được một thừa số khác,
$$n_1 = 91813 \cdot n_2, \qquad n_2 = 143675413657196977.$$
Lần này $3^{n_2-1} \bmod n_2 = 1$, nên ta sẽ cố gắng chứng minh rằng $n_2$ là số nguyên tố. Loại bỏ các thừa số $< 1000$ cho ta $n_2 - 1 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 3 \cdot 3 \cdot 547 \cdot n_3$, trong đó $n_3 = 1824032775457$. Vì $3^{n_3-1} \bmod n_3 \ne 1$, ta biết rằng $n_3$ là hợp số, và Thuật toán A tìm ra $n_3 = 1103 \cdot n_4$, trong đó $n_4 = 1653701519$. Số $n_4$ hoạt động giống như một số nguyên tố (nghĩa là $3^{n_4-1} \bmod n_4 = 1$), nên ta tính
$$n_4 - 1 = 2 \cdot 7 \cdot 19 \cdot 23 \cdot 137 \cdot 1973.$$

<!-- [Vol. 2 | Book Page 393 | PDF Page 405] -->
Tốt lắm; đây là phép phân tích hoàn chỉnh đầu tiên của chúng ta. Bây giờ ta đã sẵn sàng quay lui (backtrack) về bài toán con trước đó, chứng minh rằng $n_4$ là số nguyên tố. Sử dụng quy trình được gợi ý bởi bài tập 10, ta tính các giá trị sau:
$$\begin{array}{cccc}
x & p & x^{(n_4-1)/p} \bmod n_4 & x^{n_4-1} \bmod n_4 \\[2pt]
2 & 2 & 1 & (1) \\
2 & 7 & 766408626 & (1) \\
2 & 19 & 332952683 & (1) \\
2 & 23 & 1154237810 & (1) \\
2 & 137 & 373782186 & (1) \\
2 & 1973 & 490790919 & (1) \\
3 & 2 & 1 & (1) \\
5 & 2 & 1 & (1) \\
7 & 2 & 1653701518 & 1
\end{array} \tag{17}$$
(Ở đây "$(1)$" có nghĩa là kết quả bằng $1$ không cần phải tính vì có thể suy ra từ các phép tính trước đó.) Như vậy $n_4$ là số nguyên tố, và $n_2 - 1$ đã được phân tích hoàn toàn ra thừa số. Một phép tính tương tự chỉ ra rằng $n_2$ là số nguyên tố, và phép phân tích hoàn chỉnh này của $n_0 - 1$ cuối cùng chỉ ra rằng, sau một phép tính nữa giống như (17), $n_0$ là số nguyên tố.

Ba dòng cuối cùng của (17) thể hiện việc tìm kiếm một số nguyên $x$ thỏa mãn $x^{(n_4-1)/2} \not\equiv x^{n_4-1} \equiv 1$ (modulo $n_4$). Nếu $n_4$ là số nguyên tố, ta chỉ có cơ hội thành công là 50-50, nên trường hợp $p = 2$ thường là trường hợp khó kiểm chứng nhất. Ta có thể tinh gọn phần tính toán này bằng cách sử dụng luật tương hỗ bậc hai (xem bài tập 23), vốn cho ta biết chẳng hạn rằng $5^{(q-1)/2} \equiv 1$ (modulo $q$) bất cứ khi nào $q$ là một số nguyên tố đồng dư với $\pm 1$ (modulo $5$). Chỉ cần tính $n_4 \bmod 5$ là ta đã biết ngay rằng $x = 5$ không thể giúp ích gì trong việc chỉ ra $n_4$ là số nguyên tố. Tuy nhiên, trên thực tế, kết quả của bài tập 26 hàm ý rằng trường hợp $p = 2$ thực sự không cần phải được xem xét chút nào khi kiểm tra tính nguyên tố của $n$, trừ khi $n - 1$ chia hết cho một lũy thừa bậc cao của $2$, nên ta hoàn toàn có thể bỏ qua cả ba dòng cuối cùng của (17).

Đại lượng tiếp theo cần phân tích là nửa còn lại của (15), cụ thể là
$$n_5 = 2^{107} + 2^{54} + 1.$$
Vì $3^{n_5-1} \bmod n_5 \ne 1$, ta biết rằng $n_5$ không phải là số nguyên tố, và Thuật toán B chỉ ra rằng $n_5 = 843589 \cdot n_6$, trong đó $n_6 = 192343993140277293096491917$. Đáng tiếc là $3^{n_6-1} \bmod n_6 \ne 1$, nên ta còn lại một hợp số có $27$ chữ số. Việc tiếp tục Thuật toán B rất có thể sẽ làm cạn kiệt sự kiên nhẫn của chúng ta (chứ không phải ngân sách của chúng ta—ta đang sử dụng thời gian máy rảnh rỗi vào cuối tuần thay vì "giờ cao điểm"). Nhưng phương pháp sàng của Thuật toán D sẽ có thể bẻ gãy $n_6$ thành hai thừa số của nó,
$$n_6 = 8174912477117 \cdot 23528569104401.$$
(Hóa ra Thuật toán B cũng sẽ thành công, sau $6{,}432{,}966$ bước lặp.) Các thừa số của $n_6$ *không thể* được tìm ra bởi Thuật toán A trong một khoảng thời gian hợp lý.

<!-- [Vol. 2 | Book Page 394 | PDF Page 406] -->
Bây giờ phép tính đã hoàn tất: $2^{214} + 1$ có phân tích ra thừa số nguyên tố là
$$5 \cdot 857 \cdot 843589 \cdot 8174912477117 \cdot 23528569104401 \cdot n_0,$$
trong đó $n_0$ là số nguyên tố $29$ chữ số trong (16). Có một phần may mắn nhất định đã góp mặt vào các tính toán này, bởi vì nếu chúng ta không bắt đầu với phép phân tích đã biết (15) thì rất có khả năng trước tiên chúng ta sẽ loại bỏ các thừa số nhỏ, rút gọn $n$ về $n_6 n_0$. Con số $55$ chữ số này sẽ khó phân tích hơn rất nhiều—Thuật toán D sẽ vô dụng còn Thuật toán B sẽ phải làm việc quá tải do độ chính xác cao cần thiết.

Hàng chục ví dụ số khác có thể được tìm thấy trong một bài báo của John Brillhart và J. L. Selfridge, *Math. Comp.* **21** (1967), 87–96.

**Các phép kiểm tra tính nguyên tố cải tiến.** Quy trình vừa minh họa đòi hỏi phải phân tích hoàn toàn $n - 1$ ra thừa số trước khi ta có thể chứng minh rằng $n$ là số nguyên tố, vì vậy nó sẽ bị sa lầy khi $n$ lớn. Một kỹ thuật khác, sử dụng việc phân tích $n + 1$ ra thừa số để thay thế, được mô tả trong bài tập 15; nếu $n - 1$ hóa ra quá khó, thì $n + 1$ có thể sẽ dễ hơn.

Có những cải tiến đáng kể để xử lý các số $n$ lớn. Chẳng hạn, không khó để chứng minh một mệnh đề đảo mạnh hơn của định lý Fermat mà chỉ đòi hỏi phân tích một phần của $n - 1$. Bài tập 26 chỉ ra rằng ta có thể tránh được hầu hết các phép tính trong (17); ba điều kiện $2^{n_4-1} \bmod n_4 = \gcd(2^{(n_4-1)/23} - 1, n_4) = \gcd(2^{(n_4-1)/1973} - 1, n_4) = 1$ tự chúng đã đủ để chứng minh rằng $n_4$ là số nguyên tố. Trên thực tế, Brillhart, Lehmer, và Selfridge đã phát triển một phương pháp hoạt động khi các số $n - 1$ và $n + 1$ chỉ mới được phân tích một phần [*Math. Comp.* **29** (1975), 620–647, Hệ quả 11]: Giả sử $n - 1 = f^- r^-$ và $n + 1 = f^+ r^+$, trong đó ta biết phân tích hoàn chỉnh của $f^-$ và $f^+$, và ta cũng biết rằng mọi thừa số của $r^-$ và $r^+$ đều $\ge b$. Nếu tích $\bigl(b^3 f^- f^+ \max(f^-, f^+)\bigr)$ lớn hơn $2n$, một lượng nhỏ tính toán bổ sung, được mô tả trong bài báo của họ, sẽ xác định xem $n$ có phải là số nguyên tố hay không. Do đó các số lên tới $35$ chữ số thường có thể được kiểm tra tính nguyên tố trong một phần nhỏ của giây, chỉ đơn giản bằng cách loại bỏ tất cả các thừa số nguyên tố $< 30030$ khỏi $n \pm 1$ [xem J. L. Selfridge và M. C. Wunderlich, *Congressus Numerantium* **12** (1974), 109–120]. Việc phân tích một phần của các đại lượng khác như $n^2 \pm n + 1$ và $n^2 + 1$ có thể được sử dụng để cải thiện phương pháp này hơn nữa [xem H. C. Williams và J. S. Judd, *Math. Comp.* **30** (1976), 157–172, 867–886].

Trong thực tế, khi $n$ không có các thừa số nguyên tố nhỏ và $3^{n-1} \bmod n = 1$, các tính toán tiếp theo hầu như luôn chỉ ra rằng $n$ là số nguyên tố. (Một trong những ngoại lệ hiếm hoi theo kinh nghiệm của tác giả là $n = \frac{1}{7}(2^{28} - 9) = 2341 \cdot 16381$.) Mặt khác, một số giá trị không nguyên tố của $n$ thực sự là tin xấu đối với phép kiểm tra tính nguyên tố mà chúng ta đã thảo luận, bởi vì có thể xảy ra trường hợp $x^{n-1} \bmod n = 1$ với mọi $x$ nguyên tố cùng nhau với $n$ (xem bài tập 9). Số nhỏ nhất như vậy là $n = 3 \cdot 11 \cdot 17 = 561$; ở đây $\lambda(n) = \operatorname{lcm}(2, 10, 16) = 80$ theo ký hiệu của Phương trình 3.2.1.2–(9), nên $x^{80} \bmod 561 = 1 = x^{560} \bmod 561$ bất cứ khi nào $x$ nguyên tố cùng nhau với $561$. Quy trình của chúng ta sẽ liên tục thất bại trong việc chứng minh một số $n$ như vậy là nguyên tố, cho đến khi ta tình cờ vấp phải một trong các ước số của nó. Để cải thiện phương pháp, ta cần một cách nhanh chóng để xác định tính không nguyên tố của hợp số $n$, ngay cả trong những trường hợp bệnh lý như vậy.

<!-- [Vol. 2 | Book Page 395 | PDF Page 407] -->
Quy trình đơn giản đến ngạc nhiên sau đây được đảm bảo sẽ hoàn thành công việc với xác suất cao:

**Thuật toán P** (*Kiểm tra tính nguyên tố bằng xác suất*). Cho một số nguyên lẻ $n$, thuật toán này cố gắng quyết định xem $n$ có phải là số nguyên tố hay không. Bằng cách lặp lại thuật toán vài lần, như được giải thích trong phần nhận xét bên dưới, ta có thể cực kỳ tin tưởng về tính nguyên tố của $n$, theo một nghĩa chính xác, mặc dù tính nguyên tố đó sẽ không được chứng minh một cách chặt chẽ. Đặt $n = 1 + 2^k q$, trong đó $q$ là số lẻ.

- **P1.** [Sinh $x$.] Chọn $x$ là một số nguyên ngẫu nhiên trong khoảng $1 < x < n$.
- **P2.** [Lũy thừa.] Đặt $j \leftarrow 0$ và $y \leftarrow x^q \bmod n$. (Giống như trong phép kiểm tra tính nguyên tố trước đây của chúng ta, $x^q \bmod n$ nên được tính trong $O(\log q)$ bước; xem Mục 4.6.3.)
- **P3.** [Xong chưa?] (Lúc này $y = x^{2^j q} \bmod n$.) Nếu $j = 0$ và $y = 1$, hoặc nếu $y = n - 1$, kết thúc thuật toán và nói "$n$ có khả năng là số nguyên tố." Nếu $j > 0$ và $y = 1$, chuyển sang bước P5.
- **P4.** [Tăng $j$.] Tăng $j$ thêm $1$. Nếu $j < k$, đặt $y \leftarrow y^2 \bmod n$ và quay lại bước P3.
- **P5.** [Không nguyên tố.] Kết thúc thuật toán và nói rằng "$n$ chắc chắn không phải là số nguyên tố." $\blacksquare$

Ý tưởng nền tảng của Thuật toán P là nếu $x^q \bmod n \ne 1$ và $n = 1 + 2^k q$ là số nguyên tố, thì dãy các giá trị
$$x^q \bmod n, \quad x^{2q} \bmod n, \quad x^{4q} \bmod n, \quad \ldots, \quad x^{2^k q} \bmod n$$
sẽ kết thúc bằng $1$, và giá trị ngay trước lần xuất hiện đầu tiên của $1$ sẽ là $n - 1$. (Các nghiệm duy nhất của $y^2 \equiv 1$ (modulo $p$) là $y \equiv \pm 1$, khi $p$ là số nguyên tố, vì $(y - 1)(y + 1)$ phải là bội của $p$.)

Bài tập 22 chứng minh sự kiện cơ bản rằng Thuật toán P sẽ sai nhiều nhất là $1/4$ số trường hợp, đối với mọi $n$. Thực ra nó rất hiếm khi sai đối với hầu hết các số $n$; nhưng điểm mấu chốt là xác suất sai bị chặn *bất kể* giá trị của $n$ là bao nhiêu.

Giả sử ta gọi Thuật toán P lặp đi lặp lại, chọn $x$ một cách độc lập và ngẫu nhiên mỗi khi đến bước P1. Nếu có bất kỳ lần nào thuật toán báo rằng $n$ không phải là số nguyên tố, ta có thể chắc chắn điều đó là đúng. Nhưng nếu thuật toán báo $25$ lần liên tiếp rằng $n$ "có khả năng là số nguyên tố", ta có thể nói rằng $n$ "hầu như chắc chắn là số nguyên tố". Bởi vì xác suất để một quy trình $25$ lần liên tiếp như vậy đưa ra thông tin sai về $n$ là nhỏ hơn $(1/4)^{25}$. Con số này nhỏ hơn một phần triệu tỷ ($10^{-15}$); ngay cả khi ta chứng nhận một tỷ số nguyên tố khác nhau bằng một quy trình như vậy, số lượng sai sót kỳ vọng sẽ nhỏ hơn $\frac{1}{1000000}$. Khả năng máy tính của chúng ta làm rơi mất một bit trong quá trình tính toán, do trục trặc phần cứng hoặc bức xạ vũ trụ, còn cao hơn nhiều so với khả năng Thuật toán P đoán sai liên tiếp!

Các thuật toán xác suất như thế này dẫn chúng ta đến chỗ đặt câu hỏi về những tiêu chuẩn độ tin cậy truyền thống của mình. Liệu chúng ta có thực sự *cần* phải có một chứng minh chặt chẽ cho tính nguyên tố hay không? Đối với những người không muốn từ bỏ các khái niệm chứng minh truyền thống, Gary L. Miller đã chứng minh (ở dạng yếu hơn một chút) rằng nếu một phỏng đoán nổi tiếng nào đó trong lý thuyết số được gọi là Giả thuyết Riemann Mở rộng (Extended Riemann Hypothesis) có thể được chứng minh, thì

<!-- [Vol. 2 | Book Page 396 | PDF Page 408] -->
hoặc $n$ là số nguyên tố hoặc tồn tại một $x < 2(\ln n)^2$ sao cho Thuật toán P sẽ phát hiện ra tính không nguyên tố của $n$. [Xem *J. Comp. System Sci.* **13** (1976), 300–317. Hằng số $2$ trong cận trên này là của Eric Bach, *Math. Comp.* **55** (1990), 355–380. Xem Chương 8 của cuốn *Algorithmic Number Theory* **1** của E. Bach và J. O. Shallit (MIT Press, 1996), để có phần trình bày về các tổng quát hóa khác nhau của giả thuyết Riemann.] Như vậy, chúng ta sẽ có một cách chặt chẽ để kiểm tra tính nguyên tố trong $O(\log n)^5$ phép toán sơ cấp, đối lập với một phương pháp xác suất có thời gian chạy là $O(\log n)^3$, nếu Giả thuyết Riemann Mở rộng được chứng minh. Nhưng người ta hoàn toàn có thể tự hỏi liệu bất kỳ chứng minh được tuyên bố nào cho giả thuyết đó có bao giờ đáng tin cậy bằng việc áp dụng lặp đi lặp lại Thuật toán P trên các số $x$ ngẫu nhiên hay không.

Một phép kiểm tra xác suất cho tính nguyên tố lần đầu tiên được đề xuất vào năm 1974 bởi R. Solovay và V. Strassen, những người đã nghĩ ra phép kiểm tra thú vị nhưng phức tạp hơn được mô tả trong bài tập 23(b). [Xem *SICOMP* **6** (1977), 84–85; **7** (1978), 118.] Thuật toán P là một phiên bản đơn giản hóa của một quy trình thuộc về M. O. Rabin, dựa một phần trên các ý tưởng của Gary L. Miller [xem *Algorithms and Complexity*, do J. F. Traub biên tập (Academic Press, 1976), 35–36]. B. Arazi [*Comp. J.* **37** (1994), 219–222] đã nhận xét rằng Thuật toán P có thể được tăng tốc đáng kể cho $n$ lớn bằng cách sử dụng phương pháp tính nhanh số dư của Montgomery (bài tập 4.3.1–41).

Một cách tiếp cận hoàn toàn khác để kiểm tra tính nguyên tố đã được khám phá vào năm 1980 bởi Leonard M. Adleman. Phương pháp cực kỳ thú vị của ông dựa trên lý thuyết các số nguyên đại số, nên nó nằm ngoài phạm vi của cuốn sách này; nhưng nó dẫn đến một quy trình phi xác suất có thể quyết định tính nguyên tố của bất kỳ số nào có lên tới, chẳng hạn, $250$ chữ số, trong tối đa vài giờ đồng hồ. [Thời gian chạy tổng quát là $(\log n)^{O(\log\log\log n)}$; xem L. M. Adleman, C. Pomerance, và R. S. Rumely, *Annals of Math.* **117** (1983), 173–206.] Một cải biên của H. W. Lenstra, Jr. thậm chí còn nhanh hơn trong thực tế, như đã được cài đặt bởi H. Cohen và A. K. Lenstra [*Math. Comp.* **42** (1984), 297–330; **48** (1987), 103–121].

Adleman và Ming-Deh A. Huang sau đó đã tìm ra một quy trình tìm được các chứng minh chặt chẽ về tính nguyên tố cho mọi số nguyên tố $n$, với thời gian chạy đa thức theo $\log n$ với xác suất cao [*Lecture Notes in Math.* **1512** (1992)]. Tuy nhiên, phương pháp của họ dường như chỉ thuần túy mang ý nghĩa lý thuyết.

**Phân tích ra thừa số thông qua liên phân số.** Các quy trình phân tích ra thừa số mà chúng ta đã thảo luận cho đến nay thường sẽ chùn bước trước các số có từ $30$ chữ số trở lên, và cần có một ý tưởng khác nếu chúng ta muốn tiến xa hơn nữa. May mắn thay, có một ý tưởng như vậy; trên thực tế, có tới hai ý tưởng, lần lượt của A. M. Legendre và M. Kraitchik, đã dẫn D. H. Lehmer và R. E. Powers đến chỗ nghĩ ra một kỹ thuật mới cách đây nhiều năm [*Bull. Amer. Math. Soc.* **37** (1931), 770–776]. Tuy nhiên, phương pháp này đã không được sử dụng vào thời điểm đó vì nó tương đối không phù hợp với các máy tính để bàn cơ học. Đánh giá tiêu cực này đã chiếm ưu thế cho đến tận cuối những năm 1960, khi John Brillhart nhận thấy rằng cách tiếp cận Lehmer–Powers xứng đáng được hồi sinh, vì nó hoàn toàn phù hợp với việc lập trình máy tính. Thật vậy, ông và Michael A. Morrison sau đó đã phát triển nó thành nhà vô địch trong tất cả các phương pháp phân tích ra thừa số độ chính xác bội được biết đến vào những năm 1970. Chương trình của họ có thể xử lý các số $25$ chữ số điển hình trong khoảng $30$ giây, và các số $40$ chữ số trong khoảng $50$ phút, trên máy tính IBM

<!-- [Vol. 2 | Book Page 397 | PDF Page 409] -->
360/91 [xem *Math. Comp.* **29** (1975), 183–205]. Phương pháp này đã có chiến thắng vang dội đầu tiên vào năm 1970, khám phá ra rằng $2^{128} + 1 = 59649589127497217 \cdot 5704689200685129054721$.

Ý tưởng cơ bản là tìm kiếm các số $x$ và $y$ sao cho
$$x^2 \equiv y^2 \text{ (modulo $N$)}, \qquad 0 < x, y < N, \qquad x \ne y, \qquad x + y \ne N. \tag{18}$$
Phương pháp Fermat áp đặt yêu cầu mạnh hơn là $x^2 - y^2 = N$, nhưng thực ra đồng dư thức (18) đã là đủ để tách $N$ thành các thừa số: Nó hàm ý rằng $N$ là một ước số của $x^2 - y^2 = (x - y)(x + y)$, nhưng $N$ lại không chia hết cả $x - y$ lẫn $x + y$; do đó $\gcd(N, x - y)$ và $\gcd(N, x + y)$ là các thừa số thực sự của $N$ có thể được tìm thấy bằng các phương pháp hiệu quả của Mục 4.5.2.

Một cách để tìm ra các nghiệm của (18) là tìm các giá trị của $x$ sao cho $x^2 \equiv a$ (modulo $N$), với các giá trị nhỏ của $|a|$. Như chúng ta sẽ thấy, việc ghép các nghiệm của đồng dư thức này lại với nhau để thu được các nghiệm của (18) thường là một việc đơn giản. Bây giờ nếu $x^2 = a + kNd^2$ với $k$ và $d$ nào đó, và với $|a|$ nhỏ, thì phân số $x/d$ là một xấp xỉ tốt cho $\sqrt{kN}$; ngược lại, nếu $x/d$ là một xấp xỉ đặc biệt tốt cho $\sqrt{kN}$, thì hiệu số $|x^2 - kNd^2|$ sẽ nhỏ. Nhận xét này gợi ý việc nhìn vào khai triển liên phân số của $\sqrt{kN}$, vì chúng ta đã thấy trong Phương trình 4.5.3–(12) và bài tập 4.5.3–42 rằng các liên phân số mang lại những xấp xỉ hữu tỉ tốt.

Liên phân số của các số vô tỉ bậc hai có nhiều tính chất đẹp đẽ, được chứng minh trong bài tập 4.5.3–12. Thuật toán dưới đây sử dụng các tính chất này để suy ra các nghiệm của đồng dư thức
$$x^2 \equiv (-1)^{e_0} p_1^{e_1} p_2^{e_2} \ldots p_m^{e_m} \text{ (modulo $N$)}. \tag{19}$$
Ở đây ta sử dụng một tập hợp cố định gồm các số nguyên tố nhỏ $p_1 = 2$, $p_2 = 3$, $\ldots$, cho đến $p_m$; chỉ những số nguyên tố $p$ sao cho hoặc $p = 2$ hoặc $(kN)^{(p-1)/2} \bmod p \le 1$ mới nên xuất hiện trong danh sách này, vì các số nguyên tố khác sẽ không bao giờ là thừa số của những con số được sinh ra bởi thuật toán (xem bài tập 14). Nếu $(x_1, e_{01}, e_{11}, \ldots, e_{m1})$, $\ldots$, $(x_r, e_{0r}, e_{1r}, \ldots, e_{mr})$ là các nghiệm của (19) sao cho tổng vectơ
$$(e_{01}, e_{11}, \ldots, e_{m1}) + \cdots + (e_{0r}, e_{1r}, \ldots, e_{mr}) = (2e_0', 2e_1', \ldots, 2e_m') \tag{20}$$
là *chẵn* ở mọi thành phần, thì
$$x = (x_1 \ldots x_r) \bmod N, \qquad y = \bigl((-1)^{e_0'} p_1^{e_1'} \ldots p_m^{e_m'}\bigr) \bmod N \tag{21}$$
mang lại một nghiệm cho (18), ngoại trừ khả năng $x \equiv \pm y$. Điều kiện (20) về cơ bản nói rằng các vectơ phụ thuộc tuyến tính modulo $2$, nên ta ắt phải có một nghiệm cho (20) nếu ta đã tìm được ít nhất $m + 2$ nghiệm cho (19).

**Thuật toán E** (*Phân tích ra thừa số thông qua liên phân số*). Cho một số nguyên dương $N$ và một số nguyên dương $k$ sao cho $kN$ không phải là số chính phương, thuật toán này cố gắng tìm ra các nghiệm của đồng dư thức (19) ứng với một dãy các số nguyên tố cho trước $p_1, \ldots, p_m$, bằng cách phân tích các giản phân của liên phân số cho $\sqrt{kN}$. (Một thuật toán khác, sử dụng các đầu ra này để tìm ra các thừa số của $N$, là chủ đề của bài tập 12.)

<!-- [Vol. 2 | Book Page 398 | PDF Page 410] -->
**Bảng 1**
MINH HỌA CHO THUẬT TOÁN E
$N = 197209$, $k = 1$, $m = 3$, $p_1 = 2$, $p_2 = 3$, $p_3 = 5$

$$\begin{array}{lrrrrrrl}
\hline
& U & V & A & P & S & T & \multicolumn{1}{c}{\text{Đầu ra}} \\
\hline
\text{Sau E1:} & 888 & 1 & 0 & 444 & 0 & \text{---} & \\
\text{Sau E4:} & 876 & 73 & 12 & 444 & 1 & 73 & \\
\text{Sau E4:} & 882 & 145 & 6 & 5329 & 0 & 29 & \\
\text{Sau E4:} & 857 & 37 & 23 & 32418 & 1 & 37 & \\
\text{Sau E4:} & 751 & 720 & 1 & 159316 & 0 & 1 & 159316^2 \equiv +2^4 \cdot 3^2 \cdot 5^1 \\
\text{Sau E4:} & 852 & 143 & 5 & 191734 & 1 & 143 & \\
\text{Sau E4:} & 681 & 215 & 3 & 131941 & 0 & 43 & \\
\text{Sau E4:} & 863 & 656 & 1 & 193139 & 1 & 41 & \\
\text{Sau E4:} & 883 & 33 & 26 & 127871 & 0 & 11 & \\
\text{Sau E4:} & 821 & 136 & 6 & 165232 & 1 & 17 & \\
\text{Sau E4:} & 877 & 405 & 2 & 133218 & 0 & 1 & 133218^2 \equiv +2^0 \cdot 3^4 \cdot 5^1 \\
\text{Sau E4:} & 875 & 24 & 36 & 37250 & 1 & 1 & \phantom{0}37250^2 \equiv -2^3 \cdot 3^1 \cdot 5^0 \\
\text{Sau E4:} & 490 & 477 & 1 & 93755 & 0 & 53 & \\
\hline
\end{array}$$

- **E1.** [Khởi tạo.] Đặt $D \leftarrow kN$, $R \leftarrow \lfloor\sqrt{D}\,\rfloor$, $R' \leftarrow 2R$, $U \leftarrow U' \leftarrow R'$, $V \leftarrow 1$, $V' \leftarrow D - R^2$, $P \leftarrow R$, $P' \leftarrow 1$, $A \leftarrow 0$, $S \leftarrow 0$. (Thuật toán này tuân theo quy trình tổng quát của bài tập 4.5.3–12, tìm khai triển liên phân số của $\sqrt{kN}$. Các biến $U, U', V, V', P, P', A$, và $S$ biểu diễn tương ứng những gì mà bài tập đó gọi là $R + U_n$, $R + U_{n-1}$, $V_n$, $V_{n-1}$, $p_n \bmod N$, $p_{n-1} \bmod N$, $A_n$, và $n \bmod 2$. Ta sẽ luôn có $0 < V \le U \le R'$, nên độ chính xác cao nhất chỉ cần dùng cho $P$ và $P'$.)
- **E2.** [Tiến bước $U, V, S$.] Đặt $T \leftarrow V$, $V \leftarrow A(U' - U) + V'$, $V' \leftarrow T$, $A \leftarrow \lfloor U/V \rfloor$, $U' \leftarrow U$, $U \leftarrow R' - (U \bmod V)$, $S \leftarrow 1 - S$.
- **E3.** [Phân tích $V$ ra thừa số.] (Lúc này ta có $P^2 - kNQ^2 = (-1)^S V$, với một $Q$ nào đó nguyên tố cùng nhau với $P$, theo bài tập 4.5.3–12(c).) Đặt $(e_0, e_1, \ldots, e_m) \leftarrow (S, 0, \ldots, 0)$, $T \leftarrow V$. Bây giờ thực hiện như sau, với $1 \le j \le m$: Nếu $T \bmod p_j = 0$, đặt $T \leftarrow T/p_j$ và $e_j \leftarrow e_j + 1$, rồi lặp lại quá trình này cho đến khi $T \bmod p_j \ne 0$.
- **E4.** [Nghiệm?] Nếu $T = 1$, xuất ra các giá trị $(P, e_0, e_1, \ldots, e_m)$, tạo thành một nghiệm của (19). (Nếu đã sinh ra đủ số lượng nghiệm, ta có thể kết thúc thuật toán ngay lúc này.)
- **E5.** [Tiến bước $P, P'$.] Nếu $V \ne 1$, đặt $T \leftarrow P$, $P \leftarrow (AP + P') \bmod N$, $P' \leftarrow T$, và quay lại bước E2. Ngược lại, quá trình liên phân số đã bắt đầu lặp lại chu kỳ của nó, ngoại trừ có thể đối với $S$, nên thuật toán kết thúc. (Chu kỳ này thường sẽ dài đến mức điều này không xảy ra.) $\blacksquare$

Ta có thể minh họa việc áp dụng Thuật toán E cho các số tương đối nhỏ bằng cách xét trường hợp $N = 197209$, $k = 1$, $m = 3$, $p_1 = 2$, $p_2 = 3$, $p_3 = 5$. Phép tính bắt đầu như được chỉ ra trong Bảng 1.

Tiếp tục tính toán cho ta $25$ đầu ra trong $100$ bước lặp đầu tiên; nói cách khác, thuật toán tìm thấy các nghiệm khá nhanh. Nhưng một số nghiệm là tầm thường. Ví dụ, nếu phép tính ở trên được tiếp tục thêm $14$

<!-- [Vol. 2 | Book Page 399 | PDF Page 411] -->
lần nữa, ta sẽ thu được đầu ra $197197^2 \equiv 2^4 \cdot 3^2 \cdot 5^0$, vốn chẳng có gì đáng quan tâm vì $197197 \equiv -12$. Hai nghiệm đầu tiên ở trên đã đủ để hoàn tất việc phân tích ra thừa số: Ta đã tìm thấy rằng
$$(159316 \cdot 133218)^2 \equiv (2^2 \cdot 3^3 \cdot 5^1)^2 \text{ (modulo $197209$)};$$
như vậy (18) thỏa mãn với $x = (159316 \cdot 133218) \bmod 197209 = 126308$, $y = 540$. Theo thuật toán Euclid, $\gcd(126308 - 540, 197209) = 199$; do đó ta thu được phép phân tích đẹp đẽ sau:
$$197209 = 199 \cdot 991.$$

Ta có thể hiểu được phần nào lý do tại sao Thuật toán E phân tích các số lớn thành công đến vậy bằng cách xem xét một phân tích gợi mở (heuristic) về thời gian chạy của nó, dựa theo những ý tưởng chưa công bố mà R. Schroeppel đã trao đổi với tác giả vào năm 1975. Để thuận tiện, ta hãy giả sử rằng $k = 1$. Số lượng đầu ra cần thiết để tạo ra một phép phân tích của $N$ sẽ đại khái tỷ lệ thuận với số lượng $m$ các số nguyên tố nhỏ được lọc bỏ. Mỗi lần thực thi bước E3 tốn khoảng cỡ $m \log N$ đơn vị thời gian, nên tổng thời gian chạy sẽ đại khái tỷ lệ thuận với $m^2 \log N / P$, trong đó $P$ là xác suất có được một đầu ra thành công trong mỗi bước lặp. Nếu ta đưa ra giả thiết thận trọng rằng $V$ được phân bố ngẫu nhiên giữa $0$ và $2\sqrt{N}$, thì xác suất $P$ bằng $(2\sqrt{N}\,)^{-1}$ nhân với số các số nguyên $< 2\sqrt{N}$ có các thừa số nguyên tố đều nằm trong tập hợp $\{p_1, \ldots, p_m\}$. Bài tập 29 đưa ra một cận dưới cho $P$, từ đó ta kết luận rằng thời gian chạy nhiều nhất có cấp cỡ
$$\frac{2\sqrt{N}\, m^2 \log N}{m^r / r!}, \qquad \text{trong đó } r = \left\lfloor \frac{\log 2\sqrt{N}}{\log p_m} \right\rfloor. \tag{22}$$
Nếu đặt $\ln m$ xấp xỉ $\frac{1}{2}\sqrt{\ln N \ln\ln N}$, ta có $r \approx \sqrt{\ln N / \ln\ln N} - 1$, giả sử rằng $p_m = O(m \log m)$, nên công thức (22) rút gọn thành
$$\exp\Bigl(2\sqrt{(\ln N)(\ln\ln N)} + O\bigl((\log N)^{1/2} (\log\log N)^{-1/2} (\log\log\log N)\bigr)\Bigr).$$
Phát biểu theo cách khác, thời gian chạy của Thuật toán E được kỳ vọng nhiều nhất là $N^{\epsilon(N)}$ dưới các giả thiết tương đối hợp lý, trong đó số mũ $\epsilon(N) \approx 2\sqrt{\ln\ln N / \ln N}$ tiến về $0$ khi $N \to \infty$.

Khi $N$ nằm trong phạm vi thực tế, tất nhiên chúng ta nên cẩn thận đừng quá xem trọng những ước lượng tiệm cận như vậy. Ví dụ, nếu $N = 10^{50}$ ta có $N^{1/\alpha} = (\lg N)^\alpha$ khi $\alpha \approx 4.75$, và cùng hệ thức đó đúng với $\alpha \approx 8.42$ khi $N = 10^{200}$. Hàm $N^{\epsilon(N)}$ có tốc độ tăng trưởng giống như sự lai ghép giữa $N^{1/\alpha}$ và $(\lg N)^\alpha$; nhưng cả ba dạng này đều xấp xỉ như nhau, trừ khi $N$ lớn đến mức không thể chịu nổi. Các thử nghiệm tính toán sâu rộng của M. C. Wunderlich đã chỉ ra rằng một phiên bản được tinh chỉnh tốt của Thuật toán E hoạt động tốt hơn nhiều so với những gì ước lượng của chúng ta cho thấy [xem *Lecture Notes in Math.* **751** (1979), 328–342]; mặc dù $2\sqrt{\ln\ln N / \ln N} \approx .41$ khi $N = 10^{50}$, ông đã thu được thời gian chạy vào khoảng $N^{0.15}$ khi phân tích hàng nghìn con số trong khoảng $10^{13} \le N \le 10^{42}$.

Thuật toán E bắt đầu nỗ lực phân tích $N$ ra thừa số bằng cách về cơ bản thay thế $N$ bởi $kN$, và đây là một cách tiến hành khá kỳ lạ (nếu không muốn nói là hết sức ngớ ngẩn).

<!-- [Vol. 2 | Book Page 400 | PDF Page 412] -->
"Xin lỗi, bạn có phiền không nếu tôi nhân số của bạn với $3$ trước khi cố gắng phân tích nó ra thừa số?" Tuy nhiên, đó hóa ra lại là một ý tưởng hay, bởi vì một số giá trị của $k$ sẽ làm cho các số $V$ có tiềm năng chia hết cho nhiều số nguyên tố nhỏ hơn, do đó chúng sẽ có nhiều khả năng được phân tích hoàn toàn hơn ở bước E3. Mặt khác, một giá trị lớn của $k$ sẽ làm cho các số $V$ lớn hơn, do đó chúng sẽ ít có khả năng được phân tích hoàn toàn hơn; ta muốn cân bằng hai xu hướng này bằng cách chọn $k$ một cách khôn ngoan. Hãy xét, chẳng hạn, tính chia hết của $V$ cho các lũy thừa của $5$. Ta có $P^2 - kNQ^2 = (-1)^S V$ ở bước E3, nên nếu $5$ chia hết $V$ ta có $P^2 \equiv kNQ^2$ (modulo $5$). Trong đồng dư thức này $Q$ không thể là bội của $5$, vì nó nguyên tố cùng nhau với $P$, nên ta có thể viết $(P/Q)^2 \equiv kN$ (modulo $5$). Nếu giả sử rằng $P$ và $Q$ là các số nguyên ngẫu nhiên nguyên tố cùng nhau, sao cho $24$ cặp khả dĩ $(P \bmod 5, Q \bmod 5) \ne (0, 0)$ có khả năng xảy ra như nhau, thì xác suất để $5$ chia hết $V$ do đó là $\frac{4}{24}, \frac{8}{24}, 0, 0$, hoặc $\frac{8}{24}$ tùy theo $kN \bmod 5$ bằng $0, 1, 2, 3$, hay $4$. Tương tự, xác suất để $25$ chia hết $V$ lần lượt là $0, \frac{40}{600}, 0, 0, \frac{40}{600}$, trừ khi $kN$ là bội của $25$. Tổng quát, với một số nguyên tố lẻ $p$ cho trước có $(kN)^{(p-1)/2} \bmod p = 1$, ta thấy rằng $V$ là bội của $p^e$ với xác suất $2/\bigl(p^{e-1}(p + 1)\bigr)$; và số lần trung bình mà $p$ chia hết $V$ lên tới $2p/(p^2 - 1)$. Phân tích này, do R. Schroeppel đề xuất, gợi ý rằng cách chọn tốt nhất cho $k$ là giá trị làm cực đại hóa
$$\sum_{j=1}^m f(p_j, kN) \log p_j - \frac{1}{2} \log k, \tag{23}$$
trong đó $f$ là hàm được định nghĩa trong bài tập 28, vì đây về cơ bản là giá trị kỳ vọng của $\ln(\sqrt{N}/T)$ khi ta đến bước E4.

Kết quả tốt nhất sẽ đạt được với Thuật toán E khi cả $k$ và $m$ đều được chọn tốt. Việc chọn $m$ thích hợp chỉ có thể được thực hiện bằng thử nghiệm thực nghiệm, vì phân tích tiệm cận mà chúng ta đã thực hiện còn quá thô để đưa ra thông tin đủ chính xác, và vì hàng loạt tinh chỉnh đối với thuật toán có xu hướng gây ra những hiệu ứng khó lường. Ví dụ, ta có thể thực hiện một cải tiến quan trọng bằng cách so sánh bước E3 với Thuật toán A: Việc phân tích $V$ ra thừa số có thể dừng lại bất cứ khi nào ta thấy $T \bmod p_j \ne 0$ và $\lfloor T/p_j \rfloor \le p_j$, vì khi đó $T$ sẽ hoặc bằng $1$ hoặc là số nguyên tố. Nếu $T$ là một số nguyên tố lớn hơn $p_m$ (trong trường hợp như vậy nó sẽ nhiều nhất là $p_m^2 + p_m - 1$), ta vẫn có thể xuất ra $(P, e_0, \ldots, e_m, T)$, vì đã thu được một phép phân tích hoàn chỉnh. Giai đoạn thứ hai của thuật toán sẽ chỉ sử dụng những đầu ra mà số nguyên tố $T$ của chúng đã xuất hiện ít nhất hai lần. Cải biên này mang lại hiệu quả của một danh sách các số nguyên tố dài hơn nhiều, mà không làm tăng thời gian phân tích ra thừa số. Các thử nghiệm của Wunderlich chỉ ra rằng $m \approx 150$ hoạt động tốt khi có sự hiện diện của tinh chỉnh này, với $N$ ở vào khoảng $10^{40}$.

Vì bước E3 tính đến nay là phần tốn thời gian nhất của thuật toán, Morrison, Brillhart, và Schroeppel đã đề xuất một số cách để hủy bỏ sớm bước này khi khả năng thành công trở nên thấp: (a) Bất cứ khi nào $T$ chuyển thành một giá trị độ chính xác đơn, chỉ tiếp tục nếu $\lfloor T/p_j \rfloor > p_j$ và $3^{T-1} \bmod T \ne 1$. (b) Từ bỏ nếu $T$ vẫn $> p_m^2$ sau khi đã loại bỏ các thừa số $< \frac{1}{10} p_m$. (c) Chỉ loại bỏ các thừa số cho đến $p_5$, chẳng hạn, đối với từng lô khoảng $100$ giá trị $V$ liên tiếp; tiếp tục việc phân tích ra thừa số sau đó, nhưng chỉ trên giá trị $V$ từ mỗi lô nào đã tạo ra

<!-- [Vol. 2 | Book Page 401 | PDF Page 413] -->
phần dư $T$ nhỏ nhất. (Trước khi loại bỏ các thừa số cho đến $p_5$, sẽ rất khôn ngoan nếu tính $V \bmod p_1^{f_1} p_2^{f_2} p_3^{f_3} p_4^{f_4} p_5^{f_5}$, trong đó các số mũ $f$ đủ nhỏ để làm cho $p_1^{f_1} p_2^{f_2} p_3^{f_3} p_4^{f_4} p_5^{f_5}$ vừa khít trong độ chính xác đơn, nhưng đủ lớn để làm cho $V \bmod p_i^{f_i+1} = 0$ khó xảy ra. Do đó, một số dư độ chính xác đơn duy nhất sẽ đặc trưng cho giá trị của $V$ modulo năm số nguyên tố nhỏ.)

Về các ước lượng cho độ dài chu kỳ trong đầu ra của Thuật toán E, xem H. C. Williams, *Math. Comp.* **36** (1981), 593–601.

**\*Một cận trên lý thuyết.** Trên quan điểm độ phức tạp tính toán, chúng ta muốn biết liệu có phương pháp phân tích ra thừa số nào mà thời gian chạy kỳ vọng của nó có thể được chứng minh là $O(N^{\epsilon(N)})$, với $\epsilon(N) \to 0$ khi $N \to \infty$ hay không. Chúng ta đã thấy rằng Thuật toán E có lẽ có hành vi như vậy, nhưng dường như không có hy vọng tìm được một chứng minh chặt chẽ, bởi vì các liên phân số không đủ "ngoan ngoãn". Chứng minh đầu tiên cho thấy một thuật toán phân tích ra thừa số tốt tồn tại theo nghĩa này đã được khám phá bởi John Dixon vào năm 1978; trên thực tế, Dixon đã chỉ ra rằng chỉ cần xét một phiên bản đơn giản hóa của Thuật toán E, trong đó bộ máy liên phân số được gỡ bỏ nhưng ý tưởng cơ bản của (18) vẫn được giữ nguyên.

Phương pháp của Dixon [*Math. Comp.* **36** (1981), 255–260] đơn giản là như sau, giả sử rằng $N$ được biết là có ít nhất hai thừa số nguyên tố phân biệt, và $N$ không chia hết cho $m$ số nguyên tố đầu tiên $p_1, p_2, \ldots, p_m$: Chọn một số nguyên ngẫu nhiên $X$ trong khoảng $0 < X < N$, và đặt $V = X^2 \bmod N$. Nếu $V = 0$, số $\gcd(X, N)$ là một thừa số thực sự của $N$. Ngược lại, loại bỏ tất cả các thừa số nguyên tố nhỏ của $V$ giống như ở bước E3; nói cách khác, biểu diễn $V$ dưới dạng
$$V = p_1^{e_1} \ldots p_m^{e_m} T, \tag{24}$$
trong đó $T$ không chia hết cho bất kỳ số nào trong $m$ số nguyên tố đầu tiên. Nếu $T = 1$, thuật toán tiến hành giống như ở bước E4 để xuất ra $(X, e_1, \ldots, e_m)$, biểu diễn một nghiệm của (19) với $e_0 = 0$. Quá trình này tiếp tục với các giá trị ngẫu nhiên mới của $X$ cho đến khi có đủ số lượng đầu ra để tìm ra một thừa số của $N$ bằng phương pháp của bài tập 12.

Để phân tích thuật toán này, ta muốn tìm các cận cho (a) xác suất để một $X$ ngẫu nhiên mang lại một đầu ra, và (b) xác suất để cần tới một số lượng lớn đầu ra trước khi tìm thấy một thừa số. Gọi $P(m, N)$ là xác suất (a), cụ thể là xác suất để $T = 1$ khi $X$ được chọn ngẫu nhiên. Sau khi $M$ giá trị của $X$ đã được thử, trung bình ta sẽ thu được $M P(m, N)$ đầu ra; và số lượng đầu ra có phân phối nhị thức, nên độ lệch chuẩn nhỏ hơn căn bậc hai của kỳ vọng. Xác suất (b) khá dễ xử lý, vì bài tập 13 chứng minh rằng thuật toán cần nhiều hơn $m + k$ đầu ra với xác suất $\le 2^{-k}$.

Bài tập 30 chứng minh rằng $P(m, N) \ge m^r / (r!\,N)$ khi $r = 2\lfloor\log N / (2\log p_m)\rfloor$, nên ta có thể ước lượng thời gian chạy gần giống như đã làm ở (22) nhưng với đại lượng $2\sqrt{N}$ được thay bằng $N$. Lần này ta chọn
$$r = \sqrt{2\ln N / \ln\ln N} + \theta,$$
trong đó $|\theta| \le 1$ và $r$ là số chẵn, và ta chọn $m$ sao cho
$$r = \ln N / \ln p_m + O(1/\log\log N);$$

<!-- [Vol. 2 | Book Page 402 | PDF Page 414] -->
điều này có nghĩa là
$$\begin{aligned}
\ln p_m &= \sqrt{\frac{\ln N \ln\ln N}{2}} - \frac{\theta}{2} \ln\ln N + O(1), \\
\ln m = \ln \pi(p_m) &= \ln p_m - \ln\ln p_m + O(1/\log p_m) \\
&= \sqrt{\frac{\ln N \ln\ln N}{2}} - \frac{\theta + 1}{2} \ln\ln N + O(\log\log\log N), \\
\frac{m^r}{r!\,N} &= \exp\bigl(-\sqrt{2\ln N \ln\ln N} + O(r\log\log\log N)\bigr).
\end{aligned}$$
Ta sẽ chọn $M$ sao cho $M m^r / (r!\,N) \ge 4m$; như vậy số lượng đầu ra kỳ vọng $M P(m, N)$ sẽ ít nhất là $4m$. Thời gian chạy của thuật toán có cấp $M m \log N$, cộng thêm $O(m^3)$ bước cho bài tập 12; hóa ra $O(m^3)$ nhỏ hơn $M m \log N$, vốn bằng
$$\exp\Bigl(\sqrt{8(\ln N)(\ln\ln N)} + O\bigl((\log N)^{1/2} (\log\log N)^{-1/2} (\log\log\log N)\bigr)\Bigr).$$
Xác suất để phương pháp này thất bại trong việc tìm ra một thừa số là nhỏ không đáng kể, vì xác suất thu được ít hơn $2m$ đầu ra nhiều nhất là $e^{-m/2}$ (xem bài tập 31), trong khi xác suất không tìm thấy thừa số nào từ $2m$ đầu ra đầu tiên nhiều nhất là $2^{-m}$, và $m \gg \ln N$. Chúng ta đã chứng minh được kết quả làm mạnh thêm một chút sau đây đối với định lý ban đầu của Dixon:

**Định lý D.** *Tồn tại một thuật toán có thời gian chạy là $O(N^{\epsilon(N)})$, trong đó $\epsilon(N) = c\sqrt{\ln\ln N / \ln N}$ và $c$ là một hằng số bất kỳ lớn hơn $\sqrt{8}$, tìm được một thừa số không tầm thường của $N$ với xác suất $1 - O(1/N)$, bất cứ khi nào $N$ có ít nhất hai ước số nguyên tố phân biệt.* $\blacksquare$

**Các cách tiếp cận khác.** Một kỹ thuật phân tích ra thừa số khác đã được đề xuất bởi John M. Pollard [*Proc. Cambridge Phil. Soc.* **76** (1974), 521–528], người đã đưa ra một cách thiết thực để tìm các thừa số nguyên tố $p$ của $N$ khi $p - 1$ không có các thừa số nguyên tố lớn. Thuật toán này (xem bài tập 19) có lẽ là thứ đầu tiên nên thử sau khi các Thuật toán A và B đã chạy quá lâu trên một số $N$ lớn.

Một bài báo tổng quan của R. K. Guy, viết chung với J. H. Conway, *Congressus Numerantium* **16** (1976), 49–89, đã đưa ra một góc nhìn độc đáo về những bước phát triển cho đến thời điểm đó. Guy phát biểu: "Tôi sẽ rất ngạc nhiên nếu có ai đó thường xuyên phân tích được các số cỡ $10^{80}$ không có dạng đặc biệt ngay trong thế kỷ hiện tại"; và quả thực số phận đã định sẵn là ông sẽ phải ngạc nhiên rất nhiều lần trong suốt $20$ năm tiếp theo.

Những tiến bộ vượt bậc về kỹ thuật phân tích ra thừa số cho các số lớn đã đạt được trong suốt thập niên 1980, bắt đầu với *phương pháp sàng bậc hai* (quadratic sieve method) năm 1981 của Carl Pomerance [xem *Lecture Notes in Comp. Sci.* **209** (1985), 169–182]. Sau đó Hendrik Lenstra đã phát minh ra *phương pháp đường cong elliptic* (elliptic curve method) [*Annals of Math.* **126** (1987), 649–673], mà về mặt gợi mở (heuristic) được kỳ vọng sẽ tốn khoảng $\exp\bigl(\sqrt{(2 + \epsilon)(\ln p)(\ln\ln p)}\,\bigr)$ phép nhân để tìm một thừa số nguyên tố $p$. Về mặt tiệm cận, con số này bằng căn bậc hai của thời gian chạy trong ước lượng của chúng ta cho Thuật toán E khi $p \approx \sqrt{N}$, và nó thậm chí còn tốt hơn nữa khi $N$ có các thừa số nguyên tố tương đối nhỏ.

<!-- [Vol. 2 | Book Page 403 | PDF Page 415] -->
John Pollard đã trở lại vào năm 1988 với một kỹ thuật mới khác, được biết đến với tên gọi *sàng trường số* (number field sieve); xem *Lecture Notes in Math.* **1554** (1993) để đọc một loạt bài báo về phương pháp này, vốn là nhà vô địch hiện tại trong việc phân tích các số nguyên cực lớn ra thừa số. Thời gian chạy của nó được dự đoán có cấp cỡ
$$\exp\bigl((64/9 + \epsilon)^{1/3} (\ln N)^{1/3} (\ln\ln N)^{2/3}\bigr) \tag{25}$$
khi $N \to \infty$. Điểm giao cắt mà tại đó một phiên bản được tinh chỉnh tốt của sàng trường số bắt đầu đánh bại một phiên bản được tinh chỉnh tốt của sàng bậc hai dường như nằm ở khoảng $N \approx 10^{112}$, theo A. K. Lenstra.

Chi tiết về các phương pháp mới này nằm ngoài phạm vi của cuốn sách này, nhưng chúng ta có thể hình dung được tính hiệu quả của chúng bằng cách điểm qua một số câu chuyện thành công ban đầu trong đó các số Fermat chưa được phân tích có dạng $2^{2^k} + 1$ đã bị bẻ gãy. Ví dụ, phép phân tích
$$\begin{aligned}
2^{512} + 1 &= 2424833 \cdot {} \\
&\qquad 7455602825647884208337395736200454918783366342657 \cdot p_{99}
\end{aligned}$$
đã được tìm thấy bằng sàng trường số, sau bốn tháng tính toán tận dụng thời gian rảnh rỗi trên khoảng $700$ máy trạm [Lenstra, Lenstra, Manasse, và Pollard, *Math. Comp.* **61** (1993), 319–349; **64** (1995), 1357]; ở đây $p_{99}$ ký hiệu một số nguyên tố có $99$ chữ số. Số Fermat tiếp theo có số chữ số gấp đôi, nhưng nó đã khuất phục trước phương pháp đường cong elliptic vào ngày 20 tháng 10 năm 1995:
$$\begin{aligned}
2^{1024} + 1 &= 45592577 \cdot 6487031809 \cdot {} \\
&\qquad 4659775785220018543264560743076778192897 \cdot p_{252}.
\end{aligned}$$
[Richard Brent, *Math. Comp.* **67** (1998), sắp xuất bản.] Trên thực tế, Brent đã sử dụng phương pháp đường cong elliptic để giải quyết trường hợp tiếp theo ngay từ năm 1988:
$$\begin{aligned}
2^{2048} + 1 &= 319489 \cdot 974849 \cdot {} \\
&\qquad 167988556341760475137 \cdot 3560841906445833920513 \cdot p_{564};
\end{aligned}$$
nhờ một vận may bất ngờ, tất cả ngoại trừ một thừa số nguyên tố đều $< 10^{22}$, nên phương pháp đường cong elliptic đã giành chiến thắng.

Thế còn $2^{4096} + 1$ thì sao? Hiện tại, con số đó dường như hoàn toàn nằm ngoài tầm với. Nó có năm thừa số $< 10^{16}$, nhưng phần dư chưa phân tích được có tới $1187$ chữ số thập phân. Trường hợp tiếp theo, $2^{8192} + 1$, có bốn thừa số đã biết $< 10^{27}$ [Crandall và Fagin, *Math. Comp.* **62** (1994), 321; Brent, Crandall, Dilcher, và van Halewyn, sắp xuất bản] cùng một phần dư khổng lồ chưa phân tích được.

**Các thừa số bí mật.** Sự quan tâm trên toàn thế giới đối với bài toán phân tích ra thừa số đã tăng lên đột biến vào năm 1977, khi R. L. Rivest, A. Shamir, và L. Adleman khám phá ra một cách mã hóa các thông điệp mà dường như chỉ có thể giải mã được khi biết các thừa số của một số lớn $N$, mặc dù phương pháp mã hóa được công khai cho tất cả mọi người. Vì một số lượng đáng kể các nhà toán học vĩ đại nhất thế giới đã không thể tìm ra những phương pháp phân tích ra thừa số hiệu quả, lược đồ này [*CACM* **21** (1978), 120–126] gần như chắc chắn cung cấp một cách thức an toàn để bảo vệ dữ liệu mật và thông tin liên lạc trong các mạng máy tính.

<!-- [Vol. 2 | Book Page 404 | PDF Page 416] -->
Chúng ta hãy tưởng tượng một thiết bị điện tử nhỏ được gọi là *hộp RSA* có hai số nguyên tố lớn $p$ và $q$ được lưu trữ trong bộ nhớ của nó. Ta sẽ giả sử rằng $p - 1$ và $q - 1$ không chia hết cho $3$. Hộp RSA được kết nối bằng cách nào đó với một máy tính, và nó đã cho máy tính biết tích $N = pq$; tuy nhiên, không một con người nào có thể khám phá ra các giá trị của $p$ và $q$ ngoại trừ bằng cách phân tích $N$ ra thừa số, bởi vì hộp RSA được thiết kế khéo léo để tự hủy nếu có ai đó cố tình can thiệp vào nó. Nói cách khác, nó sẽ xóa sạch bộ nhớ của mình nếu bị xóc nảy hoặc nếu bị chiếu bất kỳ bức xạ nào có thể làm thay đổi hoặc đọc ra dữ liệu được lưu trữ bên trong. Hơn nữa, hộp RSA đủ tin cậy để không bao giờ cần phải bảo trì; ta chỉ việc vứt bỏ nó và mua một cái khác, nếu có tình huống khẩn cấp phát sinh hoặc nếu nó bị hỏng hóc. Các thừa số nguyên tố $p$ và $q$ đã được sinh ra bởi chính hộp RSA, sử dụng một lược đồ nào đó dựa trên các hiện tượng ngẫu nhiên thực sự trong tự nhiên như tia vũ trụ. Điểm quan trọng là *không một ai* biết $p$ hay $q$, kể cả người hoặc tổ chức sở hữu hay có quyền truy cập vào hộp RSA này; chẳng có ích gì khi hối lộ hay tống tiền bất kỳ ai hoặc bắt giữ bất kỳ ai làm con tin nhằm tìm ra các thừa số của $N$.

Để gửi một thông điệp bí mật cho chủ sở hữu của một hộp RSA có số tích là $N$, bạn chia nhỏ thông điệp thành một dãy các số $(x_1, \ldots, x_k)$, trong đó mỗi $x_i$ nằm giữa $0$ và $N$; sau đó bạn truyền đi các số
$$(x_1^3 \bmod N, \, \ldots, \, x_k^3 \bmod N).$$
Hộp RSA, vì biết $p$ và $q$, có thể giải mã thông điệp, bởi vì nó đã tính trước một số $d < N$ sao cho $3d \equiv 1$ $\bigl(\text{modulo }(p - 1)(q - 1)\bigr)$; bây giờ nó có thể tính $(x^3)^d \bmod N = x$ trong một khoảng thời gian hợp lý, sử dụng phương pháp của Mục 4.6.3. Lẽ tự nhiên, hộp RSA giữ con số ma thuật $d$ này cho riêng mình; trên thực tế, hộp RSA có thể chọn chỉ ghi nhớ $d$ thay vì $p$ và $q$, bởi vì nhiệm vụ duy nhất của nó sau khi đã tính xong $N$ là bảo vệ bí mật của mình và lấy căn bậc ba $\bmod N$.

Một lược đồ mã hóa như vậy sẽ không hiệu quả nếu $x < \sqrt[3]{N}$, vì $x^3 \bmod N = x^3$ và căn bậc ba sẽ dễ dàng bị tìm ra. Luật lôgarit của các chữ số đầu trong Mục 4.2.4 hàm ý rằng vị trí đầu tiên $x_1$ của một thông điệp $k$ vị trí $(x_1, \ldots, x_k)$ sẽ nhỏ hơn $\sqrt[3]{N}$ trong khoảng $\frac{1}{3}$ số trường hợp, vì vậy đây là một vấn đề cần phải được giải quyết. Bài tập 32 trình bày một cách để tránh khó khăn này.

Tính an toàn của lược đồ mã hóa RSA dựa trên thực tế là chưa ai có thể khám phá ra cách lấy căn bậc ba $\bmod N$ mà không cần biết các thừa số của $N$. Có vẻ như sẽ không tìm thấy phương pháp nào như vậy, nhưng chúng ta không thể chắc chắn tuyệt đối. Cho đến nay, tất cả những gì có thể nói chắc chắn là mọi cách thông thường để tìm căn bậc ba đều sẽ thất bại. Ví dụ, về cơ bản chẳng có ích gì khi cố gắng tính số $d$ như một hàm của $N$; lý do là nếu biết $d$, hoặc thực ra nếu biết bất kỳ số $m$ nào có kích thước hợp lý sao cho $x^m \bmod N = 1$ đúng với một số lượng đáng kể các giá trị $x$, thì ta có thể tìm ra các thừa số của $N$ chỉ trong một vài bước nữa (xem bài tập 34). Như vậy, bất kỳ phương pháp tấn công nào dựa tường minh hay ngầm định vào việc tìm một số $m$ như vậy đều không thể tốt hơn việc phân tích ra thừa số.

Tuy nhiên, cần phải có một số biện pháp phòng ngừa. Nếu cùng một thông điệp được gửi tới ba người khác nhau trên một mạng máy tính, một người biết $x^3$ modulo $N_1$, $N_2$, và $N_3$ có thể khôi phục lại $x^3 \bmod N_1 N_2 N_3 = x^3$ bằng định lý thặng dư Trung Hoa,

<!-- [Vol. 2 | Book Page 405 | PDF Page 417] -->
nên $x$ sẽ không còn là bí mật nữa. Thật vậy, ngay cả khi một thông điệp "có gắn nhãn thời gian" $(2^{\lceil\lg t_i\rceil} x + t_i)^3 \bmod N_i$ được gửi tới bảy người khác nhau, với $t_i$ đã biết hoặc có thể đoán được, thì giá trị của $x$ vẫn có thể bị suy ra (xem bài tập 44). Do đó một số nhà mật mã học đã khuyến nghị mã hóa với số mũ $2^{16} + 1 = 65537$ thay vì $3$; số mũ này là số nguyên tố, và việc tính $x^{65537} \bmod N$ chỉ mất thời gian gấp khoảng $8.5$ lần so với việc tính $x^3 \bmod N$. [*CCITT Recommendations Blue Book* (Geneva: International Telecommunication Union, 1989), Fascicle VIII.8, Recommendation X.509, Annex C, trang 74–76.] Đề xuất ban đầu của Rivest, Shamir, và Adleman là mã hóa $x$ bằng $x^a \bmod N$ trong đó $a$ là một số mũ bất kỳ nguyên tố cùng nhau với $\varphi(N)$, chứ không chỉ $a = 3$; tuy nhiên, trong thực tế, ta ưa chuộng một số mũ giúp việc mã hóa nhanh hơn việc giải mã.

Các số $p$ và $q$ không nên chỉ đơn thuần là các số nguyên tố "ngẫu nhiên" để làm cho lược đồ RSA đạt hiệu quả. Chúng ta đã đề cập rằng $p - 1$ và $q - 1$ không được chia hết cho $3$, vì ta muốn đảm bảo rằng tồn tại duy nhất các căn bậc ba modulo $N$. Một điều kiện khác là $p - 1$ phải có ít nhất một thừa số nguyên tố rất lớn, và $q - 1$ cũng vậy; nếu không, $N$ có thể bị phân tích ra thừa số bằng thuật toán của bài tập 19. Trên thực tế, thuật toán đó về cơ bản dựa vào việc tìm một số khá nhỏ $m$ có tính chất là $x^m \bmod N$ thường xuyên bằng $1$, và chúng ta vừa thấy rằng một số $m$ như vậy là rất nguy hiểm. Khi $p - 1$ và $q - 1$ có các thừa số nguyên tố lớn $p_1$ và $q_1$, lý thuyết trong bài tập 34 hàm ý rằng $m$ hoặc là một bội của $p_1 q_1$ (do đó $m$ sẽ khó bị phát hiện) hoặc xác suất để $x^m \equiv 1$ sẽ nhỏ hơn $1/p_1 q_1$ (do đó $x^m \bmod N$ hầu như sẽ không bao giờ bằng $1$). Bên cạnh điều kiện này, ta không muốn $p$ và $q$ nằm gần nhau, kẻo Thuật toán D lại thành công trong việc tìm ra chúng; thực ra, ta cũng không muốn tỷ số $p/q$ nằm gần một phân số đơn giản, nếu không phép tổng quát hóa của Lehman cho Thuật toán C có thể tìm ra chúng.

Quy trình sau đây để sinh $p$ và $q$ gần như chắc chắn là không thể bị phá vỡ: Bắt đầu với một số ngẫu nhiên thực sự $p_0$ nằm giữa, chẳng hạn, $10^{80}$ và $10^{81}$. Tìm số nguyên tố đầu tiên $p_1$ lớn hơn $p_0$; việc này sẽ đòi hỏi phải kiểm tra khoảng $\frac{1}{2}\ln p_0 \approx 90$ số lẻ, và chỉ cần $p_1$ là một "số nguyên tố có khả năng" với xác suất $> 1 - 2^{-100}$ sau $50$ lần thử của Thuật toán P là đủ. Sau đó chọn một số ngẫu nhiên thực sự khác $p_2$ nằm giữa, chẳng hạn, $10^{39}$ và $10^{40}$. Tìm số nguyên tố đầu tiên $p$ có dạng $kp_1 + 1$ trong đó $k \ge p_2$, $k$ chẵn, và $k \equiv p_1$ (modulo $3$). Việc này sẽ đòi hỏi phải kiểm tra khoảng $\frac{1}{3}\ln p_1 p_2 \approx 90$ số trước khi tìm thấy một số nguyên tố $p$. Số nguyên tố $p$ sẽ dài khoảng $120$ chữ số; một cách xây dựng tương tự có thể được dùng để tìm một số nguyên tố $q$ dài khoảng $130$ chữ số. Để tăng cường bảo mật, có lẽ nên kiểm tra thêm rằng cả $p + 1$ lẫn $q + 1$ đều không được cấu thành hoàn toàn từ các thừa số nguyên tố khá nhỏ (xem bài tập 20). Tích $N = pq$, có bậc độ lớn vào khoảng $10^{250}$, lúc này đáp ứng mọi yêu cầu của chúng ta, và vào thời điểm hiện tại không thể tưởng tượng được rằng một số $N$ như vậy lại có thể bị phân tích ra thừa số.

Ví dụ, giả sử ta biết một phương pháp có thể phân tích một số $N$ có $250$ chữ số trong $N^{0.1}$ micro giây. Con số này lên tới $10^{25}$ micro giây, mà chỉ có $31{,}556{,}952{,}000{,}000\;\mu\text{s}$ mỗi năm, nên ta sẽ cần hơn $3 \times 10^{11}$ năm thời gian CPU để hoàn tất việc phân tích ra thừa số. Ngay cả khi một cơ quan chính phủ mua $10$ tỷ máy tính và cho tất cả chúng cùng giải quyết bài toán này, sẽ mất hơn $31$ năm trước khi một trong số chúng bẻ gãy được $N$ thành các thừa số;

<!-- [Vol. 2 | Book Page 406 | PDF Page 418] -->
trong khi đó, tin tức về việc chính phủ đã mua quá nhiều máy móc chuyên dụng như vậy sẽ bị rò rỉ ra ngoài, và mọi người sẽ bắt đầu chuyển sang sử dụng các số $N$ có $300$ chữ số.

Vì phương pháp mã hóa $x \mapsto x^3 \bmod N$ được mọi người biết đến, nên có thêm những ưu điểm khác bên cạnh thực tế là mật mã chỉ có thể được giải bởi hộp RSA. Những hệ thống "khóa công khai" (public key) như vậy lần đầu tiên được xem xét bởi W. Diffie và M. E. Hellman trong *IEEE Trans.* **IT-22** (1976), 644–654. Để làm ví dụ về những gì có thể thực hiện được khi phương pháp mã hóa là thông tin công khai, giả sử rằng Alice muốn liên lạc với Bob qua thư điện tử, và giả sử mỗi người trong số họ đều muốn các bức thư được *ký tên* sao cho người nhận có thể chắc chắn rằng không ai khác đang giả mạo bất kỳ thông điệp nào. Gọi $E_A(M)$ là hàm mã hóa cho các thông điệp $M$ gửi tới Alice, gọi $D_A(M)$ là phép giải mã được thực hiện bởi hộp RSA của Alice, và gọi $E_B(M)$, $D_B(M)$ là các hàm mã hóa và giải mã tương ứng cho hộp RSA của Bob. Khi đó Alice có thể gửi một thông điệp có chữ ký bằng cách gắn tên cô ấy và ngày tháng vào một thông điệp mật nào đó, rồi truyền $E_B\bigl(D_A(M)\bigr)$ tới Bob, sử dụng máy của cô ấy để tính $D_A(M)$. Khi Bob nhận được thông điệp này, hộp RSA của anh ấy chuyển đổi nó thành $D_A(M)$, và anh ấy biết $E_A$ nên anh ấy có thể tính $M = E_A\bigl(D_A(M)\bigr)$. Điều này sẽ thuyết phục anh ấy rằng thông điệp quả thực đến từ Alice; không ai khác có thể gửi đi thông điệp $D_A(M)$. (À, bản thân Bob bây giờ đã biết $D_A(M)$, nên anh ta có thể mạo danh Alice bằng cách chuyển $E_X\bigl(D_A(M)\bigr)$ cho Xavier. Để ngăn chặn bất kỳ âm mưu giả mạo nào như vậy, nội dung của $M$ phải chỉ rõ rằng bức thư đó chỉ dành riêng cho một mình Bob đọc.)

Chúng ta có thể hỏi, làm thế nào Alice và Bob biết được các hàm mã hóa $E_A$ và $E_B$ của nhau? Sẽ không ổn nếu chỉ đơn giản lưu trữ chúng trong một tệp công khai, vì một tên Charlie nào đó có thể can thiệp vào tệp đó, thay thế bằng một số $N$ do chính hắn tự tính ra; sau đó Charlie có thể lén lút chặn bắt và giải mã một thông điệp riêng tư trước khi Alice hay Bob kịp phát hiện ra có điều gì đó bất thường. Giải pháp là lưu giữ các số tích $N_A$ và $N_B$ trong một danh bạ công khai đặc biệt có hộp RSA của riêng nó và có số tích $N_D$ được công bố rộng rãi của riêng nó. Khi Alice muốn biết cách liên lạc với Bob, cô ấy hỏi danh bạ để lấy số tích của Bob; máy tính danh bạ sẽ gửi cho cô ấy một thông điệp *có chữ ký* cung cấp giá trị của $N_B$. Không ai có thể giả mạo một thông điệp như vậy, nên nó ắt phải hợp lệ.

Một phương án thay thế thú vị cho lược đồ RSA đã được đề xuất bởi Michael Rabin [MIT Lab. for Comp. Sci., báo cáo TR-212 (1979)], người đề nghị mã hóa bằng hàm $x^2 \bmod N$ thay vì $x^3 \bmod N$. Trong trường hợp này, cơ chế giải mã, mà ta có thể gọi là một hộp SQRT, trả về bốn thông điệp khác nhau; lý do là có bốn số khác nhau có cùng bình phương modulo $N$, cụ thể là $x$, $-x$, $fx \bmod N$, và $(-fx) \bmod N$, trong đó
$$f = (p^{q-1} - q^{p-1}) \bmod N.$$
Nếu ta thỏa thuận trước rằng $x$ là số chẵn, hoặc $x < \frac{1}{2}N$, thì sự nhập nhằng giảm xuống còn hai thông điệp, mà có lẽ chỉ một trong hai là có ý nghĩa. Trên thực tế, sự nhập nhằng này có thể được loại bỏ hoàn toàn, như được chỉ ra trong bài tập 35. Lược đồ của Rabin có tính chất quan trọng là có thể chứng minh được việc tìm căn bậc hai $\bmod N$ cũng khó ngang với việc tìm phép phân tích $N = pq$; bởi vì bằng cách lấy căn bậc hai của $x^2 \bmod N$ khi $x$ được chọn ngẫu nhiên, ta có cơ hội 50-50 để tìm thấy một giá trị $y$ sao

<!-- [Vol. 2 | Book Page 407 | PDF Page 419] -->
cho
$$x^2 \equiv y^2 \qquad \text{và} \qquad x \not\equiv \pm y,$$
sau đó $\gcd(x - y, N) = p$ hoặc $q$. Tuy nhiên, hệ thống này có một nhược điểm chí mạng dường như không xuất hiện trong lược đồ RSA (xem bài tập 33): Bất kỳ ai có quyền truy cập vào một hộp SQRT đều có thể dễ dàng xác định các thừa số của số $N$ của nó. Điều này không chỉ cho phép các nhân viên không trung thực gian lận, hoặc đe dọa tống tiền, mà nó còn cho phép người ta tiết lộ $p$ và $q$ của chính mình, để rồi sau đó họ có thể tuyên bố rằng "chữ ký" của họ trên một tài liệu đã truyền đi nào đó là đồ giả mạo. Như vậy, rõ ràng mục tiêu giao tiếp an toàn dẫn đến những bài toán tinh tế hoàn toàn khác biệt với những bài toán mà chúng ta thường đối mặt trong việc thiết kế và phân tích thuật toán.

**Các số nguyên tố lớn nhất được biết.** Chúng ta đã thảo luận một số phương pháp tính toán ở những nơi khác trong cuốn sách này đòi hỏi phải sử dụng các số nguyên tố lớn, và các kỹ thuật vừa mô tả có thể được dùng để tìm ra các số nguyên tố lên tới, chẳng hạn, $25$ chữ số hoặc ít hơn, một cách tương đối dễ dàng. Bảng 2 cho thấy mười số nguyên tố lớn nhất nhỏ hơn kích thước từ nhớ của các máy tính điển hình. (Một số số nguyên tố hữu ích khác xuất hiện trong lời giải của các bài tập 3.2.1.2–22 và 4.6.4–57.)

Thực ra, người ta đã biết những số nguyên tố lớn hơn rất nhiều ở các dạng đặc biệt, và đôi khi việc tìm ra các số nguyên tố lớn nhất có thể cũng rất quan trọng. Do đó, chúng ta hãy kết thúc mục này bằng cách tìm hiểu cách thức thú vị mà qua đó các số nguyên tố lớn nhất được biết một cách tường minh đã được khám phá. Những số nguyên tố như vậy có dạng $2^n - 1$, với các giá trị đặc biệt khác nhau của $n$, và vì thế chúng đặc biệt phù hợp với một số ứng dụng nhất định của máy tính nhị phân.

Một số có dạng $2^n - 1$ không thể là số nguyên tố trừ khi $n$ là số nguyên tố, vì $2^{uv} - 1$ chia hết cho $2^u - 1$. Vào năm 1644, Marin Mersenne đã làm những người cùng thời với ông kinh ngạc khi phát biểu rằng, về bản chất, các số $2^p - 1$ là số nguyên tố với $p = 2, 3, 5, 7, 13, 17, 19, 31, 67, 127, 257$, và không với bất kỳ số $p$ nào khác nhỏ hơn $257$. (Phát biểu này xuất hiện gắn liền với một cuộc thảo luận về các số hoàn hảo trong lời tựa của cuốn *Cogitata Physico-Mathematica* của ông. Kỳ lạ thay, ông cũng đưa ra nhận xét sau: "Để cho biết một số cho trước có $15$ hay $20$ chữ số có phải là số nguyên tố hay không, tất cả thời gian cũng sẽ không đủ cho phép thử, cho dù có tận dụng bất cứ điều gì đã được biết.") Mersenne, người thường xuyên trao đổi thư từ với Fermat, Descartes, và những người khác về các chủ đề tương tự trong những năm trước đó, đã không đưa ra chứng minh nào cho các khẳng định của mình, và trong hơn $200$ năm không ai biết liệu ông có đúng hay không. Euler đã chỉ ra rằng $2^{31} - 1$ là số nguyên tố vào năm 1772, sau khi đã cố gắng chứng minh điều này mà không thành công trong những năm trước đó. Khoảng $100$ năm sau, É. Lucas khám phá ra rằng $2^{127} - 1$ là số nguyên tố, nhưng $2^{67} - 1$ thì đáng ngờ; do đó Mersenne có thể không hoàn toàn chính xác. Sau đó I. M. Pervushin đã chứng minh vào năm 1883 rằng $2^{61} - 1$ là số nguyên tố [xem *Istoriko-Mat. Issledovaniĭa* **6** (1953), 559], và điều này đã làm dấy lên suy đoán rằng Mersenne chỉ mắc lỗi sao chép, viết nhầm $61$ thành $67$. Rốt cuộc những sai sót khác trong phát biểu của Mersenne cũng bị phát hiện; R. E. Powers [*AMM* **18** (1911), 195] đã chỉ ra rằng $2^{89} - 1$ là số nguyên tố, đúng như phỏng đoán của một số tác giả trước đó, và ba năm sau ông chứng minh rằng $2^{107} - 1$ cũng là số nguyên tố. M. Kraitchik tìm thấy vào năm 1922 rằng $2^{257} - 1$ *không* phải là số nguyên tố [xem cuốn *Recherches sur la Théorie des Nombres* (Paris: 1924), 21 của ông]; các lỗi tính toán có thể đã len lỏi vào các phép tính của ông, nhưng kết luận của ông hóa ra lại đúng.

<!-- [Vol. 2 | Book Page 408 | PDF Page 420] -->
**Bảng 2**
CÁC SỐ NGUYÊN TỐ HỮU ÍCH

$$\begin{array}{lrrrrrrrrrr}
\hline
N & a_1 & a_2 & a_3 & a_4 & a_5 & a_6 & a_7 & a_8 & a_9 & a_{10} \\
\hline
2^{15} & 19 & 49 & 51 & 55 & 61 & 75 & 81 & 115 & 121 & 135 \\
2^{16} & 15 & 17 & 39 & 57 & 87 & 89 & 99 & 113 & 117 & 123 \\
2^{17} & 1 & 9 & 13 & 31 & 49 & 61 & 63 & 85 & 91 & 99 \\
2^{18} & 5 & 11 & 17 & 23 & 33 & 35 & 41 & 65 & 75 & 93 \\
2^{19} & 1 & 19 & 27 & 31 & 45 & 57 & 67 & 69 & 85 & 87 \\
2^{20} & 3 & 5 & 17 & 27 & 59 & 69 & 129 & 143 & 153 & 185 \\
2^{21} & 9 & 19 & 21 & 55 & 61 & 69 & 105 & 111 & 121 & 129 \\
2^{22} & 3 & 17 & 27 & 33 & 57 & 87 & 105 & 113 & 117 & 123 \\
2^{23} & 15 & 21 & 27 & 37 & 61 & 69 & 135 & 147 & 157 & 159 \\
2^{24} & 3 & 17 & 33 & 63 & 75 & 77 & 89 & 95 & 117 & 167 \\
2^{25} & 39 & 49 & 61 & 85 & 91 & 115 & 141 & 159 & 165 & 183 \\
2^{26} & 5 & 27 & 45 & 87 & 101 & 107 & 111 & 117 & 125 & 135 \\
2^{27} & 39 & 79 & 111 & 115 & 135 & 187 & 199 & 219 & 231 & 235 \\
2^{28} & 57 & 89 & 95 & 119 & 125 & 143 & 165 & 183 & 213 & 273 \\
2^{29} & 3 & 33 & 43 & 63 & 73 & 75 & 93 & 99 & 121 & 133 \\
2^{30} & 35 & 41 & 83 & 101 & 105 & 107 & 135 & 153 & 161 & 173 \\
2^{31} & 1 & 19 & 61 & 69 & 85 & 99 & 105 & 151 & 159 & 171 \\
2^{32} & 5 & 17 & 65 & 99 & 107 & 135 & 153 & 185 & 209 & 267 \\
2^{33} & 9 & 25 & 49 & 79 & 105 & 285 & 301 & 303 & 321 & 355 \\
2^{34} & 41 & 77 & 113 & 131 & 143 & 165 & 185 & 207 & 227 & 281 \\
2^{35} & 31 & 49 & 61 & 69 & 79 & 121 & 141 & 247 & 309 & 325 \\
2^{36} & 5 & 17 & 23 & 65 & 117 & 137 & 159 & 173 & 189 & 233 \\
2^{37} & 25 & 31 & 45 & 69 & 123 & 141 & 199 & 201 & 351 & 375 \\
2^{38} & 45 & 87 & 107 & 131 & 153 & 185 & 191 & 227 & 231 & 257 \\
2^{39} & 7 & 19 & 67 & 91 & 135 & 165 & 219 & 231 & 241 & 301 \\
2^{40} & 87 & 167 & 195 & 203 & 213 & 285 & 293 & 299 & 389 & 437 \\
2^{41} & 21 & 31 & 55 & 63 & 73 & 75 & 91 & 111 & 133 & 139 \\
2^{42} & 11 & 17 & 33 & 53 & 65 & 143 & 161 & 165 & 215 & 227 \\
2^{43} & 57 & 67 & 117 & 175 & 255 & 267 & 291 & 309 & 319 & 369 \\
2^{44} & 17 & 117 & 119 & 129 & 143 & 149 & 287 & 327 & 359 & 377 \\
2^{45} & 55 & 69 & 81 & 93 & 121 & 133 & 139 & 159 & 193 & 229 \\
2^{46} & 21 & 57 & 63 & 77 & 167 & 197 & 237 & 287 & 305 & 311 \\
2^{47} & 115 & 127 & 147 & 279 & 297 & 339 & 435 & 541 & 619 & 649 \\
2^{48} & 59 & 65 & 89 & 93 & 147 & 165 & 189 & 233 & 243 & 257 \\[4pt]
2^{59} & 55 & 99 & 225 & 427 & 517 & 607 & 649 & 687 & 861 & 871 \\
2^{60} & 93 & 107 & 173 & 179 & 257 & 279 & 369 & 395 & 399 & 453 \\
2^{63} & 25 & 165 & 259 & 301 & 375 & 387 & 391 & 409 & 457 & 471 \\
2^{64} & 59 & 83 & 95 & 179 & 189 & 257 & 279 & 323 & 353 & 363 \\[4pt]
10^6 & 17 & 21 & 39 & 41 & 47 & 69 & 83 & 93 & 117 & 137 \\
10^7 & 9 & 27 & 29 & 57 & 63 & 69 & 71 & 93 & 99 & 111 \\
10^8 & 11 & 29 & 41 & 59 & 69 & 153 & 161 & 173 & 179 & 213 \\
10^9 & 63 & 71 & 107 & 117 & 203 & 239 & 243 & 249 & 261 & 267 \\
10^{10} & 33 & 57 & 71 & 119 & 149 & 167 & 183 & 213 & 219 & 231 \\
10^{11} & 23 & 53 & 57 & 93 & 129 & 149 & 167 & 171 & 179 & 231 \\
10^{12} & 11 & 39 & 41 & 63 & 101 & 123 & 137 & 143 & 153 & 233 \\
10^{16} & 63 & 83 & 113 & 149 & 183 & 191 & 329 & 357 & 359 & 369 \\
\hline
\end{array}$$

Mười số nguyên tố lớn nhất nhỏ hơn $N$ là $N - a_1$, $\ldots$, $N - a_{10}$.

<!-- [Vol. 2 | Book Page 409 | PDF Page 421] -->
Các số có dạng $2^p - 1$ ngày nay được gọi là các *số Mersenne*, và người ta biết rằng các số nguyên tố Mersenne thu được khi $p$ bằng
$$\begin{gathered}
2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127, 521, 607, 1279, 2203, 2281, \\
3217, 4253, 4423, 9689, 9941, 11213, 19937, 21701, 23209, 44497, 86243, \\
110503, 132049, 216091, 756839, 859433, 1257787, 1398269, 2976221.
\end{gathered} \tag{26}$$
Hầu hết các mục ở dòng dưới cùng đã được tìm thấy bởi David Slowinski và các cộng sự trong khi thử nghiệm các siêu máy tính mới [xem *J. Recreational Math.* **11** (1979), 258–261]; ông đã tìm ra $756839$, $859433$, và $1257787$ khi hợp tác với Paul Gage trong thập niên 1990. Tuy nhiên, hai số mũ lớn nhất hiện nay, $1398269$ và $2976221$, đã được tìm thấy tương ứng bởi Joel Armengaud và Gordon Spence bằng các máy tính cá nhân thông thường trên thị trường; họ sử dụng một chương trình của George Woltman, người đã phát động dự án Tìm kiếm Số nguyên tố Mersenne Lớn trên Internet (GIMPS) vào năm 1996. Lưu ý rằng số nguyên tố $8191 = 2^{13} - 1$ không xuất hiện trong (26); Mersenne đã phát biểu rằng $2^{8191} - 1$ là số nguyên tố, và những người khác từng phỏng đoán rằng bất kỳ số nguyên tố Mersenne nào có lẽ cũng đều có thể được dùng làm số mũ.

Việc tìm kiếm các số nguyên tố lớn đã không được thực hiện một cách có hệ thống, bởi vì người ta thường cố gắng lập một kỷ lục thế giới khó bị đánh bại thay vì dành thời gian cho các số mũ nhỏ hơn; chẳng hạn, $2^{132049} - 1$ đã được chứng minh là số nguyên tố vào năm 1983, và $2^{216091} - 1$ vào năm 1984, nhưng trường hợp $2^{110503} - 1$ thì mãi đến năm 1988 mới được khám phá. Do đó một hoặc nhiều số nguyên tố Mersenne chưa biết nhỏ hơn $2^{2976221} - 1$ vẫn có thể tồn tại. (Theo Woltman, tất cả các số mũ đến $1{,}000{,}000$ đã được kiểm tra tính đến ngày 26 tháng 5 năm 1997, và các tình nguyện viên của ông đang lấp đầy những khoảng trống còn lại một cách có hệ thống.)

Vì $2^{2976221} - 1$ có gần $900{,}000$ chữ số thập phân, rõ ràng là người ta đã phải sử dụng một số kỹ thuật đặc biệt để chứng minh rằng những con số như vậy là số nguyên tố. (Trên thực tế, lần kiểm chứng đầu tiên cho $2^{1257787} - 1$ vào ngày 12 tháng 4 năm 1996 chỉ mất chưa đầy $8.3$ giờ trên máy Cray T94. Lần kiểm chứng đầu tiên cho $2^{2976221} - 1$ vào tháng 8 năm 1997 mất $15$ ngày trên một máy PC Pentium 100 MHz.) Một cách hiệu quả để kiểm tra tính nguyên tố của một số Mersenne cho trước $2^p - 1$ lần đầu tiên được nghĩ ra bởi É. Lucas [*Amer. J. Math.* **1** (1878), 184–239, 289–321, đặc biệt là trang 316] và được cải tiến bởi D. H. Lehmer [*Annals of Math.* **31** (1930), 419–448, đặc biệt là trang 443]. Phép kiểm tra Lucas–Lehmer, vốn là một trường hợp đặc biệt của phương pháp hiện đang được sử dụng để kiểm tra tính nguyên tố của $n$ khi biết các thừa số của $n + 1$, có nội dung như sau:

**Định lý L.** *Cho $q$ là một số nguyên tố lẻ, và định nghĩa dãy $\langle L_n \rangle$ theo quy tắc*
$$L_0 = 4, \qquad L_{n+1} = (L_n^2 - 2) \bmod (2^q - 1). \tag{27}$$
*Khi đó $2^q - 1$ là số nguyên tố khi và chỉ khi $L_{q-2} = 0$.*

Ví dụ, $2^3 - 1$ là số nguyên tố vì $L_1 = (4^2 - 2) \bmod 7 = 0$. Phép kiểm tra này đặc biệt phù hợp với các máy tính nhị phân, vì việc tính toán $\bmod (2^q - 1)$ rất thuận tiện; xem Mục 4.3.2. Bài tập 4.3.2–14 giải thích cách tiết kiệm thời gian khi $q$ cực kỳ lớn.

*Chứng minh.* Chúng ta sẽ chứng minh Định lý L chỉ bằng những nguyên lý rất đơn giản của lý thuyết số, thông qua việc khảo sát một số đặc điểm của các dãy truy hồi vốn tự bản thân chúng cũng

<!-- [Vol. 2 | Book Page 410 | PDF Page 422] -->
đáng quan tâm. Hãy xét các dãy $\langle U_n \rangle$ và $\langle V_n \rangle$ được định nghĩa bởi
$$\begin{aligned}
U_0 &= 0, & U_1 &= 1, & U_{n+1} &= 4U_n - U_{n-1}; \\
V_0 &= 2, & V_1 &= 4, & V_{n+1} &= 4V_n - V_{n-1}.
\end{aligned} \tag{28}$$
Các phương trình sau đây dễ dàng được chứng minh bằng quy nạp:
$$\begin{aligned}
V_n &= U_{n+1} - U_{n-1}; \tag{29} \\
U_n &= \bigl((2 + \sqrt{3}\,)^n - (2 - \sqrt{3}\,)^n\bigr) / \sqrt{12}; \tag{30} \\
V_n &= (2 + \sqrt{3}\,)^n + (2 - \sqrt{3}\,)^n; \tag{31} \\
U_{m+n} &= U_m U_{n+1} - U_{m-1} U_n. \tag{32}
\end{aligned}$$
Bây giờ ta hãy chứng minh một kết quả phụ, khi $p$ là số nguyên tố và $e \ge 1$:
$$\text{nếu} \qquad U_n \equiv 0 \text{ (modulo $p^e$)} \qquad \text{thì} \qquad U_{np} \equiv 0 \text{ (modulo $p^{e+1}$)}. \tag{33}$$
Điều này suy ra từ những xem xét tổng quát hơn của bài tập 3.2.2–11, nhưng có thể đưa ra một chứng minh trực tiếp cho dãy (28). Giả sử rằng $U_n = b p^e$, $U_{n+1} = a$. Theo (32) và (28), $U_{2n} = b p^e(2a - 4b p^e) \equiv 2a U_n$ (modulo $p^{e+1}$), trong khi ta có $U_{2n+1} = U_{n+1}^2 - U_n^2 \equiv a^2$. Tương tự, $U_{3n} = U_{2n+1} U_n - U_{2n} U_{n-1} \equiv 3a^2 U_n$ và $U_{3n+1} = U_{2n+1} U_{n+1} - U_{2n} U_n \equiv a^3$. Tổng quát,
$$U_{kn} \equiv k a^{k-1} U_n \qquad \text{và} \qquad U_{kn+1} \equiv a^k \text{ (modulo $p^{e+1}$)},$$
nên (33) suy ra nếu ta lấy $k = p$.

Từ các công thức (30) và (31), ta có thể thu được các biểu thức khác cho $U_n$ và $V_n$, khai triển $(2 \pm \sqrt{3}\,)^n$ bằng định lý nhị thức:
$$U_n = \sum_k \binom{n}{2k + 1} 2^{n-2k-1} 3^k, \qquad V_n = \sum_k \binom{n}{2k} 2^{n-2k+1} 3^k. \tag{34}$$
Bây giờ nếu ta đặt $n = p$, trong đó $p$ là một số nguyên tố lẻ, và nếu sử dụng sự kiện là $\binom{p}{k}$ là bội của $p$ ngoại trừ khi $k = 0$ hoặc $k = p$, ta tìm thấy rằng
$$U_p \equiv 3^{(p-1)/2}, \qquad V_p \equiv 4 \qquad \text{(modulo $p$)}. \tag{35}$$
Nếu $p \ne 3$, định lý Fermat cho ta biết rằng $3^{p-1} \equiv 1$; do đó $\bigl(3^{(p-1)/2} - 1\bigr) \times \bigl(3^{(p-1)/2} + 1\bigr) \equiv 0$, và $3^{(p-1)/2} \equiv \pm 1$. Khi $U_p \equiv -1$, ta có $U_{p+1} = 4U_p - U_{p-1} = 4U_p + V_p - U_{p+1} \equiv -U_{p+1}$; suy ra $U_{p+1} \bmod p = 0$. Khi $U_p \equiv +1$, ta có $U_{p-1} = 4U_p - U_{p+1} = 4U_p - V_p - U_{p-1} \equiv -U_{p-1}$; suy ra $U_{p-1} \bmod p = 0$. Ta đã chứng minh được rằng, với mọi số nguyên tố $p$, tồn tại một số nguyên $\epsilon(p)$ sao cho
$$U_{p + \epsilon(p)} \bmod p = 0, \qquad |\epsilon(p)| \le 1. \tag{36}$$

Bây giờ nếu $N$ là một số nguyên dương bất kỳ, và nếu $m = m(N)$ là số nguyên dương nhỏ nhất sao cho $U_{m(N)} \bmod N = 0$, ta có
$$U_n \bmod N = 0 \qquad \text{khi và chỉ khi} \qquad n \text{ là bội của } m(N). \tag{37}$$
(Số $m(N)$ này được gọi là *hạng xuất hiện* (rank of apparition) của $N$ trong dãy.) Để chứng minh (37), hãy nhận xét rằng dãy $U_m, U_{m+1}, U_{m+2}, \ldots$ đồng dư

<!-- [Vol. 2 | Book Page 411 | PDF Page 423] -->
(modulo $N$) với $aU_0, aU_1, aU_2, \ldots$, trong đó $a = U_{m+1} \bmod N$ nguyên tố cùng nhau với $N$ bởi vì $\gcd(U_n, U_{n+1}) = 1$.

Khi các bước chuẩn bị này đã xong xuôi, chúng ta sẵn sàng chứng minh Định lý L. Theo (27) và quy nạp,
$$L_n = V_{2^n} \bmod (2^q - 1). \tag{38}$$
Hơn nữa, đồng nhất thức $2U_{n+1} = 4U_n + V_n$ hàm ý rằng $\gcd(U_n, V_n) \le 2$, vì bất kỳ ước số chung nào của $U_n$ và $V_n$ đều phải chia hết $U_n$ và $2U_{n+1}$, trong khi $U_n \perp U_{n+1}$. Vậy $U_n$ và $V_n$ không có thừa số lẻ chung nào, và nếu $L_{q-2} = 0$ ta phải có
$$\begin{aligned}
U_{2^{q-1}} = U_{2^{q-2}} V_{2^{q-2}} &\equiv 0 \text{ (modulo $2^q - 1$)}, \\
U_{2^{q-2}} &\not\equiv 0 \text{ (modulo $2^q - 1$)}.
\end{aligned}$$

Bây giờ nếu $m = m(2^q - 1)$ là hạng xuất hiện của $2^q - 1$, nó phải là ước số của $2^{q-1}$ nhưng không phải là ước số của $2^{q-2}$; như vậy $m = 2^{q-1}$. Ta sẽ chứng minh rằng do đó $n = 2^q - 1$ phải là số nguyên tố: Giả sử phân tích ra thừa số của $n$ là $p_1^{e_1} \ldots p_r^{e_r}$. Mọi số nguyên tố $p_j$ đều lớn hơn $3$, vì $n$ là số lẻ và đồng dư với $(-1)^q - 1 = -2$ (modulo $3$). Từ (33), (36), và (37) ta biết rằng $U_t \equiv 0$ (modulo $2^q - 1$), trong đó
$$t = \operatorname{lcm}\bigl(p_1^{e_1-1}(p_1 + \epsilon_1), \, \ldots, \, p_r^{e_r-1}(p_r + \epsilon_r)\bigr),$$
và mỗi $\epsilon_j$ bằng $\pm 1$. Suy ra rằng $t$ là bội của $m = 2^{q-1}$. Đặt $n_0 = \prod_{j=1}^r p_j^{e_j-1}(p_j + \epsilon_j)$; ta có $n_0 \le \prod_{j=1}^r p_j^{e_j-1}(p_j + \frac{1}{5} p_j) = (\frac{6}{5})^r n$. Ngoài ra, bởi vì $p_j + \epsilon_j$ là số chẵn, $t \le n_0 / 2^{r-1}$, do một thừa số hai bị mất đi mỗi khi lấy bội số chung nhỏ nhất của hai số chẵn. Kết hợp các kết quả này lại, ta có $m \le t \le 2(\frac{3}{5})^r n < 4(\frac{3}{5})^r m < 3m$; do đó $r \le 2$ và $t = m$ hoặc $t = 2m$, một lũy thừa của $2$. Vì vậy $e_1 = 1$, $e_r = 1$, và nếu $n$ không phải là số nguyên tố ta phải có $n = 2^q - 1 = (2^k + 1)(2^l - 1)$ trong đó $2^k + 1$ và $2^l - 1$ là các số nguyên tố. Phép phân tích vừa nêu hiển nhiên là không thể xảy ra khi $q$ lẻ, vậy $n$ là số nguyên tố.

Ngược lại, giả sử rằng $n = 2^q - 1$ là số nguyên tố; ta phải chỉ ra rằng $V_{2^{q-2}} \equiv 0$ (modulo $n$). Cho mục đích này, chỉ cần chứng minh rằng $V_{2^{q-1}} \equiv -2$ (modulo $n$) là đủ, vì $V_{2^{q-1}} = (V_{2^{q-2}})^2 - 2$. Bây giờ
$$\begin{aligned}
V_{2^{q-1}} &= \bigl((\sqrt{2} + \sqrt{6}\,)/2\bigr)^{n+1} + \bigl((\sqrt{2} - \sqrt{6}\,)/2\bigr)^{n+1} \\
&= 2^{-n} \sum_k \binom{n + 1}{2k} \sqrt{2}^{\,n+1-2k} \sqrt{6}^{\,2k} = 2^{(1-n)/2} \sum_k \binom{n + 1}{2k} 3^k.
\end{aligned}$$
Vì $n$ là một số nguyên tố lẻ, hệ số nhị thức
$$\binom{n + 1}{2k} = \binom{n}{2k} + \binom{n}{2k - 1}$$
chia hết cho $n$ ngoại trừ khi $2k = 0$ và $2k = n + 1$; do đó
$$2^{(n-1)/2} V_{2^{q-1}} \equiv 1 + 3^{(n+1)/2} \text{ (modulo $n$)}.$$
Ở đây $2 \equiv (2^{(q+1)/2})^2$, nên $2^{(n-1)/2} \equiv (2^{(q+1)/2})^{(n-1)} \equiv 1$ theo định lý Fermat. Cuối cùng, theo một trường hợp đơn giản của luật tương hỗ bậc hai (xem bài tập 23), $3^{(n-1)/2} \equiv -1$, vì $n \bmod 3 = 1$ và $n \bmod 4 = 3$. Điều này có nghĩa là $V_{2^{q-1}} \equiv -2$, nên ta phải có $V_{2^{q-2}} \equiv 0$ như mong muốn. $\blacksquare$

<!-- [Vol. 2 | Book Page 412 | PDF Page 424] -->
Một tác giả khuyết danh mà các tác phẩm hiện đang được lưu giữ tại các thư viện ở Ý đã khám phá ra từ trước năm 1460 rằng $2^{17} - 1$ và $2^{19} - 1$ là các số nguyên tố [xem E. Picutti, *Historia Math.* **16** (1989), 123–136]. Kể từ đó trở đi, các số nguyên tố lớn nhất được biết một cách tường minh trên thế giới hầu như luôn luôn là các số nguyên tố Mersenne. Nhưng tình hình có thể sẽ thay đổi, vì các số nguyên tố Mersenne đang ngày càng khó tìm hơn, và vì bài tập 27 trình bày một phép kiểm tra hiệu quả cho các số nguyên tố thuộc những dạng khác.

## BÀI TẬP

**1.** $[10]$ Nếu dãy $d_0, d_1, d_2, \ldots$ gồm các ước số thử trong Thuật toán A chứa một số không phải là số nguyên tố, tại sao số đó sẽ không bao giờ xuất hiện ở đầu ra?

**2.** $[15]$ Nếu biết trước rằng đầu vào $N$ của Thuật toán A bằng $3$ hoặc lớn hơn, có thể bỏ qua bước A2 được không?

**3.** $[M20]$ Chứng minh rằng tồn tại một số $P$ có tính chất sau: Nếu $1000 \le n \le 1000000$, thì $n$ là số nguyên tố khi và chỉ khi $\gcd(n, P) = 1$.

**4.** $[M29]$ Theo ký hiệu của bài tập 3.1–7 và Mục 1.2.11.3, hãy chứng minh rằng giá trị trung bình của số $n$ nhỏ nhất sao cho $X_n = X_{\ell(n)-1}$ nằm giữa $1.5 Q(m) - 0.5$ và $1.625 Q(m) - 0.5$.

**5.** $[21]$ Sử dụng phương pháp Fermat (Thuật toán D) để tìm bằng tay các thừa số của $11111$, khi các modulo là $3, 5, 7, 8$, và $11$.

**6.** $[M24]$ Nếu $p$ là một số nguyên tố lẻ và nếu $N$ không phải là bội của $p$, hãy chứng minh rằng số các số nguyên $x$ sao cho $0 \le x < p$ và $x^2 - N \equiv y^2$ (modulo $p$) có nghiệm $y$ là bằng $(p \pm 1)/2$.

**7.** $[25]$ Hãy thảo luận các vấn đề của việc lập trình sàng của Thuật toán D trên một máy tính nhị phân khi các mục bảng cho modulo $m_i$ không lấp đầy vừa khít một số nguyên lần các từ nhớ.

**► 8.** $[23]$ (*Sàng Eratosthenes*, thế kỷ thứ 3 TCN.) Quy trình sau đây hiển nhiên tìm ra tất cả các số nguyên tố lẻ nhỏ hơn một số nguyên cho trước $N$, vì nó loại bỏ tất cả các hợp số: Bắt đầu với tất cả các số lẻ giữa $1$ và $N$; sau đó lần lượt gạch bỏ các bội số $p_k^2, p_k(p_k + 2), p_k(p_k + 4), \ldots$, của số nguyên tố thứ $k$ là $p_k$, với $k = 2, 3, 4, \ldots$, cho đến khi đạt tới một số nguyên tố $p_k$ có $p_k^2 > N$.

Hãy chỉ ra cách điều chỉnh quy trình vừa mô tả thành một thuật toán trực tiếp phù hợp để tính toán hiệu quả trên máy tính, mà không sử dụng phép nhân nào.

**9.** $[M25]$ Cho $n$ là một số lẻ, $n \ge 3$. Chứng minh rằng nếu số $\lambda(n)$ của Định lý 3.2.1.2B là một ước số của $n - 1$ nhưng không bằng $n - 1$, thì $n$ phải có dạng $p_1 p_2 \ldots p_t$ trong đó các $p$ là những số nguyên tố phân biệt và $t \ge 3$.

**► 10.** $[M26]$ (John Selfridge.) Chứng minh rằng nếu, ứng với mỗi ước số nguyên tố $p$ của $n - 1$, tồn tại một số $x_p$ sao cho $x_p^{(n-1)/p} \bmod n \ne 1$ nhưng $x_p^{n-1} \bmod n = 1$, thì $n$ là số nguyên tố.

**11.** $[M20]$ Thuật toán E cho những đầu ra nào khi $N = 197209$, $k = 5$, $m = 1$? [*Gợi ý:* $\sqrt{5 \cdot 197209} = 992 + /\!/\overline{1, 495, 2, 495, 1, 1984}/\!/$.]

**► 12.** $[M28]$ Hãy thiết kế một thuật toán sử dụng các đầu ra của Thuật toán E để tìm một thừa số thực sự của $N$, với điều kiện Thuật toán E đã tạo ra đủ số lượng đầu ra để suy ra một nghiệm của (18).

**13.** $[HM25]$ (J. D. Dixon.) Chứng minh rằng bất cứ khi nào thuật toán của bài tập 12 nhận được một nghiệm $(x, e_0, \ldots, e_m)$ mà các số mũ của nó phụ thuộc tuyến tính modulo $2$

<!-- [Vol. 2 | Book Page 413 | PDF Page 425] -->
vào các số mũ của các nghiệm trước đó, thì xác suất không tìm thấy một phép phân tích ra thừa số là $2^{1-d}$, khi $N$ có $d$ thừa số nguyên tố phân biệt và $x$ được chọn ngẫu nhiên.

**14.** $[M20]$ Chứng minh rằng số $T$ ở bước E3 của Thuật toán E sẽ không bao giờ là bội của một số nguyên tố lẻ $p$ mà tại đó $(kN)^{(p-1)/2} \bmod p > 1$.

**► 15.** $[M34]$ (Lucas và Lehmer.) Cho $P$ và $Q$ là các số nguyên nguyên tố cùng nhau, và đặt $U_0 = 0$, $U_1 = 1$, $U_{n+1} = P U_n - Q U_{n-1}$ với $n \ge 1$. Chứng minh rằng nếu $N$ là một số nguyên dương nguyên tố cùng nhau với $2P^2 - 8Q$, và nếu $U_{N+1} \bmod N = 0$, trong khi $U_{(N+1)/p} \bmod N \ne 0$ với mỗi số nguyên tố $p$ chia hết $N + 1$, thì $N$ là số nguyên tố. (Điều này mang lại một phép kiểm tra tính nguyên tố khi biết các thừa số của $N + 1$ thay vì các thừa số của $N - 1$. Ta có thể tính $U_m$ trong $O(\log m)$ bước giống như trong bài tập 4.6.3–26.) [*Gợi ý:* Xem chứng minh của Định lý L.]

**16.** $[M50]$ Có tồn tại vô hạn số nguyên tố Mersenne hay không?

**17.** $[M25]$ (V. R. Pratt.) Một chứng minh đầy đủ về tính nguyên tố bằng mệnh đề đảo của định lý Fermat có dạng một cái cây mà các nút của nó có dạng $(q, x)$, trong đó $q$ và $x$ là các số nguyên dương thỏa mãn các điều kiện số học sau: (i) Nếu $(q_1, x_1), \ldots, (q_t, x_t)$ là các nút con của $(q, x)$ thì $q = q_1 \ldots q_t + 1$. [Đặc biệt, nếu $(q, x)$ không có nút con, thì $q = 2$.] (ii) Nếu $(r, y)$ là một nút con của $(q, x)$, thì $x^{(q-1)/r} \bmod q \ne 1$. (iii) Với mỗi nút $(q, x)$, ta có $x^{q-1} \bmod q = 1$. Từ các điều kiện này suy ra rằng $q$ là số nguyên tố và $x$ là một căn nguyên thủy modulo $q$, đối với mọi nút $(q, x)$. [Ví dụ, cây

![Cây chứng chỉ nguyên tố Pratt cho 1009](../../assets/vol2/fig_4_5_4_ex17.png)

chứng minh rằng $1009$ là số nguyên tố.] Hãy chứng minh rằng một cây như vậy với gốc $(q, x)$ có nhiều nhất là $f(q)$ nút, trong đó $f$ là một hàm tăng khá chậm.

**► 18.** $[HM23]$ Hãy đưa ra một chứng minh gợi mở (heuristic) cho (7), tương tự như cách thiết lập (6) trong bài học. Xác suất xấp xỉ để $p_{t-1} \le \sqrt{p_t}\,$ là bao nhiêu?

**► 19.** $[M25]$ (J. M. Pollard.) Hãy chỉ ra cách tính một số $M$ chia hết cho mọi số nguyên tố lẻ $p$ sao cho $p - 1$ là một ước số của một số cho trước $D$ nào đó. [*Gợi ý:* Xét các số có dạng $a^n - 1$.] Một số $M$ như vậy rất hữu ích trong việc phân tích ra thừa số, bởi vì bằng cách tính $\gcd(M, N)$ ta có thể tìm ra một thừa số của $N$. Hãy mở rộng ý tưởng này thành một phương pháp hiệu quả có xác suất cao tìm ra các thừa số nguyên tố $p$ của một số lớn cho trước $N$, khi tất cả các thừa số lũy thừa nguyên tố của $p - 1$ đều nhỏ hơn $10^3$ ngoại trừ nhiều nhất một thừa số nguyên tố nhỏ hơn $10^5$. [Ví dụ, số nguyên tố lớn thứ hai chia hết (15) sẽ được phát hiện bởi phương pháp này, vì nó bằng $1 + 2^4 \cdot 5^2 \cdot 67 \cdot 107 \cdot 199 \cdot 41231$.]

**20.** $[M40]$ Xét bài tập 19 với $p + 1$ thay cho $p - 1$.

**21.** $[M49]$ (R. K. Guy.) Gọi $m(p)$ là số bước lặp mà Thuật toán B cần để loại bỏ thừa số nguyên tố $p$. Liệu có phải $m(p) = O(\sqrt{p \log p}\,)$ khi $p \to \infty$ hay không?

**► 22.** $[M30]$ (M. O. Rabin.) Gọi $p_n$ là xác suất để Thuật toán P đoán sai, khi cho trước $n$. Chứng minh rằng $p_n < \frac{1}{4}$ với mọi $n$.

**23.** $[M35]$ *Ký hiệu Jacobi* $\bigl(\frac{p}{q}\bigr)$ được định nghĩa là bằng $-1$, $0$, hoặc $+1$ với mọi số nguyên $p \ge 0$ và mọi số nguyên lẻ $q > 1$ theo các quy tắc $\bigl(\frac{p}{q}\bigr) \equiv p^{(q-1)/2}$ (modulo $q$) khi $q$ là số nguyên tố;

<!-- [Vol. 2 | Book Page 414 | PDF Page 426] -->
$\bigl(\frac{p}{q}\bigr) = \bigl(\frac{p}{q_1}\bigr) \ldots \bigl(\frac{p}{q_t}\bigr)$ khi $q$ là tích $q_1 \ldots q_t$ của $t$ số nguyên tố (không nhất thiết phân biệt). Như vậy nó tổng quát hóa ký hiệu Legendre của bài tập 1.2.4–47.
- a) Chứng minh rằng $\bigl(\frac{p}{q}\bigr)$ thỏa mãn các hệ thức sau đây, do đó nó có thể được tính một cách hiệu quả: $\bigl(\frac{0}{q}\bigr) = 0$; $\bigl(\frac{1}{q}\bigr) = 1$; $\bigl(\frac{p}{q}\bigr) = \bigl(\frac{p \bmod q}{q}\bigr)$; $\bigl(\frac{2}{q}\bigr) = (-1)^{(q^2-1)/8}$; $\bigl(\frac{pp'}{q}\bigr) = \bigl(\frac{p}{q}\bigr)\bigl(\frac{p'}{q}\bigr)$; $\bigl(\frac{p}{q}\bigr) = (-1)^{(p-1)(q-1)/4} \bigl(\frac{q}{p}\bigr)$ nếu cả $p$ và $q$ đều lẻ. [Luật cuối cùng, vốn là một hệ thức tương hỗ quy việc tính $\bigl(\frac{p}{q}\bigr)$ về việc tính $\bigl(\frac{q}{p}\bigr)$, đã được chứng minh trong bài tập 1.2.4–47(d) khi cả $p$ và $q$ đều là số nguyên tố, nên bạn có thể giả sử tính đúng đắn của nó trong trường hợp đặc biệt đó.]
- b) (Solovay và Strassen.) Chứng minh rằng nếu $n$ lẻ nhưng không phải là số nguyên tố, số các số nguyên $x$ sao cho $1 \le x < n$ và $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$) nhiều nhất là $\frac{1}{2}\varphi(n)$. (Như vậy, quy trình kiểm tra sau đây xác định đúng xem một số $n$ cho trước có phải là số nguyên tố hay không, với xác suất ít nhất là $1/2$ đối với mọi $n$ cố định: "Sinh ngẫu nhiên $x$ với $1 \le x < n$. Nếu $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$), nói rằng $n$ có khả năng là số nguyên tố, ngược lại nói rằng $n$ chắc chắn không phải là số nguyên tố.")
- c) (L. Monier.) Chứng minh rằng nếu $n$ và $x$ là những số mà Thuật toán P kết luận rằng "$n$ có khả năng là số nguyên tố", thì $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$). [Do đó Thuật toán P luôn vượt trội hơn phép kiểm tra trong (b).]

**► 24.** $[M25]$ (L. Adleman.) Khi $n > 1$ và $x > 1$ là các số nguyên, $n$ lẻ, ta hãy nói rằng $n$ "vượt qua phép thử $x$ của Thuật toán P" nếu hoặc $x \bmod n = 0$ hoặc các bước P2–P5 dẫn đến kết luận rằng $n$ có khả năng là số nguyên tố. Chứng minh rằng, với bất kỳ $N$ nào, tồn tại một tập hợp các số nguyên dương $x_1, \ldots, x_m \le N$ với $m \le \lfloor\lg N\rfloor$ sao cho một số nguyên dương lẻ trong khoảng $1 < n \le N$ là số nguyên tố khi và chỉ khi nó vượt qua phép thử $x$ của Thuật toán P đối với $x = x_1 \bmod n$, $\ldots$, $x = x_m \bmod n$. Như vậy, phép kiểm tra xác suất cho tính nguyên tố về nguyên tắc có thể được chuyển đổi thành một phép kiểm tra hiệu quả không phụ thuộc vào may rủi. (Bạn không cần chỉ ra cách tính các $x_j$ một cách hiệu quả; chỉ cần chứng minh rằng chúng tồn tại.)

**25.** $[HM41]$ (B. Riemann.) Chứng minh rằng
$$\pi(x) + \frac{\pi(x^{1/2})}{2} + \frac{\pi(x^{1/3})}{3} + \cdots = \int_2^x \frac{dt}{\ln t} - 2 \sum \int_{-\infty}^\sigma \frac{e^{(t+i\tau)\ln x}\,dt}{t + i\tau} + O(1),$$
trong đó tổng được lấy trên tất cả các số phức $\sigma + i\tau$ sao cho $\tau > 0$ và $\zeta(\sigma + i\tau) = 0$.

**► 26.** $[M25]$ (H. C. Pocklington, 1914.) Đặt $N = fr + 1$, trong đó $0 < r \le f + 1$. Chứng minh rằng $N$ là số nguyên tố nếu, ứng với mỗi ước số nguyên tố $p$ của $f$, tồn tại một số nguyên $x_p$ sao cho $x_p^{N-1} \bmod N = \gcd\bigl(x_p^{(N-1)/p} - 1, N\bigr) = 1$.

**► 27.** $[M30]$ Chứng minh rằng có một cách để kiểm tra tính nguyên tố cho các số có dạng $N = 5 \cdot 2^n + 1$, sử dụng số phép bình phương $\bmod N$ xấp xỉ bằng với phép kiểm tra Lucas–Lehmer cho các số nguyên tố Mersenne trong Định lý L. [*Gợi ý:* Xem bài tập trước.]

**28.** $[M27]$ Cho một số nguyên tố $p$ và một số nguyên dương $d$, giá trị của $f(p, d)$, tức số lần trung bình mà $p$ chia hết $A^2 - dB^2$ (tính cả bội), là bao nhiêu khi $A$ và $B$ là các số nguyên ngẫu nhiên độc lập ngoại trừ điều kiện $A \perp B$?

**29.** $[M25]$ Chứng minh rằng số các số nguyên dương $\le n$ có các thừa số nguyên tố đều nằm trong một tập hợp các số nguyên tố cho trước $\{p_1, \ldots, p_m\}$ ít nhất là $m^r / r!$, khi $r = \lfloor\log n / \log p_m\rfloor$ và $p_1 < \cdots < p_m$.

**30.** $[HM35]$ (J. D. Dixon và Claus-Peter Schnorr.) Giả sử $p_1 < \cdots < p_m$ là các số nguyên tố không chia hết số lẻ $N$, và gọi $r$ là một số nguyên chẵn $\le \log N / \log p_m$. Chứng minh rằng số các số nguyên $X$ trong khoảng $0 \le X < N$ sao cho $X^2 \bmod N =$

<!-- [Vol. 2 | Book Page 415 | PDF Page 427] -->
$p_1^{e_1} \ldots p_m^{e_m}$ ít nhất là $m^r / r!$. *Gợi ý:* Giả sử phân tích ra thừa số nguyên tố của $N$ là $q_1^{f_1} \ldots q_d^{f_d}$. Chứng minh rằng một dãy số mũ $(e_1, \ldots, e_m)$ dẫn đến $2^d$ nghiệm $X$ bất cứ khi nào ta có $e_1 + \cdots + e_m \le r$ và $p_1^{e_1} \ldots p_m^{e_m}$ là một thặng dư chính phương modulo $q_i$ với $1 \le i \le d$. Những dãy số mũ như vậy có thể thu được dưới dạng các cặp có thứ tự $(e_1', \ldots, e_m'; e_1'', \ldots, e_m'')$ trong đó $e_1' + \cdots + e_m' \le \frac{1}{2}r$ và $e_1'' + \cdots + e_m'' \le \frac{1}{2}r$ và
$$\bigl(p_1^{e_1'} \ldots p_m^{e_m'}\bigr)^{(q_i - 1)/2} \equiv \bigl(p_1^{e_1''} \ldots p_m^{e_m''}\bigr)^{(q_i - 1)/2} \text{ (modulo $q_i$)} \qquad \text{với } 1 \le i \le d.$$

**31.** $[M20]$ Sử dụng bài tập 1.2.10–21 để ước lượng xác suất thuật toán phân tích ra thừa số của Dixon (như được mô tả trước Định lý D) thu được ít hơn $2m$ đầu ra.

**► 32.** $[M21]$ Hãy chỉ ra cách sửa đổi lược đồ mã hóa RSA sao cho không gặp vấn đề gì với các thông điệp $< \sqrt[3]{N}$, theo cách không làm tăng đáng kể độ dài của các thông điệp.

**33.** $[M50]$ Chứng minh hoặc bác bỏ: Nếu tồn tại một thuật toán tương đối hiệu quả có xác suất không nhỏ để tìm được $x \bmod N$, khi cho trước một số $N = pq$ có các thừa số nguyên tố thỏa mãn $p \equiv q \equiv 2$ (modulo $3$) và cho trước giá trị của $x^3 \bmod N$, thì tồn tại một thuật toán tương đối hiệu quả có xác suất không nhỏ để tìm được các thừa số của $N$. [Nếu điều này chứng minh được, nó sẽ không chỉ cho thấy bài toán căn bậc ba khó ngang với bài toán phân tích ra thừa số, mà còn chỉ ra rằng lược đồ RSA cũng mắc phải cùng nhược điểm chí mạng như lược đồ SQRT.]

**34.** $[M30]$ (Peter Weinberger.) Giả sử $N = pq$ trong lược đồ RSA, và giả sử bạn biết một số $m$ sao cho $x^m \bmod N = 1$ đối với ít nhất $10^{-12}$ trong tất cả các số nguyên dương $x$. Hãy giải thích cách bạn có thể tiến hành phân tích $N$ ra thừa số mà không gặp nhiều khó khăn, nếu $m$ không quá lớn (chẳng hạn $m < N^{10}$).

**► 35.** $[M25]$ (H. C. Williams, 1979.) Cho $N$ là tích của hai số nguyên tố $p$ và $q$, trong đó $p \bmod 8 = 3$ và $q \bmod 8 = 7$. Chứng minh rằng ký hiệu Jacobi thỏa mãn $\bigl(\frac{-x}{N}\bigr) = \bigl(\frac{x}{N}\bigr) = -\bigl(\frac{2x}{N}\bigr)$, và sử dụng điều này để thiết kế một lược đồ mã hóa/giải mã tương tự như hộp SQRT của Rabin nhưng không có sự nhập nhằng của các thông điệp.

**36.** $[HM24]$ Phân tích tiệm cận theo sau (22) quá thô để đưa ra các giá trị có ý nghĩa trừ khi $N$ cực kỳ lớn, vì $\ln\ln N$ luôn khá nhỏ khi $N$ nằm trong phạm vi thực tế. Hãy thực hiện một phân tích chính xác hơn giúp làm sáng tỏ hành vi của (22) đối với các giá trị hợp lý của $N$; đồng thời giải thích cách chọn một giá trị của $\ln m$ làm cực tiểu hóa (22) ngoại trừ một thừa số có kích thước nhiều nhất là $\exp\bigl(O(\log\log N)\bigr)$.

**37.** $[M27]$ Chứng minh rằng căn bậc hai của mọi số nguyên dương $D$ đều có liên phân số tuần hoàn dưới dạng
$$\sqrt{D} = R + /\!/a_1, \ldots, a_n, 2R, a_1, \ldots, a_n, 2R, a_1, \ldots, a_n, 2R, \ldots/\!/,$$
trừ khi $D$ là số chính phương, trong đó $R = \lfloor\sqrt{D}\,\rfloor$ và $(a_1, \ldots, a_n)$ là một *xâu đối xứng* (palindrome, nghĩa là $a_i = a_{n+1-i}$ với $1 \le i \le n$).

**38.** $[25]$ (*Các số nguyên tố vô dụng.*) Với $0 \le d \le 9$, hãy tìm $P_d$, số nguyên tố $50$ chữ số lớn nhất có số lượng tối đa có thể các chữ số thập phân bằng $d$. (Trước tiên hãy cực đại hóa số lượng chữ số $d$, sau đó tìm số nguyên tố lớn nhất như vậy.)

**39.** $[40]$ Nhiều số nguyên tố $p$ có tính chất là $2p + 1$ cũng là số nguyên tố; chẳng hạn, $5 \to 11 \to 23 \to 47$. Tổng quát hơn, ta nói rằng $q$ là một *số kế tiếp* (successor) của $p$ nếu cả $p$ và $q$ đều là số nguyên tố và $q = 2^k p + 1$ với một $k \ge 0$ nào đó. Ví dụ, $2 \to 3 \to 7 \to 29 \to 59 \to 1889 \to 3779 \to 7559 \to 4058207223809 \to 32465657790473 \to 4462046030502692971872257 \to 95\langle 30 \text{ chữ số được lược bỏ}\rangle 37 \to \cdots$; số kế tiếp nhỏ nhất của $95\ldots 37$ có $103$ chữ số.

Hãy tìm dây chuyền dài nhất gồm các số nguyên tố kế tiếp nhau mà bạn có thể tìm được.

<!-- [Vol. 2 | Book Page 416 | PDF Page 428] -->
**► 40.** $[M36]$ (A. Shamir.) Xét một máy tính trừu tượng có thể thực hiện các phép toán $x + y$, $x - y$, $x \cdot y$, và $\lfloor x/y \rfloor$ trên các số nguyên $x$ và $y$ có độ dài tùy ý, chỉ trong một đơn vị thời gian, bất kể những số nguyên đó lớn đến mức nào. Máy lưu trữ các số nguyên trong một bộ nhớ truy cập ngẫu nhiên và nó có thể chọn các bước chương trình khác nhau tùy thuộc vào việc $x = y$ hay không, khi cho trước $x$ và $y$. Mục đích của bài tập này là chứng minh rằng có một cách nhanh đến kinh ngạc để phân tích các số ra thừa số trên một máy tính như vậy. (Do đó có lẽ sẽ khá khó để chứng minh rằng việc phân tích ra thừa số về bản chất là phức tạp trên các máy *thực tế*, mặc dù chúng ta nghi ngờ là như vậy.)
- a) Tìm một cách để tính $n!$ trong $O(\log n)$ bước trên một máy tính như vậy, khi cho trước một giá trị nguyên $n \ge 2$. [*Gợi ý:* Nếu $A$ là một số nguyên đủ lớn, các hệ số nhị thức $\binom{m}{k} = m!/(m - k)!\,k!$ có thể dễ dàng được tính từ giá trị của $(A + 1)^m$.]
- b) Hãy chỉ ra cách tính một số $f(n)$ trong $O(\log n)$ bước trên một máy tính như vậy, khi cho trước một giá trị nguyên $n \ge 2$, có các tính chất sau: $f(n) = n$ nếu $n$ là số nguyên tố, ngược lại $f(n)$ là một ước số thực sự (nhưng không nhất thiết nguyên tố) của $n$. [*Gợi ý:* Nếu $n \ne 4$, một hàm $f(n)$ như vậy là $\gcd\bigl(m(n), n\bigr)$, trong đó $m(n) = \min\{m \mid m! \bmod n = 0\}$.]

(Như một hệ quả của (b), ta có thể phân tích hoàn toàn một số cho trước $n$ bằng cách chỉ thực hiện $O(\log n)^2$ phép toán số học trên các số nguyên lớn tùy ý: Cho một phép phân tích một phần $n = n_1 \ldots n_r$, mỗi hợp số $n_i$ có thể được thay bằng $f(n_i) \cdot \bigl(n_i / f(n_i)\bigr)$ trong $\sum O(\log n_i) = O(\log n)$ bước, và phép làm mịn này có thể được lặp lại cho đến khi tất cả các $n_i$ đều là số nguyên tố.)

**► 41.** $[M28]$ (Lagarias, Miller, và Odlyzko.) Mục đích của bài tập này là chỉ ra rằng số các số nguyên tố nhỏ hơn $N^3$ có thể được tính bằng cách chỉ nhìn vào các số nguyên tố nhỏ hơn $N^2$, và nhờ đó tính được $\pi(N^3)$ trong $O(N^{2+\epsilon})$ bước.

Ta nói một "$m$-số sống sót" ($m$-survivor) là một số nguyên dương có tất cả các thừa số nguyên tố đều vượt quá $m$; như vậy, một $m$-số sống sót vẫn còn trụ lại trong sàng Eratosthenes (bài tập 8) sau khi tất cả các bội của các số nguyên tố $\le m$ đã bị sàng loại bỏ. Gọi $f(x, m)$ là số các $m$-số sống sót $\le x$, và gọi $f_k(x, m)$ là số các số sống sót như vậy có đúng $k$ thừa số nguyên tố (tính cả bội).
- a) Chứng minh rằng $\pi(N^3) = \pi(N) + f(N^3, N) - 1 - f_2(N^3, N)$.
- b) Giải thích cách tính $f_2(N^3, N)$ từ các giá trị của $\pi(x)$ với $x \le N^2$. Sử dụng phương pháp của bạn để tính bằng tay $f(1000, 10)$.
- c) Cùng câu hỏi như (b), nhưng tính $f(N^3, N)$ thay vì $f_2(N^3, N)$. [*Gợi ý:* Sử dụng đồng nhất thức $f(x, p_j) = f(x, p_{j-1}) - f(x/p_j, p_{j-1})$, trong đó $p_j$ là số nguyên tố thứ $j$ và $p_0 = 1$.]
- d) Thảo luận các cấu trúc dữ liệu giúp tính toán hiệu quả các đại lượng trong (b) và (c).

**42.** $[M35]$ (H. W. Lenstra, Jr.) Cho $0 < r < s < N$ với $r \perp s$ và $N \perp s$, hãy chỉ ra rằng có thể tìm tất cả các ước số của $N$ đồng dư với $r$ (modulo $s$) bằng cách thực hiện $O(\lceil N/s^3 \rceil^{1/2} \log s)$ phép toán số học được lựa chọn khéo léo trên các số $(\lg N)$ bit. [*Gợi ý:* Áp dụng bài tập 4.5.3–49.]

**► 43.** $[M43]$ Cho $m = pq$ là một số nguyên Blum $r$ bit giống như trong Định lý 3.5P, và đặt $Q_m = \{y \mid y = x^2 \bmod m \text{ với } x \text{ nào đó}\}$. Khi đó $Q_m$ có $(p + 1)(q + 1)/4$ phần tử, và mỗi phần tử $y \in S_m$ có một căn bậc hai duy nhất $x = \sqrt{y}$ sao cho $x \in Q_m$. Giả sử $G(y)$ là một thuật toán đoán đúng $\sqrt{y} \bmod 2$ với xác suất $\ge \frac{1}{2} + \epsilon$, khi $y$ là một phần tử ngẫu nhiên của $Q_m$. Mục tiêu của bài tập này là chứng minh rằng bài toán được giải bởi $G$ gần như khó ngang với bài toán phân tích $m$ ra thừa số.
- a) Hãy xây dựng một thuật toán $A(G, m, \epsilon, y, \delta)$ sử dụng các số ngẫu nhiên và thuật toán $G$ để đoán xem một số nguyên cho trước $y$ có nằm trong $Q_m$ hay không, mà không nhất thiết phải tính $\sqrt{y}$. Thuật toán của bạn phải đoán đúng với xác suất $\ge 1 - \delta$, và thời gian

<!-- [Vol. 2 | Book Page 417 | PDF Page 429] -->
  chạy $T(A)$ của nó nhiều nhất phải là $O\bigl(\epsilon^{-2}(\log \delta^{-1}) T(G)\bigr)$, giả sử rằng $T(G) \ge r^2$. (Nếu $T(G) < r^2$, hãy thay $T(G)$ bằng $\bigl(T(G) + r^2\bigr)$ trong công thức này.)
- b) Hãy xây dựng một thuật toán $F(G, m, \epsilon)$ tìm các thừa số của $m$ với thời gian chạy kỳ vọng $T(F) = O\bigl(r^2(\epsilon^{-6} + \epsilon^{-4}(\log \epsilon^{-1}) T(G))\bigr)$.

*Gợi ý:* Với $y \in Q_m$ cố định, và với $0 \le v < m$, đặt $\tau v = v\sqrt{y} \bmod m$ và $\lambda v = \tau v \bmod 2$. Lưu ý rằng $\lambda(-v) + \lambda v = 1$ và $\lambda(v_1 + \cdots + v_n) = \bigl(\lambda v_1 + \cdots + \lambda v_n + \lfloor(\tau v_1 + \cdots + \tau v_m)/m\rfloor\bigr) \bmod 2$. Hơn nữa ta có $\tau(\frac{1}{2}v) = \frac{1}{2}(\tau v + m\lambda v)$; ở đây $\frac{1}{2}v$ biểu thị cho $(\frac{m+1}{2}v) \bmod m$. Nếu $\pm v \in Q_m$ ta có $\tau(\pm v) = \sqrt{v^2 y}$; do đó thuật toán $G$ cung cấp cho ta một cách để đoán $\lambda v$ cho khoảng một nửa số giá trị $v$.

**44.** $[M35]$ (J. Håstad.) Chứng minh rằng không khó để tìm $x$ khi $a_{i0} + a_{i1} x + a_{i2} x^2 + a_{i3} x^3 \equiv 0$ (modulo $m_i$), $0 < x < m_i$, $\gcd(a_{i0}, a_{i1}, a_{i2}, a_{i3}, m_i) = 1$, và $m_i > 10^{27}$ với $1 \le i \le 7$, nếu $m_i \perp m_j$ với $1 \le i < j \le 7$. (Tất cả các biến đều là số nguyên; tất cả ngoại trừ $x$ đều đã biết.) *Gợi ý:* Khi $L$ là một ma trận không suy biến bất kỳ gồm các số thực, thuật toán của Lenstra, Lenstra, và Lovász [*Mathematische Annalen* **261** (1982), 515–534] tìm một cách hiệu quả một vectơ nguyên khác không $v = (v_1, \ldots, v_n)$ sao cho $\operatorname{length}(vL) \le \sqrt{n 2^n}\,|\det L|^{1/n}$.

**► 45.** $[M41]$ (J. M. Pollard và Claus-Peter Schnorr.) Chứng minh rằng có một cách hiệu quả để giải đồng dư thức
$$x^2 - ay^2 \equiv b \text{ (modulo $n$)}$$
tìm các số nguyên $x$ và $y$, khi cho trước các số nguyên $a$, $b$, và $n$ với $ab \perp n$ và $n$ lẻ, ngay cả khi chưa biết phân tích ra thừa số của $n$. [*Gợi ý:* Sử dụng đồng nhất thức $(x_1^2 - a y_1^2)(x_2^2 - a y_2^2) = x^2 - ay^2$, trong đó $x = x_1 x_2 - a y_1 y_2$ và $y = x_1 y_2 + x_2 y_1$.]

**46.** $[HM30]$ (L. Adleman.) Cho $p$ là một số nguyên tố khá lớn và gọi $a$ là một căn nguyên thủy modulo $p$; như vậy, mọi số nguyên $b$ trong khoảng $1 \le b < p$ đều có thể được viết thành $b = a^n \bmod p$, với một số $n$ duy nhất nào đó thỏa mãn $1 \le n < p$.

Hãy thiết kế một thuật toán hầu như luôn tìm được $n$, khi cho trước $b$, trong $O(p^\epsilon)$ bước với mọi $\epsilon > 0$, sử dụng các ý tưởng tương tự như trong thuật toán phân tích ra thừa số của Dixon. [*Gợi ý:* Bắt đầu bằng cách xây dựng một kho gồm các số $n_i$ sao cho $a^{n_i} \bmod p$ chỉ có các thừa số nguyên tố nhỏ.]

**47.** $[M50]$ Một câu trích dẫn văn học nọ $x = x_1 x_2$, được biểu diễn bằng mã ASCII, có giá trị đã mã hóa $(x_1^3 \bmod N, \, x_2^3 \bmod N) =$
```text
(14E97EF5C531D92591B89CDBAB48444A04612C01AA29C2A8FA10FA804EF7AC3CE03D7D3667C4D3E132A24A68
 E6797FE28650DC3ADF327474B86B0CBD5387A49872CE012269A59B3E4B3BD83B74681A78AD7B6D1772A7451B,
 15B025E2AEE095A9542590184CF62F72B2E8E8DD794AEF8511F2591E6BC2C8B8A8E48AF1FE04FF2FD933E730
 9205A3418DBB9BB8C6A7665DA309531735FE86C741D1261B34CB2668FA34D0C0C28575A2454E3DB00E408AC7)
```
trong ký hiệu hệ thập lục phân (hexadecimal), trong đó $N$ là
```text
17B2353B9595ECA69FEF80940160C4084286D1255FFE49D114F2E633F82C88D5224FC4AA6F9104CED2BCA810
BEA76157FFDC78F9656A0ED9B3F6CCAB99001B8B2571F4EBD095925F07F9BEE5111E8375DFD71593628AD8D1.
```
Hỏi $x$ là gì?

> *Bài toán phân biệt các số nguyên tố với các hợp số,*
> *và phân tích các hợp số thành các thừa số nguyên tố của chúng,*
> *là một trong những bài toán quan trọng và hữu ích nhất trong toàn bộ số học.*
> *. . . Phẩm giá của khoa học dường như đòi hỏi rằng mọi sự trợ giúp cho lời giải*
> *của một bài toán thanh nhã và trứ danh đến thế đều phải được dày công vun đắp.*
> — C. F. GAUSS, *Disquisitiones Arithmeticæ*, Mục 329 (1801)
