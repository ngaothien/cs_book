<!-- [Vol. 2 | Book Page 356 | PDF Page 368] -->
# \*4.5.3. Phân tích thuật toán Euclid

Thời gian thực thi của thuật toán Euclid phụ thuộc vào $T$, số lần bước chia A2 được thực hiện. (Xem Thuật toán 4.5.2A và Chương trình 4.5.2A.) Đại lượng $T$ cũng là một nhân tố quan trọng trong thời gian chạy của các thuật toán khác, chẳng hạn như việc tính giá trị của các hàm thỏa mãn công thức tương hỗ (xem Mục 3.3.3). Chúng ta sẽ thấy trong mục này rằng việc phân tích toán học cho đại lượng $T$ này rất thú vị và giàu tính gợi mở.

**Mối liên hệ với liên phân số.** Thuật toán Euclid có mối liên hệ mật thiết với *liên phân số* (continued fractions), là các biểu thức có dạng
$$\frac{b_1}{a_1 + \dfrac{b_2}{a_2 + \dfrac{b_3}{\ddots \raisebox{-1.2ex}{$+ \dfrac{b_n}{a_{n-1} + \dfrac{b_n}{a_n}}$}}}} = b_1/\bigl(a_1 + b_2/\bigl(a_2 + b_3/\bigl(\cdots/(a_{n-1} + b_n/a_n)\dots\bigr)\bigr)\bigr). \tag{1}$$
Liên phân số có một lý thuyết tuyệt đẹp vốn là chủ đề của nhiều cuốn sách kinh điển, chẳng hạn như O. Perron, *Die Lehre von den Kettenbrüchen*, ấn bản lần thứ 3 (Stuttgart: Teubner, 1954), 2 tập; A. Khinchin, *Continued Fractions*, do Peter Wynn dịch (Groningen: P. Noordhoff, 1963); và H. S. Wall, *Analytic Theory*

<!-- [Vol. 2 | Book Page 357 | PDF Page 369] -->
*of Continued Fractions* (New York: Van Nostrand, 1948). Xem thêm Claude Brezinski, *History of Continued Fractions and Padé Approximants* (Springer, 1991), về lịch sử sơ khai của chủ đề này. Ở đây chúng ta cần tự giới hạn trong một phần trình bày tương đối ngắn gọn về lý thuyết này, chỉ nghiên cứu những khía cạnh giúp chúng ta hiểu sâu hơn về hành vi của thuật toán Euclid.

Các liên phân số mà chúng ta quan tâm hàng đầu là những liên phân số trong đó tất cả các $b$ trong (1) đều bằng đơn vị. Để thuận tiện về mặt ký hiệu, ta hãy định nghĩa
$$/\!/x_1, x_2, \ldots, x_n/\!/ = 1/\bigl(x_1 + 1/\bigl(x_2 + 1/\bigl(\cdots(x_{n-1} + 1/x_n)\dots\bigr)\bigr)\bigr). \tag{2}$$
Như vậy, chẳng hạn,
$$/\!/x_1/\!/ = \frac{1}{x_1}, \qquad /\!/x_1, x_2/\!/ = \frac{1}{x_1 + 1/x_2} = \frac{x_2}{x_1 x_2 + 1}. \tag{3}$$
Nếu $n = 0$, ký hiệu $/\!/x_1, \ldots, x_n/\!/$ được quy ước là bằng $0$. Ta cũng hãy định nghĩa cái gọi là *đa thức continuant* $K_n(x_1, x_2, \ldots, x_n)$ của $n$ biến, với $n \ge 0$, theo quy tắc
$$K_n(x_1, x_2, \ldots, x_n) = \begin{cases} 1, & \text{nếu $n = 0$;} \\ x_1, & \text{nếu $n = 1$;} \\ x_1 K_{n-1}(x_2, \ldots, x_n) + K_{n-2}(x_3, \ldots, x_n), & \text{nếu $n > 1$.} \end{cases} \tag{4}$$
Như vậy $K_2(x_1, x_2) = x_1 x_2 + 1$, $K_3(x_1, x_2, x_3) = x_1 x_2 x_3 + x_1 + x_3$, v.v. Tổng quát, như L. Euler đã nhận xét vào thế kỷ mười tám, $K_n(x_1, x_2, \ldots, x_n)$ là tổng của tất cả các số hạng thu được bằng cách bắt đầu với $x_1 x_2 \ldots x_n$ rồi xóa đi không hoặc nhiều cặp biến liên tiếp không giao nhau $x_j x_{j+1}$; có $F_{n+1}$ số hạng như vậy.

Tính chất cơ bản của các continuant là công thức tường minh
$$/\!/x_1, x_2, \ldots, x_n/\!/ = K_{n-1}(x_2, \ldots, x_n) / K_n(x_1, x_2, \ldots, x_n), \qquad n \ge 1. \tag{5}$$
Điều này có thể được chứng minh bằng quy nạp, vì nó kéo theo rằng
$$x_0 + /\!/x_1, \ldots, x_n/\!/ = K_{n+1}(x_0, x_1, \ldots, x_n) / K_n(x_1, \ldots, x_n);$$
do đó $/\!/x_0, x_1, \ldots, x_n/\!/$ là nghịch đảo của đại lượng vừa nêu.

Các đa thức $K$ có tính đối xứng theo nghĩa là
$$K_n(x_1, x_2, \ldots, x_n) = K_n(x_n, \ldots, x_2, x_1). \tag{6}$$
Điều này suy ra từ nhận xét của Euler ở trên, và như một hệ quả ta có
$$K_n(x_1, \ldots, x_n) = x_n K_{n-1}(x_1, \ldots, x_{n-1}) + K_{n-2}(x_1, \ldots, x_{n-2}) \tag{7}$$
với $n > 1$. Các đa thức $K$ cũng thỏa mãn đồng nhất thức quan trọng sau:
$$K_n(x_1, \ldots, x_n) K_n(x_2, \ldots, x_{n+1}) - K_{n+1}(x_1, \ldots, x_{n+1}) K_{n-1}(x_2, \ldots, x_n) = (-1)^n, \qquad n \ge 1. \tag{8}$$
(Xem bài tập 4.) Phương trình sau này kết hợp với (5) hàm ý rằng
$$/\!/x_1, \ldots, x_n/\!/ = \frac{1}{q_0 q_1} - \frac{1}{q_1 q_2} + \frac{1}{q_2 q_3} - \cdots + \frac{(-1)^{n-1}}{q_{n-1} q_n}, \qquad \text{trong đó } q_k = K_k(x_1, \ldots, x_k). \tag{9}$$

<!-- [Vol. 2 | Book Page 358 | PDF Page 370] -->
Như vậy các đa thức $K$ có mối liên hệ mật thiết với liên phân số.

Mọi số thực $X$ trong khoảng $0 \le X < 1$ đều có một *liên phân số chính quy* (regular continued fraction) được định nghĩa như sau: Đặt $X_0 = X$, và với mọi $n \ge 0$ sao cho $X_n \ne 0$, đặt
$$A_{n+1} = \lfloor 1/X_n \rfloor, \qquad X_{n+1} = 1/X_n - A_{n+1}. \tag{10}$$
Nếu $X_n = 0$, các đại lượng $A_{n+1}$ và $X_{n+1}$ không được định nghĩa, và liên phân số chính quy của $X$ là $/\!/A_1, \ldots, A_n/\!/$. Nếu $X_n \ne 0$, định nghĩa này đảm bảo rằng $0 \le X_{n+1} < 1$, nên mỗi số $A$ đều là một số nguyên dương. Định nghĩa (10) cũng kéo theo rằng
$$X = X_0 = \frac{1}{A_1 + X_1} = \frac{1}{A_1 + 1/(A_2 + X_2)} = \cdots;$$
do đó
$$X = /\!/A_1, \, \ldots, \, A_{n-1}, \, A_n + X_n/\!/ \tag{11}$$
với mọi $n \ge 1$, bất cứ khi nào $X_n$ được định nghĩa. Đặc biệt, ta có $X = /\!/A_1, \ldots, A_n/\!/$ khi $X_n = 0$. Nếu $X_n \ne 0$, số $X$ luôn nằm *giữa* $/\!/A_1, \ldots, A_n/\!/$ và $/\!/A_1, \ldots, A_n + 1/\!/$, vì theo (7) đại lượng $q_n = K_n(A_1, \ldots, A_n + X_n)$ tăng đơn điệu từ $K_n(A_1, \ldots, A_n)$ lên đến $K_n(A_1, \ldots, A_n + 1)$ khi $X_n$ tăng từ $0$ đến $1$, và theo (9) liên phân số sẽ tăng hoặc giảm khi $q_n$ tăng, tùy theo $n$ là chẵn hay lẻ. Thật vậy,
$$\begin{aligned}
\bigl|X - /\!/A_1, \ldots, A_n/\!/\bigr| &= \bigl|/\!/A_1, \ldots, A_n + X_n/\!/ - /\!/A_1, \ldots, A_n/\!/\bigr| \\
&= \bigl|/\!/A_1, \ldots, A_n, 1/X_n/\!/ - /\!/A_1, \ldots, A_n/\!/\bigr| \\
&= \left|\frac{K_n(A_2, \ldots, A_n, 1/X_n)}{K_{n+1}(A_1, \ldots, A_n, 1/X_n)} - \frac{K_{n-1}(A_2, \ldots, A_n)}{K_n(A_1, \ldots, A_n)}\right| \\
&= 1/\bigl(K_n(A_1, \ldots, A_n) K_{n+1}(A_1, \ldots, A_n, 1/X_n)\bigr) \\
&\le 1/\bigl(K_n(A_1, \ldots, A_n) K_{n+1}(A_1, \ldots, A_n, A_{n+1})\bigr)
\end{aligned} \tag{12}$$
theo (5), (7), (8), và (10). Do đó $/\!/A_1, \ldots, A_n/\!/$ là một xấp xỉ cực kỳ sát với $X$, trừ khi $n$ nhỏ. Nếu $X_n$ khác không với mọi $n$, ta thu được một *liên phân số vô hạn* $/\!/A_1, A_2, A_3, \ldots/\!/$, mà giá trị của nó được định nghĩa là
$$\lim_{n \to \infty} /\!/A_1, A_2, \ldots, A_n/\!/;$$
từ bất đẳng thức (12), rõ ràng giới hạn này bằng $X$.

Khai triển liên phân số chính quy của các số thực có một số tính chất tương tự như cách biểu diễn các số trong hệ thập phân. Nếu sử dụng các công thức ở trên để tính khai triển liên phân số chính quy của một số số thực quen thuộc, ta tìm thấy, chẳng hạn,
$$\begin{aligned}
\tfrac{8}{29} &= /\!/3, 1, 1, 2/\!/; \\
\sqrt{\tfrac{8}{29}} &= /\!/1, 1, 9, 2, 2, 3, 2, 2, 9, 1, 2, 1, 9, 2, 2, 3, 2, 2, 9, 1, 2, 1, 9, 2, 2, 3, 2, 2, 9, 1, \ldots/\!/; \\
\sqrt[3]{2} &= 1 + /\!/3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, 1, 4, 12, 2, 3, 2, 1, 3, 4, 1, 1, 2, 14, 3, \ldots/\!/; \\
\pi &= 3 + /\!/7, 15, 1, 292, 1, 1, 1, 2, 1, 3, 1, 14, 2, 1, 1, 2, 2, 2, 2, 1, 84, 2, 1, 1, 15, 3, 13, \ldots/\!/;
\end{aligned}$$

<!-- [Vol. 2 | Book Page 359 | PDF Page 371] -->
$$\begin{aligned}
e &= 2 + /\!/1, 2, 1, 1, 4, 1, 1, 6, 1, 1, 8, 1, 1, 10, 1, 1, 12, 1, 1, 14, 1, 1, 16, 1, 1, 18, 1, \ldots/\!/; \\
\gamma &= /\!/1, 1, 2, 1, 2, 1, 4, 3, 13, 5, 1, 1, 8, 1, 2, 4, 1, 1, 40, 1, 11, 3, 7, 1, 7, 1, 1, 5, 1, 49, \ldots/\!/; \\
\phi &= 1 + /\!/1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, \ldots/\!/.
\end{aligned} \tag{13}$$
Các số $A_1, A_2, \ldots$ được gọi là các *thương bộ phận* (partial quotients) của $X$. Hãy chú ý đến quy luật đều đặn xuất hiện trong các thương bộ phận của $\sqrt{8/29}$, $\phi$, và $e$; lý do cho hành vi này được thảo luận trong các bài tập 12 và 16. Không có quy luật rõ ràng nào trong các thương bộ phận của $\sqrt[3]{2}$, $\pi$, hay $\gamma$.

Thật thú vị khi lưu ý rằng định nghĩa đầu tiên của người Hy Lạp cổ đại về số thực, một khi họ đã khám phá ra sự tồn tại của các số vô tỉ, về bản chất được phát biểu theo các liên phân số vô hạn. (Về sau họ đã chấp nhận đề xuất của Eudoxus rằng $x = y$ nên được định nghĩa thay thế là "$x < r$ khi và chỉ khi $y < r$, với mọi số hữu tỉ $r$.") Xem O. Becker, *Quellen und Studien zur Geschichte Math., Astron., Physik* **B2** (1933), 311–333.

Khi $X$ là một số hữu tỉ, liên phân số chính quy tương ứng một cách tự nhiên với thuật toán Euclid. Ta hãy giả sử rằng $X = v/u$, trong đó $u > v \ge 0$. Quá trình liên phân số chính quy bắt đầu với $X_0 = X$; ta hãy định nghĩa $U_0 = u$, $V_0 = v$. Giả sử rằng $X_n = V_n / U_n \ne 0$, (10) trở thành
$$A_{n+1} = \lfloor U_n / V_n \rfloor, \qquad X_{n+1} = U_n / V_n - A_{n+1} = (U_n \bmod V_n) / V_n. \tag{14}$$
Do đó, nếu ta định nghĩa
$$U_{n+1} = V_n, \qquad V_{n+1} = U_n \bmod V_n, \tag{15}$$
thì điều kiện $X_n = V_n / U_n$ luôn được duy trì trong suốt quá trình. Hơn nữa, (15) chính xác là phép biến đổi được thực hiện trên các biến $u$ và $v$ trong thuật toán Euclid (xem Thuật toán 4.5.2A, bước A2). Ví dụ, vì $\frac{8}{29} = /\!/3, 1, 1, 2/\!/$, ta biết rằng thuật toán Euclid áp dụng cho $u = 29$ và $v = 8$ sẽ đòi hỏi đúng bốn bước chia, và các thương số $\lfloor u/v \rfloor$ ở bước A2 sẽ lần lượt là $3, 1, 1$, và $2$. Thương bộ phận cuối cùng $A_n$ luôn phải bằng $2$ hoặc lớn hơn khi $X_n = 0$ và $n \ge 1$, vì $X_{n-1}$ nhỏ hơn đơn vị.

Từ sự tương ứng này với thuật toán Euclid, ta có thể thấy rằng liên phân số chính quy của $X$ kết thúc ở một bước nào đó với $X_n = 0$ khi và chỉ khi $X$ là số hữu tỉ; bởi vì hiển nhiên là $X_n$ không thể bằng không nếu $X$ là số vô tỉ, và ngược lại, ta biết rằng thuật toán Euclid luôn kết thúc. Nếu các thương bộ phận thu được trong quá trình chạy thuật toán Euclid là $A_1, A_2, \ldots, A_n$, thì theo (5) ta có
$$\frac{v}{u} = \frac{K_{n-1}(A_2, \ldots, A_n)}{K_n(A_1, A_2, \ldots, A_n)}. \tag{16}$$
Công thức này cũng đúng nếu thuật toán Euclid được áp dụng cho $u < v$, khi đó $A_1 = 0$. Hơn nữa, do hệ thức (8), các continuant $K_{n-1}(A_2, \ldots, A_n)$ và $K_n(A_1, A_2, \ldots, A_n)$ nguyên tố cùng nhau, và phân số ở vế phải của (16) ở dạng tối giản; do đó
$$u = K_n(A_1, A_2, \ldots, A_n) d, \qquad v = K_{n-1}(A_2, \ldots, A_n) d, \tag{17}$$
trong đó $d = \gcd(u, v)$.

<!-- [Vol. 2 | Book Page 360 | PDF Page 372] -->
**Trường hợp xấu nhất.** Bây giờ chúng ta có thể áp dụng những nhận xét này để xác định hành vi của thuật toán Euclid trong trường hợp xấu nhất, hay nói cách khác là đưa ra một cận trên cho số bước chia. Trường hợp xấu nhất xảy ra khi các đầu vào là các số Fibonacci liên tiếp:

**Định lý F.** *Với $n \ge 1$, giả sử $u$ và $v$ là các số nguyên với $u > v > 0$ sao cho thuật toán Euclid áp dụng cho $u$ và $v$ đòi hỏi đúng $n$ bước chia, và sao cho $u$ nhỏ nhất có thể thỏa mãn các điều kiện này. Khi đó $u = F_{n+2}$ và $v = F_{n+1}$.*

*Chứng minh.* Theo (17), ta phải có $u = K_n(A_1, A_2, \ldots, A_n) d$, trong đó $A_1, A_2, \ldots, A_n$, và $d$ là các số nguyên dương và $A_n \ge 2$. Vì $K_n$ là một đa thức với các hệ số không âm, chứa tất cả các biến, nên giá trị nhỏ nhất chỉ đạt được khi $A_1 = 1, \ldots, A_{n-1} = 1$, $A_n = 2$, $d = 1$. Thay các giá trị này vào (17) cho ta kết quả mong muốn. $\blacksquare$

Định lý này có vị trí lịch sử là ứng dụng thực tế đầu tiên của dãy Fibonacci; kể từ đó rất nhiều ứng dụng khác của các số Fibonacci vào thuật toán và nghiên cứu thuật toán đã được khám phá. Kết quả này về cơ bản thuộc về T. F. de Lagny [*Mém. Acad. Sci.* Paris **11** (1733), 363–364], người đã lập bảng cho một vài continuant đầu tiên và nhận thấy rằng các số Fibonacci cho tử số và mẫu số nhỏ nhất đối với các liên phân số có độ dài cho trước. Tuy nhiên, ông đã không đề cập tường minh đến việc tính gcd; mối liên hệ giữa các số Fibonacci và thuật toán Euclid lần đầu tiên được chỉ ra bởi É. Léger [*Correspondance Math. et Physique* **9** (1837), 483–485.]

Ngay sau đó, P. J. É. Finck [*Traité Élémentaire d'Arithmétique* (Strasbourg: 1841), 44] đã chứng minh bằng một phương pháp khác rằng $\gcd(u, v)$ tốn nhiều nhất là $2 \lg v + 1$ bước, khi $u > v > 0$; và G. Lamé [*Comptes Rendus Acad. Sci.* Paris **19** (1844), 867–870] đã cải thiện cận này thành $5\lceil \log_{10}(v + 1) \rceil$. Chi tiết đầy đủ về những nghiên cứu tiên phong này trong lĩnh vực phân tích thuật toán xuất hiện trong một bài tổng quan thú vị của J. O. Shallit, *Historia Mathematica* **21** (1994), 401–419. Tuy nhiên, một ước lượng chính xác hơn cho trường hợp xấu nhất là hệ quả trực tiếp của Định lý F:

**Hệ quả L.** Nếu $0 \le v < N$, số bước chia cần thiết khi Thuật toán 4.5.2A được áp dụng cho $u$ và $v$ nhiều nhất là $\lfloor \log_\phi(3 - \phi)N \rfloor$.

*Chứng minh.* Sau bước A1 ta có $v > u \bmod v$. Do đó theo Định lý F, số bước tối đa, $n$, xảy ra khi $v = F_{n+1}$ và $u \bmod v = F_n$. Vì $F_{n+1} < N$, ta có $\phi^{n+1}/\sqrt{5} < N$ (xem Phương trình 1.2.8-(15)); như vậy $\phi^n < (\sqrt{5}/\phi) N = (3 - \phi) N$. $\blacksquare$

Đại lượng $\log_\phi(3 - \phi)N$ xấp xỉ bằng $2.078 \ln N + .6723 \approx 4.785 \log_{10} N + .6723$. Xem các bài tập 31, 36, và 38 về các mở rộng của Định lý F.

**Một mô hình xấp xỉ.** Bây giờ, khi đã biết số bước chia tối đa có thể xảy ra, chúng ta hãy cố gắng tìm số bước *trung bình*. Gọi $T(m, n)$ là số bước chia xảy ra khi $u = m$ và $v = n$ được đưa vào thuật toán Euclid. Như vậy
$$T(m, 0) = 0; \qquad T(m, n) = 1 + T(n, m \bmod n) \quad \text{nếu } n \ge 1. \tag{18}$$

<!-- [Vol. 2 | Book Page 361 | PDF Page 373] -->
Gọi $T_n$ là số bước chia trung bình khi $v = n$ và khi $u$ được chọn ngẫu nhiên; vì chỉ có giá trị của $u \bmod v$ mới ảnh hưởng đến thuật toán sau bước chia đầu tiên, ta có
$$T_n = \frac{1}{n} \sum_{0 \le k < n} T(k, n). \tag{19}$$
Ví dụ, $T(0, 5) = 1$, $T(1, 5) = 2$, $T(2, 5) = 3$, $T(3, 5) = 4$, $T(4, 5) = 3$, nên
$$T_5 = \tfrac{1}{5}(1 + 2 + 3 + 4 + 3) = 2\tfrac{3}{5}.$$

Mục tiêu của chúng ta là ước lượng $T_n$ khi $n$ lớn. Một ý tưởng là thử một xấp xỉ do R. W. Floyd đề xuất: Ta có thể giả sử rằng, với $0 \le k < n$, giá trị của $n$ về cơ bản là "ngẫu nhiên" modulo $k$, sao cho ta có thể đặt
$$T_n \approx 1 + \frac{1}{n}(T_0 + T_1 + \cdots + T_{n-1}).$$
Khi đó $T_n \approx S_n$, trong đó dãy $\langle S_n \rangle$ là nghiệm của hệ thức truy hồi
$$S_0 = 0, \qquad S_n = 1 + \frac{1}{n}(S_0 + S_1 + \cdots + S_{n-1}), \qquad n \ge 1. \tag{20}$$
Hệ thức truy hồi này rất dễ giải bằng cách lưu ý rằng
$$\begin{aligned}
S_{n+1} &= 1 + \frac{1}{n + 1}(S_0 + S_1 + \cdots + S_{n-1} + S_n) \\
&= 1 + \frac{1}{n + 1}\bigl(n(S_n - 1) + S_n\bigr) = S_n + \frac{1}{n + 1};
\end{aligned}$$
do đó $S_n$ bằng $1 + \frac{1}{2} + \cdots + \frac{1}{n} = H_n$, một số điều hòa. Xấp xỉ $T_n \approx S_n$ lúc này gợi ý rằng ta có thể có $T_n \approx \ln n + O(1)$.

Tuy nhiên, việc so sánh xấp xỉ này với các bảng giá trị thực của $T_n$ cho thấy rằng $\ln n$ là quá lớn; $T_n$ không tăng nhanh đến thế. Do đó, giả thiết tạm thời của chúng ta rằng $n$ là ngẫu nhiên modulo $k$ ắt hẳn là quá bi quan. Và quả thực, khi xem xét kỹ hơn, ta thấy rằng giá trị trung bình của $n \bmod k$ nhỏ hơn giá trị trung bình của $\frac{1}{2}k$, trong khoảng $1 \le k \le n$:
$$\begin{aligned}
\frac{1}{n} \sum_{1 \le k \le n} (n \bmod k) &= \frac{1}{n} \sum_{1 \le k, q \le n} (n - qk)\bigl[\lfloor n/(q + 1) \rfloor < k \le \lfloor n/q \rfloor\bigr] \\
&= n - \frac{1}{n} \sum_{1 \le q \le n} q \left(\binom{\lfloor n/q \rfloor + 1}{2} - \binom{\lfloor n/(q + 1) \rfloor + 1}{2}\right) \\
&= n - \frac{1}{n} \sum_{1 \le q \le n} \binom{\lfloor n/q \rfloor + 1}{2} \\
&= \left(1 - \frac{\pi^2}{12}\right) n + O(\log n)
\end{aligned} \tag{21}$$
(xem bài tập 4.5.2–10(c)). Giá trị này chỉ vào khoảng $.1775n$, chứ không phải $.25n$; vì vậy giá trị của $n \bmod k$ có xu hướng nhỏ hơn dự đoán của mô hình Floyd, và thuật toán Euclid hoạt động nhanh hơn chúng ta tưởng.

<!-- [Vol. 2 | Book Page 362 | PDF Page 374] -->
**Một mô hình liên tục.** Hành vi của thuật toán Euclid với $v = N$ về cơ bản được quyết định bởi hành vi của quá trình liên phân số chính quy khi $X = 0/N, 1/N, \ldots, (N - 1)/N$. Do đó, khi $N$ rất lớn, ta muốn nghiên cứu hành vi của các liên phân số chính quy khi $X$ về bản chất là một số thực ngẫu nhiên, có phân phối đều trong $[0 \mathinner{.\,.} 1)$. Hãy xét hàm phân phối
$$F_n(x) = \Pr(X_n \le x), \qquad \text{với } 0 \le x \le 1, \tag{22}$$
khi cho trước một phân phối đều của $X = X_0$. Theo định nghĩa của liên phân số chính quy, ta có $F_0(x) = x$, và
$$\begin{aligned}
F_{n+1}(x) &= \sum_{k \ge 1} \Pr(k \le 1/X_n \le k + x) \\
&= \sum_{k \ge 1} \Pr\bigl(1/(k + x) \le X_n \le 1/k\bigr) \\
&= \sum_{k \ge 1} \bigl(F_n(1/k) - F_n(1/(k + x))\bigr).
\end{aligned} \tag{23}$$
Nếu các phân phối $F_0(x), F_1(x), \ldots$ được định nghĩa bởi các công thức này tiến tới một phân phối giới hạn $F_\infty(x) = F(x)$, ta sẽ có
$$F(x) = \sum_{k \ge 1} \bigl(F(1/k) - F(1/(k + x))\bigr). \tag{24}$$
(Một hệ thức tương tự, 4.5.2–(36), đã xuất hiện trong nghiên cứu của chúng ta về thuật toán gcd nhị phân.) Một hàm thỏa mãn (24) là $F(x) = \log_b(1 + x)$, với cơ số $b > 1$ bất kỳ; xem bài tập 19. Điều kiện bổ sung $F(1) = 1$ hàm ý rằng ta nên lấy $b = 2$. Do đó, thật hợp lý khi dự đoán rằng $F(x) = \lg(1 + x)$, và $F_n(x)$ tiến tới hành vi này.

Chẳng hạn, ta có thể phỏng đoán rằng $F(\frac{1}{2}) = \lg(\frac{3}{2}) \approx 0.58496$; hãy xem $F_n(\frac{1}{2})$ tiến gần đến giá trị này như thế nào với $n$ nhỏ. Ta có $F_0(\frac{1}{2}) = 0.50000$, và
$$\begin{aligned}
F_1(x) &= \sum_{k \ge 1} \left(\frac{1}{k} - \frac{1}{k + x}\right) = H_x; \\
F_1(\tfrac{1}{2}) &= H_{1/2} = 2 - 2\ln 2 \approx 0.61371; \\
F_2(\tfrac{1}{2}) &= H_{2/2} - H_{2/3} + H_{2/4} - H_{2/5} + H_{2/6} - H_{2/7} + \cdots.
\end{aligned}$$
(Xem Bảng 3 của Phụ lục A.) Khai triển chuỗi lũy thừa
$$H_x = \zeta(2)x - \zeta(3)x^2 + \zeta(4)x^3 - \zeta(5)x^5 + \cdots \tag{25}$$
giúp ta có thể tính được giá trị số
$$F_2(\tfrac{1}{2}) = 0.57655\,93276\,99914\,08418\,82618\,72122\,27055\,92452 - . \tag{26}$$
Ta đang tiến gần hơn đến $0.58496$; nhưng chưa rõ ngay làm thế nào để thu được một ước lượng tốt cho $F_n(\frac{1}{2})$ với $n = 3$, huống chi là với các giá trị thực sự lớn của $n$.

<!-- [Vol. 2 | Book Page 363 | PDF Page 375] -->
Các phân phối $F_n(x)$ lần đầu tiên được nghiên cứu bởi C. F. Gauss, người đầu tiên nghĩ đến bài toán này vào ngày 5 tháng 2 năm 1799. Cuốn sổ tay năm 1800 của ông liệt kê nhiều hệ thức truy hồi khác nhau và đưa ra một bảng giá trị ngắn gọn, bao gồm cả xấp xỉ (không chính xác) $F_2(\frac{1}{2}) \approx 0.5748$. Sau khi thực hiện các tính toán này, Gauss đã viết: "Tam complicatæ evadunt, ut nulla spes superesse videatur"; nghĩa là, "Chúng trở nên phức tạp đến mức dường như chẳng còn chút hy vọng nào nữa." Mười hai năm sau, ông viết một bức thư gửi Laplace trong đó ông nêu bài toán này như một vấn đề mà ông không thể giải quyết một cách thỏa đáng. Ông nói: "Tôi đã tìm thấy bằng một lập luận rất đơn giản rằng, khi $n$ vô hạn, $F_n(x) = \log(1 + x)/\log 2$. Nhưng những nỗ lực mà tôi đã thực hiện kể từ đó trong các tìm tòi của mình nhằm xác định $F_n(x) - \log(1 + x)/\log 2$ cho các giá trị rất lớn nhưng chưa vô hạn của $n$ đều không mang lại kết quả." Ông chưa bao giờ công bố "lập luận rất đơn giản" của mình, và không hoàn toàn rõ ràng liệu ông đã tìm ra một chứng minh chặt chẽ hay chưa. [Xem *Werke* của Gauss, tập $10^1$, 552–556.] Hơn 100 năm đã trôi qua trước khi một chứng minh cuối cùng được công bố bởi R. O. Kuz'min [*Atti del Congresso Internazionale dei Matematici* **6** (Bologna, 1928), 83–89], người đã chỉ ra rằng
$$F_n(x) = \lg(1 + x) + O(e^{-A\sqrt{n}})$$
với một hằng số dương $A$ nào đó. Số hạng sai số đã được Paul Lévy cải thiện thành $O(e^{-An})$ ngay sau đó [*Bull. Soc. Math. de France* **57** (1929), 178–194]\*; nhưng bài toán của Gauss, cụ thể là tìm hành vi tiệm cận của $F_n(x) - \lg(1 + x)$, đã không thực sự được giải quyết cho đến năm 1974, khi Eduard Wirsing công bố một phân tích tuyệt đẹp về vấn đề này [*Acta Arithmetica* **24** (1974), 507–528]. Chúng ta sẽ nghiên cứu những khía cạnh đơn giản nhất trong cách tiếp cận của Wirsing ở đây, vì phương pháp của ông là một cách sử dụng rất giàu tính gợi mở đối với các toán tử tuyến tính.

Nếu $G$ là một hàm bất kỳ của $x$ xác định với $0 \le x \le 1$, gọi $SG$ là hàm được định nghĩa bởi
$$SG(x) = \sum_{k \ge 1} \left(G\left(\frac{1}{k}\right) - G\left(\frac{1}{k + x}\right)\right). \tag{27}$$
Như vậy, $S$ là một toán tử biến đổi hàm này thành hàm khác. Đặc biệt, theo (23) ta có $F_{n+1}(x) = SF_n(x)$, do đó
$$F_n = S^n F_0. \tag{28}$$
(Trong thảo luận này $F_n$ biểu thị một hàm phân phối, *chứ không phải* một số Fibonacci.) Lưu ý rằng $S$ là một "toán tử tuyến tính"; nghĩa là, $S(cG) = c(SG)$ với mọi hằng số $c$, và $S(G_1 + G_2) = SG_1 + SG_2$.

Bây giờ nếu $G$ có đạo hàm bậc nhất bị chặn, ta có thể lấy đạo hàm (27) từng số hạng một để chỉ ra rằng
$$(SG)'(x) = \sum_{k \ge 1} \frac{1}{(k + x)^2} G'\left(\frac{1}{k + x}\right); \tag{29}$$
do đó $SG$ cũng có đạo hàm bậc nhất bị chặn. (Việc lấy đạo hàm từng số hạng một của một chuỗi hội tụ là hợp lệ khi chuỗi các đạo hàm hội tụ đều;

---
\* Một phần trình bày về chứng minh thú vị của Lévy đã xuất hiện trong ấn bản đầu tiên của cuốn sách này.

<!-- [Vol. 2 | Book Page 364 | PDF Page 376] -->
xem, chẳng hạn, K. Knopp, *Theory and Application of Infinite Series* (Glasgow: Blackie, 1951), §47.)

Đặt $H = SG$, và đặt $g(x) = (1 + x)G'(x)$, $h(x) = (1 + x)H'(x)$. Suy ra rằng
$$\begin{aligned}
h(x) &= \sum_{k \ge 1} \frac{1 + x}{(k + x)^2} \left(1 + \frac{1}{k + x}\right)^{-1} g\left(\frac{1}{k + x}\right) \\
&= \sum_{k \ge 1} \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) g\left(\frac{1}{k + x}\right).
\end{aligned}$$
Nói cách khác, $h = Tg$, trong đó $T$ là toán tử tuyến tính được định nghĩa bởi
$$Tg(x) = \sum_{k \ge 1} \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) g\left(\frac{1}{k + x}\right). \tag{30}$$

Tiếp tục, ta thấy rằng nếu $g$ có đạo hàm bậc nhất bị chặn, ta có thể lấy đạo hàm từng số hạng một để chỉ ra rằng $Tg$ cũng vậy:
$$\begin{aligned}
(Tg)'(x) &= -\sum_{k \ge 1} \Bigg(\left(\frac{k}{(k + 1 + x)^2} - \frac{k - 1}{(k + x)^2}\right) g\left(\frac{1}{k + x}\right) \\
&\qquad\qquad\quad + \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) \frac{1}{(k + x)^2} g'\left(\frac{1}{k + x}\right)\Bigg) \\
&= -\sum_{k \ge 1} \Bigg(\frac{k}{(k + 1 + x)^2} \left(g\left(\frac{1}{k + x}\right) - g\left(\frac{1}{k + 1 + x}\right)\right) \\
&\qquad\qquad\quad + \frac{1 + x}{(k + x)^3(k + 1 + x)} g'\left(\frac{1}{k + x}\right)\Bigg).
\end{aligned}$$
Do đó có một toán tử tuyến tính thứ ba, $U$, sao cho $(Tg)' = -U(g')$, cụ thể là
$$U\varphi(x) = \sum_{k \ge 1} \left(\frac{k}{(k + 1 + x)^2} \int_{1/(k+1+x)}^{1/(k+x)} \varphi(t)\,dt + \frac{1 + x}{(k + x)^3(k + 1 + x)} \varphi\left(\frac{1}{k + x}\right)\right). \tag{31}$$

Tất cả những điều này có liên quan gì đến bài toán của chúng ta? À, nếu ta đặt
$$\begin{aligned}
F_n(x) &= \lg(1 + x) + R_n\bigl(\lg(1 + x)\bigr), \tag{32} \\
f_n(x) &= (1 + x)F_n'(x) = \frac{1}{\ln 2}\bigl(1 + R_n'(\lg(1 + x))\bigr), \tag{33}
\end{aligned}$$
ta có
$$f_n'(x) = R_n''\bigl(\lg(1 + x)\bigr) / \bigl((\ln 2)^2(1 + x)\bigr); \tag{34}$$
ảnh hưởng của số hạng $\lg(1 + x)$ biến mất sau các phép biến đổi này. Hơn nữa, vì $F_n = S^n F_0$, ta có $f_n = T^n f_0$ và $f_n' = (-1)^n U^n f_0'$. Cả $F_n$ và $f_n$ đều có đạo hàm bị chặn, theo quy nạp trên $n$. Như vậy (34) trở thành
$$(-1)^n R_n''\bigl(\lg(1 + x)\bigr) = (1 + x)(\ln 2)^2 U^n f_0'(x). \tag{35}$$

<!-- [Vol. 2 | Book Page 365 | PDF Page 377] -->
Bây giờ $F_0(x) = x$, $f_0(x) = 1 + x$, và $f_0'(x)$ là hàm hằng $1$. Chúng ta sẽ chỉ ra rằng toán tử $U^n$ biến hàm hằng thành một hàm có các giá trị rất nhỏ, do đó $|R_n''(x)|$ phải rất nhỏ với $0 \le x \le 1$. Cuối cùng, ta có thể chốt lại lập luận bằng cách chỉ ra rằng bản thân $R_n(x)$ cũng nhỏ: Vì ta có $R_n(0) = R_n(1) = 0$, nên từ một công thức nội suy nổi tiếng (xem bài tập 4.6.4–15 với $x_0 = 0$, $x_1 = x$, $x_2 = 1$) suy ra rằng
$$R_n(x) = -\frac{x(1 - x)}{2} R_n''\bigl(\xi_n(x)\bigr) \tag{36}$$
với một hàm $\xi_n(x)$ nào đó, trong đó $0 \le \xi_n(x) \le 1$ khi $0 \le x \le 1$.

Như vậy mọi thứ đều xoay quanh việc ta có thể chứng minh rằng $U^n$ tạo ra các giá trị hàm nhỏ, trong đó $U$ là toán tử tuyến tính được định nghĩa trong (31). Lưu ý rằng $U$ là một toán tử *dương*, theo nghĩa là $U\varphi(x) \ge 0$ với mọi $x$ nếu $\varphi(x) \ge 0$ với mọi $x$. Suy ra rằng $U$ bảo toàn thứ tự: Nếu $\varphi_1(x) \le \varphi_2(x)$ với mọi $x$ thì ta có $U\varphi_1(x) \le U\varphi_2(x)$ với mọi $x$.

Một cách để khai thác tính chất này là tìm một hàm $\varphi$ mà ta có thể tính chính xác $U\varphi$, rồi dùng các bội hằng số của hàm này để chặn các hàm mà ta thực sự quan tâm. Trước hết ta hãy tìm một hàm $g$ sao cho $Tg$ dễ tính. Nếu ta xét các hàm xác định với mọi $x \ge 0$, thay vì chỉ trên $[0 \mathinner{.\,.} 1]$, thì rất dễ loại bỏ dấu tổng khỏi (27) bằng cách nhận xét rằng
$$SG(x + 1) - SG(x) = G\left(\frac{1}{1 + x}\right) - \lim_{k \to \infty} G\left(\frac{1}{k + x}\right) = G\left(\frac{1}{1 + x}\right) - G(0) \tag{37}$$
khi $G$ liên tục. Vì $T\bigl((1 + x)G'\bigr) = (1 + x)(SG)'$, suy ra (xem bài tập 20) rằng
$$\frac{Tg(x)}{1 + x} - \frac{Tg(1 + x)}{2 + x} = \left(\frac{1}{1 + x} - \frac{1}{2 + x}\right) g\left(\frac{1}{1 + x}\right). \tag{38}$$
Nếu ta đặt $Tg(x) = 1/(1 + x)$, ta tìm thấy giá trị tương ứng của $g(x)$ là $1 + x - 1/(1 + x)$. Đặt $\varphi(x) = g'(x) = 1 + 1/(1 + x)^2$, sao cho $U\varphi(x) = -(Tg)'(x) = 1/(1 + x)^2$; đây chính là hàm $\varphi$ mà ta đang tìm kiếm.

Với cách chọn $\varphi$ này, ta có $2 \le \varphi(x)/U\varphi(x) = (1 + x)^2 + 1 \le 5$ với $0 \le x \le 1$, do đó
$$\tfrac{1}{5}\varphi \le U\varphi \le \tfrac{1}{2}\varphi.$$
Do tính dương của $U$ và $\varphi$, ta có thể áp dụng $U$ vào bất đẳng thức này một lần nữa, thu được $\frac{1}{25}\varphi \le \frac{1}{5}U\varphi \le U^2\varphi \le \frac{1}{2}U\varphi \le \frac{1}{4}\varphi$; và sau $n - 1$ lần áp dụng ta có
$$5^{-n}\varphi \le U^n\varphi \le 2^{-n}\varphi \tag{39}$$
cho hàm $\varphi$ cụ thể này. Gọi $\chi(x) = f_0'(x) = 1$ là hàm hằng; khi đó với $0 \le x \le 1$ ta có $\frac{5}{4}\chi \le \varphi \le 2\chi$, suy ra
$$\tfrac{5}{8} 5^{-n} \chi \le \tfrac{1}{2} 5^{-n} \varphi \le \tfrac{1}{2} U^n \varphi \le U^n \chi \le \tfrac{4}{5} U^n \varphi \le \tfrac{4}{5} 2^{-n} \varphi \le \tfrac{8}{5} 2^{-n} \chi.$$
Từ (35) suy ra rằng
$$\tfrac{5}{8}(\ln 2)^2 5^{-n} \le (-1)^n R_n''(x) \le \tfrac{16}{5}(\ln 2)^2 2^{-n}, \qquad \text{với } 0 \le x \le 1;$$
do đó theo (32) và (36), ta đã chứng minh được kết quả sau:

<!-- [Vol. 2 | Book Page 366 | PDF Page 378] -->
**Định lý W.** *Phân phối $F_n(x)$ bằng $\lg(1 + x) + O(2^{-n})$ khi $n \to \infty$. Thật vậy, $F_n(x) - \lg(1 + x)$ nằm giữa $\frac{5}{16}(-1)^{n+1} 5^{-n}\bigl(\ln(1 + x)\bigr)\bigl(\ln 2/(1 + x)\bigr)$ và $\frac{8}{5}(-1)^{n+1} 2^{-n}\bigl(\ln(1 + x)\bigr)\bigl(\ln 2/(1 + x)\bigr)$, với $0 \le x \le 1$.* $\blacksquare$

Với một cách chọn $\varphi$ hơi khác một chút, ta có thể thu được các cận chặt hơn (xem bài tập 21). Trên thực tế, Wirsing còn đi xa hơn nhiều trong bài báo của mình, chứng minh rằng
$$F_n(x) = \lg(1 + x) + (-\lambda)^n \Psi(x) + O\bigl(x(1 - x)(\lambda - 0.031)^n\bigr), \tag{40}$$
trong đó
$$\begin{aligned}
\lambda &= 0.30366\,30028\,98732\,65859\,74481\,21901\,55623\,31109 - \\
&= /\!/3, 3, 2, 2, 3, 13, 1, 174, 1, 1, 1, 2, 2, 2, 1, 1, 1, 2, 2, 1, \ldots/\!/
\end{aligned} \tag{41}$$
là một hằng số cơ bản (dường như không liên quan đến các hằng số quen thuộc hơn), và trong đó $\Psi$ là một hàm thú vị giải tích trên toàn bộ mặt phẳng phức ngoại trừ tia thực âm từ $-1$ đến $-\infty$. Hàm của Wirsing thỏa mãn $\Psi(0) = \Psi(1) = 0$, $\Psi'(0) < 0$, và $S\Psi = -\lambda\Psi$; do đó theo (37) nó thỏa mãn đồng nhất thức
$$\Psi(z) - \Psi(z + 1) = \frac{1}{\lambda} \Psi\left(\frac{1}{1 + z}\right). \tag{42}$$
Hơn nữa, Wirsing đã chứng minh rằng
$$\Psi\left(-\frac{u}{v} + \frac{i}{N}\right) = c\lambda^{-n} \log N + O(1) \qquad \text{khi } N \to \infty, \tag{43}$$
trong đó $c$ là một hằng số và $n = T(u, v)$ là số bước lặp khi thuật toán Euclid được áp dụng cho các số nguyên $u > v > 0$.

Một lời giải trọn vẹn cho bài toán của Gauss đã được tìm thấy vài năm sau đó bởi K. I. Babenko [*Doklady Akad. Nauk SSSR* **238** (1978), 1021–1024], người đã sử dụng các kỹ thuật mạnh mẽ của giải tích hàm để chứng minh rằng
$$F_n(x) = \lg(1 + x) + \sum_{j \ge 2} \lambda_j^n \Psi_j(x) \tag{44}$$
với mọi $0 \le x \le 1$, $n \ge 1$. Ở đây $|\lambda_2| > |\lambda_3| \ge |\lambda_4| \ge \cdots$, và mỗi $\Psi_j(z)$ là một hàm giải tích trên mặt phẳng phức ngoại trừ một nhát cắt tại $[-\infty \mathinner{.\,.} -1]$. Hàm $\Psi_2$ chính là hàm $\Psi$ của Wirsing, và $\lambda_2 = -\lambda$, trong khi $\lambda_3 \approx 0.10088$, $\lambda_4 \approx -0.03550$, $\lambda_5 \approx 0.01284$, $\lambda_6 \approx -0.00472$, $\lambda_7 \approx 0.00175$. Babenko cũng thiết lập thêm các tính chất của các trị riêng $\lambda_j$, đặc biệt chứng minh rằng chúng nhỏ cỡ hàm mũ khi $j \to \infty$, và tổng với $j \ge k$ trong (44) bị chặn bởi $(\pi^2/6)|\lambda_k|^{n-1} \min(x, 1 - x)$. [Thông tin thêm xuất hiện trong các bài báo của Babenko và Yuriev, *Doklady Akad. Nauk SSSR* **240** (1978), 1273–1276; Mayer và Roepstorff, *J. Statistical Physics* **47** (1987), 149–171; **50** (1988), 331–344; D. Hensley, *J. Number Theory* **49** (1994), 142–182; Daudé, Flajolet, và Vallée, *Lecture Notes in Comp. Sci.* **877** (1994), 144–158; Flajolet và Vallée, *Theoretical Comp. Sci.* **188** (1997), sắp xuất bản.] Giá trị 40 chữ số thập phân của $\lambda$ trong (41) được tính bởi John Hershberger.

<!-- [Vol. 2 | Book Page 367 | PDF Page 379] -->
**Từ liên tục sang rời rạc.** Bây giờ chúng ta đã thiết lập được các kết quả về phân phối xác suất cho liên phân số khi $X$ là một số thực có phân phối đều trong khoảng $[0 \mathinner{.\,.} 1)$. Nhưng một số thực là số hữu tỉ với xác suất bằng không—hầu hết mọi số đều là số vô tỉ—nên những kết quả này không áp dụng trực tiếp được cho thuật toán Euclid. Trước khi có thể áp dụng Định lý W vào bài toán của chúng ta, một số chi tiết kỹ thuật cần phải được vượt qua. Hãy xét nhận xét sau đây dựa trên lý thuyết độ đo sơ cấp:

**Bổ đề M.** *Giả sử $I_1, I_2, \ldots, J_1, J_2, \ldots$ là các khoảng đôi một rời nhau nằm trong khoảng $[0 \mathinner{.\,.} 1)$, và đặt*
$$\mathcal{I} = \bigcup_{k \ge 1} I_k, \qquad \mathcal{J} = \bigcup_{k \ge 1} J_k, \qquad \mathcal{K} = [0 \mathinner{.\,.} 1] \setminus (\mathcal{I} \cup \mathcal{J}).$$
*Giả sử rằng $\mathcal{K}$ có độ đo bằng không. Gọi $P_n$ là tập hợp $\{0/n, 1/n, \ldots, (n - 1)/n\}$. Khi đó*
$$\lim_{n \to \infty} \frac{|\mathcal{I} \cap P_n|}{n} = \mu(\mathcal{I}). \tag{45}$$
Ở đây $\mu(\mathcal{I})$ là độ đo Lebesgue của $\mathcal{I}$, cụ thể là $\sum_{k \ge 1} \text{độ dài}(I_k)$; và $|\mathcal{I} \cap P_n|$ ký hiệu số phần tử trong tập hợp $\mathcal{I} \cap P_n$.

*Chứng minh.* Đặt $\mathcal{I}_N = \bigcup_{1 \le k \le N} I_k$ và $\mathcal{J}_N = \bigcup_{1 \le k \le N} J_k$. Với $\epsilon > 0$ cho trước, tìm $N$ đủ lớn sao cho $\mu(\mathcal{I}_N) + \mu(\mathcal{J}_N) \ge 1 - \epsilon$, và đặt
$$\mathcal{K}_N = \mathcal{K} \cup \bigcup_{k > N} I_k \cup \bigcup_{k > N} J_k.$$
Nếu $I$ là một khoảng, có dạng bất kỳ trong các dạng $(a \mathinner{.\,.} b)$ hoặc $[a \mathinner{.\,.} b)$ hoặc $(a \mathinner{.\,.} b]$ hoặc $[a \mathinner{.\,.} b]$, rõ ràng là $\mu(I) = b - a$ và
$$n\mu(I) - 1 \le |I \cap P_n| \le n\mu(I) + 1.$$
Bây giờ đặt $r_n = |\mathcal{I}_N \cap P_n|$, $s_n = |\mathcal{J}_N \cap P_n|$, $t_n = |\mathcal{K}_N \cap P_n|$; ta có
$$\begin{gathered}
r_n + s_n + t_n = n; \\
n\mu(\mathcal{I}_N) - N \le r_n \le n\mu(\mathcal{I}_N) + N; \\
n\mu(\mathcal{J}_N) - N \le s_n \le n\mu(\mathcal{J}_N) + N.
\end{gathered}$$
Do đó
$$\begin{aligned}
\mu(\mathcal{I}) - \frac{N}{n} - \epsilon \le \mu(\mathcal{I}_N) - \frac{N}{n} \le \frac{r_n}{n} &\le \frac{r_n + t_n}{n} \\
&= 1 - \frac{s_n}{n} \le 1 - \mu(\mathcal{J}_N) + \frac{N}{n} \le \mu(\mathcal{I}) + \frac{N}{n} + \epsilon.
\end{aligned}$$
Điều này đúng với mọi $n$ và với mọi $\epsilon$; suy ra $\lim_{n \to \infty} r_n/n = \mu(\mathcal{I})$. $\blacksquare$

Bài tập 25 chỉ ra rằng Bổ đề M không tầm thường, theo nghĩa là cần có một số giả thiết khá chặt để chứng minh (45).

**Phân phối của các thương bộ phận.** Bây giờ chúng ta kết hợp Định lý W và Bổ đề M lại với nhau để suy ra một số sự kiện vững chắc về thuật toán Euclid.

<!-- [Vol. 2 | Book Page 368 | PDF Page 380] -->
**Định lý E.** *Cho $n$ và $k$ là các số nguyên dương, và gọi $p_k(a, n)$ là xác suất để thương số thứ $(k + 1)$ là $A_{k+1}$ trong thuật toán Euclid bằng $a$, khi $v = n$ và $u$ được chọn ngẫu nhiên. Khi đó*
$$\lim_{n \to \infty} p_k(a, n) = F_k\left(\frac{1}{a}\right) - F_k\left(\frac{1}{a + 1}\right),$$
*trong đó $F_k(x)$ là hàm phân phối (22).*

*Chứng minh.* Tập hợp $\mathcal{I}$ gồm tất cả các $X$ trong $[0 \mathinner{.\,.} 1)$ mà tại đó $A_{k+1} = a$ là một hợp của các khoảng rời nhau, và tập hợp $\mathcal{J}$ gồm tất cả các $X$ mà tại đó $A_{k+1} \ne a$ cũng vậy. Do đó Bổ đề M áp dụng được, với $\mathcal{K}$ là tập hợp tất cả các $X$ mà tại đó $A_{k+1}$ không xác định. Hơn nữa, $F_k(1/a) - F_k\bigl(1/(a + 1)\bigr)$ là xác suất để $1/(a + 1) < X_k \le 1/a$, chính là $\mu(\mathcal{I})$, xác suất để $A_{k+1} = a$. $\blacksquare$

Như một hệ quả của các Định lý E và W, ta có thể nói rằng một thương số bằng $a$ xảy ra với xác suất xấp xỉ
$$\lg(1 + 1/a) - \lg\bigl(1 + 1/(a + 1)\bigr) = \lg\bigl((a + 1)^2 / ((a + 1)^2 - 1)\bigr).$$
Như vậy
$$\begin{aligned}
\text{thương số bằng $1$ xảy ra trong khoảng $\lg(\tfrac{4}{3}) = 41.504$ phần trăm số trường hợp;} \\
\text{thương số bằng $2$ xảy ra trong khoảng $\lg(\tfrac{9}{8}) = 16.993$ phần trăm số trường hợp;} \\
\text{thương số bằng $3$ xảy ra trong khoảng $\lg(\tfrac{16}{15}) = \phantom{0}9.311$ phần trăm số trường hợp;} \\
\text{thương số bằng $4$ xảy ra trong khoảng $\lg(\tfrac{25}{24}) = \phantom{0}5.889$ phần trăm số trường hợp.}
\end{aligned}$$
Thực ra, nếu thuật toán Euclid tạo ra các thương số $A_1, A_2, \ldots, A_t$, thì bản chất của các chứng minh ở trên sẽ chỉ đảm bảo hành vi này cho $A_k$ khi $k$ tương đối nhỏ so với $t$; các giá trị $A_{t-1}, A_{t-2}, \ldots$ không được bao hàm bởi chứng minh này. Nhưng trên thực tế ta có thể chỉ ra rằng phân phối của các thương số cuối cùng $A_{t-1}, A_{t-2}, \ldots$ về cơ bản cũng giống hệt như các thương số đầu tiên.

Ví dụ, hãy xét các khai triển liên phân số chính quy cho tập hợp tất cả các phân số thực sự (nhỏ hơn 1) có mẫu số là $29$:
$$\begin{array}{llll}
\frac{1}{29} = /\!/29/\!/ & \frac{8}{29} = /\!/3, 1, 1, 2/\!/ & \frac{15}{29} = /\!/1, 1, 14/\!/ & \frac{22}{29} = /\!/1, 3, 7/\!/ \\[3pt]
\frac{2}{29} = /\!/14, 2/\!/ & \frac{9}{29} = /\!/3, 4, 2/\!/ & \frac{16}{29} = /\!/1, 1, 4, 3/\!/ & \frac{23}{29} = /\!/1, 3, 1, 5/\!/ \\[3pt]
\frac{3}{29} = /\!/9, 1, 2/\!/ & \frac{10}{29} = /\!/2, 1, 9/\!/ & \frac{17}{29} = /\!/1, 1, 2, 2, 2/\!/ & \frac{24}{29} = /\!/1, 4, 1, 4/\!/ \\[3pt]
\frac{4}{29} = /\!/7, 4/\!/ & \frac{11}{29} = /\!/2, 1, 1, 1, 3/\!/ & \frac{18}{29} = /\!/1, 1, 1, 1, 1, 3/\!/ & \frac{25}{29} = /\!/1, 6, 4/\!/ \\[3pt]
\frac{5}{29} = /\!/5, 1, 4/\!/ & \frac{12}{29} = /\!/2, 2, 2, 2/\!/ & \frac{19}{29} = /\!/1, 1, 1, 9/\!/ & \frac{26}{29} = /\!/1, 8, 1, 2/\!/ \\[3pt]
\frac{6}{29} = /\!/4, 1, 5/\!/ & \frac{13}{29} = /\!/2, 4, 3/\!/ & \frac{20}{29} = /\!/1, 2, 4, 2/\!/ & \frac{27}{29} = /\!/1, 13, 2/\!/ \\[3pt]
\frac{7}{29} = /\!/4, 7/\!/ & \frac{14}{29} = /\!/2, 14/\!/ & \frac{21}{29} = /\!/1, 2, 1, 1, 1, 2/\!/ & \frac{28}{29} = /\!/1, 28/\!/
\end{array}$$
Có thể quan sát thấy một số điều trong bảng này.

a) Như đã đề cập trước đó, thương số cuối cùng luôn bằng $2$ hoặc lớn hơn. Hơn nữa, ta có đồng nhất thức hiển nhiên
$$/\!/x_1, \ldots, x_{n-1}, x_n + 1/\!/ = /\!/x_1, \ldots, x_{n-1}, x_n, 1/\!/, \tag{46}$$

<!-- [Vol. 2 | Book Page 369 | PDF Page 381] -->
cho thấy các liên phân số có thương số cuối cùng bằng đơn vị liên hệ với các liên phân số chính quy như thế nào.

b) Các giá trị ở các cột bên phải có mối liên hệ đơn giản với các giá trị ở các cột bên trái; độc giả có thể nhận ra sự tương ứng này trước khi đọc tiếp không? Đồng nhất thức có liên quan là
$$1 - /\!/x_1, x_2, \ldots, x_n/\!/ = /\!/1, x_1 - 1, x_2, \ldots, x_n/\!/; \tag{47}$$
xem bài tập 9.

c) Có sự đối xứng giữa trái và phải trong hai cột đầu tiên: Nếu $/\!/A_1, A_2, \ldots, A_t/\!/$ xuất hiện, thì $/\!/A_t, \ldots, A_2, A_1/\!/$ cũng xuất hiện. Điều này sẽ luôn luôn đúng (xem bài tập 26).

d) Nếu kiểm tra tất cả các thương số trong bảng, ta thấy có tổng cộng $96$ thương số, trong đó $\frac{39}{96} = 40.6$ phần trăm bằng $1$, $\frac{21}{96} = 21.9$ phần trăm bằng $2$, $\frac{8}{96} = 8.3$ phần trăm bằng $3$; điều này khớp khá tốt với các xác suất được liệt kê ở trên.

**Số bước chia.** Bây giờ chúng ta hãy quay lại bài toán ban đầu và khảo sát $T_n$, số bước chia trung bình khi $v = n$. (Xem Phương trình (19).) Dưới đây là một số giá trị mẫu của $T_n$:
$$\begin{array}{rccccccccccc}
n = & 95 & 96 & 97 & 98 & 99 & 100 & 101 & 102 & 103 & 104 & 105 \\
T_n = & 5.0 & 4.4 & 5.3 & 4.8 & 4.7 & 4.6 & 5.3 & 4.6 & 5.3 & 4.7 & 4.6 \\[4pt]
n = & 996 & 997 & 998 & 999 & 1000 & 1001 & \cdots & 9999 & 10000 & 10001 \\
T_n = & 6.5 & 7.3 & 7.0 & 6.8 & 6.4 & 6.7 & \cdots & 8.6 & 8.3 & 9.1 \\[4pt]
n = & 49998 & 49999 & 50000 & 50001 & \cdots & 99999 & 100000 & 100001 \\
T_n = & 9.8 & 10.6 & 9.7 & 10.0 & \cdots & 10.7 & 10.3 & 11.0
\end{array}$$
Hãy chú ý đến hành vi có phần thất thường; $T_n$ có xu hướng lớn hơn các giá trị lân cận khi $n$ là số nguyên tố, và tương ứng nhỏ hơn khi $n$ có nhiều ước số. (Trong danh sách này, $97$, $101$, $103$, $997$, và $49999$ là các số nguyên tố; $10001 = 73 \cdot 137$; $49998 = 2 \cdot 3 \cdot 13 \cdot 641$; $50001 = 3 \cdot 7 \cdot 2381$; $99999 = 3 \cdot 3 \cdot 41 \cdot 271$; và $100001 = 11 \cdot 9091$.) Không khó để hiểu tại sao điều này lại xảy ra: Nếu $\gcd(u, v) = d$, thuật toán Euclid áp dụng cho $u$ và $v$ hoạt động về cơ bản giống hệt như khi nó được áp dụng cho $u/d$ và $v/d$. Do đó, khi $v = n$ có nhiều ước số, có nhiều cách chọn $u$ mà tại đó $n$ hoạt động như thể nó nhỏ hơn.

Vì lẽ đó, chúng ta hãy xét một đại lượng *khác*, $\tau_n$, là số bước chia trung bình khi $v = n$ và khi $u$ *nguyên tố cùng nhau* với $n$. Như vậy
$$\tau_n = \frac{1}{\varphi(n)} \sum_{\substack{0 \le m < n \\ m \perp n}} T(m, n). \tag{48}$$
Suy ra rằng
$$T_n = \frac{1}{n} \sum_{d \backslash n} \varphi(d) \tau_d. \tag{49}$$

<!-- [Vol. 2 | Book Page 370 | PDF Page 382] -->
Dưới đây là bảng giá trị của $\tau_n$ ứng với cùng các giá trị của $n$ đã xét ở trên:
$$\begin{array}{rccccccccccc}
n = & 95 & 96 & 97 & 98 & 99 & 100 & 101 & 102 & 103 & 104 & 105 \\
\tau_n = & 5.4 & 5.3 & 5.3 & 5.6 & 5.2 & 5.2 & 5.4 & 5.3 & 5.4 & 5.3 & 5.6 \\[4pt]
n = & 996 & 997 & 998 & 999 & 1000 & 1001 & \cdots & 9999 & 10000 & 10001 \\
\tau_n = & 7.2 & 7.3 & 7.3 & 7.3 & 7.3 & 7.4 & \cdots & 9.21 & 9.21 & 9.22 \\[4pt]
n = & 49998 & 49999 & 50000 & 50001 & \cdots & 99999 & 100000 & 100001 \\
\tau_n = & 10.59 & 10.58 & 10.57 & 10.59 & \cdots & 11.170 & 11.172 & 11.172
\end{array}$$
Rõ ràng $\tau_n$ có hành vi ổn định hơn nhiều so với $T_n$, và nó sẽ dễ phân tích hơn. Việc kiểm tra bảng giá trị của $\tau_n$ với $n$ nhỏ cho thấy một số điểm bất thường kỳ lạ; chẳng hạn, $\tau_{50} = \tau_{100}$ và $\tau_{60} = \tau_{120}$. Nhưng khi $n$ tăng lên, các giá trị của $\tau_n$ quả thực biến thiên rất đều đặn, như bảng trên chỉ ra, và chúng không cho thấy mối liên hệ đáng kể nào với các tính chất phân tích ra thừa số của $n$. Nếu các giá trị $\tau_n$ này được vẽ như những hàm của $\ln n$ trên giấy vẽ đồ thị, ứng với các giá trị của $\tau_n$ đã cho ở trên, chúng nằm rất sát đường thẳng
$$\tau_n \approx 0.843 \ln n + 1.47. \tag{50}$$

Ta có thể giải thích hành vi này nếu nghiên cứu quá trình liên phân số chính quy thêm một chút nữa. Trong thuật toán Euclid như được biểu diễn ở (15), ta có
$$\frac{V_0}{U_0} \frac{V_1}{U_1} \ldots \frac{V_{t-1}}{U_{t-1}} = \frac{V_{t-1}}{U_0},$$
vì $U_{k+1} = V_k$; do đó nếu $U = U_0$ và $V = V_0$ nguyên tố cùng nhau, và nếu có $t$ bước chia, ta có
$$X_0 X_1 \ldots X_{t-1} = 1/U.$$
Đặt $U = N$ và $V = m < N$, ta tìm thấy
$$\ln X_0 + \ln X_1 + \cdots + \ln X_{t-1} = -\ln N. \tag{51}$$
Ta đã biết phân phối xấp xỉ của $X_0, X_1, X_2, \ldots$, nên ta có thể dùng phương trình này để ước lượng
$$t = T(N, m) = T(m, N) - 1.$$

Quay lại các công thức đứng trước Định lý W, ta thấy rằng giá trị trung bình của $\ln X_n$, khi $X_0$ là một số thực có phân phối đều trong $[0 \mathinner{.\,.} 1)$, là
$$\int_0^1 \ln x \, F_n'(x)\,dx = \int_0^1 \ln x \, f_n(x)\,dx / (1 + x), \tag{52}$$
trong đó $f_n(x)$ được định nghĩa trong (33). Bây giờ
$$f_n(x) = \frac{1}{\ln 2} + O(2^{-n}), \tag{53}$$

<!-- [Vol. 2 | Book Page 371 | PDF Page 383] -->
sử dụng các kết quả mà ta đã suy ra trước đó (xem bài tập 23); do đó giá trị trung bình của $\ln X_n$ được xấp xỉ rất tốt bởi
$$\begin{aligned}
\frac{1}{\ln 2} \int_0^1 \frac{\ln x}{1 + x}\,dx &= -\frac{1}{\ln 2} \int_0^\infty \frac{u e^{-u}}{1 + e^{-u}}\,du \\
&= -\frac{1}{\ln 2} \sum_{k \ge 1} (-1)^{k+1} \int_0^\infty u e^{-ku}\,du \\
&= -\frac{1}{\ln 2}\left(1 - \frac{1}{4} + \frac{1}{9} - \frac{1}{16} + \frac{1}{25} - \cdots\right) \\
&= -\frac{1}{\ln 2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots - 2\left(\frac{1}{4} + \frac{1}{16} + \frac{1}{36} + \cdots\right)\right) \\
&= -\frac{1}{2\ln 2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots\right) \\
&= -\pi^2 / (12\ln 2).
\end{aligned}$$
Theo (51), do đó ta kỳ vọng có công thức xấp xỉ
$$-t\pi^2 / (12\ln 2) \approx -\ln N;$$
nghĩa là, $t$ sẽ xấp xỉ bằng $\bigl((12\ln 2)/\pi^2\bigr) \ln N$. Hằng số $(12\ln 2)/\pi^2 = 0.842765913\ldots$ này hoàn toàn khớp với công thức thực nghiệm (50) thu được trước đó, vì vậy ta có lý do chính đáng để tin rằng công thức
$$\tau_n \approx \frac{12\ln 2}{\pi^2} \ln n + 1.47 \tag{54}$$
biểu thị hành vi tiệm cận thực sự của $\tau_n$ khi $n \to \infty$.

Nếu giả sử rằng (54) là đúng, ta thu được công thức
$$T_n \approx \frac{12\ln 2}{\pi^2}\left(\ln n - \sum_{d \backslash n} \frac{\Lambda(d)}{d}\right) + 1.47, \tag{55}$$
trong đó $\Lambda(d)$ là *hàm von Mangoldt* được định nghĩa bởi các quy tắc
$$\Lambda(n) = \begin{cases} \ln p, & \text{nếu $n = p^r$ với $p$ nguyên tố và $r \ge 1$;} \\ 0, & \text{trong trường hợp ngược lại.} \end{cases} \tag{56}$$
(Xem bài tập 27.) Ví dụ,
$$\begin{aligned}
T_{100} &\approx \frac{12\ln 2}{\pi^2}\left(\ln 100 - \frac{\ln 2}{2} - \frac{\ln 2}{4} - \frac{\ln 5}{5} - \frac{\ln 5}{25}\right) + 1.47 \\
&\approx (0.843)(4.605 - 0.347 - 0.173 - 0.322 - 0.064) + 1.47 \\
&\approx 4.59;
\end{aligned}$$
giá trị chính xác của $T_{100}$ là $4.56$.

<!-- [Vol. 2 | Book Page 372 | PDF Page 384] -->
Ta cũng có thể ước lượng số bước chia trung bình khi cả $u$ và $v$ đều có phân phối đều giữa $1$ và $N$, bằng cách tính
$$\frac{1}{N} \sum_{n=1}^N T_n. \tag{57}$$
Giả sử công thức (55), bài tập 29 chỉ ra rằng tổng này có dạng
$$\frac{12\ln 2}{\pi^2} \ln N + O(1), \tag{58}$$
và các tính toán thực nghiệm với cùng những con số được dùng để suy ra Phương trình 4.5.2–(65) cho thấy sự trùng khớp tốt với công thức
$$\frac{12\ln 2}{\pi^2} \ln N + 0.06. \tag{59}$$
Tất nhiên chúng ta vẫn chưa *chứng minh* được điều gì về $T_n$ và $\tau_n$ nói chung; cho đến nay chúng ta mới chỉ xem xét những lý do hợp lý giải thích tại sao một số công thức nhất định lại đúng. May mắn thay, hiện nay đã có thể đưa ra các chứng minh chặt chẽ, dựa trên phân tích cẩn thận của một số nhà toán học.

Hệ số đứng đầu $(12\ln 2)/\pi^2$ trong các công thức trên đã được thiết lập trước tiên, trong các nghiên cứu độc lập của John D. Dixon và Hans A. Heilbronn. Dixon [*J. Number Theory* **2** (1970), 414–422] đã phát triển lý thuyết về các phân phối $F_n(x)$ để chỉ ra rằng các thương bộ phận riêng lẻ về cơ bản độc lập với nhau theo một nghĩa thích hợp, và đã chứng minh rằng với mọi $\epsilon$ dương ta có $\bigl|T(m, n) - \bigl((12\ln 2)/\pi^2\bigr)\ln n\bigr| < (\ln n)^{(1/2)+\epsilon}$ ngoại trừ đối với $\exp\bigl(-c(\epsilon)(\log N)^{\epsilon/2}\bigr) N^2$ giá trị của $m$ và $n$ trong khoảng $1 \le m < n \le N$, trong đó $c(\epsilon) > 0$. Cách tiếp cận của Heilbronn hoàn toàn khác, làm việc hoàn toàn với các số nguyên thay vì các biến liên tục. Ý tưởng của ông, được trình bày dưới dạng sửa đổi đôi chút trong các bài tập 33 và 34, dựa trên thực tế là $\tau_n$ có thể được liên hệ với số cách biểu diễn $n$ theo một cách thức nhất định. Hơn nữa, bài báo của ông [*Number Theory and Analysis*, do Paul Turán biên tập (New York: Plenum, 1969), 87–96] chỉ ra rằng phân phối của từng thương bộ phận riêng lẻ $1, 2, \ldots$ mà chúng ta đã thảo luận ở trên thực sự áp dụng được cho toàn bộ tập hợp các thương bộ phận thuộc về các phân số có cùng một mẫu số cho trước; đây là một dạng mạnh hơn của Định lý E. Một kết quả còn sắc nét hơn nữa đã thu được vài năm sau đó bởi J. W. Porter [*Mathematika* **22** (1975), 20–28], người đã thiết lập rằng
$$\tau_n = \frac{12\ln 2}{\pi^2} \ln n + C + O(n^{-1/6+\epsilon}), \tag{60}$$
trong đó $C \approx 1.46707\,80794$ là hằng số
$$\frac{6\ln 2}{\pi^2}\bigl(3\ln 2 + 4\gamma - 24\pi^{-2}\zeta'(2) - 2\bigr) - \frac{1}{2}; \tag{61}$$
xem D. E. Knuth, *Computers and Math. with Applic.* **2** (1976), 137–139. Như vậy phỏng đoán (50) đã được chứng minh trọn vẹn. Sử dụng (60), Graham H. Norton [*J. Symbolic*

<!-- [Vol. 2 | Book Page 373 | PDF Page 385] -->
*Computation* **10** (1990), 53–58] đã mở rộng các tính toán của bài tập 29 để chứng minh rằng hằng số thực nghiệm $0.06$ trong (59) thực ra là
$$\frac{6\ln 2}{\pi^2}\bigl(3\ln 2 + 4\gamma - 12\pi^{-2}\zeta'(2) - 3\bigr) - 1 \approx 0.06535\,14259\ldots\,. \tag{62}$$

Thời gian chạy trung bình của thuật toán Euclid trên các số nguyên độ chính xác bội, sử dụng các thuật toán cổ điển cho số học, đã được G. E. Collins chứng minh là có cấp
$$\bigl(1 + \log\bigl(\max(u, v)/\gcd(u, v)\bigr)\bigr) \log\min(u, v) \tag{63}$$
trong *SICOMP* **3** (1974), 1–10.

**Tóm tắt.** Chúng ta đã tìm thấy rằng trường hợp xấu nhất của thuật toán Euclid xảy ra khi các đầu vào $u$ và $v$ của nó là các số Fibonacci liên tiếp (Định lý F); số bước chia khi $0 \le v < N$ sẽ không bao giờ vượt quá $\lceil 4.8\log_{10} N - 0.32 \rceil$. Chúng ta đã xác định được tần suất của các giá trị thương bộ phận khác nhau, chẳng hạn chỉ ra rằng bước chia tìm thấy $\lfloor u/v \rfloor = 1$ trong khoảng $41$ phần trăm số trường hợp (Định lý E). Và cuối cùng, các định lý của Heilbronn và Porter chứng minh rằng số bước chia trung bình $T_n$ khi $v = n$ xấp xỉ bằng
$$\bigl((12\ln 2)/\pi^2\bigr) \ln n \approx 1.9405\log_{10} n,$$
trừ đi một số hạng hiệu chỉnh dựa trên các ước số của $n$ như được chỉ ra trong Phương trình (55).

## BÀI TẬP

**► 1.** $[20]$ Vì thương số $\lfloor u/v \rfloor$ bằng đơn vị trong hơn $40$ phần trăm số trường hợp ở Thuật toán 4.5.2A, nên trên một số máy tính có thể sẽ có lợi nếu thực hiện một phép kiểm tra cho trường hợp này và tránh phép chia khi thương số bằng đơn vị. Chương trình `MIX` sau đây cho thuật toán Euclid có hiệu quả hơn Chương trình 4.5.2A hay không?
```mixal
    LDX  U    rX <- u.            SRAX 5    rAX <- rA.
    JMP  2F                       JL   2F   Có phải u - v < v?
1H  STX  V    v <- rX.            DIV  V    rX <- rAX mod v.
    SUB  V    rA <- u - v.    2H  LDA  V    rA <- v.
    CMPA V                        JXNZ 1B   Xong nếu rX = 0.  ■
```

**2.** $[M21]$ Tính tích ma trận
$$\begin{pmatrix} x_1 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} x_2 & 1 \\ 1 & 0 \end{pmatrix} \ldots \begin{pmatrix} x_n & 1 \\ 1 & 0 \end{pmatrix}.$$

**3.** $[M21]$ Giá trị của định thức sau là bao nhiêu?
$$\det \begin{pmatrix}
x_1 & 1 & 0 & \dots & 0 \\
-1 & x_2 & 1 & & 0 \\
0 & -1 & x_3 & 1 & \vdots \\
\vdots & & -1 & \ddots & 1 \\
0 & 0 & \dots & -1 & x_n
\end{pmatrix}\text{ ?}$$

**4.** $[M20]$ Chứng minh Phương trình (8).

<!-- [Vol. 2 | Book Page 374 | PDF Page 386] -->
**5.** $[HM25]$ Cho $x_1, x_2, \ldots$ là một dãy các số thực mà mỗi số đều lớn hơn một số thực dương $\epsilon$ nào đó. Chứng minh rằng liên phân số vô hạn $/\!/x_1, x_2, \ldots/\!/ = \lim_{n \to \infty} /\!/x_1, \ldots, x_n/\!/$ tồn tại. Hãy chỉ ra thêm rằng $/\!/x_1, x_2, \ldots/\!/$ không nhất thiết tồn tại nếu ta chỉ giả sử rằng $x_j > 0$ với mọi $j$.

**6.** $[M23]$ Chứng minh rằng khai triển liên phân số chính quy của một số là *duy nhất* theo nghĩa sau đây: Nếu $B_1, B_2, \ldots$ là các số nguyên dương, thì liên phân số vô hạn $/\!/B_1, B_2, \ldots/\!/$ là một số vô tỉ $X$ nằm giữa $0$ và $1$ mà liên phân số chính quy của nó có $A_n = B_n$ với mọi $n \ge 1$; và nếu $B_1, \ldots, B_m$ là các số nguyên dương với $B_m > 1$, thì liên phân số chính quy của $X = /\!/B_1, \ldots, B_m/\!/$ có $A_n = B_n$ với $1 \le n \le m$.

**7.** $[M26]$ Tìm tất cả các hoán vị $p(1)p(2)\ldots p(n)$ của các số nguyên $\{1, 2, \ldots, n\}$ sao cho $K_n(x_1, x_2, \ldots, x_n) = K_n(x_{p(1)}, x_{p(2)}, \ldots, x_{p(n)})$ là một đồng nhất thức với mọi $x_1, x_2, \ldots, x_n$.

**8.** $[M20]$ Chứng minh rằng $-1/X_n = /\!/A_n, \ldots, A_1, -X/\!/$, bất cứ khi nào $X_n$ được định nghĩa, trong quá trình liên phân số chính quy.

**9.** $[M21]$ Chứng minh rằng các liên phân số thỏa mãn các đồng nhất thức sau:
- a) $/\!/x_1, \ldots, x_n/\!/ = /\!/x_1, \ldots, x_k + /\!/x_{k+1}, \ldots, x_n/\!/\,/\!/, \qquad 1 \le k \le n$;
- b) $/\!/0, x_1, x_2, \ldots, x_n/\!/ = x_1 + /\!/x_2, \ldots, x_n/\!/, \qquad n \ge 1$;
- c) $/\!/x_1, \ldots, x_{k-1}, x_k, 0, x_{k+1}, x_{k+2}, \ldots, x_n/\!/ = /\!/x_1, \ldots, x_{k-1}, x_k + x_{k+1}, x_{k+2}, \ldots, x_n/\!/, \quad 1 \le k < n$;
- d) $1 - /\!/x_1, x_2, \ldots, x_n/\!/ = /\!/1, x_1 - 1, x_2, \ldots, x_n/\!/, \qquad n \ge 1$.

**10.** $[M28]$ Theo kết quả của bài tập 6, mọi số thực vô tỉ $X$ đều có một biểu diễn liên phân số chính quy duy nhất dưới dạng
$$X = A_0 + /\!/A_1, A_2, A_3, \ldots/\!/,$$
trong đó $A_0$ là một số nguyên và $A_1, A_2, A_3, \ldots$ là các số nguyên dương. Chứng minh rằng nếu $X$ có biểu diễn này thì liên phân số chính quy của $1/X$ là
$$1/X = B_0 + /\!/B_1, \ldots, B_m, A_5, A_6, \ldots/\!/$$
với các số nguyên thích hợp $B_0, B_1, \ldots, B_m$. (Trường hợp $A_0 < 0$ tất nhiên là thú vị nhất.) Hãy giải thích cách xác định các số $B$ theo $A_0, A_1, A_2, A_3$, và $A_4$.

**11.** $[M30]$ (J.-A. Serret, 1850.) Giả sử $X = A_0 + /\!/A_1, A_2, A_3, A_4, \ldots/\!/$ và $Y = B_0 + /\!/B_1, B_2, B_3, B_4, \ldots/\!/$ là các biểu diễn liên phân số chính quy của hai số thực $X$ và $Y$, theo nghĩa của bài tập 10. Chứng minh rằng các biểu diễn này "rốt cuộc trùng nhau", theo nghĩa là $A_{m+k} = B_{n+k}$ với $m$ và $n$ nào đó và với mọi $k \ge 0$, khi và chỉ khi ta có $X = (qY + r)/(sY + t)$ với các số nguyên $q, r, s, t$ nào đó có $|qt - rs| = 1$. (Định lý này là phần tương tự, đối với biểu diễn liên phân số, của kết quả đơn giản rằng biểu diễn của $X$ và $Y$ trong hệ thập phân rốt cuộc trùng nhau khi và chỉ khi $X = (10^q Y + r)/10^s$ với các số nguyên $q, r$, và $s$ nào đó.)

**► 12.** $[M30]$ Một *vô tỉ bậc hai* (quadratic irrationality) là một số có dạng $(\sqrt{D} - U)/V$, trong đó $D$, $U$, và $V$ là các số nguyên, $D > 0$, $V \ne 0$, và $D$ không phải là số chính phương. Ta có thể giả sử không mất tính tổng quát rằng $V$ là một ước số của $D - U^2$, vì nếu không số đó có thể được viết lại thành $(\sqrt{DV^2} - U|V|)/(V|V|)$.
- a) Chứng minh rằng khai triển liên phân số chính quy (theo nghĩa của bài tập 10) của một vô tỉ bậc hai $X = (\sqrt{D} - U)/V$ thu được bằng các công thức sau:
$$\begin{aligned}
V_0 &= V, & A_0 &= \lfloor X \rfloor, & U_0 &= U + A_0 V; \\
V_{n+1} &= (D - U_n^2)/V_n, & A_{n+1} &= \bigl\lfloor(\sqrt{D} + U_n)/V_{n+1}\bigr\rfloor, & U_{n+1} &= A_{n+1} V_{n+1} - U_n.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 375 | PDF Page 387] -->
- b) Chứng minh rằng $0 < U_n < \sqrt{D}$, $0 < V_n < 2\sqrt{D}$, với mọi $n > N$, trong đó $N$ là một số nguyên nào đó phụ thuộc vào $X$; do đó biểu diễn liên phân số chính quy của mọi vô tỉ bậc hai đều tuần hoàn kể từ một lúc nào đó. [*Gợi ý:* Chỉ ra rằng
$$(-\sqrt{D} - U)/V = A_0 + /\!/A_1, \ldots, A_n, -V_n/(\sqrt{D} + U_n)/\!/,$$
và sử dụng Phương trình (5) để chứng minh rằng $(\sqrt{D} + U_n)/V_n$ là số dương khi $n$ lớn.]
- c) Đặt $p_n = K_{n+1}(A_0, A_1, \ldots, A_n)$ và $q_n = K_n(A_1, \ldots, A_n)$, hãy chứng minh đồng nhất thức $V p_n^2 + 2U p_n q_n + \bigl((U^2 - D)/V\bigr) q_n^2 = (-1)^{n+1} V_{n+1}$.
- d) Chứng minh rằng biểu diễn liên phân số chính quy của một số vô tỉ $X$ tuần hoàn kể từ một lúc nào đó khi và chỉ khi $X$ là một vô tỉ bậc hai. (Đây là phần tương tự trong liên phân số của sự kiện là khai triển thập phân của một số thực $X$ tuần hoàn kể từ một lúc nào đó khi và chỉ khi $X$ là số hữu tỉ.)

**13.** $[M40]$ (J. Lagrange, 1767.) Cho $f(x) = a_n x^n + \cdots + a_0$, $a_n > 0$, là một đa thức với hệ số nguyên, không có nghiệm hữu tỉ, và có đúng một nghiệm thực $\xi > 1$. Hãy thử nghiệm với một chương trình máy tính để tìm khoảng một nghìn thương bộ phận đầu tiên của $\xi$, sử dụng thuật toán sau đây (vốn về cơ bản chỉ bao gồm phép cộng):
- **L1.** Đặt $A \leftarrow 1$.
- **L2.** Với $k = 0, 1, \ldots, n - 1$ (theo thứ tự này) và với $j = n - 1, \ldots, k$ (theo thứ tự này), đặt $a_j \leftarrow a_{j+1} + a_j$. (Bước này thay $f(x)$ bằng $g(x) = f(x + 1)$, một đa thức có các nghiệm nhỏ hơn các nghiệm của $f$ một đơn vị.)
- **L3.** Nếu $a_n + a_{n-1} + \cdots + a_0 < 0$, đặt $A \leftarrow A + 1$ và quay lại L2.
- **L4.** Xuất ra $A$ (là giá trị của thương bộ phận tiếp theo). Thay các hệ số $(a_n, a_{n-1}, \ldots, a_0)$ bằng $(-a_0, -a_1, \ldots, -a_n)$ và quay lại L1. (Bước này thay $f(x)$ bằng một đa thức có các nghiệm là nghịch đảo các nghiệm của $f$.)

Ví dụ, bắt đầu với $f(x) = x^3 - 2$, thuật toán sẽ xuất ra "$1$" (đổi $f(x)$ thành $x^3 - 3x^2 - 3x - 1$); sau đó là "$3$" (đổi $f(x)$ thành $10x^3 - 6x^2 - 6x - 1$); v.v.

**14.** $[M22]$ (A. Hurwitz, 1891.) Chứng minh rằng các quy tắc sau đây cho phép tìm khai triển liên phân số chính quy của $2X$, khi biết các thương bộ phận của $X$:
$$\begin{aligned}
2/\!/2a, b, c, \ldots/\!/ &= /\!/a, 2b + 2/\!/c, \ldots/\!/\,/\!/; \\
2/\!/2a + 1, b, c, \ldots/\!/ &= /\!/a, 1, 1 + 2/\!/b - 1, c, \ldots/\!/\,/\!/.
\end{aligned}$$
Sử dụng ý tưởng này để tìm khai triển liên phân số chính quy của $\frac{1}{2}e$, khi biết khai triển của $e$ trong (13).

**► 15.** $[M31]$ (R. W. Gosper.) Tổng quát hóa bài tập 14, hãy thiết kế một thuật toán tính liên phân số $X_0 + /\!/X_1, X_2, \ldots/\!/$ cho $(ax + b)/(cx + d)$, khi cho trước liên phân số $x_0 + /\!/x_1, x_2, \ldots/\!/$ của $x$, và cho trước các số nguyên $a, b, c, d$ với $ad \ne bc$. Hãy viết thuật toán của bạn dưới dạng một "đồng thường trình trực tuyến" (online coroutine) xuất ra nhiều $X_k$ nhất có thể trước khi đọc vào mỗi $x_j$. Hãy minh họa cách thuật toán của bạn tính $(97x + 39)/(-62x - 25)$ khi $x = -1 + /\!/5, 1, 1, 1, 2, 1, 2/\!/$.

**16.** $[HM30]$ (L. Euler, 1731.) Đặt $f_0(z) = (e^z - e^{-z})/(e^z + e^{-z}) = \tanh z$, và đặt $f_{n+1}(z) = 1/f_n(z) - (2n + 1)/z$. Chứng minh rằng, với mọi $n$, $f_n(z)$ là một hàm giải tích của biến phức $z$ trong một lân cận của gốc tọa độ, và nó thỏa mãn phương trình vi phân $f_n'(z) = 1 - f_n(z)^2 - 2n f_n(z)/z$. Sử dụng sự kiện này để chứng minh rằng
$$\tanh z = /\!/z^{-1}, 3z^{-1}, 5z^{-1}, 7z^{-1}, \ldots/\!/;$$

<!-- [Vol. 2 | Book Page 376 | PDF Page 388] -->
sau đó áp dụng quy tắc của Hurwitz (bài tập 14) để chứng minh rằng
$$e^{-1/n} = /\!/\overline{1, (2m + 1)n - 1, 1}/\!/, \qquad m \ge 0.$$
(Ký hiệu này biểu thị liên phân số vô hạn $/\!/1, n - 1, 1, 1, 3n - 1, 1, 1, 5n - 1, 1, \ldots/\!/$.) Đồng thời tìm khai triển liên phân số chính quy của $e^{-2/n}$ khi $n > 0$ là số lẻ.

**► 17.** $[M23]$ (a) Chứng minh rằng $/\!/x_1, -x_2/\!/ = /\!/x_1 - 1, 1, x_2 - 1/\!/$. (b) Tổng quát hóa đồng nhất thức này, thu được một công thức cho $/\!/x_1, -x_2, x_3, -x_4, x_5, -x_6, \ldots, x_{2n-1}, -x_{2n}/\!/$ trong đó tất cả các thương bộ phận đều là các số nguyên dương khi các $x$ là những số nguyên dương lớn. (c) Kết quả của bài tập 16 hàm ý rằng $\tan 1 = /\!/1, -3, 5, -7, \ldots/\!/$. Hãy tìm khai triển liên phân số chính quy của $\tan 1$.

**18.** $[M25]$ Chứng minh rằng $/\!/a_1, a_2, \ldots, a_m, x_1, a_1, a_2, \ldots, a_m, x_2, a_1, a_2, \ldots, a_m, x_3, \ldots/\!/ - /\!/a_m, \ldots, a_2, a_1, x_1, a_m, \ldots, a_2, a_1, x_2, a_m, \ldots, a_2, a_1, x_3, \ldots/\!/$ không phụ thuộc vào $x_1, x_2, x_3, \ldots$. *Gợi ý:* Nhân cả hai liên phân số với $K_m(a_1, a_2, \ldots, a_m)$.

**19.** $[M20]$ Chứng minh rằng $F(x) = \log_b(1 + x)$ thỏa mãn Phương trình (24).

**20.** $[HM20]$ Suy ra (38) từ (37).

**21.** $[HM29]$ (E. Wirsing.) Các cận (39) đã thu được cho một hàm $\varphi$ tương ứng với $g$ có $Tg(x) = 1/(x + 1)$. Chứng minh rằng hàm tương ứng với $Tg(x) = 1/(x + c)$ mang lại các cận tốt hơn, khi $c > 0$ là một hằng số thích hợp.

**22.** $[HM46]$ (K. I. Babenko.) Hãy xây dựng các phương tiện hiệu quả để tính các xấp xỉ chính xác cho các đại lượng $\lambda_j$ và $\Psi_j(x)$ trong (44), với $j \ge 3$ nhỏ và với $0 \le x \le 1$.

**23.** $[HM23]$ Chứng minh (53), sử dụng các kết quả từ chứng minh của Định lý W.

**24.** $[M22]$ Giá trị trung bình của một thương bộ phận $A_n$ trong khai triển liên phân số chính quy của một số thực ngẫu nhiên là bao nhiêu?

**25.** $[HM25]$ Tìm một ví dụ về một tập hợp $\mathcal{I} = I_1 \cup I_2 \cup I_3 \cup \cdots \subseteq [0 \mathinner{.\,.} 1]$, trong đó các $I$ là các khoảng rời nhau, mà tại đó (45) không nghiệm đúng.

**26.** $[M23]$ Chứng minh rằng nếu các số $\{1/n, 2/n, \ldots, \lfloor n/2 \rfloor/n\}$ được biểu diễn dưới dạng các liên phân số chính quy, thì kết quả đối xứng giữa trái và phải, theo nghĩa là $/\!/A_t, \ldots, A_2, A_1/\!/$ xuất hiện bất cứ khi nào $/\!/A_1, A_2, \ldots, A_t/\!/$ xuất hiện.

**27.** $[M21]$ Suy ra (55) từ (49) và (54).

**28.** $[M23]$ Chứng minh các đồng nhất thức sau đây liên quan đến ba hàm số học $\varphi(n)$, $\mu(n)$, $\Lambda(n)$:
- a) $\displaystyle \sum_{d \backslash n} \mu(d) = \delta_{n1}$.
- b) $\displaystyle \ln n = \sum_{d \backslash n} \Lambda(d), \qquad n = \sum_{d \backslash n} \varphi(d)$.
- c) $\displaystyle \Lambda(n) = \sum_{d \backslash n} \mu\left(\frac{n}{d}\right) \ln d, \qquad \varphi(n) = \sum_{d \backslash n} \mu\left(\frac{n}{d}\right) d$.

**29.** $[M23]$ Giả sử rằng $T_n$ được cho bởi (55), hãy chứng minh rằng (57) bằng (58).

**► 30.** $[HM32]$ Biến thể "tham lam" sau đây của thuật toán Euclid thường được đề xuất: Thay vì thay thế $v$ bằng $u \bmod v$ trong bước chia, hãy thay nó bằng $|(u \bmod v) - v|$ nếu $u \bmod v > \frac{1}{2}v$. Như vậy, chẳng hạn, nếu $u = 26$ và $v = 7$, ta có $\gcd(26, 7) = \gcd(-2, 7) = \gcd(7, 2)$; $-2$ là *số dư có độ lớn nhỏ nhất* khi trừ các bội của $7$ khỏi $26$. Hãy so sánh quy trình này với thuật toán Euclid; ước lượng số bước chia mà phương pháp này tiết kiệm được trong trường hợp trung bình.

<!-- [Vol. 2 | Book Page 377 | PDF Page 389] -->
**► 31.** $[M35]$ Tìm trường hợp xấu nhất của biến thể thuật toán Euclid được đề xuất trong bài tập 30: Các đầu vào nhỏ nhất $u > v > 0$ đòi hỏi $n$ bước chia là gì?

**32.** $[20]$ (a) Một dãy mã Morse có độ dài $n$ là một xâu gồm $r$ dấu chấm và $s$ dấu gạch ngang, trong đó $r + 2s = n$. Ví dụ, các dãy mã Morse có độ dài $4$ là
$$\cdot\cdot\cdot\cdot\,, \quad \cdot\cdot-\,, \quad \cdot-\cdot\,, \quad -\cdot\cdot\,, \quad --\,.$$
Lưu ý rằng continuant $K_4(x_1, x_2, x_3, x_4)$ là $x_1 x_2 x_3 x_4 + x_1 x_2 + x_1 x_4 + x_3 x_4 + 1$, hãy tìm và chứng minh một mối liên hệ đơn giản giữa $K_n(x_1, \ldots, x_n)$ và các dãy mã Morse có độ dài $n$. (b) (L. Euler, *Novi Comm. Acad. Sci. Pet.* **9** (1762), 53–69.) Chứng minh rằng
$$\begin{aligned}
K_{m+n}(x_1, \ldots, x_{m+n}) &= K_m(x_1, \ldots, x_m) K_n(x_{m+1}, \ldots, x_{m+n}) \\
&\qquad + K_{m-1}(x_1, \ldots, x_{m-1}) K_{n-1}(x_{m+2}, \ldots, x_{m+n}).
\end{aligned}$$

**33.** $[M32]$ Gọi $h(n)$ là số cách biểu diễn $n$ dưới dạng
$$n = xx' + yy', \qquad x > y > 0, \qquad x' > y' > 0, \qquad x \perp y, \qquad x, x', y, y' \text{ nguyên.}$$
- a) Chứng minh rằng nếu các điều kiện được nới lỏng để cho phép $x' = y'$, thì số cách biểu diễn là $h(n) + \lfloor(n - 1)/2\rfloor$.
- b) Chứng minh rằng với $y > 0$ và $0 < t \le y$ cố định, trong đó $t \perp y$, và với mỗi $x'$ cố định trong khoảng $0 < x' < n/(y + t)$ sao cho $x't \equiv n$ (modulo $y$), có *đúng* một biểu diễn của $n$ thỏa mãn các ràng buộc của (a) và điều kiện $x \equiv t$ (modulo $y$).
- c) Hệ quả là, $h(n) = \sum \bigl\lceil (n/(y + t) - t') / y \bigr\rceil - \lfloor(n - 1)/2\rfloor$, trong đó tổng được lấy trên tất cả các số nguyên dương $y, t, t'$ sao cho $t \perp y$, $t \le y$, $t' \le y$, $tt' \equiv n$ (modulo $y$).
- d) Chứng minh rằng mỗi biểu diễn trong số $h(n)$ biểu diễn đó đều có thể được viết một cách duy nhất dưới dạng
$$\begin{aligned}
x &= K_m(x_1, \ldots, x_m), & y &= K_{m-1}(x_1, \ldots, x_{m-1}), \\
x' &= K_k(x_{m+1}, \ldots, x_{m+k}) d, & y' &= K_{k-1}(x_{m+2}, \ldots, x_{m+k}) d,
\end{aligned}$$
trong đó $m, k, d$, và các $x_j$ là những số nguyên dương với $x_1 \ge 2$, $x_{m+k} \ge 2$, và $d$ là một ước số của $n$. Đồng nhất thức của bài tập 32 lúc này hàm ý rằng $n/d = K_{m+k}(x_1, \ldots, x_{m+k})$. Ngược lại, bất kỳ dãy số nguyên dương cho trước nào $x_1, \ldots, x_{m+k}$ sao cho $x_1 \ge 2$, $x_{m+k} \ge 2$, và $K_{m+k}(x_1, \ldots, x_{m+k})$ chia hết $n$, đều tương ứng theo cách này với $m + k - 1$ biểu diễn của $n$.
- e) Do đó $n T_n = \lfloor(5n - 3)/2\rfloor + 2h(n)$.

**34.** $[HM40]$ (H. Heilbronn.) Gọi $h_d(n)$ là số cách biểu diễn $n$ như trong bài tập 33 sao cho $xd < x'$, cộng với một nửa số cách biểu diễn với $xd = x'$.
- a) Gọi $g(n)$ là số cách biểu diễn khi bỏ đi yêu cầu $x \perp y$. Chứng minh rằng
$$h(n) = \sum_{d \backslash n} \mu(d) g\left(\frac{n}{d}\right), \qquad g(n) = 2 \sum_{d \backslash n} h_d\left(\frac{n}{d}\right).$$
- b) Tổng quát hóa bài tập 33(b), chứng minh rằng với $d \ge 1$, $h_d(n) = \sum \bigl(n/(y(y + t))\bigr) + O(n)$, trong đó tổng được lấy trên tất cả các số nguyên $y$ và $t$ sao cho $t \perp y$ và $0 < t \le y < \sqrt{n/d}$.
- c) Chứng minh rằng $\sum_{y=1}^n \bigl(y/(y + t)\bigr) = \varphi(y) \ln 2 + O\bigl(\sigma_{-1}(y)\bigr)$, trong đó tổng được lấy trên khoảng $0 < t \le y$, $t \perp y$; và trong đó $\sigma_{-1}(y) = \sum_{d \backslash y} (1/d)$.
- d) Chứng minh rằng $\sum_{y=1}^n \varphi(y)/y^2 = \sum_{d=1}^n \mu(d) H_{\lfloor n/d \rfloor} / d^2$.
- e) Do đó ta có công thức tiệm cận
$$T_n = \bigl((12\ln 2)/\pi^2\bigr)\biggl(\ln n - \sum_{d \backslash n} \Lambda(d)/d\biggr) + O\bigl(\sigma_{-1}(n)^2\bigr).$$

<!-- [Vol. 2 | Book Page 378 | PDF Page 390] -->
**35.** $[HM41]$ (A. C. Yao và D. E. Knuth.) Chứng minh rằng tổng của tất cả các thương bộ phận cho các phân số $m/n$, với $1 \le m < n$, bằng $2\bigl(\sum \lfloor x/y \rfloor + \lfloor n/2 \rfloor\bigr)$, trong đó tổng được lấy trên tất cả các biểu diễn $n = xx' + yy'$ thỏa mãn các điều kiện của bài tập 33(a). Chứng minh rằng $\sum \lfloor x/y \rfloor = 3\pi^{-2} n(\ln n)^2 + O\bigl(n \log n (\log\log n)^2\bigr)$, và áp dụng kết quả này cho dạng "cổ đại" của thuật toán Euclid vốn chỉ sử dụng phép trừ thay vì phép chia.

**36.** $[M25]$ (G. H. Bradley.) Giá trị nhỏ nhất của $u_n$ sao cho việc tính $\gcd(u_1, \ldots, u_n)$ bằng Thuật toán 4.5.2C đòi hỏi $N$ phép chia là bao nhiêu, nếu thuật toán Euclid được sử dụng xuyên suốt? Giả sử rằng $N \ge n \ge 3$.

**37.** $[M38]$ (T. S. Motzkin và E. G. Straus.) Cho $a_1, \ldots, a_n$ là các số nguyên dương. Chứng minh rằng $\max K_n(a_{p(1)}, \ldots, a_{p(n)})$, trên mọi hoán vị $p(1)\ldots p(n)$ của $\{1, 2, \ldots, n\}$, đạt được khi $a_{p(1)} \ge a_{p(n)} \ge a_{p(2)} \ge a_{p(n-1)} \ge \cdots$; và giá trị nhỏ nhất đạt được khi $a_{p(1)} \le a_{p(n)} \le a_{p(3)} \le a_{p(n-2)} \le a_{p(5)} \le \cdots \le a_{p(6)} \le a_{p(n-3)} \le a_{p(4)} \le a_{p(n-1)} \le a_{p(2)}$.

**38.** $[M25]$ (J. Mikusiński.) Đặt $L(n) = \max_{m \ge 0} T(m, n)$. Định lý F chỉ ra rằng $L(n) \le \log_\phi(\sqrt{5}\,n + 1) - 2$; hãy chứng minh rằng $2L(n) \ge \log_\phi(\sqrt{5}\,n + 1) - 2$.

**► 39.** $[M25]$ (R. W. Gosper.) Nếu tỷ lệ đánh bóng trung bình (batting average) của một cầu thủ bóng chày là $.334$, thì số lần tối thiểu có thể mà anh ta đã lên đánh bóng là bao nhiêu? [Ghi chú cho những người không hâm mộ bóng chày: $\text{Tỷ lệ đánh bóng trung bình} = (\text{số cú đánh trúng})/(\text{số lần lên đánh bóng})$, được làm tròn đến ba chữ số thập phân.]

**► 40.** $[M28]$ (*Cây Stern–Brocot.*) Xét một cây nhị phân vô hạn trong đó mỗi nút được gán nhãn bằng phân số $(p_l + p_r)/(q_l + q_r)$, với $p_l/q_l$ là nhãn của tổ tiên bên trái gần nhất của nút đó và $p_r/q_r$ là nhãn của tổ tiên bên phải gần nhất của nút đó. (Một tổ tiên bên trái là một tổ tiên đứng trước nút đó theo thứ tự đối xứng, trong khi một tổ tiên bên phải đứng sau nút đó. Xem Mục 2.3.1 về định nghĩa của thứ tự đối xứng.) Nếu nút không có tổ tiên bên trái, $p_l/q_l = 0/1$; nếu nó không có tổ tiên bên phải, $p_r/q_r = 1/0$. Như vậy nhãn của nút gốc là $1/1$; nhãn của hai nút con của nó là $1/2$ và $2/1$; nhãn của bốn nút ở mức $2$ là $1/3, 2/3, 3/2$, và $3/1$, từ trái sang phải; nhãn của tám nút ở mức $3$ là $1/4, 2/5, 3/5, 3/4, 4/3, 5/3, 5/2, 4/1$; v.v.

Chứng minh rằng $p$ nguyên tố cùng nhau với $q$ trong mỗi nhãn $p/q$; hơn nữa, nút có nhãn $p/q$ đứng trước nút có nhãn $p'/q'$ theo thứ tự đối xứng khi và chỉ khi các nhãn thỏa mãn $p/q < p'/q'$. Hãy tìm mối liên hệ giữa liên phân số của nhãn một nút và đường đi tới nút đó, qua đó chỉ ra rằng mỗi số hữu tỉ dương xuất hiện làm nhãn của *đúng* một nút trong cây.

**41.** $[M40]$ (J. Shallit, 1979.) Chứng minh rằng khai triển liên phân số chính quy của
$$\frac{1}{2^1} + \frac{1}{2^3} + \frac{1}{2^7} + \cdots = \sum_{n \ge 1} \frac{1}{2^{2^n - 1}}$$
chỉ chứa các số $1$ và $2$ và có quy luật khá đơn giản. Chứng minh rằng các thương bộ phận của các số Liouville $\sum_{n \ge 1} l^{-n!}$ cũng có quy luật đều đặn, khi $l$ là một số nguyên bất kỳ $\ge 2$. [Các số sau này, được J. Liouville giới thiệu trong *J. de Math. Pures et Appl.* **16** (1851), 133–142, là những số được định nghĩa tường minh đầu tiên được chứng minh là *siêu việt*. Số đầu tiên và các hằng số tương tự lần đầu tiên được chứng minh là siêu việt bởi A. J. Kempner, *Trans. Amer. Math. Soc.* **17** (1916), 476–482.]

**42.** $[M30]$ (J. Lagrange, 1798.) Giả sử $X$ có khai triển liên phân số chính quy $/\!/A_1, A_2, \ldots/\!/$, và đặt $q_n = K_n(A_1, \ldots, A_n)$. Gọi $\|x\|$ là khoảng cách từ $x$ đến số nguyên gần nhất, cụ thể là $\min_p |x - p|$. Chứng minh rằng $\|qX\| \ge \|q_{n-1} X\|$ với $1 \le q < q_n$. (Như vậy các mẫu số $q_n$ của cái gọi là các giản phân (convergents) $p_n/q_n = /\!/A_1, \ldots, A_n/\!/$ là những số nguyên "phá kỷ lục" làm cho $\|qX\|$ đạt các mức thấp mới.)

<!-- [Vol. 2 | Book Page 379 | PDF Page 391] -->
**43.** $[M30]$ (D. W. Matula.) Chứng minh rằng quy tắc "làm tròn trung gian" (mediant rounding) cho các số gạch chéo cố định hoặc gạch chéo động, Phương trình 4.5.1–(1), có thể được cài đặt đơn giản như sau, khi số $x > 0$ không biểu diễn được: Giả sử khai triển liên phân số chính quy của $x$ là $a_0 + /\!/a_1, a_2, \ldots/\!/$, và đặt $p_n = K_{n+1}(a_0, \ldots, a_n)$, $q_n = K_n(a_1, \ldots, a_n)$. Khi đó $\text{round}(x) = (p_i/q_i)$, trong đó $(p_i/q_i)$ biểu diễn được nhưng $(p_{i+1}/q_{i+1})$ thì không. [*Gợi ý:* Xem bài tập 40.]

**44.** $[M25]$ Giả sử ta đang thực hiện số học gạch chéo cố định với phép làm tròn trung gian, trong đó phân số $(u/u')$ biểu diễn được khi và chỉ khi $|u| < M$ và $0 \le u' < N$ và $u \perp u'$. Hãy chứng minh hoặc bác bỏ đồng nhất thức $\bigl((u/u') \oplus (v/v')\bigr) \ominus (v/v') = (u/u')$ với mọi $(u/u')$ và $(v/v')$ biểu diễn được, miễn là $u' < \sqrt{N}$ và không xảy ra tràn số.

**45.** $[M25]$ Chứng minh rằng thuật toán Euclid (Thuật toán 4.5.2A) áp dụng cho hai số nhị phân $n$ bit đòi hỏi $O(n^2)$ đơn vị thời gian, khi $n \to \infty$. (Cùng cận trên đó hiển nhiên cũng đúng cho Thuật toán 4.5.2B.)

**46.** $[M43]$ Có thể giảm cận trên $O(n^2)$ trong bài tập 45 hay không, nếu sử dụng một thuật toán khác để tính ước số chung lớn nhất?

**47.** $[M40]$ Hãy phát triển một chương trình máy tính để tìm nhiều thương bộ phận của $x$ nhất có thể, khi $x$ là một số thực được cho với độ chính xác cao. Sử dụng chương trình của bạn để tính vài nghìn thương bộ phận đầu tiên của hằng số Euler $\gamma$, vốn có thể được tính như giải thích của D. W. Sweeney trong *Math. Comp.* **17** (1963), 170–178. (Nếu $\gamma$ là một số hữu tỉ, bạn có thể sẽ khám phá ra tử số và mẫu số của nó, qua đó giải quyết được một bài toán nổi tiếng trong toán học. Theo lý thuyết trong bài học, ta kỳ vọng thu được khoảng $0.97$ thương bộ phận trên mỗi chữ số thập phân, khi số đã cho là ngẫu nhiên. Không cần dùng phép chia độ chính xác bội; xem Thuật toán 4.5.2L và bài báo của J. W. Wrench, Jr. và D. Shanks, *Math. Comp.* **20** (1966), 444–447.)

**48.** $[M21]$ Gọi $T_0 = (1, 0, u)$, $T_1 = (0, 1, v)$, $\ldots$, $T_{n+1} = \bigl((-1)^{n+1} v/d, (-1)^n u/d, 0\bigr)$ là dãy các vectơ được tính bởi Thuật toán 4.5.2X (thuật toán Euclid mở rộng), và gọi $/\!/a_1, \ldots, a_n/\!/$ là liên phân số chính quy của $v/u$. Hãy biểu diễn $T_j$ theo các continuant liên quan đến $a_1, \ldots, a_n$, với $1 < j \le n$.

**49.** $[M33]$ Bằng cách điều chỉnh bước lặp cuối cùng của Thuật toán 4.5.2X sao cho $a_n$ có thể tùy chọn được thay bằng hai thương bộ phận $(a_n - 1, 1)$, ta có thể giả sử rằng số bước lặp, $n$, có tính chẵn lẻ cho trước. Tiếp tục bài tập trước, giả sử $\lambda$ và $\mu$ là các số thực dương tùy ý và đặt $\theta = \sqrt{\lambda\mu v/d}$, trong đó $d = \gcd(u, v)$. Chứng minh rằng nếu $n$ chẵn, và nếu $T_j = (x_j, y_j, z_j)$, ta có $\min_{j=1}^{n+1} \bigl|\lambda x_j + \mu z_j - [j\text{ chẵn}]\,\theta\bigr| \le \theta$.

**► 50.** $[M25]$ Cho một số vô tỉ $\alpha \in (0 \mathinner{.\,.} 1)$ và các số thực $\beta$ và $\gamma$ với $0 \le \beta < \gamma < 1$, gọi $f(\alpha, \beta, \gamma)$ là số nguyên không âm nhỏ nhất $n$ sao cho $\beta \le \alpha n \bmod 1 < \gamma$. (Một số nguyên như vậy tồn tại do định lý Weyl, bài tập 3.5–22.) Hãy thiết kế một thuật toán để tính $f(\alpha, \beta, \gamma)$.

**► 51.** $[M30]$ (*Khôi phục số hữu tỉ.*) Số $28481$ hóa ra lại bằng $41/316$ (modulo $199999$), theo nghĩa là $316 \cdot 28481 \equiv 41$. Làm thế nào một người có thể phát hiện ra điều này? Cho các số nguyên $a$ và $m$ với $m > a > 1$, hãy giải thích cách tìm các số nguyên $x$ và $y$ sao cho $ax \equiv y$ (modulo $m$), $x \perp y$, $0 < x \le \sqrt{m/2}$, và $|y| \le \sqrt{m/2}$, hoặc xác định rằng không tồn tại $x$ và $y$ như vậy. Có thể có nhiều hơn một nghiệm hay không?
