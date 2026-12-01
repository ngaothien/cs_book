<!-- [Vol. 4B | Book Page 217 | PDF Page 237] -->
<a id="page-217"></a>

được tìm thấy, bởi vì $5$ đứng sau $6$ theo thứ tự vòng; ta muốn xem xét $7$ trước $5$, thay vì quay lại thăm các mệnh đề đại khái là giống hệt nhau. Sau khi $6$ đã được chọn, $9$ được chèn vào bên trái, bởi vì danh sách canh của $\bar{9}$ trở nên khác rỗng. Sau khi quay lui, các biến $8, 7, 9, 6$ lần lượt được chèn vào bên trái khi chúng mất đi các giá trị bị ép buộc của mình.

![Fig. 82. The search tree that is implicitly traversed by Algorithm D, when that algorithm is applied to the eight unsatisfiable clauses R defined in (6).](../../assets/vol4b/fig_07_2_2_2_82_alg_d_search_tree.png)

> **Hình 82.** Cây tìm kiếm được duyệt ngầm định bởi Thuật toán D, khi thuật toán đó được áp dụng cho tám mệnh đề không thỏa mãn được $R$ định nghĩa trong (6). Các nút nhánh được gán nhãn bằng biến đang được kiểm tra; các nút lá được gán nhãn bằng một mệnh đề bị phát hiện là mâu thuẫn. Khi nút con bên phải của một nút nhánh là một nút lá, nhánh bên trái đã bị ép buộc bởi một mệnh đề đơn nguyên có điều kiện.

Thuật toán sau đây biểu diễn vòng hoạt động bằng cách cấp một trường $\texttt{NEXT}$ cho mỗi biến, với $x_{\texttt{NEXT}(k)}$ là phần tử kế tiếp của $x_k$. Vòng được truy cập thông qua các con trỏ "đầu" ("head") và "đuôi" ("tail") $h$ và $t$ ở bên trái và bên phải, với $h = \texttt{NEXT}(t)$. Tuy nhiên, nếu vòng rỗng thì $t = 0$, và $h$ không xác định.

**Thuật toán D** (*Thỏa mãn được bằng DPLL vòng*). Cho các mệnh đề khác rỗng $C_1 \land \dots \land C_m$ trên $n > 0$ biến Boole $x_1\dots x_n$, được biểu diễn bằng các cấu trúc dữ liệu lười và một vòng hoạt động như đã giải thích ở trên, thuật toán này tìm ra một nghiệm khi và chỉ khi các mệnh đề là thỏa mãn được. Nó ghi lại tiến trình hiện tại của mình trong một mảng $h_1\dots h_n$ gồm các chỉ số và một mảng $m_0\dots m_n$ gồm các "nước đi", mà ý nghĩa của chúng được giải thích bên dưới.
- **D1.** [Khởi tạo.] Đặt $m_0 \leftarrow d \leftarrow h \leftarrow t \leftarrow 0$, và thực hiện các bước sau với $k = n, n - 1, \dots, 1$: Đặt $x_k \leftarrow -1$ (biểu thị một giá trị chưa được đặt); nếu $W_{2k} \ne 0$ hoặc $W_{2k+1} \ne 0$, đặt $\texttt{NEXT}(k) \leftarrow h$, $h \leftarrow k$, và nếu $t = 0$ thì đặt luôn $t \leftarrow k$. Cuối cùng, nếu $t \ne 0$, khép kín vòng hoạt động bằng cách đặt $\texttt{NEXT}(t) \leftarrow h$.
- **D2.** [Thành công?] Kết thúc nếu $t = 0$ (tất cả các mệnh đề đều được thỏa mãn). Ngược lại đặt $k \leftarrow t$.
- **D3.** [Tìm kiếm các mệnh đề đơn vị.] Đặt $h \leftarrow \texttt{NEXT}(k)$ và sử dụng chương trình con trong bài tập 129 để tính $f \leftarrow [2h \text{ là một đơn vị}] + 2[2h + 1 \text{ là một đơn vị}]$. Nếu $f = 3$, chuyển sang D7. Nếu $f = 1$ hoặc $2$, đặt $m_{d+1} \leftarrow f + 3$, $t \leftarrow k$, và chuyển sang D5. Ngược lại, nếu $h \ne t$, đặt $k \leftarrow h$ và lặp lại bước này.
- **D4.** [Phân nhánh hai chiều.] Đặt $h \leftarrow \texttt{NEXT}(t)$ và $m_{d+1} \leftarrow [W_{2h} = 0 \text{ hoặc } W_{2h+1} \ne 0]$.
- **D5.** [Tiến lên.] Đặt $d \leftarrow d + 1$, $h_d \leftarrow k \leftarrow h$. Nếu $t = k$, đặt $t \leftarrow 0$; ngược lại xóa biến $k$ khỏi vòng bằng cách đặt $\texttt{NEXT}(t) \leftarrow h \leftarrow \texttt{NEXT}(k)$.
- **D6.** [Cập nhật danh sách canh.] Đặt $b \leftarrow (m_d + 1) \bmod 2$, $x_k \leftarrow b$, và xóa sạch danh sách canh của $\bar{x}_k$ (xem bài tập 130). Quay lại D2.

<!-- [Vol. 4B | Book Page 218 | PDF Page 238] -->
<a id="page-218"></a>

- **D7.** [Quay lui.] Đặt $t \leftarrow k$. Trong khi $m_d \ge 2$, đặt $k \leftarrow h_d$, $x_k \leftarrow -1$; nếu $W_{2k} \ne 0$ hoặc $W_{2k+1} \ne 0$, đặt $\texttt{NEXT}(k) \leftarrow h$, $h \leftarrow k$, $\texttt{NEXT}(t) \leftarrow h$; và đặt $d \leftarrow d - 1$.
- **D8.** [Thất bại?] Nếu $d > 0$, đặt $m_d \leftarrow 3 - m_d$, $k \leftarrow h_d$, và quay lại D6. Ngược lại kết thúc thuật toán (bởi vì các mệnh đề không thỏa mãn được). $\blacksquare$

Các mã nước đi của thuật toán này hơi khác một chút so với các mã trước đó:
- $m_j = 0$ có nghĩa là ta đang thử $x_{h_j} = 1$ và chưa thử $x_{h_j} = 0$.
- $m_j = 1$ có nghĩa là ta đang thử $x_{h_j} = 0$ và chưa thử $x_{h_j} = 1$.
- $m_j = 2$ có nghĩa là ta đang thử $x_{h_j} = 1$ sau khi $x_{h_j} = 0$ đã thất bại.
- $m_j = 3$ có nghĩa là ta đang thử $x_{h_j} = 0$ sau khi $x_{h_j} = 1$ đã thất bại.
- $m_j = 4$ có nghĩa là ta đang thử $x_{h_j} = 1$ bởi vì nó bị ép buộc bởi một mệnh đề đơn vị.
- $m_j = 5$ có nghĩa là ta đang thử $x_{h_j} = 0$ bởi vì nó bị ép buộc bởi một mệnh đề đơn vị.

Như trước đây, số lượng nút nhánh hai chiều trong cây tìm kiếm ngầm định bằng số lần mà $m_j$ được đặt bằng $0$ hoặc $1$.

#### So sánh các thuật toán.

Được rồi, chúng ta vừa thấy ba bộ giải SAT sơ khai. Chúng thực sự hoạt động tốt đến mức nào? Các số liệu thống kê hiệu năng chi tiết sẽ được đưa ra ở phần sau của mục này, sau khi ta đã nghiên cứu thêm một vài thuật toán nữa. Nhưng một nghiên cứu định lượng ngắn gọn về các Thuật toán A, B, và D ngay bây giờ sẽ cung cấp cho ta một số dữ kiện cụ thể để hiệu chỉnh kỳ vọng của mình trước khi đi tiếp.

Hãy xét, chẳng hạn, $\textit{langford}(n)$, bài toán các cặp Langford. Bài toán này là điển hình cho các thực thể SAT mà trong đó nhiều mệnh đề đơn vị nảy sinh trong quá trình tính toán. Ví dụ, khi Thuật toán D được áp dụng cho $\textit{langford}(5)$, nó đạt đến một giai đoạn mà các mã nước đi là

$$m_1 m_2\dots m_d \;=\; 1255555555555555114545545, \tag{60}$$

cho thấy chỉ có bốn nhánh hai chiều (các số $1$ và số $2$) giữa một biển các nước đi bắt buộc (các số $4$ và số $5$). Do đó ta kỳ vọng Thuật toán D sẽ vượt trội hơn các Thuật toán A và B, vốn không tận dụng được các mệnh đề đơn vị.

Quả đúng như vậy, Thuật toán D chiến thắng (một chút), ngay cả trên một ví dụ nhỏ như $\textit{langford}(5)$, có 213 mệnh đề, 480 ô, 28 biến. Các số liệu thống kê chi tiết là

$$\begin{array}{ll}
\text{Thuật toán A:} & 5379 + 108952\text{ mem, } 10552\text{ byte, } 705\text{ nút.} \\
\text{Thuật toán B:} & 1206 + 30789\text{ mem, } 4320\text{ byte, } 771\text{ nút.} \\
\text{Thuật toán D:} & 1417 + 28372\text{ mem, } 4589\text{ byte, } 11\text{ nút.}
\end{array}$$

(Ở đây "$5379 + 108952\text{ mem}$" có nghĩa là 5379 lần truy cập bộ nhớ đã được thực hiện trong khi khởi tạo các cấu trúc dữ liệu trước khi thuật toán bắt đầu; sau đó bản thân thuật toán đã truy cập các octabyte bộ nhớ 108,952 lần.) Hãy lưu ý rằng Thuật toán B nhanh hơn gấp ba lần so với Thuật toán A trong ví dụ này, mặc dù nó thực hiện 771 lần phân nhánh hai chiều thay vì 705. Thuật toán A cần ít nút hơn, bởi vì nó nhận biết các literal thuần; nhưng Thuật toán B làm việc ít hơn rất nhiều tại mỗi nút. Mặt khác, Thuật toán D làm việc rất vất vả tại mỗi nút, nhưng vẫn vượt lên dẫn đầu bởi vì các lựa chọn ra quyết định của nó làm giảm việc tìm kiếm xuống chỉ còn một vài nút.

<!-- [Vol. 4B | Book Page 219 | PDF Page 239] -->
<a id="page-219"></a>

Những sự khác biệt này trở nên ấn tượng hơn khi ta xét các bài toán lớn hơn. Chẳng hạn, $\textit{langford}(9)$ có 1722 mệnh đề, 3702 ô, 104 biến, và ta tìm thấy

$$\begin{array}{ll}
\text{Thuật toán A:} & 332.0\text{ megamem, } 77216\text{ byte, } 1{,}405{,}230\text{ nút.} \\
\text{Thuật toán B:} & 53.4\text{ megamem, } 31104\text{ byte, } 1{,}654{,}352\text{ nút.} \\
\text{Thuật toán D:} & 23.4\text{ megamem, } 32057\text{ byte, } 6093\text{ nút.}
\end{array}$$

Và với 5875 mệnh đề, 12356 ô, 228 biến của $\textit{langford}(13)$, các kết quả là

$$\begin{array}{ll}
\text{Thuật toán A:} & 2699.1\text{ gigamem, } 253.9\text{ kilobyte, } 8.7\text{ giganút.} \\
\text{Thuật toán B:} & 305.2\text{ gigamem, } 101.9\text{ kilobyte, } 10.6\text{ giganút.} \\
\text{Thuật toán D:} & 71.7\text{ gigamem, } 104.0\text{ kilobyte, } 14.0\text{ meganút.}
\end{array}$$

Các nhà toán học hẳn sẽ nhớ lại rằng, ở đầu Chương 7, chúng ta đã sử dụng lập luận sơ cấp để chứng minh tính không thỏa mãn được của $\textit{langford}(4k + 1)$ với mọi $k$. Hiển nhiên các bộ giải SAT gặp rất nhiều khó khăn khi khám phá ra sự kiện này, ngay cả khi $k$ khá nhỏ. Chúng ta đang sử dụng bài toán đó ở đây như một phép thử chuẩn (benchmark test), chứ không phải vì chúng ta khuyến nghị thay thế toán học bằng vét cạn! Tính không thỏa mãn được của nó thực ra lại nâng cao tính hữu dụng của nó với tư cách là một phép thử chuẩn, bởi vì các thuật toán cho bài toán thỏa mãn dễ được so sánh với nhau hơn đối với các thực thể không thỏa mãn được: Những biến động cực đoan về hiệu năng thường xảy ra khi các mệnh đề thỏa mãn được, bởi vì các nghiệm có thể được tìm thấy hoàn toàn nhờ may mắn. Tuy vậy, ta cũng có thể xem điều gì sẽ xảy ra khi ba thuật toán của chúng ta được thả vào bài toán thỏa mãn được $\textit{langford}(16)$, vốn hóa ra lại "dễ như ăn kẹo." 11494 mệnh đề, 23948 ô, và 352 biến của nó dẫn đến các số liệu thống kê

$$\begin{array}{ll}
\text{Thuật toán A:} & 11262.6\text{ megamem, } 489.2\text{ kilobyte, } 28.8\text{ meganút.} \\
\text{Thuật toán B:} & 932.1\text{ megamem, } 196.2\text{ kilobyte, } 40.9\text{ meganút.} \\
\text{Thuật toán D:} & 4.9\text{ megamem, } 199.4\text{ kilobyte, } 167\text{ nút.}
\end{array}$$

Thuật toán D chắc chắn là ứng viên được yêu thích nhất của chúng ta tính đến lúc này, dựa trên dữ liệu *langford*. Nhưng nó còn lâu mới là một liều thuốc vạn năng, bởi vì nó thua thảm hại trước Thuật toán B gọn nhẹ trên các bài toán khác. Ví dụ, 2779 mệnh đề không thỏa mãn được, 11662 ô, và 97 biến của $\textit{waerden}(3, 10; 97)$ mang lại

$$\begin{array}{ll}
\text{Thuật toán A:} & 150.9\text{ gigamem, } 212.8\text{ kilobyte, } 106.7114\text{ meganút.} \\
\text{Thuật toán B:} & 6.2\text{ gigamem, } 71.2\text{ kilobyte, } 106.7116\text{ meganút.} \\
\text{Thuật toán D:} & 1430.4\text{ gigamem, } 72.1\text{ kilobyte, } 102.7\text{ meganút.}
\end{array}$$

Và 2721 mệnh đề thỏa mãn được, 11418 ô, 96 biến của $\textit{waerden}(3, 10; 96)$ cho ta

$$\begin{array}{ll}
\text{Thuật toán A:} & 96.9\text{ megamem, } 208.3\text{ kilobyte, } 72.9\text{ kilonút.} \\
\text{Thuật toán B:} & 12.4\text{ megamem, } 69.8\text{ kilobyte, } 207.7\text{ kilonút.} \\
\text{Thuật toán D:} & 57962.8\text{ megamem, } 70.6\text{ kilobyte, } 4447.7\text{ kilonút.}
\end{array}$$

Trong những trường hợp như vậy, các mệnh đề đơn vị không làm giảm kích thước cây tìm kiếm được bao nhiêu, vì vậy ta không có lý do chính đáng gì để tiêu tốn quá nhiều thời gian tại mỗi nút.

#### \*Tăng tốc bằng cách làm việc vất vả hơn.

Các Thuật toán A, B, và D hoạt động ổn trên các bài toán nho nhỏ, nhưng chúng không thực sự đương đầu nổi với các thực thể lớn hơn của SAT đã nảy sinh trong các ví dụ của chúng ta. Những cải tiến đáng kể là hoàn toàn khả thi nếu ta sẵn sàng làm nhiều việc hơn và phát triển các thuật toán công phu hơn.

Các nhà toán học thường phấn đấu cho những phép chứng minh định lý đẹp đẽ, ngắn gọn, thanh lịch; và các nhà khoa học máy tính thường hướng tới những dãy bước

<!-- [Vol. 4B | Book Page 220 | PDF Page 240] -->
<a id="page-220"></a>

đẹp đẽ, ngắn gọn, thanh lịch mà bằng cách đó một bài toán có thể nhanh chóng được giải quyết. Nhưng một số định lý không có phép chứng minh ngắn gọn nào, và một số bài toán không thể được giải một cách hiệu quả bằng các chương trình ngắn.

Do đó, chúng ta hãy áp dụng một thái độ mới, ít nhất là tạm thời, bằng cách không ngần ngại quyết định tung thật nhiều mã nguồn vào bài toán SAT: Hãy nhìn vào những điểm nghẽn đang cản trở Thuật toán D trên các bài toán lớn, và hãy cố gắng thiết kế các phương pháp mới giúp hợp lý hóa các phép tính ngay cả khi chương trình thu được có thể lớn hơn gấp mười lần. Trong tiểu mục này, ta sẽ khảo sát một bộ giải SAT tiên tiến, Thuật toán L, có khả năng vượt trội hơn Thuật toán D hàng nhiều bậc độ lớn trên nhiều bài toán quan trọng. Thuật toán này không thể được mô tả chỉ trong vài dòng; nhưng nó thực sự bao gồm các thủ tục phối hợp với nhau mà từng thủ tục riêng lẻ đều đẹp đẽ, ngắn gọn, thanh lịch, và tự thân dễ hiểu.

Thành phần quan trọng đầu tiên của Thuật toán L là một cơ chế cải tiến dành cho lan truyền đơn vị (unit propagation). Thuật toán D chỉ cần vài dòng mã ở bước D3 để khám phá xem giá trị của một biến chưa biết có bị ép buộc bởi các phép gán trước đó hay không; nhưng cơ chế đó không đặc biệt nhanh, bởi vì nó dựa trên các suy diễn gián tiếp từ một cấu trúc dữ liệu lười. Ta có thể làm tốt hơn bằng cách sử dụng các cấu trúc dữ liệu "hăng hái" được thiết kế chuyên biệt để nhận biết các giá trị bị ép buộc một cách nhanh chóng, bởi vì việc lan truyền tốc độ cao các hệ quả của một giá trị vừa mới được khẳng định hóa ra lại cực kỳ quan trọng trong thực tế.

Một literal $l$ bị ép buộc phải đúng khi nó xuất hiện trong một mệnh đề $C$ mà các literal khác của nó đã trở thành sai, cụ thể là khi tập các literal hiện đang được gán $L$ đã rút gọn $C$ thành mệnh đề đơn vị $C|L = (l)$. Các mệnh đề đơn vị như vậy nảy sinh từ sự rút gọn của các mệnh đề nhị phân. Do đó Thuật toán L theo dõi các mệnh đề nhị phân $(u \lor v)$ có liên quan đến bài toán con hiện tại $F|L$. Thông tin này được lưu giữ trong cái gọi là "bảng bimp" $\texttt{BIMP}(l)$ cho mỗi literal $l$, vốn là một danh sách gồm các literal khác $l'$ mà tính đúng của chúng được suy ra từ tính đúng của $l$. Quả thực, thay vì chỉ đơn thuần đưa các mệnh đề nhị phân vào trong toàn bộ danh sách các mệnh đề đã cho như các Thuật toán A, B, và D vẫn làm, Thuật toán L lưu trữ trực tiếp các sự kiện có liên quan về $(u \lor v)$, theo một cách sẵn sàng để sử dụng ngay, bằng cách liệt kê $u$ trong $\texttt{BIMP}(\bar{v})$ và $v$ trong $\texttt{BIMP}(\bar{u})$. Mỗi bảng trong số $2n$ bảng $\texttt{BIMP}(l)$ được biểu diễn nội bộ dưới dạng một danh sách tuần tự có độ dài $\texttt{BSIZE}(l)$, với bộ nhớ được cấp phát động thông qua hệ thống bạn đồng hành (buddy system — xem bài tập 134).

Đến lượt mình, các mệnh đề nhị phân lại được sinh ra bởi các mệnh đề bậc ba. Để cho đơn giản, Thuật toán L giả sử rằng tất cả các mệnh đề đều có độ dài bằng 3 hoặc nhỏ hơn, bởi vì mọi thực thể của SAT tổng quát đều có thể dễ dàng được chuyển đổi sang dạng 3SAT (xem bài tập 28). Và để có tốc độ cao, Thuật toán L biểu diễn các mệnh đề bậc ba bằng các "bảng timp", tương tự như các bảng bimp: Mỗi literal $l$ có một danh sách tuần tự $\texttt{TIMP}(l)$ có độ dài $\texttt{TSIZE}(l)$, bao gồm các cặp $p_1 = (u_1, v_1)$, $p_2 = (u_2, v_2)$, $\dots$, sao cho tính đúng của $l$ kéo theo việc mỗi $(u_i \lor v_i)$ trở thành một mệnh đề nhị phân có liên quan. Nếu $(u \lor v \lor w)$ là một mệnh đề bậc ba, sẽ có ba cặp $p = (v, w)$, $p' = (w, u)$, và $p'' = (u, v)$, xuất hiện trong các danh sách tương ứng $\texttt{TIMP}(\bar{u})$, $\texttt{TIMP}(\bar{v})$, và $\texttt{TIMP}(\bar{w})$. Hơn nữa, ba cặp này được liên kết vòng với nhau, với

$$\texttt{LINK}(p) = p', \qquad \texttt{LINK}(p') = p'', \qquad \texttt{LINK}(p'') = p. \tag{61}$$

Bộ nhớ được cấp phát cho các bảng timp một lần cho mãi mãi, ngay khi các mệnh đề được nhập vào, bởi vì Thuật toán L không sinh thêm các mệnh đề bậc ba mới trong suốt quá trình tính toán của nó.

<!-- [Vol. 4B | Book Page 221 | PDF Page 241] -->
<a id="page-221"></a>

Tuy nhiên, từng cặp riêng lẻ $p$ được hoán đổi qua lại bên trong các bảng tuần tự này, sao cho các mệnh đề bậc ba hiện đang hoạt động có chứa $u$ luôn xuất hiện ở $\texttt{TSIZE}(\bar{u})$ vị trí đầu tiên đã được cấp phát cho $\texttt{TIMP}(\bar{u})$.

Ví dụ, ta hãy xét lại các mệnh đề bậc ba (9) của $\textit{waerden}(3, 3; 9)$. Ban đầu không có mệnh đề nhị phân nào, vì vậy tất cả các bảng $\texttt{BIMP}$ đều rỗng. Mỗi mệnh đề bậc ba xuất hiện trong ba bảng của $\texttt{TIMP}$. Ở mức 0 của cây tìm kiếm, ta có thể quyết định rằng $x_5 = 0$; khi đó $\texttt{TIMP}(5)$ cho ta biết rằng ta thu thêm được tám mệnh đề nhị phân, cụ thể là $\{13, 19, 28, 34, 37, 46, 67, 79\}$. Các mệnh đề nhị phân mới này được biểu diễn bởi mười sáu mục trong các bảng $\texttt{BIMP}$; chẳng hạn, $\texttt{BIMP}(\bar{3})$ bây giờ sẽ là $\{1, 4, 7\}$. Hơn nữa, ta sẽ muốn tất cả các cặp $\texttt{TIMP}$ có liên quan đến hoặc $5$ hoặc $\bar{5}$ trở nên không hoạt động, bởi vì các mệnh đề bậc ba chứa $5$ yếu hơn các mệnh đề nhị phân mới, và các mệnh đề bậc ba chứa $\bar{5}$ hiện đã được thỏa mãn. (Xem bài tập 136.)

Như trong (57) ở trên, ta sẽ giả sử rằng các biến của một công thức đã cho được đánh số từ $1$ đến $n$, và ta biểu diễn nội bộ các literal $k$ và $\bar{k}$ bằng các số $2k$ và $2k + 1$. Tuy nhiên, Thuật toán L đưa vào một nét mới lạ, bằng cách cho phép các biến có nhiều *cấp độ chân lý* (*degrees of truth*) khác nhau [xem M. Heule, M. Dufour, J. van Zwieten, và H. van Maaren, *LNCS* **3542** (2005), 345–359]: Ta nói rằng $x_k$ đúng ở cấp độ $D$ nếu $\texttt{VAL}[k] = D$, và sai ở cấp độ $D$ nếu $\texttt{VAL}[k] = D + 1$, trong đó $D$ là một số chẵn bất kỳ.

Cấp độ cao nhất có thể, thường là $2^{32} - 2$ bên trong máy tính, được gọi là $\texttt{RT}$ viết tắt của "chân lý thực sự" ("real truth"). Cấp độ cao tiếp theo, thường là $2^{32} - 4$, được gọi là $\texttt{NT}$ viết tắt của "gần chân lý" ("near truth"); và tiếp đến là $\texttt{PT} = 2^{32} - 6$, "tiền chân lý" ("proto truth"). Các cấp độ thấp hơn $\texttt{PT} - 2$, $\texttt{PT} - 4$, $\dots$, $2$ hóa ra cũng rất hữu ích. Một literal $l$ được gọi là *được cố định trong ngữ cảnh* $T$ khi và chỉ khi $\texttt{VAL}[\lvert l\rvert] \ge T$; nó được *cố định đúng* (*fixed true*) nếu ta có thêm $\texttt{VAL}[\lvert l\rvert] \,\&\, 1 = l \,\&\, 1$, và nó được *cố định sai* (*fixed false*) nếu phần bù $\bar{l}$ của nó được cố định đúng.

Giả sử, chẳng hạn, rằng $\texttt{VAL}[2] = \texttt{RT} + 1$ và $\texttt{VAL}[7] = \texttt{PT}$; do đó $x_2$ là "thực sự sai" trong khi $x_7$ là "tiền đúng." Khi đó literal '$7$', được biểu diễn nội bộ bởi $l = 14$, được cố định đúng trong ngữ cảnh $\texttt{PT}$, nhưng $l$ không được cố định trong các ngữ cảnh $\texttt{NT}$ hoặc $\texttt{RT}$. Literal '$\bar{2}$', được biểu diễn nội bộ bởi $l = 5$, được cố định đúng trong *mọi* ngữ cảnh.

Thuật toán L sử dụng một ngăn xếp tuần tự $R_0$, $R_1$, $\dots$, để ghi lại tên của các literal đã nhận giá trị. Kích thước ngăn xếp hiện tại, $E$, thỏa mãn $0 \le E \le n$. Với các cấu trúc dữ liệu đó, ta có thể sử dụng một thủ tục tìm kiếm theo chiều rộng đơn giản để lan truyền các hệ quả nhị phân của một literal $l$ trong ngữ cảnh $T$ ở tốc độ cao:

$$\begin{aligned}
&\text{Đặt } H \leftarrow E;\text{ tính đến } l; \\
&\text{trong khi } H < E,\text{ đặt } l \leftarrow R_H,\; H \leftarrow H + 1,\text{ và} \\
&\qquad\text{tính đến } l'\text{ với mọi } l'\text{ trong } \texttt{BIMP}(l).
\end{aligned} \tag{62}$$

Ở đây "tính đến $l$" có nghĩa là "nếu $l$ được cố định đúng trong ngữ cảnh $T$, không làm gì cả; nếu $l$ được cố định sai trong ngữ cảnh $T$, chuyển sang bước $\texttt{CONFLICT}$; ngược lại đặt $\texttt{VAL}[\lvert l\rvert] \leftarrow T + (l \,\&\, 1)$, $R_E \leftarrow l$, và $E \leftarrow E + 1$." Bước được gọi là $\texttt{CONFLICT}$ có thể thay đổi được.

Bảng $\texttt{BIMP}$ của một literal có thể phình to ra liên tục khi quá trình tính toán tiếp diễn. Nhưng ta có thể hoàn tác các hệ quả của những quyết định tồi chỉ đơn giản bằng cách đặt lại $\texttt{BSIZE}(l)$ về giá trị mà nó từng có trước khi những quyết định đó được đưa ra. Một biến đặc biệt $\texttt{ISTAMP}$ được tăng lên bất cứ khi nào ta bắt đầu một vòng ra quyết định mới, và mỗi

<!-- [Vol. 4B | Book Page 222 | PDF Page 242] -->
<a id="page-222"></a>

literal $l$ có con dấu riêng của nó là $\texttt{IST}(l)$. Bất cứ khi nào $\texttt{BSIZE}(l)$ chuẩn bị tăng lên, ta kiểm tra xem liệu $\texttt{IST}(l) = \texttt{ISTAMP}$ hay không. Nếu không, ta đặt

$$\texttt{IST}(l) \leftarrow \texttt{ISTAMP}, \quad \texttt{ISTACK}[I] \leftarrow \bigl(l, \texttt{BSIZE}(l)\bigr), \quad I \leftarrow I + 1. \tag{63}$$

Khi đó các mục nằm trên $\texttt{ISTACK}$ giúp ta dễ dàng hoàn nguyên (downdate) các bảng $\texttt{BIMP}$ khi quay lui. (Xem bước L13 trong thuật toán bên dưới.)

Bây giờ chúng ta đã sẵn sàng để xem xét các bước chi tiết của Thuật toán L, ngoại trừ việc cần phải giới thiệu thêm một thành viên nữa trong kho vũ khí các cấu trúc dữ liệu của nó: Có một mảng $\texttt{VAR}$, chứa một hoán vị của $\{1, \dots, n\}$, với $\texttt{VAR}[k] = x$ khi và chỉ khi $\texttt{INX}[x] = k$. Hơn nữa $\texttt{VAR}[k]$ là một "biến tự do" — không bị cố định trong ngữ cảnh $\texttt{RT}$ — khi và chỉ khi $0 \le k < N$. Cách thiết lập này giúp cho việc theo dõi các biến hiện đang tự do trở nên rất thuận tiện: Một biến trở nên cố định bằng cách hoán đổi nó về cuối danh sách tự do và giảm $N$ đi (xem bài tập 137); sau đó ta có thể giải phóng nó về sau chỉ đơn giản bằng cách tăng $N$ lên, mà không cần hoán đổi.

**Thuật toán L** (*Thỏa mãn được bằng DPLL với nhìn trước*). Cho các mệnh đề khác rỗng $C_1 \land \dots \land C_m$ có kích thước $\le 3$, trên $n > 0$ biến Boole $x_1\dots x_n$, thuật toán này tìm ra một nghiệm khi và chỉ khi các mệnh đề là thỏa mãn được. Họ các cấu trúc dữ liệu phối hợp của nó được thảo luận trong phần văn bản.
- **L1.** [Khởi tạo.] Ghi lại tất cả các mệnh đề nhị phân vào mảng $\texttt{BIMP}$ và tất cả các mệnh đề bậc ba vào mảng $\texttt{TIMP}$. Gọi $U$ là số lượng các biến phân biệt trong các mệnh đề đơn vị; kết thúc không thành công nếu có hai mệnh đề đơn vị mâu thuẫn với nhau, ngược lại ghi lại tất cả các literal đơn vị phân biệt vào $\texttt{FORCE}[k]$ với $0 \le k < U$. Đặt $\texttt{VAR}[k] \leftarrow k + 1$ và $\texttt{INX}[k + 1] \leftarrow k$ với $0 \le k < n$; và $d \leftarrow F \leftarrow I \leftarrow \texttt{ISTAMP} \leftarrow 0$. (Hãy nghĩ $d = \text{độ sâu}$, $F = \text{các biến đã cố định}$, $I = \text{kích thước }\texttt{ISTACK}$.)
- **L2.** [Nút mới.] Đặt $\texttt{BRANCH}[d] \leftarrow -1$. Nếu $U = 0$, gọi Thuật toán X bên dưới (thuật toán này nhìn trước để tìm các phép rút gọn và cũng thu thập dữ liệu về cách thực hiện nhánh tiếp theo). Kết thúc vui vẻ nếu Thuật toán X thấy tất cả các mệnh đề đều được thỏa mãn; chuyển sang L15 nếu Thuật toán X phát hiện ra một xung đột; chuyển sang L5 nếu $U > 0$.
- **L3.** [Chọn $l$.] Chọn một literal $l$ đáng mong muốn để phân nhánh (xem bài tập 168). Nếu $l = 0$, đặt $d \leftarrow d + 1$ và quay lại L2. Ngược lại đặt $\texttt{DEC}[d] \leftarrow l$, $\texttt{BACKF}[d] \leftarrow F$, $\texttt{BACKI}[d] \leftarrow I$, và $\texttt{BRANCH}[d] \leftarrow 0$.
- **L4.** [Thử $l$.] Đặt $U \leftarrow 1$, $\texttt{FORCE}[0] \leftarrow l$.
- **L5.** [Chấp nhận các gần chân lý.] Đặt $T \leftarrow \texttt{NT}$, $G \leftarrow E \leftarrow F$, $\texttt{ISTAMP} \leftarrow \texttt{ISTAMP} + 1$, và $\texttt{CONFLICT} \leftarrow \text{L11}$. Thực hiện thủ tục lan truyền nhị phân (62) cho $l \leftarrow \texttt{FORCE}[0]$, $\dots$, $l \leftarrow \texttt{FORCE}[U - 1]$; sau đó đặt $U \leftarrow 0$.
- **L6.** [Chọn một $L$ gần đúng.] (Tại thời điểm này các literal đã được đưa vào ngăn xếp $R_k$ là "thực sự đúng" với $0 \le k < G$, và "gần đúng" với $G \le k < E$. Ta muốn tất cả chúng đều thực sự đúng.) Nếu $G = E$, chuyển sang L10. Ngược lại đặt $L \leftarrow R_G$, $G \leftarrow G + 1$.
- **L7.** [Thăng cấp $L$ lên chân lý thực sự.] Đặt $X \leftarrow \lvert L\rvert$ và $\texttt{VAL}[X] \leftarrow \texttt{RT} + L \,\&\, 1$. Loại bỏ biến $X$ khỏi danh sách tự do và khỏi tất cả các cặp $\texttt{TIMP}$ (xem bài tập 137). Thực hiện bước L8 cho tất cả các cặp $(u, v)$ trong $\texttt{TIMP}(L)$, rồi quay lại L6.
- **L8.** [Xét $u \lor v$.] (Ta đã suy ra rằng $u$ hoặc $v$ phải đúng; có năm trường hợp xảy ra.) Nếu hoặc $u$ hoặc $v$ được cố định đúng (trong ngữ cảnh $T$, vốn bằng $\texttt{NT}$), không

<!-- [Vol. 4B | Book Page 223 | PDF Page 243] -->
<a id="page-223"></a>

  làm gì cả. Nếu cả $u$ lẫn $v$ đều được cố định sai, chuyển sang $\texttt{CONFLICT}$. Nếu $u$ được cố định sai nhưng $v$ chưa cố định, thực hiện (62) với $l \leftarrow v$. Nếu $v$ được cố định sai nhưng $u$ chưa cố định, thực hiện (62) với $l \leftarrow u$. Nếu cả $u$ lẫn $v$ đều chưa cố định, thực hiện bước L9.
- **L9.** [Khai thác $u \lor v$.] Nếu $\bar{v} \in \texttt{BIMP}(\bar{u})$, thực hiện (62) với $l \leftarrow u$ (bởi vì $\bar{u}$ kéo theo cả $v$ lẫn $\bar{v}$). Ngược lại nếu $v \in \texttt{BIMP}(\bar{u})$, không làm gì cả (bởi vì ta đã có mệnh đề $u \lor v$ rồi). Ngược lại nếu $\bar{u} \in \texttt{BIMP}(\bar{v})$, thực hiện (62) với $l \leftarrow v$. Ngược lại nối thêm $v$ vào $\texttt{BIMP}(\bar{u})$ và $u$ vào $\texttt{BIMP}(\bar{v})$. (Mỗi thay đổi đối với $\texttt{BIMP}$ có nghĩa là (63) có thể được gọi. Bài tập 139 giải thích cách cải tiến bước này bằng cách suy ra thêm các phép kéo theo được gọi là "các mệnh đề hợp giải bù" ("compensation resolvents").)
- **L10.** [Chấp nhận các chân lý thực sự.] Đặt $F \leftarrow E$. Nếu $\texttt{BRANCH}[d] \ge 0$, đặt $d \leftarrow d + 1$ và chuyển sang L2. Ngược lại chuyển sang L3 nếu $d > 0$, sang L2 nếu $d = 0$.
- **L11.** [Bỏ cố định các gần chân lý.] Trong khi $E > G$, đặt $E \leftarrow E - 1$ và $\texttt{VAL}[\lvert R_E\rvert] \leftarrow 0$.
- **L12.** [Bỏ cố định các chân lý thực sự.] Trong khi $E > F$, thực hiện các việc sau: Đặt $E \leftarrow E - 1$ và $X \leftarrow \lvert R_E\rvert$; tái kích hoạt các cặp $\texttt{TIMP}$ có liên quan đến $X$ và khôi phục $X$ vào danh sách tự do (xem bài tập 137); đặt $\texttt{VAL}[X] \leftarrow 0$.
- **L13.** [Hoàn nguyên các bảng $\texttt{BIMP}$.] Nếu $\texttt{BRANCH}[d] \ge 0$, thực hiện các việc sau trong khi $I > \texttt{BACKI}[d]$: Đặt $I \leftarrow I - 1$ và $\texttt{BSIZE}(l) \leftarrow s$, trong đó $\texttt{ISTACK}[I] = (l, s)$.
- **L14.** [Thử lại?] (Ta đã phát hiện ra rằng $\texttt{DEC}[d]$ không hoạt động.) Nếu $\texttt{BRANCH}[d] = 0$, đặt $l \leftarrow \texttt{DEC}[d]$, $\texttt{DEC}[d] \leftarrow l \leftarrow \bar{l}$, $\texttt{BRANCH}[d] \leftarrow 1$, và quay lại L4.
- **L15.** [Quay lui.] Kết thúc không thành công nếu $d = 0$. Ngược lại đặt $d \leftarrow d - 1$, $E \leftarrow F$, $F \leftarrow \texttt{BACKF}[d]$, và quay lại L12. $\blacksquare$

Bài tập 143 mở rộng thuật toán này để nó có thể xử lý các mệnh đề có kích thước tùy ý.

#### \*Tăng tốc bằng cách nhìn trước (lookahead).

Thuật toán L như hiện tại là chưa hoàn chỉnh, bởi vì bước L2 dựa vào một "Thuật toán X" chưa được chỉ định trước khi nó chọn một literal để phân nhánh. Nếu ta sử dụng Thuật toán X đơn giản nhất có thể, bằng cách phân nhánh trên bất kỳ literal nào tình cờ đứng đầu trong danh sách hiện tại của các biến tự do, thì các phương pháp hợp lý hóa để lan truyền các nước đi bắt buộc trong (62) và (63) sẽ có xu hướng làm cho Thuật toán L chạy nhanh gấp khoảng ba lần so với Thuật toán D, và đó không phải là một sự cải tiến không đáng kể. Nhưng với một Thuật toán X tinh vi, ta thường có thể đạt thêm một hệ số từ 10 trở lên nữa về tốc độ, trên các bài toán quan trọng.

Ví dụ, dưới đây là một số số liệu thống kê thực nghiệm điển hình:

$$\begin{array}{lccc}
\quad\text{Bài toán} & \text{Thuật toán D} & \text{Thuật toán L}^0 & \text{Thuật toán L}^+ \\
\textit{waerden}(3, 10; 97) & 1430\text{ gigamem,} & 391\text{ gigamem,} & 772\text{ megamem,} \\
& 103\text{ meganút} & 31\text{ meganút} & 4672\text{ nút} \\
\textit{langford}(13) & 71.7\text{ gigamem,} & 21.5\text{ gigamem,} & 45.7\text{ gigamem,} \\
& 14.0\text{ meganút} & 10.9\text{ meganút} & 944\text{ kilonút} \\
\textit{rand}(3, 420, 100, 0) & 184\text{ megamem,} & 34\text{ megamem,} & 626\text{ kilomem,} \\
& 34\text{ kilonút} & 7489\text{ nút} & 19\text{ nút}
\end{array}$$

Ở đây Thuật toán $\text{L}^0$ đại diện cho Thuật toán L với Thuật toán X đơn giản nhất, trong khi Thuật toán $\text{L}^+$ sử dụng tất cả các heuristic nhìn trước mà ta sắp thảo luận. Hai bài toán đầu tiên liên quan đến các mệnh đề khá lớn, vì vậy chúng sử dụng

<!-- [Vol. 4B | Book Page 224 | PDF Page 244] -->
<a id="page-224"></a>

Thuật toán L mở rộng của bài tập 143. Bài toán thứ ba bao gồm 420 mệnh đề bậc ba ngẫu nhiên trên 100 biến. (Nhân tiện, Thuật toán B cần tới 80.1 teramem, và một cây tìm kiếm gồm 4.50 teranút, để chỉ ra rằng các mệnh đề đó là không thỏa mãn được.)

Bài học rút ra từ câu chuyện này là việc thực hiện khối lượng tính toán nhiều gấp 100 lần tại mỗi nút của một cây tìm kiếm lớn là hoàn toàn khôn ngoan, nếu nhờ đó ta có thể làm giảm kích thước của cây đi một hệ số bằng 1000.

Vậy thì làm thế nào ta có thể phân biệt được một biến tốt cho việc phân nhánh với một biến không tốt? Chúng ta sẽ xem xét một phương pháp gồm ba bước:
- Sơ tuyển (Preselecting), để nhận diện các biến tự do có vẻ là những ứng viên tốt;
- Lồng ghép (Nesting), để cho phép các literal ứng viên chia sẻ các phép tính kéo theo;
- Thám sát (Exploring), để khảo sát các hệ quả tức thì của các quyết định giả định.

Trong khi tiến hành các bước này, Thuật toán X có thể phát hiện ra một mâu thuẫn (trong trường hợp đó Thuật toán L sẽ nắm quyền điều khiển trở lại ở bước L15); hoặc quá trình nhìn trước có thể phát hiện ra rằng một số literal tự do bị ép buộc phải đúng (trong trường hợp đó nó đặt chúng vào $U$ vị trí đầu tiên của mảng $\texttt{FORCE}$). Các cuộc thám sát thậm chí có thể khám phá ra một cách để làm thỏa mãn tất cả các mệnh đề (trong trường hợp đó Thuật toán L sẽ kết thúc và tất cả mọi người đều vui vẻ). Như vậy, Thuật toán X có thể làm được nhiều việc hơn rất nhiều so với việc chỉ đơn thuần chọn một biến tốt để phân nhánh.

Các khuyến nghị sau đây dành cho Thuật toán X dựa trên bộ giải nhìn trước của Marijn Heule có tên là $\texttt{march}$, một trong những bộ giải tốt nhất thế giới, theo phiên bản tồn tại vào năm 2013.

Giai đoạn đầu tiên, sơ tuyển, là đơn giản nhất về mặt khái niệm, mặc dù nó cũng liên quan đến một số lập luận "phỏng đoán đại khái" ("handwaving") bởi vì nó phụ thuộc vào những giả định tất yếu là thiếu vững chắc. Giả sử có $N$ biến tự do. Kinh nghiệm đã chỉ ra rằng ta có xu hướng nhận được một điểm số heuristic tốt $h(l)$ cho mỗi literal $l$, biểu thị mức độ tương đối mà việc khẳng định $l$ sẽ làm giảm bài toán hiện tại, nếu các điểm số này thỏa mãn xấp xỉ hệ phương trình phi tuyến đồng thời

$$h(l) = 0.1 + \alpha \sum_{\substack{u \in \texttt{BIMP}(l) \\ u \text{ chưa cố định}}} \hat{h}(u) + \sum_{(u,v) \in \texttt{TIMP}(l)} \hat{h}(u)\hat{h}(v). \tag{64}$$

Ở đây $\alpha$ là một hằng số ma thuật, thường là $3.5$; và $\hat{h}(l)$ là một bội số của $h(l)$ được chọn sao cho $\sum_l \hat{h}(l) = 2N$ là tổng số lượng các literal tự do. (Nói cách khác, các điểm số $h$ ở vế phải được "chuẩn hóa" sao cho trung bình cộng của chúng bằng $1$.)

Bất kỳ tập điểm số cho trước $h(l)$ nào cũng có thể được sử dụng để suy ra một tập điểm số tinh chỉnh $h'(l)$ bằng cách đặt

$$h'(l) = 0.1 + \alpha \sum_{\substack{u \in \texttt{BIMP}(l) \\ u \text{ chưa cố định}}} \frac{h(u)}{h_{\text{ave}}} + \sum_{(u,v) \in \texttt{TIMP}(l)} \frac{h(u)}{h_{\text{ave}}} \frac{h(v)}{h_{\text{ave}}}, \quad h_{\text{ave}} = \frac{1}{2N} \sum_l h(l). \tag{65}$$

Ở gần gốc của cây tìm kiếm, khi $d \le 1$, ta bắt đầu với $h(l) = 1$ cho mọi $l$ và sau đó tinh chỉnh nó năm lần (chẳng hạn). Ở các mức sâu hơn, ta bắt đầu với các giá trị $h(l)$ từ nút cha và tinh chỉnh chúng một lần. Bài tập 145 có chứa một ví dụ.

Ta đã tính $h(l)$ cho tất cả các literal tự do $l$, nhưng ta sẽ không có thời gian để thám sát tất cả chúng. Bước tiếp theo là chọn ra các biến tự do $\texttt{CAND}[j]$ với $0 \le j < C$, trong đó $C$ không quá lớn; ta sẽ đòi hỏi số lượng ứng viên không được vượt quá

$$C_{\max} \;=\; \max(C_0, C_1/d), \tag{66}$$

<!-- [Vol. 4B | Book Page 225 | PDF Page 245] -->
<a id="page-225"></a>

sử dụng các tham số ngưỡng cắt thường là $C_0 = 30$, $C_1 = 600$. (Xem bài tập 148.)

Ta bắt đầu bằng cách chia các biến tự do thành các "người tham gia" ("participants") và các "lính mới" ("newbies"): Một *người tham gia* là một biến sao cho hoặc $x$ hoặc $\bar{x}$ đã đóng vai trò của $u$ hoặc $v$ ở bước L8, tại một nút nào đó phía trên chúng ta trong cây tìm kiếm; một *lính mới* là một biến không tham gia. Khi $d = 0$, mọi biến đều là lính mới, bởi vì ta đang ở gốc của cây. Nhưng thông thường có ít nhất một người tham gia, và ta muốn chỉ phân nhánh trên những người tham gia bất cứ khi nào có thể, nhằm duy trì sự tập trung trong khi quay lui.

Nếu ta có quá nhiều ứng viên tiềm năng, ngay cả sau khi đã giới hạn sự xem xét trong phạm vi những người tham gia, ta có thể sàng lọc danh sách ngắn lại bằng cách ưu tiên các biến $x$ có điểm số kết hợp $h(x)h(\bar{x})$ lớn nhất. Bước X3 bên dưới mô tả một cách khá nhanh để đưa ra sự lựa chọn mong muốn gồm $C \le C_{\max}$ ứng viên.

Một thuật toán nhìn trước đơn giản giờ đây có thể tiến hành tính một điểm số heuristic chính xác hơn $H(l)$, cho mỗi literal trong số $2C$ literal $l = \texttt{CAND}[j]$ hoặc $l = \neg\texttt{CAND}[j]$ mà ta đã chọn để xem xét kỹ lưỡng hơn. Ý tưởng là mô phỏng điều sẽ xảy ra nếu $l$ được sử dụng để phân nhánh, bằng cách bắt chước các bước L4–L9 (ít nhất là ở mức xấp xỉ bậc nhất): Các literal đơn vị được lan truyền giống như trong thuật toán chính xác, nhưng bất cứ khi nào ta đi đến phần của bước L9 làm thay đổi các bảng $\texttt{BIMP}$, ta không thực sự thực hiện một thay đổi như vậy; ta chỉ đơn giản ghi nhận rằng một sự phân nhánh trên $l$ sẽ kéo theo $u \lor v$, và ta coi giá trị của mệnh đề mới tiềm năng đó là $h(u)h(v)$. Điểm số heuristic $H(l)$ khi đó được định nghĩa là tổng của tất cả các trọng số mệnh đề như vậy:

$$H(l) = \sum\{\,h(u)h(v) \mid \text{việc khẳng định } l \text{ ở L4 dẫn đến việc khẳng định } u \lor v \text{ ở L9}\,\}. \tag{67}$$

Ví dụ, bài toán $\textit{waerden}(3, 3; 9)$ của (9) có chín biến ứng viên $\{1, 2, \dots, 9\}$ tại gốc của cây tìm kiếm, và bài tập 145 tìm các điểm số heuristic thô $h(l)$ của chúng. Các điểm số có tính phân loại cao hơn $H(l)$ hóa ra là

$$\begin{aligned}
H(1) &= h(\bar{2})h(\bar{3}) + h(\bar{3})h(\bar{5}) + h(\bar{4})h(\bar{7}) + h(\bar{5})h(\bar{9}) \approx 168.6; \\
H(2) &= h(\bar{1})h(\bar{3}) + h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6}) + h(\bar{5})h(\bar{8}) \approx 157.3; \\
H(3) &= h(\bar{1})h(\bar{2}) + h(\bar{2})h(\bar{4}) + h(\bar{4})h(\bar{5}) + \dots + h(\bar{6})h(\bar{9}) \approx 233.4; \\
H(4) &= h(\bar{2})h(\bar{3}) + h(\bar{3})h(\bar{5}) + h(\bar{5})h(\bar{6}) + \dots + h(\bar{1})h(\bar{7}) \approx 231.8; \\
H(5) &= h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6}) + h(\bar{6})h(\bar{7}) + \dots + h(\bar{1})h(\bar{9}) \approx 284.0.
\end{aligned}$$

Bài toán này có tính đối xứng, vì vậy ta cũng có $H(6) = H(\bar{6}) = H(4) = H(\bar{4})$, v.v. Literal tốt nhất để phân nhánh, theo ước lượng này, là $5$ hoặc $\bar{5}$.

Giả sử ta đặt $x_5$ là sai và tiến hành nhìn trước vào bài toán đã rút gọn, với $d = 1$. Tại thời điểm này có tám ứng viên, $\{1, 2, 3, 4, 6, 7, 8, 9\}$; và giờ đây chúng còn có liên hệ với nhau bởi các phép kéo theo nhị phân, bởi vì mệnh đề ban đầu '$357$', chẳng hạn, đã bị rút gọn thành '$37$'. Trên thực tế, các bảng $\texttt{BIMP}$ lúc này xác định đồ thị có hướng phụ thuộc (dependency digraph)

![Equation (68): Dependency digraph defined by the BIMP tables](../../assets/vol4b/fig_07_2_2_2_eq68_dependency_digraph.png)

$$\tag{68}$$

bởi vì $\bar{3} \longrightarrow 7$, v.v.; và tổng quát $2C$ literal ứng viên sẽ xác định một đồ thị có hướng phụ thuộc mà cấu trúc của nó mang lại những manh mối quan trọng về bài toán con hiện tại. Chẳng hạn, ta có thể sử dụng thuật toán của Tarjan để tìm các thành phần

<!-- [Vol. 4B | Book Page 226 | PDF Page 246] -->
<a id="page-226"></a>

liên thông mạnh của đồ thị có hướng đó, như đã đề cập sau Định lý 7.1.1K. Nếu một thành phần liên thông mạnh nào đó bao gồm cả $l$ lẫn $\bar{l}$, thì bài toán con hiện tại là không thỏa mãn được. Ngược lại, hai literal của cùng một thành phần bị ràng buộc phải có cùng giá trị; vì vậy ta sẽ chọn một literal từ mỗi thành phần trong số $S \le 2C$ thành phần liên thông mạnh, và sử dụng các lựa chọn đó làm các ứng viên thực sự cho việc nhìn trước.

Tiếp tục ví dụ của chúng ta, tại thời điểm này ta có thể sử dụng một thủ thuật hay để tiết kiệm các phép tính dư thừa, bằng cách trích xuất một *rừng con* (*subforest*) của đồ thị có hướng phụ thuộc:

![Equation (69): Subforest of the dependency digraph](../../assets/vol4b/fig_07_2_2_2_eq69_dependency_subforest.png)

$$\tag{69}$$

Quan hệ $\bar{8} \longrightarrow 2$ có nghĩa là bất cứ điều gì xảy ra sau khi khẳng định literal '$2$' cũng sẽ xảy ra sau khi khẳng định '$\bar{8}$'; do đó ta không cần lặp lại các bước cho '$2$' trong khi đang nghiên cứu '$\bar{8}$'. Và tương tự, mỗi literal cấp dưới khác '$\bar{1}$', $\dots$, '$\bar{9}$' đều kế thừa các khẳng định của nút cha của nó trong hệ thống phân cấp này. Thuật toán của Tarjan thực sự tạo ra một rừng con như vậy với công sức làm thêm tương đối ít.

Cấu trúc lồng nhau của một rừng cũng ăn khớp tuyệt đẹp với "các cấp độ chân lý" trong cấu trúc dữ liệu của chúng ta, nếu ta thăm $S$ literal ứng viên theo *thứ tự trước* (*preorder*) của rừng con, và nếu ta lần lượt khẳng định mỗi literal $l$ ở cấp độ chân lý tương ứng với hai lần vị trí của nó theo *thứ tự sau* (*postorder*). Chẳng hạn, (69) trở thành cách sắp xếp sau đây, mà ta sẽ gọi là "rừng nhìn trước" ("lookahead forest"):

$$\begin{array}{rcccccccccccccccc}
\text{thứ tự trước} & 1 & 2 & \bar{8} & 3 & 4 & 6 & \bar{4} & 7 & \bar{3} & \bar{6} & \bar{9} & 8 & \bar{2} & 9 & \bar{1} & \bar{7} \\
2\cdot\text{thứ tự sau} & 2 & 6 & 4 & 8 & 10 & 14 & 12 & 22 & 16 & 18 & 20 & 26 & 24 & 32 & 28 & 30
\end{array} \tag{70}$$

Một phép mô phỏng các bước L4–L9 với $l \leftarrow 1$ và $T \leftarrow 2$ làm cho $x_1$ đúng ở cấp độ 2 (ta nói rằng nó là "2-cố-định" ("2fixed") hoặc "2-đúng" ("2true")); nó cũng tính điểm số $H(1) \leftarrow h(\bar{2})h(\bar{3}) + h(\bar{4})h(\bar{7})$, nhưng không sinh ra hoạt động nào khác nếu Thuật toán Y bên dưới không hoạt động. Phép mô phỏng với $l \leftarrow 2$ và $T \leftarrow 6$ sau đó 6-cố-định $2$ và tính $H(2) \leftarrow h(\bar{1})h(\bar{3}) + h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6})$; trong quá trình này giá trị của $x_1$ không được nhìn thấy, bởi vì nó nhỏ hơn $T$. Mọi thứ trở nên thú vị khi $l \leftarrow \bar{8}$ và $T \leftarrow 4$: Bây giờ ta 4-cố-định $\bar{8}$, và ta vẫn có thể nhìn thấy rằng $x_2$ là đúng bởi vì $6 > T$. Vì vậy ta tiết kiệm được một chút tính toán bằng cách kế thừa $H(2)$ và đặt $H(\bar{8}) \leftarrow H(2) + h(4)h(6) + h(6)h(7) + h(7)h(9)$.

Hành động thực sự bắt đầu bùng nổ vài bước sau đó, khi ta đặt $l \leftarrow \bar{4}$ và $T \leftarrow 12$. Khi đó (62) sẽ 12-cố-định không chỉ $\bar{4}$ mà còn cả $3$, vì $\bar{4} \longrightarrow 3$; và tính 12-đúng của $3$ sẽ sớm đưa ta đến bước mô phỏng L8 với $u = \bar{6}$ và $v = \bar{9}$. A ha: Ta 12-cố-định $\bar{9}$, bởi vì $6$ đang là 14-đúng. Sau đó ta cũng 12-cố-định các literal $7, 1, \dots$, và đi đến một mâu thuẫn. *Mâu thuẫn này chỉ ra rằng việc phân nhánh trên $\bar{4}$ sẽ dẫn đến một xung đột*; do đó literal $4$ phải đúng, nếu các mệnh đề hiện tại là thỏa mãn được.

Bất cứ khi nào phép mô phỏng nhìn trước của Thuật toán X biết được rằng một literal $l$ nào đó phải đúng, như trong ví dụ này, nó đặt $l$ vào danh sách $\texttt{FORCE}$ và làm cho $l$ trở thành *tiền đúng* (*proto true* — tức là, đúng trong ngữ cảnh $\texttt{PT}$). Một literal tiền đúng sẽ duy trì trạng thái được cố định đúng trong suốt vòng nhìn trước này, bởi vì tất cả các giá trị có liên quan của $T$ sẽ nhỏ hơn $\texttt{PT}$. Về sau, Thuật toán L sẽ thăng cấp tiền chân lý lên gần chân lý, và cuối cùng lên chân lý thực sự — trừ khi có một mâu thuẫn nảy sinh. (Và trong trường hợp của $\textit{waerden}(3, 3; 9)$, một mâu thuẫn như vậy thực sự có nảy sinh; xem bài tập 150.)

<!-- [Vol. 4B | Book Page 227 | PDF Page 247] -->
<a id="page-227"></a>

Tại sao sự kết hợp giữa thứ tự trước và thứ tự sau lại hoạt động kỳ diệu đến vậy trong (70)? Đó là nhờ một tính chất cơ bản của rừng nói chung, mà ta đã lưu ý chẳng hạn trong bài tập 2.3.2–20: *Nếu $u$ và $v$ là các nút của một rừng, $u$ là một tổ tiên thực sự của $v$ khi và chỉ khi $u$ đứng trước $v$ theo thứ tự trước và $u$ đứng sau $v$ theo thứ tự sau.* Hơn nữa, khi ta nhìn trước vào các literal ứng viên theo cách này, một quan hệ bất biến quan trọng được duy trì trên ngăn xếp $R$, cụ thể là các cấp độ chân lý không bao giờ tăng lên khi ta di chuyển từ đáy lên đỉnh:

$$\texttt{VAL}[\lvert R_{j-1}\rvert] \mid 1 \;\ge\; \texttt{VAL}[\lvert R_j\rvert], \qquad \text{với } 1 \le j < E. \tag{71}$$

Các chân lý thực sự xuất hiện ở dưới đáy, tiếp đến là các gần chân lý, rồi các tiền chân lý, v.v. Ví dụ, ngăn xếp tại một thời điểm trong bài toán ở trên chứa bảy literal,

$$\begin{array}{r@{\;=\;}ccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 \\
R_j & \bar{5} & 6 & \bar{4} & 3 & \bar{9} & 7 & 1 \\
\texttt{VAL}[\lvert R_j\rvert] & \texttt{RT}+1 & 14 & 13 & 12 & 13 & 12 & 12
\end{array}\;.$$

Một hệ quả là khả năng nhìn thấy hiện tại của các giá trị chân lý khớp với cấu trúc đệ quy mà theo đó các literal sai bị thanh lọc khỏi các mệnh đề bậc ba.

Pha thứ hai của Thuật toán X, sau khi sơ tuyển các ứng viên, được gọi là "lồng ghép" ("nesting"), bởi vì nó xây dựng một rừng nhìn trước tương tự như (70). Chính xác hơn, nó xây dựng một dãy các literal $\texttt{LL}[j]$ và các độ lệch chân lý (truth offsets) tương ứng $\texttt{LO}[j]$, với $0 \le j < S$. Nó cũng thiết lập các con trỏ $\texttt{PARENT}$ để biểu thị cấu trúc rừng một cách trực tiếp hơn; ví dụ, với (69) ta sẽ có $\texttt{PARENT}(\bar{8}) = 2$ và $\texttt{PARENT}(2) = \Lambda$.

Pha thứ ba, "thám sát" ("exploration"), giờ đây sẽ thực hiện công việc thực sự. Nó sử dụng rừng nhìn trước để đánh giá các heuristic $H(l)$ cho các literal ứng viên — và đồng thời (nếu may mắn) để khám phá ra các literal có giá trị bị ép buộc.

Trái tim của pha thám sát là một phép tìm kiếm theo chiều rộng dựa trên các bước L5, L6, và L8. Thủ tục này lan truyền các giá trị chân lý có cấp độ $T$ và cũng tính luôn $w$, trọng số của các mệnh đề nhị phân mới sẽ được sinh ra bởi việc phân nhánh trên $l$:

$$\begin{aligned}
&\text{Đặt } l_0 \leftarrow l,\; i \leftarrow w \leftarrow 0,\text{ và } G \leftarrow E \leftarrow F;\text{ thực hiện (62);} \\
&\text{trong khi } G < E,\text{ đặt } L \leftarrow R_G,\; G \leftarrow G + 1,\text{ và} \\
&\qquad\text{tính đến } (u, v)\text{ với mọi } (u, v)\text{ trong } \texttt{TIMP}(L); \\
&\text{sinh các mệnh đề nhị phân mới } (\bar{l}_0 \lor W_k)\text{ với } 0 \le k < i.
\end{aligned} \tag{72}$$

Ở đây "tính đến $(u, v)$" có nghĩa là "nếu hoặc $u$ hoặc $v$ được cố định đúng (trong ngữ cảnh $T$), không làm gì cả; nếu cả $u$ lẫn $v$ đều được cố định sai, chuyển sang $\texttt{CONFLICT}$; nếu $u$ được cố định sai nhưng $v$ chưa cố định, đặt $W_i \leftarrow v$, $i \leftarrow i + 1$, và thực hiện (62) với $l \leftarrow v$; nếu $v$ được cố định sai nhưng $u$ chưa cố định, đặt $W_i \leftarrow u$, $i \leftarrow i + 1$, và thực hiện (62) với $l \leftarrow u$; nếu cả $u$ lẫn $v$ đều chưa cố định, đặt $w \leftarrow w + h(u)h(v)$."

*Giải thích:* Một mệnh đề bậc ba có dạng $\bar{L} \lor u \lor v$, trong đó $L$ được cố định đúng và $u$ được cố định sai như một hệ quả của việc $l_0$ được cố định đúng, được gọi là một "lộc trời cho" ("windfall"). Những mệnh đề như vậy là tin tốt lành, bởi vì chúng hàm ý rằng mệnh đề *nhị phân* $\bar{l}_0 \lor v$ phải được thỏa mãn trong bài toán con hiện tại. Các lộc trời cho được ghi lại trên một ngăn xếp có tên là $W$, và được nối thêm vào cơ sở dữ liệu $\texttt{BIMP}$ ở cuối (72).

<!-- [Vol. 4B | Book Page 228 | PDF Page 248] -->
<a id="page-228"></a>

Pha thám sát cũng khai thác một sự kiện quan trọng được gọi là *nguyên lý tự cung tự cấp* (*autarky principle*), tổng quát hóa khái niệm "literal thuần" mà ta đã thảo luận ở trên khi liên hệ với Thuật toán A. Một "hệ tự족" ("autarky") cho một bài toán SAT $F$ là một tập hợp các literal phân biệt chặt $A = \{a_1, \dots, a_t\}$ có tính chất là mọi mệnh đề của $F$ hoặc chứa ít nhất một literal của $A$ hoặc không chứa bất kỳ literal nào của $\overline{A} = \{\bar{a}_1, \dots, \bar{a}_t\}$. Nói cách khác, $A$ làm thỏa mãn mọi mệnh đề mà $A$ hoặc $\overline{A}$ "chạm tới."

Một hệ tự túc là một hệ thống tự cung tự cấp. Bất cứ khi nào $A$ là một hệ tự túc, ta có thể giả sử không mất tính tổng quát rằng tất cả các literal của nó thực sự đúng; bởi vì nếu $F$ thỏa mãn được, thì các mệnh đề không bị chạm tới là thỏa mãn được, và $A$ cho ta biết cách làm thỏa mãn các mệnh đề bị chạm tới. Bước X9 của thuật toán sau đây chỉ ra rằng ta có thể dễ dàng phát hiện ra một số hệ tự túc nhất định trong khi đang nhìn trước.

**Thuật toán X** (*Nhìn trước cho Thuật toán L*). Thuật toán này, được gọi ở bước L2 của Thuật toán L, sử dụng các cấu trúc dữ liệu của thuật toán đó cùng với các mảng bổ sung của riêng nó để thám sát các tính chất của bài toán con hiện tại. Nó khám phá ra $U \ge 0$ literal có giá trị bị ép buộc, và đưa chúng vào mảng $\texttt{FORCE}$. Nó kết thúc bằng cách hoặc (i) làm thỏa mãn tất cả các mệnh đề; (ii) tìm thấy một mâu thuẫn; hoặc (iii) tính toán các điểm số heuristic $H(l)$ cho phép bước L3 chọn được một literal tốt để phân nhánh. Trong trường hợp (iii) nó cũng có thể khám phá ra các mệnh đề nhị phân mới.
- **X1.** [Đã thỏa mãn?] Nếu $F = n$, kết thúc vui vẻ (không còn biến nào tự do).
- **X2.** [Tổng hợp các heuristic thô.] Đặt $N = n - F$. Với mỗi literal tự do $l$, đặt $\texttt{VAL}[l] \leftarrow 0$, và sử dụng (65) để tính một điểm số thô $h(l)$.
- **X3.** [Sơ tuyển các ứng viên.] Gọi $C$ là số lượng hiện tại của các biến tự do là "người tham gia," và đưa chúng vào mảng $\texttt{CAND}$. Nếu $C = 0$, đặt $C \leftarrow N$ và đưa *tất cả* các biến tự do vào $\texttt{CAND}$; tuy nhiên, hãy kết thúc vui vẻ nếu tất cả các mệnh đề đều được thỏa mãn (xem bài tập 152). Cấp cho mỗi biến $x$ trong $\texttt{CAND}$ mức xếp hạng $r(x) = h(x)h(\bar{x})$. Sau đó trong khi $C > 2C_{\max}$ (xem (66)), xóa tất cả các phần tử của $\texttt{CAND}$ có mức xếp hạng nhỏ hơn mức xếp hạng trung bình; nhưng kết thúc vòng lặp này nếu không có phần tử nào thực sự bị xóa. Cuối cùng, nếu $C > C_{\max}$, giảm $C$ xuống còn $C_{\max}$ bằng cách chỉ giữ lại các ứng viên được xếp hạng cao nhất. (Xem bài tập 153.)
- **X4.** [Lồng ghép các ứng viên.] Xây dựng một rừng nhìn trước, được biểu diễn trong $\texttt{LL}[j]$ và $\texttt{LO}[j]$ với $0 \le j < S$ và bởi các con trỏ $\texttt{PARENT}$ (xem bài tập 155).
- **X5.** [Chuẩn bị thám sát.] Đặt $U' \leftarrow j' \leftarrow \texttt{BASE} \leftarrow j \leftarrow 0$ và $\texttt{CONFLICT} \leftarrow \text{X13}$.
- **X6.** [Chọn $l$ để nhìn trước.] Đặt $l \leftarrow \texttt{LL}[j]$ và $T \leftarrow \texttt{BASE} + \texttt{LO}[j]$. Đặt $H(l) \leftarrow H(\texttt{PARENT}(l))$, trong đó $H(\Lambda) = 0$. Nếu $l$ chưa cố định trong ngữ cảnh $T$, chuyển sang X8. Ngược lại, nếu $l$ được cố định sai nhưng chưa phải là tiền sai (proto false), thực hiện bước X12 với $l \leftarrow \bar{l}$.
- **X7.** [Chuyển sang phần tử tiếp theo.] Nếu $U > U'$, đặt $U' \leftarrow U$ và $j' \leftarrow j$. Sau đó đặt $j \leftarrow j + 1$. Nếu $j = S$, đặt $j \leftarrow 0$ và $\texttt{BASE} \leftarrow \texttt{BASE} + 2S$. Kết thúc bình thường nếu $j = j'$, hoặc nếu $j = 0$ và $\texttt{BASE} + 2S \ge \texttt{PT}$ (cẩn thận tràn số). Ngược lại quay về X6.
- **X8.** [Tính heuristic sắc bén hơn.] Thực hiện (72). Sau đó nếu $w > 0$, đặt $H(l_0) \leftarrow H(l_0) + w$ và chuyển sang X10.
- **X9.** [Khai thác một hệ tự túc.] Nếu $H(l_0) = 0$, thực hiện bước X12 với $l \leftarrow l_0$. Ngược lại sinh mệnh đề nhị phân mới $l_0 \lor \neg\texttt{PARENT}(l_0)$. (Bài tập 166 giải thích tại sao.)

<!-- [Vol. 4B | Book Page 229 | PDF Page 249] -->
<a id="page-229"></a>

- **X10.** [Tùy chọn nhìn sâu hơn.] Thực hiện Thuật toán Y bên dưới.
- **X11.** [Khai thác các phép gán tất yếu.] Thực hiện bước X12 cho tất cả các literal $l \in \texttt{BIMP}(\bar{l}_0)$ được cố định đúng nhưng chưa phải là tiền đúng. Sau đó chuyển sang X7. (Xem bài tập 167.)
- **X12.** [Ép buộc $l$.] Đặt $\texttt{FORCE}[U] \leftarrow l$, $U \leftarrow U + 1$, $T' \leftarrow T$, và thực hiện (72) với $T \leftarrow \texttt{PT}$. Sau đó đặt $T \leftarrow T'$. (Bước này là một chương trình con, được sử dụng bởi các bước khác.)
- **X13.** [Phục hồi từ xung đột.] Nếu $T < \texttt{PT}$, thực hiện bước X12 với $l \leftarrow \bar{l}_0$ và chuyển sang X7. Ngược lại kết thúc với một mâu thuẫn. $\blacksquare$

Hãy lưu ý rằng, ở các bước X5–X7, thuật toán này tiến hành xoay vòng qua rừng, tiếp tục nhìn trước cho đến khi hoàn thành một lượt duyệt mà không tìm thấy thêm literal bị ép buộc mới nào. Địa chỉ $\texttt{BASE}$ của các giá trị chân lý tiếp tục tăng lên, nếu cần thiết, nhưng nó không được phép tiến quá gần tới $\texttt{PT}$.

#### \*Nhìn trước xa hơn nữa.

Nếu việc nhìn trước một bước là một ý tưởng hay, thì có lẽ việc nhìn trước *hai* bước còn là một ý tưởng hay hơn nữa. Tất nhiên đó là một đề xuất hơi đáng sợ, bởi vì các cấu trúc dữ liệu của chúng ta vốn đã bị kéo căng khá nhiều rồi; và bên cạnh đó, việc nhìn trước kép (double lookahead) có thể tốn quá nhiều thời gian. Tuy nhiên, có một cách để thực hiện trót lọt việc đó, và làm cho Thuật toán L chạy nhanh hơn nữa trên nhiều bài toán.

Thuật toán X xem xét các hệ quả tức thì của việc giả sử rằng một literal $l_0$ nào đó là đúng. Thuật toán Y, được khởi chạy ở bước X10, tiến xa hơn nữa trên nhánh đó, và điều tra xem điều gì sẽ xảy ra nếu *một literal khác*, $\hat{l}_0$, cũng đúng. Mục tiêu là phát hiện các nhánh bị chết yểu từ sớm, cho phép ta khám phá ra các phép kéo theo mới của $l_0$ hoặc thậm chí kết luận rằng $l_0$ phải sai.

Vì mục đích này, Thuật toán Y khoanh vùng một khu vực trong không gian chân lý nằm giữa ngữ cảnh hiện tại $T$ và một cấp độ chân lý được gọi là "chân lý kép" ("double truth") hay $\texttt{DT}$, được định nghĩa ở bước Y2. Kích thước của khu vực này được xác định bởi một tham số $Y$, thường nhỏ hơn 10. Cùng một rừng nhìn trước đó được sử dụng để cấp các cấp độ chân lý tương đối bên dưới $\texttt{DT}$. Chân lý kép kém đáng tin cậy hơn tiền chân lý, $\texttt{PT}$; nhưng các literal được cố định ở mức $\texttt{DT}$ được biết là đúng có điều kiện ("D-đúng" — "Dtrue") hoặc sai có điều kiện ("D-sai" — "Dfalse") dưới giả thuyết rằng $l_0$ là đúng.

Quay trở lại ví dụ của chúng ta về $\textit{waerden}(3, 3; 9)$, kịch bản được mô tả ở trên dựa trên giả định rằng việc nhìn trước kép không được thực hiện. Tuy nhiên, trên thực tế, hoạt động tiếp theo của Thuật toán Y thường sẽ diễn ra sau khi $H(1)$ đã được đặt bằng $h(\bar{2})h(\bar{3}) + h(\bar{4})h(\bar{7})$. Giá trị của $\texttt{DT}$ sẽ được đặt bằng 130, giả sử rằng $Y = 8$, bởi vì $S = 8$. Literal $1$ sẽ trở thành D-đúng. Việc xem xét tiếp đến $2$ sẽ 6-cố-định $2$; và điều đó sẽ 6-cố-định $\bar{3}$ do mệnh đề $\bar{1}\bar{2}\bar{3}$. Sau đó $\bar{3}$ sẽ 6-cố-định $4$ và $7$, mâu thuẫn với $\bar{1}\bar{4}\bar{7}$ và làm cho $2$ trở thành D-sai. Các literal khác cũng sẽ sớm trở thành D-đúng hoặc D-sai, dẫn đến một mâu thuẫn; và mâu thuẫn đó sẽ cho phép Thuật toán Y làm cho literal $1$ trở thành tiền sai trước cả khi Thuật toán X kịp bắt đầu nhìn trước vào literal $2$.

Vòng lặp chính của nhìn trước kép tương tự như (72), nhưng đơn giản hơn, bởi vì ta đang ở cách xa thực tế hơn:

$$\begin{aligned}
&\text{Đặt } \hat{l}_0 \leftarrow l\text{ và } G \leftarrow E \leftarrow F;\text{ thực hiện (62);} \\
&\text{trong khi } G < E,\text{ đặt } L \leftarrow R_G,\; G \leftarrow G + 1,\text{ và} \\
&\qquad\text{tính đến } (u, v)\text{ với mọi } (u, v)\text{ trong } \texttt{TIMP}(L).
\end{aligned} \tag{73}$$

<!-- [Vol. 4B | Book Page 230 | PDF Page 250] -->
<a id="page-230"></a>

Bây giờ "tính đến $(u, v)$" có nghĩa là "nếu hoặc $u$ hoặc $v$ được cố định đúng (trong ngữ cảnh $T$), hoặc nếu cả $u$ lẫn $v$ đều chưa cố định, không làm gì cả; nếu cả $u$ lẫn $v$ đều được cố định sai, chuyển sang $\texttt{CONFLICT}$; nếu $u$ được cố định sai nhưng $v$ chưa cố định, thực hiện (62) với $l \leftarrow v$; nếu $v$ được cố định sai nhưng $u$ chưa cố định, thực hiện (62) với $l \leftarrow u$."

Vì việc nhìn kép rất tốn kém, ta chỉ muốn thử nó khi có cơ hội khá cao là nó sẽ giúp ích, cụ thể là khi $H(l_0)$ lớn. Nhưng lớn bao nhiêu là đủ lớn? Ngưỡng thích hợp phụ thuộc vào bài toán đang được giải: Một số tập mệnh đề được xử lý nhanh hơn nhờ nhìn kép, trong khi những tập khác lại miễn nhiễm với những sự thấu suốt như vậy. Marijn Heule và Hans van Maaren [*LNCS* **4501** (2007), 258–271] đã phát triển một cơ chế phản hồi thanh lịch có khả năng tự động tinh chỉnh theo các đặc trưng của bài toán đang xét: Gọi $\tau$ là một "mức kích hoạt" ("trigger"), ban đầu bằng $0$. Bước Y1 chỉ cho phép nhìn kép nếu $H(l_0) > \tau$; ngược lại $\tau$ bị giảm xuống thành $\beta\tau$, trong đó $\beta$ là một hệ số giảm chấn (thường là $0.999$), để việc nhìn kép sẽ trở nên hấp dẫn hơn. Mặt khác, nếu việc nhìn kép không tìm thấy mâu thuẫn nào làm cho $l_0$ trở thành tiền sai, thì mức kích hoạt được nâng lên thành $H(l_0)$ ở bước Y6.

**Thuật toán Y** (*Nhìn trước kép cho Thuật toán X*). Thuật toán này, được gọi ở bước X10, sử dụng cùng các cấu trúc dữ liệu (và thêm một vài cấu trúc nữa) để nhìn trước sâu hơn. Các tham số $\beta$ và $Y$ đã được giải thích ở trên. Ban đầu $\texttt{DFAIL}(l) = 0$ với mọi $l$.
- **Y1.** [Lọc.] Kết thúc nếu $\texttt{DFAIL}(l_0) = \texttt{ISTAMP}$, hoặc nếu $T + 2S(Y + 1) > \texttt{PT}$. Ngược lại, nếu $H(l_0) \le \tau$, đặt $\tau \leftarrow \beta\tau$ và kết thúc.
- **Y2.** [Khởi tạo.] Đặt $\texttt{BASE} \leftarrow T - 2$, $\texttt{LBASE} \leftarrow \texttt{BASE} + 2S\cdot Y$, $\texttt{DT} \leftarrow \texttt{LBASE} + \texttt{LO}[j]$, $i \leftarrow \hat{\jmath}' \leftarrow \hat{\jmath} \leftarrow 0$, $E \leftarrow F$, và $\texttt{CONFLICT} \leftarrow \text{Y8}$. Thực hiện (62) với $l \leftarrow l_0$ và $T \leftarrow \texttt{DT}$.
- **Y3.** [Chọn $l$ để nhìn kép.] Đặt $l \leftarrow \texttt{LL}[\hat{\jmath}]$ và $T \leftarrow \texttt{BASE} + \texttt{LO}[\hat{\jmath}]$. Nếu $l$ chưa cố định trong ngữ cảnh $T$, chuyển sang Y5. Ngược lại, nếu $l$ được cố định sai nhưng chưa phải là D-sai, thực hiện bước Y7 với $l \leftarrow \bar{l}$.
- **Y4.** [Chuyển sang phần tử tiếp theo.] Đặt $\hat{\jmath} \leftarrow \hat{\jmath} + 1$. Nếu $\hat{\jmath} = S$, đặt $\hat{\jmath} \leftarrow 0$ và $\texttt{BASE} \leftarrow \texttt{BASE} + 2S$. Chuyển sang Y6 nếu $\hat{\jmath}' = \hat{\jmath}$, hoặc nếu $\hat{\jmath} = 0$ và $\texttt{BASE} = \texttt{LBASE}$. Ngược lại quay về Y3.
- **Y5.** [Nhìn trước.] Thực hiện (73), và quay về Y4 (nếu không có xung đột nào nảy sinh).
- **Y6.** [Hoàn tất.] Sinh các mệnh đề nhị phân mới $(\bar{l}_0 \lor W_k)$ với $0 \le k < i$. Sau đó đặt $\texttt{BASE} \leftarrow \texttt{LBASE}$, $T \leftarrow \texttt{DT}$, $\tau \leftarrow H(l_0)$, $\texttt{DFAIL}(l_0) \leftarrow \texttt{ISTAMP}$, $\texttt{CONFLICT} \leftarrow \text{X13}$, và kết thúc.
- **Y7.** [Giả sử thêm cả $l$.] Đặt $\hat{\jmath}' \leftarrow \hat{\jmath}$, $T' \leftarrow T$, và thực hiện (73) với $T \leftarrow \texttt{DT}$. Sau đó đặt $T \leftarrow T'$, $W_i \leftarrow \hat{l}_0$, $i \leftarrow i + 1$. (Bước này là một chương trình con.)
- **Y8.** [Phục hồi từ xung đột.] Nếu $T < \texttt{DT}$, thực hiện bước Y7 với $l \leftarrow \neg\texttt{LL}[\hat{\jmath}]$ và chuyển sang Y4. Ngược lại đặt $\texttt{BASE} \leftarrow \texttt{LBASE}$, $\texttt{CONFLICT} \leftarrow \text{X13}$, và thoát ra X13. $\blacksquare$

Một số số liệu thống kê định lượng sẽ giúp gắn các thuật toán này vào thực tế: Khi Thuật toán L được thả vào $\textit{rand}(3, 2062, 500, 314)$, một bài toán với 500 biến và 2062 mệnh đề bậc ba ngẫu nhiên, nó đã chứng minh được tính không thỏa mãn được sau khi thực hiện $684{,}433{,}234{,}661$ lần truy cập bộ nhớ và xây dựng một cây tìm kiếm gồm $9{,}530{,}489$ nút. Bài tập 173 giải thích điều gì sẽ xảy ra nếu các phần khác nhau của thuật toán bị vô hiệu hóa. Không có bộ giải SAT nào khác mà ta sẽ thảo luận có khả năng xử lý các bài toán ngẫu nhiên lớn như vậy trong một khoảng thời gian hợp lý.

<!-- [Vol. 4B | Book Page 231 | PDF Page 251] -->
<a id="page-231"></a>

#### Tính thỏa mãn được ngẫu nhiên.

Dường như không có cách dễ dàng nào để phân tích bài toán thỏa mãn dưới các điều kiện ngẫu nhiên. Trên thực tế, câu hỏi cơ bản "Trung bình, ta cần xét bao nhiêu mệnh đề ngẫu nhiên của 3SAT trên $n$ biến trước khi không thể làm thỏa mãn tất cả chúng?" là một bài toán nghiên cứu mở nổi tiếng.

Từ góc độ thực tiễn, câu hỏi này không có tính liên quan cao như những câu hỏi tương tự khi ta nghiên cứu các thuật toán sắp xếp hoặc tìm kiếm, bởi vì các thực thể trong thế giới thực của 3SAT có xu hướng chứa các mệnh đề cực kỳ *phi* ngẫu nhiên. Những sự sai lệch khỏi tính ngẫu nhiên trong các thuật toán tổ hợp thường có tác động mạnh mẽ lên thời gian chạy, trong khi các phương pháp sắp xếp và tìm kiếm nhìn chung vẫn bám khá sát hành vi kỳ vọng của chúng. Do đó việc tập trung vào tính ngẫu nhiên có thể gây hiểu lầm. Mặt khác, các mệnh đề SAT ngẫu nhiên thực sự đóng vai trò như một mô hình đẹp đẽ, gọn gàng, vì vậy chúng mang lại cho ta sự thấu hiểu về những gì đang diễn ra trong lãnh địa Boole. Hơn nữa, bản thân các vấn đề toán học ở đây tự chúng đã vô cùng thú vị. Và may mắn thay, phần lớn lý thuyết cơ bản trên thực tế lại mang tính sơ cấp và dễ hiểu. Vì vậy chúng ta hãy cùng xem xét nó.

Bài tập 180 chỉ ra rằng tính thỏa mãn được ngẫu nhiên có thể được phân tích * một cách chính xác*, khi có tối đa năm biến. Ta cũng nên bắt đầu từ đó, bởi vì trường hợp 5 biến "tí hon" vẫn đủ lớn để soi sáng phần nào bức tranh toàn cảnh lớn hơn. Khi có $n$ biến và $k$ literal trên mỗi mệnh đề, số lượng $N$ các mệnh đề khả dĩ có liên quan đến $k$ biến khác nhau hiển nhiên là $2^k \binom{n}{k}$: Có $\binom{n}{k}$ cách chọn các biến, và $2^k$ cách để lấy bù hoặc không lấy bù. Vì vậy, chẳng hạn, ta có $N = 2^3 \binom{5}{3} = 80$ mệnh đề khả dĩ trong một bài toán 3SAT trên 5 biến.

Gọi $q_m$ là xác suất để $m$ mệnh đề trong số đó, phân biệt nhưng ngoài ra được chọn ngẫu nhiên, là thỏa mãn được. Như vậy $q_m = Q_m / \binom{N}{m}$, trong đó $Q_m$ là số cách chọn $m$ mệnh đề trong số $N$ mệnh đề sao cho ít nhất một vectơ Boole $x = x_1\dots x_n$ làm thỏa mãn tất cả chúng. Hình 83 minh họa các xác suất này khi $k = 3$ và $n = 5$. Giả sử ta được cung cấp lần lượt từng mệnh đề ngẫu nhiên phân biệt một. Theo Hình 83, có hơn 77% cơ hội là ta vẫn sẽ có thể làm thỏa mãn chúng sau khi đã nhận 20 mệnh đề khác nhau, bởi vì $q_{20} \approx 0.776$. Nhưng vào lúc ta tích lũy được 30 trên 80 mệnh đề, cơ hội thỏa mãn được đã tụt xuống còn $q_{30} \approx 0.179$; và sau mười mệnh đề nữa ta chạm mức $q_{40} \approx 0.016$.

![Fig. 83. The probability q_m that m distinct clauses of 3SAT on 5 variables are simultaneously satisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_83_3sat_prob_qm.png)

> **Hình 83.** Xác suất $q_m$ để $m$ mệnh đề phân biệt của 3SAT trên 5 biến đồng thời thỏa mãn được, với $0 \le m \le 80$.

Hình minh họa làm cho có vẻ như thể $q_m = 1$ với $m < 15$, chẳng hạn, và như thể $q_m = 0$ với $m > 55$. Nhưng $q_8$ thực ra *nhỏ* hơn $1$, do (6); bài tập 179 đưa ra giá trị chính xác. Và $q_{70}$ lại *lớn* hơn $0$, bởi vì $Q_{70} = 32$; quả thực, mọi vectơ Boole $x$ đều làm thỏa mãn đúng $(2^k - 1)\binom{n}{k} = (1 - 2^{-k})N$ mệnh đề trong số $N$ mệnh đề $k$-literal khả dĩ, vì vậy không có gì đáng ngạc nhiên khi có thể tìm thấy 70 mệnh đề 3-literal không mâu thuẫn nhau trên 5 biến. Tất nhiên những mệnh đề đó hầu như sẽ chẳng bao giờ là 70 mệnh đề đầu tiên được nhận, trong một tình huống ngẫu nhiên. Giá trị thực tế của $q_{70}$ là $32 / 1646492110120 \approx 2 \times 10^{-11}$.

<!-- [Vol. 4B | Book Page 232 | PDF Page 252] -->
<a id="page-232"></a>

![Fig. 84. The total number T_m of different Boolean vectors x = x_1...x_5 that simultaneously satisfy m distinct clauses of 3SAT on 5 variables, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_84_3sat_solutions_tm.png)

> **Hình 84.** Tổng số lượng $T_m$ các vectơ Boole khác nhau $x = x_1\dots x_5$ đồng thời làm thỏa mãn $m$ mệnh đề phân biệt của 3SAT trên 5 biến, với $0 \le m \le 80$.

Hình 84 khắc họa cùng quá trình đó từ một góc độ khác: Nó chỉ ra một tập ngẫu nhiên gồm $m$ mệnh đề có thể được thỏa mãn *theo bao nhiêu cách*. Giá trị này, $T_m$, là một biến ngẫu nhiên có kỳ vọng được biểu thị bằng màu đen, bao quanh bởi một vùng màu xám thể hiện kỳ vọng cộng-trừ độ lệch chuẩn. Ví dụ, $T_0$ luôn bằng 32, và $T_1$ luôn bằng 28; nhưng $T_2$ bằng 24, 25, hoặc 26, và nó nhận các giá trị này với các xác suất tương ứng là $(2200, 480, 480)/3160$. Như vậy kỳ vọng ứng với $m = 2$ là $\approx 24.5$, và độ lệch chuẩn là $\approx 0.743$.

Khi $m = 20$, ta biết từ Hình 83 rằng $T_{20}$ khác không trong hơn 77% các trường hợp; tuy nhiên Hình 84 chỉ ra rằng $T_{20} \approx 1.47 \pm 1.17$. (Ở đây ký hiệu $\mu \pm \sigma$ viết tắt cho giá trị kỳ vọng $\mu$ với độ lệch chuẩn $\sigma$.) Thực tế hóa ra là 20 mệnh đề ngẫu nhiên *thỏa mãn được một cách duy nhất*, với $T_{20} = 1$, trong hơn 33% các trường hợp; và xác suất để $T_{20} > 4$ chỉ là $0.013$. Với 30 mệnh đề, tính thỏa mãn được ngày càng trở nên bấp bênh hơn: $T_{30} \approx 0.20 \pm 0.45$; quả thực, $T_{30}$ nhỏ hơn 2 trong hơn 98% các trường hợp — mặc dù nó có thể cao tới 11 nếu người cung cấp mệnh đề đối xử tử tế với chúng ta. Vào lúc đạt tới 40 mệnh đề, tỷ lệ cược để $T_{40}$ vượt quá 1 là nhỏ hơn 1 trên 4700. Hình 85 hiển thị xác suất để $T_m = 1$ khi $m$ biến thiên.

![Fig. 85. Pr(T_m = 1), the probability that m distinct clauses of 3SAT on 5 variables are uniquely satisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_85_3sat_unique_prob.png)

> **Hình 85.** $\Pr(T_m = 1)$, xác suất để $m$ mệnh đề phân biệt của 3SAT trên 5 biến thỏa mãn được một cách duy nhất, với $0 \le m \le 80$.

Gọi $P$ là số lượng mệnh đề đã được nhận tại thời điểm đầu tiên mà ta không thể làm thỏa mãn tất cả chúng. Như vậy ta có $P = m$ với xác suất $p_m$, trong đó $p_m = q_{m-1} - q_m$ là xác suất để $m - 1$ mệnh đề ngẫu nhiên thì thỏa mãn được nhưng $m$ mệnh đề thì không. Các xác suất này được minh họa trong Hình 86. Có đáng ngạc nhiên không khi Hình 85 và Hình 86 trông đại khái giống nhau? (Xem bài tập 183.)

"Thời điểm dừng" kỳ vọng, $\operatorname{E} P$, theo định nghĩa bằng $\sum_m m p_m$; và không khó để thấy, chẳng hạn bằng cách sử dụng kỹ thuật lấy tổng từng phần (bài tập 1.2.7–10), rằng ta có thể tính nó bằng cách lấy tổng các xác suất trong Hình 83:

$$\operatorname{E} P \;=\; \sum_m q_m. \tag{74}$$

<!-- [Vol. 4B | Book Page 233 | PDF Page 253] -->
<a id="page-233"></a>

![Fig. 86. The stopping time probabilities, p_m, that m distinct clauses of 3SAT on 5 variables have just become unsatisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_86_3sat_stopping_time.png)

> **Hình 86.** Các xác suất thời điểm dừng, $p_m$, để $m$ mệnh đề phân biệt của 3SAT trên 5 biến vừa mới trở nên không thỏa mãn được, với $0 \le m \le 80$.

Phương sai của $P$, tức là $\operatorname{E}(P - \operatorname{E} P)^2 = (\operatorname{E} P^2) - (\operatorname{E} P)^2$, cũng có một biểu thức đơn giản theo các $q$, bởi vì

$$\operatorname{E} P^2 \;=\; \sum_m (2m + 1) q_m. \tag{75}$$

Trong các Hình 83 và 86, ta có $\operatorname{E} P \approx 25.22$, với phương sai $\approx 35.73$.

Cho đến nay chúng ta vẫn tập trung sự chú ý vào các bài toán 3SAT, nhưng những ý tưởng tương tự cũng áp dụng được cho $k$SAT với các kích thước mệnh đề $k$ khác. Hình 87 hiển thị các kết quả chính xác cho các xác suất khi $n = 5$ và $1 \le k \le 4$. Các giá trị lớn hơn của $k$ mang lại các mệnh đề dễ thỏa mãn hơn, vì vậy chúng làm tăng thời điểm dừng. Với năm biến, các thời điểm dừng điển hình cho 1SAT, 2SAT, 3SAT, và 4SAT ngẫu nhiên hóa ra lần lượt là $4.06 \pm 1.19$, $11.60 \pm 3.04$, $25.22 \pm 5.98$, và $43.39 \pm 7.62$. Tổng quát, nếu $P_{k,n}$ là thời điểm dừng cho $k$SAT trên $n$ biến, ta đặt

$$S_{k,n} \;=\; \operatorname{E} P_{k,n} \tag{76}$$

là giá trị kỳ vọng của nó.

![Fig. 87. Extension of Fig. 83 to clauses of other sizes.](../../assets/vol4b/fig_07_2_2_2_87_ksat_prob.png)

> **Hình 87.** Mở rộng của Hình 83 cho các mệnh đề có kích thước khác.

Các cuộc thảo luận của chúng ta cho đến nay cũng bị giới hạn theo một khía cạnh khác nữa: Ta vẫn đang giả sử rằng $m$ mệnh đề *phân biệt* được đưa vào một bộ giải SAT để giải. Tuy nhiên, trong thực tế, việc sinh các mệnh đề bằng cách cho phép lặp lại là dễ dàng hơn rất nhiều, sao cho mỗi mệnh đề được chọn mà không có bất kỳ sự phụ thuộc nào vào lịch sử quá khứ. Nói cách khác, có một cách tự nhiên hơn để tiếp cận tính thỏa mãn được ngẫu nhiên, bằng cách giả sử rằng $N^m$ *dãy có thứ tự* khả dĩ của các mệnh đề có khả năng xảy ra như nhau sau $m$ bước, chứ không phải là ta có $\binom{N}{m}$ *tập hợp* các mệnh đề có khả năng xảy ra như nhau.

Gọi $\hat{q}_m$ là xác suất để $m$ mệnh đề ngẫu nhiên $C_1 \land \dots \land C_m$ là thỏa mãn được, trong đó mỗi $C_j$ được chọn ngẫu nhiên từ $N = 2^k \binom{n}{k}$ khả năng trong một bài toán $k$SAT trên $n$ biến. Hình 88 minh họa các xác suất này trong trường hợp $k = 3$, $n = 5$; hãy lưu ý rằng ta luôn có $\hat{q}_m \ge q_m$. Nếu $N$ lớn trong khi $m$ nhỏ, rõ ràng là $\hat{q}_m$ sẽ rất gần với $q_m$, bởi vì các mệnh đề bị lặp lại rất khó xảy ra trong một trường hợp như vậy. Tuy thế, ta phải ghi nhớ rằng $q_N$ luôn bằng không, trong khi $\hat{q}_m$ *không bao giờ* bằng không. Hơn nữa, "nghịch lý ngày sinh" được thảo luận trong Mục 6.4 cảnh báo

<!-- [Vol. 4B | Book Page 234 | PDF Page 254] -->
<a id="page-234"></a>

![Fig. 88. Random 3SAT on 5 variables when the clauses are sampled with replacement.](../../assets/vol4b/fig_07_2_2_2_88_3sat_with_replacement.png)

> **Hình 88.** 3SAT ngẫu nhiên trên 5 biến khi các mệnh đề được lấy mẫu có hoàn lại. Các xác suất $\hat{q}_m$ được hiển thị bằng đường màu đen; các xác suất nhỏ hơn $q_m$ của Hình 83 được hiển thị bằng màu xám.

chúng ta rằng sự lặp lại không hề hiếm như ta tưởng. Những sự sai lệch của $\hat{q}_m$ so với $q_m$ đặc biệt dễ nhận thấy trong các trường hợp nhỏ chẳng hạn như kịch bản của Hình 88.

Dù sao đi nữa, có một cách trực tiếp để tính $\hat{q}_m$ từ các xác suất $q_t$ và giá trị của $N$ (xem bài tập 184):

$$\hat{q}_m \;=\; \sum_{t=0}^N \left\{\begin{matrix} m \\ t \end{matrix}\right\} t!\, q_t \binom{N}{t} \Big/ N^m. \tag{77}$$

Và có những công thức đơn giản đến đáng ngạc nhiên tương tự như (74) và (75) cho thời điểm dừng $\widehat{P}$, trong đó $\hat{p}_m = \hat{q}_{m-1} - \hat{q}_m$, như được chỉ ra trong bài tập 186:

$$\begin{aligned}
\operatorname{E}\widehat{P} &= \sum_{m=0}^{N-1} \frac{N}{N - m} q_m; \tag{78} \\[6pt]
\operatorname{E}\widehat{P}^2 &= \sum_{m=0}^{N-1} \frac{N}{N - m} q_m \biggl(1 + 2\biggl(\frac{N}{N - 1} + \dots + \frac{N}{N - m}\biggr)\biggr). \tag{79}
\end{aligned}$$

Các công thức này chứng minh rằng hành vi kỳ vọng của $\widehat{P}$ rất giống với hành vi kỳ vọng của $P$, nếu $q_m$ nhỏ bất cứ khi nào $m/N$ không nhỏ. Trong trường hợp $k = 3$ và $n = 5$, các thời điểm dừng điển hình $\widehat{P} = 30.58 \pm 9.56$ lớn hơn đáng kể so với các thời điểm dừng của $P$; nhưng chúng ta chủ yếu quan tâm đến các trường hợp trong đó $n$ lớn và $\hat{q}_m$ về cơ bản không thể phân biệt được với $q_m$. Để chỉ rõ rằng xác suất $\hat{q}_m$ phụ thuộc vào $k$ và $n$ cũng như vào $m$, từ nay trở đi ta sẽ ký hiệu nó bởi $S_k(m, n)$:

$$S_k(m, n) = \Pr(m \text{ mệnh đề ngẫu nhiên của } k\text{SAT là thỏa mãn được}), \tag{80}$$

trong đó $m$ mệnh đề được "lấy mẫu có hoàn lại" (chúng không nhất thiết phải phân biệt). Các mệnh đề giả ngẫu nhiên thích hợp $\textit{rand}(k, m, n, \textit{seed})$ có thể dễ dàng được sinh ra.

Các công thức chính xác dường như nằm ngoài tầm với khi $n > 5$, nhưng ta có thể thực hiện các phép thử thực nghiệm. Ví dụ, các thí nghiệm sâu rộng trên các bài toán 3SAT ngẫu nhiên của B. Selman, D. G. Mitchell, và H. J. Levesque [*Artificial Intelligence* **81** (1996), 17–29] đã cho thấy một sự sụt giảm đột ngột trong cơ hội thỏa mãn được khi số lượng mệnh đề vượt quá khoảng $4.27n$. "Sự chuyển pha" ("phase transition") này trở nên sắc nét hơn rất nhiều khi $n$ tăng lên (xem Hình 89).

Hành vi tương tự cũng xảy ra đối với $k$SAT ngẫu nhiên, và hiện tượng này đã làm nảy sinh một khối lượng nghiên cứu khổng lồ nhằm đánh giá cái gọi là *các ngưỡng thỏa mãn được* (*satisfiability thresholds*)

$$\alpha_k \;=\; \lim_{n\to\infty} S_{k,n}/n. \tag{81}$$

<!-- [Vol. 4B | Book Page 235 | PDF Page 255] -->
<a id="page-235"></a>

![Fig. 89. Empirical probability data shows that random 3SAT problems rapidly become unsatisfiable when there are more than alpha_3 n clauses, if n is large enough.](../../assets/vol4b/fig_07_2_2_2_89_3sat_phase_transition.png)

> **Hình 89.** Dữ liệu xác suất thực nghiệm cho thấy các bài toán 3SAT ngẫu nhiên nhanh chóng trở nên không thỏa mãn được khi có nhiều hơn $\alpha_3 n$ mệnh đề, nếu $n$ đủ lớn.

Quả thực, ta có thể thu được các bài toán $k$SAT khá khó bằng cách sinh xấp xỉ $\alpha_k n$ mệnh đề $k$-literal ngẫu nhiên, sử dụng các ước lượng quan sát được bằng thực nghiệm của $\alpha_k$. Nếu $n$ lớn, thời gian chạy cho 3SAT ngẫu nhiên với $4.3n$ mệnh đề thường lớn hơn hàng bậc độ lớn so với khi số lượng mệnh đề là $4n$ hoặc $4.6n$. (Và những bài toán còn hóc búa hơn nữa lại nảy sinh trong những trường hợp hiếm hoi khi ta có, chẳng hạn, $3.9n$ mệnh đề mà tình cờ lại *không* thỏa mãn được.)

Tuy nhiên, nói một cách chặt chẽ, chưa có ai chứng minh được rằng cái gọi là các hằng số $\alpha_k$ thực sự tồn tại, với mọi $k$! Bằng chứng thực nghiệm là áp đảo; nhưng các phép chứng minh chặt chẽ cho $k = 3$ cho đến nay mới chỉ thiết lập được các cận

$$\liminf_{n\to\infty} S_{3,n}/n \ge 3.52; \qquad \limsup_{n\to\infty} S_{3,n}/n \le 4.49. \tag{82}$$

[Xem M. Hajiaghayi và G. B. Sorkin, arXiv:math/0310193 [math.CO] (2003), 8 trang; A. C. Kaporis, L. M. Kirousis, và E. G. Lalas, *Random Struct. & Alg.* **28** (2006), 444–480; J. Díaz, L. Kirousis, D. Mitsche, và X. Pérez-Giménez, *Theoretical Comp. Sci.* **410** (2009), 2920–2934.] Một kết quả "ngưỡng sắc nét" ("sharp threshold") đã được thiết lập bởi E. Friedgut [*J. American Math. Soc.* **12** (1999), 1017–1045, 1053–1054], người đã chứng minh sự tồn tại với $k \ge 2$ của các hàm $\alpha_k(n)$ thỏa mãn

$$\lim_{n\to\infty} S_k\bigl(\lfloor (\alpha_k(n) - \epsilon)n\rfloor, n\bigr) = 1, \qquad \lim_{n\to\infty} S_k\bigl(\lfloor (\alpha_k(n) + \epsilon)n\rfloor, n\bigr) = 0, \tag{83}$$

khi $\epsilon$ là một số dương bất kỳ. Nhưng các hàm đó có thể không tiến tới một giới hạn. Chẳng hạn, chúng có thể dao động tuần hoàn, giống như "hàm lắc lư" ("wobble function") mà ta đã bắt gặp trong Phương trình 5.2.2–(47).

Dự đoán tốt nhất hiện nay cho $\alpha_3$, dựa trên các heuristic của kỹ thuật "lan truyền khảo sát" ("survey propagation") sẽ được thảo luận bên dưới, là $\alpha_3 = 4.26675 \pm 0.00015$ [S. Mertens, M. Mézard, và R. Zecchina, *Random Structures & Algorithms* **28** (2006), 340–373]. Tương tự, có vẻ hợp lý khi tin rằng $\alpha_4 \approx 9.931$, $\alpha_5 \approx 21.12$, $\alpha_6 \approx 43.37$, $\alpha_7 \approx 87.79$. Các hệ số $\alpha$ tăng theo tốc độ $\Theta(2^k)$ (xem bài tập 195); và chúng *đã* được biết là hằng số khi $k$ đủ lớn [xem J. Ding, A. Sly, và N. Sun, *STOC* **47** (2015), 59–68].

#### Phân tích 2SAT ngẫu nhiên.

Mặc dù không ai biết cách chứng minh rằng các bài toán 3SAT ngẫu nhiên hầu như luôn trở nên không thỏa mãn được khi số lượng mệnh đề chạm mức $\approx 4.27n$, câu hỏi tương ứng cho 2SAT lại có một câu trả lời đẹp đẽ: *Ngưỡng thỏa mãn được $\alpha_2$ bằng $1$.* Ví dụ, khi tác giả lần đầu tiên thử 1000 bài toán 2SAT ngẫu nhiên với một triệu biến, 999 bài toán trong số đó hóa ra là thỏa mãn được khi có 960,000 mệnh đề, trong khi tất cả đều không thỏa mãn được khi số lượng mệnh đề tăng lên đến 1,040,000. Hình 90 chỉ ra cách thức mà sự chuyển tiếp này trở nên sắc nét hơn khi $n$ tăng lên.

<!-- [Vol. 4B | Book Page 236 | PDF Page 256] -->
<a id="page-236"></a>

![Fig. 90. Empirical satisfaction probabilities for 2SAT with approximately n random clauses.](../../assets/vol4b/fig_07_2_2_2_90_2sat_phase_transition.png)

> **Hình 90.** Các xác suất thỏa mãn thực nghiệm cho 2SAT với xấp xỉ $n$ mệnh đề ngẫu nhiên. (Khi $n = 100$, xác suất vẫn chưa trở nên không đáng kể cho đến khi có hơn khoảng 180 mệnh đề được sinh ra.)

Sự kiện $S_{2,n} \approx n$ đã được khám phá vào năm 1991 bởi V. Chvátal và B. Reed [*FOCS* **33** (1992), 620–627], và cùng kết quả đó đã thu được một cách độc lập vào khoảng cùng thời gian bởi A. Goerdt và bởi W. Fernandez de la Vega [xem *J. Comp. Syst. Sci.* **53** (1996), 469–486; *Theor. Comp. Sci.* **265** (2001), 131–146].

Việc nghiên cứu hiện tượng này rất giàu tính sư phạm, bởi vì nó dựa trên các tính chất của đồ thị có hướng đặc trưng cho mọi thực thể của 2SAT. Hơn nữa, phép chứng minh bên dưới cung cấp một minh họa xuất sắc cho "nguyên lý mô-men thứ nhất và mô-men thứ hai," các phương trình MPR–(21) và MPR–(22). Được trang bị các nguyên lý đó, giờ đây chúng ta đã sẵn sàng để suy ra ngưỡng 2SAT:

**Định lý C.** *Cho $c$ là một hằng số cố định. Khi đó*

$$\lim_{n\to\infty} S_2(\lfloor cn\rfloor, n) \;=\; \begin{cases} 1, & \text{nếu } c < 1; \\ 0, & \text{nếu } c > 1. \end{cases} \tag{84}$$

*Chứng minh.* Mọi bài toán 2SAT đều tương ứng với một *đồ thị có hướng kéo theo* (*implication digraph*) trên các literal, với các cung $\bar{l} \longrightarrow l'$ và $\bar{l}' \longrightarrow l$ cho mỗi mệnh đề $l \lor l'$. Ta biết từ Định lý 7.1.1K rằng một tập các mệnh đề 2SAT là thỏa mãn được khi và chỉ khi không có thành phần liên thông mạnh nào của đồ thị có hướng kéo theo của nó chứa cả $x$ lẫn $\bar{x}$ đối với một biến $x$ nào đó. Đồ thị có hướng đó có $2m = 2\lfloor cn\rfloor$ cung và $2n$ đỉnh. Nếu nó là một đồ thị có hướng ngẫu nhiên, các định lý nổi tiếng của Karp (mà ta sẽ nghiên cứu trong Mục 7.4.4) sẽ hàm ý rằng chỉ có $O(\log n)$ đỉnh là đi tới được từ bất kỳ đỉnh cho trước nào khi $c < 1$, nhưng lại có một "thành phần liên thông mạnh khổng lồ" duy nhất có kích thước $\Omega(n)$ khi $c > 1$.

Đồ thị có hướng nảy sinh từ 2SAT ngẫu nhiên không thực sự ngẫu nhiên, bởi vì các cung của nó đi theo từng cặp, $u \longrightarrow v$ và $\bar{v} \longrightarrow \bar{u}$. Nhưng theo trực giác, ta có thể kỳ vọng rằng hành vi tương tự sẽ áp dụng cho các đồ thị có hướng chỉ ngẫu nhiên một nửa. Ví dụ, khi tác giả sinh một bài toán 2SAT ngẫu nhiên với $n = 1000000$ và $m = .99n$, đồ thị có hướng thu được chỉ có hai cặp bù nhau gồm các thành phần liên thông mạnh có nhiều hơn một đỉnh, và kích thước của chúng chỉ là $2, 2$ và $7, 7$; vì vậy các mệnh đề dễ dàng thỏa mãn được. Việc thêm vào $.01n$ mệnh đề nữa không làm tăng số lượng các thành phần liên thông mạnh không tầm thường, và bài toán vẫn thỏa mãn được. Nhưng một thí nghiệm khác với $m = n = 1000000$ đã mang lại một thành phần liên thông mạnh có kích thước 420, chứa 210 biến cùng các phần bù của chúng; bài toán đó không thỏa mãn được.

Dựa trên một trực giác tương tự về cấu trúc nền tảng, Chvátal và Reed đã đưa ra phương pháp "bẫy và rắn" ("snares and snakes") sau đây để chứng minh Định lý C: Ta hãy nói rằng một *$s$-dây chuyền* (*$s$-chain*) là một dãy bất kỳ gồm $s$ literal phân biệt chặt; như vậy có $2^s n^{\underline{s}}$ $s$-dây chuyền khả dĩ. Mọi $s$-dây chuyền $C$ đều tương ứng với các mệnh đề

$$(\bar{l}_1 \lor l_2),\; (\bar{l}_2 \lor l_3),\; \dots,\; (\bar{l}_{s-1} \lor l_s), \tag{85}$$

<!-- [Vol. 4B | Book Page 237 | PDF Page 257] -->
<a id="page-237"></a>

mà đến lượt chúng lại tương ứng với hai đường đi

$$l_1 \longrightarrow l_2 \longrightarrow l_3 \longrightarrow \dots \longrightarrow l_s \quad\text{và}\quad \bar{l}_s \longrightarrow \dots \longrightarrow \bar{l}_3 \longrightarrow \bar{l}_2 \longrightarrow \bar{l}_1 \tag{86}$$

trong đồ thị có hướng. Một *$s$-bẫy* (*$s$-snare*) $(C; t, u)$ bao gồm một $s$-dây chuyền $C$ và hai chỉ số $t$ và $u$, trong đó $1 < t \le s$ và $1 \le |u| < s$; nó chỉ định các mệnh đề (85) cùng với

$$(l_t \lor l_1) \qquad\text{và}\qquad (\bar{l}_s \lor l_u)\text{ nếu } u > 0,\; (\bar{l}_s \lor \bar{l}_{-u})\text{ nếu } u < 0, \tag{87}$$

biểu diễn $\bar{l}_t \longrightarrow l_1$ và hoặc $l_s \longrightarrow l_{|u|}$ hoặc $l_s \longrightarrow \bar{l}_{|u|}$. Số lượng các $s$-bẫy khả dĩ là $2^{s+1}(s - 1)^2 n^{\underline{s}}$. Các mệnh đề của chúng hiếm khi cùng có mặt đầy đủ khi $m$ nhỏ.

Bài tập 200 giải thích cách sử dụng các định nghĩa này để chứng minh Định lý C trong trường hợp $c < 1$. Trước hết ta chỉ ra rằng *mọi công thức 2SAT không thỏa mãn được đều chứa tất cả các mệnh đề của ít nhất một bẫy*. Sau đó, nếu ta định nghĩa biến ngẫu nhiên nhị phân

$$X(C; t, u) \;=\; [\text{tất cả các mệnh đề của } (C; t, u) \text{ đều có mặt}], \tag{88}$$

thì không khó để chứng minh rằng các bẫy của mọi $s$-dây chuyền $C$ là rất khó xảy ra:

$$\operatorname{E} X(C; t, u) \;\le\; m^{s+1} / \bigl(2n(n - 1)\bigr)^{s+1}. \tag{89}$$

Cuối cùng, gọi $X$ là tổng của $X(C; t, u)$ trên tất cả các bẫy, ta thu được

$$\operatorname{E} X = \sum \operatorname{E} X(C; t, u) \le \sum_{s\ge 0} 2^{s+1} s(s - 1) n^s \biggl(\frac{m}{2n(n - 1)}\biggr)^{s+1} = \frac{2}{n}\biggl(\frac{m}{n - 1 - m}\biggr)^3$$

theo Phương trình 1.2.9–(20). Công thức này thực sự thiết lập một dạng mạnh hơn của (84), bởi vì nó chỉ ra rằng $\operatorname{E} X$ chỉ là $O(n^{-1/4})$ khi $m = n - n^{3/4} > cn$. Do đó

$$S_2\bigl(\lfloor n - n^{3/4}\rfloor, n\bigr) \;\ge\; \Pr(X = 0) \;=\; 1 - \Pr(X > 0) \;\ge\; 1 - O(n^{-1/4}) \tag{90}$$

theo nguyên lý mô-men thứ nhất.

Nửa còn lại của Định lý C có thể được chứng minh bằng cách sử dụng khái niệm về một *$t$-rắn* (*$t$-snake*), vốn là trường hợp đặc biệt $(C; t, -t)$ của một $(2t - 1)$-bẫy. Nói cách khác, với một dây chuyền bất kỳ $(l_1, \dots, l_t, \dots, l_{2t-1})$, có $s = 2t - 1$ và $l_t$ ở chính giữa, một $t$-rắn sinh ra các mệnh đề (85) cùng với $(l_t \lor l_1)$ và $(\bar{l}_s \lor \bar{l}_t)$. Chẳng hạn, khi $t = 5$, và $(l_1, \dots, l_{2t-1}) = (x_1, \dots, x_9)$, $2t = 10$ mệnh đề là

$$51,\; \bar{1}2,\; \bar{2}3,\; \bar{3}4,\; \bar{4}5,\; \bar{5}6,\; \bar{6}7,\; \bar{7}8,\; \bar{8}9,\; \bar{9}\bar{5},$$

và chúng tương ứng với 20 cung uốn vòng quanh để tạo thành một thành phần liên thông mạnh như được hiển thị ở đây. Ta sẽ chứng minh rằng, khi $c > 1$ trong (84), đồ thị có hướng hầu như luôn chứa những chướng ngại vật như vậy đối với tính thỏa mãn được.

![Strong component formed by a 5-snake with 20 arcs](../../assets/vol4b/fig_07_2_2_2_5snake_digraph.png)

Cho một $(2t - 1)$-dây chuyền $C$, trong đó tham số $t$ sẽ được chọn sau, đặt

$$X_C \;=\; [\text{mỗi mệnh đề của } (C; t, -t) \text{ xuất hiện đúng một lần}]. \tag{91}$$

Giá trị kỳ vọng $\operatorname{E} X_C$ hiển nhiên là $f(2t)$, trong đó

$$f(r) = m^{\underline{r}} \bigl(2n(n - 1) - r\bigr)^{m-r} \big/ \bigl(2n(n - 1)\bigr)^m \tag{92}$$

<!-- [Vol. 4B | Book Page 238 | PDF Page 258] -->
<a id="page-238"></a>

là xác suất để $r$ mệnh đề cụ thể xuất hiện mỗi mệnh đề một lần. Hãy lưu ý rằng

$$f(r) = \biggl(\frac{m}{2n(n - 1)}\biggr)^r \biggl(1 + O\biggl(\frac{r^2}{m}\biggr) + O\biggl(\frac{rm}{n^2}\biggr)\biggr); \tag{93}$$

như vậy sai số tương đối sẽ là $O(t^2/n)$ nếu $m = \Theta(n)$ khi $n \to \infty$.

Bây giờ đặt $X = \sum X_C$, lấy tổng trên tất cả $R = 2^{2t-1} n^{\underline{2t-1}}$ $t$-rắn khả dĩ $C$; do đó $\operatorname{E} X = R f(2t)$. Ta muốn chỉ ra rằng $\Pr(X > 0)$ rất gần với $1$, bằng cách sử dụng nguyên lý mô-men thứ hai; vì vậy ta muốn chỉ ra rằng kỳ vọng $\operatorname{E} X^2 = \operatorname{E}\bigl(\sum_C X_C\bigr)\bigl(\sum_D X_D\bigr) = \sum_C \sum_D \operatorname{E} X_C X_D$ là nhỏ. Nhận xét then chốt là

$$\operatorname{E} X_C X_D = f(4t - r) \qquad \text{nếu } C \text{ và } D \text{ có chung đúng } r \text{ mệnh đề.} \tag{94}$$

Gọi $p_r$ là xác suất để một $t$-rắn được chọn ngẫu nhiên có chung đúng $r$ mệnh đề với con rắn cố định $(x_1, \dots, x_{2t-1})$. Khi đó

$$\begin{aligned}
\frac{\operatorname{E} X^2}{(\operatorname{E} X)^2} &= \frac{R^2 \sum_{r=0}^{2t} p_r f(4t - r)}{R^2 f(2t)^2} \\
&= \sum_{r=0}^{2t} p_r \frac{f(4t - r)}{f(2t)^2} = \sum_{r=0}^{2t} p_r \biggl(\frac{2n(n - 1)}{m}\biggr)^r \biggl(1 + O\biggl(\frac{t^2}{n}\biggr)\biggr).
\end{aligned} \tag{95}$$

Bằng cách nghiên cứu sự tương tác của các con rắn (xem bài tập 201), người ta có thể chứng minh rằng

$$(2n)^r p_r \;=\; O(t^4/n) + O(t)[r \ge t] + O(n)[r = 2t], \qquad \text{với } 1 \le r \le 2t. \tag{96}$$

Cuối cùng, như được giải thích trong bài tập 202, ta có thể chọn $t = \lfloor n^{1/5}\rfloor$ và $m = \lfloor n + n^{5/6}\rfloor$, để suy ra một dạng sắc bén hơn của (84) khi $c > 1$:

$$S_2\bigl(\lfloor n + n^{5/6}\rfloor, n\bigr) \;=\; O(n^{-1/30}). \tag{97}$$

(Hít một hơi thật sâu.) Định lý C đã được chứng minh. $\blacksquare$

Những kết quả chính xác hơn rất nhiều đã được suy ra bởi B. Bollobás, C. Borgs, J. T. Chayes, J. H. Kim, và D. B. Wilson, trong *Random Structures & Algorithms* **18** (2001), 201–256. Ví dụ, họ đã chỉ ra rằng

$$S_2\bigl(\lfloor n - n^{3/4}\rfloor, n\bigr) = \exp\bigl(-\Theta(n^{-1/4})\bigr); \quad S_2\bigl(\lfloor n + n^{3/4}\rfloor, n\bigr) = \exp\bigl(-\Theta(n^{1/4})\bigr). \tag{98}$$

#### Hợp giải (Resolution).

Quá trình quay lui của các Thuật toán A, B, D, và L có liên hệ mật thiết với một thủ tục chứng minh logic được gọi là *hợp giải* (*resolution*). Bắt đầu với một họ các mệnh đề được gọi là "các tiên đề" ("axioms"), có một quy tắc đơn giản mà nhờ đó các mệnh đề mới có thể được suy ra từ tập hợp cho trước này: Bất cứ khi nào cả $x \lor A'$ lẫn $\bar{x} \lor A''$ đều nằm trong kho mệnh đề của chúng ta, ta được phép suy ra "mệnh đề hợp giải" ("resolvent" clause) $A = A' \lor A''$, được ký hiệu bởi $(x \lor A') \diamond (\bar{x} \lor A'')$. (Xem các bài tập 218 và 219.)

Một *phép chứng minh bằng hợp giải* (*proof by resolution*) bao gồm một đồ thị có hướng không chu trình (dag) mà các đỉnh của nó được gán nhãn bằng các mệnh đề theo cách sau đây: (i) Mọi đỉnh nguồn đều được gán nhãn bằng một tiên đề. (ii) Mọi đỉnh khác đều có bậc vào bằng 2. (iii) Nếu các đỉnh tiền nhiệm của đỉnh $v$ là $v'$ và $v''$, thì nhãn của $v$ là $C(v) = C(v') \diamond C(v'')$.

Khi một dag như vậy có một đỉnh đích được gán nhãn $A$, ta gọi nó là một "phép chứng minh hợp giải của $A$"; và nếu $A$ là mệnh đề rỗng, dag đó còn được gọi là một "phép bác bỏ hợp giải" ("resolution refutation").

<!-- [Vol. 4B | Book Page 239 | PDF Page 259] -->
<a id="page-239"></a>

Dag của một phép chứng minh bằng hợp giải có thể được bung ra thành một cây nhị phân, bằng cách nhân bản bất kỳ đỉnh nào có bậc ra lớn hơn 1. Một cây như vậy được gọi là *chính quy* (*regular*) nếu không có đường đi nào từ gốc tới một lá sử dụng cùng một biến hai lần để tạo thành một mệnh đề hợp giải. Ví dụ, Hình 91 là một cây hợp giải chính quy bác bỏ các tiên đề không thỏa mãn được (6) của Rivest. Tất cả các cung trong cây này đều hướng lên trên.

![Fig. 91. One way to derive epsilon by resolving the inconsistent clauses (6).](../../assets/vol4b/fig_07_2_2_2_91_resolution_tree.png)

> **Hình 91.** Một cách để suy ra $\epsilon$ bằng cách hợp giải các mệnh đề không nhất quán (6).

Hãy lưu ý rằng Hình 91 về bản chất giống hệt với Hình 82 ở trang 217, cây quay lui mà nhờ đó Thuật toán D phát hiện ra rằng các mệnh đề của (6) là không thỏa mãn được. Trên thực tế, sự tương đồng này không phải là sự trùng hợp ngẫu nhiên: *Mọi cây quay lui ghi lại hành vi của Thuật toán D trên một tập các mệnh đề không thỏa mãn được đều tương ứng với một cây hợp giải chính quy bác bỏ các tiên đề đó*, trừ khi Thuật toán D thực hiện một sự phân nhánh không cần thiết. (Một sự phân nhánh không cần thiết xảy ra nếu thuật toán thử $x \leftarrow 0$ và $x \leftarrow 1$ mà không sử dụng các hệ quả của chúng để khám phá ra một tập con không thỏa mãn được của các tiên đề.) Ngược lại, mọi cây bác bỏ chính quy đều tương ứng với một dãy các lựa chọn mà nhờ đó một bộ giải SAT dựa trên quay lui có thể chứng minh tính không thỏa mãn được.

Lý do đằng sau sự tương ứng này không khó để nhận thấy. Giả sử cả hai giá trị của $x$ đều cần phải được thử nhằm chứng minh tính không thỏa mãn được. Khi ta đặt $x \leftarrow 0$ ở một nhánh của cây quay lui, ta thay thế các mệnh đề ban đầu $F$ bằng $F|\bar{x}$, như trong (54). Điểm mấu chốt là *ta có thể chứng minh mệnh đề rỗng bằng hợp giải từ $F|\bar{x}$ khi và chỉ khi ta có thể chứng minh $x$ bằng hợp giải từ $F$ mà không cần hợp giải trên $x$*. (Xem bài tập 224.) Tương tự, việc đặt $x \leftarrow 1$ tương ứng với việc đổi các mệnh đề từ $F$ thành $F|x$.

Hệ quả là, nếu $F$ là một tập mệnh đề không nhất quán mà không có cây bác bỏ ngắn nào, thì Thuật toán D không thể kết luận rằng các mệnh đề đó là không thỏa mãn được trừ khi nó chạy trong một thời gian dài. Thuật toán L cũng vậy, bất chấp việc có nhìn trước nâng cao.

R. Impagliazzo và P. Pudlák [*SODA* **11** (2000), 128–136] đã giới thiệu một *trò chơi Người chứng minh–Người trì hoãn* (*Prover–Delayer game*) rất hấp dẫn, mà nhờ đó ta tương đối dễ dàng chứng minh được rằng một số tập mệnh đề không thỏa mãn được nhất định đòi hỏi các cây bác bỏ lớn. Người chứng minh nêu tên một biến $x$, và Người trì hoãn đáp lại bằng cách nói hoặc $x \leftarrow 0$ hoặc $x \leftarrow 1$ hoặc $x \leftarrow *$. Trong trường hợp cuối, Người chứng minh được quyền quyết định giá trị của $x$; nhưng Người trì hoãn ghi được một điểm. Trò chơi kết thúc khi các phép gán hiện tại đã làm sai ít nhất một mệnh đề. Nếu Người trì hoãn có một chiến lược đảm bảo ghi được ít nhất $m$ điểm, bài tập 226 chỉ ra rằng mọi cây bác bỏ đều có ít nhất $2^m$

<!-- [Vol. 4B | Book Page 240 | PDF Page 260] -->
<a id="page-240"></a>

lá; do đó ít nhất $2^m - 1$ phép hợp giải phải được thực hiện, và mọi bộ giải dựa trên quay lui đều cần $\Omega(2^m)$ phép toán để tuyên bố các mệnh đề là không thỏa mãn được.

Chẳng hạn, ta có thể áp dụng trò chơi của họ cho các mệnh đề thú vị sau đây:

$$\begin{align}
(\bar{x}_{jj}), &\qquad \text{với } 1 \le j \le m; \tag{99} \\
(\bar{x}_{ij} \lor \bar{x}_{jk} \lor x_{ik}), &\qquad \text{với } 1 \le i, j, k \le m; \tag{100} \\
(x_{j1} \lor x_{j2} \lor \dots \lor x_{jm}), &\qquad \text{với } 1 \le j \le m. \tag{101}
\end{align}$$

Có $m^2$ biến $x_{jk}$, với $1 \le j, k \le m$, mà ta có thể coi là ma trận liên thuộc cho một quan hệ hai ngôi '$j \prec k$'. Với cách phát biểu này, (99) nói rằng quan hệ có tính phản xạ, và (100) nói rằng nó có tính bắc cầu; như vậy, (99) và (100) tương đương với việc nói rằng $j \prec k$ là một *thứ tự bộ phận* (*partial ordering*). Cuối cùng, (101) nói rằng, với mọi $j$, có một $k$ sao cho $j \prec k$. Vì vậy các mệnh đề này phát biểu rằng có một thứ tự bộ phận trên $\{1, \dots, m\}$ mà trong đó không có phần tử nào là cực đại; và chúng không thể đồng thời được thỏa mãn.

Tuy nhiên, ta luôn có thể ghi được $m - 1$ điểm nếu đóng vai Người trì hoãn trong trò chơi đó, bằng cách sử dụng chiến lược sau đây do Massimo Lauria đề xuất: Tại mỗi bước ta biết một tập có thứ tự $S$ gồm các phần tử, được coi là "nhỏ"; ban đầu $S = \emptyset$, và ta sẽ có $S = \{j_1, \dots, j_s\}$ khi điểm số của chúng ta là $s$. Giả sử Người chứng minh truy vấn $x_{jk}$, và $s < m - 2$. Nếu $j = k$, lẽ tự nhiên ta đáp lại rằng $x_{jk} \leftarrow 0$. Ngược lại, nếu $j \notin S$ và $k \notin S$, ta đáp $x_{jk} \leftarrow *$; sau đó $s \leftarrow s + 1$, và $j_s \leftarrow j$ hoặc $k$ tùy theo việc Người chứng minh chỉ định $x_{jk} \leftarrow 1$ hay $x_{jk} \leftarrow 0$. Ngược lại, nếu $j \in S$ và $k \notin S$, ta đáp $x_{jk} \leftarrow 1$; nếu $j \notin S$ và $k \in S$, ta đáp $x_{jk} \leftarrow 0$. Cuối cùng, nếu $j = j_a \in S$ và $k = j_b \in S$, ta đáp $x_{jk} \leftarrow [a < b]$. Các câu trả lời này luôn làm thỏa mãn (99) và (100). Và không có mệnh đề nào của (101) trở thành sai cho đến khi Người trì hoãn cuối cùng được hỏi một câu hỏi với $s = m - 2$. Khi đó câu trả lời $x_{jk} \leftarrow *$ giành thêm một điểm nữa. Ta đã chứng minh được

**Định lý R.** *Mọi cây bác bỏ cho các mệnh đề (99), (100), (101) đều biểu diễn ít nhất $2^{m-1} - 1$ bước hợp giải.* $\blacksquare$

Mặt khác, các mệnh đề đó thực sự có một *dag* bác bỏ với kích thước $O(m^3)$. Gọi $I_j$ và $T_{ijk}$ lần lượt đại diện cho các tiên đề phản phản xạ và bắc cầu (99) và (100); và đặt $M_{jk} = x_{j1} \lor \dots \lor x_{jk}$, sao cho (101) là $M_{jm}$. Khi đó ta có

$$M_{im} \diamond T_{imk} \;=\; M_{i(m-1)} \lor \bar{x}_{mk}, \qquad \text{với } 1 \le i, k < m. \tag{102}$$

Gọi mệnh đề mới này là $M'_{imk}$, giờ đây ta có thể suy ra

$$M_{j(m-1)} \;=\; \bigl(\bigl(\cdots\bigl((M_{mm} \diamond M'_{jm1}) \diamond M'_{jm2}\bigr) \diamond \cdots\bigr) \diamond M'_{jm(m-1)}\bigr) \diamond I_m,$$

với $1 \le j < m$. Do đó $(m - 1)^2 + (m - 1)m$ phép hợp giải về bản chất đã rút gọn $m$ xuống còn $m - 1$. Cuối cùng ta có thể suy ra $M_{11}$; sau đó $M_{11} \diamond I_1 = \epsilon$. [Phép bác bỏ thanh lịch này là của G. Stålmarck, *Acta Informatica* **33** (1996), 277–280.]

Nhân tiện, phương pháp mà ta vừa sử dụng để thu được $M_{j(m-1)}$ từ $M_{mm}$ là một trường hợp đặc biệt của một công thức tổng quát hữu ích được gọi là *siêu hợp giải* (*hyperresolution*) vốn dễ dàng được chứng minh bằng quy nạp theo $r$:

$$\begin{aligned}
\bigl(\cdots\bigl((C_0 \lor x_1 \lor \dots \lor x_r) \diamond (C_1 \lor \bar{x}_1)\bigr) \diamond \cdots\bigr) &\diamond (C_r \lor \bar{x}_r) \\
&= C_0 \lor C_1 \lor \dots \lor C_r. \tag{103}
\end{aligned}$$

<!-- [Vol. 4B | Book Page 241 | PDF Page 261] -->
<a id="page-241"></a>

#### \*Các cận dưới cho hợp giải tổng quát.

Hãy thay đổi góc nhìn của chúng ta một chút: Thay vì hình dung một phép chứng minh bằng hợp giải như một đồ thị có hướng, ta có thể nghĩ về nó như một *dây chuyền hợp giải* (*resolution chain*) "đường thẳng", tương tự như các dây chuyền cộng của Mục 4.6.3 và các dây chuyền Boole của Mục 7.1.2. Một dây chuyền hợp giải dựa trên $m$ tiên đề $C_1$, $\dots$, $C_m$ nối thêm các mệnh đề bổ sung $C_{m+1}$, $\dots$, $C_{m+r}$, mà mỗi mệnh đề trong số đó thu được bằng cách hợp giải hai mệnh đề đứng trước của dây chuyền. Một cách hình thức, ta có

$$C_i \;=\; C_{j(i)} \diamond C_{k(i)}, \qquad \text{với } m + 1 \le i \le m + r, \tag{104}$$

trong đó $1 \le j(i) < i$ và $1 \le k(i) < i$. Đó là một *dây chuyền bác bỏ* (*refutation chain*) cho $C_1$, $\dots$, $C_m$ nếu $C_{m+r} = \epsilon$. Chẳng hạn, cây trong Hình 91 mang lại dây chuyền bác bỏ

$$12\bar{3},\, 23\bar{4},\, 341,\, 4\bar{1}2,\, \bar{1}\bar{2}3,\, \bar{2}\bar{3}4,\, \bar{3}\bar{4}\bar{1},\, \bar{4}1\bar{2},\, 123,\, 1\bar{2}4,\, \bar{1}2\bar{4},\, \bar{1}\bar{2}\bar{3},\, 12,\, 1\bar{2},\, \bar{1}2,\, \bar{1}\bar{2},\, 1,\, \bar{1},\, \epsilon$$

cho các tiên đề (6); và có nhiều cách khác để bác bỏ các tiên đề đó, chẳng hạn như

$$12\bar{3},\, 23\bar{4},\, 341,\, 4\bar{1}2,\, \bar{1}\bar{2}3,\, \bar{2}\bar{3}4,\, \bar{3}\bar{4}\bar{1},\, \bar{4}1\bar{2},\, 1\bar{2}\bar{3},\, 1\bar{3},\, 14,\, \bar{3}\bar{4},\, 24,\, 2\bar{4},\, 2,\, \bar{1}3,\, \bar{3}4,\, 1\bar{4},\, \bar{3},\, 1,\, \bar{1},\, \epsilon. \tag{105}$$

Dây chuyền này khá khác với Hình 91, và có lẽ đẹp hơn: Nó có nhiều hơn ba bước, nhưng sau khi tạo thành '$1\bar{2}\bar{3}$' nó chỉ xây dựng các mệnh đề rất ngắn.

Chỉ một lát nữa thôi, ta sẽ thấy rằng các mệnh đề ngắn có ý nghĩa sống còn nếu ta muốn có các dây chuyền ngắn. Sự kiện đó hóa ra rất quan trọng khi ta cố gắng chứng minh rằng một số họ tiên đề dễ hiểu nhất định về bản chất là khó hơn (99), (100), và (101), theo nghĩa là chúng không thể bị bác bỏ bằng một dây chuyền có kích thước đa thức.

Hãy xét, chẳng hạn, "nguyên lý chuồng bồ câu" ("pigeonhole principle") nổi tiếng, phát biểu rằng $m + 1$ con chim bồ câu không thể nhét vừa vào $m$ cái lỗ cỡ chim bồ câu. Nếu $x_{jk}$ có nghĩa là chim bồ câu $j$ chiếm lỗ $k$, với $0 \le j \le m$ và $1 \le k \le m$, thì các mệnh đề không thỏa mãn được có liên quan là

$$\begin{align}
(x_{j1} \lor x_{j2} \lor \dots \lor x_{jm}), &\qquad \text{với } 0 \le j \le m; \tag{106} \\
(\bar{x}_{ik} \lor \bar{x}_{jk}), &\qquad \text{với } 0 \le i < j \le m \text{ và } 1 \le k \le m. \tag{107}
\end{align}$$

("Mỗi con chim bồ câu đều có một cái lỗ, nhưng không có cái lỗ nào chứa nhiều hơn một con chim bồ câu.") Các mệnh đề này đã làm tăng thêm danh tiếng của nguyên lý chuồng bồ câu trong suốt những năm 1980, khi Armin Haken [*Theoretical Computer Science* **39** (1985), 297–308] chứng minh rằng chúng không có dây chuyền bác bỏ ngắn nào. Kết quả của ông đã đánh dấu lần đầu tiên mà một tập mệnh đề *bất kỳ* được chỉ ra là khó giải (intractable) đối với phép hợp giải nói chung.

> *Chắc chắn tuyệt đối phải có hai người có số sợi tóc bằng nhau.*
> — JEAN APPIER HANZELET, *Recreation Mathematicque* (1624)

Phép chứng minh ban đầu của Haken khá phức tạp. Nhưng các cách tiếp cận đơn giản hơn cuối cùng đã được tìm ra, đạt đến đỉnh cao với một phương pháp của E. Ben-Sasson và A. Wigderson [*JACM* **48** (2001), 149–169], dựa trên độ dài mệnh đề và áp dụng được cho nhiều tập tiên đề khác. Nếu $\alpha$ là một dãy mệnh đề bất kỳ, ta hãy nói rằng *bề rộng* (*width*) của nó, viết là $w(\alpha)$, là độ dài của mệnh đề hoặc các mệnh đề dài nhất của nó. Hơn nữa, nếu $\alpha_0 = (C_1, \dots, C_m)$, ta viết $w(\alpha_0 \vdash \epsilon)$ cho giá trị nhỏ nhất của $w(\alpha)$ trên tất cả các dây chuyền bác bỏ $\alpha = (C_1, \dots, C_{m+r})$ cho $\alpha_0$, và $\|\alpha_0 \vdash \epsilon\|$ cho độ dài nhỏ nhất $r$ của tất cả các dây chuyền như vậy. Bổ đề sau đây là chìa khóa để chứng minh các cận dưới bằng chiến lược của Ben-Sasson và Wigderson:

<!-- [Vol. 4B | Book Page 242 | PDF Page 262] -->
<a id="page-242"></a>

**Bổ đề B.** $\|\alpha_0 \vdash \epsilon\| \ge e^{(w(\alpha_0 \vdash \epsilon) - 1)^2 / (8n)} - 2$, *đối với các mệnh đề theo $n \ge w(\alpha_0)^2$ biến.*

Như vậy sẽ có sự tăng trưởng hàm mũ nếu ta có $w(\alpha_0) = O(1)$ và $w(\alpha_0 \vdash \epsilon) = \Omega(n)$.

*Chứng minh.* Gọi $\alpha = (C_1, \dots, C_{m+r})$ là một phép bác bỏ của $\alpha_0$ với $r = \|\alpha_0 \vdash \epsilon\|$. Ta sẽ nói rằng một mệnh đề là "béo" ("fat") nếu độ dài của nó từ $W$ trở lên, trong đó $W \ge w(\alpha_0)$ là một tham số sẽ được đặt sau. Nếu $\alpha \setminus \alpha_0$ chứa $f$ mệnh đề béo, thì các mệnh đề đó chứa ít nhất $Wf$ literal; do đó có một literal $l$ nào đó xuất hiện trong ít nhất $Wf/(2n)$ mệnh đề trong số chúng.

Bây giờ $\alpha|l$, dây chuyền thu được bằng cách thay mỗi mệnh đề $C_j$ bằng $C_j|l$, là một phép bác bỏ của $\alpha_0|l$ có chứa tối đa $\lfloor \rho f\rfloor$ mệnh đề béo, trong đó $\rho = 1 - W/(2n)$. (Mệnh đề $C_j|l$ sẽ là $\wp$ nếu $l \in C_j$, tức là hằng đúng và trên thực tế là vắng mặt.)

Giả sử $f < \rho^{-b}$ đối với một số nguyên $b$ nào đó. Ta sẽ chứng minh, bằng quy nạp theo $b$ và thứ cấp theo tổng độ dài của tất cả các mệnh đề, rằng có một phép bác bỏ $\beta$ của $\alpha_0$ sao cho $w(\beta) \le W + b$. Khẳng định này nghiệm đúng khi $b = 0$, vì $W \ge w(\alpha_0)$. Nếu $b > 0$, có một phép bác bỏ $\beta_0$ của $\alpha_0|l$ với $w(\beta_0) \le W + b - 1$, khi ta chọn $l$ như trên, bởi vì $\rho f < \rho^{1-b}$ và $\alpha|l$ bác bỏ $\alpha_0|l$. Khi đó ta có thể lập một dây chuyền hợp giải $\beta_1$ suy ra $\bar{l}$ từ $\alpha_0$, bằng cách chèn $\bar{l}$ một cách thích hợp vào các mệnh đề của $\beta_0$. Và có một dây chuyền đơn giản $\beta_2$ suy ra các mệnh đề của $\alpha_0|\bar{l}$ từ $\alpha_0$ và $\bar{l}$. Cũng có một phép bác bỏ $\beta_3$ của $\alpha_0|\bar{l}$ với $w(\beta_3) \le W + b$, theo giả thiết quy nạp, bởi vì $\alpha|\bar{l}$ bác bỏ $\alpha_0|\bar{l}$. Do đó tổ hợp $\beta = \{\beta_1, \beta_2, \beta_3\}$ bác bỏ $\alpha_0$, với

$$w(\beta) = \max\bigl(w(\beta_0) + 1, w(\beta_2), w(\beta_3)\bigr) \le \max\bigl(W + b, w(\alpha_0), W + b\bigr) = W + b.$$

Cuối cùng, bài tập 238 chọn $W$ sao cho ta nhận được cận như đã khẳng định. $\blacksquare$

Các tiên đề chim bồ câu quá rộng nên không thể đưa trực tiếp vào Bổ đề B. Nhưng Ben-Sasson và Wigderson đã nhận thấy rằng một phiên bản đơn giản hóa của các tiên đề đó, chỉ liên quan đến các mệnh đề của 5SAT, bản thân nó đã là khó giải rồi.

Hãy lưu ý rằng ta có thể coi biến $x_{jk}$ như chỉ báo cho sự hiện diện của một cạnh nối giữa $a_j$ và $b_k$ trong một đồ thị hai phía trên các đỉnh $A = \{a_0, \dots, a_m\}$ và $B = \{b_1, \dots, b_m\}$. Điều kiện (106) nói rằng mỗi $a_j$ có bậc $\ge 1$, trong khi điều kiện (107) nói rằng mỗi $b_k$ có bậc $\le 1$. Tuy nhiên, có một đồ thị hai phía $G_0$ trên các đỉnh đó mà mỗi $a_j$ có bậc $\le 5$ và thỏa mãn điều kiện "mở rộng" ("expansion") mạnh mẽ sau đây:

$$\textit{Mọi tập con } A' \subseteq A \textit{ với } |A'| \le m/3000 \textit{ đều có } |\partial A'| \ge |A'| \textit{ trong } G_0. \tag{108}$$

Ở đây $\partial A'$ ký hiệu biên hai phía của $A'$, cụ thể là tập hợp tất cả các $b_k$ có đúng một đỉnh láng giềng trong $A'$.

Cho một đồ thị $G_0$ như vậy, mà sự tồn tại của nó được chứng minh (một cách phi kiến tạo) trong bài tập 240, ta có thể phát biểu một *nguyên lý chuồng bồ câu thu hẹp* (*restricted pigeonhole principle*), mà theo đó các mệnh đề chuồng bồ câu là không thỏa mãn được nếu ta đòi hỏi thêm $\bar{x}_{jk}$ bất cứ khi nào $a_j \not\!\text{---}\, b_k$ trong $G_0$.

Gọi $\alpha(G_0)$ ký hiệu các mệnh đề thu được, khi các tiên đề (106) và (107) được đặt điều kiện trên tất cả các literal $\bar{x}_{jk}$ như vậy. Khi đó $w(\alpha(G_0)) \le 5$, và còn lại tối đa $5m + 5$ biến $x_{jk}$ chưa được chỉ định. Bổ đề B cho ta biết rằng tất cả các dây chuyền bác bỏ cho $\alpha(G_0)$ đều có độ dài $\exp\Omega(m)$ nếu ta có thể chứng minh rằng tất cả chúng đều có bề rộng $\Omega(m)$. Định lý của Haken, vốn khẳng định rằng tất cả các dây chuyền bác bỏ cho (106) và (107) cũng có độ dài $\exp\Omega(m)$, sẽ được suy ra ngay, bởi vì bất kỳ phép bác bỏ ngắn nào cũng sẽ mang lại một phép bác bỏ ngắn của $\alpha(G_0)$ sau khi đặt điều kiện trên các $\bar{x}_{jk}$.

<!-- [Vol. 4B | Book Page 243 | PDF Page 263] -->
<a id="page-243"></a>

Như vậy kết quả sau đây mang lại cho câu chuyện của chúng ta một cái kết có hậu:

**Định lý B.** *Các tiên đề chuồng bồ câu thu hẹp $\alpha(G_0)$ có bề rộng bác bỏ*

$$w(\alpha(G_0) \vdash \epsilon) \ge m/6000. \tag{109}$$

*Chứng minh.* Ta có thể gán một độ đo độ phức tạp cho mỗi mệnh đề $C$ bằng cách định nghĩa

$$\mu(C) = \min\bigl\{\,|A'| \;\big|\; A' \subseteq A \text{ và } \alpha(A') \vdash C\,\bigr\}. \tag{110}$$

Ở đây $\alpha(A')$ là tập các "tiên đề chim bồ câu" (106) với $a_j \in A'$, cùng với tất cả các "tiên đề lỗ" (107); và $\alpha(A') \vdash C$ có nghĩa là mệnh đề $C$ có thể được chứng minh bằng hợp giải khi bắt đầu chỉ với các tiên đề đó. Nếu $C$ là một trong các tiên đề chim bồ câu, định nghĩa này làm cho $\mu(C) = 1$, bởi vì ta có thể đặt $A' = \{a_j\}$. Và nếu $C$ là một tiên đề lỗ, hiển nhiên $\mu(C) = 0$. Luật dưới cộng tính (subadditive law)

$$\mu(C' \diamond C'') \;\le\; \mu(C') + \mu(C'') \tag{111}$$

cũng nghiệm đúng, bởi vì một phép chứng minh của $C' \diamond C''$ cần tối đa các tiên đề của $\alpha(A') \cup \alpha(A'')$ nếu $C'$ suy ra từ $\alpha(A')$ và $C''$ suy ra từ $\alpha(A'')$.

Ta có thể giả sử rằng $m \ge 6000$. Và ta phải có $\mu(\epsilon) > m/3000$, do điều kiện mở rộng mạnh (108). (Xem bài tập 241.) Do đó mọi phép bác bỏ của $\alpha(G_0)$ đều phải chứa một mệnh đề $C$ với $m/6000 \le \mu(C) < m/3000$; quả thực, mệnh đề đầu tiên $C_j$ có $\mu(C_j) \ge m/6000$ sẽ thỏa mãn điều kiện này, theo (111).

Gọi $A'$ là một tập các đỉnh với $|A'| = \mu(C)$ và $\alpha(A') \vdash C$. Đồng thời gọi $b_k$ là một phần tử bất kỳ của $\partial A'$, với $a_j$ là đỉnh láng giềng duy nhất của nó trong $A'$. Vì $|A' \setminus a_j| < \mu(C)$, phải có một phép gán các biến làm thỏa mãn tất cả các tiên đề của $\alpha(A' \setminus a_j)$, nhưng làm sai $C$ và tiên đề chim bồ câu cho $j$. Phép gán đó không đặt hai con chim bồ câu nào vào cùng một lỗ, và nó xếp chỗ cho mọi con chim bồ câu của $A' \setminus a_j$.

Bây giờ giả sử $C$ không chứa bất kỳ literal nào có dạng $x_{j'k}$ hoặc $\bar{x}_{j'k}$, với bất kỳ $a_{j'} \in A$ nào. Khi đó ta có thể đặt $x_{j'k} \leftarrow 0$ với mọi $j'$, mà không làm sai bất kỳ tiên đề nào của $\alpha(A' \setminus a_j)$; và sau đó ta có thể làm cho các tiên đề của $\alpha(\{a_j\})$ trở thành đúng bằng cách đặt $x_{jk} \leftarrow 1$. Nhưng sự thay đổi đó đối với phép gán sẽ vẫn để lại $C$ là sai, mâu thuẫn với giả định của chúng ta rằng $\alpha(A') \vdash C$. Do đó $C$ chứa một $\pm x_{j'k}$ nào đó ứng với mỗi $b_k \in \partial A'$; và ta phải có $w(C) \ge |\partial A'| \ge m/6000$. $\blacksquare$

Một phép chứng minh tương tự thiết lập một cận dưới tuyến tính lên bề rộng bác bỏ, từ đó suy ra một cận dưới hàm mũ lên độ dài bác bỏ, của hầu hết mọi thực thể 3SAT ngẫu nhiên với $n$ biến và $\lfloor\alpha n\rfloor$ mệnh đề, đối với $\alpha$ cố định khi $n \to \infty$ (xem bài tập 243), một định lý của V. Chvátal và E. Szemerédi [*JACM* **35** (1988), 759–768].

*Ghi chú lịch sử:* Các phép chứng minh bằng hợp giải, trong bối cảnh tổng quát hơn của logic bậc nhất, đã được giới thiệu bởi J. A. Robinson trong *JACM* **12** (1965), 23–41. [Chúng cũng tương đương với "quy tắc cắt cho các hệ thức kéo theo" ("cut rule for sequents") của G. Gentzen, *Mathematische Zeitschrift* **39** (1935), 176–210, III.1.21.] Lấy cảm hứng từ bài báo của Robinson, Gregory Tseytin đã phát triển các kỹ thuật không tầm thường đầu tiên để chứng minh các cận dưới lên độ dài của các phép chứng minh hợp giải, dựa trên các tiên đề đồ thị không thỏa mãn được sẽ được xem xét trong bài tập 245. Các bài giảng năm 1966 của ông đã được xuất bản trong Tập 8 của Kỷ yếu Xê-mi-na Toán học thuộc Viện Toán học Steklov (1968); xem bản dịch tiếng Anh của A. O. Slisenko, *Studies in Constructive Mathematics and Mathematical Logic*, phần 2 (1970), 115–125.

<!-- [Vol. 4B | Book Page 244 | PDF Page 264] -->
<a id="page-244"></a>

Tseytin đã chỉ ra rằng có một cách đơn giản để vượt qua các cận dưới mà ông đã chứng minh cho các bài toán định hướng đồ thị của mình, bằng cách cho phép các kiểu bước chứng minh mới: Cho một tập tiên đề bất kỳ $F$, ta có thể đưa vào một biến mới $z$ không xuất hiện ở bất kỳ đâu trong $F$, và thêm vào ba mệnh đề mới $G = \{xz, yz, \bar{x}\bar{y}\bar{z}\}$; ở đây $x$ và $y$ là các literal tùy ý của $F$. Rõ ràng là $F$ thỏa mãn được khi và chỉ khi $F \cup G$ thỏa mãn được, bởi vì $G$ về bản chất nói rằng $z = \operatorname{NAND}(x, y)$. Việc thêm vào các biến mới theo cách này phần nào tương tự như việc sử dụng các bổ đề khi chứng minh một định lý, hoặc như việc đưa một bộ nhớ đệm ghi nhớ (memo cache) vào trong một chương trình máy tính.

Phương pháp của ông, được gọi là *hợp giải mở rộng* (*extended resolution*), có thể nhanh hơn rất nhiều so với hợp giải thuần túy. Ví dụ, nó cho phép các mệnh đề chuồng bồ câu (106) và (107) bị bác bỏ chỉ trong $O(m^4)$ bước (xem bài tập 237). Nó dường như không giúp ích được nhiều đối với một số lớp bài toán khác chẳng hạn như 3SAT ngẫu nhiên; nhưng biết đâu đấy?

#### Giải SAT thông qua hợp giải.

Khái niệm hợp giải cũng gợi mở những cách thức thay thế để giải các bài toán thỏa mãn. Trước hết, ta có thể sử dụng nó để khử các biến: Nếu $F$ là một tập mệnh đề bất kỳ trên $n$ biến, và nếu $x$ là một trong các biến đó, ta có thể xây dựng một tập mệnh đề $F'$ trên $n - 1$ biến còn lại sao cho $F$ thỏa mãn được khi và chỉ khi $F'$ thỏa mãn được. Ý tưởng đơn giản là hợp giải mọi mệnh đề có dạng $x \lor A'$ với mọi mệnh đề có dạng $\bar{x} \lor A''$, rồi sau đó loại bỏ các mệnh đề ban đầu đó đi.

Ví dụ, hãy xét sáu mệnh đề sau đây theo bốn biến:

$$1234,\; 1\bar{2},\; \bar{1}\bar{2}\bar{3},\; \bar{1}3,\; 2\bar{3},\; 3\bar{4}. \tag{112}$$

Ta có thể khử biến $x_4$ bằng cách lập $1234 \diamond 3\bar{4} = 123$. Sau đó ta có thể khử $x_3$ bằng cách hợp giải $123$ và $\bar{1}3$ với $\bar{1}\bar{2}\bar{3}$ và $2\bar{3}$:

$$123 \diamond \bar{1}\bar{2}\bar{3} = \wp, \quad 123 \diamond 2\bar{3} = 12, \quad \bar{1}3 \diamond \bar{1}\bar{2}\bar{3} = \bar{1}\bar{2}, \quad \bar{1}3 \diamond 2\bar{3} = \bar{1}2.$$

Bây giờ ta còn lại $\{12, 1\bar{2}, \bar{1}2, \bar{1}\bar{2}\}$, bởi vì hằng đúng $\wp$ biến mất. Việc khử $x_2$ cho ta $\{1, \bar{1}\}$, và việc khử $x_1$ cho ta $\{\epsilon\}$; do đó (112) là không thỏa mãn được.

Phương pháp này, vốn ban đầu được đề xuất để tính tay bởi E. W. Samson và R. K. Mueller vào năm 1955, hoạt động tuyệt đẹp trên các bài toán nhỏ. Nhưng tại sao nó lại hợp lệ? Có (ít nhất) hai cách hay để hiểu lý do. Thứ nhất, dễ thấy rằng $F'$ thỏa mãn được bất cứ khi nào $F$ thỏa mãn được, bởi vì $C' \diamond C''$ đúng bất cứ khi nào cả $C'$ lẫn $C''$ đều đúng. Ngược lại, nếu $F'$ được thỏa mãn bởi một cách đặt giá trị nào đó cho $n - 1$ biến còn lại, thì cách đặt đó hoặc phải làm thỏa mãn $A'$ đối với mọi mệnh đề có dạng $x \lor A'$, hoặc phải làm thỏa mãn $A''$ đối với mọi mệnh đề có dạng $\bar{x} \lor A''$. (Nếu không thì cả $A'$ lẫn $A''$ đều không được thỏa mãn, đối với một $A'$ nào đó và một $A''$ nào đó, và mệnh đề $A' \lor A''$ trong $F'$ sẽ sai.) Do đó ít nhất một trong hai cách đặt $x \leftarrow 0$ hoặc $x \leftarrow 1$ sẽ làm thỏa mãn $F$.

Một cách hay khác để hiểu phép khử biến là lưu ý rằng nó tương ứng với việc khử một lượng từ tồn tại (xem bài tập 248).

Giả sử có $p$ mệnh đề của $F$ chứa $x$ và $q$ mệnh đề chứa $\bar{x}$. Khi đó việc khử $x$ sẽ mang lại cho ta tối đa $pq$ mệnh đề mới, trong trường hợp xấu nhất; vì vậy $F'$ sẽ không có nhiều mệnh đề hơn so với $F$, bất cứ khi nào $pq \le p + q$, tức là khi $(p - 1)(q - 1) \le 1$. Điều kiện này hiển nhiên nghiệm đúng bất cứ khi nào $p = 0$ hoặc $q = 0$; quả thực, ta đã gọi $x$ là một "literal thuần" khi những trường hợp như vậy nảy sinh trong Thuật toán A. Điều kiện này cũng nghiệm đúng bất cứ khi nào $p = 1$ hoặc $q = 1$, và ngay cả khi $p = q = 2$.

<!-- [Vol. 4B | Book Page 245 | PDF Page 265] -->
<a id="page-245"></a>

Hơn nữa, không phải lúc nào ta cũng nhận được đủ $pq$ mệnh đề mới. Một số mệnh đề hợp giải có thể hóa ra là hằng đúng, như ở trên; những mệnh đề khác có thể bị bao hàm (subsumed) bởi các mệnh đề hiện có. (Mệnh đề $C$ được gọi là *bao hàm* (*subsume*) một mệnh đề khác $C'$ nếu $C \subseteq C'$, theo nghĩa là mọi literal của $C$ đều xuất hiện trong $C'$. Trong những trường hợp như vậy ta có thể loại bỏ $C'$ một cách an toàn.) Và một số mệnh đề hợp giải cũng có thể bao hàm các mệnh đề hiện có.

Do đó việc khử biến lặp đi lặp lại không phải lúc nào cũng làm cho tập mệnh đề bị bùng nổ. Tuy nhiên, trong trường hợp xấu nhất, nó có thể khá kém hiệu quả.

Vào tháng 1 năm 1972, Stephen Cook đã chỉ cho các sinh viên của mình tại Đại học Toronto một cách khá khác biệt để vận dụng phép hợp giải trong việc giải SAT. Thủ tục thanh lịch của ông, được ông gọi là "Phương pháp I," về bản chất học các mệnh đề mới bằng cách thực hiện hợp giải theo yêu cầu:

**Thuật toán I** (*Thỏa mãn được bằng học mệnh đề*). Cho $m$ mệnh đề khác rỗng $C_1 \land \dots \land C_m$ trên $n$ biến Boole $x_1\dots x_n$, thuật toán này hoặc chứng minh chúng không thỏa mãn được hoặc tìm ra các literal phân biệt chặt $l_1\dots l_n$ làm thỏa mãn tất cả chúng. Trong quá trình đó, các mệnh đề mới có thể được sinh ra bằng phép hợp giải (và khi đó $m$ sẽ tăng lên).
- **I1.** [Khởi tạo.] Đặt $d \leftarrow 0$.
- **I2.** [Tiến lên.] Nếu $d = n$, kết thúc thành công (các literal $\{l_1, \dots, l_d\}$ làm thỏa mãn $\{C_1, \dots, C_m\}$). Ngược lại đặt $d \leftarrow d + 1$, và gọi $l_d$ là một literal phân biệt chặt với $l_1$, $\dots$, $l_{d-1}$.
- **I3.** [Tìm $C_i$ bị làm sai.] Nếu không có mệnh đề nào trong số $C_1$, $\dots$, $C_m$ bị làm sai bởi $\{l_1, \dots, l_d\}$, quay lại I2. Ngược lại gọi $C_i$ là một mệnh đề bị làm sai.
- **I4.** [Tìm $C_j$ bị làm sai.] (Tại thời điểm này ta có $\bar{l}_d \in C_i \subseteq \{\bar{l}_1, \dots, \bar{l}_d\}$, nhưng không có mệnh đề nào nằm trong $\{\bar{l}_1, \dots, \bar{l}_{d-1}\}$.) Đặt $l_d \leftarrow \bar{l}_d$. Nếu không có mệnh đề nào trong số $C_1$, $\dots$, $C_m$ bị làm sai bởi $\{l_1, \dots, l_d\}$, quay lại I2. Ngược lại gọi $\bar{l}_d \in C_j \subseteq \{\bar{l}_1, \dots, \bar{l}_d\}$.
- **I5.** [Hợp giải.] Đặt $m \leftarrow m + 1$, $C_m \leftarrow C_i \diamond C_j$. Kết thúc không thành công nếu $C_m$ rỗng. Ngược lại đặt $d \leftarrow \max\{\,t \mid \bar{l}_t \in C_m\,\}$, $i \leftarrow m$, và quay lại I4. $\blacksquare$

Ở bước I5, mệnh đề mới $C_m$ không thể bị bao hàm bởi bất kỳ mệnh đề đứng trước $C_k$ nào với $k < m$, bởi vì $C_i \diamond C_j \subseteq \{\bar{l}_1, \dots, \bar{l}_{d-1}\}$. Do đó, nói riêng, không có mệnh đề nào được sinh ra hai lần, và thuật toán buộc phải kết thúc.

Mô tả này cố tình để mở một cách mơ hồ khi sử dụng từ "gọi" ("let") ở các bước I2, I3, và I4: *Bất kỳ* literal khả dụng $l_d$ nào cũng có thể được chọn ở bước I2, và *bất kỳ* các mệnh đề bị làm sai $C_i$ và $C_j$ nào cũng có thể được chọn ở các bước I3 và I4, mà không làm cho phương pháp bị thất bại. Như vậy Thuật toán I thực chất đại diện cho một họ các thuật toán, tùy thuộc vào những heuristic nào được sử dụng để thực hiện các lựa chọn đó.

Ví dụ, Cook đã đề xuất cách sau đây ("Phương pháp IA") để chọn $l_d$ ở bước I2: Chọn một literal xuất hiện thường xuyên nhất trong tập hợp các mệnh đề hiện chưa được thỏa mãn mà có ít literal chưa được chỉ định nhất. Khi được áp dụng cho sáu mệnh đề (112), quy tắc này sẽ đặt $l_1 \leftarrow 3$ và $l_2 \leftarrow 2$ và $l_3 \leftarrow 1$; sau đó bước I3 sẽ thấy $C_i = \bar{1}\bar{2}\bar{3}$ sai. Vì vậy bước I4 sẽ đặt $l_3 \leftarrow \bar{1}$ và thấy $C_j = 1\bar{2}$ sai, và bước I5 sẽ học được $C_7 = \bar{2}\bar{3}$. (Xem bài tập 249 để biết diễn biến tiếp theo.)

Mối quan tâm chính của Cook khi giới thiệu Thuật toán I là cực tiểu hóa số lượng các bước hợp giải; ông không đặc biệt quan tâm đến việc cực tiểu hóa thời gian chạy. Các thí nghiệm tiếp theo của R. A. Reckhow [Luận án Tiến sĩ

<!-- [Vol. 4B | Book Page 246 | PDF Page 266] -->
<a id="page-246"></a>

(ĐH Toronto, 1976), 81–84] đã chỉ ra rằng, quả thực, các phép bác bỏ hợp giải tương đối ngắn đã được tìm thấy bằng cách tiếp cận này. Hơn nữa, bài tập 251 chứng minh rằng Thuật toán I có thể xử lý các mệnh đề chống-phần-tử-cực-đại (99)–(101) trong thời gian đa thức; như vậy nó đè bẹp hành vi hàm mũ vốn được thể hiện bởi tất cả các thuật toán dựa trên quay lui cho bài toán này (xem Định lý R).

Mặt khác, Thuật toán I thực sự có xu hướng làm đầy bộ nhớ bằng vô số mệnh đề mới khi được áp dụng cho các bài toán lớn, và không có cách hiển nhiên nào để xử lý các mệnh đề đó một cách hiệu quả. Do đó phương pháp của Cook dường như không có tầm quan trọng thực tiễn, và nó vẫn không được công bố trong suốt hơn bốn mươi năm.

#### Học mệnh đề hướng xung đột (Conflict driven clause learning).

Thuật toán I minh chứng cho sự kiện là những lựa chọn literal không thành công có thể dẫn dắt ta khám phá ra các mệnh đề mới có giá trị, qua đó làm tăng thêm hiểu biết của chúng ta về các đặc trưng của một bài toán. Khi ý tưởng đó được tái khám phá từ một góc nhìn khác vào những năm 1990, nó đã chứng tỏ tính cách mạng của mình: Các thực thể công nghiệp quan trọng của SAT với hàng nhiều nghìn hoặc thậm chí hàng triệu biến đột nhiên trở nên khả thi lần đầu tiên trong lịch sử.

Tên gọi bộ giải CDCL thường được đặt cho các phương pháp mới này, bởi vì chúng dựa trên "học mệnh đề hướng xung đột" ("conflict driven clause learning") thay vì dựa trên quay lui cổ điển. Một bộ giải CDCL chia sẻ nhiều khái niệm với các thuật toán DPLL mà ta đã thấy; tuy nhiên nó đủ khác biệt để ta có thể hiểu nó tốt nhất bằng cách phát triển các ý tưởng lại từ đầu. Thay vì ngầm định thám sát một cây tìm kiếm như Hình 82, một bộ giải CDCL được xây dựng trên khái niệm về một *vết* (*trail*), vốn là một dãy $L_0 L_1\dots L_{F-1}$ gồm các literal phân biệt chặt không làm sai bất kỳ mệnh đề nào. Ta có thể bắt đầu với $F = 0$ (vết rỗng). Khi quá trình tính toán tiếp diễn, nhiệm vụ của chúng ta là kéo dài vết hiện tại cho đến khi $F = n$, qua đó giải được bài toán, hoặc chứng minh rằng không tồn tại nghiệm nào, về bản chất bằng cách học được rằng mệnh đề rỗng là đúng.

Giả sử có một mệnh đề $c$ có dạng $l \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$, trong đó từ $a_1$ đến $a_k$ đều nằm trong vết nhưng $l$ thì không. Các literal trong vết đang được tạm thời giả sử là đúng, và $c$ phải được thỏa mãn; vì vậy ta bị ép buộc phải làm cho $l$ đúng. Do đó, trong những trường hợp như vậy, ta nối thêm $l$ vào vết hiện tại và nói rằng $c$ là "lý do" ("reason") của nó. (Phép toán này tương đương với cái mà ta đã gọi là "lan truyền đơn vị" trong các thuật toán trước đó; các thuật toán đó trên thực tế đã loại bỏ các literal $\bar{a}_1$, $\dots$, $\bar{a}_k$ khi chúng trở thành sai, qua đó để lại một mình $l$ như một "đơn vị". Nhưng góc nhìn mới của chúng ta giữ nguyên vẹn từng mệnh đề $c$, và biết tất cả các literal của nó.) Một *xung đột* (*conflict*) xảy ra nếu literal bù $\bar{l}$ đã có mặt sẵn trong vết rồi, bởi vì $l$ không thể vừa đúng lại vừa sai; nhưng tạm thời lúc này ta hãy giả sử rằng không có xung đột nào nảy sinh, để $l$ có thể được nối thêm một cách hợp lệ bằng cách đặt $L_F \leftarrow l$ và $F \leftarrow F + 1$.

Nếu không tồn tại mệnh đề ép buộc nào như vậy, và nếu $F < n$, ta chọn một literal phân biệt mới theo một cách heuristic nào đó, và ta nối thêm nó vào vết hiện tại với một "lý do" là $\Lambda$. Những literal như vậy được gọi là *các quyết định* (*decisions*). Chúng phân hoạch vết thành một dãy *các mức* (*levels*) quyết định, mà ranh giới của chúng có thể được chỉ ra bởi một dãy các chỉ số với $0 = i_0 \le i_1 < i_2 < i_3 < \dots$; literal $L_t$ thuộc về mức $d$ khi và chỉ khi $i_d \le t < i_{d+1}$. Mức 0, ở đầu của vết, là một mức đặc biệt: Nó chứa các literal bị ép buộc bởi các mệnh đề có độ dài 1, nếu tồn tại các mệnh đề như vậy. Bất kỳ các literal nào như thế đều đúng một cách vô điều kiện. Mọi mức khác đều bắt đầu bằng đúng một quyết định.

<!-- [Vol. 4B | Book Page 247 | PDF Page 267] -->
<a id="page-247"></a>

Hãy xét, chẳng hạn, bài toán $\textit{waerden}(3, 3; 9)$ của (9). Các mục đầu tiên được đặt lên vết có thể là

$$\begin{array}{cccccl}
t & L_t & \text{mức} & \text{lý do} & & \\
0 & \bar{6} & 1 & \Lambda & \text{(một quyết định)} & \\
1 & \bar{9} & 2 & \Lambda & \text{(một quyết định)} & \\
2 & 3 & 2 & 396 & \text{(sắp xếp lại mệnh đề } 369\text{)} & \\
3 & \bar{4} & 3 & \Lambda & \text{(một quyết định)} & \\
4 & 5 & 3 & 546 & \text{(sắp xếp lại mệnh đề } 456\text{)} & \\
5 & 8 & 3 & 846 & \text{(sắp xếp lại mệnh đề } 468\text{)} & \\
6 & 2 & 3 & 246 & & \\
7 & \bar{7} & 3 & \bar{7}\bar{5}\bar{3} & \text{(sắp xếp lại mệnh đề } \bar{3}\bar{5}\bar{7}\text{)} & \\
8 & \bar{2} & 3 & \bar{2}\bar{5}\bar{8} & \text{(một xung đột!)} &
\end{array} \tag{113}$$

Ba quyết định đã được đưa ra, và chúng bắt đầu các mức tại $i_1 = 0$, $i_2 = 1$, $i_3 = 3$. Một số mệnh đề đã được sắp xếp lại; ta sẽ sớm thấy lý do tại sao. Và các phép lan truyền đã dẫn đến một xung đột, bởi vì cả $2$ lẫn $\bar{2}$ đều đã bị ép buộc. (Ta không thực sự coi mục cuối cùng $L_8$ là một phần của vết, bởi vì nó mâu thuẫn với $L_6$.)

Nếu lý do của $l$ bao gồm literal $\bar{l}'$, ta nói "$l$ phụ thuộc trực tiếp vào $l'$." Và nếu có một dây chuyền gồm một hoặc nhiều sự phụ thuộc trực tiếp, từ $l$ sang $l_1$ sang $\dots$ sang $l_k = l'$, ta nói đơn giản là "$l$ phụ thuộc vào $l'$." Ví dụ, $5$ phụ thuộc trực tiếp vào $\bar{4}$ và $\bar{6}$ trong (113), và $\bar{2}$ phụ thuộc trực tiếp vào $5$ và $8$; do đó $\bar{2}$ phụ thuộc vào $\bar{6}$.

Hãy lưu ý rằng một literal chỉ có thể phụ thuộc vào các literal đứng trước nó trong vết. Hơn nữa, mọi literal $l$ bị ép buộc ở mức $d > 0$ đều phụ thuộc trực tiếp vào một literal *khác* nào đó trên cùng mức $d$ đó; nếu không thì $l$ hẳn đã bị ép buộc ở một mức trước đó rồi. Hệ quả là $l$ nhất thiết phải phụ thuộc vào quyết định thứ $d$.

Lý do cho sự tồn tại của các lý do là bởi vì ta cần phải xử lý các xung đột. Ta sẽ thấy rằng mỗi xung đột cho phép ta xây dựng một mệnh đề mới $c$ buộc phải đúng bất cứ khi nào các mệnh đề hiện có là thỏa mãn được, mặc dù bản thân $c$ không chứa bất kỳ mệnh đề hiện có nào. Do đó ta có thể "học" $c$ bằng cách thêm nó vào các mệnh đề hiện có, và ta có thể thử lại. Quá trình học này không thể diễn ra mãi mãi, bởi vì chỉ có hữu hạn các mệnh đề khả dĩ. Do đó, không sớm thì muộn ta sẽ hoặc tìm ra một nghiệm hoặc học được mệnh đề rỗng. Điều đó sẽ rất tuyệt, đặc biệt là nếu nó xảy ra sớm.

Một mệnh đề xung đột $c$ ở mức quyết định $d$ có dạng $\bar{l} \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$, trong đó $l$ và tất cả các $a$ đều thuộc về vết; hơn nữa $l$ và ít nhất một $a_i$ thuộc về mức $d$. Ta có thể giả sử rằng $l$ nằm ở cực phải trong vết, trong số tất cả các literal trong $c$. Do đó $l$ không thể là quyết định thứ $d$; và nó có một lý do, giả sử là $l \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$. Hợp giải $c$ với lý do này mang lại mệnh đề $c' = \bar{a}_1 \lor \dots \lor \bar{a}_k \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$, bao gồm ít nhất một literal thuộc về mức $d$. Nếu có nhiều hơn một literal như vậy có mặt, thì bản thân $c'$ lại là một mệnh đề xung đột; ta có thể đặt $c \leftarrow c'$ và lặp lại quá trình. Cuối cùng ta chắc chắn sẽ thu được một mệnh đề mới $c'$ có dạng $\bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$, trong đó $l'$ nằm ở mức $d$ và từ $b_1$ đến $b_r$ nằm ở các mức thấp hơn.

Một $c'$ như vậy là có thể học được, đúng như mong muốn, bởi vì nó không thể chứa bất kỳ mệnh đề hiện có nào. (Mọi mệnh đề con của $c'$, bao gồm cả chính $c'$, nếu không thì hẳn đã mang lại cho ta một thứ gì đó để ép buộc ở một mức thấp hơn rồi.) Bây giờ ta có thể *hủy bỏ* các mức $> d'$ của vết, trong đó $d'$ là mức lớn nhất của $b_1$ đến $b_r$; và — đây chính là điểm ăn tiền —

<!-- [Vol. 4B | Book Page 248 | PDF Page 268] -->
<a id="page-248"></a>

ta có thể nối thêm $\bar{l}'$ vào cuối mức $d'$, với $c'$ là lý do của nó. Quá trình ép buộc giờ đây lại tiếp tục ở mức $d'$, như thể mệnh đề vừa học được đã có mặt từ đầu đến giờ.

Ví dụ, sau xung đột trong (113), mệnh đề xung đột ban đầu là $c = \bar{2}\bar{5}\bar{8}$, ký hiệu tốc ký của chúng ta cho $\bar{x}_2 \lor \bar{x}_5 \lor \bar{x}_8$; và literal lấy bù nằm ở cực phải của nó trong vết là $2$, bởi vì $5$ và $8$ đã đến sớm hơn. Vì vậy ta hợp giải $c$ với $246$, lý do của $2$, và nhận được $c' = 4\bar{5}6\bar{8}$. Mệnh đề mới này chứa các phần bù của ba literal từ mức 3, cụ thể là $\bar{4}$, $5$, và $8$; vì vậy nó vẫn là một mệnh đề xung đột. Ta hợp giải nó với lý do của $8$ và nhận được $c' = 4\bar{5}6$. Lại một lần nữa $c'$ là một mệnh đề xung đột. Nhưng kết quả của việc hợp giải xung đột này với lý do của $5$ là $c' = 46$, một mệnh đề bị làm sai bởi các literal hiện đang nằm trên vết nhưng chỉ có duy nhất $\bar{4}$ ở mức 3. Tốt lắm — ta đã học được '$46$': Trong mọi nghiệm của $\textit{waerden}(3, 3; 9)$, hoặc $x_4$ hoặc $x_6$ phải đúng.

Như vậy diễn biến tiếp theo của (113) là

$$\begin{array}{cccccl}
t & L_t & \text{mức} & \text{lý do} & & \\
0 & \bar{6} & 1 & \Lambda & \text{(một quyết định)} & \\
1 & 4 & 1 & 46 & \text{(mệnh đề vừa mới học được)} &
\end{array} \tag{114}$$

và bước tiếp theo sẽ là bắt đầu một mức 2 mới, bởi vì không còn gì bị ép buộc thêm nữa.

Hãy lưu ý rằng mức 2 trước đó đã biến mất. Ta đã học được rằng không cần phải phân nhánh trên biến quyết định $x_9$, bởi vì $\bar{6}$ đã ép buộc $4$ rồi. Sự cải tiến này đối với chế độ quay lui thông thường đôi khi được gọi là "nhảy lùi" ("backjumping"), bởi vì ta đã nhảy lùi về một mức có thể được coi là nguyên nhân gốc rễ của xung đột vừa mới được phát hiện.

Bài tập 253 khám phá một sự tiếp nối khả dĩ của (114); bạn đọc thân mến, xin hãy nhảy tới bài tập đó ngay bây giờ. Nhân tiện, mệnh đề '$46$' mà ta đã học được trong ví dụ này có liên quan đến các phần bù của các quyết định trước đó là $\bar{4}$ và $\bar{6}$; nhưng bài tập 255 chỉ ra rằng các mệnh đề vừa mới học được có thể không chứa bất kỳ biến quyết định nào cả.

Quá trình xây dựng mệnh đề học được từ một xung đột không khó như vẻ bề ngoài của nó, bởi vì có một cách hiệu quả để thực hiện tất cả các bước hợp giải cần thiết. Giả sử, như ở trên, rằng mệnh đề xung đột ban đầu là $\bar{l} \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$. Khi đó ta "đóng dấu" ("stamp") mỗi literal $a_i$ bằng một con số duy nhất $s$; và ta cũng chèn $\bar{a}_i$ vào một mảng phụ, mảng này cuối cùng sẽ lưu giữ các literal $\bar{b}_1$, $\dots$, $\bar{b}_r$, bất cứ khi nào $a_i$ là một literal đã nhận giá trị của nó ở một mức $d'$ với $0 < d' < d$. Ta cũng đóng dấu luôn cả $l$; và ta đếm xem có bao nhiêu literal của mức $d$ đã được đóng dấu qua bước đó. Sau đó ta liên tục đi ngược trở lại dọc theo vết cho đến khi gặp một literal $L_t$ có con dấu bằng $s$. Nếu bộ đếm lớn hơn $1$ tại thời điểm này, và nếu lý do của $L_t$ là $L_t \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$, ta xem xét từng $a'_i$, đóng dấu nó và có thể đưa nó vào mảng $b$ nếu nó chưa được đóng dấu bằng $s$. Cuối cùng số đếm các literal chưa được hợp giải sẽ giảm xuống còn $1$; mệnh đề học được khi đó là $\bar{L}_t \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$.

Các mệnh đề mới này có thể hóa ra khá lớn, ngay cả khi ta đang giải một bài toán mà các mệnh đề ban đầu của nó khá nhỏ. Ví dụ, Bảng 3 mang lại một cái nhìn thoáng qua về hành vi điển hình trong một bài toán cỡ trung bình. Nó hiển thị phần đầu của vết được sinh ra khi một bộ giải CDCL được áp dụng cho 2779 mệnh đề của $\textit{waerden}(3, 10; 97)$, sau khi khoảng 10,000 mệnh đề đã được học. (Hãy nhớ lại rằng bài toán này cố gắng tìm một vectơ nhị phân $x_1 x_2\dots x_{97}$ không có ba số $0$ nào cách đều nhau và không có mười số $1$ nào cách đều nhau.) Mức 18 trong bảng vừa mới được
