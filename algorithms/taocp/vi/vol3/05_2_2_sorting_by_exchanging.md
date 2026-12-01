<!-- [Vol. 3 | Book Page 105 | PDF Page 116] -->

### 5.2.2. Sắp xếp bằng cách đổi chỗ

Bây giờ chúng ta đến với họ thuật toán sắp xếp thứ hai được nhắc đến ở gần đầu Mục 5.2: các phương pháp "đổi chỗ" (exchange) hay "chuyển trí" (transposition), thực hiện việc đổi chỗ một cách có hệ thống các cặp phần tử nằm sai thứ tự cho đến khi không còn tồn tại những cặp như vậy nữa.

Quá trình chèn trực tiếp, Thuật toán 5.2.1S, có thể được xem như một phương pháp đổi chỗ: Chúng ta lấy mỗi bản ghi mới $R_j$ và về bản chất là đổi chỗ nó với các phần tử lân cận ở bên trái nó cho đến khi nó được chèn vào đúng vị trí. Như vậy việc phân loại các phương pháp sắp xếp thành các họ khác nhau như "chèn",

<!-- [Vol. 3 | Book Page 106 | PDF Page 117] -->

![Hình 14. Sắp xếp nổi bọt trong quá trình hoạt động.](../../assets/vol3/fig_5_2_2_14.png)

**Hình 14.** Sắp xếp nổi bọt trong quá trình hoạt động.

"đổi chỗ", "chọn", v.v., không phải lúc nào cũng rạch ròi. Trong mục này, chúng ta sẽ thảo luận bốn loại phương pháp sắp xếp mà việc đổi chỗ là đặc trưng nổi bật: *chọn đổi chỗ* (exchange selection, tức "sắp xếp nổi bọt"); *trộn đổi chỗ* (merge exchange, tức sắp xếp song song của Batcher); *phân hoạch đổi chỗ* (partition exchange, tức "quicksort" của Hoare); và *đổi chỗ theo cơ số* (radix exchange).

**Sắp xếp nổi bọt (The bubble sort).** Có lẽ cách hiển nhiên nhất để sắp xếp bằng các phép đổi chỗ là so sánh $K_1$ với $K_2$, đổi chỗ $R_1$ và $R_2$ nếu các khóa nằm sai thứ tự; sau đó làm tương tự cho các bản ghi $R_2$ và $R_3$, $R_3$ và $R_4$, v.v. Trong suốt dãy thao tác này, các bản ghi có khóa lớn có xu hướng di chuyển sang bên phải, và trên thực tế bản ghi có khóa lớn nhất sẽ di chuyển lên để trở thành $R_N$. Việc lặp lại quá trình này sẽ đưa các bản ghi thích hợp vào các vị trí $R_{N-1}$, $R_{N-2}$, v.v., sao cho tất cả các bản ghi rốt cuộc sẽ được sắp xếp.

Hình 14 cho thấy phương pháp sắp xếp này đang hoạt động trên mười sáu khóa $503\ 087\ 512\ \ldots\ 703$; sẽ rất thuận tiện nếu biểu diễn tệp các số theo chiều dọc thay vì chiều ngang, với $R_N$ ở trên đỉnh và $R_1$ ở dưới đáy. Phương pháp này được gọi là "sắp xếp nổi bọt" (bubble sorting) bởi vì các phần tử lớn "nổi lên" vị trí thích hợp của chúng, trái ngược với "sắp xếp chìm" (sinking sort, tức là chèn trực tiếp) trong đó các phần tử chìm xuống mức thích hợp. Sắp xếp nổi bọt còn được biết đến bởi những cái tên bình dị hơn như "chọn đổi chỗ" hay "lan truyền" (propagation).

Sau mỗi lượt duyệt qua tệp, không khó để thấy rằng tất cả các bản ghi nằm phía trên và bao gồm cả bản ghi cuối cùng được đổi chỗ đều phải nằm ở vị trí cuối cùng của chúng, nên

<!-- [Vol. 3 | Book Page 107 | PDF Page 118] -->

chúng không cần phải được xem xét ở các lượt tiếp theo nữa. Các đường kẻ ngang trong Hình 14 cho thấy tiến trình sắp xếp xét theo quan điểm này; hãy chú ý, chẳng hạn, có thêm năm phần tử được biết là đã nằm ở vị trí cuối cùng sau kết quả của Lượt 4. Ở lượt cuối cùng, không có phép đổi chỗ nào được thực hiện cả. Với những quan sát này, chúng ta đã sẵn sàng phát biểu thuật toán.

**Thuật toán B** (*Sắp xếp nổi bọt*). Các bản ghi $R_1, \dots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$.

- **B1.** [Khởi tạo $\text{BOUND}$.] Đặt $\text{BOUND} \leftarrow N$. ($\text{BOUND}$ là chỉ số cao nhất mà tại đó bản ghi chưa được biết là đã nằm ở vị trí cuối cùng của nó; như vậy chúng ta đang chỉ ra rằng chưa có gì được biết tại thời điểm này.)
- **B2.** [Lặp theo $j$.] Đặt $t \leftarrow 0$. Thực hiện bước B3 với $j = 1, 2, \dots, \text{BOUND} - 1$, rồi sau đó chuyển sang bước B4. (Nếu $\text{BOUND} = 1$, điều này có nghĩa là chuyển thẳng sang B4.)
- **B3.** [So sánh/đổi chỗ $R_j : R_{j+1}$.] Nếu $K_j > K_{j+1}$, đổi chỗ $R_j \leftrightarrow R_{j+1}$ và đặt $t \leftarrow j$.
- **B4.** [Có đổi chỗ nào không?] Nếu $t = 0$, kết thúc thuật toán. Ngược lại, đặt $\text{BOUND} \leftarrow t$ và quay lại bước B2. $\blacksquare$

![Hình 15. Lưu đồ cho sắp xếp nổi bọt.](../../assets/vol3/fig_5_2_2_15.png)

**Hình 15.** Lưu đồ cho sắp xếp nổi bọt.

**Chương trình B** (*Sắp xếp nổi bọt*). Cũng như trong các chương trình MIX trước của chương này, chúng ta giả sử rằng các phần tử cần sắp xếp nằm ở các ô nhớ từ $\text{INPUT}+1$ đến $\text{INPUT}+N$. $\text{rI1} \equiv t$; $\text{rI2} \equiv j$.

| Dòng | Loc | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N` | $1$ | **B1.** *Khởi tạo $\text{BOUND}$.* $t \leftarrow N$. |
| *02* | `1H` | `ST1` | `BOUND(1:2)` | $A$ | $\text{BOUND} \leftarrow t$. |
| *03* | | `ENT2` | `1` | $A$ | **B2.** *Lặp theo $j$.* $j \leftarrow 1$. |
| *04* | | `ENT1` | `0` | $A$ | $t \leftarrow 0$. |
| *05* | | `JMP` | `BOUND` | $A$ | Thoát nếu $j \ge \text{BOUND}$. |
| *06* | `3H` | `LDA` | `INPUT,2` | $C$ | **B3.** *So sánh/đổi chỗ $R_j : R_{j+1}$.* |
| *07* | | `CMPA` | `INPUT+1,2` | $C$ | |
| *08* | | `JLE` | `2F` | $C$ | Không đổi chỗ nếu $K_j \le K_{j+1}$. |
| *09* | | `LDX` | `INPUT+1,2` | $B$ | $R_{j+1}$ |
| *10* | | `STX` | `INPUT,2` | $B$ | $\quad \rightarrow R_j$. |
| *11* | | `STA` | `INPUT+1,2` | $B$ | $(R_j \text{ cũ}) \rightarrow R_{j+1}$. |
| *12* | | `ENT1` | `0,2` | $B$ | $t \leftarrow j$. |
| *13* | `2H` | `INC2` | `1` | $C$ | $j \leftarrow j + 1$. |
| *14* | `BOUND` | `ENTX` | `-*,2` | $A + C$ | $\text{rX} \leftarrow j - \text{BOUND}$. [Lệnh bị sửa đổi] |
| *15* | | `JXN` | `3B` | $A + C$ | Thực hiện bước B3 với $1 \le j < \text{BOUND}$. |
| *16* | `4H` | `J1P` | `1B` | $A$ | **B4.** *Có đổi chỗ nào không?* Tới B2 nếu $t > 0$. $\blacksquare$ |

<!-- [Vol. 3 | Book Page 108 | PDF Page 119] -->

**Phân tích sắp xếp nổi bọt.** Việc phân tích thời gian chạy của Thuật toán B rất giàu tính gợi mở. Ba đại lượng tham gia vào thời gian chạy: số lượt, $A$; số phép đổi chỗ, $B$; và số phép so sánh, $C$. Nếu các khóa đầu vào là phân biệt và theo thứ tự ngẫu nhiên, chúng ta có thể giả sử rằng chúng tạo thành một hoán vị ngẫu nhiên của $\{1, 2, \dots, n\}$. Ý tưởng về *bảng nghịch thế* (Mục 5.1.1) dẫn đến một cách dễ dàng để mô tả tác động của mỗi lượt trong sắp xếp nổi bọt.

**Định lý I.** *Giả sử $a_1\, a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$, và gọi $b_1\, b_2 \dots b_n$ là bảng nghịch thế tương ứng. Nếu một lượt của sắp xếp nổi bọt, Thuật toán B, biến đổi $a_1\, a_2 \dots a_n$ thành hoán vị $a'_1\, a'_2 \dots a'_n$, thì bảng nghịch thế tương ứng $b'_1\, b'_2 \dots b'_n$ thu được từ $b_1\, b_2 \dots b_n$ bằng cách giảm mỗi phần tử khác không đi $1$.*

*Chứng minh.* Nếu đứng trước $a_i$ có một phần tử lớn hơn, thì phần tử đứng trước lớn nhất sẽ được đổi chỗ với nó, nên $b_{a_i}$ giảm đi $1$. Nhưng nếu không có phần tử lớn hơn nào đứng trước $a_i$, thì nó không bao giờ được đổi chỗ với một phần tử lớn hơn, nên $b_{a_i}$ vẫn bằng $0$. $\blacksquare$

Như vậy chúng ta có thể thấy điều gì xảy ra trong quá trình sắp xếp nổi bọt bằng cách nghiên cứu dãy các bảng nghịch thế giữa các lượt. Ví dụ, các bảng nghịch thế liên tiếp tương ứng với Hình 14 là
$$
\begin{array}{r@{\quad}c}
& 3\ 1\ 8\ 3\ 4\ 5\ 0\ 4\ 0\ 3\ 2\ 2\ 3\ 2\ 1\ 0 \\
\text{Lượt 1} & \\[-4pt]
& 2\ 0\ 7\ 2\ 3\ 4\ 0\ 3\ 0\ 2\ 1\ 1\ 2\ 1\ 0\ 0 \\
\text{Lượt 2} & \\[-4pt]
& 1\ 0\ 6\ 1\ 2\ 3\ 0\ 2\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0 \\
\text{Lượt 3} & \\[-4pt]
& 0\ 0\ 5\ 0\ 1\ 2\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 0
\end{array}
\tag{1}
$$
v.v. Do đó, nếu $b_1\, b_2 \dots b_n$ là bảng nghịch thế của hoán vị đầu vào, chúng ta phải có
$$
\begin{aligned}
A &= 1 + \max\,(b_1, b_2, \dots, b_n), \tag{2} \\
B &= b_1 + b_2 + \cdots + b_n, \tag{3} \\
C &= c_1 + c_2 + \cdots + c_A, \tag{4}
\end{aligned}
$$
trong đó $c_j$ là giá trị của $\text{BOUND} - 1$ vào lúc bắt đầu lượt $j$. Biểu diễn theo bảng nghịch thế,
$$
c_j = \max\,\{b_i + i \mid b_i \ge j - 1\} - j \tag{5}
$$
(xem bài tập 5). Do đó trong ví dụ (1) chúng ta có $A = 9$, $B = 41$, $C = 15 + 14 + 13 + 12 + 7 + 5 + 4 + 3 + 2 = 75$. Tổng thời gian sắp xếp MIX cho Hình 14 là $960u$.

Phân phối của $B$ (tổng số nghịch thế trong một hoán vị ngẫu nhiên) đến nay đã rất quen thuộc với chúng ta; vì vậy chúng ta chỉ còn phải phân tích $A$ và $C$.

Xác suất để $A \le k$ bằng $1/n!$ nhân với số lượng bảng nghịch thế không có thành phần nào $\ge k$, cụ thể là $k^{n-k}k!$, khi $1 \le k \le n$. Do đó xác suất để đòi hỏi đúng $k$ lượt là
$$
A_k = \frac{1}{n!}\bigl(k^{n-k}k! - (k - 1)^{n-k+1}(k - 1)!\bigr). \tag{6}
$$

<!-- [Vol. 3 | Book Page 109 | PDF Page 120] -->

Giá trị trung bình $\sum k A_k$ lúc này có thể tính được; lấy tổng từng phần, nó bằng
$$
A_{\text{ave}} = n + 1 - \sum_{k=0}^n \frac{k^{n-k}k!}{n!} = n + 1 - P(n), \tag{7}
$$
trong đó $P(n)$ là hàm mà giá trị tiệm cận của nó đã được tìm thấy là bằng $\sqrt{\pi n/2} - \frac{2}{3} + O(1/\sqrt{n})$ trong Phương trình 1.2.11.3–(24). Công thức (7) đã được E. H. Friend phát biểu không chứng minh trong *JACM* **3** (1956), 150; một phép chứng minh đã được Howard B. Demuth đưa ra [Luận án Tiến sĩ (Đại học Stanford, tháng 10 năm 1956), 64–68]. Về độ lệch chuẩn của $A$, xem bài tập 7.

Tổng số phép so sánh, $C$, hơi khó xử lý hơn một chút, và chúng ta sẽ chỉ xét $C_{\text{ave}}$. Với $n$ cố định, gọi $f_j(k)$ là số lượng bảng nghịch thế $b_1 \dots b_n$ sao cho với $1 \le i \le n$ chúng ta có hoặc $b_i < j - 1$ hoặc $b_i + i - j \le k$; khi đó
$$
f_j(k) = (j + k)!\,(j - 1)^{n-j-k}, \qquad \text{với } 0 \le k \le n - j. \tag{8}
$$
(Xem bài tập 8.) Giá trị trung bình của $c_j$ trong (5) là $\bigl(\sum k(f_j(k) - f_j(k - 1))\bigr)/n!$; lấy tổng từng phần rồi sau đó lấy tổng theo $j$ dẫn đến công thức
$$
C_{\text{ave}} = \binom{n + 1}{2} - \frac{1}{n!} \sum_{\substack{1 \le j \le n \\ 0 \le k \le n - j}} f_j(k) = \binom{n + 1}{2} - \frac{1}{n!} \sum_{0 \le r < s \le n} s!\, r^{n-s}. \tag{9}
$$
Ở đây giá trị tiệm cận không dễ xác định, và chúng ta sẽ quay lại với nó vào cuối mục này.

Để tóm tắt phân tích của chúng ta về sắp xếp nổi bọt, các công thức được suy ra ở trên và ở dưới có thể được viết như sau:
$$
\begin{aligned}
A &= \bigl(\min 1,\ \text{ave } N - \sqrt{\pi N/2} + O(1),\ \max N\bigr); \tag{10} \\
B &= \bigl(\min 0,\ \text{ave } \tfrac{1}{4}(N^2 - N),\ \max \tfrac{1}{2}(N^2 - N)\bigr); \tag{11} \\
C &= \bigl(\min N - 1,\ \text{ave } \tfrac{1}{2}\bigl(N^2 - N \ln N - (\gamma + \ln 2 - 1)N\bigr) + O(\sqrt{N}), \\
&\qquad\qquad\qquad\qquad \max \tfrac{1}{2}(N^2 - N)\bigr). \tag{12}
\end{aligned}
$$
Trong mỗi trường hợp, giá trị nhỏ nhất xảy ra khi đầu vào đã có sẵn thứ tự, và giá trị lớn nhất xảy ra khi nó theo thứ tự ngược lại; vì vậy thời gian chạy MIX là $8A + 7B + 8C + 1 = \bigl(\min 8N + 1,\ \text{ave } 5.75N^2 + O(N \log N),\ \max 7.5N^2 + 0.5N + 1\bigr)$.

**Các tinh chỉnh của sắp xếp nổi bọt.** Chúng ta đã tốn khá nhiều công sức để phân tích sắp xếp nổi bọt; và mặc dù các kỹ thuật được sử dụng trong các phép tính rất giàu tính gợi mở, các kết quả thu được lại gây thất vọng bởi vì chúng cho ta biết rằng sắp xếp nổi bọt thực sự chẳng tốt chút nào. So với chèn trực tiếp (Thuật toán 5.2.1S), sắp xếp nổi bọt đòi hỏi một chương trình phức tạp hơn và mất thời gian dài hơn gấp đôi!

Một số nhược điểm của sắp xếp nổi bọt rất dễ nhận ra. Ví dụ, trong Hình 14, phép so sánh đầu tiên ở Lượt 4 là dư thừa, cũng như hai phép so sánh đầu tiên ở Lượt 5 và ba phép so sánh đầu tiên ở các Lượt 6 và 7. Hãy chú ý thêm rằng các phần tử không bao giờ có thể di chuyển sang trái nhiều hơn một bước trên mỗi lượt; vì vậy nếu phần tử nhỏ nhất tình cờ nằm ở ngoài cùng bên phải lúc ban đầu thì chúng ta buộc phải thực hiện số lượng phép so sánh

<!-- [Vol. 3 | Book Page 110 | PDF Page 121] -->

![Hình 16. Sắp xếp lắc cocktail.](../../assets/vol3/fig_5_2_2_16.png)

**Hình 16.** Sắp xếp lắc cocktail [sic].

tối đa. Điều này gợi ý phương pháp "sắp xếp lắc cocktail" (cocktail-shaker sort), trong đó các lượt xen kẽ nhau đi theo hai hướng ngược nhau (xem Hình 16). Số lượng phép so sánh trung bình giảm đi đôi chút nhờ cách tiếp cận này. K. E. Iverson [*A Programming Language* (Wiley, 1962), 218–219] đã đưa ra một quan sát thú vị về vấn đề này: Nếu $j$ là một chỉ số sao cho $R_j$ và $R_{j+1}$ không bị đổi chỗ với nhau trong hai lượt liên tiếp theo hai hướng ngược nhau, thì $R_j$ và $R_{j+1}$ chắc chắn phải nằm ở vị trí cuối cùng của chúng, và chúng không cần tham gia vào bất kỳ phép so sánh nào tiếp theo nữa. Ví dụ, duyệt $4\ 3\ 2\ 1\ 8\ 6\ 9\ 7\ 5$ từ trái sang phải cho kết quả $3\ 2\ 1\ 4\ 6\ 8\ 7\ 5\ 9$; không có phép đổi chỗ nào xảy ra giữa $R_4$ và $R_5$. Khi chúng ta duyệt hoán vị sau từ phải sang trái, ta thấy $R_4$ vẫn nhỏ hơn $R_5$ (mới), nên chúng ta có thể kết luận ngay lập tức rằng $R_4$ và $R_5$ không cần tham gia vào bất kỳ phép so sánh nào nữa.

Nhưng không có tinh chỉnh nào trong số này dẫn đến một thuật toán tốt hơn chèn trực tiếp; mà chúng ta đã biết rằng chèn trực tiếp không thích hợp cho $N$ lớn. Một ý tưởng khác là loại bỏ phần lớn các phép đổi chỗ; vì hầu hết các phần tử chỉ đơn giản dịch sang trái một bước trong một phép đổi chỗ, chúng ta có thể đạt được cùng hiệu ứng đó bằng cách nhìn nhận mảng theo cách khác đi, dịch chuyển gốc đánh chỉ số! Nhưng thuật toán thu được chẳng tốt hơn *chọn* trực tiếp (straight selection), Thuật toán 5.2.3S, mà chúng ta sẽ nghiên cứu sau.

Tóm lại, sắp xếp nổi bọt dường như chẳng có điểm gì đáng để khuyến nghị cả, ngoại trừ một cái tên bắt tai và sự kiện là nó dẫn đến một số bài toán lý thuyết thú vị.

**Phương pháp song song của Batcher.** Nếu chúng ta muốn có một thuật toán đổi chỗ có thời gian chạy nhanh hơn bậc $N^2$, chúng ta cần chọn một số cặp khóa *không kề nhau* $(K_i, K_j)$ để so sánh; nếu không chúng ta sẽ cần số phép đổi chỗ bằng đúng

<!-- [Vol. 3 | Book Page 111 | PDF Page 122] -->

số nghịch thế của hoán vị ban đầu, mà số lượng nghịch thế trung bình là $\frac{1}{4}(N^2 - N)$. Một cách tài tình để lập trình một dãy các phép so sánh nhằm tìm kiếm các phép đổi chỗ tiềm năng đã được K. E. Batcher khám phá vào năm 1964 [xem *Proc. AFIPS Spring Joint Computer Conference* **32** (1968), 307–314]. Phương pháp của ông hoàn toàn không hiển nhiên chút nào; trên thực tế, cần một phép chứng minh khá tinh vi chỉ để chỉ ra rằng nó đúng đắn, bởi vì có tương đối ít phép so sánh được thực hiện. Chúng ta sẽ thảo luận hai phép chứng minh, một trong mục này và một trong Mục 5.3.4.

![Hình 17. Thuật toán M.](../../assets/vol3/fig_5_2_2_17.png)

**Hình 17.** Thuật toán M.

Lược đồ sắp xếp của Batcher tương tự như sắp xếp Shell, nhưng các phép so sánh được thực hiện theo một cách mới lạ sao cho không cần phải lan truyền các phép đổi chỗ. Chẳng hạn, chúng ta có thể so sánh Bảng 1 (ở trang bên) với Bảng 5.2.1–3; phương pháp của Batcher đạt được hiệu ứng của sắp xếp bước $8$, sắp xếp bước $4$, sắp xếp bước $2$, và sắp xếp bước $1$, nhưng các phép so sánh không gối lên nhau. Vì thuật toán của Batcher về bản chất trộn các cặp dãy con đã được sắp xếp, nó có thể được gọi là "sắp xếp trộn đổi chỗ" (merge exchange sort).

**Thuật toán M** (*Trộn đổi chỗ*). Các bản ghi $R_1, \dots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$. Chúng ta giả sử rằng $N \ge 2$.

- **M1.** [Khởi tạo $p$.] Đặt $p \leftarrow 2^{t-1}$, trong đó $t = \lceil \lg N \rceil$ là số nguyên nhỏ nhất sao cho $2^t \ge N$. (Các bước từ M2 đến M5 sẽ được thực hiện với $p = 2^{t-1}, 2^{t-2}, \dots, 1$.)
- **M2.** [Khởi tạo $q$, $r$, $d$.] Đặt $q \leftarrow 2^{t-1}$, $r \leftarrow 0$, $d \leftarrow p$.
- **M3.** [Lặp theo $i$.] Với mọi $i$ sao cho $0 \le i < N - d$ và $i \wedge p = r$, thực hiện bước M4. Sau đó chuyển sang bước M5. (Ở đây $i \wedge p$ có nghĩa là phép "và theo từng bit" (bitwise and) trên biểu diễn nhị phân của $i$ và $p$; mỗi bit của kết quả đều bằng không ngoại trừ những nơi mà cả $i$ lẫn $p$ đều có bit $1$ ở các vị trí tương ứng. Như vậy $13 \wedge 21 = (1101)_2 \wedge (10101)_2 = (00101)_2 = 5$. Tại thời điểm này, $d$ là một bội số lẻ của $p$, và $p$ là một lũy thừa của $2$, sao cho $i \wedge p \ne (i + d) \wedge p$; từ đó suy ra các hành động của bước M4 có thể được thực hiện cho mọi $i$ liên quan theo bất kỳ thứ tự nào, thậm chí đồng thời.)
- **M4.** [So sánh/đổi chỗ $R_{i+1} : R_{i+d+1}$.] Nếu $K_{i+1} > K_{i+d+1}$, đổi chỗ hai bản ghi $R_{i+1} \leftrightarrow R_{i+d+1}$.
- **M5.** [Lặp theo $q$.] Nếu $q \ne p$, đặt $d \leftarrow q - p$, $q \leftarrow q/2$, $r \leftarrow p$, và quay lại M3.
- **M6.** [Lặp theo $p$.] (Tại thời điểm này hoán vị $K_1\, K_2 \dots K_N$ đã có thứ tự bước $p$.) Đặt $p \leftarrow \lfloor p/2 \rfloor$. Nếu $p > 0$, quay lại M2. $\blacksquare$

<!-- [Vol. 3 | Book Page 112 | PDF Page 123] -->

**Bảng 1**
SẮP XẾP TRỘN-ĐỔI CHỖ (PHƯƠNG PHÁP CỦA BATCHER)

![Bảng 1. Sắp xếp Trộn-Đổi chỗ (Phương pháp của Batcher)](../../assets/vol3/table_5_2_2_1.png)

$$
\begin{array}{cccc@{\quad}cccccccccccccccc}
p & q & r & d & \\
& & & & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 \\
8 & 8 & 0 & 8 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 765 & 275 & 653 & 426 & 512 & 509 & 908 & 677 & 897 & 703 \\
4 & 8 & 0 & 4 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 765 & 275 & 653 & 426 & 512 & 509 & 908 & 677 & 897 & 703 \\
4 & 4 & 4 & 4 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 512 & 275 & 653 & 426 & 765 & 509 & 908 & 677 & 897 & 703 \\
2 & 8 & 0 & 2 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
2 & 4 & 2 & 6 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
2 & 2 & 2 & 2 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
1 & 8 & 0 & 1 \\
& & & & 061 & 154 & 087 & 503 & 170 & 512 & 275 & 612 & 426 & 653 & 509 & 765 & 677 & 897 & 703 & 908 \\
1 & 4 & 1 & 7 \\
& & & & 061 & 154 & 087 & 503 & 170 & 512 & 275 & 612 & 426 & 653 & 509 & 765 & 677 & 897 & 703 & 908 \\
1 & 2 & 1 & 3 \\
& & & & 061 & 154 & 087 & 275 & 170 & 426 & 503 & 509 & 512 & 653 & 612 & 703 & 677 & 897 & 765 & 908 \\
1 & 1 & 1 & 1 \\
& & & & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908
\end{array}
$$

Bảng 1 minh họa phương pháp này với $N = 16$. Hãy chú ý rằng thuật toán sắp xếp $N$ phần tử về bản chất bằng cách sắp xếp $R_1, R_3, R_5, \dots$ và $R_2, R_4, R_6, \dots$ một cách độc lập; sau đó chúng ta thực hiện các bước từ M2 đến M5 với $p = 1$, nhằm trộn hai dãy đã sắp xếp lại với nhau.

Để chứng minh rằng dãy phép so sánh/đổi chỗ kỳ diệu được chỉ định trong Thuật toán M thực sự sẽ sắp xếp mọi tệp đầu vào khả dĩ $R_1\, R_2 \dots R_N$, chúng ta chỉ cần chỉ ra rằng các bước từ M2 đến M5 sẽ trộn mọi tệp có thứ tự bước $2$ là $R_1\, R_2 \dots R_N$ khi $p = 1$. Vì mục đích này, chúng ta có thể sử dụng phương pháp đường đi trên lưới của Mục 5.2.1 (xem Hình 11 ở trang 87); mỗi hoán vị có thứ tự bước $2$ của $\{1, 2, \dots, N\}$ tương ứng duy nhất với một đường đi từ $(0, 0)$ đến $(\lceil N/2 \rceil, \lfloor N/2 \rfloor)$ trên một sơ đồ lưới. Hình 18(a) cho thấy một ví dụ với $N = 16$, tương ứng với hoán vị $1\ 3\ 2\ 4\ 10\ 5\ 11\ 6\ 13\ 7\ 14\ 8\ 15\ 9\ 16\ 12$. Khi chúng ta thực hiện bước M3 với $p = 1$, $q = 2^{t-1}$, $r = 0$, $d = 1$, hiệu ứng đạt được là so sánh (và có thể đổi chỗ) $R_1 : R_2$, $R_3 : R_4$, v.v. Thao tác này tương ứng với một phép biến đổi đơn giản của đường đi trên lưới, "gấp" (folding) nó qua đường chéo nếu cần sao cho nó không bao giờ đi lên phía trên đường chéo. (Xem Hình 18(b) và phép chứng minh trong bài tập 10.) Các

<!-- [Vol. 3 | Book Page 113 | PDF Page 124] -->

lần lặp tiếp theo của bước M3 có $p = r = 1$, và $d = 2^{t-1} - 1, 2^{t-2} - 1, \dots, 1$; hiệu ứng của chúng là so sánh/đổi chỗ $R_2 : R_{2+d}$, $R_4 : R_{4+d}$, v.v., và một lần nữa lại có một cách giải thích đơn giản trên lưới: Đường đi được "gấp" qua một đường thẳng nằm thấp hơn đường chéo $\frac{1}{2}(d + 1)$ đơn vị. Xem Hình 18(c) và (d); cuối cùng chúng ta đi tới đường đi trong Hình 18(e), tương ứng với một hoán vị đã được sắp xếp hoàn toàn. Điều này hoàn tất một "chứng minh hình học" rằng thuật toán của Batcher là đúng đắn; chúng ta có thể gọi nó là sắp xếp bằng cách gấp!

![Hình 18. Một cách giải thích hình học cho phương pháp của Batcher, N = 16.](../../assets/vol3/fig_5_2_2_18.png)

**Hình 18.** Một cách giải thích hình học cho phương pháp của Batcher, $N = 16$.

Một chương trình MIX cho Thuật toán M xuất hiện trong bài tập 12. Đáng tiếc là khối lượng thao tác quản lý cần thiết để điều khiển dãy các phép so sánh lại khá lớn, nên chương trình kém hiệu quả hơn so với các phương pháp khác mà chúng ta đã thấy. Nhưng nó có một đặc điểm bù đắp quan trọng: Tất cả các phép so sánh/đổi chỗ được chỉ định bởi một lần lặp cho trước của bước M3 đều có thể được thực hiện *đồng thời*, trên các máy tính hoặc mạng cho phép tính toán song song. Với các thao tác song song như vậy, việc sắp xếp được hoàn tất trong $\frac{1}{2}\lceil \lg N \rceil(\lceil \lg N \rceil + 1)$ bước, và tốc độ này nhanh ngang ngửa bất kỳ phương pháp tổng quát nào được biết. *Ví dụ, $1024$ phần tử có thể được sắp xếp chỉ trong $55$ bước song song bằng phương pháp của Batcher.* Đối thủ cạnh tranh gần nhất là phương pháp của Pratt (xem bài tập 5.2.1–30), sử dụng hoặc $40$ hoặc $73$ bước, tùy thuộc vào cách chúng ta đếm; nếu chúng ta sẵn lòng cho phép các phép so sánh gối lên nhau miễn là không cần thực hiện các phép đổi chỗ gối lên nhau, phương pháp của Pratt chỉ đòi hỏi $40$ chu kỳ so sánh/đổi chỗ để sắp xếp $1024$ phần tử. Để xem thêm các nhận xét khác, hãy xem Mục 5.3.4.

**Sắp xếp nhanh (Quicksort).** Dãy các phép so sánh trong phương pháp của Batcher được định trước; chúng ta so sánh cùng các cặp khóa đó mỗi lần, bất kể chúng ta có thể đã biết được điều gì về tệp từ các phép so sánh trước đó. Điều tương tự phần lớn cũng đúng với sắp xếp nổi bọt, mặc dù Thuật toán B có tận dụng một cách hạn chế kiến thức trước đó nhằm giảm bớt công việc ở đầu bên phải của tệp. Bây giờ chúng ta hãy chuyển sang một chiến lược hoàn toàn khác, sử dụng kết quả của mỗi phép so sánh để quyết định xem những khóa nào sẽ được so sánh tiếp theo. Một chiến lược như vậy không thích hợp cho tính toán song song, nhưng trên các máy tính làm việc tuần tự thì nó có thể mang lại hiệu quả rất cao.

Ý tưởng cơ bản của phương pháp sau đây là lấy một bản ghi, chẳng hạn $R_1$, và di chuyển nó đến vị trí cuối cùng mà nó cần chiếm giữ trong tệp đã sắp xếp, chẳng hạn vị trí $s$. Trong khi xác định vị trí cuối cùng này, chúng ta cũng sẽ sắp xếp lại các bản ghi khác sao cho sẽ không có bản ghi nào có khóa lớn hơn nằm ở bên trái vị trí $s$, và không có bản ghi nào có khóa nhỏ hơn nằm ở bên phải. Như vậy tệp sẽ được phân hoạch theo cách sao cho

<!-- [Vol. 3 | Book Page 114 | PDF Page 125] -->

bài toán sắp xếp ban đầu được quy về hai bài toán đơn giản hơn, cụ thể là sắp xếp $R_1 \dots R_{s-1}$ và (một cách độc lập) sắp xếp $R_{s+1} \dots R_N$. Chúng ta có thể áp dụng cùng kỹ thuật đó cho từng tệp con này, cho đến khi công việc hoàn tất.

Có một số cách để đạt được sự phân hoạch như vậy thành hai tệp con bên trái và bên phải; lược đồ sau đây của R. Sedgewick dường như là tốt nhất, vì những lý do sẽ trở nên rõ ràng hơn khi chúng ta phân tích thuật toán: Duy trì hai con trỏ, $i$ và $j$, với $i = 2$ và $j = N$ lúc ban đầu. Nếu $R_i$ rốt cuộc cần thuộc về tệp con bên trái sau khi phân hoạch (chúng ta có thể biết điều này bằng cách so sánh $K_i$ với $K_1$), hãy tăng $i$ thêm $1$, và tiếp tục cho đến khi gặp một bản ghi $R_i$ thuộc về tệp con bên phải. Tương tự, giảm $j$ đi $1$ cho đến khi gặp một bản ghi $R_j$ thuộc về tệp con bên trái. Nếu $i < j$, đổi chỗ $R_i$ với $R_j$; sau đó tiến lên xử lý các bản ghi tiếp theo theo cùng cách đó, "đốt nến từ cả hai đầu" cho đến khi $i \ge j$. Việc phân hoạch cuối cùng được hoàn tất bằng cách đổi chỗ $R_j$ với $R_1$. Ví dụ, hãy xét những gì xảy ra với tệp mười sáu số của chúng ta:
$$
\begin{array}{l@{\quad}r@{}c@{}l}
& & \underset{\downarrow}{i}\phantom{\ 512\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ 154\ 509\ 612\ 677\ 765\ } \underset{\downarrow}{j} & \\
\text{Tệp ban đầu:} & [503\ & \mathbf{087}\ 512\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ 154\ 509\ 612\ 677\ 765\ \mathbf{703} & ] \\
\text{Đổi chỗ lần 1:} & 503\ & 087\ \mathbf{512}\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ \mathbf{154}\ 509\ 612\ 677\ 765\ 703 & \\
\text{Đổi chỗ lần 2:} & 503\ & 087\ 154\ 061\ \mathbf{908}\ 170\ 897\ 275\ 653\ \mathbf{426}\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{Đổi chỗ lần 3:} & 503\ & 087\ 154\ 061\ 426\ 170\ \mathbf{897}\ \mathbf{275}\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{Con trỏ giao nhau:} & 503\ & 087\ 154\ 061\ 426\ 170\ \mathbf{275}\ \mathbf{897}\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{Tệp đã phân hoạch:} & [275\ & 087\ 154\ 061\ 426\ 170]\mathbf{503}[897\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & ] \\
& & \phantom{087\ 154\ 061\ 426\ 170]}\overset{\uparrow}{j}\phantom{03[}\overset{\uparrow}{i}\phantom{97\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703} &
\end{array}
$$
(Để chỉ ra các vị trí của $i$ và $j$, các khóa $K_i$ và $K_j$ được hiển thị ở đây bằng chữ **in đậm**.)

Bảng 2 cho thấy tệp ví dụ của chúng ta được sắp xếp hoàn toàn bằng cách tiếp cận này như thế nào, qua $11$ giai đoạn. Các dấu ngoặc vuông chỉ ra các tệp con vẫn cần được sắp xếp; các dấu ngoặc vuông kép xác định tệp con đang được quan tâm hiện tại. Bên trong máy tính, tệp con hiện tại có thể được biểu diễn bởi các giá trị biên $(l, r)$, và các tệp con khác bởi một ngăn xếp gồm các cặp $(l_k, r_k)$ bổ sung. Mỗi khi một tệp được chia nhỏ, chúng ta đưa tệp con *dài hơn* vào ngăn xếp và bắt đầu làm việc trên tệp con ngắn hơn, cho đến khi chúng ta chạm tới các tệp ngắn tầm thường; chiến lược này đảm bảo rằng ngăn xếp sẽ không bao giờ chứa nhiều hơn $\lg N$ phần tử (xem bài tập 20).

Thủ tục sắp xếp vừa mô tả có thể được gọi là *sắp xếp phân hoạch-đổi chỗ* (partition-exchange sorting); nó là của C. A. R. Hoare, người có bài báo thú vị [*Comp. J.* **5** (1962), 10–15] chứa một trong những trình bày toàn diện nhất về một phương pháp sắp xếp từng được công bố. Hoare đặt tên cho phương pháp của mình là "quicksort" (sắp xếp nhanh), và cái tên đó không hề quá lời chút nào, bởi vì các vòng lặp trong của phép tính chạy cực kỳ nhanh trên hầu hết các máy tính. Tất cả các phép so sánh trong một giai đoạn cho trước đều được thực hiện với cùng một khóa, nên khóa này có thể được giữ trong một thanh ghi. Chỉ có một chỉ số duy nhất cần được thay đổi giữa các phép so sánh. Hơn nữa, khối lượng di chuyển dữ liệu

<!-- [Vol. 3 | Book Page 115 | PDF Page 126] -->

**Bảng 2**
SẮP XẾP NHANH (QUICKSORTING)

$$
\begin{array}{l@{\quad}c@{\quad}c}
& (l, r) & \text{Ngăn xếp} \\
\hline
\rule{0pt}{12pt}[\![503\ \ 087\ \ 512\ \ 061\ \ 908\ \ 170\ \ 897\ \ 275\ \ 653\ \ 426\ \ 154\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703]\!] & (1, 16) & - \\
[\![275\ \ 087\ \ 154\ \ 061\ \ 426\ \ 170]\!]\ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 6) & (8, 16) \\
[\![170\ \ 087\ \ 154\ \ 061]\!]\ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 4) & (8, 16) \\
[\![061\ \ 087\ \ 154]\!]\ 170\ \ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 3) & (8, 16) \\
\phantom{[\![}061\ [\![087\ \ 154]\!]\ 170\ \ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (2, 3) & (8, 16) \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703]\!] & (8, 16) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![765\ \ 653\ \ 703\ \ 512\ \ 509\ \ 612\ \ 677]\!]\ 897\ \ 908 & (8, 14) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![677\ \ 653\ \ 703\ \ 512\ \ 509\ \ 612]\!]\ 765\ \ 897\ \ 908 & (8, 13) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![509\ \ 653\ \ 612\ \ 512]\!]\ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (8, 11) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ [\![653\ \ 612\ \ 512]\!]\ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (9, 11) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ [\![512\ \ 612]\!]\ 653\ \ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (9, 10) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ \ 512\ \ 612\ \ 653\ \ 677\ \ 703\ \ 765\ \ 897\ \ 908 & - & - \\
\hline
\end{array}
$$

là khá hợp lý; phép tính trong Bảng 2, chẳng hạn, chỉ thực hiện $17$ phép đổi chỗ.

Các thao tác quản lý cần thiết để điều khiển $i$, $j$, và ngăn xếp không khó, nhưng nó làm cho thủ tục phân hoạch của quicksort thích hợp nhất đối với $N$ khá lớn. Do đó thuật toán sau đây sử dụng một chiến lược khác sau khi các tệp con đã trở nên ngắn.

**Thuật toán Q** (*Quicksort*). Các bản ghi $R_1, \dots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$. Một ngăn xếp phụ có tối đa $\lfloor \lg N \rfloor$ phần tử là cần thiết để lưu trữ tạm thời. Thuật toán này tuân theo thủ tục phân hoạch quicksort được mô tả trong văn bản ở trên, với những sửa đổi nhỏ để tăng thêm hiệu quả:

- **a)** Chúng ta giả sử có sự hiện diện của các khóa giả $K_0 = -\infty$ và $K_{N+1} = +\infty$ sao cho
$$
K_0 \le K_i \le K_{N+1} \qquad \text{với } 1 \le i \le N. \tag{13}
$$
(Cho phép dấu bằng xảy ra.)
- **b)** Các tệp con có từ $M$ phần tử trở xuống được giữ nguyên chưa sắp xếp cho đến tận cuối cùng của thủ tục; khi đó một lượt chèn trực tiếp duy nhất được sử dụng để tạo ra thứ tự cuối cùng. Ở đây $M \ge 1$ là một tham số cần được chọn như mô tả trong văn bản bên dưới. (Ý tưởng này, của R. Sedgewick, tiết kiệm một phần chi phí phụ sẽ phát sinh nếu chúng ta áp dụng trực tiếp phép chèn trực tiếp cho từng tệp con nhỏ, trừ khi tính cục bộ của tham chiếu bộ nhớ là yếu tố đáng kể.)
- **c)** Các bản ghi có khóa bằng nhau vẫn được đổi chỗ, mặc dù về mặt chặt chẽ thì không nhất thiết phải làm vậy. (Ý tưởng này, của R. C. Singleton, giữ cho các vòng lặp trong chạy nhanh và giúp chia các tệp con thành hai nửa gần bằng nhau khi có mặt các phần tử bằng nhau; xem bài tập 18.)

- **Q1.** [Khởi tạo.] Nếu $N \le M$, chuyển sang bước Q9. Ngược lại, đặt ngăn xếp thành rỗng, và đặt $l \leftarrow 1$, $r \leftarrow N$.

<!-- [Vol. 3 | Book Page 116 | PDF Page 127] -->

![Hình 19. Sắp xếp phân hoạch-đổi chỗ (quicksort).](../../assets/vol3/fig_5_2_2_19.png)

**Hình 19.** Sắp xếp phân hoạch-đổi chỗ (quicksort).

- **Q2.** [Bắt đầu giai đoạn mới.] (Bây giờ chúng ta muốn sắp xếp tệp con $R_l \dots R_r$; từ bản chất của thuật toán, chúng ta có $r \ge l + M$, và $K_{l-1} \le K_i \le K_{r+1}$ với $l \le i \le r$.) Đặt $i \leftarrow l$, $j \leftarrow r + 1$; và đặt $K \leftarrow K_l$. (Phần văn bản bên dưới thảo luận các lựa chọn thay thế cho $K$ có thể tốt hơn.)
- **Q3.** [So sánh $K_i : K$.] (Tại thời điểm này tệp đã được sắp xếp lại sao cho
$$
K_k \le K \quad \text{với } l - 1 \le k \le i, \qquad K \le K_k \quad \text{với } j \le k \le r + 1; \tag{14}
$$
và $l \le i < j$.) Tăng $i$ thêm $1$; sau đó nếu $K_i < K$, lặp lại bước này. (Vì $K_j \ge K$, quá trình lặp chắc chắn phải kết thúc với $i \le j$.)
- **Q4.** [So sánh $K : K_j$.] Giảm $j$ đi $1$; sau đó nếu $K < K_j$, lặp lại bước này. (Vì $K \ge K_{i-1}$, quá trình lặp chắc chắn phải kết thúc với $j \ge i - 1$.)
- **Q5.** [Kiểm tra $i : j$.] (Tại thời điểm này, (14) đúng ngoại trừ tại $k = i$ và $k = j$; đồng thời $K_i \ge K \ge K_j$, và $r \ge j \ge i - 1 \ge l$.) Nếu $j \le i$, đổi chỗ $R_l \leftrightarrow R_j$ và chuyển sang bước Q7.
- **Q6.** [Đổi chỗ.] Đổi chỗ $R_i \leftrightarrow R_j$ và quay lại bước Q3.
- **Q7.** [Đưa vào ngăn xếp.] (Lúc này tệp con $R_l \dots R_j \dots R_r$ đã được phân hoạch sao cho $K_k \le K_j$ với $l - 1 \le k \le j$ và $K_j \le K_k$ với $j \le k \le r + 1$.) Nếu $r - j \ge j - l > M$, chèn $(j + 1, r)$ lên đỉnh ngăn xếp, đặt $r \leftarrow j - 1$, và chuyển sang Q2. Nếu $j - l > r - j > M$, chèn $(l, j - 1)$ lên đỉnh ngăn xếp, đặt $l \leftarrow j + 1$, và chuyển sang Q2. (Mỗi phần tử $(a, b)$ trên ngăn xếp là một yêu cầu sắp xếp tệp con $R_a \dots R_b$ vào một thời điểm nào đó trong tương lai.) Ngược lại, nếu $r - j > M \ge j - l$, đặt $l \leftarrow j + 1$ và chuyển sang Q2; hoặc nếu $j - l > M \ge r - j$, đặt $r \leftarrow j - 1$ và chuyển sang Q2.
- **Q8.** [Lấy ra khỏi ngăn xếp.] Nếu ngăn xếp khác rỗng, lấy phần tử ở đỉnh $(l', r')$ của nó ra, đặt $l \leftarrow l'$, $r \leftarrow r'$, và quay lại bước Q2.
- **Q9.** [Sắp xếp chèn trực tiếp.] Với $j = 2, 3, \dots, N$, nếu $K_{j-1} > K_j$ thì thực hiện các thao tác sau: Đặt $K \leftarrow K_j$, $R \leftarrow R_j$, $i \leftarrow j - 1$; sau đó đặt $R_{i+1} \leftarrow R_i$ và $i \leftarrow i - 1$ một hoặc nhiều lần cho đến khi $K_i \le K$; rồi đặt $R_{i+1} \leftarrow R$. (Đây

<!-- [Vol. 3 | Book Page 117 | PDF Page 128] -->

là Thuật toán 5.2.1S, đã được sửa đổi như gợi ý trong bài tập 5.2.1–10 và lời giải 5.2.1–33. Bước Q9 có thể được lược bỏ nếu $M = 1$. *Thận trọng:* Bước chèn trực tiếp cuối cùng có thể che giấu các lỗi (bugs) trong các bước Q1–Q8; đừng tin tưởng một bản cài đặt chỉ vì nó cho ra kết quả đúng!) $\blacksquare$

Chương trình MIX tương ứng khá dài, nhưng không phức tạp; trên thực tế, một phần lớn mã lệnh được dành cho bước Q7, vốn chỉ xoay xở với các biến theo một cách rất trực tiếp.

**Chương trình Q** (*Quicksort*). Các bản ghi cần sắp xếp xuất hiện ở các ô nhớ từ $\text{INPUT}+1$ đến $\text{INPUT}+N$; giả sử rằng hai ô nhớ $\text{INPUT}$ và $\text{INPUT}+N+1$ chứa, tương ứng, giá trị nhỏ nhất và lớn nhất có thể có trong MIX. Ngăn xếp được lưu giữ ở các ô nhớ $\text{STACK}+1, \text{STACK}+2, \dots$; xem bài tập 20 để biết số lượng ô nhớ chính xác cần dành riêng cho ngăn xếp. $\text{rI2} \equiv l$, $\text{rI3} \equiv r$, $\text{rI4} \equiv i$, $\text{rI5} \equiv j$, $\text{rI6} \equiv \text{kích thước ngăn xếp}$, $\text{rA} \equiv K \equiv R$. Chúng ta giả sử rằng $N > M$.

| Dòng | Loc | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | `A` | `EQU` | `2:3` | | Thành phần thứ nhất của phần tử ngăn xếp. |
| | `B` | `EQU` | `4:5` | | Thành phần thứ hai của phần tử ngăn xếp. |
| *01* | `START` | `ENT6` | `0` | $1$ | **Q1.** *Khởi tạo.* Đặt ngăn xếp rỗng. |
| *02* | | `ENT2` | `1` | $1$ | $l \leftarrow 1$. |
| *03* | | `ENT3` | `N` | $1$ | $r \leftarrow N$. |
| *04* | `2H` | `ENT5` | `1,3` | $A$ | **Q2.** *Bắt đầu giai đoạn mới.* $j \leftarrow r + 1$. |
| *05* | | `LDA` | `INPUT,2` | $A$ | $K \leftarrow K_l$. |
| *06* | | `ENT4` | `1,2` | $A$ | $i \leftarrow l + 1$. |
| *07* | | `JMP` | `0F` | $A$ | Tới Q3 bỏ qua "$i \leftarrow i + 1$". |
| *08* | `6H` | `LDX` | `INPUT,4` | $B$ | **Q6.** *Đổi chỗ.* |
| *09* | | `ENT1` | `INPUT,4` | $B$ | |
| *10* | | `MOVE` | `INPUT,5` | $B$ | |
| *11* | | `STX` | `INPUT,5` | $B$ | $R_i \leftrightarrow R_j$. |
| *12* | `3H` | `INC4` | `1` | $C' - A$ | **Q3.** *So sánh $K_i : K$.* $i \leftarrow i + 1$. |
| *13* | `0H` | `CMPA` | `INPUT,4` | $C'$ | |
| *14* | | `JG` | `3B` | $C'$ | Lặp lại nếu $K > K_i$. |
| *15* | `4H` | `DEC5` | `1` | $C - C'$ | **Q4.** *So sánh $K : K_j$.* $j \leftarrow j - 1$. |
| *16* | | `CMPA` | `INPUT,5` | $C - C'$ | |
| *17* | | `JL` | `4B` | $C - C'$ | Lặp lại nếu $K < K_j$. |
| *18* | `5H` | `ENTX` | `0,5` | $B + A$ | **Q5.** *Kiểm tra $i : j$.* |
| *19* | | `DECX` | `0,4` | $B + A$ | |
| *20* | | `JXP` | `6B` | $B + A$ | Tới Q6 nếu $j > i$. |
| *21* | | `LDX` | `INPUT,5` | $A$ | |
| *22* | | `STX` | `INPUT,2` | $A$ | $R_l \leftarrow R_j$. |
| *23* | | `STA` | `INPUT,5` | $A$ | $R_j \leftarrow R$. |
| *24* | `7H` | `ENT4` | `0,3` | $A$ | **Q7.** *Đưa vào ngăn xếp.* |
| *25* | | `DEC4` | `M,5` | $A$ | $\text{rI4} \leftarrow r - j - M$. |
| *26* | | `ENT1` | `0,5` | $A$ | |
| *27* | | `DEC1` | `M,2` | $A$ | $\text{rI1} \leftarrow j - l - M$. |
| *28* | | `ENTA` | `0,4` | $A$ | |
| *29* | | `DECA` | `0,1` | $A$ | |
| *30* | | `JANN` | `1F` | $A$ | Nhảy nếu $r - j \ge j - l$. |
| *31* | | `J1NP` | `8F` | $A'$ | Tới Q8 nếu $M \ge j - l > r - j$. |
| *32* | | `J4NP` | `3F` | $S' + A''$ | Nhảy nếu $j - l > M \ge r - j$. |

<!-- [Vol. 3 | Book Page 118 | PDF Page 129] -->

| Dòng | Loc | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *33* | | `INC6` | `1` | $S'$ | (Lúc này $j - l > r - j > M$.) |
| *34* | | `ST2` | `STACK,6(A)` | $S'$ | |
| *35* | | `ENTA` | `-1,5` | $S'$ | |
| *36* | | `STA` | `STACK,6(B)` | $S'$ | $(l, j - 1) \Rightarrow \text{ngăn xếp}$. |
| *37* | `4H` | `ENT2` | `1,5` | $S' + A'''$ | $l \leftarrow j + 1$. |
| *38* | | `JMP` | `2B` | $S' + A'''$ | Tới Q2. |
| *39* | `1H` | `J4NP` | `8F` | $A - A'$ | Tới Q8 nếu $M \ge r - j \ge j - l$. |
| *40* | | `J1NP` | `4B` | $S - S' + A'''$ | Nhảy nếu $r - j > M \ge j - l$. |
| *41* | | `INC6` | `1` | $S - S'$ | (Lúc này $r - j \ge j - l > M$.) |
| *42* | | `ST3` | `STACK,6(B)` | $S - S'$ | |
| *43* | | `ENTA` | `1,5` | $S - S'$ | |
| *44* | | `STA` | `STACK,6(A)` | $S - S'$ | $(j + 1, r) \Rightarrow \text{ngăn xếp}$. |
| *45* | `3H` | `ENT3` | `-1,5` | $S - S' + A''$ | $r \leftarrow j - 1$. |
| *46* | | `JMP` | `2B` | $S - S' + A''$ | Tới Q2. |
| *47* | `8H` | `LD2` | `STACK,6(A)` | $S + 1$ | **Q8.** *Lấy ra khỏi ngăn xếp.* |
| *48* | | `LD3` | `STACK,6(B)` | $S + 1$ | |
| *49* | | `DEC6` | `1` | $S + 1$ | $(l, r) \Leftarrow \text{ngăn xếp}$. |
| *50* | | `J6NN` | `2B` | $S + 1$ | Tới Q2 nếu ngăn xếp trước đó khác rỗng. |
| *51* | `9H` | `ENT5` | `2-N` | $1$ | **Q9.** *Sắp xếp chèn trực tiếp.* $j \leftarrow 2$. |
| *52* | `2H` | `LDA` | `INPUT+N,5` | $N - 1$ | $K \leftarrow K_j$, $R \leftarrow R_j$. |
| *53* | | `CMPA` | `INPUT+N-1,5` | $N - 1$ | (Trong vòng lặp này, $\text{rI5} \equiv j - N$) |
| *54* | | `JGE` | `6F` | $N - 1$ | Nhảy nếu $K \ge K_{j-1}$. |
| *55* | `3H` | `ENT4` | `N-1,5` | $D$ | $i \leftarrow j - 1$. |
| *56* | `4H` | `LDX` | `INPUT,4` | $E$ | |
| *57* | | `STX` | `INPUT+1,4` | $E$ | $R_{i+1} \leftarrow R_i$. |
| *58* | | `DEC4` | `1` | $E$ | $i \leftarrow i - 1$. |
| *59* | | `CMPA` | `INPUT,4` | $E$ | |
| *60* | | `JL` | `4B` | $E$ | Lặp lại nếu $K < K_i$. |
| *61* | `5H` | `STA` | `INPUT+1,4` | $D$ | $R_{i+1} \leftarrow R$. |
| *62* | `6H` | `INC5` | `1` | $N - 1$ | |
| *63* | | `J5NP` | `2B` | $N - 1$ | $2 \le j \le N$. $\blacksquare$ |

**Phân tích quicksort.** Thông tin thời gian hiển thị cùng với Chương trình Q không khó suy ra bằng cách sử dụng định luật bảo toàn Kirchhoff (Mục 1.3.3) và sự kiện là mọi thứ được đưa vào ngăn xếp rốt cuộc đều được lấy ra lại. Định luật Kirchhoff áp dụng tại Q2 cũng chỉ ra rằng
$$
A = 1 + (S' + A''') + (S - S' + A'') + S = 2S + 1 + A'' + A''', \tag{15}
$$
do đó tổng thời gian chạy lên tới
$$
24A + 11B + 4C + 3D + 8E + 7N + 9S \text{ đơn vị,}
$$
trong đó
$$
\begin{aligned}
A &= \text{số giai đoạn phân hoạch;} \\
B &= \text{số phép đổi chỗ ở bước Q6;} \\
C &= \text{số phép so sánh được thực hiện trong khi phân hoạch;} \\
D &= \text{số lần } K_{j-1} > K_j \text{ trong quá trình chèn trực tiếp (bước Q9);} \\
E &= \text{số nghịch thế được loại bỏ bởi chèn trực tiếp;} \\
S &= \text{số lần một phần tử được đưa vào ngăn xếp.}
\end{aligned}
\tag{16}
$$

<!-- [Vol. 3 | Book Page 119 | PDF Page 130] -->

Bằng cách phân tích sáu đại lượng này, chúng ta sẽ có thể đưa ra một lựa chọn thông minh cho tham số $M$ chỉ định "ngưỡng" giữa chèn trực tiếp và phân hoạch. Phân tích này đặc biệt giàu tính gợi mở bởi vì thuật toán khá phức tạp; việc tháo gỡ sự phức tạp này tạo nên một minh họa đặc biệt tốt cho các kỹ thuật quan trọng. Tuy nhiên, những độc giả không chuyên về toán được khuyên nên nhảy qua đến Phương trình (25).

Cũng như trong hầu hết các phân tích khác của chương này, chúng ta sẽ giả sử rằng các khóa cần sắp xếp là phân biệt; bài tập 18 chỉ ra rằng sự bằng nhau giữa các khóa không làm tổn hại nghiêm trọng đến hiệu quả của Thuật toán Q, và trên thực tế chúng dường như còn giúp ích cho nó. Vì phương pháp chỉ phụ thuộc vào thứ tự tương đối của các khóa, chúng ta hoàn toàn có thể giả sử rằng chúng chỉ đơn giản là $\{1, 2, \dots, N\}$ theo một thứ tự nào đó.

Chúng ta có thể giải quyết bài toán này bằng cách xét hành vi của giai đoạn phân hoạch đầu tiên, đưa chúng ta tới Q7 lần đầu tiên. Một khi việc phân hoạch này đã đạt được, *cả hai tệp con $R_1 \dots R_{j-1}$ và $R_{j+1} \dots R_N$ đều sẽ ở thứ tự ngẫu nhiên nếu tệp ban đầu ở thứ tự ngẫu nhiên*, bởi vì thứ tự tương đối của các phần tử trong các tệp con này không có ảnh hưởng gì đến thuật toán phân hoạch. Do đó đóng góp của các lần phân hoạch tiếp theo có thể được xác định bằng quy nạp theo $N$. (Đây là một quan sát quan trọng, bởi vì một số thuật toán thay thế vi phạm tính chất này đã hóa ra chậm hơn đáng kể; xem *Computing Surveys* **6** (1974), 287–289.)

Gọi $s$ là giá trị của khóa đầu tiên, $K_1$, và giả sử rằng có đúng $t$ khóa trong số các khóa $K_1, \dots, K_s$ lớn hơn $s$. (Hãy nhớ rằng các khóa đang được sắp xếp là các số nguyên $\{1, 2, \dots, N\}$.) Nếu $s = 1$, dễ thấy điều gì xảy ra trong giai đoạn phân hoạch đầu tiên: Bước Q3 được thực hiện một lần, bước Q4 được thực hiện $N$ lần, và sau đó bước Q5 đưa chúng ta tới Q7. Vậy đóng góp của giai đoạn đầu tiên trong trường hợp này là $A = 1$, $B = 0$, $C = N + 1$. Một lập luận tương tự nhưng hơi phức tạp hơn một chút khi $s > 1$ (xem bài tập 21) chỉ ra rằng đóng góp của giai đoạn đầu tiên vào tổng thời gian chạy, trong trường hợp tổng quát, là
$$
A = 1, \quad B = t, \quad C = N + 1, \qquad \text{với } 1 \le s \le N. \tag{17}
$$
Vào đây chúng ta phải cộng thêm đóng góp của các giai đoạn sau, vốn sắp xếp các tệp con gồm $s - 1$ và $N - s$ phần tử, tương ứng.

Nếu chúng ta giả sử rằng tệp ban đầu theo thứ tự ngẫu nhiên, lúc này có thể viết ra các công thức xác định các hàm sinh cho các phân phối xác suất của $A, B, \dots, S$ (xem bài tập 22). Nhưng để cho đơn giản, ở đây chúng ta sẽ chỉ xét các giá trị *trung bình* của các đại lượng này, $A_N, B_N, \dots, S_N$, như những hàm của $N$. Chẳng hạn, hãy xét số lượng phép so sánh trung bình, $C_N$, xảy ra trong suốt quá trình phân hoạch. Khi $N \le M$, $C_N = 0$. Ngược lại, vì bất kỳ giá trị cho trước nào của $s$ đều xảy ra với xác suất $1/N$, chúng ta có
$$
\begin{aligned}
C_N &= \frac{1}{N} \sum_{s=1}^N (N + 1 + C_{s-1} + C_{N-s}) \\
&= N + 1 + \frac{2}{N} \sum_{0 \le k < N} C_k, \qquad \text{với } N > M.
\end{aligned}
\tag{18}
$$

<!-- [Vol. 3 | Book Page 120 | PDF Page 131] -->

Các công thức tương tự cũng đúng cho các đại lượng khác $A_N, B_N, D_N, E_N, S_N$ (xem bài tập 23).

Có một cách đơn giản để giải các hệ thức truy hồi có dạng
$$
x_n = f_n + \frac{2}{n} \sum_{0 \le k < n} x_k, \qquad \text{với } n \ge m. \tag{19}
$$
Bước đầu tiên là khử dấu tổng: Vì
$$
\begin{aligned}
(n + 1)x_{n+1} &= (n + 1)f_{n+1} + 2 \sum_{0 \le k \le n} x_k, \\
n x_n &= n f_n + 2 \sum_{0 \le k < n} x_k,
\end{aligned}
$$
chúng ta có thể trừ vế với vế, thu được
$$
(n + 1)x_{n+1} - n x_n = g_n + 2x_n, \qquad \text{trong đó } g_n = (n + 1)f_{n+1} - n f_n.
$$
Lúc này hệ thức truy hồi có dạng đơn giản hơn nhiều là
$$
(n + 1)x_{n+1} = (n + 2)x_n + g_n, \qquad \text{với } n \ge m. \tag{20}
$$
*Bất kỳ* hệ thức truy hồi nào có dạng tổng quát
$$
a_n x_{n+1} = b_n x_n + g_n \tag{21}
$$
đều có thể được quy về một phép lấy tổng nếu chúng ta nhân cả hai vế với "thừa số lấy tổng" (summation factor) $a_0\, a_1 \dots a_{n-1} / b_0\, b_1 \dots b_n$; chúng ta thu được
$$
y_{n+1} = y_n + c_n, \quad \text{trong đó} \quad y_n = \frac{a_0 \dots a_{n-1}}{b_0 \dots b_{n-1}} x_n, \quad c_n = \frac{a_0 \dots a_{n-1}}{b_0\, b_1 \dots b_n} g_n. \tag{22}
$$
Trong trường hợp (20) của chúng ta, thừa số lấy tổng chỉ đơn giản là $n!/(n + 2)! = 1/(n + 1)(n + 2)$, nên chúng ta thấy rằng hệ thức đơn giản
$$
\frac{x_{n+1}}{n + 2} = \frac{x_n}{n + 1} + \frac{(n + 1)f_{n+1} - n f_n}{(n + 1)(n + 2)}, \qquad \text{với } n \ge m, \tag{23}
$$
là một hệ quả của (19).

Ví dụ, nếu đặt $f_n = 1/n$, chúng ta nhận được kết quả bất ngờ $x_n/(n + 1) = x_m/(m + 1)$ với mọi $n \ge m$. Nếu đặt $f_n = n + 1$, chúng ta nhận được
$$
\begin{aligned}
x_n/(n + 1) &= 2/(n + 1) + 2/n + \cdots + 2/(m + 2) + x_m/(m + 1) \\
&= 2(H_{n+1} - H_{m+1}) + x_m/(m + 1),
\end{aligned}
$$
với mọi $n \ge m$. Như vậy chúng ta thu được nghiệm của (18) bằng cách đặt $m = M + 1$ và $x_n = 0$ với $n \le M$; công thức cần tìm là
$$
\begin{aligned}
C_N &= (N + 1)(2H_{N+1} - 2H_{M+2} + 1) \\
&\approx 2(N + 1) \ln\left(\frac{N + 1}{M + 2}\right), \qquad \text{với } N > M.
\end{aligned}
\tag{24}
$$
Bài tập 6.2.2–8 chứng minh rằng, khi $M = 1$, độ lệch chuẩn của $C_N$ tiệm cận với $\sqrt{(21 - 2\pi^2)/3}\,N$; giá trị này tương đối nhỏ so với (24).

<!-- [Vol. 3 | Book Page 121 | PDF Page 132] -->

Các đại lượng khác có thể được tìm thấy theo cách tương tự (xem bài tập 23); khi $N > M$ chúng ta có
$$
\begin{aligned}
A_N &= 2(N + 1)/(M + 2) - 1, \\
B_N &= \frac{1}{6}(N + 1)\left(2H_{N+1} - 2H_{M+2} + 1 - \frac{6}{M + 2}\right) + \frac{1}{2}, \\
D_N &= (N + 1)\bigl(1 - 2H_{M+1}/(M + 2)\bigr), \\
E_N &= \frac{1}{6}(N + 1)M(M - 1)/(M + 2); \\
S_N &= (N + 1)/(2M + 3) - 1, \qquad \text{với } N > 2M + 1.
\end{aligned}
\tag{25}
$$

Cuộc thảo luận ở trên cho thấy rằng có thể thực hiện một phân tích chính xác về thời gian chạy trung bình của một chương trình khá phức tạp, bằng cách sử dụng các kỹ thuật mà trước đây chúng ta chỉ áp dụng cho các trường hợp đơn giản hơn.

Các công thức (24) và (25) có thể được sử dụng để xác định giá trị tốt nhất của $M$ trên một máy tính cụ thể. Trong trường hợp của MIX, Chương trình Q đòi hỏi trung bình $(35/3)(N + 1)H_{N+1} + \frac{1}{6}(N + 1)f(M) - 34.5$ đơn vị thời gian, với $N > 2M + 1$, trong đó
$$
f(M) = 8M - 70H_{M+2} + 71 - 36\frac{H_{M+1}}{M + 2} + \frac{270}{M + 2} + \frac{54}{2M + 3}. \tag{26}
$$
Chúng ta muốn chọn $M$ sao cho $f(M)$ đạt cực tiểu, và một phép tính máy tính đơn giản chỉ ra rằng $M = 9$ là tốt nhất. Thời gian chạy trung bình của Chương trình Q xấp xỉ bằng $11.667(N + 1)\ln N - 1.74N - 18.74$ đơn vị khi $M = 9$, với $N$ lớn.

Vậy Chương trình Q khá nhanh, xét về trung bình, nhất là khi tính đến việc nó đòi hỏi rất ít không gian bộ nhớ. Tốc độ của nó chủ yếu là nhờ sự kiện các vòng lặp trong, ở các bước Q3 và Q4, cực kỳ ngắn — mỗi vòng lặp chỉ có ba lệnh MIX (xem các dòng 12–14 và 15–17). Số lượng phép đổi chỗ, ở bước Q6, chỉ bằng khoảng $1/6$ số lượng phép so sánh ở các bước Q3 và Q4; do đó chúng ta đã tiết kiệm được một lượng thời gian đáng kể nhờ không so sánh $i$ với $j$ trong các vòng lặp trong.

Nhưng trường hợp *xấu nhất* của Thuật toán Q là gì? Liệu có một số đầu vào nào mà nó không xử lý một cách hiệu quả hay không? Câu trả lời cho câu hỏi này khá đáng xấu hổ: Nếu tệp ban đầu đã có sẵn thứ tự, với $K_1 < K_2 < \cdots < K_N$, thì mỗi thao tác "phân hoạch" gần như vô dụng, bởi vì nó chỉ làm giảm kích thước của tệp con đi đúng một phần tử! Vì vậy tình huống này (vốn lẽ ra phải là dễ sắp xếp nhất trong mọi tình huống) lại làm cho quicksort chẳng nhanh chút nào; thời gian sắp xếp trở nên tỷ lệ với $N^2$ thay vì $N \lg N$. (Xem bài tập 25.) Không giống như các phương pháp sắp xếp khác mà chúng ta đã thấy, Thuật toán Q *thích* một tệp lộn xộn.

Hoare đã đề xuất hai cách để khắc phục tình trạng này, trong bài báo gốc của ông, bằng cách chọn một giá trị tốt hơn cho khóa kiểm tra $K$ dùng để chi phối việc phân hoạch. Một trong những khuyến nghị của ông là chọn một số nguyên *ngẫu nhiên* $q$ nằm giữa $l$ và $r$ ở phần cuối của bước Q2; chúng ta có thể đổi lệnh "$K \leftarrow K_l$" thành
$$
K \leftarrow K_q, \qquad R \leftarrow R_q, \qquad R_q \leftarrow R_l, \qquad R_l \leftarrow R \tag{27}
$$


<!-- [Vol. 3 | Book Page 122 | PDF Page 133] -->

ở bước đó. (Phép gán cuối cùng "$R_l \leftarrow R$" là cần thiết; nếu không bước Q4 sẽ dừng lại với $j = l - 1$ khi $K$ là khóa nhỏ nhất của tệp con đang được phân hoạch.) Theo các Phương trình (25), những số nguyên ngẫu nhiên như vậy trung bình chỉ cần được tính $2(N + 1)/(M + 2) - 1$ lần, nên thời gian chạy tăng thêm là không đáng kể; và sự lựa chọn ngẫu nhiên mang lại sự bảo vệ tốt chống lại việc xảy ra trường hợp xấu nhất. Ngay cả một cách chọn $q$ ngẫu nhiên ở mức độ vừa phải cũng đã an toàn. Bài tập 58 chứng minh rằng, với $q$ thực sự ngẫu nhiên, xác suất xảy ra nhiều hơn, chẳng hạn, $20 N \ln N$ phép so sánh chắc chắn sẽ nhỏ hơn $10^{-8}$.

Đề xuất thứ hai của Hoare là nhìn vào một mẫu nhỏ của tệp và chọn một giá trị trung vị của mẫu đó. Cách tiếp cận này đã được R. C. Singleton áp dụng [*CACM* **12** (1969), 185–187], người đã đề xuất chọn $K_q$ là trung vị của ba giá trị
$$
K_l, \qquad K_{\lfloor (l+r)/2 \rfloor}, \qquad K_r. \tag{28}
$$
Thủ tục của Singleton cắt giảm số lượng phép so sánh từ $2N \ln N$ xuống còn khoảng $\frac{12}{7} N \ln N$ (xem bài tập 29). Có thể chỉ ra rằng $B_N$ tiệm cận với $C_N/5$ thay vì $C_N/6$ trong trường hợp này, nên phương pháp trung vị làm tăng nhẹ lượng thời gian dành cho việc chuyển dữ liệu; do đó tổng thời gian chạy giảm đi khoảng $8$ phần trăm. (Xem bài tập 56 để biết một phân tích chi tiết.) Trường hợp xấu nhất vẫn có bậc là $N^2$, nhưng hành vi chậm chạp như vậy hầu như sẽ không bao giờ xảy ra.

W. D. Frazer và A. C. McKellar [*JACM* **17** (1970), 496–507] đã đề xuất lấy một mẫu lớn hơn nhiều bao gồm $2^k - 1$ bản ghi, trong đó $k$ được chọn sao cho $2^k \approx N/\ln N$. Mẫu này có thể được sắp xếp bằng phương pháp quicksort thông thường, rồi sau đó được chèn vào giữa các bản ghi còn lại bằng cách thực hiện $k$ lượt duyệt qua tệp (phân hoạch nó thành $2^k$ tệp con, bị chặn bởi các phần tử của mẫu). Cuối cùng các tệp con được sắp xếp. Số lượng phép so sánh trung bình cần thiết bởi một thủ tục "sắp xếp lấy mẫu" (samplesort) như vậy xấp xỉ bằng với trong phương pháp trung vị của Singleton, khi $N$ nằm trong phạm vi thực tế, nhưng nó giảm xuống giá trị tiệm cận $N \lg N$ khi $N \to \infty$.

Một sự đảm bảo tuyệt đối về thời gian sắp xếp $O(N \log N)$ trong trường hợp xấu nhất, đi kèm với thời gian chạy nhanh xét về trung bình, có thể thu được bằng cách kết hợp quicksort với các lược đồ khác. Ví dụ, D. R. Musser [*Software Practice & Exper.* **27** (1997), 983–993] đã đề xuất thêm một thành phần "độ sâu phân hoạch" vào mỗi phần tử trên ngăn xếp của quicksort. Nếu phát hiện bất kỳ tệp con nào đã bị chia nhỏ nhiều hơn, chẳng hạn, $2 \lg N$ lần, chúng ta có thể từ bỏ Thuật toán Q và chuyển sang Thuật toán 5.2.3H. Thời gian của vòng lặp trong vẫn không đổi, nên tổng thời gian chạy trung bình vẫn giữ gần như y hệt như trước.

Robert Sedgewick đã phân tích một số biến thể được tối ưu hóa của quicksort trong *Acta Informatica* **7** (1977), 327–356, và trong *CACM* **21** (1978), 847–857, **22** (1979), 368. Xem thêm J. L. Bentley và M. D. McIlroy, *Software Practice & Exper.* **23** (1993), 1249–1265, về một phiên bản quicksort đã được tinh chỉnh để đưa vào thư viện phần mềm $\text{UNIX}^{\circledR}$, dựa trên $15$ năm kinh nghiệm tiếp theo.

**Đổi chỗ theo cơ số (Radix exchange).** Bây giờ chúng ta đến với một phương pháp hoàn toàn khác với bất kỳ lược đồ sắp xếp nào mà chúng ta đã thấy trước đây; nó tận dụng *biểu diễn nhị phân* của các khóa, nên nó chỉ dành cho các máy tính nhị phân. Thay vì

<!-- [Vol. 3 | Book Page 123 | PDF Page 134] -->

so sánh hai khóa với nhau, phương pháp này kiểm tra từng bit riêng lẻ của các khóa, để xem chúng là $0$ hay $1$. Về các phương diện khác, nó mang các đặc trưng của sắp xếp đổi chỗ, và trên thực tế, nó khá giống với quicksort. Vì nó phụ thuộc vào các biểu diễn cơ số $2$, chúng ta gọi nó là "sắp xếp đổi chỗ theo cơ số" (radix exchange sorting). Thuật toán có thể được mô tả đại략 như sau:

- **i)** Sắp xếp dãy theo *bit nhị phân có trọng số lớn nhất* của nó, sao cho tất cả các khóa có bit dẫn đầu là $0$ đều đứng trước tất cả các khóa có bit dẫn đầu là $1$. Việc sắp xếp này được thực hiện bằng cách tìm khóa ngoài cùng bên trái $K_i$ có bit dẫn đầu là $1$, và khóa ngoài cùng bên phải $K_j$ có bit dẫn đầu là $0$. Sau đó $R_i$ và $R_j$ được đổi chỗ cho nhau và quá trình được lặp lại cho đến khi $i > j$.
- **ii)** Gọi $F_0$ là các phần tử có bit dẫn đầu là $0$, và gọi $F_1$ là các phần tử còn lại. Áp dụng phương pháp sắp xếp đổi chỗ theo cơ số cho $F_0$ (lúc này bắt đầu tại bit *thứ hai* tính từ bên trái thay vì bit có trọng số lớn nhất), cho đến khi $F_0$ được sắp xếp hoàn toàn; sau đó làm tương tự cho $F_1$.

Ví dụ, Bảng 3 cho thấy sắp xếp đổi chỗ theo cơ số tác động như thế nào lên $16$ số ngẫu nhiên của chúng ta, vốn đã được chuyển đổi sang ký hiệu bát phân. Giai đoạn $1$ trong bảng hiển thị đầu vào ban đầu, và sau khi đổi chỗ theo bit đầu tiên chúng ta đi tới giai đoạn $2$. Giai đoạn $2$ sắp xếp nhóm đầu tiên theo bit $2$, và giai đoạn $3$ làm việc trên bit $3$. (Độc giả hãy nhẩm chuyển đổi ký hiệu bát phân sang các số nhị phân $10$ bit. Ví dụ, *0232* biểu thị $(0\,010\,011\,010)_2$.) Khi chúng ta đạt tới giai đoạn $5$, sau khi sắp xếp theo bit $4$, ta thấy rằng mỗi nhóm còn lại chỉ có duy nhất một phần tử, nên phần này của tệp không cần phải được xem xét thêm nữa. Ký hiệu "${}^4[\textit{0232}\ \ \textit{0252}]$" có nghĩa là tệp con $\textit{0232}\ \ \textit{0252}$ đang chờ được sắp xếp theo bit $4$ tính từ bên trái. Trong trường hợp cụ thể này, không có tiến triển nào xảy ra khi sắp xếp theo bit $4$; chúng ta cần đi tới bit $5$ trước khi các phần tử được tách ra.

Toàn bộ quá trình sắp xếp hiển thị trong Bảng 3 mất $22$ giai đoạn, nhiều hơn đôi chút so với con số tương đương của quicksort (Bảng 2). Tương tự, số lần kiểm tra bit, $82$, là khá cao; nhưng chúng ta sẽ thấy rằng số lần kiểm tra bit đối với $N$ lớn thực ra nhỏ hơn số phép so sánh được thực hiện bởi quicksort, nếu giả sử phân phối đều của các khóa. Tổng số phép đổi chỗ trong Bảng 3 là $17$, một con số khá hợp lý. Lưu ý rằng việc kiểm tra bit ở đây không bao giờ phải đi quá bit $7$, mặc dù các số $10$ bit đang được sắp xếp.

Cũng như trong quicksort, chúng ta có thể sử dụng một ngăn xếp để theo dõi "thông tin đường ranh giới" cho các tệp con đang chờ. Thay vì sắp xếp tệp con nhỏ nhất trước, sẽ thuận tiện hơn nếu chỉ đơn giản đi từ trái sang phải, bởi vì kích thước ngăn xếp trong trường hợp này không bao giờ có thể vượt quá số lượng bit trong các khóa đang được sắp xếp. Trong thuật toán sau đây, phần tử ngăn xếp $(r, b)$ được sử dụng để chỉ ra biên phải $r$ của một tệp con đang chờ được sắp xếp theo bit $b$; biên trái không cần phải ghi lại trong ngăn xếp — nó đã được ngầm hiểu do bản chất đi từ trái sang phải của thủ tục.

**Thuật toán R** (*Sắp xếp đổi chỗ theo cơ số*). Các bản ghi $R_1, \dots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$. Mỗi khóa được giả sử là một số nhị phân $m$ bit không âm, $(a_1\, a_2 \dots a_m)_2$; bit có trọng số lớn thứ $i$, $a_i$, được gọi là "bit $i$" của khóa. Một ngăn xếp phụ có chỗ cho tối đa $m - 1$ phần tử là cần thiết để lưu trữ tạm thời. Thuật toán này

<!-- [Vol. 3 | Book Page 124 | PDF Page 135] -->

**Bảng 3**
SẮP XẾP ĐỔI CHỖ THEO CƠ SỐ

$$
\begin{array}{r@{\quad}l@{\quad}c@{\ }c@{\ }c@{\quad}r}
\text{Giai đoạn} & & l & r & b & \text{Ngăn xếp} \\
\hline
\rule{0pt}{12pt} 1 & {}^1[\![\textit{0767}\ \ \textit{0127}\ \ \textit{1000}\ \ \textit{0075}\ \ \textit{1614}\ \ \textit{0252}\ \ \textit{1601}\ \ \textit{0423}\ \ \textit{1215}\ \ \textit{0652}\ \ \textit{0232}\ \ \textit{0775}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}]\!] & 1 & 16 & 1 & \text{---} \\
2 & {}^2[\![\textit{0767}\ \ \textit{0127}\ \ \textit{0775}\ \ \textit{0075}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0652}\ \ \textit{0423}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 8 & 2 & (16, 2) \\
3 & {}^3[\![\textit{0252}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0075}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 4 & 3 & (8, 3)(16, 2) \\
4 & {}^4[\![\textit{0075}\ \ \textit{0127}]\!]{}^4[\textit{0232}\ \ \textit{0252}]\ {}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 2 & 4 & (4, 4)(8, 3)(16, 2) \\
5 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ {}^4[\![\textit{0232}\ \ \textit{0252}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 3 & 4 & 4 & (8, 3)(16, 2) \\
6 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ {}^5[\![\textit{0232}\ \ \textit{0252}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 3 & 4 & 5 & (8, 3)(16, 2) \\
7 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ {}^3[\![\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 5 & 8 & 3 & (16, 2) \\
8 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ {}^4[\![\textit{0767}\ \ \textit{0652}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 6 & 8 & 4 & (16, 2) \\
9 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^5[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 5 & (16, 2) \\
10 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^6[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 6 & (16, 2) \\
11 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^7[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 7 & (16, 2) \\
12 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^2[\![\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}]\!] & 9 & 16 & 2 & \text{---} \\
13 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^3[\![\textit{1215}\ \ \textit{1277}\ \ \textit{1375}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}]\!]{}^3[\textit{1614}\ \ \textit{1601}] & 9 & 14 & 3 & (16, 3) \\
14 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^4[\![\textit{1144}\ \ \textit{1000}]\!]{}^4[\textit{1375}\ \ \textit{1277}\ \ \textit{1215}\ \ \textit{1245}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 9 & 10 & 4 & (14, 4)(16, 3) \\
15 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ {}^4[\![\textit{1375}\ \ \textit{1277}\ \ \textit{1215}\ \ \textit{1245}]\!]\ {}^3[\textit{1614}\ \ \textit{1601}] & 11 & 14 & 4 & (16, 3) \\
16 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ {}^5[\![\textit{1245}\ \ \textit{1277}\ \ \textit{1215}]\!]{}^5[\textit{1375}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 11 & 13 & 5 & (14, 5)(16, 3) \\
17 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ {}^6[\![\textit{1277}\ \ \textit{1245}]\!]{}^5[\textit{1375}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 12 & 13 & 6 & (14, 5)(16, 3) \\
18 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^3[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 3 & \text{---} \\
19 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^4[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 4 & \text{---} \\
20 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^5[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 5 & \text{---} \\
21 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^6[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 6 & \text{---} \\
22 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^7[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 7 & \text{---} \\
23 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ \ \textit{1601}\ \ \textit{1614} & 17 & \text{--} & \text{--} & \text{---} \\
\hline
\end{array}
$$

Phương pháp đổi chỗ theo cơ số nhìn đúng một lần vào mỗi bit cần thiết để xác định thứ tự cuối cùng của các khóa.

<!-- [Vol. 3 | Book Page 125 | PDF Page 136] -->

về bản chất tuân theo thủ tục phân hoạch đổi chỗ theo cơ số được mô tả trong văn bản ở trên; có thể thực hiện một số cải tiến nhất định về hiệu quả của nó, như được mô tả trong văn bản và các bài tập bên dưới.

- **R1.** [Khởi tạo.] Đặt ngăn xếp rỗng, và đặt $l \leftarrow 1$, $r \leftarrow N$, $b \leftarrow 1$.
- **R2.** [Bắt đầu giai đoạn mới.] (Bây giờ chúng ta muốn sắp xếp tệp con $R_l \le \cdots \le R_r$ theo bit $b$; từ bản chất của thuật toán, chúng ta có $l \le r$.) Nếu $l = r$, chuyển sang bước R10 (vì một tệp gồm một từ thì đã được sắp xếp rồi). Ngược lại, đặt $i \leftarrow l$, $j \leftarrow r$.
- **R3.** [Kiểm tra $K_i$ tìm bit $1$.] Xem xét bit $b$ của $K_i$. Nếu nó là bit $1$, chuyển sang bước R6.
- **R4.** [Tăng $i$.] Tăng $i$ thêm $1$. Nếu $i \le j$, quay lại bước R3; ngược lại, chuyển sang bước R8.
- **R5.** [Kiểm tra $K_{j+1}$ tìm bit $0$.] Xem xét bit $b$ của $K_{j+1}$. Nếu nó là bit $0$, chuyển sang bước R7.
- **R6.** [Giảm $j$.] Giảm $j$ đi $1$. Nếu $i \le j$, chuyển sang bước R5; ngược lại, chuyển sang bước R8.
- **R7.** [Đổi chỗ $R_i, R_{j+1}$.] Đổi chỗ hai bản ghi $R_i \leftrightarrow R_{j+1}$; sau đó chuyển sang bước R4.
- **R8.** [Kiểm tra các trường hợp đặc biệt.] (Tại thời điểm này một giai đoạn phân hoạch đã hoàn tất; $i = j + 1$, bit $b$ của các khóa $K_l, \dots, K_j$ là $0$, và bit $b$ của các khóa $K_i, \dots, K_r$ là $1$.) Tăng $b$ thêm $1$. Nếu $b > m$, trong đó $m$ là tổng số bit trong các khóa, chuyển sang bước R10. (Trong trường hợp như vậy, tệp con $R_l \dots R_r$ đã được sắp xếp. Không cần thực hiện phép kiểm tra này nếu không có khả năng xuất hiện các khóa bằng nhau trong tệp.) Ngược lại, nếu $j < l$ hoặc $j = r$, quay lại bước R2 (tất cả các bit được xem xét đều là $1$ hoặc đều là $0$, tương ứng). Ngược lại, nếu $j = l$, tăng $l$ thêm $1$ và chuyển sang bước R2 (chỉ có duy nhất một bit $0$).
- **R9.** [Đưa vào ngăn xếp.] Chèn phần tử $(r, b)$ lên đỉnh ngăn xếp; sau đó đặt $r \leftarrow j$ và chuyển sang bước R2.
- **R10.** [Lấy ra khỏi ngăn xếp.] Nếu ngăn xếp rỗng, chúng ta đã hoàn tất việc sắp xếp; ngược lại, đặt $l \leftarrow r + 1$, lấy phần tử ở đỉnh $(r', b')$ của ngăn xếp ra, đặt $r \leftarrow r'$, $b \leftarrow b'$, và quay lại bước R2. $\blacksquare$

**Chương trình R** (*Sắp xếp đổi chỗ theo cơ số*). Đoạn mã MIX sau đây sử dụng về cơ bản các quy ước giống như Chương trình Q. Chúng ta có $\text{rI1} \equiv l - r$, $\text{rI2} \equiv r$, $\text{rI3} \equiv i$, $\text{rI4} \equiv j$, $\text{rI5} \equiv m - b$, $\text{rI6} \equiv \text{kích thước ngăn xếp}$, ngoại trừ việc hóa ra sẽ thuận tiện đối với một số lệnh nhất định (được chỉ rõ bên dưới) nếu để $\text{rI3} = i - j$ hoặc $\text{rI4} = j - i$. Do bản chất nhị phân của phương pháp đổi chỗ theo cơ số, chương trình này sử dụng các phép toán `SRB` (dịch phải AX nhị phân), `JAE` (nhảy nếu A chẵn), và `JAO` (nhảy nếu A lẻ), được định nghĩa trong Mục 4.5.2. Chúng ta giả sử rằng $N \ge 2$.

| Dòng | Loc | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT6` | `0` | $1$ | **R1.** *Khởi tạo.* Đặt ngăn xếp rỗng. |
| *02* | | `ENT1` | `1-N` | $1$ | $l \leftarrow 1$. |
| *03* | | `ENT2` | `N` | $1$ | $r \leftarrow N$. |
| *04* | | `ENT5` | `M-1` | $1$ | $b \leftarrow 1$. |
| *05* | | `JMP` | `1F` | $1$ | Tới R2 (bỏ qua việc kiểm tra $l = r$). |
| *06* | `9H` | `INC6` | `1` | $S$ | **R9.** *Đưa vào ngăn xếp.* $\qquad [\text{rI4} = l - j]$ |
| *07* | | `ST2` | `STACK,6(A)` | $S$ | |
| *08* | | `ST5` | `STACK,6(B)` | $S$ | $(r, b) \Rightarrow \text{ngăn xếp}$. |

<!-- [Vol. 3 | Book Page 126 | PDF Page 137] -->

| Dòng | Loc | OP | ADDRESS | Thời gian | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *09* | | `ENN1` | `0,4` | $S$ | $\text{rI1} \leftarrow l - j$. |
| *10* | | `ENT2` | `-1,3` | $S$ | $r \leftarrow j$. |
| *11* | `1H` | `ENT3` | `0,1` | $A$ | **R2.** *Bắt đầu giai đoạn mới.* $\qquad [\text{rI3} = i - j]$ |
| *12* | | `ENT4` | `0,2` | $A$ | $i \leftarrow l$, $j \leftarrow r$. $\qquad [\text{rI3} = i - j]$ |
| *13* | `3H` | `INC3` | `0,4` | $C'$ | **R3.** *Kiểm tra $K_i$ tìm bit $1$.* |
| *14* | | `LDA` | `INPUT,3` | $C'$ | |
| *15* | | `SRB` | `0,5` | $C'$ | $\text{bit hàng đơn vị của rA} \leftarrow \text{bit } b \text{ của } K_i$. |
| *16* | | `JAE` | `4F` | $C'$ | Tới R4 nếu nó là $0$. |
| *17* | `6H` | `DEC4` | `1,3` | $C'' + X$ | **R6.** *Giảm $j$.* $j \leftarrow j - 1$. $[\text{rI4} = j - i]$ |
| *18* | | `J4N` | `8F` | $C'' + X$ | Tới R8 nếu $j < i$. $\qquad [\text{rI4} = j - i]$ |
| *19* | `5H` | `INC4` | `0,3` | $C''$ | **R5.** *Kiểm tra $K_{j+1}$ tìm bit $0$.* |
| *20* | | `LDA` | `INPUT+1,4` | $C''$ | |
| *21* | | `SRB` | `0,5` | $C''$ | $\text{bit hàng đơn vị của rA} \leftarrow \text{bit } b \text{ của } K_{j+1}$. |
| *22* | | `JAO` | `6B` | $C''$ | Tới R6 nếu nó là $1$. |
| *23* | `7H` | `LDA` | `INPUT+1,4` | $B$ | **R7.** *Đổi chỗ $R_i, R_{j+1}$.* |
| *24* | | `LDX` | `INPUT,3` | $B$ | |
| *25* | | `STX` | `INPUT+1,4` | $B$ | |
| *26* | | `STA` | `INPUT,3` | $B$ | |
| *27* | `4H` | `DEC3` | `-1,4` | $C' - X$ | **R4.** *Tăng $i$.* $i \leftarrow i + 1$. $[\text{rI3} = i - j]$ |
| *28* | | `J3NP` | `3B` | $C' - X$ | Tới R3 nếu $i \le j$. $\qquad [\text{rI3} = i - j]$ |
| *29* | | `INC3` | `0,4` | $A - X$ | $\text{rI3} \leftarrow i$. |
| *30* | `8H` | `J5Z` | `0F` | $A$ | **R8.** *Kiểm tra các trường hợp đặc biệt.* $[\text{rI4 chưa biết}]$ |
| *31* | | `DEC5` | `1` | $A - G$ | Tới R10 nếu $b = m$, ngược lại $b \leftarrow b - 1$. |
| *32* | | `ENT4` | `-1,3` | $A - G$ | $\text{rI4} \leftarrow j$. |
| *33* | | `DEC4` | `0,2` | $A - G$ | $\text{rI4} \leftarrow j - r$. |
| *34* | | `J4Z` | `1B` | $A - G$ | Tới R2 nếu $j = r$. |
| *35* | | `DEC4` | `0,1` | $A - G - R$ | $\text{rI4} \leftarrow j - l$. |
| *36* | | `J4N` | `1B` | $A - G - R$ | Tới R2 nếu $j < l$. |
| *37* | | `J4NZ` | `9B` | $A - G - L - R$ | Tới R9 nếu $j \ne l$. |
| *38* | | `INC1` | `1` | $K$ | $l \leftarrow l + 1$. |
| *39* | `2H` | `J1NZ` | `1B` | $K + S$ | Nhảy nếu $l \ne r$. |
| *40* | `0H` | `ENT1` | `1,2` | $S + 1$ | **R10.** *Lấy ra khỏi ngăn xếp.* |
| *41* | | `LD2` | `STACK,6(A)` | $S + 1$ | |
| *42* | | `DEC1` | `0,2` | $S + 1$ | |
| *43* | | `LD5` | `STACK,6(B)` | $S + 1$ | $\text{ngăn xếp} \Rightarrow (r, b)$. |
| *44* | | `DEC6` | `1` | $S + 1$ | |
| *45* | | `J6NN` | `2B` | $S + 1$ | Tới R2 nếu ngăn xếp trước đó khác rỗng. $\blacksquare$ |

Thời gian chạy của chương trình đổi chỗ theo cơ số này phụ thuộc vào
$$
\begin{aligned}
A &= \text{số giai đoạn gặp phải với } l < r; \\
B &= \text{số phép đổi chỗ;} \\
C &= C' + C'' = \text{số lần kiểm tra bit;} \\
G &= \text{số lần } b > m \text{ ở bước R8;} \\
K &= \text{số lần } b \le m,\, j = l \text{ ở bước R8;} \\
L &= \text{số lần } b \le m,\, j < l \text{ ở bước R8;} \\
R &= \text{số lần } b \le m,\, j = r \text{ ở bước R8;} \\
S &= \text{số lần các phần tử được đưa vào ngăn xếp;} \\
X &= \text{số lần } j < i \text{ ở bước R6.}
\end{aligned}
\tag{29}
$$

<!-- [Vol. 3 | Book Page 127 | PDF Page 138] -->

Theo định luật Kirchhoff, $S = A - G - K - L - R$; nên tổng thời gian chạy lên tới $27A + 8B + 8C - 23G - 14K - 17L - 19R - X + 13$ đơn vị. Các vòng lặp kiểm tra bit có thể được làm cho chạy nhanh hơn đôi chút, như chỉ ra trong bài tập 34, với cái giá phải trả là một chương trình phức tạp hơn. Cũng có thể tăng tốc độ của đổi chỗ theo cơ số bằng cách sử dụng chèn trực tiếp mỗi khi $r - l$ đủ nhỏ, giống như chúng ta đã làm trong Thuật toán Q; nhưng chúng ta sẽ không dừng lại lâu ở những tinh chỉnh này.

Để phân tích thời gian chạy của đổi chỗ theo cơ số, có hai loại dữ liệu đầu vào tự nhiên gợi ra. Chúng ta có thể

- **i)** giả sử rằng $N = 2^m$ và các khóa cần sắp xếp chỉ đơn giản là các số nguyên $0, 1, 2, \dots, 2^m - 1$ theo thứ tự ngẫu nhiên; hoặc
- **ii)** giả sử rằng $m = \infty$ (độ chính xác không giới hạn) và các khóa cần sắp xếp là các số thực có phân phối đều độc lập trong $[0\,.\,.\,1)$.

Phân tích cho trường hợp (i) tương đối dễ, nên nó được để lại làm bài tập cho độc giả (xem bài tập 35). Trường hợp (ii) tương đối khó, nên nó *cũng* được để lại làm bài tập (xem bài tập 38). Bảng sau đây cho thấy các xấp xỉ thô cho kết quả của các phân tích này:
$$
\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}l}
\text{Đại lượng} & \text{Trường hợp (i)} & \text{Trường hợp (ii)} \\[4pt]
A & N & \alpha N \\[2pt]
B & \frac{1}{4}N \lg N & \frac{1}{4}N \lg N \\[2pt]
C & N \lg N & N \lg N \\[2pt]
G & \frac{1}{2}N & 0 \\[2pt]
K & 0 & \frac{1}{2}N \\[2pt]
L & 0 & \frac{1}{2}(\alpha - 1)N \\[2pt]
R & 0 & \frac{1}{2}(\alpha - 1)N \\[2pt]
S & \frac{1}{2}N & \frac{1}{2}N \\[2pt]
X & \frac{1}{2}N & \frac{1}{4}(\alpha + 1)N
\end{array}
\tag{30}
$$
Ở đây $\alpha = 1/\ln 2 \approx 1.4427$. Hãy chú ý rằng số lượng trung bình các phép đổi chỗ, số lần kiểm tra bit, và số lần truy cập ngăn xếp về bản chất là như nhau đối với cả hai loại dữ liệu, ngay cả khi trường hợp (ii) mất nhiều hơn khoảng $44$ phần trăm số giai đoạn. Chương trình MIX của chúng ta mất xấp xỉ $14.4\, N \ln N$ đơn vị thời gian, xét về trung bình, để sắp xếp $N$ phần tử trong trường hợp (ii), và con số này có thể được cắt giảm xuống còn khoảng $11.5\, N \ln N$ nếu sử dụng gợi ý của bài tập 34; con số tương ứng của Chương trình Q là $11.7\, N \ln N$, có thể được giảm xuống còn khoảng $10.6\, N \ln N$ nếu sử dụng đề xuất trung vị của ba phần tử của Singleton.

Như vậy sắp xếp đổi chỗ theo cơ số mất thời gian xấp xỉ bằng với quicksort, xét về trung bình, khi sắp xếp dữ liệu có phân phối đều; trên một số máy tính nó thực ra còn nhanh hơn quicksort một chút. Bài tập 53 chỉ ra quá trình này chậm đi đến mức nào đối với một phân phối không đều. Điều quan trọng cần lưu ý là toàn bộ phân tích của chúng ta đều dựa trên giả định rằng các khóa là phân biệt; *đổi chỗ theo cơ số như được định nghĩa ở trên không đặc biệt hiệu quả khi có mặt các khóa bằng nhau*, bởi vì nó phải trải qua nhiều giai đoạn tốn thời gian cố gắng tách các tập hợp khóa giống hệt nhau

<!-- [Vol. 3 | Book Page 128 | PDF Page 139] -->

trước khi $b$ trở nên $> m$. Một cách hợp lý để khắc phục nhược điểm này được gợi ý trong lời giải của bài tập 40.

Cả đổi chỗ theo cơ số lẫn quicksort về bản chất đều dựa trên ý tưởng phân hoạch. Các bản ghi được đổi chỗ cho đến khi tệp được tách thành hai phần: một tệp con bên trái, trong đó mọi khóa đều $\le K$, với một $K$ nào đó, và một tệp con bên phải trong đó mọi khóa đều $\ge K$. Quicksort chọn $K$ là một khóa thực sự có trong tệp, trong khi đổi chỗ theo cơ số về bản chất chọn một khóa giả $K$ dựa trên các biểu diễn nhị phân. Xét trên quan điểm lịch sử, đổi chỗ theo cơ số đã được khám phá bởi P. Hildebrandt, H. Isbitz, H. Rising, và J. Schwartz [*JACM* **6** (1959), 156–163], sớm hơn khoảng một năm so với quicksort. Các lược đồ phân hoạch khác cũng có thể thực hiện được; ví dụ, John McCarthy đã đề xuất đặt $K \approx \frac{1}{2}(u + v)$, nếu biết tất cả các khóa đều nằm giữa $u$ và $v$. Yihsiao Wang đã đề xuất dùng trung bình cộng của ba giá trị khóa như trong (28) làm ngưỡng để phân hoạch; ông đã chứng minh rằng số phép so sánh cần thiết để sắp xếp dữ liệu ngẫu nhiên có phân phối đều khi đó sẽ tiệm cận với $1.082\, N \lg N$.

Một chiến lược phân hoạch khác nữa đã được M. H. van Emden đề xuất [*CACM* **13** (1970), 563–567]: Thay vì chọn trước $K$, chúng ta "học" xem một giá trị $K$ tốt có thể là gì, bằng cách theo dõi $K' = \max(K_l, \dots, K_i)$ và $K'' = \min(K_j, \dots, K_r)$ khi việc phân hoạch diễn ra. Chúng ta có thể tăng $i$ cho đến khi gặp một khóa lớn hơn $K'$, sau đó giảm $j$ cho đến khi gặp một khóa nhỏ hơn $K''$, rồi đổi chỗ và/hoặc điều chỉnh $K'$ và $K''$. Các thử nghiệm thực nghiệm trên phương pháp "sắp xếp đổi chỗ theo khoảng" (interval-exchange sort) này chỉ ra rằng nó hơi chậm hơn một chút so với quicksort; thời gian chạy của nó dường như khó phân tích đến mức một lời giải thích lý thuyết thỏa đáng sẽ không bao giờ được tìm ra, đặc biệt là vì các tệp con sau khi phân hoạch không còn ở thứ tự ngẫu nhiên nữa.

Một sự tổng quát hóa của đổi chỗ theo cơ số cho các cơ số lớn hơn $2$ được thảo luận trong Mục 5.2.5.

**\*Các phương pháp tiệm cận.** Việc phân tích các thuật toán sắp xếp đổi chỗ dẫn đến một số bài toán toán học đặc biệt giàu tính gợi mở, giúp chúng ta học hỏi thêm về cách tìm dáng điệu tiệm cận của các hàm. Ví dụ, chúng ta đã bắt gặp hàm
$$
W_n = \frac{1}{n!} \sum_{0 \le r < s \le n} s!\, r^{n-s} \tag{31}
$$
trong (9), khi phân tích sắp xếp nổi bọt; giá trị tiệm cận của nó là bao nhiêu?

Chúng ta có thể tiến hành giống như trong nghiên cứu về số lượng phép đối hợp, Phương trình 5.1.4–(41); độc giả sẽ thấy hữu ích nếu ôn lại cuộc thảo luận ở cuối Mục 5.1.4 trước khi đọc tiếp.

Việc xem xét (31) cho thấy rằng đóng góp ứng với $s = n$ lớn hơn đóng góp ứng với $s = n - 1$, v.v.; điều này gợi ý việc thay $s$ bởi $n - s$. Trên thực tế, chúng ta sớm nhận ra rằng thuận tiện nhất là sử dụng các phép thế $t = n - s + 1$, $m = n + 1$, sao cho (31) trở thành
$$
\frac{1}{m} W_{m-1} = \frac{1}{m!} \sum_{1 \le t < m} (m - t)! \sum_{0 \le r < m - t} r^{t-1}. \tag{32}
$$

<!-- [Vol. 3 | Book Page 129 | PDF Page 140] -->

Tổng bên trong có một chuỗi tiệm cận quen thuộc thu được từ công thức lấy tổng Euler, cụ thể là
$$
\begin{aligned}
\sum_{0 \le r < N} r^{t-1} &= \frac{N^t}{t} - \frac{1}{2}(N^{t-1} - \delta_{t1}) + \frac{B_2}{2!}(t - 1)(N^{t-2} - \delta_{t2}) + \cdots \\
&= \frac{1}{t} \sum_{j=0}^k \binom{t}{j} B_j (N^{t-j} - \delta_{tj}) + O(N^{t-k})
\end{aligned}
\tag{33}
$$
(xem bài tập 1.2.11.2–4); do đó bài toán của chúng ta quy về việc nghiên cứu các tổng có dạng
$$
\frac{1}{m!} \sum_{1 \le t < m} (m - t)!\,(m - t)^t t^k, \qquad k \ge -1. \tag{34}
$$
Cũng như trong Mục 5.1.4, chúng ta có thể chỉ ra rằng giá trị của số hạng lấy tổng này là không đáng kể, $O(\exp(-n^\delta))$, mỗi khi $t$ lớn hơn $m^{1/2+\epsilon}$; do đó chúng ta có thể đặt $t = O(m^{1/2+\epsilon})$ và thay thế các giai thừa bằng xấp xỉ Stirling:
$$
\begin{aligned}
&\frac{(m - t)!\,(m - t)^t}{m!} \\
&\qquad = \sqrt{1 - \frac{t}{m}} \exp\!\left(\frac{t}{12m^2} - \left(\frac{t^2}{2m} + \frac{t^3}{3m^2} + \frac{t^4}{4m^3} + \frac{t^5}{5m^4}\right) + O(m^{-2+6\epsilon})\right).
\end{aligned}
$$
Vì vậy chúng ta quan tâm đến giá trị tiệm cận của
$$
r_k(m) = \sum_{1 \le t < m} e^{-t^2/2m} t^k, \qquad k \ge -1. \tag{35}
$$
Tổng này cũng có thể được mở rộng ra toàn bộ miền $1 \le t < \infty$ mà không làm thay đổi giá trị tiệm cận của nó, bởi vì các giá trị ứng với $t > m^{1/2+\epsilon}$ là không đáng kể.

Đặt $g_k(x) = x^k e^{-x^2}$ và $f_k(x) = g_k(x/\sqrt{2m})$. Khi $k \ge 0$, công thức lấy tổng Euler cho chúng ta biết rằng
$$
\begin{aligned}
\sum_{0 \le t < m} f_k(t) &= \int_0^m f_k(x)\,dx + \sum_{j=1}^p \frac{B_j}{j!}\bigl(f_k^{(j-1)}(m) - f_k^{(j-1)}(0)\bigr) + R_p, \\
R_p &= \frac{(-1)^{p+1}}{p!} \int_0^m B_p(\{x\}) f_k^{(p)}(x)\,dx \\
&= \left(\frac{1}{\sqrt{2m}}\right)^p O\!\left(\int_0^\infty \bigl|g_k^{(p)}(y)\bigr|\,dy\right) = O(m^{-p/2});
\end{aligned}
\tag{36}
$$
do đó chúng ta có thể thu được một chuỗi tiệm cận cho $r_k(m)$ mỗi khi $k \ge 0$ bằng cách sử dụng về cơ bản cùng những ý tưởng mà chúng ta đã dùng trước đây. Nhưng khi $k = -1$ thì phương pháp này thất bại, bởi vì $f_{-1}(0)$ không xác định; chúng ta cũng không thể chỉ đơn giản lấy tổng từ $1$ đến $m$, bởi vì các phần dư không cho ra các lũy thừa ngày càng nhỏ hơn của $m$ khi cận dưới là $1$. (Đây là điểm mấu chốt của vấn đề, và độc giả nên dừng lại đôi chút để cảm nhận rõ bài toán trước khi đọc tiếp.)

<!-- [Vol. 3 | Book Page 130 | PDF Page 141] -->

Để hóa giải thế tiến thoái lưỡng nan này, chúng ta có thể định nghĩa $g_{-1}(x) = (e^{-x^2} - 1)/x$ và $f_{-1} = g_{-1}(x/\sqrt{2m})$; khi đó $f_{-1}(0) = 0$, và $r_{-1}(m)$ có thể thu được từ $\sum_{0 \le t < m} f_{-1}(t)$ theo một cách đơn giản. Phương trình (36) lúc này hợp lệ đối với $k = -1$, và tích phân còn lại đã rất quen thuộc,
$$
\begin{aligned}
\frac{2}{\sqrt{2m}} \int_0^m f_{-1}(x)\,dx &= 2 \int_0^m \frac{e^{-x^2/2m} - 1}{x}\,dx = \int_0^{m/2} \frac{e^{-y} - 1}{y}\,dy \\
&= \int_0^1 \frac{e^{-y} - 1}{y}\,dy + \int_1^{m/2} \frac{e^{-y}}{y}\,dy - \ln \frac{m}{2} \\
&= -\gamma - \ln m + \ln 2 + O(e^{-m/2}),
\end{aligned}
$$
theo bài tập 43.

Bây giờ chúng ta đã có đủ các sự kiện và công thức để tính ra đáp số,
$$
W_n = \frac{1}{2}m \ln m + \frac{1}{2}(\gamma + \ln 2)m - \frac{2}{3}\sqrt{2\pi m} + \frac{49}{36} + O(n^{-1/2}), \quad m = n + 1, \tag{37}
$$
như được chỉ ra trong bài tập 44. Điều này hoàn tất phân tích của chúng ta về sắp xếp nổi bọt.

Đối với việc phân tích sắp xếp đổi chỗ theo cơ số, chúng ta cần biết giá trị tiệm cận của tổng hữu hạn
$$
U_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{1}{2^{k-1} - 1} \tag{38}
$$
khi $n \to \infty$. Câu hỏi này hóa ra khó hơn bất kỳ bài toán tiệm cận nào khác mà chúng ta đã gặp cho đến nay; các phương pháp sơ cấp như khai triển chuỗi lũy thừa, công thức lấy tổng Euler, v.v., đều tỏ ra không đủ sức. Cách suy diễn sau đây đã được N. G. de Bruijn gợi ý.

Để khử hiệu ứng triệt tiêu lẫn nhau của các thừa số lớn $\binom{n}{k}(-1)^k$ trong (38), chúng ta bắt đầu bằng cách viết lại tổng dưới dạng một chuỗi vô hạn
$$
U_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \sum_{j \ge 1} \left(\frac{1}{2^{k-1}}\right)^j = \sum_{j \ge 1} \bigl(2^j(1 - 2^{-j})^n - 2^j + n\bigr). \tag{39}
$$
Nếu chúng ta đặt $x = n/2^j$, thì số hạng lấy tổng là
$$
2^j(1 - 2^{-j})^n - 2^j + n = \frac{n}{x}\left(\left(1 - \frac{x}{n}\right)^n - 1 + x\right).
$$
Khi $x \le n^\epsilon$, chúng ta có
$$
\left(1 - \frac{x}{n}\right)^n = \exp\!\left(n \ln\left(1 - \frac{x}{n}\right)\right) = \exp\bigl(-x + x^2\, O(n^{-1})\bigr), \tag{40}
$$
và điều này gợi ý việc xấp xỉ (39) bởi
$$
T_n = \sum_{j \ge 1} \bigl(2^j e^{-n/2^j} - 2^j + n\bigr). \tag{41}
$$

<!-- [Vol. 3 | Book Page 131 | PDF Page 142] -->

Để biện minh cho xấp xỉ này, chúng ta có $U_n - T_n = X_n + Y_n$, trong đó
$$
\begin{aligned}
X_n &= \sum_{\substack{j \ge 1 \\ 2^j < n^{1-\epsilon}}} \bigl(2^j(1 - 2^{-j})^n - 2^j e^{-n/2^j}\bigr) && \text{[các số hạng ứng với $x > n^\epsilon$]} \\
&= \sum_{\substack{j \ge 1 \\ 2^j < n^{1-\epsilon}}} O(n e^{-n/2^j}) && \text{[vì $0 < 1 - 2^{-j} < e^{-2^{-j}}$]} \\
&= O(n \log n\, e^{-n^\epsilon}) && \text{[vì có $O(\log n)$ số hạng];}
\end{aligned}
$$
và
$$
\begin{aligned}
Y_n &= \sum_{\substack{j \ge 1 \\ 2^j \ge n^{1-\epsilon}}} \bigl(2^j(1 - 2^{-j})^n - 2^j e^{-n/2^j}\bigr) && \text{[các số hạng ứng với $x \le n^\epsilon$]} \\
&= \sum_{\substack{j \ge 1 \\ 2^j \ge n^{1-\epsilon}}} \left(e^{-n/2^j} \frac{n}{2^j}\, O(1)\right) && \text{[theo (40)].}
\end{aligned}
$$
Cuộc thảo luận bên dưới của chúng ta sẽ chứng minh rằng tổng sau là $O(1)$; do đó $U_n - T_n = O(1)$. (Xem bài tập 47.)

Cho đến đây chúng ta vẫn chưa áp dụng bất kỳ kỹ thuật nào thực sự khác biệt so với những kỹ thuật đã dùng trước đó. Nhưng việc nghiên cứu $T_n$ đòi hỏi một ý tưởng mới, dựa trên những nguyên lý đơn giản của lý thuyết hàm biến phức: Nếu $x$ là một số dương bất kỳ, chúng ta có
$$
e^{-x} = \frac{1}{2\pi i} \int_{1/2-i\infty}^{1/2+i\infty} \Gamma(z) x^{-z}\,dz = \frac{1}{2\pi} \int_{-\infty}^\infty \Gamma\bigl(\tfrac{1}{2} + it\bigr) x^{-(1/2+it)}\,dt. \tag{42}
$$
Để chứng minh đồng nhất thức này, hãy xét đường lấy tích phân được hiển thị trong Hình 20(a), trong đó $N$, $N'$, và $M$ lớn. Giá trị của tích phân dọc theo chu tuyến này bằng tổng các thặng dư bên trong nó, cụ thể là
$$
\sum_{0 \le k < M} x^{-(-k)} \lim_{z \to -k} (z + k)\Gamma(z) = \sum_{0 \le k < M} x^k \frac{(-1)^k}{k!}.
$$
Tích phân trên đường thẳng phía trên là $O\bigl(\int_{-\infty}^{1/2} |\Gamma(t + iN)|\, x^{-t}\,dt\bigr)$, và chúng ta có cận quen thuộc
$$
\Gamma(t + iN) = O\bigl(|t + iN|^{t-1/2} e^{-t - \pi N/2}\bigr) \qquad \text{khi } N \to \infty.
$$
[Về các tính chất của hàm gamma, xem chẳng hạn Erdélyi, Magnus, Oberhettinger, và Tricomi, *Higher Transcendental Functions* **1** (New York: McGraw–Hill, 1953), Chương 1.] Do đó tích phân trên đường thẳng phía trên hoàn toàn không đáng kể, $O\bigl(e^{-\pi N/2} \int_{-\infty}^{1/2} (N/xe)^t\,dt\bigr)$. Tích phân trên đường thẳng phía dưới cũng có hành vi vô hại tương tự. Đối với tích phân dọc theo đường thẳng bên trái, chúng ta sử dụng sự kiện là
$$
\begin{aligned}
\Gamma\bigl(\tfrac{1}{2} + it - M\bigr) &= \Gamma\bigl(\tfrac{1}{2} + it\bigr) \big/ \bigl(-M + \tfrac{1}{2} + it\bigr) \dots \bigl(-1 + \tfrac{1}{2} + it\bigr) \\
&= \Gamma\bigl(\tfrac{1}{2} + it\bigr)\, O\bigl(1/(M - 1)!\bigr);
\end{aligned}
$$

<!-- [Vol. 3 | Book Page 132 | PDF Page 143] -->

![Hình 20. Các chu tuyến lấy tích phân cho các đồng nhất thức hàm gamma.](../../assets/vol3/fig_5_2_2_20.png)

**Hình 20.** Các chu tuyến lấy tích phân cho các đồng nhất thức hàm gamma.

do đó tích phân phía bên trái là $O\bigl(x^{M-1/2}/(M - 1)!\bigr) \int_{-\infty}^\infty \bigl|\Gamma\bigl(\tfrac{1}{2} + it\bigr)\bigr|\,dt$. Vì vậy khi $M, N, N' \to \infty$, chỉ có tích phân phía bên phải còn tồn tại, và điều này chứng minh (42). Trên thực tế, (42) vẫn đúng nếu chúng ta thay $\frac{1}{2}$ bằng bất kỳ số dương nào.

Cùng lập luận đó có thể được sử dụng để suy ra nhiều hệ thức hữu ích khác liên quan đến hàm gamma. Chúng ta có thể thay $x^{-z}$ bằng các hàm khác của $z$; hoặc chúng ta có thể thay hằng số $\frac{1}{2}$ bằng các đại lượng khác. Ví dụ,
$$
\frac{1}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \Gamma(z) x^{-z}\,dz = e^{-x} - 1 + x, \tag{43}
$$
và đây chính là đại lượng then chốt trong công thức (41) của chúng ta cho $T_n$:
$$
T_n = n \sum_{j \ge 1} \frac{1}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \Gamma(z)(n/2^j)^{-1-z}\,dz. \tag{44}
$$
Tổng có thể được đưa vào bên trong dấu tích phân, bởi vì sự hội tụ của nó tuyệt đối tốt; chúng ta có
$$
\sum_{j \ge 1} (n/2^j)^w = n^w \sum_{j \ge 1} (1/2^w)^j = n^w / (2^w - 1), \qquad \text{khi } \Re(w) > 0,
$$
bởi vì $|2^w| = 2^{\Re(w)} > 1$. Do đó
$$
T_n = \frac{n}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \frac{\Gamma(z) n^{-1-z}}{2^{-1-z} - 1}\,dz, \tag{45}
$$
và công việc còn lại là tính tích phân sau này.

Lần này chúng ta lấy tích phân dọc theo một đường đi mở rộng ra xa về *bên phải*, như trong Hình 20(b). Tích phân trên đường thẳng phía trên là $O\bigl(n^{1/2} e^{-\pi N/2} \int_{-3/2}^M |M + iN|^t\,dt\bigr)$, nếu $2^{iN} \ne 1$, và tích phân trên đường thẳng phía dưới cũng không đáng kể tương tự, khi $N$ và $N'$ lớn hơn nhiều so với $M$. Tích phân trên đường thẳng bên phải là $O\bigl(n^{-1-M} \int_{-\infty}^\infty |\Gamma(M + it)|\,dt\bigr)$. Cố định $M$ và cho $N, N' \to \infty$ chỉ ra rằng $-T_n/n$ bằng $O(n^{-1-M})$ cộng với tổng các thặng dư trong miền $-3/2 < \Re(z) < M$. Nhân tử $\Gamma(z)$ có các cực điểm đơn tại $z = -1$ và $z = 0$, trong khi $n^{-1-z}$ không có cực điểm nào, và $1/(2^{-1-z} - 1)$ có các cực điểm đơn khi $z = -1 + 2\pi i k / \ln 2$.

<!-- [Vol. 3 | Book Page 133 | PDF Page 144] -->

Cực điểm kép tại $z = -1$ là khó xử lý nhất. Chúng ta có thể sử dụng hệ thức quen thuộc
$$
\Gamma(z + 1) = \exp\bigl(-\gamma z + \zeta(2)z^2/2 - \zeta(3)z^3/3 + \zeta(4)z^4/4 - \cdots\bigr),
$$
trong đó $\zeta(s) = 1^{-s} + 2^{-s} + 3^{-s} + \cdots = H_\infty^{(s)}$, để suy ra các khai triển sau đây khi $w = z + 1$ nhỏ:
$$
\begin{aligned}
\Gamma(z) = \frac{\Gamma(w + 1)}{w(w - 1)} &= -w^{-1} + (\gamma - 1) + O(w), \\
n^{-1-z} &= 1 - w \ln n + O(w^2), \\
1/(2^{-1-z} - 1) &= -w^{-1}/\ln 2 - \tfrac{1}{2} + O(w).
\end{aligned}
$$
Thặng dư tại $z = -1$ là hệ số của $w^{-1}$ trong tích của ba công thức này, cụ thể là $\frac{1}{2} - (\ln n + \gamma - 1)/\ln 2$. Cộng thêm các thặng dư khác sẽ cho công thức
$$
\frac{T_n}{n} = \frac{\ln n + \gamma - 1}{\ln 2} - \frac{1}{2} + \delta(n) + \frac{2}{n} + O(n^{-M}), \tag{46}
$$
với $M$ lớn tùy ý, trong đó $\delta(n)$ là một hàm khá kỳ lạ,
$$
\delta(n) = \frac{2}{\ln 2} \sum_{k \ge 1} \Re\bigl(\Gamma(-1 - 2\pi i k / \ln 2) \exp(2\pi i k \lg n)\bigr). \tag{47}
$$
Hãy chú ý rằng $\delta(n) = \delta(2n)$. Giá trị trung bình của $\delta(n)$ bằng không, vì giá trị trung bình của mỗi số hạng đều bằng không. (Chúng ta có thể giả sử rằng $(\lg n) \bmod 1$ có phân phối đều, xét theo các kết quả về các số dấu phẩy động trong Mục 4.2.4.) Hơn nữa, vì $|\Gamma(-1 + it)| = \bigl|\pi/\bigl(t(1 + t^2)\sinh \pi t\bigr)\bigr|^{1/2}$, không khó để chỉ ra rằng
$$
\bigl|\delta(n)\bigr| < 0.000000173; \tag{48}
$$
như vậy chúng ta có thể yên tâm bỏ qua $\delta(n)$ cho các mục đích thực tế. Tuy nhiên, đối với các mục đích lý thuyết, chúng ta không thể thu được một khai triển tiệm cận hợp lệ của $U_n$ nếu thiếu nó; đó là lý do tại sao $U_n$ là một hàm tương đối khó phân tích.

Từ định nghĩa của $T_n$ trong (41) chúng ta có thể thấy ngay lập tức rằng
$$
\frac{T_{2n}}{2n} = \frac{T_n}{n} + 1 - \frac{1}{n} + \frac{e^{-n}}{n}. \tag{49}
$$
Do đó số hạng sai số $O(n^{-M})$ trong (46) là thiết yếu; nó không thể được thay thế bằng không. Tuy nhiên, bài tập 54 trình bày một cách tiếp cận khác cho việc phân tích, giúp tránh các số hạng sai số như vậy bằng cách suy ra một chuỗi hội tụ khá kỳ lạ.

Tóm lại, chúng ta đã suy ra được dáng điệu của tổng khó (38):
$$
U_n = n \lg n + n\left(\frac{\gamma - 1}{\ln 2} - \frac{1}{2} + \delta(n)\right) + O(1). \tag{50}
$$
Phương pháp hàm gamma mà chúng ta đã sử dụng để thu được kết quả này là một trường hợp riêng của kỹ thuật tổng quát về *biến đổi Mellin* (Mellin transforms), vốn cực kỳ hữu ích trong việc nghiên cứu các hệ thức truy hồi định hướng theo cơ số. Các ví dụ khác của cách tiếp cận này

<!-- [Vol. 3 | Book Page 134 | PDF Page 145] -->

có thể được tìm thấy trong các bài tập 51–53 và trong Mục 6.3. Một bài giới thiệu xuất sắc về biến đổi Mellin và các ứng dụng của chúng vào phân tích thuật toán đã được trình bày bởi P. Flajolet, X. Gourdon, và P. Dumas trong *Theoretical Computer Science* **144** (1995), 3–58.

### BÀI TẬP

- **1.** $[M20]$ Giả sử $a_1 \dots a_n$ là một hoán vị của $\{1, \dots, n\}$, và giả sử $i$ và $j$ là các chỉ số sao cho $i < j$ và $a_i > a_j$. Gọi $a'_1 \dots a'_n$ là hoán vị thu được từ $a_1 \dots a_n$ bằng cách đổi chỗ $a_i$ và $a_j$. Liệu $a'_1 \dots a'_n$ có thể có nhiều nghịch thế hơn $a_1 \dots a_n$ hay không?
- ► **2.** $[M25]$ (a) Số phép đổi chỗ tối thiểu để sắp xếp hoán vị $3\ 7\ 6\ 9\ 8\ 1\ 4\ 5\ 2$ là bao nhiêu? (b) Tổng quát, cho bất kỳ hoán vị $\pi = a_1 \dots a_n$ nào của $\{1, \dots, n\}$, gọi $\text{xch}(\pi)$ là số phép đổi chỗ tối thiểu sẽ sắp xếp $\pi$ theo thứ tự tăng dần. Hãy biểu diễn $\text{xch}(\pi)$ theo các đặc trưng "đơn giản hơn" của $\pi$. (Xem bài tập 5.1.4–41 để biết một cách khác để đo mức độ lộn xộn của một hoán vị.)
- **3.** $[10]$ Thuật toán sắp xếp nổi bọt B có phải là một thuật toán sắp xếp ổn định không?
- **4.** $[M23]$ Nếu $t = 1$ ở bước B4, chúng ta thực ra có thể kết thúc Thuật toán B ngay lập tức, bởi vì bước B2 tiếp theo sẽ không làm điều gì có ích cả. Xác suất để xảy ra $t = 1$ ở bước B4 khi sắp xếp một hoán vị ngẫu nhiên là bao nhiêu?
- **5.** $[M25]$ Gọi $b_1\, b_2 \dots b_n$ là bảng nghịch thế cho hoán vị $a_1\, a_2 \dots a_n$. Hãy chỉ ra rằng giá trị của $\text{BOUND}$ sau $r$ lượt của sắp xếp nổi bọt là $\max\,\{b_i + i \mid b_i \ge r\} - r$, với $0 \le r \le \max\,(b_1, \dots, b_n)$.
- **6.** $[M22]$ Giả sử $a_1 \dots a_n$ là một hoán vị của $\{1, \dots, n\}$ và gọi $a'_1 \dots a'_n$ là nghịch đảo của nó. Hãy chỉ ra rằng số lượt để sắp xếp nổi bọt $a_1 \dots a_n$ là $1 + \max\,(a'_1 - 1, a'_2 - 2, \dots, a'_n - n)$.
- **7.** $[M28]$ Tính độ lệch chuẩn của số lượt đối với sắp xếp nổi bọt, và biểu diễn nó theo $n$ cùng hàm $P(n)$. [Xem các Phương trình (6) và (7).]
- **8.** $[M24]$ Suy ra Phương trình (8).
- **9.** $[M48]$ Phân tích số lượt và số phép so sánh trong thuật toán sắp xếp lắc cocktail. *Lưu ý:* Xem bài tập 5.4.8–9 để biết một phần thông tin.
- **10.** $[M26]$ Giả sử $a_1\, a_2 \dots a_n$ là một hoán vị có thứ tự bước $2$ của $\{1, 2, \dots, n\}$.
  - **a)** Tọa độ hai đầu mút của bước thứ $a_i$ của đường đi trên lưới tương ứng là gì? (Xem Hình 11 ở trang 87.)
  - **b)** Chứng minh rằng phép so sánh/đổi chỗ của $a_1 : a_2$, $a_3 : a_4$, $\dots$ tương ứng với việc gấp đường đi qua đường chéo, như trong Hình 18(b).
  - **c)** Chứng minh rằng phép so sánh/đổi chỗ của $a_2 : a_{2+d}$, $a_4 : a_{4+d}$, $\dots$ tương ứng với việc gấp đường đi qua một đường thẳng nằm thấp hơn đường chéo $m$ đơn vị, như trong các Hình 18(c), (d), và (e), khi $d = 2m - 1$.
- ► **11.** $[M25]$ Hoán vị nào của $\{1, 2, \dots, 16\}$ làm cực đại hóa số phép đổi chỗ được thực hiện bởi thuật toán của Batcher?
- **12.** $[24]$ Hãy viết một chương trình MIX cho Thuật toán M, giả sử rằng MIX là một máy tính nhị phân có các phép toán `AND`, `SRB`. Chương trình của bạn mất bao nhiêu thời gian để sắp xếp mười sáu bản ghi trong Bảng 1?
- **13.** $[10]$ Phương pháp của Batcher có phải là một thuật toán sắp xếp ổn định không?

<!-- [Vol. 3 | Book Page 135 | PDF Page 146] -->

- **14.** $[M21]$ Gọi $c(N)$ là số phép so sánh khóa được sử dụng để sắp xếp $N$ phần tử bằng phương pháp của Batcher; đây là số lần bước M4 được thực hiện.
  - **a)** Chỉ ra rằng $c(2^t) = 2c(2^{t-1}) + (t - 1)2^{t-1} + 1$, với $t \ge 1$.
  - **b)** Tìm một biểu thức đơn giản cho $c(2^t)$ như một hàm của $t$. *Gợi ý:* Xét dãy $x_t = c(2^t)/2^t$.
- **15.** $[M38]$ Mục tiêu của bài tập này là phân tích hàm $c(N)$ của bài tập 14, và tìm một công thức cho $c(N)$ khi $N = 2^{e_1} + 2^{e_2} + \cdots + 2^{e_r}$, $e_1 > e_2 > \cdots > e_r \ge 0$.
  - **a)** Đặt $a(N) = c(N + 1) - c(N)$. Chứng minh rằng $a(2n) = a(n) + \lfloor \lg(2n) \rfloor$, và $a(2n + 1) = a(n) + 1$; do đó
$$
a(N) = \binom{e_1 + 1}{2} - r(e_1 - 1) + (e_1 + e_2 + \cdots + e_r).
$$
  - **b)** Đặt $x(n) = a(n) - a(\lfloor n/2 \rfloor)$, sao cho $a(n) = x(n) + x(\lfloor n/2 \rfloor) + x(\lfloor n/4 \rfloor) + \cdots$. Đặt $y(n) = x(1) + x(2) + \cdots + x(n)$; và đặt $z(2n) = y(2n) - a(n)$, $z(2n + 1) = y(2n + 1)$. Chứng minh rằng $c(N + 1) = z(N) + 2z(\lfloor N/2 \rfloor) + 4z(\lfloor N/4 \rfloor) + \cdots$.
  - **c)** Chứng minh rằng $y(N) = N + (\lfloor N/2 \rfloor + 1)(e_1 - 1) - 2^{e_1} + 2$.
  - **d)** Bây giờ hãy ghép mọi thứ lại với nhau và tìm một công thức cho $c(N)$ theo các số mũ $e_j$, khi giữ $r$ cố định.
- **16.** $[HM42]$ Tìm giá trị tiệm cận của số phép đổi chỗ *trung bình* xảy ra khi áp dụng phương pháp của Batcher cho một hoán vị ngẫu nhiên của $N$ phần tử phân biệt, giả sử rằng $N$ là một lũy thừa của hai.
- ► **17.** $[20]$ Ở chỗ nào trong Thuật toán Q chúng ta sử dụng sự kiện $K_0$ và $K_{N+1}$ có các giá trị được giả định trong (13)?
- ► **18.** $[20]$ Giải thích quá trình tính toán diễn ra như thế nào trong Thuật toán Q khi tất cả các khóa đầu vào đều bằng nhau. Điều gì sẽ xảy ra nếu các dấu "$<$" ở các bước Q3 và Q4 được đổi thành "$\le$"?
- **19.** $[15]$ Liệu Thuật toán Q có còn hoạt động đúng đắn hay không nếu sử dụng một hàng đợi (vào trước ra trước) thay vì một ngăn xếp (vào sau ra trước)?
- **20.** $[M20]$ Số lượng phần tử lớn nhất có thể cùng lúc nằm trên ngăn xếp trong Thuật toán Q là bao nhiêu, tính theo một hàm của $M$ và $N$?
- **21.** $[20]$ Giải thích tại sao pha phân hoạch đầu tiên của Thuật toán Q lại mất số phép so sánh và số phép đổi chỗ được chỉ định trong (17), khi các khóa là phân biệt.
- **22.** $[M25]$ Gọi $p_{kN}$ là xác suất để đại lượng $A$ trong (16) bằng $k$, khi áp dụng Thuật toán Q cho một hoán vị ngẫu nhiên của $\{1, 2, \dots, N\}$, và gọi $A_N(z) = \sum_k p_{kN} z^k$ là hàm sinh tương ứng. Chứng minh rằng $A_N(z) = 1$ với $N \le M$, và $A_N(z) = z\bigl(\sum_{1 \le s \le N} A_{s-1}(z) A_{N-s}(z)\bigr)/N$ với $N > M$. Hãy tìm các hệ thức truy hồi tương tự xác định các phân phối xác suất khác $B_N(z)$, $C_N(z)$, $D_N(z)$, $E_N(z)$, $S_N(z)$.
- **23.** $[M23]$ Gọi $A_N$, $B_N$, $D_N$, $E_N$, $S_N$ là các giá trị trung bình của các đại lượng tương ứng trong (16), khi sắp xếp một hoán vị ngẫu nhiên của $\{1, 2, \dots, N\}$. Hãy tìm các hệ thức truy hồi cho các đại lượng này, tương tự như (18); và giải các hệ thức truy hồi đó để thu được (25).
- **24.** $[M21]$ Thuật toán Q hiển nhiên thực hiện nhiều hơn một vài phép so sánh so với mức cần thiết, bởi vì chúng ta có thể có $i = j$ ở bước Q3 và thậm chí $i > j$ ở bước Q4. Trung bình sẽ có bao nhiêu phép so sánh $C_N$ được thực hiện nếu chúng ta tránh mọi phép so sánh khi $i \ge j$?

<!-- [Vol. 3 | Book Page 136 | PDF Page 147] -->

- **25.** $[M20]$ Khi các khóa đầu vào là các số $1\ 2 \dots N$ theo đúng thứ tự, giá trị chính xác của các đại lượng $A$, $B$, $C$, $D$, $E$, và $S$ trong thời gian chạy của Chương trình Q là bao nhiêu? (Giả sử rằng $N > M$.)
- ► **26.** $[M24]$ Hãy xây dựng một tệp đầu vào làm cho Chương trình Q chạy còn chậm hơn cả trong bài tập 25. (Hãy cố gắng tìm một trường hợp thực sự tồi tệ.)
- **27.** $[M28]$ (R. Sedgewick.) Xét trường hợp *tốt nhất* của Thuật toán Q: Tìm một hoán vị của $\{1, 2, \dots, 23\}$ mất ít thời gian nhất để sắp xếp khi $N = 23$ và $M = 3$.
- **28.** $[M26]$ Tìm hệ thức truy hồi tương tự như (20) được thỏa mãn bởi số phép so sánh trung bình trong sửa đổi của Singleton đối với Thuật toán Q (chọn $s$ là trung vị của $\{K_1, K_{\lfloor(N+1)/2\rfloor}, K_N\}$ thay vì $s = K_1$).
- **29.** $[HM40]$ Tiếp tục bài tập 28, hãy tìm giá trị tiệm cận của số phép so sánh trong phương pháp "trung vị của ba phần tử" của Singleton.
- ► **30.** $[25]$ (P. Shackleton.) Khi các *khóa nhiều từ* (multiword keys) đang được sắp xếp, nhiều phương pháp sắp xếp trở nên ngày càng chậm hơn khi tệp tiến gần đến thứ tự cuối cùng của nó, bởi vì các khóa bằng nhau và gần bằng nhau đòi hỏi phải kiểm tra nhiều từ để xác định thứ tự từ điển thích hợp. (Xem bài tập 5–5.) Các tệp nảy sinh trong thực tế thường liên quan đến những khóa như vậy, nên hiện tượng này có thể có tác động đáng kể đến thời gian sắp xếp.

  Hãy giải thích cách mở rộng Thuật toán Q để tránh khó khăn này; bên trong một tệp con mà $k$ từ đứng đầu được biết là có giá trị không đổi đối với mọi khóa, chỉ có các từ thứ $(k + 1)$ của các khóa mới cần được kiểm tra.
- ► **31.** $[20]$ (C. A. R. Hoare.) Giả sử rằng, thay vì sắp xếp toàn bộ tệp, chúng ta chỉ muốn xác định phần tử nhỏ thứ $m$ của một tập hợp cho trước gồm $n$ phần tử. Hãy chỉ ra rằng quicksort có thể được điều chỉnh cho mục đích này, giúp tránh được nhiều phép tính cần thiết khi thực hiện một phép sắp xếp đầy đủ.
- **32.** $[M40]$ Tìm một biểu thức dạng đóng đơn giản cho $C_{nm}$, số phép so sánh khóa trung bình cần thiết để chọn phần tử nhỏ thứ $m$ trong $n$ phần tử bằng phương pháp "tìm nhanh" (quickfind) của bài tập 31. (Để đơn giản, cho $M = 1$; nghĩa là đừng giả sử việc sử dụng một kỹ thuật đặc biệt cho các tệp con ngắn.) Dáng điệu tiệm cận của $C_{(2m-1)m}$, số phép so sánh trung bình cần thiết để tìm trung vị của $2m - 1$ phần tử bằng phương pháp của Hoare, là gì?
- ► **33.** $[15]$ Hãy thiết kế một thuật toán sắp xếp lại tất cả các số trong một bảng cho trước sao cho tất cả các giá trị *âm* đều đứng trước tất cả các giá trị không âm. (Các phần tử không cần phải được sắp xếp hoàn toàn, chỉ cần được tách biệt giữa âm và không âm.) Thuật toán của bạn cần sử dụng số phép đổi chỗ tối thiểu có thể.
- **34.** $[20]$ Làm thế nào để có thể tăng tốc các vòng lặp kiểm tra bit của phương pháp đổi chỗ theo cơ số (ở các bước từ R3 đến R6)?
- **35.** $[M23]$ Phân tích giá trị của các tần suất $A$, $B$, $C$, $G$, $K$, $L$, $R$, $S$, và $X$ nảy sinh trong sắp xếp đổi chỗ theo cơ số khi sử dụng "đầu vào trường hợp (i)".
- **36.** $[M27]$ Cho một dãy số $\langle a_n \rangle = a_0, a_1, a_2, \dots$, định nghĩa *biến đổi nhị thức* (binomial transform) của nó $\langle \hat{a}_n \rangle = \hat{a}_0, \hat{a}_1, \hat{a}_2, \dots$ theo quy tắc
$$
\hat{a}_n = \sum_k \binom{n}{k} (-1)^k a_k.
$$
  - **a)** Chứng minh rằng $\langle \hat{\hat{a}}_n \rangle = \langle a_n \rangle$.
  - **b)** Tìm các biến đổi nhị thức của các dãy $\langle 1 \rangle$; $\langle n \rangle$; $\bigl\langle \binom{n}{m} \bigr\rangle$, với $m$ cố định; $\langle a^n \rangle$, với $a$ cố định; $\bigl\langle \binom{n}{m} a^n \bigr\rangle$, với $a$ và $m$ cố định.

<!-- [Vol. 3 | Book Page 137 | PDF Page 148] -->

  - **c)** Giả sử rằng một dãy $\langle x_n \rangle$ thỏa mãn hệ thức
$$
x_n = a_n + 2^{1-n} \sum_{k \ge 2} \binom{n}{k} x_k, \qquad \text{với } n \ge 2; \qquad x_0 = x_1 = a_0 = a_1 = 0.
$$
    Chứng minh rằng nghiệm của hệ thức truy hồi này là
$$
x_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{2^{k-1} \hat{a}_k}{2^{k-1} - 1} = a_n + \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{\hat{a}_k}{2^{k-1} - 1}.
$$
- **37.** $[M28]$ Xác định tất cả các dãy $\langle a_n \rangle$ sao cho $\langle \hat{a}_n \rangle = \langle a_n \rangle$, theo nghĩa của bài tập 36.
- ► **38.** $[M30]$ Tìm $A_N$, $B_N$, $C_N$, $G_N$, $K_N$, $L_N$, $R_N$, và $X_N$, các giá trị trung bình của các đại lượng trong (29), khi áp dụng đổi chỗ theo cơ số cho "đầu vào trường hợp (ii)". Biểu diễn câu trả lời của bạn theo $N$ và các đại lượng
$$
U_n = \sum_{k \ge 2} \binom{n}{k} \frac{(-1)^k}{2^{k-1} - 1} \qquad V_n = \sum_{k \ge 2} \binom{n}{k} \frac{(-1)^k k}{2^{k-1} - 1} = n(U_n - U_{n-1}).
$$
  [*Gợi ý:* Xem bài tập 36.]
- **39.** $[20]$ Các kết quả hiển thị trong (30) chỉ ra rằng sắp xếp đổi chỗ theo cơ số bao gồm khoảng $1.44N$ giai đoạn phân hoạch khi nó được áp dụng cho đầu vào ngẫu nhiên. Hãy chứng minh rằng quicksort sẽ không bao giờ đòi hỏi nhiều hơn $N$ giai đoạn; và giải thích tại sao đổi chỗ theo cơ số lại thường vượt quá con số đó.
- **40.** $[21]$ Giải thích cách sửa đổi Thuật toán R sao cho nó làm việc với hiệu quả hợp lý khi sắp xếp các tệp chứa nhiều khóa bằng nhau.
- ► **41.** $[30]$ Hãy nghĩ ra một cách tốt để đổi chỗ các bản ghi $R_l \dots R_r$ sao cho chúng được phân hoạch thành ba khối, với (i) $K_k < K$ với $l \le k < i$; (ii) $K_k = K$ với $i \le k \le j$; (iii) $K_k > K$ với $j < k \le r$. Về mặt sơ đồ, cách sắp xếp cuối cùng cần có dạng
$$
\begin{array}{l@{}c@{}l@{}c@{}l@{}c@{}r}
\hline
\multicolumn{2}{|c}{\quad < K \quad} & \multicolumn{2}{|c|}{\quad = K \quad} & \multicolumn{2}{c|}{\quad > K \quad} \\
\hline
l & \phantom{\quad < K \quad} & i & \phantom{\quad = K \quad} & j & \phantom{\quad > K \quad} & r
\end{array}.
$$
- **42.** $[HM32]$ Với bất kỳ số thực $c > 0$ nào, hãy chứng minh rằng xác suất để Thuật toán Q thực hiện nhiều hơn $(c + 1)(N + 1)H_N$ phép so sánh khi sắp xếp dữ liệu ngẫu nhiên là nhỏ hơn $e^{-c}$. (Cận trên này đặc biệt thú vị khi $c$ bằng, chẳng hạn, $N^\epsilon$.)
- **43.** $[HM21]$ Chứng minh rằng $\int_0^1 y^{-1}(e^{-y} - 1)\,dy + \int_1^\infty y^{-1} e^{-y}\,dy = -\gamma$. [*Gợi ý:* Xét $\lim_{a \to 0^+} y^{a-1}$.]
- **44.** $[HM24]$ Suy ra (37) như được gợi ý trong văn bản.
- **45.** $[HM20]$ Giải thích tại sao (43) lại đúng, khi $x > 0$.
- **46.** $[HM20]$ Giá trị của $(1/2\pi i) \int_{a-i\infty}^{a+i\infty} \Gamma(z) n^{s-z}\,dz / (2^{s-z} - 1)$ là bao nhiêu, biết rằng $s$ là một số nguyên dương và $0 < a < s$?
- **47.** $[HM21]$ Chứng minh rằng $\sum_{j \ge 1} (n/2^j) e^{-n/2^j}$ là một hàm bị chặn của $n$.
- **48.** $[HM24]$ Tìm giá trị tiệm cận của đại lượng $V_n$ được định nghĩa trong bài tập 38, bằng cách sử dụng một phương pháp tương tự như cách nghiên cứu $U_n$ trong văn bản, thu lấy các số hạng cho đến cỡ $O(1)$.
- **49.** $[HM24]$ Mở rộng công thức tiệm cận (47) cho $U_n$ đến cỡ $O(n^{-1})$.
- **50.** $[HM24]$ Tìm giá trị tiệm cận của hàm
$$
U_{mn} = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{1}{m^{k-1} - 1},
$$

<!-- [Vol. 3 | Book Page 138 | PDF Page 149] -->

  khi $m$ là một số cố định bất kỳ lớn hơn $1$. (Khi $m$ là một số nguyên lớn hơn $2$, đại lượng này nảy sinh trong việc nghiên cứu các sự tổng quát hóa của đổi chỗ theo cơ số, cũng như các thuật toán tìm kiếm bộ nhớ trie của Mục 6.3.)
- ► **51.** $[HM28]$ Chỉ ra rằng cách tiếp cận hàm gamma cho các bài toán tiệm cận có thể được sử dụng thay cho công thức lấy tổng Euler để suy ra khai triển tiệm cận của đại lượng $r_k(m)$ trong (35). (Điều này cung cấp cho chúng ta một phương pháp thống nhất để nghiên cứu $r_k(m)$ với mọi $k$, mà không phải dựa vào các thủ thuật như việc đưa vào hàm $g_{-1}(x) = (e^{-x^2} - 1)/x$ trong văn bản.)
- **52.** $[HM35]$ (N. G. de Bruijn.) Dáng điệu tiệm cận của tổng
$$
S_n = \sum_{t \ge 1} \binom{2n}{n + t} d(t),
$$
  trong đó $d(t)$ là số các ước của $t$, là gì? (Như vậy, $d(1) = 1$, $d(2) = d(3) = 2$, $d(4) = 3$, $d(5) = 2$, v.v. Câu hỏi này nảy sinh liên quan đến việc phân tích một thuật toán duyệt cây, bài tập 2.3.1–11.) Hãy tìm giá trị của $S_n / \binom{2n}{n}$ đến các số hạng cỡ $O(n^{-1})$.
- **53.** $[HM42]$ Phân tích số lần kiểm tra bit và số phép đổi chỗ trung bình được thực hiện bởi đổi chỗ theo cơ số khi dữ liệu đầu vào bao gồm các số nhị phân có độ chính xác vô hạn trong $[0\,.\,.\,1)$, mà mỗi bit của chúng bằng $1$ một cách độc lập với xác suất $p$. (Trong văn bản chỉ thảo luận trường hợp $p = \frac{1}{2}$; các phương pháp chúng ta đã sử dụng có thể được tổng quát hóa cho $p$ tùy ý.) Hãy xét cụ thể trường hợp $p = 1/\phi = .61803\ldots\,$.
- **54.** $[HM24]$ (S. O. Rice.) Chỉ ra rằng $U_n$ có thể được viết thành
$$
U_n = (-1)^n \frac{n!}{2\pi i} \oint_C \frac{dz}{z(z - 1)\dots(z - n)} \frac{1}{2^{z-1} - 1},
$$
  trong đó $C$ là một đường cong kín mảnh bao quanh các điểm $2, 3, \dots, n$. Bằng cách biến đổi $C$ thành một đường tròn lớn tùy ý có tâm tại gốc tọa độ, hãy suy ra chuỗi hội tụ
$$
U_n = \frac{(H_{n-1} - 1)n}{\ln 2} - \frac{n}{2} + 2 + \frac{2}{\ln 2} \sum_{m \ge 1} \Re\bigl(B(n + 1, -1 + ibm)\bigr),
$$
  trong đó $b = 2\pi/\ln 2$, và $B(n + 1, -1 + ibm) = \Gamma(n + 1)\Gamma(-1 + ibm)/\Gamma(n + ibm) = n! \big/ \prod_{k=0}^n (k - 1 + ibm)$.
- ► **55.** $[22]$ Chỉ ra cách sửa đổi Chương trình Q sao cho phần tử phân hoạch là trung vị của ba khóa (28).
- **56.** $[M43]$ Phân tích hành vi trung bình của các đại lượng xuất hiện trong thời gian chạy của Thuật toán Q khi chương trình đã được sửa đổi để lấy trung vị của ba phần tử như trong bài tập 55. (Xem bài tập 29.)
