<!-- [Vol. 2 | Book Page 142 | PDF Page 154] -->

### 3.4.2. Lấy mẫu ngẫu nhiên và Trộn bài (Random Sampling and Shuffling)

Nhiều ứng dụng xử lý dữ liệu đòi hỏi phải chọn ra một cách không chệch (unbiased) $n$ bản ghi ngẫu nhiên từ một tệp chứa $N$ bản ghi. Bài toán này phát sinh, chẳng hạn, trong kiểm soát chất lượng hoặc các phép tính thống kê khác có nhu cầu lấy mẫu. Thông thường $N$ rất lớn, nên không thể chứa toàn bộ dữ liệu trong bộ nhớ cùng một lúc; và bản thân từng bản ghi riêng lẻ cũng thường rất lớn, đến mức chúng ta thậm chí không thể giữ nổi $n$ bản ghi trong bộ nhớ. Do đó chúng ta tìm kiếm một quy trình hiệu quả để chọn ra $n$ bản ghi bằng cách quyết định chấp nhận hoặc bác bỏ từng bản ghi ngay khi nó đi qua, và ghi các bản ghi được chấp nhận ra một tệp đầu ra.

Nhiều phương pháp đã được nghĩ ra cho bài toán này. Cách tiếp cận hiển nhiên nhất là chọn mỗi bản ghi với xác suất $n/N$; đôi khi cách này có thể phù hợp, nhưng nó chỉ cho ra *trung bình* $n$ bản ghi trong mẫu. Độ lệch chuẩn là $\sqrt{n(1 - n/N)}$, và mẫu thu được có thể hóa ra quá lớn đối với ứng dụng mong muốn hoặc quá nhỏ để mang lại những kết quả cần thiết.

May mắn thay, một sửa đổi đơn giản đối với quy trình "hiển nhiên" đó sẽ mang lại cho chúng ta đúng thứ mình muốn: Bản ghi thứ $(t + 1)$ cần được chọn với xác suất $(n - m)/(N - t)$, nếu đã có $m$ mục được chọn trước đó. Đây là xác suất thích hợp, bởi trong tất cả các cách chọn $n$ phần tử từ $N$ phần tử sao cho có $m$ giá trị xuất hiện trong $t$ phần tử đầu tiên, tỷ lệ bằng
$$
\left. \binom{N - t - 1}{n - m - 1} \middle/ \binom{N - t}{n - m} \right. = \frac{n - m}{N - t} \tag{1}
$$
trong số đó sẽ chọn phần tử thứ $(t + 1)$.

Ý tưởng được phát triển trong đoạn trên dẫn ngay tới thuật toán sau đây:

**Thuật toán S** (*Kỹ thuật lấy mẫu chọn lọc*). Để chọn ngẫu nhiên $n$ bản ghi từ một tập hợp gồm $N$ bản ghi, với $0 < n \le N$.

- **S1.** [Khởi tạo.] Đặt $t \leftarrow 0$, $m \leftarrow 0$. (Trong suốt thuật toán này, $m$ biểu thị số lượng bản ghi đã được chọn cho đến lúc đó, và $t$ là tổng số bản ghi đầu vào mà chúng ta đã xem xét qua.)
- **S2.** [Sinh $U$.] Sinh một số ngẫu nhiên $U$, phân phối đều giữa không và một.
- **S3.** [Kiểm tra.] Nếu $(N - t)U \ge n - m$, nhảy tới bước S5.
- **S4.** [Chọn.] Chọn bản ghi tiếp theo đưa vào mẫu, và tăng cả $m$ lẫn $t$ thêm $1$. Nếu $m < n$, quay lại bước S2; ngược lại mẫu đã hoàn tất và thuật toán kết thúc.
- **S5.** [Bỏ qua.] Bỏ qua bản ghi tiếp theo (không đưa nó vào mẫu), tăng $t$ thêm $1$, và quay lại bước S2. $\blacksquare$

<!-- [Vol. 2 | Book Page 143 | PDF Page 155] -->
Thoạt nhìn, thuật toán này có vẻ không đáng tin cậy và thậm chí có vẻ sai; nhưng một sự phân tích cẩn thận (xem các bài tập bên dưới) cho thấy rằng nó hoàn toàn đáng tin cậy. Không khó để kiểm chứng rằng
- **a)** Tối đa $N$ bản ghi được đọc vào (chúng ta không bao giờ chạy vượt quá cuối tệp trước khi chọn đủ $n$ mục).
- **b)** Mẫu thu được hoàn toàn không chệch. Đặc biệt, xác suất để bất kỳ phần tử cho trước nào được chọn, chẳng hạn như phần tử cuối cùng của tệp, đều bằng $n/N$.

Khẳng định (b) vẫn đúng bất chấp sự thật là chúng ta *không* chọn mục thứ $(t + 1)$ với xác suất $n/N$, mà lại chọn với xác suất trong Công thức (1)! Điều này từng gây ra một số nhầm lẫn trong các tài liệu đã công bố. Độc giả có thể giải thích được sự mâu thuẫn bề ngoài này không?

(*Lưu ý:* Khi sử dụng Thuật toán S, người ta cần cẩn thận sử dụng một nguồn số ngẫu nhiên $U$ khác nhau trong mỗi lần chạy chương trình, nhằm tránh sự liên hệ phụ thuộc giữa các mẫu thu được vào những ngày khác nhau. Điều này có thể được thực hiện, chẳng hạn, bằng cách chọn một giá trị $X_0$ khác nhau cho phương pháp đồng dư tuyến tính trong mỗi lần chạy. Giá trị hạt giống $X_0$ có thể được đặt bằng ngày hiện tại, hoặc bằng số ngẫu nhiên cuối cùng $X$ đã được sinh ra ở lần chạy trước của chương trình.)

Thông thường chúng ta sẽ không phải duyệt qua hết cả $N$ bản ghi. Thực vậy, vì nhận định (b) ở trên nói rằng bản ghi cuối cùng được chọn với xác suất $n/N$, chúng ta sẽ kết thúc thuật toán *trước khi* xét tới bản ghi cuối cùng trong đúng $(1 - n/N)$ tổng số lần. Số lượng bản ghi trung bình được xem xét khi $n = 2$ là khoảng $\frac{2}{3}N$, và các công thức tổng quát được đưa ra trong các bài tập 5 và 6.

Thuật toán S cùng một số kỹ thuật lấy mẫu khác được thảo luận trong một bài báo của C. T. Fan, Mervin E. Muller, và Ivan Rezucha, *J. Amer. Stat. Assoc.* **57** (1962), 387–402. Phương pháp này cũng được T. G. Jones khám phá độc lập, *CACM* **5** (1962), 343.

Một vấn đề sẽ nảy sinh nếu chúng ta không biết trước giá trị của $N$, bởi giá trị chính xác của $N$ đóng vai trò cốt yếu trong Thuật toán S. Giả sử chúng ta muốn chọn ngẫu nhiên $n$ mục từ một tệp mà không biết chính xác có bao nhiêu mục hiện diện trong tệp đó. Trước hết chúng ta có thể duyệt qua tệp để đếm số lượng bản ghi, rồi thực hiện lượt duyệt thứ hai để chọn chúng; nhưng nhìn chung cách tốt hơn là lấy mẫu $m \ge n$ mục trong số các mục ban đầu ngay ở lượt duyệt đầu tiên, với $m$ nhỏ hơn $N$ rất nhiều, để chỉ cần xem xét $m$ mục ở lượt duyệt thứ hai. Tất nhiên, bí quyết ở đây là thực hiện việc này sao cho kết quả cuối cùng vẫn là một mẫu ngẫu nhiên thực sự của tệp gốc.

Vì không biết khi nào dữ liệu đầu vào sẽ kết thúc, chúng ta phải luôn duy trì một mẫu ngẫu nhiên của các bản ghi đầu vào đã gặp cho đến thời điểm hiện tại, nhờ đó luôn sẵn sàng cho tình huống kết thúc tệp. Trong khi đọc dữ liệu đầu vào, chúng ta sẽ xây dựng một "hồ chứa" ("reservoir") chỉ chứa những bản ghi đã từng xuất hiện trong các mẫu trước đó. $n$ bản ghi đầu tiên luôn được đưa vào hồ chứa. Khi bản ghi thứ $(t + 1)$ đang được đọc vào, với $t \ge n$, chúng ta sẽ có trong bộ nhớ một bảng gồm $n$ chỉ số trỏ tới các bản ghi mà chúng ta đã chọn ra từ $t$ bản ghi đầu tiên. Vấn đề là duy trì trạng thái này khi $t$ tăng thêm một, cụ thể là tìm một mẫu ngẫu nhiên mới từ $t + 1$ bản ghi hiện đã biết là có mặt. Không khó để thấy rằng chúng ta nên đưa

<!-- [Vol. 2 | Book Page 144 | PDF Page 156] -->
bản ghi mới vào mẫu mới với xác suất $n/(t + 1)$, và trong trường hợp đó nó sẽ thay thế một phần tử ngẫu nhiên của mẫu trước đó.

Như vậy, quy trình dưới đây sẽ hoàn thành công việc:

**Thuật toán R** (*Lấy mẫu hồ chứa — Reservoir sampling*). Để chọn ngẫu nhiên $n$ bản ghi từ một tệp có kích thước không biết trước $\ge n$, với $n > 0$ cho trước. Một tệp phụ gọi là "hồ chứa" chứa tất cả các bản ghi từng là ứng viên cho mẫu cuối cùng. Thuật toán sử dụng một bảng gồm các chỉ số phân biệt $I[j]$ với $1 \le j \le n$, mỗi chỉ số trỏ tới một trong các bản ghi trong hồ chứa.

- **R1.** [Khởi tạo.] Đọc vào $n$ bản ghi đầu tiên và sao chép chúng vào hồ chứa. Đặt $I[j] \leftarrow j$ với $1 \le j \le n$, và đặt $t \leftarrow m \leftarrow n$. (Nếu tệp đang lấy mẫu có ít hơn $n$ bản ghi, tất nhiên sẽ phải hủy bỏ thuật toán và báo lỗi thất bại. Trong suốt thuật toán này, các chỉ số $I[1]$, $\ldots$, $I[n]$ trỏ tới các bản ghi trong mẫu hiện tại; $m$ là kích thước của hồ chứa; và $t$ là số lượng bản ghi đầu vào đã được xử lý cho đến lúc đó.)
- **R2.** [Cuối tệp?] Nếu không còn bản ghi nào để đọc vào nữa, nhảy tới bước R6.
- **R3.** [Sinh và kiểm tra.] Tăng $t$ thêm $1$, sau đó sinh một số nguyên ngẫu nhiên $M$ giữa $1$ và $t$ (tính cả hai đầu mút). Nếu $M > n$, nhảy tới R5.
- **R4.** [Thêm vào hồ chứa.] Sao chép bản ghi tiếp theo của tệp đầu vào sang hồ chứa, tăng $m$ thêm $1$, và đặt $I[M] \leftarrow m$. (Bản ghi trước đó được trỏ bởi $I[M]$ nay bị thay thế trong mẫu bởi bản ghi mới.) Quay lại R2.
- **R5.** [Bỏ qua.] Bỏ qua bản ghi tiếp theo của tệp đầu vào (không đưa nó vào hồ chứa), và quay lại bước R2.
- **R6.** [Lượt duyệt thứ hai.] Sắp xếp các mục của bảng $I$ sao cho $I[1] < \cdots < I[n]$; sau đó duyệt qua hồ chứa, sao chép các bản ghi có những chỉ số này sang tệp đầu ra dùng để lưu mẫu cuối cùng. $\blacksquare$

Thuật toán R là của Alan G. Waterman. Độc giả có thể muốn tự tính qua ví dụ minh họa hoạt động của nó xuất hiện trong bài tập 9.

Nếu các bản ghi đủ ngắn, tất nhiên sẽ chẳng cần đến hồ chứa nào cả; chúng ta có thể giữ trực tiếp $n$ bản ghi của mẫu hiện hành trong bộ nhớ tại mọi thời điểm, và thuật toán trở nên đơn giản hơn rất nhiều (xem bài tập 10).

Câu hỏi tự nhiên cần đặt ra về Thuật toán R là: "Kích thước kỳ vọng của hồ chứa bằng bao nhiêu?" Bài tập 11 chỉ ra rằng giá trị trung bình của $m$ bằng đúng $n(1 + H_N - H_n)$; đại lượng này xấp xỉ bằng $n\bigl(1 + \ln(N/n)\bigr)$. Vì vậy nếu $N/n = 1000$, hồ chứa sẽ chỉ chứa số lượng mục bằng khoảng $1/125$ so với tệp gốc.

Lưu ý rằng các Thuật toán S và R có thể được dùng để lấy mẫu cho nhiều hạng mục độc lập cùng một lúc. Chẳng hạn, nếu có một tệp lớn chứa tên và địa chỉ của cư dân Hoa Kỳ, chúng ta có thể chọn ra các mẫu ngẫu nhiên gồm đúng $10$ người từ mỗi tiểu bang trong số $50$ tiểu bang mà không cần thực hiện $50$ lượt duyệt qua tệp, và cũng không cần phải sắp xếp tệp theo tiểu bang trước.

Có thể tạo ra những cải tiến đáng kể cho cả hai Thuật toán S và R, khi $n/N$ nhỏ, nếu chúng ta sinh một biến ngẫu nhiên duy nhất để cho biết cần bỏ qua bao nhiêu bản ghi thay vì quyết định xem có bỏ qua hay không đối với từng bản ghi một. (Xem bài tập 8.)

<!-- [Vol. 2 | Book Page 145 | PDF Page 157] -->
Bài toán lấy mẫu có thể được xem như việc tính một *tổ hợp* ngẫu nhiên, theo định nghĩa thông thường về tổ hợp chập $n$ của $N$ phần tử (xem Mục 1.2.6). Bây giờ chúng ta hãy xét bài toán tính một *hoán vị* ngẫu nhiên của $t$ đối tượng; chúng ta sẽ gọi đây là bài toán *trộn bài* (*shuffling*), bởi việc trộn một bộ bài chẳng qua chính là tác động một hoán vị ngẫu nhiên lên bộ bài đó.

Chỉ cần suy ngẫm một chút là đủ để thuyết phục bất kỳ người chơi bài nào rằng các cách trộn bài truyền thống đều tệ hại và không đạt yêu cầu. Không có hy vọng gì thu được mỗi hoán vị trong số $t!$ hoán vị với xác suất xấp xỉ bằng nhau bằng những phương pháp như vậy. Nghe nói các cao thủ bài bridge thường tận dụng sự thật này khi quyết định có nên đánh bẫy (finesse) hay không. Cần ít nhất bảy lần "trộn chẻ bài" ("riffle shuffles") trên một bộ bài $52$ lá để đạt tới một phân phối sai khác trong phạm vi $10\%$ so với phân phối đều, và $14$ lần trộn chẻ ngẫu nhiên thì đảm bảo đạt được điều đó [xem Aldous và Diaconis, *AMM* **93** (1986), 333–348].

Nếu $t$ nhỏ, chúng ta có thể thu được một hoán vị ngẫu nhiên rất nhanh bằng cách sinh một số nguyên ngẫu nhiên giữa $1$ và $t!$. Chẳng hạn, khi $t = 4$, một số ngẫu nhiên giữa $1$ và $24$ là đủ để chọn ra một hoán vị ngẫu nhiên từ một bảng liệt kê mọi khả năng. Nhưng với $t$ lớn, cần phải cẩn thận hơn nếu chúng ta muốn khẳng định rằng mỗi hoán vị đều có khả năng xảy ra ngang nhau, bởi $t!$ lớn hơn rất nhiều so với độ chính xác của từng số ngẫu nhiên riêng lẻ.

Một quy trình trộn bài thích hợp có thể thu được bằng cách nhớ lại Thuật toán 3.3.2P, vốn đưa ra một sự tương ứng đơn giản giữa mỗi hoán vị trong số $t!$ hoán vị khả dĩ với một dãy số $(c_1, c_2, \ldots, c_{t-1})$, thỏa mãn $0 \le c_j \le j$. Rất dễ để tính ngẫu nhiên một tập hợp các số như vậy, và chúng ta có thể dùng phép tương ứng đó để tạo ra một hoán vị ngẫu nhiên.

**Thuật toán P** (*Trộn bài*). Cho $X_1$, $X_2$, $\ldots$, $X_t$ là một tập hợp gồm $t$ số cần được trộn.

- **P1.** [Khởi tạo.] Đặt $j \leftarrow t$.
- **P2.** [Sinh $U$.] Sinh một số ngẫu nhiên $U$, phân phối đều giữa không và một.
- **P3.** [Đổi chỗ.] Đặt $k \leftarrow \lfloor jU \rfloor + 1$. (Lúc này $k$ là một số nguyên ngẫu nhiên, giữa $1$ và $j$. Bài tập 3.4.1–3 giải thích rằng *không* nên dùng phép chia cho $j$ để xác định $k$.) Đổi chỗ $X_k \leftrightarrow X_j$.
- **P4.** [Giảm $j$.] Giảm $j$ đi $1$. Nếu $j > 1$, quay lại bước P2. $\blacksquare$

Thuật toán này được công bố lần đầu tiên bởi R. A. Fisher và F. Yates [*Statistical Tables* (London, 1938), Ví dụ 12], bằng ngôn ngữ thông thường, và bởi R. Durstenfeld [*CACM* **7** (1964), 420] bằng ngôn ngữ máy tính. Nếu chỉ đơn thuần muốn sinh một hoán vị ngẫu nhiên của $\{1, \ldots, t\}$ thay vì trộn một dãy cho trước $(X_1, \ldots, X_t)$, chúng ta có thể tránh thao tác đổi chỗ $X_k \leftrightarrow X_j$ bằng cách cho $j$ tăng từ $1$ đến $t$ và đặt $X_j \leftarrow X_k$, $X_k \leftarrow j$; xem D. E. Knuth, *The Stanford GraphBase* (New York: ACM Press, 1994), 104.

R. Salfi [*COMPSTAT 1974* (Vienna: 1974), 28–35] đã chỉ ra rằng Thuật toán P không thể nào sinh ra quá $m$ hoán vị phân biệt khi chúng ta lấy các số phân phối đều $U$ bằng một dãy đồng dư tuyến tính có môđun $m$,

<!-- [Vol. 2 | Book Page 146 | PDF Page 158] -->
hoặc thực chất là bất cứ khi nào chúng ta dùng một hệ thức truy hồi $U_{n+1} = f(U_n)$ mà trong đó $U_n$ chỉ có thể nhận $m$ giá trị khác nhau, bởi vì hoán vị cuối cùng trong những trường hợp như vậy hoàn toàn bị quyết định bởi giá trị của số $U$ đầu tiên được sinh ra. Do đó, chẳng hạn, nếu $m = 2^{32}$, một số hoán vị nhất định của $13$ phần tử sẽ không bao giờ xuất hiện, vì $13! \approx 1.45 \times 2^{32}$. Trong hầu hết các ứng dụng, chúng ta không thực sự *cần* phải thấy đủ cả $13!$ hoán vị; tuy nhiên thật bất an khi biết rằng những hoán vị bị loại trừ lại được quyết định bởi một quy tắc toán học khá đơn giản như cấu trúc mạng tinh thể (xem Mục 3.3.4).

Vấn đề này không phát sinh khi chúng ta sử dụng một bộ sinh Fibonacci trễ như 3.2.2–(7) có chu kỳ đủ dài. Nhưng ngay cả với những phương pháp như vậy, chúng ta cũng không thể nhận được tất cả các hoán vị một cách đồng đều trừ phi chúng ta có khả năng chỉ định ít nhất $t!$ giá trị hạt giống (seed) khác nhau để khởi tạo bộ sinh. Nói cách khác, chúng ta không thể lấy ra $\lg t!$ bit ngẫu nhiên thực sự ở đầu ra trừ phi chúng ta đưa vào $\lg t!$ bit ngẫu nhiên thực sự ở đầu vào. Mục 3.5 cho thấy rằng chúng ta không cần phải tuyệt vọng về điều này.

Thuật toán S có thể dễ dàng được sửa đổi để cho ra một hoán vị ngẫu nhiên của một tổ hợp ngẫu nhiên (xem bài tập 15). Để xem phần thảo luận về các đối tượng tổ hợp ngẫu nhiên thuộc những loại khác (ví dụ như các phân hoạch), hãy xem Mục 7.2 và/hoặc cuốn sách *Combinatorial Algorithms* của Nijenhuis và Wilf (New York: Academic Press, 1975).

### BÀI TẬP

**1.** $[M12]$ Hãy giải thích Công thức (1).

**2.** $[20]$ Hãy chứng minh rằng Thuật toán S không bao giờ cố đọc quá $N$ bản ghi của tệp đầu vào.

**► 3.** $[22]$ Mục thứ $(t + 1)$ trong Thuật toán S được chọn với xác suất $(n - m)/(N - t)$, chứ không phải $n/N$, thế nhưng nội dung bài học lại khẳng định rằng mẫu thu được không bị chệch; nghĩa là mỗi mục đều được chọn với *cùng* một xác suất. Làm sao cả hai khẳng định này đều có thể đúng?

**4.** $[M23]$ Gọi $p(m, t)$ là xác suất để có đúng $m$ mục được chọn ra từ $t$ mục đầu tiên trong kỹ thuật lấy mẫu chọn lọc. Hãy chứng minh trực tiếp từ Thuật toán S rằng
$$
p(m, t) = \left. \binom{t}{m} \binom{N - t}{n - m} \middle/ \binom{N}{n}, \right. \qquad \text{với } 0 \le t \le N.
$$

**5.** $[M24]$ Giá trị trung bình của $t$ khi Thuật toán S kết thúc là bao nhiêu? (Nói cách khác, trung bình có bao nhiêu bản ghi trong số $N$ bản ghi đã được duyệt qua trước khi mẫu hoàn tất?)

**6.** $[M24]$ Độ lệch chuẩn của giá trị tính được trong bài tập 5 là bao nhiêu?

**7.** $[M25]$ Hãy chứng minh rằng bất kỳ cách chọn *cho trước* nào gồm $n$ bản ghi từ tập hợp $N$ bản ghi đều thu được bởi Thuật toán S với xác suất $1/\binom{N}{n}$. Do đó mẫu hoàn toàn không chệch.

**► 8.** $[M39]$ (J. S. Vitter.) Thuật toán S tính một biến ngẫu nhiên phân phối đều cho mỗi bản ghi đầu vào mà nó xử lý. Mục đích của bài tập này là xem xét một cách tiếp cận hiệu quả hơn, trong đó chúng ta tính nhanh hơn số lượng bản ghi đầu vào thích hợp $X$ cần bỏ qua trước khi thực hiện lựa chọn đầu tiên.
- **a)** Xác suất để $X \ge k$, khi biết $k$, là bao nhiêu?
- **b)** Hãy chỉ ra rằng kết quả của câu (a) cho phép chúng ta tính $X$ bằng cách chỉ sinh một biến phân phối đều $U$ duy nhất rồi thực hiện $O(X)$ phép tính khác.
- **c)** Hãy chỉ ra rằng chúng ta cũng có thể đặt $X \leftarrow \min(Y_N, Y_{N-1}, \ldots, Y_{N-n+1})$, trong đó các biến $Y$ độc lập với nhau và mỗi $Y_t$ là một số nguyên ngẫu nhiên trong phạm vi $0 \le Y_t < t$.

<!-- [Vol. 2 | Book Page 147 | PDF Page 159] -->
- **d)** Để đạt tốc độ tối đa, hãy chỉ ra rằng $X$ cũng có thể được tính trong trung bình $O(1)$ bước, bằng cách sử dụng "phương pháp kẹp" ("squeeze method") giống như Công thức 3.4.1–(18).

**9.** $[12]$ Cho $n = 3$. Nếu Thuật toán R được áp dụng lên một tệp chứa $20$ bản ghi đánh số từ $1$ đến $20$, và nếu các số ngẫu nhiên được sinh ra ở bước R3 lần lượt là
$$
4, 1, 6, 7, 5, 3, 5, 11, 11, 3, 7, 9, 3, 11, 4, 5, 4,
$$
thì những bản ghi nào được đưa vào hồ chứa? Những bản ghi nào nằm trong mẫu cuối cùng?

**10.** $[15]$ Hãy sửa đổi Thuật toán R để loại bỏ hồ chứa, với giả định rằng $n$ bản ghi của mẫu hiện hành có thể được giữ trực tiếp trong bộ nhớ.

**► 11.** $[M25]$ Gọi $p_m$ là xác suất để có đúng $m$ phần tử được đưa vào hồ chứa trong lượt duyệt đầu tiên của Thuật toán R. Hãy xác định hàm sinh $G(z) = \sum_m p_m z^m$, và tìm kỳ vọng cùng độ lệch chuẩn. (Sử dụng các ý tưởng của Mục 1.2.10.)

**12.** $[M26]$ Ý cốt lõi của Thuật toán P là mọi hoán vị $\pi$ đều có thể được viết một cách duy nhất thành tích của các phép chuyển vị (transposition) dưới dạng $\pi = (a_t t) \ldots (a_3 3)(a_2 2)$, trong đó $1 \le a_j \le j$ với $t \ge j > 1$. Hãy chứng minh rằng cũng tồn tại một biểu diễn duy nhất có dạng $\pi = (b_2 2)(b_3 3) \ldots (b_t t)$, trong đó $1 \le b_j \le j$ với $1 < j \le t$, và thiết kế một thuật toán tính các số $b$ từ các số $a$ trong $O(t)$ bước.

**13.** $[M23]$ (S. W. Golomb.) Một trong những cách phổ biến nhất để trộn bài là chia bộ bài thành hai phần bằng nhau nhất có thể, rồi "chẻ" ("riffle") chúng đan vào nhau. (Theo phần thảo luận về nghi thức chơi bài trong cuốn quy tắc các trò chơi bài của Hoyle, "Một lần trộn bài kiểu này nên được thực hiện khoảng ba lần để trộn kỹ các lá bài.") Xét một bộ bài gồm $2n - 1$ lá bài $X_1$, $X_2$, $\ldots$, $X_{2n-1}$; một "phép trộn hoàn hảo" ("perfect shuffle") $s$ chia bộ bài này thành $X_1$, $X_2$, $\ldots$, $X_n$ và $X_{n+1}$, $\ldots$, $X_{2n-1}$, rồi đan xen hoàn hảo chúng vào nhau để thu được $X_1$, $X_{n+1}$, $X_2$, $X_{n+2}$, $\ldots$, $X_{2n-1}$, $X_n$. Thao tác "kinh bài" ("cut") $c^j$ biến $X_1$, $X_2$, $\ldots$, $X_{2n-1}$ thành $X_{j+1}$, $\ldots$, $X_{2n-1}$, $X_1$, $\ldots$, $X_j$. Hãy chỉ ra rằng bằng cách kết hợp các phép trộn hoàn hảo và các phép kinh bài, chỉ có thể tạo ra tối đa $(2n - 1)(2n - 2)$ cách sắp xếp bộ bài khác nhau, nếu $n > 1$.

**14.** $[22]$ Một hoán vị kinh-và-chẻ (cut-and-riffle) của $a_0 a_1 \ldots a_{n-1}$ biến nó thành một dãy chứa hai dãy con
$$
a_x\,a_{(x+1) \bmod n} \ldots a_{(y-1) \bmod n} \qquad \text{và} \qquad a_y\,a_{(y+1) \bmod n} \ldots a_{(x-1) \bmod n}
$$
được trộn lẫn với nhau theo một cách nào đó, với $x$ và $y$ nào đó. Như vậy, $3890145267$ là một hoán vị kinh-và-chẻ của $0123456789$, với $x = 3$ và $y = 8$.

- **a)** Bắt đầu với $52$ lá bài tây được xếp theo thứ tự tiêu chuẩn
$$
\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\clubsuit}{4}\;\underset{\clubsuit}{5}\;\underset{\clubsuit}{6}\;\underset{\clubsuit}{7}\;\underset{\clubsuit}{8}\;\underset{\clubsuit}{9}\;\underset{\clubsuit}{10}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\diamondsuit}{2}\;\underset{\diamondsuit}{3}\;\underset{\diamondsuit}{4}\;\underset{\diamondsuit}{5}\;\underset{\diamondsuit}{6}\;\underset{\diamondsuit}{7}\;\underset{\diamondsuit}{8}\;\underset{\diamondsuit}{9}\;\underset{\diamondsuit}{10}\;\underset{\diamondsuit}{\text{J}}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\diamondsuit}{\text{K}}\;\underset{\diamondsuit}{\text{A}}\;\underset{\heartsuit}{2}\;\underset{\heartsuit}{3}\;\underset{\heartsuit}{4}\;\underset{\heartsuit}{5}\;\underset{\heartsuit}{6}\;\underset{\heartsuit}{7}\;\underset{\heartsuit}{8}\;\underset{\heartsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\heartsuit}{\text{J}}\;\underset{\heartsuit}{\text{Q}}\;\underset{\heartsuit}{\text{K}}\;\underset{\heartsuit}{\text{A}}\;\underset{\spadesuit}{2}\;\underset{\spadesuit}{3}\;\underset{\spadesuit}{4}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\spadesuit}{7}\;\underset{\spadesuit}{8}\;\underset{\spadesuit}{9}\;\underset{\spadesuit}{10}\;\underset{\spadesuit}{\text{J}}\;\underset{\spadesuit}{\text{Q}}\;\underset{\spadesuit}{\text{K}}\;\underset{\spadesuit}{\text{A}},
$$
anh J. H. Quick (một sinh viên) đã thực hiện một phép kinh-và-chẻ ngẫu nhiên; sau đó anh rút lá bài ngoài cùng bên trái ra và nhét nó vào một vị trí ngẫu nhiên, thu được dãy
$$
\underset{\clubsuit}{9}\;\underset{\clubsuit}{10}\;\underset{\heartsuit}{\text{K}}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\heartsuit}{\text{A}}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\diamondsuit}{2}\;\underset{\heartsuit}{\text{Q}}\;\underset{\diamondsuit}{3}\;\underset{\spadesuit}{2}\;\underset{\spadesuit}{3}\;\underset{\spadesuit}{4}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\spadesuit}{7}\;\underset{\diamondsuit}{4}\;\underset{\spadesuit}{8}\;\underset{\spadesuit}{9}\;\underset{\diamondsuit}{5}\;\underset{\spadesuit}{10}\;\underset{\diamondsuit}{6}\;\underset{\spadesuit}{\text{J}}\;\underset{\diamondsuit}{7}\;\underset{\spadesuit}{\text{Q}}\;\underset{\diamondsuit}{8}\;\underset{\spadesuit}{\text{K}}\;\underset{\diamondsuit}{9}\;\underset{\diamondsuit}{10}\;\underset{\diamondsuit}{\text{J}}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\spadesuit}{\text{A}}\;\underset{\diamondsuit}{\text{K}}\;\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\diamondsuit}{\text{A}}\;\underset{\clubsuit}{4}\;\underset{\heartsuit}{2}\;\underset{\heartsuit}{3}\;\underset{\heartsuit}{4}\;\underset{\clubsuit}{5}\;\underset{\clubsuit}{6}\;\underset{\heartsuit}{5}\;\underset{\heartsuit}{6}\;\underset{\heartsuit}{7}\;\underset{\heartsuit}{8}\;\underset{\clubsuit}{7}\;\underset{\heartsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\heartsuit}{\text{J}}\;\underset{\clubsuit}{8}.
$$
Hỏi anh ấy đã chuyển lá bài nào từ vị trí ngoài cùng bên trái đi?

- **b)** Bắt đầu lại với bộ bài ở thứ tự ban đầu, lần này Quick thực hiện *ba* phép kinh-và-chẻ trước khi chuyển lá bài ngoài cùng bên trái tới một vị trí mới:
$$
\underset{\diamondsuit}{10}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\spadesuit}{3}\;\underset{\heartsuit}{4}\;\underset{\heartsuit}{5}\;\underset{\diamondsuit}{6}\;\underset{\diamondsuit}{\text{J}}\;\underset{\spadesuit}{\text{J}}\;\underset{\spadesuit}{\text{Q}}\;\underset{\spadesuit}{4}\;\underset{\heartsuit}{6}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\heartsuit}{\text{K}}\;\underset{\clubsuit}{4}\;\underset{\heartsuit}{7}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\spadesuit}{\text{A}}\;\underset{\diamondsuit}{7}\;\underset{\clubsuit}{5}\;\underset{\heartsuit}{\text{A}}\;\underset{\heartsuit}{8}\;\underset{\spadesuit}{7}\;\underset{\clubsuit}{6}\;\underset{\diamondsuit}{\text{K}}\;\underset{\spadesuit}{\text{K}}\;\underset{\heartsuit}{9}\;\underset{\diamondsuit}{\text{A}}\;\underset{\clubsuit}{7}\;\underset{\clubsuit}{8}\;\underset{\clubsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\spadesuit}{8}\;\underset{\clubsuit}{10}\;\underset{\diamondsuit}{8}\;\underset{\heartsuit}{2}\;\underset{\diamondsuit}{5}\;\underset{\heartsuit}{\text{J}}\;\underset{\diamondsuit}{2}\;\underset{\diamondsuit}{3}\;\underset{\heartsuit}{\text{Q}}\;\underset{\diamondsuit}{4}\;\underset{\spadesuit}{9}\;\underset{\heartsuit}{3}\;\underset{\spadesuit}{2}\;\underset{\diamondsuit}{9}\;\underset{\spadesuit}{10}.
$$
Lần này anh ấy đã chuyển lá bài nào?

<!-- [Vol. 2 | Book Page 148 | PDF Page 160] -->

**► 15.** $[30]$ (Ole-Johan Dahl.) Nếu $X_k = k$ với $1 \le k \le t$ lúc bắt đầu Thuật toán P, và nếu chúng ta kết thúc thuật toán khi $j$ giảm tới giá trị $t - n$, thì dãy $X_{t-n+1}$, $\ldots$, $X_t$ là một hoán vị ngẫu nhiên của một tổ hợp ngẫu nhiên gồm $n$ phần tử. Hãy chỉ ra cách mô phỏng hiệu ứng của quy trình này mà chỉ sử dụng $O(n)$ ô nhớ.

**► 16.** $[M25]$ Hãy thiết kế một cách tính mẫu ngẫu nhiên gồm $n$ bản ghi từ $N$ bản ghi, khi biết $N$ và $n$, dựa trên ý tưởng băm (hashing — Mục 6.4). Phương pháp của bạn chỉ nên sử dụng $O(n)$ ô nhớ và trung bình $O(n)$ đơn vị thời gian, đồng thời trình bày mẫu thu được dưới dạng một tập hợp đã sắp xếp các số nguyên $1 \le X_1 < X_2 < \cdots < X_n \le N$.

**17.** $[M22]$ (R. W. Floyd.) Hãy chứng minh rằng thuật toán sau đây sinh ra một mẫu ngẫu nhiên $S$ gồm $n$ số nguyên từ $\{1, \ldots, N\}$: Đặt $S \leftarrow \emptyset$; sau đó với $j \leftarrow N - n + 1$, $N - n + 2$, $\ldots$, $N$ (theo đúng thứ tự này), đặt $k \leftarrow \lfloor jU \rfloor + 1$ và
$$
S \leftarrow \begin{cases}
S \cup \{k\}, & \text{nếu } k \notin S; \\
S \cup \{j\}, & \text{nếu } k \in S.
\end{cases}
$$
