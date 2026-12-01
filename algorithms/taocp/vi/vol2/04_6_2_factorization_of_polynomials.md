<!-- [Vol. 2 | Book Page 439 | PDF Page 451] -->

## \*4.6.2. Phân tích đa thức thành nhân tử

Bây giờ chúng ta hãy xét bài toán *phân tích* các đa thức thành nhân tử, chứ không chỉ đơn thuần tìm ước chung lớn nhất của hai hay nhiều đa thức trong số chúng.

### Phân tích thành nhân tử theo modulo $p$.

Giống như trong trường hợp các số nguyên (các Mục 4.5.2, 4.5.4), bài toán phân tích thành nhân tử dường như khó hơn việc tìm ước chung lớn nhất. Thế nhưng việc phân tích các đa thức thành nhân tử theo modulo một số nguyên tố $p$ lại không khó thực hiện như ta có thể nghĩ. Việc tìm các nhân tử của một đa thức bậc $n$ tùy ý, theo modulo 2, dễ hơn rất nhiều so với việc sử dụng bất kỳ phương pháp đã biết nào để tìm các ước của một số nhị phân $n$-bit tùy ý. Tình huống đáng ngạc nhiên này là hệ quả của một thuật toán phân tích thành nhân tử giàu tính khai sáng được khám phá vào năm 1967 bởi Elwyn R. Berlekamp [*Bell System Technical J.* **46** (1967), 1853–1859].

Giả sử $p$ là một số nguyên tố; mọi phép toán số học trên các đa thức trong cuộc thảo luận dưới đây sẽ được thực hiện theo modulo $p$. Giả sử có ai đó đã cho chúng ta một đa thức $u(x)$, với các hệ số được chọn từ tập hợp $\{0, 1, \dots, p - 1\}$; ta có thể giả định rằng $u(x)$ là đa thức đơn khởi. Mục tiêu của chúng ta là biểu diễn $u(x)$ dưới dạng

$$u(x) = p_1(x)^{e_1} \dots p_r(x)^{e_r}, \tag{1}$$

trong đó $p_1(x), \dots, p_r(x)$ là các đa thức bất khả quy, đơn khởi, đôi một phân biệt.

Ở bước đầu tiên, ta có thể sử dụng một kỹ thuật tiêu chuẩn để xác định xem có số mũ nào trong số $e_1, \dots, e_r$ lớn hơn một hay không. Nếu

$$u(x) = u_n x^n + \dots + u_0 = v(x)^2 w(x), \tag{2}$$

thì đạo hàm (được lập theo cách thông thường, nhưng lấy theo modulo $p$) là

$$u'(x) = n u_n x^{n-1} + \dots + u_1 = 2v(x)v'(x)w(x) + v(x)^2 w'(x), \tag{3}$$

và đây là một bội của nhân tử bình phương $v(x)$. Do đó bước đầu tiên của chúng ta trong việc phân tích $u(x)$ thành nhân tử là lập

$$\gcd\bigl(u(x), u'(x)\bigr) = d(x). \tag{4}$$

Nếu $d(x)$ bằng $1$, ta biết rằng $u(x)$ là *không chính phương* (*squarefree* — hay *không có nhân tử bội*), tức là tích của các đa thức nguyên tố phân biệt $p_1(x) \dots p_r(x)$. Nếu $d(x)$ không bằng $1$ và $d(x) \ne u(x)$, thì $d(x)$ là một nhân tử thực sự của $u(x)$; mối quan hệ giữa các nhân tử của $d(x)$ và các nhân tử của $u(x)/d(x)$ giúp tăng tốc quá trình phân tích thành nhân tử một cách tốt đẹp trong trường hợp này (xem các bài tập 34 và 36). Cuối cùng, nếu $d(x) = u(x)$, ta phải có $u'(x) = 0$; do đó hệ số $u_k$ của $x^k$ chỉ khác không khi $k$ là một bội của $p$. Điều này có nghĩa là $u(x)$ có thể được viết như một đa thức có dạng $v(x^p)$, và trong trường hợp như vậy ta có

$$u(x) = v(x^p) = \bigl(v(x)\bigr)^p; \tag{5}$$

quá trình phân tích thành nhân tử có thể được hoàn tất bằng cách tìm các nhân tử bất khả quy của $v(x)$ rồi nâng chúng lên lũy thừa bậc $p$.

<!-- [Vol. 2 | Book Page 440 | PDF Page 452] -->

Đồng nhất thức (5) có vẻ hơi lạ lẫm đối với độc giả; đây là một sự kiện quan trọng làm nền tảng cho thuật toán của Berlekamp và cho một số phương pháp khác mà chúng ta sẽ thảo luận. Ta có thể chứng minh nó như sau: Nếu $v_1(x)$ và $v_2(x)$ là các đa thức bất kỳ theo modulo $p$, thì

$$\begin{aligned}
\bigl(v_1(x) + v_2(x)\bigr)^p &= v_1(x)^p + \binom{p}{1} v_1(x)^{p-1} v_2(x) + \dots + \binom{p}{p-1} v_1(x) v_2(x)^{p-1} + v_2(x)^p \\
&= v_1(x)^p + v_2(x)^p,
\end{aligned}$$

vì các hệ số nhị thức $\binom{p}{1}, \dots, \binom{p}{p-1}$ đều là bội của $p$. Hơn nữa, nếu $a$ là một số nguyên bất kỳ, ta có $a^p \equiv a \pmod{p}$ theo định lý Fermat. Do đó khi $v(x) = v_m x^m + v_{m-1} x^{m-1} + \dots + v_0$, ta thấy rằng

$$\begin{aligned}
v(x)^p &= (v_m x^m)^p + (v_{m-1} x^{m-1})^p + \dots + (v_0)^p \\
&= v_m x^{mp} + v_{m-1} x^{(m-1)p} + \dots + v_0 = v(x^p).
\end{aligned}$$

Các nhận xét ở trên cho thấy bài toán phân tích một đa thức thành nhân tử được quy về bài toán phân tích một đa thức không chính phương thành nhân tử. Do đó, chúng ta hãy giả sử rằng

$$u(x) = p_1(x) p_2(x) \dots p_r(x) \tag{6}$$

là tích của các đa thức nguyên tố phân biệt. Làm thế nào chúng ta có thể đủ khéo léo để khám phá ra các $p_j(x)$ khi chỉ biết mỗi $u(x)$? Ý tưởng của Berlekamp là tận dụng định lý phần dư Trung Hoa, vốn có hiệu lực đối với các đa thức giống hệt như đối với các số nguyên (xem bài tập 3). Nếu $(s_1, s_2, \dots, s_r)$ là một bộ $r$ số nguyên bất kỳ theo $\bmod p$, định lý phần dư Trung Hoa hàm ý rằng *có một đa thức duy nhất $v(x)$ sao cho*

$$\begin{gathered}
v(x) \equiv s_1 \pmod{p_1(x)}, \qquad \dots, \qquad v(x) \equiv s_r \pmod{p_r(x)}, \\
\deg(v) < \deg(p_1) + \deg(p_2) + \dots + \deg(p_r) = \deg(u).
\end{gathered} \tag{7}$$

Ký hiệu "$g(x) \equiv h(x) \pmod{f(x)}$" xuất hiện ở đây có cùng ý nghĩa với "$g(x) \equiv h(x) \pmod{f(x) \text{ và } p}$" trong bài tập 3.2.2–11, vì chúng ta đang xét số học đa thức theo modulo $p$. Đa thức $v(x)$ trong (7) cung cấp cho ta một cách để tiếp cận các nhân tử của $u(x)$, bởi vì nếu $r \ge 2$ và $s_1 \ne s_2$, ta sẽ có $\gcd\bigl(u(x), v(x) - s_1\bigr)$ chia hết cho $p_1(x)$ nhưng không chia hết cho $p_2(x)$.

Vì nhận xét này cho thấy ta có thể thu thập thông tin về các nhân tử của $u(x)$ từ các nghiệm thích hợp $v(x)$ của (7), chúng ta hãy phân tích (7) kỹ hơn. Trước hết ta có thể nhận thấy rằng đa thức $v(x)$ thỏa mãn điều kiện $v(x)^p \equiv s_j^p = s_j \equiv v(x) \pmod{p_j(x)}$ với $1 \le j \le r$; do đó

$$v(x)^p \equiv v(x) \pmod{u(x)}, \qquad \deg(v) < \deg(u). \tag{8}$$

Thứ hai, ta có đồng nhất thức đa thức cơ bản

$$x^p - x \equiv (x - 0)(x - 1) \dots \bigl(x - (p - 1)\bigr) \pmod{p} \tag{9}$$

(xem bài tập 6); suy ra

$$v(x)^p - v(x) = \bigl(v(x) - 0\bigr)\bigl(v(x) - 1\bigr) \dots \bigl(v(x) - (p - 1)\bigr) \tag{10}$$

là một đồng nhất thức đối với bất kỳ đa thức $v(x)$ nào, khi ta làm việc theo modulo $p$. Nếu $v(x)$ thỏa mãn (8), từ đó suy ra rằng $u(x)$ là ước của vế trái của (10), vì vậy mọi

<!-- [Vol. 2 | Book Page 441 | PDF Page 453] -->

nhân tử bất khả quy của $u(x)$ đều phải là ước của một trong $p$ nhân tử nguyên tố cùng nhau ở vế phải của (10). Nói cách khác, *tất cả* các nghiệm của (8) đều phải có dạng của (7), với các số $s_1, s_2, \dots, s_r$ nào đó; có đúng $p^r$ nghiệm của (8).

Do đó, các nghiệm $v(x)$ của phương trình đồng dư (8) cung cấp chiếc chìa khóa cho việc phân tích $u(x)$ thành nhân tử. Thoạt nhìn có vẻ như việc tìm tất cả các nghiệm của (8) còn khó hơn cả việc phân tích $u(x)$ thành nhân tử ngay từ đầu, nhưng thực ra điều này không đúng, vì tập hợp các nghiệm của (8) đóng kín dưới phép cộng. Đặt $\deg(u) = n$; ta có thể xây dựng ma trận cỡ $n \times n$

$$Q = \begin{pmatrix}
q_{0,0} & q_{0,1} & \dots & q_{0,n-1} \\
\vdots & \vdots & & \vdots \\
q_{n-1,0} & q_{n-1,1} & \dots & q_{n-1,n-1}
\end{pmatrix} \tag{11}$$

trong đó

$$x^{pk} \equiv q_{k,n-1} x^{n-1} + \dots + q_{k,1} x + q_{k,0} \pmod{u(x)}. \tag{12}$$

Khi đó $v(x) = v_{n-1} x^{n-1} + \dots + v_1 x + v_0$ là một nghiệm của (8) khi và chỉ khi

$$(v_0, v_1, \dots, v_{n-1})Q = (v_0, v_1, \dots, v_{n-1}); \tag{13}$$

bởi vì phương trình sau cùng này nghiệm đúng khi và chỉ khi

$$v(x) = \sum_j v_j x^j = \sum_j \sum_k v_k q_{k,j} x^j \equiv \sum_k v_k x^{pk} = v(x^p) \equiv v(x)^p \pmod{u(x)}.$$

Do đó, thuật toán phân tích thành nhân tử của Berlekamp tiến hành như sau:
- **B1.** Đảm bảo rằng $u(x)$ là không chính phương; nói cách khác, nếu $\gcd\bigl(u(x), u'(x)\bigr) \ne 1$, hãy quy giảm bài toán phân tích $u(x)$ thành nhân tử, như đã nêu trước đó trong mục này.
- **B2.** Lập ma trận $Q$ được định nghĩa bởi (11) và (12). Việc này có thể được thực hiện theo một trong hai cách, tùy thuộc vào việc $p$ có rất lớn hay không, như sẽ được giải thích bên dưới.
- **B3.** "Tam giác hóa" ma trận $Q - I$, trong đó $I = (\delta_{ij})$ là ma trận đơn vị cỡ $n \times n$, tìm hạng $n - r$ của nó và tìm các vectơ độc lập tuyến tính $v^{[1]}, \dots, v^{[r]}$ sao cho $v^{[j]}(Q - I) = (0, 0, \dots, 0)$ với $1 \le j \le r$. (Vectơ đầu tiên $v^{[1]}$ luôn có thể được lấy là $(1, 0, \dots, 0)$, biểu diễn nghiệm tầm thường $v^{[1]}(x) = 1$ của (8). Phép tính có thể được thực hiện bằng cách sử dụng các phép biến đổi cột thích hợp, như được giải thích trong Thuật toán N bên dưới.) *Tại thời điểm này, $r$ là số lượng các nhân tử bất khả quy của $u(x)$*, bởi vì các nghiệm của (8) là $p^r$ đa thức tương ứng với các vectơ $t_1 v^{[1]} + \dots + t_r v^{[r]}$ với mọi cách chọn các số nguyên $0 \le t_1, \dots, t_r < p$. Do đó nếu $r = 1$, ta biết rằng $u(x)$ là bất khả quy, và thủ tục kết thúc.
- **B4.** Tính $\gcd\bigl(u(x), v^{[2]}(x) - s\bigr)$ với $0 \le s < p$, trong đó $v^{[2]}(x)$ là đa thức được biểu diễn bởi vectơ $v^{[2]}$. Kết quả sẽ là một sự phân tích thành nhân tử không tầm thường của $u(x)$, bởi vì $v^{[2]}(x) - s$ khác không và có bậc nhỏ hơn $\deg(u)$, và theo bài tập 7 ta có

$$u(x) = \prod_{0 \le s < p} \gcd\bigl(v(x) - s,\, u(x)\bigr) \tag{14}$$

bất cứ khi nào $v(x)$ thỏa mãn (8).

<!-- [Vol. 2 | Book Page 442 | PDF Page 454] -->

Nếu việc sử dụng $v^{[2]}(x)$ chưa tách được thành công $u(x)$ thành $r$ nhân tử, các nhân tử tiếp theo có thể thu được bằng cách tính $\gcd\bigl(v^{[k]}(x) - s, w(x)\bigr)$ với $0 \le s < p$ và mọi nhân tử $w(x)$ đã tìm được cho đến lúc đó, với $k = 3, 4, \dots,$ cho đến khi thu đủ $r$ nhân tử. (Nếu ta chọn $s_i \ne s_j$ trong (7), ta thu được một nghiệm $v(x)$ của (8) giúp phân biệt $p_i(x)$ với $p_j(x)$; một đa thức $v^{[k]}(x) - s$ nào đó sẽ chia hết cho $p_i(x)$ mà không chia hết cho $p_j(x)$, vì vậy thủ tục này rốt cuộc sẽ tìm ra tất cả các nhân tử.)

Nếu $p$ bằng 2 hoặc 3, các phép tính của bước này khá hiệu quả; nhưng nếu $p$ lớn hơn khoảng 25 chẳng hạn, thì có một cách tiến hành tốt hơn nhiều, như chúng ta sẽ thấy sau. $\blacksquare$

*Ghi chú lịch sử:* M. C. R. Butler [*Quart. J. Math.* **5** (1954), 102–107] đã nhận xét rằng ma trận $Q - I$ tương ứng với một đa thức không chính phương có $r$ nhân tử bất khả quy sẽ có hạng bằng $n - r$, theo modulo $p$. Thực vậy, sự kiện này đã hàm ẩn trong một kết quả tổng quát hơn của K. Petr [*Časopis pro Pěstování Matematiky a Fysiky* **66** (1937), 85–94], người đã xác định đa thức đặc trưng của $Q$. Xem thêm Š. Schwarz, *Quart. J. Math.* **7** (1956), 110–124.

Để làm ví dụ cho Thuật toán B, bây giờ chúng ta hãy xác định sự phân tích thành nhân tử của

$$u(x) = x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8 \tag{15}$$

theo modulo 13. (Đa thức này xuất hiện trong một số ví dụ ở Mục 4.6.1.) Một phép tính nhanh sử dụng Thuật toán 4.6.1E cho thấy $\gcd\bigl(u(x), u'(x)\bigr) = 1$; do đó $u(x)$ là không chính phương, và ta chuyển sang bước B2. Bước B2 bao gồm việc tính ma trận $Q$, trong trường hợp này là một mảng $8 \times 8$. Hàng đầu tiên của $Q$ luôn là $(1, 0, 0, \dots, 0)$, biểu diễn đa thức $x^0 \bmod u(x) = 1$. Hàng thứ hai biểu diễn $x^{13} \bmod u(x)$, và tổng quát, $x^k \bmod u(x)$ có thể dễ dàng được xác định như sau (đối với các giá trị tương đối nhỏ của $k$): Nếu

$$u(x) = x^n + u_{n-1} x^{n-1} + \dots + u_1 x + u_0$$

và nếu

$$x^k \equiv a_{k,n-1} x^{n-1} + \dots + a_{k,1} x + a_{k,0} \pmod{u(x)},$$

thì

$$\begin{aligned}
x^{k+1} &\equiv a_{k,n-1} x^n + \dots + a_{k,1} x^2 + a_{k,0} x \\
&\equiv a_{k,n-1}(-u_{n-1} x^{n-1} - \dots - u_1 x - u_0) + a_{k,n-2} x^{n-1} + \dots + a_{k,0} x \\
&= a_{k+1,n-1} x^{n-1} + \dots + a_{k+1,1} x + a_{k+1,0},
\end{aligned}$$

trong đó

$$a_{k+1,j} = a_{k,j-1} - a_{k,n-1} u_j. \tag{16}$$

Trong công thức này $a_{k,-1}$ được coi là bằng không, sao cho $a_{k+1,0} = -a_{k,n-1} u_0$. Hệ thức truy hồi kiểu "thanh ghi dịch" đơn giản (16) giúp ta dễ dàng tính được $x^k \bmod u(x)$ với $k = 1, 2, 3, \dots, (n - 1)p$. Bên trong máy tính, phép tính này tất nhiên thường được thực hiện bằng cách duy trì một mảng một chiều $(a_{n-1}, \dots, a_1, a_0)$ và lặp đi lặp lại việc gán

$$t \leftarrow a_{n-1}, \quad a_{n-1} \leftarrow (a_{n-2} - t u_{n-1}) \bmod p, \quad \dots, \quad a_1 \leftarrow (a_0 - t u_1) \bmod p,$$

<!-- [Vol. 2 | Book Page 443 | PDF Page 455] -->

và $a_0 \leftarrow (-t u_0) \bmod p$. (Chúng ta đã thấy các thủ tục tương tự liên quan đến việc sinh số ngẫu nhiên, 3.2.2–(10).) Đối với đa thức ví dụ $u(x)$ trong (15), ta thu được dãy hệ số sau đây của $x^k \bmod u(x)$, sử dụng số học modulo 13:

$$\begin{array}{r@{\qquad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
k & a_{k,7} & a_{k,6} & a_{k,5} & a_{k,4} & a_{k,3} & a_{k,2} & a_{k,1} & a_{k,0} \\[2pt]
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\
2 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 \\
3 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \\
4 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\
5 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 \\
6 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
7 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
8 & 0 & 12 & 0 & 3 & 3 & 5 & 11 & 5 \\
9 & 12 & 0 & 3 & 3 & 5 & 11 & 5 & 0 \\
10 & 0 & 4 & 3 & 2 & 8 & 0 & 2 & 8 \\
11 & 4 & 3 & 2 & 8 & 0 & 2 & 8 & 0 \\
12 & 3 & 11 & 8 & 12 & 1 & 2 & 5 & 7 \\
13 & 11 & 5 & 12 & 10 & 11 & 7 & 1 & 2
\end{array}$$

Do đó hàng thứ hai của $Q$ là $(2, 1, 7, 11, 10, 12, 5, 11)$. Tương tự, ta có thể xác định $x^{26} \bmod u(x), \dots, x^{91} \bmod u(x)$, và ta tìm thấy rằng

$$\begin{aligned}
Q &= \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
2 & 1 & 7 & 11 & 10 & 12 & 5 & 11 \\
3 & 6 & 4 & 3 & 0 & 4 & 7 & 2 \\
4 & 3 & 6 & 5 & 1 & 6 & 2 & 3 \\
2 & 11 & 8 & 8 & 3 & 1 & 3 & 11 \\
6 & 11 & 8 & 6 & 2 & 7 & 10 & 9 \\
5 & 11 & 7 & 10 & 0 & 11 & 7 & 12 \\
3 & 3 & 12 & 5 & 0 & 11 & 9 & 12
\end{pmatrix}, \\
Q - I &= \begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
2 & 0 & 7 & 11 & 10 & 12 & 5 & 11 \\
3 & 6 & 3 & 3 & 0 & 4 & 7 & 2 \\
4 & 3 & 6 & 4 & 1 & 6 & 2 & 3 \\
2 & 11 & 8 & 8 & 2 & 1 & 3 & 11 \\
6 & 11 & 8 & 6 & 2 & 6 & 10 & 9 \\
5 & 11 & 7 & 10 & 0 & 11 & 6 & 12 \\
3 & 3 & 12 & 5 & 0 & 11 & 9 & 11
\end{pmatrix}.
\end{aligned} \tag{17}$$

Như vậy là hoàn tất bước B2; bước tiếp theo trong thủ tục của Berlekamp đòi hỏi phải tìm "không gian nhân" (*null space*) của $Q - I$. Tổng quát, giả sử $A$ là một ma trận cỡ $n \times n$ trên một trường, có hạng $n - r$ cần được xác định; giả sử thêm rằng chúng ta muốn xác định các vectơ độc lập tuyến tính $v^{[1]}, v^{[2]}, \dots, v^{[r]}$ sao cho $v^{[1]}A = v^{[2]}A = \dots = v^{[r]}A = (0, \dots, 0)$. Một thuật toán cho phép tính này có thể dựa trên nhận xét rằng bất kỳ cột nào của $A$ cũng có thể được nhân với một đại lượng khác không, và bất kỳ bội nào của một trong các cột của nó cũng có thể được cộng vào một cột khác, mà không làm thay đổi hạng hay các vectơ $v^{[1]}, \dots, v^{[r]}$. (Những phép

<!-- [Vol. 2 | Book Page 444 | PDF Page 456] -->

biến đổi này tương đương với việc thay $A$ bằng $AB$, trong đó $B$ là một ma trận không suy biến.) Do đó thủ tục "tam giác hóa" quen thuộc sau đây có thể được sử dụng.

**Thuật toán N** (*Thuật toán tìm không gian nhân*). Giả sử $A$ là một ma trận cỡ $n \times n$, có các phần tử $a_{ij}$ thuộc một trường và có các chỉ số nằm trong phạm vi $0 \le i, j < n$. Thuật toán này xuất ra $r$ vectơ $v^{[1]}, \dots, v^{[r]}$, độc lập tuyến tính trên trường đó và thỏa mãn $v^{[j]}A = (0, \dots, 0)$, trong đó $n - r$ là hạng của $A$.
- **N1.** [Khởi tạo.] Đặt $c_0 \leftarrow c_1 \leftarrow \dots \leftarrow c_{n-1} \leftarrow -1$, $r \leftarrow 0$. (Trong suốt quá trình tính toán, ta sẽ có $c_j \ge 0$ chỉ khi $a_{c_j j} = -1$ và tất cả các phần tử khác của hàng $c_j$ đều bằng không.)
- **N2.** [Lặp theo $k$.] Thực hiện bước N3 với $k = 0, 1, \dots, n - 1$, sau đó kết thúc thuật toán.
- **N3.** [Quét hàng để tìm sự phụ thuộc.] Nếu có một $j$ nào đó trong phạm vi $0 \le j < n$ sao cho $a_{kj} \ne 0$ và $c_j < 0$, thì thực hiện như sau: Nhân cột $j$ của $A$ với $-1/a_{kj}$ (sao cho $a_{kj}$ trở thành bằng $-1$); sau đó cộng $a_{ki}$ lần cột $j$ vào cột $i$ với mọi $i \ne j$; cuối cùng đặt $c_j \leftarrow k$. (Vì không khó để chứng minh rằng $a_{sj} = 0$ với mọi $s < k$, nên các phép toán này không có tác động nào lên các hàng $0, 1, \dots, k - 1$ của $A$.)

Mặt khác, nếu không có $j$ nào trong phạm vi $0 \le j < n$ sao cho $a_{kj} \ne 0$ và $c_j < 0$, thì đặt $r \leftarrow r + 1$ và xuất ra vectơ

$$v^{[r]} = (v_0, v_1, \dots, v_{n-1})$$

được xác định bởi quy tắc

$$v_j = \begin{cases}
a_{ks}, & \text{nếu } c_s = j \ge 0; \\
1, & \text{nếu } j = k; \\
0, & \text{trong trường hợp ngược lại.}
\end{cases} \tag{18}$$

$\blacksquare$

Một ví dụ sẽ làm sáng tỏ cơ chế của thuật toán này. Giả sử $A$ là ma trận $Q - I$ của (17) trên trường các số nguyên modulo 13. Khi $k = 0$, ta xuất ra vectơ $v^{[1]} = (1, 0, 0, 0, 0, 0, 0, 0)$. Khi $k = 1$, ta có thể lấy $j$ ở bước N3 là một trong các giá trị $0, 2, 3, 4, 5, 6,$ hoặc $7$; sự lựa chọn ở đây là hoàn toàn tùy ý, mặc dù nó ảnh hưởng đến các vectơ cụ thể được thuật toán chọn để xuất ra. Để tính tay, thuận tiện nhất là chọn $j = 5$, vì đã có sẵn $a_{15} = 12 = -1$; các phép biến đổi cột của bước N3 khi đó sẽ đổi $A$ thành ma trận

$$\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
11 & 6 & 5 & 8 & 1 & 4 & 1 & 7 \\
3 & 3 & 9 & 5 & 9 & 6 & 6 & 4 \\
4 & 11 & 2 & 6 & 12 & 1 & 8 & 9 \\
5 & 11 & 11 & 7 & 10 & 6 & 1 & 10 \\
1 & 11 & 6 & 1 & 6 & 11 & 9 & 3 \\
12 & 3 & 11 & 9 & 6 & 11 & 12 & 2
\end{pmatrix}.$$

(Phần tử được đóng khung ở cột "5", hàng "1", được dùng ở đây để chỉ ra rằng $c_5 = 1$. Hãy nhớ rằng Thuật toán N đánh số các hàng và các cột của ma trận bắt đầu từ 0, chứ không phải 1.) Khi $k = 2$, ta có thể chọn $j = 4$ và tiến hành
<!-- [Vol. 2 | Book Page 445 | PDF Page 457] -->

theo cách tương tự, thu được các ma trận sau đây, tất cả đều có cùng không gian nhân với $Q - I$:

$$\begin{array}{c@{\qquad}c}
k = 2 & k = 3 \\[4pt]
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
8 & 1 & 3 & 11 & 4 & 9 & 10 & 6 \\
2 & 4 & 7 & 1 & 1 & 5 & 9 & 3 \\
12 & 3 & 0 & 5 & 3 & 5 & 4 & 5 \\
0 & 1 & 2 & 5 & 7 & 0 & 3 & 0 \\
11 & 6 & 7 & 0 & 7 & 0 & 6 & 12
\end{pmatrix}
&
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
9 & 9 & 8 & 9 & 11 & 8 & 8 & 5 \\
1 & 10 & 4 & 11 & 4 & 4 & 0 & 0 \\
5 & 12 & 12 & 7 & 3 & 4 & 6 & 7 \\
2 & 7 & 2 & 12 & 9 & 11 & 11 & 2
\end{pmatrix}
\\[12pt]
k = 4 & k = 5 \\[4pt]
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & \boxed{12} \\
1 & 10 & 4 & 11 & 4 & 4 & 0 & 0 \\
8 & 2 & 6 & 10 & 11 & 11 & 0 & 9 \\
1 & 6 & 4 & 11 & 2 & 0 & 0 & 10
\end{pmatrix}
&
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & \boxed{12} \\
\boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
5 & 0 & 0 & 0 & 5 & 5 & 0 & 9 \\
12 & 9 & 0 & 0 & 11 & 9 & 0 & 10
\end{pmatrix}
\end{array}$$

Bây giờ mọi cột không có phần tử đóng khung đều hoàn toàn bằng không; vì vậy khi $k = 6$ và $k = 7$ thuật toán xuất thêm hai vectơ nữa, cụ thể là

$$v^{[2]} = (0, 5, 5, 0, 9, 5, 1, 0), \qquad v^{[3]} = (0, 9, 11, 9, 10, 12, 0, 1).$$

Từ dạng của ma trận $A$ sau bước $k = 5$, hiển nhiên là các vectơ này thỏa mãn phương trình $vA = (0, \dots, 0)$. Vì phép tính đã tạo ra ba vectơ độc lập tuyến tính, nên $u(x)$ phải có đúng ba nhân tử bất khả quy.

Cuối cùng ta có thể chuyển sang bước B4 của thủ tục phân tích thành nhân tử. Phép tính $\gcd\bigl(u(x), v^{[2]}(x) - s\bigr)$ với $0 \le s < 13$, trong đó $v^{[2]}(x) = x^6 + 5x^5 + 9x^4 + 5x^2 + 5x$, cho kết quả là $x^5 + 5x^4 + 9x^3 + 5x + 5$ khi $s = 0$, và $x^3 + 8x^2 + 4x + 12$ khi $s = 2$; $\gcd$ bằng $1$ đối với các giá trị khác của $s$. Do đó $v^{[2]}(x)$ chỉ cung cấp cho ta hai trong số ba nhân tử. Chuyển sang tính $\gcd\bigl(v^{[3]}(x) - s,\, x^5 + 5x^4 + 9x^3 + 5x + 5\bigr)$, trong đó $v^{[3]}(x) = x^7 + 12x^5 + 10x^4 + 9x^3 + 11x^2 + 9x$, ta thu được nhân tử $x^4 + 2x^3 + 3x^2 + 4x + 6$ khi $s = 6$, $x + 3$ khi $s = 8$, và bằng $1$ trong các trường hợp còn lại. Như vậy sự phân tích đầy đủ thành nhân tử là

$$u(x) = (x^4 + 2x^3 + 3x^2 + 4x + 6)(x^3 + 8x^2 + 4x + 12)(x + 3). \tag{19}$$

Bây giờ chúng ta hãy ước lượng thời gian chạy của phương pháp Berlekamp khi một đa thức bậc $n$ được phân tích thành nhân tử theo modulo $p$. Trước hết hãy giả sử rằng $p$ tương đối nhỏ, sao cho bốn phép toán số học có thể được thực hiện theo modulo $p$ trong một khoảng thời gian về cơ bản là cố định. (Phép chia modulo $p$ có thể được chuyển thành phép nhân, bằng cách lưu trữ một bảng các phần tử nghịch đảo như gợi ý trong bài tập 9; ví dụ, khi làm việc theo modulo 13, ta có $\frac{1}{2} = 7$, $\frac{1}{3} = 9$, v.v.) Phép tính ở bước B1

<!-- [Vol. 2 | Book Page 446 | PDF Page 458] -->

mất $O(n^2)$ đơn vị thời gian; bước B2 mất $O(pn^2)$. Đối với bước B3 ta sử dụng Thuật toán N, đòi hỏi nhiều nhất là $O(n^3)$ đơn vị thời gian. Cuối cùng, ở bước B4 ta có thể nhận thấy rằng phép tính $\gcd\bigl(f(x), g(x)\bigr)$ bằng thuật toán Euclid mất $O\bigl(\deg(f)\deg(g)\bigr)$ đơn vị thời gian; do đó phép tính $\gcd\bigl(v^{[j]}(x) - s, w(x)\bigr)$ với $j$ và $s$ cố định và với mọi nhân tử $w(x)$ của $u(x)$ đã tìm thấy cho đến lúc đó mất $O(n^2)$ đơn vị. Vì vậy bước B4 đòi hỏi nhiều nhất là $O(prn^2)$ đơn vị thời gian. *Thủ tục của Berlekamp phân tích một đa thức bậc $n$ tùy ý thành nhân tử, theo modulo $p$, trong $O(n^3 + prn^2)$ bước*, khi $p$ là một số nguyên tố nhỏ; và bài tập 5 chỉ ra rằng số lượng nhân tử trung bình, $r$, xấp xỉ bằng $\ln n$. Như vậy thuật toán này nhanh hơn nhiều so với bất kỳ phương pháp đã biết nào dùng để phân tích các số có $n$ chữ số trong hệ thống số cơ số $p$.

Tất nhiên, khi $n$ và $p$ nhỏ, một thủ tục phân tích thử-và-sai tương tự như Thuật toán 4.5.4A sẽ còn nhanh hơn cả phương pháp của Berlekamp. Bài tập 1 hàm ý rằng việc loại bỏ trước các nhân tử có bậc nhỏ khi $p$ nhỏ là một ý tưởng hay, trước khi chuyển sang bất kỳ thủ tục phức tạp hơn nào, ngay cả khi $n$ lớn.

Khi $p$ lớn, một cách cài đặt khác cho thủ tục của Berlekamp sẽ được sử dụng cho các phép tính. Phép chia modulo $p$ sẽ không được thực hiện bằng một bảng phụ trợ chứa các số nghịch đảo; thay vào đó phương pháp của bài tập 4.5.2–16, vốn mất $O\bigl((\log p)^2\bigr)$ bước, có lẽ sẽ được sử dụng. Khi đó bước B1 sẽ mất $O\bigl(n^2(\log p)^2\bigr)$ đơn vị thời gian; tương tự, bước B3 sẽ mất $O\bigl(n^3(\log p)^2\bigr)$. Ở bước B2, ta có thể lập $x^p \bmod u(x)$ theo một cách hiệu quả hơn so với (16) khi $p$ lớn: Mục 4.6.3 chỉ ra rằng giá trị này có thể thu được bằng cách về cơ bản sử dụng $O(\log p)$ phép bình phương theo $\bmod u(x)$, đi từ $x^k \bmod u(x)$ sang $x^{2k} \bmod u(x)$, kết hợp với phép nhân với $x$. Phép bình phương tương đối dễ thực hiện nếu trước tiên ta lập một bảng phụ trợ chứa $x^m \bmod u(x)$ với $m = n, n + 1, \dots, 2n - 2$; nếu $x^k \bmod u(x) = c_{n-1} x^{n-1} + \dots + c_1 x + c_0$, thì

$$x^{2k} \bmod u(x) = \bigl(c_{n-1}^2 x^{2n-2} + \dots + (c_1 c_0 + c_1 c_0)x + c_0^2\bigr) \bmod u(x),$$

trong đó $x^{2n-2}, \dots, x^n$ có thể được thay thế bằng các đa thức trong bảng phụ trợ. Tổng thời gian để tính $x^p \bmod u(x)$ lên tới $O\bigl(n^2(\log p)^3\bigr)$ đơn vị, và ta thu được hàng thứ hai của $Q$. Để có các hàng tiếp theo của $Q$, ta có thể tính $x^{2p} \bmod u(x)$, $x^{3p} \bmod u(x), \dots,$ đơn giản bằng cách nhân lặp đi lặp lại với $x^p \bmod u(x)$, theo một cách tương tự như phép bình phương $\bmod u(x)$; bước B2 được hoàn tất trong $O\bigl(n^3(\log p)^2\bigr)$ đơn vị thời gian bổ sung. Như vậy các bước B1, B2, và B3 mất tổng cộng $O\bigl(n^2(\log p)^3 + n^3(\log p)^2\bigr)$ đơn vị thời gian; ba bước này cho ta biết số lượng nhân tử của $u(x)$.

Thế nhưng khi $p$ lớn và ta đi đến bước B4, ta được yêu cầu tính ước chung lớn nhất cho $p$ giá trị khác nhau của $s$, và điều đó là không thể thực hiện nổi ngay cả khi $p$ chỉ lớn vừa phải. Rào cản này lần đầu tiên được vượt qua bởi Hans Zassenhaus [*J. Number Theory* **1** (1969), 291–311], người đã chỉ ra cách xác định tất cả các giá trị "hữu ích" của $s$ (xem bài tập 14); nhưng một cách tiến hành thậm chí còn tốt hơn đã được tìm ra bởi Zassenhaus và Cantor vào năm 1980. Nếu $v(x)$ là một nghiệm bất kỳ của (8), ta biết rằng $u(x)$ là ước của $v(x)^p - v(x) = v(x) \cdot \bigl(v(x)^{(p-1)/2} + 1\bigr) \cdot \bigl(v(x)^{(p-1)/2} - 1\bigr)$. Điều này gợi ý rằng ta hãy tính

$$\gcd\bigl(u(x),\, v(x)^{(p-1)/2} - 1\bigr); \tag{20}$$

<!-- [Vol. 2 | Book Page 447 | PDF Page 459] -->

với một chút may mắn, (20) sẽ là một nhân tử không tầm thường của $u(x)$. Trên thực tế, ta có thể xác định chính xác mức độ may mắn có liên quan, bằng cách xem xét (7). Giả sử $v(x) \equiv s_j \pmod{p_j(x)}$ với $1 \le j \le r$; khi đó $p_j(x)$ là ước của $v(x)^{(p-1)/2} - 1$ khi và chỉ khi $s_j^{(p-1)/2} \equiv 1 \pmod{p}$. Ta biết rằng có đúng $(p - 1)/2$ số nguyên $s$ trong phạm vi $0 \le s < p$ thỏa mãn $s^{(p-1)/2} \equiv 1 \pmod{p}$, do đó khoảng một nửa số đa thức $p_j(x)$ sẽ xuất hiện trong $\gcd$ (20). Chính xác hơn, nếu $v(x)$ là một nghiệm ngẫu nhiên của (8), trong đó tất cả $p^r$ nghiệm đều có khả năng xảy ra ngang nhau, thì xác suất để $\gcd$ (20) bằng $u(x)$ là đúng bằng

$$\bigl((p - 1)/2p\bigr)^r,$$

và xác suất để nó bằng $1$ là $\bigl((p + 1)/2p\bigr)^r$. Do đó xác suất thu được một nhân tử không tầm thường là

$$1 - \left(\frac{p - 1}{2p}\right)^r - \left(\frac{p + 1}{2p}\right)^r = 1 - \frac{1}{2^{r-1}}\left(1 + \binom{r}{2}p^{-2} + \binom{r}{4}p^{-4} + \dots\right) \ge \frac{4}{9},$$

với mọi $r \ge 2$ và $p \ge 3$.

Vì vậy, một ý tưởng hay là thay thế bước B4 bằng thủ tục sau đây, trừ phi $p$ khá nhỏ: Đặt $v(x) \leftarrow a_1 v^{[1]}(x) + a_2 v^{[2]}(x) + \dots + a_r v^{[r]}(x)$, trong đó các hệ số $a_j$ được chọn ngẫu nhiên trong phạm vi $0 \le a_j < p$. Gọi sự phân tích thành nhân tử từng phần hiện tại của $u(x)$ là $u_1(x) \dots u_t(x)$ trong đó ban đầu $t$ bằng $1$. Tính

$$g_i(x) = \gcd\bigl(u_i(x),\, v(x)^{(p-1)/2} - 1\bigr)$$

với mọi $i$ sao cho $\deg(u_i) > 1$; thay $u_i(x)$ bằng $g_i(x) \cdot \bigl(u_i(x)/g_i(x)\bigr)$ và tăng giá trị của $t$, bất cứ khi nào tìm thấy một $\gcd$ không tầm thường. Lặp lại quá trình này với các lựa chọn khác nhau của $v(x)$ cho đến khi $t = r$.

Nếu ta giả sử (như ta hoàn toàn có thể) rằng sẽ chỉ cần đến $O(\log r)$ nghiệm ngẫu nhiên $v(x)$ của (8), ta có thể đưa ra một cận trên cho thời gian cần thiết để thực hiện phương án thay thế này cho bước B4. Cần $O\bigl(rn(\log p)^2\bigr)$ bước để tính $v(x)$; và nếu $\deg(u_i) = d$, thì cần $O\bigl(d^2(\log p)^3\bigr)$ bước để tính $v(x)^{(p-1)/2} \bmod u_i(x)$ và thêm $O\bigl(d^2(\log p)^2\bigr)$ bước nữa để tính $\gcd\bigl(u_i(x), v(x)^{(p-1)/2} - 1\bigr)$. Như vậy tổng thời gian là $O\bigl(n^2(\log p)^3 \log r\bigr)$.

### Phân tích thành nhân tử theo bậc phân biệt.

Bây giờ chúng ta sẽ chuyển sang một cách có phần đơn giản hơn để tìm các nhân tử theo modulo $p$. Những ý tưởng mà chúng ta đã nghiên cứu từ đầu mục này tới giờ bao hàm nhiều góc nhìn sâu sắc và bổ ích về đại số tính toán, vì vậy tác giả không cần phải xin lỗi độc giả vì đã trình bày chúng; nhưng hóa ra bài toán phân tích thành nhân tử theo modulo $p$ thực sự có thể được giải quyết mà không cần dựa vào nhiều khái niệm đến thế.

Trước hết, ta có thể tận dụng sự kiện rằng một đa thức bất khả quy $q(x)$ có bậc $d$ là một ước của $x^{p^d} - x$, và nó không phải là ước của $x^{p^c} - x$ với $1 \le c < d$; xem bài tập 16. Do đó ta có thể tách riêng các nhân tử bất khả quy của từng bậc ra, bằng cách áp dụng chiến lược sau đây.
- **D1.** Loại bỏ các nhân tử bình phương, giống như trong phương pháp của Berlekamp. Đồng thời đặt $v(x) \leftarrow u(x)$, $w(x) \leftarrow \text{"}x\text{"}$, và $d \leftarrow 0$. (Ở đây $v(x)$ và $w(x)$ là các biến nhận giá trị là các đa thức.)

<!-- [Vol. 2 | Book Page 448 | PDF Page 460] -->

- **D2.** (Tại thời điểm này $w(x) = x^{p^d} \bmod v(x)$; tất cả các nhân tử bất khả quy của $v(x)$ đều phân biệt và có bậc $> d$.) Nếu $d + 1 > \frac{1}{2}\deg(v)$, thủ tục kết thúc vì ta hoặc có $v(x) = 1$ hoặc $v(x)$ là bất khả quy. Ngược lại, tăng $d$ thêm 1 và thay $w(x)$ bằng $w(x)^p \bmod v(x)$.
- **D3.** Tìm $g_d(x) = \gcd\bigl(w(x) - x, v(x)\bigr)$. (Đây là tích của tất cả các nhân tử bất khả quy của $u(x)$ có bậc bằng $d$.) Nếu $g_d(x) \ne 1$, thay $v(x)$ bằng $v(x)/g_d(x)$ và $w(x)$ bằng $w(x) \bmod v(x)$; đồng thời nếu bậc của $g_d(x)$ lớn hơn $d$, hãy sử dụng thuật toán bên dưới để tìm các nhân tử của nó. Quay lại bước D2. $\blacksquare$

Thủ tục này xác định tích của tất cả các nhân tử bất khả quy của từng bậc $d$, và do đó nó cho ta biết có bao nhiêu nhân tử ở mỗi bậc. Vì ba nhân tử của đa thức ví dụ (19) của chúng ta có các bậc khác nhau, nên tất cả chúng sẽ được khám phá mà không cần phải phân tích các đa thức $g_d(x)$ thành nhân tử.

Để hoàn thiện phương pháp, chúng ta cần một cách để tách đa thức $g_d(x)$ thành các nhân tử bất khả quy của nó khi $\deg(g_d) > d$. Michael Rabin đã chỉ ra vào năm 1976 rằng việc này có thể được thực hiện bằng cách làm số học trong trường gồm $p^d$ phần tử. David G. Cantor và Hans Zassenhaus đã khám phá ra vào năm 1979 rằng có một cách tiến hành thậm chí còn đơn giản hơn, dựa trên đồng nhất thức sau đây: Nếu $p$ là một số nguyên tố lẻ bất kỳ, ta có

$$g_d(x) = \gcd\bigl(g_d(x), t(x)\bigr)\, \gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} + 1\bigr)\, \gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} - 1\bigr) \tag{21}$$

đối với mọi đa thức $t(x)$, vì $t(x)^{p^d} - t(x)$ là một bội của tất cả các đa thức bất khả quy bậc $d$. (Ta có thể xem $t(x)$ như một phần tử của trường có kích thước $p^d$, khi trường đó bao gồm tất cả các đa thức lấy theo modulo một đa thức bất khả quy $f(x)$ như trong bài tập 16.) Bây giờ bài tập 29 chỉ ra rằng $\gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} - 1\bigr)$ sẽ là một nhân tử không tầm thường của $g_d(x)$ trong khoảng 50 phần trăm số lần, khi $t(x)$ là một đa thức ngẫu nhiên có bậc $\le 2d - 1$; do đó ta sẽ không cần nhiều phép thử ngẫu nhiên để khám phá ra tất cả các nhân tử. Không mất tính tổng quát, ta có thể giả sử rằng $t(x)$ là đa thức đơn khởi, vì các bội nguyên của $t(x)$ không tạo ra sự khác biệt nào ngoại trừ việc có thể làm đổi dấu $t(x)^{(p^d-1)/2}$. Như vậy trong trường hợp $d = 1$, ta có thể lấy $t(x) = x + s$, trong đó $s$ được chọn ngẫu nhiên.

Đôi khi thủ tục này trên thực tế sẽ thành công đối với $d > 1$ khi chỉ sử dụng các đa thức bậc nhất $t(x)$. Ví dụ, có tám đa thức bất khả quy $f(x)$ bậc 3, theo modulo 3, và tất cả chúng sẽ được phân biệt bằng cách tính $\gcd\bigl(f(x), (x + s)^{13} - 1\bigr)$ với $0 \le s < 3$:

$$\begin{array}{r@{\ }c@{\ }r@{\ }c@{\ }r@{\qquad}c@{\qquad}c@{\qquad}c}
\multicolumn{5}{c@{\qquad}}{f(x)} & s = 0 & s = 1 & s = 2 \\[4pt]
x^3 + & & & 2x + & 1 & 1 & 1 & 1 \\
x^3 + & & & 2x + & 2 & f(x) & f(x) & f(x) \\
x^3 + & x^2 + & & & 2 & f(x) & f(x) & 1 \\
x^3 + & x^2 + & & x + & 2 & f(x) & 1 & f(x) \\
x^3 + & x^2 + & & 2x + & 1 & 1 & f(x) & f(x) \\
x^3 + & 2x^2 + & & & 1 & 1 & f(x) & 1 \\
x^3 + & 2x^2 + & & x + & 1 & 1 & 1 & f(x) \\
x^3 + & 2x^2 + & & 2x + & 2 & f(x) & 1 & 1
\end{array}$$

<!-- [Vol. 2 | Book Page 449 | PDF Page 461] -->

Bài tập 31 chứa một lời giải thích một phần về lý do tại sao các đa thức bậc nhất lại có thể hiệu quả; tuy nhiên, khi số lượng các đa thức bất khả quy bậc $d$ vượt quá $2^p$, rõ ràng sẽ tồn tại những đa thức bất khả quy không thể phân biệt được bằng các lựa chọn bậc nhất của $t(x)$.

Một phương án thay thế cho (21) hoạt động được khi $p = 2$ được thảo luận trong bài tập 30. Một thuật toán nhanh hơn để phân tích thành nhân tử theo bậc phân biệt khi $p$ rất lớn đã được tìm ra bởi E. Kaltofen và V. Shoup; thời gian chạy là $O(n^{2.5} + n^{1+\epsilon} \log p)$ phép toán số học theo modulo $p$ đối với các số có kích thước thực tế, và $O\bigl(n^{(5+\omega+\epsilon)/4} \log p\bigr)$ phép toán như vậy khi $n \to \infty$, trong đó $\omega$ là số mũ của phép nhân ma trận "nhanh" trong bài tập 4.6.4–66. [Xem *J. Symbolic Comp.* **20** (1995), 363–397; *Math. Comp.* **67** (1998), sắp xuất bản.]

*Ghi chú lịch sử:* Ý tưởng tìm tất cả các nhân tử bậc nhất của một đa thức không chính phương $f(x)$ theo modulo $p$ bằng cách trước tiên tính $g(x) = \gcd\bigl(x^{p-1} - 1, f(x)\bigr)$ rồi sau đó tính $\gcd\bigl(g(x), (x + s)^{(p-1)/2} \pm 1\bigr)$ với $s$ tùy ý là của A. M. Legendre, *Mémoires Acad. Sci.* Paris (1785), 484–490; động cơ của ông là tìm tất cả các nghiệm nguyên của các phương trình Diophantine có dạng $f(x) = py$, tức là $f(x) \equiv 0 \pmod{p}$. Kỹ thuật tách bậc tổng quát hơn được hiện thực hóa trong Thuật toán D đã được khám phá bởi C. F. Gauss trước năm 1800, nhưng không được công bố [xem *Werke* **2** (1876), 237 của ông], và sau đó bởi Évariste Galois trong bài báo nay đã trở thành kinh điển khai sinh ra lý thuyết các trường hữu hạn [*Bulletin des Sciences Mathématiques, Physiques et Chimiques* **13** (1830), 428–435; được in lại trong *J. de Math. Pures et Appliquées* **11** (1846), 398–407]. Tuy nhiên, công trình này của Gauss và Galois đã đi trước thời đại của nó, và không được hiểu rõ cho đến khi J. A. Serret đưa ra một bản trình bày chi tiết vào ít lâu sau [*Mémoires Acad. Sci.* Paris, series 2, **35** (1866), 617–688; Thuật toán D nằm ở §7]. Các thủ tục đặc biệt để tách $g_d(x)$ thành các nhân tử bất khả quy sau đó đã được nghĩ ra bởi nhiều tác giả khác nhau, nhưng các phương pháp hoàn toàn tổng quát có thể hoạt động hiệu quả cho $p$ lớn dường như vẫn chưa được khám phá cho đến khi sự ra đời của máy tính khiến chúng trở nên đáng mong đợi. Thuật toán ngẫu nhiên hóa đầu tiên như vậy với thời gian chạy được phân tích chặt chẽ đã được công bố bởi E. Berlekamp [*Math. Comp.* **24** (1970), 713–735]; nó đã được tinh chỉnh và đơn giản hóa bởi Robert T. Moenck [*Math. Comp.* **31** (1977), 235–250], M. O. Rabin [*SICOMP* **9** (1980), 273–280], D. G. Cantor và H. J. Zassenhaus [*Math. Comp.* **36** (1981), 587–592]. Paul Camion đã độc lập tìm ra một sự tổng quát hóa cho các lớp đa thức nhiều biến đặc biệt [*Comptes Rendus Acad. Sci.* Paris **A291** (1980), 479–482; *IEEE Trans.* **IT-29** (1983), 378–385].

Số lượng phép toán trung bình cần thiết để phân tích một đa thức ngẫu nhiên theo $\bmod p$ đã được phân tích bởi P. Flajolet, X. Gourdon, và D. Panario, *Lecture Notes in Comp. Sci.* **1099** (1996), 232–243.

### Phân tích thành nhân tử trên tập số nguyên.

Việc tìm sự phân tích đầy đủ thành nhân tử của các đa thức với hệ số nguyên khi chúng ta *không* làm việc theo modulo $p$ có phần khó hơn một chút, nhưng vẫn có sẵn một số phương pháp tương đối hiệu quả cho mục đích này.

Isaac Newton đã đưa ra một phương pháp để tìm các nhân tử bậc nhất và bậc hai của các đa thức với hệ số nguyên trong tác phẩm *Arithmetica Universalis* (1707) của ông. Phương pháp của ông đã được mở rộng bởi một nhà thiên văn học tên là Friedrich von Schubert vào năm 1793,
<!-- [Vol. 2 | Book Page 450 | PDF Page 462] -->

người đã chỉ ra cách tìm tất cả các nhân tử bậc $n$ trong một số hữu hạn bước; xem M. Cantor, *Geschichte der Mathematik* **4** (Leipzig: Teubner, 1908), 136–137. L. Kronecker đã tái khám phá phương pháp của von Schubert một cách độc lập vào khoảng 90 năm sau; nhưng thật không may, phương pháp này rất kém hiệu quả khi $n$ từ năm trở lên. Những kết quả tốt hơn nhiều có thể thu được nhờ sự trợ giúp của các phương pháp phân tích thành nhân tử "$\bmod p$" được trình bày ở trên.

Giả sử rằng chúng ta muốn tìm các nhân tử bất khả quy của một đa thức cho trước

$$u(x) = u_n x^n + u_{n-1} x^{n-1} + \dots + u_0, \qquad u_n \ne 0,$$

trên tập số nguyên. Ở bước đầu tiên, ta có thể chia cho ước chung lớn nhất của các hệ số; điều này để lại cho ta một đa thức *nguyên thủy*. Ta cũng có thể giả sử rằng $u(x)$ là không chính phương, bằng cách chia bỏ cho $\gcd\bigl(u(x), u'(x)\bigr)$ như trong bài tập 34.

Bây giờ nếu $u(x) = v(x)w(x)$, trong đó mỗi đa thức này đều có các hệ số nguyên, thì hiển nhiên ta có $u(x) \equiv v(x)w(x) \pmod{p}$ với mọi số nguyên tố $p$, do đó có một sự phân tích không tầm thường theo modulo $p$ trừ phi $p$ là ước của $\ell(u)$. Vì vậy, một thuật toán hiệu quả để phân tích $u(x)$ theo modulo $p$ có thể được sử dụng nhằm nỗ lực khôi phục lại các cách phân tích khả dĩ của $u(x)$ trên tập số nguyên.

Ví dụ, xét

$$u(x) = x^8 + x^6 - 3x^4 - 3x^3 + 8x^2 + 2x - 5. \tag{22}$$

Chúng ta đã thấy ở trên tại (19) rằng

$$u(x) \equiv (x^4 + 2x^3 + 3x^2 + 4x + 6)(x^3 + 8x^2 + 4x + 12)(x + 3) \pmod{13}; \tag{23}$$

và sự phân tích đầy đủ của $u(x)$ theo modulo 2 cho thấy một nhân tử bậc 6 và một nhân tử khác bậc 2 (xem bài tập 10). Từ (23) ta có thể thấy rằng $u(x)$ không có nhân tử bậc 2 nào, nên nó phải là bất khả quy trên tập số nguyên.

Ví dụ cụ thể này có lẽ là quá đơn giản; kinh nghiệm cho thấy hầu hết các đa thức bất khả quy có thể được nhận diện là bất khả quy bằng cách khảo sát các nhân tử của chúng theo modulo một vài số nguyên tố, nhưng *không* phải lúc nào cũng dễ dàng thiết lập tính bất khả quy như vậy. Ví dụ, có những đa thức có thể được phân tích thành các nhân tử thực sự theo modulo $p$ đối với mọi số nguyên tố $p$, với bậc của các nhân tử hoàn toàn nhất quán, thế nhưng chúng vẫn bất khả quy trên tập số nguyên (xem bài tập 12).

Một họ lớn các đa thức bất khả quy được trưng ra trong bài tập 38, và bài tập 27 chứng minh rằng hầu hết mọi đa thức đều bất khả quy trên tập số nguyên. Nhưng chúng ta thường không cố gắng phân tích một đa thức ngẫu nhiên; có lẽ phải có một lý do nào đó để kỳ vọng vào một nhân tử không tầm thường, bằng không phép tính đã chẳng được thử thực hiện ngay từ đầu. Chúng ta cần một phương pháp nhận diện được các nhân tử khi chúng thực sự có mặt ở đó.

Tổng quát, nếu ta cố gắng tìm các nhân tử của $u(x)$ bằng cách xem xét hành vi của nó theo modulo các số nguyên tố khác nhau, thì các kết quả sẽ không dễ kết hợp lại với nhau. Ví dụ, nếu $u(x)$ thực sự là tích của bốn đa thức bậc hai, ta sẽ gặp rắc rối khi ghép cặp các ảnh của chúng ứng với các môđun nguyên tố khác nhau. Do đó, điều đáng mong đợi là bám sát vào một số nguyên tố duy nhất và xem chúng ta có thể khai thác được bao nhiêu từ nó, một khi chúng ta cảm thấy rằng các nhân tử theo modulo số nguyên tố này đã có đúng bậc.

Một ý tưởng là làm việc theo modulo một số nguyên tố $p$ rất *lớn*, đủ lớn để các hệ số trong bất kỳ sự phân tích thực sự nào $u(x) = v(x)w(x)$ trên tập số nguyên đều phải

<!-- [Vol. 2 | Book Page 451 | PDF Page 463] -->

thực sự nằm giữa $-p/2$ và $p/2$. Khi đó tất cả các nhân tử nguyên khả dĩ đều có thể được đọc ra trực tiếp từ các nhân tử mà ta đã biết cách tính theo $\bmod p$.

Bài tập 20 chỉ ra cách thu được những cận khá tốt cho các hệ số của các nhân tử đa thức. Ví dụ, nếu (22) là khả quy thì nó sẽ có một nhân tử $v(x)$ có bậc $\le 4$, và các hệ số của $v$ sẽ có độ lớn nhiều nhất là $34$ theo kết quả của bài tập đó. Vì vậy tất cả các nhân tử tiềm năng của $u(x)$ sẽ lộ diện khá rõ ràng nếu ta làm việc theo modulo bất kỳ số nguyên tố $p > 68$ nào. Thực vậy, sự phân tích đầy đủ theo modulo 71 là

$$(x + 12)(x + 25)(x^2 - 13x - 7)(x^4 - 24x^3 - 16x^2 + 31x - 12),$$

và ta thấy ngay lập tức rằng không có đa thức nào trong số này có thể là một nhân tử của (22) trên tập số nguyên vì các hệ số tự do không phải là ước của $5$; hơn nữa không có cách nào để thu được một ước của (22) bằng cách nhóm hai trong số các nhân tử này lại, vì không có hệ số tự do khả dĩ nào trong số $12 \times 25$, $12 \times (-7)$, $12 \times (-12)$ là đồng dư với $\pm 1$ hoặc $\pm 5 \pmod{71}$.

Nhân tiện, việc thu được các cận tốt cho các hệ số của các nhân tử đa thức là không hề tầm thường, vì có thể xảy ra rất nhiều sự triệt tiêu khi các đa thức được nhân với nhau. Ví dụ, đa thức trông có vẻ vô hại $x^n - 1$ lại có các nhân tử bất khả quy mà các hệ số của chúng vượt quá $\exp\bigl(n^{1/\lg\lg n}\bigr)$ với vô số giá trị của $n$. [Xem R. C. Vaughan, *Michigan Math. J.* **21** (1974), 289–295.] Sự phân tích thành nhân tử của $x^n - 1$ được thảo luận trong bài tập 32.

Thay vì sử dụng một số nguyên tố lớn $p$, vốn có thể cần phải thực sự khổng lồ nếu $u(x)$ có bậc lớn hoặc các hệ số lớn, ta cũng có thể tận dụng số nguyên tố $p$ nhỏ, miễn là $u(x)$ không chính phương theo $\bmod p$. Bởi vì trong trường hợp này, một phép dựng quan trọng được biết đến với tên gọi Bổ đề Hensel có thể được sử dụng để mở rộng một cách phân tích theo modulo $p$ theo một cách duy nhất thành một cách phân tích theo modulo $p^e$ với số mũ $e$ cao tùy ý (xem bài tập 22). Nếu ta áp dụng Bổ đề Hensel cho (23) với $p = 13$ và $e = 2$, ta thu được sự phân tích duy nhất

$$u(x) \equiv (x - 36)(x^3 - 18x^2 + 82x - 66)(x^4 + 54x^3 - 10x^2 + 69x + 84)$$

(theo modulo 169). Gọi các nhân tử này là $v_1(x)v_3(x)v_4(x)$, ta thấy rằng $v_1(x)$ và $v_3(x)$ không phải là các nhân tử của $u(x)$ trên tập số nguyên, và tích $v_1(x)v_3(x)$ của chúng cũng không phải khi các hệ số đã được rút gọn theo modulo 169 về khoảng $(-\frac{169}{2}, \frac{169}{2})$. Như vậy chúng ta đã vét cạn mọi khả năng, chứng minh một lần nữa rằng $u(x)$ là bất khả quy trên tập số nguyên — lần này chỉ sử dụng sự phân tích của nó theo modulo 13.

Ví dụ mà chúng ta vừa xem xét là không điển hình ở một khía cạnh quan trọng: Chúng ta đã phân tích đa thức *đơn khởi* $u(x)$ trong (22), nên ta có thể giả định rằng tất cả các nhân tử của nó đều là đơn khởi. Chúng ta nên làm gì nếu $u_n > 1$? Trong trường hợp như vậy, hệ số cao nhất của tất cả trừ một nhân tử đa thức có thể biến thiên gần như tùy ý theo modulo $p^e$; chắc chắn chúng ta không muốn thử hết mọi khả năng. Có lẽ độc giả đã nhận thấy vấn đề này rồi. May mắn thay, có một lối thoát đơn giản: Sự phân tích $u(x) = v(x)w(x)$ kéo theo sự phân tích $u_n u(x) = v_1(x)w_1(x)$ trong đó $\ell(v_1) = \ell(w_1) = u_n = \ell(u)$. ("Xin thứ lỗi, bạn có phiền không nếu tôi nhân đa thức của bạn với hệ số cao nhất của nó trước khi tôi phân tích nó thành nhân tử?") Ta có thể tiến hành về cơ bản giống như trên, nhưng sử dụng $p^e > 2B$ trong đó $B$ bây giờ chặn hệ số cực đại

<!-- [Vol. 2 | Book Page 452 | PDF Page 464] -->

cho các nhân tử của $u_n u(x)$ thay vì $u(x)$. Một cách khác để giải quyết bài toán hệ số cao nhất được thảo luận trong bài tập 40.

Kết hợp tất cả những nhận xét này lại với nhau dẫn đến thủ tục sau đây:
- **F1.** Tìm sự phân tích không chính phương duy nhất

$$u(x) \equiv \ell(u)v_1(x) \dots v_r(x) \pmod{p^e},$$

trong đó $p^e$ đủ lớn như đã giải thích ở trên, và trong đó các $v_j(x)$ là đơn khởi. (Việc này sẽ khả thi đối với hầu hết mọi số nguyên tố $p$ trừ một vài số; xem bài tập 23.) Đồng thời đặt $d \leftarrow 1$.
- **F2.** Với mỗi tổ hợp gồm các nhân tử $v(x) = v_{i_1}(x) \dots v_{i_d}(x)$, với $i_1 = 1$ nếu $d = \frac{1}{2}r$, hãy lập đa thức duy nhất $\bar{v}(x) \equiv \ell(u)v(x) \pmod{p^e}$ có các hệ số đều nằm trong nửa khoảng $[-\frac{1}{2}p^e\mathinner{.\,.}\frac{1}{2}p^e)$. Nếu $\bar{v}(x)$ là ước của $\ell(u)u(x)$, hãy xuất ra nhân tử $\operatorname{pp}(\bar{v}(x))$, chia $u(x)$ cho nhân tử này, và loại bỏ các $v_i(x)$ tương ứng khỏi danh sách các nhân tử modulo $p^e$; giảm $r$ đi một lượng bằng số nhân tử đã bị loại bỏ, và kết thúc thuật toán nếu $d > \frac{1}{2}r$.
- **F3.** Tăng $d$ thêm 1, và quay lại bước F2 nếu $d \le \frac{1}{2}r$. $\blacksquare$

Khi kết thúc quá trình này, giá trị hiện tại của $u(x)$ sẽ là nhân tử bất khả quy cuối cùng của đa thức được cho ban đầu. Lưu ý rằng nếu $|u_0| < |u_n|$, thì sẽ tốt hơn nếu thực hiện toàn bộ công việc với đa thức đảo ngược $u_0 x^n + \dots + u_n$, mà các nhân tử của nó là các đa thức đảo ngược của các nhân tử của $u(x)$.

Thủ tục như đã phát biểu đòi hỏi $p^e > 2B$, trong đó $B$ là một cận trên các hệ số của *bất kỳ* ước nào của $u_n u(x)$, nhưng ta có thể sử dụng một giá trị nhỏ hơn nhiều của $B$ nếu ta chỉ đảm bảo nó có hiệu lực đối với các ước có bậc $\le \frac{1}{2}\deg(u)$. Trong trường hợp này, phép kiểm tra tính chia hết ở bước F2 nên được áp dụng cho $w(x) = v_1(x) \dots v_r(x)/v(x)$ thay vì $v(x)$, bất cứ khi nào $\deg(v) > \frac{1}{2}\deg(u)$.

Ta có thể giảm $B$ hơn nữa nếu ta quyết định chỉ đảm bảo rằng $B$ chặn các hệ số của *ít nhất một* ước thực sự của $u(x)$. (Ví dụ, khi ta phân tích một hợp số nguyên $N$ thay vì một đa thức, một số ước có thể rất lớn, nhưng ít nhất một ước sẽ $\le \sqrt{N}$.) Ý tưởng này, của B. Beauzamy, V. Trevisan, và P. S. Wang [*J. Symbolic Comp.* **15** (1993), 393–413], được thảo luận trong bài tập 21. Phép kiểm tra tính chia hết ở bước F2 khi đó phải được áp dụng cho cả $v(x)$ lẫn $w(x)$, nhưng các phép tính lại nhanh hơn bởi vì $p^e$ thường nhỏ hơn rất nhiều.

Thuật toán ở trên chứa một điểm nghẽn cổ chai hiển nhiên: Chúng ta có thể phải kiểm tra tới $2^{r-1} - 1$ nhân tử tiềm năng $v(x)$. Giá trị trung bình của $2^r$ trong một tình huống ngẫu nhiên là vào khoảng $n$, hoặc có lẽ là $n^{1.5}$ (xem bài tập 5), nhưng trong các tình huống không ngẫu nhiên, chúng ta sẽ muốn tăng tốc phần này của chương trình con nhiều nhất có thể. Một cách để nhanh chóng loại bỏ các nhân tử giả là tính hệ số cuối $\bar{v}(0)$ trước, và chỉ tiếp tục nếu hệ số này là ước của $\ell(u)u(0)$; những sự phức tạp được giải thích trong các đoạn văn trước đó không cần phải được xem xét trừ phi điều kiện chia hết này được thỏa mãn, vì một phép thử như vậy vẫn có hiệu lực ngay cả khi $\deg(v) > \frac{1}{2}\deg(u)$.

Một cách quan trọng khác để tăng tốc thủ tục là làm giảm $r$ sao cho nó có xu hướng phản ánh số lượng nhân tử thực sự. Thuật toán phân tích thành nhân tử theo bậc phân biệt ở trên có thể được áp dụng cho một số số nguyên tố nhỏ khác nhau $p_j$, qua đó thu được ứng với

<!-- [Vol. 2 | Book Page 453 | PDF Page 465] -->

mỗi số nguyên tố một tập hợp $D_j$ gồm các bậc khả dĩ của các nhân tử theo modulo $p_j$; xem bài tập 26. Ta có thể biểu diễn $D_j$ như một xâu gồm $n$ bit nhị phân. Bây giờ ta tính phần giao $\bigcap D_j$, cụ thể là phép toán "and" theo từng bit của các xâu này, và ta chỉ thực hiện bước F2 đối với

$$\deg(i_1) + \dots + \deg(i_d) \in \bigcap D_j.$$

Hơn nữa, $p$ được chọn là số nguyên tố $p_j$ nào có giá trị $r$ nhỏ nhất. Kỹ thuật này là của David R. Musser, người mà kinh nghiệm của ông gợi ý nên thử khoảng năm số nguyên tố $p_j$ [xem *JACM* **25** (1978), 271–282]. Tất nhiên chúng ta sẽ dừng lại ngay lập tức nếu $\bigcap D_j$ hiện tại cho thấy rằng $u(x)$ là bất khả quy.

Musser đã đưa ra một cuộc thảo luận đầy đủ về một phương pháp phân tích thành nhân tử tương tự như các bước ở trên, trong *JACM* **22** (1975), 291–308. Các bước F1–F3 kết hợp một cải tiến được đề xuất vào năm 1978 bởi G. E. Collins, cụ thể là tìm kiếm các ước thử bằng cách lấy các tổ hợp chập $d$ nhân tử mỗi lần thay vì các tổ hợp có tổng bậc bằng $d$. Cải tiến này rất quan trọng do hành vi thống kê của các nhân tử theo modulo $p$ của những đa thức vốn bất khả quy trên trường số hữu tỉ (xem bài tập 37).

A. K. Lenstra, H. W. Lenstra, Jr., và L. Lovász đã giới thiệu "thuật toán LLL" nổi tiếng của họ nhằm thu được các cận trong trường hợp xấu nhất một cách chặt chẽ cho khối lượng tính toán cần thiết để phân tích một đa thức trên tập số nguyên [*Math. Annalen* **261** (1982), 515–534]. Phương pháp của họ không đòi hỏi các số ngẫu nhiên, và thời gian chạy của nó đối với $u(x)$ bậc $n$ là $O\bigl(n^{12} + n^9(\log\|u\|)^3\bigr)$ phép toán bit, trong đó $\|u\|$ được định nghĩa ở bài tập 20. Ước lượng này bao gồm cả thời gian tìm kiếm một số nguyên tố $p$ phù hợp và tìm tất cả các nhân tử theo modulo $p$ bằng Thuật toán B. Tất nhiên, các phương pháp heuristic có sử dụng ngẫu nhiên hóa chạy nhanh hơn thấy rõ trong thực tế.

### Ước chung lớn nhất.

Các kỹ thuật tương tự có thể được sử dụng để tính ước chung lớn nhất của các đa thức: Nếu $\gcd\bigl(u(x), v(x)\bigr) = d(x)$ trên tập số nguyên, và nếu $\gcd\bigl(u(x), v(x)\bigr) = q(x) \pmod{p}$ trong đó $q(x)$ là đơn khởi, thì $d(x)$ là một ước chung của $u(x)$ và $v(x)$ theo modulo $p$; do đó

$$d(x) \text{ là ước của } q(x) \pmod{p}. \tag{24}$$

Nếu $p$ không đồng thời là ước của các hệ số cao nhất của cả $u$ và $v$, thì nó không phải là ước của hệ số cao nhất của $d$; trong trường hợp như vậy $\deg(d) \le \deg(q)$. Khi $q(x) = 1$ đối với một số nguyên tố $p$ như thế, ta buộc phải có $\deg(d) = 0$, và $d(x) = \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$. Điều này biện minh cho nhận xét được đưa ra trong Mục 4.6.1 rằng phép tính đơn giản $\gcd\bigl(u(x), v(x)\bigr)$ theo modulo 13 trong 4.6.1–(6) là đủ để chứng minh rằng $u(x)$ và $v(x)$ nguyên tố cùng nhau trên tập số nguyên; các phép tính tương đối nặng nhọc của Thuật toán 4.6.1E hoặc Thuật toán 4.6.1C là không cần thiết. Vì hai đa thức nguyên thủy ngẫu nhiên hầu như luôn nguyên tố cùng nhau trên tập số nguyên, và vì chúng nguyên tố cùng nhau theo modulo $p$ với xác suất $1 - 1/p$ theo bài tập 4.6.1–5, nên việc thực hiện các phép tính theo modulo $p$ thường là một ý tưởng hay.

Như đã nhận xét trước đó, chúng ta cũng cần những phương pháp tốt cho các đa thức không ngẫu nhiên nảy sinh trong thực tế. Do đó chúng ta muốn mài sắc các kỹ thuật của mình và khám phá cách tìm $\gcd\bigl(u(x), v(x)\bigr)$ trong trường hợp tổng quát, trên tập số nguyên, hoàn toàn dựa trên thông tin mà ta thu được khi làm việc theo modulo các số nguyên tố $p$. Ta có thể giả sử rằng $u(x)$ và $v(x)$ là nguyên thủy.

<!-- [Vol. 2 | Book Page 454 | PDF Page 466] -->

Thay vì tính $\gcd\bigl(u(x), v(x)\bigr)$ trực tiếp, sẽ thuận tiện hơn nếu ta tìm kiếm đa thức

$$\bar{d}(x) = c \cdot \gcd\bigl(u(x), v(x)\bigr), \tag{25}$$

trong đó hằng số $c$ được chọn sao cho

$$\ell(\bar{d}) = \gcd\bigl(\ell(u), \ell(v)\bigr). \tag{26}$$

Điều kiện này sẽ luôn nghiệm đúng với $c$ phù hợp, vì hệ số cao nhất của bất kỳ ước chung nào của $u(x)$ và $v(x)$ đều phải là một ước của $\gcd\bigl(\ell(u), \ell(v)\bigr)$. Một khi $\bar{d}(x)$ thỏa mãn các điều kiện này đã được tìm thấy, ta có thể dễ dàng tính được $\operatorname{pp}(\bar{d}(x))$, chính là ước chung lớn nhất thực sự của $u(x)$ và $v(x)$. Điều kiện (26) rất thuận tiện vì nó tránh được sự bất định của các bội khả nghịch của $\gcd$; chúng ta đã sử dụng về cơ bản cùng một ý tưởng này để kiểm soát các hệ số cao nhất trong chương trình con phân tích thành nhân tử của mình.

Nếu $p$ là một số nguyên tố đủ lớn, dựa trên các cận cho hệ số ở bài tập 20 được áp dụng cho $\ell(\bar{d})u(x)$ hoặc $\ell(\bar{d})v(x)$, chúng ta hãy tính đa thức duy nhất $\bar{q}(x) \equiv \ell(\bar{d})q(x) \pmod{p}$ có tất cả các hệ số nằm trong $[-\frac{1}{2}p\mathinner{.\,.}\frac{1}{2}p)$. Khi $\operatorname{pp}(\bar{q}(x))$ là ước của cả $u(x)$ lẫn $v(x)$, nó phải bằng $\gcd\bigl(u(x), v(x)\bigr)$ do (24). Mặt khác, nếu nó không chia hết cả $u(x)$ và $v(x)$, ta phải có $\deg(q) > \deg(d)$. Một khảo sát về Thuật toán 4.6.1E cho thấy điều này sẽ chỉ xảy ra nếu $p$ là ước của hệ số cao nhất của một trong các phần dư khác không được tính bởi thuật toán đó với số học nguyên chính xác; bằng không, thuật toán Euclid theo modulo $p$ sẽ làm việc với chính xác cùng một dãy các đa thức như Thuật toán 4.6.1E, sai khác các bội hằng khác không (theo modulo $p$). Vì vậy chỉ có một số lượng nhỏ các số nguyên tố "không may mắn" mới có thể khiến chúng ta bỏ lỡ $\gcd$, và chúng ta sẽ sớm tìm thấy một số nguyên tố may mắn nếu cứ tiếp tục thử.

Nếu cận trên các hệ số lớn đến mức các số nguyên tố chính xác đơn $p$ là không đủ, ta có thể tính $\bar{d}(x)$ theo modulo một vài số nguyên tố $p$ cho đến khi nó được xác định thông qua thuật toán phần dư Trung Hoa của Mục 4.3.2. Cách tiếp cận này, vốn là của W. S. Brown và G. E. Collins, đã được Brown mô tả chi tiết trong *JACM* **18** (1971), 478–504. Một cách khác, như được đề xuất bởi J. Moses và D. Y. Y. Yun [*Proc. ACM Conf.* **28** (1973), 159–166], ta có thể sử dụng phương pháp của Hensel để xác định $\bar{d}(x)$ theo modulo $p^e$ với $e$ đủ lớn. Phép dựng của Hensel tỏ ra ưu việt hơn về mặt tính toán so với cách tiếp cận phần dư Trung Hoa; nhưng nó chỉ có hiệu lực trực tiếp khi

$$d(x) \perp u(x)/d(x) \qquad \text{hoặc} \qquad d(x) \perp v(x)/d(x), \tag{27}$$

bởi vì ý tưởng là áp dụng các kỹ thuật của bài tập 22 cho một trong các phân tích $\ell(\bar{d})u(x) \equiv \bar{q}(x)u_1(x)$ hoặc $\ell(\bar{d})v(x) \equiv \bar{q}(x)v_1(x) \pmod{p}$. Các bài tập 34 và 35 chỉ ra rằng ta có thể sắp xếp mọi thứ sao cho (27) luôn nghiệm đúng bất cứ khi nào cần thiết. (Ký hiệu

$$u(x) \perp v(x) \tag{28}$$

được dùng trong (27) có nghĩa là $u(x)$ và $v(x)$ nguyên tố cùng nhau, tương tự như ký hiệu được dùng cho các số nguyên nguyên tố cùng nhau.)
<!-- [Vol. 2 | Book Page 455 | PDF Page 467] -->

Các thuật toán $\gcd$ được phác thảo ở đây nhanh hơn đáng kể so với các thuật toán của Mục 4.6.1, ngoại trừ khi dãy phần dư đa thức là rất ngắn. Có lẽ thủ tục tổng quát tốt nhất sẽ là bắt đầu với việc tính $\gcd\bigl(u(x), v(x)\bigr)$ theo modulo một số nguyên tố $p$ khá nhỏ, không phải là ước chung của cả $\ell(u)$ và $\ell(v)$. Nếu kết quả $q(x)$ bằng $1$, ta đã hoàn tất; nếu nó có bậc cao, ta sử dụng Thuật toán 4.6.1C; ngược lại ta sử dụng một trong các phương pháp ở trên, trước tiên tính một cận cho các hệ số của $\bar{d}(x)$ dựa trên các hệ số của $u(x)$ và $v(x)$, cũng như dựa trên bậc (nhỏ) của $q(x)$. Giống như trong bài toán phân tích thành nhân tử, ta nên áp dụng thủ tục này cho các đa thức đảo ngược của $u(x), v(x)$ rồi đảo ngược lại kết quả, nếu các hệ số cuối đơn giản hơn các hệ số đầu.

### Đa thức nhiều biến.

Các kỹ thuật tương tự dẫn đến những thuật toán hữu ích cho việc phân tích thành nhân tử hoặc tính $\gcd$ trên các đa thức nhiều biến với hệ số nguyên. Rất thuận tiện khi xử lý đa thức $u(x_1, \dots, x_t)$ bằng cách làm việc theo modulo các đa thức bất khả quy $x_2 - a_2, \dots, x_t - a_t$, vốn đóng vai trò của $p$ trong cuộc thảo luận ở trên. Vì $v(x) \bmod (x - a) = v(a)$, nên giá trị của

$$u(x_1, \dots, x_t) \bmod \{x_2 - a_2, \dots, x_t - a_t\}$$

là đa thức một biến $u(x_1, a_2, \dots, a_t)$. Khi các số nguyên $a_2, \dots, a_t$ được chọn sao cho $u(x_1, a_2, \dots, a_t)$ có cùng bậc theo $x_1$ như đa thức ban đầu $u(x_1, x_2, \dots, x_t)$, một sự tổng quát hóa thích hợp của phép dựng Hensel sẽ "nâng" các phân tích không chính phương của đa thức một biến này lên thành các phân tích theo modulo $\{(x_2 - a_2)^{n_2}, \dots, (x_t - a_t)^{n_t}\}$, trong đó $n_j$ là bậc của $x_j$ trong $u$; cùng lúc đó ta cũng có thể làm việc theo modulo một số nguyên tố nguyên $p$ thích hợp. Càng nhiều giá trị $a_j$ bằng không càng tốt, để tính thưa (*sparseness*) của các kết quả trung gian được duy trì. Để biết chi tiết, xem P. S. Wang, *Math. Comp.* **32** (1978), 1215–1231, bên cạnh các bài báo của Musser và của Moses cùng Yun đã trích dẫn trước đó.

Kinh nghiệm tính toán đáng kể đã và đang được tích lũy kể từ những ngày mà các bài báo tiên phong trích dẫn ở trên được viết ra. Xem R. E. Zippel, *Efficient Polynomial Computations* (Boston: Kluwer, 1993) để có một khảo sát gần đây hơn. Hơn thế nữa, ngày nay người ta đã có thể phân tích các đa thức được cho một cách ẩn thông qua một thủ tục tính toán kiểu "hộp đen", ngay cả khi cả đa thức đầu vào lẫn đa thức đầu ra sẽ lấp đầy cả vũ trụ nếu chúng được viết ra một cách tường minh [xem E. Kaltofen và B. M. Trager, *J. Symbolic Comp.* **9** (1990), 301–320; Y. N. Lakshman và B. David Saunders, *SICOMP* **24** (1995), 387–397].

> *Các thuật toán tốt nhất về mặt tiệm cận lại thường xuyên hóa ra*
> *là tệ nhất trên tất cả các bài toán mà chúng được đem ra sử dụng.*
> — D. G. CANTOR và H. ZASSENHAUS (1981)

### BÀI TẬP

- ► **1.** $[M24]$ Giả sử $p$ là số nguyên tố, và gọi $u(x)$ là một đa thức ngẫu nhiên bậc $n$, với giả thiết rằng mỗi đa thức trong số $p^n$ đa thức đơn khởi đều có khả năng xảy ra như nhau. Hãy chứng minh rằng nếu $n \ge 2$, xác suất để $u(x)$ có một nhân tử bậc nhất theo $\bmod p$ nằm trong đoạn từ $(1 + p^{-1})/2$ đến $(2 + p^{-2})/3$ (bao gồm cả hai đầu mút). Hãy đưa ra một công thức đóng cho xác suất này khi $n \ge p$. Số lượng trung bình các nhân tử bậc nhất là bao nhiêu?

<!-- [Vol. 2 | Book Page 456 | PDF Page 468] -->

- ► **2.** $[M25]$ (a) Hãy chỉ ra rằng bất kỳ đa thức đơn khởi $u(x)$ nào, trên một miền nhân tử hóa duy nhất, đều có thể được biểu diễn một cách duy nhất dưới dạng

$$u(x) = v(x)^2 w(x),$$

trong đó $w(x)$ là không chính phương (không có nhân tử bậc dương nào có dạng $d(x)^2$) và cả $v(x)$ lẫn $w(x)$ đều là đơn khởi. (b) (E. R. Berlekamp.) Có bao nhiêu đa thức đơn khởi bậc $n$ là không chính phương theo modulo $p$, khi $p$ là số nguyên tố?
- **3.** $[M25]$ (*Định lý phần dư Trung Hoa cho đa thức.*) Giả sử $u_1(x), \dots, u_r(x)$ là các đa thức trên một trường $S$, với $u_j(x) \perp u_k(x)$ với mọi $j \ne k$. Với các đa thức cho trước bất kỳ $w_1(x), \dots, w_r(x)$ trên $S$, hãy chứng minh rằng có một đa thức duy nhất $v(x)$ trên $S$ sao cho $\deg(v) < \deg(u_1) + \dots + \deg(u_r)$ và $v(x) \equiv w_j(x) \pmod{u_j(x)}$ với $1 \le j \le r$. Kết quả này có còn đúng không khi $S$ là tập hợp tất cả các số nguyên?
- **4.** $[HM28]$ Gọi $a_{np}$ là số lượng các đa thức bất khả quy đơn khởi bậc $n$, theo modulo một số nguyên tố $p$. Hãy tìm một công thức cho hàm sinh $G_p(z) = \sum_n a_{np} z^n$. [*Gợi ý:* Hãy chứng minh đồng nhất thức sau đây liên hệ giữa các chuỗi lũy thừa: $f(z) = \sum_{j \ge 1} g(z^j)/j^t$ khi và chỉ khi $g(z) = \sum_{n \ge 1} \mu(n) f(z^n)/n^t$.] Giá trị của $\lim_{p \to \infty} a_{np}/p^n$ là bao nhiêu?
- **5.** $[HM30]$ Gọi $A_{np}$ là số lượng trung bình các nhân tử bất khả quy của một đa thức bậc $n$ được chọn ngẫu nhiên, theo modulo một số nguyên tố $p$. Hãy chứng minh rằng $\lim_{p \to \infty} A_{np} = H_n$. Giá trị trung bình giới hạn của $2^r$ là bao nhiêu, khi $r$ là số lượng các nhân tử bất khả quy?
- **6.** $[M21]$ (J. L. Lagrange, 1771.) Chứng minh phương trình đồng dư (9). [*Gợi ý:* Hãy phân tích $x^p - x$ thành nhân tử trong trường gồm $p$ phần tử.]
- **7.** $[M22]$ Chứng minh công thức (14).
- **8.** $[HM20]$ Làm thế nào chúng ta có thể chắc chắn rằng các vectơ được xuất ra bởi Thuật toán N là độc lập tuyến tính?
- **9.** $[20]$ Hãy giải thích cách xây dựng một bảng các phần tử nghịch đảo theo $\bmod 101$ một cách đơn giản, biết rằng 2 là một căn nguyên thủy của 101.
- ► **10.** $[21]$ Hãy tìm sự phân tích đầy đủ thành nhân tử của đa thức $u(x)$ trong (22), theo modulo 2, bằng cách sử dụng thủ tục của Berlekamp.
- **11.** $[22]$ Hãy tìm sự phân tích đầy đủ thành nhân tử của đa thức $u(x)$ trong (22), theo modulo 5.
- ► **12.** $[M22]$ Sử dụng thuật toán của Berlekamp để xác định số lượng nhân tử của $u(x) = x^4 + 1$, theo modulo $p$, đối với mọi số nguyên tố $p$. [*Gợi ý:* Hãy xét riêng các trường hợp $p = 2$, $p = 8k + 1$, $p = 8k + 3$, $p = 8k + 5$, $p = 8k + 7$; ma trận $Q$ là gì? Bạn không cần tìm ra các nhân tử; chỉ cần xác định xem có bao nhiêu nhân tử.]
- **13.** $[M25]$ Tiếp tục bài tập trước, hãy đưa ra một công thức tường minh cho các nhân tử của $x^4 + 1$, theo modulo $p$, với mọi số nguyên tố lẻ $p$, theo các đại lượng $\sqrt{-1}$, $\sqrt{2}$, $\sqrt{-2}$ khi các căn bậc hai như vậy tồn tại theo modulo $p$.
- **14.** $[M25]$ (H. Zassenhaus.) Giả sử $v(x)$ là một nghiệm của (8), và đặt $w(x) = \prod(x - s)$ trong đó tích chạy trên tất cả các giá trị $0 \le s < p$ sao cho $\gcd\bigl(u(x), v(x) - s\bigr) \ne 1$. Hãy giải thích cách tính $w(x)$, khi biết $u(x)$ và $v(x)$. [*Gợi ý:* Công thức (14) hàm ý rằng $w(x)$ là đa thức có bậc nhỏ nhất sao cho $u(x)$ là ước của $w(v(x))$.]
- ► **15.** $[M27]$ (*Căn bậc hai theo modulo một số nguyên tố.*) Hãy thiết kế một thuật toán để tính căn bậc hai của một số nguyên cho trước $u$ theo modulo một số nguyên tố cho trước $p$, tức là tìm một số nguyên $v$ sao cho $v^2 \equiv u \pmod{p}$ bất cứ khi nào một số $v$ như vậy tồn tại. Thuật toán của bạn phải hiệu quả ngay cả đối với các số nguyên tố $p$ rất lớn. (Với $p \ne 2$, một lời giải cho bài toán này sẽ dẫn đến một thủ tục giải bất kỳ phương trình bậc hai cho trước nào theo modulo $p$, bằng cách sử dụng công thức nghiệm bậc hai theo cách

<!-- [Vol. 2 | Book Page 457 | PDF Page 469] -->

thông thường.) *Gợi ý:* Hãy xem điều gì sẽ xảy ra khi các phương pháp phân tích thành nhân tử của mục này được áp dụng cho đa thức $x^2 - u$.
- **16.** $[M30]$ (*Các trường hữu hạn.*) Mục đích của bài tập này là chứng minh các tính chất cơ bản của các trường được giới thiệu bởi É. Galois vào năm 1830.
  - **a)** Biết rằng $f(x)$ là một đa thức bất khả quy theo modulo một số nguyên tố $p$, có bậc $n$, hãy chứng minh rằng $p^n$ đa thức có bậc nhỏ hơn $n$ tạo thành một trường dưới các phép toán số học theo modulo $f(x)$ và $p$. (*Lưu ý:* Sự tồn tại của các đa thức bất khả quy ở mỗi bậc được chứng minh trong bài tập 4; do đó các trường có $p^n$ phần tử tồn tại với mọi số nguyên tố $p$ và mọi $n \ge 1$.)
  - **b)** Hãy chỉ ra rằng bất kỳ trường nào có $p^n$ phần tử cũng đều có một phần tử "căn nguyên thủy" $\xi$ sao cho các phần tử của trường là $\{0, 1, \xi, \xi^2, \dots, \xi^{p^n-2}\}$. [*Gợi ý:* Bài tập 3.2.1.2–16 cung cấp một phép chứng minh trong trường hợp đặc biệt $n = 1$.]
  - **c)** Nếu $f(x)$ là một đa thức bất khả quy theo modulo $p$, có bậc $n$, hãy chứng minh rằng $x^{p^m} - x$ chia hết cho $f(x)$ khi và chỉ khi $m$ là một bội của $n$. (Từ đó suy ra rằng ta có thể kiểm tra tính bất khả quy khá nhanh: Một đa thức bậc $n$ cho trước $f(x)$ là bất khả quy theo modulo $p$ khi và chỉ khi $x^{p^n} - x$ chia hết cho $f(x)$ và $x^{p^{n/q}} - x \perp f(x)$ với mọi ước nguyên tố $q$ của $n$.)
- **17.** $[M23]$ Giả sử $F$ là một trường có $13^2$ phần tử. Có bao nhiêu phần tử của $F$ có cấp $f$, ứng với mỗi số nguyên $f$ thỏa mãn $1 \le f < 13^2$? (*Cấp* của một phần tử $a$ là số nguyên dương nhỏ nhất $m$ sao cho $a^m = 1$.)
- ► **18.** $[M25]$ Giả sử $u(x) = u_n x^n + \dots + u_0$, $u_n \ne 0$, là một đa thức nguyên thủy có các hệ số nguyên, và gọi $v(x)$ là đa thức đơn khởi được định nghĩa bởi

$$v(x) = u_n^{n-1} \cdot u(x/u_n) = x^n + u_{n-1} x^{n-1} + u_{n-2} u_n x^{n-2} + \dots + u_0 u_n^{n-1}.$$

(a) Biết rằng $v(x)$ có sự phân tích đầy đủ thành nhân tử $p_1(x) \dots p_r(x)$ trên tập số nguyên, trong đó mỗi $p_j(x)$ là đơn khởi, hỏi sự phân tích đầy đủ thành nhân tử của $u(x)$ trên tập số nguyên là gì? (b) Nếu $w(x) = x^m + w_{m-1} x^{m-1} + \dots + w_0$ là một nhân tử của $v(x)$, hãy chứng minh rằng $w_k$ là một bội của $u_n^{m-1-k}$ với $0 \le k < m$.
- **19.** $[M20]$ (*Tiêu chuẩn Eisenstein.*) Lớp các đa thức bất khả quy trên tập số nguyên có lẽ được biết đến nhiều nhất đã được giới thiệu bởi T. Schönemann trong *Crelle* **32** (1846), 100, sau đó được phổ biến rộng rãi bởi G. Eisenstein trong *Crelle* **39** (1850), 166–169: Giả sử $p$ là số nguyên tố và đa thức $u(x) = u_n x^n + \dots + u_0$ có các tính chất sau: (i) $u_n$ không chia hết cho $p$; (ii) $u_{n-1}, \dots, u_0$ chia hết cho $p$; (iii) $u_0$ không chia hết cho $p^2$. Hãy chứng minh rằng $u(x)$ bất khả quy trên tập số nguyên.
- **20.** $[HM33]$ Nếu $u(x) = u_n x^n + \dots + u_0$ là một đa thức bất kỳ trên trường số phức, đặt $\|u\| = \bigl(|u_n|^2 + \dots + |u_0|^2\bigr)^{1/2}$.
  - **a)** Đặt $u(x) = (x - \alpha)u(x)$ và $v(x) = (\bar{\alpha}x - 1)u(x)$, trong đó $\alpha$ là một số phức bất kỳ và $\bar{\alpha}$ là số phức liên hợp của nó. Chứng minh rằng $\|u\| = \|v\|$.
  - **b)** Giả sử $u_n(x - \alpha_1) \dots (x - \alpha_n)$ là sự phân tích đầy đủ thành nhân tử của $u(x)$ trên trường số phức, và viết $M(u) = |u_n| \prod_{j=1}^n \max(1, |\alpha_j|)$. Chứng minh rằng $M(u) \le \|u\|$.
  - **c)** Hãy chỉ ra rằng $|u_j| \le \binom{n-1}{j} M(u) + \binom{n-1}{j-1} |u_n|$, với $0 \le j \le n$.
  - **d)** Kết hợp các kết quả này để chứng minh rằng nếu $u(x) = v(x)w(x)$ và $v(x) = v_m x^m + \dots + v_0$, trong đó $u$, $v$, $w$ đều có các hệ số nguyên, thì các hệ số của $v$ bị chặn bởi

$$|v_j| \le \binom{m-1}{j} \|u\| + \binom{m-1}{j-1} |u_n|.$$

<!-- [Vol. 2 | Book Page 458 | PDF Page 470] -->

- **21.** $[HM32]$ Tiếp tục bài tập 20, chúng ta sẽ suy ra các cận hữu ích cho các hệ số của các nhân tử đa thức *nhiều biến* trên tập số nguyên. Để thuận tiện, ta sẽ dùng các chữ cái in đậm để đại diện cho các dãy gồm $t$ số nguyên; như vậy, thay vì viết

$$u(x_1, \dots, x_t) = \sum_{j_1, \dots, j_t} u_{j_1 \dots j_t} x_1^{j_1} \dots x_t^{j_t}$$

ta sẽ chỉ viết đơn giản là $u(\mathbf{x}) = \sum_{\mathbf{j}} u_{\mathbf{j}} \mathbf{x}^{\mathbf{j}}$. Hãy lưu ý quy ước cho $\mathbf{x}^{\mathbf{j}}$; ta cũng viết $\mathbf{j}! = j_1! \dots j_t!$ và $\Sigma\mathbf{j} = j_1 + \dots + j_t$.
  - **a)** Chứng minh đồng nhất thức

$$\begin{aligned}
\sum_{\mathbf{j}, \mathbf{k}} \frac{1}{\mathbf{j}!\,\mathbf{k}!} \sum_{\mathbf{p}, \mathbf{q} \ge \mathbf{0}} [\mathbf{p} - \mathbf{j} = \mathbf{q} - \mathbf{k}]\, a_{\mathbf{p}} b_{\mathbf{q}} \frac{\mathbf{p}!\,\mathbf{q}!}{(\mathbf{p} - \mathbf{j})!} \sum_{\mathbf{r}, \mathbf{s} \ge \mathbf{0}} [\mathbf{r} - \mathbf{j} = \mathbf{s} - \mathbf{k}]\, c_{\mathbf{r}} d_{\mathbf{s}} \frac{\mathbf{r}!\,\mathbf{s}!}{(\mathbf{r} - \mathbf{j})!} \\
= \sum_{\mathbf{i} \ge \mathbf{0}} \mathbf{i}! \sum_{\mathbf{p}, \mathbf{s} \ge \mathbf{0}} [\mathbf{p} + \mathbf{s} = \mathbf{i}]\, a_{\mathbf{p}} d_{\mathbf{s}} \sum_{\mathbf{q}, \mathbf{r} \ge \mathbf{0}} [\mathbf{q} + \mathbf{r} = \mathbf{i}]\, b_{\mathbf{q}} c_{\mathbf{r}}\,.
\end{aligned}$$

  - **b)** Đa thức $u(\mathbf{x}) = \sum_{\mathbf{j}} u_{\mathbf{j}} \mathbf{x}^{\mathbf{j}}$ được gọi là *thuần nhất* bậc $n$ nếu mỗi số hạng đều có tổng bậc bằng $n$; tức là, $\Sigma\mathbf{j} = n$ bất cứ khi nào $v_{\mathbf{j}} \ne 0$. Xét tổng có trọng số của các hệ số $B(u) = \sum_{\mathbf{j}} \mathbf{j}!\,|u_{\mathbf{j}}|^2$. Hãy sử dụng phần (a) để chỉ ra rằng $B(u) \ge B(v)B(w)$ bất cứ khi nào $u(\mathbf{x}) = v(\mathbf{x})w(\mathbf{x})$ là thuần nhất.
  - **c)** *Chuẩn Bombieri* $[u]$ của một đa thức $u(\mathbf{x})$ được định nghĩa là $\sqrt{B(u)/n!}$ khi $u$ là đa thức thuần nhất bậc $n$. Nó cũng được định nghĩa cho các đa thức không thuần nhất, bằng cách thêm vào một biến mới $x_{t+1}$ và nhân mỗi số hạng với một lũy thừa của $x_{t+1}$ sao cho $u$ trở thành thuần nhất mà không làm tăng bậc cực đại của nó. Ví dụ, xét $u(x) = 4x^3 + x - 2$; đa thức thuần nhất tương ứng là $4x^3 + xy^2 - 2y^3$, và ta có $[u]^2 = (3!\,0!\,4^2 + 1!\,2!\,1^2 + 0!\,3!\,2^2)/3! = 16 + \frac{1}{3} + 4$. Nếu $u(x, y, z) = 3xy^3 - z^2$ thì tương tự ta có $[u]^2 = (1!\,3!\,0!\,0!\,3^2 + 0!\,0!\,2!\,2!\,1^1)/4! = \frac{9}{4} + \frac{1}{6}$. Phần (b) cho chúng ta biết điều gì về mối liên hệ giữa $[u]$, $[v]$, và $[w]$, khi $u(\mathbf{x}) = v(\mathbf{x})w(\mathbf{x})$?
  - **d)** Chứng minh rằng nếu $u(x)$ là một đa thức khả quy bậc $n$ theo một biến, thì nó có một nhân tử mà các hệ số của nó có giá trị tuyệt đối nhiều nhất là $n!^{1/4}[u]^{1/2}/(n/4)!$. Kết quả tương ứng cho các đa thức thuần nhất theo $t$ biến là gì?
  - **e)** Hãy tính $[u]$ cả một cách tường minh lẫn tiệm cận khi $u(x) = (x^2 - 1)^n$.
  - **f)** Chứng minh rằng $[u][v] \ge [uv]$.
  - **g)** Hãy chỉ ra rằng $2^{-n/2} M(u) \le [u] \le 2^{n/2} M(u)$, khi $u(x)$ là một đa thức bậc $n$ và $M(u)$ là đại lượng được định nghĩa trong bài tập 20. (Do đó cận ở phần (d) xấp xỉ bằng căn bậc hai của cận mà chúng ta đã thu được trong bài tập đó.)
- ► **22.** $[M24]$ (*Bổ đề Hensel.*) Giả sử $u(x)$, $v_e(x)$, $w_e(x)$, $a(x)$, $b(x)$ là các đa thức với hệ số nguyên, thỏa mãn các hệ thức

$$u(x) \equiv v_e(x) w_e(x) \pmod{p^e}, \qquad a(x) v_e(x) + b(x) w_e(x) \equiv 1 \pmod{p},$$

trong đó $p$ là số nguyên tố, $e \ge 1$, $v_e(x)$ là đơn khởi, $\deg(a) < \deg(w_e)$, $\deg(b) < \deg(v_e)$, và $\deg(u) = \deg(v_e) + \deg(w_e)$. Hãy chỉ ra cách tính các đa thức $v_{e+1}(x) \equiv v_e(x)$ và $w_{e+1}(x) \equiv w_e(x) \pmod{p^e}$, thỏa mãn cùng các điều kiện đó với $e$ được tăng thêm 1. Hơn nữa, hãy chứng minh rằng $v_{e+1}(x)$ và $w_{e+1}(x)$ là duy nhất, theo modulo $p^{e+1}$.

Hãy sử dụng phương pháp của bạn với $p = 2$ để chứng minh rằng (22) là bất khả quy trên tập số nguyên, bắt đầu với sự phân tích của nó theo modulo 2 đã tìm được trong bài tập 10. (Lưu ý rằng thuật toán Euclid mở rộng, bài tập 4.6.1–3, sẽ giúp khởi động quá trình ứng với $e = 1$.)

<!-- [Vol. 2 | Book Page 459 | PDF Page 471] -->

- **23.** $[HM23]$ Giả sử $u(x)$ là một đa thức không chính phương có các hệ số nguyên. Chứng minh rằng chỉ có hữu hạn số nguyên tố $p$ sao cho $u(x)$ không phải là không chính phương theo modulo $p$.
- **24.** $[M20]$ Nội dung chính của mục chỉ nói về việc phân tích thành nhân tử trên tập số nguyên, chứ không phải trên trường các số hữu tỉ. Hãy giải thích cách tìm sự phân tích đầy đủ thành nhân tử của một đa thức có các hệ số hữu tỉ, trên trường các số hữu tỉ.
- **25.** $[M25]$ Sự phân tích đầy đủ thành nhân tử của $x^5 + x^4 + x^2 + x + 2$ trên trường các số hữu tỉ là gì?
- **26.** $[20]$ Giả sử $d_1, \dots, d_r$ là bậc của các nhân tử bất khả quy của $u(x)$ theo modulo $p$, được tính đủ theo số bội, sao cho $d_1 + \dots + d_r = n = \deg(u)$. Hãy giải thích cách tính tập hợp $\{\deg(v) \mid u(x) \equiv v(x)w(x) \pmod{p} \text{ với } v(x), w(x) \text{ nào đó}\}$ bằng cách thực hiện $O(r)$ phép toán trên các xâu bit nhị phân có độ dài $n$.
- **27.** $[HM30]$ Chứng minh rằng một đa thức nguyên thủy ngẫu nhiên trên tập số nguyên "hầu như luôn luôn" bất khả quy, theo một nghĩa thích hợp nào đó.
- **28.** $[M25]$ Thủ tục phân tích thành nhân tử theo bậc phân biệt là "may mắn" khi có nhiều nhất một đa thức bất khả quy ở mỗi bậc $d$; khi đó $g_d(x)$ không bao giờ cần phải được tách nhỏ thêm thành các nhân tử. Xác suất xảy ra một tình huống may mắn như vậy là bao nhiêu, khi phân tích một đa thức ngẫu nhiên bậc $n$, theo modulo $p$, với $n$ cố định khi $p \to \infty$?
- **29.** $[M22]$ Giả sử $g(x)$ là tích của hai hay nhiều đa thức bất khả quy phân biệt có bậc $d$, theo modulo một số nguyên tố lẻ $p$. Chứng minh rằng $\gcd\bigl(g(x), t(x)^{(p^d-1)/2} - 1\bigr)$ sẽ là một nhân tử thực sự của $g(x)$ với xác suất $\ge 1/2 - 1/(2p^d)$, đối với bất kỳ $g(x)$ cố định nào, khi $t(x)$ được chọn ngẫu nhiên từ $p^{2d}$ đa thức có bậc $< 2d$ theo modulo $p$.
- **30.** $[M25]$ Chứng minh rằng nếu $q(x)$ là một đa thức bất khả quy bậc $d$, theo modulo $p$, và nếu $t(x)$ là một đa thức bất kỳ, thì giá trị của $\bigl(t(x) + t(x)^p + t(x)^{p^2} + \dots + t(x)^{p^{d-1}}\bigr) \bmod q(x)$ là một số nguyên (tức là một đa thức có bậc $\le 0$). Hãy sử dụng sự kiện này để thiết kế một thuật toán ngẫu nhiên hóa nhằm phân tích một tích $g_d(x)$ gồm các đa thức bất khả quy bậc $d$, tương tự như (21), cho trường hợp $p = 2$.
- **31.** $[HM30]$ Giả sử $p$ là một số nguyên tố lẻ và $d \ge 1$. Hãy chỉ ra rằng tồn tại một số $n(p, d)$ có hai tính chất sau: (i) Với mọi số nguyên $t$, có đúng $n(p, d)$ đa thức bất khả quy $q(x)$ bậc $d$, theo modulo $p$, thỏa mãn $(x + t)^{(p^d-1)/2} \bmod q(x) = 1$. (ii) Với mọi số nguyên $0 \le t_1 < t_2 < p$, có đúng $n(p, d)$ đa thức bất khả quy $q(x)$ bậc $d$, theo modulo $p$, thỏa mãn $(x + t_1)^{(p^d-1)/2} \bmod q(x) = (x + t_2)^{(p^d-1)/2} \bmod q(x)$.
- ► **32.** $[M30]$ (*Đa thức chia đường tròn — Cyclotomic polynomials.*) Đặt $\Psi_n(x) = \prod_{1 \le k \le n,\, k \perp n} (x - \omega^k)$, trong đó $\omega = e^{2\pi i/n}$; như vậy, các nghiệm của $\Psi_n(x)$ là các căn phức bậc $n$ của đơn vị mà không phải là căn bậc $m$ với $m < n$.
  - **a)** Chứng minh rằng $\Psi_n(x)$ là một đa thức với các hệ số nguyên, và

$$x^n - 1 = \prod_{d \backslash n} \Psi_d(x); \qquad \Psi_n(x) = \prod_{d \backslash n} (x^d - 1)^{\mu(n/d)}.$$

(Xem các bài tập 4.5.2–10(b) và 4.5.3–28(c).)
  - **b)** Chứng minh rằng $\Psi_n(x)$ là bất khả quy trên tập số nguyên, do đó công thức ở trên là sự phân tích đầy đủ thành nhân tử của $x^n - 1$ trên tập số nguyên. [*Gợi ý:* Nếu $f(x)$ là một nhân tử bất khả quy của $\Psi_n(x)$ trên tập số nguyên, và nếu $\zeta$ là một số phức với $f(\zeta) = 0$, hãy chứng minh rằng $f(\zeta^p) = 0$ với mọi số nguyên tố $p$ không phải là ước của $n$. Có thể sẽ hữu ích nếu sử dụng sự kiện $x^n - 1$ là không chính phương theo modulo $p$ đối với tất cả các số nguyên tố như vậy.]
  - **c)** Hãy thảo luận việc tính $\Psi_n(x)$, và lập bảng các giá trị với $n \le 15$.

<!-- [Vol. 2 | Book Page 460 | PDF Page 472] -->

- **33.** $[M18]$ Đúng hay sai: Nếu $u(x) \ne 0$ và sự phân tích đầy đủ thành nhân tử của $u(x)$ theo modulo $p$ là $p_1(x)^{e_1} \dots p_r(x)^{e_r}$, thì $u(x)/\gcd\bigl(u(x), u'(x)\bigr) = p_1(x) \dots p_r(x)$.
- ► **34.** $[M25]$ (*Phân tích không chính phương — Squarefree factorization.*) Rõ ràng là bất kỳ đa thức nguyên thủy nào của một miền nhân tử hóa duy nhất cũng đều có thể được biểu diễn dưới dạng $u(x) = u_1(x) u_2(x)^2 u_3(x)^3 \dots,$ trong đó các đa thức $u_i(x)$ là không chính phương và nguyên tố cùng nhau từng đôi một. Biểu diễn này, trong đó $u_j(x)$ là tích của tất cả các đa thức bất khả quy là ước của $u(x)$ đúng $j$ lần, là duy nhất sai khác các bội khả nghịch; và đó là một cách hữu ích để biểu diễn các đa thức tham gia vào các phép toán nhân, chia, và tìm $\gcd$.

Giả sử $\operatorname{GCD}\bigl(u(x), v(x)\bigr)$ là một thủ tục trả về ba kết quả:

$$\operatorname{GCD}\bigl(u(x), v(x)\bigr) = \bigl(d(x),\, u(x)/d(x),\, v(x)/d(x)\bigr), \qquad \text{trong đó } d(x) = \gcd\bigl(u(x), v(x)\bigr).$$

Phương pháp môđun được mô tả trong nội dung chính tiếp sau công thức (25) luôn kết thúc bằng một phép chia thử $u(x)/d(x)$ và $v(x)/d(x)$, để đảm bảo rằng không có "số nguyên tố không may mắn" nào đã bị sử dụng, vì vậy các đại lượng $u(x)/d(x)$ và $v(x)/d(x)$ là những sản phẩm phụ của phép tính $\gcd$; do đó ta có thể tính $\operatorname{GCD}\bigl(u(x), v(x)\bigr)$ về cơ bản nhanh ngang với $\gcd\bigl(u(x), v(x)\bigr)$ khi sử dụng một phương pháp môđun.

Hãy nghĩ ra một thủ tục nhằm thu được biểu diễn không chính phương $(u_1(x), u_2(x), \dots)$ của một đa thức nguyên thủy cho trước $u(x)$ trên tập số nguyên. Thuật toán của bạn phải thực hiện đúng $e$ lần tính $\operatorname{GCD}$, trong đó $e$ là chỉ số lớn nhất mà $u_e(x) \ne 1$; hơn nữa, mỗi phép tính $\operatorname{GCD}$ phải thỏa mãn (27), để phép dựng của Hensel có thể được sử dụng.
- **35.** $[M22]$ (D. Y. Y. Yun.) Hãy thiết kế một thuật toán tính biểu diễn không chính phương $(w_1(x), w_2(x), \dots)$ của $w(x) = \gcd\bigl(u(x), v(x)\bigr)$ trên tập số nguyên, khi biết các biểu diễn không chính phương $(u_1(x), u_2(x), \dots)$ và $(v_1(x), v_2(x), \dots)$ của $u(x)$ và $v(x)$.
- **36.** $[M27]$ Hãy mở rộng thủ tục của bài tập 34 sao cho nó thu được biểu diễn không chính phương $(u_1(x), u_2(x), \dots)$ của một đa thức cho trước $u(x)$ khi các phép toán số học trên hệ số được thực hiện theo modulo $p$.
- **37.** $[HM24]$ (George E. Collins.) Giả sử $d_1, \dots, d_r$ là các số nguyên dương có tổng bằng $n$, và gọi $p$ là số nguyên tố. Xác suất để các nhân tử bất khả quy của một đa thức nguyên bậc $n$ ngẫu nhiên $u(x)$ có bậc là $d_1, \dots, d_r$, khi nó được phân tích hoàn toàn theo modulo $p$, là bao nhiêu? Hãy chỉ ra rằng xác suất này về mặt tiệm cận là giống hệt với xác suất để một hoán vị ngẫu nhiên trên $n$ phần tử có các chu trình với độ dài $d_1, \dots, d_r$.
- **38.** $[HM27]$ (*Tiêu chuẩn Perron.*) Giả sử $u(x) = x^n + u_{n-1} x^{n-1} + \dots + u_0$ là một đa thức với các hệ số nguyên sao cho $u_0 \ne 0$ và hoặc $|u_{n-1}| > 1 + |u_{n-2}| + \dots + |u_0|$ hoặc $(u_{n-1} = 0 \text{ và } u_{n-2} > 1 + |u_{n-3}| + \dots + |u_0|)$. Hãy chứng minh rằng $u(x)$ bất khả quy trên tập số nguyên. [*Gợi ý:* Chứng minh rằng hầu hết tất cả các nghiệm của $u$ đều có giá trị tuyệt đối nhỏ hơn $1$.]
- **39.** $[HM42]$ (David G. Cantor.) Hãy chỉ ra rằng nếu đa thức $u(x)$ là bất khả quy trên tập số nguyên, thì nó có một phép chứng minh tính bất khả quy "ngắn gọn", theo nghĩa là số lượng bit trong phép chứng minh nhiều nhất là một đa thức theo $\deg(u)$ và độ dài của các hệ số. (Ở đây chỉ yêu cầu một cận trên *độ dài* của phép chứng minh, giống như trong bài tập 4.5.4–17, chứ không phải một cận trên thời gian cần thiết để tìm ra một phép chứng minh như vậy.) *Gợi ý:* Nếu $v(x)$ là bất khả quy và $t$ là một đa thức bất kỳ trên tập số nguyên, thì mọi nhân tử của $v(t(x))$ đều có bậc $\ge \deg(v)$. Tiêu chuẩn Perron cung cấp một nguồn dồi dào các đa thức bất khả quy $v(x)$.
- ► **40.** $[M20]$ (P. S. Wang.) Nếu $u_n$ là hệ số cao nhất của $u(x)$ và $B$ là một cận trên các hệ số của một nhân tử nào đó của $u$, thì thuật toán phân tích thành nhân tử trong bài đòi hỏi chúng ta phải tìm một cách phân tích theo modulo $p^e$ trong đó $p^e > 2|u_n|B$. Thế nhưng $|u_n|$ có thể lớn hơn $B$, khi $B$ được chọn theo phương pháp của bài tập 21. Hãy chỉ ra rằng nếu $u(x)$ là khả quy, thì có một cách

<!-- [Vol. 2 | Book Page 461 | PDF Page 473] -->

để khôi phục lại một trong các nhân tử thực sự của nó từ một cách phân tích theo modulo $p^e$ bất cứ khi nào $p^e \ge 2B^2$, bằng cách sử dụng thuật toán của bài tập 4.5.3–51.
- **41.** $[M47]$ (Beauzamy, Trevisan, và Wang.) Chứng minh hoặc bác bỏ: Tồn tại một hằng số $c$ sao cho, nếu $f(x)$ là một đa thức nguyên bất kỳ có tất cả các hệ số đều $\le B$ về giá trị tuyệt đối, thì một trong các nhân tử bất khả quy của nó có các hệ số bị chặn bởi $cB$.
