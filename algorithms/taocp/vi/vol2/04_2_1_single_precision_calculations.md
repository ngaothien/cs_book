<!-- [Vol. 2 | Book Page 214 | PDF Page 226] -->

## 4.2. SỐ HỌC DẤU PHẨY ĐỘNG

TRONG MỤC NÀY chúng ta sẽ nghiên cứu những nguyên lý cơ bản của các phép toán số học trên các số "dấu phẩy động" (floating point), bằng cách phân tích các cơ chế bên trong làm nền tảng cho những tính toán như vậy. Có lẽ nhiều độc giả sẽ ít quan tâm đến chủ đề này, bởi vì máy tính của họ hoặc đã có sẵn các lệnh dấu phẩy động tích hợp hoặc hệ điều hành của họ đã bao gồm các chương trình con thích hợp. Nhưng trên thực tế, nội dung của mục này không nên chỉ là mối bận tâm của các kỹ sư thiết kế máy tính hay của một nhóm nhỏ những người viết các chương trình con thư viện cho các cỗ máy mới; *mọi* lập trình viên toàn diện đều cần phải có kiến thức về những gì diễn ra trong các bước sơ cấp của số học dấu phẩy động. Chủ đề này hoàn toàn không tầm thường như hầu hết mọi người vẫn nghĩ, và nó liên quan đến một lượng thông tin thú vị đáng kinh ngạc.

### 4.2.1. Tính toán độ chính xác đơn

**A. Ký pháp dấu phẩy động.** Chúng ta đã thảo luận về ký pháp "dấu phẩy tĩnh" (fixed point) cho các con số trong Mục 4.1; trong trường hợp đó người lập trình biết rõ dấu cơ số được giả định nằm ở đâu trong các con số đang được thao tác. Tuy nhiên, đối với nhiều mục đích, sẽ thuận tiện hơn đáng kể nếu để vị trí của dấu cơ số có thể thay đổi động hay "trôi nổi" (floating) trong khi chương trình đang chạy, và mang theo bên mình mỗi con số một chỉ báo về vị trí dấu cơ số hiện tại của nó. Ý tưởng này đã được sử dụng suốt nhiều năm trong các tính toán khoa học, đặc biệt là để biểu thị những con số rất lớn như số Avogadro $N = 6.02252 \times 10^{23}$, hoặc những con số rất nhỏ như hằng số Planck $h = 6.6256 \times 10^{-27}\text{ erg sec}$.

Trong mục này chúng ta sẽ làm việc với *các số dấu phẩy động cơ số $b$, quá $q$ (excess $q$), có $p$ chữ số*: Những số như vậy sẽ được biểu diễn bởi các cặp giá trị $(e, f)$, biểu thị

$$(e, f) = f \times b^{e - q}. \tag{1}$$

Ở đây $e$ là một số nguyên có một phạm vi xác định trước, và $f$ là một phân số có dấu. Ta sẽ áp dụng quy ước rằng

$$|f| < 1;$$

nói cách khác, dấu cơ số xuất hiện ở phía bên trái của biểu diễn theo vị trí của $f$. Chính xác hơn, quy định rằng ta có các số $p$ chữ số có nghĩa là $b^p f$ là một số nguyên, và

$$-b^p < b^p f < b^p. \tag{2}$$

Thuật ngữ "nhị phân dấu phẩy động" (floating binary) ngụ ý rằng $b = 2$, "thập phân dấu phẩy động" (floating decimal) ngụ ý $b = 10$, v.v. Sử dụng các số thập phân dấu phẩy động quá 50 (excess-50) với 8 chữ số, ta có thể viết, chẳng hạn,

$$\begin{aligned}
\text{Số Avogadro}\quad N &= (74, +.60225200); \\
\text{Hằng số Planck}\quad h &= (24, +.66256000).
\end{aligned} \tag{3}$$

Hai thành phần $e$ và $f$ của một số dấu phẩy động lần lượt được gọi là phần *mũ* (exponent) và phần *phân số* (fraction — hay phần định trị). (Đôi khi những tên gọi khác cũng được sử dụng cho mục đích này, đáng chú ý là "đặc số" — characteristic — và "phần định trị" — mantissa; nhưng việc gọi phần phân số là mantissa là một sự lạm dụng thuật ngữ, bởi lẽ thuật ngữ đó có một ý nghĩa hoàn toàn khác trong mối liên hệ với lôgarit. Hơn nữa từ mantissa trong tiếng Anh có nghĩa gốc là "một phần phụ thêm vô giá trị".)

<!-- [Vol. 2 | Book Page 215 | PDF Page 227] -->

Máy tính `MIX` giả định rằng các số dấu phẩy động của nó có dạng

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\;\pm\; & \;e\; & \;f\; & \;f\; & \;f\; & \;f\; \\
\hline
\end{array}\;. \tag{4}$$

Ở đây ta có ký pháp dấu phẩy động cơ số $b$, quá $q$, với độ chính xác bốn byte, trong đó $b$ là kích thước byte (ví dụ, $b = 64$ hoặc $b = 100$), và $q$ bằng $\lfloor \frac{1}{2} b \rfloor$. Phần phân số là $\pm\,f\;f\;f\;f$, và $e$ là số mũ, nằm trong phạm vi $0 \le e < b$. Cách biểu diễn nội tại này là điển hình cho các quy ước trong hầu hết các máy tính hiện có, mặc dù $b$ là một cơ số lớn hơn nhiều so với thông thường.

**B. Các tính toán chuẩn hóa.** Một số dấu phẩy động $(e, f)$ được gọi là *chuẩn hóa* (normalized) nếu chữ số có trọng số lớn nhất trong biểu diễn của $f$ khác không, sao cho

$$1/b \le |f| < 1; \tag{5}$$

hoặc nếu $f = 0$ và $e$ nhận giá trị nhỏ nhất có thể của nó. Ta có thể biết số nào trong hai số dấu phẩy động đã chuẩn hóa có độ lớn lớn hơn bằng cách so sánh phần mũ trước, và chỉ kiểm tra phần phân số nếu hai số mũ bằng nhau.

Hầu hết các thường trình dấu phẩy động đang được sử dụng hiện nay gần như chỉ làm việc hoàn toàn với các số đã chuẩn hóa: Đầu vào cho các thường trình được giả sử là đã chuẩn hóa, và đầu ra luôn được chuẩn hóa. Dưới những quy ước này, ta mất đi khả năng biểu diễn một vài số có độ lớn rất nhỏ — chẳng hạn, giá trị $(0, .00000001)$ không thể chuẩn hóa được nếu không tạo ra một số mũ âm — nhưng đổi lại ta thu được lợi ích về tốc độ, tính đồng nhất, và khả năng đưa ra những cận tương đối đơn giản cho sai số tương đối trong các phép tính của mình. (Số học dấu phẩy động không chuẩn hóa được thảo luận trong Mục 4.2.2.)

Bây giờ chúng ta hãy nghiên cứu chi tiết các phép toán dấu phẩy động chuẩn hóa. Đồng thời ta có thể xem xét việc xây dựng các chương trình con cho những phép toán này, giả sử rằng ta có một máy tính không được tích hợp sẵn phần cứng dấu phẩy động.

Các chương trình con bằng ngôn ngữ máy cho số học dấu phẩy động thường được viết theo cách phụ thuộc rất nhiều vào máy, tận dụng nhiều đặc tính kỳ quặc nhất của chiếc máy tính hiện có. Do đó các chương trình con cộng dấu phẩy động cho hai máy khác nhau thường có vẻ ngoài chẳng mấy giống nhau. Thế nhưng một nghiên cứu kỹ lưỡng trên vô số chương trình con cho cả máy tính nhị phân lẫn thập phân cho thấy rằng các chương trình này thực chất có khá nhiều điểm chung, và ta hoàn toàn có thể thảo luận các chủ đề này theo một cách độc lập với máy.

Thuật toán đầu tiên (và bỏ xa các thuật toán khác về độ khó!) mà chúng ta sẽ thảo luận trong mục này là một thủ tục cho phép cộng dấu phẩy động,

$$(e_u, f_u) \oplus (e_v, f_v) = (e_w, f_w). \tag{6}$$

*Vì số học dấu phẩy động về bản chất là xấp xỉ, chứ không chính xác, ta sẽ sử dụng các ký hiệu "tròn"*

$$\oplus, \quad \ominus, \quad \otimes, \quad \oslash$$

*để lần lượt đại diện cho phép cộng, trừ, nhân và chia dấu phẩy động, nhằm phân biệt các phép toán xấp xỉ với các phép toán thực sự.*

<!-- [Vol. 2 | Book Page 216 | PDF Page 228] -->

![Hình 2. Phép cộng dấu phẩy động.](../../assets/vol2/fig_4_2_1_2_fp_addition.png)

**Hình 2.** Phép cộng dấu phẩy động.

Ý tưởng cơ bản liên quan đến phép cộng dấu phẩy động khá đơn giản: Giả sử rằng $e_u \ge e_v$, ta lấy $e_w = e_u$, $f_w = f_u + f_v / b^{e_u - e_v}$ (nhờ đó căn chỉnh thẳng hàng các dấu cơ số để có một phép cộng có nghĩa), rồi chuẩn hóa kết quả. Nhưng có một số tình huống có thể phát sinh làm cho quy trình này trở nên không tầm thường, và thuật toán dưới đây giải thích phương pháp một cách chính xác hơn.

**Thuật toán A** (*Cộng dấu phẩy động*). Cho các số dấu phẩy động cơ số $b$, quá $q$, $p$ chữ số, đã chuẩn hóa $u = (e_u, f_u)$ và $v = (e_v, f_v)$, thuật toán này lập tổng $w = u \oplus v$. Cùng thủ tục này có thể được sử dụng cho phép trừ dấu phẩy động, nếu thay $-v$ cho $v$.
- **A1.** [Giải nén.] Tách rời phần mũ và phần phân số của các biểu diễn của $u$ và $v$.
- **A2.** [Giả sử $e_u \ge e_v$.] Nếu $e_u < e_v$, đổi chỗ $u$ và $v$. (Trong nhiều trường hợp, tốt nhất là kết hợp bước A2 với bước A1 hoặc với một số bước sau đó.)
- **A3.** [Đặt $e_w$.] Đặt $e_w \leftarrow e_u$.
- **A4.** [Kiểm tra $e_u - e_v$.] Nếu $e_u - e_v \ge p + 2$ (hiệu số mũ lớn), đặt $f_w \leftarrow f_u$ và chuyển sang bước A7. (Thực ra, vì ta đang giả sử rằng $u$ đã được chuẩn hóa, ta có thể kết thúc thuật toán ngay; nhưng đôi khi sẽ rất hữu ích nếu có thể chuẩn hóa một số có khả năng chưa chuẩn hóa bằng cách cộng số không vào nó.)
- **A5.** [Dịch tỷ lệ sang phải.] Dịch $f_v$ sang phải $e_u - e_v$ vị trí; tức là chia nó cho $b^{e_u - e_v}$. [*Lưu ý:* Đây sẽ là một phép dịch tối đa $p + 1$ vị trí, và bước tiếp theo (cộng $f_u$ vào $f_v$) do đó đòi hỏi một thanh ghi tích lũy (accumulator) có khả năng chứa $2p + 1$ chữ số cơ số $b$ ở bên phải dấu cơ số. Nếu không có sẵn một thanh ghi tích lũy lớn như vậy, ta có thể rút ngắn yêu cầu xuống còn $p + 2$ hoặc $p + 3$ vị trí nếu thực hiện các biện pháp phòng ngừa thích hợp; chi tiết được cho trong bài tập 5.]
- **A6.** [Cộng.] Đặt $f_w \leftarrow f_u + f_v$.

<!-- [Vol. 2 | Book Page 217 | PDF Page 229] -->

![Hình 3. Chuẩn hóa (e, f).](../../assets/vol2/fig_4_2_1_3_normalization.png)

**Hình 3.** Chuẩn hóa $(e, f)$.

- **A7.** [Chuẩn hóa.] (Tại thời điểm này $(e_w, f_w)$ biểu diễn tổng của $u$ và $v$, nhưng $|f_w|$ có thể có nhiều hơn $p$ chữ số, và nó có thể lớn hơn đơn vị hoặc nhỏ hơn $1/b$.) Thực hiện Thuật toán N dưới đây, để chuẩn hóa và làm tròn $(e_w, f_w)$ thành kết quả cuối cùng. $\blacksquare$

**Thuật toán N** (*Chuẩn hóa*). Một "số mũ thô" $e$ và một "phân số thô" $f$ được chuyển đổi sang dạng chuẩn hóa, làm tròn nếu cần thiết tới $p$ chữ số. Thuật toán này giả sử rằng $|f| < b$.
- **N1.** [Kiểm tra $f$.] Nếu $|f| \ge 1$ ("tràn phần phân số" — fraction overflow), chuyển sang bước N4. Nếu $f = 0$, đặt $e$ bằng giá trị thấp nhất có thể của nó và chuyển sang bước N7.
- **N2.** [$f$ đã chuẩn hóa chưa?] Nếu $|f| \ge 1/b$, chuyển sang bước N5.
- **N3.** [Dịch tỷ lệ sang trái.] Dịch $f$ sang trái một vị trí chữ số (tức là nhân nó với $b$), và giảm $e$ đi 1. Quay lại bước N2.
- **N4.** [Dịch tỷ lệ sang phải.] Dịch $f$ sang phải một vị trí chữ số (tức là chia nó cho $b$), và tăng $e$ thêm 1.
- **N5.** [Làm tròn.] Làm tròn $f$ tới $p$ vị trí. (Ta hiểu điều này có nghĩa là $f$ được đổi thành bội số gần nhất của $b^{-p}$. Có khả năng là $(b^p f) \bmod 1 = \frac{1}{2}$ sao cho có tới *hai* bội số gần nhất; nếu $b$ chẵn, ta đổi $f$ thành bội số gần nhất $f'$ của $b^{-p}$ sao cho $b^p f' + \frac{1}{2} b$ là số lẻ. Thảo luận sâu hơn về việc làm tròn xuất hiện trong Mục 4.2.2.) Điều quan trọng cần lưu ý là phép toán làm tròn này có thể làm cho $|f| = 1$ ("tràn do làm tròn" — rounding overflow); trong trường hợp như vậy, quay lại bước N4.
- **N6.** [Kiểm tra $e$.] Nếu $e$ quá lớn, tức là lớn hơn phạm vi cho phép của nó, một trạng thái *tràn mũ trên* (exponent overflow) được ghi nhận. Nếu $e$ quá nhỏ, một trạng thái *tràn mũ dưới* (exponent underflow) được ghi nhận. (Xem phần thảo luận dưới đây; vì kết quả không thể được biểu thị dưới dạng một số dấu phẩy động đã chuẩn hóa trong phạm vi yêu cầu, nên cần phải có hành động xử lý đặc biệt.)
- **N7.** [Đóng gói.] Ghép $e$ và $f$ lại với nhau thành biểu diễn đầu ra mong muốn. $\blacksquare$

Một số ví dụ đơn giản về phép cộng dấu phẩy động được cho trong bài tập 4.

<!-- [Vol. 2 | Book Page 218 | PDF Page 230] -->

Các chương trình con `MIX` dưới đây, dùng để cộng và trừ các số có dạng (4), chỉ ra cách thức biểu diễn Thuật toán A và N thành các chương trình máy tính. Các chương trình con dưới đây được thiết kế để lấy một đầu vào $u$ từ ô nhớ ký hiệu `ACC`, và đầu vào kia $v$ đến từ thanh ghi A khi bắt đầu đi vào chương trình con. Đầu ra $w$ xuất hiện ở cả thanh ghi A lẫn ô nhớ `ACC`. Như vậy, một dãy mã lệnh dấu phẩy tĩnh

$$\texttt{LDA A; ADD B; SUB C; STA D} \tag{7}$$

sẽ tương ứng với dãy mã lệnh dấu phẩy động

$$\texttt{LDA A, STA ACC; LDA B, JMP FADD; LDA C, JMP FSUB; STA D.} \tag{8}$$

**Chương trình A** (*Cộng, trừ và chuẩn hóa*). Chương trình sau đây là một chương trình con cho Thuật toán A, và nó cũng được thiết kế sao cho phần chuẩn hóa có thể được sử dụng bởi các chương trình con khác xuất hiện ở phần sau của mục này. Trong chương trình này và trong nhiều chương trình khác xuyên suốt chương này, `OFLO` đại diện cho một chương trình con in ra một thông báo cho biết rằng chốt tràn (overflow toggle) của `MIX` được phát hiện là đang bật ngoài dự kiến. Kích thước byte $b$ được giả sử là một bội số của $4$. Thường trình chuẩn hóa `NORM` giả sử rằng $\text{rI2} = e$ và $\text{rAX} = f$, trong đó $\text{rA} = 0$ kéo theo $\text{rX} = 0$ và $\text{rI2} < b$.

| Dòng | Loc | OP | Address | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *00* | `BYTE` | `EQU` | `1(4:4)` | Kích thước byte $b$ |
| *01* | `EXP` | `EQU` | `1:1` | Định nghĩa trường số mũ |
| *02* | `FSUB` | `STA` | `TEMP` | Chương trình con trừ dấu phẩy động: |
| *03* | | `LDAN` | `TEMP` | Đổi dấu toán hạng. |
| *04* | `FADD` | `STJ` | `EXITF` | Chương trình con cộng dấu phẩy động: |
| *05* | | `JOV` | `OFLO` | Đảm bảo rằng chốt tràn đang tắt. |
| *06* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *07* | | `LDX` | `ACC` | $\text{rX} \leftarrow u$. |
| *08* | | `CMPA` | `ACC(EXP)` | *Các bước A1, A2, A3 được kết hợp tại đây:* |
| *09* | | `JGE` | `1F` | Nhảy nếu $e_v \ge e_u$. |
| *10* | | `STX` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *11* | | `LD2` | `ACC(EXP)` | $\text{rI2} \leftarrow e_w$. |
| *12* | | `STA` | `FV(0:4)` | |
| *13* | | `LD1N` | `TEMP(EXP)` | $\text{rI1} \leftarrow -e_v$. |
| *14* | | `JMP` | `4F` | |
| *15* | `1H` | `STA` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$ ($u, v$ đổi chỗ). |
| *16* | | `LD2` | `TEMP(EXP)` | $\text{rI2} \leftarrow e_w$. |
| *17* | | `STX` | `FV(0:4)` | |
| *18* | | `LD1N` | `ACC(EXP)` | $\text{rI1} \leftarrow -e_v$. |
| *19* | `4H` | `INC1` | `0,2` | $\text{rI1} \leftarrow e_u - e_v$. (Bước A4 không cần thiết.) |
| *20* | `5H` | `LDA` | `FV` | *A5. Dịch tỷ lệ sang phải.* |
| *21* | | `ENTX` | `0` | Xóa rX. |
| *22* | | `SRAX` | `0,1` | Dịch phải $e_u - e_v$ vị trí. |
| *23* | `6H` | `ADD` | `FU` | *A6. Cộng.* |
| *24* | | `JOV` | `N4` | *A7. Chuẩn hóa.* Nhảy nếu tràn phần phân số. |
| *25* | | `JXZ` | `NORM` | Trường hợp dễ? |

<!-- [Vol. 2 | Book Page 219 | PDF Page 231] -->

| Dòng | Loc | OP | Address | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *26* | | `CMPA` | `=0=(1:1)` | $f$ đã chuẩn hóa chưa? |
| *27* | | `JNE` | `N5` | Nếu rồi, làm tròn nó. |
| *28* | | `SRC` | `5` | $|\text{rX}| \leftrightarrow |\text{rA}|$. |
| *29* | | `DECX` | `1` | (rX đang dương.) |
| *30* | | `STA` | `TEMP` | (Hai toán hạng trái dấu nhau; |
| *31* | | `STA` | `HALF(0:0)` | $\quad$ ta phải điều chỉnh các thanh ghi |
| *32* | | `LDAN` | `TEMP` | $\quad$ trước khi làm tròn và chuẩn hóa.) |
| *33* | | `ADD` | `HALF` | |
| *34* | | `ADD` | `HALF` | Lấy phần bù của phần có trọng số thấp nhất. |
| *35* | | `SRC` | `4` | Nhảy vào thường trình chuẩn hóa. |
| *36* | | `JMP` | `N3A` | |
| *37* | `HALF` | `CON` | `1//2` | Một nửa kích thước từ máy (Dấu thay đổi) |
| *38* | `FU` | `CON` | `0` | Phần phân số $f_u$ |
| *39* | `FV` | `CON` | `0` | Phần phân số $f_v$ |
| *40* | `NORM` | `JAZ` | `ZRO` | *N1. Kiểm tra $f$.* |
| *41* | `N2` | `CMPA` | `=0=(1:1)` | *N2. $f$ đã chuẩn hóa chưa?* |
| *42* | | `JNE` | `N5` | Tới N5 nếu byte đầu khác không. |
| *43* | `N3` | `SLAX` | `1` | *N3. Dịch tỷ lệ sang trái.* |
| *44* | `N3A` | `DEC2` | `1` | Giảm $e$ đi 1. |
| *45* | | `JMP` | `N2` | Quay lại N2. |
| *46* | `N4` | `ENTX` | `1` | *N4. Dịch tỷ lệ sang phải.* |
| *47* | | `SRC` | `1` | Dịch phải, chèn "1" với dấu thích hợp. |
| *48* | | `INC2` | `1` | Tăng $e$ thêm 1. |
| *49* | `N5` | `CMPA` | `=BYTE/2=(5:5)` | *N5. Làm tròn.* |
| *50* | | `JL` | `N6` | Có phải $|\text{đuôi}| < \frac{1}{2} b$? |
| *51* | | `JG` | `5F` | |
| *52* | | `JXNZ` | `5F` | Có phải $|\text{đuôi}| > \frac{1}{2} b$? |
| *53* | | `STA` | `TEMP` | $|\text{đuôi}| = \frac{1}{2} b$; làm tròn về số lẻ. |
| *54* | | `LDX` | `TEMP(4:4)` | |
| *55* | | `JXO` | `N6` | Tới N6 nếu rX lẻ. |
| *56* | `5H` | `STA` | `*+1(0:0)` | Lưu dấu của rA. |
| *57* | | `INCA` | `BYTE` | Cộng $b^{-4}$ vào $|f|$. (Dấu thay đổi) |
| *58* | | `JOV` | `N4` | Kiểm tra tràn do làm tròn. |
| *59* | `N6` | `J2N` | `EXPUN` | *N6. Kiểm tra $e$.* Tràn mũ dưới nếu $e < 0$. |
| *60* | `N7` | `ENTX` | `0,2` | *N7. Đóng gói.* $\text{rX} \leftarrow e$. |
| *61* | | `SRC` | `1` | |
| *62* | `ZRO` | `DEC2` | `BYTE` | $\text{rI2} \leftarrow e - b$. |
| *63* | `8H` | `STA` | `ACC` | |
| *64* | `EXITF` | `J2N` | `*` | Thoát, trừ phi $e \ge b$. |
| *65* | `EXPOV` | `HLT` | `2` | Phát hiện tràn mũ trên |
| *66* | `EXPUN` | `HLT` | `1` | Phát hiện tràn mũ dưới |
| *67* | `ACC` | `CON` | `0` | Thanh ghi tích lũy dấu phẩy động $\blacksquare$ |

Đoạn mã khá dài từ dòng 25 đến dòng 37 là cần thiết bởi vì `MIX` chỉ có một thanh ghi tích lũy 5-byte để cộng các số có dấu trong khi nhìn chung Thuật toán A đòi hỏi $2p + 1 = 9$ vị trí chính xác. Chương trình có thể được rút ngắn xuống còn khoảng một nửa độ dài hiện tại nếu ta sẵn lòng hy sinh một chút độ chính xác của nó, nhưng ta sẽ thấy ở mục tiếp theo rằng độ chính xác đầy đủ là rất quan trọng. Dòng 55 sử dụng một lệnh `MIX` phi tiêu chuẩn được định nghĩa trong Mục 4.5.2. Thời gian

<!-- [Vol. 2 | Book Page 220 | PDF Page 232] -->

chạy cho phép cộng và phép trừ dấu phẩy động phụ thuộc vào một số yếu tố được phân tích trong Mục 4.2.4.

Bây giờ ta hãy xét phép nhân và phép chia, vốn đơn giản hơn phép cộng, và có phần tương tự với nhau.

**Thuật toán M** (*Nhân hoặc chia dấu phẩy động*). Cho các số dấu phẩy động cơ số $b$, quá $q$, $p$ chữ số, đã chuẩn hóa $u = (e_u, f_u)$ và $v = (e_v, f_v)$, thuật toán này lập tích $w = u \otimes v$ hoặc thương $w = u \oslash v$.
- **M1.** [Giải nén.] Tách rời phần mũ và phần phân số của các biểu diễn của $u$ và $v$. (Đôi khi sẽ thuận tiện, nhưng không bắt buộc, nếu kiểm tra xem các toán hạng có bằng không hay không ngay trong bước này.)
- **M2.** [Thực hiện phép toán.] Đặt
  $$\begin{aligned}
  e_w &\leftarrow e_u + e_v - q, & f_w &\leftarrow f_u f_v && \text{đối với phép nhân;} \\
  e_w &\leftarrow e_u - e_v + q + 1, & f_w &\leftarrow (b^{-1} f_u)/f_v && \text{đối với phép chia.}
  \end{aligned} \tag{9}$$
  (Vì các số đầu vào được giả sử là đã chuẩn hóa, suy ra rằng hoặc $f_w = 0$, hoặc $1/b^2 \le |f_w| < 1$, hoặc đã xảy ra lỗi chia cho không.) Nếu cần thiết, biểu diễn của $f_w$ có thể được rút gọn xuống $p + 2$ hoặc $p + 3$ chữ số tại thời điểm này, như trong bài tập 5.
- **M3.** [Chuẩn hóa.] Thực hiện Thuật toán N trên $(e_w, f_w)$ để chuẩn hóa, làm tròn và đóng gói kết quả. (*Lưu ý:* Việc chuẩn hóa trong trường hợp này đơn giản hơn, vì việc dịch tỷ lệ sang trái xảy ra tối đa một lần, và vì hiện tượng tràn do làm tròn không thể xảy ra sau phép chia.) $\blacksquare$

Các chương trình con `MIX` sau đây, được dự định sử dụng kết hợp với Chương trình A, minh họa những cân nhắc về máy phát sinh trong Thuật toán M.

**Chương trình M** (*Nhân và chia dấu phẩy động*).

| Dòng | Loc | OP | Address | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *01* | `Q` | `EQU` | `BYTE/2` | $q$ bằng một nửa kích thước byte |
| *02* | `FMUL` | `STJ` | `EXITF` | Chương trình con nhân dấu phẩy động: |
| *03* | | `JOV` | `OFLO` | Đảm bảo rằng chốt tràn đang tắt. |
| *04* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *05* | | `LDX` | `ACC` | $\text{rX} \leftarrow u$. |
| *06* | | `STX` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *07* | | `LD1` | `TEMP(EXP)` | |
| *08* | | `LD2` | `ACC(EXP)` | |
| *09* | | `INC2` | `-Q,1` | $\text{rI2} \leftarrow e_u + e_v - q$. |
| *10* | | `SLA` | `1` | |
| *11* | | `MUL` | `FU` | Nhân $f_u$ với $f_v$. |
| *12* | | `JMP` | `NORM` | Chuẩn hóa, làm tròn và thoát. |
| *13* | `FDIV` | `STJ` | `EXITF` | Chương trình con chia dấu phẩy động: |
| *14* | | `JOV` | `OFLO` | Đảm bảo rằng chốt tràn đang tắt. |
| *15* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *16* | | `STA` | `FV(0:4)` | $\text{FV} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *17* | | `LD1` | `TEMP(EXP)` | |
| *18* | | `LD2` | `ACC(EXP)` | |
| *19* | | `DEC2` | `-Q,1` | $\text{rI2} \leftarrow e_u - e_v + q$. |

<!-- [Vol. 2 | Book Page 221 | PDF Page 233] -->

| Dòng | Loc | OP | Address | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *20* | | `ENTX` | `0` | |
| *21* | | `LDA` | `ACC` | |
| *22* | | `SLA` | `1` | $\text{rA} \leftarrow f_u$. |
| *23* | | `CMPA` | `FV(1:5)` | |
| *24* | | `JL` | `*+3` | Nhảy nếu $|f_u| < |f_v|$. |
| *25* | | `SRA` | `1` | Ngược lại, dịch tỷ lệ $f_u$ sang phải |
| *26* | | `INC2` | `1` | $\quad$ và tăng rI2 thêm 1. |
| *27* | | `DIV` | `FV` | Chia. |
| *28* | | `JNOV` | `NORM` | Chuẩn hóa, làm tròn và thoát. |
| *29* | `DVZRO` | `HLT` | `3` | Số chia chưa chuẩn hóa hoặc bằng không $\blacksquare$ |

Đặc điểm đáng chú ý nhất của chương trình này là sự chuẩn bị cho phép chia ở các dòng 23–26, được thực hiện nhằm đảm bảo đủ độ chính xác để làm tròn kết quả. Nếu $|f_u| < |f_v|$, việc áp dụng thẳng Thuật toán M sẽ để lại một kết quả có dạng "$\pm\,0\;f\;f\;f\;f$" trong thanh ghi A, và điều này sẽ không cho phép làm tròn đúng đắn nếu không phân tích kỹ phần dư (xuất hiện trong thanh ghi X). Vì vậy chương trình tính $f_w \leftarrow f_u / f_v$ trong trường hợp này, đảm bảo rằng $f_w$ hoặc bằng không hoặc đã được chuẩn hóa trong mọi trường hợp; việc làm tròn có thể tiến hành với năm byte có nghĩa, có thể kèm theo kiểm tra xem phần dư có bằng không hay không.

Đôi khi ta cần chuyển đổi các giá trị giữa biểu diễn dấu phẩy tĩnh và dấu phẩy động. Một thường trình "tĩnh sang động" (fix-to-float) dễ dàng thu được nhờ sự trợ giúp của thuật toán chuẩn hóa ở trên; chẳng hạn, trong `MIX`, chương trình con sau đây chuyển đổi một số nguyên sang dạng dấu phẩy động:

| Dòng | Loc | OP | Address | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| *01* | `FLOT` | `STJ` | `EXITF` | Giả sử rằng $\text{rA} = u$, một số nguyên. |
| *02* | | `JOV` | `OFLO` | Đảm bảo rằng chốt tràn đang tắt. |
| *03* | | `ENT2` | `Q+5` | Đặt số mũ thô. |
| *04* | | `ENTX` | `0` | |
| *05* | | `JMP` | `NORM` | Chuẩn hóa, làm tròn và thoát. $\blacksquare$ |

$$\tag{10}$$

Một chương trình con "động sang tĩnh" (float-to-fix) là chủ đề của bài tập 14.

Việc gỡ lỗi (debugging) các chương trình con dấu phẩy động thường là một công việc khó khăn, bởi có quá nhiều trường hợp cần phải xem xét. Dưới đây là danh sách những cạm bẫy phổ biến thường đánh bẫy một lập trình viên hoặc nhà thiết kế máy đang chuẩn bị các thường trình dấu phẩy động:

1) *Làm mất dấu.* Trên nhiều máy (không phải `MIX`), các lệnh dịch giữa các thanh ghi sẽ làm ảnh hưởng đến dấu, và các thao tác dịch được sử dụng khi chuẩn hóa và dịch tỷ lệ các con số phải được phân tích cẩn thận. Dấu cũng thường xuyên bị mất khi có mặt số không âm ($-0$). (Chẳng hạn, Chương trình A rất cẩn thận giữ lại dấu của thanh ghi A ở các dòng 30–34. Xem thêm bài tập 6.)

2) *Không xử lý đúng đắn tràn mũ dưới hoặc tràn mũ trên.* Độ lớn của $e_w$ không nên được kiểm tra cho đến *sau khi* đã làm tròn và chuẩn hóa xong, bởi vì các phép kiểm tra sơ bộ có thể đưa ra một chỉ báo sai lầm. Tràn mũ dưới và tràn mũ trên có thể xảy ra ở phép cộng và phép trừ dấu phẩy động, chứ không chỉ trong phép nhân và phép chia; và mặc dù đây là một sự việc khá hiếm gặp, nó vẫn phải được kiểm tra mỗi lần. Cần phải giữ lại đủ thông tin để có thể thực hiện những hành động khắc phục có ý nghĩa sau khi tràn trên hoặc tràn dưới đã xảy ra.

<!-- [Vol. 2 | Book Page 222 | PDF Page 234] -->

Đáng tiếc là trong nhiều trường hợp, người ta đã quen với việc bỏ qua hiện tượng tràn mũ dưới và chỉ đơn giản đặt các kết quả bị tràn dưới bằng không mà không hề đưa ra chỉ báo lỗi nào. Điều này gây ra sự mất mát độ chính xác nghiêm trọng trong hầu hết các trường hợp (quả thực, đó là sự đánh mất *tất cả* các chữ số có nghĩa), và các giả định làm nền tảng cho số học dấu phẩy động đã bị phá vỡ; vì vậy người lập trình thực sự cần phải được thông báo khi tràn mũ dưới xảy ra. Việc đặt kết quả bằng không chỉ thích hợp trong một số trường hợp nhất định khi kết quả đó về sau sẽ được cộng vào một đại lượng lớn hơn đáng kể. Khi tràn mũ dưới không được phát hiện, ta sẽ gặp phải những tình huống bí ẩn trong đó $(u \otimes v) \otimes w$ bằng không, nhưng $u \otimes (v \otimes w)$ lại khác không, bởi vì $u \otimes v$ dẫn đến tràn mũ dưới nhưng $u \otimes (v \otimes w)$ lại có thể được tính mà không có số mũ nào rơi ra ngoài phạm vi. Tương tự, ta có thể tìm được các số dương $a$, $b$, $c$, $d$ và $y$ sao cho

$$\begin{aligned}
(a \otimes y \oplus b) \oslash (c \otimes y \oplus d) &\approx \tfrac{2}{3}, \\
(a \oplus b \oslash y) \oslash (c \oplus d \oslash y) &= 1
\end{aligned} \tag{11}$$

nếu tràn mũ dưới không được phát hiện. (Xem bài tập 9.) Mặc dù các thường trình dấu phẩy động không hoàn toàn chính xác tuyệt đối, một sự chênh lệch lớn như (11) chắc chắn là điều không ai ngờ tới khi $a$, $b$, $c$, $d$ và $y$ đều là các số *dương*! Hiện tượng tràn mũ dưới thường không được người lập trình lường trước, vì vậy nó cần phải được báo cáo.\*

3) *Chèn phải rác.* Khi dịch tỷ lệ sang trái, điều quan trọng là phải ngăn không cho đưa bất cứ thứ gì ngoài các số không vào ở phía bên phải. Chẳng hạn, hãy lưu ý lệnh "`ENTX 0`" ở dòng 21 của Chương trình A, và lệnh "`ENTX 0`" cực kỳ dễ bị quên ở dòng 04 của chương trình con `FLOT` (10). (Nhưng sẽ là một sai lầm nếu xóa thanh ghi X sau dòng 27 trong chương trình con chia.)

4) *Tràn do làm tròn không lường trước.* Khi một số như $.999999997$ được làm tròn tới 8 chữ số, một số nhớ sẽ phát sinh sang phía bên trái dấu thập phân, và kết quả phải được dịch tỷ lệ sang phải. Nhiều người đã kết luận sai lầm rằng tràn do làm tròn không thể xảy ra trong phép nhân, vì họ nhìn vào giá trị lớn nhất của $|f_u f_v|$, tức là $1 - 2b^{-p} + b^{-2p}$; và giá trị này không thể làm tròn lên thành 1 được. Sự ngụy biện trong lập luận này được chỉ ra trong bài tập 11. Kỳ lạ thay, hóa ra hiện tượng tràn do làm tròn *thực sự* không thể xảy ra trong phép chia dấu phẩy động (xem bài tập 12).

> \* Mặt khác, chúng ta phải thừa nhận rằng các ngôn ngữ lập trình bậc cao ngày nay hầu như không cung cấp cho người lập trình cách thức thỏa đáng nào để tận dụng thông tin mà một thường trình dấu phẩy động muốn cung cấp; và các chương trình `MIX` trong mục này, vốn chỉ đơn giản dừng máy (`HLT`) khi phát hiện lỗi, thậm chí còn tệ hơn. Có vô số ứng dụng quan trọng mà trong đó tràn mũ dưới tương đối vô hại, và rất mong muốn tìm ra một cách thức để các lập trình viên đối phó với những tình huống như vậy một cách dễ dàng và an toàn. Thói quen âm thầm thay thế các giá trị tràn dưới bằng số không đã hoàn toàn mất uy tín, nhưng có một phương án thay thế khác gần đây đang nhận được nhiều sự ủng hộ, đó là sửa đổi định nghĩa mà chúng ta đã đưa ra cho các số dấu phẩy động, cho phép một phần phân số không chuẩn hóa khi số mũ nhận giá trị nhỏ nhất có thể của nó. Ý tưởng về "tràn dưới tiệm tiến" (gradual underflow) này, vốn lần đầu tiên được hiện thực hóa trong phần cứng của máy tính Electrologica X8, chỉ làm tăng thêm một chút độ phức tạp cho các thuật toán, và nó làm cho hiện tượng tràn mũ dưới không thể xảy ra trong phép cộng hoặc phép trừ. Các công thức đơn giản cho sai số tương đối trong Mục 4.2.2 không còn đúng nữa khi có mặt tràn dưới tiệm tiến, nên chủ đề này nằm ngoài phạm vi của cuốn sách này. Tuy nhiên, bằng cách sử dụng các công thức như $\text{round}(x) = x(1 - \delta) + \epsilon$, trong đó $|\delta| < b^{1-p}/2$ và $|\epsilon| < b^{-p-q}/2$, người ta có thể chỉ ra rằng tràn dưới tiệm tiến thành công trong nhiều trường hợp quan trọng. Xem W. M. Kahan và J. Palmer, *ACM SIGNUM Newsletter* (October 1979), 13–21.

<!-- [Vol. 2 | Book Page 223 | PDF Page 235] -->

Có một trường phái tư tưởng cho rằng việc "làm tròn" một giá trị như $.999999997$ thành $.99999999$ thay vì thành $1.0000000$ là vô hại, bởi lẽ điều này không làm tăng các cận trường hợp xấu nhất của sai số tương đối. Số thập phân dấu phẩy động $1.0000000$ có thể được coi là đại diện cho mọi giá trị thực nằm trong khoảng

$$[1.0000000 - 5 \times 10^{-8} \mathrel{..} 1.0000000 + 5 \times 10^{-8}],$$

trong khi $.99999999$ đại diện cho mọi giá trị trong khoảng nhỏ hơn nhiều là

$$(.99999999 - 5 \times 10^{-9} \mathrel{..} .99999999 + 5 \times 10^{-9}).$$

Mặc dù khoảng sau không chứa giá trị ban đầu $.999999997$, mỗi con số của khoảng thứ hai đều nằm trong khoảng thứ nhất, nên các tính toán tiếp theo với khoảng thứ hai không hề kém chính xác hơn so với khoảng thứ nhất. Tuy nhiên, lập luận khéo léo này không tương thích với triết lý toán học của số học dấu phẩy động được trình bày trong Mục 4.2.2.

5) *Làm tròn trước khi chuẩn hóa.* Sự thiếu chính xác gây ra bởi việc làm tròn quá sớm ở sai vị trí chữ số. Lỗi này là hiển nhiên khi việc làm tròn được thực hiện ở phía bên trái của vị trí thích hợp; nhưng nó cũng nguy hiểm không kém trong những trường hợp ít hiển nhiên hơn, nơi việc làm tròn thoạt tiên được thực hiện ở quá xa về phía bên phải, tiếp nối bởi việc làm tròn ở vị trí thực sự. Vì lý do này, sẽ là một sai lầm nếu làm tròn trong thao tác "dịch tỷ lệ sang phải" ở bước A5, ngoại trừ khi tuân theo quy định trong bài tập 5. (Tuy nhiên, trường hợp đặc biệt của việc làm tròn ở bước N5, rồi lại làm tròn lần nữa sau khi tràn do làm tròn xảy ra, là vô hại, bởi vì tràn do làm tròn luôn cho ra $\pm 1.0000000$ và những giá trị như vậy không bị ảnh hưởng bởi quá trình làm tròn tiếp theo.)

6) *Không giữ lại đủ độ chính xác trong các phép tính trung gian.* Các phân tích chi tiết về độ chính xác của số học dấu phẩy động, được thực hiện ở mục tiếp theo, gợi ý mạnh mẽ rằng các thường trình dấu phẩy động chuẩn hóa luôn phải trả về một kết quả được làm tròn đúng đắn tới độ chính xác tối đa có thể. Không nên có bất kỳ ngoại lệ nào đối với nguyên tắc này, ngay cả trong những trường hợp xảy ra với xác suất cực kỳ thấp; số lượng thích hợp các chữ số có nghĩa phải được giữ lại xuyên suốt quá trình tính toán, như đã phát biểu trong Thuật toán A và M.

**C. Phần cứng dấu phẩy động.** Gần như mọi máy tính lớn dành cho tính toán khoa học đều đưa số học dấu phẩy động vào làm một phần trong tập hợp các phép toán tích hợp sẵn của nó. Đáng tiếc thay, thiết kế của phần cứng như vậy thường bao gồm một số điểm bất thường dẫn đến hành vi tồi tệ đáng buồn trong những hoàn cảnh nhất định, và chúng ta hy vọng rằng các nhà thiết kế máy tính tương lai sẽ chú ý nhiều hơn đến việc cung cấp hành vi đúng đắn so với những gì họ đã làm trong quá khứ. Chỉ tốn thêm một chút chi phí để chế tạo cỗ máy cho chuẩn chỉnh, và những xem xét ở mục tiếp theo cho thấy rằng ta sẽ thu được những lợi ích to lớn. Những sự thỏa hiệp của ngày hôm qua không còn thích hợp cho các cỗ máy hiện đại nữa, dựa trên những gì chúng ta biết ngày nay.

Máy tính `MIX`, vốn đang được dùng làm ví dụ về một cỗ máy "điển hình" trong bộ sách này, có một "bộ phận gắn thêm dấu phẩy động" (floating point attachment) tùy chọn (có sẵn với một khoản chi phí phụ thêm) bao gồm bảy phép toán sau đây:
- `FADD`, `FSUB`, `FMUL`, `FDIV`, `FLOT`, `FCMP` ($\text{C} = 1, 2, 3, 4, 5, 56$, tương ứng; $\text{F} = 6$). Nội dung của rA sau phép toán "`FADD V`" hoàn toàn giống hệt như

<!-- [Vol. 2 | Book Page 224 | PDF Page 236] -->

nội dung của rA sau các phép toán

$$\texttt{STA ACC; LDA V; JMP FADD}$$

trong đó `FADD` là chương trình con xuất hiện ở phần trước của mục này, ngoại trừ việc cả hai toán hạng đều được tự động chuẩn hóa trước khi đi vào chương trình con nếu trước đó chúng chưa ở dạng chuẩn hóa. (Nếu tràn mũ dưới xảy ra trong quá trình tiền chuẩn hóa này, nhưng không xảy ra trong quá trình chuẩn hóa kết quả, thì không có báo hiệu tràn dưới nào được phát ra.) Những nhận xét tương tự cũng áp dụng cho `FSUB`, `FMUL` và `FDIV`. Nội dung của rA sau phép toán "`FLOT`" là nội dung sau lệnh "`JMP FLOT`" trong chương trình con (10) ở trên.

Nội dung của rA không bị thay đổi bởi phép toán "`FCMP V`". Lệnh này đặt bộ chỉ báo so sánh thành `LESS`, `EQUAL`, hoặc `GREATER`, tùy thuộc vào việc nội dung của rA là "chắc chắn nhỏ hơn", "xấp xỉ bằng", hay "chắc chắn lớn hơn" `V`, như được thảo luận trong mục tiếp theo. Hành động chính xác được định nghĩa bởi chương trình con `FCMP` của bài tập 4.2.2–17 với `EPSILON` nằm tại ô nhớ 0.

Không có thanh ghi nào khác ngoài rA bị ảnh hưởng bởi bất kỳ phép toán dấu phẩy động nào. Nếu tràn mũ trên hoặc tràn mũ dưới xảy ra, chốt tràn sẽ được bật lên và số mũ của kết quả được cho theo modulo kích thước byte. Phép chia cho không để lại rác không xác định trong rA. Thời gian thực thi: lần lượt là $4u$, $4u$, $9u$, $11u$, $3u$, $4u$.

- `FIX` ($\text{C} = 5$; $\text{F} = 7$). Nội dung của rA được thay thế bằng số nguyên "$\text{round(rA)}$", làm tròn tới số nguyên gần nhất như ở bước N5 của Thuật toán N. Tuy nhiên, nếu kết quả này quá lớn không thể chứa vừa trong thanh ghi, chốt tràn sẽ được bật lên và kết quả là không xác định. Thời gian thực thi: $3u$.

Đôi khi việc sử dụng các toán tử dấu phẩy động theo một cách phi tiêu chuẩn lại rất hữu ích. Chẳng hạn, nếu phép toán `FLOT` không được đưa vào như một phần của bộ phận gắn thêm dấu phẩy động của `MIX`, ta có thể dễ dàng đạt được hiệu quả của nó trên các số 4-byte bằng cách viết

$$\begin{array}{lll}
\texttt{FLOT} & \texttt{STJ} & \texttt{9F} \\
& \texttt{SLA} & \texttt{1} \\
& \texttt{ENTX} & \texttt{Q+4} \\
& \texttt{SRC} & \texttt{1} \\
& \texttt{FADD} & \texttt{=0=} \\
\texttt{9H} & \texttt{JMP} & \texttt{*} \qquad \blacksquare
\end{array} \tag{12}$$

Thường trình này không tương đương tuyệt đối với toán tử `FLOT`, bởi vì nó giả sử rằng byte `1:1` của rA bằng không, và nó làm hỏng nội dung của rX. Việc xử lý các tình huống tổng quát hơn hơi lắt léo một chút, bởi vì tràn do làm tròn có thể xảy ra ngay cả trong một phép toán `FLOT`.

Tương tự, giả sử `MIX` có phép toán `FADD` nhưng không có `FIX`. Nếu ta muốn làm tròn một số $u$ từ dạng dấu phẩy động sang số nguyên dấu phẩy tĩnh gần nhất, và nếu ta biết rằng số đó không âm và sẽ nằm vừa trong tối đa ba byte, ta có thể viết

$$\texttt{FADD FUDGE}$$

<!-- [Vol. 2 | Book Page 225 | PDF Page 237] -->

trong đó ô nhớ `FUDGE` chứa hằng số

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\;+\; & \;\texttt{Q+4}\; & \;1\; & \;0\; & \;0\; & \;0\; \\
\hline
\end{array}\;;$$

kết quả trong rA sẽ là

$$\begin{array}{|c|c|c|c|}
\hline
\;+\; & \;\texttt{Q+4}\; & \;1\; & \quad\text{round}(u)\quad \\
\hline
\end{array}\;. \tag{13}$$

**D. Lịch sử và thư mục.** Nguồn gốc của ký pháp dấu phẩy động có thể được truy nguyên về các nhà toán học Babylon (năm 1800 TCN hoặc sớm hơn), những người đã sử dụng rộng rãi số học dấu phẩy động cơ số 60 nhưng không có ký pháp cho các số mũ. Số mũ thích hợp luôn bằng cách nào đó được "ngầm hiểu" bởi bất kỳ ai đang thực hiện phép tính. Ít nhất một trường hợp đã được tìm thấy trong đó đáp số sai đã được đưa ra bởi vì phép cộng được thực hiện với sự căn chỉnh không đúng các toán hạng, nhưng những ví dụ như vậy là rất hiếm; xem O. Neugebauer, *The Exact Sciences in Antiquity* (Princeton, N. J.: Princeton University Press, 1952), 26–27. Một đóng góp thời kỳ đầu khác cho ký pháp dấu phẩy động thuộc về nhà toán học Hy Lạp Apollonius (thế kỷ thứ 3 TCN), người dường như là người đầu tiên giải thích cách đơn giản hóa phép nhân bằng cách gom các lũy thừa của 10 tách riêng khỏi các hệ số của chúng, ít nhất là trong những trường hợp đơn giản. [Để xem thảo luận về phương pháp của Apollonius, hãy xem Pappus, *Mathematical Collections* (thế kỷ thứ 4 SCN).] Sau khi nền văn minh Babylon lụi tàn, những ứng dụng đáng kể đầu tiên của ký pháp dấu phẩy động cho các tích và thương đã không xuất hiện cho đến tận rất lâu sau đó, vào khoảng thời gian lôgarit được phát minh (1600) và ngay sau đó khi Oughtred phát minh ra thước lôga (1630). Ký pháp hiện đại "$x^n$" cho số mũ cũng được giới thiệu vào khoảng cùng thời gian này; trước đó người ta đã sử dụng những ký hiệu riêng biệt cho $x$ bình phương, $x$ lập phương, v.v.

Số học dấu phẩy động đã được đưa vào thiết kế của một số máy tính sớm nhất. Nó được đề xuất một cách độc lập bởi Leonardo Torres y Quevedo tại Madrid, 1914; bởi Konrad Zuse tại Berlin, 1936; và bởi George Stibitz tại New Jersey, 1939. Các cỗ máy của Zuse sử dụng một biểu diễn nhị phân dấu phẩy động mà ông gọi là "ký pháp bán lôgarit" (semi-logarithmic notation); ông cũng tích hợp các quy ước để xử lý những đại lượng đặc biệt như "$\infty$" và "không xác định" (undefined). Những máy tính đầu tiên của Mỹ vận hành với phần cứng số học dấu phẩy động là Model V của Phòng thí nghiệm Bell và Harvard Mark II, cả hai đều là các máy tính rơ-le được thiết kế vào năm 1944. [Xem B. Randell, *The Origins of Digital Computers* (Berlin: Springer, 1973), 100, 155, 163–164, 259–260; *Proc. Symp. Large-Scale Digital Calculating Machinery* (Harvard, 1947), 41–68, 69–79; *Datamation* **13** (April 1967), 35–44 (May 1967), 45–49; *Zeit. für angew. Math. und Physik* **1** (1950), 345–346.]

Việc sử dụng số học nhị phân dấu phẩy động đã được các nhà nghiên cứu tại Trường Moore xem xét nghiêm túc vào những năm 1944–1946 trong các kế hoạch của họ cho những máy tính số *điện tử* đầu tiên, nhưng họ nhận thấy rằng mạch điện dấu phẩy động khó hiện thực hóa bằng đèn điện tử hơn nhiều so với bằng rơ-le. Nhóm nghiên cứu nhận ra rằng việc căn chỉnh tỷ lệ (scaling) là một vấn đề trong lập trình; nhưng họ biết rằng nó chỉ là một phần rất nhỏ trong tổng thể công việc lập trình vào thời bấy giờ. Quả thực, việc căn chỉnh tỷ lệ dấu phẩy tĩnh một cách tường minh dường như rất xứng đáng với thời gian và công sức bỏ ra, bởi lẽ nó có xu hướng giúp các lập trình viên

<!-- [Vol. 2 | Book Page 226 | PDF Page 238] -->

luôn ý thức được độ chính xác số học mà họ đang nhận được. Hơn nữa, các nhà thiết kế máy lập luận rằng biểu diễn dấu phẩy động sẽ tiêu tốn không gian bộ nhớ quý giá, vì phải lưu trữ các số mũ; và họ lưu ý rằng phần cứng dấu phẩy động không dễ dàng thích ứng với các tính toán độ chính xác bội. [Xem *Collected Works* **5** của von Neumann (New York: Macmillan, 1963), 43, 73–74.] Tất nhiên, vào thời điểm đó, họ đang thiết kế chiếc máy tính chương trình lưu trữ đầu tiên và chiếc máy tính điện tử thứ hai, và sự lựa chọn của họ buộc phải là số học dấu phẩy tĩnh *hoặc* dấu phẩy động, chứ không phải cả hai. Họ đã dự tính trước việc viết mã cho các chương trình con nhị phân dấu phẩy động, và trên thực tế các lệnh "dịch trái" và "dịch phải" đã được đưa vào thiết kế của họ chủ yếu là để làm cho những thường trình như vậy hiệu quả hơn. Cỗ máy đầu tiên có cả hai loại số học trong phần cứng của nó dường như là một máy tính được phát triển tại Công ty General Electric [xem *Proc. 2nd Symp. Large-Scale Digital Calculating Machinery* (Cambridge, Mass.: Harvard University Press, 1951), 65–69].

Các chương trình con và hệ thống thông dịch dấu phẩy động cho những cỗ máy thời kỳ đầu đã được viết mã bởi D. J. Wheeler và những người khác, và ấn phẩm đầu tiên công bố các thường trình như vậy là trong cuốn *The Preparation of Programs for an Electronic Digital Computer* của Wilkes, Wheeler và Gill (Reading, Mass.: Addison–Wesley, 1951), các chương trình con A1–A11, trang 35–37 và 105–117. Thật thú vị khi lưu ý rằng các chương trình con *thập phân* dấu phẩy động được mô tả ở đây, mặc dù một máy tính nhị phân đang được sử dụng; nói cách khác, các con số được biểu diễn dưới dạng $10^e f$, chứ không phải $2^e f$, và do đó các thao tác dịch tỷ lệ đòi hỏi phép nhân hoặc phép chia cho 10. Trên chiếc máy cụ thể này, việc dịch tỷ lệ thập phân như vậy gần như dễ dàng ngang với phép dịch bit, và cách tiếp cận thập phân đã làm đơn giản hóa rất nhiều các phép chuyển đổi nhập/xuất.

Hầu hết các tài liệu tham khảo đã công bố về chi tiết của các thường trình số học dấu phẩy động đều nằm rải rác trong các bản ghi nhớ kỹ thuật được phân phối bởi nhiều nhà sản xuất máy tính khác nhau, nhưng thỉnh thoảng cũng có sự xuất hiện của các thường trình này trong các tài liệu công khai. Bên cạnh tài liệu tham khảo ở trên, những tài liệu sau đây có giá trị lịch sử đáng quan tâm: R. H. Stark và D. B. MacMillan, *Math. Comp.* **5** (1951), 86–92, nơi mô tả một chương trình cắm dây trên bảng mạch (plugboard-wired); D. McCracken, *Digital Computer Programming* (New York: Wiley, 1957), 121–131; J. W. Carr III, *CACM* **2**, 5 (May 1959), 10–15; W. G. Wadey, *JACM* **7** (1960), 129–139; D. E. Knuth, *JACM* **8** (1961), 119–128; O. Kesner, *CACM* **5** (1962), 269–271; F. P. Brooks và K. E. Iverson, *Automatic Data Processing* (New York: Wiley, 1963), 184–199. Để xem thảo luận về số học dấu phẩy động dưới góc nhìn của một nhà thiết kế máy tính, hãy xem "Floating point operation" của S. G. Campbell, trong cuốn *Planning a Computer System*, do W. Buchholz biên tập (New York: McGraw–Hill, 1962), 92–121; A. Padegs, *IBM Systems J.* **7** (1968), 22–29. Các tài liệu tham khảo bổ sung, bàn chủ yếu về độ chính xác của các phương pháp dấu phẩy động, được cho trong Mục 4.2.2.

Một sự thay đổi mang tính cách mạng trong phần cứng dấu phẩy động đã diễn ra khi hầu hết các nhà sản xuất bắt đầu áp dụng Tiêu chuẩn ANSI/IEEE 754 vào cuối những năm 1980. Các tài liệu tham khảo liên quan là: *IEEE Micro* **4** (1984), 86–100; W. J. Cody, *Comp. Sci. and Statistics: Symp. on the Interface* **15** (1983), 133–139; W. M. Kahan, *Mini/Micro West-83 Conf. Record* (1983), Paper 16/1; D. Goldberg, *Computing Surveys* **23** (1991), 5–48, 413; W. J. Cody và J. T. Coonen, *ACM Trans. Math. Software* **19** (1993), 443–451.

<!-- [Vol. 2 | Book Page 227 | PDF Page 239] -->

> *Máy tính `MMIX`, vốn sẽ thay thế `MIX` trong ấn bản tiếp theo của bộ sách này, lẽ tự nhiên sẽ tuân thủ tiêu chuẩn mới.*

### BÀI TẬP

**1.** $[10]$ Số Avogadro và hằng số Planck (3) sẽ được biểu diễn như thế nào trong ký pháp dấu phẩy động cơ số 100, quá 50, bốn chữ số? (Đây sẽ là biểu diễn được sử dụng bởi `MIX`, như trong (4), khi kích thước byte là 100.)

**2.** $[12]$ Giả sử rằng số mũ $e$ bị ràng buộc phải nằm trong phạm vi $0 \le e \le E$; các giá trị dương lớn nhất và nhỏ nhất có thể được viết dưới dạng các số dấu phẩy động cơ số $b$, quá $q$, $p$ chữ số là bao nhiêu? Các giá trị dương lớn nhất và nhỏ nhất có thể được viết dưới dạng các số dấu phẩy động *đã chuẩn hóa* với các đặc tả này là bao nhiêu?

**3.** $[11]$ (K. Zuse, 1936.) Hãy chỉ ra rằng nếu ta đang sử dụng số học nhị phân dấu phẩy động chuẩn hóa, có một cách để tăng nhẹ độ chính xác mà không làm tốn thêm không gian bộ nhớ: Một phần phân số $p$-bit có thể được biểu diễn chỉ bằng $p - 1$ vị trí bit của một từ máy tính, nếu phạm vi các giá trị số mũ bị giảm đi một chút xíu.

**4.** $[16]$ Giả sử rằng $b = 10$, $p = 8$. Thuật toán A cho kết quả gì đối với $(50, +.98765432) \oplus (49, +.33333333)$? Đối với $(53, -.99987654) \oplus (54, +.10000000)$? Đối với $(45, -.50000001) \oplus (54, +.10000000)$?

**5.** $[24]$ Ta nói rằng $x \sim y$ (đối với một cơ số $b$ cho trước) nếu $x$ và $y$ là các số thực thỏa mãn các điều kiện sau đây:

$$\begin{aligned}
\lfloor x/b \rfloor &= \lfloor y/b \rfloor; \\
x \bmod b = 0 &\iff y \bmod b = 0; \\
0 < x \bmod b < \tfrac{1}{2} b &\iff 0 < y \bmod b < \tfrac{1}{2} b; \\
x \bmod b = \tfrac{1}{2} b &\iff y \bmod b = \tfrac{1}{2} b; \\
\tfrac{1}{2} b < x \bmod b < b &\iff \tfrac{1}{2} b < y \bmod b < b.
\end{aligned}$$

Hãy chứng minh rằng nếu $f_v$ được thay bằng $b^{-p-2} F_v$ ở giữa bước A5 và bước A6 của Thuật toán A, trong đó $F_v \sim b^{p+2} f_v$, thì kết quả của thuật toán đó sẽ không thay đổi. (Nếu $F_v$ là một số nguyên và $b$ chẵn, thao tác này về bản chất chặt cụt $f_v$ xuống còn $p + 2$ vị trí trong khi vẫn ghi nhớ liệu có bất kỳ chữ số khác không nào đã bị lược bỏ hay không, nhờ đó tối thiểu hóa chiều dài thanh ghi cần thiết cho phép cộng ở bước A6.)

**6.** $[20]$ Nếu kết quả của một lệnh `FADD` bằng không, dấu của rA sẽ là gì, theo các định nghĩa về bộ phận gắn thêm dấu phẩy động của `MIX` được cho trong mục này?

**7.** $[27]$ Hãy thảo luận về số học dấu phẩy động sử dụng ký pháp tam phân cân bằng.

**8.** $[20]$ Hãy đưa ra các ví dụ về các số thập phân dấu phẩy động tám chữ số đã chuẩn hóa $u$ và $v$ mà phép cộng của chúng dẫn đến (a) tràn mũ dưới, (b) tràn mũ trên, giả sử rằng các số mũ phải thỏa mãn $0 \le e < 100$.

**9.** $[M24]$ (W. M. Kahan.) Giả sử rằng việc xảy ra tràn mũ dưới làm cho kết quả bị thay thế bằng số không, mà không có chỉ báo lỗi nào được đưa ra. Sử dụng các số thập phân dấu phẩy động quá không (excess zero), tám chữ số với $e$ nằm trong phạm vi $-50 \le e < 50$, hãy tìm các giá trị dương của $a$, $b$, $c$, $d$ và $y$ sao cho (11) nghiệm đúng.

**10.** $[12]$ Hãy đưa ra một ví dụ về các số thập phân dấu phẩy động tám chữ số đã chuẩn hóa $u$ và $v$ mà hiện tượng tràn do làm tròn xảy ra trong phép cộng.

**11.** $[M20]$ Hãy đưa ra một ví dụ về các số thập phân dấu phẩy động tám chữ số, quá 50, đã chuẩn hóa $u$ và $v$ mà hiện tượng tràn do làm tròn xảy ra trong phép nhân.

<!-- [Vol. 2 | Book Page 228 | PDF Page 240] -->

**12.** $[M25]$ Hãy chứng minh rằng tràn do làm tròn không thể xảy ra trong pha chuẩn hóa của phép chia dấu phẩy động.

**13.** $[30]$ Khi thực hiện "số học khoảng" (interval arithmetic) ta không muốn làm tròn kết quả của một phép tính dấu phẩy động; thay vào đó ta muốn cài đặt những phép toán như $\mathbin{\triangledown}$ và $\mathbin{\vartriangle}$, vốn đưa ra các cận biểu diễn được chặt nhất có thể cho tổng thực sự:

$$u \mathbin{\triangledown} v \le u + v \le u \mathbin{\vartriangle} v.$$

Các thuật toán của mục này cần được sửa đổi như thế nào cho một mục đích như vậy?

**14.** $[25]$ Hãy viết một chương trình con `MIX` bắt đầu với một số dấu phẩy động tùy ý trong thanh ghi A, không nhất thiết đã chuẩn hóa, và chuyển đổi nó thành số nguyên dấu phẩy tĩnh gần nhất (hoặc xác định rằng số đó có giá trị tuyệt đối quá lớn khiến cho việc chuyển đổi như vậy là không thể).

**► 15.** $[28]$ Hãy viết một chương trình con `MIX`, được sử dụng kết hợp với các chương trình con khác của mục này, để tính $u \mathbin{\text{mod\kern-.8em}\bigcirc} 1$, cụ thể là $u - \lfloor u \rfloor$ được làm tròn tới số dấu phẩy động gần nhất, khi biết một số dấu phẩy động $u$. Hãy chú ý rằng khi $u$ là một số âm rất nhỏ, $u \mathbin{\text{mod\kern-.8em}\bigcirc} 1$ phải được làm tròn sao cho kết quả bằng đơn vị ($1$) (mặc dù $u \bmod 1$ đã được định nghĩa là luôn *nhỏ hơn* đơn vị, xét như một số thực).

**16.** $[HM21]$ (Robert L. Smith.) Hãy thiết kế một thuật toán để tính phần thực và phần ảo của số phức $(a + bi)/(c + di)$, khi biết các giá trị thực dấu phẩy động $a$, $b$, $c$ và $d$. Hãy tránh việc tính $c^2 + d^2$, vì nó sẽ gây ra tràn dấu phẩy động ngay cả khi $|c|$ hoặc $|d|$ mới xấp xỉ bằng căn bậc hai của giá trị dấu phẩy động lớn nhất cho phép.

**17.** $[40]$ (John Cocke.) Hãy khám phá ý tưởng mở rộng phạm vi của các số dấu phẩy động bằng cách định nghĩa một biểu diễn một từ máy trong đó độ chính xác của phần phân số giảm xuống khi độ lớn của số mũ tăng lên.

**18.** $[25]$ Xét một máy tính nhị phân với các từ máy 36-bit, trên đó các số nhị phân dấu phẩy động dương được biểu diễn dưới dạng $(0 e_1 e_2 \dots e_8 f_1 f_2 \dots f_{27})_2$; ở đây $(e_1 e_2 \dots e_8)_2$ là một số mũ quá $(10000000)_2$ và $(f_1 f_2 \dots f_{27})_2$ là một phân số 27-bit. Các số dấu phẩy động âm được biểu diễn bởi *phần bù hai* của biểu diễn dương tương ứng (xem Mục 4.1). Như vậy, $1.5$ là $201|600000000$ trong ký pháp bát phân, trong khi $-1.5$ là $576|200000000$; các biểu diễn bát phân của $1.0$ và $-1.0$ lần lượt là $201|400000000$ và $576|400000000$. (Một vạch thẳng đứng được dùng ở đây để chỉ ranh giới giữa số mũ và phân số.) Lưu ý rằng bit $f_1$ của một số dương đã chuẩn hóa luôn bằng 1, trong khi nó hầu như luôn bằng không đối với các số âm; những trường hợp ngoại lệ là các biểu diễn của $-2^k$.

Giả sử rằng kết quả chính xác của một phép toán dấu phẩy động có mã bát phân là $572|740000000|01$; phân số 33-bit (âm) này phải được chuẩn hóa và làm tròn về 27 bit. Nếu ta dịch trái cho đến khi bit phân số đầu tiên bằng không, ta nhận được $576|000000000|20$, nhưng giá trị này làm tròn thành giá trị không hợp lệ $576|000000000$; ta đã chuẩn hóa quá mức (over-normalized), vì đáp số đúng là $575|400000000$. Mặt khác, nếu ta bắt đầu (trong một bài toán khác) với giá trị $572|740000000|05$ và dừng lại trước khi chuẩn hóa quá mức nó, ta nhận được $575|400000000|50$, làm tròn thành số chưa chuẩn hóa $575|400000001$; việc chuẩn hóa tiếp theo mang lại $576|000000002$ trong khi đáp số đúng là $576|000000001$.

Hãy đưa ra một quy tắc làm tròn đơn giản, đúng đắn giúp giải quyết tình thế tiến thoái lưỡng nan này trên một cỗ máy như vậy (mà không từ bỏ ký pháp bù hai).

**19.** $[24]$ Thời gian chạy cho chương trình con `FADD` trong Chương trình A là bao nhiêu, tính theo các đặc trưng liên quan của dữ liệu? Thời gian chạy lớn nhất, xét trên mọi đầu vào không gây ra tràn mũ trên hoặc tràn mũ dưới, là bao nhiêu?
