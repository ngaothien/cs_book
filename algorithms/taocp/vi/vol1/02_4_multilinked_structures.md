<!-- [Vol. 1 | Book Page 424 | PDF Page 440] -->

# 2.4. CẤU TRÚC ĐA LIÊN KẾT

GIỜ ĐÂY KHI CHÚNG TA đã khảo sát chi tiết các danh sách tuyến tính và các cấu trúc cây, các nguyên lý biểu diễn thông tin cấu trúc bên trong một máy tính hẳn đã trở nên rõ ràng. Trong mục này, chúng ta sẽ xem xét một ứng dụng khác của các kỹ thuật đó, lần này là cho trường hợp điển hình trong đó thông tin cấu trúc phức tạp hơn đôi chút: Trong các ứng dụng bậc cao hơn, nhiều kiểu cấu trúc thường hiện diện đồng thời cùng một lúc.

Một "cấu trúc đa liên kết" (multilinked structure) bao gồm các nút với nhiều trường liên kết trong mỗi nút, chứ không chỉ một hoặc hai trường như trong hầu hết các ví dụ trước đây của chúng ta. Chúng ta đã từng thấy một số ví dụ về đa liên kết, chẳng hạn như hệ thống thang máy mô phỏng trong Mục 2.2.5 và các đa thức nhiều biến trong Mục 2.3.3.

Chúng ta sẽ thấy rằng sự hiện diện của nhiều loại liên kết khác nhau trên mỗi nút *không* nhất thiết làm cho các thuật toán đi kèm trở nên khó viết hoặc khó hiểu hơn so với các thuật toán đã nghiên cứu. Chúng ta cũng sẽ thảo luận câu hỏi quan trọng: *"Có bao nhiêu thông tin cấu trúc cần được ghi nhận tường minh trong bộ nhớ?"*

Bài toán mà chúng ta sẽ xem xét nảy sinh trong mối liên hệ với việc viết một chương trình biên dịch (compiler) để dịch ngôn ngữ COBOL và các ngôn ngữ liên quan. Một lập trình viên sử dụng COBOL có thể đặt các tên chữ cái cho các biến chương trình ở nhiều mức khác nhau; chẳng hạn, chương trình có thể tham chiếu tới các tệp dữ liệu bán hàng (`SALES`) và mua hàng (`PURCHASES`), có cấu trúc như sau:

$$
\begin{array}{l@{\qquad\qquad}l}
\mathtt{1\ \ SALES} & \mathtt{1\ \ PURCHASES} \\
\mathtt{\ \ \ 2\ \ DATE} & \mathtt{\ \ \ 2\ \ DATE} \\
\mathtt{\ \ \ \ \ \ 3\ \ MONTH} & \mathtt{\ \ \ \ \ \ 3\ \ DAY} \\
\mathtt{\ \ \ \ \ \ 3\ \ DAY} & \mathtt{\ \ \ \ \ \ 3\ \ MONTH} \\
\mathtt{\ \ \ \ \ \ 3\ \ YEAR} & \mathtt{\ \ \ \ \ \ 3\ \ YEAR} \\
\mathtt{\ \ \ 2\ \ TRANSACTION} & \mathtt{\ \ \ 2\ \ TRANSACTION} \\
\mathtt{\ \ \ \ \ \ 3\ \ ITEM} & \mathtt{\ \ \ \ \ \ 3\ \ ITEM} \\
\mathtt{\ \ \ \ \ \ 3\ \ QUANTITY} & \mathtt{\ \ \ \ \ \ 3\ \ QUANTITY} \\
\mathtt{\ \ \ \ \ \ 3\ \ PRICE} & \mathtt{\ \ \ \ \ \ 3\ \ PRICE} \\
\mathtt{\ \ \ \ \ \ 3\ \ TAX} & \mathtt{\ \ \ \ \ \ 3\ \ TAX} \\
\mathtt{\ \ \ \ \ \ 3\ \ BUYER} & \mathtt{\ \ \ \ \ \ 3\ \ SHIPPER} \\
\mathtt{\ \ \ \ \ \ \ \ \ 4\ \ NAME} & \mathtt{\ \ \ \ \ \ \ \ \ 4\ \ NAME} \\
\mathtt{\ \ \ \ \ \ \ \ \ 4\ \ ADDRESS} & \mathtt{\ \ \ \ \ \ \ \ \ 4\ \ ADDRESS}
\end{array}
\tag{1}
$$

Cấu hình này chỉ ra rằng mỗi mục trong `SALES` bao gồm hai phần, ngày tháng (`DATE`) và giao dịch (`TRANSACTION`); phần `DATE` lại được chia nhỏ hơn thành ba phần, và phần `TRANSACTION` tương tự có năm phần con. Những nhận xét tương tự cũng áp dụng cho `PURCHASES`. Thứ tự tương đối của các tên này chỉ ra thứ tự mà các đại lượng xuất hiện trong các biểu diễn bên ngoài của tệp (chẳng hạn, băng từ hoặc biểu mẫu in); hãy chú ý rằng trong ví dụ này "`DAY`" và "`MONTH`" xuất hiện theo thứ tự ngược nhau trong hai tệp. Lập trình viên cũng cung cấp thêm thông tin, không hiển thị trong minh họa này, cho biết mỗi mục thông tin chiếm bao nhiêu không gian và xuất hiện dưới định dạng nào; những cân nhắc đó không liên quan đến chúng ta trong mục này, nên chúng sẽ không được đề cập thêm nữa.

<!-- [Vol. 1 | Book Page 425 | PDF Page 441] -->

Một lập trình viên COBOL trước hết mô tả bố cục tệp và các biến chương trình khác, sau đó chỉ định các thuật toán thao tác trên những đại lượng đó. Để tham chiếu tới một biến riêng lẻ trong ví dụ trên, sẽ không đủ nếu chỉ đưa ra cái tên `DAY`, bởi vì không có cách nào biết được biến mang tên `DAY` nằm trong tệp `SALES` hay trong tệp `PURCHASES`. Do đó, một lập trình viên COBOL được cung cấp khả năng viết "`DAY OF SALES`" để tham chiếu tới phần `DAY` của một mục `SALES`. Lập trình viên cũng có thể viết một cách đầy đủ hơn là

$$
\text{``}\mathtt{DAY\ OF\ DATE\ OF\ SALES}\text{'',}
$$

nhưng nhìn chung không cần thiết phải đưa ra nhiều định danh phụ (qualification) hơn mức cần thiết để tránh nhập nhằng. Như vậy,

$$
\text{``}\mathtt{NAME\ OF\ SHIPPER\ OF\ TRANSACTION\ OF\ PURCHASES}\text{''}
$$

có thể được viết gọn thành

$$
\text{``}\mathtt{NAME\ OF\ SHIPPER}\text{''}
$$

bởi vì chỉ có duy nhất một phần của dữ liệu được gọi là `SHIPPER`.

Các quy tắc này của COBOL có thể được phát biểu chính xác hơn như sau:

a) Ngay trước mỗi tên luôn có một số nguyên dương đi kèm gọi là *số mức* (level number) của nó. Một tên hoặc tham chiếu tới một *mục sơ cấp* (elementary item) hoặc là tên của một *nhóm* (group) gồm một hay nhiều mục có tên theo sau. Trong trường hợp thứ hai, mỗi mục của nhóm phải có cùng số mức, và số mức này phải lớn hơn số mức của tên nhóm. (Chẳng hạn, `DATE` và `TRANSACTION` ở trên có số mức là 2, lớn hơn số mức 1 của `SALES`.)
b) Để tham chiếu tới một mục sơ cấp hoặc một nhóm các mục có tên $A_0$, dạng tổng quát là

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n,
$$

trong đó $n \ge 0$ và trong đó, với $0 \le j < n$, $A_j$ là tên của một mục nào đó nằm trực tiếp hoặc gián tiếp bên trong một nhóm có tên $A_{j+1}$. Phải có đúng một mục $A_0$ thỏa mãn điều kiện này.
c) Nếu cùng một tên $A_0$ xuất hiện ở nhiều nơi, phải có một cách để tham chiếu tới từng lần sử dụng của tên đó bằng cách dùng định danh phụ (qualification).

Lấy một ví dụ cho quy tắc (c), cấu hình dữ liệu

$$
\begin{array}{l}
\mathtt{1\ \ AA} \\
\mathtt{\ \ \ 2\ \ BB} \\
\mathtt{\ \ \ \ \ \ 3\ \ CC} \\
\mathtt{\ \ \ \ \ \ 3\ \ DD} \\
\mathtt{\ \ \ 2\ \ CC}
\end{array}
\tag{2}
$$

sẽ không được phép, bởi vì không có cách nào không nhập nhằng để tham chiếu tới lần xuất hiện thứ hai của `CC`. (Xem bài tập 4.)

<!-- [Vol. 1 | Book Page 426 | PDF Page 442] -->

COBOL còn có một tính năng khác ảnh hưởng đến việc viết trình biên dịch và ứng dụng mà chúng ta đang xem xét, cụ thể là một tùy chọn trong ngôn ngữ cho phép tham chiếu tới nhiều mục cùng một lúc. Một lập trình viên COBOL có thể viết

$$
\mathtt{MOVE\ CORRESPONDING}\ \alpha\ \mathtt{TO}\ \beta
$$

lệnh này di chuyển tất cả các mục có tên tương ứng từ vùng dữ liệu $\alpha$ sang vùng dữ liệu $\beta$. Chẳng hạn, câu lệnh COBOL

$$
\mathtt{MOVE\ CORRESPONDING\ DATE\ OF\ SALES\ TO\ DATE\ OF\ PURCHASES}
$$

sẽ có nghĩa là các giá trị của `MONTH`, `DAY` và `YEAR` từ tệp `SALES` sẽ được chuyển tới các biến `DAY`, `MONTH`, `YEAR` trong tệp `PURCHASES`. (Thứ tự tương đối của `DAY` và `MONTH` qua đó được hoán đổi cho nhau.)

Bài toán mà chúng ta sẽ khảo sát trong mục này là thiết kế ba thuật toán thích hợp để sử dụng trong một trình biên dịch COBOL, nhằm thực hiện những việc sau đây:

**Thao tác 1.** Xử lý một mô tả gồm các tên và các số mức chẳng hạn như (1), đưa các thông tin liên quan vào các bảng bên trong trình biên dịch để sử dụng trong các thao tác 2 và 3.

**Thao tác 2.** Xác định xem một tham chiếu có định danh phụ cho trước, như trong quy tắc (b), có hợp lệ hay không, và khi nó hợp lệ thì định vị mục dữ liệu tương ứng.

**Thao tác 3.** Tìm tất cả các cặp mục tương ứng được chỉ định bởi một câu lệnh `CORRESPONDING` cho trước.

Chúng ta sẽ giả sử rằng trình biên dịch của chúng ta đã có sẵn một "chương trình con bảng ký hiệu" (symbol table subroutine) có nhiệm vụ chuyển đổi một tên chữ cái thành một liên kết trỏ tới một mục bảng dành cho tên đó. (Các phương pháp xây dựng thuật toán bảng ký hiệu được thảo luận chi tiết trong Chương 6.) Bên cạnh Bảng Ký hiệu (Symbol Table), có một bảng lớn hơn chứa một mục cho mỗi mục dữ liệu trong chương trình nguồn COBOL đang được biên dịch; chúng ta sẽ gọi bảng này là *Bảng Dữ liệu* (Data Table).

Rõ ràng, chúng ta không thể thiết kế một thuật toán cho thao tác 1 cho đến khi chúng ta biết loại thông tin nào sẽ được lưu trữ trong Bảng Dữ liệu, và hình thức của Bảng Dữ liệu lại phụ thuộc vào những thông tin mà chúng ta cần để thực hiện các thao tác 2 và 3; do đó trước hết chúng ta hãy xem xét các thao tác 2 và 3.

Để xác định ý nghĩa của tham chiếu COBOL

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n, \qquad n \ge 0,
\tag{3}
$$

trước tiên chúng ta cần tra cứu tên $A_0$ trong Bảng Ký hiệu. Cần phải có một chuỗi các liên kết từ mục Bảng Ký hiệu tới tất cả các mục Bảng Dữ liệu dành cho tên này. Tiếp đó, đối với mỗi mục Bảng Dữ liệu, chúng ta sẽ cần một liên kết trỏ tới mục dành cho nhóm chứa nó. Bây giờ nếu có thêm một trường liên kết từ các mục Bảng Dữ liệu trỏ ngược về Bảng Ký hiệu, không khó để thấy một tham chiếu như (3) có thể được xử lý như thế nào. Hơn nữa, chúng ta sẽ cần một dạng liên kết nào đó từ các mục Bảng Dữ liệu dành cho các mục nhóm trỏ tới các mục con nằm trong nhóm đó, nhằm định vị các cặp được chỉ định bởi "`MOVE CORRESPONDING`".

<!-- [Vol. 1 | Book Page 427 | PDF Page 443] -->

Qua đó chúng ta đã tìm thấy nhu cầu tiềm năng cho năm trường liên kết trong mỗi mục của Bảng Dữ liệu:

`PREV` (một liên kết trỏ tới mục trước đó có cùng tên, nếu có);
`PARENT` (một liên kết trỏ tới nhóm nhỏ nhất, nếu có, chứa mục này);
`NAME` (một liên kết trỏ tới mục Bảng Ký hiệu dành cho mục này);
`CHILD` (một liên kết trỏ tới mục con đầu tiên của một nhóm);
`SIB` (một liên kết trỏ tới mục con kế tiếp trong nhóm chứa mục này).

Rõ ràng các cấu trúc dữ liệu COBOL giống như các cấu trúc cho `SALES` và `PURCHASES` ở trên về bản chất là các cây; và các liên kết `PARENT`, `CHILD`, và `SIB` xuất hiện ở đây đã rất quen thuộc từ những nghiên cứu trước của chúng ta. (Biểu diễn cây nhị phân thông thường của một cây bao gồm hai liên kết `CHILD` và `SIB`; việc thêm liên kết `PARENT` cho ta thứ mà chúng ta đã gọi là "cây liên kết bộ ba" — triply linked tree. Năm liên kết ở trên bao gồm ba liên kết cây này cùng với `PREV` và `NAME`, giúp chồng ghép thêm thông tin lên trên cấu trúc cây.)

Có lẽ không phải tất cả năm liên kết này đều sẽ hóa ra là cần thiết, hoặc là đủ, nhưng trước hết chúng ta sẽ thử thiết kế các thuật toán của mình dưới giả định tạm thời rằng các mục của Bảng Dữ liệu sẽ bao gồm năm trường liên kết này (cộng thêm các thông tin khác không liên quan đến bài toán của chúng ta). Để lấy ví dụ về cách đa liên kết được sử dụng, hãy xét hai cấu trúc dữ liệu COBOL

$$
\begin{array}{l@{\qquad\qquad}l}
\mathtt{1\ \ A} & \mathtt{1\ \ H} \\
\mathtt{\ \ \ 3\ \ B} & \mathtt{\ \ \ 5\ \ F} \\
\mathtt{\ \ \ \ \ \ 7\ \ C} & \mathtt{\ \ \ \ \ \ 8\ \ G} \\
\mathtt{\ \ \ \ \ \ 7\ \ D} & \mathtt{\ \ \ 5\ \ B} \\
\mathtt{\ \ \ 3\ \ E} & \mathtt{\ \ \ 5\ \ C} \\
\mathtt{\ \ \ 3\ \ F} & \mathtt{\ \ \ \ \ \ 9\ \ E} \\
\mathtt{\ \ \ \ \ \ 4\ \ G} & \mathtt{\ \ \ \ \ \ 9\ \ D} \\
& \mathtt{\ \ \ \ \ \ 9\ \ G}
\end{array}
\tag{4}
$$

Chúng sẽ được biểu diễn như hiển thị trong (5) (với các liên kết được chỉ ra dưới dạng ký hiệu). Trường `LINK` của mỗi mục Bảng Ký hiệu trỏ tới mục Bảng Dữ liệu vừa gặp gần nhất ứng với tên ký hiệu đang xét.

Thuật toán đầu tiên mà chúng ta cần là một thuật toán xây dựng Bảng Dữ liệu theo một dạng như vậy. Hãy lưu ý sự linh hoạt trong việc chọn các số mức được cho phép bởi các quy tắc COBOL; cấu trúc bên trái trong (4) hoàn toàn tương đương với

$$
\begin{array}{l}
\mathtt{1\ \ A} \\
\mathtt{\ \ \ 2\ \ B} \\
\mathtt{\ \ \ \ \ \ 3\ \ C} \\
\mathtt{\ \ \ \ \ \ 3\ \ D} \\
\mathtt{\ \ \ 2\ \ E} \\
\mathtt{\ \ \ 2\ \ F} \\
\mathtt{\ \ \ \ \ \ 3\ \ G}
\end{array}
$$

bởi vì các số mức không bắt buộc phải là các số nguyên liên tiếp.

<!-- [Vol. 1 | Book Page 428 | PDF Page 444] -->

![Công thức (5): Bảng Ký hiệu và Bảng Dữ liệu](../../assets/vol1/fig_02_4_eq05_symbol_and_data_table.png)

$$
\begin{array}{t}
\begin{array}{c}
\textit{Bảng Ký hiệu} \\[4pt]
\begin{array}{r|c|c|}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\phantom{\text{INFO}}} & \multicolumn{1}{c}{\mathtt{LINK}} \\ \cline{2-3}
\text{A:} & & \text{A1} \\ \cline{2-3}
\text{B:} & & \text{B5} \\ \cline{2-3}
\text{C:} & & \text{C5} \\ \cline{2-3}
\text{D:} & & \text{D9} \\ \cline{2-3}
\text{E:} & & \text{E9} \\ \cline{2-3}
\text{F:} & & \text{F5} \\ \cline{2-3}
\text{G:} & & \text{G9} \\ \cline{2-3}
\text{H:} & & \text{H1} \\ \cline{2-3}
\end{array} \\[12pt]
\begin{array}{l}
\text{Các ô trống biểu thị} \\
\text{thông tin bổ sung} \\
\text{không liên quan ở đây}
\end{array}
\end{array}
\qquad
\begin{array}{c}
\textit{Bảng Dữ liệu} \\[4pt]
\begin{array}{r|c|c|c|c|c|c|}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\mathtt{PREV}} & \multicolumn{1}{c}{\mathtt{PARENT}} & \multicolumn{1}{c}{\mathtt{NAME}} & \multicolumn{1}{c}{\mathtt{CHILD}} & \multicolumn{1}{c}{\mathtt{SIB}} & \multicolumn{1}{c}{\phantom{\text{EXTRA}}} \\ \cline{2-7}
\text{A1:} & \Lambda & \Lambda & \text{A} & \text{B3} & \text{H1} & \\ \cline{2-7}
\text{B3:} & \Lambda & \text{A1} & \text{B} & \text{C7} & \text{E3} & \\ \cline{2-7}
\text{C7:} & \Lambda & \text{B3} & \text{C} & \Lambda & \text{D7} & \\ \cline{2-7}
\text{D7:} & \Lambda & \text{B3} & \text{D} & \Lambda & \Lambda & \\ \cline{2-7}
\text{E3:} & \Lambda & \text{A1} & \text{E} & \Lambda & \text{F3} & \\ \cline{2-7}
\text{F3:} & \Lambda & \text{A1} & \text{F} & \text{G4} & \Lambda & \\ \cline{2-7}
\text{G4:} & \Lambda & \text{F3} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\text{H1:} & \Lambda & \Lambda & \text{H} & \text{F5} & \Lambda & \\ \cline{2-7}
\text{F5:} & \text{F3} & \text{H1} & \text{F} & \text{G8} & \text{B5} & \\ \cline{2-7}
\text{G8:} & \text{G4} & \text{F5} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\text{B5:} & \text{B3} & \text{H1} & \text{B} & \Lambda & \text{C5} & \\ \cline{2-7}
\text{C5:} & \text{C7} & \text{H1} & \text{C} & \text{E9} & \Lambda & \\ \cline{2-7}
\text{E9:} & \text{E3} & \text{C5} & \text{E} & \Lambda & \text{D9} & \\ \cline{2-7}
\text{D9:} & \text{D7} & \text{C5} & \text{D} & \Lambda & \text{G9} & \\ \cline{2-7}
\text{G9:} & \text{G8} & \text{C5} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\end{array}
\end{array}
\end{array}
\tag{5}
$$

Tuy nhiên, một số dãy số mức là bất hợp lệ; chẳng hạn, nếu số mức của `D` trong (4) bị đổi thành "`6`" (ở bất kỳ vị trí nào trong hai nơi) thì chúng ta sẽ có một cấu hình dữ liệu vô nghĩa, vi phạm quy tắc rằng tất cả các mục của một nhóm phải có cùng số mức. Do đó, thuật toán sau đây đảm bảo rằng quy tắc (a) của COBOL không bị vi phạm.

**Thuật toán A** (*Xây dựng Bảng Dữ liệu*). Thuật toán này được cung cấp một dãy các cặp $(\mathtt{L}, \mathtt{P})$, trong đó $\mathtt{L}$ là một số nguyên dương biểu thị "số mức" và $\mathtt{P}$ trỏ tới một mục của Bảng Ký hiệu, tương ứng với các cấu trúc dữ liệu COBOL chẳng hạn như (4) ở trên. Thuật toán xây dựng một Bảng Dữ liệu như trong ví dụ (5) ở trên. Khi $\mathtt{P}$ trỏ tới một mục Bảng Ký hiệu chưa từng xuất hiện trước đó, $\mathtt{LINK(P)}$ sẽ bằng $\Lambda$. Thuật toán này sử dụng một ngăn xếp phụ được xử lý như thông thường (sử dụng các ô nhớ tuần tự, như trong Mục 2.2.2, hoặc cấp phát liên kết, như trong Mục 2.2.3).

- **A1.** [Khởi tạo.] Đặt nội dung ngăn xếp chỉ gồm một phần tử duy nhất là $(0, \Lambda)$. (Các phần tử ngăn xếp xuyên suốt thuật toán này là các cặp $(\mathtt{L}, \mathtt{P})$, trong đó $\mathtt{L}$ là một số nguyên và $\mathtt{P}$ là một con trỏ; khi thuật toán này tiến hành, ngăn xếp chứa số mức và các con trỏ trỏ tới các mục dữ liệu gần nhất ở tất cả các mức cao hơn mức hiện tại trong cây. Chẳng hạn, ngay trước khi gặp cặp "`3 F`" trong ví dụ trên, ngăn xếp sẽ chứa

$$
(0, \Lambda) \qquad (1, \text{A1}) \qquad (3, \text{E3})
$$

tính từ đáy lên đỉnh.)

<!-- [Vol. 1 | Book Page 429 | PDF Page 445] -->

- **A2.** [Mục kế tiếp.] Gọi $(\mathtt{L}, \mathtt{P})$ là mục dữ liệu kế tiếp từ đầu vào. Tuy nhiên, nếu đầu vào đã hết, thuật toán kết thúc. Đặt $\mathtt{Q} \Leftarrow \mathtt{AVAIL}$ (nghĩa là, gọi $\mathtt{Q}$ là địa chỉ của một nút mới mà chúng ta có thể đặt mục Bảng Dữ liệu kế tiếp vào đó).
- **A3.** [Đặt các liên kết tên.] Đặt

$$
\mathtt{PREV(Q)} \leftarrow \mathtt{LINK(P)}, \qquad \mathtt{LINK(P)} \leftarrow \mathtt{Q}, \qquad \mathtt{NAME(Q)} \leftarrow \mathtt{P}.
$$

(Bước này thiết lập đúng hai trong số năm liên kết trong $\mathtt{NODE(Q)}$. Bây giờ chúng ta muốn thiết lập `PARENT`, `CHILD`, và `SIB` một cách thích hợp.)
- **A4.** [So sánh các mức.] Gọi phần tử trên đỉnh của ngăn xếp là $(\mathtt{L1}, \mathtt{P1})$. Nếu $\mathtt{L1} < \mathtt{L}$, đặt $\mathtt{CHILD(P1)} \leftarrow \mathtt{Q}$ (hoặc, nếu $\mathtt{P1} = \Lambda$, đặt $\mathtt{FIRST} \leftarrow \mathtt{Q}$, trong đó `FIRST` là một biến sẽ trỏ tới mục đầu tiên của Bảng Dữ liệu) và chuyển sang A6.
- **A5.** [Loại bỏ mức trên đỉnh.] Nếu $\mathtt{L1} > \mathtt{L}$, lấy phần tử trên đỉnh ngăn xếp ra, gọi $(\mathtt{L1}, \mathtt{P1})$ là phần tử mới vừa nổi lên đỉnh ngăn xếp, và lặp lại bước A5. Nếu $\mathtt{L1} < \mathtt{L}$, báo lỗi (các số mức hỗn tạp đã xuất hiện trên cùng một mức). Ngược lại, cụ thể là khi $\mathtt{L1} = \mathtt{L}$, đặt $\mathtt{SIB(P1)} \leftarrow \mathtt{Q}$, lấy phần tử trên đỉnh ngăn xếp ra, và gọi $(\mathtt{L1}, \mathtt{P1})$ là cặp vừa nổi lên đỉnh ngăn xếp.
- **A6.** [Đặt các liên kết gia đình.] Đặt $\mathtt{PARENT(Q)} \leftarrow \mathtt{P1}$, $\mathtt{CHILD(Q)} \leftarrow \Lambda$, $\mathtt{SIB(Q)} \leftarrow \Lambda$.
- **A7.** [Thêm vào ngăn xếp.] Đặt $(\mathtt{L}, \mathtt{Q})$ lên đỉnh ngăn xếp, và quay lại bước A2. $\blacksquare$

Việc đưa vào một ngăn xếp phụ, như đã giải thích trong bước A1, làm cho thuật toán này trở nên trong sáng đến mức không cần phải giải thích gì thêm.

Bài toán tiếp theo là định vị mục Bảng Dữ liệu tương ứng với một tham chiếu

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n, \qquad n \ge 0.
\tag{6}
$$

Một trình biên dịch tốt cũng sẽ kiểm tra để đảm bảo rằng một tham chiếu như vậy là không nhập nhằng. Trong trường hợp này, một thuật toán thích hợp tự khắc nảy ra ngay lập tức: Tất cả những gì chúng ta cần làm là duyệt qua danh sách các mục Bảng Dữ liệu dành cho tên $A_0$ và đảm bảo rằng có đúng một mục trong số đó khớp với chuỗi định danh phụ đã nêu $A_1, \dots, A_n$.

**Thuật toán B** (*Kiểm tra một tham chiếu có định danh phụ*). Tương ứng với tham chiếu (6), một chương trình con Bảng Ký hiệu sẽ tìm ra các con trỏ $P_0, P_1, \dots, P_n$ trỏ lần lượt tới các mục Bảng Ký hiệu dành cho $A_0, A_1, \dots, A_n$.

Mục đích của thuật toán này là kiểm tra $P_0, P_1, \dots, P_n$ và hoặc xác định rằng tham chiếu (6) bị lỗi, hoặc đặt biến $\mathtt{Q}$ bằng địa chỉ của mục Bảng Dữ liệu dành cho mục được tham chiếu bởi (6).

- **B1.** [Khởi tạo.] Đặt $\mathtt{Q} \leftarrow \Lambda$, $\mathtt{P} \leftarrow \mathtt{LINK}(P_0)$.
- **B2.** [Xong chưa?] Nếu $\mathtt{P} = \Lambda$, thuật toán kết thúc; tại thời điểm này $\mathtt{Q}$ sẽ bằng $\Lambda$ nếu (6) không tương ứng với bất kỳ mục nào trong Bảng Dữ liệu. Nhưng nếu $\mathtt{P} \ne \Lambda$, đặt $\mathtt{S} \leftarrow \mathtt{P}$ và $k \leftarrow 0$. ($\mathtt{S}$ là một biến con trỏ sẽ chạy từ $\mathtt{P}$ ngược lên cây thông qua các liên kết `PARENT`; $k$ là một biến nguyên chạy từ $0$ đến $n$. Trên thực tế, các con trỏ $P_0, \dots, P_n$ thường sẽ được lưu giữ trong một danh sách liên kết, và thay vì $k$, chúng ta sẽ thay bằng một biến con trỏ duyệt qua danh sách này; xem bài tập 5.)

<!-- [Vol. 1 | Book Page 430 | PDF Page 446] -->

- **B3.** [Đã khớp hoàn toàn chưa?] Nếu $k < n$ chuyển tiếp sang B4. Ngược lại chúng ta đã tìm thấy một mục Bảng Dữ liệu khớp; nếu $\mathtt{Q} \ne \Lambda$, đây là mục thứ hai tìm thấy, do đó một tình trạng lỗi được báo hiệu. Đặt $\mathtt{Q} \leftarrow \mathtt{P}$, $\mathtt{P} \leftarrow \mathtt{PREV(P)}$, và chuyển sang B2.
- **B4.** [Tăng $k$.] Đặt $k \leftarrow k + 1$.
- **B5.** [Di chuyển lên trên cây.] Đặt $\mathtt{S} \leftarrow \mathtt{PARENT(S)}$. Nếu $\mathtt{S} = \Lambda$, chúng ta đã thất bại trong việc tìm kiếm sự trùng khớp; đặt $\mathtt{P} \leftarrow \mathtt{PREV(P)}$ và chuyển sang B2.
- **B6.** [Khớp $A_k$?] Nếu $\mathtt{NAME(S)} = P_k$, chuyển sang B3, ngược lại chuyển sang B5. $\blacksquare$

Lưu ý rằng hai liên kết `CHILD` và `SIB` không cần dùng đến trong thuật toán này.

![Hình 40. Thuật toán kiểm tra một tham chiếu COBOL.](../../assets/vol1/fig_02_40_cobol_reference_algorithm.png)

**Hình 40.** Thuật toán kiểm tra một tham chiếu COBOL.

Thuật toán thứ ba và cuối cùng mà chúng ta cần liên quan đến "`MOVE CORRESPONDING`"; trước khi thiết kế một thuật toán như vậy, chúng ta phải có một định nghĩa chính xác về những gì được yêu cầu. Câu lệnh COBOL

$$
\mathtt{MOVE\ CORRESPONDING}\ \alpha\ \mathtt{TO}\ \beta
\tag{7}
$$

trong đó $\alpha$ và $\beta$ là các tham chiếu dạng như (6) trỏ tới các mục dữ liệu, là một cách viết tắt cho tập hợp tất cả các câu lệnh

$$
\mathtt{MOVE}\ \alpha'\ \mathtt{TO}\ \beta'
$$

trong đó tồn tại một số nguyên $n \ge 0$ và $n$ tên $A_0, A_1, \dots, A_{n-1}$ sao cho

$$
\begin{aligned}
\alpha' &= A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \alpha \\
\beta' &= A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta
\end{aligned}
\tag{8}
$$

và hoặc $\alpha'$ hoặc $\beta'$ là một mục sơ cấp (không phải là một mục nhóm). Hơn nữa chúng ta đòi hỏi rằng các mức đầu tiên của (8) phải thể hiện các định danh phụ *đầy đủ*, cụ thể là $A_{j+1}$ phải là nút cha trực tiếp của $A_j$ với mọi $0 \le j < n$; $\alpha'$ và $\beta'$ phải nằm sâu hơn trong cây đúng $n$ mức so với $\alpha$ và $\beta$.

Đối chiếu với ví dụ (4) của chúng ta,

$$
\mathtt{MOVE\ CORRESPONDING\ A\ TO\ H}
$$

do đó là cách viết tắt cho các câu lệnh

$$
\begin{array}{l}
\mathtt{MOVE\ B\ OF\ A\ TO\ B\ OF\ H} \\
\mathtt{MOVE\ G\ OF\ F\ OF\ A\ TO\ G\ OF\ F\ OF\ H}
\end{array}
$$

Thuật toán để nhận diện tất cả các cặp tương ứng $\alpha', \beta'$ khá thú vị mặc dù không khó; chúng ta di chuyển qua cây có gốc là $\alpha$, theo thứ tự trước (preorder),

<!-- [Vol. 1 | Book Page 431 | PDF Page 447] -->

đồng thời tìm kiếm trong cây $\beta$ những tên trùng khớp, và nhảy qua các cây con mà trong đó không thể nào có phần tử tương ứng xuất hiện. Các tên $A_0, \dots, A_{n-1}$ của (8) được phát hiện theo thứ tự ngược lại $A_{n-1}, \dots, A_0$.

**Thuật toán C** (*Tìm các cặp `CORRESPONDING`*). Cho trước $\mathtt{P0}$ và $\mathtt{Q0}$, lần lượt trỏ tới các mục Bảng Dữ liệu dành cho $\alpha$ và $\beta$, thuật toán này lần lượt tìm tất cả các cặp $(\mathtt{P}, \mathtt{Q})$ gồm các con trỏ trỏ tới các mục $(\alpha', \beta')$ thỏa mãn các ràng buộc đã nêu ở trên.

- **C1.** [Khởi tạo.] Đặt $\mathtt{P} \leftarrow \mathtt{P0}$, $\mathtt{Q} \leftarrow \mathtt{Q0}$. (Trong phần còn lại của thuật toán này, hai biến con trỏ $\mathtt{P}$ và $\mathtt{Q}$ sẽ bước đi xuyên qua các cây có gốc tương ứng là $\alpha$ và $\beta$.)
- **C2.** [Mục sơ cấp?] Nếu $\mathtt{CHILD(P)} = \Lambda$ hoặc $\mathtt{CHILD(Q)} = \Lambda$, xuất $(\mathtt{P}, \mathtt{Q})$ như là một trong các cặp mong muốn và chuyển sang C5. Ngược lại đặt $\mathtt{P} \leftarrow \mathtt{CHILD(P)}$, $\mathtt{Q} \leftarrow \mathtt{CHILD(Q)}$. (Trong bước này, $\mathtt{P}$ và $\mathtt{Q}$ trỏ tới các mục $\alpha'$ và $\beta'$ thỏa mãn (8), và chúng ta muốn thực hiện $\mathtt{MOVE}\ \alpha'\ \mathtt{TO}\ \beta'$ khi và chỉ khi hoặc $\alpha'$ hoặc $\beta'$ (hoặc cả hai) là một mục sơ cấp.)
- **C3.** [So khớp tên.] (Lúc này $\mathtt{P}$ và $\mathtt{Q}$ trỏ tới các mục dữ liệu có các định danh phụ tương ứng thuộc các dạng

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \alpha
$$

và

$$
B_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta.
$$

Mục tiêu là xem liệu chúng ta có thể làm cho $B_0 = A_0$ hay không bằng cách kiểm tra tất cả các tên của nhóm $A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta$.) Nếu $\mathtt{NAME(P)} = \mathtt{NAME(Q)}$, chuyển sang C2 (đã tìm thấy một cặp khớp). Ngược lại, nếu $\mathtt{SIB(Q)} \ne \Lambda$, đặt $\mathtt{Q} \leftarrow \mathtt{SIB(Q)}$ và lặp lại bước C3. (Nếu $\mathtt{SIB(Q)} = \Lambda$, không có tên nào khớp hiện diện trong nhóm, và chúng ta tiếp tục chuyển sang bước C4.)
- **C4.** [Di chuyển tiếp.] Nếu $\mathtt{SIB(P)} \ne \Lambda$, đặt $\mathtt{P} \leftarrow \mathtt{SIB(P)}$ và $\mathtt{Q} \leftarrow \mathtt{CHILD(PARENT(Q))}$, rồi quay lại C3. Nếu $\mathtt{SIB(P)} = \Lambda$, đặt $\mathtt{P} \leftarrow \mathtt{PARENT(P)}$ và $\mathtt{Q} \leftarrow \mathtt{PARENT(Q)}$.
- **C5.** [Xong chưa?] Nếu $\mathtt{P} = \mathtt{P0}$, thuật toán kết thúc; ngược lại chuyển sang C4. $\blacksquare$

Lưu đồ cho thuật toán này được hiển thị trong Hình 41. Một phép chứng minh rằng thuật toán này đúng đắn có thể dễ dàng được xây dựng bằng quy nạp theo kích thước của các cây liên quan (xem bài tập 9).

![Hình 41. Thuật toán cho "MOVE CORRESPONDING."](../../assets/vol1/fig_02_41_move_corresponding_algorithm.png)

**Hình 41.** Thuật toán cho "`MOVE CORRESPONDING.`"

<!-- [Vol. 1 | Book Page 432 | PDF Page 448] -->

Tại điểm này, rất đáng để nghiên cứu những cách thức mà năm trường liên kết `PREV`, `PARENT`, `NAME`, `CHILD`, và `SIB` được sử dụng bởi hai Thuật toán B và C. Điểm nổi bật là năm liên kết này tạo thành một "tập hợp hoàn chỉnh" theo nghĩa là các Thuật toán B và C thực hiện hầu như lượng công việc tối thiểu khi chúng di chuyển qua Bảng Dữ liệu. Bất cứ khi nào chúng cần tham chiếu tới một mục khác của Bảng Dữ liệu, địa chỉ của mục đó đều có sẵn ngay lập tức; không cần phải tiến hành tìm kiếm. Sẽ rất khó để tưởng tượng làm thế nào các Thuật toán B và C có thể được làm cho nhanh hơn nữa nếu có thêm bất kỳ thông tin liên kết bổ sung nào hiện diện trong bảng. (Tuy nhiên, hãy xem bài tập 11.)

Mỗi trường liên kết có thể được xem như một *manh mối* (clue) cho chương trình, được cài sẵn ở đó nhằm giúp các thuật toán chạy nhanh hơn. (Tất nhiên, thuật toán xây dựng các bảng, Thuật toán A, sẽ chạy chậm hơn tương ứng, bởi vì nó có nhiều liên kết hơn phải điền vào. Nhưng việc xây dựng bảng chỉ được thực hiện một lần duy nhất.) Mặt khác, rõ ràng là Bảng Dữ liệu được xây dựng ở trên chứa rất nhiều thông tin dư thừa. Chúng ta hãy xem xét chuyện gì sẽ xảy ra nếu chúng ta *xóa bỏ* một số trường liên kết nhất định.

Liên kết `PREV`, mặc dù không được dùng trong Thuật toán C, lại cực kỳ quan trọng đối với Thuật toán B, và nó dường như là một phần thiết yếu của bất kỳ trình biên dịch COBOL nào trừ phi người ta chấp nhận thực hiện các cuộc tìm kiếm kéo dài. Do đó, một trường liên kết tất cả các mục có cùng tên lại với nhau dường như là thiết yếu để đảm bảo hiệu năng. Có lẽ chúng ta có thể sửa đổi chiến lược một chút và áp dụng liên kết vòng thay vì kết thúc mỗi danh sách bằng $\Lambda$, nhưng không có lý do gì để làm điều này trừ khi các trường liên kết khác bị thay đổi hoặc loại bỏ.

Liên kết `PARENT` được sử dụng trong cả hai Thuật toán B và C, mặc dù việc sử dụng nó trong Thuật toán C có thể tránh được nếu chúng ta dùng một ngăn xếp phụ trong thuật toán đó, hoặc nếu chúng ta mở rộng `SIB` để đưa thêm các liên kết luồng (thread links) vào (như trong Mục 2.3.2). Như vậy chúng ta thấy rằng liên kết `PARENT` chỉ được sử dụng một cách thiết yếu trong Thuật toán B. Nếu liên kết `SIB` được tạo luồng, sao cho các mục hiện đang có $\mathtt{SIB} = \Lambda$ sẽ có $\mathtt{SIB} = \mathtt{PARENT}$ thay vào đó, thì ta có thể định vị nút cha của bất kỳ mục dữ liệu nào bằng cách đi theo các liên kết `SIB`; các liên kết luồng được thêm vào có thể được phân biệt bằng cách có thêm một trường `TAG` mới trong mỗi nút cho biết liệu liên kết `SIB` có phải là một luồng hay không, hoặc bằng điều kiện "$\mathtt{SIB(P)} < \mathtt{P}$" nếu các mục của Bảng Dữ liệu được lưu giữ liên tiếp nhau trong bộ nhớ theo thứ tự xuất hiện. Điều này có nghĩa là sẽ cần một cuộc tìm kiếm ngắn trong bước B5, và thuật toán sẽ chậm đi tương ứng.

Liên kết `NAME` chỉ được các thuật toán sử dụng trong các bước B6 và C3. Trong cả hai trường hợp, chúng ta đều có thể thực hiện các phép kiểm tra "$\mathtt{NAME(S)} = P_k$", "$\mathtt{NAME(P)} = \mathtt{NAME(Q)}$" theo những cách khác nếu liên kết `NAME` không có mặt (xem bài tập 10), nhưng điều này sẽ làm chậm đáng kể các vòng lặp bên trong của cả hai Thuật toán B và C. Ở đây một lần nữa chúng ta lại thấy sự đánh đổi giữa không gian dành cho một liên kết và tốc độ của các thuật toán. (Tốc độ của Thuật toán C không đặc biệt quan trọng trong các trình biên dịch COBOL, khi xét đến các cách sử dụng điển hình của `MOVE CORRESPONDING`; nhưng Thuật toán B thì cần phải nhanh.) Kinh nghiệm cho thấy rằng có nhiều công dụng quan trọng khác được tìm thấy cho liên kết `NAME` bên trong một trình biên dịch COBOL, đặc biệt là trong việc in thông tin chẩn đoán lỗi.

Thuật toán A xây dựng Bảng Dữ liệu từng bước một, và nó không bao giờ có dịp hoàn trả một nút về kho lưu trữ khả dụng; vì vậy chúng ta thường thấy rằng các mục của Bảng Dữ liệu chiếm giữ các ô nhớ liên tiếp nhau theo thứ tự xuất hiện của

<!-- [Vol. 1 | Book Page 433 | PDF Page 449] -->

các mục dữ liệu trong chương trình nguồn COBOL. Do đó trong ví dụ (5) của chúng ta, các ô nhớ A1, B3, $\dots$ sẽ nối tiếp nhau. Bản chất tuần tự này của Bảng Dữ liệu dẫn đến một số sự đơn giản hóa nhất định; chẳng hạn, liên kết `CHILD` của mỗi nút hoặc bằng $\Lambda$ hoặc trỏ tới nút nằm ngay kế tiếp, nên `CHILD` có thể được rút gọn thành một trường 1-bit. Một cách khác, `CHILD` có thể được loại bỏ hoàn toàn để thay bằng một phép kiểm tra xem liệu $\mathtt{PARENT}(\mathtt{P} + c) = \mathtt{P}$ hay không, trong đó $c$ là kích thước nút trong Bảng Dữ liệu.

Như vậy cả năm trường liên kết không phải đều là thiết yếu, mặc dù chúng rất hữu ích xét trên phương diện tốc độ trong các Thuật toán B và C. Tình huống này khá điển hình cho hầu hết các cấu trúc đa liên kết.

Thật thú vị khi lưu ý rằng có ít nhất nửa tá người viết trình biên dịch COBOL vào đầu những năm 1960 đã đi đến một cách độc lập cùng phương pháp duy trì Bảng Dữ liệu sử dụng năm liên kết này (hoặc bốn trong số năm liên kết, thường là khuyết liên kết `CHILD`). Ấn phẩm đầu tiên công bố một kỹ thuật như vậy là của H. W. Lawson, Jr. [*ACM National Conference Digest* (Syracuse, N.Y.: 1962)]. Thế nhưng vào năm 1965, một kỹ thuật tài tình để đạt được hiệu quả của các Thuật toán B và C, chỉ sử dụng hai trường liên kết cùng với việc lưu trữ tuần tự Bảng Dữ liệu, mà không làm giảm tốc độ quá nhiều, đã được giới thiệu bởi David Dahm; xem các bài tập từ 12 đến 14.

## BÀI TẬP

**1.** $[00]$ Xét các cấu hình dữ liệu COBOL như những cấu trúc cây, các mục dữ liệu được liệt kê bởi một lập trình viên COBOL nằm theo thứ tự trước (preorder), thứ tự sau (postorder), hay không theo thứ tự nào trong hai thứ tự đó?

**2.** $[10]$ Hãy bình luận về thời gian chạy của Thuật toán A.

**3.** $[22]$ Ngôn ngữ PL/I chấp nhận các cấu trúc dữ liệu giống như trong COBOL, ngoại trừ việc bất kỳ dãy số mức nào cũng đều khả dĩ. Chẳng hạn, dãy

$$
\begin{array}{l@{\qquad}c@{\qquad}l}
\mathtt{1\ \ A} & & \mathtt{1\ \ A} \\
\mathtt{\ \ \ 3\ \ B} & & \mathtt{\ \ \ 2\ \ B} \\
\mathtt{\ \ \ \ \ \ 5\ \ C} & \text{tương đương với} & \mathtt{\ \ \ \ \ \ 3\ \ C} \\
\mathtt{\ \ \ \ \ \ 4\ \ D} & & \mathtt{\ \ \ \ \ \ 3\ \ D} \\
\mathtt{\ \ \ 2\ \ E} & & \mathtt{\ \ \ 2\ \ E}
\end{array}
$$

Nhìn chung, quy tắc (a) được sửa đổi thành: "Các mục của một nhóm phải có một dãy các số mức không tăng, tất cả đều lớn hơn số mức của tên nhóm." Những sửa đổi nào đối với Thuật toán A sẽ chuyển nó từ quy ước COBOL sang quy ước PL/I này?

**► 4.** $[26]$ Thuật toán A không phát hiện ra lỗi nếu một lập trình viên COBOL vi phạm quy tắc (c) đã nêu trong bài. Cần phải sửa đổi Thuật toán A như thế nào để chỉ những cấu trúc dữ liệu thỏa mãn quy tắc (c) mới được chấp nhận?

**5.** $[20]$ Trên thực tế, Thuật toán B có thể được cung cấp một danh sách liên kết gồm các tham chiếu Bảng Ký hiệu làm đầu vào, thay vì thứ mà chúng ta đã gọi là "$P_0, P_1, \dots, P_n$." Gọi $\mathtt{T}$ là một biến con trỏ sao cho

$$
\mathtt{INFO(T)} \equiv P_0, \quad \mathtt{INFO(RLINK(T))} \equiv P_1, \quad \dots, \quad \mathtt{INFO}(\mathtt{RLINK}^{[n]}(\mathtt{T})) \equiv P_n, \quad \mathtt{RLINK}^{[n+1]}(\mathtt{T}) = \Lambda.
$$

Hãy chỉ ra cách sửa đổi Thuật toán B sao cho nó sử dụng một danh sách liên kết như vậy làm đầu vào.

**6.** $[23]$ Ngôn ngữ PL/I chấp nhận các cấu trúc dữ liệu rất giống trong COBOL, nhưng không đặt ra hạn chế của quy tắc (c); thay vào đó, chúng ta có quy tắc rằng một tham chiếu có định danh phụ (3) là không nhập nhằng nếu nó thể hiện định danh phụ "đầy đủ" — tức là, nếu $A_{j+1}$ là

<!-- [Vol. 1 | Book Page 434 | PDF Page 450] -->

nút cha của $A_j$ với mọi $0 \le j < n$, và nếu $A_n$ không có nút cha. Quy tắc (c) lúc này được làm yếu đi thành điều kiện đơn giản là không có hai mục nào của cùng một nhóm được phép có cùng tên. Mục "`CC`" thứ hai trong (2) sẽ được tham chiếu tới là "`CC OF AA`" mà không có sự nhập nhằng nào; ba mục dữ liệu

$$
\begin{array}{l}
\mathtt{1\ \ A} \\
\mathtt{\ \ \ 2\ \ A} \\
\mathtt{\ \ \ \ \ \ 3\ \ A}
\end{array}
$$

sẽ được tham chiếu tới là "`A`", "`A OF A`", "`A OF A OF A`" xét theo quy ước PL/I vừa nêu. (*Lưu ý:* Thực ra từ "`OF`" được thay bằng một dấu chấm trong PL/I, và thứ tự bị đảo ngược lại; "`CC OF AA`" thực sự được viết là "`AA.CC`" trong PL/I, nhưng điều này không quan trọng đối với mục đích của bài tập hiện tại.) Hãy chỉ ra cách sửa đổi Thuật toán B sao cho nó tuân theo quy ước PL/I.

**7.** $[15]$ Cho trước các cấu trúc dữ liệu trong (1), câu lệnh COBOL "`MOVE CORRESPONDING SALES TO PURCHASES`" có ý nghĩa là gì?

**8.** $[10]$ Trong những hoàn cảnh nào thì "`MOVE CORRESPONDING` $\alpha$ `TO` $\beta$" hoàn toàn giống hệt như "`MOVE` $\alpha$ `TO` $\beta$", theo định nghĩa trong bài?

**9.** $[M23]$ Chứng minh rằng Thuật toán C là đúng đắn.

**10.** $[23]$ (a) Làm thế nào có thể thực hiện phép kiểm tra "$\mathtt{NAME(S)} = P_k$" trong bước B6 nếu không có liên kết `NAME` trong các nút của Bảng Dữ liệu? (b) Làm thế nào có thể thực hiện phép kiểm tra "$\mathtt{NAME(P)} = \mathtt{NAME(Q)}$" trong bước C3 nếu không có liên kết `NAME` trong các mục của Bảng Dữ liệu? (Giả sử rằng tất cả các liên kết khác đều hiện diện như trong bài.)

**► 11.** $[23]$ Những liên kết bổ sung nào hoặc những thay đổi nào trong chiến lược của các thuật toán trong bài có thể làm cho Thuật toán B hoặc Thuật toán C chạy nhanh hơn?

**12.** $[25]$ (D. M. Dahm.) Hãy xét việc biểu diễn Bảng Dữ liệu trong các ô nhớ tuần tự chỉ với hai liên kết cho mỗi mục:

`PREV` (như trong bài);
`SCOPE` (một liên kết trỏ tới mục sơ cấp cuối cùng trong nhóm này).

Chúng ta có $\mathtt{SCOPE(P)} = \mathtt{P}$ khi và chỉ khi $\mathtt{NODE(P)}$ biểu diễn một mục sơ cấp. Chẳng hạn, Bảng Dữ liệu của (5) sẽ được thay thế bởi

$$
\begin{array}{r@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c}
& \mathtt{PREV} & \mathtt{SCOPE} & & \mathtt{PREV} & \mathtt{SCOPE} & & \mathtt{PREV} & \mathtt{SCOPE} \\[2pt]
\text{A1:} & \Lambda & \text{G4} & \text{F3:} & \Lambda & \text{G4} & \text{B5:} & \text{B3} & \text{B5} \\
\text{B3:} & \Lambda & \text{D7} & \text{G4:} & \Lambda & \text{G4} & \text{C5:} & \text{C7} & \text{G9} \\
\text{C7:} & \Lambda & \text{C7} & \text{H1:} & \Lambda & \text{G9} & \text{E9:} & \text{E3} & \text{E9} \\
\text{D7:} & \Lambda & \text{D7} & \text{F5:} & \text{F3} & \text{G8} & \text{D9:} & \text{D7} & \text{D9} \\
\text{E3:} & \Lambda & \text{E3} & \text{G8:} & \text{G4} & \text{G8} & \text{G9:} & \text{G8} & \text{G9}
\end{array}
$$

(Hãy so sánh với (5) của Mục 2.3.3.) Lưu ý rằng $\mathtt{NODE(P)}$ là một phần của cây nằm bên dưới $\mathtt{NODE(Q)}$ khi và chỉ khi $\mathtt{Q} < \mathtt{P} \le \mathtt{SCOPE(Q)}$. Hãy thiết kế một thuật toán thực hiện chức năng của Thuật toán B khi Bảng Dữ liệu có định dạng này.

**► 13.** $[24]$ Hãy đưa ra một thuật toán thay thế cho Thuật toán A khi Bảng Dữ liệu cần có định dạng như hiển thị trong bài tập 12.

**► 14.** $[28]$ Hãy đưa ra một thuật toán thay thế cho Thuật toán C khi Bảng Dữ liệu có định dạng như hiển thị trong bài tập 12.

**15.** $[25]$ (David S. Wise.) Hãy phát biểu lại Thuật toán A sao cho không cần dùng thêm bộ nhớ phụ cho ngăn xếp. [*Gợi ý:* Các trường `SIB` của tất cả các nút được trỏ tới bởi ngăn xếp đều bằng $\Lambda$ trong cách phát biểu hiện tại.]
