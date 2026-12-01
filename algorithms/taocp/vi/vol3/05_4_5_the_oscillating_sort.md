<!-- [Vol. 3 | Book Page 311 | PDF Page 322] -->

### \*5.4.5. Sắp xếp dao động (The Oscillating Sort)

Một cách tiếp cận hơi khác đối với việc sắp xếp trộn đã được giới thiệu bởi Sheldon Sobel trong *JACM* **9** (1962), 372–375. Thay vì bắt đầu bằng một lượt phân phối trong đó tất cả các mạch khởi đầu được phân tán ra các băng, ông đề xuất một thuật toán dao động qua lại giữa việc phân phối và việc trộn, sao cho phần lớn quá trình sắp xếp diễn ra trước khi dữ liệu đầu vào được duyệt qua hoàn toàn.

<!-- [Vol. 3 | Book Page 312 | PDF Page 323] -->

Chẳng hạn, giả sử rằng có năm băng khả dụng cho việc trộn. Phương pháp của Sobel sẽ sắp xếp $16$ mạch khởi đầu như sau:

| | Thao tác | T1 | T2 | T3 | T4 | T5 | Chi phí |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pha 1 | Phân phối | $A_1$ | $A_1$ | $A_1$ | $A_1$ | — | $4$ |
| Pha 2 | Trộn | — | — | — | — | $D_4$ | $4$ |
| Pha 3 | Phân phối | — | $A_1$ | $A_1$ | $A_1$ | $D_4 A_1$ | $4$ |
| Pha 4 | Trộn | $D_4$ | — | — | — | $D_4$ | $4$ |
| Pha 5 | Phân phối | $D_4 A_1$ | — | $A_1$ | $A_1$ | $D_4 A_1$ | $4$ |
| Pha 6 | Trộn | $D_4$ | $D_4$ | — | — | $D_4$ | $4$ |
| Pha 7 | Phân phối | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $D_4 A_1$ | $4$ |
| Pha 8 | Trộn | $D_4$ | $D_4$ | $D_4$ | — | $D_4$ | $4$ |
| Pha 9 | Trộn | — | — | — | $A_{16}$ | — | $16$ |

Ở đây, giống như trong Mục 5.4.4, chúng ta sử dụng $A_r$ và $D_r$ để biểu thị tương ứng cho các mạch tăng dần và giảm dần có độ dài tương đối $r$. Phương pháp bắt đầu bằng việc ghi một mạch khởi đầu lên mỗi băng trong bốn băng đầu, rồi trộn chúng (đọc ngược) lên băng thứ năm. Quá trình phân phối lại tiếp tục, lần này dịch vòng sang phải một vị trí xét theo các băng, và một phép trộn thứ hai tạo ra thêm một mạch $D_4$ nữa. Khi bốn mạch $D_4$ đã được hình thành theo cách này, một phép trộn bổ sung sẽ tạo ra $A_{16}$. Chúng ta có thể tiếp tục tạo thêm ba mạch $A_{16}$ nữa, trộn chúng thành một mạch $D_{64}$, và cứ thế tiếp tục cho đến khi đầu vào cạn kiệt. Không cần thiết phải biết trước độ dài của đầu vào.

Khi số lượng các mạch khởi đầu, $S$, bằng $4^m$, không khó để thấy rằng phương pháp này xử lý mỗi bản ghi đúng $m + 1$ lần: một lần trong lúc phân phối, và $m$ lần trong lúc trộn. Khi $S$ nằm giữa $4^{m-1}$ và $4^m$, chúng ta có thể giả sử rằng có các mạch giả hiện diện, đưa $S$ lên thành $4^m$; do đó tổng thời gian sắp xếp về cơ bản sẽ tương đương với $\lceil \log_4 S \rceil + 1$ lượt quét qua toàn bộ dữ liệu. Đây đúng bằng mức sẽ đạt được bởi một phép sắp xếp cân bằng trên *tám* băng; tổng quát, sắp xếp dao động với $T$ băng làm việc tương đương với trộn cân bằng với $2(T - 1)$ băng, bởi vì nó thực hiện
$$\lceil \log_{T-1} S \rceil + 1$$
lượt quét qua dữ liệu. Khi $S$ là một lũy thừa của $T - 1$, đây là mức tốt nhất mà *bất kỳ* phương pháp $T$-băng nào có thể làm được, bởi vì nó đạt tới cận dưới trong công thức 5.4.4–(9). Mặt khác, khi $S$ bằng
$$(T - 1)^{m-1} + 1,$$
chỉ lớn hơn một lũy thừa của $T - 1$ đúng một đơn vị, phương pháp này gây lãng phí gần như trọn một lượt quét.

Bài tập 2 chỉ ra cách loại bỏ một phần sự thiệt thòi này đối với những giá trị $S$ không phải là lũy thừa hoàn hảo, bằng cách sử dụng một chương trình con kết thúc đặc biệt. Một cải tiến xa hơn nữa đã được khám phá vào năm 1966 bởi Dennis L. Bencher, người đã gọi thủ tục của mình là "trộn đan chéo" — criss-cross merge [xem H. Wedekind, *Datenorganisation* (Berlin: W. de Gruyter, 1970), 164–166; xem thêm *Bằng sáng chế Hoa Kỳ 3540000* (1970)]. Ý tưởng chính là trì hoãn việc trộn cho đến khi thu thập được nhiều thông tin hơn về $S$. Chúng ta sẽ thảo luận một dạng hơi sửa đổi một chút của lược đồ gốc của Bencher.

<!-- [Vol. 3 | Book Page 313 | PDF Page 324] -->

Phép sắp xếp dao động cải tiến này diễn ra như sau:

| | Thao tác | T1 | T2 | T3 | T4 | T5 | Chi phí |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pha 1 | Phân phối | — | $A_1$ | $A_1$ | $A_1$ | $A_1$ | $4$ |
| Pha 2 | Phân phối | — | $A_1$ | $A_1 A_1$ | $A_1 A_1$ | $A_1 A_1$ | $3$ |
| Pha 3 | Trộn | $D_4$ | — | $A_1$ | $A_1$ | $A_1$ | $4$ |
| Pha 4 | Phân phối | $D_4 A_1$ | — | $A_1$ | $A_1 A_1$ | $A_1 A_1$ | $3$ |
| Pha 5 | Trộn | $D_4$ | $D_4$ | — | $A_1$ | $A_1$ | $4$ |
| Pha 6 | Phân phối | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $A_1 A_1$ | $3$ |
| Pha 7 | Trộn | $D_4$ | $D_4$ | $D_4$ | — | $A_1$ | $4$ |
| Pha 8 | Phân phối | $D_4 A_1$ | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $3$ |
| Pha 9 | Trộn | $D_4$ | $D_4$ | $D_4$ | $D_4$ | — | $4$ |

Chúng ta chưa trộn các mạch $D_4$ thành một mạch $A_{16}$ ngay tại thời điểm này (trừ phi đầu vào tình cờ đã cạn kiệt); chỉ sau khi tích lũy lên tới

| | Thao tác | T1 | T2 | T3 | T4 | T5 | Chi phí |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pha 15 | Trộn | $D_4 D_4$ | $D_4 D_4$ | $D_4 D_4$ | $D_4$ | — | $4$ |

chúng ta mới thu được

| | Thao tác | T1 | T2 | T3 | T4 | T5 | Chi phí |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pha 16 | Trộn | $D_4$ | $D_4$ | $D_4$ | — | $A_{16}$ | $16$ |

Mạch $A_{16}$ thứ hai sẽ xuất hiện sau khi có thêm ba mạch $D_4$ nữa được tạo ra,

| | Thao tác | T1 | T2 | T3 | T4 | T5 | Chi phí |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pha 22 | Trộn | $D_4 D_4$ | $D_4 D_4$ | $D_4$ | — | $A_{16} D_4$ | $4$ |
| Pha 23 | Trộn | $D_4$ | $D_4$ | — | $A_{16}$ | $A_{16}$ | $16$ |

và cứ thế tiếp tục (hãy so sánh với các Pha 1–5). Ưu điểm của lược đồ Bencher có thể thấy rõ chẳng hạn nếu chỉ có năm mạch khởi đầu: Phép sắp xếp dao động được sửa đổi như trong bài tập 2 sẽ thực hiện một phép trộn bốn đường (ở Pha 2) theo sau bởi một phép trộn hai đường, với tổng chi phí là $4 + 4 + 1 + 5 = 14$, trong khi lược đồ của Bencher sẽ thực hiện một phép trộn hai đường (ở Pha 3) theo sau bởi một phép trộn bốn đường, với tổng chi phí là $4 + 1 + 2 + 5 = 12$. Cả hai phương pháp cũng đều bao hàm một chi phí bổ sung nhỏ, cụ thể là một đơn vị tua lại trước phép trộn cuối cùng.

Một mô tả chính xác về phương pháp của Bencher xuất hiện trong Thuật toán B bên dưới. Thật không may, đây dường như là một thủ tục khó hiểu hơn là khó viết mã; giải thích kỹ thuật này cho một chiếc máy tính dễ hơn rất nhiều so với giải thích cho một nhà khoa học máy tính! Điều này một phần là bởi vì nó vốn có bản chất đệ quy nhưng đã được biểu diễn dưới dạng lặp rồi sau đó lại được tối ưu hóa đôi chút; độc giả có thể sẽ thấy cần phải lần theo quá trình hoạt động của thuật toán này vài lần trước khi phát hiện ra chuyện gì thực sự đang diễn ra.

**Thuật toán B** (*Sắp xếp dao động với phân phối "đan chéo"*). Thuật toán này lấy các mạch khởi đầu và phân tán chúng ra các băng, thỉnh thoảng tạm ngắt quá trình phân phối để trộn một số nội dung trên băng. Thuật toán sử dụng phép trộn $P$-đường, giả sử rằng có $T = P + 1 \ge 3$ thiết bị băng khả dụng — *không* tính thiết bị băng có thể cần dùng để chứa dữ liệu đầu vào. Các thiết bị băng phải cho phép đọc theo cả hai chiều thuận và ngược, và chúng được chỉ định bởi các con số $0, 1, \dots, P$. Các bảng sau đây được duy trì:

<!-- [Vol. 3 | Book Page 314 | PDF Page 325] -->

- `D`[$j$], $0 \le j \le P$: Số lượng mạch giả được giả định là đang hiện diện ở cuối băng $j$.
- `A`[$l, j$], $0 \le l \le L$, $0 \le j \le P$: Ở đây $L$ là một con số sao cho có tối đa $P^{L+1}$ mạch khởi đầu sẽ được đưa vào. Khi $\text{A}[l, j] = k \ge 0$, một mạch có độ dài danh nghĩa $P^k$ đang hiện diện trên băng $j$, tương ứng với "mức $l$" trong quá trình vận hành của thuật toán. Mạch này là tăng dần nếu $k$ chẵn, giảm dần nếu $k$ lẻ. Khi $\text{A}[l, j] < 0$, mức $l$ không sử dụng băng $j$.

Câu lệnh "Ghi một mạch khởi đầu lên băng $j$" là cách viết tắt cho các thao tác sau đây:
> Đặt $\text{A}[l, j] \leftarrow 0$. Nếu đầu vào đã cạn kiệt, tăng $\text{D}[j]$ thêm $1$; ngược lại ghi một mạch khởi đầu (theo thứ tự tăng dần) lên băng $j$.

Câu lệnh "Trộn sang băng $j$" là cách viết tắt cho các thao tác sau đây:
> Nếu $\text{D}[i] > 0$ với mọi $i \ne j$, giảm $\text{D}[i]$ đi $1$ với mọi $i \ne j$ và tăng $\text{D}[j]$ thêm $1$. Ngược lại trộn một mạch sang băng $j$, từ tất cả các băng $i \ne j$ sao cho $\text{D}[i] = 0$, và giảm $\text{D}[i]$ đi $1$ đối với tất cả các băng $i \ne j$ còn lại.

![Hình 77. Sắp xếp dao động, với phân phối "đan chéo".](../../assets/vol3/fig77_oscillating_sort_flowchart.png)

**Hình 77.** Sắp xếp dao động, với phân phối "đan chéo".

- **B1.** [Khởi tạo.] Đặt $\text{D}[j] \leftarrow 0$ với $0 \le j \le P$. Đặt $\text{A}[0, 0] \leftarrow -1$, $l \leftarrow 0$, $q \leftarrow 0$. Sau đó ghi một mạch khởi đầu lên băng $j$, với $1 \le j \le P$.
- **B2.** [Đã hết đầu vào chưa?] (Tại thời điểm này băng $q$ đang rỗng và các băng khác chứa tối đa một mạch trên mỗi băng.) Nếu vẫn còn dữ liệu đầu vào, chuyển tiếp sang bước B3. Nhưng nếu đầu vào đã cạn kiệt, tua lại tất cả các băng $j \ne q$ sao cho $\text{A}[0, j]$ là chẵn; sau đó trộn sang băng $q$, đọc thuận trên các băng vừa mới tua lại, và đọc ngược trên các băng còn lại. Bước này hoàn tất việc sắp xếp, với đầu ra nằm theo thứ tự tăng dần trên băng $q$.
- **B3.** [Bắt đầu mức mới.] Đặt $l \leftarrow l + 1$, $r \leftarrow q$, $s \leftarrow 0$, và $q \leftarrow (q + 1) \bmod T$. Ghi một mạch khởi đầu lên băng $(q + j) \bmod T$, với $1 \le j \le T - 2$. (Như vậy một mạch khởi đầu được ghi lên mỗi băng ngoại trừ hai băng $q$ và $r$.) Đặt $\text{A}[l, q] \leftarrow -1$ và $\text{A}[l, r] \leftarrow -2$.
- **B4.** [Sẵn sàng trộn chưa?] Nếu $\text{A}[l - 1, q] \ne s$, quay lại bước B3.

<!-- [Vol. 3 | Book Page 315 | PDF Page 326] -->

- **B5.** [Trộn.] (Tại thời điểm này $\text{A}[l - 1, q] = \text{A}[l, j] = s$ với mọi $j \ne q$, $j \ne r$.) Trộn sang băng $r$, đọc ngược. (Xem định nghĩa của thao tác này ở trên.) Sau đó đặt $s \leftarrow s + 1$, $l \leftarrow l - 1$, $\text{A}[l, r] \leftarrow s$, và $\text{A}[l, q] \leftarrow -1$. Đặt $r \leftarrow (2q - r) \bmod T$. (Tổng quát, chúng ta có $r = (q - 1) \bmod T$ khi $s$ chẵn, $r = (q + 1) \bmod T$ khi $s$ lẻ.)
- **B6.** [Mức đã hoàn tất chưa?] Nếu $l = 0$, chuyển sang B2. Ngược lại nếu $\text{A}[l, j] = s$ với mọi $j \ne q$ và $j \ne r$, chuyển sang B4. Ngược lại quay về B3. $\blacksquare$

Chúng ta có thể sử dụng kiểu chứng minh "quy nạp đệ quy" (recursion induction) để chỉ ra rằng thuật toán này đúng đắn, giống hệt như chúng ta đã làm đối với Thuật toán 2.3.1T. Giả sử rằng chúng ta bắt đầu tại bước B3 với $l = l_0$, $q = q_0$, $s_+ = \text{A}[l_0, (q_0 + 1) \bmod T]$, và $s_- = \text{A}[l_0, (q_0 - 1) \bmod T]$; và giả sử thêm rằng hoặc $s_+ = 0$ hoặc $s_- = 1$ hoặc $s_+ = 2$ hoặc $s_- = 3$ hoặc $\dots\,$. Ta có thể kiểm chứng bằng quy nạp rằng thuật toán cuối cùng sẽ đi tới bước B5 mà không làm thay đổi các hàng từ $0$ đến $l_0$ của `A`, và với $l = l_0 + 1$, $q = q_0 \pm 1$, $r = q_0$, và $s = s_+$ hoặc $s_-$, trong đó chúng ta chọn dấu $+$ nếu $s_+ = 0$ hoặc ($s_+ = 2$ và $s_- \ne 1$) hoặc ($s_+ = 4$ và $s_- \ne 1, 3$) hoặc $\dots$, và chúng ta chọn dấu $-$ nếu ($s_- = 1$ và $s_+ \ne 0$) hoặc ($s_- = 3$ và $s_+ \ne 0, 2$) hoặc $\dots\,$. Phép chứng minh phác thảo ở đây không được thanh lịch cho lắm, nhưng thuật toán đã được phát biểu dưới một hình thức phù hợp để cài đặt hơn là để kiểm chứng.

Hình 78 hiển thị hiệu năng của Thuật toán B, tính theo số lần trung bình mà mỗi bản ghi được trộn như một hàm theo số lượng $S$ các mạch khởi đầu, giả sử rằng các mạch khởi đầu có độ dài xấp xỉ bằng nhau. (Các đồ thị tương ứng cho sắp xếp đa pha và thác nước đã xuất hiện trong các Hình 70 và 74.) Một cải tiến nhỏ, được đề cập trong bài tập 3, đã được sử dụng khi lập biểu đồ này.

Một phương pháp có liên quan gọi là *sắp xếp xoay vòng* (gyrating sort) đã được phát triển bởi R. M. Karp, dựa trên lý thuyết trộn thứ tự trước mà chúng ta đã thảo luận trong Mục 5.4.4; xem *Combinatorial Algorithms*, biên tập bởi Randall Rustin (Algorithmics Press, 1972), 21–29.

**Đọc thuận.** Mẫu sắp xếp dao động dường như đòi hỏi khả năng đọc ngược, bởi vì chúng ta cần lưu trữ các mạch dài ở đâu đó trong khi đang trộn các mạch ngắn vừa mới được đưa vào. Tuy nhiên, M. A. Goetz [*Proc. AFIPS Spring Joint Comp. Conf.* **25** (1964), 599–607] đã khám phá ra một cách thực hiện sắp xếp dao động chỉ sử dụng việc đọc thuận và tua lại đơn giản. Phương pháp của ông khác biệt căn bản so với các lược đồ khác mà chúng ta đã thấy trong chương này, ở hai điểm:
- **a)** Dữ liệu đôi khi được ghi ở phần đầu của băng, với sự ngầm hiểu rằng dữ liệu hiện có ở *giữa* băng không bị phá hủy.
- **b)** Tất cả các mạch khởi đầu đều có một độ dài tối đa cố định.

Điều kiện (a) vi phạm tính chất vào trước ra trước mà chúng ta đã giả định là đặc trưng của việc đọc thuận, nhưng nó có thể được hiện thực hóa một cách đáng tin cậy nếu chừa lại một lượng băng trống đủ dài giữa các mạch và nếu các lỗi chẵn lẻ (parity errors) được bỏ qua vào những thời điểm thích hợp. Điều kiện (b) có xu hướng hơi thiếu tương thích với việc sử dụng hiệu quả phép chọn thay thế (replacement selection).

Phép sắp xếp dao động đọc thuận của Goetz mang một nét nổi bật có phần đáng ngờ là một trong những thuật toán đầu tiên được cấp bằng sáng chế với tư cách là một thuật toán thay vì một

<!-- [Vol. 3 | Book Page 316 | PDF Page 327] -->

thiết bị vật lý [*Bằng sáng chế Hoa Kỳ 3380029* (1968)]; trừ phi bị khiếu nại bác bỏ thành công, một bằng sáng chế như vậy làm cho việc sử dụng thuật toán trong một chương trình mà không có sự cho phép của chủ bằng sáng chế trở thành bất hợp pháp. Kỹ thuật sắp xếp dao động đọc ngược của Bencher cũng đã được IBM đăng ký bằng sáng chế vài năm sau đó. [Than ôi, chúng ta đã đi đến hồi kết của kỷ nguyên mà niềm vui khám phá ra một thuật toán mới đã là sự thỏa mãn đủ đầy! May thay phép sắp xếp dao động cũng không phải là đặc biệt tốt; hãy hy vọng rằng những người có tinh thần vì cộng đồng phát minh ra những thuật toán tốt nhất sẽ tiếp tục chia sẻ tự do các ý tưởng của họ. Tất nhiên bóng ma của việc người ta giữ bí mật hoàn toàn các kỹ thuật mới còn tồi tệ hơn nhiều so với sự xuất hiện công khai của các thuật toán bị độc quyền trong một thời gian giới hạn.]

Ý tưởng trung tâm trong phương pháp của Goetz là thu xếp mọi thứ sao cho mỗi băng bắt đầu bằng một mạch có độ dài tương đối $1$, theo sau bởi một mạch có độ dài tương đối $P$, rồi đến $P^2$, v.v. Chẳng hạn, khi $T = 5$ quá trình sắp xếp bắt đầu như sau, sử dụng dấu "$.$" để chỉ vị trí hiện tại của đầu đọc-ghi trên mỗi băng:

| | Thao tác | T1 | T2 | T3 | T4 | T5 | "Chi phí" | Ghi chú |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Pha 1 | Phân phối | $.A_1$ | $.A_1$ | $.A_1$ | $.A_1$ | $A_1.$ | $5$ | [T5 không tua lại] |
| Pha 2 | Trộn | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $4$ | [Bây giờ tua lại tất cả] |
| Pha 3 | Phân phối | $.A_1$ | $.A_1$ | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $4$ | [T4 không tua lại] |
| Pha 4 | Trộn | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $4$ | [Bây giờ tua lại tất cả] |
| Pha 5 | Phân phối | $.A_1$ | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T3 không tua lại] |
| Pha 6 | Trộn | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [Bây giờ tua lại tất cả] |
| Pha 7 | Phân phối | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T2 không tua lại] |
| Pha 8 | Trộn | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [Bây giờ tua lại tất cả] |
| Pha 9 | Phân phối | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T1 không tua lại] |
| Pha 10 | Trộn | $A_1 A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [Không tua lại] |
| Pha 11 | Trộn | $A_1 A_4 A_{16}.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $16$ | [Bây giờ tua lại tất cả] |

Và cứ thế tiếp tục. Trong suốt Pha 1, T1 đang tua lại trong khi T2 đang nhận dữ liệu đầu vào của nó, rồi T2 tua lại trong khi T3 nhận đầu vào, v.v. Cuối cùng, khi đầu vào cạn kiệt, các mạch giả sẽ bắt đầu xuất hiện, và đôi khi chúng ta sẽ cần phải hình dung rằng chúng đã được ghi tường minh lên băng với độ dài đầy đủ. Chẳng hạn, nếu $S = 18$, các mạch $A_1$ trên T4 và T5 sẽ là các mạch giả trong suốt Pha 9; chúng ta sẽ phải nhảy tiến lên phía trước trên T4 và T5 trong khi đang trộn từ T2 và T3 sang T1 ở Pha 10, bởi vì chúng ta phải đi tới được vị trí các mạch $A_4$ trên T4 và T5 để chuẩn bị cho Pha 11. Mặt khác, mạch giả $A_1$ trên T1 lại không cần phải xuất hiện một cách tường minh. Như vậy phần "tàn cuộc" (endgame) hơi lắt léo một chút.

Một ví dụ khác của phương pháp này xuất hiện trong mục kế tiếp.

### BÀI TẬP

**1.** $[22]$ Nội dung trong bài minh họa phép sắp xếp dao động gốc của Sobel cho $T = 5$ và $S = 16$. Hãy đưa ra một đặc tả chính xác của một thuật toán tổng quát hóa thủ tục đó, sắp xếp $S = P^L$ mạch khởi đầu trên $T = P + 1 \ge 3$ băng. Hãy cố gắng trình bày thật đơn giản.

**2.** $[24]$ Nếu $S = 6$ trong phương pháp gốc của Sobel, chúng ta có thể giả vờ rằng $S = 16$ và có $11$ mạch giả đang hiện diện. Khi đó Pha 3 trong ví dụ của bài sẽ đặt các mạch giả $A_0$ lên T4 và T5; Pha 4 sẽ trộn các mạch $A_1$ trên T2 và T3 thành một mạch $D_2$ trên T1; các Pha 5–8 sẽ không làm gì cả; và Pha 9 sẽ tạo ra $A_6$ trên T4. Sẽ tốt hơn

<!-- [Vol. 3 | Book Page 317 | PDF Page 328] -->

![Hình 78. Hiệu năng của sắp xếp dao động, sử dụng kỹ thuật của Thuật toán B và bài tập 3.](../../assets/vol3/fig78_oscillating_sort_efficiency.png)

**Hình 78.** Hiệu năng của sắp xếp dao động, sử dụng kỹ thuật của Thuật toán B và bài tập 3.

nếu tua lại T2 và T3 ngay sau Pha 3, rồi tạo ra $A_6$ ngay lập tức trên T4 bằng phép trộn ba đường.

Hãy chỉ ra cách sửa đổi thuật toán của bài tập 1, sao cho thu được một cách kết thúc cải tiến như thế này khi $S$ không phải là một lũy thừa hoàn hảo của $P$.

**3.** $► [29]$ Hãy lập một biểu đồ hiển thị hành vi của Thuật toán B khi $T = 3$, giả sử rằng có chín mạch khởi đầu. Hãy chỉ ra rằng thủ tục đó rõ ràng kém hiệu quả ở một chỗ, và đề xuất những chỉnh sửa cho Thuật toán B nhằm khắc phục tình trạng đó.

**4.** $[21]$ Bước B3 đặt $\text{A}[l, q]$ và $\text{A}[l, r]$ thành các giá trị âm. Hãy chứng tỏ rằng một trong hai thao tác này luôn dư thừa, bởi vì mục tương ứng trong bảng `A` không bao giờ được nhìn tới.

**5.** $[M25]$ Gọi $S$ là số lượng các mạch khởi đầu hiện diện trong đầu vào của Thuật toán B. Những giá trị nào của $S$ *không đòi hỏi tua lại* trong bước B2?
