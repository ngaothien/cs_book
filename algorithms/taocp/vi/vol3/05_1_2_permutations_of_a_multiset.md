<!-- [Vol. 3 | Book Page 22 | PDF Page 33] -->

## \*5.1.2. Hoán vị của một đa tập hợp

Cho đến nay chúng ta đã thảo luận về các hoán vị của một *tập hợp* các phần tử; đây chỉ là một trường hợp đặc biệt của khái niệm các hoán vị của một *đa tập hợp* (*multiset*). (Một đa tập hợp giống như một tập hợp ngoại trừ việc nó có thể có sự lặp lại của các phần tử giống hệt nhau. Một số tính chất cơ bản của đa tập hợp đã được thảo luận trong bài tập 4.6.3–19.)

Ví dụ, hãy xét đa tập hợp
$$M = \{a, a, a, b, b, c, d, d, d, d\}, \tag{1}$$
chứa $3$ phần tử $a$, $2$ phần tử $b$, $1$ phần tử $c$, và $4$ phần tử $d$. Chúng ta cũng có thể biểu thị số bội của các phần tử theo một cách khác, cụ thể là
$$M = \{3 \cdot a, \, 2 \cdot b, \, c, \, 4 \cdot d\}. \tag{2}$$
Một hoán vị\* của $M$ là một cách sắp xếp các phần tử của nó thành một hàng; chẳng hạn,
$$c \; a \; b \; d \; d \; a \; b \; d \; a \; d.$$
Từ một góc nhìn khác, chúng ta sẽ gọi đây là một xâu các chữ cái, chứa $3$ chữ $a$, $2$ chữ $b$, $1$ chữ $c$, và $4$ chữ $d$.

Có thể có bao nhiêu hoán vị của $M$? Nếu chúng ta xem các phần tử của $M$ là phân biệt, bằng cách gắn chỉ số dưới cho chúng thành $a_1$, $a_2$, $a_3$, $b_1$, $b_2$, $c_1$, $d_1$, $d_2$, $d_3$, $d_4$,

---
\* Đôi khi được gọi đùa là một "permatution".

<!-- [Vol. 3 | Book Page 23 | PDF Page 34] -->
thì chúng ta sẽ có $10! = 3{,}628{,}800$ hoán vị, nhưng nhiều hoán vị trong số đó thực chất sẽ trùng nhau khi chúng ta xóa bỏ các chỉ số dưới. Trên thực tế, mỗi hoán vị của $M$ sẽ xuất hiện đúng $3!\,2!\,1!\,4! = 288$ lần, vì chúng ta có thể bắt đầu với bất kỳ hoán vị nào của $M$ rồi gắn chỉ số dưới cho các chữ $a$ theo $3!$ cách, cho các chữ $b$ (một cách độc lập) theo $2!$ cách, cho chữ $c$ theo $1$ cách, và cho các chữ $d$ theo $4!$ cách. Do đó số lượng thực sự các hoán vị của $M$ là
$$\frac{10!}{3!\,2!\,1!\,4!} = 12{,}600.$$
Tổng quát, bằng cùng lập luận này chúng ta có thể thấy rằng số lượng các hoán vị của bất kỳ đa tập hợp nào chính là hệ số đa thức (multinomial coefficient)
$$\binom{n}{n_1, n_2, \dots} = \frac{n!}{n_1!\,n_2!\dots}, \tag{3}$$
trong đó $n_1$ là số lượng phần tử thuộc loại thứ nhất, $n_2$ là số lượng phần tử thuộc loại thứ hai, v.v., và $n = n_1 + n_2 + \dots$ là tổng số phần tử.

Số lượng các hoán vị của một tập hợp đã được biết đến từ hơn $1500$ năm trước. Cuốn *Sách Sáng thế* bằng tiếng Do Thái (*Book of Creation*, khoảng năm 400 Công nguyên), tác phẩm văn học cổ xưa nhất của thuyết thần bí triết học Do Thái, đã đưa ra các giá trị chính xác của bảy giai thừa đầu tiên, sau đó nói rằng "Hãy tiếp tục và tính những gì miệng không thể diễn tả và tai không thể nghe thấu." [*Sefer Yetzirah*, cuối Chương 4. Xem Solomon Gandz, *Studies in Hebrew Astronomy and Mathematics* (New York: Ktav, 1970), 494–496; Aryeh Kaplan, *Sefer Yetzirah* (York Beach, Maine: Samuel Weiser, 1993).] Đây là phép đếm hoán vị đầu tiên được biết đến trong lịch sử. Phép đếm thứ hai xuất hiện trong tác phẩm kinh điển Ấn Độ *Anuyogadvāra-sutra* (khoảng năm 500), quy tắc 97, đưa ra công thức
$$6 \times 5 \times 4 \times 3 \times 2 \times 1 - 2$$
cho số lượng các hoán vị của sáu phần tử không nằm theo thứ tự tăng dần cũng không nằm theo thứ tự giảm dần. [Xem G. Chakravarti, *Bull. Calcutta Math. Soc.* **24** (1932), 79–88. *Anuyogadvāra-sutra* là một trong những cuốn sách nằm trong kinh điển của Kỳ Na giáo (Jainism), một giáo phái phát triển thịnh vượng ở Ấn Độ.]

Công thức tương ứng cho các hoán vị của các đa tập hợp dường như xuất hiện lần đầu tiên trong cuốn *Lílávatí* của Bháscara Áchárya (khoảng năm 1150), các mục 270–271. Bháscara đã phát biểu quy tắc này khá ngắn gọn, và chỉ minh họa nó bằng hai ví dụ đơn giản $\{2, 2, 1, 1\}$ và $\{4, 8, 5, 5, 5\}$. Do đó không phải tất cả các bản dịch tiếng Anh của tác phẩm này đều phát biểu quy tắc một cách chính xác, mặc dù hầu như không có gì phải nghi ngờ về việc Bháscara hiểu rõ điều ông đang nói. Ông còn đi tiếp để đưa ra công thức thú vị
$$\frac{(4 + 8 + 5 + 5 + 5) \times 120 \times 11111}{5 \times 6}$$
cho tổng của $20$ số $48555 + 45855 + \dots\,$.

Quy tắc đúng để đếm các hoán vị khi chỉ có một phần tử lặp lại đã được tìm ra một cách độc lập bởi học giả Dòng Tên người Đức Athanasius Kircher trong bộ khảo luận đồ sộ của ông về âm nhạc [*Musurgia Universalis* **2** (Rome: 1650), 5–7.] Kircher quan tâm đến số lượng các giai điệu có thể được tạo ra từ

<!-- [Vol. 3 | Book Page 24 | PDF Page 35] -->
một tập hợp các nốt nhạc cho trước, nên ông đã nghĩ ra cái mà ông gọi là "số học âm nhạc" ("musarithmetic"). Ở các trang 18–21 trong khảo luận của mình, ông đã đưa ra chính xác số lượng các hoán vị của đa tập hợp $\{m \cdot C, \, n \cdot D\}$ với một vài giá trị của $m$ và $n$, mặc dù ông không tiết lộ phương pháp tính toán của mình ngoại trừ khi $n = 1$.

Quy tắc tổng quát (3) sau đó xuất hiện trong cuốn *Elémens de Mathématiques* (Paris: 1675), 351–352 của Jean Prestet, một trong những trình bày đầu tiên về toán học tổ hợp được viết ở thế giới phương Tây. Prestet đã phát biểu quy tắc một cách chính xác cho một đa tập hợp tổng quát, nhưng chỉ minh họa nó trong trường hợp đơn giản $\{a, a, b, b, c, c\}$. Ông đã chỉ rõ rằng việc chia cho *tổng* các giai thừa, điều mà ông coi là sự tổng quát hóa tự nhiên của quy tắc Kircher, không hoạt động đúng. Vài năm sau, cuốn *Discourse of Combinations* (Oxford: 1685), Chương 2 của John Wallis (được xuất bản cùng với cuốn *Treatise of Algebra* của ông) đã đưa ra một cuộc thảo luận rõ ràng hơn và chi tiết hơn đôi chút về quy tắc này.

Vào năm 1965, Dominique Foata đã giới thiệu một ý tưởng tài tình được gọi là "tích xen kẽ" ("intercalation product"), giúp mở rộng nhiều kết quả đã biết về các hoán vị thông thường sang trường hợp tổng quát của các hoán vị đa tập hợp. [Xem *Publ. Inst. Statistique*, Univ. Paris, **14** (1965), 81–241; xem thêm *Lecture Notes in Math.* **85** (Springer, 1969).] Giả sử rằng các phần tử của một đa tập hợp đã được sắp thứ tự tuyến tính theo một cách nào đó, chúng ta có thể xét một *ký hiệu hai dòng* (*two-line notation*) chẳng hạn như
$$\begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix}, \tag{4}$$
trong đó dòng trên chứa các phần tử của $M$ được sắp xếp theo thứ tự không giảm và dòng dưới là chính hoán vị đó. *Tích xen kẽ* $\alpha \top \beta$ của hai hoán vị đa tập hợp $\alpha$ và $\beta$ thu được bằng cách (a) biểu diễn $\alpha$ và $\beta$ dưới ký hiệu hai dòng, (b) đặt hai biểu diễn hai dòng này cạnh nhau, và (c) sắp xếp các cột theo thứ tự không giảm của dòng trên. Việc sắp xếp được quy định là ổn định, theo nghĩa là thứ tự từ trái sang phải của các phần tử ở dòng dưới được bảo toàn khi các phần tử tương ứng ở dòng trên bằng nhau. Ví dụ, $c\;a\;d\;a\;b \top b\;d\;d\;a\;d = c\;a\;b\;d\;d\;a\;b\;d\;a\;d$, vì
$$\begin{pmatrix} a & a & b & c & d \\ c & a & d & a & b \end{pmatrix} \top \begin{pmatrix} a & b & d & d & d \\ b & d & d & a & d \end{pmatrix} = \begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix}. \tag{5}$$

Dễ thấy rằng tích xen kẽ có tính kết hợp:
$$(\alpha \top \beta) \top \gamma = \alpha \top (\beta \top \gamma); \tag{6}$$
nó cũng thỏa mãn hai luật giản ước:
$$\begin{aligned}
\pi \top \alpha = \pi \top \beta \qquad &\text{kéo theo} \qquad \alpha = \beta, \\
\alpha \top \pi = \beta \top \pi \qquad &\text{kéo theo} \qquad \alpha = \beta.
\end{aligned} \tag{7}$$
Có một phần tử đơn vị,
$$\alpha \top \epsilon = \epsilon \top \alpha = \alpha, \tag{8}$$

<!-- [Vol. 3 | Book Page 25 | PDF Page 36] -->
trong đó $\epsilon$ là hoán vị rỗng, "cách sắp xếp" của tập hợp rỗng. Mặc dù luật giao hoán không đúng trong trường hợp tổng quát (xem bài tập 2), chúng ta vẫn có
$$\alpha \top \beta = \beta \top \alpha \qquad \text{nếu $\alpha$ và $\beta$ không có chữ cái chung nào.} \tag{9}$$

Theo một cách tương tự, chúng ta có thể mở rộng khái niệm *chu trình* (*cycles*) trong các hoán vị sang các trường hợp mà các phần tử được lặp lại; ta đặt
$$(x_1 \quad x_2 \quad \dots \quad x_n) \tag{10}$$
đại diện cho hoán vị thu được ở dạng hai dòng bằng cách sắp xếp các cột của
$$\begin{pmatrix} x_1 & x_2 & \dots & x_n \\ x_2 & x_3 & \dots & x_1 \end{pmatrix} \tag{11}$$
theo các phần tử ở dòng trên của chúng một cách ổn định. Ví dụ, ta có
$$(d \; b \; d \; d \; a \; c \; a \; a \; b \; d) = \begin{pmatrix} d & b & d & d & a & c & a & a & b & d \\ b & d & d & a & c & a & a & b & d & d \end{pmatrix} = \begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix},$$
vì vậy hoán vị (4) thực chất là một chu trình. Chúng ta có thể diễn đạt chu trình này bằng lời bằng cách nói điều gì đó như "$d$ biến thành $b$ biến thành $d$ biến thành $d$ biến thành $\dots$ biến thành $d$ rồi quay vòng lại." Lưu ý rằng các chu trình tổng quát này không chia sẻ tất cả các tính chất của các chu trình thông thường; $(x_1\,x_2\dots x_n)$ không phải lúc nào cũng giống như $(x_2\dots x_n\,x_1)$.

Trong Mục 1.3.3, chúng ta đã nhận xét rằng mọi hoán vị của một tập hợp đều có một biểu diễn duy nhất (sai khác thứ tự các thừa số) dưới dạng tích của các chu trình rời nhau, trong đó "tích" của các hoán vị được định nghĩa bởi một luật hợp thành. Dễ thấy rằng *tích của các chu trình rời nhau hoàn toàn trùng với tích xen kẽ của chúng*; điều này gợi ý rằng chúng ta có thể tổng quát hóa các kết quả trước đó, thu được một biểu diễn duy nhất (theo một nghĩa nào đó) cho bất kỳ hoán vị nào của một đa tập hợp, dưới dạng tích xen kẽ của các chu trình. Trên thực tế, có ít nhất hai cách tự nhiên để làm điều này, mỗi cách đều có những ứng dụng quan trọng.

Phương trình (5) chỉ ra một cách để phân tích $c\;a\;b\;d\;d\;a\;b\;d\;a\;d$ thành tích xen kẽ của các hoán vị ngắn hơn; chúng ta hãy xét bài toán tổng quát là tìm tất cả các cách phân tích $\pi = \alpha \top \beta$ của một hoán vị cho trước $\pi$. Sẽ rất hữu ích nếu xét một hoán vị cụ thể, chẳng hạn như
$$\pi = \begin{pmatrix} a & a & b & b & b & b & c & c & c & d & d & d & d & d \\ d & b & c & b & c & a & c & d & a & d & d & b & b & d \end{pmatrix}, \tag{12}$$
khi chúng ta khảo sát bài toán phân tích nhân tử này.

Nếu chúng ta có thể viết hoán vị $\pi$ này dưới dạng $\alpha \top \beta$, trong đó $\alpha$ chứa chữ cái $a$ ít nhất một lần, thì chữ $a$ ngoài cùng bên trái ở dòng trên trong ký hiệu hai dòng của $\alpha$ phải xuất hiện phía trên chữ cái $d$, vì vậy $\alpha$ cũng phải chứa ít nhất một lần xuất hiện của chữ cái $d$. Nếu bây giờ chúng ta nhìn vào chữ $d$ ngoài cùng bên trái ở dòng trên của $\alpha$, ta thấy theo cùng cách đó rằng nó phải xuất hiện phía trên chữ cái $d$, nên $\alpha$ phải chứa ít nhất *hai* chữ $d$. Nhìn vào chữ $d$ thứ hai, ta thấy rằng $\alpha$ cũng chứa ít nhất một chữ $b$. Chúng ta đã suy luận ra kết quả từng phần
$$\alpha = \begin{pmatrix} a & & b & & d & d & \\ d & \dots & & \dots & d & b & \dots \end{pmatrix} \tag{13}$$

<!-- [Vol. 3 | Book Page 26 | PDF Page 37] -->
chỉ dựa trên giả thiết duy nhất rằng $\alpha$ là một nhân tử bên trái của $\pi$ có chứa chữ cái $a$. Tiếp tục theo cùng cách như vậy, ta thấy rằng chữ $b$ ở dòng trên của (13) phải xuất hiện phía trên chữ cái $c$, v.v. Cuối cùng quá trình này sẽ đi tới gặp lại chữ cái $a$, và chúng ta có thể đồng nhất chữ $a$ này với chữ $a$ đầu tiên nếu ta chọn làm như vậy. Lập luận mà chúng ta vừa thực hiện về cơ bản chứng minh rằng bất kỳ nhân tử bên trái $\alpha$ nào của (12) có chứa chữ cái $a$ đều có dạng $(d\;d\;b\;c\;d\;b\;b\;c\;a) \top \alpha'$, với một hoán vị $\alpha'$ nào đó. (Việc viết chữ $a$ ở cuối chu trình, thay vì ở đầu, sẽ thuận tiện hơn; điều này được phép vì chỉ có một chữ $a$.) Tương tự, nếu chúng ta đã giả sử rằng $\alpha$ chứa chữ cái $b$, thì chúng ta sẽ suy ra được rằng $\alpha = (c\;d\;d\;b) \top \alpha''$ với một $\alpha''$ nào đó.

Tổng quát, lập luận này chỉ ra rằng, nếu ta có bất kỳ cách phân tích nhân tử $\alpha \top \beta = \pi$ nào, trong đó $\alpha$ chứa một chữ cái cho trước $y$, thì có đúng một chu trình có dạng
$$(x_1 \; \dots \; x_n \; y), \qquad n \ge 0, \qquad x_1, \dots, x_n \ne y, \tag{14}$$
*là một nhân tử bên trái của $\alpha$.* Chu trình này dễ dàng được xác định khi biết $\pi$ và $y$; nó là nhân tử bên trái ngắn nhất của $\pi$ có chứa chữ cái $y$. Một trong những hệ quả của nhận xét này là định lý sau đây:

**Định lý A.** *Cho các phần tử của đa tập hợp $M$ được sắp thứ tự tuyến tính bởi quan hệ "$<$". Mọi hoán vị $\pi$ của $M$ đều có một biểu diễn duy nhất dưới dạng tích xen kẽ*
$$\pi = (x_{11}\dots x_{1n_1}y_1) \top (x_{21}\dots x_{2n_2}y_2) \top \dots \top (x_{t1}\dots x_{tn_t}y_t), \qquad t \ge 0, \tag{15}$$
*trong đó hai điều kiện sau đây được thỏa mãn:*
$$y_1 \le y_2 \le \dots \le y_t \qquad \text{và} \qquad y_i < x_{ij} \quad \text{với } 1 \le j \le n_i, \; 1 \le i \le t. \tag{16}$$
(Nói cách khác, phần tử cuối cùng trong mỗi chu trình nhỏ hơn mọi phần tử khác trong chu trình đó, và dãy gồm các phần tử cuối cùng nằm theo thứ tự không giảm.)

*Chứng minh.* Nếu $\pi = \epsilon$, ta thu được một cách phân tích như vậy bằng cách đặt $t = 0$. Ngược lại, ta gọi $y_1$ là phần tử nhỏ nhất được hoán vị; và ta xác định $(x_{11}\dots x_{1n_1}y_1)$, nhân tử bên trái ngắn nhất của $\pi$ có chứa $y_1$, giống như trong ví dụ ở trên. Bây giờ $\pi = (x_{11} \; \dots \; x_{1n_1} \; y_1) \top \rho$ với một hoán vị $\rho$ nào đó; bằng quy nạp theo độ dài, ta có thể viết
$$\rho = (x_{21} \; \dots \; x_{2n_2} \; y_2) \top \dots \top (x_{t1} \; \dots \; x_{tn_t} \; y_t), \qquad t \ge 1,$$
trong đó (16) được thỏa mãn. Điều này chứng minh sự tồn tại của một cách phân tích nhân tử như vậy.

Ngược lại, để chứng minh rằng biểu diễn (15) thỏa mãn (16) là duy nhất, rõ ràng $t = 0$ khi và chỉ khi $\pi$ là hoán vị rỗng $\epsilon$. Khi $t > 0$, (16) ngụ ý rằng $y_1$ là phần tử nhỏ nhất được hoán vị, và $(x_{11} \; \dots \; x_{1n_1} \; y_1)$ là nhân tử bên trái ngắn nhất có chứa $y_1$. Do đó $(x_{11} \; \dots \; x_{1n_1} \; y_1)$ được xác định duy nhất; theo luật giản ước (7) và quy nạp, biểu diễn đó là duy nhất. $\blacksquare$

Ví dụ, cách phân tích "chính tắc" ("canonical" factorization) của (12), thỏa mãn các điều kiện đã cho, là
$$(d\;d\;b\;c\;d\;b\;b\;c\;a) \top (b\;a) \top (c\;d\;b) \top (d), \tag{17}$$
nếu $a < b < c < d$.

<!-- [Vol. 3 | Book Page 27 | PDF Page 38] -->
Điều quan trọng cần lưu ý là thực chất chúng ta có thể bỏ các dấu ngoặc đơn và các ký hiệu $\top$ trong biểu diễn này mà không gây ra sự nhập nhằng nào! Mỗi chu trình kết thúc ngay sau lần xuất hiện đầu tiên của phần tử nhỏ nhất trong số các phần tử còn lại. Vì vậy phép dựng này liên kết hoán vị
$$\pi' = d \; d \; b \; c \; d \; b \; b \; c \; a \; b \; a \; c \; d \; b \; d$$
với hoán vị ban đầu
$$\pi = d \; b \; c \; b \; c \; a \; c \; d \; a \; d \; d \; b \; b \; b \; d.$$
Bất cứ khi nào biểu diễn hai dòng của $\pi$ có một cột thuộc dạng $\begin{smallmatrix} y \\ x \end{smallmatrix}$, trong đó $x < y$, thì hoán vị liên kết $\pi'$ có một cặp phần tử kề nhau tương ứng $\dots y\,x \dots\,$. Như vậy hoán vị ví dụ $\pi$ của chúng ta có ba cột thuộc dạng $\begin{smallmatrix} d \\ b \end{smallmatrix}$, và $\pi'$ có ba lần xuất hiện của cặp $d\,b$. Tổng quát, phép dựng này thiết lập định lý đáng chú ý sau đây:

**Định lý B.** *Cho $M$ là một đa tập hợp. Có một sự tương ứng một-một giữa các hoán vị của $M$ sao cho, nếu $\pi$ tương ứng với $\pi'$, các điều kiện sau đây được thỏa mãn:*
- *a) Phần tử ngoài cùng bên trái của $\pi'$ bằng phần tử ngoài cùng bên trái của $\pi$.*
- *b) Với mọi cặp phần tử được hoán vị $(x, y)$ thỏa mãn $x < y$, số lần xuất hiện của cột $\begin{smallmatrix} y \\ x \end{smallmatrix}$ trong ký hiệu hai dòng của $\pi$ bằng số lần $x$ có ngay trước nó là $y$ trong $\pi'$.* $\blacksquare$

Khi $M$ là một tập hợp, đây về cơ bản chính là "sự tương ứng khác thường" ("unusual correspondence") mà chúng ta đã thảo luận ở gần cuối Mục 1.3.3, với những thay đổi không quan trọng. Kết quả tổng quát hơn trong Định lý B khá hữu ích để đếm các loại hoán vị đặc biệt, vì chúng ta thường có thể giải quyết một bài toán dựa trên một ràng buộc hai dòng dễ dàng hơn so với bài toán tương đương dựa trên một ràng buộc cặp kề nhau.

P. A. MacMahon đã xét các bài toán thuộc dạng này trong cuốn sách phi thường của ông *Combinatory Analysis* **1** (Cambridge Univ. Press, 1915), 168–186. Ông đã đưa ra một phép chứng minh kiến tạo cho Định lý B trong trường hợp đặc biệt khi $M$ chỉ chứa hai loại phần tử khác nhau, chẳng hạn $a$ và $b$; phép dựng của ông cho trường hợp này về cơ bản giống hệt như phép dựng được đưa ra ở đây, mặc dù ông đã diễn đạt nó theo cách hoàn toàn khác. Đối với trường hợp có ba phần tử khác nhau $a$, $b$, $c$, MacMahon đã đưa ra một phép chứng minh phi kiến tạo phức tạp cho Định lý B; trường hợp tổng quát được chứng minh kiến tạo lần đầu tiên bởi Foata [*Comptes Rendus Acad. Sci.* Paris **258** (1964), 1672–1675].

Để lấy một ví dụ không tầm thường của Định lý B, chúng ta hãy tìm số lượng các xâu gồm các chữ cái $a$, $b$, $c$ chứa đúng
$$\begin{aligned}
A \quad &\text{lần xuất hiện của chữ cái $a$;} \\
B \quad &\text{lần xuất hiện của chữ cái $b$;} \\
C \quad &\text{lần xuất hiện của chữ cái $c$;} \\
k \quad &\text{lần xuất hiện của cặp chữ cái kề nhau $ca$;} \\
l \quad &\text{lần xuất hiện của cặp chữ cái kề nhau $cb$;} \\
m \quad &\text{lần xuất hiện của cặp chữ cái kề nhau $ba$.}
\end{aligned} \tag{18}$$

<!-- [Vol. 3 | Book Page 28 | PDF Page 39] -->
Định lý cho chúng ta biết rằng con số này bằng đúng số lượng các mảng hai dòng có dạng
$$\begin{array}{c}
\overbrace{\begin{matrix} a & \dots & a \end{matrix}}^{A} \quad \overbrace{\begin{matrix} b & \dots & b \end{matrix}}^{B} \quad \overbrace{\begin{matrix} c & \dots & c \end{matrix}}^{C} \\
\left(\!\! \begin{array}{c}
\underbrace{\begin{matrix} \phantom{a} & \phantom{\dots} & \phantom{a} \\ \sqcup & \dots & \sqcup \end{matrix}}_{A-k-m\text{ chữ $a$}} \quad
\underbrace{\begin{matrix} \phantom{b} & \phantom{\dots} & \phantom{b} \\ \sqcup & \dots & \sqcup \end{matrix}}_{m\text{ chữ $a$}} \quad
\underbrace{\begin{matrix} \phantom{c} & \phantom{\dots} & \phantom{c} \\ \sqcup & \dots & \sqcup \end{matrix}}_{k\text{ chữ $a$}}
\end{array} \!\!\right) \\
\underbrace{\phantom{\begin{matrix} a & \dots & a \end{matrix} \quad \begin{matrix} b & \dots & b \end{matrix}}}_{B-l\text{ chữ $b$}} \quad
\underbrace{\phantom{\begin{matrix} c & \dots & c \end{matrix}}}_{l\text{ chữ $b$}} \\
\underbrace{\phantom{\begin{matrix} a & \dots & a \end{matrix} \quad \begin{matrix} b & \dots & b \end{matrix} \quad \begin{matrix} c & \dots & c \end{matrix}}}_{C\text{ chữ $c$}}
\end{array} \tag{19}$$

Các chữ $a$ có thể được đặt vào dòng thứ hai theo
$$\binom{A}{A - k - m}\binom{B}{m}\binom{C}{k} \qquad \text{cách;}$$
sau đó các chữ $b$ có thể được đặt vào các vị trí còn lại theo
$$\binom{B + k}{B - l}\binom{C - k}{l} \qquad \text{cách.}$$
Những vị trí vẫn còn trống bắt buộc phải được điền bằng các chữ $c$; do đó số lượng cần tìm là
$$\binom{A}{A - k - m}\binom{B}{m}\binom{C}{k}\binom{B + k}{B - l}\binom{C - k}{l}. \tag{20}$$

Hãy quay trở lại câu hỏi tìm tất cả các cách phân tích nhân tử của một hoán vị cho trước. Liệu có thứ gì gọi là một hoán vị "nguyên tố" ("prime" permutation), tức là một hoán vị không có các nhân tử xen kẽ nào ngoài chính nó và $\epsilon$ hay không? Cuộc thảo luận ngay trước Định lý A dẫn chúng ta nhanh chóng đến kết luận rằng *một hoán vị là nguyên tố khi và chỉ khi nó là một chu trình không có các phần tử lặp lại.* Bởi vì nếu nó là một chu trình như vậy, lập luận của chúng ta chứng minh rằng không có nhân tử bên trái nào ngoại trừ $\epsilon$ và chính chu trình đó. Còn nếu một hoán vị chứa một phần tử lặp lại $y$, nó sẽ có một nhân tử bên trái dạng chu trình không tầm thường mà trong đó $y$ chỉ xuất hiện một lần.

Một hoán vị không nguyên tố có thể được phân tích thành các mảnh ngày càng nhỏ hơn cho đến khi nó được biểu diễn dưới dạng một tích của các hoán vị nguyên tố. Hơn nữa, chúng ta có thể chỉ ra rằng sự phân tích nhân tử đó là duy nhất, nếu ta bỏ qua thứ tự của các nhân tử giao hoán được với nhau:

**Định lý C.** *Mọi hoán vị của một đa tập hợp đều có thể được viết dưới dạng một tích*
$$\sigma_1 \top \sigma_2 \top \dots \top \sigma_t, \qquad t \ge 0, \tag{21}$$
*trong đó mỗi $\sigma_j$ là một chu trình không có các phần tử lặp lại. Biểu diễn này là duy nhất, theo nghĩa là hai biểu diễn bất kỳ như vậy của cùng một hoán vị có thể được biến đổi qua lại lẫn nhau bằng cách liên tiếp đổi chỗ các cặp chu trình rời nhau kề nhau.*

<!-- [Vol. 3 | Book Page 29 | PDF Page 40] -->
Thuật ngữ "các chu trình rời nhau" có nghĩa là các chu trình không có phần tử chung nào. Để lấy ví dụ cho định lý này, chúng ta có thể kiểm chứng rằng hoán vị
$$\begin{pmatrix} a & a & b & b & c & c & d \\ b & a & a & c & d & b & c \end{pmatrix}$$
có đúng năm cách phân tích thành các nhân tử nguyên tố, cụ thể là
$$\begin{aligned}
(a\;b) \top (a) \top (c\;d) \top (b\;c) &= (a\;b) \top (c\;d) \top (a) \top (b\;c) \\
&= (a\;b) \top (c\;d) \top (b\;c) \top (a) \\
&= (c\;d) \top (a\;b) \top (b\;c) \top (a) \\
&= (c\;d) \top (a\;b) \top (a) \top (b\;c).
\end{aligned} \tag{22}$$

*Chứng minh.* Chúng ta phải chỉ ra rằng tính chất duy nhất đã phát biểu là đúng. Bằng quy nạp theo độ dài của hoán vị, chỉ cần chứng minh rằng nếu $\rho$ và $\sigma$ là hai chu trình khác nhau không có các phần tử lặp lại, và nếu
$$\rho \top \alpha = \sigma \top \beta,$$
thì $\rho$ và $\sigma$ rời nhau, và
$$\alpha = \sigma \top \theta, \qquad \beta = \rho \top \theta,$$
với một hoán vị $\theta$ nào đó.

Nếu $y$ là một phần tử bất kỳ của chu trình $\rho$, thì mọi nhân tử bên trái của $\sigma \top \beta$ có chứa phần tử $y$ đều phải nhận $\rho$ làm một nhân tử bên trái. Vì vậy nếu $\rho$ và $\sigma$ có một phần tử chung, thì $\sigma$ là một bội của $\rho$; do đó $\sigma = \rho$ (vì chúng là các phần tử nguyên tố), mâu thuẫn với giả thiết của chúng ta. Do đó chu trình chứa $y$, vì không có phần tử chung nào với $\sigma$, nên phải là một nhân tử bên trái của $\beta$. Phép chứng minh được hoàn tất bằng cách sử dụng luật giản ước (7). $\blacksquare$

Để lấy ví dụ cho Định lý C, chúng ta hãy xét các hoán vị của đa tập hợp $M = \{A \cdot a, \, B \cdot b, \, C \cdot c\}$ bao gồm $A$ chữ $a$, $B$ chữ $b$, và $C$ chữ $c$. Gọi $N(A, B, C, m)$ là số lượng các hoán vị của $M$ mà biểu diễn hai dòng của chúng *không* chứa bất kỳ cột nào thuộc các dạng $\begin{smallmatrix} a \\ a \end{smallmatrix}$, $\begin{smallmatrix} b \\ b \end{smallmatrix}$, $\begin{smallmatrix} c \\ c \end{smallmatrix}$, và chứa đúng $m$ cột thuộc dạng $\begin{smallmatrix} a \\ b \end{smallmatrix}$. Từ đó suy ra rằng có đúng $A - m$ cột thuộc dạng $\begin{smallmatrix} a \\ c \end{smallmatrix}$, $B - m$ cột thuộc dạng $\begin{smallmatrix} c \\ b \end{smallmatrix}$, $C - B + m$ cột thuộc dạng $\begin{smallmatrix} c \\ a \end{smallmatrix}$, $C - A + m$ cột thuộc dạng $\begin{smallmatrix} b \\ c \end{smallmatrix}$, và $A + B - C - m$ cột thuộc dạng $\begin{smallmatrix} b \\ a \end{smallmatrix}$. Do đó
$$N(A, B, C, m) = \binom{A}{m}\binom{B}{C - A + m}\binom{C}{B - m}. \tag{23}$$

Định lý C cho chúng ta biết rằng ta có thể đếm các hoán vị này theo một cách khác: Vì các cột thuộc dạng $\begin{smallmatrix} a \\ a \end{smallmatrix}$, $\begin{smallmatrix} b \\ b \end{smallmatrix}$, $\begin{smallmatrix} c \\ c \end{smallmatrix}$ bị loại trừ, nên các nhân tử nguyên tố duy nhất có thể có của hoán vị là
$$(a\;b), \qquad (a\;c), \qquad (b\;c), \qquad (a\;b\;c), \qquad (a\;c\;b). \tag{24}$$
Mỗi cặp trong số các chu trình này đều có ít nhất một chữ cái chung, vì vậy sự phân tích thành các nhân tử nguyên tố là hoàn toàn duy nhất. Nếu chu trình $(a\;b\;c)$ xuất hiện $k$ lần trong phân tích nhân tử, thì các giả thiết trước đó của chúng ta ngụ ý rằng $(a\;b)$ xuất hiện $m - k$ lần,

<!-- [Vol. 3 | Book Page 30 | PDF Page 41] -->
$(b\;c)$ xuất hiện $C - A + m - k$ lần, $(a\;c)$ xuất hiện $C - B + m - k$ lần, và $(a\;c\;b)$ xuất hiện $A + B - C - 2m + k$ lần. Do đó $N(A, B, C, m)$ là số lượng các hoán vị của các chu trình này (một hệ số đa thức), lấy tổng theo $k$:
$$\begin{aligned}
N(A, B, C, m) \\
&= \sum_k \frac{(C + m - k)!}{(m - k)!\,(C - A + m - k)!\,(C - B + m - k)!\,k!\,(A + B - C - 2m + k)!} \\
&= \sum_k \binom{m}{k}\binom{A}{m}\binom{A - m}{C - B + m - k}\binom{C + m - k}{A}.
\end{aligned} \tag{25}$$
So sánh biểu thức này với (23), ta thấy rằng đồng nhất thức sau đây phải đúng:
$$\sum_k \binom{m}{k}\binom{A - m}{C - B + m - k}\binom{C + m - k}{A} = \binom{B}{C - A + m}\binom{C}{B - m}. \tag{26}$$
Hóa ra đây chính là đồng nhất thức mà chúng ta đã gặp trong bài tập 1.2.6–31, cụ thể là
$$\sum_j \binom{M - R + S}{j}\binom{N + R - S}{N - j}\binom{R + j}{M + N} = \binom{R}{M}\binom{S}{N}, \tag{27}$$
với $M = A + B - C - m$, $N = C - B + m$, $R = B$, $S = C$, và $j = C - B + m - k$.

Tương tự, chúng ta có thể đếm số lượng các hoán vị của $\{A \cdot a, \, B \cdot b, \, C \cdot c, \, D \cdot d\}$ sao cho số lượng các cột thuộc các loại khác nhau được chỉ định như sau:
$$\begin{array}{lcccccccc}
\text{Loại} & a & a & b & b & c & c & d & d \\[-3pt]
\text{cột:} & d & b & a & c & b & d & a & c \\[4pt]
\text{Tần suất:} & r & A - r & q & B - q & B - A + r & D - r & A - q & D - A + q
\end{array} \tag{28}$$
(Ở đây $A + C = B + D$.) Khi đó các chu trình có thể xuất hiện trong một phân tích nhân tử nguyên tố của những hoán vị như vậy là
$$\begin{array}{lcccccc}
\text{Chu trình:} & (a\;b) & (b\;c) & (c\;d) & (d\;a) & (a\;b\;c\;d) & (d\;c\;b\;a) \\[4pt]
\text{Tần suất:} & A - r - s & B - q - s & D - r - s & A - q - s & s & q - A + r + s
\end{array} \tag{29}$$
với một số $s$ nào đó (xem bài tập 12). Trong trường hợp này, hai chu trình $(a\;b)$ và $(c\;d)$ giao hoán với nhau, và $(b\;c)$ cùng $(d\;a)$ cũng vậy, nên chúng ta phải đếm số lượng các phân tích nhân tử nguyên tố phân biệt. Hóa ra (xem bài tập 10) luôn có một phân tích nhân tử duy nhất sao cho không có $(c\;d)$ nào có ngay sau nó là $(a\;b)$, và không có $(d\;a)$ nào có ngay sau nó là $(b\;c)$. Do đó theo kết quả của bài tập 13, ta có
$$\begin{aligned}
\sum_{s, t} \binom{B}{t}\binom{A - q - s}{A - r - s - t}\binom{B + D - r - s - t}{B - q - s} \qquad\qquad\qquad\qquad\qquad\qquad \\
\times \frac{D!}{(D - r - s)!\,(A - q - s)!\,s!\,(q - A + r + s)!} \qquad\qquad \\
= \binom{A}{r}\binom{B + D - A}{D - r}\binom{B}{q}\binom{D}{A - q}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 31 | PDF Page 42] -->
Đặt thừa số chung $\binom{D}{A - q}$ ra ngoài ở cả hai vế và rút gọn nhẹ các giai thừa sẽ để lại cho chúng ta đồng nhất thức năm tham số trông khá phức tạp:
$$\begin{aligned}
\sum_{s, t} \binom{B}{t}\binom{A - r - t}{s}\binom{B + D - r - s - t}{D + q - r - t}\binom{D - A + q}{D - r - s}\binom{A - q}{r + t - q} \qquad\qquad \\
= \binom{A}{r}\binom{B + D - A}{D - r}\binom{B}{q}.
\end{aligned} \tag{30}$$
Tổng theo $s$ có thể được thực hiện bằng cách sử dụng (27), và tổng thu được theo $t$ dễ dàng được tính giá trị; vì vậy, sau ngần ấy công sức, chúng ta đã không đủ may mắn để khám phá ra bất kỳ đồng nhất thức nào mà chúng ta chưa biết cách suy ra từ trước. Nhưng ít nhất chúng ta đã học được cách đếm những loại hoán vị nhất định, theo hai cách khác nhau, và những kỹ thuật đếm này là sự rèn luyện tốt cho các bài toán nằm ở phía trước.

### BÀI TẬP

**1.** $[M05]$ *Đúng hay sai:* Cho $M_1$ và $M_2$ là các đa tập hợp. Nếu $\alpha$ là một hoán vị của $M_1$ và $\beta$ là một hoán vị của $M_2$, thì $\alpha \top \beta$ là một hoán vị của $M_1 \cup M_2$.

**2.** $[10]$ Tích xen kẽ của $c\;a\;d\;a\;b$ và $b\;d\;d\;a\;d$ được tính trong (5); hãy tìm tích xen kẽ $b\;d\;d\;a\;d \top c\;a\;d\;a\;b$ thu được khi đổi chỗ hai nhân tử đó.

**3.** $[M13]$ Mệnh đề đảo của (9) có đúng không? Nói cách khác, nếu $\alpha$ và $\beta$ giao hoán với nhau dưới phép nhân xen kẽ, chúng có bắt buộc phải không có chữ cái chung nào hay không?

**4.** $[M11]$ Phân tích nhân tử chính tắc của (12), theo nghĩa của Định lý A, được cho trong (17) khi $a < b < c < d$. Hãy tìm phân tích nhân tử chính tắc tương ứng khi $d < c < b < a$.

**5.** $[M23]$ Điều kiện (b) của Định lý B đòi hỏi $x < y$; chuyện gì sẽ xảy ra nếu chúng ta làm yếu quan hệ này thành $x \le y$?

**6.** $[M15]$ Có bao nhiêu xâu chứa đúng $m$ chữ $a$, $n$ chữ $b$, và không có chữ cái nào khác, sao cho có đúng $k$ chữ $a$ có ngay trước nó là một chữ $b$?

**7.** $[M21]$ Có bao nhiêu xâu trên các chữ cái $a$, $b$, $c$ thỏa mãn các điều kiện (18) bắt đầu bằng chữ cái $a$? bằng chữ cái $b$? bằng chữ cái $c$?

▶ **8.** $[20]$ Hãy tìm tất cả các cách phân tích (12) thành hai nhân tử $\alpha \top \beta$.

**9.** $[33]$ Hãy viết các chương trình máy tính thực hiện việc phân tích một hoán vị đa tập hợp cho trước thành các dạng được đề cập trong các Định lý A và C.

▶ **10.** $[M30]$ *Đúng hay sai:* Mặc dù sự phân tích thành các nhân tử nguyên tố không hoàn toàn duy nhất, theo Định lý C, chúng ta có thể đảm bảo tính duy nhất theo cách sau đây: "Có một thứ tự tuyến tính $\prec$ trên tập hợp các hoán vị nguyên tố sao cho mọi hoán vị của một đa tập hợp đều có một phân tích duy nhất $\sigma_1 \top \sigma_2 \top \dots \top \sigma_n$ thành các nhân tử nguyên tố thỏa mãn điều kiện $\sigma_i \preceq \sigma_{i+1}$ bất cứ khi nào $\sigma_i$ giao hoán với $\sigma_{i+1}$, với $1 \le i < n$."

▶ **11.** $[M26]$ Cho $\sigma_1, \sigma_2, \dots, \sigma_t$ là các chu trình không có phần tử lặp lại. Định nghĩa một thứ tự bộ phận $\prec$ trên $t$ đối tượng $\{x_1, \dots, x_t\}$ bằng cách nói rằng $x_i \prec x_j$ nếu $i < j$ và $\sigma_i$ có ít nhất một chữ cái chung với $\sigma_j$. Hãy chứng minh mối liên hệ sau đây giữa Định lý C và khái niệm sắp xếp tôpô (Mục 2.2.3): *Số lượng các phân tích nhân tử nguyên tố phân biệt của $\sigma_1 \top \sigma_2 \top \dots \top \sigma_t$ bằng số cách sắp xếp tôpô thứ tự bộ phận đã cho.* (Ví dụ, tương ứng với (22) ta thấy rằng có năm cách để sắp xếp tôpô thứ tự $x_1 \prec x_2$, $x_3 \prec x_4$, $x_1 \prec x_4$.) Ngược lại, khi cho trước bất kỳ thứ tự bộ phận nào trên $t$ phần tử, đều tồn tại một tập hợp các chu trình $\{\sigma_1, \sigma_2, \dots, \sigma_t\}$ xác định nó theo cách đã nêu.

<!-- [Vol. 3 | Book Page 32 | PDF Page 43] -->
**12.** $[M16]$ Hãy chỉ ra rằng (29) là một hệ quả của các giả thiết trong (28).

**13.** $[M21]$ Chứng minh rằng số lượng các hoán vị của đa tập hợp
$$\{A \cdot a, \, B \cdot b, \, C \cdot c, \, D \cdot d, \, E \cdot e, \, F \cdot f\}$$
không chứa bất kỳ lần xuất hiện nào của các cặp chữ cái kề nhau $ca$ và $db$ là
$$\sum_t \binom{D}{A - t}\binom{A + B + E + F}{t}\binom{A + B + C + E + F - t}{B}\binom{C + D + E + F}{C, D, E, F}.$$

**14.** $[M30]$ Một cách để định nghĩa nghịch đảo $\pi^-$ của một hoán vị tổng quát $\pi$, được gợi ý bởi các định nghĩa khác trong mục này, là đổi chỗ hai dòng trong biểu diễn hai dòng của $\pi$ rồi sau đó thực hiện một phép sắp xếp ổn định trên các cột để đưa dòng trên cùng về thứ tự không giảm. Ví dụ, nếu $a < b < c < d$, định nghĩa này ngụ ý rằng nghịch đảo của $c\;a\;b\;d\;d\;a\;b\;d\;a\;d$ là $a\;c\;d\;a\;d\;a\;b\;b\;d\;d$.

Hãy khám phá các tính chất của phép lấy nghịch đảo này; chẳng hạn, nó có mối quan hệ đơn giản nào với tích xen kẽ hay không? Chúng ta có thể đếm số lượng các hoán vị sao cho $\pi = \pi^-$ hay không?

▶ **15.** $[M25]$ Chứng minh rằng hoán vị $a_1 \dots a_n$ của đa tập hợp
$$\{n_1 \cdot x_1, \, n_2 \cdot x_2, \dots, n_m \cdot x_m\},$$
trong đó $x_1 < x_2 < \dots < x_m$ và $n_1 + n_2 + \dots + n_m = n$, là một chu trình khi và chỉ khi đồ thị có hướng với các đỉnh $\{x_1, x_2, \dots, x_m\}$ và các cung đi từ $x_j$ đến $a_{n_1 + \dots + n_j}$ chứa đúng một chu trình có hướng. Trong trường hợp sau, số cách để biểu diễn hoán vị đó ở dạng chu trình bằng độ dài của chu trình có hướng đó. Ví dụ, đồ thị có hướng tương ứng với

![Đồ thị có hướng trong Bài tập 15](../../assets/vol3/fig_5_1_2_ex15.png)

và hai cách để biểu diễn hoán vị dưới dạng một chu trình là $(b\;a\;d\;d\;c\;a\;c\;a\;b\;c)$ và $(c\;a\;d\;d\;c\;a\;c\;b\;a\;b)$.

**16.** $[M35]$ Chúng ta đã tìm được hàm sinh cho *các nghịch thế* của các hoán vị trong mục trước, công thức 5.1.1–(8), trong trường hợp đặc biệt khi một tập hợp được hoán vị. Hãy chỉ ra rằng, một cách tổng quát, nếu một *đa tập hợp* được hoán vị, thì hàm sinh cho các nghịch thế của $\{n_1 \cdot x_1, n_2 \cdot x_2, \dots\}$ là "hệ số đa thức-$z$" ("$z$-multinomial coefficient")
$$\binom{n}{n_1, n_2, \dots}_{\!z} = \frac{n!_z}{n_1!_z \, n_2!_z \dots}, \qquad \text{trong đó} \quad m!_z = \prod_{k=1}^m (1 + z + \dots + z^{k-1}).$$
[Hãy so sánh với (3) và với định nghĩa của các hệ số nhị thức-$z$ trong công thức 1.2.6–(40).]

**17.** $[M24]$ Hãy tìm giá trị trung bình và độ lệch chuẩn của số lượng nghịch thế trong một hoán vị ngẫu nhiên của một đa tập hợp cho trước, bằng cách sử dụng hàm sinh tìm được trong bài tập 16.

**18.** $[M30]$ (P. A. MacMahon.) *Chỉ số* của một hoán vị $a_1\,a_2\dots a_n$ đã được định nghĩa trong mục trước; và chúng ta đã chứng minh rằng số lượng các hoán vị của một tập hợp cho trước có một chỉ số $k$ cho trước bằng đúng số lượng các hoán vị có $k$ nghịch thế. Kết quả tương tự có còn đúng đối với các hoán vị của một đa tập hợp cho trước hay không?

<!-- [Vol. 3 | Book Page 33 | PDF Page 44] -->
**19.** $[HM28]$ Định nghĩa *hàm Möbius* $\mu(\pi)$ của một hoán vị $\pi$ bằng $0$ nếu $\pi$ chứa các phần tử lặp lại, ngược lại bằng $(-1)^k$ nếu $\pi$ là tích của $k$ nhân tử nguyên tố. (Hãy so sánh với định nghĩa của hàm Möbius thông thường, bài tập 4.5.2–10.)
- a) Chứng minh rằng nếu $\pi \ne \epsilon$, ta có
$$\sum \mu(\lambda) = 0,$$
lấy tổng trên tất cả các hoán vị $\lambda$ là nhân tử bên trái của $\pi$ (cụ thể là mọi $\lambda$ sao cho $\pi = \lambda \top \rho$ với một $\rho$ nào đó).
- b) Cho biết $x_1 < x_2 < \dots < x_m$ và $\pi = x_{j_1}\,x_{j_2}\dots x_{j_n}$, trong đó $1 \le j_k \le m$ với $1 \le k \le n$, hãy chứng minh rằng
$$\mu(\pi) = (-1)^n \epsilon(i_1\,i_2\dots i_n), \qquad \text{trong đó} \quad \epsilon(i_1\,i_2\dots i_n) = \operatorname{sign} \prod_{1 \le j < k \le n} (i_k - i_j).$$

▶ **20.** $[HM33]$ (D. Foata.) Cho $(a_{ij})$ là một ma trận bất kỳ gồm các số thực. Theo ký hiệu của bài tập 19(b), định nghĩa $\nu(\pi) = a_{i_1 j_1}\dots a_{i_n j_n}$, trong đó ký hiệu hai dòng cho $\pi$ là
$$\begin{pmatrix} x_{i_1} & x_{i_2} & \dots & x_{i_n} \\ x_{j_1} & x_{j_2} & \dots & x_{j_n} \end{pmatrix}.$$
Hàm này rất hữu ích trong việc tính toán các hàm sinh cho các hoán vị của một đa tập hợp, bởi vì $\sum \nu(\pi)$, lấy tổng trên tất cả các hoán vị $\pi$ của đa tập hợp
$$\{n_1 \cdot x_1, \dots, n_m \cdot x_m\},$$
sẽ là hàm sinh cho số lượng các hoán vị thỏa mãn những hạn chế nhất định. Ví dụ, nếu ta lấy $a_{ij} = z$ khi $i = j$, và $a_{ij} = 1$ khi $i \ne j$, thì $\sum \nu(\pi)$ là hàm sinh cho số lượng các "điểm bất động" ("fixed points" — các cột mà ở đó phần tử ở dòng trên và dòng dưới bằng nhau). Để nghiên cứu $\sum \nu(\pi)$ cho tất cả các đa tập hợp cùng một lúc, chúng ta xét hàm
$$G = \sum \pi \nu(\pi)$$
lấy tổng trên mọi $\pi$ thuộc tập hợp $\{x_1, \dots, x_m\}^*$ gồm tất cả các hoán vị của các đa tập hợp liên quan đến các phần tử $x_1, \dots, x_m$, và ta nhìn vào hệ số của $x_1^{n_1}\dots x_m^{n_m}$ trong $G$.

Trong công thức này của $G$, chúng ta đang xem $\pi$ như tích của các biến $x$. Ví dụ, khi $m = 2$ ta có
$$\begin{aligned}
G &= 1 + x_1\nu(x_1) + x_2\nu(x_2) + x_1 x_1\nu(x_1 x_1) + x_1 x_2\nu(x_1 x_2) + x_2 x_1\nu(x_2 x_1) + x_2 x_2\nu(x_2 x_2) + \dots \\
&= 1 + x_1 a_{11} + x_2 a_{22} + x_1^2 a_{11}^2 + x_1 x_2 a_{11} a_{22} + x_1 x_2 a_{21} a_{12} + x_2^2 a_{22}^2 + \dots\,.
\end{aligned}$$
Như vậy hệ số của $x_1^{n_1}\dots x_m^{n_m}$ trong $G$ là $\sum \nu(\pi)$ lấy tổng trên tất cả các hoán vị $\pi$ của $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$. Không khó để thấy rằng hệ số này cũng chính là hệ số của $x_1^{n_1}\dots x_m^{n_m}$ trong biểu thức
$$(a_{11}x_1 + \dots + a_{1m}x_m)^{n_1}(a_{21}x_1 + \dots + a_{2m}x_m)^{n_2} \dots (a_{m1}x_1 + \dots + a_{mm}x_m)^{n_m}.$$

Mục đích của bài tập này là chứng minh cái mà P. A. MacMahon gọi là "Định lý Chủ" ("Master Theorem") trong cuốn *Combinatory Analysis* **1** (1915), Mục 3 của ông, cụ thể là công thức
$$G = 1/D, \quad \text{trong đó} \quad D = \det \begin{pmatrix} 1 - a_{11}x_1 & -a_{12}x_2 & \dots & -a_{1m}x_m \\ -a_{21}x_1 & 1 - a_{22}x_2 & & -a_{2m}x_m \\ \vdots & & & \vdots \\ -a_{m1}x_1 & -a_{m2}x_2 & \dots & 1 - a_{mm}x_m \end{pmatrix}.$$

<!-- [Vol. 3 | Book Page 34 | PDF Page 45] -->
Ví dụ, nếu $a_{ij} = 1$ với mọi $i$ và $j$, công thức này cho
$$G = 1/\bigl(1 - (x_1 + x_2 + \dots + x_m)\bigr),$$
và hệ số của $x_1^{n_1}\dots x_m^{n_m}$ hóa ra bằng $(n_1 + \dots + n_m)!/n_1!\dots n_m!$, đúng như nó phải thế. Để chứng minh Định lý Chủ, hãy chỉ ra rằng
- a) $\nu(\pi \top \rho) = \nu(\pi)\nu(\rho)$;
- b) $D = \sum \pi \mu(\pi)\nu(\pi)$, theo ký hiệu của bài tập 19, lấy tổng trên tất cả các hoán vị $\pi$ trong $\{x_1, \dots, x_m\}^*$;
- c) do đó $D \cdot G = 1$.

**21.** $[M21]$ Cho trước $n_1, \dots, n_m$, và $d \ge 0$, có bao nhiêu hoán vị $a_1\,a_2\dots a_n$ của đa tập hợp $\{n_1 \cdot 1, \dots, n_m \cdot m\}$ thỏa mãn $a_{j+1} \ge a_j - d$ với $1 \le j < n = n_1 + \dots + n_m$?

**22.** $[M30]$ Gọi $P(x_1^{n_1}\dots x_m^{n_m})$ là tập hợp tất cả các hoán vị khả dĩ của đa tập hợp $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$, và gọi $P_0(x_0^{n_0}x_1^{n_1}\dots x_m^{n_m})$ là tập con của $P(x_0^{n_0}x_1^{n_1}\dots x_m^{n_m})$ mà trong đó $n_0$ phần tử đầu tiên đều $\ne x_0$.
- a) Cho trước một số $t$ với $1 \le t < m$, hãy tìm một sự tương ứng một-một giữa $P(1^{n_1}\dots m^{n_m})$ và tập hợp tất cả các cặp hoán vị có thứ tự thuộc tương ứng về $P_0(0^k 1^{n_1}\dots t^{n_t})$ và $P_0(0^k (t+1)^{n_{t+1}}\dots m^{n_m})$, với một số $k \ge 0$ nào đó. [*Gợi ý:* Với mỗi $\pi = a_1\dots a_n \in P(1^{n_1}\dots m^{n_m})$, gọi $l(\pi)$ là hoán vị thu được bằng cách thay thế $t + 1, \dots, m$ bằng $0$ và xóa tất cả các số $0$ ở $n_{t+1} + \dots + n_m$ vị trí cuối cùng; tương tự, gọi $r(\pi)$ là hoán vị thu được bằng cách thay thế $1, \dots, t$ bằng $0$ và xóa tất cả các số $0$ ở $n_1 + \dots + n_t$ vị trí đầu tiên.]
- b) Chứng minh rằng số lượng các hoán vị của $P_0(0^{n_0} 1^{n_1}\dots m^{n_m})$ mà dạng hai dòng của chúng có $p_j$ cột $\begin{smallmatrix} 0 \\ j \end{smallmatrix}$ và $q_j$ cột $\begin{smallmatrix} j \\ 0 \end{smallmatrix}$ là
$$\frac{\bigl|P(x_1^{p_1}\dots x_m^{p_m} y_1^{n_1-p_1}\dots y_m^{n_m-p_m})\bigr|\,\bigl|P(x_1^{q_1}\dots x_m^{q_m} y_1^{n_1-q_1}\dots y_m^{n_m-q_m})\bigr|}{\bigl|P_0(0^{n_0} 1^{n_1}\dots m^{n_m})\bigr|}.$$
- c) Cho $w_1, \dots, w_m, z_1, \dots, z_m$ là các số phức nằm trên đường tròn đơn vị. Định nghĩa trọng số $w(\pi)$ của một hoán vị $\pi \in P(1^{n_1}\dots m^{n_m})$ là tích trọng số của các cột của nó ở dạng hai dòng, trong đó trọng số của cột $\begin{smallmatrix} j \\ k \end{smallmatrix}$ là $w_j/w_k$ nếu $j$ và $k$ cùng $\le t$ hoặc cùng $> t$, ngược lại trọng số đó là $z_j/z_k$. Chứng minh rằng tổng của $w(\pi)$ trên mọi $\pi \in P(1^{n_1}\dots m^{n_m})$ là
$$\sum_{k \ge 0} \frac{k!^2 (n_{\le t} - k)!\,(n_{> t} - k)!}{n_1!\dots n_m!} \left| \sum \binom{n_1}{p_1}\dots \binom{n_m}{p_m} \left(\frac{w_1}{z_1}\right)^{p_1} \dots \left(\frac{w_m}{z_m}\right)^{p_m} \right|^2,$$
trong đó $n_{\le t}$ là $n_1 + \dots + n_t$, $n_{> t}$ là $n_{t+1} + \dots + n_m$, và tổng bên trong được lấy trên tất cả các bộ $(p_1, \dots, p_m)$ sao cho $p_{\le t} = p_{> t} = k$.

**23.** $[M23]$ Một sợi ADN (DNA) có thể được coi như một từ trên một bảng chữ cái gồm bốn chữ cái. Giả sử chúng ta sao chép một sợi ADN và bẻ gãy nó hoàn toàn thành các bazơ một chữ cái, sau đó tái tổ hợp các bazơ đó một cách ngẫu nhiên. Nếu sợi thu được được đặt cạnh sợi ban đầu, hãy chứng minh rằng số lượng các vị trí mà tại đó chúng khác nhau có khả năng là một số chẵn cao hơn là một số lẻ. [*Gợi ý:* Áp dụng bài tập trước.]

**24.** $[27]$ Xét một quan hệ bất kỳ $R$ có thể xảy ra giữa hai cặp chữ cái không có thứ tự; nếu $\{w, x\}R\{y, z\}$ ta nói rằng $\{w, x\}$ *bảo toàn* $\{y, z\}$, ngược lại $\{w, x\}$ *dịch chuyển* $\{y, z\}$.

Phép toán *chuyển vị* $\begin{smallmatrix} w & x \\ y & z \end{smallmatrix}$ đối với $R$ thay thế $\begin{smallmatrix} w & x \\ y & z \end{smallmatrix}$ bằng $\begin{smallmatrix} x & w \\ y & z \end{smallmatrix}$ hoặc $\begin{smallmatrix} x & w \\ z & y \end{smallmatrix}$, tùy theo việc cặp $\{w, x\}$ bảo toàn hay dịch chuyển cặp $\{y, z\}$, giả sử rằng $w \ne x$ và $y \ne z$; nếu $w = x$ hoặc $y = z$ thì phép chuyển vị luôn tạo ra $\begin{smallmatrix} x & w \\ z & y \end{smallmatrix}$.

<!-- [Vol. 3 | Book Page 35 | PDF Page 46] -->
Phép toán *sắp xếp* một mảng hai dòng $\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr)$ đối với $R$ liên tục tìm phần tử $x_j$ lớn nhất sao cho $x_j > x_{j+1}$ và chuyển vị hai cột $j$ và $j + 1$, cho đến khi cuối cùng đạt được $x_1 \le \dots \le x_n$. (Chúng ta không yêu cầu $y_1 \dots y_n$ phải là một hoán vị của $x_1 \dots x_n$.)
- a) Cho trước $\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr)$, hãy chứng minh rằng với mọi $x \in \{x_1, \dots, x_n\}$ tồn tại duy nhất một $y \in \{y_1, \dots, y_n\}$ sao cho $\operatorname{sort}\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr) = \operatorname{sort}\bigl(\begin{smallmatrix} x & x'_2 & \dots & x'_n \\ y & y'_2 & \dots & y'_n \end{smallmatrix}\bigr)$ với các phần tử $x'_2, y'_2, \dots, x'_n, y'_n$ nào đó.
- b) Gọi $\bigl(\begin{smallmatrix} w_1 & \dots & w_k \\ y_1 & \dots & y_k \end{smallmatrix}\bigr) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl(\begin{smallmatrix} x_1 & \dots & x_l \\ z_1 & \dots & z_l \end{smallmatrix}\bigr)$ là kết quả của việc sắp xếp $\bigl(\begin{smallmatrix} w_1 & \dots & w_k & x_1 & \dots & x_l \\ y_1 & \dots & y_k & z_1 & \dots & z_l \end{smallmatrix}\bigr)$ đối với $R$. Ví dụ, nếu $R$ luôn đúng, $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ chỉ đơn giản là phép ghép cạnh nhau; nếu $R$ luôn sai, $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ là tích xen kẽ $\top$. Hãy tổng quát hóa Định lý A bằng cách chứng minh rằng mọi hoán vị $\pi$ của một đa tập hợp $M$ đều có một biểu diễn duy nhất thuộc dạng
$$\pi = (x_{11}\dots x_{1n_1}\,y_1) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl((x_{21}\dots x_{2n_2}\,y_2) \mathbin{\text{\textcircled{\scriptsize$R$}}} \dots \mathbin{\text{\textcircled{\scriptsize$R$}}} (x_{t1}\dots x_{tn_t}\,y_t)\bigr)$$
thỏa mãn (16), nếu ta định nghĩa lại ký hiệu chu trình bằng cách cho (11) đại diện cho $(x_2 \dots x_n\,x_1)$ thay vì $(x_1\,x_2 \dots x_n)$. Ví dụ, giả sử $\{w, x\}R\{y, z\}$ có nghĩa là $w$, $x$, $y$, và $z$ đôi một phân biệt; khi đó hóa ra cách phân tích nhân tử của (12) tương tự với (17) là
$$(d\,d\,b\,c\,a) \mathbin{\text{\textcircled{\scriptsize$R$}}} \Bigl((c\,b\,b\,a) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl((c\,d\,b) \mathbin{\text{\textcircled{\scriptsize$R$}}} ((d\,b) \mathbin{\text{\textcircled{\scriptsize$R$}}} (d))\bigr)\Bigr).$$
(Phép toán $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ không phải lúc nào cũng tuân theo luật kết hợp; các dấu ngoặc đơn trong phân tích nhân tử tổng quát hóa phải được lồng nhau từ phải sang trái.)
