<!-- [Vol. 3 | Book Page 492 | PDF Page 503] -->
<a id="page-492"></a>

## 6.3. TÌM KIẾM SỐ (DIGITAL SEARCHING)

THAY VÌ DỰA VÀO một phương pháp tìm kiếm dựa trên các phép so sánh giữa các khóa, ta có thể tận dụng biểu diễn của chúng dưới dạng một dãy các chữ số hoặc các ký tự chữ cái. Hãy xét, chẳng hạn, các vết cắt chỉ mục cái (thumb index) ở mép một cuốn từ điển lớn; từ chữ cái đầu tiên của một từ cho trước, ta có thể lập tức xác định được những trang chứa mọi từ bắt đầu bằng chữ cái đó.

Nếu theo đuổi ý tưởng chỉ mục cái này đến một trong những hệ quả lôgic của nó, ta sẽ đi đến một sơ đồ tìm kiếm dựa trên việc "lấy chỉ số dưới" (subscripting) lặp đi lặp lại như được minh họa trong Bảng 1. Giả sử ta muốn kiểm tra một đối số tìm kiếm cho trước xem nó có phải là một trong 31 từ thông dụng nhất của tiếng Anh hay không (xem Hình 12 và 13 ở Mục 6.2.2). Dữ liệu được biểu diễn trong Bảng 1 dưới dạng một *cấu trúc trie* (trie structure); tên gọi này do E. Fredkin đề xuất [*CACM* **3** (1960), 490–500] bởi vì nó là một phần của việc truy hồi thông tin (information re**trie**val). Một trie — phát âm là "try" — về bản chất là một cây $M$-phân, có các nút là những véctơ $M$ vị trí với các thành phần tương ứng với các chữ số hoặc ký tự. Mỗi nút ở mức $l$ biểu diễn tập hợp tất cả các khóa bắt đầu bằng một dãy $l$ ký tự nhất định gọi là *tiền tố* (prefix) của nó; nút đó quy định một sự rẽ nhánh $M$ ngả, tùy thuộc vào ký tự thứ $(l + 1)$.

Ví dụ, trie ở Bảng 1 có 12 nút; nút (1) là gốc, và ta tra chữ cái đầu tiên tại đây. Nếu chữ cái đầu tiên là `N`, chẳng hạn, bảng sẽ cho ta biết từ của ta bắt buộc phải là `NOT` (hoặc nếu không thì nó không có trong bảng). Mặt khác, nếu chữ cái đầu tiên là `W`, nút (1) bảo ta chuyển tiếp sang nút (9), tra chữ cái thứ hai theo cùng cách thức đó; nút (9) cho biết chữ cái thứ hai phải là `A`, `H`, hoặc `I`. Tiền tố của nút (10) là `HA`. Các ô để trống trong bảng đại diện cho các liên kết rỗng (null links).

Các véctơ nút trong Bảng 1 được sắp xếp theo mã ký tự `MIX`. Điều này có nghĩa là tìm kiếm trie sẽ khá nhanh, bởi vì ta chỉ đơn thuần lấy các từ máy của một mảng bằng cách dùng các ký tự của khóa làm chỉ số dưới. Các kỹ thuật đưa ra quyết định nhiều ngả nhanh chóng bằng cách lấy chỉ số dưới từng được gọi là "nhìn vào bảng" (table look-at) để đối lập với "tra bảng" (table look-up) [xem P. M. Sherman, *CACM* **4** (1961), 172–173, 175].

**Thuật toán T** (*Tìm kiếm trie*). Cho một bảng các bản ghi tạo thành một trie $M$-phân, thuật toán này tìm kiếm một đối số cho trước $K$. Các nút của trie là những véctơ có chỉ số dưới chạy từ $0$ đến $M - 1$; mỗi thành phần của các véctơ này hoặc là một khóa hoặc là một liên kết (có thể rỗng).

- **T1.** [Khởi tạo.] Đặt biến liên kết `P` sao cho nó trỏ tới gốc của trie.
- **T2.** [Rẽ nhánh.] Đặt $k$ bằng ký tự tiếp theo của đối số đầu vào, $K$, tính từ trái sang phải. (Nếu đối số đã được quét hết hoàn toàn, ta đặt $k$ bằng một ký hiệu "khoảng trắng" hoặc kết thúc từ. Ký tự này cần được biểu diễn như một số trong phạm vi $0 \le k < M$.) Gọi $X$ là mục bảng thứ $k$ trong `NODE(P)`. Nếu $X$ là một liên kết, chuyển sang bước T3; còn nếu $X$ là một khóa, chuyển sang bước T4.
- **T3.** [Tiến lên.] Nếu $X \ne \Lambda$, đặt $\text{P} \leftarrow X$ và quay lại bước T2; ngược lại, thuật toán kết thúc không thành công.
- **T4.** [So sánh.] Nếu $X = K$, thuật toán kết thúc thành công; ngược lại, nó kết thúc không thành công. $\blacksquare$

---

<!-- [Vol. 3 | Book Page 493 | PDF Page 504] -->
<a id="page-493"></a>

**Bảng 1**
MỘT TRIE CHO 31 TỪ TIẾNG ANH THÔNG DỤNG NHẤT

| | (1) | (2) | (3) | (4) | (5) | (6) | (7) | (8) | (9) | (10) | (11) | (12) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `⊔` | | `A` | | | | `I` | | | | | `HE` | |
| `A` | (2) | | | | (10) | | | | `WAS` | | | `THAT` |
| `B` | (3) | | | | | | | | | | | |
| `C` | | | | | | | | | | | | |
| `D` | | | | | | | | | | `HAD` | | |
| `E` | | | `BE` | | (11) | | | | | | | `THE` |
| `F` | (4) | | | | | | `OF` | | | | | |
| `G` | | | | | | | | | | | | |
| `H` | (5) | | | | | | | (12) | `WHICH` | | | |
| `I` | (6) | | | | `HIS` | | | | `WITH` | | | `THIS` |
| `Θ` | | | | | | | | | | | | |
| `J` | | | | | | | | | | | | |
| `K` | | | | | | | | | | | | |
| `L` | | | | | | | | | | | | |
| `M` | | | | | | | | | | | | |
| `N` | `NOT` | `AND` | | | | `IN` | `ON` | | | | | |
| `O` | (7) | | | `FOR` | | | | `TO` | | | | |
| `P` | | | | | | | | | | | | |
| `Q` | | | | | | | | | | | | |
| `R` | | `ARE` | | `FROM` | | | `OR` | | | | `HER` | |
| `Φ` | | | | | | | | | | | | |
| `Π` | | | | | | | | | | | | |
| `S` | | `AS` | | | | `IS` | | | | | | |
| `T` | (8) | `AT` | | | | `IT` | | | | | | |
| `U` | | | `BUT` | | | | | | | | | |
| `V` | | | | | | | | | | `HAVE` | | |
| `W` | (9) | | | | | | | | | | | |
| `X` | | | | | | | | | | | | |
| `Y` | `YOU` | | `BY` | | | | | | | | | |
| `Z` | | | | | | | | | | | | |

Lưu ý rằng nếu phép tìm kiếm không thành công, *khớp dài nhất* (longest match) đã được tìm thấy. Tính chất này đôi khi rất hữu ích trong các ứng dụng.

Để so sánh tốc độ của thuật toán này với các thuật toán khác trong chương này, ta có thể viết một chương trình `MIX` ngắn với giả thiết rằng các ký tự là các byte và các khóa dài tối đa năm byte.

**Chương trình T** (*Tìm kiếm trie*). Chương trình này giả định rằng tất cả các khóa được biểu diễn trong một từ máy `MIX`, với các khoảng trắng ở bên phải bất cứ khi nào khóa có ít hơn năm ký tự. Vì ta sử dụng mã ký tự `MIX`, mỗi byte của đối số tìm kiếm được giả thiết là chứa một số nhỏ hơn 30. Các liên kết được biểu diễn dưới dạng các số âm trong trường 0:2 của một từ máy nút. $\text{rI1} \equiv \text{P}$, $\text{rX} \equiv \text{phần chưa quét của } K$.

| Dòng | LOC | OP | ADDRESS | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDX` | `K` | $1$ | **T1.** *Khởi tạo.* |
| *02* | | `ENT1` | `ROOT` | $1$ | $\text{P} \leftarrow \text{con trỏ tới gốc của trie.}$ |
| *03* | `2H` | `SLAX` | `1` | $C$ | **T2.** *Rẽ nhánh.* |
| *04* | | `STA` | `*+1(2:2)` | $C$ | Trích xuất ký tự tiếp theo, $k$. |
| *05* | | `ENT2` | `0,1` | $C$ | $\text{Q} \leftarrow \text{P} + k$. |
| *06* | | `LD1N` | `0,2(0:2)` | $C$ | $\text{P} = \text{LINK(Q)}$. |
| *07* | | `J1P` | `2B` | $C$ | **T3.** *Tiến lên.* Tới T2 nếu $\text{P}$ là một $\text{liên kết} \ne \Lambda$. |

---

<!-- [Vol. 3 | Book Page 494 | PDF Page 505] -->
<a id="page-494"></a>

![Hình 31. Trie của Bảng 1, được chuyển đổi thành một "rừng". (Phần 1)](../../assets/vol3/fig_06_31a_trie_forest_1.png)

**Hình 31.** Trie của Bảng 1, được chuyển đổi thành một "rừng".

| Dòng | LOC | OP | ADDRESS | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *08* | | `LDA` | `0,2` | $1$ | **T4.** *So sánh.* $\text{rA} \leftarrow \text{KEY(Q)}$. |
| *09* | | `CMPA` | `K` | $1$ | |
| *10* | | `JE` | `SUCCESS` | $1$ | Thoát thành công nếu $\text{rA} = K$. |
| *11* | `FAILURE` | `EQU` | `*` | | Thoát nếu không có trong trie. $\blacksquare$ |

Thời gian chạy của chương trình này là $8C + 8$ đơn vị, trong đó $C$ là số ký tự được kiểm tra. Vì $C \le 5$, phép tìm kiếm sẽ không bao giờ mất quá 48 đơn vị thời gian.

Nếu bây giờ ta so sánh hiệu quả của chương trình này (sử dụng trie của Bảng 1) với Chương trình 6.2.2T (sử dụng cây tìm kiếm nhị phân *tối ưu* của Hình 13), ta có thể đưa ra các nhận xét sau đây.

1. Trie chiếm nhiều không gian bộ nhớ hơn hẳn; ta đang dùng 360 từ máy chỉ để biểu diễn 31 khóa, trong khi cây tìm kiếm nhị phân chỉ dùng 62 từ máy bộ nhớ. (Tuy nhiên, bài tập 4 chỉ ra rằng, với một chút xoay xở tinh chỉnh, thực chất ta có thể xếp vừa trie của Bảng 1 vào vỏn vẹn 49 từ máy.)

2. Một phép tìm kiếm thành công mất khoảng 26 đơn vị thời gian đối với cả hai chương trình. Nhưng một phép tìm kiếm không thành công sẽ diễn ra nhanh hơn trong trie, và chậm hơn trong cây tìm kiếm nhị phân. Đối với dữ liệu này, phép tìm kiếm sẽ không thành công thường xuyên hơn là thành công, nên trie được ưa chuộng hơn xét trên phương diện tốc độ.

3. Nếu ta xét ứng dụng lập chỉ mục KWIC ở Hình 15 thay vì 31 từ tiếng Anh thông dụng nhất, trie đánh mất lợi thế của nó do bản chất của dữ liệu. Chẳng hạn, một trie đòi hỏi 12 vòng lặp để phân biệt giữa `COMPUTATION` và `COMPUTATIONS`. Trong trường hợp này, tốt hơn hết là nên xây dựng trie sao cho các từ được quét từ phải sang trái thay vì từ trái sang phải.

Khái niệm trừu tượng về một trie để biểu diễn một họ các xâu đã được Axel Thue giới thiệu trong một bài báo về các xâu không chứa các xâu con lặp lại liền kề [*Skrifter udgivne af Videnskabs-Selskabet i Christiania*, Mathematisk-Naturvidenskabelig Klasse (1912), No. 1; được in lại trong cuốn *Selected Mathematical Papers* của Thue (Oslo: Universitetsforlaget, 1977), 413–477].

Bộ nhớ trie cho tìm kiếm máy tính được René de la Briandais khuyến nghị lần đầu tiên [*Proc. Western Joint Computer Conf.* **15** (1959), 295–298]. Ông chỉ ra rằng ta có thể tiết kiệm không gian bộ nhớ với cái giá là thời gian chạy nếu sử dụng một danh sách liên kết cho mỗi véctơ nút, bởi vì hầu hết các mục trong các véctơ có xu hướng bị bỏ trống. Về mặt hiệu quả, ý tưởng này tương đương với việc thay thế trie của Bảng 1 bằng rừng cây được thể hiện trong Hình 31. Việc tìm kiếm trong một rừng như vậy tiến hành bằng cách tìm

---

<!-- [Vol. 3 | Book Page 495 | PDF Page 506] -->
<a id="page-495"></a>

![Hình 31. Trie của Bảng 1, được chuyển đổi thành một "rừng". (Phần 2)](../../assets/vol3/fig_06_31b_trie_forest_2.png)

nút gốc khớp với ký tự đầu tiên, sau đó tìm nút con của gốc đó khớp với ký tự thứ hai, v.v.

Trong bài báo của mình, de la Briandais thực ra không dừng việc phân nhánh cây giống hệt như trong Bảng 1 hay Hình 31; thay vào đó, ông tiếp tục biểu diễn từng khóa, từng ký tự một, cho đến khi gặp ký hiệu phân cách kết thúc từ. Như vậy trên thực tế ông hẳn đã dùng

![Công thức (1): Cây "H" với các ký hiệu phân cách kết thúc từ](../../assets/vol3/fig_06_03_eq1_h_tree.png)

$$\tag{1}$$

thay cho cây "`H`" trong Hình 31. Cách biểu diễn này đòi hỏi nhiều dung lượng lưu trữ hơn, nhưng nó làm cho việc xử lý dữ liệu có độ dài thay đổi trở nên đặc biệt dễ dàng. Nếu ta dùng hai trường liên kết cho mỗi ký tự, các phép chèn và xóa động có thể được xử lý theo một cách thức đơn giản.

Nếu ta sử dụng cách thông thường để biểu diễn cây dưới dạng cây nhị phân, (1) trở thành cây nhị phân

![Công thức (2): Biểu diễn cây nhị phân của (1)](../../assets/vol3/fig_06_03_eq2_h_binary_tree.png)

$$\tag{2}$$

(Trong biểu diễn của toàn bộ rừng ở Hình 31, ta cũng sẽ có một con trỏ dẫn sang phải từ `H` tới nút gốc láng giềng `I` của nó.) Quá trình tìm kiếm trong cây nhị phân này diễn ra bằng cách so sánh một ký tự của đối số với ký tự trong cây, và đi theo các `RLINK` cho đến khi tìm thấy một điểm khớp; khi đó nhánh `LLINK` được chọn và ta xử lý ký tự tiếp theo của đối số theo cùng cách thức như vậy.

---

<!-- [Vol. 3 | Book Page 496 | PDF Page 507] -->
<a id="page-496"></a>

Với một cây nhị phân như thế, ít nhiều ta đang thực hiện tìm kiếm bằng so sánh, với sự rẽ nhánh bằng nhau - không bằng nhau thay vì rẽ nhánh nhỏ hơn - lớn hơn. Lý thuyết sơ cấp ở Mục 6.2.1 cho biết rằng trung bình ta phải thực hiện ít nhất $\lg N$ phép so sánh để phân biệt giữa $N$ khóa; số phép kiểm tra trung bình được thực hiện khi tìm kiếm trên một cây giống như cây của Hình 31 tối thiểu phải nhiều bằng số phép kiểm tra khi ta thực hiện tìm kiếm nhị phân bằng các kỹ thuật của Mục 6.2.

Mặt khác, trie trong Bảng 1 có khả năng thực hiện rẽ nhánh $M$ ngả cùng một lúc; ta sẽ thấy rằng thời gian tìm kiếm trung bình cho $N$ lớn chỉ liên quan đến khoảng
$$\log_M N = \lg N / \lg M$$
vòng lặp, nếu dữ liệu đầu vào là ngẫu nhiên. Ta cũng sẽ thấy rằng một sơ đồ trie "thuần túy" như sơ đồ trong Thuật toán T đòi hỏi tổng cộng xấp xỉ $N/\ln M$ nút để phân biệt giữa $N$ đầu vào ngẫu nhiên; do đó tổng dung lượng không gian tỷ lệ với $MN/\ln M$.

Từ những xem xét này, rõ ràng là ý tưởng trie chỉ mang lại lợi ích ở một vài mức đầu tiên của cây. Ta có thể đạt hiệu năng tốt hơn bằng cách pha trộn hai chiến lược, sử dụng một trie cho vài ký tự đầu tiên rồi sau đó chuyển sang một kỹ thuật nào khác. Chẳng hạn, E. H. Sussenguth, Jr. [*CACM* **6** (1963), 272–279] đã đề xuất sử dụng sơ đồ từng-ký-tự-một cho đến khi ta tới được phần của cây mà tại đó chỉ còn, giả sử, sáu khóa hoặc ít hơn của tệp là có thể xảy ra, và khi đó ta có thể duyệt tuần tự qua danh sách ngắn gồm các khóa còn lại. Ta sẽ thấy rằng chiến lược hỗn hợp này làm giảm số nút trie đi khoảng sáu lần, mà không làm thay đổi đáng kể thời gian chạy.

T. N. Turba [*CACM* **25** (1982), 522–526] chỉ ra rằng đôi khi cách thuận tiện nhất để tìm kiếm các khóa có độ dài thay đổi là có một cây tìm kiếm hoặc một trie riêng cho từng độ dài khác nhau.

**Trường hợp nhị phân.** Bây giờ ta hãy xét trường hợp đặc biệt $M = 2$, trong đó ta quét đối số tìm kiếm từng bit một. Hai phương pháp thú vị đã được phát triển tỏ ra đặc biệt thích hợp cho trường hợp này.

Phương pháp thứ nhất, mà ta gọi là *tìm kiếm cây số* (digital tree search), là của E. G. Coffman và J. Eve [*CACM* **13** (1970), 427–432, 436]. Ý tưởng là lưu trữ toàn bộ các khóa trong các nút giống hệt như ta đã làm trong thuật toán tìm kiếm cây ở Mục 6.2.2, nhưng sử dụng các bit của đối số (thay vì kết quả của các phép so sánh) để điều khiển việc đi theo nhánh trái hay nhánh phải tại mỗi bước. Hình 32 cho thấy cây nhị phân được xây dựng bằng phương pháp này khi ta chèn 31 từ tiếng Anh thông dụng nhất theo thứ tự tần suất giảm dần. Để cung cấp dữ liệu nhị phân cho hình minh họa này, các từ đã được biểu diễn bằng mã ký tự `MIX`, và các mã đó đã được chuyển đổi thành các số nhị phân với 5 bit mỗi byte. Do đó, từ `WHICH` được biểu diễn dưới dạng dãy bit `11010 01000 01001 00011 01000`.

Để tìm kiếm từ `WHICH` này trong Hình 32, trước hết ta so sánh nó với từ `THE` tại gốc của cây. Vì không khớp và vì bit đầu tiên của `WHICH` là 1, ta di chuyển sang phải và so sánh với `OF`. Vì không khớp và vì bit thứ hai của `WHICH` là 1, ta di chuyển sang phải và so sánh với `WITH`; và cứ tiếp tục như vậy. Thứ tự bảng chữ cái của các khóa trong một cây tìm kiếm số không còn tương ứng với thứ tự đối xứng (symmetric order) của các nút nữa.

---

<!-- [Vol. 3 | Book Page 497 | PDF Page 508] -->
<a id="page-497"></a>

![Hình 32. Một cây tìm kiếm số cho 31 từ tiếng Anh thông dụng nhất, được chèn theo thứ tự tần suất giảm dần.](../../assets/vol3/fig_06_32_digital_search_tree.png)

**Hình 32.** Một cây tìm kiếm số cho 31 từ tiếng Anh thông dụng nhất, được chèn theo thứ tự tần suất giảm dần.

Thật thú vị khi lưu ý sự tương phản giữa Hình 32 và Hình 12 trong Mục 6.2.2, bởi lẽ cây sau cũng được hình thành theo cùng một cách nhưng sử dụng các phép so sánh thay vì các bit khóa để rẽ nhánh. Nếu ta xét các tần suất đã cho, cây tìm kiếm số ở Hình 32 đòi hỏi trung bình 3.42 phép so sánh cho mỗi lần tìm kiếm thành công; con số này tốt hơn đôi chút so với 4.04 phép so sánh cần thiết ở Hình 12, mặc dù tất nhiên thời gian tính toán trên mỗi phép so sánh có thể sẽ khác nhau.

**Thuật toán D** (*Tìm kiếm và chèn cây số*). Cho một bảng các bản ghi tạo thành một cây nhị phân như mô tả ở trên, thuật toán này tìm kiếm một đối số cho trước $K$. Nếu $K$ không có trong bảng, một nút mới chứa $K$ sẽ được chèn vào cây tại vị trí thích hợp.

Thuật toán này giả định rằng cây khác rỗng và các nút của nó có các trường `KEY`, `LLINK`, và `RLINK` giống hệt như trong Thuật toán 6.2.2T. Thực tế, hai thuật toán gần như giống hệt nhau, như độc giả có thể tự kiểm chứng.

- **D1.** [Khởi tạo.] Đặt $\text{P} \leftarrow \text{ROOT}$, và $K' \leftarrow K$.
- **D2.** [So sánh.] Nếu $K = \text{KEY(P)}$, phép tìm kiếm kết thúc thành công. Ngược lại, đặt $b$ bằng bit dẫn đầu của $K'$, và dịch $K'$ sang trái một vị trí (qua đó loại bỏ bit đó và đưa thêm một bit $0$ vào phía bên phải). Nếu $b = 0$, chuyển sang bước D3, ngược lại chuyển sang bước D4.
- **D3.** [Sang trái.] Nếu $\text{LLINK(P)} \ne \Lambda$, đặt $\text{P} \leftarrow \text{LLINK(P)}$ và quay lại bước D2. Ngược lại chuyển sang bước D5.
- **D4.** [Sang phải.] Nếu $\text{RLINK(P)} \ne \Lambda$, đặt $\text{P} \leftarrow \text{RLINK(P)}$ và quay lại bước D2.
- **D5.** [Chèn vào cây.] Đặt $\text{Q} \Leftarrow \text{AVAIL}$, $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. Nếu $b = 0$ đặt $\text{LLINK(P)} \leftarrow \text{Q}$, ngược lại đặt $\text{RLINK(P)} \leftarrow \text{Q}$. $\blacksquare$

---

<!-- [Vol. 3 | Book Page 498 | PDF Page 509] -->
<a id="page-498"></a>

Mặc dù phép tìm kiếm cây của Thuật toán 6.2.2T về bản chất là nhị phân, không khó để thấy rằng thuật toán hiện tại có thể được mở rộng thành tìm kiếm số $M$-phân cho mọi $M \ge 2$ (xem bài tập 13).

Donald R. Morrison [*JACM* **15** (1968), 514–534] đã khám phá ra một cách rất đẹp mắt để tạo thành các cây tìm kiếm $N$ nút dựa trên biểu diễn nhị phân của các khóa, *mà không cần* lưu trữ các khóa trong các nút. Phương pháp của ông, được gọi là "Patricia" (Practical Algorithm To Retrieve Information Coded In Alphanumeric — Thuật toán thực hành để truy hồi thông tin được mã hóa bằng chữ-số), đặc biệt thích hợp để xử lý các khóa có độ dài thay đổi và cực kỳ dài, chẳng hạn như các tiêu đề hoặc các cụm từ được lưu trữ bên trong một tệp dữ liệu lớn. Một thuật toán có liên quan mật thiết cũng đã được công bố vào thời điểm gần như trùng khớp tại Đức bởi G. Gwehenberger, *Elektronische Rechenanlagen* **10** (1968), 223–226.

Ý tưởng cơ bản của Patricia là xây dựng một trie nhị phân, nhưng tránh sự rẽ nhánh một ngả bằng cách đưa vào mỗi nút số lượng bit cần nhảy qua trước khi thực hiện phép kiểm tra tiếp theo. Có nhiều cách để khai thác ý tưởng này; có lẽ cách đơn giản nhất để giải thích được minh họa trong Hình 33. Ta có một mảng bit `TEXT`, thường khá dài; nó có thể được lưu trữ như một tệp truy cập trực tiếp bên ngoài, bởi vì mỗi lần tìm kiếm chỉ truy cập `TEXT` đúng một lần. Mỗi khóa cần lưu trữ trong bảng của ta được xác định bởi một vị trí bắt đầu trong văn bản, và có thể hình dung nó kéo dài từ vị trí bắt đầu này cho đến tận cuối văn bản. (Patricia không tìm kiếm sự bằng nhau nghiêm ngặt giữa khóa và đối số; thay vào đó, nó sẽ xác định xem có tồn tại hay không một khóa *bắt đầu* bằng đối số đó.)

![Hình 33. Một ví dụ về cây của Patricia và TEXT.](../../assets/vol3/fig_06_33_patricia_tree.png)

**Hình 33.** Một ví dụ về cây của Patricia và `TEXT`.

Tình huống được mô tả trong Hình 33 bao gồm bảy khóa, mỗi khóa bắt đầu tại một từ, cụ thể là "`THIS IS THE HOUSE THAT JACK BUILT?`" và "`IS THE HOUSE THAT`

---

<!-- [Vol. 3 | Book Page 499 | PDF Page 510] -->
<a id="page-499"></a>

`JACK BUILT?`" và $\dots$ và "`BUILT?`". Có một hạn chế quan trọng, đó là *không một khóa nào được phép là tiền tố của một khóa khác*; hạn chế này có thể được đáp ứng nếu ta kết thúc văn bản bằng một mã kết thúc văn bản duy nhất (trong trường hợp này là "`?`") không xuất hiện ở bất kỳ nơi nào khác. Cùng hạn chế đó đã ngầm có mặt trong sơ đồ trie của Thuật toán T, nơi "`⊔`" là mã kết thúc.

Cây mà Patricia sử dụng để tìm kiếm nên được chứa trong bộ nhớ truy cập ngẫu nhiên, hoặc nên được sắp xếp trên các trang như được gợi ý ở Mục 6.2.4. Nó bao gồm một nút đầu (header) và $N - 1$ nút, trong đó các nút chứa một số trường:

- `KEY`, một con trỏ trỏ tới văn bản. Trường này phải dài ít nhất $\lg C$ bit, nếu văn bản chứa $C$ ký tự. Trong Hình 33, các từ được hiển thị bên trong mỗi nút thực chất sẽ được biểu diễn bởi các con trỏ trỏ tới văn bản; chẳng hạn, thay vì "`(JACK)`", nút sẽ chứa số 24 (chỉ vị trí bắt đầu của "`JACK BUILT?`" trong xâu văn bản).
- `LLINK` và `RLINK`, các con trỏ bên trong cây. Các trường này phải dài ít nhất $\lg N$ bit.
- `LTAG` và `RTAG`, các trường một-bit cho biết liệu `LLINK` và `RLINK`, một cách tương ứng, là các con trỏ trỏ tới các nút con hay tới các nút tổ tiên của nút đó. Các đường chấm chấm trong Hình 33 tương ứng với các con trỏ có bit `TAG` bằng 1.
- `SKIP`, một số cho biết cần nhảy qua bao nhiêu bit khi tìm kiếm, như được giải thích dưới đây. Trường này cần đủ lớn để chứa số $k$ lớn nhất sao cho mọi khóa có tiền tố $\sigma$ đều trùng nhau ở $k$ bit tiếp theo sau $\sigma$, đối với một xâu $\sigma$ nào đó là tiền tố của ít nhất hai khóa khác nhau; trong thực tế, ta thường có thể giả thiết rằng $k$ không quá lớn, và một thông báo lỗi có thể được đưa ra nếu kích thước của trường `SKIP` bị vượt quá. Các trường `SKIP` được thể hiện dưới dạng các con số bên trong mỗi nút khác nút đầu của Hình 33.

Nút đầu chỉ chứa các trường `KEY`, `LLINK`, và `LTAG`.

Một phép tìm kiếm trong cây của Patricia được tiến hành như sau: Giả sử ta đang tra từ `THE` (mẫu bit `10111 01000 00101`). Ta bắt đầu bằng cách nhìn vào trường `SKIP` của nút gốc $\alpha$, trường này bảo ta kiểm tra bit 1 của đối số. Bit đó là 1, vì vậy ta di chuyển sang phải. Trường `SKIP` ở nút tiếp theo, $\gamma$, bảo ta nhìn vào bit thứ $1 + 11 = 12$ của đối số. Bit này là 0, nên ta di chuyển sang trái. Trường `SKIP` của nút tiếp theo, $\epsilon$, bảo ta nhìn vào bit thứ $(12 + 1)$, có giá trị là 1; bây giờ ta thấy $\text{RTAG} = 1$, do đó ta quay lại nút $\gamma$, nút này dẫn chiếu ta tới `TEXT`. Đường đi tìm kiếm mà ta vừa thực hiện sẽ xảy ra đối với bất kỳ đối số nào có mẫu bit là `1xxxx xxxxx x01...`, và ta phải kiểm tra xem nó có khớp với khóa duy nhất bắt đầu bằng mẫu đó, tức là `THE`, hay không.

Mặt khác, giả sử rằng ta đang tìm kiếm bất kỳ hoặc tất cả các khóa bắt đầu bằng `TH`. Quá trình tìm kiếm bắt đầu như trên, nhưng rốt cuộc nó cố gắng nhìn vào bit thứ 12 (không tồn tại) của đối số dài 10 bit. Tại thời điểm này ta so sánh đối số với `TEXT` tại vị trí được chỉ định trong nút hiện hành (trong trường hợp này là nút $\gamma$). Nếu không khớp, đối số không phải là phần mở đầu của bất kỳ khóa nào; nhưng nếu khớp, đối số là phần mở đầu của mọi khóa được biểu diễn bởi các liên kết chấm chấm trong nút $\gamma$ và các nút hậu duệ của nó (cụ thể là `THIS`, `THAT`, `THE`).

---

<!-- [Vol. 3 | Book Page 500 | PDF Page 511] -->
<a id="page-500"></a>

Quá trình tìm kiếm có thể được trình bày chi tiết và chính xác hơn theo cách dưới đây.

**Thuật toán P** (*Patricia*). Cho một mảng `TEXT` và một cây có các trường `KEY`, `LLINK`, `RLINK`, `LTAG`, `RTAG`, và `SKIP` như mô tả ở trên, thuật toán này xác định xem có hay không một khóa trong `TEXT` bắt đầu bằng một đối số chỉ định $K$. (Nếu tồn tại $r$ khóa như vậy, với $r \ge 1$, sau đó ta có thể định vị tất cả chúng trong $O(r)$ bước; xem bài tập 14.) Ta giả thiết rằng có ít nhất một khóa hiện diện.

- **P1.** [Khởi tạo.] Đặt $\text{P} \leftarrow \text{HEAD}$ và $j \leftarrow 0$. (Biến `P` là một con trỏ sẽ di chuyển xuống dưới cây, và $j$ là một biến đếm sẽ chỉ định các vị trí bit của đối số.) Đặt $n \leftarrow \text{số bit trong } K$.
- **P2.** [Sang trái.] Đặt $\text{Q} \leftarrow \text{P}$ và $\text{P} \leftarrow \text{LLINK(Q)}$. Nếu $\text{LTAG(Q)} = 1$, chuyển sang bước P6.
- **P3.** [Nhảy qua các bit.] (Tại điểm này ta biết rằng nếu $j$ bit đầu tiên của $K$ khớp với bất kỳ khóa nào đi nữa, thì chúng khớp với khóa bắt đầu tại `KEY(P)`.) Đặt $j \leftarrow j + \text{SKIP(P)}$. Nếu $j > n$, chuyển sang bước P6.
- **P4.** [Kiểm tra bit.] (Tại điểm này ta biết rằng nếu $j - 1$ bit đầu tiên của $K$ khớp với bất kỳ khóa nào, thì chúng khớp với khóa bắt đầu tại `KEY(P)`.) Nếu bit thứ $j$ của $K$ là 0, chuyển sang bước P2, ngược lại chuyển sang bước P5.
- **P5.** [Sang phải.] Đặt $\text{Q} \leftarrow \text{P}$ và $\text{P} \leftarrow \text{RLINK(Q)}$. Nếu $\text{RTAG(Q)} = 0$, chuyển sang bước P3.
- **P6.** [So sánh.] (Tại điểm này ta biết rằng nếu $K$ khớp với bất kỳ khóa nào, thì nó khớp với khóa bắt đầu tại `KEY(P)`.) So sánh $K$ với khóa bắt đầu tại vị trí `KEY(P)` trong mảng `TEXT`. Nếu chúng bằng nhau (tính đến $n$ bit, tức độ dài của $K$), thuật toán kết thúc thành công; nếu không bằng nhau, nó kết thúc không thành công. $\blacksquare$

Bài tập 15 chỉ ra cách xây dựng cây của Patricia ngay từ đầu. Ta cũng có thể nối thêm vào văn bản và chèn các khóa mới, miễn là phần tư liệu văn bản mới luôn kết thúc bằng một ký hiệu phân cách duy nhất (chẳng hạn, một ký hiệu kết thúc văn bản theo sau bởi một số thứ tự).

Patricia hơi lắt léo một chút, và nàng đòi hỏi sự săm soi kỹ lưỡng trước khi toàn bộ vẻ đẹp của nàng được hé lộ.
 
**Phân tích các thuật toán.** Ta sẽ khép lại mục này bằng cách thực hiện một nghiên cứu toán học về các trie, các cây tìm kiếm số, và Patricia. Một bản tóm tắt các hệ quả chính của những phân tích này xuất hiện ở ngay phần cuối.

Trước hết ta hãy xét trường hợp các trie nhị phân, tức là các trie với $M = 2$. Hình 34 cho thấy trie nhị phân được tạo thành khi mười sáu khóa từ các ví dụ sắp xếp ở Chương 5 được xem như các số nhị phân 10 bit. (Các khóa được hiển thị theo ký hiệu bát phân, sao cho ví dụ *1144* biểu diễn số 10 bit $612 = (1001100100)_2$.) Giống như trong Thuật toán T, ta dùng trie để lưu trữ thông tin về các bit dẫn đầu của các khóa cho đến khi đạt tới điểm đầu tiên mà tại đó khóa được xác định duy nhất; khi ấy khóa được ghi lại đầy đủ.

Nếu so sánh Hình 34 với Bảng 5.2.2–3, một mối liên hệ đáng kinh ngạc giữa bộ nhớ trie và sắp xếp đổi chỗ theo cơ số (radix exchange sorting) sẽ được hé lộ. (Mà nghĩ lại, có lẽ mối liên hệ này là hiển nhiên.) 22 nút của Hình 34 tương ứng chính xác với 22
 
---

<!-- [Vol. 3 | Book Page 501 | PDF Page 512] -->
<a id="page-501"></a>

![Hình 34. Ví dụ về một trie nhị phân ngẫu nhiên.](../../assets/vol3/fig_06_34_random_binary_trie.png)

**Hình 34.** Ví dụ về một trie nhị phân ngẫu nhiên.

giai đoạn phân hoạch trong Bảng 5.2.2–3, với nút thứ $p$ theo thứ tự trước (preorder) tương ứng với Giai đoạn $p$. Số lần kiểm tra bit trong một giai đoạn phân hoạch bằng số lượng khóa bên trong nút tương ứng và các trie con của nó; do đó ta có thể phát biểu kết quả sau đây.

**Định lý T.** *Nếu $N$ số nhị phân phân biệt được đưa vào một trie nhị phân như mô tả ở trên, thì* (i) *số nút của trie bằng số giai đoạn phân hoạch cần thiết nếu các số này được sắp xếp bằng phương pháp đổi chỗ theo cơ số; và* (ii) *số lần kiểm tra bit trung bình cần thiết để truy hồi một khóa bằng Thuật toán T bằng $1/N$ lần số lần kiểm tra bit cần thiết bởi phép sắp xếp đổi chỗ theo cơ số.* $\blacksquare$

Nhờ định lý này, ta có thể tận dụng toàn bộ bộ máy toán học đã được phát triển cho sắp xếp đổi chỗ theo cơ số ở Mục 5.2.2. Chẳng hạn, nếu ta giả thiết rằng các khóa của ta là những số thực ngẫu nhiên có độ chính xác vô hạn phân phối đều giữa $0$ và $1$, số lần kiểm tra bit cần thiết để truy hồi sẽ là $\lg N + \gamma/\ln 2 + 1/2 + \delta(N) + O(N^{-1})$, và số nút trie sẽ là $N/\ln 2 + N\bar{\delta}(N) + O(1)$. Ở đây $\delta(N)$ và $\bar{\delta}(N)$ là các hàm phức tạp có thể bỏ qua vì giá trị tuyệt đối của chúng luôn nhỏ hơn $10^{-6}$ (xem bài tập 5.2.2–38 và 5.2.2–48).

Tất nhiên vẫn còn nhiều việc phải làm, bởi vì ta cần tổng quát hóa từ các trie nhị phân sang các trie $M$-phân. Ở đây ta sẽ chỉ mô tả điểm xuất phát của các khảo sát, nhường lại các chi tiết bổ ích cho phần bài tập.

Gọi $A_N$ là số nút trong trung bình trong một trie tìm kiếm $M$-phân ngẫu nhiên chứa $N$ khóa. Khi đó $A_0 = A_1 = 0$, và với $N \ge 2$ ta có
$$A_N = 1 + \sum_{k_1 + \dots + k_M = N} \left( \frac{N!}{k_1! \dots k_M!} M^{-N} \right) (A_{k_1} + \dots + A_{k_M}), \tag{3}$$

---

<!-- [Vol. 3 | Book Page 502 | PDF Page 513] -->
<a id="page-502"></a>

vì $N! M^{-N}/k_1! \dots k_M!$ là xác suất để $k_1$ khóa nằm trong trie con thứ nhất, $\dots$, $k_M$ khóa nằm trong trie con thứ $M$. Phương trình này có thể được viết lại thành
$$\begin{aligned}
A_N &= 1 + M^{1-N} \sum_{k_1 + \dots + k_M = N} \left( \frac{N!}{k_1! \dots k_M!} \right) A_{k_1} \\
&= 1 + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} A_k, \qquad \text{với } N \ge 2,
\end{aligned} \tag{4}$$
bằng cách sử dụng tính đối xứng rồi lấy tổng theo $k_2, \dots, k_M$. Tương tự, nếu $C_N$ ký hiệu tổng số lần kiểm tra chữ số trung bình cần thiết để tra tất cả $N$ khóa trong trie, ta tìm được $C_0 = C_1 = 0$ và
$$C_N = N + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} C_k \qquad \text{với } N \ge 2. \tag{5}$$
Bài tập 17 chỉ ra cách giải quyết các hệ thức truy hồi tổng quát thuộc dạng này, và các bài tập 18–25 xây dựng lý thuyết tương ứng về các trie ngẫu nhiên. [Việc phân tích $A_N$ lần đầu tiên được tiếp cận từ một góc độ khác bởi L. R. Johnson và M. H. McAndrew, *IBM J. Res. and Devel.* **8** (1964), 189–193, liên quan đến một thuật toán sắp xếp định hướng phần cứng tương đương.]

Nếu bây giờ ta chuyển sang nghiên cứu các cây tìm kiếm số, ta thấy rằng các công thức tuy tương tự, nhưng lại đủ khác biệt khiến ta không dễ thấy được làm thế nào để suy ra dáng điệu tiệm cận. Ví dụ, nếu $\bar{C}_N$ ký hiệu tổng số lần kiểm tra chữ số trung bình được thực hiện khi tra tất cả $N$ khóa trong một cây tìm kiếm số $M$-phân, không khó để suy ra như trên rằng $\bar{C}_0 = \bar{C}_1 = 0$, và
$$\bar{C}_{N+1} = N + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} \bar{C}_k \qquad \text{với } N \ge 0. \tag{6}$$
Phương trình này gần như giống hệt Công thức (5); nhưng sự xuất hiện của $N + 1$ thay vì $N$ ở vế trái của phương trình này đủ để làm thay đổi toàn bộ bản chất của hệ thức truy hồi, khiến cho các phương pháp ta từng dùng để nghiên cứu (5) hoàn toàn bị vô hiệu hóa.

Hãy xét trường hợp nhị phân trước. Hình 35 cho thấy cây tìm kiếm số tương ứng với mười sáu khóa ví dụ của Hình 34, khi chúng được chèn theo thứ tự sử dụng trong các ví dụ của Chương 5. Nếu ta muốn xác định số lần kiểm tra bit trung bình được thực hiện trong một phép tìm kiếm thành công ngẫu nhiên, thì đó chính là độ dài đường đi trong của cây chia cho $N$, bởi vì ta cần $l$ lần kiểm tra bit để tìm một nút ở mức $l$. Tuy nhiên, hãy lưu ý rằng số lần kiểm tra bit trung bình được thực hiện trong một phép tìm kiếm *không thành công* ngẫu nhiên lại *không* liên hệ một cách đơn giản với độ dài đường đi ngoài của cây, bởi vì các phép tìm kiếm không thành công có nhiều khả năng xảy ra tại các nút ngoài ở gần gốc hơn; cụ thể, xác suất đi tới nhánh con bên trái của nút *0075* trong Hình 35 là $\frac{1}{8}$ (giả sử các khóa có độ chính xác vô hạn), còn nhánh con bên trái của nút *0232* sẽ chỉ bắt gặp với xác suất $\frac{1}{32}$. Vì lý do này, các cây tìm kiếm số có xu hướng giữ được sự cân bằng tốt hơn so với các cây tìm kiếm nhị phân của Thuật toán 6.2.2T, khi các khóa được phân phối đều.

---

<!-- [Vol. 3 | Book Page 503 | PDF Page 514] -->
<a id="page-503"></a>

![Hình 35. Một cây tìm kiếm số ngẫu nhiên được xây dựng bởi Thuật toán D.](../../assets/vol3/fig_06_35_random_digital_search_tree.png)

**Hình 35.** Một cây tìm kiếm số ngẫu nhiên được xây dựng bởi Thuật toán D.

Ta có thể sử dụng một hàm sinh để mô tả các đặc trưng thích hợp của một cây tìm kiếm số. Nếu có $a_l$ nút trong ở mức $l$, hãy xét hàm sinh $a(z) = \sum_l a_l z^l$; chẳng hạn, hàm sinh tương ứng với Hình 35 là $a(z) = 1 + 2z + 4z^2 + 5z^3 + 4z^4$. Nếu có $b_l$ nút ngoài ở mức $l$, và nếu $b(z) = \sum_l b_l z^l$, ta có
$$b(z) = 1 + (2z - 1)a(z) \tag{7}$$
theo bài tập 6.2.1–25. Ví dụ, $1 + (2z - 1)(1 + 2z + 4z^2 + 5z^3 + 4z^4) = 3z^3 + 6z^4 + 8z^5$. Số lần kiểm tra bit trung bình được thực hiện trong một phép tìm kiếm thành công ngẫu nhiên là $a'(1)/a(1)$, vì $a'(1)$ là độ dài đường đi trong của cây và $a(1)$ là số nút trong. Số lần kiểm tra bit trung bình được thực hiện trong một phép tìm kiếm *không thành công* ngẫu nhiên là $\sum_l l b_l 2^{-l} = \frac{1}{2}b'(\frac{1}{2}) = a(\frac{1}{2})$, vì ta kết thúc tại một nút ngoài cho trước ở mức $l$ với xác suất $2^{-l}$. Số phép so sánh bằng với số lần kiểm tra bit, cộng thêm một trong trường hợp tìm kiếm thành công. Ví dụ, trong Hình 35, trung bình một phép tìm kiếm thành công sẽ mất $2\frac{9}{16}$ lần kiểm tra bit và $3\frac{9}{16}$ phép so sánh; một phép tìm kiếm không thành công sẽ mất $3\frac{7}{8}$ cho mỗi loại.

Bây giờ gọi $g_N(z)$ là hàm $a(z)$ "trung bình" cho các cây có $N$ nút; nói cách khác, $g_N(z)$ là tổng $\sum p_T a_T(z)$ lấy trên tất cả các cây tìm kiếm số nhị phân $T$ có $N$ nút trong, trong đó $a_T(z)$ là hàm sinh cho các nút trong của $T$ và $p_T$ là xác suất để $T$ xuất hiện khi $N$ số ngẫu nhiên được chèn vào bằng Thuật toán D. Khi đó số lần kiểm tra bit trung bình sẽ là $g_N'(1)/N$ trong một phép tìm kiếm thành công, và $g_N(\frac{1}{2})$ trong một phép tìm kiếm không thành công.

Ta có thể tính $g_N(z)$ bằng cách mô phỏng quá trình xây dựng cây như sau. Nếu $a(z)$ là hàm sinh cho một cây có $N$ nút, ta có thể tạo ra $N + 1$ cây từ nó bằng cách thực hiện phép chèn tiếp theo vào bất kỳ vị trí nào trong số các vị trí nút ngoài. Phép chèn đi vào một nút ngoài cho trước ở mức $l$ với xác suất $2^{-l}$; do đó tổng của các hàm sinh cho $N + 1$ cây mới, nhân với xác suất xuất hiện, là $a(z) + b(\frac{1}{2}z) = a(z) + 1 + (z - 1)a(\frac{1}{2}z)$.

---

<!-- [Vol. 3 | Book Page 504 | PDF Page 515] -->
<a id="page-504"></a>

Lấy trung bình trên tất cả các cây có $N$ nút, suy ra rằng
$$g_{N+1}(z) = g_N(z) + 1 + (z - 1)g_N\bigl(\tfrac{1}{2}z\bigr); \qquad g_0(z) = 0. \tag{8}$$
Hàm sinh tương ứng cho các nút ngoài,
$$h_N(z) = 1 + (2z - 1)g_N(z),$$
dễ thao tác hơn đôi chút, bởi vì (8) tương đương với công thức
$$h_{N+1}(z) = h_N(z) + (2z - 1)h_N\bigl(\tfrac{1}{2}z\bigr); \qquad h_0(z) = 1. \tag{9}$$
Áp dụng quy tắc này lặp đi lặp lại, ta tìm được
$$\begin{aligned}
h_{N+1}(z) &= h_{N-1}(z) + 2(2z - 1)h_{N-1}\bigl(\tfrac{1}{2}z\bigr) + (2z - 1)(z - 1)h_{N-1}\bigl(\tfrac{1}{4}z\bigr) \\
&= h_{N-2}(z) + 3(2z - 1)h_{N-2}\bigl(\tfrac{1}{2}z\bigr) + 3(2z - 1)(z - 1)h_{N-2}\bigl(\tfrac{1}{4}z\bigr) \\
&\qquad + (2z - 1)(z - 1)\bigl(\tfrac{1}{2}z - 1\bigr)h_{N-2}\bigl(\tfrac{1}{8}z\bigr)
\end{aligned}$$
và cứ tiếp tục như vậy, để rồi rốt cuộc ta có
$$h_N(z) = \sum_k \binom{N}{k} \prod_{j=0}^{k-1} (2^{1-j}z - 1); \tag{10}$$
$$g_N(z) = \sum_{k \ge 0} \binom{N}{k + 1} \prod_{j=0}^{k-1} (2^{-j}z - 1). \tag{11}$$
Ví dụ, $g_4(z) = 4 + 6(z - 1) + 4(z - 1)(\frac{1}{2}z - 1) + (z - 1)(\frac{1}{2}z - 1)(\frac{1}{4}z - 1)$. Những công thức này cho phép biểu diễn các đại lượng mà ta đang tìm kiếm dưới dạng tổng của các tích:
$$\bar{C}_N = g_N'(1) = \sum_{k \ge 0} \binom{N}{k + 2} \prod_{j=1}^k (2^{-j} - 1); \tag{12}$$
$$g_N\bigl(\tfrac{1}{2}\bigr) = \sum_{k \ge 0} \binom{N}{k + 1} \prod_{j=1}^k (2^{-j} - 1) = \bar{C}_{N+1} - \bar{C}_N. \tag{13}$$
Hoàn toàn không hề hiển nhiên chút nào rằng công thức này cho $\bar{C}_N$ lại thỏa mãn (6)!

Đáng tiếc là các biểu thức này không thích hợp cho việc tính toán hay tìm khai triển tiệm cận, bởi vì $2^{-j} - 1$ mang giá trị âm; ta nhận được các số hạng lớn và sự triệt tiêu lẫn nhau rất nhiều. Một công thức hữu ích hơn cho $\bar{C}_N$ có thể thu được bằng cách áp dụng các đồng nhất thức phân hoạch của bài tập 5.1.1–16. Ta có
$$\begin{aligned}
\bar{C}_N &= \left( \prod_{j \ge 1} (1 - 2^{-j}) \right) \sum_{k \ge 0} \binom{N}{k + 2} (-1)^k \prod_{l \ge 0} (1 - 2^{-l-k-1})^{-1} \\
&= \left( \prod_{j \ge 1} (1 - 2^{-j}) \right) \sum_{k \ge 0} \binom{N}{k + 2} (-1)^k \sum_{m \ge 0} (2^{-k-1})^m \prod_{r=1}^m (1 - 2^{-r})^{-1}
\end{aligned}$$

---

<!-- [Vol. 3 | Book Page 505 | PDF Page 516] -->
<a id="page-505"></a>

$$\begin{aligned}
&= \sum_{m \ge 0} 2^m \left( \sum_k \binom{N}{k} (-2^{-m})^k - 1 + 2^{-m}N \right) \prod_{j \ge 0} (1 - 2^{-j-m-1}) \\
&= \sum_{m \ge 0} 2^m \bigl( (1 - 2^{-m})^N - 1 + 2^{-m}N \bigr) \sum_{n \ge 0} (-2^{-m-1})^n \frac{2^{-n(n-1)/2}}{\prod_{r=1}^n (1 - 2^{-r})}.
\end{aligned} \tag{14}$$
Thoạt nhìn, công thức này có vẻ không phải là một sự cải tiến so với Công thức (12), nhưng nó có ưu điểm lớn là tổng theo $m$ hội tụ nhanh đối với mỗi $n$ cố định. Một tình huống hoàn toàn tương tự đã xảy ra đối với trường hợp trie trong các Công thức 5.2.2–(38) và 5.2.2–(39); thực vậy, nếu ta chỉ xét các số hạng của (14) với $n = 0$, ta có chính xác $N - 1$ cộng với số lần kiểm tra bit trong một trie nhị phân. Bây giờ ta có thể tiến hành thu lấy giá trị tiệm cận về cơ bản theo cùng cách thức như trước; xem bài tập 27. [Cách biến đổi trên đây phần lớn dựa trên một hướng tiếp cận do A. J. Konheim và D. J. Newman đề xuất, *Discrete Mathematics* **4** (1973), 57–63.]

![Hình 36. Patricia xây dựng cây này thay vì Hình 34.](../../assets/vol3/fig_06_36_patricia_random_tree.png)

**Hình 36.** Patricia xây dựng cây này thay vì Hình 34.

Cuối cùng, ta hãy nhìn Patricia dưới góc độ toán học. Trong trường hợp của nàng, cây nhị phân giống như trie nhị phân tương ứng trên cùng các khóa đó, nhưng được ép gọn lại với nhau (bởi vì các trường `SKIP` loại bỏ sự rẽ nhánh 1 ngả), sao cho luôn có đúng $N - 1$ nút trong và $N$ nút ngoài. Hình 36 cho thấy cây Patricia tương ứng với mười sáu khóa trong trie của Hình 34. Con số hiển thị trong mỗi nút nhánh là giá trị của `SKIP`; các khóa được chỉ ra cùng với các nút ngoài, mặc dù nút ngoài không hiện diện một cách tường minh (thực chất có một liên kết gắn thẻ trỏ tới một nút trong tham chiếu tới `TEXT`, thay cho mỗi nút ngoài). Phục vụ cho mục đích phân tích, ta có thể giả thiết rằng các nút ngoài tồn tại như được hiển thị.

Vì các phép tìm kiếm thành công với Patricia kết thúc tại các nút ngoài, số lần kiểm tra bit trung bình được thực hiện trong một phép tìm kiếm thành công ngẫu nhiên sẽ là độ dài đường đi ngoài, chia cho $N$. Nếu ta lập hàm sinh $b(z)$ cho các nút ngoài

---

<!-- [Vol. 3 | Book Page 506 | PDF Page 517] -->
<a id="page-506"></a>

như trên, đại lượng này sẽ là $b'(1)/b(1)$. Một phép tìm kiếm *không thành công* với Patricia cũng kết thúc tại một nút ngoài, nhưng được đánh trọng số với xác suất $2^{-l}$ cho các nút ngoài ở mức $l$, vì vậy số lần kiểm tra bit trung bình là $\frac{1}{2}b'(\frac{1}{2})$. Chẳng hạn, trong Hình 36 ta có $b(z) = 3z^3 + 8z^4 + 3z^5 + 2z^6$; do đó trung bình có $4\frac{1}{4}$ lần kiểm tra bit cho mỗi phép tìm kiếm thành công và $3\frac{25}{32}$ cho mỗi phép tìm kiếm không thành công.

Gọi $h_n(z)$ là hàm $b(z)$ "trung bình" cho một cây Patricia được xây dựng với $n$ nút ngoài, sử dụng các khóa phân phối đều. Hệ thức truy hồi
$$h_n(z) = 2^{1-n} \sum_k \binom{n}{k} h_k(z) \bigl(z + \delta_{kn}(1 - z)\bigr), \quad h_0(z) = 0, \quad h_1(z) = 1 \tag{15}$$
dường như không có nghiệm đơn giản. Nhưng may mắn thay, có một hệ thức truy hồi đơn giản cho độ dài đường đi ngoài trung bình $h_n'(1)$, bởi vì
$$\begin{aligned}
h_n'(1) &= 2^{1-n} \sum_k \binom{n}{k} h_k'(1) + 2^{1-n} \sum_k \binom{n}{k} k(1 - \delta_{kn}) \\
&= n - 2^{1-n}n + 2^{1-n} \sum_k \binom{n}{k} h_k'(1).
\end{aligned} \tag{16}$$
Vì hệ thức này có dạng của (6), ta có thể sử dụng các phương pháp đã phát triển để giải tìm $h_n'(1)$, và kết quả hóa ra lại nhỏ hơn đúng một lượng bằng $n$ so với số lần kiểm tra bit tương ứng trong một trie nhị phân ngẫu nhiên. Như vậy, các trường `SKIP` giúp ta tiết kiệm được khoảng một lần kiểm tra bit cho mỗi lần tìm kiếm thành công, trên dữ liệu ngẫu nhiên. (Xem bài tập 31.) Sự dư thừa của dữ liệu thực tế điển hình sẽ dẫn đến mức tiết kiệm còn lớn hơn nữa.

Khi cố gắng tìm số lần kiểm tra bit trung bình cho một phép tìm kiếm *không thành công* ngẫu nhiên bằng Patricia, ta thu được hệ thức truy hồi
$$a_n = 1 + \frac{1}{2^n - 2} \sum_{k < n} \binom{n}{k} a_k, \quad \text{với } n \ge 2; \qquad a_0 = a_1 = 0. \tag{17}$$
Ở đây $a_n = \frac{1}{2}h_n'(\frac{1}{2})$. Hệ thức này *không* có dạng của bất kỳ hệ thức truy hồi nào mà ta từng nghiên cứu, và cũng không dễ dàng biến đổi được về một hệ thức truy hồi như thế. Lý thuyết biến đổi Mellin, được giới thiệu trong Mục 5.2.2 và các tài liệu tham khảo trích dẫn ở đó, cung cấp một phương pháp cấp cao để xử lý các hệ thức truy hồi mang bản chất số. Hóa ra nghiệm của (17) có liên quan đến các số Bernoulli:
$$\frac{n a_{n-1}}{2} - n + 2 = \sum_{k=2}^{n-1} \binom{n}{k} \frac{B_k}{2^{k-1} - 1}, \qquad \text{với } n \ge 2. \tag{18}$$
Công thức này có lẽ là bài toán tiệm cận hóc búa nhất mà ta từng phải giải quyết từ trước tới nay; lời giải trong bài tập 34 là một bài ôn tập bổ ích cho nhiều điều ta đã làm trước đó, cùng với một vài bước ngoặt hơi khác biệt đôi chút.

**Tóm tắt các phân tích.** Như một kết quả của toàn bộ phần toán học phức tạp trong mục này, những sự kiện dưới đây có lẽ là đáng chú ý nhất:

a) Số lượng nút cần thiết để lưu trữ $N$ khóa ngẫu nhiên trong một trie $M$-phân, với việc phân nhánh trie dừng lại đối với các tệp con có $\le s$ khóa, là xấp xỉ $N/(s \ln M)$. Xấp xỉ này có hiệu lực cho $N$ lớn, $s$ nhỏ, và $M$ nhỏ.

---

<!-- [Vol. 3 | Book Page 507 | PDF Page 518] -->
<a id="page-507"></a>

Vì một nút trie bao gồm $M$ trường liên kết, ta sẽ chỉ cần khoảng $N/\ln M$ trường liên kết nếu ta chọn $s = M$.

b) Số lượng chữ số hoặc ký tự được kiểm tra trong một phép tìm kiếm ngẫu nhiên là xấp xỉ $\log_M N$ đối với tất cả các phương pháp được xem xét. Khi $M = 2$, các phân tích khác nhau cho ta những xấp xỉ chính xác hơn sau đây đối với số lần kiểm tra bit:

| Phương pháp | Thành công | Không thành công |
| :--- | :---: | :---: |
| Tìm kiếm trie | $\lg N + 1.33275$ | $\lg N - 0.10995$ |
| Tìm kiếm cây số | $\lg N - 1.71665$ | $\lg N - 0.27395$ |
| Patricia | $\lg N + 0.33275$ | $\lg N - 0.31875$ |

(Các xấp xỉ này đều có thể được biểu diễn theo các hằng số toán học cơ bản; chẳng hạn, $0.31875$ đại diện cho $(\ln \pi - \gamma)/\ln 2 - 1/2$.)

c) Dữ liệu "ngẫu nhiên" ở đây có nghĩa là các chữ số $M$-phân được phân phối đều, như thể các khóa là những số thực giữa $0$ và $1$ được biểu diễn theo hệ đếm cơ số $M$. Các phương pháp tìm kiếm số không nhạy cảm với thứ tự mà các khóa được đưa vào tệp (ngoại trừ Thuật toán D, vốn chỉ hơi nhạy cảm một chút với thứ tự); nhưng chúng lại rất nhạy cảm với phân phối của các chữ số. Chẳng hạn, nếu các bit $0$ phổ biến hơn nhiều so với các bit $1$, các cây sẽ trở nên lệch hơn nhiều so với trường hợp dữ liệu ngẫu nhiên được xét trong các phân tích trích dẫn ở trên. Bài tập 5.2.2–53 giải chi tiết một ví dụ về những gì xảy ra khi dữ liệu bị thiên lệch theo kiểu này.

### BÀI TẬP

**1.** [*00*] Nếu một cây (tree) có lá (leaves), thì một trie có gì?

**2.** [*20*] Hãy thiết kế một thuật toán để chèn một khóa mới vào một trie $M$-phân, sử dụng các quy ước của Thuật toán T.

**3.** [*21*] Hãy thiết kế một thuật toán để xóa một khóa khỏi một trie $M$-phân, sử dụng các quy ước của Thuật toán T.

► **4.** [*21*] Hầu hết trong số 360 mục của Bảng 1 là trống (các liên kết rỗng). Nhưng ta có thể nén bảng này vào vỏn vẹn 49 mục, bằng cách xếp chồng các mục khác trống lên các mục trống như sau:

![Bảng trie nén cho Bài tập 4](../../assets/vol3/fig_06_03_ex04_compressed_trie.png)

| Vị trí | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Mục** | | (10) | | `WAS` | `THAT` | (11) | `OF` | `BE` | `THE` | `HIS` | `WHICH` | `WITH` | `THIS` | | (12) | `ON` | `I` | `HE` | `A` | `OR` | (2) | (3) | `TO` | `HAD` | |

| Vị trí | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 | 48 | 49 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Mục** | (4) | `BUT` | (5) | (6) | `FOR` | `BY` | `IN` | `FROM` | `AND` | `NOT` | (7) | `HER` | `ARE` | `IS` | `IT` | `AS` | `AT` | (8) | | `HAVE` | (9) | | `YOU` | |

(Các nút (1), (2), $\dots$, (12) của Bảng 1 bắt đầu, một cách tương ứng, tại các vị trí 20, 19, 3, 14, 1, 17, 1, 7, 3, 20, 18, 4 bên trong bảng nén này.)

Hãy chứng minh rằng nếu thay thế Bảng 1 bằng bảng nén này, Chương trình T sẽ vẫn hoạt động, nhưng không nhanh bằng.

---

<!-- [Vol. 3 | Book Page 508 | PDF Page 519] -->
<a id="page-508"></a>

► **5.** [*M26*] (Y. N. Patt.) Các cây của Hình 31 có các chữ cái được sắp xếp theo thứ tự bảng chữ cái bên trong mỗi gia đình. Thứ tự này là không bắt buộc, và nếu ta sắp xếp lại thứ tự của các nút bên trong các gia đình trước khi xây dựng các biểu diễn cây nhị phân như (2), ta có thể đạt được phép tìm kiếm nhanh hơn. Cách sắp xếp lại nào của Hình 31 là tối ưu xét theo quan điểm này? (Hãy sử dụng các giả thiết về tần suất của Hình 32, và tìm rừng làm cực tiểu hóa thời gian tìm kiếm thành công khi nó được biểu diễn dưới dạng một cây nhị phân.)

**6.** [*15*] Cây tìm kiếm số nào sẽ thu được nếu mười lăm khóa nhị phân 4 bit $0001, 0010, 0011, \dots, 1111$ được chèn theo thứ tự tăng dần bằng Thuật toán D? (Bắt đầu với $0001$ ở gốc rồi thực hiện mười bốn phép chèn.)

► **7.** [*M26*] Nếu mười lăm khóa của bài tập 6 được chèn theo một thứ tự khác, ta có thể nhận được một cây khác. Trong tất cả $15!$ hoán vị khả dĩ của các khóa này, hoán vị nào là *tệ nhất*, theo nghĩa là nó tạo ra một cây có độ dài đường đi trong lớn nhất?

**8.** [*20*] Xét những thay đổi sau đây đối với Thuật toán D, có tác dụng loại bỏ biến $K'$: Đổi "$K'$" thành "$K$" ở cả hai chỗ trong bước D2, và xóa phép toán "$K' \leftarrow K$" khỏi bước D1. Liệu thuật toán thu được có còn hợp lệ cho việc tìm kiếm và chèn hay không?

**9.** [*21*] Hãy viết một chương trình `MIX` cho Thuật toán D, và so sánh nó với Chương trình 6.2.2T. Bạn có thể sử dụng các phép toán nhị phân như `SLB` (dịch trái AX nhị phân), `JAE` (nhảy nếu A chẵn), v.v.; và bạn cũng có thể sử dụng ý tưởng của bài tập 8 nếu nó giúp ích.

**10.** [*23*] Cho một tệp trong đó tất cả các khóa đều là các số nhị phân $n$ bit, và cho một đối số tìm kiếm $K = b_1 b_2 \dots b_n$, giả sử ta muốn tìm giá trị lớn nhất của $k$ sao cho có một khóa trong tệp bắt đầu bằng mẫu bit $b_1 b_2 \dots b_k$. Làm thế nào ta có thể thực hiện việc này một cách hiệu quả nếu tệp được biểu diễn dưới dạng
- a) một cây tìm kiếm nhị phân (Thuật toán 6.2.2T)?
- b) một trie nhị phân (Thuật toán T)?
- c) một cây tìm kiếm số nhị phân (Thuật toán D)?

**11.** [*21*] Có thể sử dụng Thuật toán 6.2.2D nguyên giữ nguyên không đổi để xóa một nút khỏi một cây tìm kiếm số hay không?

**12.** [*25*] Sau khi một phần tử ngẫu nhiên bị xóa khỏi một cây tìm kiếm số ngẫu nhiên được xây dựng bởi Thuật toán D, liệu cây kết quả có còn ngẫu nhiên hay không? (Xem bài tập 11 và Định lý 6.2.2H.)

**13.** [*20*] (*Tìm kiếm số $M$-phân.*) Hãy giải thích làm thế nào các Thuật toán T và D có thể được kết hợp thành một thuật toán tổng quát hóa mà về cơ bản giống hệt như Thuật toán D khi $M = 2$. Những thay đổi nào sẽ được thực hiện đối với Bảng 1, nếu thuật toán của bạn được sử dụng cho $M = 30$?

► **14.** [*25*] Hãy thiết kế một thuật toán hiệu quả có thể được thực hiện ngay sau khi Thuật toán P vừa kết thúc thành công, nhằm định vị *tất cả* các vị trí mà $K$ xuất hiện trong `TEXT`.

**15.** [*28*] Hãy thiết kế một thuật toán hiệu quả có thể được dùng để xây dựng cây được sử dụng bởi Patricia, hoặc để chèn các tham chiếu `TEXT` mới vào một cây hiện có. Thuật toán chèn của bạn chỉ được phép tham chiếu tới mảng `TEXT` tối đa hai lần.

**16.** [*22*] Tại sao đối với Patricia việc đặt ra hạn chế rằng không có khóa nào là tiền tố của một khóa khác lại là điều đáng mong muốn?

**17.** [*M25*] Hãy tìm một cách biểu diễn nghiệm của hệ thức truy hồi
$$x_0 = x_1 = 0, \qquad x_n = a_n + m^{1-n} \sum_k \binom{m}{k} (m - 1)^{n-k} x_k, \qquad n \ge 2,$$
theo các biến đổi nhị thức, bằng cách tổng quát hóa kỹ thuật của bài tập 5.2.2–36.

---

<!-- [Vol. 3 | Book Page 509 | PDF Page 520] -->
<a id="page-509"></a>

**18.** [*M21*] Sử dụng kết quả của bài tập 17 để biểu diễn các nghiệm của (4) và (5) theo các hàm $U_n$ và $V_n$ tương tự như các hàm được định nghĩa trong bài tập 5.2.2–38.

**19.** [*HM23*] Tìm giá trị tiệm cận của hàm
$$K(n, s, m) = \sum_{k \ge 2} \binom{n}{k} \binom{k}{s} \frac{(-1)^k}{m^{k-1} - 1}$$
đến độ chính xác $O(1)$ khi $n \to \infty$, với $s \ge 0$ và $m > 1$ cố định. [Trường hợp $s = 0$ đã được giải trong bài tập 5.2.2–50, và trường hợp $s = 1$, $m = 2$ đã được giải trong bài tập 5.2.2–48.]

► **20.** [*M30*] Xét bộ nhớ trie $M$-phân trong đó ta sử dụng tìm kiếm tuần tự bất cứ khi nào đi tới một tệp con có $s$ khóa trở xuống. (Thuật toán T là trường hợp đặc biệt $s = 1$.) Hãy áp dụng kết quả của các bài tập trước để phân tích
- a) số lượng nút trie trung bình;
- b) số lần kiểm tra chữ số hoặc ký tự trung bình trong một phép tìm kiếm thành công; và
- c) số phép so sánh trung bình được thực hiện trong một phép tìm kiếm thành công.

Hãy phát biểu câu trả lời của bạn dưới dạng các công thức tiệm cận khi $N \to \infty$, với $M$ và $s$ cố định; câu trả lời cho (a) phải chính xác đến sai số trong khoảng $O(1)$, và câu trả lời cho (b) và (c) phải chính xác đến sai số trong khoảng $O(N^{-1})$. [Khi $M = 2$, phân tích này cũng áp dụng cho phép sắp xếp đổi chỗ theo cơ số cải biên, trong đó các tệp con có kích thước $\le s$ được sắp xếp bằng phương pháp chèn.]

**21.** [*M25*] Có bao nhiêu nút, trong một trie $M$-phân ngẫu nhiên chứa $N$ khóa, có một con trỏ rỗng tại mục bảng 0? (Chẳng hạn, 9 trong số 12 nút ở Bảng 1 có một con trỏ rỗng tại vị trí "`⊔`". Từ "ngẫu nhiên" trong bài tập này như thường lệ có nghĩa là các chữ số của các khóa được phân phối đều giữa $0$ và $M - 1$.)

**22.** [*M25*] Có bao nhiêu nút trie nằm ở mức $l$ của một trie $M$-phân ngẫu nhiên chứa $N$ khóa, với $l = 0, 1, 2, \dots$?

**23.** [*M26*] Trung bình có bao nhiêu lần kiểm tra chữ số được thực hiện trong một phép tìm kiếm *không thành công* trên một trie $M$-phân chứa $N$ khóa ngẫu nhiên?

**24.** [*M30*] Xét một trie $M$-phân đã được biểu diễn dưới dạng một rừng (xem Hình 31). Hãy tìm các biểu thức chính xác và tiệm cận cho
- a) số lượng nút trung bình trong rừng;
- b) số lần trung bình mà phép gán "$\text{P} \leftarrow \text{RLINK(P)}$" được thực hiện trong một phép tìm kiếm thành công ngẫu nhiên.

► **25.** [*M24*] Các phép biến đổi toán học tìm giá trị tiệm cận trong mục này khá khó khăn, đòi hỏi lý thuyết hàm biến phức, bởi vì ta muốn thu được nhiều hơn chỉ là số hạng dẫn đầu của dáng điệu tiệm cận (và số hạng thứ hai về bản chất rất phức tạp). Mục đích của bài tập này là chỉ ra rằng các phương pháp sơ cấp là đủ tốt để suy ra một số kết quả dưới dạng yếu hơn.
- a) Chứng minh bằng quy nạp rằng nghiệm của (4) thỏa mãn $A_N \le M(N - 1)/(M - 1)$.
- b) Đặt $D_N = C_N - N H_{N-1}/\ln M$, trong đó $C_N$ được định nghĩa bởi (5). Chứng minh rằng $D_N = O(N)$; do đó $C_N = N \log_M N + O(N)$. [*Gợi ý:* Sử dụng (a) và Định lý 1.2.7A.]

**26.** [*23*] Hãy xác định giá trị của tích vô hạn
$$\bigl(1 - \tfrac{1}{2}\bigr)\bigl(1 - \tfrac{1}{4}\bigr)\bigl(1 - \tfrac{1}{8}\bigr)\bigl(1 - \tfrac{1}{16}\bigr)\dots$$
chính xác đến năm chữ số thập phân, bằng cách tính tay. [*Gợi ý:* Xem bài tập 5.1.1–16.]

**27.** [*HM31*] Giá trị tiệm cận của $\bar{C}_N$, như được cho bởi (14), chính xác đến sai số trong khoảng $O(1)$ là bao nhiêu?

---

<!-- [Vol. 3 | Book Page 510 | PDF Page 521] -->
<a id="page-510"></a>

**28.** [*HM26*] Tìm số lần kiểm tra chữ số trung bình tiệm cận khi tìm kiếm trong một cây tìm kiếm số $M$-phân ngẫu nhiên, với $M \ge 2$ tổng quát. Hãy xét cả tìm kiếm thành công lẫn không thành công, và đưa ra câu trả lời của bạn chính xác đến sai số trong khoảng $O(N^{-1})$.

**29.** [*HM40*] Số lượng nút trung bình tiệm cận, trong một cây tìm kiếm số $M$-phân, mà tại đó cả $M$ liên kết đều rỗng là bao nhiêu? (Ta có thể tiết kiệm không gian bộ nhớ bằng cách loại bỏ những nút như vậy; xem bài tập 13.)

**30.** [*M24*] Chứng minh rằng hàm sinh Patricia $h_n(z)$ được định nghĩa trong (15) có thể được biểu diễn dưới dạng khá kinh khủng sau:
$$n \sum_{m \ge 1} z^m \left( \sum_{\substack{a_1 + \dots + a_m = n - 1 \\ a_1, \dots, a_m \ge 1}} \binom{n - 1}{a_1, \dots, a_m} \frac{1}{(2^{a_1} - 1)(2^{a_1+a_2} - 1)\dots(2^{a_1+\dots+a_m} - 1)} \right).$$
[Như vậy, nếu có một công thức đơn giản cho $h_n(z)$, ta sẽ có thể rút gọn biểu thức khá cồng kềnh này.]

**31.** [*M21*] Giải hệ thức truy hồi (16).

**32.** [*M21*] Giá trị trung bình của tổng tất cả các trường `SKIP` trong một cây Patricia ngẫu nhiên có $N - 1$ nút trong là bao nhiêu?

**33.** [*M30*] Chứng minh rằng (18) là một nghiệm của hệ thức truy hồi (17). [*Gợi ý:* Xét hàm sinh $A(z) = \sum_{n \ge 0} a_n z^n / n!$.]

**34.** [*HM40*] Mục đích của bài tập này là tìm dáng điệu tiệm cận của (18).
- a) Chứng minh rằng, nếu $n \ge 2$,
$$\frac{1}{n} \sum_{2 \le k < n} \binom{n}{k} \frac{B_k}{2^{k-1} - 1} = \sum_{j \ge 1} \left( \frac{1^{n-1} + 2^{n-1} + \dots + (2^j - 1)^{n-1}}{2^{j(n-1)}} - \frac{2^j}{n} + \frac{1}{2} \right).$$
- b) Chỉ ra rằng biểu thức dưới dấu tổng ở (a) xấp xỉ bằng $1/(e^x - 1) - 1/x + 1/2$, trong đó $x = n/2^j$; tổng thu được bằng tổng ban đầu cộng với $O(n^{-1})$.
- c) Chứng minh rằng
$$\frac{1}{e^x - 1} - \frac{1}{x} + \frac{1}{2} = \frac{1}{2\pi i} \int_{-\frac{1}{2} - i\infty}^{-\frac{1}{2} + i\infty} \zeta(z)\Gamma(z)x^{-z}\,dz, \qquad \text{với số thực } x > 0.$$
- d) Do đó tổng bằng
$$\frac{1}{2\pi i} \int_{-\frac{1}{2} - i\infty}^{-\frac{1}{2} + i\infty} \frac{\zeta(z)\Gamma(z)n^{-z}}{2^{-z} - 1}\,dz + O(n^{-1});$$
hãy tính tích phân này.

► **35.** [*M20*] Xác suất để cây của Patricia trên năm khóa có dạng

![Cây Patricia trên năm khóa với các trường SKIP a, b, c, d](../../assets/vol3/fig_06_03_ex35_patricia_tree.png)

với các trường `SKIP` $a, b, c, d$ như hình vẽ là bao nhiêu? (Giả sử rằng các khóa có các bit ngẫu nhiên độc lập, và đưa ra câu trả lời của bạn dưới dạng một hàm theo $a, b, c,$ và $d$.)

---

<!-- [Vol. 3 | Book Page 511 | PDF Page 522] -->
<a id="page-511"></a>

**36.** [*M25*] Có năm cây nhị phân có ba nút trong. Nếu ta xét tần suất mà từng cây cụ thể trong số này xuất hiện làm cây tìm kiếm trong các thuật toán khác nhau, đối với dữ liệu ngẫu nhiên, ta tìm thấy các xác suất khác nhau sau đây:

![Năm cây nhị phân có ba nút trong](../../assets/vol3/fig_06_03_ex36_five_trees.png)

| Thuật toán | Cây 1 | Cây 2 | Cây 3 | Cây 4 | Cây 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Tìm kiếm cây (Thuật toán 6.2.2T) | $\dfrac{1}{6}$ | $\dfrac{1}{6}$ | $\dfrac{1}{3}$ | $\dfrac{1}{6}$ | $\dfrac{1}{6}$ |
| Tìm kiếm cây số (Thuật toán D) | $\dfrac{1}{8}$ | $\dfrac{1}{8}$ | $\dfrac{1}{2}$ | $\dfrac{1}{8}$ | $\dfrac{1}{8}$ |
| Patricia (Thuật toán P) | $\dfrac{1}{7}$ | $\dfrac{1}{7}$ | $\dfrac{3}{7}$ | $\dfrac{1}{7}$ | $\dfrac{1}{7}$ |

(Lưu ý rằng cây tìm kiếm số có xu hướng cân bằng thường xuyên hơn các cây khác.) Trong bài tập 6.2.2–5 ta đã tìm thấy rằng xác suất của một cây trong thuật toán tìm kiếm cây là $\prod(1/s(x))$, trong đó tích được lấy trên tất cả các nút trong $x$, và $s(x)$ là số nút trong nằm trong cây con có gốc tại $x$. Hãy tìm các công thức tương tự cho xác suất của một cây trong trường hợp (a) Thuật toán D; (b) Thuật toán P.

► **37.** [*M22*] Xét một cây nhị phân có $b_l$ nút ngoài ở mức $l$. Nội dung chính văn nhận xét rằng thời gian chạy cho việc tìm kiếm không thành công trong các cây tìm kiếm số không liên hệ trực tiếp với độ dài đường đi ngoài $\sum l b_l$, mà thay vào đó về cơ bản nó tỷ lệ với *độ dài đường đi ngoài cải biên* $\sum l b_l 2^{-l}$. Hãy chứng minh hoặc bác bỏ: Độ dài đường đi ngoài cải biên nhỏ nhất, xét trên tất cả các cây có $N$ nút ngoài, đạt được khi tất cả các nút ngoài xuất hiện trên tối đa hai mức kề nhau. (Xem bài tập 5.3.1–20.)

**38.** [*M40*] Hãy phát triển một thuật toán tìm cây $n$ nút có giá trị nhỏ nhất của $\alpha \cdot (\text{độ dài đường đi trong}) + \beta \cdot (\text{độ dài đường đi ngoài cải biên})$, với $\alpha$ và $\beta$ cho trước, theo nghĩa của bài tập 37.

**39.** [*M43*] Hãy phát triển một thuật toán tìm các cây tìm kiếm số tối ưu, tương tự như các cây tìm kiếm nhị phân tối ưu được xét trong Mục 6.2.2.

► **40.** [*25*] Cho $a_0 a_1 a_2 \dots$ là một dãy nhị phân tuần hoàn với $a_{N+k} = a_k$ với mọi $k \ge 0$. Hãy chứng minh rằng có một cách biểu diễn bất kỳ dãy cố định nào thuộc loại này trong $O(N)$ ô nhớ, sao cho thao tác sau đây có thể được thực hiện chỉ trong $O(N)$ bước: Cho bất kỳ mẫu nhị phân $b_0 b_1 \dots b_{n-1}$ nào, hãy xác định tần suất mẫu đó xuất hiện trong chu kỳ (tức là, tìm xem có bao nhiêu giá trị của $p$ tồn tại với $0 \le p < N$ và $b_k = a_{p+k}$ với $0 \le k < n$). Độ dài $n$ của mẫu cũng như bản thân mẫu đều có thể thay đổi. Giả thiết rằng mỗi ô nhớ đủ lớn để chứa các số nguyên tùy ý giữa $0$ và $N$. [*Gợi ý:* Xem bài tập 14.]

**41.** [*HM28*] Đây là một ứng dụng vào lý thuyết nhóm. Gọi $G$ là nhóm tự do trên các chữ cái $\{a_1, \dots, a_n\}$, tức là tập hợp tất cả các xâu $\alpha = b_1 \dots b_r$, trong đó mỗi $b_i$ là một trong các $a_j$ hoặc $a_j^-$ và không có cặp liền kề $a_j a_j^-$ hay $a_j^- a_j$ nào xuất hiện. Nghịch đảo của $\alpha$ là $b_r^- \dots b_1^-$, và ta nhân hai xâu như vậy bằng cách ghép nối chúng lại và giản ước các cặp nghịch đảo liền kề. Gọi $H$ là nhóm con của $G$ sinh bởi các xâu $\{\beta_1, \dots, \beta_p\}$, tức là tập hợp tất cả các phần tử của $G$ có thể viết được dưới dạng tích của các $\beta$ và các nghịch đảo của chúng. Theo một định lý nổi tiếng của Jakob Nielsen (xem Marshall Hall, *The Theory of Groups* (New

---

<!-- [Vol. 3 | Book Page 512 | PDF Page 523] -->
<a id="page-512"></a>

York: Macmillan, 1959), Chương 7), ta luôn có thể tìm được các phần tử sinh $\theta_1, \dots, \theta_m$ của $H$, với $m \le p$, có tính chất là ký tự ở chính giữa của $\theta_i$ (hoặc ít nhất một trong hai ký tự trung tâm của $\theta_i$ nếu nó có độ dài chẵn) không bao giờ bị giản ước trong các biểu thức $\theta_i \theta_j^e$ hoặc $\theta_j^e \theta_i$, $e = \pm 1$, trừ khi $j = i$ và $e = -1$. Tính chất này hàm ý rằng có một thuật toán đơn giản để kiểm tra xem một phần tử tùy ý của $G$ có thuộc $H$ hay không: Ghi lại $2m$ khóa $\theta_1, \dots, \theta_m, \theta_1^-, \dots, \theta_m^-$ vào một cây tìm kiếm định hướng ký tự, sử dụng $2n$ chữ cái $a_1, \dots, a_n, a_1^-, \dots, a_n^-$. Gọi $\alpha = b_1 \dots b_r$ là một phần tử cho trước của $G$; nếu $r = 0$, hiển nhiên $\alpha$ thuộc $H$. Ngược lại, hãy tra $\alpha$, tìm tiền tố dài nhất $b_1 \dots b_k$ khớp với một khóa. Nếu có nhiều hơn một khóa bắt đầu bằng $b_1 \dots b_k$, thì $\alpha$ không thuộc $H$; ngược lại, gọi khóa duy nhất như thế là $b_1 \dots b_k c_1 \dots c_l = \theta_i^e$, và thay $\alpha$ bằng $\theta_i^{-e}\alpha = c_l^- \dots c_1^- b_{k+1} \dots b_r$. Nếu giá trị mới này của $\alpha$ dài hơn giá trị cũ (tức là, nếu $l > k$), thì $\alpha$ không thuộc $H$; ngược lại, lặp lại quá trình trên giá trị mới của $\alpha$. Tính chất Nielsen đảm bảo rằng thuật toán này sẽ luôn dừng. Nếu rốt cuộc $\alpha$ được rút gọn về xâu rỗng, ta có thể khôi phục lại biểu diễn của $\alpha$ ban đầu dưới dạng một tích của các $\theta$.

Ví dụ, cho $\{\theta_1, \theta_2, \theta_3\} = \{bbb, b^-a^-b^-, ba^-b\}$ và $\alpha = bbabaab$. Rừng

![Rừng tìm kiếm định hướng ký tự cho phép rút gọn nhóm con Nielsen](../../assets/vol3/fig_06_03_ex41_nielsen_forest.png)

có thể được dùng cùng với thuật toán ở trên để suy ra rằng $\alpha = \theta_1 \theta_3^- \theta_1 \theta_3^- \theta_2^-$. Hãy cài đặt thuật toán này, với các $\theta$ được cho làm đầu vào cho chương trình của bạn.

**42.** [*23*] (*Nén đầu và đuôi.*) Khi một tập hợp các khóa nhị phân được sử dụng làm chỉ mục để phân hoạch một tệp lớn hơn, ta không cần lưu trữ toàn bộ các khóa. Chẳng hạn, nếu mười sáu khóa của Hình 34 được sử dụng, chúng có thể được cắt cụt ở phía bên phải ngay khi đã đưa ra đủ các chữ số để nhận diện chúng một cách duy nhất: $0000, 0001, 00100, 00101, 010, \dots, 1110001$. Những khóa bị cắt cụt này có thể được dùng để phân hoạch một tệp thành mười bảy phần, trong đó ví dụ phần thứ năm bao gồm tất cả các khóa bắt đầu bằng $0011$ hoặc $010$, và phần cuối cùng chứa tất cả các khóa bắt đầu bằng $111001$, $11101$, hoặc $1111$. Các khóa bị cắt cụt có thể được biểu diễn gọn hơn nữa nếu ta lược bỏ tất cả các chữ số dẫn đầu chung với khóa đứng liền trước: $0000, \diamond\diamond\diamond 1, \diamond\diamond 100, \diamond\diamond\diamond\diamond 1, \diamond 10, \dots, \diamond\diamond\diamond\diamond\diamond\diamond 1$. Bit đứng ngay sau một ký hiệu $\diamond$ luôn là $1$, nên nó cũng có thể được lược bỏ. Một tệp lớn sẽ có nhiều ký hiệu $\diamond$, và ta chỉ cần lưu trữ số lượng ký hiệu $\diamond$ cùng giá trị của các bit theo sau.

Hãy chứng minh rằng tổng số bit trong tệp đã nén, không tính các ký hiệu $\diamond$ và các bit $1$ theo sau chúng, luôn bằng số lượng nút trong trie nhị phân của các khóa đó.

(Hệ quả là tổng số các bit như vậy trung bình trong toàn bộ chỉ mục là khoảng $N/\ln 2$, chỉ $1.44$ bit cho mỗi khóa. Kỹ thuật nén này đã được A. Heller và R. L. Johnsen giới thiệu cho tác giả. Thậm chí vẫn có thể nén thêm được nữa, bởi vì ta chỉ cần biểu diễn cấu trúc trie; xem Định lý 2.3.1A.)

**43.** [*HM42*] Hãy phân tích chiều cao của một trie $M$-phân ngẫu nhiên có $N$ khóa và tham số ngưỡng cắt $s$ như trong bài tập 20. (Khi $s = 1$, đây là độ dài của tiền tố chung dài nhất của $N$ từ ngẫu nhiên dài trên một bảng chữ cái $M$-phân.)

► **44.** [*30*] (J. L. Bentley và R. Sedgewick.) Hãy khám phá một biểu diễn tam phân của các trie, trong đó các liên kết trái và phải tương ứng với các nhánh ngang của (2) còn các liên kết giữa tương ứng với các nhánh đi xuống.
