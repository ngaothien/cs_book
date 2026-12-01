<!-- [Vol. 1 | Book Page 45 | PDF Page 61] -->

### 1.2.5. Hoán vị và Giai thừa (Permutations and Factorials)

Một *hoán vị của $n$ đối tượng* (*permutation of $n$ objects*) là một cách sắp xếp $n$ đối tượng phân biệt thành một hàng ngang. Có sáu hoán vị của ba đối tượng $\{a, b, c\}$:

$$a\,b\,c, \qquad a\,c\,b, \qquad b\,a\,c, \qquad b\,c\,a, \qquad c\,a\,b, \qquad c\,b\,a. \tag{1}$$

Các tính chất của hoán vị có tầm quan trọng to lớn trong việc phân tích thuật toán, và chúng ta sẽ suy ra nhiều sự kiện thú vị về chúng ở các phần sau của bộ sách này.\* Nhiệm vụ đầu tiên của chúng ta đơn giản là *đếm* chúng: Có thể có bao nhiêu hoán vị của $n$ đối tượng? Có $n$ cách chọn đối tượng nằm ở ngoài cùng bên trái, và một khi lựa chọn này đã được thực hiện thì có $n - 1$ cách chọn một đối tượng khác để đặt ngay cạnh nó; điều này cho ta $n(n - 1)$ lựa chọn cho hai vị trí đầu tiên. Tương tự, ta thấy rằng có $n - 2$ lựa chọn cho đối tượng thứ ba khác với hai đối tượng đầu, và tổng cộng có $n(n - 1)(n - 2)$ cách khả dĩ để chọn ba đối tượng đầu tiên. Một cách tổng quát, nếu $p_{nk}$ ký hiệu số cách chọn ra $k$ đối tượng từ $n$ đối tượng rồi xếp chúng thành một hàng ngang, ta thấy rằng

$$p_{nk} = n(n - 1)\dots(n - k + 1). \tag{2}$$

Do đó, tổng số các hoán vị là $p_{nn} = n(n - 1)\dots(1)$.

Quá trình *kiến thiết* tất cả các hoán vị của $n$ đối tượng theo lối quy nạp, giả sử rằng mọi hoán vị của $n - 1$ đối tượng đã được kiến thiết trước đó,

---

\* Thực tế, hoán vị quan trọng đến mức Vaughan Pratt đã đề xuất gọi tắt chúng là "perms". Ngay khi quy ước của Pratt được phổ biến, các sách giáo khoa khoa học máy tính sẽ ngắn gọn hơn đôi chút (và biết đâu cũng rẻ hơn).

<!-- [Vol. 1 | Book Page 46 | PDF Page 62] -->

đóng vai trò rất quan trọng trong các ứng dụng của chúng ta. Hãy viết lại $(1)$ bằng cách sử dụng các chữ số $\{1, 2, 3\}$ thay cho các chữ cái $\{a, b, c\}$; các hoán vị khi đó là

$$1\,2\,3, \qquad 1\,3\,2, \qquad 2\,1\,3, \qquad 2\,3\,1, \qquad 3\,1\,2, \qquad 3\,2\,1. \tag{3}$$

Hãy xét làm thế nào để đi từ dãy này sang các hoán vị của $\{1, 2, 3, 4\}$. Có hai cách chính để đi từ $n - 1$ đối tượng lên $n$ đối tượng.

**Phương pháp 1.** Với mỗi hoán vị $a_1\,a_2\dots a_{n-1}$ của $\{1, 2, \dots, n - 1\}$, lập ra $n$ hoán vị mới bằng cách chèn số $n$ vào tất cả các vị trí có thể, thu được

$$n\,a_1\,a_2\dots a_{n-1}, \quad a_1\,n\,a_2\dots a_{n-1}, \quad \dots, \quad a_1\,a_2\dots n\,a_{n-1}, \quad a_1\,a_2\dots a_{n-1}\,n.$$

Ví dụ, từ hoán vị $2\,3\,1$ trong $(3)$, ta thu được $4\,2\,3\,1$, $2\,4\,3\,1$, $2\,3\,4\,1$, $2\,3\,1\,4$. Rõ ràng là mọi hoán vị của $n$ đối tượng đều thu được theo cách này và không có hoán vị nào bị lặp lại quá một lần.

**Phương pháp 2.** Với mỗi hoán vị $a_1\,a_2\dots a_{n-1}$ của $\{1, 2, \dots, n - 1\}$, lập ra $n$ hoán vị mới như sau: Trước hết xây dựng dãy

$$a_1\,a_2\dots a_{n-1}\,\tfrac{1}{2}, \quad a_1\,a_2\dots a_{n-1}\,\tfrac{3}{2}, \quad \dots, \quad a_1\,a_2\dots a_{n-1}\,\bigl(n - \tfrac{1}{2}\bigr).$$

Sau đó đổi tên các phần tử của mỗi hoán vị bằng cách sử dụng các số $\{1, 2, \dots, n\}$, sao cho *bảo toàn thứ tự lớn bé*. Ví dụ, từ hoán vị $2\,3\,1$ trong $(3)$ ta được

$$2\,3\,1\,\tfrac{1}{2}, \qquad 2\,3\,1\,\tfrac{3}{2}, \qquad 2\,3\,1\,\tfrac{5}{2}, \qquad 2\,3\,1\,\tfrac{7}{2}$$

và, sau khi đổi tên, ta thu được

$$3\,4\,2\,1, \qquad 3\,4\,1\,2, \qquad 2\,4\,1\,3, \qquad 2\,3\,1\,4.$$

Một cách khác để mô tả quá trình này là lấy hoán vị $a_1 a_2 \dots a_{n-1}$ cùng một số $k$, $1 \le k \le n$; cộng thêm $1$ vào mỗi $a_j$ có giá trị $\ge k$, qua đó thu được một hoán vị $b_1 b_2 \dots b_{n-1}$ của các phần tử $\{1, \dots, k - 1, k + 1, \dots, n\}$; khi đó $b_1 b_2 \dots b_{n-1} k$ là một hoán vị của $\{1, \dots, n\}$.

Một lần nữa, rõ ràng là ta thu được mỗi hoán vị của $n$ phần tử đúng một lần bằng phép dựng này. Việc đặt $k$ ở bên trái thay vì bên phải, hay đặt $k$ ở bất kỳ vị trí cố định nào khác, hiển nhiên cũng hoạt động tốt như vậy.

Nếu $p_n$ là số các hoán vị của $n$ đối tượng, cả hai phương pháp này đều chỉ ra rằng $p_n = np_{n-1}$; điều này cung cấp thêm cho chúng ta hai chứng minh nữa rằng $p_n = n(n - 1)\dots(1)$, như ta đã xác lập trong Phương trình $(2)$.

Đại lượng quan trọng $p_n$ được gọi là *$n$ giai thừa* (*$n$ factorial*) và được viết là

$$n! = 1 \cdot 2 \cdot \dots \cdot n = \prod_{k=1}^n k. \tag{4}$$

Quy ước của chúng ta về tích rỗng (Mục 1.2.3) cho ta giá trị

$$0! = 1, \tag{5}$$

và với quy ước này, đồng nhất thức cơ bản

$$n! = (n - 1)!\,n \tag{6}$$

hợp lệ với mọi số nguyên dương $n$.

<!-- [Vol. 1 | Book Page 47 | PDF Page 63] -->

Giai thừa xuất hiện thường xuyên trong công việc máy tính đến mức người đọc được khuyên nên học thuộc lòng một vài giá trị đầu tiên:

$$0! = 1, \quad 1! = 1, \quad 2! = 2, \quad 3! = 6, \quad 4! = 24, \quad 5! = 120.$$

Các giai thừa tăng lên cực kỳ nhanh; chẳng hạn, $1000!$ là một số nguyên có hơn $2500$ chữ số thập phân.

Sẽ rất hữu ích nếu ghi nhớ trong đầu giá trị $10! = 3{,}628{,}800$; người ta nên nhớ rằng $10!$ vào khoảng $3\frac{1}{2}$ triệu. Theo một nghĩa nào đó, con số này đại diện cho một ranh giới ước lệ giữa những thứ khả thi để tính toán trong thực tế và những thứ bất khả thi. Nếu một thuật toán đòi hỏi phải kiểm tra nhiều hơn $10!$ trường hợp, nó có thể tiêu tốn quá nhiều thời gian máy tính đến mức không còn thực tế nữa. Mặt khác, nếu chúng ta quyết định kiểm tra $10!$ trường hợp và mỗi trường hợp đòi hỏi, chẳng hạn, một mili-giây thời gian máy tính, thì toàn bộ lần chạy sẽ mất khoảng một giờ đồng hồ. Tất nhiên những nhận xét này chỉ mang tính tương đối mơ hồ, nhưng chúng có thể hữu ích trong việc đem lại một ý niệm trực giác về những gì khả thi về mặt tính toán.

Hoàn toàn tự nhiên khi tự hỏi $n!$ có mối quan hệ như thế nào với các đại lượng khác trong toán học. Liệu có cách nào để biết $1000!$ lớn cỡ nào mà không phải nhọc công thực hiện hàng loạt phép nhân ngầm định trong Phương trình $(4)$ hay không? Câu trả lời đã được James Stirling tìm ra trong tác phẩm nổi tiếng *Methodus Differentialis* (1730), trang 137; ta có

$$n! \approx \sqrt{2\pi n}\,\biggl(\frac{n}{e}\biggr)^n. \tag{7}$$

Dấu "$\approx$" xuất hiện ở đây biểu thị "xấp xỉ bằng", còn "$e$" là cơ số của logarit tự nhiên đã được giới thiệu trong Mục 1.2.2. Chúng ta sẽ chứng minh công thức xấp xỉ Stirling $(7)$ trong Mục 1.2.11.2. Bài tập 24 đưa ra một chứng minh đơn giản cho một kết quả kém chính xác hơn đôi chút.

Làm ví dụ về việc sử dụng công thức này, ta có thể tính

$$40320 = 8! \approx 4\sqrt{\pi}\,\biggl(\frac{8}{e}\biggr)^8 = 2^{26}\sqrt{\pi}\,e^{-8} \approx 67108864 \cdot 1.77245 \cdot 0.00033546 \approx 39902.$$

Trong trường hợp này sai số vào khoảng $1\%$; về sau chúng ta sẽ thấy rằng sai số tương đối xấp xỉ bằng $1/(12n)$.

Bên cạnh giá trị xấp xỉ được cho bởi Phương trình $(7)$, chúng ta cũng có thể thu được khá dễ dàng giá trị chính xác của $n!$ dưới dạng phân tích ra thừa số nguyên tố. Thực vậy, số nguyên tố $p$ là ước của $n!$ với số mũ bội

$$\mu = \biggl\lfloor \frac{n}{p} \biggr\rfloor + \biggl\lfloor \frac{n}{p^2} \biggr\rfloor + \biggl\lfloor \frac{n}{p^3} \biggr\rfloor + \dots = \sum_{k > 0} \biggl\lfloor \frac{n}{p^k} \biggr\rfloor. \tag{8}$$

Ví dụ, nếu $n = 1000$ và $p = 3$, ta có

$$\begin{aligned}
\mu &= \biggl\lfloor \frac{1000}{3} \biggr\rfloor + \biggl\lfloor \frac{1000}{9} \biggr\rfloor + \biggl\lfloor \frac{1000}{27} \biggr\rfloor + \biggl\lfloor \frac{1000}{81} \biggr\rfloor + \biggl\lfloor \frac{1000}{243} \biggr\rfloor + \biggl\lfloor \frac{1000}{729} \biggr\rfloor \\
&= 333 + 111 + 37 + 12 + 4 + 1 = 498,
\end{aligned}$$

nên $1000!$ chia hết cho $3^{498}$ nhưng không chia hết cho $3^{499}$. Mặc dù công thức $(8)$ được viết dưới dạng một tổng vô hạn, nhưng thực chất nó là hữu hạn đối với bất kỳ giá trị cụ thể nào của $n$ và $p$, bởi vì tất cả

<!-- [Vol. 1 | Book Page 48 | PDF Page 64] -->

các số hạng từ một lúc nào đó trở đi đều bằng $0$. Từ bài tập 1.2.4–35 suy ra rằng $\lfloor n/p^{k+1} \rfloor = \lfloor \lfloor n/p^k \rfloor / p \rfloor$; sự kiện này giúp việc tính toán trong Phương trình $(8)$ trở nên rất thuận tiện, vì ta chỉ việc lấy giá trị của số hạng đứng ngay trước chia cho $p$ rồi bỏ đi phần dư.

Phương trình $(8)$ suy ra từ sự kiện $\lfloor n/p^k \rfloor$ là số lượng các số nguyên trong tập $\{1, 2, \dots, n\}$ là bội số của $p^k$. Nếu chúng ta khảo sát các số nguyên trong tích $(4)$, bất kỳ số nguyên nào chia hết cho $p^j$ nhưng không chia hết cho $p^{j+1}$ đều được đếm đúng $j$ lần: một lần trong $\lfloor n/p \rfloor$, một lần trong $\lfloor n/p^2 \rfloor$, $\dots$, một lần trong $\lfloor n/p^j \rfloor$. Điều này tính đủ mọi sự xuất hiện của $p$ với tư cách là thừa số nguyên tố của $n!$.

Một câu hỏi tự nhiên khác lại nảy sinh: Bây giờ khi chúng ta đã định nghĩa $n!$ cho các số nguyên không âm $n$, biết đâu hàm giai thừa cũng có nghĩa đối với các giá trị hữu tỉ của $n$, và thậm chí cả các giá trị thực. Chẳng hạn, $\bigl(\frac{1}{2}\bigr)!$ bằng bao nhiêu? Chúng ta hãy minh họa điểm này bằng cách đưa ra hàm "tổng thừa" ("termial")

$$n? = 1 + 2 + \dots + n = \sum_{k=1}^n k, \tag{9}$$

vốn hoàn toàn tương tự với hàm giai thừa ngoại trừ việc chúng ta thực hiện phép cộng thay vì phép nhân. Chúng ta đã biết tổng của cấp số cộng này từ Phương trình 1.2.3–(15):

$$n? = \tfrac{1}{2}n(n + 1). \tag{10}$$

Điều này gợi ý một cách rất tốt để tổng quát hóa hàm "tổng thừa" cho $n$ tùy ý, bằng cách sử dụng $(10)$ thay vì $(9)$. Ta có $\bigl(\frac{1}{2}\bigr)? = \frac{3}{8}$.

Bản thân Stirling cũng đã thực hiện nhiều nỗ lực nhằm tổng quát hóa $n!$ cho các giá trị $n$ không nguyên. Ông đã mở rộng công thức xấp xỉ $(7)$ thành một tổng vô hạn, nhưng thật không may tổng đó lại không hội tụ tại bất kỳ giá trị nào của $n$; phương pháp của ông đem lại những giá trị xấp xỉ cực kỳ tốt, nhưng không thể mở rộng để đưa ra một giá trị *chính xác*. [Để xem thảo luận về tình huống có phần khác thường này, hãy đọc K. Knopp, *Theory and Application of Infinite Series*, ấn bản lần thứ 2 (Glasgow: Blackie, 1951), 518–520, 527, 534.]

Stirling lại thử một lần nữa, bằng cách nhận xét rằng

$$\begin{aligned}
n! = 1 &+ \biggl(1 - \frac{1}{1!}\biggr)n + \biggl(1 - \frac{1}{1!} + \frac{1}{2!}\biggr)n(n - 1) \\
&+ \biggl(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!}\biggr)n(n - 1)(n - 2) + \dots.
\end{aligned} \tag{11}$$

(Chúng ta sẽ chứng minh công thức này ở mục tiếp theo.) Tổng trông có vẻ vô hạn trong Phương trình $(11)$ trên thực tế lại là hữu hạn với mọi số nguyên không âm $n$; tuy nhiên, nó không cung cấp được sự tổng quát hóa mong muốn cho $n!$, bởi vì tổng vô hạn đó không tồn tại *trừ phi* $n$ là một số nguyên không âm. (Xem bài tập 16.)

Vẫn không nản lòng, Stirling tìm ra một dãy $a_1, a_2, \dots$ sao cho

$$\ln n! = a_1 n + a_2 n(n - 1) + \dots = \sum_{k \ge 0} a_{k+1} \prod_{0 \le j \le k} (n - j). \tag{12}$$

Ông đã không thể *chứng minh* rằng tổng này định nghĩa được $n!$ cho mọi giá trị phân số của $n$, mặc dù ông đã có thể suy ra được giá trị của $\bigl(\frac{1}{2}\bigr)! = \sqrt{\pi}/2$.

<!-- [Vol. 1 | Book Page 49 | PDF Page 65] -->

Vào khoảng cùng thời gian đó, Leonhard Euler cũng xem xét bài toán này, và ông là người đầu tiên tìm ra sự tổng quát hóa thích hợp:

$$n! = \lim_{m \to \infty} \frac{m^n m!}{(n + 1)(n + 2)\dots(n + m)}. \tag{13}$$

Euler đã thông báo ý tưởng này trong một bức thư gửi Christian Goldbach vào ngày 13 tháng 10 năm 1729. Công thức của ông định nghĩa $n!$ cho bất kỳ giá trị nào của $n$ ngoại trừ các số nguyên âm (khi mẫu số trở thành $0$); trong những trường hợp đó $n!$ được coi là bằng vô cực. Bài tập 8 và 22 giải thích tại sao Phương trình $(13)$ là một định nghĩa hợp lý.

Gần hai thế kỷ sau, vào năm 1900, C. Hermite đã chứng minh rằng ý tưởng $(12)$ của Stirling thực sự định nghĩa thành công $n!$ cho các số $n$ không nguyên, và trên thực tế hai sự tổng quát hóa của Euler và của Stirling là hoàn toàn trùng nhau.

Nhiều ký hiệu đã được sử dụng cho giai thừa trong những ngày đầu. Euler thực ra đã viết $[n]$, Gauss viết $\Pi n$, còn các ký hiệu $\lfloor\underline{n}$ và $\underline{n}\rfloor$ từng rất phổ biến ở Anh và Ý. Ký hiệu $n!$, được sử dụng rộng rãi trên toàn thế giới ngày nay khi $n$ là một số nguyên, được một nhà toán học tương đối ít tên tuổi là Christian Kramp đưa ra trong một cuốn sách giáo khoa đại số [*Élémens d'Arithmétique Universelle* (Cologne: 1808)].

Tuy nhiên, khi $n$ *không* phải là số nguyên, ký hiệu $n!$ ít phổ biến hơn; thay vào đó, theo thông lệ chúng ta sử dụng một ký hiệu của A. M. Legendre:

$$n! = \Gamma(n + 1) = n\Gamma(n). \tag{14}$$

Hàm $\Gamma(x)$ này được gọi là *hàm gamma* (*gamma function*), và theo Phương trình $(13)$ ta có định nghĩa

$$\Gamma(x) = \frac{x!}{x} = \lim_{m \to \infty} \frac{m^x m!}{x(x + 1)(x + 2)\dots(x + m)}. \tag{15}$$

Đồ thị của $\Gamma(x)$ được thể hiện trong Hình 7.

Các Phương trình $(13)$ và $(15)$ định nghĩa giai thừa và hàm gamma cho cả các giá trị phức lẫn giá trị thực; nhưng nhìn chung chúng ta dùng chữ cái $z$, thay vì $n$ hay $x$, khi nghĩ đến một biến có cả phần thực và phần ảo. Hàm giai thừa và hàm gamma có liên hệ với nhau không chỉ qua quy tắc $z! = \Gamma(z + 1)$ mà còn qua hệ thức

$$(-z)!\,\Gamma(z) = \frac{\pi}{\sin \pi z}, \tag{16}$$

nghiệm đúng bất cứ khi nào $z$ không phải là một số nguyên. (Xem bài tập 23.)

Mặc dù $\Gamma(z)$ bằng vô cực khi $z$ bằng $0$ hoặc là một số nguyên âm, nhưng hàm $1/\Gamma(z)$ lại hoàn toàn xác định với mọi số phức $z$. (Xem bài tập 1.2.7–24.) Các ứng dụng nâng cao của hàm gamma thường sử dụng một công thức tích phân đường phức quan trọng của Hermann Hankel:

$$\frac{1}{\Gamma(z)} = \frac{1}{2\pi i} \oint \frac{e^t\,dt}{t^z}; \tag{17}$$

đường lấy tích phân phức bắt đầu từ $-\infty$, sau đó vòng quanh gốc tọa độ theo chiều ngược chiều kim đồng hồ rồi quay trở lại $-\infty$. [*Zeitschrift für Math. und Physik* **9** (1864), 1–21.]

<!-- [Vol. 1 | Book Page 50 | PDF Page 66] -->

![Hình 7. Hàm $\Gamma(x) = (x - 1)!$. Cực tiểu địa phương tại $X$ có tọa độ $(1.46163\,21449\,68362\,34126\,26595,\ 0.88560\,31944\,10888\,70027\,88159)$.](../../assets/vol1/fig_01_07_gamma_function.png)

**Hình 7.** Hàm $\Gamma(x) = (x - 1)!$. Cực tiểu địa phương tại $X$ có tọa độ $(1.46163\,21449\,68362\,34126\,26595,\ 0.88560\,31944\,10888\,70027\,88159)$.

Nhiều công thức của toán học rời rạc liên quan đến các tích giống như giai thừa được gọi là *lũy thừa giai thừa* (*factorial powers*). Các đại lượng $x^{\underline{k}}$ và $x^{\overline{k}}$ (đọc là "$x$ mũ $k$ giảm" — "$x$ to the $k$ falling" và "$x$ mũ $k$ tăng" — "$x$ to the $k$ rising") được định nghĩa như sau, khi $k$ là một số nguyên dương:

$$x^{\underline{k}} = x(x - 1)\dots(x - k + 1) = \prod_{j=0}^{k-1} (x - j); \tag{18}$$

$$x^{\overline{k}} = x(x + 1)\dots(x + k - 1) = \prod_{j=0}^{k-1} (x + j); \tag{19}$$

Như vậy, chẳng hạn, con số $p_{nk}$ của $(2)$ chẳng qua chính là $n^{\underline{k}}$. Lưu ý rằng ta có

$$x^{\overline{k}} = (x + k - 1)^{\underline{k}} = (-1)^k (-x)^{\underline{k}}. \tag{20}$$

Các công thức tổng quát

$$x^{\underline{k}} = \frac{x!}{(x - k)!}, \qquad x^{\overline{k}} = \frac{\Gamma(x + k)}{\Gamma(x)} \tag{21}$$

có thể được dùng để định nghĩa các lũy thừa giai thừa cho các giá trị khác của $k$. [Ký hiệu $x^{\overline{k}}$ này là của A. Capelli, *Giornale di Matematiche di Battaglini* **31** (1893), 291–313.]

Lịch sử thú vị của giai thừa từ thời Stirling cho đến ngày nay được phác họa trong bài báo của P. J. Davis, "Leonhard Euler's integral: A historical profile of the gamma function," *AMM* **66** (1959), 849–869. Xem thêm J. Dutka, *Archive for History of Exact Sciences* **31** (1984), 15–34.

<!-- [Vol. 1 | Book Page 51 | PDF Page 67] -->

### BÀI TẬP (EXERCISES)

**1.** $[00]$ Có bao nhiêu cách xáo một bộ bài $52$ lá?

**2.** $[10]$ Theo ký hiệu của Phương trình $(2)$, hãy chỉ ra rằng $p_{n(n-1)} = p_{nn}$, và giải thích tại sao điều này lại xảy ra.

**3.** $[10]$ Những hoán vị nào của $\{1, 2, 3, 4, 5\}$ sẽ được kiến thiết từ hoán vị $3\,1\,2\,4$ khi sử dụng lần lượt Phương pháp 1 và Phương pháp 2?

**► 4.** $[13]$ Biết rằng $\log_{10} 1000! = 2567.60464\dots$, hãy xác định chính xác có bao nhiêu chữ số thập phân trong con số $1000!$. Chữ số *có trọng số lớn nhất* (chữ số đầu tiên bên trái) là chữ số nào? Chữ số *có trọng số nhỏ nhất* (chữ số tận cùng bên phải) là chữ số nào?

**5.** $[15]$ Hãy ước lượng $8!$ bằng cách sử dụng phiên bản chính xác hơn sau đây của công thức xấp xỉ Stirling:

$$n! \approx \sqrt{2\pi n}\,\biggl(\frac{n}{e}\biggr)^n \biggl(1 + \frac{1}{12n}\biggr).$$

**► 6.** $[17]$ Sử dụng Phương trình $(8)$, hãy viết $20!$ dưới dạng tích của các thừa số nguyên tố.

**7.** $[M10]$ Chỉ ra rằng hàm "tổng thừa suy rộng" ("generalized termial") trong Phương trình $(10)$ thỏa mãn đồng nhất thức $x? = x + (x - 1)?$ với mọi số thực $x$.

**8.** $[HM15]$ Chỉ ra rằng giới hạn trong Phương trình $(13)$ quả thực bằng $n!$ khi $n$ là một số nguyên không âm.

**9.** $[M10]$ Hãy xác định các giá trị của $\Gamma(\frac{1}{2})$ và $\Gamma(-\frac{1}{2})$, biết rằng $(\frac{1}{2})! = \sqrt{\pi}/2$.

**► 10.** $[HM20]$ Đồng nhất thức $\Gamma(x + 1) = x\Gamma(x)$ có nghiệm đúng với mọi số thực $x$ hay không? (Xem bài tập 7.)

**11.** $[M15]$ Giả sử biểu diễn của $n$ trong hệ nhị phân là $n = 2^{e_1} + 2^{e_2} + \dots + 2^{e_r}$, trong đó $e_1 > e_2 > \dots > e_r \ge 0$. Chỉ ra rằng $n!$ chia hết cho $2^{n-r}$ nhưng không chia hết cho $2^{n-r+1}$.

**► 12.** $[M22]$ (A. Legendre, 1808.) Tổng quát hóa kết quả của bài tập trước, cho $p$ là một số nguyên tố, và giả sử biểu diễn của $n$ trong hệ đếm cơ số $p$ là $n = a_k p^k + a_{k-1} p^{k-1} + \dots + a_1 p + a_0$. Hãy biểu diễn con số $\mu$ của Phương trình $(8)$ bằng một công thức đơn giản theo $n$, $p$, và các chữ số $a_i$.

**13.** $[M23]$ (*Định lý Wilson — Wilson's theorem*, thực chất là của Leibniz, 1682.) Nếu $p$ là số nguyên tố, thì $(p - 1)! \bmod p = p - 1$. Hãy chứng minh điều này bằng cách ghép cặp các số trong tập $\{1, 2, \dots, p - 1\}$ có tích theo môđun $p$ bằng $1$.

**► 14.** $[M28]$ (L. Stickelberger, 1890.) Theo ký hiệu của bài tập 12, ta có thể xác định được $n! \bmod p$ thông qua biểu diễn trong hệ cơ số $p$, với *mọi* số nguyên dương $n$, qua đó tổng quát hóa định lý Wilson. Cụ thể, hãy chứng minh rằng $n!/p^\mu \equiv (-1)^\mu a_0!\,a_1!\dots a_k! \pmod p$.

**15.** $[HM15]$ *Định thức dương* (*permanent*) của một ma trận vuông được định nghĩa bằng cùng công thức khai triển như định thức, ngoại trừ việc mỗi số hạng của định thức dương đều mang dấu cộng trong khi định thức thì đan dấu giữa cộng và trừ. Như vậy định thức dương của

$$\begin{pmatrix} a & b & c \\ d & e & f \\ g & h & i \end{pmatrix}$$

là $aei + bfg + cdh + gec + hfa + idb$. Định thức dương của ma trận sau đây bằng bao nhiêu:

$$\begin{pmatrix}
1 \times 1 & 1 \times 2 & \dots & 1 \times n \\
2 \times 1 & 2 \times 2 & \dots & 2 \times n \\
\vdots & \vdots & \ddots & \vdots \\
n \times 1 & n \times 2 & \dots & n \times n
\end{pmatrix}?$$

<!-- [Vol. 1 | Book Page 52 | PDF Page 68] -->

**16.** $[HM15]$ Chỉ ra rằng tổng vô hạn trong Phương trình $(11)$ không hội tụ trừ phi $n$ là một số nguyên không âm.

**17.** $[HM20]$ Chứng minh rằng tích vô hạn

$$\prod_{n \ge 1} \frac{(n + \alpha_1)\dots(n + \alpha_k)}{(n + \beta_1)\dots(n + \beta_k)}$$

bằng $\Gamma(1 + \beta_1)\dots\Gamma(1 + \beta_k)/\Gamma(1 + \alpha_1)\dots\Gamma(1 + \alpha_k)$, nếu $\alpha_1 + \dots + \alpha_k = \beta_1 + \dots + \beta_k$ và nếu không có số $\beta$ nào là số nguyên âm.

**18.** $[M20]$ Giả sử rằng $\pi/2 = \frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdot \cdots$. (Đây là "tích Wallis", do J. Wallis tìm ra vào năm 1655, và chúng ta sẽ chứng minh nó trong bài tập 1.2.6–43.) Sử dụng bài tập trước, hãy chứng minh rằng $(\frac{1}{2})! = \sqrt{\pi}/2$.

**19.** $[HM22]$ Ký hiệu đại lượng xuất hiện ngay sau "$\lim_{m \to \infty}$" trong Phương trình $(15)$ là $\Gamma_m(x)$. Chỉ ra rằng

$$\Gamma_m(x) = \int_0^m \biggl(1 - \frac{t}{m}\biggr)^m t^{x-1}\,dt = m^x \int_0^1 (1 - t)^m t^{x-1}\,dt, \qquad \text{nếu } x > 0.$$

**20.** $[HM21]$ Sử dụng sự kiện $0 \le e^{-t} - (1 - t/m)^m \le t^2 e^{-t}/m$ nếu $0 \le t \le m$, cùng với bài tập trước, hãy chỉ ra rằng $\Gamma(x) = \int_0^\infty e^{-t} t^{x-1}\,dt$, nếu $x > 0$.

**21.** $[HM25]$ (L. F. A. Arbogast, 1800.) Gọi $D_x^k u$ là đạo hàm cấp $k$ của một hàm $u$ theo biến $x$. Quy tắc đạo hàm hàm hợp (chain rule) phát biểu rằng $D_x^1 w = D_u^1 w\,D_x^1 u$. Nếu áp dụng quy tắc này cho đạo hàm cấp hai, ta tìm được $D_x^2 w = D_u^2 w\,(D_x^1 u)^2 + D_u^1 w\,D_x^2 u$. Hãy chỉ ra rằng *công thức tổng quát* là

$$D_x^n w = \sum_{j=0}^n \sum_{\substack{k_1 + k_2 + \dots + k_n = j \\ k_1 + 2k_2 + \dots + nk_n = n \\ k_1, k_2, \dots, k_n \ge 0}} D_u^j w\,\frac{n!}{k_1!\,(1!)^{k_1}\dots k_n!\,(n!)^{k_n}} (D_x^1 u)^{k_1}\dots(D_x^n u)^{k_n}.$$

**► 22.** $[HM20]$ Hãy thử đặt mình vào vị trí của Euler, đang tìm kiếm một cách để tổng quát hóa $n!$ cho các giá trị không nguyên của $n$. Vì $(n + \frac{1}{2})!/n!$ nhân với $((n + \frac{1}{2}) + \frac{1}{2})!/(n + \frac{1}{2})!$ bằng $(n + 1)!/n! = n + 1$, nên có vẻ rất tự nhiên khi cho rằng $(n + \frac{1}{2})!/n!$ phải xấp xỉ bằng $\sqrt{n}$. Tương tự, $(n + \frac{1}{3})!/n!$ phải $\approx \sqrt[3]{n}$. Hãy đề xuất một giả thuyết về tỉ số $(n + x)!/n!$ khi $n$ tiến ra vô cực. Giả thuyết của bạn có đúng khi $x$ là một số nguyên hay không? Nó có cho biết điều gì về giá trị thích hợp của $x!$ khi $x$ không phải là số nguyên hay không?

**23.** $[HM20]$ Chứng minh $(16)$, biết rằng $\pi z \prod_{n=1}^\infty (1 - z^2/n^2) = \sin \pi z$.

**► 24.** $[HM21]$ Chứng minh các bất đẳng thức tiện dụng sau:

$$\frac{n^n}{e^{n-1}} \le n! \le \frac{n^{n+1}}{e^{n-1}}, \qquad \text{với số nguyên } n \ge 1.$$

[*Gợi ý:* $1 + x \le e^x$ với mọi số thực $x$; do đó $(k + 1)/k \le e^{1/k} \le k/(k - 1)$.]

**25.** $[M20]$ Liệu các lũy thừa giai thừa có thỏa mãn một quy luật tương tự như quy tắc số mũ thông thường, $x^{m+n} = x^m x^n$, hay không?
