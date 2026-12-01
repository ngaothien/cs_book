<!-- [Vol. 3 | Book Page 409 | PDF Page 420] -->

# 6.2. TÌM KIẾM BẰNG SO SÁNH KHÓA (SEARCHING BY COMPARISON OF KEYS)

TRONG MỤC NÀY chúng ta sẽ thảo luận các phương pháp tìm kiếm dựa trên một thứ tự tuyến tính của các khóa, chẳng hạn như thứ tự bảng chữ cái hoặc thứ tự số. Sau khi so sánh đối số cho trước $K$ với một khóa $K_i$ trong bảng, quá trình tìm kiếm sẽ tiếp tục theo ba hướng khác nhau, tùy thuộc vào việc $K < K_i$, $K = K_i$, hay $K > K_i$. Các phương pháp tìm kiếm tuần tự của Mục 6.1 về cơ bản bị giới hạn ở một quyết định hai nhánh ($K = K_i$ so với $K \ne K_i$), nhưng nếu tự giải phóng mình khỏi sự ràng buộc của truy cập tuần tự, chúng ta có thể tận dụng hiệu quả một quan hệ thứ tự.

## 6.2.1. Tìm kiếm trên một bảng có thứ tự (Searching an Ordered Table)

Bạn sẽ làm gì nếu ai đó đưa cho bạn một cuốn danh bạ điện thoại dày cộp và bảo bạn tìm tên của người có số điện thoại là 795-6841? Không có cách nào tốt hơn để giải quyết bài toán này ngoài việc sử dụng các phương pháp tuần tự của Mục 6.1. (À, bạn có thể thử quay số đó và nói chuyện với người nhấc máy; hoặc bạn có thể biết cách kiếm một cuốn danh bạ đặc biệt được sắp xếp theo số điện thoại thay vì theo tên.) Vấn đề ở đây là việc tìm một mục từ theo tên thuê bao dễ hơn rất nhiều so với tìm theo số điện thoại, mặc dù cuốn danh bạ điện thoại chứa đầy đủ thông tin cần thiết trong cả hai trường hợp. Khi phải tìm kiếm trên một tệp lớn, việc quét tuần tự hầu như không thể tính đến, nhưng một quan hệ thứ tự sẽ làm đơn giản hóa công việc đi vô cùng nhiều.

Với rất nhiều phương pháp sắp xếp trong tay (Chương 5), chúng ta sẽ chẳng mấy khó khăn khi sắp xếp lại một tệp theo thứ tự để có thể tìm kiếm trên đó một cách thuận tiện. Tất nhiên, nếu chỉ cần tìm kiếm trên bảng đúng một lần, thì tìm kiếm tuần tự sẽ nhanh hơn là thực hiện sắp xếp toàn bộ tệp; nhưng nếu cần thực hiện tìm kiếm lặp đi lặp lại trên cùng một tệp, chúng ta sẽ có lợi hơn nhiều khi giữ nó có thứ tự. Do đó trong mục này chúng ta sẽ tập trung vào các phương pháp thích hợp để tìm kiếm trên một bảng có các khóa thỏa mãn
$$K_1 < K_2 < \cdots < K_N,$$
giả sử rằng ta có thể dễ dàng truy cập khóa ở bất kỳ vị trí cho trước nào. Sau khi so sánh $K$ với $K_i$ trong một bảng như vậy, ta có hoặc
$$\begin{aligned}
&\bullet K < K_i \qquad [R_i, R_{i+1}, \ldots, R_N \text{ bị loại khỏi vòng xem xét}]; \\
\text{hoặc}\quad &\bullet K = K_i \qquad [\text{việc tìm kiếm hoàn tất}]; \\
\text{hoặc}\quad &\bullet K > K_i \qquad [R_1, R_2, \ldots, R_i \text{ bị loại khỏi vòng xem xét}].
\end{aligned}$$
Trong mỗi trường hợp trong ba trường hợp này, một bước tiến đáng kể đã được thực hiện, trừ phi $i$ nằm gần một trong hai đầu của bảng; đây là lý do tại sao việc sắp thứ tự lại dẫn đến một thuật toán hiệu quả.

**Tìm kiếm nhị phân (Binary search).** Có lẽ phương pháp đầu tiên như vậy tự nhiên nảy ra là bắt đầu bằng cách so sánh $K$ với khóa ở chính giữa bảng; kết quả của phép thăm dò (*probe*) này cho biết nửa nào của bảng cần được tìm kiếm tiếp theo, và cùng thủ tục đó có thể được áp dụng lại, so sánh $K$ với khóa ở giữa của nửa được chọn, v.v. Sau nhiều nhất là khoảng $\lg N$ phép so sánh, chúng ta sẽ tìm thấy khóa hoặc sẽ xác lập được

<!-- [Vol. 3 | Book Page 410 | PDF Page 421] -->

![Hình 3. Tìm kiếm nhị phân.](../../assets/vol3/fig_06_03_binary_search.png)

**Hình 3.** Tìm kiếm nhị phân.

rằng nó không có mặt. Thủ tục này đôi khi được biết đến với tên gọi "tìm kiếm lôgarit" (*logarithmic search*) hoặc "chia đôi" (*bisection*), nhưng phổ biến nhất nó được gọi là *tìm kiếm nhị phân* (*binary search*).

Mặc dù ý tưởng cơ bản của tìm kiếm nhị phân tương đối đơn giản, các chi tiết lại có thể lắt léo một cách đáng ngạc nhiên, và nhiều lập trình viên giỏi đã làm sai trong vài lần đầu họ thử viết nó. Một trong những dạng đúng đắn phổ biến nhất của thuật toán sử dụng hai con trỏ, $l$ và $u$, biểu thị giới hạn dưới và giới hạn trên hiện hành cho việc tìm kiếm, như sau:

**Thuật toán B** (*Tìm kiếm nhị phân*). Cho một bảng gồm các bản ghi $R_1 R_2 \ldots R_N$ có các khóa theo thứ tự tăng dần $K_1 < K_2 < \cdots < K_N$, thuật toán này tìm kiếm một đối số cho trước $K$.

- **B1.** [Khởi tạo.] Đặt $l \leftarrow 1$, $u \leftarrow N$.
- **B2.** [Lấy điểm giữa.] (Tại thời điểm này chúng ta biết rằng nếu $K$ có trong bảng, nó thỏa mãn $K_l \le K \le K_u$. Một phát biểu chính xác hơn về tình huống này xuất hiện ở bài tập 1 dưới đây.) Nếu $u < l$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow \lfloor(l + u)/2\rfloor$, điểm giữa xấp xỉ của vùng bảng đang xét.
- **B3.** [So sánh.] Nếu $K < K_i$, chuyển sang B4; nếu $K > K_i$, chuyển sang B5; và nếu $K = K_i$, thuật toán kết thúc thành công.
- **B4.** [Điều chỉnh $u$.] Đặt $u \leftarrow i - 1$ và quay lại B2.
- **B5.** [Điều chỉnh $l$.] Đặt $l \leftarrow i + 1$ và quay lại B2. $\quad\blacksquare$

Hình 4 minh họa hai trường hợp của thuật toán tìm kiếm nhị phân này: đầu tiên là tìm kiếm đối số $653$, vốn có mặt trong bảng, và sau đó là tìm kiếm $400$, vốn vắng mặt. Các dấu ngoặc vuông biểu thị $l$ và $u$, còn khóa được gạch chân biểu diễn $K_i$. Trong cả hai ví dụ, quá trình tìm kiếm đều kết thúc sau khi thực hiện bốn phép so sánh.

<!-- [Vol. 3 | Book Page 411 | PDF Page 422] -->

**a) Tìm kiếm 653:**
$$\begin{array}{r@{\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;}l}
[ & 061 & 087 & 154 & 170 & 275 & 426 & 503 & \underline{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & ] \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509\;[512 & 612 & 653 & \underline{677} & 703 & 765 & 897 & 908 & ] \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509\;[512 & \underline{612} & 653] & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & [\underline{653}] & 677 & 703 & 765 & 897 & 908 &
\end{array}$$

**b) Tìm kiếm 400:**
$$\begin{array}{r@{\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;}l}
[ & 061 & 087 & 154 & 170 & 275 & 426 & 503 & \underline{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & ] \\
[ & 061 & 087 & 154 & \underline{170} & 275 & 426 & 503] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170\;[275 & \underline{426} & 503] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170\;[\underline{275}] & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170 & 275]\;[426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 &
\end{array}$$

**Hình 4.** Các ví dụ về tìm kiếm nhị phân.

**Chương trình B** (*Tìm kiếm nhị phân*). Giống như trong các chương trình của Mục 6.1, ở đây chúng ta giả sử rằng $K_i$ là một khóa toàn từ (*full-word key*) xuất hiện tại ô nhớ $\text{KEY} + i$. Đoạn mã sau đây sử dụng $\text{rI1} \equiv l$, $\text{rI2} \equiv u$, $\text{rI3} \equiv i$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `1` | $1$ | **B1.** *Khởi tạo.* $l \leftarrow 1$. |
| *02* | | `ENT2` | `N` | $1$ | $u \leftarrow N$. |
| *03* | | `JMP` | `2F` | $1$ | Tới B2. |
| *04* | `5H` | `JE` | `SUCCESS` | $C1$ | Nhảy nếu $K = K_i$. |
| *05* | | `ENT1` | `1,3` | $C1 - S$ | **B5.** *Điều chỉnh $l$.* $l \leftarrow i + 1$. |
| *06* | `2H` | `ENTA` | `0,1` | $C + 1 - S$ | **B2.** *Lấy điểm giữa.* |
| *07* | | `INCA` | `0,2` | $C + 1 - S$ | $\text{rA} \leftarrow l + u$. |
| *08* | | `SRB` | `1` | $C + 1 - S$ | $\text{rA} \leftarrow \lfloor\text{rA}/2\rfloor$. (rX cũng thay đổi.) |
| *09* | | `STA` | `TEMP` | $C + 1 - S$ | |
| *10* | | `CMP1` | `TEMP` | $C + 1 - S$ | |
| *11* | | `JG` | `FAILURE` | $C + 1 - S$ | Nhảy nếu $u < l$. |
| *12* | | `LD3` | `TEMP` | $C$ | $i \leftarrow \text{điểm giữa}$. |
| *13* | `3H` | `LDA` | `K` | $C$ | **B3.** *So sánh.* |
| *14* | | `CMPA` | `KEY,3` | $C$ | |
| *15* | | `JGE` | `5B` | $C$ | Nhảy nếu $K \ge K_i$. |
| *16* | | `ENT2` | `-1,3` | $C2$ | **B4.** *Điều chỉnh $u$.* $u \leftarrow i - 1$. |
| *17* | | `JMP` | `2B` | $C2$ | Tới B2. $\quad\blacksquare$ |

Thủ tục này không ăn khớp mượt mà với MIX như các thuật toán khác mà chúng ta đã thấy, bởi vì MIX không cho phép thực hiện nhiều phép tính số học trong các thanh ghi chỉ số. Thời gian chạy là $(18C - 10S + 12)u$, trong đó $C = C1 + C2$ là số phép so sánh được thực hiện (số lần bước B3 được thực thi), và $S = [\text{kết quả là thành công}]$. Phép toán ở dòng 08 của chương trình này là "dịch phải nhị phân 1" (*shift right binary 1*), vốn chỉ hợp lệ trên các phiên bản nhị phân của MIX; đối với kích thước byte tổng quát, lệnh này cần được thay thế bằng "`MUL =1//2+1=`", làm tăng thời gian chạy lên $(26C - 18S + 20)u$.

**Biểu diễn bằng cây.** Để thực sự hiểu những gì đang diễn ra trong Thuật toán B, cách tốt nhất của chúng ta là hình dung thủ tục này như một cây quyết định nhị phân, như được hiển thị trong Hình 5 cho trường hợp $N = 16$.

<!-- [Vol. 3 | Book Page 412 | PDF Page 423] -->

![Hình 5. Cây so sánh tương ứng với tìm kiếm nhị phân khi N = 16.](../../assets/vol3/fig_06_05_binary_search_tree_16.png)

**Hình 5.** Cây so sánh tương ứng với tìm kiếm nhị phân khi $N = 16$.

Khi $N$ bằng $16$, phép so sánh đầu tiên do thuật toán thực hiện là $K : K_8$; điều này được biểu diễn bởi nút gốc $\textcircled{\scriptsize 8}$ trong hình. Sau đó nếu $K < K_8$, thuật toán đi theo cây con bên trái, so sánh $K$ với $K_4$; tương tự nếu $K > K_8$, cây con bên phải được sử dụng. Một phép tìm kiếm không thành công sẽ dẫn đến một trong các nút vuông ngoài (*external square nodes*) được đánh số từ $\boxed{0}$ đến $\boxed{N}$; chẳng hạn, chúng ta đi tới nút $\boxed{6}$ khi và chỉ khi $K_6 < K < K_7$.

Cây nhị phân tương ứng với một phép tìm kiếm nhị phân trên $N$ bản ghi có thể được xây dựng như sau: Nếu $N = 0$, cây chỉ đơn giản là $\boxed{0}$. Ngược lại, nút gốc là
$$\textcircled{$\lceil N/2 \rceil$}\,,$$
cây con bên trái là cây nhị phân tương ứng với $\lceil N/2 \rceil - 1$ nút, và cây con bên phải là cây nhị phân tương ứng với $\lfloor N/2 \rfloor$ nút và có tất cả các số hiệu nút được tăng thêm $\lceil N/2 \rceil$.

Theo cách tương tự, *bất kỳ* thuật toán nào dùng để tìm kiếm trên một bảng có thứ tự độ dài $N$ thông qua các phép so sánh đều có thể được biểu diễn như một cây nhị phân $N$ nút trong đó các nút được gán nhãn bằng các số từ $1$ đến $N$ (trừ phi thuật toán thực hiện các phép so sánh dư thừa). Ngược lại, bất kỳ cây nhị phân nào cũng tương ứng với một phương pháp hợp lệ để tìm kiếm trên một bảng có thứ tự; chúng ta chỉ việc gán nhãn các nút
$$\boxed{0} \quad \textcircled{\scriptsize 1} \quad \boxed{1} \quad \textcircled{\scriptsize 2} \quad \boxed{2} \quad \ldots \quad \boxed{N-1} \quad \textcircled{\scriptsize $N$} \quad \boxed{N}\tag{1}$$
theo thứ tự đối xứng (*symmetric order* / trung thứ tự), từ trái sang phải.

Nếu đối số tìm kiếm đầu vào cho Thuật toán B là $K_{10}$, thuật toán sẽ thực hiện các phép so sánh $K > K_8$, $K < K_{12}$, $K = K_{10}$. Điều này tương ứng với đường đi từ gốc tới $\textcircled{\scriptsize 10}$ trong Hình 5. Tương tự, hành vi của Thuật toán B trên các khóa khác tương ứng với các đường đi khác xuất phát từ gốc của cây. Do đó, phương pháp xây dựng các cây nhị phân tương ứng với Thuật toán B giúp ta dễ dàng chứng minh kết quả sau đây bằng quy nạp theo $N$:

**Định lý B.** *Nếu $2^{k-1} \le N < 2^k$, một phép tìm kiếm thành công sử dụng Thuật toán B đòi hỏi $(\min 1, \max k)$ phép so sánh. Nếu $N = 2^k - 1$, một phép tìm kiếm không thành công đòi hỏi*

<!-- [Vol. 3 | Book Page 413 | PDF Page 424] -->
*$k$ phép so sánh; và nếu $2^{k-1} \le N < 2^k - 1$, một phép tìm kiếm không thành công đòi hỏi hoặc $k - 1$ hoặc $k$ phép so sánh.* $\quad\blacksquare$

**Phân tích sâu hơn về tìm kiếm nhị phân.** (Độc giả không chuyên toán có thể bỏ qua để chuyển tới công thức (4).) Biểu diễn bằng cây cũng chỉ cho chúng ta cách tính số phép so sánh *trung bình* một cách đơn giản. Gọi $C_N$ là số phép so sánh trung bình trong một phép tìm kiếm thành công, giả sử rằng mỗi khóa trong $N$ khóa đều có khả năng trở thành đối số ngang nhau; và gọi $C'_N$ là số phép so sánh trung bình trong một phép tìm kiếm *không thành công*, giả sử rằng mỗi khoảng trong $N + 1$ khoảng nằm giữa và nằm ngoài các giá trị cực trị của các khóa đều có khả năng xảy ra ngang nhau. Khi đó ta có
$$C_N = 1 + \frac{\text{độ dài đường đi trong của cây}}{N}, \qquad C'_N = \frac{\text{độ dài đường đi ngoài của cây}}{N + 1},$$
theo định nghĩa của độ dài đường đi trong (*internal path length*) và độ dài đường đi ngoài (*external path length*). Chúng ta đã thấy ở công thức 2.3.4.5–(3) rằng độ dài đường đi ngoài luôn lớn hơn độ dài đường đi trong đúng $2N$. Do đó có một mối liên hệ khá bất ngờ giữa $C_N$ và $C'_N$:
$$C_N = \left(1 + \frac{1}{N}\right) C'_N - 1.\tag{2}$$
Công thức này, do T. N. Hibbard tìm ra [*JACM* **9** (1962), 16–17], nghiệm đúng cho mọi phương pháp tìm kiếm tương ứng với cây nhị phân; nói cách khác, nó nghiệm đúng cho mọi phương pháp dựa trên các phép so sánh không dư thừa. Phương sai của số phép so sánh khi tìm kiếm thành công cũng có thể được biểu diễn theo phương sai tương ứng đối với các phép tìm kiếm không thành công (xem bài tập 25).

Từ các công thức ở trên, chúng ta có thể thấy rằng cách "tốt nhất" để tìm kiếm bằng so sánh là cách có cây mang độ dài đường đi ngoài nhỏ nhất, trên tất cả các cây nhị phân có $N$ nút trong. May mắn thay, có thể chứng minh được rằng *Thuật toán B là tối ưu* theo nghĩa này, với mọi $N$; bởi vì chúng ta đã thấy (bài tập 5.3.1–20) rằng một cây nhị phân có độ dài đường đi nhỏ nhất khi và chỉ khi tất cả các nút ngoài của nó đều xuất hiện trên nhiều nhất là hai mức kề nhau. Từ đó suy ra độ dài đường đi ngoài của cây tương ứng với Thuật toán B là
$$(N + 1)\big(\lfloor\lg N\rfloor + 2\big) - 2^{\lfloor\lg N\rfloor + 1}.\tag{3}$$
(Xem công thức 5.3.1–(34).) Từ công thức này và (2), chúng ta có thể tính chính xác số phép so sánh trung bình, giả sử rằng tất cả các đối số tìm kiếm đều có xác suất ngang nhau.
$$\begin{array}{r@{\;=\;}cccccccccccccccc}
N   & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\[3pt]
C_N & 1 & 1\frac{1}{2} & 1\frac{2}{3} & 2 & 2\frac{1}{5} & 2\frac{2}{6} & 2\frac{3}{7} & 2\frac{5}{8} & 2\frac{7}{9} & 2\frac{9}{10} & 3 & 3\frac{1}{12} & 3\frac{2}{13} & 3\frac{3}{14} & 3\frac{4}{15} & 3\frac{6}{16} \\[4pt]
C'_N & 1 & 1\frac{2}{3} & 2 & 2\frac{2}{5} & 2\frac{4}{6} & 2\frac{6}{7} & 3 & 3\frac{2}{9} & 3\frac{4}{10} & 3\frac{6}{11} & 3\frac{8}{12} & 3\frac{10}{13} & 3\frac{12}{14} & 3\frac{14}{15} & 4 & 4\frac{2}{17}
\end{array}$$
Tổng quát, nếu $k = \lfloor\lg N\rfloor$, ta có
$$\begin{aligned}
C_N &= k + 1 - (2^{k+1} - k - 2)/N &= \lg N - 1 + \epsilon + (k + 2)/N, \\
C'_N &= k + 2 - 2^{k+1}/(N + 1) &= \lg(N + 1) + \epsilon'
\end{aligned}\tag{4}$$
trong đó $0 \le \epsilon, \epsilon' < 0.0861$; xem công thức 5.3.1–(35).

<!-- [Vol. 3 | Book Page 414 | PDF Page 425] -->

Tóm lại: Thuật toán B không bao giờ thực hiện quá $\lfloor\lg N\rfloor + 1$ phép so sánh, và nó thực hiện khoảng $\lg N - 1$ phép so sánh trong một lần tìm kiếm thành công trung bình. Không có phương pháp tìm kiếm nào dựa trên so sánh có thể làm tốt hơn mức này. Thời gian chạy trung bình của Chương trình B xấp xỉ bằng
$$\begin{aligned}
(18\lg N - 16)u &\qquad\text{đối với một phép tìm kiếm thành công,} \\
(18\lg N + 12)u &\qquad\text{đối với một phép tìm kiếm không thành công,}
\end{aligned}\tag{5}$$
nếu chúng ta giả sử rằng mọi kết cục của phép tìm kiếm đều có khả năng xảy ra ngang nhau.

**Một biến thể quan trọng.** Thay vì sử dụng ba con trỏ $l$, $i$ và $u$ trong quá trình tìm kiếm, người ta rất dễ bị cám dỗ chỉ sử dụng hai con trỏ, đó là vị trí hiện hành $i$ và tốc độ thay đổi của nó, $\delta$; sau mỗi phép so sánh không bằng nhau, khi đó ta có thể đặt $i \leftarrow i \pm \delta$ và $\delta \leftarrow \delta/2$ (xấp xỉ). Điều này có thể thực hiện được, nhưng chỉ khi cực kỳ cẩn trọng với các chi tiết, như trong thuật toán sau đây. Những cách tiếp cận đơn giản hơn đều cầm chắc thất bại!

**Thuật toán U** (*Tìm kiếm nhị phân đều — Uniform binary search*). Cho một bảng gồm các bản ghi $R_1, R_2, \ldots, R_N$ có các khóa theo thứ tự tăng dần $K_1 < K_2 < \cdots < K_N$, thuật toán này tìm kiếm một đối số cho trước $K$. Nếu $N$ chẵn, thuật toán đôi khi sẽ tham chiếu tới một khóa giả $K_0$ cần được đặt bằng $-\infty$ (hoặc bất kỳ giá trị nào nhỏ hơn $K$). Chúng ta giả sử rằng $N \ge 1$.

- **U1.** [Khởi tạo.] Đặt $i \leftarrow \lceil N/2 \rceil$, $m \leftarrow \lfloor N/2 \rfloor$.
- **U2.** [So sánh.] Nếu $K < K_i$, chuyển sang U3; nếu $K > K_i$, chuyển sang U4; và nếu $K = K_i$, thuật toán kết thúc thành công.
- **U3.** [Giảm $i$.] (Chúng ta đã khoanh vùng tìm kiếm vào một khoảng chứa hoặc $m$ hoặc $m - 1$ bản ghi; $i$ trỏ tới ngay bên phải khoảng này.) Nếu $m = 0$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i - \lceil m/2 \rceil$; sau đó đặt $m \leftarrow \lfloor m/2 \rfloor$ và quay lại U2.
- **U4.** [Tăng $i$.] (Chúng ta đã khoanh vùng tìm kiếm vào một khoảng chứa hoặc $m$ hoặc $m - 1$ bản ghi; $i$ trỏ tới ngay bên trái khoảng này.) Nếu $m = 0$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i + \lceil m/2 \rceil$; sau đó đặt $m \leftarrow \lfloor m/2 \rfloor$ và quay lại U2. $\quad\blacksquare$

Hình 6 cho thấy cây nhị phân tương ứng cho phép tìm kiếm này khi $N = 10$. Trong một phép tìm kiếm không thành công, thuật toán có thể thực hiện một phép so sánh dư thừa ngay trước khi kết thúc; những nút đó được tô xám trong hình. Chúng ta có thể gọi quá trình tìm kiếm này là *đều* (*uniform*) bởi vì hiệu giữa số hiệu của một nút ở mức $l$ và số hiệu của tổ tiên của nó ở mức $l - 1$ mang một giá trị hằng số $\delta$ đối với tất cả các nút ở mức $l$.

Lý thuyết nền tảng của Thuật toán U có thể được hiểu như sau: Giả sử rằng chúng ta có một khoảng độ dài $n - 1$ cần tìm kiếm; một phép so sánh với phần tử chính giữa (khi $n$ chẵn) hoặc với một trong hai phần tử chính giữa (khi $n$ lẻ) để lại cho chúng ta hai khoảng có độ dài $\lfloor n/2 \rfloor - 1$ và $\lceil n/2 \rceil - 1$. Sau khi lặp lại quá trình này $k$ lần, chúng ta thu được $2^k$ khoảng, trong đó khoảng nhỏ nhất có độ dài $\lfloor n/2^k \rfloor - 1$ và khoảng lớn nhất có độ dài $\lceil n/2^k \rceil - 1$. Do đó độ dài của hai khoảng ở cùng

<!-- [Vol. 3 | Book Page 415 | PDF Page 426] -->

![Hình 6. Cây so sánh cho tìm kiếm nhị phân "đều", khi N = 10.](../../assets/vol3/fig_06_06_uniform_binary_search_tree_10.png)

**Hình 6.** Cây so sánh cho tìm kiếm nhị phân "đều", khi $N = 10$.

một mức chênh nhau nhiều nhất là một đơn vị; điều này cho phép chọn một phần tử "chính giữa" thích hợp mà không cần theo dõi độ dài chính xác.

Ưu điểm chính của Thuật toán U là chúng ta hoàn toàn không cần duy trì giá trị của $m$; ta chỉ cần tham chiếu tới một bảng ngắn chứa các giá trị $\delta$ khác nhau sẽ dùng tại mỗi mức của cây. Nhờ vậy thuật toán rút gọn về thủ tục sau đây, vốn tốt ngang nhau trên cả máy tính nhị phân lẫn máy tính thập phân:

**Thuật toán C** (*Tìm kiếm nhị phân đều*). Thuật toán này giống hệt như Thuật toán U, nhưng nó sử dụng một bảng phụ trợ thay cho các phép tính liên quan đến $m$. Các phần tử của bảng là
$$\text{DELTA}[j] = \left\lfloor \frac{N + 2^{j-1}}{2^j} \right\rfloor, \qquad \text{với } 1 \le j \le \lfloor\lg N\rfloor + 2.\tag{6}$$

- **C1.** [Khởi tạo.] Đặt $i \leftarrow \text{DELTA}[1]$, $j \leftarrow 2$.
- **C2.** [So sánh.] Nếu $K < K_i$, chuyển sang C3; nếu $K > K_i$, chuyển sang C4; và nếu $K = K_i$, thuật toán kết thúc thành công.
- **C3.** [Giảm $i$.] Nếu $\text{DELTA}[j] = 0$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i - \text{DELTA}[j]$, $j \leftarrow j + 1$, và chuyển sang C2.
- **C4.** [Tăng $i$.] Nếu $\text{DELTA}[j] = 0$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i + \text{DELTA}[j]$, $j \leftarrow j + 1$, và chuyển sang C2. $\quad\blacksquare$

Bài tập 8 chứng minh rằng thuật toán này chỉ tham chiếu tới khóa nhân tạo $K_0 = -\infty$ khi $N$ chẵn.

**Chương trình C** (*Tìm kiếm nhị phân đều*). Chương trình này thực hiện cùng công việc như Chương trình B, sử dụng Thuật toán C với $\text{rA} \equiv K$, $\text{rI1} \equiv i$, $\text{rI2} \equiv j$, $\text{rI3} \equiv \text{DELTA}[j]$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N+1/2` | $1$ | **C1.** *Khởi tạo.* $i \leftarrow \lfloor(N + 1)/2\rfloor$. |
| *02* | | `ENT2` | `2` | $1$ | $j \leftarrow 2$. |
| *03* | | `LDA` | `K` | $1$ | |
| *04* | | `JMP` | `2F` | $1$ | |
| *05* | `3H` | `JE` | `SUCCESS` | $C1$ | Nhảy nếu $K = K_i$. |
| *06* | | `J3Z` | `FAILURE` | $C1 - S$ | Nhảy nếu $\text{DELTA}[j] = 0$. |
| *07* | | `DEC1` | `0,3` | $C1 - S - A$ | **C3.** *Giảm $i$.* |

<!-- [Vol. 3 | Book Page 416 | PDF Page 427] -->

![Hình 7. Cây so sánh cho phép tìm kiếm hầu như đều của Shar, khi N = 10.](../../assets/vol3/fig_06_07_shar_almost_uniform_tree_10.png)

**Hình 7.** Cây so sánh cho phép tìm kiếm hầu như đều của Shar, khi $N = 10$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *08* | `5H` | `INC2` | `1` | $C - 1$ | $j \leftarrow j + 1$. |
| *09* | `2H` | `LD3` | `DELTA,2` | $C$ | **C2.** *So sánh.* |
| *10* | | `CMPA` | `KEY,1` | $C$ | |
| *11* | | `JLE` | `3B` | $C$ | Nhảy nếu $K \le K_i$. |
| *12* | | `INC1` | `0,3` | $C2$ | **C4.** *Tăng $i$.* |
| *13* | | `J3NZ` | `5B` | $C2$ | Nhảy nếu $\text{DELTA}[j] \ne 0$. |
| *14* | `FAILURE` | `EQU` | `*` | $1 - S$ | Thoát nếu không có trong bảng. $\quad\blacksquare$ |

Trong một phép tìm kiếm thành công, thuật toán này tương ứng với một cây nhị phân có cùng độ dài đường đi trong như cây của Thuật toán B, nên số phép so sánh trung bình $C_N$ vẫn giống như trước. Trong một phép tìm kiếm không thành công, Thuật toán C luôn thực hiện đúng $\lfloor\lg N\rfloor + 1$ phép so sánh. Tổng thời gian chạy của Chương trình C không hoàn toàn đối xứng giữa các nhánh trái và nhánh phải, vì C1 có trọng số nặng hơn C2, nhưng bài tập 11 cho thấy rằng ta có $K < K_i$ với tần suất xấp xỉ ngang với $K > K_i$; do đó Chương trình C tốn xấp xỉ
$$\begin{aligned}
(8.5\lg N - 6)u &\qquad\text{đối với một phép tìm kiếm thành công,} \\
(8.5\lfloor\lg N\rfloor + 12)u &\qquad\text{đối với một phép tìm kiếm không thành công.}
\end{aligned}\tag{7}$$
Tốc độ này nhanh hơn gấp đôi so với Chương trình B mà không sử dụng bất kỳ tính chất đặc biệt nào của máy tính nhị phân, ngay cả khi thời gian chạy (5) của Chương trình B đã giả định rằng MIX có lệnh "dịch phải nhị phân".

Một cải biên khác của tìm kiếm nhị phân, được L. E. Shar đề xuất vào năm 1971, sẽ còn nhanh hơn nữa trên một số máy tính, bởi vì nó trở nên đều sau bước đầu tiên và không đòi hỏi bảng phụ. Bước đầu tiên là so sánh $K$ với $K_i$, trong đó $i = 2^k$, $k = \lfloor\lg N\rfloor$. Nếu $K < K_i$, chúng ta sử dụng tìm kiếm đều với các $\delta$ bằng $2^{k-1}, 2^{k-2}, \ldots, 1, 0$. Mặt khác, nếu $K > K_i$ chúng ta đặt lại $i$ thành $i' = N + 1 - 2^l$, trong đó $l = \lceil\lg(N - 2^k + 1)\rceil$, và giả vờ rằng phép so sánh đầu tiên thực chất là $K > K_{i'}$, sử dụng tìm kiếm đều với các $\delta$ bằng $2^{l-1}, 2^{l-2}, \ldots, 1, 0$.

Phương pháp của Shar được minh họa cho $N = 10$ trong Hình 7. Giống như các thuật toán trước, nó không bao giờ thực hiện quá $\lfloor\lg N\rfloor + 1$ phép so sánh; do đó nó thực hiện nhiều nhất là hơn một phép so sánh so với số phép so sánh trung bình tối thiểu có thể, bất chấp thực tế là đôi khi nó đi qua một vài bước dư thừa liên tiếp (xem bài tập 12).

<!-- [Vol. 3 | Book Page 417 | PDF Page 428] -->

![Hình 8. Cây Fibonacci bậc 6.](../../assets/vol3/fig_06_08_fibonacci_tree_order_6.png)

**Hình 8.** Cây Fibonacci bậc $6$.

Một cải biên khác nữa của tìm kiếm nhị phân, giúp làm tăng tốc độ của *tất cả* các phương pháp ở trên khi $N$ cực kỳ lớn, được thảo luận trong bài tập 23. Xem thêm bài tập 24 để biết một phương pháp còn nhanh hơn thế nữa.

***Tìm kiếm Fibonacci (Fibonaccian search).** Trong phép trộn đa pha (*polyphase merge*), chúng ta đã thấy rằng các số Fibonacci có thể đóng một vai trò tương tự như các lũy thừa của $2$. Một hiện tượng tương tự cũng xảy ra trong tìm kiếm, nơi các số Fibonacci cung cấp cho chúng ta một giải pháp thay thế cho tìm kiếm nhị phân. Phương pháp thu được đáng chuộng hơn trên một số máy tính, bởi vì nó chỉ liên quan đến phép cộng và phép trừ, chứ không cần phép chia cho $2$. Thủ tục mà chúng ta sắp thảo luận cần được phân biệt với một thủ tục giải tích số quan trọng được gọi là "tìm kiếm Fibonacci" (*Fibonacci search*), vốn được dùng để định vị cực đại của một hàm đơn mốt (*unimodal function*) [xem *Fibonacci Quarterly* **4** (1966), 265–269]; sự tương đồng về tên gọi đã dẫn đến một số nhầm lẫn.

Kỹ thuật tìm kiếm Fibonacci thoạt nhìn trông rất bí hiểm nếu chúng ta chỉ đơn thuần lấy chương trình ra và cố gắng giải thích những gì đang diễn ra; nó dường như hoạt động bằng phép thuật. Nhưng sự bí hiểm sẽ tan biến ngay khi cây tìm kiếm tương ứng được bày ra. Do đó chúng ta sẽ bắt đầu nghiên cứu phương pháp này bằng cách nhìn vào *các cây Fibonacci* (*Fibonacci trees*).

Hình 8 hiển thị cây Fibonacci bậc $6$. Trông nó giống một bụi cây ngoài đời thực hơn đôi chút so với những cây khác mà chúng ta vừa xem xét, có lẽ bởi vì nhiều quá trình tự nhiên thỏa mãn quy luật Fibonacci. Tổng quát, cây Fibonacci bậc $k$ có $F_{k+1} - 1$ nút trong (hình tròn) và $F_{k+1}$ nút ngoài (hình vuông), và nó được xây dựng như sau:

- Nếu $k = 0$ hoặc $k = 1$, cây chỉ đơn giản là $\boxed{0}$.
- Nếu $k \ge 2$, nút gốc là $F_k$; cây con bên trái là cây Fibonacci bậc $k - 1$; và cây con bên phải là cây Fibonacci bậc $k - 2$ với tất cả các số hiệu được tăng thêm $F_k$.

Ngoại trừ các nút ngoài, các số trên hai nút con của mỗi nút trong đều chênh lệch so với số của nút cha cùng một lượng, và lượng này

<!-- [Vol. 3 | Book Page 418 | PDF Page 429] -->
là một số Fibonacci. Ví dụ, $5 = 8 - F_4$ và $11 = 8 + F_4$ trong Hình 8. Khi độ chênh lệch là $F_j$, độ chênh lệch Fibonacci tương ứng cho nhánh tiếp theo ở bên trái là $F_{j-1}$, trong khi ở bên phải nó nhảy xuống $F_{j-2}$. Ví dụ, $3 = 5 - F_3$ trong khi $10 = 11 - F_2$.

Nếu kết hợp những quan sát này với một cơ chế thích hợp để nhận diện các nút ngoài, chúng ta sẽ đi đến phương pháp sau đây:

**Thuật toán F** (*Tìm kiếm Fibonacci*). Cho một bảng gồm các bản ghi $R_1 R_2 \ldots R_N$ có các khóa theo thứ tự tăng dần $K_1 < K_2 < \cdots < K_N$, thuật toán này tìm kiếm một đối số cho trước $K$.

Để thuận tiện trong việc mô tả, chúng ta giả sử rằng $N + 1$ là một số Fibonacci hoàn hảo, $F_{k+1}$. Không khó để làm cho phương pháp này hoạt động với $N$ tùy ý, nếu cung cấp một bước khởi tạo thích hợp (xem bài tập 14).

- **F1.** [Khởi tạo.] Đặt $i \leftarrow F_k$, $p \leftarrow F_{k-1}$, $q \leftarrow F_{k-2}$. (Trong suốt thuật toán, $p$ và $q$ sẽ là hai số Fibonacci liên tiếp.)
- **F2.** [So sánh.] Nếu $K < K_i$, chuyển sang bước F3; nếu $K > K_i$, chuyển sang F4; và nếu $K = K_i$, thuật toán kết thúc thành công.
- **F3.** [Giảm $i$.] Nếu $q = 0$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i - q$, và đặt $(p, q) \leftarrow (q, p - q)$; sau đó quay lại F2.
- **F4.** [Tăng $i$.] Nếu $p = 1$, thuật toán kết thúc không thành công. Ngược lại, đặt $i \leftarrow i + q$, $p \leftarrow p - q$, sau đó $q \leftarrow q - p$, và quay lại F2. $\quad\blacksquare$

Cài đặt MIX sau đây tăng tốc độ bằng cách tạo hai bản sao của vòng lặp trong cùng, một bản trong đó $p$ nằm ở rI2 và $q$ ở rI3, và một bản trong đó hai thanh ghi được đảo ngược; điều này làm đơn giản hóa bước F3. Thực tế, chương trình lưu giữ $p - 1$ và $q - 1$ trong các thanh ghi thay vì $p$ và $q$, nhằm làm đơn giản hóa phép kiểm tra "$p = 1$?" ở bước F4.

**Chương trình F** (*Tìm kiếm Fibonacci*). Chúng ta tuân theo các quy ước trước đó, với $\text{rA} \equiv K$, $\text{rI1} \equiv i$, $(\text{rI2 hoặc rI3}) \equiv p - 1$, $(\text{rI3 hoặc rI2}) \equiv q - 1$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **F1.** *Khởi tạo.* |
| *02* | | `ENT1` | $F_k$ | $1$ | $i \leftarrow F_k$. |
| *03* | | `ENT2` | $F_{k-1}-1$ | $1$ | $p \leftarrow F_{k-1}$. |
| *04* | | `ENT3` | $F_{k-2}-1$ | $1$ | $q \leftarrow F_{k-2}$. |
| *05* | | `JMP` | `F2A` | $1$ | Tới bước F2. |
| *06* | `F4A` | `INC1` | `1,3` | $C2 - S - A$ | **F4.** *Tăng $i$.* $i \leftarrow i + q$. |
| *07* | | `DEC2` | `1,3` | $C2 - S - A$ | $p \leftarrow p - q$. |
| *08* | | `DEC3` | `1,2` | $C2 - S - A$ | $q \leftarrow q - p$. |
| *09* | `F2A` | `CMPA` | `KEY,1` | $C$ | **F2.** *So sánh.* |
| *10* | | `JL` | `F3A` | $C$ | Tới F3 nếu $K < K_i$. |
| *11* | | `JE` | `SUCCESS` | $C2$ | Thoát nếu $K = K_i$. |
| *12* | | `J2NZ` | `F4A` | $C2 - S$ | Tới F4 nếu $p \ne 1$. |
| *13* | | `JMP` | `FAILURE` | $A$ | Thoát nếu không có trong bảng. |
| *14* | `F3A` | `DEC1` | `1,3` | $C1$ | **F3.** *Giảm $i$.* $i \leftarrow i - q$. |
| *15* | | `DEC2` | `1,3` | $C1$ | $p \leftarrow p - q$. |
| *16* | | `J3NN` | `F2B` | $C1$ | Đổi thanh ghi nếu $q > 0$. |
| *17* | | `JMP` | `FAILURE` | $1 - S - A$ | Thoát nếu không có trong bảng. |

<!-- [Vol. 3 | Book Page 419 | PDF Page 430] -->

| Dòng | Loc | Op | Address | Chú thích |
| :--- | :--- | :--- | :--- | :--- |
| *18* | `F4B` | `INC1` | `1,2` | (Các dòng 18–29 song song với 06–17.) |
| *19* | | `DEC3` | `1,2` | |
| *20* | | `DEC2` | `1,3` | |
| *21* | `F2B` | `CMPA` | `KEY,1` | |
| *22* | | `JL` | `F3B` | |
| *23* | | `JE` | `SUCCESS` | |
| *24* | | `J3NZ` | `F4B` | |
| *25* | | `JMP` | `FAILURE` | |
| *26* | `F3B` | `DEC1` | `1,2` | |
| *27* | | `DEC3` | `1,2` | |
| *28* | | `J2NN` | `F2A` | |
| *29* | | `JMP` | `FAILURE` | $\quad\blacksquare$ |

Thời gian chạy của chương trình này được phân tích trong bài tập 18. Hình 8 cho thấy, và phép phân tích chứng minh rằng, nhánh bên trái được đi theo thường xuyên hơn đôi chút so với nhánh bên phải. Gọi $C$, $C1$, và $(C2 - S)$ tương ứng là số lần các bước F2, F3, và F4 được thực hiện. Khi đó ta có
$$\begin{aligned}
C &= (\text{trung bình}\quad \phi k/\sqrt{5} + O(1), & \max\;\; & k - 1), \\
C1 &= (\text{trung bình}\quad k/\sqrt{5} + O(1), & \max\;\; & k - 1), \\
C2 - S &= (\text{trung bình}\;\; \phi^{-1}k/\sqrt{5} + O(1), & \max\;\; & \lfloor k/2 \rfloor).
\end{aligned}\tag{8}$$
Như vậy nhánh trái được đi theo thường xuyên gấp khoảng $\phi \approx 1.618$ lần so với nhánh phải (một sự thật mà chúng ta có thể đã đoán ra, vì mỗi lần thăm dò chia khoảng còn lại thành hai phần, với phần bên trái lớn gấp khoảng $\phi$ lần phần bên phải). Do đó tổng thời gian chạy trung bình của Chương trình F tính ra xấp xỉ bằng
$$\tfrac{1}{5}\big((18 + 4\phi)k + 31 - 26\phi\big)u \approx (7.050\lg N + 1.08)u\tag{9}$$
đối với một phép tìm kiếm thành công, cộng thêm $(9 - 3\phi)u \approx 4.15u$ đối với một phép tìm kiếm không thành công. Tốc độ này nhanh hơn Chương trình C, mặc dù thời gian chạy trong trường hợp xấu nhất (khoảng $8.6\lg N$) hơi chậm hơn một chút.

**Tìm kiếm nội suy (Interpolation search).** Hãy tạm quên máy tính đi một lát, và xem xét cách con người thực sự tiến hành một cuộc tìm kiếm. Đôi khi cuộc sống hàng ngày cung cấp cho chúng ta những manh mối dẫn tới các thuật toán tốt.

Hãy tưởng tượng bạn đang tra một từ trong từ điển. Có lẽ bạn *không* bắt đầu bằng cách nhìn vào trang chính giữa trước, rồi nhìn vào điểm $1/4$ hoặc $3/4$, v.v., như trong tìm kiếm nhị phân. Lại càng ít khả năng bạn sử dụng tìm kiếm Fibonacci!

Nếu từ bạn muốn tìm bắt đầu bằng chữ cái A, có lẽ bạn sẽ bắt đầu ở gần đầu cuốn từ điển. Thực tế, nhiều cuốn từ điển có các vết khuyết chỉ mục theo ngón cái (*thumb indexes*) cho biết trang bắt đầu hoặc trang giữa dành cho những từ bắt đầu bằng một chữ cái cố định. Kỹ thuật chỉ mục ngón cái này có thể dễ dàng được điều chỉnh cho máy tính, và nó sẽ làm tăng tốc độ tìm kiếm; những thuật toán như vậy được khám phá trong Mục 6.3.

Tuy nhiên, ngay cả sau khi đã tìm được điểm bắt đầu tìm kiếm, các hành động của bạn vẫn không mấy giống với những phương pháp mà chúng ta đã thảo luận. Nếu nhận thấy từ mong muốn lớn hơn nhiều theo thứ tự bảng chữ cái so với các từ trên trang đang xem, bạn sẽ lật qua một xấp trang khá dày trước khi thực hiện lần tham chiếu tiếp theo.

<!-- [Vol. 3 | Book Page 420 | PDF Page 431] -->
Điều này khá khác biệt so với các thuật toán ở trên, vốn không hề phân biệt giữa "lớn hơn nhiều" và "lớn hơn một chút".

Những cân nhắc như vậy gợi ý một thuật toán có thể được gọi là *tìm kiếm nội suy* (*interpolation search*): Khi biết rằng $K$ nằm giữa $K_l$ và $K_u$, chúng ta có thể chọn điểm thăm dò tiếp theo nằm cách $l$ một khoảng bằng chừng $(K - K_l)/(K_u - K_l)$ quãng đường giữa $l$ và $u$, giả sử rằng các khóa có dạng số và chúng tăng một cách đại khái đều đặn trên khắp khoảng đó.

Tìm kiếm nội suy vượt trội về mặt tiệm cận so với tìm kiếm nhị phân. Một bước của tìm kiếm nhị phân về cơ bản làm giảm độ bất định từ $n$ xuống $\frac{1}{2}n$, trong khi một bước của tìm kiếm nội suy về cơ bản làm giảm nó xuống $\sqrt{n}$, khi các khóa trong bảng được phân phối ngẫu nhiên. Do đó tìm kiếm nội suy tốn khoảng $\lg\lg N$ bước, tính trung bình, để làm giảm độ bất định từ $N$ xuống $2$. (Xem bài tập 22.)

Tuy nhiên, các thực nghiệm mô phỏng trên máy tính cho thấy tìm kiếm nội suy không làm giảm số phép so sánh đủ nhiều để bù đắp cho lượng thời gian tính toán tăng thêm, trừ phi bảng khá lớn. Các tệp điển hình không đủ ngẫu nhiên, và sự khác biệt giữa $\lg\lg N$ và $\lg N$ không đáng kể trừ phi $N$ vượt quá, chẳng hạn, $2^{16} = 65{,}536$. Tìm kiếm nội suy thành công nhất trong những giai đoạn đầu của quá trình tìm kiếm trên một tệp lớn (có thể là tệp ngoại); sau khi phạm vi đã được thu hẹp, tìm kiếm nhị phân sẽ hoàn tất phần việc còn lại nhanh hơn. (Lưu ý rằng việc tra từ điển bằng tay về bản chất là một phép tìm kiếm ngoại chứ không phải tìm kiếm nội. Chúng ta sẽ thảo luận về tìm kiếm ngoại ở phần sau.)

**Lịch sử và thư mục.** Ví dụ sớm nhất được biết đến về một danh sách dài các mục được sắp xếp theo thứ tự để tạo thuận lợi cho việc tìm kiếm là bảng nghịch đảo Babylon đáng kinh ngạc của Inakibit-Anu, có niên đại vào khoảng năm 200 TCN. Phiến đất sét này chứa hơn 100 cặp giá trị, dường như là phần đầu của một danh sách gồm khoảng 500 số hệ lục thập phân (*sexagesimal*) độ chính xác bội cùng các số nghịch đảo của chúng, được sắp xếp theo thứ tự từ điển. Ví dụ, danh sách này bao gồm dãy các mục sau đây:
$$\begin{array}{l@{\qquad\qquad}l}
01\;\;13\;\;09\;\;34\;\;29\;\;08\;\;08\;\;53\;\;20 & 49\;\;12\;\;27 \\
01\;\;13\;\;14\;\;31\;\;52\;\;30 & 49\;\;09\;\;07\;\;12 \\
01\;\;13\;\;43\;\;40\;\;48 & 48\;\;49\;\;41\;\;15 \\
01\;\;13\;\;48\;\;40\;\;30 & 48\;\;46\;\;22\;\;59\;\;25\;\;25\;\;55\;\;33\;\;20 \\
01\;\;14\;\;04\;\;26\;\;40 & 48\;\;36
\end{array}$$
Công việc sắp xếp 500 mục như thế này, với công nghệ sẵn có vào thời điểm đó, hẳn phải là một kỳ công phi thường. [Xem D. E. Knuth, *Selected Papers on Computer Science* (Cambridge Univ. Press, 1996), Chương 11, để biết thêm chi tiết.]

Việc sắp xếp các giá trị số theo thứ tự là điều khá tự nhiên, nhưng một quan hệ thứ tự giữa các chữ cái hoặc các từ lại không dễ dàng tự gợi ra như thế. Tuy vậy, một trình tự đối chiếu (*collating sequence*) cho từng chữ cái riêng lẻ đã có mặt ngay trong những bảng chữ cái cổ xưa nhất. Chẳng hạn, nhiều bài Thánh vịnh trong Kinh Thánh có các câu tuân theo một trình tự bảng chữ cái nghiêm ngặt, câu thứ nhất bắt đầu bằng chữ aleph, câu thứ hai bằng chữ beth, v.v.; đây là một cách hỗ trợ trí nhớ. Cuối cùng, trình tự chuẩn của các chữ cái đã được các dân tộc Semit và Hy Lạp sử dụng để biểu thị chữ số; ví dụ, $\alpha, \beta, \gamma$ lần lượt đại diện cho $1, 2, 3$.

<!-- [Vol. 3 | Book Page 421 | PDF Page 432] -->

Việc sử dụng thứ tự bảng chữ cái cho toàn bộ các từ dường như là một phát minh muộn hơn nhiều; đó là điều mà chúng ta có thể nghĩ là hiển nhiên, thế nhưng nó phải được dạy cho trẻ em, và tại một thời điểm nào đó trong lịch sử người ta đã từng phải dạy nó cho người lớn. Một vài danh sách từ khoảng năm 300 TCN đã được tìm thấy trên quần đảo Aegean, ghi tên của những người trong một số giáo phái tôn giáo nhất định; những danh sách này đã được xếp theo bảng chữ cái, nhưng chỉ theo chữ cái đầu tiên, do đó chỉ mới thể hiện lượt đầu tiên của phép sắp xếp theo cơ số từ trái sang phải (*left-to-right radix sort*). Một số cuộn giấy cói Hy Lạp từ những năm 134–135 SCN chứa các mảnh sổ cái cho thấy tên của những người nộp thuế được xếp theo bảng chữ cái dựa trên hai chữ cái đầu tiên. Apollonius Sophista đã sử dụng thứ tự bảng chữ cái trên hai chữ cái đầu tiên, và thường trên cả các chữ cái tiếp theo, trong cuốn mục lục tra cứu (*concordance*) đồ sộ của ông về thơ ca của Homer (thế kỷ thứ nhất SCN). Một vài ví dụ về việc xếp theo bảng chữ cái hoàn chỉnh hơn cũng được biết đến, đáng chú ý là cuốn *Hippocratic Glosses* của Galen (khoảng năm 200), nhưng chúng rất hiếm. Các từ chỉ được sắp xếp theo chữ cái đầu tiên trong bộ *Etymologiarum* của Thánh Isidorus (khoảng năm 630, Quyển x); và cuốn *Corpus Glossary* (khoảng năm 725) chỉ sử dụng hai chữ cái đầu tiên của mỗi từ. Hai tác phẩm sau cùng này có lẽ là những tệp dữ liệu phi số học lớn nhất từng được biên soạn trong suốt thời Trung Cổ.

Phải đến bộ *Catholicon* (1286) của Giovanni di Genoa, chúng ta mới tìm thấy một mô tả cụ thể về thứ tự bảng chữ cái thực sự. Trong lời tựa của mình, Giovanni đã giải thích rằng
$$\begin{aligned}
\textit{amo} &\qquad\text{đứng trước}\qquad & \textit{bibo} \\
\textit{abeo} &\qquad\text{đứng trước}\qquad & \textit{adeo} \\
\textit{amatus} &\qquad\text{đứng trước}\qquad & \textit{amor} \\
\textit{imprudens} &\qquad\text{đứng trước}\qquad & \textit{impudens} \\
\textit{iusticia} &\qquad\text{đứng trước}\qquad & \textit{iustus} \\
\textit{polisintheton} &\qquad\text{đứng trước}\qquad & \textit{polissenus}
\end{aligned}$$
(qua đó đưa ra các ví dụ về những tình huống mà thứ tự được quyết định bởi chữ cái thứ 1, thứ 2, $\ldots,$ thứ 6), "và cứ thế theo cách tương tự." Ông nhận xét rằng đã phải tốn công sức vô cùng vất vả mới nghĩ ra được những quy tắc này. "Vì vậy, tôi cầu xin bạn, hỡi độc giả hiền minh, đừng khinh miệt công sức lao nhọc to lớn này của tôi và thứ tự này như một thứ vô giá trị."

Một nghiên cứu chi tiết về sự phát triển của thứ tự bảng chữ cái, cho đến thời điểm ngành in được phát minh, đã được thực hiện bởi Lloyd W. Daly [*Collection Latomus* **90** (1967), 100 trang]. Ông đã tìm thấy một số bản thảo cổ thú vị rõ ràng đã được sử dụng làm giấy nháp trong khi sắp xếp các từ theo những chữ cái đầu tiên của chúng (xem trang 89–90 trong chuyên khảo của ông).

Cuốn từ điển tiếng Anh đầu tiên, *Table Alphabeticall* (London, 1604) của Robert Cawdrey, chứa những chỉ dẫn sau đây:

> Bây giờ nếu từ mà ngươi khao khát tìm kiếm bắt đầu bằng (a) thì hãy nhìn vào phần đầu của Bảng này, nhưng nếu bằng (v) thì hãy nhìn về phía cuối. Lại nữa, nếu từ của ngươi bắt đầu bằng (ca) hãy nhìn vào phần đầu của chữ cái (c) nhưng nếu bằng (cu) thì hãy nhìn về phía cuối của chữ cái đó. Và cứ thế đối với tất cả những chữ còn lại. v.v.

Cawdrey dường như đã *tự dạy chính mình* cách xếp theo bảng chữ cái trong lúc biên soạn cuốn từ điển của ông; rất nhiều từ đặt sai vị trí xuất hiện ở vài trang đầu, nhưng thứ tự bảng chữ cái ở phần cuối thì không tệ đến thế.

<!-- [Vol. 3 | Book Page 422 | PDF Page 433] -->

Tìm kiếm nhị phân lần đầu tiên được nhắc tới bởi John Mauchly, trong tài liệu có lẽ là cuộc thảo luận được xuất bản đầu tiên về các phương pháp lập trình phi số học [*Theory and Techniques for the Design of Electronic Digital Computers*, do G. W. Patterson biên tập, **1** (1946), 9.7–9.8; **3** (1946), 22.8–22.9]. Phương pháp này đã trở nên quen thuộc với các lập trình viên, nhưng dường như không ai tính toán thấu đáo các chi tiết về những gì cần làm khi $N$ không có dạng đặc biệt $2^n - 1$. [Xem A. D. Booth, *Nature* **176** (1955), 565; A. I. Dumey, *Computers and Automation* **5** (December 1956), 7, nơi tìm kiếm nhị phân được gọi là "Hai mươi câu hỏi" ("Twenty Questions"); Daniel D. McCracken, *Digital Computer Programming* (Wiley, 1957), 201–203; và M. Halpern, *CACM* **1**, 1 (February 1958), 1–3.]

D. H. Lehmer [*Proc. Symp. Appl. Math.* **10** (1960), 180–181] dường như là người đầu tiên công bố một thuật toán tìm kiếm nhị phân hoạt động được với mọi $N$. Bước tiếp theo được thực hiện bởi H. Bottenbruch [*JACM* **9** (1962), 214], người đã trình bày một biến thể thú vị của Thuật toán B giúp tránh phải kiểm tra riêng sự bằng nhau cho đến tận cuối cùng: Sử dụng
$$i \leftarrow \lceil(l + u)/2\rceil$$
thay vì $i \leftarrow \lfloor(l + u)/2\rfloor$ ở bước B2, ông đặt $l \leftarrow i$ bất cứ khi nào $K \ge K_i$; khi đó $u - l$ giảm xuống ở mỗi bước. Cuối cùng, khi $l = u$, ta có $K_l \le K < K_{l+1}$, và chúng ta có thể kiểm tra xem việc tìm kiếm có thành công hay không bằng cách thực hiện thêm một phép so sánh nữa. (Ông giả sử rằng $K \ge K_1$ lúc ban đầu.) Ý tưởng này làm tăng tốc vòng lặp trong cùng lên đôi chút trên nhiều máy tính, và cùng nguyên lý đó có thể được sử dụng với tất cả các thuật toán mà chúng ta đã thảo luận trong mục này; nhưng một phép tìm kiếm thành công sẽ đòi hỏi nhiều hơn khoảng một vòng lặp, tính trung bình, do công thức (2). Vì vòng lặp trong cùng chỉ được thực hiện khoảng $\lg N$ lần, sự đánh đổi này giữa một vòng lặp tăng thêm và một vòng lặp nhanh hơn không tiết kiệm được thời gian trừ phi $n$ cực kỳ lớn. (Xem bài tập 23.) Mặt khác, thuật toán của Bottenbruch sẽ tìm thấy lần xuất hiện tận cùng bên phải của một khóa cho trước khi bảng chứa các khóa trùng lặp, và tính chất này đôi khi khá quan trọng.

K. E. Iverson [*A Programming Language* (Wiley, 1962), 141] đã đưa ra thủ tục của Thuật toán B, nhưng không xét đến khả năng tìm kiếm không thành công. D. E. Knuth [*CACM* **6** (1963), 556–558] đã trình bày Thuật toán B như một ví dụ được dùng với một hệ thống vẽ lưu đồ tự động. Tìm kiếm nhị phân đều, Thuật toán C, đã được A. K. Chandra thuộc Đại học Stanford gợi ý cho tác giả vào năm 1971.

Tìm kiếm Fibonacci được phát minh bởi David E. Ferguson [*CACM* **3** (1960), 648]. Các cây nhị phân tương tự như cây Fibonacci đã xuất hiện trong công trình tiên phong của nhà toán học người Na Uy Axel Thue từ năm 1910 (xem bài tập 28). Một cây Fibonacci không gắn nhãn cũng đã được trưng bày như một điều kỳ thú trong ấn bản đầu tiên của cuốn sách đại chúng *Mathematical Snapshots* (New York: Stechert, 1938), trang 28, của Hugo Steinhaus; ông đã vẽ lộn ngược nó lại và làm cho nó trông giống như một cái cây thật, với các nhánh bên phải dài gấp đôi các nhánh bên trái sao cho tất cả các lá đều xuất hiện ở cùng một độ cao.

Tìm kiếm nội suy được đề xuất bởi W. W. Peterson [*IBM J. Res. & Devel.* **1** (1957), 131–132]. Một phân tích đúng đắn về dáng điệu trung bình của nó đã không được tìm ra cho đến tận nhiều năm sau đó (xem bài tập 22).

<!-- [Vol. 3 | Book Page 423 | PDF Page 434] -->

### BÀI TẬP

► **1.** [*21*] Chứng minh rằng nếu $u < l$ ở bước B2 của tìm kiếm nhị phân, thì ta có $u = l - 1$ và $K_u < K < K_l$. (Theo quy ước, giả sử rằng $K_0 = -\infty$ và $K_{N+1} = +\infty$, mặc dù những khóa nhân tạo này không bao giờ thực sự được thuật toán sử dụng nên chúng không cần có mặt trong bảng thực tế.)

► **2.** [*22*] Thuật toán B liệu có còn hoạt động đúng đắn khi $K$ có mặt trong bảng hay không nếu chúng ta (a) đổi bước B5 thành "$l \leftarrow i$" thay vì "$l \leftarrow i + 1$"? (b) đổi bước B4 thành "$u \leftarrow i$" thay vì "$u \leftarrow i - 1$"? (c) thực hiện cả hai thay đổi này?

**3.** [*15*] Phương pháp tìm kiếm nào tương ứng với cây ![Tree](../../assets/vol3/ex_06_2_1_03_tree.png) ?

Số phép so sánh trung bình được thực hiện trong một phép tìm kiếm thành công là bao nhiêu? Trong một phép tìm kiếm không thành công là bao nhiêu?

**4.** [*20*] Nếu một phép tìm kiếm sử dụng Chương trình 6.1S (tìm kiếm tuần tự) tốn đúng $638$ đơn vị thời gian, thì nó sẽ tốn bao lâu với Chương trình B (tìm kiếm nhị phân)?

**5.** [*M24*] Với những giá trị nào của $N$ thì Chương trình B thực sự *chậm hơn* so với tìm kiếm tuần tự (Chương trình $6.1\text{Q}'$) tính trung bình, giả sử rằng phép tìm kiếm thành công?

**6.** [*28*] (K. E. Iverson.) Bài tập 5 gợi ý rằng tốt nhất nên có một phương pháp lai (*hybrid*), chuyển từ tìm kiếm nhị phân sang tìm kiếm tuần tự khi khoảng còn lại có độ dài nhỏ hơn một giá trị được chọn khéo léo nào đó. Hãy viết một chương trình MIX hiệu quả cho một phép tìm kiếm như vậy và xác định giá trị chuyển đổi tốt nhất.

► **7.** [*M22*] Thuật toán U có còn hoạt động đúng đắn hay không nếu chúng ta thay đổi bước U1 sao cho
- **a)** cả $i$ và $m$ đều được đặt bằng $\lfloor N/2 \rfloor$?
- **b)** cả $i$ và $m$ đều được đặt bằng $\lceil N/2 \rceil$?
[*Gợi ý:* Giả sử bước đầu tiên là "Đặt $i \leftarrow 0$, $m \leftarrow N$ (hoặc $N + 1$), chuyển sang U4."]

**8.** [*M20*] Gọi $\delta_j = \text{DELTA}[j]$ là số gia thứ $j$ trong Thuật toán C, như được định nghĩa trong (6).
- **a)** Tổng $\sum_{j=0}^{\lfloor\lg N\rfloor + 2} \delta_j$ bằng bao nhiêu?
- **b)** Giá trị nhỏ nhất và giá trị lớn nhất của $i$ có thể xuất hiện ở bước C2 là bao nhiêu?

**9.** [*20*] Có giá trị nào của $N > 1$ mà tại đó Thuật toán B và C hoàn toàn tương đương, theo nghĩa là cả hai sẽ thực hiện cùng một dãy các phép so sánh đối với mọi đối số tìm kiếm hay không?

**10.** [*21*] Hãy giải thích cách viết một chương trình MIX cho Thuật toán C chứa xấp xỉ $7\lg N$ lệnh và có thời gian chạy vào khoảng $4.5\lg N$ đơn vị.

**11.** [*M26*] Tìm các công thức chính xác cho các giá trị trung bình của $C1$, $C2$, và $A$ trong phân tích tần suất của Chương trình C, như một hàm theo $N$ và $S$.

**12.** [*20*] Hãy vẽ cây tìm kiếm nhị phân tương ứng với phương pháp của Shar khi $N = 12$.

**13.** [*M24*] Lập bảng số phép so sánh trung bình được thực hiện bởi phương pháp của Shar, với $1 \le N \le 16$, xét cả tìm kiếm thành công lẫn tìm kiếm không thành công.

**14.** [*21*] Hãy giải thích cách mở rộng Thuật toán F để nó áp dụng được cho mọi $N \ge 1$.

**15.** [*M19*] Với những giá trị nào của $k$ thì cây Fibonacci bậc $k$ xác định một thủ tục tìm kiếm tối ưu, theo nghĩa là thực hiện ít phép so sánh nhất tính trung bình?

<!-- [Vol. 3 | Book Page 424 | PDF Page 435] -->

**16.** [*21*] Hình 9 hiển thị biểu đồ phả hệ của những chú thỏ trong bài toán thỏ gốc của Fibonacci (xem Mục 1.2.8). Có mối liên hệ đơn giản nào giữa biểu đồ này và cây Fibonacci được thảo luận trong bài hay không?

![Hình 9. Các cặp thỏ sinh sản theo quy tắc của Fibonacci.](../../assets/vol3/fig_06_09_fibonacci_rabbits.png)

**Hình 9.** Các cặp thỏ sinh sản theo quy tắc của Fibonacci.

**17.** [*M21*] Từ bài tập 1.2.8–34 (hoặc bài tập 5.4.2–10), chúng ta biết rằng mọi số nguyên dương $n$ đều có một biểu diễn duy nhất dưới dạng tổng của các số Fibonacci
$$n = F_{a_1} + F_{a_2} + \cdots + F_{a_r},$$
trong đó $r \ge 1$, $a_j \ge a_{j+1} + 2$ với $1 \le j < r$, và $a_r \ge 2$. Hãy chứng minh rằng trong cây Fibonacci bậc $k$, đường đi từ gốc tới nút $\textcircled{\scriptsize $n$}$ có độ dài $k + 1 - r - a_r$.

**18.** [*M30*] Tìm các công thức chính xác cho các giá trị trung bình của $C1$, $C2$, và $A$ trong phân tích tần suất của Chương trình F, như một hàm theo $k$, $F_k$, $F_{k+1}$, và $S$.

**19.** [*M42*] Thực hiện phân tích chi tiết về thời gian chạy trung bình của thuật toán được gợi ý ở bài tập 14.

**20.** [*M22*] Số phép so sánh cần thiết trong tìm kiếm nhị phân xấp xỉ bằng $\log_2 N$, và trong tìm kiếm Fibonacci nó vào khoảng $(\phi/\sqrt{5})\log_\phi N$. Mục đích của bài tập này là chỉ ra rằng những công thức đó là các trường hợp đặc biệt của một kết quả tổng quát hơn.

Cho $p$ và $q$ là hai số dương với $p + q = 1$. Xét một thuật toán tìm kiếm mà, khi cho một bảng gồm $N$ số theo thứ tự tăng dần, sẽ bắt đầu bằng cách so sánh đối số với khóa thứ $(pN)$, và lặp lại thủ tục này trên các khối nhỏ hơn. (Tìm kiếm nhị phân có $p = q = 1/2$; tìm kiếm Fibonacci có $p = 1/\phi$, $q = 1/\phi^2$.)

Nếu $C(N)$ ký hiệu số phép so sánh trung bình cần thiết để tìm kiếm trên một bảng kích thước $N$, thì nó thỏa mãn xấp xỉ các hệ thức
$$C(1) = 0; \qquad C(N) = 1 + pC(pN) + qC(qN) \quad \text{với } N > 1.$$
Điều này xảy ra bởi vì có xác suất $p$ (xấp xỉ) để phép tìm kiếm quy về phép tìm kiếm trên $pN$ phần tử, và xác suất $q$ để nó quy về phép tìm kiếm trên $qN$ phần tử, sau phép so sánh đầu tiên. Khi $N$ lớn, chúng ta có thể bỏ qua hiệu ứng bậc nhỏ gây ra bởi thực tế là $pN$ và $qN$ không hoàn toàn là các số nguyên.
- **a)** Chứng minh rằng $C(N) = \log_b N$ thỏa mãn chính xác các hệ thức này, với một cách chọn $b$ nhất định. Đối với tìm kiếm nhị phân và tìm kiếm Fibonacci, giá trị này của $b$ khớp với các công thức đã suy ra trước đó.
- **b)** Hãy xét lập luận sau đây: "Với xác suất $p$, kích thước của khoảng đang được quét trong thuật toán này được chia cho $1/p$; với xác suất $q$, kích thước khoảng được chia cho $1/q$. Do đó khoảng được chia cho $p \cdot (1/p) + q \cdot (1/q) = 2$ tính trung bình, nên thuật toán này tốt ngang hệt như tìm kiếm nhị phân, bất kể giá trị của $p$ và $q$." Có điều gì sai trong cách lập luận này không?

<!-- [Vol. 3 | Book Page 425 | PDF Page 436] -->

**21.** [*20*] Hãy vẽ cây nhị phân tương ứng với tìm kiếm nội suy khi $N = 10$.

**22.** [*M41*] (A. C. Yao và F. F. Yao.) Chứng minh rằng một cách phát biểu thích hợp của tìm kiếm nội suy đòi hỏi tiệm cận $\lg\lg N$ phép so sánh, tính trung bình, khi được áp dụng cho $N$ khóa ngẫu nhiên đều độc lập đã được sắp xếp. Hơn nữa, *tất cả* các thuật toán tìm kiếm trên những bảng như vậy đều phải thực hiện tiệm cận $\lg\lg N$ phép so sánh, tính trung bình.

► **23.** [*25*] Thuật toán tìm kiếm nhị phân của H. Bottenbruch, được nhắc tới ở cuối mục này, tránh việc kiểm tra sự bằng nhau cho đến tận cuối quá trình tìm kiếm. (Trong suốt thuật toán chúng ta biết rằng $K_l \le K < K_{u+1}$, và trường hợp bằng nhau không được xem xét cho đến khi $l = u$.) Một mẹo như vậy sẽ làm cho Chương trình B chạy nhanh hơn một chút đối với $N$ lớn, vì lệnh "`JE`" có thể được loại bỏ khỏi vòng lặp trong cùng. (Tuy nhiên, ý tưởng này sẽ không thực sự thiết thực vì $\lg N$ luôn khá nhỏ; chúng ta sẽ cần $N > 2^{66}$ để bù đắp cho phần công việc tăng thêm cần thiết trong một phép tìm kiếm thành công, bởi vì thời gian chạy $(18\lg N - 16)u$ của (5) được "giảm" xuống thành $(17.5\lg N + 17)u$!)

Hãy chứng minh rằng *mọi* thuật toán tìm kiếm tương ứng với một cây nhị phân đều có thể được điều chỉnh thành một thuật toán tìm kiếm sử dụng rẽ nhánh hai chiều ($<$ so với $\ge$) tại các nút trong của cây, thay cho rẽ nhánh ba chiều ($<$, $=$, hoặc $>$) được sử dụng trong thảo luận của bài. Nói riêng, hãy chỉ ra cách sửa đổi Thuật toán C theo hướng này.

► **24.** [*23*] Chúng ta đã thấy trong các Mục 2.3.4.5 và 5.2.3 rằng cây nhị phân hoàn chỉnh (*complete binary tree*) là một cách thuận tiện để biểu diễn một cây có độ dài đường đi tối thiểu trong các ô nhớ liên tiếp. Hãy thiết kế một phương pháp tìm kiếm hiệu quả dựa trên cách biểu diễn này. [*Gợi ý:* Liệu có thể sử dụng phép nhân với $2$ thay vì phép chia cho $2$ trong tìm kiếm nhị phân hay không?]

► **25.** [*M25*] Giả sử rằng một cây nhị phân có $a_k$ nút trong và $b_k$ nút ngoài ở mức $k$, với $k = 0, 1, \ldots.$ (Nút gốc ở mức không.) Như vậy trong Hình 8 ta có $(a_0, a_1, \ldots, a_5) = (1, 2, 4, 4, 1, 0)$ và $(b_0, b_1, \ldots, b_5) = (0, 0, 0, 4, 7, 2)$.
- **a)** Chứng minh rằng có một mối liên hệ đại số đơn giản giữa hai hàm sinh $A(z) = \sum_k a_k z^k$ và $B(z) = \sum_k b_k z^k$.
- **b)** Phân phối xác suất cho một phép tìm kiếm thành công trong một cây nhị phân có hàm sinh là $g(z) = zA(z)/N$, và đối với một phép tìm kiếm không thành công thì hàm sinh là $h(z) = B(z)/(N + 1)$. (Như vậy theo ký hiệu trong bài, ta có $C_N = \operatorname{mean}(g)$, $C'_N = \operatorname{mean}(h)$, và công thức (2) cho một hệ thức giữa các đại lượng này.) Hãy tìm một hệ thức giữa $\operatorname{var}(g)$ và $\operatorname{var}(h)$.

**26.** [*22*] Chứng minh rằng các cây Fibonacci có liên quan đến sắp xếp trộn đa pha trên ba băng từ.

**27.** [*M30*] (H. S. Stone và John Linn.) Xét một quá trình tìm kiếm sử dụng đồng thời $k$ bộ xử lý và chỉ dựa thuần túy vào các phép so sánh khóa. Như vậy tại mỗi bước của quá trình tìm kiếm, $k$ chỉ số $i_1, \ldots, i_k$ được chỉ định, và chúng ta thực hiện $k$ phép so sánh đồng thời; nếu $K = K_{i_j}$ với $j$ nào đó, phép tìm kiếm kết thúc thành công, ngược lại phép tìm kiếm tiến tới bước tiếp theo dựa trên $2^k$ kết quả khả dĩ $K < K_{i_j}$ hoặc $K > K_{i_j}$, với $1 \le j \le k$.

Hãy chứng minh rằng một quá trình như vậy luôn phải tốn ít nhất xấp xỉ $\log_{k+1} N$ bước tính trung bình, khi $N \to \infty$, giả sử rằng mỗi khóa của bảng đều có khả năng trở thành đối số tìm kiếm ngang nhau. (Do đó mức tăng tốc tiềm năng so với tìm kiếm nhị phân dùng $1$ bộ xử lý chỉ là hệ số $\lg(k + 1)$, chứ không phải hệ số $k$ như chúng ta có thể kỳ vọng. Theo nghĩa này, việc giao cho mỗi bộ xử lý một bài toán tìm kiếm độc lập khác nhau sẽ hiệu quả hơn so với việc bắt chúng hợp tác trên một phép tìm kiếm duy nhất.)

<!-- [Vol. 3 | Book Page 426 | PDF Page 437] -->

**28.** [*M23*] Định nghĩa *các cây Thue* $T_n$ thông qua các biểu thức đại số với một toán tử hai ngôi $*$ như sau: $T_0(x) = x * x$, $T_1(x) = x$, $T_{n+2}(x) = T_{n+1}(x) * T_n(x)$.
- **a)** Số lá của $T_n$ là số lần xuất hiện của $x$ khi $T_n(x)$ được viết tường minh đầy đủ. Hãy biểu diễn số này theo các số Fibonacci.
- **b)** Chứng minh rằng nếu toán tử hai ngôi $*$ thỏa mãn tiên đề
  $$\big((x * x) * x\big) * \big((x * x) * x\big) = x,$$
  thì $T_m\big(T_n(x)\big) = T_{m+n-1}(x)$ với mọi $m \ge 0$ và $n \ge 1$.

► **29.** [*22*] (Paul Feldman, 1975.) Thay vì giả sử rằng $K_1 < K_2 < \cdots < K_N$, hãy chỉ giả sử rằng $K_{p(1)} < K_{p(2)} < \cdots < K_{p(N)}$ trong đó hoán vị $p(1)p(2)\ldots p(N)$ là một phép đối hợp (*involution*), và $p(j) = j$ với mọi giá trị chẵn của $j$. Hãy chứng minh rằng chúng ta có thể định vị bất kỳ khóa cho trước $K$ nào, hoặc xác định rằng $K$ không có mặt, bằng cách thực hiện nhiều nhất là $2\lfloor\lg N\rfloor + 1$ phép so sánh.

**30.** [*27*] (*Mã hóa đối hợp — Involution coding.*) Sử dụng ý tưởng của bài tập trước, hãy tìm một cách sắp xếp $N$ khóa phân biệt sao cho thứ tự tương đối của chúng mã hóa ngầm định một mảng cho trước tùy ý gồm các số $t$-bit $x_1, x_2, \ldots, x_m$, khi $m \le N/4 + 1 - 2^t$. Với cách sắp xếp của bạn, phải có khả năng xác định $k$ bit đầu của $x_j$ bằng cách chỉ thực hiện $k$ phép so sánh, với bất kỳ $j$ cho trước nào, cũng như tra cứu một khóa tùy ý với $\le 2\lfloor\lg N\rfloor + 1$ phép so sánh. (Kết quả này được sử dụng trong các nghiên cứu lý thuyết về những cấu trúc dữ liệu đạt hiệu quả tiệm cận cả về thời gian lẫn không gian.)
