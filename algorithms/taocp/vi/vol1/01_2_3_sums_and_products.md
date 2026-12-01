<!-- [Vol. 1 | Book Page 27 | PDF Page 43] -->

### 1.2.3. Tổng và Tích (Sums and Products)

Cho $a_1, a_2, \dots$ là một dãy số bất kỳ. Chúng ta thường quan tâm đến các tổng có dạng $a_1 + a_2 + \cdots + a_n$, và tổng này được viết gọn hơn bằng một trong hai ký hiệu tương đương sau đây:

$$\sum_{j=1}^n a_j \qquad\text{hoặc}\qquad \sum_{1 \le j \le n} a_j. \tag{1}$$

Nếu $n$ bằng $0$, giá trị của tổng này được định nghĩa là bằng $0$. Một cách tổng quát, nếu $R(j)$ là một quan hệ bất kỳ liên quan đến $j$, thì ký hiệu

$$\sum_{R(j)} a_j \tag{2}$$

có nghĩa là tổng của tất cả các $a_j$ trong đó $j$ là một số nguyên thỏa mãn điều kiện $R(j)$. Nếu không tồn tại số nguyên nào như vậy, ký hiệu $(2)$ biểu thị số $0$. Chữ cái $j$ trong $(1)$ và $(2)$ là một *chỉ số giả* (*dummy index*) hay *biến chỉ số* (*index variable*), được đưa vào chỉ nhằm mục đích phục vụ cho ký hiệu. Các ký hiệu dùng làm biến chỉ số thường là các chữ cái $i$, $j$, $k$, $m$, $n$, $r$, $s$, $t$ (đôi khi có thêm chỉ số dưới hoặc dấu phụ). Các dấu tổng lớn như trong $(1)$ và $(2)$ cũng có thể được viết gọn hơn trên dòng thành $\sum_{j=1}^n a_j$ hoặc $\sum_{R(j)} a_j$. Việc sử dụng ký hiệu $\sum$ và các biến chỉ số để biểu thị phép lấy tổng có giới hạn xác định được J. Fourier đưa ra vào năm 1820.

Nói một cách chặt chẽ, ký hiệu $\sum_{1 \le j \le n} a_j$ có phần nhập nhằng, vì nó không làm rõ phép lấy tổng được thực hiện theo biến $j$ hay theo biến $n$. Trong trường hợp cụ thể này, sẽ khá ngớ ngẩn nếu diễn giải nó là một tổng lấy theo các giá trị của $n \ge j$; thế nhưng người ta hoàn toàn có thể xây dựng những ví dụ có nghĩa mà trong đó biến chỉ số không được chỉ định rõ ràng, chẳng hạn như trong $\sum_{j \le k} \binom{j+k}{2j-k}$. Trong những trường hợp như vậy, ngữ cảnh phải làm rõ biến nào là biến giả và biến nào mang ý nghĩa vượt ra ngoài sự xuất hiện của nó trong tổng. Ví dụ ở câu trước có lẽ sẽ chỉ được sử dụng khi hoặc $j$ hoặc $k$ (nhưng không phải cả hai) mang ý nghĩa từ bên ngoài.

Trong hầu hết các trường hợp, chúng ta sẽ chỉ sử dụng ký hiệu $(2)$ khi tổng là *hữu hạn* — nghĩa là khi chỉ có một số hữu hạn các giá trị $j$ thỏa mãn $R(j)$ và có $a_j \ne 0$. Nếu cần đến một tổng vô hạn, chẳng hạn

$$\sum_{j=1}^\infty a_j = \sum_{j \ge 1} a_j = a_1 + a_2 + a_3 + \cdots$$

với vô hạn số hạng khác $0$, ta phải sử dụng các kỹ thuật của giải tích; ý nghĩa chính xác của $(2)$ khi đó là

$$\sum_{R(j)} a_j = \Biggl( \lim_{n \to \infty} \sum_{\substack{R(j) \\ 0 \le j \le n}} a_j \Biggr) + \Biggl( \lim_{n \to \infty} \sum_{\substack{R(j) \\ -n \le j < 0}} a_j \Biggr), \tag{3}$$

<!-- [Vol. 1 | Book Page 28 | PDF Page 44] -->

miễn là cả hai giới hạn đều tồn tại. Nếu một trong hai giới hạn không tồn tại, tổng vô hạn đó là *phân kỳ* (*divergent*); nó không tồn tại. Ngược lại, nó là *hội tụ* (*convergent*).

Khi có từ hai điều kiện trở lên được đặt bên dưới dấu $\sum$, như trong $(3)$, ta hiểu rằng *tất cả* các điều kiện đó phải đồng thời nghiệm đúng.

Bốn phép biến đổi đại số đơn giản trên các tổng đóng vai trò vô cùng quan trọng, và sự thông thạo chúng giúp ta giải quyết được rất nhiều bài toán. Bây giờ chúng ta sẽ thảo luận về bốn phép biến đổi này.

a) *Luật phân phối* (*The distributive law*), đối với tích của các tổng:

$$\Biggl( \sum_{R(i)} a_i \Biggr) \Biggl( \sum_{S(j)} b_j \Biggr) = \sum_{R(i)} \Biggl( \sum_{S(j)} a_i b_j \Biggr). \tag{4}$$

Để hiểu quy luật này, hãy xét chẳng hạn trường hợp đặc biệt sau:

$$\begin{aligned}
\Biggl( \sum_{i=1}^2 a_i \Biggr) \Biggl( \sum_{j=1}^3 b_j \Biggr) &= (a_1 + a_2)(b_1 + b_2 + b_3) \\
&= (a_1 b_1 + a_1 b_2 + a_1 b_3) + (a_2 b_1 + a_2 b_2 + a_2 b_3) \\
&= \sum_{i=1}^2 \Biggl( \sum_{j=1}^3 a_i b_j \Biggr).
\end{aligned}$$

Theo thông lệ, người ta thường bỏ dấu ngoặc đơn ở vế phải của $(4)$; một tổng kép như $\sum_{R(i)} \bigl(\sum_{S(j)} a_{ij}\bigr)$ được viết đơn giản là $\sum_{R(i)} \sum_{S(j)} a_{ij}$.

b) *Đổi biến* (*Change of variable*):

$$\sum_{R(i)} a_i = \sum_{R(j)} a_j = \sum_{R(p(j))} a_{p(j)}. \tag{5}$$

Phương trình này đại diện cho hai kiểu biến đổi. Trong trường hợp thứ nhất, chúng ta chỉ đơn thuần đổi tên biến chỉ số từ $i$ sang $j$. Trường hợp thứ hai thú vị hơn: Ở đây $p(j)$ là một hàm của $j$ biểu thị một *hoán vị* (*permutation*) của miền giá trị; chính xác hơn, ứng với mỗi số nguyên $i$ thỏa mãn quan hệ $R(i)$, phải có đúng một số nguyên $j$ thỏa mãn quan hệ $p(j) = i$. Điều kiện này luôn được thỏa mãn trong các trường hợp quan trọng $p(j) = c + j$ và $p(j) = c - j$, trong đó $c$ là một số nguyên không phụ thuộc vào $j$, và đây là những trường hợp được sử dụng thường xuyên nhất trong các ứng dụng. Ví dụ,

$$\sum_{1 \le j \le n} a_j = \sum_{1 \le j-1 \le n} a_{j-1} = \sum_{2 \le j \le n+1} a_{j-1}. \tag{6}$$

Người đọc nên nghiên cứu kỹ ví dụ này.

Việc thay thế $j$ bằng $p(j)$ không thể thực hiện tùy tiện cho mọi tổng *vô hạn*. Phép biến đổi này luôn hợp lệ nếu $p(j) = c \pm j$ như trên, nhưng trong các trường hợp khác cần phải hết sức thận trọng. [Xem chẳng hạn T. M. Apostol, *Mathematical Analysis* (Reading, Mass.: Addison–Wesley, 1957), Chương 12. Một điều kiện đủ để

<!-- [Vol. 1 | Book Page 29 | PDF Page 45] -->

đảm bảo tính hợp lệ của $(5)$ đối với bất kỳ hoán vị nào của các số nguyên, $p(j)$, là $\sum_{R(j)} |a_j|$ tồn tại.]

c) *Đổi thứ tự lấy tổng* (*Interchanging order of summation*):

$$\sum_{R(i)} \sum_{S(j)} a_{ij} = \sum_{S(j)} \sum_{R(i)} a_{ij}. \tag{7}$$

Chúng ta hãy xét một trường hợp đặc biệt rất đơn giản của phương trình này:

$$\begin{aligned}
\sum_{R(i)} \sum_{j=1}^2 a_{ij} &= \sum_{R(i)} (a_{i1} + a_{i2}), \\
\sum_{j=1}^2 \sum_{R(i)} a_{ij} &= \sum_{R(i)} a_{i1} + \sum_{R(i)} a_{i2}.
\end{aligned}$$

Theo Phương trình $(7)$, hai biểu thức này bằng nhau; điều này chẳng nói lên gì hơn ngoài hệ thức

$$\sum_{R(i)} (b_i + c_i) = \sum_{R(i)} b_i + \sum_{R(i)} c_i, \tag{8}$$

trong đó ta đặt $b_i = a_{i1}$ và $c_i = a_{i2}$.

Phép đổi thứ tự lấy tổng cực kỳ hữu ích, vì rất hay xảy ra trường hợp ta biết một dạng thu gọn đơn giản cho $\sum_{R(i)} a_{ij}$, nhưng lại không biết dạng đơn giản cho $\sum_{S(j)} a_{ij}$. Chúng ta cũng thường xuyên cần đổi thứ tự lấy tổng trong một tình huống tổng quát hơn, khi quan hệ $S(j)$ phụ thuộc vào cả $i$ lẫn $j$. Trong trường hợp như vậy, ta có thể ký hiệu quan hệ đó là "$S(i, j)$". Phép đổi thứ tự lấy tổng luôn có thể thực hiện được, ít nhất là về mặt lý thuyết, như sau:

$$\sum_{R(i)} \sum_{S(i,j)} a_{ij} = \sum_{S'(j)} \sum_{R'(i,j)} a_{ij}, \tag{9}$$

trong đó $S'(j)$ là quan hệ "tồn tại một số nguyên $i$ sao cho cả $R(i)$ và $S(i, j)$ đều đúng"; và $R'(i, j)$ là quan hệ "cả $R(i)$ và $S(i, j)$ đều đúng". Ví dụ, nếu tổng là $\sum_{i=1}^n \sum_{j=1}^i a_{ij}$, thì $S'(j)$ là quan hệ "tồn tại một số nguyên $i$ sao cho $1 \le i \le n$ và $1 \le j \le i$", tức là $1 \le j \le n$; còn $R'(i, j)$ là quan hệ "$1 \le i \le n$ và $1 \le j \le i$", tức là $j \le i \le n$. Do đó,

$$\sum_{i=1}^n \sum_{j=1}^i a_{ij} = \sum_{j=1}^n \sum_{i=j}^n a_{ij}. \tag{10}$$

[*Ghi chú:* Giống như trong trường hợp (b), phép đổi thứ tự lấy tổng *không phải lúc nào cũng hợp lệ đối với chuỗi vô hạn*. Nếu chuỗi là *hội tụ tuyệt đối* (*absolutely convergent*) — nghĩa là nếu $\sum_{R(i)} \sum_{S(j)} |a_{ij}|$ tồn tại — thì có thể chứng minh được rằng các Phương trình $(7)$ và $(9)$ là hợp lệ. Ngoài ra, nếu *một trong hai* điều kiện $R(i)$ hoặc $S(j)$ xác định một tổng *hữu hạn* trong Phương trình $(7)$, và nếu mỗi tổng vô hạn xuất hiện đều hội tụ, thì việc đổi thứ tự là hoàn toàn hợp lệ. Nói riêng, Phương trình $(8)$ luôn đúng đối với các tổng vô hạn hội tụ.]

<!-- [Vol. 1 | Book Page 30 | PDF Page 46] -->

d) *Biến đổi miền lấy tổng* (*Manipulating the domain*). Nếu $R(j)$ và $S(j)$ là các quan hệ tùy ý, ta có

$$\sum_{R(j)} a_j + \sum_{S(j)} a_j = \sum_{R(j)\text{ hoặc }S(j)} a_j + \sum_{R(j)\text{ và }S(j)} a_j. \tag{11}$$

Ví dụ,

$$\sum_{1 \le j \le m} a_j + \sum_{m \le j \le n} a_j = \Biggl( \sum_{1 \le j \le n} a_j \Biggr) + a_m, \tag{12}$$

giả sử rằng $1 \le m \le n$. Trong trường hợp này "$R(j)$ và $S(j)$" chỉ đơn giản là "$j = m$", nên ta đã rút gọn được tổng thứ hai thành chỉ còn "$a_m$". Trong hầu hết các ứng dụng của Phương trình $(11)$, hoặc là $R(j)$ và $S(j)$ đồng thời được thỏa mãn tại chỉ một hoặc hai giá trị của $j$, hoặc là không thể có chuyện cả $R(j)$ và $S(j)$ cùng đúng với một giá trị $j$. Trong trường hợp sau, tổng thứ hai ở vế phải của Phương trình $(11)$ đơn giản là biến mất.

Bây giờ, sau khi đã nắm được bốn quy tắc cơ bản để biến đổi các tổng, chúng ta hãy xem xét thêm một số minh họa về cách áp dụng những kỹ thuật này.

**Ví dụ 1.**

$$\begin{aligned}
\sum_{0 \le j \le n} a_j &= \sum_{\substack{0 \le j \le n \\ j\text{ chẵn}}} a_j + \sum_{\substack{0 \le j \le n \\ j\text{ lẻ}}} a_j && \text{theo quy tắc (d)} \\
&= \sum_{\substack{0 \le 2j \le n \\ 2j\text{ chẵn}}} a_{2j} + \sum_{\substack{0 \le 2j+1 \le n \\ 2j+1\text{ lẻ}}} a_{2j+1} && \text{theo quy tắc (b)} \\
&= \sum_{0 \le j \le n/2} a_{2j} + \sum_{0 \le j < n/2} a_{2j+1}.
\end{aligned}$$

Bước cuối cùng chỉ đơn thuần là rút gọn các quan hệ bên dưới các dấu $\sum$.

**Ví dụ 2.** Đặt

$$\begin{aligned}
S_1 = \sum_{i=0}^n \sum_{j=0}^i a_i a_j &= \sum_{j=0}^n \sum_{i=j}^n a_i a_j && \text{theo quy tắc (c) [xem Phương trình (10)]} \\
&= \sum_{i=0}^n \sum_{j=i}^n a_i a_j && \text{theo quy tắc (b)},
\end{aligned}$$

bằng cách hoán đổi tên $i$ và $j$ đồng thời nhận thấy rằng $a_j a_i = a_i a_j$. Nếu ta ký hiệu tổng sau cùng là $S_2$, ta có

$$\begin{aligned}
2S_1 = S_1 + S_2 &= \sum_{i=0}^n \Biggl( \sum_{j=0}^i a_i a_j + \sum_{j=i}^n a_i a_j \Biggr) && \text{theo Phương trình (8)} \\
&= \sum_{i=0}^n \Biggl( \Biggl( \sum_{j=0}^n a_i a_j \Biggr) + a_i a_i \Biggr) && \begin{aligned}&\text{theo quy tắc (d)} \\ &\text{ [xem Phương trình (12)]}\end{aligned}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 31 | PDF Page 47] -->

$$\begin{aligned}
\phantom{2S_1 = S_1 + S_2} &= \sum_{i=0}^n \sum_{j=0}^n a_i a_j + \sum_{i=0}^n a_i a_i && \text{theo Phương trình (8)} \\
&= \Biggl( \sum_{i=0}^n a_i \Biggr) \Biggl( \sum_{j=0}^n a_j \Biggr) + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) && \text{theo quy tắc (a)} \\
&= \Biggl( \sum_{i=0}^n a_i \Biggr)^2 + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) && \text{theo quy tắc (b).}
\end{aligned}$$

Như vậy chúng ta đã thiết lập được đồng nhất thức quan trọng

$$\sum_{i=0}^n \sum_{j=0}^i a_i a_j = \frac{1}{2} \Biggl( \Biggl( \sum_{i=0}^n a_i \Biggr)^2 + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) \Biggr). \tag{13}$$

**Ví dụ 3** (*Tổng của một cấp số nhân — The sum of a geometric progression*). Giả sử $x \ne 1$, $n \ge 0$. Khi đó

$$\begin{aligned}
a + ax + \cdots + ax^n &= \sum_{0 \le j \le n} ax^j && \text{theo định nghĩa (2)} \\
&= a + \sum_{1 \le j \le n} ax^j && \text{theo quy tắc (d)} \\
&= a + x \sum_{1 \le j \le n} ax^{j-1} && \text{theo một trường hợp rất đặc biệt của (a)} \\
&= a + x \sum_{0 \le j \le n-1} ax^j && \text{theo quy tắc (b) [xem Phương trình (6)]} \\
&= a + x \sum_{0 \le j \le n} ax^j - ax^{n+1} && \text{theo quy tắc (d).}
\end{aligned}$$

So sánh biểu thức đầu tiên với biểu thức cuối cùng, ta có

$$(1 - x) \sum_{0 \le j \le n} ax^j = a - ax^{n+1};$$

do đó ta thu được công thức cơ bản

$$\sum_{0 \le j \le n} ax^j = a\biggl(\frac{1 - x^{n+1}}{1 - x}\biggr). \tag{14}$$

**Ví dụ 4** (*Tổng của một cấp số cộng — The sum of an arithmetic progression*). Giả sử $n \ge 0$. Khi đó

$$\begin{aligned}
a + (a + b) + \cdots + (a + nb) \\
&= \sum_{0 \le j \le n} (a + bj) && \text{theo định nghĩa (2)}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 32 | PDF Page 48] -->

$$\begin{aligned}
\phantom{a + (a + b) + \cdots + (a + nb)} &= \sum_{0 \le n-j \le n} \bigl(a + b(n - j)\bigr) && \text{theo quy tắc (b)} \\
&= \sum_{0 \le j \le n} (a + bn - bj) && \text{bằng cách rút gọn} \\
&= \sum_{0 \le j \le n} (2a + bn) - \sum_{0 \le j \le n} (a + bj) && \text{theo Phương trình (8)} \\
&= (n + 1)(2a + bn) - \sum_{0 \le j \le n} (a + bj),
\end{aligned}$$

bởi vì tổng thứ nhất chỉ đơn giản là cộng $(n + 1)$ số hạng không phụ thuộc vào $j$ lại với nhau. Bây giờ bằng cách cho biểu thức đầu tiên bằng biểu thức cuối cùng rồi chia cho $2$, ta thu được

$$\sum_{0 \le j \le n} (a + bj) = a(n + 1) + \frac{1}{2}bn(n + 1). \tag{15}$$

Giá trị này bằng $n + 1$ nhân với $\frac{1}{2}\bigl(a + (a + bn)\bigr)$, có thể hiểu là số lượng số hạng nhân với trung bình cộng của số hạng đầu và số hạng cuối.

Hãy lưu ý rằng chúng ta đã suy ra các phương trình quan trọng $(13)$, $(14)$, và $(15)$ hoàn toàn chỉ bằng cách sử dụng các phép biến đổi tổng đơn giản. Hầu hết các sách giáo khoa sẽ chỉ đơn thuần *phát biểu* những công thức đó, rồi chứng minh chúng bằng *quy nạp*. Tất nhiên, quy nạp là một quy trình hoàn toàn hợp lệ; nhưng nó không đem lại chút thấu hiểu nào về việc làm thế quái nào mà ngay từ đầu một người có thể nghĩ ra được công thức đó, ngoại trừ nhờ một sự đoán mò may mắn nào đấy. Trong việc phân tích thuật toán, chúng ta phải đối mặt với hàng trăm tổng không tuân theo bất kỳ khuôn mẫu hiển nhiên nào; bằng cách biến đổi các tổng đó như ở trên, chúng ta thường có thể tìm ra đáp số mà không cần đến những phỏng đoán tài tình.

Nhiều phép biến đổi tổng và các công thức khác trở nên đơn giản hơn đáng kể nếu chúng ta áp dụng *ký hiệu ngoặc vuông* (*bracket notation*) sau đây:

$$[\text{mệnh đề}] = \begin{cases} 1, & \text{nếu mệnh đề là đúng;} \\ 0, & \text{nếu mệnh đề là sai.} \end{cases} \tag{16}$$

Khi đó ta có thể viết, chẳng hạn,

$$\sum_{R(j)} a_j = \sum_j a_j \bigl[R(j)\bigr], \tag{17}$$

trong đó tổng ở vế phải được lấy trên *tất cả* các số nguyên $j$, bởi vì các số hạng của tổng vô hạn đó đều bằng $0$ khi $R(j)$ sai. (Ta giả sử rằng $a_j$ được xác định với mọi $j$.)

Với ký hiệu ngoặc vuông, chúng ta có thể suy ra quy tắc (b) từ hai quy tắc (a) và (c) theo một cách rất thú vị:

$$\begin{aligned}
\sum_{R(p(j))} a_{p(j)} &= \sum_j a_{p(j)} \bigl[R(p(j))\bigr] \\
&= \sum_j \sum_i a_i \bigl[R(i)\bigr] \bigl[i = p(j)\bigr]
\end{aligned}$$

<!-- [Vol. 1 | Book Page 33 | PDF Page 49] -->

$$= \sum_i a_i \bigl[R(i)\bigr] \sum_j \bigl[i = p(j)\bigr]. \tag{18}$$

Tổng còn lại theo $j$ bằng $1$ khi $R(i)$ đúng, nếu ta giả sử rằng $p$ là một hoán vị của miền giá trị như yêu cầu trong $(5)$; do đó ta chỉ còn lại $\sum_i a_i [R(i)]$, tức là $\sum_{R(i)} a_i$. Điều này chứng minh $(5)$. Nếu $p$ *không* phải là một hoán vị của miền giá trị, $(18)$ vẫn cho ta biết giá trị thực sự của $\sum_{R(p(j))} a_{p(j)}$.

Trường hợp đặc biệt nổi tiếng nhất của ký hiệu ngoặc vuông là ký hiệu *delta Kronecker* (*Kronecker delta*),

$$\delta_{ij} = [i = j] = \begin{cases} 1, & \text{nếu } i = j, \\ 0, & \text{nếu } i \ne j, \end{cases} \tag{19}$$

được Leopold Kronecker đưa ra vào năm 1868. Các ký hiệu tổng quát hơn như $(16)$ được K. E. Iverson giới thiệu vào năm 1962; vì vậy $(16)$ thường được gọi là *quy ước Iverson* (*Iverson's convention*). [Xem D. E. Knuth, *AMM* **99** (1992), 403–422.]

Có một ký hiệu dành cho tích, hoàn toàn tương tự với ký hiệu dành cho tổng của chúng ta: Ký hiệu

$$\prod_{R(j)} a_j \tag{20}$$

biểu thị tích của tất cả các $a_j$ mà tại đó số nguyên $j$ thỏa mãn $R(j)$. Nếu không tồn tại số nguyên $j$ nào như vậy, tích được định nghĩa là có giá trị bằng $1$ (*chứ không phải* $0$).

Các phép biến đổi (b), (c), và (d) đều hợp lệ đối với ký hiệu $\prod$ cũng như đối với ký hiệu $\sum$, chỉ với những điều chỉnh đơn giản thích hợp. Các bài tập ở cuối mục này đưa ra một số ví dụ về việc sử dụng ký hiệu tích.

Chúng ta khép lại mục này bằng việc đề cập đến một ký hiệu khác cho tổng bội thường rất tiện lợi: Một dấu $\sum$ duy nhất có thể được sử dụng kèm với một hoặc nhiều quan hệ theo *nhiều* biến chỉ số, mang ý nghĩa là tổng được lấy trên mọi tổ hợp của các biến thỏa mãn các điều kiện đó. Ví dụ,

$$\sum_{0 \le i \le n} \sum_{0 \le j \le n} a_{ij} = \sum_{0 \le i, j \le n} a_{ij}; \qquad \sum_{0 \le i \le n} \sum_{0 \le j \le i} a_{ij} = \sum_{0 \le j \le i \le n} a_{ij}.$$

Ký hiệu này không ưu tiên một chỉ số lấy tổng nào hơn chỉ số nào khác, nên nó cho phép ta suy ra $(10)$ theo một cách mới:

$$\begin{aligned}
\sum_{i=1}^n \sum_{j=1}^i a_{ij} = \sum_{i,j} a_{ij} [1 \le i \le n][1 \le j \le i] &= \sum_{i,j} a_{ij} [1 \le j \le n][j \le i \le n] \\
&= \sum_{j=1}^n \sum_{i=j}^n a_{ij},
\end{aligned}$$

sử dụng sự kiện $[1 \le i \le n][1 \le j \le i] = [1 \le j \le i \le n] = [1 \le j \le n][j \le i \le n]$. Phương trình tổng quát hơn $(9)$ cũng được suy ra theo cách tương tự từ đồng nhất thức

$$\bigl[R(i)\bigr] \bigl[S(i, j)\bigr] = \bigl[R(i)\text{ và }S(i, j)\bigr] = \bigl[S'(j)\bigr] \bigl[R'(i, j)\bigr]. \tag{21}$$

<!-- [Vol. 1 | Book Page 34 | PDF Page 50] -->

Một ví dụ nữa minh họa cho tính hữu ích của phép lấy tổng theo nhiều chỉ số là

$$\sum_{\substack{j_1 + \cdots + j_n = n \\ j_1 \ge \cdots \ge j_n \ge 0}} a_{j_1 \dots j_n}, \tag{22}$$

trong đó $a$ là một biến có $n$ chỉ số dưới; chẳng hạn, nếu $n = 5$ thì ký hiệu này đại diện cho

$$a_{11111} + a_{21110} + a_{22100} + a_{31100} + a_{32000} + a_{41000} + a_{50000}.$$

(Xem các nhận xét về phân hoạch của một số trong Mục 1.2.1.)

---

### BÀI TẬP — Bộ thứ nhất (EXERCISES — First Set)

**1.** $[01]$ Ký hiệu $\sum_{1 \le j \le n} a_j$ có nghĩa là gì, nếu $n = 3.14$?

**2.** $[10]$ Không sử dụng ký hiệu $\sum$, hãy viết tường minh biểu thức tương đương của

$$\sum_{0 \le n \le 5} \frac{1}{2n + 1},$$

và cả biểu thức tương đương của

$$\sum_{0 \le n^2 \le 5} \frac{1}{2n^2 + 1}.$$

**► 3.** $[13]$ Hãy giải thích tại sao hai kết quả của bài tập trước lại khác nhau, bất chấp quy tắc (b).

**4.** $[10]$ Không sử dụng ký hiệu $\sum$, hãy viết tường minh biểu thức tương đương của mỗi vế trong Phương trình $(10)$ dưới dạng một tổng của các tổng cho trường hợp $n = 3$.

**► 5.** $[HM20]$ Chứng minh rằng quy tắc (a) hợp lệ đối với các chuỗi vô hạn tùy ý, miễn là các chuỗi đó hội tụ.

**6.** $[HM20]$ Chứng minh rằng quy tắc (d) hợp lệ đối với một chuỗi vô hạn tùy ý, miễn là bất kỳ ba trong bốn tổng đó tồn tại.

**7.** $[HM23]$ Cho $c$ là một số nguyên, hãy chỉ ra rằng $\sum_{R(j)} a_j = \sum_{R(c-j)} a_{c-j}$, ngay cả khi cả hai chuỗi đều là vô hạn.

**8.** $[HM25]$ Hãy tìm một ví dụ về các chuỗi vô hạn mà tại đó Phương trình $(7)$ bị sai.

**► 9.** $[05]$ Phép biến đổi suy ra Phương trình $(14)$ có còn hợp lệ không nếu $n = -1$?

**10.** $[05]$ Phép biến đổi suy ra Phương trình $(14)$ có còn hợp lệ không nếu $n = -2$?

**11.** $[03]$ Vế phải của Phương trình $(14)$ phải bằng bao nhiêu nếu $x = 1$?

**12.** $[10]$ Giá trị của $1 + \frac{1}{7} + \frac{1}{49} + \frac{1}{343} + \cdots + \bigl(\frac{1}{7}\bigr)^n$ là bao nhiêu?

**13.** $[10]$ Sử dụng Phương trình $(15)$ và giả sử rằng $m \le n$, hãy tính $\sum_{j=m}^n j$.

**14.** $[11]$ Sử dụng kết quả của bài tập trước, hãy tính $\sum_{j=m}^n \sum_{k=r}^s jk$.

**► 15.** $[M22]$ Hãy tính tổng $1 \times 2 + 2 \times 2^2 + 3 \times 2^3 + \cdots + n2^n$ với các giá trị nhỏ của $n$. Bạn có nhận ra quy luật hình thành trong các con số này không? Nếu không, hãy khám phá ra nó bằng các phép biến đổi tương tự như những phép biến đổi dẫn tới Phương trình $(14)$.

<!-- [Vol. 1 | Book Page 35 | PDF Page 51] -->

**16.** $[M22]$ Chứng minh rằng

$$\sum_{j=0}^n jx^j = \frac{nx^{n+2} - (n + 1)x^{n+1} + x}{(x - 1)^2},$$

nếu $x \ne 1$, mà không sử dụng quy nạp toán học.

**► 17.** $[M00]$ Cho $S$ là một tập hợp các số nguyên. Giá trị của $\sum_{j \in S} 1$ là gì?

**18.** $[M20]$ Hãy chỉ ra cách đổi thứ tự lấy tổng như trong Phương trình $(9)$, biết rằng $R(i)$ là quan hệ "$n$ là bội số của $i$" và $S(i, j)$ là quan hệ "$1 \le j < i$".

**19.** $[20]$ Giá trị của $\sum_{j=m}^n (a_j - a_{j-1})$ là gì?

**► 20.** $[25]$ Tiến sĩ I. J. Matrix đã quan sát thấy một dãy các công thức đáng kinh ngạc:

$$9 \times 1 + 2 = 11,\ 9 \times 12 + 3 = 111,\ 9 \times 123 + 4 = 1111,\ 9 \times 1234 + 5 = 11111.$$

- a) Hãy viết phát hiện vĩ đại của vị tiến sĩ đáng kính thông qua ký hiệu $\sum$.
- b) Đáp số của bạn ở phần (a) chắc chắn có liên quan đến con số $10$ với vai trò là cơ số của hệ thập phân; hãy tổng quát hóa công thức này để thu được một công thức có thể hoạt động đúng trong bất kỳ cơ số $b$ nào.
- c) Hãy chứng minh công thức của bạn ở phần (b) bằng cách sử dụng các công thức đã thiết lập trong phần văn bản chính hoặc trong bài tập 16 ở trên.

**► 21.** $[M25]$ Hãy suy ra quy tắc (d) từ quy tắc (a), bằng cách sử dụng ký hiệu ngoặc vuông $(16)$.

**► 22.** $[20]$ Hãy phát biểu các công thức tương tự thích hợp của các Phương trình $(5)$, $(7)$, $(8)$, và $(11)$ dành cho *tích* thay vì tổng.

**23.** $[10]$ Giải thích tại sao việc định nghĩa $\sum_{R(j)} a_j$ và $\prod_{R(j)} a_j$ lần lượt bằng $0$ và $1$ khi không có số nguyên nào thỏa mãn $R(j)$ lại là một ý tưởng hay.

**24.** $[20]$ Giả sử $R(j)$ chỉ đúng với hữu hạn giá trị $j$. Bằng quy nạp theo số lượng các số nguyên thỏa mãn $R(j)$, hãy chứng minh rằng $\log_b \prod_{R(j)} a_j = \sum_{R(j)} (\log_b a_j)$, giả sử rằng mọi $a_j > 0$.

**► 25.** $[15]$ Hãy xét chuỗi biến đổi sau đây; có điều gì sai sót không?

$$\Biggl( \sum_{i=1}^n a_i \Biggr) \Biggl( \sum_{j=1}^n \frac{1}{a_j} \Biggr) = \sum_{1 \le i \le n} \sum_{1 \le j \le n} \frac{a_i}{a_j} = \sum_{1 \le i \le n} \sum_{1 \le i \le n} \frac{a_i}{a_i} = \sum_{i=1}^n 1 = n.$$

**26.** $[25]$ Chỉ ra rằng $\prod_{i=0}^n \prod_{j=0}^i a_i a_j$ có thể được biểu diễn theo $\prod_{i=0}^n a_i$ bằng cách biến đổi ký hiệu $\prod$ như đã phát biểu trong bài tập 22.

**27.** $[M20]$ Hãy tổng quát hóa kết quả của bài tập 1.2.1–9 bằng cách chứng minh rằng

$$\prod_{j=1}^n (1 - a_j) \ge 1 - \sum_{j=1}^n a_j,$$

giả sử rằng $0 < a_j < 1$.

**28.** $[M22]$ Tìm một công thức đơn giản cho $\prod_{j=2}^n (1 - 1/j^2)$.

**► 29.** $[M30]$ (a) Hãy biểu diễn $\sum_{i=0}^n \sum_{j=0}^i \sum_{k=0}^j a_i a_j a_k$ thông qua ký hiệu tổng bội được giải thích ở cuối mục. (b) Biểu diễn cùng tổng đó theo $\sum_{i=0}^n a_i$, $\sum_{i=0}^n a_i^2$, và $\sum_{i=0}^n a_i^3$ [xem Phương trình $(13)$].

<!-- [Vol. 1 | Book Page 36 | PDF Page 52] -->

**► 30.** $[M23]$ (J. Binet, 1812.) Không sử dụng quy nạp, hãy chứng minh đồng nhất thức

$$\Biggl( \sum_{j=1}^n a_j x_j \Biggr) \Biggl( \sum_{j=1}^n b_j y_j \Biggr) = \Biggl( \sum_{j=1}^n a_j y_j \Biggr) \Biggl( \sum_{j=1}^n b_j x_j \Biggr) + \sum_{1 \le j < k \le n} (a_j b_k - a_k b_j)(x_j y_k - x_k y_j).$$

[Một trường hợp đặc biệt quan trọng nảy sinh khi $w_1, \dots, w_n, z_1, \dots, z_n$ là các số phức tùy ý và ta đặt $a_j = w_j$, $b_j = \bar{z}_j$, $x_j = \bar{w}_j$, $y_j = z_j$:

$$\Biggl( \sum_{j=1}^n |w_j|^2 \Biggr) \Biggl( \sum_{j=1}^n |z_j|^2 \Biggr) = \Biggl| \sum_{j=1}^n w_j z_j \Biggr|^2 + \sum_{1 \le j < k \le n} |w_j \bar{z}_k - w_k \bar{z}_j|^2.$$

Các số hạng $|w_j \bar{z}_k - w_k \bar{z}_j|^2$ đều không âm, nên *bất đẳng thức Cauchy–Schwarz* (*Cauchy–Schwarz inequality*) nổi tiếng

$$\Biggl( \sum_{j=1}^n |w_j|^2 \Biggr) \Biggl( \sum_{j=1}^n |z_j|^2 \Biggr) \ge \Biggl| \sum_{j=1}^n w_j z_j \Biggr|^2$$

là một hệ quả của công thức Binet.]

**31.** $[M20]$ Sử dụng công thức Binet để biểu diễn tổng $\sum_{1 \le j < k \le n} (u_j - u_k)(v_j - v_k)$ theo $\sum_{j=1}^n u_j v_j$, $\sum_{j=1}^n u_j$, và $\sum_{j=1}^n v_j$.

**32.** $[M20]$ Chứng minh rằng

$$\prod_{j=1}^n \sum_{i=1}^m a_{ij} = \sum_{1 \le i_1, \dots, i_n \le m} a_{i_1 1} \dots a_{i_n n}.$$

**► 33.** $[M30]$ Một buổi tối nọ, Tiến sĩ Matrix đã khám phá ra một số công thức thậm chí có thể được xếp vào hàng đáng kinh ngạc hơn cả những công thức ở bài tập 20:

$$\begin{aligned}
\frac{1}{(a - b)(a - c)} + \frac{1}{(b - a)(b - c)} + \frac{1}{(c - a)(c - b)} &= 0, \\
\frac{a}{(a - b)(a - c)} + \frac{b}{(b - a)(b - c)} + \frac{c}{(c - a)(c - b)} &= 0, \\
\frac{a^2}{(a - b)(a - c)} + \frac{b^2}{(b - a)(b - c)} + \frac{c^2}{(c - a)(c - b)} &= 1, \\
\frac{a^3}{(a - b)(a - c)} + \frac{b^3}{(b - a)(b - c)} + \frac{c^3}{(c - a)(c - b)} &= a + b + c.
\end{aligned}$$

Hãy chứng minh rằng các công thức này là trường hợp đặc biệt của một quy luật tổng quát; cho $x_1, x_2, \dots, x_n$ là các số phân biệt, hãy chỉ ra rằng

$$\sum_{j=1}^n \Biggl( x_j^r \bigg/ \prod_{\substack{1 \le k \le n \\ k \ne j}} (x_j - x_k) \Biggr) = \begin{cases} 0, & \text{nếu } 0 \le r < n - 1; \\ 1, & \text{nếu } r = n - 1; \\ \sum_{j=1}^n x_j, & \text{nếu } r = n. \end{cases}$$

**34.** $[M25]$ Chứng minh rằng

$$\sum_{k=1}^n \frac{\prod_{1 \le r \le n,\, r \ne m} (x + k - r)}{\prod_{1 \le r \le n,\, r \ne k} (k - r)} = 1,$$

<!-- [Vol. 1 | Book Page 37 | PDF Page 53] -->

miễn là $1 \le m \le n$ và $x$ tùy ý. Ví dụ, nếu $n = 4$ và $m = 2$, thì

$$\frac{x(x - 2)(x - 3)}{(-1)(-2)(-3)} + \frac{(x + 1)(x - 1)(x - 2)}{(1)(-1)(-2)} + \frac{(x + 2)x(x - 1)}{(2)(1)(-1)} + \frac{(x + 3)(x + 1)x}{(3)(2)(1)} = 1.$$

**35.** $[HM20]$ Ký hiệu $\sup_{R(j)} a_j$ được dùng để chỉ cận trên đúng (*least upper bound*) của các phần tử $a_j$, theo cách hoàn toàn tương tự với các ký hiệu $\sum$ và $\prod$. (Khi $R(j)$ chỉ được thỏa mãn với hữu hạn giá trị $j$, ký hiệu $\max_{R(j)} a_j$ thường được dùng để biểu thị cùng đại lượng đó.) Hãy chỉ ra cách điều chỉnh các quy tắc (a), (b), (c), và (d) để biến đổi *ký hiệu này*. Nói riêng, hãy thảo luận công thức tương tự sau đây của quy tắc (a):

$$\bigl(\sup_{R(i)} a_i\bigr) + \bigl(\sup_{S(j)} b_j\bigr) = \sup_{R(i)} \bigl(\sup_{S(j)} (a_i + b_j)\bigr),$$

và đưa ra một định nghĩa thích hợp cho ký hiệu này khi $R(j)$ *không* được thỏa mãn với bất kỳ $j$ nào.

---

### BÀI TẬP — Bộ thứ hai (EXERCISES — Second Set)

*Định thức và ma trận* (*Determinants and matrices*). Các bài toán thú vị sau đây dành cho những độc giả đã từng ít nhất làm quen với phần mở đầu về định thức và lý thuyết ma trận sơ cấp. Một định thức có thể được tính bằng cách kết hợp khéo léo các phép toán: (a) đưa một thừa số chung ra ngoài một hàng hoặc một cột; (b) cộng một bội của hàng (hoặc cột) này vào một hàng (hoặc cột) khác; (c) khai triển theo phần phụ đại số (*cofactors*). Phiên bản đơn giản nhất và được sử dụng thường xuyên nhất của phép toán (c) là chỉ việc xóa bỏ toàn bộ hàng đầu tiên và cột đầu tiên, miễn là phần tử ở góc trên bên trái bằng $+1$ và tất cả các phần tử còn lại trên toàn bộ hàng đầu tiên hoặc toàn bộ cột đầu tiên đều bằng $0$; sau đó tính định thức cấp nhỏ hơn thu được. Một cách tổng quát, *phần phụ đại số* (*cofactor*) của một phần tử $a_{ij}$ trong một định thức cấp $n \times n$ bằng $(-1)^{i+j}$ nhân với định thức cấp $(n - 1) \times (n - 1)$ thu được bằng cách xóa bỏ hàng và cột chứa $a_{ij}$. Giá trị của một định thức bằng $\sum a_{ij} \cdot \text{cofactor}(a_{ij})$, trong đó tổng được lấy với $i$ hoặc $j$ giữ cố định còn chỉ số kia chạy từ $1$ đến $n$.

Nếu $(b_{ij})$ là *ma trận nghịch đảo* (*inverse*) của ma trận $(a_{ij})$, thì $b_{ij}$ bằng phần phụ đại số của $a_{ji}$ (*chứ không phải* $a_{ij}$), chia cho định thức của toàn bộ ma trận.

Các loại ma trận sau đây có tầm quan trọng đặc biệt:

$$\begin{array}{c@{\qquad\qquad}c}
\textit{Ma trận Vandermonde,} & \textit{Ma trận tổ hợp (Combinatorial matrix),} \\[4pt]
a_{ij} = x_j^i & a_{ij} = y + \delta_{ij}x \\[6pt]
\begin{pmatrix}
x_1 & x_2 & \dots & x_n \\
x_1^2 & x_2^2 & \dots & x_n^2 \\
\vdots & & & \vdots \\
x_1^n & x_2^n & \dots & x_n^n
\end{pmatrix}
&
\begin{pmatrix}
x + y & y & \dots & y \\
y & x + y & \dots & y \\
\vdots & & & \vdots \\
y & y & \dots & x + y
\end{pmatrix}
\end{array}$$

$$\begin{array}{c}
\textit{Ma trận Cauchy,} \\[4pt]
a_{ij} = 1/(x_i + y_j) \\[6pt]
\begin{pmatrix}
1/(x_1 + y_1) & 1/(x_1 + y_2) & \dots & 1/(x_1 + y_n) \\
1/(x_2 + y_1) & 1/(x_2 + y_2) & \dots & 1/(x_2 + y_n) \\
\vdots & & & \vdots \\
1/(x_n + y_1) & 1/(x_n + y_2) & \dots & 1/(x_n + y_n)
\end{pmatrix}
\end{array}$$

<!-- [Vol. 1 | Book Page 38 | PDF Page 54] -->

**36.** $[M23]$ Chỉ ra rằng định thức của ma trận tổ hợp bằng $x^{n-1}(x + ny)$.

**► 37.** $[M24]$ Chỉ ra rằng định thức của ma trận Vandermonde bằng

$$\prod_{1 \le j \le n} x_j \prod_{1 \le i < j \le n} (x_j - x_i).$$

**► 38.** $[M25]$ Chỉ ra rằng định thức của ma trận Cauchy bằng

$$\prod_{1 \le i < j \le n} (x_j - x_i)(y_j - y_i) \bigg/ \prod_{1 \le i, j \le n} (x_i + y_j).$$

**39.** $[M23]$ Chỉ ra rằng nghịch đảo của một ma trận tổ hợp cũng là một ma trận tổ hợp với các phần tử $b_{ij} = \bigl(-y + \delta_{ij}(x + ny)\bigr) / x(x + ny)$.

**40.** $[M24]$ Chỉ ra rằng nghịch đảo của ma trận Vandermonde được cho bởi

$$b_{ij} = \Biggl( \sum_{\substack{1 \le k_1 < \cdots < k_{n-j} \le n \\ k_1, \dots, k_{n-j} \ne i}} (-1)^{j-1} x_{k_1} \dots x_{k_{n-j}} \Biggr) \bigg/ x_i \prod_{\substack{1 \le k \le n \\ k \ne i}} (x_k - x_i).$$

Đừng hoảng sợ trước tổng phức tạp ở tử số — đó chẳng qua chỉ là hệ số của $x^{j-1}$ trong đa thức $(x_1 - x) \dots (x_n - x)/(x_i - x)$.

**41.** $[M26]$ Chỉ ra rằng nghịch đảo của ma trận Cauchy được cho bởi

$$b_{ij} = \Biggl( \prod_{1 \le k \le n} (x_j + y_k)(x_k + y_i) \Biggr) \bigg/ (x_j + y_i) \Biggl( \prod_{\substack{1 \le k \le n \\ k \ne j}} (x_j - x_k) \Biggr) \Biggl( \prod_{\substack{1 \le k \le n \\ k \ne i}} (y_i - y_k) \Biggr).$$

**42.** $[M18]$ Tổng của tất cả $n^2$ phần tử trong ma trận nghịch đảo của ma trận tổ hợp bằng bao nhiêu?

**43.** $[M24]$ Tổng của tất cả $n^2$ phần tử trong ma trận nghịch đảo của ma trận Vandermonde bằng bao nhiêu? [*Gợi ý:* Sử dụng bài tập 33.]

**► 44.** $[M26]$ Tổng của tất cả $n^2$ phần tử trong ma trận nghịch đảo của ma trận Cauchy bằng bao nhiêu?

**► 45.** $[M25]$ Một *ma trận Hilbert* (*Hilbert matrix*), đôi khi được gọi là một đoạn cấp $n \times n$ của ma trận Hilbert (vô hạn), là một ma trận có $a_{ij} = 1/(i + j - 1)$. Hãy chỉ ra rằng đây là một trường hợp đặc biệt của ma trận Cauchy, tìm nghịch đảo của nó, chứng minh rằng mỗi phần tử của ma trận nghịch đảo là một số nguyên, và chỉ ra rằng tổng của tất cả các phần tử của ma trận nghịch đảo bằng $n^2$. (*Ghi chú:* Các ma trận Hilbert thường được dùng để kiểm thử các thuật toán tính toán ma trận khác nhau, bởi vì chúng mất ổn định về mặt số học (*numerically unstable*) và có ma trận nghịch đảo đã biết trước. Tuy nhiên, sẽ là một sai lầm nếu so sánh ma trận nghịch đảo *đã biết* trong bài tập này với ma trận nghịch đảo *tính được* của một ma trận Hilbert, bởi vì ma trận đem đi nghịch đảo phải được biểu diễn trước bằng các số làm tròn; nghịch đảo của một ma trận Hilbert xấp xỉ sẽ hơi khác so với nghịch đảo của ma trận Hilbert chính xác do sự mất ổn định hiện hữu. Vì các phần tử của ma trận nghịch đảo là các số nguyên, và vì ma trận nghịch đảo cũng mất ổn định không kém gì ma trận ban đầu, nên ma trận nghịch đảo có thể được chỉ định chính xác tuyệt đối, và người ta có thể thử nghịch đảo lại chính ma trận nghịch đảo đó. Tuy nhiên, các số nguyên xuất hiện trong ma trận nghịch đảo lại khá lớn.) Lời giải của bài toán này đòi hỏi kiến thức sơ cấp về giai thừa và hệ số nhị thức, sẽ được thảo luận trong các Mục 1.2.5 và 1.2.6.

**► 46.** $[M30]$ Cho $A$ là một ma trận cấp $m \times n$, và $B$ là một ma trận cấp $n \times m$. Với $1 \le j_1, j_2, \dots, j_m \le n$, gọi $A_{j_1 j_2 \dots j_m}$ là ma trận cấp $m \times m$ gồm các cột

<!-- [Vol. 1 | Book Page 39 | PDF Page 55] -->

$j_1, \dots, j_m$ của $A$, và gọi $B_{j_1 j_2 \dots j_m}$ là ma trận cấp $m \times m$ gồm các hàng $j_1, \dots, j_m$ của $B$. Hãy chứng minh *đồng nhất thức Binet–Cauchy* (*Binet–Cauchy identity*)

$$\det(AB) = \sum_{1 \le j_1 < j_2 < \cdots < j_m \le n} \det(A_{j_1 j_2 \dots j_m}) \det(B_{j_1 j_2 \dots j_m}).$$

(Lưu ý các trường hợp đặc biệt: (i) $m = n$, (ii) $m = 1$, (iii) $B = A^T$, (iv) $m > n$, (v) $m = 2$.)

**47.** $[M27]$ (C. Krattenthaler.) Chứng minh rằng

$$\det \begin{pmatrix}
(x + q_2)(x + q_3) & (x + p_1)(x + q_3) & (x + p_1)(x + p_2) \\
(y + q_2)(y + q_3) & (y + p_1)(y + q_3) & (y + p_1)(y + p_2) \\
(z + q_2)(z + q_3) & (z + p_1)(z + q_3) & (z + p_1)(z + p_2)
\end{pmatrix} = (x - y)(x - z)(y - z)(p_1 - q_2)(p_1 - q_3)(p_2 - q_3),$$

và hãy tổng quát hóa phương trình này thành một đồng nhất thức cho định thức cấp $n \times n$ theo $3n - 2$ biến $x_1, \dots, x_n, p_1, \dots, p_{n-1}, q_2, \dots, q_n$. Hãy so sánh công thức của bạn với kết quả của bài tập 38.
