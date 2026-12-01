<!-- [Vol. 3 | Book Page 138 | PDF Page 149] -->

# 5.2.3. Sắp xếp bằng cách chọn (Sorting by Selection)

Một họ kỹ thuật sắp xếp quan trọng khác dựa trên ý tưởng chọn lặp đi lặp lại. Phương pháp chọn đơn giản nhất có lẽ là như sau:

- i) Tìm khóa nhỏ nhất; chuyển bản ghi tương ứng sang vùng xuất (output area); sau đó thay thế khóa đó bằng giá trị $\infty$ (được giả sử là lớn hơn bất kỳ khóa thực tế nào).
- ii) Lặp lại bước (i). Lần này khóa nhỏ thứ hai sẽ được chọn, vì khóa nhỏ nhất đã bị thay thế bằng $\infty$.
- iii) Tiếp tục lặp lại bước (i) cho đến khi $N$ bản ghi đã được chọn.

<!-- [Vol. 3 | Book Page 139 | PDF Page 150] -->

Một phương pháp chọn đòi hỏi tất cả các phần tử đầu vào phải có mặt trước khi việc sắp xếp có thể tiến hành, và nó tạo ra các kết quả đầu ra cuối cùng lần lượt từng phần tử một theo thứ tự. Về bản chất, điều này ngược lại với sắp xếp chèn (insertion), nơi các đầu vào được tiếp nhận tuần tự nhưng ta không biết bất kỳ kết quả đầu ra cuối cùng nào cho đến khi việc sắp xếp hoàn tất.

Bước (i) bao gồm $N - 1$ phép so sánh mỗi khi một bản ghi mới được chọn, và nó cũng đòi hỏi một vùng xuất riêng biệt trong bộ nhớ. Nhưng rõ ràng ta có thể làm tốt hơn: Ta có thể di chuyển bản ghi được chọn vào đúng vị trí cuối cùng của nó bằng cách tráo đổi (hoán vị) nó với bản ghi hiện đang chiếm giữ vị trí đó. Khi đó ta không cần xét lại vị trí ấy trong các lần chọn tiếp theo, và ta cũng không cần phải xử lý các khóa vô cực. Ý tưởng này mang lại thuật toán sắp xếp chọn đầu tiên của chúng ta.

**Thuật toán S** (*Sắp xếp chọn trực tiếp — Straight selection sort*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp lại tại chỗ (in place); sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ có thứ tự $K_1 \le \cdots \le K_N$. Việc sắp xếp dựa trên phương pháp vừa nêu trên, ngoại trừ một điểm là việc chọn phần tử *lớn nhất* trước tiên, rồi đến phần tử lớn thứ hai, v.v., tỏ ra thuận tiện hơn.

- **S1.** [Lặp theo $j$.] Thực hiện các bước S2 và S3 với $j = N, N - 1, \ldots, 2$.
- **S2.** [Tìm $\max(K_1, \ldots, K_j)$.] Tìm kiếm qua các khóa $K_j, K_{j-1}, \ldots, K_1$ để tìm một khóa cực đại; giả sử đó là $K_i$, trong đó $i$ lớn nhất có thể.
- **S3.** [Tráo đổi với $R_j$.] Hoán đổi hai bản ghi $R_i \leftrightarrow R_j$. (Lúc này các bản ghi $R_j, \ldots, R_N$ đã nằm ở vị trí cuối cùng của chúng.) $\blacksquare$

![Hình 21. Sắp xếp chọn trực tiếp.](../../assets/vol3/fig_05_21_straight_selection_sorting.png)

Bảng 1 minh họa hoạt động của thuật toán này trên mười sáu khóa ví dụ của chúng ta. Các phần tử là ứng cử viên cho giá trị cực đại trong quá trình tìm kiếm từ phải sang trái ở bước S2 được in đậm.

**Bảng 1**
SẮP XẾP CHỌN TRỰC TIẾP (STRAIGHT SELECTION SORTING)

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }l}
\hline
503 & 087 & 512 & 061 & \mathbf{908} & 170 & \mathbf{897} & 275 & 653 & 426 & 154 & 509 & 612 & 677 & \mathbf{765} & \mathbf{703}\!\mid \\
503 & 087 & 512 & 061 & 703 & 170 & \mathbf{897} & 275 & 653 & 426 & 154 & 509 & 612 & 677 & \mathbf{765}\!\mid & \!\!908 \\
503 & 087 & 512 & 061 & 703 & 170 & \mathbf{765} & 275 & 653 & 426 & 154 & 509 & 612 & \mathbf{677}\!\mid & \!\!897 & 908 \\
503 & 087 & 512 & 061 & \mathbf{703} & 170 & \mathbf{677} & 275 & \mathbf{653} & 426 & 154 & 509 & \mathbf{612}\!\mid & \!\!765 & 897 & 908 \\
503 & 087 & 512 & 061 & 612 & 170 & \mathbf{677} & 275 & \mathbf{653} & 426 & 154 & \mathbf{509}\!\mid & \!\!703 & 765 & 897 & 908 \\
503 & 087 & 512 & 061 & 612 & 170 & 509 & 275 & \mathbf{653} & \mathbf{426} & \mathbf{154}\!\mid & \!\!677 & 703 & 765 & 897 & 908 \\
\multicolumn{16}{l}{\ldots} \\
061\!\mid & \!\!087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 \\
\hline
\end{array}$$

<!-- [Vol. 3 | Book Page 140 | PDF Page 151] -->

Chương trình MIX tương ứng khá đơn giản:

**Chương trình S** (*Sắp xếp chọn trực tiếp — Straight selection sort*). Giống như trong các chương trình trước của chương này, các bản ghi tại các ô nhớ từ `INPUT+1` đến `INPUT+N` được sắp xếp tại chỗ, trên khóa dài trọn một từ máy (full-word key). $\text{rA} \equiv \text{cực đại hiện tại}$, $\text{rI1} \equiv j - 1$, $\text{rI2} \equiv k$ (vị trí tìm kiếm hiện tại), $\text{rI3} \equiv i$. Giả sử rằng $N \ge 2$.

```mixal
01 START ENT1 N-1        1      S1. Lặp theo j. j <- N.
02 2H    ENT2 0,1        N - 1  S2. Tìm max(K_1, ..., K_j). k <- j - 1.
03       ENT3 1,1        N - 1  i <- j.
04       LDA  INPUT,3    N - 1  rA <- K_i.
05 8H    CMPA INPUT,2    A
06       JGE  *+3        A      Nhảy nếu K_i >= K_k.
07       ENT3 0,2        B      Ngược lại đặt i <- k,
08       LDA  INPUT,3    B        rA <- K_i.
09       DEC2 1          A      k <- k - 1.
10       J2P  8B         A      Lặp lại nếu k > 0.
11       LDX  INPUT+1,1  N - 1  S3. Tráo đổi với R_j.
12       STX  INPUT,3    N - 1  R_i <- R_j.
13       STA  INPUT+1,1  N - 1  R_j <- rA.
14       DEC1 1          N - 1
15       J1P  2B         N - 1  N >= j >= 2.  ◼
```

Thời gian chạy của chương trình này phụ thuộc vào số lượng phần tử $N$; số phép so sánh $A$; và số lần thay đổi giá trị cực đại tính từ phải sang trái $B$. Dễ thấy rằng
$$A = \binom{N}{2} = \frac{1}{2}N(N - 1), \tag{1}$$
bất kể giá trị của các khóa đầu vào; do đó chỉ có $B$ là biến thiên. Mặc dù sắp xếp chọn trực tiếp rất đơn giản, đại lượng $B$ này lại không dễ phân tích một cách chính xác. Các bài tập từ 3 đến 6 chỉ ra rằng
$$B = \bigl(\text{min } 0, \text{ ave } (N + 1)H_N - 2N, \text{ max } \lfloor N^2/4 \rfloor\bigr); \tag{2}$$
trong trường hợp này, giá trị cực đại hóa ra lại đặc biệt thú vị. Độ lệch chuẩn của $B$ có bậc $N^{3/4}$; xem bài tập 7.

Như vậy thời gian chạy trung bình của Chương trình S là $2.5N^2 + 3(N + 1)H_N + 3.5N - 11$ đơn vị, chỉ chậm hơn một chút so với sắp xếp chèn trực tiếp (Chương trình 5.2.1S). Thật thú vị khi so sánh Thuật toán S với sắp xếp nổi bọt (Thuật toán 5.2.2B), bởi vì sắp xếp nổi bọt có thể được xem như một thuật toán chọn mà đôi khi chọn nhiều hơn một phần tử cùng một lúc. Vì lý do này, sắp xếp nổi bọt thường thực hiện ít phép so sánh hơn so với chọn trực tiếp và có vẻ đáng ưa chuộng hơn; nhưng trên thực tế Chương trình 5.2.2B lại chậm hơn Chương trình S gấp hơn hai lần! Sắp xếp nổi bọt bị bất lợi bởi thực tế là nó thực hiện quá nhiều phép tráo đổi, trong khi chọn trực tiếp đòi hỏi rất ít sự di chuyển dữ liệu.

**Các cải tiến của sắp xếp chọn trực tiếp.** Có cách nào để cải thiện phương pháp chọn được sử dụng trong Thuật toán S hay không? Chẳng hạn, xét việc tìm kiếm phần tử cực đại trong bước S2; liệu có cách nào nhanh hơn đáng kể để tìm phần tử cực đại không? Câu trả lời cho câu hỏi thứ hai là *không*!

<!-- [Vol. 3 | Book Page 141 | PDF Page 152] -->

**Bổ đề M.** *Mọi thuật toán tìm phần tử cực đại trong $n$ phần tử, dựa trên việc so sánh từng cặp phần tử, đều phải thực hiện ít nhất $n - 1$ phép so sánh.*

*Chứng minh.* Nếu ta thực hiện ít hơn $n - 1$ phép so sánh, sẽ có ít nhất hai phần tử chưa bao giờ được phát hiện là nhỏ hơn bất kỳ phần tử nào khác. Do đó ta không biết phần tử nào trong hai phần tử này lớn hơn, và ta không thể xác định được phần tử cực đại. $\blacksquare$

Như vậy, bất kỳ quá trình chọn nào tìm phần tử lớn nhất đều phải thực hiện ít nhất $n - 1$ phép so sánh; và ta có thể nghi ngờ rằng mọi phương pháp sắp xếp dựa trên $n$ lần chọn lặp lại đều không tránh khỏi việc đòi hỏi $\Omega(n^2)$ phép toán. Nhưng may mắn thay, Bổ đề M chỉ áp dụng cho bước chọn *đầu tiên*; các lần chọn tiếp theo có thể tận dụng thông tin đã thu được trước đó. Ví dụ, các bài tập 8 và 9 chỉ ra rằng một thay đổi tương đối đơn giản đối với Thuật toán S sẽ cắt giảm một nửa số phép so sánh trung bình.

Xét 16 số trong Bảng 1; một cách để tiết kiệm thời gian trong các lần chọn lặp lại là coi chúng như bốn nhóm, mỗi nhóm gồm bốn phần tử. Ta có thể bắt đầu bằng cách xác định phần tử lớn nhất trong mỗi nhóm, cụ thể là các khóa tương ứng
$$512, \, 908, \, 653, \, 765;$$
phần tử lớn nhất trong bốn phần tử này, $908$, khi đó chính là phần tử lớn nhất của toàn bộ tệp. Để tìm phần tử lớn thứ hai, ta chỉ cần nhìn vào $512, 653, 765$, và ba phần tử còn lại của nhóm chứa $908$; phần tử lớn nhất của $\{170, 897, 275\}$ là $897$, và phần tử lớn nhất của
$$512, \, 897, \, 653, \, 765$$
là $897$. Tương tự, để tìm phần tử lớn thứ ba, ta xác định phần tử lớn nhất của $\{170, 275\}$ rồi sau đó là phần tử lớn nhất của
$$512, \, 275, \, 653, \, 765.$$
Mỗi lần chọn sau lần đầu tiên tốn nhiều nhất là 5 phép so sánh bổ sung. Tổng quát, nếu $N$ là một số chính phương, ta có thể chia tệp thành $\sqrt{N}$ nhóm, mỗi nhóm gồm $\sqrt{N}$ phần tử; mỗi lần chọn sau lần đầu tiên tốn nhiều nhất $\sqrt{N} - 2$ phép so sánh bên trong nhóm của phần tử vừa được chọn trước đó, cộng với $\sqrt{N} - 1$ phép so sánh giữa các “trưởng nhóm” (group leaders). Ý tưởng này được gọi là *chọn bậc hai* (quadratic selection); tổng thời gian thực thi của nó là $O(N\sqrt{N})$, tốt hơn đáng kể so với bậc $N^2$.

Chọn bậc hai được công bố lần đầu tiên bởi E. H. Friend [*JACM* **3** (1956), 152–154], người đã chỉ ra rằng cùng ý tưởng đó có thể được tổng quát hóa thành chọn bậc ba, bậc bốn, và các bậc cao hơn. Chẳng hạn, chọn bậc ba chia tệp thành $\sqrt[3]{N}$ nhóm lớn, mỗi nhóm lớn chứa $\sqrt[3]{N}$ nhóm nhỏ, mỗi nhóm nhỏ chứa $\sqrt[3]{N}$ bản ghi; thời gian thực thi tỷ lệ với $N\sqrt[3]{N}$. Nếu đẩy ý tưởng này tới giới hạn cuối cùng của nó, ta sẽ đi đến cái mà Friend gọi là “chọn bậc $n$”, dựa trên cấu trúc cây nhị phân. Phương pháp này có thời gian thực thi tỷ lệ với $N \log N$; ta sẽ gọi nó là *sắp xếp chọn bằng cây* (tree selection).

**Sắp xếp chọn bằng cây (Tree selection).** Các nguyên lý của sắp xếp chọn bằng cây rất dễ hiểu thông qua các trận đấu trong một “giải đấu loại trực tiếp” (knockout tournament) điển hình. Chẳng hạn, hãy xét

<!-- [Vol. 3 | Book Page 142 | PDF Page 153] -->

kết quả của giải đấu bóng bàn được hiển thị trong Hình 22; ở mức dưới cùng, Kim thắng Sandy và Chris thắng Lou, sau đó ở vòng tiếp theo Chris thắng Kim, v.v.

![Hình 22. Một giải đấu bóng bàn.](../../assets/vol3/fig_05_22_ping_pong_tournament.png)

Hình 22 cho thấy Chris là nhà vô địch trong số tám vận động viên, và cần $8 - 1 = 7$ trận đấu/phép so sánh để xác định sự kiện này. Pat không nhất thiết là người giỏi thứ nhì; bất kỳ ai từng bị Chris đánh bại, kể cả người thua ngay từ vòng một là Lou, đều có khả năng là người giỏi thứ nhì. Ta có thể xác định người giỏi thứ nhì bằng cách cho Lou đấu với Kim, và người thắng trận đó đấu với Pat; chỉ cần thêm hai trận đấu nữa để tìm ra người giỏi thứ nhì, nhờ vào cấu trúc mà ta đã ghi nhớ từ các trận đấu trước đó.

Tổng quát, ta có thể “xuất” (output) vận động viên ở gốc của cây, và đấu lại giải đấu như thể vận động viên đó bị ốm và không thể thi đấu tốt. Khi đó người giỏi thứ nhì ban đầu sẽ vươn lên gốc; và để tính lại những người chiến thắng ở các mức trên của cây, chỉ có một đường đi duy nhất cần phải thay đổi. Suy ra rằng cần ít hơn $\lceil \lg N \rceil$ phép so sánh bổ sung để chọn ra người giỏi thứ nhì. Cùng thủ tục đó sẽ tìm ra người giỏi thứ ba, v.v.; do đó tổng thời gian cho một phép sắp xếp chọn như vậy sẽ xấp xỉ tỷ lệ với $N \log N$, như đã khẳng định ở trên.

Hình 23 minh họa hoạt động của sắp xếp chọn bằng cây trên 16 số ví dụ của chúng ta. Lưu ý rằng ta cần biết khóa ở gốc xuất phát từ đâu, để biết vị trí cần chèn giá trị “$-\infty$” tiếp theo. Vì vậy mỗi nút nhánh của cây thực chất nên chứa một con trỏ hoặc chỉ số xác định vị trí của khóa liên quan, thay vì bản thân khóa đó. Suy ra rằng ta cần không gian bộ nhớ cho $N$ bản ghi đầu vào, $N - 1$ con trỏ, và $N$ bản ghi đầu ra hoặc con trỏ tới các bản ghi đó. (Tất nhiên, nếu đầu ra được ghi ra băng từ hoặc đĩa từ, ta không cần giữ lại các bản ghi đầu ra trong bộ nhớ tốc độ cao.)

Độc giả nên dừng lại ở điểm này và làm bài tập 10, bởi vì việc nắm vững các nguyên lý cơ bản của sắp xếp chọn bằng cây sẽ giúp ta dễ dàng trân trọng hơn những cải tiến đáng kinh ngạc mà chúng ta sắp thảo luận.

Một cách để sửa đổi phương pháp chọn bằng cây, về cơ bản được giới thiệu bởi K. E. Iverson [*A Programming Language* (Wiley, 1962), 223–227], giúp loại bỏ nhu cầu dùng con trỏ bằng cách “nhìn trước” (looking ahead) theo kiểu sau đây: Khi người thắng của một trận đấu ở mức đáy của cây được đưa lên trên, giá trị chiến thắng có thể được thay thế ngay lập tức bằng $-\infty$ ở mức đáy; và bất cứ khi nào một người thắng di chuyển lên từ nhánh này sang nhánh khác, ta có thể thay thế giá trị tương ứng bằng giá trị mà cuối cùng sẽ phải di chuyển lên vị trí vừa bị bỏ trống đó (cụ thể là khóa lớn hơn trong hai khóa ở ngay bên dưới). Lặp lại thao tác này nhiều lần nhất có thể sẽ biến đổi Hình 23(a) thành Hình 24.


<!-- [Vol. 3 | Book Page 143 | PDF Page 154] -->

![Hình 23. Một ví dụ về sắp xếp chọn bằng cây.](../../assets/vol3/fig_05_23_tree_selection_sorting.png)

![Hình 24. Nguyên lý Peter áp dụng vào việc sắp xếp. Mọi người đều thăng tiến tới mức độ bất tài của mình trong hệ thống phân cấp.](../../assets/vol3/fig_05_24_peter_principle_sorting.png)

<!-- [Vol. 3 | Book Page 144 | PDF Page 155] -->

Một khi cây đã được thiết lập theo cách này, ta có thể tiến hành sắp xếp bằng phương pháp “từ trên xuống” (top-down), thay vì phương pháp “từ dưới lên” (bottom-up) của Hình 23: Ta xuất phần tử gốc, sau đó đưa hậu duệ lớn nhất của nó lên thay, rồi lại đưa hậu duệ lớn nhất của phần tử vừa nêu lên thay, và cứ thế tiếp tục. Quá trình này bắt đầu trông ít giống một giải đấu bóng bàn hơn mà giống với một hệ thống thăng chức trong công ty hơn.

Độc giả có thể dễ dàng nhận thấy phương pháp từ trên xuống này có ưu điểm là tránh được các phép so sánh dư thừa giữa $-\infty$ với $-\infty$. (Cách tiếp cận từ dưới lên gặp $-\infty$ ở khắp mọi nơi trong các giai đoạn cuối của quá trình sắp xếp, nhưng cách tiếp cận từ trên xuống có thể ngừng sửa đổi cây trong mỗi giai đoạn ngay khi một giá trị $-\infty$ vừa được lưu trữ.)

Hình 23 và 24 là các *cây nhị phân hoàn chỉnh* (complete binary trees) với 16 nút lá (xem Mục 2.3.4.5), và rất thuận tiện để biểu diễn những cây như vậy trong các ô nhớ liên tiếp như minh họa ở Hình 25. Lưu ý rằng nút cha của nút số $k$ là nút $\lfloor k/2 \rfloor$, và các nút con của nó là hai nút $2k$ và $2k + 1$. Điều này dẫn đến một ưu điểm khác của cách tiếp cận từ trên xuống, bởi vì việc đi từ trên xuống từ nút $k$ tới các nút $2k$ và $2k + 1$ thường đơn giản hơn đáng kể so với việc đi từ dưới lên từ nút $k$ tới các nút $k \oplus 1$ và $\lfloor k/2 \rfloor$. (Ở đây $k \oplus 1$ ký hiệu cho $k + 1$ hoặc $k - 1$, tùy theo $k$ là chẵn hay lẻ.)

![Hình 25. Cấp phát lưu trữ tuần tự cho một cây nhị phân hoàn chỉnh.](../../assets/vol3/fig_05_25_complete_binary_tree.png)

Các ví dụ của chúng ta về sắp xếp chọn bằng cây cho đến nay ít nhiều đều giả sử rằng $N$ là một lũy thừa của 2; nhưng thực tế ta có thể làm việc với $N$ tùy ý, bởi vì cây nhị phân hoàn chỉnh với $N$ nút lá có thể dễ dàng được xây dựng cho bất kỳ $N$ nào.

Bây giờ chúng ta đi đến câu hỏi then chốt: Liệu ta có thể thực hiện phương pháp từ trên xuống mà hoàn toàn không sử dụng $-\infty$ hay không? Chẳng phải sẽ rất tuyệt vời nếu toàn bộ thông tin quan trọng của Hình 24 đều nằm gọn trong các vị trí từ 1 đến 16 của cây nhị phân hoàn chỉnh, mà không có những “lỗ hổng” vô dụng chứa $-\infty$ đó sao? Suy ngẫm một chút cho thấy ta hoàn toàn có thể đạt được mục tiêu này, không những loại bỏ được $-\infty$ mà còn tránh được nhu cầu về một vùng xuất phụ trợ. Hướng suy nghĩ này dẫn chúng ta tới một thuật toán sắp xếp quan trọng đã được người khám phá ra nó là J. W. J. Williams đặt tên là “heapsort” (sắp xếp vun đống) [*CACM* **7** (1964), 347–348].

**Sắp xếp vun đống (Heapsort).** Ta nói rằng một tệp gồm các khóa $K_1, K_2, \ldots, K_N$ là một *đống* (heap) nếu
$$K_{\lfloor j/2 \rfloor} \ge K_j \qquad \text{với } 1 \le \lfloor j/2 \rfloor < j \le N. \tag{3}$$

<!-- [Vol. 3 | Book Page 145 | PDF Page 156] -->

Như vậy, $K_1 \ge K_2$, $K_1 \ge K_3$, $K_2 \ge K_4$, v.v.; đây chính xác là điều kiện thỏa mãn trong Hình 24, và nói riêng nó hàm ý rằng khóa lớn nhất xuất hiện “trên đỉnh đống”,
$$K_1 = \max(K_1, K_2, \ldots, K_N). \tag{4}$$
Nếu bằng cách nào đó ta có thể biến đổi một tệp đầu vào tùy ý thành một đống, ta có thể sắp xếp các phần tử bằng cách sử dụng thủ tục chọn từ trên xuống như đã mô tả ở trên.

Một cách tiếp cận hiệu quả để tạo đống đã được đề xuất bởi R. W. Floyd [*CACM* **7** (1964), 701]. Giả sử rằng ta đã sắp xếp được tệp sao cho
$$K_{\lfloor j/2 \rfloor} \ge K_j \qquad \text{với } l < \lfloor j/2 \rfloor < j \le N, \tag{5}$$
trong đó $l$ là một số nào đó $\ge 1$. (Trong tệp ban đầu, điều kiện này hiển nhiên đúng một cách tầm thường với $l = \lfloor N/2 \rfloor$, vì không có chỉ số dưới $j$ nào thỏa mãn điều kiện $\lfloor N/2 \rfloor < \lfloor j/2 \rfloor < j \le N$.) Không khó để thấy cách biến đổi tệp sao cho các bất đẳng thức trong (5) được mở rộng sang trường hợp $l = \lfloor j/2 \rfloor$, bằng cách làm việc hoàn toàn bên trong cây con có gốc là nút $l$. Sau đó ta có thể giảm $l$ đi $1$, cho đến khi điều kiện (3) cuối cùng đạt được. Những ý tưởng này của Williams và Floyd dẫn đến thuật toán thanh lịch sau đây, rất đáng để nghiên cứu kỹ lưỡng:

**Thuật toán H** (*Sắp xếp vun đống — Heapsort*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ có thứ tự $K_1 \le \cdots \le K_N$. Đầu tiên ta sắp xếp lại tệp sao cho nó tạo thành một đống, sau đó ta lặp đi lặp lại việc lấy phần tử ở đỉnh đống ra và chuyển nó về đúng vị trí cuối cùng của nó. Giả sử rằng $N \ge 2$.

- **H1.** [Khởi tạo.] Đặt $l \leftarrow \lfloor N/2 \rfloor + 1$, $r \leftarrow N$.
- **H2.** [Giảm $l$ hoặc $r$.] Nếu $l > 1$, đặt $l \leftarrow l - 1$, $R \leftarrow R_l$, $K \leftarrow K_l$. (Nếu $l > 1$, ta đang trong quá trình biến đổi tệp đầu vào thành một đống; mặt khác nếu $l = 1$, các khóa $K_1 K_2 \ldots K_r$ hiện đang tạo thành một đống.) Ngược lại, đặt $R \leftarrow R_r$, $K \leftarrow K_r$, $R_r \leftarrow R_1$, và $r \leftarrow r - 1$; nếu việc này làm cho $r = 1$, đặt $R_1 \leftarrow R$ và kết thúc thuật toán.
- **H3.** [Chuẩn bị sàng lên (siftup).] Đặt $j \leftarrow l$. (Tại thời điểm này ta có
$$K_{\lfloor k/2 \rfloor} \ge K_k \qquad \text{với } l < \lfloor k/2 \rfloor < k \le r; \tag{6}$$
và bản ghi $R_k$ đã nằm ở vị trí cuối cùng của nó với $r < k \le N$. Các bước H3–H8 được gọi là *thuật toán sàng lên* (siftup algorithm); tác dụng của chúng tương đương với việc đặt $R_l \leftarrow R$ rồi sắp xếp lại $R_l, \ldots, R_r$ sao cho điều kiện (6) cũng đúng với $l = \lfloor k/2 \rfloor$.)
- **H4.** [Tiến xuống dưới.] Đặt $i \leftarrow j$ và $j \leftarrow 2j$. (Trong các bước tiếp theo ta có $i = \lfloor j/2 \rfloor$.) Nếu $j < r$, đi thẳng tới bước H5; nếu $j = r$, chuyển tới bước H6; và nếu $j > r$, chuyển tới H8.
- **H5.** [Tìm nút con lớn hơn.] Nếu $K_j < K_{j+1}$, thì đặt $j \leftarrow j + 1$.
- **H6.** [Lớn hơn $K$?] Nếu $K \ge K_j$, thì chuyển tới bước H8.
- **H7.** [Đưa nó lên.] Đặt $R_i \leftarrow R_j$, và quay lại bước H4.
- **H8.** [Lưu $R$.] Đặt $R_i \leftarrow R$. (Bước này kết thúc thuật toán sàng lên được khởi đầu ở bước H3.) Quay lại bước H2. $\blacksquare$

<!-- [Vol. 3 | Book Page 146 | PDF Page 157] -->

![Hình 26. Sắp xếp vun đống (Heapsort); đường chấm chấm bao quanh thuật toán sàng lên (siftup).](../../assets/vol3/fig_05_26_heapsort_flowchart.png)

Heapsort đôi khi được mô tả như là thuật toán $\not\!\lozenge$, do sự chuyển động của $l$ và $r$. Tam giác phía trên biểu diễn pha tạo đống, khi $r = N$ và $l$ giảm xuống $1$; còn tam giác phía dưới biểu diễn pha chọn, khi $l = 1$ và $r$ giảm xuống $1$. Bảng 2 minh họa quá trình sắp xếp vun đống trên mười sáu số ví dụ của chúng ta. (Mỗi dòng trong bảng đó hiển thị trạng thái vào lúc bắt đầu bước H2, và các dấu ngoặc vuông chỉ vị trí của $l$ và $r$.)

**Chương trình H** (*Sắp xếp vun đống — Heapsort*). Các bản ghi tại các ô nhớ từ `INPUT+1` đến `INPUT+N` được sắp xếp bằng Thuật toán H, với cách gán thanh ghi như sau: $\text{rI1} \equiv l - 1$, $\text{rI2} \equiv r - 1$, $\text{rI3} \equiv i$, $\text{rI4} \equiv j$, $\text{rI5} \equiv r - j$, $\text{rA} \equiv K \equiv R$, $\text{rX} \equiv R_j$.

```mixal
01 START ENT1 N/2        1          H1. Khởi tạo. l <- floor(N/2) + 1.
02       ENT2 N-1        1          r <- N.
03 1H    DEC1 1          floor(N/2) l <- l - 1.
04       LDA  INPUT+1,1  floor(N/2) R <- R_l, K <- K_l.
05 3H    ENT4 1,1        P          H3. Chuẩn bị sàng lên. j <- l.
06       ENT5 0,2        P
07       DEC5 0,1        P          rI5 <- r - j.
08       JMP  4F         P          Tới H4.
09 5H    LDX  INPUT,4    B + A - D  H5. Tìm nút con lớn hơn.
10       CMPX INPUT+1,4  B + A - D
11       JGE  6F         B + A - D  Nhảy nếu K_j >= K_{j+1}.
12       INC4 1          C          Ngược lại đặt j <- j + 1.
13       DEC5 1          C
14 9H    LDX  INPUT,4    C + D      rX <- R_j.
15 6H    CMPA INPUT,4    B + A      H6. Lớn hơn K?
16       JGE  8F         B + A      Tới H8 nếu K >= K_j.
17 7H    STX  INPUT,3    B          H7. Đưa nó lên. R_i <- R_j.
18 4H    ENT3 0,4        B + P      H4. Tiến xuống dưới. i <- j.
19       DEC5 0,4        B + P      rI5 <- rI5 - j.
20       INC4 0,4        B + P      j <- j + j.
```

<!-- [Vol. 3 | Book Page 147 | PDF Page 158] -->

**Bảng 2**
VÍ DỤ VỀ SẮP XẾP VUN ĐỐNG (HEAPSORT)

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
K_1 & K_2 & K_3 & K_4 & K_5 & K_6 & K_7 & K_8 & K_9 & K_{10} & K_{11} & K_{12} & K_{13} & K_{14} & K_{15} & K_{16} & l & r \\
\hline
503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & [653 & 426 & 154 & 509 & 612 & 677 & 765 & 703] & 9 & 16 \\
503 & 087 & 512 & 061 & 908 & 170 & 897 & [703 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 275] & 8 & 16 \\
503 & 087 & 512 & 061 & 908 & 170 & [897 & 703 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 275] & 7 & 16 \\
503 & 087 & 512 & 061 & 908 & [612 & 897 & 703 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 275] & 6 & 16 \\
503 & 087 & 512 & 061 & [908 & 612 & 897 & 703 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 275] & 5 & 16 \\
503 & 087 & 512 & [703 & 908 & 612 & 897 & 275 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 061] & 4 & 16 \\
503 & 087 & [897 & 703 & 908 & 612 & 765 & 275 & 653 & 426 & 154 & 509 & 170 & 677 & 512 & 061] & 3 & 16 \\
503 & [908 & 897 & 703 & 426 & 612 & 765 & 275 & 653 & 087 & 154 & 509 & 170 & 677 & 512 & 061] & 2 & 16 \\
[908 & 703 & 897 & 653 & 426 & 612 & 765 & 275 & 503 & 087 & 154 & 509 & 170 & 677 & 512 & 061] & 1 & 16 \\
[897 & 703 & 765 & 653 & 426 & 612 & 677 & 275 & 503 & 087 & 154 & 509 & 170 & 061 & 512] & 908 & 1 & 15 \\
[765 & 703 & 677 & 653 & 426 & 612 & 512 & 275 & 503 & 087 & 154 & 509 & 170 & 061] & 897 & 908 & 1 & 14 \\
[703 & 653 & 677 & 503 & 426 & 612 & 512 & 275 & 061 & 087 & 154 & 509 & 170] & 765 & 897 & 908 & 1 & 13 \\
[677 & 653 & 612 & 503 & 426 & 509 & 512 & 275 & 061 & 087 & 154 & 170] & 703 & 765 & 897 & 908 & 1 & 12 \\
[653 & 503 & 612 & 275 & 426 & 509 & 512 & 170 & 061 & 087 & 154] & 677 & 703 & 765 & 897 & 908 & 1 & 11 \\
[612 & 503 & 512 & 275 & 426 & 509 & 154 & 170 & 061 & 087] & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 10 \\
[512 & 503 & 509 & 275 & 426 & 087 & 154 & 170 & 061] & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 9 \\
[509 & 503 & 154 & 275 & 426 & 087 & 061 & 170] & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 8 \\
[503 & 426 & 154 & 275 & 170 & 087 & 061] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 7 \\
[426 & 275 & 154 & 061 & 170 & 087] & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 6 \\
[275 & 170 & 154 & 061 & 087] & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 5 \\
[170 & 087 & 154 & 061] & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 4 \\
[154 & 087 & 061] & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 3 \\
[087 & 061] & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 2 \\
\hline
\end{array}$$

```mixal
21       J5P  5B         B + P      Tới H5 nếu j < r.
22       J5Z  9B         P - A + D  Tới H6 nếu j = r.
23 8H    STA  INPUT,3    P          H8. Lưu R. R_i <- R.
24 2H    J1P  1B         P          H2. Giảm l hoặc r.
25       LDA  INPUT+1,2  N - 1      Nếu l = 1, đặt R <- R_r, K <- K_r.
26       LDX  INPUT+1    N - 1
27       STX  INPUT+1,2  N - 1      R_r <- R_1.
28       DEC2 1          N - 1      r <- r - 1.
29       J2P  3B         N - 1      Tới H3 nếu r > 1.
30       STA  INPUT+1    1          R_1 <- R.  ◼
```

Mặc dù chương trình này chỉ dài khoảng gấp đôi Chương trình S, nhưng nó hiệu quả hơn rất nhiều khi $N$ lớn. Thời gian chạy của nó phụ thuộc vào
$$\begin{aligned}
P &= N + \lfloor N/2 \rfloor - 2, \text{ số lượt sàng lên (siftup passes);} \\
A&, \text{ số lượt sàng lên mà trong đó khóa } K \text{ cuối cùng dừng lại} \\
&\quad \text{ở một nút trong (interior node) của đống;} \\
B&, \text{ tổng số khóa được thăng cấp (promoted) trong các lượt sàng lên;} \\
C&, \text{ số lần } j \leftarrow j + 1 \text{ ở bước H5; và} \\
D&, \text{ số lần } j = r \text{ ở bước H4.}
\end{aligned}$$


<!-- [Vol. 3 | Book Page 148 | PDF Page 159] -->

Các đại lượng này được phân tích dưới đây; trong thực tế chúng ít biến động quanh các giá trị trung bình của mình,
$$\begin{aligned}
A &\approx 0.349N, & \qquad B &\approx N \lg N - 1.87N, \\
C &\approx \tfrac{1}{2}N \lg N - 0.94N, & D &\approx \ln N.
\end{aligned} \tag{7}$$
Ví dụ, khi $N = 1000$, bốn thử nghiệm trên dữ liệu đầu vào ngẫu nhiên đã cho kết quả lần lượt là $A = 371, 351, 341, 340$; $B = 8055, 8072, 8094, 8108$; $C = 4056, 4087, 4017, 4083$; và $D = 12, 14, 8, 13$. Do đó tổng thời gian chạy,
$$7A + 14B + 4C + 20N - 2D + 15\lfloor N/2 \rfloor - 28,$$
xấp xỉ bằng $16N \lg N + 0.01N$ đơn vị tính trung bình.

Thoạt nhìn vào Bảng 2, thật khó mà tin được rằng heapsort lại rất hiệu quả; các khóa lớn di cư sang bên trái trước khi ta cất chúng vào bên phải! Đây quả thực là một cách sắp xếp kỳ lạ khi $N$ nhỏ; thời gian sắp xếp cho 16 khóa trong Bảng 2 là $1068u$, trong khi phương pháp chèn trực tiếp đơn giản (Chương trình 5.2.1S) chỉ mất $514u$. Chọn trực tiếp (Chương trình S) mất $853u$.

Đối với $N$ lớn hơn, Chương trình H hiệu quả hơn. Nó gợi lên sự so sánh với shellsort (Chương trình 5.2.1D) và quicksort (Chương trình 5.2.2Q), vì cả ba chương trình đều sắp xếp bằng cách so sánh các khóa và sử dụng rất ít hoặc không sử dụng bộ nhớ phụ. Khi $N = 1000$, thời gian chạy trung bình xấp xỉ trên máy MIX là
$$\begin{aligned}
160000u &\text{ đối với heapsort,} \\
130000u &\text{ đối với shellsort,} \\
80000u &\text{ đối với quicksort.}
\end{aligned}$$
(MIX là một máy tính điển hình, nhưng các máy cụ thể tất nhiên sẽ cho các giá trị tương đối hơi khác một chút.) Khi $N$ trở nên lớn hơn, heapsort sẽ vượt trội hơn shellsort, nhưng thời gian chạy tiệm cận của nó là $16N \lg N \approx 23.08N \ln N$ sẽ không bao giờ đánh bại được mức $11.67N \ln N$ của quicksort. Một cải biên của heapsort được thảo luận trong bài tập 18 sẽ tăng tốc quá trình bằng cách giảm đáng kể số phép so sánh, nhưng ngay cả cải tiến này vẫn kém hơn quicksort.

Mặt khác, quicksort chỉ hiệu quả xét về mặt trung bình, còn trường hợp xấu nhất của nó có bậc $N^2$. Heapsort có tính chất thú vị là trường hợp xấu nhất của nó không tệ hơn nhiều so với mức trung bình: Ta luôn có
$$A \le 1.5N, \qquad B \le N\lfloor \lg N \rfloor, \qquad C \le N\lfloor \lg N \rfloor, \tag{8}$$
vì vậy Chương trình H sẽ tốn không quá $18N\lfloor \lg N \rfloor + 38N$ đơn vị thời gian, bất kể phân phối của dữ liệu đầu vào. Heapsort là phương pháp sắp xếp đầu tiên ta gặp mà *được đảm bảo* có bậc $N \log N$. Sắp xếp trộn (merge sorting), được thảo luận trong Mục 5.2.4 dưới đây, cũng có tính chất này, nhưng nó đòi hỏi nhiều không gian bộ nhớ hơn.

**Vào lớn nhất, ra trước nhất (Largest in, first out).** Ta đã thấy trong Chương 2 rằng các danh sách tuyến tính thường có thể được phân loại một cách có ý nghĩa theo bản chất của các phép toán chèn và xóa làm cho chúng co giãn. Một *ngăn xếp* (stack) có hành vi vào-sau-ra-trước (last-in-first-out), theo nghĩa là mỗi phép xóa sẽ loại bỏ phần tử trẻ nhất trong danh sách — phần tử được chèn vào gần đây nhất trong số tất cả các phần tử hiện có mặt. Một *hàng đợi* (queue) đơn giản

<!-- [Vol. 3 | Book Page 149 | PDF Page 160] -->

có hành vi vào-trước-ra-trước (first-in-first-out), theo nghĩa là mỗi phép xóa sẽ loại bỏ phần tử cũ nhất còn lại. Trong các tình huống phức tạp hơn, chẳng hạn như bài toán mô phỏng thang máy ở Mục 2.2.5, ta muốn một danh sách vào-nhỏ-nhất-ra-trước-nhất (smallest-in-first-out), nơi mỗi phép xóa sẽ loại bỏ phần tử có khóa nhỏ nhất. Một danh sách như vậy có thể được gọi là một *hàng đợi ưu tiên* (priority queue), vì khóa của mỗi phần tử phản ánh khả năng tương đối của nó để thoát ra khỏi danh sách một cách nhanh chóng. Sắp xếp chọn là một trường hợp đặc biệt của hàng đợi ưu tiên, trong đó ta thực hiện $N$ phép chèn theo sau bởi $N$ phép xóa.

Hàng đợi ưu tiên nảy sinh trong rất nhiều ứng dụng đa dạng. Ví dụ, một số lược đồ lặp số học dựa trên việc chọn lặp đi lặp lại một phần tử có giá trị lớn nhất (hoặc nhỏ nhất) theo một tiêu chuẩn kiểm tra nào đó; các tham số của phần tử được chọn sẽ được thay đổi, và nó được chèn lại vào danh sách với một giá trị kiểm tra mới, dựa trên các giá trị mới của các tham số của nó. Các hệ điều hành thường sử dụng hàng đợi ưu tiên để lập lịch cho các công việc (jobs). Các bài tập 15, 29 và 36 đề cập đến các ứng dụng điển hình khác của hàng đợi ưu tiên, và nhiều ví dụ khác nữa sẽ xuất hiện trong các chương sau.

Ta sẽ cài đặt hàng đợi ưu tiên như thế nào? Một trong những phương pháp hiển nhiên là duy trì một danh sách đã sắp xếp, chứa các phần tử theo thứ tự khóa của chúng. Khi đó việc chèn một phần tử mới về bản chất là cùng một bài toán mà ta đã giải quyết trong nghiên cứu về sắp xếp chèn ở Mục 5.2.1. Một cách thậm chí còn hiển nhiên hơn để xử lý hàng đợi ưu tiên là giữ danh sách các phần tử theo thứ tự tùy ý, và chọn ra phần tử thích hợp mỗi khi cần xóa bằng cách tìm khóa lớn nhất (hoặc nhỏ nhất). Rắc rối với cả hai cách tiếp cận hiển nhiên này là chúng đòi hỏi $\Omega(N)$ bước cho việc chèn hoặc việc xóa khi có $N$ mục trong danh sách, nên chúng rất tốn thời gian khi $N$ lớn.

Trong bài báo gốc của mình về sắp xếp vun đống, Williams đã chỉ ra rằng cấu trúc đống (heap) cực kỳ thích hợp cho các ứng dụng hàng đợi ưu tiên cỡ lớn, vì ta có thể chèn hoặc xóa các phần tử khỏi một đống trong $O(\log N)$ bước; hơn nữa, tất cả các phần tử của đống đều nằm gọn gàng trong các ô nhớ liên tiếp. Pha chọn của Thuật toán H là một dãy các bước xóa của quá trình *vào-lớn-nhất-ra-trước-nhất*: Để xóa phần tử lớn nhất $K_1$, ta lấy nó ra và sàng $K_N$ lên để tạo thành một đống mới gồm $N - 1$ phần tử. (Nếu ta muốn một thuật toán vào-nhỏ-nhất-ra-trước-nhất, như trong mô phỏng thang máy, rõ ràng ta có thể đổi định nghĩa của đống sao cho “$\ge$” trở thành “$\le$” trong (3); để thuận tiện, ở đây ta sẽ chỉ xét trường hợp vào-lớn-nhất-ra-trước-nhất.) Tổng quát, nếu ta muốn xóa phần tử lớn nhất rồi chèn một phần tử mới $x$, ta có thể thực hiện thủ tục sàng lên với
$$l = 1, \qquad r = N, \qquad \text{và} \qquad K = x.$$
Nếu ta muốn chèn một phần tử $x$ mà không có phép xóa nào trước đó, ta có thể sử dụng thủ tục từ dưới lên của bài tập 16.

**Biểu diễn liên kết cho hàng đợi ưu tiên.** Một cách hiệu quả để biểu diễn hàng đợi ưu tiên dưới dạng cây nhị phân liên kết đã được tìm ra vào năm 1971 bởi Clark A. Crane [Technical Report STAN-CS-72-259 (Computer Science Department, Stanford University, 1972)]. Phương pháp của ông đòi hỏi hai trường liên kết và một biến đếm nhỏ trong mỗi bản ghi, nhưng nó có những ưu điểm sau đây so với đống (heap):

<!-- [Vol. 3 | Book Page 150 | PDF Page 161] -->

- i) Khi hàng đợi ưu tiên được xử lý như một ngăn xếp, các phép toán chèn và xóa tốn một khoảng thời gian cố định không phụ thuộc vào kích thước hàng đợi.
- ii) Các bản ghi không bao giờ di chuyển, chỉ có các con trỏ thay đổi.
- iii) Hai hàng đợi ưu tiên rời nhau, có tổng cộng $N$ phần tử, có thể dễ dàng được trộn thành một hàng đợi ưu tiên duy nhất chỉ trong $O(\log N)$ bước.

Phương pháp ban đầu của Crane, được sửa đổi đôi chút, được minh họa trong Hình 27, thể hiện một kiểu cấu trúc cây nhị phân đặc biệt. Mỗi nút chứa một trường `KEY`, một trường `DIST`, và hai trường liên kết `LEFT` và `RIGHT`. Trường `DIST` luôn được đặt bằng độ dài của đường đi ngắn nhất từ nút đó tới liên kết rỗng $\Lambda$; nói cách khác, đó là khoảng cách từ nút đó tới cây con rỗng gần nhất. Nếu ta định nghĩa $\text{DIST}(\Lambda) = 0$ và $\text{KEY}(\Lambda) = -\infty$, thì các trường `KEY` và `DIST` trong cây thỏa mãn các tính chất sau:
$$\begin{gather}
\text{KEY(P)} \ge \text{KEY(LEFT(P))}, \qquad \text{KEY(P)} \ge \text{KEY(RIGHT(P))}; \tag{9} \\
\text{DIST(P)} = 1 + \min\bigl(\text{DIST(LEFT(P))}, \text{DIST(RIGHT(P))}\bigr); \tag{10} \\
\text{DIST(LEFT(P))} \ge \text{DIST(RIGHT(P))}. \tag{11}
\end{gather}$$
Hệ thức (9) tương tự như điều kiện đống (3); nó đảm bảo rằng gốc của cây có khóa lớn nhất. Hệ thức (10) chỉ là định nghĩa của các trường `DIST` như đã phát biểu ở trên. Hệ thức (11) mới là điểm cải tiến thú vị: Nó hàm ý rằng đường đi ngắn nhất tới $\Lambda$ luôn có thể thu được bằng cách đi sang bên phải. Ta sẽ nói rằng một cây nhị phân có tính chất này là một *cây lệch trái* (leftist tree), bởi vì nó có xu hướng nghiêng mạnh về bên trái.

Từ các định nghĩa này, rõ ràng $\text{DIST(P)} = n$ hàm ý sự tồn tại của ít nhất $2^n$ cây con rỗng bên dưới `P`; nếu không thì sẽ có một đường đi ngắn hơn từ `P` tới $\Lambda$. Do đó, nếu có $N$ nút trong một cây lệch trái, đường đi hướng xuống dưới từ gốc về phía bên phải chứa nhiều nhất $\lfloor \lg(N + 1) \rfloor$ nút. Ta có thể chèn một nút mới vào hàng đợi ưu tiên bằng cách duyệt theo đường đi này (xem bài tập 33); vì thế chỉ cần $O(\log N)$ bước trong trường hợp xấu nhất. Trường hợp tốt nhất xảy ra khi cây là tuyến tính (tất cả các liên kết `RIGHT` đều là $\Lambda$), và trường hợp xấu nhất xảy ra khi cây cân bằng hoàn hảo.

Để loại bỏ nút ở gốc, ta chỉ đơn giản cần trộn hai cây con của nó. Phép toán trộn hai cây lệch trái rời nhau, được trỏ tới tương ứng bởi `P` và `Q`, rất đơn giản về mặt ý niệm: Nếu $\text{KEY(P)} \ge \text{KEY(Q)}$, ta lấy `P` làm gốc và trộn `Q` với cây con phải của `P`; sau đó $\text{DIST(P)}$ được cập nhật, và $\text{LEFT(P)}$ được hoán đổi với $\text{RIGHT(P)}$ nếu cần thiết. Không khó để xây dựng một mô tả chi tiết cho quá trình này (xem bài tập 33).

**So sánh các kỹ thuật hàng đợi ưu tiên.** Khi số lượng nút $N$ nhỏ, tốt nhất là sử dụng một trong các phương pháp danh sách tuyến tính trực tiếp để duy trì hàng đợi ưu tiên; nhưng khi $N$ lớn, một phương pháp $\log N$ sử dụng đống (heap) hoặc cây lệch trái rõ ràng nhanh hơn rất nhiều. Trong Mục 6.2.3 chúng ta sẽ thảo luận việc biểu diễn các danh sách tuyến tính dưới dạng *cây cân bằng* (balanced trees), và điều này dẫn đến một phương pháp $\log N$ thứ ba thích hợp cho việc cài đặt hàng đợi ưu tiên. Do đó, việc so sánh ba kỹ thuật này là rất xác đáng.

<!-- [Vol. 3 | Book Page 151 | PDF Page 162] -->

![Hình 27. Một hàng đợi ưu tiên được biểu diễn dưới dạng cây lệch trái.](../../assets/vol3/fig_05_27_leftist_tree.png)

Ta đã thấy rằng các phép toán trên cây lệch trái có xu hướng nhanh hơn một chút so với các phép toán trên đống, mặc dù đống tiêu thụ ít không gian bộ nhớ hơn vì chúng không có các trường liên kết. Cây cân bằng tốn khoảng không gian tương đương với cây lệch trái, có lẽ ít hơn một chút; các phép toán chậm hơn so với đống, và việc lập trình phức tạp hơn, nhưng cấu trúc cây cân bằng lại linh hoạt hơn đáng kể theo nhiều khía cạnh. Khi sử dụng đống hoặc cây lệch trái, ta không thể dự đoán dễ dàng điều gì sẽ xảy ra với hai phần tử có khóa bằng nhau; không thể đảm bảo rằng các phần tử có khóa bằng nhau sẽ được xử lý theo kiểu vào-sau-ra-trước hay vào-trước-ra-trước, trừ khi khóa được mở rộng để bao gồm thêm một trường “số thứ tự chèn” sao cho không thực sự có các khóa nào bằng nhau. Mặt khác, với cây cân bằng, ta có thể dễ dàng quy định các quy ước nhất quán về các khóa bằng nhau, và ta cũng có thể làm những việc như “chèn $x$ ngay trước (hoặc sau) $y$”. Cây cân bằng có tính đối xứng, nhờ đó ta có thể xóa phần tử lớn nhất hoặc nhỏ nhất bất kỳ lúc nào, trong khi đống và cây lệch trái phải được định hướng theo chiều này hoặc chiều kia. (Tuy nhiên, xem bài tập 31, chỉ ra cách xây dựng các đống *đối xứng*). Cây cân bằng có thể được dùng cho cả việc tìm kiếm lẫn sắp xếp; và ta có thể loại bỏ khá nhanh các khối phần tử liên tiếp khỏi một cây cân bằng. Nhưng nhìn chung cần tới $\Omega(N)$ bước để trộn hai cây cân bằng, trong khi các cây lệch trái có thể được trộn chỉ trong $O(\log N)$ bước.

Tóm lại, đống (heap) sử dụng bộ nhớ tối thiểu; cây lệch trái rất tuyệt vời để trộn các hàng đợi ưu tiên rời nhau; và sự linh hoạt của cây cân bằng luôn sẵn có, nếu cần thiết, với chi phí hợp lý.

<!-- [Vol. 3 | Book Page 152 | PDF Page 163] -->

*Nhiều cách mới để biểu diễn hàng đợi ưu tiên đã được khám phá kể từ công trình tiên phong của Williams và Crane được thảo luận ở trên. Các lập trình viên giờ đây có một thực đơn phong phú các lựa chọn để cân nhắc, bên cạnh danh sách đơn giản, đống, cây lệch trái hay cây cân bằng:*

- cây phân tầng (stratified trees), cung cấp các phép toán hàng đợi ưu tiên đối xứng chỉ trong $O(\log\log M)$ bước khi tất cả các khóa nằm trong một phạm vi cho trước $0 \le K < M$ [P. van Emde Boas, R. Kaas, và E. Zijlstra, *Math. Systems Theory* **10** (1977), 99–127];
- hàng đợi nhị thức (binomial queues) [J. Vuillemin, *CACM* **12** (1978), 309–315; M. R. Brown, *SICOMP* **7** (1978), 298–319];
- tháp chùa (pagodas) [J. Françon, G. Viennot, và J. Vuillemin, *FOCS* **19** (1978), 1–7];
- đống ghép cặp (pairing heaps) [M. L. Fredman, R. Sedgewick, D. D. Sleator, và R. E. Tarjan, *Algorithmica* **1** (1986), 111–129; J. T. Stasko và J. S. Vitter, *CACM* **30** (1987), 234–249];
- đống xiên (skew heaps) [D. D. Sleator và R. E. Tarjan, *SICOMP* **15** (1986), 52–59];
- đống Fibonacci (Fibonacci heaps) [M. L. Fredman và R. E. Tarjan, *JACM* **34** (1987), 596–615] và đống AF (AF-heaps) tổng quát hơn [M. L. Fredman và D. E. Willard, *J. Computer and System Sci.* **48** (1994), 533–551];
- hàng đợi lịch (calendar queues) [R. Brown, *CACM* **31** (1988), 1220–1227; G. A. Davison, *CACM* **32** (1989), 1241–1243];
- đống nới lỏng (relaxed heaps) [J. R. Driscoll, H. N. Gabow, R. Shrairman, và R. E. Tarjan, *CACM* **31** (1988), 1343–1354];
- đinh ba đâm cá (fishspear) [M. J. Fischer và M. S. Paterson, *JACM* **41** (1994), 3–30];
- hàng đợi nóng (hot queues) [B. V. Cherkassky, A. V. Goldberg, và C. Silverstein, *SODA* **8** (1997), 83–92];

*v.v. Không phải tất cả các phương pháp này đều sẽ vượt qua được thử thách của thời gian; trên thực tế cây lệch trái đã trở nên lỗi thời, ngoại trừ các ứng dụng có xu hướng mạnh thiên về hành vi vào-sau-ra-trước. Các bản cài đặt chi tiết và phần trình bày về hàng đợi nhị thức cùng đống Fibonacci có thể được tìm thấy trong sách của D. E. Knuth, The Stanford GraphBase (New York: ACM Press, 1994), 475–489.*

**\*Phân tích thuật toán sắp xếp vun đống (Analysis of heapsort).** Thuật toán H khá phức tạp, nên có lẽ nó sẽ không bao giờ khuất phục trước một sự phân tích toán học hoàn chỉnh; nhưng một số tính chất của nó có thể được suy ra mà không mấy khó khăn. Do đó chúng ta sẽ kết thúc mục này bằng cách nghiên cứu cấu trúc giải phẫu của một đống (heap) một cách khá chi tiết.

Hình 28 hiển thị hình dạng của một đống có 26 phần tử; mỗi nút đã được gán nhãn theo ký hiệu nhị phân tương ứng với chỉ số dưới của nó trong đống. Các dấu hoa thị trong sơ đồ này biểu thị các *nút đặc biệt* (special nodes), tức là những nút nằm trên đường đi từ $1$ tới $N$.

Một trong những thuộc tính quan trọng nhất của một đống là tập hợp các kích thước cây con của nó. Chẳng hạn, trong Hình 28, kích thước của các cây con có gốc tại $1, 2, \ldots, 26$ lần lượt là
$$26^*, 15, 10^*, 7, 7, 6^*, 3, 3, 3, 3, 3, 2^*, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1^*. \tag{12}$$
Các dấu hoa thị biểu thị các *cây con đặc biệt*, có gốc tại các nút đặc biệt; bài tập 20 chỉ ra rằng nếu biểu diễn nhị phân của $N$ là
$$N = (b_n b_{n-1} \ldots b_1 b_0)_2, \qquad n = \lfloor \lg N \rfloor, \tag{13}$$


<!-- [Vol. 3 | Book Page 153 | PDF Page 164] -->

![Hình 28. Một đống gồm $26 = (11010)_2$ phần tử trông như thế này.](../../assets/vol3/fig_05_28_heap_26_elements.png)

thì kích thước của các cây con đặc biệt luôn là
$$(1 b_{n-1} \ldots b_1 b_0)_2, \, (1 b_{n-2} \ldots b_1 b_0)_2, \, \ldots, \, (1 b_1 b_0)_2, \, (1 b_0)_2, \, (1)_2. \tag{14}$$
Các cây con không đặc biệt luôn cân bằng hoàn hảo, nên kích thước của chúng luôn có dạng $2^k - 1$. Bài tập 21 chỉ ra rằng các kích thước không đặc biệt bao gồm chính xác
$$\left\lfloor \frac{N - 1}{2} \right\rfloor \text{ số } 1, \;\; \left\lfloor \frac{N - 2}{4} \right\rfloor \text{ số } 3, \;\; \left\lfloor \frac{N - 4}{8} \right\rfloor \text{ số } 7, \;\; \ldots, \;\; \left\lfloor \frac{N - 2^{n-1}}{2^n} \right\rfloor \text{ số } (2^n - 1). \tag{15}$$
Ví dụ, Hình 28 chứa mười hai cây con không đặc biệt kích thước 1, sáu cây con kích thước 3, hai cây con kích thước 7, và một cây con kích thước 15.

Gọi $s_l$ là kích thước của cây con có gốc là $l$, và gọi $M_N$ là đa tập hợp (multiset) $\{s_1, s_2, \ldots, s_N\}$ của tất cả các kích thước này. Ta có thể tính $M_N$ dễ dàng cho bất kỳ $N$ đã cho nào bằng cách sử dụng (14) và (15). Bài tập 5.1.4–20 cho ta biết rằng tổng số cách sắp xếp các số nguyên $\{1, 2, \ldots, N\}$ thành một đống là
$$N! / s_1 s_2 \ldots s_N = N! \Big/ \prod \{s \mid s \in M_N\}. \tag{16}$$
Ví dụ, số cách đặt 26 chữ cái $\{A, B, C, \ldots, Z\}$ vào Hình 28 sao cho các đường thẳng đứng bảo toàn thứ tự bảng chữ cái là
$$26! / (26 \cdot 10 \cdot 6 \cdot 2 \cdot 1 \cdot 1^{12} \cdot 3^6 \cdot 7^2 \cdot 15^1).$$

Bây giờ chúng ta đã ở vị thế có thể phân tích pha tạo đống của Thuật toán H, cụ thể là các tính toán diễn ra trước khi điều kiện $l = 1$ xuất hiện lần đầu tiên ở bước H2. May mắn thay, ta có thể quy việc nghiên cứu quá trình tạo đống về việc nghiên cứu các phép toán sàng lên (siftup) độc lập, nhờ định lý sau đây.

**Định lý H.** *Nếu Thuật toán H được áp dụng cho một hoán vị ngẫu nhiên của $\{1, 2, \ldots, N\}$, thì mỗi đống trong số $N! / \prod \{s \mid s \in M_N\}$ đống khả dĩ đều là một kết quả có cùng khả năng xảy ra của pha tạo đống. Hơn nữa, mỗi phép toán trong số $\lfloor N/2 \rfloor$ phép toán sàng lên được thực hiện trong pha này đều có tính đồng đều (uniform), theo nghĩa là mỗi giá trị trong số $s_l$ giá trị khả dĩ của $i$ đều có khả năng xảy ra như nhau khi đến bước H8.*

<!-- [Vol. 3 | Book Page 154 | PDF Page 165] -->

*Chứng minh.* Ta có thể áp dụng cái mà các nhà giải tích số có thể gọi là “phân tích ngược” (backwards analysis); với một kết quả khả dĩ cho trước $K_1 \ldots K_N$ của phép toán sàng lên có gốc tại $l$, ta thấy rằng có đúng $s_l$ cấu hình trước đó $K'_1 \ldots K'_N$ của tệp sẽ sàng lên thành kết quả đó. Mỗi cấu hình trước đó này có một giá trị $K'_l$ khác nhau; do đó, làm ngược lại, có đúng $s_l s_{l+1} \ldots s_N$ hoán vị đầu vào của $\{1, 2, \ldots, N\}$ sinh ra cấu hình $K_1 \ldots K_N$ sau khi phép sàng lên tại vị trí $l$ hoàn tất.

Trường hợp $l = 1$ là điển hình: Giả sử $K_1 \ldots K_N$ là một đống, và giả sử $K'_1 \ldots K'_N$ là một tệp được biến đổi bởi phép sàng lên thành $K_1 \ldots K_N$ khi $l = 1$, $K = K'_1$. Nếu $K = K_i$, ta phải có $K'_i = K_{\lfloor i/2 \rfloor}$, $K'_{\lfloor i/2 \rfloor} = K_{\lfloor i/4 \rfloor}$, v.v., trong khi $K'_j = K_j$ với mọi $j$ không nằm trên đường đi từ $1$ tới $i$. Ngược lại, với mỗi $i$, cách xây dựng này mang lại một tệp $K'_1 \ldots K'_N$ sao cho (a) phép sàng lên biến đổi $K'_1 \ldots K'_N$ thành $K_1 \ldots K_N$, và (b) $K_{\lfloor j/2 \rfloor} \ge K_j$ với $2 \le \lfloor j/2 \rfloor < j \le N$. Do đó có đúng $N$ tệp $K'_1 \ldots K'_N$ như vậy là khả dĩ, và phép toán sàng lên có tính đồng đều. (Một ví dụ cho chứng minh của định lý này xuất hiện trong bài tập 22.) $\blacksquare$

Tham chiếu tới các đại lượng $A, B, C, D$ trong phần phân tích Chương trình H, ta có thể thấy rằng một phép toán sàng lên đồng đều trên một cây con kích thước $s$ đóng góp $\lfloor s/2 \rfloor / s$ vào giá trị trung bình của $A$; nó đóng góp
$$\frac{1}{s}(0 + 1 + 1 + 2 + \cdots + \lfloor \lg s \rfloor) = \frac{1}{s}\sum_{k=1}^s \lfloor \lg k \rfloor = \frac{1}{s}\bigl((s + 1)\lfloor \lg s \rfloor - 2^{\lfloor \lg s \rfloor + 1} + 2\bigr)$$
vào giá trị trung bình của $B$ (xem bài tập 1.2.4–42); và nó đóng góp $2/s$ hoặc $0$ vào giá trị trung bình của $D$, tùy theo $s$ là chẵn hay lẻ. Phần đóng góp tương ứng vào $C$ hơi khó xác định hơn một chút, nên được để lại cho độc giả (xem bài tập 26). Lấy tổng trên tất cả các lượt sàng lên, ta tìm được giá trị trung bình của $A$ trong quá trình tạo đống là
$$A'_N = \sum\bigl\{\lfloor s/2 \rfloor / s \bigm| s \in M_N\bigr\}, \tag{17}$$
và các công thức tương tự cũng đúng cho $B$, $C$, và $D$. Do đó ta có thể tính chính xác các giá trị trung bình này mà không gặp nhiều khó khăn, và bảng sau đây cho thấy các kết quả điển hình:
$$\begin{array}{r@{\qquad\qquad}r@{\qquad\qquad}r@{\qquad\qquad}r@{\qquad\qquad}r}
N & A'_N & B'_N & C'_N & D'_N \\[2pt]
99 & 19.18 & 68.35 & 42.95 & 0.00 \\
100 & 19.93 & 69.39 & 42.71 & 1.84 \\
999 & 196.16 & 734.66 & 464.53 & 0.00 \\
1000 & 196.94 & 735.80 & 464.16 & 1.92 \\
9999 & 1966.02 & 7428.18 & 4695.54 & 0.00 \\
10000 & 1966.82 & 7429.39 & 4695.06 & 1.97 \\
10001 & 1966.45 & 7430.07 & 4695.84 & 0.00 \\
10002 & 1967.15 & 7430.97 & 4695.95 & 1.73
\end{array}$$
Nói một cách tiệm cận, ta có thể bỏ qua kích thước của các cây con đặc biệt trong $M_N$, và ta tìm thấy chẳng hạn
$$A'_N = \frac{N}{2}\cdot\frac{0}{1} + \frac{N}{4}\cdot\frac{1}{3} + \frac{N}{8}\cdot\frac{3}{7} + \cdots + O(\log N) = (1 - \tfrac{1}{2}\alpha)N + O(\log N), \tag{18}$$

<!-- [Vol. 3 | Book Page 155 | PDF Page 166] -->

trong đó
$$\alpha = \sum_{k \ge 1} \frac{1}{2^k - 1} = 1.60669\,51524\,15291\,76378\,33015\,23190\,92458\,04805-. \tag{19}$$
(Giá trị này lần đầu tiên được tính tới độ chính xác cao bởi J. W. Wrench, Jr., sử dụng phép biến đổi chuỗi của bài tập 27. Paul Erdős đã chứng minh rằng $\alpha$ là số vô tỷ [*J. Indian Math. Soc.* **12** (1948), 63–66], và Peter Borwein đã chứng minh tính vô tỷ của nhiều hằng số tương tự [*Proc. Camb. Phil. Soc.* **112** (1992), 141–146].) Đối với $N$ lớn, ta có thể sử dụng các công thức xấp xỉ
$$\begin{aligned}
A'_N &\approx 0.1967N + (-1)^N 0.3; \\
B'_N &\approx 0.74403N - 1.3\ln N; \\
C'_N &\approx 0.47034N - 0.8\ln N; \\
D'_N &\approx (1.8 \pm 0.2)[N\text{ chẵn}].
\end{aligned} \tag{20}$$
Các giá trị cực tiểu và cực đại cũng dễ dàng được xác định. Chỉ cần $O(N)$ bước để tạo đống (xem bài tập 23).

Lý thuyết này giải thích rất đẹp pha tạo đống của Thuật toán H. Nhưng pha chọn lại là một câu chuyện khác, vẫn còn chờ được viết tiếp! Gọi $A''_N$, $B''_N$, $C''_N$, và $D''_N$ là các giá trị trung bình của $A$, $B$, $C$, và $D$ trong pha chọn khi $N$ phần tử đang được sắp xếp vun đống. Hành vi của Thuật toán H trên dữ liệu đầu vào ngẫu nhiên có độ biến động tương đối nhỏ quanh các giá trị trung bình được xác định bằng thực nghiệm
$$\begin{aligned}
A''_N &\approx 0.152N; \\
B''_N &\approx N\lg N - 2.61N; \\
C''_N &\approx \tfrac{1}{2}N\lg N - 1.41N; \\
D''_N &\approx \lg N \pm 2;
\end{aligned} \tag{21}$$
nhưng vẫn chưa tìm ra lời giải thích lý thuyết thỏa đáng nào cho hành vi của $D''_N$ hoặc cho các hằng số phỏng đoán $0.152$, $2.61$, hay $1.41$. Tuy nhiên, các số hạng bậc cao nhất của $B''_N$ và $C''_N$ đã được thiết lập một cách thanh lịch bởi R. Schaffer và R. Sedgewick; xem bài tập 30. Schaffer cũng đã chứng minh rằng các giá trị cực tiểu và cực đại khả dĩ của $C''_N$ lần lượt tiệm cận với $\frac{1}{4}N\lg N$ và $\frac{3}{4}N\lg N$.

## BÀI TẬP (EXERCISES)

**1.** $[10]$ Sắp xếp chọn trực tiếp (Thuật toán S) có phải là một phương pháp sắp xếp ổn định (stable) không?

**2.** $[15]$ Tại sao việc chọn khóa lớn nhất, rồi đến khóa lớn thứ hai, v.v., trong Thuật toán S lại tỏ ra thuận tiện hơn so với việc tìm khóa nhỏ nhất trước, rồi đến khóa nhỏ thứ hai, v.v.?

**3.** $[M21]$ (a) Chứng minh rằng nếu đầu vào của Thuật toán S là một hoán vị ngẫu nhiên của $\{1, 2, \ldots, N\}$, thì vòng lặp đầu tiên của các bước S2 và S3 mang lại một hoán vị ngẫu nhiên của $\{1, 2, \ldots, N - 1\}$ theo sau bởi $N$. (Nói cách khác, sự hiện diện của mỗi hoán vị của $\{1, 2, \ldots, N - 1\}$ trong $K_1 \ldots K_{N-1}$ là có cùng khả năng xảy ra.) (b) Do đó nếu $B_N$ ký hiệu cho

<!-- [Vol. 3 | Book Page 156 | PDF Page 167] -->

giá trị trung bình của đại lượng $B$ trong Chương trình S, với đầu vào được sắp thứ tự ngẫu nhiên, thì ta có $B_N = H_N - 1 + B_{N-1}$. [*Gợi ý:* Xem Phương trình 1.2.10–(16).]

**4.** ► $[M25]$ Bước S3 của Thuật toán S không làm gì cả khi $i = j$; liệu có phải là một ý tưởng hay nếu kiểm tra xem $i = j$ hay không trước khi thực hiện bước S3? Số lần trung bình mà điều kiện $i = j$ sẽ xảy ra ở bước S3 đối với đầu vào ngẫu nhiên là bao nhiêu?

**5.** $[20]$ Giá trị của đại lượng $B$ trong phân tích Chương trình S là bao nhiêu, khi đầu vào là $N \ldots 3\,2\,1$?

**6.** $[M29]$ (a) Giả sử $a_1 a_2 \ldots a_N$ là một hoán vị của $\{1, 2, \ldots, N\}$ có $C$ chu trình, $I$ nghịch thế, và $B$ lần thay đổi giá trị cực đại từ phải sang trái khi được sắp xếp bởi Chương trình S. Chứng minh rằng $2B \le I + N - C$. [*Gợi ý:* Xem bài tập 5.2.2–1.] (b) Chỉ ra rằng $I + N - C \le \lfloor N^2/2 \rfloor$; do đó $B$ không bao giờ vượt quá $\lfloor N^2/4 \rfloor$.

**7.** $[M41]$ Tìm phương sai của đại lượng $B$ trong Chương trình S, như một hàm theo $N$, giả sử đầu vào ngẫu nhiên.

**8.** ► $[24]$ Chỉ ra rằng nếu việc tìm kiếm $\max(K_1, \ldots, K_j)$ trong bước S2 được thực hiện bằng cách khảo sát các khóa theo thứ tự từ trái sang phải $K_1, K_2, \ldots, K_j$, thay vì đi từ phải sang trái như trong Chương trình S, thì ta thường có thể giảm số phép so sánh cần thiết ở vòng lặp tiếp theo của bước S2. Hãy viết một chương trình MIX dựa trên nhận xét này.

**9.** $[M25]$ Số phép so sánh trung bình được thực hiện bởi thuật toán ở bài tập 8 đối với đầu vào ngẫu nhiên là bao nhiêu?

**10.** $[12]$ Cấu hình của cây trong Hình 23 sẽ như thế nào sau khi 14 trong số 16 phần tử ban đầu đã được xuất ra?

**11.** $[10]$ Cấu hình của cây trong Hình 24 sẽ như thế nào sau khi phần tử $908$ đã được xuất ra?

**12.** $[M20]$ Giá trị $-\infty$ sẽ được so sánh với $-\infty$ bao nhiêu lần khi phương pháp từ dưới lên của Hình 23 được sử dụng để sắp xếp một tệp gồm $2^n$ phần tử theo thứ tự?

**13.** $[20]$ (J. W. J. Williams.) Bước H4 của Thuật toán H phân biệt giữa ba trường hợp $j < r$, $j = r$, và $j > r$. Chỉ ra rằng nếu $K \ge K_{r+1}$ thì ta có thể đơn giản hóa bước H4 sao cho chỉ cần thực hiện rẽ nhánh hai chiều. Làm thế nào để đảm bảo điều kiện $K \ge K_{r+1}$ trong suốt quá trình sắp xếp vun đống, bằng cách sửa đổi bước H2?

**14.** $[10]$ Chỉ ra rằng các hàng đợi đơn giản là những trường hợp đặc biệt của hàng đợi ưu tiên. (Giải thích cách gán khóa cho các phần tử sao cho thủ tục vào-lớn-nhất-ra-trước-nhất tương đương với vào-trước-ra-trước.) Ngăn xếp có phải cũng là một trường hợp đặc biệt của hàng đợi ưu tiên không?

**15.** ► $[M22]$ (B. A. Chartres.) Thiết kế một thuật toán tốc độ cao để xây dựng bảng các số nguyên tố $\le N$, sử dụng một hàng đợi ưu tiên nhằm tránh các phép toán chia. [*Gợi ý:* Đặt khóa nhỏ nhất trong hàng đợi ưu tiên là hợp số lẻ nhỏ nhất lớn hơn số lẻ cuối cùng vừa được xét làm ứng cử viên số nguyên tố. Hãy cố gắng tối thiểu hóa số phần tử trong hàng đợi.]

**16.** $[20]$ Thiết kế một thuật toán hiệu quả để chèn một khóa mới vào một đống cho trước gồm $n$ phần tử, tạo ra một đống gồm $n + 1$ phần tử.

**17.** $[20]$ Thuật toán của bài tập 16 có thể được sử dụng để tạo đống, thay cho phương pháp “giảm $l$ xuống $1$” được dùng trong Thuật toán H. Liệu cả hai phương pháp có tạo ra cùng một đống khi chúng bắt đầu với cùng một tệp đầu vào hay không?

**18.** ► $[21]$ (R. W. Floyd.) Trong pha chọn của heapsort, khóa $K$ có xu hướng khá nhỏ, do đó hầu như tất cả các phép so sánh ở bước H6 đều thấy $K < K_j$. Hãy chỉ ra cách sửa đổi thuật toán sao cho $K$ không bị so sánh với $K_j$ trong vòng lặp chính của tính toán, nhờ đó cắt giảm gần một nửa số phép so sánh trung bình.

<!-- [Vol. 3 | Book Page 157 | PDF Page 168] -->

**19.** $[21]$ Thiết kế một thuật toán *xóa* một phần tử cho trước khỏi một đống có độ dài $N$, tạo ra một đống có độ dài $N - 1$.

**20.** $[M20]$ Chứng minh rằng (14) cho kích thước của các cây con đặc biệt trong một đống.

**21.** $[M24]$ Chứng minh rằng (15) cho kích thước của các cây con không đặc biệt trong một đống.

**22.** $[20]$ Những hoán vị nào của $\{1, 2, 3, 4, 5\}$ được biến đổi thành $5\,3\,4\,1\,2$ bởi pha tạo đống của Thuật toán H?

**23.** $[M28]$ (a) Chứng minh rằng độ dài quét, $B$, trong một thuật toán sàng lên không bao giờ vượt quá $\lfloor \lg(r/l) \rfloor$. (b) Theo (8), $B$ không bao giờ vượt quá $N\lfloor \lg N \rfloor$ trong bất kỳ lần áp dụng cụ thể nào của Thuật toán H. Hãy tìm giá trị cực đại của $B$ như một hàm theo $N$, lấy trên tất cả các tệp đầu vào khả dĩ. (Bạn phải chứng minh rằng tồn tại một tệp đầu vào sao cho $B$ đạt giá trị cực đại này.)

**24.** $[M24]$ Thiết lập một công thức chính xác cho độ lệch chuẩn của $B'_N$ (tổng độ dài quét trong pha tạo đống của Thuật toán H).

**25.** $[M20]$ Giá trị trung bình của phần đóng góp vào $C$ được thực hiện trong lượt sàng lên khi $l = 1$ và $r = N$, nếu $N = 2^{n+1} - 1$, là bao nhiêu?

**26.** $[M30]$ Giải bài tập 25, (a) với $N = 26$, (b) với $N$ tổng quát.

**27.** $[M25]$ (T. Clausen, 1828.) Chứng minh rằng
$$\sum_{n \ge 1} \frac{x^n}{1 - x^n} = \sum_{n \ge 1} \frac{1 + x^n}{1 - x^n} x^{n^2}.$$
(Đặt $x = \frac{1}{2}$ sẽ cho một chuỗi hội tụ rất nhanh để tính giá trị của (19).)

**28.** $[35]$ Khám phá ý tưởng về *đống tam phân* (ternary heaps), dựa trên cây tam phân hoàn chỉnh thay vì cây nhị phân. Đống tam phân có sắp xếp nhanh hơn đống nhị phân không?

**29.** $[26]$ (W. S. Brown.) Thiết kế một thuật toán nhân hai đa thức hoặc chuỗi lũy thừa $(a_1 x^{i_1} + a_2 x^{i_2} + \cdots)(b_1 x^{j_1} + b_2 x^{j_2} + \cdots)$, trong đó các hệ số của kết quả $c_1 x^{i_1+j_1} + \cdots$ được sinh ra theo đúng thứ tự trong khi các hệ số đầu vào đang được nhân. [*Gợi ý:* Sử dụng một hàng đợi ưu tiên thích hợp.]

**30.** ► $[HM35]$ (R. Schaffer và R. Sedgewick.) Gọi $h_{nm}$ là số lượng đống trên các phần tử $\{1, 2, \ldots, n\}$ mà đối với chúng pha chọn của heapsort thực hiện đúng $m$ lần thăng cấp (promotions). Chứng minh rằng $h_{nm} \le 2^m \prod_{k=2}^n \lg k$, và sử dụng hệ thức này để chỉ ra rằng số lần thăng cấp trung bình được thực hiện bởi Thuật toán H là $N\lg N + O(N\log\log N)$.

**31.** $[37]$ (J. W. J. Williams.) Chỉ ra rằng nếu hai đống được đặt “áp lưng vào nhau” (back to back) theo một cách thích hợp, ta có thể duy trì một cấu trúc mà trong đó phần tử nhỏ nhất hoặc phần tử lớn nhất đều có thể được xóa bất kỳ lúc nào trong $O(\log n)$ bước. (Một cấu trúc như vậy có thể được gọi là một *hàng đợi hai đầu ưu tiên* — priority deque.)

**32.** $[M28]$ Chứng minh rằng số lần thăng cấp trong heapsort, $B$, luôn ít nhất là $\frac{1}{2}N\lg N + O(N)$, nếu các khóa được sắp xếp là phân biệt. *Gợi ý:* Xét sự di chuyển của $\lceil N/2 \rceil$ khóa lớn nhất.

**33.** $[21]$ Thiết kế một thuật toán trộn hai hàng đợi ưu tiên rời nhau, được biểu diễn dưới dạng các cây lệch trái, thành một. (Nói riêng, nếu một trong hai hàng đợi đã cho chỉ chứa một phần tử duy nhất, thuật toán của bạn sẽ chèn nó vào hàng đợi kia.)

**34.** $[M41]$ Có thể có bao nhiêu cây lệch trái với $N$ nút, nếu bỏ qua các giá trị `KEY`? Dãy số này bắt đầu bằng $1, 1, 2, 4, 8, 17, 38, 87, 203, 482, 1160, \ldots$; hãy chỉ ra rằng số lượng này tiệm cận với $a b^N N^{-3/2}$ đối với các hằng số thích hợp $a$ và $b$, bằng cách sử dụng các kỹ thuật giống như trong bài tập 2.3.4.4–4.

<!-- [Vol. 3 | Book Page 158 | PDF Page 169] -->

**35.** $[26]$ Nếu các liên kết `UP` được thêm vào một cây lệch trái (xem phần thảo luận về cây liên kết ba trong Mục 6.2.3), ta có thể xóa một nút tùy ý `P` từ bên trong hàng đợi ưu tiên như sau: Thay thế `P` bằng kết quả trộn của `LEFT(P)` và `RIGHT(P)`; sau đó điều chỉnh các trường `DIST` của các tổ tiên của `P`, có thể hoán đổi cây con trái và phải, cho đến khi chạm tới gốc hoặc chạm tới một nút mà trường `DIST` của nó không thay đổi.

Hãy chứng minh rằng quá trình này không bao giờ đòi hỏi thay đổi quá $O(\log N)$ trường `DIST`, nếu có $N$ nút trong cây, mặc dù cây có thể chứa những đường đi hướng lên rất dài.

**36.** $[18]$ (*Thay thế trang ít được sử dụng gần đây nhất — Least-recently-used page replacement.*) Nhiều hệ điều hành sử dụng kiểu thuật toán sau đây: Một tập hợp các nút chịu tác động của hai phép toán, (i) “sử dụng” một nút, và (ii) thay thế nút ít được sử dụng gần đây nhất bằng một nút mới. Cấu trúc dữ liệu nào giúp ta dễ dàng xác định được nút ít được sử dụng gần đây nhất?

**37.** $[HM32]$ Gọi $e_N(k)$ là kỳ vọng khoảng cách theo cây của phần tử lớn thứ $k$ tính từ gốc, trong một đống ngẫu nhiên gồm $N$ phần tử, và đặt $e(k) = \lim_{N \to \infty} e_N(k)$. Như vậy $e(1) = 0$, $e(2) = 1$, $e(3) = 1.5$, và $e(4) = 1.875$. Hãy tìm giá trị tiệm cận của $e(k)$ với sai số trong khoảng $O(k^{-1})$.

**38.** $[M21]$ Tìm một hệ thức truy hồi đơn giản cho đa tập hợp $M_N$ gồm các kích thước cây con trong một đống hoặc trong một cây nhị phân hoàn chỉnh có $N$ nút trong.
