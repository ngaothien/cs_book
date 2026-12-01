<!-- [Vol. 4B | Book Page 249 | PDF Page 269] -->
<a id="page-249"></a>

**Bảng 3**  
CÁC MỨC ĐẦU TIÊN CỦA MỘT VẾT CỠ VỪA

$$\begin{array}{r@{\quad}c@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\quad}c}
\hline
t & L_t & \text{level} & \text{reason} & t & L_t & \text{level} & \text{reason} & t & L_t & \text{level} & \text{reason} \\
\hline
0 & \overline{53} & 1 & \Lambda & 15 & 70 & 11 & 70\,36\,53 & 30 & 08 & 15 & 08\,46\,27 \\
1 & 55 & 2 & \Lambda & 16 & 35 & 12 & \Lambda & 31 & 65 & 15 & 65\,46\,27 \\
2 & 44 & 3 & \Lambda & 17 & \underline{39} & 13 & \Lambda & 32 & \underline{60} & 15 & 60\,46\,53 \\
3 & 54 & 4 & \Lambda & 18 & \overline{37} & 14 & \Lambda & 33 & \overline{50} & 15 & ** \\
4 & 43 & 5 & \Lambda & 19 & 38 & 14 & 38\,37\,36 & 34 & 64 & 15 & 64\,50\,36 \\
5 & 30 & 6 & \Lambda & 20 & 47 & 14 & 47\,37\,27 & 35 & 22 & 15 & 22\,50\,36 \\
6 & 34 & 7 & \Lambda & 21 & 17 & 14 & 17\,37\,27 & 36 & 24 & 15 & 24\,50\,37 \\
7 & 45 & 8 & \Lambda & 22 & 32 & 14 & 32\,37\,27 & 37 & 42 & 15 & 42\,50\,46 \\
8 & \underline{40} & 9 & \Lambda & 23 & 69 & 14 & 69\,37\,53 & 38 & 48 & 15 & 48\,50\,46 \\
9 & \overline{27} & 10 & \Lambda & 24 & \underline{21} & 14 & 21\,37\,53 & 39 & 73 & 15 & 73\,50\,27 \\
10 & 79 & 10 & 79\,53\,27 & 25 & \overline{46} & 15 & \Lambda & 40 & 04 & 15 & 04\,50\,27 \\
11 & \underline{01} & 10 & 01\,27\,53 & 26 & 28 & 15 & 28\,46\,37 & 41 & 63 & 15 & 63\,50\,37 \\
12 & \overline{36} & 11 & \Lambda & 27 & 41 & 15 & 41\,46\,36 & 42 & 33 & 16 & \Lambda \\
13 & 18 & 11 & 18\,36\,27 & 28 & 26 & 15 & 26\,46\,36 & 43 & \underline{51} & 17 & \Lambda \\
14 & 19 & 11 & 19\,36\,53 & 29 & 56 & 15 & 56\,46\,36 & 44 & \overline{57} & 18 & \Lambda \\
\hline
\end{array}$$

(Ở đây $**$ ký hiệu mệnh đề đã học trước đó $\overline{50}\,\overline{26}\,27\,\overline{30}\,\overline{32}\,\overline{35}\,\overline{38}\,\overline{40}\,\overline{41}\,\overline{44}\,\overline{45}\,\overline{47}\,\overline{50}\,\overline{55}\,\overline{60}\,\overline{65}\,\overline{70}$.)

được khởi phát bằng quyết định $L_{44} = \overline{57}$; và quyết định đó sẽ kích hoạt việc thiết lập thêm nhiều literal nữa là $15$, $49$, $61$, $68$, $77$, $78$, $87$, $\overline{96}$, $\dots$, cuối cùng dẫn đến một xung đột khi cố gắng thiết lập $L_{67}$. Mệnh đề xung đột hóa ra có độ dài 22:

$$53\,27\,36\,\overline{70}\,\overline{35}\,37\,\overline{69}\,\overline{21}\,46\,\overline{28}\,\overline{56}\,\overline{65}\,\overline{60}\,50\,\overline{64}\,\overline{24}\,\overline{42}\,\overline{73}\,\overline{63}\,\overline{33}\,\overline{51}\,57\,. \tag{115}$$

(Các literal của nó được hiển thị ở đây theo thứ tự xuất hiện của phần bù của chúng trong vết.) Khi nhìn thấy một mệnh đề khổng lồ như vậy, chúng ta có lý do để tự hỏi liệu mình có thực sự muốn "học" một sự kiện tối nghĩa đến thế hay không!

Tuy nhiên, khi nhìn kỹ hơn, ta thấy rằng nhiều literal trong $(115)$ là dư thừa. Ví dụ, $\overline{70}$ có thể được xóa một cách an toàn, bởi vì lý do của nó là '$70\,\underline{36}\,53$'; cả $36$ lẫn $53$ đều đã xuất hiện trong $(115)$, do đó $(115) \diamond (70\,36\,53)$ sẽ loại bỏ được $\overline{70}$. Thực vậy, hơn một nửa số literal trong ví dụ này là dư thừa, và $(115)$ có thể được rút gọn thành mệnh đề ngắn hơn nhiều và đáng nhớ hơn:

$$53\,27\,36\,\overline{35}\,37\,46\,50\,\overline{33}\,\overline{51}\,57\,. \tag{116}$$

Bài tập 257 giải thích cách phát hiện ra những phép rút gọn như vậy, vốn hóa ra lại khá quan trọng trong thực tế. Ví dụ, các mệnh đề học được trong khi chứng minh $\textit{waerden}(3, 10; 97)$ là không thỏa mãn được có độ dài trung bình là $19.9$ trước khi rút gọn, nhưng chỉ còn $11.2$ sau đó; việc rút gọn đã làm cho thuật toán chạy nhanh hơn khoảng 33%.

Phần lớn thời gian tính toán của một bộ giải CDCL được dành cho việc lan truyền đơn vị. Do đó chúng ta cần biết khi nào giá trị của một literal đã bị ép buộc bởi các phép gán trước đó, và chúng ta hy vọng biết được điều đó một cách nhanh chóng. Ý tưởng về "các cấu trúc dữ liệu lười" (lazy data structures), đã được sử dụng ở trên trong Thuật toán D, hoạt động rất tốt cho mục đích này khi có mặt các mệnh đề dài, miễn là chúng ta mở rộng nó sao cho mỗi mệnh đề giờ đây có *hai* literal được canh (watched literals) thay vì một. Nếu chúng ta biết rằng hai literal đầu tiên của một mệnh đề không phải là sai, thì chúng ta không cần phải nhìn vào mệnh đề này cho đến khi một trong hai literal đó trở thành sai, ngay cả

<!-- [Vol. 4B | Book Page 250 | PDF Page 270] -->
<a id="page-250"></a>

khi các literal khác trong mệnh đề có thể liên tục đảo qua đảo lại giữa các trạng thái tạm thời là đúng, sai và chưa xác định. Và khi một phần tử được canh thực sự trở thành sai, chúng ta sẽ cố gắng hoán đổi nó với một đối tác không sai để có thể canh đối tác đó thay thế. Các phép lan truyền hoặc xung đột sẽ chỉ phát sinh khi tất cả các literal còn lại đều sai.

Vì vậy, Thuật toán C dưới đây biểu diễn các mệnh đề bằng các cấu trúc dữ liệu sau: Một mảng nguyên khối tên là `MEM` được giả sử là đủ lớn để chứa tất cả các literal trong tất cả các mệnh đề, xen kẽ với thông tin điều khiển. Mỗi mệnh đề $c = l_0 \lor l_1 \lor \dots \lor l_{k-1}$ với $k > 1$ được biểu diễn bằng vị trí bắt đầu của nó trong `MEM`, với $\texttt{MEM}[c + j] = l_j$ cho $0 \le j < k$. Hai literal được canh của nó là $l_0$ và $l_1$, và kích thước $k$ của nó được lưu trong $\texttt{MEM}[c - 1]$. Các mệnh đề đơn vị, ứng với $k = 1$, được xử lý khác đi; chúng xuất hiện ở mức $0$ của vết chứ không nằm trong `MEM`.

Một mệnh đề học được $c$ có thể được phân biệt với một mệnh đề ban đầu bởi vì nó có chỉ số tương đối cao, với $\texttt{MINL} \le c < \texttt{MAXL}$. Ban đầu `MAXL` được đặt bằng `MINL`, tức là ô nhỏ nhất trong `MEM` có sẵn cho các mệnh đề học được; sau đó `MAXL` tăng lên khi các mệnh đề mới được thêm vào kho lưu trữ. Tập hợp các mệnh đề học được sẽ định kỳ bị sàng lọc, để những mệnh đề ít mong muốn hơn không làm chật bộ nhớ và làm chậm quá trình xử lý. Thông tin bổ sung về một mệnh đề học được $c$ được giữ trong $\texttt{MEM}[c - 4]$ và $\texttt{MEM}[c - 5]$, nhằm hỗ trợ cho quá trình tái chế này (xem bên dưới).

Các literal riêng lẻ $x_k$ và $\bar{x}_k$, với $1 \le k \le n$, được biểu diễn nội bộ bởi các số $2k$ và $2k + 1$ như trong $(57)$ ở trên. Và mỗi literal $l$ trong số $2n$ literal này có một con trỏ danh sách $W_l$, bắt đầu một danh sách liên kết gồm các mệnh đề mà trong đó $l$ đang được canh. Ta có $W_l = 0$ nếu không có mệnh đề nào như vậy; nhưng nếu $W_l = c > 0$, mối nối tiếp theo trong "danh sách canh" (watch list) này nằm ở $\texttt{MEM}[c - 2]$ nếu $l = l_0$, và ở $\texttt{MEM}[c - 3]$ nếu $l = l_1$. [Xem Armin Biere, *Journal on Satisfiability, Boolean Modeling and Comp.* **4** (2008), 75–97.]

Ví dụ, một vài ô đầu tiên của `MEM` có thể chứa dữ liệu sau đây khi chúng ta biểu diễn các mệnh đề $(9)$ của $\textit{waerden}(3, 3; 9)$:

$$\begin{array}{r@{\;=\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c}
i & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & \dots \\
\texttt{MEM}[i] & 9 & 45 & 3 & 2 & 4 & 6 & 15 & 51 & 3 & 4 & 6 & 8 & 21 & 45 & 3 & 6 & 8 & 10 & \dots
\end{array}$$

(Mệnh đề $3$ là '$123$', mệnh đề $9$ là '$234$', mệnh đề $15$ là '$345$', $\dots$, mệnh đề $45$ là '$135$', mệnh đề $51$ là '$246$', $\dots$; các danh sách canh cho các literal $x_1, x_2, x_3, x_4$ bắt đầu tương ứng tại $W_2 = 3$, $W_4 = 3$, $W_6 = 9$, $W_8 = 15$.)

Các cấu trúc dữ liệu chính khác của Thuật toán C tập trung vào các biến, chứ không phải các mệnh đề. Mỗi biến $x_k$ với $1 \le k \le n$ có sáu thuộc tính hiện hành là $\texttt{S}(k)$, $\texttt{VAL}(k)$, $\texttt{OVAL}(k)$, $\texttt{TLOC}(k)$, $\texttt{HLOC}(k)$, và $\texttt{ACT}(k)$, tương tác với nhau như sau: $\texttt{S}(k)$ là "nhãn đóng dấu" (stamp) được sử dụng trong quá trình hình thành mệnh đề. Nếu cả $x_k$ lẫn $\bar{x}_k$ đều không xuất hiện trong vết hiện tại, thì $\texttt{VAL}(k) = -1$, và ta nói rằng $x_k$ cùng hai literal của nó là "tự do" (free). Nhưng nếu $L_t = l$ là một literal của vết, thuộc về mức $d$, ta có

$$\texttt{VAL}(|l|) = 2d + (l \mathbin{\&} 1) \quad\text{và}\quad \texttt{TLOC}(|l|) = t, \qquad \text{trong đó } |l| = l \gg 1, \tag{117}$$

và ta nói rằng $l$ là "đúng" và $\bar{l}$ là "sai". Do đó một literal cho trước $l$ là sai khi và chỉ khi $\texttt{VAL}(|l|)$ không âm và $\texttt{VAL}(|l|) + l$ là số lẻ. Trong hầu hết các trường hợp, một literal được canh là không sai; nhưng có những ngoại lệ cho quy tắc này (xem bài tập 265). "Lý do" cho giá trị hiện tại của literal $l$ được lưu trong biến $R_l$.

<!-- [Vol. 4B | Book Page 251 | PDF Page 271] -->
<a id="page-251"></a>

Các thuộc tính $\texttt{ACT}(k)$ và $\texttt{HLOC}(k)$ cho thuật toán biết cách chọn biến quyết định tiếp theo. Mỗi biến $x_k$ có một điểm *độ tích cực* (activity score) $\texttt{ACT}(k)$, dùng để ước lượng theo lối heuristic mức độ đáng mong muốn của nó cho việc phân nhánh. Tất cả các biến tự do, và có thể cả các biến khác, được giữ trong một mảng gọi là `HEAP`, được sắp xếp sao cho

$$\texttt{ACT}(\texttt{HEAP}[j]) \le \texttt{ACT}(\texttt{HEAP}[(j - 1) \gg 1]) \qquad \text{với } 0 < j < h \tag{118}$$

khi nó chứa $h$ phần tử (xem Mục 5.2.3). Do đó $\texttt{HEAP}[0]$ sẽ luôn là một biến tự do có độ tích cực cực đại, nếu nó tự do; vì vậy đó là biến sẽ được chọn để chi phối quyết định khi vết bắt đầu bước sang một mức mới.

Điểm độ tích cực giúp thuật toán tập trung vào các xung đột gần đây. Giả sử, chẳng hạn, rằng $M = 100$ xung đột đã được phân giải, do đó 100 mệnh đề đã được học. Giả sử thêm rằng $x_j$ hoặc $\bar{x}_j$ đã được đóng dấu trong khi phân giải các xung đột đánh số $3$, $47$, $95$, $99$, và $100$; nhưng $x_k$ hoặc $\bar{x}_k$ được đóng dấu trong các xung đột $41$, $87$, $94$, $95$, $96$, và $97$. Chúng ta có thể biểu diễn độ tích cực gần đây của chúng bằng cách tính

$$\texttt{ACT}(j) = \rho^0 + \rho^1 + \rho^5 + \rho^{53} + \rho^{97}, \qquad \texttt{ACT}(k) = \rho^3 + \rho^4 + \rho^5 + \rho^6 + \rho^{13} + \rho^{59},$$

trong đó $\rho$ là một hệ số suy giảm (chẳng hạn $\rho = .95$), bởi vì $100 - 100 = 0$, $100 - 99 = 1$, $100 - 95 = 5$, $\dots$, $100 - 41 = 59$. Trong trường hợp cụ thể này, $j$ sẽ được coi là ít tích cực hơn $k$ trừ phi $\rho$ nhỏ hơn khoảng $.8744$.

Để cập nhật các điểm độ tích cực theo thước đo này, chúng ta sẽ phải thực hiện khá nhiều phép tính lại mỗi khi một xung đột mới xảy ra: Điểm mới sẽ đòi hỏi chúng ta nhân tất cả $n$ điểm cũ với $\rho$, sau đó tăng độ tích cực của mỗi biến mới được đóng dấu thêm $1$. Nhưng có một cách tốt hơn nhiều, đó là tính $\rho^{-M} = \rho^{-100}$ nhân với các điểm được hiển thị ở trên:

$$\texttt{ACT}(j) = \rho^{-3} + \rho^{-47} + \rho^{-95} + \rho^{-99} + \rho^{-100}, \quad \texttt{ACT}(k) = \rho^{-41} + \dots + \rho^{-96} + \rho^{-97}.$$

Các điểm đã được đổi tỷ lệ mới này, do Niklas Eén đề xuất, cho chúng ta cùng một thông tin về độ tích cực tương đối của mỗi biến; và chúng được cập nhật dễ dàng, bởi vì ta chỉ cần thực hiện một phép cộng cho mỗi biến được đóng dấu khi phân giải các xung đột.

Vấn đề duy nhất là các điểm mới có thể trở nên thực sự khổng lồ, bởi vì $\rho^{-M}$ có thể gây tràn số dấu phẩy động sau khi số lượng xung đột $M$ trở nên lớn. Cách khắc phục là *chia* tất cả chúng cho $10^{100}$, chẳng hạn, bất cứ khi nào có một biến bất kỳ đạt điểm vượt quá $10^{100}$. Cấu trúc `HEAP` không cần thay đổi, vì $(118)$ vẫn đúng.

Trong suốt thuật toán, biến `DEL` giữ hệ số tỷ lệ hiện tại $\rho^{-M}$, được chia cho $10^{100}$ mỗi lần tất cả các độ tích cực được đổi lại tỷ lệ.

Cuối cùng, tính chẵn lẻ của $\texttt{OVAL}(k)$ được sử dụng để kiểm soát phân cực (polarity) của mỗi quyết định mới trong bước C6. Thuật toán C bắt đầu bằng cách đơn giản là làm cho mỗi $\texttt{OVAL}(k)$ là số lẻ, mặc dù các lược đồ khởi tạo khác cũng có thể thực hiện được. Sau đó, nó đặt $\texttt{OVAL}(k) \leftarrow \texttt{VAL}(k)$ bất cứ khi nào $x_k$ rời khỏi vết và trở nên tự do, như được khuyến nghị bởi D. Frost và R. Dechter [*AAAI Conf.* **12** (1994), 301–306] và một cách độc lập bởi K. Pipatsrisawat và A. Darwiche [*LNCS* **4501** (2007), 294–299], bởi vì kinh nghiệm đã chỉ ra rằng các phân cực vừa bị ép buộc gần đây có xu hướng vẫn còn tốt. Kỹ thuật này được gọi là "bám dính" (sticking) hay "lưu tiến trình" (progress saving) hoặc "lưu pha" (phase saving).

Thuật toán C dựa trên khung sườn của một bộ giải CDCL tiên phong tên là Chaff, và trên một hậu duệ đời đầu của Chaff tên là MiniSAT được phát triển bởi N. Eén và N. Sörensson [*LNCS* **2919** (2004), 502–518].

<!-- [Vol. 4B | Book Page 252 | PDF Page 272] -->
<a id="page-252"></a>

**Thuật toán C** (*Tính thỏa mãn được bằng CDCL*). Cho một tập hợp các mệnh đề trên $n$ biến Boole, thuật toán này tìm một nghiệm $L_0 L_1 \dots L_{n-1}$ khi và chỉ khi các mệnh đề là thỏa mãn được, đồng thời phát hiện ra $M$ mệnh đề mới là hệ quả của các mệnh đề ban đầu. Sau khi phát hiện $M_{\text{p}}$ mệnh đề mới, nó sẽ thanh lọc (purge) một số mệnh đề trong số đó khỏi bộ nhớ và đặt lại $M_{\text{p}}$; sau khi phát hiện $M_{\text{f}}$ mệnh đề, nó sẽ xả (flush) một phần vết của mình, đặt lại $M_{\text{f}}$, và bắt đầu lại. (Chi tiết về việc thanh lọc và xả sẽ được thảo luận sau.)

- **C1.** [Khởi tạo.] Đặt $\texttt{VAL}(k) \leftarrow \texttt{OVAL}(k) \leftarrow \texttt{TLOC}(k) \leftarrow -1$, $\texttt{ACT}(k) \leftarrow \texttt{S}(k) \leftarrow 0$, $R_{2k} \leftarrow R_{2k+1} \leftarrow \Lambda$, $\texttt{HLOC}(k) \leftarrow p_k - 1$, và $\texttt{HEAP}[p_k - 1] \leftarrow k$, với $1 \le k \le n$, trong đó $p_1 \dots p_n$ là một hoán vị ngẫu nhiên của $\{1, \dots, n\}$. Sau đó nhập các mệnh đề vào `MEM` và các danh sách canh, như đã mô tả ở trên. Đưa các mệnh đề đơn vị phân biệt vào $L_0 L_1 \dots L_{F-1}$; nhưng kết thúc không thành công nếu có các mệnh đề mâu thuẫn $(l)$ và $(\bar{l})$. Đặt `MINL` và `MAXL` tới vị trí có sẵn đầu tiên trong `MEM`. (Xem bài tập 260.) Đặt $i_0 \leftarrow d \leftarrow s \leftarrow M \leftarrow G \leftarrow 0$, $h \leftarrow n$, $\texttt{DEL} \leftarrow 1$.
- **C2.** [Hoàn tất mức?] (Vết $L_0 \dots L_{F-1}$ hiện chứa tất cả các literal bị ép buộc bởi $L_0 \dots L_{G-1}$.) Chuyển sang C5 nếu $G = F$.
- **C3.** [Tiến $G$.] Đặt $l \leftarrow L_G$ và $G \leftarrow G + 1$. Sau đó thực hiện bước C4 cho tất cả $c$ trong danh sách canh của $\bar{l}$, trừ phi bước đó phát hiện ra xung đột và nhảy tới C7. Nếu không có xung đột, quay lại C2. (Xem bài tập 261.)
- **C4.** [Liệu $c$ có ép buộc một đơn vị?] Gọi $l_0 l_1 \dots l_{k-1}$ là các literal của mệnh đề $c$, trong đó $l_1 = \bar{l}$. (Hoán đổi $l_0 \leftrightarrow l_1$ nếu cần thiết.) Nếu $l_0$ là đúng, không làm gì cả. Ngược lại, tìm một literal $l_j$ với $1 < j < k$ mà không sai. Nếu tìm thấy một literal như vậy, chuyển $c$ sang danh sách canh của $l_j$. Nhưng nếu $l_2, \dots, l_{k-1}$ đều sai, nhảy tới C7 nếu $l_0$ cũng sai. Mặt khác, nếu $l_0$ tự do, làm cho nó đúng bằng cách đặt $L_F \leftarrow l_0$, $\texttt{TLOC}(|l_0|) \leftarrow F$, $\texttt{VAL}(|l_0|) \leftarrow 2d + (l_0 \mathbin{\&} 1)$, $R_{l_0} \leftarrow c$, và $F \leftarrow F + 1$.
- **C5.** [Mức mới?] Nếu $F = n$, kết thúc thành công. Ngược lại, nếu $M \ge M_{\text{p}}$, chuẩn bị thanh lọc các mệnh đề dư thừa (xem bên dưới). Ngược lại, nếu $M \ge M_{\text{f}}$, xả các literal như giải thích bên dưới và quay lại C2. Ngược lại, đặt $d \leftarrow d + 1$ và $i_d \leftarrow F$.
- **C6.** [Đưa ra quyết định.] Đặt $k \leftarrow \texttt{HEAP}[0]$ và xóa $k$ khỏi đống (xem bài tập 262 và 266). Nếu $\texttt{VAL}(k) \ge 0$, lặp lại bước này. Ngược lại, đặt $l \leftarrow 2k + (\texttt{OVAL}(k) \mathbin{\&} 1)$, $\texttt{VAL}(k) \leftarrow 2d + (\texttt{OVAL}(k) \mathbin{\&} 1)$, $L_F \leftarrow l$, $\texttt{TLOC}(|l|) \leftarrow F$, $R_l \leftarrow \Lambda$, và $F \leftarrow F + 1$. (Tại thời điểm này $F = G + 1$.) Chuyển sang C3.
- **C7.** [Phân giải xung đột.] Kết thúc không thành công nếu $d = 0$. Ngược lại, sử dụng mệnh đề xung đột $c$ để xây dựng một mệnh đề mới $\bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$ như đã mô tả ở trên. Đặt $\texttt{ACT}(|l|) \leftarrow \texttt{ACT}(|l|) + \texttt{DEL}$ cho tất cả các literal $l$ được đóng dấu trong quá trình này; đồng thời đặt $d'$ bằng mức cực đại được chiếm giữ bởi $\{b_1, \dots, b_r\}$ trong vết. (Xem bài tập 263. Việc tăng $\texttt{ACT}(|l|)$ cũng có thể làm thay đổi `HEAP`.)
- **C8.** [Nhảy lùi.] Trong khi $F > i_{d'+1}$, thực hiện như sau: Đặt $F \leftarrow F - 1$, $l \leftarrow L_F$, $k \leftarrow |l|$, $\texttt{OVAL}(k) \leftarrow \texttt{VAL}(k)$, $\texttt{VAL}(k) \leftarrow -1$, $R_l \leftarrow \Lambda$; và nếu $\texttt{HLOC}(|l|) < 0$ thì chèn $k$ vào `HEAP` (xem bài tập 262). Sau đó đặt $G \leftarrow F$ và $d \leftarrow d'$.
- **C9.** [Học.] Nếu $d > 0$, đặt $c \leftarrow \texttt{MAXL}$, lưu mệnh đề mới vào `MEM` tại vị trí $c$, và tiến `MAXL` tới vị trí có sẵn tiếp theo trong `MEM`. (Bài tập 263 cung cấp chi tiết đầy đủ.) Đặt $M \leftarrow M + 1$, $L_F \leftarrow \bar{l}'$, $\texttt{VAL}(|l'|) \leftarrow 2d + (\bar{l}' \mathbin{\&} 1)$, $\texttt{TLOC}(|l'|) \leftarrow F$, $R_{\bar{l}'} \leftarrow c$, $F \leftarrow F + 1$, $\texttt{DEL} \leftarrow \texttt{DEL}/\rho$, và quay lại C3. $\blacksquare$

<!-- [Vol. 4B | Book Page 253 | PDF Page 273] -->
<a id="page-253"></a>

Các phép toán mức cao trên các cấu trúc dữ liệu trong thuật toán này được trình bày chi tiết dưới dạng các bước mức thấp sơ cấp trong các bài tập 260–263. Các bài tập 266–271 thảo luận những cải tiến đơn giản đã được thực hiện trong các thử nghiệm được báo cáo dưới đây.

*Kiểm chứng thực tế:* Mặc dù các số liệu thống kê chi tiết về hiệu năng của Thuật toán C trên nhiều bài toán đa dạng sẽ được trình bày sau, một vài ví dụ về hành vi điển hình ngay bây giờ sẽ giúp làm rõ cách phương pháp này thực sự hoạt động trong thực tế. Các lựa chọn ngẫu nhiên làm cho thời gian chạy của thuật toán này biến thiên nhiều hơn so với trong các Thuật toán A, B, D, hoặc L; đôi khi chúng ta gặp may, đôi khi thì không.

Trong trường hợp của $\textit{waerden}(3, 10; 97)$, bài toán khiêm tốn gồm 97 biến và 2779 mệnh đề đã được xem xét trong Bảng 3, chín lần chạy thử nghiệm của Thuật toán C đã xác lập tính không thỏa mãn được sau khi thực hiện từ 250 đến 300 triệu lần truy cập bộ nhớ; trung vị là $272\text{ M}\mu$. (Con số này nhanh hơn gấp đôi so với thời gian tốt nhất trước đây của chúng ta, vốn đạt được bằng Thuật toán L.) Số lượng quyết định trung bình được đưa ra — cụ thể là số lần $L_F \leftarrow l$ được thực hiện trong bước C6 — là khoảng 63 nghìn; con số này được đặt cạnh 1701 "nút" trong Thuật toán L, bước L3, và 100 triệu nút trong các Thuật toán A, B, D. Khoảng 53 nghìn mệnh đề đã được học, có kích thước trung bình là $11.5$ literal (sau khi đạt trung bình khoảng $19.9$ trước khi rút gọn).

![Fig. 92. Computation times for flower snark J_q with Algorithm C](../../assets/vol4b/fig92_flower_snark_jq.png)

**Hình 92.** Không thể tô màu các cạnh của đồ thị snark hoa (flower snark) $J_q$ bằng ba màu, khi $q$ là số lẻ. Thuật toán C có khả năng chứng minh điều này với tốc độ kinh ngạc: Thời gian tính toán (tính bằng megamem) được hiển thị cho chín lần thử ở mỗi giá trị của $q$.

Thực tế, Thuật toán C thường tăng tốc mọi thứ một cách ngoạn mục hơn nhiều. Ví dụ, Hình 92 cho thấy cách nó lướt nhanh qua một dãy các bài toán tô ba màu dựa trên "đồ thị snark hoa". Bài tập 176 định nghĩa $\textit{fsnark}(q)$, một tập hợp thú vị gồm $42q + 3$ mệnh đề không thỏa mãn được trên $18q$ biến. Thời gian chạy của các Thuật toán A, B, D, và L trên $\textit{fsnark}(q)$ tỷ lệ với $2^q$, nên nó vượt xa khỏi biểu đồ — đã vượt quá một gigamem ngay từ khi $q = 19$. Nhưng Thuật toán C giải quyết gọn trường hợp $q = 99$ trong cùng khoảng thời gian đó (như vậy chiến thắng tới 24 bậc độ lớn)! Mặt khác, hiện chưa có lời giải thích lý thuyết thỏa đáng nào cho hành vi dường như tuyến tính trong Hình 92.

**Chứng chỉ không thỏa mãn được.** Khi một bộ giải SAT báo cáo rằng một thực thể cho trước là thỏa mãn được, nó cũng tạo ra một tập hợp các literal phân biệt mà từ đó ta có thể dễ dàng kiểm tra xem mọi mệnh đề có được thỏa mãn hay không. Nhưng nếu báo cáo của nó là *phủ định* — UNSAT — thì chúng ta có thể tự tin đến mức nào rằng khẳng định đó là đúng? Biết đâu bản cài đặt lại chứa một lỗi tinh vi nào đó; xét cho cùng, các chương trình lớn và phức tạp vốn khét tiếng là nhiều lỗi, và phần cứng máy tính cũng chẳng hoàn hảo. Do đó, một câu trả lời phủ định có thể để lại sự bất mãn cho cả người lập trình lẫn người dùng, cũng như bản thân bài toán.

<!-- [Vol. 4B | Book Page 254 | PDF Page 274] -->
<a id="page-254"></a>

Chúng ta đã thấy rằng tính không thỏa mãn được có thể được chứng minh một cách chặt chẽ bằng cách xây dựng một bác bỏ hợp giải (resolution refutation), cụ thể là một chuỗi các bước hợp giải kết thúc bằng mệnh đề rỗng $\epsilon$, như trong Hình 91. Nhưng những bác bỏ như vậy tương đương với việc xây dựng một đồ thị có hướng không chu trình khổng lồ.

Một đặc trưng gọn nhẹ hơn nhiều cho tính không thỏa mãn được là hoàn toàn khả thi. Hãy nói rằng dãy các mệnh đề $(C_1, C_2, \dots, C_t)$ là một *chứng chỉ không thỏa mãn được* (certificate of unsatisfiability) cho một họ mệnh đề $F$ nếu $C_t = \epsilon$, và nếu ta có

$$F \land C_1 \land \dots \land C_{i-1} \land \overline{C}_i \;\vdash_1\; \epsilon \qquad \text{với } 1 \le i \le t. \tag{119}$$

Ở đây chỉ số dưới $1$ trong '$G \vdash_1 \epsilon$' có nghĩa là các mệnh đề $G$ dẫn đến một mâu thuẫn bằng *lan truyền đơn vị*; và nếu $C_i$ là mệnh đề $(a_1 \lor \dots \lor a_k)$, thì $\overline{C}_i$ là ký hiệu viết tắt cho phép hội của các mệnh đề đơn vị $(\bar{a}_1) \land \dots \land (\bar{a}_k)$.

Ví dụ, gọi $F = R$ là các mệnh đề $(6)$ của Rivest, vốn đã được chứng minh là không thỏa mãn được trong Hình 91. Khi đó $(12, 1, 2, \epsilon)$ là một chứng chỉ không thỏa mãn được, bởi vì

$$\begin{aligned}
R \land \bar{1} \land \bar{2} &\vdash_1 \bar{3} \vdash_1 \bar{4} \vdash_1 \epsilon && \text{(sử dụng } 12\bar{3},\; 23\bar{4},\text{ và } 341\text{)}; \\
R \land 12 \land \bar{1} &\vdash_1 2 \vdash_1 \bar{4} \vdash_1 \bar{3} \vdash_1 \epsilon && \text{(sử dụng } 12,\; \bar{4}1\bar{2},\; \bar{2}\bar{3}4,\text{ và } 341\text{)}; \\
R \land 12 \land 1 \land \bar{2} &\vdash_1 4 \vdash_1 3 \vdash_1 \epsilon && \text{(sử dụng } \bar{4}\bar{1}2,\; \bar{2}3\bar{4},\text{ và } \bar{3}\bar{4}\bar{1}\text{)}; \\
R \land 12 \land 1 \land 2 &\vdash_1 3 \vdash_1 4 \vdash_1 \epsilon && \text{(sử dụng } \bar{1}\bar{2}3,\; \bar{2}\bar{3}4,\text{ và } \bar{3}\bar{4}\bar{1}\text{)}.
\end{aligned}$$

Một chứng chỉ không thỏa mãn được mang lại một chứng minh thuyết phục, vì $(119)$ suy ra rằng mỗi $C_i$ phải đúng bất cứ khi nào $F, C_1, \dots, C_{i-1}$ đúng. Và thật dễ dàng để kiểm tra xem có $G \vdash_1 \epsilon$ hay không, đối với bất kỳ tập mệnh đề $G$ cho trước nào, bởi vì mọi thứ đều bị ép buộc và không có sự lựa chọn nào liên quan cả. Lan truyền đơn vị tương tự như nước chảy xuôi dòng; chúng ta có thể khá chắc chắn rằng nó đã được cài đặt đúng, ngay cả khi chúng ta không tin tưởng bộ giải CDCL đã sinh ra chứng chỉ đang được kiểm tra.

E. Goldberg và Y. Novikov [*Proceedings of DATE: Design, Automation and Test in Europe* **6**, 1 (2003), 886–891] đã chỉ ra rằng các bộ giải CDCL thực sự tạo ra các chứng chỉ như vậy như một sản phẩm phụ tự nhiên trong quá trình hoạt động của chúng:

**Định lý G.** *Nếu Thuật toán C kết thúc không thành công, thì dãy $(C_1, C_2, \dots, C_t)$ gồm các mệnh đề mà nó đã học được là một chứng chỉ không thỏa mãn được.*

*Chứng minh.* Chỉ cần chỉ ra rằng, bất cứ khi nào Thuật toán C vừa học được mệnh đề $C' = \bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$, lan truyền đơn vị sẽ suy diễn ra $\epsilon$ nếu ta nối thêm các mệnh đề đơn vị $(l') \land (b_1) \land \dots \land (b_r)$ vào các mệnh đề mà thuật toán đã biết. Điểm mấu chốt là $C'$ về cơ bản đã thu được bằng các bước hợp giải lặp đi lặp lại,

$$C' = \bigl(\dots((C \diamond R_{l_1}) \diamond R_{l_2}) \diamond \dots\bigr) \diamond R_{l_s}, \tag{120}$$

trong đó $C$ là mệnh đề xung đột ban đầu và $R_{l_1}, R_{l_2}, \dots, R_{l_s}$ là các lý do cho mỗi literal đã bị loại bỏ trong khi $C'$ được xây dựng ở bước C7. Chính xác hơn, ta có $C = A_0$ và $R_{l_i} = l_i \lor A_i$, trong đó tất cả các literal của $A_0 \cup A_1 \cup \dots \cup A_s$ đều sai (phần bù của chúng xuất hiện trong vết); và

$$\begin{aligned}
\bar{l}_i &\in A_0 \cup \dots \cup A_{i-1},\enspace \text{với } 1 \le i \le s; \\
A_0 &\cup A_1 \cup \dots \cup A_s = \{\bar{l}', \bar{l}_1, \dots, \bar{l}_s, \bar{b}_1, \dots, \bar{b}_r\}.
\end{aligned} \tag{121}$$

Do đó các mệnh đề đã biết, cộng thêm $b_1, \dots, b_r$, và $l'$, sẽ ép buộc $l_s$ bằng cách sử dụng mệnh đề $R_{l_s}$. Và sau đó $l_{s-1}$ sẽ bị ép buộc, bằng cách sử dụng $R_{l_{s-1}}$. Và cứ tiếp tục như vậy. $\blacksquare$
<!-- [Vol. 4B | Book Page 255 | PDF Page 275] -->
<a id="page-255"></a>

Vì các literal đơn vị trong chứng minh này được lan truyền theo thứ tự ngược lại $l_s, l_{s-1}, \dots, l_1$ so với các bước hợp giải trong $(120)$, thủ tục kiểm tra chứng chỉ này đã được biết đến với tên gọi "lan truyền đơn vị ngược" (reverse unit propagation) [xem A. Van Gelder, *Proc. Int. Symp. on Artificial Intelligence and Math.* **10** (2008), 9 trang, trực tuyến dưới tên `ISAIM2008`].

Lưu ý rằng chứng minh của Định lý G không khẳng định rằng lan truyền đơn vị ngược sẽ tái tạo lại lập luận chính xác mà nhờ đó Thuật toán C đã học được một mệnh đề. Nhiều đường đi xuôi dòng khác nhau dẫn tới $\epsilon$, được xây dựng từ các bước $\vdash_1$, thường cùng tồn tại trong một tình huống điển hình. Chúng ta chỉ đơn thuần chỉ ra rằng mọi mệnh đề có thể học được từ một xung đột đơn lẻ đều hàm ý sự tồn tại của ít nhất một đường đi xuôi dòng như vậy.

Nhiều mệnh đề học được trong một lần chạy điển hình của Thuật toán C sẽ là những "phát bắn trong đêm", mà rốt cuộc hóa ra lại nhắm vào những hướng không mang lại kết quả. Do đó các chứng chỉ trong Định lý G thường sẽ dài hơn mức thực sự cần thiết để chứng minh tính không thỏa mãn được. Ví dụ, Thuật toán C học khoảng 53,000 mệnh đề khi bác bỏ $\textit{waerden}(3, 10; 97)$, và khoảng 135,000 khi bác bỏ $\textit{fsnark}(99)$; nhưng chưa đến 50,000 mệnh đề của bài toán trước, và chưa đến 47,000 mệnh đề của bài toán sau, là thực sự được sử dụng trong các bước tiếp theo. Bài tập 284 giải thích cách rút ngắn một chứng chỉ không thỏa mãn được trong khi kiểm tra tính hợp lệ của nó.

Tuy nhiên, một khó khăn bất ngờ nảy sinh: Chúng ta có thể tốn nhiều thời gian để thẩm tra một chứng chỉ hơn là thời gian cần thiết để sinh ra nó! Ví dụ, một chứng chỉ cho $\textit{waerden}(3, 10; 97)$ đã được tìm thấy trong 272 megamem, nhưng thời gian cần thiết để kiểm tra nó bằng các phép lan truyền đơn vị trực tiếp thực tế lại lên tới 2.2 *giga*mem. Thực vậy, sự chênh lệch này trở nên tồi tệ hơn đáng kể trong các bài toán lớn hơn, bởi vì một chương trình kiểm tra đơn giản phải giữ tất cả các mệnh đề ở trạng thái tích cực trong bộ nhớ của nó. Nếu có một triệu mệnh đề đang hoạt động, thì có hai triệu literal đang được canh; do đó mỗi thay đổi đối với một literal sẽ đòi hỏi rất nhiều cập nhật cho các cấu trúc dữ liệu.

Giải pháp cho vấn đề này là cung cấp thêm các gợi ý cho trình kiểm tra chứng chỉ. Như chúng ta sắp thấy, Thuật toán C *không* giữ tất cả các mệnh đề đã học trong bộ nhớ của nó; nó thanh lọc bộ sưu tập của mình một cách có hệ thống, để tổng số lượng giữ ở mức hợp lý. Vào những thời điểm như vậy, nó cũng có thể thông báo cho trình kiểm tra chứng chỉ rằng các mệnh đề bị thanh lọc sẽ không còn liên quan đến chứng minh nữa.

Những cải tiến xa hơn cũng cho phép các chứng chỉ có chú thích hỗ trợ các quy tắc chứng minh mạnh hơn, chẳng hạn như hợp giải mở rộng của Tseytin và các kỹ thuật dựa trên các tự trị (autarkies) tổng quát hóa; xem N. Wetzler, M. J. H. Heule, và W. A. Hunt, Jr., *LNCS* **8561** (2014), 422–429.

Bất cứ khi nào một họ mệnh đề có một chứng chỉ không thỏa mãn được, một biến thể của Thuật toán C sẽ thực sự tìm thấy một chứng chỉ không dài hơn quá nhiều. (Xem bài tập 386.)

### \*Thanh lọc các mệnh đề không hữu ích.

Sau khi hàng nghìn xung đột đã xảy ra, Thuật toán C đã học được hàng nghìn mệnh đề mới. Các mệnh đề mới dẫn đường cho việc tìm kiếm bằng cách lái chúng ta tránh xa những nhánh không sinh lời; nhưng chúng cũng làm chậm quá trình lan truyền, bởi vì chúng ta phải canh chúng.

Chúng ta đã thấy rằng các chứng chỉ thường có thể được rút ngắn; do đó chúng ta biết rằng nhiều mệnh đề đã học có lẽ sẽ không bao giờ cần đến nữa. Vì lý do này, Thuật toán C định kỳ cố gắng loại bỏ những mệnh đề tỏ ra có hại nhiều hơn là có lợi, bằng cách xếp hạng các mệnh đề đã tích lũy được.

<!-- [Vol. 4B | Book Page 256 | PDF Page 276] -->
<a id="page-256"></a>

> *Tôi cho rằng bộ não của một con người ban đầu giống như một căn gác xép nhỏ trống rỗng, và*
> *bạn phải chất vào đó những đồ đạc nào tùy bạn chọn. . . . người thợ lành nghề*
> *thực sự rất cẩn trọng về những gì anh ta đưa vào căn gác xép não bộ của mình.*
> *. . . Thật sai lầm khi nghĩ rằng căn phòng nhỏ đó có những bức tường co giãn*
> *và có thể phình ra tới bất kỳ mức độ nào. . . . Do đó, điều có tầm quan trọng tối cao là*
> *không để những dữ kiện vô dụng chen lấn đẩy những dữ kiện hữu ích ra ngoài.*
> — SHERLOCK HOLMES, trong *Chiếc nhẫn tình cờ (A Study in Scarlet)* (1887)

Thuật toán C khởi xướng một quá trình tinh chỉnh mệnh đề đặc biệt ngay khi nó vừa học được $M \ge M_{\text{p}}$ mệnh đề và đạt đến một trạng thái tương đối ổn định (bước C5). Hãy tiếp tục ví dụ xuyên suốt của chúng ta, $\textit{waerden}(3, 10; 97)$, để làm cho các vấn đề trở nên cụ thể. Nếu $M_{\text{p}}$ lớn đến mức không có mệnh đề nào từng bị vứt bỏ, một lần chạy điển hình sẽ học khoảng 48 nghìn mệnh đề, và thực hiện khoảng 800 megamem tính toán, trước khi chứng minh được tính không thỏa mãn được. Nhưng nếu $M_{\text{p}} = 10000$, nó sẽ học khoảng 50 nghìn mệnh đề, và thời gian tính toán sẽ giảm xuống còn khoảng 500 megamem. Trong trường hợp sau, tổng số mệnh đề học được trong bộ nhớ sẽ hiếm khi vượt quá 10 nghìn.

Thực vậy, hãy đặt $M_{\text{p}} = 10000$ và xem xét kỹ chính xác những gì đã xảy ra trong các thử nghiệm đầu tiên của tác giả. Thuật toán C đã tạm dừng để thăm dò tình hình sau khi học được 10002 mệnh đề. Tuy nhiên, tại thời điểm đó chỉ có 6252 trong số 10002 mệnh đề kia thực sự hiện diện trong bộ nhớ, do cơ chế loại bỏ mệnh đề được thảo luận trong bài tập 271. Một số mệnh đề có độ dài 2, trong khi kích thước cực đại là 24 và trung vị là 11; dưới đây là biểu đồ tần suất đầy đủ:

$$2\enspace 9\enspace 49\enspace 126\enspace 216\enspace 371\enspace 542\enspace 719\enspace 882\enspace 1094\enspace 661\enspace 540\enspace 414\enspace 269\enspace 176\enspace 111\enspace 35\enspace 20\enspace 10\enspace 3\enspace 1\enspace 1\enspace 1.$$

Các mệnh đề ngắn có xu hướng hữu ích hơn, bởi vì chúng rút gọn nhanh hơn thành các đơn vị.

Một mệnh đề đã học không thể bị thanh lọc nếu nó là lý do cho một trong các literal trên vết. Trong ví dụ của chúng ta, 12 trong số 6252 mệnh đề rơi vào loại này; chẳng hạn, $\overline{30}$ xuất hiện ở mức 10 của vết bởi vì '$\overline{30}\enspace \overline{33}\enspace \overline{39}\enspace 41\enspace \overline{42}\enspace \overline{45}\enspace 46\enspace \overline{48}\enspace \overline{54}\enspace \overline{57}$' đã được học, và chúng ta có thể cần biết mệnh đề đó trong một bước hợp giải tương lai.

Quá trình thanh lọc sẽ cố gắng loại bỏ ít nhất một nửa số mệnh đề đã học hiện có, sao cho còn lại nhiều nhất là 3126 mệnh đề. Chúng ta không được phép chạm vào 12 mệnh đề đang làm lý do; do đó chúng ta muốn quên đi 3114 trong số 6240 mệnh đề còn lại. Chúng ta nên trục xuất những mệnh đề nào trong số chúng?

Trong số nhiều heuristic đã được thử nghiệm, những heuristic thành công nhất trong thực tế dựa trên cái mà Gilles Audemard và Laurent Simon gọi là "khoảng cách khối literal" (literal block distance) [xem *Proc. Int. Joint Conference on Artificial Intelligence* **21** (2009), 399–404]. Họ nhận thấy rằng mỗi mức của vết có thể được coi là một khối gồm các biến ít nhiều có liên quan với nhau; do đó một mệnh đề dài có thể hóa ra lại hữu ích hơn một mệnh đề ngắn, nếu các literal của mệnh đề dài đều nằm trên chỉ một hoặc hai mức trong khi các literal của mệnh đề ngắn thuộc về ba mức trở lên.

Giả sử tất cả các literal của một mệnh đề $C = l_1 \lor \dots \lor l_r$ đều xuất hiện trong vết, hoặc một cách khẳng định dưới dạng $l_j$ hoặc một cách phủ định dưới dạng $\bar{l}_j$. Chúng ta có thể nhóm chúng theo mức sao cho có đúng $p + q$ mức được đại diện, trong đó $p$ mức chứa ít nhất một $l_j$ khẳng định và $q$ mức còn lại không chứa gì ngoài các $\bar{l}_j$. Khi đó $(p, q)$ là *chữ ký* (signature) của $C$ đối với vết, và $p + q$ là khoảng cách khối literal. Ví dụ, mệnh đề đầu tiên

<!-- [Vol. 4B | Book Page 257 | PDF Page 277] -->
<a id="page-257"></a>

học được từ $\textit{waerden}(3, 10; 97)$ trong lần chạy thử nghiệm của tác giả là

$$\overline{11}\enspace \overline{16}\enspace \overline{21}\enspace \overline{26}\enspace \overline{36}\enspace \overline{46}\enspace \overline{51}\enspace 61\enspace 66\enspace 91; \tag{122}$$

về sau, khi đến lúc xếp hạng các mệnh đề để thanh lọc, các giá trị và các mức trên vết của những literal đó được xác định bởi $\texttt{VAL}(11), \texttt{VAL}(16), \dots, \texttt{VAL}(91)$, lần lượt là

$$20\enspace 21\enspace 21\enspace 21\enspace 20\enspace 15\enspace 16\enspace 8\enspace 14\enspace 20.$$

Như vậy $61$ là đúng ở mức $8 \gg 1 = 4$; $\overline{46}$ và $66$ là đúng ở mức $15 \gg 1 = 14 \gg 1 = 7$; $\overline{51}$ là sai ở mức 8; các literal còn lại là một hỗn hợp đúng và sai ở mức 10; do đó $(122)$ có $p = 3$ và $q = 1$ đối với vết hiện hành.

Nếu $C$ có chữ ký $(p, q)$ và $C'$ có chữ ký $(p', q')$, trong đó $p \le p'$ và $q \le q'$ và $(p, q) \ne (p', q')$, chúng ta có thể kỳ vọng rằng $C$ có nhiều khả năng hữu ích hơn $C'$ trong các phép lan truyền tương lai. Kết luận tương tự cũng hợp lý khi $p + q = p' + q'$ và $p < p'$, bởi vì $C'$ sẽ không ép buộc được bất cứ điều gì cho đến khi các literal từ ít nhất $p + 1$ mức khác nhau đổi dấu. Những kỳ vọng trực giác này được củng cố bởi dữ liệu chi tiết sau đây thu được từ $\textit{waerden}(3, 10; 97)$:

$$\begin{pmatrix}
0 & 4 & 17 & 22 & 30 & 54 & 67 & 99 & 17 \\
17 & 81 & 191 & 395 & 360 & 404 & 438 & 66 & 6 \\
63 & 232 & 463 & 536 & 521 & 386 & 117 & 6 & 0 \\
52 & 243 & 291 & 298 & 308 & 112 & 22 & 0 & 0 \\
18 & 59 & 86 & 77 & 53 & 7 & 0 & 0 & 0 \\
0 & 8 & 3 & 10 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix} \quad \begin{pmatrix}
0 & 1 & 9 & 15 & 21 & 16 & 15 & 3 & 0 \\
7 & 26 & 74 & 107 & 82 & 57 & 16 & 1 & 0 \\
20 & 74 & 104 & 86 & 61 & 21 & 9 & 0 & 0 \\
13 & 40 & 37 & 16 & 14 & 4 & 0 & 0 & 0 \\
6 & 10 & 9 & 4 & 1 & 1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}$$

Ma trận bên trái cho biết có bao nhiêu trong số 6240 mệnh đề đủ điều kiện có một chữ ký $(p, q)$ cho trước, với $1 \le p \le 7$ và $0 \le q \le 8$; ma trận bên phải cho biết có bao nhiêu mệnh đề sẽ được sử dụng để phân giải các xung đột trong tương lai, nếu không có mệnh đề nào trong số chúng bị loại bỏ. Chẳng hạn, có 536 mệnh đề đã học với $p = q = 3$, trong đó chỉ có 86 mệnh đề thực sự tỏ ra hữu ích. Dữ liệu này được minh họa bằng đồ thị trong Hình 93, hiển thị các hình chữ nhật màu xám có diện tích tương ứng với ma trận bên trái, được phủ lên bởi các hình chữ nhật màu đen có diện tích tương ứng với ma trận bên phải. Chúng ta không thể đoán trước tương lai, nhưng $(p, q)$ nhỏ có xu hướng làm tăng tỷ lệ giữa màu đen và màu xám.

![Fig. 93. Learned clauses that have p positive and q all-negative levels. The gray ones will never be used again. Unfortunately, there's no easy way to distinguish gray from black without being clairvoyant.](../../assets/vol4b/fig93_learned_clauses_pq.png)

**Hình 93.** Các mệnh đề đã học có $p$ mức dương và $q$ mức toàn âm. Những mệnh đề màu xám sẽ không bao giờ được sử dụng lại nữa. Thật không may, không có cách dễ dàng nào để phân biệt màu xám với màu đen nếu không có khả năng thấu thị.

Tuy nhiên, một độc giả tinh ý sẽ tự hỏi làm thế nào mà các chữ ký như vậy lại được tìm ra, bởi vì chúng ta không thể tính chúng cho tất cả các mệnh đề cho đến khi tất cả các biến đều xuất hiện trong vết—và điều đó không xảy ra cho đến khi tất cả các mệnh đề đều được thỏa mãn! Câu trả lời [xem A. Goultiaeva và F. Bacchus, *LNCS* **7317** (2012), 30–43] là hoàn toàn có thể thực hiện một "lần chạy đầy đủ" (full run) trong đó *mọi* biến đều được gán một giá trị, bằng cách chỉ thực hiện một thay đổi nhỏ đối với hành vi thông thường của Thuật toán C: Thay vì

<!-- [Vol. 4B | Book Page 258 | PDF Page 278] -->
<a id="page-258"></a>

phân giải các xung đột ngay lập tức và nhảy lùi, chúng ta có thể tiếp tục đi tới sau mỗi xung đột cho đến khi mọi phép lan truyền dừng lại, và chúng ta có thể tiếp tục xây dựng vết theo cùng cách đó cho đến khi mọi biến đều hiện diện ở một mức nào đó. Các xung đột có thể đã xảy ra ở một vài mức khác nhau; nhưng chúng ta có thể phân giải chúng một cách an toàn vào lúc sau, đồng thời học các mệnh đề mới tại thời điểm đó. Trong lúc này, một vết đầy đủ cho phép chúng ta tính các chữ ký dựa trên các trường $\texttt{VAL}$. Và các trường $\texttt{VAL}$ đó sẽ đi vào các trường $\texttt{OVAL}$ sau khi nhảy lùi, vì vậy các biến trong mỗi khối sẽ có xu hướng duy trì mối quan hệ của chúng.

Bản cài đặt Thuật toán C của tác giả gán một giá trị tám bit

$$\texttt{RANGE}(c) \leftarrow \min\bigl(\lfloor 16(p + \alpha q)\rfloor, 255\bigr) \tag{123}$$

cho mỗi mệnh đề $c$; ở đây $\alpha$ là một tham số, $0 \le \alpha \le 1$. Chúng ta cũng đặt $\texttt{RANGE}(c) \leftarrow 0$ nếu $c$ là lý do cho một literal nào đó trong vết; $\texttt{RANGE}(c) \leftarrow 256$ nếu $c$ được thỏa mãn ở mức 0. Nếu có $m_j$ mệnh đề thuộc tầm (range) $j$, và nếu chúng ta muốn giữ nhiều nhất $T$ mệnh đề trong bộ nhớ, ta tìm $j \le 256$ lớn nhất sao cho

$$s_j = m_0 + m_1 + \dots + m_{j-1} \le T. \tag{124}$$

Sau đó chúng ta giữ lại tất cả các mệnh đề có $\texttt{RANGE}(c) < j$, cùng với $T - s_j$ mệnh đề "phân định hòa" (tie-breakers) có $\texttt{RANGE}(c) = j$ (trừ phi $j = 256$). Khi $\alpha$ có giá trị tương đối cao là $\frac{15}{16} = .9375$, quy tắc này về cơ bản bảo toàn nhiều nhất có thể các mệnh đề có khoảng cách khối literal nhỏ; và khi $p + q$ không đổi, nó ưu tiên những mệnh đề có $p$ nhỏ.

Ví dụ, với $\alpha = \frac{15}{16}$ và dữ liệu từ Hình 93, chúng ta giữ lại các mệnh đề có $p = (1, 2, 3, 4, 5)$ khi $q \le (5, 4, 3, 2, 0)$, tương ứng. Điều này cho chúng ta $s_{95} = 12 + 3069$ mệnh đề, chỉ thiếu 45 mệnh đề so với mục tiêu $T = 3126$. Vì vậy chúng ta cũng chọn thêm 45 mệnh đề phân định hòa từ 59 mệnh đề có $\texttt{RANGE}(c) = 95$, $(p, q) = (5, 1)$.

Việc phân định hòa có thể được thực hiện bằng cách sử dụng một heuristic thứ cấp $\texttt{ACT}(c)$, "độ tích cực của mệnh đề" (clause activity), tương tự như điểm độ tích cực của một biến nhưng dễ duy trì hơn. Nếu mệnh đề $c$ đã được sử dụng để phân giải các xung đột đánh số 3, 47, 95, 99, và 100, chẳng hạn, thì

$$\texttt{ACT}(c) = \varrho^{-3} + \varrho^{-47} + \varrho^{-95} + \varrho^{-99} + \varrho^{-100}. \tag{125}$$

Hệ số suy giảm $\varrho$ này (thông thường là $.999$) độc lập với hệ số $\rho$ được sử dụng cho độ tích cực của biến. Trong trường hợp của Hình 93, nếu 59 mệnh đề với $(p, q) = (5, 1)$ được sắp xếp theo thứ tự điểm $\texttt{ACT}$ tăng dần, mẫu xám-và-đen sẽ là

![Gray-and-black pattern of 59 clauses with (p,q)=(5,1) ordered by increasing ACT scores](../../assets/vol4b/fig_p258_act_bars.png)

$$\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\color{black}\blacksquare\blacksquare\color{gray}\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\blacksquare\,.$$

Vì vậy nếu chúng ta giữ lại 45 mệnh đề có độ tích cực cao nhất, ta sẽ thu được 8 trong số 10 mệnh đề hóa ra là hữu ích. (Độ tích cực của mệnh đề là những yếu tố dự báo không hoàn hảo, nhưng chúng thường tốt hơn đôi chút so với những gì ví dụ này gợi ý.)

Các bài tập 287 và 288 trình bày chi tiết đầy đủ về việc thanh lọc mệnh đề theo những ý tưởng này. Còn lại một câu hỏi: Sau khi hoàn tất một đợt thanh lọc, khi nào chúng ta nên lên lịch cho đợt tiếp theo? Các kết quả thành công thu được bằng cách có hai tham số, $\Delta_{\text{p}}$ và $\delta_{\text{p}}$. Ban đầu $M_{\text{p}} = \Delta_{\text{p}}$; sau đó sau mỗi đợt thanh lọc, ta đặt $\Delta_{\text{p}} \leftarrow \Delta_{\text{p}} + \delta_{\text{p}}$ và $M_{\text{p}} \leftarrow M_{\text{p}} + \Delta_{\text{p}}$. Ví dụ, nếu $\Delta_{\text{p}} = 10000$ và $\delta_{\text{p}} = 100$, việc thanh lọc sẽ xảy ra sau khi xấp xỉ $10000, 20100, 30300, 40600, \dots, k\Delta_{\text{p}} + \binom{k}{2}\delta_{\text{p}},$

<!-- [Vol. 4B | Book Page 259 | PDF Page 279] -->
<a id="page-259"></a>

$\dots$ mệnh đề đã được học; và số lượng mệnh đề vào đầu vòng thứ $k$ sẽ xấp xỉ $20000 + 200k = 2\Delta_{\text{p}} + 2k\delta_{\text{p}}$. (Xem bài tập 289.)

Chúng ta đã dựa cuộc thảo luận này trên $\textit{waerden}(3, 10; 97)$, vốn là một bài toán khá đơn giản. Lợi ích mà Thuật toán C thu được từ việc thanh lọc mệnh đề trên các bài toán lớn hơn tự nhiên sẽ đáng kể hơn nhiều. Ví dụ, $\textit{waerden}(3, 13; 160)$ chỉ lớn hơn $\textit{waerden}(3, 10; 97)$ một chút. Với $\Delta_{\text{p}} = 10000$ và $\delta_{\text{p}} = 100$, nó hoàn thành trong 132 gigamem, sau khi học 9.5 triệu mệnh đề và chỉ chiếm 503 nghìn ô $\texttt{MEM}$. Nếu không thanh lọc, nó chứng minh tính không thỏa mãn được sau khi học chỉ 7.1 triệu mệnh đề, nhưng với chi phí đắt hơn gấp mười lần: 4307 gigamem, và 102 triệu ô của $\texttt{MEM}$.

### \*Xả các literal và khởi động lại.

Thuật toán C tự ngắt ở bước C5 không chỉ để thanh lọc các mệnh đề mà còn để "xả các literal" (flush literals) vốn có thể không phải là những lựa chọn tốt nhất cho các quyết định trong vết. Nhiệm vụ giải một bài toán thỏa mãn được hóc búa là một màn giữ thăng bằng tinh tế: Chúng ta không muốn bị sa lầy vào phần sai của không gian tìm kiếm; nhưng chúng ta cũng không muốn đánh mất thành quả của công sức vất vả do "đổ nước tắm mà hất luôn cả đứa trẻ". Một sự thỏa hiệp tốt đẹp đã được tìm ra bởi Peter van der Tak, Antonio Ramos, và Marijn Heule [*J. Satisfiability, Bool. Modeling and Comp.* **7** (2011), 133–138], những người đã nghĩ ra một cách hữu ích để làm trẻ hóa vết theo định kỳ bằng cách đi theo các xu hướng trong điểm độ tích cực $\texttt{ACT}(k)$.

Hãy quay lại Bảng 3 để minh họa phương pháp của họ. Sau khi học mệnh đề $(116)$, Thuật toán C sẽ cập nhật vết bằng cách đặt $L_{44} \leftarrow 57$ ở mức 17; điều đó sẽ ép buộc $L_{45} \leftarrow \overline{66}$, bởi vì $39, 42, \dots, 63$ đều đã trở thành đúng; và các literal dương tiếp theo là $6, 58, 82, 86, 95, 96$ cũng sẽ gia nhập vết theo một thứ tự nào đó. Bước C5 sau đó có thể can thiệp để gợi ý rằng chúng ta nên cân nhắc việc xả một số hoặc tất cả $F = 52$ literal mà giá trị của chúng hiện đang được gán.

Các literal quyết định $\overline{53}, 55, 44, \dots, 51$ ở các mức $1, 2, 3, \dots, 17$ mỗi cái đều đã được chọn bởi vì chúng có điểm độ tích cực hiện hành lớn nhất khi mức của chúng bắt đầu. Nhưng điểm độ tích cực liên tục được cập nhật, nên những điểm cũ có thể đã khá lạc hậu so với thực tế hiện tại. Ví dụ, chúng ta vừa mới thúc đẩy $\texttt{ACT}(53), \texttt{ACT}(27), \texttt{ACT}(36), \texttt{ACT}(70), \dots,$ trong quá trình học $(116)$—xem $(115)$. Do đó hoàn toàn có khả năng một vài quyết định trong 17 quyết định đầu tiên không còn có vẻ khôn ngoan nữa, bởi vì những literal đó đã không tham gia vào bất kỳ xung đột gần đây nào.

Gọi $x_k$ là một biến có $\texttt{ACT}(k)$ cực đại, trong số tất cả các biến không nằm trong vết hiện tại. Thật dễ dàng để tìm một $k$ như vậy (xem bài tập 290). Bây giờ hãy xem xét, như một thí nghiệm tưởng tượng, điều gì sẽ xảy ra nếu chúng ta nhảy lùi một mạch về tận mức 0 tại thời điểm này và bắt đầu lại. Hãy nhớ lại rằng chiến lược lưu pha của chúng ta quy định rằng ta sẽ đặt $\texttt{OVAL}(j) \leftarrow \texttt{VAL}(j)$ ngay trước khi đặt $\texttt{VAL}(j) \leftarrow -1$, khi các biến trở thành chưa được gán.

Nếu bây giờ chúng ta khởi động lại tại bước C6 với $d \leftarrow 1$, tất cả các biến có độ tích cực vượt quá $\texttt{ACT}(k)$ sẽ nhận lại các giá trị trước đây của chúng (mặc dù không nhất thiết theo cùng thứ tự), bởi vì các literal tương ứng sẽ đi vào vết hoặc dưới dạng các quyết định hoặc dưới dạng các phép lan truyền bị ép buộc. Lịch sử sẽ ít nhiều tự lặp lại, bởi vì các phép gán cũ đã không gây ra bất kỳ xung đột nào, và bởi vì các pha đã được lưu lại.

Do đó, chúng ta thà tránh hầu hết việc hủy thiết lập rồi lại thiết lập qua lại này, bằng cách tái sử dụng vết và chỉ nhảy lùi một phần chặng đường, về mức đầu tiên

<!-- [Vol. 4B | Book Page 260 | PDF Page 280] -->
<a id="page-260"></a>

nơi mà các điểm độ tích cực hiện tại làm thay đổi đáng kể bức tranh toàn cảnh:

$$\begin{aligned}
&\text{Đặt } d' \leftarrow 0.\text{ Trong khi } \texttt{ACT}(|L_{i_{d'+1}}|) \ge \texttt{ACT}(k),\text{ đặt } d' \leftarrow d' + 1. \\
&\text{Sau đó nếu } d' < d,\text{ nhảy lùi về mức } d'.
\end{aligned} \tag{126}$$

Đây là kỹ thuật được gọi là "xả literal" (literal flushing), bởi vì nó loại bỏ các literal ở các mức từ $d' + 1$ đến $d$ và để nguyên các literal khác đã được gán. Nó chuyển hướng tìm kiếm sang vùng lãnh thổ mới một cách hiệu quả, mà không quyết liệt như một lần khởi động lại toàn bộ.

Chẳng hạn, trong Bảng 3, $\texttt{ACT}(49)$ có thể vượt quá điểm độ tích cực của mọi biến chưa được gán khác; và nó cũng có thể vượt quá $\texttt{ACT}(46)$, độ tích cực của literal quyết định $\overline{46}$ ở mức 15. Nếu 14 độ tích cực định hướng quyết định trước đó là $\texttt{ACT}(53), \texttt{ACT}(55), \dots, \texttt{ACT}(37)$ đều $\ge \texttt{ACT}(49)$, chúng ta sẽ xả tất cả các literal $L_{25}, L_{26}, \dots$ ở phía trên mức $d' = 14$, và bắt đầu một mức 15 mới.

Lưu ý rằng một số literal bị xả khác ngoài $\overline{46}$ thực sự có thể có độ tích cực lớn nhất trong tất cả. Trong những trường hợp như vậy, chúng sẽ tự chèn lại chính mình, trước khi 49 bước vào cuộc. Tuy nhiên, cuối cùng thì literal 49 cũng sẽ khai mào một mức mới trước khi một xung đột mới nảy sinh. (Xem bài tập 291.)

Kinh nghiệm cho thấy việc xả thực sự có thể cực kỳ hữu ích. Mặt khác, nó có thể gây hại nếu nó khiến chúng ta từ bỏ một hướng tấn công đang đơm hoa kết trái. Khi bộ giải đang chạy bon bon và học được hàng tá mệnh đề hữu ích, chúng ta không muốn làm hỏng chuyện bằng việc tự gây xáo trộn. Do đó, Armin Biere đã đưa ra một đại lượng thống kê hữu ích gọi là *độ linh hoạt* (agility), có xu hướng tương quan với mức độ đáng mong muốn của việc xả tại bất kỳ thời điểm cho trước nào. Ý tưởng của ông [*LNCS* **4996** (2008), 28–33] đẹp đẽ một cách giản dị: Chúng ta duy trì một biến nguyên 32-bit tên là $\texttt{AGILITY}$, ban đầu bằng không. Bất cứ khi nào một literal $l$ được đặt lên vết trong các bước C4, C6, hoặc C9, ta cập nhật độ linh hoạt bằng cách đặt

$$\texttt{AGILITY} \leftarrow \texttt{AGILITY} - (\texttt{AGILITY} \gg 13) + \bigl(\bigl((\texttt{OVAL}(|l|) - \texttt{VAL}(|l|)) \mathbin{\&} 1\bigr) \ll 19\bigr). \tag{127}$$

Nói cách khác, phân số $\texttt{AGILITY}/2^{32}$ về cơ bản được nhân với $1 - \delta$, sau đó được tăng thêm $\delta$ nếu phân cực mới của $l$ khác với phân cực trước đó của nó, trong đó $\delta = 2^{-13} \approx .0001$. Độ linh hoạt cao có nghĩa là rất nhiều phép lan truyền gần đây đang lật giá trị của các biến và thử các khả năng mới; độ linh hoạt thấp có nghĩa là thuật toán về cơ bản đang đi vào lối mòn, quay đều bánh xe tại chỗ và chẳng đi đến đâu.

**Bảng 4**
XẢ HAY KHÔNG XẢ?

$$\begin{array}{rcrcrc}
\hline
\multicolumn{6}{c}{\text{Đặt } a = \texttt{AGILITY}/2^{32}\text{ khi gán } M_{\text{f}} \leftarrow M + \Delta_{\text{f}},\text{ và đặt } \psi = 1/6,\enspace \theta = 17/16.} \\
\hline
\text{Nếu }\Delta_{\text{f}}\text{ là} & \text{thì xả nếu} & \text{Nếu }\Delta_{\text{f}}\text{ là} & \text{thì xả nếu} & \text{Nếu }\Delta_{\text{f}}\text{ là} & \text{thì xả nếu} \\
1 & a \le \phantom{\theta^1}\psi \approx .17 & 32 & a \le \theta^5\psi \approx .23 & 1024 & a \le \theta^{10}\psi \approx .31 \\
2 & a \le \phantom{^1}\theta\psi \approx .18 & 64 & a \le \theta^6\psi \approx .24 & 2048 & a \le \theta^{11}\psi \approx .32 \\
4 & a \le \theta^2\psi \approx .19 & 128 & a \le \theta^7\psi \approx .25 & 4096 & a \le \theta^{12}\psi \approx .34 \\
8 & a \le \theta^3\psi \approx .20 & 256 & a \le \theta^8\psi \approx .27 & 8192 & a \le \theta^{13}\psi \approx .37 \\
16 & a \le \theta^4\psi \approx .21 & 512 & a \le \theta^9\psi \approx .29 & 16384 & a \le \theta^{14}\psi \approx .39 \\
\hline
\end{array}$$

Được trang bị khái niệm về độ linh hoạt, cuối cùng chúng ta có thể phát biểu những gì Thuật toán C thực hiện khi bước C5 thấy $M \ge M_{\text{f}}$: Trước tiên $M_{\text{f}}$ được đặt lại thành $M + \Delta_{\text{f}}$, trong đó $\Delta_{\text{f}}$ là

<!-- [Vol. 4B | Book Page 261 | PDF Page 281] -->
<a id="page-261"></a>

một lũy thừa của hai được xác định bởi dãy "nhân đôi miễn cưỡng" (reluctant doubling) $\langle 1, 1, 2, 1, 1, 2, 4, 1, \dots\rangle$; dãy đó được thảo luận bên dưới và trong bài tập 293. Sau đó, độ linh hoạt được so sánh với một ngưỡng, phụ thuộc vào $\Delta_{\text{f}}$, theo lịch trình trong Bảng 4. (Tham số $\psi$ trong bảng đó có thể được nâng lên hoặc hạ xuống, nếu bạn muốn tăng hoặc giảm lượng xả.) Nếu độ linh hoạt đủ nhỏ, $x_k$ sẽ được tìm thấy và $(126)$ được thực hiện. Không có gì thay đổi nếu độ linh hoạt lớn hoặc nếu $d' = d$; ngược lại $(126)$ đã xả một số literal, bằng cách sử dụng các phép toán của bước C8.

### Các thuật toán Monte Carlo.

Bây giờ chúng ta hãy chuyển sang một cách hoàn toàn khác để tiếp cận các bài toán thỏa mãn được, dựa trên việc tìm nghiệm bằng các phương pháp hoàn toàn heuristic và ngẫu nhiên hóa, thường được gọi là *tìm kiếm cục bộ ngẫu nhiên* (stochastic local search). Chúng ta thường sử dụng những phương pháp như vậy trong cuộc sống hàng ngày, mặc dù không có gì đảm bảo sẽ thành công. Kỹ thuật định hướng thỏa mãn được đơn giản nhất thuộc loại này đã được giới thiệu bởi Jun Gu [xem *SIGART Bulletin* **3**, 1 (January 1992), 8–12] và bởi Christos Papadimitriou [*FOCS* **32** (1991), 163–169] như một sản phẩm phụ của những nghiên cứu tổng quát hơn:

> "Bắt đầu với một phép gán chân trị bất kỳ. Trong khi vẫn còn các mệnh đề chưa được thỏa mãn, hãy chọn bất kỳ một mệnh đề nào trong số đó, và lật một literal ngẫu nhiên trong nó."

Một số lập trình viên được biết đến là hay gỡ lỗi mã nguồn của họ theo kiểu cầu may, phần nào giống với cách tiếp cận này; và chúng ta biết rằng những thay đổi "mù quáng" như vậy là dại dột bởi vì chúng thường đưa thêm các lỗi mới vào. Tuy nhiên, ý tưởng này thực sự có giá trị khi được áp dụng cho tính thỏa mãn được, vì vậy chúng ta sẽ phát biểu nó thành một thuật toán:

**Thuật toán P** (*Tính thỏa mãn được bằng bước đi ngẫu nhiên*). Cho $m$ mệnh đề khác rỗng $C_1 \land \dots \land C_m$ trên $n$ biến Boole $x_1 \dots x_n$, thuật toán này hoặc tìm thấy một nghiệm hoặc kết thúc không thành công sau khi thực hiện $N$ phép thử.

- **P1.** [Khởi tạo.] Gán các giá trị Boole ngẫu nhiên cho $x_1 \dots x_n$. Đặt $j \leftarrow 0$, $s \leftarrow 0$, và $t \leftarrow 0$. (Chúng ta biết rằng có $s$ mệnh đề được thỏa mãn sau khi đã thực hiện $t$ lần lật.)
- **P2.** [Thành công?] Nếu $s = m$, kết thúc thành công với nghiệm $x_1 \dots x_n$. Ngược lại, đặt $j \leftarrow (j \bmod m) + 1$. Nếu mệnh đề $C_j$ được thỏa mãn bởi $x_1 \dots x_n$, đặt $s \leftarrow s + 1$ và lặp lại bước này.
- **P3.** [Xong chưa?] Nếu $t = N$, kết thúc không thành công.
- **P4.** [Lật một bit.] Giả sử mệnh đề $C_j$ là $(l_1 \lor \dots \lor l_k)$. Chọn một chỉ số ngẫu nhiên $i \in \{1, \dots, k\}$, và thay đổi biến $|l_i|$ sao cho literal $l_i$ trở thành đúng. Đặt $s \leftarrow 1$, $t \leftarrow t + 1$, và quay lại P2. $\blacksquare$

Giả sử, chẳng hạn, rằng chúng ta được cho bảy mệnh đề $R'$ của $(7)$. Khi đó $m = 7$, $n = 4$; và có hai nghiệm là $01{*}1$. Trong trường hợp này, mọi cấu hình không phải là nghiệm đều vi phạm một mệnh đề duy nhất; ví dụ, $1100$ vi phạm mệnh đề $\bar{1}\bar{2}3$, vì vậy bước P4 có khả năng ngang nhau trong việc đổi $1100$ thành $0100$, $1000$, hoặc $1110$, mà chỉ một trong số đó là gần hơn với một nghiệm. Một phân tích chính xác (xem bài tập 294) chỉ ra rằng Thuật toán P sẽ tìm thấy một nghiệm sau khi thực hiện trung bình $8.25$ lần lật. Điều đó không cải thiện gì so với việc tìm kiếm vét cạn qua tất cả $2^n = 16$ khả năng; nhưng một ví dụ nhỏ như thế này không cho chúng ta biết nhiều về những gì xảy ra khi $n$ lớn.

Papadimitriou nhận thấy rằng Thuật toán P hoạt động khá hiệu quả khi được áp dụng cho các bài toán 2SAT, bởi vì mỗi lần lật có cơ hội xấp xỉ 50-50 để đạt được

<!-- [Vol. 4B | Book Page 262 | PDF Page 282] -->
<a id="page-262"></a>

tiến bộ trong trường hợp đó. Vài năm sau, Uwe Schöning [*Algorithmica* **32** (2002), 615–623] phát hiện ra rằng thuật toán cũng hoạt động tốt một cách đáng ngạc nhiên trên các thực thể của 3SAT, mặc dù các lần lật khi $k > 2$ ở bước P4 có xu hướng đi "sai đường":

**Định lý U.** *Nếu các mệnh đề đã cho là thỏa mãn được, và nếu mỗi mệnh đề có nhiều nhất ba literal, Thuật toán P sẽ thành công với xác suất $\Omega\bigl((3/4)^n / n\bigr)$ sau khi thực hiện nhiều nhất $n$ lần lật.*

*Chứng minh.* Bằng cách lấy phần bù các biến, nếu cần thiết, ta có thể giả sử rằng $0 \dots 0$ là một nghiệm; dưới giả thiết này, mọi mệnh đề đều có ít nhất một literal âm. Gọi $X_t = x_1 + \dots + x_n$ là số lượng bit $1$ sau khi $t$ lần lật đã được thực hiện. Mỗi lần lật làm thay đổi $X_t$ một lượng $\pm 1$, và chúng ta muốn chỉ ra rằng có một cơ hội không tầm thường để $X_t$ trở thành $0$. Sau bước P1, biến ngẫu nhiên $X_0$ sẽ bằng $q$ với xác suất $\binom{n}{q}/2^n$.

Một mệnh đề chứa ba literal âm là tin tốt cho Thuật toán P, bởi vì nó chỉ bị vi phạm khi cả ba biến đều bằng $1$; một lần lật sẽ *luôn luôn* làm giảm $X_t$ trong trường hợp như vậy. Tương tự, một mệnh đề bị vi phạm có hai literal âm và một literal dương sẽ gọi một lần lật tạo ra tiến bộ trong $2/3$ số lần. Trường hợp xấu nhất chỉ xảy ra khi một mệnh đề có vấn đề chỉ có duy nhất một literal âm. Thật không may, theo những gì chúng ta biết thì mọi mệnh đề đều có thể thuộc về trường hợp xấu nhất này.

Thay vì nghiên cứu $X_t$, vốn phụ thuộc vào mẫu của các mệnh đề, việc nghiên cứu một biến ngẫu nhiên khác $Y_t$ được định nghĩa như sau sẽ dễ hơn nhiều: Ban đầu $Y_0 = X_0$; nhưng $Y_{t+1} = Y_t - 1$ chỉ khi bước P4 lật literal âm có chỉ số dưới nhỏ nhất; ngược lại $Y_{t+1} = Y_t + 1$. Ví dụ, sau khi xử lý một mệnh đề bị vi phạm chẳng hạn như $x_3 \lor \bar{x}_5 \lor \bar{x}_8$, ta có $X_{t+1} = X_t + (+1, -1, -1)$ nhưng $Y_{t+1} = Y_t + (+1, -1, +1)$ trong ba trường hợp có thể xảy ra. Hơn nữa, nếu mệnh đề chứa ít hơn ba literal, ta phạt $Y_{t+1}$ thậm chí còn nặng hơn, bằng cách chỉ cho phép nó bằng $Y_t - 1$ với xác suất $1/3$. (Chẳng hạn, sau một mệnh đề như $x_4 \lor \bar{x}_6$, ta đặt $Y_{t+1} = Y_t - 1$ chỉ trong $2/3$ số trường hợp khi $x_6$ được lật; ngược lại $Y_{t+1} = Y_t + 1$.)

Rõ ràng ta có $X_t \le Y_t$ với mọi $t$. Do đó $\Pr(X_t = 0) \ge \Pr(Y_t = 0)$, sau khi $t$ lần lật đã được thực hiện; và chúng ta đã định nghĩa mọi thứ sao cho việc tính $\Pr(Y_t = 0)$ khá dễ dàng, bởi vì $Y_t$ không phụ thuộc vào mệnh đề hiện tại $j$:

$$\Pr(Y_{t+1} = Y_t - 1) = 1/3 \quad\text{và}\quad \Pr(Y_{t+1} = Y_t + 1) = 2/3 \quad\text{khi}\quad Y_t > 0.$$

Thực vậy, lý thuyết về bước đi ngẫu nhiên được phát triển trong Mục 7.2.1.6 cho chúng ta biết cách đếm số lượng kịch bản bắt đầu với $Y_0 = q$ và kết thúc với $Y_t = 0$, sau khi $Y_t$ đã tăng $p$ lần và giảm $p + q$ lần trong khi vẫn giữ giá trị dương với $0 \le t < 2p + q$. Đó là "số bỏ phiếu" (ballot number) của Công thức 7.2.1.6–$(23)$,

$$C_{p, p+q-1} = \frac{q}{2p + q}\binom{2p + q}{p}. \tag{128}$$

Do đó xác suất để $Y_0 = q$ và $Y_t = 0$ lần đầu tiên khi $t = 2p + q$ chính xác là

$$f(p, q) = \frac{1}{2^n}\binom{n}{q}\frac{q}{2p + q}\binom{2p + q}{p}\left(\frac{1}{3}\right)^{p+q}\left(\frac{2}{3}\right)^p. \tag{129}$$

<!-- [Vol. 4B | Book Page 263 | PDF Page 283] -->
<a id="page-263"></a>

Mỗi giá trị của $p$ và $q$ đều mang lại một cận dưới cho xác suất để Thuật toán P thành công; và bài tập 296 chỉ ra rằng chúng ta thu được kết quả được khẳng định trong Định lý U bằng cách chọn $p = q \approx n/3$. $\blacksquare$

Định lý U có vẻ như vô nghĩa, bởi vì nó dự đoán sự thành công chỉ với xác suất nhỏ cỡ hàm mũ khi $N = n$. Nhưng nếu lần đầu không thành công, chúng ta có thể thử đi thử lại, bằng cách lặp lại Thuật toán P với các lựa chọn ngẫu nhiên khác nhau. Và nếu chúng ta lặp lại nó $Kn(4/3)^n$ lần, với $K$ đủ lớn, chúng ta gần như chắc chắn sẽ tìm thấy một nghiệm trừ phi các mệnh đề không thể cùng được thỏa mãn.

Trên thực tế, một điều thậm chí còn mạnh hơn thế nữa là đúng, bởi vì chứng minh của Định lý U chưa khai thác hết sức mạnh của Công thức $(129)$. Bài tập 297 tiến hành phân tích xa hơn, theo một cách đặc biệt giàu tính gợi mở, và chứng minh một kết quả sắc bén hơn nhiều:

**Hệ quả W.** *Khi Thuật toán P được áp dụng $K(4/3)^n$ lần với $N = 2n$ cho một tập hợp các mệnh đề bậc ba thỏa mãn được, xác suất thành công của nó vượt quá $1 - e^{-K/2}$.* $\blacksquare$

Nếu các mệnh đề $C_1 \land \dots \land C_m$ là không thỏa mãn được, Thuật toán P sẽ không bao giờ chứng minh được sự kiện đó một cách dứt khoát. Nhưng nếu chúng ta lặp lại nó $100(4/3)^n$ lần và không thu được nghiệm nào, Hệ quả W cho chúng ta biết rằng cơ hội thỏa mãn được là cực kỳ nhỏ (nhỏ hơn $10^{-21}$). Vì vậy, có thể đặt cược an toàn rằng không tồn tại nghiệm nào trong trường hợp như thế.

Như vậy Thuật toán P có một cơ hội tìm thấy nghiệm tốt đến đáng ngạc nhiên "khi nhắm mắt", trong lúc bước đi ngẫu nhiên trong không gian khổng lồ gồm tất cả $2^n$ vectơ nhị phân; và chúng ta hoàn toàn có thể hình dung rằng những kết quả thậm chí còn tốt hơn nữa sẽ khả thi nếu ta thiết kế các phương pháp bước đi ngẫu nhiên tiến hành với đôi mắt mở to. Do đó nhiều người đã thử nghiệm các chiến lược cố gắng đưa ra những lựa chọn thông minh về hướng đi tại mỗi bước lật. Một trong những cải tiến đơn giản nhất và tốt nhất trong số này, thường được biết đến với tên gọi WalkSAT, đã được tạo ra bởi B. Selman, H. A. Kautz, và B. Cohen [*Nat. Conf. Artificial Intelligence* **12** (1994), 337–343]:

**Thuật toán W** (*WalkSAT*). Cho $m$ mệnh đề khác rỗng $C_1 \land \dots \land C_m$ trên $n$ biến Boole $x_1 \dots x_n$, và một tham số "tránh tham lam" (greed-avoidance) $p$, thuật toán này hoặc tìm thấy một nghiệm hoặc kết thúc không thành công sau khi thực hiện $N$ phép thử. Nó sử dụng các mảng phụ trợ $c_1 \dots c_n$, $f_0 \dots f_{m-1}$, $k_1 \dots k_m$, và $w_1 \dots w_m$.

- **W1.** [Khởi tạo.] Gán các giá trị Boole ngẫu nhiên cho $x_1 \dots x_n$. Đồng thời đặt $r \leftarrow t \leftarrow 0$ và $c_1 \dots c_n \leftarrow 0 \dots 0$. Sau đó, với $1 \le j \le m$, đặt $k_j$ bằng số lượng literal đúng trong $C_j$; và nếu $k_j = 0$, đặt $f_r \leftarrow j$, $w_j \leftarrow r$, và $r \leftarrow r + 1$; hoặc nếu $k_j = 1$ và literal đúng duy nhất của $C_j$ là $x_i$ hoặc $\bar{x}_i$, đặt $c_i \leftarrow c_i + 1$. (Bây giờ $r$ là số lượng mệnh đề chưa được thỏa mãn, và mảng $f$ liệt kê chúng. Số $c_i$ là "chi phí" hay "số đếm đổ vỡ" (break count) đối với biến $x_i$, cụ thể là số lượng mệnh đề bổ sung sẽ trở thành sai nếu $x_i$ bị lật.)
- **W2.** [Xong chưa?] Nếu $r = 0$, kết thúc thành công với nghiệm $x_1 \dots x_n$. Ngược lại, nếu $t = N$, kết thúc không thành công.
- **W3.** [Chọn $j$.] Đặt $j \leftarrow f_q$, trong đó $q$ là ngẫu nhiên đều trong $\{0, 1, \dots, r - 1\}$. (Nói cách khác, chọn ngẫu nhiên một mệnh đề chưa được thỏa mãn $C_j$, coi mọi mệnh đề như vậy đều có khả năng được chọn ngang nhau; bài tập 3.4.1–3 thảo luận cách tốt nhất để tính $q$.) Giả sử mệnh đề $C_j$ là $(l_1 \lor \dots \lor l_k)$.

<!-- [Vol. 4B | Book Page 264 | PDF Page 284] -->
<a id="page-264"></a>

- **W4.** [Chọn $l$.] Gọi $c$ là chi phí nhỏ nhất trong số các literal $\{l_1, \dots, l_k\}$. Nếu $c = 0$, hoặc nếu $c \ge 1$ và $U \ge p$ trong đó $U$ phân phối đều trong $[0\,.\,.\,1)$, chọn ngẫu nhiên $l$ từ các literal có chi phí $c$. (Chúng ta gọi đây là một lựa chọn "tham lam", bởi vì việc lật $l$ sẽ cực tiểu hóa số lượng mệnh đề mới bị sai.) Ngược lại, chọn ngẫu nhiên $l$ trong $\{l_1, \dots, l_k\}$.
- **W5.** [Lật $l$.] Thay đổi giá trị của biến $|l|$, và cập nhật $r$, $c_1 \dots c_n$, $f_0 \dots f_{r-1}$, $k_1 \dots k_m$, $w_1 \dots w_m$ để thống nhất với giá trị mới này. (Bài tập 302 giải thích cách cài đặt các bước W4 và W5 một cách hiệu quả, với những thay đổi thân thiện với máy tính đối với các cấu trúc dữ liệu.) Đặt $t \leftarrow t + 1$ và quay lại W2. $\blacksquare$

Ví dụ, nếu chúng ta cố gắng thỏa mãn bảy mệnh đề của $(7)$ bằng Thuật toán W, như chúng ta đã làm trước đó với Thuật toán P, lựa chọn $x_1 x_2 x_3 x_4 = 0110$ vi phạm $\bar{2}\bar{3}4$; và $c_1 c_2 c_3 c_4$ hóa ra bằng $0110$ trong tình huống này. Vì vậy bước W4 sẽ chọn lật $x_4$, và chúng ta sẽ có nghiệm $0111$. (Xem bài tập 303.)

Lưu ý rằng bước W3 tập trung sự chú ý vào các mệnh đề mà biến của chúng cần thay đổi. Hơn nữa, một literal xuất hiện trong nhiều mệnh đề chưa được thỏa mãn nhất sẽ có khả năng cao nhất xuất hiện trong mệnh đề được chọn $C_j$.

Nếu không có phép lật miễn phí nào khả dụng, bước W4 sẽ đưa ra các lựa chọn không tham lam với xác suất $p$. Chính sách này giữ cho thuật toán khỏi bị mắc kẹt trong một vùng không thỏa mãn được mà từ đó không có lối thoát tham lam nào. Các thử nghiệm sâu rộng của S. Seitz, M. Alava, và P. Orponen [*J. Statistical Mechanics* (June 2005), P06006:1–27] chỉ ra rằng lựa chọn tốt nhất cho $p$ là $.57$ khi giải quyết các bài toán 3SAT ngẫu nhiên lớn và khi $N = \infty$. Ví dụ, với thiết lập này của $p$, và với $m = 4.2n$ mệnh đề 3-literal ngẫu nhiên, Thuật toán W hoạt động cực kỳ tốt: Nó có xu hướng tìm thấy nghiệm sau khi thực hiện ít hơn $10{,}000n$ lần lật khi $n = 10^4$, và ít hơn $2500n$ lần lật khi $10^5 \le n \le 10^6$.

Thế còn tham số $N$ thì sao? Chúng ta nên đặt nó bằng $2n$ (như được khuyến nghị cho các bài toán 3SAT đối với Thuật toán P), hay có lẽ bằng $n^2$ (như được khuyến nghị cho 2SAT trong bài tập 299), hay bằng $2500n$ (như vừa đề cập cho 3SAT trong Thuật toán W), hay bằng một giá trị nào khác? Khi chúng ta sử dụng một thuật toán như WalkSAT, vốn có hành vi có thể biến động dữ dội tùy thuộc vào các lựa chọn ngẫu nhiên và vào các đặc tính chưa biết của dữ liệu, việc "cắt lỗ" và bắt đầu lại từ đầu với một mẫu số ngẫu nhiên hoàn toàn mới thường là khôn ngoan.

Bài tập 306 chứng minh rằng một thuật toán như vậy luôn có một giá trị ngưỡng cắt tối ưu $N = N^*$, giúp cực tiểu hóa thời gian kỳ vọng để đạt tới thành công khi thuật toán được khởi động lại sau mỗi lần thất bại. Đôi khi $N^* = \infty$ là lựa chọn tốt nhất, nghĩa là chúng ta nên luôn tiếp tục cày sâu tiến tới; trong các trường hợp khác $N^*$ lại khá nhỏ.

Nhưng $N^*$ chỉ tồn tại trên lý thuyết, và lý thuyết đó đòi hỏi sự hiểu biết hoàn hảo về hành vi của thuật toán. Trong thực tế, chúng ta thường có rất ít hoặc không có thông tin gì về việc $N$ nên được chỉ định như thế nào là tốt nhất. May mắn thay, vẫn có một cách hiệu quả để tiến hành, bằng cách sử dụng khái niệm *nhân đôi miễn cưỡng* (reluctant doubling) được giới thiệu bởi M. Luby, A. Sinclair, và D. Zuckerman [*Information Proc. Letters* **47** (1993), 173–180], những người đã định nghĩa dãy thú vị sau:

$$S_1, S_2, \dots = 1, 1, 2, 1, 1, 2, 4, 1, 1, 2, 1, 1, 2, 4, 8, 1, 1, 2, 1, 1, 2, 4, 1, 1, 2, \dots\,. \tag{130}$$

<!-- [Vol. 4B | Book Page 265 | PDF Page 285] -->
<a id="page-265"></a>

Các phần tử của dãy này đều là lũy thừa của 2. Hơn nữa ta có $S_{n+1} = 2S_n$ nếu số $S_n$ đã xuất hiện một số chẵn lần, ngược lại $S_{n+1} = 1$. Một cách thuận tiện để sinh dãy này là làm việc với hai số nguyên $(u, v)$, và bắt đầu với $(u_1, v_1) = (1, 1)$; sau đó

$$(u_{n+1}, v_{n+1}) = \bigl(u_n \mathbin{\&} -u_n = v_n \mathbin{?} (u_n + 1, 1) : (u_n, 2v_n)\bigr). \tag{131}$$

Các cặp liên tiếp là $(1, 1), (2, 1), (2, 2), (3, 1), (4, 1), (4, 2), (4, 4), (5, 1), \dots,$ và ta có $S_n = v_n$ với mọi $n \ge 1$.

Chiến lược nhân đôi miễn cưỡng là chạy Thuật toán W lặp đi lặp lại với $N = cS_1, cS_2, cS_3, \dots,$ cho đến khi đạt được thành công, trong đó $c$ là một hằng số nào đó. Bài tập 308 chứng minh rằng thời gian chạy kỳ vọng $X$ thu được theo cách này vượt quá mức tối ưu nhiều nhất là một thừa số $O(\log X)$. Các dãy khác ngoài $\langle S_n\rangle$ cũng có tính chất này, và đôi khi chúng còn tốt hơn (xem bài tập 311). Chính sách tốt nhất có lẽ là sử dụng $\langle cS_n\rangle$, trong đó $c$ biểu thị phỏng đoán tốt nhất của chúng ta về giá trị của $N^*$; bằng cách này chúng ta phòng ngừa rủi ro trong trường hợp $c$ quá nhỏ.

### Bổ đề Cục bộ.

Sự tồn tại của các mẫu tổ hợp cụ thể thường được xác lập bằng cách sử dụng một kỹ thuật chứng minh phi kiến tạo gọi là "phương pháp xác suất" (probabilistic method), do Paul Erdős tiên phong. Nếu chúng ta có thể chỉ ra rằng $\Pr(X) > 0$, trong một không gian xác suất nào đó, thì $X$ phải đúng trong ít nhất một trường hợp. Ví dụ [*Bull. Amer. Math. Soc.* **53** (1947), 292–294], Erdős đã đưa ra nhận xét nổi tiếng rằng có một đồ thị $G$ trên $n$ đỉnh sao cho cả $G$ lẫn $\overline{G}$ đều không chứa một $k$-clique, bất cứ khi nào

$$\binom{n}{k} < 2^{k(k-1)/2 - 1}. \tag{132}$$

Bởi vì nếu chúng ta xét một đồ thị ngẫu nhiên $G$, mà mỗi cạnh trong số $\binom{n}{2}$ cạnh của nó hiện diện với xác suất $1/2$, và nếu $U$ là một tập con cụ thể bất kỳ gồm $k$ đỉnh trong $G$, xác suất để hoặc $G\mathbin{|}U$ hoặc $\overline{G}\mathbin{|}U$ là một đồ thị đầy đủ rõ ràng là $2/2^{k(k-1)/2}$. Do đó xác suất để điều này không xảy ra với bất kỳ tập con nào trong số $\binom{n}{k}$ tập con $U$ là ít nhất $1 - \binom{n}{k}2^{1-k(k-1)/2}$. Xác suất này là dương; vì vậy một đồ thị như thế phải tồn tại.

Chứng minh vừa nêu không cung cấp bất kỳ cách xây dựng tường minh nào. Nhưng nó thực sự chỉ ra rằng chúng ta có thể tìm thấy một đồ thị như vậy bằng cách thực hiện trung bình nhiều nhất là $1/\bigl(1 - \binom{n}{k}2^{1-k(k-1)/2}\bigr)$ phép thử ngẫu nhiên, miễn là $n$ và $k$ đủ nhỏ để chúng ta có thể kiểm tra tất cả $\binom{n}{k}$ đồ thị con trong một khoảng thời gian hợp lý.

Các phép tính xác suất thuộc loại này thường bị phức tạp hóa bởi sự phụ thuộc giữa các biến cố ngẫu nhiên đang được xem xét. Ví dụ, sự hiện diện của một clique ở một phần của đồ thị ảnh hưởng đến khả năng xảy ra của nhiều clique khác có chung một số đỉnh với nó. Nhưng các mối phụ thuộc lẫn nhau thường mang tính cục bộ cao, đến mức các biến cố "ở xa" về cơ bản là độc lập với nhau. László Lovász đã giới thiệu một cách quan trọng để xử lý các tình huống như vậy vào đầu những năm 1970, và cách tiếp cận của ông đã được biết đến với tên gọi "Bổ đề Cục bộ" (Local Lemma) bởi vì nó đã được sử dụng để thiết lập nhiều định lý. Được công bố lần đầu tiên dưới dạng một bổ đề ở trang 616–617 của một bài báo dài hơn [Erdős và Lovász, *Infinite and Finite Sets*, *Colloquia Math. Soc. János Bolyai* **10** (1975), 609–627], và sau đó được mở rộng sang dạng "lệch" (lopsided) [P. Erdős và J. Spencer, *Discrete Applied Math.* **30** (1991), 151–154], nó có thể được phát biểu như sau:

<!-- [Vol. 4B | Book Page 266 | PDF Page 286] -->
<a id="page-266"></a>

**Bổ đề L.** *Cho $A_1, \dots, A_m$ là các biến cố trong một không gian xác suất nào đó. Cho $G$ là một đồ thị trên các đỉnh $\{1, \dots, m\}$, và cho $(p_1, \dots, p_m)$ là các số sao cho*

$$\Pr(A_i \mid \overline{A}_{j_1} \cap \dots \cap \overline{A}_{j_k}) \le p_i \text{ bất cứ khi nào } k \ge 0 \text{ và } i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k. \tag{133}$$

*Khi đó $\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) > 0$ bất cứ khi nào $(p_1, \dots, p_m)$ nằm trong một tập hợp xác định $\mathcal{R}(G)$.* $\blacksquare$

Trong các ứng dụng, chúng ta coi các $A_j$ là những biến cố "xấu", tức là những điều kiện không mong muốn cản trở bất cứ thứ gì mà chúng ta đang cố gắng tìm kiếm. Đồ thị $G$ được gọi là một "đồ thị phụ thuộc lệch" (lopsidependency graph) cho ứng dụng của chúng ta; cái tên này được đặt ra như một sự mở rộng từ thuật ngữ gốc "đồ thị phụ thuộc" (dependency graph) của Lovász, vốn giả định điều kiện ngặt '$= p_i$' thay cho '$\le p_i$' trong $(133)$.

Tập hợp $\mathcal{R}(G)$ gồm các cận xác suất mà với chúng ta có thể đảm bảo rằng tất cả các biến cố xấu đều có thể đồng thời tránh được, khi cho trước $(133)$, sẽ được thảo luận thêm ở bên dưới. Nếu $G$ là đồ thị đầy đủ $K_m$, sao cho $(133)$ chỉ đơn giản phát biểu rằng $\Pr(A_i) \le p_i$, thì $\mathcal{R}(G)$ rõ ràng là $\{(p_1, \dots, p_m) \mid (p_1, \dots, p_m) \ge (0, \dots, 0) \text{ và } p_1 + \dots + p_m < 1\}$; đây là $\mathcal{R}(G)$ nhỏ nhất có thể. Ở thái cực kia, nếu $G$ là đồ thị rỗng $\overline{K_m}$, ta thu được $\{(p_1, \dots, p_m) \mid 0 \le p_j < 1 \text{ với } 1 \le j \le m\}$, là $\mathcal{R}(G)$ lớn nhất có thể. Việc thêm một cạnh vào $G$ làm cho $\mathcal{R}(G)$ nhỏ đi. Lưu ý rằng, nếu $(p_1, \dots, p_m)$ nằm trong $\mathcal{R}(G)$ và $0 \le p'_j \le p_j$ với $1 \le j \le m$, thì $(p'_1, \dots, p'_m) \in \mathcal{R}(G)$.

Lovász đã phát hiện ra một điều kiện cục bộ thanh lịch đủ để làm cho Bổ đề L có thể áp dụng rộng rãi [xem J. Spencer, *Discrete Math.* **20** (1977), 69–76]:

**Định lý L.** *Vectơ xác suất $(p_1, \dots, p_m)$ nằm trong $\mathcal{R}(G)$ khi có các số $0 \le \theta_1, \dots, \theta_m < 1$ sao cho*

$$p_i = \theta_i \prod_{i \text{ --- } j \text{ trong } G} (1 - \theta_j). \tag{134}$$

*Chứng minh.* Bài tập 344(e) chứng minh rằng $\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) \ge (1 - \theta_1) \dots (1 - \theta_m)$. $\blacksquare$

James B. Shearer [*Combinatorica* **5** (1985), 241–245] đã tiến tới xác định phạm vi cực đại chính xác của $\mathcal{R}(G)$ cho mọi đồ thị $G$, như chúng ta sẽ thấy sau; và ông cũng thiết lập trường hợp đặc biệt quan trọng sau đây:

**Định lý J.** *Giả sử mọi đỉnh của $G$ đều có bậc $\le d$, trong đó $d > 1$. Khi đó $(p, \dots, p) \in \mathcal{R}(G)$ khi $p \le (d - 1)^{d-1}/d^d$.*

*Chứng minh.* Xem lập luận quy nạp thú vị trong bài tập 317. $\blacksquare$

Điều kiện này trên $p$ nghiệm đúng bất cứ khi nào $p \le 1/(ed)$ (xem bài tập 319).

Các nghiên cứu sâu hơn đã dẫn đến một bất ngờ lớn: Bổ đề Cục bộ chỉ chứng minh rằng các mẫu tổ hợp mong muốn *tồn tại*, mặc dù chúng có thể rất hiếm. Nhưng Robin Moser và Gábor Tardos đã phát hiện ra [*JACM* **57** (2010), 11:1–11:15] rằng chúng ta có thể *tính toán* hiệu quả một mẫu tránh được tất cả các $A_j$ xấu, bằng cách sử dụng một thuật toán đơn giản đến mức gần như khó tin, tương tự như WalkSAT!

**Thuật toán M** (*Lấy mẫu lại cục bộ — Local resampling*). Cho $m$ biến cố $\{A_1, \dots, A_m\}$ phụ thuộc vào $n$ biến Boole $\{x_1, \dots, x_n\}$, thuật toán này hoặc tìm thấy một vectơ $x_1 \dots x_n$ mà với nó không có biến cố nào đúng, hoặc lặp vô hạn. Chúng ta giả sử rằng $A_j$ là một hàm của các biến $\{x_k \mid k \in \Xi_j\}$ đối với một tập con cho trước nào đó $\Xi_j \subseteq \{1, \dots, n\}$.

<!-- [Vol. 4B | Book Page 267 | PDF Page 287] -->
<a id="page-267"></a>

Bất cứ khi nào thuật toán gán một giá trị cho $x_k$, nó đặt $x_k \leftarrow 1$ với xác suất $\xi_k$ và $x_k \leftarrow 0$ với xác suất $1 - \xi_k$, trong đó $\xi_k$ là một tham số cho trước khác.

- **M1.** [Khởi tạo.] Với $1 \le k \le n$, đặt $x_k \leftarrow [U < \xi_k]$, trong đó $U$ phân phối đều trong $[0\,.\,.\,1)$.
- **M2.** [Chọn $j$.] Đặt $j$ bằng chỉ số của một biến cố bất kỳ sao cho $A_j$ là đúng. Nếu không tồn tại $j$ nào như vậy, kết thúc thành công vì đã tìm thấy một nghiệm $x_1 \dots x_n$.
- **M3.** [Lấy mẫu lại cho $A_j$.] Với mỗi $k \in \Xi_j$, đặt $x_k \leftarrow [U < \xi_k]$, trong đó $U$ phân phối đều trong $[0\,.\,.\,1)$. Quay lại M2. $\blacksquare$

(Chúng ta đã phát biểu Thuật toán M theo các biến nhị phân $x_k$ hoàn toàn là để cho thuận tiện. Những ý tưởng tương tự vẫn áp dụng được khi mỗi $x_k$ có một phân phối xác suất rời rạc trên một tập giá trị *bất kỳ*, có thể khác nhau đối với mỗi $k$.)

Để gắn kết thuật toán này với Bổ đề Cục bộ, chúng ta giả sử rằng biến cố $A_i$ xảy ra với xác suất $\le p_i$ bất cứ khi nào các biến mà nó phụ thuộc vào có phân phối đã cho. Ví dụ, nếu $A_i$ là biến cố "$x_3 \ne x_5$" thì $p_i$ phải lớn hơn hoặc bằng $\xi_3(1 - \xi_5) + (1 - \xi_3)\xi_5$.

Chúng ta cũng giả sử rằng có một đồ thị $G$ trên các đỉnh $\{1, \dots, m\}$ sao cho điều kiện $(133)$ là đúng, và $i \mathrel{\text{---}} j$ bất cứ khi nào $i \ne j$ và $\Xi_i \cap \Xi_j \ne \emptyset$. Khi đó $G$ là một đồ thị phụ thuộc phù hợp cho $\{A_1, \dots, A_m\}$, bởi vì các biến cố $A_{j_1}, \dots, A_{j_k}$ không thể nào ảnh hưởng đến $A_i$ khi $i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k$. (Những biến cố đó không có chung biến nào với $A_i$.) Đôi khi chúng ta cũng có thể xoay xở với ít cạnh hơn bằng cách làm cho $G$ trở thành một đồ thị *phụ thuộc lệch*; xem bài tập 351.

Thuật toán M có thể thành công với các biến cố cho trước *bất kỳ*, thuần túy nhờ may mắn. Nhưng nếu các điều kiện của Bổ đề Cục bộ được thỏa mãn, sự thành công có thể được đảm bảo:

**Định lý M.** *Nếu $(133)$ nghiệm đúng với các xác suất thỏa mãn điều kiện $(134)$ của Định lý L, bước M3 được thực hiện cho $A_j$ trung bình nhiều nhất là $\theta_j / (1 - \theta_j)$ lần.*

*Chứng minh.* Bài tập 352 chỉ ra rằng kết quả này là một hệ quả của phép phân tích tổng quát hơn được thực hiện ở bên dưới. Cận trên vừa nêu là một tin tốt, bởi vì $\theta_j$ thường khá nhỏ. $\blacksquare$

### Vết và các mảnh ghép.

Cách tốt nhất để hiểu tại sao Thuật toán M lại hiệu quả đến vậy là nhìn nhận nó một cách đại số theo khái niệm "vết" (traces). Lý thuyết vết là một lĩnh vực toán học tuyệt đẹp, trong đó những chứng minh giản dị đến kinh ngạc cho các kết quả sâu sắc đã được khám phá. Những ý tưởng cơ bản của nó lần đầu tiên được hình thức hóa bởi P. Cartier và D. Foata [*Lecture Notes in Math.* **85** (1969)], sau đó được phát triển một cách độc lập từ một góc nhìn khác bởi R. M. Keller [*JACM* **20** (1973), 514–537, 696–710] và A. Mazurkiewicz ["Concurrent program schemes and their interpretations," DAIMI Report PB 78 (Aarhus University, July 1977)]. Những tiến bộ đáng kể đã được thực hiện bởi G. X. Viennot [*Lecture Notes in Math.* **1234** (1985), 321–350], người đã trình bày nhiều ứng dụng sâu rộng và giải thích cách lý thuyết này có thể dễ dàng được hình dung trực quan theo cái mà ông gọi là "các đống mảnh ghép" (heaps of pieces).

Lý thuyết vết là ngành nghiên cứu các tích đại số mà các biến của chúng không nhất thiết giao hoán. Do đó nó tạo thành một cây cầu nối giữa việc nghiên cứu các xâu (trong đó, chẳng hạn, $acbbaca$ hoàn toàn phân biệt với $baccaab$) và việc nghiên cứu đại số giao hoán thông thường (trong đó cả hai ví dụ kia đều bằng

<!-- [Vol. 4B | Book Page 268 | PDF Page 288] -->
<a id="page-268"></a>

$aaabbcc = a^3b^2c^2$). Mỗi cặp chữ cái kề nhau $\{a, b\}$ hoặc *giao hoán* (commutes), nghĩa là $ab = ba$, hoặc *xung khắc* (clashes), nghĩa là $ab$ khác với $ba$. Chẳng hạn, nếu chúng ta quy định rằng $a$ giao hoán với $c$ nhưng $b$ xung khắc với cả $a$ lẫn $c$, thì $acbbaca$ bằng với $cabbaac$, và nó có tổng cộng sáu biến thể; tương tự, có mười cách tốt ngang nhau để viết $baccaab$.

Nói một cách hình thức, một *vết* (trace) là một lớp tương đương của các xâu có thể được chuyển đổi qua lại cho nhau bằng cách liên tiếp đổi chỗ các cặp chữ cái kề nhau không xung khắc. Nhưng chúng ta không cần phải cầu kỳ về việc có mặt các lớp tương đương; ta có thể đơn giản biểu diễn một vết bằng bất kỳ một xâu nào trong các xâu tương đương của nó, giống hệt như khi chúng ta không phân biệt giữa các phân số tương đương như $1/2$ và $3/6$.

Mọi đồ thị mà các đỉnh của nó biểu diễn các chữ cái phân biệt đều xác định một họ các vết trên các chữ cái đó, khi chúng ta quy định rằng hai chữ cái xung khắc khi và chỉ khi chúng kề nhau trong đồ thị. Ví dụ, đồ thị đường đi $a \mathrel{\text{---}} b \mathrel{\text{---}} c$ tương ứng với các quy tắc đã nêu ở trên. Các vết phân biệt cho đồ thị này là

$$\epsilon, a, b, c, aa, ab, ac, ba, bb, bc, cb, cc, aaa, aab, \dots, ccb, ccc, aaaa, \dots \tag{135}$$

nếu chúng ta liệt kê chúng trước hết theo kích thước và sau đó theo thứ tự từ điển. (Lưu ý rằng $ca$ vắng mặt, bởi vì $ac$ đã xuất hiện rồi.) Đồ thị đầy đủ $K_n$ xác định các vết giống hệt như các xâu, khi *không có gì* giao hoán cả; đồ thị rỗng $\overline{K_n}$ xác định các vết giống hệt như các đơn thức, khi *mọi thứ* đều giao hoán. Nếu chúng ta sử dụng đường đi $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$ để định nghĩa các sự xung khắc, thì các vết $bcebafdc$ và $efbcdbca$ hóa ra là như nhau.

Viennot nhận thấy rằng tính giao hoán từng phần thực chất là một khái niệm quen thuộc, nếu chúng ta coi các chữ cái là những "mảnh ghép" (pieces) chiếm giữ "lãnh thổ" (territory). Các mảnh ghép xung khắc khi và chỉ khi lãnh thổ của chúng chồng lấn lên nhau; các mảnh ghép giao hoán khi và chỉ khi lãnh thổ của chúng rời nhau. Một vết tương ứng với việc xếp chồng các mảnh ghép lên trên nhau, từ trái sang phải, để cho mỗi mảnh ghép mới "rơi xuống" cho đến khi nó hoặc nằm trên mặt đất hoặc nằm đè lên một mảnh ghép khác. Trong trường hợp sau, nó phải nằm đè lên mảnh ghép gần nhất mà nó xung khắc. Ông gọi cấu hình này là một *empilement* (sự chất đống)—một từ tiếng Pháp rất hay.

Chính xác hơn, mỗi mảnh ghép $a$ được gán một tập con khác rỗng $T(a)$ của một vũ trụ nào đó, và ta nói rằng $a$ xung khắc với $b$ khi và chỉ khi $T(a) \cap T(b) \ne \emptyset$. Ví dụ, các ràng buộc của đồ thị $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$ nảy sinh khi ta đặt

$$T(a) = \{1, 2\}, \quad T(b) = \{2, 3\}, \quad T(c) = \{3, 4\}, \quad \dots, \quad T(f) = \{6, 7\};$$

khi đó các vết $bcebafdc$ và $efbcdbca$ đều có

![Eq. (136): Empilement of traces bcebafdc and efbcdbca](../../assets/vol4b/eq136_empilement.png)

$$\tag{136}$$

làm cấu hình chất đống (empilement) của chúng. (Những độc giả từng chơi trò chơi Tetris® sẽ hiểu ngay lập tức cách các sơ đồ như vậy được hình thành, mặc dù các mảnh ghép trong lý thuyết vết khác với các mảnh ghép của Tetris bởi vì chúng chỉ chiếm một tầng ngang duy nhất. Hơn nữa, mỗi loại mảnh ghép luôn rơi xuống tại cùng một vị trí chính xác; và lãnh thổ $T(a)$ của một mảnh ghép có thể có "các lỗ thủng"—nó không nhất thiết phải liên thông.)

<!-- [Vol. 4B | Book Page 269 | PDF Page 289] -->
<a id="page-269"></a>

Hai vết là như nhau khi và chỉ khi chúng có cùng một cấu hình chất đống. Trên thực tế, sơ đồ này ngầm định nghĩa một thứ tự bộ phận trên các mảnh ghép xuất hiện; và số lượng các xâu khác nhau biểu diễn một vết cho trước bất kỳ chính là số cách sắp xếp tôpô cho thứ tự bộ phận đó (xem bài tập 324).

Mỗi vết $\alpha$ có một *độ dài* (length), ký hiệu là $|\alpha|$, tức là số lượng chữ cái trong bất kỳ xâu tương đương nào của nó. Nó cũng có một *chiều cao* (height), viết là $h(\alpha)$, tức là số lượng tầng trong cấu hình chất đống của nó. Ví dụ, $|bcebafdc| = 8$ và $h(bcebafdc) = 4$.

### Số học trên các vết.

Để nhân các vết, chúng ta chỉ việc ghép nối chúng lại. Chẳng hạn, nếu $\alpha = bcebafdc$ là vết tương ứng với $(136)$, thì $\alpha\alpha^R = bcebafdccdfabecb$ có cấu hình chất đống sau đây:

![Eq. (137): Empilement multiplication of alpha and alpha^R](../../assets/vol4b/eq137_trace_mult.png)

$$\tag{137}$$

Thuật toán trong bài tập 327 phát biểu thủ tục này một cách chính xác. Chỉ cần suy nghĩ một chút là thấy ngay rằng $|\alpha\beta| = |\alpha| + |\beta|$, $h(\alpha\beta) \le h(\alpha) + h(\beta)$, và $h(\alpha\alpha^R) = 2h(\alpha)$.

Các vết cũng có thể được *chia*, theo nghĩa là $\alpha = (\alpha\beta)/\beta$ có thể được xác định duy nhất khi biết trước $\alpha\beta$ và $\beta$. Tất cả những gì chúng ta phải làm là gỡ bỏ các mảnh ghép của $\beta$ khỏi các mảnh ghép của $\alpha\beta$, từng mảnh một, làm việc từ đỉnh của cấu hình chất đống đi xuống. Tương tự, giá trị của $\beta = \alpha \backslash (\alpha\beta)$ có thể được tính từ các vết $\alpha$ và $\alpha\beta$. (Xem các bài tập 328 và 329.)

Lưu ý rằng chúng ta có thể xoay các sơ đồ như $(136)$ và $(137)$ đi một góc 90 độ, qua đó để các mảnh ghép "rơi" sang *bên trái* thay vì rơi xuống dưới. (Chúng ta đã sử dụng cách tiếp cận từ trái sang phải cho các mục đích tương tự trong Mục 5.3.4, Hình 50.) Hoặc chúng ta có thể để chúng rơi hướng lên trên, hoặc sang bên phải. Những hướng đặt khác nhau đôi khi lại tự nhiên hơn, tùy thuộc vào những gì chúng ta đang cố gắng thực hiện.

Chúng ta cũng có thể cộng và trừ các vết, qua đó thu được các đa thức theo các biến chỉ giao hoán từng phần. Những đa thức như vậy có thể được nhân theo cách thông thường; ví dụ, $(\alpha + \beta)(\gamma - \delta) = \alpha\gamma - \alpha\delta + \beta\gamma - \beta\delta$. Thực vậy, chúng ta thậm chí có thể làm việc với các tổng *vô hạn*, ít nhất là về mặt hình thức: Hàm sinh cho tất cả các vết thuộc về đồ thị $a \mathrel{\text{---}} b \mathrel{\text{---}} c$ là

$$1 + a + b + c + aa + ab + ac + ba + bb + bc + cb + cc + aaa + \dots + ccc + aaaa + \dots\,. \tag{138}$$

(Hãy so sánh với $(135)$; giờ đây chúng ta dùng $1$, chứ không phải $\epsilon$, để đại diện cho xâu rỗng.)

Tổng vô hạn $(138)$ thực sự có thể được biểu diễn dưới dạng đóng: Nó bằng

$$\frac{1}{1 - a - b - c + ac} = 1 + (a + b + c - ac) + (a + b + c - ac)^2 + \dots, \tag{139}$$

<!-- [Vol. 4B | Book Page 270 | PDF Page 290] -->
<a id="page-270"></a>

một đồng nhất thức đúng không chỉ khi các biến giao hoán, mà còn đúng trong đại số các vết, khi các biến chỉ giao hoán lúc chúng không xung khắc.

Trong chuyên khảo gốc năm 1969 của mình, Cartier và Foata đã chỉ ra rằng tổng của tất cả các vết đối với một đồ thị *bất kỳ* có thể được biểu diễn theo một cách đơn giản đáng kinh ngạc giúp tổng quát hóa $(139)$. Hãy định nghĩa *hàm Möbius* của một vết $\alpha$ đối với một đồ thị $G$ theo quy tắc

$$\mu_G(\alpha) = \begin{cases} 0, & \text{nếu } h_G(\alpha) > 1; \\ (-1)^{|\alpha|}, & \text{ngược lại.} \end{cases} \tag{140}$$

(Hàm Möbius cổ điển $\mu(n)$ cho các số nguyên, được định nghĩa trong bài tập 4.5.2–10, cũng tương tự như vậy.) Khi đó *chuỗi Möbius* cho $G$ được định nghĩa là

$$M_G = \sum_{\alpha} \mu_G(\alpha)\alpha, \tag{141}$$

trong đó tổng được lấy trên tất cả các vết. Tổng này là một đa thức, khi $G$ hữu hạn, bởi vì nó chứa đúng một số hạng khác không cho mỗi tập đỉnh độc lập trong $G$; do đó chúng ta có thể gọi nó là *đa thức Möbius*. Ví dụ, khi $G$ là đường đi $a \mathrel{\text{---}} b \mathrel{\text{---}} c$, ta có $M_G = 1 - a - b - c + ac$, chính là mẫu số trong $(139)$. Sự tổng quát hóa của Cartier và Foata cho $(139)$ có một chứng minh đơn giản đáng ngạc nhiên:

**Định lý F.** *Hàm sinh $T_G$ cho tổng của tất cả các vết, đối với một đồ thị bất kỳ $G$, là $1/M_G$.*

*Chứng minh.* Chúng ta muốn chỉ ra rằng $M_G T_G = 1$, trong đại số (giao hoán từng phần) của các vết. Tích vô hạn này là $\sum_{\alpha, \beta} \mu_G(\alpha)\alpha\beta = \sum_{\gamma} \sum_{\alpha, \beta} \mu_G(\alpha)\gamma[\gamma = \alpha\beta]$.

Do đó chúng ta muốn chỉ ra rằng tổng của $\mu_G(\alpha)$, lấy trên mọi cách phân tích $\gamma = \alpha\beta$ thành tích của hai vết $\alpha$ và $\beta$, bằng không bất cứ khi nào $\gamma$ khác rỗng.

Nhưng điều đó thật dễ dàng. Chúng ta có thể giả sử rằng các chữ cái được sắp thứ tự theo một kiểu tùy ý nào đó. Gọi $a$ là chữ cái nhỏ nhất ở tầng đáy trong cấu hình chất đống của $\gamma$. Chúng ta có thể thu hẹp sự chú ý vào các trường hợp mà $\alpha$ bao gồm các chữ cái (mảnh ghép) độc lập (giao hoán), bởi vì $\mu_G(\alpha) = 0$ trong các trường hợp ngược lại. Bây giờ nếu $\alpha = a\alpha'$ với một vết $\alpha'$ nào đó, hãy đặt $\beta' = a\beta$; ngược lại ta buộc phải có $\beta = a\beta'$ với một vết $\beta'$ nào đó, và ta đặt $\alpha' = a\alpha$. Trong cả hai trường hợp $\alpha\beta = \alpha'\beta'$, $(\alpha')' = \alpha$, $(\beta')' = \beta$, và $\mu_G(\alpha) + \mu_G(\alpha') = 0$. Như vậy chúng ta đã nhóm tất cả các cách phân tích nhân tử có thể có của $\gamma$ thành từng cặp triệt tiêu lẫn nhau trong tổng. $\blacksquare$

Chuỗi Möbius cho bất kỳ đồ thị nào cũng có thể được tính đệ quy thông qua công thức

$$M_G = M_{G \setminus a} - aM_{G \setminus a^*}, \qquad a^* = \{a\} \cup \{b \mid a \mathrel{\text{---}} b\}, \tag{142}$$

trong đó $a$ là một chữ cái (đỉnh) bất kỳ của $G$, bởi vì ta luôn có $a \notin I$ hoặc $a \in I$ bất cứ khi nào $I$ là tập độc lập. Ví dụ, nếu $G$ là đường đi $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$, thì $G \setminus a^* = G\mathbin{|}\{c, d, e, f\}$ là đường đi $c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$; việc áp dụng lặp đi lặp lại $(142)$ mang lại

$$\begin{aligned}
M_G = 1 &- a - b - c - d - e - f + ac + ad + ae + af \\
&+ bd + be + bf + ce + cf + df - ace - acf - adf - bdf
\end{aligned} \tag{143}$$

trong trường hợp này. Vì $M_G$ là một đa thức, chúng ta có thể chỉ rõ sự phụ thuộc của nó vào các biến bằng cách viết $M_G(a, b, c, d, e, f)$. Lưu ý rằng $M_G$ luôn đa tuyến tính (tức là tuyến tính theo từng biến); và $M_{G \setminus a}(b, c, d, e, f) = M_G(0, b, c, d, e, f)$.

<!-- [Vol. 4B | Book Page 271 | PDF Page 291] -->
<a id="page-271"></a>

Trong các ứng dụng, chúng ta thường muốn thay thế mỗi chữ cái trong đa thức bằng một biến duy nhất, chẳng hạn như $z$, và viết $M_G(z)$. Đa thức trong $(143)$ khi đó trở thành $M_G(z) = 1 - 6z + 10z^2 - 4z^3$; và chúng ta có thể kết luận từ Định lý F rằng số lượng vết có độ dài $n$ đối với $G$ là $[z^n]\,1/(1 - 6z + 10z^2 - 4z^3) = \frac{1}{4}(2 + \sqrt{2})^{n+2} + \frac{1}{4}(2 - \sqrt{2})^{n+2} - 2^{n+1}$.

Mặc dù $(142)$ là một hệ thức truy hồi đơn giản cho $M_G$, chúng ta không thể kết luận rằng $M_G$ dễ tính khi $G$ là một đồ thị lớn và phức tạp. Thực vậy, bậc của $M_G$ là kích thước của một tập độc lập cực đại trong $G$; và việc xác định con số đó là NP-khó! Mặt khác, có nhiều lớp đồ thị, chẳng hạn như đồ thị đoạn (interval graphs) và rừng (forests), mà đối với chúng $M_G$ có thể được tính trong thời gian tuyến tính.

Nếu $\alpha$ là một vết bất kỳ, các chữ cái có thể xuất hiện đầu tiên trong một xâu biểu diễn nó được gọi là các *nguồn* (sources) của $\alpha$; đây là những mảnh ghép nằm ở tầng đáy trong cấu hình chất đống của $\alpha$, còn được gọi là các mảnh ghép cực tiểu của nó. Một cách đối ngẫu, các chữ cái có thể xuất hiện cuối cùng là các *đích* (sinks) của $\alpha$, tức các mảnh ghép cực đại của nó. Một vết chỉ có duy nhất một nguồn được gọi là một *hình nón* (cone); trong trường hợp này tất cả các mảnh ghép xét đến cùng đều được nâng đỡ bởi một mảnh ghép duy nhất ở dưới đáy. Một vết chỉ có duy nhất một đích, một cách tương tự, được gọi là một *hình chóp* (pyramid). Viennot đã chứng minh một sự tổng quát hóa đẹp đẽ của Định lý F trong tập bài giảng của mình:

$$M_{G \setminus A} / M_G \text{ là tổng của tất cả các vết mà các nguồn của chúng nằm trong } A. \tag{144}$$

(Xem bài tập 338; Định lý F là trường hợp đặc biệt khi $A$ là tập hợp tất cả các đỉnh.) Nói riêng, các hình nón mà đối với chúng $a$ là nguồn duy nhất được sinh bởi

$$M_{G \setminus a} / M_G - 1 = aM_{G \setminus a^*} / M_G. \tag{145}$$

### \*Vết và Bổ đề Cục bộ.

Bây giờ chúng ta đã sẵn sàng để thấy tại sao lý thuyết vết lại có mối liên hệ mật thiết với Bổ đề Cục bộ. Nếu $G$ là một đồ thị bất kỳ trên các đỉnh $\{1, \dots, m\}$, ta nói rằng $\mathcal{R}(G)$ là tập hợp tất cả các vectơ không âm $(p_1, \dots, p_m)$ sao cho $M_G(p'_1, \dots, p'_m) > 0$ bất cứ khi nào $0 \le p'_j \le p_j$ với $1 \le j \le m$. Định nghĩa này của $\mathcal{R}(G)$ nhất quán với định nghĩa ngầm đã được đưa ra trong Bổ đề L, nhờ vào đặc trưng sau đây do J. B. Shearer tìm ra:

**Định lý S.** *Dưới điều kiện $(133)$ của Bổ đề L, $(p_1, \dots, p_m) \in \mathcal{R}(G)$ kéo theo*

$$\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) \ge M_G(p_1, \dots, p_m) > 0. \tag{146}$$

*Ngược lại, nếu $(p_1, \dots, p_m) \notin \mathcal{R}(G)$, thì có các biến cố $B_1, \dots, B_m$ sao cho*

$$\Pr(B_i \mid \overline{B}_{j_1} \cap \dots \cap \overline{B}_{j_k}) = p_i \text{ bất cứ khi nào } k \ge 0 \text{ và } i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k, \tag{147}$$

*và $\Pr(\overline{B}_1 \cap \dots \cap \overline{B}_m) = 0$.*

*Chứng minh.* Khi $(p_1, \dots, p_m) \in \mathcal{R}(G)$, bài tập 344 chứng minh rằng có một phân phối duy nhất cho các biến cố $B_1, \dots, B_m$ sao cho chúng thỏa mãn $(147)$ và đồng thời

$$\Pr\biggl(\bigcap_{j \in J} \overline{A}_j\biggr) \ge \Pr\biggl(\bigcap_{j \in J} \overline{B}_j\biggr) = M_G\bigl(p_1[1 \in J], \dots, p_m[m \in J]\bigr) \tag{148}$$

với mọi tập con $J \subseteq \{1, \dots, m\}$. Trong phân phối "cực đoan" tồi tệ nhất có thể này, $\Pr(B_i \cap B_j) = 0$ bất cứ khi nào $i \mathrel{\text{---}} j$ trong $G$. Bài tập 345 chứng minh chiều đảo lại. $\blacksquare$

<!-- [Vol. 4B | Book Page 272 | PDF Page 292] -->
<a id="page-272"></a>

Cho một vectơ xác suất $(p_1, \dots, p_m)$, đặt

$$M_G^*(z) = M_G(p_1 z, \dots, p_m z). \tag{149}$$

Định lý F cho chúng ta biết rằng hệ số của $z^n$ trong chuỗi lũy thừa $1/M_G^*(z)$ là tổng của tất cả các vết có độ dài $n$ đối với $G$. Vì hệ số này không âm, chúng ta biết theo định lý Pringsheim (xem bài tập 348) rằng chuỗi lũy thừa hội tụ với mọi $z < 1 + \delta$, trong đó $1 + \delta$ là nghiệm thực nhỏ nhất của phương trình đa thức $M_G^*(z) = 0$; con số $\delta$ này được gọi là *độ dư* (slack) của $(p_1, \dots, p_m)$ đối với $G$.

Thật dễ để thấy rằng $(p_1, \dots, p_m) \in \mathcal{R}(G)$ khi và chỉ khi độ dư là dương. Bởi vì nếu $\delta \le 0$, các xác suất $(p'_1, \dots, p'_m)$ với $p'_j = (1 + \delta)p_j$ làm cho $M_G = 0$. Nhưng nếu $\delta > 0$, chuỗi lũy thừa hội tụ khi $z = 1$. Và (vì nó biểu diễn tổng của tất cả các vết) nó cũng hội tụ tới số dương $1/M_G$ nếu bất kỳ $p_j$ nào bị giảm đi; do đó $(p_1, \dots, p_m)$ nằm trong $\mathcal{R}(G)$ theo định nghĩa. Thực vậy, lập luận này chỉ ra rằng, khi $(p_1, \dots, p_m) \in \mathcal{R}(G)$, chúng ta thực sự có thể *tăng* các xác suất lên thành $((1 + \epsilon)p_1, \dots, (1 + \epsilon)p_m)$, và chúng sẽ vẫn nằm trong $\mathcal{R}(G)$ bất cứ khi nào $\epsilon < \delta$.

Bây giờ hãy quay lại Thuật toán M. Giả sử các biến cố xấu liên tiếp $A_j$ mà bước M3 cố gắng dập tắt là $X_1, X_2, \dots, X_N$, trong đó $N$ là tổng số lần bước M3 được thực hiện (có thể $N = \infty$). Để chứng minh rằng Thuật toán M là hiệu quả, chúng ta sẽ chỉ ra rằng biến ngẫu nhiên $N$ này có giá trị kỳ vọng nhỏ, trong không gian xác suất của các biến ngẫu nhiên lệch chuẩn đều độc lập $U$ xuất hiện ở các bước M1 và M3. Ý tưởng chính là $X_1 X_2 \dots X_N$ về cơ bản là một vết đối với đồ thị nền; do đó chúng ta có thể coi nó như một cấu hình chất đống của các mảnh ghép.

Một vài ví dụ đơn giản và cụ thể sẽ giúp phát triển trực giác của chúng ta; chúng ta sẽ xem xét hai nghiên cứu tình huống. Trong cả hai trường hợp đều có $m = 6$ biến cố $A, B, C, D, E, F$, và có $n = 7$ biến $x_1 \dots x_7$. Mỗi biến là một bit ngẫu nhiên; như vậy $\xi_1 = \dots = \xi_7 = 1/2$ trong thuật toán. Biến cố $A$ phụ thuộc vào $x_1 x_2$, trong khi $B$ phụ thuộc vào $x_2 x_3, \dots,$ và $F$ phụ thuộc vào $x_6 x_7$. Hơn nữa, mỗi biến cố xảy ra với xác suất $1/4$. Trong Trường hợp 1, mỗi biến cố là đúng khi xâu con của nó là '$10$'; như vậy tất cả các biến cố đều sai khi và chỉ khi $x_1 \dots x_7$ đã được sắp xếp—nghĩa là $x_1 \le x_2 \le \dots \le x_7$. Trong Trường hợp 2, mỗi biến cố là đúng khi xâu con của nó là '$11$'; như vậy tất cả các biến cố đều sai khi và chỉ khi $x_1 \dots x_7$ không có hai bit $1$ nào đứng liền nhau.

Điều gì xảy ra khi chúng ta áp dụng Thuật toán M cho hai trường hợp đó? Một kịch bản có thể xảy ra là bước M3 được áp dụng $N = 8$ lần, với $X_1 X_2 \dots X_8 = BCEBAFDC$. Những thay đổi thực tế đối với các bit $x_1 \dots x_7$ khi đó có thể là

![Eq. (150): Case 1 and Case 2 bit changes for X_1...X_8 = BCEBAFDC](../../assets/vol4b/eq150_case1_case2.png)

$$\tag{150}$$

(Hãy đọc $x_1 \dots x_7$ từ trên xuống dưới trong các sơ đồ này, và quét từ trái sang phải. Mỗi mô-đun '$\bullet\!-\!\bullet$' có nghĩa là "thay thế hai bit xấu ở bên trái bằng hai bit ngẫu nhiên

<!-- [Vol. 4B | Book Page 273 | PDF Page 293] -->
<a id="page-273"></a>

ở bên phải." Trong các ví dụ như thế này, bất kỳ nghiệm hợp lệ $x_1 \dots x_7$ nào cũng có thể được đặt ở tận cùng bên phải; tất cả các giá trị ở bên trái của các mô-đun khi đó đều bị ép buộc.)

Lưu ý rằng các sơ đồ này giống như cấu hình chất đống $(136)$, ngoại trừ việc chúng đã được xoay đi một góc $90^\circ$. Chúng ta biết từ $(136)$ rằng cùng một sơ đồ áp dụng cho kịch bản $EFBCDBCA$ cũng như cho $BCEBAFDC$, bởi vì chúng là như nhau khi xét dưới dạng các vết. Ồ $\dots$, chưa hẳn vậy! Thực ra, $EFBCDBCA$ không mang lại kết quả hoàn toàn giống hệt như $BCEBAFDC$ trong Thuật toán M, nếu chúng ta thực thi thuật toán đó đúng như đang được viết hiện tại. Nhưng các kết quả *sẽ* giống hệt nhau nếu chúng ta sử dụng các luồng số ngẫu nhiên độc lập *riêng biệt* $U_k$ cho mỗi biến $x_k$. Do đó chúng ta có thể *đồng nhất* một cách hợp pháp các vết tương đương với nhau, trong không gian xác suất của các biến cố ngẫu nhiên của chúng ta.

Trong thực tế, thuật toán chạy nhanh hơn nhiều khi được áp dụng cho Trường hợp 1 so với khi được áp dụng cho Trường hợp 2. Làm sao có thể như vậy được? Cả hai sơ đồ trong $(150)$ đều xảy ra với cùng một xác suất, cụ thể là $(1/2)^7(1/4)^8$, xét về phương diện các số ngẫu nhiên. Và mọi sơ đồ cho Trường hợp 1 đều có một sơ đồ tương ứng cho Trường hợp 2; vì vậy chúng ta không thể phân biệt hai trường hợp bằng số lượng các sơ đồ khác nhau. Sự khác biệt thực sự đến từ thực tế là, trong Trường hợp 1, chúng ta không bao giờ có hai biến cố để chọn lựa ở bước M2, trừ phi chúng rời nhau và có thể được xử lý theo thứ tự nào cũng được. Ngược lại, trong Trường hợp 2, hầu như ở mọi bước chúng ta đều bị ngập lụt bởi các biến cố cần phải bị dập tắt. Do đó kịch bản ở bên phải của $(150)$ trên thực tế rất khó xảy ra; tại sao thuật toán lại chọn $B$ làm biến cố đầu tiên để sửa, và sau đó là $C$, thay vì $A$? Cho dù phương pháp nào được sử dụng ở bước M2 đi nữa, chúng ta sẽ thấy rằng các sơ đồ cho Trường hợp 2 sẽ xảy ra ít thường xuyên hơn so với mức được quy định bởi các xác suất ngặt, do khả năng bất kỳ biến cố cụ thể nào sẽ được xử lý tiếp theo bị giảm xuống khi có mặt các lựa chọn cạnh tranh. (Xem thêm bài tập 353.)

Do đó, các cận trên trong trường hợp xấu nhất đối với thời gian chạy của Thuật toán M đến từ những tình huống giống như Trường hợp 1. Nói chung, cấu hình chất đống $BCEBAFDC$ trong $(150)$ sẽ xảy ra trong một lần chạy của Thuật toán M với xác suất nhiều nhất là $bcebafdc$, nếu chúng ta viết '$a$' cho cận trên xác suất của biến cố $A$ vốn được ký hiệu là '$p_i$' trong $(133)$ khi $A$ là $A_i$, và nếu '$b$', $\dots$, '$f$' cũng tương tự như vậy cho $B, \dots, F$. Lý do là $bcebafdc$ rõ ràng là xác suất để những biến cố đó được tạo ra bởi các biến ngẫu nhiên độc lập $x_k$ do thuật toán thiết lập, nếu các lớp của cấu hình chất đống tương ứng được định nghĩa bởi sự phụ thuộc giữa các tập biến $\Xi_j$. Và ngay cả khi các biến cố trong cùng một lớp phụ thuộc lẫn nhau (do có chung các biến) nhưng không phụ thuộc lệch (theo nghĩa của bài tập 351), những biến cố như vậy có tương quan dương; vì vậy bất đẳng thức FKG của bài tập MPR–61, vốn nghiệm đúng cho các biến có phân phối Bernoulli của Thuật toán M, chỉ ra rằng $bcebafdc$ là một cận trên. Hơn nữa, xác suất để bước M2 thực sự chọn $B, C, E, B, A, F, D$, và $C$ để xử lý là nhiều nhất bằng $1$.

Do đó, khi $(p_1, \dots, p_m) \in \mathcal{R}(G)$, thời gian chạy của Thuật toán M đạt cực đại khi nó được áp dụng cho các biến cố $B_1, \dots, B_m$ có phân phối cực đoan $(148)$ của bài tập 344. Và chúng ta thực sự có thể viết ra *hàm sinh* cho thời gian chạy đối với những biến cố cực đoan đó: Ta có

$$\sum_{N \ge 0} \Pr(\text{Thuật toán M trên } B_1, \dots, B_m \text{ thực hiện } N \text{ lần lấy mẫu lại})z^N = \frac{M_G^*(1)}{M_G^*(z)}, \tag{151}$$

<!-- [Vol. 4B | Book Page 274 | PDF Page 294] -->
<a id="page-274"></a>

trong đó $M_G^*(z)$ được định nghĩa trong $(149)$, bởi vì hệ số của $z^N$ trong $1/M_G^*(z)$ là tổng xác suất của tất cả các vết có độ dài $N$. Định lý F mô tả ý nghĩa của $1/M_G^*(1)$ như một chuỗi lũy thừa "hình thức" theo các biến $p_i$; chúng ta đã chứng minh nó mà không xét xem liệu tổng vô hạn có hội tụ hay không khi các biến đó nhận các giá trị bằng số. Nhưng khi $(p_1, \dots, p_m) \in \mathcal{R}(G)$, chuỗi này thực sự hội tụ (nó thậm chí còn có một "độ dư" dương).

Lập luận này dẫn đến định lý sau đây của K. Kolipaka và M. Szegedy [*STOC* **43** (2011), 235–243]:

**Định lý K.** *Nếu $(p_1, \dots, p_m) \in \mathcal{R}(G)$, Thuật toán M lấy mẫu lại $\Xi_j$ trung bình nhiều nhất là*

$$E_j = p_j M_{G \setminus A_j^*}(p_1, \dots, p_m) / M_G(p_1, \dots, p_m) \tag{152}$$

*lần. Nói riêng, số vòng lặp kỳ vọng của bước M3 là nhiều nhất $E_1 + \dots + E_m \le m/\delta$, trong đó $\delta$ là độ dư của $(p_1, \dots, p_m)$.*

*Chứng minh.* Phân phối cực đoan $B_1, \dots, B_m$ cực đại hóa số lần $\Xi_j$ được lấy mẫu lại, và hàm sinh cho con số đó trong trường hợp cực đoan là

$$\frac{M_G(p_1, \dots, p_{j-1}, p_j, p_{j+1}, \dots, p_m)}{M_G(p_1, \dots, p_{j-1}, p_j z, p_{j+1}, \dots, p_m)}. \tag{153}$$

Lấy đạo hàm theo $z$, sau đó đặt $z \leftarrow 1$, sẽ cho ra $(152)$, bởi vì đạo hàm của mẫu số là $-p_j M_{G \setminus A_j^*}(p_1, \dots, p_m)$ theo $(141)$.

Cận trên đã nêu cho $E_1 + \dots + E_m$ được chứng minh trong bài tập 355. $\blacksquare$

### \*Truyền thông điệp.

Các nhà vật lý nghiên cứu cơ học thống kê đã phát triển một cách khác biệt đáng kể để áp dụng sự ngẫu nhiên hóa vào các bài toán thỏa mãn được, dựa trên kinh nghiệm của họ với hành vi của các hệ thống lớn gồm các hạt tương tác. Từ góc nhìn của họ, một tập hợp các biến Boole có giá trị $0$ hoặc $1$ được xem xét tốt nhất như một tập hợp thống kê (ensemble) gồm các hạt có "spin" dương hoặc âm; các hạt này tác động lẫn nhau và thay đổi spin của chúng theo các lực hút và lực đẩy cục bộ, tương tự như các định luật từ học. Một bài toán thỏa mãn được có thể được phát biểu như một phân phối xác suất đồng thời trên các spin mà đối với nó các trạng thái có "năng lượng" cực tiểu đạt được chính xác khi các spin thỏa mãn nhiều mệnh đề nhất có thể.

Về bản chất, cách tiếp cận của họ tương đương với việc xem xét một cấu trúc hai phía (bipartite) trong đó mỗi biến được kết nối với một hoặc nhiều mệnh đề, và mỗi mệnh đề được kết nối với một hoặc nhiều biến. Chúng ta có thể coi cả các biến lẫn các mệnh đề như những tác tử (agents) tích cực, liên tục gửi thông điệp (tweet) cho các láng giềng của chúng trong mạng xã hội này. Một biến có thể thông báo cho các mệnh đề của nó rằng "Tôi nghĩ có lẽ tôi nên đúng"; nhưng một vài mệnh đề trong số đó có thể trả lời, "Tôi thực sự ước gì bạn sai." Bằng cách cân bằng cẩn thận các thông điệp này với nhau, những tương tác cục bộ như vậy có thể lan truyền và tích lũy ngày càng nhiều tri thức về các kết nối ở xa, thường hội tụ về một trạng thái mà toàn bộ mạng lưới đều tương đối hài lòng.

Một chiến lược truyền thông điệp cụ thể gọi là *lan truyền khảo sát* (survey propagation) [A. Braunstein, M. Mézard, và R. Zecchina, *Random Structures & Algorithms* **27** (2005),

<!-- [Vol. 4B | Book Page 275 | PDF Page 295] -->
<a id="page-275"></a>

201–226] đã chứng tỏ là cực kỳ xuất sắc đến kinh ngạc trong việc giải các bài toán thỏa mãn được ngẫu nhiên ở vùng "khó" ngay trước ngưỡng không thỏa mãn được.

Gọi $C$ là một mệnh đề và gọi $l$ là một trong các literal của nó. Một "thông điệp khảo sát" (survey message) $\eta_{C \to l}$ là một phân số giữa $0$ và $1$ biểu thị mức độ cấp bách mà $C$ muốn $l$ nhận giá trị đúng. Nếu $\eta_{C \to l} = 1$, tính đúng của $l$ là vô cùng cần thiết, kẻo $C$ bị sai; nhưng nếu $\eta_{C \to l} = 0$, mệnh đề $C$ không mảy may lo lắng chút nào về giá trị của biến $|l|$. Ban đầu chúng ta đặt mỗi $\eta_{C \to l}$ bằng một phân số hoàn toàn ngẫu nhiên.

Chúng ta sẽ xem xét một phần mở rộng của phương pháp lan truyền khảo sát gốc [xem J. Chavas, C. Furtlehner, M. Mézard, và R. Zecchina, *J. Statistical Mechanics* (November 2005), P11016:1–25; A. Braunstein và R. Zecchina, *Physical Review Letters* **96** (27 January 2006), 030201:1–4], trong đó đưa thêm vào các "thông điệp củng cố" (reinforcement messages) $\eta_l$ cho mỗi literal $l$. Những thông điệp mới này, ban đầu đều bằng không, biểu thị một ngoại lực tác động lên $l$. Chúng giúp làm hội tụ hoạt động của mạng lưới bằng cách củng cố các quyết định đã tỏ ra hiệu quả.

Giả sử $v$ là một biến chỉ xuất hiện trong ba mệnh đề: xuất hiện khẳng định trong $A$ và $B$, phủ định trong $C$. Biến này sẽ phản hồi lại các thông điệp đi tới nó là $\eta_{A \to v}$, $\eta_{B \to v}$, $\eta_{C \to \bar{v}}$, $\eta_v$, và $\eta_{\bar{v}}$ bằng cách tính hai "hệ số mềm dẻo" (flexibility coefficients), $\pi_v$ và $\pi_{\bar{v}}$, sử dụng các công thức sau:

$$\pi_v = (1 - \eta_v)(1 - \eta_{A \to v})(1 - \eta_{B \to v}), \qquad \pi_{\bar{v}} = (1 - \eta_{\bar{v}})(1 - \eta_{C \to \bar{v}}).$$

Chẳng hạn, nếu $\eta_v = \eta_{\bar{v}} = 0$ trong khi $\eta_{A \to v} = \eta_{B \to v} = \eta_{C \to \bar{v}} = 2/3$, thì $\pi_v = 1/9$, $\pi_{\bar{v}} = 1/3$. Các hệ số $\pi$ về cơ bản là đối ngẫu với các $\eta$, bởi vì độ cấp bách cao tương ứng với độ mềm dẻo thấp và ngược lại. Công thức tổng quát cho mỗi literal $l$ là

$$\pi_l = (1 - \eta_l)\prod_{l \in C}(1 - \eta_{C \to l}). \tag{154}$$

Lan truyền khảo sát sử dụng các hệ số này để ước lượng xu hướng của biến $v$ nhận giá trị hoặc $1$ (đúng), $0$ (sai), hoặc $*$ (tùy ý / wild), bằng cách tính ba số

$$p = \frac{(1 - \pi_v)\pi_{\bar{v}}}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}, \quad q = \frac{(1 - \pi_{\bar{v}})\pi_v}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}, \quad r = \frac{\pi_v\pi_{\bar{v}}}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}; \tag{155}$$

khi đó $p + q + r = 1$, và $(p, q, r)$ được gọi là "trường" (field) của $v$, biểu thị tương ứng (độ đúng, độ sai, độ tùy ý). Trường này hóa ra bằng $(8/11, 2/11, 1/11)$ trong ví dụ ở trên của chúng ta, cho thấy rằng $v$ có lẽ nên được gán giá trị $1$. Nhưng nếu $\eta_{A \to v}$ và $\eta_{B \to v}$ chỉ là $1/3$ thay vì $2/3$, thì trường sẽ là $(5/17, 8/17, 4/17)$, và có lẽ chúng ta sẽ muốn $v = 0$ để thỏa mãn mệnh đề $C$. Hình 94 hiển thị các đường đẳng trị của $p - q$ như một hàm của $\pi_v$ và $\pi_{\bar{v}}$; các trường hợp dứt khoát nhất ($|p - q| \approx 1$) xảy ra ở góc dưới bên phải và góc trên bên trái.

![Fig. 94. Lines of constant bias in a variable's "field."](../../assets/vol4b/fig94_survey_prop_field.png)

**Hình 94.** Các đường có độ thiên lệch không đổi trong "trường" của một biến.

<!-- [Vol. 4B | Book Page 276 | PDF Page 296] -->
<a id="page-276"></a>

Nếu $\pi_v = \pi_{\bar{v}} = 0$, sẽ không có chút mềm dẻo nào cả: Biến $v$ đang bị yêu cầu phải vừa đúng lại vừa sai. Trường không xác định trong những trường hợp như vậy, và phương pháp lan truyền khảo sát hy vọng rằng điều này không xảy ra.

Sau khi mỗi literal $l$ đã tính xong độ mềm dẻo của nó, các mệnh đề có liên quan đến $l$ hoặc $\bar{l}$ có thể sử dụng $\pi_l$ và $\pi_{\bar{l}}$ để tinh chỉnh các thông điệp khảo sát của chúng. Giả sử, chẳng hạn, rằng $C$ là mệnh đề $u \lor \bar{v} \lor w$. Nó sẽ thay thế các thông điệp trước đó $\eta_{C \to u}$, $\eta_{C \to \bar{v}}$, $\eta_{C \to w}$ bằng

$$\eta'_{C \to u} = \gamma_{\bar{v} \to C}\gamma_{w \to C}, \qquad \eta'_{C \to \bar{v}} = \gamma_{u \to C}\gamma_{w \to C}, \qquad \eta'_{C \to w} = \gamma_{u \to C}\gamma_{\bar{v} \to C},$$

trong đó mỗi $\gamma_{l \to C}$ là một "thông điệp thiên lệch" (bias message) nhận được từ literal $l$,

$$\gamma_{l \to C} = \frac{(1 - \pi_{\bar{l}})\pi_l / (1 - \eta_{C \to l})}{\pi_{\bar{l}} + (1 - \pi_{\bar{l}})\pi_l / (1 - \eta_{C \to l})}, \tag{156}$$

phản ánh thiên hướng bị sai của $l$ trong các mệnh đề khác ngoài $C$. Tổng quát, ta có

$$\eta'_{C \to l} = \biggl(\prod_{l' \in C} \gamma_{l' \to C}\biggr)\Big/\gamma_{l \to C}. \tag{157}$$

(Các quy ước thích hợp phải được sử dụng để tránh phép chia cho không trong các công thức $(156)$ và $(157)$; xem bài tập 359.)

Các thông điệp củng cố mới $\eta'_l$ cũng có thể được tính định kỳ, bằng cách sử dụng công thức

$$\eta'_l = \frac{\kappa(\pi_{\bar{l}} \mathbin{\dot{-}} \pi_l)}{\pi_l + \pi_{\bar{l}} - \pi_l\pi_{\bar{l}}} \tag{158}$$

cho mỗi literal $l$; ở đây $x \mathbin{\dot{-}} y$ ký hiệu $\max(x - y, 0)$, và $\kappa$ là một tham số củng cố được chỉ định bởi thuật toán. Lưu ý rằng $\eta'_l > 0$ chỉ khi $\eta'_{\bar{l}} = 0$.

Ví dụ, dưới đây là các thông điệp có thể được truyền đi khi chúng ta muốn thỏa mãn bảy mệnh đề của $(7)$:

$$\begin{array}{c@{\;}c@{\;}ccccccc}
l_1 & l_2 & l_3 & \eta_{C \to l_1} & \eta_{C \to l_2} & \eta_{C \to l_3} & \gamma_{l_1 \to C} & \gamma_{l_2 \to C} & \gamma_{l_3 \to C} \\
1 & 2 & \bar{3} & 0 & 0 & 0 & 3/5 & 0 & 0 \\
\bar{1} & \bar{2} & 3 & 1/5 & 0 & 0 & 0 & 3/5 & 1/3 \\
2 & 3 & \bar{4} & 1/5 & 0 & 0 & 0 & 1/3 & 3/5 \\
\bar{2} & \bar{3} & 4 & 0 & 0 & 0 & 3/5 & 0 & 0 \\
1 & 3 & 4 & 0 & 0 & 1/5 & 3/5 & 1/3 & 0 \\
\bar{1} & \bar{3} & \bar{4} & 0 & 0 & 0 & 0 & 0 & 3/5 \\
\bar{1} & 2 & 4 & 0 & 0 & 0 & 0 & 0 & 0
\end{array}
\qquad
\begin{array}{ccc}
l & \pi_l & \eta_l \\
1 & 1 & 0 \\
\bar{1} & 2/5 & 1/2 \\
2 & 2/5 & 1/2 \\
\bar{2} & 1 & 0 \\
3 & 1 & 0 \\
\bar{3} & 2/3 & 1/3 \\
4 & 2/5 & 1/2 \\
\bar{4} & 1 & 0
\end{array} \tag{159}$$

(Hãy nhớ lại rằng các nghiệm duy nhất cho những mệnh đề này là $\bar{1}\,2\,3\,4$ và $\bar{1}\,2\,\bar{3}\,4$.) Trong trường hợp này, độc giả có thể kiểm tra lại rằng các thông điệp của $(159)$ tạo thành một "điểm bất động" (fixed point): Các thông điệp $\eta$ xác định các $\pi$; ngược lại, ta cũng có $\eta'_{C \to l} = \eta_{C \to l}$ đối với mọi mệnh đề $C$ và mọi literal $l$, nếu các thông điệp củng cố $\eta_l$ giữ nguyên không đổi.

Bài tập 361 chứng minh rằng mọi nghiệm của một tập mệnh đề thỏa mãn được đều mang lại một điểm bất động của hệ phương trình $(154)$, $(156)$, $(157)$, với tính chất là $\eta_l = [l \text{ là đúng trong nghiệm}]$.

<!-- [Vol. 4B | Book Page 277 | PDF Page 297] -->
<a id="page-277"></a>

Tuy nhiên, các thử nghiệm với chiến lược truyền thông điệp này đã chỉ ra rằng những kết quả tốt nhất thu được bằng cách chỉ sử dụng nó cho việc sàng lọc sơ bộ, với mục tiêu phát hiện ra các biến mà việc thiết lập chúng là mang tính sống còn nhất; chúng ta không cần phải tiếp tục truyền thông điệp cho đến khi mọi mệnh đề đều được thỏa mãn hoàn toàn. Một khi chúng ta đã gán các giá trị phù hợp cho những biến nhạy cảm nhất, chúng ta thường chỉ còn lại một bài toán dư có thể dễ dàng giải được bằng các thuật toán khác chẳng hạn như WalkSAT.

Các thông điệp khảo sát, củng cố và thiên lệch có thể được trao đổi bằng nhiều giao thức đa dạng khác nhau. Thủ tục dưới đây kết hợp hai ý tưởng từ một bản cài đặt do C. Baldassi chuẩn bị vào năm 2012: (1) Cường độ củng cố $\kappa$ bắt đầu từ không, nhưng tiến dần tới $1$ theo hàm mũ. (2) Các biến được đánh giá là $1$, $0$, hoặc $*$ sau mỗi lần củng cố, tùy theo $\max(p, q, r)$ trong trường hiện tại của chúng là $p$, $q$, hay $r$. Nếu khi đó mọi mệnh đề đều có ít nhất một literal là đúng hoặc $*$, việc truyền thông điệp sẽ dừng lại ngay cả khi một số khảo sát vẫn còn đang dao động.

**Thuật toán S** (*Lan truyền khảo sát — Survey propagation*). Cho $m$ mệnh đề khác rỗng trên $n$ biến, thuật toán này cố gắng gán giá trị cho hầu hết các biến theo cách sao cho các mệnh đề vẫn chưa được thỏa mãn sẽ tương đối dễ thỏa mãn. Nó duy trì các mảng số dấu phẩy động $\pi_l$ và $\eta_l$ cho mỗi literal $l$, cũng như $\eta_{C \to l}$ cho mỗi mệnh đề $C$ và mỗi $l \in C$. Nó có một loạt các tham số: $\rho$ (hệ số suy giảm cho việc củng cố), $N_0$ và $N$ (các giới hạn số vòng lặp tối thiểu và tối đa), $\epsilon$ (dung sai hội tụ), và $\psi$ (mức độ tin cậy).

- **S1.** [Khởi tạo.] Đặt $\eta_l \leftarrow \pi_l \leftarrow 0$ cho tất cả các literal $l$, và $\eta_{C \to l} \leftarrow U$ cho tất cả các mệnh đề $C$ và $l \in C$, trong đó $U$ là ngẫu nhiên đều trong $[0\,.\,.\,1)$. Đồng thời đặt $i \leftarrow 0$, $\phi \leftarrow 1$.
- **S2.** [Xong chưa?] Kết thúc không thành công nếu $i \ge N$. Nếu $i$ chẵn hoặc $i < N_0$, chuyển sang S5.
- **S3.** [Củng cố.] Đặt $\phi \leftarrow \rho\phi$ và $\kappa \leftarrow 1 - \phi$. Thay thế $\eta_l$ bằng $\eta'_l$ cho tất cả các literal $l$, sử dụng $(158)$; nhưng kết thúc không thành công nếu $\pi_l = \pi_{\bar{l}} = 0$.
- **S4.** [Kiểm tra tính giả thỏa mãn được.] Chuyển sang S5 nếu có ít nhất một mệnh đề mà các literal $l$ của nó đều tỏ ra là sai, theo nghĩa là $\pi_{\bar{l}} < \pi_l$ và $\pi_{\bar{l}} < \frac{1}{2}$ (xem bài tập 358). Ngược lại, vui vẻ chuyển sang S8.
- **S5.** [Tính các $\pi$.] Tính mỗi $\pi_l$, sử dụng $(154)$; xem thêm bài tập 359.
- **S6.** [Cập nhật các khảo sát.] Đặt $\delta \leftarrow 0$. Với mọi mệnh đề $C$ và các literal $l \in C$, tính $\eta'_{C \to l}$ bằng $(157)$, và đặt $\delta \leftarrow \max(\delta, |\eta'_{C \to l} - \eta_{C \to l}|)$, $\eta_{C \to l} \leftarrow \eta'_{C \to l}$.
- **S7.** [Lặp theo $i$.] Nếu $\delta \ge \epsilon$, đặt $i \leftarrow i + 1$ và quay lại S2.
- **S8.** [Rút gọn bài toán.] Gán một giá trị cho mỗi biến có trường thỏa mãn $|p - q| \ge \psi$. (Bài tập 362 có thêm chi tiết.) $\blacksquare$

Kinh nghiệm tính toán—còn được gọi là thử và sai—gợi ý các giá trị tham số phù hợp. Các giá trị mặc định $\rho = .995$, $N_0 = 5$, $N = 1000$, $\epsilon = .01$, và $\psi = .50$ dường như cung cấp một điểm khởi đầu khá tốt cho các bài toán có kích thước vừa phải. Chẳng hạn, chúng đã hoạt động tốt khi tác giả lần đầu thử một bài toán 3SAT ngẫu nhiên với $42{,}000$ mệnh đề và $10{,}000$ biến: Các mệnh đề này đạt trạng thái giả thỏa mãn được khi $i = 143$ (mặc dù $\delta \approx .43$ vẫn còn khá lớn); sau đó bước S8 cố định giá trị của $8{,}282$ biến có trường thiên lệch cao, và lan truyền đơn vị đã gán giá trị cho thêm $57$ biến nữa. Quá trình này chỉ cần khoảng $218$ megamem tính toán. Bài toán rút gọn có $1526$ mệnh đề 2-literal và $196$ mệnh đề 3-literal trên

<!-- [Vol. 4B | Book Page 278 | PDF Page 298] -->
<a id="page-278"></a>

$1464$ biến (bởi vì nhiều biến khác không còn cần thiết nữa); $626$ bước của WalkSAT đã giải quyết gọn nó sau khi tốn thêm $42$ kilomem. Ngược lại, khi WalkSAT được giao bài toán ban đầu (sử dụng $p = .57$), nó đã cần hơn $31$ triệu bước để tìm ra một nghiệm sau $3.4$ gigamem tính toán.

Tương tự, trải nghiệm đầu tiên của tác giả khi áp dụng lan truyền khảo sát vào một bài toán 3SAT ngẫu nhiên trên $n = 10^6$ biến với $m = 4.2n$ mệnh đề là một thành công vang dội: Hơn $800{,}000$ biến đã được loại bỏ chỉ sau $32.8$ gigamem tính toán, và WalkSAT đã giải xong các mệnh đề còn dư sau $8.5$ megamem nữa. Ngược lại, WalkSAT thuần túy cần tới $237$ gigamem để thực hiện $2.1$ tỷ bước.

Một bài toán một triệu biến với $4{,}250{,}000$ mệnh đề tỏ ra thách thức hơn. $50{,}000$ mệnh đề bổ sung này đã đẩy bài toán vượt xa khả năng của WalkSAT; và Thuật toán S cũng thất bại với các tham số mặc định của nó. Tuy nhiên, các thiết lập $\rho = .9999$ và $N_0 = 9$ đã làm chậm quá trình củng cố xuống mức thỏa đáng, và tạo ra một số hành vi giàu tính gợi mở. Hãy xét ma trận

$$\begin{pmatrix}
3988 & 3651 & 3071 & 2339 & 1741 & 1338 & 946 & 702 & 508 & 329 \\
5649 & 5408 & 4304 & 3349 & 2541 & 2052 & 1448 & 1050 & 666 & 510 \\
8497 & 7965 & 6386 & 4918 & 3897 & 3012 & 2248 & 1508 & 1075 & 718 \\
11807 & 11005 & 8812 & 7019 & 5328 & 4135 & 3117 & 2171 & 1475 & 1063 \\
15814 & 14789 & 11726 & 9134 & 7188 & 5425 & 4121 & 3024 & 2039 & 1372 \\
20437 & 19342 & 15604 & 12183 & 9397 & 7263 & 5165 & 3791 & 2603 & 1781 \\
26455 & 24545 & 19917 & 15807 & 12043 & 9161 & 6820 & 5019 & 3381 & 2263 \\
33203 & 31153 & 25052 & 19644 & 15587 & 11802 & 8865 & 6309 & 4417 & 2919 \\
39962 & 38097 & 31060 & 24826 & 18943 & 14707 & 10993 & 7924 & 5225 & 3637 \\
40731 & 40426 & 32716 & 26561 & 20557 & 15739 & 11634 & 8327 & 5591 & 4035
\end{pmatrix},$$

cho thấy phân phối của $\pi_{\bar{v}}$ so với $\pi_v$ (xem Hình 94); ví dụ, '$3988$' ở góc trên bên trái có nghĩa là $3988$ trong số một triệu biến có $\pi_{\bar{v}}$ nằm giữa $0.0$ và $0.1$ và $\pi_v$ nằm giữa $0.9$ và $1.0$. Phân phối này, xuất hiện sau khi $\delta$ đã được giảm xuống $\approx 0.0098$ qua $110$ vòng lặp, là rất tệ—rất ít biến được thiên lệch theo một cách có ý nghĩa. Do đó một lần chạy khác đã được thực hiện với $\epsilon$ giảm xuống còn $.001$; nhưng lần chạy đó đã không hội tụ được sau $1000$ vòng lặp. Cuối cùng, với $\epsilon = .001$ và $N = 2000$, sự giả thỏa mãn đã xảy ra tại $i = 1373$, với phân phối đẹp đẽ sau:

$$\begin{pmatrix}
406678 & 1946 & 1045 & 979 & 842 & 714 & 687 & 803 & 1298 & 167649 \\
338 & 2 & 2 & 3 & 0 & 3 & 1 & 4 & 2 & 1289 \\
156 & 1 & 0 & 0 & 0 & 1 & 0 & 2 & 1 & 875 \\
118 & 4 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 743 \\
99 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 663 \\
62 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 3 & 810 \\
41 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1015 \\
55 & 0 & 0 & 0 & 1 & 0 & 1 & 1 & 0 & 1139 \\
63 & 0 & 0 & 1 & 0 & 0 & 0 & 1 & 2 & 1949 \\
116 & 61 & 72 & 41 & 61 & 103 & 120 & 162 & 327 & 406839
\end{pmatrix}$$

(mặc dù lúc này $\delta$ lại $\approx 1$!). Độ thiên lệch giờ đây đã rõ rệt, nhưng chưa hoàn toàn đáng tin cậy; tham số $\psi$ đã phải được nâng lên, để tránh mâu thuẫn khi lan truyền các literal đơn vị trong bài toán rút gọn. Cuối cùng, với $\psi = .99$, hơn $800{,}000$ biến đã có thể được thiết lập thành công. Một nghiệm đã thu được sau $210$ gigamem (bao gồm $21$ megamem để WalkSAT hoàn tất công việc).

Những kết quả thậm chí còn tốt hơn nữa xảy ra khi bước S8 được phép quay lui, đặt lại các biến ít thiên lệch hơn khi có vấn đề phát sinh. Xem R. Marino, G. Parisi, và F. Ricci-Tersenghi, *Nature Communications* **7**, 12996 (2016), 1–8.

<!-- [Vol. 4B | Book Page 279 | PDF Page 299] -->
<a id="page-279"></a>

Sự thành công với lan truyền khảo sát không được đảm bảo. Nhưng này, khi nó hoạt động được, đôi khi đó lại là cách duy nhất được biết để giải một bài toán đặc biệt hóc búa.

Thuật toán S có thể được xem như một sự mở rộng của các thông điệp "lan truyền niềm tin" (belief propagation) được sử dụng trong nghiên cứu mạng Bayes [xem J. Pearl, *Probabilistic Reasoning in Intelligent Systems* (1988), Chương 4]; về cơ bản nó vượt ra ngoài logic Boole trên $\{0, 1\}$ để tiến tới một logic ba giá trị trên $\{0, 1, *\}$. Các heuristic truyền thông điệp tương tự thực ra đã được xem xét từ sớm hơn nhiều bởi H. A. Bethe và R. E. Peierls [*Proc. Royal Society of London* **A150** (1935), 552–575], và một cách độc lập bởi R. G. Gallager [*IRE Transactions* **IT-8** (1962), 21–28]. Để biết thêm thông tin, xem M. Mézard và A. Montanari, *Information, Physics, and Computation* (2009), các Chương 14–22.

### \*Tiền xử lý các mệnh đề.

Một thuật toán giải SAT thường sẽ chạy nhanh hơn đáng kể nếu đầu vào của nó đã được biến đổi thành một tập mệnh đề tương đương nhưng đơn giản hơn. Những phép biến đổi và rút gọn như vậy thường đòi hỏi các cấu trúc dữ liệu không thích hợp cho công việc chính của một bộ giải, vì vậy tốt nhất nên xem xét chúng một cách tách biệt.

Tất nhiên chúng ta có thể kết hợp một bộ tiền xử lý (preprocessor) và một bộ giải thành một chương trình duy nhất; và các kỹ thuật "tiền xử lý" có thể được áp dụng lại sau khi các mệnh đề mới đã được học, nếu chúng ta đạt đến một giai đoạn mà ta muốn dọn dẹp và bắt đầu lại từ đầu. Trong trường hợp sau, các phép rút gọn được gọi là *xử lý nội suy / xử lý giữa chừng* (inprocessing). Nhưng những ý tưởng cơ bản được giải thích dễ dàng nhất bằng cách giả sử rằng chúng ta chỉ muốn tiền xử lý một họ mệnh đề cho trước $F$. Mục tiêu của chúng ta là tạo ra các mệnh đề đẹp hơn $F'$, vốn thỏa mãn được khi và chỉ khi $F$ thỏa mãn được.

Chúng ta sẽ xem việc tiền xử lý như một dãy các phép biến đổi sơ cấp

$$F = F_0 \to F_1 \to \dots \to F_r = F', \tag{160}$$

trong đó mỗi bước $F_j \to F_{j+1}$ "chảy xuôi dòng" theo nghĩa là nó hoặc (i) khử một biến mà không làm tăng số lượng mệnh đề, hoặc (ii) giữ lại tất cả các biến nhưng làm giảm số lượng literal trong các mệnh đề. Nhiều phép biến đổi xuôi dòng khác nhau đã được biết đến; và chúng ta có thể cố gắng áp dụng từng mánh khóe trong kho tàng của mình, theo một thứ tự nào đó, cho đến khi không còn mánh khóe nào dẫn đến bất kỳ tiến bộ thêm nữa.

Đôi khi chúng ta sẽ thực sự *giải được* bài toán đã cho, bằng cách đạt tới một $F'$ hoặc là thỏa mãn được một cách tầm thường ($\emptyset$) hoặc là không thỏa mãn được một cách tầm thường (chứa $\epsilon$). Nhưng có lẽ chúng ta sẽ không may mắn đến thế trừ phi $F$ vốn dĩ đã khá dễ ngay từ đầu, bởi vì chúng ta sẽ chỉ xem xét các phép biến đổi xuôi dòng khá đơn giản.

Tuy nhiên, trước khi thảo luận các phép biến đổi cụ thể, hãy nghĩ về giai đoạn tàn cuộc: Giả sử $F$ có $n$ biến nhưng $F'$ có $n' < n$. Sau khi chúng ta đã nạp các mệnh đề $F'$ vào một bộ giải SAT và nhận lại một nghiệm, $x'_1 \dots x'_{n'}$, làm thế nào chúng ta có thể chuyển đổi nó thành một nghiệm đầy đủ $x_1 \dots x_n$ của bài toán gốc $F$? Cách làm là như sau: Đối với mỗi phép biến đổi $F_j \to F_{j+1}$ khử một biến $x_k$, chúng ta sẽ chỉ định một *quy tắc erp* (được gọi như vậy vì nó đảo ngược hiệu ứng của *pre*processing — tiền xử lý). Một quy tắc erp cho việc khử biến chỉ đơn giản là một phép gán '$l \leftarrow E$', trong đó $l$ là $x_k$ hoặc $\bar{x}_k$, và $E$ là một biểu thức Boole chỉ liên quan đến các biến chưa bị khử. Chúng ta hoàn tác hiệu ứng của việc khử biến bằng cách gán cho $x_k$ giá trị làm cho $l$ đúng khi và chỉ khi $E$ đúng.

<!-- [Vol. 4B | Book Page 280 | PDF Page 300] -->
<a id="page-280"></a>

Ví dụ, giả sử hai phép biến đổi loại bỏ $x$ và $y$ với các quy tắc erp

$$\bar{x} \leftarrow \bar{y} \lor z, \qquad y \leftarrow 1.$$

Để đảo ngược các phép khử này, từ phải sang trái, chúng ta sẽ đặt $y$ là đúng, sau đó $x \leftarrow \bar{z}$.

Khi bộ tiền xử lý phát hiện ra cách khử các biến, nó có thể ghi ngay lập tức các quy tắc erp tương ứng vào một tệp, để những quy tắc đó không tiêu tốn không gian bộ nhớ. Sau đó, khi biết một nghiệm rút gọn $x'_1 \dots x'_{n'}$, một bộ hậu xử lý (postprocessor) có thể đọc tệp đó *theo thứ tự ngược lại* và cung cấp nghiệm chưa rút gọn $x_1 \dots x_n$.

**Phép biến đổi 1. Điều kiện hóa đơn vị (Unit conditioning).** Nếu có mặt một mệnh đề đơn vị '$(l)$', chúng ta có thể thay thế $F$ bằng $F|l$ và sử dụng quy tắc erp $l \leftarrow 1$. Phép rút gọn sơ cấp này sẽ được thực hiện một cách tự nhiên bởi hầu hết các bộ giải; nhưng nó có lẽ còn quan trọng hơn nữa trong một bộ tiền xử lý, vì nó thường kích hoạt các phép biến đổi tiếp theo mà bộ giải sẽ không dễ dàng nhìn thấy. Ngược lại, các phép biến đổi khác trong bộ tiền xử lý có thể kích hoạt các phép điều kiện hóa đơn vị tiếp tục lan tỏa xuống dưới.

Một hệ quả của việc điều kiện hóa đơn vị là tất cả các mệnh đề của $F'$ sẽ có độ dài từ hai trở lên, trừ phi $F'$ là không thỏa mãn được một cách tầm thường.

**Phép biến đổi 2. Bao hàm (Subsumption).** Nếu mọi literal trong mệnh đề $C$ cũng xuất hiện trong một mệnh đề khác $C'$, chúng ta có thể loại bỏ $C'$. Nói riêng, các mệnh đề trùng lặp sẽ bị loại bỏ. Không cần quy tắc erp nào cả, bởi vì không có biến nào biến mất.

**Phép biến đổi 3. Tự bao hàm (Self-subsumption).** Nếu mọi literal trong $C$ ngoại trừ $\bar{x}$ cũng xuất hiện trong một mệnh đề khác $C'$, trong đó $C'$ chứa $x$, chúng ta có thể xóa $x$ khỏi $C'$ bởi vì $C' \setminus x = C \diamond C'$. Nói cách khác, việc $C$ *suýt* bao hàm $C'$ cho phép chúng ta ít nhất là *làm mạnh thêm* (strengthen) $C'$, mà không thực sự loại bỏ nó. Một lần nữa, không có quy tắc erp nào cả. [Tự bao hàm được J. A. Robinson gọi là "nguyên lý thay thế" (the replacement principle) trong *JACM* **12** (1965), 39.]

Bài tập 374 thảo luận các cấu trúc dữ liệu và thuật toán mà nhờ đó các phép bao hàm và tự bao hàm có thể được phát hiện với hiệu quả hợp lý.

**Phép biến đổi 4. Hợp giải xuôi dòng (Downhill resolution).** Giả sử $x$ chỉ xuất hiện trong các mệnh đề $C_1, \dots, C_p$ và $\bar{x}$ chỉ xuất hiện trong $C'_1, \dots, C'_q$. Chúng ta đã nhận xét (xem $(112)$) rằng biến $x$ có thể được khử nếu ta thay thế $p + q$ mệnh đề đó bằng $pq$ mệnh đề $\{C_i \diamond C'_j \mid 1 \le i \le p, 1 \le j \le q\}$. Quy tắc erp tương ứng (xem bài tập 367) là

$$\text{hoặc}\enspace \bar{x} \leftarrow \bigwedge_{i=1}^p (C_i \setminus x) \qquad\text{hoặc}\enspace x \leftarrow \bigwedge_{j=1}^q (C'_j \setminus \bar{x}). \tag{161}$$

Mọi biến đều có thể được khử theo cách này, nhưng chúng ta có thể bị ngập lụt bởi quá nhiều mệnh đề. Chúng ta có thể ngăn chặn điều này bằng cách tự giới hạn trong các trường hợp "xuôi dòng", trong đó số mệnh đề mới không nhiều hơn số mệnh đề cũ. Điều kiện $pq \le p + q$ tương đương với $(p - 1)(q - 1) \le 1$, như đã lưu ý ở trên ngay sau $(112)$; biến luôn được loại bỏ trong những trường hợp như vậy. Nhưng số lượng mệnh đề mới có thể nhỏ ngay cả khi $pq$ lớn, do các hằng đúng hoặc do sự bao hàm. Hơn nữa, N. Eén và A. Biere đã viết một bài báo nền tảng về tiền xử lý [*LNCS* **3569** (2005), 61–75], trong đó giới thiệu các trường hợp đặc biệt quan trọng cho phép lược bỏ nhiều mệnh đề tiềm năng trong số $pq$ mệnh đề; xem bài tập 369. Do đó một bộ tiền xử lý
