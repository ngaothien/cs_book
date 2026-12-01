<!-- [Vol. 1 | Book Page 193 | PDF Page 209] -->

### 1.4.2. Đồng chương trình (Coroutines)

Chương trình con là trường hợp đặc biệt của những thành phần chương trình tổng quát hơn, được gọi là *đồng chương trình* (*coroutines*). Trái ngược với mối quan hệ bất đối xứng giữa chương trình chính và chương trình con, giữa các đồng chương trình có sự đối xứng hoàn toàn: chúng *gọi lẫn nhau*.

<!-- [Vol. 1 | Book Page 194 | PDF Page 210] -->

Để hiểu khái niệm đồng chương trình, chúng ta hãy xét một cách nghĩ khác về chương trình con. Quan điểm được áp dụng trong mục trước là xem chương trình con đơn thuần như một sự mở rộng của phần cứng máy tính, được đưa vào nhằm tiết kiệm các dòng mã lệnh. Điều này có thể đúng, nhưng vẫn còn một góc nhìn khác: Chúng ta có thể xem chương trình chính và chương trình con như một *đội* gồm các chương trình, trong đó mỗi thành viên của đội có một công việc nhất định phải làm. Chương trình chính, trong quá trình thực hiện công việc của mình, sẽ kích hoạt chương trình con; chương trình con sẽ thực hiện chức năng riêng của nó rồi kích hoạt lại chương trình chính. Chúng ta có thể mở rộng trí tưởng tượng để tin rằng, dưới góc nhìn của chương trình con, khi thoát ra thì chính *nó* đang gọi chương trình *chính*; chương trình chính tiếp tục thực hiện nhiệm vụ của mình, rồi lại “thoát” về chương trình con. Chương trình con hoạt động, rồi lại gọi chương trình chính một lần nữa.

Triết lý nghe có vẻ hơi gượng ép này lại thực sự diễn ra đối với các đồng chương trình, nơi mà ta không thể phân biệt được cái nào là chương trình con của cái nào. Giả sử chúng ta có hai đồng chương trình `A` và `B`; khi lập trình `A`, ta có thể xem `B` là chương trình con của mình, nhưng khi lập trình `B`, ta lại có thể xem `A` là chương trình con của mình. Nghĩa là, trong đồng chương trình `A`, lệnh “`JMP B`” được dùng để kích hoạt đồng chương trình `B`. Trong đồng chương trình `B`, lệnh “`JMP A`” lại được dùng để kích hoạt lại đồng chương trình `A`. Bất cứ khi nào một đồng chương trình được kích hoạt, nó sẽ tiếp tục thực thi chương trình của mình ngay tại điểm mà hoạt động của nó bị tạm dừng lần gần nhất.

Chẳng hạn, hai đồng chương trình `A` và `B` có thể là hai chương trình chơi cờ vua. Chúng ta có thể kết hợp chúng lại để chúng tự đấu cờ với nhau.

Với `MIX`, việc liên kết như vậy giữa hai đồng chương trình `A` và `B` được thực hiện bằng cách đưa bốn lệnh sau vào chương trình:

$$
\begin{array}{lll@{\qquad\qquad}lll}
\texttt{A} & \texttt{STJ} & \texttt{BX} & \texttt{B} & \texttt{STJ} & \texttt{AX} \\
\texttt{AX} & \texttt{JMP} & \texttt{A1} & \texttt{BX} & \texttt{JMP} & \texttt{B1}
\end{array}
\tag{1}
$$

Cơ chế này đòi hỏi bốn chu kỳ máy cho mỗi lượt chuyển quyền điều khiển theo từng chiều. Ban đầu `AX` và `BX` được thiết lập để nhảy tới các vị trí khởi đầu của mỗi đồng chương trình, tức là `A1` và `B1`. Giả sử chúng ta khởi động đồng chương trình `A` trước, tại ô nhớ `A1`. Khi nó thực thi lệnh “`JMP B`” từ ô nhớ `A2` chẳng hạn, lệnh tại ô nhớ `B` sẽ lưu $\text{rJ}$ vào `AX`, khiến ô nhớ `AX` khi đó mang lệnh “`JMP A2+1`”. Lệnh trong `BX` đưa chúng ta tới ô nhớ `B1`, và sau khi đồng chương trình `B` bắt đầu thực thi, cuối cùng nó sẽ đi tới một lệnh “`JMP A`” tại ô nhớ `B2` chẳng hạn. Khi đó ta lưu $\text{rJ}$ vào `BX` và nhảy tới ô nhớ `A2+1`, tiếp tục việc thực thi của đồng chương trình `A` cho đến khi nó lại nhảy sang `B`, nơi sẽ lưu J vào `AX` và nhảy tới `B2+1`, v.v.

Sự khác biệt cốt lõi giữa liên kết chương trình chính – chương trình con và liên kết đồng chương trình – đồng chương trình, như có thể thấy qua việc nghiên cứu ví dụ trên, nằm ở chỗ chương trình con luôn được khởi chạy *tại điểm bắt đầu của nó*, vốn thường là một vị trí cố định; còn chương trình chính hoặc một đồng chương trình thì luôn được khởi chạy *tại vị trí nằm ngay sau* nơi nó tạm dừng lần gần nhất.

Trong thực tế, các đồng chương trình nảy sinh một cách tự nhiên nhất khi chúng gắn liền với các thuật toán nhập và xuất dữ liệu. Ví dụ, giả sử nhiệm vụ của đồng chương trình `A` là đọc các thẻ đục lỗ và thực hiện một phép biến đổi nào đó trên dữ liệu đầu vào, rút gọn nó thành một dãy các mục dữ liệu (item). Một đồng chương trình khác, mà chúng ta sẽ gọi là `B`, thực hiện việc xử lý tiếp theo trên các mục dữ liệu này và in ra kết quả; `B` sẽ định kỳ yêu cầu các mục dữ liệu đầu vào kế tiếp do `A` tìm được. Như vậy, đồng chương trình `B` nhảy sang `A` bất cứ khi nào nó

<!-- [Vol. 1 | Book Page 195 | PDF Page 211] -->

cần mục dữ liệu đầu vào tiếp theo, và đồng chương trình `A` nhảy sang `B` bất cứ khi nào tìm được một mục dữ liệu đầu vào. Độc giả có thể nói: “Ồ, `B` là chương trình chính còn `A` chỉ đơn thuần là một *chương trình con* làm nhiệm vụ nhập dữ liệu.” Tuy nhiên, nhận định này trở nên kém xác đáng hơn khi tiến trình `A` rất phức tạp; thực vậy, chúng ta hoàn toàn có thể hình dung `A` là chương trình chính và `B` là chương trình con làm nhiệm vụ xuất dữ liệu, mà mô tả ở trên vẫn hoàn toàn đúng. Tính hữu ích của ý tưởng đồng chương trình nổi bật lên ở khoảng giữa hai thái cực này, khi cả `A` lẫn `B` đều phức tạp và mỗi bên đều gọi bên kia tại rất nhiều vị trí. Khá khó để tìm được những ví dụ ngắn gọn, đơn giản về đồng chương trình mà vẫn minh họa được tầm quan trọng của ý tưởng này; những ứng dụng đồng chương trình hữu ích nhất nhìn chung đều khá dài.

Để nghiên cứu các đồng chương trình trong thực tế hoạt động, chúng ta hãy xét một ví dụ tự tạo. Giả sử chúng ta muốn viết một chương trình dịch từ một mã này sang một mã khác. Mã đầu vào cần dịch là một dãy các ký tự chữ-số (alphameric) kết thúc bằng một dấu chấm, chẳng hạn như

$$
\texttt{A2B5E3426FG0ZYW3210PQ89R.} \tag{2}
$$

Dãy này đã được đục lỗ lên các thẻ; các cột trống xuất hiện trên những thẻ này sẽ được bỏ qua. Đầu vào được hiểu như sau, tính từ trái sang phải: Nếu ký tự tiếp theo là một chữ số $0, 1, \dots, 9$, giả sử là $n$, thì nó biểu thị $(n + 1)$ lần lặp lại của ký tự ngay sau đó, bất kể ký tự theo sau đó có phải là chữ số hay không. Một ký tự không phải chữ số thì chỉ biểu thị chính nó. Đầu ra của chương trình của chúng ta sẽ bao gồm dãy ký tự được quy định theo cách này và được tách thành từng nhóm ba ký tự một, cho đến khi xuất hiện dấu chấm; nhóm cuối cùng có thể có ít hơn ba ký tự. Ví dụ, (2) cần được chương trình của chúng ta dịch thành

$$
\texttt{ABB BEE EEE E44 446 66F GZY W22 220 0PQ 999 999 999 R.} \tag{3}
$$

Lưu ý rằng `3426F` không có nghĩa là 3427 lần lặp lại chữ cái `F`; nó có nghĩa là 4 chữ số bốn và 3 chữ số sáu theo sau bởi `F`. Nếu dãy đầu vào là ‘`1.`’, thì đầu ra chỉ đơn giản là ‘`.`’, chứ không phải ‘`..`’, bởi vì dấu chấm đầu tiên đã kết thúc đầu ra. Chương trình của chúng ta cần đục lỗ kết quả đầu ra lên các thẻ, với mười sáu nhóm ba ký tự trên mỗi thẻ trừ thẻ cuối cùng (có thể ít hơn).

Để thực hiện việc dịch này, chúng ta sẽ viết hai đồng chương trình và một chương trình con. Chương trình con, có tên là `NEXTCHAR`, được thiết kế để tìm các ký tự khác khoảng trắng của đầu vào, và đưa ký tự tiếp theo như vậy vào thanh ghi A:

$$
\begin{array}{rllll}
\textit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINE FOR CHARACTER INPUT}} \\
\textit{02} & \texttt{READER} & \texttt{EQU} & \texttt{16} & \text{Số hiệu thiết bị của máy đọc thẻ} \\
\textit{03} & \texttt{INPUT} & \texttt{ORIG} & \texttt{*+16} & \text{Vùng nhớ chứa các thẻ đầu vào} \\
\textit{04} & \texttt{NEXTCHAR} & \texttt{STJ} & \texttt{9F} & \text{Lối vào chương trình con} \\
\textit{05} & & \texttt{JXNZ} & \texttt{3F} & \text{Ban đầu } \text{rX} = 0 \\
\textit{06} & \texttt{1H} & \texttt{J6N} & \texttt{2F} & \text{Ban đầu } \text{rI6} = 0 \\
\textit{07} & & \texttt{IN} & \texttt{INPUT(READER)} & \text{Đọc thẻ tiếp theo.} \\
\textit{08} & & \texttt{JBUS} & \texttt{*(READER)} & \text{Chờ đọc xong.} \\
\textit{09} & & \texttt{ENN6} & \texttt{16} & \text{Cho rI6 trỏ tới từ máy đầu tiên.} \\
\textit{10} & \texttt{2H} & \texttt{LDX} & \texttt{INPUT+16,6} & \text{Lấy từ máy tiếp theo của đầu vào.} \\
\textit{11} & & \texttt{INC6} & \texttt{1} & \text{Tăng con trỏ.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 196 | PDF Page 212] -->

$$
\begin{array}{rllll}
\textit{12} & \texttt{3H} & \texttt{ENTA} & \texttt{0} & \\
\textit{13} & & \texttt{SLAX} & \texttt{1} & \text{Ký tự tiếp theo} \rightarrow \text{rA.} \\
\textit{14} & \texttt{9H} & \texttt{JANZ} & \texttt{*} & \text{Bỏ qua các khoảng trắng.} \\
\textit{15} & & \texttt{JMP} & \texttt{NEXTCHAR+1} & \blacksquare
\end{array}
$$

Chương trình con này có các đặc trưng sau:

$$
\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP NEXTCHAR}. \\
\text{Điều kiện đầu vào:} &\quad \text{rX} = \text{các ký tự chưa được dùng; rI6 trỏ tới từ máy tiếp theo, hoặc} \\
&\quad \text{rI6} = 0 \text{ cho biết cần phải đọc một thẻ mới.} \\
\text{Điều kiện đầu ra:} &\quad \text{rA} = \text{ký tự khác khoảng trắng tiếp theo của đầu vào; rX và rI6 được} \\
&\quad \text{thiết lập cho lần gọi tiếp theo vào }\texttt{NEXTCHAR}.
\end{aligned}
$$

Đồng chương trình thứ nhất của chúng ta, gọi là `IN`, tìm các ký tự của mã đầu vào với số lần lặp lại thích hợp. Ban đầu nó bắt đầu tại ô nhớ `IN1`:

$$
\begin{array}{rllll}
\textit{16} & \texttt{*} & \multicolumn{3}{l}{\texttt{FIRST COROUTINE}} \\
\textit{17} & \texttt{2H} & \texttt{INCA} & \texttt{30} & \text{Tìm thấy ký tự không phải chữ số} \\
\textit{18} & & \texttt{JMP} & \texttt{OUT} & \text{Gửi nó tới đồng chương trình }\texttt{OUT}. \\
\textit{19} & \texttt{IN1} & \texttt{JMP} & \texttt{NEXTCHAR} & \text{Lấy ký tự.} \\
\textit{20} & & \texttt{DECA} & \texttt{30} & \\
\textit{21} & & \texttt{JAN} & \texttt{2B} & \text{Có phải là chữ cái không?} \\
\textit{22} & & \texttt{CMPA} & \texttt{=10=} & \\
\textit{23} & & \texttt{JGE} & \texttt{2B} & \text{Có phải là ký tự đặc biệt không?} \\
\textit{24} & & \texttt{STA} & \texttt{*+1(0:2)} & \text{Tìm thấy chữ số } n \\
\textit{25} & & \texttt{ENT5} & \texttt{*} & \text{rI5} \leftarrow n. \\
\textit{26} & & \texttt{JMP} & \texttt{NEXTCHAR} & \text{Lấy ký tự tiếp theo.} \\
\textit{27} & & \texttt{JMP} & \texttt{OUT} & \text{Gửi nó tới đồng chương trình }\texttt{OUT}. \\
\textit{28} & & \texttt{DEC5} & \texttt{1} & \text{Giảm } n \text{ đi 1.} \\
\textit{29} & & \texttt{J5NN} & \texttt{*-2} & \text{Lặp lại nếu cần.} \\
\textit{30} & & \texttt{JMP} & \texttt{IN1} & \text{Bắt đầu chu trình mới.}\quad\blacksquare
\end{array}
$$

(Hãy nhớ rằng trong bảng mã ký tự của `MIX`, các chữ số 0–9 có mã là 30–39.) Đồng chương trình này có các đặc trưng sau:

$$
\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP IN}. \\
\text{Điều kiện đầu ra (khi} & \\
\text{nhảy sang }\texttt{OUT}\text{):} &\quad \text{rA} = \text{ký tự tiếp theo của đầu vào với số lần lặp thích hợp; rI4} \\
&\quad \text{không đổi so với giá trị lúc đi vào.} \\
\text{Điều kiện đầu vào} & \\
\text{(khi quay lại):} &\quad \text{rA, rX, rI5, rI6 cần được giữ nguyên như giá trị của chúng} \\
&\quad \text{ở lần thoát ra gần nhất.}
\end{aligned}
$$

Đồng chương trình còn lại, gọi là `OUT`, xếp mã vào các nhóm ba ký tự và đục lỗ lên thẻ. Ban đầu nó bắt đầu tại `OUT1`:

$$
\begin{array}{rllll}
\textit{31} & \texttt{*} & \multicolumn{3}{l}{\texttt{SECOND COROUTINE}} \\
\textit{32} & & \texttt{ALF} & & \text{Hằng số dùng để xóa trắng} \\
\textit{33} & \texttt{OUTPUT} & \texttt{ORIG} & \texttt{*+16} & \text{Vùng đệm cho kết quả} \\
\textit{34} & \texttt{PUNCH} & \texttt{EQU} & \texttt{17} & \text{Số hiệu thiết bị của máy đục lỗ thẻ} \\
\textit{35} & \texttt{OUT1} & \texttt{ENT4} & \texttt{-16} & \text{Bắt đầu thẻ đầu ra mới.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 197 | PDF Page 213] -->

$$
\begin{array}{rllll}
\textit{36} & & \texttt{ENT1} & \texttt{OUTPUT} & \\
\textit{37} & & \texttt{MOVE} & \texttt{-1,1(16)} & \text{Đặt vùng đầu ra thành khoảng trắng.} \\
\textit{38} & \texttt{1H} & \texttt{JMP} & \texttt{IN} & \text{Lấy ký tự đã dịch tiếp theo.} \\
\textit{39} & & \texttt{STA} & \texttt{OUTPUT+16,4(1:1)} & \text{Lưu nó vào trường (1:1).} \\
\textit{40} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Có phải là “.” không?} \\
\textit{41} & & \texttt{JE} & \texttt{9F} & \\
\textit{42} & & \texttt{JMP} & \texttt{IN} & \text{Nếu không, lấy ký tự khác.} \\
\textit{43} & & \texttt{STA} & \texttt{OUTPUT+16,4(2:2)} & \text{Lưu nó vào trường (2:2).} \\
\textit{44} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Có phải là “.” không?} \\
\textit{45} & & \texttt{JE} & \texttt{9F} & \\
\textit{46} & & \texttt{JMP} & \texttt{IN} & \text{Nếu không, lấy ký tự khác.} \\
\textit{47} & & \texttt{STA} & \texttt{OUTPUT+16,4(3:3)} & \text{Lưu nó vào trường (3:3).} \\
\textit{48} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Có phải là “.” không?} \\
\textit{49} & & \texttt{JE} & \texttt{9F} & \\
\textit{50} & & \texttt{INC4} & \texttt{1} & \text{Chuyển sang từ máy tiếp theo trong vùng đệm đầu ra.} \\
\textit{51} & & \texttt{J4N} & \texttt{1B} & \text{Đã hết thẻ chưa?} \\
\textit{52} & \texttt{9H} & \texttt{OUT} & \texttt{OUTPUT(PUNCH)} & \text{Nếu rồi, đục lỗ thẻ đó.} \\
\textit{53} & & \texttt{JBUS} & \texttt{*(PUNCH)} & \text{Chờ thực hiện xong.} \\
\textit{54} & & \texttt{JNE} & \texttt{OUT1} & \text{Quay lại xử lý tiếp, trừ phi} \\
\textit{55} & & \texttt{HLT} & & \quad\text{đã gặp dấu “.”.} \\
\textit{56} & \texttt{PERIOD} & \texttt{ALF} & \texttt{␣␣␣␣.} & \blacksquare
\end{array}
$$

Đồng chương trình này có các đặc trưng sau:

$$
\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP OUT}. \\
\text{Điều kiện đầu ra (khi} & \\
\text{nhảy sang }\texttt{IN}\text{):} &\quad \text{rA, rX, rI5, rI6 không đổi so với giá trị lúc đi vào; rI1} \\
&\quad \text{có thể bị ảnh hưởng; ký tự trước đó đã được ghi vào đầu ra.} \\
\text{Điều kiện đầu vào} & \\
\text{(khi quay lại):} &\quad \text{rA} = \text{ký tự tiếp theo của đầu vào với số lần lặp thích hợp; rI4} \\
&\quad \text{không đổi so với giá trị ở lần thoát ra gần nhất.}
\end{aligned}
$$

Để hoàn tất chương trình, chúng ta cần viết phần liên kết đồng chương trình (xem (1)) và cung cấp phần khởi tạo thích hợp. Việc khởi tạo các đồng chương trình thường hơi lắt léo một chút, mặc dù không thực sự khó.

$$
\begin{array}{rllll}
\textit{57} & \texttt{*} & \multicolumn{3}{l}{\texttt{INITIALIZATION AND LINKAGE}} \\
\textit{58} & \texttt{START} & \texttt{ENT6} & \texttt{0} & \text{Khởi tạo rI6 cho }\texttt{NEXTCHAR}. \\
\textit{59} & & \texttt{ENTX} & \texttt{0} & \text{Khởi tạo rX cho }\texttt{NEXTCHAR}. \\
\textit{60} & & \texttt{JMP} & \texttt{OUT1} & \text{Bắt đầu với }\texttt{OUT}\text{ (xem bài tập 2).} \\
\textit{61} & \texttt{OUT} & \texttt{STJ} & \texttt{INX} & \text{Liên kết đồng chương trình} \\
\textit{62} & \texttt{OUTX} & \texttt{JMP} & \texttt{OUT1} & \\
\textit{63} & \texttt{IN} & \texttt{STJ} & \texttt{OUTX} & \\
\textit{64} & \texttt{INX} & \texttt{JMP} & \texttt{IN1} & \\
\textit{65} & & \texttt{END} & \texttt{START} & \blacksquare
\end{array}
$$

Đến đây chương trình đã hoàn chỉnh. Độc giả nên nghiên cứu kỹ chương trình này, đặc biệt lưu ý cách mà mỗi đồng chương trình có thể được viết một cách độc lập như thể đồng chương trình kia là chương trình con của nó.

<!-- [Vol. 1 | Book Page 198 | PDF Page 214] -->

Các điều kiện đầu vào và đầu ra của hai đồng chương trình `IN` và `OUT` ăn khớp hoàn hảo với nhau trong chương trình trên. Nhìn chung, không phải lúc nào chúng ta cũng may mắn như vậy, và phần liên kết đồng chương trình khi đó sẽ phải bao gồm thêm các lệnh để nạp và lưu các thanh ghi thích hợp. Ví dụ, nếu `OUT` làm hỏng nội dung của thanh ghi A, thì phần liên kết đồng chương trình sẽ trở thành

$$
\begin{array}{llll}
\texttt{OUT} & \texttt{STJ} & \texttt{INX} & \\
& \texttt{STA} & \texttt{HOLDA} & \text{Lưu A khi rời khỏi }\texttt{IN}. \\
\texttt{OUTX} & \texttt{JMP} & \texttt{OUT1} & \\
\texttt{IN} & \texttt{STJ} & \texttt{OUTX} & \\
& \texttt{LDA} & \texttt{HOLDA} & \text{Khôi phục A khi rời khỏi }\texttt{OUT}. \\
\texttt{INX} & \texttt{JMP} & \texttt{IN1} & \blacksquare
\end{array}
\tag{4}
$$

Có một mối liên hệ quan trọng giữa các đồng chương trình và *các thuật toán nhiều lượt duyệt* (*multiple-pass algorithms*). Chẳng hạn, quá trình dịch mà chúng ta vừa mô tả có thể được thực hiện trong hai lượt duyệt (pass) riêng biệt: Trước hết chúng ta có thể chỉ chạy riêng đồng chương trình `IN`, áp dụng nó lên toàn bộ dữ liệu đầu vào và ghi từng ký tự với số lần lặp lại thích hợp lên băng từ. Sau khi việc này hoàn tất, chúng ta có thể tua lại băng từ rồi chỉ chạy riêng đồng chương trình `OUT`, lấy các ký tự từ băng từ ra theo từng nhóm ba ký tự. Cách làm này sẽ được gọi là một quá trình “hai lượt duyệt” (“two-pass”). (Theo trực giác, một “lượt duyệt” biểu thị một lần quét trọn vẹn qua dữ liệu đầu vào. Định nghĩa này chưa thật chính xác, và trong nhiều thuật toán, số lượt duyệt được thực hiện hoàn toàn không rõ ràng; nhưng khái niệm trực giác về “lượt duyệt” vẫn rất hữu ích bất chấp tính mơ hồ của nó.)

Hình 22(a) minh họa một quá trình bốn lượt duyệt. Khá thường xuyên, chúng ta sẽ thấy rằng cùng một quá trình đó có thể được thực hiện chỉ trong một lượt duyệt duy nhất, như thể hiện ở phần (b) của hình vẽ, nếu chúng ta thay thế bốn lượt duyệt `A`, `B`, `C`, `D` bằng bốn đồng chương trình `A`, `B`, `C`, `D` tương ứng. Đồng chương trình `A` sẽ nhảy sang `B` vào lúc mà lượt duyệt `A` đáng lẽ ghi một mục dữ liệu đầu ra lên băng từ 1; đồng chương trình `B` sẽ nhảy sang `A` vào lúc mà lượt duyệt `B` đáng lẽ đọc một mục dữ liệu đầu vào từ băng từ 1, và `B` sẽ nhảy sang `C` vào lúc mà lượt duyệt `B` đáng lẽ ghi một mục dữ liệu đầu ra lên băng từ 2; v.v. Người dùng UNIX sẽ nhận ra đây chính là một “đường ống” (“pipe”), được ký hiệu bởi “`PassA | PassB | PassC | PassD`”. Các chương trình cho các Lượt duyệt A, B, và C đôi khi được gọi là các “bộ lọc” (“filters”).

Ngược lại, một quá trình được thực hiện bởi $n$ đồng chương trình thường có thể được biến đổi thành một quá trình $n$ lượt duyệt. Do sự tương ứng này, rất đáng để so sánh các thuật toán nhiều lượt duyệt với các thuật toán một lượt duyệt.

a) *Sự khác biệt về mặt tâm lý*. Một thuật toán nhiều lượt duyệt nhìn chung dễ sáng tạo và dễ hiểu hơn so với một thuật toán một lượt duyệt cho cùng bài toán đó. Việc chia nhỏ một quá trình thành một chuỗi các bước nhỏ diễn ra nối tiếp nhau sẽ dễ lĩnh hội hơn so với một quá trình phức tạp trong đó nhiều phép biến đổi diễn ra đồng thời.

Ngoài ra, nếu đang phải giải quyết một bài toán rất lớn và có nhiều người cùng hợp tác để xây dựng một chương trình máy tính, thì thuật toán nhiều lượt duyệt mang lại một cách tự nhiên để phân chia công việc.

Những ưu điểm này của thuật toán nhiều lượt duyệt cũng hiện diện ở các đồng chương trình, bởi lẽ mỗi đồng chương trình có thể được viết gần như tách biệt với các đồng chương trình khác, và cơ chế liên kết sẽ biến một thuật toán bề ngoài có vẻ là nhiều lượt duyệt thành một quá trình một lượt duyệt duy nhất.

<!-- [Vol. 1 | Book Page 199 | PDF Page 215] -->

![Hình 22. Các lượt duyệt: (a) thuật toán bốn lượt duyệt, và (b) thuật toán một lượt duyệt.](../../assets/vol1/fig_01_22_passes_coroutines.png)

**Hình 22.** Các lượt duyệt: (a) thuật toán bốn lượt duyệt, và (b) thuật toán một lượt duyệt.

b) *Sự khác biệt về thời gian*. Thời gian cần thiết để đóng gói (pack), ghi, đọc, và giải nén (unpack) dữ liệu trung gian truyền qua lại giữa các lượt duyệt (ví dụ như thông tin trên các băng từ trong Hình 22) sẽ được loại bỏ trong thuật toán một lượt duyệt. Vì lý do này, thuật toán một lượt duyệt sẽ chạy nhanh hơn.

c) *Sự khác biệt về không gian*. Thuật toán một lượt duyệt đòi hỏi không gian để chứa tất cả các chương trình trong bộ nhớ cùng một lúc, trong khi thuật toán nhiều lượt duyệt chỉ đòi hỏi không gian cho từng chương trình một tại mỗi thời điểm. Yêu cầu này có thể ảnh hưởng tới tốc độ, thậm chí còn ở mức độ lớn hơn cả những gì được nêu trong nhận định (b). Chẳng hạn, nhiều máy tính có một lượng hạn chế “bộ nhớ nhanh” và một lượng lớn hơn bộ nhớ chậm hơn; nếu mỗi lượt duyệt vừa khít với bộ nhớ nhanh, thì kết quả sẽ nhanh hơn đáng kể so với việc dùng các đồng chương trình trong một lượt duyệt duy nhất (vì việc sử dụng các đồng chương trình có lẽ sẽ buộc phần lớn chương trình phải nằm trong bộ nhớ chậm hơn hoặc phải liên tục hoán đổi ra vào bộ nhớ nhanh).

Đôi khi có nhu cầu thiết kế các thuật toán cho nhiều cấu hình máy tính cùng một lúc, trong đó một số cấu hình có dung lượng bộ nhớ lớn hơn những cấu hình khác. Trong những trường hợp như vậy, ta có thể viết chương trình dưới dạng các đồng chương trình, và để kích thước bộ nhớ quyết định số lượt duyệt: Nạp cùng lúc nhiều đồng chương trình nhất có thể, và cung cấp các chương trình con nhập hoặc xuất cho những mắt xích còn thiếu.

Mặc dù mối liên hệ này giữa các đồng chương trình và các lượt duyệt là rất quan trọng, chúng ta vẫn cần nhớ rằng không phải lúc nào các ứng dụng đồng chương trình cũng có thể tách thành các thuật toán nhiều lượt duyệt. Nếu đồng chương trình `B` nhận đầu vào từ `A` đồng thời cũng gửi trả lại thông tin thiết yếu cho `A`, giống như trong ví dụ đấu cờ vua đã nhắc tới ở trên, thì chuỗi hành động đó không thể nào chuyển đổi thành lượt duyệt `A` theo sau bởi lượt duyệt `B` được.

Ngược lại, rõ ràng là một số thuật toán nhiều lượt duyệt không thể chuyển đổi thành các đồng chương trình. Một số thuật toán về bản chất đã là nhiều lượt duyệt; chẳng hạn, lượt duyệt thứ hai có thể đòi hỏi thông tin tích lũy từ lượt duyệt thứ nhất (như tổng

<!-- [Vol. 1 | Book Page 200 | PDF Page 216] -->

số lần xuất hiện của một từ nào đó trong dữ liệu đầu vào). Có một câu chuyện cười cũ rất đáng lưu ý về khía cạnh này:

> *Bà cụ nhỏ nhắn, đi xe buýt.* “Cậu bé ơi, cháu có thể chỉ cho bà làm sao để xuống ở phố Pasadena được không?”
> *Cậu bé.* “Bà cứ để ý cháu nhé, và xuống trước cháu hai trạm.”

(Điểm hài hước ở đây là cậu bé đã đưa ra một thuật toán hai lượt duyệt.)

Bấy nhiêu về các thuật toán nhiều lượt duyệt là đủ. Chúng ta sẽ còn bắt gặp thêm các ví dụ về đồng chương trình ở nhiều nơi xuyên suốt cuốn sách này, chẳng hạn như làm một phần của các cơ chế đệm (buffering) trong Mục 1.4.4. Đồng chương trình cũng đóng một vai trò quan trọng trong việc mô phỏng hệ thống rời rạc; xem Mục 2.2.5. Ý tưởng quan trọng về *các đồng chương trình nhân bản* (*replicated coroutines*) được thảo luận trong Chương 8, và một số ứng dụng thú vị của ý tưởng này có thể được tìm thấy trong Chương 10.

### BÀI TẬP

**1.** $[10]$ Hãy giải thích tại sao các ví dụ ngắn gọn, đơn giản về đồng chương trình lại khó tìm đối với tác giả của một cuốn sách giáo khoa.

► **2.** $[20]$ Chương trình trong bài khởi động đồng chương trình `OUT` trước. Điều gì sẽ xảy ra nếu `IN` được thực thi trước — tức là nếu dòng 60 được đổi từ “`JMP OUT1`” thành “`JMP IN1`”?

**3.** $[20]$ Đúng hay sai: Cả ba lệnh “`CMPA PERIOD`” bên trong `OUT` đều có thể được lược bỏ mà chương trình vẫn hoạt động đúng. (Hãy quan sát thật kỹ.)

**4.** $[20]$ Hãy chỉ ra cách thức liên kết đồng chương trình tương tự như (1) có thể được viết cho các máy tính thực tế mà bạn quen thuộc.

**5.** $[15]$ Giả sử cả hai đồng chương trình `IN` và `OUT` đều muốn nội dung của thanh ghi A được giữ nguyên vẹn giữa lúc thoát ra và lúc đi vào lại; nói cách khác, giả sử rằng bất cứ nơi nào lệnh “`JMP IN`” xuất hiện bên trong `OUT`, nội dung của thanh ghi A đều không được thay đổi khi quyền điều khiển quay trở lại dòng kế tiếp, và cũng giả định tương tự đối với lệnh “`JMP OUT`” bên trong `IN`. Khi đó cần có cơ chế liên kết đồng chương trình như thế nào? (Hãy so sánh với (4).)

► **6.** $[22]$ Hãy đưa ra cơ chế liên kết đồng chương trình tương tự như (1) cho trường hợp có *ba* đồng chương trình `A`, `B`, và `C`, trong đó mỗi đồng chương trình đều có thể nhảy sang một trong hai đồng chương trình còn lại. (Bất cứ khi nào một đồng chương trình được kích hoạt, nó đều bắt đầu từ nơi nó vừa tạm dừng lần gần nhất.)

► **7.** $[30]$ Hãy viết một chương trình `MIX` *đảo ngược* quá trình dịch được thực hiện bởi chương trình trong bài; nghĩa là chương trình của bạn cần chuyển đổi các thẻ đục lỗ có dạng như (3) thành các thẻ đục lỗ có dạng như (2). Đầu ra phải là chuỗi ký tự ngắn nhất có thể, sao cho chữ số không đứng trước chữ `Z` trong (2) sẽ không thực sự được sinh ra từ (3).
