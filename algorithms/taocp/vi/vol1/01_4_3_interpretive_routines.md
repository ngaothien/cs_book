<!-- [Vol. 1 | Book Page 200 | PDF Page 216] -->

### 1.4.3. Chương trình thông dịch (Interpretive Routines)

Trong mục này chúng ta sẽ khảo sát một dạng chương trình máy tính phổ biến: *chương trình thông dịch* (*interpretive routine*, gọi tắt là *trình thông dịch* — *interpreter*). Một chương trình thông dịch là một chương trình máy tính thực hiện các lệnh của một chương trình khác, trong đó chương trình kia được viết bằng một ngôn ngữ nào đó giống ngôn ngữ máy. Ngôn ngữ giống ngôn ngữ máy ở đây có nghĩa là một cách biểu diễn các lệnh, mà mỗi lệnh thường có mã thao tác, địa chỉ, v.v. (Định nghĩa này, giống như hầu hết các định nghĩa về thuật ngữ máy tính ngày nay, không hoàn toàn chặt chẽ, và cũng không cần phải như vậy; chúng ta

<!-- [Vol. 1 | Book Page 201 | PDF Page 217] -->

không thể vạch ra một ranh giới rạch ròi để nói chính xác chương trình nào là trình thông dịch và chương trình nào không phải.)

Về mặt lịch sử, những trình thông dịch đầu tiên được xây dựng xoay quanh các ngôn ngữ giống ngôn ngữ máy được thiết kế đặc biệt cho việc lập trình đơn giản; những ngôn ngữ như vậy dễ sử dụng hơn so với ngôn ngữ máy thực sự. Sự trỗi dậy của các ngôn ngữ ký hiệu dành cho lập trình chẳng bao lâu sau đã xóa bỏ nhu cầu đối với những chương trình thông dịch kiểu đó, nhưng các trình thông dịch tuyệt nhiên không hề mai một. Trái lại, việc sử dụng chúng ngày càng phát triển, đến mức việc sử dụng hiệu quả các chương trình thông dịch có thể được coi là một trong những đặc trưng cốt yếu của lập trình hiện đại. Những ứng dụng mới của trình thông dịch chủ yếu xuất phát từ các lý do sau:

a) một ngôn ngữ giống ngôn ngữ máy có khả năng biểu diễn một chuỗi quyết định và hành động phức tạp theo cách nhỏ gọn và hiệu quả; và

b) một cách biểu diễn như vậy cung cấp phương thức tuyệt vời để giao tiếp giữa các lượt duyệt (pass) của một quá trình nhiều lượt duyệt.

Trong những trường hợp như vậy, các ngôn ngữ chuyên dụng giống ngôn ngữ máy được phát triển để sử dụng trong một chương trình cụ thể, và các chương trình viết bằng những ngôn ngữ đó thường chỉ do chính máy tính sinh ra. (Các lập trình viên chuyên gia ngày nay đồng thời cũng là những nhà thiết kế máy giỏi, bởi họ không chỉ tạo ra một chương trình thông dịch, mà còn định nghĩa cả một *máy ảo* — *virtual machine* — có ngôn ngữ được đem ra thông dịch.)

Kỹ thuật thông dịch còn có một ưu điểm nữa là tương đối độc lập với máy — chỉ cần viết lại trình thông dịch khi chuyển đổi sang máy tính khác. Hơn nữa, các công cụ hỗ trợ gỡ lỗi hữu ích có thể dễ dàng được tích hợp sẵn vào một hệ thống thông dịch.

Các ví dụ về trình thông dịch thuộc loại (a) xuất hiện ở nhiều nơi trong các phần sau của bộ sách này; chẳng hạn, hãy xem trình thông dịch đệ quy trong Chương 8 và "Cỗ máy phân tích cú pháp" ("Parsing Machine") trong Chương 10. Thông thường, chúng ta cần xử lý một tình huống trong đó phát sinh vô số trường hợp đặc biệt, tất cả đều na ná nhau nhưng lại không tuân theo một khuôn mẫu thực sự đơn giản nào.

Ví dụ, hãy xét việc viết một trình biên dịch đại số trong đó chúng ta muốn sinh ra các lệnh ngôn ngữ máy hiệu quả để cộng hai đại lượng với nhau. Có thể có mười lớp đại lượng (hằng số, biến đơn, ô nhớ tạm, biến có chỉ số, nội dung của thanh ghi tích lũy hoặc thanh ghi chỉ số, dấu phẩy tĩnh hoặc dấu phẩy động, v.v.) và sự kết hợp của tất cả các cặp sẽ tạo ra 100 trường hợp khác nhau. Sẽ cần một chương trình rất dài để thực hiện đúng công việc trong từng trường hợp. Giải pháp thông dịch cho bài toán này là tạo ra một ngôn ngữ chuyên biệt có các "lệnh" gói gọn trong một byte. Sau đó chúng ta chỉ việc chuẩn bị một bảng gồm 100 "chương trình" viết bằng ngôn ngữ này, trong đó lý tưởng nhất là mỗi chương trình nằm gọn trong một từ máy (word) duy nhất. Ý tưởng khi đó là chọn ra mục bảng thích hợp và thực thi chương trình tìm thấy ở đó. Kỹ thuật này vừa đơn giản vừa hiệu quả.

Một ví dụ về trình thông dịch thuộc loại (b) xuất hiện trong bài báo "Computer-Drawn Flowcharts" của D. E. Knuth, *CACM* **6** (1963), 555–563. Trong một chương trình nhiều lượt duyệt, các lượt duyệt trước phải truyền thông tin cho các lượt duyệt sau. Thông tin này thường được truyền đi hiệu quả nhất dưới dạng một ngôn ngữ giống ngôn ngữ máy, như một tập hợp các lệnh dành cho lượt duyệt sau; khi đó lượt duyệt sau chẳng qua chỉ là một chương trình thông dịch

<!-- [Vol. 1 | Book Page 202 | PDF Page 218] -->

chuyên dụng, còn lượt duyệt trước là một "trình biên dịch" chuyên dụng. Triết lý vận hành nhiều lượt duyệt này có thể được khắc họa là: *bảo* cho lượt duyệt sau biết phải làm gì bất cứ khi nào có thể, thay vì chỉ đơn thuần bày ra cho nó một đống dữ kiện rồi bắt nó tự *tìm cách suy ra* phải làm gì.

Một ví dụ khác về trình thông dịch loại (b) xuất hiện trong mối liên hệ với các trình biên dịch cho những ngôn ngữ đặc biệt. Nếu ngôn ngữ đó bao gồm nhiều tính năng không dễ thực hiện trực tiếp trên máy ngoại trừ việc gọi chương trình con, thì các chương trình đích thu được sẽ là những chuỗi lời gọi chương trình con rất dài. Điều này sẽ xảy ra, chẳng hạn, nếu ngôn ngữ đó chủ yếu xoay quanh số học đa độ chính xác (multiple precision arithmetic). Trong trường hợp như vậy, chương trình đích sẽ ngắn hơn đáng kể nếu được biểu diễn bằng một ngôn ngữ thông dịch. Hãy xem, ví dụ, cuốn sách *ALGOL 60 Implementation* của B. Randell và L. J. Russell (New York: Academic Press, 1964), trong đó mô tả một trình biên dịch dịch từ ALGOL 60 sang một ngôn ngữ thông dịch, đồng thời mô tả cả trình thông dịch cho ngôn ngữ đó; và xem bài "An ALGOL 60 Compiler" của Arthur Evans, Jr., *Ann. Rev. Auto. Programming* **4** (1964), 87–124, để biết các ví dụ về những chương trình thông dịch được sử dụng *ngay bên trong* một trình biên dịch. Sự xuất hiện của các máy tính vi chương trình (microprogrammed machines) và các vi mạch tích hợp chuyên dụng càng làm cho cách tiếp cận thông dịch này trở nên giá trị hơn.

Chương trình $\TeX$, vốn đã tạo ra các trang của cuốn sách mà bạn đang đọc, đã chuyển đổi một tệp chứa văn bản của mục này sang một ngôn ngữ thông dịch có tên là định dạng $\text{DVI}$, do D. R. Fuchs thiết kế vào năm 1979. [Xem D. E. Knuth, *TeX: The Program* (Reading, Mass.: Addison–Wesley, 1986), Phần 31.] Tệp $\text{DVI}$ do $\TeX$ tạo ra sau đó được xử lý bởi một trình thông dịch có tên là `dvips`, do T. G. Rokicki viết, và được chuyển đổi thành một tệp chứa các lệnh trong một ngôn ngữ thông dịch khác gọi là PostScript$^\circledR$ [Adobe Systems Inc., *PostScript Language Reference Manual*, ấn bản lần 2 (Reading, Mass.: Addison–Wesley, 1990)]. Tệp PostScript được gửi tới nhà xuất bản, nhà xuất bản gửi nó tới nhà in thương mại, và nhà in đã dùng một trình thông dịch PostScript để chế bản in. Quy trình ba lượt duyệt này minh họa cho các trình thông dịch loại (b); bản thân $\TeX$ cũng bao gồm một trình thông dịch nhỏ thuộc loại (a) để xử lý thông tin nối chữ (ligature) và căn chỉnh khoảng cách ký tự (kerning) cho các ký tự của từng phông chữ [*TeX: The Program*, §545].

Còn có một cách khác để nhìn nhận một chương trình viết bằng ngôn ngữ thông dịch: Nó có thể được coi như một chuỗi các lời gọi chương trình con nối tiếp nhau. Một chương trình như vậy trên thực tế có thể được trải ra thành một chuỗi dài các lời gọi chương trình con, và ngược lại, một chuỗi như thế thường có thể được nén lại thành một dạng mã hóa dễ dàng thông dịch. Những ưu điểm của kỹ thuật thông dịch là tính nhỏ gọn của biểu diễn, tính độc lập với máy, và khả năng chẩn đoán lỗi được nâng cao. Một trình thông dịch thường có thể được viết sao cho lượng thời gian tiêu tốn vào bản thân việc giải mã lệnh và rẽ nhánh tới thủ tục thích hợp là không đáng kể.

#### 1.4.3.1. Bộ mô phỏng `MIX`

Khi ngôn ngữ đưa vào một chương trình thông dịch lại chính là ngôn ngữ máy của một máy tính khác, trình thông dịch đó thường được gọi là một *bộ mô phỏng* (*simulator*, hoặc đôi khi là *bộ giả lập* — *emulator*).

Theo ý kiến của tác giả, đã có quá nhiều thời gian của các lập trình viên bị tiêu tốn vào việc viết những bộ mô phỏng như vậy và cũng có quá nhiều thời gian máy tính bị

<!-- [Vol. 1 | Book Page 203 | PDF Page 219] -->

lãng phí vào việc sử dụng chúng. Động lực tạo ra các bộ mô phỏng rất đơn giản: Một trung tâm máy tính mua một cỗ máy mới nhưng vẫn muốn chạy các chương trình đã viết cho máy cũ (thay vì viết lại các chương trình đó). Tuy nhiên, cách làm này thường tốn kém hơn và cho kết quả tồi hơn so với việc thuê tạm thời một đội ngũ lập trình viên chuyên trách để lập trình lại. Chẳng hạn, tác giả từng tham gia vào một dự án lập trình lại như vậy, và một lỗi nghiêm trọng đã được phát hiện trong chương trình gốc vốn đã được sử dụng suốt nhiều năm; chương trình mới chạy nhanh gấp năm lần chương trình cũ, bên cạnh việc lần đầu tiên cho ra kết quả đúng! (Không phải mọi bộ mô phỏng đều tệ; ví dụ, nhà sản xuất máy tính thường thu được nhiều lợi ích khi mô phỏng một cỗ máy mới trước khi nó được chế tạo xong, để phần mềm cho máy mới có thể được phát triển sớm nhất có thể. Nhưng đó là một ứng dụng rất chuyên biệt.) Một ví dụ cực đoan về việc sử dụng kém hiệu quả các bộ mô phỏng máy tính là câu chuyện có thật về việc máy $A$ mô phỏng máy $B$ đang chạy một chương trình mô phỏng máy $C$! Đó chính là cách biến một cỗ máy tính lớn, đắt tiền lại cho ra kết quả tồi tệ hơn cả người anh em rẻ tiền của nó.

Xét tất cả những điều trên, tại sao một bộ mô phỏng như thế lại xuất hiện trong cuốn sách này? Có hai lý do:

a) Bộ mô phỏng mà chúng ta sẽ mô tả dưới đây là một ví dụ tốt về một chương trình thông dịch điển hình; các kỹ thuật cơ bản được sử dụng trong các trình thông dịch đều được minh họa tại đây. Nó cũng minh họa việc sử dụng các chương trình con trong một chương trình có độ dài vừa phải.

b) Chúng ta sẽ mô tả một bộ mô phỏng máy tính `MIX`, được viết bằng (trớ trêu thay) chính ngôn ngữ `MIX`. Điều này sẽ tạo điều kiện thuận lợi cho việc viết các bộ mô phỏng `MIX` trên hầu hết các máy tính vốn có cấu trúc tương tự; mã lệnh của chương trình của chúng ta cố tình tránh lạm dụng các tính năng đặc thù của `MIX`. Một bộ mô phỏng `MIX` sẽ rất có ích như một công cụ hỗ trợ giảng dạy đi kèm với cuốn sách này và có thể cả những cuốn sách khác.

Các bộ mô phỏng máy tính như mô tả trong mục này cần được phân biệt với *các bộ mô phỏng hệ thống rời rạc* (*discrete system simulators*). Bộ mô phỏng hệ thống rời rạc là những chương trình quan trọng sẽ được thảo luận trong Mục 2.2.5.

Bây giờ chúng ta hãy bắt tay vào nhiệm vụ viết một bộ mô phỏng `MIX`. Đầu vào cho chương trình của chúng ta sẽ là một dãy các lệnh và dữ liệu `MIX`, được lưu trong các ô nhớ $0000$–$3499$. Chúng ta muốn bắt chước chính xác hành vi phần cứng của `MIX`, giả vờ như chính `MIX` đang thông dịch những lệnh đó; như vậy, chúng ta muốn hiện thực hóa các đặc tả đã được đề ra trong Mục 1.3.1. Chẳng hạn, chương trình của chúng ta sẽ duy trì một biến gọi là `AREG` dùng để lưu độ lớn của thanh ghi A được mô phỏng; một biến khác, `SIGNA`, sẽ lưu dấu tương ứng. Một biến gọi là `CLOCK` sẽ ghi lại số đơn vị thời gian `MIX` mô phỏng đã trôi qua trong suốt quá trình thực thi chương trình được mô phỏng.

Cách đánh số các lệnh `LDA`, `LD1`, $\dots$, `LDX` và các lệnh tương tự khác của `MIX` gợi ý rằng chúng ta nên lưu nội dung mô phỏng của các thanh ghi này trong các ô nhớ liên tiếp nhau như sau:

$$\texttt{AREG}, \ \texttt{I1REG}, \ \texttt{I2REG}, \ \texttt{I3REG}, \ \texttt{I4REG}, \ \texttt{I5REG}, \ \texttt{I6REG}, \ \texttt{XREG}, \ \texttt{JREG}, \ \texttt{ZERO}.$$

Ở đây `ZERO` là một "thanh ghi" luôn chứa toàn số không tại mọi thời điểm. Vị trí của `JREG` và `ZERO` được gợi ý bởi mã số thao tác (op-code) của hai lệnh `STJ` và `STZ`.

<!-- [Vol. 1 | Book Page 204 | PDF Page 220] -->

Để nhất quán với triết lý viết bộ mô phỏng như thể nó không thực sự được chạy trên phần cứng `MIX`, chúng ta sẽ xử lý các dấu như những thành phần độc lập của thanh ghi. Chẳng hạn, nhiều máy tính không thể biểu diễn số "âm không" ($-0$), trong khi `MIX` chắc chắn làm được; vì vậy chúng ta sẽ luôn xử lý dấu một cách đặc biệt trong chương trình này. Các ô nhớ `AREG`, `I1REG`, $\dots$, `ZERO` sẽ luôn chứa giá trị tuyệt đối của nội dung các thanh ghi tương ứng; một tập hợp các ô nhớ khác trong chương trình của chúng ta, gọi là `SIGNA`, `SIGN1`, $\dots$, `SIGNZ` sẽ chứa $+1$ hoặc $-1$, tùy thuộc vào việc dấu của thanh ghi tương ứng là cộng hay trừ.

Một chương trình thông dịch nhìn chung có một phần điều khiển trung tâm được gọi hoạt động xen giữa các lệnh được thông dịch. Trong trường hợp của chúng ta, chương trình sẽ chuyển tới ô nhớ `CYCLE` vào cuối mỗi lệnh được mô phỏng.

Thủ tục điều khiển thực hiện những công việc chung cho mọi lệnh, tách lệnh thành các phần khác nhau, và đặt các phần đó vào những nơi thuận tiện để sử dụng về sau. Chương trình dưới đây thiết lập

$$\begin{aligned}
\text{rI6} &= \text{địa chỉ của lệnh tiếp theo;} \\
\text{rI5} &= \text{M (địa chỉ của lệnh hiện tại, sau khi đã cộng chỉ số);} \\
\text{rI4} &= \text{mã thao tác của lệnh hiện tại;} \\
\text{rI3} &= \text{trường F của lệnh hiện tại;} \\
\texttt{INST} &= \text{lệnh hiện tại.}
\end{aligned}$$

**Chương trình M.**

$$\begin{array}{rllll}
\textit{001} & \texttt{*} & \multicolumn{3}{l}{\texttt{MIX SIMULATOR}} \\
\textit{002} & & \texttt{ORIG} & \texttt{3500} & \text{Bộ nhớ mô phỏng nằm từ ô nhớ } 0000 \text{ trở lên.} \\
\textit{003} & \texttt{BEGIN} & \texttt{STZ} & \texttt{TIME(0:2)} & \\
\textit{004} & & \texttt{STZ} & \texttt{OVTOG} & \texttt{OVTOG}\text{ là cờ tràn mô phỏng.} \\
\textit{005} & & \texttt{STZ} & \texttt{COMPI} & \texttt{COMPI}\text{, }\pm 1\text{ hoặc }0\text{, là bộ chỉ báo so sánh.} \\
\textit{006} & & \texttt{ENT6} & \texttt{0} & \text{Lấy lệnh đầu tiên từ ô nhớ không.} \\
\textit{007} & \texttt{CYCLE} & \texttt{LDA} & \texttt{CLOCK} & \text{Bắt đầu thủ tục điều khiển:} \\
\textit{008} & \texttt{TIME} & \texttt{INCA} & \texttt{0} & \text{Địa chỉ này được đặt bằng thời gian thực thi} \\
\textit{009} & & \texttt{STA} & \texttt{CLOCK} & \quad\text{của lệnh trước đó; xem dòng 033.} \\
\textit{010} & & \texttt{LDA} & \texttt{0,6} & \text{rA} \leftarrow \text{lệnh cần mô phỏng.} \\
\textit{011} & & \texttt{STA} & \texttt{INST} & \\
\textit{012} & & \texttt{INC6} & \texttt{1} & \text{Tăng bộ đếm vị trí lệnh.} \\
\textit{013} & & \texttt{LDX} & \texttt{INST(1:2)} & \text{Lấy giá trị tuyệt đối của địa chỉ.} \\
\textit{014} & & \texttt{SLAX} & \texttt{5} & \text{Gắn dấu vào địa chỉ.} \\
\textit{015} & & \texttt{STA} & \texttt{M} & \\
\textit{016} & & \texttt{LD2} & \texttt{INST(3:3)} & \text{Kiểm tra trường chỉ số.} \\
\textit{017} & & \texttt{J2Z} & \texttt{1F} & \text{Nó có bằng không?} \\
\textit{018} & & \texttt{DEC2} & \texttt{6} & \\
\textit{019} & & \texttt{J2P} & \texttt{INDEXERROR} & \text{Chỉ định chỉ số không hợp lệ?} \\
\textit{020} & & \texttt{LDA} & \texttt{SIGN6,2} & \text{Lấy dấu của thanh ghi chỉ số.} \\
\textit{021} & & \texttt{LDX} & \texttt{I6REG,2} & \text{Lấy độ lớn của thanh ghi chỉ số.} \\
\textit{022} & & \texttt{SLAX} & \texttt{5} & \text{Gắn dấu.} \\
\textit{023} & & \texttt{ADD} & \texttt{M} & \text{Thực hiện phép cộng có dấu để tính địa chỉ chỉ số.} \\
\textit{024} & & \texttt{CMPA} & \texttt{ZERO(1:3)} & \text{Kết quả có quá lớn không?} \\
\textit{025} & & \texttt{JNE} & \texttt{ADDRERROR} & \text{Nếu có, mô phỏng một lỗi.} \\
\textit{026} & & \texttt{STA} & \texttt{M} & \text{Ngược lại, đã tìm được địa chỉ.}
\end{array}$$

<!-- [Vol. 1 | Book Page 205 | PDF Page 221] -->

$$\begin{array}{rllll}
\textit{027} & \texttt{1H} & \texttt{LD3} & \texttt{INST(4:4)} & \text{rI3} \leftarrow \text{trường F.} \\
\textit{028} & & \texttt{LD5} & \texttt{M} & \text{rI5} \leftarrow \text{M.} \\
\textit{029} & & \texttt{LD4} & \texttt{INST(5:5)} & \text{rI4} \leftarrow \text{trường C.} \\
\textit{030} & & \texttt{DEC4} & \texttt{63} & \\
\textit{031} & & \texttt{J4P} & \texttt{OPERROR} & \text{Mã thao tác có} \ge 64\text{ không?} \\
\textit{032} & & \texttt{LDA} & \texttt{OPTABLE,4(4:4)} & \text{Lấy thời gian thực thi từ bảng.} \\
\textit{033} & & \texttt{STA} & \texttt{TIME(0:2)} & \\
\textit{034} & & \texttt{LD2} & \texttt{OPTABLE,4(0:2)} & \text{Lấy địa chỉ của thủ tục tương ứng.} \\
\textit{035} & & \texttt{JNOV} & \texttt{0,2} & \text{Nhảy tới toán tử.} \\
\textit{036} & & \texttt{JMP} & \texttt{0,2} & \text{(Bảo vệ chống tràn số.)}\quad\blacksquare
\end{array}$$

Độc giả cần đặc biệt chú ý tới các dòng 034–036: Một "bảng chuyển mạch" ("switching table") gồm 64 toán tử là một phần của bộ mô phỏng, cho phép nó nhảy nhanh chóng tới đúng thủ tục xử lý cho lệnh hiện tại. Đây là một kỹ thuật tiết kiệm thời gian quan trọng (xem bài tập 1.3.2–9).

Bảng chuyển mạch dài 64 từ máy, gọi là `OPTABLE`, đồng thời cũng cho biết thời gian thực thi của các toán tử khác nhau; các dòng dưới đây chỉ ra nội dung của bảng đó:

$$\begin{array}{rllll}
\textit{037} & & \texttt{NOP} & \texttt{CYCLE(1)} & \text{Bảng mã thao tác;} \\
\textit{038} & & \texttt{ADD} & \texttt{ADD(2)} & \quad\text{mục điển hình có dạng} \\
\textit{039} & & \texttt{SUB} & \texttt{SUB(2)} & \quad\text{“}\texttt{OP routine(time)}\text{”} \\
\textit{040} & & \texttt{MUL} & \texttt{MUL(10)} & \\
\textit{041} & & \texttt{DIV} & \texttt{DIV(12)} & \\
\textit{042} & & \texttt{HLT} & \texttt{SPEC(1)} & \\
\textit{043} & & \texttt{SLA} & \texttt{SHIFT(2)} & \\
\textit{044} & & \texttt{MOVE} & \texttt{MOVE(1)} & \\
\textit{045} & & \texttt{LDA} & \texttt{LOAD(2)} & \\
\textit{046} & & \texttt{LD1} & \texttt{LOAD,1(2)} & \\
& & \dots & & \\
\textit{051} & & \texttt{LD6} & \texttt{LOAD,1(2)} & \\
\textit{052} & & \texttt{LDX} & \texttt{LOAD(2)} & \\
\textit{053} & & \texttt{LDAN} & \texttt{LOADN(2)} & \\
\textit{054} & & \texttt{LD1N} & \texttt{LOADN,1(2)} & \\
& & \dots & & \\
\textit{060} & & \texttt{LDXN} & \texttt{LOADN(2)} & \\
\textit{061} & & \texttt{STA} & \texttt{STORE(2)} & \\
& & \dots & & \\
\textit{069} & & \texttt{STJ} & \texttt{STORE(2)} & \\
\textit{070} & & \texttt{STZ} & \texttt{STORE(2)} & \\
\textit{071} & & \texttt{JBUS} & \texttt{JBUS(1)} & \\
\textit{072} & & \texttt{IOC} & \texttt{IOC(1)} & \\
\textit{073} & & \texttt{IN} & \texttt{IN(1)} & \\
\textit{074} & & \texttt{OUT} & \texttt{OUT(1)} & \\
\textit{075} & & \texttt{JRED} & \texttt{JRED(1)} & \\
\textit{076} & & \texttt{JMP} & \texttt{JUMP(1)} & \\
\textit{077} & & \texttt{JAP} & \texttt{REGJUMP(1)} & \\
& & \dots & & \\
\textit{084} & & \texttt{JXP} & \texttt{REGJUMP(1)} & \\
\textit{085} & & \texttt{INCA} & \texttt{ADDROP(1)} &
\end{array}$$

<!-- [Vol. 1 | Book Page 206 | PDF Page 222] -->

$$\begin{array}{rllll}
\textit{086} & & \texttt{INC1} & \texttt{ADDROP,1(1)} & \\
& & \dots & & \\
\textit{092} & & \texttt{INCX} & \texttt{ADDROP(1)} & \\
\textit{093} & & \texttt{CMPA} & \texttt{COMPARE(2)} & \\
& & \dots & & \\
\textit{100} & \texttt{OPTABLE} & \texttt{CMPX} & \texttt{COMPARE(2)} & \blacksquare
\end{array}$$

(Các mục dành cho các toán tử `LDi`, `LDiN`, và `INCi` có thêm phần "`,1`" để đặt trường $(3:3)$ khác không; chi tiết này được sử dụng ở bên dưới tại các dòng 289–290 nhằm báo hiệu rằng kích thước của đại lượng nằm trong thanh ghi chỉ số tương ứng phải được kiểm tra sau khi mô phỏng các phép toán này.)

Phần tiếp theo của chương trình mô phỏng của chúng ta chỉ đơn thuần liệt kê các ô nhớ được dùng để chứa nội dung của các thanh ghi được mô phỏng:

$$\begin{array}{rllll}
\textit{101} & \texttt{AREG} & \texttt{CON} & \texttt{0} & \text{Độ lớn của thanh ghi A} \\
\textit{102} & \texttt{I1REG} & \texttt{CON} & \texttt{0} & \text{Độ lớn của các thanh ghi chỉ số} \\
& \dots & & & \\
\textit{107} & \texttt{I6REG} & \texttt{CON} & \texttt{0} & \\
\textit{108} & \texttt{XREG} & \texttt{CON} & \texttt{0} & \text{Độ lớn của thanh ghi X} \\
\textit{109} & \texttt{JREG} & \texttt{CON} & \texttt{0} & \text{Độ lớn của thanh ghi J} \\
\textit{110} & \texttt{ZERO} & \texttt{CON} & \texttt{0} & \text{Hằng số không, dùng cho “}\texttt{STZ}\text{”} \\
\textit{111} & \texttt{SIGNA} & \texttt{CON} & \texttt{1} & \text{Dấu của thanh ghi A} \\
\textit{112} & \texttt{SIGN1} & \texttt{CON} & \texttt{1} & \text{Dấu của các thanh ghi chỉ số} \\
& \dots & & & \\
\textit{117} & \texttt{SIGN6} & \texttt{CON} & \texttt{1} & \\
\textit{118} & \texttt{SIGNX} & \texttt{CON} & \texttt{1} & \text{Dấu của thanh ghi X} \\
\textit{119} & \texttt{SIGNJ} & \texttt{CON} & \texttt{1} & \text{Dấu của thanh ghi J} \\
\textit{120} & \texttt{SIGNZ} & \texttt{CON} & \texttt{1} & \text{Dấu được lưu bởi “}\texttt{STZ}\text{”} \\
\textit{121} & \texttt{INST} & \texttt{CON} & \texttt{0} & \text{Lệnh đang được mô phỏng} \\
\textit{122} & \texttt{COMPI} & \texttt{CON} & \texttt{0} & \text{Bộ chỉ báo so sánh} \\
\textit{123} & \texttt{OVTOG} & \texttt{CON} & \texttt{0} & \text{Cờ tràn} \\
\textit{124} & \texttt{CLOCK} & \texttt{CON} & \texttt{0} & \text{Thời gian thực thi mô phỏng}\quad\blacksquare
\end{array}$$

Bây giờ chúng ta sẽ xét ba chương trình con được bộ mô phỏng sử dụng. Trước tiên là chương trình con `MEMORY`:

$$\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP MEMORY}. \\
\text{Điều kiện đầu vào:} &\quad \text{rI5} = \text{địa chỉ bộ nhớ hợp lệ (nếu không chương trình con sẽ} \\
&\quad \text{nhảy tới }\texttt{MEMERROR}\text{).} \\
\text{Điều kiện đầu ra:} &\quad \text{rX} = \text{dấu của từ máy tại ô nhớ rI5; rA} = \text{độ lớn của} \\
&\quad \text{từ máy tại ô nhớ rI5.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{125} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINES}} \\
\textit{126} & \texttt{MEMORY} & \texttt{STJ} & \texttt{9F} & \text{Chương trình con đọc bộ nhớ:} \\
\textit{127} & & \texttt{J5N} & \texttt{MEMERROR} & \\
\textit{128} & & \texttt{CMP5} & \texttt{=BEGIN=} & \text{Bộ nhớ mô phỏng nằm trong} \\
\textit{129} & & \texttt{JGE} & \texttt{MEMERROR} & \quad\text{các ô nhớ từ } 0000 \text{ đến }\texttt{BEGIN} - 1. \\
\textit{130} & & \texttt{LDX} & \texttt{0,5} & \\
\textit{131} & & \texttt{ENTA} & \texttt{1} & \\
\textit{132} & & \texttt{SRAX} & \texttt{5} & \text{rX} \leftarrow \text{dấu của từ máy.}
\end{array}$$

<!-- [Vol. 1 | Book Page 207 | PDF Page 223] -->

$$\begin{array}{rllll}
\textit{133} & & \texttt{LDA} & \texttt{0,5(1:5)} & \text{rA} \leftarrow \text{độ lớn của từ máy.} \\
\textit{134} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát.}\quad\blacksquare
\end{array}$$

Chương trình con `FCHECK` xử lý một đặc tả trường bộ phận, đảm bảo rằng nó có dạng $8\text{L} + \text{R}$ với $\text{L} \le \text{R} \le 5$.

$$\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP FCHECK}. \\
\text{Điều kiện đầu vào:} &\quad \text{rI3} = \text{đặc tả trường hợp lệ (nếu không chương trình con sẽ} \\
&\quad \text{nhảy tới }\texttt{FERROR}\text{).} \\
\text{Điều kiện đầu ra:} &\quad \text{rA} = \text{rI1} = \text{L, rX} = \text{R.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{135} & \texttt{FCHECK} & \texttt{STJ} & \texttt{9F} & \text{Chương trình con kiểm tra trường:} \\
\textit{136} & & \texttt{ENTA} & \texttt{0} & \\
\textit{137} & & \texttt{ENTX} & \texttt{0,3} & \text{rAX} \leftarrow \text{đặc tả trường.} \\
\textit{138} & & \texttt{DIV} & \texttt{=8=} & \text{rA} \leftarrow \text{L, rX} \leftarrow \text{R.} \\
\textit{139} & & \texttt{CMPX} & \texttt{=5=} & \text{R có} > 5\text{ không?} \\
\textit{140} & & \texttt{JG} & \texttt{FERROR} & \\
\textit{141} & & \texttt{STX} & \texttt{R} & \\
\textit{142} & & \texttt{STA} & \texttt{L} & \\
\textit{143} & & \texttt{LD1} & \texttt{L} & \text{rI1} \leftarrow \text{L.} \\
\textit{144} & & \texttt{CMPA} & \texttt{R} & \\
\textit{145} & \texttt{9H} & \texttt{JLE} & \texttt{*} & \text{Thoát trừ phi L} > \text{R.} \\
\textit{146} & & \texttt{JMP} & \texttt{FERROR} & \blacksquare
\end{array}$$

Chương trình con cuối cùng, `GETV`, tìm đại lượng V (tức là trường thích hợp của ô nhớ M) được dùng trong nhiều toán tử `MIX` khác nhau, như đã định nghĩa ở Mục 1.3.1.

$$\begin{aligned}
\text{Chuỗi lệnh gọi:} &\quad \texttt{JMP GETV}. \\
\text{Điều kiện đầu vào:} &\quad \text{rI5} = \text{địa chỉ bộ nhớ hợp lệ; rI3} = \text{trường hợp lệ. (Nếu không hợp lệ,} \\
&\quad \text{lỗi sẽ được phát hiện như trên.)} \\
\text{Điều kiện đầu ra:} &\quad \text{rA} = \text{độ lớn của V; rX} = \text{dấu của V; rI1} = \text{L; rI2} = -\text{R.} \\
\text{Lối vào thứ hai:} &\quad \texttt{JMP GETAV}\text{, chỉ dùng trong các toán tử so sánh để trích xuất} \\
&\quad \text{một trường từ một thanh ghi.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{147} & \texttt{GETAV} & \texttt{STJ} & \texttt{9F} & \text{Lối vào đặc biệt, xem dòng 300.} \\
\textit{148} & & \texttt{JMP} & \texttt{1F} & \\
\textit{149} & \texttt{GETV} & \texttt{STJ} & \texttt{9F} & \text{Chương trình con tìm V:} \\
\textit{150} & & \texttt{JMP} & \texttt{FCHECK} & \text{Xử lý trường và đặt rI1} \leftarrow \text{L.} \\
\textit{151} & & \texttt{JMP} & \texttt{MEMORY} & \text{rA} \leftarrow \text{độ lớn ô nhớ, rX} \leftarrow \text{dấu.} \\
\textit{152} & \texttt{1H} & \texttt{J1Z} & \texttt{2F} & \text{Dấu có nằm trong trường không?} \\
\textit{153} & & \texttt{ENTX} & \texttt{1} & \text{Nếu không, đặt dấu thành dương.} \\
\textit{154} & & \texttt{SLA} & \texttt{-1,1} & \text{Xóa về 0 tất cả các byte nằm bên trái} \\
\textit{155} & & \texttt{SRA} & \texttt{-1,1} & \quad\text{của trường.} \\
\textit{156} & \texttt{2H} & \texttt{LD2N} & \texttt{R} & \text{Dịch phải về đúng} \\
\textit{157} & & \texttt{SRA} & \texttt{5,2} & \quad\text{vị trí thích hợp.} \\
\textit{158} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát.}\quad\blacksquare
\end{array}$$

Bây giờ chúng ta đến với các thủ tục dành cho từng toán tử riêng biệt. Các thủ tục này được đưa ra ở đây để đảm bảo tính trọn vẹn, nhưng độc giả chỉ nên nghiên cứu một vài thủ tục trong số đó trừ phi có lý do thôi thúc phải xem kỹ hơn; hai toán tử `SUB` và `JUMP` được khuyến nghị như những ví dụ điển hình để nghiên cứu. Hãy chú ý cách mà các thủ tục

<!-- [Vol. 1 | Book Page 208 | PDF Page 224] -->

cho những phép toán tương tự nhau có thể được kết hợp một cách gọn gàng, và chú ý cách thủ tục `JUMP` sử dụng một bảng chuyển mạch khác để điều phối kiểu nhảy.

$$\begin{array}{rllll}
\textit{159} & \texttt{*} & \multicolumn{3}{l}{\texttt{INDIVIDUAL OPERATORS}} \\
\textit{160} & \texttt{ADD} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{161} & & \texttt{ENT1} & \texttt{0} & \text{Cho rI1 chỉ định thanh ghi A.} \\
\textit{162} & & \texttt{JMP} & \texttt{INC} & \text{Đi tới thủ tục “tăng”.} \\
\textit{163} & \texttt{SUB} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{164} & & \texttt{ENT1} & \texttt{0} & \text{Cho rI1 chỉ định thanh ghi A.} \\
\textit{165} & & \texttt{JMP} & \texttt{DEC} & \text{Đi tới thủ tục “giảm”.} \\
\textit{166} & \texttt{*} & & & \\
\textit{167} & \texttt{MUL} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{168} & & \texttt{CMPX} & \texttt{SIGNA} & \text{Hai dấu có giống nhau không?} \\
\textit{169} & & \texttt{ENTX} & \texttt{1} & \\
\textit{170} & & \texttt{JE} & \texttt{*+2} & \text{Đặt rX bằng dấu của kết quả.} \\
\textit{171} & & \texttt{ENNX} & \texttt{1} & \\
\textit{172} & & \texttt{STX} & \texttt{SIGNA} & \text{Đưa dấu đó vào cả hai thanh ghi mô phỏng.} \\
\textit{173} & & \texttt{STX} & \texttt{SIGNX} & \\
\textit{174} & & \texttt{MUL} & \texttt{AREG} & \text{Nhân hai toán hạng.} \\
\textit{175} & & \texttt{JMP} & \texttt{STOREAX} & \text{Lưu các độ lớn.} \\
\textit{176} & \texttt{*} & & & \\
\textit{177} & \texttt{DIV} & \texttt{LDA} & \texttt{SIGNA} & \text{Đặt dấu của số dư.} \\
\textit{178} & & \texttt{STA} & \texttt{SIGNX} & \\
\textit{179} & & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{180} & & \texttt{CMPX} & \texttt{SIGNA} & \text{Hai dấu có giống nhau không?} \\
\textit{181} & & \texttt{ENTX} & \texttt{1} & \\
\textit{182} & & \texttt{JE} & \texttt{*+2} & \text{Đặt rX bằng dấu của kết quả.} \\
\textit{183} & & \texttt{ENNX} & \texttt{1} & \\
\textit{184} & & \texttt{STX} & \texttt{SIGNA} & \text{Đưa nó vào rA mô phỏng.} \\
\textit{185} & & \texttt{STA} & \texttt{TEMP} & \\
\textit{186} & & \texttt{LDA} & \texttt{AREG} & \text{Chia hai toán hạng.} \\
\textit{187} & & \texttt{LDX} & \texttt{XREG} & \\
\textit{188} & & \texttt{DIV} & \texttt{TEMP} & \\
\textit{189} & \texttt{STOREAX} & \texttt{STA} & \texttt{AREG} & \text{Lưu các độ lớn.} \\
\textit{190} & & \texttt{STX} & \texttt{XREG} & \\
\textit{191} & \texttt{OVCHECK} & \texttt{JNOV} & \texttt{CYCLE} & \text{Có vừa xảy ra tràn số không?} \\
\textit{192} & & \texttt{ENTX} & \texttt{1} & \text{Nếu có, bật cờ tràn} \\
\textit{193} & & \texttt{STX} & \texttt{OVTOG} & \quad\text{mô phỏng lên.} \\
\textit{194} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay về thủ tục điều khiển.} \\
\textit{195} & \texttt{*} & & & \\
\textit{196} & \texttt{LOADN} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{197} & & \texttt{ENT1} & \texttt{47,4} & \text{rI1} \leftarrow \text{C} - 16\text{; chỉ định thanh ghi.} \\
\textit{198} & \texttt{LOADN1} & \texttt{STX} & \texttt{TEMP} & \text{Đổi dấu.} \\
\textit{199} & & \texttt{LDXN} & \texttt{TEMP} & \\
\textit{200} & & \texttt{JMP} & \texttt{LOAD1} & \text{Chuyển }\texttt{LOADN}\text{ thành }\texttt{LOAD}\text{.} \\
\textit{201} & \texttt{LOAD} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{202} & & \texttt{ENT1} & \texttt{55,4} & \text{rI1} \leftarrow \text{C} - 8\text{, chỉ định thanh ghi.} \\
\textit{203} & \texttt{LOAD1} & \texttt{STA} & \texttt{AREG,1} & \text{Lưu độ lớn.} \\
\textit{204} & & \texttt{STX} & \texttt{SIGNA,1} & \text{Lưu dấu.}
\end{array}$$

<!-- [Vol. 1 | Book Page 209 | PDF Page 225] -->

$$\begin{array}{rllll}
\textit{205} & & \texttt{JMP} & \texttt{SIZECHK} & \text{Kiểm tra xem độ lớn có quá lớn không.} \\
\textit{206} & \texttt{*} & & & \\
\textit{207} & \texttt{STORE} & \texttt{JMP} & \texttt{FCHECK} & \text{rI1} \leftarrow \text{L.} \\
\textit{208} & & \texttt{JMP} & \texttt{MEMORY} & \text{Lấy nội dung của ô nhớ.} \\
\textit{209} & & \texttt{J1P} & \texttt{1F} & \text{Dấu có nằm trong trường không?} \\
\textit{210} & & \texttt{ENT1} & \texttt{1} & \text{Nếu có, đổi L thành 1} \\
\textit{211} & & \texttt{LDX} & \texttt{SIGNA+39,4} & \quad\text{và “lưu” dấu của thanh ghi.} \\
\textit{212} & \texttt{1H} & \texttt{LD2N} & \texttt{R} & \text{rI2} \leftarrow -\text{R.} \\
\textit{213} & & \texttt{SRAX} & \texttt{5,2} & \text{Giữ lại phần nằm bên phải trường.} \\
\textit{214} & & \texttt{LDA} & \texttt{AREG+39,4} & \text{Chèn thanh ghi vào trường.} \\
\textit{215} & & \texttt{SLAX} & \texttt{5,2} & \\
\textit{216} & & \texttt{ENN2} & \texttt{0,1} & \text{rI2} \leftarrow -\text{L.} \\
\textit{217} & & \texttt{SRAX} & \texttt{6,2} & \\
\textit{218} & & \texttt{LDA} & \texttt{0,5} & \text{Khôi phục phần nằm bên trái trường.} \\
\textit{219} & & \texttt{SRA} & \texttt{6,2} & \\
\textit{220} & & \texttt{SRAX} & \texttt{-1,1} & \text{Gắn dấu.} \\
\textit{221} & & \texttt{STX} & \texttt{0,5} & \text{Lưu vào bộ nhớ.} \\
\textit{222} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay về thủ tục điều khiển.} \\
\textit{223} & \texttt{*} & & & \\
\textit{224} & \texttt{JUMP} & \texttt{DEC3} & \texttt{9} & \text{Các toán tử nhảy:} \\
\textit{225} & & \texttt{J3P} & \texttt{FERROR} & \text{F có quá lớn không?} \\
\textit{226} & & \texttt{LDA} & \texttt{COMPI} & \text{rA} \leftarrow \text{bộ chỉ báo so sánh.} \\
\textit{227} & & \texttt{JMP} & \texttt{JTABLE,3} & \text{Nhảy tới thủ tục thích hợp.} \\
\textit{228} & \texttt{JMP} & \texttt{ST6} & \texttt{JREG} & \text{Đặt thanh ghi J mô phỏng.} \\
\textit{229} & & \texttt{JMP} & \texttt{JSJ} & \\
\textit{230} & & \texttt{JMP} & \texttt{JOV} & \\
\textit{231} & & \texttt{JMP} & \texttt{JNOV} & \\
\textit{232} & & \texttt{JMP} & \texttt{LS} & \\
\textit{233} & & \texttt{JMP} & \texttt{EQ} & \\
\textit{234} & & \texttt{JMP} & \texttt{GR} & \\
\textit{235} & & \texttt{JMP} & \texttt{GE} & \\
\textit{236} & & \texttt{JMP} & \texttt{NE} & \\
\textit{237} & \texttt{JTABLE} & \texttt{JMP} & \texttt{LE} & \text{Cuối bảng nhảy} \\
\textit{238} & \texttt{JOV} & \texttt{LDX} & \texttt{OVTOG} & \text{Kiểm tra xem có nhảy khi} \\
\textit{239} & & \texttt{JMP} & \texttt{*+3} & \quad\text{tràn số hay không.} \\
\textit{240} & \texttt{JNOV} & \texttt{LDX} & \texttt{OVTOG} & \\
\textit{241} & & \texttt{DECX} & \texttt{1} & \text{Lấy phần bù của cờ tràn.} \\
\textit{242} & & \texttt{STZ} & \texttt{OVTOG} & \text{Tắt cờ tràn.} \\
\textit{243} & & \texttt{JXNZ} & \texttt{JMP} & \text{Nhảy.} \\
\textit{244} & & \texttt{JMP} & \texttt{CYCLE} & \text{Không nhảy.} \\
\textit{245} & \texttt{LE} & \texttt{JAZ} & \texttt{JMP} & \text{Nhảy nếu rA bằng 0 hoặc âm.} \\
\textit{246} & \texttt{LS} & \texttt{JAN} & \texttt{JMP} & \text{Nhảy nếu rA âm.} \\
\textit{247} & & \texttt{JMP} & \texttt{CYCLE} & \text{Không nhảy.} \\
\textit{248} & \texttt{NE} & \texttt{JAN} & \texttt{JMP} & \text{Nhảy nếu rA âm hoặc dương.} \\
\textit{249} & \texttt{GR} & \texttt{JAP} & \texttt{JMP} & \text{Nhảy nếu rA dương.} \\
\textit{250} & & \texttt{JMP} & \texttt{CYCLE} & \text{Không nhảy.} \\
\textit{251} & \texttt{GE} & \texttt{JAP} & \texttt{JMP} & \text{Nhảy nếu rA dương hoặc bằng 0.} \\
\textit{252} & \texttt{EQ} & \texttt{JAZ} & \texttt{JMP} & \text{Nhảy nếu rA bằng 0.} \\
\textit{253} & & \texttt{JMP} & \texttt{CYCLE} & \text{Không nhảy.}
\end{array}$$

<!-- [Vol. 1 | Book Page 210 | PDF Page 226] -->

$$\begin{array}{rllll}
\textit{254} & \texttt{JSJ} & \texttt{JMP} & \texttt{MEMORY} & \text{Kiểm tra địa chỉ bộ nhớ hợp lệ.} \\
\textit{255} & & \texttt{ENT6} & \texttt{0,5} & \text{Mô phỏng một cú nhảy.} \\
\textit{256} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay về thủ tục điều khiển chính.} \\
\textit{257} & \texttt{*} & & & \\
\textit{258} & \texttt{REGJUMP} & \texttt{LDA} & \texttt{AREG+23,4} & \text{Nhảy theo thanh ghi:} \\
\textit{259} & & \texttt{JAZ} & \texttt{*+2} & \text{Thanh ghi có bằng 0 không?} \\
\textit{260} & & \texttt{LDA} & \texttt{SIGNA+23,4} & \text{Nếu không, đưa dấu vào rA.} \\
\textit{261} & & \texttt{DEC3} & \texttt{5} & \\
\textit{262} & & \texttt{J3NP} & \texttt{JTABLE,3} & \text{Chuyển thành }\texttt{JMP}\text{ có điều kiện, trừ phi} \\
\textit{263} & & \texttt{JMP} & \texttt{FERROR} & \quad\text{đặc tả F quá lớn.} \\
\textit{264} & \texttt{*} & & & \\
\textit{265} & \texttt{ADDROP} & \texttt{DEC3} & \texttt{3} & \text{Các toán tử truyền địa chỉ:} \\
\textit{266} & & \texttt{J3P} & \texttt{FERROR} & \text{F có quá lớn không?} \\
\textit{267} & & \texttt{ENTX} & \texttt{0,5} & \\
\textit{268} & & \texttt{JXNZ} & \texttt{*+2} & \text{Tìm dấu của M.} \\
\textit{269} & & \texttt{LDX} & \texttt{INST} & \\
\textit{270} & & \texttt{ENTA} & \texttt{1} & \\
\textit{271} & & \texttt{SRAX} & \texttt{5} & \text{rX} \leftarrow \text{dấu của M.} \\
\textit{272} & & \texttt{LDA} & \texttt{M(1:5)} & \text{rA} \leftarrow \text{độ lớn của M.} \\
\textit{273} & & \texttt{ENT1} & \texttt{15,4} & \text{rI1 chỉ định thanh ghi.} \\
\textit{274} & & \texttt{JMP} & \texttt{1F,3} & \text{Nhảy bốn nhánh.} \\
\textit{275} & & \texttt{JMP} & \texttt{INC} & \text{Tăng.} \\
\textit{276} & & \texttt{JMP} & \texttt{DEC} & \text{Giảm.} \\
\textit{277} & & \texttt{JMP} & \texttt{LOAD1} & \text{Nạp trực tiếp.} \\
\textit{278} & \texttt{1H} & \texttt{JMP} & \texttt{LOADN1} & \text{Nạp đối dấu.} \\
\textit{279} & \texttt{DEC} & \texttt{STX} & \texttt{TEMP} & \text{Đảo dấu.} \\
\textit{280} & & \texttt{LDXN} & \texttt{TEMP} & \text{Quy }\texttt{DEC}\text{ về }\texttt{INC}\text{.} \\
\textit{281} & \texttt{INC} & \texttt{CMPX} & \texttt{SIGNA,1} & \text{Thủ tục cộng:} \\
\textit{282} & & \texttt{JE} & \texttt{1F} & \text{Hai dấu có giống nhau không?} \\
\textit{283} & & \texttt{SUB} & \texttt{AREG,1} & \text{Không; trừ hai độ lớn.} \\
\textit{284} & & \texttt{JANP} & \texttt{2F} & \text{Có cần đổi dấu không?} \\
\textit{285} & & \texttt{STX} & \texttt{SIGNA,1} & \text{Đổi dấu của thanh ghi.} \\
\textit{286} & & \texttt{JMP} & \texttt{2F} & \\
\textit{287} & \texttt{1H} & \texttt{ADD} & \texttt{AREG,1} & \text{Cộng hai độ lớn.} \\
\textit{288} & \texttt{2H} & \texttt{STA} & \texttt{AREG,1(1:5)} & \text{Lưu độ lớn của kết quả.} \\
\textit{289} & \texttt{SIZECHK} & \texttt{LD1} & \texttt{OPTABLE,4(3:3)} & \text{Chúng ta có vừa nạp vào một} \\
\textit{290} & & \texttt{J1Z} & \texttt{OVCHECK} & \quad\text{thanh ghi chỉ số không?} \\
\textit{291} & & \texttt{CMPA} & \texttt{ZERO(1:3)} & \text{Nếu có, đảm bảo rằng kết quả} \\
\textit{292} & & \texttt{JE} & \texttt{CYCLE} & \quad\text{nằm gọn trong hai byte.} \\
\textit{293} & & \texttt{JMP} & \texttt{SIZEERROR} & \\
\textit{294} & \texttt{*} & & & \\
\textit{295} & \texttt{COMPARE} & \texttt{JMP} & \texttt{GETV} & \text{Lấy giá trị của V vào rA và rX.} \\
\textit{296} & & \texttt{SRAX} & \texttt{5} & \text{Gắn dấu.} \\
\textit{297} & & \texttt{STX} & \texttt{V} & \\
\textit{298} & & \texttt{LDA} & \texttt{XREG,4} & \text{Lấy trường F của thanh ghi thích hợp.} \\
\textit{299} & & \texttt{LDX} & \texttt{SIGNX,4} & \\
\textit{300} & & \texttt{JMP} & \texttt{GETAV} & \\
\textit{301} & & \texttt{SRAX} & \texttt{5} & \text{Gắn dấu.} \\
\textit{302} & & \texttt{CMPX} & \texttt{V} & \text{So sánh (lưu ý rằng }-0 = +0\text{).}
\end{array}$$

<!-- [Vol. 1 | Book Page 211 | PDF Page 227] -->

$$\begin{array}{rllll}
\textit{303} & & \texttt{STZ} & \texttt{COMPI} & \text{Đặt bộ chỉ báo so sánh thành} \\
\textit{304} & & \texttt{JE} & \texttt{CYCLE} & \quad\text{không, cộng một,} \\
\textit{305} & & \texttt{ENTA} & \texttt{1} & \quad\text{hoặc trừ một.} \\
\textit{306} & & \texttt{JG} & \texttt{*+2} & \\
\textit{307} & & \texttt{ENNA} & \texttt{1} & \\
\textit{308} & & \texttt{STA} & \texttt{COMPI} & \\
\textit{309} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay về thủ tục điều khiển.} \\
\textit{310} & \texttt{*} & & & \\
\textit{311} & & \texttt{END} & \texttt{BEGIN} & \blacksquare
\end{array}$$

Đoạn mã trên tuân thủ một quy tắc tinh tế đã được phát biểu trong Mục 1.3.1: Lệnh "`ENTA -0`" nạp số âm không ($-0$) vào thanh ghi A, cũng giống như lệnh `ENTA -5,1` khi thanh ghi chỉ số 1 chứa $+5$. Tổng quát hơn, khi `M` bằng không, `ENTA` nạp dấu của lệnh còn `ENNA` nạp dấu ngược lại. Sự cần thiết phải quy định rõ điều kiện này đã bị bỏ sót khi tác giả chuẩn bị bản thảo đầu tiên của Mục 1.3.1; những câu hỏi như thế thường chỉ lộ diện khi người ta thực sự viết một chương trình máy tính để tuân theo các quy tắc đó.

Mặc dù khá dài, chương trình trên vẫn chưa hoàn chỉnh ở một số khía cạnh:

a) Nó không nhận diện các phép toán dấu phẩy động.
b) Mã lệnh cho các mã thao tác 5, 6, và 7 được để lại làm bài tập.
c) Mã lệnh cho các toán tử nhập-xuất được để lại làm bài tập.
d) Chưa có cơ chế nào được chuẩn bị để nạp các chương trình cần mô phỏng (xem bài tập 4).
e) Các thủ tục xử lý lỗi

$$\texttt{INDEXERROR, ADDRERROR, OPERROR, MEMERROR, FERROR, SIZEERROR}$$

chưa được đưa vào; chúng xử lý các tình huống lỗi được phát hiện trong chương trình đang mô phỏng.
f) Chưa có cơ chế nào cho các tiện ích chẩn đoán lỗi. (Chẳng hạn, một bộ mô phỏng hữu ích cần cho phép in ra nội dung các thanh ghi trong khi chương trình đang được thực thi.)

---

### BÀI TẬP

**1.** $[14]$ Hãy nghiên cứu tất cả các chỗ sử dụng chương trình con `FCHECK` trong chương trình mô phỏng. Bạn có thể đề xuất một cách tốt hơn để tổ chức đoạn mã đó không? (Xem bước 3 trong phần thảo luận ở cuối Mục 1.4.1.)

**2.** $[20]$ Hãy viết thủ tục `SHIFT` còn thiếu trong chương trình trong bài (mã thao tác 6).

**► 3.** $[22]$ Hãy viết thủ tục `MOVE` còn thiếu trong chương trình trong bài (mã thao tác 7).

**4.** $[14]$ Hãy sửa đổi chương trình trong bài sao cho nó bắt đầu giống như thể "nút `GO`" của `MIX` vừa được nhấn (xem bài tập 1.3.1–26).

**► 5.** $[24]$ Hãy xác định thời gian cần thiết để mô phỏng hai toán tử `LDA` và `ENTA`, so với thời gian thực tế để `MIX` thực thi trực tiếp các toán tử này.

**6.** $[28]$ Hãy viết các chương trình cho các toán tử nhập-xuất `JBUS`, `IOC`, `IN`, `OUT`, và `JRED` còn thiếu trong chương trình trong bài, chỉ cho phép các thiết bị 16 và 18. Giả sử

<!-- [Vol. 1 | Book Page 212 | PDF Page 228] -->

rằng các thao tác "đọc thẻ" và "nhảy sang trang mới" tốn thời gian $T = 10000u$, trong khi "in một dòng" tốn $T = 7500u$. (*Lưu ý:* Kinh nghiệm cho thấy lệnh `JBUS` nên được mô phỏng bằng cách xử lý "`JBUS *`" như một trường hợp đặc biệt; nếu không bộ mô phỏng trông như bị treo!)

**► 7.** $[32]$ Hãy sửa đổi lời giải của bài tập trước sao cho việc thực thi lệnh `IN` hoặc `OUT` không làm truyền dữ liệu vào/ra ngay lập tức; việc truyền dữ liệu chỉ nên diễn ra sau khi khoảng một nửa thời gian cần thiết của các thiết bị mô phỏng đã trôi qua. (Điều này sẽ ngăn chặn một lỗi thường gặp của sinh viên, khi sử dụng `IN` và `OUT` không đúng cách.)

**8.** $[20]$ Đúng hay sai: Bất cứ khi nào dòng 010 của chương trình mô phỏng được thực thi, ta đều có $0 \le \text{rI6} < \texttt{BEGIN}$.

---

#### *1.4.3.2. Các thủ tục vết (Trace routines)

Khi một cỗ máy được mô phỏng ngay trên chính nó (như `MIX` được mô phỏng trên `MIX` ở mục trước), chúng ta có một trường hợp đặc biệt của bộ mô phỏng được gọi là một thủ tục *vết* (*trace*) hay *giám sát* (*monitor*). Những chương trình như vậy đôi khi được dùng để hỗ trợ gỡ lỗi, vì chúng in ra bản tường thuật từng bước một về cách chương trình được mô phỏng hoạt động.

Chương trình ở mục trước được viết như thể một máy tính khác đang mô phỏng `MIX`. Đối với các chương trình vết, người ta sử dụng một cách tiếp cận hoàn toàn khác; thông thường chúng ta để các thanh ghi tự đại diện cho chính chúng và để các toán tử tự thực hiện chính mình. Thực tế, chúng ta thường khéo léo sắp đặt để máy tự thực thi trực tiếp hầu hết các lệnh. Ngoại lệ chính là lệnh nhảy hoặc nhảy có điều kiện, vốn không được phép thực thi nguyên trạng mà không qua sửa đổi, bởi chương trình vết phải giữ quyền điều khiển. Mỗi máy tính cũng có những đặc điểm riêng biệt khiến việc vết trở thành một thử thách thú vị hơn; trong trường hợp của `MIX`, thanh ghi J đặt ra bài toán thú vị nhất.

Thủ tục vết đưa ra dưới đây được khởi chạy khi chương trình chính nhảy tới ô nhớ `ENTER`, với thanh ghi J được đặt bằng địa chỉ *bắt đầu* vết và thanh ghi X được đặt bằng địa chỉ nơi việc vết cần *dừng lại*. Chương trình này rất thú vị và xứng đáng được nghiên cứu kỹ lưỡng.

$$\begin{array}{rllll}
\textit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{TRACE ROUTINE}} \\
\textit{02} & \texttt{ENTER} & \texttt{STX} & \texttt{TEST(0:2)} & \text{Đặt địa chỉ thoát.} \\
\textit{03} & & \texttt{STX} & \texttt{LEAVEX(0:2)} & \\
\textit{04} & & \texttt{STA} & \texttt{AREG} & \text{Lưu nội dung của rA.} \\
\textit{05} & & \texttt{STJ} & \texttt{JREG} & \text{Lưu nội dung của rJ.} \\
\textit{06} & & \texttt{LDA} & \texttt{JREG(0:2)} & \text{Lấy địa chỉ bắt đầu vết.} \\
\textit{07} & \texttt{CYCLE} & \texttt{STA} & \texttt{PREG(0:2)} & \text{Lưu địa chỉ của lệnh tiếp theo.} \\
\textit{08} & \texttt{TEST} & \texttt{DECA} & \texttt{*} & \text{Đó có phải là địa chỉ thoát không?} \\
\textit{09} & & \texttt{JAZ} & \texttt{LEAVE} & \\
\textit{10} & \texttt{PREG} & \texttt{LDA} & \texttt{*} & \text{Lấy lệnh tiếp theo.} \\
\textit{11} & & \texttt{STA} & \texttt{INST} & \text{Sao chép nó.} \\
\textit{12} & & \texttt{SRA} & \texttt{2} & \\
\textit{13} & & \texttt{STA} & \texttt{INST1(0:3)} & \text{Lưu phần địa chỉ và phần chỉ số.} \\
\textit{14} & & \texttt{LDA} & \texttt{INST(5:5)} & \text{Lấy mã thao tác, C.} \\
\textit{15} & & \texttt{DECA} & \texttt{38} & \\
\textit{16} & & \texttt{JANN} & \texttt{1F} & \text{C có} \ge 38 \text{ (}\texttt{JRED}\text{) không?}
\end{array}$$

<!-- [Vol. 1 | Book Page 213 | PDF Page 229] -->

$$\begin{array}{rllll}
\textit{17} & & \texttt{INCA} & \texttt{6} & \\
\textit{18} & & \texttt{JANZ} & \texttt{2F} & \text{C có} \ne 32 \text{ (}\texttt{STJ}\text{) không?} \\
\textit{19} & & \texttt{LDA} & \texttt{INST(0:4)} & \\
\textit{20} & & \texttt{STA} & \texttt{*+2(0:4)} & \text{Đổi }\texttt{STJ}\text{ thành }\texttt{STA}\text{.} \\
\textit{21} & \texttt{JREG} & \texttt{ENTA} & \texttt{*} & \text{rA} \leftarrow \text{nội dung rJ mô phỏng.} \\
\textit{22} & & \texttt{STA} & \texttt{*} & \\
\textit{23} & & \texttt{JMP} & \texttt{INCP} & \\
\textit{24} & \texttt{2H} & \texttt{DECA} & \texttt{2} & \\
\textit{25} & & \texttt{JANZ} & \texttt{2F} & \text{C có} \ne 34 \text{ (}\texttt{JBUS}\text{) không?} \\
\textit{26} & & \texttt{JMP} & \texttt{3F} & \\
\textit{27} & \texttt{1H} & \texttt{DECA} & \texttt{9} & \text{Kiểm tra các lệnh nhảy.} \\
\textit{28} & & \texttt{JAP} & \texttt{2F} & \text{C có} > 47 \text{ (}\texttt{JXL}\text{) không?} \\
\textit{29} & \texttt{3H} & \texttt{LDA} & \texttt{8F(0:3)} & \text{Phát hiện một lệnh nhảy;} \\
\textit{30} & & \texttt{STA} & \texttt{INST(0:3)} & \quad\text{đổi địa chỉ của nó thành “}\texttt{JUMP}\text{”.} \\
\textit{31} & \texttt{2H} & \texttt{LDA} & \texttt{AREG} & \text{Khôi phục thanh ghi A.} \\
\textit{32} & \texttt{*} & & & \text{Tất cả các thanh ghi ngoại trừ J lúc này đều mang} \\
\textit{33} & \texttt{*} & & & \quad\text{giá trị đúng đối với chương trình bên ngoài.} \\
\textit{34} & \texttt{INST} & \texttt{NOP} & \texttt{*} & \text{Lệnh được thực thi.} \\
\textit{35} & & \texttt{STA} & \texttt{AREG} & \text{Lưu lại thanh ghi A lần nữa.} \\
\textit{36} & \texttt{INCP} & \texttt{LDA} & \texttt{PREG(0:2)} & \text{Chuyển sang lệnh tiếp theo.} \\
\textit{37} & & \texttt{INCA} & \texttt{1} & \\
\textit{38} & & \texttt{JMP} & \texttt{CYCLE} & \\
\textit{39} & \texttt{8H} & \texttt{JSJ} & \texttt{JUMP} & \text{Hằng số dùng cho dòng 29 và 40} \\
\textit{40} & \texttt{JUMP} & \texttt{LDA} & \texttt{8B(4:5)} & \text{Một cú nhảy đã xảy ra.} \\
\textit{41} & & \texttt{SUB} & \texttt{INST(4:5)} & \text{Đó có phải là }\texttt{JSJ}\text{ không?} \\
\textit{42} & & \texttt{JAZ} & \texttt{*+4} & \\
\textit{43} & & \texttt{LDA} & \texttt{PREG(0:2)} & \text{Nếu không, cập nhật thanh ghi} \\
\textit{44} & & \texttt{INCA} & \texttt{1} & \quad\text{J mô phỏng.} \\
\textit{45} & & \texttt{STA} & \texttt{JREG(0:2)} & \\
\textit{46} & \texttt{INST1} & \texttt{ENTA} & \texttt{*} & \\
\textit{47} & & \texttt{JMP} & \texttt{CYCLE} & \text{Chuyển tới địa chỉ đích của cú nhảy.} \\
\textit{48} & \texttt{LEAVE} & \texttt{LDA} & \texttt{AREG} & \text{Khôi phục thanh ghi A.} \\
\textit{49} & \texttt{LEAVEX} & \texttt{JMP} & \texttt{*} & \text{Dừng việc vết.} \\
\textit{50} & \texttt{AREG} & \texttt{CON} & \texttt{0} & \text{Nội dung rA mô phỏng}\quad\blacksquare
\end{array}$$

Cần lưu ý những điều sau đây về các thủ tục vết nói chung và thủ tục này nói riêng.

1) Chúng ta mới chỉ trình bày phần thú vị nhất của một chương trình vết, tức là phần duy trì quyền điều khiển trong khi thực thi một chương trình khác. Để một chương trình vết thực sự hữu ích, cần phải có thêm một thủ tục dùng để ghi ra nội dung của các thanh ghi, và phần này chưa được đưa vào. Một thủ tục như vậy sẽ làm phân tán sự chú ý khỏi những khía cạnh tinh tế hơn của chương trình vết, mặc dù nó chắc chắn rất quan trọng; những sửa đổi cần thiết được để lại làm bài tập (xem bài tập 2).

2) Không gian bộ nhớ nhìn chung quan trọng hơn thời gian; nghĩa là chương trình cần được viết sao cho càng ngắn gọn càng tốt. Khi đó thủ tục vết sẽ có thể cùng tồn tại với những chương trình cực lớn. Đằng nào thì thời gian chạy cũng bị tiêu tốn chủ yếu bởi việc xuất dữ liệu.

3) Chương trình đã được chăm chút để tránh làm hỏng nội dung của hầu hết các thanh ghi; thực tế, chương trình chỉ sử dụng thanh ghi A của `MIX`. Cả bộ chỉ báo so sánh lẫn

<!-- [Vol. 1 | Book Page 214 | PDF Page 230] -->

cờ tràn đều không bị ảnh hưởng bởi thủ tục vết. (Chúng ta càng dùng ít thứ thì càng phải khôi phục ít thứ.)

4) Khi xảy ra một cú nhảy tới ô nhớ `JUMP`, không cần thiết phải thực hiện "`STA AREG`", bởi vì $\text{rA}$ không thể nào bị thay đổi.

5) Sau khi rời khỏi thủ tục vết, thanh ghi J chưa được đặt lại đúng giá trị. Bài tập 1 sẽ chỉ ra cách khắc phục điều này.

6) Chương trình được vết chỉ phải chịu ba ràng buộc:
- a) Nó không được lưu bất cứ thứ gì vào các ô nhớ đang được chương trình vết sử dụng.
- b) Nó không được sử dụng thiết bị đầu ra nơi thông tin vết đang được ghi lại (chẳng hạn, lệnh `JBUS` sẽ cho kết quả báo hiệu không đúng).
- c) Nó sẽ chạy với tốc độ chậm hơn trong khi đang được vết.

---

### BÀI TẬP

**1.** $[22]$ Hãy sửa đổi thủ tục vết trong bài sao cho nó khôi phục lại thanh ghi J khi rời khỏi thủ tục. (Bạn có thể giả sử rằng thanh ghi J khác không.)

**2.** $[26]$ Hãy sửa đổi thủ tục vết trong bài sao cho trước khi thực thi mỗi bước chương trình, nó ghi các thông tin sau lên thiết bị băng từ 0.

- Từ máy 1, trường `(0:2)`: vị trí ô nhớ.
- Từ máy 1, trường `(4:5)`: thanh ghi J (trước khi thực thi).
- Từ máy 1, trường `(3:3)`: $2$ nếu chỉ báo so sánh là lớn hơn, $1$ nếu bằng, $0$ nếu nhỏ hơn; cộng thêm $8$ nếu cờ tràn đang không bật trước khi thực thi.
- Từ máy 2: lệnh.
- Từ máy 3: thanh ghi A (trước khi thực thi).
- Các từ máy 4–9: các thanh ghi I1–I6 (trước khi thực thi).
- Từ máy 10: thanh ghi X (trước khi thực thi).

Các từ máy 11–100 của mỗi khối băng từ 100 từ máy cần chứa thêm chín nhóm mười từ máy nữa, theo cùng định dạng như trên.

**3.** $[10]$ Bài tập trước gợi ý việc cho chương trình vết ghi đầu ra của nó lên băng từ. Hãy thảo luận tại sao cách này lại đáng chuộng hơn so với việc in ra trực tiếp.

**► 4.** $[25]$ Điều gì sẽ xảy ra nếu thủ tục vết lại đi vết *chính nó*? Cụ thể, hãy xét hành vi của chương trình nếu hai lệnh `ENTX LEAVEX; JMP *+1` được đặt ngay trước `ENTER`.

**5.** $[28]$ Theo cách tương tự như cách đã dùng để giải bài tập trước, hãy xét tình huống trong đó hai bản sao của thủ tục vết được đặt tại hai vị trí khác nhau trong bộ nhớ, và mỗi bản được thiết lập để vết bản kia. Điều gì sẽ xảy ra?

**► 6.** $[40]$ Hãy viết một thủ tục vết có khả năng tự vết chính nó, theo nghĩa của bài tập 4: Nó phải in ra các bước trong chương trình của chính nó ở tốc độ chậm hơn, và chương trình *đó* lại tiếp tục tự vết chính nó ở tốc độ *chậm hơn* nữa, cứ thế đến vô tận, cho tới khi vượt quá dung lượng bộ nhớ.

**► 7.** $[25]$ Hãy thảo luận cách viết một thủ tục *vết lệnh nhảy* (*jump trace*) hiệu quả, phát sinh ít dữ liệu đầu ra hơn nhiều so với việc vết thông thường. Thay vì hiển thị nội dung các thanh ghi, thủ tục vết lệnh nhảy chỉ đơn giản ghi lại các cú nhảy đã diễn ra. Nó xuất ra một dãy các cặp $(x_1, y_1)$, $(x_2, y_2)$, $\dots$, có nghĩa là chương trình đã nhảy từ ô nhớ $x_1$ tới $y_1$, sau đó (sau khi thực hiện các lệnh trong các ô nhớ $y_1, y_1 + 1, \dots, x_2$) nó lại nhảy từ $x_2$ tới $y_2$, v.v. [Từ thông tin này, một chương trình xử lý tiếp theo hoàn toàn có thể tái tạo lại luồng thực thi của chương trình và suy ra tần suất thực thi của từng lệnh.]
