<!-- [Vol. 1 | Book Page 215 | PDF Page 231] -->

### 1.4.4. Nhập và xuất dữ liệu (Input and Output)

Có lẽ những điểm khác biệt nổi bật nhất giữa máy tính này với máy tính khác chính là các phương tiện sẵn có để thực hiện việc nhập và xuất dữ liệu, cùng các lệnh máy tính dùng để điều khiển những thiết bị ngoại vi đó. Chúng ta không thể hy vọng thảo luận hết trong một cuốn sách duy nhất toàn bộ các vấn đề và kỹ thuật phát sinh trong lĩnh vực này, vì vậy chúng ta sẽ chỉ giới hạn ở việc nghiên cứu các phương pháp nhập-xuất điển hình áp dụng được cho hầu hết các máy tính. Các toán tử nhập-xuất của $\text{MIX}$ đại diện cho một sự dung hòa giữa những phương tiện vô cùng đa dạng hiện có trên các máy thực tế; để đưa ra một ví dụ về cách tư duy đối với việc nhập-xuất, trong mục này chúng ta hãy thảo luận bài toán làm sao đạt được hiệu năng nhập-xuất $\text{MIX}$ tốt nhất.

> $\text{[Đang xây dựng]}$ *Một lần nữa mong độc giả lượng thứ cho chiếc máy tính $\text{MIX}$ có phần lỗi thời với những thẻ đục lỗ, v.v. của nó. Mặc dù những thiết bị cổ lỗ như vậy ngày nay đã hoàn toàn lạc hậu, chúng vẫn có thể dạy cho chúng ta những bài học quan trọng. Máy tính $\text{MMIX}$, khi ra đời, tất nhiên sẽ còn truyền tải những bài học đó tốt hơn nữa.*

Nhiều người sử dụng máy tính cảm thấy rằng việc nhập và xuất không thực sự là một phần của lập trình "đích thực"; nhập và xuất thường bị coi là những công việc tẻ nhạt mà người ta buộc phải làm chỉ vì cần đưa thông tin vào và lấy thông tin ra khỏi máy. Vì lý do này, các phương tiện nhập và xuất của một máy tính thường không được học tới cho đến sau khi mọi tính năng khác đã được xem xét xong, và thường xuyên xảy ra chuyện chỉ một tỷ lệ nhỏ những người lập trình trên một cỗ máy cụ thể từng hiểu tường tận về các chi tiết của việc nhập và xuất. Thái độ này cũng phần nào tự nhiên, bởi lẽ các phương tiện nhập-xuất của máy tính xưa nay vốn chẳng mấy khi đẹp đẽ. Tuy nhiên, tình hình không thể được kỳ vọng sẽ cải thiện cho tới khi có nhiều người hơn dành sự suy ngẫm nghiêm túc cho chủ đề này. Chúng ta sẽ thấy trong mục này và ở những nơi khác (chẳng hạn trong Mục 5.4.6) rằng có một số điều rất thú vị nảy sinh liên quan đến việc nhập-xuất, và quả thực có tồn tại những thuật toán rất đẹp.

Một chút tản mạn ngắn về thuật ngữ có lẽ là phù hợp tại đây. Mặc dù các từ điển tiếng Anh trước đây chỉ liệt kê hai từ "input" (đầu vào) và "output" (đầu ra) như những danh từ ("What kind of input are we getting?" — Chúng ta đang nhận được loại đầu vào nào?), nhưng ngày nay người ta đã quen dùng chúng về mặt ngữ pháp như những tính từ ("Don't drop the input tape." — Đừng làm rơi cuộn băng đầu vào.) và như những ngoại động từ ("Why did the program output this garbage?" — Tại sao chương trình lại xuất ra đống rác này?). Thuật ngữ ghép "input-output" (nhập-xuất) thường được gọi nhất bằng từ viết tắt "I/O". Việc nhập dữ liệu thường được gọi là *đọc* (*reading*), và tương tự, việc xuất dữ liệu được gọi là *ghi* (*writing*). Thứ được nhập vào hoặc xuất ra nhìn chung được gọi là "dữ liệu" ("data") — xét về mặt từ nguyên chặt chẽ trong tiếng Anh, từ "data" vốn là dạng số nhiều của từ "datum", nhưng nó thường được dùng như một danh từ tập hợp ở ngôi số ít ("The data has not been read." — Dữ liệu vẫn chưa được đọc.), giống hệt như từ "information" (thông tin) vừa là số ít vừa là số nhiều. Bài học tiếng Anh hôm nay đến đây là kết thúc.

Bây giờ giả sử rằng chúng ta muốn đọc dữ liệu từ băng từ. Toán tử $\texttt{IN}$ của $\text{MIX}$, như đã định nghĩa trong Mục 1.3.1, chỉ đơn thuần *khởi phát* quá trình nhập, và máy tính vẫn tiếp tục thực thi các lệnh tiếp theo trong khi việc nhập dữ liệu đang diễn ra. Do đó, lệnh "$\texttt{IN 1000(5)}$" sẽ bắt đầu đọc $100$ từ máy từ thiết bị băng từ số $5$ vào các ô nhớ $1000\text{--}1099$, nhưng phần chương trình theo sau không được phép tham chiếu tới các ô nhớ này ngay lập tức. Chương trình chỉ có thể giả định rằng việc nhập đã hoàn tất sau khi (a) một thao tác I/O khác ($\texttt{IN}$, $\texttt{OUT}$, hoặc $\texttt{IOC}$) tham chiếu

<!-- [Vol. 1 | Book Page 216 | PDF Page 232] -->

tới thiết bị $5$ đã được khởi phát, hoặc (b) một lệnh nhảy có điều kiện $\texttt{JBUS(5)}$ hay $\texttt{JRED(5)}$ cho biết thiết bị $5$ không còn "bận" ("busy") nữa.

Do đó, cách đơn giản nhất để đọc một khối băng từ vào các ô nhớ $1000\text{--}1099$ và có sẵn thông tin để dùng là chuỗi hai lệnh
$$\texttt{IN 1000(5); JBUS *(5).}\tag{1}$$
Chúng ta đã sử dụng phương pháp sơ đẳng này trong chương trình của Mục 1.4.2 (xem các dòng $07\text{--}08$ và $52\text{--}53$). Tuy nhiên, phương pháp này nhìn chung gây lãng phí thời gian máy tính, bởi vì một lượng rất lớn thời gian tính toán tiềm năng hữu ích, chẳng hạn $1000u$ hoặc thậm chí $10000u$, bị tiêu tốn vào việc thực thi lặp đi lặp lại lệnh "$\texttt{JBUS}$". Tốc độ chạy của chương trình có thể tăng tới gấp đôi nếu khoảng thời gian phụ thêm này được tận dụng cho việc tính toán. (Xem bài tập 4 và 5.)

Một cách để tránh kiểu "chờ đợi bận" ("busy wait") như vậy là sử dụng hai vùng bộ nhớ cho việc nhập dữ liệu: Chúng ta có thể đọc vào vùng này trong khi đang tính toán với dữ liệu ở vùng kia. Chẳng hạn, chúng ta có thể bắt đầu chương trình của mình bằng lệnh
$$\begin{array}{lll}
\texttt{IN} & \texttt{2000(5)} & \text{Bắt đầu đọc khối đầu tiên.}
\end{array}\tag{2}$$
Sau đó, chúng ta có thể đưa ra năm lệnh sau đây bất cứ khi nào cần một khối băng từ:
$$\begin{array}{lll}
\texttt{ENT1} & \texttt{1000} & \text{Chuẩn bị cho toán tử } \texttt{MOVE}. \\
\texttt{JBUS} & \texttt{*(5)} & \text{Chờ cho tới khi thiết bị 5 sẵn sàng.} \\
\texttt{MOVE} & \texttt{2000(50)} & (2000\text{--}2049) \to (1000\text{--}1049). \\
\texttt{MOVE} & \texttt{2050(50)} & (2050\text{--}2099) \to (1050\text{--}1099). \\
\texttt{IN} & \texttt{2000(5)} & \text{Bắt đầu đọc khối tiếp theo.}
\end{array}\tag{3}$$
Đoạn mã này có cùng hiệu quả tổng thể như $(1)$, nhưng nó giữ cho băng từ đầu vào luôn hoạt động trong khi chương trình làm việc trên dữ liệu nằm tại các ô nhớ $1000\text{--}1099$.

Lệnh cuối cùng của $(3)$ bắt đầu đọc một khối băng từ vào các ô nhớ $2000\text{--}2099$ trước cả khi khối đứng trước đó được đem ra xem xét. Kỹ thuật này được gọi là "đọc trước" ("reading ahead") hay *nhập đón trước* (*anticipated input*) — nó được thực hiện với niềm tin rằng rốt cuộc khối dữ liệu đó sẽ cần đến. Tuy nhiên, trên thực tế, chúng ta có thể phát hiện ra rằng không cần thêm dữ liệu đầu vào nào nữa sau khi bắt đầu kiểm tra khối dữ liệu trong $1000\text{--}1099$. Chẳng hạn, hãy xét tình huống tương tự trong chương trình đồng chương trình ở Mục 1.4.2, nơi dữ liệu đầu vào đến từ các thẻ đục lỗ thay vì băng từ: Một dấu "$\texttt{.}$" xuất hiện ở bất kỳ đâu trên thẻ đều có nghĩa đó là tấm thẻ cuối cùng của xấp thẻ. Một tình huống như vậy sẽ khiến việc nhập đón trước trở nên bất khả thi, trừ phi chúng ta có thể giả định rằng hoặc (a) một thẻ trắng hay một thẻ đuôi (trailer card) đặc biệt nào khác luôn đi kèm phía sau xấp thẻ đầu vào, hoặc (b) một dấu hiệu nhận biết (ví dụ như "$\texttt{.}$") sẽ xuất hiện tại, chẳng hạn, cột $80$ của tấm thẻ cuối cùng trong xấp thẻ. Bất cứ khi nào sử dụng việc nhập đón trước, ta luôn phải cung cấp một phương thức nào đó để kết thúc quá trình nhập một cách hợp lý ở cuối chương trình.

Kỹ thuật gối chồng thời gian tính toán và thời gian I/O lên nhau được gọi là *đệm* (*buffering*), trong khi phương pháp sơ đẳng $(1)$ được gọi là nhập *không đệm* (*unbuffered*). Vùng bộ nhớ $2000\text{--}2099$ dùng để lưu dữ liệu đầu vào đón trước trong $(3)$, cũng như vùng $1000\text{--}1099$ nơi dữ liệu đầu vào được chuyển tới, được gọi là một *vùng đệm* (*buffer*). Từ điển *Webster's New World Dictionary* định nghĩa "buffer" là "bất kỳ người hay vật nào có tác dụng làm giảm chấn động", và thuật ngữ này hoàn toàn xác đáng bởi vì kỹ thuật đệm có xu hướng giữ cho các thiết bị

<!-- [Vol. 1 | Book Page 217 | PDF Page 233] -->

I/O vận hành trơn tru. (Các kỹ sư máy tính thường dùng từ "buffer" theo một nghĩa khác, để chỉ một bộ phận của chính thiết bị I/O dùng để lưu trữ thông tin trong quá trình truyền. Tuy nhiên, trong cuốn sách này, "vùng đệm" sẽ biểu thị một vùng *bộ nhớ* được người lập trình sử dụng để lưu dữ liệu I/O.)

Chuỗi lệnh $(3)$ không phải lúc nào cũng ưu việt hơn $(1)$, mặc dù các trường hợp ngoại lệ là rất hiếm. Chúng ta hãy so sánh thời gian thực thi: Giả sử $T$ là thời gian cần thiết để nhập $100$ từ máy, và giả sử $C$ là thời gian tính toán xen giữa các yêu cầu nhập dữ liệu. Phương pháp $(1)$ đòi hỏi một khoảng thời gian về cơ bản là $T + C$ cho mỗi khối băng từ, trong khi phương pháp $(3)$ về cơ bản tốn $\max(C, T) + 202u$. (Đại lượng $202u$ là thời gian cần thiết cho hai lệnh $\texttt{MOVE}$.) Một cách để nhìn nhận thời gian chạy này là xét "thời gian đường găng" ("critical path time") — trong trường hợp này là khoảng thời gian mà thiết bị I/O bị nhàn rỗi giữa các lần sử dụng. Phương pháp $(1)$ để thiết bị nhàn rỗi trong $C$ đơn vị thời gian, trong khi phương pháp $(3)$ chỉ để nó nhàn rỗi trong $202$ đơn vị thời gian (giả sử rằng $C < T$).

Các lệnh $\texttt{MOVE}$ tương đối chậm trong $(3)$ là điều không mong muốn, đặc biệt bởi vì chúng chiếm mất thời gian đường găng vào lúc mà thiết bị băng từ buộc phải nằm chờ. Một sự cải tiến gần như hiển nhiên đối với phương pháp này cho phép chúng ta tránh được các lệnh $\texttt{MOVE}$ đó: Chương trình bên ngoài có thể được sửa lại để nó tham chiếu luân phiên tới các ô nhớ $1000\text{--}1099$ và $2000\text{--}2099$. Trong khi đang đọc dữ liệu vào vùng đệm này, chúng ta có thể tính toán với thông tin nằm trong vùng đệm kia; sau đó chúng ta lại bắt đầu đọc vào vùng đệm thứ hai trong khi tính toán với thông tin trong vùng đệm thứ nhất. Đây là kỹ thuật quan trọng được gọi là *hoán đổi vùng đệm* (*buffer swapping*). Địa chỉ của vùng đệm hiện hành đang được quan tâm sẽ được giữ trong một thanh ghi chỉ số (hoặc, nếu không còn thanh ghi chỉ số nào rảnh, trong một ô nhớ). Chúng ta đã từng thấy một ví dụ về hoán đổi vùng đệm áp dụng cho việc xuất dữ liệu trong Thuật toán 1.3.2P (xem các bước P9–P11) và chương trình đi kèm.

Để lấy một ví dụ về hoán đổi vùng đệm khi nhập dữ liệu, giả sử chúng ta có một ứng dụng máy tính trong đó mỗi khối băng từ bao gồm $100$ mục dữ liệu riêng rẽ, mỗi mục dài một từ máy. Chương trình dưới đây là một chương trình con lấy ra từ máy tiếp theo của đầu vào và bắt đầu đọc vào một khối mới nếu khối hiện tại đã cạn.

$$\begin{array}{rlllp{5cm}}
\mathit{01} & \texttt{WORDIN} & \texttt{STJ} & \texttt{1F} & \text{Lưu địa chỉ thoát.} \\
\mathit{02} & & \texttt{INC6} & \texttt{1} & \text{Tiến tới từ máy tiếp theo.} \\
\mathit{03} & \texttt{2H} & \texttt{LDA} & \texttt{0,6} & \text{Đã đến cuối} \\
\mathit{04} & & \texttt{CMPA} & \texttt{=SENTINEL=} & \quad\text{vùng đệm chưa?} \\
\mathit{05} & \texttt{1H} & \texttt{JNE} & \texttt{*} & \text{Nếu chưa, thoát.} \\
\mathit{06} & & \texttt{IN} & \texttt{-100,6(U)} & \text{Nạp đầy lại vùng đệm này.} \\
\mathit{07} & & \texttt{LD6} & \texttt{1,6} & \text{Chuyển sang vùng đệm} \\
\mathit{08} & & \texttt{JMP} & \texttt{2B} & \quad\text{kia và quay lại.} \\
\mathit{09} & \texttt{INBUF1} & \texttt{ORIG} & \texttt{*+100} & \text{Vùng đệm thứ nhất} \\
\mathit{10} & & \texttt{CON} & \texttt{SENTINEL} & \text{Lính canh ở cuối vùng đệm} \\
\mathit{11} & & \texttt{CON} & \texttt{*+1} & \text{Địa chỉ của vùng đệm kia} \\
\mathit{12} & \texttt{INBUF2} & \texttt{ORIG} & \texttt{*+100} & \text{Vùng đệm thứ hai} \\
\mathit{13} & & \texttt{CON} & \texttt{SENTINEL} & \text{Lính canh ở cuối vùng đệm} \\
\mathit{14} & & \texttt{CON} & \texttt{INBUF1} & \text{Địa chỉ của vùng đệm kia}\quad\blacksquare
\end{array}\tag{4}$$

Trong thủ tục này, thanh ghi chỉ số $6$ được dùng để trỏ tới từ máy đầu vào vừa đọc gần nhất; chúng ta giả sử rằng chương trình gọi không làm thay đổi thanh ghi này. Ký hiệu $\texttt{U}$

<!-- [Vol. 1 | Book Page 218 | PDF Page 234] -->

chỉ một thiết bị băng từ, và ký hiệu $\texttt{SENTINEL}$ (lính canh) chỉ một giá trị được biết chắc (dựa vào đặc trưng của chương trình) là *không bao giờ xuất hiện* trong bất kỳ khối băng từ nào.

Cần lưu ý một số điểm về chương trình con này:

1) Hằng số lính canh xuất hiện ở vị trí từ máy thứ $101$ của mỗi vùng đệm, tạo thành một phép kiểm tra kết thúc vùng đệm rất thuận tiện. Tuy nhiên, trong nhiều ứng dụng, kỹ thuật lính canh sẽ không đáng tin cậy, bởi vì bất kỳ giá trị từ máy nào cũng có thể xuất hiện trên băng từ. Nếu chúng ta đang nhập dữ liệu từ thẻ đục lỗ, một phương pháp tương tự (với từ máy thứ $17$ của vùng đệm bằng giá trị lính canh) luôn có thể được sử dụng mà không sợ sai sót; trong trường hợp đó, bất kỳ từ máy âm nào cũng có thể đóng vai trò làm lính canh, bởi lẽ dữ liệu nhập từ thẻ của $\text{MIX}$ luôn cho các từ máy không âm.

2) Mỗi vùng đệm chứa địa chỉ của vùng đệm kia (xem các dòng $07$, $11$, và $14$). Việc "liên kết với nhau" như thế này giúp quá trình hoán đổi diễn ra dễ dàng.

3) Không cần đến lệnh $\texttt{JBUS}$ nào cả, bởi vì thao tác nhập tiếp theo đã được khởi phát trước khi bất kỳ từ máy nào của khối trước đó được truy cập. Nếu hai đại lượng $C$ và $T$ vẫn lần lượt chỉ thời gian tính toán và thời gian băng từ như trước, thì thời gian thực thi trên mỗi khối băng từ giờ đây là $\max(C, T)$; do đó ta hoàn toàn có thể giữ cho băng từ chạy ở tốc độ tối đa nếu $C \le T$. (*Lưu ý:* Tuy nhiên, $\text{MIX}$ là một máy tính được lý tưởng hóa ở khía cạnh này, bởi chương trình không phải xử lý lỗi I/O nào. Trên hầu hết các máy thực tế, sẽ cần một vài lệnh để kiểm tra xem thao tác trước đó đã hoàn tất thành công hay chưa ngay trước lệnh "$\texttt{IN}$" tại đây.)

4) Để chương trình con $(4)$ hoạt động đúng, cần phải thiết lập trạng thái khởi đầu thích hợp khi chương trình bắt đầu chạy. Chi tiết xin dành lại cho độc giả (xem bài tập 6).

5) Chương trình con $\texttt{WORDIN}$ làm cho thiết bị băng từ trông như thể có độ dài khối bằng $1$ thay vì $100$ đối với phần còn lại của chương trình. Ý tưởng ghép nhiều bản ghi (record) định hướng chương trình vào đầy một khối băng từ vật lý duy nhất được gọi là *đóng khối bản ghi* (*blocking of records*).

Các kỹ thuật mà chúng ta vừa minh họa cho việc nhập dữ liệu cũng áp dụng được cho việc xuất dữ liệu chỉ với những thay đổi nhỏ (xem bài tập 2 và 3).

![Hình 23. Một vòng vùng đệm ($N = 6$).](../../assets/vol1/fig23_circle_of_buffers.png)

**Hình 23.** Một vòng vùng đệm ($N = 6$).

**Đa vùng đệm (Multiple buffers).** Hoán đổi vùng đệm chỉ là trường hợp đặc biệt $N = 2$ của một phương pháp tổng quát sử dụng $N$ vùng đệm. Trong một số ứng dụng, người ta muốn có nhiều hơn hai vùng đệm; chẳng hạn, hãy xét dạng thuật toán sau:

<!-- [Vol. 1 | Book Page 219 | PDF Page 235] -->

- **Bước 1.** Đọc năm khối liên tiếp thật nhanh.
- **Bước 2.** Thực hiện một phép tính khá dài dựa trên dữ liệu này.
- **Bước 3.** Quay lại bước 1.

Ở đây năm hoặc sáu vùng đệm sẽ là đáng mong muốn, để lô năm khối tiếp theo có thể được đọc vào trong suốt thời gian thực hiện bước 2. Xu hướng hoạt động I/O diễn ra "dồn cục" ("bunched") như thế này khiến kỹ thuật đa vùng đệm trở thành một sự cải tiến đáng giá so với hoán đổi hai vùng đệm.

Giả sử chúng ta có $N$ vùng đệm cho một quá trình nhập hoặc xuất nào đó sử dụng một thiết bị I/O duy nhất; chúng ta sẽ hình dung các vùng đệm được sắp xếp thành một vòng tròn, như trong Hình 23. Chương trình nằm ngoài tiến trình quản lý đệm có thể được giả định là có dạng tổng quát sau đây đối với thiết bị I/O đang xét:
$$\begin{gathered}
\vdots \\
\texttt{ASSIGN} \\
\vdots \\
\texttt{RELEASE} \\
\vdots \\
\texttt{ASSIGN} \\
\vdots \\
\texttt{RELEASE} \\
\vdots
\end{gathered}$$
nói cách khác, chúng ta có thể giả định rằng chương trình luân phiên giữa một hành động gọi là "$\texttt{ASSIGN}$" (Cấp phát) và một hành động gọi là "$\texttt{RELEASE}$" (Giải phóng), ngăn cách nhau bởi các phép tính toán khác không làm ảnh hưởng tới việc cấp phát vùng đệm.

- $\texttt{ASSIGN}$ có nghĩa là chương trình nhận được địa chỉ của vùng đệm tiếp theo; địa chỉ này được gán làm giá trị của một biến chương trình nào đó.
- $\texttt{RELEASE}$ có nghĩa là chương trình đã làm việc xong với vùng đệm hiện hành.

Giữa $\texttt{ASSIGN}$ và $\texttt{RELEASE}$, chương trình giao tiếp với một trong các vùng đệm, được gọi là vùng đệm *hiện hành* (*current* buffer area); còn giữa $\texttt{RELEASE}$ và $\texttt{ASSIGN}$, chương trình không tham chiếu tới bất kỳ vùng đệm nào.

Về mặt lý thuyết, $\texttt{ASSIGN}$ có thể diễn ra ngay lập tức sau $\texttt{RELEASE}$, và các thảo luận về kỹ thuật đệm thường dựa trên giả định này. Tuy nhiên, nếu $\texttt{RELEASE}$ được thực hiện sớm nhất có thể, tiến trình đệm sẽ có nhiều tự do hơn và hoạt động hiệu quả hơn; bằng cách tách bạch hai chức năng về bản chất khác nhau là $\texttt{ASSIGN}$ và $\texttt{RELEASE}$, chúng ta sẽ thấy kỹ thuật đệm vẫn rất dễ hiểu, và phần thảo luận của chúng ta sẽ có ý nghĩa ngay cả khi $N = 1$.

Để cụ thể hơn, chúng ta hãy xét riêng hai trường hợp nhập và xuất. Đối với việc nhập dữ liệu, giả sử chúng ta đang làm việc với một máy đọc thẻ. Hành động $\texttt{ASSIGN}$ có nghĩa là chương trình cần xem thông tin từ một tấm thẻ mới; chúng ta muốn đặt một thanh ghi chỉ số bằng địa chỉ bộ nhớ nơi chứa ảnh thẻ (card image) tiếp theo. Hành động $\texttt{RELEASE}$ diễn ra khi thông tin trong ảnh thẻ hiện hành không còn cần đến nữa — nó đã được chương trình tiêu hóa xong bằng cách nào đó, có thể đã được sao chép

<!-- [Vol. 1 | Book Page 220 | PDF Page 236] -->

sang một phần khác của bộ nhớ, v.v. Do đó vùng đệm hiện hành có thể được nạp tiếp dữ liệu đầu vào đón trước mới.

Đối với việc xuất dữ liệu, hãy xét trường hợp của một máy in dòng. Hành động $\texttt{ASSIGN}$ diễn ra khi cần một vùng đệm trống để đặt ảnh dòng (line image) vào đó chuẩn bị in. Chúng ta muốn đặt một thanh ghi chỉ số bằng địa chỉ bộ nhớ của một vùng như vậy. Hành động $\texttt{RELEASE}$ diễn ra khi ảnh dòng này đã được thiết lập hoàn chỉnh trong vùng đệm, ở dạng sẵn sàng để đem in.

*Ví dụ:* Để in nội dung của các ô nhớ $0800\text{--}0823$, chúng ta có thể viết
$$\begin{array}{lll}
\texttt{JMP} & \texttt{ASSIGNP} & (\text{Đặt } \text{rI5} \text{ bằng địa chỉ vùng đệm}) \\
\texttt{ENT1} & \texttt{0,5} & \\
\texttt{MOVE} & \texttt{800(24)} & \text{Chuyển 24 từ máy vào vùng đệm đầu ra.} \\
\texttt{JMP} & \texttt{RELEASEP} &
\end{array}\tag{5}$$
trong đó $\texttt{ASSIGNP}$ và $\texttt{RELEASEP}$ biểu thị các chương trình con thực hiện hai chức năng đệm cho máy in dòng.

Trong tình huống tối ưu, xét từ góc độ của máy tính, thao tác $\texttt{ASSIGN}$ hầu như sẽ không tốn chút thời gian thực thi nào. Điều này có nghĩa là, khi nhập dữ liệu, mỗi ảnh thẻ đều đã được đọc đón trước, nên dữ liệu luôn có sẵn ngay khi chương trình cần đến nó; và khi xuất dữ liệu, điều đó có nghĩa là sẽ luôn có sẵn một chỗ trống trong bộ nhớ để ghi ảnh dòng. Trong cả hai trường hợp, không có chút thời gian nào bị tiêu tốn để chờ đợi thiết bị I/O.

Để giúp mô tả thuật toán đệm và làm cho nó thêm phần sinh động, chúng ta sẽ nói rằng các vùng đệm mang màu xanh lá, vàng, hoặc đỏ (được ký hiệu là G, Y, và R trong Hình 24).

*Xanh lá (Green)* có nghĩa là vùng đệm đã sẵn sàng để được $\texttt{ASSIGN}$ (cấp phát); điều này có nghĩa là nó đã được nạp đầy thông tin đón trước (trong tình huống nhập), hoặc nó đang là một vùng trống (trong tình huống xuất).

*Vàng (Yellow)* có nghĩa là vùng đệm đã được $\texttt{ASSIGN}$ nhưng chưa được $\texttt{RELEASE}$ (giải phóng); điều này có nghĩa nó đang là vùng đệm hiện hành, và chương trình đang giao tiếp với nó.

*Đỏ (Red)* có nghĩa là vùng đệm đã được $\texttt{RELEASE}$; như vậy nó là một vùng trống (trong tình huống nhập) hoặc nó đã được điền đầy thông tin cần xuất (trong tình huống xuất).

Hình 23 cho thấy hai "con trỏ" gắn với vòng vùng đệm. Về mặt khái niệm, đây là các thanh ghi chỉ số trong chương trình. $\texttt{NEXTG}$ và $\texttt{NEXTR}$ lần lượt trỏ tới vùng đệm "xanh tiếp theo" và "đỏ tiếp theo". Một con trỏ thứ ba, $\texttt{CURRENT}$ (thể hiện trong Hình 24), chỉ định vùng đệm màu vàng khi có một vùng đệm như vậy hiện diện.

Các thuật toán dưới đây áp dụng tốt như nhau cho cả việc nhập lẫn việc xuất, nhưng để cụ thể, trước hết chúng ta sẽ xét trường hợp nhập dữ liệu từ máy đọc thẻ. Giả sử một chương trình đã đạt tới trạng thái thể hiện trong Hình 23. Điều này có nghĩa là bốn ảnh thẻ đã được tiến trình đệm đọc đón trước, và chúng đang nằm trong các vùng đệm màu xanh lá. Tại thời điểm này, có hai việc đang diễn ra *đồng thời:* (a) Chương trình đang tính toán, ngay sau một thao tác $\texttt{RELEASE}$; (b) một tấm thẻ đang được đọc vào vùng đệm được trỏ bởi $\texttt{NEXTR}$. Trạng thái này sẽ tiếp diễn cho tới khi chu trình nhập hoàn tất (khi đó thiết bị sẽ chuyển từ "bận" sang "sẵn sàng"), hoặc cho tới khi chương trình thực hiện một thao tác $\texttt{ASSIGN}$. Giả sử điều thứ hai xảy ra trước; khi đó vùng đệm được trỏ bởi $\texttt{NEXTG}$ sẽ đổi sang màu vàng (nó được cấp phát làm vùng đệm hiện hành),

<!-- [Vol. 1 | Book Page 221 | PDF Page 237] -->

![Hình 24. Chuyển trạng thái vùng đệm, (a) sau ASSIGN, (b) sau khi hoàn tất I/O, và (c) sau RELEASE.](../../assets/vol1/fig24_buffer_transitions.png)

**Hình 24.** Chuyển trạng thái vùng đệm, (a) sau $\texttt{ASSIGN}$, (b) sau khi hoàn tất I/O, và (c) sau $\texttt{RELEASE}$.

$\texttt{NEXTG}$ dịch chuyển theo chiều kim đồng hồ, và chúng ta đi tới trạng thái thể hiện trong Hình 24(a). Nếu lúc này thao tác nhập hoàn tất, ta có thêm một khối dữ liệu đón trước nữa; vì vậy vùng đệm đó đổi từ đỏ sang xanh lá, và $\texttt{NEXTR}$ dịch chuyển sang bên như thể hiện trong Hình 24(b). Nếu tiếp theo đó là thao tác $\texttt{RELEASE}$, chúng ta thu được Hình 24(c).

Để xem một ví dụ liên quan đến việc xuất dữ liệu, hãy xem Hình 27 ở trang 226. Hình minh họa đó cho thấy "màu sắc" của các vùng đệm theo thời gian, trong một chương trình mở đầu bằng bốn thao tác xuất nhanh, sau đó tạo ra bốn thao tác xuất với nhịp độ chậm, và cuối cùng phát ra hai thao tác xuất liên tiếp thật nhanh khi chương trình kết thúc. Có ba vùng đệm xuất hiện trong ví dụ đó.

Hai con trỏ $\texttt{NEXTR}$ và $\texttt{NEXTG}$ cứ thế vui vẻ chạy quanh vòng tròn, mỗi con trỏ chạy ở một tốc độ độc lập, theo chiều kim đồng hồ. Đó là một cuộc đua giữa chương trình (vốn biến các vùng đệm từ xanh lá sang đỏ) và tiến trình đệm I/O (vốn biến chúng từ đỏ sang xanh lá). Có hai tình huống xung đột có thể xảy ra:

- **a)** nếu $\texttt{NEXTG}$ tìm cách vượt qua $\texttt{NEXTR}$, chương trình đã chạy nhanh hơn thiết bị I/O và nó buộc phải chờ cho tới khi thiết bị sẵn sàng.
- **b)** nếu $\texttt{NEXTR}$ tìm cách vượt qua $\texttt{NEXTG}$, thiết bị I/O đã chạy nhanh hơn chương trình và chúng ta phải tạm dừng nó lại cho tới khi lệnh $\texttt{RELEASE}$ tiếp theo được đưa ra.

Cả hai tình huống này đều được khắc họa trong Hình 27. (Xem bài tập 9.)

May mắn thay, mặc dù phần giải thích vừa rồi về các ý tưởng đằng sau vòng vùng đệm khá dài dòng, nhưng các thuật toán thực sự để xử lý tình huống này lại hết sức đơn giản. Trong phần mô tả dưới đây,
$$\begin{aligned}
N &= \text{tổng số vùng đệm;} \\
n &= \text{số lượng vùng đệm đỏ hiện tại.}
\end{aligned}\tag{6}$$
Biến $n$ được sử dụng trong thuật toán dưới đây để tránh sự giao thoa đụng độ giữa $\texttt{NEXTG}$ và $\texttt{NEXTR}$.

**Thuật toán A** ($\texttt{ASSIGN}$). Thuật toán này bao gồm các bước hàm ý bởi hành động $\texttt{ASSIGN}$ bên trong một chương trình tính toán, như đã mô tả ở trên.

- **A1.** [Chờ cho tới khi $n < N$.] Nếu $n = N$, giữ chương trình chờ cho tới khi $n < N$. (Nếu $n = N$, không có vùng đệm nào sẵn sàng để được cấp phát; nhưng Thuật toán B ở dưới, vốn chạy song song với thuật toán này, rốt cuộc sẽ tạo ra được một vùng đệm màu xanh lá.)

<!-- [Vol. 1 | Book Page 222 | PDF Page 238] -->

- **A2.** [$\texttt{CURRENT} \leftarrow \texttt{NEXTG}$.] Đặt $\texttt{CURRENT} \leftarrow \texttt{NEXTG}$ (qua đó cấp phát vùng đệm hiện hành).
- **A3.** [Tiến $\texttt{NEXTG}$.] Tiến $\texttt{NEXTG}$ tới vùng đệm tiếp theo theo chiều kim đồng hồ. $\blacksquare$

**Thuật toán R** ($\texttt{RELEASE}$). Thuật toán này bao gồm các bước hàm ý bởi hành động $\texttt{RELEASE}$ bên trong một chương trình tính toán, như đã mô tả ở trên.

- **R1.** [Tăng $n$.] Tăng $n$ thêm một. $\blacksquare$

**Thuật toán B** (*Điều khiển vùng đệm*). Thuật toán này thực hiện việc khởi phát thực sự các toán tử I/O trong máy; nó được thực thi "đồng thời" với chương trình chính, theo nghĩa được mô tả dưới đây.

- **B1.** [Tính toán.] Để chương trình chính tính toán trong một khoảng thời gian ngắn; bước B2 sẽ được thực thi sau một độ trễ thời gian nhất định, vào thời điểm mà thiết bị I/O đã sẵn sàng cho một thao tác khác.
- **B2.** [$n = 0$?] Nếu $n = 0$, quay lại B1. (Như vậy, nếu không có vùng đệm nào màu đỏ, không có hành động I/O nào có thể được thực hiện.)
- **B3.** [Khởi phát I/O.] Khởi phát việc truyền dữ liệu giữa vùng đệm được chỉ định bởi $\texttt{NEXTR}$ và thiết bị I/O.
- **B4.** [Tính toán.] Để chương trình chính chạy trong một khoảng thời gian; sau đó chuyển sang bước B5 khi thao tác I/O hoàn tất.
- **B5.** [Tiến $\texttt{NEXTR}$.] Tiến $\texttt{NEXTR}$ tới vùng đệm tiếp theo theo chiều kim đồng hồ.
- **B6.** [Giảm $n$.] Giảm $n$ đi một, và quay lại B2. $\blacksquare$

Trong các thuật toán này, chúng ta có hai tiến trình độc lập diễn ra "đồng thời", đó là chương trình điều khiển đệm và chương trình tính toán. Hai tiến trình này, trên thực tế, chính là các *đồng chương trình*, mà chúng ta sẽ gọi là $\texttt{CONTROL}$ và $\texttt{COMPUTE}$. Đồng chương trình $\texttt{CONTROL}$ nhảy sang $\texttt{COMPUTE}$ ở các bước B1 và B4; đồng chương trình $\texttt{COMPUTE}$ nhảy sang $\texttt{CONTROL}$ bằng cách cài đan xen các lệnh "nhảy nếu sẵn sàng" ("jump ready") tại các khoảng cách rải rác trong chương trình của nó.

Việc viết mã thuật toán này cho $\text{MIX}$ cực kỳ đơn giản. Để thuận tiện, giả sử rằng các vùng đệm được liên kết sao cho từ máy nằm *ngay trước* mỗi vùng đệm chứa địa chỉ của vùng đệm tiếp theo; chẳng hạn, với $N = 3$ vùng đệm chúng ta có $\texttt{CONTENTS(BUF1} - 1) = \texttt{BUF2}$, $\texttt{CONTENTS(BUF2} - 1) = \texttt{BUF3}$, và $\texttt{CONTENTS(BUF3} - 1) = \texttt{BUF1}$.

**Chương trình A** ($\texttt{ASSIGN}$, *một chương trình con nằm trong đồng chương trình $\texttt{COMPUTE}$*). $\text{rI4} \equiv \texttt{CURRENT}$; $\text{rI6} \equiv n$; chuỗi lệnh gọi là $\texttt{JMP ASSIGN}$; khi thoát ra, $\text{rX}$ chứa $\texttt{NEXTG}$.

$$\begin{array}{llll}
\texttt{ASSIGN} & \texttt{STJ} & \texttt{9F} & \text{Liên kết chương trình con} \\
\texttt{1H} & \texttt{JRED} & \texttt{CONTROL(U)} & \underline{\text{A1. Chờ cho tới khi } n < N.} \\
& \texttt{CMP6} & \texttt{=N=} & \\
& \texttt{JE} & \texttt{1B} & \\
& \texttt{LD4} & \texttt{NEXTG} & \underline{\text{A2. } \texttt{CURRENT} \leftarrow \texttt{NEXTG}.} \\
& \texttt{LDX} & \texttt{-1,4} & \underline{\text{A3. Tiến } \texttt{NEXTG}.} \\
& \texttt{STX} & \texttt{NEXTG} & \\
\texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát.}\quad\blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 223 | PDF Page 239] -->

![Hình 25. Các thuật toán cho đa vùng đệm.](../../assets/vol1/fig25_multiple_buffering_algorithms.png)

**Hình 25.** Các thuật toán cho đa vùng đệm.

**Chương trình R** ($\texttt{RELEASE}$, *đoạn mã được dùng bên trong đồng chương trình $\texttt{COMPUTE}$*). $\text{rI6} \equiv n$. Đoạn mã ngắn này sẽ được chèn vào bất cứ nơi nào cần thực hiện $\texttt{RELEASE}$.

$$\begin{array}{lll}
\texttt{INC6} & \texttt{1} & \underline{\text{R1. Tăng } n.} \\
\texttt{JRED} & \texttt{CONTROL(U)} & \text{Có thể nhảy sang đồng chương trình } \texttt{CONTROL}\quad\blacksquare
\end{array}$$

**Chương trình B** (*Đồng chương trình $\texttt{CONTROL}$*). $\text{rI6} \equiv n$, $\text{rI5} \equiv \texttt{NEXTR}$.

$$\begin{array}{llll}
\texttt{CONT1} & \texttt{JMP} & \texttt{COMPUTE} & \underline{\text{B1. Tính toán.}} \\
\texttt{1H} & \texttt{J6Z} & \texttt{*-1} & \underline{\text{B2. } n = 0?} \\
& \texttt{IN} & \texttt{0,5(U)} & \underline{\text{B3. Khởi phát I/O.}} \\
& \texttt{JMP} & \texttt{COMPUTE} & \underline{\text{B4. Tính toán.}} \\
& \texttt{LD5} & \texttt{-1,5} & \underline{\text{B5. Tiến } \texttt{NEXTR}.} \\
& \texttt{DEC6} & \texttt{1} & \underline{\text{B6. Giảm } n.} \\
& \texttt{JMP} & \texttt{1B}\quad\blacksquare &
\end{array}$$

Bên cạnh đoạn mã trên, chúng ta còn có phần liên kết đồng chương trình thông thường
$$\begin{array}{llllll}
\texttt{CONTROL} & \texttt{STJ} & \texttt{COMPUTEX} & \qquad \texttt{COMPUTE} & \texttt{STJ} & \texttt{CONTROLX} \\
\texttt{CONTROLX} & \texttt{JMP} & \texttt{CONT1} & \qquad \texttt{COMPUTEX} & \texttt{JMP} & \texttt{COMP1}
\end{array}$$
và lệnh "$\texttt{JRED CONTROL(U)}$" nên được đặt bên trong $\texttt{COMPUTE}$ với tần suất khoảng năm mươi lệnh một lần.

Như vậy, các chương trình dành cho đa vùng đệm về thực chất chỉ gói gọn trong bảy lệnh cho $\texttt{CONTROL}$, tám lệnh cho $\texttt{ASSIGN}$, và hai lệnh cho $\texttt{RELEASE}$.

Có lẽ điều đáng kinh ngạc là *cùng một* thuật toán y hệt nhau lại hoạt động tốt cho cả việc nhập lẫn việc xuất. Điểm khác biệt nằm ở đâu — làm sao thủ tục điều khiển biết được khi nào cần đọc đón trước (đối với việc nhập) hay đi trễ lại phía sau (đối với việc xuất)? Câu trả lời nằm ở các điều kiện khởi tạo: Đối với việc nhập, chúng ta bắt đầu với $n = N$ (tất cả các vùng đệm đều màu đỏ) và đối với việc xuất, chúng ta bắt đầu với $n = 0$ (tất cả các vùng đệm đều màu xanh lá).Một khi thủ tục đã được khởi động đúng cách, nó sẽ tiếp tục hành xử tương ứng như một tiến trình nhập hoặc một tiến trình xuất. Điều kiện khởi tạo còn lại là $\texttt{NEXTR} = \texttt{NEXTG}$, cả hai cùng trỏ vào một vùng đệm nào đó.

Khi kết thúc chương trình, cần phải dừng tiến trình I/O lại (nếu là nhập dữ liệu) hoặc chờ cho tới khi nó hoàn tất (đối với việc xuất dữ liệu); chi tiết xin dành cho độc giả (xem bài tập 12 và 13).

<!-- [Vol. 1 | Book Page 224 | PDF Page 240] -->

Một câu hỏi quan trọng cần đặt ra là nên chọn giá trị $N$ bằng bao nhiêu là tốt nhất. Chắc chắn khi $N$ tăng lên, tốc độ của chương trình sẽ không giảm đi, nhưng nó cũng sẽ không tăng lên mãi được và vì thế chúng ta sẽ chạm tới ngưỡng hiệu suất giảm dần. Chúng ta hãy nhắc lại hai đại lượng $C$ và $T$, lần lượt biểu thị thời gian tính toán giữa các toán tử I/O và bản thân thời gian I/O. Chính xác hơn, gọi $C$ là khoảng thời gian giữa các lệnh $\texttt{ASSIGN}$ liên tiếp, và gọi $T$ là khoảng thời gian cần thiết để truyền một khối dữ liệu. Nếu $C$ luôn *lớn hơn* $T$, thì $N = 2$ là đủ, bởi không khó để thấy rằng chỉ với hai vùng đệm chúng ta đã giữ cho máy tính luôn bận rộn ở mọi thời điểm. Nếu $C$ luôn *nhỏ hơn* $T$, thì một lần nữa $N = 2$ cũng là đủ, bởi chúng ta đã giữ cho thiết bị I/O luôn bận rộn ở mọi thời điểm (trừ phi thiết bị có những ràng buộc định thời đặc biệt như trong bài tập 19). Do đó, những giá trị $N$ lớn hơn chủ yếu hữu ích khi $C$ biến thiên giữa các giá trị nhỏ và các giá trị lớn; số lượng trung bình các giá trị nhỏ liên tiếp, cộng thêm $1$, có thể là con số thích hợp cho $N$, nếu các giá trị lớn của $C$ dài hơn $T$ đáng kể. (Tuy nhiên, lợi thế của việc đệm hầu như bị triệt tiêu hoàn toàn nếu mọi thao tác nhập đều diễn ra ở đầu chương trình và mọi thao tác xuất đều diễn ra ở cuối chương trình.) Nếu khoảng thời gian giữa $\texttt{ASSIGN}$ và $\texttt{RELEASE}$ luôn khá nhỏ, thì giá trị của $N$ có thể giảm đi $1$ trong toàn bộ phần thảo luận trên mà hầu như không ảnh hưởng tới thời gian chạy.

Cách tiếp cận kỹ thuật đệm này có thể được biến tấu theo nhiều cách, và chúng ta sẽ điểm qua một vài cách trong số đó. Cho đến nay chúng ta vẫn giả sử rằng chỉ có một thiết bị I/O duy nhất được sử dụng; trong thực tế, tất nhiên sẽ có nhiều thiết bị cùng được sử dụng một lúc.

Có một số cách để tiếp cận bài toán nhiều thiết bị. Trong trường hợp đơn giản nhất, chúng ta có thể bố trí một vòng vùng đệm riêng cho từng thiết bị. Mỗi thiết bị sẽ có các giá trị $n$, $N$, $\texttt{NEXTR}$, $\texttt{NEXTG}$, và $\texttt{CURRENT}$ của riêng nó, cùng đồng chương trình $\texttt{CONTROL}$ của riêng nó. Cách này sẽ mang lại hoạt động đệm hiệu quả đồng thời trên mọi thiết bị I/O.

Ta cũng có thể "gộp chung" ("pool") các vùng đệm có cùng kích thước lại với nhau, để hai hay nhiều thiết bị cùng chia sẻ các vùng đệm từ một danh sách chung. Việc này có thể được xử lý bằng cách sử dụng các kỹ thuật bộ nhớ liên kết ở Chương 2, với tất cả các vùng đệm nhập màu đỏ được liên kết với nhau trong một danh sách và tất cả các vùng đệm xuất màu xanh lá được liên kết với nhau trong một danh sách khác. Trong trường hợp này, cần phải phân biệt giữa nhập và xuất, đồng thời viết lại các thuật toán mà không dùng $n$ và $N$. Thuật toán có thể bị kẹt cứng không lối thoát nếu tất cả các vùng đệm trong kho chung đều bị lấp đầy bởi dữ liệu đầu vào đọc đón trước; vì vậy cần phải kiểm tra để luôn có ít nhất một vùng đệm (tốt nhất là một vùng đệm cho mỗi thiết bị) không ở trạng thái xanh-đầu-vào; chỉ khi nào thủ tục $\texttt{COMPUTE}$ bị chặn lại tại bước A1 vì chờ một thiết bị đầu vào nào đó thì chúng ta mới cho phép nhập dữ liệu từ thiết bị đó vào vùng đệm cuối cùng của kho chung.

Một số máy tính có thêm các ràng buộc về việc sử dụng các thiết bị nhập-xuất, khiến cho không thể truyền dữ liệu từ một số cặp thiết bị nhất định cùng một lúc. (Chẳng hạn, nhiều thiết bị có thể được gắn vào máy tính thông qua một "kênh truyền" — "channel" — duy nhất.) Ràng buộc này cũng ảnh hưởng tới thủ tục đệm của chúng ta; khi phải lựa chọn xem nên khởi phát thiết bị I/O nào tiếp theo, chúng ta sẽ chọn như thế nào? Đây được gọi là bài toán "dự báo" ("forecasting"). Quy tắc dự báo tốt nhất cho trường hợp tổng quát dường như là ưu tiên cho thiết bị nào có vòng vùng đệm

<!-- [Vol. 1 | Book Page 225 | PDF Page 241] -->

![Hình 26. Nhập và xuất trên cùng một vòng vùng đệm.](../../assets/vol1/fig26_input_and_output_same_circle.png)

**Hình 26.** Nhập và xuất trên cùng một vòng vùng đệm.

mang giá trị $n/N$ lớn nhất, với giả định rằng số lượng vùng đệm trong các vòng đã được lựa chọn một cách khôn ngoan.

Chúng ta hãy kết thúc phần thảo luận này bằng việc lưu ý tới một phương pháp hữu ích để thực hiện cả việc nhập lẫn việc xuất trên *cùng* một vòng vùng đệm, dưới những điều kiện nhất định. Hình 26 giới thiệu một loại vùng đệm mới mang màu tím (purple). Trong tình huống này, các vùng đệm màu xanh lá biểu thị *đầu vào* đã đọc đón trước; chương trình thực hiện $\texttt{ASSIGN}$ làm một vùng đệm xanh lá chuyển sang vàng, sau đó khi $\texttt{RELEASE}$ nó chuyển sang đỏ và biểu thị một khối dữ liệu cần *xuất ra*. Hai tiến trình nhập và xuất vẫn chạy đuổi nhau quanh vòng tròn một cách độc lập như trước, chỉ khác là giờ đây chúng ta đổi các vùng đệm đỏ sang tím sau khi việc xuất hoàn tất, và đổi từ tím sang xanh lá khi nhập xong. Cần phải đảm bảo rằng không có con trỏ nào trong ba con trỏ $\texttt{NEXTG}$, $\texttt{NEXTR}$, $\texttt{NEXTP}$ vượt qua nhau. Tại thời điểm thể hiện trong Hình 26, chương trình đang tính toán giữa $\texttt{ASSIGN}$ và $\texttt{RELEASE}$, trong khi truy cập vùng đệm màu vàng; đồng thời, dữ liệu đầu vào đang đi vào vùng đệm được chỉ định bởi $\texttt{NEXTP}$; và dữ liệu đầu ra đang đi ra từ vùng đệm được chỉ định bởi $\texttt{NEXTR}$.

### BÀI TẬP

**1.** $[05]$ Chuỗi lệnh $(3)$ liệu có còn đúng không nếu các lệnh $\texttt{MOVE}$ được đặt trước lệnh $\texttt{JBUS}$ thay vì sau nó? Còn nếu các lệnh $\texttt{MOVE}$ được đặt sau lệnh $\texttt{IN}$ thì sao?

**2.** $[10]$ Hai lệnh "$\texttt{OUT 1000(6); JBUS *(6)}$" có thể được dùng để xuất một khối băng từ theo kiểu không đệm, giống hệt như các lệnh $(1)$ đã làm đối với việc nhập. Hãy đưa ra một phương pháp tương tự như $(2)$ và $(3)$ để đệm thao tác xuất này, bằng cách sử dụng các lệnh $\texttt{MOVE}$ và một vùng đệm phụ tại các ô nhớ $2000\text{--}2099$.

**► 3.** $[22]$ Hãy viết một chương trình con xuất dữ liệu dùng kỹ thuật hoán đổi vùng đệm tương tự như $(4)$. Chương trình con này, gọi là $\texttt{WORDOUT}$, cần lưu từ máy trong $\text{rA}$ làm từ máy tiếp theo của đầu ra, và nếu một vùng đệm đã đầy thì nó phải ghi $100$ từ máy lên thiết bị băng từ $\texttt{V}$. Thanh ghi chỉ số $5$ cần được dùng để tham chiếu tới vị trí hiện tại trong vùng đệm. Hãy chỉ rõ sơ đồ bố trí của các vùng đệm và giải thích những lệnh nào (nếu có) là cần thiết ở đầu và cuối chương trình để đảm bảo rằng khối đầu tiên và khối cuối cùng được ghi ra đúng cách. Khối cuối cùng cần được điền thêm các số không cho đầy nếu cần.

**4.** $[M20]$ Hãy chứng minh rằng nếu một chương trình tham chiếu tới một thiết bị I/O duy nhất, chúng ta có thể cắt giảm một nửa thời gian chạy nhờ đệm I/O trong những hoàn cảnh thuận lợi; nhưng chúng ta không bao giờ có thể giảm thời gian chạy xuống quá hai lần so với thời gian tiêu tốn bởi I/O không đệm.

<!-- [Vol. 1 | Book Page 226 | PDF Page 242] -->

![Hình 27. Xuất dữ liệu với ba vùng đệm (xem bài tập 9).](../../assets/vol1/fig27_output_with_three_buffers.png)

**Hình 27.** Xuất dữ liệu với ba vùng đệm (xem bài tập 9).

**► 5.** $[M21]$ Hãy tổng quát hóa tình huống của bài tập trước cho trường hợp chương trình tham chiếu tới $n$ thiết bị I/O thay vì chỉ một.

**6.** $[12]$ Cần đặt những lệnh nào ở đầu một chương trình để chương trình con $\texttt{WORDIN}$ $(4)$ khởi đầu đúng đắn? (Chẳng hạn, thanh ghi chỉ số $6$ phải được đặt bằng *một giá trị nào đó*.)

**7.** $[22]$ Hãy viết một chương trình con có tên $\texttt{WORDIN}$ về cơ bản giống như $(4)$ ngoại trừ việc nó không sử dụng lính canh.

**8.** $[11]$ Nội dung bài học có mô tả một kịch bản nhập dữ liệu giả định đi từ Hình 23 qua các phần (a), (b), và (c) của Hình 24. Hãy diễn giải cùng kịch bản đó dưới giả định rằng ta đang thực hiện việc xuất dữ liệu ra máy in dòng, thay vì nhập dữ liệu từ thẻ đục lỗ. (Chẳng hạn, những việc gì đang diễn ra tại thời điểm thể hiện trong Hình 23?)

**► 9.** $[21]$ Một chương trình dẫn tới trạng thái các vùng đệm thể hiện trong Hình 27 có thể được đặc trưng bởi danh sách thời gian sau đây:
$$\begin{aligned}
&A, 1000, R, 1000, A, 1000, R, 1000, A, 1000, R, 1000, A, 1000, R, 1000, \\
&A, 7000, R, 5000, A, 7000, R, 5000, A, 7000, R, 5000, A, 7000, R, 5000, \\
&A, 1000, R, 1000, A, 2000, R, 1000.
\end{aligned}$$
Danh sách này có nghĩa là "cấp phát, tính toán trong $1000u$, giải phóng, tính toán trong $1000u$, cấp phát, $\ldots$, tính toán trong $2000u$, giải phóng, tính toán trong $1000u$." Các khoảng thời gian tính toán đã cho không bao gồm những khoảng thời gian mà máy tính có thể phải chờ thiết bị đầu ra bắt kịp (như tại lần "cấp phát" thứ tư trong Hình 27). Thiết bị đầu ra hoạt động ở tốc độ $7500u$ mỗi khối.

<!-- [Vol. 1 | Book Page 227 | PDF Page 243] -->

Bảng dưới đây chỉ rõ các hành động thể hiện trong Hình 27 khi thời gian trôi qua:

| Thời gian | Hành động | Thời gian | Hành động |
| ---: | :--- | ---: | :--- |
| $0$ | $\texttt{ASSIGN(BUF1)}$ | $38500$ | $\texttt{OUT BUF3}$ |
| $1000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF1}$ | $40000$ | $\texttt{ASSIGN(BUF1)}$ |
| $2000$ | $\texttt{ASSIGN(BUF2)}$ | $46000$ | Việc xuất dừng lại. |
| $3000$ | $\texttt{RELEASE}$ | $47000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF1}$ |
| $4000$ | $\texttt{ASSIGN(BUF3)}$ | $52000$ | $\texttt{ASSIGN(BUF2)}$ |
| $5000$ | $\texttt{RELEASE}$ | $54500$ | Việc xuất dừng lại. |
| $6000$ | $\texttt{ASSIGN}$ (chờ) | $59000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF2}$ |
| $8500$ | $\texttt{BUF1}$ được cấp phát, $\texttt{OUT BUF2}$ | $64000$ | $\texttt{ASSIGN(BUF3)}$ |
| $9500$ | $\texttt{RELEASE}$ | $65000$ | $\texttt{RELEASE}$ |
| $10500$ | $\texttt{ASSIGN}$ (chờ) | $66000$ | $\texttt{ASSIGN(BUF1)}$ |
| $16000$ | $\texttt{BUF2}$ được cấp phát, $\texttt{OUT BUF3}$ | $66500$ | $\texttt{OUT BUF3}$ |
| $23000$ | $\texttt{RELEASE}$ | $68000$ | $\texttt{RELEASE}$ |
| $23500$ | $\texttt{OUT BUF1}$ | $69000$ | Tính toán dừng lại. |
| $28000$ | $\texttt{ASSIGN(BUF3)}$ | $74000$ | $\texttt{OUT BUF1}$ |
| $31000$ | $\texttt{OUT BUF2}$ | $81500$ | Việc xuất dừng lại. |
| $35000$ | $\texttt{RELEASE}$ | | |

Do đó tổng thời gian cần thiết là $81500u$; máy tính bị nhàn rỗi trong các khoảng $6000\text{--}8500$, $10500\text{--}16000$, và $69000\text{--}81500$, tức tổng cộng $20500u$; thiết bị đầu ra bị nhàn rỗi trong các khoảng $0\text{--}1000$, $46000\text{--}47000$, và $54500\text{--}59000$, tức $6500u$.

Hãy lập một bảng thời gian - hành động giống như trên cho cùng chương trình đó, với giả định rằng chỉ có *hai* vùng đệm.

**10.** $[21]$ Lặp lại bài tập 9, nhưng với *bốn* vùng đệm.

**11.** $[21]$ Lặp lại bài tập 9, nhưng chỉ với *một* vùng đệm duy nhất.

**12.** $[24]$ Giả sử thuật toán đa vùng đệm trong bài đang được dùng để nhập dữ liệu từ thẻ đục lỗ, và giả sử việc nhập cần kết thúc ngay khi đọc phải một tấm thẻ có dấu "$\texttt{.}$" ở cột $80$. Hãy chỉ ra cách sửa đổi đồng chương trình $\texttt{CONTROL}$ (Thuật toán B và Chương trình B) để ngắt việc nhập dữ liệu theo cách này.

**13.** $[20]$ Cần đưa thêm những lệnh nào vào cuối đồng chương trình $\texttt{COMPUTE}$ trong bài, nếu các thuật toán đệm đang được áp dụng cho việc xuất dữ liệu, để đảm bảo rằng mọi thông tin trong các vùng đệm đều đã được xuất ra hết?

**► 14.** $[20]$ Giả sử chương trình tính toán không luân phiên giữa $\texttt{ASSIGN}$ và $\texttt{RELEASE}$, mà thay vào đó lại đưa ra chuỗi hành động $\ldots\,\texttt{ASSIGN}\ldots\texttt{ASSIGN}\ldots\texttt{RELEASE}\ldots\texttt{RELEASE}$. Điều này có tác động gì tới các thuật toán được mô tả trong bài? Liệu nó có thể hữu ích không?

**► 15.** $[22]$ Hãy viết một chương trình $\text{MIX}$ hoàn chỉnh sao chép $100$ khối từ thiết bị băng từ $0$ sang thiết bị băng từ $1$, chỉ sử dụng ba vùng đệm. Chương trình phải chạy nhanh nhất có thể.

**16.** $[29]$ Hãy phát biểu thuật toán "xanh-vàng-đỏ-tím" được gợi ý bởi Hình 26, theo phong cách của các thuật toán đa vùng đệm đã cho trong bài, sử dụng ba đồng chương trình (một để điều khiển thiết bị đầu vào, một cho thiết bị đầu ra, và một cho việc tính toán).

**17.** $[40]$ Hãy điều chỉnh thuật toán đa vùng đệm cho phù hợp với các vùng đệm gộp chung (pooled buffers); tích hợp các phương pháp giữ cho tiến trình không bị chậm lại do đọc đón trước quá nhiều dữ liệu đầu vào. Hãy cố gắng làm cho thuật toán thanh lịch nhất có thể. So sánh phương pháp của bạn với các phương pháp không gộp chung khi áp dụng vào các bài toán thực tế.

<!-- [Vol. 1 | Book Page 228 | PDF Page 244] -->

**► 18.** $[30]$ Một đề xuất mở rộng cho $\text{MIX}$ cho phép các phép tính toán của nó được ngắt (interrupt), như giải thích dưới đây. Nhiệm vụ của bạn trong bài tập này là sửa đổi các Thuật toán và Chương trình A, R, và B trong bài để chúng sử dụng các phương tiện ngắt này thay cho các lệnh "$\texttt{JRED}$".

Các tính năng mới của $\text{MIX}$ bao gồm thêm $3999$ ô nhớ bổ sung, từ vị trí $-3999$ đến $-0001$. Máy có hai "trạng thái" nội tại: *trạng thái thường* (*normal state*) và *trạng thái điều khiển* (*control state*). Ở trạng thái thường, các vị trí từ $-3999$ đến $-0001$ không phải là các ô nhớ hợp lệ và máy tính $\text{MIX}$ hoạt động như bình thường. Khi một "ngắt" ("interrupt") xảy ra, do các điều kiện được giải thích bên dưới, các ô nhớ từ $-0009$ đến $-0001$ được gán bằng nội dung các thanh ghi của $\text{MIX}$: $\text{rA}$ ở $-0009$; $\text{rI1}$ đến $\text{rI6}$ ở $-0008$ đến $-0003$; $\text{rX}$ ở $-0002$; và $\text{rJ}$, cờ tràn, bộ chỉ báo so sánh, cùng vị trí của lệnh tiếp theo được lưu vào $-0001$ dưới dạng
$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \begin{array}{c} \text{lệnh} \\ \text{kế} \end{array} & \begin{array}{c} \texttt{OV,} \\ \texttt{CI} \end{array} & \text{rJ} \\
\hline
\end{array}\;;$$
máy chuyển sang trạng thái điều khiển, tại một ô nhớ phụ thuộc vào loại ngắt.

Ô nhớ $-0010$ hoạt động như một "đồng hồ": Cứ mỗi $1000u$ thời gian, con số xuất hiện trong ô nhớ này lại giảm đi một, và nếu kết quả bằng không thì một ngắt nhảy tới ô nhớ $-0011$ sẽ xảy ra.

Lệnh $\text{MIX}$ mới "$\texttt{INT}$" ($\text{C} = 5$, $\text{F} = 9$) hoạt động như sau: (a) Ở trạng thái thường, một ngắt xảy ra và chuyển tới ô nhớ $-0012$. (Như vậy người lập trình có thể chủ động ép xảy ra một ngắt để giao tiếp với thủ tục điều khiển; địa chỉ của $\texttt{INT}$ không có tác dụng gì, mặc dù thủ tục điều khiển có thể dùng nó làm thông tin để phân biệt giữa các kiểu ngắt.) (b) Ở trạng thái điều khiển, tất cả các thanh ghi của $\text{MIX}$ được nạp lại từ các ô nhớ $-0009$ đến $-0001$, máy tính chuyển sang trạng thái thường và tiếp tục thực thi. Thời gian thực thi của $\texttt{INT}$ là $2u$ trong mỗi trường hợp.

Một lệnh $\texttt{IN}$, $\texttt{OUT}$, hoặc $\texttt{IOC}$ được đưa ra trong *trạng thái điều khiển* sẽ gây ra một ngắt ngay khi thao tác I/O hoàn tất. Ngắt này nhảy tới ô nhớ $-(0020 + \text{số hiệu thiết bị})$.

Không có ngắt nào xảy ra khi máy đang ở trạng thái điều khiển; bất kỳ điều kiện ngắt nào phát sinh đều được "lưu lại" cho tới sau thao tác $\texttt{INT}$ tiếp theo, và ngắt sẽ xảy ra sau khi một lệnh của chương trình ở trạng thái thường đã được thực hiện.

**► 19.** $[M28]$ Những cân nhắc đặc biệt sẽ nảy sinh khi việc nhập hoặc xuất liên quan tới các khối ngắn trên một thiết bị quay như đĩa từ. Giả sử một chương trình làm việc với $n \ge 2$ khối thông tin liên tiếp theo cách sau: Khối $k$ bắt đầu được nhập vào tại thời điểm $t_k$, với $t_1 = 0$. Nó được cấp phát để xử lý tại thời điểm $u_k \ge t_k + T$ và được giải phóng khỏi vùng đệm tại thời điểm $v_k = u_k + C$. Đĩa quay một vòng cứ sau mỗi $P$ đơn vị thời gian, và đầu đọc của nó đi qua điểm bắt đầu của một khối mới cứ sau mỗi $L$ đơn vị thời gian; vì vậy ta phải có $t_k \equiv (k - 1)L \pmod P$. Do việc xử lý có tính tuần tự, ta cũng phải có $u_k \ge v_{k-1}$ với $1 < k \le n$. Có tất cả $N$ vùng đệm, do đó $t_k \ge v_{k-N}$ với $N < k \le n$.

Hỏi $N$ phải lớn tới mức nào để thời điểm hoàn tất $v_n$ đạt giá trị nhỏ nhất có thể của nó là $T + C + (n - 1)\max(L, C)$? Hãy đưa ra một quy tắc tổng quát để xác định giá trị $N$ nhỏ nhất như vậy. Minh họa quy tắc của bạn khi $L = 1$, $P = 100$, $T = .5$, $n = 100$, và (a) $C = .5$; (b) $C = 1.0$; (c) $C = 1.01$; (d) $C = 1.5$; (e) $C = 2.0$; (f) $C = 2.5$; (g) $C = 10.0$; (h) $C = 50.0$; (i) $C = 200.0$.
