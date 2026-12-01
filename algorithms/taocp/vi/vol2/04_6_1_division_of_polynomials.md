<!-- [Vol. 2 | Book Page 418 | PDF Page 430] -->

# 4.6. SỐ HỌC ĐA THỨC

CÁC KỸ THUẬT mà chúng ta đã nghiên cứu được áp dụng một cách tự nhiên cho nhiều loại đại lượng toán học khác nhau, chứ không chỉ đơn thuần cho các con số. Trong mục này, chúng ta sẽ làm việc với các đa thức, vốn là bước tiến tiếp theo từ các con số. Nói một cách hình thức, một *đa thức trên $S$* là một biểu thức có dạng

$$u(x) = u_n x^n + \dots + u_1 x + u_0, \tag{1}$$

trong đó các *hệ số* $u_n, \dots, u_1, u_0$ là các phần tử của một hệ thống đại số $S$ nào đó, và *biến* $x$ có thể được xem như một ký hiệu hình thức mang ý nghĩa vô định. Chúng ta sẽ giả sử rằng hệ thống đại số $S$ là một *vành giao hoán có đơn vị*; điều này có nghĩa là $S$ cho phép các phép toán cộng, trừ và nhân, thỏa mãn các tính chất thông thường: Phép cộng và phép nhân là các phép toán hai ngôi được định nghĩa trên $S$; chúng có tính kết hợp và giao hoán, đồng thời phép nhân có tính phân phối đối với phép cộng. Có một phần tử đơn vị cộng $0$ và một phần tử đơn vị nhân $1$, sao cho $a + 0 = a$ và $a \cdot 1 = a$ với mọi $a$ thuộc $S$. Phép trừ là phép toán ngược của phép cộng, nhưng chúng ta không giả định gì về khả năng thực hiện phép chia như là phép toán ngược của phép nhân. Đa thức $0x^{n+m} + \dots + 0x^{n+1} + u_n x^n + \dots + u_1 x + u_0$ được xem là cùng một đa thức với (1), mặc dù biểu thức của nó khác nhau về mặt hình thức.

Ta nói rằng (1) là một đa thức có *bậc* $n$ và *hệ số cao nhất* (hay *hệ số dẫn đầu*) $u_n$ nếu $u_n \ne 0$; và trong trường hợp này ta viết

$$\deg(u) = n, \qquad \ell(u) = u_n. \tag{2}$$

Theo quy ước, ta cũng đặt

$$\deg(0) = -\infty, \qquad \ell(0) = 0, \tag{3}$$

trong đó "$0$" biểu thị đa thức không có tất cả các hệ số đều bằng không. Ta nói rằng $u(x)$ là một *đa thức đơn khởi* (*monic polynomial*) nếu hệ số cao nhất $\ell(u)$ của nó bằng $1$.

Số học trên các đa thức chủ yếu bao gồm phép cộng, phép trừ và phép nhân; trong một số trường hợp, các phép toán sâu hơn như phép chia, lũy thừa, phân tích thành nhân tử, và tìm ước chung lớn nhất cũng rất quan trọng. Phép cộng, phép trừ và phép nhân được định nghĩa một cách tự nhiên, giống như thể biến $x$ là một phần tử của $S$: Ta cộng hoặc trừ các đa thức bằng cách cộng hoặc trừ các hệ số của những lũy thừa cùng bậc của $x$. Phép nhân được thực hiện theo quy tắc

$$(u_r x^r + \dots + u_0)(v_s x^s + \dots + v_0) = w_{r+s} x^{r+s} + \dots + w_0,$$

trong đó

$$w_k = u_0 v_k + u_1 v_{k-1} + \dots + u_{k-1} v_1 + u_k v_0. \tag{4}$$

Trong công thức sau cùng này, $u_i$ hoặc $v_j$ được coi là bằng không nếu $i > r$ hoặc $j > s$.

Hệ thống đại số $S$ thường là tập hợp các số nguyên, hoặc các số hữu tỉ; hoặc bản thân nó có thể là một tập hợp các đa thức (theo các biến khác ngoài $x$), và trong trường hợp đó (1) là một đa thức *nhiều biến*, tức là một đa thức theo một số biến. Một trường hợp quan trọng khác xảy ra khi hệ thống đại số $S$ bao gồm các số nguyên $0, 1, \dots, m - 1$, với phép cộng, phép trừ và phép nhân được thực hiện theo $\bmod m$

<!-- [Vol. 2 | Book Page 419 | PDF Page 431] -->

(xem công thức 4.3.2–(11)); đây được gọi là *số học đa thức modulo $m$*. Số học đa thức modulo 2, khi mỗi hệ số là 0 hoặc 1, đóng vai trò đặc biệt quan trọng.

Độc giả nên lưu ý sự tương đồng giữa số học đa thức và số học đa chính xác (Mục 4.3.1), trong đó cơ số $b$ được thay thế cho $x$. Sự khác biệt chủ yếu là hệ số $u_k$ của $x^k$ trong số học đa thức không có mối liên hệ bản chất nào với các hệ số lân cận $u_{k \pm 1}$ của nó, vì vậy khái niệm "nhớ" (*carrying*) từ hàng này sang hàng kế tiếp là không tồn tại. Trên thực tế, số học đa thức modulo $b$ về bản chất hoàn toàn giống hệt với số học đa chính xác theo cơ số $b$, ngoại trừ việc mọi số nhớ đều bị triệt tiêu. Ví dụ, hãy so sánh phép nhân $(1101)_2$ với $(1011)_2$ trong hệ thống số nhị phân với phép nhân tương tự của $x^3 + x^2 + 1$ với $x^3 + x + 1$ theo modulo 2:

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Hệ nhị phân} & \text{Đa thức modulo 2} \\[4pt]
\begin{array}{r}
1101 \\
\underline{{}\times 1011} \\
1101 \\
1101\phantom{0} \\
\underline{1101\phantom{000}} \\
10001111
\end{array}
&
\begin{array}{r}
1101 \\
\underline{{}\times 1011} \\
1101 \\
1101\phantom{0} \\
\underline{1101\phantom{000}} \\
1111111
\end{array}
\end{array}$$

Tích của các đa thức này theo modulo 2 thu được bằng cách triệt tiêu mọi số nhớ, và kết quả là $x^6 + x^5 + x^4 + x^3 + x^2 + x + 1$. Nếu chúng ta nhân cùng các đa thức đó trên tập số nguyên mà không lấy thặng dư theo modulo 2, thì kết quả sẽ là $x^6 + x^5 + x^4 + 3x^3 + x^2 + x + 1$; một lần nữa các số nhớ bị triệt tiêu, nhưng trong trường hợp này các hệ số có thể trở nên lớn tùy ý.

Với sự tương tự mạnh mẽ này đối với số học đa chính xác, ta không cần phải thảo luận thêm nhiều về phép cộng, phép trừ và phép nhân đa thức trong mục này. Tuy nhiên, chúng ta nên chỉ ra một số khía cạnh thường làm cho số học đa thức hơi khác so với số học đa chính xác trong thực tế: Thường có xu hướng xuất hiện một số lượng lớn các hệ số bằng không, và các đa thức có bậc khổng lồ, do đó các dạng biểu diễn đặc biệt là rất đáng mong đợi; xem Mục 2.2.4. Hơn nữa, số học trên các đa thức nhiều biến dẫn đến các chương trình con được hiểu rõ nhất trong một khuôn khổ đệ quy; tình huống này được thảo luận ở Chương 8.

Mặc dù các kỹ thuật cộng, trừ và nhân đa thức là tương đối trực tiếp, một số khía cạnh quan trọng khác của số học đa thức xứng đáng được khảo sát đặc biệt. Do đó, các tiểu mục tiếp theo sẽ thảo luận về *phép chia* đa thức, cùng với các kỹ thuật liên quan như tìm ước chung lớn nhất và phân tích thành nhân tử. Chúng ta cũng sẽ thảo luận về bài toán *tính giá trị* hiệu quả của các đa thức, cụ thể là nhiệm vụ tìm giá trị của $u(x)$ khi $x$ là một phần tử cho trước của $S$, sao cho sử dụng ít phép toán nhất có thể. Trường hợp đặc biệt của việc tính nhanh $x^n$ khi $n$ lớn tự thân nó đã khá quan trọng, nên được thảo luận chi tiết trong Mục 4.6.3.

Bộ chương trình con máy tính lớn đầu tiên để thực hiện số học đa thức là hệ thống ALPAK [W. S. Brown, J. P. Hyde, và B. A. Tague, *Bell System Tech. J.* **42** (1963), 2081–2119; **43** (1964), 785–804, 1547–1562].

<!-- [Vol. 2 | Book Page 420 | PDF Page 432] -->

Một cột mốc đầu tiên khác trong lĩnh vực này là hệ thống PM của George Collins [*CACM* **9** (1966), 578–589]; xem thêm C. L. Hamblin, *Comp. J.* **10** (1967), 168–171.

### BÀI TẬP

- **1.** $[10]$ Nếu chúng ta đang thực hiện số học đa thức theo modulo 10, thì $7x + 2$ trừ đi $x^2 + 5$ bằng bao nhiêu? $6x^2 + x + 3$ nhân với $5x^2 + 2$ bằng bao nhiêu?
- **2.** $[17]$ Đúng hay sai: (a) Tích của các đa thức đơn khởi là một đa thức đơn khởi. (b) Tích của các đa thức có bậc $m$ và $n$ có bậc là $m + n$. (c) Tổng của các đa thức có bậc $m$ và $n$ có bậc là $\max(m, n)$.
- **3.** $[M20]$ Nếu mỗi hệ số $u_r, \dots, u_0, v_s, \dots, v_0$ trong (4) là một số nguyên thỏa mãn các điều kiện $|u_i| \le m_1$, $|v_j| \le m_2$, thì giá trị tuyệt đối lớn nhất của các hệ số tích $w_k$ là bao nhiêu?
- ► **4.** $[21]$ Phép nhân các đa thức theo modulo 2 có thể được hỗ trợ thuận lợi hơn bằng cách sử dụng các phép toán số học thông thường trên một máy tính nhị phân hay không, nếu các hệ số được đóng gói vào trong các từ máy (*computer words*)?
- ► **5.** $[M21]$ Hãy chỉ ra cách nhân hai đa thức có bậc $\le n$, theo modulo 2, với thời gian thực thi tỉ lệ với $O(n^{\lg 3})$ khi $n$ lớn, bằng cách điều chỉnh phương pháp của Karatsuba (xem Mục 4.3.3).

---

## 4.6.1. Phép chia đa thức

Ta có thể chia một đa thức cho một đa thức khác về cơ bản theo cùng một cách như khi ta chia một số nguyên đa chính xác cho một số nguyên đa chính xác khác, khi số học được thực hiện trên các đa thức trên một *trường*. Một trường $S$ là một vành giao hoán có đơn vị, trong đó phép chia chính xác luôn khả thi cũng như các phép toán cộng, trừ và nhân; như thường lệ, điều này có nghĩa là bất cứ khi nào $u$ và $v$ là các phần tử của $S$, và $v \ne 0$, thì có một phần tử $w$ thuộc $S$ sao cho $u = vw$. Các trường hệ số quan trọng nhất nảy sinh trong các ứng dụng là
- **a)** các số hữu tỉ (được biểu diễn dưới dạng phân số, xem Mục 4.5.1);
- **b)** các số thực hoặc số phức (được biểu diễn bên trong máy tính bằng các xấp xỉ dấu phẩy động; xem Mục 4.2);
- **c)** các số nguyên modulo $p$ trong đó $p$ là số nguyên tố (nơi phép chia có thể được cài đặt như gợi ý trong bài tập 4.5.2–16);
- **d)** các *hàm hữu tỉ* trên một trường, tức là thương của hai đa thức có các hệ số nằm trong trường đó, với mẫu thức là đa thức đơn khởi.

Có tầm quan trọng đặc biệt là trường các số nguyên modulo 2, mà các phần tử duy nhất của nó là 0 và 1. Các đa thức trên trường này (cụ thể là các đa thức modulo 2) có nhiều nét tương đồng với các số nguyên được biểu diễn dưới dạng ký hiệu nhị phân; và các hàm hữu tỉ trên trường này có những nét tương đồng đáng kinh ngạc với các số hữu tỉ có tử số và mẫu số được biểu diễn dưới dạng ký hiệu nhị phân.

Cho hai đa thức $u(x)$ và $v(x)$ trên một trường, với $v(x) \ne 0$, ta có thể chia $u(x)$ cho $v(x)$ để thu được một đa thức thương $q(x)$ và một đa thức dư $r(x)$ thỏa mãn các điều kiện

$$u(x) = q(x) \cdot v(x) + r(x), \qquad \deg(r) < \deg(v). \tag{1}$$

<!-- [Vol. 2 | Book Page 421 | PDF Page 433] -->

Dễ thấy rằng có nhiều nhất một cặp đa thức $(q(x), r(x))$ thỏa mãn các hệ thức này; vì nếu $(q_1(x), r_1(x))$ và $(q_2(x), r_2(x))$ cùng thỏa mãn (1) đối với cùng các đa thức $u(x)$ và $v(x)$, thì $q_1(x)v(x) + r_1(x) = q_2(x)v(x) + r_2(x)$, do đó $(q_1(x) - q_2(x))v(x) = r_2(x) - r_1(x)$. Bây giờ nếu $q_1(x) - q_2(x)$ khác không, ta có $\deg((q_1 - q_2)\cdot v) = \deg(q_1 - q_2) + \deg(v) \ge \deg(v) > \deg(r_2 - r_1)$, dẫn đến mâu thuẫn; suy ra $q_1(x) - q_2(x) = 0$ và $r_1(x) = r_2(x)$.

Thuật toán sau đây, về bản chất giống hệt với Thuật toán 4.3.1D cho phép chia đa chính xác nhưng không có bất kỳ mối bận tâm nào về số nhớ, có thể được sử dụng để xác định $q(x)$ và $r(x)$:

**Thuật toán D** (*Chia đa thức trên một trường*). Cho các đa thức

$$u(x) = u_m x^m + \dots + u_1 x + u_0, \qquad v(x) = v_n x^n + \dots + v_1 x + v_0$$

trên một trường $S$, trong đó $v_n \ne 0$ và $m \ge n \ge 0$, thuật toán này tìm các đa thức

$$q(x) = q_{m-n} x^{m-n} + \dots + q_0, \qquad r(x) = r_{n-1} x^{n-1} + \dots + r_0$$

trên $S$ thỏa mãn (1).
- **D1.** [Lặp theo $k$.] Thực hiện bước D2 với $k = m - n, m - n - 1, \dots, 0$; sau đó kết thúc thuật toán với $(r_{n-1}, \dots, r_0) = (u_{n-1}, \dots, u_0)$.
- **D2.** [Vòng lặp chia.] Đặt $q_k \leftarrow u_{n+k} / v_n$, rồi đặt $u_j \leftarrow u_j - q_k v_{j-k}$ với $j = n + k - 1, n + k - 2, \dots, k$. (Thao tác sau này tương đương với việc thay $u(x)$ bằng $u(x) - q_k x^k v(x)$, một đa thức có bậc $< n + k$.) $\blacksquare$

Một ví dụ của Thuật toán D xuất hiện bên dưới tại (5). Số lượng các phép toán số học về cơ bản tỉ lệ với $n(m - n + 1)$. Lưu ý rằng phép chia tường minh các hệ số chỉ được thực hiện ở đầu bước D2, và số chia luôn luôn là $v_n$; do đó nếu $v(x)$ là một đa thức đơn khởi (với $v_n = 1$), thì hoàn toàn không có phép chia thực sự nào cả. Nếu phép nhân dễ thực hiện hơn phép chia thì sẽ tốt hơn nếu ta tính $1/v_n$ ngay từ đầu thuật toán và nhân với đại lượng này trong bước D2.

Chúng ta sẽ thường viết $u(x) \bmod v(x)$ cho đa thức dư $r(x)$ trong (1).

### Miền nhân tử hóa duy nhất.

Nếu chúng ta chỉ giới hạn việc xem xét cho các đa thức trên một trường, thì chúng ta vẫn chưa giải quyết được nhiều trường hợp quan trọng, chẳng hạn như các đa thức trên tập số nguyên hoặc các đa thức nhiều biến. Do đó, bây giờ chúng ta hãy xét tình huống tổng quát hơn khi hệ thống đại số $S$ của các hệ số là một *miền nhân tử hóa duy nhất* (*unique factorization domain* — UFD), không nhất thiết phải là một trường. Điều này có nghĩa là $S$ là một vành giao hoán có đơn vị, và
- **i)** $uv \ne 0$, bất cứ khi nào $u$ và $v$ là các phần tử khác không của $S$;
- **ii)** mọi phần tử khác không $u$ của $S$ hoặc là một *phần tử khả nghịch* (*unit* — hay *ước của đơn vị*) hoặc có một biểu diễn "duy nhất" dưới dạng tích của các *phần tử nguyên tố* (*primes*) $p_1, \dots, p_t$:

$$u = p_1 \dots p_t, \qquad t \ge 1. \tag{2}$$

Một *phần tử khả nghịch* là một phần tử có phần tử nghịch đảo, cụ thể là một phần tử $u$ sao cho $uv = 1$ với một $v$ nào đó thuộc $S$; và một *phần tử nguyên tố* là một phần tử không khả nghịch $p$ sao cho phương trình $p = qr$

<!-- [Vol. 2 | Book Page 422 | PDF Page 434] -->

chỉ có thể đúng nếu $q$ hoặc $r$ là một phần tử khả nghịch. Biểu diễn (2) là duy nhất theo nghĩa nếu $p_1 \dots p_t = q_1 \dots q_s$, trong đó tất cả các $p$ và $q$ đều là nguyên tố, thì $s = t$ và có một hoán vị $\pi_1 \dots \pi_t$ của $\{1, \dots, t\}$ sao cho $p_1 = a_1 q_{\pi_1}, \dots, p_t = a_t q_{\pi_t}$ với các phần tử khả nghịch $a_1, \dots, a_t$ nào đó. Nói cách khác, sự phân tích thành các phần tử nguyên tố là duy nhất, sai khác các bội khả nghịch và sai khác thứ tự của các nhân tử.

Mọi trường đều là một miền nhân tử hóa duy nhất, trong đó mỗi phần tử khác không đều là một phần tử khả nghịch và không có phần tử nguyên tố nào. Các số nguyên tạo thành một miền nhân tử hóa duy nhất trong đó các phần tử khả nghịch là $+1$ và $-1$, còn các phần tử nguyên tố là $\pm 2, \pm 3, \pm 5, \pm 7, \pm 11$, v.v. Trường hợp $S$ là tập hợp tất cả các số nguyên có tầm quan trọng hàng đầu, bởi vì người ta thường thích làm việc với các hệ số nguyên hơn là các hệ số hữu tỉ tùy ý.

Một trong những sự kiện then chốt về đa thức (xem bài tập 10) là *các đa thức trên một miền nhân tử hóa duy nhất tạo thành một miền nhân tử hóa duy nhất*. Một đa thức là nguyên tố trong miền này thường được gọi là một *đa thức bất khả quy* (*irreducible polynomial*). Bằng cách sử dụng định lý nhân tử hóa duy nhất lặp đi lặp lại, ta có thể chứng minh rằng các đa thức nhiều biến trên tập số nguyên, hoặc trên bất kỳ trường nào, với số lượng biến bất kỳ, đều có thể được phân tích một cách duy nhất thành các đa thức bất khả quy. Ví dụ, đa thức nhiều biến $90x^3 - 120x^2y + 18x^2yz - 24xy^2z$ trên tập số nguyên là tích của năm đa thức bất khả quy $2 \cdot 3 \cdot x \cdot (3x - 4y) \cdot (5x + yz)$. Cùng đa thức đó, khi xét như một đa thức trên trường số hữu tỉ, là tích của ba đa thức bất khả quy $(6x) \cdot (3x - 4y) \cdot (5x + yz)$; cách phân tích này cũng có thể được viết thành $x \cdot (90x - 120y) \cdot (x + \frac{1}{5}yz)$ và theo vô số cách khác nữa, mặc dù sự phân tích về bản chất là duy nhất.

Như thường lệ, ta nói rằng $u(x)$ là một *bội* của $v(x)$, và $v(x)$ là một *ước* của $u(x)$, nếu $u(x) = v(x)q(x)$ với một đa thức $q(x)$ nào đó. Nếu ta có một thuật toán để cho biết liệu $u$ có phải là bội của $v$ hay không đối với các phần tử khác không tùy ý $u$ và $v$ của một miền nhân tử hóa duy nhất $S$, và để xác định $w$ nếu $u = v \cdot w$, thì Thuật toán D cung cấp cho ta một phương pháp để cho biết liệu $u(x)$ có phải là bội của $v(x)$ hay không đối với các đa thức khác không tùy ý $u(x)$ và $v(x)$ trên $S$. Bởi vì nếu $u(x)$ là một bội của $v(x)$, dễ thấy rằng $u_{n+k}$ phải là một bội của $v_n$ mỗi khi ta đi đến bước D2, do đó thương $u(x)/v(x)$ sẽ được tìm thấy. Áp dụng nhận xét này một cách đệ quy, ta thu được một thuật toán quyết định xem một đa thức cho trước trên $S$, với số lượng biến bất kỳ, có phải là bội của một đa thức cho trước khác trên $S$ hay không, và thuật toán sẽ tìm ra thương khi nó tồn tại.

Một tập hợp các phần tử của một miền nhân tử hóa duy nhất được gọi là *nguyên tố cùng nhau* nếu không có phần tử nguyên tố nào của miền nhân tử hóa duy nhất đó là ước của tất cả chúng. Một đa thức trên một miền nhân tử hóa duy nhất được gọi là *nguyên thủy* (*primitive*) nếu các hệ số của nó nguyên tố cùng nhau. (Khái niệm này không nên bị nhầm lẫn với ý niệm hoàn toàn khác về "đa thức nguyên thủy modulo $p$" đã được thảo luận trong Mục 3.2.2.) Sự kiện sau đây, được giới thiệu cho trường hợp các đa thức trên tập số nguyên bởi C. F. Gauss trong mục 42 của cuốn sách nổi tiếng *Disquisitiones Arithmeticæ* (Leipzig: 1801) của ông, có tầm quan trọng hàng đầu:

**Bổ đề G** (Bổ đề Gauss). *Tích của các đa thức nguyên thủy trên một miền nhân tử hóa duy nhất là một đa thức nguyên thủy.*
<!-- [Vol. 2 | Book Page 423 | PDF Page 435] -->

*Chứng minh.* Giả sử $u(x) = u_m x^m + \dots + u_0$ và $v(x) = v_n x^n + \dots + v_0$ là các đa thức nguyên thủy. Nếu $p$ là một phần tử nguyên tố bất kỳ của miền, ta phải chứng minh rằng $p$ không phải là ước của tất cả các hệ số của $u(x)v(x)$. Theo giả thiết, có một chỉ số $j$ sao cho $u_j$ không chia hết cho $p$, và một chỉ số $k$ sao cho $v_k$ không chia hết cho $p$. Hãy chọn $j$ và $k$ nhỏ nhất có thể; khi đó hệ số của $x^{j+k}$ trong $u(x)v(x)$ là

$$u_j v_k + u_{j+1} v_{k-1} + \dots + u_{j+k} v_0 + u_{j-1} v_{k+1} + \dots + u_0 v_{k+j},$$

và dễ thấy rằng tổng này không phải là một bội của $p$ (vì số hạng đầu tiên của nó không chia hết cho $p$, nhưng tất cả các số hạng khác của nó đều chia hết cho $p$). $\blacksquare$

Nếu một đa thức khác không $u(x)$ trên một miền nhân tử hóa duy nhất $S$ không phải là nguyên thủy, ta có thể viết $u(x) = p_1 \cdot u_1(x)$, trong đó $p_1$ là một phần tử nguyên tố của $S$ chia hết tất cả các hệ số của $u(x)$, và $u_1(x)$ là một đa thức khác không khác trên $S$. Tất cả các hệ số của $u_1(x)$ có ít hơn một thừa số nguyên tố so với các hệ số tương ứng của $u(x)$. Bây giờ nếu $u_1(x)$ chưa nguyên thủy, ta có thể viết $u_1(x) = p_2 \cdot u_2(x)$, v.v.; quá trình này cuối cùng phải kết thúc ở một biểu diễn $u(x) = c \cdot u_k(x)$, trong đó $c$ là một phần tử của $S$ và $u_k(x)$ là nguyên thủy. Trên thực tế, ta có bổ đề song hành sau đây với Bổ đề G:

**Bổ đề H.** *Mọi đa thức khác không $u(x)$ trên một miền nhân tử hóa duy nhất $S$ đều có thể được phân tích dưới dạng $u(x) = c \cdot v(x)$, trong đó $c$ thuộc $S$ và $v(x)$ là đa thức nguyên thủy. Hơn nữa, biểu diễn này là duy nhất, theo nghĩa nếu $u = c_1 \cdot v_1(x) = c_2 \cdot v_2(x)$, thì $c_1 = a c_2$ và $v_2(x) = a v_1(x)$ trong đó $a$ là một phần tử khả nghịch của $S$.*

*Chứng minh.* Chúng ta đã chỉ ra rằng một biểu diễn như vậy tồn tại, vì vậy chỉ cần chứng minh tính duy nhất. Giả sử rằng $c_1 \cdot v_1(x) = c_2 \cdot v_2(x)$, trong đó $v_1(x)$ và $v_2(x)$ là nguyên thủy. Gọi $p$ là một phần tử nguyên tố bất kỳ của $S$. Nếu $p^k$ là ước của $c_1$, thì $p^k$ cũng là ước của $c_2$; nếu không thì $p^k$ sẽ chia hết tất cả các hệ số của $c_2 \cdot v_2(x)$, suy ra $p$ sẽ chia hết tất cả các hệ số của $v_2(x)$, mâu thuẫn. Tương tự, $p^k$ là ước của $c_2$ chỉ khi $p^k$ là ước của $c_1$. Do đó, theo tính nhân tử hóa duy nhất, $c_1 = a c_2$ trong đó $a$ là một phần tử khả nghịch; và $0 = a c_2 \cdot v_1(x) - c_2 \cdot v_2(x) = c_2 \cdot \bigl(a v_1(x) - v_2(x)\bigr)$, suy ra $a v_1(x) - v_2(x) = 0$. $\blacksquare$

Vì vậy, ta có thể viết bất kỳ đa thức khác không $u(x)$ nào dưới dạng

$$u(x) = \operatorname{cont}(u) \cdot \operatorname{pp}(u(x)), \tag{3}$$

trong đó $\operatorname{cont}(u)$, *dung lượng* (*content*) của $u$, là một phần tử của $S$, và $\operatorname{pp}(u(x))$, *phần nguyên thủy* (*primitive part*) của $u(x)$, là một đa thức nguyên thủy trên $S$. Khi $u(x) = 0$, để thuận tiện ta định nghĩa $\operatorname{cont}(u) = \operatorname{pp}(u(x)) = 0$. Kết hợp hai Bổ đề G và H cho ta các hệ thức

$$\begin{aligned}
\operatorname{cont}(u \cdot v) &= a \operatorname{cont}(u) \operatorname{cont}(v), \\
\operatorname{pp}\bigl(u(x) \cdot v(x)\bigr) &= b \operatorname{pp}\bigl(u(x)\bigr) \operatorname{pp}\bigl(v(x)\bigr),
\end{aligned} \tag{4}$$

trong đó $a$ và $b$ là các phần tử khả nghịch, phụ thuộc vào cách tính dung lượng, với $ab = 1$. Khi chúng ta làm việc với các đa thức trên tập số nguyên, các phần tử khả nghịch duy nhất là $+1$ và $-1$, và theo quy ước ta định nghĩa $\operatorname{pp}(u(x))$ sao cho hệ số cao nhất của nó là dương; khi đó (4) đúng với $a = b = 1$. Khi làm việc với các đa thức trên một trường, ta có thể lấy $\operatorname{cont}(u) = \ell(u)$, sao cho $\operatorname{pp}(u(x))$ là đa thức đơn khởi; trong trường hợp này một lần nữa (4) lại nghiệm đúng với $a = b = 1$, với mọi $u(x)$ và $v(x)$.

<!-- [Vol. 2 | Book Page 424 | PDF Page 436] -->

Ví dụ, nếu chúng ta đang làm việc với các đa thức trên tập số nguyên, giả sử $u(x) = -26x^2 + 39$ và $v(x) = 21x + 14$. Khi đó

$$\begin{aligned}
\operatorname{cont}(u) &= -13, & \operatorname{pp}\bigl(u(x)\bigr) &= 2x^2 - 3, \\
\operatorname{cont}(v) &= +7, & \operatorname{pp}\bigl(v(x)\bigr) &= 3x + 2, \\
\operatorname{cont}(u \cdot v) &= -91, & \operatorname{pp}\bigl(u(x) \cdot v(x)\bigr) &= 6x^3 + 4x^2 - 9x - 6.
\end{aligned}$$

### Ước chung lớn nhất.

Khi có sự nhân tử hóa duy nhất, việc nói đến một *ước chung lớn nhất* của hai phần tử là hoàn toàn có ý nghĩa; đây là một ước chung chia hết cho nhiều thừa số nguyên tố nhất có thể. (Xem công thức 4.5.2–(6).) Tuy nhiên, vì một miền nhân tử hóa duy nhất có thể có nhiều phần tử khả nghịch, nên có sự nhập nhằng trong định nghĩa này về ước chung lớn nhất; nếu $w$ là một ước chung lớn nhất của $u$ và $v$, thì $a \cdot w$ cũng vậy, khi $a$ là một phần tử khả nghịch bất kỳ. Ngược lại, giả thiết về nhân tử hóa duy nhất hàm ý rằng nếu $w_1$ và $w_2$ đều là ước chung lớn nhất của $u$ và $v$, thì $w_1 = a \cdot w_2$ với một phần tử khả nghịch $a$ nào đó. Nói cách khác, nhìn chung không có ý nghĩa khi nói về ước chung lớn nhất "duy nhất" của $u$ và $v$; mà có một tập hợp các ước chung lớn nhất, trong đó mỗi phần tử là một bội khả nghịch của các phần tử khác.

Bây giờ chúng ta hãy xét bài toán tìm một ước chung lớn nhất của hai đa thức cho trước trên một hệ thống đại số $S$, một câu hỏi vốn được đặt ra đầu tiên bởi Pablo Nuñez trong cuốn *Libro de Algebra* (Antwerp: 1567) của ông. Nếu $S$ là một trường, bài toán tương đối đơn giản; thuật toán chia của chúng ta, Thuật toán D, có thể được mở rộng thành một thuật toán tính ước chung lớn nhất, giống hệt như thuật toán Euclid (Thuật toán 4.5.2A) tìm ước chung lớn nhất của hai số nguyên cho trước dựa trên thuật toán chia cho số nguyên:

$$\begin{aligned}
&\text{Nếu } v(x) = 0, \text{ thì } \gcd\bigl(u(x), v(x)\bigr) = u(x); \\
&\text{ngược lại } \gcd\bigl(u(x), v(x)\bigr) = \gcd\bigl(v(x), r(x)\bigr),
\end{aligned}$$

trong đó $r(x)$ được cho bởi (1). Thủ tục này được gọi là thuật toán Euclid cho các đa thức trên một trường. Nó được sử dụng lần đầu tiên bởi Simon Stevin trong cuốn *L'Arithmetique* (Leiden: 1585); xem A. Girard, *Les Œuvres Mathématiques de Simon Stevin* **1** (Leiden: 1634), 56.

Ví dụ, chúng ta hãy xác định $\gcd$ của $x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8$ và $3x^6 + 5x^4 + 9x^2 + 4x + 8$, theo $\bmod 13$, bằng cách sử dụng thuật toán Euclid cho các đa thức trên trường các số nguyên modulo 13. Trước hết, chỉ viết các hệ số để thể hiện các bước của Thuật toán D, ta có

$$\begin{array}{r@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
& & & & & & & 9 & 0 & 7 \\ \cline{2-10}
3\ 0\ 5\ 0\ 9\ 4\ 8\ \smash{\big)} & 1 & 0 & 1 & 0 & 10 & 10 & 8 & 2 & 8 \\
& 1 & 0 & 6 & 0 & 3 & 10 & 7 & & \\ \cline{2-10}
& & 0 & 8 & 0 & 7 & 0 & 1 & 2 & 8 \\
& & & 8 & 0 & 9 & 0 & 11 & 2 & 4 \\ \cline{4-10}
& & & & 0 & 11 & 0 & 3 & 0 & 4
\end{array} \tag{5}$$

sao cho $x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8$ bằng

$$(9x^2 + 7)(3x^6 + 5x^4 + 9x^2 + 4x + 8) + (11x^4 + 3x^2 + 4).$$

<!-- [Vol. 2 | Book Page 425 | PDF Page 437] -->

Tương tự,

$$\begin{aligned}
3x^6 + 5x^4 + 9x^2 + 4x + 8 &= (5x^2 + 5)(11x^4 + 3x^2 + 4) + (4x + 1); \\
11x^4 + 3x^2 + 4 &= (6x^3 + 5x^2 + 6x + 5)(4x + 1) + 12; \\
4x + 1 &= (9x + 12) \cdot 12 + 0.
\end{aligned} \tag{6}$$

(Dấu bằng ở đây có nghĩa là đồng dư theo modulo 13, vì mọi phép toán số học trên các hệ số đều đã được thực hiện theo $\bmod 13$.) Phép tính này cho thấy $12$ là một ước chung lớn nhất của hai đa thức ban đầu. Bây giờ, bất kỳ phần tử khác không nào của một trường đều là một phần tử khả nghịch của miền các đa thức trên trường đó, nên theo quy ước trong trường hợp các trường, người ta chia kết quả của thuật toán cho hệ số cao nhất của nó, tạo ra một đa thức *đơn khởi* được gọi là ước chung lớn nhất (duy nhất) của hai đa thức đã cho. Theo đó, $\gcd$ được tính trong (6) được lấy là $1$, chứ không phải $12$. Bước cuối cùng trong (6) lẽ ra có thể được bỏ qua, bởi vì nếu $\deg(v) = 0$, thì $\gcd(u(x), v(x)) = 1$, bất kể đa thức nào được chọn cho $u(x)$. Bài tập 4 xác định thời gian chạy trung bình của thuật toán Euclid trên các đa thức ngẫu nhiên modulo $p$.

Bây giờ chúng ta hãy chuyển sang tình huống tổng quát hơn, trong đó các đa thức của chúng ta được cho trên một miền nhân tử hóa duy nhất không phải là một trường. Từ các phương trình (4), ta có thể suy ra các hệ thức quan trọng

$$\begin{aligned}
\operatorname{cont}\bigl(\gcd(u, v)\bigr) &= a \cdot \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr), \\
\operatorname{pp}\bigl(\gcd(u(x), v(x))\bigr) &= b \cdot \gcd\bigl(\operatorname{pp}(u(x)), \operatorname{pp}(v(x))\bigr),
\end{aligned} \tag{7}$$

trong đó $a$ và $b$ là các phần tử khả nghịch. Ở đây $\gcd(u(x), v(x))$ ký hiệu bất kỳ đa thức cụ thể nào theo $x$ là một ước chung lớn nhất của $u(x)$ và $v(x)$. Các phương trình (7) quy bài toán tìm ước chung lớn nhất của các đa thức tùy ý về bài toán tìm ước chung lớn nhất của các đa thức *nguyên thủy*.

Thuật toán D để chia các đa thức trên một trường có thể được tổng quát hóa thành một *phép giả chia* (*pseudo-division*) các đa thức trên bất kỳ hệ thống đại số nào là một vành giao hoán có đơn vị. Ta có thể nhận thấy rằng Thuật toán D chỉ đòi hỏi phép chia tường minh cho $\ell(v)$, tức là hệ số cao nhất của $v(x)$, và bước D2 được thực hiện đúng $m - n + 1$ lần; do đó nếu $u(x)$ và $v(x)$ bắt đầu với các hệ số nguyên, và nếu ta đang làm việc trên các số hữu tỉ, thì các mẫu số duy nhất xuất hiện trong các hệ số của $q(x)$ và $r(x)$ là các ước của $\ell(v)^{m-n+1}$. Điều này gợi ý rằng ta luôn có thể tìm được các đa thức $q(x)$ và $r(x)$ sao cho

$$\ell(v)^{m-n+1} u(x) = q(x)v(x) + r(x), \qquad \deg(r) < n, \tag{8}$$

trong đó $m = \deg(u)$ và $n = \deg(v)$, đối với bất kỳ các đa thức $u(x)$ và $v(x) \ne 0$ nào, miễn là $m \ge n$.

**Thuật toán R** (*Phép giả chia đa thức*). Cho các đa thức

$$u(x) = u_m x^m + \dots + u_1 x + u_0, \qquad v(x) = v_n x^n + \dots + v_1 x + v_0,$$

trong đó $v_n \ne 0$ và $m \ge n \ge 0$, thuật toán này tìm các đa thức $q(x) = q_{m-n} x^{m-n} + \dots + q_0$ và $r(x) = r_{n-1} x^{n-1} + \dots + r_0$ thỏa mãn (8).

<!-- [Vol. 2 | Book Page 426 | PDF Page 438] -->

- **R1.** [Lặp theo $k$.] Thực hiện bước R2 với $k = m - n, m - n - 1, \dots, 0$; sau đó kết thúc thuật toán với $(r_{n-1}, \dots, r_0) = (u_{n-1}, \dots, u_0)$.
- **R2.** [Vòng lặp nhân.] Đặt $q_k \leftarrow u_{n+k} v_n^k$, và đặt $u_j \leftarrow v_n u_j - u_{n+k} v_{j-k}$ với $j = n + k - 1, n + k - 2, \dots, 0$. (Khi $j < k$, điều này có nghĩa là $u_j \leftarrow v_n u_j$, vì ta coi $v_{-1}, v_{-2}, \dots$ là bằng không. Các phép nhân này lẽ ra có thể tránh được nếu ta bắt đầu thuật toán bằng cách thay $u_t$ bởi $v_n^{m-n-t} u_t$, với $0 \le t < m - n$.) $\blacksquare$

Một phép tính ví dụ xuất hiện bên dưới tại (10). Dễ dàng chứng minh tính đúng đắn của Thuật toán R bằng quy nạp theo $m - n$, vì mỗi lần thực hiện bước R2 về cơ bản sẽ thay $u(x)$ bằng $\ell(v)u(x) - \ell(u)x^k v(x)$, trong đó $k = \deg(u) - \deg(v)$. Lưu ý rằng hoàn toàn không có phép chia nào được sử dụng trong thuật toán này; bản thân các hệ số của $q(x)$ và $r(x)$ là những hàm đa thức nhất định theo các hệ số của $u(x)$ và $v(x)$. Nếu $v_n = 1$, thuật toán giống hệt với Thuật toán D. Nếu $u(x)$ và $v(x)$ là các đa thức trên một miền nhân tử hóa duy nhất, ta có thể chứng minh như trước rằng các đa thức $q(x)$ và $r(x)$ là duy nhất; do đó một cách khác để thực hiện phép giả chia trên một miền nhân tử hóa duy nhất là nhân $u(x)$ với $v_n^{m-n+1}$ rồi áp dụng Thuật toán D, vì biết trước rằng tất cả các thương trong bước D2 sẽ tồn tại.

Thuật toán R có thể được mở rộng thành một "thuật toán Euclid tổng quát hóa" cho các đa thức nguyên thủy trên một miền nhân tử hóa duy nhất, theo cách sau đây: Giả sử $u(x)$ và $v(x)$ là các đa thức nguyên thủy với $\deg(u) \ge \deg(v)$, và xác định đa thức $r(x)$ thỏa mãn (8) bằng Thuật toán R. Bây giờ ta có thể chứng minh rằng $\gcd(u(x), v(x)) = \gcd(v(x), r(x))$: Bất kỳ ước chung nào của $u(x)$ và $v(x)$ đều là ước của $v(x)$ và $r(x)$; ngược lại, bất kỳ ước chung nào của $v(x)$ và $r(x)$ đều là ước của $\ell(v)^{m-n+1} u(x)$, và nó phải là nguyên thủy (vì $v(x)$ là nguyên thủy) nên nó là ước của $u(x)$. Do đó, nếu $r(x) = 0$, ta có $\gcd(u(x), v(x)) = v(x)$; mặt khác nếu $r(x) \ne 0$, ta có $\gcd(v(x), r(x)) = \gcd\bigl(v(x), \operatorname{pp}(r(x))\bigr)$ vì $v(x)$ là nguyên thủy, nên quá trình có thể được lặp lại.

**Thuật toán E** (*Thuật toán Euclid tổng quát hóa*). Cho các đa thức khác không $u(x)$ và $v(x)$ trên một miền nhân tử hóa duy nhất $S$, thuật toán này tính một ước chung lớn nhất của $u(x)$ và $v(x)$. Ta giả sử rằng có sẵn các thuật toán phụ trợ để tính ước chung lớn nhất của các phần tử thuộc $S$, và để chia $a$ cho $b$ trong $S$ khi $b \ne 0$ và $a$ là một bội của $b$.
- **E1.** [Rút gọn về dạng nguyên thủy.] Đặt $d \leftarrow \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$, sử dụng thuật toán giả định để tính ước chung lớn nhất trong $S$. (Theo định nghĩa, $\operatorname{cont}(u)$ là một ước chung lớn nhất của các hệ số của $u(x)$.) Thay $u(x)$ bằng đa thức $u(x)/\operatorname{cont}(u) = \operatorname{pp}(u(x))$; tương tự, thay $v(x)$ bằng $\operatorname{pp}(v(x))$.
- **E2.** [Phép giả chia.] Tính $r(x)$ bằng Thuật toán R. (Không cần thiết phải tính đa thức thương $q(x)$.) Nếu $r(x) = 0$, chuyển sang bước E4. Nếu $\deg(r) = 0$, thay $v(x)$ bằng đa thức hằng "$1$" và chuyển sang bước E4.
- **E3.** [Làm cho phần dư trở thành nguyên thủy.] Thay $u(x)$ bằng $v(x)$ và thay $v(x)$ bằng $\operatorname{pp}(r(x))$. Quay lại bước E2. (Đây là "bước Euclid", tương tự như các trường hợp khác của thuật toán Euclid mà chúng ta đã thấy.)

<!-- [Vol. 2 | Book Page 427 | PDF Page 439] -->

- **E4.** [Gắn lại dung lượng.] Thuật toán kết thúc, với $d \cdot v(x)$ là kết quả mong muốn. $\blacksquare$

Để làm ví dụ cho Thuật toán E, chúng ta hãy tính $\gcd$ của các đa thức

$$\begin{aligned}
u(x) &= x^8 + x^6 - 3x^4 - 3x^3 + 8x^2 + 2x - 5, \\
v(x) &= 3x^6 + 5x^4 - 4x^2 - 9x + 21,
\end{aligned} \tag{9}$$

trên tập số nguyên. Các đa thức này là nguyên thủy, nên bước E1 đặt $d \leftarrow 1$. Ở bước E2 ta có phép giả chia

$$\begin{array}{r@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
& & & & & & & 1 & 0 & -6 \\ \cline{2-10}
3\ 0\ 5\ 0\ {-4}\ {-9}\ 21\ \smash{\big)} & 1 & 0 & 1 & 0 & -3 & -3 & 8 & 2 & -5 \\
& 3 & 0 & 3 & 0 & -9 & -9 & 24 & 6 & -15 \\
& 3 & 0 & 5 & 0 & -4 & -9 & 21 & & \\ \cline{2-10}
& & 0 & -2 & 0 & -5 & 0 & 3 & 6 & -15 \\
& & 0 & -6 & 0 & -15 & 0 & 9 & 18 & -45 \\
& & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ \cline{3-10}
& & & -6 & 0 & -15 & 0 & 9 & 18 & -45 \\
& & & -18 & 0 & -45 & 0 & 27 & 54 & -135 \\
& & & -18 & 0 & -30 & 0 & 24 & 54 & -126 \\ \cline{4-10}
& & & & & -15 & 0 & 3 & 0 & -9
\end{array} \tag{10}$$

Ở đây thương $q(x)$ là $1 \cdot 3^2 x^2 + 0 \cdot 3^1 x + (-6) \cdot 3^0$; ta có

$$27u(x) = v(x)(9x^2 - 6) + (-15x^4 + 3x^2 - 9). \tag{11}$$

Bây giờ bước E3 thay $u(x)$ bằng $v(x)$ và $v(x)$ bằng $\operatorname{pp}(r(x)) = 5x^4 - x^2 + 3$. Phép tính tiếp theo được tóm tắt trong bảng sau, nơi chỉ hiển thị các hệ số:

$$\begin{array}{r@{\qquad}r@{\qquad}r}
\multicolumn{1}{c@{\qquad}}{u(x)} & \multicolumn{1}{c@{\qquad}}{v(x)} & \multicolumn{1}{c}{r(x)} \\[3pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 & -15, 0, 3, 0, -9 \\
3, 0, 5, 0, -4, -9, 21 & 5, 0, -1, 0, 3 & -585, -1125, 2205 \\
5, 0, -1, 0, 3 & 13, 25, -49 & -233150, 307500 \\
13, 25, -49 & 4663, -6150 & 143193869
\end{array} \tag{12}$$

Rất bổ ích khi so sánh phép tính này với việc tính cùng ước chung lớn nhất đó trên các số *hữu tỉ*, thay vì trên các số nguyên, bằng cách sử dụng thuật toán Euclid cho các đa thức trên một trường như đã mô tả trước đó trong mục này. Dãy phức tạp đáng ngạc nhiên sau đây sẽ xuất hiện:

$$\begin{array}{r@{\qquad\qquad}r}
\multicolumn{1}{c@{\qquad\qquad}}{u(x)} & \multicolumn{1}{c}{v(x)} \\[4pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 \\[2pt]
3, 0, 5, 0, -4, -9, 21 & -\frac{5}{9}, 0, \frac{1}{9}, 0, -\frac{1}{3} \\[3pt]
-\frac{5}{9}, 0, \frac{1}{9}, 0, -\frac{1}{3} & -\frac{117}{25}, -9, \frac{441}{25} \\[3pt]
-\frac{117}{25}, -9, \frac{441}{25} & \frac{233150}{19773}, -\frac{102500}{6591} \\[3pt]
\frac{233150}{19773}, -\frac{102500}{6591} & -\frac{1288744821}{543589225}
\end{array} \tag{13}$$
<!-- [Vol. 2 | Book Page 428 | PDF Page 440] -->

Để cải tiến thuật toán đó, ta có thể rút gọn $u(x)$ và $v(x)$ về các đa thức đơn khởi ở mỗi bước, vì điều này loại bỏ các nhân tử khả nghịch làm cho các hệ số trở nên phức tạp hơn mức cần thiết; đây thực chất là Thuật toán E trên trường số hữu tỉ:

$$\begin{array}{r@{\qquad\qquad}r}
\multicolumn{1}{c@{\qquad\qquad}}{u(x)} & \multicolumn{1}{c}{v(x)} \\[4pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 1, 0, \frac{5}{3}, 0, -\frac{4}{3}, -3, 7 \\[2pt]
1, 0, \frac{5}{3}, 0, -\frac{4}{3}, -3, 7 & 1, 0, -\frac{1}{5}, 0, \frac{3}{5} \\[2pt]
1, 0, -\frac{1}{5}, 0, \frac{3}{5} & 1, \frac{25}{13}, -\frac{49}{13} \\[2pt]
1, \frac{25}{13}, -\frac{49}{13} & 1, -\frac{6150}{4663} \\[3pt]
1, -\frac{6150}{4663} & 1
\end{array} \tag{14}$$

Trong cả (13) và (14), dãy các đa thức về bản chất giống hệt với (12), vốn thu được bằng Thuật toán E trên tập số nguyên; sự khác biệt duy nhất là các đa thức đã được nhân với những số hữu tỉ nhất định. Cho dù chúng ta có $5x^4 - x^2 + 3$ hay $-\frac{5}{9}x^4 + \frac{1}{9}x^2 - \frac{1}{3}$ hay $x^4 - \frac{1}{5}x^2 + \frac{3}{5}$, thì các phép tính về cơ bản vẫn như nhau. Nhưng cả hai thuật toán sử dụng số học hữu tỉ đều có xu hướng chạy chậm hơn Thuật toán E thuần số nguyên, vì số học hữu tỉ thường đòi hỏi nhiều lần tính $\gcd$ của các số nguyên hơn bên trong mỗi bước khi các đa thức có bậc lớn.

Rất bổ ích khi so sánh (12), (13), và (14) với (6) ở trên, nơi chúng ta đã xác định $\gcd$ của cùng các đa thức $u(x)$ và $v(x)$ đó theo modulo 13 với ít công sức hơn đáng kể. Vì $\ell(u)$ và $\ell(v)$ không phải là bội của 13, nên việc $\gcd(u(x), v(x)) = 1$ theo modulo 13 là đủ để chứng minh rằng $u(x)$ và $v(x)$ nguyên tố cùng nhau trên tập số nguyên (và do đó trên trường số hữu tỉ). Chúng ta sẽ quay lại nhận xét giúp tiết kiệm thời gian này ở cuối Mục 4.6.2.

### Thuật toán kết thức con (subresultant algorithm).

Một thuật toán tài tình nhìn chung ưu việt hơn Thuật toán E, đồng thời cung cấp cho chúng ta thêm thông tin về hành vi của Thuật toán E, đã được khám phá bởi George E. Collins [*JACM* **14** (1967), 128–142] và sau đó được cải tiến bởi W. S. Brown và J. F. Traub [*JACM* **18** (1971), 505–514; xem thêm W. S. Brown, *ACM Trans. Math. Software* **4** (1978), 237–249]. Thuật toán này tránh việc tính các phần nguyên thủy ở bước E3, thay vào đó chia cho một phần tử của $S$ mà ta biết chắc là một ước của $r(x)$:

**Thuật toán C** (*Ước chung lớn nhất trên một miền nhân tử hóa duy nhất*). Thuật toán này có cùng các giả thiết đầu vào và đầu ra như Thuật toán E, và có ưu điểm là cần ít phép tính ước chung lớn nhất của các hệ số hơn.
- **C1.** [Rút gọn về dạng nguyên thủy.] Giống như trong bước E1 của Thuật toán E, đặt $d \leftarrow \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$, và thay $(u(x), v(x))$ bằng $\bigl(\operatorname{pp}(u(x)), \operatorname{pp}(v(x))\bigr)$. Đặt $g \leftarrow h \leftarrow 1$.
- **C2.** [Phép giả chia.] Đặt $\delta \leftarrow \deg(u) - \deg(v)$. Tính $r(x)$ bằng Thuật toán R. Nếu $r(x) = 0$, chuyển sang bước C4. Nếu $\deg(r) = 0$, thay $v(x)$ bằng đa thức hằng "$1$" và chuyển sang bước C4.
- **C3.** [Điều chỉnh phần dư.] Thay đa thức $u(x)$ bằng $v(x)$, và thay $v(x)$ bằng $r(x)/gh^\delta$. (Tại thời điểm này tất cả các hệ số của $r(x)$ đều là bội của $gh^\delta$.)

<!-- [Vol. 2 | Book Page 429 | PDF Page 441] -->

Sau đó đặt $g \leftarrow \ell(u)$, $h \leftarrow h^{1-\delta} g^\delta$ rồi quay lại bước C2. (Giá trị mới của $h$ sẽ nằm trong miền $S$, ngay cả khi $\delta > 1$.)
- **C4.** [Gắn lại dung lượng.] Trả về $d \cdot \operatorname{pp}(v(x))$ làm kết quả. $\blacksquare$

Nếu chúng ta áp dụng thuật toán này cho các đa thức (9) đã xét trước đó, dãy kết quả sau đây sẽ thu được ở đầu bước C2:

$$\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r}
\multicolumn{1}{c@{\qquad}}{u(x)} & \multicolumn{1}{c@{\qquad}}{v(x)} & g & h \\[3pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 & 1 & 1 \\
3, 0, 5, 0, -4, -9, 21 & -15, 0, 3, 0, -9 & 3 & 9 \\
-15, 0, 3, 0, -9 & 65, 125, -245 & -15 & 25 \\
65, 125, -245 & -9326, 12300 & 65 & 169
\end{array} \tag{15}$$

Khi kết thúc thuật toán, $r(x)/gh^\delta = 260708$.

Dãy các đa thức bao gồm các bội nguyên của các đa thức trong dãy được tạo ra bởi Thuật toán E. Mặc dù các đa thức không được rút gọn về dạng nguyên thủy, các hệ số vẫn được giữ ở kích thước hợp lý nhờ có thừa số rút gọn trong bước C3.

Để phân tích Thuật toán C và chứng minh rằng nó đúng đắn, chúng ta hãy gọi dãy các đa thức mà nó tạo ra là $u_1(x), u_2(x), u_3(x), \dots,$ trong đó $u_1(x) = u(x)$ và $u_2(x) = v(x)$. Đặt $\delta_j = n_j - n_{j+1}$ với $j \ge 1$, trong đó $n_j = \deg(u_j)$; và đặt $g_1 = h_1 = 1$, $g_j = \ell(u_j)$, $h_j = h_{j-1}^{1-\delta_{j-1}} g_j^{\delta_{j-1}}$ với $j \ge 2$. Khi đó ta có

$$\begin{aligned}
g_2^{\delta_1+1} u_1(x) &= u_2(x) q_1(x) + g_1 h_1^{\delta_1} u_3(x), \qquad & n_3 &< n_2; \\
g_3^{\delta_2+1} u_2(x) &= u_3(x) q_2(x) + g_2 h_2^{\delta_2} u_4(x), \qquad & n_4 &< n_3; \\
g_4^{\delta_3+1} u_3(x) &= u_4(x) q_3(x) + g_3 h_3^{\delta_3} u_5(x), \qquad & n_5 &< n_4;
\end{aligned} \tag{16}$$

và cứ tiếp tục như vậy. Quá trình kết thúc khi $n_{k+1} = \deg(u_{k+1}) \le 0$. Chúng ta phải chứng minh rằng $u_3(x), u_4(x), \dots,$ có các hệ số thuộc $S$, cụ thể là các nhân tử $g_j h_j^{\delta_j}$ chia hết chính xác tất cả các hệ số của các phần dư, và chúng ta cũng phải chứng minh rằng tất cả các giá trị $h_j$ đều thuộc $S$. Phép chứng minh khá phức tạp, và có thể được hiểu dễ dàng nhất bằng cách xem xét một ví dụ.

Giả sử, giống như trong (15), rằng $n_1 = 8$, $n_2 = 6$, $n_3 = 4$, $n_4 = 2$, $n_5 = 1$, $n_6 = 0$, sao cho $\delta_1 = \delta_2 = \delta_3 = 2$, $\delta_4 = \delta_5 = 1$. Chúng ta hãy viết $u_1(x) = a_8 x^8 + a_7 x^7 + \dots + a_0$, $u_2(x) = b_6 x^6 + b_5 x^5 + \dots + b_0, \dots, u_5(x) = e_1 x + e_0$, $u_6(x) = f_0$, sao cho $h_1 = 1$, $h_2 = b_6^2$, $h_3 = c_4^2 / b_6^2$, $h_4 = d_2^2 b_6^2 / c_4^2$. Theo các ký hiệu này, sẽ rất hữu ích nếu xét mảng được cho trong Bảng 1. Để cụ thể, ta hãy giả sử rằng các hệ số của các đa thức là các số nguyên. Ta có $b_6^3 u_1(x) = u_2(x)q_1(x) + u_3(x)$; vì vậy nếu ta nhân hàng $A_5$ với $b_6^3$ và trừ đi các bội thích hợp của các hàng $B_7$, $B_6$, và $B_5$ (tương ứng với các hệ số của $q_1(x)$) ta sẽ nhận được hàng $C_5$. Nếu ta cũng nhân hàng $A_4$ với $b_6^3$ và trừ đi các bội của các hàng $B_6$, $B_5$, và $B_4$, ta nhận được hàng $C_4$. Theo cách tương tự, ta có $c_4^3 u_2(x) = u_3(x)q_2(x) + b_6^5 u_4(x)$; vì vậy ta có thể nhân hàng $B_3$ với $c_4^3$, trừ đi các bội nguyên của các hàng $C_5$, $C_4$, và $C_3$, sau đó chia cho $b_6^5$ để thu được hàng $D_3$.

<!-- [Vol. 2 | Book Page 430 | PDF Page 442] -->

Để chứng minh rằng $u_4(x)$ có các hệ số nguyên, chúng ta hãy xét ma trận

$$\begin{array}{c}
A_2 \\ A_1 \\ A_0 \\ B_4 \\ B_3 \\ B_2 \\ B_1 \\ B_0
\end{array}
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0
\end{pmatrix} = M. \tag{17}$$

Các phép biến đổi sơ cấp trên hàng đã chỉ ra cùng với một phép hoán vị các hàng sẽ biến đổi $M$ thành

$$\begin{array}{c}
B_4 \\ B_3 \\ B_2 \\ B_1 \\ C_2 \\ C_1 \\ C_0 \\ D_0
\end{array}
\begin{pmatrix}
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0
\end{pmatrix} = M'. \tag{18}$$

Do cách mà $M'$ được suy ra từ $M$, ta phải có

$$b_6^3 \cdot b_6^3 \cdot b_6^3 \cdot (c_4^3 / b_6^5) \cdot \det M_0 = \pm \det M'_0,$$

nếu $M_0$ và $M'_0$ biểu thị bất kỳ các ma trận vuông nào thu được bằng cách chọn tám cột tương ứng từ $M$ và $M'$. Ví dụ, chúng ta hãy chọn bảy cột đầu tiên và cột chứa $d_1$; khi đó

$$b_6^3 \cdot b_6^3 \cdot b_6^3 \cdot (c_4^3 / b_6^5) \cdot \det
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_0 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_1 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_0 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_1
\end{pmatrix} = \pm b_6^4 \cdot c_4^3 \cdot d_1.$$

Vì $b_6 c_4 \ne 0$, điều này chứng tỏ rằng $d_1$ là một số nguyên. Tương tự, $d_2$ và $d_0$ cũng là các số nguyên.

Tổng quát, ta có thể chứng minh rằng $u_{j+1}(x)$ có các hệ số nguyên theo cách tương tự. Nếu ta bắt đầu với ma trận $M$ bao gồm các hàng từ $A_{n_2-n_j}$ đến $A_0$ và từ $B_{n_1-n_j}$ đến $B_0$, và nếu ta thực hiện các phép biến đổi hàng được chỉ ra trong Bảng 1, ta sẽ thu được một ma trận $M'$ bao gồm (theo một thứ tự nào đó) các hàng từ $B_{n_1-n_j}$ đến $B_{n_3-n_j+1}$, tiếp theo là từ $C_{n_2-n_j}$ đến $C_{n_4-n_j+1}$, $\dots$, từ $P_{n_{j-2}-n_j}$ đến $P_1$, tiếp theo là từ $Q_{n_{j-1}-n_j}$ đến $Q_0$, và cuối cùng là $R_0$ (một hàng chứa các hệ số của $u_{j+1}(x)$). Việc trích ra các cột thích hợp cho thấy rằng

$$\begin{aligned}
(g_2^{\delta_1+1} / g_1 h_1^{\delta_1})^{n_2-n_j+1} &(g_3^{\delta_2+1} / g_2 h_2^{\delta_2})^{n_3-n_j+1} \dots (g_j^{\delta_{j-1}+1} / g_{j-1} h_{j-1}^{\delta_{j-1}})^{n_j-n_j+1} \\
&\times \det M_0 = \pm g_2^{n_1-n_3} g_3^{n_2-n_4} \dots g_{j-1}^{n_{j-2}-n_j} g_j^{n_{j-1}-n_j+1} r_t,
\end{aligned} \tag{19}$$

<!-- [Vol. 2 | Book Page 431 | PDF Page 443] -->

**Bảng 1**
CÁC HỆ SỐ PHÁT SINH TRONG THUẬT TOÁN C

$$\begin{array}{c|cccccccccccccc|c|c}
\text{Tên} & \multicolumn{14}{c|}{\text{Hàng}} & \text{Nhân} & \text{Thay} \\
\text{hàng} & & & & & & & & & & & & & & & \text{với} & \text{bằng hàng} \\ \hline
A_5 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & 0 & 0 & b_6^3 & C_5 \\
A_4 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & 0 & b_6^3 & C_4 \\
A_3 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & b_6^3 & C_3 \\
A_2 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & b_6^3 & C_2 \\
A_1 & 0 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & b_6^3 & C_1 \\
A_0 & 0 & 0 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & b_6^3 & C_0 \\
B_7 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & & \\
B_6 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & 0 & & \\
B_5 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & & \\
B_4 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & & \\
B_3 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & c_4^3 / b_6^5 & D_3 \\
B_2 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & c_4^3 / b_6^5 & D_2 \\
B_1 & 0 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & c_4^3 / b_6^5 & D_1 \\
B_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & c_4^3 / b_6^5 & D_0 \\
C_5 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & 0 & 0 & & \\
C_4 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & 0 & & \\
C_3 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & & \\
C_2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & & \\
C_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & d_2^2 b_6^4 / c_4^5 & E_1 \\
C_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & d_2^2 b_6^4 / c_4^5 & E_0 \\
D_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & 0 & 0 & & \\
D_2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & 0 & & \\
D_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & & \\
D_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & e_2^2 c_4^2 / d_2^3 b_6^2 & F_0 \\
E_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & e_1 & e_0 & 0 & & \\
E_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & e_1 & e_0 & & \\
F_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & f_0 & &
\end{array}$$

trong đó $r_t$ là một hệ số cho trước của $u_{j+1}(x)$ và $M_0$ là một ma trận con của $M$. Các đại lượng $h$ đã được chọn vô cùng khéo léo sao cho phương trình này rút gọn thành

$$\det M_0 = \pm r_t \tag{20}$$

(xem bài tập 24). Do đó *mọi hệ số của $u_{j+1}(x)$ đều có thể được biểu diễn dưới dạng định thức của một ma trận cỡ $(n_1 + n_2 - 2n_j + 2) \times (n_1 + n_2 - 2n_j + 2)$ có các phần tử là các hệ số của $u(x)$ và $v(x)$*.

Việc còn lại là phải chứng minh rằng các đại lượng $h$ được chọn một cách khéo léo đó cũng là các số nguyên. Một kỹ thuật tương tự được áp dụng: Chẳng hạn, chúng ta hãy nhìn vào ma trận

$$\begin{array}{c}
A_1 \\ A_0 \\ B_3 \\ B_2 \\ B_1 \\ B_0
\end{array}
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0
\end{pmatrix} = M. \tag{21}$$

<!-- [Vol. 2 | Book Page 432 | PDF Page 444] -->

Các phép biến đổi hàng như được chỉ định trong Bảng 1, cùng với phép hoán vị các hàng, dẫn đến

$$\begin{array}{c}
B_3 \\ B_2 \\ B_1 \\ B_0 \\ C_1 \\ C_0
\end{array}
\begin{pmatrix}
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 \\
0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 \\
0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0
\end{pmatrix} = M'; \tag{22}$$

do đó nếu ta xét bất kỳ các ma trận con $M_0$ và $M'_0$ nào thu được bằng cách chọn sáu cột tương ứng của $M$ và $M'$, ta có $b_6^3 \cdot b_6^3 \cdot \det M_0 = \pm \det M'_0$. Khi $M_0$ được chọn là sáu cột đầu tiên của $M$, ta tìm thấy rằng $\det M_0 = \pm c_4^2 / b_6^2 = \pm h_3$, vì vậy $h_3$ là một số nguyên.

Tổng quát, để chứng minh rằng $h_j$ là một số nguyên với $j \ge 3$, ta bắt đầu với ma trận $M$ bao gồm các hàng từ $A_{n_2-n_{j-1}}$ đến $A_0$ và từ $B_{n_1-n_{j-1}}$ đến $B_0$; sau đó ta thực hiện các phép biến đổi hàng thích hợp cho đến khi thu được một ma trận $M'$ bao gồm các hàng từ $B_{n_1-n_{j-1}}$ đến $B_{n_3-n_j}$, tiếp theo là từ $C_{n_2+n_j-1}$ đến $C_{n_4-n_j}, \dots, P_{n_{j-2}-n_{j-1}}$ đến $P_0$, rồi từ $Q_{n_{j-1}-n_{j-1}}$ đến $Q_0$. Đặt $M_0$ là $n_1 + n_2 - 2n_j$ cột đầu tiên của $M$, ta thu được

$$\begin{aligned}
(g_2^{\delta_1+1} / g_1 h_1^{\delta_1})^{n_2-n_j} &(g_3^{\delta_2+1} / g_2 h_2^{\delta_2})^{n_3-n_j} \dots (g_j^{\delta_{j-1}+1} / g_{j-1} h_{j-1}^{\delta_{j-1}})^{n_j-n_j} \det M_0 \\
&= \pm g_2^{n_1-n_3} g_3^{n_2-n_4} \dots g_{j-1}^{n_{j-2}-n_j} g_j^{n_{j-1}-n_j},
\end{aligned} \tag{23}$$

một phương trình rút gọn một cách gọn gàng thành

$$\det M_0 = \pm h_j. \tag{24}$$

(Phép chứng minh này, mặc dù được phát biểu cho miền các số nguyên, hiển nhiên áp dụng được cho bất kỳ miền nhân tử hóa duy nhất nào.)

Trong quá trình kiểm chứng Thuật toán C, chúng ta cũng đã biết được rằng mọi phần tử của $S$ được xử lý bởi thuật toán đều có thể được biểu diễn dưới dạng một định thức mà các phần tử của nó là các hệ số của phần nguyên thủy của các đa thức ban đầu. Một định lý nổi tiếng của Hadamard (xem bài tập 15) phát biểu rằng

$$|\det(a_{ij})| \le \prod_{1 \le i \le n} \left(\sum_{1 \le j \le n} a_{ij}^2\right)^{1/2}; \tag{25}$$

do đó mọi hệ số xuất hiện trong các đa thức được tính bởi Thuật toán C đều không vượt quá

$$N^{m+n} (m + 1)^{n/2} (n + 1)^{m/2}, \tag{26}$$

nếu tất cả các hệ số của các đa thức đã cho $u(x)$ và $v(x)$ đều bị chặn bởi $N$ về giá trị tuyệt đối. Cùng cận trên này cũng áp dụng cho các hệ số của tất cả các đa thức $u(x)$ và $v(x)$ được tính trong quá trình thực thi Thuật toán E, vì các đa thức thu được trong Thuật toán E luôn là ước của các đa thức thu được trong Thuật toán C.

Cận trên này đối với các hệ số là vô cùng đáng khích lệ, bởi vì nó tốt hơn nhiều so với những gì chúng ta thông thường có quyền kỳ vọng. Ví dụ, hãy xem điều gì sẽ xảy ra nếu chúng ta bỏ qua các bước hiệu chỉnh trong E3 và C3, mà chỉ đơn thuần
<!-- [Vol. 2 | Book Page 433 | PDF Page 445] -->

thay $v(x)$ bằng $r(x)$. Đây là thuật toán $\gcd$ đơn giản nhất, và là thuật toán thường xuất hiện theo truyền thống trong các sách giáo khoa về đại số (vì mục đích lý thuyết, chứ không nhằm phục vụ các tính toán thực tế). Nếu ta giả sử rằng $\delta_1 = \delta_2 = \dots = 1$, ta thấy rằng các hệ số của $u_3(x)$ bị chặn bởi $N^3$, các hệ số của $u_4(x)$ bị chặn bởi $N^7$, các hệ số của $u_5(x)$ bị chặn bởi $N^{17}, \dots$; các hệ số của $u_k(x)$ bị chặn bởi $N^{a_k}$, trong đó $a_k = 2a_{k-1} + a_{k-2}$. Do đó cận trên, thay cho (26) khi $m = n + 1$, sẽ xấp xỉ bằng

$$N^{0.5(2.414)^n}, \tag{27}$$

và các thực nghiệm cho thấy rằng thuật toán đơn giản đó trên thực tế đúng là có hành vi này; số lượng chữ số trong các hệ số tăng theo hàm mũ ở mỗi bước! Ngược lại, trong Thuật toán E, sự gia tăng về số lượng chữ số nhiều nhất chỉ hơi lớn hơn tuyến tính một chút.

Một sản phẩm phụ khác từ phép chứng minh của chúng ta cho Thuật toán C là sự kiện bậc của các đa thức hầu như sẽ luôn giảm đi 1 ở mỗi bước, sao cho số vòng lặp của bước C2 (hoặc E2) thường sẽ là $\deg(v)$ nếu các đa thức đã cho là "ngẫu nhiên". Để thấy tại sao điều này xảy ra, chẳng hạn hãy lưu ý rằng ta có thể chọn tám cột đầu tiên của $M$ và $M'$ trong (17) và (18); khi đó ta sẽ thấy rằng $u_4(x)$ có bậc nhỏ hơn 3 khi và chỉ khi $d_3 = 0$, tức là khi và chỉ khi

$$\det \begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3
\end{pmatrix} = 0.$$

Tổng quát, $\delta_j$ sẽ lớn hơn 1 với $j > 1$ khi và chỉ khi một định thức tương tự theo các hệ số của $u(x)$ và $v(x)$ bằng không. Vì một định thức như vậy là một đa thức nhiều biến khác không theo các hệ số, nên nó sẽ khác không "hầu như luôn luôn", hay "với xác suất bằng 1". (Xem bài tập 16 để có một phát biểu chính xác hơn của khẳng định này, và xem bài tập 4 để biết một chứng minh có liên quan.) Các đa thức ví dụ trong (15) có cả $\delta_2$ lẫn $\delta_3$ đều bằng 2, nên chúng quả thực là những trường hợp ngoại lệ.

Những xem xét ở trên có thể được sử dụng để suy ra sự kiện nổi tiếng rằng hai đa thức là nguyên tố cùng nhau khi và chỉ khi *kết thức* (*resultant*) của chúng khác không; kết thức là một định thức có dạng gồm các hàng từ $A_5$ đến $A_0$ và từ $B_7$ đến $B_0$ trong Bảng 1. (Đây là "định thức Sylvester"; xem bài tập 12. Các tính chất sâu hơn của kết thức được thảo luận trong cuốn *Modern Algebra* của B. L. van der Waerden, bản dịch tiếng Anh của Fred Blum (New York: Ungar, 1949), các Mục 27–28.) Từ quan điểm đã thảo luận ở trên, ta có thể nói rằng $\gcd$ "hầu như luôn luôn" có bậc bằng không, vì định thức Sylvester hầu như không bao giờ bằng không. Thế nhưng nhiều phép tính được quan tâm trong thực tế sẽ chẳng bao giờ được thực hiện nếu không có một cơ hội hợp lý nào đó rằng $\gcd$ sẽ là một đa thức có bậc dương.

<!-- [Vol. 2 | Book Page 434 | PDF Page 446] -->

Chúng ta có thể thấy chính xác điều gì xảy ra trong các Thuật toán E và C khi $\gcd$ không phải là 1 bằng cách xét $u(x) = w(x)u_1(x)$ và $v(x) = w(x)u_2(x)$, trong đó $u_1(x)$ và $u_2(x)$ nguyên tố cùng nhau và $w(x)$ là nguyên thủy. Khi đó nếu các đa thức $u_1(x), u_2(x), u_3(x), \dots$ thu được khi Thuật toán E làm việc trên $u(x) = u_1(x)$ và $v(x) = u_2(x)$, thì dễ thấy rằng dãy thu được đối với $u(x) = w(x)u_1(x)$ và $v(x) = w(x)u_2(x)$ đơn giản là $w(x)u_1(x), w(x)u_2(x), w(x)u_3(x), w(x)u_4(x)$, v.v. Với Thuật toán C thì hành vi lại khác: Nếu các đa thức $u_1(x), u_2(x), u_3(x), \dots$ thu được khi Thuật toán C được áp dụng cho $u(x) = u_1(x)$ và $v(x) = u_2(x)$, và nếu ta giả sử rằng $\deg(u_{j+1}) = \deg(u_j) - 1$ (điều hầu như luôn đúng khi $j > 1$), thì dãy

$$w(x)u_1(x),\ w(x)u_2(x),\ \ell^2 w(x)u_3(x),\ \ell^4 w(x)u_4(x),\ \ell^6 w(x)u_5(x),\ \dots \tag{28}$$

sẽ thu được khi Thuật toán C được áp dụng cho $u(x) = w(x)u_1(x)$ và $v(x) = w(x)u_2(x)$, trong đó $\ell = \ell(w)$. (Xem bài tập 13.) Ngay cả khi có mặt các nhân tử $\ell$ bổ sung này, Thuật toán C vẫn sẽ ưu việt hơn Thuật toán E, bởi vì việc xử lý các đa thức lớn hơn một chút vẫn dễ dàng hơn là phải tính đi tính lại các phần nguyên thủy.

Các dãy phần dư đa thức như những dãy trong các Thuật toán C và E không chỉ hữu ích cho việc tìm ước chung lớn nhất và kết thức. Một ứng dụng quan trọng khác là đếm số nghiệm thực của một đa thức cho trước trong một khoảng cho trước, theo định lý nổi tiếng của J. Sturm [*Mém. Présentés par Divers Savants* **6** (Paris: 1835), 271–318]. Giả sử $u(x)$ là một đa thức trên trường số thực, có các nghiệm phức phân biệt. Chúng ta sẽ thấy trong mục tiếp theo rằng các nghiệm là phân biệt khi và chỉ khi $\gcd(u(x), u'(x)) = 1$, trong đó $u'(x)$ là đạo hàm của $u(x)$; theo đó, có một dãy phần dư đa thức chứng minh rằng $u(x)$ nguyên tố cùng nhau với $u'(x)$. Ta đặt $u_0(x) = u(x)$, $u_1(x) = u'(x)$, và (theo Sturm) ta đổi dấu tất cả các phần dư, thu được

$$\begin{aligned}
c_1 u_0(x) &= u_1(x) q_1(x) - d_1 u_2(x), \\
c_2 u_1(x) &= u_2(x) q_2(x) - d_2 u_3(x), \\
&\;\;\vdots \\
c_k u_{k-1}(x) &= u_k(x) q_k(x) - d_k u_{k+1}(x),
\end{aligned} \tag{29}$$

với các hằng số dương $c_j$ và $d_j$ nào đó, trong đó $\deg(u_{k+1}) = 0$. Ta nói rằng *số lần đổi dấu* (*variation*) $V(u, a)$ của $u(x)$ tại $a$ là số lần đổi dấu trong dãy $u_0(a), u_1(a), \dots, u_{k+1}(a)$, không tính các số không. Ví dụ, nếu dãy dấu là $0, +, -, -, 0, +, +, -$, ta có $V(u, a) = 3$. Định lý Sturm khẳng định rằng *số nghiệm của $u(x)$ trong khoảng $a < x \le b$ là $V(u, a) - V(u, b)$*; và phép chứng minh ngắn gọn một cách đáng ngạc nhiên (xem bài tập 22).

Mặc dù các Thuật toán C và E rất thú vị, nhưng chúng chưa phải là toàn bộ câu chuyện. Các cách tiếp cận thay thế quan trọng để tính $\gcd$ của đa thức trên tập số nguyên được thảo luận ở cuối Mục 4.6.2. Ngoài ra còn có một thuật toán tính định thức tổng quát có thể được coi là bao hàm Thuật toán C như một trường hợp đặc biệt; xem E. H. Bareiss, *Math. Comp.* **22** (1968), 565–578.

<!-- [Vol. 2 | Book Page 435 | PDF Page 447] -->

> 🚧 *Trong ấn bản thứ tư của cuốn sách này, tôi dự định sẽ biên soạn lại phần trình bày của mục hiện tại, có tính đến một cách thỏa đáng các nghiên cứu thế kỷ 19 về định thức, cũng như công trình của W. Habicht, *Comm. Math. Helvetici* **21** (1948), 99–116. Một cuộc thảo luận xuất sắc về công trình sau này đã được đưa ra bởi R. Loos trong *Computing*, Supplement **4** (1982), 115–137. Một phương pháp thú vị để tính định thức, được suy ra bởi C. L. Dodgson (còn được biết đến với bút danh Lewis Carroll) từ một định lý của Jacobi, cũng có liên quan mật thiết đến các phương pháp này. Xem D. E. Knuth, *Electronic J. Combinatorics* **3**, 2 (1996), bài báo R5, §3, để có bản tóm tắt lịch sử thời kỳ đầu của các đồng nhất thức giữa các định thức của các ma trận con.*

### BÀI TẬP

- **1.** $[10]$ Hãy tính giả thương $q(x)$ và giả dư $r(x)$, cụ thể là các đa thức thỏa mãn (8), khi $u(x) = x^6 + x^5 - x^4 + 2x^3 + 3x^2 - x + 2$ và $v(x) = 2x^3 + 2x^2 - x + 3$, trên tập số nguyên.
- **2.** $[15]$ Ước chung lớn nhất của $3x^6 + x^5 + 4x^4 + 4x^3 + 3x^2 + 4x + 2$ và đa thức "đảo ngược" của nó là $2x^6 + 4x^5 + 3x^4 + 4x^3 + 4x^2 + x + 3$, theo modulo 7, là bao nhiêu?
- **3.** $[M25]$ Hãy chỉ ra rằng thuật toán Euclid cho các đa thức trên một trường $S$ có thể được mở rộng để tìm các đa thức $U(x)$ và $V(x)$ trên $S$ sao cho

$$u(x)V(x) + U(x)v(x) = \gcd\bigl(u(x), v(x)\bigr).$$

(Xem Thuật toán 4.5.2X.) Bậc của các đa thức $U(x)$ và $V(x)$ được tính bởi thuật toán mở rộng này là bao nhiêu? Chứng minh rằng nếu $S$ là trường các số hữu tỉ, và nếu $u(x) = x^m - 1$ và $v(x) = x^n - 1$, thì thuật toán mở rộng tạo ra các đa thức $U(x)$ và $V(x)$ có các hệ số *nguyên*. Tìm $U(x)$ và $V(x)$ khi $u(x) = x^{21} - 1$ và $v(x) = x^{13} - 1$.
- **4.** $[M30]$ Giả sử $p$ là số nguyên tố, và giả sử rằng thuật toán Euclid khi áp dụng cho các đa thức $u(x)$ và $v(x)$ theo modulo $p$ tạo ra một dãy các đa thức có bậc tương ứng là $m, n, n_1, \dots, n_t, -\infty$, trong đó $m = \deg(u)$, $n = \deg(v)$, và $n_t \ge 0$. Giả sử rằng $m \ge n$. Nếu $u(x)$ và $v(x)$ là các đa thức đơn khởi, có phân phối đều và độc lập trên tất cả $p^{m+n}$ cặp đa thức đơn khởi có bậc tương ứng là $m$ và $n$, thì giá trị trung bình của ba đại lượng $t$, $n_1 + \dots + n_t$, và $(n - n_1)n_1 + \dots + (n_{t-1} - n_t)n_t$ là bao nhiêu, dưới dạng hàm của $m$, $n$, và $p$? (Ba đại lượng này là những yếu tố cơ bản trong thời gian chạy của thuật toán Euclid khi áp dụng cho các đa thức modulo $p$, với giả thiết rằng phép chia được thực hiện bằng Thuật toán D.) [*Gợi ý:* Hãy chứng minh rằng $u(x) \bmod v(x)$ có phân phối đều và độc lập với $v(x)$.]
- **5.** $[M22]$ Xác suất để $u(x)$ và $v(x)$ nguyên tố cùng nhau theo modulo $p$ là bao nhiêu, nếu $u(x)$ và $v(x)$ là các đa thức đơn khởi bậc $n$ có phân phối đều và độc lập?
- **6.** $[M23]$ Chúng ta đã thấy rằng Thuật toán Euclid 4.5.2A cho các số nguyên có thể được điều chỉnh trực tiếp thành một thuật toán tìm ước chung lớn nhất của các đa thức. Liệu thuật toán $\gcd$ nhị phân, Thuật toán 4.5.2B, có thể được điều chỉnh theo một cách tương tự thành một thuật toán áp dụng cho các đa thức hay không?
- **7.** $[M10]$ Các phần tử khả nghịch trong miền của tất cả các đa thức trên một miền nhân tử hóa duy nhất $S$ là gì?
- **8.** $[M22]$ Chứng minh rằng nếu một đa thức với các hệ số nguyên là bất khả quy trên miền các số nguyên, thì nó cũng bất khả quy khi được xem như một đa thức trên trường các số hữu tỉ.

<!-- [Vol. 2 | Book Page 436 | PDF Page 448] -->

- **9.** $[M25]$ Giả sử $u(x)$ và $v(x)$ là các đa thức nguyên thủy trên một miền nhân tử hóa duy nhất $S$. Chứng minh rằng $u(x)$ và $v(x)$ nguyên tố cùng nhau khi và chỉ khi có các đa thức $U(x)$ và $V(x)$ trên $S$ sao cho $u(x)V(x) + U(x)v(x)$ là một đa thức có bậc bằng không. [*Gợi ý:* Hãy mở rộng Thuật toán E, giống như Thuật toán 4.5.2A được mở rộng trong bài tập 3.]
- **10.** $[M28]$ Chứng minh rằng các đa thức trên một miền nhân tử hóa duy nhất tạo thành một miền nhân tử hóa duy nhất. [*Gợi ý:* Sử dụng kết quả của bài tập 9 để giúp chỉ ra rằng có nhiều nhất một kiểu phân tích thành nhân tử khả dĩ.]
- **11.** $[M22]$ Những tên hàng nào sẽ xuất hiện trong Bảng 1 nếu dãy các bậc là $9, 6, 5, 2, -\infty$ thay vì $8, 6, 4, 2, 1, 0$?
- ► **12.** $[M24]$ Giả sử $u_1(x), u_2(x), u_3(x), \dots$ là một dãy các đa thức thu được trong một lần chạy Thuật toán C. "Ma trận Sylvester" là ma trận vuông được tạo thành từ các hàng từ $A_{n_2-1}$ đến $A_0$ và từ $B_{n_1-1}$ đến $B_0$ (theo ký hiệu tương tự như của Bảng 1). Hãy chứng minh rằng nếu $u_1(x)$ và $u_2(x)$ có một nhân tử chung bậc dương, thì định thức của ma trận Sylvester bằng không; ngược lại, biết rằng $\deg(u_k) = 0$ với một $k$ nào đó, hãy chứng minh rằng định thức của ma trận Sylvester khác không bằng cách suy ra một công thức cho giá trị tuyệt đối của nó theo $\ell(u_j)$ và $\deg(u_j)$, $1 \le j \le k$.
- **13.** $[M22]$ Hãy chỉ ra rằng hệ số cao nhất $\ell$ của phần nguyên thủy của $\gcd(u(x), v(x))$ đi vào dãy đa thức của Thuật toán C như được thể hiện trong (28), khi $\delta_1 = \delta_2 = \dots = \delta_{k-1} = 1$. Hành vi đối với $\delta_j$ tổng quát là gì?
- **14.** $[M29]$ Gọi $r(x)$ là giả dư khi $u(x)$ được giả chia cho $v(x)$. Nếu $\deg(u) \ge \deg(v) + 2$ và $\deg(v) \ge \deg(r) + 2$, hãy chứng minh rằng $r(x)$ là một bội của $\ell(v)$.
- **15.** $[M26]$ Chứng minh bất đẳng thức Hadamard (25). [*Gợi ý:* Xét ma trận $AA^T$.]
- ► **16.** $[M22]$ Giả sử $f(x_1, \dots, x_n)$ là một đa thức nhiều biến không đồng nhất bằng không, và gọi $r(S_1, \dots, S_n)$ là tập hợp các nghiệm $(x_1, \dots, x_n)$ của $f(x_1, \dots, x_n) = 0$ sao cho $x_1 \in S_1, \dots, x_n \in S_n$. Nếu bậc của $f$ không vượt quá $d_j \le |S_j|$ theo biến $x_j$, hãy chứng minh rằng

$$|r(S_1, \dots, S_n)| \le |S_1| \dots |S_n| - \bigl(|S_1| - d_1\bigr) \dots \bigl(|S_n| - d_n\bigr).$$

Do đó xác suất tìm thấy một nghiệm một cách ngẫu nhiên, $|r(S_1, \dots, S_n)| / |S_1|\dots|S_n|$, tiến về không khi các tập hợp $S_j$ trở nên lớn hơn. [Bất đẳng thức này có nhiều ứng dụng trong việc thiết kế các thuật toán ngẫu nhiên hóa, bởi vì nó cung cấp một cách tốt để kiểm tra xem một tổng phức tạp của các tích của các tổng có đồng nhất bằng không hay không mà không cần khai triển tất cả các số hạng.]
- **17.** $[M32]$ (*Thuật toán của P. M. Cohn để chia các đa thức xâu.*) Giả sử $A$ là một *bảng chữ cái*, tức là một tập hợp các ký hiệu. Một *xâu* (*string*) $\alpha$ trên $A$ là một dãy gồm $n \ge 0$ ký hiệu, $\alpha = a_1 \dots a_n$, trong đó mỗi $a_j$ thuộc $A$. *Độ dài* của $\alpha$, ký hiệu bởi $|\alpha|$, là số lượng ký hiệu $n$. Một *đa thức xâu* (*string polynomial*) trên $A$ là một tổng hữu hạn $U = \sum_k r_k \alpha_k$, trong đó mỗi $r_k$ là một số hữu tỉ khác không và mỗi $\alpha_k$ là một xâu trên $A$; ta giả sử rằng $\alpha_j \ne \alpha_k$ khi $j \ne k$. *Bậc* của $U$, $\deg(U)$, được định nghĩa là $-\infty$ nếu $U = 0$ (tức là nếu tổng rỗng), ngược lại $\deg(U) = \max |\alpha_k|$. Tổng và tích của các đa thức xâu được định nghĩa theo một cách hiển nhiên; cụ thể là, $(\sum_j r_j \alpha_j)(\sum_k s_k \beta_k) = \sum_{j,k} r_j s_k \alpha_j \beta_k$, trong đó tích của hai xâu thu được bằng cách đơn giản ghép nối chúng lại với nhau, sau đó ta gom các số hạng đồng dạng. Ví dụ, nếu $A = \{a, b\}$, $U = ab + ba - 2a - 2b$, và $V = a + b - 1$, thì $\deg(U) = 2$, $\deg(V) = 1$, $V^2 = aa + ab + ba + bb - 2a - 2b + 1$, và $V^2 - U = aa + bb + 1$. Rõ ràng $\deg(UV) = \deg(U) + \deg(V)$, và $\deg(U + V) \le \max(\deg(U), \deg(V))$, với dấu bằng xảy ra ở công thức sau nếu $\deg(U) \ne \deg(V)$. (Các đa thức xâu có thể được xem như các đa thức nhiều biến thông thường trên trường các số hữu tỉ, ngoại trừ việc các biến *không giao hoán* dưới phép nhân. Trong ngôn ngữ quy ước của

<!-- [Vol. 2 | Book Page 437 | PDF Page 449] -->

toán học thuần túy, tập hợp các đa thức xâu cùng với các phép toán được định nghĩa ở đây là "đại số kết hợp tự do" (*free associative algebra*) được sinh bởi $A$ trên trường số hữu tỉ.)
  - **a)** Giả sử $Q_1$, $Q_2$, $U$, và $V$ là các đa thức xâu với $\deg(U) \ge \deg(V)$ và sao cho $\deg(Q_1 U - Q_2 V) < \deg(Q_1 U)$. Hãy đưa ra một thuật toán để tìm một đa thức xâu $Q$ sao cho $\deg(U - QV) < \deg(U)$. (Như vậy nếu ta được cho $U$ và $V$ sao cho $Q_1 U = Q_2 V + R$ và $\deg(R) < \deg(Q_1 U)$, với $Q_1$ và $Q_2$ nào đó, thì có một nghiệm cho các điều kiện này với $Q_1 = 1$.)
  - **b)** Biết rằng $U$ và $V$ là các đa thức xâu với $\deg(V) > \deg(Q_1 U - Q_2 V)$ đối với $Q_1$ và $Q_2$ nào đó, hãy chỉ ra rằng kết quả của phần (a) có thể được cải tiến để tìm một thương $Q$ sao cho $U = QV + R$, $\deg(R) < \deg(V)$. (Đây là kết quả tương tự của (1) cho các đa thức xâu; phần (a) đã chỉ ra rằng ta có thể làm cho $\deg(R) < \deg(U)$, dưới các giả thiết yếu hơn.)
  - **c)** Một *đa thức thuần nhất* (*homogeneous polynomial*) là một đa thức mà tất cả các số hạng của nó đều có cùng bậc (độ dài). Nếu $U_1$, $U_2$, $V_1$, $V_2$ là các đa thức xâu thuần nhất với $U_1 V_1 = U_2 V_2$ và $\deg(V_1) \ge \deg(V_2)$, hãy chỉ ra rằng có một đa thức xâu thuần nhất $U$ sao cho $U_2 = U_1 U$ và $V_1 = U V_2$.
  - **d)** Biết rằng $U$ và $V$ là các đa thức xâu thuần nhất với $UV = VU$, hãy chứng minh rằng có một đa thức xâu thuần nhất $W$ sao cho $U = rW^m$, $V = sW^n$ với các số nguyên $m$, $n$ và các số hữu tỉ $r$, $s$ nào đó. Hãy đưa ra một thuật toán để tính một đa thức $W$ như vậy có bậc lớn nhất có thể. (Thuật toán này rất đáng quan tâm, chẳng hạn, khi $U = \alpha$ và $V = \beta$ là các xâu thỏa mãn $\alpha\beta = \beta\alpha$; khi đó $W$ đơn giản là một xâu $\gamma$. Khi $U = x^m$ và $V = x^n$, nghiệm có bậc lớn nhất là xâu $W = x^{\gcd(m,n)}$, vì vậy thuật toán này bao hàm cả một thuật toán $\gcd$ cho các số nguyên như một trường hợp đặc biệt.)
- ► **18.** $[M24]$ (*Thuật toán Euclid cho các đa thức xâu.*) Giả sử $V_1$ và $V_2$ là các đa thức xâu, không đồng thời bằng không, có một *bội trái chung*. (Điều này có nghĩa là tồn tại các đa thức xâu $U_1$ và $U_2$, không đồng thời bằng không, sao cho $U_1 V_1 = U_2 V_2$.) Mục đích của bài tập này là tìm một thuật toán để tính *ước phải chung lớn nhất* $\operatorname{gcrd}(V_1, V_2)$ và *bội trái chung nhỏ nhất* $\operatorname{lclm}(V_1, V_2)$ của chúng. Các đại lượng sau này được định nghĩa như sau: $\operatorname{gcrd}(V_1, V_2)$ là một ước phải chung của $V_1$ và $V_2$ (tức là $V_1 = W_1 \operatorname{gcrd}(V_1, V_2)$ và $V_2 = W_2 \operatorname{gcrd}(V_1, V_2)$ với $W_1$ và $W_2$ nào đó), và bất kỳ ước phải chung nào của $V_1$ và $V_2$ đều là một ước phải của $\operatorname{gcrd}(V_1, V_2)$; $\operatorname{lclm}(V_1, V_2) = Z_1 V_1 = Z_2 V_2$ với $Z_1$ và $Z_2$ nào đó, và bất kỳ bội trái chung nào của $V_1$ và $V_2$ đều là một bội trái của $\operatorname{lclm}(V_1, V_2)$.

Ví dụ, đặt $U_1 = abbbab + abbab - bbab + ab - 1$, $V_1 = babab + abab + ab - b$; $U_2 = abb + ab - b$, $V_2 = babbabab + bababab + babab + abab - babb - 1$. Khi đó ta có $U_1 V_1 = U_2 V_2 = abbbabbabab + abbabbabab + abbbababab + abbababab - bbabbabab + abbbabab - bbababab + 2abbabab - abbbabb + ababab - abbabb - bbabab - babab + bbabb - abb - ab + b$. Đối với các đa thức xâu này, có thể chứng minh được rằng $\operatorname{gcrd}(V_1, V_2) = ab + 1$, và $\operatorname{lclm}(V_1, V_2) = U_1 V_1$.

Thuật toán chia của bài tập 17 có thể được phát biểu lại như sau: Nếu $V_1$ và $V_2$ là các đa thức xâu, với $V_2 \ne 0$, và nếu $U_1 \ne 0$ và $U_2$ thỏa mãn phương trình $U_1 V_1 = U_2 V_2$, thì tồn tại các đa thức xâu $Q$ và $R$ sao cho

$$V_1 = QV_2 + R, \qquad \text{trong đó } \deg(R) < \deg(V_2).$$

Từ đó dễ dàng suy ra rằng $Q$ và $R$ được xác định một cách duy nhất; chúng không phụ thuộc vào $U_1$ và $U_2$ đã cho. Hơn nữa kết quả có tính đối xứng phải-trái, theo nghĩa là

$$U_2 = U_1 Q + R', \qquad \text{trong đó } \deg(R') = \deg(U_1) - \deg(V_2) + \deg(R) < \deg(U_1).$$

<!-- [Vol. 2 | Book Page 438 | PDF Page 450] -->

Hãy chỉ ra rằng thuật toán chia này có thể được mở rộng thành một thuật toán tính $\operatorname{lclm}(V_1, V_2)$ và $\operatorname{gcrd}(V_1, V_2)$; trên thực tế, thuật toán mở rộng tìm được các đa thức xâu $Z_1$ và $Z_2$ sao cho $Z_1 V_1 + Z_2 V_2 = \operatorname{gcrd}(V_1, V_2)$. [*Gợi ý:* Sử dụng các biến phụ trợ $u_1, u_2, v_1, v_2, w_1, w_2, w'_1, w'_2, z_1, z_2, z'_1, z'_2$, có giá trị là các đa thức xâu; bắt đầu bằng cách đặt $u_1 \leftarrow U_1$, $u_2 \leftarrow U_2$, $v_1 \leftarrow V_1$, $v_2 \leftarrow V_2$, và trong suốt thuật toán luôn duy trì các điều kiện

$$\begin{aligned}
U_1 w_1 + U_2 w_2 &= u_1, & z_1 V_1 + z_2 V_2 &= v_1, \\
U_1 w'_1 + U_2 w'_2 &= u_2, & z'_1 V_1 + z'_2 V_2 &= v_2, \\
u_1 z_1 - u_2 z'_1 &= (-1)^n U_1, \qquad & w_1 v_1 - w'_1 v_2 &= (-1)^n V_1, \\
-u_1 z_2 + u_2 z'_2 &= (-1)^n U_2, \qquad & -w_2 v_1 + w'_2 v_2 &= (-1)^n V_2
\end{aligned}$$

ở vòng lặp thứ $n$. Đây có thể được xem là sự mở rộng "tối hậu" của thuật toán Euclid.]
- **19.** $[M39]$ (*Ước chung của các ma trận vuông.*) Bài tập 18 cho thấy khái niệm ước phải chung lớn nhất có thể mang đầy đủ ý nghĩa khi phép nhân không có tính giao hoán. Hãy chứng minh rằng hai ma trận nguyên cỡ $n \times n$ bất kỳ $A$ và $B$ luôn có một ước ma trận phải chung lớn nhất $D$. [*Đề xuất:* Hãy thiết kế một thuật toán có đầu vào là $A$ và $B$, và đầu ra là các ma trận nguyên $D$, $P$, $Q$, $X$, $Y$, trong đó $A = PD$, $B = QD$, và $D = XA + YB$.] Hãy tìm một ước phải chung lớn nhất của hai ma trận $\bigl(\begin{smallmatrix} 1 & 2 \\ 3 & 4 \end{smallmatrix}\bigr)$ và $\bigl(\begin{smallmatrix} 4 & 3 \\ 2 & 1 \end{smallmatrix}\bigr)$.
- **20.** $[M40]$ Hãy khảo sát độ chính xác của thuật toán Euclid: Có thể nói gì về việc tính ước chung lớn nhất của các đa thức có hệ số là các số dấu phẩy động?
- **21.** $[M25]$ Chứng minh rằng thời gian tính toán mà Thuật toán C cần để tính $\gcd$ của hai đa thức bậc $n$ trên tập số nguyên là $O\bigl(n^4(\log Nn)^2\bigr)$, nếu các hệ số của các đa thức đã cho bị chặn bởi $N$ về giá trị tuyệt đối.
- **22.** $[M23]$ Chứng minh định lý Sturm. [*Gợi ý:* Một số dãy dấu là không thể xảy ra.]
- **23.** $[M22]$ Chứng minh rằng nếu $u(x)$ trong (29) có $\deg(u)$ nghiệm thực, thì ta có $\deg(u_{j+1}) = \deg(u_j) - 1$ với $0 \le j \le k$.
- **24.** $[M21]$ Hãy chỉ ra rằng (19) rút gọn thành (20) và (23) rút gọn thành (24).
- **25.** $[M24]$ (W. S. Brown.) Chứng minh rằng tất cả các đa thức $u_j(x)$ trong (16) với $j \ge 3$ đều là bội của $\gcd\bigl(\ell(u), \ell(v)\bigr)$, và giải thích cách cải tiến Thuật toán C theo đó.
- ► **26.** $[M26]$ Mục đích của bài tập này là đưa ra một kết quả tương tự cho các đa thức của sự kiện các liên phân số với các phần tử nguyên dương cho các xấp xỉ tốt nhất đối với các số thực (bài tập 4.5.3–42).

Giả sử $u(x)$ và $v(x)$ là các đa thức trên một trường, với $\deg(u) > \deg(v)$, và gọi $a_1(x), a_2(x), \dots$ là các đa thức thương khi áp dụng thuật toán Euclid cho $u(x)$ và $v(x)$. Ví dụ, dãy các thương trong (5) và (6) là $9x^2 + 7$, $5x^2 + 5$, $6x^3 + 5x^2 + 6x + 5$, $9x + 12$. Chúng ta muốn chỉ ra rằng các giản phân hội tụ $p_n(x)/q_n(x)$ của liên phân số $/\!/a_1(x), a_2(x), \dots/\!/$ là những "xấp xỉ tốt nhất" có bậc thấp đối với hàm hữu tỉ $v(x)/u(x)$, trong đó ta có $p_n(x) = K_{n-1}\bigl(a_2(x), \dots, a_n(x)\bigr)$ và $q_n(x) = K_n\bigl(a_1(x), \dots, a_n(x)\bigr)$ theo các đa thức continuant của công thức 4.5.3–(4). Theo quy ước, ta đặt $p_0(x) = q_{-1}(x) = 0$, $p_{-1}(x) = q_0(x) = 1$.

Hãy chứng minh rằng nếu $p(x)$ và $q(x)$ là các đa thức sao cho $\deg(q) < \deg(q_n)$ và $\deg(pu - qv) \le \deg(p_{n-1}u - q_{n-1}v)$, với một $n \ge 1$ nào đó, thì $p(x) = c p_{n-1}(x)$ và $q(x) = c q_{n-1}(x)$ với một hằng số $c$ nào đó. Đặc biệt, mỗi $q_n(x)$ là một đa thức "phá kỷ lục" theo nghĩa là không có đa thức khác không $q(x)$ nào có bậc nhỏ hơn có thể làm cho

<!-- [Vol. 2 | Book Page 439 | PDF Page 451] -->

đại lượng $p(x)u(x) - q(x)v(x)$, với bất kỳ đa thức $p(x)$ nào, đạt được một bậc nhỏ bằng bậc của $p_n(x)u(x) - q_n(x)v(x)$.
- **27.** $[M23]$ Hãy đề xuất một cách để tăng tốc phép chia $u(x)$ cho $v(x)$ khi ta biết trước rằng phần dư sẽ bằng không.
