<!-- [Vol. 3 | Book Page 158 | PDF Page 169] -->

# 5.2.4. Sắp xếp bằng cách trộn (Sorting by Merging)

*Trộn* (*merging*, hay *collating*) có nghĩa là kết hợp hai hay nhiều tệp đã có thứ tự thành một tệp có thứ tự duy nhất. Ví dụ, ta có thể trộn hai tệp $503\ 703\ 765$ và $087\ 512\ 677$ để thu được $087\ 503\ 512\ 677\ 703\ 765$. Một cách đơn giản để thực hiện việc này là so sánh hai phần tử nhỏ nhất, xuất phần tử nhỏ hơn ra, rồi lặp lại cùng quá trình đó. Bắt đầu với
$$\left\{\begin{array}{l}
503\ 703\ 765 \\
087\ 512\ 677
\end{array}\right.$$
ta thu được
$$087\ \left\{\begin{array}{l}
503\ 703\ 765 \\
512\ 677
\end{array}\right.$$
sau đó là
$$087\ 503\ \left\{\begin{array}{l}
703\ 765 \\
512\ 677
\end{array}\right.$$
và
$$087\ 503\ 512\ \left\{\begin{array}{l}
703\ 765 \\
677
\end{array}\right.$$
v.v. Cần phải cẩn thận đôi chút khi một trong hai tệp bị cạn hết; một mô tả chi tiết của quá trình này xuất hiện trong thuật toán dưới đây:

**Thuật toán M** (*Trộn hai đường — Two-way merge*). Thuật toán này trộn các tệp có thứ tự khác rỗng $x_1 \le x_2 \le \cdots \le x_m$ và $y_1 \le y_2 \le \cdots \le y_n$ thành một tệp duy nhất $z_1 \le z_2 \le \cdots \le z_{m+n}$.

- **M1.** [Khởi tạo.] Đặt $i \leftarrow 1$, $j \leftarrow 1$, $k \leftarrow 1$.
- **M2.** [Tìm phần tử nhỏ hơn.] Nếu $x_i \le y_j$, chuyển tới bước M3, ngược lại chuyển tới M5.

<!-- [Vol. 3 | Book Page 159 | PDF Page 170] -->

![Hình 29. Trộn $x_1 \le \cdots \le x_m$ với $y_1 \le \cdots \le y_n$.](../../assets/vol3/fig_05_29_two_way_merge.png)

- **M3.** [Xuất $x_i$.] Đặt $z_k \leftarrow x_i$, $k \leftarrow k + 1$, $i \leftarrow i + 1$. Nếu $i \le m$, quay lại M2.
- **M4.** [Truyền $y_j, \ldots, y_n$.] Đặt $(z_k, \ldots, z_{m+n}) \leftarrow (y_j, \ldots, y_n)$ và kết thúc thuật toán.
- **M5.** [Xuất $y_j$.] Đặt $z_k \leftarrow y_j$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. Nếu $j \le n$, quay lại M2.
- **M6.** [Truyền $x_i, \ldots, x_m$.] Đặt $(z_k, \ldots, z_{m+n}) \leftarrow (x_i, \ldots, x_m)$ và kết thúc thuật toán. $\blacksquare$

Chúng ta sẽ thấy trong Mục 5.3.2 rằng thủ tục trực tiếp này về bản chất là cách tốt nhất có thể để trộn trên một máy tính thông thường, khi $m \approx n$. (Mặt khác, khi $m$ nhỏ hơn nhiều so với $n$, ta có thể thiết kế các thuật toán trộn hiệu quả hơn, mặc dù nhìn chung chúng khá phức tạp.) Thuật toán M có thể được làm cho đơn giản hơn một chút mà không mất nhiều hiệu quả bằng cách đặt các phần tử lính canh (sentinel elements) $x_{m+1} = y_{n+1} = \infty$ ở cuối các tệp đầu vào, và dừng lại ngay trước khi $\infty$ được xuất ra. Để xem phân tích về Thuật toán M, hãy xem bài tập 2.

Tổng khối lượng công việc liên quan trong Thuật toán M về cơ bản tỷ lệ với $m + n$, nên rõ ràng trộn là một bài toán đơn giản hơn sắp xếp. Hơn nữa, ta có thể quy bài toán sắp xếp về bài toán trộn, bởi vì ta có thể lặp đi lặp lại việc trộn các tệp con ngày càng dài hơn cho đến khi mọi thứ đều được sắp xếp. Ta có thể coi đây là một sự mở rộng của ý tưởng sắp xếp chèn: Chèn một phần tử mới vào một tệp đã sắp xếp chính là trường hợp đặc biệt $n = 1$ của phép trộn. Nếu muốn tăng tốc quá trình chèn, ta có thể xét việc chèn nhiều phần tử cùng một lúc, “gom lô” (batching) chúng lại, và điều này dẫn một cách tự nhiên tới ý tưởng tổng quát của sắp xếp trộn (merge sorting). Xét từ góc độ lịch sử, sắp xếp trộn là một trong những phương pháp đầu tiên được đề xuất cho việc sắp xếp bằng máy tính; nó đã được John von Neumann đề xuất ngay từ năm 1945 (xem Mục 5.5).

Chúng ta sẽ nghiên cứu phép trộn một cách khá chi tiết trong Mục 5.4, liên quan đến các thuật toán sắp xếp ngoài (external sorting); mối quan tâm chính của chúng ta trong mục hiện tại là vấn đề có phần đơn giản hơn của việc sắp xếp trộn bên trong một bộ nhớ truy cập ngẫu nhiên tốc độ cao.

Bảng 1 minh họa một phép sắp xếp trộn “đốt nến từ cả hai đầu” theo cách tương tự như thủ tục quét mà ta đã sử dụng trong quicksort và sắp xếp đổi chỗ theo cơ số (radix exchange): Ta khảo sát đầu vào từ bên trái và từ bên phải, làm việc tiến dần về phía

<!-- [Vol. 3 | Book Page 160 | PDF Page 171] -->

giữa. Tạm thời bỏ qua dòng trên cùng của bảng, hãy xét phép biến đổi từ dòng 2 sang dòng 3. Ở bên trái ta có mạch tăng (ascending run) $503\ 703\ 765$; ở bên phải, đọc theo chiều sang trái, ta có mạch $087\ 512\ 677$. Trộn hai dãy này dẫn đến $087\ 503\ 512\ 677\ 703\ 765$, được đặt ở bên trái của dòng 3. Sau đó các khóa $061\ 612\ 908$ ở dòng 2 được trộn với $170\ 509\ 897$, và kết quả ($061\ 170\ 509\ 612\ 897\ 908$) được ghi ở đầu *bên phải* của dòng 3. Cuối cùng, $154\ 275\ 426\ 653$ được trộn với $653$ — phát hiện ra sự chồng lấp trước khi nó gây ra bất kỳ tổn hại nào — và kết quả được đặt ở bên trái, nối tiếp theo mạch trước đó. Dòng 2 của bảng cũng đã được hình thành theo cùng cách đó từ đầu vào ban đầu ở dòng 1.

**Bảng 1**
SẮP XẾP TRỘN HAI ĐƯỜNG TỰ NHIÊN (NATURAL TWO-WAY MERGE SORTING)

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\underline{503}\!\mid & \underline{087} & \underline{512}\!\mid & \underline{061} & \underline{908}\!\mid & \underline{170} & \underline{897}\!\mid & \underline{275} & \!\mid\overline{\underline{653}}\!\mid & \overline{426} & \overline{154} & \!\mid\overline{509} & \!\mid\overline{612} & \!\mid\overline{677} & \!\mid\overline{765} & \overline{703} \\[3pt]
\underline{503} & \underline{703} & \underline{765}\!\mid & \underline{061} & \underline{612} & \underline{908}\!\mid & \underline{154} & \underline{275} & \underline{426} & \!\mid\overline{\underline{653}}\!\mid & \!\mid\overline{897} & \overline{509} & \overline{170} & \!\mid\overline{677} & \overline{512} & \overline{087} \\[3pt]
\underline{087} & \underline{503} & \underline{512} & \underline{677} & \underline{703} & \underline{765}\!\mid & \underline{154} & \underline{275} & \underline{426} & \!\mid\overline{\underline{653}}\!\mid & \!\mid\overline{908} & \overline{897} & \overline{612} & \overline{509} & \overline{170} & \overline{061} \\[3pt]
\underline{061} & \underline{087} & \underline{170} & \underline{503} & \underline{509} & \underline{512} & \underline{612} & \underline{677} & \underline{703} & \underline{765} & \underline{897} & \!\mid\overline{\underline{908}}\!\mid & \overline{653} & \overline{426} & \overline{275} & \overline{154} \\[3pt]
\underline{061} & \underline{087} & \underline{154} & \underline{170} & \underline{275} & \underline{426} & \underline{503} & \underline{509} & \underline{512} & \underline{612} & \underline{653} & \underline{677} & \underline{703} & \underline{765} & \underline{897} & \!\mid\overline{\underline{908}}\!\mid
\end{array}$$

Các vạch thẳng đứng trong Bảng 1 biểu diễn ranh giới giữa các mạch (runs). Chúng là những điểm gọi là *bước hụt* (stepdowns), nơi một phần tử nhỏ hơn đi theo sau một phần tử lớn hơn theo chiều đọc. Ta thường gặp một tình huống nhập nhằng ở chính giữa tệp, khi ta đọc cùng một khóa từ cả hai phía; điều này không gây ra vấn đề gì nếu ta cẩn thận một chút như trong thuật toán dưới đây. Phương pháp này theo truyền thống được gọi là trộn “tự nhiên” (natural merge) bởi vì nó tận dụng các mạch xuất hiện một cách tự nhiên trong dữ liệu đầu vào của nó.

**Thuật toán N** (*Sắp xếp trộn hai đường tự nhiên — Natural two-way merge sort*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp bằng cách sử dụng hai vùng nhớ, mỗi vùng có khả năng chứa $N$ bản ghi. Để thuận tiện, ta sẽ nói rằng các bản ghi của vùng thứ hai là $R_{N+1}, \ldots, R_{2N}$, mặc dù không thực sự cần thiết rằng $R_{N+1}$ phải nằm kề sát $R_N$. Nội dung ban đầu của $R_{N+1}, \ldots, R_{2N}$ là không quan trọng. Sau khi việc sắp xếp hoàn tất, các khóa sẽ có thứ tự $K_1 \le \cdots \le K_N$.

- **N1.** [Khởi tạo.] Đặt $s \leftarrow 0$. (Khi $s = 0$, ta sẽ chuyển các bản ghi từ vùng $(R_1, \ldots, R_N)$ sang vùng $(R_{N+1}, \ldots, R_{2N})$; khi $s = 1$, ta sẽ đi theo chiều ngược lại.)
- **N2.** [Chuẩn bị cho lượt trộn (pass).] Nếu $s = 0$, đặt $i \leftarrow 1$, $j \leftarrow N$, $k \leftarrow N + 1$, $l \leftarrow 2N$; nếu $s = 1$, đặt $i \leftarrow N + 1$, $j \leftarrow 2N$, $k \leftarrow 1$, $l \leftarrow N$. (Các biến $i, j, k, l$ trỏ tới các vị trí hiện tại trong “các tệp nguồn” đang được đọc và “các tệp đích” đang được ghi.) Đặt $d \leftarrow 1$, $f \leftarrow 1$. (Biến $d$ cho biết chiều xuất dữ liệu hiện tại; $f$ được đặt bằng 0 nếu các lượt trộn tiếp theo là cần thiết.)
- **N3.** [So sánh $K_i : K_j$.] Nếu $K_i > K_j$, chuyển tới bước N8. Nếu $i = j$, đặt $R_k \leftarrow R_i$ và chuyển tới N13.

<!-- [Vol. 3 | Book Page 161 | PDF Page 172] -->

![Hình 30. Sắp xếp trộn.](../../assets/vol3/fig_05_30_merge_sorting_flowchart.png)

- **N4.** [Truyền $R_i$.] (Các bước N4–N7 tương tự như các bước M3–M4 của Thuật toán M.) Đặt $R_k \leftarrow R_i$, $k \leftarrow k + d$.
- **N5.** [Bước hụt?] Tăng $i$ lên $1$. Sau đó nếu $K_{i-1} \le K_i$, quay lại bước N3.
- **N6.** [Truyền $R_j$.] Đặt $R_k \leftarrow R_j$, $k \leftarrow k + d$.
- **N7.** [Bước hụt?] Giảm $j$ đi $1$. Sau đó nếu $K_{j+1} \le K_j$, quay lại bước N6; ngược lại chuyển tới bước N12.
- **N8.** [Truyền $R_j$.] (Các bước N8–N11 đối ngẫu với các bước N4–N7.) Đặt $R_k \leftarrow R_j$, $k \leftarrow k + d$.
- **N9.** [Bước hụt?] Giảm $j$ đi $1$. Sau đó nếu $K_{j+1} \le K_j$, quay lại bước N3.
- **N10.** [Truyền $R_i$.] Đặt $R_k \leftarrow R_i$, $k \leftarrow k + d$.
- **N11.** [Bước hụt?] Tăng $i$ lên $1$. Sau đó nếu $K_{i-1} \le K_i$, quay lại bước N10.
- **N12.** [Đổi bên.] Đặt $f \leftarrow 0$, $d \leftarrow -d$, và hoán đổi $k \leftrightarrow l$. Quay lại bước N3.
- **N13.** [Đổi vùng.] Nếu $f = 0$, đặt $s \leftarrow 1 - s$ và quay lại N2. Ngược lại việc sắp xếp đã hoàn tất; nếu $s = 0$, đặt $(R_1, \ldots, R_N) \leftarrow (R_{N+1}, \ldots, R_{2N})$. (Thao tác sao chép cuối cùng này là không cần thiết nếu ta chấp nhận việc kết quả đầu ra nằm trong $(R_{N+1}, \ldots, R_{2N})$ trong khoảng một nửa số trường hợp.) $\blacksquare$

Thuật toán này chứa một chi tiết khéo léo được giải thích trong bài tập 5.

Không khó để lập trình Thuật toán N cho máy MIX, nhưng ta có thể suy ra những sự kiện cốt yếu về hành vi của nó mà không cần xây dựng toàn bộ chương trình. Số lượng mạch tăng trong đầu vào sẽ vào khoảng $\frac{1}{2}N$, dưới các điều kiện ngẫu nhiên, vì ta có $K_i > K_{i+1}$ với xác suất $\frac{1}{2}$; thông tin chi tiết về số lượng mạch, dưới các giả thuyết hơi khác một chút, đã được thiết lập

<!-- [Vol. 3 | Book Page 162 | PDF Page 173] -->

trong Mục 5.1.3. Mỗi lượt trộn cắt giảm một nửa số lượng mạch (trừ những trường hợp bất thường như tình huống trong bài tập 6). Vì vậy số lượt trộn thường sẽ vào khoảng $\lg \frac{1}{2}N = \lg N - 1$. Mỗi lượt trộn đòi hỏi ta truyền từng bản ghi trong số $N$ bản ghi, và theo bài tập 2 thì phần lớn thời gian được dành cho các bước N3, N4, N5, N8, N9. Ta có thể phác thảo thời gian trong vòng lặp trong như sau, nếu giả sử rằng xác suất có các khóa bằng nhau là thấp:
$$\begin{array}{rlllr}
& & \text{Bước} & \text{Các phép toán} & \text{Thời gian} \\[2pt]
& & \text{N3} & \texttt{CMPA, JG, JE} & 3.5u \\
\text{Hoặc} & \smash{\left\{\vphantom{\begin{array}{l}1\\1\end{array}}\right.} & \text{N4} & \texttt{STA, INC} & 3u \\
& & \text{N5} & \texttt{INC, LDA, CMPA, JGE} & 6u \\
\text{Hoặc} & \smash{\left\{\vphantom{\begin{array}{l}1\\1\end{array}}\right.} & \text{N8} & \texttt{STX, INC} & 3u \\
& & \text{N9} & \texttt{DEC, LDX, CMPX, JGE} & 6u
\end{array}$$
Như vậy có khoảng $12.5u$ được dành cho mỗi bản ghi trong mỗi lượt trộn, và tổng thời gian chạy sẽ tiệm cận với $12.5N \lg N$, cho cả trường hợp trung bình lẫn trường hợp xấu nhất. Tốc độ này chậm hơn thời gian trung bình của quicksort, và có thể không tốt hơn heapsort đủ nhiều để biện minh cho việc tốn gấp đôi không gian bộ nhớ, vì thời gian chạy tiệm cận của Chương trình 5.2.3H không bao giờ vượt quá $18N \lg N$.

Các đường ranh giới giữa các mạch trong Thuật toán N được xác định hoàn toàn bởi các bước hụt. Điều này có ưu điểm tiềm năng là các tệp đầu vào có phần lớn thứ tự tăng dần có thể được xử lý rất nhanh, và các tệp đầu vào có phần lớn thứ tự giảm dần cũng vậy; nhưng nó làm chậm vòng lặp chính của tính toán. Thay vì kiểm tra các bước hụt, ta có thể ấn định độ dài của các mạch một cách nhân tạo, bằng cách nói rằng tất cả các mạch trong đầu vào đều có độ dài $1$, tất cả các mạch sau lượt đầu tiên (trừ mạch cuối cùng có thể ngoại lệ) đều có độ dài $2, \ldots,$ tất cả các mạch sau $k$ lượt (trừ mạch cuối cùng có thể ngoại lệ) đều có độ dài $2^k$. Phương pháp này được gọi là trộn hai đường *trực tiếp* (straight two-way merge), đối lập với trộn “tự nhiên” trong Thuật toán N.

Trộn hai đường trực tiếp rất giống với Thuật toán N, và về cơ bản nó có cùng lưu đồ; nhưng mọi thứ khác biệt đủ nhiều để tốt hơn hết là ta nên viết lại toàn bộ thuật toán một lần nữa:

**Thuật toán S** (*Sắp xếp trộn hai đường trực tiếp — Straight two-way merge sort*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp bằng cách sử dụng hai vùng nhớ như trong Thuật toán N.

- **S1.** [Khởi tạo.] Đặt $s \leftarrow 0$, $p \leftarrow 1$. (Về ý nghĩa của các biến $s, i, j, k, l$, và $d$, xem Thuật toán N. Ở đây $p$ biểu diễn kích thước của các mạch tăng sẽ được trộn ở lượt hiện tại; các biến bổ sung $q$ và $r$ sẽ theo dõi số phần tử chưa được trộn trong một mạch.)
- **S2.** [Chuẩn bị cho lượt trộn.] Nếu $s = 0$, đặt $i \leftarrow 1$, $j \leftarrow N$, $k \leftarrow N$, $l \leftarrow 2N + 1$; nếu $s = 1$, đặt $i \leftarrow N + 1$, $j \leftarrow 2N$, $k \leftarrow 0$, $l \leftarrow N + 1$. Sau đó đặt $d \leftarrow 1$, $q \leftarrow p$, $r \leftarrow p$.
- **S3.** [So sánh $K_i : K_j$.] Nếu $K_i > K_j$, chuyển tới bước S8.
- **S4.** [Truyền $R_i$.] Đặt $k \leftarrow k + d$, $R_k \leftarrow R_i$.
- **S5.** [Hết mạch?] Đặt $i \leftarrow i + 1$, $q \leftarrow q - 1$. Nếu $q > 0$, quay lại bước S3.
- **S6.** [Truyền $R_j$.] Đặt $k \leftarrow k + d$. Sau đó nếu $k = l$, chuyển tới bước S13; ngược lại đặt $R_k \leftarrow R_j$.

<!-- [Vol. 3 | Book Page 163 | PDF Page 174] -->

**Bảng 2**
SẮP XẾP TRỘN HAI ĐƯỜNG TRỰC TIẾP (STRAIGHT TWO-WAY MERGE SORTING)

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\hline
503\!\mid & \!\!087\!\mid & \!\!512\!\mid & \!\!061\!\mid & \!\!908\!\mid & \!\!170\!\mid & \!\!897\!\mid & \!\!275\,\mathbf{\Vert} & \!\!653\!\mid & \!\!426\!\mid & \!\!154\!\mid & \!\!509\!\mid & \!\!612\!\mid & \!\!677\!\mid & \!\!765\!\mid & \!\!703 \\
503\phantom{\!\mid} & 703\!\mid & \!\!512\phantom{\!\mid} & 677\!\mid & \!\!509\phantom{\!\mid} & 908\!\mid & \!\!426\phantom{\!\mid} & 897\,\mathbf{\Vert} & \!\!653\phantom{\!\mid} & 275\!\mid & \!\!170\phantom{\!\mid} & 154\!\mid & \!\!612\phantom{\!\mid} & 061\!\mid & \!\!765\phantom{\!\mid} & 087 \\
087\phantom{\!\mid} & 503\phantom{\!\mid} & 703\phantom{\!\mid} & 765\!\mid & \!\!154\phantom{\!\mid} & 170\phantom{\!\mid} & 509\phantom{\!\mid} & 908\,\mathbf{\Vert} & \!\!897\phantom{\!\mid} & 653\phantom{\!\mid} & 426\phantom{\!\mid} & 275\!\mid & \!\!677\phantom{\!\mid} & 612\phantom{\!\mid} & 512\phantom{\!\mid} & 061 \\
061\phantom{\!\mid} & 087\phantom{\!\mid} & 503\phantom{\!\mid} & 512\phantom{\!\mid} & 612\phantom{\!\mid} & 677\phantom{\!\mid} & 703\phantom{\!\mid} & 765\,\mathbf{\Vert} & \!\!908\phantom{\!\mid} & 897\phantom{\!\mid} & 653\phantom{\!\mid} & 509\phantom{\!\mid} & 426\phantom{\!\mid} & 275\phantom{\!\mid} & 170\phantom{\!\mid} & 154 \\
061\phantom{\!\mid} & 087\phantom{\!\mid} & 154\phantom{\!\mid} & 170\phantom{\!\mid} & 275\phantom{\!\mid} & 426\phantom{\!\mid} & 503\phantom{\!\mid} & 509\phantom{\!\mid} & 512\phantom{\!\mid} & 612\phantom{\!\mid} & 653\phantom{\!\mid} & 677\phantom{\!\mid} & 703\phantom{\!\mid} & 765\phantom{\!\mid} & 897\phantom{\!\mid} & 908 \\
\hline
\end{array}$$

- **S7.** [Hết mạch?] Đặt $j \leftarrow j - 1$, $r \leftarrow r - 1$. Nếu $r > 0$, quay lại bước S6; ngược lại chuyển tới S12.
- **S8.** [Truyền $R_j$.] Đặt $k \leftarrow k + d$, $R_k \leftarrow R_j$.
- **S9.** [Hết mạch?] Đặt $j \leftarrow j - 1$, $r \leftarrow r - 1$. Nếu $r > 0$, quay lại bước S3.
- **S10.** [Truyền $R_i$.] Đặt $k \leftarrow k + d$. Sau đó nếu $k = l$, chuyển tới bước S13; ngược lại đặt $R_k \leftarrow R_i$.
- **S11.** [Hết mạch?] Đặt $i \leftarrow i + 1$, $q \leftarrow q - 1$. Nếu $q > 0$, quay lại bước S10.
- **S12.** [Đổi bên.] Đặt $q \leftarrow p$, $r \leftarrow p$, $d \leftarrow -d$, và hoán đổi $k \leftrightarrow l$. Nếu $j - i < p$, quay lại bước S10; ngược lại quay lại S3.
- **S13.** [Đổi vùng.] Đặt $p \leftarrow p + p$. Nếu $p < N$, đặt $s \leftarrow 1 - s$ và quay lại S2. Ngược lại việc sắp xếp đã hoàn tất; nếu $s = 0$, đặt
$$(R_1, \ldots, R_N) \leftarrow (R_{N+1}, \ldots, R_{2N}).$$
(Thao tác sao chép vừa nêu sẽ được thực hiện khi và chỉ khi $\lceil \lg N \rceil$ là số lẻ, bất kể phân phối của đầu vào. Do đó ta có thể dự đoán trước vị trí của kết quả đầu ra đã sắp xếp, và việc sao chép thường sẽ không cần thiết.) $\blacksquare$

Một ví dụ của thuật toán này xuất hiện trong Bảng 2. Hơi đáng ngạc nhiên là phương pháp này hoạt động chính xác cả khi $N$ không phải là một lũy thừa của 2; các mạch đang được trộn không phải đều có độ dài $2^k$, thế nhưng dường như không hề có sự dự phòng nào được thực hiện cho các trường hợp ngoại lệ! (Xem bài tập 8.) Các phép kiểm tra bước hụt trước đây đã được thay thế bằng việc giảm $q$ hoặc $r$ và kiểm tra xem kết quả có bằng 0 hay không; điều này làm giảm thời gian chạy MIX tiệm cận xuống còn $11N \lg N$ đơn vị, nhanh hơn một chút so với mức ta có thể đạt được với Thuật toán N.

Trong thực tế, rất đáng để kết hợp Thuật toán S với sắp xếp chèn trực tiếp; ta có thể sắp xếp các nhóm gồm, chẳng hạn, 16 phần tử bằng sắp xếp chèn trực tiếp, thay cho bốn lượt đầu tiên của Thuật toán S, nhờ đó tránh được các thao tác quản lý sổ sách tương đối lãng phí liên quan đến các phép trộn ngắn. Như ta đã thấy với quicksort, một sự kết hợp các phương pháp như vậy không làm ảnh hưởng đến thời gian chạy tiệm cận, nhưng dù sao nó vẫn mang lại cho ta một sự cải thiện hợp lý.

Bây giờ chúng ta hãy nghiên cứu các Thuật toán N và S từ góc độ cấu trúc dữ liệu. Tại sao ta lại cần $2N$ vị trí bản ghi thay vì $N$? Lý do tương đối đơn giản: Ta phải xử lý bốn danh sách có kích thước thay đổi (hai danh sách nguồn và hai danh sách đích ở mỗi lượt); và ta đã sử dụng ý tưởng tiêu chuẩn “cùng phát triển về phía nhau” (growing

<!-- [Vol. 3 | Book Page 164 | PDF Page 175] -->

together) được thảo luận trong Mục 2.2.2, cho từng cặp danh sách được cấp phát tuần tự. Nhưng một nửa không gian bộ nhớ luôn không được sử dụng đến, và suy ngẫm một chút cho thấy ta thực sự có thể sử dụng *cấp phát liên kết* (linked allocation) cho bốn danh sách đó. Nếu ta thêm một trường liên kết vào mỗi bản ghi trong số $N$ bản ghi, ta có thể làm mọi thứ được yêu cầu bởi các thuật toán trộn bằng các thao tác liên kết đơn giản, mà hoàn toàn không cần di chuyển các bản ghi! Việc thêm $N$ trường liên kết nhìn chung tốt hơn là thêm không gian cần thiết cho $N$ bản ghi nữa, và việc giảm bớt di chuyển bản ghi cũng có thể giúp ta tiết kiệm thời gian, trừ khi bộ nhớ máy tính của chúng ta đặc biệt giỏi trong việc đọc và ghi tuần tự. Do đó chúng ta cũng nên xem xét một thuật toán trộn giống như thuật toán sau đây:

**Thuật toán L** (*Sắp xếp trộn danh sách — List merge sort*). Các bản ghi $R_1, \ldots, R_N$ được giả sử là chứa các khóa $K_1, \ldots, K_N$, cùng với các trường liên kết $L_1, \ldots, L_N$ có khả năng lưu giữ các số từ $-(N + 1)$ đến $(N + 1)$. Có hai trường liên kết phụ trợ $L_0$ và $L_{N+1}$ trong các bản ghi nhân tạo $R_0$ và $R_{N+1}$ ở đầu và cuối tệp. Thuật toán này là một “phép sắp xếp danh sách” đặt các trường liên kết sao cho các bản ghi được liên kết với nhau theo thứ tự tăng dần. Sau khi việc sắp xếp hoàn tất, $L_0$ sẽ là chỉ số của bản ghi có khóa nhỏ nhất; và $L_k$, với $1 \le k \le N$, sẽ là chỉ số của bản ghi đi theo sau $R_k$, hoặc $L_k = 0$ nếu $R_k$ là bản ghi có khóa lớn nhất. (Xem Phương trình 5.2.1–(13).)

Trong quá trình thực hiện thuật toán này, $R_0$ và $R_{N+1}$ đóng vai trò là hai đầu danh sách (list heads) cho hai danh sách tuyến tính mà các danh sách con của chúng đang được trộn. Một liên kết âm biểu thị điểm kết thúc của một danh sách con đã biết là có thứ tự; một liên kết bằng 0 biểu thị điểm kết thúc của toàn bộ danh sách. Ta giả sử rằng $N \ge 2$.

Ký hiệu “$|L_s| \leftarrow p$” có nghĩa là “Đặt $L_s$ bằng $p$ hoặc $-p$, giữ nguyên dấu trước đó của $L_s$.” Phép toán này rất phù hợp với máy MIX, nhưng đáng tiếc lại không như vậy đối với hầu hết các máy tính; ta có thể sửa đổi thuật toán theo những cách trực tiếp để thu được một phương pháp hiệu quả tương đương cho hầu hết các máy khác.

- **L1.** [Chuẩn bị hai danh sách.] Đặt $L_0 \leftarrow 1$, $L_{N+1} \leftarrow 2$, $L_i \leftarrow -(i + 2)$ với $1 \le i \le N - 2$, và $L_{N-1} \leftarrow L_N \leftarrow 0$. (Ta đã tạo ra hai danh sách chứa $R_1, R_3, R_5, \ldots$ và $R_2, R_4, R_6, \ldots,$ tương ứng; các liên kết âm chỉ ra rằng mỗi danh sách con có thứ tự chỉ bao gồm một phần tử duy nhất. Về một cách khác để thực hiện bước này nhằm tận dụng thứ tự có thể đã hiện diện sẵn trong dữ liệu ban đầu, xem bài tập 12.)
- **L2.** [Bắt đầu lượt trộn mới.] Đặt $s \leftarrow 0$, $t \leftarrow N + 1$, $p \leftarrow L_s$, $q \leftarrow L_t$. Nếu $q = 0$, thuật toán kết thúc. (Trong mỗi lượt, $p$ và $q$ duyệt qua các danh sách đang được trộn; $s$ thường trỏ tới bản ghi vừa được xử lý gần đây nhất của danh sách con hiện tại, trong khi $t$ trỏ tới cuối danh sách con vừa được xuất ra trước đó.)
- **L3.** [So sánh $K_p : K_q$.] Nếu $K_p > K_q$, chuyển tới L6.
- **L4.** [Tiến $p$.] Đặt $|L_s| \leftarrow p$, $s \leftarrow p$, $p \leftarrow L_p$. Nếu $p > 0$, quay lại L3.
- **L5.** [Hoàn tất danh sách con.] Đặt $L_s \leftarrow q$, $s \leftarrow t$. Sau đó đặt $t \leftarrow q$ và $q \leftarrow L_q$, một hoặc nhiều lần, cho đến khi $q \le 0$. Cuối cùng chuyển tới L8.
- **L6.** [Tiến $q$.] (Các bước L6 và L7 đối ngẫu với L4 và L5.) Đặt $|L_s| \leftarrow q$, $s \leftarrow q$, $q \leftarrow L_q$. Nếu $q > 0$, quay lại L3.


<!-- [Vol. 3 | Book Page 165 | PDF Page 176] -->

**Bảng 3**
SẮP XẾP TRỘN DANH SÁCH (LIST MERGE SORTING)

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
\hline
K_j & - & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 & - \\
L_j & 1 & -3 & -4 & -5 & -6 & -7 & -8 & -9 & -10 & -11 & -12 & -13 & -14 & -15 & -16 & 0 & 0 & 2 \\
L_j & 2 & -6 & 1 & -8 & 3 & -10 & 5 & -11 & 7 & -13 & 9 & 12 & -16 & 14 & 0 & 0 & 15 & 4 \\
L_j & 4 & 3 & 1 & -11 & 2 & -13 & 8 & 5 & 7 & 0 & 12 & 10 & 9 & 14 & 16 & 0 & 15 & 6 \\
L_j & 4 & 3 & 6 & 7 & 2 & 0 & 8 & 5 & 1 & 14 & 12 & 10 & 13 & 9 & 16 & 0 & 15 & 11 \\
L_j & 4 & 12 & 11 & 13 & 2 & 0 & 8 & 5 & 10 & 14 & 1 & 6 & 3 & 9 & 16 & 7 & 15 & 0 \\
\hline
\end{array}$$

- **L7.** [Hoàn tất danh sách con.] Đặt $L_s \leftarrow p$, $s \leftarrow t$. Sau đó đặt $t \leftarrow p$ và $p \leftarrow L_p$, một hoặc nhiều lần, cho đến khi $p \le 0$.
- **L8.** [Kết thúc lượt trộn?] (Tại thời điểm này, $p \le 0$ và $q \le 0$, vì cả hai con trỏ đều đã di chuyển tới cuối các danh sách con tương ứng của chúng.) Đặt $p \leftarrow -p$, $q \leftarrow -q$. Nếu $q = 0$, đặt $|L_s| \leftarrow p$, $|L_t| \leftarrow 0$ và quay lại L2. Ngược lại quay lại L3. $\blacksquare$

Một ví dụ về hoạt động của thuật toán này xuất hiện trong Bảng 3, nơi ta có thể thấy các thiết lập liên kết mỗi khi bước L2 được bắt gặp. Ta có thể sắp xếp lại các bản ghi $R_1, \ldots, R_N$ vào cuối thuật toán này sao cho các khóa của chúng có thứ tự, bằng cách sử dụng phương pháp của bài tập 5.2–12. Có một sự tương đồng thú vị giữa việc trộn danh sách và phép cộng các đa thức thưa (xem Thuật toán 2.2.4A).

Bây giờ chúng ta hãy xây dựng một chương trình MIX cho Thuật toán L, để xem liệu việc thao tác trên danh sách có mang lại lợi thế về mặt tốc độ cũng như không gian hay không:

**Chương trình L** (*Sắp xếp trộn danh sách — List merge sort*). Để thuận tiện, ta giả sử rằng các bản ghi dài một từ máy, với $L_j$ nằm ở trường $(0:2)$ và $K_j$ nằm ở trường $(3:5)$ của ô nhớ $\text{INPUT} + j$; $\text{rI1} \equiv p$, $\text{rI2} \equiv q$, $\text{rI3} \equiv s$, $\text{rI4} \equiv t$, $\text{rA} \equiv K_q$; $N \ge 2$.

```mixal
01 L     EQU  0:2                   Định nghĩa tên các trường
02 ABSL  EQU  1:2
03 KEY   EQU  3:5
04 START ENT1 N-2           1       L1. Chuẩn bị hai danh sách.
05       ENNA 2,1           N - 2
06       STA  INPUT,1(L)    N - 2   L_i <- -(i + 2).
07       DEC1 1             N - 2
08       J1P  *-3           N - 2   N - 2 >= i > 0.
09       ENTA 1             1
10       STA  INPUT(L)      1       L_0 <- 1.
11       ENTA 2             1
12       STA  INPUT+N+1(L)  1       L_{N+1} <- 2.
13       STZ  INPUT+N-1(L)  1       L_{N-1} <- 0.
14       STZ  INPUT+N(L)    1       L_N <- 0.
15       JMP  L2            1       Tới L2.
16 L3Q   LDA  INPUT,2       C''+B'  L3. So sánh K_p : K_q.
17 L3P   CMPA INPUT,1(KEY)  C
18       JL   L6            C       Tới L6 nếu K_q < K_p.
19 L4    ST1  INPUT,3(ABSL) C'      L4. Tiến p. |L_s| <- p.
20       ENT3 0,1           C'      s <- p.
21       LD1  INPUT,1(L)    C'      p <- L_p.
22       J1P  L3P           C'      Tới L3 nếu p > 0.
```

<!-- [Vol. 3 | Book Page 166 | PDF Page 177] -->

```mixal
23 L5    ST2  INPUT,3(L)    B'      L5. Hoàn tất danh sách con. L_s <- q.
24       ENT3 0,4           B'      s <- t.
25       ENT4 0,2           D'      t <- q.
26       LD2  INPUT,2(L)    D'      q <- L_q.
27       J2P  *-2           D'      Lặp lại nếu q > 0.
28       JMP  L8            B'      Tới L8.
29 L6    ST2  INPUT,3(ABSL) C''     L6. Tiến q. |L_s| <- q.
30       ENT3 0,2           C''     s <- q.
31       LD2  INPUT,2(L)    C''     q <- L_q.
32       J2P  L3Q           C''     Tới L3 nếu q > 0.
33 L7    ST1  INPUT,3(L)    B''     L7. Hoàn tất danh sách con. L_s <- p.
34       ENT3 0,4           B''     s <- t.
35       ENT4 0,1           D''     t <- p.
36       LD1  INPUT,1(L)    D''     p <- L_p.
37       J1P  *-2           D''     Lặp lại nếu p > 0.
38 L8    ENN1 0,1           B       L8. Kết thúc lượt trộn? p <- -p.
39       ENN2 0,2           B       q <- -q.
40       J2NZ L3Q           B       Tới L3 nếu q != 0.
41       ST1  INPUT,3(ABSL) A       |L_s| <- p.
42       STZ  INPUT,4(ABSL) A       |L_t| <- 0.
43 L2    ENT3 0             A + 1   L2. Bắt đầu lượt trộn mới. s <- 0.
44       ENT4 N+1           A + 1   t <- N + 1.
45       LD1  INPUT(L)      A + 1   p <- L_s.
46       LD2  INPUT+N+1(L)  A + 1   q <- L_t.
47       J2NZ L3Q           A + 1   Tới L3 nếu q != 0.  ◼
```

Thời gian chạy của chương trình này có thể được suy ra bằng cách sử dụng các kỹ thuật mà ta đã gặp nhiều lần trước đây (xem các bài tập 13 và 14); nó rơi vào khoảng $(10N\lg N + 4.92N)u$ tính trung bình, với độ lệch chuẩn nhỏ có bậc $\sqrt{N}$. Bài tập 15 chỉ ra rằng thời gian chạy có thể được giảm xuống còn khoảng $9N\lg N$ với cái giá là một chương trình hơi dài hơn một chút.

Như vậy chúng ta có một chiến thắng rõ ràng cho các kỹ thuật bộ nhớ liên kết trước cấp phát tuần tự, khi thực hiện trộn nội bộ: Đòi hỏi ít không gian bộ nhớ hơn, và chương trình chạy nhanh hơn khoảng từ 10 đến 20 phần trăm. Các thuật toán tương tự đã được công bố bởi L. J. Woodrum [*IBM Systems J.* **8** (1969), 189–203] và A. D. Woodall [*Comp. J.* **13** (1970), 110–111.]

## BÀI TẬP (EXERCISES)

**1.** $[21]$ Tổng quát hóa Thuật toán M thành *trộn $k$ đường* ($k$-way merge) cho các tệp đầu vào $x_{i1} \le \cdots \le x_{i m_i}$ với $i = 1, 2, \ldots, k$.

**2.** $[M24]$ Giả sử rằng mỗi cách sắp xếp trong số $\binom{m+n}{m}$ cách sắp xếp khả dĩ của $m$ phần tử $x$ xen kẽ với $n$ phần tử $y$ đều có khả năng xảy ra như nhau, hãy tìm kỳ vọng và độ lệch chuẩn của số lần bước M2 được thực hiện trong Thuật toán M. Giá trị cực đại và cực tiểu của đại lượng này là bao nhiêu?

**3.** ► $[20]$ (*Cập nhật — Updating.*) Cho các bản ghi $R_1, \ldots, R_M$ và $R'_1, \ldots, R'_N$ có các khóa phân biệt và đã có thứ tự, sao cho $K_1 < \cdots < K_M$ và $K'_1 < \cdots < K'_N$, hãy chỉ ra cách sửa đổi Thuật toán M để thu được một tệp đã trộn trong đó các bản ghi $R_i$ của tệp thứ nhất bị *loại bỏ* nếu khóa của chúng cũng xuất hiện trong tệp thứ hai.

<!-- [Vol. 3 | Book Page 167 | PDF Page 178] -->

**4.** $[21]$ Nội dung chính trong bài nhận xét rằng sắp xếp trộn có thể được xem như một sự tổng quát hóa của sắp xếp chèn. Hãy chỉ ra rằng sắp xếp trộn cũng có mối liên hệ chặt chẽ với sắp xếp chọn bằng cây như được minh họa trong Hình 23.

**5.** ► $[21]$ Chứng minh rằng $i$ không bao giờ có thể bằng $j$ ở bước N6 hoặc N10. (Do đó không cần thiết phải kiểm tra lệnh nhảy có thể có tới N13 ở các bước đó.)

**6.** $[22]$ Tìm một hoán vị $K_1 K_2 \ldots K_{16}$ của $\{1, 2, \ldots, 16\}$ sao cho
$$K_2 > K_3, \quad K_4 > K_5, \quad K_6 > K_7, \quad K_8 > K_9, \quad K_{10} < K_{11}, \quad K_{12} < K_{13}, \quad K_{14} < K_{15},$$
nhưng Thuật toán N sẽ sắp xếp tệp đó chỉ trong hai lượt trộn. (Vì có tám mạch trở lên, thông thường ta sẽ kỳ vọng có ít nhất bốn mạch sau lượt thứ nhất, hai mạch sau lượt thứ hai, và việc sắp xếp thông thường sẽ không hoàn tất cho tới sau ít nhất ba lượt. Làm thế nào ta có thể vượt qua chỉ với hai lượt?)

**7.** $[16]$ Đưa ra một công thức cho số lượt trộn chính xác được yêu cầu bởi Thuật toán S, như một hàm theo $N$.

**8.** $[22]$ Trong Thuật toán S, các biến $q$ và $r$ được cho là biểu diễn độ dài của các phần tử chưa được trộn trong các mạch hiện đang được xử lý; cả $q$ và $r$ đều bắt đầu bằng $p$, trong khi các mạch không phải lúc nào cũng dài tới mức này. Làm sao điều này có thể hoạt động đúng được?

**9.** $[24]$ Viết một chương trình MIX cho Thuật toán S. Hãy xác định tần suất thực hiện lệnh theo các đại lượng tương tự như $A, B', B'', C', \ldots$ trong Chương trình L.

**10.** $[25]$ (D. A. Bell.) Chỉ ra rằng trộn hai đường trực tiếp được cấp phát tuần tự có thể được thực hiện với nhiều nhất $\frac{3}{2}N$ ô nhớ, thay vì $2N$ như trong Thuật toán S.

**11.** $[21]$ Thuật toán L có phải là một phương pháp sắp xếp ổn định không?

**12.** ► $[22]$ Sửa lại bước L1 của Thuật toán L sao cho phép trộn hai đường là “tự nhiên”, tận dụng các mạch tăng hiện diện sẵn ban đầu. (Nói riêng, nếu đầu vào đã được sắp xếp sẵn, bước L2 phải kết thúc thuật toán ngay lập tức sau khi bước L1 của bạn thực thi xong.)

**13.** ► $[M34]$ Đưa ra một phân tích về thời gian chạy trung bình của Chương trình L, theo phong cách của các phân tích khác trong chương này: Giải thích ý nghĩa các đại lượng $A, B, B', \ldots,$ và giải thích cách tính giá trị trung bình chính xác của chúng. Chương trình L mất bao lâu để sắp xếp 16 số trong Bảng 3?

**14.** $[M24]$ Giả sử biểu diễn nhị phân của $N$ là $2^{e_1} + 2^{e_2} + \cdots + 2^{e_t}$, trong đó $e_1 > e_2 > \cdots > e_t \ge 0$, $t \ge 1$. Chứng minh rằng số phép so sánh khóa tối đa được thực hiện bởi Thuật toán L là $1 - 2^{e_t} + \sum_{k=1}^t (e_k + k - 1)2^{e_k}$.

**15.** $[20]$ Việc mô phỏng bằng tay Thuật toán L cho thấy đôi khi nó thực hiện các thao tác dư thừa; các phép gán $|L_s| \leftarrow p$, $|L_s| \leftarrow q$ ở các bước L4 và L6 là không cần thiết trong khoảng một nửa số trường hợp, vì ta đã có $L_s = p$ (hoặc $q$) mỗi khi bước L4 (hoặc L6) quay lại L3. Có thể cải tiến Chương trình L như thế nào để sự dư thừa này biến mất?

**16.** $[28]$ Thiết kế một thuật toán trộn danh sách giống như Thuật toán L nhưng dựa trên trộn ba đường (three-way merging).

**17.** $[20]$ (J. McCarthy.) Giả sử biểu diễn nhị phân của $N$ giống như trong bài tập 14, và giả sử rằng ta được cho $N$ bản ghi được sắp xếp thành $t$ tệp con có thứ tự với kích thước tương ứng là $2^{e_1}, 2^{e_2}, \ldots, 2^{e_t}$. Hãy chỉ ra cách duy trì trạng thái này khi một bản ghi thứ $(N + 1)$ mới được thêm vào và $N \leftarrow N + 1$. (Thuật toán thu được có thể được gọi là *sắp xếp trộn trực tuyến* — online merge sort.)

<!-- [Vol. 3 | Book Page 168 | PDF Page 179] -->

![Hình 31. Một mạng đường sắt với năm “ngăn xếp”.](../../assets/vol3/fig_05_31_railway_network_five_stacks.png)

**18.** $[40]$ (M. A. Kronrod.) Cho một tệp gồm $N$ bản ghi chỉ chứa hai mạch,
$$K_1 \le \cdots \le K_M \qquad \text{và} \qquad K_{M+1} \le \cdots \le K_N,$$
liệu có thể sắp xếp tệp đó với $O(N)$ phép toán trong một bộ nhớ truy cập ngẫu nhiên, *chỉ sử dụng một lượng nhỏ cố định không gian bộ nhớ bổ sung* bất kể kích thước của $M$ và $N$ hay không? (Tất cả các thuật toán trộn được mô tả trong mục này đều sử dụng không gian bộ nhớ phụ tỷ lệ với $N$.)

**19.** $[26]$ Xét một mạng chuyển mạch đường sắt có $n$ “ngăn xếp”, như minh họa trong Hình 31 khi $n = 5$; ta đã xét các mạng một ngăn xếp trong các bài tập từ 2.2.1–2 đến 2.2.1–5. Nếu $N$ toa tàu đi vào từ bên phải, ta đã nhận thấy rằng chỉ có tương đối ít trong số $N!$ hoán vị của các toa tàu đó có thể xuất hiện ở bên trái, trong trường hợp một ngăn xếp.

Trong mạng $n$ ngăn xếp, giả sử rằng $2^n$ toa tàu đi vào từ bên phải. Hãy chứng minh rằng mỗi hoán vị trong số $2^n!$ hoán vị khả dĩ của các toa tàu này *đều* có thể đạt được ở bên trái, bằng một dãy thao tác thích hợp. (Mỗi ngăn xếp trên thực tế lớn hơn nhiều so với hình minh họa — đủ lớn để chứa tất cả các toa tàu, nếu cần thiết.)

**20.** $[47]$ Theo ký hiệu của bài tập 2.2.1–4, có nhiều nhất $a_N^n$ hoán vị của $N$ phần tử có thể được tạo ra với một mạng đường sắt $n$ ngăn xếp; do đó số lượng ngăn xếp cần thiết để thu được tất cả $N!$ hoán vị ít nhất là $\log N! / \log a_N \approx \log_4 N$. Bài tập 19 chỉ ra rằng cần nhiều nhất là $\lceil \lg N \rceil$ ngăn xếp. Tốc độ tăng thực sự của số lượng ngăn xếp cần thiết khi $N \to \infty$ là bao nhiêu?

**21.** $[23]$ (A. J. Smith.) Giải thích cách mở rộng Thuật toán L sao cho, ngoài việc sắp xếp, nó còn tính được số *nghịch thế* (inversions) hiện diện trong hoán vị đầu vào.

**22.** $[28]$ (J. K. R. Barnett.) Phát triển một cách để tăng tốc sắp xếp trộn trên các khóa dài nhiều từ máy (multiword keys). (Bài tập 5.2.2–30 xét bài toán tương tự cho quicksort.)

**23.** $[M30]$ Các bài tập 13 và 14 phân tích một phiên bản “từ dưới lên” hay lặp của sắp xếp trộn, trong đó chi phí $c(N)$ của việc sắp xếp $N$ phần tử thỏa mãn hệ thức truy hồi
$$c(N) = c(2^k) + c(N - 2^k) + f(2^k, N - 2^k) \qquad \text{với } 2^k < N \le 2^{k+1}$$
và $f(m, n)$ là chi phí trộn $m$ phần tử với $n$ phần tử. Hãy nghiên cứu hệ thức truy hồi “từ trên xuống” hay chia để trị
$$c(N) = c(\lceil N/2 \rceil) + c(\lfloor N/2 \rfloor) + f(\lceil N/2 \rceil, \lfloor N/2 \rfloor) \qquad \text{với } N > 1,$$
nảy sinh khi sắp xếp trộn được lập trình một cách đệ quy.
