<!-- [Vol. 2 | Book Page 284 | PDF Page 296] -->

### \*4.3.2. Số học môđun

Một phương án thú vị khác để thực hiện số học trên các số nguyên lớn là dựa trên một số nguyên lý đơn giản của lý thuyết số. Ý tưởng là sử dụng một vài *môđun* (moduli) $m_1, m_2, \dots, m_r$ không chứa ước số chung nào, và làm việc gián tiếp với các *thặng dư* (residues) $u \bmod m_1$, $u \bmod m_2$, $\dots$, $u \bmod m_r$ thay vì làm việc trực tiếp với số $u$.

Để thuận tiện về mặt ký hiệu trong suốt phần này, đặt

$$u_1 = u \bmod m_1, \qquad u_2 = u \bmod m_2, \qquad \dots, \qquad u_r = u \bmod m_r. \tag{1}$$

Rất dễ tính $(u_1, u_2, \dots, u_r)$ từ một số nguyên $u$ bằng phép chia; và điều quan trọng cần lưu ý là không có thông tin nào bị mất trong quá trình này (nếu

<!-- [Vol. 2 | Book Page 285 | PDF Page 297] -->

$u$ không quá lớn), vì chúng ta có thể tính lại $u$ từ $(u_1, u_2, \dots, u_r)$. Ví dụ, nếu $0 \le u < v \le 1000$, không thể có chuyện $(u \bmod 7, u \bmod 11, u \bmod 13)$ bằng $(v \bmod 7, v \bmod 11, v \bmod 13)$. Đây là hệ quả của "Định lý số dư Trung Hoa" được phát biểu dưới đây.

Do đó, chúng ta có thể coi $(u_1, u_2, \dots, u_r)$ như một kiểu biểu diễn máy tính nội bộ mới, một "biểu diễn môđun" (modular representation), của số nguyên $u$.

Những ưu điểm của biểu diễn môđun là phép cộng, phép trừ và phép nhân rất đơn giản:

$$\begin{aligned}
(u_1, \dots, u_r) + (v_1, \dots, v_r) &= \bigl((u_1 + v_1) \bmod m_1,\, \dots,\, (u_r + v_r) \bmod m_r\bigr), \tag{2} \\[2pt]
(u_1, \dots, u_r) - (v_1, \dots, v_r) &= \bigl((u_1 - v_1) \bmod m_1,\, \dots,\, (u_r - v_r) \bmod m_r\bigr), \tag{3} \\[2pt]
(u_1, \dots, u_r) \times (v_1, \dots, v_r) &= \bigl((u_1 \times v_1) \bmod m_1,\, \dots,\, (u_r \times v_r) \bmod m_r\bigr). \tag{4}
\end{aligned}$$

Chẳng hạn, để suy ra $(4)$, chúng ta cần chỉ ra rằng

$$uv \bmod m_j = (u \bmod m_j)(v \bmod m_j) \bmod m_j$$

với mỗi môđun $m_j$. Nhưng đây là một sự kiện cơ bản của lý thuyết số sơ cấp: $x \bmod m_j = y \bmod m_j$ khi và chỉ khi $x \equiv y \pmod{m_j}$; hơn nữa nếu $x \equiv x'$ và $y \equiv y'$, thì $xy \equiv x'y' \pmod{m_j}$; do đó $(u \bmod m_j)(v \bmod m_j) \equiv uv \pmod{m_j}$.

Nhược điểm chính của biểu diễn môđun là chúng ta không thể dễ dàng kiểm tra xem $(u_1, \dots, u_r)$ có lớn hơn $(v_1, \dots, v_r)$ hay không. Cũng rất khó kiểm tra xem liệu tràn số (overflow) có xảy ra do kết quả của một phép cộng, phép trừ hoặc phép nhân hay không, và thậm chí còn khó hơn nữa để thực hiện phép chia. Khi các phép toán như vậy được yêu cầu thường xuyên kết hợp với phép cộng, phép trừ và phép nhân, việc sử dụng số học môđun chỉ có thể được biện minh nếu có sẵn các phương tiện chuyển đổi nhanh chóng vào và ra khỏi biểu diễn môđun. Do đó, việc chuyển đổi giữa ký hiệu môđun và ký hiệu theo vị trí là một trong những chủ đề chính mà chúng ta quan tâm trong phần này.

Các quá trình cộng, trừ và nhân sử dụng $(2)$, $(3)$, và $(4)$ được gọi là số học thặng dư (residue arithmetic) hay *số học môđun* (modular arithmetic). Phạm vi các số có thể được xử lý bởi số học môđun bằng $m = m_1 m_2 \dots m_r$, tích của các môđun; và nếu mỗi $m_j$ gần bằng kích thước từ máy tính của chúng ta thì chúng ta có thể xử lý các số $n$ chữ số khi $r \approx n$. Do đó, chúng ta thấy rằng lượng thời gian cần thiết để cộng, trừ hoặc nhân các số $n$ chữ số bằng số học môđun về cơ bản tỷ lệ thuận với $n$ (không tính thời gian chuyển đổi vào và ra khỏi biểu diễn môđun). Điều này hoàn toàn không phải là lợi thế khi xét phép cộng và phép trừ, nhưng nó có thể là một lợi thế đáng kể đối với phép nhân vì phương pháp thông thường của Mục 4.3.1 đòi hỏi thời gian thực thi tỷ lệ với $n^2$.

Hơn nữa, trên một máy tính cho phép nhiều phép toán diễn ra đồng thời, số học môđun có thể là một lợi thế đáng kể ngay cả đối với phép cộng và phép trừ; các phép toán đối với các môđun khác nhau đều có thể được thực hiện cùng một lúc, vì vậy chúng ta đạt được sự gia tăng đáng kể về tốc độ. Kiểu giảm thời gian thực thi tương tự không thể đạt được bằng các kỹ thuật thông thường

<!-- [Vol. 2 | Book Page 286 | PDF Page 298] -->

đã thảo luận trong phần trước, vì phải xét đến sự lan truyền số nhớ (carry propagation). Có lẽ một ngày nào đó các máy tính song song cao sẽ làm cho các phép toán đồng thời trở nên phổ biến, để số học môđun sẽ có tầm quan trọng đáng kể trong các phép tính "thời gian thực" khi cần một câu trả lời nhanh cho một bài toán đơn lẻ đòi hỏi độ chính xác cao. (Với các máy tính song song cao, thường tốt hơn là chạy $k$ chương trình *riêng biệt* đồng thời, thay vì chạy một chương trình *đơn lẻ* nhanh gấp $k$ lần, vì phương án sau phức tạp hơn nhưng không tận dụng máy hiệu quả hơn. Các phép tính "thời gian thực" là những ngoại lệ làm cho tính song song vốn có của số học môđun trở nên có ý nghĩa hơn.)

Bây giờ chúng ta hãy xem xét sự kiện cơ bản làm nền tảng cho biểu diễn môđun của các số:

**Định lý C** (*Định lý số dư Trung Hoa*). *Gọi $m_1, m_2, \dots, m_r$ là các số nguyên dương nguyên tố cùng nhau từng đôi một; nghĩa là,*

$$m_j \perp m_k \qquad \text{khi } j \ne k. \tag{5}$$

*Đặt $m = m_1 m_2 \dots m_r$, và gọi $a, u_1, u_2, \dots, u_r$ là các số nguyên. Khi đó có đúng một số nguyên $u$ thỏa mãn các điều kiện*

$$a \le u < a + m, \qquad \text{và} \qquad u \equiv u_j \pmod{m_j} \quad \text{với } 1 \le j \le r. \tag{6}$$

*Chứng minh.* Nếu $u \equiv v \pmod{m_j}$ với $1 \le j \le r$, thì $u - v$ là bội của $m_j$ với mọi $j$, vì vậy $(5)$ kéo theo rằng $u - v$ là bội của $m = m_1 m_2 \dots m_r$. Lập luận này chỉ ra rằng có *nhiều nhất* một nghiệm của $(6)$. Để hoàn tất chứng minh, bây giờ chúng ta phải chỉ ra sự tồn tại của *ít nhất* một nghiệm, và điều này có thể được thực hiện theo hai cách đơn giản:

**Phương pháp 1** (Chứng minh "không kiến thiết"). Khi $u$ chạy qua $m$ giá trị phân biệt $a \le u < a + m$, các bộ $r$ phần tử $(u \bmod m_1, \dots, u \bmod m_r)$ cũng phải chạy qua $m$ giá trị phân biệt, vì $(6)$ có nhiều nhất một nghiệm. Nhưng có đúng $m_1 m_2 \dots m_r$ bộ $r$ phần tử khả dĩ $(v_1, \dots, v_r)$ sao cho $0 \le v_j < m_j$. Do đó mỗi bộ $r$ phần tử phải xuất hiện đúng một lần, và phải có một giá trị nào đó của $u$ mà tại đó $(u \bmod m_1, \dots, u \bmod m_r) = (u_1, \dots, u_r)$.

**Phương pháp 2** (Chứng minh "kiến thiết"). Chúng ta có thể tìm các số $M_j$ với $1 \le j \le r$ sao cho

$$M_j \equiv 1 \pmod{m_j} \qquad \text{và} \qquad M_j \equiv 0 \pmod{m_k} \quad \text{với } k \ne j. \tag{7}$$

Điều này suy ra từ việc $(5)$ kéo theo $m_j$ và $m/m_j$ là nguyên tố cùng nhau, vì vậy chúng ta có thể lấy

$$M_j = (m/m_j)^{\varphi(m_j)} \tag{8}$$

theo định lý Euler (bài tập 1.2.4–28). Bây giờ số

$$u = a + \bigl((u_1 M_1 + u_2 M_2 + \dots + u_r M_r - a) \bmod m\bigr) \tag{9}$$

thỏa mãn tất cả các điều kiện của $(6)$. $\blacksquare$

<!-- [Vol. 2 | Book Page 287 | PDF Page 299] -->

Một trường hợp rất đặc biệt của định lý này đã được phát biểu bởi nhà toán học Trung Hoa Tôn Tử (Sun Tsŭ), người đã đưa ra một quy tắc gọi là *đại diễn* (t'ai-yen — "tổng quát hóa lớn"). Niên đại tác phẩm của ông rất không chắc chắn; người ta cho rằng nó nằm trong khoảng từ năm 280 đến 473 sau Công nguyên. Các nhà toán học ở Ấn Độ thời trung cổ đã phát triển các kỹ thuật này xa hơn nữa, với các phương pháp *kuṭṭaka* của họ (xem Mục 4.5.2), nhưng Định lý C lần đầu tiên được phát biểu và chứng minh ở dạng tổng quát thích hợp của nó bởi Tần Cửu Thiều (Ch'in Chiu-Shao) trong cuốn *Số thư cửu chương* (*Shu Shu Chiu Chang*, 1247); tác phẩm sau này còn xét cả trường hợp các môđun có thể có ước chung như trong bài tập 3. [Xem J. Needham, *Science and Civilization in China* **3** (Cambridge University Press, 1959), 33–34, 119–120; Y. Li và S. Du, *Chinese Mathematics* (Oxford: Clarendon, 1987), 92–94, 105, 161–166; K. Shen, *Archive for History of Exact Sciences* **38** (1988), 285–305.] Vô số đóng góp ban đầu cho lý thuyết này đã được tóm tắt bởi L. E. Dickson trong cuốn *History of the Theory of Numbers* **2** (Carnegie Inst. of Washington, 1920), 57–64.

Như một hệ quả của Định lý C, chúng ta có thể sử dụng biểu diễn môđun cho các số trong bất kỳ khoảng liên tiếp nào gồm $m = m_1 m_2 \dots m_r$ số nguyên. Ví dụ, chúng ta có thể lấy $a = 0$ trong $(6)$, và chỉ làm việc với các số nguyên không âm $u$ nhỏ hơn $m$. Mặt khác, khi thực hiện phép cộng và phép trừ cũng như phép nhân, thường thuận tiện nhất là giả sử rằng tất cả các môđun $m_1, m_2, \dots, m_r$ đều là các số lẻ, sao cho $m = m_1 m_2 \dots m_r$ là số lẻ, và làm việc với các số nguyên trong phạm vi

$$-\frac{m}{2} < u < \frac{m}{2}, \tag{10}$$

vốn hoàn toàn đối xứng qua điểm không.

Để thực hiện các phép toán cơ bản được liệt kê trong $(2)$, $(3)$, và $(4)$, chúng ta cần tính $(u_j + v_j) \bmod m_j$, $(u_j - v_j) \bmod m_j$, và $u_j v_j \bmod m_j$, khi $0 \le u_j, v_j < m_j$. Nếu $m_j$ là một số độ chính xác đơn, thuận tiện nhất là tạo $u_j v_j \bmod m_j$ bằng cách thực hiện một phép nhân rồi đến một phép chia. Đối với phép cộng và phép trừ, tình hình đơn giản hơn một chút, vì không cần phép chia nào; các công thức sau đây có thể được sử dụng một cách thuận tiện:

$$\begin{aligned}
(u_j + v_j) \bmod m_j &= u_j + v_j - m_j [u_j + v_j \ge m_j]. \tag{11} \\
(u_j - v_j) \bmod m_j &= u_j - v_j + m_j [u_j < v_j]. \tag{12}
\end{aligned}$$

(Xem Mục 3.2.1.1.) Vì chúng ta muốn $m$ càng lớn càng tốt, cách dễ nhất là chọn $m_1$ là số lẻ lớn nhất vừa trong một từ máy tính, chọn $m_2$ là số lẻ lớn nhất $< m_1$ nguyên tố cùng nhau với $m_1$, chọn $m_3$ là số lẻ lớn nhất $< m_2$ nguyên tố cùng nhau với cả $m_1$ và $m_2$, và cứ tiếp tục như vậy cho đến khi tìm được đủ các $m_j$ để mang lại phạm vi $m$ mong muốn. Các cách hiệu quả để xác định xem hai số nguyên có nguyên tố cùng nhau hay không được thảo luận trong Mục 4.5.2.

Lấy một ví dụ đơn giản, giả sử rằng chúng ta có một máy tính thập phân mà các từ của nó chỉ chứa hai chữ số, sao cho kích thước từ là $100$. Khi đó thủ tục được mô tả trong đoạn trước sẽ cho

$$m_1 = 99, \quad m_2 = 97, \quad m_3 = 95, \quad m_4 = 91, \quad m_5 = 89, \quad m_6 = 83, \tag{13}$$

và cứ thế tiếp tục.

<!-- [Vol. 2 | Book Page 288 | PDF Page 300] -->

Trên các máy tính nhị phân, đôi khi người ta muốn chọn các $m_j$ theo một cách khác, bằng cách chọn

$$m_j = 2^{e_j} - 1. \tag{14}$$

Nói cách khác, mỗi môđun kém một lũy thừa của $2$ một đơn vị. Việc chọn $m_j$ như vậy thường làm cho các phép toán số học cơ bản trở nên đơn giản hơn, bởi vì làm việc theo môđun $2^{e_j} - 1$ tương đối dễ dàng, giống như trong số học bù một. Khi các môđun được chọn theo chiến lược này, sẽ rất hữu ích nếu nới lỏng điều kiện $0 \le u_j < m_j$ một chút, sao cho chúng ta chỉ yêu cầu

$$0 \le u_j < 2^{e_j}, \qquad u_j \equiv u \pmod{2^{e_j} - 1}. \tag{15}$$

Như vậy, giá trị $u_j = m_j = 2^{e_j} - 1$ được cho phép như một phương án thay thế tùy chọn cho $u_j = 0$; điều này không làm ảnh hưởng đến tính đúng đắn của Định lý C, và nó có nghĩa là chúng ta đang cho phép $u_j$ là bất kỳ số nhị phân $e_j$-bit nào. Dưới giả định này, các phép toán cộng và nhân theo môđun $m_j$ trở thành như sau:

$$\begin{aligned}
u_j \oplus v_j &= \bigl((u_j + v_j) \bmod 2^{e_j}\bigr) + [u_j + v_j \ge 2^{e_j}]. \tag{16} \\
u_j \otimes v_j &= (u_j v_j \bmod 2^{e_j}) \;\oplus\; \lfloor u_j v_j / 2^{e_j} \rfloor. \tag{17}
\end{aligned}$$

(Ở đây $\oplus$ và $\otimes$ chỉ các phép toán được thực hiện trên từng thành phần riêng lẻ của $(u_1, \dots, u_r)$ và $(v_1, \dots, v_r)$ khi cộng hoặc nhân tương ứng, sử dụng quy ước $(15)$.) Phương trình $(12)$ vẫn tốt cho phép trừ, hoặc chúng ta có thể sử dụng

$$u_j \ominus v_j = \bigl((u_j - v_j) \bmod 2^{e_j}\bigr) - [u_j < v_j]. \tag{18}$$

Các phép toán này có thể được thực hiện một cách hiệu quả ngay cả khi $2^{e_j}$ lớn hơn kích thước từ của máy tính, vì việc tính số dư của một số dương theo môđun một lũy thừa của $2$, hoặc chia một số cho một lũy thừa của $2$ là một việc đơn giản. Trong $(17)$ chúng ta có tổng của "nửa trên" và "nửa dưới" của tích, như đã thảo luận trong bài tập 3.2.1.1–8.

Nếu các môđun có dạng $2^{e_j} - 1$ được sử dụng, chúng ta phải biết dưới những điều kiện nào thì số $2^e - 1$ nguyên tố cùng nhau với số $2^f - 1$. May mắn thay, có một quy tắc rất đơn giản:

$$\gcd(2^e - 1, 2^f - 1) = 2^{\gcd(e, f)} - 1. \tag{19}$$

Công thức này phát biểu cụ thể rằng *$2^e - 1$ và $2^f - 1$ nguyên tố cùng nhau khi và chỉ khi $e$ và $f$ nguyên tố cùng nhau.* Phương trình $(19)$ suy ra từ thuật toán Euclid và đồng nhất thức

$$(2^e - 1) \bmod (2^f - 1) = 2^{e \bmod f} - 1. \tag{20}$$

(Xem bài tập 6.) Do đó, trên một máy tính có kích thước từ $2^{32}$, chúng ta có thể chọn $m_1 = 2^{32} - 1$, $m_2 = 2^{31} - 1$, $m_3 = 2^{29} - 1$, $m_4 = 2^{27} - 1$, $m_5 = 2^{25} - 1$; điều này sẽ cho phép cộng, trừ và nhân hiệu quả các số nguyên trong một phạm vi có kích thước $m_1 m_2 m_3 m_4 m_5 > 2^{143}$.

Như chúng ta đã nhận xét, các phép toán chuyển đổi vào và ra khỏi biểu diễn môđun là rất quan trọng. Nếu chúng ta được cho một số $u$, biểu diễn môđun $(u_1, \dots, u_r)$ của nó có thể thu được chỉ bằng cách chia $u$ cho

<!-- [Vol. 2 | Book Page 289 | PDF Page 301] -->

$m_1, \dots, m_r$ và lưu lại các số dư. Một thủ tục có thể hấp dẫn hơn, nếu $u = (v_m v_{m-1} \dots v_0)_b$, là tính giá trị đa thức

$$\bigl(\dots(v_m b + v_{m-1})b + \dots\bigr)b + v_0$$

bằng cách sử dụng số học môđun. Khi $b = 2$ và khi môđun $m_j$ có dạng đặc biệt $2^{e_j} - 1$, cả hai phương pháp này đều rút gọn về một thủ tục khá đơn giản: Xét biểu diễn nhị phân của $u$ với các khối gồm $e_j$ bit được nhóm lại với nhau,

$$u = a_t A^t + a_{t-1} A^{t-1} + \dots + a_1 A + a_0, \tag{21}$$

trong đó $A = 2^{e_j}$ và $0 \le a_k < 2^{e_j}$ với $0 \le k \le t$. Khi đó

$$u \equiv a_t + a_{t-1} + \dots + a_1 + a_0 \pmod{2^{e_j} - 1}, \tag{22}$$

vì $A \equiv 1$, nên chúng ta thu được $u_j$ bằng cách cộng các số $e_j$-bit $a_t \oplus \dots \oplus a_1 \oplus a_0$, sử dụng $(16)$. Quá trình này tương tự như thủ thuật quen thuộc "loại bỏ số chín" (casting out nines) dùng để xác định $u \bmod 9$ khi $u$ được biểu diễn trong hệ thập phân.

Việc chuyển đổi ngược từ dạng môđun sang ký hiệu theo vị trí có phần khó hơn. Về mặt này, thật thú vị khi nhận thấy việc nghiên cứu tính toán làm thay đổi quan điểm của chúng ta đối với các chứng minh toán học như thế nào: Định lý C cho chúng ta biết rằng việc chuyển đổi từ $(u_1, \dots, u_r)$ sang $u$ là khả thi, và hai chứng minh được đưa ra. Chứng minh đầu tiên mà chúng ta đã xem xét là một chứng minh cổ điển chỉ dựa trên những khái niệm rất đơn giản, cụ thể là các sự kiện:
- i) bất kỳ số nào là bội của $m_1$, của $m_2$, $\dots$, và của $m_r$, đều phải là bội của $m_1 m_2 \dots m_r$ khi các $m_j$ nguyên tố cùng nhau từng đôi một; và
- ii) nếu $m$ con chim bồ câu được nhốt vào $m$ chuồng chim mà không có hai con chim nào trong cùng một chuồng, thì phải có đúng một con trong mỗi chuồng.

Theo các quan niệm truyền thống về thẩm mỹ toán học, đây chắc chắn là chứng minh đẹp nhất của Định lý C; nhưng từ quan điểm tính toán thì nó hoàn toàn vô giá trị. Nó chẳng khác nào nói rằng, "Hãy thử $u = a, a + 1, \dots$ cho đến khi bạn tìm thấy một giá trị mà tại đó $u \equiv u_1 \pmod{m_1}$, $\dots$, $u \equiv u_r \pmod{m_r}$."

Chứng minh thứ hai của Định lý C tường minh hơn; nó chỉ ra cách tính $r$ hằng số mới $M_1, \dots, M_r$, và thu được nghiệm theo các hằng số này bằng công thức $(9)$. Chứng minh này sử dụng các khái niệm phức tạp hơn (ví dụ, định lý Euler), nhưng nó thỏa đáng hơn nhiều từ quan điểm tính toán, vì các hằng số $M_1, \dots, M_r$ chỉ cần được xác định một lần. Mặt khác, việc xác định $M_j$ bằng Phương trình $(8)$ chắc chắn không tầm thường, vì việc tính hàm $\varphi$ của Euler nhìn chung đòi hỏi phải phân tích $m_j$ thành các lũy thừa nguyên tố. Có nhiều cách tốt hơn nhiều để tính $M_j$ hơn là sử dụng $(8)$; về mặt này chúng ta lại có thể thấy sự khác biệt giữa vẻ thanh lịch toán học và hiệu quả tính toán. Nhưng ngay cả khi chúng ta tìm được $M_j$ bằng phương pháp tốt nhất có thể, chúng ta vẫn mắc kẹt với thực tế là $M_j$ là một bội số của con số khổng lồ $m/m_j$. Như vậy, $(9)$ buộc chúng ta phải thực hiện rất nhiều phép tính độ chính xác cao, và phép tính như vậy chính là điều mà chúng ta muốn tránh bằng số học môđun ngay từ đầu.

Vì vậy, chúng ta cần một chứng minh thậm chí còn *tốt hơn* nữa cho Định lý C nếu chúng ta muốn có một phương pháp thực sự dùng được để chuyển đổi từ $(u_1, \dots, u_r)$ sang $u$. Một phương pháp như vậy đã được

<!-- [Vol. 2 | Book Page 290 | PDF Page 302] -->

đề xuất bởi H. L. Garner vào năm 1958; nó có thể được thực hiện bằng cách sử dụng $\binom{r}{2}$ hằng số $c_{ij}$ với $1 \le i < j \le r$, trong đó

$$c_{ij} m_i \equiv 1 \pmod{m_j}. \tag{23}$$

Các hằng số $c_{ij}$ này dễ dàng được tính bằng thuật toán Euclid, vì với bất kỳ $i$ và $j$ cho trước nào, Thuật toán 4.5.2X sẽ xác định $a$ và $b$ sao cho $a m_i + b m_j = \gcd(m_i, m_j) = 1$, và chúng ta có thể lấy $c_{ij} = a$. Khi các môđun có dạng đặc biệt $2^{e_j} - 1$, một phương pháp đơn giản để xác định $c_{ij}$ được cho trong bài tập 6.

Một khi các $c_{ij}$ thỏa mãn $(23)$ đã được xác định, chúng ta có thể đặt

$$\begin{aligned}
v_1 &\leftarrow u_1 \bmod m_1, \\
v_2 &\leftarrow (u_2 - v_1)\,c_{12} \bmod m_2, \\
v_3 &\leftarrow \bigl((u_3 - v_1)\,c_{13} - v_2\bigr)\,c_{23} \bmod m_3, \\
&\;\;\vdots \\
v_r &\leftarrow \bigl(\dots\bigl((u_r - v_1)\,c_{1r} - v_2\bigr)\,c_{2r} - \dots - v_{r-1}\bigr)\,c_{(r-1)r} \bmod m_r.
\end{aligned} \tag{24}$$

Khi đó

$$u = v_r m_{r-1} \dots m_2 m_1 + \dots + v_3 m_2 m_1 + v_2 m_1 + v_1 \tag{25}$$

là một số thỏa mãn các điều kiện

$$0 \le u < m, \qquad u \equiv u_j \pmod{m_j} \quad \text{với } 1 \le j \le r. \tag{26}$$

(Xem bài tập 8; một cách khác để viết lại $(24)$ không liên quan đến nhiều hằng số phụ như vậy được cho trong bài tập 7.) Phương trình $(25)$ là một *biểu diễn cơ số hỗn hợp* (mixed-radix representation) của $u$, có thể được chuyển đổi sang ký hiệu nhị phân hoặc thập phân bằng các phương pháp của Mục 4.4. Nếu $0 \le u < m$ không phải là phạm vi mong muốn, một bội số thích hợp của $m$ có thể được cộng vào hoặc trừ đi sau quá trình chuyển đổi.

Ưu điểm của phép tính hiển thị trong $(24)$ là việc tính $v_j$ có thể được thực hiện chỉ bằng cách sử dụng số học $\bmod m_j$, vốn đã được tích hợp sẵn trong các thuật toán số học môđun. Hơn nữa, $(24)$ cho phép tính toán song song: Chúng ta có thể bắt đầu với $(v_1, \dots, v_r) \leftarrow (u_1 \bmod m_1, \dots, u_r \bmod m_r)$, sau đó tại thời điểm $j$ với $1 \le j < r$ chúng ta đồng thời đặt $v_k \leftarrow (v_k - v_j)\,c_{jk} \bmod m_k$ với $j < k \le r$. Một cách thay thế để tính biểu diễn cơ số hỗn hợp, cho phép các khả năng tương tự đối với tính toán song song, đã được thảo luận bởi A. S. Fraenkel, *Proc. ACM Nat. Conf.* **19** (Philadelphia: 1964), E1.4.

Điều quan trọng cần nhận xét là biểu diễn cơ số hỗn hợp $(25)$ là đủ để so sánh độ lớn của hai số môđun. Vì nếu chúng ta biết rằng $0 \le u < m$ và $0 \le u' < m$, thì chúng ta có thể biết liệu $u < u'$ hay không bằng cách trước tiên thực hiện chuyển đổi sang $(v_1, \dots, v_r)$ và $(v'_1, \dots, v'_r)$, sau đó kiểm tra xem $v_r < v'_r$, hay $v_r = v'_r$ và $v_{r-1} < v'_{r-1}$, v.v., theo thứ tự từ điển. Không cần thiết phải chuyển đổi toàn bộ sang ký hiệu nhị phân hoặc thập phân nếu chúng ta chỉ muốn biết liệu $(u_1, \dots, u_r)$ có nhỏ hơn $(u'_1, \dots, u'_r)$ hay không.

Phép toán so sánh hai số, hoặc quyết định xem một số môđun có âm hay không, về mặt trực giác là rất đơn giản, vì vậy chúng ta sẽ kỳ vọng có một cách dễ dàng hơn nhiều để thực hiện phép kiểm tra này hơn là chuyển đổi sang dạng cơ số hỗn hợp. Nhưng định lý

<!-- [Vol. 2 | Book Page 291 | PDF Page 303] -->

sau đây chỉ ra rằng có rất ít hy vọng tìm được một phương pháp tốt hơn đáng kể, vì phạm vi của một số môđun về cơ bản phụ thuộc vào tất cả các bit của tất cả các thặng dư $(u_1, \dots, u_r)$:

**Định lý S** (Nicholas Szabó, 1961). *Theo các ký hiệu ở trên, giả sử rằng $m_1 < \sqrt{m}$, và gọi $L$ là một giá trị bất kỳ trong phạm vi*

$$m_1 \le L \le m - m_1. \tag{27}$$

*Gọi $g$ là một hàm bất kỳ sao cho tập hợp $\{g(0), g(1), \dots, g(m_1 - 1)\}$ chứa ít hơn $m_1$ giá trị. Khi đó tồn tại các số $u$ và $v$ sao cho*

$$\begin{gather}
g(u \bmod m_1) = g(v \bmod m_1), \qquad u \bmod m_j = v \bmod m_j \quad \text{với } 2 \le j \le r; \tag{28} \\
0 \le u < L \le v < m. \tag{29}
\end{gather}$$

*Chứng minh.* Theo giả thiết, phải tồn tại các số $u \ne v$ thỏa mãn $(28)$, vì $g$ phải nhận cùng một giá trị tại hai thặng dư khác nhau. Gọi $(u, v)$ là một cặp giá trị với $0 \le u < v < m$ thỏa mãn $(28)$, mà tại đó $u$ đạt giá trị nhỏ nhất. Vì $u' = u - m_1$ và $v' = v - m_1$ cũng thỏa mãn $(28)$, chúng ta phải có $u' < 0$ do tính nhỏ nhất của $u$. Do đó $u < m_1 \le L$; và nếu $(29)$ không thỏa mãn, chúng ta phải có $v < L$. Nhưng $v > u$, và $v - u$ là một bội số của $m_2 \dots m_r = m/m_1$, vì vậy $v \ge v - u \ge m/m_1 > m_1$. Do đó, nếu $(29)$ không thỏa mãn đối với $(u, v)$, nó sẽ được thỏa mãn đối với cặp $(u'', v'') = (v - m_1, u + m - m_1)$. $\blacksquare$

Tất nhiên, một kết quả tương tự có thể được chứng minh cho bất kỳ $m_j$ nào thay cho $m_1$; và chúng ta cũng có thể thay $(29)$ bằng điều kiện "$a \le u < a + L \le v < a + m$" chỉ với những thay đổi nhỏ trong chứng minh. Do đó Định lý S chỉ ra rằng nhiều hàm đơn giản không thể được sử dụng để xác định phạm vi của một số môđun.

Bây giờ chúng ta hãy nhắc lại những điểm chính của cuộc thảo luận trong phần này: Số học môđun có thể là một lợi thế đáng kể cho các ứng dụng trong đó các phép tính chủ đạo liên quan đến phép nhân chính xác (hoặc nâng lên lũy thừa) của các số nguyên lớn, kết hợp với phép cộng và phép trừ, nhưng nơi có rất ít nhu cầu chia hoặc so sánh các số, *hoặc kiểm tra xem các kết quả trung gian có bị "tràn" ra ngoài phạm vi hay không.* (Điều quan trọng là không được quên hạn chế sau cùng này; có sẵn các phương pháp để kiểm tra tràn số, như trong bài tập 12, nhưng chúng phức tạp đến mức làm triệt tiêu những ưu điểm của số học môđun.) Một số ứng dụng của tính toán môđun đã được thảo luận bởi H. Takahasi và Y. Ishibashi, *Information Proc. in Japan* **1** (1961), 28–42.

Một ví dụ về ứng dụng như vậy là việc giải chính xác các hệ phương trình tuyến tính với hệ số hữu tỷ. Vì nhiều lý do khác nhau, trong trường hợp này người ta muốn giả sử rằng các môđun $m_1, m_2, \dots, m_r$ đều là các số nguyên tố; các phương trình tuyến tính có thể được giải độc lập theo từng môđun $m_j$. Một cuộc thảo luận chi tiết về thủ tục này đã được đưa ra bởi I. Borosh và A. S. Fraenkel [*Math. Comp.* **20** (1966), 107–112], với những cải tiến xa hơn bởi A. S. Fraenkel và D. Loewenthal [*J. Res. National Bureau of Standards* **75B** (1971), 67–75]. Bằng phương pháp của họ, chín nghiệm độc lập của một hệ gồm $111$ phương trình tuyến tính với $120$ ẩn số đã thu được một cách chính xác trong vòng chưa đầy $20$ phút trên máy tính CDC 1604. Thủ tục tương tự cũng rất đáng giá để giải các hệ phương trình tuyến tính đồng thời

<!-- [Vol. 2 | Book Page 292 | PDF Page 304] -->

với các hệ số dấu phẩy động, khi ma trận hệ số có điều kiện xấu (ill-conditioned). Kỹ thuật môđun (coi các hệ số dấu phẩy động cho trước là các số hữu tỷ chính xác) mang lại một phương pháp để thu được các câu trả lời *đúng thực sự* trong thời gian ngắn hơn so với thời gian mà các phương pháp thông thường có thể tạo ra các câu trả lời *xấp xỉ* đáng tin cậy! [Xem M. T. McClellan, *JACM* **20** (1973), 563–588, để biết những phát triển xa hơn của cách tiếp cận này; và xem thêm E. H. Bareiss, *J. Inst. Math. and Appl.* **10** (1972), 68–104, để biết thảo luận về những hạn chế của nó.]

Các tài liệu đã xuất bản liên quan đến số học môđun chủ yếu hướng tới thiết kế phần cứng, vì các tính chất không nhớ (carry-free) của số học môđun làm cho nó trở nên hấp dẫn từ góc độ vận hành tốc độ cao. Ý tưởng này lần đầu tiên được công bố bởi A. Svoboda và M. Valach trên tạp chí Tiệp Khắc *Stroje na Zpracování Informací* (*Các máy xử lý thông tin*) **3** (1955), 247–295; sau đó một cách độc lập bởi H. L. Garner [*IRE Trans.* **EC-8** (1959), 140–147]. Việc sử dụng các môđun có dạng $2^{e_j} - 1$ đã được đề xuất bởi A. S. Fraenkel [*JACM* **8** (1961), 87–96], và một số ưu điểm của các môđun như vậy đã được chứng minh bởi A. Schönhage [*Computing* **1** (1966), 182–196]. Xem cuốn sách *Residue Arithmetic and its Applications to Computer Technology* của N. S. Szabó và R. I. Tanaka (New York: McGraw–Hill, 1967), để biết thêm thông tin và thư mục tài liệu toàn diện về chủ đề này. Một cuốn sách tiếng Nga xuất bản năm 1968 bởi I. Y. Akushsky và D. I. Yuditsky bao gồm một chương về các môđun phức [xem *Rev. Roumaine de Math. Pures et Appl.* **15** (1970), 159–160].

Thảo luận sâu hơn về số học môđun có thể được tìm thấy trong Mục 4.3.3B.

> *Bảng thông báo nói rằng ông ấy ở Phòng 423, nhưng hệ thống đánh số, về danh nghĩa là liên tiếp, dường như đã được áp dụng theo một sơ đồ mà chỉ có thể là tác phẩm của một kẻ điên hoặc một nhà toán học.*
> — ROBERT BARNARD, *The Case of the Missing Brontë* (1983)

#### BÀI TẬP

**1.** $[20]$ Tìm tất cả các số nguyên $u$ thỏa mãn tất cả các điều kiện sau: $u \bmod 7 = 1$, $u \bmod 11 = 6$, $u \bmod 13 = 5$, $0 \le u < 1000$.

**2.** $[M20]$ Định lý C có còn đúng không nếu chúng ta cho phép $a, u_1, u_2, \dots, u_r$ và $u$ là các số thực tùy ý (không chỉ là các số nguyên)?

**► 3.** $[M26]$ (*Định lý số dư Trung Hoa tổng quát.*) Gọi $m_1, m_2, \dots, m_r$ là các số nguyên dương. Gọi $m$ là bội chung nhỏ nhất của $m_1, m_2, \dots, m_r$, và gọi $a, u_1, u_2, \dots, u_r$ là các số nguyên bất kỳ. Chứng minh rằng có đúng một số nguyên $u$ thỏa mãn các điều kiện

$$a \le u < a + m, \qquad u \equiv u_j \pmod{m_j}, \qquad 1 \le j \le r,$$

với điều kiện là

$$u_i \equiv u_j \pmod{\gcd(m_i, m_j)}, \qquad 1 \le i < j \le r;$$

và không có số nguyên $u$ nào như vậy khi điều kiện sau không thỏa mãn.

**4.** $[20]$ Tiếp tục quá trình được chỉ ra trong $(13)$; $m_7, m_8, m_9, \dots$ sẽ là bao nhiêu?

<!-- [Vol. 2 | Book Page 293 | PDF Page 305] -->

**► 5.** $[M23]$ Giả sử rằng phương pháp của $(13)$ được tiếp tục cho đến khi không thể chọn thêm $m_j$ nào nữa; phương pháp "tham lam" này có cho giá trị lớn nhất có thể đạt được $m_1 m_2 \dots m_r$ sao cho các $m_j$ là các số nguyên dương lẻ nhỏ hơn $100$ nguyên tố cùng nhau từng đôi một hay không?

**6.** $[M22]$ Gọi $e$, $f$, và $g$ là các số nguyên không âm.
- **a)** Chỉ ra rằng $2^e \equiv 2^f \pmod{2^g - 1}$ khi và chỉ khi $e \equiv f \pmod{g}$.
- **b)** Cho trước $e \bmod f = d$ và $ce \bmod f = 1$, hãy chứng minh đồng nhất thức

$$\bigl((1 + 2^d + \dots + 2^{(c-1)d}) \cdot (2^e - 1)\bigr) \bmod (2^f - 1) = 1.$$

  (Như vậy, chúng ta có một công thức tương đối đơn giản cho nghịch đảo của $2^e - 1$, theo môđun $2^f - 1$, như được yêu cầu trong $(23)$.)

**► 7.** $[M21]$ Chỉ ra rằng $(24)$ có thể được viết lại như sau:

$$\begin{aligned}
v_1 &\leftarrow u_1 \bmod m_1, \\
v_2 &\leftarrow (u_2 - v_1)\,c_{12} \bmod m_2, \\
v_3 &\leftarrow \bigl(u_3 - (v_1 + m_1 v_2)\bigr)\,c_{13} c_{23} \bmod m_3, \\
&\;\;\vdots \\
v_r &\leftarrow \bigl(u_r - \bigl(v_1 + m_1(v_2 + m_2(v_3 + \dots + m_{r-2} v_{r-1})\dots)\bigr)\bigr)\,c_{1r} \dots c_{(r-1)r} \bmod m_r.
\end{aligned}$$

Nếu các công thức được viết lại theo cách này, chúng ta thấy rằng chỉ cần $r - 1$ hằng số $C_j = c_{1j} \dots c_{(j-1)j} \bmod m_j$ thay vì $r(r - 1)/2$ hằng số $c_{ij}$ như trong $(24)$. Hãy thảo luận về những ưu nhược điểm tương đối của phiên bản công thức này so với $(24)$, từ góc độ tính toán bằng máy tính.

**8.** $[M21]$ Chứng minh rằng số $u$ được định nghĩa bởi $(24)$ và $(25)$ thỏa mãn $(26)$.

**9.** $[M20]$ Chỉ ra cách đi từ các giá trị $v_1, \dots, v_r$ của ký hiệu cơ số hỗn hợp $(25)$ quay trở lại các thặng dư ban đầu $u_1, \dots, u_r$, chỉ sử dụng số học $\bmod m_j$ để tính giá trị của $u_j$.

**10.** $[M25]$ Một số nguyên $u$ nằm trong phạm vi đối xứng $(10)$ có thể được biểu diễn bằng cách tìm các số $u_1, \dots, u_r$ sao cho $u \equiv u_j \pmod{m_j}$ và $-m_j/2 < u_j < m_j/2$, thay vì nhất quyết đòi hỏi $0 \le u_j < m_j$ như trong văn bản. Hãy thảo luận về các thủ tục số học môđun sẽ thích hợp liên quan đến một biểu diễn đối xứng như vậy (bao gồm cả quá trình chuyển đổi, $(24)$).

**11.** $[M23]$ Giả sử rằng tất cả các $m_j$ đều lẻ, và $u = (u_1, \dots, u_r)$ được biết là số chẵn, trong đó $0 \le u < m$. Hãy tìm một phương pháp đủ nhanh để tính $u/2$ bằng cách sử dụng số học môđun.

**12.** $[M10]$ Chứng minh rằng, nếu $0 \le u, v < m$, phép cộng môđun của $u$ và $v$ gây ra tràn số (nằm ngoài phạm vi được cho phép bởi biểu diễn môđun) khi và chỉ khi tổng nhỏ hơn $u$. (Như vậy bài toán phát hiện tràn số tương đương với bài toán so sánh.)

**► 13.** $[M25]$ (*Các số tự đẳng cấu — Automorphic numbers.*) Một số thập phân $n$ chữ số $x > 1$ được các nhà toán học giải trí gọi là một "số tự đẳng cấu" (automorph) nếu $n$ chữ số cuối cùng của $x^2$ bằng $x$. Ví dụ, $9376$ là một số tự đẳng cấu $4$ chữ số, vì $9376^2 = 87909376$. [Xem *Scientific American* **218** (January 1968), 125.]
- **a)** Chứng minh rằng một số $n$ chữ số $x > 1$ là một số tự đẳng cấu khi và chỉ khi $x \bmod 5^n = 0$ hoặc $1$ và $x \bmod 2^n = 1$ hoặc $0$, tương ứng. (Như vậy, nếu $m_1 = 2^n$ và $m_2 = 5^n$, hai số tự đẳng cấu $n$ chữ số duy nhất là các số $M_1$ và $M_2$ trong $(7)$.)

<!-- [Vol. 2 | Book Page 294 | PDF Page 306] -->

- **b)** Chứng minh rằng nếu $x$ là một số tự đẳng cấu $n$ chữ số, thì $(3x^2 - 2x^3) \bmod 10^{2n}$ là một số tự đẳng cấu $2n$ chữ số.
- **c)** Cho trước $cx \equiv 1 \pmod{y}$, hãy tìm một công thức đơn giản cho một số $c'$ phụ thuộc vào $c$ và $x$ nhưng không phụ thuộc vào $y$, sao cho $c' x^2 \equiv 1 \pmod{y^2}$.

**► 14.** $[M30]$ (*Phép nhân Mersenne.*) Tích chập vòng (cyclic convolution) của $(x_0, x_1, \dots, x_{n-1})$ và $(y_0, y_1, \dots, y_{n-1})$ được định nghĩa là $(z_0, z_1, \dots, z_{n-1})$, trong đó

$$z_k = \sum_{i + j \equiv k \pmod n} x_i y_j, \qquad \text{với } 0 \le k < n.$$

Chúng ta sẽ nghiên cứu các thuật toán hiệu quả cho tích chập vòng trong các Mục 4.3.3 và 4.6.4.

Xét các số nguyên $q$-bit $u$ và $v$ được biểu diễn dưới dạng

$$u = \sum_{k=0}^{n-1} u_k 2^{\lfloor kq/n \rfloor}, \qquad v = \sum_{k=0}^{n-1} v_k 2^{\lfloor kq/n \rfloor},$$

trong đó $0 \le u_k, v_k < 2^{\lfloor (k+1)q/n \rfloor - \lfloor kq/n \rfloor}$. (Biểu diễn này là một sự pha trộn của các cơ số $2^{\lfloor q/n \rfloor}$ và $2^{\lceil q/n \rceil}$.) Hãy đề xuất một cách tốt để tìm biểu diễn của

$$w = (uv) \bmod (2^q - 1),$$

bằng cách sử dụng một tích chập vòng thích hợp. [*Gợi ý:* Đừng ngại sử dụng số học dấu phẩy động.]
