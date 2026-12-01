<!-- [Vol. 1 | Book Page 348 | PDF Page 364] -->

### 2.3.3. Các cách biểu diễn khác của cây

Có nhiều cách để biểu diễn cấu trúc cây bên trong máy tính ngoài phương pháp `LLINK`–`RLINK` (con trái–anh em phải) đã được trình bày ở mục trước. Như thường lệ, việc lựa chọn cách biểu diễn thích hợp phụ thuộc rất nhiều vào loại phép toán mà ta muốn thực hiện trên các cây đó. Trong mục này ta sẽ xem xét một vài phương pháp biểu diễn cây đã được chứng minh là đặc biệt hữu ích.

Trước hết ta có thể sử dụng các kỹ thuật bộ nhớ *tuần tự* (sequential). Cũng như trong trường hợp danh sách tuyến tính, phương thức cấp phát này phù hợp nhất khi ta muốn có một biểu diễn gọn nhẹ cho một cấu trúc cây vốn sẽ không phải chịu những thay đổi động lớn lao về kích thước hay hình dáng trong quá trình thực thi chương trình. Có rất nhiều tình huống trong đó ta cần các bảng cấu trúc cây về cơ bản là cố định để tham chiếu bên trong một chương trình, và dạng mong muốn của những cây này trong bộ nhớ phụ thuộc vào cách thức mà các bảng đó sẽ được tra cứu.

Biểu diễn tuần tự phổ biến nhất của cây (và rừng) về bản chất tương ứng với việc lược bỏ các trường `LLINK`, bằng cách sử dụng việc đánh địa chỉ liên tiếp

<!-- [Vol. 1 | Book Page 349 | PDF Page 365] -->

để thay thế. Chẳng hạn, ta hãy nhìn lại rừng

$$(A(B, C(K)),\, D(E(H), F(J), G)) \tag{1}$$

đã được xét ở mục trước, có các sơ đồ cây là

![Phương trình (2): Sơ đồ cây cho rừng (1).](../../assets/vol1/fig_02_03_03_eq02.png)

$$\tag{2}$$

*Biểu diễn tuần tự theo thứ tự trước* (preorder sequential representation) có các nút xuất hiện theo thứ tự trước, với các trường `INFO`, `RLINK`, và `LTAG` trong mỗi nút:

![Phương trình (3): Biểu diễn tuần tự theo thứ tự trước.](../../assets/vol1/fig_02_03_03_eq03.png)

$$\tag{3}$$

Ở đây các `RLINK` khác rỗng được chỉ ra bằng các mũi tên, và $\text{`LTAG`} = 1$ (đối với các nút tận cùng) được chỉ ra bằng ký hiệu "$\rfloor$". `LLINK` là không cần thiết, bởi vì nó hoặc sẽ rỗng hoặc sẽ trỏ tới phần tử kế tiếp ngay sau đó trong dãy. Rất bổ ích khi so sánh $(1)$ với $(3)$.

Cách biểu diễn này có một số tính chất thú vị. Thứ nhất, tất cả các cây con của một nút đều xuất hiện ngay sau nút đó, sao cho mọi cây con bên trong rừng ban đầu đều xuất hiện thành các khối liên tiếp. [Hãy so sánh điều này với "các dấu ngoặc đơn lồng nhau" trong $(1)$ và trong Hình 20(b).] Thứ hai, hãy chú ý rằng các mũi tên `RLINK` không bao giờ cắt nhau trong $(3)$; điều này nhìn chung sẽ luôn đúng, bởi vì trong một cây nhị phân, tất cả các nút nằm giữa `X` và `RLINK(X)` theo thứ tự trước đều nằm trong cây con trái của `X`, do đó sẽ không có mũi tên hướng ra ngoài nào xuất phát từ phần đó của cây. Thứ ba, ta có thể nhận xét rằng trường `LTAG`, vốn cho biết một nút có phải là nút tận cùng hay không, là dư thừa, bởi vì ký hiệu "$\rfloor$" chỉ xuất hiện ở cuối rừng và ngay *phía trước* mỗi mũi tên chỉ xuống dưới.

Thực vậy, những nhận xét này cho thấy rằng bản thân trường `RLINK` cũng gần như dư thừa; tất cả những gì ta thực sự cần để biểu diễn cấu trúc là `RTAG` và `LTAG`. Do đó ta có thể suy ra $(3)$ từ lượng dữ liệu ít hơn nhiều:

![Phương trình (4): Biểu diễn theo thứ tự trước chỉ sử dụng RTAG, INFO, và LTAG.](../../assets/vol1/fig_02_03_03_eq04.png)

$$\tag{4}$$

Khi ta quét $(4)$ từ trái sang phải, các vị trí có $\text{`RTAG`} \ne \text{"}\rceil\text{"}$ tương ứng với các `RLINK` khác rỗng cần phải được điền vào. Mỗi lần ta đi qua một phần tử có $\text{`LTAG`} = \text{"}\rfloor\text{"}$, ta sẽ hoàn tất trường hợp gần nhất của một `RLINK` chưa hoàn chỉnh. (Do đó, vị trí của các `RLINK` chưa hoàn chỉnh có thể được lưu giữ trên một ngăn xếp.) Về thực chất, ta vừa chứng minh lại Định lý 2.3.1A một lần nữa.

Việc `RLINK` hay `LTAG` là dư thừa trong $(3)$ hầu như không giúp ích gì cho chúng ta trừ phi ta đang quét tuần tự toàn bộ rừng, bởi lẽ cần phải tính toán thêm mới suy ra được thông tin bị khuyết. Do đó ta thường cần tất cả

<!-- [Vol. 1 | Book Page 350 | PDF Page 366] -->

dữ liệu trong $(3)$. Tuy nhiên, rõ ràng là có một số không gian bị lãng phí, vì hơn một nửa số trường `RLINK` bằng $\Lambda$ đối với rừng cụ thể này. Có hai cách phổ biến để tận dụng phần không gian bị lãng phí đó:

1) Điền vào `RLINK` của mỗi nút địa chỉ nằm ngay sau cây con bên dưới nút đó. Trường này khi đó thường được gọi là "`SCOPE`" (phạm vi) thay vì `RLINK`, vì nó chỉ ra ranh giới bên phải của "tầm ảnh hưởng" (các hậu duệ) của mỗi nút. Thay vì $(3)$, ta sẽ có

![Phương trình (5): Biểu diễn tuần tự theo thứ tự trước với các liên kết SCOPE.](../../assets/vol1/fig_02_03_03_eq05.png)

$$\tag{5}$$

Các mũi tên vẫn không cắt nhau. Hơn nữa, $\text{`LTAG(X)`} = \text{"}\rfloor\text{"}$ được đặc trưng bởi điều kiện $\text{`SCOPE(X)`} = \text{`X`} + c$, trong đó $c$ là số từ máy trên mỗi nút. Một ví dụ về việc sử dụng ý tưởng `SCOPE` này xuất hiện trong bài tập 2.4–12.

2) Giảm kích thước của mỗi nút bằng cách loại bỏ trường `RLINK`, và thêm các nút "liên kết" đặc biệt ngay trước những nút mà trước đây có `RLINK` khác rỗng:

![Phương trình (6): Biểu diễn theo thứ tự trước với các nút liên kết đặc biệt.](../../assets/vol1/fig_02_03_03_eq06.png)

$$\tag{6}$$

Ở đây "$*$" chỉ các nút liên kết đặc biệt, mà trường `INFO` của chúng bằng cách nào đó đặc trưng cho chúng như những liên kết trỏ theo hướng mũi tên. Nếu các trường `INFO` và `RLINK` của $(3)$ chiếm lượng không gian xấp xỉ nhau, thì hiệu quả ròng của việc chuyển sang $(6)$ là tiêu thụ ít bộ nhớ hơn, bởi vì số lượng nút "$*$" luôn nhỏ hơn số lượng nút không phải "$*$". Biểu diễn $(6)$ có phần tương tự với một dãy lệnh trong một máy tính một địa chỉ như `MIX`, với các nút "$*$" tương ứng với các lệnh nhảy có điều kiện.

Một biểu diễn tuần tự khác tương tự với $(3)$ có thể được thiết kế bằng cách lược bỏ các `RLINK` thay vì các `LLINK`. Trong trường hợp này ta liệt kê các nút của rừng theo một thứ tự mới có thể gọi là *thứ tự gia đình* (family order) vì các thành viên của mỗi gia đình xuất hiện cùng nhau. Thứ tự gia đình đối với một rừng bất kỳ có thể được định nghĩa đệ quy như sau:

- Thăm nút gốc của cây đầu tiên.
- Duyệt các cây còn lại (theo thứ tự gia đình).
- Duyệt các cây con của nút gốc của cây đầu tiên (theo thứ tự gia đình).

(Hãy so sánh định nghĩa này với các định nghĩa về thứ tự trước và thứ tự sau ở mục trước. Thứ tự gia đình trùng khít với đảo ngược của thứ tự sau trong cây nhị phân tương ứng.)

*Biểu diễn tuần tự theo thứ tự gia đình* của các cây $(2)$ là

![Phương trình (7): Biểu diễn tuần tự theo thứ tự gia đình.](../../assets/vol1/fig_02_03_03_eq07.png)

$$\tag{7}$$

Trong trường hợp này các mục `RTAG` đóng vai trò phân giới hạn cho các gia đình. Thứ tự gia đình bắt đầu bằng cách liệt kê các nút gốc của tất cả các cây trong rừng, sau đó tiếp tục bằng cách liệt kê từng gia đình riêng lẻ, lần lượt chọn gia đình của nút xuất hiện gần đây nhất mà gia đình của nó vẫn chưa được liệt kê. Từ đó suy ra rằng các mũi tên `LLINK` sẽ

<!-- [Vol. 1 | Book Page 351 | PDF Page 367] -->

không bao giờ cắt nhau; và các tính chất khác của biểu diễn theo thứ tự trước cũng được chuyển sang theo cách tương tự.

Thay vì sử dụng thứ tự gia đình, ta cũng có thể đơn giản liệt kê các nút từ trái sang phải, mỗi lần một mức. Thứ tự này được gọi là "thứ tự mức" (level order) [xem G. Salton, *CACM* **5** (1962), 103–114], và *biểu diễn tuần tự theo thứ tự mức* của $(2)$ là

![Phương trình (8): Biểu diễn tuần tự theo thứ tự mức.](../../assets/vol1/fig_02_03_03_eq08.png)

$$\tag{8}$$

Biểu diễn này giống như $(7)$, nhưng các gia đình được chọn theo kiểu vào trước ra trước (FIFO) thay vì vào sau ra trước (LIFO). Cả $(7)$ lẫn $(8)$ đều có thể được xem là một tương tự tự nhiên, đối với cây, của cách biểu diễn tuần tự các danh sách tuyến tính.

Độc giả sẽ dễ dàng thấy cách thiết kế các thuật toán duyệt và phân tích những cây được biểu diễn tuần tự như trên, bởi lẽ thông tin `LLINK` và `RLINK` về cơ bản đều sẵn có chẳng khác nào khi ta có một cấu trúc cây liên kết đầy đủ.

Một phương pháp tuần tự khác, được gọi là *thứ tự sau kèm bậc* (postorder with degrees), hơi khác so với các kỹ thuật ở trên. Ta liệt kê các nút theo thứ tự sau và cho biết bậc của mỗi nút thay vì các liên kết:

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DEGREE`} & 0 & 0 & 1 & 2 & 0 & 1 & 0 & 1 & 0 & 3 \\
\text{`INFO`} & B & K & C & A & H & E & J & F & G & D
\end{array} \tag{9}$$

Để xem chứng minh rằng nhiêu đó là đủ để đặc trưng hóa cấu trúc cây, hãy xem bài tập 2.3.2–10. Thứ tự này rất hữu ích cho việc tính toán "từ dưới lên" (bottom-up) các hàm được định nghĩa trên các nút của một cây, như trong thuật toán sau đây.

**Thuật toán F** (*Tính một hàm định nghĩa cục bộ trên một cây*). Giả sử $f$ là một hàm trên các nút của một cây, sao cho giá trị của $f$ tại một nút $x$ chỉ phụ thuộc vào $x$ và các giá trị của $f$ trên các nút con của $x$. Thuật toán dưới đây, sử dụng một ngăn xếp phụ trợ, tính giá trị của $f$ tại mỗi nút của một rừng khác rỗng.

- **F1.** [Khởi tạo.] Đặt ngăn xếp thành rỗng, và cho `P` trỏ tới nút đầu tiên của rừng theo thứ tự sau.
- **F2.** [Tính $f$.] Đặt $d \leftarrow \text{`DEGREE(P)`}$. (Lần đầu tiên đi đến bước này, $d$ sẽ bằng $0$. Nhìn chung, khi ta tới điểm này, sẽ luôn đúng là $d$ phần tử trên cùng của ngăn xếp là $f(x_d), \dots, f(x_1)$ — tính từ đỉnh ngăn xếp xuống dưới — trong đó $x_1, \dots, x_d$ là các nút con của `NODE(P)` từ trái sang phải.) Tính $f(\text{`NODE(P)`})$, bằng cách sử dụng các giá trị $f(x_d), \dots, f(x_1)$ tìm thấy trên ngăn xếp.
- **F3.** [Cập nhật ngăn xếp.] Loại bỏ $d$ phần tử trên cùng khỏi ngăn xếp; sau đó đưa giá trị $f(\text{`NODE(P)`})$ lên đỉnh ngăn xếp.
- **F4.** [Tiến lên.] Nếu `P` là nút cuối cùng theo thứ tự sau, kết thúc thuật toán. (Khi đó ngăn xếp sẽ chứa $f(\text{root}(T_m)), \dots, f(\text{root}(T_1))$, từ đỉnh xuống đáy, trong đó $T_1, \dots, T_m$ là các cây của rừng đã cho.) Ngược lại, đặt `P` bằng nút kế tiếp của nó theo thứ tự sau (việc này đơn giản chỉ là $\text{`P`} \leftarrow \text{`P`} + 1$ trong biểu diễn $(9)$), và quay lại bước F2. $\blacksquare$

<!-- [Vol. 1 | Book Page 352 | PDF Page 368] -->

Tính đúng đắn của Thuật toán F được suy ra bằng quy nạp theo kích thước của các cây được xử lý (xem bài tập 16). Thuật toán này mang một nét tương đồng đáng kinh ngạc với thủ tục lấy đạo hàm của mục trước (Thuật toán 2.3.2D), vốn tính một hàm thuộc một loại có liên hệ mật thiết; xem bài tập 3. Cùng ý tưởng đó được sử dụng trong nhiều thường trình thông dịch liên quan đến việc tính giá trị các biểu thức số học ở ký pháp hậu tố; ta sẽ quay lại chủ đề này trong Chương 8. Xem thêm bài tập 17, nơi đưa ra một thủ tục quan trọng khác tương tự với Thuật toán F.

Như vậy ta đã thấy nhiều cách biểu diễn tuần tự khác nhau của cây và rừng. Cũng có một số dạng biểu diễn *liên kết* (linked), mà bây giờ ta sẽ xem xét.

Ý tưởng đầu tiên có liên hệ với phép biến đổi đưa $(3)$ thành $(6)$: Ta loại bỏ các trường `INFO` khỏi tất cả các nút không tận cùng và đặt thông tin này thành một nút tận cùng mới nằm ngay bên dưới nút trước đó. Chẳng hạn, các cây $(2)$ sẽ trở thành

![Phương trình (10): Các cây với INFO được chuyển xuống các nút tận cùng.](../../assets/vol1/fig_02_03_03_eq10.png)

$$\tag{10}$$

Dạng mới này cho thấy rằng ta có thể giả sử (mà không mất tính tổng quát) rằng toàn bộ `INFO` trong một cấu trúc cây chỉ xuất hiện ở các nút tận cùng của nó. Do đó trong biểu diễn cây nhị phân tự nhiên của Mục 2.3.2, các trường `LLINK` và `INFO` loại trừ lẫn nhau và chúng có thể dùng chung cùng một trường trong mỗi nút. Một nút có thể có các trường

![Định dạng nút một từ dùng chung LLINK và INFO.](../../assets/vol1/fig_02_03_03_node1.png)

trong đó dấu `LTAG` cho biết trường thứ hai có phải là một liên kết hay không. (Hãy so sánh biểu diễn này với, chẳng hạn, định dạng hai từ của $(10)$ trong Mục 2.3.2.) Bằng cách cắt giảm `INFO` từ 6 byte xuống còn 3 byte, ta có thể xếp vừa mỗi nút vào trong một từ máy. Tuy nhiên, hãy chú ý rằng bây giờ có tới 15 nút thay vì 10 nút; rừng $(10)$ tốn 15 từ bộ nhớ trong khi $(2)$ tốn 20 từ, thế nhưng biểu diễn sau có 60 byte `INFO` so với 30 byte ở biểu diễn kia. Không có sự tiết kiệm thực sự nào về không gian bộ nhớ trong $(10)$ trừ phi phần không gian `INFO` dư ra vốn đang bị bỏ phí; các `LLINK` được thay thế trong $(10)$ bị loại bỏ với cái giá phải trả là khoảng chừng ấy các `RLINK` mới trong các nút được thêm vào. Các chi tiết chính xác về sự khác biệt giữa hai cách biểu diễn được thảo luận trong bài tập 4.

Trong biểu diễn cây nhị phân tiêu chuẩn của một cây, trường `LLINK` có lẽ nên được gọi chính xác hơn là trường `LCHILD`, vì nó trỏ từ một nút cha tới nút con ngoài cùng bên trái của nó. Nút con ngoài cùng bên trái thường là nút con "út" (mới nhất) trong số các nút con trong cây, bởi vì việc chèn một nút vào phía bên trái của một gia đình dễ hơn là vào phía bên phải; vì vậy tên viết tắt `LCHILD` cũng có thể được hiểu là "nút con cuối cùng" (last child) hoặc "nút con nhỏ nhất" (least child).

<!-- [Vol. 1 | Book Page 353 | PDF Page 369] -->

Nhiều ứng dụng của cấu trúc cây đòi hỏi các tham chiếu ngược lên trên trong cây cũng thường xuyên như đi xuống dưới. Một cây nối chỉ cho ta khả năng đi ngược lên trên, nhưng tốc độ không cao; đôi khi ta có thể làm tốt hơn nếu có một liên kết thứ ba, `PARENT`, trong mỗi nút. Điều này dẫn tới một *cây liên kết ba chiều* (triply linked tree), trong đó mỗi nút có các liên kết `LCHILD`, `RLINK`, và `PARENT`. Hình 26 cho thấy một biểu diễn cây liên kết ba chiều của $(2)$. Để xem một ví dụ về việc sử dụng cây liên kết ba chiều, hãy xem Mục 2.4.

![Hình 26. Một cây liên kết ba chiều.](../../assets/vol1/fig_02_03_03_26.png)

Rõ ràng là chỉ riêng liên kết `PARENT` thôi cũng đã đủ để xác định hoàn toàn bất kỳ cây (hoặc rừng) *định hướng* nào. Bởi lẽ ta có thể vẽ được sơ đồ của cây nếu biết tất cả các liên kết hướng lên trên. Mỗi nút ngoại trừ nút gốc chỉ có đúng một nút cha, nhưng có thể có nhiều nút con; vì vậy việc đưa ra các liên kết hướng lên đơn giản hơn là các liên kết hướng xuống. Vậy tại sao ta lại không xét các liên kết hướng lên sớm hơn nhiều trong cuộc thảo luận của mình? Câu trả lời, tất nhiên, là bản thân các liên kết hướng lên tự chúng hầu như không đủ dùng trong đa số tình huống, bởi vì rất khó để nhận biết nhanh chóng xem một nút có phải là nút tận cùng hay không, hoặc để xác định vị trí bất kỳ nút con nào của nó, v.v. Tuy nhiên, có một ứng dụng rất quan trọng mà trong đó chỉ riêng các liên kết hướng lên đã là đủ: Bây giờ ta chuyển sang nghiên cứu ngắn gọn một thuật toán thanh lịch để xử lý các quan hệ tương đương, do M. J. Fischer và B. A. Galler đề xuất.

Một *quan hệ tương đương* (equivalence relation) "$\equiv$" là một quan hệ giữa các phần tử của một tập hợp các đối tượng $S$ thỏa mãn ba tính chất sau đây đối với mọi đối tượng $x$, $y$, và $z$ (không nhất thiết phân biệt) trong $S$:

- **i)** Nếu $x \equiv y$ và $y \equiv z$, thì $x \equiv z$. (Tính bắc cầu.)
- **ii)** Nếu $x \equiv y$, thì $y \equiv x$. (Tính đối xứng.)
- **iii)** $x \equiv x$. (Tính phản xạ.)

(Hãy so sánh định nghĩa này với định nghĩa về quan hệ thứ tự bộ phận trong Mục 2.2.3; các quan hệ tương đương hoàn toàn khác với các thứ tự bộ phận, mặc dù hai trong số ba tính chất định nghĩa là giống nhau.) Các ví dụ về quan hệ tương đương là quan hệ "$=$", quan hệ đồng dư (modulo $m$) đối với các số nguyên, quan hệ đồng dạng giữa các cây như được định nghĩa trong Mục 2.3.1, v.v.

<!-- [Vol. 1 | Book Page 354 | PDF Page 370] -->

Bài toán tương đương là đọc vào các cặp tương đương và sau đó xác định xem hai phần tử cụ thể có thể được chứng minh là tương đương với nhau hay không trên cơ sở các cặp đã cho. Chẳng hạn, giả sử $S$ là tập hợp $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ và giả sử ta được cho các cặp

$$1 \equiv 5, \quad 6 \equiv 8, \quad 7 \equiv 2, \quad 9 \equiv 8, \quad 3 \equiv 7, \quad 4 \equiv 2, \quad 9 \equiv 3. \tag{11}$$

Từ đó suy ra rằng, chẳng hạn, $2 \equiv 6$, vì $2 \equiv 7 \equiv 3 \equiv 9 \equiv 8 \equiv 6$. Nhưng ta không thể chỉ ra rằng $1 \equiv 6$. Trên thực tế, các cặp $(11)$ chia $S$ thành hai lớp

$$\{1, 5\} \qquad \text{và} \qquad \{2, 3, 4, 6, 7, 8, 9\}, \tag{12}$$

sao cho hai phần tử là tương đương khi và chỉ khi chúng thuộc cùng một lớp. Không khó để chứng minh rằng *bất kỳ* quan hệ tương đương nào cũng phân hoạch tập hợp $S$ của nó thành các lớp rời nhau (được gọi là các *lớp tương đương* — equivalence classes), sao cho hai phần tử là tương đương khi và chỉ khi chúng thuộc cùng một lớp.

Do đó việc giải bài toán tương đương thực chất là vấn đề theo dõi các lớp tương đương giống như $(12)$. Ta có thể bắt đầu với mỗi phần tử đứng một mình trong lớp của nó, như sau:

$$\{1\} \ \{2\} \ \{3\} \ \{4\} \ \{5\} \ \{6\} \ \{7\} \ \{8\} \ \{9\} \tag{13}$$

Bây giờ nếu ta được cho quan hệ $1 \equiv 5$, ta gộp $\{1, 5\}$ lại với nhau vào một lớp. Sau khi xử lý ba quan hệ đầu tiên $1 \equiv 5$, $6 \equiv 8$, và $7 \equiv 2$, ta sẽ biến đổi $(13)$ thành

$$\{1, 5\} \ \{2, 7\} \ \{3\} \ \{4\} \ \{6, 8\} \ \{9\}. \tag{14}$$

Tiếp theo cặp $9 \equiv 8$ sẽ gộp $\{6, 8, 9\}$ lại với nhau, v.v.

Vấn đề là tìm ra một cách tốt để biểu diễn các trạng thái như $(12)$, $(13)$, và $(14)$ bên trong máy tính sao cho ta có thể thực hiện một cách hiệu quả các phép toán hợp nhất các lớp lại với nhau và kiểm tra xem hai phần tử cho trước có nằm trong cùng một lớp hay không. Thuật toán dưới đây sử dụng các cấu trúc cây định hướng cho mục đích này: Các phần tử của $S$ trở thành các nút của một rừng định hướng; và hai nút là tương đương, như một hệ quả của các cặp tương đương đã đọc vào cho đến thời điểm hiện tại, *khi và chỉ khi chúng thuộc cùng một cây*. Phép kiểm tra này rất dễ thực hiện, vì hai phần tử nằm trong cùng một cây khi và chỉ khi chúng nằm bên dưới cùng một phần tử gốc. Hơn nữa, rất dễ hợp nhất hai cây định hướng lại với nhau, bằng cách đơn giản là gắn một cây làm một cây con mới của nút gốc của cây kia.

**Thuật toán E** (*Xử lý các quan hệ tương đương*). Giả sử $S$ là tập hợp các số $\{1, 2, \dots, n\}$, và giả sử $\text{`PARENT`}[1], \text{`PARENT`}[2], \dots, \text{`PARENT`}[n]$ là các biến nguyên. Thuật toán này đọc vào một tập hợp các quan hệ như $(11)$ và điều chỉnh bảng `PARENT` để biểu diễn một tập hợp các cây định hướng, sao cho hai phần tử là tương đương như một hệ quả của các quan hệ đã cho khi và chỉ khi chúng thuộc cùng một cây. (*Lưu ý:* Trong một tình huống tổng quát hơn, các phần tử của $S$ sẽ là những tên ký hiệu thay vì chỉ đơn giản là các số từ $1$ đến $n$; khi đó một thường trình tìm kiếm, như trong Chương 6, sẽ định vị các nút tương ứng với các phần tử của $S$, và `PARENT` sẽ là một trường trong mỗi nút. Các sửa đổi cho trường hợp tổng quát hơn này rất đơn giản.)

<!-- [Vol. 1 | Book Page 355 | PDF Page 371] -->

- **E1.** [Khởi tạo.] Đặt $\text{`PARENT`}[k] \leftarrow 0$ với $1 \le k \le n$. (Điều này có nghĩa là tất cả các cây ban đầu chỉ bao gồm một nút gốc đứng một mình, như trong $(13)$.)
- **E2.** [Nhập cặp mới.] Lấy cặp phần tử tương đương tiếp theo "$j \equiv k$" từ đầu vào. Nếu đầu vào đã hết, thuật toán kết thúc.
- **E3.** [Tìm các nút gốc.] Nếu $\text{`PARENT`}[j] > 0$, đặt $j \leftarrow \text{`PARENT`}[j]$ và lặp lại bước này. Nếu $\text{`PARENT`}[k] > 0$, đặt $k \leftarrow \text{`PARENT`}[k]$ và lặp lại bước này. (Sau thao tác này, $j$ và $k$ đã di chuyển lên tới các nút gốc của hai cây cần được làm cho tương đương với nhau. Quan hệ đầu vào $j \equiv k$ là dư thừa khi và chỉ khi lúc này ta có $j = k$.)
- **E4.** [Hợp nhất hai cây.] Nếu $j \ne k$, đặt $\text{`PARENT`}[j] \leftarrow k$. Quay lại bước E2. $\blacksquare$

Độc giả nên thử chạy thuật toán này trên đầu vào $(11)$. Sau khi xử lý $1 \equiv 5$, $6 \equiv 8$, $7 \equiv 2$, và $9 \equiv 8$, ta sẽ có

$$\begin{array}{r@{\quad}*{9}{c}}
\text{`PARENT`}[k]\text{:} & 5 & 0 & 0 & 0 & 0 & 8 & 2 & 0 & 8 \\
k\text{:} & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9
\end{array} \tag{15}$$

biểu diễn các cây

![Phương trình (16): Các cây định hướng được biểu diễn bởi (15).](../../assets/vol1/fig_02_03_03_eq16.png)

$$\tag{16}$$

Sau thời điểm này, các quan hệ còn lại của $(11)$ trở nên thú vị hơn đôi chút; xem bài tập 9.

Bài toán tương đương này phát sinh trong nhiều ứng dụng. Ta sẽ thảo luận những cải tiến đáng kể của Thuật toán E trong Mục 7.4.1, khi nghiên cứu tính liên thông của đồ thị. Một phiên bản tổng quát hơn của bài toán, phát sinh khi một trình biên dịch xử lý "các khai báo tương đương" (equivalence declarations) trong những ngôn ngữ như FORTRAN, được thảo luận trong bài tập 11.

![Hình 27. Một cấu trúc vòng.](../../assets/vol1/fig_02_03_03_27.png)

Vẫn còn nhiều cách khác nữa để biểu diễn cây trong bộ nhớ máy tính. Hãy nhớ lại rằng ta đã thảo luận ba phương pháp chính để biểu diễn danh sách tuyến tính trong Mục 2.2: biểu diễn thẳng với liên kết tận cùng $\Lambda$, danh sách liên kết vòng, và danh sách liên kết đôi. Biểu diễn của cây nhị phân không nối chỉ được mô tả trong Mục 2.3.1 tương ứng với một biểu diễn thẳng theo cả hai hướng `LLINK` và

<!-- [Vol. 1 | Book Page 356 | PDF Page 372] -->

![Hình 28. Biểu diễn đa thức sử dụng các liên kết bốn chiều. Các vùng tô bóng của các nút chỉ thông tin không liên quan trong ngữ cảnh đang xét.](../../assets/vol1/fig_02_03_03_28.png)

<!-- [Vol. 1 | Book Page 357 | PDF Page 373] -->

`RLINK`. Ta có thể thu được tám cách biểu diễn cây nhị phân khác bằng cách sử dụng độc lập bất kỳ phương pháp nào trong ba phương pháp này theo các hướng `LLINK` và `RLINK`. Chẳng hạn, Hình 27 cho thấy những gì ta nhận được nếu liên kết vòng được sử dụng theo cả hai hướng. Nếu các liên kết vòng được sử dụng xuyên suốt như trong hình vẽ, ta có cái gọi là *cấu trúc vòng* (ring structure); các cấu trúc vòng đã chứng tỏ được tính linh hoạt cao trong một số ứng dụng. Việc lựa chọn cách biểu diễn thích hợp, như mọi khi, phụ thuộc vào các kiểu chèn, xóa, và duyệt cần thiết trong các thuật toán thao tác trên những cấu trúc này. Một độc giả đã xem qua các ví dụ được đưa ra từ đầu chương đến giờ sẽ không gặp khó khăn gì trong việc hiểu cách xử lý bất kỳ cách biểu diễn bộ nhớ nào trong số đó.

Ta khép lại mục này bằng một ví dụ về các cấu trúc vòng liên kết đôi có sửa đổi được áp dụng vào một bài toán mà ta đã từng xét trước đây: số học trên đa thức. Thuật toán 2.2.4A thực hiện phép cộng một đa thức vào một đa thức khác, biết rằng hai đa thức được biểu diễn dưới dạng các danh sách vòng; nhiều thuật toán khác trong mục đó cung cấp các phép toán khác trên đa thức. Tuy nhiên, các đa thức của Mục 2.2.4 bị giới hạn ở tối đa ba biến. Khi liên quan đến các đa thức nhiều biến, việc sử dụng một cấu trúc cây thay vì một danh sách tuyến tính thường thích hợp hơn.

Một đa thức hoặc là một hằng số hoặc có dạng

$$\sum_{0 \le j \le n} g_j x^{e_j},$$

trong đó $x$ là một biến, $n > 0$, $0 = e_0 < e_1 < \cdots < e_n$, và $g_0, \dots, g_n$ là các đa thức chỉ chứa các biến đứng trước $x$ theo thứ tự bảng chữ cái; $g_1, \dots, g_n$ khác $0$. Định nghĩa đệ quy này của đa thức rất phù hợp với việc biểu diễn bằng cây như được chỉ ra trong Hình 28. Các nút có sáu trường, mà trong trường hợp máy `MIX` có thể xếp vừa vào ba từ máy:

![Phương trình (17): Định dạng nút ba từ cho đa thức trong MIX.](../../assets/vol1/fig_02_03_03_eq17.png)

$$\tag{17}$$

Ở đây `LEFT`, `RIGHT`, `UP`, và `DOWN` là các liên kết; `EXP` là một số nguyên biểu diễn số mũ; và `CV` hoặc là một hằng số (hệ số) hoặc là tên chữ cái của một biến. Nút gốc có $\text{`UP`} = \Lambda$, $\text{`EXP`} = 0$, $\text{`LEFT`} = \text{`RIGHT`} = *$ (tự trỏ vào chính nó).

Thuật toán sau đây minh họa việc duyệt, chèn, và xóa trong một cây liên kết bốn chiều như vậy, do đó rất đáng để nghiên cứu kỹ.

**Thuật toán A** (*Cộng hai đa thức*). Thuật toán này cộng `polynomial(P)` vào `polynomial(Q)`, giả sử rằng `P` và `Q` là các biến con trỏ liên kết tới các nút gốc của hai cây đa thức phân biệt có dạng như trong Hình 28. Khi kết thúc thuật toán, `polynomial(P)` sẽ không thay đổi, còn `polynomial(Q)` sẽ chứa đa thức tổng.

- **A1.** [Kiểm tra loại đa thức.] Nếu $\text{`DOWN(P)`} = \Lambda$ (tức là nếu `P` trỏ tới một hằng số), thì đặt $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ không hoặc nhiều lần cho đến khi $\text{`DOWN(Q)`} = \Lambda$

<!-- [Vol. 1 | Book Page 358 | PDF Page 374] -->

  và chuyển sang bước A3. Nếu $\text{`DOWN(P)`} \ne \Lambda$, thì nếu $\text{`DOWN(Q)`} = \Lambda$ hoặc nếu $\text{`CV(Q)`} < \text{`CV(P)`}$, chuyển sang bước A2. Ngược lại, nếu $\text{`CV(Q)`} = \text{`CV(P)`}$, đặt $\text{`P`} \leftarrow \text{`DOWN(P)`}$, $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ và lặp lại bước này; nếu $\text{`CV(Q)`} > \text{`CV(P)`}$, đặt $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ và lặp lại bước này. (Bước A1 hoặc sẽ tìm thấy hai hạng tử khớp nhau của hai đa thức hoặc sẽ xác định rằng cần phải thực hiện việc chèn một biến mới vào phần hiện tại của `polynomial(Q)`.)
- **A2.** [Chèn hướng xuống.] Lấy $\text{`R`} \Leftarrow \text{`AVAIL`}$, đặt $\text{`S`} \leftarrow \text{`DOWN(Q)`}$. Nếu $\text{`S`} \ne \Lambda$, đặt $\text{`UP(S)`} \leftarrow \text{`R`}$, $\text{`S`} \leftarrow \text{`RIGHT(S)`}$ và nếu $\text{`EXP(S)`} \ne 0$, lặp lại thao tác này cho đến khi cuối cùng $\text{`EXP(S)`} = 0$. Đặt $\text{`UP(R)`} \leftarrow \text{`Q`}$, $\text{`DOWN(R)`} \leftarrow \text{`DOWN(Q)`}$, $\text{`LEFT(R)`} \leftarrow \text{`R`}$, $\text{`RIGHT(R)`} \leftarrow \text{`R`}$, $\text{`CV(R)`} \leftarrow \text{`CV(Q)`}$ và $\text{`EXP(R)`} \leftarrow 0$. Cuối cùng, đặt $\text{`CV(Q)`} \leftarrow \text{`CV(P)`}$ và $\text{`DOWN(Q)`} \leftarrow \text{`R`}$, rồi quay lại bước A1. (Ta vừa chèn một đa thức không "giả" vào ngay bên dưới `NODE(Q)`, nhằm tạo sự ăn khớp với một đa thức tương ứng được tìm thấy bên trong cây của `P`. Các thao tác liên kết được thực hiện trong bước này khá trực tiếp và có thể dễ dàng suy ra bằng cách sử dụng các sơ đồ "trước và sau", như đã giải thích trong Mục 2.2.3.)
- **A3.** [Tìm thấy sự ăn khớp.] (Tại thời điểm này, `P` và `Q` trỏ tới các hạng tử tương ứng của hai đa thức đã cho, vì vậy phép cộng đã sẵn sàng để tiến hành.) Đặt $\text{`CV(Q)`} \leftarrow \text{`CV(Q)`} + \text{`CV(P)`}$. Nếu tổng này bằng $0$ và nếu $\text{`EXP(Q)`} \ne 0$, chuyển sang bước A8. Nếu $\text{`EXP(Q)`} = 0$, chuyển sang bước A7.
- **A4.** [Tiến sang trái.] (Sau khi cộng thành công một hạng tử, ta tìm hạng tử tiếp theo để cộng.) Đặt $\text{`P`} \leftarrow \text{`LEFT(P)`}$. Nếu $\text{`EXP(P)`} = 0$, chuyển sang bước A6. Ngược lại, đặt $\text{`Q`} \leftarrow \text{`LEFT(Q)`}$ một hoặc nhiều lần cho đến khi $\text{`EXP(Q)`} \le \text{`EXP(P)`}$. Khi đó nếu $\text{`EXP(Q)`} = \text{`EXP(P)`}$, quay lại bước A1.
- **A5.** [Chèn vào bên phải.] Lấy $\text{`R`} \Leftarrow \text{`AVAIL`}$. Đặt $\text{`UP(R)`} \leftarrow \text{`UP(Q)`}$, $\text{`DOWN(R)`} \leftarrow \Lambda$, $\text{`CV(R)`} \leftarrow 0$, $\text{`LEFT(R)`} \leftarrow \text{`Q`}$, $\text{`RIGHT(R)`} \leftarrow \text{`RIGHT(Q)`}$, $\text{`LEFT(RIGHT(R))`} \leftarrow \text{`R`}$, $\text{`RIGHT(Q)`} \leftarrow \text{`R`}$, $\text{`EXP(R)`} \leftarrow \text{`EXP(P)`}$, và $\text{`Q`} \leftarrow \text{`R`}$. Quay lại bước A1. (Ta cần chèn một hạng tử mới vào hàng hiện tại, ngay bên phải `NODE(Q)`, để khớp với một số mũ tương ứng trong `polynomial(P)`. Cũng như ở bước A2, một sơ đồ "trước và sau" sẽ làm sáng tỏ các phép toán.)
- **A6.** [Quay ngược lên trên.] (Một hàng của `polynomial(P)` lúc này đã được duyệt xong hoàn toàn.) Đặt $\text{`P`} \leftarrow \text{`UP(P)`}$.
- **A7.** [Đưa `Q` lên đúng mức.] Nếu $\text{`UP(P)`} = \Lambda$, chuyển sang bước A11; ngược lại đặt $\text{`Q`} \leftarrow \text{`UP(Q)`}$ không hoặc nhiều lần cho đến khi $\text{`CV(UP(Q))`} = \text{`CV(UP(P))`}$. Quay lại bước A4.
- **A8.** [Xóa hạng tử bằng không.] Đặt $\text{`R`} \leftarrow \text{`Q`}$, $\text{`Q`} \leftarrow \text{`RIGHT(R)`}$, $\text{`S`} \leftarrow \text{`LEFT(R)`}$, $\text{`LEFT(Q)`} \leftarrow \text{`S`}$, $\text{`RIGHT(S)`} \leftarrow \text{`Q`}$, và $\text{`AVAIL`} \Leftarrow \text{`R`}$. (Sự triệt tiêu đã xảy ra, nên một phần tử trên hàng của `polynomial(Q)` bị xóa bỏ.) Bây giờ nếu $\text{`EXP(LEFT(P))`} = 0$ và $\text{`Q`} = \text{`S`}$, chuyển sang bước A9; ngược lại quay về bước A4.
- **A9.** [Xóa đa thức hằng.] (Sự triệt tiêu đã làm cho một đa thức rút gọn về một hằng số, nên một hàng của `polynomial(Q)` bị xóa bỏ.) Đặt $\text{`R`} \leftarrow \text{`Q`}$, $\text{`Q`} \leftarrow \text{`UP(Q)`}$, $\text{`DOWN(Q)`} \leftarrow \text{`DOWN(R)`}$, $\text{`CV(Q)`} \leftarrow \text{`CV(R)`}$, và $\text{`AVAIL`} \Leftarrow \text{`R`}$. Đặt $\text{`S`} \leftarrow \text{`DOWN(Q)`}$; nếu $\text{`S`} \ne \Lambda$, đặt $\text{`UP(S)`} \leftarrow \text{`Q`}$, $\text{`S`} \leftarrow \text{`RIGHT(S)`}$, và nếu $\text{`EXP(S)`} \ne 0$, lặp lại thao tác này cho đến khi cuối cùng $\text{`EXP(S)`} = 0$.

<!-- [Vol. 1 | Book Page 359 | PDF Page 375] -->

- **A10.** [Phát hiện số không?] Nếu $\text{`DOWN(Q)`} = \Lambda$, $\text{`CV(Q)`} = 0$, và $\text{`EXP(Q)`} \ne 0$, đặt $\text{`P`} \leftarrow \text{`UP(P)`}$ và chuyển sang bước A8; ngược lại chuyển sang bước A6.
- **A11.** [Kết thúc.] Đặt $\text{`Q`} \leftarrow \text{`UP(Q)`}$ không hoặc nhiều lần cho đến khi $\text{`UP(Q)`} = \Lambda$ (nhờ đó đưa `Q` về lại nút gốc của cây). $\blacksquare$

Thuật toán này thực sự sẽ chạy nhanh hơn nhiều so với Thuật toán 2.2.4A nếu `polynomial(P)` có ít hạng tử còn `polynomial(Q)` có nhiều hạng tử, bởi vì không cần phải đi qua toàn bộ `polynomial(Q)` trong quá trình cộng. Độc giả sẽ thấy rất bổ ích nếu mô phỏng bằng tay Thuật toán A, cộng đa thức $xy - x^2 - xyz - z^3 + 3xz^3$ vào đa thức được hiển thị trong Hình 28. (Trường hợp này không nhằm minh họa tính hiệu quả của thuật toán, nhưng nó bắt thuật toán phải trải qua tất cả các bước bằng cách phô bày những tình huống khó khăn cần phải xử lý.) Để xem thêm bình luận về Thuật toán A, hãy xem bài tập 12 và 13.

Ở đây chúng tôi không hề khẳng định rằng cách biểu diễn trong Hình 28 là "tốt nhất" cho các đa thức nhiều biến; trong Chương 8 ta sẽ xem xét một định dạng khác để biểu diễn đa thức, cùng với các thuật toán số học sử dụng một ngăn xếp phụ trợ, mang lại những ưu điểm đáng kể về sự đơn giản trong khái niệm khi so sánh với Thuật toán A. Mối quan tâm chính của chúng ta đối với Thuật toán A là cách nó đại diện điển hình cho các thao tác trên những cây có nhiều liên kết.

### BÀI TẬP

1. ► $[20]$ Nếu ta chỉ có các trường `LTAG`, `INFO`, và `RTAG` (mà không có `LLINK`) trong một biểu diễn tuần tự theo thứ tự mức như $(8)$, liệu có thể khôi phục lại các `LLINK` hay không? (Nói cách khác, các `LLINK` có dư thừa trong $(8)$, giống như các `RLINK` dư thừa trong $(3)$ hay không?)

2. $[22]$ (Burks, Warren, và Wright, *Math. Comp.* **8** (1954), 53–57.) Các cây $(2)$ được lưu trữ theo *thứ tự trước* kèm bậc sẽ là

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DEGREE`} & 2 & 0 & 1 & 0 & 3 & 1 & 0 & 1 & 0 & 0 \\
\text{`INFO`} & A & B & C & K & D & E & H & F & J & G
\end{array}$$

[hãy so sánh với $(9)$, nơi thứ tự sau được sử dụng]. Hãy thiết kế một thuật toán tương tự như Thuật toán F để tính một hàm định nghĩa cục bộ trên các nút bằng cách đi từ phải sang trái trong biểu diễn này.

3. ► $[24]$ Hãy sửa đổi Thuật toán 2.3.2D sao cho nó tuân theo các ý tưởng của Thuật toán F, đặt các đạo hàm mà nó tính được dưới dạng kết quả trung gian lên một ngăn xếp, thay vì ghi lại vị trí của chúng theo một kiểu bất thường như được làm ở bước D3 (và D4). (Xem bài tập 2.3.2–21.) Ngăn xếp có thể được duy trì bằng cách sử dụng trường `RLINK` ở nút gốc của mỗi đạo hàm.

4. $[18]$ Các cây $(2)$ chứa 10 nút, năm trong số đó là nút tận cùng. Việc biểu diễn các cây này theo kiểu cây nhị phân thông thường đòi hỏi 10 trường `LLINK` và 10 trường `RLINK` (mỗi nút một cặp). Việc biểu diễn các cây này dưới dạng $(10)$, nơi `LLINK` và `INFO` dùng chung cùng một không gian trong một nút, đòi hỏi 5 `LLINK` và 15 `RLINK`. Có 10 trường `INFO` trong mỗi trường hợp.

Cho một rừng gồm $n$ nút, trong đó có $m$ nút tận cùng, hãy so sánh tổng số `LLINK` và `RLINK` phải được lưu trữ khi sử dụng hai phương pháp biểu diễn cây này.

5. $[16]$ Một cây liên kết ba chiều, như trong Hình 26, chứa các trường `PARENT`, `LCHILD`, và `RLINK` trong mỗi nút, với việc sử dụng rộng rãi các liên kết $\Lambda$ khi không có nút thích hợp nào để ghi vào trường `PARENT`, `LCHILD`, hay `RLINK`. Liệu có phải là một ý tưởng hay không nếu ta mở rộng cách

<!-- [Vol. 1 | Book Page 360 | PDF Page 376] -->

biểu diễn này thành một cây *nối chỉ*, bằng cách đặt các liên kết "chỉ" vào chỗ của các mục `LCHILD` và `RLINK` rỗng, như ta đã làm trong Mục 2.3.1?

6. ► $[24]$ Giả sử rằng các nút của một rừng *định hướng* có ba trường liên kết, `PARENT`, `LCHILD`, và `RLINK`, nhưng mới chỉ có liên kết `PARENT` được thiết lập để chỉ ra cấu trúc cây. Trường `LCHILD` của mỗi nút đều bằng $\Lambda$ còn các trường `RLINK` được thiết lập như một danh sách tuyến tính chỉ đơn thuần nối kết các nút lại với nhau theo một thứ tự nào đó. Biến liên kết `FIRST` trỏ tới nút đầu tiên, và nút cuối cùng có $\text{`RLINK`} = \Lambda$.

Hãy thiết kế một thuật toán đi qua các nút này và điền vào các trường `LCHILD` cùng `RLINK` sao cho tương thích với các liên kết `PARENT`, để thu được một biểu diễn cây liên kết ba chiều giống như trong Hình 26. Đồng thời, hãy đặt lại `FIRST` sao cho lúc này nó trỏ tới nút gốc của cây đầu tiên trong biểu diễn đó.

7. $[15]$ Những lớp nào sẽ xuất hiện trong $(12)$ nếu quan hệ $9 \equiv 3$ không được cho trong $(11)$?

8. $[15]$ Thuật toán E thiết lập một cấu trúc cây biểu diễn các cặp tương đương đã cho, nhưng nội dung chính chưa đề cập tường minh cách thức sử dụng kết quả của Thuật toán E. Hãy thiết kế một thuật toán trả lời câu hỏi "Có phải $j \equiv k$ không?", giả sử rằng $1 \le j \le n$, $1 \le k \le n$, và Thuật toán E đã thiết lập xong bảng `PARENT` cho một tập hợp các tương đương nào đó.

9. $[20]$ Hãy đưa ra một bảng tương tự như $(15)$ và một sơ đồ tương tự như $(16)$ cho thấy các cây hiện diện sau khi Thuật toán E đã xử lý xong tất cả các cặp tương đương trong $(11)$ từ trái sang phải.

10. $[28]$ Trong trường hợp xấu nhất, Thuật toán E có thể mất cỡ $n^2$ bước để xử lý $n$ tương đương. Hãy chỉ ra cách sửa đổi thuật toán sao cho trường hợp xấu nhất không tệ đến mức này.

11. ► $[24]$ (*Các khai báo tương đương.*) Một số ngôn ngữ biên dịch, đáng chú ý là FORTRAN, cung cấp một tiện ích cho phép xếp chồng lấn các ô nhớ được cấp phát cho các bảng lưu trữ tuần tự. Người lập trình cung cấp cho trình biên dịch các cặp quan hệ có dạng "$\text{`X`}[j] \equiv \text{`Y`}[k]$", có nghĩa là biến $\text{`X`}[j + s]$ phải được gán vào cùng một ô nhớ với biến $\text{`Y`}[k + s]$ với mọi $s$. Mỗi biến cũng được cho một phạm vi các chỉ số dưới hợp lệ: "`ARRAY X[`$l\text{:}u$`]`" có nghĩa là cần phải dành riêng không gian trong bộ nhớ cho các mục bảng $\text{`X`}[l], \text{`X`}[l + 1], \dots, \text{`X`}[u]$. Đối với mỗi lớp tương đương của các biến, trình biên dịch dành riêng một khối các ô nhớ liên tiếp nhỏ nhất có thể, nhằm chứa tất cả các mục bảng ứng với các giá trị chỉ số dưới hợp lệ của những biến này.

Ví dụ, giả sử ta có `ARRAY X[0:10]`, `ARRAY Y[3:10]`, `ARRAY A[1:1]`, và `ARRAY Z[-2:0]`, cộng thêm các tương đương $\text{`X`}[7] \equiv \text{`Y`}[3]$, $\text{`Z`}[0] \equiv \text{`A`}[0]$, và $\text{`Y`}[1] \equiv \text{`A`}[8]$. Ta phải dành riêng 20 ô nhớ liên tiếp

$$\begin{array}{*{20}{c}}
& & & & & \text{`X`}_0 & \text{`X`}_1 & \text{`X`}_2 & \text{`X`}_3 & \text{`X`}_4 & \text{`X`}_5 & \text{`X`}_6 & \text{`X`}_7 & \text{`X`}_8 & \text{`X`}_9 & \text{`X`}_{10} & & & & \\
\bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet \\
\text{`Z`}_{-2} & \text{`Z`}_{-1} & \text{`Z`}_0 & \text{`A`}_1 & & & & & & & & & \text{`Y`}_3 & \text{`Y`}_4 & \text{`Y`}_5 & \text{`Y`}_6 & \text{`Y`}_7 & \text{`Y`}_8 & \text{`Y`}_9 & \text{`Y`}_{10}
\end{array}$$

cho các biến này. (Ô nhớ nằm ngay sau `A[1]` không phải là một giá trị chỉ số dưới hợp lệ cho bất kỳ mảng nào, nhưng dù sao nó vẫn phải được dành riêng.)

Mục tiêu của bài tập này là sửa đổi Thuật toán E sao cho nó áp dụng được vào tình huống tổng quát hơn vừa mô tả. Giả sử rằng ta đang viết một trình biên dịch cho một ngôn ngữ như vậy, và các bảng bên trong bản thân chương trình biên dịch của chúng ta có một nút cho mỗi mảng, chứa các trường `NAME`, `PARENT`, `DELTA`, `LBD`, và `UBD`. Giả sử rằng chương trình biên dịch trước đó đã xử lý xong tất cả các khai báo `ARRAY`, sao cho nếu

<!-- [Vol. 1 | Book Page 361 | PDF Page 377] -->

"`ARRAY X[`$l\text{:}u$`]`" đã xuất hiện và nếu `P` trỏ tới nút dành cho `X`, thì

$$\begin{gathered}
\text{`NAME(P)`} = \text{"`X`"}, \quad \text{`PARENT(P)`} = \Lambda, \quad \text{`DELTA(P)`} = 0, \\
\text{`LBD(P)`} = l, \quad \text{`UBD(P)`} = u.
\end{gathered}$$

Bài toán đặt ra là thiết kế một thuật toán xử lý các khai báo tương đương, sao cho, sau khi thuật toán này được thực hiện,

- $\text{`PARENT(P)`} = \Lambda$ có nghĩa là các ô nhớ $\text{`X[LBD(P)]`}, \dots, \text{`X[UBD(P)]`}$ sẽ được dành riêng trong bộ nhớ cho lớp tương đương này;
- $\text{`PARENT(P)`} = \text{`Q`} \ne \Lambda$ có nghĩa là ô nhớ $\text{`X`}[k]$ trùng với ô nhớ $\text{`Y`}[k + \text{`DELTA(P)`}]$, trong đó $\text{`NAME(Q)`} = \text{"`Y`"}$.

Ví dụ, trước các tương đương được liệt kê ở trên ta có thể có các nút

$$\begin{array}{cccccc}
\text{`P`} & \text{`NAME(P)`} & \text{`PARENT(P)`} & \text{`DELTA(P)`} & \text{`LBD(P)`} & \text{`UBD(P)`} \\
\alpha & \text{`X`} & \Lambda & 0 & 0 & 10 \\
\beta & \text{`Y`} & \Lambda & 0 & 3 & 10 \\
\gamma & \text{`A`} & \Lambda & 0 & 1 & 1 \\
\delta & \text{`Z`} & \Lambda & 0 & -2 & 0
\end{array}$$

Sau khi các tương đương được xử lý, các nút có thể xuất hiện như sau:

$$\begin{array}{cccccc}
\alpha & \text{`X`} & \Lambda & * & -5 & 14 \\
\beta & \text{`Y`} & \alpha & 4 & * & * \\
\gamma & \text{`A`} & \delta & 0 & * & * \\
\delta & \text{`Z`} & \alpha & -3 & * & *
\end{array}$$

("$*$" biểu thị thông tin không liên quan.)

Hãy thiết kế một thuật toán thực hiện phép biến đổi này. Giả sử rằng đầu vào cho thuật toán của bạn có dạng $(\text{`P`}, j, \text{`Q`}, k)$, biểu thị "$\text{`X`}[j] \equiv \text{`Y`}[k]$", trong đó $\text{`NAME(P)`} = \text{"`X`"}$ và $\text{`NAME(Q)`} = \text{"`Y`"}$. Hãy chắc chắn có kiểm tra xem các tương đương có mâu thuẫn với nhau hay không; ví dụ, $\text{`X`}[1] \equiv \text{`Y`}[2]$ mâu thuẫn với $\text{`X`}[2] \equiv \text{`Y`}[1]$.

12. $[21]$ Ở thời điểm bắt đầu Thuật toán A, các biến `P` và `Q` trỏ tới các nút gốc của hai cây. Gọi $\text{`P`}_0$ và $\text{`Q`}_0$ là các giá trị của `P` và `Q` trước khi thực thi Thuật toán A. (a) Sau khi thuật toán kết thúc, $\text{`Q`}_0$ có luôn là địa chỉ nút gốc của tổng hai đa thức đã cho hay không? (b) Sau khi thuật toán kết thúc, `P` và `Q` có quay trở về các giá trị ban đầu $\text{`P`}_0$ và $\text{`Q`}_0$ của chúng hay không?

13. ► $[M29]$ Hãy đưa ra một chứng minh không hình thức rằng ở đầu bước A8 của Thuật toán A ta luôn có $\text{`EXP(P)`} = \text{`EXP(Q)`}$ và $\text{`CV(UP(P))`} = \text{`CV(UP(Q))`}$. (Sự kiện này rất quan trọng để hiểu đúng thuật toán đó.)

14. $[40]$ Hãy đưa ra một chứng minh (hoặc phản chứng) hình thức về tính đúng đắn của Thuật toán A.

15. $[40]$ Hãy thiết kế một thuật toán tính tích của hai đa thức được biểu diễn như trong Hình 28.

16. $[M24]$ Hãy chứng minh tính đúng đắn của Thuật toán F.

17. ► $[25]$ Thuật toán F tính một hàm định nghĩa cục bộ "từ dưới lên", cụ thể là một hàm cần được tính tại các nút con của một nút trước khi được tính tại chính nút đó. Một hàm định nghĩa cục bộ "từ trên xuống" (top-down) $f$ là một hàm mà giá trị của $f$ tại một nút $x$ chỉ phụ thuộc vào $x$ và giá trị của $f$ tại *nút cha* của $x$. Sử dụng một ngăn xếp phụ trợ, hãy thiết kế một thuật toán tương tự như Thuật toán F để tính một hàm "từ trên xuống" $f$ tại mỗi nút của một cây. (Giống như Thuật toán F, thuật toán của bạn cần hoạt động hiệu quả trên những cây đã được lưu trữ theo *thứ tự sau* kèm bậc, như trong $(9)$.)

<!-- [Vol. 1 | Book Page 362 | PDF Page 378] -->

18. ► $[28]$ Hãy thiết kế một thuật toán mà, khi được cho hai bảng $\text{`INFO1`}[j]$ và $\text{`RLINK`}[j]$ với $1 \le j \le n$ tương ứng với biểu diễn tuần tự theo thứ tự trước, sẽ lập nên các bảng $\text{`INFO2`}[j]$ và $\text{`DEGREE`}[j]$ với $1 \le j \le n$, tương ứng với thứ tự sau kèm bậc. Ví dụ, theo $(3)$ và $(9)$, thuật toán của bạn phải biến đổi

$$\begin{array}{r@{\qquad}*{10}{c}}
j & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 \\
\text{`INFO1`}[j] & A & B & C & K & D & E & H & F & J & G \\
\text{`RLINK`}[j] & 5 & 3 & 0 & 0 & 0 & 8 & 0 & 10 & 0 & 0
\end{array}$$

thành

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`INFO2`}[j] & B & K & C & A & H & E & J & F & G & D \\
\text{`DEGREE`}[j] & 0 & 0 & 1 & 2 & 0 & 1 & 0 & 1 & 0 & 3
\end{array}$$

19. $[M27]$ Thay vì sử dụng các liên kết `SCOPE` trong $(5)$, ta có thể đơn giản liệt kê số lượng hậu duệ của mỗi nút, theo thứ tự trước:

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DESC`} & 3 & 0 & 1 & 0 & 5 & 1 & 0 & 1 & 0 & 0 \\
\text{`INFO`} & A & B & C & K & D & E & H & F & J & G
\end{array}$$

Giả sử $d_1 d_2 \dots d_n$ là dãy các số lượng hậu duệ của một rừng, thu được theo cách này.
- **a)** Hãy chứng minh rằng $k + d_k \le n$ với $1 \le k \le n$, và $k \le j \le k + d_k$ kéo theo $j + d_j \le k + d_k$.
- **b)** Ngược lại, hãy chứng minh rằng nếu $d_1 d_2 \dots d_n$ là một dãy các số nguyên không âm thỏa mãn các điều kiện của phần (a), thì nó là dãy các số lượng hậu duệ của một rừng.
- **c)** Giả sử $d_1 d_2 \dots d_n$ và $d_1' d_2' \dots d_n'$ là các dãy số lượng hậu duệ của hai rừng. Hãy chứng minh rằng tồn tại một rừng thứ ba có các số lượng hậu duệ là

$$\min(d_1, d_1')\min(d_2, d_2')\dots\min(d_n, d_n').$$
