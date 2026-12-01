<!-- [Vol. 1 | Book Page 10 | PDF Page 26] -->

## 1.2. KIẾN THỨC TOÁN HỌC CƠ SỞ (MATHEMATICAL PRELIMINARIES)

TRONG MỤC NÀY chúng ta sẽ tìm hiểu các ký hiệu toán học xuất hiện xuyên suốt bộ sách *Nghệ thuật Lập trình Máy tính* (*The Art of Computer Programming*), đồng thời thiết lập một số công thức cơ bản sẽ được sử dụng lặp đi lặp lại. Ngay cả những độc giả không mấy quan tâm đến các biến đổi chứng minh toán học phức tạp cũng nên ít nhất làm quen với *ý nghĩa* của các công thức khác nhau, để có thể vận dụng được kết quả của các chứng minh đó.

Ký hiệu toán học được sử dụng cho hai mục đích chính trong cuốn sách này: để mô tả các phần của một thuật toán, và để phân tích các đặc tính hiệu năng của một thuật toán. Ký hiệu dùng trong phần mô tả thuật toán khá đơn giản, như đã giải thích ở mục trước. Khi phân tích hiệu năng của thuật toán, chúng ta cần sử dụng những ký hiệu khác chuyên biệt hơn.

Hầu hết các thuật toán mà chúng ta thảo luận đều đi kèm với các tính toán toán học nhằm xác định tốc độ dự kiến mà thuật toán có thể chạy. Những tính toán này huy động kiến thức từ hầu như mọi phân ngành của toán học, và sẽ cần đến cả một cuốn sách riêng nếu muốn phát triển đầy đủ mọi khái niệm toán học được sử dụng ở chỗ này hay chỗ khác. Tuy nhiên, đại đa số các tính toán đều có thể thực hiện được chỉ với kiến thức đại số bậc đại học, và người đọc có kiến thức giải tích sơ cấp sẽ có thể hiểu được gần như toàn bộ phần toán học xuất hiện trong sách. Đôi khi chúng ta sẽ cần dùng đến các kết quả sâu sắc hơn của lý thuyết hàm biến phức, lý thuyết nhóm, lý thuyết số, lý thuyết xác suất, v.v.; trong những trường hợp như vậy, chủ đề liên quan sẽ được giải thích theo cách sơ cấp nhất nếu có thể, hoặc tài liệu tham khảo tới các nguồn thông tin khác sẽ được cung cấp.

Các kỹ thuật toán học liên quan đến việc phân tích thuật toán thường mang một sắc thái rất đặc trưng. Chẳng hạn, chúng ta sẽ khá thường xuyên làm việc với các tổng hữu hạn của các số hữu tỉ, hoặc với việc giải các hệ thức truy hồi (*recurrence relations*). Những chủ đề như vậy theo truyền thống thường chỉ được trình bày lướt qua trong các khóa học toán, và vì thế các tiểu mục sau đây được thiết kế không chỉ để rèn luyện kỹ lưỡng cách sử dụng các ký hiệu sắp được định nghĩa, mà còn để minh họa sâu sắc các dạng tính toán và kỹ thuật sẽ hữu ích nhất cho chúng ta.

*Lưu ý quan trọng:* Mặc dù các tiểu mục tiếp theo cung cấp một sự rèn luyện khá toàn diện về các kỹ năng toán học cần thiết gắn liền với việc nghiên cứu thuật toán máy tính, hầu hết độc giả thoạt đầu sẽ chưa thấy ngay mối liên hệ mật thiết giữa phần kiến thức này và lập trình máy tính (ngoại trừ ở Mục 1.2.1). Người đọc có thể chọn đọc kỹ các tiểu mục sau đây với niềm tin ngầm định vào lời khẳng định của tác giả rằng các chủ đề được bàn tới ở đây quả thực rất thiết thực; nhưng để tạo động lực, có lẽ tốt hơn là nên *đọc lướt nhẹ qua mục này trong lần đầu tiên, và* (sau khi đã thấy vô số ứng dụng của các kỹ thuật này trong các chương tương lai) *quay lại đọc kỹ hơn để nghiên cứu chuyên sâu*. Nếu dành quá nhiều thời gian học phần tài liệu này ngay trong lần đầu tiên đọc sách, một người có thể sẽ chẳng bao giờ tiến tới được các chủ đề lập trình máy tính! Tuy nhiên, mỗi độc giả ít nhất nên làm quen với nội dung tổng quát của các tiểu mục này, và nên thử giải một vài bài tập ngay từ lần đọc đầu tiên. Mục 1.2.10 cần được đặc biệt chú ý, vì nó là điểm xuất phát cho phần lớn các nội dung lý thuyết

<!-- [Vol. 1 | Book Page 11 | PDF Page 27] -->

được phát triển về sau. Mục 1.3, nối tiếp ngay sau Mục 1.2, sẽ đột ngột rời khỏi lãnh địa của "toán học thuần túy" để bước vào "lập trình máy tính thuần túy".

Một bản trình bày mở rộng và thong thả hơn cho phần lớn nội dung dưới đây có thể được tìm thấy trong cuốn sách *Concrete Mathematics* của Graham, Knuth, và Patashnik, ấn bản lần thứ hai (Reading, Mass.: Addison–Wesley, 1994). Cuốn sách đó sẽ được gọi ngắn gọn là *CMath* khi chúng ta cần tham chiếu đến nó về sau.

---

### 1.2.1. Quy nạp toán học (Mathematical Induction)

Cho $P(n)$ là một mệnh đề nào đó về số nguyên $n$; ví dụ, $P(n)$ có thể là "$n$ nhân với $(n + 3)$ là một số chẵn", hoặc "nếu $n \ge 10$, thì $2^n > n^3$". Giả sử chúng ta muốn *chứng minh rằng $P(n)$ đúng với mọi số nguyên dương $n$*. Một cách quan trọng để làm điều này là:

a) Đưa ra một chứng minh rằng $P(1)$ đúng.
b) Đưa ra một chứng minh rằng "nếu tất cả $P(1), P(2), \dots, P(n)$ đều đúng, thì $P(n + 1)$ cũng đúng"; chứng minh này phải hợp lệ với mọi số nguyên dương $n$.

Làm ví dụ, hãy xét dãy các phương trình sau đây mà nhiều người đã độc lập khám phá ra từ thời cổ đại:

$$\begin{aligned}
1 &= 1^2, \\
1 + 3 &= 2^2, \\
1 + 3 + 5 &= 3^2, \\
1 + 3 + 5 + 7 &= 4^2, \\
1 + 3 + 5 + 7 + 9 &= 5^2.
\end{aligned} \tag{1}$$

Ta có thể phát biểu tính chất tổng quát như sau:

$$1 + 3 + \dots + (2n - 1) = n^2. \tag{2}$$

Tạm thời, chúng ta hãy gọi phương trình này là $P(n)$; chúng ta muốn chứng minh rằng $P(n)$ đúng với mọi $n$ dương. Theo quy trình vạch ra ở trên, ta có:

a) "$P(1)$ đúng, vì $1 = 1^2$."
b) "Nếu tất cả $P(1), \dots, P(n)$ đều đúng, thì nói riêng, $P(n)$ đúng, nên Phương trình $(2)$ nghiệm đúng; cộng $2n + 1$ vào cả hai vế ta thu được

$$1 + 3 + \dots + (2n - 1) + (2n + 1) = n^2 + 2n + 1 = (n + 1)^2,$$

điều này chứng tỏ rằng $P(n + 1)$ cũng đúng."

Chúng ta có thể xem phương pháp này như một *thủ tục chứng minh bằng thuật toán* (*algorithmic proof procedure*). Thực vậy, thuật toán sau đây tạo ra một chứng minh cho $P(n)$ với bất kỳ số nguyên dương $n$ nào, giả sử rằng các bước (a) và (b) ở trên đã được giải quyết:

**Thuật toán I** (*Xây dựng một chứng minh — Construct a proof*). Cho một số nguyên dương $n$, thuật toán này sẽ xuất ra một chứng minh rằng $P(n)$ là đúng.

- **I1.** [Chứng minh $P(1)$.] Đặt $k \leftarrow 1$, và, theo (a), xuất ra một chứng minh của $P(1)$.

<!-- [Vol. 1 | Book Page 12 | PDF Page 28] -->

- **I2.** [$k = n$?] Nếu $k = n$, kết thúc thuật toán; chứng minh cần tìm đã được xuất ra.
- **I3.** [Chứng minh $P(k + 1)$.] Theo (b), xuất ra một chứng minh rằng "Nếu tất cả $P(1), \dots, P(k)$ đều đúng, thì $P(k + 1)$ đúng." Đồng thời xuất ra câu "Chúng ta đã chứng minh được $P(1), \dots, P(k)$; do đó $P(k + 1)$ là đúng."
- **I4.** [Tăng $k$.] Tăng $k$ thêm $1$ và quay lại bước I2. $\blacksquare$

![Fig. 2. Algorithm I: Mathematical induction.](../../assets/vol1/fig_01_02_algorithm_i.png)

Vì thuật toán này rõ ràng trình bày một chứng minh của $P(n)$ với bất kỳ $n$ nào cho trước, nên kỹ thuật chứng minh bao gồm hai bước (a) và (b) là hợp lệ về mặt logic. Nó được gọi là *chứng minh bằng quy nạp toán học* (*proof by mathematical induction*).

Khái niệm quy nạp toán học cần được phân biệt với cái thường được gọi là lập luận quy nạp (*inductive reasoning*) trong khoa học. Một nhà khoa học thu thập các quan sát cụ thể rồi tạo ra, bằng "quy nạp", một lý thuyết tổng quát hoặc giả thuyết giải thích cho các sự kiện này; ví dụ, chúng ta có thể quan sát năm hệ thức trong $(1)$ ở trên rồi đề xuất $(2)$. Theo nghĩa này, quy nạp chẳng qua chỉ là phỏng đoán tốt nhất của chúng ta về tình huống đó; các nhà toán học sẽ gọi nó là một kết quả thực nghiệm (*empirical result*) hoặc một giả thuyết (*conjecture*).

Một ví dụ khác sẽ giúp làm rõ điều này. Gọi $p(n)$ là số *phân hoạch* (*partitions*) của $n$, tức là số cách khác nhau để viết $n$ thành tổng của các số nguyên dương mà không tính đến thứ tự. Vì $5$ có thể được phân hoạch theo đúng bảy cách,

$$1 + 1 + 1 + 1 + 1 = 2 + 1 + 1 + 1 = 2 + 2 + 1 = 3 + 1 + 1 = 3 + 2 = 4 + 1 = 5,$$

nên ta có $p(5) = 7$. Thực tế, rất dễ xác lập một vài giá trị đầu tiên,

$$p(1) = 1, \quad p(2) = 2, \quad p(3) = 3, \quad p(4) = 5, \quad p(5) = 7.$$

Tại thời điểm này, chúng ta có thể tạm thời đề xuất, bằng quy nạp, giả thuyết rằng dãy $p(2), p(3), \dots$ chạy qua các *số nguyên tố* (*prime numbers*). Để kiểm nghiệm giả thuyết này, chúng ta tiến hành tính $p(6)$ và kỳ diệu thay! $p(6) = 11$, củng cố phỏng đoán của chúng ta.

[Thật không may, $p(7)$ hóa ra lại bằng $15$, làm hỏng tất cả, và chúng ta phải thử lại. Các số $p(n)$ được biết là khá phức tạp, mặc dù S. Ramanujan đã thành công trong việc dự đoán và chứng minh nhiều điều phi thường về chúng. Để biết thêm thông tin, xem G. H. Hardy, *Ramanujan* (London: Cambridge University Press, 1940), Chương 6 và 8.]

Quy nạp toán học hoàn toàn khác với quy nạp theo nghĩa vừa giải thích. Nó không chỉ là sự phỏng đoán, mà là một chứng minh dứt khoát cho một mệnh đề; thực chất, nó là một chứng minh cho vô hạn mệnh đề, mỗi mệnh đề ứng với một giá trị $n$. Sở dĩ nó được gọi là "quy nạp" chỉ bởi vì trước hết người ta phải bằng cách nào đó quyết định xem *cái gì* cần được chứng minh,

<!-- [Vol. 1 | Book Page 13 | PDF Page 29] -->

*trước khi* người ta có thể áp dụng kỹ thuật quy nạp toán học. Từ đây trở đi trong bộ sách này, chúng ta sẽ chỉ sử dụng từ quy nạp (*induction*) khi muốn hàm ý chứng minh bằng quy nạp toán học.

Có một cách hình học để chứng minh Phương trình $(2)$. Hình 3 cho thấy, với $n = 6$, $n^2$ ô vuông được chia thành các nhóm gồm $1 + 3 + \dots + (2n - 1)$ ô. Tuy nhiên, xét đến cùng, bức hình này chỉ có thể được coi là một "chứng minh" nếu chúng ta chỉ ra được rằng cách dựng hình đó có thể thực hiện được với mọi $n$, và một sự thuyết minh như vậy về bản chất cũng giống hệt như một chứng minh bằng quy nạp.

![Fig. 3. The sum of odd numbers is a square.](../../assets/vol1/fig_01_03_sum_of_odd_numbers.png)

Chứng minh của chúng ta cho Phương trình $(2)$ chỉ sử dụng một trường hợp đặc biệt của (b); chúng ta mới chỉ chứng minh rằng tính đúng đắn của $P(n)$ kéo theo tính đúng đắn của $P(n + 1)$. Đây là một trường hợp đơn giản quan trọng thường xuyên xuất hiện, nhưng ví dụ tiếp theo sẽ minh họa rõ hơn đôi chút sức mạnh của phương pháp này. Chúng ta định nghĩa *dãy Fibonacci* (*Fibonacci sequence*) $F_0, F_1, F_2, \dots$ theo quy tắc $F_0 = 0$, $F_1 = 1$, và mỗi số hạng tiếp theo là tổng của hai số hạng đứng ngay trước nó. Như vậy dãy số bắt đầu bằng $0, 1, 1, 2, 3, 5, 8, 13, \dots$; chúng ta sẽ khảo sát chi tiết dãy số này trong Mục 1.2.8. Bây giờ chúng ta sẽ chứng minh rằng nếu $\phi$ là số $(1 + \sqrt{5})/2$ thì ta có

$$F_n \le \phi^{n-1} \tag{3}$$

với mọi số nguyên dương $n$. Gọi công thức này là $P(n)$.

Nếu $n = 1$, thì $F_1 = 1 = \phi^0 = \phi^{n-1}$, nên bước (a) đã hoàn tất. Đối với bước (b), trước tiên ta nhận thấy rằng $P(2)$ cũng đúng, vì $F_2 = 1 < 1.6 < \phi^1 = \phi^{2-1}$. Bây giờ, nếu tất cả $P(1), P(2), \dots, P(n)$ đều đúng và $n > 1$, ta biết nói riêng rằng $P(n - 1)$ và $P(n)$ là đúng; do đó $F_{n-1} \le \phi^{n-2}$ và $F_n \le \phi^{n-1}$. Cộng hai bất đẳng thức này lại, ta được

$$F_{n+1} = F_{n-1} + F_n \le \phi^{n-2} + \phi^{n-1} = \phi^{n-2}(1 + \phi). \tag{4}$$

Tính chất quan trọng của số $\phi$, và thực sự cũng chính là lý do ngay từ đầu chúng ta chọn con số này cho bài toán, là

$$1 + \phi = \phi^2. \tag{5}$$

Thay $(5)$ vào $(4)$ cho ta $F_{n+1} \le \phi^n$, tức là $P(n + 1)$. Vậy bước (b) đã được thực hiện xong, và $(3)$ đã được chứng minh bằng quy nạp toán học. Lưu ý rằng ở đây chúng ta đã tiếp cận bước (b) theo hai cách khác nhau: Chúng ta chứng minh $P(n + 1)$ *trực tiếp* khi $n = 1$, và sử dụng phương pháp quy nạp khi $n > 1$. Điều này là cần thiết, bởi vì khi $n = 1$ thì việc tham chiếu tới $P(n - 1) = P(0)$ sẽ không hợp lệ.

Quy nạp toán học cũng có thể được dùng để chứng minh các tính chất về *thuật toán*. Hãy xét sự tổng quát hóa sau đây của thuật toán Euclid.

**Thuật toán E** (*Thuật toán Euclid mở rộng — Extended Euclid's algorithm*). Cho hai số nguyên dương $m$ và $n$, ta tính ước số chung lớn nhất $d$ của chúng cùng hai số nguyên $a$ và $b$, sao cho $am + bn = d$.

- **E1.** [Khởi tạo.] Đặt $a' \leftarrow b \leftarrow 1$, $a \leftarrow b' \leftarrow 0$, $c \leftarrow m$, $d \leftarrow n$.

<!-- [Vol. 1 | Book Page 14 | PDF Page 30] -->

- **E2.** [Chia.] Gọi $q$ và $r$ lần lượt là thương số và số dư của phép chia $c$ cho $d$. (Ta có $c = qd + r$ và $0 \le r < d$.)
- **E3.** [Số dư bằng 0?] Nếu $r = 0$, thuật toán kết thúc; trong trường hợp này ta có $am + bn = d$ như mong muốn.
- **E4.** [Lặp lại.] Đặt $c \leftarrow d$, $d \leftarrow r$, $t \leftarrow a'$, $a' \leftarrow a$, $a \leftarrow t - qa$, $t \leftarrow b'$, $b' \leftarrow b$, $b \leftarrow t - qb$, và quay lại bước E2. $\blacksquare$

Nếu chúng ta lược bỏ các biến $a$, $b$, $a'$, và $b'$ khỏi thuật toán này và dùng $m$ và $n$ cho các biến phụ $c$ và $d$, ta sẽ thu lại thuật toán cũ 1.1E. Phiên bản mới làm thêm một chút việc nữa là xác định các hệ số $a$ và $b$. Giả sử $m = 1769$ và $n = 551$; ta lần lượt có (sau bước E2):

$$\begin{array}{rrrrrrrr}
a' & a & b' & b & c & d & q & r \\[2pt]
1 & 0 & 0 & 1 & 1769 & 551 & 3 & 116 \\
0 & 1 & 1 & -3 & 551 & 116 & 4 & 87 \\
1 & -4 & -3 & 13 & 116 & 87 & 1 & 29 \\
-4 & 5 & 13 & -16 & 87 & 29 & 3 & 0
\end{array}$$

Đáp số thu được là chính xác: $5 \times 1769 - 16 \times 551 = 8845 - 8816 = 29$, chính là ước số chung lớn nhất của $1769$ và $551$.

Bài toán đặt ra là *chứng minh* rằng thuật toán này hoạt động đúng đắn với mọi $m$ và $n$. Chúng ta có thể thử áp dụng phương pháp quy nạp toán học bằng cách đặt $P(n)$ là mệnh đề "Thuật toán E hoạt động đúng với $n$ và mọi số nguyên $m$". Tuy nhiên, hướng tiếp cận đó không dễ dàng thành công ngay, và chúng ta cần chứng minh thêm một số sự kiện phụ. Sau một hồi nghiên cứu, ta thấy rằng cần phải chứng minh một điều gì đó về $a$, $b$, $a'$, và $b'$, và sự kiện thích hợp chính là các đẳng thức

$$a'm + b'n = c, \qquad am + bn = d \tag{6}$$

luôn nghiệm đúng mỗi khi bước E2 được thực thi. Ta có thể chứng minh trực tiếp các đẳng thức này bằng cách nhận xét rằng chúng hiển nhiên đúng ở lần đầu tiên ta đi tới E2, và bước E4 không làm thay đổi tính đúng đắn của chúng. (Xem bài tập 6.)

Bây giờ chúng ta đã sẵn sàng chỉ ra rằng Thuật toán E là đúng đắn, bằng quy nạp theo $n$: Nếu $m$ là bội số của $n$, thuật toán hiển nhiên hoạt động đúng, vì ta hoàn tất ngay lập tức tại E3 ngay trong lần đầu tiên. Trường hợp này luôn xảy ra khi $n = 1$. Trường hợp duy nhất còn lại là khi $n > 1$ và $m$ không phải là bội số của $n$. Trong trường hợp như vậy, thuật toán tiến hành đặt $c \leftarrow n$, $d \leftarrow r$ sau lần thực hiện đầu tiên, và vì $r < n$, *ta có thể giả sử theo quy nạp* rằng giá trị cuối cùng của $d$ là ước số chung lớn nhất (gcd) của $n$ và $r$. Theo lập luận đã nêu ở Mục 1.1, cặp $\{m, n\}$ và cặp $\{n, r\}$ có cùng các ước số chung, và nói riêng, chúng có cùng ước số chung lớn nhất. Do đó $d$ là ước số chung lớn nhất của $m$ và $n$, đồng thời $am + bn = d$ theo $(6)$.

Cụm từ in nghiêng trong chứng minh trên minh họa ngôn ngữ quy ước rất hay được dùng trong một chứng minh quy nạp: Khi thực hiện phần (b) của phép dựng, thay vì nói "Bây giờ chúng ta sẽ giả sử $P(1), P(2), \dots, P(n)$, và với giả thiết này chúng ta sẽ chứng minh $P(n + 1)$", người ta thường nói đơn giản là "Bây giờ chúng ta sẽ chứng minh $P(n)$; *ta có thể giả sử theo quy nạp* rằng $P(k)$ đúng với mọi $1 \le k < n$."

<!-- [Vol. 1 | Book Page 15 | PDF Page 31] -->

![Fig. 4. Flow chart for Algorithm E, labeled with assertions that prove the validity of the algorithm.](../../assets/vol1/fig_01_04_algorithm_e_assertions.png)

Nếu chúng ta xem xét thật kỹ lập luận này và thay đổi góc nhìn một chút, ta có thể hình dung ra một phương pháp tổng quát áp dụng được cho việc chứng minh tính đúng đắn của *bất kỳ* thuật toán nào. Ý tưởng là lấy một lưu đồ của thuật toán nào đó và gắn nhãn cho mỗi mũi tên bằng một khẳng định (*assertion*) về trạng thái hiện thời tại thời điểm quá trình tính toán đi qua mũi tên đó. Xem Hình 4, nơi các khẳng định đã được đánh nhãn *A1*, *A2*, $\dots$, *A6*. (Tất cả các khẳng định này đều có thêm điều kiện ràng buộc rằng các biến là số nguyên; điều kiện này đã được lược bớt để tiết kiệm chỗ.) *A1* đưa ra các giả thiết ban đầu khi bước vào thuật toán, còn *A4* phát biểu điều chúng ta hy vọng chứng minh được về các giá trị đầu ra $a$, $b$, và $d$.

Phương pháp tổng quát bao gồm việc chứng minh, đối với mỗi ô trong lưu đồ, rằng

$$\begin{aligned}
&\text{nếu bất kỳ một khẳng định nào trên các mũi tên dẫn vào ô đó} \\
&\text{là đúng trước khi phép toán trong ô đó được thực hiện, thì tất cả} \\
&\text{các khẳng định trên các mũi tên dẫn ra khỏi ô đó đều đúng} \\
&\text{sau khi phép toán được thực hiện.}
\end{aligned} \tag{7}$$

Như vậy, chẳng hạn, chúng ta phải chứng minh rằng hoặc *A2* hoặc *A6* trước E2 sẽ kéo theo *A3* sau E2. (Trong trường hợp này *A2* là một mệnh đề mạnh hơn *A6*; nghĩa là *A2* kéo theo *A6*. Vì vậy ta chỉ cần chứng minh rằng *A6* trước E2 kéo theo *A3* sau đó. Lưu ý rằng điều kiện $d > 0$ là cần thiết trong *A6* chỉ cốt để chứng minh rằng bản thân phép toán E2 có nghĩa.) Ta cũng cần chỉ ra rằng *A3* cùng với $r = 0$ kéo theo *A4*; rằng *A3* cùng với $r \ne 0$ kéo theo *A5*; v.v. Mỗi chứng minh cần thiết đều rất dễ dàng và trực tiếp.

*Một khi mệnh đề $(7)$ đã được chứng minh cho từng ô, hệ quả tất yếu là mọi khẳng định đều đúng trong suốt bất kỳ quá trình thực thi nào của thuật toán.* Bởi lẽ bây giờ ta có thể dùng quy nạp

<!-- [Vol. 1 | Book Page 16 | PDF Page 32] -->

theo số bước của phép tính, hiểu theo nghĩa là số mũi tên đã đi qua trong lưu đồ. Khi đi qua mũi tên đầu tiên — mũi tên xuất phát từ "Start" — khẳng định *A1* là đúng vì ta luôn giả định rằng các giá trị đầu vào đáp ứng đúng đặc tả; do đó khẳng định trên mũi tên đầu tiên đi qua là đúng. Nếu khẳng định gắn nhãn cho mũi tên thứ $n$ là đúng, thì theo $(7)$ khẳng định gắn nhãn cho mũi tên thứ $(n + 1)$ cũng đúng.

Sử dụng phương pháp tổng quát này, bài toán chứng minh một thuật toán cho trước là đúng đắn rõ ràng chủ yếu nằm ở việc phát minh ra các khẳng định thích hợp để đặt vào lưu đồ. Một khi bước nhảy quy nạp này đã được thực hiện, việc tiến hành chứng minh rằng mỗi khẳng định dẫn vào một ô kéo theo về mặt logic mỗi khẳng định dẫn ra khỏi ô đó hầu như chỉ còn là công việc máy móc thường quy. Thực tế, ngay cả việc phát minh ra bản thân các khẳng định cũng khá thường quy một khi một vài khẳng định khó nhất đã được tìm ra; chẳng hạn trong ví dụ của chúng ta, rất đơn giản để viết ra nội dung cơ bản của *A2*, *A3*, và *A5* nếu chỉ biết trước *A1*, *A4*, và *A6*. Trong ví dụ của chúng ta, khẳng định *A6* chính là phần sáng tạo của phép chứng minh; mọi phần còn lại về nguyên tắc đều có thể được bổ sung một cách cơ giới. Chính vì vậy, trong cuốn sách này chúng tôi không cố đưa ra các chứng minh hình thức chi tiết cho các thuật toán tiếp theo ở mức độ chi tiết như trong Hình 4. Chỉ cần phát biểu các khẳng định quy nạp then chốt là đủ. Những khẳng định đó hoặc sẽ xuất hiện trong phần thảo luận ngay sau thuật toán, hoặc được đưa vào dưới dạng các chú thích trong ngoặc đơn ngay trong văn bản của chính thuật toán đó.

Cách tiếp cận nhằm chứng minh tính đúng đắn của thuật toán này còn có một khía cạnh khác thậm chí còn quan trọng hơn: *Nó phản chiếu đúng cách thức chúng ta hiểu một thuật toán.* Hãy nhớ lại rằng trong Mục 1.1, người đọc đã được khuyến cáo không nên kỳ vọng đọc một thuật toán như đọc một phần của cuốn tiểu thuyết; việc chạy thử thuật toán một hoặc hai lần trên một số dữ liệu mẫu đã được khuyến nghị. Điều này được đề xuất chính là bởi vì việc chạy nháp qua một ví dụ của thuật toán giúp người đọc tự hình thành trong đầu các khẳng định khác nhau. Quan điểm của tác giả là chúng ta chỉ thực sự hiểu tại sao một thuật toán lại đúng đắn khi đạt tới thời điểm mà tâm trí chúng ta đã ngầm điền đầy đủ mọi khẳng định, giống như đã làm trong Hình 4. Quan điểm này mang những hệ quả tâm lý học quan trọng đối với việc truyền đạt thuật toán một cách hiệu quả từ người này sang người khác: Nó hàm ý rằng các khẳng định then chốt — những khẳng định không thể dễ dàng suy ra một cách tự động — cần phải luôn được phát biểu tường minh mỗi khi giải thích một thuật toán cho người khác. Khi trình bày Thuật toán E, khẳng định *A6* cũng cần phải được nhắc đến.

Tuy nhiên, một độc giả tinh ý hẳn sẽ nhận ra một lỗ hổng lớn trong chứng minh vừa rồi của chúng ta cho Thuật toán E. Chúng ta chưa hề chỉ ra rằng thuật toán sẽ kết thúc; tất cả những gì chúng ta đã chứng minh chỉ là *nếu* nó kết thúc, thì nó sẽ đưa ra đáp số đúng!

(Chẳng hạn, hãy lưu ý rằng Thuật toán E vẫn có nghĩa nếu ta cho phép các biến $m$, $n$, $c$, và $r$ của nó nhận các giá trị có dạng $u + v\sqrt{2}$, trong đó $u$ và $v$ là các số nguyên. Các biến $q$, $a$, $b$, $a'$, $b'$ vẫn giữ giá trị nguyên. Nếu ta bắt đầu thuật toán với $m = 12 - 6\sqrt{2}$ và $n = 20 - 10\sqrt{2}$, chẳng hạn, nó sẽ tính ra một "ước số chung lớn nhất" $d = 4 - 2\sqrt{2}$ với $a = +2$, $b = -1$. Ngay cả dưới sự mở rộng giả thiết này, các chứng minh cho các khẳng định từ *A1* đến *A6* vẫn còn nguyên hiệu lực; do đó mọi khẳng định đều đúng trong suốt bất kỳ quá trình thực thi nào của thuật toán. Nhưng nếu ta bắt đầu thủ tục với $m = 1$ và $n = \sqrt{2}$, quá trình tính toán sẽ không bao giờ

<!-- [Vol. 1 | Book Page 17 | PDF Page 33] -->

kết thúc (xem bài tập 12). Do đó, một chứng minh cho các khẳng định từ *A1* đến *A6* *không* chứng minh được về mặt logic rằng thuật toán là hữu hạn.)

Các chứng minh về tính kết thúc (*termination*) thường được xử lý riêng biệt. Nhưng bài tập 13 chỉ ra rằng trong nhiều trường hợp quan trọng, ta *hoàn toàn có thể* mở rộng phương pháp ở trên sao cho chứng minh về tính kết thúc được bao gồm luôn như một sản phẩm phụ.

Chúng ta đã hai lần chứng minh tính đúng đắn của Thuật toán E. Để chặt chẽ tuyệt đối về mặt logic, chúng ta cũng nên thử chứng minh rằng thuật toán đầu tiên trong mục này, Thuật toán I, là đúng đắn; thực tế, chúng ta đã sử dụng Thuật toán I để xác lập tính đúng đắn cho bất kỳ chứng minh nào bằng quy nạp. Tuy nhiên, nếu chúng ta cố *chứng minh* rằng Thuật toán I hoạt động đúng, chúng ta sẽ đối mặt với một tình thế tiến thoái lưỡng nan — chúng ta không thể thực sự chứng minh nó mà không sử dụng lại chính quy nạp! Lập luận khi đó sẽ bị luẩn quẩn (*circular*).

Xét đến tận cùng, *mọi* tính chất của các số nguyên đều phải được chứng minh bằng cách sử dụng quy nạp ở một bước nào đó trên chặng đường suy diễn, bởi vì nếu đi xuống tới những khái niệm cơ bản nhất, bản thân các số nguyên về thực chất được *định nghĩa* bằng quy nạp. Do đó, chúng ta có thể coi ý tưởng rằng bất kỳ số nguyên dương $n$ nào cũng hoặc bằng $1$ hoặc có thể đạt tới được bằng cách bắt đầu từ $1$ rồi cộng $1$ lặp đi lặp lại như một tiên đề; điều này là đủ để chứng minh rằng Thuật toán I là hợp lệ. [Để xem một nghiên cứu chặt chẽ về các khái niệm nền tảng của số nguyên, hãy đọc bài báo "On Mathematical Induction" của Leon Henkin, *AMM* **67** (1960), 323–338.]

Vì vậy, ý tưởng đằng sau quy nạp toán học có mối liên hệ mật thiết với khái niệm con số. Người châu Âu đầu tiên áp dụng quy nạp toán học vào các chứng minh chặt chẽ là nhà khoa học người Ý Francesco Maurolico vào năm 1575. Pierre de Fermat đã thực hiện những cải tiến xa hơn vào đầu thế kỷ 17; ông gọi đó là "phương pháp cực hạn giảm vô hạn" ("method of infinite descent"). Khái niệm này cũng xuất hiện rõ nét trong các tác phẩm muộn hơn của Blaise Pascal (1653). Cụm từ "quy nạp toán học" ("mathematical induction") dường như được A. De Morgan đặt ra vào đầu thế kỷ 19. [Xem *AMM* **24** (1917), 199–207; **25** (1918), 197–201; *Arch. Hist. Exact Sci.* **9** (1972), 1–21.] Thảo luận sâu hơn về quy nạp toán học có thể được tìm thấy trong cuốn sách của G. Pólya, *Induction and Analogy in Mathematics* (Princeton, N.J.: Princeton University Press, 1954), Chương 7.

Cách phát biểu việc chứng minh thuật toán thông qua các khẳng định và quy nạp như trình bày ở trên về cơ bản thuộc về R. W. Floyd. Ông đã chỉ ra rằng định nghĩa ngữ nghĩa của mỗi phép toán trong một ngôn ngữ lập trình có thể được phát biểu như một quy tắc logic cho biết chính xác những khẳng định nào có thể được chứng minh sau phép toán đó, dựa trên những khẳng định nào đã đúng từ trước [xem "Assigning Meanings to Programs," *Proc. Symp. Appl. Math.*, Amer. Math. Soc., **19** (1967), 19–32]. Những ý tưởng tương tự cũng được nêu lên một cách độc lập bởi Peter Naur, *BIT* **6** (1966), 310–316, người gọi các khẳng định là "các ảnh chụp tổng quát" ("general snapshots"). Một sự tinh chỉnh quan trọng — khái niệm "bất biến" ("invariants") — đã được C. A. R. Hoare đưa ra; xem chẳng hạn *CACM* **14** (1971), 39–45. Các tác giả sau này nhận thấy việc đảo ngược chiều suy diễn của Floyd mang lại nhiều thuận lợi: đi từ một khẳng định cần phải đúng *sau* một phép toán tới "tiền điều kiện yếu nhất" ("weakest precondition") bắt buộc phải đúng *trước khi* phép toán được thực hiện; cách tiếp cận như vậy cho phép khám phá ra những thuật toán mới được đảm bảo là đúng đắn, nếu chúng ta xuất phát từ các đặc tả của đầu ra mong muốn rồi làm ngược trở lại. [Xem E. W. Dijkstra, *CACM* **18** (1975), 453–457; *A Discipline of Programming* (Prentice–Hall, 1976).]

<!-- [Vol. 1 | Book Page 18 | PDF Page 34] -->

Khái niệm các khẳng định quy nạp thực ra đã xuất hiện dưới dạng phôi thai từ năm 1946, cùng thời điểm lưu đồ được H. H. Goldstine và J. von Neumann giới thiệu. Các lưu đồ nguyên thủy của hai ông bao gồm các "ô khẳng định" ("assertion boxes") có sự tương đồng mật thiết với các khẳng định trong Hình 4. [Xem John von Neumann, *Collected Works* **5** (New York: Macmillan, 1963), 91–99. Xem thêm các nhận xét sớm của A. M. Turing về việc kiểm chứng trong *Report of a Conference on High Speed Automatic Calculating Machines* (Cambridge Univ., 1949), 67–68 và các hình vẽ; được in lại kèm bình luận của F. L. Morris và C. B. Jones trong *Annals of the History of Computing* **6** (1984), 139–143.]

> *Việc thấu hiểu lý thuyết của một thường trình có thể được hỗ trợ rất nhiều bằng cách cung cấp, ngay tại thời điểm xây dựng, một hoặc hai phát biểu liên quan đến trạng thái của cỗ máy tại những điểm được lựa chọn khéo léo. ...*
> *Ở dạng cực đoan của phương pháp lý thuyết, một chứng minh toán học kín kẽ không kẽ hở được đưa ra cho các khẳng định.*
> *Ở dạng cực đoan của phương pháp thực nghiệm, thường trình được chạy thử trên máy với nhiều điều kiện ban đầu đa dạng và được tuyên bố là đạt yêu cầu nếu các khẳng định đều nghiệm đúng trong từng trường hợp.*
> *Cả hai phương pháp đều có những điểm yếu của riêng mình.*
> — A. M. TURING, *Ferranti Mark I Programming Manual* (1950)

---

#### BÀI TẬP (EXERCISES)

**1.** $[05]$ Hãy giải thích cách sửa đổi ý tưởng chứng minh bằng quy nạp toán học trong trường hợp chúng ta muốn chứng minh một mệnh đề $P(n)$ nào đó cho mọi số nguyên *không âm* — tức là cho $n = 0, 1, 2, \dots$ thay vì cho $n = 1, 2, 3, \dots$.

**► 2.** $[15]$ Chắc chắn phải có điều gì đó sai trong chứng minh dưới đây. Đó là gì?
"**Định lý.** Cho $a$ là một số dương bất kỳ. Với mọi số nguyên dương $n$ ta có $a^{n-1} = 1$. *Chứng minh.* Nếu $n = 1$, $a^{n-1} = a^{1-1} = a^0 = 1$. Và theo quy nạp, giả sử rằng định lý đúng với $1, 2, \dots, n$, ta có

$$a^{(n+1)-1} = a^n = \frac{a^{n-1} \times a^{n-1}}{a^{(n-1)-1}} = \frac{1 \times 1}{1} = 1;$$

do đó định lý cũng đúng với $n + 1$."

**3.** $[18]$ Chứng minh bằng quy nạp sau đây trông có vẻ đúng, nhưng vì lý do nào đó phương trình ứng với $n = 6$ lại cho $\frac{1}{2} + \frac{1}{6} + \frac{1}{12} + \frac{1}{20} + \frac{1}{30} = \frac{5}{6}$ ở vế trái, và $\frac{3}{2} - \frac{1}{6} = \frac{4}{3}$ ở vế phải. Bạn có thể tìm ra chỗ sai không? "**Định lý.**

$$\frac{1}{1 \times 2} + \frac{1}{2 \times 3} + \dots + \frac{1}{(n - 1) \times n} = \frac{3}{2} - \frac{1}{n}.$$

*Chứng minh.* Ta dùng quy nạp theo $n$. Với $n = 1$, hiển nhiên $3/2 - 1/n = 1/(1 \times 2)$; và, giả sử rằng định lý đúng với $n$,

$$\begin{aligned}
\frac{1}{1 \times 2} + \dots + \frac{1}{(n - 1) \times n} + \frac{1}{n \times (n + 1)} \\
&= \frac{3}{2} - \frac{1}{n} + \frac{1}{n(n + 1)} = \frac{3}{2} - \frac{1}{n} + \left(\frac{1}{n} - \frac{1}{n + 1}\right) = \frac{3}{2} - \frac{1}{n + 1}.\text{"}
\end{aligned}$$

**4.** $[20]$ Chứng minh rằng, bên cạnh Phương trình $(3)$, các số Fibonacci còn thỏa mãn $F_n \ge \phi^{n-2}$.

<!-- [Vol. 1 | Book Page 19 | PDF Page 35] -->

**5.** $[21]$ Một *số nguyên tố* (*prime number*) là một số nguyên $> 1$ không có ước số nguyên dương nào khác ngoài $1$ và chính nó. Sử dụng định nghĩa này và quy nạp toán học, hãy chứng minh rằng mọi số nguyên $> 1$ đều có thể được viết thành tích của một hoặc nhiều số nguyên tố.

**6.** $[20]$ Chứng minh rằng nếu các Phương trình $(6)$ nghiệm đúng trước khi bước E4 được thực hiện, thì chúng cũng nghiệm đúng sau đó.

**7.** $[23]$ Hãy phát biểu và chứng minh bằng quy nạp một quy tắc cho các tổng $1^2$, $2^2 - 1^2$, $3^2 - 2^2 + 1^2$, $4^2 - 3^2 + 2^2 - 1^2$, $5^2 - 4^2 + 3^2 - 2^2 + 1^2$, v.v.

**► 8.** $[25]$ (a) Chứng minh định lý sau đây của Nicomachus (khoảng năm 100 SCN) bằng quy nạp: $1^3 = 1$, $2^3 = 3 + 5$, $3^3 = 7 + 9 + 11$, $4^3 = 13 + 15 + 17 + 19$, v.v. (b) Sử dụng kết quả này để chứng minh công thức kỳ diệu $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

[*Ghi chú:* Một cách diễn giải hình học hấp dẫn cho công thức này, được R. W. Floyd gợi ý cho tác giả, được thể hiện trong Hình 5. Ý tưởng này có liên hệ với định lý của Nicomachus và Hình 3. Các chứng minh "nhìn là thấy" ("look-see") khác có thể được tìm thấy trong các cuốn sách của Martin Gardner, *Knotted Doughnuts* (New York: Freeman, 1986), Chương 16; J. H. Conway và R. K. Guy, *The Book of Numbers* (New York: Copernicus, 1996), Chương 2.]

![Fig. 5. Geometric version of exercise 8(b).](../../assets/vol1/fig_01_05_geometric_nicomachus.png)

**9.** $[20]$ Chứng minh bằng quy nạp rằng nếu $0 < a < 1$, thì $(1 - a)^n \ge 1 - na$.

**10.** $[M22]$ Chứng minh bằng quy nạp rằng nếu $n \ge 10$, thì $2^n > n^3$.

**11.** $[M30]$ Tìm và chứng minh một công thức đơn giản cho tổng

$$\frac{1^3}{1^4 + 4} - \frac{3^3}{3^4 + 4} + \frac{5^3}{5^4 + 4} - \dots + \frac{(-1)^n (2n + 1)^3}{(2n + 1)^4 + 4}.$$

**12.** $[M25]$ Hãy chỉ ra cách tổng quát hóa Thuật toán E như đã nêu trong phần văn bản chính để nó chấp nhận các giá trị đầu vào có dạng $u + v\sqrt{2}$, trong đó $u$ và $v$ là các số nguyên, mà các phép tính vẫn có thể thực hiện được theo cách sơ cấp (tức là không cần dùng đến khai triển thập phân vô hạn của $\sqrt{2}$). Tuy nhiên, hãy chứng minh rằng quá trình tính toán sẽ không kết thúc nếu $m = 1$ và $n = \sqrt{2}$.

**► 13.** $[M23]$ Mở rộng Thuật toán E bằng cách thêm một biến mới $T$ và thêm phép toán "$T \leftarrow T + 1$" vào đầu mỗi bước. (Như vậy, $T$ giống như một chiếc đồng hồ đếm số bước đã thực thi.) Giả sử $T$ ban đầu bằng $0$, sao cho khẳng định *A1* trong Hình 4 trở thành "$m > 0$, $n = 0$, $T = 0$." Điều kiện bổ sung "$T = 1$" cũng được ghép thêm tương tự vào *A2*. Hãy chỉ ra cách ghép thêm các điều kiện bổ sung vào các khẳng định sao cho bất kỳ khẳng định nào trong số *A1*, *A2*, $\dots$, *A6* cũng đều kéo theo $T \le 3n$, và sao cho chứng minh quy nạp vẫn có thể thực hiện được. (Do đó quá trình tính toán bắt buộc phải kết thúc sau tối đa $3n$ bước.)

<!-- [Vol. 1 | Book Page 20 | PDF Page 36] -->

**14.** $[50]$ (R. W. Floyd.) Hãy viết một chương trình máy tính nhận đầu vào là các chương trình viết bằng một ngôn ngữ lập trình nào đó cùng với các khẳng định tùy chọn, rồi cố gắng tự động điền nốt các khẳng định còn lại cần thiết để tạo thành một chứng minh rằng chương trình máy tính đó là đúng đắn. (Ví dụ, hãy phấn đấu viết được một chương trình có khả năng chứng minh tính đúng đắn của Thuật toán E khi chỉ được cho trước các khẳng định *A1*, *A4*, và *A6*. Xem các bài báo của R. W. Floyd và J. C. King trong kỷ yếu hội nghị IFIP Congress, 1971, để thảo luận thêm.)

**► 15.** $[HM28]$ (*Quy nạp tổng quát — Generalized induction.*) Phần văn bản chính đã chỉ ra cách chứng minh các mệnh đề $P(n)$ phụ thuộc vào một số nguyên duy nhất $n$, nhưng chưa mô tả cách chứng minh các mệnh đề $P(m, n)$ phụ thuộc vào hai số nguyên. Trong những hoàn cảnh này, một chứng minh thường được đưa ra bằng một kiểu "quy nạp kép" ("double induction") nào đó, vốn rất hay gây bối rối. Thực ra, có một nguyên lý quan trọng tổng quát hơn quy nạp đơn giản, áp dụng được không chỉ cho trường hợp này mà còn cho cả những tình huống cần chứng minh các mệnh đề trên các tập hợp không đếm được — ví dụ, chứng minh $P(x)$ với mọi số thực $x$. Nguyên lý tổng quát này được gọi là *sắp thứ tự tốt* (*well-ordering*).

Cho "$\prec$" là một quan hệ trên một tập hợp $S$, thỏa mãn các tính chất sau:

i) Cho $x$, $y$, và $z$ thuộc $S$, nếu $x \prec y$ và $y \prec z$, thì $x \prec z$.
ii) Cho $x$ và $y$ thuộc $S$, có đúng một trong ba khả năng sau là đúng: $x \prec y$, $x = y$, hoặc $y \prec x$.
iii) Nếu $A$ là một tập con khác rỗng bất kỳ của $S$, tồn tại một phần tử $x$ thuộc $A$ sao cho $x \preceq y$ (tức là $x \prec y$ hoặc $x = y$) với mọi $y$ thuộc $A$.

Quan hệ này được gọi là một thứ tự tốt (*well-ordering*) của $S$. Ví dụ, rõ ràng là các số nguyên dương được sắp thứ tự tốt bởi quan hệ "nhỏ hơn" thông thường, $<$.

a) Chỉ ra rằng tập hợp *tất cả* các số nguyên không được sắp thứ tự tốt bởi $<$.
b) Hãy định nghĩa một quan hệ sắp thứ tự tốt trên tập hợp tất cả các số nguyên.
c) Tập hợp tất cả các số thực không âm có được sắp thứ tự tốt bởi $<$ hay không?
d) (*Thứ tự từ điển — Lexicographic order.*) Giả sử $S$ được sắp thứ tự tốt bởi $\prec$, và với $n > 0$ gọi $T_n$ là tập hợp tất cả các bộ $n$ phần tử $(x_1, x_2, \dots, x_n)$ với các phần tử $x_j$ thuộc $S$. Định nghĩa $(x_1, x_2, \dots, x_n) \prec (y_1, y_2, \dots, y_n)$ nếu tồn tại một số $k$, $1 \le k \le n$, sao cho $x_j = y_j$ với $1 \le j < k$, nhưng $x_k \prec y_k$ trong $S$. Hỏi $\prec$ có phải là một thứ tự tốt của $T_n$ hay không?
e) Tiếp tục phần (d), đặt $T = \bigcup_{n \ge 1} T_n$; định nghĩa $(x_1, x_2, \dots, x_m) \prec (y_1, y_2, \dots, y_n)$ nếu $x_j = y_j$ với $1 \le j < k$ và $x_k \prec y_k$, với một $k \le \min(m, n)$ nào đó, hoặc nếu $m < n$ và $x_j = y_j$ với $1 \le j \le m$. Hỏi $\prec$ có phải là một thứ tự tốt của $T$ hay không?
f) Chứng minh rằng $\prec$ là một thứ tự tốt của $S$ khi và chỉ khi nó thỏa mãn (i) và (ii) ở trên và không tồn tại dãy vô hạn $x_1, x_2, x_3, \dots$ nào sao cho $x_{j+1} \prec x_j$ với mọi $j \ge 1$.
g) Giả sử $S$ được sắp thứ tự tốt bởi $\prec$, và cho $P(x)$ là một mệnh đề về phần tử $x$ thuộc $S$. Chứng minh rằng nếu $P(x)$ có thể được chứng minh dưới giả thiết rằng $P(y)$ đúng với mọi $y \prec x$, thì $P(x)$ đúng với *mọi* $x$ thuộc $S$.

[*Ghi chú:* Phần (g) chính là sự tổng quát hóa của quy nạp đơn giản đã được hứa hẹn; trong trường hợp $S = \text{các số nguyên dương}$, nó chính là trường hợp quy nạp toán học đơn giản đã được khảo sát trong phần văn bản chính. Trong trường hợp đó, chúng ta được yêu cầu chứng minh rằng $P(1)$ đúng nếu $P(y)$ đúng với mọi số nguyên dương $y < 1$; điều này cũng giống hệt như nói rằng chúng ta phải chứng minh $P(1)$, bởi vì $P(y)$ chắc chắn là đúng (một cách tầm thường do tập rỗng — *vacuously*) với mọi $y$ như vậy. Do đó, người ta thấy rằng trong nhiều tình huống $P(1)$ không cần phải được chứng minh bằng một lập luận riêng biệt.

Phần (d), kết hợp với phần (g), đem lại cho chúng ta một phương pháp quy nạp bộ $n$ (*$n$-tuple induction*) đầy sức mạnh để chứng minh các mệnh đề $P(m_1, \dots, m_n)$ về $n$ số nguyên dương $m_1, \dots, m_n$.

Phần (f) còn có ứng dụng xa hơn cho các thuật toán máy tính: Nếu chúng ta có thể ánh xạ mỗi trạng thái $x$ của một phép tính vào một phần tử $f(x)$ thuộc một tập được sắp thứ tự tốt $S$, sao cho mỗi bước của phép tính đều đưa một trạng thái $x$ sang một trạng thái $y$ với $f(y) \prec f(x)$, thì thuật toán bắt buộc phải kết thúc. Nguyên lý này tổng quát hóa lập luận về các giá trị giảm thực sự của $n$, mà nhờ đó chúng ta đã chứng minh được tính kết thúc của Thuật toán 1.1E.]
