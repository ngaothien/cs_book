<!-- [Vol. 1 | Book Page 124 | PDF Page 140] -->

## 1.3. `MIX`

Ở NHIỀU NƠI xuyên suốt cuốn sách này, chúng ta sẽ có dịp nhắc đến ngôn ngữ máy nội tại của một máy tính. Cỗ máy mà chúng ta sử dụng là một máy tính giả tưởng có tên là "`MIX`." `MIX` rất giống với hầu hết mọi máy tính của thập niên 1960 và 1970, ngoại trừ việc có lẽ nó đẹp đẽ hơn. Ngôn ngữ của `MIX` đã được thiết kế sao cho đủ mạnh để cho phép viết các chương trình ngắn gọn cho hầu hết các thuật toán, nhưng cũng đủ đơn giản để các phép toán của nó có thể được học một cách dễ dàng.

Độc giả được khuyến khích nghiên cứu kỹ mục này, vì ngôn ngữ `MIX` xuất hiện ở rất nhiều phần trong cuốn sách này. Không nên có bất kỳ sự ngần ngại nào về việc học một ngôn ngữ máy; thực vậy, tác giả từng thấy chuyện viết chương trình bằng nửa tá ngôn ngữ máy khác nhau trong cùng một tuần lễ là điều không hề hiếm gặp! Bất kỳ ai có sự quan tâm nhiều hơn mức thoáng qua đối với máy tính có lẽ sớm muộn gì cũng sẽ làm quen với ít nhất một ngôn ngữ máy. `MIX` đã được thiết kế đặc biệt để giữ lại những khía cạnh đơn giản nhất của các máy tính lịch sử, sao cho các đặc trưng của nó dễ dàng được tiếp thu.

🚧 *Tuy nhiên, phải thừa nhận rằng hiện nay `MIX` đã khá lỗi thời. Do đó `MIX` sẽ được thay thế trong các ấn bản tiếp theo của cuốn sách này bằng một cỗ máy mới gọi là `MMIX`, phiên bản 2009. `MMIX` sẽ là một máy tính với tập lệnh rút gọn (RISC — reduced instruction set computer), thực hiện số học trên các từ 64-bit. Nó sẽ còn tuyệt vời hơn cả `MIX`, và nó sẽ tương tự như những cỗ máy đã trở nên thống trị trong suốt thập niên 1990.*

*Công việc chuyển đổi mọi thứ trong cuốn sách này từ `MIX` sang `MMIX` sẽ mất một thời gian dài; các tình nguyện viên đang được kêu gọi để giúp đỡ quá trình chuyển đổi đó. Trong lúc chờ đợi, tác giả hy vọng rằng mọi người sẽ hài lòng sống thêm vài năm nữa với kiến trúc `MIX` cổ điển — thứ vẫn rất đáng để biết, bởi vì nó giúp cung cấp một bối cảnh cho những bước phát triển tiếp theo.*

### 1.3.1. Mô tả về `MIX`

`MIX` là máy tính đa bão hòa (polyunsaturated) đầu tiên trên thế giới. Giống như hầu hết các cỗ máy, nó có một mã số định danh — số 1009. Con số này được tìm ra bằng cách lấy 16 máy tính thực tế rất giống với `MIX` và trên đó `MIX` có thể dễ dàng được mô phỏng, rồi lấy trung bình cộng các mã số của chúng với trọng số bằng nhau:

$$\begin{aligned}
\bigl\lfloor (360 + 650 + 709 &+ 7070 + \text{U3} + \text{SS80} + 1107 + 1604 + \text{G20} + \text{B220} \\
&+ \text{S2000} + 920 + 601 + \text{H800} + \text{PDP-4} + \text{II})/16 \bigr\rfloor = 1009.
\end{aligned} \tag{1}$$

Cùng con số đó cũng có thể thu được theo một cách đơn giản hơn bằng cách lấy chữ số La Mã.

`MIX` có một tính chất kỳ lạ ở chỗ nó vừa là nhị phân vừa là thập phân cùng một lúc. *Các lập trình viên `MIX` thực sự không biết liệu họ đang lập trình trên một cỗ máy có số học cơ số $2$ hay cơ số $10$.* Do đó các thuật toán viết bằng `MIX` có thể được sử dụng trên bất kỳ loại máy nào với rất ít thay đổi, và `MIX` có thể được mô phỏng dễ dàng trên cả hai loại máy. Những lập trình viên đã quen với máy nhị phân có thể hình dung `MIX` là nhị phân; những người quen với hệ thập phân có thể coi `MIX` là thập phân. Các lập trình viên đến từ một hành tinh khác có thể chọn cách coi `MIX` là một máy tính tam phân.

<!-- [Vol. 1 | Book Page 125 | PDF Page 141] -->

**Từ máy (Words).** Đơn vị thông tin cơ bản là một *byte*. Mỗi byte chứa một lượng thông tin *không xác định trước*, nhưng nó phải có khả năng lưu giữ ít nhất $64$ giá trị phân biệt. Nghĩa là, chúng ta biết rằng bất kỳ số nào nằm giữa $0$ và $63$, tính cả hai đầu mút, đều có thể được chứa trong một byte. Hơn nữa, mỗi byte chứa *nhiều nhất* $100$ giá trị phân biệt. Trên một máy tính nhị phân, một byte do đó phải được cấu thành từ sáu bit; trên một máy tính thập phân, chúng ta có hai chữ số trên mỗi byte.\*

Các chương trình được biểu diễn bằng ngôn ngữ của `MIX` cần được viết sao cho không bao giờ giả định quá sáu mươi tư giá trị cho một byte. Nếu chúng ta muốn xử lý số $80$, chúng ta luôn phải dành ra hai byte liền kề để biểu diễn nó, mặc dù một byte là đủ trên máy tính thập phân. *Một thuật toán trong `MIX` phải hoạt động đúng đắn bất kể một byte lớn cỡ nào.* Mặc dù hoàn toàn có thể viết các chương trình phụ thuộc vào kích thước byte, những hành động như vậy là điều tối kỵ đối với tinh thần của cuốn sách này; các chương trình hợp lệ duy nhất là những chương trình cho kết quả đúng với mọi kích thước byte. Thường thì không khó để tuân thủ quy tắc nền tảng này, và nhờ đó chúng ta sẽ thấy rằng việc lập trình một máy tính thập phân rốt cuộc cũng không khác biệt nhiều so với việc lập trình một máy tính nhị phân.

Hai byte liền kề có thể biểu diễn các số từ $0$ đến $4095$.  
Ba byte liền kề có thể biểu diễn các số từ $0$ đến $262{,}143$.  
Bốn byte liền kề có thể biểu diễn các số từ $0$ đến $16{,}777{,}215$.  
Năm byte liền kề có thể biểu diễn các số từ $0$ đến $1{,}073{,}741{,}823$.

*Một từ máy tính (computer word) bao gồm năm byte và một dấu.* Phần dấu chỉ có hai giá trị khả dĩ, $+$ và $-$.

**Các thanh ghi (Registers).** Có chín thanh ghi trong `MIX` (xem Hình 13):
- Thanh ghi A (Accumulator — Thanh ghi tích lũy) bao gồm năm byte và một dấu.
- Thanh ghi X (Extension — Thanh ghi mở rộng), tương tự, bao gồm năm byte và một dấu.
- Các thanh ghi I (Index registers — Các thanh ghi chỉ số) I1, I2, I3, I4, I5, và I6 mỗi thanh ghi lưu giữ hai byte cùng với một dấu.
- Thanh ghi J (Jump address — Địa chỉ nhảy) lưu giữ hai byte; nó hoạt động như thể dấu của nó luôn là $+$.

Chúng ta sẽ sử dụng một chữ cái thường "r", đặt làm tiền tố trước tên, để định danh một thanh ghi `MIX`. Như vậy, "rA" có nghĩa là "thanh ghi A."

Thanh ghi A có nhiều công dụng, đặc biệt là cho số học và để thao tác trên dữ liệu. Thanh ghi X là một phần mở rộng ở "phía bên phải" của rA, và nó được sử dụng kết hợp với rA để lưu giữ mười byte của một tích hoặc số bị chia, hoặc nó có thể được dùng để lưu giữ thông tin bị dịch sang phải ra khỏi rA. Các thanh ghi chỉ số rI1, rI2, rI3, rI4, rI5, và rI6 được sử dụng chủ yếu để đếm và để tham chiếu các địa chỉ bộ nhớ biến thiên. Thanh ghi J luôn lưu giữ địa chỉ của lệnh ngay sau thao tác "nhảy" gần nhất, và nó được sử dụng chủ yếu trong mối liên hệ với các chương trình con (subroutines).

---

\* Kể từ khoảng năm 1975 trở đi, từ "byte" đã mang ý nghĩa là một dãy gồm đúng tám bit nhị phân, có khả năng biểu diễn các số từ $0$ đến $255$. Các byte trong thế giới thực do đó lớn hơn các byte của cỗ máy `MIX` giả thuyết; thực vậy, các byte kiểu cũ của `MIX` chỉ nhỉnh hơn các nybble (nửa byte) một chút. Khi nói về các byte trong mối liên hệ với `MIX`, chúng ta sẽ tự giới hạn trong nghĩa trước đây của từ này, gợi nhớ về những ngày khi byte vẫn chưa được chuẩn hóa.

<!-- [Vol. 1 | Book Page 126 | PDF Page 142] -->

![Hình 13. Máy tính MIX.](../../assets/vol1/fig_01_13_mix_computer.png)

**Hình 13.** Máy tính `MIX`.

Bên cạnh các thanh ghi của nó, `MIX` còn chứa
- một *cờ tràn* (*overflow toggle* — một bit đơn ở trạng thái "bật" hoặc "tắt");
- một *bộ chỉ báo so sánh* (*comparison indicator* — có ba giá trị: `LESS`, `EQUAL`, hoặc `GREATER`);
- *bộ nhớ* ($4000$ từ lưu trữ, mỗi từ gồm năm byte và một dấu);
- và *các thiết bị vào-ra* (thẻ đục lỗ, băng từ, đĩa từ, v.v.).

**Các trường bộ phận của từ máy.** Năm byte và dấu của một từ máy tính được đánh số như sau:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
0 & 1 & 2 & 3 & 4 & 5 \\
\hline
\pm & \text{Byte} & \text{Byte} & \text{Byte} & \text{Byte} & \text{Byte} \\
\hline
\end{array}\,. \tag{2}$$

<!-- [Vol. 1 | Book Page 127 | PDF Page 143] -->

Hầu hết các lệnh đều cho phép lập trình viên chỉ sử dụng một phần của từ máy nếu muốn. Trong những trường hợp như vậy, một "đặc tả trường" (field specification) phi tiêu chuẩn có thể được đưa ra. Các trường hợp lệ là những phần liền kề nhau trong một từ máy tính, và chúng được biểu diễn bởi $(L:R)$, trong đó $L$ là số thứ tự của phần bên trái và $R$ là số thứ tự của phần bên phải của trường. Ví dụ về các đặc tả trường là:
- $(0:0)$, chỉ phần dấu.
- $(0:2)$, dấu và hai byte đầu tiên.
- $(0:5)$, toàn bộ từ máy; đây là đặc tả trường phổ biến nhất.
- $(1:5)$, toàn bộ từ máy ngoại trừ dấu.
- $(4:4)$, chỉ byte thứ tư.
- $(4:5)$, hai byte có trọng số thấp nhất.

Việc sử dụng các đặc tả trường thay đổi đôi chút từ lệnh này sang lệnh khác, và nó sẽ được giải thích chi tiết cho từng lệnh tại nơi áp dụng. Mỗi đặc tả trường $(L:R)$ thực chất được biểu diễn bên trong máy bởi một số duy nhất $8L + R$; lưu ý rằng con số này nằm gọn một cách dễ dàng trong một byte.

**Định dạng lệnh.** Các từ máy tính được dùng làm lệnh có dạng như sau:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
0 & 1 & 2 & 3 & 4 & 5 \\
\hline
\pm & \text{A} & \text{A} & \text{I} & \text{F} & \text{C} \\
\hline
\end{array}\,. \tag{3}$$

Byte ngoài cùng bên phải, $\text{C}$, là *mã thao tác* (operation code) cho biết thao tác nào sẽ được thực hiện. Ví dụ, $\text{C} = 8$ chỉ định thao tác `LDA`, "nạp thanh ghi A."

Byte $\text{F}$ lưu giữ một *bổ nghĩa* (modification) của mã thao tác. Nó thường là một đặc tả trường $(L:R) = 8L + R$; ví dụ, nếu $\text{C} = 8$ và $\text{F} = 11$, thao tác sẽ là "nạp vào thanh ghi A trường $(1:3)$." Đôi khi $\text{F}$ được sử dụng cho các mục đích khác; chẳng hạn trên các lệnh vào-ra, $\text{F}$ là số hiệu của thiết bị vào hoặc ra tương ứng.

Phần bên trái của lệnh, $\pm\text{AA}$, là *địa chỉ* (address). (Lưu ý rằng dấu là một phần của địa chỉ.) Trường $\text{I}$, nằm ngay cạnh địa chỉ, là *đặc tả chỉ số* (index specification), có thể được dùng để sửa đổi địa chỉ hiệu dụng. Nếu $\text{I} = 0$, địa chỉ $\pm\text{AA}$ được sử dụng mà không thay đổi; ngược lại $\text{I}$ phải chứa một số $i$ nằm giữa $1$ và $6$, và nội dung của thanh ghi chỉ số $\text{I}i$ được cộng đại số vào $\pm\text{AA}$ trước khi lệnh được thực hiện; kết quả thu được sẽ được dùng làm địa chỉ. Quá trình đánh chỉ số này diễn ra trên *mọi* lệnh. Chúng ta sẽ sử dụng chữ cái $\text{M}$ để chỉ địa chỉ sau khi bất kỳ việc đánh chỉ số được chỉ định nào đã diễn ra. (Nếu phép cộng thanh ghi chỉ số vào địa chỉ $\pm\text{AA}$ tạo ra một kết quả không nằm gọn trong hai byte, giá trị của $\text{M}$ là không xác định.)

Trong hầu hết các lệnh, $\text{M}$ sẽ tham chiếu đến một ô nhớ (memory cell). Các thuật ngữ "ô nhớ" (memory cell) và "vị trí nhớ" (memory location) được sử dụng gần như thay thế lẫn nhau trong cuốn sách này. Chúng ta giả sử rằng có $4000$ ô nhớ, được đánh số từ $0$ đến $3999$; do đó mọi vị trí nhớ đều có thể được định địa chỉ bằng hai byte. Đối với mọi lệnh mà trong đó $\text{M}$ tham chiếu đến một ô nhớ, chúng ta phải có $0 \le \text{M} \le 3999$, và trong trường hợp này chúng ta sẽ viết `CONTENTS(M)` để ký hiệu giá trị được lưu trữ tại vị trí nhớ $\text{M}$.

<!-- [Vol. 1 | Book Page 128 | PDF Page 144] -->

Trên một số lệnh nhất định, "địa chỉ" $\text{M}$ mang một ý nghĩa khác, và nó thậm chí có thể là số âm. Chẳng hạn, có một lệnh cộng $\text{M}$ vào một thanh ghi chỉ số, và một thao tác như vậy có tính đến dấu của $\text{M}$.

**Ký hiệu.** Để thảo luận các lệnh theo một cách dễ đọc, chúng ta sẽ sử dụng ký hiệu

$$\texttt{OP}\quad \texttt{ADDRESS,I(F)} \tag{4}$$

để biểu thị một lệnh giống như $(3)$. Ở đây `OP` là một tên ký hiệu được đặt cho mã thao tác (phần $\text{C}$) của lệnh; `ADDRESS` là phần $\pm\text{AA}$; `I` và `F` lần lượt biểu diễn các trường $\text{I}$ và $\text{F}$.

Nếu `I` bằng không, phần "`,I`" được lược bỏ. Nếu `F` là đặc tả $\text{F}$ *thông thường* (normal) cho toán tử cụ thể này, phần "`(F)`" không cần phải viết ra. Đặc tả $\text{F}$ thông thường cho hầu hết mọi toán tử là $(0:5)$, biểu diễn một từ máy nguyên vẹn. Nếu một giá trị $\text{F}$ khác là thông thường, điều đó sẽ được đề cập tường minh khi chúng ta thảo luận về toán tử cụ thể đó.

Ví dụ, lệnh nạp một số vào thanh ghi tích lũy được gọi là `LDA` và nó là mã thao tác số $8$. Chúng ta có

$$\begin{array}{l@{\qquad\qquad}c}
\text{Biểu diễn quy ước} & \text{Lệnh số thực tế} \\[4pt]
\begin{array}{ll}
\texttt{LDA} & \texttt{2000,2(0:3)} \\[2pt]
\texttt{LDA} & \texttt{2000,2(1:3)} \\[2pt]
\texttt{LDA} & \texttt{2000(1:3)} \\[2pt]
\texttt{LDA} & \texttt{2000} \\[2pt]
\texttt{LDA} & \texttt{-2000,4}
\end{array}
&
\begin{array}{|c|c|c|c|c|}
\hline
+ & 2000 & 2 & 3 & 8 \\
\hline
+ & 2000 & 2 & 11 & 8 \\
\hline
+ & 2000 & 0 & 11 & 8 \\
\hline
+ & 2000 & 0 & 5 & 8 \\
\hline
- & 2000 & 4 & 5 & 8 \\
\hline
\end{array}
\end{array} \tag{5}$$

Lệnh "`LDA 2000,2(0:3)`" có thể được đọc là "Nạp vào A nội dung của vị trí $2000$ được đánh chỉ số bởi $2$, trường không-ba."

Để biểu diễn nội dung số của một từ `MIX`, chúng ta sẽ luôn sử dụng ký hiệu đóng khung giống như ở trên. Lưu ý rằng trong từ

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 2000 & 2 & 3 & 8 \\
\hline
\end{array}$$

số $+2000$ được hiển thị lấp đầy hai byte liền kề và phần dấu; nội dung thực tế của byte $(1:1)$ và của byte $(2:2)$ sẽ thay đổi từ máy tính `MIX` này sang máy tính `MIX` khác, vì kích thước byte là khả biến. Như một ví dụ nữa về ký hiệu này cho các từ `MIX`, sơ đồ

$$\begin{array}{|c|c|c|}
\hline
- & 10000 & 3000 \\
\hline
\end{array}$$

biểu diễn một từ có hai trường, một trường ba-byte-cộng-dấu chứa $-10000$ và một trường hai-byte chứa $3000$. Khi một từ được chia thành nhiều hơn một trường, nó được gọi là được "đóng gói" (packed).

**Quy tắc cho từng lệnh.** Các nhận xét theo sau $(3)$ ở trên đã định nghĩa các đại lượng $\text{M}$, $\text{F}$, và $\text{C}$ cho mọi từ được dùng làm lệnh. Bây giờ chúng ta sẽ định nghĩa các hành động tương ứng với từng lệnh.

<!-- [Vol. 1 | Book Page 129 | PDF Page 145] -->

**Các toán tử nạp (Loading operators).**

- `LDA` (load A — nạp A). $\text{C} = 8$; $\text{F} = \text{trường}$.  
Trường được chỉ định của `CONTENTS(M)` thay thế nội dung trước đó của thanh ghi A.

Trên tất cả các thao tác có sử dụng một trường bộ phận làm đầu vào, dấu được sử dụng nếu nó là một phần của trường, ngược lại dấu $+$ được ngầm hiểu. Trường được dịch sang phần bên phải của thanh ghi khi nó được nạp vào.

*Ví dụ:* Nếu $\text{F}$ là đặc tả trường thông thường $(0:5)$, mọi thứ trong vị trí $\text{M}$ được sao chép vào rA. Nếu $\text{F}$ là $(1:5)$, giá trị tuyệt đối của `CONTENTS(M)` được nạp cùng với một dấu cộng. Nếu $\text{M}$ chứa một từ *lệnh* và nếu $\text{F}$ là $(0:2)$, trường "$\pm\text{AA}$" được nạp thành

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & 0 & 0 & 0 & \text{A} & \text{A} \\
\hline
\end{array}\,.$$

Giả sử vị trí $2000$ chứa từ

$$\begin{array}{|c|c|c|c|c|}
\hline
- & 80 & 3 & 5 & 4 \\
\hline
\end{array}\,; \tag{6}$$

khi đó chúng ta thu được các kết quả sau đây từ việc nạp các trường bộ phận khác nhau:

$$\begin{array}{l@{\qquad}c}
\text{Lệnh} & \text{Nội dung của rA sau đó} \\[4pt]
\begin{array}{ll}
\texttt{LDA} & \texttt{2000} \\[2pt]
\texttt{LDA} & \texttt{2000(1:5)} \\[2pt]
\texttt{LDA} & \texttt{2000(3:5)} \\[2pt]
\texttt{LDA} & \texttt{2000(0:3)} \\[2pt]
\texttt{LDA} & \texttt{2000(4:4)} \\[2pt]
\texttt{LDA} & \texttt{2000(0:0)} \\[2pt]
\texttt{LDA} & \texttt{2000(1:1)}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{2}{c|}{80} & 3 & 5 & 4 \\
\hline
+ & \multicolumn{2}{c|}{80} & 3 & 5 & 4 \\
\hline
+ & 0 & 0 & 3 & 5 & 4 \\
\hline
- & 0 & 0 & \multicolumn{2}{c|}{80} & 3 \\
\hline
+ & 0 & 0 & 0 & 0 & 5 \\
\hline
- & 0 & 0 & 0 & 0 & 0 \\
\hline
+ & 0 & 0 & 0 & 0 & ? \\
\hline
\end{array}
\end{array}$$

(Ví dụ cuối cùng có hiệu ứng chưa biết một phần, vì kích thước byte là khả biến.)

- `LDX` (load X — nạp X). $\text{C} = 15$; $\text{F} = \text{trường}$.  
Lệnh này giống như `LDA`, ngoại trừ việc rX được nạp thay vì rA.

- `LDi` (load $i$ — nạp $i$). $\text{C} = 8 + i$; $\text{F} = \text{trường}$.  
Lệnh này giống như `LDA`, ngoại trừ việc $\text{rI}i$ được nạp thay vì rA. Một thanh ghi chỉ số chỉ chứa hai byte (chứ không phải năm) và một dấu; các byte $1, 2, 3$ luôn được giả sử là bằng không. Lệnh `LDi` là không xác định nếu nó dẫn đến việc thiết lập các byte $1, 2,$ hoặc $3$ thành bất kỳ giá trị nào khác không.

Trong phần mô tả của tất cả các lệnh, "$i$" đại diện cho một số nguyên, $1 \le i \le 6$. Do đó, `LDi` đại diện cho sáu lệnh khác nhau: `LD1`, `LD2`, $\dots$, `LD6`.

- `LDAN` (load A negative — nạp âm A). $\text{C} = 16$; $\text{F} = \text{trường}$.
- `LDXN` (load X negative — nạp âm X). $\text{C} = 23$; $\text{F} = \text{trường}$.
- `LDiN` (load $i$ negative — nạp âm $i$). $\text{C} = 16 + i$; $\text{F} = \text{trường}$.  
Tám lệnh này lần lượt giống như `LDA`, `LDX`, `LDi`, ngoại trừ việc dấu *ngược lại* được nạp vào.

<!-- [Vol. 1 | Book Page 130 | PDF Page 146] -->

**Các toán tử lưu trữ (Storing operators).**

- `STA` (store A — lưu A). $\text{C} = 24$; $\text{F} = \text{trường}$.  
Một phần nội dung của rA thay thế trường của `CONTENTS(M)` được chỉ định bởi $\text{F}$. Các phần khác của `CONTENTS(M)` không thay đổi.

Trên một thao tác *lưu trữ* (store), trường $\text{F}$ có ý nghĩa ngược lại so với thao tác *nạp* (load): Số lượng byte trong trường được lấy từ phía bên phải của thanh ghi và được dịch sang *trái* nếu cần thiết để chèn vào đúng trường của `CONTENTS(M)`. Dấu không bị thay đổi trừ khi nó là một phần của trường. Nội dung của thanh ghi không bị ảnh hưởng.

*Ví dụ:* Giả sử rằng vị trí $2000$ chứa

$$\begin{array}{|c|c|c|c|c|c|}
\hline
- & 1 & 2 & 3 & 4 & 5 \\
\hline
\end{array}$$

và thanh ghi A chứa

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 6 & 7 & 8 & 9 & 0 \\
\hline
\end{array}\,.$$

Khi đó:

$$\begin{array}{l@{\qquad}c}
\text{Lệnh} & \text{Nội dung của vị trí } 2000 \text{ sau đó} \\[4pt]
\begin{array}{ll}
\texttt{STA} & \texttt{2000} \\[2pt]
\texttt{STA} & \texttt{2000(1:5)} \\[2pt]
\texttt{STA} & \texttt{2000(5:5)} \\[2pt]
\texttt{STA} & \texttt{2000(2:2)} \\[2pt]
\texttt{STA} & \texttt{2000(2:3)} \\[2pt]
\texttt{STA} & \texttt{2000(0:1)}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 6 & 7 & 8 & 9 & 0 \\
\hline
- & 6 & 7 & 8 & 9 & 0 \\
\hline
- & 1 & 2 & 3 & 4 & 0 \\
\hline
- & 1 & 0 & 3 & 4 & 5 \\
\hline
- & 1 & 9 & 0 & 4 & 5 \\
\hline
+ & 0 & 2 & 3 & 4 & 5 \\
\hline
\end{array}
\end{array}$$

- `STX` (store X — lưu X). $\text{C} = 31$; $\text{F} = \text{trường}$.  
Giống như `STA`, ngoại trừ việc rX được lưu trữ thay vì rA.

- `STi` (store $i$ — lưu $i$). $\text{C} = 24 + i$; $\text{F} = \text{trường}$.  
Giống như `STA`, ngoại trừ việc $\text{rI}i$ được lưu trữ thay vì rA. Các byte $1, 2, 3$ của một thanh ghi chỉ số bằng không; do đó nếu rI1 chứa

$$\begin{array}{|c|c|c|}
\hline
\pm & m & n \\
\hline
\end{array}\,,$$

thì nó hoạt động như thể nó là

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & 0 & 0 & 0 & m & n \\
\hline
\end{array}\,.$$

- `STJ` (store J — lưu J). $\text{C} = 32$; $\text{F} = \text{trường}$.  
Giống như `STi`, ngoại trừ việc rJ được lưu trữ và dấu của nó luôn là $+$.

*Với `STJ`, đặc tả trường thông thường cho $\text{F}$ là $(0:2)$, chứ không phải $(0:5)$.* Điều này là tự nhiên, vì `STJ` hầu như luôn được thực hiện vào trường địa chỉ của một lệnh.

- `STZ` (store zero — lưu số không). $\text{C} = 33$; $\text{F} = \text{trường}$.  
Giống như `STA`, ngoại trừ việc số không dương ($+0$) được lưu trữ. Nói cách khác, trường được chỉ định của `CONTENTS(M)` được xóa về không.

<!-- [Vol. 1 | Book Page 131 | PDF Page 147] -->

**Các toán tử số học (Arithmetic operators).** Trên các thao tác cộng, trừ, nhân, và chia, một đặc tả trường được cho phép. Một đặc tả trường "$(0:6)$" có thể được dùng để chỉ định một thao tác "dấu phẩy động" (xem Mục 4.2), nhưng rất ít chương trình chúng ta viết cho `MIX` sẽ sử dụng tính năng này, vì chúng ta sẽ chủ yếu quan tâm đến các thuật toán trên số nguyên.

Đặc tả trường tiêu chuẩn, như thường lệ, là $(0:5)$. Các trường khác được xử lý giống như trong `LDA`. Chúng ta sẽ sử dụng chữ cái $\text{V}$ để chỉ trường được chỉ định của `CONTENTS(M)`; như vậy, $\text{V}$ là giá trị lẽ ra đã được nạp vào thanh ghi A nếu mã thao tác là `LDA`.

- `ADD` (cộng). $\text{C} = 1$; $\text{F} = \text{trường}$.  
$\text{V}$ được cộng vào rA. Nếu độ lớn của kết quả quá lớn đối với thanh ghi A, cờ tràn (overflow toggle) sẽ được bật lên, và phần dư của phép cộng xuất hiện trong rA giống như thể một chữ số "$1$" đã được nhớ sang một thanh ghi khác nằm bên trái của A. (Ngược lại, trạng thái của cờ tràn không thay đổi.) Nếu kết quả bằng không, dấu của rA không thay đổi.

*Ví dụ:* Dãy các lệnh dưới đây tính tổng của năm byte của thanh ghi A.

```text
STA  2000
LDA  2000(5:5)
ADD  2000(4:4)
ADD  2000(3:3)
ADD  2000(2:2)
ADD  2000(1:1)
```

Thao tác này đôi khi được gọi là "phép cộng ngang" (sideways addition).

Hiện tượng tràn số (overflow) sẽ xảy ra ở một số máy tính `MIX` trong khi lại không xảy ra ở những máy khác, do định nghĩa khả biến của kích thước byte. Chúng ta đã không nói rằng tràn số chắc chắn sẽ xảy ra nếu giá trị lớn hơn $1073741823$; tràn số xảy ra khi độ lớn của kết quả lớn hơn nội dung của năm byte, tùy thuộc vào kích thước byte. Người ta vẫn có thể viết các chương trình hoạt động đúng đắn và cho cùng những câu trả lời cuối cùng, bất kể kích thước byte là bao nhiêu.

- `SUB` (subtract — trừ). $\text{C} = 2$; $\text{F} = \text{trường}$.  
$\text{V}$ được trừ khỏi rA. (Tương đương với `ADD` nhưng với $-\text{V}$ thay cho $\text{V}$.)

- `MUL` (multiply — nhân). $\text{C} = 3$; $\text{F} = \text{trường}$.  
Tích 10-byte, $\text{V}$ nhân với rA, thay thế các thanh ghi A và X. Dấu của rA và rX đều được đặt thành dấu đại số của tích (cụ thể là $+$ nếu dấu của $\text{V}$ và rA giống nhau, $-$ nếu chúng khác nhau).

- `DIV` (divide — chia). $\text{C} = 4$; $\text{F} = \text{trường}$.  
Giá trị của rA và rX, được coi như một số 10-byte mang dấu của rA, được chia cho giá trị $\text{V}$. Nếu $\text{V} = 0$ hoặc nếu thương có độ lớn nhiều hơn năm byte (điều này tương đương với điều kiện $|\text{rA}| \ge |\text{V}|$), các thanh ghi A và X sẽ được lấp đầy bằng thông tin không xác định và cờ tràn được bật lên. Ngược lại, thương $\pm\lfloor|\text{rA}/\text{V}|\rfloor$ được đặt vào rA và số dư $\pm(|\text{rA}| \bmod |\text{V}|)$ được đặt vào rX. Dấu của rA sau đó là dấu đại số của thương

<!-- [Vol. 1 | Book Page 132 | PDF Page 148] -->

(cụ thể là $+$ nếu dấu của $\text{V}$ và rA giống nhau, $-$ nếu chúng khác nhau). Dấu của rX sau đó là dấu trước đó của rA.

*Ví dụ về các lệnh số học:* Trong hầu hết các trường hợp, số học chỉ được thực hiện với các từ `MIX` là những số năm-byte đơn lẻ, không được đóng gói với nhiều trường. Tuy nhiên, vẫn có thể thao tác số học trên các từ `MIX` được đóng gói, nếu có sự thận trọng nhất định. Các ví dụ sau đây cần được nghiên cứu kỹ lưỡng. (Như trước đây, $?$ biểu thị một giá trị chưa biết.)

$$\begin{array}{l@{\qquad}c@{\qquad}l}
& \begin{array}{|c|c|c|c|}
\hline
+ & 1234 & 1 & 150 \\
\hline
+ & 100 & 5 & 50 \\
\hline
+ & 1334 & 6 & 200 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó}
\end{array}
\\[-12pt]
\texttt{ADD\ \ 1000} & & \\[12pt]
& \begin{array}{|c|c|c|c|}
\hline
- & 1234 & 0 & 0 & 9 \\
\hline
- & 2000 & \multicolumn{2}{c|}{150} & 0 \\
\hline
+ & 766 & \multicolumn{2}{c|}{149} & ? \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó}
\end{array}
\\[-12pt]
\texttt{SUB\ \ 1000} & & \\[12pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
+ & 1 & 1 & 1 & 1 & 1 \\
\hline
+ & 1 & 1 & 1 & 1 & 1 \\
\hline
+ & 0 & 1 & 2 & 3 & 4 \\
\hline
+ & 5 & 4 & 3 & 2 & 1 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó} \\[2pt]
\text{rX sau đó}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000} & & \\[24pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{5}{r|}{112} \\
\hline
? & 2 & ? & ? & ? & ? \\
\hline
- & \multicolumn{5}{r|}{0} \\
\hline
- & \multicolumn{5}{r|}{224} \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó} \\[2pt]
\text{rX sau đó}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000(1:1)} & & \\[24pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & 50 & 0 & \multicolumn{2}{c|}{112} & 4 \\
\hline
- & 2 & 0 & 0 & 0 & 0 \\
\hline
+ & \multicolumn{2}{c|}{100} & 0 & \multicolumn{2}{c|}{224} \\
\hline
+ & 8 & 0 & 0 & 0 & 0 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó} \\[2pt]
\text{rX sau đó}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000} & & \\[24pt]
& \begin{array}{|c|c|}
\hline
+ & \qquad\qquad 0 \\
\hline
? & \qquad\quad\ \, 17 \\
\hline
+ & \qquad\qquad 3 \\
\hline
+ & \qquad\qquad 5 \\
\hline
+ & \qquad\qquad 2 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{rX trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó} \\[2pt]
\text{rX sau đó}
\end{array}
\\[-24pt]
\texttt{DIV\ \ 1000} & &
\end{array}$$

<!-- [Vol. 1 | Book Page 133 | PDF Page 149] -->

$$\begin{array}{l@{\qquad}c@{\qquad}l}
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{4}{c}{} & 0 \\
\hline
+ & \multicolumn{2}{c|}{1235} & 0 & 3 & 1 \\
\hline
- & 0 & 0 & 0 & 2 & 0 \\
\hline
+ & 0 & \multicolumn{2}{c|}{617} & ? & ? \\
\hline
- & 0 & 0 & 0 & ? & 1 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA trước đó} \\[2pt]
\text{rX trước đó} \\[2pt]
\text{Ô nhớ } 1000 \\[2pt]
\text{rA sau đó} \\[2pt]
\text{rX sau đó}
\end{array}
\\[-24pt]
\texttt{DIV\ \ 1000} & &
\end{array}$$

(Những ví dụ này đã được chuẩn bị với triết lý rằng thà đưa ra một mô tả đầy đủ, gây bối rối còn hơn là một mô tả đơn giản nhưng thiếu sót.)

**Các toán tử truyền địa chỉ (Address transfer operators).** Trong các thao tác sau đây, "địa chỉ" $\text{M}$ (có thể đã được đánh chỉ số) được sử dụng như một số có dấu, chứ không phải như địa chỉ của một ô trong bộ nhớ.

- `ENTA` (enter A — nhập vào A). $\text{C} = 48$; $\text{F} = 2$.  
Đại lượng $\text{M}$ được nạp vào rA. Hành động này tương đương với "`LDA`" từ một từ bộ nhớ chứa giá trị có dấu của $\text{M}$. Nếu $\text{M} = 0$, dấu của lệnh sẽ được nạp.

*Ví dụ:* "`ENTA 0`" đặt rA thành các số không, với dấu $+$. "`ENTA 0,1`" đặt rA thành nội dung hiện tại của thanh ghi chỉ số 1, ngoại trừ việc $-0$ được đổi thành $+0$. "`ENTA -0,1`" tương tự, ngoại trừ việc $+0$ được đổi thành $-0$.

- `ENTX` (enter X — nhập vào X). $\text{C} = 55$; $\text{F} = 2$.
- `ENTi` (enter $i$ — nhập vào $i$). $\text{C} = 48 + i$; $\text{F} = 2$.  
Tương tự như `ENTA`, nạp vào thanh ghi tương ứng.

- `ENNA` (enter negative A — nhập âm vào A). $\text{C} = 48$; $\text{F} = 3$.
- `ENNX` (enter negative X — nhập âm vào X). $\text{C} = 55$; $\text{F} = 3$.
- `ENNi` (enter negative $i$ — nhập âm vào $i$). $\text{C} = 48 + i$; $\text{F} = 3$.  
Giống như `ENTA`, `ENTX`, và `ENTi`, ngoại trừ việc dấu ngược lại được nạp vào.

*Ví dụ:* "`ENN3 0,3`" thay thế rI3 bằng số đối của nó, mặc dù $-0$ vẫn giữ nguyên là $-0$.

- `INCA` (increase A — tăng A). $\text{C} = 48$; $\text{F} = 0$.  
Đại lượng $\text{M}$ được cộng vào rA; hành động này tương đương với "`ADD`" từ một từ bộ nhớ chứa giá trị của $\text{M}$. Hiện tượng tràn số có thể xảy ra và nó được xử lý giống hệt như trong `ADD`.

*Ví dụ:* "`INCA 1`" làm tăng giá trị của rA thêm một.

- `INCX` (increase X — tăng X). $\text{C} = 55$; $\text{F} = 0$.  
Đại lượng $\text{M}$ được cộng vào rX. Nếu xảy ra tràn số, hành động này tương đương với `ADD`, ngoại trừ việc rX được sử dụng thay vì rA. Thanh ghi A không bao giờ bị ảnh hưởng bởi lệnh này.

- `INCi` (increase $i$ — tăng $i$). $\text{C} = 48 + i$; $\text{F} = 0$.  
Cộng $\text{M}$ vào $\text{rI}i$. Tràn số không được phép xảy ra; nếu $\text{M} + \text{rI}i$ không nằm gọn trong hai byte, kết quả của lệnh này là không xác định.

<!-- [Vol. 1 | Book Page 134 | PDF Page 150] -->

- `DECA` (decrease A — giảm A). $\text{C} = 48$; $\text{F} = 1$.
- `DECX` (decrease X — giảm X). $\text{C} = 55$; $\text{F} = 1$.
- `DECi` (decrease $i$ — giảm $i$). $\text{C} = 48 + i$; $\text{F} = 1$.  
Tám lệnh này lần lượt giống như `INCA`, `INCX`, và `INCi`, ngoại trừ việc $\text{M}$ được trừ đi khỏi thanh ghi thay vì được cộng vào.

Lưu ý rằng mã thao tác $\text{C}$ là giống nhau cho `ENTA`, `ENNA`, `INCA`, và `DECA`; trường $\text{F}$ được dùng để phân biệt các thao tác khác nhau với nhau.

**Các toán tử so sánh (Comparison operators).** Tất cả các toán tử so sánh của `MIX` đều so sánh giá trị chứa trong một thanh ghi với một giá trị chứa trong bộ nhớ. Bộ chỉ báo so sánh sau đó được đặt thành `LESS`, `EQUAL`, hoặc `GREATER` tùy theo giá trị của thanh ghi là nhỏ hơn, bằng, hay lớn hơn giá trị của ô nhớ. Giá trị không âm ($-0$) *bằng với* giá trị không dương ($+0$).

- `CMPA` (compare A — so sánh A). $\text{C} = 56$; $\text{F} = \text{trường}$.  
Trường được chỉ định của A được so sánh với *cùng* trường đó của `CONTENTS(M)`. Nếu $\text{F}$ không bao gồm vị trí dấu, cả hai trường đều được coi là không âm; ngược lại dấu được tính đến trong phép so sánh. (Kết quả so sánh bằng nhau luôn xảy ra khi $\text{F}$ là $(0:0)$, vì trừ không bằng cộng không.)

- `CMPX` (compare X — so sánh X). $\text{C} = 63$; $\text{F} = \text{trường}$.  
Lệnh này tương tự như `CMPA`.

- `CMPi` (compare $i$ — so sánh $i$). $\text{C} = 56 + i$; $\text{F} = \text{trường}$.  
Tương tự như `CMPA`. Các byte $1, 2,$ và $3$ của thanh ghi chỉ số được coi là bằng không trong phép so sánh. (Do đó nếu $\text{F} = (1:2)$, kết quả không thể là `GREATER`.)

**Các toán tử nhảy (Jump operators).** Các lệnh thông thường được thực thi theo thứ tự tuần tự; nói cách khác, lệnh được thực hiện sau lệnh ở vị trí $\text{P}$ thường là lệnh được tìm thấy ở vị trí $\text{P} + 1$. Nhưng một số lệnh "nhảy" cho phép trình tự này bị ngắt quãng. Khi một bước nhảy điển hình diễn ra, thanh ghi J được đặt thành địa chỉ của lệnh kế tiếp (tức là địa chỉ của lệnh lẽ ra sẽ là lệnh kế tiếp nếu chúng ta không nhảy). Một lệnh "lưu J" (`STJ`) sau đó có thể được lập trình viên sử dụng, nếu muốn, để đặt trường địa chỉ của một lệnh khác mà sau này sẽ được dùng để quay trở lại vị trí ban đầu trong chương trình. Thanh ghi J bị thay đổi bất cứ khi nào một bước nhảy thực sự xảy ra trong chương trình, ngoại trừ khi toán tử nhảy là `JSJ`, và nó không bao giờ bị thay đổi bởi các lệnh không nhảy.

- `JMP` (jump — nhảy). $\text{C} = 39$; $\text{F} = 0$.  
Nhảy không điều kiện: Lệnh kế tiếp được lấy từ vị trí $\text{M}$.

- `JSJ` (jump, save J — nhảy, giữ nguyên J). $\text{C} = 39$; $\text{F} = 1$.  
Giống như `JMP` ngoại trừ việc nội dung của rJ không thay đổi.

- `JOV` (jump on overflow — nhảy khi tràn). $\text{C} = 39$; $\text{F} = 2$.  
Nếu cờ tràn đang bật, nó sẽ bị tắt đi và một thao tác `JMP` xảy ra; ngược lại không có gì xảy ra.

- `JNOV` (jump on no overflow — nhảy khi không tràn). $\text{C} = 39$; $\text{F} = 3$.  
Nếu cờ tràn đang tắt, một thao tác `JMP` xảy ra; ngược lại nó sẽ bị tắt đi.

<!-- [Vol. 1 | Book Page 135 | PDF Page 151] -->

- `JL`, `JE`, `JG`, `JGE`, `JNE`, `JLE` (jump on less, equal, greater, greater-or-equal, unequal, less-or-equal — nhảy khi nhỏ hơn, bằng, lớn hơn, lớn hơn hoặc bằng, khác, nhỏ hơn hoặc bằng). $\text{C} = 39$; $\text{F} = 4, 5, 6, 7, 8, 9$, tương ứng.  
Nhảy nếu bộ chỉ báo so sánh đang được đặt ở điều kiện được chỉ định. Ví dụ, `JNE` sẽ nhảy nếu bộ chỉ báo so sánh là `LESS` hoặc `GREATER`. Bộ chỉ báo so sánh không bị thay đổi bởi các lệnh này.

- `JAN`, `JAZ`, `JAP`, `JANN`, `JANZ`, `JANP` (jump A negative, zero, positive, nonnegative, nonzero, nonpositive — nhảy khi A âm, bằng không, dương, không âm, khác không, không dương). $\text{C} = 40$; $\text{F} = 0, 1, 2, 3, 4, 5$, tương ứng.  
Nếu nội dung của rA thỏa mãn điều kiện được nêu, một thao tác `JMP` xảy ra, ngược lại không có gì xảy ra. "Dương" (Positive) có nghĩa là *lớn hơn* không (chứ không phải bằng không); "không dương" (nonpositive) có nghĩa là ngược lại, cụ thể là bằng không hoặc âm.

- `JXN`, `JXZ`, `JXP`, `JXNN`, `JXNZ`, `JXNP` (jump X negative, zero, positive, nonnegative, nonzero, nonpositive — nhảy khi X âm, bằng không, dương, không âm, khác không, không dương). $\text{C} = 47$; $\text{F} = 0, 1, 2, 3, 4, 5$, tương ứng.
- `JiN`, `JiZ`, `JiP`, `JiNN`, `JiNZ`, `JiNP` (jump $i$ negative, zero, positive, nonnegative, nonzero, nonpositive — nhảy khi $i$ âm, bằng không, dương, không âm, khác không, không dương). $\text{C} = 40 + i$; $\text{F} = 0, 1, 2, 3, 4, 5$, tương ứng. Các lệnh này tương tự như các thao tác tương ứng cho rA.

**Các toán tử hỗn hợp (Miscellaneous operators).**

- `SLA`, `SRA`, `SLAX`, `SRAX`, `SLC`, `SRC` (shift left A, shift right A, shift left AX, shift right AX, shift left AX circularly, shift right AX circularly — dịch trái A, dịch phải A, dịch trái AX, dịch phải AX, dịch vòng trái AX, dịch vòng phải AX). $\text{C} = 6$; $\text{F} = 0, 1, 2, 3, 4, 5$, tương ứng.  
Đây là các lệnh "dịch" (shift), trong đó $\text{M}$ chỉ định một số lượng byte `MIX` cần được dịch sang trái hoặc sang phải; $\text{M}$ phải không âm. `SLA` và `SRA` không làm ảnh hưởng đến rX; các phép dịch khác tác động lên cả hai thanh ghi A và X như thể chúng là một thanh ghi 10-byte duy nhất. Với `SLA`, `SRA`, `SLAX`, và `SRAX`, các số không được dịch vào thanh ghi ở một phía, và các byte biến mất ở phía bên kia. Các lệnh `SLC` và `SRC` yêu cầu một phép dịch "vòng" (circulating), trong đó các byte rời khỏi một đầu sẽ đi vào ở đầu bên kia. Cả rA và rX đều tham gia vào một phép dịch vòng. Dấu của các thanh ghi A và X không bị ảnh hưởng theo bất kỳ cách nào bởi bất kỳ lệnh dịch nào.

*Ví dụ:*

$$\begin{array}{l@{\qquad}c@{\qquad}c}
& \text{Thanh ghi A} & \text{Thanh ghi X} \\[4pt]
\begin{array}{l}
\text{Nội dung ban đầu} \\[2pt]
\texttt{SRAX 1} \\[2pt]
\texttt{SLA\ \ 2} \\[2pt]
\texttt{SRC\ \ 4} \\[2pt]
\texttt{SRA\ \ 2} \\[2pt]
\texttt{SLC\ \ 501}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 1 & 2 & 3 & 4 & 5 \\
\hline
+ & 0 & 1 & 2 & 3 & 4 \\
\hline
+ & 2 & 3 & 4 & 0 & 0 \\
\hline
+ & 6 & 7 & 8 & 9 & 2 \\
\hline
+ & 0 & 0 & 6 & 7 & 8 \\
\hline
+ & 0 & 6 & 7 & 8 & 3 \\
\hline
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & 6 & 7 & 8 & 9 & 10 \\
\hline
- & 5 & 6 & 7 & 8 & 9 \\
\hline
- & 5 & 6 & 7 & 8 & 9 \\
\hline
- & 3 & 4 & 0 & 0 & 5 \\
\hline
- & 3 & 4 & 0 & 0 & 5 \\
\hline
- & 4 & 0 & 0 & 5 & 0 \\
\hline
\end{array}
\end{array}$$

- `MOVE` (di chuyển). $\text{C} = 7$; $\text{F} = \text{số lượng}$.  
Số lượng từ được chỉ định bởi $\text{F}$ được di chuyển, bắt đầu từ vị trí $\text{M}$ đến vị trí được chỉ định bởi nội dung của thanh ghi chỉ số 1. Việc truyền diễn ra từng từ một, và rI1 được tăng thêm một lượng bằng giá trị của $\text{F}$ vào cuối thao tác. Nếu $\text{F} = 0$, không có gì xảy ra.

Cần phải cẩn thận khi các nhóm vị trí có liên quan chồng lấp lên nhau; ví dụ, giả sử rằng $\text{F} = 3$ và $\text{M} = 1000$. Khi đó nếu $\text{rI1} = 999$, chúng ta truyền

<!-- [Vol. 1 | Book Page 136 | PDF Page 152] -->

`CONTENTS(1000)` sang `CONTENTS(999)`, `CONTENTS(1001)` sang `CONTENTS(1000)`, và `CONTENTS(1002)` sang `CONTENTS(1001)`; không có điều gì bất thường xảy ra ở đây. Nhưng nếu thay vào đó rI1 là $1001$, chúng ta sẽ di chuyển `CONTENTS(1000)` sang `CONTENTS(1001)`, sau đó `CONTENTS(1001)` sang `CONTENTS(1002)`, rồi `CONTENTS(1002)` sang `CONTENTS(1003)`, vì vậy chúng ta sẽ di chuyển *cùng* một từ `CONTENTS(1000)` vào cả ba vị trí.

- `NOP` (no operation — không thao tác). $\text{C} = 0$.  
Không có thao tác nào diễn ra, và lệnh này được bỏ qua. $\text{F}$ và $\text{M}$ bị phớt lờ.

- `HLT` (halt — dừng máy). $\text{C} = 5$; $\text{F} = 2$.  
Cỗ máy dừng lại. Khi người vận hành máy tính khởi động lại nó, hiệu ứng ròng tương đương với `NOP`.

**Các toán tử vào-ra (Input-output operators).** `MIX` có một số lượng kha khá thiết bị vào-ra (tất cả đều là tùy chọn với chi phí phụ thêm). Mỗi thiết bị được gán một số hiệu như sau:

| Số hiệu thiết bị | Thiết bị ngoại vi | Kích thước khối |
| :---: | :--- | :---: |
| $t$ | Thiết bị băng từ số $t$ ($0 \le t \le 7$) | $100$ từ |
| $d$ | Thiết bị đĩa từ hoặc trống từ số $d$ ($8 \le d \le 15$) | $100$ từ |
| $16$ | Máy đọc thẻ (Card reader) | $16$ từ |
| $17$ | Máy đục lỗ thẻ (Card punch) | $16$ từ |
| $18$ | Máy in dòng (Line printer) | $24$ từ |
| $19$ | Thiết bị đầu cuối máy chữ (Typewriter terminal) | $14$ từ |
| $20$ | Băng giấy (Paper tape) | $14$ từ |

Không phải mọi hệ thống lắp đặt `MIX` đều sẽ có sẵn tất cả các thiết bị này; thỉnh thoảng chúng ta sẽ đưa ra những giả định thích hợp về sự hiện diện của một số thiết bị nhất định. Một số thiết bị có thể không được sử dụng cho cả việc nhập (input) lẫn xuất (output). Số lượng từ được đề cập trong bảng trên là kích thước khối cố định gắn liền với mỗi thiết bị.

Việc vào hoặc ra với các thiết bị băng từ, đĩa từ, hoặc trống từ sẽ đọc hoặc ghi các từ đầy đủ (năm byte và một dấu). Tuy nhiên, việc vào hoặc ra với các thiết bị từ $16$ đến $20$ luôn được thực hiện bằng một *mã ký tự* (character code) trong đó mỗi byte biểu diễn một ký tự chữ-số (alphameric character). Như vậy, năm ký tự trên mỗi từ `MIX` được truyền đi. Mã ký tự được cho ở phần đầu của Bảng 1, xuất hiện ở cuối mục này và trên các trang lót bìa của cuốn sách. Mã $00$ tương ứng với "`␣`", ký hiệu một *khoảng trắng* (blank space). Các mã $01$–$29$ dành cho các chữ cái từ `A` đến `Z` cùng với một vài chữ cái Hy Lạp được thêm vào; các mã $30$–$39$ biểu diễn các chữ số $0, 1, \dots, 9$; và các mã tiếp theo $40, 41, \dots$ biểu diễn các dấu câu và các ký tự đặc biệt khác. (Bộ ký tự của `MIX` gợi nhớ về những ngày trước khi máy tính có thể xử lý các chữ cái viết thường.) Chúng ta không thể sử dụng mã ký tự để đọc vào hoặc ghi ra tất cả các giá trị khả dĩ mà một byte có thể mang, vì một số tổ hợp nhất định là không xác định. Hơn nữa, một số thiết bị vào-ra có thể không xử lý được tất cả các ký hiệu trong bộ ký tự; ví dụ, các ký hiệu $\Sigma$ và $\Pi$ xuất hiện xen giữa các chữ cái có lẽ sẽ không được máy đọc thẻ chấp nhận. Khi việc nhập dữ liệu bằng mã ký tự đang được thực hiện, dấu của tất cả các từ được đặt thành $+$; khi xuất dữ liệu, các dấu bị phớt lờ. Nếu một máy chữ được sử dụng để nhập dữ liệu, thao tác "hồi xe" (carriage return) được gõ ở cuối mỗi dòng sẽ làm cho phần còn lại của dòng đó được lấp đầy bằng các khoảng trắng.

<!-- [Vol. 1 | Book Page 137 | PDF Page 153] -->

Các thiết bị đĩa từ và trống từ là các thiết bị bộ nhớ ngoài mà mỗi thiết bị chứa các khối 100-từ. Trên mọi lệnh `IN`, `OUT`, hoặc `IOC` như được định nghĩa dưới đây, khối 100-từ cụ thể được tham chiếu bởi lệnh sẽ được chỉ định bởi nội dung hiện tại của rX, giá trị này không được vượt quá dung lượng của đĩa từ hoặc trống từ có liên quan.

- `IN` (input — nhập). $\text{C} = 36$; $\text{F} = \text{thiết bị}$.  
Lệnh này khởi phát việc truyền thông tin từ thiết bị đầu vào được chỉ định vào các vị trí liên tiếp bắt đầu từ $\text{M}$. Số lượng vị trí được truyền là kích thước khối của thiết bị này (xem bảng trên). Cỗ máy sẽ đợi tại điểm này nếu một thao tác trước đó cho cùng thiết bị vẫn chưa hoàn tất. Việc truyền thông tin bắt đầu bằng lệnh này sẽ chưa hoàn tất cho đến một thời điểm chưa biết trong tương lai, tùy thuộc vào tốc độ của thiết bị đầu vào, vì vậy một chương trình không được tham chiếu đến thông tin trong bộ nhớ cho đến thời điểm đó. Việc cố gắng đọc bất kỳ khối nào từ băng từ nằm sau khối mới nhất được ghi trên băng từ đó là không hợp lệ.

- `OUT` (output — xuất). $\text{C} = 37$; $\text{F} = \text{thiết bị}$.  
Lệnh này bắt đầu việc truyền thông tin từ các vị trí bộ nhớ bắt đầu tại $\text{M}$ ra thiết bị đầu ra được chỉ định. Cỗ máy sẽ đợi cho đến khi thiết bị sẵn sàng, nếu ban đầu nó chưa sẵn sàng. Việc truyền sẽ chưa hoàn tất cho đến một thời điểm chưa biết trong tương lai, tùy thuộc vào tốc độ của thiết bị đầu ra, vì vậy một chương trình không được làm thay đổi thông tin trong bộ nhớ cho đến thời điểm đó.

- `IOC` (input-output control — điều khiển vào-ra). $\text{C} = 35$; $\text{F} = \text{thiết bị}$.  
Cỗ máy sẽ đợi, nếu cần thiết, cho đến khi thiết bị được chỉ định không còn bận. Sau đó một thao tác điều khiển được thực hiện, tùy thuộc vào thiết bị cụ thể đang được sử dụng. Các ví dụ sau đây được sử dụng ở nhiều phần khác nhau của cuốn sách này:

*Băng từ:* Nếu $\text{M} = 0$, băng từ được tua lại về đầu (rewound). Nếu $\text{M} < 0$, băng từ được tua lùi $-\text{M}$ khối, hoặc về đầu băng từ, tùy theo điều nào đến trước. Nếu $\text{M} > 0$, băng từ được tua tiến; việc tua tiến qua bất kỳ khối nào nằm sau khối được ghi cuối cùng trên băng từ đó là không hợp lệ.

Ví dụ, dãy lệnh "`OUT 1000(3); IOC -1(3); IN 2000(3)`" ghi một trăm từ ra băng từ 3, sau đó đọc lại chúng vào máy. Trừ khi độ tin cậy của băng từ bị nghi ngờ, hai lệnh cuối cùng của dãy đó chỉ là một cách chậm chạp để di chuyển các từ $1000$–$1099$ sang các vị trí $2000$–$2099$. Dãy lệnh "`OUT 1000(3); IOC +1(3)`" là không hợp lệ.

*Đĩa từ hoặc trống từ:* $\text{M}$ phải bằng không. Hiệu ứng là định vị thiết bị theo rX sao cho thao tác `IN` hoặc `OUT` kế tiếp trên thiết bị này sẽ mất ít thời gian hơn nếu nó sử dụng cùng thiết lập rX đó.

*Máy in dòng:* $\text{M}$ phải bằng không. "`IOC 0(18)`" nhảy máy in sang đầu trang tiếp theo.

*Băng giấy:* $\text{M}$ phải bằng không. "`IOC 0(20)`" tua lại băng giấy.

- `JRED` (jump ready — nhảy khi sẵn sàng). $\text{C} = 38$; $\text{F} = \text{thiết bị}$.  
Một bước nhảy xảy ra nếu thiết bị được chỉ định đã sẵn sàng, nghĩa là đã hoàn thành thao tác trước đó được khởi phát bởi `IN`, `OUT`, hoặc `IOC`.

- `JBUS` (jump busy — nhảy khi bận). $\text{C} = 34$; $\text{F} = \text{thiết bị}$.  
Tương tự như `JRED`, nhưng bước nhảy xảy ra khi thiết bị được chỉ định *chưa* sẵn sàng.

<!-- [Vol. 1 | Book Page 138 | PDF Page 154] -->

*Ví dụ:* Tại vị trí $1000$, lệnh "`JBUS 1000(16)`" sẽ được thực thi lặp đi lặp lại cho đến khi thiết bị $16$ sẵn sàng.

Các thao tác đơn giản ở trên hoàn thiện tập lệnh vào-ra của `MIX`. Không có bộ chỉ báo "kiểm tra băng từ" (tape check), v.v., để bao quát các tình huống ngoại lệ trên các thiết bị ngoại vi. Bất kỳ tình trạng nào như vậy (chẳng hạn kẹt giấy, thiết bị tắt nguồn, hết băng từ, v.v.) đều làm cho thiết bị giữ nguyên trạng thái bận, một tiếng chuông reo lên, và người vận hành máy tính lành nghề sẽ sửa chữa mọi thứ bằng tay sử dụng các quy trình bảo trì thông thường. Một số thiết bị ngoại vi phức tạp hơn, đắt tiền hơn và mang tính đại diện cho các thiết bị đương đại nhiều hơn so với các băng từ, trống từ và đĩa từ có kích thước khối cố định được mô tả ở đây, sẽ được thảo luận trong các Mục 5.4.6 và 5.4.9.

**Các toán tử chuyển đổi (Conversion Operators).**

- `NUM` (convert to numeric — chuyển đổi sang số). $\text{C} = 5$; $\text{F} = 0$.  
Thao tác này được sử dụng để đổi mã ký tự thành mã số. $\text{M}$ bị phớt lờ. Các thanh ghi A và X được giả sử là đang chứa một số 10-byte ở dạng mã ký tự; lệnh `NUM` đặt độ lớn của rA bằng với giá trị số của con số này (được coi như một số thập phân). Giá trị của rX và dấu của rA không thay đổi. Các byte $00, 10, 20, 30, 40, \dots$ chuyển đổi thành chữ số không; các byte $01, 11, 21, \dots$ chuyển đổi thành chữ số một; v.v. Hiện tượng tràn số có thể xảy ra, và trong trường hợp này phần dư modulo $b^5$ được giữ lại, trong đó $b$ là kích thước byte.

- `CHAR` (convert to characters — chuyển đổi sang ký tự). $\text{C} = 5$; $\text{F} = 1$.  
Thao tác này được sử dụng để đổi mã số thành mã ký tự thích hợp cho việc xuất ra thẻ đục lỗ hoặc băng từ hoặc máy in dòng. Giá trị trong rA được chuyển đổi thành một số thập phân 10-byte được đặt vào thanh ghi A và X ở dạng mã ký tự. Dấu của rA và rX không thay đổi. $\text{M}$ bị phớt lờ.

*Ví dụ:*

$$\begin{array}{l@{\qquad}c@{\qquad}c}
& \text{Thanh ghi A} & \text{Thanh ghi X} \\[4pt]
\begin{array}{l}
\text{Nội dung ban đầu} \\[2pt]
\texttt{NUM\ \ 0} \\[2pt]
\texttt{INCA 1} \\[2pt]
\texttt{CHAR 0}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & 00 & 00 & 31 & 32 & 39 \\
\hline
- & \multicolumn{5}{r|}{12977700} \\
\hline
- & \multicolumn{5}{r|}{12977699} \\
\hline
- & 30 & 30 & 31 & 32 & 39 \\
\hline
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 37 & 36 & 39 & 39 \\
\hline
\end{array}
\end{array}$$

**Định thời (Timing).** Để cung cấp thông tin định lượng về hiệu năng của các chương trình `MIX`, mỗi thao tác của `MIX` được gán một *thời gian thực thi* (execution time) điển hình của các máy tính thế hệ 1970.

`ADD`, `SUB`, tất cả các thao tác `LOAD` (nạp), tất cả các thao tác `STORE` (lưu trữ, bao gồm cả `STZ`), tất cả các lệnh dịch (shift), và tất cả các thao tác so sánh mất *hai đơn vị* thời gian. `MOVE` đòi hỏi một đơn vị cộng thêm hai đơn vị cho mỗi từ được di chuyển. `MUL`, `NUM`, `CHAR` mỗi lệnh đòi hỏi $10$ đơn vị và `DIV` đòi hỏi $12$ đơn vị. Thời gian thực thi cho các thao tác dấu phẩy động là không xác định trước. Tất cả các thao tác còn lại mất một đơn vị thời gian, cộng với thời gian máy tính có thể ở trạng thái chờ (idle) trên các lệnh `IN`, `OUT`, `IOC`, hoặc `HLT`.

Lưu ý nói riêng rằng `ENTA` mất một đơn vị thời gian, trong khi `LDA` mất hai đơn vị. Các quy tắc định thời rất dễ nhớ nhờ thực tế là, ngoại trừ

<!-- [Vol. 1 | Book Page 139 | PDF Page 155] -->

các phép dịch, các phép chuyển đổi, `MUL`, và `DIV`, số lượng đơn vị thời gian đúng bằng số lần tham chiếu đến bộ nhớ (bao gồm cả lần tham chiếu đến bản thân lệnh đó).

Đơn vị thời gian cơ bản của `MIX` là một thước đo tương đối mà chúng ta sẽ ký hiệu đơn giản là $u$. Nó có thể được coi như, chẳng hạn, $10$ micro-giây (đối với một máy tính tương đối rẻ tiền) hoặc như $10$ nano-giây (đối với một cỗ máy tương đối đắt tiền).

*Ví dụ:* Dãy lệnh `LDA 1000; INCA 1; STA 1000` mất đúng $5u$.

> *And now I see with eye serene*  
> *The very pulse of the machine.*  
> (*Và giờ đây tôi ngắm nhìn bằng ánh mắt thanh bình*  
> *Chính nhịp đập của cỗ máy.*)  
> — WILLIAM WORDSWORTH, *She Was a Phantom of Delight* (1804)

**Tóm tắt.** Bây giờ chúng ta đã thảo luận tất cả các tính năng của `MIX`, ngoại trừ "nút `GO`" của nó, được thảo luận trong bài tập 26. Mặc dù `MIX` có gần $150$ thao tác khác nhau, chúng khớp vào một vài khuôn mẫu đơn giản nên có thể dễ dàng được ghi nhớ. Bảng 1 tóm tắt các thao tác cho từng thiết lập $\text{C}$. Tên của mỗi toán tử được theo sau trong ngoặc đơn bởi trường $\text{F}$ mặc định của nó.

Các bài tập sau đây đưa ra một phần ôn tập nhanh về nội dung trong mục này. Chúng hầu hết đều khá đơn giản, và độc giả nên cố gắng làm gần như tất cả chúng.

<!-- [Vol. 1 | Book Page 140 | PDF Page 156] -->
<!-- [Vol. 1 | Book Page 141 | PDF Page 157] -->

#### Bảng 1

**Mã ký tự:**

```text
00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24
 ␣  A  B  C  D  E  F  G  H  I  Δ  J  K  L  M  N  O  P  Q  R  Σ  Π  S  T  U

25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55
 V  W  X  Y  Z  0  1  2  3  4  5  6  7  8  9  .  ,  (  )  +  -  *  /  =  $  <  >  @  ;  :  '
```

| $\text{C}$ | $t$ | Mô tả | `OP(F)` |
| :---: | :---: | :--- | :--- |
| **00** | *1* | Không thao tác | `NOP(0)` |
| **01** | *2* | $\text{rA} \leftarrow \text{rA} + \text{V}$ | `ADD(0:5)`, `FADD(6)` |
| **02** | *2* | $\text{rA} \leftarrow \text{rA} - \text{V}$ | `SUB(0:5)`, `FSUB(6)` |
| **03** | *10* | $\text{rAX} \leftarrow \text{rA} \times \text{V}$ | `MUL(0:5)`, `FMUL(6)` |
| **04** | *12* | $\text{rA} \leftarrow \text{rAX}/\text{V}$, $\text{rX} \leftarrow \text{số dư}$ | `DIV(0:5)`, `FDIV(6)` |
| **05** | *10* | Đặc biệt | `NUM(0)`, `CHAR(1)`, `HLT(2)` |
| **06** | *2* | Dịch $\text{M}$ byte | `SLA(0)`, `SRA(1)`, `SLAX(2)`, `SRAX(3)`, `SLC(4)`, `SRC(5)` |
| **07** | *$1 + 2\text{F}$* | Di chuyển $\text{F}$ từ máy từ $\text{M}$ sang $\text{rI1}$ | `MOVE(1)` |
| **08** | *2* | $\text{rA} \leftarrow \text{V}$ | `LDA(0:5)` |
| **09** | *2* | $\text{rI1} \leftarrow \text{V}$ | `LD1(0:5)` |
| **10** | *2* | $\text{rI2} \leftarrow \text{V}$ | `LD2(0:5)` |
| **11** | *2* | $\text{rI3} \leftarrow \text{V}$ | `LD3(0:5)` |
| **12** | *2* | $\text{rI4} \leftarrow \text{V}$ | `LD4(0:5)` |
| **13** | *2* | $\text{rI5} \leftarrow \text{V}$ | `LD5(0:5)` |
| **14** | *2* | $\text{rI6} \leftarrow \text{V}$ | `LD6(0:5)` |
| **15** | *2* | $\text{rX} \leftarrow \text{V}$ | `LDX(0:5)` |
| **16** | *2* | $\text{rA} \leftarrow -\text{V}$ | `LDAN(0:5)` |
| **17** | *2* | $\text{rI1} \leftarrow -\text{V}$ | `LD1N(0:5)` |
| **18** | *2* | $\text{rI2} \leftarrow -\text{V}$ | `LD2N(0:5)` |
| **19** | *2* | $\text{rI3} \leftarrow -\text{V}$ | `LD3N(0:5)` |
| **20** | *2* | $\text{rI4} \leftarrow -\text{V}$ | `LD4N(0:5)` |
| **21** | *2* | $\text{rI5} \leftarrow -\text{V}$ | `LD5N(0:5)` |
| **22** | *2* | $\text{rI6} \leftarrow -\text{V}$ | `LD6N(0:5)` |
| **23** | *2* | $\text{rX} \leftarrow -\text{V}$ | `LDXN(0:5)` |
| **24** | *2* | $\text{M(F)} \leftarrow \text{rA}$ | `STA(0:5)` |
| **25** | *2* | $\text{M(F)} \leftarrow \text{rI1}$ | `ST1(0:5)` |
| **26** | *2* | $\text{M(F)} \leftarrow \text{rI2}$ | `ST2(0:5)` |
| **27** | *2* | $\text{M(F)} \leftarrow \text{rI3}$ | `ST3(0:5)` |
| **28** | *2* | $\text{M(F)} \leftarrow \text{rI4}$ | `ST4(0:5)` |
| **29** | *2* | $\text{M(F)} \leftarrow \text{rI5}$ | `ST5(0:5)` |
| **30** | *2* | $\text{M(F)} \leftarrow \text{rI6}$ | `ST6(0:5)` |
| **31** | *2* | $\text{M(F)} \leftarrow \text{rX}$ | `STX(0:5)` |
| **32** | *2* | $\text{M(F)} \leftarrow \text{rJ}$ | `STJ(0:2)` |
| **33** | *2* | $\text{M(F)} \leftarrow 0$ | `STZ(0:5)` |
| **34** | *1* | Thiết bị $\text{F}$ đang bận? | `JBUS(0)` |
| **35** | *$1 + T$* | Điều khiển, thiết bị $\text{F}$ | `IOC(0)` |
| **36** | *$1 + T$* | Nhập, thiết bị $\text{F}$ | `IN(0)` |
| **37** | *$1 + T$* | Xuất, thiết bị $\text{F}$ | `OUT(0)` |
| **38** | *1* | Thiết bị $\text{F}$ đã sẵn sàng? | `JRED(0)` |
| **39** | *1* | Các lệnh nhảy | `JMP(0)`, `JSJ(1)`, `JOV(2)`, `JNOV(3)`, cùng với `[*]` dưới đây |
| **40** | *1* | $\text{rA}:0$, nhảy | `JA[+]` |
| **41** | *1* | $\text{rI1}:0$, nhảy | `J1[+]` |
| **42** | *1* | $\text{rI2}:0$, nhảy | `J2[+]` |
| **43** | *1* | $\text{rI3}:0$, nhảy | `J3[+]` |
| **44** | *1* | $\text{rI4}:0$, nhảy | `J4[+]` |
| **45** | *1* | $\text{rI5}:0$, nhảy | `J5[+]` |
| **46** | *1* | $\text{rI6}:0$, nhảy | `J6[+]` |
| **47** | *1* | $\text{rX}:0$, nhảy | `JX[+]` |
| **48** | *1* | $\text{rA} \leftarrow [\text{rA}]? \pm \text{M}$ | `INCA(0)`, `DECA(1)`, `ENTA(2)`, `ENNA(3)` |
| **49** | *1* | $\text{rI1} \leftarrow [\text{rI1}]? \pm \text{M}$ | `INC1(0)`, `DEC1(1)`, `ENT1(2)`, `ENN1(3)` |
| **50** | *1* | $\text{rI2} \leftarrow [\text{rI2}]? \pm \text{M}$ | `INC2(0)`, `DEC2(1)`, `ENT2(2)`, `ENN2(3)` |
| **51** | *1* | $\text{rI3} \leftarrow [\text{rI3}]? \pm \text{M}$ | `INC3(0)`, `DEC3(1)`, `ENT3(2)`, `ENN3(3)` |
| **52** | *1* | $\text{rI4} \leftarrow [\text{rI4}]? \pm \text{M}$ | `INC4(0)`, `DEC4(1)`, `ENT4(2)`, `ENN4(3)` |
| **53** | *1* | $\text{rI5} \leftarrow [\text{rI5}]? \pm \text{M}$ | `INC5(0)`, `DEC5(1)`, `ENT5(2)`, `ENN5(3)` |
| **54** | *1* | $\text{rI6} \leftarrow [\text{rI6}]? \pm \text{M}$ | `INC6(0)`, `DEC6(1)`, `ENT6(2)`, `ENN6(3)` |
| **55** | *1* | $\text{rX} \leftarrow [\text{rX}]? \pm \text{M}$ | `INCX(0)`, `DECX(1)`, `ENTX(2)`, `ENNX(3)` |
| **56** | *2* | $\text{CI} \leftarrow \text{rA(F)} : \text{V}$ | `CMPA(0:5)`, `FCMP(6)` |
| **57** | *2* | $\text{CI} \leftarrow \text{rI1(F)} : \text{V}$ | `CMP1(0:5)` |
| **58** | *2* | $\text{CI} \leftarrow \text{rI2(F)} : \text{V}$ | `CMP2(0:5)` |
| **59** | *2* | $\text{CI} \leftarrow \text{rI3(F)} : \text{V}$ | `CMP3(0:5)` |
| **60** | *2* | $\text{CI} \leftarrow \text{rI4(F)} : \text{V}$ | `CMP4(0:5)` |
| **61** | *2* | $\text{CI} \leftarrow \text{rI5(F)} : \text{V}$ | `CMP5(0:5)` |
| **62** | *2* | $\text{CI} \leftarrow \text{rI6(F)} : \text{V}$ | `CMP6(0:5)` |
| **63** | *2* | $\text{CI} \leftarrow \text{rX(F)} : \text{V}$ | `CMPX(0:5)` |

**Dạng tổng quát:**
- $\text{C} =$ mã thao tác, trường $(5:5)$ của lệnh
- $\text{F} =$ biến thể thao tác, trường $(4:4)$ của lệnh
- $\text{M} =$ địa chỉ của lệnh sau khi đánh chỉ số
- $\text{V} = \text{M(F)} =$ nội dung của trường $\text{F}$ tại vị trí $\text{M}$
- `OP` $=$ tên ký hiệu cho thao tác
- `(F)` $=$ thiết lập $\text{F}$ thông thường
- $t =$ thời gian thực thi; $T =$ thời gian khóa liên động (interlock time)

**Các chữ viết tắt của thanh ghi & hậu tố:**
- $\text{rA} =$ thanh ghi A
- $\text{rX} =$ thanh ghi X
- $\text{rAX} =$ các thanh ghi A và X gộp làm một
- $\text{rI}i =$ thanh ghi chỉ số $i$, $1 \le i \le 6$
- $\text{rJ} =$ thanh ghi J
- $\text{CI} =$ bộ chỉ báo so sánh (comparison indicator)
- `[*]`: `JL(4)` $<$, `JE(5)` $=$, `JG(6)` $>$, `JGE(7)` $\ge$, `JNE(8)` $\ne$, `JLE(9)` $\le$
- `[+]`: `N(0)` $<$, `Z(1)` $=$, `P(2)` $>$, `NN(3)` $\ge$, `NZ(4)` $\ne$, `NP(5)` $\le$

---

### BÀI TẬP

**1.** $[00]$ Nếu `MIX` là một máy tính tam phân (cơ số $3$), thì sẽ có bao nhiêu "trit" trên mỗi byte?

**2.** $[02]$ Nếu một giá trị cần được biểu diễn bên trong `MIX` có thể lớn tới $99999999$, thì cần sử dụng bao nhiêu byte liền kề để chứa đại lượng này?

**3.** $[02]$ Hãy cho biết các đặc tả trường bộ phận, $(L:R)$, cho (a) trường địa chỉ, (b) trường chỉ số, (c) trường đặc tả trường, và (d) trường mã thao tác của một lệnh `MIX`.

**4.** $[00]$ Ví dụ cuối cùng trong $(5)$ là "`LDA -2000,4`". Làm thế nào lệnh này lại có thể hợp lệ, xét trên thực tế là các địa chỉ bộ nhớ không được phép âm?

**5.** $[10]$ Ký hiệu tượng trưng nào, tương tự như $(4)$, tương ứng với $(6)$ nếu $(6)$ được coi là một lệnh `MIX`?

**► 6.** $[10]$ Giả sử rằng vị trí $3000$ chứa

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 5 & 1 & 200 & 15 \\
\hline
\end{array}\,.$$

Kết quả của các lệnh sau đây là gì? (Hãy nêu rõ nếu bất kỳ lệnh nào trong số chúng là không xác định hoặc chỉ xác định một phần.) (a) `LDAN 3000`; (b) `LD2N 3000(3:4)`; (c) `LDX 3000(1:3)`; (d) `LD6 3000`; (e) `LDXN 3000(0:0)`.

**7.** $[M15]$ Hãy đưa ra một định nghĩa chính xác về kết quả của lệnh `DIV` cho tất cả các trường hợp mà hiện tượng tràn số không xảy ra, sử dụng các phép toán đại số $X \bmod Y$ và $\lfloor X/Y \rfloor$.

**8.** $[15]$ Ví dụ cuối cùng của lệnh `DIV` xuất hiện ở trang 133 có "rX trước đó" bằng

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 1235 & 0 & 3 & 1 \\
\hline
\end{array}\,.$$

Nếu thay vào đó giá trị này là

$$\begin{array}{|c|c|c|c|c|}
\hline
- & 1234 & 0 & 3 & 1 \\
\hline
\end{array}$$

nhưng các phần khác của ví dụ đó không thay đổi, thì các thanh ghi A và X sẽ chứa gì sau lệnh `DIV`?

<!-- [Vol. 1 | Book Page 142 | PDF Page 158] -->

**► 9.** $[15]$ Hãy liệt kê tất cả các toán tử `MIX` có thể làm ảnh hưởng đến trạng thái của cờ tràn. (Không bao gồm các toán tử dấu phẩy động.)

**10.** $[15]$ Hãy liệt kê tất cả các toán tử `MIX` có thể làm ảnh hưởng đến trạng thái của bộ chỉ báo so sánh.

**► 11.** $[15]$ Hãy liệt kê tất cả các toán tử `MIX` có thể làm ảnh hưởng đến giá trị của rI1.

**12.** $[10]$ Hãy tìm một lệnh đơn lẻ có tác dụng nhân nội dung hiện tại của rI3 với hai và để lại kết quả trong rI3.

**► 13.** $[10]$ Giả sử vị trí $1000$ chứa lệnh "`JOV 1001`". Lệnh này tắt cờ tràn nếu nó đang bật (và lệnh kế tiếp được thực thi sẽ nằm ở vị trí $1001$, trong mọi trường hợp). Nếu lệnh này được đổi thành "`JNOV 1001`", thì có bất kỳ sự khác biệt nào không? Điều gì sẽ xảy ra nếu nó được đổi thành "`JOV 1000`" hoặc "`JNOV 1000`"?

**14.** $[20]$ Đối với mỗi thao tác `MIX`, hãy xem xét liệu có cách nào để thiết lập các phần $\pm\text{AA}$, $\text{I}$, và $\text{F}$ sao cho kết quả của lệnh tương đương chính xác với `NOP` hay không (ngoại trừ việc thời gian thực thi có thể dài hơn). Giả sử rằng không biết gì về nội dung của bất kỳ thanh ghi hay bất kỳ vị trí bộ nhớ nào. Bất cứ khi nào có thể tạo ra một `NOP`, hãy nêu cách thực hiện điều đó. *Ví dụ:* `INCA` là một lệnh không thao tác (no-op) nếu phần địa chỉ và phần chỉ số bằng không. `JMP` không bao giờ có thể là một lệnh không thao tác, vì nó làm ảnh hưởng đến rJ.

**15.** $[10]$ Có bao nhiêu *ký tự chữ-số* (alphameric characters) trong một khối máy chữ hoặc băng giấy? trong một khối máy đọc thẻ hoặc máy đục lỗ thẻ? trong một khối máy in dòng?

**16.** $[20]$ Hãy viết một chương trình đặt tất cả các ô nhớ $0000$–$0099$ về không và là (a) một chương trình ngắn nhất có thể; (b) một chương trình nhanh nhất có thể. [*Gợi ý:* Hãy cân nhắc sử dụng lệnh `MOVE`.]

**17.** $[26]$ Bài này giống như bài tập trước, ngoại trừ việc các vị trí từ $0000$ đến $N$, tính cả hai đầu mút, cần được đặt về không, trong đó $N$ là nội dung hiện tại của rI2. Các chương trình (a) và (b) của bạn phải hoạt động với mọi giá trị $0 \le N \le 2999$; chúng phải bắt đầu tại vị trí $3000$.

**► 18.** $[22]$ Sau khi chương trình "số một" dưới đây đã được thực thi, những thay đổi nào đối với các thanh ghi, cờ trạng thái, và bộ nhớ đã diễn ra? (Ví dụ, giá trị cuối cùng của rI1 là gì? của rX? của cờ tràn và bộ chỉ báo so sánh?)

```text
STZ  1
ENNX 1
STX  1(0:1)
SLAX 1
ENNA 1
INCX 1
ENT1 1
SRC  1
ADD  1
DEC1 -1
STZ  1
CMPA 1
MOVE -1,1(1)
NUM  1
CHAR 1
HLT  1  ■
```

**► 19.** $[14]$ Thời gian thực thi của chương trình trong bài tập trước là bao nhiêu, nếu không tính lệnh `HLT`?

<!-- [Vol. 1 | Book Page 143 | PDF Page 159] -->

**20.** $[20]$ Hãy viết một chương trình đặt *tất cả* $4000$ ô nhớ bằng với một lệnh "`HLT`", và sau đó dừng lại.

**► 21.** $[24]$ (a) Thanh ghi J có bao giờ có thể bằng không hay không? (b) Hãy viết một chương trình mà, khi cho trước một số $N$ trong rI4, đặt thanh ghi J bằng $N$, giả sử rằng $0 < N \le 3000$. Chương trình của bạn phải bắt đầu tại vị trí $3000$. Khi chương trình của bạn đã hoàn thành việc thực thi, nội dung của tất cả các ô nhớ phải không thay đổi.

**► 22.** $[28]$ Vị trí $2000$ chứa một số nguyên, $X$. Hãy viết hai chương trình tính $X^{13}$ và dừng lại với kết quả nằm trong thanh ghi A. Một chương trình cần sử dụng số lượng vị trí bộ nhớ `MIX` tối thiểu; chương trình kia cần đòi hỏi thời gian thực thi tối thiểu có thể. Giả sử rằng $X^{13}$ nằm gọn trong một từ đơn.

**23.** $[27]$ Vị trí $0200$ chứa một từ

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & a & b & c & d & e \\
\hline
\end{array}\,;$$

hãy viết hai chương trình tính từ "phản xạ" (reflected)

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & e & d & c & b & a \\
\hline
\end{array}$$

và dừng lại với kết quả nằm trong thanh ghi A. Một chương trình cần thực hiện điều này mà không sử dụng khả năng của `MIX` để nạp và lưu trữ các trường bộ phận của từ máy. Cả hai chương trình đều phải tốn số lượng vị trí bộ nhớ tối thiểu có thể dưới các điều kiện đã nêu (bao gồm tất cả các vị trí được dùng cho chương trình và cho việc lưu trữ tạm thời các kết quả trung gian).

**24.** $[21]$ Giả sử rằng các thanh ghi A và X lần lượt chứa

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 0 & a & b & c & d \\
\hline
\end{array}
\qquad\text{và}\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & e & f & g & h & i \\
\hline
\end{array}\,,$$

hãy viết hai chương trình làm thay đổi nội dung của các thanh ghi này lần lượt thành

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & a & b & c & d & e \\
\hline
\end{array}
\qquad\text{và}\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 0 & f & g & h & i \\
\hline
\end{array}\,,$$

sử dụng (a) không gian bộ nhớ tối thiểu và (b) thời gian thực thi tối thiểu.

**► 25.** $[30]$ Giả sử rằng nhà sản xuất của `MIX` mong muốn tung ra một máy tính mạnh mẽ hơn ("Mixmaster"?), và ông ta muốn thuyết phục càng nhiều người hiện đang sở hữu một máy tính `MIX` càng tốt đầu tư vào cỗ máy đắt tiền hơn này. Ông ta muốn thiết kế phần cứng mới này trở thành một *phần mở rộng* của `MIX`, theo nghĩa là tất cả các chương trình được viết đúng đắn cho `MIX` sẽ hoạt động trên các cỗ máy mới mà không cần thay đổi. Hãy đề xuất những tính năng đáng mong đợi có thể được tích hợp vào phần mở rộng này. (Ví dụ, bạn có thể tận dụng tốt hơn trường $\text{I}$ của một lệnh hay không?)

**► 26.** $[32]$ Bài toán này yêu cầu viết một thường trình nạp thẻ (card-loading routine). Mọi máy tính đều có những bài toán "khởi động mồi" (bootstrapping) đặc thù của riêng nó để đưa thông tin ban đầu vào trong máy và để bắt đầu một công việc một cách đúng đắn. Trong trường hợp của `MIX`, nội dung của một thẻ chỉ có thể được đọc ở dạng mã ký tự, và các thẻ chứa bản thân chương trình nạp cũng phải đáp ứng hạn chế này. Không phải tất cả các giá trị byte khả dĩ đều có thể được đọc từ một thẻ, và mỗi từ được đọc vào từ thẻ đều là số dương.

`MIX` có một tính năng chưa được giải thích trong phần văn bản chính: Có một "nút `GO`," được sử dụng để khởi động máy tính từ đầu khi bộ nhớ của nó chứa thông tin tùy ý. Khi nút này được người vận hành máy tính nhấn xuống, các hành động sau đây diễn ra:

1) Một thẻ đơn lẻ được đọc vào các vị trí $0000$–$0015$; điều này về cơ bản tương đương với lệnh "`IN 0(16)`".

<!-- [Vol. 1 | Book Page 144 | PDF Page 160] -->

2) Khi thẻ đã được đọc hoàn toàn và máy đọc thẻ không còn bận nữa, một thao tác `JMP` tới vị trí $0000$ sẽ xảy ra. Thanh ghi J cũng được đặt về không.
3) Bây giờ cỗ máy bắt đầu thực thi chương trình mà nó vừa đọc từ thẻ.

*Lưu ý:* Các máy tính `MIX` không có máy đọc thẻ thì có nút `GO` của chúng được gắn với một thiết bị đầu vào khác. Nhưng trong bài toán này chúng ta sẽ giả sử có sự hiện diện của một máy đọc thẻ, thiết bị $16$.

Thường trình nạp cần viết phải thỏa mãn các điều kiện sau đây:
- i) Xếp thẻ đầu vào (input deck) phải bắt đầu bằng thường trình nạp, theo sau bởi các thẻ thông tin chứa các con số cần được nạp, theo sau bởi một "thẻ chuyển giao" (transfer card) dùng để đóng thường trình nạp và nhảy tới điểm bắt đầu của chương trình. Thường trình nạp phải nằm gọn trên hai thẻ.
- ii) Các thẻ thông tin có định dạng như sau:
  - Các cột 1–5, bị thường trình nạp phớt lờ.
  - Cột 6, số lượng từ liên tiếp cần được nạp trên thẻ này (một số nằm giữa $1$ và $7$, tính cả hai đầu mút).
  - Các cột 7–10, vị trí của từ 1, luôn lớn hơn $100$ (để nó không ghi đè lên thường trình nạp).
  - Các cột 11–20, từ 1.
  - Các cột 21–30, từ 2 (nếu cột 6 $\ge 2$).
  - $\dots$
  - Các cột 71–80, từ 7 (nếu cột 6 $= 7$).

Nội dung của các từ $1, 2, \dots,$ được đục lỗ dạng số như những số thập phân. Nếu một từ cần mang giá trị âm, một dấu trừ ("lỗ đục 11" — "11-punch") sẽ được *đục đè* (overpunched) lên trên chữ số có trọng số thấp nhất, ví dụ như ở cột 20. Giả sử rằng điều này làm cho đầu vào mã ký tự trở thành $10, 11, 12, \dots, 19$ thay vì $30, 31, 32, \dots, 39$. Ví dụ, một thẻ có

```text
ABCDE31000012345678900000000010000000100̄
```

được đục lỗ ở các cột 1–40 sẽ làm cho dữ liệu sau đây được nạp vào:

```text
1000: +0123456789;    1001: +0000000001;    1002: -0000000100.
```

- iii) Thẻ chuyển giao có định dạng `TRANS0nnnn` ở các cột 1–10, trong đó `nnnn` là nơi việc thực thi cần bắt đầu.
- iv) Thường trình nạp phải hoạt động cho mọi kích thước byte mà không cần bất kỳ thay đổi nào đối với các thẻ mang thường trình nạp. Không một thẻ nào được chứa bất kỳ ký tự nào tương ứng với các byte $20, 21, 48, 49, 50, \dots$ (cụ thể là các ký tự $\Sigma, \Pi, =, \$, <, \dots$), vì những ký tự này không thể được đọc bởi tất cả các máy đọc thẻ. Nói riêng, các lệnh `ENT`, `INC`, và `CMP` không thể được sử dụng; chúng không nhất thiết có thể được đục lỗ trên một thẻ.
