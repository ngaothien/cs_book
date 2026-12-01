<!-- [Vol. 1 | Book Page 79 | PDF Page 95] -->

### 1.2.8. Các số Fibonacci (Fibonacci Numbers)

Dãy số

$$0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \dots, \tag{1}$$

trong đó mỗi số là tổng của hai số đứng liền trước nó, đóng một vai trò quan trọng trong ít nhất cả tá thuật toán tưởng chừng như không liên quan đến nhau mà chúng ta sẽ nghiên cứu sau này. Các số trong dãy này được ký hiệu bởi $F_n$, và chúng ta định nghĩa chúng một cách hình thức như sau:

$$F_0 = 0; \qquad F_1 = 1; \qquad F_{n+2} = F_{n+1} + F_n, \quad n \ge 0. \tag{2}$$

Dãy số nổi tiếng này đã được công bố vào năm 1202 bởi Leonardo Pisano (Leonardo xứ Pisa), người đôi khi được gọi là Leonardo Fibonacci (*Filius Bonaccii*, con trai của Bonaccio). Tác phẩm *Liber Abaci* (Sách về Bàn tính) của ông có chứa bài tập sau đây: "Có bao nhiêu cặp thỏ có thể được sinh ra từ một cặp thỏ duy nhất trong vòng một năm?" Để giải bài toán này, chúng ta được yêu cầu giả sử rằng mỗi cặp thỏ sinh ra một cặp thỏ con mới vào mỗi tháng, và mỗi cặp thỏ mới bắt đầu có khả năng sinh sản khi tròn một tháng tuổi. Hơn nữa, những con thỏ không bao giờ chết. Sau một tháng sẽ có $2$ cặp thỏ; sau hai tháng sẽ có $3$ cặp; tháng tiếp theo, cặp thỏ ban đầu và cặp thỏ sinh ra trong tháng thứ nhất đều sẽ cho ra đời một cặp mới và tổng cộng sẽ có $5$ cặp; và cứ tiếp tục như vậy.

Fibonacci vượt xa mọi người đương thời để trở thành nhà toán học châu Âu vĩ đại nhất thời Trung Cổ. Ông đã nghiên cứu công trình của al-Khwārizmī (người mà thuật ngữ "algorithm" [thuật toán] được đặt theo tên, xem Mục 1.1) và ông đã bổ sung vô số đóng góp nguyên bản vào số học và hình học. Các tác phẩm của Fibonacci đã được in lại vào năm 1857 [B. Boncompagni, *Scritti di Leonardo Pisano* (Rome, 1857–1862), 2 tập; $F_n$ xuất hiện trong Tập 1, 283–285]. Bài toán con thỏ của ông tất nhiên không được đặt ra như một ứng dụng thực tế cho sinh học và sự bùng nổ dân số; nó chỉ là một bài tập về phép cộng. Thực tế, nó vẫn tạo nên một bài tập máy tính khá hay về phép cộng (xem bài tập 3);

<!-- [Vol. 1 | Book Page 80 | PDF Page 96] -->

Fibonacci đã viết: "Có thể thực hiện [phép cộng] theo trình tự này cho một số lượng tháng vô hạn."

Trước khi Fibonacci viết tác phẩm của mình, dãy số $F_n$ đã được thảo luận bởi các học giả Ấn Độ, những người từ lâu đã quan tâm đến các mẫu nhịp điệu được tạo thành từ các nốt hoặc âm tiết một phách và hai phách. Số lượng các nhịp điệu như vậy có tổng cộng $n$ phách là $F_{n+1}$; do đó cả Gopāla (trước năm 1135) và Hemachandra (khoảng năm 1150) đều đã nhắc đến các số $1, 2, 3, 5, 8, 13, 21, \dots$ một cách tường minh. [Xem P. Singh, *Historia Math.* **12** (1985), 229–244; xem thêm bài tập 4.5.3–32.]

Cùng dãy số đó cũng xuất hiện trong công trình năm 1611 của Johann Kepler, khi ông đang suy ngẫm về những con số mà ông nhìn thấy xung quanh mình [J. Kepler, *The Six-Cornered Snowflake* (Oxford: Clarendon Press, 1966), 21]. Có lẽ Kepler không hề biết đến việc Fibonacci đã từng nhắc sơ qua về dãy số này. Các số Fibonacci thường xuyên được quan sát thấy trong tự nhiên, có lẽ vì những lý do tương tự như các giả thiết ban đầu của bài toán con thỏ. [Xem Conway và Guy, *The Book of Numbers* (New York: Copernicus, 1996), 113–126, để có một lời giải thích đặc biệt sáng sủa.]

Dấu hiệu đầu tiên về mối liên hệ mật thiết giữa $F_n$ và các thuật toán đã được đưa ra ánh sáng vào năm 1837, khi É. Léger sử dụng dãy Fibonacci để nghiên cứu tính hiệu quả của thuật toán Euclid. Ông nhận thấy rằng nếu các số $m$ và $n$ trong Thuật toán 1.1E không lớn hơn $F_k$, thì bước E2 sẽ được thực hiện nhiều nhất là $k + 1$ lần. Đây là ứng dụng thực tế đầu tiên của dãy Fibonacci. (Xem Định lý 4.5.3F.) Trong những năm 1870, nhà toán học É. Lucas đã thu được những kết quả rất sâu sắc về các số Fibonacci, và đặc biệt ông đã sử dụng chúng để chứng minh rằng số có 39 chữ số $2^{127} - 1$ là số nguyên tố. Lucas đã đặt tên "các số Fibonacci" cho dãy $\langle F_n \rangle$, và cái tên đó đã được sử dụng kể từ đó đến nay.

Chúng ta đã khảo sát sơ lược dãy Fibonacci trong Mục 1.2.1 (Phương trình $(3)$ và bài tập 4), nơi chúng ta thấy rằng $\phi^{n-2} \le F_n \le \phi^{n-1}$ nếu $n$ là một số nguyên dương và nếu

$$\phi = \frac{1}{2}(1 + \sqrt{5}). \tag{3}$$

Ngay sau đây chúng ta sẽ thấy rằng đại lượng $\phi$ này có mối liên hệ mật thiết với các số Fibonacci.

Bản thân con số $\phi$ cũng có một lịch sử rất thú vị. Euclid gọi nó là "tỷ số ngoại và trung" ("extreme and mean ratio"); tỷ số của $A$ trên $B$ bằng tỷ số của $A + B$ trên $A$, nếu tỷ số của $A$ trên $B$ là $\phi$. Các tác giả thời Phục Hưng gọi nó là "tỷ lệ thần thánh" ("divine proportion"); và trong thế kỷ vừa qua nó thường được gọi là "tỷ lệ vàng" ("golden ratio"). Nhiều nghệ sĩ và nhà văn đã nói rằng tỷ lệ của $\phi$ trên $1$ là tỷ lệ mang lại cảm giác thẩm mỹ hài hòa nhất, và ý kiến của họ cũng được xác nhận dưới góc độ thẩm mỹ lập trình máy tính. Để biết câu chuyện về $\phi$, hãy xem bài báo xuất sắc "The Golden Section, Phyllotaxis, and Wythoff's Game," của H. S. M. Coxeter, *Scripta Math.* **19** (1953), 135–143; xem thêm Chương 8 của cuốn *The 2nd Scientific American Book of Mathematical Puzzles and Diversions*, của Martin Gardner (New York: Simon and Schuster, 1961). Một số lời đồn đại phổ biến về $\phi$ đã được George Markowsky bác bỏ trong *College Math. J.* **23** (1992), 2–19. Sự kiện tỷ số $F_{n+1}/F_n$ tiến tới $\phi$ đã được biết đến bởi bậc thầy tính toán châu Âu thời kỳ đầu là

<!-- [Vol. 1 | Book Page 81 | PDF Page 97] -->

Simon Jacob, người qua đời năm 1564 [xem P. Schreiber, *Historia Math.* **22** (1995), 422–424].

Các ký hiệu mà chúng ta đang sử dụng trong mục này có phần hơi bình dân. Trong phần lớn các tài liệu toán học chuyên sâu, $F_n$ được gọi là $u_n$, và $\phi$ được gọi là $\tau$. Các ký hiệu của chúng ta hầu như được sử dụng phổ biến trong toán học giải trí (và cả một số tài liệu thiếu nghiêm túc!) và chúng đang nhanh chóng được sử dụng rộng rãi hơn. Ký hiệu $\phi$ bắt nguồn từ tên của nghệ sĩ Hy Lạp Phidias, người được cho là đã thường xuyên sử dụng tỷ lệ vàng trong các tác phẩm điêu khắc của mình. Ký hiệu $F_n$ phù hợp với ký hiệu được dùng trong tạp chí *Fibonacci Quarterly*, nơi độc giả có thể tìm thấy vô số sự kiện về dãy Fibonacci. Một tài liệu tham khảo tốt cho các công trình cổ điển về $F_n$ là Chương 17 trong cuốn *History of the Theory of Numbers* **1** của L. E. Dickson (Carnegie Inst. of Washington, 1919).

Các số Fibonacci thỏa mãn nhiều đồng nhất thức thú vị, một số trong đó xuất hiện trong các bài tập ở cuối mục này. Một trong những hệ thức thường được khám phá ra nhất, được Kepler nhắc đến trong một bức thư ông viết năm 1608 nhưng được công bố lần đầu tiên bởi J. D. Cassini [*Histoire Acad. Roy. Paris* **1** (1680), 201], là

$$F_{n+1}F_{n-1} - F_n^2 = (-1)^n, \tag{4}$$

vốn dễ dàng được chứng minh bằng quy nạp. Một cách cầu kỳ hơn để chứng minh cùng công thức đó bắt đầu bằng một phép chứng minh quy nạp đơn giản cho đồng nhất thức ma trận

$$\begin{pmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}^n. \tag{5}$$

Sau đó chúng ta có thể lấy định thức ở cả hai vế của phương trình này.

Hệ thức $(4)$ cho thấy rằng $F_n$ và $F_{n+1}$ là nguyên tố cùng nhau, vì bất kỳ ước chung nào cũng phải là một ước của $(-1)^n$.

Từ định nghĩa $(2)$ chúng ta tìm thấy ngay lập tức rằng

$$F_{n+3} = F_{n+2} + F_{n+1} = 2F_{n+1} + F_n; \qquad F_{n+4} = 3F_{n+1} + 2F_n;$$

và, một cách tổng quát, bằng quy nạp ta có

$$F_{n+m} = F_m F_{n+1} + F_{m-1} F_n \tag{6}$$

với mọi số nguyên dương $m$.

Nếu chúng ta lấy $m$ là một bội số của $n$ trong Phương trình $(6)$, chúng ta tìm thấy bằng quy nạp rằng

$$F_{nk}\text{ là một bội số của }F_k.$$

Như vậy cứ mỗi số thứ ba thì là số chẵn, cứ mỗi số thứ tư thì là bội của $3$, cứ mỗi số thứ năm thì là bội của $5$, và cứ tiếp tục như thế.

Thực ra, một điều còn mạnh hơn thế rất nhiều cũng đúng. Nếu chúng ta viết $\gcd(m, n)$ để chỉ ước chung lớn nhất của $m$ và $n$, thì một định lý khá đáng ngạc nhiên sẽ xuất hiện:

**Định lý A** (É. Lucas, 1876). *Một số là ước của cả $F_m$ và $F_n$ khi và chỉ khi nó là một ước của $F_d$, trong đó $d = \gcd(m, n)$; nói riêng,*

$$\gcd(F_m, F_n) = F_{\gcd(m,n)}. \tag{7}$$

<!-- [Vol. 1 | Book Page 82 | PDF Page 98] -->

*Chứng minh.* Kết quả này được chứng minh bằng cách sử dụng thuật toán Euclid. Chúng ta nhận thấy rằng do Phương trình $(6)$, bất kỳ ước chung nào của $F_m$ và $F_n$ cũng là một ước của $F_{n+m}$; và ngược lại, bất kỳ ước chung nào của $F_{n+m}$ và $F_n$ cũng là một ước của $F_m F_{n+1}$. Vì $F_{n+1}$ nguyên tố cùng nhau với $F_n$, nên một ước chung của $F_{n+m}$ và $F_n$ cũng là ước của $F_m$. Như vậy chúng ta đã chứng minh được rằng, với mọi số $d$,

$$d\text{ là ước của }F_m\text{ và }F_n\text{ khi và chỉ khi }d\text{ là ước của }F_{m+n}\text{ và }F_n. \tag{8}$$

Bây giờ chúng ta sẽ chỉ ra rằng *bất kỳ* dãy số $F_n$ nào mà mệnh đề $(8)$ thỏa mãn và có $F_0 = 0$, đều thỏa mãn Định lý A.

Trước hết, rõ ràng mệnh đề $(8)$ có thể được mở rộng bằng quy nạp theo $k$ thành quy tắc

$$d\text{ là ước của }F_m\text{ và }F_n\text{ khi và chỉ khi }d\text{ là ước của }F_{m+kn}\text{ và }F_n,$$

trong đó $k$ là một số nguyên không âm bất kỳ. Kết quả này có thể được phát biểu ngắn gọn hơn:

$$d\text{ là ước của }F_{m \bmod n}\text{ và }F_n\text{ khi và chỉ khi }d\text{ là ước của }F_m\text{ và }F_n. \tag{9}$$

Bây giờ nếu $r$ là số dư sau phép chia $m$ cho $n$, tức là nếu $r = m \bmod n$, thì các ước chung của $\{F_m, F_n\}$ chính là các ước chung của $\{F_n, F_r\}$. Suy ra rằng trong suốt các thao tác của Thuật toán 1.1E, tập hợp các ước chung của $\{F_m, F_n\}$ vẫn giữ nguyên không đổi khi $m$ và $n$ thay đổi; cuối cùng, khi $r = 0$, các ước chung đơn giản chỉ là các ước của $F_0 = 0$ và $F_{\gcd(m,n)}$. $\blacksquare$

Hầu hết các kết quả quan trọng liên quan đến các số Fibonacci đều có thể được suy ra từ biểu diễn của $F_n$ theo $\phi$, điều mà bây giờ chúng ta sẽ tiến hành thiết lập. Phương pháp mà chúng ta sẽ sử dụng trong phép biến đổi dưới đây cực kỳ quan trọng, và độc giả có thiên hướng toán học nên nghiên cứu nó thật kỹ; chúng ta sẽ nghiên cứu chi tiết cùng phương pháp đó trong mục tiếp theo.

Chúng ta bắt đầu bằng cách thiết lập chuỗi vô hạn

$$\begin{aligned}
G(z) &= F_0 + F_1 z + F_2 z^2 + F_3 z^3 + F_4 z^4 + \cdots \\
&= z + z^2 + 2z^3 + 3z^4 + \cdots.
\end{aligned} \tag{10}$$

Chúng ta không có lý do *tiên nghiệm* (*a priori*) nào để kỳ vọng rằng tổng vô hạn này tồn tại hoặc rằng hàm $G(z)$ có chút gì đó thú vị — nhưng hãy cứ lạc quan và xem chúng ta có thể kết luận được gì về hàm $G(z)$ nếu nó thực sự tồn tại. Ưu điểm của một quy trình như vậy là $G(z)$ là một đại lượng duy nhất đại diện cho *toàn bộ* dãy Fibonacci cùng một lúc; và nếu chúng ta phát hiện ra rằng $G(z)$ là một hàm "đã biết", thì các hệ số của nó có thể được xác định. Chúng ta gọi $G(z)$ là *hàm sinh* (*generating function*) cho dãy $\langle F_n \rangle$.

Bây giờ chúng ta có thể tiến hành khảo sát $G(z)$ như sau:

$$\begin{aligned}
z G(z) &= F_0 z + F_1 z^2 + F_2 z^3 + F_3 z^4 + \cdots, \\
z^2 G(z) &= \phantom{F_0 z + {}} F_0 z^2 + F_1 z^3 + F_2 z^4 + \cdots;
\end{aligned}$$

do đó, bằng phép trừ,

$$\begin{aligned}
(1 - z - z^2)G(z) = F_0 + (F_1 - F_0)z &+ (F_2 - F_1 - F_0)z^2 \\
&+ (F_3 - F_2 - F_1)z^3 + (F_4 - F_3 - F_2)z^4 + \cdots.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 83 | PDF Page 99] -->

Tất cả các số hạng ngoại trừ số hạng thứ hai đều triệt tiêu do định nghĩa của $F_n$, vì vậy biểu thức này bằng $z$. Do đó chúng ta thấy rằng, nếu $G(z)$ tồn tại,

$$G(z) = z/(1 - z - z^2). \tag{11}$$

Thực tế, hàm số này *có thể* được khai triển thành một chuỗi vô hạn theo $z$ (một chuỗi Taylor); làm ngược lại, chúng ta thấy rằng các hệ số của khai triển chuỗi lũy thừa của Phương trình $(11)$ bắt buộc phải là các số Fibonacci.

Bây giờ chúng ta có thể biến đổi $G(z)$ và tìm hiểu thêm về dãy Fibonacci. Mẫu số $1 - z - z^2$ là một phương trình bậc hai với hai nghiệm $\frac{1}{2}(-1 \pm \sqrt{5})$; sau một chút tính toán, chúng ta thấy rằng $G(z)$ có thể được khai triển bằng phương pháp phân thức đơn giản thành dạng

$$G(z) = \frac{1}{\sqrt{5}} \biggl( \frac{1}{1 - \phi z} - \frac{1}{1 - \hat{\phi}z} \biggr), \tag{12}$$

trong đó

$$\hat{\phi} = 1 - \phi = \frac{1}{2}(1 - \sqrt{5}). \tag{13}$$

Đại lượng $1/(1 - \phi z)$ là tổng của chuỗi cấp số nhân vô hạn $1 + \phi z + \phi^2 z^2 + \cdots$, vì vậy chúng ta có

$$G(z) = \frac{1}{\sqrt{5}} (1 + \phi z + \phi^2 z^2 + \cdots - 1 - \hat{\phi}z - \hat{\phi}^2 z^2 - \cdots).$$

Bây giờ chúng ta nhìn vào hệ số của $z^n$, vốn phải bằng $F_n$, và chúng ta tìm thấy rằng

$$F_n = \frac{1}{\sqrt{5}} (\phi^n - \hat{\phi}^n). \tag{14}$$

Đây là một biểu thức dạng đóng quan trọng cho các số Fibonacci, được phát hiện lần đầu tiên bởi A. De Moivre vào đầu thế kỷ mười tám. (Xem *Miscellanea Analytica* (London: 1730), 26–42 của De Moivre, nơi nghiệm cho các hệ thức truy hồi tuyến tính tổng quát được thu nhận về cơ bản theo đúng cách mà chúng ta đã suy ra $(14)$.)

Lẽ ra chúng ta có thể chỉ cần phát biểu Phương trình $(14)$ và chứng minh nó bằng quy nạp. Tuy nhiên, mục đích của phép biến đổi khá dài ở trên là nhằm chỉ ra làm thế nào người ta có thể *khám phá* ra phương trình đó ngay từ đầu, bằng cách sử dụng phương pháp hàm sinh quan trọng, vốn là một kỹ thuật vô giá để giải quyết một loạt các bài toán đa dạng.

Nhiều điều có thể được chứng minh từ Phương trình $(14)$. Trước hết chúng ta nhận thấy rằng $\hat{\phi}$ là một số *âm* ($-0.61803\dots$) có độ lớn nhỏ hơn đơn vị, vì vậy $\hat{\phi}^n$ trở nên rất nhỏ khi $n$ lớn lên. Thực tế, đại lượng $\hat{\phi}^n / \sqrt{5}$ luôn đủ nhỏ để chúng ta có

$$F_n = \phi^n / \sqrt{5} \text{ làm tròn đến số nguyên gần nhất.} \tag{15}$$

Các kết quả khác có thể được thu nhận trực tiếp từ $G(z)$; ví dụ,

$$G(z)^2 = \frac{1}{5} \biggl( \frac{1}{(1 - \phi z)^2} + \frac{1}{(1 - \hat{\phi}z)^2} - \frac{2}{1 - z - z^2} \biggr), \tag{16}$$

<!-- [Vol. 1 | Book Page 84 | PDF Page 100] -->

và hệ số của $z^n$ trong $G(z)^2$ là $\sum_{k=0}^n F_k F_{n-k}$. Do đó chúng ta suy ra rằng

$$\begin{aligned}
\sum_{k=0}^n F_k F_{n-k} &= \frac{1}{5} \bigl( (n + 1)(\phi^n + \hat{\phi}^n) - 2F_{n+1} \bigr) \\
&= \frac{1}{5} \bigl( (n + 1)(F_n + 2F_{n-1}) - 2F_{n+1} \bigr) \\
&= \frac{1}{5}(n - 1)F_n + \frac{2}{5}n F_{n-1}.
\end{aligned} \tag{17}$$

(Bước thứ hai trong phép suy diễn này được suy ra từ kết quả của bài tập 11.)

---

### BÀI TẬP

**1.** $[10]$ Câu trả lời cho bài toán gốc của Leonardo Fibonacci là gì: Có bao nhiêu cặp thỏ hiện diện sau một năm?

**► 2.** $[20]$ Dựa vào Phương trình $(15)$, giá trị xấp xỉ của $F_{1000}$ là bao nhiêu? (Hãy sử dụng các logarit trong Phụ lục A.)

**3.** $[25]$ Viết một chương trình máy tính để tính và in ra $F_1$ đến $F_{1000}$ dưới dạng ký hiệu thập phân. (Bài tập trước xác định kích thước của các con số cần phải xử lý.)

**► 4.** $[14]$ Tìm tất cả các giá trị $n$ sao cho $F_n = n$.

**5.** $[20]$ Tìm tất cả các giá trị $n$ sao cho $F_n = n^2$.

**6.** $[HM10]$ Chứng minh Phương trình $(5)$.

**► 7.** $[15]$ Nếu $n$ không phải là một số nguyên tố, thì $F_n$ cũng không phải là một số nguyên tố (với một ngoại lệ duy nhất). Hãy chứng minh điều này và tìm ngoại lệ đó.

**8.** $[15]$ Trong nhiều trường hợp, việc định nghĩa $F_n$ cho các giá trị $n$ *âm* là rất thuận tiện, bằng cách giả sử rằng $F_{n+2} = F_{n+1} + F_n$ với *mọi* số nguyên $n$. Hãy khám phá khả năng này: $F_{-1}$ là gì? $F_{-2}$ là gì? Liệu $F_{-n}$ có thể được biểu diễn một cách đơn giản theo $F_n$ hay không?

**9.** $[M20]$ Sử dụng các quy ước của bài tập 8, hãy xác định xem các Phương trình $(4)$, $(6)$, $(14)$, và $(15)$ có còn đúng hay không khi các chỉ số dưới được phép là các số nguyên *bất kỳ*.

**10.** $[15]$ Đại lượng $\phi^n / \sqrt{5}$ lớn hơn $F_n$ hay nhỏ hơn $F_n$?

**11.** $[M20]$ Chỉ ra rằng $\phi^n = F_n \phi + F_{n-1}$ và $\hat{\phi}^n = F_n \hat{\phi} + F_{n-1}$, với *mọi* số nguyên $n$.

**► 12.** $[M26]$ Dãy Fibonacci "cấp hai" ("second order" Fibonacci sequence) được định nghĩa bởi quy tắc

$$\mathcal{F}_0 = 0, \qquad \mathcal{F}_1 = 1, \qquad \mathcal{F}_{n+2} = \mathcal{F}_{n+1} + \mathcal{F}_n + F_n.$$

Hãy biểu diễn $\mathcal{F}_n$ theo $F_n$ và $F_{n+1}$. [*Gợi ý:* Sử dụng hàm sinh.]

**► 13.** $[M22]$ Biểu diễn các dãy số sau đây theo các số Fibonacci, khi $r$, $s$, và $c$ là các hằng số cho trước:

- a) $a_0 = r$, $a_1 = s$; $a_{n+2} = a_{n+1} + a_n$, với $n \ge 0$.
- b) $b_0 = 0$, $b_1 = 1$; $b_{n+2} = b_{n+1} + b_n + c$, với $n \ge 0$.

**14.** $[M28]$ Giả sử $m$ là một số nguyên dương cố định. Hãy tìm $a_n$, biết rằng

$$a_0 = 0, \qquad a_1 = 1; \qquad a_{n+2} = a_{n+1} + a_n + \binom{n}{m}, \quad \text{với } n \ge 0.$$

**15.** $[M22]$ Giả sử $f(n)$ và $g(n)$ là các hàm tùy ý, và với $n \ge 0$ đặt

$$\begin{aligned}
a_0 &= 0, & a_1 &= 1, & a_{n+2} &= a_{n+1} + a_n + f(n); \\
b_0 &= 0, & b_1 &= 1, & b_{n+2} &= b_{n+1} + b_n + g(n); \\
c_0 &= 0, & c_1 &= 1, & c_{n+2} &= c_{n+1} + c_n + xf(n) + yg(n).
\end{aligned}$$

Hãy biểu diễn $c_n$ theo $x$, $y$, $a_n$, $b_n$, và $F_n$.

<!-- [Vol. 1 | Book Page 85 | PDF Page 101] -->

**16.** $[M20]$ Các số Fibonacci xuất hiện ngầm trong tam giác Pascal nếu nó được nhìn từ một góc thích hợp. Hãy chỉ ra rằng tổng các hệ số nhị thức sau đây là một số Fibonacci:

$$\sum_{k=0}^n \binom{n - k}{k}.$$

**17.** $[M24]$ Sử dụng các quy ước của bài tập 8, hãy chứng minh tổng quát hóa sau đây của Phương trình $(4)$: $F_{n+k}F_{m-k} - F_n F_m = (-1)^n F_{m-n-k}F_k$.

**18.** $[20]$ Liệu $F_n^2 + F_{n+1}^2$ có luôn luôn là một số Fibonacci hay không?

**19.** $[M27]$ Giá trị của $\cos 36^\circ$ là bao nhiêu?

**20.** $[M16]$ Biểu diễn $\sum_{k=0}^n F_k$ theo các số Fibonacci.

**21.** $[M25]$ Giá trị của $\sum_{k=0}^n F_k x^k$ là gì?

**► 22.** $[M20]$ Chỉ ra rằng $\sum_k \binom{n}{k} F_{m+k}$ là một số Fibonacci.

**23.** $[M23]$ Tổng quát hóa bài tập trước, hãy chỉ ra rằng $\sum_k \binom{n}{k} F_t^k F_{t-1}^{n-k} F_{m+k}$ luôn là một số Fibonacci.

**24.** $[HM20]$ Tính định thức cấp $n \times n$

$$\begin{pmatrix}
1 & -1 & 0 & 0 & \dots & 0 & 0 & 0 \\
1 & 1 & -1 & 0 & \dots & 0 & 0 & 0 \\
0 & 1 & 1 & -1 & \dots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & 0 & \dots & 1 & 1 & -1 \\
0 & 0 & 0 & 0 & \dots & 0 & 1 & 1
\end{pmatrix}.$$

**25.** $[M21]$ Chỉ ra rằng

$$2^n F_n = 2 \sum_{k\text{ lẻ}} \binom{n}{k} 5^{(k-1)/2}.$$

**► 26.** $[M20]$ Sử dụng bài tập trước, hãy chỉ ra rằng $F_p \equiv 5^{(p-1)/2}$ (modulo $p$) nếu $p$ là một số nguyên tố lẻ.

**27.** $[M20]$ Sử dụng bài tập trước, hãy chỉ ra rằng nếu $p$ là một số nguyên tố khác $5$, thì hoặc $F_{p-1}$ hoặc $F_{p+1}$ (nhưng không phải cả hai) là một bội số của $p$.

**28.** $[M21]$ Giá trị của $F_{n+1} - \phi F_n$ là gì?

**► 29.** $[M23]$ (*Các hệ số Fibonomial [Fibonomial coefficients].*) Édouard Lucas đã định nghĩa các đại lượng

$$\binom{n}{k}_{\mathcal{F}} = \frac{F_n F_{n-1} \dots F_{n-k+1}}{F_k F_{k-1} \dots F_1} = \prod_{j=1}^k \biggl( \frac{F_{n-k+j}}{F_j} \biggr)$$

theo một cách tương tự như các hệ số nhị thức. (a) Hãy lập một bảng giá trị của $\binom{n}{k}_{\mathcal{F}}$ với $0 \le k \le n \le 6$. (b) Chỉ ra rằng $\binom{n}{k}_{\mathcal{F}}$ luôn là một số nguyên bởi vì chúng ta có

$$\binom{n}{k}_{\mathcal{F}} = F_{k-1} \binom{n - 1}{k}_{\mathcal{F}} + F_{n-k+1} \binom{n - 1}{k - 1}_{\mathcal{F}}.$$

**► 30.** $[M38]$ (D. Jarden, T. Motzkin.) Dãy các lũy thừa bậc $m$ của các số Fibonacci thỏa mãn một hệ thức truy hồi trong đó mỗi số hạng phụ thuộc vào $m + 1$ số hạng đứng liền trước. Hãy chỉ ra rằng

$$\sum_k \binom{m}{k}_{\mathcal{F}} (-1)^{\lceil (m-k)/2 \rceil} F_{n+k}^{m-1} = 0, \quad \text{nếu } m > 0.$$

Ví dụ, khi $m = 3$ chúng ta thu được đồng nhất thức $F_n^2 - 2F_{n+1}^2 - 2F_{n+2}^2 + F_{n+3}^2 = 0$.

<!-- [Vol. 1 | Book Page 86 | PDF Page 102] -->

**31.** $[M20]$ Chỉ ra rằng $F_{2n}\phi \bmod 1 = 1 - \phi^{-2n}$ và $F_{2n+1}\phi \bmod 1 = \phi^{-2n-1}$.

**32.** $[M24]$ Số dư của một số Fibonacci khi chia cho một số Fibonacci khác là $\pm$ một số Fibonacci: Hãy chỉ ra rằng, theo modulo $F_n$,

$$F_{mn+r} \equiv \begin{cases}
F_r, & \text{nếu } m \bmod 4 = 0; \\
(-1)^{r+1} F_{n-r}, & \text{nếu } m \bmod 4 = 1; \\
(-1)^n F_r, & \text{nếu } m \bmod 4 = 2; \\
(-1)^{r+1+n} F_{n-r}, & \text{nếu } m \bmod 4 = 3.
\end{cases}$$

**33.** $[HM24]$ Cho $z = \pi/2 + i\ln\phi$, hãy chỉ ra rằng $\sin nz / \sin z = i^{1-n} F_n$.

**► 34.** $[M24]$ (*Hệ đếm Fibonacci [The Fibonacci number system].*) Giả sử ký hiệu $k \gg m$ có nghĩa là $k \ge m + 2$. Hãy chỉ ra rằng mọi số nguyên dương $n$ đều có một biểu diễn *duy nhất* $n = F_{k_1} + F_{k_2} + \cdots + F_{k_r}$, trong đó $k_1 \gg k_2 \gg \cdots \gg k_r \gg 0$.

**35.** $[M24]$ (*Một hệ đếm cơ số phi [A phi number system].*) Xét các số thực được viết bằng các chữ số $0$ và $1$ sử dụng cơ số $\phi$; như vậy $(100.1)_\phi = \phi^2 + \phi^{-1}$. Hãy chỉ ra rằng có vô số cách để biểu diễn số $1$; ví dụ, $1 = (.11)_\phi = (.011111\dots)_\phi$. Nhưng nếu chúng ta yêu cầu không có hai chữ số $1$ nào đứng cạnh nhau xuất hiện và biểu diễn đó không kết thúc bằng dãy vô hạn $01010101\dots$, thì mọi số không âm đều có một biểu diễn duy nhất. Biểu diễn của các số nguyên là gì?

**► 36.** $[M32]$ (*Các xâu Fibonacci [Fibonacci strings].*) Đặt $S_1 = \text{``}a\text{''}$, $S_2 = \text{``}b\text{''}$, và $S_{n+2} = S_{n+1}S_n$, $n > 0$; nói cách khác, $S_{n+2}$ được tạo thành bằng cách đặt $S_n$ vào bên phải của $S_{n+1}$. Chúng ta có $S_3 = \text{``}ba\text{''}$, $S_4 = \text{``}bab\text{''}$, $S_5 = \text{``}babba\text{''}$, v.v. Rõ ràng $S_n$ có $F_n$ chữ cái. Hãy khám phá các tính chất của $S_n$. (Các chữ cái kép xuất hiện ở đâu? Bạn có thể dự đoán giá trị của chữ cái thứ $k$ của $S_n$ không? Mật độ của các chữ cái $b$ là bao nhiêu? Và cứ thế.)

**► 37.** $[M35]$ (R. E. Gaskell, M. J. Whinihan.) Hai người chơi thi đấu trong trò chơi sau đây: Có một đống gồm $n$ quân cờ (chips); người chơi thứ nhất bốc đi một số lượng quân cờ bất kỳ ngoại trừ việc anh ta không được phép lấy toàn bộ cả đống. Kể từ đó trở đi, hai người chơi luân phiên nhau đi nước của mình, mỗi người bốc đi một hoặc nhiều quân cờ nhưng *không được vượt quá hai lần số lượng quân cờ mà người chơi liền trước vừa lấy*. Người chơi nào lấy được quân cờ cuối cùng sẽ thắng cuộc. (Ví dụ, giả sử $n = 11$; người chơi $A$ lấy đi $3$ quân cờ; người chơi $B$ được phép lấy tối đa $6$ quân cờ, và anh ta lấy $1$ quân. Còn lại $7$ quân cờ; người chơi $A$ có thể lấy $1$ hoặc $2$ quân cờ, và anh ta lấy $2$ quân; người chơi $B$ có thể lấy tối đa $4$ quân, và anh ta nhặt lên $1$ quân. Còn lại $4$ quân cờ; người chơi $A$ bây giờ lấy $1$ quân; người chơi $B$ buộc phải lấy ít nhất một quân cờ và người chơi $A$ sẽ giành chiến thắng ở lượt tiếp theo.)

Nước đi tốt nhất mà người chơi thứ nhất cần thực hiện là gì nếu ban đầu có $1000$ quân cờ?

**38.** $[35]$ Viết một chương trình máy tính chơi trò chơi được mô tả trong bài tập trước và chơi một cách tối ưu.

**39.** $[M24]$ Tìm một biểu thức dạng đóng cho $a_n$, biết rằng $a_0 = 0$, $a_1 = 1$, và $a_{n+2} = a_{n+1} + 6a_n$ với $n \ge 0$.

**40.** $[M25]$ Giải hệ thức truy hồi

$$f(1) = 0; \qquad f(n) = \min_{0 < k < n} \max\bigl(1 + f(k), 2 + f(n - k)\bigr), \quad \text{với } n > 1.$$

**► 41.** $[M25]$ (Yuri Matiyasevich, 1990.) Đặt $f(x) = \lfloor x + \phi^{-1} \rfloor$. Chứng minh rằng nếu $n = F_{k_1} + \cdots + F_{k_r}$ là biểu diễn của $n$ trong hệ đếm Fibonacci ở bài tập 34, thì $F_{k_1+1} + \cdots + F_{k_r+1} = f(\phi n)$. Hãy tìm một công thức tương tự cho $F_{k_1-1} + \cdots + F_{k_r-1}$.

**42.** $[M26]$ (D. A. Klarner.) Chỉ ra rằng nếu $m$ và $n$ là các số nguyên không âm, thì tồn tại một dãy chỉ số duy nhất $k_1 \gg k_2 \gg \cdots \gg k_r$ sao cho

$$m = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad n = F_{k_1+1} + F_{k_2+1} + \cdots + F_{k_r+1}.$$

(Các chỉ số $k$ có thể âm, và $r$ có thể bằng không.)
