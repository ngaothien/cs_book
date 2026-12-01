<!-- [Vol. 3 | Book Page 73 | PDF Page 84] -->

# 5.2. SẮP XẾP TRONG

HÃY BẮT ĐẦU cuộc thảo luận của chúng ta về "nghệ thuật sắp xếp" (sortsmanship) giỏi bằng cách tiến hành một thí nghiệm nhỏ. Bạn sẽ giải bài toán lập trình sau đây như thế nào?

> "Các ô nhớ `R+1`, `R+2`, `R+3`, `R+4`, và `R+5` chứa năm số. Hãy viết một chương trình máy tính sắp xếp lại các số này, nếu cần, sao cho chúng theo thứ tự tăng dần."

(Nếu bạn đã quen thuộc với một số phương pháp sắp xếp, xin hãy cố gắng hết sức tạm quên chúng đi trong giây lát; hãy tưởng tượng rằng bạn đang giải quyết bài toán này lần đầu tiên, mà không có bất kỳ kiến thức nào trước đó về cách tiến hành.)

*Trước khi đọc tiếp, bạn được yêu cầu tự xây dựng một lời giải cho bài toán này.*

$$\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot$$

Thời gian bạn dành ra để làm bài toán thử thách trên sẽ mang lại thành quả xứng đáng khi bạn tiếp tục đọc chương này. Rất có thể lời giải của bạn thuộc một trong các loại sau đây:

- **A.** *Sắp xếp chèn (insertion sort).* Các phần tử được xem xét từng cái một, và mỗi phần tử mới được chèn vào vị trí thích hợp so với các phần tử đã được sắp xếp trước đó. (Đây là cách nhiều người chơi bài bridge xếp bài trên tay mình, nhặt lên từng lá bài một.)
- **B.** *Sắp xếp đổi chỗ (exchange sort).* Nếu phát hiện hai phần tử nằm sai thứ tự, chúng sẽ được đổi chỗ cho nhau. Quá trình này được lặp lại cho đến khi không cần thực hiện thêm phép đổi chỗ nào nữa.
- **C.** *Sắp xếp chọn (selection sort).* Đầu tiên phần tử nhỏ nhất (hoặc có thể là lớn nhất) được xác định vị trí, và bằng cách nào đó nó được tách riêng ra khỏi phần còn lại; sau đó phần tử nhỏ nhất tiếp theo (hoặc lớn nhất tiếp theo) được chọn ra, và cứ tiếp tục như vậy.
- **D.** *Sắp xếp đếm (enumeration sort).* Mỗi phần tử được so sánh với từng phần tử khác; vị trí cuối cùng của một phần tử được xác định bởi số lượng khóa mà nó vượt quá.
- **E.** *Sắp xếp chuyên biệt (special-purpose sort)*, hoạt động rất tốt để sắp xếp năm phần tử như đã nêu trong bài toán, nhưng không dễ dàng tổng quát hóa cho số lượng phần tử lớn hơn.
- **F.** *Một thái độ lười biếng*, khiến bạn phớt lờ lời đề nghị ở trên và quyết định không giải bài toán chút nào. Rất tiếc, đến lúc này bạn đã đọc quá xa và bạn đã đánh mất cơ hội của mình.
- **G.** *Một kỹ thuật siêu sắp xếp mới*, là một cải tiến rõ rệt so với các phương pháp đã biết. (Xin vui lòng thông báo ngay điều này cho tác giả.)

Nếu bài toán được đặt ra cho, chẳng hạn, $1000$ phần tử, chứ không chỉ $5$ phần tử, bạn có thể cũng đã khám phá ra một số kỹ thuật tinh tế hơn sẽ được đề cập sau. Dù sao đi nữa, khi giải quyết một bài toán mới, thông thường cách khôn ngoan là tìm một thủ tục khá hiển nhiên hoạt động được, rồi sau đó cố gắng cải tiến nó. Các trường hợp A, B, và C ở trên dẫn đến những lớp kỹ thuật sắp xếp quan trọng vốn là sự tinh chỉnh của những ý tưởng đơn giản vừa nêu.

Nhiều thuật toán sắp xếp khác nhau đã được phát minh, và chúng ta sẽ thảo luận khoảng $25$ thuật toán trong số đó trong cuốn sách này. Con số phương pháp khá đáng báo động này thực ra chỉ là một phần nhỏ trong số các thuật toán đã được nghĩ ra cho đến nay; nhiều kỹ thuật hiện đã lỗi thời sẽ được lược bỏ khỏi cuộc thảo luận của chúng ta, hoặc

<!-- [Vol. 3 | Book Page 74 | PDF Page 85] -->

chỉ được nhắc đến một cách ngắn gọn. Tại sao lại có nhiều phương pháp sắp xếp đến vậy? Đối với lập trình máy tính, đây là một trường hợp riêng của câu hỏi, "Tại sao lại có nhiều phương pháp $x$ đến vậy?", trong đó $x$ biến thiên trên tập hợp các bài toán; và câu trả lời là mỗi phương pháp đều có những ưu điểm và nhược điểm riêng của nó, sao cho nó vượt trội hơn các phương pháp khác trên một số cấu hình dữ liệu và phần cứng nhất định. Đáng tiếc là không có cách sắp xếp nào được biết đến là "tốt nhất"; có *nhiều* phương pháp tốt nhất, tùy thuộc vào việc cái gì cần được sắp xếp trên máy nào vì mục đích gì. Theo lời của Rudyard Kipling, "Có sáu mươi chín cách sáng tác những bài ca bộ lạc, và từng cách một trong số chúng đều đúng."

Sẽ là một ý hay nếu tìm hiểu các đặc trưng của từng phương pháp sắp xếp, để có thể đưa ra một lựa chọn thông minh cho các ứng dụng cụ thể. May mắn thay, việc học các thuật toán này không phải là một nhiệm vụ quá ghê gớm, bởi vì chúng có mối liên hệ qua lại với nhau theo những cách thú vị.

Ở đầu chương này chúng ta đã định nghĩa các thuật ngữ và ký hiệu cơ bản sẽ được sử dụng trong nghiên cứu về sắp xếp: Các bản ghi

$$R_1, R_2, \ldots, R_N \tag{1}$$

cần được sắp xếp theo thứ tự không giảm của các khóa của chúng $K_1, K_2, \ldots, K_N$, về bản chất bằng cách tìm ra một hoán vị $p(1)\,p(2)\ldots p(N)$ sao cho

$$K_{p(1)} \le K_{p(2)} \le \cdots \le K_{p(N)}. \tag{2}$$

Trong mục hiện tại chúng ta quan tâm đến *sắp xếp trong* (internal sorting), khi số lượng bản ghi cần sắp xếp đủ nhỏ để toàn bộ quá trình có thể được thực hiện trong bộ nhớ tốc độ cao của máy tính.

Trong một số trường hợp chúng ta sẽ muốn các bản ghi được sắp xếp lại về mặt vật lý trong bộ nhớ sao cho các khóa của chúng theo đúng thứ tự, trong khi ở các trường hợp khác có thể chỉ cần có một bảng phụ nào đó chỉ định hoán vị là đủ. Nếu các bản ghi và/hoặc các khóa mỗi thứ chiếm khá nhiều từ máy tính trong bộ nhớ, thông thường sẽ tốt hơn nếu lập một bảng mới gồm các địa chỉ liên kết trỏ tới các bản ghi, và thao tác trên các địa chỉ liên kết này thay vì di chuyển các bản ghi cồng kềnh qua lại. Phương pháp này được gọi là *sắp xếp bảng địa chỉ* (address table sorting, xem Hình 6). Nếu khóa ngắn nhưng thông tin vệ tinh của các bản ghi lại dài, khóa có thể được đặt cùng với các địa chỉ liên kết để đạt tốc độ cao hơn; cách này được gọi là *sắp xếp khóa* (keysorting). Các lược đồ sắp xếp khác sử dụng một trường liên kết phụ được đưa vào trong mỗi bản ghi; các liên kết này được thao tác sao cho, ở kết quả cuối cùng, các bản ghi được liên kết với nhau tạo thành một danh sách tuyến tính thẳng, với mỗi liên kết trỏ tới bản ghi tiếp theo. Cách này được gọi là *sắp xếp danh sách* (list sorting, xem Hình 7).

Sau khi sắp xếp bằng phương pháp bảng địa chỉ hoặc danh sách, các bản ghi có thể được sắp xếp lại theo thứ tự tăng dần nếu muốn. Các bài tập 10 và 12 thảo luận những cách thú vị để làm việc này, chỉ đòi hỏi thêm không gian bộ nhớ vừa đủ để chứa một bản ghi; hoặc cách khác, chúng ta có thể chỉ đơn giản di chuyển các bản ghi sang một vùng nhớ mới có khả năng chứa tất cả các bản ghi. Phương pháp sau thường nhanh gấp khoảng hai lần phương pháp trước, nhưng nó đòi hỏi không gian lưu trữ gần gấp đôi. Nhiều ứng dụng có thể xoay xở được mà không cần di chuyển các bản ghi chút nào, vì các trường liên kết thường đã đủ cho tất cả các bước xử lý tiếp theo.

<!-- [Vol. 3 | Book Page 75 | PDF Page 86] -->

![Hình 6. Sắp xếp bảng địa chỉ.](../../assets/vol3/fig_05_06_address_table_sorting.png)

![Hình 7. Sắp xếp danh sách.](../../assets/vol3/fig_05_07_list_sorting.png)

Tất cả các phương pháp sắp xếp mà chúng ta sẽ khảo sát sâu sẽ được minh họa theo bốn cách, thông qua
- a) một mô tả thuật toán bằng ngôn ngữ tự nhiên,
- b) một lưu đồ,
- c) một chương trình MIX, và
- d) một ví dụ áp dụng phương pháp sắp xếp lên một tập hợp nhất định gồm $16$ số.

Để thuận tiện, các chương trình MIX thường sẽ giả sử rằng khóa là số và nằm gọn trong một từ đơn; đôi khi chúng ta thậm chí sẽ giới hạn khóa trong một phần của một từ. Quan hệ thứ tự $<$ sẽ là thứ tự số học thông thường; và bản ghi sẽ chỉ bao gồm riêng khóa đó, không có thông tin vệ tinh. Những giả thiết này làm cho các chương trình ngắn hơn và dễ hiểu hơn, và độc giả sẽ thấy khá dễ dàng để điều chỉnh bất kỳ chương trình nào cho phù hợp với trường hợp tổng quát bằng cách sử dụng sắp xếp bảng địa chỉ hoặc sắp xếp danh sách. Một phân tích về thời gian chạy của mỗi thuật toán sắp xếp sẽ được đưa ra cùng với các chương trình MIX.

**Sắp xếp bằng cách đếm.** Như một ví dụ đơn giản về cách thức chúng ta sẽ nghiên cứu các phương pháp sắp xếp trong, hãy xét ý tưởng "đếm" được nhắc đến ở gần đầu mục này. Phương pháp đơn giản này dựa trên ý tưởng rằng khóa thứ $j$ trong dãy đã sắp xếp cuối cùng sẽ lớn hơn đúng $j - 1$ khóa khác. Nói cách khác, nếu chúng ta biết rằng một khóa nhất định vượt quá đúng $27$ khóa khác, và nếu không có hai khóa nào bằng nhau, thì bản ghi tương ứng cần phải đi vào

<!-- [Vol. 3 | Book Page 76 | PDF Page 87] -->

vị trí $28$ sau khi sắp xếp. Vì vậy ý tưởng là so sánh mọi cặp khóa, đếm xem có bao nhiêu khóa nhỏ hơn mỗi khóa cụ thể.

Cách hiển nhiên để thực hiện các phép so sánh là

$$\bigl((\text{so sánh } K_j \text{ với } K_i)\text{ với } 1 \le j \le N\bigr)\text{ với } 1 \le i \le N;$$

nhưng dễ thấy rằng hơn một nửa số phép so sánh này là dư thừa, bởi vì không cần thiết phải so sánh một khóa với chính nó, và không cần thiết phải so sánh $K_a$ với $K_b$ rồi sau đó lại so sánh $K_b$ với $K_a$. Chúng ta chỉ cần

$$\bigl((\text{so sánh } K_j \text{ với } K_i)\text{ với } 1 \le j < i\bigr)\text{ với } 1 < i \le N.$$

Do đó chúng ta được dẫn đến thuật toán sau đây.

**Thuật toán C** (*Đếm so sánh*). Thuật toán này sắp xếp $R_1, \ldots, R_N$ trên các khóa $K_1, \ldots, K_N$ bằng cách duy trì một bảng phụ $\text{COUNT}[1], \ldots, \text{COUNT}[N]$ để đếm số lượng khóa nhỏ hơn một khóa cho trước. Sau khi kết thúc thuật toán, $\text{COUNT}[j] + 1$ sẽ chỉ định vị trí cuối cùng của bản ghi $R_j$.
- **C1.** [Xóa các `COUNT`.] Đặt $\text{COUNT}[1]$ đến $\text{COUNT}[N]$ bằng không.
- **C2.** [Lặp theo $i$.] Thực hiện bước C3, với $i = N, N - 1, \ldots, 2$; sau đó kết thúc thuật toán.
- **C3.** [Lặp theo $j$.] Thực hiện bước C4, với $j = i - 1, i - 2, \ldots, 1$.
- **C4.** [So sánh $K_i : K_j$.] Nếu $K_i < K_j$, tăng $\text{COUNT}[j]$ thêm $1$; ngược lại, tăng $\text{COUNT}[i]$ thêm $1$. $\blacksquare$

Lưu ý rằng thuật toán này không liên quan đến việc di chuyển các bản ghi. Nó tương tự như sắp xếp bảng địa chỉ, vì bảng `COUNT` chỉ định cách sắp xếp cuối cùng của các bản ghi; nhưng nó hơi khác một chút bởi vì $\text{COUNT}[j]$ cho chúng ta biết phải chuyển $R_j$ đi đâu, thay vì chỉ ra bản ghi nào cần được chuyển vào vị trí của $R_j$. (Như vậy bảng `COUNT` chỉ định *nghịch đảo* của hoán vị $p(1)\ldots p(N)$; xem Mục 5.1.1.)

Bảng 1 minh họa hành vi điển hình của phương pháp đếm so sánh, bằng cách áp dụng nó cho $16$ số đã được tác giả chọn ngẫu nhiên vào ngày 19 tháng 3 năm 1963. Cùng $16$ số này sẽ được sử dụng để minh họa cho hầu hết các phương pháp khác mà chúng ta sẽ thảo luận sau này.

Trong cuộc thảo luận trước thuật toán này, chúng ta đã vô tư giả sử rằng không có hai khóa nào bằng nhau. Đây là một giả thiết tiềm ẩn nguy hiểm, bởi vì nếu các khóa bằng nhau tương ứng với các giá trị `COUNT` bằng nhau thì việc sắp xếp lại các bản ghi ở bước cuối cùng sẽ khá phức tạp. Tuy nhiên, may mắn thay, Thuật toán C cho kết quả đúng bất kể có bao nhiêu khóa bằng nhau xuất hiện; xem bài tập 2.

**Chương trình C** (*Đếm so sánh*). Cài đặt MIX sau đây của Thuật toán C giả sử rằng $R_j$ được lưu tại ô nhớ $\text{INPUT} + j$, và $\text{COUNT}[j]$ tại ô nhớ $\text{COUNT} + j$, với $1 \le j \le N$; $\text{rI1} \equiv i$; $\text{rI2} \equiv j$; $\text{rA} \equiv K_i \equiv R_i$; $\text{rX} \equiv \text{COUNT}[i]$.

| Dòng | LOC | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N` | $1$ | **C1.** *Xóa các `COUNT`.* |
| *02* | | `STZ` | `COUNT,1` | $N$ | $\text{COUNT}[i] \leftarrow 0$. |
| *03* | | `DEC1` | `1` | $N$ | |
| *04* | | `J1P` | `*-2` | $N$ | $N \ge i > 0$. |

<!-- [Vol. 3 | Book Page 77 | PDF Page 88] -->

**Bảng 2**
SẮP XẾP BẰNG CÁCH ĐẾM (THUẬT TOÁN C)

$$\begin{array}{l@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
\hline
\multicolumn{1}{c}{\texttt{KEYS:}} & \texttt{503} & \texttt{087} & \texttt{512} & \texttt{061} & \texttt{908} & \texttt{170} & \texttt{897} & \texttt{275} & \texttt{653} & \texttt{426} & \texttt{154} & \texttt{509} & \texttt{612} & \texttt{677} & \texttt{765} & \texttt{703} \\
\texttt{COUNT}\text{ (khởi tạo):} & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
\texttt{COUNT}\ (i = N)\text{:} & 0 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 12 \\
\texttt{COUNT}\ (i = N - 1)\text{:} & 0 & 0 & 0 & 0 & 2 & 0 & 2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 2)\text{:} & 0 & 0 & 0 & 0 & 3 & 0 & 3 & 0 & 0 & 0 & 0 & 0 & 0 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 3)\text{:} & 0 & 0 & 0 & 0 & 4 & 0 & 4 & 0 & 1 & 0 & 0 & 0 & 9 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 4)\text{:} & 0 & 0 & 1 & 0 & 5 & 0 & 5 & 0 & 2 & 0 & 0 & 7 & 9 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 5)\text{:} & 1 & 0 & 2 & 0 & 6 & 1 & 6 & 1 & 3 & 1 & 2 & 7 & 9 & 11 & 13 & 12 \\
\multicolumn{17}{c}{\dotfill} \\
\texttt{COUNT}\ (i = 2)\text{:} & 6 & 1 & 8 & 0 & 15 & 3 & 14 & 4 & 10 & 5 & 2 & 7 & 9 & 11 & 13 & 12 \\
\hline
\end{array}$$

![Hình 8. Thuật toán C: Đếm so sánh.](../../assets/vol3/fig_05_08_algorithm_c_comparison_counting.png)

| Dòng | LOC | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *05* | | `ENT1` | `N` | $1$ | **C2.** *Lặp theo $i$.* |
| *06* | | `JMP` | `1F` | $1$ | |
| *07* | `2H` | `LDA` | `INPUT,1` | $N - 1$ | |
| *08* | | `LDX` | `COUNT,1` | $N - 1$ | |
| *09* | `3H` | `CMPA` | `INPUT,2` | $A$ | **C4.** *So sánh $K_i : K_j$.* |
| *10* | | `JGE` | `4F` | $A$ | Nhảy nếu $K_i \ge K_j$. |
| *11* | | `LD3` | `COUNT,2` | $B$ | $\text{COUNT}[j]$ |
| *12* | | `INC3` | `1` | $B$ | $+ 1$ |
| *13* | | `ST3` | `COUNT,2` | $B$ | $\to \text{COUNT}[j]$. |
| *14* | | `JMP` | `5F` | $B$ | |
| *15* | `4H` | `INCX` | `1` | $A - B$ | $\text{COUNT}[i] \leftarrow \text{COUNT}[i] + 1$. |
| *16* | `5H` | `DEC2` | `1` | $A$ | **C3.** *Lặp theo $j$.* |
| *17* | | `J2P` | `3B` | $A$ | |
| *18* | | `STX` | `COUNT,1` | $N - 1$ | |
| *19* | | `DEC1` | `1` | $N - 1$ | |
| *20* | `1H` | `ENT2` | `-1,1` | $N$ | $N \ge i > j > 0$. |
| *21* | | `J2P` | `2B` | $N$ | $\blacksquare$ |

Thời gian chạy của chương trình này là $13N + 6A + 5B - 4$ đơn vị, trong đó $N$ là số lượng bản ghi; $A$ là số cách chọn hai phần tử từ một tập hợp gồm $N$ đối tượng, cụ thể là $\binom{N}{2} = (N^2 - N)/2$; và $B$ là số cặp chỉ số mà $j < i$ và $K_j > K_i$. Như vậy, $B$ là số lượng *nghịch thế* của hoán vị $K_1, \ldots, K_N$; đây là đại lượng đã được phân tích sâu rộng trong Mục 5.1.1, nơi chúng ta đã tìm thấy trong các Phương trình 5.1.1–(12) và 5.1.1–(13) rằng, đối với các khóa không bằng nhau theo thứ tự ngẫu nhiên, ta có

$$B = \bigl(\min 0,\ \operatorname{ave}\,(N^2 - N)/4,\ \max\,(N^2 - N)/2,\ \operatorname{dev}\,\sqrt{N(N - 1)(N + 2.5)}/6\bigr).$$

<!-- [Vol. 3 | Book Page 78 | PDF Page 89] -->

Do đó Chương trình C đòi hỏi từ $3N^2 + 10N - 4$ đến $5.5N^2 + 7.5N - 4$ đơn vị thời gian, và thời gian chạy trung bình nằm ngay chính giữa hai thái cực này. Ví dụ, dữ liệu trong Bảng 1 có $N = 16$, $A = 120$, $B = 41$, nên Chương trình C sẽ sắp xếp nó trong $1129u$. Xem bài tập 5 để biết một sửa đổi của Chương trình C có các đặc trưng thời gian hơi khác một chút.

Thừa số $N^2$ chi phối thời gian chạy này cho thấy rằng Thuật toán C không phải là một cách hiệu quả để sắp xếp khi $N$ lớn; việc tăng gấp đôi số lượng bản ghi làm tăng thời gian chạy lên gấp bốn lần. Vì phương pháp này đòi hỏi phải so sánh tất cả các cặp khóa phân biệt $(K_i, K_j)$, nên dường như không có cách nào để loại bỏ sự phụ thuộc vào $N^2$, mặc dù chúng ta sẽ thấy ở phần sau của chương này rằng thời gian chạy trong trường hợp xấu nhất của việc sắp xếp có thể được giảm xuống cỡ $N \log N$ bằng cách sử dụng các kỹ thuật khác. Mối quan tâm chính của chúng ta đối với Thuật toán C là tính đơn giản của nó, chứ không phải tốc độ của nó. Thuật toán C đóng vai trò như một ví dụ về phong cách mà chúng ta sẽ dùng để mô tả các phương pháp phức tạp hơn (và hiệu quả hơn).

Có một cách khác để sắp xếp bằng cách đếm *thực sự* khá quan trọng xét trên quan điểm hiệu quả; nó chủ yếu áp dụng được trong trường hợp có nhiều khóa bằng nhau xuất hiện, và khi tất cả các khóa đều rơi vào khoảng $u \le K_j \le v$, trong đó $(v - u)$ nhỏ. Những giả thiết này có vẻ khá hạn chế, nhưng trên thực tế chúng ta sẽ thấy khá nhiều ứng dụng của ý tưởng đó. Ví dụ, nếu chúng ta áp dụng phương pháp này cho các chữ số đứng đầu của các khóa thay vì áp dụng cho toàn bộ các khóa, tệp sẽ được sắp xếp một phần và việc hoàn tất công việc sẽ tương đối đơn giản.

Để hiểu các nguyên lý liên quan, giả sử rằng tất cả các khóa đều nằm giữa $1$ và $100$. Trong một lượt duyệt qua tệp, chúng ta có thể đếm xem có mặt bao nhiêu số $1$, số $2$, $\ldots$, số $100$; và trong lượt duyệt thứ hai, chúng ta có thể di chuyển các bản ghi vào vị trí thích hợp trong một vùng đầu ra. Thuật toán sau đây trình bày mọi thứ một cách hoàn toàn chi tiết:

**Thuật toán D** (*Đếm phân phối*). Giả sử rằng tất cả các khóa đều là các số nguyên nằm trong khoảng $u \le K_j \le v$ với $1 \le j \le N$, thuật toán này sắp xếp các bản ghi $R_1, \ldots, R_N$ bằng cách sử dụng một bảng phụ $\text{COUNT}[u], \ldots, \text{COUNT}[v]$. Khi kết thúc thuật toán, các bản ghi được chuyển sang một vùng đầu ra $S_1, \ldots, S_N$ theo thứ tự mong muốn.
- **D1.** [Xóa các `COUNT`.] Đặt tất cả $\text{COUNT}[u]$ đến $\text{COUNT}[v]$ bằng không.
- **D2.** [Lặp theo $j$.] Thực hiện bước D3 với $1 \le j \le N$; sau đó chuyển sang bước D4.
- **D3.** [Tăng $\text{COUNT}[K_j]$.] Tăng giá trị của $\text{COUNT}[K_j]$ thêm $1$.
- **D4.** [Tích lũy.] (Tại thời điểm này $\text{COUNT}[i]$ là số lượng khóa bằng $i$.) Đặt $\text{COUNT}[i] \leftarrow \text{COUNT}[i] + \text{COUNT}[i - 1]$, với $i = u + 1, u + 2, \ldots, v$.
- **D5.** [Lặp theo $j$.] (Tại thời điểm này $\text{COUNT}[i]$ là số lượng khóa nhỏ hơn hoặc bằng $i$; nói riêng, $\text{COUNT}[v] = N$.) Thực hiện bước D6 với $j = N, N - 1, \ldots, 1$; sau đó kết thúc thuật toán.
- **D6.** [Xuất $R_j$.] Đặt $i \leftarrow \text{COUNT}[K_j]$, $S_i \leftarrow R_j$, và $\text{COUNT}[K_j] \leftarrow i - 1$. $\blacksquare$

Một ví dụ của thuật toán này được giải chi tiết trong bài tập 6; một chương trình MIX xuất hiện trong bài tập 9. Khi khoảng $v - u$ nhỏ, thủ tục sắp xếp này rất nhanh.

<!-- [Vol. 3 | Book Page 79 | PDF Page 90] -->

![Hình 9. Thuật toán D: Đếm phân phối.](../../assets/vol3/fig_05_09_algorithm_d_distribution_counting.png)

Sắp xếp bằng cách đếm so sánh như trong Thuật toán C lần đầu tiên được đề cập trên ấn phẩm bởi E. H. Friend [*JACM* **3** (1956), 152], mặc dù ông không nhận đó là phát minh của riêng mình. Sắp xếp phân phối như trong Thuật toán D lần đầu tiên được phát triển bởi H. Seward vào năm 1954 để sử dụng cùng với các kỹ thuật sắp xếp theo cơ số mà chúng ta sẽ thảo luận sau (xem Mục 5.2.5); nó cũng đã được công bố dưới tên gọi "Mathsort" bởi W. Feurzeig, *CACM* **3** (1960), 601.

### BÀI TẬP

**1.** $[15]$ Liệu Thuật toán C có còn hoạt động đúng hay không nếu $i$ biến thiên từ $2$ tăng lên đến $N$ ở bước C2, thay vì từ $N$ giảm xuống $2$? Điều gì xảy ra nếu $j$ biến thiên từ $1$ tăng lên đến $i - 1$ ở bước C3?

**2.** $[21]$ Chỉ ra rằng Thuật toán C hoạt động đúng đắn khi có mặt các khóa bằng nhau. Nếu $K_j = K_i$ và $j < i$, thì $R_j$ đứng trước hay đứng sau $R_i$ trong thứ tự cuối cùng?

► **3.** $[21]$ Liệu Thuật toán C có còn hoạt động đúng đắn hay không nếu phép kiểm tra ở bước C4 được đổi từ "$K_i < K_j$" thành "$K_i \le K_j$"?

**4.** $[16]$ Hãy viết một chương trình MIX để "hoàn tất" việc sắp xếp đã được bắt đầu bởi Chương trình C; chương trình của bạn cần chuyển các khóa tới các ô nhớ từ `OUTPUT+1` đến `OUTPUT+N`, theo thứ tự tăng dần. Chương trình của bạn đòi hỏi bao nhiêu thời gian?

**5.** $[22]$ Tập hợp các thay đổi sau đây có cải thiện Chương trình C hay không?

```text
Dòng mới 08a: INCX 0,2
Đổi dòng 10:  JGE 5F
Đổi dòng 14:  DECX 1
Xóa dòng 15.
```

**6.** $[18]$ Hãy mô phỏng Thuật toán D bằng tay, chỉ ra các kết quả trung gian khi $16$ bản ghi `5T`, `0C`, `5U`, `0O`, `9.`, `1N`, `8S`, `2R`, `6A`, `4A`, `1G`, `5L`, `6T`, `6I`, `7O`, `7N` đang được sắp xếp. Ở đây chữ số là khóa, còn thông tin chữ cái chỉ được mang theo cùng với các bản ghi.

**7.** $[13]$ Thuật toán D có phải là một phương pháp sắp xếp ổn định không?

**8.** $[15]$ Liệu Thuật toán D có còn hoạt động đúng đắn hay không nếu $j$ biến thiên từ $1$ tăng lên đến $N$ ở bước D5, thay vì từ $N$ giảm xuống $1$?

**9.** $[23]$ Hãy viết một chương trình MIX cho Thuật toán D, tương tự như Chương trình C và bài tập 4. Thời gian thực thi của chương trình của bạn là bao nhiêu, tính theo một hàm của $N$ và $(v - u)$?

**10.** $[25]$ Hãy thiết kế một thuật toán hiệu quả thay thế $N$ đại lượng $(R_1, \ldots, R_N)$ tương ứng bởi $(R_{p(1)}, \ldots, R_{p(N)})$, khi biết các giá trị của $R_1, \ldots, R_N$ và hoán vị

<!-- [Vol. 3 | Book Page 80 | PDF Page 91] -->

$p(1)\ldots p(N)$ của $\{1, \ldots, N\}$. Hãy cố gắng tránh sử dụng không gian bộ nhớ dư thừa. (Bài toán này nảy sinh nếu chúng ta muốn sắp xếp lại các bản ghi trong bộ nhớ sau một phép sắp xếp bảng địa chỉ, mà không có đủ chỗ để lưu trữ $2N$ bản ghi.)

**11.** $[M27]$ Hãy viết một chương trình MIX cho thuật toán của bài tập 10, và phân tích hiệu quả của nó.

► **12.** $[25]$ Hãy thiết kế một thuật toán hiệu quả thích hợp cho việc sắp xếp lại các bản ghi $R_1, \ldots, R_N$ về thứ tự đã sắp xếp, sau khi một phép sắp xếp danh sách (Hình 7) đã hoàn tất. Hãy cố gắng tránh sử dụng không gian bộ nhớ dư thừa.

► **13.** $[27]$ Thuật toán D đòi hỏi không gian cho $2N$ bản ghi $R_1, \ldots, R_N$ và $S_1, \ldots, S_N$. Hãy chỉ ra rằng có thể xoay xở chỉ với $N$ bản ghi $R_1, \ldots, R_N$, nếu thay một thủ tục gỡ xáo trộn (unshuffling) mới vào chỗ của các bước D5 và D6. (Như vậy bài toán là thiết kế một thuật toán sắp xếp lại $R_1, \ldots, R_N$ tại chỗ, dựa trên các giá trị của $\text{COUNT}[u], \ldots, \text{COUNT}[v]$ sau bước D4, mà không sử dụng thêm không gian bộ nhớ; về bản chất đây là một sự tổng quát hóa của bài toán được xem xét trong bài tập 10.)
