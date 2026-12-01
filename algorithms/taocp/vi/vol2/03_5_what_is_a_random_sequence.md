<!-- [Vol. 2 | Book Page 149 | PDF Page 161] -->

## \*3.5. DÃY NGẪU NHIÊN LÀ GÌ?

### A. Những nhận xét mở đầu.

Trong chương này, chúng ta đã thấy cách sinh các dãy

$$\langle U_n \rangle = U_0, \, U_1, \, U_2, \, \dots \tag{1}$$

gồm các số thực trong khoảng $0 \le U_n < 1$, và chúng ta đã gọi chúng là các dãy "ngẫu nhiên" mặc dù về bản chất chúng hoàn toàn tất định. Để biện minh cho thuật ngữ này, chúng ta đã khẳng định rằng các số đó "hành xử như thể chúng thực sự ngẫu nhiên". Một phát biểu như vậy có thể thỏa đáng cho các mục đích thực tế (ở thời điểm hiện tại), nhưng nó lại né tránh một câu hỏi triết học và lý thuyết rất quan trọng: Chính xác thì chúng ta muốn nói gì qua cụm từ "hành vi ngẫu nhiên"? Cần phải có một định nghĩa định lượng. Thật không nên bàn về những khái niệm mà chúng ta không thực sự hiểu rõ, đặc biệt là khi có thể đưa ra nhiều phát biểu bề ngoài có vẻ nghịch lý về các số ngẫu nhiên.

Lý thuyết toán học về xác suất và thống kê đã khéo léo tránh né vấn đề này. Nó kiềm chế không đưa ra các phát biểu tuyệt đối, và thay vào đó diễn đạt mọi thứ thông qua việc gắn bao nhiêu *xác suất* cho các mệnh đề liên quan đến các dãy sự kiện ngẫu nhiên. Các tiên đề của lý thuyết xác suất được thiết lập sao cho có thể dễ dàng tính toán các xác suất trừu tượng, nhưng không nói gì về việc xác suất thực sự có ý nghĩa gì, hay làm thế nào để áp dụng khái niệm này một cách có ý nghĩa vào thế giới thực. Trong cuốn sách *Probability, Statistics, and Truth* (New York: Macmillan, 1957), R. von Mises đã thảo luận chi tiết về tình huống này, và trình bày quan điểm rằng một định nghĩa đúng đắn về xác suất phụ thuộc vào việc đạt được một định nghĩa đúng đắn về một dãy ngẫu nhiên.

Hãy cùng diễn giải lại ở đây một số phát biểu của hai trong số nhiều tác giả đã bình luận về chủ đề này.

> *D. H. Lehmer* (1951): "Một dãy ngẫu nhiên là một khái niệm mơ hồ hàm chứa ý tưởng về một dãy mà trong đó mỗi số hạng là không thể đoán trước đối với người không nắm rõ nội tình và các chữ số của nó vượt qua được một số lượng phép kiểm định nhất định, vốn là truyền thống của các nhà thống kê và phụ thuộc phần nào vào mục đích sử dụng của dãy đó."
>
> *J. N. Franklin* (1962): "Dãy (1) là ngẫu nhiên nếu nó có mọi tính chất được chia sẻ bởi tất cả các dãy vô hạn gồm các mẫu độc lập của các biến ngẫu nhiên tuân theo phân phối đều."

Phát biểu của Franklin về cơ bản tổng quát hóa phát biểu của Lehmer để nói rằng dãy đó phải thỏa mãn *tất cả* các phép kiểm định thống kê. Định nghĩa của ông chưa hoàn toàn chính xác, và chúng ta sẽ thấy ở phần sau rằng một cách diễn giải hợp lý cho phát biểu của ông sẽ dẫn chúng ta đến kết luận rằng chẳng có thứ gì gọi là một dãy ngẫu nhiên cả! Vì vậy, hãy bắt đầu với phát biểu ít khắt khe hơn của Lehmer và thử làm cho *nó* trở nên chính xác. Điều chúng ta thực sự mong muốn là một danh sách tương đối ngắn gồm các tính chất toán học, mà mỗi tính chất trong đó đều được thỏa mãn bởi khái niệm trực giác của chúng ta về một dãy ngẫu nhiên; hơn nữa, danh sách này phải đủ hoàn chỉnh để chúng ta sẵn lòng đồng ý rằng *bất kỳ* dãy nào thỏa mãn các tính chất này đều là "ngẫu nhiên". Trong mục này, chúng ta sẽ xây dựng một định nghĩa có vẻ thỏa đáng về tính ngẫu nhiên theo các tiêu chuẩn đó, mặc dù vẫn còn nhiều câu hỏi thú vị chưa được giải đáp.

<!-- [Vol. 2 | Book Page 150 | PDF Page 162] -->

Cho $u$ và $v$ là các số thực, $0 \le u < v \le 1$. Nếu $U$ là một biến ngẫu nhiên có phân phối đều giữa 0 và 1, thì xác suất để $u \le U < v$ bằng $v - u$. Ví dụ, xác suất để $\frac{1}{5} \le U < \frac{3}{5}$ là $\frac{2}{5}$. Làm thế nào chúng ta có thể chuyển tính chất này của một số đơn lẻ $U$ thành một tính chất của dãy vô hạn $U_0, U_1, U_2, \dots$? Câu trả lời hiển nhiên là đếm xem có bao nhiêu lần $U_n$ nằm giữa $u$ và $v$, và số lần trung bình phải bằng $v - u$. Ý niệm trực giác của chúng ta về xác suất được dựa trên tần suất xuất hiện theo cách như vậy.

Chính xác hơn, gọi $\nu(n)$ là số lượng các giá trị của $j$, $0 \le j < n$, sao cho $u \le U_j < v$; chúng ta muốn tỷ số $\nu(n)/n$ tiến tới giá trị $v - u$ khi $n$ tiến tới vô cùng:

$$\lim_{n \to \infty} \frac{\nu(n)}{n} = v - u. \tag{2}$$

Nếu điều kiện này đúng với mọi cách chọn $u$ và $v$, dãy được gọi là *phân phối đều* (*equidistributed*).

Gọi $S(n)$ là một mệnh đề về số nguyên $n$ và dãy $U_0, U_1, \dots$; chẳng hạn, $S(n)$ có thể là mệnh đề được xét ở trên, "$u \le U_n < v$". Chúng ta có thể tổng quát hóa ý tưởng được sử dụng trong đoạn văn trước để định nghĩa xác suất sao cho $S(n)$ đúng đối với một dãy vô hạn cụ thể.

**Định nghĩa A.** *Gọi $\nu(n)$ là số lượng các giá trị của $j$, $0 \le j < n$, sao cho $S(j)$ là đúng. Ta nói rằng $S(n)$ đúng với xác suất $\lambda$ nếu giới hạn của $\nu(n)/n$ khi $n$ tiến tới vô cùng bằng $\lambda$. Ký hiệu: $\Pr\bigl(S(n)\bigr) = \lambda$ nếu $\lim_{n \to \infty} \nu(n)/n = \lambda$.*

Theo ký hiệu này, dãy $U_0, U_1, \dots$ là phân phối đều khi và chỉ khi $\Pr(u \le U_n < v) = v - u$, với mọi số thực $u, v$ thỏa mãn $0 \le u < v \le 1$.

Một dãy có thể phân phối đều mà không ngẫu nhiên. Ví dụ, nếu $U_0, U_1, \dots$ và $V_0, V_1, \dots$ là các dãy phân phối đều, không khó để chỉ ra rằng dãy

$$W_0, W_1, W_2, W_3, \dots = \tfrac{1}{2}U_0, \, \tfrac{1}{2} + \tfrac{1}{2}V_0, \, \tfrac{1}{2}U_1, \, \tfrac{1}{2} + \tfrac{1}{2}V_1, \, \dots \tag{3}$$

cũng phân phối đều, vì dãy con $\frac{1}{2}U_0, \frac{1}{2}U_1, \dots$ phân phối đều giữa 0 và $\frac{1}{2}$, trong khi các số hạng xen kẽ $\frac{1}{2} + \frac{1}{2}V_0, \frac{1}{2} + \frac{1}{2}V_1, \dots,$ phân phối đều giữa $\frac{1}{2}$ và 1. Nhưng trong dãy các số $W$, một giá trị nhỏ hơn $\frac{1}{2}$ luôn được theo sau bởi một giá trị lớn hơn hoặc bằng $\frac{1}{2}$, và ngược lại; do đó dãy này không ngẫu nhiên theo bất kỳ định nghĩa hợp lý nào. Cần có một tính chất mạnh hơn tính phân phối đều.

Một sự tổng quát hóa tự nhiên của tính chất phân phối đều, giúp loại bỏ sự phản bác nêu trong đoạn văn trước, là xét các cặp số kề nhau của dãy. Chúng ta có thể yêu cầu dãy thỏa mãn điều kiện

$$\Pr(u_1 \le U_n < v_1 \;\text{ và }\; u_2 \le U_{n+1} < v_2) = (v_1 - u_1)(v_2 - u_2) \tag{4}$$

với bốn số bất kỳ $u_1, v_1, u_2, v_2$ thỏa mãn $0 \le u_1 < v_1 \le 1$, $0 \le u_2 < v_2 \le 1$. Và tổng quát, với mọi số nguyên dương $k$, chúng ta có thể yêu cầu dãy của mình phải là *$k$-phân phối* (*$k$-distributed*) theo nghĩa sau đây:

<!-- [Vol. 2 | Book Page 151 | PDF Page 163] -->

**Định nghĩa B.** *Dãy (1) được gọi là $k$-phân phối nếu*

$$\Pr(u_1 \le U_n < v_1, \, \dots, \, u_k \le U_{n+k-1} < v_k) = (v_1 - u_1)\dots(v_k - u_k) \tag{5}$$

*với mọi cách chọn các số thực $u_j, v_j$, thỏa mãn $0 \le u_j < v_j \le 1$ với $1 \le j \le k$.*

Một dãy phân phối đều là một dãy 1-phân phối. Lưu ý rằng nếu $k > 1$, một dãy $k$-phân phối luôn là $(k - 1)$-phân phối, vì ta có thể đặt $u_k = 0$ và $v_k = 1$ trong công thức (5). Do đó, nói riêng, bất kỳ dãy nào được biết là 4-phân phối thì cũng phải là 3-phân phối, 2-phân phối, và phân phối đều. Chúng ta có thể khảo sát giá trị $k$ lớn nhất mà một dãy cho trước là $k$-phân phối; và điều này dẫn chúng ta đến việc thiết lập một tính chất mạnh hơn:

**Định nghĩa C.** *Một dãy được gọi là $\infty$-phân phối nếu nó là $k$-phân phối với mọi số nguyên dương $k$.*

Cho đến nay chúng ta đã xét các "dãy $[0\,..\,1)$", tức là các dãy số thực nằm giữa không và một. Những ý tưởng tương tự cũng áp dụng cho các dãy nhận giá trị nguyên; ta hãy nói rằng dãy $\langle X_n \rangle = X_0, X_1, X_2, \dots$ là một *dãy cơ số $b$* (*$b$-ary sequence*) nếu mỗi $X_n$ là một trong các số nguyên $0, 1, \dots, b - 1$. Như vậy, một dãy cơ số 2 (nhị phân) là một dãy gồm các số không và một.

Chúng ta cũng định nghĩa một *số cơ số $b$ gồm $k$ chữ số* là một xâu gồm $k$ số nguyên $x_1 x_2 \dots x_k$, trong đó $0 \le x_j < b$ với $1 \le j \le k$.

**Định nghĩa D.** *Một dãy cơ số $b$ được gọi là $k$-phân phối nếu*

$$\Pr(X_n X_{n+1} \dots X_{n+k-1} = x_1 x_2 \dots x_k) = 1/b^k \tag{6}$$

*với mọi số cơ số $b$ dạng $x_1 x_2 \dots x_k$.*

Từ định nghĩa này, rõ ràng là nếu $U_0, U_1, \dots$ là một dãy $[0\,..\,1)$ $k$-phân phối, thì dãy $\lfloor bU_0 \rfloor, \lfloor bU_1 \rfloor, \dots$ là một dãy cơ số $b$ $k$-phân phối. (Nếu ta đặt $u_j = x_j/b$, $v_j = (x_j + 1)/b$, $X_n = \lfloor bU_n \rfloor$, thì phương trình (5) trở thành phương trình (6).) Hơn nữa, mọi dãy cơ số $b$ $k$-phân phối cũng là $(k - 1)$-phân phối, nếu $k > 1$: Ta cộng các xác suất cho các số cơ số $b$ là $x_1 \dots x_{k-1} 0$, $x_1 \dots x_{k-1} 1$, $\dots$, $x_1 \dots x_{k-1}(b - 1)$ lại với nhau để thu được

$$\Pr(X_n \dots X_{n+k-2} = x_1 \dots x_{k-1}) = 1/b^{k-1}.$$

(Xác suất cho các sự kiện rời nhau có tính cộng tính; xem bài tập 5.) Do đó, thật tự nhiên khi nói về một dãy cơ số $b$ $\infty$-phân phối, giống như trong Định nghĩa C ở trên.

Biểu diễn của một số thực dương trong hệ đếm cơ số $b$ có thể được xem như một dãy cơ số $b$; ví dụ, số $\pi$ tương ứng với dãy cơ số 10 là $3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, \dots\,$. Người ta đã phỏng đoán rằng dãy này là $\infty$-phân phối, nhưng vẫn chưa ai có thể chứng minh được rằng nó thậm chí là 1-phân phối.

Hãy phân tích các khái niệm này kỹ hơn một chút trong trường hợp $k$ bằng một triệu. Một dãy nhị phân là 1000000-phân phối sẽ có những mạch gồm một triệu số không liên tiếp! Tương tự, một dãy $[0\,..\,1)$ là 1000000-phân phối sẽ có những mạch gồm một triệu giá trị liên tiếp mà mỗi giá trị trong đó đều nhỏ hơn $\frac{1}{2}$.

<!-- [Vol. 2 | Book Page 152 | PDF Page 164] -->

Đúng là điều này sẽ chỉ xảy ra với tỷ lệ trung bình là $(\frac{1}{2})^{1000000}$ thời gian, nhưng thực tế là nó *có* xảy ra. Thật vậy, hiện tượng này sẽ xuất hiện trong bất kỳ dãy thực sự ngẫu nhiên nào, theo khái niệm trực giác của chúng ta về "thực sự ngẫu nhiên". Người ta có thể dễ dàng hình dung rằng một tình huống như vậy sẽ gây ra hậu quả nghiêm trọng nếu tập hợp gồm một triệu số "thực sự ngẫu nhiên" này đang được sử dụng trong một thí nghiệm mô phỏng trên máy tính; sẽ có lý do chính đáng để phàn nàn về bộ sinh số ngẫu nhiên đó. Tuy nhiên, nếu chúng ta có một dãy số không bao giờ có các mạch gồm một triệu số $U$ liên tiếp nhỏ hơn $\frac{1}{2}$, thì dãy đó không ngẫu nhiên, và nó sẽ không phải là một nguồn số thích hợp cho các ứng dụng khả dĩ khác vốn sử dụng các khối $U$ cực kỳ dài làm đầu vào. Tóm lại, *một dãy thực sự ngẫu nhiên sẽ bộc lộ tính phi ngẫu nhiên cục bộ*. Tính phi ngẫu nhiên cục bộ là cần thiết trong một số ứng dụng, nhưng lại là thảm họa trong những ứng dụng khác. Chúng ta buộc phải kết luận rằng không có dãy số "ngẫu nhiên" nào có thể thích hợp cho mọi ứng dụng.

Theo một mạch tương tự, người ta có thể lập luận rằng không thể đánh giá liệu một dãy *hữu hạn* có ngẫu nhiên hay không; bất kỳ dãy cụ thể nào cũng có khả năng xảy ra ngang bằng với bất kỳ dãy nào khác. Những thực tế này chắc chắn là những trở ngại nếu chúng ta muốn có một định nghĩa hữu ích về tính ngẫu nhiên, nhưng chúng không thực sự là lý do để hoang mang. Vẫn có thể đưa ra một định nghĩa cho tính ngẫu nhiên của các dãy vô hạn các số thực theo cách sao cho lý thuyết tương ứng (khi được nhìn nhận đúng đắn) sẽ mang lại cho chúng ta sự thấu hiểu sâu sắc về các dãy hữu hạn thông thường gồm các số hữu tỷ vốn thực sự được sinh ra trên máy tính. Hơn nữa, chúng ta sẽ thấy ở phần sau của mục này rằng có một vài định nghĩa hợp lý về tính ngẫu nhiên cho các dãy hữu hạn.

### B. Các dãy $\infty$-phân phối.

Bây giờ chúng ta hãy thực hiện một nghiên cứu ngắn gọn về lý thuyết các dãy $\infty$-phân phối. Để mô tả lý thuyết này một cách thỏa đáng, chúng ta sẽ cần sử dụng một chút toán học cao cấp, vì vậy trong phần còn lại của tiểu mục này, chúng ta giả sử rằng độc giả đã biết những kiến thức thường được dạy trong một giáo trình "giải tích nâng cao".

Trước hết, việc tổng quát hóa Định nghĩa A là khá thuận tiện, vì giới hạn xuất hiện ở đó không tồn tại đối với mọi dãy. Chúng ta định nghĩa

$$\overline{\Pr}\bigl(S(n)\bigr) = \limsup_{n \to \infty} \frac{\nu(n)}{n}, \qquad \underline{\Pr}\bigl(S(n)\bigr) = \liminf_{n \to \infty} \frac{\nu(n)}{n}. \tag{7}$$

Khi đó $\Pr\bigl(S(n)\bigr)$, nếu tồn tại, là giá trị chung của $\underline{\Pr}\bigl(S(n)\bigr)$ và $\overline{\Pr}\bigl(S(n)\bigr)$.

Chúng ta đã thấy rằng một dãy $[0\,..\,1)$ $k$-phân phối dẫn đến một dãy cơ số $b$ $k$-phân phối, nếu $U$ được thay bằng $\lfloor bU \rfloor$. Định lý đầu tiên của chúng ta chỉ ra rằng một kết quả đảo lại cũng đúng.

**Định lý A.** *Cho $\langle U_n \rangle = U_0, U_1, U_2, \dots$ là một dãy $[0\,..\,1)$. Nếu dãy*

$$\langle \lfloor b_j U_n \rfloor \rangle = \lfloor b_j U_0 \rfloor, \, \lfloor b_j U_1 \rfloor, \, \lfloor b_j U_2 \rfloor, \, \dots$$

*là một dãy cơ số $b_j$ $k$-phân phối với mọi $b_j$ trong một dãy vô hạn các số nguyên $1 < b_1 < b_2 < b_3 < \cdots$, thì dãy ban đầu $\langle U_n \rangle$ là $k$-phân phối.*

Để lấy ví dụ cho định lý này, giả sử rằng $b_j = 2^j$. Dãy $\lfloor 2^j U_0 \rfloor, \lfloor 2^j U_1 \rfloor, \dots$ về bản chất là dãy gồm $j$ bit đầu tiên trong các biểu diễn nhị phân

<!-- [Vol. 2 | Book Page 153 | PDF Page 165] -->

của $U_0, U_1, \dots\,$. Nếu tất cả các dãy số nguyên này đều là $k$-phân phối, theo nghĩa của Định nghĩa D, thì dãy nhận giá trị thực $U_0, U_1, \dots$ cũng phải là $k$-phân phối theo nghĩa của Định nghĩa B.

*Chứng minh Định lý A.* Nếu dãy $\lfloor bU_0 \rfloor, \lfloor bU_1 \rfloor, \dots$ là $k$-phân phối, thì theo tính cộng của xác suất, suy ra rằng công thức (5) đúng bất cứ khi nào mỗi $u_j$ và $v_j$ là một số hữu tỷ có mẫu số là $b$. Bây giờ, cho $u_j, v_j$ là các số thực bất kỳ, và gọi $u'_j, v'_j$ là các số hữu tỷ có mẫu số $b$ sao cho

$$u'_j \le u_j < u'_j + 1/b, \qquad v'_j \le v_j < v'_j + 1/b.$$

Gọi $S(n)$ là mệnh đề $u_1 \le U_n < v_1, \, \dots, \, u_k \le U_{n+k-1} < v_k$. Ta có

$$\begin{aligned}
\overline{\Pr}\bigl(S(n)\bigr) &\le \Pr\biggl(u'_1 \le U_n < v'_1 + \frac{1}{b}, \; \dots, \; u'_k \le U_{n+k-1} < v'_k + \frac{1}{b}\biggr) \\
&= \biggl(v'_1 - u'_1 + \frac{1}{b}\biggr) \dots \biggl(v'_k - u'_k + \frac{1}{b}\biggr); \\
\underline{\Pr}\bigl(S(n)\bigr) &\ge \Pr\biggl(u'_1 + \frac{1}{b} \le U_n < v'_1, \; \dots, \; u'_k + \frac{1}{b} \le U_{n+k-1} < v'_k\biggr) \\
&= \biggl(v'_1 - u'_1 - \frac{1}{b}\biggr) \dots \biggl(v'_k - u'_k - \frac{1}{b}\biggr).
\end{aligned}$$

Bây giờ $\bigl|(v'_j - u'_j \pm 1/b) - (v_j - u_j)\bigr| \le 2/b$. Vì các bất đẳng thức của chúng ta đúng với mọi $b = b_j$, và vì $b_j \to \infty$ khi $j \to \infty$, ta có

$$(v_1 - u_1)\dots(v_k - u_k) \le \underline{\Pr}\bigl(S(n)\bigr) \le \overline{\Pr}\bigl(S(n)\bigr) \le (v_1 - u_1)\dots(v_k - u_k). \quad \blacksquare$$

Định lý tiếp theo là công cụ chính của chúng ta để chứng minh các kết quả về các dãy $k$-phân phối.

**Định lý B.** *Giả sử rằng $\langle U_n \rangle$ là một dãy $[0\,..\,1)$ $k$-phân phối, và cho $f(x_1, x_2, \dots, x_k)$ là một hàm khả tích Riemann của $k$ biến; khi đó*

$$\lim_{n \to \infty} \frac{1}{n} \sum_{0 \le j < n} f(U_j, U_{j+1}, \dots, U_{j+k-1}) = \int_0^1 \cdots \int_0^1 f(x_1, x_2, \dots, x_k)\,dx_1 \dots dx_k. \tag{8}$$

*Chứng minh.* Định nghĩa của một dãy $k$-phân phối phát biểu rằng kết quả này đúng trong trường hợp đặc biệt khi

$$f(x_1, \dots, x_k) = [u_1 \le x_1 < v_1, \; \dots, \; u_k \le x_k < v_k] \tag{9}$$

với các hằng số $u_1, v_1, \dots, u_k, v_k$ nào đó. Do đó phương trình (8) đúng bất cứ khi nào $f = a_1 f_1 + a_2 f_2 + \cdots + a_m f_m$ và khi mỗi $f_j$ là một hàm thuộc dạng (9); nói cách khác, phương trình (8) đúng bất cứ khi nào $f$ là một "hàm bậc thang" thu được bằng cách phân hoạch khối lập phương đơn vị $k$ chiều thành các ô con có các mặt song song với các trục tọa độ, và gán một giá trị không đổi cho $f$ trên mỗi ô con.

Bây giờ giả sử $f$ là một hàm khả tích Riemann bất kỳ. Nếu $\epsilon$ là một số dương bất kỳ, ta biết (theo định nghĩa của tính khả tích Riemann) rằng tồn tại các hàm bậc thang $\underline{f}$ và $\overline{f}$ sao cho $\underline{f}(x_1, \dots, x_k) \le f(x_1, \dots, x_k) \le \overline{f}(x_1, \dots, x_k)$, và sao

<!-- [Vol. 2 | Book Page 154 | PDF Page 166] -->

cho hiệu giữa các tích phân của $\underline{f}$ và $\overline{f}$ nhỏ hơn $\epsilon$. Vì phương trình (8) đúng với $\underline{f}$ và $\overline{f}$, và vì

$$\begin{aligned}
\frac{1}{n} \sum_{0 \le j < n} \underline{f}(U_j, \dots, U_{j+k-1}) &\le \frac{1}{n} \sum_{0 \le j < n} f(U_j, \dots, U_{j+k-1}) \\
&\le \frac{1}{n} \sum_{0 \le j < n} \overline{f}(U_j, \dots, U_{j+k-1}),
\end{aligned}$$

ta kết luận rằng phương trình (8) cũng đúng với $f$. $\blacksquare$

Định lý B có thể được áp dụng, chẳng hạn, cho *phép kiểm định hoán vị* của Mục 3.3.2. Cho $(p_1, p_2, \dots, p_k)$ là một hoán vị bất kỳ của các số $\{1, 2, \dots, k\}$; ta muốn chứng minh rằng

$$\Pr(U_{n+p_1-1} < U_{n+p_2-1} < \cdots < U_{n+p_k-1}) = 1/k!. \tag{10}$$

Để chứng minh điều này, giả sử rằng dãy $\langle U_n \rangle$ là $k$-phân phối, và đặt

$$f(x_1, \dots, x_k) = [x_{p_1} < x_{p_2} < \cdots < x_{p_k}].$$

Ta có

$$\begin{aligned}
\Pr(U_{n+p_1-1} < U_{n+p_2-1} < \cdots < U_{n+p_k-1}) \\
&= \int_0^1 \cdots \int_0^1 f(x_1, \dots, x_k)\,dx_1 \dots dx_k \\
&= \int_0^1 dx_{p_k} \int_0^{x_{p_k}} \cdots \int_0^{x_{p_3}} dx_{p_2} \int_0^{x_{p_2}} dx_{p_1} = \frac{1}{k!}.
\end{aligned}$$

**Hệ quả P.** *Nếu một dãy $[0\,..\,1)$ là $k$-phân phối, nó thỏa mãn phép kiểm định hoán vị bậc $k$, theo nghĩa của phương trình (10).* $\blacksquare$

Chúng ta cũng có thể chỉ ra rằng *phép kiểm định tương quan nối tiếp* được thỏa mãn:

**Hệ quả S.** *Nếu một dãy $[0\,..\,1)$ là $(k + 1)$-phân phối, hệ số tương quan nối tiếp giữa $U_n$ và $U_{n+k}$ tiến tới không:*

$$\lim_{n \to \infty} \frac{\frac{1}{n} \sum U_j U_{j+k} - \bigl(\frac{1}{n} \sum U_j\bigr)\bigl(\frac{1}{n} \sum U_{j+k}\bigr)}{\sqrt{\Bigl(\frac{1}{n} \sum U_j^2 - \bigl(\frac{1}{n} \sum U_j\bigr)^2\Bigr)\Bigl(\frac{1}{n} \sum U_{j+k}^2 - \bigl(\frac{1}{n} \sum U_{j+k}\bigr)^2\Bigr)}} = 0.$$

*(Tất cả các tổng ở đây đều lấy theo $0 \le j < n$.)*

*Chứng minh.* Theo Định lý B, các đại lượng

$$\frac{1}{n} \sum U_j U_{j+k}, \qquad \frac{1}{n} \sum U_j^2, \qquad \frac{1}{n} \sum U_{j+k}^2, \qquad \frac{1}{n} \sum U_j, \qquad \frac{1}{n} \sum U_{j+k}$$

tiến tới các giới hạn tương ứng là $\frac{1}{4}, \frac{1}{3}, \frac{1}{3}, \frac{1}{2}, \frac{1}{2}$ khi $n \to \infty$. $\blacksquare$


<!-- [Vol. 2 | Book Page 155 | PDF Page 167] -->

Bây giờ chúng ta hãy xét một số tính chất phân phối tổng quát hơn một chút của các dãy. Chúng ta đã định nghĩa khái niệm $k$-phân phối bằng cách xét tất cả các bộ $k$ phần tử kề nhau; ví dụ, một dãy là 2-phân phối khi và chỉ khi các điểm

$$(U_0, U_1), \, (U_1, U_2), \, (U_2, U_3), \, (U_3, U_4), \, (U_4, U_5), \, \dots$$

được phân phối đều trong hình vuông đơn vị. Tuy nhiên, hoàn toàn có khả năng điều này xảy ra trong khi các cặp điểm xen kẽ $(U_1, U_2), (U_3, U_4), (U_5, U_6), \dots$ lại *không* phân phối đều; nếu mật độ của các điểm $(U_{2n-1}, U_{2n})$ bị thiếu hụt ở một vùng nào đó, các điểm kia $(U_{2n}, U_{2n+1})$ có thể bù đắp lại. Chẳng hạn, dãy nhị phân tuần hoàn

$$\langle X_n \rangle = 0, 0, 0, 1, \; 0, 0, 0, 1, \; 1, 1, 0, 1, \; 1, 1, 0, 1, \; 0, 0, 0, 1, \; \dots, \tag{11}$$

với chu kỳ có độ dài 16, dễ thấy là 3-phân phối; thế nhưng dãy gồm các phần tử ở vị trí chẵn $\langle X_{2n} \rangle = 0, 0, 0, 0, 1, 0, 1, 0, \dots$ có số lượng số không nhiều gấp ba lần số một, trong khi dãy con gồm các phần tử ở vị trí lẻ $\langle X_{2n+1} \rangle = 0, 1, 0, 1, 1, 1, 1, 1, \dots$ lại có số lượng số một nhiều gấp ba lần số không.

Giả sử dãy $\langle U_n \rangle$ là $\infty$-phân phối. Ví dụ (11) cho thấy rằng dãy con gồm các số hạng xen kẽ $\langle U_{2n} \rangle = U_0, U_2, U_4, U_6, \dots$ không hiển nhiên được đảm bảo là $\infty$-phân phối hay thậm chí là 1-phân phối. Nhưng chúng ta sẽ thấy rằng $\langle U_{2n} \rangle$, trên thực tế, là $\infty$-phân phối, và còn nhiều điều hơn thế nữa cũng đúng.

**Định nghĩa E.** *Một dãy $[0\,..\,1)$ $\langle U_n \rangle$ được gọi là $(m, k)$-phân phối nếu*

$$\begin{aligned}
\Pr(u_1 \le U_{mn+j} < v_1, \; u_2 \le U_{mn+j+1} < v_2, \; \dots, \; u_k \le U_{mn+j+k-1} < v_k) \\
= (v_1 - u_1)\dots(v_k - u_k)
\end{aligned}$$

*với mọi cách chọn các số thực $u_r, v_r$ thỏa mãn $0 \le u_r < v_r \le 1$ với $1 \le r \le k$, và với mọi số nguyên $j$ thỏa mãn $0 \le j < m$.*

Như vậy, một dãy $k$-phân phối là trường hợp đặc biệt $m = 1$ trong Định nghĩa E; trường hợp $m = 2$ có nghĩa là các bộ $k$ phần tử bắt đầu ở các vị trí chẵn phải có cùng mật độ như các bộ $k$ phần tử bắt đầu ở các vị trí lẻ, v.v.

Các tính chất sau đây của Định nghĩa E là hiển nhiên:

$$\text{\it Một dãy $(m, k)$-phân phối thì cũng là $(m, \kappa)$-phân phối với $1 \le \kappa \le k$.} \tag{12}$$

$$\text{\it Một dãy $(m, k)$-phân phối thì cũng là $(d, k)$-phân phối với mọi ước số $d$ của $m$.} \tag{13}$$

(Xem bài tập 8.) Chúng ta cũng có thể định nghĩa khái niệm về một dãy cơ số $b$ $(m, k)$-phân phối, như trong Định nghĩa D; và phép chứng minh của Định lý A vẫn còn hiệu lực đối với các dãy $(m, k)$-phân phối.

Định lý tiếp theo, xét theo nhiều khía cạnh là khá đáng ngạc nhiên, cho thấy rằng tính chất $\infty$-phân phối thực sự rất mạnh, mạnh hơn nhiều so với những gì chúng ta hình dung khi mới xét định nghĩa của khái niệm này.

**Định lý C** (Ivan Niven và H. S. Zuckerman). *Một dãy $\infty$-phân phối là $(m, k)$-phân phối với mọi số nguyên dương $m$ và $k$.*

<!-- [Vol. 2 | Book Page 156 | PDF Page 168] -->

*Chứng minh.* Chỉ cần chứng minh định lý cho các dãy cơ số $b$ là đủ, bằng cách sử dụng sự tổng quát hóa của Định lý A vừa được đề cập. Hơn nữa, ta có thể giả sử rằng $m = k$, bởi vì (12) và (13) cho ta biết rằng dãy sẽ là $(m, k)$-phân phối nếu nó là $(mk, mk)$-phân phối.

Vì vậy, chúng ta sẽ chứng minh rằng *mọi dãy cơ số $b$ $\infty$-phân phối $X_0, X_1, \dots$ đều là $(m, m)$-phân phối với mọi số nguyên dương $m$*. Phép chứng minh của chúng ta là một phiên bản đơn giản hóa của chứng minh gốc được Niven và Zuckerman đưa ra trong *Pacific J. Math.* **1** (1951), 103–109.

Ý tưởng then chốt mà chúng ta sẽ sử dụng là một kỹ thuật quan trọng áp dụng được cho nhiều tình huống trong toán học: "Nếu tổng của $m$ đại lượng và tổng bình phương của chúng đều nhất quán với giả thuyết rằng $m$ đại lượng đó bằng nhau, thì giả thuyết đó là đúng." Ở dạng mạnh, nguyên lý này có thể được phát biểu như sau:

**Bổ đề E.** *Cho $m$ dãy số $\langle y_{jn} \rangle = y_{j0}, y_{j1}, \dots$ với $1 \le j \le m$, giả sử rằng*

$$\begin{aligned}
\lim_{n \to \infty} (y_{1n} + y_{2n} + \cdots + y_{mn}) &= m\alpha, \\
\limsup_{n \to \infty} (y_{1n}^2 + y_{2n}^2 + \cdots + y_{mn}^2) &\le m\alpha^2.
\end{aligned} \tag{14}$$

*Khi đó với mỗi $j$, $\lim_{n \to \infty} y_{jn}$ tồn tại và bằng $\alpha$.*

Một phép chứng minh cực kỳ đơn giản cho bổ đề này được đưa ra trong bài tập 9. $\blacksquare$

Quay trở lại phép chứng minh Định lý C của chúng ta, gọi $x = x_1 x_2 \dots x_m$ là một số cơ số $b$, và nói rằng $x$ *xuất hiện* tại vị trí $p$ nếu $X_{p-m+1} X_{p-m+2} \dots X_p = x$. Gọi $\nu_j(n)$ là số lần xuất hiện của $x$ tại vị trí $p$ khi $p < n$ và $p \bmod m = j$. Đặt $y_{jn} = \nu_j(n)/n$; ta muốn chứng minh rằng

$$\lim_{n \to \infty} y_{jn} = \frac{1}{mb^m}. \tag{15}$$

Trước hết ta biết rằng

$$\lim_{n \to \infty} \bigl(y_{0n} + y_{1n} + \cdots + y_{(m-1)n}\bigr) = \frac{1}{b^m}, \tag{16}$$

vì dãy đã cho là $m$-phân phối. Theo Bổ đề E và phương trình (16), định lý sẽ được chứng minh nếu ta có thể chỉ ra rằng

$$\limsup_{n \to \infty} \bigl(y_{0n}^2 + y_{1n}^2 + \cdots + y_{(m-1)n}^2\bigr) \le \frac{1}{mb^{2m}}. \tag{17}$$

Bất đẳng thức này hiện chưa hiển nhiên; cần phải thực hiện một số bước biến đổi khá tinh tế trước khi chúng ta có thể chứng minh nó. Gọi $q$ là một bội số của $m$, và xét

$$C(n) = \sum_{0 \le j < m} \binom{\nu_j(n) - \nu_j(n - q)}{2}. \tag{18}$$

Đây là số lượng các cặp lần xuất hiện của $x$ tại các vị trí $p_1$ và $p_2$ sao cho $n - q \le p_1 < p_2 < n$ và $p_2 - p_1$ là một bội số của $m$. Bây giờ hãy xét tổng

$$S_N = \sum_{n=1}^{N+q} C(n). \tag{19}$$

<!-- [Vol. 2 | Book Page 157 | PDF Page 169] -->

Mỗi cặp lần xuất hiện của $x$ tại các vị trí $p_1$ và $p_2$ với $p_1 < p_2 < p_1 + q$, trong đó $p_2 - p_1$ là một bội số của $m$ và $p_1 \le N$, được đếm đúng $p_1 + q - p_2$ lần trong tổng $S_N$ (cụ thể là khi $p_2 < n \le p_1 + q$); và các cặp lần xuất hiện như vậy với $N < p_1 < p_2 < N + q$ được đếm đúng $N + q - p_2$ lần.

Gọi $d_t(n)$ là số lượng các cặp lần xuất hiện của $x$ tại các vị trí $p_1$ và $p_2$ với $p_1 + t = p_2 < n$. Phân tích ở trên cho thấy rằng

$$\sum_{0 < t < q/m} (q - mt) d_{mt}(N + q) \ge S_N \ge \sum_{0 < t < q/m} (q - mt) d_{mt}(N). \tag{20}$$

Vì dãy ban đầu là $q$-phân phối,

$$\lim_{N \to \infty} \frac{1}{N} d_{mt}(N) = \frac{1}{b^{2m}} \tag{21}$$

với mọi $t$, $0 < t < q/m$, và do đó theo (20) ta có

$$\lim_{N \to \infty} \frac{S_N}{N} = \sum_{0 < t < q/m} \frac{q - mt}{b^{2m}} = \frac{q(q - m)}{2mb^{2m}}. \tag{22}$$

Sự kiện này sẽ chứng minh định lý, sau một vài biến đổi đại số.

Theo định nghĩa,

$$2S_N = \sum_{n=1}^{N+q} \sum_{0 \le j < m} \Bigl(\bigl(\nu_j(n) - \nu_j(n - q)\bigr)^2 - \bigl(\nu_j(n) - \nu_j(n - q)\bigr)\Bigr),$$

và ta có thể loại bỏ các số hạng không bình phương bằng cách áp dụng (16) để nhận được

$$\lim_{N \to \infty} \frac{T_N}{N} = \frac{q(q - m)}{mb^{2m}} + \frac{q}{b^m}, \tag{23}$$

trong đó

$$T_N = \sum_{n=1}^{N+q} \sum_{0 \le j < m} \bigl(\nu_j(n) - \nu_j(n - q)\bigr)^2.$$

Sử dụng bất đẳng thức

$$\frac{1}{r} \biggl(\sum_{j=1}^r a_j\biggr)^2 \le \sum_{j=1}^r a_j^2$$

(xem bài tập 1.2.3–30), ta tìm được rằng

$$\limsup_{N \to \infty} \sum_{0 \le j < m} \frac{1}{N(N + q)} \biggl(\sum_{n=1}^{N+q} \bigl(\nu_j(n) - \nu_j(n - q)\bigr)\biggr)^2 \le \frac{q(q - m)}{mb^{2m}} + \frac{q}{b^m}. \tag{24}$$

Ta cũng có

$$q\,\nu_j(N) \le \sum_{N < n \le N+q} \nu_j(n) = \sum_{n=1}^{N+q} \bigl(\nu_j(n) - \nu_j(n - q)\bigr) \le q\,\nu_j(N + q),$$

<!-- [Vol. 2 | Book Page 158 | PDF Page 170] -->

và thay điều này vào (24) sẽ cho

$$\limsup_{N \to \infty} \sum_{0 \le j < m} \biggl(\frac{\nu_j(N)}{N}\biggr)^2 \le \frac{q - m}{qmb^{2m}} + \frac{1}{qb^m}. \tag{25}$$

Công thức này đã được thiết lập bất cứ khi nào $q$ là một bội số của $m$; và nếu ta cho $q \to \infty$ ta sẽ thu được (17), hoàn tất phép chứng minh.

Để xem một phép chứng minh có thể đơn giản hơn, hãy tham khảo J. W. S. Cassels, *Pacific J. Math.* **2** (1952), 555–557. $\blacksquare$

Các bài tập 29 và 30 minh họa tính không tầm thường của định lý này, đồng thời chúng cũng chứng tỏ thực tế rằng một dãy $q$-phân phối sẽ có các xác suất lệch khỏi các xác suất $(m, m)$-phân phối thực sự nhiều nhất về cơ bản là $1/\sqrt{q}$. (Xem (25).) Toàn bộ giả thiết về tính $\infty$-phân phối là cần thiết cho việc chứng minh định lý.

Như một hệ quả của Định lý C, chúng ta có thể chứng minh rằng một dãy $\infty$-phân phối vượt qua được phép kiểm định nối tiếp, phép kiểm định cực đại của $t$ phần tử, phép kiểm định va chạm, phép kiểm định khoảng cách ngày sinh, và các phép kiểm định trên các dãy con được đề cập trong Mục 3.3.2. Không khó để chỉ ra rằng phép kiểm định khoảng trống, phép kiểm định bài tố (poker), và phép kiểm định mạch (run test) cũng được thỏa mãn (xem các bài tập từ 12 đến 14). Phép kiểm định người sưu tầm phiếu thưởng khó xử lý hơn đáng kể, nhưng nó cũng được vượt qua (xem các bài tập 15 và 16).

Sự tồn tại của các dãy $\infty$-phân phối thuộc một dạng khá đơn giản được đảm bảo bởi định lý tiếp theo.

**Định lý F** (J. N. Franklin). *Dãy $[0\,..\,1)$ $U_0, U_1, U_2, \dots$ với*

$$U_n = \theta^n \bmod 1 \tag{26}$$

*là $\infty$-phân phối với hầu hết mọi số thực $\theta > 1$. Nghĩa là, tập hợp*

$$\{\theta \mid \theta > 1 \text{ và (26) không phải là $\infty$-phân phối}\}$$

*có độ đo không.*

Các phép chứng minh của định lý này và một số mở rộng được đưa ra trong *Math. Comp.* **17** (1963), 28–59. $\blacksquare$

Franklin đã chỉ ra rằng $\theta$ phải là một số siêu việt để (26) là $\infty$-phân phối. Vào đầu những năm 1960, các lũy thừa $\langle \pi^n \bmod 1 \rangle$ đã được tính toán công phu cho $n \le 10000$ bằng số học đa chính xác; và 35 bit có trọng số cao nhất của mỗi số này, được lưu trữ trên một tệp đĩa, đã được sử dụng thành công như một nguồn cung cấp các biến ngẫu nhiên phân phối đều. Theo Định lý F, xác suất để các lũy thừa $\langle \pi^n \bmod 1 \rangle$ là $\infty$-phân phối bằng 1; tuy nhiên có vô số không đếm được các số thực, nên định lý không cho chúng ta thông tin gì về việc liệu dãy ứng với số $\pi$ có thực sự là $\infty$-phân phối hay không. Có thể đặt cược khá an toàn rằng không ai trong thời đại của chúng ta sẽ từng *chứng minh* được rằng dãy cụ thể này *không phải* là $\infty$-phân phối; nhưng biết đâu nó lại không phải. Vì những cân nhắc này, người ta có quyền tự hỏi một cách chính đáng liệu có bất kỳ dãy *tường minh* nào là $\infty$-phân phối hay không: *Có tồn tại một thuật toán để tính các số thực $U_n$ với mọi $n \ge 0$, sao cho*

<!-- [Vol. 2 | Book Page 159 | PDF Page 171] -->

*dãy $\langle U_n \rangle$ là $\infty$-phân phối hay không?* Câu trả lời là có, như đã được D. E. Knuth chỉ ra, chẳng hạn, trong *BIT* **5** (1965), 246–250. Dãy được xây dựng ở đó bao gồm hoàn toàn các số hữu tỷ; thực tế, mỗi số $U_n$ có một biểu diễn hữu hạn trong hệ đếm nhị phân. Một cách xây dựng khác cho một dãy $\infty$-phân phối tường minh, phức tạp hơn một chút so với dãy vừa trích dẫn, được suy ra từ Định lý W dưới đây. Xem thêm N. M. Korobov, *Izv. Akad. Nauk SSSR* **20** (1956), 649–660.

### C. Phải chăng $\infty$-phân phối = ngẫu nhiên?

Trước tất cả những kết quả lý thuyết về các dãy $\infty$-phân phối, chúng ta có thể chắc chắn về một điều: Khái niệm về một dãy $\infty$-phân phối là một khái niệm quan trọng trong toán học. Cũng có rất nhiều bằng chứng cho thấy phát biểu sau đây có thể là một cách diễn đạt hợp lệ cho ý niệm trực giác về tính ngẫu nhiên:

**Định nghĩa R1.** *Một dãy $[0\,..\,1)$ được định nghĩa là "ngẫu nhiên" nếu nó là một dãy $\infty$-phân phối.*

Chúng ta đã thấy rằng các dãy đáp ứng định nghĩa này sẽ thỏa mãn tất cả các phép kiểm định thống kê của Mục 3.3.2 và nhiều phép kiểm định khác nữa.

Hãy thử phê phán định nghĩa này một cách khách quan. Trước hết, có phải mọi dãy "thực sự ngẫu nhiên" đều là $\infty$-phân phối hay không? Có vô số không đếm được các dãy $U_0, U_1, \dots$ gồm các số thực giữa không và một. Nếu một bộ sinh số thực sự ngẫu nhiên được lấy mẫu để cho ra các giá trị $U_0, U_1, \dots,$ thì bất kỳ dãy nào trong số các dãy khả dĩ đều có thể được coi là có khả năng xảy ra như nhau, và một số dãy (thực ra là vô số không đếm được trong số chúng) thậm chí còn không phân phối đều. Mặt khác, việc sử dụng bất kỳ định nghĩa hợp lý nào về xác suất trên không gian của tất cả các dãy khả dĩ này đều dẫn chúng ta đến kết luận rằng một dãy ngẫu nhiên là $\infty$-phân phối *với xác suất bằng một*. Do đó chúng ta được dẫn dắt đến việc hình thức hóa định nghĩa của Franklin về tính ngẫu nhiên (như đã nêu ở đầu mục này) theo cách sau đây:

**Định nghĩa R2.** *Một dãy $[0\,..\,1)$ $\langle U_n \rangle$ được định nghĩa là "ngẫu nhiên" nếu, bất cứ khi nào $P$ là một tính chất sao cho $P(\langle V_n \rangle)$ đúng với xác suất bằng một đối với một dãy $\langle V_n \rangle$ gồm các mẫu độc lập của các biến ngẫu nhiên tuân theo phân phối đều, thì $P(\langle U_n \rangle)$ là đúng.*

Liệu có thể nào Định nghĩa R1 lại tương đương với Định nghĩa R2 không? Hãy thử đưa ra một số phản bác có thể có đối với Định nghĩa R1, và xem liệu những lời chỉ trích này có xác đáng hay không.

Thứ nhất, Định nghĩa R1 chỉ đề cập đến các tính chất giới hạn của dãy khi $n \to \infty$. Có những dãy $\infty$-phân phối mà trong đó một triệu phần tử đầu tiên đều bằng không; liệu một dãy như vậy có nên được coi là ngẫu nhiên không?

Sự phản bác này không thực sự vững chắc. Nếu $\epsilon$ là một số dương bất kỳ, chẳng có lý do gì mà một triệu phần tử đầu tiên của một dãy lại không thể đều nhỏ hơn $\epsilon$. Với xác suất bằng một, một dãy thực sự ngẫu nhiên chứa vô hạn các mạch gồm một triệu phần tử liên tiếp nhỏ hơn $\epsilon$, vậy tại sao điều này lại không thể xảy ra ngay ở đầu dãy?

<!-- [Vol. 2 | Book Page 160 | PDF Page 172] -->

Mặt khác, hãy xét Định nghĩa R2 và gọi $P$ là tính chất mà tất cả các phần tử của dãy đều phân biệt; $P$ đúng với xác suất bằng một, vì vậy bất kỳ dãy nào có một triệu số không đều không ngẫu nhiên theo tiêu chuẩn *này*.

Bây giờ gọi $P$ là tính chất mà *không* có phần tử nào của dãy bằng không; một lần nữa, $P$ đúng với xác suất bằng một, nên theo Định nghĩa R2 bất kỳ dãy nào có một phần tử bằng không đều là phi ngẫu nhiên. Tuy nhiên, tổng quát hơn, cho $x_0$ là một số cố định bất kỳ giữa không và một, và gọi $P$ là tính chất mà không có phần tử nào của dãy bằng $x_0$; Định nghĩa R2 bây giờ lại nói rằng không một dãy ngẫu nhiên nào được phép chứa phần tử $x_0$! *Bây giờ chúng ta có thể chứng minh rằng không có dãy nào thỏa mãn điều kiện của Định nghĩa R2.* (Bởi vì nếu $U_0, U_1, \dots$ là một dãy như vậy, hãy lấy $x_0 = U_0$.)

Do đó nếu R1 là một định nghĩa quá yếu, thì R2 chắc chắn là quá mạnh. Định nghĩa "đúng" phải ít khắt khe hơn R2. Tuy nhiên, chúng ta chưa thực sự chỉ ra rằng R1 là quá yếu, vì vậy hãy tiếp tục công kích nó thêm nữa. Như đã đề cập ở trên, một dãy $\infty$-phân phối gồm các số *hữu tỷ* đã được xây dựng. (Thật ra, điều này không quá đáng ngạc nhiên; xem bài tập 18.) Hầu hết mọi số thực đều là số vô tỷ; có lẽ chúng ta nên khăng khăng đòi hỏi rằng

$$\Pr(U_n \text{ là số hữu tỷ}) = 0$$

đối với một dãy ngẫu nhiên.

Định nghĩa về tính phân phối đều, phương trình (2), nói rằng $\Pr(u \le U_n < v) = v - u$. Có một cách hiển nhiên để tổng quát hóa định nghĩa này, bằng cách sử dụng lý thuyết độ đo: "Nếu $S \subseteq [0\,..\,1)$ là một tập hợp có độ đo $\mu$, thì

$$\Pr(U_n \in S) = \mu, \tag{27}$$

với mọi dãy ngẫu nhiên $\langle U_n \rangle$." Nói riêng, nếu $S$ là tập hợp các số hữu tỷ, nó có độ đo không, nên không có dãy số hữu tỷ nào được phân phối đều theo nghĩa tổng quát hóa này. Thật hợp lý khi kỳ vọng rằng Định lý B có thể được mở rộng cho tích phân Lebesgue thay vì tích phân Riemann, nếu tính chất (27) được quy định. Tuy nhiên, một lần nữa chúng ta lại thấy rằng định nghĩa (27) là quá khắt khe, bởi vì *không* có dãy nào thỏa mãn tính chất đó. Nếu $U_0, U_1, \dots$ là một dãy bất kỳ, thì tập hợp $S = \{U_0, U_1, \dots\}$ có độ đo không, thế nhưng $\Pr(U_n \in S) = 1$. Như vậy, bằng sức mạnh của cùng một lập luận mà chúng ta đã dùng để loại trừ các số hữu tỷ khỏi các dãy ngẫu nhiên, chúng ta có thể loại trừ tất cả các dãy ngẫu nhiên.

Cho đến giờ Định nghĩa R1 đã tỏ ra là có thể bảo vệ được. Tuy nhiên, có một số phản bác hoàn toàn xác đáng đối với nó. Chẳng hạn, nếu chúng ta có một dãy ngẫu nhiên theo nghĩa trực giác, thì dãy con vô hạn

$$U_0, \, U_1, \, U_4, \, U_9, \, \dots, \, U_{n^2}, \, \dots \tag{28}$$

cũng phải là một dãy ngẫu nhiên. Điều này không phải lúc nào cũng đúng đối với một dãy $\infty$-phân phối. Thực tế, nếu chúng ta lấy bất kỳ dãy $\infty$-phân phối nào và đặt $U_{n^2} \leftarrow 0$ với mọi $n$, thì các số đếm $\nu_k(n)$ xuất hiện trong phép kiểm định tính $k$-phân phối bị thay đổi nhiều nhất là $\sqrt{n}$, do đó giới hạn của các tỷ số $\nu_k(n)/n$ vẫn không đổi. Định nghĩa R1 đáng tiếc lại không thỏa mãn tiêu chuẩn ngẫu nhiên này.

Có lẽ chúng ta nên làm mạnh R1 lên như sau:


<!-- [Vol. 2 | Book Page 161 | PDF Page 173] -->

**Định nghĩa R3.** *Một dãy $[0\,..\,1)$ được gọi là "ngẫu nhiên" nếu mỗi dãy con vô hạn của nó đều là $\infty$-phân phối.*

Tuy nhiên, một lần nữa, định nghĩa này hóa ra lại quá khắt khe; bất kỳ dãy phân phối đều $\langle U_n \rangle$ nào cũng có một dãy con đơn điệu với $U_{s_0} < U_{s_1} < U_{s_2} < \cdots\,$.

Bí quyết là hạn chế các dãy con sao cho chúng có thể được xác định bởi một người không nhìn vào $U_n$ trước khi quyết định xem nó có nằm trong dãy con đó hay không. Định nghĩa sau đây giờ tự nó gợi mở ra:

**Định nghĩa R4.** *Một dãy $[0\,..\,1)$ $\langle U_n \rangle$ được gọi là "ngẫu nhiên" nếu, với mọi thuật toán hữu hiệu xác định một dãy vô hạn gồm các số nguyên không âm phân biệt $s_n$ với $n \ge 0$, dãy con $U_{s_0}, U_{s_1}, U_{s_2}, \dots$ tương ứng với thuật toán này là $\infty$-phân phối.*

Các thuật toán được nhắc đến trong Định nghĩa R4 là các thủ tục hữu hiệu tính toán $s_n$ khi biết $n$. (Xem thảo luận ở Mục 1.1.) Như vậy, chẳng hạn, dãy $\langle \pi^n \bmod 1 \rangle$ sẽ *không* thỏa mãn R4, vì hoặc là nó không phân phối đều, hoặc là có một thuật toán hữu hiệu xác định một dãy con vô hạn $s_n$ với $(\pi^{s_0} \bmod 1) < (\pi^{s_1} \bmod 1) < (\pi^{s_2} \bmod 1) < \cdots\,$. Tương tự, *không một dãy được định nghĩa tường minh nào có thể thỏa mãn Định nghĩa R4;* điều này là hợp lý, nếu chúng ta đồng ý rằng không một dãy được định nghĩa tường minh nào có thể thực sự ngẫu nhiên. Tuy nhiên, dãy có vẻ ngoài tường minh $\langle \theta^n \bmod 1 \rangle$ thực sự lại thỏa mãn Định nghĩa R4, đối với hầu hết mọi số thực $\theta > 1$; ở đây không có mâu thuẫn gì cả, vì hầu hết mọi số $\theta$ đều không thể tính được bằng thuật toán. J. F. Koksma đã chứng minh rằng $\langle \theta^{s_n} \bmod 1 \rangle$ là 1-phân phối với hầu hết mọi $\theta > 1$, nếu $\langle s_n \rangle$ là một dãy bất kỳ gồm các số nguyên dương phân biệt [*Compositio Math.* **2** (1935), 250–258]; H. Niederreiter và R. F. Tichy đã làm mạnh định lý của Koksma, thay thế "1-phân phối" bằng "$\infty$-phân phối" [*Mathematika* **32** (1985), 26–32]. Chỉ có đếm được các dãy $\langle s_n \rangle$ là có thể định nghĩa một cách hữu hiệu, vì vậy $\langle \theta^n \bmod 1 \rangle$ hầu như luôn thỏa mãn R4.

Định nghĩa R4 mạnh hơn nhiều so với Định nghĩa R1; nhưng vẫn hoàn toàn có lý khi cho rằng Định nghĩa R4 là quá yếu. Ví dụ, cho $\langle U_n \rangle$ là một dãy thực sự ngẫu nhiên, và định nghĩa dãy con $\langle U_{s_n} \rangle$ theo các quy tắc sau: $s_0 = 0$; và nếu $n > 0$, $s_n$ là số nguyên nhỏ nhất $\ge n$ sao cho $U_{s_n-1}, U_{s_n-2}, \dots, U_{s_n-n}$ đều nhỏ hơn $\frac{1}{2}$. Như vậy chúng ta đang xét dãy con gồm các giá trị ngay sau mạch đầu tiên gồm $n$ giá trị liên tiếp nhỏ hơn $\frac{1}{2}$. Giả sử rằng "$U_n < \frac{1}{2}$" tương ứng với mặt "ngửa" trong trò tung đồng xu. Những người đánh bạc thường có cảm giác rằng một mạch dài các mặt "ngửa" làm cho trạng thái đối lập, mặt "sấp", có khả năng xảy ra cao hơn, giả sử rằng đang dùng một đồng xu đồng chất; và dãy con $\langle U_{s_n} \rangle$ vừa định nghĩa tương ứng với một hệ thống cá cược của một người đặt ván cược thứ $n$ của mình vào lần tung đồng xu ngay sau mạch đầu tiên gồm $n$ mặt "ngửa" liên tiếp. Người đánh bạc có thể nghĩ rằng $\Pr(U_{s_n} \ge \frac{1}{2})$ lớn hơn $\frac{1}{2}$, nhưng tất nhiên trong một dãy thực sự ngẫu nhiên thì $\langle U_{s_n} \rangle$ sẽ hoàn toàn ngẫu nhiên. Không một hệ thống cá cược nào có thể thắng được tỷ lệ cược! Định nghĩa R4 không nói gì về các dãy con được tạo thành theo một hệ thống cá cược như vậy, nên rõ ràng chúng ta cần một thứ gì đó hơn thế.

Hãy định nghĩa một "quy tắc dãy con" $\mathcal{R}$ là một dãy vô hạn các hàm $\langle f_n(x_1, \dots, x_n) \rangle$ trong đó, với $n \ge 0$, $f_n$ là một hàm của $n$ biến, và

<!-- [Vol. 2 | Book Page 162 | PDF Page 174] -->

giá trị của $f_n(x_1, \dots, x_n)$ là 0 hoặc 1. Ở đây $x_1, \dots, x_n$ là các phần tử của một tập hợp $S$ nào đó. (Như vậy, nói riêng, $f_0$ là một hàm hằng, bằng 0 hoặc 1.) Một quy tắc dãy con $\mathcal{R}$ xác định một dãy con của bất kỳ dãy vô hạn $\langle X_n \rangle$ nào gồm các phần tử của $S$ như sau: *Số hạng thứ $n$ là $X_n$ nằm trong dãy con $\langle X_n \rangle\mathcal{R}$ khi và chỉ khi $f_n(X_0, X_1, \dots, X_{n-1}) = 1$.* Lưu ý rằng dãy con $\langle X_n \rangle\mathcal{R}$ được định nghĩa như vậy không nhất thiết phải vô hạn, và thực tế nó có thể không chứa phần tử nào cả.

Ví dụ, dãy con của người đánh bạc vừa mô tả tương ứng với quy tắc dãy con sau đây: "$f_0 = 1$; và với $n > 0$, $f_n(x_1, \dots, x_n) = 1$ khi và chỉ khi có một số $k$ nào đó trong phạm vi $0 < k \le n$ sao cho $k$ tham số liên tiếp $x_m, x_{m-1}, \dots, x_{m-k+1}$ đều $< \frac{1}{2}$ khi $m = n$ nhưng không phải như vậy khi $k \le m < n$."

Một quy tắc dãy con $\mathcal{R}$ được gọi là *tính được* (*computable*) nếu có một thuật toán hữu hiệu xác định giá trị của $f_n(x_1, \dots, x_n)$, khi $n$ và $x_1, \dots, x_n$ được cho làm đầu vào. Tốt hơn hết chúng ta nên tự giới hạn trong các quy tắc dãy con tính được khi cố gắng định nghĩa tính ngẫu nhiên, kẻo lại thu được một định nghĩa quá khắt khe như R3 ở trên. Nhưng các thuật toán hữu hiệu không thể xử lý tốt các số thực tùy ý làm đầu vào; chẳng hạn, nếu một số thực $x$ được xác định bởi một khai triển cơ số 10 vô hạn, thì không có thuật toán nào xác định được liệu $x$ có $< \frac{1}{3}$ hay không, vì tất cả các chữ số của số $0.333\dots$ đều phải được kiểm tra. Do đó các quy tắc dãy con tính được không áp dụng cho mọi dãy $[0\,..\,1)$, và việc dựa định nghĩa tiếp theo của chúng ta trên các dãy cơ số $b$ sẽ thuận tiện hơn.

**Định nghĩa R5.** *Một dãy cơ số $b$ được gọi là "ngẫu nhiên" nếu mọi dãy con vô hạn được xác định bởi một quy tắc dãy con tính được đều là 1-phân phối.*

*Một dãy $[0\,..\,1)$ $\langle U_n \rangle$ được gọi là "ngẫu nhiên" nếu dãy cơ số $b$ $\langle \lfloor bU_n \rfloor \rangle$ là "ngẫu nhiên" với mọi số nguyên $b \ge 2$.*

Lưu ý rằng Định nghĩa R5 chỉ nói "1-phân phối", chứ không phải "$\infty$-phân phối". Thật thú vị khi kiểm chứng rằng có thể làm điều này mà không làm mất tính tổng quát. Bởi vì chúng ta có thể định nghĩa một quy tắc dãy con hiển nhiên là tính được $\mathcal{R}(a_1 \dots a_k)$ như sau, khi cho trước một số cơ số $b$ bất kỳ $a_1 \dots a_k$: Đặt $f_n(x_1, \dots, x_n) = 1$ khi và chỉ khi $n \ge k - 1$ và $x_{n-k+1} = a_1, \dots, x_{n-1} = a_{k-1}, x_n = a_k$. Bây giờ nếu $\langle X_n \rangle$ là một dãy cơ số $b$ $k$-phân phối, thì quy tắc $\mathcal{R}(a_1 \dots a_k)$ này — vốn chọn ra dãy con bao gồm những số hạng đi ngay sau một lần xuất hiện của $a_1 \dots a_k$ — xác định một dãy con vô hạn; và nếu dãy con này là 1-phân phối, thì mỗi bộ $(k + 1)$ phần tử $a_1 \dots a_k a_{k+1}$ với $0 \le a_{k+1} < b$ xuất hiện với xác suất $1/b^{k+1}$ trong $\langle X_n \rangle$. Như vậy chúng ta có thể chứng minh rằng một dãy thỏa mãn Định nghĩa R5 là $k$-phân phối với mọi $k$, bằng quy nạp theo $k$. Tương tự, bằng cách xét "hợp thành" của các quy tắc dãy con — nếu $\mathcal{R}_1$ xác định một dãy con vô hạn $\langle X_n \rangle\mathcal{R}_1$, thì ta có thể định nghĩa $\mathcal{R}_1\mathcal{R}_2$ là quy tắc dãy con sao cho $\langle X_n \rangle\mathcal{R}_1\mathcal{R}_2 = (\langle X_n \rangle\mathcal{R}_1)\mathcal{R}_2$ — ta thấy rằng mọi dãy con được xét trong Định nghĩa R5 đều là $\infty$-phân phối. (Xem bài tập 32.)

Việc tính chất $\infty$-phân phối xuất hiện từ Định nghĩa R5 như một trường hợp rất đặc biệt là điều đáng khích lệ, và đó là một dấu hiệu tốt cho thấy cuối cùng chúng ta có thể đã tìm ra định nghĩa về tính ngẫu nhiên mà chúng ta hằng tìm kiếm. Nhưng than ôi, vẫn còn một vấn đề. Chưa rõ liệu các dãy thỏa mãn Định nghĩa R5 có bắt buộc phải thỏa mãn Định nghĩa R4 hay không. Các "quy tắc dãy con tính được" mà chúng ta vừa chỉ ra luôn liệt kê

<!-- [Vol. 2 | Book Page 163 | PDF Page 175] -->

các dãy con $\langle X_{s_n} \rangle$ sao cho $s_0 < s_1 < \cdots$, nhưng $\langle s_n \rangle$ không nhất thiết phải đơn điệu trong R4; nó chỉ cần thỏa mãn điều kiện $s_n \ne s_m$ khi $n \ne m$.

Để giải quyết sự phản bác này, chúng ta có thể kết hợp các Định nghĩa R4 và R5 như sau:

**Định nghĩa R6.** *Một dãy cơ số $b$ $\langle X_n \rangle$ được gọi là "ngẫu nhiên" nếu, với mọi thuật toán hữu hiệu xác định một dãy vô hạn gồm các số nguyên không âm phân biệt $\langle s_n \rangle$ như một hàm của $n$ và các giá trị của $X_{s_0}, \dots, X_{s_{n-1}}$, dãy con $\langle X_{s_n} \rangle$ tương ứng với thuật toán này là "ngẫu nhiên" theo nghĩa của Định nghĩa R5.*

*Một dãy $[0\,..\,1)$ $\langle U_n \rangle$ được gọi là "ngẫu nhiên" nếu dãy cơ số $b$ $\langle \lfloor bU_n \rfloor \rangle$ là "ngẫu nhiên" với mọi số nguyên $b \ge 2$.*

Tác giả quả quyết\* rằng định nghĩa này chắc chắn đáp ứng mọi yêu cầu triết học hợp lý đối với tính ngẫu nhiên, do đó nó cung cấp một câu trả lời cho câu hỏi chính được đặt ra trong mục này.

### D. Sự tồn tại của các dãy ngẫu nhiên.

Chúng ta đã thấy rằng Định nghĩa R3 là quá mạnh, theo nghĩa là không có dãy nào có thể thỏa mãn định nghĩa đó; và việc thiết lập các Định nghĩa R4, R5, và R6 ở trên đã được thực hiện trong một nỗ lực nhằm nắm bắt lại những đặc trưng cốt yếu của Định nghĩa R3. Để chỉ ra rằng Định nghĩa R6 không quá khắt khe, chúng ta vẫn cần phải chứng minh rằng các dãy thỏa mãn tất cả các điều kiện này có tồn tại. Về mặt trực giác, chúng ta cảm thấy khá chắc chắn rằng không có vấn đề gì, bởi vì chúng ta tin rằng một dãy thực sự ngẫu nhiên có tồn tại và thỏa mãn R6; nhưng một phép chứng minh là thực sự cần thiết để chỉ ra rằng định nghĩa này là nhất quán.

Một phương pháp thú vị để xây dựng các dãy thỏa mãn Định nghĩa R5 đã được A. Wald tìm ra, bắt đầu bằng một dãy 1-phân phối rất đơn giản.

**Bổ đề T.** *Cho dãy các số thực $\langle V_n \rangle$ được định nghĩa theo hệ nhị phân như sau:*

$$\begin{aligned}
V_0 &= 0, \qquad V_1 = .1, \qquad V_2 = .01, \qquad V_3 = .11, \qquad V_4 = .001, \qquad \dots \\
V_n &= .c_r \dots c_1 1 \qquad \text{nếu } n = 2^r + c_1 2^{r-1} + \cdots + c_r.
\end{aligned} \tag{29}$$

*Gọi $I_{b_1 \dots b_r}$ là tập hợp tất cả các số thực trong $[0\,..\,1)$ mà biểu diễn nhị phân của chúng bắt đầu bằng $0.b_1 \dots b_r$; như vậy*

$$I_{b_1 \dots b_r} = \bigl[(0.b_1 \dots b_r)_2 \,..\, (0.b_1 \dots b_r)_2 + 2^{-r}\bigr). \tag{30}$$

*Khi đó nếu $\nu(n)$ ký hiệu số lượng các $V_k$ nằm trong $I_{b_1 \dots b_r}$ với $0 \le k < n$, ta có*

$$\bigl|\nu(n)/n - 2^{-r}\bigr| \le 1/n. \tag{31}$$

*Chứng minh.* Vì $\nu(n)$ là số lượng các giá trị $k$ sao cho $k \bmod 2^r = (b_r \dots b_1)_2$, ta có $\nu(n) = t$ hoặc $t + 1$ khi $\lfloor n/2^r \rfloor = t$. Do đó $\bigl|\nu(n) - n/2^r\bigr| \le 1$. $\blacksquare$

Từ (31) suy ra rằng dãy $\langle \lfloor 2^r V_n \rfloor \rangle$ là một dãy cơ số $2^r$ phân phối đều; do đó theo Định lý A, $\langle V_n \rangle$ là một dãy $[0\,..\,1)$ phân phối đều. Thật vậy, khá rõ ràng là $\langle V_n \rangle$ phân phối đều gần như tới mức tối đa mà một dãy $[0\,..\,1)$ có thể đạt được. (Để xem thảo luận thêm về dãy này và các dãy liên quan, hãy tham khảo J. G.

> \* Ít nhất, ông đã đưa ra sự quả quyết như vậy khi chuẩn bị tài liệu này lần đầu vào năm 1966.

<!-- [Vol. 2 | Book Page 164 | PDF Page 176] -->

van der Corput, *Proc. Koninklijke Nederl. Akad. Wetenschappen* **38** (1935), 813–821, 1058–1066; J. H. Halton, *Numerische Math.* **2** (1960), 84–90, 196; S. Haber, *J. Research National Bur. Standards* **B70** (1966), 127–136; R. Béjian và H. Faure, *Comptes Rendus Acad. Sci. Paris* **A285** (1977), 313–316; H. Faure, *J. Number Theory* **22** (1986), 4–20; S. Tezuka, *ACM Trans. Modeling and Comp. Simul.* **3** (1993), 99–107. L. H. Ramshaw đã chỉ ra rằng dãy $\langle \phi n \bmod 1 \rangle$ được phân phối đều hơn một chút so với $\langle V_n \rangle$; xem *J. Number Theory* **13** (1981), 138–175.)

Bây giờ cho $\mathcal{R}_1, \mathcal{R}_2, \dots$ là vô hạn các quy tắc dãy con; chúng ta tìm kiếm một dãy $\langle U_n \rangle$ sao cho tất cả các dãy con vô hạn $\langle U_n \rangle\mathcal{R}_j$ đều phân phối đều.

**Thuật toán W** (*Dãy Wald*). Cho trước một dãy vô hạn các quy tắc dãy con $\mathcal{R}_1, \mathcal{R}_2, \dots$ xác định các dãy con của các dãy $[0\,..\,1)$ gồm các số hữu tỷ, thủ tục này xác định một dãy $[0\,..\,1)$ $\langle U_n \rangle$. Quá trình tính toán liên quan đến vô hạn các biến phụ $C[a_1, \dots, a_r]$, trong đó $r \ge 1$ và $a_j = 0$ hoặc 1 với $1 \le j \le r$. Các biến này ban đầu đều bằng không.

- **W1.** [Khởi tạo $n$.] Đặt $n \leftarrow 0$.
- **W2.** [Khởi tạo $r$.] Đặt $r \leftarrow 1$.
- **W3.** [Kiểm tra $\mathcal{R}_r$.] Nếu phần tử $U_n$ sẽ nằm trong dãy con được xác định bởi $\mathcal{R}_r$, dựa trên các giá trị của $U_k$ với $0 \le k < n$, đặt $a_r \leftarrow 1$; ngược lại đặt $a_r \leftarrow 0$.
- **W4.** [Trường hợp $[a_1, \dots, a_r]$ đã hoàn tất chưa?] Nếu $C[a_1, \dots, a_r] < 3 \cdot 4^{r-1}$, chuyển sang bước W6.
- **W5.** [Tăng $r$.] Đặt $r \leftarrow r + 1$ và quay lại bước W3.
- **W6.** [Đặt $U_n$.] Tăng giá trị của $C[a_1, \dots, a_r]$ thêm 1 và gọi $k$ là giá trị mới của nó. Đặt $U_n \leftarrow V_k$, trong đó $V_k$ được định nghĩa trong Bổ đề T ở trên.
- **W7.** [Tăng $n$.] Tăng $n$ thêm 1 và quay lại bước W2. $\blacksquare$

Nói một cách chặt chẽ, đây không phải là một thuật toán, vì nó không dừng; nhưng tất nhiên chúng ta có thể dễ dàng sửa đổi thủ tục này để làm cho nó dừng lại khi $n$ đạt đến một giá trị cho trước. Để nắm bắt được ý tưởng của phép dựng này, độc giả được khuyên nên thử thực hiện bằng tay, thay thế số $3 \cdot 4^{r-1}$ của bước W4 bằng $2^r$ trong bài tập thực hành này.

Thuật toán W không nhằm mục đích trở thành một nguồn số ngẫu nhiên thực tế. Nó chỉ nhằm phục vụ một mục đích lý thuyết:

**Định lý W.** *Cho $\langle U_n \rangle$ là dãy các số hữu tỷ được xác định bởi Thuật toán W, và cho $k$ là một số nguyên dương. Nếu dãy con $\langle U_n \rangle\mathcal{R}_k$ là vô hạn, thì nó là 1-phân phối.*

*Chứng minh.* Gọi $A[a_1, \dots, a_r]$ là dãy con (có thể rỗng) của $\langle U_n \rangle$ chứa đúng những phần tử $U_n$ mà, với mọi $j \le r$, thuộc về dãy con $\langle U_n \rangle\mathcal{R}_j$ nếu $a_j = 1$ và không thuộc về dãy con $\langle U_n \rangle\mathcal{R}_j$ nếu $a_j = 0$.

Chỉ cần chứng minh, với mọi $r \ge 1$ và mọi cặp số nhị phân $a_1 \dots a_r$ và $b_1 \dots b_r$, rằng $\Pr(U_n \in I_{b_1 \dots b_r}) = 2^{-r}$ xét theo dãy con $A[a_1, \dots, a_r]$, bất cứ khi nào dãy con này là vô hạn. (Xem công thức (30).) Bởi vì nếu $r \ge k$, dãy vô hạn $\langle U_n \rangle\mathcal{R}_k$ là hợp hữu hạn của các dãy con rời nhau

<!-- [Vol. 2 | Book Page 165 | PDF Page 177] -->

$A[a_1, \dots, a_r]$ với $a_k = 1$ và $a_j = 0$ hoặc 1 cho $1 \le j \le r$, $j \ne k$; và từ đó suy ra rằng $\Pr(U_n \in I_{b_1 \dots b_r}) = 2^{-r}$ xét theo $\langle U_n \rangle\mathcal{R}_k$. (Xem bài tập 33.) Điều này là đủ để chỉ ra rằng dãy đó là 1-phân phối, theo Định lý A.

Gọi $B[a_1, \dots, a_r]$ là dãy con của $\langle U_n \rangle$ bao gồm các giá trị ứng với những số $n$ mà tại đó $C[a_1, \dots, a_r]$ được tăng thêm một ở bước W6 của thuật toán. Theo thuật toán, $B[a_1, \dots, a_r]$ là một dãy hữu hạn có nhiều nhất $3 \cdot 4^{r-1}$ phần tử. Tất cả ngoại trừ một số hữu hạn các phần tử của $A[a_1, \dots, a_r]$ đều đến từ các dãy con $B[a_1, \dots, a_r, \dots, a_t]$, trong đó $a_j = 0$ hoặc 1 với $r < j \le t$.

Bây giờ giả sử rằng $A[a_1, \dots, a_r]$ là vô hạn, và đặt $A[a_1, \dots, a_r] = \langle U_{s_n} \rangle$, trong đó $s_0 < s_1 < s_2 < \cdots\,$. Nếu $N$ là một số nguyên lớn, với $4^r \le 4^q < N \le 4^{q+1}$, thì suy ra rằng số lượng các giá trị của $k < N$ sao cho $U_{s_k}$ nằm trong $I_{b_1 \dots b_r}$ là (ngoại trừ một số hữu hạn các phần tử ở đầu dãy con)

$$\nu(N) = \nu(N_1) + \cdots + \nu(N_m).$$

Ở đây $m$ là số lượng các dãy con $B[a_1, \dots, a_t]$ được liệt kê ở trên mà trong đó $U_{s_k}$ xuất hiện với một số $k < N$ nào đó; $N_j$ là số lượng các giá trị của $k$ với $U_{s_k}$ nằm trong dãy con tương ứng; và $\nu(N_j)$ là số lượng các giá trị như vậy mà cũng đồng thời nằm trong $I_{b_1 \dots b_r}$. Do đó theo Bổ đề T,

$$\begin{aligned}
\bigl|\nu(N) - 2^{-r}N\bigr| &= \bigl|\nu(N_1) - 2^{-r}N_1 + \cdots + \nu(N_m) - 2^{-r}N_m\bigr| \\
&\le \bigl|\nu(N_1) - 2^{-r}N_1\bigr| + \cdots + \bigl|\nu(N_m) - 2^{-r}N_m\bigr| \\
&\le m \le 1 + 2 + 4 + \cdots + 2^{q-r+1} < 2^{q+1}.
\end{aligned}$$

Bất đẳng thức đối với $m$ ở đây được suy ra từ thực tế là, theo cách chọn $N$ của chúng ta, phần tử $U_{s_N}$ nằm trong $B[a_1, \dots, a_t]$ với một số $t \le q + 1$ nào đó.

Chúng ta đã chứng minh được rằng $\bigl|\nu(N)/N - 2^{-r}\bigr| \le 2^{q+1}/N < 2/\sqrt{N}$. $\blacksquare$

Cuối cùng, để chỉ ra rằng các dãy thỏa mãn Định nghĩa R5 có tồn tại, trước hết ta lưu ý rằng nếu $\langle U_n \rangle$ là một dãy $[0\,..\,1)$ gồm các số hữu tỷ và nếu $\mathcal{R}$ là một quy tắc dãy con tính được cho một dãy cơ số $b$, ta có thể biến $\mathcal{R}$ thành một quy tắc dãy con tính được $\mathcal{R}'$ cho $\langle U_n \rangle$ bằng cách đặt $f'_n(x_1, \dots, x_n)$ trong $\mathcal{R}'$ bằng $f_n(\lfloor bx_1 \rfloor, \dots, \lfloor bx_n \rfloor)$ trong $\mathcal{R}$. Nếu dãy $[0\,..\,1)$ $\langle U_n \rangle\mathcal{R}'$ được phân phối đều, thì dãy cơ số $b$ $\langle \lfloor bU_n \rfloor \rangle\mathcal{R}$ cũng vậy. Bây giờ tập hợp tất cả các quy tắc dãy con tính được cho các dãy cơ số $b$, với mọi giá trị của $b$, là đếm được (vì chỉ có thể có đếm được các thuật toán hữu hiệu), nên chúng có thể được liệt kê thành một dãy $\mathcal{R}_1, \mathcal{R}_2, \dots$ nào đó; do đó Thuật toán W xác định một dãy $[0\,..\,1)$ ngẫu nhiên theo nghĩa của Định nghĩa R5.

Điều này đưa chúng ta đến một tình huống có phần nghịch lý. Như chúng ta đã đề cập trước đó, không một thuật toán hữu hiệu nào có thể xác định một dãy thỏa mãn Định nghĩa R4, và vì cùng một lý do đó, không có thuật toán hữu hiệu nào xác định một dãy thỏa mãn Định nghĩa R5. Một phép chứng minh về sự tồn tại của các dãy ngẫu nhiên như vậy nhất thiết phải mang tính phi kiến tạo; vậy làm sao Thuật toán W lại có thể xây dựng một dãy như thế?

Ở đây không có mâu thuẫn nào cả; chúng ta chỉ đơn thuần vấp phải thực tế là tập hợp tất cả các thuật toán hữu hiệu không thể được liệt kê bởi một thuật toán hữu hiệu. Nói cách khác, không có thuật toán hữu hiệu nào để chọn ra quy tắc dãy con

<!-- [Vol. 2 | Book Page 166 | PDF Page 178] -->

tính được thứ $j$ là $\mathcal{R}_j$; điều này xảy ra bởi vì không có thuật toán hữu hiệu nào để xác định xem một phương pháp tính toán có bao giờ dừng hay không. Nhưng những lớp thuật toán lớn và quan trọng *có thể* được liệt kê một cách có hệ thống; do đó, chẳng hạn, Thuật toán W cho thấy rằng có thể xây dựng, bằng một thuật toán hữu hiệu, một dãy thỏa mãn Định nghĩa R5 nếu chúng ta giới hạn việc xem xét trong các quy tắc dãy con "đệ quy nguyên thủy".

Bằng cách sửa đổi bước W6 của Thuật toán W, sao cho nó đặt $U_n \leftarrow V_{k+t}$ thay vì $V_k$, trong đó $t$ là một số nguyên không âm bất kỳ phụ thuộc vào $a_1, \dots, a_r$, chúng ta có thể chỉ ra rằng có *vô số không đếm được* các dãy $[0\,..\,1)$ thỏa mãn Định nghĩa R5.

Định lý sau đây chỉ ra thêm một cách khác nữa để chứng minh sự tồn tại của vô số không đếm được các dãy ngẫu nhiên, sử dụng một lập luận gián tiếp hơn dựa trên lý thuyết độ đo, ngay cả khi định nghĩa mạnh R6 được sử dụng:

**Định lý M.** *Cho số thực $x$, $0 \le x < 1$, tương ứng với dãy nhị phân $\langle X_n \rangle$ nếu biểu diễn nhị phân của $x$ là $(0.X_0 X_1 \dots)_2$. Dưới sự tương ứng này, hầu hết mọi $x$ đều tương ứng với các dãy nhị phân ngẫu nhiên theo nghĩa của Định nghĩa R6.* (Nói cách khác, tập hợp tất cả các số thực $x$ tương ứng với một dãy nhị phân phi ngẫu nhiên theo Định nghĩa R6 có độ đo không.)

*Chứng minh.* Gọi $\mathcal{S}$ là một thuật toán hữu hiệu xác định một dãy vô hạn các số nguyên không âm phân biệt $\langle s_n \rangle$, trong đó việc chọn $s_n$ chỉ phụ thuộc vào $n$ và $X_{s_k}$ với $0 \le k < n$; và gọi $\mathcal{R}$ là một quy tắc dãy con tính được. Khi đó bất kỳ dãy nhị phân $\langle X_n \rangle$ nào cũng dẫn đến một dãy con $\langle X_{s_n} \rangle\mathcal{R}$, và Định nghĩa R6 nói rằng dãy con này phải hoặc là hữu hạn hoặc là 1-phân phối. Chỉ cần chứng minh rằng với $\mathcal{R}$ và $\mathcal{S}$ cố định, tập hợp $N(\mathcal{R}, \mathcal{S})$ gồm tất cả các số thực $x$ tương ứng với $\langle X_n \rangle$, sao cho $\langle X_{s_n} \rangle\mathcal{R}$ là vô hạn và không phải là 1-phân phối, có độ đo không. Bởi vì $x$ có biểu diễn nhị phân phi ngẫu nhiên khi và chỉ khi $x$ nằm trong $\bigcup N(\mathcal{R}, \mathcal{S})$, lấy hợp trên số lượng đếm được các cách chọn $\mathcal{R}$ và $\mathcal{S}$.

Do đó, cố định $\mathcal{R}$ và $\mathcal{S}$. Xét tập hợp $T(a_1 a_2 \dots a_r)$ được định nghĩa cho mọi số nhị phân $a_1 a_2 \dots a_r$ là tập hợp tất cả các số $x$ tương ứng với $\langle X_n \rangle$, sao cho $\langle X_{s_n} \rangle\mathcal{R}$ có $\ge r$ phần tử mà $r$ phần tử đầu tiên của nó lần lượt bằng $a_1, a_2, \dots, a_r$. Kết quả đầu tiên của chúng ta là

$$T(a_1 a_2 \dots a_r) \text{ có độ đo } \le 2^{-r}. \tag{32}$$

Để chứng minh điều này, ta bắt đầu bằng cách nhận xét rằng $T(a_1 a_2 \dots a_r)$ là một tập đo được: Mỗi phần tử của $T(a_1 a_2 \dots a_r)$ là một số thực $x = (0.X_0 X_1 \dots)_2$ mà với nó tồn tại một số nguyên $m$ sao cho thuật toán $\mathcal{S}$ xác định các giá trị phân biệt $s_0, s_1, \dots, s_m$, và quy tắc $\mathcal{R}$ xác định một dãy con của $X_{s_0}, X_{s_1}, \dots, X_{s_m}$ sao cho $X_{s_m}$ là phần tử thứ $r$ của dãy con này. Tập hợp tất cả các số thực $y = (0.Y_0 Y_1 \dots)_2$ sao cho $Y_{s_k} = X_{s_k}$ với $0 \le k \le m$ cũng thuộc về $T(a_1 a_2 \dots a_r)$, và đây là một tập đo được bao gồm hợp hữu hạn của các khoảng con nhị phân (dyadic) $I_{b_1 \dots b_t}$. Vì chỉ có đếm được các khoảng nhị phân như vậy, ta thấy rằng $T(a_1 a_2 \dots a_r)$ là một hợp đếm được của các khoảng nhị phân, và do đó nó đo được. Hơn nữa, lập luận này có thể được mở rộng để chỉ ra rằng độ đo của $T(a_1 \dots a_{r-1} 0)$ bằng độ đo của $T(a_1 \dots a_{r-1} 1)$, vì tập sau là một hợp của các khoảng nhị phân


<!-- [Vol. 2 | Book Page 167 | PDF Page 179] -->

thu được từ tập trước bằng cách yêu cầu rằng $Y_{s_k} = X_{s_k}$ với $0 \le k < m$ và $Y_{s_m} \ne X_{s_m}$. Bây giờ vì

$$T(a_1 \dots a_{r-1} 0) \cup T(a_1 \dots a_{r-1} 1) \subseteq T(a_1 \dots a_{r-1}),$$

nên độ đo của $T(a_1 a_2 \dots a_r)$ nhiều nhất bằng một nửa độ đo của $T(a_1 \dots a_{r-1})$. Bất đẳng thức (32) được suy ra bằng quy nạp theo $r$.

Bây giờ khi (32) đã được thiết lập, phần còn lại của phép chứng minh về cơ bản là để chỉ ra rằng các biểu diễn nhị phân của hầu hết mọi số thực đều phân phối đều. Với $0 < \epsilon < 1$, gọi $B(r, \epsilon)$ là $\bigcup T(a_1 \dots a_r)$, trong đó phép hợp được lấy trên tất cả các xâu nhị phân $a_1 \dots a_r$ mà số lượng $\nu(r)$ các số một trong $a_1 \dots a_r$ thỏa mãn

$$\bigl|\nu(r) - \tfrac{1}{2}r\bigr| \ge \epsilon r.$$

Số lượng các xâu nhị phân như vậy là $C(r, \epsilon) = \sum \binom{r}{k}$ lấy tổng trên mọi giá trị của $k$ với $\bigl|k - \frac{1}{2}r\bigr| \ge \epsilon r$. Bài tập 1.2.10–21 chứng minh rằng $C(r, \epsilon) \le 2^{r+1} e^{-\epsilon^2 r}$; do đó theo (32),

$$B(r, \epsilon) \text{ có độ đo } \le 2^{-r} C(r, \epsilon) \le 2 e^{-\epsilon^2 r}. \tag{33}$$

Bước tiếp theo là định nghĩa

$$B^*(r, \epsilon) = B(r, \epsilon) \cup B(r + 1, \epsilon) \cup B(r + 2, \epsilon) \cup \cdots\,.$$

Độ đo của $B^*(r, \epsilon)$ nhiều nhất là $\sum_{k \ge r} 2 e^{-\epsilon^2 k}$, và đây là phần dư của một chuỗi hội tụ, nên

$$\lim_{r \to \infty} \bigl(\text{độ đo của } B^*(r, \epsilon)\bigr) = 0. \tag{34}$$

Bây giờ nếu $x$ là một số thực có khai triển nhị phân $(0.X_0 X_1 \dots)_2$ dẫn đến một dãy vô hạn $\langle X_{s_n} \rangle\mathcal{R}$ không phải là 1-phân phối, và nếu $\nu(r)$ ký hiệu số lượng các số một trong $r$ phần tử đầu tiên của dãy sau, thì

$$\bigl|\nu(r)/r - \tfrac{1}{2}\bigr| \ge \epsilon,$$

với một $\epsilon > 0$ nào đó và vô hạn giá trị $r$. Điều này có nghĩa là $x$ nằm trong $B^*(r, \epsilon)$ với mọi $r$. Vì vậy cuối cùng ta tìm được rằng

$$N(\mathcal{R}, \mathcal{S}) = \bigcup_{t \ge 2} \bigcap_{r \ge 1} B^*(r, 1/t);$$

và, theo (34), $\bigcap_{r \ge 1} B^*(r, 1/t)$ có độ đo không với mọi $t$. Do đó $N(\mathcal{R}, \mathcal{S})$ có độ đo không. $\blacksquare$

Từ sự tồn tại của các dãy *nhị phân* thỏa mãn Định nghĩa R6, chúng ta có thể chỉ ra sự tồn tại của các dãy $[0\,..\,1)$ ngẫu nhiên theo nghĩa này. Để biết chi tiết, xem bài tập 36. Nhờ đó, tính nhất quán của Định nghĩa R6 được thiết lập.

### E. Các dãy hữu hạn ngẫu nhiên.

Một lập luận đã được đưa ra ở trên để chỉ ra rằng không thể định nghĩa khái niệm ngẫu nhiên cho các dãy hữu hạn: Bất kỳ dãy hữu hạn cho trước nào cũng có khả năng xảy ra ngang bằng với bất kỳ dãy nào khác. Tuy vậy, hầu như ai cũng đồng ý rằng dãy 011101001 là "ngẫu nhiên hơn" so với 101010101, và ngay cả dãy sau cũng "ngẫu nhiên hơn" so với 000000000. Mặc dù đúng là các dãy thực sự

<!-- [Vol. 2 | Book Page 168 | PDF Page 180] -->

ngẫu nhiên sẽ bộc lộ hành vi phi ngẫu nhiên cục bộ, chúng ta sẽ chỉ kỳ vọng hành vi như vậy trong một dãy hữu hạn dài, chứ không phải trong một dãy ngắn.

Một vài cách để định nghĩa tính ngẫu nhiên của một dãy hữu hạn đã được đề xuất, và chỉ một vài ý tưởng sẽ được phác thảo ở đây. Để đơn giản, chúng ta sẽ giới hạn việc xem xét trong trường hợp các dãy cơ số $b$.

Cho trước một dãy cơ số $b$ $X_0, X_1, \dots, X_{N-1}$, ta có thể nói rằng

$$\Pr\bigl(S(n)\bigr) \approx p, \qquad \text{nếu }\; \bigl|\nu(N)/N - p\bigr| \le 1/\sqrt{N}, \tag{35}$$

trong đó $\nu(n)$ là đại lượng xuất hiện trong Định nghĩa A ở đầu mục này. Dãy ở trên có thể được gọi là "$k$-phân phối" nếu

$$\Pr(X_n X_{n+1} \dots X_{n+k-1} = x_1 x_2 \dots x_k) \approx 1/b^k \tag{36}$$

với mọi số cơ số $b$ $x_1 x_2 \dots x_k$. (Hãy so sánh với Định nghĩa D. Đáng tiếc là một dãy có thể hóa ra lại là $k$-phân phối theo định nghĩa mới này trong khi nó không phải là $(k - 1)$-phân phối.)

Một định nghĩa về tính ngẫu nhiên bây giờ có thể được đưa ra tương tự như Định nghĩa R1, như sau:

**Định nghĩa Q1.** *Một dãy cơ số $b$ có độ dài $N$ là "ngẫu nhiên" nếu nó là $k$-phân phối (theo nghĩa ở trên) với mọi số nguyên dương $k \le \log_b N$.*

Theo định nghĩa này, chẳng hạn, có 178 dãy nhị phân phi ngẫu nhiên có độ dài 11:

```text
00000001111   10000000111   11000000011   11100000001   11110000000
00000001110   10000000110   11000000010   11100000000   11010000000
00000001101   10000000101   11000000001   10100000001   10110000000
00000001011   10000000011   01000000011   01100000001   01110000000
00000000111
```

cộng thêm `01010101010` và tất cả các dãy có từ chín số không trở lên, cộng thêm tất cả các dãy thu được từ các dãy trên bằng cách đổi chỗ các số một và số không.

Tương tự, chúng ta có thể thiết lập một định nghĩa cho các dãy hữu hạn tương tự như Định nghĩa R6. Gọi $\mathbf{A}$ là một tập hợp các thuật toán, mỗi thuật toán trong đó là một thủ tục chọn-và-lọc cho ra một dãy con $\langle X_{s_n} \rangle\mathcal{R}$ giống như trong phép chứng minh của Định lý M.

**Định nghĩa Q2.** *Dãy cơ số $b$ $X_0, X_1, \dots, X_{N-1}$ là $(n, \epsilon)$-ngẫu nhiên đối với một tập hợp các thuật toán $\mathbf{A}$, nếu với mọi dãy con $X_{t_1}, X_{t_2}, \dots, X_{t_m}$ được xác định bởi một thuật toán của $\mathbf{A}$ ta có hoặc $m < n$ hoặc*

$$\biggl|\frac{1}{m} \nu_a(X_{t_1}, \dots, X_{t_m}) - \frac{1}{b}\biggr| \le \epsilon \qquad \text{với } 0 \le a < b.$$

*Ở đây $\nu_a(x_1, \dots, x_m)$ là số lượng các chữ số $a$ trong dãy $x_1, \dots, x_m$.*

(Nói cách khác, mọi dãy con đủ dài được xác định bởi một thuật toán của $\mathbf{A}$ đều phải xấp xỉ phân phối đều.) Ý tưởng cơ bản trong trường hợp này là cho $\mathbf{A}$ là một tập hợp gồm các thuật toán "đơn giản"; số lượng (và độ phức tạp) của các thuật toán trong $\mathbf{A}$ có thể tăng lên khi $N$ tăng lên.

<!-- [Vol. 2 | Book Page 169 | PDF Page 181] -->

Để lấy ví dụ cho Định nghĩa Q2, chúng ta hãy xét các dãy nhị phân, và cho $\mathbf{A}$ chỉ gồm bốn thuật toán sau đây:

- **a)** Lấy toàn bộ dãy.
- **b)** Lấy các số hạng xen kẽ của dãy, bắt đầu từ số hạng đầu tiên.
- **c)** Lấy các số hạng của dãy đi ngay sau một số không.
- **d)** Lấy các số hạng của dãy đi ngay sau một số một.

Bây giờ một dãy $X_0, X_1, \dots, X_7$ là $(4, \frac{1}{8})$-ngẫu nhiên đối với $\mathbf{A}$ nếu:

- theo **(a)**, $\bigl|\frac{1}{8}(X_0 + X_1 + \cdots + X_7) - \frac{1}{2}\bigr| \le \frac{1}{8}$, tức là nếu có 3, 4, hoặc 5 số một;
- theo **(b)**, $\bigl|\frac{1}{4}(X_0 + X_2 + X_4 + X_6) - \frac{1}{2}\bigr| \le \frac{1}{8}$, tức là nếu có đúng 2 số một ở các vị trí chẵn;
- theo **(c)**, có ba khả năng tùy thuộc vào việc có bao nhiêu số không chiếm các vị trí $X_0, \dots, X_6$: Nếu có 2 hoặc 3 số không ở đây, thì không có điều kiện nào cần kiểm tra (vì $n = 4$); nếu có 4 số không, chúng phải lần lượt được theo sau bởi hai số không và hai số một; và nếu có 5 số không, chúng phải lần lượt được theo sau bởi hai hoặc ba số không;
- theo **(d)**, ta thu được các điều kiện tương tự như những điều kiện suy ra từ (c).

Hóa ra chỉ có các dãy nhị phân có độ dài 8 sau đây là $(4, \frac{1}{8})$-ngẫu nhiên đối với các quy tắc này:

```text
00001011   00101001   01001110   01101000
00011010   00101100   01011011   01101100
00011011   00110010   01011110   01101101
00100011   00110011   01100010   01110010
00100110   00110110   01100011   01110110
00100111   00111001   01100110
```

cộng thêm những dãy thu được bằng cách đổi chỗ 0 và 1 một cách nhất quán.

Rõ ràng là chúng ta có thể làm cho tập hợp các thuật toán lớn đến mức không có dãy nào thỏa mãn định nghĩa, khi $n$ và $\epsilon$ tương đối nhỏ. A. N. Kolmogorov đã chứng minh rằng một dãy nhị phân $(n, \epsilon)$-ngẫu nhiên *sẽ* luôn tồn tại, với bất kỳ $N$ cho trước nào, nếu số lượng các thuật toán trong $\mathbf{A}$ không vượt quá

$$\tfrac{1}{2} e^{2n\epsilon^2(1-\epsilon)}. \tag{37}$$

Kết quả này còn lâu mới đủ mạnh để chỉ ra rằng các dãy thỏa mãn Định nghĩa Q1 sẽ tồn tại, nhưng những dãy sau có thể được xây dựng một cách hiệu quả bằng cách sử dụng thủ tục của Rees trong bài tập 3.2.2–21. Một phép kiểm định phổ tổng quát hóa, dựa trên biến đổi Fourier rời rạc, có thể được sử dụng để kiểm tra xem một dãy đáp ứng Định nghĩa Q1 tốt đến mức nào [xem A. Compagner, *Physical Rev.* **E52** (1995), 5634–5645].

Thêm một cách tiếp cận thú vị khác nữa đối với định nghĩa về tính ngẫu nhiên đã được thực hiện bởi Per Martin-Löf [*Information and Control* **9** (1966), 602–619]. Cho trước một dãy cơ số $b$ hữu hạn $X_1, \dots, X_N$, gọi $l(X_1, \dots, X_N)$ là độ dài của chương trình máy Turing ngắn nhất sinh ra dãy này. (Hoặc cách khác, chúng ta có thể sử dụng các lớp thuật toán hữu hiệu khác, chẳng hạn như những lớp được thảo luận trong Mục 1.1.) Khi đó $l(X_1, \dots, X_N)$ là một thước đo cho "tính không có quy luật" ("patternlessness") của

<!-- [Vol. 2 | Book Page 170 | PDF Page 182] -->

dãy, và chúng ta có thể đồng nhất ý tưởng này với tính ngẫu nhiên. Các dãy có độ dài $N$ làm cực đại hóa $l(X_1, \dots, X_N)$ có thể được gọi là ngẫu nhiên. (Từ quan điểm sinh số ngẫu nhiên thực tế bằng máy tính, tất nhiên đây là định nghĩa tồi tệ nhất về "tính ngẫu nhiên" mà người ta có thể tưởng tượng ra!)

Về cơ bản cùng một định nghĩa về tính ngẫu nhiên đó đã được G. Chaitin đưa ra một cách độc lập vào khoảng cùng thời gian; xem *JACM* **16** (1969), 145–159. Thật thú vị khi lưu ý rằng mặc dù định nghĩa này không hề nhắc đến các tính chất phân phối đều như các định nghĩa khác của chúng ta, Martin-Löf và Chaitin đã chứng minh rằng các dãy ngẫu nhiên thuộc loại này cũng có các tính chất phân phối đều được kỳ vọng. Thực tế, Martin-Löf đã chứng minh rằng các dãy như vậy thỏa mãn *tất cả* các phép kiểm định thống kê tính được cho tính ngẫu nhiên, theo một nghĩa thích hợp.

Để xem những phát triển sâu hơn trong việc định nghĩa các dãy hữu hạn ngẫu nhiên, hãy tham khảo A. K. Zvonkin và L. A. Levin, *Uspekhi Mat. Nauk* **25**, 6 (Tháng 11 năm 1970), 85–127 [Bản dịch tiếng Anh trong *Russian Math. Surveys* **25**, 6 (Tháng 11 năm 1970), 83–124]; L. A. Levin, *Doklady Akad. Nauk SSSR* **212** (1973), 548–550; L. A. Levin, *Information and Control* **61** (1984), 15–37.

### F. Các số giả ngẫu nhiên.

Từ góc độ lý thuyết, thật yên tâm khi biết rằng các dãy hữu hạn ngẫu nhiên thuộc nhiều kiểu khác nhau có tồn tại, nhưng những định lý như vậy không trả lời được các câu hỏi mà những người lập trình trong thế giới thực phải đối mặt. Những phát triển gần đây hơn đã dẫn đến một lý thuyết thiết thực hơn, dựa trên việc nghiên cứu các *tập hợp* gồm các dãy hữu hạn. Chính xác hơn, chúng ta xét các *đa tập hợp* (*multisets*) mà trong đó các dãy có thể xuất hiện nhiều hơn một lần.

Cho $S$ là một đa tập hợp chứa các xâu bit (các dãy nhị phân) có độ dài $N$; ta gọi $S$ là một *nguồn-$N$* (*$N$-source*). Gọi $\$_N$ là nguồn-$N$ đặc biệt chứa tất cả $2^N$ xâu $N$-bit khả dĩ. Mỗi phần tử của $S$ đại diện cho một dãy mà chúng ta có thể sử dụng làm nguồn cung cấp các bit giả ngẫu nhiên; việc chọn các giá trị "hạt giống" khác nhau sẽ dẫn đến các phần tử khác nhau của $S$. Ví dụ, $S$ có thể là

$$\{B_1 B_2 \dots B_N \mid B_j \text{ là bit có trọng số cao nhất của } X_j\} \tag{38}$$

trong dãy đồng dư tuyến tính được xác định bởi $X_{j+1} = (aX_j + c) \bmod 2^e$, trong đó có một xâu $B_1 B_2 \dots B_N$ ứng với mỗi giá trị trong số $2^e$ giá trị khởi đầu $X_0$.

Ý tưởng cơ bản của các dãy giả ngẫu nhiên, như chúng ta đã thấy xuyên suốt chương này, là thu được $N$ bit có vẻ là ngẫu nhiên, mặc dù chúng ta chỉ dựa vào một vài bit "thực sự ngẫu nhiên" khi chọn giá trị hạt giống. Trong ví dụ vừa xét, chúng ta cần $e$ bit thực sự ngẫu nhiên để chọn $X_0$; tổng quát, việc chọn một phần tử của $S$ tương đương với việc sử dụng $\lg |S|$ bit thực sự ngẫu nhiên, sau đó chúng ta tiến hành một cách tất định. Nếu $N = 10^6$ và $|S| = 2^{32}$, chúng ta đang thu được hơn 30.000 bit "có vẻ ngẫu nhiên" cho mỗi bit thực sự ngẫu nhiên bỏ ra. Với $\$_N$ thay vì $S$, chúng ta không thu được sự khuếch đại nào như vậy, bởi vì $\lg |\$_N| = N$.

"Có vẻ ngẫu nhiên" nghĩa là gì? A. C. Yao đã đề xuất một định nghĩa hay vào năm 1982: Xét một thuật toán $A$ bất kỳ nhìn vào một xâu bit $B = B_1 \dots B_N$ và xuất ra giá trị $A(B) = 0$ hoặc 1. Chúng ta có thể coi $A$ như một phép kiểm định tính ngẫu nhiên; chẳng hạn, $A$ có thể tính phân phối của các mạch gồm các số 0 và 1 liên tiếp, xuất ra 1 nếu độ dài các mạch khác biệt đáng kể so với

<!-- [Vol. 2 | Book Page 171 | PDF Page 183] -->

phân phối kỳ vọng. Cho dù $A$ làm gì đi nữa, chúng ta đều có thể xét xác suất $P(A, S)$ để $A(B) = 1$ khi $B$ là một phần tử được chọn ngẫu nhiên của $S$, và chúng ta có thể so sánh nó với xác suất $P(A, \$_N)$ để $A(B) = 1$ khi $B$ là một xâu bit thực sự ngẫu nhiên có độ dài $N$. Nếu $P(A, S)$ cực kỳ gần với $P(A, \$_N)$ đối với mọi phép kiểm định thống kê $A$, chúng ta không thể phân biệt được sự khác nhau giữa các dãy của $S$ và các dãy nhị phân thực sự ngẫu nhiên.

**Định nghĩa P.** *Ta nói rằng một nguồn-$N$ $S$ vượt qua phép kiểm định thống kê $A$ với dung sai $\epsilon$ nếu $\bigl|P(A, S) - P(A, \$_N)\bigr| < \epsilon$. Nó thất bại trước phép kiểm định nếu $\bigl|P(A, S) - P(A, \$_N)\bigr| \ge \epsilon$.*

Thuật toán $A$ không nhất thiết phải do các nhà thống kê thiết kế. *Bất kỳ* thuật toán nào cũng có thể được coi là một phép kiểm định thống kê cho tính ngẫu nhiên, theo Định nghĩa P. Chúng ta cho phép $A$ tung đồng xu (tức là sử dụng các bit thực sự ngẫu nhiên) khi nó thực hiện các phép tính của mình. Yêu cầu duy nhất là $A$ phải xuất ra 0 hoặc 1.

À, thực ra còn có một yêu cầu nữa: Chúng ta đòi hỏi rằng $A$ phải trả về kết quả đầu ra trong một khoảng thời gian hợp lý, ít nhất là xét về mặt trung bình. Chúng ta không quan tâm đến những thuật toán sẽ mất nhiều năm để chạy, bởi vì chúng ta sẽ không bao giờ nhận thấy bất kỳ sự chênh lệch nào giữa $S$ và $\$_N$ nếu máy tính của chúng ta không thể phát hiện ra chúng trong suốt cuộc đời của chúng ta. Các dãy của $S$ chỉ chứa $\lg |S|$ bit thông tin, vì vậy chắc chắn có những thuật toán cuối cùng sẽ phát hiện ra sự dư thừa; nhưng chúng ta không bận tâm, miễn là $S$ có khả năng vượt qua tất cả các phép kiểm định thực sự quan trọng.

Những ý tưởng định tính này có thể được lượng hóa, như chúng ta sẽ thấy ngay bây giờ. Lý thuyết này khá tinh tế, nhưng nó đủ đẹp đẽ và quan trọng đến mức những độc giả dành thời gian nghiên cứu kỹ các chi tiết sẽ được đền đáp xứng đáng.

Trong cuộc thảo luận dưới đây, *thời gian chạy* $T(A)$ của một thuật toán $A$ trên các xâu $N$-bit được định nghĩa là giá trị lớn nhất của số bước kỳ vọng cần thiết để xuất ra $A(B)$, lấy cực đại trên mọi $B \in \$_N$; số bước kỳ vọng được lấy trung bình trên tất cả các lần tung đồng xu do thuật toán thực hiện.

Bước đầu tiên trong phân tích định lượng của chúng ta là chỉ ra rằng ta có thể giới hạn các phép kiểm định thuộc về một dạng rất đặc biệt. Gọi $A_k$ là một thuật toán chỉ phụ thuộc vào $k$ bit đầu tiên của xâu đầu vào $B = B_1 \dots B_N$, trong đó $0 \le k < N$, và đặt $A_k^P(B) = \bigl(A_k(B) + B_{k+1} + 1\bigr) \bmod 2$. Như vậy $A_k^P$ xuất ra 1 khi và chỉ khi $A_k$ đã dự đoán thành công $B_{k+1}$; ta gọi $A_k^P$ là một *phép kiểm định dự đoán* (*prediction test*).

**Bổ đề P1.** *Cho $S$ là một nguồn-$N$. Nếu $S$ thất bại trước phép kiểm định $A$ với dung sai $\epsilon$, thì tồn tại một số nguyên $k \in \{0, 1, \dots, N - 1\}$ và một phép kiểm định dự đoán $A_k^P$ với $T(A_k^P) \le T(A) + O(N)$ sao cho $S$ thất bại trước $A_k^P$ với dung sai $\epsilon/N$.*

*Chứng minh.* Bằng cách lấy bù đầu ra của $A$, nếu cần, ta có thể giả sử rằng $P(A, S) - P(A, \$_N) \ge \epsilon$. Xét các thuật toán $F_k$ bắt đầu bằng cách tung $N - k$ đồng xu và thay thế $B_{k+1} \dots B_N$ bằng các bit ngẫu nhiên $B'_{k+1} \dots B'_N$ trước khi thực thi $A$. Thuật toán $F_N$ giống hệt như $A$, trong khi $F_0$ tác động lên $S$ giống như thể $A$ đang tác động lên $\$_N$. Đặt $p_k = P(F_k, S)$. Vì $\sum_{k=0}^{N-1} (p_{k+1} - p_k) = p_N - p_0 = P(A, S) - P(A, \$_N) \ge \epsilon$, nên có một số $k$ nào đó sao cho $p_{k+1} - p_k \ge \epsilon/N$.

Gọi $A_k^P$ là thuật toán thực hiện các phép tính của $F_k$ và dự đoán giá trị $\bigl(F_k(B) + B'_{k+1} + 1\bigr) \bmod 2$; nói cách khác, nó xuất ra

$$A_k^P(B) = \bigl(F_k(B) + B_{k+1} + B'_{k+1}\bigr) \bmod 2. \tag{39}$$

<!-- [Vol. 2 | Book Page 172 | PDF Page 184] -->

Một phân tích cẩn thận các xác suất cho thấy rằng $P(A_k^P, S) - P(A_k^P, \$_N) = p_{k+1} - p_k$. (Xem bài tập 40.) $\blacksquare$

Hầu hết các nguồn-$N$ $S$ có ý nghĩa thực tế đều có tính *đối xứng dịch* (*shift-symmetric*) theo nghĩa là mọi xâu con $B_1 \dots B_k$, $B_2 \dots B_{k+1}$, $\dots$, $B_{N-k+1} \dots B_N$ có độ dài $k$ đều có cùng phân phối xác suất. Điều này đúng, chẳng hạn, khi $S$ tương ứng với một dãy đồng dư tuyến tính như trong (38). Trong những trường hợp như vậy, chúng ta có thể cải tiến Bổ đề P1 bằng cách lấy $k = N - 1$:

**Bổ đề P2.** *Nếu $S$ là một nguồn-$N$ đối xứng dịch thất bại trước phép kiểm định $A$ với dung sai $\epsilon$, thì tồn tại một thuật toán $A'$ với $T(A') \le T(A) + O(N)$ dự đoán $B_N$ từ $B_1 \dots B_{N-1}$ với xác suất ít nhất là $\frac{1}{2} + \epsilon/N$.*

*Chứng minh.* Nếu $P(A, S) > P(A, \$_N)$, gọi $A'$ là $A_k^P$ trong phép chứng minh của Bổ đề P1, nhưng được áp dụng cho $B_{N-k} \dots B_{N-1} 0 \dots 0$ thay vì $B_1 \dots B_N$. Khi đó $A'$ có cùng hành vi trung bình, do tính đối xứng dịch. Nếu $P(A, S) < P(A, \$_N)$, gọi $A'$ là $1 - A_k^P$ theo cùng cách như vậy. Rõ ràng $P(A', \$_N) = \frac{1}{2}$. $\blacksquare$

Bây giờ hãy chuyên biệt hóa $S$ hơn nữa, bằng cách giả sử rằng mỗi dãy $B_1 B_2 \dots B_N$ có dạng $f\bigl(g(X_0)\bigr) f\bigl(g(g(X_0))\bigr) \dots f\bigl(g^{[N]}(X_0)\bigr)$ khi $X_0$ chạy khắp một tập hợp $X$ nào đó, trong đó $g$ là một hoán vị của $X$ và $f(x)$ bằng 0 hoặc 1 với mọi $x \in X$. Ví dụ đồng dư tuyến tính của chúng ta thỏa mãn hạn chế này, với $X = \{0, 1, \dots, 2^e - 1\}$, $g(x) = (ax + c) \bmod 2^e$, và $f(x) = \text{bit có trọng số cao nhất của } x$. Các nguồn-$N$ như vậy sẽ được gọi là *có tính lặp* (*iterative*).

**Bổ đề P3.** *Nếu $S$ là một nguồn-$N$ có tính lặp thất bại trước phép kiểm định $A$ với dung sai $\epsilon$, thì tồn tại một thuật toán $A'$ với $T(A') \le T(A) + O(N)$ dự đoán $B_1$ từ $B_2 \dots B_N$ với xác suất ít nhất là $\frac{1}{2} + \epsilon/N$.*

*Chứng minh.* Một nguồn-$N$ có tính lặp thì có tính đối xứng dịch, và ảnh phản xạ của nó là $S^R = \{B_N \dots B_1 \mid B_1 \dots B_N \in S\}$ cũng vậy. Do đó Bổ đề P2 áp dụng được cho $S^R$. $\blacksquare$

Hoán vị $g(x) = (ax + c) \bmod 2^e$ rất dễ đảo ngược, theo nghĩa là ta có thể xác định $x$ từ $g(x)$ bất cứ khi nào $a$ là số lẻ. Nhưng nhiều hàm hoán vị dễ tính toán lại có tính "một chiều" ("one-way") — khó đảo ngược — và chúng ta sẽ thấy rằng điều này làm cho chúng trở thành các nguồn số giả ngẫu nhiên tốt một cách chứng minh được.

**Bổ đề P4.** *Cho $S$ là một nguồn-$N$ có tính lặp tương ứng với $f$, $g$, và $X$. Nếu $S$ thất bại trước phép kiểm định $A$ với dung sai $\epsilon$, thì tồn tại một thuật toán $G$ đoán đúng $f(x)$, khi biết $g(x)$, với xác suất $\ge \frac{1}{2} + \epsilon/N$, khi $x$ là một phần tử ngẫu nhiên của $X$. Thời gian chạy $T(G)$ nhiều nhất là $T(A) + O(N)\bigl(T(f) + T(g)\bigr)$.*

*Chứng minh.* Khi biết $y = g(x)$, thuật toán mong muốn $G$ tính $B_2 = f\bigl(g(x)\bigr)$, $B_3 = f\bigl(g(g(x))\bigr)$, $\dots$, $B_N = f\bigl(g^{[N-1]}(x)\bigr)$ và áp dụng thuật toán $A'$ của Bổ đề P3. Nó đoán đúng $f(x) = B_1$ với xác suất $\ge \frac{1}{2} + \epsilon/N$, bởi vì $g$ là một hoán vị của $X$, và $B_1 \dots B_N$ là phần tử của $S$ tương ứng với giá trị hạt giống $X_0$ mà tại đó ta có $g(X_0) = x$. $\blacksquare$

Để sử dụng Bổ đề P4, chúng ta cần khuếch đại khả năng đoán một bit đơn lẻ $f(x)$ thành khả năng đoán chính $x$, khi chỉ biết giá trị của $g(x)$. Có

<!-- [Vol. 2 | Book Page 173 | PDF Page 185] -->

một cách tổng quát rất đẹp để làm điều này, sử dụng các tính chất của hàm Boole, nếu chúng ta mở rộng $S$ sao cho nhiều hàm $f(x)$ khác nhau cần được đoán. (Tuy nhiên, phương pháp này hơi mang tính kỹ thuật, nên độc giả đọc lần đầu có thể muốn nhảy xuống Định lý G trước khi xem xét kỹ các chi tiết tiếp theo sau đây.)

Giả sử $G(z_1 \dots z_R)$ là một hàm nhận giá trị nhị phân trên các xâu $R$-bit có khả năng đoán tốt một hàm có dạng $f(z_1 \dots z_R) = (x_1 z_1 + \cdots + x_R z_R) \bmod 2$ với một $x = x_1 \dots x_R$ cố định nào đó. Sẽ rất thuận tiện nếu đo lường mức độ thành công của $G$ bằng cách tính giá trị kỳ vọng

$$s = \operatorname{E}\bigl((-1)^{G(z_1 \dots z_R) + x_1 z_1 + \cdots + x_R z_R}\bigr), \tag{40}$$

lấy trung bình trên tất cả các khả năng của $z_1 \dots z_R$. Đây là tổng số lần đoán đúng trừ đi số lần đoán sai, chia cho $2^R$; vì vậy nếu $p$ là xác suất để $G$ đoán đúng, ta có $s = p - (1 - p)$, hay $p = \frac{1}{2} + \frac{1}{2}s$.

Ví dụ, giả sử $R = 4$ và $G(z_1 z_2 z_3 z_4) = [z_1 \ne z_2][z_3 + z_4 < 2]$. Hàm này có tỷ lệ thành công $s = \frac{3}{4}$ (và $p = \frac{7}{8}$) nếu $x = 1100$, bởi vì nó bằng $x \cdot z \bmod 2 = (z_1 + z_2) \bmod 2$ với mọi xâu 4-bit $z$ ngoại trừ 0111 hoặc 1011. Nó cũng có tỷ lệ thành công $\frac{1}{4}$ khi $x = 0000$, 0001, 1101, hoặc 1110; do đó có năm khả năng hợp lý cho $x$. Mười một giá trị $x$ còn lại làm cho $s \le 0$.

Thuật toán sau đây khám phá ra $x$ một cách kỳ diệu trong hầu hết các trường hợp khi $G$ là một bộ đoán thành công theo nghĩa vừa mô tả. Chính xác hơn, thuật toán xây dựng một danh sách ngắn có cơ hội cao chứa $x$.

**Thuật toán L** (*Khuếch đại các phỏng đoán tuyến tính*). Cho trước một hàm nhận giá trị nhị phân $G(z_1 \dots z_R)$ và một số nguyên dương $k$, thuật toán này xuất ra một danh sách gồm $2^k$ dãy nhị phân $x = x_1 \dots x_R$ với tính chất là $x$ có nhiều khả năng được xuất ra khi $G(z_1 \dots z_R)$ là một xấp xỉ tốt cho hàm $(x_1 z_1 + \cdots + x_R z_R) \bmod 2$.

- **L1.** [Xây dựng một ma trận ngẫu nhiên.] Sinh các bit ngẫu nhiên $B_{ij}$ với $1 \le i \le k$ và $1 \le j \le R$.
- **L2.** [Tính các dấu.] Với $1 \le i \le R$, và với mọi xâu bit $b = b_1 \dots b_k$, tính
  $$h_i(b) = \sum_{c \ne 0} (-1)^{b \cdot c + G(cB + e_i)} \tag{41}$$
  trong đó $e_i$ là xâu $R$-bit $0 \dots 010 \dots 0$ có số 1 ở vị trí $i$, và trong đó $cB$ là xâu $d_1 \dots d_R$ với $d_j = (B_{1j} c_1 + \cdots + B_{kj} c_k) \bmod 2$. (Nói cách khác, véc-tơ nhị phân $c_1 \dots c_k$ được nhân với ma trận nhị phân $k \times R$ là $B$.) Tổng được lấy trên tất cả $2^k - 1$ xâu bit $c_1 \dots c_k \ne 0 \dots 0$. Nó có thể được tính cho mỗi $i$ bằng $k \cdot 2^k$ phép cộng và phép trừ, sử dụng phương pháp của Yates cho biến đổi Walsh; xem các nhận xét ngay sau công thức 4.6.4–(38).
- **L3.** [Xuất ra các phỏng đoán.] Với tất cả $2^k$ cách chọn $b = b_1 \dots b_k$, xuất ra xâu $x(b) = [h_1(b) < 0] \dots [h_R(b) < 0]$. $\blacksquare$

Để chứng minh rằng Thuật toán L hoạt động đúng đắn, chúng ta phải chỉ ra rằng một xâu $x$ cho trước sẽ có nhiều khả năng được xuất ra bất cứ khi nào nó xứng đáng được như vậy. Trước hết hãy lưu ý rằng nếu ta đổi $G$ thành $G'$, trong đó $G'(z) = \bigl(G(z) + z_j\bigr) \bmod 2$, thì hàm $G(z)$ ban đầu là một xấp xỉ tốt cho $x \cdot z \bmod 2$ khi và chỉ khi hàm $G'(z)$ mới là một xấp xỉ

<!-- [Vol. 2 | Book Page 174 | PDF Page 186] -->

tốt cho $(x + e_j) \cdot z \bmod 2$, trong đó $e_j$ là xâu véc-tơ đơn vị được định nghĩa ở bước L2. Hơn nữa, nếu ta áp dụng thuật toán cho $G'$ thay vì $G$, ta thu được

$$h'_i(b) = \sum_{c \ne 0} (-1)^{b \cdot c + G(cB + e_i) + (cB + e_i) \cdot e_j} = (-1)^{\delta_{ij}} h_i\bigl((b + B_j) \bmod 2\bigr),$$

trong đó $B_j$ là cột thứ $j$ của $B$. Do đó bước L3 xuất ra các véc-tơ $x'(b) = x\bigl((b + B_j) \bmod 2\bigr) + e_j$, modulo 2. Khi $b$ chạy qua tất cả các xâu $k$-bit, thì $(b + B_j) \bmod 2$ cũng vậy, và hiệu ứng thu được là lấy bù bit thứ $j$ của mọi $x$ trong kết quả đầu ra.

Do đó chúng ta chỉ cần chứng minh rằng véc-tơ $x = 0 \dots 0$ có nhiều khả năng được xuất ra bất cứ khi nào $G(z)$ là một xấp xỉ tốt cho hàm hằng 0. Thực tế, chúng ta sẽ chỉ ra rằng $x(0 \dots 0)$ bằng $0 \dots 0$ ở bước L3 với xác suất cao, bất cứ khi nào $G(z)$ có khả năng bằng 0 cao hơn nhiều so với bằng 1 và $k$ đủ lớn. Chính xác hơn, điều kiện

$$\sum_{c \ne 0} (-1)^{G(cB + e_i)} > 0$$

đúng với $1 \le i \le R$ với xác suất $> \frac{1}{2}$, nếu $s = \operatorname{E}\bigl((-1)^{G(z)}\bigr)$ là dương khi lấy trung bình trên tất cả $2^R$ khả năng của $z$ và nếu $k$ đủ lớn.

Nhận xét then chốt là, với mỗi $c = c_1 \dots c_k \ne 0 \dots 0$ cố định, xâu $d = cB$ có phân phối đều: Mọi giá trị của $d$ đều xuất hiện với xác suất $1/2^R$, bởi vì các bit của $B$ là ngẫu nhiên. Hơn nữa, khi $c \ne c' = c'_1 \dots c'_k$, hai xâu $d = cB$ và $d' = c'B$ là *độc lập*: Mọi giá trị của cặp $(d, d')$ đều xuất hiện với xác suất $1/2^{2R}$. Do đó chúng ta có thể lập luận giống như trong phép chứng minh bất đẳng thức Chebyshev rằng, với bất kỳ $i$ cố định nào, tổng $\sum_{c \ne 0} (-1)^{G(cB + e_i)}$ nhận giá trị âm với xác suất nhiều nhất là $1/\bigl((2^k - 1)s^2\bigr)$. (Bài tập 42 chứa các chi tiết.) Từ đó suy ra rằng $R/\bigl((2^k - 1)s^2\bigr)$ là một cận trên cho xác suất để $x(0)$ khác không ở bước L3.

**Định lý G.** *Nếu $s = \operatorname{E}\bigl((-1)^{G(z) + x \cdot z}\bigr) > 0$ và $2^k > \lceil 2R/s^2 \rceil$, Thuật toán L xuất ra $x$ với xác suất $\ge \frac{1}{2}$. Thời gian chạy là $O(k 2^k R)$ cộng với thời gian để thực hiện $2^k R$ lần tính giá trị của $G$.* $\blacksquare$

Bây giờ chúng ta đã sẵn sàng chứng minh rằng dãy bình phương xáo trộn (muddle-square sequence) của công thức 3.2.2–(17) là một nguồn cung cấp các số (giả) ngẫu nhiên tốt. Giả sử $2^{R-1} < M = PQ < 2^R$, trong đó $P$ và $Q$ là các số nguyên tố có dạng $4k + 3$ nằm trong các khoảng tương ứng $2^{(R-2)/2} < P < 2^{(R-1)/2}$, $2^{R/2} < Q < 2^{(R+1)/2}$. Chúng ta sẽ gọi $M$ là một *số nguyên Blum* $R$-bit, bởi vì tầm quan trọng của những số như vậy đối với mật mã học đã được chỉ ra lần đầu tiên bởi Manuel Blum [*COMPCON* **24** (Spring 1982), 133–137]. Ban đầu Blum đề xuất rằng $P$ và $Q$ đều có $R/2$ bit, nhưng Thuật toán 4.5.4D cho thấy rằng tốt hơn là nên chọn $P$ và $Q$ như đã nêu ở đây để $Q - P > .29 \times 2^{R/2}$.

Chọn $X_0$ ngẫu nhiên trong phạm vi $0 < X_0 < M$, với $X_0 \perp M$; đồng thời gọi $Z$ là một mặt nạ $R$-bit ngẫu nhiên. Chúng ta có thể xây dựng một nguồn-$N$ có tính lặp $S$ bằng cách cho $X$ là tập hợp tất cả các bộ $(x, z, m)$ là các khả năng có thể có của $(X_0, Z, M)$, với hạn chế bổ sung rằng $x \equiv a^2 \pmod m$ với một số $a$ nào đó. Hàm $g(x, z, m) = (x^2 \bmod m, z, m)$ dễ dàng được chứng minh là một hoán vị của $X$ (xem, chẳng hạn, bài tập 4.5.4–35). Hàm $f(x, z, m)$ trích xuất các bit trong

<!-- [Vol. 2 | Book Page 175 | PDF Page 187] -->

nguồn có tính lặp này là $x \cdot z \bmod 2$. Giá trị khởi đầu $(X_0, Z, M)$ của chúng ta không nhất thiết nằm trong $X$, nhưng $g(X_0, Z, M)$ có phân phối đều trong $X$, bởi vì có đúng bốn giá trị của $X_0$ có cùng một bình phương $X_0^2 \bmod M$ cho trước.

**Định lý P.** *Cho $S$ là nguồn-$N$ được xác định bởi phương pháp bình phương xáo trộn trên các mô-đun $R$-bit, và giả sử $S$ thất bại trước một phép kiểm định thống kê $A$ nào đó với dung sai $\epsilon \ge 1/2^N$. Khi đó chúng ta có thể xây dựng một thuật toán $F$ tìm các ước số của các số nguyên Blum $R$-bit ngẫu nhiên $M = PQ$ có dạng được mô tả ở trên, với xác suất thành công ít nhất là $\epsilon/(4N)$ và với thời gian chạy $T(F) = O\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$.*

*Chứng minh.* Phép nhân mod $M$ có thể được thực hiện trong $O(R^2)$ bước; do đó $T(f) + T(g) = O(R^2)$. Vì vậy Bổ đề P4 khẳng định sự tồn tại của một thuật toán đoán $G$ với tỷ lệ thành công $\epsilon/N$ và $T(G) \le T(A) + O(N R^2)$. Chúng ta có thể xây dựng $G$ từ $A$ bằng cách sử dụng phương pháp của bài tập 41. Thuật toán $G$ này có tính chất là $s = \operatorname{E}\bigl((-1)^{G(y,z,m) + z \cdot x}\bigr) \ge (\frac{1}{2} + \epsilon/N) - (\frac{1}{2} - \epsilon/N) = 2\epsilon/N$, trong đó giá trị kỳ vọng được lấy trên mọi $(x, z, m) \in X$, và trong đó $(y, z, m) = g(x, z, m)$.

Thuật toán mong muốn $F$ tiến hành như sau. Khi được cho một số ngẫu nhiên $M = PQ$ với $P$ và $Q$ chưa biết, nó tính một số ngẫu nhiên $X_0$ nằm giữa 0 và $M$, và dừng ngay lập tức với một phân tích ra thừa số đã biết nếu $\gcd(X_0, M) \ne 1$. Ngược lại, nó áp dụng Thuật toán L với $G(z) = G(X_0^2 \bmod M, z, M)$ và $k = \lceil \lg(1 + 2N^2 R/\epsilon^2) \rceil$. Nếu một trong $2^k$ giá trị $x$ được xuất ra bởi thuật toán đó thỏa mãn $x^2 \equiv X_0^2 \pmod M$, thì có cơ hội 50:50 là $x \not\equiv \pm X_0$; khi đó $\gcd(X_0 - x, M)$ và $\gcd(X_0 + x, M)$ là các thừa số nguyên tố của $M$. (Xem "hộp SQRT" của Rabin trong Mục 4.5.4.)

Thời gian chạy của thuật toán này rõ ràng là $O\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$, vì $\epsilon \ge 2^{-N}$. Xác suất để nó thành công trong việc phân tích $M$ ra thừa số có thể được ước lượng như sau. Gọi $n = |X|/2^R$ là số lượng các cách chọn $(x, m)$, và đặt $s_{xm} = 2^{-R} \sum (-1)^{G(y,z,m) + z \cdot x}$ lấy tổng trên tất cả các số $R$-bit $z$; như vậy $s = \sum_{x,m} s_{xm}/n \ge 2\epsilon/N$. Gọi $t$ là số lượng các cặp $(x, m)$ sao cho $s_{xm} \ge \epsilon/N$. Xác suất để thuật toán của chúng ta xử lý một cặp $(x, m)$ như vậy là

$$\begin{aligned}
\frac{t}{n} \ge \sum_{x,m} [s_{xm} \ge \epsilon/N] \frac{s_{xm}}{n} &= \sum_{x,m} \bigl(1 - [s_{xm} < \epsilon/N]\bigr) \frac{s_{xm}}{n} \\
&\ge \frac{2\epsilon}{N} - \sum_{x,m} [s_{xm} < \epsilon/N] \frac{s_{xm}}{n} \ge \frac{\epsilon}{N}.
\end{aligned}$$

Và trong một trường hợp như vậy nó tìm ra $x$ với xác suất $\ge \frac{1}{2}$, theo Định lý G, vì ta có $2^k > \lceil 2R/s_{xm}^2 \rceil$; do đó nó tìm ra một ước số với xác suất $\ge \frac{1}{4}$. $\blacksquare$

Định lý P ngụ ý điều gì, xét từ góc độ thực tế? Phép chứng minh của chúng ta cho thấy rằng hằng số ẩn trong ký hiệu $O$ là nhỏ; ta hãy giả sử rằng thời gian chạy để phân tích ra thừa số nhiều nhất là $10\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$. Nhiều nhà toán học vĩ đại nhất thế giới đã làm việc trên bài toán phân tích các số lớn ra thừa số, đặc biệt là sau khi việc phân tích ra thừa số được chỉ ra là có liên quan mật thiết đến mật mã học vào cuối những năm 1970. Vì họ vẫn chưa tìm ra một lời giải tốt, chúng ta có lý do tuyệt vời để tin rằng việc phân tích ra thừa số là khó; do đó Định lý P sẽ chỉ ra rằng $T(A)$ phải lớn đối với mọi thuật toán phát hiện được tính phi ngẫu nhiên của các bit bình phương xáo trộn.

<!-- [Vol. 2 | Book Page 176 | PDF Page 188] -->

Các tính toán dài được đo một cách thuận tiện bằng đơn vị MIP-năm (MIP-years), số lượng lệnh được thực thi mỗi năm bởi một cỗ máy thực hiện một triệu lệnh mỗi giây — cụ thể là $31{,}556{,}952{,}000{,}000 \approx 3.16 \times 10^{13}$. Vào năm 1995, thời gian để phân tích một số có 120 chữ số thập phân (400 bit), sử dụng các thuật toán được tinh chỉnh tối đa nhất, là hơn 250 MIP-năm. Những nhà nghiên cứu lạc quan nhất từng làm việc về phân tích ra thừa số cũng sẽ phải kinh ngạc nếu người ta khám phá ra một thuật toán chỉ đòi hỏi $\exp\bigl(R^{1/4} (\ln R)^{3/4}\bigr)$ lệnh khi $R \to \infty$. Nhưng hãy giả sử rằng một bước đột phá như vậy đã đạt được, cho ít nhất một tỷ lệ không quá nhỏ các số nguyên Blum $R$-bit $M$. Khi đó chúng ta có thể phân tích nhiều số có khoảng 50000 bit (15000 chữ số) trong $2 \times 10^{25}$ MIP-năm. Nếu chúng ta sinh $N = 1000$ bit ngẫu nhiên bằng phương pháp bình phương xáo trộn với $R = 50000$, và nếu chúng ta giả sử rằng mọi thuật toán đủ tốt để phân tích được ít nhất $\frac{1}{400000}$ số lượng các số nguyên Blum 50000-bit đều phải chạy ít nhất $2 \times 10^{25}$ MIP-năm, Định lý P cho chúng ta biết rằng mỗi tập hợp 1000 bit như vậy sẽ vượt qua tất cả các phép kiểm định thống kê cho tính ngẫu nhiên có thời gian chạy $T(A)$ nhỏ hơn 70000 MIP-năm: Không một thuật toán $A$ nào như vậy có thể phân biệt các bit đó với một dãy thực sự ngẫu nhiên với xác suất $\ge \epsilon = \frac{1}{100}$.

Có ấn tượng không? Không. Một kết quả như vậy chẳng có gì đáng ngạc nhiên, vì chúng ta cần phải chỉ định khoảng 150000 bit thực sự ngẫu nhiên chỉ để khởi động phương pháp bình phương xáo trộn với $X_0, Z$, và $M$ khi $R = 50000$. *Tất nhiên* chúng ta phải có thể thu lại được 1000 bit ngẫu nhiên từ một khoản đầu tư như thế!

Nhưng nhìn chung, công thức trở thành

$$T(A) \ge \frac{1}{100000} N^{-2} R^{-2} \exp\bigl(R^{1/4} (\ln R)^{3/4}\bigr) - N R^2,$$

dưới các giả định thận trọng của chúng ta, khi $\epsilon = \frac{1}{100}$; số hạng $N R^2$ là không đáng kể khi $R$ lớn. Vì vậy hãy đặt $R = 200000$ và $N = 10^{10}$. Khi đó chúng ta thu được mười tỷ bit giả ngẫu nhiên bình phương xáo trộn từ $3R \approx 600000$ bit thực sự ngẫu nhiên, vượt qua tất cả các phép kiểm định thống kê đòi hỏi ít hơn $7.486 \times 10^{10}$ MIP-năm $= 74.86$ gigaMIP-năm. Với $N = 10^{13}$ và $R = 333333$, thời gian tính toán cần thiết để phát hiện ra bất kỳ sự thiên lệch thống kê nào tăng lên đến 53.5 teraMIP-năm.

Bộ sinh giả ngẫu nhiên đơn giản 3.2.2–(16), vốn tránh dùng mặt nạ ngẫu nhiên $Z$, cũng có thể được chứng minh là vượt qua tất cả các phép kiểm định thời gian đa thức cho tính ngẫu nhiên nếu việc phân tích ra thừa số là bất khả thi. (Xem bài tập 4.5.4–43.) Nhưng những đảm bảo về hiệu năng đã biết đối với phương pháp đơn giản hơn này lại yếu hơn đôi chút so với phương pháp bình phương xáo trộn; hiện tại chúng là $O\bigl(N^4 R \epsilon^{-4} \log(N R \epsilon^{-1})\bigr)$ so với $O(N^2 R^2 \epsilon^{-2})$ của Định lý P.

Mọi người đều tin rằng không có thuật toán phân tích ra thừa số nào cho các số $R$-bit mà thời gian chạy của nó là đa thức theo $R$. Nếu phỏng đoán đó đúng ở một dạng mạnh hơn, sao cho chúng ta thậm chí không thể phân tích ra thừa số được $1/R^k$ số lượng các số nguyên Blum $R$-bit trong thời gian đa thức với bất kỳ $k$ cố định nào, thì Định lý P chứng minh rằng phương pháp bình phương xáo trộn sinh ra các số giả ngẫu nhiên vượt qua được tất cả các phép kiểm định thống kê thời gian đa thức cho tính ngẫu nhiên.

Phát biểu điều này theo một cách khác: Nếu bạn sinh các bit ngẫu nhiên bằng phương pháp bình phương xáo trộn với $N$ và $R$ được chọn thích hợp, thì hoặc là bạn thu được các số vượt qua mọi phép kiểm định thống kê hợp lý, hoặc là bạn sẽ giành được danh tiếng và tiền tài nhờ khám phá ra một thuật toán phân tích ra thừa số mới.

<!-- [Vol. 2 | Book Page 177 | PDF Page 189] -->

### G. Tóm tắt, lịch sử, và thư mục tài liệu tham khảo.

Chúng ta đã định nghĩa một vài mức độ ngẫu nhiên mà một dãy có thể sở hữu.

Một dãy vô hạn là $\infty$-phân phối thỏa mãn rất nhiều tính chất hữu ích vốn được kỳ vọng ở các dãy ngẫu nhiên, và có một lý thuyết phong phú liên quan đến các dãy $\infty$-phân phối. (Các bài tập dưới đây phát triển một vài tính chất quan trọng của những dãy như vậy mà chưa được đề cập trong phần nội dung chính.) Do đó Định nghĩa R1 là một cơ sở thích hợp cho các nghiên cứu lý thuyết về tính ngẫu nhiên.

Khái niệm về một dãy cơ số $b$ $\infty$-phân phối đã được Emile Borel giới thiệu vào năm 1909. Về cơ bản ông đã định nghĩa khái niệm về một dãy $(m, k)$-phân phối, và chỉ ra rằng các biểu diễn cơ số $b$ của hầu hết mọi số thực đều là $(m, k)$-phân phối với mọi $m$ và $k$. Ông gọi những số như vậy là *chuẩn tắc* (*normal*) theo cơ số $b$. Một cuộc thảo luận xuất sắc về chủ đề này xuất hiện trong cuốn sách nổi tiếng của ông, *Leçons sur la Théorie des Fonctions*, ấn bản lần thứ 2 (1914), 182–216.

Khái niệm về một dãy $\infty$-phân phối gồm các số *thực*, còn được gọi là một *dãy phân phối đều hoàn toàn* (*completely equidistributed sequence*), xuất hiện lần đầu tiên trong một bài báo ngắn của N. M. Korobov trong *Doklady Akad. Nauk SSSR* **62** (1948), 21–22. Korobov và một số đồng nghiệp của ông đã phát triển lý thuyết về những dãy như vậy khá sâu rộng trong một loạt bài báo suốt những năm 1950. Các dãy phân phối đều hoàn toàn đã được nghiên cứu một cách độc lập bởi Joel N. Franklin, *Math. Comp.* **17** (1963), 28–59, trong một bài báo đặc biệt đáng chú ý bởi vì nó được lấy cảm hứng từ bài toán sinh số ngẫu nhiên. Cuốn sách *Uniform Distribution of Sequences* của L. Kuipers và H. Niederreiter (New York: Wiley, 1974) là một nguồn thông tin đầy đủ phi thường về kho tàng tài liệu toán học phong phú liên quan đến các dãy $k$-phân phối thuộc đủ mọi loại.

Tuy nhiên, chúng ta đã thấy rằng các dãy $\infty$-phân phối không nhất thiết phải đủ hỗn độn để hoàn toàn đủ tư cách là "ngẫu nhiên". Ba định nghĩa, R4, R5, và R6, đã được thiết lập ở trên để cung cấp các điều kiện bổ sung; và nói riêng, Định nghĩa R6 dường như là một cách thích hợp để định nghĩa khái niệm về một dãy ngẫu nhiên vô hạn. Đó là một phát biểu định lượng, chính xác, rất có thể trùng khớp với ý niệm trực giác về tính ngẫu nhiên thực sự.

Về mặt lịch sử, sự phát triển của các định nghĩa này chủ yếu chịu ảnh hưởng bởi cuộc tìm kiếm của R. von Mises cho một định nghĩa tốt về "xác suất". Trong *Math. Zeitschrift* **5** (1919), 52–99, von Mises đã đề xuất một định nghĩa tương tự về mặt tinh thần với Định nghĩa R5, mặc dù được phát biểu quá mạnh (giống như Định nghĩa R3 của chúng ta) đến mức không thể tồn tại bất kỳ dãy nào thỏa mãn các điều kiện đó. Nhiều người đã nhận thấy sự bất cập này, và A. H. Copeland [*Amer. J. Math.* **50** (1928), 535–552] đã đề nghị làm yếu định nghĩa của von Mises bằng cách thay thế bằng cái mà ông gọi là "các số chấp nhận được" ("admissible numbers", hay các dãy Bernoulli). Những dãy này tương đương với các dãy $[0\,..\,1)$ $\infty$-phân phối mà trong đó mọi phần tử $U_n$ đã được thay bằng 1 nếu $U_n < p$ hoặc bằng 0 nếu $U_n \ge p$, ứng với một xác suất $p$ cho trước. Như vậy Copeland về cơ bản đã đề nghị quay trở lại Định nghĩa R1. Sau đó Abraham Wald đã chỉ ra rằng không cần thiết phải làm yếu định nghĩa của von Mises một cách mạnh tay đến thế, và ông đề xuất thay thế bằng một tập hợp đếm được các quy tắc dãy con. Trong một bài báo quan trọng [*Ergebnisse eines math. Kolloquiums* **8** (Vienna: 1937), 38–72], Wald về cơ bản đã chứng minh Định lý W, mặc dù ông đã đưa ra khẳng định sai lầm rằng

<!-- [Vol. 2 | Book Page 178 | PDF Page 190] -->

dãy được xây dựng bởi Thuật toán W cũng thỏa mãn điều kiện mạnh hơn là $\Pr(U_n \in A) = \text{độ đo của } A$, với mọi tập đo được Lebesgue $A \subseteq [0\,..\,1)$. Chúng ta đã nhận xét rằng không có dãy nào có thể thỏa mãn tính chất này.

Khái niệm về "tính khả tính" ("computability") vẫn còn đang ở thời kỳ trứng nước khi Wald viết bài báo của mình, và A. Church [*Bull. Amer. Math. Soc.* **46** (1940), 130–135] đã chỉ ra cách thức bổ sung khái niệm chính xác về "thuật toán hữu hiệu" vào lý thuyết của Wald để làm cho các định nghĩa của ông hoàn toàn chặt chẽ. Sự mở rộng lên Định nghĩa R6 về cơ bản là do A. N. Kolmogorov [*Sankhyā* **A25** (1963), 369–376], người đã đề xuất Định nghĩa Q2 cho các dãy hữu hạn vào cùng thời điểm đó. Một định nghĩa khác về tính ngẫu nhiên cho các dãy hữu hạn, nằm ở đâu đó "giữa" các Định nghĩa Q1 và Q2, đã được thiết lập từ nhiều năm trước đó bởi A. S. Besicovitch [*Math. Zeitschrift* **39** (1934), 146–156].

Các công bố của Church và Kolmogorov chỉ xét các dãy nhị phân mà $\Pr(X_n = 1) = p$ với một xác suất $p$ cho trước. Cuộc thảo luận của chúng ta trong mục này tổng quát hơn một chút, vì một dãy $[0\,..\,1)$ về cơ bản đại diện cho tất cả các giá trị $p$ cùng một lúc. Định nghĩa von Mises–Wald–Church đã được tinh chỉnh theo một cách thú vị khác nữa bởi J. V. Howard, *Zeitschr. für math. Logik und Grundlagen der Math.* **21** (1975), 215–224.

Một đóng góp quan trọng khác đã được thực hiện bởi Donald W. Loveland [*Zeitschr. für math. Logik und Grundlagen der Math.* **12** (1966), 279–294], người đã thảo luận về các Định nghĩa R4, R5, R6, và một số khái niệm trung gian. Loveland đã chứng minh rằng có những dãy R5-ngẫu nhiên không thỏa mãn R4, qua đó thiết lập sự cần thiết phải có một định nghĩa mạnh hơn như R6. Thực tế, ông đã định nghĩa một hoán vị khá đơn giản $\langle f(n) \rangle$ của các số nguyên không âm, và một Thuật toán $\text{W}'$ tương tự như Thuật toán W, sao cho

$$\overline{\Pr}(U_{f(n)} \ge \tfrac{1}{2}) - \underline{\Pr}(U_{f(n)} \ge \tfrac{1}{2}) \ge \tfrac{1}{2}$$

đối với mọi dãy R5-ngẫu nhiên $\langle U_n \rangle$ được tạo ra bởi Thuật toán $\text{W}'$ khi nó được cung cấp một tập hợp vô hạn các quy tắc dãy con $\mathcal{R}_k$.

Mặc dù về mặt trực giác Định nghĩa R6 mạnh hơn nhiều so với R4, nhưng rõ ràng việc chứng minh điều này một cách chặt chẽ không phải là một vấn đề đơn giản, và trong suốt nhiều năm, việc liệu R4 có suy ra R6 hay không vẫn là một câu hỏi mở. Cuối cùng Thomas Herzog và James C. Owings, Jr., đã khám phá ra cách xây dựng một họ lớn các dãy thỏa mãn R4 nhưng không thỏa mãn R6. [Xem *Zeitschr. für math. Logik und Grundlagen der Math.* **22** (1976), 385–389.]

Kolmogorov đã viết một bài báo đầy ý nghĩa khác [*Problemy Peredači Informatsii* **1** (1965), 3–11] trong đó ông xem xét bài toán định nghĩa "lượng thông tin" của một dãy, và công trình này đã dẫn đến định nghĩa thú vị của Chaitin và Martin-Löf về các dãy ngẫu nhiên hữu hạn thông qua "tính không có quy luật". [Xem *IEEE Trans.* **IT-14** (1968), 662–664.] Những ý tưởng này cũng có thể được truy nguyên về R. J. Solomonoff, *Information and Control* **7** (1964), 1–22, 224–254; *IEEE Trans.* **IT-24** (1978), 422–432; *J. Comp. System Sci.* **55** (1997), 73–88.

Để xem một cuộc thảo luận triết học về các dãy ngẫu nhiên, hãy tham khảo K. R. Popper, *The Logic of Scientific Discovery* (London, 1959), đặc biệt là phép dựng thú vị ở các trang 162–163, vốn được ông công bố lần đầu vào năm 1934.


<!-- [Vol. 2 | Book Page 179 | PDF Page 191] -->

Những mối liên hệ sâu hơn giữa các dãy ngẫu nhiên và lý thuyết hàm đệ quy đã được khám phá bởi D. W. Loveland, *Trans. Amer. Math. Soc.* **125** (1966), 497–510. Xem thêm C.-P. Schnorr [*Zeitschr. Wahr. verw. Geb.* **14** (1969), 27–35], người đã tìm ra những mối quan hệ chặt chẽ giữa các dãy ngẫu nhiên và "các loài có độ đo không" ("species of measure zero") được định nghĩa bởi L. E. J. Brouwer vào năm 1919. Cuốn sách tiếp theo sau đó của Schnorr *Zufälligkeit und Wahrscheinlichkeit* [*Lecture Notes in Math.* **218** (Berlin: Springer, 1971)] đưa ra một khảo luận chi tiết về toàn bộ chủ đề tính ngẫu nhiên và tạo thành một tài liệu nhập môn xuất sắc cho kho tàng tài liệu nâng cao ngày càng đồ sộ về chủ đề này. Những phát triển quan trọng trong suốt hai thập kỷ tiếp theo được khảo sát trong cuốn *An Introduction to Kolmogorov Complexity and Its Applications* (Springer, 1993), của Ming Li và Paul M. B. Vitányi.

Nền tảng của lý thuyết về các dãy giả ngẫu nhiên và thông tin hữu hiệu đã được đặt bởi Manuel Blum, Silvio Micali, và Andrew Yao [*FOCS* **23** (1982), 80–91, 112–117; *SICOMP* **13** (1984), 850–864], những người đã xây dựng các dãy tường minh đầu tiên vượt qua được tất cả các phép kiểm định thống kê khả thi. Blum và Micali đã giới thiệu khái niệm về một "bit lõi cứng" ("hard-core bit"), một hàm Boole $f$ sao cho $f(x)$ và $g(x)$ dễ dàng được tính toán mặc dù $f\bigl(g^{[-1]}(x)\bigr)$ thì không; bài báo của họ là khởi nguồn của Bổ đề P4. Leonid Levin đã phát triển lý thuyết này xa hơn [*Combinatorica* **7** (1987), 357–363], sau đó ông và Oded Goldreich [*STOC* **21** (1989), 25–32] đã phân tích các thuật toán như phương pháp bình phương xáo trộn và chỉ ra rằng việc sử dụng mặt nạ tương tự cũng mang lại các bit lõi cứng trong nhiều trường hợp khác nữa. Cuối cùng Levin [*J. Symbolic Logic* **58** (1993), 1102–1103] đã tinh chỉnh các phương pháp của bài báo đó bằng cách giới thiệu và phân tích Thuật toán L.

Nhiều tác giả khác đã đóng góp cho lý thuyết này — đáng chú ý là Impagliazzo, Levin, Luby, và Håstad, những người đã chỉ ra [*STOC* **21** (1989), 12–24; **22** (1990), 395–404] rằng các dãy giả ngẫu nhiên có thể được xây dựng từ bất kỳ hàm một chiều nào — nhưng những kết quả như vậy không được khảo sát ở đây bởi vì chúng áp dụng chủ yếu cho lý thuyết độ phức tạp trừu tượng hơn là cho việc sinh số ngẫu nhiên thực tế. Những hệ quả thực tiễn của các công trình lý thuyết về tính giả ngẫu nhiên đã được khảo sát thực nghiệm lần đầu tiên bởi P. L'Ecuyer và R. Proulx, *Proc. Winter Simulation Conf.* **22** (1989), 467–476.

> *Nếu các con số không ngẫu nhiên,*  
> *thì ít nhất chúng cũng lộn xộn tứ tung.*  
> — GEORGE MARSAGLIA (1984)

## BÀI TẬP

- **1.** $[10]$ Một dãy tuần hoàn có thể phân phối đều được không?

- **2.** $[10]$ Xét dãy nhị phân tuần hoàn $0, 0, 1, 1, 0, 0, 1, 1, \dots\,$. Nó có phải là 1-phân phối không? Nó có phải là 2-phân phối không? Nó có phải là 3-phân phối không?

- **3.** $[M22]$ Hãy xây dựng một dãy tam phân tuần hoàn là 3-phân phối.

- **4.** $[HM14]$ Chứng minh rằng $\Pr\bigl(S(n) \text{ và } T(n)\bigr) + \Pr\bigl(S(n) \text{ hoặc } T(n)\bigr) = \Pr\bigl(S(n)\bigr) + \Pr\bigl(T(n)\bigr)$, với hai mệnh đề bất kỳ $S(n)$ và $T(n)$, miễn là có ít nhất ba trong số các giới hạn đó tồn tại. Ví dụ, nếu một dãy là 2-phân phối, ta sẽ tìm được rằng
  $$\Pr(u_1 \le U_n < v_1 \text{ hoặc } u_2 \le U_{n+1} < v_2) = v_1 - u_1 + v_2 - u_2 - (v_1 - u_1)(v_2 - u_2).$$

<!-- [Vol. 2 | Book Page 180 | PDF Page 192] -->

- ► **5.** $[HM22]$ Cho $U_n = \bigl(2^{\lfloor \lg(n+1) \rfloor}/3\bigr) \bmod 1$. Giá trị của $\Pr(U_n < \frac{1}{2})$ là bao nhiêu?

- **6.** $[HM23]$ Cho $S_1(n), S_2(n), \dots$ là một dãy vô hạn các mệnh đề về các sự kiện đôi một rời nhau; nghĩa là, $S_i(n)$ và $S_j(n)$ không thể đồng thời đúng nếu $i \ne j$. Giả sử rằng $\Pr\bigl(S_j(n)\bigr)$ tồn tại với mỗi $j \ge 1$. Hãy chỉ ra rằng $\underline{\Pr}\bigl(S_j(n) \text{ đúng với một số } j \ge 1 \text{ nào đó}\bigr) \ge \sum_{j \ge 1} \Pr\bigl(S_j(n)\bigr)$, và hãy đưa ra một ví dụ để chỉ ra rằng dấu bằng không nhất thiết xảy ra.

- **7.** $[HM27]$ Cho $\{S_{ij}(n)\}$ là một họ các mệnh đề sao cho $\Pr\bigl(S_{ij}(n)\bigr)$ tồn tại với mọi $i, j \ge 1$. Giả sử rằng với mọi $n > 0$, $S_{ij}(n)$ đúng với đúng một cặp số nguyên $i, j$. Nếu $\sum_{i,j \ge 1} \Pr\bigl(S_{ij}(n)\bigr) = 1$, thì có suy ra được rằng "$\Pr\bigl(S_{ij}(n) \text{ đúng với một số } j \ge 1 \text{ nào đó}\bigr)$" tồn tại với mọi $i \ge 1$, và nó bằng $\sum_{j \ge 1} \Pr\bigl(S_{ij}(n)\bigr)$ hay không?

- **8.** $[M15]$ Chứng minh (13).

- **9.** $[HM20]$ Chứng minh Bổ đề E. [*Gợi ý:* Xét $\sum_{j=1}^m (y_{jn} - \alpha)^2$.]

- ► **10.** $[HM22]$ Sự kiện $m$ là ước của $q$ đã được sử dụng ở đâu trong phép chứng minh của Định lý C?

- **11.** $[M10]$ Sử dụng Định lý C để chứng minh rằng nếu một dãy $\langle U_n \rangle$ là $\infty$-phân phối, thì dãy con $\langle U_{2n} \rangle$ cũng vậy.

- **12.** $[HM20]$ Hãy chỉ ra rằng một dãy $k$-phân phối vượt qua được "phép kiểm định cực đại của $k$ phần tử", theo nghĩa sau đây: $\Pr\bigl(u \le \max(U_n, U_{n+1}, \dots, U_{n+k-1}) < v\bigr) = v^k - u^k$.

- ► **13.** $[HM27]$ Hãy chỉ ra rằng một dãy $[0\,..\,1)$ $\infty$-phân phối vượt qua được "phép kiểm định khoảng trống" theo nghĩa sau đây: Nếu $0 \le \alpha < \beta \le 1$ và $p = \beta - \alpha$, đặt $f(0) = 0$, và với $n \ge 1$ gọi $f(n)$ là số nguyên nhỏ nhất $m > f(n - 1)$ sao cho $\alpha \le U_m < \beta$; khi đó
  $$\Pr\bigl(f(n) - f(n - 1) = k\bigr) = p(1 - p)^{k-1}.$$

- **14.** $[HM25]$ Hãy chỉ ra rằng một dãy $\infty$-phân phối vượt qua được "phép kiểm định mạch" ("run test") theo nghĩa sau đây: Nếu $f(0) = 0$ và nếu, với $n \ge 1$, $f(n)$ là số nguyên nhỏ nhất $m > f(n - 1)$ sao cho $U_{m-1} > U_m$, thì
  $$\Pr\bigl(f(n) - f(n - 1) = k\bigr) = 2k/(k + 1)! - 2(k + 1)/(k + 2)!.$$

- ► **15.** $[HM30]$ Hãy chỉ ra rằng một dãy $\infty$-phân phối vượt qua được "phép kiểm định người sưu tầm phiếu thưởng" khi chỉ có hai loại phiếu thưởng, theo nghĩa sau đây: Cho $X_1, X_2, \dots$ là một dãy nhị phân $\infty$-phân phối. Đặt $f(0) = 0$, và với $n \ge 1$ gọi $f(n)$ là số nguyên nhỏ nhất $m > f(n - 1)$ sao cho $\{X_{f(n-1)+1}, \dots, X_m\}$ là tập hợp $\{0, 1\}$. Chứng minh rằng $\Pr\bigl(f(n) - f(n - 1) = k\bigr) = 2^{1-k}$, với $k \ge 2$. (Xem bài tập 7.)

- **16.** $[HM38]$ Phép kiểm định người sưu tầm phiếu thưởng có còn đúng cho các dãy $\infty$-phân phối khi có nhiều hơn hai loại phiếu thưởng hay không? (Xem bài tập trước.)

- **17.** $[HM50]$ Nếu $r$ là một số hữu tỷ cho trước bất kỳ, Franklin đã chứng minh rằng dãy $\langle r^n \bmod 1 \rangle$ không phải là 2-phân phối. Nhưng có tồn tại số hữu tỷ $r$ nào mà dãy này phân phối đều hay không? Nói riêng, dãy này có phân phối đều khi $r = \frac{3}{2}$ hay không? [Xem K. Mahler, *Mathematika* **4** (1957), 122–124.]

- ► **18.** $[HM22]$ Chứng minh rằng nếu $U_0, U_1, \dots$ là $k$-phân phối, thì dãy $V_0, V_1, \dots,$ trong đó $V_n = \lfloor nU_n \rfloor/n$, cũng vậy.

- **19.** $[HM35]$ Xét một sự sửa đổi của Định nghĩa R4 trong đó chỉ yêu cầu các dãy con là 1-phân phối thay vì $\infty$-phân phối. Có tồn tại một dãy nào thỏa mãn định nghĩa yếu hơn này, nhưng lại không phải là $\infty$-phân phối hay không? (Định nghĩa yếu hơn có thực sự yếu hơn không?)

<!-- [Vol. 2 | Book Page 181 | PDF Page 193] -->

- ► **20.** $[HM36]$ (N. G. de Bruijn và P. Erdős.) $n$ điểm đầu tiên của bất kỳ dãy $[0\,..\,1)$ $\langle U_n \rangle$ nào có $U_0 = 0$ đều chia khoảng $[0\,..\,1)$ thành $n$ khoảng con; gọi độ dài của các khoảng con đó là $l_n^{(1)} \ge l_n^{(2)} \ge \cdots \ge l_n^{(n)}$. Rõ ràng $l_n^{(1)} \ge \frac{1}{n} \ge l_n^{(n)}$, bởi vì $l_n^{(1)} + \cdots + l_n^{(n)} = 1$. Một cách để đo mức độ đồng đều của phân phối của $\langle U_n \rangle$ là xét
  $$\overline{L} = \limsup_{n \to \infty} n l_n^{(1)} \qquad \text{và} \qquad \underline{L} = \liminf_{n \to \infty} n l_n^{(n)}.$$
  - **a)** Giá trị của $\overline{L}$ và $\underline{L}$ đối với dãy van der Corput (29) là bao nhiêu?
  - **b)** Chỉ ra rằng $l_{n+k-1}^{(1)} \ge l_n^{(k)}$ với $1 \le k \le n$. Sử dụng kết quả này để chứng minh rằng $\overline{L} \ge 1/\ln 2$.
  - **c)** Chứng minh rằng $\underline{L} \le 1/\ln 4$. [*Gợi ý:* Với mỗi $n$, có các số $a_1, \dots, a_{2n}$ sao cho $l_{2n}^{(k)} \ge l_{n+a_k}^{(n+a_k)}$ với $1 \le k \le 2n$. Hơn nữa, mỗi số nguyên $2, \dots, n$ xuất hiện nhiều nhất hai lần trong $\{a_1, \dots, a_{2n}\}$.]
  - **d)** Chỉ ra rằng dãy $\langle W_n \rangle$ được xác định bởi $W_n = \lg(2n + 1) \bmod 1$ thỏa mãn $1/\ln 2 > n l_n^{(1)} \ge n l_n^{(n)} > 1/\ln 4$ với mọi $n$; do đó nó đạt được $\overline{L}$ và $\underline{L}$ tối ưu.

- **21.** $[HM40]$ (L. H. Ramshaw.)
  - **a)** Tiếp tục bài tập trước, dãy $\langle W_n \rangle$ có phân phối đều hay không?
  - **b)** Chỉ ra rằng $\langle W_n \rangle$ là dãy $[0\,..\,1)$ duy nhất mà ta có $\sum_{j=1}^k l_n^{(j)} \le \lg(1 + k/n)$ bất cứ khi nào $1 \le k \le n$.
  - **c)** Cho $\langle f_n(l_1, \dots, l_n) \rangle$ là một dãy bất kỳ gồm các hàm liên tục trên các tập hợp gồm các bộ $n$ phần tử $\{(l_1, \dots, l_n) \mid l_1 \ge \cdots \ge l_n \text{ và } l_1 + \cdots + l_n = 1\}$, thỏa mãn hai tính chất sau đây:
    $$f_{mn}(\tfrac{1}{m} l_1, \dots, \tfrac{1}{m} l_1, \, \dots, \, \tfrac{1}{m} l_n, \dots, \tfrac{1}{m} l_n) = f_n(l_1, \dots, l_n);$$
    $$\text{nếu } \sum_{j=1}^k l_j \ge \sum_{j=1}^k l'_j \text{ với } 1 \le k \le n \quad \text{thì} \quad f_n(l_1, \dots, l_n) \ge f_n(l'_1, \dots, l'_n).$$
    [Các ví dụ là: $n l_n^{(1)}$; $-n l_n^{(n)}$; $l_n^{(1)}/l_n^{(n)}$; $n(l_n^{(1)2} + \cdots + l_n^{(n)2})$.] Đặt
    $$\overline{F} = \limsup_{n \to \infty} f_n(l_n^{(1)}, \dots, l_n^{(n)})$$
    đối với dãy $\langle W_n \rangle$. Hãy chỉ ra rằng $f_n(l_n^{(1)}, \dots, l_n^{(n)}) \le \overline{F}$ với mọi $n$, xét theo $\langle W_n \rangle$; đồng thời $\limsup_{n \to \infty} f_n(l_n^{(1)}, \dots, l_n^{(n)}) \ge \overline{F}$ xét theo mọi dãy $[0\,..\,1)$ khác.

- ► **22.** $[HM30]$ (Hermann Weyl.) Hãy chỉ ra rằng dãy $[0\,..\,1)$ $\langle U_n \rangle$ là $k$-phân phối khi và chỉ khi
  $$\lim_{N \to \infty} \frac{1}{N} \sum_{0 \le n < N} \exp\bigl(2\pi i(c_1 U_n + \cdots + c_k U_{n+k-1})\bigr) = 0$$
  với mọi bộ số nguyên $c_1, c_2, \dots, c_k$ không đồng thời bằng không.

- **23.** $[M32]$ (a) Hãy chỉ ra rằng một dãy $[0\,..\,1)$ $\langle U_n \rangle$ là $k$-phân phối khi và chỉ khi tất cả các dãy $\langle (c_1 U_n + c_2 U_{n+1} + \cdots + c_k U_{n+k-1}) \bmod 1 \rangle$ đều là 1-phân phối, bất cứ khi nào $c_1, c_2, \dots, c_k$ là các số nguyên không đồng thời bằng không. (b) Hãy chỉ ra rằng một dãy cơ số $b$ $\langle X_n \rangle$ là $k$-phân phối khi và chỉ khi tất cả các dãy $\langle (c_1 X_n + c_2 X_{n+1} + \cdots + c_k X_{n+k-1}) \bmod b \rangle$ đều là 1-phân phối, bất cứ khi nào $c_1, c_2, \dots, c_k$ là các số nguyên với $\gcd(c_1, \dots, c_k) = 1$.

- ► **24.** $[M35]$ (J. G. van der Corput.) (a) Chứng minh rằng dãy $[0\,..\,1)$ $\langle U_n \rangle$ là phân phối đều bất cứ khi nào các dãy $\langle (U_{n+k} - U_n) \bmod 1 \rangle$ là phân phối đều với mọi $k > 0$. (b) Hệ quả là $\langle (\alpha_d n^d + \cdots + \alpha_1 n + \alpha_0) \bmod 1 \rangle$ phân phối đều, khi $d > 0$ và $\alpha_d$ là số vô tỷ.

<!-- [Vol. 2 | Book Page 182 | PDF Page 194] -->

- **25.** $[HM20]$ Một dãy được gọi là một "dãy trắng" ("white sequence") nếu tất cả các tương quan nối tiếp đều bằng không; nghĩa là, nếu phương trình trong Hệ quả S đúng với *mọi* $k \ge 1$. (Theo Hệ quả S, một dãy $\infty$-phân phối là dãy trắng.) Hãy chỉ ra rằng nếu một dãy $[0\,..\,1)$ là phân phối đều, thì nó là dãy trắng khi và chỉ khi
  $$\lim_{n \to \infty} \frac{1}{n} \sum_{0 \le j < n} (U_j - \tfrac{1}{2})(U_{j+k} - \tfrac{1}{2}) = 0, \qquad \text{với mọi } k \ge 1.$$

- **26.** $[HM34]$ (J. Franklin.) Một dãy trắng, như được định nghĩa trong bài tập trước, hoàn toàn có thể không ngẫu nhiên. Cho $U_0, U_1, \dots$ là một dãy $\infty$-phân phối, và định nghĩa dãy $V_0, V_1, \dots$ như sau:
  $$\begin{aligned}
  (V_{2n-1}, V_{2n}) &= (U_{2n-1}, U_{2n}) \qquad \text{nếu } (U_{2n-1}, U_{2n}) \in G, \\
  (V_{2n-1}, V_{2n}) &= (U_{2n}, U_{2n-1}) \qquad \text{nếu } (U_{2n-1}, U_{2n}) \notin G,
  \end{aligned}$$
  trong đó $G$ là tập hợp
  $$\{(x, y) \mid x - \tfrac{1}{2} \le y \le x \text{ hoặc } x + \tfrac{1}{2} \le y\}.$$
  Hãy chỉ ra rằng (a) $V_0, V_1, \dots$ là phân phối đều và trắng; (b) $\Pr(V_n > V_{n+1}) = \frac{5}{8}$. (Điều này chỉ ra điểm yếu của phép kiểm định tương quan nối tiếp.)

- **27.** $[HM48]$ Giá trị cao nhất có thể có của $\Pr(V_n > V_{n+1})$ trong một dãy trắng, phân phối đều là bao nhiêu? (D. Coppersmith đã xây dựng một dãy như vậy đạt tới giá trị $\frac{7}{8}$.)

- ► **28.** $[HM21]$ Sử dụng dãy (11) để xây dựng một dãy $[0\,..\,1)$ là 3-phân phối, sao cho $\Pr(U_{2n} \ge \frac{1}{2}) = \frac{3}{4}$.

- **29.** $[HM34]$ Cho $X_0, X_1, \dots$ là một dãy nhị phân $(2k)$-phân phối. Hãy chỉ ra rằng
  $$\overline{\Pr}(X_{2n} = 0) \le \frac{1}{2} + \binom{2k - 1}{k} \Big/ 2^{2k}.$$

- ► **30.** $[M39]$ Hãy xây dựng một dãy nhị phân là $(2k)$-phân phối, và sao cho
  $$\Pr(X_{2n} = 0) = \frac{1}{2} + \binom{2k - 1}{k} \Big/ 2^{2k}.$$
  (Do đó bất đẳng thức trong bài tập trước là tốt nhất có thể.)

- **31.** $[M30]$ Hãy chỉ ra rằng tồn tại các dãy $[0\,..\,1)$ thỏa mãn Định nghĩa R5, thế nhưng $\nu_n/n \ge \frac{1}{2}$ với mọi $n > 0$, trong đó $\nu_n$ là số lượng các chỉ số $j < n$ sao cho $U_n < \frac{1}{2}$. (Điều này có thể được coi là một tính chất phi ngẫu nhiên của dãy.)

- **32.** $[M24]$ Cho biết $\langle X_n \rangle$ là một dãy cơ số $b$ "ngẫu nhiên" theo Định nghĩa R5, và $\mathcal{R}$ là một quy tắc dãy con tính được xác định một dãy con vô hạn $\langle X_n \rangle\mathcal{R}$, hãy chỉ ra rằng dãy con sau không những là 1-phân phối, mà nó còn là "ngẫu nhiên" theo Định nghĩa R5.

- **33.** $[HM22]$ Cho $\langle U_{r_n} \rangle$ và $\langle U_{s_n} \rangle$ là các dãy con vô hạn rời nhau của một dãy $\langle U_n \rangle$. (Như vậy, $r_0 < r_1 < r_2 < \cdots$ và $s_0 < s_1 < s_2 < \cdots$ là các dãy số nguyên tăng dần và $r_m \ne s_n$ với mọi $m, n$.) Gọi $\langle U_{t_n} \rangle$ là dãy con kết hợp, sao cho $t_0 < t_1 < t_2 < \cdots$ và tập hợp $\{t_n\} = \{r_n\} \cup \{s_n\}$. Hãy chỉ ra rằng nếu $\Pr(U_{r_n} \in A) = \Pr(U_{s_n} \in A) = p$, thì $\Pr(U_{t_n} \in A) = p$.

- ► **34.** $[M25]$ Hãy định nghĩa các quy tắc dãy con $\mathcal{R}_1, \mathcal{R}_2, \mathcal{R}_3, \dots$ sao cho Thuật toán W có thể được sử dụng cùng với các quy tắc này để đưa ra một thuật toán hữu hiệu nhằm xây dựng một dãy $[0\,..\,1)$ thỏa mãn Định nghĩa R1.

<!-- [Vol. 2 | Book Page 183 | PDF Page 195] -->

- ► **35.** $[HM35]$ (D. W. Loveland.) Hãy chỉ ra rằng nếu một dãy nhị phân $\langle X_n \rangle$ là R5-ngẫu nhiên, và nếu $\langle s_n \rangle$ là một dãy tính được bất kỳ như trong Định nghĩa R4, thì $\overline{\Pr}(X_{s_n} = 1) \ge \frac{1}{2}$ và $\underline{\Pr}(X_{s_n} = 1) \le \frac{1}{2}$.

- **36.** $[HM30]$ Cho $\langle X_n \rangle$ là một dãy nhị phân "ngẫu nhiên" theo Định nghĩa R6. Hãy chỉ ra rằng dãy $[0\,..\,1)$ $\langle U_n \rangle$ được định nghĩa theo ký hiệu nhị phân bởi sơ đồ
  $$U_0 = (0.X_0)_2, \quad U_1 = (0.X_1 X_2)_2, \quad U_2 = (0.X_3 X_4 X_5)_2, \quad U_3 = (0.X_6 X_7 X_8 X_9)_2, \quad \dots$$
  là ngẫu nhiên theo nghĩa của Định nghĩa R6.

- **37.** $[M37]$ (D. Coppersmith.) Hãy định nghĩa một dãy thỏa mãn Định nghĩa R4 nhưng không thỏa mãn Định nghĩa R5. [*Gợi ý:* Xét việc thay đổi $U_0, U_1, U_4, U_9, \dots$ trong một dãy thực sự ngẫu nhiên.]

- **38.** $[M49]$ (A. N. Kolmogorov.) Cho trước $N, n$ và $\epsilon$, số lượng nhỏ nhất các thuật toán trong một tập hợp $\mathbf{A}$ là bao nhiêu để không tồn tại bất kỳ dãy nhị phân $(n, \epsilon)$-ngẫu nhiên nào có độ dài $N$ đối với $\mathbf{A}$? (Nếu không thể đưa ra các công thức chính xác, liệu có thể tìm được các công thức tiệm cận hay không? Mục đích của bài toán này là khám phá xem cận (37) tiến gần đến mức "tốt nhất có thể" tới đâu.)

- **39.** $[HM45]$ (W. M. Schmidt.) Cho $U_n$ là một dãy $[0\,..\,1)$, và gọi $\nu_n(u)$ là số lượng các số nguyên không âm $j \le n$ sao cho $0 \le U_j < u$. Chứng minh rằng tồn tại một hằng số dương $c$ sao cho, với mọi $N$ và với mọi dãy $[0\,..\,1)$ $\langle U_n \rangle$, ta có
  $$\bigl|\nu_n(u) - un\bigr| > c \ln N$$
  với một số $n$ và $u$ nào đó thỏa mãn $0 \le n < N$, $0 \le u < 1$. (Nói cách khác, không có dãy $[0\,..\,1)$ nào có thể phân phối *quá* đều.)

- **40.** $[M28]$ Hoàn tất phép chứng minh của Bổ đề P1.

- **41.** $[M21]$ Bổ đề P2 chỉ ra sự tồn tại của một phép kiểm định dự đoán, nhưng phép chứng minh của nó dựa vào sự tồn tại của một số $k$ thích hợp mà không giải thích làm thế nào chúng ta có thể tìm ra $k$ một cách kiến tạo từ $A$. Hãy chỉ ra rằng bất kỳ thuật toán $A$ nào cũng có thể được chuyển đổi thành một thuật toán $A'$ với $T(A') \le T(A) + O(N)$ dự đoán $B_N$ từ $B_1 \dots B_{N-1}$ với xác suất ít nhất là $\frac{1}{2} + \bigl(P(A, S) - P(A, \$_N)\bigr)/N$ trên bất kỳ nguồn-$N$ đối xứng dịch $S$ nào.

- ► **42.** $[M28]$ (*Tính độc lập từng đôi.*)
  - **a)** Cho $X_1, \dots, X_n$ là các biến ngẫu nhiên có giá trị trung bình $\mu = \operatorname{E} X_j$ và phương sai $\sigma^2 = \operatorname{E} X_j^2 - (\operatorname{E} X_j)^2$ với $1 \le j \le n$. Chứng minh bất đẳng thức Chebyshev
    $$\Pr\bigl((X_1 + \cdots + X_n - n\mu)^2 \ge tn\sigma^2\bigr) \le 1/t,$$
    dưới giả thiết bổ sung rằng $\operatorname{E}(X_i X_j) = (\operatorname{E} X_i)(\operatorname{E} X_j)$ bất cứ khi nào $i \ne j$.
  - **b)** Cho $B$ là một ma trận nhị phân $k \times R$ ngẫu nhiên. Chứng minh rằng nếu $c$ và $c'$ là các véc-tơ $k$-bit khác không cố định, thì các véc-tơ $cB$ và $c'B$ là các véc-tơ $R$-bit ngẫu nhiên độc lập (modulo 2).
  - **c)** Áp dụng (a) và (b) vào việc phân tích Thuật toán L.

- **43.** $[20]$ Có vẻ như việc tìm các ước số của bất kỳ số nguyên Blum $R$-bit *cố định* $M$ nào cũng khó ngang bằng với việc tìm các ước số của một số nguyên $R$-bit *ngẫu nhiên*. Vậy tại sao Định lý P lại được phát biểu cho $M$ ngẫu nhiên thay vì $M$ cố định?

- ► **44.** $[16]$ (I. J. Good.) Một bảng chữ số ngẫu nhiên hợp lệ có thể chứa chỉ một lỗi in ấn hay không?
