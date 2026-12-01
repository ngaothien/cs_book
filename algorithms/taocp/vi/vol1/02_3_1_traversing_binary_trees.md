<!-- [Vol. 1 | Book Page 318 | PDF Page 334] -->

### 2.3.1. Duyệt cây nhị phân

Việc nắm vững các tính chất của cây nhị phân trước khi khảo sát sâu hơn về cây là điều rất quan trọng, bởi lẽ các cây tổng quát bên trong máy tính thường được biểu diễn thông qua một cây nhị phân tương đương nào đó.

Ta đã định nghĩa cây nhị phân là một tập hợp hữu hạn các nút hoặc là rỗng, hoặc bao gồm một nút gốc cùng với hai cây nhị phân. Định nghĩa này gợi ý một cách tự nhiên để biểu diễn cây nhị phân bên trong máy tính: Ta có thể đặt hai liên kết, $\texttt{LLINK}$ và $\texttt{RLINK}$, bên trong mỗi nút, cùng với một biến liên kết $\texttt{T}$ đóng vai trò là "con trỏ trỏ tới cây". Nếu cây rỗng, $\texttt{T} = \Lambda$; ngược lại, $\texttt{T}$ là địa chỉ của nút gốc của cây, còn $\texttt{LLINK(T)}$ và $\texttt{RLINK(T)}$ lần lượt là các con trỏ trỏ tới cây con trái và cây con phải của nút gốc. Các quy tắc này định nghĩa một cách đệ quy cách biểu diễn trong bộ nhớ của bất kỳ cây nhị phân nào; chẳng hạn,

![Cây nhị phân (1)](../../assets/vol1/sec2_3_1_eq1_binary_tree.png)
$$\tag{1}$$

được biểu diễn bởi

![Biểu diễn trong bộ nhớ (2) của cây nhị phân (1)](../../assets/vol1/sec2_3_1_eq2_memory_representation.png)
$$\tag{2}$$

Cách biểu diễn đơn giản và tự nhiên trong bộ nhớ này lý giải tầm quan trọng đặc biệt của các cấu trúc cây nhị phân. Ta sẽ thấy trong Mục 2.3.2 rằng các cây tổng quát có thể được biểu diễn một cách thuận tiện dưới dạng các cây nhị phân. Hơn nữa, bản thân nhiều cây phát sinh trong các ứng dụng vốn đã mang tính nhị phân, do đó cây nhị phân tự nó đã là một đối tượng đáng quan tâm.

<!-- [Vol. 1 | Book Page 319 | PDF Page 335] -->

Có rất nhiều thuật toán thao tác trên các cấu trúc cây, và một ý tưởng xuất hiện lặp đi lặp lại trong các thuật toán đó là khái niệm *duyệt* (traversing) hay "đi qua" một cây. Đây là một phương pháp khảo sát các nút của cây một cách có hệ thống sao cho mỗi nút được thăm đúng một lần. Một phép duyệt toàn bộ cây mang lại cho ta một cách sắp xếp tuyến tính các nút, và nhiều thuật toán sẽ trở nên thuận lợi hơn nếu ta có thể nói về nút "tiếp theo" đi sau hoặc đi trước một nút cho trước trong một dãy như vậy.

Có ba cách chính có thể được dùng để duyệt một cây nhị phân: Ta có thể thăm các nút theo *thứ tự trước* (preorder), *thứ tự giữa* (inorder), hoặc *thứ tự sau* (postorder). Ba phương pháp này được định nghĩa đệ quy như sau. Khi cây nhị phân rỗng, nó được "duyệt" bằng cách không làm gì cả; ngược lại, phép duyệt diễn ra qua ba bước:

$$\begin{array}{l@{\qquad\qquad}l}
\quad\text{Duyệt theo thứ tự trước} & \quad\text{Duyệt theo thứ tự giữa} \\[3pt]
\text{Thăm nút gốc} & \text{Duyệt cây con trái} \\
\text{Duyệt cây con trái} & \text{Thăm nút gốc} \\
\text{Duyệt cây con phải} & \text{Duyệt cây con phải}
\end{array}$$

$$\begin{array}{l}
\quad\text{Duyệt theo thứ tự sau} \\[3pt]
\text{Duyệt cây con trái} \\
\text{Duyệt cây con phải} \\
\text{Thăm nút gốc}
\end{array}$$

Nếu áp dụng các định nghĩa này cho cây nhị phân ở $(1)$ và $(2)$, ta thấy rằng các nút theo thứ tự trước là
$$A\ \ B\ \ D\ \ C\ \ E\ \ G\ \ F\ \ H\ \ J.\tag{3}$$
(Đầu tiên là nút gốc $A$, tiếp theo là cây con trái

![Cây con trái B-D](../../assets/vol1/sec2_3_1_left_subtree_bd.png)

theo thứ tự trước, và cuối cùng ta duyệt cây con phải theo thứ tự trước.) Đối với thứ tự giữa, ta thăm nút gốc xen giữa các lần thăm những nút của mỗi cây con, về bản chất giống như thể các nút được "chiếu" thẳng xuống một đường nằm ngang duy nhất, và điều này cho ta dãy
$$D\ \ B\ \ A\ \ E\ \ G\ \ C\ \ H\ \ F\ \ J.\tag{4}$$
Thứ tự sau đối với các nút của cây nhị phân này, một cách tương tự, là
$$D\ \ B\ \ G\ \ E\ \ H\ \ J\ \ F\ \ C\ \ A.\tag{5}$$

Ta sẽ thấy rằng ba cách sắp xếp các nút của một cây nhị phân thành một dãy như trên là cực kỳ quan trọng, vì chúng gắn bó mật thiết với hầu hết các phương pháp xử lý cây trên máy tính. Các tên gọi *thứ tự trước* (preorder), *thứ tự giữa* (inorder), và *thứ tự sau* (postorder) tất nhiên bắt nguồn từ vị trí tương đối của nút gốc so với các cây con của nó. Trong nhiều ứng dụng của cây nhị phân, có sự đối xứng giữa ý nghĩa của các cây con trái và các cây con phải, và trong những trường hợp như vậy thuật ngữ *thứ tự đối xứng* (symmetric order) được dùng làm từ đồng nghĩa với thứ tự giữa (inorder). Thứ tự giữa, vốn đặt nút gốc

<!-- [Vol. 1 | Book Page 320 | PDF Page 336] -->

![Hình 23. Thuật toán T duyệt theo thứ tự giữa.](../../assets/vol1/fig23_algorithm_t_inorder_traversal.png)

**Hình 23.** Thuật toán T duyệt theo thứ tự giữa.

ở chính giữa, về bản chất là đối xứng giữa trái và phải: Nếu cây nhị phân được lấy đối xứng gương qua một trục thẳng đứng, thì thứ tự đối xứng đơn giản là bị đảo ngược lại.

Một định nghĩa được phát biểu dưới dạng đệ quy, chẳng hạn như định nghĩa vừa nêu cho ba thứ tự cơ bản, phải được biên soạn lại để có thể áp dụng trực tiếp vào việc cài đặt trên máy tính. Các phương pháp tổng quát để thực hiện việc này được thảo luận trong Chương 8; thông thường ta sử dụng một ngăn xếp phụ trợ, như trong thuật toán dưới đây:

**Thuật toán T** (*Duyệt cây nhị phân theo thứ tự giữa*). Giả sử $\texttt{T}$ là một con trỏ trỏ tới một cây nhị phân có biểu diễn như trong $(2)$; thuật toán này thăm tất cả các nút của cây nhị phân theo thứ tự giữa, có sử dụng một ngăn xếp phụ trợ $\texttt{A}$.

- **T1.** [Khởi tạo.] Đặt ngăn xếp $\texttt{A}$ thành rỗng, và gán biến liên kết $\texttt{P} \leftarrow \texttt{T}$.
- **T2.** [$\texttt{P} = \Lambda$?] Nếu $\texttt{P} = \Lambda$, chuyển sang bước T4.
- **T3.** [$\text{Ngăn xếp} \Leftarrow \texttt{P}$.] (Lúc này $\texttt{P}$ trỏ tới một cây nhị phân khác rỗng cần được duyệt.) Đặt $\texttt{A} \Leftarrow \texttt{P}$; tức là đẩy giá trị của $\texttt{P}$ vào ngăn xếp $\texttt{A}$. (Xem Mục 2.2.1.) Sau đó đặt $\texttt{P} \leftarrow \texttt{LLINK(P)}$ và quay lại bước T2.
- **T4.** [$\texttt{P} \Leftarrow \text{Ngăn xếp}$.] Nếu ngăn xếp $\texttt{A}$ rỗng, thuật toán kết thúc; ngược lại, lấy $\texttt{P} \Leftarrow \texttt{A}$.
- **T5.** [Thăm $\texttt{P}$.] Thăm $\texttt{NODE(P)}$. Sau đó đặt $\texttt{P} \leftarrow \texttt{RLINK(P)}$ và quay lại bước T2. $\blacksquare$

Ở bước cuối cùng của thuật toán này, từ "thăm" (visit) có nghĩa là ta thực hiện bất kỳ hoạt động nào được dự định trong khi cây đang được duyệt. Thuật toán T chạy giống như một đồng thường trình (coroutine) đối với hoạt động kia: Chương trình chính kích hoạt đồng thường trình bất cứ khi nào nó muốn $\texttt{P}$ di chuyển từ một nút sang phần tử kế tiếp theo thứ tự giữa của nút đó. Tất nhiên, vì đồng thường trình này chỉ gọi thường trình chính tại một nơi duy nhất, nên nó không khác mấy so với một chương trình con (xem Mục 1.4.2). Thuật toán T giả định rằng hoạt động bên ngoài không xóa $\texttt{NODE(P)}$ cũng như bất kỳ nút tổ tiên nào của nó khỏi cây.

Giờ đây độc giả nên thử chạy từng bước Thuật toán T bằng cách dùng cây nhị phân $(2)$ làm trường hợp kiểm thử, nhằm hiểu rõ lý do đằng sau thủ tục này. Khi đến bước T3, ta muốn duyệt cây nhị phân có gốc được trỏ bởi con trỏ $\texttt{P}$. Ý tưởng là lưu $\texttt{P}$ vào một ngăn xếp rồi đi duyệt cây con trái; khi việc này hoàn tất, ta sẽ đi tới bước T4 và sẽ tìm thấy lại

<!-- [Vol. 1 | Book Page 321 | PDF Page 337] -->

giá trị cũ của $\texttt{P}$ trên ngăn xếp. Sau khi thăm nút gốc $\texttt{NODE(P)}$ ở bước T5, công việc còn lại là duyệt cây con phải.

Thuật toán T là đại diện tiêu biểu cho nhiều thuật toán khác mà ta sẽ gặp sau này, vì vậy rất bổ ích nếu ta xem xét một chứng minh hình thức cho những nhận xét vừa nêu ở đoạn trên. Bây giờ ta hãy thử *chứng minh* rằng Thuật toán T duyệt một cây nhị phân gồm $n$ nút theo thứ tự giữa, bằng cách sử dụng quy nạp theo $n$. Mục tiêu của ta sẽ dễ dàng đạt được nếu ta chứng minh được một kết quả tổng quát hơn một chút:

> *Bắt đầu tại bước T2 với $\texttt{P}$ là một con trỏ trỏ tới một cây nhị phân gồm $n$ nút và với ngăn xếp $\texttt{A}$ đang chứa $\texttt{A}[1]\ldots\texttt{A}[m]$ với $m \ge 0$ nào đó, thủ tục gồm các bước T2–T5 sẽ duyệt cây nhị phân đang xét theo thứ tự giữa, và sau đó sẽ đi đến bước T4 với ngăn xếp $\texttt{A}$ trở về lại giá trị ban đầu $\texttt{A}[1]\ldots\texttt{A}[m]$ của nó.*

Khẳng định này hiển nhiên đúng khi $n = 0$, do bước T2. Nếu $n > 0$, gọi $\texttt{P}_0$ là giá trị của $\texttt{P}$ khi bắt đầu vào bước T2. Vì $\texttt{P}_0 \ne \Lambda$, ta sẽ thực hiện bước T3, nghĩa là ngăn xếp $\texttt{A}$ bị đổi thành $\texttt{A}[1]\ldots\texttt{A}[m]\,\texttt{P}_0$ và $\texttt{P}$ được đặt bằng $\texttt{LLINK}(\texttt{P}_0)$. Lúc này cây con trái có ít hơn $n$ nút, nên theo giả thiết quy nạp ta sẽ duyệt cây con trái theo thứ tự giữa và cuối cùng sẽ đi đến bước T4 với $\texttt{A}[1]\ldots\texttt{A}[m]\,\texttt{P}_0$ trên ngăn xếp. Bước T4 đưa ngăn xếp trở lại $\texttt{A}[1]\ldots\texttt{A}[m]$ và đặt $\texttt{P} \leftarrow \texttt{P}_0$. Bước T5 bây giờ thăm $\texttt{NODE}(\texttt{P}_0)$ và đặt $\texttt{P} \leftarrow \texttt{RLINK}(\texttt{P}_0)$. Lúc này cây con phải có ít hơn $n$ nút, nên theo giả thiết quy nạp ta sẽ duyệt cây con phải theo thứ tự giữa và đi đến bước T4 như yêu cầu. Toàn bộ cây đã được duyệt theo thứ tự giữa, theo đúng định nghĩa của thứ tự đó. Chứng minh hoàn tất.

Một thuật toán gần như hệt vậy có thể được thiết lập để duyệt cây nhị phân theo thứ tự trước (xem bài tập 12). Việc thực hiện phép duyệt theo thứ tự sau khó hơn đôi chút (xem bài tập 13), và vì lý do này mà đối với cây nhị phân thì thứ tự sau không quan trọng bằng các thứ tự kia.

Sẽ rất thuận tiện nếu ta định nghĩa một ký hiệu mới cho các nút kế tiếp (successor) và các nút liền trước (predecessor) của các nút theo những thứ tự khác nhau này. Nếu $\texttt{P}$ trỏ tới một nút của một cây nhị phân, đặt
$$\begin{aligned}
\texttt{P*} &= \text{địa chỉ nút kế tiếp của } \texttt{NODE(P)} \text{ theo thứ tự trước;} \\
\texttt{P\$} &= \text{địa chỉ nút kế tiếp của } \texttt{NODE(P)} \text{ theo thứ tự giữa;} \\
\texttt{P}\sharp &= \text{địa chỉ nút kế tiếp của } \texttt{NODE(P)} \text{ theo thứ tự sau;} \\
\texttt{*P} &= \text{địa chỉ nút liền trước của } \texttt{NODE(P)} \text{ theo thứ tự trước;} \\
\texttt{\$P} &= \text{địa chỉ nút liền trước của } \texttt{NODE(P)} \text{ theo thứ tự giữa;} \\
\sharp\texttt{P} &= \text{địa chỉ nút liền trước của } \texttt{NODE(P)} \text{ theo thứ tự sau.}
\end{aligned}\tag{6}$$
Nếu không tồn tại nút kế tiếp hay nút liền trước như vậy của $\texttt{NODE(P)}$, thì giá trị $\texttt{LOC(T)}$ thường được sử dụng, trong đó $\texttt{T}$ là một con trỏ ngoài trỏ tới cây đang xét. Ta có $\texttt{*(P*)} = \texttt{(*P)*} = \texttt{P}$, $\texttt{\$(P\$)} = \texttt{(\$P)\$} = \texttt{P}$, và $\sharp(\texttt{P}\sharp) = (\sharp\texttt{P})\sharp = \texttt{P}$. Để lấy ví dụ cho ký hiệu này, giả sử $\texttt{INFO(P)}$ là chữ cái được ghi trong $\texttt{NODE(P)}$ ở cây $(2)$; khi đó nếu $\texttt{P}$ trỏ tới nút gốc, ta có $\texttt{INFO(P)} = A$, $\texttt{INFO(P*)} = B$, $\texttt{INFO(P\$)} = E$, $\texttt{INFO(\$P)} = B$, $\texttt{INFO}(\sharp\texttt{P}) = C$, và $\texttt{P}\sharp = \texttt{*P} = \texttt{LOC(T)}$.

Tại thời điểm này có lẽ độc giả sẽ cảm thấy hơi bỡ ngỡ về ý nghĩa trực giác của $\texttt{P*}$, $\texttt{P\$}$, v.v. Khi ta đi sâu hơn, các ý tưởng sẽ dần trở nên sáng tỏ; bài tập 16 ở cuối mục này cũng có thể giúp ích. Ký hiệu "$\texttt{\$}$" trong "$\texttt{P\$}$" nhằm gợi nhớ đến chữ cái S, viết tắt của "symmetric order" (thứ tự đối xứng).

<!-- [Vol. 1 | Book Page 322 | PDF Page 338] -->

Có một phương án thay thế quan trọng cho cách biểu diễn cây nhị phân trong bộ nhớ được nêu ở $(2)$, tương tự phần nào với sự khác biệt giữa danh sách vòng và danh sách thẳng một chiều. Hãy để ý rằng trong cây $(2)$ có nhiều liên kết rỗng ($\Lambda$) hơn các con trỏ khác, và thực sự điều này đúng với mọi cây nhị phân được biểu diễn bằng phương pháp thông thường (xem bài tập 14). Nhưng ta không thực sự cần phải lãng phí ngần ấy không gian bộ nhớ. Chẳng hạn, ta có thể lưu trữ hai chỉ báo "thẻ" (tag) tại mỗi nút, chỉ tốn đúng hai bit bộ nhớ để cho biết $\texttt{LLINK}$ hay $\texttt{RLINK}$, hoặc cả hai, có phải là liên kết rỗng hay không; khi đó không gian bộ nhớ dành cho các liên kết tận cùng có thể được tận dụng vào những mục đích khác.

Một cách tận dụng tài tình phần không gian dư ra này đã được đề xuất bởi A. J. Perlis và C. Thornton, những người đã phát minh ra cái gọi là biểu diễn cây *nối chỉ* (threaded tree — hay cây có luồng). Trong phương pháp này, các liên kết tận cùng được thay thế bằng các "dây chỉ" (threads) trỏ tới các phần khác của cây, nhằm hỗ trợ cho việc duyệt cây. Cây nối chỉ tương đương với $(2)$ là

![Cây nối chỉ (7) tương đương với (2)](../../assets/vol1/sec2_3_1_eq7_threaded_tree.png)
$$\tag{7}$$

Ở đây các đường chấm chấm biểu thị các "dây chỉ", vốn luôn đi lên một nút cao hơn trong cây. Bây giờ *mỗi* nút đều có hai liên kết: Một số nút, như $C$, có hai liên kết thông thường trỏ tới cây con trái và cây con phải; những nút khác, như $H$, có hai liên kết chỉ; và một số nút có một liên kết thuộc mỗi loại. Các dây chỉ đặc biệt xuất phát từ $D$ và $J$ sẽ được giải thích sau. Chúng xuất hiện ở các nút "ngoài cùng bên trái" và "ngoài cùng bên phải".

Trong biểu diễn bộ nhớ của một cây nhị phân nối chỉ, ta cần phải phân biệt giữa các liên kết chấm chấm và các liên kết nét liền; việc này có thể được thực hiện như gợi ý ở trên bằng hai trường phụ trợ một-bit trong mỗi nút, $\texttt{LTAG}$ và $\texttt{RTAG}$. Biểu diễn nối chỉ có thể được định nghĩa chính xác như sau:

$$\begin{array}{l@{\qquad}l}
\text{Biểu diễn không nối chỉ} & \quad\text{Biểu diễn nối chỉ} \\[3pt]
\quad\texttt{LLINK(P)} = \Lambda & \texttt{LTAG(P)} = 1,\ \ \texttt{LLINK(P)} = \texttt{\$P} \\
\quad\texttt{LLINK(P)} = \texttt{Q} \ne \Lambda & \texttt{LTAG(P)} = 0,\ \ \texttt{LLINK(P)} = \texttt{Q} \\
\quad\texttt{RLINK(P)} = \Lambda & \texttt{RTAG(P)} = 1,\ \ \texttt{RLINK(P)} = \texttt{P\$} \\
\quad\texttt{RLINK(P)} = \texttt{Q} \ne \Lambda & \texttt{RTAG(P)} = 0,\ \ \texttt{RLINK(P)} = \texttt{Q}
\end{array}$$

Theo định nghĩa này, mỗi liên kết chỉ mới sẽ trỏ trực tiếp tới nút liền trước hoặc nút kế tiếp của nút đang xét, theo thứ tự đối xứng (thứ tự giữa). Hình 24 minh họa định hướng tổng quát của các liên kết chỉ trong một cây nhị phân bất kỳ.

Trong một số thuật toán, người ta có thể bảo đảm rằng nút gốc của bất kỳ cây con nào cũng luôn nằm ở vị trí bộ nhớ thấp hơn các nút khác của cây con đó. Khi ấy $\texttt{LTAG(P)}$ sẽ bằng $1$ khi và chỉ khi $\texttt{LLINK(P)} < \texttt{P}$, do đó $\texttt{LTAG}$ sẽ trở nên dư thừa. Bit $\texttt{RTAG}$ cũng sẽ dư thừa vì cùng lý do đó.

<!-- [Vol. 1 | Book Page 323 | PDF Page 339] -->

![Hình 24. Định hướng tổng quát của các liên kết chỉ trái và phải trong một cây nhị phân nối chỉ.](../../assets/vol1/fig24_thread_links_orientation.png)

**Hình 24.** Định hướng tổng quát của các liên kết chỉ trái và phải trong một cây nhị phân nối chỉ. Các đường lượn sóng biểu thị các liên kết hoặc dây chỉ đi tới các phần khác của cây.

Ưu điểm lớn của cây nối chỉ là các thuật toán duyệt trở nên đơn giản hơn. Chẳng hạn, thuật toán sau đây tính $\texttt{P\$}$ khi biết $\texttt{P}$:

**Thuật toán S** (*Nút kế tiếp theo thứ tự đối xứng (thứ tự giữa) trong một cây nhị phân nối chỉ*). Nếu $\texttt{P}$ trỏ tới một nút của một cây nhị phân nối chỉ, thuật toán này đặt $\texttt{Q} \leftarrow \texttt{P\$}$.

- **S1.** [$\texttt{RLINK(P)}$ là một dây chỉ?] Đặt $\texttt{Q} \leftarrow \texttt{RLINK(P)}$. Nếu $\texttt{RTAG(P)} = 1$, kết thúc thuật toán.
- **S2.** [Tìm về bên trái.] Nếu $\texttt{LTAG(Q)} = 0$, đặt $\texttt{Q} \leftarrow \texttt{LLINK(Q)}$ và lặp lại bước này. Ngược lại, thuật toán kết thúc. $\blacksquare$

Hãy chú ý rằng ở đây không cần tới ngăn xếp nào để hoàn thành công việc vốn phải dùng đến một ngăn xếp trong Thuật toán T. Thực tế, cách biểu diễn thông thường $(2)$ khiến ta không thể tìm $\texttt{P\$}$ một cách hiệu quả nếu chỉ được cho địa chỉ của một điểm ngẫu nhiên $\texttt{P}$ trong cây. Vì không có liên kết nào trỏ ngược lên trên trong biểu diễn không nối chỉ, nên không có manh mối nào cho biết những nút nào nằm phía trên một nút cho trước, trừ phi ta lưu giữ lại lịch sử về cách ta đã đi tới điểm đó. Ngăn xếp trong Thuật toán T cung cấp phần lịch sử cần thiết khi không có các dây chỉ.

Ta khẳng định rằng Thuật toán S là "hiệu quả", mặc dù tính chất này không hiển nhiên ngay lập tức, bởi vì bước S2 có thể được thực thi bất kỳ số lần nào. Xét đến vòng lặp ở bước S2, liệu rốt cuộc dùng một ngăn xếp có nhanh hơn chăng,

<!-- [Vol. 1 | Book Page 324 | PDF Page 340] -->

giống như Thuật toán T đã làm? Để khảo sát câu hỏi này, ta sẽ xét số lần trung bình mà bước S2 phải được thực hiện nếu $\texttt{P}$ là một điểm "ngẫu nhiên" trong cây; hay nói cách khác tương đương, ta sẽ xác định tổng số lần mà bước S2 được thực hiện nếu Thuật toán S được dùng lặp đi lặp lại để duyệt toàn bộ một cây.

Song song với việc tiến hành phân tích này, sẽ rất bổ ích nếu ta nghiên cứu các chương trình hoàn chỉnh cho cả hai Thuật toán S và T. Như thường lệ, ta cần cẩn thận thiết lập tất cả các thuật toán của mình sao cho chúng hoạt động đúng đắn cả với các cây nhị phân rỗng; và nếu $\texttt{T}$ là con trỏ trỏ tới cây, ta muốn $\texttt{LOC(T)*}$ và $\texttt{LOC(T)\$}$ lần lượt là các nút *đầu tiên* theo thứ tự trước hoặc thứ tự đối xứng. Đối với các cây nối chỉ, hóa ra mọi thứ sẽ vận hành rất đẹp nếu $\texttt{NODE(LOC(T))}$ được biến thành một "đầu danh sách" (list head) cho cây, với
$$\begin{aligned}
\texttt{LLINK(HEAD)} &= \texttt{T}, & \qquad \texttt{LTAG(HEAD)} &= 0, \\
\texttt{RLINK(HEAD)} &= \texttt{HEAD}, & \qquad \texttt{RTAG(HEAD)} &= 0.
\end{aligned}\tag{8}$$
(Ở đây $\texttt{HEAD}$ ký hiệu cho $\texttt{LOC(T)}$, địa chỉ của đầu danh sách.) Một cây nối chỉ rỗng sẽ thỏa mãn các điều kiện
$$\texttt{LLINK(HEAD)} = \texttt{HEAD},\qquad \texttt{LTAG(HEAD)} = 1.\tag{9}$$
Cây phát triển bằng cách chèn thêm các nút vào *bên trái* của đầu danh sách. (Các điều kiện khởi tạo này chủ yếu được quy định bởi thuật toán tính $\texttt{P*}$, xuất hiện trong bài tập 17.) Theo đúng các quy ước này, biểu diễn trong máy tính của cây nhị phân $(1)$, dưới dạng một cây nối chỉ, là

![Biểu diễn trong máy tính (10) của cây nối chỉ có Đầu danh sách](../../assets/vol1/sec2_3_1_eq10_threaded_memory_representation.png)
$$\tag{10}$$

Sau khi đã giải quyết xong các bước chuẩn bị này, giờ đây ta đã sẵn sàng xem xét các phiên bản $\text{MIX}$ của Thuật toán S và T. Các chương trình dưới đây giả định rằng các nút của cây nhị phân có dạng hai từ máy (two-word form)
$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{LTAG} & \multicolumn{2}{c|}{\texttt{LLINK}} & \multicolumn{2}{c|}{\texttt{INFO1}} \\
\hline
\texttt{RTAG} & \multicolumn{2}{c|}{\texttt{RLINK}} & \multicolumn{2}{c|}{\texttt{INFO2}} \\
\hline
\end{array}\;.$$
Trong một cây không nối chỉ, $\texttt{LTAG}$ và $\texttt{RTAG}$ sẽ luôn là "$\texttt{+}$" và các liên kết tận cùng sẽ được biểu diễn bởi số không. Trong một cây nối chỉ, ta sẽ dùng "$\texttt{+}$" cho các thẻ bằng $0$ và "$\texttt{-}$" cho các thẻ bằng $1$. Các tên viết tắt $\texttt{LLINKT}$ và $\texttt{RLINKT}$ sẽ được dùng để chỉ các trường kết hợp $\texttt{LTAG-LLINK}$ và $\texttt{RTAG-RLINK}$ tương ứng.

<!-- [Vol. 1 | Book Page 325 | PDF Page 341] -->

> $\text{[Đang xây dựng]}$ *Hai bit thẻ chiếm các vị trí dấu vốn không được sử dụng tới của một từ máy $\text{MIX}$, do đó chúng không tiêu tốn thêm chút không gian bộ nhớ nào. Tương tự, với máy tính $\text{MMIX}$, ta sẽ có thể sử dụng các bit có trọng số thấp nhất của các trường liên kết làm các bit thẻ "miễn phí", bởi vì các giá trị con trỏ nhìn chung sẽ là số chẵn, và bởi vì $\text{MMIX}$ sẽ giúp việc bỏ qua các bit bậc thấp khi truy cập địa chỉ bộ nhớ trở nên dễ dàng.*

Hai chương trình sau đây duyệt một cây nhị phân theo thứ tự đối xứng (tức là thứ tự giữa), định kỳ nhảy tới ô nhớ $\texttt{VISIT}$ với thanh ghi chỉ số $5$ trỏ tới nút hiện đang được quan tâm.

**Chương trình T.** Trong cách cài đặt Thuật toán T này, ngăn xếp được lưu giữ tại các ô nhớ $\texttt{A} + 1, \texttt{A} + 2, \ldots, \texttt{A} + \texttt{MAX}$; $\text{rI6}$ là con trỏ ngăn xếp và $\text{rI5} \equiv \texttt{P}$. $\texttt{OVERFLOW}$ (tràn) xảy ra nếu ngăn xếp phình ra quá lớn. Chương trình đã được sắp xếp lại đôi chút so với Thuật toán T (bước T2 xuất hiện ba lần), sao cho phép kiểm tra ngăn xếp rỗng không cần phải thực hiện khi đi trực tiếp từ T3 qua T2 sang T4.

$$\begin{array}{rlllll}
\mathit{01} & \texttt{LLINK} & \texttt{EQU} & \texttt{1:2} & & \\
\mathit{02} & \texttt{RLINK} & \texttt{EQU} & \texttt{1:2} & & \\
\mathit{03} & \texttt{T1} & \texttt{LD5} & \texttt{HEAD(LLINK)} & 1 & \underline{\text{T1. Khởi tạo.}}\ \text{Đặt } \texttt{P} \leftarrow \texttt{T}. \\
\mathit{04} & \texttt{T2A} & \texttt{J5Z} & \texttt{DONE} & 1 & \text{Dừng nếu } \texttt{P} = \Lambda. \\
\mathit{05} & & \texttt{ENT6} & \texttt{0} & 1 & \\
\mathit{06} & \texttt{T3} & \texttt{DEC6} & \texttt{MAX} & n & \underline{\text{T3. Ngăn xếp} \Leftarrow \texttt{P}.} \\
\mathit{07} & & \texttt{J6NN} & \texttt{OVERFLOW} & n & \text{Ngăn xếp đã đầy tới sức chứa chưa?} \\
\mathit{08} & & \texttt{INC6} & \texttt{MAX+1} & n & \text{Nếu chưa, tăng con trỏ ngăn xếp.} \\
\mathit{09} & & \texttt{ST5} & \texttt{A,6} & n & \text{Lưu } \texttt{P} \text{ vào ngăn xếp.} \\
\mathit{10} & & \texttt{LD5} & \texttt{0,5(LLINK)} & n & \texttt{P} \leftarrow \texttt{LLINK(P)}. \\
\mathit{11} & \texttt{T2B} & \texttt{J5NZ} & \texttt{T3} & n & \text{Tới T3 nếu } \texttt{P} \ne \Lambda. \\
\mathit{12} & \texttt{T4} & \texttt{LD5} & \texttt{A,6} & n & \underline{\text{T4. } \texttt{P} \Leftarrow \text{Ngăn xếp.}} \\
\mathit{13} & & \texttt{DEC6} & \texttt{1} & n & \text{Giảm con trỏ ngăn xếp.} \\
\mathit{14} & \texttt{T5} & \texttt{JMP} & \texttt{VISIT} & n & \underline{\text{T5. Thăm } \texttt{P}.} \\
\mathit{15} & & \texttt{LD5} & \texttt{1,5(RLINK)} & n & \texttt{P} \leftarrow \texttt{RLINK(P)}. \\
\mathit{16} & \texttt{T2C} & \texttt{J5NZ} & \texttt{T3} & n & \underline{\text{T2. } \texttt{P} = \Lambda\text{?}} \\
\mathit{17} & & \texttt{J6NZ} & \texttt{T4} & a & \text{Kiểm tra xem ngăn xếp có rỗng không.} \\
\mathit{18} & \texttt{DONE} & \ldots & & & \blacksquare
\end{array}$$

**Chương trình S.** Thuật toán S đã được bổ sung thêm các điều kiện khởi tạo và kết thúc để làm cho chương trình này tương đương và có thể so sánh được với Chương trình T.

$$\begin{array}{rlllll}
\mathit{01} & \texttt{LLINKT} & \texttt{EQU} & \texttt{0:2} & & \\
\mathit{02} & \texttt{RLINKT} & \texttt{EQU} & \texttt{0:2} & & \\
\mathit{03} & \texttt{S0} & \texttt{ENT5} & \texttt{HEAD} & 1 & \underline{\text{S0. Khởi tạo.}}\ \text{Đặt } \texttt{P} \leftarrow \texttt{HEAD}. \\
\mathit{04} & & \texttt{JMP} & \texttt{2F} & 1 & \\
\mathit{05} & \texttt{S3} & \texttt{JMP} & \texttt{VISIT} & n & \underline{\text{S3. Thăm } \texttt{P}.} \\
\mathit{06} & \texttt{S1} & \texttt{LD5N} & \texttt{1,5(RLINKT)} & n & \underline{\text{S1. } \texttt{RLINK(P)}\text{ là một dây chỉ?}} \\
\mathit{07} & & \texttt{J5NN} & \texttt{1F} & n & \text{Nhảy nếu } \texttt{RTAG(P)} = 1. \\
\mathit{08} & & \texttt{ENN6} & \texttt{0,5} & n - a & \text{Ngược lại đặt } \texttt{Q} \leftarrow \texttt{RLINK(P)}. \\
\mathit{09} & \texttt{S2} & \texttt{ENT5} & \texttt{0,6} & n & \underline{\text{S2. Tìm về bên trái.}}\ \text{Đặt } \texttt{P} \leftarrow \texttt{Q}. \\
\mathit{10} & \texttt{2H} & \texttt{LD6} & \texttt{0,5(LLINKT)} & n + 1 & \texttt{Q} \leftarrow \texttt{LLINKT(P)}. \\
\mathit{11} & & \texttt{J6P} & \texttt{S2} & n + 1 & \text{Nếu } \texttt{LTAG(P)} = 0\text{, lặp lại.} \\
\mathit{12} & \texttt{1H} & \texttt{ENT6} & \texttt{-HEAD,5} & n + 1 & \\
\mathit{13} & & \texttt{J6NZ} & \texttt{S3} & n + 1 & \text{Thăm trừ phi } \texttt{P} = \texttt{HEAD}.\quad\blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 326 | PDF Page 342] -->

Một phân tích về thời gian chạy xuất hiện kèm theo đoạn mã ở trên. Các đại lượng này rất dễ xác định, bằng cách sử dụng định luật Kirchhoff và các sự kiện thực tế là:
- **i)** trong Chương trình T, số lần chèn vào ngăn xếp phải bằng số lần lấy ra;
- **ii)** trong Chương trình S, $\texttt{LLINK}$ và $\texttt{RLINK}$ của mỗi nút được kiểm tra chính xác một lần;
- **iii)** số lần "thăm" bằng số nút trong cây.

Phép phân tích cho ta biết Chương trình T tốn $15n + a + 4$ đơn vị thời gian, và Chương trình S tốn $11n - a + 7$ đơn vị, trong đó $n$ là số nút trong cây và $a$ là số liên kết phải tận cùng (các nút không có cây con phải). Đại lượng $a$ có thể nhỏ tới mức bằng $1$, giả sử rằng $n \ne 0$, và có thể lớn tới mức bằng $n$. Nếu trái và phải đối xứng nhau, giá trị trung bình của $a$ là $(n + 1)/2$, như một hệ quả của các kết quả được chứng minh trong bài tập 14.

Các kết luận chính mà ta có thể rút ra trên cơ sở phân tích này là:
- **i)** Bước S2 của Thuật toán S tính trung bình chỉ được thực hiện *một lần* cho mỗi lần thực thi thuật toán đó, nếu $\texttt{P}$ là một nút ngẫu nhiên của cây.
- **ii)** Việc duyệt trên cây nối chỉ nhanh hơn đôi chút, vì nó không đòi hỏi thao tác trên ngăn xếp.
- **iii)** Thuật toán T cần nhiều không gian bộ nhớ hơn Thuật toán S do phải có ngăn xếp phụ trợ. Trong Chương trình T, ta đã lưu ngăn xếp trong các ô nhớ liên tiếp; do đó ta đã phải đặt một cận (giới hạn) tùy ý lên kích thước của nó. Sẽ rất rắc rối nếu cận này bị vượt quá, vì vậy nó phải được đặt khá lớn (xem bài tập 10); thành thử yêu cầu bộ nhớ của Chương trình T lớn hơn đáng kể so với Chương trình S. Không hiếm khi một ứng dụng máy tính phức tạp sẽ phải duyệt độc lập nhiều cây cùng một lúc, và khi đó sẽ cần một ngăn xếp riêng biệt cho mỗi cây nếu dùng Chương trình T. Điều này gợi ý rằng Chương trình T có thể sử dụng cấp phát liên kết cho ngăn xếp của nó (xem bài tập 20); khi đó thời gian thực thi của nó trở thành $30n + a + 4$ đơn vị, chậm hơn khoảng gấp đôi so với trước, mặc dù tốc độ duyệt có thể không quá quan trọng khi cộng thêm thời gian thực thi của đồng thường trình kia vào. Một phương án khác nữa là lưu giữ các liên kết ngăn xếp ngay bên trong bản thân cây theo một cách khéo léo, như được thảo luận trong bài tập 21.
- **iv)** Tất nhiên, Thuật toán S tổng quát hơn Thuật toán T, vì nó cho phép ta đi từ $\texttt{P}$ sang $\texttt{P\$}$ ngay cả khi ta không nhất thiết phải duyệt toàn bộ cây nhị phân.

Vì vậy, xét về phương diện duyệt cây, cây nhị phân nối chỉ ưu việt hơn hẳn so với cây không nối chỉ. Trong một số ứng dụng, những ưu điểm này bị bù trừ bởi thời gian tăng lên đôi chút cần thiết để chèn và xóa các nút trong một cây nối chỉ. Đôi khi ta cũng có thể tiết kiệm không gian bộ nhớ bằng cách "chia sẻ" (dùng chung) các cây con chung với biểu diễn không nối chỉ, trong khi cây nối chỉ đòi hỏi phải tuân thủ một cấu trúc cây nghiêm ngặt mà không có sự chồng lấn giữa các cây con.

Các liên kết chỉ cũng có thể được dùng để tính $\texttt{P*}$, $\texttt{\$P}$, và $\sharp\texttt{P}$ với hiệu quả tương đương như Thuật toán S. Các hàm $\texttt{*P}$ và $\texttt{P}\sharp$ khó tính hơn một chút,

<!-- [Vol. 1 | Book Page 327 | PDF Page 343] -->

cũng giống như trong các biểu diễn cây không nối chỉ. Độc giả rất nên làm bài tập 17.

Phần lớn tính hữu dụng của cây nối chỉ sẽ biến mất nếu ngay từ đầu việc thiết lập các liên kết chỉ đã khó khăn. Điều làm cho ý tưởng này thực sự khả thi là các cây nối chỉ phát triển gần như dễ dàng ngang với các cây thông thường. Ta có thuật toán sau đây:

**Thuật toán I** (*Chèn vào một cây nhị phân nối chỉ*). Thuật toán này gắn một nút đơn lẻ, $\texttt{NODE(Q)}$, làm cây con phải của $\texttt{NODE(P)}$, nếu cây con phải đang rỗng (tức là nếu $\texttt{RTAG(P)} = 1$); ngược lại, nó chèn $\texttt{NODE(Q)}$ vào giữa $\texttt{NODE(P)}$ và $\texttt{NODE(RLINK(P))}$, biến nút sau thành nút con phải của $\texttt{NODE(Q)}$. Cây nhị phân nơi diễn ra phép chèn được giả sử là đã nối chỉ như trong $(10)$; để xem một biến thể sửa đổi, hãy xem bài tập 23.

- **I1.** [Điều chỉnh các thẻ và liên kết.] Đặt $\texttt{RLINK(Q)} \leftarrow \texttt{RLINK(P)}$, $\texttt{RTAG(Q)} \leftarrow \texttt{RTAG(P)}$, $\texttt{RLINK(P)} \leftarrow \texttt{Q}$, $\texttt{RTAG(P)} \leftarrow 0$, $\texttt{LLINK(Q)} \leftarrow \texttt{P}$, $\texttt{LTAG(Q)} \leftarrow 1$.
- **I2.** [$\texttt{RLINK(P)}$ trước đó có phải là một dây chỉ không?] Nếu $\texttt{RTAG(Q)} = 0$, đặt $\texttt{LLINK(Q\$)} \leftarrow \texttt{Q}$. (Ở đây $\texttt{Q\$}$ được xác định bởi Thuật toán S, thuật toán này vẫn sẽ hoạt động đúng đắn mặc dù lúc này $\texttt{LLINK(Q\$)}$ đang trỏ tới $\texttt{NODE(P)}$ thay vì $\texttt{NODE(Q)}$. Bước này chỉ cần thiết khi chèn vào giữa một cây nối chỉ thay vì chỉ đơn thuần chèn một nút lá mới.) $\blacksquare$

Bằng cách đảo ngược vai trò của trái và phải (cụ thể là thay $\texttt{Q\$}$ bằng $\texttt{\$Q}$ ở bước I2), ta thu được một thuật toán chèn vào bên trái theo cách tương tự.

Cuộc thảo luận của chúng ta về cây nhị phân nối chỉ cho đến nay đã sử dụng các liên kết chỉ ở cả hai phía trái và phải. Có một giải pháp trung dung quan trọng nằm giữa hai phương pháp biểu diễn hoàn toàn không nối chỉ và hoàn toàn nối chỉ: Một *cây nhị phân nối chỉ phải* (right-threaded binary tree) kết hợp cả hai cách tiếp cận bằng cách sử dụng các $\texttt{RLINK}$ được nối chỉ, trong khi vẫn biểu diễn các cây con trái rỗng bằng $\texttt{LLINK} = \Lambda$. (Tương tự, một cây nhị phân nối chỉ trái chỉ nối chỉ cho các $\texttt{LLINK}$ rỗng.) Thuật toán S không sử dụng một cách cốt yếu các $\texttt{LLINK}$ được nối chỉ; nếu ta đổi phép kiểm tra "$\texttt{LTAG} = 0$" ở bước S2 thành "$\texttt{LLINK} \ne \Lambda$", ta sẽ thu được một thuật toán duyệt các cây nhị phân nối chỉ phải theo thứ tự đối xứng. Chương trình S hoạt động mà không cần thay đổi gì trong trường hợp nối chỉ phải. Rất nhiều ứng dụng của cấu trúc cây nhị phân chỉ đòi hỏi việc duyệt cây từ trái sang phải bằng các hàm $\texttt{P\$}$ và/hoặc $\texttt{P*}$, và đối với những ứng dụng này thì không cần phải nối chỉ các $\texttt{LLINK}$. Chúng ta đã mô tả việc nối chỉ theo cả hai hướng trái và phải nhằm chỉ ra tính đối xứng và các khả năng của vấn đề, nhưng trên thực tế việc nối chỉ một phía phổ biến hơn nhiều.

Bây giờ ta hãy xét một tính chất quan trọng của cây nhị phân, cùng mối liên hệ của nó với phép duyệt. Hai cây nhị phân $T$ và $T'$ được gọi là *đồng dạng* (similar) nếu chúng có cùng cấu trúc; một cách hình thức, điều này có nghĩa là (a) cả hai đều rỗng, hoặc (b) cả hai đều khác rỗng và các cây con trái và phải của chúng tương ứng đồng dạng với nhau. Tính đồng dạng, nói một cách không hình thức, có nghĩa là các sơ đồ của $T$ và $T'$ có cùng "hình dáng". Một cách diễn đạt khác của tính đồng dạng là nói rằng có một tương ứng một-một giữa các nút của $T$ và $T'$ bảo toàn cấu trúc:

<!-- [Vol. 1 | Book Page 328 | PDF Page 344] -->

Nếu các nút $u_1$ và $u_2$ trong $T$ tương ứng lần lượt với $u'_1$ và $u'_2$ trong $T'$, thì $u_1$ nằm trong cây con trái của $u_2$ khi và chỉ khi $u'_1$ nằm trong cây con trái của $u'_2$, và điều tương tự cũng đúng cho các cây con phải.

Hai cây nhị phân $T$ và $T'$ được gọi là *tương đương* (equivalent) nếu chúng đồng dạng và nếu các nút tương ứng chứa cùng thông tin. Một cách hình thức, gọi $\text{info}(u)$ là thông tin chứa trong một nút $u$; hai cây là tương đương khi và chỉ khi (a) cả hai đều rỗng, hoặc (b) cả hai đều khác rỗng và $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$ đồng thời các cây con trái và phải của chúng tương ứng tương đương với nhau.

Để lấy ví dụ cho các định nghĩa này, hãy xét bốn cây nhị phân

![Bốn cây nhị phân minh họa tính đồng dạng và tính tương đương](../../assets/vol1/sec2_3_1_four_binary_trees.png)

trong đó hai cây đầu tiên là không đồng dạng. Cây thứ hai, thứ ba và thứ tư là đồng dạng và, trên thực tế, cây thứ hai và cây thứ tư là tương đương.

Một số ứng dụng máy tính liên quan đến cấu trúc cây đòi hỏi một thuật toán để quyết định xem hai cây nhị phân có đồng dạng hay tương đương hay không. Định lý sau đây rất hữu ích về mặt này:

**Định lý A.** *Giả sử các nút của hai cây nhị phân $T$ và $T'$ lần lượt là*
$$u_1, u_2, \ldots, u_n \qquad\text{và}\qquad u'_1, u'_2, \ldots, u'_{n'}$$
*theo thứ tự trước. Với bất kỳ nút $u$ nào, đặt*
$$\begin{aligned}
l(u) &= 1 \quad\text{nếu } u \text{ có cây con trái khác rỗng,} &\quad l(u) &= 0 \quad\text{trong trường hợp ngược lại;} \\
r(u) &= 1 \quad\text{nếu } u \text{ có cây con phải khác rỗng,} &\quad r(u) &= 0 \quad\text{trong trường hợp ngược lại.}
\end{aligned}\tag{11}$$
*Khi đó $T$ và $T'$ đồng dạng khi và chỉ khi $n = n'$ và*
$$l(u_j) = l(u'_j),\qquad r(u_j) = r(u'_j)\qquad\text{với } 1 \le j \le n.\tag{12}$$
*Hơn nữa, $T$ và $T'$ tương đương khi và chỉ khi ngoài ra ta còn có*
$$\text{info}(u_j) = \text{info}(u'_j)\qquad\text{với } 1 \le j \le n.\tag{13}$$

Hãy chú ý rằng $l$ và $r$ là nội dung (bù) của các bit $\texttt{LTAG}$ và $\texttt{RTAG}$ trong một cây nối chỉ. Định lý này đặc trưng hóa bất kỳ cấu trúc cây nhị phân nào thông qua hai dãy gồm các số $0$ và $1$.

*Chứng minh.* Rõ ràng là điều kiện để hai cây nhị phân tương đương sẽ suy ra ngay lập tức nếu ta chứng minh được điều kiện đồng dạng; hơn nữa các điều kiện $n = n'$ và $(12)$ chắc chắn là điều kiện cần, bởi vì các nút tương ứng của các cây đồng dạng phải có cùng vị trí trong thứ tự trước. Do đó, chỉ cần chứng minh rằng các điều kiện $(12)$ và $n = n'$ là đủ để bảo đảm tính đồng dạng của $T$ và $T'$. Phép chứng minh được tiến hành bằng quy nạp theo $n$, sử dụng kết quả bổ trợ sau đây:

<!-- [Vol. 1 | Book Page 329 | PDF Page 345] -->

**Bổ đề P.** *Giả sử các nút của một cây nhị phân khác rỗng là $u_1, u_2, \ldots, u_n$ theo thứ tự trước, và đặt $f(u) = l(u) + r(u) - 1$. Khi đó*
$$f(u_1) + f(u_2) + \cdots + f(u_n) = -1,\quad\text{và}\quad f(u_1) + \cdots + f(u_k) \ge 0,\ \ 1 \le k < n.\tag{14}$$

*Chứng minh.* Kết quả hiển nhiên đúng với $n = 1$. Nếu $n > 1$, cây nhị phân bao gồm nút gốc $u_1$ của nó và các nút tiếp theo. Nếu $f(u_1) = 0$, thì hoặc cây con trái hoặc cây con phải là rỗng, nên điều kiện hiển nhiên đúng theo giả thiết quy nạp. Nếu $f(u_1) = 1$, giả sử cây con trái có $n_l$ nút; theo giả thiết quy nạp ta có
$$f(u_1) + \cdots + f(u_k) > 0\quad\text{với } 1 \le k \le n_l,\qquad f(u_1) + \cdots + f(u_{n_l+1}) = 0,\tag{15}$$
và điều kiện $(14)$ lại một lần nữa hiển nhiên đúng. $\blacksquare$

(Để xem các định lý khác tương tự với Bổ đề P, hãy xem phần thảo luận về ký pháp Ba Lan trong Chương 10.)

Để hoàn tất chứng minh Định lý A, ta lưu ý rằng định lý hiển nhiên đúng khi $n = 0$. Nếu $n > 0$, định nghĩa của thứ tự trước suy ra rằng $u_1$ và $u'_1$ là các nút gốc tương ứng của hai cây, và tồn tại các số nguyên $n_l$ và $n'_l$ (kích thước của các cây con trái) sao cho
$$\begin{aligned}
&u_2, \ldots, u_{n_l+1}\ \text{và}\ u'_2, \ldots, u'_{n'_l+1}\ \text{là các cây con trái của } T \text{ và } T'; \\
&u_{n_l+2}, \ldots, u_n\ \text{và}\ u'_{n'_l+2}, \ldots, u'_n\ \text{là các cây con phải của } T \text{ và } T'.
\end{aligned}$$
Phép chứng minh quy nạp sẽ hoàn tất nếu ta chỉ ra được $n_l = n'_l$. Có ba trường hợp:

- nếu $l(u_1) = 0$, thì $n_l = 0 = n'_l$;
- nếu $l(u_1) = 1$, $r(u_1) = 0$, thì $n_l = n - 1 = n'_l$;
- nếu $l(u_1) = r(u_1) = 1$, thì theo Bổ đề P ta có thể tìm được số $k > 0$ nhỏ nhất sao cho $f(u_1) + \cdots + f(u_k) = 0$; và $n_l = k - 1 = n'_l$ (xem $(15)$). $\blacksquare$

Như một hệ quả của Định lý A, ta có thể kiểm tra tính tương đương hoặc đồng dạng của hai cây nhị phân nối chỉ bằng cách đơn giản là duyệt chúng theo thứ tự trước và kiểm tra các trường $\texttt{INFO}$ và $\texttt{TAG}$. Một số mở rộng thú vị của Định lý A đã được tìm ra bởi A. J. Blikle, *Bull. de l'Acad. Polonaise des Sciences*, Série des Sciences Math., Astr., Phys., **14** (1966), 203–208; ông đã xét một lớp vô hạn các thứ tự duyệt khả dĩ, trong đó chỉ có sáu thứ tự (bao gồm cả thứ tự trước) được gọi là "không địa chỉ" (addressless) nhờ những tính chất đơn giản của chúng.

Ta kết thúc mục này bằng việc đưa ra một thuật toán điển hình nhưng cơ bản cho cây nhị phân, một thuật toán tạo ra bản sao của một cây nhị phân vào các ô nhớ khác.

**Thuật toán C** (*Sao chép một cây nhị phân*). Giả sử $\texttt{HEAD}$ là địa chỉ của đầu danh sách của một cây nhị phân $T$; như vậy, $T$ là cây con trái của $\texttt{HEAD}$, được truy cập thông qua $\texttt{LLINK(HEAD)}$. Giả sử $\texttt{NODE(U)}$ là một nút có cây con trái rỗng. Thuật toán này tạo ra một bản sao của $T$ và bản sao đó trở thành cây con trái của $\texttt{NODE(U)}$. Cụ thể, nếu $\texttt{NODE(U)}$ là đầu danh sách của một cây nhị phân rỗng, thuật toán này sẽ biến cây rỗng đó thành một bản sao của $T$.

- **C1.** [Khởi tạo.] Đặt $\texttt{P} \leftarrow \texttt{HEAD}$, $\texttt{Q} \leftarrow \texttt{U}$. Chuyển sang bước C4.

<!-- [Vol. 1 | Book Page 330 | PDF Page 346] -->

- **C2.** [Có gì ở bên phải không?] Nếu $\texttt{NODE(P)}$ có cây con phải khác rỗng, lấy $\texttt{R} \Leftarrow \texttt{AVAIL}$, và gắn $\texttt{NODE(R)}$ vào bên phải của $\texttt{NODE(Q)}$. (Ở thời điểm bắt đầu bước C2, cây con phải của $\texttt{NODE(Q)}$ đang rỗng.)
- **C3.** [Sao chép $\texttt{INFO}$.] Đặt $\texttt{INFO(Q)} \leftarrow \texttt{INFO(P)}$. (Ở đây $\texttt{INFO}$ ký hiệu cho tất cả các phần của nút cần được sao chép, ngoại trừ các liên kết.)
- **C4.** [Có gì ở bên trái không?] Nếu $\texttt{NODE(P)}$ có cây con trái khác rỗng, lấy $\texttt{R} \Leftarrow \texttt{AVAIL}$, và gắn $\texttt{NODE(R)}$ vào bên trái của $\texttt{NODE(Q)}$. (Ở thời điểm bắt đầu bước C4, cây con trái của $\texttt{NODE(Q)}$ đang rỗng.)
- **C5.** [Tiến lên.] Đặt $\texttt{P} \leftarrow \texttt{P*}$, $\texttt{Q} \leftarrow \texttt{Q*}$.
- **C6.** [Kiểm tra hoàn tất.] Nếu $\texttt{P} = \texttt{HEAD}$ (hoặc tương đương là nếu $\texttt{Q} = \texttt{RLINK(U)}$, giả sử rằng $\texttt{NODE(U)}$ có cây con phải khác rỗng), thuật toán kết thúc; ngược lại chuyển sang bước C2. $\blacksquare$

Thuật toán đơn giản này cho thấy một ứng dụng điển hình của việc duyệt cây. Mô tả ở đây áp dụng được cho cả cây nối chỉ, cây không nối chỉ, hoặc cây nối chỉ một phần. Bước C5 đòi hỏi phải tính các nút kế tiếp theo thứ tự trước $\texttt{P*}$ và $\texttt{Q*}$; đối với cây không nối chỉ, việc này thường được thực hiện bằng một ngăn xếp phụ trợ. Chứng minh tính đúng đắn của Thuật toán C xuất hiện trong bài tập 29; một chương trình $\text{MIX}$ tương ứng với thuật toán này trong trường hợp cây nhị phân nối chỉ phải xuất hiện trong bài tập 2.3.2–13. Đối với các cây nối chỉ, việc "gắn" ở các bước C2 và C4 được thực hiện bằng Thuật toán I.

Các bài tập dưới đây bao gồm khá nhiều chủ đề thú vị liên quan đến nội dung của mục này.

> *Các hệ thống nhị phân hay phân đôi, mặc dù được điều chỉnh bởi một nguyên lý, vẫn nằm trong số những cách sắp xếp nhân tạo nhất từng được phát minh.*
> — WILLIAM SWAINSON, *A Treatise on the Geography and Classification of Animals* (1835)

### BÀI TẬP

**1.** $[01]$ Trong cây nhị phân $(2)$, giả sử $\texttt{INFO(P)}$ ký hiệu chữ cái được lưu trong $\texttt{NODE(P)}$. Hỏi $\texttt{INFO(LLINK(RLINK(RLINK(T))))}$ là gì?

**2.** $[11]$ Hãy liệt kê các nút của cây nhị phân

![Cây nhị phân ở Bài tập 2](../../assets/vol1/sec2_3_1_ex2_tree.png)

theo (a) thứ tự trước; (b) thứ tự đối xứng; (c) thứ tự sau.

**3.** $[20]$ Phát biểu sau đây là đúng hay sai? "Các nút tận cùng của một cây nhị phân xuất hiện ở cùng vị trí tương đối trong thứ tự trước, thứ tự giữa và thứ tự sau."

**► 4.** $[20]$ Nội dung chính đã định nghĩa ba thứ tự cơ bản để duyệt một cây nhị phân; một phương án khác là tiến hành qua ba bước như sau:
- **a)** Thăm nút gốc,
- **b)** duyệt cây con phải,
- **c)** duyệt cây con trái,

áp dụng cùng quy tắc đó một cách đệ quy trên mọi cây con khác rỗng. Thứ tự mới này có mối liên hệ đơn giản nào với ba thứ tự đã thảo luận hay không?

<!-- [Vol. 1 | Book Page 331 | PDF Page 347] -->

**5.** $[22]$ Các nút của một cây nhị phân có thể được định danh bằng một dãy các số $0$ và $1$, theo một ký pháp tương tự như "ký pháp thập phân Dewey" đối với cây, như sau: Nút gốc (nếu có) được biểu diễn bởi dãy "$1$". Các nút gốc (nếu có) của các cây con trái và phải của nút được biểu diễn bởi $\alpha$ sẽ lần lượt được biểu diễn bởi $\alpha 0$ và $\alpha 1$. Chẳng hạn, nút $H$ trong $(1)$ sẽ có biểu diễn là "$1110$". (Xem bài tập 2.3–15.)

Hãy chỉ ra rằng thứ tự trước, thứ tự giữa và thứ tự sau có thể được mô tả một cách thuận tiện thông qua ký pháp này.

**6.** $[M22]$ Giả sử một cây nhị phân có $n$ nút lần lượt là $u_1 u_2 \ldots u_n$ theo thứ tự trước và $u_{p_1} u_{p_2} \ldots u_{p_n}$ theo thứ tự giữa. Hãy chứng minh rằng hoán vị $p_1 p_2 \ldots p_n$ có thể thu được bằng cách cho $1\,2\ldots n$ đi qua một ngăn xếp, theo nghĩa của bài tập 2.2.1–2. Ngược lại, hãy chứng minh rằng bất kỳ hoán vị $p_1 p_2 \ldots p_n$ nào có thể thu được bằng một ngăn xếp đều tương ứng với một cây nhị phân nào đó theo cách này.

**7.** $[22]$ Hãy chỉ ra rằng nếu ta biết thứ tự trước và thứ tự giữa của các nút trong một cây nhị phân, thì cấu trúc cây nhị phân đó có thể được dựng lại. Kết quả tương tự có còn đúng không nếu ta được cho thứ tự trước và thứ tự sau (thay vì thứ tự giữa)? Hoặc nếu ta được cho thứ tự giữa và thứ tự sau?

**8.** $[20]$ Hãy tìm tất cả các cây nhị phân mà các nút của chúng xuất hiện theo cùng một dãy y hệt nhau trong cả (a) thứ tự trước và thứ tự giữa; (b) thứ tự trước và thứ tự sau; (c) thứ tự giữa và thứ tự sau.

**9.** $[M20]$ Khi một cây nhị phân có $n$ nút được duyệt bằng Thuật toán T, hãy cho biết mỗi bước T1, T2, T3, T4 và T5 được thực hiện bao nhiêu lần (như một hàm theo $n$).

**10.** $[20]$ Số lượng phần tử lớn nhất có thể nằm trong ngăn xếp cùng một lúc, trong quá trình thực thi Thuật toán T, là bao nhiêu nếu cây nhị phân có $n$ nút? (Câu trả lời cho câu hỏi này rất quan trọng đối với việc cấp phát bộ nhớ, nếu ngăn xếp được lưu trữ liên tiếp.)

**11.** $[HM41]$ Hãy phân tích giá trị *trung bình* của kích thước ngăn xếp lớn nhất xuất hiện trong quá trình thực thi Thuật toán T như một hàm theo $n$, biết rằng mọi cây nhị phân có $n$ nút được coi là đồng khả năng.

**12.** $[22]$ Hãy thiết kế một thuật toán tương tự như Thuật toán T để duyệt một cây nhị phân theo *thứ tự trước*, và chứng minh rằng thuật toán của bạn là đúng.

**► 13.** $[24]$ Hãy thiết kế một thuật toán tương tự như Thuật toán T để duyệt một cây nhị phân theo *thứ tự sau*.

**14.** $[22]$ Hãy chứng minh rằng nếu một cây nhị phân có $n$ nút được biểu diễn như trong $(2)$, thì tổng số liên kết $\Lambda$ trong biểu diễn đó có thể được biểu thị như một hàm đơn giản của $n$; đại lượng này không phụ thuộc vào hình dáng của cây.

**15.** $[15]$ Trong một biểu diễn cây nối chỉ như $(10)$, mỗi nút ngoại trừ đầu danh sách đều có đúng một liên kết trỏ tới nó từ phía trên, cụ thể là liên kết từ nút cha của nó. Một số nút còn có các liên kết trỏ tới chúng từ phía dưới; ví dụ, nút chứa $C$ có hai con trỏ đi từ dưới lên, trong khi nút $E$ chỉ có một. Có mối liên hệ đơn giản nào giữa số lượng liên kết trỏ tới một nút và một tính chất cơ bản nào khác của nút đó hay không? (Ta cần biết có bao nhiêu liên kết trỏ tới một nút cho trước khi ta thay đổi cấu trúc cây.)

**► 16.** $[22]$ Các sơ đồ trong Hình 24 giúp cung cấp một đặc trưng trực giác về vị trí của $\texttt{NODE(Q\$)}$ trong một cây nhị phân, xét theo cấu trúc lân cận $\texttt{NODE(Q)}$: Nếu $\texttt{NODE(Q)}$ có cây con phải khác rỗng, hãy xét $\texttt{Q} = \texttt{\$P}$, $\texttt{Q\$} = \texttt{P}$ trong các sơ đồ phía trên; $\texttt{NODE(Q\$)}$

<!-- [Vol. 1 | Book Page 332 | PDF Page 348] -->

là nút "ngoài cùng bên trái" của cây con phải đó. Nếu $\texttt{NODE(Q)}$ có cây con phải rỗng, hãy xét $\texttt{Q} = \texttt{P}$ trong các sơ đồ phía dưới; $\texttt{NODE(Q\$)}$ được xác định bằng cách đi ngược lên trên trong cây cho tới ngay sau bước đi lên đầu tiên về phía bên phải.

Hãy đưa ra một quy tắc "trực giác" tương tự để tìm vị trí của $\texttt{NODE(Q*)}$ trong một cây nhị phân xét theo cấu trúc lân cận $\texttt{NODE(Q)}$.

**► 17.** $[22]$ Hãy đưa ra một thuật toán tương tự như Thuật toán S để xác định $\texttt{P*}$ trong một cây nhị phân nối chỉ. Giả sử rằng cây có một đầu danh sách như trong $(8)$, $(9)$ và $(10)$.

**18.** $[24]$ Nhiều thuật toán xử lý cây muốn thăm mỗi nút *hai lần* thay vì một lần, sử dụng một sự kết hợp giữa thứ tự trước và thứ tự giữa mà ta có thể gọi là *thứ tự kép* (double order). Phép duyệt một cây nhị phân theo thứ tự kép được định nghĩa như sau: Nếu cây nhị phân rỗng, không làm gì cả; ngược lại
- **a)** thăm nút gốc, lần thứ nhất;
- **b)** duyệt cây con trái, theo thứ tự kép;
- **c)** thăm nút gốc, lần thứ hai;
- **d)** duyệt cây con phải, theo thứ tự kép.

Chẳng hạn, duyệt cây $(1)$ theo thứ tự kép cho ta dãy
$$A_1 B_1 D_1 D_2 B_2 A_2 C_1 E_1 E_2 G_1 G_2 C_2 F_1 H_1 H_2 F_2 J_1 J_2,$$
trong đó $A_1$ có nghĩa là $A$ đang được thăm lần thứ nhất.

Nếu $\texttt{P}$ trỏ tới một nút của cây và nếu $d = 1$ hoặc $2$, ta định nghĩa $(\texttt{P}, d)^\Delta = (\texttt{Q}, e)$ nếu bước tiếp theo trong thứ tự kép sau khi thăm $\texttt{NODE(P)}$ lần thứ $d$ là thăm $\texttt{NODE(Q)}$ lần thứ $e$; hoặc, nếu $(\texttt{P}, d)$ là bước cuối cùng trong thứ tự kép, ta viết $(\texttt{P}, d)^\Delta = (\texttt{HEAD}, 2)$, trong đó $\texttt{HEAD}$ là địa chỉ của đầu danh sách. Ta cũng định nghĩa $(\texttt{HEAD}, 1)^\Delta$ là bước đầu tiên trong thứ tự kép.

Hãy thiết kế một thuật toán tương tự như Thuật toán T để duyệt một cây nhị phân theo thứ tự kép, đồng thời thiết kế một thuật toán tương tự như Thuật toán S để tính $(\texttt{P}, d)^\Delta$. Hãy thảo luận mối liên hệ giữa các thuật toán này với bài tập 12 và 17.

**► 19.** $[27]$ Hãy thiết kế một thuật toán tương tự như Thuật toán S để tính $\texttt{P}\sharp$ trong (a) một cây nhị phân nối chỉ phải; (b) một cây nhị phân nối chỉ đầy đủ (hai phía). Nếu có thể, thời gian chạy trung bình của thuật toán của bạn chỉ nên tối đa là một hằng số nhỏ, khi $\texttt{P}$ là một nút ngẫu nhiên của cây.

**20.** $[23]$ Hãy sửa đổi Chương trình T sao cho nó lưu giữ ngăn xếp trong một danh sách liên kết, chứ không phải trong các ô nhớ liên tiếp.

**► 21.** $[33]$ Hãy thiết kế một thuật toán duyệt một cây nhị phân không nối chỉ theo thứ tự giữa *mà không sử dụng bất kỳ ngăn xếp phụ trợ nào*. Được phép thay đổi các trường $\texttt{LLINK}$ và $\texttt{RLINK}$ của các nút trong cây theo bất kỳ cách nào trong quá trình duyệt, chỉ cần tuân thủ điều kiện duy nhất là cây nhị phân phải có biểu diễn thông thường như minh họa trong $(2)$ cả trước và sau khi thuật toán của bạn duyệt xong cây. Không có bit nào khác trong các nút của cây được dùng để lưu trữ tạm thời.

**22.** $[25]$ Hãy viết một chương trình $\text{MIX}$ cho thuật toán được nêu trong bài tập 21 và so sánh thời gian thực thi của nó với Chương trình S và Chương trình T.

**23.** $[22]$ Hãy thiết kế các thuật toán tương tự như Thuật toán I để chèn vào bên phải và chèn vào bên trái trong một cây nhị phân *nối chỉ phải*. Giả sử rằng các nút có các trường $\texttt{LLINK}$, $\texttt{RLINK}$ và $\texttt{RTAG}$.

**24.** $[M20]$ Định lý A có còn hiệu lực không nếu các nút của $T$ và $T'$ được cho theo thứ tự đối xứng thay vì thứ tự trước?

<!-- [Vol. 1 | Book Page 333 | PDF Page 349] -->

**25.** $[M24]$ Giả sử $\mathcal{T}$ là một tập hợp các cây nhị phân trong đó giá trị của mỗi trường info thuộc về một tập hợp cho trước $S$, với $S$ được sắp thứ tự tuyến tính bởi một quan hệ "$\prec$" (xem bài tập 2.2.3–14). Cho bất kỳ hai cây $T, T'$ trong $\mathcal{T}$, bây giờ ta định nghĩa $T \preceq T'$ khi và chỉ khi
- **i)** $T$ rỗng; hoặc
- **ii)** $T$ và $T'$ không rỗng, và $\text{info}(\text{root}(T)) \prec \text{info}(\text{root}(T'))$; hoặc
- **iii)** $T$ và $T'$ không rỗng, $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$, $\text{left}(T) \preceq \text{left}(T')$, và $\text{left}(T)$ không tương đương với $\text{left}(T')$; hoặc
- **iv)** $T$ và $T'$ không rỗng, $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$, $\text{left}(T)$ tương đương với $\text{left}(T')$, và $\text{right}(T) \preceq \text{right}(T')$.

Ở đây $\text{left}(T)$ và $\text{right}(T)$ ký hiệu các cây con trái và phải của $T$. Hãy chứng minh rằng (a) $T \preceq T'$ và $T' \preceq T''$ kéo theo $T \preceq T''$; (b) $T$ tương đương với $T'$ khi và chỉ khi $T \preceq T'$ và $T' \preceq T$; (c) với mọi $T, T'$ trong $\mathcal{T}$ ta có hoặc $T \preceq T'$ hoặc $T' \preceq T$. [Như vậy, nếu các cây tương đương trong $\mathcal{T}$ được coi là bằng nhau, thì quan hệ $\preceq$ cảm sinh một thứ tự tuyến tính trên $\mathcal{T}$. Thứ tự này có nhiều ứng dụng (chẳng hạn, trong việc rút gọn các biểu thức đại số). Khi $S$ chỉ có một phần tử, sao cho phần "info" của mỗi nút đều giống nhau, ta có trường hợp đặc biệt trong đó tính tương đương trùng với tính đồng dạng.]

**26.** $[M24]$ Xét thứ tự $T \preceq T'$ được định nghĩa trong bài tập liền trước. Hãy chứng minh một định lý tương tự như Định lý A, đưa ra điều kiện cần và đủ để $T \preceq T'$, có sử dụng thứ tự kép như được định nghĩa trong bài tập 18.

**► 27.** $[28]$ Hãy thiết kế một thuật toán kiểm tra hai cây cho trước $T$ và $T'$ để xem $T \prec T'$, $T \succ T'$, hay $T$ tương đương với $T'$, theo quan hệ được định nghĩa trong bài tập 25, giả sử rằng cả hai cây nhị phân đều được nối chỉ phải. Giả sử rằng mỗi nút có các trường $\texttt{LLINK}$, $\texttt{RLINK}$, $\texttt{RTAG}$, $\texttt{INFO}$; không sử dụng ngăn xếp phụ trợ.

**28.** $[00]$ Sau khi Thuật toán C được dùng để tạo một bản sao của một cây, cây nhị phân mới *tương đương* với cây gốc, hay *đồng dạng* với nó?

**29.** $[M25]$ Hãy chứng minh chặt chẽ nhất có thể rằng Thuật toán C là đúng đắn.

**► 30.** $[22]$ Hãy thiết kế một thuật toán để nối chỉ cho một cây chưa nối chỉ; ví dụ, nó phải biến đổi $(2)$ thành $(10)$. *Lưu ý:* Luôn sử dụng các ký hiệu như $\texttt{P*}$ và $\texttt{P\$}$ khi có thể, thay vì lặp lại các bước của những thuật toán duyệt như Thuật toán T.

**31.** $[23]$ Hãy thiết kế một thuật toán "xóa sạch" (erases) một cây nhị phân nối chỉ phải. Thuật toán của bạn phải trả tất cả các nút của cây ngoại trừ đầu danh sách về lại danh sách $\texttt{AVAIL}$, và làm cho đầu danh sách biểu thị một cây nhị phân rỗng. Giả sử rằng mỗi nút có các trường $\texttt{LLINK}$, $\texttt{RLINK}$, $\texttt{RTAG}$; không sử dụng ngăn xếp phụ trợ.

**32.** $[21]$ Giả sử rằng mỗi nút của một cây nhị phân có bốn trường liên kết: $\texttt{LLINK}$ và $\texttt{RLINK}$, trỏ tới cây con trái và phải hoặc $\Lambda$, như trong một cây không nối chỉ; $\texttt{SUC}$ và $\texttt{PRED}$, trỏ tới nút kế tiếp và nút liền trước của nút đó theo thứ tự đối xứng. (Như vậy $\texttt{SUC(P)} = \texttt{P\$}$ và $\texttt{PRED(P)} = \texttt{\$P}$. Một cây như thế chứa nhiều thông tin hơn một cây nối chỉ.) Hãy thiết kế một thuật toán giống như Thuật toán I để chèn vào một cây như vậy.

**► 33.** $[30]$ Có nhiều hơn một cách để nối chỉ một cây! Hãy xét cách biểu diễn sau đây, sử dụng ba trường $\texttt{LTAG}$, $\texttt{LLINK}$, $\texttt{RLINK}$ trong mỗi nút:
$$\begin{aligned}
\texttt{LTAG(P)}&: \text{được định nghĩa giống hệt như trong một cây nhị phân nối chỉ;} \\
\texttt{LLINK(P)}&: \text{luôn bằng } \texttt{P*}; \\
\texttt{RLINK(P)}&: \text{được định nghĩa giống hệt như trong một cây nhị phân không nối chỉ.}
\end{aligned}$$
Hãy thảo luận các thuật toán chèn cho một biểu diễn như vậy, và viết chi tiết thuật toán sao chép, Thuật toán C, cho biểu diễn này.

<!-- [Vol. 1 | Book Page 334 | PDF Page 350] -->

**34.** $[22]$ Giả sử $\texttt{P}$ trỏ tới một nút trong một cây nhị phân nào đó, và giả sử $\texttt{HEAD}$ trỏ tới đầu danh sách của một cây nhị phân rỗng. Hãy đưa ra một thuật toán (i) tách $\texttt{NODE(P)}$ cùng tất cả các cây con của nó ra khỏi bất kỳ cây nào mà nó đang thuộc về, và sau đó (ii) gắn $\texttt{NODE(P)}$ cùng các cây con của nó vào $\texttt{NODE(HEAD)}$. Giả sử rằng tất cả các cây nhị phân đang xét đều được nối chỉ phải, với các trường $\texttt{LLINK}$, $\texttt{RTAG}$, $\texttt{RLINK}$ trong mỗi nút.

**35.** $[40]$ Hãy định nghĩa một *cây tam phân* (ternary tree — và tổng quát hơn là một cây $t$-phân với bất kỳ $t \ge 2$ nào) theo cách tương tự như định nghĩa cây nhị phân của chúng ta, đồng thời khám phá các chủ đề được thảo luận trong mục này (bao gồm cả các chủ đề có trong các bài tập ở trên) có thể tổng quát hóa sang cây $t$-phân một cách có ý nghĩa.

**36.** $[M23]$ Bài tập 1.2.1–15 chỉ ra rằng thứ tự từ điển mở rộng một thứ tự tốt (well-ordering) của một tập hợp $S$ thành một thứ tự tốt của các bộ $n$ phần tử của $S$. Bài tập 25 ở trên chỉ ra rằng một thứ tự tuyến tính của thông tin trong các nút cây có thể được mở rộng thành một thứ tự tuyến tính của các cây, bằng cách sử dụng một định nghĩa tương tự. Nếu quan hệ $\prec$ sắp thứ tự tốt tập $S$, thì quan hệ mở rộng của bài tập 25 có phải là một thứ tự tốt của $\mathcal{T}$ hay không?

**► 37.** $[24]$ (D. Ferguson.) Nếu cần hai từ máy tính để chứa hai trường liên kết và một trường $\texttt{INFO}$, thì biểu diễn $(2)$ đòi hỏi $2n$ từ bộ nhớ cho một cây có $n$ nút. Hãy thiết kế một lược đồ biểu diễn cho cây nhị phân sử dụng ít không gian hơn, giả sử rằng *một* liên kết và một trường $\texttt{INFO}$ sẽ vừa khít trong một từ máy tính duy nhất.
