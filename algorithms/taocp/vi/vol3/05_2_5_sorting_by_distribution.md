<!-- [Vol. 3 | Book Page 168 | PDF Page 179] -->

# 5.2.5. Sắp xếp bằng cách phân phối (Sorting by Distribution)

Bây giờ chúng ta đến với một lớp các phương pháp sắp xếp thú vị mà về bản chất là hoàn toàn *trái ngược* với phép trộn, khi được xét từ một góc độ mà ta sẽ thảo luận

<!-- [Vol. 3 | Book Page 169 | PDF Page 180] -->

trong Mục 5.4.7. Các phương pháp này đã được sử dụng để sắp xếp phiếu đục lỗ trong nhiều năm, từ rất lâu trước khi máy tính điện tử tồn tại. Cùng cách tiếp cận đó có thể được điều chỉnh cho lập trình máy tính, và nó thường được biết đến với tên gọi “sắp xếp theo thùng” (bucket sorting), “sắp xếp theo cơ số” (radix sorting), hay “sắp xếp theo chữ số” (digital sorting), bởi vì nó dựa trên các chữ số của khóa.

Giả sử ta muốn sắp xếp một bộ bài tây gồm 52 lá bài. Ta có thể định nghĩa
$$\texttt{A} < 2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < 10 < \texttt{J} < \texttt{Q} < \texttt{K},$$
là một thứ tự của các mệnh giá (face values), và đối với các chất (suits) ta có thể định nghĩa
$$\clubsuit < \diamondsuit < \heartsuit < \spadesuit.$$
Một lá bài đứng trước một lá bài khác nếu (i) chất của nó nhỏ hơn chất kia, hoặc (ii) chất của nó bằng chất kia nhưng mệnh giá của nó nhỏ hơn. (Đây là một trường hợp cụ thể của *thứ tự từ điển* — lexicographic ordering — giữa các cặp có thứ tự của các đối tượng; xem bài tập 5–2.) Như vậy
$$\texttt{A}\clubsuit < 2\clubsuit < \cdots < \texttt{K}\clubsuit < \texttt{A}\diamondsuit < \cdots < \texttt{Q}\spadesuit < \texttt{K}\spadesuit.$$

Ta có thể sắp xếp các lá bài bằng bất kỳ phương pháp nào đã thảo luận. Những người chơi bài thường dùng một kỹ thuật hơi tương tự với ý tưởng đằng sau sắp xếp đổi chỗ theo cơ số (radix exchange): Đầu tiên họ chia các lá bài thành bốn chồng theo chất, sau đó họ xoay xở với từng chồng riêng lẻ cho đến khi mọi thứ vào đúng thứ tự.

Nhưng có một cách nhanh hơn để thực hiện trò này! Đầu tiên hãy chia các lá bài ngửa mặt lên thành 13 chồng, mỗi chồng ứng với một mệnh giá. Sau đó gom các chồng này lại bằng cách đặt các lá Át (A) ở dưới đáy, các lá 2 ngửa mặt lên đặt lên trên chúng, rồi đến các lá 3, v.v., cuối cùng đặt các lá Già (K) (ngửa mặt lên) ở trên cùng. Lật úp bộ bài xuống và chia một lần nữa, lần này thành bốn chồng ứng với bốn chất. (Một lần nữa bạn lại lật ngửa các lá bài lên khi chia chúng.) Bằng cách gom các chồng kết quả lại với nhau, với chất chuồn ($\clubsuit$) ở dưới đáy, rồi đến rô ($\diamondsuit$), cơ ($\heartsuit$), và bích ($\spadesuit$), bạn sẽ thu được bộ bài theo thứ tự hoàn hảo.

Cùng ý tưởng đó áp dụng được cho việc sắp xếp các con số và dữ liệu chữ cái. Tại sao nó lại hoạt động được? Bởi vì (trong ví dụ bộ bài của chúng ta) nếu hai lá bài đi vào hai chồng khác nhau trong lần chia cuối cùng, chúng có chất khác nhau, nên lá bài có chất thấp hơn sẽ nhỏ hơn. Nhưng nếu hai lá bài có cùng chất (và do đó đi vào cùng một chồng), thì chúng đã nằm sẵn theo đúng thứ tự nhờ lần sắp xếp trước đó. Nói cách khác, các mệnh giá sẽ nằm theo thứ tự tăng dần trên mỗi chồng trong số bốn chồng khi ta chia các lá bài ở lượt thứ hai. Cùng phép chứng minh này có thể được trừu tượng hóa để chỉ ra rằng bất kỳ thứ tự từ điển nào cũng có thể được sắp xếp theo cách này; để xem chi tiết, hãy xem lời giải của bài tập 5–2 ở đầu chương này.

Phương pháp sắp xếp vừa mô tả không phải là điều hiển nhiên ngay lập tức, và không rõ ai là người đầu tiên khám phá ra thực tế là nó hoạt động thuận tiện đến vậy. Một cuốn sách mỏng dày 19 trang có tựa đề “The Inventory Simplified” (Kiểm kê đơn giản hóa), được xuất bản bởi bộ phận Tabulating Machines Company của IBM vào năm 1923, đã trình bày một phương pháp Kế hoạch Chữ số (Digit Plan) thú vị để lập tổng của các tích trên Máy Sắp xếp Điện (Electric Sorting Machine) của họ: Chẳng hạn, giả sử rằng ta muốn nhân con số được đục lỗ ở các cột 1–10 với con số được đục lỗ ở các cột 23–25, và tính tổng tất cả các tích này cho một số lượng lớn phiếu đục lỗ. Ta có thể sắp xếp trước tiên trên cột 25, sau đó sử dụng Máy Lập bảng (Tabulating Machine) để tìm các đại lượng $a_1, a_2, \ldots, a_9$, trong đó $a_k$ là tổng

<!-- [Vol. 3 | Book Page 170 | PDF Page 181] -->

của các cột 1–10 lấy trên tất cả các phiếu có chữ số $k$ ở cột 25. Sau đó ta có thể sắp xếp trên cột 24, tìm các tổng tương tự $b_1, b_2, \ldots, b_9$; và tương tự trên cột 23, thu được $c_1, c_2, \ldots, c_9$. Tổng của các tích cần tìm dễ dàng thấy là bằng
$$a_1 + 2a_2 + \cdots + 9a_9 + 10b_1 + 20b_2 + \cdots + 90b_9 + 100c_1 + 200c_2 + \cdots + 900c_9.$$
Phương pháp lập bảng bằng phiếu đục lỗ này dẫn một cách tự nhiên tới sự khám phá ra phương pháp sắp xếp theo cơ số ưu tiên chữ số có trọng số thấp nhất trước (least-significant-digit-first radix sorting), nên có lẽ nó đã trở nên quen thuộc với những người vận hành máy. Tài liệu xuất bản đầu tiên nhắc tới nguyên lý này cho việc sắp xếp xuất hiện trong bài thảo luận sớm của L. J. Comrie về thiết bị phiếu đục lỗ [*Transactions of the Office Machinery Users’ Assoc.*, Ltd. (1929), 25–37, đặc biệt là trang 28].

Để xử lý sắp xếp theo cơ số bên trong một máy tính, ta phải quyết định xem sẽ làm gì với các chồng (piles). Giả sử có $M$ chồng; ta có thể dành riêng $M$ vùng bộ nhớ, di chuyển mỗi bản ghi từ vùng đầu vào sang vùng chồng thích hợp của nó. Nhưng cách này không ổn, vì mỗi vùng phải đủ lớn để chứa $N$ phần tử, và sẽ cần tới $(M + 1)N$ chỗ chứa bản ghi. Do đó hầu hết mọi người đã bác bỏ ý tưởng sắp xếp theo cơ số bên trong máy tính, cho đến khi H. H. Seward [Luận văn Thạc sĩ, M.I.T. Digital Computer Laboratory Report R-232 (1954), 25–28] chỉ ra rằng ta có thể đạt được cùng hiệu quả đó chỉ với $2N$ vùng bản ghi và $M$ trường đếm. Ta chỉ đơn giản đếm xem có bao nhiêu phần tử sẽ nằm trong mỗi chồng trong số $M$ chồng, bằng cách thực hiện một lượt duyệt sơ bộ qua dữ liệu; điều này cho ta biết chính xác cách cấp phát bộ nhớ cho các chồng. Ta đã sử dụng cùng ý tưởng này trong “sắp xếp đếm phân phối” (distribution counting sort), Thuật toán 5.2D.

Như vậy sắp xếp theo cơ số có thể được thực hiện như sau: Bắt đầu với một phép sắp xếp phân phối dựa trên *chữ số có trọng số thấp nhất* (least significant digit) của các khóa (trong ký hiệu cơ số $M$), di chuyển các bản ghi từ vùng đầu vào sang vùng phụ trợ. Sau đó thực hiện một phép sắp xếp phân phối khác, trên chữ số có trọng số thấp tiếp theo, di chuyển các bản ghi trở lại vùng đầu vào ban đầu; và cứ thế tiếp tục, cho đến khi lượt cuối cùng (trên chữ số có trọng số cao nhất) đưa tất cả các bản ghi vào đúng thứ tự mong muốn.

Nếu ta có một máy tính thập phân với các khóa 12 chữ số, và nếu $N$ khá lớn, ta có thể chọn $M = 1000$ (coi ba chữ số thập phân như một chữ số cơ số 1000); khi đó việc sắp xếp sẽ hoàn tất trong bốn lượt, bất kể kích thước của $N$. Tương tự, nếu ta có một máy tính nhị phân và một khóa 40 bit, ta có thể đặt $M = 1024 = 2^{10}$ và hoàn tất việc sắp xếp trong bốn lượt. Thực chất mỗi lượt bao gồm ba phần (đếm, cấp phát, di chuyển); E. H. Friend [*JACM* **3** (1956), 151] đã đề xuất kết hợp hai trong số các phần đó với chi phí thêm $M$ ô nhớ nữa, bằng cách tích lũy các số đếm cho lượt $k + 1$ ngay trong khi đang di chuyển các bản ghi ở lượt $k$.

Bảng 1 cho thấy cách áp dụng một phép sắp xếp theo cơ số như vậy cho 16 số ví dụ của chúng ta, với $M = 10$. Sắp xếp theo cơ số nhìn chung không hữu ích đối với $N$ nhỏ như vậy, nên một ví dụ nhỏ như thế này nhằm mục đích minh họa tính đầy đủ hơn là tính hiệu quả của phương pháp.

Tuy nhiên, một độc giả “hiện đại”, nhạy bén sẽ lưu ý rằng toàn bộ ý tưởng về việc thực hiện đếm chữ số để cấp phát lưu trữ bị gắn chặt với những quan niệm cũ kỹ về biểu diễn dữ liệu tuần tự. Ta biết rằng cấp phát *liên kết* (linked allocation) được thiết kế chuyên biệt để xử lý một tập hợp các bảng có kích thước biến thiên, nên rất tự nhiên khi chọn một cấu trúc dữ liệu liên kết cho sắp xếp theo cơ số. Vì ta duyệt qua từng chồng một cách tuần tự, tất cả

<!-- [Vol. 3 | Book Page 171 | PDF Page 182] -->

**Bảng 1**
SẮP XẾP THEO CƠ SỐ (RADIX SORTING)

$$\begin{array}{l@{\ \ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
\hline
\text{Nội dung vùng đầu vào:} & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 \\[2pt]
\text{Số đếm phân phối chữ số hàng đơn vị:} & 1 & 1 & 2 & 3 & 1 & 2 & 1 & 3 & 1 & 1 & & & & & & \\[2pt]
\text{Cấp phát lưu trữ dựa trên các số đếm này:} & 1 & 2 & 4 & 7 & 8 & 10 & 11 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Nội dung vùng phụ trợ:} & 170 & 061 & 512 & 612 & 503 & 653 & 703 & 154 & 275 & 765 & 426 & 087 & 897 & 677 & 908 & 509 \\[2pt]
\text{Số đếm phân phối chữ số hàng chục:} & 4 & 2 & 1 & 0 & 0 & 2 & 2 & 3 & 1 & 1 & & & & & & \\[2pt]
\text{Cấp phát lưu trữ dựa trên các số đếm này:} & 4 & 6 & 7 & 7 & 7 & 9 & 11 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Nội dung vùng đầu vào:} & 503 & 703 & 908 & 509 & 512 & 612 & 426 & 653 & 154 & 061 & 765 & 170 & 275 & 677 & 087 & 897 \\[2pt]
\text{Số đếm phân phối chữ số hàng trăm:} & 2 & 2 & 1 & 0 & 1 & 3 & 3 & 2 & 1 & 1 & & & & & & \\[2pt]
\text{Cấp phát lưu trữ dựa trên các số đếm này:} & 2 & 4 & 5 & 5 & 6 & 9 & 12 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Nội dung vùng phụ trợ:} & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 \\
\hline
\end{array}$$

những gì ta cần là một liên kết đơn từ mỗi phần tử tới phần tử kế tiếp của nó. Hơn nữa, ta không bao giờ cần phải di chuyển các bản ghi; ta chỉ đơn thuần điều chỉnh các liên kết và vui vẻ tiến dọc theo các danh sách. Lượng bộ nhớ cần thiết là $(1 + \epsilon)N + 2\epsilon M$ bản ghi, trong đó $\epsilon$ là lượng không gian được chiếm bởi một trường liên kết. Các chi tiết hình thức của thủ tục này khá thú vị vì chúng cung cấp một ví dụ tuyệt vời về các thao tác cấu trúc dữ liệu điển hình, kết hợp cấp phát tuần tự và cấp phát liên kết:

**Thuật toán R** (*Sắp xếp danh sách theo cơ số — Radix list sort*). Các bản ghi $R_1, \ldots, R_N$ đều được giả sử là chứa một trường `LINK`. Các khóa của chúng được giả sử là các bộ $p$ thành phần ($p$-tuples)
$$(a_1, a_2, \ldots, a_p), \qquad 0 \le a_i < M, \tag{1}$$
trong đó thứ tự được định nghĩa theo kiểu từ điển sao cho
$$(a_1, a_2, \ldots, a_p) < (b_1, b_2, \ldots, b_p) \tag{2}$$
khi và chỉ khi với một chỉ số $j$ nào đó, $1 \le j \le p$, ta có
$$a_i = b_i \quad \text{với mọi } i < j, \qquad \text{nhưng} \qquad a_j < b_j. \tag{3}$$
Nói riêng, các khóa có thể được coi như các con số được viết theo ký hiệu cơ số $M$,
$$a_1 M^{p-1} + a_2 M^{p-2} \cdots + a_{p-1} M + a_p, \tag{4}$$
và trong trường hợp này thứ tự từ điển tương ứng với thứ tự thông thường của các số không âm. Các khóa cũng có thể là các chuỗi chữ cái, v.v.

Việc sắp xếp được thực hiện bằng cách duy trì $M$ “chồng” (piles) bản ghi, theo một cách hoàn toàn song hành với hoạt động của máy sắp xếp phiếu đục lỗ. Các chồng này thực chất là các hàng đợi (queues) theo nghĩa của Chương 2, vì ta liên kết chúng lại với nhau sao cho chúng được duyệt theo kiểu vào-trước-ra-trước. Có hai biến con trỏ `TOP[i]` và `BOTM[i]` cho mỗi chồng, $0 \le i < M$, và ta giả sử như trong Chương 2 rằng
$$\text{LINK(LOC(BOTM[}i\text{]))} \equiv \text{BOTM[}i\text{]}. \tag{5}$$

<!-- [Vol. 3 | Book Page 172 | PDF Page 183] -->

![Hình 32. Sắp xếp danh sách theo cơ số.](../../assets/vol3/fig_05_32_radix_list_sort_flowchart.png)

- **R1.** [Lặp theo $k$.] Lúc bắt đầu, đặt $\text{P} \leftarrow \text{LOC}(R_N)$, một con trỏ trỏ tới bản ghi cuối cùng. Sau đó thực hiện các bước từ R2 đến R6 với $k = 1, 2, \ldots, p$. (Các bước từ R2 đến R6 cấu thành một “lượt”.) Sau đó thuật toán kết thúc, với `P` trỏ tới bản ghi có khóa nhỏ nhất, `LINK(P)` trỏ tới bản ghi có khóa nhỏ tiếp theo, rồi đến `LINK(LINK(P))`, v.v.; trường `LINK` trong bản ghi cuối cùng sẽ là $\Lambda$.
- **R2.** [Đặt các chồng thành rỗng.] Đặt $\text{TOP}[i] \leftarrow \text{LOC}(\text{BOTM}[i])$ và $\text{BOTM}[i] \leftarrow \Lambda$, với $0 \le i < M$.
- **R3.** [Trích xuất chữ số thứ $k$ của khóa.] Giả sử `KEY(P)`, khóa trong bản ghi được tham chiếu bởi `P`, là $(a_1, a_2, \ldots, a_p)$; đặt $i \leftarrow a_{p+1-k}$, chữ số có trọng số thấp thứ $k$ của khóa này.
- **R4.** [Điều chỉnh các liên kết.] Đặt $\text{LINK}(\text{TOP}[i]) \leftarrow \text{P}$, sau đó đặt $\text{TOP}[i] \leftarrow \text{P}$.
- **R5.** [Bước sang bản ghi tiếp theo.] Nếu $k = 1$ (lượt đầu tiên) và nếu $\text{P} = \text{LOC}(R_j)$, với một $j \ne 1$ nào đó, đặt $\text{P} \leftarrow \text{LOC}(R_{j-1})$ và quay lại R3. Nếu $k > 1$ (các lượt tiếp theo), đặt $\text{P} \leftarrow \text{LINK(P)}$, và quay lại R3 nếu $\text{P} \ne \Lambda$.
- **R6.** [Thực hiện Thuật toán H.] (Lúc này ta đã phân phối xong tất cả các phần tử vào các chồng.) Thực hiện Thuật toán H dưới đây, thuật toán này “móc nối” (hooks together) các chồng riêng lẻ lại thành một danh sách duy nhất, để chuẩn bị cho lượt tiếp theo. Sau đó đặt $\text{P} \leftarrow \text{BOTM}[0]$, một con trỏ trỏ tới phần tử đầu tiên của danh sách vừa được móc nối. (Xem bài tập 3.) $\blacksquare$

**Thuật toán H** (*Móc nối các hàng đợi — Hooking-up of queues*). Cho $M$ hàng đợi, được liên kết theo các quy ước của Thuật toán R, thuật toán này điều chỉnh nhiều nhất $M$ liên kết sao cho một hàng đợi duy nhất được tạo ra, với `BOTM[0]` trỏ tới phần tử đầu tiên, và với chồng $0$ đứng trước chồng $1 \ldots$ đứng trước chồng $M - 1$.

- **H1.** [Khởi tạo.] Đặt $i \leftarrow 0$.
- **H2.** [Trỏ tới đỉnh chồng.] Đặt $\text{P} \leftarrow \text{TOP}[i]$.
- **H3.** [Chồng tiếp theo.] Tăng $i$ lên $1$. Nếu $i = M$, đặt $\text{LINK(P)} \leftarrow \Lambda$ và kết thúc thuật toán.
- **H4.** [Chồng có rỗng không?] Nếu $\text{BOTM}[i] = \Lambda$, quay lại H3.
- **H5.** [Buộc các chồng lại với nhau.] Đặt $\text{LINK(P)} \leftarrow \text{BOTM}[i]$. Quay lại H2. $\blacksquare$

<!-- [Vol. 3 | Book Page 173 | PDF Page 184] -->

Hình 33 hiển thị nội dung của các chồng sau mỗi lượt trong ba lượt, khi 16 số ví dụ của chúng ta được sắp xếp với $M = 10$. Thuật toán R rất dễ lập trình cho máy MIX, một khi đã tìm ra cách thích hợp để xử lý sự thay đổi qua từng lượt của các bước R3 và R5. Chương trình dưới đây thực hiện việc này mà không hy sinh chút tốc độ nào trong vòng lặp trong, bằng cách ghi đè (overlaying) hai trong số các lệnh. Lưu ý rằng `TOP[i]` và `BOTM[i]` có thể được đóng gói vào cùng một từ máy.

![Hình 33. Sắp xếp theo cơ số sử dụng cấp phát liên kết: nội dung của mười chồng sau mỗi lượt.](../../assets/vol3/fig_05_33_radix_sort_linked_piles.png)

**Chương trình R** (*Sắp xếp danh sách theo cơ số — Radix list sort*). Các bản ghi đã cho tại các ô nhớ từ `INPUT+1` đến `INPUT+N` được giả sử là có $p = 3$ thành phần $(a_1, a_2, a_3)$ được lưu trữ tương ứng trong các trường `(1:1)`, `(2:2)`, và `(3:3)`. (Như vậy $M$ được giả sử là nhỏ hơn hoặc bằng kích thước byte của máy MIX.) Trường `(4:5)` của mỗi bản ghi là `LINK` của nó. Ta đặt $\text{TOP}[i] \equiv \text{PILES} + i(1:2)$ và $\text{BOTM}[i] \equiv \text{PILES} + i(4:5)$, với $0 \le i < M$. Rất thuận tiện để tạo các liên kết tương đối so với vị trí `INPUT`, sao cho $\text{LOC}(\text{BOTM}[i]) = \text{PILES} + i - \text{INPUT}$; do đó để tránh các liên kết âm, ta muốn bảng `PILES` nằm ở

<!-- [Vol. 3 | Book Page 174 | PDF Page 185] -->

các ô nhớ cao hơn bảng `INPUT`. Các thanh ghi chỉ số được gán như sau: $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv i$, $\text{rI3} \equiv 3 - k$, $\text{rI4} \equiv \text{TOP}[i]$; trong khi thực hiện Thuật toán H, $\text{rI2} \equiv i - M$.

```mixal
01 LINK  EQU  4:5
02 TOP   EQU  1:2
03 START ENT1 N                  1       R1. Lặp theo k. P = LOC(R_N).
04       ENT3 2                  1       k <- 1.
05 2H    ENT2 M-1                3       R2. Đặt các chồng thành rỗng.
06       ENTA PILES-INPUT,2      3M      LOC(BOTM[i])
07       STA  PILES,2(TOP)       3M         -> TOP[i]
08       STZ  PILES,2(LINK)      3M      BOTM[i] <- Lambda.
09       DEC2 1                  3M
10       J2NN *-4                3M      M > i >= 0.
11       LDA  R3SW,3             3
12       STA  3F                 3       Sửa đổi các lệnh cho lượt k.
13       LDA  R5SW,3             3
14       STA  5F                 3
15 3H    [LD2  INPUT,1(3:3)]             R3. Trích xuất chữ số thứ k của khóa.
16 4H    LD4  PILES,2(TOP)       3N      R4. Điều chỉnh các liên kết.
17       ST1  INPUT,4(LINK)      3N      LINK(TOP[i]) <- P.
18       ST1  PILES,2(TOP)       3N      TOP[i] <- P.
19 5H    [DEC1 1]                        R5. Bước sang bản ghi tiếp theo.
20       J1NZ 3B                 3N      Tới R3 nếu chưa hết lượt.
21 6H    ENN2 M                  3       R6. Thực hiện Thuật toán H.
22       JMP  7F                 3       Tới H2 với i <- 0.
23 R3SW  LD2  INPUT,1(1:1)       N       Lệnh cho R3 khi k = 3.
24       LD2  INPUT,1(2:2)       N       Lệnh cho R3 khi k = 2.
25       LD2  INPUT,1(3:3)       N       Lệnh cho R3 khi k = 1.
26 R5SW  LD1  INPUT,1(LINK)      N       Lệnh cho R5 khi k = 3.
27       LD1  INPUT,1(LINK)      N       Lệnh cho R5 khi k = 2.
28       DEC1 1                  N       Lệnh cho R5 khi k = 1.
29 9H    LDA  PILES+M,2(LINK)    3M - 3  H4. Chồng có rỗng không?
30       JAZ  8F                 3M - 3  Tới H3 nếu BOTM[i] = Lambda.
31       STA  INPUT,1(LINK)      3M-3-E  H5. Buộc các chồng lại với nhau.
32 7H    LD1  PILES+M,2(TOP)     3M - E  H2. Trỏ tới đỉnh chồng.
33 8H    INC2 1                  3M      H3. Chồng tiếp theo. i <- i + 1.
34       J2NZ 9B                 3M      Tới H4 nếu i != M.
35       STZ  INPUT,1(LINK)      3       LINK(P) <- Lambda.
36       LD1  PILES(LINK)        3       P <- BOTM[0].
37       DEC3 1                  3
38       J3NN 2B                 3       Lặp với 1 <= k <= 3.  ◼
```

Thời gian chạy của Chương trình R là $32N + 48M + 38 - 4E$, trong đó $N$ là số lượng bản ghi đầu vào, $M$ là cơ số (số lượng chồng), và $E$ là số lần xuất hiện các chồng rỗng. Kết quả này rất khả quan khi so sánh với các chương trình khác mà ta đã xây dựng dựa trên những giả định tương tự (Chương trình 5.2.1M, 5.2.4L). Một phiên bản $p$ lượt của chương trình sẽ tốn $(11p - 1)N + O(pM)$ đơn vị thời gian; nhân tố quyết định trong thời gian chạy là vòng lặp trong, bao gồm năm lần tham chiếu bộ nhớ và một lần rẽ nhánh. Trên một máy tính điển hình, ta sẽ có $M = b^r$ và $p = \lceil t/r \rceil$, trong đó $t$ là số lượng chữ số cơ số $b$ trong các khóa;


<!-- [Vol. 3 | Book Page 175 | PDF Page 186] -->

việc tăng $r$ sẽ làm giảm $p$, vì vậy các công thức này có thể được sử dụng để xác định một giá trị tốt nhất của $r$.

Biến số duy nhất trong thời gian chạy là $E$, số lượng chồng rỗng được quan sát thấy ở bước H4. Nếu ta coi mỗi dãy trong số $M^N$ dãy chữ số cơ số $M$ là có cùng xác suất xảy ra, ta biết từ nghiên cứu về “phép kiểm định bài tố (poker test)” trong Mục 3.3.2D rằng có $M - r$ chồng rỗng với xác suất
$$\frac{M(M - 1) \ldots (M - r + 1)}{M^N} \left\{\begin{matrix} N \\ r \end{matrix}\right\} \tag{6}$$
ở mỗi lượt, trong đó $\left\{\begin{matrix} N \\ r \end{matrix}\right\}$ là số Stirling loại hai. Theo bài tập 6,
$$E = \left(\text{min } \max(M - N, 0)p, \;\; \text{ave } M\left(1 - \frac{1}{M}\right)^N p, \;\; \text{max } (M - 1)p\right). \tag{7}$$

Một số lượng ngày càng tăng các máy tính “đường ống” (pipeline) hoặc “nghiền số” (number-crunching) đã xuất hiện trong những năm gần đây. Các máy này có nhiều bộ số học và mạch nhìn trước (look-ahead circuitry) giúp cho việc tham chiếu bộ nhớ và tính toán có thể gối đầu lên nhau ở mức độ cao; nhưng hiệu suất của chúng suy giảm đáng kể khi có mặt các lệnh rẽ nhánh có điều kiện, trừ khi nhánh đó hầu như luôn đi theo cùng một hướng. Vòng lặp trong của sắp xếp theo cơ số rất thích ứng với các máy như vậy, bởi vì nó là một phép tính lặp thẳng có dạng nghiền số điển hình. Do đó *sắp xếp theo cơ số thường hiệu quả hơn bất kỳ phương pháp đã biết nào khác cho việc sắp xếp nội bộ trên những máy như vậy*, miễn là $N$ không quá nhỏ và các khóa không quá dài.

Tất nhiên, sắp xếp theo cơ số không hiệu quả lắm khi các khóa cực kỳ dài. Ví dụ, hãy tưởng tượng việc sắp xếp các số thập phân dài 60 chữ số bằng 20 lượt sắp xếp theo cơ số, sử dụng $M = 10^3$; sẽ có rất ít cặp số có xu hướng trùng khớp nhau ở 9 chữ số đầu tiên của chúng, nên 17 lượt đầu tiên hầu như chẳng giải quyết được việc gì đáng kể. Trong phân tích của chúng ta về sắp xếp đổi chỗ theo cơ số (radix exchange sorting), ta đã thấy rằng không cần thiết phải kiểm tra nhiều bit của khóa khi ta nhìn vào các khóa từ bên trái thay vì từ bên phải. Do đó chúng ta hãy xem xét lại ý tưởng về một phép sắp xếp theo cơ số bắt đầu tại chữ số có trọng số cao nhất (MSD — most significant digit) thay vì chữ số có trọng số thấp nhất (LSD — least significant digit).

Ta đã nhận xét rằng phương pháp cơ số ưu tiên MSD tự gợi mở một cách rất tự nhiên; trên thực tế, không khó để hiểu tại sao bưu điện lại sử dụng một phương pháp như vậy để phân loại thư từ. Một tập hợp lớn các bức thư có thể được phân loại vào các túi riêng biệt ứng với các khu vực địa lý khác nhau; mỗi túi này sau đó chứa một số lượng thư nhỏ hơn có thể được phân loại độc lập với các túi khác, thành các phân vùng địa lý ngày càng nhỏ hơn và chi tiết hơn. (Thật vậy, các túi thư có thể được vận chuyển tới gần điểm đích của chúng hơn trước khi được phân loại tiếp, hoặc ngay trong khi đang được phân loại tiếp.) Nguyên lý “chia để trị” này khá hấp dẫn, và lý do duy nhất khiến nó không hoạt động đặc biệt tốt khi sắp xếp phiếu đục lỗ là vì cuối cùng nó tốn quá nhiều thời gian xoay xở với những chồng phiếu rất nhỏ. Thuật toán R tương đối hiệu quả, mặc dù nó xét LSD trước, bởi vì ta không bao giờ có quá $M$ chồng, và các chồng chỉ cần được móc nối lại với nhau $p$ lần. Mặt khác, không khó để thiết kế một phương pháp cơ số ưu tiên MSD sử dụng bộ nhớ liên kết, với các liên kết âm giống như trong Thuật toán 5.2.4L để biểu thị ranh giới

<!-- [Vol. 3 | Book Page 176 | PDF Page 187] -->

giữa các chồng. (Xem bài tập 10.) Khó khăn chính là các chồng rỗng có xu hướng sinh sôi nảy nở và tiêu tốn rất nhiều thời gian trong một phương pháp ưu tiên MSD.

Có lẽ sự thỏa hiệp tốt nhất đã được đề xuất bởi M. D. MacLaren [*JACM* **13** (1966), 404–411], người khuyên dùng phép sắp xếp ưu tiên LSD như trong Thuật toán R, nhưng *chỉ áp dụng cho các chữ số có trọng số cao nhất*. Cách này không sắp xếp hoàn toàn tệp, nhưng nó thường đưa tệp về trạng thái gần như có thứ tự sao cho còn lại rất ít nghịch thế; do đó có thể dùng sắp xếp chèn trực tiếp để hoàn tất công việc. Phân tích của chúng ta về Chương trình 5.2.1M cũng áp dụng được cho tình huống này, sao cho nếu các khóa được phân phối đều thì ta sẽ có trung bình $\frac{1}{4}N(N - 1)M^{-p}$ nghịch thế còn lại trong tệp sau khi sắp xếp trên $p$ chữ số đầu tiên. (Xem Phương trình 5.2.1–(17) và bài tập 5.2.1–38.) MacLaren đã tính số lần tham chiếu bộ nhớ trung bình trên mỗi phần tử được sắp xếp, và cách chọn tối ưu của $M$ và $p$ (giả sử rằng $M$ là một lũy thừa của 2, các khóa được phân phối đều, và $N/M^p \le 0.1$ để độ lệch khỏi tính đồng đều là có thể chấp nhận được) hóa ra được cho bởi bảng sau đây:
$$\begin{array}{r@{\ \ }r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
N = & 100 & 1000 & 10000 & 100000 & 1000000 & 10^7 & 10^8 & 10^9 \\[2pt]
M\text{ tốt nhất} = & 32 & 128 & 512 & 1024 & 8192 & 2^{15} & 2^{17} & 2^{19} \\[2pt]
p\text{ tốt nhất} = & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 \\[2pt]
\beta(N) = & 19.3 & 18.5 & 18.2 & 18.1 & 18.0 & 18.0 & 18.0 & 18.0
\end{array}$$
Ở đây $\beta(N)$ ký hiệu cho số lần tham chiếu bộ nhớ trung bình trên mỗi phần tử được sắp xếp,
$$\beta(N) = 5p + 8 + \frac{2pM}{N} + \frac{N - 1}{2M^p} - \frac{H_N}{N}; \tag{8}$$
đại lượng này bị chặn khi $N \to \infty$, nếu ta lấy $p = 2$ và $M > \sqrt{N}$, vì vậy thời gian sắp xếp trung bình thực chất là $O(N)$ thay vì bậc $N\log N$. Phương pháp này là một sự cải tiến so với chèn nhiều danh sách (multiple list insertion — Chương trình 5.2.1M), vốn về cơ bản là trường hợp $p = 1$. Bài tập 12 đưa ra thủ tục thú vị của MacLaren để sắp xếp lại lần cuối một tệp đã được sắp xếp danh sách một phần.

Ta cũng có thể tránh các trường liên kết bằng cách sử dụng các phương pháp của Thuật toán 5.2D và bài tập 5.2–13, sao cho chỉ cần $O(\sqrt{N})$ ô nhớ bổ sung ngoài không gian cần thiết cho bản thân các bản ghi. Thời gian sắp xếp trung bình tỷ lệ với $N$ nếu các bản ghi đầu vào được phân phối đều.

W. Dobosiewicz đã thu được những kết quả tốt bằng cách sử dụng sắp xếp phân phối ưu tiên MSD cho đến khi đạt tới các tệp con ngắn, với quá trình phân phối được ràng buộc sao cho $M/2$ chồng đầu tiên được đảm bảo nhận từ 25% đến 75% số bản ghi [xem *Inf. Proc. Letters* **7** (1978), 1–6; **8** (1979), 170–172]; điều này đảm bảo rằng thời gian trung bình để sắp xếp các khóa đồng đều sẽ là $O(N)$ trong khi trường hợp xấu nhất sẽ là $O(N\log N)$. Các bài báo của ông đã truyền cảm hứng cho một số nhà nghiên cứu khác thiết kế các thuật toán tính toán địa chỉ mới, trong đó giàu tính gợi mở nhất có lẽ là lược đồ 2 mức sau đây của Markku Tamminen [*J. Algorithms* **6** (1985), 138–144]: Giả sử rằng tất cả các khóa đều là các số phân số trong nửa khoảng $[0 \mathinner{.\,.} 1)$. Đầu tiên phân phối $N$ bản ghi vào $\lfloor N/8 \rfloor$ thùng (bins) bằng cách ánh xạ khóa $K$ vào thùng $\lfloor KN/8 \rfloor$. Sau đó giả sử thùng $k$ nhận được $N_k$ bản ghi; nếu $N_k \le 16$, hãy sắp xếp nó bằng chèn trực tiếp, ngược lại

<!-- [Vol. 3 | Book Page 177 | PDF Page 188] -->

hãy sắp xếp nó bằng phương pháp phân-phối-cộng-chèn kiểu MacLaren vào $M^2$ thùng, trong đó $M^2 \approx 10N_k$. Tamminen đã chứng minh kết quả đáng kinh ngạc sau đây:

**Định lý T.** *Tồn tại một hằng số $T$ sao cho phương pháp sắp xếp vừa mô tả thực hiện nhiều nhất $TN$ phép toán tính trung bình, bất cứ khi nào các khóa là các số ngẫu nhiên độc lập có hàm mật độ $f(x)$ bị chặn và khả tích Riemann với $0 \le x \le 1$. (Hằng số $T$ không phụ thuộc vào $f$.)*

*Chứng minh.* Xem bài tập 18. Về mặt trực giác, lần phân phối đầu tiên vào $N/8$ chồng tìm ra các khoảng mà trong đó $f$ xấp xỉ hằng số; lần phân phối thứ hai sau đó sẽ làm cho kích thước thùng kỳ vọng xấp xỉ hằng số. $\blacksquare$

Một số phiên bản của sắp xếp theo cơ số đã được tinh chỉnh tốt để sắp xếp các mảng lớn chứa các chuỗi chữ cái được mô tả trong một bài báo bổ ích của P. M. McIlroy, K. Bostic, và M. D. McIlroy, *Computing Systems* **6** (1993), 5–27.

## BÀI TẬP (EXERCISES)

**1.** ► $[20]$ Thuật toán của bài tập 5.2–13 chỉ ra cách thực hiện sắp xếp phân phối chỉ với $N$ vùng bản ghi (và $M$ trường đếm), thay vì $2N$ vùng bản ghi. Điều này có dẫn đến một sự cải tiến so với thuật toán sắp xếp theo cơ số được minh họa trong Bảng 1 hay không?

**2.** $[13]$ Thuật toán R có phải là một phương pháp sắp xếp ổn định không?

**3.** $[15]$ Giải thích tại sao Thuật toán H lại làm cho `BOTM[0]` trỏ tới bản ghi đầu tiên trong hàng đợi đã “móc nối”, *ngay cả khi chồng $0$ có thể rỗng*.

**4.** ► $[23]$ Thuật toán R giữ $M$ chồng được liên kết với nhau như các hàng đợi (vào-trước-ra-trước). Hãy khám phá ý tưởng liên kết các chồng như những *ngăn xếp* (stacks) thay vào đó. (Các mũi tên trong Hình 33 sẽ hướng xuống dưới thay vì hướng lên trên, và bảng `BOTM` sẽ không còn cần thiết.) Chỉ ra rằng nếu các chồng được “móc nối với nhau” theo một thứ tự thích hợp, ta có thể đạt được một phương pháp sắp xếp hợp lệ. Điều này có dẫn đến một thuật toán đơn giản hơn hay nhanh hơn không?

**5.** $[20]$ Cần thực hiện những thay đổi nào đối với Chương trình R để nó sắp xếp các khóa tám byte thay vì các khóa ba byte? Giả sử rằng các byte có trọng số cao nhất của $K_i$ được lưu trữ tại ô nhớ $\text{KEY} + i(1:5)$, trong khi ba byte có trọng số thấp nhất nằm tại ô nhớ $\text{INPUT} + i(1:3)$ như hiện tại. Thời gian chạy của chương trình là bao nhiêu, sau khi những thay đổi này đã được thực hiện?

**6.** $[M24]$ Đặt $g_{MN}(z) = \sum p_{MNk} z^k$, trong đó $p_{MNk}$ là xác suất có đúng $k$ chồng rỗng hiện diện sau khi một lượt sắp xếp theo cơ số ngẫu nhiên đưa $N$ phần tử vào $M$ chồng.
- a) Chỉ ra rằng $g_{M(N+1)}(z) = g_{MN}(z) + ((1 - z)/M) g'_{MN}(z)$.
- b) Sử dụng hệ thức này để tìm các biểu thức đơn giản cho kỳ vọng và phương sai của phân phối xác suất này, như một hàm theo $M$ và $N$.

**7.** $[20]$ Thảo luận những điểm tương đồng và khác biệt giữa Thuật toán R và sắp xếp đổi chỗ theo cơ số (Thuật toán 5.2.2R).

**8.** ► $[20]$ Các thuật toán sắp xếp theo cơ số được thảo luận trong bài giả sử rằng tất cả các khóa đang được sắp xếp đều không âm. Cần thực hiện những thay đổi gì đối với các thuật toán khi các khóa là các con số được biểu diễn theo ký hiệu *bù hai* (two's complement) hoặc *bù một* (ones' complement)?

**9.** $[20]$ Tiếp tục bài tập 8, cần thực hiện những thay đổi gì đối với các thuật toán khi các khóa là các con số được biểu diễn theo ký hiệu *dấu-độ lớn* (signed-magnitude)?

<!-- [Vol. 3 | Book Page 178 | PDF Page 189] -->

**10.** $[30]$ Thiết kế một thuật toán sắp xếp theo cơ số ưu tiên chữ số có trọng số cao nhất (MSD-first) hiệu quả có sử dụng bộ nhớ liên kết. (Khi kích thước của các tệp con giảm xuống, sẽ rất khôn ngoan nếu giảm $M$, và sử dụng một phương pháp phi cơ số trên các tệp con thực sự ngắn.)

**11.** $[16]$ Mười sáu số đầu vào hiển thị trong Bảng 1 bắt đầu với 41 nghịch thế; sau khi việc sắp xếp hoàn tất, tất nhiên không còn nghịch thế nào. Sẽ có bao nhiêu nghịch thế hiện diện trong tệp nếu ta bỏ qua lượt 1, chỉ thực hiện sắp xếp theo cơ số trên các chữ số hàng chục và hàng trăm? Sẽ có bao nhiêu nghịch thế hiện diện nếu ta bỏ qua cả lượt 1 lẫn lượt 2?

**12.** $[24]$ (M. D. MacLaren.) Giả sử rằng Thuật toán R chỉ mới được áp dụng cho $p$ chữ số đầu tiên của các khóa thực tế; như vậy tệp gần như đã được sắp xếp khi ta đọc nó theo thứ tự của các liên kết, nhưng các khóa trùng nhau ở $p$ chữ số đầu tiên có thể nằm sai thứ tự. Hãy thiết kế một thuật toán sắp xếp lại các bản ghi tại chỗ sao cho các khóa của chúng có thứ tự $K_1 \le K_2 \le \cdots \le K_N$. [*Gợi ý:* Trường hợp đặc biệt khi tệp đã được sắp xếp hoàn hảo xuất hiện trong lời giải của bài tập 5.2–12; ta có thể kết hợp điều này với sắp xếp chèn trực tiếp mà không làm mất tính hiệu quả, vì còn lại rất ít nghịch thế trong tệp.]

**13.** $[40]$ Cài đặt phương pháp sắp xếp nội bộ được gợi ý trong bài ở cuối mục này, tạo ra một chương trình con sắp xếp dữ liệu ngẫu nhiên trong $O(N)$ đơn vị thời gian chỉ với $O(\sqrt{N})$ ô nhớ bổ sung.

**14.** $[22]$ Dãy các lá bài tây

![Dãy các lá bài tây](../../assets/vol3/fig_05_2_5_ex14_playing_cards.png)

có thể được sắp xếp theo thứ tự tăng dần $\texttt{A}\ 2\ \ldots\ \texttt{J}\ \texttt{Q}\ \texttt{K}$ từ trên xuống dưới trong hai lượt, chỉ sử dụng hai chồng để lưu trữ trung gian: Chia các lá bài úp mặt xuống thành hai chồng chứa tương ứng $\texttt{A}\ 2\ 9\ 3\ 10$ và $4\ \texttt{J}\ 5\ 6\ \texttt{Q}\ \texttt{K}\ 7\ 8$ (từ dưới lên trên); sau đó đặt chồng thứ hai lên trên chồng thứ nhất, lật ngửa bộ bài lên, và chia thành hai chồng $\texttt{A}\ 2\ 3\ 4\ 5\ 6\ 7\ 8$, $9\ 10\ \texttt{J}\ \texttt{Q}\ \texttt{K}$. Gom các chồng này lại, lật ngửa chúng lên, và bạn đã hoàn tất.

Hãy chứng minh rằng dãy các lá bài này không thể được sắp xếp theo thứ tự *giảm dần* $\texttt{K}\ \texttt{Q}\ \texttt{J}\ \ldots\ 2\ \texttt{A}$ từ trên xuống dưới trong hai lượt, ngay cả khi bạn được phép sử dụng tới ba chồng để lưu trữ trung gian. (Việc chia bài luôn phải được thực hiện từ đỉnh của bộ bài, lật úp các lá bài xuống khi chúng được chia. Từ trên xuống dưới tương ứng với từ phải sang trái trong hình minh họa.)

**15.** $[M25]$ Xét bài toán ở bài tập 14 khi tất cả các lá bài phải được chia ngửa mặt lên thay vì úp mặt xuống. Như vậy, một lượt có thể được dùng để chuyển đổi thứ tự tăng dần thành thứ tự giảm dần. Cần bao nhiêu lượt chia?

**16.** ► $[25]$ Thiết kế một thuật toán để sắp xếp các chuỗi $\alpha_1, \ldots, \alpha_n$ trên một bảng chữ cái gồm $m$ chữ cái theo thứ tự từ điển. Tổng thời gian chạy của thuật toán của bạn phải là $O(m + n + N)$, trong đó $N = |\alpha_1| + \cdots + |\alpha_n|$ là tổng độ dài của tất cả các chuỗi.

<!-- [Vol. 3 | Book Page 179 | PDF Page 190] -->

**17.** $[15]$ Trong phép sắp xếp phân phối hai mức được đề xuất bởi Tamminen (xem Định lý T), tại sao một phương pháp kiểu MacLaren lại được sử dụng cho mức phân phối thứ hai mà không phải cho mức thứ nhất?

**18.** $[HM26]$ Chứng minh Định lý T. *Gợi ý:* Trước hết hãy chỉ ra rằng thuật toán phân-phối-cộng-chèn của MacLaren thực hiện $O(BN)$ phép toán tính trung bình, khi nó được áp dụng cho các khóa ngẫu nhiên độc lập có hàm mật độ xác suất thỏa mãn $f(x) \le B$ với $0 \le x \le 1$.

> *Để phân loại các gốc từ và các từ*
> *chúng tôi đã sử dụng 1100 chiếc hộp hình thoi,*
> *và dùng các khay cho các dạng từ.*
> — GEORGE V. WIGRAM (1843)
