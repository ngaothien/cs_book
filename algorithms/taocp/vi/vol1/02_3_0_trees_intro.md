<!-- [Vol. 1 | Book Page 308 | PDF Page 324] -->

## 2.3. CÂY

BÂY GIỜ CHÚNG TA CHUYỂN SANG nghiên cứu về cây (trees), cấu trúc phi tuyến quan trọng nhất xuất hiện trong các thuật toán máy tính. Nói một cách tổng quát, cấu trúc cây có nghĩa là một mối quan hệ "phân nhánh" giữa các nút, rất giống với những gì tìm thấy ở cây cối trong tự nhiên.

Chúng ta hãy định nghĩa một *cây* một cách hình thức là một tập hợp hữu hạn $T$ gồm một hoặc nhiều nút sao cho:
- **a)** có một nút được chỉ định đặc biệt gọi là *gốc* (root) của cây, ký hiệu là $\text{root}(T)$; và
- **b)** các nút còn lại (không tính gốc) được phân hoạch thành $m \ge 0$ tập hợp rời nhau $T_1, \ldots, T_m$, và đến lượt mình, mỗi tập hợp này lại là một cây. Các cây $T_1, \ldots, T_m$ được gọi là các *cây con* (subtrees) của gốc.

Định nghĩa vừa nêu mang tính đệ quy: Chúng ta đã định nghĩa một cây thông qua các cây. Tất nhiên, ở đây không có vấn đề định nghĩa vòng quanh nào cả, bởi vì các cây có một nút bắt buộc chỉ bao gồm duy nhất nút gốc, và các cây có $n > 1$ nút được định nghĩa thông qua các cây có ít hơn $n$ nút; do đó khái niệm về một cây có hai nút, ba nút, hoặc suy cho cùng là bất kỳ số lượng nút nào, đều được xác định hoàn toàn bởi định nghĩa đã cho. Có những cách không đệ quy để định nghĩa cây (ví dụ, xem các bài tập 10, 12 và 14, cùng Mục 2.3.4), nhưng một định nghĩa đệ quy dường như thích hợp nhất bởi lẽ tính đệ quy là một đặc tính bẩm sinh của các cấu trúc cây. Bản chất đệ quy của cây cũng hiện diện trong tự nhiên, vì các chồi trên cây non cuối cùng sẽ phát triển thành các cây con mang những chồi của riêng chúng, và cứ thế tiếp diễn. Bài tập 3 minh họa cách đưa ra các chứng minh chặt chẽ cho những sự kiện quan trọng về cây dựa trên một định nghĩa đệ quy như định nghĩa ở trên, bằng cách sử dụng quy nạp theo số lượng nút trong cây.

Từ định nghĩa của chúng ta, suy ra rằng mọi nút của một cây đều là gốc của một cây con nào đó nằm trong toàn bộ cây. Số lượng cây con của một nút được gọi là *bậc* (degree) của nút đó. Một nút có bậc bằng không được gọi là *nút tận cùng* (terminal node), hay đôi khi là *lá* (leaf). Một nút không phải nút tận cùng thường được gọi là *nút nhánh* (branch node). *Mức* (level) của một nút đối với $T$ được định nghĩa một cách đệ quy: Mức của $\text{root}(T)$ bằng không, và mức của bất kỳ nút nào khác thì cao hơn một đơn vị so với mức của nút đó xét trong cây con của $\text{root}(T)$ chứa nó.

Các khái niệm này được minh họa trong Hình 15, nơi biểu diễn một cây có bảy nút. Gốc là $A$, và nó có hai cây con là $\{B\}$ và $\{C, D, E, F, G\}$. Cây $\{C, D, E, F, G\}$ có nút $C$ làm gốc. Nút $C$ nằm ở mức $1$ đối với toàn bộ cây, và nó có ba cây con là $\{D\}$, $\{E\}$, và $\{F, G\}$; do đó $C$ có bậc $3$. Các nút tận cùng trong Hình 15 là $B$, $D$, $E$, và $G$; $F$ là nút duy nhất có bậc $1$; $G$ là nút duy nhất ở mức $3$.

Nếu thứ tự tương đối của các cây con $T_1, \ldots, T_m$ trong phần (b) của định nghĩa là quan trọng, ta nói rằng cây đó là một *cây có thứ tự* (ordered tree); khi $m \ge 2$ trong một cây có thứ tự, ta hoàn toàn có lý khi gọi $T_2$ là "cây con thứ hai" của gốc, v.v. Cây có thứ tự còn được một số tác giả gọi là "cây phẳng" (plane trees), vì cách thức nhúng cây vào một mặt phẳng có ý nghĩa quan trọng. Nếu ta không muốn coi hai cây là khác nhau khi chúng chỉ khác nhau ở thứ tự tương ứng giữa các cây con của các nút, thì cây đó được gọi là *cây định hướng* (oriented tree), bởi vì chỉ có sự định hướng tương đối của các nút, chứ không phải

<!-- [Vol. 1 | Book Page 309 | PDF Page 325] -->

![Hình 15. Một cây. Hình 16. Một cây khác.](../../assets/vol1/fig15_16_trees.png)

**Hình 15.** Một cây. $\qquad\qquad\qquad\qquad\qquad$ **Hình 16.** Một cây khác.

thứ tự của chúng, đang được xem xét. Chính bản chất của cách biểu diễn trong máy tính đã xác định một thứ tự ngầm định cho bất kỳ cây nào, vì vậy trong hầu hết các trường hợp, các cây có thứ tự là đối tượng được chúng ta quan tâm nhất. Do đó, chúng ta sẽ ngầm giả thiết rằng *mọi cây mà chúng ta thảo luận đều là cây có thứ tự, trừ khi được phát biểu tường minh ngược lại*. Theo đó, hai cây ở Hình 15 và Hình 16 nhìn chung sẽ được coi là khác nhau, mặc dù chúng sẽ là một nếu xét như các cây định hướng.

Một *rừng* (forest) là một tập hợp (thường là một tập hợp có thứ tự) gồm không hoặc nhiều cây rời nhau. Một cách khác để diễn đạt phần (b) trong định nghĩa của cây là nói rằng *các nút của một cây ngoại trừ nút gốc tạo thành một rừng*.

Có rất ít sự khác biệt giữa các rừng trừu tượng và các cây. Nếu ta xóa nút gốc của một cây, ta thu được một rừng; ngược lại, nếu ta chỉ thêm một nút vào bất kỳ rừng nào và coi các cây của rừng đó là các cây con của nút mới, ta sẽ thu được một cây. Do đó, hai từ cây và rừng thường được sử dụng gần như thay thế lẫn nhau trong các cuộc thảo luận không hình thức về cấu trúc dữ liệu.

![Hình 17. Chúng ta sẽ vẽ một cái cây như thế nào?](../../assets/vol1/fig17_how_shall_we_draw_a_tree.png)

**Hình 17.** Chúng ta sẽ vẽ một cái cây như thế nào?

Cây có thể được vẽ theo nhiều cách. Bên cạnh sơ đồ ở Hình 15, ba phương án thay thế chính được thể hiện trong Hình 17, tùy thuộc vào vị trí đặt nút gốc. Việc bận tâm đến cách vẽ các cấu trúc cây trong sơ đồ không phải là một trò đùa phùphiếm, bởi lẽ có rất nhiều dịp chúng ta muốn nói rằng nút này nằm "phía trên" hoặc "cao hơn" nút kia, hay muốn nhắc đến phần tử "ngoài cùng bên phải", v.v. Một số thuật toán xử lý cấu trúc cây đã được biết đến dưới tên gọi các phương pháp "từ trên xuống" (top down), đối lập với "từ dưới lên" (bottom up). Cách dùng thuật ngữ như vậy sẽ dẫn đến sự nhầm lẫn trừ khi chúng ta tuân thủ một quy ước thống nhất để vẽ cây.

Có vẻ như dạng của Hình 15 sẽ được ưa chuộng hơn đơn giản vì đó là cách cây cối mọc lên trong tự nhiên; khi không có bất kỳ lý do thuyết phục nào để chọn

<!-- [Vol. 1 | Book Page 310 | PDF Page 326] -->

![Hình 18. Cây gia phả: (a) phả hệ tổ tiên (pedigree); (b) biểu đồ dòng dõi (lineal chart).](../../assets/vol1/fig18_family_trees.png)

**Hình 18.** Cây gia phả: (a) phả hệ tổ tiên; (b) biểu đồ dòng dõi. [Tài liệu tham khảo: *Burke's Peerage* (1959); *Almanach de Gotha* (1871); *Genealogisches Handbuch des Adels: Fürstliche Häuser*, **1**; Sáng thế ký 10 : 1–25.]

<!-- [Vol. 1 | Book Page 311 | PDF Page 327] -->

bất kỳ dạng nào trong ba dạng còn lại, ta cứ việc thuận theo truyền thống lâu đời của tự nhiên. Với suy nghĩ đó, tác giả đã kiên trì tuân theo quy ước đặt-gốc-ở-dưới-đáy trong suốt quá trình chuẩn bị bộ sách này, nhưng sau hai năm thử nghiệm, điều đó hóa ra lại là một sai lầm: Việc khảo sát các tài liệu máy tính và vô số cuộc thảo luận không hình thức với các nhà khoa học máy tính về đủ loại thuật toán cho thấy rằng cây được vẽ với *nút gốc ở trên đỉnh* trong hơn 80 phần trăm các trường hợp được xem xét. Có một xu hướng áp đảo là vẽ các biểu đồ bằng tay phát triển từ trên xuống dưới thay vì từ dưới lên trên (và điều này rất dễ hiểu xét theo cách chúng ta viết chữ); ngay cả từ "cây con" (subtree), đối lập với "siêu cây" (supertree), cũng có xu hướng gợi lên một mối quan hệ hướng xuống dưới. Từ những cân nhắc này, chúng ta đi đến kết luận rằng *Hình 15 bị lộn ngược*. Từ nay trở đi, chúng ta sẽ hầu như luôn luôn vẽ cây như trong Hình 17(b), với gốc ở trên đỉnh và các lá ở dưới đáy. Tương ứng với cách định hướng này, có lẽ chúng ta nên gọi nút gốc là *đỉnh* (apex) của cây, và nói về các nút ở các mức *nông* (shallow) và *sâu* (deep).

Cần phải có hệ thống thuật ngữ mô tả tốt để nói về cây. Thay vì dùng những cách gọi hơi mơ hồ như "phía trên" và "phía dưới", ta thường sử dụng các từ ngữ phả hệ được lấy từ thuật ngữ của *cây gia phả* (family trees). Hình 18 cho thấy hai loại cây gia phả phổ biến. Hai loại này khá khác nhau: Một *phả hệ tổ tiên* (pedigree) cho thấy tổ tiên của một cá nhân cho trước, trong khi một *biểu đồ dòng dõi* (lineal chart) cho thấy các hậu duệ.

Nếu hiện tượng "đồng huyết" (cross-breeding) xảy ra, một phả hệ tổ tiên không thực sự là một cây, bởi vì các nhánh khác nhau của một cây (như chúng ta đã định nghĩa) không bao giờ có thể nhập lại với nhau. Để bù lại sự sai khác này, Hình 18(a) đã nhắc đến Nữ hoàng Victoria và Hoàng thân Albert hai lần ở thế hệ thứ sáu; Vua Christian IX và Hoàng hậu Louise thực tế xuất hiện ở cả thế hệ thứ năm lẫn thế hệ thứ sáu. Một phả hệ tổ tiên có thể được xem như một cây thực sự nếu mỗi nút của nó đại diện, không phải cho một con người, mà cho "một người trong vai trò là mẹ hoặc cha của người nào đó."

Thuật ngữ tiêu chuẩn cho các cấu trúc cây được lấy từ dạng *thứ hai* của cây gia phả, tức là biểu đồ dòng dõi: Mỗi gốc được gọi là *cha/mẹ* (parent) của gốc các cây con của nó, và các nút gốc của các cây con đó được gọi là *anh chị em ruột* (siblings) của nhau; chúng là *con* (children) của cha/mẹ chúng. Nút gốc của toàn bộ cây không có cha/mẹ. Ví dụ, trong Hình 19, $C$ có ba người con là $D$, $E$ và $F$; $E$ là cha/mẹ của $G$; $B$ và $C$ là hai anh chị em ruột. Việc mở rộng hệ thuật ngữ này — chẳng hạn, $A$ là cụ (great-grandparent) của $G$; $B$ là cô/dì/chú/bác (aunt hoặc uncle) của $F$; $H$ và $F$ là anh chị em họ đời thứ nhất (first cousins) — rõ ràng là hoàn toàn khả thi. Một số tác giả sử dụng các danh xưng giống đực "cha, con trai, anh/em trai" (father, son, brother) thay vì "cha/mẹ, con, anh chị em ruột" (parent, child, sibling); những người khác lại dùng "mẹ, con gái, chị/em gái" (mother, daughter, sister). Dù trong trường hợp nào đi nữa, mỗi nút cũng có nhiều nhất một cha/mẹ hay bậc sinh thành. Chúng ta sử dụng hai từ *tổ tiên* (ancestor) và *hậu duệ* (descendant) để chỉ một mối quan hệ có thể trải qua nhiều mức của cây: Các hậu duệ của $C$ trong Hình 19 là $D$, $E$, $F$ và $G$; các tổ tiên của $G$ là $E$, $C$ và $A$.

![Hình 19. Sơ đồ cây quy ước.](../../assets/vol1/fig19_conventional_tree_diagram.png)

**Hình 19.** Sơ đồ cây quy ước.

Phả hệ tổ tiên trong Hình 18(a) là một ví dụ về *cây nhị phân* (binary tree), vốn là một loại cấu trúc cây quan trọng khác. Độc giả chắc hẳn đã từng thấy các cây nhị phân

<!-- [Vol. 1 | Book Page 312 | PDF Page 328] -->

liên quan đến các giải đấu quần vợt hoặc các sự kiện thể thao khác. Trong một cây nhị phân, mỗi nút có nhiều nhất hai cây con; và khi chỉ có một cây con hiện diện, ta phân biệt giữa cây con trái và cây con phải. Một cách hình thức hơn, ta hãy định nghĩa một cây nhị phân là một *tập hợp hữu hạn các nút mà hoặc là rỗng, hoặc bao gồm một nút gốc và các phần tử của hai cây nhị phân rời nhau* được gọi là cây con trái và cây con phải của gốc.

Định nghĩa đệ quy này của cây nhị phân cần được nghiên cứu kỹ lưỡng. Lưu ý rằng một cây nhị phân *không phải* là một trường hợp đặc biệt của một cây; nó hoàn toàn là một khái niệm khác (mặc dù chúng ta sẽ thấy nhiều mối liên hệ giữa hai khái niệm này). Ví dụ, hai cây nhị phân

![Các cây nhị phân trong Công thức (1)](../../assets/vol1/sec2_3_eq1_binary_trees.png)
$$\tag{1}$$

là khác nhau — nút gốc có cây con phải rỗng trong trường hợp thứ nhất và có cây con phải khác rỗng trong trường hợp thứ hai — mặc dù nếu xét như các cây thông thường thì các sơ đồ này sẽ biểu diễn những cấu trúc giống hệt nhau. Một cây nhị phân có thể rỗng; một cây thông thường thì không thể. Do đó chúng ta sẽ luôn cẩn thận sử dụng từ "nhị phân" để phân biệt giữa cây nhị phân và cây thông thường. Một số tác giả định nghĩa cây nhị phân theo một cách hơi khác một chút (xem bài tập 20).

Cấu trúc cây có thể được biểu diễn bằng đồ họa theo nhiều cách khác không hề mang dáng dấp của những cái cây thực sự. Hình 20 cho thấy ba sơ đồ phản ánh cấu trúc của Hình 19: Hình 20(a) về cơ bản biểu diễn Hình 19 như một cây *định hướng*; sơ đồ này là một trường hợp đặc biệt của ý tưởng tổng quát về *các tập hợp lồng nhau* (nested sets), cụ thể là một họ các tập hợp mà trong đó bất kỳ cặp tập hợp nào cũng hoặc là rời nhau hoặc tập này chứa tập kia. (Xem bài tập 10.) Phần (b) của hình vẽ thể hiện các tập hợp lồng nhau trên một đường thẳng, rất giống với cách mà phần (a) thể hiện chúng trên một mặt phẳng; ở phần (b), thứ tự của cây cũng được chỉ rõ. Phần (b) cũng có thể được coi như phác thảo của một công thức đại số có chứa các dấu ngoặc đơn lồng nhau. Phần (c) cho thấy thêm một cách phổ biến nữa để biểu diễn cấu trúc cây, sử dụng *thụt lề* (indentation). Bản thân số lượng các phương pháp biểu diễn khác nhau đã là bằng chứng dồi dào cho thấy tầm quan trọng của cấu trúc cây trong đời sống hàng ngày cũng như trong lập trình máy tính. Bất kỳ sơ đồ phân loại phân cấp nào cũng đều dẫn đến một cấu trúc cây.

![Hình 20. Những cách khác để thể hiện cấu trúc cây: (a) các tập hợp lồng nhau; (b) các dấu ngoặc đơn lồng nhau; (c) thụt lề.](../../assets/vol1/fig20_further_ways_tree_structure.png)

**Hình 20.** Những cách khác để thể hiện cấu trúc cây: (a) các tập hợp lồng nhau; (b) các dấu ngoặc đơn lồng nhau; (c) thụt lề.

<!-- [Vol. 1 | Book Page 313 | PDF Page 329] -->

Một công thức đại số xác định một cấu trúc cây ngầm định vốn thường được truyền tải bằng các phương tiện khác thay vì, hoặc bổ sung cho, việc sử dụng các dấu ngoặc đơn. Ví dụ, Hình 21 cho thấy một cây tương ứng với biểu thức số học
$$a - b(c/d + e/f).\tag{2}$$
Các quy ước toán học tiêu chuẩn, theo đó phép nhân và phép chia có độ ưu tiên cao hơn phép cộng và phép trừ, cho phép ta sử dụng một dạng rút gọn như $(2)$ thay vì dạng đóng mở ngoặc đầy đủ "$a - \bigl(b \times \bigl((c/d) + (e/f)\bigr)\bigr)$". Mối liên hệ này giữa các công thức và cây là vô cùng quan trọng trong các ứng dụng.

![Hình 21. Biểu diễn cây của công thức (2).](../../assets/vol1/fig21_tree_representation_formula.png)

**Hình 21.** Biểu diễn cây của công thức $(2)$.

Lưu ý rằng danh sách thụt lề trong Hình 20(c) trông rất giống mục lục trong một cuốn sách. Quả thực, bản thân cuốn sách này cũng có một cấu trúc cây; cấu trúc cây của Chương 2 được thể hiện trong Hình 22. Ở đây chúng ta nhận thấy một ý tưởng có ý nghĩa sâu sắc: *Phương pháp được dùng để đánh số các mục trong cuốn sách này là một cách khác nữa để đặc tả cấu trúc cây.* Một phương pháp như vậy thường được gọi là "ký hiệu thập phân Dewey" (Dewey decimal notation) cho cây, tương tự như hệ thống phân loại cùng tên được sử dụng trong các thư viện. Ký hiệu thập phân Dewey cho cây ở Hình 19 là
$$\begin{gathered}
1\ A;\quad 1.1\ B;\quad 1.1.1\ H;\quad 1.1.2\ J;\quad 1.2\ C; \\
1.2.1\ D;\quad 1.2.2\ E;\quad 1.2.2.1\ G;\quad 1.2.3\ F.
\end{gathered}$$
Ký hiệu thập phân Dewey áp dụng được cho bất kỳ rừng nào: Nút gốc của cây thứ $k$ trong rừng được gán số $k$; và nếu $\alpha$ là số hiệu của bất kỳ nút nào có bậc $m$, thì các con của nó được đánh số là $\alpha.1, \alpha.2, \ldots, \alpha.m$. Ký hiệu thập phân Dewey thỏa mãn nhiều tính chất toán học đơn giản, và nó là một công cụ hữu ích trong việc phân tích cây. Một ví dụ cho điều này là thứ tự tuần tự tự nhiên mà nó mang lại cho các nút của một cây bất kỳ, tương tự như thứ tự của các mục bên trong cuốn sách này. Mục 2.3 đứng trước Mục 2.3.1, và đứng sau Mục 2.2.6.

Có một mối quan hệ mật thiết giữa ký hiệu thập phân Dewey và ký hiệu cho các biến có chỉ số mà chúng ta đã và đang sử dụng rộng rãi. Nếu $F$ là một rừng gồm các cây, ta có thể cho $F[1]$ biểu thị các cây con của cây thứ nhất, sao cho $F[1][2] \equiv F[1, 2]$ đại diện cho các cây con của cây con thứ hai của $F[1]$, và $F[1, 2, 1]$ đại diện cho rừng con thứ nhất của cây con đó, v.v. Nút $a.b.c.d$ trong ký hiệu thập phân Dewey chính là $\text{parent}(F[a, b, c, d])$. Ký hiệu này là một sự mở rộng của ký hiệu chỉ số thông thường, bởi vì miền giá trị chấp nhận được của mỗi chỉ số phụ thuộc vào các giá trị ở những vị trí chỉ số đứng trước nó.

<!-- [Vol. 1 | Book Page 314 | PDF Page 330] -->

![Hình 22. Cấu trúc của Chương 2.](../../assets/vol1/fig22_structure_of_chapter_2.png)

**Hình 22.** Cấu trúc của Chương 2.

<!-- [Vol. 1 | Book Page 315 | PDF Page 331] -->

Như vậy, nói riêng, ta thấy rằng bất kỳ mảng hình chữ nhật nào cũng có thể được xem như một trường hợp đặc biệt của cấu trúc cây hoặc rừng. Ví dụ, dưới đây là hai cách biểu diễn của một ma trận $3 \times 4$:
$$\begin{pmatrix}
A[1, 1] & A[1, 2] & A[1, 3] & A[1, 4] \\
A[2, 1] & A[2, 2] & A[2, 3] & A[2, 4] \\
A[3, 1] & A[3, 2] & A[3, 3] & A[3, 4]
\end{pmatrix}$$

![Biểu diễn cây của một ma trận 3x4](../../assets/vol1/sec2_3_matrix_tree.png)

Tuy nhiên, điều quan trọng cần nhận xét là cấu trúc cây này không phản ánh trung thực toàn bộ cấu trúc của ma trận; các mối quan hệ theo hàng xuất hiện một cách tường minh trong cây nhưng các mối quan hệ theo cột thì không.

Đến lượt mình, một rừng lại có thể được coi là một trường hợp đặc biệt của thứ thường được gọi là *cấu trúc danh sách* (list structure). Từ "danh sách" (list) ở đây đang được sử dụng theo một nghĩa kỹ thuật rất riêng, và để phân biệt cách dùng mang tính kỹ thuật của từ này, chúng ta sẽ viết hoa chữ cái đầu kèm theo thuật ngữ gốc tiếng Anh khi cần hoặc viết hoa là "Danh sách" (List). Một Danh sách (List) được định nghĩa (một cách đệ quy) là *một dãy hữu hạn gồm không hoặc nhiều nguyên tử (atoms) hoặc các Danh sách (Lists)*. Ở đây "nguyên tử" là một khái niệm không định nghĩa, dùng để chỉ các phần tử thuộc bất kỳ vũ trụ đối tượng mong muốn nào, miễn là ta có thể phân biệt được một nguyên tử với một Danh sách. Nhờ một quy ước ký hiệu hiển nhiên sử dụng dấu phẩy và dấu ngoặc đơn, ta có thể phân biệt giữa các nguyên tử và các Danh sách, đồng thời có thể biểu diễn một cách thuận tiện thứ tự bên trong một Danh sách. Để làm ví dụ, hãy xét
$$L = \bigl(a,\; (b, a, b),\; (\;),\; c,\; (((2)))\bigr),\tag{3}$$
đây là một Danh sách có năm phần tử: đầu tiên là nguyên tử $a$, tiếp theo là Danh sách $(b, a, b)$, rồi đến Danh sách rỗng $(\;)$, tiếp nữa là nguyên tử $c$, và cuối cùng là Danh sách $(((2)))$. Danh sách cuối cùng này bao gồm Danh sách $((2))$, vốn bao gồm Danh sách $(2)$, và Danh sách $(2)$ này lại bao gồm nguyên tử $2$.

Cấu trúc cây sau đây tương ứng với $L$:

![Cấu trúc cây (4) tương ứng với L](../../assets/vol1/sec2_3_eq4_list_tree.png)
$$\tag{4}$$

Các dấu hoa thị trong sơ đồ này chỉ ra sự định nghĩa và xuất hiện của một Danh sách, đối lập với sự xuất hiện của một nguyên tử. Ký hiệu chỉ số áp dụng cho các Danh sách giống hệt như cho các rừng; ví dụ, $L[2] = (b, a, b)$, và $L[2, 2] = a$.

Không có dữ liệu nào được mang trong các nút đại diện cho các Danh sách trong $(4)$ ngoài bản thân sự kiện chúng là các Danh sách. Nhưng ta hoàn toàn có thể gán nhãn thông tin cho các phần tử không phải nguyên tử của các Danh sách, giống như ta đã làm đối với cây và các cấu trúc khác; chẳng hạn
$$A = \bigl(a{:}\,(b, c),\; d{:}\,(\;)\bigr)$$

<!-- [Vol. 1 | Book Page 316 | PDF Page 332] -->

sẽ tương ứng với một cây mà ta có thể vẽ như sau:

![Cây tương ứng với Danh sách có nhãn A](../../assets/vol1/sec2_3_labeled_list_tree.png)

Sự khác biệt lớn giữa các Danh sách và các cây là các Danh sách có thể chồng lấp lên nhau (nghĩa là các Danh sách con không nhất thiết phải rời nhau) và chúng thậm chí có thể mang tính đệ quy (có thể chứa chính bản thân chúng). Danh sách
$$M = (M)\tag{5}$$
không tương ứng với bất kỳ cấu trúc cây nào, và Danh sách
$$N = (a{:}\,M, b{:}\,M, c, N)\tag{6}$$
cũng vậy. (Trong các ví dụ này, các chữ cái in hoa dùng để chỉ các Danh sách, còn các chữ cái in thường dùng để chỉ các nhãn và các nguyên tử.) Ta có thể vẽ sơ đồ cho $(5)$ và $(6)$ như sau, sử dụng một dấu hoa thị để biểu thị mỗi vị trí nơi một Danh sách được định nghĩa:

![Sơ đồ (7) của các Danh sách đệ quy M và N](../../assets/vol1/sec2_3_eq7_recursive_list_diagram.png)
$$\tag{7}$$

Thực ra, các Danh sách không phức tạp như những ví dụ trên có thể gợi ra. Về bản chất, chúng là một sự tổng quát hóa khá đơn giản của các danh sách tuyến tính mà chúng ta đã xem xét trong Mục 2.2, với điều khoản bổ sung là các phần tử của các Danh sách tuyến tính có thể là những biến liên kết trỏ tới các Danh sách tuyến tính khác (và có thể trỏ tới chính bản thân chúng).

*Tóm tắt:* Bốn loại cấu trúc thông tin có quan hệ mật thiết với nhau — cây, rừng, cây nhị phân, và Danh sách (List) — nảy sinh từ nhiều nguồn khác nhau, và do đó chúng rất quan trọng trong các thuật toán máy tính. Chúng ta đã thấy nhiều cách khác nhau để vẽ sơ đồ cho các cấu trúc này, và đã xem xét một số thuật ngữ cùng các ký hiệu hữu ích khi bàn luận về chúng. Các mục tiếp theo sẽ phát triển những ý tưởng này một cách chi tiết hơn.

### BÀI TẬP

**1.** $[18]$ Có bao nhiêu cây khác nhau gồm ba nút $A$, $B$, và $C$?

**2.** $[20]$ Có bao nhiêu cây *định hướng* khác nhau gồm ba nút $A$, $B$, và $C$?

**3.** $[M20]$ Hãy chứng minh chặt chẽ từ các định nghĩa rằng đối với mọi nút $X$ trong một cây, tồn tại một đường đi duy nhất đi lên tới gốc, cụ thể là một dãy duy nhất gồm $k \ge 1$ nút $X_1, X_2, \ldots, X_k$ sao cho $X_1$ là gốc của cây, $X_k = X$, và $X_j$ là cha/mẹ của $X_{j+1}$ với $1 \le j < k$. (Chứng minh này sẽ mang tính điển hình cho các chứng minh của hầu hết mọi sự kiện sơ cấp về cấu trúc cây.) *Gợi ý:* Sử dụng quy nạp theo số lượng nút trong cây.

**4.** $[01]$ Đúng hay sai: Trong một sơ đồ cây quy ước (gốc ở trên đỉnh), nếu nút $X$ có số mức *cao hơn* nút $Y$, thì nút $X$ xuất hiện ở vị trí *thấp hơn* trong sơ đồ so với nút $Y$.

<!-- [Vol. 1 | Book Page 317 | PDF Page 333] -->

**5.** $[02]$ Nếu nút $A$ có ba anh chị em ruột và $B$ là cha/mẹ của $A$, thì bậc của $B$ là bao nhiêu?

**6.** $[21]$ Hãy định nghĩa mệnh đề "$X$ là anh chị em họ đời thứ $m$ của $Y$, cách $n$ thế hệ" ("$X$ is an $m$th cousin of $Y$, $n$ times removed") như một quan hệ có nghĩa giữa hai nút $X$ và $Y$ của một cây, tương tự như trong cây gia phả, nếu $m > 0$ và $n \ge 0$. (Hãy tra từ điển để biết ý nghĩa của các thuật ngữ này đối với cây gia phả.)

**7.** $[23]$ Hãy mở rộng định nghĩa đã cho trong bài tập trước cho mọi $m \ge -1$ và mọi số nguyên $n \ge -(m + 1)$ sao cho đối với hai nút bất kỳ $X$ và $Y$ của một cây, luôn tồn tại duy nhất $m$ và $n$ để $X$ là anh chị em họ đời thứ $m$ của $Y$, cách $n$ thế hệ.

**8.** $[03]$ Cây nhị phân nào không phải là một cây?

**9.** $[00]$ Trong hai cây nhị phân của $(1)$, nút nào là nút gốc ($B$ hay $A$)?

**10.** $[M20]$ Một họ các tập hợp khác rỗng được gọi là *lồng nhau* (nested) nếu, với mọi cặp tập hợp $X$, $Y$ thuộc họ đó, hoặc $X \subseteq Y$ hoặc $X \supseteq Y$ hoặc $X$ và $Y$ rời nhau. (Nói cách khác, $X \cap Y$ hoặc bằng $X$, hoặc bằng $Y$, hoặc bằng $\emptyset$.) Hình 20(a) chỉ ra rằng bất kỳ cây nào cũng tương ứng với một họ các tập hợp lồng nhau; ngược lại, có phải mọi họ như vậy đều tương ứng với một cây hay không?

**11.** $[HM32]$ Hãy mở rộng định nghĩa về cây sang các cây vô hạn bằng cách xét các họ tập hợp lồng nhau như trong bài tập 10. Liệu các khái niệm về mức, bậc, cha/mẹ, và con có thể được định nghĩa cho mỗi nút của một cây vô hạn hay không? Hãy đưa ra các ví dụ về những tập hợp số thực lồng nhau tương ứng với một cây mà trong đó:
- **a)** mọi nút đều có bậc không đếm được và có vô hạn mức;
- **b)** có những nút ở mức không đếm được;
- **c)** mọi nút đều có bậc ít nhất bằng $2$ và có không đếm được các mức.

**12.** $[M23]$ Với những điều kiện nào thì một tập hợp sắp thứ tự bộ phận tương ứng với một cây hoặc rừng không có thứ tự? (Các tập hợp sắp thứ tự bộ phận được định nghĩa trong Mục 2.2.3.)

**13.** $[10]$ Giả sử rằng nút $X$ được đánh số là $a_1.a_2.\,\ldots\,.a_k$ trong hệ thống thập phân Dewey; số hiệu Dewey của các nút nằm trên đường đi từ $X$ tới gốc là gì (xem bài tập 3)?

**14.** $[M22]$ Cho $S$ là một tập hợp khác rỗng bất kỳ gồm các phần tử có dạng "$1.a_1.\,\ldots\,.a_k$", trong đó $k \ge 0$ và $a_1, \ldots, a_k$ là các số nguyên dương. Hãy chứng tỏ rằng $S$ xác định một cây khi nó hữu hạn và thỏa mãn điều kiện sau: "Nếu $\alpha.m$ nằm trong tập hợp, thì $\alpha.(m - 1)$ cũng nằm trong tập hợp nếu $m > 1$, hoặc $\alpha$ nằm trong tập hợp nếu $m = 1$." (Điều kiện này hiển nhiên được thỏa mãn trong ký hiệu thập phân Dewey của một cây; do đó đây là một cách khác nữa để đặc trưng hóa cấu trúc cây.)

**15.** $[20]$ Hãy phát minh ra một ký hiệu cho các nút của cây nhị phân, tương tự như ký hiệu thập phân Dewey cho các nút của cây thông thường.

**16.** $[20]$ Hãy vẽ các cây tương tự như Hình 21 tương ứng với các biểu thức số học (a) $2(a - b/c)$; (b) $a + b + 5c$.

**17.** $[01]$ Nếu $F$ là Hình 19 được xem như một rừng, thì nút nào là $\text{parent}(F[1, 2, 2])$?

**18.** $[08]$ Trong Danh sách $(3)$, $L[5, 1, 1]$ là gì? $L[3, 1]$ là gì?

**19.** $[15]$ Hãy vẽ một sơ đồ Danh sách tương tự như $(7)$ cho Danh sách $L = (a, (L))$. Trong danh sách này, $L[2]$ là gì? $L[2, 1, 1]$ là gì?

**20.** $[M21]$ Định nghĩa một *cây 0-2* (0-2-tree) là một cây mà trong đó mỗi nút có đúng không hoặc hai người con. (Một cách hình thức, một cây 0-2 bao gồm một nút duy nhất, gọi là gốc của nó, cộng với $0$ hoặc $2$ cây 0-2 rời nhau.) Hãy chứng tỏ rằng mọi cây 0-2 đều có một số lẻ các nút; và hãy chỉ ra một tương ứng một-một giữa các cây nhị phân có $n$ nút và các cây 0-2 (có thứ tự) có $2n + 1$ nút.

<!-- [Vol. 1 | Book Page 318 | PDF Page 334] -->

**21.** $[M22]$ Nếu một cây có $n_1$ nút bậc $1$, $n_2$ nút bậc $2$, $\ldots$, và $n_m$ nút bậc $m$, thì nó có bao nhiêu nút tận cùng?

**► 22.** $[21]$ Các khổ giấy tiêu chuẩn châu Âu $\text{A0}, \text{A1}, \text{A2}, \ldots$ là các hình chữ nhật có tỷ lệ hai cạnh là $\sqrt{2}$ chia $1$. Do đó nếu ta cắt đôi một tờ giấy khổ $\text{A}n$, ta sẽ thu được hai tờ giấy khổ $\text{A}(n + 1)$. Hãy sử dụng nguyên lý này để thiết kế một cách biểu diễn đồ họa cho các cây nhị phân, và minh họa ý tưởng của bạn bằng cách vẽ biểu diễn của $2.3.1\text{--}(1)$ dưới đây.
