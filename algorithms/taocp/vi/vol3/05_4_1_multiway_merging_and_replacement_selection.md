<!-- [Vol. 3 | Book Page 248 | PDF Page 259] -->

# 5.4. SẮP XẾP NGOÀI

BÂY GIỜ ĐÃ ĐẾN LÚC chúng ta nghiên cứu những bài toán thú vị nảy sinh khi số lượng bản ghi cần sắp xếp lớn hơn mức mà máy tính có thể chứa trong bộ nhớ trong tốc độ cao của nó. Sắp xếp ngoài (external sorting) khác khá xa so với sắp xếp trong (internal sorting), mặc dù bài toán trong cả hai trường hợp đều là sắp xếp một tệp cho trước theo thứ tự không giảm, bởi vì việc truy cập lưu trữ hiệu quả trên các tệp ngoài bị hạn chế khá nghiêm ngặt. Các cấu trúc dữ liệu phải được bố trí sao cho những thiết bị bộ nhớ ngoại vi tương đối chậm (băng từ, đĩa từ, trống từ, v.v.) có thể nhanh chóng đáp ứng các yêu cầu của thuật toán sắp xếp. Do đó, hầu hết các kỹ thuật sắp xếp trong mà chúng ta đã nghiên cứu (chèn, đổi chỗ, lựa chọn) hầu như đều vô dụng đối với sắp xếp ngoài, và cần phải xem xét lại toàn bộ vấn đề.

Giả sử, chẳng hạn, rằng chúng ta cần sắp xếp một tệp gồm năm triệu bản ghi $R_1\,R_2\dots R_{5000000}$, và mỗi bản ghi $R_i$ dài $20$ từ máy (mặc dù các khóa $K_i$ không nhất thiết phải dài đến vậy). Nếu chỉ một triệu trong số các bản ghi này có thể nằm vừa trong bộ nhớ trong của máy tính tại một thời điểm, thì chúng ta phải làm gì?

Một giải pháp khá hiển nhiên là bắt đầu bằng cách sắp xếp từng tệp con trong số năm tệp con $R_1\dots R_{1000000}$, $R_{1000001}\dots R_{2000000}$, $\dots$, $R_{4000001}\dots R_{5000000}$ một cách độc lập, sau đó trộn các tệp con thu được lại với nhau. May mắn thay, quá trình trộn chỉ sử dụng các cấu trúc dữ liệu rất đơn giản, cụ thể là các danh sách tuyến tính được duyệt theo kiểu tuần tự giống như ngăn xếp hoặc hàng đợi; do đó việc trộn có thể được thực hiện không mấy khó khăn trên cả những thiết bị bộ nhớ ngoài rẻ tiền nhất.

Quá trình vừa mô tả — sắp xếp trong theo sau bởi trộn ngoài — được sử dụng rất phổ biến, và chúng ta sẽ dành phần lớn nghiên cứu của mình về sắp xếp ngoài cho các biến thể xoay quanh chủ đề này.

Các dãy bản ghi tăng dần được tạo ra bởi giai đoạn sắp xếp trong ban đầu thường được gọi là các *chuỗi* (strings) trong các tài liệu đã xuất bản về sắp xếp; thuật ngữ này khá phổ biến, nhưng đáng tiếc nó lại xung đột với cách dùng thậm chí còn phổ biến hơn nữa trong các nhánh khác của khoa học máy tính, nơi "chuỗi" (hay xâu) là các dãy ký hiệu *tùy ý*. Nghiên cứu của chúng ta về các hoán vị đã mang lại cho chúng ta một cái tên hoàn toàn tốt đẹp cho các đoạn đã được sắp xếp của một tệp, vốn theo quy ước được gọi là các mạch tăng (ascending runs) hoặc đơn giản là các *mạch* (runs). Vì vậy chúng ta sẽ nhất quán sử dụng từ "mạch" (run) để mô tả các phần đã được sắp xếp của một tệp. Bằng cách này, ta có thể phân biệt giữa "các chuỗi của các mạch" và "các mạch của các chuỗi" mà không sợ nhập nhằng. (Tất nhiên, "các lần chạy (runs) của một chương trình" lại mang một ý nghĩa khác nữa; chúng ta không thể cầu toàn mọi thứ được.)

Trước hết chúng ta hãy xét quá trình sắp xếp ngoài khi *băng từ* (magnetic tapes) được sử dụng làm bộ nhớ phụ. Có lẽ cách đơn giản và hấp dẫn nhất để trộn bằng băng từ là *phép trộn hai đường cân bằng* (balanced two-way merge) tuân theo ý tưởng trung tâm đã được sử dụng trong các Thuật toán 5.2.4N, S, và L. Chúng ta sử dụng bốn "băng làm việc" trong quá trình này. Trong giai đoạn đầu tiên, các mạch tăng được tạo ra bởi sắp xếp trong được đặt luân phiên lên Băng 1 và Băng 2, cho đến khi hết dữ liệu đầu vào. Sau đó Băng 1 và Băng 2 được tua lại về đầu, và ta trộn các mạch từ hai băng này, thu được những mạch mới dài gấp đôi các mạch ban đầu; các mạch mới được ghi luân phiên lên Băng 3 và Băng 4 ngay khi chúng đang được hình thành. (Nếu Băng 1 chứa nhiều hơn Băng 2 một mạch, một mạch "giả" — dummy run — phụ có độ dài $0$ được

<!-- [Vol. 3 | Book Page 249 | PDF Page 260] -->
giả sử là có mặt trên Băng 2.) Sau đó tất cả các băng đều được tua lại, và nội dung của Băng 3 cùng Băng 4 được trộn thành các mạch có độ dài gấp bốn lần, ghi luân phiên lên Băng 1 và Băng 2. Quá trình cứ thế tiếp diễn, mỗi lần lại nhân đôi độ dài của các mạch, cho đến khi chỉ còn lại một mạch duy nhất (chính là toàn bộ tệp đã được sắp xếp). Nếu có $S$ mạch được tạo ra trong giai đoạn sắp xếp trong, và nếu $2^{k-1} < S \le 2^k$, thì thủ tục trộn hai đường cân bằng này thực hiện đúng $k = \lceil \lg S \rceil$ lượt trộn qua toàn bộ dữ liệu.

Ví dụ, trong tình huống ở trên khi cần sắp xếp $5000000$ bản ghi với dung lượng bộ nhớ trong là $1000000$, ta có $S = 5$. Giai đoạn phân phối ban đầu của quá trình sắp xếp đặt năm mạch lên băng như sau:
$$\begin{aligned}
\text{Băng 1} \qquad & R_1\dots R_{1000000};\; R_{2000001}\dots R_{3000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Băng 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Băng 3} \qquad & \text{(trống)} \\
\text{Băng 4} \qquad & \text{(trống)}
\end{aligned} \tag{1}$$
Lượt trộn đầu tiên sau đó tạo ra các mạch dài hơn trên Băng 3 và Băng 4, khi nó đọc Băng 1 và Băng 2, như sau:
$$\begin{aligned}
\text{Băng 3} \qquad & R_1\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Băng 4} \qquad & R_{2000001}\dots R_{4000000}.
\end{aligned} \tag{2}$$
(Một mạch giả đã được ngầm thêm vào ở cuối Băng 2, sao cho mạch cuối cùng $R_{4000001}\dots R_{5000000}$ trên Băng 1 chỉ đơn thuần được sao chép sang Băng 3.) Sau khi tất cả các băng được tua lại, lượt tiếp theo qua dữ liệu tạo ra
$$\begin{aligned}
\text{Băng 1} \qquad & R_1\dots R_{4000000}. \\
\text{Băng 2} \qquad & R_{4000001}\dots R_{5000000}.
\end{aligned} \tag{3}$$
(Một lần nữa, mạch $R_{4000001}\dots R_{5000000}$ đó chỉ đơn giản được sao chép sang; nhưng nếu chúng ta bắt đầu với $8000000$ bản ghi, thì Băng 2 sẽ chứa $R_{4000001}\dots R_{8000000}$ tại thời điểm này.) Cuối cùng, sau một đợt tua lại nữa, $R_1\dots R_{5000000}$ được tạo ra trên Băng 3, và việc sắp xếp hoàn tất.

Trộn cân bằng có thể dễ dàng được tổng quát hóa cho trường hợp có $T$ băng, với bất kỳ $T \ge 3$ nào. Hãy chọn một số $P$ bất kỳ với $1 \le P < T$, và chia $T$ băng thành hai "dãy" (banks), với $P$ băng ở dãy bên trái và $T - P$ băng ở dãy bên phải. Phân phối các mạch ban đầu càng đều càng tốt lên $P$ băng ở dãy bên trái; sau đó thực hiện một phép trộn $P$ đường từ trái sang phải, theo sau bởi một phép trộn $(T - P)$ đường từ phải sang trái, v.v., cho đến khi việc sắp xếp hoàn tất. Lựa chọn tốt nhất cho $P$ thường hóa ra là $\lceil T/2 \rceil$ (xem các bài tập 3 và 4).

Trộn hai đường cân bằng là trường hợp đặc biệt $T = 4$, $P = 2$. Chúng ta hãy xét lại ví dụ ở trên khi sử dụng nhiều băng hơn, lấy $T = 6$ và $P = 3$. Phép phân phối ban đầu bây giờ cho ta
$$\begin{aligned}
\text{Băng 1} \qquad & R_1\dots R_{1000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Băng 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Băng 3} \qquad & R_{2000001}\dots R_{3000000}.
\end{aligned} \tag{4}$$

<!-- [Vol. 3 | Book Page 250 | PDF Page 261] -->
Và lượt trộn đầu tiên tạo ra
$$\begin{aligned}
\text{Băng 4} \qquad & R_1\dots R_{3000000}. \\
\text{Băng 5} \qquad & R_{3000001}\dots R_{5000000}. \\
\text{Băng 6} \qquad & \text{(trống)}
\end{aligned} \tag{5}$$
(Một mạch giả đã được giả định trên Băng 3.) Lượt trộn thứ hai hoàn thành công việc, đặt $R_1\dots R_{5000000}$ lên Băng 1. Trong trường hợp đặc biệt này, $T = 6$ về cơ bản giống hệt như $T = 5$, bởi vì băng thứ sáu chỉ được sử dụng khi $S \ge 7$.

Trộn ba đường đòi hỏi nhiều xử lý trên máy tính hơn so với trộn hai đường; nhưng chi phí này nhìn chung là không đáng kể khi so với chi phí đọc, ghi, và tua lại các băng từ. Chúng ta có thể thu được một ước lượng khá tốt cho thời gian chạy bằng cách chỉ xét đến lượng chuyển động của băng. Ví dụ trong (4) và (5) chỉ đòi hỏi hai lượt qua dữ liệu, so với ba lượt khi $T = 4$, vì vậy việc trộn chỉ mất thời gian bằng khoảng hai phần ba khi $T = 6$.

Trộn cân bằng khá đơn giản, nhưng nếu quan sát kỹ hơn, chúng ta sẽ nhận thấy ngay rằng đó không phải là cách *tốt nhất* để xử lý các trường hợp cụ thể được xét ở trên. Thay vì đi từ (1) sang (2) và tua lại tất cả các băng, lẽ ra chúng ta nên dừng lượt trộn đầu tiên sau khi Băng 3 và Băng 4 lần lượt chứa $R_1\dots R_{2000000}$ và $R_{2000001}\dots R_{4000000}$, với Băng 1 đang ở tư thế sẵn sàng để đọc các bản ghi $R_{4000001}\dots R_{5000000}$. Khi đó các Băng 2, 3, 4 có thể được tua lại và ta có thể hoàn tất việc sắp xếp bằng cách thực hiện một phép trộn ba đường lên Băng 2. Tổng số bản ghi được đọc từ băng trong thủ tục này sẽ chỉ là $4000000 + 5000000 = 9000000$, so với $5000000 + 5000000 + 5000000 = 15{,}000{,}000$ trong sơ đồ cân bằng. Một chiếc máy tính thông minh sẽ có thể tự tính ra điều này!

Thật vậy, khi có năm mạch và bốn băng, chúng ta thậm chí còn có thể làm tốt hơn nữa bằng cách phân phối chúng như sau:
$$\begin{aligned}
\text{Băng 1} \qquad & R_1\dots R_{1000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Băng 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Băng 3} \qquad & R_{2000001}\dots R_{3000000}. \\
\text{Băng 4} \qquad & \text{(trống)}
\end{aligned}$$
Khi đó, một phép trộn ba đường sang Băng 4, theo sau bởi việc tua lại Băng 3 và Băng 4, rồi theo sau bởi một phép trộn ba đường sang Băng 3, sẽ hoàn tất việc sắp xếp với chỉ $3000000 + 5000000 = 8000000$ bản ghi được đọc.

Và tất nhiên, nếu có sáu băng thì chúng ta có thể đặt các mạch ban đầu lên các Băng từ 1 đến 5 và hoàn tất việc sắp xếp chỉ trong một lượt bằng cách thực hiện một phép trộn năm đường sang Băng 6. Những xem xét này cho thấy rằng trộn cân bằng đơn giản chưa phải là tốt nhất, và thật thú vị khi tìm kiếm các mẫu trộn cải tiến.

Các phần tiếp theo của chương này sẽ khảo sát sâu hơn về sắp xếp ngoài. Trong Mục 5.4.1, chúng ta sẽ xem xét giai đoạn sắp xếp trong nhằm tạo ra các mạch ban đầu; đặc biệt đáng chú ý là kỹ thuật "lựa chọn thay thế" (replacement selection), tận dụng thứ tự sẵn có trong hầu hết dữ liệu để tạo ra những mạch ban đầu dài vượt quá dung lượng bộ nhớ trong một lượng đáng kể. Mục 5.4.1 cũng thảo luận về một cấu trúc dữ liệu thích hợp cho việc trộn nhiều đường.

<!-- [Vol. 3 | Book Page 251 | PDF Page 262] -->
Các mẫu trộn quan trọng nhất được thảo luận trong các Mục từ 5.4.2 đến 5.4.5. Sẽ rất thuận tiện nếu giữ một quan niệm hơi ngây thơ một chút về sắp xếp băng từ khi chúng ta tìm hiểu các đặc trưng của những mẫu này, trước khi phải đối mặt với những thực tế khắc nghiệt của các ổ băng từ thực sự và dữ liệu thực sự cần sắp xếp. Chẳng hạn, ta có thể vô tư giả định (như đã làm ở trên) rằng các bản ghi đầu vào gốc xuất hiện một cách kỳ diệu trong giai đoạn phân phối ban đầu; trên thực tế, các bản ghi đầu vào này rất có thể đang chiếm giữ một trong những băng của chúng ta, và thậm chí chúng còn có thể lấp đầy vài cuộn băng vì băng từ không có độ dài vô hạn! Tốt nhất là nên tạm gác lại những cân nhắc trần tục như vậy cho đến sau khi đã nắm vững sự hiểu biết học thuật về các mẫu trộn cổ điển. Sau đó, Mục 5.4.6 sẽ đưa cuộc thảo luận trở về với thực tế bằng cách bàn về những ràng buộc ngoài đời thực có ảnh hưởng mạnh mẽ đến việc lựa chọn một mẫu trộn. Mục 5.4.6 so sánh các mẫu trộn cơ bản của các Mục từ 5.4.2 đến 5.4.5, sử dụng nhiều giả định đa dạng phát sinh trong thực tiễn.

Một số cách tiếp cận khác đối với sắp xếp ngoài, *không* dựa trên việc trộn, được thảo luận trong các Mục 5.4.7 và 5.4.8. Cuối cùng, Mục 5.4.9 hoàn tất cuộc khảo sát của chúng ta về sắp xếp ngoài bằng cách giải quyết bài toán quan trọng về sắp xếp trên các bộ nhớ khối dung lượng lớn như đĩa từ và trống từ.

Khi cuốn sách này được viết lần đầu tiên, băng từ có rất nhiều còn ổ đĩa thì đắt đỏ. Nhưng đĩa từ đã trở nên tốt hơn gấp bội trong suốt những năm 1980, và đến cuối những năm 1990 chúng đã gần như thay thế hoàn toàn các thiết bị băng từ trên hầu hết các hệ thống máy tính của thế giới. Do đó, chủ đề từng một thời sống còn về các mẫu trộn băng từ nay chỉ còn mang ý nghĩa hạn chế đối với các nhu cầu hiện tại.

Tuy nhiên, nhiều mẫu trong số đó lại vô cùng đẹp đẽ, và các thuật toán đi kèm phản ánh một số nghiên cứu xuất sắc nhất từng được thực hiện trong khoa học máy tính vào những năm tháng đầu đời của nó; các kỹ thuật này quả thực quá hay để có thể bị vứt bỏ phũ phàng vào đống rác của lịch sử. Thật vậy, cách thức mà các phương pháp này hòa quyện lý thuyết với thực hành mang tính giáo dục đặc biệt sâu sắc. Vì thế, các mẫu trộn vẫn được thảo luận cẩn thận và đầy đủ dưới đây, trong cái có thể là màn trình diễn hoành tráng cuối cùng của chúng trước khi đón nhận lời chào hạ màn vĩnh viễn.

> *Với tất cả những gì chúng ta biết hiện nay,*
> *các kỹ thuật này hoàn toàn có thể trở nên sống còn một lần nữa.*
> — PAVEL CURTIS (1997)

### BÀI TẬP

**1.** $[15]$ Nội dung chính văn gợi ý thực hiện sắp xếp trong trước, theo sau bởi trộn ngoài. Tại sao chúng ta không bỏ luôn giai đoạn sắp xếp trong, mà chỉ đơn giản trộn các bản ghi thành những mạch ngày càng dài hơn ngay từ đầu?

**2.** $[10]$ Trình tự nội dung của các băng sẽ như thế nào, tương tự như từ (1) đến (3), khi các bản ghi ví dụ $R_1\,R_2\dots R_{5000000}$ được sắp xếp bằng cách sử dụng phương pháp cân bằng $3$ băng với $P = 2$? Hãy so sánh kết quả này với phép trộn $4$ băng; có bao nhiêu lượt được thực hiện qua toàn bộ dữ liệu, sau lần phân phối các mạch ban đầu?

**3.** $[20]$ Chỉ ra rằng phép trộn cân bằng $(P, T - P)$ đường được áp dụng cho $S$ mạch ban đầu mất $2k$ lượt, khi $P^k(T - P)^{k-1} < S \le P^k(T - P)^k$; và mất $2k + 1$ lượt, khi $P^k(T - P)^k < S \le P^{k+1}(T - P)^k$.

Hãy đưa ra các công thức đơn giản cho (a) số lượt chính xác, như một hàm của $S$, khi $T = 2P$; và (b) số lượt xấp xỉ, khi $S \to \infty$, với $P$ và $T$ tổng quát.

**4.** $[HM15]$ Giá trị nào của $P$, với $1 \le P < T$, làm cho $P(T - P)$ đạt cực đại?

<!-- [Vol. 3 | Book Page 252 | PDF Page 263] -->

## 5.4.1. Trộn nhiều đường và Lựa chọn thay thế

Trong Mục 5.2.4, chúng ta đã nghiên cứu các phương pháp sắp xếp trong dựa trên trộn hai đường, tức quá trình kết hợp hai dãy có thứ tự thành một dãy có thứ tự duy nhất. Không khó để mở rộng khái niệm này thành trộn $P$ đường ($P$-way merging), trong đó $P$ mạch đầu vào được kết hợp thành một mạch đầu ra duy nhất.

Hãy giả sử rằng chúng ta đã được cho trước $P$ mạch tăng, tức là các dãy bản ghi có khóa theo thứ tự không giảm. Cách hiển nhiên để trộn chúng là nhìn vào bản ghi đầu tiên của mỗi mạch và chọn ra bản ghi có khóa nhỏ nhất; bản ghi này được chuyển sang đầu ra và bị loại bỏ khỏi đầu vào, rồi quá trình được lặp lại. Tại bất kỳ thời điểm nào, ta chỉ cần nhìn vào $P$ khóa (mỗi khóa từ một mạch đầu vào) và chọn ra khóa nhỏ nhất. Nếu có từ hai khóa trở lên cùng nhỏ nhất, một khóa bất kỳ trong số đó sẽ được chọn.

Khi $P$ không quá lớn, sẽ rất thuận tiện nếu thực hiện việc lựa chọn này bằng cách đơn giản làm $P - 1$ phép so sánh để tìm khóa nhỏ nhất trong các khóa hiện tại. Nhưng khi $P$ từ khoảng $8$ trở lên, ta có thể tiết kiệm công sức bằng cách sử dụng một *cây lựa chọn* (selection tree) như đã mô tả trong Mục 5.2.3; khi đó mỗi lần chỉ cần khoảng $\lg P$ phép so sánh, một khi cây đã được thiết lập xong.

Ví dụ, hãy xét trường hợp trộn bốn đường, với một cây lựa chọn hai mức:

$$\begin{array}{l@{\qquad}r}
\textit{Bước 1.} & 087 \left\{ \begin{array}{l} 087 \left\{ \begin{array}{l} 087\;503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 154 \left\{ \begin{array}{l} 154\;426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[24pt]
\textit{Bước 2.} & 087\;154 \left\{ \begin{array}{l} 170 \left\{ \begin{array}{l} 503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 154 \left\{ \begin{array}{l} 154\;426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[24pt]
\textit{Bước 3.} & 087\;154\;170 \left\{ \begin{array}{l} 170 \left\{ \begin{array}{l} 503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 426 \left\{ \begin{array}{l} 426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[14pt]
\quad \vdots & \\[6pt]
\textit{Bước 9.} & 087\;154\;170\;426\;503\;612\;653\;908\;\infty \left\{ \begin{array}{l} \infty \left\{ \begin{array}{l} \infty \\ \infty \end{array} \right. \\[8pt] \infty \left\{ \begin{array}{l} \infty \\ \infty \end{array} \right. \end{array} \right.
\end{array}$$

Một khóa phụ "$\infty$" đã được đặt ở cuối mỗi mạch trong ví dụ này, để quá trình trộn kết thúc một cách êm đẹp. Vì trộn ngoài nhìn chung xử lý các mạch rất dài, nên việc thêm các bản ghi có khóa $\infty$ không làm tăng đáng kể độ dài của dữ liệu hay khối lượng công việc liên quan đến việc trộn, và những bản ghi lính canh (sentinel records) như vậy thường đóng vai trò như một cách hữu ích để phân định ranh giới các mạch trên một tệp.

<!-- [Vol. 3 | Book Page 253 | PDF Page 264] -->

![Hình 62. Một giải đấu để chọn khóa nhỏ nhất, sử dụng một cây nhị phân hoàn chỉnh có các nút được đánh số từ 1 đến 23](../../assets/vol3/fig_5_4_1_fig62.png)

**Hình 62.** Một giải đấu để chọn khóa nhỏ nhất, sử dụng một cây nhị phân hoàn chỉnh có các nút được đánh số từ $1$ đến $23$.

Mỗi bước sau bước đầu tiên trong quá trình này bao gồm việc thay thế phần tử nhỏ nhất bằng phần tử kế tiếp trong mạch của nó, và thay đổi đường đi tương ứng trong cây lựa chọn. Như vậy, ba vị trí của cây chứa $087$ ở Bước 1 được thay đổi ở Bước 2; ba vị trí chứa $154$ ở Bước 2 được thay đổi ở Bước 3; và cứ thế tiếp tục. Quá trình thay thế một khóa bằng một khóa khác trong cây lựa chọn được gọi là *lựa chọn thay thế* (replacement selection).

Chúng ta có thể nhìn nhận phép trộn bốn đường này theo nhiều cách. Từ một góc độ, nó tương đương với ba phép trộn hai đường được thực hiện đồng thời như các đồng thường trình (coroutines); mỗi nút trong cây lựa chọn đại diện cho một trong các dãy tham gia vào các quá trình trộn đồng thời. Cây lựa chọn về bản chất cũng đang hoạt động như một hàng đợi ưu tiên (priority queue), với nguyên tắc nhỏ-nhất-vào-ra-trước (smallest-in-first-out).

Giống như trong Mục 5.2.3, chúng ta có thể cài đặt hàng đợi ưu tiên bằng cách sử dụng một đống (heap) thay vì một cây lựa chọn. (Tất nhiên, đống sẽ được bố trí sao cho phần tử *nhỏ nhất* xuất hiện ở đỉnh, thay vì phần tử lớn nhất, đảo ngược thứ tự của phương trình 5.2.3–(3).) Vì một đống không có kích thước cố định, nên nhờ đó ta có thể tránh được việc sử dụng các khóa $\infty$; quá trình trộn sẽ hoàn tất khi đống trở nên rỗng. Mặt khác, các ứng dụng sắp xếp ngoài thường xử lý các bản ghi và khóa tương đối dài, do đó đống được lấp đầy bởi các con trỏ trỏ tới các khóa thay vì bản thân các khóa; chúng ta sẽ thấy dưới đây rằng các cây lựa chọn có thể được biểu diễn bằng các con trỏ theo một cách thuận tiện đến mức chúng có lẽ ưu việt hơn hẳn so với đống trong tình huống này.

**Cây của những kẻ thua cuộc (Tree of losers).** Hình 62 cho thấy cây nhị phân hoàn chỉnh có $12$ nút ngoài (hình chữ nhật) và $11$ nút trong (hình tròn). Các nút ngoài đã được điền các khóa, và các nút trong đã được điền những "người thắng cuộc", nếu coi cây như một giải đấu để chọn ra khóa nhỏ nhất. Các con số nhỏ hơn nằm phía trên mỗi nút thể hiện cách truyền thống để cấp phát các vị trí lưu trữ liên tiếp cho các cây nhị phân hoàn chỉnh.

<!-- [Vol. 3 | Book Page 254 | PDF Page 265] -->

![Hình 63. Cùng giải đấu như Hình 62, nhưng hiển thị những kẻ thua cuộc thay vì những người thắng cuộc; nhà vô địch xuất hiện ở trên cùng](../../assets/vol3/fig_5_4_1_fig63.png)

**Hình 63.** Cùng giải đấu như Hình 62, nhưng hiển thị những kẻ thua cuộc thay vì những người thắng cuộc; nhà vô địch xuất hiện ở trên cùng.

Khi khóa nhỏ nhất, $061$, sắp được thay thế bởi một khóa khác trong cây lựa chọn của Hình 62, chúng ta sẽ phải nhìn vào các khóa $512$, $087$, và $154$, mà không cần nhìn vào bất kỳ khóa hiện có nào khác, để xác định trạng thái mới của cây lựa chọn. Nếu coi cây như một giải đấu, thì ba khóa này chính là những kẻ thua cuộc trong các trận đấu mà $061$ đã tham gia. Điều này gợi ý rằng *kẻ thua cuộc* (loser) của một trận đấu thực sự nên được lưu trữ trong mỗi nút trong của cây, thay vì người thắng cuộc; khi đó thông tin cần thiết để cập nhật cây sẽ luôn có sẵn ngay lập tức.

Hình 63 cho thấy cùng cây đó như Hình 62, nhưng với những kẻ thua cuộc được biểu diễn thay vì những người thắng cuộc. Một nút phụ mang số $0$ đã được gắn thêm vào đỉnh trên cùng của cây, để chỉ nhà vô địch của giải đấu. Mỗi khóa ngoại trừ nhà vô địch đều là kẻ thua cuộc đúng một lần (xem Mục 5.3.3), vì vậy mỗi khóa xuất hiện đúng một lần ở một nút ngoài và một lần ở một nút trong.

Trong thực tế, các nút ngoài ở đáy của Hình 63 sẽ biểu diễn các bản ghi khá dài được lưu trữ trong bộ nhớ máy tính, còn các nút trong sẽ biểu diễn các con trỏ trỏ tới những bản ghi đó. Lưu ý rằng việc trộn $P$ đường đòi hỏi đúng $P$ nút ngoài và $P$ nút trong, mỗi loại nằm ở các vị trí liên tiếp nhau trong bộ nhớ, do đó một số phương pháp cấp phát lưu trữ hiệu quả tự khắc gợi mở ra. Không khó để thấy cách sử dụng một cây định hướng kẻ thua cuộc cho việc lựa chọn thay thế; chúng ta sẽ thảo luận chi tiết ở phần sau.

**Tạo các mạch ban đầu bằng lựa chọn thay thế.** Kỹ thuật lựa chọn thay thế cũng có thể được sử dụng trong giai đoạn *đầu tiên* của sắp xếp ngoài, nếu về cơ bản chúng ta thực hiện một phép trộn $P$ đường của dữ liệu đầu vào với chính nó! Trong trường hợp này, ta lấy $P$ khá lớn, sao cho bộ nhớ trong về cơ bản được lấp đầy. Khi một bản ghi được xuất ra, nó được thay thế bởi bản ghi tiếp theo từ đầu vào. Nếu bản ghi mới có khóa nhỏ hơn khóa của bản ghi vừa được xuất ra, ta không thể đưa nó vào mạch hiện tại; nhưng

<!-- [Vol. 3 | Book Page 255 | PDF Page 266] -->

**Bảng 1**
VÍ DỤ VỀ LỰA CHỌN THAY THẾ BỐN ĐƯỜNG

| Nội dung bộ nhớ | | | | Đầu ra |
|---:|---:|---:|---:|:---:|
| 503 | 087 | 512 | 061 | 061 |
| 503 | 087 | 512 | 908 | 087 |
| 503 | 170 | 512 | 908 | 170 |
| 503 | 897 | 512 | 908 | 503 |
| (275) | 897 | 512 | 908 | 512 |
| (275) | 897 | 653 | 908 | 653 |
| (275) | 897 | (426) | 908 | 897 |
| (275) | (154) | (426) | 908 | 908 |
| (275) | (154) | (426) | (509) | (kết thúc mạch) |
| 275 | 154 | 426 | 509 | 154 |
| 275 | 612 | 426 | 509 | 275 |
| | | v.v. | | |

ngược lại, ta có thể đưa nó vào cây lựa chọn theo cách thông thường và nó sẽ tạo thành một phần của mạch hiện đang được sản sinh. Như vậy, mỗi mạch có thể chứa nhiều hơn $P$ bản ghi, mặc dù ta không bao giờ có quá $P$ bản ghi trong cây lựa chọn tại bất kỳ thời điểm nào. Bảng 1 minh họa quá trình này với $P = 4$; các con số đặt trong ngoặc đơn đang chờ để được đưa vào mạch kế tiếp.

Phương pháp quan trọng để tạo các mạch ban đầu này đã được mô tả lần đầu tiên bởi Harold H. Seward [Luận văn Thạc sĩ, Digital Computer Laboratory Report R-232 (Mass. Inst. of Technology, 1954), 29–30], người đã đưa ra lý do để tin rằng các mạch sẽ chứa nhiều hơn $1.5P$ bản ghi khi áp dụng cho dữ liệu ngẫu nhiên. A. I. Dumey cũng đã gợi ý ý tưởng này vào khoảng năm 1950 liên quan đến một thiết bị sắp xếp đặc biệt được lên kế hoạch bởi Engineering Research Associates, nhưng ông đã không công bố nó. Cái tên "lựa chọn thay thế" (replacement selecting) được đặt ra bởi E. H. Friend [*JACM* **3** (1956), 154], người đã nhận xét rằng "độ dài kỳ vọng của các dãy được tạo ra làm nản lòng việc thiết lập công thức, nhưng thực nghiệm gợi ý rằng $2P$ là một kỳ vọng hợp lý."

Một cách thông minh để chỉ ra rằng $2P$ thực sự là độ dài mạch kỳ vọng đã được khám phá bởi E. F. Moore, người đã ví tình huống này với một chiếc máy cày tuyết trên một đường đua hình tròn [*Bằng sáng chế Hoa Kỳ 2983904* (1961), cột 3–4]. Hãy xét tình huống được thể hiện trong Hình 64: Các bông tuyết đang rơi đều đặn xuống một con đường hình tròn, và một chiếc máy cày tuyết đơn độc đang liên tục dọn sạch tuyết. Một khi tuyết đã bị cày khỏi mặt đường, nó biến mất khỏi hệ thống. Các điểm trên mặt đường có thể được chỉ định bởi các số thực $x$, $0 \le x < 1$; một bông tuyết rơi xuống tại vị trí $x$ đại diện cho một bản ghi đầu vào có khóa là $x$, và chiếc máy cày tuyết đại diện cho đầu ra của lựa chọn thay thế. Tốc độ di chuyển trên mặt đất của máy cày tuyết tỷ lệ nghịch với chiều cao của lớp tuyết mà nó gặp phải, và tình huống được cân bằng hoàn hảo sao cho tổng lượng tuyết trên đường tại mọi thời điểm luôn bằng đúng $P$. Một mạch mới được hình thành ở đầu ra bất cứ khi nào máy cày đi qua điểm $0$.

Sau khi hệ thống này đã vận hành được một lúc, trực giác cho thấy rõ ràng rằng nó sẽ tiến tới một trạng thái ổn định mà trong đó máy cày tuyết chạy với tốc độ không đổi (do tính đối xứng tròn của đường đua). Điều này có nghĩa là lớp tuyết có

<!-- [Vol. 3 | Book Page 256 | PDF Page 267] -->

![Hình 64. Chiếc máy cày vĩnh cửu trên vòng quay không ngừng nghỉ của nó](../../assets/vol3/fig_5_4_1_fig64.png)

**Hình 64.** Chiếc máy cày vĩnh cửu trên vòng quay không ngừng nghỉ của nó.

chiều cao không đổi khi nó chạm trán máy cày, và chiều cao giảm dần một cách tuyến tính ở phía trước máy cày như được thể hiện trong Hình 65. Từ đó suy ra rằng thể tích tuyết được dọn sạch trong một vòng quay (tức là độ dài mạch) bằng gấp đôi lượng tuyết có mặt tại bất kỳ thời điểm nào (tức là $P$).

![Hình 65. Mặt cắt ngang, cho thấy chiều cao biến thiên của lớp tuyết ở phía trước máy cày khi hệ thống ở trạng thái ổn định](../../assets/vol3/fig_5_4_1_fig65.png)

**Hình 65.** Mặt cắt ngang, cho thấy chiều cao biến thiên của lớp tuyết ở phía trước máy cày khi hệ thống ở trạng thái ổn định.

Trong nhiều ứng dụng thương mại, dữ liệu đầu vào *không* hoàn toàn ngẫu nhiên; nó đã có sẵn một lượng thứ tự nhất định. Do đó các mạch được tạo ra bởi lựa chọn thay thế sẽ có xu hướng chứa thậm chí còn nhiều hơn $2P$ bản ghi. Chúng ta sẽ thấy rằng thời gian cần thiết cho sắp xếp trộn ngoài phần lớn được quyết định bởi số lượng mạch được tạo ra bởi giai đoạn phân phối ban đầu, vì vậy lựa chọn thay thế trở nên đặc biệt đáng giá; các kiểu sắp xếp trong khác sẽ tạo ra số mạch ban đầu nhiều gấp khoảng hai lần do những hạn chế về kích thước bộ nhớ.

Bây giờ chúng ta hãy xem xét chi tiết quá trình tạo các mạch ban đầu bằng lựa chọn thay thế. Thuật toán dưới đây là của John R. Walters, James Painter, và Martin Zalk, những người đã sử dụng nó trong một chương trình sắp xếp trộn cho máy Philco 2000 vào năm 1958. Nó kết hợp một cách khá hay để khởi tạo cây lựa chọn và để phân biệt các bản ghi thuộc về những mạch khác nhau, cũng như để đẩy nốt mạch cuối cùng ra ngoài, với logic tương đối đơn giản và đồng nhất. (Việc xử lý đúng đắn mạch cuối cùng được tạo ra bởi lựa chọn thay thế hóa ra lại hơi lắt léo một chút,

<!-- [Vol. 3 | Book Page 257 | PDF Page 268] -->

![Hình 66. Tạo các mạch ban đầu bằng lựa chọn thay thế](../../assets/vol3/fig_5_4_1_fig66.png)

**Hình 66.** Tạo các mạch ban đầu bằng lựa chọn thay thế.

và nó thường là một chướng ngại vật dễ gây vấp ngã cho các lập trình viên.) Ý tưởng chính là coi mỗi khóa như một cặp $(S, K)$, trong đó $K$ là khóa gốc và $S$ là số thứ tự mạch mà bản ghi này thuộc về. Khi các khóa mở rộng như vậy được sắp thứ tự từ điển, với $S$ là khóa chính và $K$ là khóa phụ, ta thu được dãy đầu ra do lựa chọn thay thế tạo nên.

Thuật toán dưới đây sử dụng một cấu trúc dữ liệu chứa $P$ nút để biểu diễn cây lựa chọn; nút thứ $j$ là $X[j]$ được giả sử chứa $c$ từ máy bắt đầu tại $\operatorname{LOC}(X[j]) = L_0 + cj$, với $0 \le j < P$, và nó biểu diễn cả nút trong số $j$ lẫn nút ngoài số $P + j$ trong Hình 63. Có một số trường được đặt tên trong mỗi nút:
$$\begin{aligned}
\texttt{KEY} &= \text{khóa được lưu trữ trong nút ngoài này;} \\
\texttt{RECORD} &= \text{bản ghi được lưu trữ trong nút ngoài này (bao gồm cả \texttt{KEY} như một trường con);} \\
\texttt{LOSER} &= \text{con trỏ trỏ tới "kẻ thua cuộc" được lưu trữ trong nút trong này;} \\
\texttt{RN} &= \text{số thứ tự mạch của bản ghi được trỏ tới bởi \texttt{LOSER};} \\
\texttt{PE} &= \text{con trỏ trỏ tới nút trong nằm ngay phía trên nút ngoài này trong cây;} \\
\texttt{PI} &= \text{con trỏ trỏ tới nút trong nằm ngay phía trên nút trong này trong cây.}
\end{aligned}$$
Ví dụ, khi $P = 12$, nút trong số $5$ và nút ngoài số $17$ của Hình 63 sẽ cùng được biểu diễn trong $X[5]$, bởi các trường $\texttt{KEY} = 170$, $\texttt{LOSER} = L_0 + 9c$ (địa chỉ của nút ngoài số $21$), $\texttt{PE} = L_0 + 8c$, $\texttt{PI} = L_0 + 2c$.

Các trường $\texttt{PE}$ và $\texttt{PI}$ có giá trị hằng, nên chúng không cần phải xuất hiện tường minh trong bộ nhớ; tuy nhiên, giai đoạn đầu tiên của sắp xếp ngoài đôi khi gặp khó khăn trong việc bắt kịp tốc độ của các thiết bị vào/ra (I/O), và có thể sẽ rất đáng giá nếu lưu trữ luôn những giá trị dư thừa này cùng với dữ liệu thay vì tính toán lại chúng mỗi lần.

**Thuật toán R** (*Lựa chọn thay thế — Replacement selection*). Thuật toán này đọc tuần tự các bản ghi từ một tệp đầu vào và ghi chúng tuần tự lên một tệp đầu ra, tạo ra $\texttt{RMAX}$ mạch có độ dài từ $P$ trở lên (ngoại trừ mạch cuối cùng). Có $P \ge 2$ nút, $X[0], \dots, X[P - 1]$, có các trường như đã mô tả ở trên.

- **R1.** [Khởi tạo.] Đặt $\texttt{RMAX} \leftarrow 0$, $\texttt{RC} \leftarrow 0$, $\texttt{LASTKEY} \leftarrow \infty$, $\texttt{Q} \leftarrow \operatorname{LOC}(X[0])$, và $\texttt{RQ} \leftarrow 0$. ($\texttt{RC}$ là số thứ tự của mạch hiện tại và $\texttt{LASTKEY}$ là khóa của

<!-- [Vol. 3 | Book Page 258 | PDF Page 269] -->
bản ghi vừa được xuất ra gần nhất. Giá trị thiết lập ban đầu của $\texttt{LASTKEY}$ phải lớn hơn bất kỳ khóa khả dĩ nào; xem bài tập 8.) Với $0 \le j < P$, thiết lập nội dung ban đầu của $X[j]$ như sau, khi $\texttt{J} = \operatorname{LOC}(X[j])$:
$$\begin{aligned}
\texttt{LOSER(J)} &\leftarrow \texttt{J}; \qquad & \texttt{RN(J)} &\leftarrow 0; \\
\texttt{PE(J)} &\leftarrow \operatorname{LOC}\bigl(X[\lfloor(P + j)/2\rfloor]\bigr); \qquad & \texttt{PI(J)} &\leftarrow \operatorname{LOC}\bigl(X[\lfloor j/2\rfloor]\bigr).
\end{aligned}$$
(Các thiết lập của $\texttt{LOSER(J)}$ và $\texttt{RN(J)}$ là những cách nhân tạo để khởi tạo cây bằng cách xét một mạch hư cấu mang số $0$ không bao giờ được xuất ra. Điều này khá khéo léo; xem bài tập 10.)

- **R2.** [Kết thúc mạch?] Nếu $\texttt{RQ} = \texttt{RC}$, chuyển sang bước R3. (Ngược lại $\texttt{RQ} = \texttt{RC} + 1$ và ta vừa hoàn thành mạch số $\texttt{RC}$; bất kỳ hành động đặc biệt nào được yêu cầu bởi một mẫu trộn cho các lượt tiếp theo của quá trình sắp xếp sẽ được thực hiện tại thời điểm này.) Nếu $\texttt{RQ} > \texttt{RMAX}$, dừng lại; ngược lại đặt $\texttt{RC} \leftarrow \texttt{RQ}$.
- **R3.** [Xuất đỉnh của cây.] (Lúc này $\texttt{Q}$ trỏ tới "nhà vô địch", và $\texttt{RQ}$ là số thứ tự mạch của nó.) Nếu $\texttt{RQ} \ne 0$, xuất $\texttt{RECORD(Q)}$ và đặt $\texttt{LASTKEY} \leftarrow \texttt{KEY(Q)}$.
- **R4.** [Nhập bản ghi mới.] Nếu tệp đầu vào đã cạn, đặt $\texttt{RQ} \leftarrow \texttt{RMAX} + 1$ và chuyển sang bước R5. Ngược lại, đặt $\texttt{RECORD(Q)}$ bằng bản ghi tiếp theo từ tệp đầu vào. Nếu $\texttt{KEY(Q)} < \texttt{LASTKEY}$ (nghĩa là bản ghi mới này không thuộc về mạch hiện tại), đặt $\texttt{RQ} \leftarrow \texttt{RQ} + 1$ và sau đó nếu $\texttt{RQ} > \texttt{RMAX}$ thì đặt $\texttt{RMAX} \leftarrow \texttt{RQ}$.
- **R5.** [Chuẩn bị cập nhật.] (Lúc này $\texttt{Q}$ trỏ tới một bản ghi mới, có số thứ tự mạch là $\texttt{RQ}$.) Đặt $\texttt{T} \leftarrow \texttt{PE(Q)}$. ($\texttt{T}$ là một biến con trỏ sẽ di chuyển dần lên phía trên cây.)
- **R6.** [Thiết lập kẻ thua cuộc mới.] Nếu $\texttt{RN(T)} < \texttt{RQ}$ hoặc nếu $\texttt{RN(T)} = \texttt{RQ}$ và $\texttt{KEY(LOSER(T))} < \texttt{KEY(Q)}$, thì hoán đổi $\texttt{LOSER(T)} \leftrightarrow \texttt{Q}$, $\texttt{RN(T)} \leftrightarrow \texttt{RQ}$. (Các biến $\texttt{Q}$ và $\texttt{RQ}$ theo dõi người thắng cuộc hiện tại cùng số thứ tự mạch của nó.)
- **R7.** [Di chuyển lên trên.] Nếu $\texttt{T} = \operatorname{LOC}(X[1])$ thì quay lại bước R2, ngược lại đặt $\texttt{T} \leftarrow \texttt{PI(T)}$ và quay lại bước R6. $\blacksquare$

Thuật toán R nói đến việc nhập và xuất từng bản ghi một tại một thời điểm, trong khi trên thực tế tốt nhất là nên đọc và ghi những khối (blocks) bản ghi tương đối lớn. Do đó, một số bộ đệm đầu vào và đầu ra thực sự có mặt trong bộ nhớ, ở phía hậu trường, làm giảm kích thước hiệu dụng của $P$. Chúng ta sẽ minh họa điều này trong Mục 5.4.6.

**\*Tái cấu thành trễ các mạch (Delayed reconstitution of runs).** Một cách rất thú vị để cải tiến lựa chọn thay thế đã được gợi ý bởi R. J. Dinsmore [*CACM* **8** (1965), 48] bằng cách sử dụng một khái niệm mà chúng ta sẽ gọi là *bậc tự do* (degrees of freedom). Như chúng ta đã thấy, mỗi khối bản ghi trên băng nằm trong một mạch đều có thứ tự không giảm, sao cho phần tử đầu tiên của nó là thấp nhất và phần tử cuối cùng của nó là cao nhất. Trong quá trình lựa chọn thay thế thông thường, phần tử thấp nhất của mỗi khối bên trong một mạch không bao giờ nhỏ hơn phần tử cao nhất của khối đứng ngay trước nó trong mạch đó; đây là "1 bậc tự do". Dinsmore gợi ý nới lỏng điều kiện này thành "$m$ bậc tự do", trong đó phần tử thấp nhất của mỗi khối có thể nhỏ hơn phần tử cao nhất của khối đứng trước miễn là nó *không nhỏ hơn các phần tử cao nhất trong $m$ khối đứng trước khác nhau của cùng mạch đó.* Các bản ghi bên trong từng khối riêng lẻ vẫn được sắp thứ tự như trước, nhưng các khối kề nhau không nhất thiết phải theo đúng thứ tự.

<!-- [Vol. 3 | Book Page 259 | PDF Page 270] -->
Ví dụ, giả sử rằng chỉ có hai bản ghi trên mỗi khối; dãy các khối sau đây là một mạch có ba bậc tự do:
$$\lvert\; 08\;50 \;\rvert\; 06\;90 \;\rvert\; 17\;27 \;\rvert\; 42\;67 \;\rvert\; 51\;89 \;\rvert \tag{1}$$
Một khối tiếp theo muốn trở thành một phần của cùng mạch này phải bắt đầu bằng một phần tử không nhỏ hơn phần tử lớn thứ ba của $\{50, 90, 27, 67, 89\}$, cụ thể là $67$. Dãy (1) sẽ không phải là một mạch nếu chỉ có hai bậc tự do, bởi vì $17$ nhỏ hơn cả $50$ lẫn $90$.

Một mạch có $m$ bậc tự do có thể được "tái cấu thành" (reconstituted) trong khi nó đang được đọc ở giai đoạn tiếp theo của quá trình sắp xếp, sao cho xét về mọi mục đích thực tiễn thì nó chính là một mạch theo nghĩa thông thường. Ta bắt đầu bằng cách đọc $m$ khối đầu tiên vào $m$ bộ đệm, và thực hiện một phép trộn $m$ đường trên chúng; khi một bộ đệm bị cạn, ta thay thế nó bằng khối thứ $(m + 1)$, và cứ thế tiếp tục. Bằng cách này, ta có thể khôi phục lại mạch dưới dạng một dãy duy nhất, bởi vì từ đầu tiên của mọi khối mới được đọc vào đều phải lớn hơn hoặc bằng từ cuối cùng của khối vừa mới cạn (nếu không thì nó sẽ nhỏ hơn các phần tử cao nhất trong $m$ khối khác nhau đứng trước nó). Phương pháp tái cấu thành mạch này về bản chất giống như một phép trộn $m$ đường chỉ sử dụng một ổ băng từ duy nhất cho tất cả các khối đầu vào! Thủ tục tái cấu thành hoạt động như một đồng thường trình được gọi đến để cung cấp mỗi lần một bản ghi của mạch. Chúng ta có thể vừa tái cấu thành các mạch khác nhau từ các ổ băng từ khác nhau với những bậc tự do khác nhau, vừa trộn các mạch thu được, tất cả diễn ra cùng một lúc, về cơ bản giống hệt như cách mà phép trộn bốn đường được minh họa ở đầu mục này có thể được hình dung như nhiều phép trộn hai đường đang diễn ra đồng thời.

Ý tưởng tài tình này rất khó phân tích một cách chính xác, nhưng T. O. Espelid đã chỉ ra cách mở rộng phép loại suy máy cày tuyết để thu được một công thức xấp xỉ cho hành vi của nó [*BIT* **16** (1976), 133–142]. Theo xấp xỉ của ông, vốn khá khớp với các thử nghiệm thực nghiệm, độ dài mạch sẽ vào khoảng
$$2P + (m - 1.5)\left(\frac{2P + (m - 2)b}{2P + (2m - 3)b}\right)b,$$
khi $b$ là kích thước khối và $m \ge 2$. Một sự gia tăng như vậy có thể chưa đủ để biện minh cho sự phức tạp tăng thêm; mặt khác, nó có thể mang lại lợi thế khi có đủ chỗ cho một số lượng bộ đệm khá lớn trong giai đoạn thứ hai của quá trình sắp xếp.

**\*Chọn lọc tự nhiên (Natural selection).** Một cách khác để làm tăng độ dài các mạch được tạo ra bởi lựa chọn thay thế đã được khảo sát bởi W. D. Frazer và C. K. Wong [*CACM* **15** (1972), 910–913]. Ý tưởng của họ là tiến hành giống như trong Thuật toán R, ngoại trừ việc một bản ghi mới sẽ không được đặt vào cây khi khóa của nó nhỏ hơn $\texttt{LASTKEY}$; thay vào đó, nó được xuất ra một *bể chứa* (reservoir) bên ngoài, và một bản ghi mới khác được đọc vào. Quá trình này tiếp diễn cho đến khi bể chứa được lấp đầy bởi một số lượng bản ghi nhất định, $P'$; khi đó phần còn lại của mạch hiện tại được xuất ra từ cây, và các phần tử trong bể chứa được sử dụng làm đầu vào cho mạch tiếp theo.

Việc sử dụng một bể chứa có xu hướng tạo ra các mạch dài hơn so với lựa chọn thay thế, bởi vì nó chuyển hướng các bản ghi "chết" thuộc về mạch tiếp theo thay vì để chúng làm chật cứng cây; nhưng nó đòi hỏi thêm thời gian cho việc nhập và xuất

<!-- [Vol. 3 | Book Page 260 | PDF Page 271] -->

![Hình 67. Những lượng tuyết bằng nhau được đưa vào và lấy ra; máy cày di chuyển một đoạn dx trong khoảng thời gian dt](../../assets/vol3/fig_5_4_1_fig67.png)

**Hình 67.** Những lượng tuyết bằng nhau được đưa vào và lấy ra; máy cày di chuyển một đoạn $dx$ trong khoảng thời gian $dt$.

vào và ra khỏi bể chứa. Khi $P' > P$, có khả năng một số bản ghi sẽ bị đưa vào bể chứa hai lần, nhưng khi $P' \le P$ thì điều này sẽ không bao giờ xảy ra.

Frazer và Wong đã thực hiện các phép thử thực nghiệm sâu rộng cho phương pháp của họ, và nhận thấy rằng khi $P$ đủ lớn (chẳng hạn $P \ge 32$) và $P' = P$, độ dài mạch trung bình đối với dữ liệu ngẫu nhiên được cho xấp xỉ bởi $eP$, trong đó $e \approx 2.718$ là cơ số của lôgarit tự nhiên. Hiện tượng này, cùng với thực tế là phương pháp này stanowi một bước cải tiến mang tính tiến hóa so với lựa chọn thay thế đơn giản, đã tự nhiên dẫn dắt họ đến việc gọi phương pháp của mình là *chọn lọc tự nhiên* (natural selection).

Quy luật "tự nhiên" cho độ dài các mạch có thể được chứng minh bằng cách xét lại chiếc máy cày tuyết trong Hình 64 một lần nữa, và áp dụng giải tích sơ cấp. Gọi $L$ là chiều dài của đường đua, và gọi $x(t)$ là vị trí của máy cày tuyết tại thời điểm $t$, với $0 \le t \le T$. Bể chứa được giả sử là đầy tại thời điểm $T$, khi tuyết tạm thời ngừng rơi trong lúc máy cày quay trở về vị trí xuất phát của nó (dọn sạch $P$ đơn vị tuyết còn lại trên đường đi của nó). Tình huống vẫn giống như trước ngoại trừ việc "điều kiện cân bằng" đã thay đổi; thay vì luôn có $P$ đơn vị tuyết trên mặt đường tại mọi thời điểm, ta có $P$ đơn vị tuyết ở phía trước máy cày, và bể chứa (ở phía sau máy cày) tích lũy lên tới $P' = P$ đơn vị. Máy cày tuyết tiến thêm một đoạn $dx$ trong khoảng thời gian $dt$ nếu có $h(x, t)\,dx$ bản ghi được xuất ra, trong đó $h(x, t)$ là chiều cao của lớp tuyết tại thời điểm $t$ và vị trí $x = x(t)$, được đo bằng các đơn vị thích hợp; do đó $h(x, t) = h(x, 0) + Kt$ với mọi $x$, trong đó $K$ là tốc độ tuyết rơi. Vì số lượng bản ghi trong bộ nhớ giữ nguyên không đổi, nên $h(x, t)\,dx$ cũng chính là số lượng bản ghi được đưa vào *phía trước* máy cày, cụ thể là $K\,dt\,(L - x)$ (xem Hình 67). Như vậy
$$\frac{dx}{dt} = \frac{K(L - x)}{h(x, t)}. \tag{2}$$
May mắn thay, hóa ra $h(x, t)$ là một hằng số, bằng $KT$, bất cứ khi nào $x = x(t)$ và $0 \le t \le T$, bởi vì tuyết rơi đều đặn tại vị trí $x(t)$ trong suốt $T - t$ đơn vị thời gian sau khi máy cày đi qua điểm đó, cộng với $t$ đơn vị thời gian trước khi nó quay trở lại. Nói cách khác, máy cày nhìn thấy mọi lớp tuyết đều có cùng một chiều cao trên hành trình của nó, giả sử rằng đã đạt tới trạng thái ổn định mà trong đó mỗi hành trình đều giống hệt nhau. Do đó tổng lượng tuyết được dọn sạch (độ dài mạch) là $LKT$; và lượng tuyết trong bộ nhớ là lượng được dọn sạch sau thời điểm $T$, cụ thể là $KT\bigl(L - x(T)\bigr)$. Nghiệm của (2) thỏa mãn $x(0) = 0$ là
$$x(t) = L(1 - e^{-t/T}); \tag{3}$$
do đó $P = LKTe^{-1} = (\text{độ dài mạch})/e$; và đây chính là điều mà chúng ta đặt mục tiêu chứng minh.

<!-- [Vol. 3 | Book Page 261 | PDF Page 272] -->
Các bài tập từ 21 đến 23 chỉ ra rằng phân tích này có thể được mở rộng cho trường hợp $P'$ tổng quát; chẳng hạn, khi $P' = 2P$, độ dài mạch trung bình hóa ra là $e^\theta(e - \theta)P$, trong đó $\theta = (e - \sqrt{e^2 - 4})/2$, một kết quả mà có lẽ chẳng ai có thể đoán mò ra ngay được! Bảng 2 cho thấy sự phụ thuộc của độ dài mạch vào kích thước bể chứa; mức độ hữu ích của chọn lọc tự nhiên trong một môi trường máy tính cho trước có thể được ước lượng bằng cách tham chiếu bảng này. Các mục trong bảng ứng với kích thước bể chứa $< P$ sử dụng một kỹ thuật cải tiến được thảo luận trong bài tập 27.

Các ý tưởng về tái cấu thành mạch trễ và chọn lọc tự nhiên có thể được kết hợp với nhau, như đã được thảo luận bởi T. C. Ting và Y. W. Wang trên tờ *Comp. J.* **20** (1977), 298–301.

**Bảng 2**
ĐỘ DÀI MẠCH BẰNG CHỌN LỌC TỰ NHIÊN

| Kích thước bể chứa | Độ dài mạch | $k + \theta$ | Kích thước bể chứa | Độ dài mạch | $k + \theta$ |
|---:|---:|---:|---:|---:|---:|
| $0.10000P$ | $2.15780P$ | $0.32071$ | $0.00000P$ | $2.00000P$ | $0.00000$ |
| $0.50000P$ | $2.54658P$ | $0.69952$ | $0.43428P$ | $2.50000P$ | $0.65348$ |
| $1.00000P$ | $2.71828P$ | $1.00000$ | $1.30432P$ | $3.00000P$ | $1.15881$ |
| $2.00000P$ | $3.53487P$ | $1.43867$ | $1.95014P$ | $3.50000P$ | $1.42106$ |
| $3.00000P$ | $4.16220P$ | $1.74773$ | $2.72294P$ | $4.00000P$ | $1.66862$ |
| $4.00000P$ | $4.69446P$ | $2.01212$ | $4.63853P$ | $5.00000P$ | $2.16714$ |
| $5.00000P$ | $5.16369P$ | $2.24938$ | $21.72222P$ | $10.00000P$ | $4.66667$ |
| $10.00000P$ | $7.00877P$ | $3.17122$ | $5.29143P$ | $5.29143P$ | $2.31329$ |

Đại lượng $k + \theta$ được định nghĩa trong bài tập 22, hoặc (khi $k = 0$) trong bài tập 27.

**\*Phân tích lựa chọn thay thế.** Bây giờ chúng ta hãy quay trở lại trường hợp lựa chọn thay thế không có bể chứa phụ. Phép loại suy máy cày tuyết mang lại cho chúng ta một chỉ dẫn khá tốt về độ dài trung bình của các mạch thu được bằng lựa chọn thay thế ở giới hạn trạng thái ổn định, nhưng ta có thể thu được thông tin chính xác hơn nhiều về Thuật toán R bằng cách áp dụng các kết quả về mạch trong hoán vị mà chúng ta đã nghiên cứu ở Mục 5.1.3. Để phục vụ mục đích này, sẽ rất thuận tiện nếu giả sử rằng tệp đầu vào là một dãy dài tùy ý gồm các số thực ngẫu nhiên độc lập nằm giữa $0$ và $1$.

Gọi
$$g_P(z_1, z_2, \dots, z_k) = \sum_{l_1, l_2, \dots, l_k \ge 0} a_P(l_1, l_2, \dots, l_k) z_1^{l_1} z_2^{l_2} \dots z_k^{l_k}$$
là hàm sinh cho độ dài các mạch được tạo ra bởi lựa chọn thay thế $P$ đường trên một tệp như vậy, trong đó $a_P(l_1, l_2, \dots, l_k)$ là xác suất để mạch thứ nhất có độ dài $l_1$, mạch thứ hai có độ dài $l_2$, $\dots$, mạch thứ $k$ có độ dài $l_k$. "Định lý độc lập" dưới đây mang tính cơ bản, bởi vì nó rút gọn việc phân tích về trường hợp $P = 1$:

**Định lý K.** $g_P(z_1, z_2, \dots, z_k) = g_1(z_1, z_2, \dots, z_k)^P$.

*Chứng minh.* Gọi các khóa đầu vào là $X_1, X_2, X_3, \dots\,$. Thuật toán R phân hoạch chúng thành $P$ dãy con, tùy theo vị trí nút ngoài mà chúng chiếm giữ trong

<!-- [Vol. 3 | Book Page 262 | PDF Page 273] -->
cây; dãy con chứa $X_n$ được xác định bởi các giá trị của $X_1, \dots, X_{n-1}$. Do đó, mỗi dãy con này là một dãy độc lập gồm các số ngẫu nhiên độc lập nằm giữa $0$ và $1$. Hơn nữa, đầu ra của lựa chọn thay thế chính xác là những gì sẽ thu được khi thực hiện một phép trộn $P$ đường trên các dãy con này; một phần tử thuộc về mạch thứ $j$ của một dãy con khi và chỉ khi nó thuộc về mạch thứ $j$ được tạo ra bởi lựa chọn thay thế (bởi vì $\texttt{LASTKEY}$ và $\texttt{KEY(Q)}$ thuộc cùng một dãy con ở bước R4).

Nói cách khác, chúng ta hoàn toàn có thể giả sử rằng Thuật toán R đang được áp dụng cho $P$ tệp đầu vào ngẫu nhiên độc lập, và bước R4 đọc bản ghi tiếp theo từ tệp tương ứng với nút ngoài $\texttt{Q}$; theo nghĩa này, thuật toán tương đương với một phép trộn $P$ đường, với các "bước giảm" (stepdowns) đánh dấu điểm kết thúc của các mạch.

Như vậy, đầu ra có các mạch với độ dài $(l_1, \dots, l_k)$ khi và chỉ khi các dãy con có các mạch với độ dài tương ứng là $(l_{11}, \dots, l_{1k})$, $\dots$, $(l_{P1}, \dots, l_{Pk})$, trong đó các $l_{ij}$ là những số nguyên không âm nào đó thỏa mãn $\sum_{1 \le i \le P} l_{ij} = l_j$ với $1 \le j \le k$. Từ đó suy ra rằng
$$a_P(l_1, \dots, l_k) = \sum_{\substack{l_{11} + \dots + l_{P1} = l_1 \\ \vdots \\ l_{1k} + \dots + l_{Pk} = l_k}} a_1(l_{11}, \dots, l_{1k}) \dots a_1(l_{P1}, \dots, l_{Pk}),$$
và đẳng thức này tương đương với kết quả cần chứng minh. $\blacksquare$

Chúng ta đã thảo luận về độ dài trung bình $L_k$ của mạch thứ $k$, khi $P = 1$, trong Mục 5.1.3, nơi các giá trị được lập bảng trong Bảng 5.1.3–2. Định lý K kéo theo rằng độ dài trung bình của mạch thứ $k$ đối với $P$ tổng quát dài gấp $P$ lần độ dài trung bình khi $P = 1$, tức là bằng $L_k P$; và phương sai cũng lớn gấp $P$ lần, nên độ lệch chuẩn của độ dài mạch tỷ lệ thuận với $\sqrt{P}$. Các kết quả này được suy ra lần đầu tiên bởi B. J. Gassner vào khoảng năm 1958.

Như vậy, mạch đầu tiên được tạo ra bởi Thuật toán R sẽ dài khoảng $(e - 1)P \approx 1.718P$ bản ghi, đối với dữ liệu ngẫu nhiên; mạch thứ hai sẽ dài khoảng $(e^2 - 2e)P \approx 1.952P$ bản ghi; mạch thứ ba, khoảng $1.996P$; và các mạch tiếp theo sẽ có độ dài rất sát với $2P$ bản ghi cho đến khi ta đi tới hai mạch cuối cùng (xem bài tập 14). Độ lệch chuẩn của hầu hết các độ dài mạch này xấp xỉ bằng $\sqrt{(4e - 10)P} \approx 0.934\sqrt{P}$ [*CACM* **6** (1963), 685–687]. Hơn nữa, bài tập 5.1.3–10 chỉ ra rằng *tổng* độ dài của $k$ mạch đầu tiên sẽ khá sát với $(2k - \frac{1}{3})P$, với độ lệch chuẩn là $\bigl((\frac{2}{3}k + \frac{2}{9})P\bigr)^{1/2}$. Các hàm sinh $g_1(z, z, \dots, z)$ và $g_1(1, \dots, 1, z)$ được suy ra trong các bài tập 5.1.3–9 và 11.

Phân tích ở trên đã giả sử rằng tệp đầu vào dài vô hạn, nhưng phép chứng minh của Định lý K chỉ ra rằng cùng xác suất $a_P(l_1, \dots, l_k)$ đó cũng sẽ thu được trong bất kỳ dãy đầu vào ngẫu nhiên nào chứa ít nhất $l_1 + \dots + l_k + P$ phần tử. Vì vậy các kết quả ở trên có thể áp dụng được cho, chẳng hạn, các tệp có kích thước $N > (2k + 1)P$, xét thấy độ lệch chuẩn là khá nhỏ.

Chúng ta sẽ gặp một số ứng dụng mà trong đó mẫu trộn đòi hỏi một số mạch phải có thứ tự tăng dần và một số mạch phải có thứ tự giảm dần. Vì phần dư tích tụ lại trong bộ nhớ vào cuối một mạch tăng có xu hướng chứa những con số tính trung bình hơi nhỏ hơn một chút so với dữ liệu ngẫu nhiên, nên một sự thay đổi về chiều

<!-- [Vol. 3 | Book Page 263 | PDF Page 274] -->
sắp thứ tự sẽ làm giảm độ dài trung bình của các mạch. Chẳng hạn, hãy xét một chiếc máy cày tuyết buộc phải quay đầu chữ U mỗi khi nó đi đến một đầu mút của một con đường thẳng; nó sẽ lướt đi rất nhanh qua khu vực vừa mới được cày xong. Độ dài các mạch khi chiều bị đảo ngược dao động trong khoảng từ $1.5P$ đến $2P$ đối với dữ liệu ngẫu nhiên (xem bài tập 24).

### BÀI TẬP

**1.** $[10]$ Bước 4 trong ví dụ về trộn bốn đường ở đầu mục này là gì?

**2.** $[12]$ Những thay đổi nào sẽ được thực hiện đối với cây trong Hình 63 nếu khóa $061$ được thay thế bởi $612$?

**3.** $[16]$ (E. F. Moore.) Đầu ra nào được tạo ra bởi lựa chọn thay thế bốn đường khi áp dụng nó cho các từ liên tiếp nhau của câu văn sau đây:
```text
fourscore and seven years ago our fathers brought forth
on this continent a new nation conceived in liberty and
dedicated to the proposition that all men are created equal.
```
(Sử dụng thứ tự bảng chữ cái thông thường, coi mỗi từ là một khóa.)

**4.** $[16]$ Hãy áp dụng chọn lọc *tự nhiên* bốn đường cho câu văn trong bài tập 3, sử dụng một bể chứa có dung lượng bằng $4$.

**5.** $[00]$ Đúng hay sai: Lựa chọn thay thế sử dụng cây chỉ hoạt động khi $P$ là một lũy thừa của $2$ hoặc là tổng của hai lũy thừa của $2$.

**6.** $[15]$ Thuật toán R quy định rằng $P$ phải $\ge 2$; những thay đổi tương đối nhỏ nào đối với thuật toán sẽ làm cho nó hợp lệ với mọi $P \ge 1$?

**7.** $[17]$ Thuật toán R làm gì khi hoàn toàn không có dữ liệu đầu vào nào?

**8.** $[20]$ Thuật toán R sử dụng một khóa nhân tạo "$\infty$" bắt buộc phải lớn hơn bất kỳ khóa khả dĩ nào. Chỉ ra rằng thuật toán có thể thất bại nếu một khóa thực tế nào đó bằng $\infty$, và giải thích cách sửa đổi thuật toán trong trường hợp việc cài đặt một giá trị $\infty$ thực sự là bất tiện.

▶ **9.** $[23]$ Bạn sẽ sửa đổi Thuật toán R như thế nào để nó khiến cho một số mạch được chỉ định trước (tùy thuộc vào $\texttt{RC}$) được xuất ra theo thứ tự tăng dần, và các mạch khác được xuất ra theo thứ tự giảm dần?

**10.** $[26]$ Thiết lập ban đầu của các con trỏ $\texttt{LOSER}$ ở bước R1 thường không tương ứng với bất kỳ giải đấu thực tế nào, bởi vì nút ngoài $P + j$ có thể không nằm trong cây con bên dưới nút trong $j$. Hãy giải thích tại sao Thuật toán R vẫn cứ hoạt động đúng. [*Gợi ý:* Liệu thuật toán có hoạt động đúng không nếu $\{\texttt{LOSER}(\operatorname{LOC}(X[0])), \dots, \texttt{LOSER}(\operatorname{LOC}(X[P - 1]))\}$ được đặt bằng một hoán vị *tùy ý* của $\{\operatorname{LOC}(X[0]), \dots, \operatorname{LOC}(X[P - 1])\}$ ở bước R1?]

**11.** $[M25]$ Đúng hay sai: Xác suất để $\texttt{KEY(Q)} < \texttt{LASTKEY}$ ở bước R4 xấp xỉ bằng $\frac{1}{2}$, giả sử đầu vào là ngẫu nhiên.

**12.** $[M46]$ Thực hiện một phân tích chi tiết về số lần mỗi phần của Thuật toán R được thực thi; chẳng hạn, các phép hoán đổi ở bước R6 diễn ra thường xuyên đến mức nào?

**13.** $[13]$ Tại sao mạch thứ hai được tạo ra bởi lựa chọn thay thế thường dài hơn mạch đầu tiên?

▶ **14.** $[HM25]$ Sử dụng phép loại suy máy cày tuyết để ước lượng độ dài trung bình của *hai mạch cuối cùng* được tạo ra bởi lựa chọn thay thế trên một dãy dữ liệu đầu vào dài.

<!-- [Vol. 3 | Book Page 264 | PDF Page 275] -->
**15.** $[20]$ Đúng hay sai: Mạch cuối cùng được tạo ra bởi lựa chọn thay thế không bao giờ chứa nhiều hơn $P$ bản ghi. Hãy thảo luận câu trả lời của bạn.

**16.** $[M26]$ Tìm một điều kiện cần và đủ "đơn giản" để một tệp $R_1\,R_2\dots R_N$ được sắp xếp hoàn chỉnh chỉ trong một lượt bằng lựa chọn thay thế $P$ đường. Xác suất để điều này xảy ra là bao nhiêu, như một hàm của $P$ và $N$, khi đầu vào là một hoán vị ngẫu nhiên của $\{1, 2, \dots, N\}$?

**17.** $[20]$ Đầu ra của Thuật toán R là gì khi các khóa đầu vào nằm theo thứ tự giảm dần, $K_1 \ge K_2 \ge \dots \ge K_N$?

▶ **18.** $[22]$ Điều gì sẽ xảy ra nếu Thuật toán R lại được áp dụng *một lần nữa* lên một tệp đầu ra vốn được tạo ra bởi chính Thuật toán R?

**19.** $[HM22]$ Sử dụng phép loại suy máy cày tuyết để chứng minh rằng mạch đầu tiên được tạo ra bởi lựa chọn thay thế dài xấp xỉ $(e - 1)P$ bản ghi.

**20.** $[HM24]$ Mạch đầu tiên được tạo ra bởi chọn lọc tự nhiên dài xấp xỉ bao nhiêu, khi $P = P'$?

▶ **21.** $[HM23]$ Xác định độ dài xấp xỉ của các mạch được tạo ra bởi chọn lọc tự nhiên khi $P' < P$.

**22.** $[HM40]$ Mục đích của bài tập này là xác định độ dài mạch trung bình thu được trong chọn lọc tự nhiên, khi $P' > P$. Gọi $\kappa = k + \theta$ là một số thực $\ge 1$, trong đó $k = \lfloor \kappa \rfloor$ và $\theta = \kappa \bmod 1$, và xét hàm số $F(\kappa) = F_k(\theta)$, trong đó $F_k(\theta)$ là đa thức được xác định bởi hàm sinh
$$\sum_{k \ge 0} F_k(\theta) z^k = e^{-\theta z} / (1 - z e^{1 - z}).$$
Như vậy, $F_0(\theta) = 1$, $F_1(\theta) = e - \theta$, $F_2(\theta) = e^2 - e - e\theta + \frac{1}{2}\theta^2$, v.v.

Giả sử rằng một chiếc máy cày tuyết khởi hành tại thời điểm $0$ để mô phỏng quá trình chọn lọc tự nhiên, và giả sử rằng sau $T$ đơn vị thời gian có đúng $P$ bông tuyết đã rơi xuống ở phía sau nó. Tại thời điểm này, một chiếc máy cày tuyết thứ hai bắt đầu lên đường trên cùng hành trình đó, chiếm giữ cùng vị trí tại thời điểm $t + T$ như chiếc máy cày thứ nhất đã chiếm giữ tại thời điểm $t$. Cuối cùng, tại thời điểm $\kappa T$, có đúng $P'$ bông tuyết đã rơi xuống ở phía sau chiếc máy cày thứ nhất; nó tức khắc cày sạch phần còn lại của con đường và biến mất.

Sử dụng mô hình này để biểu diễn quá trình chọn lọc tự nhiên, hãy chỉ ra rằng một độ dài mạch bằng $e^\theta F(\kappa) P$ sẽ thu được khi
$$P'/P = k + 1 + e^\theta\left(\kappa F(\kappa) - \sum_{j=0}^k F(\kappa - j)\right).$$

**23.** $[HM35]$ Bài tập vừa rồi phân tích chọn lọc tự nhiên khi các bản ghi từ bể chứa luôn được đọc theo đúng thứ tự mà chúng đã được ghi vào, tức vào-trước-ra-trước (first-in-first-out). Hãy tìm độ dài mạch xấp xỉ sẽ thu được nếu nội dung bể chứa từ mạch trước đó được đọc theo thứ tự hoàn toàn *ngẫu nhiên*, cứ như thể các bản ghi trong bể chứa đã được xáo trộn kỹ lưỡng giữa các mạch.

**24.** $[HM39]$ Mục đích của bài tập này là phân tích hiệu ứng gây ra bởi việc thay đổi ngẫu hứng chiều của các mạch trong lựa chọn thay thế.
- a) Gọi $g_P(z_1, z_2, \dots, z_k)$ là một hàm sinh được định nghĩa như trong Định lý K, nhưng với mỗi mạch trong số $k$ mạch được chỉ định rõ là sẽ tăng dần hay giảm dần.

<!-- [Vol. 3 | Book Page 265 | PDF Page 276] -->
Ví dụ, ta có thể quy định rằng tất cả các mạch mang số lẻ đều tăng dần, tất cả các mạch mang số chẵn đều giảm dần. Chỉ ra rằng Định lý K vẫn hợp lệ đối với từng hàm trong số $2^k$ hàm sinh thuộc loại này.
- b) Như một hệ quả của (a), ta có thể giả sử rằng $P = 1$. Ta cũng có thể giả sử rằng đầu vào là một dãy có phân phối đều gồm các số ngẫu nhiên độc lập nằm giữa $0$ và $1$. Đặt
$$a(x, y) = \begin{cases} e^{1-x} - e^{y-x}, & \text{nếu } x \le y; \\ e^{1-x}, & \text{nếu } x > y. \end{cases}$$
Cho biết $f(x)\,dx$ là xác suất để một mạch tăng nào đó bắt đầu bằng $x$, hãy chứng minh rằng $\bigl(\int_0^1 a(x, y) f(x)\,dx\bigr)\,dy$ là xác suất để mạch tiếp theo bắt đầu bằng $y$. [*Gợi ý:* Hãy xét, với mỗi $n \ge 0$, xác suất để $x \le X_1 \le \dots \le X_n > y$, khi $x$ và $y$ được cho trước.]
- c) Xét các mạch đổi chiều với xác suất $p$; nói cách khác, chiều của mỗi mạch sau mạch đầu tiên được chọn ngẫu nhiên sao cho giữ nguyên giống như chiều của mạch liền trước trong $q = (1 - p)$ phần thời gian, nhưng đảo sang chiều ngược lại trong $p$ phần thời gian. (Như vậy khi $p = 0$, tất cả các mạch đều có cùng chiều; khi $p = 1$, các mạch đan dấu đổi chiều luân phiên; và khi $p = \frac{1}{2}$, các mạch có chiều ngẫu nhiên độc lập.) Đặt
$$f_1(x) = 1, \qquad f_{n+1}(y) = p \int_0^1 a(x, y) f_n(1 - x)\,dx + q \int_0^1 a(x, y) f_n(x)\,dx.$$
Chỉ ra rằng xác suất để mạch thứ $n$ bắt đầu bằng $x$ là $f_n(x)\,dx$ khi mạch thứ $(n - 1)$ tăng dần, và là $f_n(1 - x)\,dx$ khi mạch thứ $(n - 1)$ giảm dần.
- d) Tìm một nghiệm $f$ cho các phương trình trạng thái ổn định
$$f(y) = p \int_0^1 a(x, y) f(1 - x)\,dx + q \int_0^1 a(x, y) f(x)\,dx, \qquad \int_0^1 f(x)\,dx = 1.$$
[*Gợi ý:* Chỉ ra rằng $f''(x)$ không phụ thuộc vào $x$.]
- e) Chỉ ra rằng dãy $f_n(x)$ trong phần (c) hội tụ khá nhanh về hàm $f(x)$ trong phần (d).
- f) Chỉ ra rằng độ dài trung bình của một mạch tăng bắt đầu bằng $x$ là $e^{1-x}$.
- g) Cuối cùng, kết hợp tất cả các kết quả này lại với nhau để chứng minh định lý sau đây: *Nếu chiều của các mạch liên tiếp bị đảo ngược một cách độc lập với xác suất $p$ trong lựa chọn thay thế, thì độ dài mạch trung bình tiến tới $\bigl(6/(3 + p)\bigr)P$.*

(Trường hợp $p = 1$ của định lý này được suy ra lần đầu tiên bởi Knuth [*CACM* **6** (1963), 685–688]; trường hợp $p = \frac{1}{2}$ được chứng minh lần đầu tiên bởi A. G. Konheim vào năm 1970.)

**25.** $[HM40]$ Xét thủ tục sau đây:
- **N1.** Đọc một bản ghi vào một "bể chứa" có kích thước một từ. Sau đó đọc một bản ghi khác, $\texttt{R}$, và gọi $\texttt{K}$ là khóa của nó.
- **N2.** Xuất nội dung bể chứa, đặt $\texttt{LASTKEY}$ bằng khóa của nó, và làm rỗng bể chứa.
- **N3.** Nếu $\texttt{K} < \texttt{LASTKEY}$ thì xuất $\texttt{R}$ và đặt $\texttt{LASTKEY} \leftarrow \texttt{K}$ rồi chuyển sang N5.
- **N4.** Nếu bể chứa khác rỗng, quay lại N2; ngược lại đưa $\texttt{R}$ vào bể chứa.
- **N5.** Đọc vào một bản ghi mới, $\texttt{R}$, và gọi $\texttt{K}$ là khóa của nó. Chuyển sang N3. $\blacksquare$

Thủ tục này về bản chất tương đương với chọn lọc tự nhiên có $P = 1$ và có $P' = 1$ hoặc $2$ (tùy thuộc vào việc bạn chọn làm rỗng bể chứa ngay tại thời điểm nó vừa đầy hay tại

<!-- [Vol. 3 | Book Page 266 | PDF Page 277] -->
thời điểm nó sắp sửa tràn), ngoại trừ việc nó tạo ra các mạch *giảm*, và nó không bao giờ dừng lại. Những điểm dị biệt sau này là các giả định thuận tiện và vô hại cho mục đích của bài toán này.

Tiến hành tương tự như trong bài tập 24, gọi $f_n(x, y)\,dy\,dx$ là xác suất để $x$ và $y$ là các giá trị tương ứng của $\texttt{LASTKEY}$ và $\texttt{K}$ ngay sau lần thứ $n$ bước N2 được thực hiện. Chứng minh rằng tồn tại một hàm một biến $g_n(x)$ sao cho $f_n(x, y) = g_n(x)$ khi $x < y$, và $f_n(x, y) = g_n(x) - e^{-y}\bigl(g_n(x) - g_n(y)\bigr)$ khi $x > y$. Hàm $g_n(x)$ này được xác định bởi các hệ thức $g_1(x) = 1$,
$$\begin{aligned}
g_{n+1}(x) &= \int_0^x e^u g_n(u)\,du + \int_0^x dv\,(v + 1)\int_v^1 du\,\bigl((e^v - 1)g_n(u) + g_n(v)\bigr) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + x \int_x^1 dv \int_v^1 du\,\bigl((e^v - 1)g_n(u) + g_n(v)\bigr).
\end{aligned}$$
Chỉ ra thêm rằng độ dài kỳ vọng của mạch thứ $n$ là
$$\int_0^1 dx \int_0^x dy\,\bigl(g_n(x)(e^y - 1) + g_n(y)\bigr)(2 - \tfrac{1}{2}y^2) + \int_0^1 dx\,(1 - x)g_n(x)e^x.$$
[*Lưu ý:* Nghiệm trạng thái ổn định của các phương trình này dường như rất phức tạp; nó đã được tìm ra bằng phương pháp số bởi J. McKenna, người đã chỉ ra rằng độ dài các mạch tiến tới một giá trị giới hạn $\approx 2.61307209$. Định lý K không áp dụng được cho chọn lọc tự nhiên, vì vậy trường hợp $P = 1$ không chuyển sang được cho các giá trị $P$ khác.]

**26.** $[M33]$ Coi thuật toán trong bài tập 25 như một định nghĩa của chọn lọc tự nhiên khi $P' = 1$, hãy tìm độ dài kỳ vọng của mạch *đầu tiên* khi $P' = r$, với $r \ge 0$ bất kỳ, theo các bước như sau.
- a) Chỉ ra rằng mạch đầu tiên có độ dài $n$ với xác suất
$$(n + r)\left[\begin{matrix} n + r \\ n \end{matrix}\right] \Big/ (n + r + 1)!.$$
- b) Định nghĩa "các số Stirling liên kết" (associated Stirling numbers) $\bigl[\bigl[\begin{smallmatrix} n \\ m \end{smallmatrix}\bigr]\bigr]$ theo các quy tắc
$$\left[\!\left[\begin{matrix} 0 \\ m \end{matrix}\right]\!\right] = \delta_{m0}, \qquad \left[\!\left[\begin{matrix} n \\ m \end{matrix}\right]\!\right] = (n + m - 1)\left(\left[\!\left[\begin{matrix} n - 1 \\ m \end{matrix}\right]\!\right] + \left[\!\left[\begin{matrix} n - 1 \\ m - 1 \end{matrix}\right]\!\right]\right) \qquad \text{với } n > 0.$$
Chứng minh rằng
$$\left[\begin{matrix} n + r \\ n \end{matrix}\right] = \sum_{k=0}^r \binom{n + r}{k + r} \left[\!\left[\begin{matrix} r \\ k \end{matrix}\right]\!\right].$$
- c) Chứng minh rằng độ dài trung bình của mạch đầu tiên do đó bằng $c_r e - r - 1$, trong đó
$$c_r = \sum_{k=0}^r \left[\!\left[\begin{matrix} r \\ k \end{matrix}\right]\!\right] \frac{r + k + 1}{(r + k)!}.$$

▶ **27.** $[HM30]$ (W. Dobosiewicz.) Khi chọn lọc tự nhiên được sử dụng với $P' < P$, ta không cần phải dừng việc hình thành một mạch khi bể chứa bị đầy; ta có thể lưu trữ các bản ghi không thuộc về mạch hiện tại vào trong hàng đợi ưu tiên chính, giống như trong lựa chọn thay thế, cho đến khi chỉ còn lại $P'$ bản ghi của mạch hiện tại. Khi đó ta có thể đẩy nốt chúng ra đầu ra và thay thế chúng bằng nội dung của bể chứa.

Phương pháp này tốt hơn bao nhiêu so với cách tiếp cận đơn giản hơn đã được phân tích trong bài tập 21?

**28.** $[25]$ Nội dung chính văn chỉ xét trường hợp tất cả các bản ghi cần sắp xếp đều có kích thước cố định. Làm thế nào để có thể thực hiện lựa chọn thay thế một cách tương đối tốt trên các bản ghi có *độ dài thay đổi* (variable-length records)?

<!-- [Vol. 3 | Book Page 267 | PDF Page 278] -->
**29.** $[22]$ Xét $2^k$ nút của một cây nhị phân hoàn chỉnh đã được xâu chỉ phải (right-threaded), được minh họa ở đây khi $k = 3$:

![Cây nhị phân hoàn chỉnh được xâu chỉ phải trong Bài tập 29](../../assets/vol3/fig_5_4_1_ex29.png)

(Hãy so sánh với 2.3.1–(10); nút trên cùng là đầu danh sách, và các đường chấm chấm là các liên kết chỉ. Trong bài tập này, chúng ta không quan tâm đến việc sắp xếp mà quan tâm đến cấu trúc của các cây nhị phân hoàn chỉnh khi một nút $0$ kiểu đầu danh sách đã được thêm vào phía trên nút $1$, giống như trong "cây của những kẻ thua cuộc", Hình 63.)

Hãy chỉ ra cách gán $2^{n+k}$ nút trong của một cây kẻ thua cuộc lớn lên $2^k$ nút chủ (host nodes) này sao cho (i) mỗi nút chủ nắm giữ đúng $2^n$ nút của cây lớn; (ii) các nút kề nhau trong cây lớn hoặc được gán vào cùng một nút chủ hoặc được gán vào các nút chủ kề nhau (được liên kết với nhau); và (iii) không có hai cặp nút kề nhau nào trong cây lớn bị ngăn cách bởi cùng một liên kết trong cây chủ. [Nhờ đó, nhiều bộ xử lý ảo trong một mạng cây nhị phân lớn có thể được ánh xạ tới các bộ xử lý thực tế mà không gây ra tắc nghẽn quá mức trên các đường truyền thông.]

**30.** $[M29]$ Chứng minh rằng nếu $n \ge k \ge 1$, phép dựng trong bài tập vừa rồi là tối ưu, theo nghĩa là *bất kỳ* đồ thị chủ $2^k$ nút nào thỏa mãn (i), (ii), và (iii) cũng phải có ít nhất $2^k + 2^{k-1} - 1$ cạnh (liên kết) giữa các nút.
