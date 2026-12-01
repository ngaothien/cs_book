<!-- [Vol. 3 | Book Page 426 | PDF Page 437] -->
<a id="page-426"></a>

## 6.2.2. Tìm kiếm trên cây nhị phân (Binary Tree Searching)

Trong mục trước, chúng ta đã biết rằng một cấu trúc cây nhị phân ngầm định giúp cho hành vi của tìm kiếm nhị phân và tìm kiếm Fibonacci trở nên dễ hiểu hơn. Với một giá trị $N$ cho trước, cây tương ứng với tìm kiếm nhị phân đạt được số phép so sánh tối thiểu về mặt lý thuyết cần thiết để tìm kiếm trên một bảng bằng cách so sánh khóa. Nhưng các phương pháp của mục trước chủ yếu thích hợp cho các bảng có kích thước cố định, bởi vì việc cấp phát tuần tự các bản ghi làm cho các thao tác chèn và xóa trở nên khá tốn kém. Nếu bảng thay đổi một cách năng động, chúng ta có thể tốn nhiều thời gian để duy trì nó hơn là lượng thời gian tiết kiệm được nhờ tìm kiếm nhị phân trên nó.

Việc sử dụng một cấu trúc cây nhị phân *tường minh* (*explicit*) cho phép chèn và xóa các bản ghi một cách nhanh chóng, cũng như tìm kiếm trên bảng một cách hiệu quả. Kết quả là về cơ bản chúng ta có một phương pháp vừa hữu ích cho việc tìm kiếm vừa hữu ích cho việc sắp xếp. Sự gia tăng tính linh hoạt này đạt được bằng cách thêm hai trường liên kết (*link fields*) vào mỗi bản ghi của bảng.

Các kỹ thuật tìm kiếm trên một bảng đang phát triển thường được gọi là *các thuật toán bảng ký hiệu* (*symbol table algorithms*), bởi vì các trình hợp dịch, trình biên dịch và các thường trình hệ thống khác thường sử dụng những phương pháp như vậy để theo dõi các ký hiệu do người dùng định nghĩa. Ví dụ, khóa của mỗi bản ghi bên trong một trình biên dịch có thể là một định danh ký hiệu biểu thị một biến trong một chương trình FORTRAN hoặc C nào đó, còn phần còn lại của bản ghi có thể chứa thông tin về kiểu của biến đó và vị trí cấp phát bộ nhớ của nó. Hoặc khóa có thể là một ký hiệu trong một chương trình MIXAL, với phần còn lại của bản ghi chứa giá trị tương đương của ký hiệu đó. Các thường trình tìm kiếm và chèn trên cây sẽ được mô tả trong mục này khá hiệu quả để sử dụng làm các thuật toán bảng ký hiệu, đặc biệt là trong các ứng dụng mà người ta muốn in ra một danh sách các ký hiệu theo thứ tự bảng chữ cái. Các thuật toán bảng ký hiệu khác được mô tả trong Mục 6.3 và 6.4.

Hình 10 hiển thị một cây tìm kiếm nhị phân chứa tên của mười một cung hoàng đạo. Nếu bây giờ chúng ta tìm kiếm cái tên thứ mười hai, `SAGITTARIUS`, bắt đầu từ

<!-- [Vol. 3 | Book Page 427 | PDF Page 438] -->
<a id="page-427"></a>

![Hình 10. Một cây tìm kiếm nhị phân.](../../assets/vol3/fig_06_10_binary_search_tree.png)

gốc hoặc đỉnh của cây, ta thấy nó lớn hơn `CAPRICORN`, nên ta đi sang phải; nó lớn hơn `PISCES`, nên ta lại đi sang phải; nó nhỏ hơn `TAURUS`, nên ta đi sang trái; và nó nhỏ hơn `SCORPIO`, nên ta đi tới nút ngoài $\boxed{8}$. Phép tìm kiếm đã không thành công; giờ đây chúng ta có thể *chèn* `SAGITTARIUS` vào đúng vị trí mà phép tìm kiếm vừa kết thúc, bằng cách liên kết nó vào cây thay cho nút ngoài $\boxed{8}$. Bằng cách này, bảng có thể phát triển mà không cần phải di chuyển bất kỳ bản ghi hiện có nào. Hình 10 được tạo thành bằng cách bắt đầu với một cây rỗng và lần lượt chèn các khóa `CAPRICORN`, `AQUARIUS`, `PISCES`, `ARIES`, `TAURUS`, `GEMINI`, `CANCER`, `LEO`, `VIRGO`, `LIBRA`, `SCORPIO`, theo đúng thứ tự này.

Tất cả các khóa trong cây con bên trái của nút gốc trong Hình 10 đều nhỏ hơn `CAPRICORN` theo thứ tự bảng chữ cái, và tất cả các khóa trong cây con bên phải đều lớn hơn theo thứ tự bảng chữ cái. Một phát biểu tương tự cũng nghiệm đúng cho cây con bên trái và cây con bên phải của mọi nút. Từ đó suy ra rằng các khóa xuất hiện theo đúng trình tự bảng chữ cái nghiêm ngặt từ trái sang phải,

$$\texttt{AQUARIUS}, \quad \texttt{ARIES}, \quad \texttt{CANCER}, \quad \texttt{CAPRICORN}, \quad \texttt{GEMINI}, \quad \texttt{LEO}, \quad \ldots, \quad \texttt{VIRGO}$$

nếu chúng ta duyệt cây theo *thứ tự đối xứng* (*symmetric order* — xem Mục 2.3.1), bởi vì thứ tự đối xứng dựa trên việc duyệt cây con bên trái của mỗi nút ngay trước nút đó, rồi sau đó duyệt cây con bên phải.

Thuật toán sau đây trình bày chi tiết các quá trình tìm kiếm và chèn.

**Thuật toán T** (*Tìm kiếm và chèn trên cây*). Cho một bảng các bản ghi tạo thành một cây nhị phân như mô tả ở trên, thuật toán này tìm kiếm một đối số cho trước $K$. Nếu $K$ không có trong bảng, một nút mới chứa $K$ sẽ được chèn vào cây tại vị trí thích hợp.

<!-- [Vol. 3 | Book Page 428 | PDF Page 439] -->
<a id="page-428"></a>

Các nút của cây được giả sử là chứa ít nhất các trường sau đây:

$$\begin{aligned}
\text{KEY(P)} &= \text{khóa được lưu trữ trong NODE(P);} \\
\text{LLINK(P)} &= \text{con trỏ trỏ tới cây con bên trái của NODE(P);} \\
\text{RLINK(P)} &= \text{con trỏ trỏ tới cây con bên phải của NODE(P).}
\end{aligned}$$

Các cây con rỗng (các nút ngoài trong Hình 10) được biểu diễn bởi con trỏ rỗng $\Lambda$. Biến `ROOT` trỏ tới gốc của cây. Để thuận tiện, chúng ta giả sử rằng cây không rỗng (tức là $\text{ROOT} \ne \Lambda$), vì các thao tác cần thiết là tầm thường khi $\text{ROOT} = \Lambda$.

- **T1.** [Khởi tạo.] Đặt $\text{P} \leftarrow \text{ROOT}$. (Biến con trỏ `P` sẽ di chuyển xuống dọc theo cây.)
- **T2.** [So sánh.] Nếu $K < \text{KEY(P)}$, chuyển sang T3; nếu $K > \text{KEY(P)}$, chuyển sang T4; và nếu $K = \text{KEY(P)}$, phép tìm kiếm kết thúc thành công.
- **T3.** [Đi sang trái.] Nếu $\text{LLINK(P)} \ne \Lambda$, đặt $\text{P} \leftarrow \text{LLINK(P)}$ và quay lại T2. Ngược lại chuyển sang T5.
- **T4.** [Đi sang phải.] Nếu $\text{RLINK(P)} \ne \Lambda$, đặt $\text{P} \leftarrow \text{RLINK(P)}$ và quay lại T2.
- **T5.** [Chèn vào cây.] (Phép tìm kiếm không thành công; bây giờ chúng ta sẽ đưa $K$ vào cây.) Đặt $\text{Q} \Leftarrow \text{AVAIL}$, địa chỉ của một nút mới. Đặt $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. (Trong thực tế, các trường khác của nút mới cũng cần được khởi tạo.) Nếu $K$ nhỏ hơn $\text{KEY(P)}$, đặt $\text{LLINK(P)} \leftarrow \text{Q}$, ngược lại đặt $\text{RLINK(P)} \leftarrow \text{Q}$. (Tại thời điểm này chúng ta có thể đặt $\text{P} \leftarrow \text{Q}$ và kết thúc thuật toán thành công.) $\blacksquare$

![Hình 11. Tìm kiếm và chèn trên cây.](../../assets/vol3/fig_06_11_tree_search_and_insertion.png)

Thuật toán này rất thuận tiện để cài đặt bằng ngôn ngữ máy. Chẳng hạn, chúng ta có thể giả sử rằng các nút của cây có dạng

$$\begin{array}{|c|c|c|c|}
\hline
+ & 0 & \text{LLINK} & \text{RLINK} \\
\hline
\multicolumn{4}{|c|}{\text{KEY}} \\
\hline
\end{array} \tag{1}$$

theo sau có thể là các từ nhớ bổ sung của `INFO`. Sử dụng một danh sách `AVAIL` cho kho lưu trữ tự do, giống như trong Chương 2, chúng ta có thể viết chương trình MIX sau đây:

<!-- [Vol. 3 | Book Page 429 | PDF Page 440] -->
<a id="page-429"></a>

**Chương trình T** (*Tìm kiếm và chèn trên cây*). $\text{rA} \equiv K$, $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv \text{Q}$.

| Dòng | LOC | OP | ADDRESS | Thời gian | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `LLINK` | `EQU` | `2:3` | | |
| *02* | `RLINK` | `EQU` | `4:5` | | |
| *03* | `START` | `LDA` | `K` | $1$ | **T1.** *Khởi tạo.* |
| *04* | | `LD1` | `ROOT` | $1$ | $\text{P} \leftarrow \text{ROOT}$. |
| *05* | | `JMP` | `2F` | $1$ | |
| *06* | `4H` | `LD2` | `0,1(RLINK)` | $C2$ | **T4.** *Đi sang phải.* $\text{Q} \leftarrow \text{RLINK(P)}$. |
| *07* | | `J2Z` | `5F` | $C2$ | Tới T5 nếu $\text{Q} = \Lambda$. |
| *08* | `1H` | `ENT1` | `0,2` | $C - 1$ | $\text{P} \leftarrow \text{Q}$. |
| *09* | `2H` | `CMPA` | `1,1` | $C$ | **T2.** *So sánh.* |
| *10* | | `JG` | `4B` | $C$ | Tới T4 nếu $K > \text{KEY(P)}$. |
| *11* | | `JE` | `SUCCESS` | $C1$ | Thoát nếu $K = \text{KEY(P)}$. |
| *12* | | `LD2` | `0,1(LLINK)` | $C1 - S$ | **T3.** *Đi sang trái.* $\text{Q} \leftarrow \text{LLINK(P)}$. |
| *13* | | `J2NZ` | `1B` | $C1 - S$ | Tới T2 nếu $\text{Q} \ne \Lambda$. |
| *14* | `5H` | `LD2` | `AVAIL` | $1 - S$ | **T5.** *Chèn vào cây.* |
| *15* | | `J2Z` | `OVERFLOW` | $1 - S$ | |
| *16* | | `LDX` | `0,2(RLINK)` | $1 - S$ | |
| *17* | | `STX` | `AVAIL` | $1 - S$ | $\text{Q} \Leftarrow \text{AVAIL}$. |
| *18* | | `STA` | `1,2` | $1 - S$ | $\text{KEY(Q)} \leftarrow K$. |
| *19* | | `STZ` | `0,2` | $1 - S$ | $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. |
| *20* | | `JL` | `1F` | $1 - S$ | Có phải $K < \text{KEY(P)}$? |
| *21* | | `ST2` | `0,1(RLINK)` | $A$ | $\text{RLINK(P)} \leftarrow \text{Q}$. |
| *22* | | `JMP` | `*+2` | $A$ | |
| *23* | `1H` | `ST2` | `0,1(LLINK)` | $1 - S - A$ | $\text{LLINK(P)} \leftarrow \text{Q}$. |
| *24* | `DONE` | `EQU` | `*` | $1 - S$ | Thoát sau khi chèn. $\blacksquare$ |

$13$ dòng đầu tiên của chương trình này thực hiện việc tìm kiếm; $11$ dòng cuối thực hiện việc chèn. Thời gian chạy cho pha tìm kiếm là $(7C + C1 - 3S + 4)u$, trong đó

$$\begin{aligned}
C &= \text{số phép so sánh được thực hiện;} \\
C1 &= \text{số lần } K \le \text{KEY(P);} \\
C2 &= \text{số lần } K > \text{KEY(P);} \\
S &= [\text{tìm kiếm thành công}].
\end{aligned}$$

Tính trung bình ta có $C1 = \frac{1}{2}(C + S)$, vì $C1 + C2 = C$ và $C1 - S$ có cùng phân phối xác suất như $C2$; do đó thời gian chạy vào khoảng $(7.5C - 2.5S + 4)u$. Mức này khá thuận lợi khi so sánh với các thuật toán tìm kiếm nhị phân sử dụng cây ngầm định (xem Chương trình 6.2.1C). Bằng cách nhân đôi đoạn mã giống như trong Chương trình 6.2.1F, chúng ta có thể loại bỏ hiệu quả dòng *08* của Chương trình T, làm giảm thời gian chạy xuống $(6.5C - 2.5S + 5)u$. Nếu phép tìm kiếm không thành công, pha chèn của chương trình tốn thêm $14u$ hoặc $15u$.

Thuật toán T có thể được điều chỉnh một cách thuận tiện cho *các khóa có độ dài biến thiên* và các bản ghi có độ dài biến thiên. Ví dụ, nếu chúng ta cấp phát không gian khả dụng một cách tuần tự, theo kiểu vào sau ra trước (*last-in-first-out*), chúng ta có thể dễ dàng tạo ra các nút có kích thước khác nhau; từ nhớ đầu tiên của $(1)$ có thể cho biết kích thước. Vì đây là cách sử dụng bộ nhớ hiệu quả, các thuật toán bảng ký hiệu dựa trên cây thường đặc biệt hấp dẫn để sử dụng trong các trình biên dịch, trình hợp dịch, và trình nạp.

<!-- [Vol. 3 | Book Page 430 | PDF Page 441] -->
<a id="page-430"></a>

**Nhưng còn trường hợp xấu nhất thì sao?** Các lập trình viên thường hoài nghi về Thuật toán T khi họ mới nhìn thấy nó lần đầu. Nếu các khóa của Hình 10 được đưa vào cây theo thứ tự bảng chữ cái `AQUARIUS`, $\ldots$, `VIRGO` thay vì thứ tự lịch `CAPRICORN`, $\ldots$, `SCORPIO`, thì thuật toán hẳn đã xây dựng nên một cây suy biến (*degenerate tree*) mà về cơ bản quy định một phép tìm kiếm *tuần tự*. Tất cả các `LLINK` sẽ đều bằng rỗng. Tương tự, nếu các khóa đi vào theo thứ tự khác thường

$$\begin{gathered}
\texttt{AQUARIUS, VIRGO, ARIES, TAURUS, CANCER, SCORPIO,} \\
\texttt{CAPRICORN, PISCES, GEMINI, LIBRA, LEO}
\end{gathered}$$

chúng ta sẽ thu được một cây "dích dắc" cũng tệ không kém. (Hãy thử xem!)

Mặt khác, cây cụ thể trong Hình 10 chỉ đòi hỏi $3\frac{2}{11}$ phép so sánh, tính trung bình, cho một phép tìm kiếm thành công; con số này chỉ cao hơn một chút so với số phép so sánh trung bình tối thiểu có thể, $3$, đạt được trong cây nhị phân tốt nhất có thể.

Khi chúng ta có một cây khá cân bằng, thời gian tìm kiếm xấp xỉ tỷ lệ thuận với $\log N$, nhưng khi chúng ta có một cây suy biến, thời gian tìm kiếm xấp xỉ tỷ lệ thuận với $N$. Bài tập 2.3.4.5–5 chứng minh rằng thời gian tìm kiếm trung bình sẽ xấp xỉ tỷ lệ thuận với $\sqrt{N}$ nếu chúng ta coi mỗi cây nhị phân $N$ nút đều có khả năng xảy ra ngang nhau. Vậy chúng ta thực sự có thể kỳ vọng hành vi nào từ Thuật toán T?

May mắn thay, hóa ra là tìm kiếm trên cây sẽ chỉ đòi hỏi khoảng $2\ln N \approx 1.386\lg N$ phép so sánh, nếu các khóa được chèn vào cây theo thứ tự ngẫu nhiên; các cây cân bằng tốt là phổ biến, và các cây suy biến là rất hiếm.

Có một chứng minh đơn giản đáng ngạc nhiên cho sự thật này. Hãy giả sử rằng mỗi thứ tự trong số $N!$ thứ tự khả dĩ của $N$ khóa đều là một dãy phép chèn có khả năng xảy ra ngang nhau để xây dựng cây. Số phép so sánh cần thiết để tìm một khóa lớn hơn đúng một đơn vị so với số phép so sánh đã cần đến khi khóa đó được đưa vào cây. Do đó nếu $C_N$ là số phép so sánh trung bình liên quan đến một phép tìm kiếm thành công và $C'_N$ là số phép so sánh trung bình trong một phép tìm kiếm không thành công, ta có

$$C_N = 1 + \frac{C'_0 + C'_1 + \cdots + C'_{N-1}}{N}. \tag{2}$$

Nhưng mối liên hệ giữa độ dài đường đi trong và độ dài đường đi ngoài cho chúng ta biết rằng

$$C_N = \left(1 + \frac{1}{N}\right)C'_N - 1; \tag{3}$$

đây chính là công thức 6.2.1–(2). Kết hợp $(3)$ với $(2)$ mang lại

$$(N + 1)C'_N = 2N + C'_0 + C'_1 + \cdots + C'_{N-1}. \tag{4}$$

Hệ thức truy hồi này rất dễ giải. Trừ đi phương trình

$$NC'_{N-1} = 2(N - 1) + C'_0 + C'_1 + \cdots + C'_{N-2},$$

chúng ta thu được

$$(N + 1)C'_N - NC'_{N-1} = 2 + C'_{N-1}, \qquad \text{do đó} \qquad C'_N = C'_{N-1} + 2/(N + 1).$$

<!-- [Vol. 3 | Book Page 431 | PDF Page 442] -->
<a id="page-431"></a>

Vì $C'_0 = 0$, điều này có nghĩa là

$$C'_N = 2H_{N+1} - 2. \tag{5}$$

Áp dụng $(3)$ và rút gọn mang lại kết quả mong muốn

$$C_N = 2\left(1 + \frac{1}{N}\right)H_N - 3. \tag{6}$$

Các bài tập 6, 7, và 8 dưới đây cung cấp thông tin chi tiết hơn; người ta có thể tính được phân phối xác suất chính xác của $C_N$ và $C'_N$, chứ không chỉ riêng các giá trị trung bình.

**Sắp xếp bằng cách chèn vào cây (Tree insertion sorting).** Thuật toán T được phát triển để tìm kiếm, nhưng nó cũng có thể được sử dụng làm cơ sở cho một thuật toán *sắp xếp* nội; thực tế, chúng ta có thể xem nó như một sự tổng quát hóa tự nhiên của sắp xếp chèn danh sách (*list insertion*), Thuật toán 5.2.1L. Khi được lập trình đúng cách, thời gian chạy trung bình của nó sẽ chỉ chậm hơn một chút so với một số thuật toán tốt nhất mà chúng ta đã thảo luận ở Chương 5. Sau khi cây đã được xây dựng cho tất cả các khóa, một phép duyệt cây theo thứ tự đối xứng (Thuật toán 2.3.1T) sẽ thăm các bản ghi theo đúng thứ tự đã sắp xếp.

Tuy nhiên, cần có một vài biện pháp phòng ngừa. Cần phải làm một điều gì đó khác đi nếu $K = \text{KEY(P)}$ ở bước T2, bởi vì chúng ta đang sắp xếp chứ không phải đang tìm kiếm. Một giải pháp là xử lý $K = \text{KEY(P)}$ giống hệt như khi $K > \text{KEY(P)}$; điều này dẫn đến một phương pháp sắp xếp ổn định (*stable*). (Các khóa bằng nhau sẽ không nhất thiết nằm kề nhau trong cây; chúng sẽ chỉ kề nhau theo thứ tự đối xứng.) Nhưng nếu có nhiều khóa trùng lặp, phương pháp này sẽ làm cho cây bị mất cân bằng nghiêm trọng, và việc sắp xếp sẽ chậm lại. Một ý tưởng khác là lưu giữ một danh sách, tại mỗi nút, chứa tất cả các bản ghi có cùng khóa; cách này đòi hỏi thêm một trường liên kết nữa, nhưng nó sẽ làm cho việc sắp xếp nhanh hơn khi có nhiều khóa bằng nhau xuất hiện.

Như vậy nếu chúng ta chỉ quan tâm đến việc sắp xếp chứ không quan tâm đến việc tìm kiếm, Thuật toán T không phải là tốt nhất, nhưng nó cũng không tệ. Và nếu chúng ta có một ứng dụng kết hợp tìm kiếm với sắp xếp, thì phương pháp cây hoàn toàn xứng đáng được nhiệt liệt khuyên dùng.

Thật thú vị khi lưu ý rằng có một mối liên hệ chặt chẽ giữa phân tích của sắp xếp chèn cây và phân tích của quicksort, mặc dù bề ngoài hai phương pháp này không giống nhau. Nếu chúng ta lần lượt chèn $N$ khóa vào một cây ban đầu rỗng, chúng ta thực hiện cùng số phép so sánh trung bình giữa các khóa như Thuật toán 5.2.2Q, trừ một vài ngoại lệ nhỏ. Ví dụ, trong phép chèn cây, mọi khóa đều được so sánh với $K_1$, và sau đó mọi khóa nhỏ hơn $K_1$ đều được so sánh với khóa đầu tiên nhỏ hơn $K_1$, v.v.; trong quicksort, mọi khóa đều được so sánh với phần tử phân hoạch đầu tiên $K$ và sau đó mọi khóa nhỏ hơn $K$ đều được so sánh với một phần tử cụ thể nhỏ hơn $K$, v.v. Số phép so sánh trung bình cần thiết trong cả hai trường hợp là $NC_N - N$. (Tuy nhiên, Thuật toán 5.2.2Q thực tế thực hiện nhiều hơn một vài phép so sánh nhằm làm tăng tốc các vòng lặp trong cùng.)

**Phép xóa (Deletions).** Đôi khi chúng ta muốn làm cho máy tính quên đi một trong các mục của bảng mà nó đang biết. Chúng ta có thể dễ dàng xóa một nút mà tại đó hoặc $\text{LLINK}$ hoặc $\text{RLINK} = \Lambda$; nhưng khi cả hai cây con đều khác rỗng, chúng ta phải làm một điều gì đó đặc biệt, bởi vì ta không thể trỏ theo hai hướng cùng một lúc.

<!-- [Vol. 3 | Book Page 432 | PDF Page 443] -->
<a id="page-432"></a>

Ví dụ, hãy xét lại Hình 10; làm thế nào chúng ta có thể xóa nút gốc, `CAPRICORN`? Một giải pháp là xóa nút *kế tiếp* theo thứ tự bảng chữ cái, vốn luôn có `LLINK` rỗng, rồi chèn lại nó vào vị trí của nút mà chúng ta thực sự muốn xóa. Chẳng hạn, trong Hình 10 chúng ta có thể xóa `GEMINI`, sau đó thay thế `CAPRICORN` bằng `GEMINI`. Thao tác này bảo toàn thứ tự từ trái sang phải cốt yếu của các phần tử trong bảng. Thuật toán sau đây đưa ra mô tả chi tiết về một quá trình xóa như vậy.

**Thuật toán D** (*Xóa trên cây*). Cho `Q` là một biến trỏ tới một nút của cây tìm kiếm nhị phân được biểu diễn như trong Thuật toán T. Thuật toán này xóa nút đó, để lại một cây tìm kiếm nhị phân. (Trong thực tế, chúng ta sẽ có hoặc $\text{Q} \equiv \text{ROOT}$ hoặc $\text{Q} \equiv \text{LLINK(P)}$ hoặc $\text{RLINK(P)}$ trong một nút nào đó của cây. Thuật toán này đặt lại giá trị của `Q` trong bộ nhớ để phản ánh việc xóa.)

- **D1.** [`RLINK` có rỗng không?] Đặt $\text{T} \leftarrow \text{Q}$. Nếu $\text{RLINK(T)} = \Lambda$, đặt $\text{Q} \leftarrow \text{LLINK(T)}$ và chuyển sang D4. (Ví dụ, nếu $\text{Q} \equiv \text{RLINK(P)}$ với `P` nào đó, chúng ta sẽ đặt $\text{RLINK(P)} \leftarrow \text{LLINK(T)}$.)
- **D2.** [Tìm nút kế tiếp.] Đặt $\text{R} \leftarrow \text{RLINK(T)}$. Nếu $\text{LLINK(R)} = \Lambda$, đặt $\text{LLINK(R)} \leftarrow \text{LLINK(T)}$, $\text{Q} \leftarrow \text{R}$, và chuyển sang D4.
- **D3.** [Tìm `LLINK` rỗng.] Đặt $\text{S} \leftarrow \text{LLINK(R)}$. Sau đó nếu $\text{LLINK(S)} \ne \Lambda$, đặt $\text{R} \leftarrow \text{S}$ và lặp lại bước này cho đến khi $\text{LLINK(S)} = \Lambda$. (Tại thời điểm này `S` sẽ bằng $\text{Q\$}$, nút kế tiếp theo thứ tự đối xứng của `Q`.) Cuối cùng, đặt $\text{LLINK(S)} \leftarrow \text{LLINK(T)}$, $\text{LLINK(R)} \leftarrow \text{RLINK(S)}$, $\text{RLINK(S)} \leftarrow \text{RLINK(T)}$, $\text{Q} \leftarrow \text{S}$.
- **D4.** [Giải phóng nút.] Đặt $\text{AVAIL} \Leftarrow \text{T}$, qua đó trả nút bị xóa về kho lưu trữ tự do. $\blacksquare$

Độc giả có thể thử nghiệm thuật toán này bằng cách xóa `AQUARIUS`, `CANCER`, và `CAPRICORN` khỏi Hình 10; mỗi trường hợp đều hơi khác nhau một chút. Một độc giả tinh ý có thể đã nhận thấy rằng không có phép kiểm tra đặc biệt nào được thực hiện cho trường hợp $\text{RLINK(T)} \ne \Lambda$, $\text{LLINK(T)} = \Lambda$; chúng ta sẽ hoãn việc thảo luận trường hợp này lại đến phần sau, bởi vì thuật toán ở dạng hiện tại có một số tính chất rất thú vị.

Vì Thuật toán D khá bất đối xứng giữa bên trái và bên phải, nghe có vẻ hợp lý khi cho rằng một dãy các phép xóa sẽ làm cho cây bị mất cân bằng trầm trọng, khiến cho các ước lượng hiệu quả mà chúng ta đã thực hiện không còn giá trị nữa. Nhưng thực tế các phép xóa hoàn toàn không làm cho cây bị suy biến chút nào!

**Định lý H** (T. N. Hibbard, 1962). *Sau khi một phần tử ngẫu nhiên bị xóa khỏi một cây ngẫu nhiên bởi Thuật toán D, cây thu được vẫn là ngẫu nhiên.*

[Độc giả không chuyên toán xin vui lòng bỏ qua để chuyển tới $(10)$.] Phát biểu này của định lý phải thừa nhận là khá mơ hồ. Chúng ta có thể tóm tắt tình huống một cách chính xác hơn như sau: Gọi $T$ là một cây gồm $n$ phần tử, và gọi $P(T)$ là xác suất để $T$ xuất hiện nếu các khóa của nó được chèn theo thứ tự ngẫu nhiên bởi Thuật toán T. Một số cây có xác suất xảy ra cao hơn những cây khác. Gọi $Q(T)$ là xác suất để $T$ xuất hiện nếu $n + 1$ phần tử được chèn theo thứ tự ngẫu nhiên bởi Thuật toán T rồi sau đó một trong các phần tử này được chọn ngẫu nhiên và bị xóa bởi Thuật toán D. Khi tính $P(T)$, chúng ta giả sử rằng $n!$ hoán vị của các khóa có khả năng xảy ra ngang nhau; khi tính

<!-- [Vol. 3 | Book Page 433 | PDF Page 444] -->
<a id="page-433"></a>

$Q(T)$, chúng ta giả sử rằng $(n + 1)!(n + 1)$ hoán vị của các khóa và cách chọn khóa bị xóa có khả năng xảy ra ngang nhau. Định lý phát biểu rằng $P(T) = Q(T)$ với mọi $T$.

*Chứng minh.* Chúng ta đối mặt với thực tế là các hoán vị có xác suất bằng nhau chứ không phải các cây, và do đó chúng ta sẽ chứng minh kết quả bằng cách coi *các hoán vị* là các đối tượng ngẫu nhiên. Chúng ta sẽ định nghĩa một phép xóa khỏi một hoán vị, và sau đó sẽ chứng minh rằng "một phần tử ngẫu nhiên bị xóa khỏi một hoán vị ngẫu nhiên để lại một hoán vị ngẫu nhiên."

Cho $a_1 a_2 \ldots a_{n+1}$ là một hoán vị của $\{1, 2, \ldots, n + 1\}$; chúng ta muốn định nghĩa thao tác xóa $a_i$, sao cho thu được một hoán vị $b_1 b_2 \ldots b_n$ của $\{1, 2, \ldots, n\}$. Thao tác này phải tương ứng với các Thuật toán T và D, sao cho nếu chúng ta bắt đầu với cây được xây dựng từ dãy các phép chèn $a_1, a_2, \ldots, a_{n+1}$ và xóa $a_i$, đánh số lại các khóa từ $1$ đến $n$, thì ta thu được cây được xây dựng từ $b_1 b_2 \ldots b_n$.

Không khó để định nghĩa một thao tác xóa như vậy. Có hai trường hợp:

*Trường hợp 1:* $a_i = n + 1$, hoặc $a_i + 1 = a_j$ với $j < i$ nào đó. (Đây về cơ bản là điều kiện "$\text{RLINK}(a_i) = \Lambda$.") Loại bỏ $a_i$ khỏi dãy, và trừ đi một đơn vị ở mỗi phần tử lớn hơn $a_i$.

*Trường hợp 2:* $a_i + 1 = a_j$ với $j > i$ nào đó. Thay thế $a_i$ bằng $a_j$, loại bỏ $a_j$ khỏi vị trí ban đầu của nó, và trừ đi một đơn vị ở mỗi phần tử lớn hơn $a_i$.

Ví dụ, giả sử chúng ta có hoán vị $4\ 6\ 1\ 3\ 5\ 2$. Nếu khoanh tròn phần tử cần xóa, ta có

$$\begin{aligned}
\textcircled{4}\ 6\ 1\ 3\ 5\ 2 &= 4\ 5\ 1\ 3\ 2 & \qquad 4\ 6\ 1\ \textcircled{3}\ 5\ 2 &= 3\ 5\ 1\ 4\ 2 \\
4\ \textcircled{6}\ 1\ 3\ 5\ 2 &= 4\ 1\ 3\ 5\ 2 & \qquad 4\ 6\ 1\ 3\ \textcircled{5}\ 2 &= 4\ 5\ 1\ 3\ 2 \\
4\ 6\ \textcircled{1}\ 3\ 5\ 2 &= 3\ 5\ 1\ 2\ 4 & \qquad 4\ 6\ 1\ 3\ 5\ \textcircled{2} &= 3\ 5\ 1\ 2\ 4
\end{aligned}$$

Vì có $(n + 1)!(n + 1)$ thao tác xóa khả dĩ, định lý sẽ được xác lập nếu chúng ta có thể chỉ ra rằng mọi hoán vị của $\{1, 2, \ldots, n\}$ đều là kết quả của đúng $(n + 1)^2$ phép xóa.

Cho $b_1 b_2 \ldots b_n$ là một hoán vị của $\{1, 2, \ldots, n\}$. Chúng ta sẽ định nghĩa $(n + 1)^2$ phép xóa, một phép cho mỗi cặp $i, j$ với $1 \le i, j \le n + 1$, như sau:

Nếu $i < j$, phép xóa là

$$b'_1 \ldots b'_{i-1} \textcircled{$b_i$} b'_{i+1} \ldots b'_{j-1} (b_i + 1) b'_j \ldots b'_n. \tag{7}$$

Ở đây, cũng như ở dưới, $b'_k$ đại diện cho hoặc $b_k$ hoặc $b_k + 1$, tùy thuộc vào việc $b_k$ có nhỏ hơn phần tử được khoanh tròn hay không. Phép xóa này tương ứng với Trường hợp 2.

Nếu $i > j$, phép xóa là

$$b'_1 \ldots b'_{i-1} \textcircled{$b_j$} b'_i \ldots b'_n; \tag{8}$$

phép xóa này khớp với định nghĩa của Trường hợp 1.

Cuối cùng, nếu $i = j$, chúng ta có một phép xóa khác thuộc Trường hợp 1, đó là

$$b'_1 \ldots b'_{i-1} \textcircled{$n{+}1$} b'_i \ldots b'_n. \tag{9}$$

<!-- [Vol. 3 | Book Page 434 | PDF Page 445] -->
<a id="page-434"></a>

Để làm ví dụ, cho $n = 4$ và xét $25$ phép xóa ánh xạ thành $3\ 1\ 4\ 2$:

$$\begin{array}{l@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c}
& i = 1 & i = 2 & i = 3 & i = 4 & i = 5 \\[4pt]
j = 1 & \textcircled{5}\ 3\ 1\ 4\ 2 & 4\ \textcircled{3}\ 1\ 5\ 2 & 4\ 1\ \textcircled{3}\ 5\ 2 & 4\ 1\ 5\ \textcircled{3}\ 2 & 4\ 1\ 5\ 2\ \textcircled{3} \\
j = 2 & \textcircled{3}\ 4\ 1\ 5\ 2 & 3\ \textcircled{5}\ 1\ 4\ 2 & 4\ 2\ \textcircled{1}\ 5\ 3 & 4\ 2\ 5\ \textcircled{1}\ 3 & 4\ 2\ 5\ 3\ \textcircled{1} \\
j = 3 & \textcircled{3}\ 1\ 4\ 5\ 2 & 4\ \textcircled{1}\ 2\ 5\ 3 & 3\ 1\ \textcircled{5}\ 4\ 2 & 3\ 1\ 5\ \textcircled{4}\ 2 & 3\ 1\ 5\ 2\ \textcircled{4} \\
j = 4 & \textcircled{3}\ 1\ 5\ 4\ 2 & 4\ \textcircled{1}\ 5\ 2\ 3 & 3\ 1\ \textcircled{4}\ 5\ 2 & 3\ 1\ 4\ \textcircled{5}\ 2 & 4\ 1\ 5\ 3\ \textcircled{2} \\
j = 5 & \textcircled{3}\ 1\ 5\ 2\ 4 & 4\ \textcircled{1}\ 5\ 3\ 2 & 3\ 1\ \textcircled{4}\ 2\ 5 & 4\ 1\ 5\ \textcircled{2}\ 3 & 3\ 1\ 4\ 2\ \textcircled{5}
\end{array}$$

Phần tử được khoanh tròn luôn nằm ở vị trí $i$, và với $i$ cố định chúng ta đã xây dựng được $n + 1$ phép xóa khác nhau, một phép cho mỗi $j$; do đó $(n + 1)^2$ phép xóa khác nhau đã được xây dựng cho mỗi hoán vị $b_1 b_2 \ldots b_n$. Vì chỉ có $(n + 1)^2 n!$ phép xóa là khả dĩ, chúng ta hẳn đã tìm thấy tất cả chúng. $\blacksquare$

Chứng minh của Định lý H không chỉ cho chúng ta biết về kết quả của các phép xóa, mà nó còn giúp chúng ta phân tích thời gian chạy trong một phép xóa trung bình. Bài tập 12 chỉ ra rằng chúng ta có thể kỳ vọng thực thi bước D2 ít hơn một nửa số lần một chút, tính trung bình, khi xóa một phần tử ngẫu nhiên khỏi một bảng ngẫu nhiên.

Bây giờ chúng ta hãy xét xem vòng lặp ở bước D3 cần được thực hiện thường xuyên đến mức nào: Giả sử rằng chúng ta đang xóa một nút ở mức $l$, và nút *ngoài* đứng ngay sau nó theo thứ tự đối xứng nằm ở mức $k$. Ví dụ, nếu chúng ta đang xóa `CAPRICORN` khỏi Hình 10, ta có $l = 0$ và $k = 3$ vì nút $\boxed{4}$ nằm ở mức $3$. Nếu $k = l + 1$, ta có $\text{RLINK(T)} = \Lambda$ ở bước D1; và nếu $k > l + 1$, chúng ta sẽ đặt $\text{S} \leftarrow \text{LLINK(R)}$ đúng $k - l - 2$ lần ở bước D3. Giá trị trung bình của $l$ là $(\text{độ dài đường đi trong})/N$; giá trị trung bình của $k$ là

$$(\text{độ dài đường đi ngoài} - \text{khoảng cách tới nút ngoài tận cùng bên trái})/N.$$

Khoảng cách tới nút ngoài tận cùng bên trái là số phần tử cực tiểu tính từ trái sang phải (*left-to-right minima*) trong dãy chèn, nên nó có giá trị trung bình là $H_N$ theo phân tích của Mục 1.2.10. Vì độ dài đường đi ngoài trừ đi độ dài đường đi trong bằng $2N$, giá trị trung bình của $k - l - 2$ là $-H_N/N$. Cộng vào giá trị này số lần trung bình mà $k - l - 2$ bằng $-1$, chúng ta thấy rằng *thao tác $\text{S} \leftarrow \text{LLINK(R)}$ ở bước D3 chỉ được thực hiện*

$$\frac{1}{2} + \left(\frac{1}{2} - H_N\right)/N \tag{10}$$

*lần, tính trung bình, trong một phép xóa ngẫu nhiên.* Điều này thật đáng yên tâm, bởi vì trường hợp xấu nhất có thể khá chậm (xem bài tập 11).

Mặc dù Định lý H hoàn toàn đúng đắn dưới dạng chính xác mà chúng ta đã phát biểu nó, nhưng nó *không thể* được áp dụng, như chúng ta có thể tưởng, cho một dãy các phép xóa nối tiếp bởi các phép chèn. Hình dạng của cây là ngẫu nhiên sau các phép xóa, nhưng phân phối tương đối của các giá trị trong một hình dạng cây cho trước có thể thay đổi, và hóa ra là phép chèn ngẫu nhiên đầu tiên sau phép xóa thực sự *phá hủy* tính chất ngẫu nhiên trên các hình dạng cây. Sự thật đáng kinh ngạc này, được Gary Knott quan sát thấy lần đầu tiên vào năm 1972, phải tận mắt chứng kiến mới tin được (xem bài tập 15). Còn đáng kinh ngạc hơn nữa là bằng chứng thực nghiệm do J. L. Eppinger thu thập [*CACM* **26** (1983), 663–669, **27** (1984),

<!-- [Vol. 3 | Book Page 435 | PDF Page 446] -->
<a id="page-435"></a>

235], người đã phát hiện ra rằng độ dài đường đi giảm nhẹ khi một vài phép xóa và chèn ngẫu nhiên được thực hiện, nhưng sau đó nó *tăng lên* cho đến khi đạt tới một trạng thái ổn định (*steady state*) sau khi khoảng $n^2$ thao tác xóa/chèn đã được thực hiện. Trạng thái ổn định này *tệ hơn* hành vi của một cây ngẫu nhiên, khi $N$ lớn hơn khoảng $150$. Nghiên cứu sâu hơn của Culberson và Munro [*Comp. J.* **32** (1989), 68–75; *Algorithmica* **5** (1990), 295–311] đã dẫn đến một phỏng đoán hợp lý rằng thời gian tìm kiếm trung bình ở trạng thái ổn định tiệm cận với $\sqrt{2N/9\pi}$. Tuy nhiên, Eppinger cũng đã nghĩ ra một cải biên đơn giản luân phiên giữa Thuật toán D và một phép phản xạ trái-phải của cùng thuật toán đó; ông thấy rằng cách này dẫn đến một trạng thái ổn định tuyệt vời trong đó độ dài đường đi giảm xuống còn khoảng $88\%$ giá trị bình thường của nó đối với các cây ngẫu nhiên. Một lời giải thích lý thuyết cho hành vi này hiện vẫn còn thiếu.

Như đã đề cập ở trên, Thuật toán D không kiểm tra trường hợp $\text{LLINK(T)} = \Lambda$, mặc dù đây là một trong những trường hợp dễ dàng đối với việc xóa. Chúng ta có thể thêm một bước mới vào giữa D1 và D2, đó là,

- **$\text{D1}\frac{1}{2}$.** [`LLINK` có rỗng không?] Nếu $\text{LLINK(T)} = \Lambda$, đặt $\text{Q} \leftarrow \text{RLINK(T)}$ và chuyển sang D4.

Bài tập 14 chỉ ra rằng Thuật toán D với bước bổ sung này luôn để lại một cây ít nhất cũng tốt bằng Thuật toán D ban đầu, theo nghĩa độ dài đường đi, và đôi khi kết quả còn tốt hơn nữa. Khi ý tưởng này được kết hợp với chiến lược xóa đối xứng của Eppinger, độ dài đường đi ở trạng thái ổn định cho các thao tác xóa/chèn ngẫu nhiên lặp đi lặp lại giảm xuống còn khoảng $86\%$ giá trị chỉ-chèn của nó.

**Tần suất truy cập.** Cho đến nay chúng ta đã giả sử rằng mỗi khóa đều có khả năng trở thành đối số tìm kiếm ngang nhau. Trong một tình huống tổng quát hơn, gọi $p_k$ là xác suất để chúng ta tìm kiếm phần tử thứ $k$ được chèn vào, trong đó $p_1 + \cdots + p_N = 1$. Khi đó một sửa đổi đơn giản đối với công thức $(2)$, nếu chúng ta giữ lại giả định về thứ tự ngẫu nhiên để hình dạng của cây vẫn ngẫu nhiên và công thức $(5)$ vẫn đúng, cho thấy rằng số phép so sánh trung bình trong một phép tìm kiếm thành công sẽ là

$$1 + \sum_{k=1}^N p_k(2H_k - 2) = 2\sum_{k=1}^N p_k H_k - 1. \tag{11}$$

Ví dụ, nếu các xác suất tuân theo luật Zipf, công thức 6.1–(8), số phép so sánh trung bình rút gọn thành

$$H_N - 1 + H_N^{(2)} / H_N \tag{12}$$

nếu chúng ta chèn các khóa theo thứ tự tầm quan trọng giảm dần. (Xem bài tập 18.) Con số này chỉ bằng khoảng một nửa số phép so sánh được dự đoán bởi phân tích tần suất bằng nhau, và nó ít hơn số phép so sánh mà chúng ta sẽ thực hiện khi dùng tìm kiếm nhị phân.

Hình 12 hiển thị cây thu được khi $31$ từ phổ biến nhất của tiếng Anh được đưa vào theo thứ tự tần suất giảm dần. Tần suất tương đối được hiển thị cùng với mỗi từ, sử dụng số liệu thống kê từ cuốn *Cryptanalysis* của H. F. Gaines (New York: Dover, 1956), 226. Số phép so sánh trung bình cho một phép tìm kiếm thành công trong cây này là $4.042$; phép tìm kiếm nhị phân tương ứng, sử dụng Thuật toán 6.2.1B hoặc 6.2.1C, sẽ đòi hỏi $4.393$ phép so sánh.

<!-- [Vol. 3 | Book Page 436 | PDF Page 447] -->
<a id="page-436"></a>

![Hình 12. 31 từ tiếng Anh phổ biến nhất, được chèn theo thứ tự tần suất giảm dần.](../../assets/vol3/fig_06_12_31_common_english_words.png)

**Cây tìm kiếm nhị phân tối ưu (Optimum binary search trees).** Những cân nhắc này làm nảy sinh một câu hỏi tự nhiên về cây tốt nhất có thể để tìm kiếm trên một bảng các khóa có tần suất cho trước. Ví dụ, cây tối ưu cho $31$ từ tiếng Anh phổ biến nhất được hiển thị trong Hình 13; nó chỉ đòi hỏi $3.437$ phép so sánh cho một lần tìm kiếm thành công trung bình.

Bây giờ chúng ta hãy khám phá bài toán tìm cây tối ưu. Chẳng hạn khi $N = 3$, hãy giả sử rằng các khóa $K_1 < K_2 < K_3$ có các xác suất tương ứng là $p, q, r$. Có năm cây khả dĩ:

![Công thức (13): Năm cây tìm kiếm nhị phân khả dĩ cho N = 3](../../assets/vol3/fig_06_02_2_eq13_five_trees.png)

$$\tag{13}$$

Hình 14 hiển thị các miền giá trị của $p, q, r$ mà tại đó mỗi cây là tối ưu; cây cân bằng là tốt nhất trong khoảng $45$ phần trăm các trường hợp, nếu chúng ta chọn $p, q, r$ một cách ngẫu nhiên (xem bài tập 21).

Không may là khi $N$ lớn thì có tới

$$\binom{2N}{N}\Big/(N + 1) \approx 4^N / \bigl(\sqrt{\pi}\,N^{3/2}\bigr)$$

cây nhị phân, nên chúng ta không thể cứ thử tất cả chúng rồi xem cây nào tốt nhất. Do đó chúng ta hãy nghiên cứu kỹ hơn các tính chất của cây tìm kiếm nhị phân tối ưu, nhằm khám phá ra một cách tốt hơn để tìm chúng.

<!-- [Vol. 3 | Book Page 437 | PDF Page 448] -->
<a id="page-437"></a>

![Hình 13. Một cây tìm kiếm tối ưu cho 31 từ tiếng Anh phổ biến nhất.](../../assets/vol3/fig_06_13_optimum_search_tree.png)

![Hình 14. Nếu tần suất tương đối của (K1, K2, K3) là (p, q, r), đồ thị này cho biết cây nào trong năm cây ở (13) là tốt nhất.](../../assets/vol3/fig_06_14_relative_frequencies_simplex.png)

Cho đến nay chúng ta mới chỉ xét các xác suất cho một phép tìm kiếm thành công; trong thực tế, trường hợp không thành công thường cũng phải được tính đến. Ví dụ, $31$ từ trong Hình 13 chỉ chiếm khoảng $36$ phần trăm văn bản tiếng Anh điển hình; $64$ phần trăm còn lại chắc chắn sẽ ảnh hưởng đến cấu trúc của cây tìm kiếm tối ưu.

Vì vậy chúng ta hãy thiết lập bài toán theo cách sau đây: Chúng ta được cho $2n + 1$ xác suất $p_1, p_2, \ldots, p_n$ và $q_0, q_1, \ldots, q_n$, trong đó

$$\begin{aligned}
p_i &= \text{xác suất để } K_i \text{ là đối số tìm kiếm;} \\
q_i &= \text{xác suất để đối số tìm kiếm nằm giữa } K_i \text{ và } K_{i+1}.
\end{aligned}$$

(Theo quy ước, $q_0$ là xác suất để đối số tìm kiếm nhỏ hơn $K_1$, và $q_n$ là xác suất để đối số tìm kiếm lớn hơn $K_n$.) Như vậy,

<!-- [Vol. 3 | Book Page 438 | PDF Page 449] -->
<a id="page-438"></a>

$p_1 + p_2 + \cdots + p_n + q_0 + q_1 + \cdots + q_n = 1$, và chúng ta muốn tìm một cây nhị phân làm cực tiểu hóa số phép so sánh kỳ vọng trong quá trình tìm kiếm, cụ thể là

$$\sum_{j=1}^n p_j\bigl(\operatorname{level}(\textcircled{$j$}) + 1\bigr) + \sum_{k=0}^n q_k\operatorname{level}(\boxed{k}), \tag{14}$$

trong đó $\textcircled{$j$}$ là nút trong thứ $j$ theo thứ tự đối xứng và $\boxed{k}$ là nút ngoài thứ $(k + 1)$, và trong đó nút gốc có mức (*level*) bằng không. Như vậy số phép so sánh kỳ vọng cho cây nhị phân

![Cây nhị phân ở công thức (15)](../../assets/vol3/fig_06_02_2_eq15_tree.png)

$$\tag{15}$$

là $2q_0 + 2p_1 + 3q_1 + 3p_2 + 3q_2 + p_3 + q_3$. Hãy gọi đại lượng này là *chi phí* (*cost*) của cây; và hãy nói rằng một cây có chi phí nhỏ nhất là *tối ưu* (*optimum*). Trong định nghĩa này không cần phải đòi hỏi các $p$ và các $q$ có tổng bằng một; chúng ta có thể yêu cầu tìm một cây có chi phí nhỏ nhất với bất kỳ dãy "trọng số" (*weights*) cho trước nào $(p_1, \ldots, p_n; q_0, \ldots, q_n)$.

Chúng ta đã nghiên cứu thủ tục của Huffman để xây dựng các cây có độ dài đường đi có trọng số nhỏ nhất trong Mục 2.3.4.5; nhưng phương pháp đó đòi hỏi tất cả các $p$ phải bằng không, và cây mà nó tạo ra thường sẽ không có các trọng số nút ngoài $(q_0, \ldots, q_n)$ theo đúng thứ tự đối xứng từ trái sang phải. Do đó chúng ta cần một cách tiếp cận khác.

Điều cứu giúp chúng ta là *tất cả các cây con của một cây tối ưu đều là tối ưu*. Ví dụ, nếu $(15)$ là một cây tối ưu cho các trọng số $(p_1, p_2, p_3; q_0, q_1, q_2, q_3)$, thì cây con bên trái của nút gốc phải là tối ưu cho $(p_1, p_2; q_0, q_1, q_2)$; bất kỳ sự cải thiện nào đối với một cây con đều dẫn đến một sự cải thiện trong toàn bộ cây.

Nguyên lý này gợi ý một thủ tục tính toán tìm kiếm một cách có hệ thống các cây con tối ưu ngày càng lớn hơn. Chúng ta đã sử dụng ý tưởng gần giống hệt như vậy trong Mục 5.4.9 để xây dựng các mẫu trộn tối ưu; cách tiếp cận tổng quát này được biết đến với tên gọi "quy hoạch động" (*dynamic programming*), và chúng ta sẽ xem xét kỹ hơn về nó trong Mục 7.7.

Gọi $c(i, j)$ là chi phí của một cây con tối ưu với các trọng số $(p_{i+1}, \ldots, p_j; q_i, \ldots, q_j)$; và gọi $w(i, j) = p_{i+1} + \cdots + p_j + q_i + \cdots + q_j$ là tổng của tất cả các trọng số đó; như vậy $c(i, j)$ và $w(i, j)$ được định nghĩa với $0 \le i \le j \le n$. Từ đó suy ra rằng

$$\begin{aligned}
c(i, i) &= 0, \\
c(i, j) &= w(i, j) + \min_{i < k \le j}\bigl(c(i, k - 1) + c(k, j)\bigr), \qquad \text{với } i < j,
\end{aligned} \tag{16}$$

bởi vì chi phí nhỏ nhất có thể của một cây có gốc $\textcircled{$k$}$ là $w(i, j) + c(i, k - 1) + c(k, j)$. Khi $i < j$, gọi $R(i, j)$ là tập hợp tất cả các $k$ mà tại đó giá trị nhỏ nhất đạt được trong $(16)$; tập hợp này chỉ định các nút gốc khả dĩ của những cây tối ưu.

Công thức $(16)$ cho phép tính $c(i, j)$ với $j - i = 1, 2, \ldots, n$; có khoảng $\frac{1}{2}n^2$ giá trị như vậy, và phép lấy cực tiểu được thực hiện

<!-- [Vol. 3 | Book Page 439 | PDF Page 450] -->
<a id="page-439"></a>

trên khoảng $\frac{1}{6}n^3$ giá trị của $k$. Điều này có nghĩa là chúng ta có thể xác định một cây tối ưu trong $O(n^3)$ đơn vị thời gian, sử dụng $O(n^2)$ ô nhớ.

Một thừa số $n$ thực sự có thể được loại bỏ khỏi thời gian chạy nếu chúng ta tận dụng một tính chất đơn điệu. Gọi $r(i, j)$ là một phần tử của $R(i, j)$; chúng ta không cần tính toàn bộ tập hợp $R(i, j)$, chỉ một phần tử đại diện duy nhất là đủ. Một khi chúng ta đã tìm được $r(i, j - 1)$ và $r(i + 1, j)$, kết quả của bài tập 27 chứng minh rằng ta luôn có thể giả sử rằng

$$r(i, j - 1) \le r(i, j) \le r(i + 1, j) \tag{17}$$

khi các trọng số không âm. Điều này giới hạn phạm vi tìm kiếm cực tiểu, bởi vì chỉ có $r(i + 1, j) - r(i, j - 1) + 1$ giá trị của $k$ cần được xem xét trong $(16)$ thay vì $j - i$. Tổng khối lượng công việc khi $j - i = d$ giờ đây bị chặn bởi tổng triệt tiêu (*telescoping series*)

$$\sum_{\substack{d \le j \le n \\ i = j - d}} \bigl(r(i + 1, j) - r(i, j - 1) + 1\bigr) = r(n - d + 1, n) - r(0, d - 1) + n - d + 1 < 2n;$$

do đó tổng thời gian chạy giảm xuống còn $O(n^2)$.

Thuật toán sau đây mô tả chi tiết thủ tục này.

**Thuật toán K** (*Tìm các cây tìm kiếm nhị phân tối ưu*). Cho $2n + 1$ trọng số không âm $(p_1, \ldots, p_n; q_0, \ldots, q_n)$, thuật toán này xây dựng các cây nhị phân $t(i, j)$ có chi phí nhỏ nhất đối với các trọng số $(p_{i+1}, \ldots, p_j; q_i, \ldots, q_j)$ theo nghĩa đã định nghĩa ở trên. Ba mảng được tính toán, đó là

$$\begin{aligned}
c[i, j], &\qquad \text{với } 0 \le i \le j \le n, && \text{chi phí của } t(i, j); \\
r[i, j], &\qquad \text{với } 0 \le i < j \le n, && \text{gốc của } t(i, j); \\
w[i, j], &\qquad \text{với } 0 \le i \le j \le n, && \text{tổng trọng số của } t(i, j).
\end{aligned}$$

Các kết quả của thuật toán được xác định bởi mảng $r$: Nếu $i = j$, $t(i, j)$ là rỗng; ngược lại cây con bên trái của nó là $t\bigl(i, r[i, j] - 1\bigr)$ và cây con bên phải của nó là $t\bigl(r[i, j], j\bigr)$.

- **K1.** [Khởi tạo.] Với $0 \le i \le n$, đặt $c[i, i] \leftarrow 0$ và $w[i, i] \leftarrow q_i$ và $w[i, j] \leftarrow w[i, j - 1] + p_j + q_j$ với $j = i + 1, \ldots, n$. Sau đó với $1 \le j \le n$ đặt $c[j - 1, j] \leftarrow w[j - 1, j]$ và $r[j - 1, j] \leftarrow j$. (Bước này xác định tất cả các cây tối ưu $1$ nút.)
- **K2.** [Lặp theo $d$.] Thực hiện bước K3 với $d = 2, 3, \ldots, n$, sau đó kết thúc thuật toán.
- **K3.** [Lặp theo $j$.] (Chúng ta đã xác định được các cây tối ưu có ít hơn $d$ nút. Bước này xác định tất cả các cây tối ưu $d$ nút.) Thực hiện bước K4 với $j = d, d + 1, \ldots, n$.
- **K4.** [Tìm $c[i, j]$, $r[i, j]$.] Đặt $i \leftarrow j - d$. Sau đó đặt

$$c[i, j] \leftarrow w[i, j] + \min_{r[i, j-1] \le k \le r[i+1, j]}\bigl(c[i, k - 1] + c[k, j]\bigr),$$

và đặt $r[i, j]$ bằng một giá trị của $k$ mà tại đó giá trị nhỏ nhất xảy ra. (Bài tập 22 chứng minh rằng $r[i, j - 1] \le r[i + 1, j]$.) $\blacksquare$

Để làm ví dụ cho Thuật toán K, hãy xét Hình 15, vốn dựa trên một ứng dụng lập chỉ mục "từ khóa trong ngữ cảnh" (*keyword-in-context* — KWIC). Tiêu đề của tất cả các bài báo trong

<!-- [Vol. 3 | Book Page 440 | PDF Page 451] -->
<a id="page-440"></a>

mười tập đầu tiên của tạp chí *Journal of the ACM* đã được sắp xếp để chuẩn bị một mục lục ngữ cảnh trong đó có một dòng cho mỗi từ của mỗi tiêu đề. Tuy nhiên, một số từ nhất định như "`THE`" và "`EQUATION`" được cho là quá ít thông tin đến mức chúng bị loại ra khỏi chỉ mục. Những từ đặc biệt này cùng tần suất xuất hiện của chúng được hiển thị trong các nút trong của Hình 15. Lưu ý rằng một tiêu đề như "On the solution of an equation for a certain new problem" sẽ ít thông tin đến mức nó hoàn toàn không xuất hiện trong chỉ mục! Ý tưởng lập chỉ mục KWIC là của H. P. Luhn, *Amer. Documentation* **11** (1960), 288–295. (Xem W. W. Youden, *JACM* **10** (1963), 583–646, nơi đăng toàn bộ chỉ mục KWIC này.)

![Hình 15. Một cây tìm kiếm nhị phân tối ưu cho ứng dụng lập chỉ mục KWIC.](../../assets/vol3/fig_06_15_kwic_optimum_tree.png)

Khi chuẩn bị một tệp chỉ mục KWIC để sắp xếp, chúng ta có thể muốn sử dụng một cây tìm kiếm nhị phân nhằm kiểm tra xem từng từ cụ thể có cần được đưa vào chỉ mục hay không. Các từ khác rơi vào giữa hai trong số các từ không lập chỉ mục, với tần suất được hiển thị trong các nút ngoài của Hình 15; như vậy, có đúng $277$ từ nằm giữa "`PROBLEMS`" và "`SOLUTION`" theo thứ tự bảng chữ cái đã xuất hiện trong các tiêu đề của *JACM* trong giai đoạn 1954–1963.

Hình 15 hiển thị cây tối ưu thu được bằng Thuật toán K, với $n = 35$. Các giá trị tính được của $r[0, j]$ với $j = 1, 2, \ldots, 35$ là $(1, 1, 2, 3, 3, 3, 3, 8, 8, 8, 8, 8, 8, 11, 11, \ldots, 11, 21, 21, 21, 21, 21, 21)$; các giá trị của $r[i, 35]$ với $i = 0, 1, \ldots, 34$ là $(21, 21, \ldots, 21, 25, 25, 25, 25, 25, 25, 26, 26, 26, 30, 30, 30, 30, 30, 30, 30, 33, 33, 33, 35, 35)$.

Các "tần suất xen giữa" $q_j$ có ảnh hưởng đáng kể đến cấu trúc cây tối ưu; Hình 16(a) hiển thị cây tối ưu sẽ thu được khi đặt các $q_j$ bằng không. Tương tự, các tần suất nút trong $p_i$ cũng rất quan trọng; Hình 16(b) hiển thị cây tối ưu khi đặt các $p_i$ bằng không. Xét trên toàn bộ tập hợp tần suất, cây của Hình 15 chỉ đòi hỏi $4.15$ phép so sánh, tính trung bình, trong khi các cây của Hình 16 đòi hỏi lần lượt là $4.69$ và $4.55$.

<!-- [Vol. 3 | Book Page 441 | PDF Page 452] -->
<a id="page-441"></a>

![Hình 16. Các cây tìm kiếm nhị phân tối ưu dựa trên một nửa dữ liệu của Hình 15: (a) triệt tiêu các tần suất ngoài; (b) triệt tiêu các tần suất trong.](../../assets/vol3/fig_06_16_kwic_half_data_trees.png)

Vì Thuật toán K đòi hỏi thời gian và không gian tỷ lệ thuận với $n^2$, nó trở nên thiếu thực tế khi $n$ rất lớn. Tất nhiên chúng ta có thể không thực sự muốn sử dụng cây tìm kiếm nhị phân cho $n$ lớn, xét đến các kỹ thuật tìm kiếm khác sẽ được thảo luận ở phần sau của chương này; nhưng dù sao đi nữa hãy cứ giả sử rằng chúng ta muốn tìm một cây tối ưu hoặc gần tối ưu khi $n$ lớn.

Chúng ta đã thấy rằng ý tưởng chèn các khóa theo thứ tự tần suất giảm dần có xu hướng tạo ra một cây khá tốt, tính trung bình; nhưng nó cũng có thể rất tệ (xem bài tập 20), và thường không nằm thật gần mức tối ưu, bởi vì nó không hề sử dụng các trọng số $q_j$. Một cách tiếp cận khác là chọn nút gốc $k$ sao cho trọng số cây con lớn nhất thu được, $\max\bigl(w(0, k - 1), w(k, n)\bigr)$, càng nhỏ càng tốt. Cách tiếp cận này cũng có thể khá kém, bởi vì nó có thể chọn một nút có $p_k$ rất nhỏ làm gốc; tuy nhiên, Định lý M dưới đây chỉ ra rằng cây thu được sẽ không cách quá xa mức tối ưu.

<!-- [Vol. 3 | Book Page 442 | PDF Page 453] -->
<a id="page-442"></a>

![Hình 17. Dáng điệu của chi phí như một hàm theo nút gốc, k.](../../assets/vol3/fig_06_17_cost_vs_root.png)

Một thủ tục thỏa đáng hơn có thể thu được bằng cách kết hợp hai phương pháp này, như được đề xuất bởi W. A. Walker và C. C. Gotlieb [*Graph Theory and Computing* (Academic Press, 1972), 303–323]: Cố gắng cân bằng các trọng số bên trái và bên phải, nhưng sẵn sàng dịch chuyển nút gốc đi một vài bước sang trái hoặc sang phải để tìm một nút có $p_k$ tương đối lớn. Hình 17 cho thấy tại sao phương pháp này lại hợp lý: Nếu chúng ta vẽ đồ thị $c(0, k - 1) + c(k, n)$ như một hàm theo $k$, đối với dữ liệu KWIC của Hình 15, ta thấy rằng kết quả khá nhạy cảm với độ lớn của $p_k$.

Một phương pháp từ trên xuống (*top-down*) như thế này có thể được sử dụng cho $n$ lớn để chọn nút gốc rồi sau đó làm việc trên cây con bên trái và cây con bên phải. Khi đi xuống tới một cây con đủ nhỏ, chúng ta có thể áp dụng Thuật toán K. Phương pháp thu được mang lại những cây khá tốt (theo báo cáo là nằm trong khoảng $2$ hoặc $3$ phần trăm so với mức tối ưu), và nó chỉ đòi hỏi $O(n)$ đơn vị không gian, $O(n \log n)$ đơn vị thời gian. Thực tế, M. Fredman đã chỉ ra rằng chỉ cần $O(n)$ đơn vị thời gian là đủ, nếu sử dụng các cấu trúc dữ liệu thích hợp [*STOC* **7** (1975), 240–244]; xem K. Mehlhorn, *Data Structures and Algorithms* **1** (Springer, 1984), Mục 4.2.

**Cây tối ưu và entropy.** Chi phí nhỏ nhất có liên hệ mật thiết với một khái niệm toán học được gọi là *entropy*, do Claude Shannon giới thiệu trong công trình nền tảng của ông về lý thuyết thông tin [*Bell System Tech. J.* **27** (1948), 379–423, 623–656]. Nếu $p_1, p_2, \ldots, p_n$ là các xác suất với $p_1 + p_2 + \cdots + p_n = 1$, chúng ta định nghĩa entropy $H(p_1, p_2, \ldots, p_n)$ bằng công thức

$$H(p_1, p_2, \ldots, p_n) = \sum_{k=1}^n p_k \lg \frac{1}{p_k}. \tag{18}$$

Về mặt trực giác, nếu có $n$ biến cố khả dĩ và biến cố thứ $k$ xảy ra với xác suất $p_k$, chúng ta có thể hình dung rằng mình đã nhận được $\lg(1/p_k)$ bit thông tin khi biến cố thứ $k$

<!-- [Vol. 3 | Book Page 443 | PDF Page 454] -->
<a id="page-443"></a>

xảy ra. (Một biến cố có xác suất $\frac{1}{32}$ cung cấp $5$ bit thông tin, v.v.) Khi đó $H(p_1, p_2, \ldots, p_n)$ là số bit thông tin kỳ vọng trong một biến cố ngẫu nhiên. Nếu $p_k = 0$, chúng ta định nghĩa $p_k \lg(1/p_k) = 0$, bởi vì

$$\lim_{\epsilon \to 0+} \epsilon \lg \frac{1}{\epsilon} = \lim_{m \to \infty} \frac{1}{m}\lg m = 0.$$

Quy ước này cho phép chúng ta sử dụng $(18)$ khi một số xác suất bằng không.

Hàm số $x \lg(1/x)$ là hàm lõm (*concave*); tức là đạo hàm bậc hai của nó, $-1/(x \ln 2)$, mang dấu âm. Do đó giá trị lớn nhất của $H(p_1, p_2, \ldots, p_n)$ xảy ra khi $p_1 = p_2 = \cdots = p_n = 1/n$, cụ thể là

$$H\left(\frac{1}{n}, \frac{1}{n}, \ldots, \frac{1}{n}\right) = \lg n. \tag{19}$$

Tổng quát, nếu chúng ta cố định $p_1, \ldots, p_{n-k}$ nhưng cho phép các xác suất còn lại $p_{n-k+1}, \ldots, p_n$ biến thiên, ta có

$$\begin{aligned}
H(p_1, \ldots, p_{n-k}, p_{n-k+1}, \ldots, p_n) &\le H\left(p_1, \ldots, p_{n-k}, \frac{q}{k}, \ldots, \frac{q}{k}\right) \\
&= H(p_1, \ldots, p_{n-k}, q) + q \lg k, \tag{20} \\
H(p_1, \ldots, p_{n-k}, p_{n-k+1}, \ldots, p_n) &\ge H(p_1, \ldots, p_{n-k}, q, 0, \ldots, 0) \\
&= H(p_1, \ldots, p_{n-k}, q), \tag{21}
\end{aligned}$$

trong đó $q = 1 - (p_1 + \cdots + p_{n-k})$.

Xét bất kỳ một cây không-nhất-thiết-nhị-phân nào mà các xác suất đã được gán cho các lá của nó, chẳng hạn

![Cây ở công thức (22)](../../assets/vol3/fig_06_02_2_eq22_tree.png)

$$\tag{22}$$

Ở đây $p_k$ biểu thị xác suất để một thủ tục tìm kiếm kết thúc tại lá $\boxed{k}$. Khi đó việc rẽ nhánh tại mỗi nút trong (nút không phải lá) tương ứng với một phân phối xác suất cục bộ dựa trên tổng xác suất của các lá nằm bên dưới mỗi nhánh. Ví dụ, tại nút $\textcircled{$A$}$, nhánh thứ nhất, thứ hai, và thứ ba được đi theo với các xác suất tương ứng là

$$(p_1 + p_2 + p_3 + p_4,\ p_5,\ p_6 + p_7 + p_8 + p_9),$$

và tại nút $\textcircled{$B$}$ các xác suất là

$$(p_1, p_2, p_3 + p_4)/(p_1 + p_2 + p_3 + p_4).$$

<!-- [Vol. 3 | Book Page 444 | PDF Page 455] -->
<a id="page-444"></a>

Hãy nói rằng mỗi nút trong mang entropy của phân phối xác suất cục bộ của nó; như vậy

$$\begin{aligned}
H(A) &= (p_1 + p_2 + p_3 + p_4)\lg \frac{1}{p_1 + p_2 + p_3 + p_4} \\
&\quad + p_5 \lg \frac{1}{p_5} + (p_6 + p_7 + p_8 + p_9)\lg \frac{1}{p_6 + p_7 + p_8 + p_9}, \\
H(B) &= \frac{p_1}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_1} + \frac{p_2}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_2} \\
&\quad + \frac{p_3 + p_4}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_3 + p_4}, \\
H(C) &= \frac{p_2}{p_2}\lg \frac{p_2}{p_2}, \\
H(D) &= \frac{p_3}{p_3 + p_4}\lg \frac{p_3 + p_4}{p_3} + \frac{p_4}{p_3 + p_4}\lg \frac{p_3 + p_4}{p_4}, \\
H(E) &= \frac{p_6}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_6} + \frac{p_7}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_7} \\
&\quad + \frac{p_8}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_8} + \frac{p_9}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_9}.
\end{aligned}$$

**Bổ đề E.** *Tổng của $p(\alpha)H(\alpha)$ trên tất cả các nút trong $\alpha$ của một cây, trong đó $p(\alpha)$ là xác suất đi tới nút $\alpha$ và $H(\alpha)$ là entropy của $\alpha$, bằng với entropy của phân phối xác suất trên các lá.*

*Chứng minh.* Rất dễ thiết lập đồng nhất thức này bằng quy nạp từ dưới lên trên. Ví dụ, ta có

$$\begin{aligned}
H(A) + (p_1 + p_2 + p_3 + p_4)H(B) &+ p_2 H(C) + (p_3 + p_4)H(D) + (p_6 + p_7 + p_8 + p_9)H(E) \\
&= p_1 \lg \frac{1}{p_1} + p_2 \lg \frac{1}{p_2} + \cdots + p_9 \lg \frac{1}{p_9}
\end{aligned}$$

đối với các công thức ở trên; tất cả các số hạng chứa $\lg(p_1 + p_2 + p_3 + p_4)$, $\lg(p_3 + p_4)$, và $\lg(p_6 + p_7 + p_8 + p_9)$ đều triệt tiêu nhau. $\blacksquare$

Hệ quả của Bổ đề E là chúng ta có thể sử dụng entropy để thiết lập một cận dưới thuận tiện cho chi phí của bất kỳ cây nhị phân nào.

**Định lý B.** *Cho $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ là các trọng số không âm như trong Thuật toán K, được chuẩn hóa sao cho $p_1 + \cdots + p_n + q_0 + \cdots + q_n = 1$, và gọi $P = p_1 + \cdots + p_n$ là xác suất của một phép tìm kiếm thành công. Gọi*

$$H = H(p_1, \ldots, p_n, q_0, \ldots, q_n)$$

*là entropy của phân phối xác suất tương ứng, và gọi $C$ là chi phí nhỏ nhất, $(14)$. Khi đó nếu $H \ge 2P/e$ ta có*

$$C \ge H - P \lg \frac{eH}{2P}. \tag{23}$$

<!-- [Vol. 3 | Book Page 445 | PDF Page 456] -->
<a id="page-445"></a>

*Chứng minh.* Lấy một cây nhị phân có chi phí $C$ và gán các xác suất $q_k$ cho các lá của nó. Đồng thời thêm một nhánh giữa vào bên dưới mỗi nút trong, dẫn tới một lá mới có xác suất $p_k$. Khi đó $C = \sum p(\alpha)$, lấy tổng trên các nút trong $\alpha$ của cây tam phân thu được, và $H = \sum p(\alpha)H(\alpha)$ theo Bổ đề E.

Entropy $H(\alpha)$ tương ứng với một phân phối ba nhánh, trong đó một trong các xác suất là $p_j / p(\alpha)$ nếu $\alpha$ là nút trong $\textcircled{$j$}$. Bài tập 35 chứng minh rằng

$$H(p, q, r) \le p \lg x + 1 + \lg\left(1 + \frac{1}{2x}\right) \tag{24}$$

với mọi $x > 0$, bất cứ khi nào $p + q + r = 1$. Do đó ta có bất đẳng thức

$$H = \sum_\alpha p(\alpha)H(\alpha) \le \sum_{j=1}^n p_j \lg x + \left(1 + \lg\left(1 + \frac{1}{2x}\right)\right)C$$

với mọi $x$ dương. Chọn $2x = H/P$ giờ đây dẫn đến kết quả mong muốn, bởi vì

$$\begin{aligned}
C &\ge \frac{1}{1 + \lg(1 + P/H)}\left(H - P \lg \frac{H}{2P}\right) \\
&= \frac{1}{1 + \lg(1 + P/H)}(H + P \lg e) - \frac{P}{1 + \lg(1 + P/H)}\lg \frac{eH}{2P} \\
&\ge H - P \lg \frac{eH}{2P},
\end{aligned}$$

vì $\lg(1 + y) \le y \lg e$ với mọi $y > 0$. $\blacksquare$

Công thức $(23)$ không nhất thiết nghiệm đúng khi entropy cực kỳ thấp. Nhưng việc giới hạn ở những trường hợp mà $H \ge 2P/e$ không hề khắt khe, bởi vì giá trị của $H$ thường nằm gần $\lg n$; xem bài tập 37. Lưu ý rằng phép chứng minh thực ra không sử dụng thứ tự từ trái sang phải của các nút; cận dưới $(23)$ nghiệm đúng cho bất kỳ cây tìm kiếm nhị phân nào có các xác suất nút trong $p_j$ và các xác suất nút ngoài $q_k$ theo bất kỳ thứ tự nào.

Các tính toán entropy cũng mang lại một cận trên không quá xa $(23)$, ngay cả khi chúng ta tuân thủ chặt chẽ thứ tự từ trái sang phải:

**Định lý M.** *Dưới các giả định của Định lý B, ta cũng có*

$$C < H + 2 - P. \tag{25}$$

*Chứng minh.* Lập $n + 1$ tổng $s_0 = \frac{1}{2}q_0$, $s_1 = q_0 + p_1 + \frac{1}{2}q_1$, $s_2 = q_0 + p_1 + q_1 + p_2 + \frac{1}{2}q_2$, $\ldots$, $s_n = q_0 + p_1 + \cdots + q_{n-1} + p_n + \frac{1}{2}q_n$; chúng ta có thể giả sử rằng $s_0 < s_1 < \cdots < s_n$ (xem bài tập 38). Biểu diễn mỗi $s_k$ dưới dạng một phân số nhị phân, viết $s_n = (.111\ldots)_2$ nếu $s_n = 1$. Sau đó gọi xâu $\sigma_k$ là các bit đầu của $s_k$, chỉ giữ lại vừa đủ số bit để phân biệt $s_k$ với $s_j$ với mọi $j \ne k$. Ví dụ, ta có thể có $n = 3$ và

$$\begin{aligned}
s_0 &= (.0000001)_2 & \qquad \sigma_0 &= 00000 \\
s_1 &= (.0000101)_2 & \qquad \sigma_1 &= 00001 \\
s_2 &= (.0001011)_2 & \qquad \sigma_2 &= 0001 \\
s_3 &= (.1100000)_2 & \qquad \sigma_3 &= 1
\end{aligned}$$

<!-- [Vol. 3 | Book Page 446 | PDF Page 457] -->
<a id="page-446"></a>

Xây dựng một cây nhị phân có $n + 1$ lá, sao cho $\sigma_k$ tương ứng với đường đi từ gốc tới $\boxed{k}$ với $0 \le k \le n$, trong đó `$0$' biểu thị nhánh trái và `$1$' biểu thị nhánh phải. Đồng thời, nếu $\sigma_{k-1}$ có dạng $\alpha_k 0 \beta_k$ và $\sigma_k$ có dạng $\alpha_k 1 \gamma_k$ với $\alpha_k$, $\beta_k$, và $\gamma_k$ nào đó, hãy cho nút trong $\textcircled{$k$}$ tương ứng với đường đi $\alpha_k$. Như vậy chúng ta sẽ có

![Cây nhị phân của Định lý M](../../assets/vol3/fig_06_02_2_thm_m_tree.png)

trong ví dụ trên. Có thể vẫn còn một số nút trong chưa được đặt tên; hãy thay thế mỗi nút đó bằng nút con duy nhất của nó. Chi phí của cây thu được nhiều nhất là $\sum_{k=1}^n p_k(|\alpha_k| + 1) + \sum_{k=0}^n q_k|\sigma_k|$.

Ta có

$$p_k \le \tfrac{1}{2}q_{k-1} + p_k + \tfrac{1}{2}q_k = s_k - s_{k-1} \le 2^{-|\alpha_k|}, \tag{26}$$

bởi vì $s_k \le (.\alpha_k)_2 + 2^{-|\alpha_k|}$ và $s_{k-1} \ge (.\alpha_k)_2$. Hơn nữa, nếu $q_k \ge 2^{-t}$ ta có $s_k \ge s_{k-1} + 2^{-t-1}$ và $s_{k+1} \ge s_k + 2^{-t-1}$, do đó $|\sigma_k| \le t + 1$. Từ đó suy ra $q_k < 2^{-|\sigma_k|+2}$, và chúng ta đã xây dựng được một cây nhị phân có chi phí

$$\begin{aligned}
\le \sum_{k=1}^n p_k(1 + |\alpha_k|) + \sum_{k=0}^n q_k|\sigma_k| &\le \sum_{k=1}^n p_k\left(1 + \lg \frac{1}{p_k}\right) + \sum_{k=0}^n q_k\left(2 + \lg \frac{1}{q_k}\right) \\
&= P + 2(1 - P) + H = H + 2 - P. \quad \blacksquare
\end{aligned}$$

Trong ứng dụng lập chỉ mục KWIC của Hình 15, ta có $P = 1304/3288 \approx 0.39659$, và $H(p_1, \ldots, p_{35}, q_0, \ldots, q_{35}) \approx 5.00635$. Do đó Định lý B cho chúng ta biết rằng $C \ge 3.3800$, và Định lý M cho chúng ta biết rằng $C < 6.6098$.

**\*Thuật toán Garsia–Wachs.** Một sự cải tiến đáng kinh ngạc đối với Thuật toán K có thể thực hiện được trong trường hợp đặc biệt khi $p_1 = \cdots = p_n = 0$. Trường hợp này, trong đó chỉ có các xác suất lá $(q_0, q_1, \ldots, q_n)$ là có liên quan, đặc biệt quan trọng vì nó phát sinh trong một số ứng dụng có ý nghĩa lớn. Do đó trong phần còn lại của mục này chúng ta hãy giả sử rằng các xác suất $p_j$ đều bằng không. Lưu ý rằng các Định lý B và M rút gọn về các bất đẳng thức

$$H(q_0, q_1, \ldots, q_n) \le C(q_0, q_1, \ldots, q_n) < H(q_0, q_1, \ldots, q_n) + 2 \tag{27}$$

trong trường hợp này; và hàm chi phí $(14)$ đơn giản hóa thành

$$C = \sum_{k=0}^n q_k l_k, \qquad l_k = \text{mức của }\boxed{k}. \tag{28}$$

Tính chất then chốt giúp cho một thuật toán đơn giản hơn trở nên khả thi là nhận xét sau đây:

<!-- [Vol. 3 | Book Page 447 | PDF Page 458] -->
<a id="page-447"></a>

**Bổ đề W.** *Nếu $q_{k-1} > q_{k+1}$ thì $l_k \le l_{k+1}$ trong mọi cây tối ưu. Nếu $q_{k-1} = q_{k+1}$ thì $l_k \le l_{k+1}$ trong một cây tối ưu nào đó.*

*Chứng minh.* Giả sử $q_{k-1} \ge q_{k+1}$ và xét một cây trong đó $l_k > l_{k+1}$. Khi đó $\boxed{k}$ phải là một nút con phải, và nút anh em bên trái $L$ của nó là một cây con có chi phí $c \ge q_{k-1}$. Thay thế nút cha của $\boxed{k}$ bằng $L$; thay thế $\boxed{k{+}1}$ bằng một nút có hai con là $\boxed{k}$ và $\boxed{k{+}1}$. Phép biến đổi này làm thay đổi tổng chi phí một lượng là $-c - q_k(l_k - l_{k+1} - 1) + q_{k+1} \le q_{k+1} - q_{k-1}$. Vì vậy cây đã cho không phải là tối ưu nếu $q_{k-1} > q_{k+1}$, và nó đã được biến đổi thành một cây tối ưu khác nếu $q_{k-1} = q_{k+1}$. Trong trường hợp sau, một dãy các phép biến đổi như vậy sẽ làm cho $l_k \le l_{k+1}$. $\blacksquare$

Một phân tích sâu hơn về cấu trúc cho chúng ta biết thêm rất nhiều điều.

**Bổ đề X.** *Giả sử $j$ và $k$ là hai chỉ số sao cho $j < k$ và ta có*
- i) $q_{i-1} > q_{i+1}$ *với $1 \le i < k$;*
- ii) $q_{k-1} \le q_{k+1}$;
- iii) $q_i < q_{k-1} + q_k$ *với $j \le i < k - 1$; và*
- iv) $q_{j-1} \ge q_{k-1} + q_k$.

*Khi đó tồn tại một cây tối ưu trong đó $l_{k-1} = l_k$ và hoặc*
- a) $l_j = l_k - 1$, *hoặc*
- b) $l_j = l_k$ *và $\boxed{j}$ là một nút con trái.*

*Chứng minh.* Bằng cách đảo ngược trái và phải trong Bổ đề W, ta thấy rằng (ii) kéo theo sự tồn tại của một cây tối ưu trong đó $l_{k-1} \ge l_k$. Nhưng Bổ đề W và (i) cũng kéo theo rằng $l_1 \le l_2 \le \cdots \le l_k$. Do đó $l_{k-1} = l_k$.

Giả sử $l_s < l_k - 1 \le l_{s+1}$ với $s$ nào đó thỏa mãn $j \le s < k$. Gọi $t$ là chỉ số nhỏ nhất $< k$ sao cho $l_t = l_k$. Khi đó $l_{s+1} = \cdots = l_{t-1} = l_k - 1$, và $\boxed{s{+}1}$ là một nút con trái; do đó $t - s$ là số lẻ, và nút $\boxed{i}$ là nút con trái với $i = s + 1, s + 3, \ldots, t$. Thay thế nút cha của $\boxed{t}$ bằng $\boxed{t{+}1}$; thay thế $\boxed{i}$ bằng $\boxed{i{+}1}$ với $s < i < t$; và thay thế nút ngoài $\boxed{s}$ bằng một nút trong có hai con là $\boxed{s}$ và $\boxed{s{+}1}$. Phép biến đổi này làm thay đổi chi phí một lượng $\le q_s - q_t - q_{t+1} \le q_s - q_{k-1} - q_k$, nên nó là một sự cải thiện nếu $q_s < q_{k-1} + q_k$. Do đó, theo (iii), $l_j \ge l_k - 1$.

Chúng ta vẫn chưa sử dụng giả thiết (iv). Nếu $l_j = l_k$ và $\boxed{j}$ không phải là nút con trái, thì $\boxed{j}$ phải là nút anh em bên phải của $\boxed{j{+}1}$. Thay thế nút cha của chúng bằng $\boxed{j{+}1}$; sau đó thay thế lá $\boxed{i}$ bằng $\boxed{i{+}1}$ với $j < i < k$; và thay thế nút ngoài $\boxed{k}$ bằng một nút trong có hai con là $\boxed{k{+}1}$ và $\boxed{k}$. Phép biến đổi này làm thay đổi chi phí một lượng $-q_{j-1} + q_{k-1} + q_k \le 0$, nên chúng ta thu được một cây tối ưu thỏa mãn (b). $\blacksquare$

**Bổ đề Y.** *Cho $j$ và $k$ như trong Bổ đề X, và xét các xác suất đã sửa đổi $(q'_0, \ldots, q'_{n-1}) = (q_0, \ldots, q_{j-1}, q_{k-1} + q_k, q_j, \ldots, q_{k-2}, q_{k+1}, \ldots, q_n)$ thu được bằng cách loại bỏ $q_{k-1}$ và $q_k$ rồi chèn $q_{k-1} + q_k$ vào sau $q_{j-1}$. Khi đó*

$$C(q'_0, \ldots, q'_{n-1}) \le (q_{k-1} + q_k) + C(q_0, \ldots, q_n). \tag{29}$$

*Chứng minh.* Chỉ cần chỉ ra rằng bất kỳ cây tối ưu nào cho $(q_0, \ldots, q_n)$ cũng có thể được biến đổi thành một cây có cùng chi phí trong đó $\boxed{k{-}1}$ và $\boxed{k}$ là hai anh em ruột và các lá xuất hiện theo thứ tự hoán vị

$$\boxed{0}\quad\boxed{j{-}1}\quad\boxed{k{-}1}\quad\boxed{k}\quad\boxed{j}\quad\ldots\quad\boxed{k{-}2}\quad\boxed{k{+}1}\quad\ldots\quad\boxed{n}. \tag{30}$$

<!-- [Vol. 3 | Book Page 448 | PDF Page 459] -->
<a id="page-448"></a>

![Hình 18. Thuật toán Garsia-Wachs áp dụng cho dữ liệu tần suất chữ cái: Pha 1 và 2.](../../assets/vol3/fig_06_18_garsia_wachs_phases_1_2.png)

<!-- [Vol. 3 | Book Page 449 | PDF Page 460] -->
<a id="page-449"></a>

Chúng ta bắt đầu với cây được xây dựng trong Bổ đề X. Nếu nó thuộc loại (b), ta chỉ việc đổi tên các lá, trượt $\boxed{k{-}1}$ và $\boxed{k}$ sang trái $k - 1 - j$ vị trí. Nếu nó thuộc loại (a), giả sử $l_{s-1} = l_k - 1$ và $l_s = l_k$; ta tiến hành như sau: Đầu tiên trượt $\boxed{k{-}1}$ và $\boxed{k}$ sang trái $k - 1 - s$ vị trí; sau đó thay thế nút cha (mới) của chúng bằng $\boxed{k{-}2}$; cuối cùng thay thế $\boxed{j}$ bằng một nút có hai con là $\boxed{k{-}1}$ và $\boxed{k}$, và thay thế nút $\boxed{i}$ bằng $\boxed{i{-}1}$ với $j < i < k - 1$. $\blacksquare$

**Bổ đề Z.** *Dưới các giả thiết của Bổ đề Y, dấu bằng xảy ra trong $(29)$.*

*Chứng minh.* Mọi cây cho $(q'_0, \ldots, q'_{n-1})$ đều tương ứng với một cây có các lá $(30)$ trong đó hai nút lá lệch thứ tự $\boxed{k{-}1}$ và $\boxed{k}$ là hai anh em ruột. Gọi nút trong $\textcircled{$x$}$ là nút cha của chúng. Chúng ta muốn chỉ ra rằng bất kỳ cây tối ưu nào thuộc loại đó cũng có thể được chuyển đổi thành một cây có cùng chi phí trong đó các lá xuất hiện theo thứ tự thông thường $\boxed{0}\ \ldots\ \boxed{n}$.

Không có gì cần chứng minh nếu $j = k - 1$. Ngược lại, ta có $q'_{i-1} > q'_{i+1}$ với $j \le i < k - 1$, bởi vì $q_{j-1} \ge q_{k-1} + q_k > q_j$. Do đó theo Bổ đề W ta có $l_x \le l_j \le \cdots \le l_{k-2}$, trong đó $l_x$ là mức của $\textcircled{$x$}$ và $l_i$ là mức của $\boxed{i}$ với $j \le i < k - 1$. Nếu $l_x = l_{k-2}$, chúng ta chỉ việc trượt nút $\textcircled{$x$}$ sang phải, thay thế dãy $\textcircled{$x$}\ \boxed{j}\ \ldots\ \boxed{k{-}2}$ bằng $\boxed{j}\ \ldots\ \boxed{k{-}2}\ \textcircled{$x$}$; thao tác này sắp thẳng lại các lá như mong muốn.

Ngược lại, giả sử $l_s = l_x$ và $l_{s+1} > l_x$. Đầu tiên chúng ta thay thế $\textcircled{$x$}\ \boxed{j}\ \ldots\ \boxed{s}$ bằng $\boxed{j}\ \ldots\ \boxed{s}\ \textcircled{$x$}$; điều này làm cho $l \le l_{s+1} \le \cdots \le l_{k-2}$, trong đó $l = l_x + 1$ là mức chung của hai nút $\boxed{k{-}1}$ và $\boxed{k}$. Cuối cùng thay thế các nút

$$\boxed{k{-}1}\quad\boxed{k}\quad\boxed{s{+}1}\quad\ldots\quad\boxed{k{-}2}$$

bằng dãy dịch vòng

$$\boxed{s{+}1}\quad\ldots\quad\boxed{k{-}2}\quad\boxed{k{-}1}\quad\boxed{k}.$$

Bài tập 40 chứng minh rằng thao tác này làm giảm chi phí, trừ phi $l_{k-2} = l$. Nhưng chi phí không thể giảm, do Bổ đề Y. Do đó $l_{k-2} = l$, và phép chứng minh hoàn tất. $\blacksquare$

Các bổ đề này chỉ ra rằng bài toán cho $n + 1$ trọng số $q_0, q_1, \ldots, q_n$ có thể được quy về bài toán $n$ trọng số: Đầu tiên chúng ta tìm chỉ số $k$ nhỏ nhất thỏa mãn $q_{k-1} \le q_{k+1}$; sau đó tìm chỉ số $j < k$ lớn nhất thỏa mãn $q_{j-1} \ge q_{k-1} + q_k$; rồi loại bỏ $q_{k-1}$ và $q_k$ khỏi danh sách, và chèn tổng $q_{k-1} + q_k$ vào ngay sau $q_{j-1}$. Trong các trường hợp đặc biệt $j = 0$ hoặc $k = n$, các phép chứng minh chỉ ra rằng chúng ta nên tiến hành như thể có các trọng số vô hạn $q_{-1}$ và $q_{n+1}$ hiện diện ở bên trái và bên phải. Các phép chứng minh cũng chỉ ra rằng bất kỳ cây tối ưu $T'$ nào thu được từ các trọng số mới $(q'_0, \ldots, q'_{n-1})$ đều có thể được sắp xếp lại thành một cây $T$ có các trọng số ban đầu $(q_0, \ldots, q_n)$ theo đúng thứ tự từ trái sang phải; hơn nữa, mỗi trọng số sẽ xuất hiện ở cùng một mức trong cả $T$ lẫn $T'$.

Ví dụ, Hình 18 minh họa cách dựng này khi các trọng số $q_k$ là tần suất tương đối của các ký tự $\textvisiblespace, \texttt{A}, \texttt{B}, \ldots, \texttt{Z}$ trong văn bản tiếng Anh. Một vài trọng số đầu tiên là

$$186,\ 64,\ 13,\ 22,\ 32,\ 103,\ \ldots$$

<!-- [Vol. 3 | Book Page 450 | PDF Page 461] -->
<a id="page-450"></a>

![Hình 19. Thuật toán Garsia-Wachs áp dụng cho dữ liệu tần suất chữ cái: Pha 3.](../../assets/vol3/fig_06_19_garsia_wachs_phase_3.png)

<!-- [Vol. 3 | Book Page 451 | PDF Page 462] -->
<a id="page-451"></a>

và ta có $186 > 13$, $64 > 22$, $13 \le 32$; do đó chúng ta thay thế "$13, 22$" bằng $35$. Trong dãy mới

$$186,\ 64,\ 35,\ 32,\ 103,\ \ldots$$

chúng ta thay thế "$35, 32$" bằng $67$ và trượt $67$ sang bên trái của $64$, thu được

$$186,\ 67,\ 64,\ 103,\ \ldots\,.$$

Sau đó "$67, 64$" trở thành $131$, và chúng ta bắt đầu xem xét các trọng số đứng sau $103$. Sau khi $27$ trọng số ban đầu đã được gộp thành một trọng số duy nhất $1000$, lịch sử của các bước gộp liên tiếp sẽ xác định một cây nhị phân có độ dài đường đi có trọng số chính là lời giải cho bài toán ban đầu.

Nhưng các lá của cây trong Hình 18 hoàn toàn không nằm theo đúng thứ tự, bởi vì chúng bị rối tung lên khi chúng ta trượt $q_{k-1} + q_k$ sang trái (xem bài tập 41). Dù vậy, chứng minh của Bổ đề Z đảm bảo rằng tồn tại một cây có các lá nằm đúng thứ tự và ở trên đúng cùng các mức như trong cây bị rối đó. Cây đã được gỡ rối này, Hình 19, do đó là tối ưu; nó chính là cây nhị phân đầu ra của thuật toán Garsia–Wachs.

**Thuật toán G** (*Thuật toán Garsia–Wachs cho cây nhị phân tối ưu*). Cho một dãy các trọng số không âm $w_0, w_1, \ldots, w_n$, thuật toán này xây dựng một cây nhị phân có $n$ nút trong sao cho $\sum_{k=0}^n w_k l_k$ đạt cực tiểu, trong đó $l_k$ là khoảng cách từ nút ngoài $\boxed{k}$ tới nút gốc. Nó sử dụng một mảng gồm $2n + 2$ nút có địa chỉ là $\text{X}_k$ với $0 \le k \le 2n + 1$; mỗi nút có bốn trường được gọi là `WT`, `LLINK`, `RLINK`, và `LEVEL`. Các lá của cây được xây dựng sẽ là các nút $\text{X}_0 \ldots \text{X}_n$; các nút trong sẽ là $\text{X}_{n+1} \ldots \text{X}_{2n}$; nút gốc sẽ là $\text{X}_{2n}$; và $\text{X}_{2n+1}$ được dùng làm một lính canh tạm thời. Thuật toán cũng duy trì một mảng làm việc gồm các con trỏ $\text{P}_0, \text{P}_1, \ldots, \text{P}_t$, trong đó $t \le n + 1$.

- **G1.** [Bắt đầu pha 1.] Đặt $\text{WT}(\text{X}_k) \leftarrow w_k$ và $\text{LLINK}(\text{X}_k) \leftarrow \text{RLINK}(\text{X}_k) \leftarrow \Lambda$ với $0 \le k \le n$. Đồng thời đặt $\text{P}_0 \leftarrow \text{X}_{2n+1}$, $\text{WT}(\text{P}_0) \leftarrow \infty$, $\text{P}_1 \leftarrow \text{X}_0$, $t \leftarrow 1$, $m \leftarrow n$. Sau đó thực hiện bước G2 với $j = 1, 2, \ldots, n$, rồi chuyển sang G3.
- **G2.** [Hấp thụ $w_j$.] (Tại thời điểm này ta có điều kiện cơ bản

$$\text{WT}(\text{P}_{i-1}) > \text{WT}(\text{P}_{i+1}) \qquad \text{với } 1 \le i < t; \tag{31}$$

nói cách khác, các trọng số trong mảng làm việc là "2-giảm dần" (*2-descending*).) Thực hiện Chương trình con C dưới đây, không hoặc nhiều lần, cho đến khi $\text{WT}(\text{P}_{t-1}) > w_j$. Sau đó đặt $t \leftarrow t + 1$ và $\text{P}_t \leftarrow \text{X}_j$.
- **G3.** [Kết thúc pha 1.] Thực hiện Chương trình con C không hoặc nhiều lần, cho đến khi $t = 1$.
- **G4.** [Thực hiện pha 2.] (Bây giờ $\text{P}_1 = \text{X}_{2n}$ là gốc của một cây nhị phân, và $\text{WT}(\text{P}_1) = w_0 + \cdots + w_n$.) Đặt $l_k$ bằng khoảng cách từ nút $\text{X}_k$ tới nút $\text{P}_1$, với $0 \le k \le n$. (Xem bài tập 43. Một ví dụ được hiển thị trong Hình 18, nơi các số hiệu mức xuất hiện ở bên phải mỗi nút.)
- **G5.** [Thực hiện pha 3.] Bằng cách thay đổi các liên kết của $\text{X}_{n+1}, \ldots, \text{X}_{2n}$, hãy xây dựng một cây nhị phân mới có cùng các số hiệu mức $l_k$, nhưng với các nút lá theo thứ tự đối xứng $\text{X}_0, \ldots, \text{X}_n$. (Xem bài tập 44; một ví dụ xuất hiện trong Hình 19.) $\blacksquare$

<!-- [Vol. 3 | Book Page 452 | PDF Page 463] -->
<a id="page-452"></a>

**Chương trình con C** (*Tổ hợp — Combination*). Chương trình con này là trái tim của thuật toán Garsia–Wachs. Nó gộp hai trọng số lại, dịch chuyển chúng sang trái một cách thích hợp, và duy trì điều kiện 2-giảm dần $(31)$.

- **C1.** [Khởi tạo.] Đặt $k \leftarrow t$.
- **C2.** [Tạo một nút mới.] (Tại thời điểm này ta có $k \ge 2$.) Đặt $m \leftarrow m + 1$, $\text{LLINK}(\text{X}_m) \leftarrow \text{P}_{k-1}$, $\text{RLINK}(\text{X}_m) \leftarrow \text{P}_k$, $\text{WT}(\text{X}_m) \leftarrow \text{WT}(\text{P}_{k-1}) + \text{WT}(\text{P}_k)$.
- **C3.** [Dịch các nút đứng sau sang trái.] Đặt $t \leftarrow t - 1$, sau đó đặt $\text{P}_{j+1} \leftarrow \text{P}_j$ với $k \le j \le t$.
- **C4.** [Dịch các nút đứng trước sang phải.] Đặt $j \leftarrow k - 2$; sau đó chừng nào $\text{WT}(\text{P}_j) < \text{WT}(\text{X}_m)$ thì đặt $\text{P}_{j+1} \leftarrow \text{P}_j$ và $j \leftarrow j - 1$.
- **C5.** [Chèn nút mới.] Đặt $\text{P}_{j+1} \leftarrow \text{X}_m$.
- **C6.** [Xong chưa?] Nếu $j > 0$ và $\text{WT}(\text{P}_{j-1}) \le \text{WT}(\text{X}_m)$, đặt $k \leftarrow j$ và quay lại C2. $\blacksquare$

Như đã phát biểu, Chương trình con C có thể cần $\Omega(n)$ bước để tạo và chèn một nút mới, bởi vì nó sử dụng bộ nhớ tuần tự thay vì danh sách liên kết. Do đó tổng thời gian chạy của Thuật toán G có thể là $\Omega(n^2)$. Nhưng những cấu trúc dữ liệu tinh vi hơn có thể được sử dụng để đảm bảo rằng pha 1 sẽ đòi hỏi nhiều nhất là $O(n \log n)$ bước (xem bài tập 45). Pha 2 và pha 3 chỉ cần $O(n)$ bước.

Kleitman và Saks [*SIAM J. Algeb. Discr. Methods* **2** (1981), 142–146] đã chứng minh rằng độ dài đường đi có trọng số tối ưu không bao giờ vượt quá giá trị của độ dài đường đi có trọng số tối ưu xảy ra khi các $q$ được sắp xếp lại theo "thứ tự răng cưa" (*sawtooth order*):

$$q_0 \le q_2 \le q_4 \le \cdots \le q_{2\lfloor n/2\rfloor} \le q_{2\lceil n/2\rceil - 1} \le \cdots \le q_3 \le q_1\,. \tag{32}$$

(Đây là đảo ngược của thứ tự ống đàn đại phong cầm được thảo luận ở bài tập 6.1–18.) Trong trường hợp sau này, thuật toán Garsia–Wachs về cơ bản rút gọn về thuật toán của Huffman trên các trọng số $q_0 + q_1, q_2 + q_3, \ldots$, bởi vì các trọng số trong mảng làm việc thực sự sẽ là không tăng (chứ không chỉ đơn thuần là "2-giảm dần" như trong $(31)$). Do đó chúng ta có thể cải thiện cận trên của Định lý M mà không cần biết thứ tự của các trọng số.

Cây nhị phân tối ưu trong Hình 19 có một ứng dụng quan trọng cho lý thuyết mã hóa cũng như cho tìm kiếm: Sử dụng $0$ để đại diện cho nhánh trái trong cây và $1$ để đại diện cho nhánh phải, chúng ta thu được các từ mã có độ dài biến thiên sau đây:

$$\begin{array}{l@{\ \ }l@{\qquad\qquad}l@{\ \ }l@{\qquad\qquad}l@{\ \ }l}
\textvisiblespace & \texttt{00} & \texttt{I} & \texttt{1000} & \texttt{R} & \texttt{11001} \\
\texttt{A} & \texttt{0100} & \texttt{J} & \texttt{1001000} & \texttt{S} & \texttt{1101} \\
\texttt{B} & \texttt{010100} & \texttt{K} & \texttt{1001001} & \texttt{T} & \texttt{1110} \\
\texttt{C} & \texttt{010101} & \texttt{L} & \texttt{100101} & \texttt{U} & \texttt{111100} \\
\texttt{D} & \texttt{01011} & \texttt{M} & \texttt{10011} & \texttt{V} & \texttt{111101} \\
\texttt{E} & \texttt{0110} & \texttt{N} & \texttt{1010} & \texttt{W} & \texttt{111110} \\
\texttt{F} & \texttt{011100} & \texttt{O} & \texttt{1011} & \texttt{X} & \texttt{11111100} \\
\texttt{G} & \texttt{011101} & \texttt{P} & \texttt{110000} & \texttt{Y} & \texttt{11111101} \\
\texttt{H} & \texttt{01111} & \texttt{Q} & \texttt{110001} & \texttt{Z} & \texttt{1111111}
\end{array} \tag{33}$$

<!-- [Vol. 3 | Book Page 453 | PDF Page 464] -->
<a id="page-453"></a>

Như vậy một thông điệp như "`RIGHT ON`" sẽ được mã hóa bởi xâu

$$\texttt{1100110000111010111111100010111010}.$$

Việc giải mã từ trái sang phải rất dễ dàng, bất chấp độ dài biến thiên của các từ mã, bởi vì cấu trúc cây cho chúng ta biết khi nào một từ mã kết thúc và một từ mã khác bắt đầu. Phương pháp mã hóa này bảo toàn thứ tự bảng chữ cái của các thông điệp, và nó sử dụng trung bình khoảng $4.2$ bit cho mỗi chữ cái. Như vậy bộ mã này có thể được sử dụng để nén các tệp dữ liệu mà không phá hủy thứ tự từ điển của thông tin chữ cái. (Con số $4.2$ bit mỗi chữ cái là nhỏ nhất trên tất cả các bộ mã cây nhị phân, mặc dù nó có thể được giảm xuống $4.1$ bit mỗi chữ cái nếu chúng ta bỏ qua ràng buộc thứ tự bảng chữ cái. Có thể đạt được mức giảm thêm nữa, đồng thời vẫn bảo toàn thứ tự bảng chữ cái, nếu mã hóa các cặp chữ cái thay vì từng chữ cái đơn lẻ.)

**Lịch sử và thư mục.** Các phương pháp tìm kiếm trên cây của mục này đã được khám phá độc lập bởi nhiều người trong suốt thập niên 1950. Trong một bản ghi nhớ chưa xuất bản đề ngày tháng 8 năm 1952, A. I. Dumey đã mô tả một dạng sơ khai của phép chèn cây theo cách sau đây:

> Hãy xét một trống từ có $2^n$ ô lưu trữ mục tin trong đó, mỗi ô có một địa chỉ nhị phân.
> Hãy làm theo chương trình này:
> 1. Đọc vào mục đầu tiên và lưu nó vào địa chỉ $2^{n-1}$, tức là tại vị trí lưu trữ chính giữa.
> 2. Đọc vào mục tiếp theo. So sánh nó với mục đầu tiên.
> 3. Nếu nó lớn hơn, hãy đặt nó vào địa chỉ $2^{n-1} + 2^{n-2}$. Nếu nó nhỏ hơn, hãy đặt nó tại $2^{n-2}$. $\ldots$

Một dạng sớm khác của phép chèn cây đã được giới thiệu bởi D. J. Wheeler, người thực tế đã cho phép rẽ nhánh nhiều chiều tương tự như những gì chúng ta sẽ thảo luận ở Mục 6.2.4; và một kỹ thuật chèn cây nhị phân đã được nghĩ ra bởi C. M. Berners-Lee [xem *Comp. J.* **2** (1959), 5].

Những mô tả được công bố đầu tiên về phép chèn cây là của P. F. Windley [*Comp. J.* **3** (1960), 84–88], A. D. Booth và A. J. T. Colin [*Information and Control* **3** (1960), 327–334], và Thomas N. Hibbard [*JACM* **9** (1962), 13–28]. Mỗi tác giả trong số này dường như đã phát triển phương pháp một cách độc lập với những người khác, và mỗi bài báo đều suy ra số phép so sánh trung bình $(6)$ theo một cách khác nhau. Từng tác giả riêng lẻ cũng tiếp tục khảo sát các khía cạnh khác nhau của thuật toán: Windley đưa ra một cuộc thảo luận chi tiết về sắp xếp bằng chèn cây; Booth và Colin thảo luận hiệu quả của việc tiền xử lý bằng cách làm cho $2^n - 1$ phần tử đầu tiên tạo thành một cây cân bằng hoàn hảo (xem bài tập 4); Hibbard giới thiệu ý tưởng về phép xóa và chỉ ra mối liên hệ giữa phân tích của phép chèn cây và phân tích của quicksort.

Ý tưởng về các cây tìm kiếm nhị phân *tối ưu* lần đầu tiên được phát triển cho trường hợp đặc biệt $p_1 = \cdots = p_n = 0$, trong bối cảnh các phép mã hóa nhị phân theo bảng chữ cái như $(33)$. Một bài báo rất thú vị của E. N. Gilbert và E. F. Moore [*Bell System Tech. J.* **38** (1959), 933–968] đã thảo luận bài toán này cùng mối liên hệ của nó với các

<!-- [Vol. 3 | Book Page 454 | PDF Page 465] -->
<a id="page-454"></a>

bài toán mã hóa khác. Gilbert và Moore đã chứng minh Định lý M trong trường hợp đặc biệt $P = 0$, và nhận xét rằng một cây tối ưu có thể được xây dựng trong $O(n^3)$ bước, sử dụng một phương pháp giống như Thuật toán K nhưng không tận dụng hệ thức đơn điệu $(17)$. K. E. Iverson [*A Programming Language* (Wiley, 1962), 142–144] đã độc lập xem xét trường hợp *kia*, khi tất cả các $q$ đều bằng không. Ông gợi ý rằng một cây tối ưu sẽ thu được nếu chọn nút gốc sao cho cân bằng xác suất của cây con trái và cây con phải nhiều nhất có thể; đáng tiếc là chúng ta đã thấy rằng ý tưởng này không hoạt động. D. E. Knuth [*Acta Informatica* **1** (1971), 14–25, 270] sau đó đã xem xét trường hợp các trọng số $p$ và $q$ tổng quát và chứng minh rằng thuật toán có thể được rút gọn xuống $O(n^2)$ bước; ông cũng trình bày một ví dụ từ một ứng dụng trình biên dịch, nơi các khóa trong cây là các "từ dành riêng" (*reserved words*) trong một ngôn ngữ kiểu ALGOL. T. C. Hu đã nghiên cứu thuật toán của riêng ông cho trường hợp $p_j = 0$ trong nhiều năm; một chứng minh chặt chẽ cho tính đúng đắn của thuật toán đó rất khó tìm ra do sự phức tạp của bài toán, nhưng cuối cùng ông đã thu được một phép chứng minh chung với A. C. Tucker [*SIAM J. Applied Math.* **21** (1971), 514–532]. Những sự đơn giản hóa dẫn đến Thuật toán G đã được tìm ra vài năm sau đó bởi A. M. Garsia và M. L. Wachs, *SICOMP* **6** (1977), 622–642, mặc dù chứng minh của họ vẫn còn khá phức tạp. Các Bổ đề W, X, Y, và Z ở trên là của J. H. Kingston, *J. Algorithms* **9** (1988), 129–136. Xem thêm bài báo của Hu, Kleitman, và Tamaki, *SIAM J. Applied Math.* **37** (1979), 246–256, để biết một chứng minh sơ cấp của thuật toán Hu–Tucker và một số sự tổng quát hóa cho các hàm chi phí khác.

Định lý B là của Paul J. Bayer, báo cáo MIT/LCS/TM-69 (Mass. Inst. of Tech., 1975), người cũng đã chứng minh một dạng hơi yếu hơn của Định lý M. Dạng mạnh hơn ở trên là của K. Mehlhorn, *SICOMP* **6** (1977), 235–239.

### BÀI TẬP

**1.** $[15]$ Thuật toán T mới chỉ được phát biểu cho các cây khác rỗng. Cần thực hiện những thay đổi gì để nó hoạt động đúng đắn cho cả cây rỗng?

**2.** $[20]$ Sửa đổi Thuật toán T để nó làm việc được với các cây *xâu chỉ phải* (*right-threaded trees*). (Xem Mục 2.3.1; việc duyệt theo thứ tự đối xứng dễ dàng hơn trên những cây như vậy.)

► **3.** $[20]$ Trong Mục 6.1 chúng ta đã thấy rằng một thay đổi nhỏ đối với thuật toán tìm kiếm tuần tự 6.1S đã làm cho nó nhanh hơn (Thuật toán 6.1Q). Liệu một mẹo tương tự có thể được dùng để tăng tốc Thuật toán T hay không?

**4.** $[M24]$ (A. D. Booth và A. J. T. Colin.) Cho $N$ khóa theo thứ tự ngẫu nhiên, giả sử rằng chúng ta sử dụng $2^n - 1$ khóa đầu tiên để xây dựng một cây cân bằng hoàn hảo, đặt $2^k$ khóa ở mức $k$ với $0 \le k < n$; sau đó sử dụng Thuật toán T để chèn các khóa còn lại. Số phép so sánh trung bình trong một phép tìm kiếm thành công là bao nhiêu? [*Gợi ý:* Hãy sửa đổi công thức $(2)$.]

► **5.** $[M25]$ Có $11! = 39{,}916{,}800$ thứ tự khác nhau mà theo đó các tên `CAPRICORN`, `AQUARIUS`, v.v. có thể được chèn vào một cây tìm kiếm nhị phân.
- a) Có bao nhiêu cách sắp xếp trong số này sẽ tạo ra Hình 10?
- b) Có bao nhiêu cách sắp xếp trong số này sẽ tạo ra một cây *suy biến*, trong đó `LLINK` hoặc `RLINK` bằng $\Lambda$ ở mỗi nút?

**6.** $[M26]$ Gọi $P_{nk}$ là số hoán vị $a_1 a_2 \ldots a_n$ của $\{1, 2, \ldots, n\}$ sao cho, nếu dùng Thuật toán T để chèn lần lượt $a_1, a_2, \ldots, a_n$ vào một cây ban đầu rỗng,

<!-- [Vol. 3 | Book Page 455 | PDF Page 466] -->
<a id="page-455"></a>

thì có đúng $k$ phép so sánh được thực hiện khi chèn $a_n$. (Trong bài toán này, chúng ta sẽ bỏ qua các phép so sánh được thực hiện khi $a_1, \ldots, a_{n-1}$ được chèn vào. Theo ký hiệu của chính văn, ta có $C'_{n-1} = \bigl(\sum_k k P_{nk}\bigr)/n!$, vì đây là số phép so sánh trung bình được thực hiện trong một phép tìm kiếm không thành công trên một cây chứa $n - 1$ phần tử.)
- a) Chứng minh rằng $P_{(n+1)k} = 2P_{n(k-1)} + (n - 1)P_{nk}$. [*Gợi ý:* Xét xem $a_{n+1}$ có rơi xuống bên dưới $a_n$ trong cây hay không.]
- b) Tìm một công thức đơn giản cho hàm sinh $G_n(z) = \sum_k P_{nk} z^k$, và sử dụng công thức của bạn để biểu diễn $P_{nk}$ theo các số Stirling.
- c) *Phương sai* của phân phối này là bao nhiêu?

**7.** $[M25]$ (S. R. Arora và W. T. Dent.) Sau khi $n$ phần tử đã được chèn vào một cây ban đầu rỗng theo thứ tự ngẫu nhiên, số phép so sánh trung bình mà Thuật toán T cần để tìm phần tử lớn thứ $m$, khi biết khóa của phần tử đó, là bao nhiêu?

**8.** $[M38]$ Gọi $p(n, k)$ là xác suất để $k$ là tổng độ dài đường đi trong của một cây được xây dựng bởi Thuật toán T từ $n$ khóa được sắp thứ tự ngẫu nhiên. (Độ dài đường đi trong là số phép so sánh được thực hiện bởi sắp xếp chèn cây trong khi cây đang được xây dựng.)
- a) Tìm một hệ thức truy hồi xác định hàm sinh tương ứng.
- b) Tính phương sai của phân phối này. [Một số bài tập trong Mục 1.2.7 có thể hữu ích ở đây.]

**9.** $[41]$ Chúng ta đã chứng minh rằng tìm kiếm và chèn trên cây chỉ đòi hỏi khoảng $2\ln N$ phép so sánh khi các khóa được chèn theo thứ tự ngẫu nhiên; nhưng trong thực tế, thứ tự có thể không ngẫu nhiên. Hãy thực hiện các nghiên cứu thực nghiệm để xem phép chèn cây thực sự thích hợp đến mức nào cho các bảng ký hiệu bên trong một trình biên dịch và/hoặc trình hợp dịch. Các định danh được sử dụng trong những chương trình lớn điển hình có dẫn đến các cây tìm kiếm nhị phân khá cân bằng hay không?

► **10.** $[22]$ (R. W. Floyd.) Có thể chúng ta không quan tâm đến tính chất sắp xếp của Thuật toán T, nhưng lại dự kiến rằng dữ liệu đầu vào sẽ đến theo thứ tự không ngẫu nhiên. Hãy nghĩ ra một cách để giữ cho tìm kiếm trên cây đạt hiệu quả, bằng cách làm cho đầu vào "có vẻ như" ở thứ tự ngẫu nhiên.

**11.** $[20]$ Số lần tối đa mà phép gán $\text{S} \leftarrow \text{LLINK(R)}$ có thể được thực hiện ở bước D3, khi xóa một nút khỏi một cây kích thước $N$, là bao nhiêu?

**12.** $[M22]$ Khi thực hiện một phép xóa ngẫu nhiên khỏi một cây ngẫu nhiên gồm $N$ mục, trung bình bước D1 chuyển thẳng sang D4 thường xuyên đến mức nào? (Xem chứng minh của Định lý H.)

► **13.** $[M23]$ Nếu nút gốc của một cây ngẫu nhiên bị xóa bởi Thuật toán D, cây thu được có còn ngẫu nhiên hay không?

► **14.** $[22]$ Chứng minh rằng độ dài đường đi của cây được tạo bởi Thuật toán D khi có thêm bước $\text{D1}\frac{1}{2}$ không bao giờ lớn hơn độ dài đường đi của cây được tạo ra khi không có bước đó. Hãy tìm một trường hợp mà bước $\text{D1}\frac{1}{2}$ thực sự làm giảm độ dài đường đi.

**15.** $[23]$ Cho $a_1 a_2 a_3 a_4$ là một hoán vị của $\{1, 2, 3, 4\}$, và cho $j = 1, 2$, hoặc $3$. Lấy cây một phần tử có khóa $a_1$ và chèn $a_2, a_3$ bằng Thuật toán T; sau đó xóa $a_j$ bằng Thuật toán D; rồi chèn $a_4$ bằng Thuật toán T. Có bao nhiêu khả năng trong số $4! \times 3$ khả năng tạo ra các cây có hình dạng I, II, III, IV, V tương ứng trong $(13)$?

► **16.** $[25]$ Thao tác xóa có *giao hoán* hay không? Tức là, nếu dùng Thuật toán D để xóa $X$ rồi sau đó xóa $Y$, cây thu được có giống như khi dùng Thuật toán D để xóa $Y$ rồi sau đó xóa $X$ hay không?

**17.** $[25]$ Chứng minh rằng nếu vai trò của trái và phải được đảo ngược hoàn toàn trong Thuật toán D, thì ta dễ dàng mở rộng thuật toán để nó xóa một nút cho trước khỏi một cây *xâu chỉ phải*, đồng thời bảo toàn các sợi chỉ (*threads*) cần thiết. (Xem bài tập 2.)

**18.** $[M21]$ Chứng minh rằng luật Zipf mang lại công thức $(12)$.

<!-- [Vol. 3 | Book Page 456 | PDF Page 467] -->
<a id="page-456"></a>

**19.** $[M23]$ Số phép so sánh trung bình xấp xỉ, $(11)$, là bao nhiêu khi các xác suất đầu vào thỏa mãn quy luật 80–20 được định nghĩa ở công thức 6.1–(11)?

**20.** $[M20]$ Giả sử chúng ta đã chèn các khóa vào một cây theo thứ tự tần suất giảm dần $p_1 \ge p_2 \ge \cdots \ge p_n$. Liệu cây này có thể tệ hơn đáng kể so với cây tìm kiếm tối ưu hay không?

**21.** $[M20]$ Nếu $p, q, r$ là các xác suất được chọn ngẫu nhiên, thỏa mãn điều kiện $p + q + r = 1$, thì xác suất để các cây I, II, III, IV, V của $(13)$ lần lượt là tối ưu bằng bao nhiêu? (Hãy xét diện tích tương đối của các miền trong Hình 14.)

**22.** $[M20]$ Chứng minh rằng $r[i, j - 1]$ không bao giờ lớn hơn $r[i + 1, j]$ khi bước K4 của Thuật toán K được thực hiện.

► **23.** $[M23]$ Tìm một cây tìm kiếm nhị phân tối ưu cho trường hợp $N = 40$, với các trọng số $p_1 = 9$, $p_2 = p_3 = \cdots = p_{40} = 1$, $q_0 = q_1 = \cdots = q_{40} = 0$. (Đừng dùng máy tính.)

**24.** $[M25]$ Cho biết $p_n = q_n = 0$ và các trọng số khác đều không âm, hãy chứng minh rằng một cây tối ưu cho $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ có thể thu được bằng cách thay thế

![Sơ đồ bài tập 24](../../assets/vol3/fig_06_02_2_ex24.png)

trong bất kỳ cây tối ưu nào cho $(p_1, \ldots, p_{n-1}; q_0, \ldots, q_{n-1})$.

**25.** $[M20]$ Cho $A$ và $B$ là hai tập hợp số thực khác rỗng, và định nghĩa $A \le B$ nếu tính chất sau đây thỏa mãn:

$$(a \in A,\ b \in B,\ \text{và } b < a) \qquad \text{kéo theo} \qquad (a \in B \text{ và } b \in A).$$

- a) Chứng minh rằng quan hệ này có tính bắc cầu trên các tập hợp khác rỗng.
- b) Chứng minh hoặc bác bỏ: $A \le B$ khi và chỉ khi $A \le A \cup B \le B$.

**26.** $[M22]$ Cho $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ là các trọng số không âm, trong đó $p_n + q_n = x$. Chứng minh rằng khi $x$ biến thiên từ $0$ đến $\infty$, trong khi $(p_1, \ldots, p_{n-1}; q_0, \ldots, q_{n-1})$ được giữ cố định, thì chi phí $c(0, n)$ của một cây tìm kiếm nhị phân tối ưu là một hàm lõm, liên tục, tuyến tính từng khúc theo $x$ với các hệ số góc nguyên. Nói cách khác, hãy chứng minh rằng tồn tại các số nguyên dương $l_0 > l_1 > \cdots > l_m$ cùng các hằng số thực $0 = x_0 < x_1 < \cdots < x_m < x_{m+1} = \infty$ và $y_0 < y_1 < \cdots < y_m$ sao cho $c(0, n) = y_h + l_h x$ khi $x_h \le x \le x_{h+1}$, với $0 \le h \le m$.

**27.** $[M33]$ Mục tiêu của bài tập này là chứng minh rằng các tập hợp nút gốc $R(i, j)$ của những cây tìm kiếm nhị phân tối ưu thỏa mãn

$$R(i, j - 1) \le R(i, j) \le R(i + 1, j), \qquad \text{với } j - i \ge 2,$$

theo quan hệ được định nghĩa ở bài tập 25, khi các trọng số $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ không âm. Phép chứng minh tiến hành bằng quy nạp theo $j - i$; nhiệm vụ của chúng ta là chứng minh rằng $R(0, n - 1) \le R(0, n)$, giả sử rằng $n \ge 2$ và hệ thức đã phát biểu nghiệm đúng với $j - i < n$. [Bằng tính đối xứng trái-phải suy ra rằng $R(0, n) \le R(1, n)$.]
- a) Chứng minh rằng $R(0, n - 1) \le R(0, n)$ nếu $p_n = q_n = 0$. (Xem bài tập 24.)
- b) Đặt $p_n + q_n = x$. Theo ký hiệu của bài tập 26, gọi $R_h$ là tập hợp $R(0, n)$ gồm các nút gốc tối ưu khi $x_h < x < x_{h+1}$, và gọi $R'_h$ là tập hợp các nút gốc tối ưu khi $x = x_h$. Chứng minh rằng

$$R'_0 \le R_0 \le R'_1 \le R_1 \le \cdots \le R'_m \le R_m.$$

<!-- [Vol. 3 | Book Page 457 | PDF Page 468] -->
<a id="page-457"></a>

Từ đó theo phần (a) và bài tập 25 ta có $R(0, n - 1) \le R(0, n)$ với mọi $x$. [*Gợi ý:* Xét trường hợp $x = x_h$, và giả sử rằng cả hai cây

![Sơ đồ bài tập 27(b)](../../assets/vol3/fig_06_02_2_ex27b.png)

đều là tối ưu, với $s < r$ và $l \ge l'$. Sử dụng giả thiết quy nạp để chứng minh rằng tồn tại một cây tối ưu có gốc $\textcircled{$r$}$ sao cho $\boxed{n}$ nằm ở mức $l'$, và một cây tối ưu có gốc $\textcircled{$s$}$ sao cho $\boxed{n}$ nằm ở mức $l$.]

**28.** $[24]$ Sử dụng một ngôn ngữ macro nào đó để định nghĩa một macro "tìm kiếm nhị phân tối ưu", có tham số là một đặc tả lồng nhau của một cây nhị phân tối ưu.

**29.** $[40]$ Đâu là cây tìm kiếm nhị phân *tồi nhất* có thể cho $31$ từ tiếng Anh phổ biến nhất, khi sử dụng dữ liệu tần suất của Hình 12?

**30.** $[M34]$ Chứng minh rằng chi phí của các cây tìm kiếm nhị phân tối ưu thỏa mãn "bất đẳng thức tứ giác" (*quadrangle inequality*) $c(i, j) - c(i, j - 1) \ge c(i + 1, j) - c(i + 1, j - 1)$ khi $j \ge i + 2$.

**31.** $[M35]$ (K. C. Tan.) Chứng minh rằng, trong số tất cả các bộ xác suất khả dĩ $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ với $p_1 + \cdots + p_n + q_0 + \cdots + q_n = 1$, cây có chi phí nhỏ nhất nhưng đắt đỏ nhất xảy ra khi $p_i = 0$ với mọi $i$, $q_j = 0$ với mọi $j$ chẵn, và $q_j = 1/\lceil n/2\rceil$ với mọi $j$ lẻ.

**32.** $[M25]$ Cho $n + 1 = 2^m + k$, trong đó $0 \le k \le 2^m$. Có đúng $\binom{2^m}{k}$ cây nhị phân trong đó tất cả các nút ngoài xuất hiện ở mức $m$ và $m + 1$. Hãy chỉ ra rằng, trong số tất cả các cây này, chúng ta thu được một cây có chi phí nhỏ nhất đối với các trọng số $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ nếu ta áp dụng Thuật toán K cho các trọng số $(p_1, \ldots, p_n; M + q_0, \ldots, M + q_n)$ với $M$ đủ lớn.

**33.** $[M41]$ Để tìm cây tìm kiếm nhị phân làm cực tiểu hóa thời gian chạy của Chương trình T, chúng ta nên cực tiểu hóa đại lượng $7C + C1$ thay vì chỉ đơn thuần cực tiểu hóa số phép so sánh $C$. Hãy phát triển một thuật toán tìm các cây tìm kiếm nhị phân tối ưu khi có những chi phí khác nhau gắn với các nhánh trái và nhánh phải trong cây. (Nhân tiện, khi chi phí nhánh phải gấp đôi chi phí nhánh trái, và tần suất của các nút đều bằng nhau, các cây Fibonacci hóa ra lại là tối ưu; xem L. E. Stanfel, *JACM* **17** (1970), 508–517. Trên những cỗ máy không thể thực hiện so sánh ba nhánh cùng một lúc, một chương trình cho Thuật toán T sẽ phải thực hiện hai phép so sánh ở bước T2, một phép kiểm tra bằng nhau và một phép kiểm tra nhỏ hơn; B. Sheil và V. R. Pratt đã nhận xét rằng những phép so sánh này không nhất thiết phải liên quan đến cùng một khóa, và rất có thể cách tốt nhất là có một cây nhị phân mà các nút trong của nó chỉ định hoặc một phép kiểm tra bằng nhau *hoặc* một phép kiểm tra nhỏ hơn chứ không phải cả hai. Tình huống này sẽ rất thú vị để khám phá như một giải pháp thay thế cho bài toán đã nêu.)

**34.** $[HM21]$ Chứng minh rằng giá trị tiệm cận của hệ số đa thức

$$\binom{N}{p_1 N,\ p_2 N,\ \ldots,\ p_n N}$$

khi $N \to \infty$ có liên hệ với entropy $H(p_1, p_2, \ldots, p_n)$.

**35.** $[HM22]$ Hoàn tất chứng minh của Định lý B bằng cách thiết lập bất đẳng thức $(24)$.

► **36.** $[HM25]$ (Claude Shannon.) Cho $X$ và $Y$ là hai biến ngẫu nhiên có miền giá trị hữu hạn $\{x_1, \ldots, x_m\}$ và $\{y_1, \ldots, y_n\}$, và đặt $p_i = \Pr(X = x_i)$, $q_j = \Pr(Y = y_j)$, $r_{ij} = \Pr(X = x_i \text{ và } Y = y_j)$. Gọi $H(X) = H(p_1, \ldots, p_m)$ và $H(Y) = H(q_1, \ldots, q_n)$ là

<!-- [Vol. 3 | Book Page 458 | PDF Page 469] -->
<a id="page-458"></a>

các entropy tương ứng của từng biến riêng lẻ, và gọi $H(XY) = H(r_{11}, \ldots, r_{mn})$ là entropy của phân phối đồng thời của chúng. Chứng minh rằng

$$H(X) \le H(XY) \le H(X) + H(Y).$$

[*Gợi ý:* Nếu $f$ là một hàm lõm bất kỳ, ta có $\operatorname{E}f(X) \le f(\operatorname{E}X)$.]

**37.** $[HM26]$ (P. J. Bayer, 1975.) Giả sử $(P_1, \ldots, P_n)$ là một phân phối xác suất ngẫu nhiên, tức là một điểm ngẫu nhiên trong đơn hình $(n - 1)$ chiều được xác định bởi $P_k \ge 0$ với $1 \le k \le n$ và $P_1 + \cdots + P_n = 1$. (Một cách tương đương, $(P_1, \ldots, P_n)$ là một tập hợp các *khoảng cách* (*spacings*) ngẫu nhiên, theo nghĩa của bài tập 3.3.2–26.) Giá trị kỳ vọng của entropy $H(P_1, \ldots, P_n)$ là bao nhiêu?

**38.** $[M20]$ Giải thích tại sao Định lý M nghiệm đúng trong trường hợp tổng quát, mặc dù chúng ta mới chỉ chứng minh nó trong trường hợp $s_0 < s_1 < s_2 < \cdots < s_n$.

► **39.** $[M25]$ Cho $w_1, \ldots, w_n$ là các trọng số không âm với $w_1 + \cdots + w_n = 1$. Chứng minh rằng độ dài đường đi có trọng số của cây Huffman được xây dựng trong Mục 2.3.4.5 nhỏ hơn $H(w_1, \ldots, w_n) + 1$. *Gợi ý:* Xem chứng minh của Định lý M.

**40.** $[M26]$ Hoàn tất chứng minh của Bổ đề Z.

**41.** $[21]$ Hình 18 hiển thị việc xây dựng một cây nhị phân bị rối. Hãy liệt kê các lá của nó theo thứ tự từ trái sang phải.

**42.** $[23]$ Giải thích tại sao Chương trình con C lại bảo toàn điều kiện 2-giảm dần $(31)$.

**43.** $[20]$ Giải thích cách cài đặt hiệu quả pha 2 của thuật toán Garsia–Wachs.

► **44.** $[25]$ Giải thích cách cài đặt hiệu quả pha 3 của thuật toán Garsia–Wachs: Xây dựng một cây nhị phân, khi biết các mức $l_0, l_1, \ldots, l_n$ của các lá của nó theo thứ tự đối xứng.

► **45.** $[30]$ Giải thích cách cài đặt Chương trình con C sao cho tổng thời gian chạy của thuật toán Garsia–Wachs nhiều nhất là $O(n \log n)$.

**46.** $[M30]$ (C. K. Wong và Shi-Kuo Chang.) Xét một lược đồ theo đó một cây tìm kiếm nhị phân được xây dựng bởi Thuật toán T, ngoại trừ việc bất cứ khi nào số nút đạt tới một số có dạng $2^n - 1$ thì cây được tổ chức lại thành một cây đều cân bằng hoàn hảo, với $2^k$ nút ở mức $k$ với $0 \le k < n$. Chứng minh rằng tổng số phép so sánh được thực hiện trong khi xây dựng một cây như vậy là $N \lg N + O(N)$ tính trung bình. (Không khó để chỉ ra rằng lượng thời gian cần thiết cho các lần tổ chức lại là $O(N)$.)

**47.** $[M40]$ Tổng quát hóa các Định lý B và M từ cây nhị phân sang cây $t$-phân. Nếu có thể, hãy cho phép chi phí rẽ nhánh không đồng nhất giống như trong bài tập 33.

**48.** $[M47]$ Thực hiện một phân tích chặt chẽ về trạng thái ổn định của một cây tìm kiếm nhị phân chịu các phép chèn và xóa ngẫu nhiên.

**49.** $[HM42]$ Phân tích chiều cao trung bình của một cây tìm kiếm nhị phân ngẫu nhiên.
