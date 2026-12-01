<!-- [Vol. 1 | Book Page 52 | PDF Page 68] -->

### 1.2.6. Hệ số Nhị thức (Binomial Coefficients)

Các *tổ hợp chập $k$ của $n$ đối tượng* (*combinations of $n$ objects taken $k$ at a time*) là các cách chọn khả dĩ gồm $k$ phần tử khác nhau từ một tập hợp gồm $n$ đối tượng, không phân biệt thứ tự. Các

<!-- [Vol. 1 | Book Page 53 | PDF Page 69] -->

tổ hợp chập ba của năm đối tượng $\{a, b, c, d, e\}$ là

$$abc, \quad abd, \quad abe, \quad acd, \quad ace, \quad ade, \quad bcd, \quad bce, \quad bde, \quad cde. \tag{1}$$

Việc đếm tổng số các tổ hợp chập $k$ ($k$-combinations) của $n$ đối tượng rất đơn giản: Phương trình $(2)$ của mục trước đã cho chúng ta biết rằng có $n(n - 1)\dots(n - k + 1)$ cách chọn $k$ đối tượng đầu tiên cho một hoán vị; và mỗi tổ hợp chập $k$ xuất hiện đúng $k!$ lần trong các cách sắp xếp này, vì mỗi tổ hợp đều xuất hiện trong tất cả các hoán vị của nó. Do đó số các tổ hợp, mà chúng ta ký hiệu là $\binom{n}{k}$, bằng

$$\binom{n}{k} = \frac{n(n - 1)\dots(n - k + 1)}{k(k - 1)\dots(1)}. \tag{2}$$

Ví dụ,

$$\binom{5}{3} = \frac{5 \cdot 4 \cdot 3}{3 \cdot 2 \cdot 1} = 10,$$

đây chính là số tổ hợp mà chúng ta đã tìm thấy trong $(1)$.

Đại lượng $\binom{n}{k}$, đọc là "$n$ chọn $k$" ("$n$ choose $k$"), được gọi là một *hệ số nhị thức* (*binomial coefficient*); những con số này có một số lượng ứng dụng phi thường. Chúng có lẽ là những đại lượng quan trọng nhất đi vào việc phân tích thuật toán, vì vậy độc giả được khuyến khích làm quen thật kỹ với chúng.

Phương trình $(2)$ có thể được dùng để định nghĩa $\binom{n}{k}$ ngay cả khi $n$ không phải là số nguyên. Để chính xác, chúng ta định nghĩa ký hiệu $\binom{r}{k}$ cho mọi số thực $r$ và mọi số nguyên $k$ như sau:

$$\begin{aligned}
\binom{r}{k} &= \frac{r(r - 1)\dots(r - k + 1)}{k(k - 1)\dots(1)} = \frac{r^{\underline{k}}}{k!} = \prod_{j=1}^k \frac{r + 1 - j}{j}, && \text{số nguyên } k \ge 0; \\[6pt]
\binom{r}{k} &= 0, && \text{số nguyên } k < 0.
\end{aligned} \tag{3}$$

Trong các trường hợp đặc biệt ta có

$$\binom{r}{0} = 1, \qquad \binom{r}{1} = r, \qquad \binom{r}{2} = \frac{r(r - 1)}{2}. \tag{4}$$

Bảng 1 đưa ra các giá trị của hệ số nhị thức đối với các giá trị nguyên nhỏ của $r$ và $k$; các giá trị ứng với $0 \le r \le 4$ cần được học thuộc lòng.

Hệ số nhị thức có một lịch sử lâu đời và thú vị. Bảng 1 được gọi là "tam giác Pascal" ("Pascal's triangle") bởi vì nó đã xuất hiện trong chuyên luận *Traité du Triangle Arithmétique* của Blaise Pascal vào năm 1653. Chuyên luận này có ý nghĩa quan trọng vì là một trong những công trình đầu tiên về lý thuyết xác suất, nhưng Pascal không phải là người phát minh ra các hệ số nhị thức (vốn đã được biết đến rộng rãi ở châu Âu vào thời điểm đó). Bảng 1 cũng đã xuất hiện trong chuyên luận *Szu-yüan Yü-chien* (*Tứ nguyên ngọc giám* — "Chiếc gương quý của bốn nguyên tố") của nhà toán học Trung Hoa Chu Thế Kiệt (Shih-Chieh Chu) vào năm 1303, nơi chúng được nói là một phát minh cổ xưa. Cuộc thảo luận chi tiết sớm nhất từng được biết đến về các hệ số nhị thức nằm trong một bản chú giải thế kỷ thứ mười, của Halāyudha, về một tác phẩm kinh điển Ấn Độ cổ đại là *Chandaḥ-sūtra* của Piṅgala. [Xem G. Chakravarti, *Bull. Calcutta Math. Soc.* **24** (1932), 79–88.] Vào khoảng năm 1150, nhà toán học Ấn Độ Bhāskara Āchārya đã đưa ra

<!-- [Vol. 1 | Book Page 54 | PDF Page 70] -->

**Bảng 1**
BẢNG CÁC HỆ SỐ NHỊ THỨC (TAM GIÁC PASCAL)

| $r$ | $\binom{r}{0}$ | $\binom{r}{1}$ | $\binom{r}{2}$ | $\binom{r}{3}$ | $\binom{r}{4}$ | $\binom{r}{5}$ | $\binom{r}{6}$ | $\binom{r}{7}$ | $\binom{r}{8}$ | $\binom{r}{9}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $1$ | $2$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $1$ | $3$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $1$ | $4$ | $6$ | $4$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $1$ | $5$ | $10$ | $10$ | $5$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $6$ | $1$ | $6$ | $15$ | $20$ | $15$ | $6$ | $1$ | $0$ | $0$ | $0$ |
| $7$ | $1$ | $7$ | $21$ | $35$ | $35$ | $21$ | $7$ | $1$ | $0$ | $0$ |
| $8$ | $1$ | $8$ | $28$ | $56$ | $70$ | $56$ | $28$ | $8$ | $1$ | $0$ |
| $9$ | $1$ | $9$ | $36$ | $84$ | $126$ | $126$ | $84$ | $36$ | $9$ | $1$ |

một trình bày rất sáng sủa về các hệ số nhị thức trong cuốn sách *Līlāvatī* của ông, Mục 6, Chương 4. Đối với các giá trị nhỏ của $k$, chúng đã được biết đến sớm hơn nhiều; chúng xuất hiện trong các văn bản Hy Lạp và La Mã với một cách diễn giải hình học (xem Hình 8). Ký hiệu $\binom{r}{k}$ được Andreas von Ettingshausen giới thiệu trong cuốn sách *Die combinatorische Analysis* (Vienna: 1826).

![Hình 8. Diễn giải hình học của \binom{n+2}{3}, n = 4.](../../assets/vol1/fig_01_08_binomial_tetrahedron.png)

Độc giả hẳn đã nhận thấy một số quy luật thú vị trong Bảng 1. Các hệ số nhị thức thỏa mãn đúng nghĩa hàng ngàn đồng nhất thức, và trong nhiều thế kỷ những tính chất đáng kinh ngạc của chúng đã liên tục được khám phá. Trên thực tế, có quá nhiều hệ thức hiện diện đến nỗi khi ai đó tìm ra một đồng nhất thức mới, không còn mấy người cảm thấy hào hứng về nó nữa, ngoại trừ chính người tìm ra nó. Để biến đổi các công thức phát sinh trong việc phân tích thuật toán, kỹ năng xử lý các hệ số nhị thức là điều bắt buộc phải có, và vì thế trong mục này chúng tôi đã cố gắng giải thích một cách đơn giản làm thế nào để thao tác với những con số này. Mark Twain từng thử quy mọi câu chuyện cười về khoảng một tá thể loại nguyên thủy (con gái bác nông dân, bà mẹ vợ, v.v.); chúng ta sẽ cố gắng cô đọng hàng ngàn đồng nhất thức thành một tập hợp nhỏ các phép toán cơ bản mà bằng chúng ta có thể giải quyết hầu hết mọi bài toán liên quan đến hệ số nhị thức mà ta sẽ gặp.

Trong hầu hết các ứng dụng, cả hai số $r$ và $k$ xuất hiện trong $\binom{r}{k}$ đều sẽ là số nguyên, và một số kỹ thuật chúng ta sắp mô tả chỉ áp dụng được trong những trường hợp như vậy. Do đó chúng ta sẽ cẩn thận liệt kê, ở bên phải của mỗi phương trình được đánh số, bất kỳ ràng buộc nào đối với các biến xuất hiện. Ví dụ, Phương trình $(3)$ nêu yêu cầu rằng $k$ là một số nguyên; không có ràng buộc nào đối với $r$. Các đồng nhất thức có ít ràng buộc nhất là những đồng nhất thức hữu ích nhất.

<!-- [Vol. 1 | Book Page 55 | PDF Page 71] -->

Bây giờ chúng ta hãy nghiên cứu các kỹ thuật cơ bản để thao tác trên các hệ số nhị thức:

**A. Biểu diễn bằng giai thừa.** Từ Phương trình $(3)$ ta có ngay lập tức

$$\binom{n}{k} = \frac{n!}{k!\,(n - k)!}, \qquad \text{số nguyên } n \ge \text{số nguyên } k \ge 0. \tag{5}$$

Công thức này cho phép các tổ hợp của giai thừa được biểu diễn dưới dạng các hệ số nhị thức và ngược lại.

**B. Điều kiện đối xứng.** Từ các Phương trình $(3)$ và $(5)$, ta có

$$\binom{n}{k} = \binom{n}{n - k}, \qquad \text{số nguyên } n \ge 0,\text{ số nguyên } k. \tag{6}$$

Công thức này đúng với mọi số nguyên $k$. *Khi $k$ âm hoặc lớn hơn $n$, hệ số nhị thức bằng không* (miễn là $n$ là một số nguyên không âm).

**C. Đưa vào và đưa ra khỏi dấu ngoặc.** Từ định nghĩa $(3)$, ta có

$$\binom{r}{k} = \frac{r}{k}\binom{r - 1}{k - 1}, \qquad \text{số nguyên } k \ne 0. \tag{7}$$

Công thức này rất hữu ích để kết hợp một hệ số nhị thức với các phần khác của một biểu thức. Bằng phép biến đổi sơ cấp ta có các quy tắc

$$k\binom{r}{k} = r\binom{r - 1}{k - 1}, \qquad \frac{1}{r}\binom{r}{k} = \frac{1}{k}\binom{r - 1}{k - 1},$$

quy tắc đầu tiên hợp lệ với mọi số nguyên $k$, và quy tắc thứ hai hợp lệ khi không có phép chia cho không nào được thực hiện. Chúng ta cũng có một hệ thức tương tự:

$$\binom{r}{k} = \frac{r}{r - k}\binom{r - 1}{k}, \qquad \text{số nguyên } k \ne r. \tag{8}$$

Hãy minh họa các phép biến đổi này bằng cách chứng minh Phương trình $(8)$ thông qua việc sử dụng luân phiên các Phương trình $(6)$ và $(7)$:

$$\binom{r}{k} = \binom{r}{r - k} = \frac{r}{r - k}\binom{r - 1}{r - 1 - k} = \frac{r}{r - k}\binom{r - 1}{k}.$$

[*Lưu ý:* Phép suy diễn này chỉ hợp lệ khi $r$ là một số nguyên dương $\ne k$, do các ràng buộc liên quan trong các Phương trình $(6)$ và $(7)$; tuy nhiên Phương trình $(8)$ lại khẳng định là hợp lệ đối với $r \ne k$ *tùy ý*. Điều này có thể được chứng minh theo một cách đơn giản và quan trọng: Chúng ta đã kiểm chứng được rằng

$$r\binom{r - 1}{k} = (r - k)\binom{r}{k}$$

đối với *vô số giá trị của $r$*. Cả hai vế của phương trình này đều là các *đa thức* theo $r$. Một đa thức khác không bậc $n$ chỉ có thể có tối đa $n$ nghiệm phân biệt; vì vậy (bằng phép trừ) *nếu hai đa thức bậc $\le n$ trùng nhau tại $n + 1$ hoặc nhiều hơn các điểm khác nhau, thì hai đa thức đó đồng nhất bằng nhau*. Nguyên lý này có thể được dùng để mở rộng tính hợp lệ của nhiều đồng nhất thức từ các số nguyên sang mọi số thực.]

<!-- [Vol. 1 | Book Page 56 | PDF Page 72] -->

**D. Công thức cộng.** Hệ thức cơ bản

$$\binom{r}{k} = \binom{r - 1}{k} + \binom{r - 1}{k - 1}, \qquad \text{số nguyên } k, \tag{9}$$

hiển nhiên đúng trong Bảng 1 (mỗi giá trị bằng tổng của hai giá trị nằm ngay phía trên và phía trên bên trái nó) và ta có thể dễ dàng kiểm chứng nó trong trường hợp tổng quát từ Phương trình $(3)$. Một cách khác, các Phương trình $(7)$ và $(8)$ cho ta biết rằng

$$r\binom{r - 1}{k} + r\binom{r - 1}{k - 1} = (r - k)\binom{r}{k} + k\binom{r}{k} = r\binom{r}{k}.$$

Phương trình $(9)$ thường hữu ích trong việc thiết lập các chứng minh bằng quy nạp theo $r$, khi $r$ là một số nguyên.

**E. Các công thức lấy tổng.** Áp dụng lặp đi lặp lại $(9)$ cho ta

$$\binom{r}{k} = \binom{r - 1}{k} + \binom{r - 1}{k - 1} = \binom{r - 1}{k} + \binom{r - 2}{k - 1} + \binom{r - 2}{k - 2} = \cdots;$$

hoặc

$$\binom{r}{k} = \binom{r - 1}{k - 1} + \binom{r - 1}{k} = \binom{r - 1}{k - 1} + \binom{r - 2}{k - 1} + \binom{r - 2}{k} = \cdots.$$

Nhờ đó ta được dẫn tới hai công thức lấy tổng quan trọng có thể được biểu diễn như sau:

$$\sum_{k=0}^n \binom{r + k}{k} = \binom{r}{0} + \binom{r + 1}{1} + \dots + \binom{r + n}{n} = \binom{r + n + 1}{n}, \qquad \text{số nguyên } n \ge 0. \tag{10}$$

$$\sum_{k=0}^n \binom{k}{m} = \binom{0}{m} + \binom{1}{m} + \dots + \binom{n}{m} = \binom{n + 1}{m + 1}, \qquad \text{số nguyên } m \ge 0,\text{ số nguyên } n \ge 0. \tag{11}$$

Phương trình $(11)$ có thể dễ dàng được chứng minh bằng quy nạp theo $n$, nhưng thật thú vị khi thấy cách nó cũng có thể được suy ra từ Phương trình $(10)$ với hai lần áp dụng Phương trình $(6)$:

$$\begin{aligned}
\sum_{0 \le k \le n} \binom{k}{m} &= \sum_{0 \le m + k \le n} \binom{m + k}{m} = \sum_{-m \le k < 0} \binom{m + k}{m} + \sum_{0 \le k \le n - m} \binom{m + k}{k} \\
&= 0 + \binom{m + (n - m) + 1}{n - m} = \binom{n + 1}{m + 1},
\end{aligned}$$

giả sử rằng $n \ge m$. Nếu $n < m$, Phương trình $(11)$ là hiển nhiên.

Phương trình $(11)$ xuất hiện rất thường xuyên trong các ứng dụng; trên thực tế, chúng ta đã suy ra các trường hợp đặc biệt của nó trong các mục trước. Ví dụ, khi $m = 1$, ta có người bạn cũ của mình là tổng của một cấp số cộng:

$$\binom{0}{1} + \binom{1}{1} + \dots + \binom{n}{1} = 0 + 1 + \dots + n = \binom{n + 1}{2} = \frac{(n + 1)n}{2}.$$

<!-- [Vol. 1 | Book Page 57 | PDF Page 73] -->

Giả sử rằng chúng ta muốn có một công thức đơn giản cho tổng $1^2 + 2^2 + \dots + n^2$. Điều này có thể đạt được bằng cách nhận xét rằng $k^2 = 2\binom{k}{2} + \binom{k}{1}$; do đó

$$\sum_{k=0}^n k^2 = \sum_{k=0}^n \biggl(2\binom{k}{2} + \binom{k}{1}\biggr) = 2\binom{n + 1}{3} + \binom{n + 1}{2}.$$

Và đáp số này, thu được dưới dạng các hệ số nhị thức, có thể được đưa trở lại ký hiệu đa thức nếu muốn:

$$1^2 + 2^2 + \dots + n^2 = 2\frac{(n + 1)n(n - 1)}{6} + \frac{(n + 1)n}{2} = \tfrac{1}{3}n(n + \tfrac{1}{2})(n + 1). \tag{12}$$

Tổng $1^3 + 2^3 + \dots + n^3$ có thể thu được theo cách tương tự; *mọi* đa thức $a_0 + a_1 k + a_2 k^2 + \dots + a_m k^m$ đều có thể được biểu diễn dưới dạng $b_0\binom{k}{0} + b_1\binom{k}{1} + \dots + b_m\binom{k}{m}$ với các hệ số $b_0, \dots, b_m$ được chọn phù hợp. Chúng ta sẽ quay lại chủ đề này sau.

**F. Định lý nhị thức.** Tất nhiên, định lý nhị thức (binomial theorem) là một trong những công cụ chủ lực của chúng ta:

$$(x + y)^r = \sum_k \binom{r}{k} x^k y^{r-k}, \qquad \text{số nguyên } r \ge 0. \tag{13}$$

Ví dụ, $(x + y)^4 = x^4 + 4x^3y + 6x^2y^2 + 4xy^3 + y^4$. (Cuối cùng chúng ta đã có thể lý giải cái tên "hệ số nhị thức" cho các số $\binom{r}{k}$.)

Điều quan trọng cần lưu ý là chúng ta đã viết $\sum_k$ trong Phương trình $(13)$, thay vì $\sum_{k=0}^r$ như có thể được kỳ vọng. Nếu không có ràng buộc nào được đặt lên $k$, chúng ta đang lấy tổng trên *mọi* số nguyên, $-\infty < k < +\infty$; nhưng hai ký hiệu này hoàn toàn tương đương trong trường hợp này, bởi vì các số hạng trong Phương trình $(13)$ đều bằng không khi $k < 0$ hoặc $k > r$. Dạng đơn giản hơn $\sum_k$ đáng được ưu tiên hơn, vì mọi phép biến đổi với các tổng đều đơn giản hơn khi điều kiện lấy tổng đơn giản hơn. Chúng ta tiết kiệm được rất nhiều công sức tẻ nhạt nếu không cần phải theo dõi cận dưới và/hoặc cận trên của phép lấy tổng, vì vậy các cận nên được để trống bất cứ khi nào có thể. Ký hiệu của chúng ta còn có một ưu điểm khác nữa: Nếu $r$ không phải là một số nguyên không âm, Phương trình $(13)$ trở thành một tổng *vô hạn*, và *định lý nhị thức* của giải tích phát biểu rằng *Phương trình $(13)$ hợp lệ với mọi $r$, nếu $|x/y| < 1$*.

Cần lưu ý rằng công thức $(13)$ cho ta

$$0^0 = 1. \tag{14}$$

Chúng ta sẽ sử dụng quy ước này một cách nhất quán.

Trường hợp đặc biệt $y = 1$ trong Phương trình $(13)$ quan trọng đến mức chúng ta phát biểu riêng nó:

$$\sum_k \binom{r}{k} x^k = (1 + x)^r, \qquad \text{số nguyên } r \ge 0 \text{ hoặc } |x| < 1. \tag{15}$$

Việc khám phá ra định lý nhị thức đã được Isaac Newton công bố trong các bức thư gửi Oldenburg vào ngày 13 tháng 6 năm 1676 và ngày 24 tháng 10 năm 1676. [Xem D. Struik, *Source Book in Mathematics* (Harvard Univ. Press, 1969), 284–291.] Nhưng dường như ông không có một chứng minh thực sự nào cho công thức đó; vào thời điểm ấy sự cần thiết của việc chứng minh chặt chẽ vẫn chưa được nhận thức đầy đủ. Nỗ lực chứng minh đầu tiên được L. Euler đưa ra

<!-- [Vol. 1 | Book Page 58 | PDF Page 74] -->

vào năm 1774, mặc dù nỗ lực của ông chưa hoàn chỉnh. Cuối cùng, C. F. Gauss đã đưa ra chứng minh thực sự đầu tiên vào năm 1812. Trên thực tế, công trình của Gauss đánh dấu lần đầu tiên *bất cứ điều gì* về tổng vô hạn được chứng minh một cách thỏa đáng.

Đầu thế kỷ mười chín, N. H. Abel đã tìm ra một tổng quát hóa đáng ngạc nhiên của công thức nhị thức $(13)$:

$$(x + y)^n = \sum_k \binom{n}{k} x(x - kz)^{k-1}(y + kz)^{n-k}, \qquad \text{số nguyên } n \ge 0,\; x \ne 0. \tag{16}$$

Đây là một đồng nhất thức theo *ba* biến, $x$, $y$, và $z$ (xem các bài tập từ 50 đến 52). Abel đã công bố và chứng minh công thức này trong Tập 1 của tạp chí chẳng bao lâu sau trở nên nổi tiếng của A. L. Crelle là *Journal für die reine und angewandte Mathematik* (1826), trang 159–160. Thật thú vị khi lưu ý rằng Abel đã đóng góp nhiều bài báo khác trong cùng Tập 1 đó, bao gồm các chuyên khảo nổi tiếng của ông về tính không giải được bằng căn thức của các phương trình đại số bậc từ 5 trở lên, và về định lý nhị thức. Xem H. W. Gould, *AMM* **69** (1962), 572, để biết một số tài liệu tham khảo cho Phương trình $(16)$.

**G. Đổi dấu chỉ số trên.** Đồng nhất thức cơ bản

$$\binom{r}{k} = (-1)^k \binom{k - r - 1}{k}, \qquad \text{số nguyên } k, \tag{17}$$

suy ra ngay lập tức từ định nghĩa $(3)$ khi mỗi thừa số ở tử số được đổi dấu. Đây thường là một phép biến đổi hữu ích trên chỉ số trên.

Một hệ quả dễ dàng của Phương trình $(17)$ là công thức lấy tổng

$$\sum_{k \le n} \binom{r}{k}(-1)^k = \binom{r}{0} - \binom{r}{1} + \dots + (-1)^n \binom{r}{n} = (-1)^n \binom{r - 1}{n}, \qquad \text{số nguyên } n. \tag{18}$$

Đồng nhất thức này có thể được chứng minh bằng quy nạp nhờ sử dụng Phương trình $(9)$, nhưng ta có thể dùng trực tiếp các Phương trình $(17)$ và $(10)$:

$$\sum_{k \le n} \binom{r}{k}(-1)^k = \sum_{k \le n} \binom{k - r - 1}{k} = \binom{-r + n}{n} = (-1)^n \binom{r - 1}{n}.$$

Một ứng dụng quan trọng khác của Phương trình $(17)$ có thể được thực hiện khi $r$ là một số nguyên:

$$\binom{n}{m} = (-1)^{n-m} \binom{-(m + 1)}{n - m}, \qquad \text{số nguyên } n \ge 0,\text{ số nguyên } m. \tag{19}$$

(Đặt $r = n$ và $k = n - m$ trong Phương trình $(17)$ và dùng $(6)$.) Chúng ta đã chuyển $n$ từ vị trí phía trên xuống vị trí phía dưới.

**H. Rút gọn các tích.** Khi các tích của những hệ số nhị thức xuất hiện, chúng thường có thể được biểu diễn lại theo một vài cách khác nhau bằng cách khai triển ra giai thừa rồi gộp lại nhờ sử dụng Phương trình $(5)$. Ví dụ,

$$\binom{r}{m}\binom{m}{k} = \binom{r}{k}\binom{r - k}{m - k}, \qquad \text{số nguyên } m,\quad \text{số nguyên } k. \tag{20}$$

<!-- [Vol. 1 | Book Page 59 | PDF Page 75] -->

Chỉ cần chứng minh Phương trình $(20)$ khi $r$ là một số nguyên $\ge m$ (xem nhận xét sau Phương trình $(8)$), và khi $0 \le k \le m$ là đủ. Khi đó

$$\binom{r}{m}\binom{m}{k} = \frac{r!\,m!}{m!\,(r - m)!\,k!\,(m - k)!} = \frac{r!\,(r - k)!}{k!\,(r - k)!\,(m - k)!\,(r - m)!} = \binom{r}{k}\binom{r - k}{m - k}.$$

Phương trình $(20)$ rất hữu ích khi một chỉ số (cụ thể là $m$) xuất hiện ở cả vị trí phía trên lẫn vị trí phía dưới, và ta muốn nó chỉ xuất hiện ở một nơi thay vì hai nơi. Lưu ý rằng Phương trình $(7)$ chính là trường hợp đặc biệt của Phương trình $(20)$ khi $k = 1$.

**I. Tổng của các tích.** Để hoàn thiện bộ công cụ biến đổi hệ số nhị thức của mình, chúng tôi trình bày các đồng nhất thức rất tổng quát sau đây, vốn được chứng minh trong phần bài tập ở cuối mục này. Các công thức này chỉ ra cách lấy tổng trên một tích của hai hệ số nhị thức, xét các vị trí khác nhau mà biến chạy $k$ có thể xuất hiện:

$$\sum_k \binom{r}{k}\binom{s}{n - k} = \binom{r + s}{n}, \qquad \text{số nguyên } n. \tag{21}$$

$$\sum_k \binom{r}{m + k}\binom{s}{n + k} = \binom{r + s}{r - m + n}, \qquad \text{số nguyên } m,\text{ số nguyên } n,\text{ số nguyên } r \ge 0. \tag{22}$$

$$\sum_k \binom{r}{k}\binom{s + k}{n}(-1)^{r-k} = \binom{s}{n - r}, \qquad \text{số nguyên } n,\text{ số nguyên } r \ge 0. \tag{23}$$

$$\sum_{k=0}^r \binom{r - k}{m}\binom{s}{k - t}(-1)^{k-t} = \binom{r - t - s}{r - t - m}, \qquad \text{số nguyên } t \ge 0,\text{ số nguyên } r \ge 0,\text{ số nguyên } m \ge 0. \tag{24}$$

$$\sum_{k=0}^r \binom{r - k}{m}\binom{s + k}{n} = \binom{r + s + 1}{m + n + 1}, \qquad \text{số nguyên } n \ge \text{số nguyên } s \ge 0,\text{ số nguyên } m \ge 0,\text{ số nguyên } r \ge 0. \tag{25}$$

$$\sum_{k \ge 0} \binom{r - tk}{k}\binom{s - t(n - k)}{n - k}\frac{r}{r - tk} = \binom{r + s - tn}{n}, \qquad \text{số nguyên } n. \tag{26}$$

Trong số các đồng nhất thức này, Phương trình $(21)$ vượt trội là phương trình quan trọng nhất, và nó cần được học thuộc lòng. Một cách để nhớ nó là diễn giải vế phải như số cách chọn ra $n$ người từ $r$ người đàn ông và $s$ người phụ nữ; mỗi số hạng ở vế trái là số cách chọn ra $k$ người đàn ông và $n - k$ người phụ nữ. Phương trình $(21)$ thường được gọi là tích chập Vandermonde (Vandermonde's convolution), vì A. Vandermonde đã công bố nó trong *Mém. Acad. Roy. Sciences Paris* (1772), 489–498. Tuy nhiên, nó đã xuất hiện từ trước đó trong chuyên luận năm 1303 của Chu Thế Kiệt được nhắc tới ở trên [xem J. Needham, *Science and Civilization in China* **3** (Cambridge University Press, 1959), 138–139].

<!-- [Vol. 1 | Book Page 60 | PDF Page 76] -->

Nếu $r = tk$ trong Phương trình $(26)$, ta tránh được mẫu số bằng không bằng cách giản ước với một thừa số ở tử số; do đó Phương trình $(26)$ là một đồng nhất thức đa thức theo các biến $r$, $s$, $t$. Hiển nhiên Phương trình $(21)$ là một trường hợp đặc biệt của Phương trình $(26)$ với $t = 0$.

Chúng ta nên chỉ ra một cách sử dụng không mấy hiển nhiên của các Phương trình $(23)$ và $(25)$: Thường sẽ rất hữu ích nếu thay thế hệ số nhị thức đơn giản ở vế phải bằng biểu thức phức tạp hơn ở vế trái, đổi thứ tự lấy tổng, rồi rút gọn. Ta có thể xem các vế trái như những khai triển của

$$\binom{s}{n + a} \quad\text{theo}\quad \binom{s + k}{n}.$$

Công thức $(23)$ được dùng cho $a$ âm, công thức $(25)$ cho $a$ dương.

Điều này khép lại việc nghiên cứu về "hệ-số-nhị-thức-học" (binomial-coefficientology) của chúng ta. Độc giả được khuyên nên học thật kỹ đặc biệt là các Phương trình $(5)$, $(6)$, $(7)$, $(9)$, $(13)$, $(17)$, $(20)$, và $(21)$ — hãy đóng khung chúng bằng chiếc bút dạ quang yêu thích của bạn!

Với tất cả những phương pháp này trong tay, chúng ta sẽ có thể giải quyết hầu hết mọi bài toán bắt gặp, theo ít nhất ba cách khác nhau. Các ví dụ sau đây minh họa những kỹ thuật đó.

**Ví dụ 1.** Khi $r$ là một số nguyên dương, giá trị của $\sum_k \binom{r}{k}\binom{s}{k}k$ là bao nhiêu?

*Lời giải.* Công thức $(7)$ rất hữu ích để khử thừa số $k$ ở bên ngoài:

$$\sum_k \binom{r}{k}\binom{s}{k}k = \sum_k \binom{r}{k}\binom{s - 1}{k - 1}s = s\sum_k \binom{r}{k}\binom{s - 1}{k - 1}.$$

Bây giờ công thức $(22)$ áp dụng được, với $n = -1$. Do đó đáp số là

$$\sum_k \binom{r}{k}\binom{s}{k}k = \binom{r + s - 1}{r - 1}s, \qquad \text{số nguyên } r \ge 0.$$

**Ví dụ 2.** Giá trị của $\sum_k \binom{n + k}{2k}\binom{2k}{k}\frac{(-1)^k}{k + 1}$ là bao nhiêu, nếu $n$ là một số nguyên không âm?

*Lời giải.* Bài toán này khó nhằn hơn; chỉ số lấy tổng $k$ xuất hiện ở tận sáu chỗ! Trước hết ta áp dụng Phương trình $(20)$, và thu được

$$\sum_k \binom{n + k}{k}\binom{n}{k}\frac{(-1)^k}{k + 1}.$$

Giờ đây chúng ta có thể thở phào nhẹ nhõm hơn, vì một số đặc điểm đáng gờm của công thức ban đầu đã biến mất. Bước tiếp theo hẳn là hiển nhiên; ta áp dụng Phương trình $(7)$ theo cách tương tự như kỹ thuật đã dùng trong Ví dụ 1:

$$\sum_k \binom{n + k}{k}\binom{n + 1}{k + 1}\frac{(-1)^k}{n + 1}. \tag{27}$$

Tốt lắm, thêm một chữ $k$ nữa đã biến mất. Tại thời điểm này có hai hướng tấn công hứa hẹn ngang nhau. Ta có thể thay $\binom{n + k}{k}$ bằng $\binom{n + k}{n}$, giả sử rằng $k \ge 0$, và

<!-- [Vol. 1 | Book Page 61 | PDF Page 77] -->

tính tổng bằng Phương trình $(23)$:

$$\begin{aligned}
\sum_{k \ge 0} \binom{n + k}{n}\binom{n + 1}{k + 1}\frac{(-1)^k}{n + 1} &= -\frac{1}{n + 1}\sum_{k \ge 1} \binom{n - 1 + k}{n}\binom{n + 1}{k}(-1)^k \\
&= -\frac{1}{n + 1}\sum_{k \ge 0} \binom{n - 1 + k}{n}\binom{n + 1}{k}(-1)^k + \frac{1}{n + 1}\binom{n - 1}{n} \\
&= -\frac{1}{n + 1}(-1)^{n+1}\binom{n - 1}{-1} + \frac{1}{n + 1}\binom{n - 1}{n} = \frac{1}{n + 1}\binom{n - 1}{n}.
\end{aligned}$$

Hệ số nhị thức $\binom{n - 1}{n}$ bằng không ngoại trừ khi $n = 0$, trong trường hợp đó nó bằng một. Vì vậy ta có thể phát biểu một cách thuận tiện đáp số cho bài toán của mình là $[n = 0]$, sử dụng quy ước Iverson (Phương trình 1.2.3–(16)), hoặc là $\delta_{n0}$, sử dụng delta Kronecker (Phương trình 1.2.3–(19)).

Một cách khác để đi tiếp từ Phương trình $(27)$ là sử dụng Phương trình $(17)$, thu được

$$\sum_k \binom{-(n + 1)}{k}\binom{n + 1}{k + 1}\frac{1}{n + 1}.$$

Bây giờ ta có thể áp dụng Phương trình $(22)$, mang lại tổng

$$\binom{n + 1 - (n + 1)}{n + 1 - 1 + 0} = \binom{0}{n}\frac{1}{n + 1}.$$

Một lần nữa chúng ta lại suy ra được đáp số:

$$\sum_k \binom{n + k}{2k}\binom{2k}{k}\frac{(-1)^k}{k + 1} = \delta_{n0}, \qquad \text{số nguyên } n \ge 0. \tag{28}$$

**Ví dụ 3.** Giá trị của $\sum_k \binom{n + k}{m + 2k}\binom{2k}{k}\frac{(-1)^k}{k + 1}$ là bao nhiêu, đối với các số nguyên dương $m$ và $n$?

*Lời giải.* Nếu $m$ bằng không, chúng ta sẽ có cùng công thức để làm việc như trong Ví dụ 2. Tuy nhiên, sự hiện diện của $m$ có nghĩa là ta thậm chí không thể bắt đầu sử dụng phương pháp của lời giải trước, vì bước đầu tiên ở đó là dùng Phương trình $(20)$ — vốn không còn áp dụng được nữa. Trong tình huống này, việc làm phức tạp hóa mọi thứ hơn nữa bằng cách thay thế hệ số không mong muốn $\binom{n + k}{m + 2k}$ bởi một tổng các số hạng có dạng $\binom{x + k}{2k}$ lại rất đáng công, vì bài toán của chúng ta khi đó sẽ trở thành một tổng của những bài toán mà ta đã biết cách giải. Theo đó, ta sử dụng Phương trình $(25)$ với

$$r = n + k - 1, \qquad m = 2k, \qquad s = 0, \qquad n = m - 1,$$

và ta có

$$\sum_k \sum_{0 \le j \le n + k - 1} \binom{n + k - 1 - j}{2k}\binom{2k}{k}\binom{j}{m - 1}\frac{(-1)^k}{k + 1}. \tag{29}$$

<!-- [Vol. 1 | Book Page 62 | PDF Page 78] -->

Chúng ta muốn thực hiện phép lấy tổng theo $k$ trước; nhưng việc đổi thứ tự lấy tổng đòi hỏi ta phải lấy tổng trên các giá trị của $k$ thỏa mãn $\ge 0$ và $\ge j - n + 1$. Thật không may, điều kiện thứ hai làm nảy sinh vấn đề, bởi vì ta *không* biết tổng cần tìm nếu $j \ge n$. Tuy nhiên, hãy cứu vãn tình thế bằng cách nhận xét rằng các số hạng của $(29)$ đều bằng không khi $n \le j \le n + k - 1$. Điều kiện này kéo theo $k \ge 1$; do đó $0 \le n + k - 1 - j \le k - 1 < 2k$, và hệ số nhị thức đầu tiên trong $(29)$ sẽ triệt tiêu. Vì thế ta có thể thay thế điều kiện trên tổng thứ hai bằng $0 \le j < n$, và việc đổi thứ tự lấy tổng trở nên dễ dàng theo đúng quy trình. Lấy tổng theo $k$ bằng Phương trình $(28)$ bây giờ cho ta

$$\sum_{0 \le j < n} \binom{j}{m - 1}\delta_{(n - 1 - j)0},$$

và tất cả các số hạng đều bằng không ngoại trừ khi $j = n - 1$. Do đó đáp số cuối cùng của chúng ta là

$$\binom{n - 1}{m - 1}.$$

Lời giải cho bài toán này khá phức tạp, nhưng không thực sự bí hiểm; có một lý do chính đáng cho từng bước một. Phép suy diễn này cần được nghiên cứu kỹ lưỡng vì nó minh họa một số thao tác tinh tế với các điều kiện trong phương trình của chúng ta. Tuy nhiên, thực ra có một cách tốt hơn để tấn công bài toán này; xin nhường lại cho độc giả tìm ra cách biến đổi tổng đã cho sao cho áp dụng được Phương trình $(26)$ (xem bài tập 30).

**Ví dụ 4.** Chứng minh rằng

$$\sum_k A_k(r, t) A_{n-k}(s, t) = A_n(r + s, t), \qquad \text{số nguyên } n \ge 0, \tag{30}$$

trong đó $A_n(x, t)$ là đa thức bậc $n$ theo $x$ thỏa mãn

$$A_n(x, t) = \binom{x - nt}{n}\frac{x}{x - nt}, \qquad \text{với } x \ne nt.$$

*Lời giải.* Ta có thể giả sử rằng $r \ne kt \ne s$ với $0 \le k \le n$, vì cả hai vế của $(30)$ đều là các đa thức theo $r$, $s$, $t$. Bài toán của chúng ta là tính

$$\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{r}{r - kt}\frac{s}{s - (n - k)t},$$

mà nhìn qua còn có vẻ tệ hơn nhiều so với những bài toán khủng khiếp trước đó của chúng ta! Tuy nhiên, hãy chú ý đến sự tương đồng mạnh mẽ với Phương trình $(26)$, và cũng lưu ý trường hợp $t = 0$.

Chúng ta dễ bị cám dỗ đổi

$$\binom{r - kt}{k}\frac{r}{r - kt} \qquad\text{thành}\qquad \binom{r - kt - 1}{k - 1}\frac{r}{k},$$

ngoại trừ việc biểu thức sau có xu hướng làm mất đi sự tương tự với Phương trình $(26)$ và nó thất bại khi $k = 0$. Một cách tốt hơn để tiến hành là sử dụng kỹ thuật *phân thức tối giản* (*partial fractions*),

<!-- [Vol. 1 | Book Page 63 | PDF Page 79] -->

nhờ đó một phân thức với mẫu số phức tạp thường có thể được thay thế bằng một tổng các phân thức với mẫu số đơn giản hơn. Thực vậy, ta có

$$\frac{1}{r - kt}\frac{1}{s - (n - k)t} = \frac{1}{r + s - nt}\biggl(\frac{1}{r - kt} + \frac{1}{s - (n - k)t}\biggr).$$

Đưa đẳng thức này vào tổng của chúng ta, ta nhận được

$$\begin{aligned}
&\frac{s}{r + s - nt}\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{r}{r - kt} \\
&\qquad\qquad {} + \frac{r}{r + s - nt}\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{s}{s - (n - k)t},
\end{aligned}$$

và Phương trình $(26)$ tính được cả hai công thức này nếu ta đổi $k$ thành $n - k$ ở tổng thứ hai; kết quả mong muốn suy ra ngay lập tức. Các đồng nhất thức $(26)$ và $(30)$ là của H. A. Rothe, *Formulæ de Serierum Reversione* (Leipzig: 1793); các trường hợp đặc biệt của những công thức này vẫn thường xuyên được "tái khám phá". Để biết lịch sử thú vị của các đồng nhất thức này cùng một số tổng quát hóa, xem H. W. Gould và J. Kaucký, *Journal of Combinatorial Theory* **1** (1966), 233–248.

**Ví dụ 5.** Xác định giá trị của $a_0, a_1, a_2, \dots$ sao cho

$$n! = a_0 + a_1 n + a_2 n(n - 1) + a_3 n(n - 1)(n - 2) + \cdots \tag{31}$$

đối với mọi số nguyên không âm $n$.

*Lời giải.* Phương trình 1.2.5–(11), vốn được trình bày không kèm chứng minh ở mục trước, cho ta đáp số. Hãy giả vờ rằng chúng ta chưa biết nó. Rõ ràng là bài toán có nghiệm, vì ta có thể đặt $n = 0$ và xác định $a_0$, sau đó đặt $n = 1$ và xác định $a_1$, v.v.

Trước hết chúng ta muốn viết Phương trình $(31)$ theo các hệ số nhị thức:

$$n! = \sum_k \binom{n}{k} k!\,a_k. \tag{32}$$

Bài toán giải các phương trình ẩn như thế này để tìm $a_k$ được gọi là *bài toán nghịch đảo* (*inversion problem*), và kỹ thuật chúng ta sắp sử dụng cũng áp dụng được cho các bài toán tương tự.

Ý tưởng dựa trên trường hợp đặc biệt $s = 0$ của Phương trình $(23)$:

$$\sum_k \binom{r}{k}\binom{k}{n}(-1)^{r-k} = \binom{0}{n - r} = \delta_{nr}, \qquad \text{số nguyên } n,\text{ số nguyên } r \ge 0. \tag{33}$$

Tầm quan trọng của công thức này nằm ở chỗ khi $n \ne r$, tổng bằng không; điều này cho phép ta giải bài toán của mình vì rất nhiều số hạng triệt tiêu lẫn nhau giống như trong Ví dụ 3:

$$\begin{aligned}
\sum_n n!\binom{m}{n}(-1)^{m-n} &= \sum_n \sum_k \binom{n}{k} k!\,a_k \binom{m}{n}(-1)^{m-n} \\
&= \sum_k k!\,a_k \sum_n \binom{n}{k}\binom{m}{n}(-1)^{m-n} \\
&= \sum_k k!\,a_k \delta_{km} = m!\,a_m.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 64 | PDF Page 80] -->

Hãy chú ý cách chúng ta có thể thu được một phương trình trong đó chỉ một giá trị $a_m$ duy nhất xuất hiện, bằng cách cộng lại các bội thích hợp của Phương trình $(32)$ ứng với $n = 0, 1, \dots$. Bây giờ ta có

$$a_m = \sum_{n \ge 0} (-1)^{m-n} \frac{n!}{m!}\binom{m}{n} = \sum_{0 \le n \le m} \frac{(-1)^{m-n}}{(m - n)!} = \sum_{0 \le n \le m} \frac{(-1)^n}{n!}.$$

Điều này hoàn tất lời giải cho Ví dụ 5. Bây giờ chúng ta hãy xem xét kỹ hơn các hệ quả của Phương trình $(33)$: Khi $r$ và $m$ là các số nguyên không âm ta có

$$\sum_k \binom{r}{k}(-1)^{r-k}\biggl(c_0\binom{k}{0} + c_1\binom{k}{1} + \dots + c_m\binom{k}{m}\biggr) = c_r,$$

vì các số hạng khác đều triệt tiêu sau khi lấy tổng. Bằng cách chọn thích hợp các hệ số $c_i$, ta có thể biểu diễn *bất kỳ* đa thức nào theo $k$ dưới dạng một tổng các hệ số nhị thức với chỉ số trên $k$. Do đó ta tìm thấy rằng

$$\sum_k \binom{r}{k}(-1)^{r-k}(b_0 + b_1 k + \dots + b_r k^r) = r!\,b_r, \qquad \text{số nguyên } r \ge 0, \tag{34}$$

trong đó $b_0 + \dots + b_r k^r$ biểu thị bất kỳ đa thức nào có bậc từ $r$ trở xuống. (Công thức này sẽ chẳng gây ngạc nhiên lớn cho các sinh viên ngành giải tích số, vì $\sum_k \binom{r}{k}(-1)^{r-k} f(x + k)$ chính là "sai phân cấp $r$" của hàm $f(x)$.)

Sử dụng Phương trình $(34)$, ta có thể thu được ngay lập tức nhiều hệ thức khác mà thoạt nhìn có vẻ phức tạp và thường được chứng minh rất dài dòng, chẳng hạn như

$$\sum_k \binom{r}{k}\binom{s - kt}{r}(-1)^k = t^r, \qquad \text{số nguyên } r \ge 0. \tag{35}$$

Thông lệ trong các sách giáo khoa như cuốn này là đưa ra thật nhiều ví dụ ấn tượng về các mẹo hay, v.v., nhưng chẳng bao giờ đả động tới những bài toán trông có vẻ đơn giản mà tại đó các kỹ thuật đều thất bại. Những ví dụ trên có thể đã tạo ấn tượng rằng mọi thứ đều khả thi với các hệ số nhị thức; tuy nhiên, cần phải nhắc tới rằng bất chấp các Phương trình $(10)$, $(11)$, và $(18)$, dường như không có công thức đơn giản nào cho tổng tương tự

$$\sum_{k=0}^n \binom{m}{k} = \binom{m}{0} + \binom{m}{1} + \dots + \binom{m}{n}, \tag{36}$$

khi $n < m$. (Đối với $n = m$ đáp số rất đơn giản; nó là gì? Xem bài tập 36.)

Mặt khác, tổng này thực sự có dạng đóng như một hàm theo $n$ khi $m$ là một số nguyên âm cụ thể; ví dụ,

$$\sum_{k=0}^n \binom{-2}{k} = (-1)^n \biggl\lceil \frac{n + 1}{2} \biggr\rceil. \tag{37}$$

Cũng có một công thức đơn giản

$$\sum_{k=0}^n \binom{m}{k}\biggl(k - \frac{m}{2}\biggr) = -\frac{m}{2}\binom{m - 1}{n} \tag{38}$$

cho một tổng mà trông có vẻ như đáng lẽ phải khó hơn chứ không phải dễ hơn.

<!-- [Vol. 1 | Book Page 65 | PDF Page 81] -->

Làm sao chúng ta có thể quyết định khi nào nên dừng làm việc trên một tổng cứ kháng cự lại việc rút gọn? May thay, hiện nay đã có một cách tốt để trả lời câu hỏi đó trong nhiều trường hợp quan trọng: Một thuật toán của R. W. Gosper và D. Zeilberger sẽ khám phá ra các dạng đóng chứa hệ số nhị thức khi chúng tồn tại, và sẽ chứng minh tính bất khả khi chúng không tồn tại. Thuật toán Gosper–Zeilberger nằm ngoài phạm vi của cuốn sách này, nhưng nó được giải thích trong *CMath* §5.8. Xem thêm cuốn sách $A = B$ của Petkovšek, Wilf, và Zeilberger (Wellesley, Mass.: A. K. Peters, 1996).

Công cụ chủ đạo để xử lý các tổng của hệ số nhị thức một cách có hệ thống và cơ giới là khai thác các tính chất của *hàm siêu bội* (*hypergeometric functions*), vốn là các chuỗi vô hạn được định nghĩa như sau theo các lũy thừa giai thừa tăng:

$$F\biggl(\begin{matrix} a_1, \dots, a_m \\ b_1, \dots, b_n \end{matrix} \;\Big|\; z\biggr) = \sum_{k \ge 0} \frac{a_1^{\overline{k}} \dots a_m^{\overline{k}}}{b_1^{\overline{k}} \dots b_n^{\overline{k}}} \frac{z^k}{k!}. \tag{39}$$

Một phần giới thiệu về những hàm quan trọng này có thể được tìm thấy trong các Mục 5.5 và 5.6 của *CMath*. Xem thêm J. Dutka, *Archive for History of Exact Sciences* **31** (1984), 15–34, để biết các tài liệu tham khảo lịch sử.

Khái niệm hệ số nhị thức có một số tổng quát hóa quan trọng mà chúng ta nên thảo luận ngắn gọn. Trước hết, ta có thể xét các giá trị thực tùy ý của chỉ số dưới $k$ trong $\binom{r}{k}$; xem các bài tập từ 40 đến 45. Chúng ta cũng có tổng quát hóa

$$\binom{r}{k}_q = \frac{(1 - q^r)(1 - q^{r-1})\dots(1 - q^{r-k+1})}{(1 - q^k)(1 - q^{k-1})\dots(1 - q^1)}, \tag{40}$$

trở thành hệ số nhị thức thông thường $\binom{r}{k}_1 = \binom{r}{k}$ khi $q$ tiến tới giá trị giới hạn $1$; điều này có thể thấy bằng cách chia mỗi thừa số ở tử số và mẫu số cho $1 - q$. Các tính chất cơ bản của những "hệ số $q$-nhị thức" ("$q$-nomial coefficients") như vậy được thảo luận trong bài tập 58.

Tuy nhiên, đối với mục đích của chúng ta, tổng quát hóa quan trọng nhất là *hệ số đa thức* (*multinomial coefficient*)

$$\binom{k_1 + k_2 + \dots + k_m}{k_1, k_2, \dots, k_m} = \frac{(k_1 + k_2 + \dots + k_m)!}{k_1!\,k_2!\dots k_m!}, \qquad \text{số nguyên } k_i \ge 0. \tag{41}$$

Tính chất chủ yếu của các hệ số đa thức là tổng quát hóa của Phương trình $(13)$:

$$(x_1 + x_2 + \dots + x_m)^n = \sum_{k_1 + k_2 + \dots + k_m = n} \binom{n}{k_1, k_2, \dots, k_m} x_1^{k_1} x_2^{k_2} \dots x_m^{k_m}. \tag{42}$$

Điều quan trọng cần nhận xét là bất kỳ hệ số đa thức nào cũng có thể được biểu diễn theo các hệ số nhị thức:

$$\binom{k_1 + k_2 + \dots + k_m}{k_1, k_2, \dots, k_m} = \binom{k_1 + k_2}{k_1}\binom{k_1 + k_2 + k_3}{k_1 + k_2}\dots\binom{k_1 + k_2 + \dots + k_m}{k_1 + \dots + k_{m-1}}, \tag{43}$$

vì vậy ta có thể áp dụng các kỹ thuật mà ta đã biết để biến đổi các hệ số nhị thức. Cả hai vế của Phương trình $(20)$ đều là hệ số tam thức (trinomial coefficient)

$$\binom{r}{k,\, m - k,\, r - m}.$$

<!-- [Vol. 1 | Book Page 66 | PDF Page 82] -->

**Bảng 2**
SỐ STIRLING THUỘC CẢ HAI LOẠI

| $n$ | $\left[\begin{matrix} n \\ 0 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 1 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 2 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 3 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 4 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 5 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 6 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 7 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 8 \end{matrix}\right]$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $0$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $0$ | $2$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $0$ | $6$ | $11$ | $6$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $0$ | $24$ | $50$ | $35$ | $10$ | $1$ | $0$ | $0$ | $0$ |
| $6$ | $0$ | $120$ | $274$ | $225$ | $85$ | $15$ | $1$ | $0$ | $0$ |
| $7$ | $0$ | $720$ | $1764$ | $1624$ | $735$ | $175$ | $21$ | $1$ | $0$ |
| $8$ | $0$ | $5040$ | $13068$ | $13132$ | $6769$ | $1960$ | $322$ | $28$ | $1$ |

| $n$ | $\left\{\begin{matrix} n \\ 0 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 1 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 2 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 3 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 4 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 5 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 6 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 7 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 8 \end{matrix}\right\}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $0$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $0$ | $1$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $0$ | $1$ | $7$ | $6$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $0$ | $1$ | $15$ | $25$ | $10$ | $1$ | $0$ | $0$ | $0$ |
| $6$ | $0$ | $1$ | $31$ | $90$ | $65$ | $15$ | $1$ | $0$ | $0$ |
| $7$ | $0$ | $1$ | $63$ | $301$ | $350$ | $140$ | $21$ | $1$ | $0$ |
| $8$ | $0$ | $1$ | $127$ | $966$ | $1701$ | $1050$ | $266$ | $28$ | $1$ |

Để biết các xấp xỉ hợp lệ khi $n$ lớn, xem L. Moser và M. Wyman, *J. London Math. Soc.* **33** (1958), 133–146; *Duke Math. J.* **25** (1958), 29–43; D. E. Barton, F. N. David, và M. Merrington, *Biometrika* **47** (1960), 439–445; **50** (1963), 169–176; N. M. Temme, *Studies in Applied Math.* **89** (1993), 233–243; H. S. Wilf, *J. Combinatorial Theory* **A64** (1993), 344–349; H.-K. Hwang, *J. Combinatorial Theory* **A71** (1995), 343–351.

Chúng ta kết thúc mục này bằng một phân tích ngắn gọn về phép biến đổi từ một đa thức được biểu diễn theo các lũy thừa của $x$ sang một đa thức được biểu diễn theo các hệ số nhị thức. Các hệ số tham gia vào phép biến đổi này được gọi là các *số Stirling* (*Stirling numbers*), và những con số này phát sinh trong việc nghiên cứu vô số thuật toán.

Số Stirling có hai loại: Chúng ta ký hiệu các số Stirling loại một (Stirling numbers of the first kind) bởi $\left[\begin{matrix} n \\ k \end{matrix}\right]$, và các số Stirling loại hai (Stirling numbers of the second kind) bởi $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$. Những ký hiệu này, do Jovan Karamata đề xuất [*Mathematica* (Cluj) **9** (1935), 164–178], có những ưu điểm thuyết phục hơn hẳn nhiều hệ thống ký hiệu khác từng được thử nghiệm [xem D. E. Knuth, *AMM* **99** (1992), 403–422]. Ta có thể nhớ cặp dấu ngoặc nhọn trong $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ bởi vì dấu ngoặc nhọn biểu thị tập hợp, và $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ là số cách phân hoạch một tập hợp gồm $n$ phần tử thành $k$ tập con rời nhau (bài tập 64). Các số Stirling kia $\left[\begin{matrix} n \\ k \end{matrix}\right]$ cũng có một cách diễn giải tổ hợp mà chúng ta sẽ nghiên cứu trong Mục 1.3.3: $\left[\begin{matrix} n \\ k \end{matrix}\right]$ là số các hoán vị trên $n$ chữ cái có $k$ chu trình.

Bảng 2 trình bày các tam giác Stirling, xét theo một số khía cạnh thì tương tự như tam giác Pascal.

<!-- [Vol. 1 | Book Page 67 | PDF Page 83] -->

Các số Stirling loại một được dùng để chuyển đổi từ các lũy thừa giai thừa sang các lũy thừa thông thường:

$$\begin{aligned}
x^{\underline{n}} &= x(x - 1)\dots(x - n + 1) \\
&= \left[\begin{matrix} n \\ n \end{matrix}\right] x^n - \left[\begin{matrix} n \\ n - 1 \end{matrix}\right] x^{n-1} + \dots + (-1)^n \left[\begin{matrix} n \\ 0 \end{matrix}\right] \\
&= \sum_k (-1)^{n-k} \left[\begin{matrix} n \\ k \end{matrix}\right] x^k.
\end{aligned} \tag{44}$$

Ví dụ, từ Bảng 2,

$$\binom{x}{5} = \frac{x^{\underline{5}}}{5!} = \frac{1}{120}(x^5 - 10x^4 + 35x^3 - 50x^2 + 24x).$$

Các số Stirling loại hai được dùng để chuyển đổi từ các lũy thừa thông thường sang các lũy thừa giai thừa:

$$x^n = \left\{\begin{matrix} n \\ n \end{matrix}\right\} x^{\underline{n}} + \dots + \left\{\begin{matrix} n \\ 1 \end{matrix}\right\} x^{\underline{1}} + \left\{\begin{matrix} n \\ 0 \end{matrix}\right\} x^{\underline{0}} = \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\} x^{\underline{k}}. \tag{45}$$

Công thức này, trên thực tế, chính là lý do ban đầu khiến Stirling nghiên cứu các số $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ trong cuốn *Methodus Differentialis* (London: 1730) của ông. Chẳng hạn, từ Bảng 2 ta có

$$\begin{aligned}
x^5 &= x^{\underline{5}} + 10x^{\underline{4}} + 25x^{\underline{3}} + 15x^{\underline{2}} + x^{\underline{1}} \\
&= 120\binom{x}{5} + 240\binom{x}{4} + 150\binom{x}{3} + 30\binom{x}{2} + \binom{x}{1}.
\end{aligned}$$

Bây giờ chúng ta sẽ liệt kê những đồng nhất thức quan trọng nhất liên quan đến số Stirling. Trong các phương trình này, các biến $m$ và $n$ luôn biểu thị các số nguyên không âm.

Các công thức cộng:

$$\begin{aligned}
\left[\begin{matrix} n + 1 \\ m \end{matrix}\right] &= n\left[\begin{matrix} n \\ m \end{matrix}\right] + \left[\begin{matrix} n \\ m - 1 \end{matrix}\right]; \\[4pt]
\left\{\begin{matrix} n + 1 \\ m \end{matrix}\right\} &= m\left\{\begin{matrix} n \\ m \end{matrix}\right\} + \left\{\begin{matrix} n \\ m - 1 \end{matrix}\right\}.
\end{aligned} \tag{46}$$

Các công thức nghịch đảo (so sánh với Phương trình $(33)$):

$$\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]\left\{\begin{matrix} k \\ m \end{matrix}\right\}(-1)^{n-k} = \delta_{mn}, \qquad \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\}\left[\begin{matrix} k \\ m \end{matrix}\right](-1)^{n-k} = \delta_{mn}. \tag{47}$$

Các giá trị đặc biệt:

$$\binom{0}{n} = \left[\begin{matrix} 0 \\ n \end{matrix}\right] = \left\{\begin{matrix} 0 \\ n \end{matrix}\right\} = \delta_{n0}, \qquad \binom{n}{n} = \left[\begin{matrix} n \\ n \end{matrix}\right] = \left\{\begin{matrix} n \\ n \end{matrix}\right\} = 1; \tag{48}$$

$$\left[\begin{matrix} n \\ n - 1 \end{matrix}\right] = \left\{\begin{matrix} n \\ n - 1 \end{matrix}\right\} = \binom{n}{2}; \tag{49}$$

<!-- [Vol. 1 | Book Page 68 | PDF Page 84] -->

$$\left[\begin{matrix} n + 1 \\ 0 \end{matrix}\right] = \left\{\begin{matrix} n + 1 \\ 0 \end{matrix}\right\} = 0, \qquad \left[\begin{matrix} n + 1 \\ 1 \end{matrix}\right] = n!, \qquad \left\{\begin{matrix} n + 1 \\ 1 \end{matrix}\right\} = 1, \qquad \left\{\begin{matrix} n + 1 \\ 2 \end{matrix}\right\} = 2^n - 1. \tag{50}$$

Các công thức khai triển:

$$\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]\binom{k}{m} = \left[\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right], \qquad \sum_k \left[\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right]\binom{k}{m}(-1)^{k-m} = \left[\begin{matrix} n \\ m \end{matrix}\right]; \tag{51}$$

$$\sum_k \left\{\begin{matrix} k \\ m \end{matrix}\right\}\binom{n}{k} = \left\{\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right\}, \qquad \sum_k \left\{\begin{matrix} k + 1 \\ m + 1 \end{matrix}\right\}\binom{n}{k}(-1)^{n-k} = \left\{\begin{matrix} n \\ m \end{matrix}\right\}; \tag{52}$$

$$\sum_k \binom{m}{k}(-1)^{m-k} k^n = m!\left\{\begin{matrix} n \\ m \end{matrix}\right\}; \tag{53}$$

$$\begin{aligned}
\sum_k \binom{m - n}{m + k}\binom{m + n}{n + k}\left\{\begin{matrix} m + k \\ k \end{matrix}\right\} &= \left[\begin{matrix} n \\ n - m \end{matrix}\right], \\[4pt]
\sum_k \binom{m - n}{m + k}\binom{m + n}{n + k}\left[\begin{matrix} m + k \\ k \end{matrix}\right] &= \left\{\begin{matrix} n \\ n - m \end{matrix}\right\};
\end{aligned} \tag{54}$$

$$\sum_k \left\{\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right\}\left[\begin{matrix} k \\ m \end{matrix}\right](-1)^{k-m} = \binom{n}{m}; \tag{55}$$

$$\sum_{k \le n} \left[\begin{matrix} k \\ m \end{matrix}\right]\frac{n!}{k!} = \left[\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right], \qquad \sum_{k \le n} \left\{\begin{matrix} k \\ m \end{matrix}\right\}(m + 1)^{n-k} = \left\{\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right\}. \tag{56}$$

Một số đồng nhất thức cơ bản khác của số Stirling xuất hiện trong các bài tập 1.2.6–61 và 1.2.7–6, cùng các Phương trình $(23)$, $(26)$, $(27)$, và $(28)$ của Mục 1.2.9.

Phương trình $(49)$ chỉ là một trường hợp của một hiện tượng tổng quát: Các số Stirling $\left[\begin{matrix} n \\ n - m \end{matrix}\right]$ và $\left\{\begin{matrix} n \\ n - m \end{matrix}\right\}$ là các đa thức theo $n$ có bậc $2m$, bất cứ khi nào $m$ là một số nguyên không âm. Ví dụ, các công thức ứng với $m = 2$ và $m = 3$ là

$$\begin{aligned}
\left[\begin{matrix} n \\ n - 2 \end{matrix}\right] &= \binom{n}{4} + 2\binom{n + 1}{4}, & \left\{\begin{matrix} n \\ n - 2 \end{matrix}\right\} &= \binom{n + 1}{4} + 2\binom{n}{4}, \\[4pt]
\left[\begin{matrix} n \\ n - 3 \end{matrix}\right] &= \binom{n}{6} + 8\binom{n + 1}{6} + 6\binom{n + 2}{6}; \quad & \left\{\begin{matrix} n \\ n - 3 \end{matrix}\right\} &= \binom{n + 2}{6} + 8\binom{n + 1}{6} + 6\binom{n}{6}.
\end{aligned} \tag{57}$$

Do đó việc định nghĩa các số $\left[\begin{matrix} r \\ r - m \end{matrix}\right]$ và $\left\{\begin{matrix} r \\ r - m \end{matrix}\right\}$ cho các giá trị thực (hoặc phức) tùy ý của $r$ là hoàn toàn có ý nghĩa. Với sự tổng quát hóa này, hai loại số Stirling được thống nhất bởi một quy luật đối ngẫu thú vị

$$\left\{\begin{matrix} n \\ m \end{matrix}\right\} = \left[\begin{matrix} -m \\ -n \end{matrix}\right], \tag{58}$$

<!-- [Vol. 1 | Book Page 69 | PDF Page 85] -->

vốn đã ngầm ẩn trong thảo luận ban đầu của Stirling. Hơn nữa, Phương trình $(45)$ vẫn giữ nguyên tính đúng đắn trong trường hợp tổng quát, theo nghĩa là chuỗi vô hạn

$$z^r = \sum_k \left\{\begin{matrix} r \\ r - k \end{matrix}\right\} z^{\underline{r-k}} \tag{59}$$

hội tụ bất cứ khi nào phần thực của $z$ dương. Công thức song hành, Phương trình $(44)$, được tổng quát hóa theo cách tương tự thành một chuỗi tiệm cận (nhưng không hội tụ):

$$z^{\underline{r}} = \sum_{k=0}^m \left[\begin{matrix} r \\ r - k \end{matrix}\right](-1)^k z^{r-k} + O(z^{r-m-1}). \tag{60}$$

(Xem bài tập 65.) Các Mục 6.1, 6.2, và 6.5 của *CMath* chứa thêm thông tin về các số Stirling và cách biến đổi chúng trong các công thức. Xem thêm bài tập 4.7–21 về một họ tam giác tổng quát bao hàm các số Stirling như một trường hợp hết sức đặc biệt.

---

### BÀI TẬP

**1.** $[00]$ Có bao nhiêu tổ hợp chập $n - 1$ của $n$ phần tử?

**2.** $[00]$ $\binom{0}{0}$ bằng bao nhiêu?

**3.** $[00]$ Có thể có bao nhiêu bộ bài bridge ($13$ lá bài lấy ra từ một bộ bài $52$ lá)?

**4.** $[10]$ Hãy đưa ra đáp số cho bài tập 3 dưới dạng một tích các số nguyên tố.

**► 5.** $[05]$ Sử dụng tam giác Pascal để giải thích sự kiện $11^4 = 14641$.

**► 6.** $[10]$ Tam giác Pascal (Bảng 1) có thể được mở rộng theo mọi hướng bằng cách sử dụng công thức cộng, Phương trình $(9)$. Hãy tìm ba hàng nằm ở *phía trên* Bảng 1 (tức là ứng với $r = -1$, $-2$, và $-3$).

**7.** $[12]$ Nếu $n$ là một số nguyên dương cố định, giá trị nào của $k$ làm cho $\binom{n}{k}$ đạt cực đại?

**8.** $[00]$ Tính chất nào của tam giác Pascal được phản ánh trong "điều kiện đối xứng", Phương trình $(6)$?

**9.** $[01]$ Giá trị của $\binom{n}{n}$ là bao nhiêu? (Xét mọi số nguyên $n$.)

**► 10.** $[M25]$ Nếu $p$ là số nguyên tố, hãy chứng minh rằng:

- a) $\displaystyle \binom{n}{p} \equiv \biggl\lfloor \frac{n}{p} \biggr\rfloor \pmod p$.
- b) $\displaystyle \binom{p}{k} \equiv 0 \pmod p$, với $1 \le k \le p - 1$.
- c) $\displaystyle \binom{p - 1}{k} \equiv (-1)^k \pmod p$, với $0 \le k \le p - 1$.
- d) $\displaystyle \binom{p + 1}{k} \equiv 0 \pmod p$, với $2 \le k \le p - 1$.
- e) (E. Lucas, 1877.)

$$\binom{n}{k} \equiv \binom{\lfloor n/p \rfloor}{\lfloor k/p \rfloor}\binom{n \bmod p}{k \bmod p} \pmod p.$$

- f) Nếu biểu diễn trong hệ đếm cơ số $p$ của $n$ và $k$ là

$$\begin{aligned}
n &= a_r p^r + \dots + a_1 p + a_0, \\
k &= b_r p^r + \dots + b_1 p + b_0,
\end{aligned} \qquad\text{thì}\qquad \binom{n}{k} \equiv \binom{a_r}{b_r}\dots\binom{a_1}{b_1}\binom{a_0}{b_0} \pmod p.$$

<!-- [Vol. 1 | Book Page 70 | PDF Page 86] -->

**► 11.** $[M20]$ (E. Kummer, 1852.) Giả sử $p$ là số nguyên tố. Hãy chứng minh rằng nếu $p^n$ là ước của

$$\binom{a + b}{a}$$

nhưng $p^{n+1}$ thì không, thì $n$ bằng số lần *nhớ* (*carries*) xảy ra khi cộng $a$ với $b$ trong hệ đếm cơ số $p$. [*Gợi ý:* Xem bài tập 1.2.5–12.]

**12.** $[M22]$ Có tồn tại các số nguyên dương $n$ nào mà mọi phần tử khác không trong hàng thứ $n$ của tam giác Pascal đều là số *lẻ* hay không? Nếu có, hãy tìm tất cả các số $n$ như vậy.

**13.** $[M13]$ Chứng minh công thức lấy tổng, Phương trình $(10)$.

**14.** $[M21]$ Tính $\sum_{k=0}^n k^4$.

**15.** $[M15]$ Chứng minh công thức nhị thức, Phương trình $(13)$.

**16.** $[M15]$ Cho $n$ và $k$ là các số nguyên dương, hãy chứng minh đồng nhất thức đối xứng

$$(-1)^n \binom{-n}{k - 1} = (-1)^k \binom{-k}{n - 1}.$$

**► 17.** $[M18]$ Chứng minh công thức Chu–Vandermonde $(21)$ từ Phương trình $(15)$, sử dụng ý tưởng $(1 + x)^{r+s} = (1 + x)^r(1 + x)^s$.

**18.** $[M15]$ Chứng minh Phương trình $(22)$ bằng cách sử dụng các Phương trình $(21)$ và $(6)$.

**19.** $[M18]$ Chứng minh Phương trình $(23)$ bằng quy nạp.

**20.** $[M20]$ Chứng minh Phương trình $(24)$ bằng cách sử dụng các Phương trình $(21)$ và $(19)$, sau đó chỉ ra rằng việc áp dụng Phương trình $(19)$ thêm một lần nữa sẽ mang lại Phương trình $(25)$.

**► 21.** $[M05]$ Cả hai vế của Phương trình $(25)$ đều là các đa thức theo $s$; tại sao phương trình đó không phải là một đồng nhất thức theo $s$?

**22.** $[M20]$ Chứng minh Phương trình $(26)$ cho trường hợp đặc biệt $s = n - 1 - r + nt$.

**23.** $[M13]$ Giả sử rằng Phương trình $(26)$ đúng cho $(r, s, t, n)$ và $(r, s - t, t, n - 1)$, hãy chứng minh nó cho $(r, s + 1, t, n)$.

**24.** $[M15]$ Giải thích tại sao kết quả của hai bài tập trước kết hợp lại sẽ cho một chứng minh của Phương trình $(26)$.

**25.** $[HM30]$ Cho đa thức $A_n(x, t)$ được định nghĩa như trong Phương trình $(30)$. Đặt $z = x^{t+1} - x^t$. Hãy chứng minh rằng $\sum_k A_k(r, t) z^k = x^r$, miễn là $z$ đủ nhỏ. [*Lưu ý:* Nếu $t = 0$, kết quả này về bản chất là định lý nhị thức, và phương trình này là một tổng quát hóa quan trọng của định lý nhị thức. Có thể giả sử định lý nhị thức $(15)$ trong chứng minh.] *Gợi ý:* Bắt đầu với đồng nhất thức

$$\sum_j (-1)^j \binom{k}{j}\binom{r - jt}{k}\frac{r}{r - jt} = \delta_{k0}.$$

**26.** $[HM25]$ Sử dụng các giả thiết của bài tập trước, hãy chứng minh rằng

$$\sum_k \binom{r - tk}{k} z^k = \frac{x^{r+1}}{(t + 1)x - t}.$$

**27.** $[HM21]$ Giải Ví dụ 4 trong bài học bằng cách sử dụng kết quả của bài tập 25; và chứng minh Phương trình $(26)$ từ hai bài tập liền trước. [*Gợi ý:* Xem bài tập 17.]

<!-- [Vol. 1 | Book Page 71 | PDF Page 87] -->

**28.** $[M25]$ Chứng minh rằng

$$\sum_k \binom{r + tk}{k}\binom{s - tk}{n - k} = \sum_{k \ge 0} \binom{r + s - k}{n - k} t^k,$$

nếu $n$ là một số nguyên không âm.

**29.** $[M20]$ Chỉ ra rằng Phương trình $(34)$ chỉ là một trường hợp đặc biệt của đồng nhất thức tổng quát đã được chứng minh trong bài tập 1.2.3–33.

**► 30.** $[M24]$ Chỉ ra rằng có một cách tốt hơn để giải Ví dụ 3 so với cách được dùng trong bài học, bằng cách biến đổi tổng sao cho áp dụng được Phương trình $(26)$.

**► 31.** $[M20]$ Tính

$$\sum_k \binom{m - r + s}{k}\binom{n + r - s}{n - k}\binom{r + k}{m + n}$$

theo $r$, $s$, $m$, và $n$, biết rằng $m$ và $n$ là các số nguyên không âm. Hãy bắt đầu bằng cách thay

$$\binom{r + k}{m + n} \qquad\text{bằng}\qquad \sum_j \binom{r}{m + n - j}\binom{k}{j}.$$

**32.** $[M20]$ Chứng minh rằng $\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right] x^k = x^{\overline{n}}$, trong đó $x^{\overline{n}}$ là lũy thừa giai thừa tăng được định nghĩa trong Phương trình 1.2.5–(19).

**33.** $[M20]$ (*Tổng Capelli.*) Chứng minh rằng công thức nhị thức vẫn hợp lệ khi nó liên quan đến các lũy thừa giai thừa tăng thay vì các lũy thừa thông thường; nghĩa là, hãy chứng minh đồng nhất thức $(x + y)^{\overline{n}} = \sum_k \binom{n}{k} x^{\overline{k}} y^{\overline{n-k}}$.

**34.** $[M23]$ (*Tổng Torelli.*) Dưới ánh sáng của bài tập trước, hãy chỉ ra rằng tổng quát hóa của Abel, Phương trình $(16)$, cho công thức nhị thức cũng đúng đối với các lũy thừa tăng:

$$(x + y)^{\overline{n}} = \sum_k \binom{n}{k} x(x - kz + 1)^{\overline{k-1}}(y + kz)^{\overline{n-k}}.$$

**35.** $[M23]$ Chứng minh các công thức cộng $(46)$ cho số Stirling trực tiếp từ các định nghĩa, Phương trình $(44)$ và $(45)$.

**36.** $[M10]$ Tổng $\sum_k \binom{n}{k}$ của các số trong mỗi hàng của tam giác Pascal bằng bao nhiêu? Tổng của các số này với dấu đan xen, $\sum_k \binom{n}{k}(-1)^k$, bằng bao nhiêu?

**37.** $[M10]$ Từ đáp số của bài tập liền trước, hãy suy ra giá trị của tổng các phần tử cách đều nhau một vị trí trong một hàng, $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \cdots$.

**38.** $[HM30]$ (C. Ramus, 1834.) Tổng quát hóa kết quả của bài tập liền trước, hãy chứng minh rằng ta có công thức sau đây, biết rằng $0 \le k < m$:

$$\binom{n}{k} + \binom{n}{m + k} + \binom{n}{2m + k} + \dots = \frac{1}{m}\sum_{0 \le j < m} \biggl(2\cos\frac{j\pi}{m}\biggr)^n \cos\frac{j(n - 2k)\pi}{m}.$$

Ví dụ,

$$\binom{n}{1} + \binom{n}{4} + \binom{n}{7} + \dots = \frac{1}{3}\biggl(2^n + 2\cos\frac{(n - 2)\pi}{3}\biggr).$$

[*Gợi ý:* Hãy tìm các tổ hợp thích hợp của những hệ số này nhân với các căn bậc $m$ của đơn vị.] Đồng nhất thức này đặc biệt đáng chú ý khi $m \ge n$.

<!-- [Vol. 1 | Book Page 72 | PDF Page 88] -->

**39.** $[M10]$ Tổng $\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]$ của các số trong mỗi hàng của tam giác Stirling thứ nhất bằng bao nhiêu? Tổng của các số này với dấu đan xen bằng bao nhiêu? (Xem bài tập 36.)

**40.** $[HM17]$ *Hàm beta* (*beta function*) $\mathrm{B}(x, y)$ được định nghĩa cho các số thực dương $x$, $y$ bởi công thức $\mathrm{B}(x, y) = \int_0^1 t^{x-1}(1 - t)^{y-1}\,dt$.
- a) Chứng minh rằng $\mathrm{B}(x, 1) = \mathrm{B}(1, x) = 1/x$.
- b) Chứng minh rằng $\mathrm{B}(x + 1, y) + \mathrm{B}(x, y + 1) = \mathrm{B}(x, y)$.
- c) Chứng minh rằng $\mathrm{B}(x, y) = \bigl((x + y)/y\bigr)\,\mathrm{B}(x, y + 1)$.

**41.** $[HM22]$ Chúng ta đã chứng minh một hệ thức giữa hàm gamma và hàm beta trong bài tập 1.2.5–19, bằng cách chỉ ra rằng $\Gamma_m(x) = m^x \mathrm{B}(x, m + 1)$, nếu $m$ là một số nguyên dương.
- a) Chứng minh rằng

$$\mathrm{B}(x, y) = \frac{\Gamma_m(y) m^x}{\Gamma_m(x + y)}\mathrm{B}(x, y + m + 1).$$

- b) Chứng minh rằng

$$\mathrm{B}(x, y) = \frac{\Gamma(x)\Gamma(y)}{\Gamma(x + y)}.$$

**42.** $[HM10]$ Biểu diễn hệ số nhị thức $\binom{r}{k}$ theo hàm beta được định nghĩa ở trên. (Điều này cho ta một cách để mở rộng định nghĩa sang mọi giá trị thực của $k$.)

**43.** $[HM20]$ Chứng minh rằng $\mathrm{B}(1/2, 1/2) = \pi$. (Từ bài tập 41 giờ đây ta có thể kết luận rằng $\Gamma(1/2) = \sqrt{\pi}$.)

**44.** $[HM20]$ Sử dụng hệ số nhị thức tổng quát hóa được gợi ý trong bài tập 42, hãy chứng minh rằng

$$\binom{r}{1/2} = 2^{2r+1} \bigg/ \binom{2r}{r}\pi.$$

**45.** $[HM21]$ Sử dụng hệ số nhị thức tổng quát hóa được gợi ý trong bài tập 42, hãy tìm $\lim_{r \to \infty} \binom{r}{k}/r^k$.

**► 46.** $[M21]$ Sử dụng xấp xỉ Stirling, Phương trình 1.2.5–(7), hãy tìm giá trị xấp xỉ của $\binom{x + y}{y}$, giả sử rằng cả $x$ và $y$ đều lớn. Đặc biệt, hãy tìm độ lớn xấp xỉ của $\binom{2n}{n}$ khi $n$ lớn.

**47.** $[M21]$ Cho $k$ là một số nguyên, hãy chứng minh rằng

$$\binom{r}{k}\binom{r - 1/2}{k} = \binom{2r}{k}\binom{2r - k}{k}\bigg/ 4^k = \binom{2r}{2k}\binom{2k}{k}\bigg/ 4^k.$$

Hãy đưa ra một công thức đơn giản hơn cho trường hợp đặc biệt $r = -1/2$.

**► 48.** $[M25]$ Chứng minh rằng

$$\sum_{k \ge 0} \binom{n}{k}\frac{(-1)^k}{k + x} = \frac{n!}{x(x + 1)\dots(x + n)} = \frac{1}{x\binom{n + x}{n}},$$

nếu các mẫu số đều khác không. [Lưu ý rằng công thức này cho ta nghịch đảo của một hệ số nhị thức, cũng như khai triển phân thức tối giản của $1/x(x + 1)\dots(x + n)$.]

**49.** $[M20]$ Chỉ ra rằng đồng nhất thức $(1 + x)^r = (1 - x^2)^r(1 - x)^{-r}$ kéo theo một hệ thức trên các hệ số nhị thức.

**50.** $[M20]$ Chứng minh công thức Abel, Phương trình $(16)$, trong trường hợp đặc biệt $x + y = 0$.

**51.** $[M21]$ Chứng minh công thức Abel, Phương trình $(16)$, bằng cách viết $y = (x + y) - x$, khai triển vế phải theo các lũy thừa của $(x + y)$, và áp dụng kết quả của bài tập trước.

<!-- [Vol. 1 | Book Page 73 | PDF Page 89] -->

**52.** $[HM11]$ Chứng minh rằng công thức nhị thức của Abel $(16)$ không phải lúc nào cũng đúng khi $n$ không phải là một số nguyên không âm, bằng cách tính giá trị vế phải khi $n = x = -1$, $y = z = 1$.

**53.** $[M25]$ (a) Chứng minh đồng nhất thức sau đây bằng quy nạp theo $m$, trong đó $m$ và $n$ là các số nguyên:

$$\sum_{k=0}^m \binom{r}{k}\binom{s}{n - k}\bigl(nr - (r + s)k\bigr) = (m + 1)(n - m)\binom{r}{m + 1}\binom{s}{n - m}.$$

(b) Tận dụng các hệ thức quan trọng từ bài tập 47,

$$\binom{-1/2}{n} = \frac{(-1)^n}{2^{2n}}\binom{2n}{n}, \qquad \binom{1/2}{n} = \frac{(-1)^{n-1}}{2^{2n}(2n - 1)}\binom{2n}{n} = \frac{(-1)^{n-1}}{2^{2n-1}(2n - 1)}\binom{2n - 1}{n} - \delta_{n0},$$

hãy chỉ ra rằng công thức sau đây có thể thu được như một trường hợp đặc biệt của đồng nhất thức trong phần (a):

$$\sum_{k=0}^m \binom{2k - 1}{k}\binom{2n - 2k}{n - k}\frac{-1}{2k - 1} = \frac{n - m}{2n}\binom{2m}{m}\binom{2n - 2m}{n - m} + \frac{1}{2}\binom{2n}{n}.$$

(Kết quả này tổng quát hơn đáng kể so với Phương trình $(26)$ trong trường hợp $r = -1$, $s = 0$, $t = -2$.)

**54.** $[M21]$ Xem tam giác Pascal (như được hiển thị trong Bảng 1) như một ma trận. Ma trận *nghịch đảo* của ma trận đó là gì?

**55.** $[M21]$ Xem mỗi tam giác Stirling (Bảng 2) như một ma trận, hãy xác định các ma trận nghịch đảo của chúng.

**56.** $[20]$ (*Hệ đếm tổ hợp.*) Với mỗi số nguyên $n = 0, 1, 2, \dots, 20$, hãy tìm ba số nguyên $a, b, c$ sao cho $n = \binom{a}{1} + \binom{b}{2} + \binom{c}{3}$ và $0 \le a < b < c$. Bạn có nhận thấy cách tiếp tục quy luật này cho các giá trị lớn hơn của $n$ không?

**► 57.** $[M22]$ Chứng minh rằng hệ số $a_m$ trong nỗ lực của Stirling nhằm tổng quát hóa hàm giai thừa, Phương trình 1.2.5–(12), bằng

$$\frac{(-1)^m}{m!}\sum_{k \ge 1} (-1)^k \binom{m - 1}{k - 1}\ln k.$$

**58.** $[M23]$ Theo ký hiệu của Phương trình $(40)$, hãy chứng minh "định lý $q$-nhị thức":

$$(1 + x)(1 + qx)\dots(1 + q^{n-1}x) = \sum_k \binom{n}{k}_q q^{k(k-1)/2} x^k.$$

Hãy tìm các tổng quát hóa $q$-nhị thức của các đồng nhất thức cơ bản $(17)$ và $(21)$.

**59.** $[M25]$ Một dãy số $A_{nk}$, $n \ge 0$, $k \ge 0$, thỏa mãn các hệ thức $A_{n0} = 1$, $A_{0k} = \delta_{0k}$, $A_{nk} = A_{(n-1)k} + A_{(n-1)(k-1)} + \binom{n}{k}$ với $nk > 0$. Hãy tìm $A_{nk}$.

**► 60.** $[M23]$ Chúng ta đã thấy rằng $\binom{n}{k}$ là số tổ hợp chập $k$ của $n$ phần tử, cụ thể là số cách chọn ra $k$ phần tử khác nhau từ một tập hợp gồm $n$ phần tử. Các *tổ hợp lặp* (*combinations with repetitions*) tương tự như các tổ hợp thông thường, ngoại trừ việc ta có thể chọn mỗi đối tượng số lần tùy ý. Như vậy, danh sách $(1)$ sẽ được mở rộng để bao gồm thêm cả $aaa$, $aab$, $aac$, $aad$, $aae$, $abb$, v.v., nếu ta xét các tổ hợp lặp. Có bao nhiêu tổ hợp chập $k$ của $n$ đối tượng, nếu cho phép lặp lại?

<!-- [Vol. 1 | Book Page 74 | PDF Page 90] -->

**61.** $[M25]$ Tính tổng

$$\sum_k \left[\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right]\left\{\begin{matrix} k \\ m \end{matrix}\right\}(-1)^{k-m},$$

qua đó thu được một công thức song hành với Phương trình $(55)$.

**► 62.** $[M23]$ Bài học đã đưa ra các công thức cho những tổng liên quan đến tích của hai hệ số nhị thức. Trong số các tổng liên quan đến tích của ba hệ số nhị thức, tổng sau đây cùng với đồng nhất thức của bài tập 31 dường như là hữu ích nhất:

$$\sum_k (-1)^k \binom{l + m}{l + k}\binom{m + n}{m + k}\binom{n + l}{n + k} = \frac{(l + m + n)!}{l!\,m!\,n!}, \qquad \text{số nguyên } l, m, n \ge 0.$$

(Tổng bao gồm cả các giá trị dương và âm của $k$.) Hãy chứng minh đồng nhất thức này.
[*Gợi ý:* Có một chứng minh rất ngắn gọn, bắt đầu bằng việc áp dụng kết quả của bài tập 31.]

**63.** $[M30]$ Nếu $l$, $m$, và $n$ là các số nguyên và $n \ge 0$, hãy chứng minh rằng

$$\sum_{j, k} (-1)^{j+k} \binom{j + k}{k + l}\binom{r}{j}\binom{n}{k}\binom{s + n - j - k}{m - j} = (-1)^l \binom{n + r}{n + l}\binom{s - r}{m - n - l}.$$

**► 64.** $[M20]$ Chứng minh rằng $\left\{\begin{matrix} n \\ m \end{matrix}\right\}$ là số cách phân hoạch một tập hợp gồm $n$ phần tử thành $m$ tập con rời nhau khác rỗng. Ví dụ, tập hợp $\{1, 2, 3, 4\}$ có thể được phân hoạch thành hai tập con theo $\left\{\begin{matrix} 4 \\ 2 \end{matrix}\right\} = 7$ cách: $\{1, 2, 3\}\{4\}$; $\{1, 2, 4\}\{3\}$; $\{1, 3, 4\}\{2\}$; $\{2, 3, 4\}\{1\}$; $\{1, 2\}\{3, 4\}$; $\{1, 3\}\{2, 4\}$; $\{1, 4\}\{2, 3\}$. *Gợi ý:* Sử dụng Phương trình $(46)$.

**65.** $[HM35]$ (B. F. Logan.) Chứng minh các Phương trình $(59)$ và $(60)$.

**66.** $[M29]$ Cho $n$ là một số nguyên dương, và giả sử $x$ và $y$ là các số thực thỏa mãn $n \le y \le x \le y + 1$. Khi đó $\binom{y}{n+1} \le \binom{x}{n+1} \le \binom{y+1}{n+1} = \binom{y}{n+1} + \binom{y}{n}$, nên tồn tại duy nhất một số thực $z$ sao cho

$$\binom{x}{n + 1} = \binom{y}{n + 1} + \binom{z}{n}, \qquad n - 1 \le z \le y.$$

Hãy chứng minh rằng

$$\binom{x}{n} \le \binom{y}{n} + \binom{z}{n - 1}.$$

[*Gợi ý:* Xét khai triển $\binom{x}{n+1} = \binom{z+1}{n+1} + \sum_{k \ge 0} \binom{z-k}{n-k}\binom{x-z-1+k}{k+1}$.]

**► 67.** $[M20]$ Chúng ta thường cần biết rằng các hệ số nhị thức không quá lớn. Hãy chứng minh cận trên dễ nhớ sau đây:

$$\binom{n}{k} \le \biggl(\frac{ne}{k}\biggr)^k, \qquad \text{khi } n \ge k \ge 0.$$

**68.** $[M25]$ (A. De Moivre.) Chứng minh rằng, nếu $n$ là một số nguyên không âm,

$$\sum_k \binom{n}{k} p^k (1 - p)^{n-k} |k - np| = 2\lceil np \rceil \binom{n}{\lceil np \rceil} p^{\lceil np \rceil} (1 - p)^{n + 1 - \lceil np \rceil}.$$
