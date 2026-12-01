<!-- [Vol. 1 | Book Page 75 | PDF Page 91] -->

### 1.2.7. Số Điều hòa (Harmonic Numbers)

Tổng sau đây sẽ có tầm quan trọng to lớn trong các công việc về sau của chúng ta:

$$H_n = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n} = \sum_{k=1}^n \frac{1}{k}, \quad n \ge 0. \tag{1}$$

Tổng này không xuất hiện quá thường xuyên trong toán học cổ điển, và không có ký hiệu chuẩn nào dành cho nó; nhưng trong phân tích thuật toán nó lại bật ra gần như mỗi khi chúng ta quay lưng lại, và chúng ta sẽ nhất quán gọi nó là $H_n$. (Bên cạnh $H_n$, các ký hiệu $h_n$ và $S_n$ và $\psi(n + 1) + \gamma$ cũng được tìm thấy trong các tài liệu toán học. Chữ cái $H$ viết tắt cho từ "harmonic" (điều hòa), và ta gọi $H_n$ là một *số điều hòa* (*harmonic number*) bởi vì $(1)$ theo thông lệ được gọi là chuỗi điều hòa.)

Thoạt nhìn có thể dường như $H_n$ không tăng lên quá lớn khi $n$ nhận giá trị lớn, bởi vì ta luôn cộng thêm những số ngày càng nhỏ hơn. Nhưng thực ra không khó để thấy rằng $H_n$ sẽ trở nên lớn tùy ý nếu ta lấy $n$ đủ lớn, bởi vì

$$H_{2^m} \ge 1 + \frac{m}{2}. \tag{2}$$

Cận dưới này suy ra từ nhận xét rằng, với $m \ge 0$, ta có

$$\begin{aligned}
H_{2^{m+1}} &= H_{2^m} + \frac{1}{2^m + 1} + \frac{1}{2^m + 2} + \cdots + \frac{1}{2^{m+1}} \\
&\ge H_{2^m} + \frac{1}{2^{m+1}} + \frac{1}{2^{m+1}} + \cdots + \frac{1}{2^{m+1}} = H_{2^m} + \frac{1}{2}.
\end{aligned}$$

Vì vậy khi $m$ tăng thêm $1$, vế trái của $(2)$ tăng thêm ít nhất $\frac{1}{2}$.

Việc có được thông tin chi tiết hơn về giá trị của $H_n$ so với những gì được cho trong Phương trình $(2)$ là rất quan trọng. Độ lớn xấp xỉ của $H_n$ là một đại lượng nổi tiếng (ít nhất là trong giới toán học) có thể được biểu diễn như sau:

$$H_n = \ln n + \gamma + \frac{1}{2n} - \frac{1}{12n^2} + \frac{1}{120n^4} - \epsilon, \quad 0 < \epsilon < \frac{1}{252n^6}. \tag{3}$$

Ở đây $\gamma = 0.5772156649\dots$ là *hằng số Euler* (*Euler's constant*), được Leonhard Euler giới thiệu trong *Commentarii Acad. Sci. Imp. Pet.* **7** (1734), 150–161. Các giá trị chính xác của $H_n$ đối với $n$ nhỏ, cùng giá trị chính xác tới 40 chữ số thập phân của $\gamma$, được cho trong các bảng ở Phụ lục A. Chúng ta sẽ suy ra Phương trình $(3)$ trong Mục 1.2.11.2.

Như vậy $H_n$ khá gần với logarit tự nhiên của $n$. Bài tập 7(a) minh họa theo một cách đơn giản rằng $H_n$ có dáng điệu mang tính chất logarit.

Theo một nghĩa nào đó, $H_n$ chỉ vừa đủ tiến ra vô cùng khi $n$ lớn lên, bởi vì tổng tương tự

$$1 + \frac{1}{2^r} + \frac{1}{3^r} + \cdots + \frac{1}{n^r} \tag{4}$$

vẫn bị chặn đối với mọi $n$, khi $r$ là bất kỳ số mũ thực nào *lớn hơn* đơn vị. (Xem bài tập 3.) Ta ký hiệu tổng trong Phương trình $(4)$ bởi $H_n^{(r)}$.

Khi số mũ $r$ trong Phương trình $(4)$ ít nhất bằng $2$, giá trị của $H_n^{(r)}$ khá gần với giá trị cực đại của nó là $H_\infty^{(r)}$, ngoại trừ đối với các giá trị $n$ rất nhỏ. Đại lượng $H_\infty^{(r)}$ rất

<!-- [Vol. 1 | Book Page 76 | PDF Page 92] -->

nổi tiếng trong toán học dưới tên gọi *hàm zeta Riemann* (*Riemann's zeta function*):

$$H_\infty^{(r)} = \zeta(r) = \sum_{k \ge 1} \frac{1}{k^r}. \tag{5}$$

Nếu $r$ là một số nguyên chẵn, giá trị của $\zeta(r)$ được biết là bằng

$$H_\infty^{(r)} = \frac{1}{2} |B_r| \frac{(2\pi)^r}{r!}, \qquad \text{số nguyên } r/2 \ge 1, \tag{6}$$

trong đó $B_r$ là một số Bernoulli (xem Mục 1.2.11.2 và Phụ lục A). Đặc biệt,

$$H_\infty^{(2)} = \frac{\pi^2}{6}, \qquad H_\infty^{(4)} = \frac{\pi^4}{90}, \qquad H_\infty^{(6)} = \frac{\pi^6}{945}, \qquad H_\infty^{(8)} = \frac{\pi^8}{9450}. \tag{7}$$

Những kết quả này là của Euler; để xem thảo luận và chứng minh, hãy tham khảo *CMath*, §6.5.

Bây giờ chúng ta sẽ xét một vài tổng quan trọng có liên quan đến số điều hòa. Trước hết,

$$\sum_{k=1}^n H_k = (n + 1)H_n - n. \tag{8}$$

Công thức này suy ra từ một phép đổi thứ tự lấy tổng đơn giản:

$$\sum_{k=1}^n \sum_{j=1}^k \frac{1}{j} = \sum_{j=1}^n \sum_{k=j}^n \frac{1}{j} = \sum_{j=1}^n \frac{n + 1 - j}{j}.$$

Công thức $(8)$ là một trường hợp đặc biệt của tổng $\sum_{k=1}^n \binom{k}{m} H_k$, mà bây giờ chúng ta sẽ xác định bằng cách sử dụng một kỹ thuật quan trọng gọi là lấy tổng từng phần (summation by parts — xem bài tập 10). Lấy tổng từng phần là một cách hữu ích để tính $\sum a_k b_k$ bất cứ khi nào các đại lượng $\sum a_k$ và $(b_{k+1} - b_k)$ có dạng đơn giản. Trong trường hợp này ta nhận xét rằng

$$\binom{k}{m} = \binom{k + 1}{m + 1} - \binom{k}{m + 1},$$

và do đó

$$\binom{k}{m} H_k = \binom{k + 1}{m + 1} \biggl( H_{k+1} - \frac{1}{k + 1} \biggr) - \binom{k}{m + 1} H_k;$$

suy ra

$$\begin{aligned}
\sum_{k=1}^n \binom{k}{m} H_k &= \Biggl( \binom{2}{m + 1} H_2 - \binom{1}{m + 1} H_1 \Biggr) + \cdots \\
&\qquad + \Biggl( \binom{n + 1}{m + 1} H_{n+1} - \binom{n}{m + 1} H_n \Biggr) - \sum_{k=1}^n \binom{k + 1}{m + 1} \frac{1}{k + 1} \\
&= \binom{n + 1}{m + 1} H_{n+1} - \binom{1}{m + 1} H_1 - \frac{1}{m + 1} \sum_{k=0}^n \binom{k}{m} + \frac{1}{m + 1} \binom{0}{m}.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 77 | PDF Page 93] -->

Áp dụng Phương trình 1.2.6–$(11)$ mang lại công thức mong muốn:

$$\sum_{k=1}^n \binom{k}{m} H_k = \binom{n + 1}{m + 1} \biggl( H_{n+1} - \frac{1}{m + 1} \biggr). \tag{9}$$

(Phép suy diễn này cùng kết quả cuối cùng của nó hoàn toàn tương tự như việc tính tích phân

$$\int_1^n x^m \ln x \, dx = \frac{n^{m+1}}{m + 1} \biggl( \ln n - \frac{1}{m + 1} \biggr) + \frac{1}{(m + 1)^2}$$

bằng phương pháp mà các sách giải tích gọi là tích phân từng phần.)

Chúng ta kết thúc mục này bằng việc xét một loại tổng khác, $\sum_k \binom{n}{k} x^k H_k$, mà ta sẽ tạm ký hiệu là $S_n$ cho ngắn gọn. Ta thấy rằng

$$\begin{aligned}
S_{n+1} = \sum_k \biggl( \binom{n}{k} + \binom{n}{k - 1} \biggr) x^k H_k &= S_n + x \sum_{k \ge 1} \binom{n}{k - 1} x^{k-1} \biggl( H_{k-1} + \frac{1}{k} \biggr) \\
&= S_n + x S_n + \frac{1}{n + 1} \sum_{k \ge 1} \binom{n + 1}{k} x^k.
\end{aligned}$$

Do đó $S_{n+1} = (x + 1)S_n + \bigl((x + 1)^{n+1} - 1\bigr)/(n + 1)$, và ta có

$$\frac{S_{n+1}}{(x + 1)^{n+1}} = \frac{S_n}{(x + 1)^n} + \frac{1}{n + 1} - \frac{1}{(n + 1)(x + 1)^{n+1}}.$$

Phương trình này, kết hợp với sự kiện $S_1 = x$, cho ta thấy rằng

$$\frac{S_n}{(x + 1)^n} = H_n - \sum_{k=1}^n \frac{1}{k(x + 1)^k}. \tag{10}$$

Tổng còn lại là một phần của chuỗi vô hạn cho $\ln\bigl(1/\bigl(1 - 1/(x + 1)\bigr)\bigr) = \ln(1 + 1/x)$, và khi $x > 0$, chuỗi này hội tụ; phần hiệu số là

$$\sum_{k > n} \frac{1}{k(x + 1)^k} < \frac{1}{(n + 1)(x + 1)^{n+1}} \sum_{k \ge 0} \frac{1}{(x + 1)^k} = \frac{1}{(n + 1)(x + 1)^n x}.$$

Điều này chứng minh định lý sau đây:

**Định lý A.** *Nếu $x > 0$, thì*

$$\sum_{k=1}^n \binom{n}{k} x^k H_k = (x + 1)^n \biggl( H_n - \ln\biggl(1 + \frac{1}{x}\biggr) \biggr) + \epsilon,$$

*trong đó $0 < \epsilon < 1/\bigl(x(n + 1)\bigr)$.* $\blacksquare$

---

### BÀI TẬP

**1.** $[01]$ $H_0$, $H_1$, và $H_2$ bằng bao nhiêu?

**2.** $[13]$ Hãy chỉ ra rằng lập luận đơn giản được dùng trong bài học để chứng minh $H_{2^m} \ge 1 + m/2$ có thể được sửa đổi đôi chút để chứng minh rằng $H_{2^m} \le 1 + m$.

<!-- [Vol. 1 | Book Page 78 | PDF Page 94] -->

**3.** $[M21]$ Tổng quát hóa lập luận được sử dụng trong bài tập trước để chứng minh rằng, với $r > 1$, tổng $H_n^{(r)}$ luôn bị chặn đối với mọi $n$. Hãy tìm một cận trên.

**► 4.** $[10]$ Quyết định xem những phát biểu nào sau đây là đúng với mọi số nguyên dương $n$: (a) $H_n < \ln n$. (b) $H_n > \ln n$. (c) $H_n > \ln n + \gamma$.

**5.** $[15]$ Đưa ra giá trị của $H_{10000}$ tới $15$ chữ số thập phân, bằng cách sử dụng các bảng trong Phụ lục A.

**6.** $[M15]$ Chứng minh rằng các số điều hòa có liên hệ trực tiếp với các số Stirling vốn đã được giới thiệu ở mục trước; cụ thể là,

$$H_n = \left[ \begin{matrix} n + 1 \\ 2 \end{matrix} \right] \bigg/ n!.$$

**7.** $[M21]$ Đặt $T(m, n) = H_m + H_n - H_{mn}$. (a) Chứng minh rằng khi $m$ hoặc $n$ tăng lên, $T(m, n)$ không bao giờ tăng (giả sử rằng $m$ và $n$ dương). (b) Tính giá trị nhỏ nhất và giá trị lớn nhất của $T(m, n)$ với $m, n > 0$.

**8.** $[HM18]$ So sánh Phương trình $(8)$ với $\sum_{k=1}^n \ln k$; hãy ước lượng hiệu số như một hàm theo $n$.

**► 9.** $[M18]$ Định lý A chỉ áp dụng khi $x > 0$; giá trị của tổng đang xét là bao nhiêu khi $x = -1$?

**10.** $[M20]$ (*Lấy tổng từng phần.*) Chúng ta đã sử dụng các trường hợp đặc biệt của phương pháp tổng quát lấy tổng từng phần trong bài tập 1.2.4–42 và trong việc suy ra Phương trình $(9)$. Hãy chứng minh công thức tổng quát

$$\sum_{1 \le k < n} (a_{k+1} - a_k)b_k = a_n b_n - a_1 b_1 - \sum_{1 \le k < n} a_{k+1}(b_{k+1} - b_k).$$

**► 11.** $[M21]$ Sử dụng lấy tổng từng phần, hãy tính

$$\sum_{1 < k \le n} \frac{1}{k(k - 1)} H_k.$$

**► 12.** $[M10]$ Tính $H_\infty^{(1000)}$ chính xác tới ít nhất $100$ chữ số thập phân.

**13.** $[M22]$ Chứng minh đồng nhất thức

$$\sum_{k=1}^n \frac{x^k}{k} = H_n + \sum_{k=1}^n \binom{n}{k} \frac{(x - 1)^k}{k}.$$

(Lưu ý đặc biệt trường hợp riêng $x = 0$, cho ta một đồng nhất thức liên quan tới bài tập 1.2.6–48.)

**14.** $[M22]$ Chứng minh rằng $\sum_{k=1}^n H_k / k = \frac{1}{2}(H_n^2 + H_n^{(2)})$, và tính $\sum_{k=1}^n H_k / (k + 1)$.

**► 15.** $[M23]$ Biểu diễn $\sum_{k=1}^n H_k^2$ theo $n$ và $H_n$.

**16.** $[18]$ Biểu diễn tổng $1 + \frac{1}{3} + \cdots + \frac{1}{2n - 1}$ theo các số điều hòa.

**17.** $[M24]$ (E. Waring, 1782.) Cho $p$ là một số nguyên tố lẻ. Chứng minh rằng tử số của $H_{p-1}$ chia hết cho $p$.

**18.** $[M33]$ (J. Selfridge.) Lũy thừa cao nhất của $2$ chia hết tử số của $1 + \frac{1}{3} + \cdots + \frac{1}{2n - 1}$ là bao nhiêu?

**► 19.** $[M30]$ Liệt kê tất cả các số nguyên không âm $n$ sao cho $H_n$ là một số nguyên. [*Gợi ý:* Nếu $H_n$ có tử số lẻ và mẫu số chẵn thì nó không thể là một số nguyên.]

<!-- [Vol. 1 | Book Page 79 | PDF Page 95] -->

**20.** $[HM22]$ Có một cách tiếp cận giải tích đối với các bài toán lấy tổng chẳng hạn như bài toán dẫn đến Định lý A trong mục này: Nếu $f(x) = \sum_{k \ge 0} a_k x^k$, và chuỗi này hội tụ tại $x = x_0$, hãy chứng minh rằng

$$\sum_{k \ge 0} a_k x_0^k H_k = \int_0^1 \frac{f(x_0) - f(x_0 y)}{1 - y} \, dy.$$

**21.** $[M24]$ Tính $\sum_{k=1}^n H_k / (n + 1 - k)$.

**22.** $[M28]$ Tính $\sum_{k=0}^n H_k H_{n-k}$.

**23.** $[HM20]$ Bằng cách xét hàm $\Gamma'(x)/\Gamma(x)$, hãy chỉ ra làm thế nào ta có thể thu được một tổng quát hóa tự nhiên của $H_n$ cho các giá trị không nguyên của $n$. Bạn có thể sử dụng sự kiện $\Gamma'(1) = -\gamma$, đón trước bài tập tiếp theo.

**24.** $[HM21]$ Chứng minh rằng

$$x e^{\gamma x} \prod_{k \ge 1} \biggl( \biggl(1 + \frac{x}{k}\biggr) e^{-x/k} \biggr) = \frac{1}{\Gamma(x)}.$$

(Hãy xét các tích riêng phần của tích vô hạn này.)
