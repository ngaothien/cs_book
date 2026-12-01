<!-- [Vol. 1 | Book Page 408 | PDF Page 424] -->

### 2.3.5. Danh sách tổng quát (List) và Thu gom rác

Gần đầu Mục 2.3, chúng ta đã định nghĩa một cách không hình thức một Danh sách tổng quát (List — viết hoa chữ cái đầu để phân biệt với danh sách tuyến tính thông thường) là "một dãy hữu hạn gồm không hoặc nhiều nguyên tử (atom) hoặc các Danh sách (List)."

Mọi rừng cây đều là một Danh sách; chẳng hạn,

![Ví dụ về rừng cây (1)](../../assets/vol1/fig_02_3_5_eq01_forest.png)

có thể được xem như Danh sách

$$\bigl(a\colon(b, c, d),\, e\colon(f, g\colon(h))\bigr), \tag{2}$$

và sơ đồ Danh sách tương ứng sẽ là

![Sơ đồ Danh sách (3)](../../assets/vol1/fig_02_3_5_eq03_list_diagram.png)

Tại điểm này, độc giả nên xem lại phần giới thiệu về Danh sách đã trình bày trước đó, đặc biệt là các công thức $(3)$, $(4)$, $(5)$, $(6)$, $(7)$ ở những trang mở đầu của Mục 2.3. Hãy nhớ lại rằng, trong $(2)$ ở trên, ký hiệu "$a\colon(b, c, d)$" có nghĩa là $(b, c, d)$ là một Danh sách gồm ba nguyên tử, được gán nhãn với thuộc tính "$a$". Quy ước này tương thích

<!-- [Vol. 1 | Book Page 409 | PDF Page 425] -->

với chủ trương chung của chúng ta rằng mỗi nút của một cây có thể chứa thông tin bên cạnh các kết nối cấu trúc của nó. Tuy nhiên, như đã thảo luận đối với cây trong Mục 2.3.3, hoàn toàn có thể và đôi khi rất đáng mong muốn khi bắt buộc mọi Danh sách đều không có nhãn, sao cho toàn bộ thông tin đều nằm ở các nguyên tử.

Mặc dù bất kỳ rừng cây nào cũng có thể được xem là một Danh sách, điều ngược lại không đúng. Danh sách sau đây có lẽ điển hình hơn so với $(2)$ và $(3)$ vì nó cho thấy các ràng buộc của cấu trúc cây có thể bị phá vỡ như thế nào:

$$L = \bigl(a\colon N,\, b,\, c\colon(d\colon N),\, e\colon L\bigr), \qquad N = \bigl(f\colon(),\, g\colon(h\colon L,\, j\colon N)\bigr) \tag{4}$$

và có thể được biểu diễn bằng sơ đồ như sau:

![Sơ đồ Danh sách đệ quy (5)](../../assets/vol1/fig_02_3_5_eq05_recursive_list.png)

[Hãy so sánh với ví dụ trong 2.3–(7). Hình thức của các sơ đồ này không cần phải được xem xét quá cứng nhắc.]

Như chúng ta có thể dự đoán, có rất nhiều cách để biểu diễn các cấu trúc Danh sách bên trong bộ nhớ máy tính. Các phương pháp này thường là những biến thể dựa trên cùng một chủ đề cơ bản mà chúng ta đã dùng cây nhị phân để biểu diễn các rừng cây tổng quát: Một trường, chẳng hạn `RLINK`, được dùng để trỏ tới phần tử kế tiếp của một Danh sách, và một trường khác là `DLINK` có thể được dùng để trỏ tới phần tử đầu tiên của một Danh sách con (sub-List). Bằng cách mở rộng tự nhiên từ cách biểu diễn trong bộ nhớ đã mô tả ở Mục 2.3.2, chúng ta sẽ biểu diễn Danh sách $(5)$ như sau:

![Biểu diễn trong bộ nhớ của Danh sách (5) — (6)](../../assets/vol1/fig_02_3_5_eq06_memory_rep.png)

Thật không may, ý tưởng đơn giản này lại *chưa* hoàn toàn thỏa đáng cho các ứng dụng xử lý Danh sách phổ biến nhất. Chẳng hạn, giả sử chúng ta có Danh sách $L = \bigl(A, a, (A, A)\bigr)$, chứa ba tham chiếu tới một Danh sách khác là $A = (b, c, d)$. Một trong những thao tác xử lý Danh sách điển hình là loại bỏ phần tử ngoài cùng bên trái của $A$, để $A$ trở thành $(c, d)$; nhưng điều này đòi hỏi tới *ba* thay đổi đối với biểu diễn của $L$, nếu chúng ta sử dụng kỹ thuật trong $(6)$, bởi lẽ mỗi con trỏ trỏ tới $A$ đều trỏ

<!-- [Vol. 1 | Book Page 410 | PDF Page 426] -->

tới phần tử $b$ đang bị xóa bỏ. Chỉ cần suy ngẫm một chút, độc giả sẽ thấy ngay rằng việc phải thay đổi các con trỏ trong mọi tham chiếu tới $A$ chỉ vì phần tử đầu tiên của $A$ bị xóa là điều cực kỳ bất lợi. (Trong ví dụ này, chúng ta có thể thử dùng mẹo, giả sử không có con trỏ nào trỏ tới phần tử $c$, bằng cách sao chép toàn bộ phần tử $c$ vào vị trí trước đó do $b$ chiếm giữ rồi xóa phần tử $c$ cũ đi. Nhưng mẹo này sẽ thất bại khi $A$ mất đi phần tử cuối cùng và trở thành rỗng.)

Vì lý do này, lược đồ biểu diễn $(6)$ thường được thay thế bằng một lược đồ khác tương tự, nhưng sử dụng một *đầu Danh sách* (List head) để bắt đầu mỗi Danh sách, giống như đã giới thiệu trong Mục 2.2.4. Mỗi Danh sách chứa thêm một nút bổ sung gọi là đầu Danh sách của nó, sao cho cấu hình $(6)$, chẳng hạn, sẽ được biểu diễn như sau:

![Biểu diễn trong bộ nhớ của Danh sách (5) với các đầu Danh sách — (7)](../../assets/vol1/fig_02_3_5_eq07_list_head_rep.png)

Việc đưa thêm các nút tiêu đề (header node) như vậy trên thực tế không thực sự gây lãng phí không gian bộ nhớ, bởi vì rất nhiều công dụng cho các trường tưởng chừng không dùng đến — những vùng được tô bóng trong sơ đồ $(7)$ — thường sẽ tự nảy sinh. Chẳng hạn, có chỗ cho một bộ đếm tham chiếu (reference count), hoặc một con trỏ trỏ tới đầu bên phải của Danh sách, hoặc một tên chữ cái, hay một trường "nháp" hỗ trợ cho các thuật toán duyệt, v.v.

Trong sơ đồ ban đầu $(6)$ của chúng ta, nút chứa $b$ là một nguyên tử trong khi nút chứa $f$ xác định một Danh sách rỗng. Hai thứ này giống hệt nhau về mặt cấu trúc, nên độc giả hoàn toàn có lý khi đặt câu hỏi tại sao chúng ta lại bận tâm nói về các "nguyên tử" làm gì; mà không làm mất tính tổng quát, chúng ta lẽ ra có thể định nghĩa Danh sách đơn thuần là "một dãy hữu hạn gồm không hoặc nhiều Danh sách," cùng với quy ước thông thường của chúng ta rằng mỗi nút của một Danh sách có thể chứa dữ liệu bên cạnh thông tin cấu trúc của nó. Quan điểm này chắc chắn là có cơ sở và nó làm cho khái niệm "nguyên tử" có vẻ rất nhân tạo. Tuy nhiên, có một lý do chính đáng để tách riêng các nguyên tử như chúng ta đã làm, khi xét đến việc sử dụng hiệu quả bộ nhớ máy tính, bởi vì các nguyên tử không chịu cùng một kiểu thao tác đa năng như người ta mong muốn đối với các Danh sách. Biểu diễn bộ nhớ $(6)$ cho thấy rõ ràng có nhiều chỗ trống cho thông tin trong một nút nguyên tử $b$ hơn là trong một nút Danh sách $f$; và khi các nút đầu Danh sách cũng có mặt như trong $(7)$, thì có một sự khác biệt rất lớn về yêu cầu lưu trữ giữa hai nút $b$ và $f$. Do đó, khái niệm nguyên tử được đưa vào chủ yếu nhằm hỗ trợ việc sử dụng hiệu quả bộ nhớ máy tính. Các Danh sách điển hình

<!-- [Vol. 1 | Book Page 411 | PDF Page 427] -->

chứa nhiều nguyên tử hơn rất nhiều so với những gì ví dụ của chúng ta thể hiện; ví dụ từ $(4)$–$(7)$ nhằm mục đích chỉ ra những sự phức tạp có thể xảy ra, chứ không phải những sự đơn giản thường gặp.

Về bản chất, một Danh sách chẳng qua chỉ là một danh sách tuyến tính mà các phần tử của nó có thể chứa các con trỏ trỏ tới các Danh sách khác. Các thao tác phổ biến mà chúng ta muốn thực hiện trên các Danh sách là những thao tác thông thường mong muốn đối với danh sách tuyến tính (khởi tạo, hủy bỏ, chèn, xóa, tách, nối), cộng thêm các thao tác khác chủ yếu được quan tâm đối với các cấu trúc cây (sao chép, duyệt, nhập và xuất thông tin lồng nhau). Cho những mục đích này, bất kỳ kỹ thuật nào trong ba kỹ thuật cơ bản để biểu diễn danh sách tuyến tính liên kết trong bộ nhớ — cụ thể là liên kết thẳng (straight), liên kết vòng (circular), hoặc liên kết kép (double linkage) — đều có thể được sử dụng, với các mức độ hiệu quả khác nhau tùy thuộc vào các thuật toán được áp dụng. Đối với ba kiểu biểu diễn này, sơ đồ $(7)$ có thể xuất hiện trong bộ nhớ như sau:

$$\begin{array}{c|ccc|ccc|cccc}
\textit{Ô} & \multicolumn{3}{c|}{\textit{Liên kết thẳng}} & \multicolumn{3}{c|}{\textit{Liên kết vòng}} & \multicolumn{4}{c}{\textit{Liên kết kép}} \\
\textit{nhớ} & \texttt{INFO} & \texttt{DLINK} & \texttt{RLINK} & \texttt{INFO} & \texttt{DLINK} & \texttt{RLINK} & \texttt{INFO} & \texttt{DLINK} & \texttt{LLINK} & \texttt{RLINK} \\[3pt]
010\colon & \text{---} & \text{head} & 020 & \text{---} & \text{head} & 020 & \text{---} & \text{head} & 050 & 020 \\
020\colon & a & 060 & 030 & a & 060 & 030 & a & 060 & 010 & 030 \\
030\colon & b & \text{atom} & 040 & b & \text{atom} & 040 & b & \text{atom} & 020 & 040 \\
040\colon & c & 090 & 050 & c & 090 & 050 & c & 090 & 030 & 050 \\
050\colon & e & 010 & \Lambda & e & 010 & 010 & e & 010 & 040 & 010 \\
060\colon & \text{---} & \text{head} & 070 & \text{---} & \text{head} & 070 & \text{---} & \text{head} & 080 & 070 \\
070\colon & f & 110 & 080 & f & 110 & 080 & f & 110 & 060 & 080 \\
080\colon & g & 120 & \Lambda & g & 120 & 060 & g & 120 & 070 & 060 \\
090\colon & \text{---} & \text{head} & 100 & \text{---} & \text{head} & 100 & \text{---} & \text{head} & 100 & 100 \\
100\colon & d & 060 & \Lambda & d & 060 & 090 & d & 060 & 090 & 090 \\
110\colon & \text{---} & \text{head} & \Lambda & \text{---} & \text{head} & 110 & \text{---} & \text{head} & 110 & 110 \\
120\colon & \text{---} & \text{head} & 130 & \text{---} & \text{head} & 130 & \text{---} & \text{head} & 140 & 130 \\
130\colon & h & 010 & 140 & h & 010 & 140 & h & 010 & 120 & 140 \\
140\colon & j & 060 & \Lambda & j & 060 & 120 & j & 060 & 130 & 120
\end{array} \tag{8}$$

Ở đây "`LLINK`" được dùng cho con trỏ trỏ sang trái trong biểu diễn liên kết kép. Hai trường `INFO` và `DLINK` là giống hệt nhau trong cả ba dạng.

Không cần thiết phải lặp lại ở đây các thuật toán thao tác trên Danh sách theo bất kỳ dạng nào trong ba dạng này, vì chúng ta đã thảo luận các ý tưởng đó nhiều lần rồi. Tuy nhiên, cần lưu ý những điểm quan trọng sau đây về Danh sách, giúp phân biệt chúng với các trường hợp đặc biệt đơn giản hơn đã xét trước đó:

1) Ngầm định trong cách biểu diễn bộ nhớ ở trên là các nút nguyên tử có thể phân biệt được với các nút phi nguyên tử; hơn nữa, khi sử dụng các Danh sách liên kết vòng hoặc liên kết kép, người ta mong muốn phân biệt được các nút tiêu đề (header node) với các loại nút khác, nhằm hỗ trợ việc duyệt các Danh sách. Vì vậy, mỗi nút thường chứa một trường `TYPE` cho biết nút đó biểu diễn loại thông tin nào. Trường `TYPE` này cũng thường được dùng để phân biệt giữa các kiểu nguyên tử khác nhau (chẳng hạn, giữa các đại lượng chữ cái, số nguyên, hoặc số thực dấu phẩy động, để sử dụng khi thao tác hoặc hiển thị dữ liệu).

2) Định dạng của các nút dùng cho việc thao tác Danh sách tổng quát trên máy tính `MIX` có thể được thiết kế theo một trong hai cách sau đây.

<!-- [Vol. 1 | Book Page 412 | PDF Page 428] -->

a) Định dạng một từ máy khả dĩ, giả sử rằng mọi thông tin `INFO` đều xuất hiện trong các nguyên tử:

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{S} & \texttt{T} & \;\texttt{REF}\; & \texttt{RLINK} \\
\hline
\end{array} \tag{9}$$

- `S` (dấu): Bit đánh dấu (mark bit) được sử dụng trong quá trình thu gom rác (xem bên dưới).
- `T` (loại): $\texttt{T} = 0$ đối với đầu Danh sách; $\texttt{T} = 1$ đối với phần tử là Danh sách con; $\texttt{T} > 1$ đối với các nguyên tử.
- `REF`: Khi $\texttt{T} = 0$, `REF` là một bộ đếm tham chiếu (xem bên dưới); khi $\texttt{T} = 1$, `REF` trỏ tới đầu Danh sách của Danh sách con đang xét; khi $\texttt{T} > 1$, `REF` trỏ tới một nút chứa một bit đánh dấu và năm byte thông tin nguyên tử.
- `RLINK`: Con trỏ dùng cho liên kết thẳng hoặc liên kết vòng như trong $(8)$.

b) Định dạng hai từ máy khả dĩ:

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{S} & \texttt{T} & \texttt{LLINK} & \texttt{RLINK} \\
\hline
\multicolumn{4}{|c|}{\texttt{INFO}} \\
\hline
\end{array} \tag{10}$$

- `S`, `T`: Như trong $(9)$.
- `LLINK`, `RLINK`: Các con trỏ thông thường dùng cho liên kết kép như trong $(8)$.
- `INFO`: Một từ máy đầy đủ chứa thông tin gắn liền với nút này; đối với một nút tiêu đề, trường này có thể bao gồm một bộ đếm tham chiếu, một con trỏ chạy bên trong Danh sách để tạo thuận lợi cho việc duyệt tuyến tính, một tên chữ cái, v.v. Khi $\texttt{T} = 1$, thông tin này bao gồm `DLINK`.

3) Rõ ràng Danh sách là những cấu trúc rất tổng quát; quả thực, có thể nói một cách công bằng rằng bất kỳ cấu trúc nào cũng đều có thể được biểu diễn dưới dạng một Danh sách khi có các quy ước thích hợp. Do tính vạn năng này của Danh sách, một số lượng lớn các hệ thống lập trình đã được thiết kế nhằm tạo thuận lợi cho việc thao tác trên Danh sách, và thường có sẵn vài hệ thống như vậy tại bất kỳ cơ sở máy tính nào. Các hệ thống đó dựa trên một định dạng đa năng cho các nút chẳng hạn như $(9)$ hoặc $(10)$ ở trên, được thiết kế để mang lại sự linh hoạt trong các phép toán trên Danh sách. Thực ra, rõ ràng định dạng đa năng này thường không phải là định dạng tốt nhất phù hợp với một ứng dụng *cụ thể*, và thời gian xử lý khi dùng các chương trình con đa năng chậm hơn đáng kể so với mức mà một người có thể đạt được bằng cách tự thiết kế riêng hệ thống cho một bài toán cụ thể. Chẳng hạn, dễ thấy rằng hầu như tất cả các ứng dụng mà chúng ta đã giải quyết từ đầu chương đến giờ sẽ trở nên cồng kềnh nếu dùng biểu diễn Danh sách tổng quát như trong $(9)$ hoặc $(10)$ thay vì định dạng nút đã được đưa ra trong từng trường hợp. Một chương trình con thao tác Danh sách thường phải kiểm tra trường `T` khi nó xử lý các nút, và điều đó là không cần thiết trong bất kỳ chương trình nào của chúng ta từ trước đến nay. Sự sụt giảm hiệu năng này trong nhiều trường hợp được bù đắp lại bằng sự dễ dàng tương đối khi lập trình và việc giảm thiểu thời gian gỡ lỗi khi sử dụng một hệ thống đa năng.

4) Ngoài ra còn có một sự khác biệt cực kỳ quan trọng giữa các thuật toán xử lý Danh sách và các thuật toán đã cho trước đó trong chương này. Vì một

<!-- [Vol. 1 | Book Page 413 | PDF Page 429] -->

Danh sách đơn lẻ có thể nằm trong nhiều Danh sách khác, nên hoàn toàn không rõ chính xác khi nào một Danh sách nên được hoàn trả về kho lưu trữ khả dụng. Các thuật toán của chúng ta từ trước đến nay luôn viết "$\texttt{AVAIL} \Leftarrow \texttt{X}$", bất cứ khi nào $\texttt{NODE(X)}$ không còn cần thiết nữa. Nhưng vì các Danh sách tổng quát có thể phát triển và biến mất theo một cách hoàn toàn không thể đoán trước, nên thường rất khó để biết chính xác khi nào một nút cụ thể trở nên dư thừa. Do đó, bài toán duy trì danh sách vùng nhớ khả dụng đối với Danh sách khó hơn đáng kể so với các trường hợp đơn giản đã xét trước đây. Chúng ta sẽ dành phần còn lại của mục này để thảo luận về bài toán thu hồi vùng nhớ (storage reclamation).

Hãy tưởng tượng rằng chúng ta đang thiết kế một hệ thống xử lý Danh sách đa năng sẽ được sử dụng bởi hàng trăm lập trình viên khác. Hai phương pháp chính đã được đề xuất để duy trì danh sách vùng nhớ khả dụng: sử dụng *bộ đếm tham chiếu* (reference counters), và *thu gom rác* (garbage collection). Kỹ thuật bộ đếm tham chiếu sử dụng một trường mới trong mỗi nút, chứa số lượng mũi tên trỏ tới nút này. Bộ đếm như vậy khá dễ duy trì khi chương trình chạy, và bất cứ khi nào nó giảm xuống bằng không, nút đang xét sẽ trở thành khả dụng. Mặt khác, kỹ thuật thu gom rác đòi hỏi một trường mới gồm một bit trong mỗi nút gọi là *bit đánh dấu* (mark bit). Ý tưởng trong trường hợp này là viết hầu hết các thuật toán sao cho chúng không hoàn trả bất kỳ nút nào về vùng nhớ tự do, và cứ để chương trình chạy thoải mái cho đến khi toàn bộ vùng nhớ khả dụng đã cạn kiệt; khi đó một thuật toán "tái chế" sẽ sử dụng các bit đánh dấu để nhận diện tất cả các nút hiện không thể truy cập được và hoàn trả chúng về vùng nhớ khả dụng, sau đó chương trình có thể tiếp tục chạy.

Không có phương pháp nào trong hai phương pháp này là hoàn toàn thỏa đáng. Nhược điểm chính của phương pháp bộ đếm tham chiếu là nó không phải lúc nào cũng giải phóng tất cả các nút hiện đang khả dụng. Nó hoạt động tốt đối với các Danh sách gối nhau (các Danh sách có chứa các Danh sách con chung); nhưng các Danh sách đệ quy, giống như hai ví dụ $L$ và $N$ của chúng ta trong $(4)$, sẽ *không bao giờ* được hoàn trả về bộ nhớ bởi kỹ thuật bộ đếm tham chiếu. Số đếm của chúng sẽ khác không (vì chúng tự tham chiếu tới chính mình) ngay cả khi không còn Danh sách nào khác có thể truy cập được từ chương trình đang chạy trỏ tới chúng. Hơn nữa, phương pháp bộ đếm tham chiếu tiêu tốn một phần không gian đáng kể trong mỗi nút (mặc dù phần không gian này đôi khi đằng nào cũng có sẵn do kích thước từ máy tính).

Khó khăn của kỹ thuật thu gom rác, bên cạnh việc mất đi một bit đầy phiền toái trong mỗi nút, là nó chạy rất chậm khi gần như toàn bộ không gian bộ nhớ đang được sử dụng; và trong những trường hợp như vậy, số lượng ô nhớ tự do tìm được bởi quá trình thu hồi không bõ công sức bỏ ra. Các chương trình vượt quá dung lượng bộ nhớ (và rất nhiều chương trình chưa gỡ hết lỗi thường như vậy!) thường lãng phí rất nhiều thời gian để gọi bộ thu gom rác nhiều lần gần như vô ích ngay trước khi bộ nhớ cuối cùng bị cạn kiệt hoàn toàn. Một giải pháp một phần cho vấn đề này là để lập trình viên chỉ định một số $k$, có nghĩa là quá trình xử lý không nên tiếp tục sau khi một đợt chạy thu gom rác chỉ tìm thấy từ $k$ nút tự do trở xuống.

Một vấn đề khác là sự khó khăn đôi khi gặp phải trong việc xác định chính xác những Danh sách nào không phải là rác tại một giai đoạn nhất định. Nếu lập trình viên sử dụng bất kỳ kỹ thuật phi chuẩn nào hoặc lưu giữ các giá trị con trỏ ở những nơi khác thường, khả năng cao là bộ thu gom rác sẽ hoạt động sai lệch. Một số bí ẩn lớn nhất trong lịch sử gỡ lỗi chương trình đã bắt nguồn từ thực tế là quá trình thu gom rác

<!-- [Vol. 1 | Book Page 414 | PDF Page 430] -->

đột ngột diễn ra vào một thời điểm bất ngờ trong lúc chạy những chương trình vốn đã hoạt động tốt nhiều lần trước đó. Thu gom rác cũng đòi hỏi các lập trình viên phải luôn giữ thông tin hợp lệ trong tất cả các trường con trỏ mọi lúc, mặc dù chúng ta thường thấy tiện lợi khi cứ để thông tin vô nghĩa trong các trường mà chương trình không dùng đến — chẳng hạn, liên kết trong nút cuối của một hàng đợi; xem bài tập 2.2.3–6.

Mặc dù thu gom rác đòi hỏi một bit đánh dấu cho mỗi nút, chúng ta có thể giữ một bảng riêng chứa tất cả các bit đánh dấu được đóng gói cùng nhau trong một vùng nhớ khác, với một sự tương ứng thích hợp giữa vị trí của một nút và bit đánh dấu của nó. Trên một số máy tính, ý tưởng này có thể dẫn đến một phương pháp xử lý thu gom rác hấp dẫn hơn so với việc phải hy sinh một bit trong mỗi nút.

J. Weizenbaum đã đề xuất một cải biên thú vị cho kỹ thuật bộ đếm tham chiếu. Sử dụng các cấu trúc Danh sách liên kết kép, ông chỉ đặt bộ đếm tham chiếu trong nút tiêu đề của mỗi Danh sách. Như vậy, khi các biến con trỏ duyệt qua một Danh sách, chúng không được tính vào bộ đếm tham chiếu của từng nút riêng lẻ. Nếu chúng ta biết các quy tắc duy trì bộ đếm tham chiếu cho toàn bộ các Danh sách, chúng ta sẽ biết (về mặt lý thuyết) cách tránh tham chiếu tới bất kỳ Danh sách nào có bộ đếm tham chiếu bằng không. Chúng ta cũng có toàn quyền tự do ghi đè tường minh các bộ đếm tham chiếu và hoàn trả các Danh sách cụ thể về vùng nhớ khả dụng. Những ý tưởng này đòi hỏi sự xử lý cẩn thận; chúng tỏ ra hơi nguy hiểm trong tay những lập trình viên thiếu kinh nghiệm, và chúng có xu hướng làm cho việc gỡ lỗi chương trình trở nên khó khăn hơn do hậu quả của việc tham chiếu tới các nút đã bị xóa. Phần hay nhất trong cách tiếp cận của Weizenbaum là cách ông xử lý các Danh sách có bộ đếm tham chiếu vừa giảm xuống bằng không: Một Danh sách như vậy được nối vào *cuối* danh sách khả dụng hiện tại — điều này rất dễ thực hiện với các Danh sách liên kết kép — và nó chỉ được xem xét làm vùng nhớ khả dụng sau khi tất cả các ô nhớ khả dụng trước đó đã được dùng hết. Cuối cùng, khi từng nút riêng lẻ của Danh sách này thực sự trở nên khả dụng, bộ đếm tham chiếu của các Danh sách mà *chúng* tham chiếu tới mới bị giảm đi một. Tác động trì hoãn trong việc xóa các Danh sách này khá hiệu quả xét về mặt thời gian chạy; nhưng nó lại có xu hướng làm cho các chương trình sai chạy đúng được một lúc! Để biết thêm chi tiết, xem *CACM* **6** (1963), 524–544.

Các thuật toán thu gom rác khá thú vị vì nhiều lý do. Trước hết, các thuật toán như vậy rất hữu ích trong những tình huống khác khi chúng ta muốn đánh dấu tất cả các nút được tham chiếu trực tiếp hoặc gián tiếp bởi một nút cho trước. (Chẳng hạn, chúng ta có thể muốn tìm tất cả các chương trình con được gọi trực tiếp hoặc gián tiếp bởi một chương trình con nào đó, như trong bài tập 2.2.3–26.)

Quá trình thu gom rác thường diễn ra theo hai pha. Chúng ta giả sử rằng các bit đánh dấu của mọi nút ban đầu đều bằng không (hoặc chúng ta đặt tất cả chúng về không). Bây giờ pha thứ nhất sẽ đánh dấu tất cả các nút không phải là rác, xuất phát từ những nút có thể truy cập trực tiếp từ chương trình chính. Pha thứ hai thực hiện một lượt quét tuần tự qua toàn bộ vùng kho nhớ, đưa tất cả các nút không được đánh dấu vào danh sách vùng nhớ tự do. Pha đánh dấu là phần thú vị nhất, nên chúng ta sẽ tập trung sự chú ý vào nó. Tuy nhiên, một số biến thể ở pha thứ hai có thể làm cho pha này trở nên không tầm thường; xem bài tập 9.

Khi một thuật toán thu gom rác đang chạy, chỉ có một lượng bộ nhớ rất hạn chế khả dụng để điều khiển thủ tục đánh dấu. Bài toán hấp dẫn này

<!-- [Vol. 1 | Book Page 415 | PDF Page 431] -->

sẽ trở nên rõ ràng trong phần thảo luận dưới đây; đó là một khó khăn mà hầu hết mọi người không nhận thức hết khi mới nghe về ý tưởng thu gom rác, và trong suốt nhiều năm đã không có lời giải tốt nào cho nó.

Thuật toán đánh dấu sau đây có lẽ là hiển nhiên nhất.

**Thuật toán A** (*Đánh dấu*). Giả sử toàn bộ bộ nhớ dùng để lưu trữ Danh sách là $\texttt{NODE(1)}, \texttt{NODE(2)}, \dots, \texttt{NODE(M)}$, và giả sử các từ máy này hoặc là các nguyên tử hoặc chứa hai trường liên kết `ALINK` và `BLINK`. Giả sử rằng mọi nút ban đầu đều *chưa được đánh dấu*. Mục đích của thuật toán này là *đánh dấu* tất cả các nút có thể đi tới được bằng một chuỗi các con trỏ `ALINK` và/hoặc `BLINK` trong các nút phi nguyên tử, xuất phát từ một tập hợp các nút "có thể truy cập trực tiếp", tức là các nút được trỏ tới bởi những ô nhớ cố định nào đó trong chương trình chính; các con trỏ cố định này được dùng làm nguồn cho mọi truy cập bộ nhớ.

- **A1.** [Khởi tạo.] Đánh dấu tất cả các nút có thể truy cập trực tiếp. Đặt $\texttt{K} \leftarrow 1$.
- **A2.** [$\texttt{NODE(K)}$ có dẫn tới nút khác không?] Đặt $\texttt{K1} \leftarrow \texttt{K} + 1$. Nếu $\texttt{NODE(K)}$ là một nguyên tử hoặc chưa được đánh dấu, chuyển sang bước A3. Ngược lại, nếu $\texttt{NODE(ALINK(K))}$ chưa được đánh dấu: Đánh dấu nó và, nếu nó không phải là nguyên tử, đặt $\texttt{K1} \leftarrow \min(\texttt{K1}, \texttt{ALINK(K)})$. Tương tự, nếu $\texttt{NODE(BLINK(K))}$ chưa được đánh dấu: Đánh dấu nó và, nếu nó không phải là nguyên tử, đặt $\texttt{K1} \leftarrow \min(\texttt{K1}, \texttt{BLINK(K)})$.
- **A3.** [Xong chưa?] Đặt $\texttt{K} \leftarrow \texttt{K1}$. Nếu $\texttt{K} \le \texttt{M}$, quay lại bước A2; ngược lại thuật toán kết thúc. $\blacksquare$

*Xuyên suốt thuật toán này và các thuật toán tiếp theo trong mục này, để thuận tiện chúng ta sẽ giả sử rằng nút không tồn tại "$\texttt{NODE}(\Lambda)$" đã được đánh dấu.* (Chẳng hạn, $\texttt{ALINK(K)}$ hoặc $\texttt{BLINK(K)}$ có thể bằng $\Lambda$ trong bước A2.)

Một biến thể của Thuật toán A đặt $\texttt{K1} \leftarrow \texttt{M} + 1$ trong bước A1, loại bỏ phép toán "$\texttt{K1} \leftarrow \texttt{K} + 1$" khỏi bước A2, và thay vào đó đổi bước A3 thành

- **A3$'$.** [Xong chưa?] Đặt $\texttt{K} \leftarrow \texttt{K} + 1$. Nếu $\texttt{K} \le \texttt{M}$, quay lại bước A2. Ngược lại nếu $\texttt{K1} \le \texttt{M}$, đặt $\texttt{K} \leftarrow \texttt{K1}$ và $\texttt{K1} \leftarrow \texttt{M} + 1$ rồi quay lại bước A2. Ngược lại thuật toán kết thúc.

Rất khó để đưa ra một phân tích chính xác cho Thuật toán A, hoặc để xác định xem nó tốt hơn hay kém hơn so với biến thể vừa mô tả, bởi vì không có cách có ý nghĩa nào để mô tả phân phối xác suất của dữ liệu đầu vào. Chúng ta có thể nói rằng nó tiêu tốn thời gian tỷ lệ với $n\texttt{M}$ trong trường hợp xấu nhất, trong đó $n$ là số lượng ô nhớ mà nó đánh dấu; và nhìn chung, chúng ta có thể chắc chắn rằng nó rất chậm khi $n$ lớn. Thuật toán A quá chậm để có thể làm cho thu gom rác trở thành một kỹ thuật khả dụng.

Một thuật toán đánh dấu khá hiển nhiên khác là đi theo tất cả các đường dẫn và ghi nhận các điểm rẽ nhánh vào một ngăn xếp trong quá trình di chuyển:

**Thuật toán B** (*Đánh dấu*). Thuật toán này đạt được cùng kết quả như Thuật toán A, bằng cách sử dụng $\texttt{STACK[1]}, \texttt{STACK[2]}, \dots$ làm bộ nhớ phụ để theo dõi tất cả các đường dẫn chưa được đi hết hoàn toàn.

- **B1.** [Khởi tạo.] Gọi `T` là số lượng các nút có thể truy cập trực tiếp; đánh dấu chúng và đặt các con trỏ trỏ tới chúng vào $\texttt{STACK[1]}, \dots, \texttt{STACK[T]}$.

<!-- [Vol. 1 | Book Page 416 | PDF Page 432] -->

- **B2.** [Ngăn xếp rỗng?] Nếu $\texttt{T} = 0$, thuật toán kết thúc.
- **B3.** [Lấy phần tử trên đỉnh ra.] Đặt $\texttt{K} \leftarrow \texttt{STACK[T]}$, $\texttt{T} \leftarrow \texttt{T} - 1$.
- **B4.** [Kiểm tra các liên kết.] Nếu $\texttt{NODE(K)}$ là một nguyên tử, quay lại bước B2. Ngược lại, nếu $\texttt{NODE(ALINK(K))}$ chưa được đánh dấu, đánh dấu nó và đặt $\texttt{T} \leftarrow \texttt{T} + 1$, $\texttt{STACK[T]} \leftarrow \texttt{ALINK(K)}$; nếu $\texttt{NODE(BLINK(K))}$ chưa được đánh dấu, đánh dấu nó và đặt $\texttt{T} \leftarrow \texttt{T} + 1$, $\texttt{STACK[T]} \leftarrow \texttt{BLINK(K)}$. Quay lại B2. $\blacksquare$

Thuật toán B rõ ràng có thời gian thực thi về cơ bản tỷ lệ với số lượng ô nhớ mà nó đánh dấu, và đây là mức tốt nhất mà chúng ta có thể kỳ vọng; nhưng nó không thực sự dùng được cho việc thu gom rác bởi vì không có chỗ để lưu giữ ngăn xếp! Không có gì là vô lý khi giả định rằng ngăn xếp trong Thuật toán B có thể phình lên tới, chẳng hạn, năm phần trăm kích thước bộ nhớ; thế nhưng khi bộ thu gom rác được gọi, và toàn bộ không gian khả dụng đã bị dùng hết, thì chỉ còn một số lượng cố định (khá nhỏ) các ô nhớ để dùng cho một ngăn xếp như vậy. Hầu hết các thủ tục thu gom rác thời kỳ đầu về cơ bản đều dựa trên thuật toán này. Nếu vùng không gian ngăn xếp đặc biệt bị dùng hết, toàn bộ chương trình buộc phải chấm dứt.

Một phương án thay thế tốt hơn đôi chút là khả thi, sử dụng kích thước ngăn xếp cố định, bằng cách kết hợp Thuật toán A và Thuật toán B:

**Thuật toán C** (*Đánh dấu*). Thuật toán này đạt được cùng kết quả như các Thuật toán A và B, bằng cách sử dụng một bảng phụ gồm `H` ô nhớ, $\texttt{STACK[0]}, \texttt{STACK[1]}, \dots, \texttt{STACK[H}-1\texttt{]}$.

Trong thuật toán này, hành động "chèn `X` vào ngăn xếp" có nghĩa như sau: "Đặt $\texttt{T} \leftarrow (\texttt{T} + 1) \bmod \texttt{H}$, và $\texttt{STACK[T]} \leftarrow \texttt{X}$. Nếu $\texttt{T} = \texttt{B}$, đặt $\texttt{B} \leftarrow (\texttt{B} + 1) \bmod \texttt{H}$ và $\texttt{K1} \leftarrow \min(\texttt{K1}, \texttt{STACK[B]})$." (Lưu ý rằng `T` trỏ tới đỉnh hiện tại của ngăn xếp, và `B` trỏ tới vị trí ngay dưới đáy hiện tại; `STACK` về cơ bản hoạt động như một hàng đợi hai đầu hạn chế đầu vào.)

- **C1.** [Khởi tạo.] Đặt $\texttt{T} \leftarrow \texttt{H} - 1$, $\texttt{B} \leftarrow \texttt{H} - 1$, $\texttt{K1} \leftarrow \texttt{M} + 1$. Đánh dấu tất cả các nút có thể truy cập trực tiếp, và lần lượt chèn địa chỉ của chúng vào ngăn xếp (như vừa mô tả ở trên).
- **C2.** [Ngăn xếp rỗng?] Nếu $\texttt{T} = \texttt{B}$, chuyển sang C5.
- **C3.** [Lấy phần tử trên đỉnh ra.] Đặt $\texttt{K} \leftarrow \texttt{STACK[T]}$, $\texttt{T} \leftarrow (\texttt{T} - 1) \bmod \texttt{H}$.
- **C4.** [Kiểm tra các liên kết.] Nếu $\texttt{NODE(K)}$ là một nguyên tử, quay lại bước C2. Ngược lại, nếu $\texttt{NODE(ALINK(K))}$ chưa được đánh dấu, đánh dấu nó và chèn $\texttt{ALINK(K)}$ vào ngăn xếp. Tương tự, nếu $\texttt{NODE(BLINK(K))}$ chưa được đánh dấu, đánh dấu nó và chèn $\texttt{BLINK(K)}$ vào ngăn xếp. Quay lại C2.
- **C5.** [Quét.] Nếu $\texttt{K1} > \texttt{M}$, thuật toán kết thúc. (Biến `K1` biểu diễn địa chỉ nhỏ nhất nơi có khả năng xuất hiện một manh mối mới dẫn tới một nút cần được đánh dấu.) Ngược lại, nếu $\texttt{NODE(K1)}$ là một nguyên tử hoặc chưa được đánh dấu, tăng `K1` thêm $1$ và lặp lại bước này. Nếu $\texttt{NODE(K1)}$ đã được đánh dấu, đặt $\texttt{K} \leftarrow \texttt{K1}$, tăng `K1` thêm $1$, và chuyển sang C4. $\blacksquare$

Thuật toán này và Thuật toán B có thể được cải tiến nếu `X` không bao giờ được đưa vào ngăn xếp khi $\texttt{NODE(X)}$ là một nguyên tử; hơn nữa, các bước B4 và C4 không cần phải đưa các phần tử vào ngăn xếp khi chúng biết rằng các phần tử đó sẽ ngay lập tức bị lấy ra. Những

<!-- [Vol. 1 | Book Page 417 | PDF Page 433] -->

cải biên như vậy rất đơn giản và chúng đã được lược bỏ để tránh làm cho các thuật toán trở nên phức tạp một cách không cần thiết.

Thuật toán C về cơ bản tương đương với Thuật toán A khi $\texttt{H} = 1$, và tương đương với Thuật toán B khi $\texttt{H} = \texttt{M}$; nó dần trở nên hiệu quả hơn khi `H` lớn lên. Thật không may, Thuật toán C không thể phân tích chính xác được vì cùng lý do như Thuật toán A, và chúng ta không có ý niệm rõ ràng xem `H` nên lớn bao nhiêu để làm cho phương pháp này đủ nhanh. Có vẻ hợp lý nhưng không thật sự yên tâm khi nói rằng một giá trị cỡ $\texttt{H} = 50$ là đủ để làm cho Thuật toán C dùng được cho việc thu gom rác trong hầu hết các ứng dụng.

Các Thuật toán B và C sử dụng một ngăn xếp được lưu giữ trong các ô nhớ liên tiếp; nhưng chúng ta đã thấy ở phần trước của chương này rằng các kỹ thuật bộ nhớ liên kết rất thích hợp để duy trì các ngăn xếp không nằm liên tiếp nhau trong bộ nhớ. Điều này gợi ra ý tưởng rằng chúng ta có thể lưu giữ ngăn xếp của Thuật toán B bằng cách nào đó nằm rải rác *ngay trong chính vùng bộ nhớ mà chúng ta đang thu gom rác*. Điều này có thể thực hiện dễ dàng nếu chúng ta cho chương trình con thu gom rác thêm một chút không gian để xoay xở. Chẳng hạn, giả sử chúng ta quy ước mọi Danh sách đều được biểu diễn như trong $(9)$, ngoại trừ việc các trường `REF` của các nút đầu Danh sách được dùng cho mục đích thu gom rác thay vì làm bộ đếm tham chiếu. Khi đó chúng ta có thể thiết kế lại Thuật toán B sao cho ngăn xếp được duy trì ngay trong các trường `REF` của các nút tiêu đề:

**Thuật toán D** (*Đánh dấu*). Thuật toán này đạt được cùng kết quả như các Thuật toán A, B, và C, nhưng nó giả định rằng các nút có các trường `S`, `T`, `REF`, và `RLINK` như đã mô tả ở trên, thay vì các trường `ALINK` và `BLINK`. Trường `S` được dùng làm bit đánh dấu, sao cho $\texttt{S(P)} = 1$ có nghĩa là $\texttt{NODE(P)}$ đã được đánh dấu.

- **D1.** [Khởi tạo.] Đặt $\texttt{TOP} \leftarrow \Lambda$. Sau đó với mỗi con trỏ `P` trỏ tới đầu của một Danh sách có thể truy cập trực tiếp (xem bước A1 của Thuật toán A), nếu $\texttt{S(P)} = 0$, đặt $\texttt{S(P)} \leftarrow 1$, $\texttt{REF(P)} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{P}$.
- **D2.** [Ngăn xếp rỗng?] Nếu $\texttt{TOP} = \Lambda$, thuật toán kết thúc.
- **D3.** [Lấy phần tử trên đỉnh ra.] Đặt $\texttt{P} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{REF(P)}$.
- **D4.** [Di chuyển dọc theo Danh sách.] Đặt $\texttt{P} \leftarrow \texttt{RLINK(P)}$; sau đó nếu $\texttt{P} = \Lambda$, hoặc nếu $\texttt{T(P)} = 0$, chuyển sang D2. Ngược lại đặt $\texttt{S(P)} \leftarrow 1$. Nếu $\texttt{T(P)} > 1$, đặt $\texttt{S(REF(P))} \leftarrow 1$ (qua đó đánh dấu thông tin nguyên tử). Ngược lại ($\texttt{T(P)} = 1$), đặt $\texttt{Q} \leftarrow \texttt{REF(P)}$; nếu $\texttt{Q} \ne \Lambda$ và $\texttt{S(Q)} = 0$, đặt $\texttt{S(Q)} \leftarrow 1$, $\texttt{REF(Q)} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{Q}$. Lặp lại bước D4. $\blacksquare$

Thuật toán D có thể được đem so sánh với Thuật toán B vốn khá tương đồng, và thời gian chạy của nó về cơ bản tỷ lệ với số lượng nút được đánh dấu. Tuy nhiên, Thuật toán D *không* được khuyến nghị sử dụng vô điều kiện, bởi vì những hạn chế nhìn qua có vẻ khá nhẹ nhàng của nó thường lại quá khắt khe đối với một hệ thống xử lý Danh sách tổng quát. Thuật toán này về cơ bản đòi hỏi mọi cấu trúc Danh sách phải ở trạng thái đúng khuôn dạng (well-formed), như trong $(7)$, bất cứ khi nào bộ thu gom rác được gọi hoạt động. Thế nhưng các thuật toán thao tác Danh sách lại *tạm thời* để các cấu trúc Danh sách ở trạng thái chưa đúng khuôn dạng, và một bộ thu gom rác như Thuật toán D không được phép sử dụng trong những khoảng thời gian tạm thời đó. Hơn nữa, cần phải thận trọng ở bước D1 khi chương trình có chứa các con trỏ trỏ vào giữa một Danh sách.

<!-- [Vol. 1 | Book Page 418 | PDF Page 434] -->

![Hình 38. Thuật toán E dùng để đánh dấu mà không cần vùng nhớ ngăn xếp phụ.](../../assets/vol1/fig_02_38_algorithm_e_marking.png)

Những cân nhắc này đưa chúng ta đến với Thuật toán E, một phương pháp đánh dấu thanh lịch được khám phá độc lập bởi Peter Deutsch và bởi Herbert Schorr cùng W. M. Waite vào năm 1965. Các giả định dùng trong thuật toán này chỉ khác một chút so với các giả định của các Thuật toán từ A đến D.

**Thuật toán E** (*Đánh dấu*). Giả sử có một tập hợp các nút cho trước với các trường sau đây:

$$\begin{aligned}
\texttt{MARK} &\text{ (trường một bit),} \\
\texttt{ATOM} &\text{ (một trường một bit khác),} \\
\texttt{ALINK} &\text{ (một trường con trỏ),} \\
\texttt{BLINK} &\text{ (một trường con trỏ).}
\end{aligned}$$

Khi $\texttt{ATOM} = 0$, hai trường `ALINK` và `BLINK` có thể chứa $\Lambda$ hoặc một con trỏ trỏ tới một nút khác có cùng định dạng; khi $\texttt{ATOM} = 1$, nội dung của hai trường `ALINK` và `BLINK` không liên quan đến thuật toán này.

Cho trước một con trỏ khác rỗng `P0`, thuật toán này đặt trường `MARK` bằng $1$ trong $\texttt{NODE(P0)}$ và trong mọi nút khác có thể đi tới được từ $\texttt{NODE(P0)}$ bằng một chuỗi các con trỏ `ALINK` và `BLINK` trong các nút có $\texttt{ATOM} = \texttt{MARK} = 0$. Thuật toán sử dụng ba biến con trỏ, `T`, `Q`, và `P`. Nó làm thay đổi các liên kết và các bit điều khiển theo một cách sao cho tất cả các trường `ATOM`, `ALINK`, và `BLINK` đều được khôi phục về giá trị ban đầu của chúng sau khi hoàn tất, mặc dù chúng có thể bị thay đổi tạm thời.

- **E1.** [Khởi tạo.] Đặt $\texttt{T} \leftarrow \Lambda$, $\texttt{P} \leftarrow \texttt{P0}$. (Xuyên suốt phần còn lại của thuật toán này, biến `T` mang ý nghĩa kép: Khi $\texttt{T} \ne \Lambda$, nó trỏ tới đỉnh của thứ về bản chất là một ngăn xếp giống như trong Thuật toán D; và nút mà `T` trỏ tới trước đó từng chứa một liên kết bằng `P` tại vị trí của liên kết ngăn xếp "nhân tạo" hiện đang chiếm giữ $\texttt{NODE(T)}$.)
- **E2.** [Đánh dấu.] Đặt $\texttt{MARK(P)} \leftarrow 1$.
- **E3.** [Nguyên tử?] Nếu $\texttt{ATOM(P)} = 1$, chuyển sang E6.
- **E4.** [Đi xuống theo `ALINK`.] Đặt $\texttt{Q} \leftarrow \texttt{ALINK(P)}$. Nếu $\texttt{Q} \ne \Lambda$ và $\texttt{MARK(Q)} = 0$, đặt $\texttt{ATOM(P)} \leftarrow 1$, $\texttt{ALINK(P)} \leftarrow \texttt{T}$, $\texttt{T} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, và chuyển sang E2. (Ở đây trường `ATOM` và trường `ALINK` đang tạm thời bị thay đổi, làm cho cấu trúc danh sách tại một số nút đã đánh dấu bị biến đổi khá mạnh. Nhưng những thay đổi này sẽ được khôi phục lại ở bước E6.)
- **E5.** [Đi xuống theo `BLINK`.] Đặt $\texttt{Q} \leftarrow \texttt{BLINK(P)}$. Nếu $\texttt{Q} \ne \Lambda$ và $\texttt{MARK(Q)} = 0$, đặt $\texttt{BLINK(P)} \leftarrow \texttt{T}$, $\texttt{T} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, và chuyển sang E2.

<!-- [Vol. 1 | Book Page 419 | PDF Page 435] -->

![Hình 39. Một cấu trúc được đánh dấu bởi Thuật toán E. (Bảng chỉ hiển thị những thay đổi vừa diễn ra kể từ bước ngay trước đó.)](../../assets/vol1/fig_02_39_structure_marked_algorithm_e.png)

- **E6.** [Đi lên.] (Bước này hoàn tác việc chuyển đổi liên kết đã thực hiện ở bước E4 hoặc E5; giá trị của $\texttt{ATOM(T)}$ cho biết liệu $\texttt{ALINK(T)}$ hay $\texttt{BLINK(T)}$ cần được khôi phục.) Nếu $\texttt{T} = \Lambda$, thuật toán kết thúc. Ngược lại đặt $\texttt{Q} \leftarrow \texttt{T}$. Nếu $\texttt{ATOM(Q)} = 1$, đặt $\texttt{ATOM(Q)} \leftarrow 0$, $\texttt{T} \leftarrow \texttt{ALINK(Q)}$, $\texttt{ALINK(Q)} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, và quay lại E5. Nếu $\texttt{ATOM(Q)} = 0$, đặt $\texttt{T} \leftarrow \texttt{BLINK(Q)}$, $\texttt{BLINK(Q)} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, và lặp lại E6. $\blacksquare$

Một ví dụ minh họa hoạt động của thuật toán này xuất hiện trong Hình 39, cho thấy các bước liên tiếp gặp phải đối với một cấu trúc Danh sách đơn giản. Độc giả sẽ thấy rất đáng công sức khi nghiên cứu Thuật toán E thật kỹ lưỡng; hãy chú ý cách cấu trúc liên kết bị thay đổi nhân tạo trong các bước E4 và E5, nhằm duy trì một ngăn xếp tương tự như ngăn xếp trong Thuật toán D. Khi chúng ta quay trở lại một trạng thái trước đó, trường `ATOM` được dùng để cho biết liệu `ALINK` hay `BLINK` đang chứa địa chỉ nhân tạo. Cấu trúc "lồng nhau" hiển thị ở phía dưới cùng của Hình 39 minh họa cách mỗi nút phi nguyên tử được thăm ba lần trong suốt Thuật toán E: Cùng một cấu hình $(\texttt{T}, \texttt{P})$ xuất hiện vào lúc bắt đầu các bước E2, E5, và E6.

<!-- [Vol. 1 | Book Page 420 | PDF Page 436] -->

Một chứng minh cho tính đúng đắn của Thuật toán E có thể được thiết lập bằng quy nạp theo số lượng nút sẽ được đánh dấu. Đồng thời chúng ta chứng minh được rằng `P` quay trở về giá trị khởi đầu `P0` của nó khi kết thúc thuật toán; để biết chi tiết, xem bài tập 3. Thuật toán E sẽ chạy nhanh hơn nếu bước E3 bị xóa bỏ và nếu các phép kiểm tra đặc biệt cho "$\texttt{ATOM(Q)} = 1$" cùng các hành động thích hợp được thực hiện trong các bước E4 và E5, cũng như một phép kiểm tra "$\texttt{ATOM(P0)} = 1$" trong bước E1. Chúng ta đã phát biểu thuật toán dưới dạng hiện tại để cho đơn giản; các cải biên vừa nêu xuất hiện trong lời giải của bài tập 4.

Ý tưởng sử dụng trong Thuật toán E có thể được áp dụng cho các bài toán khác ngoài việc thu gom rác; trên thực tế, việc sử dụng nó để duyệt cây đã được đề cập trong bài tập 2.3.1–21. Độc giả cũng có thể thấy hữu ích khi so sánh Thuật toán E với bài toán đơn giản hơn được giải trong bài tập 2.2.3–7.

Trong số tất cả các thuật toán đánh dấu mà chúng ta đã thảo luận, chỉ có Thuật toán D là áp dụng trực tiếp được cho các Danh sách biểu diễn như trong $(9)$. Các thuật toán khác đều kiểm tra xem một nút `P` cho trước có phải là một nguyên tử hay không, và các quy ước của $(9)$ không tương thích với các phép kiểm tra như vậy vì chúng cho phép thông tin nguyên tử lấp đầy toàn bộ một từ máy ngoại trừ bit đánh dấu. Tuy nhiên, mỗi thuật toán trong số các thuật toán còn lại đều có thể được cải biên để hoạt động được khi dữ liệu nguyên tử được phân biệt với dữ liệu con trỏ ngay tại từ máy liên kết tới nó thay vì nhìn vào bản thân từ máy đó. Trong Thuật toán A hoặc C, chúng ta có thể đơn giản là tránh đánh dấu các từ nguyên tử cho đến khi tất cả các từ phi nguyên tử đã được đánh dấu xong xuôi; sau đó chỉ cần thêm một lượt quét nữa qua toàn bộ dữ liệu là đủ để đánh dấu tất cả các từ nguyên tử. Thuật toán B thậm chí còn dễ cải biên hơn, vì chúng ta chỉ cần giữ không cho các từ nguyên tử đi vào ngăn xếp. Việc điều chỉnh Thuật toán E cũng gần như đơn giản tương tự, mặc dù nếu cả `ALINK` lẫn `BLINK` đều được phép trỏ tới dữ liệu nguyên tử thì sẽ cần phải đưa thêm một trường 1-bit nữa vào các nút phi nguyên tử. Điều này nhìn chung không khó thực hiện. (Chẳng hạn, khi có hai từ máy trên mỗi nút, bit có trọng số thấp nhất của mỗi trường liên kết có thể được dùng để lưu thông tin tạm thời.)

Mặc dù Thuật toán E đòi hỏi thời gian tỷ lệ với số lượng nút mà nó đánh dấu, hằng số tỷ lệ này không nhỏ như trong Thuật toán B; phương pháp thu gom rác nhanh nhất được biết hiện nay kết hợp hai Thuật toán B và E, như được thảo luận trong bài tập 5.

Bây giờ chúng ta hãy thử thực hiện một số ước lượng định lượng về hiệu năng của việc thu gom rác, đặt trong sự đối sánh với triết lý "$\texttt{AVAIL} \Leftarrow \texttt{X}$" đã được sử dụng trong hầu hết các ví dụ trước đây của chương này. Trong mỗi trường hợp trước đây, chúng ta đều có thể lược bỏ mọi đề cập cụ thể đến việc hoàn trả các nút về vùng nhớ tự do và thay thế bằng một bộ thu gom rác. (Trong một ứng dụng chuyên biệt, trái ngược với một tập hợp các chương trình con thao tác Danh sách đa năng, việc lập trình và gỡ lỗi một bộ thu gom rác khó hơn các phương pháp mà chúng ta đã dùng, và tất nhiên, việc thu gom rác đòi hỏi phải dành riêng thêm một bit trong mỗi nút; nhưng ở đây chúng ta đang quan tâm đến tốc độ tương đối của các chương trình một khi chúng đã được viết và gỡ lỗi xong.)

Các chương trình con thu gom rác tốt nhất được biết có thời gian thực thi về cơ bản có dạng $c_1\texttt{N} + c_2\texttt{M}$, trong đó $c_1$ và $c_2$ là các hằng số, `N` là số lượng nút được đánh dấu, và `M` là tổng số nút trong bộ nhớ. Do đó $\texttt{M} - \texttt{N}$ là

<!-- [Vol. 1 | Book Page 421 | PDF Page 437] -->

số lượng nút tự do tìm được, và lượng thời gian cần thiết để hoàn trả các nút này về vùng nhớ tự do là $(c_1\texttt{N} + c_2\texttt{M})/(\texttt{M} - \texttt{N})$ trên mỗi nút. Đặt $\texttt{N} = \rho\texttt{M}$; con số này trở thành $(c_1\rho + c_2)/(1 - \rho)$. Vì vậy nếu $\rho = \frac{3}{4}$, tức là nếu bộ nhớ đã đầy ba phần tư, chúng ta tiêu tốn $3c_1 + 4c_2$ đơn vị thời gian trên mỗi nút tự do được hoàn trả về bộ nhớ; khi $\rho = \frac{1}{4}$, chi phí tương ứng chỉ là $\frac{1}{3}c_1 + \frac{4}{3}c_2$. Nếu chúng ta không sử dụng kỹ thuật thu gom rác, lượng thời gian trên mỗi nút được hoàn trả về cơ bản là một hằng số $c_3$, và rất khó có khả năng $c_3/c_1$ lại rất lớn. Từ đó chúng ta có thể thấy kỹ thuật thu gom rác kém hiệu quả đến mức nào khi bộ nhớ trở nên đầy, và tương ứng nó lại hiệu quả ra sao khi nhu cầu sử dụng bộ nhớ ở mức nhẹ.

Nhiều chương trình có tính chất là tỷ số $\rho = \texttt{N}/\texttt{M}$ giữa các nút còn dùng được so với rác là khá nhỏ. Khi kho bộ nhớ trở nên đầy trong những trường hợp như vậy, cách tốt nhất có thể là di chuyển toàn bộ dữ liệu Danh sách đang hoạt động sang một kho bộ nhớ khác có kích thước bằng nhau, sử dụng kỹ thuật sao chép (xem bài tập 10) nhưng không cần bận tâm bảo toàn nội dung của các nút đang được sao chép. Sau đó khi kho bộ nhớ thứ hai đầy lên, chúng ta lại có thể di chuyển dữ liệu quay trở về kho thứ nhất. Với phương pháp này, nhiều dữ liệu hơn có thể được lưu giữ cùng lúc trong bộ nhớ tốc độ cao, bởi vì các trường liên kết có xu hướng trỏ tới các nút ở gần nhau. Hơn nữa, không cần đến pha đánh dấu, và việc cấp phát bộ nhớ diễn ra hoàn toàn tuần tự.

Có thể kết hợp việc thu gom rác với một số phương pháp hoàn trả ô nhớ về vùng nhớ tự do khác; những ý tưởng này không loại trừ lẫn nhau, và một số hệ thống sử dụng cả hai lược đồ bộ đếm tham chiếu và thu gom rác, bên cạnh việc cho phép lập trình viên xóa các nút một cách tường minh. Ý tưởng là chỉ sử dụng thu gom rác như một "giải pháp cuối cùng" bất cứ khi nào tất cả các phương pháp hoàn trả ô nhớ khác đều đã thất bại. Một hệ thống tinh vi hiện thực hóa ý tưởng này và đồng thời bao gồm một cơ chế trì hoãn các phép toán trên bộ đếm tham chiếu nhằm đạt được hiệu quả cao hơn nữa đã được mô tả bởi L. P. Deutsch và D. G. Bobrow trong *CACM* **19** (1976), 522–526.

Một cách biểu diễn tuần tự cho các Danh sách, giúp tiết kiệm nhiều trường liên kết với cái giá phải trả là việc quản lý bộ nhớ phức tạp hơn, cũng hoàn toàn khả thi. Xem N. E. Wiseman và J. O. Hiles, *Comp. J.* **10** (1968), 338–343; W. J. Hansen, *CACM* **12** (1969), 499–506; và C. J. Cheney, *CACM* **13** (1970), 677–678.

Daniel P. Friedman và David S. Wise đã nhận xét rằng phương pháp bộ đếm tham chiếu có thể được áp dụng thỏa đáng trong nhiều trường hợp ngay cả khi các Danh sách tự trỏ tới chính mình, nếu một số trường liên kết nhất định không được tính vào bộ đếm [*Inf. Proc. Letters* **8** (1979), 41–45].

Rất nhiều biến thể và cải tiến của các thuật toán thu gom rác đã được đề xuất. Jacques Cohen, trong *Computing Surveys* **13** (1981), 341–367, trình bày một bài tổng quan chi tiết về các tài liệu chuyên ngành trước năm 1981, cùng với những bình luận quan trọng về chi phí truy cập bộ nhớ phát sinh thêm khi các trang dữ liệu được luân chuyển qua lại giữa bộ nhớ chậm và bộ nhớ nhanh.

Quá trình thu gom rác như chúng ta đã mô tả không phù hợp cho các ứng dụng "thời gian thực" (real time), nơi mỗi thao tác Danh sách cơ bản đều phải diễn ra nhanh chóng; ngay cả khi bộ thu gom rác không thường xuyên đi vào hoạt động, nó vẫn đòi hỏi những khoảng thời gian máy tính rất lớn vào những dịp đó. Bài tập 12 thảo luận một số cách tiếp cận giúp cho việc thu gom rác thời gian thực trở nên khả thi.

<!-- [Vol. 1 | Book Page 422 | PDF Page 438] -->

> *Ngày nay quả là một điều rất đáng buồn khi có quá ít thông tin vô dụng.*
> — OSCAR WILDE (1894)

---

### BÀI TẬP

**► 1.** $[M21]$ Trong Mục 2.3.4 chúng ta đã thấy rằng cây là những trường hợp đặc biệt của khái niệm toán học "cổ điển" về đồ thị có hướng. Liệu các Danh sách có thể được mô tả bằng thuật ngữ lý thuyết đồ thị hay không?

**2.** $[20]$ Trong Mục 2.3.1 chúng ta đã thấy rằng việc duyệt cây có thể được thực hiện thuận lợi hơn bằng cách sử dụng biểu diễn có luồng (threaded representation) bên trong máy tính. Liệu các cấu trúc Danh sách có thể được tạo luồng theo một cách tương tự hay không?

**3.** $[M26]$ Chứng minh tính đúng đắn của Thuật toán E. [*Gợi ý:* Xem chứng minh của Thuật toán 2.3.1T.]

**4.** $[28]$ Viết một chương trình `MIX` cho Thuật toán E, giả sử rằng các nút được biểu diễn bằng một từ máy `MIX`, với `MARK` là trường `(0:0)` [`"+"` $= 0$, `"-"` $= 1$], `ATOM` là trường `(1:1)`, `ALINK` là trường `(2:3)`, `BLINK` là trường `(4:5)`, và $\Lambda = 0$. Đồng thời hãy xác định thời gian thực thi của chương trình của bạn theo các tham số liên quan. (Trong máy tính `MIX`, bài toán xác định xem một ô nhớ chứa $-0$ hay $+0$ không hoàn toàn tầm thường, và điều này có thể là một yếu tố ảnh hưởng trong chương trình của bạn.)

**5.** $[25]$ (Schorr và Waite.) Hãy đưa ra một thuật toán đánh dấu kết hợp hai Thuật toán B và E như sau: Các giả định của Thuật toán E liên quan đến các trường bên trong các nút, v.v., được giữ nguyên; nhưng một ngăn xếp phụ $\texttt{STACK[1]}, \texttt{STACK[2]}, \dots, \texttt{STACK[N]}$ được sử dụng như trong Thuật toán B, và cơ chế của Thuật toán E chỉ được áp dụng khi ngăn xếp đã đầy.

**6.** $[00]$ Phần thảo luận định lượng ở cuối mục này nói rằng chi phí thu gom rác xấp xỉ bằng $c_1\texttt{N} + c_2\texttt{M}$ đơn vị thời gian; số hạng "$c_2\texttt{M}$" xuất phát từ đâu?

**7.** $[24]$ (R. W. Floyd.) Hãy thiết kế một thuật toán đánh dấu tương tự như Thuật toán E ở chỗ không sử dụng ngăn xếp phụ, ngoại trừ việc (i) nó có một nhiệm vụ khó hơn phải thực hiện, bởi vì mỗi nút chỉ chứa các trường `MARK`, `ALINK`, và `BLINK` — không có trường `ATOM` để cung cấp thêm thông tin điều khiển; tuy nhiên (ii) nó lại có một nhiệm vụ đơn giản hơn phải thực hiện, bởi vì nó chỉ đánh dấu một cây nhị phân thay vì một Danh sách tổng quát. Ở đây `ALINK` và `BLINK` là `LLINK` và `RLINK` thông thường trong một cây nhị phân.

**► 8.** $[27]$ (L. P. Deutsch.) Hãy thiết kế một thuật toán đánh dấu tương tự như các Thuật toán D và E ở chỗ không sử dụng bộ nhớ phụ cho ngăn xếp, nhưng cải biên phương pháp sao cho nó hoạt động được với các nút có kích thước biến đổi và có số lượng con trỏ biến đổi theo định dạng sau: Từ máy đầu tiên của một nút có hai trường `MARK` và `SIZE`; trường `MARK` được xử lý giống như trong Thuật toán E, và trường `SIZE` chứa một số $n \ge 0$. Điều này có nghĩa là có $n$ từ máy liên tiếp ngay sau từ đầu tiên, mỗi từ chứa hai trường `MARK` (bằng không và cần được giữ nguyên bằng không) và `LINK` (bằng $\Lambda$ hoặc trỏ tới từ đầu tiên của một nút khác). Chẳng hạn, một nút có ba con trỏ sẽ bao gồm bốn từ máy liên tiếp:

$$\begin{array}{lll}
\text{Từ thứ nhất} & \texttt{MARK} = 0\text{ (sẽ được đặt thành }1\text{)} & \texttt{SIZE} = 3 \\
\text{Từ thứ hai} & \texttt{MARK} = 0 & \texttt{LINK} = \text{con trỏ thứ nhất} \\
\text{Từ thứ ba} & \texttt{MARK} = 0 & \texttt{LINK} = \text{con trỏ thứ hai} \\
\text{Từ thứ tư} & \texttt{MARK} = 0 & \texttt{LINK} = \text{con trỏ thứ ba.}
\end{array}$$

Thuật toán của bạn phải đánh dấu tất cả các nút có thể đi tới được từ một nút cho trước `P0`.

<!-- [Vol. 1 | Book Page 423 | PDF Page 439] -->

**► 9.** $[28]$ (D. Edwards.) Hãy thiết kế một thuật toán cho pha thứ hai của quá trình thu gom rác nhằm "nén gọn bộ nhớ" (compacts storage) theo nghĩa sau: Giả sử $\texttt{NODE(1)}, \dots, \texttt{NODE(M)}$ là các nút một từ máy với các trường `MARK`, `ATOM`, `ALINK`, và `BLINK`, như được mô tả trong Thuật toán E. Giả sử rằng $\texttt{MARK} = 1$ ở tất cả các nút không phải là rác. Thuật toán mong muốn phải định vị lại các nút đã đánh dấu, nếu cần thiết, sao cho tất cả chúng đều xuất hiện ở các ô nhớ liên tiếp $\texttt{NODE(1)}, \dots, \texttt{NODE(K)}$, và đồng thời các trường `ALINK` và `BLINK` của các nút phi nguyên tử phải được sửa đổi nếu cần sao cho cấu trúc Danh sách được bảo toàn.

**► 10.** $[28]$ Hãy thiết kế một thuật toán sao chép một cấu trúc Danh sách, giả sử rằng một cách biểu diễn nội tại giống như trong $(7)$ đang được sử dụng. (Như vậy, nếu thủ tục của bạn được yêu cầu sao chép Danh sách có đầu là nút ở góc trên bên trái của $(7)$, một tập hợp mới gồm các Danh sách có $14$ nút, và có cấu trúc cùng thông tin giống hệt như những gì hiển thị trong $(7)$, phải được tạo ra.)

Giả sử rằng cấu trúc Danh sách được lưu trữ trong bộ nhớ bằng cách sử dụng các trường `S`, `T`, `REF`, và `RLINK` như trong $(9)$, và $\texttt{NODE(P0)}$ là đầu của Danh sách cần được sao chép. Giả sử thêm rằng trường `REF` trong mỗi nút đầu Danh sách đều bằng $\Lambda$; để tránh nhu cầu sử dụng thêm không gian bộ nhớ, thủ tục sao chép của bạn nên tận dụng các trường `REF` (và đặt chúng về lại $\Lambda$ sau khi thực hiện xong).

**11.** $[M30]$ Bất kỳ cấu trúc Danh sách nào cũng có thể được "khai triển đầy đủ" thành một cấu trúc cây bằng cách lặp lại tất cả các phần tử gối nhau cho đến khi không còn phần tử nào bị trùng nữa; khi Danh sách là đệ quy, quá trình này cho ra một cây vô hạn. Chẳng hạn, Danh sách $(5)$ sẽ khai triển thành một cây vô hạn có bốn mức đầu tiên là

![Cây vô hạn được khai triển của Danh sách (5)](../../assets/vol1/fig_02_3_5_ex11_expanded_tree.png)

Hãy thiết kế một thuật toán để kiểm tra *tính tương đương* của hai cấu trúc Danh sách, theo nghĩa là chúng có cùng sơ đồ khi được khai triển đầy đủ. Chẳng hạn, hai Danh sách $A$ và $B$ là tương đương theo nghĩa này, nếu

$$\begin{aligned}
A &= \bigl(a\colon C,\, b,\, a\colon(b\colon D)\bigr) \\
B &= \bigl(a\colon(b\colon D),\, b,\, a\colon E\bigr) \\
C &= \bigl(b\colon(a\colon C)\bigr) \\
D &= \bigl(a\colon(b\colon D)\bigr) \\
E &= \bigl(b\colon(a\colon C)\bigr).
\end{aligned}$$

**12.** $[30]$ (M. Minsky.) Hãy chứng tỏ rằng có thể sử dụng một phương pháp thu gom rác một cách đáng tin cậy trong một ứng dụng "thời gian thực", chẳng hạn khi một máy tính đang điều khiển một thiết bị vật lý nào đó, ngay cả khi những cận trên nghiêm ngặt được áp đặt lên thời gian thực thi tối đa cho phép đối với mỗi thao tác Danh sách được thực hiện. [*Gợi ý:* Quá trình thu gom rác có thể được bố trí để hoạt động song song với các thao tác Danh sách, nếu được xử lý cẩn thận một cách thích hợp.]
