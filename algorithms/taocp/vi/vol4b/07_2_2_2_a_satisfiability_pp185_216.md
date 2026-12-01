<!-- [Vol. 4B | Book Page 185 | PDF Page 205] -->
<a id="page-185"></a>

> *Hắn chẳng gặt hái được sự thỏa mãn nào ngoại trừ từ những đối tượng thấp kém và nhục dục,*
> *hoặc từ sự buông thả vào những đam mê độc ác.*
> — DAVID HUME, *The Sceptic* (1742)

> *Tôi chẳng thể có được ...*
> — MICK JAGGER và KEITH RICHARDS, *Satisfaction* (1965)

## 7.2.2.2. Tính thỏa mãn được (Satisfiability)

Bây giờ chúng ta chuyển sang một trong những bài toán nền tảng nhất của khoa học máy tính: Cho một công thức Boole $F(x_1, \ldots, x_n)$, được biểu diễn ở dạng gọi là "dạng chuẩn hội" (conjunctive normal form) như một phép AND của các phép OR, liệu ta có thể "làm thỏa mãn" (satisfy) $F$ bằng cách gán các giá trị cho các biến của nó sao cho $F(x_1, \ldots, x_n) = 1$ hay không? Chẳng hạn, công thức
$$F(x_1, x_2, x_3) = (x_1 \lor \bar{x}_2) \land (x_2 \lor x_3) \land (\bar{x}_1 \lor \bar{x}_3) \land (\bar{x}_1 \lor \bar{x}_2 \lor x_3) \tag{1}$$
được thỏa mãn khi $x_1 x_2 x_3 = 001$. Nhưng nếu ta loại trừ nghiệm đó, bằng cách định nghĩa
$$G(x_1, x_2, x_3) = F(x_1, x_2, x_3) \land (x_1 \lor x_2 \lor \bar{x}_3), \tag{2}$$
thì $G$ là không thỏa mãn được (unsatisfiable): Nó không có phép gán làm thỏa mãn nào.

Mục 7.1.1 đã thảo luận về một sự thật đáng bối rối là chưa từng có ai nghĩ ra được một thuật toán hiệu quả để giải bài toán tính thỏa mãn được tổng quát, theo nghĩa là tính thỏa mãn được của một công thức bất kỳ đã cho có kích thước $N$ có thể được quyết định trong $N^{O(1)}$ bước. Thực vậy, câu hỏi nổi tiếng chưa có lời giải "liệu $\text{P} = \text{NP}$?" tương đương với việc hỏi liệu một thuật toán như vậy có tồn tại hay không. Chúng ta sẽ thấy trong Mục 7.9 rằng tính thỏa mãn được là tổ tiên tự nhiên của mọi bài toán NP-đầy đủ.\*

Mặt khác, những đột phá kỹ thuật to lớn trong những năm gần đây đã dẫn đến những cách tiếp cận bài toán tính thỏa mãn được tốt đến kinh ngạc. Hiện nay chúng ta có những thuật toán hiệu quả hơn rất nhiều so với những gì bất kỳ ai dám tin là khả thi trước năm 2000. Những "bộ giải SAT" (SAT solvers) này có khả năng xử lý các bài toán tầm cỡ công nghiệp, liên quan đến hàng triệu biến, một cách tương đối dễ dàng, và chúng đã tạo ra tác động sâu sắc lên nhiều lĩnh vực nghiên cứu và phát triển chẳng hạn như kiểm chứng có sự trợ giúp của máy tính (computer-aided verification). Trong mục này chúng ta sẽ nghiên cứu các nguyên lý làm nền tảng cho các thủ tục giải SAT hiện đại.

---
\* Ở thời điểm hiện tại có rất ít người tin rằng $\text{P} = \text{NP}$ [xem *SIGACT News* **43**, 2 (Tháng 6 năm 2012), 53–77]. Nói cách khác, hầu như tất cả những ai từng nghiên cứu chủ đề này đều nghĩ rằng tính thỏa mãn được không thể được quyết định trong thời gian đa thức. Tuy nhiên, tác giả của cuốn sách này lại nghi ngờ rằng các thuật toán $N^{O(1)}$ bước có tồn tại, song chúng là bất khả tri (unknowable). Hầu như tất cả các thuật toán thời gian đa thức đều phức tạp đến mức nằm ngoài tầm hiểu biết của con người, và không bao giờ có thể được lập trình cho một máy tính thực tế trong thế giới thực. Sự tồn tại khác với sự hiện thân.

<!-- [Vol. 4B | Book Page 186 | PDF Page 206] -->
<a id="page-186"></a>

Để bắt đầu, chúng ta hãy định nghĩa bài toán một cách cẩn thận và đơn giản hóa ký hiệu, sao cho cuộc thảo luận của chúng ta cũng hiệu quả như chính các thuật toán mà chúng ta sẽ xem xét. Xuyên suốt mục này chúng ta sẽ làm việc với các *biến* (variables), là các phần tử của một tập hợp thuận tiện bất kỳ. Các biến thường được ký hiệu bởi $x_1$, $x_2$, $x_3$, $\ldots$, như trong (1); nhưng bất kỳ ký hiệu nào khác cũng có thể được sử dụng, như $a$, $b$, $c$, hoặc thậm chí $d'''_{74}$. Thực tế chúng ta sẽ thường dùng các chữ số $1$, $2$, $3$, $\ldots$ để đại diện cho các biến; và trong nhiều trường hợp ta sẽ thấy thuận tiện khi chỉ viết $j$ thay vì $x_j$, bởi vì ta sẽ tốn ít thời gian và ít không gian hơn nếu không phải viết quá nhiều chữ $x$. Như vậy '$2$' và '$x_2$' sẽ có cùng một ý nghĩa trong nhiều cuộc thảo luận bên dưới.

Một *literal* là một biến hoặc phần bù của một biến. Nói cách khác, nếu $v$ là một biến, thì cả $v$ và $\bar{v}$ đều là các literal. Nếu có $n$ biến khả dĩ trong một bài toán nào đó, thì có $2n$ literal khả dĩ. Nếu $l$ là literal $\bar{x}_2$, cũng được viết là $\bar{2}$, thì phần bù của $l$, ký hiệu bởi $\bar{l}$, là $x_2$, cũng được viết là $2$.

Biến tương ứng với một literal $l$ được ký hiệu bởi $|l|$; như vậy ta có $|v| = |\bar{v}| = v$ với mọi biến $v$. Đôi khi ta viết $\pm v$ cho một literal là $v$ hoặc $\bar{v}$. Ta cũng có thể ký hiệu một literal như vậy bởi $\sigma v$, trong đó $\sigma$ là $\pm 1$. Literal $l$ được gọi là *dương* (positive) nếu $|l| = l$; ngược lại $|l| = \bar{l}$, và $l$ được gọi là *âm* (negative).

Hai literal $l$ và $l'$ là *phân biệt* (distinct) nếu $l \ne l'$. Chúng là *phân biệt ngặt* (strictly distinct) nếu $|l| \ne |l'|$. Một tập hợp các literal $\{l_1, \ldots, l_k\}$ là phân biệt ngặt nếu $|l_i| \ne |l_j|$ với $1 \le i < j \le k$.

Bài toán tính thỏa mãn được, giống như mọi bài toán hay, có thể được hiểu theo nhiều cách tương đương nhau, và chúng ta sẽ thấy thuận tiện khi chuyển từ góc nhìn này sang góc nhìn khác khi giải quyết các khía cạnh khác nhau của bài toán. Ví dụ (1) là một phép AND của các mệnh đề (clauses), trong đó mỗi mệnh đề là một phép OR của các literal; nhưng ta cũng có thể coi mỗi mệnh đề đơn giản là một *tập hợp* các literal, và một công thức là một tập hợp các mệnh đề. Với sự đơn giản hóa đó, và với '$x_j$' đồng nhất với '$j$', Phương trình (1) trở thành
$$F = \bigl\{\{1, \bar{2}\}, \{2, 3\}, \{\bar{1}, \bar{3}\}, \{\bar{1}, \bar{2}, 3\}\bigr\}.$$
Và ta cũng chẳng cần bận tâm biểu diễn các mệnh đề bằng dấu ngoặc nhọn và dấu phẩy làm gì; ta có thể chỉ cần viết liền các literal của mỗi mệnh đề. Với cách viết tốc ký đó ta có thể nhận thức được bản chất thực sự của (1) và (2):
$$F = \{1\bar{2}, 23, \bar{1}\bar{3}, \bar{1}\bar{2}3\}, \qquad G = F \cup \{12\bar{3}\}. \tag{3}$$
Ở đây $F$ là một tập hợp gồm bốn mệnh đề, và $G$ là một tập hợp gồm năm mệnh đề.

Dưới hình thức này, bài toán tính thỏa mãn được tương đương với một *bài toán phủ* (covering problem), tương tự như các bài toán phủ chính xác mà chúng ta đã xem xét trong Mục 7.2.2.1: Đặt
$$T_n = \bigl\{\{x_1, \bar{x}_1\}, \{x_2, \bar{x}_2\}, \ldots, \{x_n, \bar{x}_n\}\bigr\} = \{1\bar{1}, 2\bar{2}, \ldots, n\bar{n}\}. \tag{4}$$
"Cho một tập hợp $F = \{C_1, \ldots, C_m\}$, trong đó mỗi $C_i$ là một mệnh đề và mỗi mệnh đề bao gồm các literal dựa trên các biến $\{x_1, \ldots, x_n\}$, hãy tìm một tập hợp $L$ gồm $n$ literal 'phủ' $F \cup T_n$, theo nghĩa là mọi mệnh đề đều chứa ít nhất một phần tử của $L$." Chẳng hạn, tập hợp $F$ trong (3) được phủ bởi $L = \{\bar{1}, \bar{2}, 3\}$, và tập hợp $T_3$ cũng vậy; do đó $F$ là thỏa mãn được. Tập hợp $G$ được phủ bởi $\{1, \bar{1}, 2\}$ hoặc $\{1, \bar{1}, 3\}$ hoặc $\cdots$ hoặc $\{\bar{2}, 3, \bar{3}\}$, nhưng không được phủ bởi bất kỳ ba literal nào đồng thời phủ $T_3$; vì vậy $G$ là không thỏa mãn được.

Tương tự, một họ $F$ gồm các mệnh đề là thỏa mãn được khi và chỉ khi nó có thể được phủ bởi một tập hợp $L$ gồm các literal *phân biệt ngặt*.

<!-- [Vol. 4B | Book Page 187 | PDF Page 207] -->
<a id="page-187"></a>

Nếu $F'$ là một công thức bất kỳ thu được từ $F$ bằng cách lấy bù một hoặc nhiều biến, thì rõ ràng $F'$ thỏa mãn được khi và chỉ khi $F$ thỏa mãn được. Chẳng hạn, nếu ta thay $1$ bằng $\bar{1}$ và $2$ bằng $\bar{2}$ trong (3) ta thu được
$$F' = \{\bar{1}2, \bar{2}3, 1\bar{3}, 123\}, \qquad G' = F' \cup \{\bar{1}\bar{2}\bar{3}\}.$$
Trong trường hợp này $F'$ là thỏa mãn được *một cách tầm thường*, bởi vì mỗi mệnh đề của nó đều chứa một literal dương: Mọi công thức như vậy đều được thỏa mãn bằng cách đơn giản là cho $L$ là tập hợp các literal dương. Như vậy bài toán tính thỏa mãn được cũng giống như bài toán đổi dấu (hay "phân cực" — polarities) sao cho không còn lại mệnh đề toàn âm nào.

Một bài toán khác tương đương với tính thỏa mãn được thu được bằng cách quay lại cách diễn giải Boole trong (1) và lấy bù cả hai vế của phương trình. Theo luật De Morgan 7.1.1–(11) và (12) ta có
$$\overline{F}(x_1, x_2, x_3) = (\bar{x}_1 \land x_2) \lor (\bar{x}_2 \land \bar{x}_3) \lor (x_1 \land x_3) \lor (x_1 \land x_2 \land \bar{x}_3); \tag{5}$$
và $F\text{ không thỏa mãn được} \iff F = 0 \iff \overline{F} = 1 \iff \overline{F}\text{ là một hằng đúng (tautology)}$. Hệ quả là $F$ thỏa mãn được khi và chỉ khi $\overline{F}$ không phải là một hằng đúng: Bài toán hằng đúng và bài toán tính thỏa mãn được về bản chất là giống nhau.\*

Vì bài toán tính thỏa mãn được quá quan trọng, ta gọi tắt nó là SAT. Và các thực thể của bài toán chẳng hạn như (1), trong đó không có mệnh đề nào có độ dài lớn hơn $3$, được gọi là 3SAT. Tổng quát, $k$SAT là bài toán tính thỏa mãn được hạn chế trên các thực thể mà trong đó không có mệnh đề nào có nhiều hơn $k$ literal.

Các mệnh đề có độ dài $1$ được gọi là các *mệnh đề đơn vị* (unit clauses), hay mệnh đề một ngôi (unary clauses). Các mệnh đề hai ngôi (binary clauses), tương tự, có độ dài $2$; tiếp đến là các mệnh đề ba ngôi (ternary clauses), mệnh đề bốn ngôi (quaternary clauses), v.v. Đi theo chiều ngược lại, *mệnh đề rỗng* (empty clause), hay mệnh đề không ngôi (nullary clause), có độ dài $0$ và được ký hiệu bởi $\epsilon$; nó luôn luôn không thỏa mãn được. Các mệnh đề ngắn rất quan trọng trong các thuật toán cho SAT, bởi vì chúng dễ xử lý hơn các mệnh đề dài. Nhưng các mệnh đề dài không nhất thiết là xấu; chúng dễ được làm thỏa mãn hơn nhiều so với các mệnh đề ngắn.

Một chi tiết kỹ thuật nhỏ phát sinh khi ta xét độ dài mệnh đề: Mệnh đề hai ngôi $(x_1 \lor \bar{x}_2)$ trong (1) tương đương với mệnh đề ba ngôi $(x_1 \lor x_1 \lor \bar{x}_2)$ cũng như $(x_1 \lor \bar{x}_2 \lor \bar{x}_2)$ và các mệnh đề dài hơn chẳng hạn như $(x_1 \lor x_1 \lor x_1 \lor \bar{x}_2)$; vì vậy ta có thể coi nó như một mệnh đề có độ dài *bất kỳ* $\ge 2$. Nhưng khi ta nghĩ về các mệnh đề như những *tập hợp* các literal thay vì các phép OR của các literal, ta thường loại trừ các đa tập hợp chẳng hạn như $11\bar{2}$ hay $1\bar{2}\bar{2}$ vốn không phải là tập hợp; theo nghĩa đó một mệnh đề hai ngôi *không* phải là một trường hợp đặc biệt của một mệnh đề ba ngôi. Mặt khác, mọi mệnh đề hai ngôi $(x \lor y)$ đều có thể được thay thế bằng *hai* mệnh đề ba ngôi, $(x \lor y \lor z) \land (x \lor y \lor \bar{z})$, nếu $z$ là một biến khác; và mọi mệnh đề $k$ ngôi đều tương đương với phép AND của hai mệnh đề $(k + 1)$ ngôi. Do đó ta có thể giả sử, nếu muốn, rằng $k$SAT chỉ làm việc với các mệnh đề có độ dài bằng đúng $k$.

Một mệnh đề là hằng đúng (luôn được thỏa mãn) nếu nó chứa cả $v$ lẫn $\bar{v}$ đối với một biến $v$ nào đó. Các mệnh đề hằng đúng có thể được ký hiệu bởi $\wp$ (xem bài tập 7.1.4–222). Chúng không bao giờ ảnh hưởng đến một bài toán tính thỏa mãn được; vì vậy ta thường giả sử rằng các mệnh đề đầu vào của một thuật toán giải SAT bao gồm các literal phân biệt ngặt.

Khi thảo luận ngắn gọn về bài toán 3SAT trong Mục 7.1.1, chúng ta đã xem xét công thức 7.1.1–(32), "công thức thú vị ngắn nhất ở dạng 3CNF." Trong cách viết tốc ký

---
\* Nói một cách chặt chẽ, TAUT là coNP-đầy đủ, trong khi SAT là NP-đầy đủ; xem Mục 7.9.

<!-- [Vol. 4B | Book Page 188 | PDF Page 208] -->
<a id="page-188"></a>

mới của chúng ta, nó bao gồm tám mệnh đề không thỏa mãn được sau đây:
$$R = \{12\bar{3}, 23\bar{4}, 341, 4\bar{1}2, \bar{1}\bar{2}3, \bar{2}\bar{3}4, \bar{3}\bar{4}\bar{1}, \bar{4}1\bar{2}\}. \tag{6}$$
Tập hợp này tạo nên một ca kiểm thử nhỏ tuyệt vời, nên chúng ta sẽ thường xuyên nhắc đến nó ở bên dưới. (Chữ cái $R$ nhắc chúng ta nhớ rằng nó dựa trên thiết kế khối kết hợp 6.5–(13) của R. L. Rivest.) Bảy mệnh đề đầu tiên của $R$, cụ thể là
$$R' = \{12\bar{3}, 23\bar{4}, 341, 4\bar{1}2, \bar{1}\bar{2}3, \bar{2}\bar{3}4, \bar{3}\bar{4}\bar{1}\}, \tag{7}$$
cũng tạo nên dữ liệu kiểm thử rất đẹp; chúng chỉ được thỏa mãn bằng cách chọn các phần bù của các literal trong mệnh đề bị lược bỏ, cụ thể là $\{4, \bar{1}, 2\}$. Chính xác hơn, các literal $4$, $\bar{1}$, và $2$ là cần và đủ để phủ $R'$; ta cũng có thể đưa thêm hoặc $3$ hoặc $\bar{3}$ vào lời giải. Lưu ý rằng (6) đối xứng dưới phép hoán vị vòng $1 \to 2 \to 3 \to 4 \to \bar{1} \to \bar{2} \to \bar{3} \to \bar{4} \to 1$ của các literal; do đó, việc lược bỏ *bất kỳ* mệnh đề nào của (6) cũng mang lại một bài toán tính thỏa mãn được tương đương với (7).

**Một ví dụ đơn giản.** Các bộ giải SAT rất quan trọng bởi vì vô số bài toán đa dạng có thể dễ dàng được phát biểu theo kiểu Boole dưới dạng các phép AND của các phép OR. Chúng ta hãy bắt đầu với một câu đố nhỏ dẫn đến một họ các bài toán ví dụ giàu tính minh họa: *Hãy tìm một dãy nhị phân $x_1 \ldots x_8$ không có ba số $0$ cách đều nhau và không có ba số $1$ cách đều nhau.* Chẳng hạn, dãy $01001011$ gần như đạt yêu cầu; nhưng nó không thỏa mãn, bởi vì $x_2$, $x_5$, và $x_8$ là các số $1$ cách đều nhau.

Nếu ta cố gắng giải câu đố này bằng cách quay lui thủ công qua tất cả các dãy 8-bit theo thứ tự từ điển, ta thấy rằng $x_1 x_2 = 00$ ép buộc $x_3 = 1$. Sau đó $x_1 x_2 x_3 x_4 x_5 x_6 x_7 = 0010011$ khiến ta không còn lựa chọn nào cho $x_8$. Thêm một hoặc hai phút tính tay nữa cho thấy rằng câu đố chỉ có sáu lời giải, cụ thể là
$$00110011,\; 01011010,\; 01100110,\; 10011001,\; 10100101,\; 11001100. \tag{8}$$
Hơn nữa dễ thấy rằng không có lời giải nào trong số này có thể được mở rộng thành một dãy nhị phân thích hợp có độ dài $9$. Ta kết luận rằng *mọi dãy nhị phân $x_1 \ldots x_9$ đều chứa ba số $0$ cách đều nhau hoặc ba số $1$ cách đều nhau*.

Bây giờ hãy lưu ý rằng điều kiện $x_2 x_5 x_8 \ne 111$ cũng giống như mệnh đề Boole $(\bar{x}_2 \lor \bar{x}_5 \lor \bar{x}_8)$, tức là $\bar{2}\bar{5}\bar{8}$. Tương tự $x_2 x_5 x_8 \ne 000$ cũng giống như $258$. Vì vậy chúng ta vừa kiểm chứng được rằng $32$ mệnh đề sau đây là không thỏa mãn được:
$$\begin{gathered}
123, 234, \ldots, 789, 135, 246, \ldots, 579, 147, 258, 369, 159, \\
\bar{1}\bar{2}\bar{3}, \bar{2}\bar{3}\bar{4}, \ldots, \bar{7}\bar{8}\bar{9}, \bar{1}\bar{3}\bar{5}, \bar{2}\bar{4}\bar{6}, \ldots, \bar{5}\bar{7}\bar{9}, \bar{1}\bar{4}\bar{7}, \bar{2}\bar{5}\bar{8}, \bar{3}\bar{6}\bar{9}, \bar{1}\bar{5}\bar{9}.
\end{gathered} \tag{9}$$

Kết quả này là một trường hợp đặc biệt của một định lý tổng quát đúng cho hai số nguyên dương $j$ và $k$ bất kỳ cho trước: *Nếu $n$ đủ lớn, mọi dãy nhị phân $x_1 \ldots x_n$ đều chứa hoặc $j$ số $0$ cách đều nhau hoặc $k$ số $1$ cách đều nhau (hoặc cả hai).* Số $n$ nhỏ nhất như vậy được ký hiệu bởi $W(j, k)$ để vinh danh B. L. van der Waerden, người đã chứng minh một kết quả thậm chí còn tổng quát hơn (xem bài tập 2.3.4.3–6): *Nếu $n$ đủ lớn, và nếu $k_0$, $\ldots$, $k_{b-1}$ là các số nguyên dương, thì mọi dãy $b$-phân $x_1 \ldots x_n$ đều chứa $k_a$ chữ số $a$ cách đều nhau đối với một chữ số $a$ nào đó, $0 \le a < b$.* Số $n$ nhỏ nhất như vậy là $W(k_0, \ldots, k_{b-1})$.

Theo đó chúng ta hãy định nghĩa tập hợp các mệnh đề sau đây khi $j, k, n > 0$:
$$\begin{aligned}
\textit{waerden}(j, k; n) &= \bigl\{(x_i \lor x_{i+d} \lor \cdots \lor x_{i+(j-1)d}) \bigm| 1 \le i \le n - (j - 1)d,\; d \ge 1\bigr\} \\
&\cup \bigl\{(\bar{x}_i \lor \bar{x}_{i+d} \lor \cdots \lor \bar{x}_{i+(k-1)d}) \bigm| 1 \le i \le n - (k - 1)d,\; d \ge 1\bigr\}.
\end{aligned} \tag{10}$$

<!-- [Vol. 4B | Book Page 189 | PDF Page 209] -->
<a id="page-189"></a>

$32$ mệnh đề trong (9) là $\textit{waerden}(3, 3; 9)$; và tổng quát $\textit{waerden}(j, k; n)$ là một thực thể hấp dẫn của SAT, thỏa mãn được khi và chỉ khi $n < W(j, k)$.

Hiển nhiên là $W(1, k) = k$ và $W(2, k) = 2k - [k\text{ chẵn}]$; nhưng khi $j$ và $k$ vượt quá $2$ thì các số $W(j, k)$ trở nên khá bí ẩn. Chúng ta đã thấy rằng $W(3, 3) = 9$, và các giá trị không tầm thường sau đây hiện đã được biết:
$$\begin{array}{r@{\;=\;}*{17}{c}}
k & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 \\
W(3, k) & 9 & 18 & 22 & 32 & 46 & 58 & 77 & 97 & 114 & 135 & 160 & 186 & 218 & 238 & 279 & 312 & 349 \\
W(4, k) & 18 & 35 & 55 & 73 & 109 & 146 & 309 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} \\
W(5, k) & 22 & 55 & 178 & 206 & 260 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} \\
W(6, k) & 32 & 73 & 206 & 1132 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?}
\end{array}$$
V. Chvátal đã mở đầu việc nghiên cứu $W(j, k)$ bằng cách tính các giá trị cho $j + k \le 9$ cũng như $W(3, 7)$ [*Combinatorial Structures and Their Applications* (1970), 31–33]. Hầu hết các giá trị lớn trong bảng này đã được tính bởi các bộ giải SAT tối tân [xem M. Kouril và J. L. Paul, *Experimental Math.* **17** (2008), 53–61; M. Kouril, *Integers* **12** (2012), A46:1–A46:13]. Các mục trong bảng ứng với $j = 3$ gợi ý rằng ta có thể có $W(3, k) < k^2$ khi $k > 4$, nhưng điều đó không đúng: Các bộ giải SAT cũng đã được sử dụng để thiết lập các cận dưới
$$\begin{array}{r*{11}{c}}
k = & 20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 & 29 & 30 \\
W(3, k) \ge & 389 & 416 & 464 & 516 & 593 & 656 & 727 & 770 & 827 & 868 & 903
\end{array}$$
(mà trên thực tế có thể chính là các giá trị thực sự cho miền giá trị này của $k$); xem T. Ahmed, O. Kullmann, và H. Snevily [*Discrete Applied Math.* **174** (2014), 27–51].

Lưu ý rằng các literal trong mọi mệnh đề của $\textit{waerden}(j, k; n)$ đều có cùng dấu: Chúng hoặc toàn dương hoặc toàn âm. Tính chất "đơn điệu" này có làm cho bài toán SAT dễ hơn chút nào không? Đáng tiếc là không: Bài tập 10 chứng minh rằng *bất kỳ* tập hợp mệnh đề nào cũng có thể được chuyển đổi thành một tập hợp các mệnh đề đơn điệu tương đương.

**Phủ chính xác.** Các bài toán phủ chính xác mà chúng ta đã giải bằng "liên kết nhảy múa" trong Mục 7.2.2.1 có thể dễ dàng được phát biểu lại thành các thực thể của SAT và chuyển giao cho các bộ giải SAT. Chẳng hạn, ta hãy nhìn lại các cặp Langford, nhiệm vụ đặt hai số $1$, hai số $2$, $\ldots$, hai số $n$ vào $2n$ khe sao cho có đúng $k$ khe xen giữa hai lần xuất hiện của $k$, với mỗi $k$. Bài toán phủ chính xác tương ứng khi $n = 3$ có chín mục (items) và tám tùy chọn (options) (xem 7.2.2.1–(17)):
$$`d_1\,s_1\,s_3\text{'},\; `d_1\,s_2\,s_4\text{'},\; `d_1\,s_3\,s_5\text{'},\; `d_1\,s_4\,s_6\text{'},\; `d_2\,s_1\,s_4\text{'},\; `d_2\,s_2\,s_5\text{'},\; `d_2\,s_3\,s_6\text{'},\; `d_3\,s_1\,s_5\text{'}. \tag{11}$$
Các mục là $d_i$ với $1 \le i \le 3$ và $s_j$ với $1 \le j \le 6$; tùy chọn '$d_i\,s_j\,s_k$' có nghĩa là chữ số $i$ được đặt vào các khe $j$ và $k$. Tính đối xứng trái-phải cho phép ta lược bỏ tùy chọn '$d_3\,s_2\,s_6$' khỏi đặc tả này.

Chúng ta muốn chọn các tùy chọn của (11) sao cho mỗi mục xuất hiện đúng một lần. Giả sử biến Boole $x_j$ có nghĩa là 'chọn tùy chọn $j$', với $1 \le j \le 8$; khi đó bài toán là làm thỏa mãn chín ràng buộc
$$\begin{aligned}
S_1(x_1, x_2, x_3, x_4) &\land S_1(x_5, x_6, x_7) \land S_1(x_8) \\
&\land S_1(x_1, x_5, x_8) \land S_1(x_2, x_6) \land S_1(x_1, x_3, x_7) \\
&\qquad\qquad \land S_1(x_2, x_4, x_5) \land S_1(x_3, x_6, x_8) \land S_1(x_4, x_7),
\end{aligned} \tag{12}$$

<!-- [Vol. 4B | Book Page 190 | PDF Page 210] -->
<a id="page-190"></a>

một ràng buộc cho mỗi mục. (Ở đây, như thường lệ, $S_1(y_1, \ldots, y_p)$ ký hiệu hàm đối xứng $[y_1 + \cdots + y_p = 1]$.) Chẳng hạn, ta phải có $x_5 + x_6 + x_7 = 1$, bởi vì mục $d_2$ xuất hiện trong các tùy chọn $5$, $6$, và $7$ của (11).

Một trong những cách đơn giản nhất để biểu diễn hàm Boole đối xứng $S_1$ dưới dạng một phép AND của các phép OR là sử dụng $1 + \binom{p}{2}$ mệnh đề:
$$S_1(y_1, \ldots, y_p) = (y_1 \lor \cdots \lor y_p) \land \bigwedge_{1 \le j < k \le p} (\bar{y}_j \lor \bar{y}_k). \tag{13}$$
"Ít nhất một trong các $y$ là đúng, nhưng không có hai $y$ nào cùng đúng." Khi đó (12) trở thành, theo cách viết tốc ký,
$$\begin{aligned}
\bigl\{1234, \bar{1}\bar{2}, \bar{1}\bar{3}, \bar{1}\bar{4}, \bar{2}\bar{3}, \bar{2}\bar{4}, \bar{3}\bar{4}, 567, \bar{5}\bar{6}, \bar{5}\bar{7}, \bar{6}\bar{7}, 8,& \\
158, \bar{1}\bar{5}, \bar{1}\bar{8}, \bar{5}\bar{8}, 26, \bar{2}\bar{6}, 137, \bar{1}\bar{3}, \bar{1}\bar{7}, \bar{3}\bar{7},& \\
245, \bar{2}\bar{4}, \bar{2}\bar{5}, \bar{4}\bar{5}, 368, \bar{3}\bar{6}, \bar{3}\bar{8}, \bar{6}\bar{8}, 47, \bar{4}\bar{7}&\bigr\};
\end{aligned} \tag{14}$$
chúng ta sẽ gọi các mệnh đề này là $\textit{langford}(3)$. (Lưu ý rằng chỉ có $30$ mệnh đề trong số chúng là thực sự phân biệt, bởi vì $\bar{1}\bar{3}$ và $\bar{2}\bar{4}$ xuất hiện hai lần.) Bài tập 13 định nghĩa $\textit{langford}(n)$; ta biết từ bài tập 7–1 rằng $\textit{langford}(n)\text{ thỏa mãn được} \iff n \bmod 4 = 0\text{ hoặc } 3$.

Mệnh đề một ngôi $8$ trong (14) cho ta biết ngay lập tức rằng $x_8 = 1$. Sau đó từ các mệnh đề hai ngôi $\bar{1}\bar{8}$, $\bar{5}\bar{8}$, $\bar{3}\bar{8}$, $\bar{6}\bar{8}$ ta có $x_1 = x_5 = x_3 = x_6 = 0$. Mệnh đề ba ngôi $137$ tiếp đó kéo theo $x_7 = 1$; cuối cùng $x_4 = 0$ (từ $\bar{4}\bar{7}$) và $x_2 = 1$ (từ $1234$). Các tùy chọn $8$, $7$, và $2$ của (11) bây giờ cho ta cặp ghép Langford mong muốn $3\,1\,2\,1\,3\,2$.

Nhân tiện, hàm $S_1(y_1, y_2, y_3, y_4, y_5)$ cũng có thể được biểu diễn dưới dạng
$$\begin{aligned}
(y_1 \lor y_2 \lor y_3 \lor y_4 \lor y_5) &\land (\bar{y}_1 \lor \bar{y}_2) \land (\bar{y}_1 \lor \bar{y}_3) \land (\bar{y}_1 \lor \bar{t}) \\
&\land (\bar{y}_2 \lor \bar{y}_3) \land (\bar{y}_2 \lor \bar{t}) \land (\bar{y}_3 \lor \bar{t}) \land (t \lor \bar{y}_4) \land (t \lor \bar{y}_5) \land (\bar{y}_4 \lor \bar{y}_5),
\end{aligned}$$
trong đó $t$ là một biến mới. Tổng quát, nếu $p$ trở nên lớn, ta có thể biểu diễn $S_1(y_1, \ldots, y_p)$ chỉ với $3p - 5$ mệnh đề thay vì $\binom{p}{2} + 1$, bằng cách sử dụng $\lfloor(p - 3)/2\rfloor$ biến mới như được giải thích trong bài tập 12. Khi cách mã hóa thay thế này được dùng để biểu diễn các cặp Langford bậc $n$, ta sẽ gọi các mệnh đề thu được là $\textit{langford}'(n)$.

Liệu các bộ giải SAT làm việc tốt hơn với các mệnh đề $\textit{langford}(n)$ hay $\textit{langford}'(n)$? Hãy đón xem: Chúng ta sẽ tìm hiểu ở phần sau.

**Tô màu đồ thị.** Bài toán cổ điển về việc tô màu một đồ thị bằng nhiều nhất $d$ màu là một nguồn phong phú khác cung cấp các ví dụ chuẩn (benchmark) cho các bộ giải SAT. Nếu đồ thị có $n$ đỉnh $V$, ta có thể đưa vào $nd$ biến $v_j$, với $v \in V$ và $1 \le j \le d$, biểu thị rằng $v$ có màu $j$; các mệnh đề thu được khá đơn giản:
$$\begin{aligned}
(v_1 \lor v_2 \lor \cdots \lor v_d) &\text{ với } v \in V \text{ ("mọi đỉnh có ít nhất một màu"); } \tag{15} \\
(\bar{u}_j \lor \bar{v}_j) &\text{ với } u \mathrel{\text{---}} v,\; 1 \le j \le d \text{ ("các đỉnh kề nhau có màu khác nhau"). } \tag{16}
\end{aligned}$$
Ta cũng có thể thêm $n\binom{d}{2}$ mệnh đề gọi là *các mệnh đề loại trừ* (exclusion clauses)
$$(\bar{v}_i \lor \bar{v}_j) \text{ với } v \in V,\; 1 \le i < j \le d \text{ ("mọi đỉnh có nhiều nhất một màu"); } \tag{17}$$
nhưng chúng là tùy chọn, bởi vì các đỉnh có nhiều hơn một màu là vô hại. Thực vậy, nếu ta tìm được một nghiệm với $v_1 = v_2 = 1$, ta sẽ càng vui hơn, bởi vì nó cho ta tới *hai* cách hợp lệ để tô màu đỉnh $v$. (Xem bài tập 14.)


<!-- [Vol. 4B | Book Page 191 | PDF Page 211] -->
<a id="page-191"></a>

![Fig. 76. The McGregor graph of order 10. Each region of this "map" is identified by a two-digit hexadecimal code. Can you color the regions with four colors, never using the same color for two adjacent regions?](../../assets/vol4b/v4b_p191_fig_76_mcgregor.png)

**Hình 76.** Đồ thị McGregor cấp $10$. Mỗi miền của "bản đồ" này được định danh bởi một mã thập lục phân hai chữ số. Bạn có thể tô các miền bằng bốn màu, không bao giờ dùng cùng một màu cho hai miền kề nhau hay không?

Martin Gardner đã làm cả thế giới kinh ngạc vào năm 1975 khi ông thông báo [*Scientific American* **232**, 4 (Tháng 4 năm 1975), 126–130] rằng một phép tô màu hợp lệ cho bản đồ phẳng trong Hình 76 đòi hỏi tới *năm* màu phân biệt, qua đó bác bỏ giả thuyết bốn màu tồn tại từ lâu. (Trong cùng chuyên mục đó ông cũng trích dẫn một số "sự thật" khác được cho là đã được khám phá vào năm 1974: (i) $e^{\pi\sqrt{163}}$ là một số nguyên; (ii) tốt-lên-h4 ('h4') là một nước đi đầu tiên tất thắng trong cờ vua; (iii) thuyết tương đối hẹp có một lỗ hổng chí mạng; (iv) Leonardo da Vinci đã phát minh ra bồn cầu xả nước; và (v) Robert Ripoff đã chế tạo ra một động cơ chạy hoàn toàn bằng năng lượng tâm linh. Hàng ngàn độc giả đã không nhận ra rằng họ vừa bị lừa ngày Cá tháng Tư!)

Bản đồ trong Hình 76 thực ra *có thể* tô được bằng 4 màu; qua đây bạn được thử thách hãy khám phá ra một cách thích hợp để làm điều này, trước khi lật xem lời giải của bài tập 18. Thực vậy, giả thuyết bốn màu đã trở thành Định lý Bốn Màu vào năm 1976, như đã đề cập trong Mục 7. May mắn thay kết quả đó vẫn chưa được biết vào tháng 4 năm 1975; nếu không thì đồ thị thú vị này có lẽ đã chẳng bao giờ xuất hiện trên mặt báo. Đồ thị của McGregor có $110$ đỉnh (miền) và $324$ cạnh (sự kề nhau giữa các miền); do đó (15) và (16) mang lại $110 + 1296 = 1406$ mệnh đề trên $440$ biến, mà một bộ giải SAT hiện đại có thể giải quyết gọn lẹ.

Chúng ta cũng có thể đi xa hơn nhiều và giải những bài toán sẽ cực kỳ khó nếu làm bằng tay. Chẳng hạn, ta có thể thêm các ràng buộc để giới hạn số lượng các miền nhận một màu cụ thể. Randal Bryant đã khai thác ý tưởng này vào năm 2010 để khám phá ra rằng có một phép tô bốn màu cho Hình 76 chỉ sử dụng một trong các màu đúng $7$ lần (xem bài tập 17). Phép tô màu của ông, trên thực tế, là duy nhất, và nó dẫn đến một cách tường minh để tô 4 màu cho các đồ thị McGregor ở mọi cấp $n \ge 3$ (bài tập 18).

Các ràng buộc bổ sung như vậy có thể được sinh theo nhiều cách. Chẳng hạn, ta có thể nối thêm $\binom{110}{8}$ mệnh đề, một mệnh đề cho mỗi cách chọn $8$ miền, quy định rằng $8$ miền đó không cùng được tô màu $1$. Nhưng không, tốt hơn hết là ta nên gạch bỏ ý tưởng đó đi: $\binom{110}{8} = 409{,}705{,}619{,}895$. Ngay cả khi ta chỉ giới hạn trong $74{,}792{,}876{,}790$ tập hợp gồm $8$ miền *độc lập*, ta vẫn sẽ phải đối mặt với quá nhiều mệnh đề.

<!-- [Vol. 4B | Book Page 192 | PDF Page 212] -->
<a id="page-192"></a>

Một cách thú vị theo định hướng SAT để đảm bảo rằng $x_1 + \cdots + x_n$ tối đa là $r$, hoạt động tốt khi $n$ và $r$ khá lớn, đã được tìm ra bởi C. Sinz [*LNCS* **3709** (2005), 827–831]. Phương pháp của ông đưa vào $(n - r)r$ biến mới $s_j^k$ với $1 \le j \le n - r$ và $1 \le k \le r$. Nếu $F$ là một bài toán tính thỏa mãn được bất kỳ và nếu ta thêm $(n - r - 1)r + (n - r)(r + 1)$ mệnh đề
$$\begin{aligned}
(\bar{s}_j^k \lor s_{j+1}^k), \qquad &\text{với } 1 \le j < n - r \text{ và } 1 \le k \le r, \tag{18} \\
(\bar{x}_{j+k} \lor \bar{s}_j^k \lor s_j^{k+1}), \qquad &\text{với } 1 \le j \le n - r \text{ và } 0 \le k \le r, \tag{19}
\end{aligned}$$
trong đó $\bar{s}_j^k$ được lược bỏ khi $k = 0$ và $s_j^{k+1}$ được lược bỏ khi $k = r$, thì tập hợp mệnh đề mới là thỏa mãn được khi và chỉ khi $F$ thỏa mãn được với $x_1 + \cdots + x_n \le r$. (Xem bài tập 26.) Với sơ đồ này ta có thể giới hạn số lượng các miền được tô màu đỏ của đồ thị McGregor ở mức tối đa là $7$ bằng cách nối thêm $1538$ mệnh đề theo $721$ biến mới.

Một cách khác để đạt được cùng mục tiêu, hóa ra thậm chí còn tốt hơn, đã được đề xuất bởi O. Bailleux và Y. Boufkhad [*LNCS* **2833** (2003), 108–122]. Phương pháp của họ hơi khó mô tả hơn một chút, nhưng vẫn dễ cài đặt: Hãy xét một cây nhị phân hoàn chỉnh có $n - 1$ nút trong được đánh số từ $1$ đến $n - 1$, và $n$ lá được đánh số từ $n$ đến $2n - 1$; các con của nút $k$, với $1 \le k < n$, là các nút $2k$ và $2k + 1$ (xem 2.3.4.5–(5)). Ta lập các biến mới $b_j^k$ với $1 < k < n$ và $1 \le j \le t_k$, trong đó $t_k$ là giá trị nhỏ hơn giữa $r$ và số lượng lá nằm phía dưới nút $k$. Khi đó các mệnh đề sau đây, được giải thích trong bài tập 27, sẽ hoàn thành công việc:
$$\begin{aligned}
(\bar{b}_i^{2k} \lor \bar{b}_j^{2k+1} \lor b_{i+j}^k), \;\; &\text{với } 0 \le i \le t_{2k},\; 0 \le j \le t_{2k+1},\; 1 \le i + j \le t_k + 1,\; 1 < k < n; \tag{20} \\
(\bar{b}_i^2 \lor \bar{b}_j^3), \qquad\;\; &\text{với } 0 \le i \le t_2,\; 0 \le j \le t_3,\; i + j = r + 1. \tag{21}
\end{aligned}$$
Trong các công thức này ta đặt $t_k = 1$ và $b_1^k = x_{k-n+1}$ với $n \le k < 2n$; tất cả các literal $\bar{b}_0^k$ và $b_{r+1}^k$ đều được lược bỏ. Việc áp dụng (20) và (21) cho đồ thị của McGregor, với $n = 110$ và $r = 7$, chỉ mang lại $1216$ mệnh đề mới theo $399$ biến mới.

Các ý tưởng tương tự cũng áp dụng được khi ta muốn đảm bảo rằng $x_1 + \cdots + x_n$ *ít nhất* là $r$, nhờ đồng nhất thức $S_{\ge r}(x_1, \ldots, x_n) = S_{\le n-r}(\bar{x}_1, \ldots, \bar{x}_n)$. Và bài tập 30 xem xét trường hợp dấu bằng, khi mục tiêu của chúng ta là làm cho $x_1 + \cdots + x_n = r$. Chúng ta sẽ thảo luận về các cách mã hóa khác cho những ràng buộc lực lượng (cardinality constraints) như vậy ở bên dưới.

**Phân tích số nguyên thành nhân tử.** Tiếp theo trong chương trình nghị sự của chúng ta là một họ các thực thể SAT mang một sắc thái hoàn toàn khác. *Cho một số nguyên nhị phân $(m + n)$-bit $z = (z_{m+n} \ldots z_2 z_1)_2$, liệu có tồn tại các số nguyên $x = (x_m \ldots x_1)_2$ và $y = (y_n \ldots y_1)_2$ sao cho $z = x \times y$ hay không?* Chẳng hạn, nếu $m = 2$ và $n = 3$, chúng ta muốn đảo ngược phép nhân nhị phân
$$\begin{array}{r@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c}
& & & y_3 & y_2 & y_1 \\
\times & & & & x_2 & x_1 \\ \cline{2-6}
& & & a_3 & a_2 & a_1 \\
& & b_3 & b_2 & b_1 & \\ \cline{2-5}
& c_3 & c_2 & c_1 & & \\ \cline{2-6}
& z_5 & z_4 & z_3 & z_2 & z_1
\end{array}
\qquad
\begin{aligned}
(a_3 a_2 a_1)_2 &= (y_3 y_2 y_1)_2 \times x_1 \\
(b_3 b_2 b_1)_2 &= (y_3 y_2 y_1)_2 \times x_2
\end{aligned}
\qquad
\begin{aligned}
z_1 &= a_1 \\
(c_1 z_2)_2 &= a_2 + b_1 \\
(c_2 z_3)_2 &= a_3 + b_2 + c_1 \\
(c_3 z_4)_2 &= b_3 + c_2 \\
z_5 &= c_3
\end{aligned} \tag{22}$$
khi các bit $z$ đã được cho trước. Bài toán này thỏa mãn được khi $z = 21 = (10101)_2$, theo nghĩa là tồn tại các giá trị nhị phân thích hợp $x_1$, $x_2$, $y_1$, $y_2$, $y_3$, $a_1$, $a_2$, $a_3$, $b_1$, $b_2$, $b_3$, $c_1$, $c_2$, $c_3$ thực sự làm thỏa mãn các phương trình này. Nhưng nó không thỏa mãn được khi $z = 19 = (10011)_2$.

<!-- [Vol. 4B | Book Page 193 | PDF Page 213] -->
<a id="page-193"></a>

Các tính toán số học như (22) dễ dàng được biểu diễn theo các mệnh đề có thể đưa vào một bộ giải SAT: Trước hết ta đặc tả phép tính bằng cách xây dựng một chuỗi Boole (Boolean chain), sau đó ta mã hóa mỗi bước của chuỗi thành một vài mệnh đề. Một chuỗi như vậy, nếu ta đồng nhất $a_1$ với $z_1$ và $c_3$ với $z_5$, là
$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
z_1 \leftarrow x_1 \land y_1, & b_1 \leftarrow x_2 \land y_1, & z_2 \leftarrow a_2 \oplus b_1, & s \leftarrow a_3 \oplus b_2, & z_3 \leftarrow s \oplus c_1, & z_4 \leftarrow b_3 \oplus c_2, \\
a_2 \leftarrow x_1 \land y_2, & b_2 \leftarrow x_2 \land y_2, & c_1 \leftarrow a_2 \land b_1, & p \leftarrow a_3 \land b_2, & q \leftarrow s \land c_1, & z_5 \leftarrow b_3 \land c_2, \\
a_3 \leftarrow x_1 \land y_3, & b_3 \leftarrow x_2 \land y_3, & & & c_2 \leftarrow p \lor q, &
\end{array} \tag{23}$$
sử dụng một "bộ cộng đầy đủ" (full adder) để tính $c_2 z_3$ và các "bộ cộng nửa" (half adders) để tính $c_1 z_2$ và $c_3 z_4$ (xem 7.1.2–(23) và (24)). Và chuỗi đó tương đương với $49$ mệnh đề
$$(x_1 \lor \bar{z}_1) \land (y_1 \lor \bar{z}_1) \land (\bar{x}_1 \lor \bar{y}_1 \lor z_1) \land \cdots \land (\bar{b}_3 \lor \bar{c}_2 \lor \bar{z}_4) \land (b_3 \lor \bar{z}_5) \land (c_2 \lor \bar{z}_5) \land (\bar{b}_3 \lor \bar{c}_2 \lor z_5)$$
thu được bằng cách khai triển các phép tính sơ cấp theo các quy tắc đơn giản:
$$\begin{aligned}
t \leftarrow u \land v &\text{ trở thành } (u \lor \bar{t}) \land (v \lor \bar{t}) \land (\bar{u} \lor \bar{v} \lor t); \\
t \leftarrow u \lor v &\text{ trở thành } (\bar{u} \lor t) \land (\bar{v} \lor t) \land (u \lor v \lor \bar{t}); \\
t \leftarrow u \oplus v &\text{ trở thành } (\bar{u} \lor v \lor t) \land (u \lor \bar{v} \lor t) \land (u \lor v \lor \bar{t}) \land (\bar{u} \lor \bar{v} \lor \bar{t}).
\end{aligned} \tag{24}$$
Để hoàn tất việc đặc tả bài toán phân tích nhân tử này khi, chẳng hạn, $z = (10101)_2$, ta chỉ cần nối thêm các mệnh đề một ngôi $(z_5) \land (\bar{z}_4) \land (z_3) \land (\bar{z}_2) \land (z_1)$.

Các nhà lôgic học từ lâu đã biết rằng các bước tính toán có thể dễ dàng được biểu diễn dưới dạng hội của các mệnh đề. Các quy tắc chẳng hạn như (24) ngày nay được gọi là *mã hóa Tseytin* (Tseytin encoding), đặt theo tên của Gregory Tseytin (1966). Biểu diễn của chúng ta cho một bài toán phân tích nhân tử năm bit nhỏ thành $49 + 5$ mệnh đề có vẻ không hiệu quả lắm; nhưng chúng ta sẽ sớm thấy rằng phép phân tích nhân tử $m$-bit nhân $n$-bit tương ứng với một bài toán tính thỏa mãn được có ít hơn $6mn$ biến, và ít hơn $20mn$ mệnh đề có độ dài từ $3$ trở xuống.

> *Ngay cả khi hệ thống có hàng trăm hay hàng ngàn công thức,*
> *nó vẫn có thể được đưa về dạng chuẩn hội "từng mảnh một",*
> *mà không cần bất kỳ phép "nhân bung ra" nào.*
> — MARTIN DAVIS và HILARY PUTNAM (1958)

Giả sử $m \le n$. Cách dễ nhất để thiết lập các chuỗi Boole cho phép nhân có lẽ là sử dụng một sơ đồ bắt nguồn từ cuốn *Rabdologiæ* (Edinburgh, 1617), trang 137–143 của John Napier, như đã được hiện đại hóa bởi Luigi Dadda [*Alta Frequenza* **34** (1964), 349–356]: Trước hết ta lập tất cả $mn$ tích $x_i \land y_j$, đặt mỗi bit như vậy vào $\textit{bin}[i + j]$, là một trong $m + n$ "ngăn" (bins) chứa các bit cần được cộng lại ứng với một lũy thừa cụ thể của $2$ trong hệ đếm nhị phân. Các ngăn sẽ chứa lần lượt $(0, 1, 2, \ldots, m, m, \ldots, m, \ldots, 2, 1)$ bit tại thời điểm này, với $n - m + 1$ lần xuất hiện của "$m$" ở giữa. Bây giờ ta xét $\textit{bin}[k]$ với $k = 2$, $3$, $\ldots\,$. Nếu $\textit{bin}[k]$ chứa một bit duy nhất $b$, ta chỉ cần đặt $z_{k-1} \leftarrow b$. Nếu nó chứa hai bit $\{b, b'\}$, ta dùng một bộ cộng nửa để tính $z_{k-1} \leftarrow b \oplus b'$, $c \leftarrow b \land b'$, và ta đặt bit nhớ $c$ vào $\textit{bin}[k + 1]$. Ngược lại $\textit{bin}[k]$ chứa $t \ge 3$ bit; ta chọn ba bit bất kỳ trong số chúng, giả sử $\{b, b', b''\}$, và lấy chúng ra khỏi ngăn. Khi đó bằng một bộ cộng đầy đủ ta tính $r \leftarrow b \oplus b' \oplus b''$ và $c \leftarrow \langle bb'b'' \rangle$, sao cho $b + b' + b'' = r + 2c$; rồi ta đặt $r$ vào $\textit{bin}[k]$, $c$ vào $\textit{bin}[k + 1]$. Việc này làm giảm $t$ đi $2$, nên cuối cùng ta sẽ tính được $z_{k-1}$. Bài tập 41 định lượng chính xác khối lượng tính toán có liên quan.

<!-- [Vol. 4B | Book Page 194 | PDF Page 214] -->
<a id="page-194"></a>

Phương pháp mã hóa phép nhân thành các mệnh đề này khá linh hoạt, vì ta được phép chọn *bất kỳ* ba bit nào từ $\textit{bin}[k]$ bất cứ khi nào có mặt từ bốn bit trở lên. Ta có thể sử dụng chiến lược vào-trước-ra-trước (FIFO), luôn chọn các bit từ "phía sau" và đặt tổng của chúng vào "phía trước"; hoặc ta có thể làm việc theo kiểu vào-sau-ra-trước (LIFO), về bản chất là coi $\textit{bin}[k]$ như một ngăn xếp thay vì một hàng đợi. Ta cũng có thể chọn các bit một cách ngẫu nhiên, để xem liệu điều này có làm cho bộ giải SAT của chúng ta vui hơn chút nào không. Ở phần sau của mục này chúng ta sẽ nhắc đến các mệnh đề biểu diễn bài toán phân tích nhân tử bằng cách gọi chúng lần lượt là $\textit{factor\_fifo}(m, n, z)$, $\textit{factor\_lifo}(m, n, z)$, hoặc $\textit{factor\_rand}(m, n, z, s)$, trong đó $s$ là một hạt giống (seed) cho bộ sinh số ngẫu nhiên được dùng để sinh ra chúng.

Thật đáng kinh ngạc khi nhận ra rằng các con số có thể được phân tích thành nhân tử mà không cần sử dụng bất kỳ lý thuyết số nào! Không có ước chung lớn nhất, không có ứng dụng của các định lý Fermat, v.v., xuất hiện ở bất cứ đâu. Chúng ta không cung cấp bất kỳ gợi ý nào cho bộ giải ngoại trừ một mớ các công thức Boole hoạt động gần như mù quáng ở cấp độ bit. Ấy vậy mà các nhân tử vẫn được tìm ra.

Tất nhiên chúng ta không thể kỳ vọng phương pháp này cạnh tranh được với các thuật toán phân tích nhân tử tinh vi của Mục 4.5.4. Nhưng bài toán phân tích nhân tử thực sự chứng minh tính linh hoạt tuyệt vời của các mệnh đề. Và các mệnh đề của nó có thể được kết hợp với *những* ràng buộc khác vượt xa bất kỳ bài toán nào mà chúng ta từng nghiên cứu trước đây.

**Kiểm thử lỗi (Fault testing).** Rất nhiều thứ có thể trục trặc khi các vi mạch máy tính được sản xuất trong "thế giới thực", vì vậy từ lâu các kỹ sư đã quan tâm đến việc xây dựng các mẫu kiểm thử (test patterns) để kiểm tra tính đúng đắn của một mạch điện cụ thể. Chẳng hạn, giả sử rằng tất cả ngoại trừ một trong các phần tử lôgic đang hoạt động bình thường trong một vi mạch nào đó; tuy nhiên, phần tử bị hỏng lại bị kẹt: Đầu ra của nó là hằng số, luôn luôn giữ nguyên bất kể các đầu vào được đưa tới nó là gì. Một sự cố như vậy được gọi là một *lỗi kẹt đơn* (single-stuck-at fault).

![Fig. 77. A circuit that corresponds to (23).](../../assets/vol4b/v4b_p194_fig_77_circuit.png)

**Hình 77.** Một mạch điện tương ứng với (23).

Hình 77 minh họa chi tiết một mạch số điển hình: Nó cài đặt $15$ phép toán Boole của (23) dưới dạng một mạng tạo ra năm tín hiệu đầu ra $z_5 z_4 z_3 z_2 z_1$ từ năm đầu vào $y_3 y_2 y_1 x_2 x_1$. Ngoài việc có $15$ cổng AND, OR, và XOR, mỗi cổng biến đổi hai đầu vào thành một đầu ra, nó còn có $15$ cổng "rẽ nhánh" (fanout gates — được biểu thị bằng các dấu chấm tại các điểm nối), mỗi cổng tách một đầu vào thành hai đầu ra. Kết quả là nó bao gồm $50$ tín hiệu lôgic có khả năng phân biệt nhau, một tín hiệu cho mỗi "dây dẫn" (wire) bên trong. Bài tập 47 chỉ ra rằng một mạch có $m$ đầu ra, $n$ đầu vào, và $g$ cổng 2-ra-1 thông thường sẽ có $g + m - n$ cổng rẽ nhánh và $3g + 2m - n$ dây dẫn. Một mạch có $w$ dây dẫn có $2w$ lỗi kẹt đơn khả dĩ, cụ thể là $w$ lỗi trong đó tín hiệu trên một dây dẫn bị kẹt ở $0$ và $w$ lỗi nữa trong đó nó bị kẹt ở $1$.

Bảng 1 hiển thị $101$ kịch bản có thể xảy ra khi $50$ dây dẫn của Hình 77 được kích hoạt bởi một dãy đầu vào cụ thể, giả sử rằng có nhiều

<!-- [Vol. 4B | Book Page 195 | PDF Page 215] -->
<a id="page-195"></a>

**Bảng 1**
CÁC LỖI KẸT ĐƠN TRONG HÌNH 77 KHI $x_2 x_1 = 11$, $y_3 y_2 y_1 = 110$

![Table 1: Single-stuck-at faults in Figure 77](../../assets/vol4b/v4b_p195_table_1_faults.png)

$$\begin{array}{r@{\;\leftarrow\;}l@{\;\;}c@{\;\;}l}
\multicolumn{2}{l}{} & \text{OK} & x_1\,x_1^1\,x_1^2\,x_1^3\,x_1^4\,x_2\,x_2^1\,x_2^2\,x_2^3\,x_2^4\,y_1\,y_1^1\,y_1^2\,y_2\,y_2^1\,y_2^2\,y_3\,y_3^1\,y_3^2\,z_1\,a_2\,a_2^1\,a_2^2\,a_3\,a_3^1\,a_3^2\,b_1\,b_1^1\,b_1^2\,b_2\,b_2^1\,b_2^2\,b_3\,b_3^1\,b_3^2\,z_2\,c_1\,c_1^1\,c_1^2\,s\,s^1\,s^2\,p\,z_3\,q\,c_2\,c_2^1\,c_2^2\,z_4\,z_5 \\ \hline
x_1 & \text{input} & 1 & \mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^1 & x_1 & 1 & \mathtt{01}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^2 & x_1 & 1 & \mathtt{0111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^3 & x_1^1 & 1 & \mathtt{010111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^4 & x_1^1 & 1 & \mathtt{01011111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2 & \text{input} & 1 & \mathtt{1111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^1 & x_2 & 1 & \mathtt{111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^2 & x_2 & 1 & \mathtt{11111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^3 & x_2^1 & 1 & \mathtt{1111111111010111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^4 & x_2^1 & 1 & \mathtt{111111111101011111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
y_1 & \text{input} & 0 & \mathtt{00000000000000000000}\mathbf{01}\mathtt{000000000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_1^1 & y_1 & 0 & \mathtt{0000000000000000000001}\mathbf{01}\mathtt{0000000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_1^2 & y_1 & 0 & \mathtt{000000000000000000000100}\mathbf{01}\mathtt{00000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_2 & \text{input} & 1 & \mathtt{11111111111111111111111111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111} \\
y_2^1 & y_2 & 1 & \mathtt{1111111111111111111111111101}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111} \\
y_2^2 & y_2 & 1 & \mathtt{111111111111111111111111110111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111} \\
y_3 & \text{input} & 1 & \mathtt{11111111111111111111111111111111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111} \\
y_3^1 & y_3 & 1 & \mathtt{1111111111111111111111111111111101}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111} \\
y_3^2 & y_3 & 1 & \mathtt{111111111111111111111111111111110111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111} \\
z_1 & x_1^2 \land y_1^1 & 0 & \mathtt{00000000000000000000010100000000000000}\mathbf{01}\mathtt{000000000000000000000000000000000000000000000000000000000000} \\
a_2 & x_1^3 \land y_2^1 & 1 & \mathtt{0101110111111111111111111101011111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111} \\
a_2^1 & a_2 & 1 & \mathtt{010111011111111111111111110101111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111} \\
a_2^2 & a_2 & 1 & \mathtt{01011101111111111111111111010111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111} \\
a_3 & x_1^4 \land y_3^1 & 1 & \mathtt{0101111101111111111111111111111101011111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111} \\
a_3^1 & a_3 & 1 & \mathtt{010111110111111111111111111111110101111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111} \\
a_3^2 & a_3 & 1 & \mathtt{01011111011111111111111111111111010111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111} \\
b_1 & x_2^2 \land y_1^2 & 0 & \mathtt{0000000000000000000001000100000000000000000000000000}\mathbf{01}\mathtt{0000000000000000000000000000000000000000000000} \\
b_1^1 & b_1 & 0 & \mathtt{000000000000000000000100010000000000000000000000000001}\mathbf{01}\mathtt{00000000000000000000000000000000000000000000} \\
b_1^2 & b_1 & 0 & \mathtt{00000000000000000000010001000000000000000000000000000100}\mathbf{01}\mathtt{000000000000000000000000000000000000000000} \\
b_2 & x_2^3 \land y_2^2 & 1 & \mathtt{1111111111010111011111111101110111111111111111111111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111} \\
b_2^1 & b_2 & 1 & \mathtt{111111111101011101111111110111011111111111111111111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111} \\
b_2^2 & b_2 & 1 & \mathtt{11111111110101110111111111011101111111111111111111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111} \\
b_3 & x_2^4 \land y_3^2 & 1 & \mathtt{1111111111010111110111111111111101110111111111111111111111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111} \\
b_3^1 & b_3 & 1 & \mathtt{111111111101011111011111111111110111011111111111111111111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111} \\
b_3^2 & b_3 & 1 & \mathtt{11111111110101111101111111111111011101111111111111111111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111} \\
z_2 & a_2^1 \oplus b_1^1 & 1 & \mathtt{0101110111111111111110111001011111111111010111111111101011111111111111}\mathbf{01}\mathtt{1111111111111111111111111111} \\
c_1 & a_2^2 \land b_1^2 & 0 & \mathtt{000000000000000000000100010000000000000000000000000001000100000000000000}\mathbf{01}\mathtt{00000000000000000000000000} \\
c_1^1 & c_1 & 0 & \mathtt{00000000000000000000010001000000000000000000000000000100010000000000000001}\mathbf{01}\mathtt{000000000000000000000000} \\
c_1^2 & c_1 & 0 & \mathtt{0000000000000000000001000100000000000000000000000000010001000000000000000100}\mathbf{01}\mathtt{0000000000000000000000} \\
s & a_3^1 \oplus b_2^1 & 0 & \mathtt{101000001010100010000000001000101010000000000010100000000010100000000000000000}\mathbf{01}\mathtt{00000000000000000000} \\
s^1 & s & 0 & \mathtt{10100000101010001000000000100010101000000000001010000000001010000000000000000001}\mathbf{01}\mathtt{000000000000000000} \\
s^2 & s & 0 & \mathtt{1010000010101000100000000010001010100000000000101000000000101000000000000000000100}\mathbf{01}\mathtt{0000000000000000} \\
p & a_3^2 \land b_2^2 & 1 & \mathtt{010111110101011101111111110111010101111111111101110111111101110111111111111111111111}\mathbf{01}\mathtt{11111111111111} \\
z_3 & s^1 \oplus c_1^1 & 0 & \mathtt{10100000101010001000010001100010101000000000001010000100011010000000000001010001010000}\mathbf{01}\mathtt{000000000000} \\
q & s^2 \land c_1^2 & 0 & \mathtt{0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}\mathbf{01}\mathtt{0000000000} \\
c_2 & p \lor q & 1 & \mathtt{010111110101011101111111110111010101111111111101110111111101110111111111111111111111011111}\mathbf{01}\mathtt{11111111} \\
c_2^1 & c_2 & 1 & \mathtt{01011111010101110111111111011101010111111111110111011111110111011111111111111111111101111101}\mathbf{01}\mathtt{111111} \\
c_2^2 & c_2 & 1 & \mathtt{0101111101010111011111111101110101011111111111011101111111011101111111111111111111110111110111}\mathbf{01}\mathtt{1111} \\
z_4 & b_3^1 \oplus c_2^1 & 0 & \mathtt{101000001000000010100000001000100010100000000010001000000010001010100000000000000000100000101000}\mathbf{01}\mathtt{00} \\
z_5 & b_3^2 \land c_2^2 & 1 & \mathtt{01011111010101110101111111011101010101111111110111011111110111010111011111111111111101111101110111}\mathbf{01} \\ \hline
\end{array}$$

nhất một lỗi kẹt xuất hiện. Cột có tiêu đề $\text{OK}$ hiển thị hành vi đúng của chuỗi Boole (nhân một cách đẹp đẽ $x = 3$ với $y = 6$ và thu được $z = 18$). Ta có thể gọi đây là các giá trị "mặc định" (default), bởi vì, ừ thì, chúng không có lỗi (de-fault). $100$ cột còn lại hiển thị những gì xảy ra nếu tất cả ngoại trừ một trong số $50$ dây dẫn đều có tín hiệu không lỗi; chẳng hạn, hai cột dưới $b_2^1$ minh họa các kết quả khi dây dẫn ngoài cùng bên phải rẽ nhánh ra từ cổng $b_2$ bị kẹt ở $0$ hoặc $1$. Mỗi hàng thu được theo từng bit từ các hàng trước đó hoặc các đầu vào, ngoại trừ việc các chữ số in đậm bị ép buộc. Khi một giá trị in đậm khớp với giá trị mặc định, toàn bộ cột của nó là đúng; ngược lại lỗi có thể lan truyền. Tất cả các giá trị nằm phía trên đường chéo in đậm đều khớp với các giá trị mặc định.

Nếu muốn kiểm thử một vi mạch có $n$ đầu vào và $m$ đầu ra, ta được phép đưa các mẫu kiểm thử vào các đầu vào và xem những đầu ra nào được tạo ra. Quan sát

<!-- [Vol. 4B | Book Page 196 | PDF Page 216] -->
<a id="page-196"></a>

kỹ sẽ thấy, chẳng hạn, rằng mẫu được xét trong Bảng 1 không phát hiện được lỗi khi $q$ bị kẹt ở $1$, mặc dù lẽ ra $q$ phải bằng $0$, bởi vì cả năm bit đầu ra $z_5 z_4 z_3 z_2 z_1$ đều đúng bất chấp lỗi đó. Thực tế, giá trị của $c_2 \leftarrow p \lor q$ không bị ảnh hưởng bởi một $q$ bị hỏng, bởi vì $p = 1$ trong ví dụ này. Tương tự, lỗi "$x_1^2$ bị kẹt ở $0$" không lan truyền vào $z_1 \leftarrow x_1^2 \land y_1^1$ bởi vì $y_1^1 = 0$. Tổng cộng có $44$ lỗi, chứ không phải $50$, được phát hiện bởi mẫu kiểm thử cụ thể này.

Tất cả các lỗi có thể lặp lại có liên quan, cho dù chúng là lỗi kẹt đơn hay phức tạp đến mức điên rồ, hiển nhiên đều có thể được phát hiện bằng cách kiểm thử tất cả $2^n$ mẫu khả dĩ. Nhưng điều đó là bất khả thi trừ khi $n$ khá nhỏ. May mắn thay, việc kiểm thử không phải là vô vọng, bởi vì các kết quả thỏa đáng thường thu được trong thực tế nếu ta có đủ các mẫu kiểm thử để phát hiện tất cả các lỗi kẹt đơn có thể phát hiện được. Bài tập 49 chỉ ra rằng chỉ cần năm mẫu là đủ để chứng nhận Hình 77 theo tiêu chuẩn này.

Phân tích chi tiết trong bài tập 49 cũng chỉ ra, một cách đáng ngạc nhiên, rằng một trong các lỗi, cụ thể là "$s^2$ bị kẹt ở $1$," không thể phát hiện được! Thực vậy, một $s^2$ bị lỗi chỉ có thể lan truyền sang một $q$ bị lỗi nếu $c_1^2 = 1$, và điều đó ép buộc $x_1 = x_2 = y_1 = y_2 = 1$; chỉ còn lại hai khả năng, và cả $y_3 = 0$ lẫn $y_3 = 1$ đều không làm bộc lộ lỗi này. Hệ quả là ta có thể đơn giản hóa mạch điện bằng cách loại bỏ cổng $q$; chuỗi (23) trở nên ngắn hơn, với "$q \leftarrow s \land c_1$, $c_2 \leftarrow p \lor q$" được thay thế bằng "$c_2 \leftarrow p \lor c_1$."

Tất nhiên Hình 77 chỉ là một mạch điện nhỏ xíu, chỉ nhằm mục đích giới thiệu khái niệm lỗi kẹt. Các mẫu kiểm thử là cần thiết cho những mạch điện lớn hơn nhiều phát sinh trong các máy tính thực tế; và chúng ta sẽ thấy rằng các bộ giải SAT có thể giúp chúng ta tìm ra chúng. Hãy xét, chẳng hạn, mạch nhân tổng quát $\textit{prod}(m, n)$, là một phần của Stanford GraphBase. Nó nhân một số $m$-bit $x$ với một số $n$-bit $y$, tạo ra một tích $(m + n)$-bit $z$. Hơn nữa, nó là một cái gọi là "bộ nhân song song" (parallel multiplier), với thời gian trễ $O(\log(m + n))$; do đó nó phù hợp với thiết kế phần cứng hơn nhiều so với các phương pháp như các sơ đồ $\textit{factor\_fifo}$ mà chúng ta đã xem xét ở trên, bởi vì các mạch đó cần thời gian $\Omega(m + n)$ để các số nhớ lan truyền.

Chúng ta hãy thử tìm các mẫu kiểm thử sẽ lôi ra ánh sáng tất cả các lỗi kẹt đơn trong $\textit{prod}(32, 32)$, vốn là một mạch có độ sâu $33$ với $64$ đầu vào, $64$ đầu ra, $3660$ cổng AND, $1203$ cổng OR, $2145$ cổng XOR, và (do đó) $7008$ cổng rẽ nhánh cùng $21{,}088$ dây dẫn. Làm thế nào ta có thể bảo vệ nó trước $42{,}176$ lỗi khác nhau?

Trước khi xây dựng các mệnh đề để tạo thuận lợi cho nhiệm vụ đó, chúng ta nên nhận ra rằng hầu hết các lỗi kẹt đơn đều dễ dàng được phát hiện bằng cách chọn các mẫu ngẫu nhiên, vì các lỗi thường gây ra rắc rối lớn và rất khó bị bỏ sót. Thực vậy, việc chọn $x = \text{`\#3243F6A8`}$ và $y = \text{`\#885A308D`}$ ít nhiều ngẫu nhiên đã loại trừ được $14{,}733$ trường hợp; và $(x, y) = (\text{`\#2B7E1516`}, \text{`\#28AED2A6`})$ loại trừ thêm $6{,}918$ trường hợp nữa. Ta cứ việc tiếp tục làm điều này, bởi vì các phép toán theo từng bit chẳng hạn như các phép toán trong Bảng 1 rất nhanh. Kinh nghiệm với bộ nhân nhỏ hơn trong Hình 77 gợi ý rằng ta sẽ thu được các phép thử hiệu quả hơn nếu làm thiên lệch các đầu vào, chọn mỗi bit bằng $1$ với xác suất $.9$ thay vì $.5$ (xem bài tập 49). Khi đó một triệu đầu vào ngẫu nhiên như vậy sẽ sinh ra, chẳng hạn, $243$ mẫu phát hiện được tất cả ngoại trừ $140$ lỗi.

Công việc còn lại của chúng ta, khi đó, về bản chất là tìm $140$ cây kim trong một đống rơm có kích thước $2^{64}$, sau khi đã hái được $42{,}176 - 140 = 42{,}036$ quả ngọt ở cành thấp. Và đó chính là nơi mà một bộ giải SAT tỏ ra hữu ích. Hãy xét, chẳng hạn, bài toán tương tự nhưng đơn giản hơn là tìm một mẫu kiểm thử cho lỗi "$q$ bị kẹt ở $0$" trong Hình 77.

<!-- [Vol. 4B | Book Page 197 | PDF Page 217] -->
<a id="page-197"></a>

Ta có thể sử dụng $49$ mệnh đề $F$ được suy ra từ (23) để biểu diễn mạch hoạt động tốt; và ta có thể tưởng tượng các mệnh đề tương ứng $F'$ biểu diễn phép tính bị lỗi, sử dụng các biến "có dấu phẩy" $z'_1$, $a'_2$, $\ldots$, $z'_5$. Như vậy $F'$ bắt đầu bằng $(x_1 \lor \bar{z}'_1) \land (y_1 \lor \bar{z}'_1)$ và kết thúc bằng $(\bar{b}'_3 \lor \bar{c}'_2 \lor z'_5)$; nó giống như $F$ ngoại trừ việc các mệnh đề biểu diễn $q' \leftarrow s' \land c'_1$ trong (23) được đổi thành đơn giản là $\bar{q}'$ (có nghĩa là $q'$ bị kẹt ở $0$). Khi đó các mệnh đề của $F$ và $F'$, cùng với một vài mệnh đề nữa để phát biểu rằng $z_1 \ne z'_1$ hoặc $\cdots$ hoặc $z_5 \ne z'_5$, sẽ chỉ thỏa mãn được bởi các biến mà đối với chúng $(y_3 y_2 y_1)_2 \times (x_2 x_1)_2$ là một mẫu kiểm thử thích hợp cho lỗi đã cho.

Cách xây dựng $F'$ này hiển nhiên có thể được đơn giản hóa, bởi vì $z'_1$ đồng nhất với $z_1$; bất kỳ tín hiệu nào khác với giá trị đúng đều phải nằm ở "hạ lưu" kể từ lỗi duy nhất đó. Ta hãy nói rằng một dây dẫn bị *hoen ố* (tarnished) nếu nó là dây dẫn bị lỗi hoặc nếu ít nhất một trong các dây dẫn đầu vào của nó bị hoen ố. Ta chỉ đưa vào các biến mới $g'$ cho các dây dẫn $g$ bị hoen ố. Như vậy, trong ví dụ của chúng ta, các mệnh đề $F'$ duy nhất cần thiết để mở rộng $F$ thành một mạch đồng hành bị lỗi là $\bar{q}'$ và các mệnh đề tương ứng với $c'_2 \leftarrow p \lor q'$, $z'_4 \leftarrow b_3 \oplus c'_2$, $z'_5 \leftarrow b_3 \land c'_2$.

Hơn nữa, bất kỳ lỗi nào được bộc lộ bởi một mẫu kiểm thử đều phải có một *đường đi tích cực* (active path) gồm các dây dẫn, dẫn từ vị trí lỗi tới một đầu ra; tất cả các dây dẫn trên đường đi này đều phải mang một tín hiệu sai. Do đó Tracy Larrabee [*IEEE Trans.* **CAD-11** (1992), 4–15] đã quyết định đưa thêm các biến "có dấu thăng" $g^\sharp$ cho mỗi dây dẫn bị hoen ố, có nghĩa là $g$ nằm trên đường đi tích cực. Hai mệnh đề
$$(\bar{g}^\sharp \lor g \lor g') \land (\bar{g}^\sharp \lor \bar{g} \lor \bar{g}') \tag{25}$$
đảm bảo rằng $g \ne g'$ bất cứ khi nào $g$ là một phần của đường đi đó. Hơn nữa ta có $(\bar{v}^\sharp \lor g^\sharp)$ bất cứ khi nào $g$ là một cổng AND, OR, hoặc XOR có đầu vào bị hoen ố $v$. Các cổng rẽ nhánh hơi lắt léo một chút về mặt này: Khi các dây dẫn $g^1$ và $g^2$ rẽ nhánh ra từ một dây dẫn bị hoen ố $g$, ta cần các biến $g^{1\sharp}$ và $g^{2\sharp}$ cũng như $g^\sharp$; và ta đưa vào mệnh đề
$$(\bar{g}^\sharp \lor g^{1\sharp} \lor g^{2\sharp}) \tag{26}$$
để quy định rằng đường đi tích cực đi theo ít nhất một trong hai nhánh.

Theo các quy tắc này, ví dụ của chúng ta có thêm các biến mới $q^\sharp$, $c_2^\sharp$, $c_2^{1\sharp}$, $c_2^{2\sharp}$, $z_4^\sharp$, $z_5^\sharp$, và các mệnh đề mới
$$\begin{aligned}
&(\bar{q}^\sharp \lor q \lor q') \land (\bar{q}^\sharp \lor \bar{q} \lor \bar{q}') \land (\bar{q}^\sharp \lor c_2^\sharp) \land (\bar{c}_2^\sharp \lor c_2 \lor c'_2) \land (\bar{c}_2^\sharp \lor \bar{c}_2 \lor \bar{c}'_2) \land (\bar{c}_2^\sharp \lor c_2^{1\sharp} \lor c_2^{2\sharp}) \land {} \\
&(\bar{c}_2^{1\sharp} \lor z_4^\sharp) \land (\bar{z}_4^\sharp \lor z_4 \lor z'_4) \land (\bar{z}_4^\sharp \lor \bar{z}_4 \lor \bar{z}'_4) \land (\bar{c}_2^{2\sharp} \lor z_5^\sharp) \land (\bar{z}_5^\sharp \lor z_5 \lor z'_5) \land (\bar{z}_5^\sharp \lor \bar{z}_5 \lor \bar{z}'_5).
\end{aligned}$$
Đường đi tích cực bắt đầu tại $q$, nên ta khẳng định mệnh đề đơn vị $(q^\sharp)$; nó kết thúc tại một đầu ra bị hoen ố, nên ta cũng khẳng định $(z_4^\sharp \lor z_5^\sharp)$. Tập hợp các mệnh đề thu được sẽ tìm ra một mẫu kiểm thử cho lỗi này khi và chỉ khi lỗi là có thể phát hiện được. Larrabee đã nhận thấy rằng các biến đường đi tích cực như vậy cung cấp những manh mối quan trọng cho một bộ giải SAT và làm tăng tốc đáng kể quá trình tìm lời giải.

Quay trở lại mạch điện lớn $\textit{prod}(32, 32)$, một trong số $140$ lỗi khó kiểm thử là "$W_{21}^{26}$ bị kẹt ở $1$," trong đó $W_{21}^{26}$ ký hiệu dây dẫn phụ thứ $26$ rẽ nhánh ra từ cổng OR có tên là $W_{21}$ trong §75 của chương trình Stanford GraphBase `GB_GATES`; $W_{21}^{26}$ là một đầu vào của cổng $b_{40}^{40} \leftarrow d_{40}^{19} \land W_{21}^{26}$ trong §80 của chương trình đó. Các mẫu kiểm thử cho lỗi đó có thể được đặc trưng hóa bởi một tập hợp gồm $23{,}194$ mệnh đề theo $7{,}082$ biến (trong đó chỉ có $4$ biến "có dấu phẩy" và $4$ biến "có dấu thăng").

<!-- [Vol. 4B | Book Page 198 | PDF Page 218] -->
<a id="page-198"></a>

May mắn thay nghiệm $(x, y) = (\text{`\#7F13FEDD`}, \text{`\#5FE57FFE`})$ đã được tìm thấy khá nhanh trong các thử nghiệm của tác giả; và mẫu này cũng đồng thời tiêu diệt luôn $13$ trường hợp khác, vì vậy tỷ số lúc này là "đã hạ $14$ và còn lại $126$"!

Lỗi tiếp theo được tìm kiếm là "$A_5^{36,2}$ bị kẹt ở $1$," trong đó $A_5^{36,2}$ là dây dẫn phụ thứ hai rẽ nhánh ra từ cổng AND $A_5^{36}$ trong §72 của `GB_GATES` (một đầu vào của $R_{11}^{36} \leftarrow A_5^{36,2} \land R_1^{35,2}$). Lỗi này tương ứng với $26{,}131$ mệnh đề trên $8{,}342$ biến; nhưng bộ giải SAT chỉ liếc nhanh qua các mệnh đề đó và quyết định gần như ngay lập tức rằng chúng *không thỏa mãn được*. Do đó lỗi này là không thể phát hiện được, và mạch $\textit{prod}(32, 32)$ có thể được đơn giản hóa bằng cách đặt $R_{11}^{36} \leftarrow R_1^{35,2}$. Xem xét kỹ hơn cho thấy, trên thực tế, có sự hiện diện của các mệnh đề tương ứng với các phương trình Boole
$$x = y \land z, \qquad y = v \land w, \qquad z = t \land u, \qquad u = v \oplus w$$
(trong đó $t = R_{13}^{44}$, $u = A_{58}^{45}$, $v = R_4^{44}$, $w = A_{14}^{45}$, $x = R_{23}^{46}$, $y = R_{13}^{45}$, $z = R_{19}^{45}$); các mệnh đề này *ép buộc* $x = 0$. Do đó không có gì đáng ngạc nhiên khi thấy rằng danh sách các lỗi chưa được giải quyết cũng bao gồm cả $R_{23}^{46}$, $R_{23}^{46,1}$, và $R_{23}^{46,2}$ bị kẹt ở $0$. Tổng cộng có $26$ trong số $140$ lỗi không được phát hiện bởi các đầu vào ngẫu nhiên hóa ra là *hoàn toàn* không thể phát hiện được; và chỉ có một trong số này, cụ thể là "$Q_{26}^{46}$ bị kẹt ở $0$," là đòi hỏi một chứng minh không tầm thường về tính không thể phát hiện được.

Một số trong $126 - 26 = 100$ lỗi còn lại trong danh sách việc cần làm hóa ra là những thách thức đáng kể đối với bộ giải SAT. Trong lúc chờ đợi, tác giả do đó đã có thời gian xem xét một vài nghiệm đã tìm được trước đó, và nhận thấy rằng bản thân các mẫu đó đang tạo thành một quy luật! Quả nhiên, các phần ở hai đầu cực trị của mạch điện lớn và phức tạp này thực sự có một cấu trúc khá đơn giản xét trên khía cạnh lỗi kẹt. Do đó lý thuyết số đã đến giải cứu: Phép phân tích nhân tử $\text{`\#87FBC059`} \times \text{`\#F0F87817`} = 2^{63} - 1$ đã giải quyết được nhiều thách thức khó nhằn nhất, mà một số trong đó xảy ra với xác suất nhỏ hơn $2^{-34}$ khi nhân các số 32-bit; và phép phân tích nhân tử "Aurifeuille" $(2^{31} - 2^{16} + 1)(2^{31} + 2^{16} + 1) = 2^{62} + 1$, mà tác giả đã biết trong hơn bốn mươi năm (xem Phương trình 4.5.4–(15)), đã giải quyết gọn hầu hết các thách thức còn lại.

Kết luận cuối cùng (xem bài tập 51) là tất cả $42{,}150$ lỗi kẹt đơn có thể phát hiện được của mạch nhân song song $\textit{prod}(32, 32)$ thực sự có thể được phát hiện chỉ với tối đa $196$ mẫu kiểm thử được lựa chọn kỹ lưỡng.

**Học một hàm Boole.** Đôi khi chúng ta được cho một "hộp đen" tính giá trị của một hàm Boole $f(x_1, \ldots, x_N)$. Chúng ta không có cách nào mở chiếc hộp ra, nhưng chúng ta nghi ngờ rằng hàm này thực ra khá đơn giản. Bằng cách cắm các giá trị khác nhau cho $x = x_1 \ldots x_N$, ta có thể quan sát hành vi của chiếc hộp và có khả năng học được quy tắc ẩn giấu nằm bên trong. Chẳng hạn, một hàm bí mật của $N = 20$ biến Boole có thể nhận các giá trị được hiển thị trong Bảng 2, liệt kê $16$ trường hợp mà $f(x) = 1$ và $16$ trường hợp mà $f(x) = 0$.

Giả sử ta cho rằng hàm có một dạng chuẩn tuyển (DNF) chỉ với một vài hạng tử. Chúng ta sẽ thấy ngay sau đây rằng rất dễ biểu diễn một giả thiết như vậy thành một bài toán tính thỏa mãn được. Và khi tác giả xây dựng các mệnh đề tương ứng với Bảng 2 và đưa chúng cho một bộ giải SAT, ông thực sự đã phát hiện ra gần như ngay lập tức rằng có một công thức rất đơn giản nhất quán với toàn bộ dữ liệu:
$$f(x_1, \ldots, x_{20}) = \bar{x}_2\bar{x}_3\bar{x}_{10} \lor \bar{x}_6\bar{x}_{10}\bar{x}_{12} \lor x_8\bar{x}_{13}\bar{x}_{15} \lor \bar{x}_8 x_{10}\bar{x}_{12}. \tag{27}$$

<!-- [Vol. 4B | Book Page 199 | PDF Page 219] -->
<a id="page-199"></a>

**Bảng 2**
CÁC GIÁ TRỊ ĐƯỢC NHẬN BỞI MỘT HÀM CHƯA BIẾT

$$\begin{array}{c@{\qquad}c}
\text{Các trường hợp mà } f(x) = 1 & \text{Các trường hợp mà } f(x) = 0 \\
\begin{array}{@{}c@{}} \hline
x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 \quad\;\; \ldots \quad\;\; x_{20} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 1} \\
\mathtt{0\ 1\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 1\ 0\ 0\ 0} \\
\mathtt{0\ 0\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 0} \\
\mathtt{0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0} \\
\mathtt{1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{0\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 0\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1} \\
\mathtt{1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 1} \\
\mathtt{0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0} \\
\mathtt{0\ 1\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 1} \\ \hline
\end{array}
&
\begin{array}{@{}c@{}} \hline
x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 \quad\;\; \ldots \quad\;\; x_{20} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{1\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{0\ 1\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1} \\
\mathtt{1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0} \\
\mathtt{0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0} \\
\mathtt{0\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 1} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 0\ 1} \\ \hline
\end{array}
\end{array}$$

Công thức này đã được khám phá bằng cách xây dựng các mệnh đề theo $2MN$ biến $p_{i,j}$ và $q_{i,j}$ với $1 \le i \le M$ và $1 \le j \le N$, trong đó $M$ là số lượng hạng tử tối đa được phép có trong DNF (ở đây $M = 4$) và trong đó
$$p_{i,j} = [\text{hạng tử } i \text{ chứa } x_j], \qquad q_{i,j} = [\text{hạng tử } i \text{ chứa } \bar{x}_j]. \tag{28}$$
Nếu hàm bị ràng buộc phải bằng $1$ tại $P$ điểm được chỉ định, ta cũng sử dụng các biến phụ $z_{i,k}$ với $1 \le i \le M$ và $1 \le k \le P$, một biến cho mỗi hạng tử tại mỗi điểm như vậy.

Bảng 2 nói rằng $f(1, 1, 0, 0, \ldots, 1) = 1$, và ta có thể nắm bắt đặc tả này bằng cách xây dựng mệnh đề
$$(z_{1,1} \lor z_{2,1} \lor \cdots \lor z_{M,1}) \tag{29}$$
cùng với các mệnh đề
$$(\bar{z}_{i,1} \lor \bar{q}_{i,1}) \land (\bar{z}_{i,1} \lor \bar{q}_{i,2}) \land (\bar{z}_{i,1} \lor \bar{p}_{i,3}) \land (\bar{z}_{i,1} \lor \bar{p}_{i,4}) \land \cdots \land (\bar{z}_{i,1} \lor \bar{q}_{i,20}) \tag{30}$$
với $1 \le i \le M$. Diễn dịch: (29) nói rằng ít nhất một trong các hạng tử trong DNF phải nhận giá trị đúng; và (30) nói rằng, nếu hạng tử $i$ đúng tại điểm $1100\ldots 1$, thì nó không thể chứa $\bar{x}_1$ hoặc $\bar{x}_2$ hoặc $x_3$ hoặc $x_4$ hoặc $\cdots$ hoặc $\bar{x}_{20}$.

Bảng 2 cũng cho ta biết rằng $f(1, 0, 1, 0, \ldots, 1) = 0$. Đặc tả này tương ứng với các mệnh đề
$$(q_{i,1} \lor p_{i,2} \lor q_{i,3} \lor p_{i,4} \lor \cdots \lor q_{i,20}) \tag{31}$$
với $1 \le i \le M$. (Mỗi hạng tử của DNF phải bằng không tại điểm đã cho; do đó hoặc $\bar{x}_1$ hoặc $x_2$ hoặc $\bar{x}_3$ hoặc $x_4$ hoặc $\cdots$ hoặc $\bar{x}_{20}$ phải có mặt đối với mỗi giá trị của $i$.)

Tổng quát, mỗi trường hợp mà $f(x) = 1$ mang lại một mệnh đề như (29) có độ dài $M$, cộng với $MN$ mệnh đề như (30) có độ dài $2$. Mỗi trường hợp mà $f(x) = 0$ mang lại $M$ mệnh đề như (31) có độ dài $N$. Ta sử dụng $q_{i,j}$ khi $x_j = 1$ tại điểm đang xét, và $p_{i,j}$ khi $x_j = 0$, cho cả (30) lẫn (31). Cách xây dựng này là của A. P. Kamath, N. K. Karmarkar, K. G. Ramakrishnan, và M. G. C. Resende [*Mathematical Programming* **57** (1992), 215–238], những người đã trình bày rất nhiều ví dụ.

<!-- [Vol. 4B | Book Page 200 | PDF Page 220] -->
<a id="page-200"></a>

Từ Bảng 2, với $M = 4$, $N = 20$, và $P = 16$, nó sinh ra $1360$ mệnh đề với tổng độ dài $3904$ theo $224$ biến; sau đó một bộ giải SAT tìm ra một nghiệm với $p_{1,1} = q_{1,1} = p_{1,2} = 0$, $q_{1,2} = 1$, $\ldots$, dẫn đến (27).

Sự đơn giản của (27) khiến người ta dễ tin rằng bộ giải SAT thực sự đã nhìn thấu bản chất thật sự của hàm ẩn $f(x)$. Xác suất khớp đúng giá trị $32$ lần trên $32$ chỉ là $1$ trên $2^{32}$, vì vậy dường như ta có bằng chứng áp đảo ủng hộ phương trình đó.

Nhưng không: Lập luận như vậy là ngụy biện. Các con số trong Bảng 2 thực ra phát sinh theo một cách hoàn toàn khác, và Phương trình (27) về cơ bản *không* có chút độ tin cậy nào với tư cách là một công cụ dự đoán $f(x)$ cho bất kỳ giá trị nào khác của $x$! (Xem bài tập 53.) Sự ngụy biện xuất phát từ thực tế rằng các hàm Boole có DNF ngắn gồm $20$ biến hoàn toàn không hiếm; có nhiều hơn $2^{32}$ hàm như vậy rất nhiều.

D. Morgenstern đã tìm ra một công thức đơn giản hơn nhiều mà cũng khớp với Bảng 2:
$$f(x_1, \ldots, x_{20}) = \bar{x}_4 x_{10} \bar{x}_{12} \lor \bar{x}_6 \bar{x}_{10} \bar{x}_{12} \lor x_9 \bar{x}_{10} x_{11}.$$
Nhưng thực ra nó còn cách xa hàm $f$ "thực sự" được tiết lộ trong bài tập 53 hơn cả (27).

Mặt khác, khi ta *thực sự* biết rằng hàm ẩn $f(x)$ có một DNF với tối đa $M$ hạng tử (mặc dù ta không biết gì khác về nó), các mệnh đề (29)–(31) mang lại cho ta một cách tuyệt vời để khám phá ra các hạng tử đó, miễn là ta cũng có một "tập huấn luyện" đủ lớn và không chệch gồm các giá trị quan sát được.

Ví dụ, hãy giả sử rằng (27) thực sự *là* hàm bên trong chiếc hộp. Nếu ta khảo sát $f(x)$ tại $32$ điểm ngẫu nhiên $x$, ta không có đủ dữ liệu để đưa ra bất kỳ suy diễn nào. Nhưng $100$ điểm huấn luyện ngẫu nhiên sẽ hầu như luôn hướng thẳng tới nghiệm đúng (27). Phép tính này thường bao gồm $3942$ mệnh đề theo $344$ biến; tuy nhiên nó diễn ra rất nhanh, chỉ cần khoảng $100$ triệu lần truy cập bộ nhớ.

Một trong các thử nghiệm của tác giả với một tập huấn luyện $100$ phần tử đã mang lại
$$\hat{f}(x_1, \ldots, x_{20}) = \bar{x}_2\bar{x}_3\bar{x}_{10} \lor x_3\bar{x}_6\bar{x}_{10}\bar{x}_{12} \lor x_8\bar{x}_{13}\bar{x}_{15} \lor \bar{x}_8 x_{10}\bar{x}_{12}, \tag{32}$$
vốn gần với sự thật nhưng chưa hoàn toàn chính xác. (Bài tập 59 chứng minh rằng $\hat{f}(x)$ bằng $f(x)$ trong hơn $97\%$ các trường hợp.) Nghiên cứu sâu hơn về ví dụ này cho thấy thêm chín điểm huấn luyện nữa là đủ để suy ra $f(x)$ một cách duy nhất, qua đó đạt được độ tin cậy $100\%$ (xem bài tập 61).

**Kiểm tra mô hình có chặn (Bounded model checking).** Một số ứng dụng quan trọng nhất của các bộ giải SAT trong thực tế có liên quan đến việc kiểm chứng phần cứng hoặc phần mềm, bởi vì các nhà thiết kế thường muốn có một sự đảm bảo nào đó rằng các cài đặt cụ thể đáp ứng đúng các đặc tả của chúng.

Một thiết kế điển hình thường có thể được mô hình hóa như một *quan hệ chuyển trạng thái* giữa các vectơ Boole $X = x_1 \ldots x_n$ biểu diễn các trạng thái khả dĩ của một hệ thống. Ta viết $X \to X'$ nếu trạng thái $X$ tại thời điểm $t$ có thể được nối tiếp bởi trạng thái $X'$ tại thời điểm $t + 1$. Nhiệm vụ tổng quát là nghiên cứu các dãy chuyển trạng thái
$$X_0 \to X_1 \to X_2 \to \cdots \to X_r, \tag{33}$$
và quyết định xem liệu có tồn tại các dãy có những tính chất đặc biệt hay không. Ví dụ, ta hy vọng rằng không có dãy nào như vậy mà trong đó $X_0$ là một "trạng thái khởi đầu" và $X_r$ là một "trạng thái lỗi"; nếu không thì sẽ có một lỗi (bug) trong thiết kế.


<!-- [Vol. 4B | Book Page 201 | PDF Page 221] -->
<a id="page-201"></a>

![Fig. 78. Conway's rule (35) defines these three successive transitions.](../../assets/vol4b/v4b_p201_fig_78_life.png)

**Hình 78.** Quy tắc (35) của Conway xác định ba phép chuyển liên tiếp này.

Những câu hỏi như thế này dễ dàng được diễn đạt dưới dạng các bài toán thỏa mãn: Mỗi trạng thái $X_t$ là một vectơ gồm các biến Boole $x_{t1} \ldots x_{tn}$, và mỗi quan hệ chuyển trạng thái có thể được biểu diễn bởi một tập hợp gồm $m$ mệnh đề $T(X_t, X_{t+1})$ cần phải được thỏa mãn. Các mệnh đề $T(X, X')$ này liên quan đến $2n$ biến $\{x_1, \ldots, x_n, x'_1, \ldots, x'_n\}$, cùng với $q$ biến phụ $\{y_1, \ldots, y_q\}$ có thể cần thiết để biểu diễn các công thức Boole dưới dạng mệnh đề giống như cách ta đã làm với các phép mã hóa Tseytin trong (24). Khi đó sự tồn tại của dãy (33) tương đương với tính thỏa mãn được của $mr$ mệnh đề
$$T(X_0, X_1) \land T(X_1, X_2) \land \cdots \land T(X_{r-1}, X_r) \tag{34}$$
theo $n(r + 1) + qr$ biến $\{x_{tj} \mid 0 \le t \le r,\; 1 \le j \le n\} \cup \{y_{tk} \mid 0 \le t < r,\; 1 \le k \le q\}$. Về bản chất, ta đã "trải phẳng" (unrolled) dãy (33) thành $r$ bản sao của quan hệ chuyển trạng thái, sử dụng các biến $x_{tj}$ cho trạng thái $X_t$ và $y_{tk}$ cho các đại lượng phụ trong $T(X_t, X_{t+1})$. Giờ đây ta có thể thêm vào các mệnh đề bổ sung để chỉ định các ràng buộc lên trạng thái khởi đầu $X_0$ và/hoặc trạng thái kết thúc $X_r$, cũng như bất kỳ điều kiện nào khác mà ta muốn áp đặt lên dãy.

Cách thiết lập tổng quát này được gọi là "kiểm tra mô hình có chặn" (bounded model checking), bởi vì ta đang dùng nó để kiểm tra các tính chất của một mô hình (một quan hệ chuyển trạng thái), và bởi vì ta chỉ xét các dãy có một số lượng phép chuyển bị chặn là $r$.

*Trò chơi Sự sống* (*Game of Life*) đầy cuốn hút của John Conway cung cấp một tập hợp các ví dụ đặc biệt giàu tính sư phạm nhằm minh họa cho các nguyên lý cơ bản của kiểm tra mô hình có chặn. Các trạng thái $X$ của trò chơi này là các ảnh bitmap hai chiều, tương ứng với các mảng gồm các ô vuông đang sống ($1$) hoặc chết ($0$). Mỗi bitmap $X$ có một trạng thái kế tiếp duy nhất $X'$, được xác định bởi tác động của một ô-tô-mát tế bào $3 \times 3$ đơn giản: Giả sử ô $x$ có tám ô láng giềng $\{x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}\}$, và gọi $\nu = x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}}$ là số lượng ô láng giềng đang sống tại thời điểm $t$. Khi đó $x$ sống tại thời điểm $t + 1$ khi và chỉ khi hoặc (a) $\nu = 3$, hoặc (b) $\nu = 2$ và $x$ đang sống tại thời điểm $t$. Một cách tương đương, quy tắc chuyển trạng thái
$$x' = \bigl[2 < x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + \tfrac{1}{2}x + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}} < 4\bigr] \tag{35}$$
nghiệm đúng tại mọi ô $x$. (Xem, chẳng hạn, Hình 78, trong đó các ô đang sống có màu đen.)

Conway gọi Life là một "trò chơi không người chơi", bởi vì nó không liên quan đến chiến thuật nào cả: Một khi trạng thái khởi đầu $X_0$ đã được thiết lập, tất cả các trạng thái tiếp theo $X_1$, $X_2$, $\ldots$ đều hoàn toàn được xác định. Tuy nhiên, bất chấp các quy tắc đơn giản, ông cũng đã chứng minh rằng Life về bản chất là phức tạp và không thể dự đoán trước, thực sự vượt quá sự lĩnh hội của con người, theo nghĩa nó có tính vạn năng: *Mọi hệ thống hữu hạn, rời rạc, tất định, dù phức tạp đến đâu, đều có thể được mô phỏng một cách trung thực bởi một trạng thái khởi đầu hữu hạn $X_0$ nào đó của Life.* [Xem Berlekamp, Conway, và Guy, *Winning Ways* (2004), Chương 25.]

Trong các bài tập 7.1.4–160 đến 162, ta đã thấy một số lịch sử Life đáng kinh ngạc có thể xảy ra, bằng cách sử dụng các phương pháp BDD. Và nhiều khía cạnh sâu hơn nữa của Life có thể được khám phá bằng các phương pháp SAT, bởi vì các bộ giải SAT thường có thể xử lý


<!-- [Vol. 4B | Book Page 202 | PDF Page 222] -->
<a id="page-202"></a>

nhiều biến hơn thế rất nhiều. Ví dụ, Hình 78 đã được khám phá bằng cách sử dụng $7 \times 15 = 105$ biến cho mỗi trạng thái $X_0$, $X_1$, $X_2$, $X_3$. Các giá trị của $X_3$ hiển nhiên đã được ấn định trước; nhưng $105 \times 3 = 315$ biến còn lại phải được tính toán, và các BDD không thể xử lý nổi ngần ấy biến. Hơn nữa, các biến bổ sung đã được đưa vào để đảm bảo rằng trạng thái khởi đầu $X_0$ sẽ có ít ô sống nhất có thể.

Sau đây là câu chuyện đằng sau Hình 78, một cách chi tiết hơn: Vì Life là hai chiều, ta sử dụng các biến $x_{ij}$ thay vì $x_j$ để biểu thị trạng thái của từng ô riêng lẻ, và $x_{tij}$ thay vì $x_{tj}$ để biểu thị trạng thái của các ô tại thời điểm $t$. Ta thường giả sử rằng $x_{tij} = 0$ đối với tất cả các ô nằm ngoài một miền hữu hạn cho trước, mặc dù quy tắc chuyển trạng thái (35) có thể cho phép các ô ở xa tùy ý trở nên sống khi Life tiếp diễn. Trong Hình 78, miền này được chỉ định là một hình chữ nhật $7 \times 15$ tại mỗi đơn vị thời gian. Hơn nữa, các cấu hình có ba ô sống liên tiếp nằm trên một cạnh biên đã bị cấm, để các ô "nằm ngoài hộp" không bị kích hoạt.

Các phép chuyển $T(X_t, X_{t+1})$ có thể được mã hóa mà không cần đưa thêm các biến bổ sung, nhưng chỉ khi ta đưa vào $190$ mệnh đề khá dài cho mỗi ô không nằm trên biên. Có một cách tốt hơn, dựa trên phương pháp cây nhị phân làm nền tảng cho (20) và (21) ở trên, chỉ đòi hỏi khoảng $63$ mệnh đề có kích thước $\le 3$, cùng với khoảng $14$ biến phụ cho mỗi ô. Phương pháp này (xem bài tập 65) tận dụng thực tế là nhiều phép tính trung gian có thể được dùng chung. Ví dụ, hai ô $x$ và $x_{\text{W}}$ có chung bốn ô láng giềng $\{x_{\text{NW}}, x_{\text{N}}, x_{\text{SW}}, x_{\text{S}}\}$; vì vậy ta chỉ cần tính $x_{\text{NW}} + x_{\text{N}} + x_{\text{SW}} + x_{\text{S}}$ một lần, chứ không phải hai lần.

Các mệnh đề tương ứng với một dãy bốn bước $X_0 \to X_1 \to X_2 \to X_3 \to X_4$ dẫn đến $X_4 = \mathsf{LIFE}$ hóa ra là không thỏa mãn được nếu không vượt ra ngoài khung $7 \times 15$. (Chỉ cần $10$ gigamem tính toán để xác lập sự kiện này, sử dụng Thuật toán C bên dưới, mặc dù có khoảng $34000$ mệnh đề theo $9000$ biến cần phải được kiểm tra!) Vì vậy bước tiếp theo trong quá trình chuẩn bị Hình 78 là thử $X_3 = \mathsf{LIFE}$; và phép thử này đã thành công. Các mệnh đề bổ sung, cho phép $X_0$ có tối đa $39$ ô sống, đã dẫn đến nghiệm được hiển thị, với chi phí khoảng $17$ gigamem; và nghiệm đó là tối ưu, bởi vì một lần chạy tiếp theo (tốn $12$ gigamem) đã chứng minh rằng không có nghiệm nào với tối đa $38$ ô sống.

Hãy nhìn qua một chút về một số mẫu hình có thể xuất hiện trên một bàn cờ vua, một lưới $8 \times 8$. Con người sẽ không bao giờ có thể chiêm nghiệm được nhiều hơn một phần cực nhỏ trong số $2^{64}$ trạng thái khả dĩ; vì vậy ta có thể khá chắc chắn rằng những "người đam mê Life" (Lifenthusiasts) vẫn chưa khám phá hết mọi cấu hình hấp dẫn đang tồn tại, ngay cả trên một sân chơi nhỏ bé như vậy.

Một cách hay để tìm kiếm một dãy các phép chuyển Life thú vị là khẳng định rằng không có ô nào duy trì trạng thái sống quá bốn bước liên tiếp. Do đó, ta hãy nói rằng một đường đi Life *di động* (mobile Life path) là một dãy các phép chuyển $X_0 \to X_1 \to \cdots \to X_r$ có thêm tính chất là ta có
$$(\bar{x}_{tij} \lor \bar{x}_{(t+1)ij} \lor \bar{x}_{(t+2)ij} \lor \bar{x}_{(t+3)ij} \lor \bar{x}_{(t+4)ij}), \qquad \text{với } 0 \le t \le r - 4. \tag{36}$$
Để tránh các nghiệm tầm thường, ta cũng đòi hỏi rằng $X_r$ không chết hoàn toàn. Ví dụ, nếu ta áp đặt quy tắc (36) lên một bàn cờ vua, với $x_{tij}$ chỉ được phép sống nếu $1 \le i, j \le 8$, và với điều kiện bổ sung rằng có tối đa năm ô sống trong mỗi


<!-- [Vol. 4B | Book Page 203 | PDF Page 223] -->
<a id="page-203"></a>

thế hệ, một bộ giải SAT có thể nhanh chóng khám phá ra các đường đi di động thú vị chẳng hạn như

![Eq. (37): R. K. Guy's glider](../../assets/vol4b/v4b_p203_eq_37_glider.png)

$$\tag{37}$$

vốn tồn tại khá lâu trước khi rời khỏi bàn cờ. Và quả thực, vật thể năm ô di chuyển đầy duyên dáng trên đường đi này chính là *tàu lượn* (*glider*) nổi tiếng của R. K. Guy (1970), chắc chắn là sinh vật nhỏ bé thú vị nhất trong vũ trụ của Life. Tàu lượn di chuyển theo đường chéo, tái tạo lại một bản sao dịch chuyển của chính nó sau mỗi bốn bước.

Các đường đi di động thú vị cũng xuất hiện nếu ta giới hạn quần thể tại mỗi thời điểm trong tập $\{6, 7, 8, 9, 10\}$ thay vì $\{1, 2, 3, 4, 5\}$. Ví dụ, dưới đây là một số đường đi đầu tiên như vậy mà bộ giải của tác giả đã tìm ra, có độ dài $r = 8$:

![Five mobile Life paths of length r = 8](../../assets/vol4b/v4b_p203_mobile_paths.png)

Các đường đi này minh họa cho thực tế rằng tính đối xứng có thể đạt thêm được, nhưng không bao giờ bị mất đi, khi Life tiến hóa một cách tất định. Những hoa văn kỳ diệu được sản sinh ra trong quá trình đó. Trong mỗi dãy này, bitmap tiếp theo, $X_9$, sẽ phá vỡ các quy tắc nền tảng của chúng ta: Quần thể ngay sau $X_8$ tăng lên $12$ ở ví dụ đầu tiên và cuối cùng, nhưng lại co xuống còn $5$ ở ví dụ kế cuối; và đường đi trở nên bất động ở hai ví dụ còn lại. Quả thực, ta có $X_5 = X_7$ ở ví dụ thứ hai, suy ra $X_6 = X_8$ và $X_7 = X_9$, v.v. Một mẫu hình lặp lại như vậy được gọi là một *bộ dao động* (*oscillator*) có chu kỳ $2$. Ví dụ thứ ba kết thúc bằng một bộ dao động có chu kỳ $1$, được biết đến với tên gọi "tĩnh vật" ("still life").

Đích đến cuối cùng của những đường đi này là gì? Đường đi đầu tiên trở nên tĩnh, với $X_{69} = X_{70}$; và đường đi thứ tư trở nên *rất* tĩnh, với $X_{12} = 0$! Đường đi thứ năm là hấp dẫn nhất trong nhóm, bởi vì nó tiếp tục tạo ra những hình trái tim ngày càng cầu kỳ hơn, rồi tiếp tục nhảy múa và lấp lánh, cho đến khi cuối cùng bắt đầu nhấp nháy với chu kỳ $2$ kể từ thời điểm $177$. Do đó các thành viên từ $X_2$ đến $X_7$ của nó đủ tiêu chuẩn là các "Methuselah", được Martin Gardner định nghĩa là "các mẫu hình Life có quần thể nhỏ hơn $10$ mà không trở nên ổn định trong vòng $50$ thế hệ." (Một mẫu hình lặp đi lặp lại, như tàu lượn hoặc một bộ dao động, được gọi là *ổn định*.)

Các bộ giải SAT về cơ bản là vô dụng đối với việc nghiên cứu các Methuselah, bởi vì không gian trạng thái trở nên quá lớn. Nhưng chúng lại khá hữu ích khi ta muốn làm sáng tỏ nhiều khía cạnh khác của Life, và các bài tập 66–85 thảo luận về một số trường hợp đáng chú ý. Ta sẽ xem xét thêm một ví dụ giàu tính sư phạm nữa trước khi chuyển sang phần tiếp theo,


<!-- [Vol. 4B | Book Page 204 | PDF Page 224] -->
<a id="page-204"></a>

đó là một ứng dụng cho các "kẻ ăn" ("eaters"). Hãy xét một đường đi Life có dạng

![Eq. (38): Life path for an eater](../../assets/vol4b/v4b_p204_eq_38_eater_template.png)

$$\tag{38}$$

trong đó các ô màu xám tạo thành một tĩnh vật và các ô của $X_1$, $X_2$, $X_3$ là chưa biết. Như vậy $X_4 = X_5$ và $X_0 = X_5 + \text{glider}$. Hơn nữa ta đòi hỏi rằng tĩnh vật $X_5$ không tương tác với trạng thái cha của tàu lượn, $\vcenter{\hbox{\tiny$\blacksquare\!\!\blacksquare\atop\phantom{\blacksquare}\!\!\blacksquare\!\!\blacksquare$}}$; xem bài tập 77. Ý tưởng là một tàu lượn sẽ bị nuốt chửng nếu nó tình cờ lượn vào tĩnh vật đặc biệt này, và tĩnh vật đó sẽ nhanh chóng tự tái tạo lại chính nó như thể chưa có chuyện gì xảy ra.

Thuật toán C gần như tức khắc (à thì, sau khoảng $100$ megamem) tìm ra

![Eq. (39): R. W. Gosper's four-step eater](../../assets/vol4b/v4b_p204_eq_39_eater.png)

$$\tag{39}$$

kẻ ăn bốn bước được quan sát thấy trong thực tế lần đầu tiên bởi R. W. Gosper vào năm 1971.

**Ứng dụng vào loại trừ tương hỗ (mutual exclusion).** Bây giờ chúng ta hãy xem kiểm tra mô hình có chặn có thể giúp ta chứng minh các thuật toán là đúng (hoặc sai) như thế nào. Một số vấn đề kiểm chứng thách thức nhất nảy sinh khi ta xét các tiến trình song song cần phải đồng bộ hóa hành vi tương tranh của chúng. Để đơn giản hóa cuộc thảo luận của chúng ta, sẽ rất thuận tiện nếu kể một câu chuyện nhỏ về Alice và Bob.

Alice và Bob là đôi bạn bình thường cùng thuê chung một căn hộ. Một trong những căn phòng chung của họ rất đặc biệt: Khi ở trong căn phòng tới hạn (critical room) có hai cánh cửa đó, họ không muốn người kia có mặt. Hơn nữa, là những người bận rộn, họ không muốn làm phiền nhau một cách không cần thiết. Vì vậy họ đồng ý kiểm soát việc ra vào căn phòng bằng cách sử dụng một bóng đèn báo hiệu, có thể bật hoặc tắt.

Giao thức đầu tiên mà họ thử có thể được đặc trưng bởi các thuật toán đối xứng:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Nếu $l$ chuyển sang A1, ngược lại sang A2.} & \text{B1. Nếu $l$ chuyển sang B1, ngược lại sang B2.} \\
\text{A2. Đặt $l \leftarrow 1$, chuyển sang A3.} & \text{B2. Đặt $l \leftarrow 1$, chuyển sang B3.} \\
\text{A3. Tới hạn, chuyển sang A4.} & \text{B3. Tới hạn, chuyển sang B4.} \\
\text{A4. Đặt $l \leftarrow 0$, chuyển sang A0.} & \text{B4. Đặt $l \leftarrow 0$, chuyển sang B0.}
\end{array} \tag{40}$$
Tại bất kỳ thời điểm nào, Alice đang ở một trong năm trạng thái, $\{\text{A0}, \text{A1}, \text{A2}, \text{A3}, \text{A4}\}$, và các quy tắc trong chương trình của cô chỉ ra cách thức mà trạng thái đó có thể thay đổi. Ở trạng thái A0 cô không quan tâm đến căn phòng tới hạn; nhưng cô chuyển sang A1 khi thực sự muốn sử dụng nó. Cô đạt được mục tiêu đó ở trạng thái A3. Những nhận xét tương tự cũng áp dụng cho Bob. Khi đèn báo hiệu đang bật ($l = 1$), họ đợi cho đến khi người kia rời khỏi phòng và tắt đèn đi ($l = 0$).

Alice và Bob không nhất thiết phải hoạt động ở cùng một tốc độ. Nhưng họ chỉ được phép đủng đỉnh khi đang ở trạng thái "có thể" ("maybe") A0 hoặc B0. Chính xác hơn, ta mô hình hóa tình huống bằng cách chuyển đổi mọi kịch bản liên quan thành một dãy rời rạc các phép chuyển trạng thái. Tại mỗi thời điểm $t = 0$, $1$, $2$, $\ldots$, hoặc Alice hoặc Bob (nhưng không phải cả hai) sẽ thực hiện lệnh gắn với trạng thái hiện tại của mình, qua đó có thể chuyển sang một trạng thái khác tại thời điểm $t + 1$. Sự lựa chọn này là không tất định.

Chỉ có bốn loại lệnh nguyên thủy được phép có trong các thủ tục mà ta sẽ nghiên cứu, tất cả đều được minh họa trong (40): (1) "Có thể chuyển sang $s$"; (2) "Tới hạn,


<!-- [Vol. 4B | Book Page 205 | PDF Page 225] -->
<a id="page-205"></a>

chuyển sang $s$"; (3) "Đặt $v \leftarrow b$, chuyển sang $s$"; và (4) "Nếu $v$ chuyển sang $s_1$, ngược lại sang $s_0$". Ở đây $s$ ký hiệu tên một trạng thái, $v$ ký hiệu một biến Boole dùng chung, và $b$ là $0$ hoặc $1$.

Thật không may, Alice và Bob sớm nhận ra rằng giao thức (40) không đáng tin cậy: Một ngày nọ, cô chuyển từ A1 sang A2 và anh chuyển từ B1 sang B2, trước khi bất kỳ ai trong hai người kịp bật đèn báo hiệu. Sự bối rối (A3 và B3) đã diễn ra ngay sau đó.

Họ đã có thể phát hiện trước vấn đề này, nếu họ chuyển đổi các phép chuyển trạng thái của (40) thành các mệnh đề để kiểm tra mô hình có chặn, như trong (33), rồi áp dụng một bộ giải SAT. Trong trường hợp này, vectơ $X_t$ tương ứng với thời điểm $t$ bao gồm các biến Boole mã hóa từng trạng thái hiện tại của họ, cũng như giá trị hiện tại của $l$. Chẳng hạn, ta có thể có mười một biến $\text{A0}_t$, $\text{A1}_t$, $\text{A2}_t$, $\text{A3}_t$, $\text{A4}_t$, $\text{B0}_t$, $\text{B1}_t$, $\text{B2}_t$, $\text{B3}_t$, $\text{B4}_t$, $l_t$, cùng với mười mệnh đề loại trừ nhị phân $(\overline{\text{A0}}_t \lor \overline{\text{A1}}_t)$, $(\overline{\text{A0}}_t \lor \overline{\text{A2}}_t)$, $\ldots$, $(\overline{\text{A3}}_t \lor \overline{\text{A4}}_t)$ để đảm bảo rằng Alice ở tối đa một trạng thái, và với mười mệnh đề tương tự cho Bob. Ngoài ra còn có một biến $@_t$, nhận giá trị đúng hoặc sai tùy thuộc vào việc Alice hay Bob thực thi bước chương trình của mình tại thời điểm $t$. (Ta nói rằng Alice được "kích bước" (bumped) nếu $@_t = 1$, và Bob được kích bước nếu $@_t = 0$.)

Nếu ta bắt đầu với trạng thái khởi đầu $X_0$ được xác định bởi các mệnh đề đơn vị
$$\text{A0}_0 \land \overline{\text{A1}}_0 \land \overline{\text{A2}}_0 \land \overline{\text{A3}}_0 \land \overline{\text{A4}}_0 \land \text{B0}_0 \land \overline{\text{B1}}_0 \land \overline{\text{B2}}_0 \land \overline{\text{B3}}_0 \land \overline{\text{B4}}_0 \land \bar{l}_0, \tag{41}$$
thì các mệnh đề sau đây với $0 \le t < r$ (được thảo luận trong bài tập 87) sẽ mô phỏng $r$ bước đầu tiên của mọi kịch bản hợp lệ được xác định bởi (40):
$$\begin{array}{l@{\quad}l@{\quad}l}
(@_t \lor \overline{\text{A0}}_t \lor \text{A0}_{t+1}) & (\overline{@}_t \lor \overline{\text{A0}}_t \lor \text{A0}_{t+1} \lor \text{A1}_{t+1}) & (@_t \lor \overline{\text{B0}}_t \lor \text{B0}_{t+1} \lor \text{B1}_{t+1}) \\
(@_t \lor \overline{\text{A1}}_t \lor \text{A1}_{t+1}) & (\overline{@}_t \lor \overline{\text{A1}}_t \lor \bar{l}_t \lor \text{A1}_{t+1}) & (@_t \lor \overline{\text{B1}}_t \lor \bar{l}_t \lor \text{B1}_{t+1}) \\
(@_t \lor \overline{\text{A2}}_t \lor \text{A2}_{t+1}) & (\overline{@}_t \lor \overline{\text{A1}}_t \lor l_t \lor \text{A2}_{t+1}) & (@_t \lor \overline{\text{B1}}_t \lor l_t \lor \text{B2}_{t+1}) \\
(@_t \lor \overline{\text{A3}}_t \lor \text{A3}_{t+1}) & (\overline{@}_t \lor \overline{\text{A2}}_t \lor \text{A3}_{t+1}) & (@_t \lor \overline{\text{B2}}_t \lor \text{B3}_{t+1}) \\
(@_t \lor \overline{\text{A4}}_t \lor \text{A4}_{t+1}) & (\overline{@}_t \lor \overline{\text{A2}}_t \lor l_{t+1}) & (@_t \lor \overline{\text{B2}}_t \lor l_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B0}}_t \lor \text{B0}_{t+1}) & (\overline{@}_t \lor \overline{\text{A3}}_t \lor \text{A4}_{t+1}) & (@_t \lor \overline{\text{B3}}_t \lor \text{B4}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B1}}_t \lor \text{B1}_{t+1}) & (\overline{@}_t \lor \overline{\text{A4}}_t \lor \text{A0}_{t+1}) & (@_t \lor \overline{\text{B4}}_t \lor \text{B0}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B2}}_t \lor \text{B2}_{t+1}) & (\overline{@}_t \lor \overline{\text{A4}}_t \lor \bar{l}_{t+1}) & (@_t \lor \overline{\text{B4}}_t \lor \bar{l}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B3}}_t \lor \text{B3}_{t+1}) & (\overline{@}_t \lor l_t \lor \text{A2}_t \lor \text{A4}_t \lor \bar{l}_{t+1}) & (@_t \lor l_t \lor \text{B2}_t \lor \text{B4}_t \lor \bar{l}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B4}}_t \lor \text{B4}_{t+1}) & (\overline{@}_t \lor \bar{l}_t \lor \text{A2}_t \lor \text{A4}_t \lor l_{t+1}) & (@_t \lor \bar{l}_t \lor \text{B2}_t \lor \text{B4}_t \lor l_{t+1})
\end{array} \tag{42}$$
Nếu bây giờ ta thêm vào các mệnh đề đơn vị $(\text{A3}_r)$ và $(\text{B3}_r)$, thì tập hợp thu được gồm $13 + 50r$ mệnh đề theo $11 + 12r$ biến dễ dàng thỏa mãn được khi $r = 6$, qua đó chứng minh rằng căn phòng tới hạn quả thực có thể bị cả hai cùng chiếm giữ. (Nhân tiện, thuật ngữ tiêu chuẩn cho các giao thức loại trừ tương hỗ sẽ nói rằng "hai luồng thực thi tương tranh một *đoạn tới hạn* (*critical section*)"; nhưng ta sẽ tiếp tục với ẩn dụ bạn cùng phòng của mình.)

Quay trở lại bàn thiết kế, một ý tưởng là sửa đổi (40) bằng cách chỉ cho phép Alice sử dụng phòng khi $l = 1$, nhưng cho phép Bob vào khi $l = 0$:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Nếu $l$ chuyển sang A2, ngược lại sang A1.} & \text{B1. Nếu $l$ chuyển sang B1, ngược lại sang B2.} \\
\text{A2. Tới hạn, chuyển sang A3.} & \text{B2. Tới hạn, chuyển sang B3.} \\
\text{A3. Đặt $l \leftarrow 0$, chuyển sang A0.} & \text{B3. Đặt $l \leftarrow 1$, chuyển sang B0.}
\end{array} \tag{43}$$
Các thử nghiệm trên máy tính với $r = 100$ cho thấy các mệnh đề tương ứng là không thỏa mãn được; như vậy sự loại trừ tương hỗ dường như được đảm bảo bởi (43).


<!-- [Vol. 4B | Book Page 206 | PDF Page 226] -->
<a id="page-206"></a>

Nhưng (43) là một phương án thất bại ngay từ trứng nước, bởi vì nó áp đặt một cái giá không thể chấp nhận được: Alice không thể sử dụng căn phòng $k$ lần cho đến khi Bob đã làm như vậy! Hãy vứt bỏ phương án đó.

Thế còn việc lắp thêm một bóng đèn nữa, để mỗi người điều khiển một bóng thì sao?
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Nếu $b$ chuyển sang A1, ngược lại sang A2.} & \text{B1. Nếu $a$ chuyển sang B1, ngược lại sang B2.} \\
\text{A2. Đặt $a \leftarrow 1$, chuyển sang A3.} & \text{B2. Đặt $b \leftarrow 1$, chuyển sang B3.} \\
\text{A3. Tới hạn, chuyển sang A4.} & \text{B3. Tới hạn, chuyển sang B4.} \\
\text{A4. Đặt $a \leftarrow 0$, chuyển sang A0.} & \text{B4. Đặt $b \leftarrow 0$, chuyển sang B0.}
\end{array} \tag{44}$$
Không được; giao thức này mắc phải cùng một khuyết điểm như (40). Nhưng có lẽ ta có thể khéo léo đổi chỗ thứ tự của bước $1$ và bước $2$:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Đặt $a \leftarrow 1$, chuyển sang A2.} & \text{B1. Đặt $b \leftarrow 1$, chuyển sang B2.} \\
\text{A2. Nếu $b$ chuyển sang A2, ngược lại sang A3.} & \text{B2. Nếu $a$ chuyển sang B2, ngược lại sang B3.} \\
\text{A3. Tới hạn, chuyển sang A4.} & \text{B3. Tới hạn, chuyển sang B4.} \\
\text{A4. Đặt $a \leftarrow 0$, chuyển sang A0.} & \text{B4. Đặt $b \leftarrow 0$, chuyển sang B0.}
\end{array} \tag{45}$$
Đúng rồi! Bài tập 95 chứng minh một cách dễ dàng rằng giao thức này thực sự đạt được sự loại trừ tương hỗ.

Tuy nhiên, than ôi, một vấn đề mới nay lại nảy sinh, đó là vấn đề được biết đến với tên gọi "khóa chết" ("deadlock") hay "khóa sống" ("livelock"). Alice và Bob có thể rơi vào các trạng thái A2 và B2, mà sau đó họ bị mắc kẹt — mỗi người đều đợi người kia đi vào trạng thái tới hạn.

Trong những trường hợp như vậy họ có thể thỏa thuận để "khởi động lại" ("reboot") bằng một cách nào đó. Nhưng đó sẽ là một sự thoái thác; họ thực sự tìm kiếm một giải pháp tốt hơn. Và họ không hề đơn độc: Nhiều người đã vật lộn với bài toán tinh tế đến đáng ngạc nhiên này qua nhiều năm, và một số giải pháp (cả tốt lẫn xấu) xuất hiện trong các bài tập bên dưới. Edsger Dijkstra, trong một số tập bài giảng tiên phong có tựa đề *Cooperating Sequential Processes* [Technological University Eindhoven (September 1965), §2.1], đã nghĩ ra một cách giàu tính sư phạm để cải tiến (45):
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Đặt $a \leftarrow 1$, chuyển sang A2.} & \text{B1. Đặt $b \leftarrow 1$, chuyển sang B2.} \\
\text{A2. Nếu $b$ chuyển sang A3, ngược lại sang A4.} & \text{B2. Nếu $a$ chuyển sang B3, ngược lại sang B4.} \\
\text{A3. Đặt $a \leftarrow 0$, chuyển sang A1.} & \text{B3. Đặt $b \leftarrow 0$, chuyển sang B1.} \\
\text{A4. Tới hạn, chuyển sang A5.} & \text{B4. Tới hạn, chuyển sang B5.} \\
\text{A5. Đặt $a \leftarrow 0$, chuyển sang A0.} & \text{B5. Đặt $b \leftarrow 0$, chuyển sang B0.}
\end{array} \tag{46}$$
Nhưng ông nhận ra rằng cách này cũng chưa thỏa đáng, bởi vì nó cho phép những kịch bản trong đó chẳng hạn Alice có thể phải đợi mãi mãi trong khi Bob liên tục sử dụng căn phòng tới hạn. (Quả thực, nếu Alice và Bob đang ở các trạng thái A1 và B2, cô có thể chuyển sang A2, A3, rồi A1, qua đó để cho anh chạy sang B4, B5, B0, B1, và B2; họ quay trở lại đúng nơi đã bắt đầu, nhưng cô vẫn chẳng đạt được chút tiến triển nào.)

Sự tồn tại của vấn đề này, được gọi là *đói tài nguyên* (*starvation*), cũng có thể được phát hiện thông qua kiểm tra mô hình có chặn. Ý tưởng cơ bản (xem bài tập 91) là tình trạng đói xảy ra khi và chỉ khi có một vòng lặp các phép chuyển
$$X_0 \to X_1 \to \cdots \to X_p \to X_{p+1} \to \cdots \to X_r = X_p \tag{47}$$
sao cho (i) Alice và Bob mỗi người được kích bước ít nhất một lần trong vòng lặp; và (ii) ít nhất một người trong số họ không bao giờ ở trạng thái "có thể" hoặc "tới hạn" trong suốt vòng lặp.


<!-- [Vol. 4B | Book Page 207 | PDF Page 227] -->
<a id="page-207"></a>

Và những điều kiện đó dễ dàng được mã hóa thành các mệnh đề, bởi vì ta có thể đồng nhất các biến cho thời điểm $r$ với các biến cho thời điểm $p$, và ta có thể nối thêm các mệnh đề
$$(\overline{@}_p \lor \overline{@}_{p+1} \lor \cdots \lor \overline{@}_{r-1}) \;\land\; (@_p \lor @_{p+1} \lor \cdots \lor @_{r-1}) \tag{48}$$
để đảm bảo (i). Điều kiện (ii) đơn giản chỉ là việc nối thêm các mệnh đề đơn vị; ví dụ, để kiểm tra xem liệu Alice có thể bị bỏ đói bởi (46) hay không, các mệnh đề liên quan là $\overline{\text{A0}}_p \land \overline{\text{A0}}_{p+1} \land \cdots \land \overline{\text{A0}}_{r-1} \land \overline{\text{A4}}_p \land \overline{\text{A4}}_{p+1} \land \cdots \land \overline{\text{A4}}_{r-1}$.

Những khiếm khuyết của (43), (45), và (46) đều có thể được xem là các trường hợp của tình trạng đói, bởi vì (47) và (48) là thỏa mãn được (xem bài tập 90). Như vậy ta có thể sử dụng kiểm tra mô hình có chặn để tìm các phản ví dụ cho *bất kỳ* giao thức không đạt yêu cầu nào dành cho loại trừ tương hỗ, bằng cách chỉ ra một kịch bản trong đó cả Alice và Bob đều ở trong phòng tới hạn hoặc bằng cách chỉ ra một chu trình đói khả thi (47).

Tất nhiên ta cũng muốn đi theo chiều ngược lại: Nếu một giao thức không có phản ví dụ nào với, chẳng hạn, $r = 100$, ta vẫn có thể chưa biết chắc liệu nó có thực sự đáng tin cậy hay không; một phản ví dụ có thể chỉ tồn tại khi $r$ cực kỳ lớn. May mắn thay, có những cách để thu được các cận trên khá tốt cho $r$, nhờ đó kiểm tra mô hình có chặn có thể được dùng để chứng minh tính đúng đắn cũng như để chỉ ra tính không đúng đắn. Ví dụ, ta có thể kiểm chứng lời giải đúng đơn giản nhất đã biết cho bài toán của Alice và Bob, một giao thức của G. L. Peterson [*Information Proc. Letters* **12** (1981), 115–116], người đã nhận thấy rằng một sự kết hợp cẩn thận giữa (43) và (45) thực sự là đủ:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Có thể chuyển sang A1.} & \text{B0. Có thể chuyển sang B1.} \\
\text{A1. Đặt $a \leftarrow 1$, chuyển sang A2.} & \text{B1. Đặt $b \leftarrow 1$, chuyển sang B2.} \\
\text{A2. Đặt $l \leftarrow 0$, chuyển sang A3.} & \text{B2. Đặt $l \leftarrow 1$, chuyển sang B3.} \\
\text{A3. Nếu $b$ chuyển sang A4, ngược lại sang A5.} & \text{B3. Nếu $a$ chuyển sang B4, ngược lại sang B5.} \\
\text{A4. Nếu $l$ chuyển sang A5, ngược lại sang A3.} & \text{B4. Nếu $l$ chuyển sang B3, ngược lại sang B5.} \\
\text{A5. Tới hạn, chuyển sang A6.} & \text{B5. Tới hạn, chuyển sang B6.} \\
\text{A6. Đặt $a \leftarrow 0$, chuyển sang A0.} & \text{B6. Đặt $b \leftarrow 0$, chuyển sang B0.}
\end{array} \tag{49}$$
Bây giờ có *ba* đèn tín hiệu, $a$, $b$, và $l$ — một chiếc do Alice điều khiển, một chiếc do Bob điều khiển, và một chiếc cả hai đều có thể bật tắt.

Để chỉ ra rằng các trạng thái A5 và B5 không thể xảy ra đồng thời, ta có thể nhận xét rằng phản ví dụ ngắn nhất sẽ không lặp lại bất kỳ trạng thái nào hai lần; nói cách khác, nó sẽ là một đường đi *đơn* (*simple* path) gồm các phép chuyển (33). Do đó ta có thể giả sử rằng $r$ tối đa bằng tổng số lượng trạng thái. Tuy nhiên, (49) có $7 \times 7 \times 2 \times 2 \times 2 = 392$ trạng thái; đó là một cận hữu hạn, không thực sự nằm ngoài tầm với của một bộ giải SAT tốt trên bài toán cụ thể này, nhưng ta có thể làm tốt hơn thế nhiều. Ví dụ, không khó để thiết kế các mệnh đề thỏa mãn được khi và chỉ khi có một đường đi đơn có độ dài $\le r$ (xem bài tập 92), và trong trường hợp cụ thể này đường đi đơn dài nhất hóa ra chỉ có $54$ bước.

Trên thực tế, ta còn có thể làm tốt hơn nữa bằng cách sử dụng khái niệm quan trọng về các *bất biến* (*invariants*), vốn ta đã bắt gặp trong Mục 1.2.1 và đã thấy lặp đi lặp lại xuyên suốt bộ sách này. Các khẳng định bất biến là chìa khóa cho hầu hết các phép chứng minh tính đúng đắn, vì vậy không có gì đáng ngạc nhiên khi chúng cũng mang lại một cú hích đáng kể cho kiểm tra mô hình có chặn. Nói một cách hình thức, nếu $\Phi(X)$ là một hàm Boole của vectơ trạng thái $X$, ta nói rằng $\Phi$ là bất biến nếu $\Phi(X)$ kéo theo $\Phi(X')$ bất cứ khi nào $X \to X'$. Ví dụ,


<!-- [Vol. 4B | Book Page 208 | PDF Page 228] -->
<a id="page-208"></a>

không khó để thấy rằng các mệnh đề sau đây là bất biến đối với (49):
$$\begin{aligned}
\Phi(X) &= (\text{A0} \lor \text{A1} \lor \text{A2} \lor \text{A3} \lor \text{A4} \lor \text{A5} \lor \text{A6}) \land (\text{B0} \lor \text{B1} \lor \text{B2} \lor \text{B3} \lor \text{B4} \lor \text{B5} \lor \text{B6}) \\
&\land (\overline{\text{A0}} \lor \bar{a}) \land (\overline{\text{A1}} \lor \bar{a}) \land (\overline{\text{A2}} \lor a) \land (\overline{\text{A3}} \lor a) \land (\overline{\text{A4}} \lor a) \land (\overline{\text{A5}} \lor a) \land (\overline{\text{A6}} \lor a) \\
&\land (\overline{\text{B0}} \lor \bar{b}) \land (\overline{\text{B1}} \lor \bar{b}) \land (\overline{\text{B2}} \lor b) \land (\overline{\text{B3}} \lor b) \land (\overline{\text{B4}} \lor b) \land (\overline{\text{B5}} \lor b) \land (\overline{\text{B6}} \lor b).
\end{aligned} \tag{50}$$
(Mệnh đề $\overline{\text{A0}} \lor \bar{a}$ nói rằng $a = 0$ khi Alice ở trạng thái A0, v.v.) Và ta có thể sử dụng một bộ giải SAT để *chứng minh* rằng $\Phi$ là bất biến, bằng cách chỉ ra rằng các mệnh đề
$$\Phi(X) \;\land\; (X \to X') \;\land\; \neg\Phi(X') \tag{51}$$
là *không thỏa mãn được*. Hơn nữa $\Phi(X_0)$ nghiệm đúng đối với trạng thái khởi đầu $X_0$, bởi vì $\neg\Phi(X_0)$ là không thỏa mãn được. (Xem bài tập 93.) Do đó $\Phi(X_t)$ đúng với mọi $t \ge 0$, theo quy nạp, và ta có thể thêm các mệnh đề hữu ích này vào tất cả các công thức của mình.

Bất biến (50) làm giảm tổng số lượng trạng thái đi một hệ số bằng $4$. Và đòn quyết định thực sự là việc các mệnh đề
$$(X_0 \to X_1 \to \cdots \to X_r) \land \Phi(X_0) \land \Phi(X_1) \land \cdots \land \Phi(X_r) \land \text{A5}_r \land \text{B5}_r, \tag{52}$$
trong đó $X_0$ *không* bắt buộc phải là trạng thái khởi đầu, hóa ra lại không thỏa mãn được khi $r = 3$. Nói cách khác, không có cách nào lùi lại quá hai bước từ một trạng thái xấu mà không vi phạm bất biến. Ta có thể kết luận rằng tính loại trừ tương hỗ chỉ cần được kiểm chứng cho (49) bằng cách xét các đường đi có độ dài $2$(!). Hơn nữa, những ý tưởng tương tự (bài tập 98) chỉ ra rằng (49) không bị đói tài nguyên.

*Lưu ý:* Mặc dù (49) là một giao thức đúng đắn cho loại trừ tương hỗ theo các quy tắc nền tảng của Alice và Bob, nó *không thể* được sử dụng một cách an toàn trên hầu hết các máy tính hiện đại trừ khi có sự chăm sóc đặc biệt để đồng bộ hóa các bộ nhớ đệm (cache memories) và các bộ đệm ghi (write buffers). Lý do là các nhà thiết kế phần cứng sử dụng đủ mọi loại thủ thuật để tăng tốc độ, và những thủ thuật đó có thể cho phép một tiến trình nhìn thấy $a = 0$ tại thời điểm $t + 1$ mặc dù một tiến trình khác đã đặt $a \leftarrow 1$ tại thời điểm $t$. Ta đã phát triển các thuật toán ở trên bằng cách giả sử một mô hình tính toán song song mà Leslie Lamport gọi là *tính nhất quán tuần tự* (*sequential consistency*) [*IEEE Trans.* **C-28** (1979), 690–691].

**Chụp cắt lớp kỹ thuật số (Digital tomography).** Một tập hợp các câu hỏi hấp dẫn khác có thể giải quyết bằng SAT xuất phát từ việc nghiên cứu các ảnh nhị phân mà thông tin về chúng chỉ được cho một phần. Hãy xét, chẳng hạn, Hình 79, thể hiện "chú mèo Cheshire" của Mục 7.1.3 dưới một góc nhìn mới. Bức ảnh này là một mảng $m \times n$ gồm các biến Boole $(x_{i,j})$, với $m = 25$ hàng và $n = 30$ cột: Phần tử ở góc trên bên trái, $x_{1,1}$, bằng $0$, biểu diễn màu trắng; và $x_{1,24} = 1$ tương ứng với điểm ảnh (pixel) màu đen duy nhất ở hàng trên cùng. Ta được cho các tổng hàng $r_i = \sum_{j=1}^n x_{i,j}$ với $1 \le i \le m$ và các tổng cột $c_j = \sum_{i=1}^m x_{i,j}$ với $1 \le j \le n$, cũng như cả hai tập hợp các tổng theo các hướng đường chéo $45^\circ$, cụ thể là
$$a_d = \sum_{i+j=d+1} x_{i,j} \quad\text{và}\quad b_d = \sum_{i-j=d-n} x_{i,j} \quad\text{với } 0 < d < m + n. \tag{53}$$

Một bức ảnh như vậy có thể được phục hồi ở mức độ nào từ các tổng $r_i$, $c_j$, $a_d$, và $b_d$ của nó? Các ví dụ nhỏ thường được xác định một cách duy nhất bởi các phép chiếu giống như tia X này (xem bài tập 103). Nhưng bản chất rời rạc của các ảnh điểm ảnh làm cho bài toán phục hồi trở nên khó hơn đáng kể so với bài toán


<!-- [Vol. 4B | Book Page 209 | PDF Page 229] -->
<a id="page-209"></a>

![Fig. 79. An array of black and white pixels together with its row sums r_i, column sums c_j, and diagonal sums a_d, b_d.](../../assets/vol4b/v4b_p209_fig_79_cheshire.png)

**Hình 79.** Một mảng gồm các điểm ảnh đen và trắng cùng với các tổng hàng $r_i$, tổng cột $c_j$, và tổng đường chéo $a_d$, $b_d$ của nó.

liên tục tương ứng, vốn có sẵn các phép chiếu từ nhiều góc độ khác nhau. Chẳng hạn, hãy lưu ý rằng "bài toán 8 quân hậu" cổ điển — đặt tám quân hậu không ăn nhau trên một bàn cờ vua — tương đương với việc giải một bài toán chụp cắt lớp kỹ thuật số $8 \times 8$ với các ràng buộc $r_i = 1$, $c_j = 1$, $a_d \le 1$, và $b_d \le 1$.

Các ràng buộc của Hình 79 có vẻ khá chặt chẽ, vì vậy ta có thể kỳ vọng rằng hầu hết các điểm ảnh $x_{i,j}$ đều được xác định duy nhất bởi các tổng đã cho. Chẳng hạn, việc $a_1 = \cdots = a_5 = 0$ cho ta biết rằng $x_{i,j} = 0$ bất cứ khi nào $i + j \le 6$; và những suy diễn tương tự cũng có thể thực hiện được tại cả bốn góc của bức ảnh. Một "ước lượng sơ bộ" thô thiển gợi ý rằng ta được cho hơn $150$ tổng một chút, hầu hết mỗi tổng chiếm $5$ bit; do đó ta có khoảng $150 \times 5 = 750$ bit dữ liệu, mà từ đó ta muốn phục hồi $25 \times 30 = 750$ điểm ảnh $x_{i,j}$. Tuy nhiên, trên thực tế, bài toán này hóa ra lại có hàng tỷ nghiệm (xem Hình 80), mà hầu hết trong số đó chẳng giống mèo chút nào! Bài tập 106 cung cấp một ước lượng đỡ thô hơn, cho thấy sự dồi dào về số lượng nghiệm này thực ra không có gì đáng ngạc nhiên.

![Fig. 80. Extreme solutions to the constraints of Fig. 79.](../../assets/vol4b/v4b_p209_fig_80_extreme_cheshire.png)

**Hình 80.** Các nghiệm cực trị cho các ràng buộc của Hình 79.


<!-- [Vol. 4B | Book Page 210 | PDF Page 230] -->
<a id="page-210"></a>

Một bài toán chụp cắt lớp kỹ thuật số như Hình 79 dễ dàng được biểu diễn dưới dạng một dãy các mệnh đề cần thỏa mãn, bởi vì mỗi yêu cầu riêng lẻ chỉ là một trường hợp đặc biệt của các ràng buộc lực lượng mà ta đã xem xét trong các mệnh đề của (18)–(21). Bài toán này khác với các thực thể khác của SAT mà ta vừa thảo luận, chủ yếu bởi vì nó bao gồm *hoàn toàn* các ràng buộc lực lượng: Đó là vấn đề giải $25 + 30 + 54 + 54 = 163$ phương trình tuyến tính đồng thời theo $750$ biến $x_{i,j}$, trong đó mỗi biến phải bằng $0$ hoặc $1$. Vì vậy về bản chất nó là một thực thể của *quy hoạch nguyên* (*integer programming* — IP), chứ không phải một thực thể của tính thỏa mãn được (SAT). Mặt khác, Bailleux và Boufkhad đã thiết kế các mệnh đề (20) và (21) chính là bởi vì họ muốn áp dụng các bộ giải SAT, chứ không phải các bộ giải IP, cho chụp cắt lớp kỹ thuật số. Trong trường hợp của Hình 79, phương pháp của họ tạo ra xấp xỉ $40{,}000$ mệnh đề theo $9{,}000$ biến, chứa tổng cộng khoảng $100{,}000$ literal.

Hình 80(b) minh họa một nghiệm khác biệt nhiều nhất có thể so với Hình 79. Như vậy nó cực tiểu hóa tổng $x_{1,24} + x_{2,5} + x_{2,6} + \cdots + x_{25,21}$ của $182$ biến tương ứng với các điểm ảnh đen, trên tất cả các nghiệm nhận giá trị $0$-hoặc-$1$ của hệ phương trình tuyến tính. Nếu ta sử dụng quy hoạch tuyến tính để cực tiểu hóa tổng đó trên $0 \le x_{i,j} \le 1$, mà *không* đòi hỏi các biến phải là số nguyên, ta tìm thấy gần như ngay lập tức rằng giá trị nhỏ nhất là $\approx 31.38$ dưới các điều kiện nới lỏng này; do đó mọi bức ảnh đen trắng phải có ít nhất $32$ điểm ảnh đen chung với Hình 79. Hơn nữa, Hình 80(b) — vốn có thể được tính toán trong vài giây bởi các bộ giải IP phổ biến rộng rãi như CPLEX — thực sự đạt được giá trị nhỏ nhất này. Ngược lại, các bộ giải SAT tối tân tính đến năm 2013 lại gặp rất nhiều khó khăn trong việc tìm ra một bức ảnh như vậy, ngay cả khi đã được cho biết rằng một nghiệm có $32$ điểm chung là khả thi.

Các phần (a) và (c) của Hình 80, tương tự như vậy, khá liên quan đến trình độ hiện tại của nghệ thuật giải SAT: Chúng biểu diễn hàng trăm thực thể SAT riêng lẻ, trong đó $k$ biến đầu tiên được đặt bằng các giá trị đã biết cụ thể và ta cố gắng tìm một nghiệm với biến tiếp theo lần lượt bằng $0$ hoặc $1$. Một số bài toán con nảy sinh trong khi tính toán các hàng $6$ và $7$ của Hình 80(c) hóa ra khá thách thức, mặc dù có thể giải quyết được trong vài giờ; và các bài toán tương tự, tương ứng với các kiểu thứ tự từ điển khác nhau, dường như vẫn nằm ngoài tầm với của các phương pháp định hướng SAT đương đại. Thế nhưng các bộ giải IP lại xử lý gọn gàng các bài toán này một cách dễ dàng. (Xem các bài tập 109 và 111.)

Nếu ta cung cấp thêm thông tin về một bức ảnh, cơ hội phục hồi duy nhất bức ảnh đó của chúng ta tự nhiên sẽ được nâng cao. Ví dụ, giả sử ta cũng tính các số $r'_i$, $c'_j$, $a'_d$, và $b'_d$, dùng để đếm các *mạch số $1$* (*runs of $1$s*) xuất hiện trong mỗi hàng, cột, và đường chéo. (Ta có $r'_1 = 1$, $r'_2 = 2$, $r'_3 = 4$, v.v.) Với dữ liệu bổ sung này, ta có thể chỉ ra rằng Hình 79 là nghiệm duy nhất, bởi vì một tập hợp các mệnh đề thích hợp hóa ra là không thỏa mãn được. Bài tập 117 giải thích một cách thức mà nhờ đó (20) và (21) có thể được sửa đổi để chúng cung cấp các ràng buộc dựa trên số đếm các mạch. Hơn nữa, không khó để diễn đạt các ràng buộc thậm chí còn chi tiết hơn nữa, chẳng hạn như khẳng định rằng "cột $4$ chứa các mạch có độ dài tương ứng là $(6, 1, 3)$," dưới dạng một dãy các mệnh đề; xem bài tập 438.

**Các ví dụ về SAT — tóm tắt.** Giờ đây ta đã thấy những bằng chứng thuyết phục cho thấy các mệnh đề Boole đơn giản — các phép AND của các phép OR của các literal — cực kỳ linh hoạt. Trong số nhiều ứng dụng khác, ta đã sử dụng chúng để mã hóa các bài toán tô màu đồ thị, phân tích số nguyên ra thừa số,


<!-- [Vol. 4B | Book Page 211 | PDF Page 231] -->
<a id="page-211"></a>

kiểm thử lỗi phần cứng, học máy, kiểm tra mô hình, và chụp cắt lớp. Và quả thực, Mục 7.9 sẽ chứng minh rằng 3SAT là "gương mặt đại diện" cho các bài toán NP-đầy đủ nói chung: *Bất kỳ* bài toán nào trong NP — vốn là một lớp khổng lồ, về cơ bản bao gồm tất cả các câu hỏi có-hoặc-không có kích thước $N$ mà câu trả lời khẳng định của chúng có thể kiểm chứng được trong $N^{O(1)}$ bước — đều có thể được phát biểu dưới dạng một thực thể tương đương của 3SAT, mà không làm tăng kích thước bài toán lên quá nhiều.

**Quay lui cho bài toán SAT.** Được rồi, ta đã thấy một sự đa dạng đến chóng mặt các ví dụ hấp dẫn và quan trọng của SAT đang vẫy gọi được giải quyết. Ta sẽ giải chúng bằng cách nào đây?

Bất kỳ thực thể nào của SAT có liên quan đến ít nhất một biến đều có thể được giải một cách có hệ thống bằng cách chọn một biến và đặt nó bằng $0$ hoặc $1$. Mỗi lựa chọn trong hai lựa chọn đó đều mang lại cho ta một thực thể nhỏ hơn của SAT; vì vậy ta có thể tiếp tục cho đến khi chạm tới hoặc một thực thể rỗng — vốn thỏa mãn được một cách tầm thường, bởi vì chẳng có mệnh đề nào cần phải được thỏa mãn — hoặc một thực thể có chứa một mệnh đề rỗng. Trong trường hợp thứ hai, ta phải lùi lại và xem xét lại một trong các lựa chọn trước đó của mình, tiếp tục theo cùng cách thức như vậy cho đến khi ta hoặc thành công hoặc vét cạn mọi khả năng.

Ví dụ, hãy xét lại công thức $F$ trong (1). Nếu ta đặt $x_1 = 0$, $F$ rút gọn thành $\bar{x}_2 \land (x_2 \lor x_3)$, bởi vì mệnh đề đầu tiên $(x_1 \lor \bar{x}_2)$ mất đi $x_1$ của nó, trong khi hai mệnh đề cuối cùng chứa $\bar{x}_1$ và được thỏa mãn. Sẽ rất thuận tiện nếu có một ký hiệu cho bài toán rút gọn này; vì vậy ta hãy viết
$$F|_{{\bar{x}}_1} = \bar{x}_2 \land (x_2 \lor x_3). \tag{54}$$
Tương tự, nếu ta đặt $x_1 = 1$, ta thu được bài toán rút gọn
$$F|_{x_1} = (x_2 \lor x_3) \land \bar{x}_3 \land (\bar{x}_2 \lor x_3). \tag{55}$$
$F$ thỏa mãn được khi và chỉ khi ta có thể thỏa mãn hoặc (54) hoặc (55).

Tổng quát, nếu $F$ là một tập mệnh đề bất kỳ và nếu $l$ là một literal bất kỳ, thì $F|_l$ (đọc là "$F$ khi biết $l$" hoặc "$F$ với điều kiện $l$") là tập các mệnh đề thu được từ $F$ bằng cách
- loại bỏ mọi mệnh đề có chứa $l$; và
- loại bỏ $\bar{l}$ khỏi mọi mệnh đề có chứa $\bar{l}$.

Phép toán đặt điều kiện này có tính giao hoán, theo nghĩa là $F|_l|_{l'} = F|_{l'}|_l$ khi $l' \ne \bar{l}$. Nếu $L = \{l_1, \ldots, l_k\}$ là một tập hợp bất kỳ gồm các literal phân biệt chặt, ta cũng có thể viết $F|_L = F|_{l_1}|\cdots|_{l_k}$. Theo các thuật ngữ này, $F$ thỏa mãn được khi và chỉ khi $F|_L = \emptyset$ đối với một tập $L$ nào đó như vậy, bởi vì các literal của $L$ thỏa mãn mọi mệnh đề của $F$ khi $F|_L = \emptyset$.

Do đó, chiến lược có hệ thống dành cho SAT vừa được phác thảo ở trên có thể được phát biểu thành thủ tục đệ quy $B(F)$ sau đây, trả về giá trị đặc biệt $\bot$ khi $F$ không thỏa mãn được, ngược lại nó trả về một tập $L$ làm thỏa mãn $F$:
$$B(F) = \begin{cases}
\text{Nếu } F = \emptyset, \text{ trả về } \emptyset.\text{ ($F$ thỏa mãn được một cách tầm thường.)} \\
\text{Ngược lại nếu } \epsilon \in F, \text{ trả về } \bot.\text{ ($F$ không thỏa mãn được.)} \\
\text{Ngược lại gọi $l$ là một literal trong $F$ và đặt } L \leftarrow B(F|_l). \\
\text{Nếu } L \ne \bot, \text{ trả về } L \cup l.\text{ Ngược lại đặt } L \leftarrow B(F|_{\bar{l}}). \\
\text{Nếu } L \ne \bot, \text{ trả về } L \cup \bar{l}.\text{ Ngược lại trả về } \bot.
\end{cases} \tag{56}$$

Hãy cố gắng cụ thể hóa thuật toán trừu tượng này bằng cách chuyển đổi nó thành mã hiệu quả ở cấp độ thấp hơn. Từ kinh nghiệm trước đây của chúng ta với quay lui, ta biết rằng việc có các cấu trúc dữ liệu cho phép đi nhanh chóng từ


<!-- [Vol. 4B | Book Page 212 | PDF Page 232] -->
<a id="page-212"></a>

$F$ sang $F|_l$, rồi quay ngược trở lại $F$ nếu cần, khi $F$ là một tập mệnh đề và $l$ là một literal, sẽ có ý nghĩa sống còn. Cụ thể, ta sẽ muốn có một cách tốt để tìm tất cả các mệnh đề có chứa một literal cho trước.

Một sự kết hợp giữa các cấu trúc tuần tự và cấu trúc liên kết tự khắc gợi mở cho mục đích này, dựa trên kinh nghiệm của chúng ta với các bài toán phủ chính xác: Ta có thể biểu diễn mỗi mệnh đề như một tập hợp các *ô* (*cells*), trong đó mỗi ô $p$ chứa một literal $l = \mathtt{L}(p)$ cùng với các con trỏ $\mathtt{F}(p)$ và $\mathtt{B}(p)$ trỏ tới các ô khác có chứa $l$, trong một danh sách liên kết đôi. Ta cũng sẽ cần $\mathtt{C}(p)$, chỉ số của mệnh đề mà $p$ thuộc về. Các ô của mệnh đề $C_i$ sẽ nằm ở các vị trí liên tiếp $\mathtt{START}(i) + j$, với $0 \le j < \mathtt{SIZE}(i)$.

Ta sẽ thấy rất thuận tiện khi biểu diễn các literal $x_k$ và $\bar{x}_k$, vốn liên quan đến biến $x_k$, bằng cách sử dụng các số nguyên $2k$ và $2k + 1$. Với quy ước này ta có
$$\bar{l} = l \oplus 1 \qquad\text{và}\qquad |l| = x_{l \gg 1}. \tag{57}$$
Cài đặt của chúng ta cho (56) sẽ giả sử rằng các biến là $x_1$, $x_2$, $\ldots$, $x_n$; do đó $2n$ literal khả dĩ sẽ nằm trong phạm vi $2 \le l \le 2n + 1$.

Các ô từ $0$ đến $2n + 1$ được dành riêng cho các mục đích đặc biệt: Ô $l$ là phần tử đầu (head) của danh sách cho các lần xuất hiện của $l$ trong các ô khác. Hơn nữa, nếu $l$ là một literal có giá trị chưa được cố định, $\mathtt{C}(l)$ sẽ là độ dài của danh sách đó, tức là số lượng các mệnh đề hiện đang hoạt động mà trong đó $l$ xuất hiện.

Ví dụ, $m = 7$ mệnh đề bậc ba $R'$ của (7) có thể được biểu diễn nội bộ trong $2n + 2 + 3m = 31$ ô như sau, sử dụng các quy ước này:
$$\begin{array}{r@{\;=\;}*{31}{c@{\;}}}
p & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 & 29 & 30 \\
\mathtt{L}(p) & - & - & - & - & - & - & - & - & - & - & 9 & 7 & 3 & 8 & 7 & 5 & 6 & 5 & 3 & 8 & 4 & 3 & 8 & 6 & 2 & 9 & 6 & 4 & 7 & 4 & 2 \\
\mathtt{F}(p) & - & - & 30 & 21 & 29 & 17 & 26 & 28 & 22 & 25 & 9 & 7 & 3 & 8 & 11 & 5 & 6 & 15 & 12 & 13 & 4 & 18 & 19 & 16 & 2 & 10 & 23 & 20 & 14 & 27 & 24 \\
\mathtt{B}(p) & - & - & 24 & 12 & 20 & 15 & 16 & 11 & 13 & 10 & 25 & 14 & 18 & 19 & 28 & 17 & 23 & 5 & 21 & 22 & 27 & 3 & 8 & 26 & 30 & 9 & 6 & 29 & 7 & 4 & 2 \\
\mathtt{C}(p) & - & - & 2 & 3 & 3 & 2 & 3 & 3 & 3 & 2 & 7 & 7 & 7 & 6 & 6 & 6 & 5 & 5 & 5 & 4 & 4 & 4 & 3 & 3 & 3 & 2 & 2 & 2 & 1 & 1 & 1
\end{array}$$
Các literal của mỗi mệnh đề xuất hiện theo thứ tự giảm dần ở đây; ví dụ, các literal $\mathtt{L}(p) = (8, 4, 3)$ trong các ô từ $19$ đến $21$ biểu diễn mệnh đề $x_4 \lor x_2 \lor \bar{x}_1$, xuất hiện dưới dạng mệnh đề thứ tư, '$4\bar{1}2$' trong (7). Thứ tự này hóa ra lại khá hữu ích, bởi vì ta sẽ luôn chọn biến nhỏ nhất chưa được gán giá trị làm $l$ hoặc $\bar{l}$ trong (56); khi đó $l$ hoặc $\bar{l}$ sẽ luôn xuất hiện ở phía bên phải của các mệnh đề chứa nó, và ta có thể loại bỏ nó hoặc đặt nó trở lại chỉ bằng cách thay đổi các trường $\mathtt{SIZE}$ có liên quan.

Các mệnh đề trong ví dụ này có $\mathtt{START}(i) = 31 - 3i$ với $1 \le i \le 7$, và $\mathtt{SIZE}(i) = 3$ khi quá trình tính toán bắt đầu.

**Thuật toán A** (*Thỏa mãn được bằng quay lui*). Cho các mệnh đề khác rỗng $C_1 \land \cdots \land C_m$ trên $n > 0$ biến Boole $x_1 \ldots x_n$, được biểu diễn như trên, thuật toán này tìm ra một nghiệm khi và chỉ khi các mệnh đề là thỏa mãn được. Nó ghi lại tiến trình hiện tại của mình trong một mảng $m_1 \ldots m_n$ gồm các "nước đi", mà ý nghĩa của chúng được giải thích bên dưới.

**A1.** [Khởi tạo.] Đặt $a \leftarrow m$ và $d \leftarrow 1$. (Ở đây $a$ biểu diễn số lượng mệnh đề đang hoạt động, và $d$ biểu diễn độ-sâu-cộng-một trong một cây tìm kiếm ngầm định.)

**A2.** [Chọn.] Đặt $l \leftarrow 2d$. Nếu $\mathtt{C}(l) \le \mathtt{C}(l + 1)$, đặt $l \leftarrow l + 1$. Sau đó đặt $m_d \leftarrow (l \mathbin{\&} 1) + 4[\mathtt{C}(l \oplus 1) = 0]$. (Xem bên dưới.) Kết thúc thành công nếu $\mathtt{C}(l) = a$.

**A3.** [Loại bỏ $\bar{l}$.] Xóa $\bar{l}$ khỏi tất cả các mệnh đề đang hoạt động; nhưng chuyển sang A5 nếu việc đó làm cho một mệnh đề trở thành rỗng. (Ta muốn bỏ qua $\bar{l}$, bởi vì ta đang làm cho $l$ đúng.)


<!-- [Vol. 4B | Book Page 213 | PDF Page 233] -->
<a id="page-213"></a>

![Fig. 81. The search tree that is implicitly traversed by Algorithm A, when that algorithm is applied to the eight unsatisfiable clauses R defined in (6).](../../assets/vol4b/v4b_p213_fig_81_search_tree.png)

**Hình 81.** Cây tìm kiếm được duyệt ngầm định bởi Thuật toán A, khi thuật toán đó được áp dụng cho tám mệnh đề không thỏa mãn được $R$ định nghĩa trong (6). Các nút nhánh được gán nhãn bằng biến đang được kiểm tra; các nút lá được gán nhãn bằng một mệnh đề bị phát hiện là mâu thuẫn.

**A4.** [Hủy kích hoạt các mệnh đề của $l$.] Ẩn tất cả các mệnh đề có chứa $l$. (Các mệnh đề đó hiện đã được thỏa mãn.) Sau đó đặt $a \leftarrow a - \mathtt{C}(l)$, $d \leftarrow d + 1$, và quay lại A2.

**A5.** [Thử lại.] Nếu $m_d < 2$, đặt $m_d \leftarrow 3 - m_d$, $l \leftarrow 2d + (m_d \mathbin{\&} 1)$, và chuyển sang A3.

**A6.** [Quay lui.] Kết thúc không thành công nếu $d = 1$ (các mệnh đề không thỏa mãn được). Ngược lại đặt $d \leftarrow d - 1$ và $l \leftarrow 2d + (m_d \mathbin{\&} 1)$.

**A7.** [Tái kích hoạt các mệnh đề của $l$.] Đặt $a \leftarrow a + \mathtt{C}(l)$, và bỏ ẩn tất cả các mệnh đề có chứa $l$. (Các mệnh đề đó hiện chưa được thỏa mãn, bởi vì $l$ không còn đúng nữa.)

**A8.** [Khôi phục $\bar{l}$.] Đưa $\bar{l}$ trở lại vào tất cả các mệnh đề đang hoạt động có chứa nó. Sau đó quay lại A5. $\blacksquare$

(Xem bài tập 121 để biết chi tiết về các phép toán xử lý danh sách cấp thấp cần thiết nhằm cập nhật các cấu trúc dữ liệu ở các bước A3 và A4, và hoàn nguyên chúng ở A7 và A8.)

Các mã nước đi $m_j$ của Thuật toán A là các số nguyên nằm giữa $0$ và $5$ dùng để mã hóa trạng thái tiến triển của thuật toán như sau:
- $m_j = 0$ có nghĩa là ta đang thử $x_j = 1$ và chưa thử $x_j = 0$.
- $m_j = 1$ có nghĩa là ta đang thử $x_j = 0$ và chưa thử $x_j = 1$.
- $m_j = 2$ có nghĩa là ta đang thử $x_j = 1$ sau khi $x_j = 0$ đã thất bại.
- $m_j = 3$ có nghĩa là ta đang thử $x_j = 0$ sau khi $x_j = 1$ đã thất bại.
- $m_j = 4$ có nghĩa là ta đang thử $x_j = 1$ khi $\bar{x}_j$ không xuất hiện.
- $m_j = 5$ có nghĩa là ta đang thử $x_j = 0$ khi $x_j$ không xuất hiện.

Các mã $4$ và $5$ đề cập đến cái gọi là "các literal thuần" ("pure literals"): Nếu không có mệnh đề nào chứa literal $\bar{l}$, ta không thể sai lầm khi giả sử rằng $l$ là đúng.

Ví dụ, khi Thuật toán A được cung cấp các mệnh đề (7), nó tiến thẳng một mạch tới nghiệm bằng cách đặt $m_1 m_2 m_3 m_4 = 1014$; nghiệm là $x_1 x_2 x_3 x_4 = 0101$. Nhưng khi các mệnh đề không thỏa mãn được (6) được đưa vào, các xâu mã liên tiếp $m_1 \ldots m_d$ ở bước A2 là
$$1, 11, 110, 1131, 121, 1211, 1221, 21, 211, 2111, 2121, 221, 2221, \tag{58}$$
trước khi thuật toán bỏ cuộc. (Xem Hình 81.)


<!-- [Vol. 4B | Book Page 214 | PDF Page 234] -->
<a id="page-214"></a>

Việc thỉnh thoảng hiển thị xâu hiện tại $m_1 \ldots m_d$ là rất hữu ích, như một chỉ báo thuận tiện về tiến độ; xâu này tăng dần theo thứ tự từ điển. Quả thực, những quy luật thú vị xuất hiện khi các chữ số $2$ và $3$ dần dần dịch chuyển sang bên trái. (Hãy thử xem!)

Khi thuật toán kết thúc thành công ở bước A2, một phép gán thỏa mãn có thể được đọc ra từ bảng nước đi bằng cách đặt $x_j \leftarrow 1 \oplus (m_j \mathbin{\&} 1)$ với $1 \le j \le d$. Thuật toán A dừng lại sau khi tìm thấy một nghiệm đơn lẻ; xem bài tập 122 nếu bạn muốn tìm tất cả các nghiệm.

**Các cấu trúc dữ liệu lười (Lazy data structures).** Thay vì sử dụng bộ máy liên kết đôi phức tạp làm nền tảng cho Thuật toán A, thực ra ta có thể xoay xở với một sơ đồ đơn giản hơn nhiều được khám phá bởi Cynthia A. Brown và Paul W. Purdom, Jr. [*IEEE Trans.* **PAMI-4** (1982), 309–316], những người đã đưa ra khái niệm về *các literal được canh* (*watched literals*). Họ nhận thấy rằng ta không thực sự cần phải biết tất cả các mệnh đề có chứa một literal cho trước, bởi vì chỉ có một literal trên mỗi mệnh đề là thực sự có liên quan tại bất kỳ thời điểm cụ thể nào.

Ý tưởng là như thế này: Khi ta làm việc trên các mệnh đề $F|_L$, các biến xuất hiện trong $L$ đã có giá trị được biết, nhưng các biến khác thì chưa. Ví dụ, trong Thuật toán A, biến $x_j$ được ngầm biết là đúng hoặc sai khi $j \le d$, nhưng giá trị của nó là chưa biết khi $j > d$. Một tình huống như vậy được gọi là một *phép gán bộ phận* (*partial assignment*). Một phép gán bộ phận là *nhất quán* (*consistent*) với một tập mệnh đề nếu không có mệnh đề nào bao gồm toàn các literal sai. Các thuật toán cho SAT thường chỉ làm việc với các phép gán bộ phận nhất quán; mục tiêu là chuyển đổi chúng thành các phép gán *toàn phần* (*total* assignments) nhất quán, bằng cách dần dần loại bỏ các giá trị chưa biết.

Như vậy mỗi mệnh đề trong một phép gán bộ phận nhất quán có ít nhất một literal không sai; và ta có thể điều chỉnh dữ liệu sao cho một literal như vậy xuất hiện đầu tiên, khi mệnh đề được biểu diễn trong bộ nhớ. Nhiều literal không sai có thể cùng có mặt, nhưng chỉ một trong số chúng được chỉ định làm "đối tượng được canh" ("watchee") của mệnh đề. Khi một literal được canh trở thành sai, ta có thể tìm một literal không sai khác để hoán đổi vào vị trí của nó — trừ khi mệnh đề đó đã bị rút gọn thành một mệnh đề đơn vị, một mệnh đề có kích thước $1$.

Với một sơ đồ như vậy, ta chỉ cần duy trì một danh sách tương đối ngắn cho mỗi literal $l$, cụ thể là một danh sách $W_l$ gồm tất cả các mệnh đề hiện đang canh $l$. Danh sách này có thể được liên kết đơn. Do đó ta chỉ cần một liên kết cho mỗi mệnh đề; và ta có tổng cộng chỉ $2n + m$ liên kết tất cả, thay vì hai liên kết cho mỗi *ô* như đòi hỏi của Thuật toán A.

Hơn nữa — và đây là phần tuyệt vời nhất! — *không cần phải thực hiện bất kỳ cập nhật nào cho các danh sách canh khi quay lui*. Các phép toán quay lui không bao giờ làm sai một literal không sai, bởi vì chúng chỉ thay đổi các giá trị từ đã biết sang chưa biết. Có lẽ vì lý do này, các cấu trúc dữ liệu dựa trên các literal được canh được gọi là *lười* (*lazy*), đối lập với các cấu trúc dữ liệu "hăng hái" ("eager") của Thuật toán A.

Do đó, chúng ta hãy thiết kế lại Thuật toán A và làm cho nó thư thả hơn. Cấu trúc dữ liệu mới của chúng ta cho mỗi ô $p$ chỉ có một trường duy nhất, $\mathtt{L}(p)$; các trường khác $\mathtt{F}(p)$, $\mathtt{B}(p)$, $\mathtt{C}(p)$ không còn cần thiết nữa, và ta cũng chẳng cần $2n + 2$ ô đặc biệt. Như trước đây, ta sẽ biểu diễn các mệnh đề một cách tuần tự, với các literal của $C_j$ bắt đầu tại $\mathtt{START}(j)$ với $1 \le j \le m$. Literal được canh sẽ là literal nằm trong $\mathtt{START}(j)$; và một trường mới, $\mathtt{LINK}(j)$, sẽ là chỉ số của một mệnh đề khác có cùng literal được canh (hoặc bằng $0$, nếu $C_j$ là mệnh đề cuối cùng như vậy). Hơn nữa, thuật toán mới của chúng ta sẽ không


<!-- [Vol. 4B | Book Page 215 | PDF Page 235] -->
<a id="page-215"></a>

cần đến $\mathtt{SIZE}(j)$. Thay vào đó, ta có thể giả sử rằng literal cuối cùng của $C_j$ nằm ở vị trí $\mathtt{START}(j - 1) - 1$, miễn là ta định nghĩa $\mathtt{START}(0)$ một cách thích hợp.

Thủ tục thu được ngắn gọn và ngọt ngào đến mức gần như khó tin. Nó chắc chắn là bộ giải SAT đơn giản nhất có thể tự hào là hiệu quả trên các bài toán có kích thước vừa phải:

**Thuật toán B** (*Thỏa mãn được bằng cách canh*). Cho các mệnh đề khác rỗng $C_1 \land \cdots \land C_m$ trên $n > 0$ biến Boole $x_1 \ldots x_n$, được biểu diễn như trên, thuật toán này tìm ra một nghiệm khi và chỉ khi các mệnh đề là thỏa mãn được. Nó ghi lại tiến trình hiện tại của mình trong một mảng $m_1 \ldots m_n$ gồm các "nước đi", mà ý nghĩa của chúng đã được giải thích ở trên.

**B1.** [Khởi tạo.] Đặt $d \leftarrow 1$.

**B2.** [Vui mừng hoặc chọn.] Nếu $d > n$, kết thúc thành công. Ngược lại đặt $m_d \leftarrow [W_{2d} = 0 \text{ hoặc } W_{2d+1} \ne 0]$ và $l \leftarrow 2d + m_d$.

**B3.** [Loại bỏ $\bar{l}$ nếu có thể.] Với mọi $j$ sao cho $\bar{l}$ đang được canh trong $C_j$, hãy canh một literal khác của $C_j$. Nhưng chuyển sang B5 nếu việc đó không thể thực hiện được. (Xem bài tập 124.)

**B4.** [Tiến lên.] Đặt $W_{\bar{l}} \leftarrow 0$, $d \leftarrow d + 1$, và quay lại B2.

**B5.** [Thử lại.] Nếu $m_d < 2$, đặt $m_d \leftarrow 3 - m_d$, $l \leftarrow 2d + (m_d \mathbin{\&} 1)$, và chuyển sang B3.

**B6.** [Quay lui.] Kết thúc không thành công nếu $d = 1$ (các mệnh đề không thỏa mãn được). Ngược lại đặt $d \leftarrow d - 1$ và quay lại B5. $\blacksquare$

Độc giả được đặc biệt khuyến khích làm bài tập 124, trong đó chỉ rõ các phép toán cấp thấp cần thiết ở bước B3. Các phép toán đó hoàn thành về cơ bản mọi thứ mà Thuật toán B cần làm.

Thuật toán này không sử dụng các mã nước đi $4$ hoặc $5$, bởi vì các cấu trúc dữ liệu lười không có đủ thông tin để nhận diện các literal thuần. May mắn thay, các literal thuần tương đối không quan trọng trong thực tế; các bài toán được hưởng lợi từ lối tắt literal thuần thường cũng có thể được giải nhanh chóng mà không cần đến nó.

Hãy lưu ý rằng các bước A2 và B2 sử dụng các tiêu chí khác nhau để quyết định xem nên thử $x_d = 1$ hay $x_d = 0$ trước tại mỗi nhánh của cây tìm kiếm. Thuật toán A chọn phương án làm thỏa mãn nhiều mệnh đề nhất; Thuật toán B chọn làm cho $l$ đúng thay vì $\bar{l}$ nếu danh sách canh của $\bar{l}$ rỗng nhưng danh sách canh của $l$ thì không. (Tất cả các mệnh đề mà trong đó $\bar{l}$ đang được canh sẽ phải thay đổi, nhưng những mệnh đề chứa $l$ thì đã được thỏa mãn và ở trạng thái tốt.) Trong trường hợp hòa, cả hai thuật toán đều đặt $m_d \leftarrow 1$, tương ứng với $x_d = 0$. Lý do là các thực thể của SAT do con người thiết kế có xu hướng có các nghiệm được tạo thành từ phần lớn là các literal sai.

**Các nước đi bắt buộc từ các mệnh đề đơn vị.** Logic đơn giản của Thuật toán B hoạt động tốt trên nhiều bài toán không quá lớn. Nhưng sự khăng khăng của nó trong việc đặt $x_1$ trước, rồi đến $x_2$, v.v., làm cho nó trở nên khá kém hiệu quả trên nhiều bài toán khác, bởi vì nó không tận dụng được các mệnh đề đơn vị. Một mệnh đề đơn vị $(l)$ buộc $l$ phải đúng; do đó việc phân nhánh hai chiều là không cần thiết bất cứ khi nào có mặt một mệnh đề đơn vị. Hơn nữa, các mệnh đề đơn vị không hề hiếm: Còn lâu mới hiếm. Kinh nghiệm cho thấy chúng hầu như có mặt ở khắp mọi nơi trong thực tế, đến nỗi các cây tìm kiếm thực sự thường chỉ bao gồm hàng chục nút nhánh thay vì hàng nghìn hay hàng triệu nút.

Tầm quan trọng của các mệnh đề đơn vị đã được nhận ra ngay từ bản cài đặt máy tính đầu tiên của một bộ giải SAT, được thiết kế bởi Martin Davis, George Logemann,


<!-- [Vol. 4B | Book Page 216 | PDF Page 236] -->
<a id="page-216"></a>

và Donald Loveland [*CACM* **5** (1962), 394–397] và dựa trên những ý tưởng mà Davis đã phát triển trước đó cùng với Hilary Putnam [*JACM* **7** (1960), 201–215]. Họ đã mở rộng Thuật toán A bằng cách đưa vào các cơ chế nhận biết khi kích thước của một mệnh đề giảm xuống còn $1$, hoặc khi số lượng các mệnh đề chưa thỏa mãn chứa một literal giảm xuống còn $0$. Trong những trường hợp như vậy, họ đưa các biến vào một "danh sách sẵn sàng" ("ready list"), và gán các biến đó bằng các giá trị cố định trước khi thực hiện bất kỳ sự phân nhánh hai chiều nào tiếp theo. Chương trình thu được khá phức tạp; quả thực, bộ nhớ máy tính vào thời đó hạn chế đến mức họ đã cài đặt việc phân nhánh bằng cách ghi toàn bộ dữ liệu cho nút hiện tại của cây tìm kiếm lên băng từ, rồi quay lui khi cần thiết bằng cách khôi phục dữ liệu từ các bản ghi băng từ vừa được ghi gần nhất! Tên của bốn tác giả này giờ đây được lưu danh trong thuật ngữ "thuật toán DPLL", dùng để chỉ chung việc giải SAT thông qua phép gán bộ phận và quay lui.

Brown và Purdom, trong bài báo đã dẫn ở trên, đã chỉ ra rằng các mệnh đề đơn vị có thể được phát hiện đơn giản hơn bằng cách sử dụng các literal được canh như trong Thuật toán B. Ta có thể bổ sung các cấu trúc dữ liệu của thuật toán đó bằng cách đưa vào các chỉ số $h_1 \ldots h_n$ sao cho biến có giá trị đang được đặt ở độ sâu $d$ là $x_{h_d}$ thay vì $x_d$. Hơn nữa ta có thể sắp xếp các biến chưa được đặt giá trị mà danh sách canh của chúng không rỗng thành một danh sách vòng được gọi là "vòng hoạt động" ("active ring"); ý tưởng là đi dọc theo vòng hoạt động, kiểm tra xem liệu có biến nào của nó hiện đang nằm trong một mệnh đề đơn vị hay không. Ta chỉ phải dùng đến việc phân nhánh hai chiều nếu ta đi hết một vòng quanh vòng hoạt động mà không tìm thấy bất kỳ mệnh đề đơn vị nào như vậy.

Ví dụ, hãy xét $32$ mệnh đề không thỏa mãn được của $\textit{waerden}(3, 3; 9)$ trong (9). Vòng hoạt động ban đầu là $(1\,2\,3\,4\,5\,6\,7)$, bởi vì $8$, $\bar{8}$, $9$, và $\bar{9}$ không được canh ở bất kỳ đâu. Chưa có mệnh đề đơn vị nào. Thuật toán bên dưới sẽ quyết định thử $\bar{1}$ trước; sau đó nó sẽ đổi các mệnh đề $123$, $135$, $147$, và $159$ tương ứng thành $213$, $315$, $417$, và $519$, để không còn ai canh literal sai $1$ nữa. Vòng hoạt động trở thành $(2\,3\,4\,5\,6\,7)$ và lựa chọn tiếp theo là $\bar{2}$; vì vậy $213$, $234$, $246$, và $258$ biến đổi tương ứng thành $312$, $324$, $426$, $528$. Bây giờ, với vòng hoạt động $(3\,4\,5\,6\,7)$, mệnh đề đơn vị '$3$' được phát hiện (bởi vì $1$ và $2$ đều sai trong '$312$'). Điều này thúc đẩy những thay đổi tiếp theo, và những bước đầu tiên của quá trình tính toán có thể được tóm tắt như sau:
$$\begin{array}{c@{\quad}c@{\quad}c@{\quad}c@{\quad}l}
\text{Vòng hoạt động} & x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 & \text{Đơn vị} & \text{Lựa chọn} & \text{Các mệnh đề bị thay đổi} \\
(1\,2\,3\,4\,5\,6\,7) & \mathtt{-\ -\ -\ -\ -\ -\ -\ -\ -} & & \bar{1} & 213, 315, 417, 519 \\
(2\,3\,4\,5\,6\,7) & \mathtt{0\ -\ -\ -\ -\ -\ -\ -\ -} & & \bar{2} & 312, 324, 426, 528 \\
(3\,4\,5\,6\,7) & \mathtt{0\ 0\ -\ -\ -\ -\ -\ -\ -} & 3 & 3 & \bar{4}\bar{3}\bar{5}, \bar{5}\bar{3}\bar{7}, \bar{6}\bar{3}\bar{9} \\
(4\,5\,6\,7) & \mathtt{0\ 0\ 1\ -\ -\ -\ -\ -\ -} & & \bar{4} & 624, 714, 546, 648 \\
(5\,6\,7) & \mathtt{0\ 0\ 1\ 0\ -\ -\ -\ -\ -} & 6 & 6 & \bar{9}\bar{3}\bar{6}, \bar{7}\bar{6}\bar{8} \\
(9\,7\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ -\ -\ -} & \bar{9} & \bar{9} & \\
(7\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ -\ -\ 0} & 7 & 7 & \bar{8}\bar{6}\bar{7}, \bar{8}\bar{7}\bar{9} \\
(8\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ 1\ -\ 0} & \bar{8} & \bar{8} & \\
(5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ 1\ 0\ 0} & 5, \bar{5} & \multicolumn{2}{l}{\text{Quay lui}} \\
(6\,9\,7\,8\,5) & \mathtt{0\ 0\ 1\ -\ -\ -\ -\ -\ -} & & 4 & \bar{5}\bar{3}\bar{4}, \bar{5}\bar{4}\bar{6}, \bar{6}\bar{4}\bar{8} \\
(6\,9\,7\,8\,5) & \mathtt{0\ 0\ 1\ 1\ -\ -\ -\ -\ -} & \bar{5} & \bar{5} & 456, 825, 915, 657, 759
\end{array} \tag{59}$$
Khi tìm thấy $6$, $7$ cũng là một mệnh đề đơn vị; nhưng thuật toán chưa nhìn thấy nó, bởi vì biến $x_6$ được kiểm tra trước. Vòng hoạt động trước hết đổi thành $(7\,5)$ sau khi $6$
