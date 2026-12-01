<!-- [Vol. 2 | Book Page 246 | PDF Page 258] -->

## \*4.2.3. Tính toán độ chính xác kép

Cho đến nay chúng ta đã xem xét số học dấu phẩy động "độ chính xác đơn" (single-precision), về bản chất có nghĩa là các giá trị dấu phẩy động mà ta xử lý có thể được lưu trữ trong một từ máy đơn lẻ. Khi số học dấu phẩy động độ chính xác đơn không mang lại đủ độ chính xác cho một ứng dụng cho trước, độ chính xác có thể được tăng lên bằng những kỹ thuật lập trình thích hợp sử dụng hai hoặc nhiều từ bộ nhớ để biểu diễn mỗi con số.

Mặc dù chúng ta sẽ thảo luận câu hỏi tổng quát về các tính toán độ chính xác cao trong Mục 4.3, việc đưa ra một cuộc thảo luận riêng về độ chính xác kép (double-precision) tại đây là hoàn toàn thích hợp. Có những kỹ thuật đặc biệt áp dụng được cho độ chính xác kép nhưng lại tương đối không phù hợp cho các độ chính xác cao hơn; hơn nữa bản thân độ chính xác kép tự nó đã là một chủ đề khá quan trọng, bởi đây là bước đầu tiên vượt ra ngoài độ chính xác đơn và có thể áp dụng cho nhiều bài toán không đòi hỏi độ chính xác cực cao.

> 🚧 *À, đoạn văn trên hoàn toàn đúng khi tác giả viết ấn bản đầu tiên của cuốn sách này vào những năm 1960. Nhưng máy tính đã tiến hóa theo một cách khiến cho những động lực cũ của dấu phẩy động độ chính xác kép phần lớn đã biến mất; do đó mục hiện tại chủ yếu mang ý nghĩa lịch sử. Trong ấn bản thứ tư dự kiến của bộ sách này, Mục 4.2.1 sẽ được đổi tên thành "Các tính toán chuẩn hóa" (Normalized Calculations), và Mục 4.2.3 hiện tại sẽ được thay thế bằng một cuộc thảo luận về "Các con số ngoại lệ" (Exceptional Numbers). Nội dung mới sẽ tập trung vào các khía cạnh đặc biệt của Tiêu chuẩn ANSI/IEEE 754: các số dưới chuẩn (denormal numbers), và cái gọi là các NaN dùng để biểu diễn các đại lượng vô hạn, không xác định, hoặc bất thường khác. (Xem các tài liệu tham khảo ở cuối Mục 4.2.1.) Trong lúc chờ đợi, chúng ta hãy nhìn lại lần cuối những ý tưởng cũ, để xem chúng vẫn còn có thể dạy cho chúng ta những bài học gì.*

Các phép tính độ chính xác kép hầu như luôn được yêu cầu cho số học dấu phẩy động hơn là dấu phẩy tĩnh, ngoại trừ có lẽ trong công việc thống kê nơi độ chính xác kép dấu phẩy tĩnh thường được dùng để tính tổng các bình phương và tích chéo; vì các phiên bản dấu phẩy tĩnh của số học độ chính xác kép đơn giản hơn các phiên bản dấu phẩy động, nên tại đây ta sẽ chỉ giới hạn cuộc thảo luận của mình ở loại sau.

Độ chính xác kép khá thường xuyên được mong muốn không chỉ để mở rộng độ chính xác của phần phân số của các số dấu phẩy động, mà còn để tăng phạm vi của phần mũ. Do đó trong mục này chúng ta sẽ làm việc với định dạng hai từ máy sau đây cho các số dấu phẩy động độ chính xác kép trong máy tính $\mathtt{MIX}$:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & e & e & f & f & f \\
\hline
\end{array}
\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
\phantom{\pm} & f & f & f & f & f \\
\hline
\end{array}\,. \tag{1}$$

Ở đây hai byte được dùng cho số mũ và tám byte được dùng cho phần phân số. Số mũ là "quá $b^2/2$" (excess $b^2/2$), trong đó $b$ là kích thước byte. Dấu sẽ xuất hiện ở từ máy có trọng số lớn nhất; sẽ rất thuận tiện nếu bỏ qua hoàn toàn dấu của từ máy kia.

Cuộc thảo luận của chúng ta về số học độ chính xác kép sẽ mang đậm tính hướng máy (machine-oriented), bởi vì chỉ bằng cách nghiên cứu những vấn đề liên quan đến việc viết mã cho các thường trình này thì một người mới có thể đánh giá đúng đắn chủ đề đó. Do vậy, việc nghiên cứu kỹ các chương trình $\mathtt{MIX}$ dưới đây là điều thiết yếu để hiểu được nội dung này.

<!-- [Vol. 2 | Book Page 247 | PDF Page 259] -->

Trong mục này chúng ta sẽ rời bỏ những mục tiêu lý tưởng về độ chính xác đã nêu ở hai mục trước; các thường trình độ chính xác kép của chúng ta sẽ *không* làm tròn kết quả của chúng, và đôi khi một chút sai số sẽ được phép len lỏi vào. Người dùng không dám đặt quá nhiều niềm tin vào các thường trình này. Đã có quá đủ lý do để vắt kiệt từng giọt độ chính xác có thể trong trường hợp độ chính xác đơn, nhưng giờ đây ta phải đối mặt với một tình huống khác: (a) Khối lượng lập trình bổ sung cần thiết để đảm bảo làm tròn độ chính xác kép thực sự trong mọi trường hợp là rất đáng kể; các thường trình chính xác hoàn toàn sẽ tiêu tốn, chẳng hạn, gấp đôi không gian và thêm một nửa thời gian chạy. Việc làm cho các thường trình độ chính xác đơn của chúng ta trở nên hoàn hảo là tương đối dễ dàng, nhưng độ chính xác kép đưa ta đến chỗ phải đối diện trực tiếp với những giới hạn của cỗ máy của mình. Một tình huống tương tự cũng xảy ra đối với các chương trình con dấu phẩy động khác; ta không thể kỳ vọng thường trình tính cosin sẽ tính chính xác $\operatorname{round}(\cos x)$ với mọi $x$, bởi điều đó hóa ra hầu như là bất khả thi. Thay vào đó, thường trình cosin nên cung cấp sai số tương đối tốt nhất mà nó có thể đạt được với tốc độ hợp lý, cho mọi giá trị hợp lý của $x$. Tất nhiên, người thiết kế thường trình nên cố gắng làm cho hàm được tính ra thỏa mãn các quy luật toán học đơn giản bất cứ khi nào có thể — ví dụ,

$$\operatorname{\text{◯}\mkern-14mu\scriptstyle\cos}(-x) = \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x; \qquad \bigl\lvert \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x \bigr\rvert \le 1; \qquad \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x \ge \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} y \text{ với } 0 \le x \le y < \pi.$$

(b) Số học độ chính xác đơn là "lương thực thiết yếu" mà bất kỳ ai muốn dùng số học dấu phẩy động đều phải sử dụng, nhưng độ chính xác kép thường dành cho những tình huống mà ở đó các kết quả sạch sẽ tinh tươm như vậy không còn quá quan trọng. Sự khác biệt giữa độ chính xác bảy chữ số và tám chữ số có thể dễ nhận thấy, nhưng ta hiếm khi bận tâm đến sự khác biệt giữa độ chính xác 15 chữ số và 16 chữ số. Độ chính xác kép thường được sử dụng nhất cho các bước trung gian trong quá trình tính toán các kết quả độ chính xác đơn; toàn bộ tiềm năng của nó không thực sự cần đến. (c) Sẽ rất bổ ích cho chúng ta khi phân tích các thủ tục này để xem chúng có thể thiếu chính xác đến mức nào, bởi lẽ chúng đại diện điển hình cho những kiểu đi đường tắt thường được áp dụng trong các thường trình độ chính xác đơn tồi (xem bài tập 7 và 8).

Bây giờ ta hãy xét các phép toán cộng và trừ dưới góc nhìn này. Phép trừ, tất nhiên, được chuyển thành phép cộng bằng cách đổi dấu của toán hạng thứ hai. Phép cộng được thực hiện bằng cách cộng riêng các nửa có trọng số nhỏ nhất và các nửa có trọng số lớn nhất lại với nhau, đồng thời lan truyền các "số nhớ" một cách thích hợp.

Tuy nhiên, có một khó khăn phát sinh, bởi vì ta đang thực hiện số học dấu-độ lớn: có khả năng khi cộng các nửa có trọng số nhỏ nhất ta lại nhận được dấu sai (cụ thể là khi dấu của hai toán hạng ngược nhau và nửa có trọng số nhỏ nhất của toán hạng nhỏ hơn lại lớn hơn nửa có trọng số nhỏ nhất của toán hạng lớn hơn). Giải pháp đơn giản nhất là đoán trước dấu đúng; vì vậy ở bước A2 của Thuật toán 4.2.1A bây giờ ta sẽ giả sử không chỉ $e_u \ge e_v$ mà còn cả $\lvert u \rvert \ge \lvert v \rvert$. Khi đó ta có thể chắc chắn rằng dấu cuối cùng sẽ là dấu của $u$. Về các phương diện khác, phép cộng độ chính xác kép rất giống với người anh em độ chính xác đơn của nó, ngoại trừ việc mọi thứ đều cần phải làm hai lần.

**Chương trình A** (*Cộng độ chính xác kép*). Chương trình con $\mathtt{DFADD}$ cộng một số dấu phẩy động độ chính xác kép $v$, có dạng (1), vào một số dấu phẩy động

<!-- [Vol. 2 | Book Page 248 | PDF Page 260] -->

độ chính xác kép $u$, giả sử rằng ban đầu $v$ nằm trong $\text{rAX}$ (hai thanh ghi A và X), và ban đầu $u$ được lưu trong hai ô nhớ $\mathtt{ACC}$ và $\mathtt{ACCX}$. Kết quả xuất hiện ở cả $\text{rAX}$ lẫn trong $(\mathtt{ACC}, \mathtt{ACCX})$. Chương trình con $\mathtt{DFSUB}$ lấy $u$ trừ đi $v$ dưới cùng các quy ước đó.

Cả hai toán hạng đầu vào đều được giả sử là đã chuẩn hóa, và kết quả được chuẩn hóa. Phần cuối của chương trình này là một thủ tục chuẩn hóa độ chính xác kép được sử dụng bởi các chương trình con khác của mục này. Bài tập 5 chỉ ra cách cải tiến chương trình một cách đáng kể.

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *01* | `ABS` | `EQU` | `1:5` | Định nghĩa trường cho giá trị tuyệt đối |
| *02* | `SIGN` | `EQU` | `0:0` | Định nghĩa trường cho dấu |
| *03* | `EXPD` | `EQU` | `1:2` | Trường số mũ độ chính xác kép |
| *04* | `DFSUB` | `STA` | `TEMP` | Trừ độ chính xác kép: |
| *05* | | `LDAN` | `TEMP` | Đổi dấu của $v$. |
| *06* | `DFADD` | `STJ` | `EXITDF` | Cộng độ chính xác kép: |
| *07* | | `CMPA` | `ACC(ABS)` | So sánh $\lvert v \rvert$ với $\lvert u \rvert$. |
| *08* | | `JG` | `1F` | |
| *09* | | `JL` | `2F` | |
| *10* | | `CMPX` | `ACCX(ABS)` | |
| *11* | | `JLE` | `2F` | |
| *12* | `1H` | `STA` | `ARG` | Nếu $\lvert v \rvert > \lvert u \rvert$, đổi chỗ $u \leftrightarrow v$. |
| *13* | | `STX` | `ARGX` | |
| *14* | | `LDA` | `ACC` | |
| *15* | | `LDX` | `ACCX` | |
| *16* | | `ENT1` | `ACC` | ($\mathtt{ACC}$ và $\mathtt{ACCX}$ nằm ở hai ô nhớ |
| *17* | | `MOVE` | `ARG(2)` | $\qquad$ liên tiếp nhau.) |
| *18* | `2H` | `STA` | `TEMP` | |
| *19* | | `LD1N` | `TEMP(EXPD)` | $\text{rI1} \leftarrow -e_v$. |
| *20* | | `LD2` | `ACC(EXPD)` | $\text{rI2} \leftarrow e_u$. |
| *21* | | `INC1` | `0,2` | $\text{rI1} \leftarrow e_u - e_v$. |
| *22* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *23* | | `SRAX` | `1,1` | Dịch tỷ lệ sang phải. |
| *24* | | `STA` | `ARG` | $0\ v_1\ v_2\ v_3\ v_4$ |
| *25* | | `STX` | `ARGX` | $\qquad\qquad\qquad v_5\ v_6\ v_7\ v_8\ v_9$ |
| *26* | | `STA` | `ARGX(SIGN)` | Lưu dấu thực của $v$ vào cả hai nửa. |
| *27* | | `LDA` | `ACC` | (Ta biết rằng $u$ mang dấu của kết quả.) |
| *28* | | `LDX` | `ACCX` | $\text{rAX} \leftarrow u$. |
| *29* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *30* | | `STA` | `ACC` | $u_1\ u_2\ u_3\ u_4\ u_5$ |
| *31* | | `SLAX` | `4` | |
| *32* | | `ENTX` | `1` | |
| *33* | | `STX` | `EXPO` | $\mathtt{EXPO} \leftarrow 1$ (xem bên dưới). |
| *34* | | `SRC` | `1` | $1\ u_5\ u_6\ u_7\ u_8$ |
| *35* | | `STA` | `1F(SIGN)` | Một mẹo nhỏ, xem giải thích trong bài. |
| *36* | | `ADD` | `ARGX(0:4)` | Cộng $0\ v_5\ v_6\ v_7\ v_8$. |
| *37* | | `SRAX` | `4` | |
| *38* | `1H` | `DECA` | `1` | Khôi phục lại từ số 1 đã chèn. (Dấu thay đổi) |
| *39* | | `ADD` | `ACC(0:4)` | Cộng các nửa có trọng số lớn nhất. |
| *40* | | `ADD` | `ARG` | (Không thể xảy ra tràn số) |

<!-- [Vol. 2 | Book Page 249 | PDF Page 261] -->

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *41* | `DNORM` | `JANZ` | `1F` | Thường trình chuẩn hóa: |
| *42* | | `JXNZ` | `1F` | $f_w$ trong $\text{rAX}$, $e_w = \mathtt{EXPO} + \text{rI2}$. |
| *43* | `DZERO` | `STA` | `ACC` | Nếu $f_w = 0$, đặt $e_w \leftarrow 0$. |
| *44* | | `JMP` | `9F` | |
| *45* | `2H` | `SLAX` | `1` | Chuẩn hóa sang trái. |
| *46* | | `DEC2` | `1` | |
| *47* | `1H` | `CMPA` | `=0=(1:1)` | Byte đầu tiên có bằng không? |
| *48* | | `JE` | `2B` | |
| *49* | | `SRAX` | `2` | (Bỏ qua bước làm tròn) |
| *50* | | `STA` | `ACC` | |
| *51* | | `LDA` | `EXPO` | Tính số mũ cuối cùng. |
| *52* | | `INCA` | `0,2` | |
| *53* | | `JAN` | `EXPUND` | Nó có âm không? |
| *54* | | `STA` | `ACC(EXPD)` | |
| *55* | | `CMPA` | `=1(3:3)=` | Nó có vượt quá hai byte không? |
| *56* | | `JL` | `8F` | |
| *57* | `EXPOVD` | `HLT` | `20` | |
| *58* | `EXPUND` | `HLT` | `10` | |
| *59* | `8H` | `LDA` | `ACC` | Đưa kết quả vào $\text{rA}$. |
| *60* | `9H` | `STX` | `ACCX` | |
| *61* | `EXITDF` | `JMP` | `*` | Thoát khỏi chương trình con. |
| *62* | `ARG` | `CON` | `0` | |
| *63* | `ARGX` | `CON` | `0` | |
| *64* | `ACC` | `CON` | `0` | Thanh ghi tích lũy dấu phẩy động |
| *65* | `ACCX` | `CON` | `0` | |
| *66* | `EXPO` | `CON` | `0` | Một phần của "số mũ thô" $\quad\blacksquare$ |

Khi các nửa có trọng số nhỏ nhất được cộng lại với nhau trong chương trình này, một chữ số "1" phụ thêm được chèn vào bên trái của từ máy vốn được biết là mang dấu đúng. Sau phép cộng, byte này có thể là 0, 1 hoặc 2, tùy thuộc vào hoàn cảnh, và cả ba trường hợp đều được xử lý đồng thời theo cách này. (Hãy so sánh cách này với phương pháp lấy phần bù khá cồng kềnh được sử dụng trong Chương trình 4.2.1A.)

Đáng lưu ý là thanh ghi A có thể bằng không sau khi lệnh ở dòng 40 được thực hiện; và, nhờ cách thức $\mathtt{MIX}$ định nghĩa dấu của một kết quả bằng không, thanh ghi tích lũy vẫn chứa dấu đúng sẽ được gắn vào kết quả nếu thanh ghi X khác không. Nếu hai dòng 39 và 40 bị đổi chỗ cho nhau, chương trình sẽ bị sai, mặc dù cả hai lệnh đều là "$\mathtt{ADD}$"!

Bây giờ ta hãy xét phép nhân độ chính xác kép. Tích có bốn thành phần, được biểu diễn sơ lược trong Hình 4. Vì ta chỉ cần tám byte ngoài cùng bên trái, nên sẽ rất thuận tiện nếu bỏ qua các chữ số nằm ở bên phải vạch thẳng đứng trong sơ đồ; cụ thể, ta thậm chí không cần tính tích của hai nửa có trọng số nhỏ nhất.

**Chương trình M** (*Nhân độ chính xác kép*). Các quy ước đầu vào và đầu ra cho chương trình con này giống hệt như đối với Chương trình A.

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *01* | `BYTE` | `EQU` | `1(4:4)` | Kích thước byte |
| *02* | `QQ` | `EQU` | `BYTE*BYTE/2` | Lượng quá (excess) của số mũ độ chính xác kép |

<!-- [Vol. 2 | Book Page 250 | PDF Page 262] -->

![Hình 4. Nhân độ chính xác kép của các phần phân số tám byte.](../../assets/vol2/fig4_double_precision_mult.png)

$$\begin{array}{r@{\;}c@{\;}r@{\;}l}
& u\ u\ u\ u\ u & u\ u\ u\ 0\ 0 &= u_m + \epsilon u_l \\
& v\ v\ v\ v\ v & v\ v\ v\ 0\ 0 &= v_m + \epsilon v_l \\
\cline{2-3}
\multicolumn{1}{r|}{} & x\ x\ x\ x\ x & x\ 0\ 0\ 0\ 0 &= \epsilon^2 u_l \times v_l \\
\multicolumn{1}{r|}{x\ x\ x\ x} & x\ \ \ x\ x\ x\ 0\ 0 & &= \epsilon u_m \times v_l \\
\multicolumn{1}{r|}{x\ x\ x\ x} & x\ \ \ x\ x\ x\ 0\ 0 & &= \epsilon u_l \times v_m \\
\multicolumn{1}{r|}{x\ x\ x\ x\ x\ \ \ \ x\ x\ x\ x} & x\phantom{\ \ \ x\ x\ x\ 0\ 0} & &= u_m \times v_m \\
\hline
\multicolumn{1}{r|}{w\ w\ w\ w\ w\ \ \ \ w\ w\ w\ w} & w\ \ \ w\ w\ w\ w\ w & w\ 0\ 0\ 0\ 0 &
\end{array}$$

**Hình 4.** Nhân độ chính xác kép của các phần phân số tám byte.

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *03* | `DFMUL` | `STJ` | `EXITDF` | Nhân độ chính xác kép: |
| *04* | | `STA` | `TEMP` | |
| *05* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *06* | | `STA` | `ARG` | $v_m$ |
| *07* | | `STX` | `ARGX` | $v_l$ |
| *08* | | `LDA` | `TEMP(EXPD)` | |
| *09* | | `ADD` | `ACC(EXPD)` | |
| *10* | | `STA` | `EXPO` | $\mathtt{EXPO} \leftarrow e_u + e_v$. |
| *11* | | `ENT2` | `-QQ` | $\text{rI2} \leftarrow -\mathtt{QQ}$. |
| *12* | | `LDA` | `ACC` | |
| *13* | | `LDX` | `ACCX` | |
| *14* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *15* | | `STA` | `ACC` | $u_m$ |
| *16* | | `STX` | `ACCX` | $u_l$ |
| *17* | | `MUL` | `ARGX` | $u_m \times v_l$ |
| *18* | | `STA` | `TEMP` | |
| *19* | | `LDA` | `ARG(ABS)` | |
| *20* | | `MUL` | `ACCX(ABS)` | $\lvert v_m \times u_l \rvert$ |
| *21* | | `SRA` | `1` | $0\ x\ x\ x\ x$ |
| *22* | | `ADD` | `TEMP(1:4)` | (Không thể xảy ra tràn số) |
| *23* | | `STA` | `TEMP` | |
| *24* | | `LDA` | `ARG` | |
| *25* | | `MUL` | `ACC` | $v_m \times u_m$ |
| *26* | | `STA` | `TEMP(SIGN)` | Lưu dấu thực của kết quả. |
| *27* | | `STA` | `ACC` | Bây giờ chuẩn bị cộng tất cả các |
| *28* | | `STX` | `ACCX` | $\qquad$ tích riêng lại với nhau. |
| *29* | | `LDA` | `ACCX(0:4)` | $0\ x\ x\ x\ x$ |
| *30* | | `ADD` | `TEMP` | (Không thể xảy ra tràn số) |
| *31* | | `SRAX` | `4` | |
| *32* | | `ADD` | `ACC` | (Không thể xảy ra tràn số) |
| *33* | | `JMP` | `DNORM` | Chuẩn hóa và thoát. $\quad\blacksquare$ |

Hãy chú ý cách xử lý dấu cẩn thận trong chương trình này, và cũng lưu ý sự kiện là phạm vi của các số mũ khiến ta không thể tính số mũ cuối cùng bằng một thanh ghi chỉ số. Chương trình M có lẽ hơi quá cẩu thả về độ chính xác, vì nó chỉ sử dụng thông tin ở bên trái vạch thẳng đứng trong Hình 4; điều này có thể làm cho byte có trọng số nhỏ nhất bị sai lệch tới 2 đơn vị. Có thể đạt được độ chính xác cao hơn một chút như được thảo luận trong bài tập 4.

<!-- [Vol. 2 | Book Page 251 | PDF Page 263] -->

Phép chia dấu phẩy động độ chính xác kép là thường trình khó nhất, hoặc ít nhất là viễn cảnh đáng sợ nhất mà chúng ta gặp phải từ đầu chương đến giờ. Thực ra, nó không quá phức tạp một khi ta đã thấy cách làm; ta hãy viết hai số cần chia dưới dạng $(u_m + \epsilon u_l)/(v_m + \epsilon v_l)$, trong đó $\epsilon$ là nghịch đảo của kích thước từ máy của máy tính, và trong đó $v_m$ được giả sử là đã chuẩn hóa. Phân số này bây giờ có thể được khai triển như sau:

$$\begin{aligned}
\frac{u_m + \epsilon u_l}{v_m + \epsilon v_l} &= \frac{u_m + \epsilon u_l}{v_m} \left(\frac{1}{1 + \epsilon(v_l / v_m)}\right) \\
&= \frac{u_m + \epsilon u_l}{v_m} \left(1 - \epsilon\left(\frac{v_l}{v_m}\right) + \epsilon^2\left(\frac{v_l}{v_m}\right)^2 - \dots\right).
\end{aligned} \tag{2}$$

Vì $0 \le \lvert v_l \rvert < 1$ và $1/b \le \lvert v_m \rvert < 1$, ta có $\lvert v_l / v_m \rvert < b$, và sai số từ việc lược bỏ các số hạng chứa $\epsilon^2$ có thể được bỏ qua. Do đó phương pháp của chúng ta là tính $w_m + \epsilon w_l = (u_m + \epsilon u_l)/v_m$, rồi sau đó trừ đi $\epsilon$ lần $w_m v_l / v_m$ khỏi kết quả.

Trong chương trình dưới đây, các dòng 27–32 thực hiện nửa dưới của một phép cộng độ chính xác kép, sử dụng một phương pháp khác để ép dấu thích hợp như một phương án thay thế cho mẹo của Chương trình A.

**Chương trình D** (*Chia độ chính xác kép*). Chương trình này tuân thủ cùng các quy ước như Chương trình A và M.

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *01* | `DFDIV` | `STJ` | `EXITDF` | Chia độ chính xác kép: |
| *02* | | `JOV` | `OFLO` | Đảm bảo rằng chốt tràn đang tắt. |
| *03* | | `STA` | `TEMP` | |
| *04* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *05* | | `STA` | `ARG` | $v_m$ |
| *06* | | `STX` | `ARGX` | $v_l$ |
| *07* | | `LDA` | `ACC(EXPD)` | |
| *08* | | `SUB` | `TEMP(EXPD)` | |
| *09* | | `STA` | `EXPO` | $\mathtt{EXPO} \leftarrow e_u - e_v$. |
| *10* | | `ENT2` | `QQ+1` | $\text{rI2} \leftarrow \mathtt{QQ} + 1$. |
| *11* | | `LDA` | `ACC` | |
| *12* | | `LDX` | `ACCX` | |
| *13* | | `SLAX` | `2` | Loại bỏ số mũ. |
| *14* | | `SRAX` | `1` | (Xem Thuật toán 4.2.1M) |
| *15* | | `DIV` | `ARG` | Nếu tràn số, nó sẽ được phát hiện ở dưới. |
| *16* | | `STA` | `ACC` | $w_m$ |
| *17* | | `SLAX` | `5` | Sử dụng số dư trong phép chia tiếp theo. |
| *18* | | `DIV` | `ARG` | |
| *19* | | `STA` | `ACCX` | $\pm w_l$ |
| *20* | | `LDA` | `ARGX(1:4)` | |
| *21* | | `ENTX` | `0` | |
| *22* | | `DIV` | `ARG(ABS)` | $\text{rA} \leftarrow \lfloor \lvert b^4 v_l / v_m \rvert \rfloor / b^5$. |
| *23* | | `JOV` | `DVZROD` | Phép chia có gây tràn số không? |
| *24* | | `MUL` | `ACC(ABS)` | $\text{rAX} \leftarrow \lvert w_m v_l / b v_m \rvert$, xấp xỉ. |
| *25* | | `SRAX` | `4` | Nhân với $b$, và lưu |
| *26* | | `SLC` | `5` | $\qquad$ byte đầu tiên vào $\text{rX}$. |

<!-- [Vol. 2 | Book Page 252 | PDF Page 264] -->

| Dòng | Loc | OP | ADDRESS | Ghi chú |
|---:|:---|:---|:---|:---|
| *27* | | `SUB` | `ACCX(ABS)` | Trừ đi $\lvert w_l \rvert$. |
| *28* | | `DECA` | `1` | Ép dấu âm. |
| *29* | | `SUB` | `WM1` | |
| *30* | | `JOV` | `*+2` | Nếu không tràn, nhớ thêm một đơn vị |
| *31* | | `INCX` | `1` | $\qquad$ lên nửa trên. |
| *32* | | `SLC` | `5` | (Lúc này $\text{rA} \le 0$) |
| *33* | | `ADD` | `ACC(ABS)` | $\text{rA} \leftarrow \lvert w_m \rvert - \lvert \text{rA} \rvert$. |
| *34* | | `STA` | `ACC(ABS)` | (Lúc này $\text{rA} \ge 0$) |
| *35* | | `LDA` | `ACC` | $\text{rA} \leftarrow w_m$ với dấu đúng. |
| *36* | | `JMP` | `DNORM` | Chuẩn hóa và thoát. |
| *37* | `DVZROD` | `HLT` | `30` | Số chia chưa chuẩn hóa hoặc bằng không |
| *38* | `1H` | `EQU` | `1(1:1)` | |
| *39* | `WM1` | `CON` | `1B-1,BYTE-1(1:1)` | Kích thước từ máy trừ đi một $\quad\blacksquare$ |

Dưới đây là bảng thời gian tính toán trung bình xấp xỉ cho các chương trình con độ chính xác kép này, so sánh với các chương trình con độ chính xác đơn xuất hiện trong Mục 4.2.1:

| Phép toán | Độ chính xác đơn | Độ chính xác kép |
|:---|:---:|:---:|
| Cộng | $45.5u$ | $84u$ |
| Trừ | $49.5u$ | $88u$ |
| Nhân | $48u$ | $109u$ |
| Chia | $52u$ | $126.5u$ |

Để xem việc mở rộng các phương pháp của mục này sang phần phân số dấu phẩy động độ chính xác ba (triple-precision), hãy xem Y. Ikebe, *CACM* **8** (1965), 175–177.

## BÀI TẬP

**1.** [*16*] Hãy thử thực hiện kỹ thuật chia độ chính xác kép bằng tay, với $\epsilon = \frac{1}{1000}$, khi chia $180000$ cho $314159$. (Như vậy, đặt $(u_m, u_l) = (.180, .000)$ và $(v_m, v_l) = (.314, .159)$, rồi tìm thương bằng phương pháp được gợi ý trong bài ngay sau (2).)

**2.** [*20*] Có phải là một ý tưởng hay không nếu chèn lệnh "`ENTX 0`" vào giữa dòng 30 và dòng 31 của Chương trình M, nhằm ngăn không cho thông tin không mong muốn còn sót lại trong thanh ghi X can thiệp vào độ chính xác của kết quả?

**3.** [*M20*] Hãy giải thích tại sao tràn số không thể xảy ra trong Chương trình M.

**4.** [*22*] Chương trình M cần được thay đổi như thế nào để đạt được thêm độ chính xác, về cơ bản bằng cách dịch vạch thẳng đứng trong Hình 4 sang bên phải một vị trí? Hãy chỉ rõ mọi thay đổi cần thiết, và xác định sự chênh lệch về thời gian thực thi do những thay đổi này gây ra.

► **5.** [*24*] Chương trình A cần được thay đổi như thế nào để đạt được thêm độ chính xác, về cơ bản bằng cách làm việc với một thanh ghi tích lũy chín byte thay vì tám byte ở bên phải dấu cơ số? Hãy chỉ rõ mọi thay đổi cần thiết, và xác định sự chênh lệch về thời gian thực thi do những thay đổi này gây ra.

**6.** [*23*] Giả sử rằng các chương trình con độ chính xác kép của mục này và các chương trình con độ chính xác đơn của Mục 4.2.1 đang được sử dụng trong cùng một chương trình chính. Hãy viết một chương trình con chuyển đổi một số dấu phẩy động độ chính xác đơn sang dạng độ chính xác kép (1), và viết một chương trình con khác chuyển đổi một số dấu phẩy động

<!-- [Vol. 2 | Book Page 253 | PDF Page 265] -->

độ chính xác kép sang dạng độ chính xác đơn (báo cáo tràn mũ trên hoặc tràn mũ dưới nếu không thể chuyển đổi được).

► **7.** [*M30*] Hãy ước lượng độ chính xác của các chương trình con độ chính xác kép trong mục này, bằng cách tìm các cận $\delta_1$, $\delta_2$ và $\delta_3$ cho các sai số tương đối

$$\begin{gathered}
\bigl\lvert \bigl((u \oplus v) - (u + v)\bigr) / (u + v) \bigr\rvert\,, \qquad \bigl\lvert \bigl((u \otimes v) - (u \times v)\bigr) / (u \times v) \bigr\rvert\,, \\
\bigl\lvert \bigl((u \oslash v) - (u / v)\bigr) / (u / v) \bigr\rvert\,.
\end{gathered}$$

**8.** [*M28*] Hãy ước lượng độ chính xác của các chương trình con độ chính xác kép "cải tiến" ở bài tập 4 và 5, theo nghĩa của bài tập 7.

**9.** [*M42*] T. J. Dekker [*Numer. Math.* **18** (1971), 224–242] đã đề xuất một cách tiếp cận thay thế cho độ chính xác kép, hoàn toàn dựa trên các phép tính nhị phân dấu phẩy động độ chính xác đơn. Chẳng hạn, Định lý 4.2.2C phát biểu rằng $u + v = w + r$, trong đó $w = u \oplus v$ và $r = (u \ominus w) \oplus v$, nếu $\lvert u \rvert \ge \lvert v \rvert$ và cơ số là 2; ở đây $\lvert r \rvert \le \lvert w \rvert / 2^p$, nên cặp $(w, r)$ có thể được xem là một phiên bản độ chính xác kép của $u + v$. Để cộng hai cặp như vậy $(u, u') \oplus (v, v')$, trong đó $\lvert u' \rvert \le \lvert u \rvert / 2^p$ và $\lvert v' \rvert \le \lvert v \rvert / 2^p$ và $\lvert u \rvert \ge \lvert v \rvert$, Dekker gợi ý tính $u + v = w + r$ (chính xác), sau đó tính $s = (r \oplus v') \oplus u'$ (một phần dư xấp xỉ), và cuối cùng trả về giá trị $\bigl(w \oplus s,\, (w \ominus (w \oplus s)) \oplus s\bigr)$.

Hãy nghiên cứu độ chính xác và tính hiệu quả của cách tiếp cận này khi nó được sử dụng đệ quy để tạo ra các phép tính độ chính xác bốn (quadruple-precision).
