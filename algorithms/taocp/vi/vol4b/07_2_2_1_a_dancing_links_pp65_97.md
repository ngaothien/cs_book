<!-- [Vol. 4B | Book Page 65 | PDF Page 85] -->
<a id="page-65"></a>

> *Điệu nhảy kỳ diệu biết bao*
> *mà họ đang nhảy*
> *Chúa ơi, biết kể sao cho thấu!*
> — HARRY BARRIS, *Mississippi Mud* (1927)
>
> *Đừng đánh mất tự tin nếu bạn trượt chân,*
> *Hãy biết ơn vì một chuyến đi dễ chịu,*
> *Rồi tự đứng dậy, phủi sạch bụi bặm, bắt đầu lại tất cả từ đầu.*
> — DOROTHY FIELDS, *Pick Yourself Up* (1936)

### 7.2.2.1. Các liên kết nhảy múa (Dancing links).

Một trong những đặc trưng chủ yếu của các thuật toán quay lui là thực tế rằng chúng thường cần phải *hoàn tác* (undo) mọi thứ mà chúng đã *làm* (do) đối với các cấu trúc dữ liệu của mình. Trong mục này, chúng ta sẽ nghiên cứu một số kỹ thuật thao tác liên kết cực kỳ đơn giản giúp sửa đổi và hoàn nguyên các cấu trúc một cách dễ dàng. Chúng ta cũng sẽ thấy rằng những ý tưởng này có vô vàn ứng dụng thực tế.

Giả sử chúng ta có một danh sách liên kết đôi (doubly linked list), trong đó mỗi nút $\text{X}$ có một phần tử liền trước và một phần tử kế tiếp được ký hiệu tương ứng bởi $\text{LLINK}(\text{X})$ và $\text{RLINK}(\text{X})$. Khi đó chúng ta biết rằng rất dễ xóa $\text{X}$ khỏi danh sách, bằng cách đặt
$$\text{RLINK}(\text{LLINK}(\text{X})) \leftarrow \text{RLINK}(\text{X}), \qquad \text{LLINK}(\text{RLINK}(\text{X})) \leftarrow \text{LLINK}(\text{X}). \tag{1}$$
Tại thời điểm này, cách làm thông thường là tái chế nút $\text{X}$, đưa nó vào trạng thái sẵn sàng để tái sử dụng trong một danh sách khác. Chúng ta cũng có thể muốn dọn dẹp mọi thứ cho gọn gàng bằng cách xóa $\text{LLINK}(\text{X})$ và $\text{RLINK}(\text{X})$ về $\Lambda$, để các con trỏ đi lạc tới những nút vẫn còn đang hoạt động không thể gây ra rắc rối. (Xem, chẳng hạn, Phương trình 2.2.5–(4), vốn giống hệt với $(1)$ ngoại trừ việc nó còn nói thêm '$\text{AVAIL} \Leftarrow \text{X}$'.) Ngược lại, mẹo các liên kết nhảy múa (dancing-links trick) cưỡng lại mọi sự thôi thúc thực hiện việc thu gom rác (garbage collection). *Trong một ứng dụng quay lui, tốt hơn hết là chúng ta nên giữ nguyên $\text{LLINK}(\text{X})$ và $\text{RLINK}(\text{X})$ không thay đổi.* Khi đó chúng ta có thể hoàn tác phép toán $(1)$ chỉ đơn giản bằng cách đặt
$$\text{RLINK}(\text{LLINK}(\text{X})) \leftarrow \text{X}, \qquad \text{LLINK}(\text{RLINK}(\text{X})) \leftarrow \text{X}. \tag{2}$$

Chẳng hạn, chúng ta có thể có một danh sách 4 phần tử, như trong 2.2.5–(2):

![Equation (3): A 4-element doubly linked list](../../assets/vol4b/fig_07_2_2_1_eq3a.png)

$$\tag{3}$$

Nếu chúng ta sử dụng $(1)$ để xóa phần tử thứ ba, $(3)$ trở thành

![Deleting the third element from (3)](../../assets/vol4b/fig_07_2_2_1_eq3b.png)

Và nếu bây giờ chúng ta quyết định xóa cả phần tử thứ hai, ta thu được

![Deleting the second element also](../../assets/vol4b/fig_07_2_2_1_eq3c.png)

<!-- [Vol. 4B | Book Page 66 | PDF Page 86] -->
<a id="page-66"></a>

Việc xóa tiếp phần tử cuối cùng, rồi đến phần tử đầu tiên, sẽ để lại cho chúng ta kết quả này:

![Equation (4): Doubly linked list after deleting all four elements](../../assets/vol4b/fig_07_2_2_1_eq4.png)

$$\tag{4}$$

Danh sách giờ đây đã rỗng, và các liên kết của nó đã trở nên khá rối rắm. (Xem bài tập 1.) Nhưng chúng ta biết rằng nếu chúng ta tiến hành quay lui tại thời điểm này, sử dụng $(2)$ để khôi phục (undelete) các phần tử 1, 4, 2, và 3 theo đúng thứ tự đó, chúng ta sẽ khôi phục một cách kỳ diệu trạng thái ban đầu $(3)$. Vũ đạo ẩn dưới các chuyển động của những con trỏ này rất thú vị để quan sát, và nó giải thích cho cái tên "các liên kết nhảy múa" ("dancing links").

**Các bài toán phủ chính xác (Exact cover problems).** Chúng ta sẽ thấy nhiều ví dụ nơi các liên kết nhảy múa một cách vui vẻ và hiệu quả, khi chúng ta nghiên cứu ngày càng nhiều ví dụ về quay lui. Vẻ đẹp của ý tưởng này có lẽ có thể được nhìn thấy một cách tự nhiên nhất trong một lớp bài toán quan trọng được biết đến với tên gọi *phủ chính xác* (exact covering): Chúng ta được cho một ma trận $M \times N$ gồm các số $0$ và $1$ là $A$, và bài toán đặt ra là tìm tất cả các tập hợp con của các hàng mà tổng của chúng bằng đúng $1$ ở mọi cột. Chẳng hạn, hãy xét ma trận $6 \times 7$
$$A = \begin{pmatrix}
0 & 0 & 1 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 & 0 & 1 \\
0 & 1 & 1 & 0 & 0 & 1 & 0 \\
1 & 0 & 0 & 1 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 1 & 1 & 0 & 1
\end{pmatrix}. \tag{5}$$
Mỗi hàng của $A$ tương ứng với một tập hợp con của một vũ trụ 7 phần tử. Chỉ cần suy nghĩ một chút là thấy rằng chỉ có duy nhất một cách để phủ tất cả bảy cột này bằng các hàng rời nhau, cụ thể là bằng cách chọn các hàng 1, 4, và 5. Chúng ta muốn dạy cho máy tính cách giải quyết những bài toán như vậy, khi có rất, rất nhiều hàng và nhiều cột.

Các ma trận gồm các số $0$ và $1$ xuất hiện thường xuyên trong các bài toán tổ hợp, và chúng giúp chúng ta hiểu được mối quan hệ giữa những bài toán về bản chất là giống nhau mặc dù bề ngoài có vẻ khác nhau (xem bài tập 5). Nhưng bên trong một chiếc máy tính, hiếm khi chúng ta muốn biểu diễn một bài toán phủ chính xác một cách tường minh dưới dạng một mảng hai chiều các bit, bởi vì ma trận này có xu hướng cực kỳ thưa: Thông thường có rất ít số $1$. Do đó chúng ta sẽ sử dụng một cách biểu diễn khác, về bản chất có một nút trong cấu trúc dữ liệu của chúng ta cho mỗi số $1$ trong ma trận.

Hơn nữa, chúng ta thậm chí sẽ không nói về các hàng và các cột! Một số bài toán phủ chính xác mà chúng ta giải quyết vốn đã bao hàm những khái niệm được gọi là "hàng" và "cột" trong chính lĩnh vực ứng dụng của chúng. Thay vào đó, chúng ta sẽ nói về các *tùy chọn* (options) và các *mục* (items): Mỗi tùy chọn là một tập hợp các mục; và *mục tiêu của một bài toán phủ chính xác là tìm các tùy chọn rời nhau phủ tất cả các mục*.

Chẳng hạn, chúng ta sẽ xem $(5)$ như là đặc tả của sáu tùy chọn liên quan đến bảy mục. Hãy đặt tên cho các mục là $a, b, c, d, e, f, g$; khi đó các tùy chọn là
$$\text{'$c\ e$'}; \qquad \text{'$a\ d\ g$'}; \qquad \text{'$b\ c\ f$'}; \qquad \text{'$a\ d\ f$'}; \qquad \text{'$b\ g$'}; \qquad \text{'$d\ e\ g$'}. \tag{6}$$
Các tùy chọn thứ nhất, thứ tư, và thứ năm mang lại cho chúng ta mỗi mục đúng một lần.

<!-- [Vol. 4B | Book Page 67 | PDF Page 87] -->
<a id="page-67"></a>

Một trong những điều tuyệt vời nhất về các bài toán phủ chính xác là mỗi lựa chọn thăm dò mà chúng ta thực hiện đều để lại cho chúng ta một bài toán phủ chính xác phần dư (residual exact cover problem) nhỏ hơn — thường là nhỏ hơn đáng kể. Chẳng hạn, giả sử chúng ta thử phủ mục $a$ trong $(6)$ bằng cách chọn tùy chọn '$a\ d\ g$': Bài toán phần dư chỉ có hai tùy chọn,
$$\text{'$c\ e$'} \qquad \text{và} \qquad \text{'$b\ c\ f$'}, \tag{7}$$
bởi vì bốn tùy chọn kia có liên quan đến những mục đã được phủ rồi. Bây giờ dễ thấy rằng $(7)$ không có lời giải; vì vậy chúng ta có thể *loại bỏ* tùy chọn '$a\ d\ g$' khỏi $(6)$. Điều đó để lại cho chúng ta chỉ một tùy chọn duy nhất cho mục $a$, cụ thể là '$a\ d\ f$'. Và phần dư của nó,
$$\text{'$c\ e$'} \qquad \text{và} \qquad \text{'$b\ g$'}, \tag{8}$$
mang lại cho chúng ta lời giải mà chúng ta đang tìm kiếm.

Như vậy chúng ta được dẫn dắt một cách tự nhiên tới một thuật toán đệ quy dựa trên phép toán nguyên thủy là "phủ một mục": *Để phủ mục $i$, chúng ta xóa tất cả các tùy chọn có liên quan đến $i$ khỏi cơ sở dữ liệu các tùy chọn hiện đang hoạt động của mình, và chúng ta cũng xóa $i$ khỏi danh sách các mục cần được phủ.* Khi đó thuật toán khá đơn giản.
$$\begin{aligned}
&\bullet\ \text{Chọn một mục $i$ cần được phủ; nhưng kết thúc} \\
&\qquad \text{thành công nếu không còn mục nào (chúng ta đã tìm thấy một lời giải).} \\
&\bullet\ \text{Nếu không có tùy chọn đang hoạt động nào liên quan đến $i$, kết thúc không thành công} \\
&\qquad \text{(không có lời giải). Ngược lại, hãy phủ mục $i$.} \\
&\bullet\ \text{Với mỗi tùy chọn $O$ vừa bị xóa mà có liên quan đến $i$, từng tùy chọn một, hãy làm điều này:} \\
&\qquad \text{với mỗi mục $j \ne i$ trong $O$, hãy phủ mục $j$; sau đó} \\
&\qquad \text{nối thêm $O$ một cách đệ quy vào mỗi lời giải của bài toán phần dư.}
\end{aligned} \tag{9}$$
(Mọi thứ đã được phủ dĩ nhiên sau đó đều phải được bỏ phủ (uncovered), như chúng ta sẽ thấy.)

Những chi tiết thú vị nảy sinh khi chúng ta cụ thể hóa thuật toán này và xem xét các cơ chế mức thấp thích hợp. Có một danh sách liên kết đôi "nằm ngang" của tất cả các mục cần được phủ; và mỗi mục cũng có một danh sách "thẳng đứng" của riêng nó gồm tất cả các tùy chọn đang hoạt động có liên quan đến nó. Chẳng hạn, các cấu trúc dữ liệu cho $(6)$ là:

![Equation (10): Dancing links data structures for (6)](../../assets/vol4b/fig_07_2_2_1_eq10.png)

$$\tag{10}$$

(Trong sơ đồ này, các con trỏ liên kết đôi "cuộn vòng quanh" tại các đường chấm chấm.) Danh sách nằm ngang có các con trỏ `LLINK` và `RLINK`; các danh sách thẳng đứng có `ULINK` và `DLINK`. Các nút của mỗi danh sách thẳng đứng cũng trỏ tới phần tử đầu danh sách (list header) của chúng thông qua các trường `TOP`.

<!-- [Vol. 4B | Book Page 68 | PDF Page 88] -->
<a id="page-68"></a>

Hàng trên cùng của sơ đồ $(10)$ cho thấy trạng thái ban đầu của danh sách mục nằm ngang và các phần tử đầu danh sách thẳng đứng đi kèm của nó. Các hàng khác minh họa sáu tùy chọn của $(6)$, được biểu diễn bởi mười sáu nút bên trong các danh sách thẳng đứng. Những tùy chọn đó ngầm tạo thành các danh sách nằm ngang, được chỉ ra bởi các đường màu xám nhạt; nhưng các nút của chúng *không* cần phải được liên kết với nhau bằng các con trỏ, bởi vì các danh sách tùy chọn không thay đổi. Do đó chúng ta có thể tiết kiệm thời gian và không gian bằng cách cấp phát chúng một cách tuần tự. Mặt khác, thuật toán của chúng ta thực sự đòi hỏi khả năng duyệt từng tùy chọn một cách xoay vòng, theo cả hai hướng. Vì vậy chúng ta chèn các *nút ngăn cách* (spacer nodes) vào giữa các tùy chọn. Một nút ngăn cách $x$ được nhận diện bởi điều kiện $\text{TOP}(x) \le 0$; nó cũng có
$$\begin{aligned}
\text{ULINK}(x) &= \text{địa chỉ của nút đầu tiên trong tùy chọn đứng trước $x$;} \\
\text{DLINK}(x) &= \text{địa chỉ của nút cuối cùng trong tùy chọn đứng sau $x$.}
\end{aligned} \tag{11}$$

Những quy ước này dẫn tới bố cục bộ nhớ trong được trình bày trong Bảng 1. Đầu tiên là các bản ghi cho từng mục riêng lẻ; những bản ghi đó có các trường `NAME`, `LLINK`, và `RLINK`, trong đó `NAME` được sử dụng trong các bản in kết quả. Tiếp theo là các nút, có các trường `TOP`, `ULINK`, và `DLINK`. Tuy nhiên, trường `TOP` được gọi là `LEN` trong các nút đóng vai trò là phần tử đầu của mục (item headers), bởi vì Thuật toán X dưới đây sử dụng các trường đó để lưu trữ độ dài của các danh sách mục. Các nút 8, 11, 15, 19, 23, 26, và 30 trong ví dụ này là các nút ngăn cách. Các trường được đánh dấu '—' là không được sử dụng và có thể chứa bất kỳ giá trị gì.

**Bảng 1**
NỘI DUNG BAN ĐẦU CỦA BỘ NHỚ TƯƠNG ỨNG VỚI $(6)$ VÀ $(10)$

| | | | | | | | | |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $i$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| $\text{NAME}(i)$: | — | `a` | `b` | `c` | `d` | `e` | `f` | `g` |
| $\text{LLINK}(i)$: | 7 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{RLINK}(i)$: | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 0 |
| $x$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| $\text{LEN}(x)$: | — | 2 | 2 | 2 | 3 | 2 | 2 | 3 |
| $\text{ULINK}(x)$: | — | 20 | 24 | 17 | 27 | 28 | 22 | 29 |
| $\text{DLINK}(x)$: | — | 12 | 16 | 9 | 13 | 10 | 18 | 14 |
| $x$: | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| $\text{TOP}(x)$: | 0 | 3 | 5 | $-1$ | 1 | 4 | 7 | $-2$ |
| $\text{ULINK}(x)$: | — | 3 | 5 | 9 | 1 | 4 | 7 | 12 |
| $\text{DLINK}(x)$: | 10 | 17 | 28 | 14 | 20 | 21 | 25 | 18 |
| $x$: | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
| $\text{TOP}(x)$: | 2 | 3 | 6 | $-3$ | 1 | 4 | 6 | $-4$ |
| $\text{ULINK}(x)$: | 2 | 9 | 6 | 16 | 12 | 13 | 18 | 20 |
| $\text{DLINK}(x)$: | 24 | 3 | 22 | 22 | 1 | 27 | 6 | 25 |
| $x$: | 24 | 25 | 26 | 27 | 28 | 29 | 30 | |
| $\text{TOP}(x)$: | 2 | 7 | $-5$ | 4 | 5 | 7 | $-6$ | |
| $\text{ULINK}(x)$: | 16 | 14 | 24 | 21 | 10 | 25 | 27 | |
| $\text{DLINK}(x)$: | 2 | 29 | 29 | 4 | 5 | 7 | — | |

Được rồi, giờ chúng ta đã sẵn sàng để chỉ ra một cách chính xác điều gì xảy ra bên trong bộ nhớ của máy tính khi Thuật toán X muốn phủ một mục $i$ cho trước:
$$\text{cover}(i) = \left\{\begin{aligned}
&\text{Đặt $p \leftarrow \text{DLINK}(i)$. (Các biến không khai báo như $p, l, r$ là biến cục bộ.)} \\
&\text{Trong khi $p \ne i$, thực hiện $\text{hide}(p)$, sau đó đặt $p \leftarrow \text{DLINK}(p)$ và lặp lại.} \\
&\text{Đặt $l \leftarrow \text{LLINK}(i)$, $r \leftarrow \text{RLINK}(i)$,} \\
&\qquad \text{$\text{RLINK}(l) \leftarrow r$, $\text{LLINK}(r) \leftarrow l$.}
\end{aligned}\right. \tag{12}$$

<!-- [Vol. 4B | Book Page 69 | PDF Page 89] -->
<a id="page-69"></a>

$$\text{hide}(p) = \left\{\begin{aligned}
&\text{Đặt $q \leftarrow p + 1$, và lặp lại các bước sau trong khi $q \ne p$:} \\
&\quad \text{Đặt $x \leftarrow \text{TOP}(q)$, $u \leftarrow \text{ULINK}(q)$, $d \leftarrow \text{DLINK}(q)$;} \\
&\quad \text{nếu $x \le 0$, đặt $q \leftarrow u$ ($q$ là một nút ngăn cách);} \\
&\quad \text{ngược lại đặt $\text{DLINK}(u) \leftarrow d$, $\text{ULINK}(d) \leftarrow u$,} \\
&\qquad\qquad \text{$\text{LEN}(x) \leftarrow \text{LEN}(x) - 1$, $q \leftarrow q + 1$.}
\end{aligned}\right. \tag{13}$$

Và — đây chính là điểm mấu chốt — những phép toán đó có thể dễ dàng được hoàn tác:
$$\text{uncover}(i) = \left\{\begin{aligned}
&\text{Đặt $l \leftarrow \text{LLINK}(i)$, $r \leftarrow \text{RLINK}(i)$,} \\
&\qquad \text{$\text{RLINK}(l) \leftarrow i$, $\text{LLINK}(r) \leftarrow i$.} \\
&\text{Đặt $p \leftarrow \text{ULINK}(i)$.} \\
&\text{Trong khi $p \ne i$, thực hiện $\text{unhide}(p)$, sau đó đặt $p \leftarrow \text{ULINK}(p)$ và lặp lại.}
\end{aligned}\right. \tag{14}$$

$$\text{unhide}(p) = \left\{\begin{aligned}
&\text{Đặt $q \leftarrow p - 1$, và lặp lại các bước sau trong khi $q \ne p$:} \\
&\quad \text{Đặt $x \leftarrow \text{TOP}(q)$, $u \leftarrow \text{ULINK}(q)$, $d \leftarrow \text{DLINK}(q)$;} \\
&\quad \text{nếu $x \le 0$, đặt $q \leftarrow d$ ($q$ là một nút ngăn cách);} \\
&\quad \text{ngược lại đặt $\text{DLINK}(u) \leftarrow q$, $\text{ULINK}(d) \leftarrow q$,} \\
&\qquad\qquad \text{$\text{LEN}(x) \leftarrow \text{LEN}(x) + 1$, $q \leftarrow q - 1$.}
\end{aligned}\right. \tag{15}$$

Ở đây chúng ta cẩn thận làm mọi thứ theo chiều ngược lại, sử dụng phép toán $(2)$ bên trong $(14)$ và $(15)$ để khôi phục theo đúng thứ tự đảo ngược của cách mà trước đó chúng ta đã sử dụng phép toán $(1)$ bên trong $(12)$ và $(13)$ để xóa. Hơn nữa, chúng ta có thể làm điều này ngay tại chỗ (in place), không cần sao chép, bằng cách lướt điệu valse xuyên qua cấu trúc dữ liệu cùng lúc với khi chúng ta đang sửa đổi nó.

**Thuật toán X** (*Phủ chính xác thông qua các liên kết nhảy múa*). Thuật toán này thăm tất cả các lời giải cho một bài toán phủ chính xác cho trước, sử dụng các cấu trúc dữ liệu vừa mô tả. Nó cũng duy trì một danh sách $x_0, x_1, \dots, x_T$ gồm các con trỏ nút phục vụ cho việc quay lui, trong đó $T$ đủ lớn để chứa một mục nhập cho mỗi tùy chọn trong một lời giải bộ phận.

- **X1.** [Khởi tạo.] Thiết lập bài toán trong bộ nhớ, như trong Bảng 1. (Xem bài tập 8.) Đồng thời đặt $N$ bằng số lượng các mục, $Z$ bằng địa chỉ nút ngăn cách cuối cùng, và $l \leftarrow 0$.
- **X2.** [Đi vào mức $l$.] Nếu $\text{RLINK}(0) = 0$ (do đó tất cả các mục đều đã được phủ), hãy thăm lời giải được xác định bởi $x_0 x_1 \dots x_{l-1}$ và chuyển sang X8. (Xem bài tập 13.)
- **X3.** [Chọn $i$.] Tại thời điểm này các mục $i_1, \dots, i_t$ vẫn cần được phủ, trong đó $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Hãy chọn một mục trong số chúng, và gọi nó là $i$. (Heuristic MRV của bài tập 9 thường hoạt động tốt trong thực tế.)
- **X4.** [Phủ $i$.] Phủ mục $i$ bằng cách sử dụng $(12)$, và đặt $x_l \leftarrow \text{DLINK}(i)$.
- **X5.** [Thử $x_l$.] Nếu $x_l = i$, chuyển sang X7 (chúng ta đã thử tất cả các tùy chọn cho $i$). Ngược lại đặt $p \leftarrow x_l + 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{ULINK}(p)$; ngược lại thực hiện $\text{cover}(j)$ và đặt $p \leftarrow p + 1$. (Bước này phủ các mục $\ne i$ trong tùy chọn có chứa $x_l$.) Đặt $l \leftarrow l + 1$ và quay lại X2.
- **X6.** [Thử lại.] Đặt $p \leftarrow x_l - 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{DLINK}(p)$; ngược lại thực hiện $\text{uncover}(j)$ và đặt $p \leftarrow p - 1$. (Bước này bỏ phủ các mục $\ne i$ trong tùy chọn có chứa $x_l$, sử dụng thứ tự đảo ngược của thứ tự trong X5.) Đặt $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, và quay lại X5.
- **X7.** [Quay lui.] Bỏ phủ mục $i$ bằng cách sử dụng $(14)$.
- **X8.** [Rời khỏi mức $l$.] Kết thúc nếu $l = 0$. Ngược lại đặt $l \leftarrow l - 1$ và chuyển sang X6. $\blacksquare$

<!-- [Vol. 4B | Book Page 70 | PDF Page 90] -->
<a id="page-70"></a>

Độc giả được đặc biệt khuyên nên làm bài tập 11 ngay bây giờ — vâng, ngay bây giờ, thật đấy! — để trải nghiệm những bước nhảy của thuật toán giàu tính sư phạm này. Khi thủ tục kết thúc, tất cả các liên kết sẽ được khôi phục về các thiết lập ban đầu của chúng.

Chúng ta sẽ thấy rất nhiều ứng dụng của Thuật toán X, và các thuật toán tương tự, trong mục này. Hãy bắt đầu bằng việc thực hiện một lời hứa đã đưa ra ở trang 2 của Chương 7, cụ thể là giải bài toán *các cặp Langford* (Langford pairs) một cách hiệu quả bằng phương tiện các liên kết nhảy múa.

Tác vụ đặt ra là xếp $2n$ con số $\{1, 1, 2, 2, \dots, n, n\}$ vào $2n$ khe $s_1 s_2 \dots s_{2n}$, sao cho có đúng $i$ con số rơi vào giữa hai lần xuất hiện của $i$. Bài toán này minh họa cho việc phủ chính xác một cách tuyệt đẹp, bởi vì chúng ta có thể xem $n$ giá trị của $i$ và $2n$ khe $s_j$ là các mục cần được phủ. Khi đó các tùy chọn được phép để đặt các số $i$ là
$$\text{'$i\ s_j\ s_k$'}, \qquad \text{với $1 \le j < k \le 2n$,} \quad k = i + j + 1, \quad 1 \le i \le n; \tag{16}$$
chẳng hạn, khi $n = 3$ chúng là
$$\text{'$1\ s_1\ s_3$'}, \text{'$1\ s_2\ s_4$'}, \text{'$1\ s_3\ s_5$'}, \text{'$1\ s_4\ s_6$'}, \text{'$2\ s_1\ s_4$'}, \text{'$2\ s_2\ s_5$'}, \text{'$2\ s_3\ s_6$'}, \text{'$3\ s_1\ s_5$'}, \text{'$3\ s_2\ s_6$'}. \tag{17}$$
Một phép phủ chính xác tất cả các mục tương đương với việc đặt từng cặp và lấp đầy từng khe. Thuật toán X nhanh chóng xác định được rằng $(17)$ chỉ có hai lời giải,
$$\text{'$3\ s_1\ s_5$'}, \text{'$2\ s_3\ s_6$'}, \text{'$1\ s_2\ s_4$'} \qquad \text{và} \qquad \text{'$3\ s_2\ s_6$'}, \text{'$2\ s_1\ s_4$'}, \text{'$1\ s_3\ s_5$'},$$
tương ứng với các cách sắp đặt $3\,1\,2\,1\,3\,2$ và $2\,3\,1\,2\,1\,3$. Hãy lưu ý rằng những cách sắp đặt đó là ảnh phản chiếu qua gương của nhau; bài tập 15 chỉ ra cách tiết kiệm một thừa số 2 và loại bỏ sự đối xứng như vậy, bằng cách lược bỏ một số tùy chọn trong $(16)$.

Với sự thay đổi đó, có đúng $326{,}721{,}800$ lời giải khi $n = 16$, và Thuật toán X cần khoảng $1.13$ nghìn tỷ lần truy cập bộ nhớ để thăm tất cả chúng. Kết quả đó khá tốt — tính ra chỉ khoảng $3460$ mem cho mỗi lời giải, khi các liên kết xoay tròn nhảy múa.

Dĩ nhiên, chúng ta đã xem xét một thủ tục quay lui được tinh chỉnh chuyên biệt cho bài toán Langford, cụ thể là Thuật toán 7.2.2L ở gần đầu Mục 7.2.2. Với sự cải tiến của bài tập 7.2.2–21, thuật toán đó xử lý trường hợp $n = 16$ nhanh hơn đôi chút, hoàn thành sau khoảng $400$ tỷ mem. Nhưng Thuật toán X có thể hài lòng vì cỗ máy đa năng của nó không hề bị bỏ lại quá xa phía sau phương pháp thiết kế chuyên biệt tốt nhất.

**Các mục thứ cấp (Secondary items).** Liệu bài toán cổ điển về $n$ quân hậu cũng có thể được phát biểu dưới dạng một bài toán phủ chính xác hay không? Có, tất nhiên rồi! Nhưng phép xây dựng không hoàn toàn hiển nhiên như vậy. Thay vì thiết lập bài toán như chúng ta đã làm trong 7.2.2–(3), nơi chúng ta chọn một vị trí đặt quân hậu cho mỗi hàng của bàn cờ, giờ đây chúng ta sẽ cho phép cả các hàng và các cột cùng tham gia bình đẳng khi đưa ra những lựa chọn cần thiết.

Có $n^2$ tùy chọn để đặt các quân hậu, và chúng ta muốn có đúng một quân hậu ở mỗi hàng và đúng một quân hậu ở mỗi cột. Hơn nữa, chúng ta muốn có *nhiều nhất* một quân hậu ở mỗi đường chéo. Chính xác hơn, nếu $x_{ij}$ là biến nhị phân biểu thị một quân hậu ở hàng $i$ và cột $j$, chúng ta muốn
$$\sum_{i=1}^n x_{ij} = 1 \quad \text{với $1 \le j \le n$;} \qquad \sum_{j=1}^n x_{ij} = 1 \quad \text{với $1 \le i \le n$;} \tag{18}$$

<!-- [Vol. 4B | Book Page 71 | PDF Page 91] -->
<a id="page-71"></a>

$$\begin{aligned}
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i + j = s \bigr\} &\le 1 \quad \text{với $1 < s \le 2n$;} \tag{19} \\
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i - j = d \bigr\} &\le 1 \quad \text{với $-n < d < n$.} \tag{20}
\end{aligned}$$
Các bất đẳng thức trong $(19)$ và $(20)$ có thể được đổi thành các đẳng thức bằng cách đưa vào các "biến bù" (slack variables) $u_2, \dots, u_{2n}, v_{-n+1}, \dots, v_{n-1}$, mỗi biến nhận giá trị $0$ hoặc $1$:
$$\begin{aligned}
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i + j = s \bigr\} + u_s &= 1 \quad \text{với $1 < s \le 2n$;} \tag{21} \\
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i - j = d \bigr\} + v_d &= 1 \quad \text{với $-n < d < n$.} \tag{22}
\end{aligned}$$
Như vậy chúng ta đã chứng minh rằng bài toán $n$ quân hậu không ăn nhau tương đương với bài toán tìm $n^2 + 4n - 2$ biến nhị phân $x_{ij}, u_s, v_d$ sao cho những tập hợp con nhất định của các biến có tổng bằng $1$, như được quy định trong $(18)$, $(21)$, và $(22)$.

Và đó về bản chất là một bài toán phủ chính xác, mà các tùy chọn của nó tương ứng với các biến nhị phân và các mục của nó tương ứng với các tập hợp con. Các mục là $r_i$, $c_j$, $a_s$, và $b_d$, đại diện tương ứng cho hàng $i$, cột $j$, đường chéo hướng lên $s$, và đường chéo hướng xuống $d$. Các tùy chọn là '$r_i\ c_j\ a_{i+j}\ b_{i-j}$' cho các vị trí đặt quân hậu, cùng với các tùy chọn tầm thường '$a_s$' và '$b_d$' để bù vào phần thiếu hụt bất kỳ.

Chẳng hạn, khi $n = 4$ thì $n^2$ tùy chọn đặt quân là
$$\begin{matrix}
\text{'$r_1\ c_1\ a_2\ b_0$'}; & \text{'$r_2\ c_1\ a_3\ b_1$'}; & \text{'$r_3\ c_1\ a_4\ b_2$'}; & \text{'$r_4\ c_1\ a_5\ b_3$'}; \\
\text{'$r_1\ c_2\ a_3\ b_{-1}$'}; & \text{'$r_2\ c_2\ a_4\ b_0$'}; & \text{'$r_3\ c_2\ a_5\ b_1$'}; & \text{'$r_4\ c_2\ a_6\ b_2$'}; \\
\text{'$r_1\ c_3\ a_4\ b_{-2}$'}; & \text{'$r_2\ c_3\ a_5\ b_{-1}$'}; & \text{'$r_3\ c_3\ a_6\ b_0$'}; & \text{'$r_4\ c_3\ a_7\ b_1$'}; \\
\text{'$r_1\ c_4\ a_5\ b_{-3}$'}; & \text{'$r_2\ c_4\ a_6\ b_{-2}$'}; & \text{'$r_3\ c_4\ a_7\ b_{-1}$'}; & \text{'$r_4\ c_4\ a_8\ b_0$'};
\end{matrix} \tag{23}$$
và $4n - 2$ tùy chọn bù (mỗi tùy chọn chỉ chứa đúng một mục) là
$$\text{'$a_2$'}; \text{'$a_3$'}; \text{'$a_4$'}; \text{'$a_5$'}; \text{'$a_6$'}; \text{'$a_7$'}; \text{'$a_8$'}; \text{'$b_{-3}$'}; \text{'$b_{-2}$'}; \text{'$b_{-1}$'}; \text{'$b_0$'}; \text{'$b_1$'}; \text{'$b_2$'}; \text{'$b_3$'}. \tag{24}$$
Thuật toán X sẽ giải bài toán nhỏ này một cách dễ dàng, mặc dù cách nó xử lý các phần bù hơi vụng về (xem bài tập 16).

Tuy nhiên, một cái nhìn kỹ hơn cho thấy rằng một sự thay đổi nhỏ đối với Thuật toán X sẽ cho phép chúng ta tránh hoàn toàn các tùy chọn bù! Hãy chia các mục của một bài toán phủ chính xác thành hai nhóm: các mục *sơ cấp* (primary items), phải được phủ *đúng* một lần, và các mục *thứ cấp* (secondary items), phải được phủ *nhiều nhất* một lần. Nếu chúng ta chỉ đơn giản sửa đổi bước X1 sao cho chỉ có các mục sơ cấp xuất hiện trong danh sách đang hoạt động, mọi thứ sẽ hoạt động tuyệt vời như có phép màu. (Hãy suy nghĩ về điều đó xem.) Thực tế, những thay đổi cần thiết đối với bước X1 đã xuất hiện trong lời giải của bài tập 8.

Các mục thứ cấp hóa ra lại cực kỳ hữu ích trong các ứng dụng. Vì vậy hãy định nghĩa lại bài toán phủ chính xác, có tính đến chúng: Từ nay trở đi, chúng ta sẽ giả sử rằng một bài toán phủ chính xác bao gồm $N$ mục phân biệt, trong đó có $N_1$ mục là sơ cấp và $N_2 = N - N_1$ mục là thứ cấp. Nó được xác định bởi một họ các tùy chọn, mỗi tùy chọn là một tập hợp con của các mục. *Mỗi tùy chọn phải bao gồm ít nhất một mục sơ cấp.* Tác vụ đặt ra là tìm tất cả các tập hợp con của các tùy chọn sao cho (i) chứa mỗi mục sơ cấp đúng một lần, và (ii) chứa mỗi mục thứ cấp nhiều nhất một lần.

(Các tùy chọn thuần túy thứ cấp bị loại trừ khỏi định nghĩa mới này, bởi vì chúng sẽ không bao giờ được chọn bởi Thuật toán X như chúng ta vừa tinh chỉnh nó. Nếu vì lý do nào đó bạn không thích quy tắc ấy, bạn luôn có thể quay lại ý tưởng về các tùy chọn bù. Bài tập 19 thảo luận một phương án thay thế thú vị khác.)

<!-- [Vol. 4B | Book Page 72 | PDF Page 92] -->
<a id="page-72"></a>

Thứ tự mà các mục sơ cấp xuất hiện trong danh sách đang hoạt động của Thuật toán X có thể có ảnh hưởng đáng kể đến thời gian chạy, bởi vì cách cài đặt bước X3 trong bài tập 9 chọn mục *đầu tiên* có độ dài nhỏ nhất. Chẳng hạn, nếu chúng ta xét các mục sơ cấp của bài toán $n$ quân hậu theo thứ tự tự nhiên $r_1, c_1, r_2, c_2, \dots, r_n, c_n$, các quân hậu có xu hướng được đặt ở phía trên và bên trái trước khi chúng ta thử đặt chúng ở phía dưới và bên phải. Ngược lại, nếu chúng ta sử dụng "thứ tự ống đàn đại phong cầm" (organ-pipe order) $r_{\lfloor n/2 \rfloor + 1}, c_{\lfloor n/2 \rfloor + 1}, r_{\lfloor n/2 \rfloor}, c_{\lfloor n/2 \rfloor}, r_{\lfloor n/2 \rfloor + 2}, c_{\lfloor n/2 \rfloor + 2}, r_{\lfloor n/2 \rfloor - 1}, c_{\lfloor n/2 \rfloor - 1}, \dots, (r_1 \text{ hoặc } r_n), (c_1 \text{ hoặc } c_n)$, các quân hậu được đặt trước tiên ở trung tâm, nơi chúng cắt tỉa các khả năng còn lại một cách hiệu quả hơn. Chẳng hạn, thời gian cần thiết để tìm tất cả $14772512$ cách đặt 16 quân hậu là $76\text{ G}\mu$ (gigamem) với thứ tự tự nhiên, nhưng chỉ là $40\text{ G}\mu$ với thứ tự ống đàn đại phong cầm.

Những thời gian chạy này có thể được so sánh với $9\text{ G}\mu$, kết quả mà chúng ta đã thu được bằng cách sử dụng các phép toán thao tác bit hiệu quả với Thuật toán 7.2.2W. Mặc dù thuật toán đó đã được tinh chỉnh đặc biệt, kỹ thuật các liên kết nhảy múa đa năng chỉ chạy chậm hơn năm lần. Hơn nữa, cách thiết lập mà chúng ta sử dụng ở đây cho phép chúng ta giải quyết những bài toán khác mà nếu dùng quay lui thông thường thì sẽ không thể nào dễ dàng được đến thế. Chẳng hạn, chúng ta có thể giới hạn các lời giải vào những lời giải có chứa quân hậu trên mỗi đường chéo trong số $2 + 4l$ đường chéo dài nhất, chỉ đơn giản bằng cách xem $a_s$ và $b_d$ là các mục sơ cấp thay vì thứ cấp, với $|n + 1 - s| \le l$ và $|d| \le l$. (Có $18048$ lời giải như vậy khi $n = 16$ và $l = 4$, được tìm thấy với thứ tự ống đàn đại phong cầm trong $2.7\text{ G}\mu$.)

Chúng ta cũng có thể sử dụng các mục thứ cấp để loại bỏ tính đối xứng, sao cho hầu hết các lời giải chỉ được tìm thấy một lần thay vì tám lần (xem các bài tập 22 và 23). Ý tưởng trung tâm là sử dụng một mẹo *sắp thứ tự theo cặp* (pairwise ordering) vốn cũng hoạt động tốt trong nhiều tình huống khác. Hãy xét họ gồm $2m$ tùy chọn sau đây:
$$\alpha_j = \text{'$a\ x_0\ \dots\ x_{j-1}$'} \quad \text{và} \quad \beta_j = \text{'$b\ x_j$'} \qquad \text{với $0 \le j < m$,} \tag{25}$$
trong đó $a$ và $b$ là sơ cấp trong khi $x_0, x_1, \dots, x_{m-1}$ là thứ cấp. Chẳng hạn, khi $m = 4$ các tùy chọn là
$$\begin{aligned}
\alpha_0 &= \text{'$a$'}; &\qquad \beta_0 &= \text{'$b\ x_0$'}; \\
\alpha_1 &= \text{'$a\ x_0$'}; &\qquad \beta_1 &= \text{'$b\ x_1$'}; \\
\alpha_2 &= \text{'$a\ x_0\ x_1$'}; &\qquad \beta_2 &= \text{'$b\ x_2$'}; \\
\alpha_3 &= \text{'$a\ x_0\ x_1\ x_2$'}; &\qquad \beta_3 &= \text{'$b\ x_3$'}.
\end{aligned}$$
Không khó để thấy rằng có đúng $\binom{m+1}{2}$ cách để phủ cả $a$ lẫn $b$, cụ thể là chọn $\alpha_j$ và $\beta_k$ với $0 \le j \le k < m$. Bởi vì nếu chúng ta chọn $\alpha_j$, các mục thứ cấp từ $x_0$ đến $x_{j-1}$ sẽ loại bỏ các tùy chọn $\beta_0, \dots, \beta_{j-1}$.

Phép xây dựng này bao gồm tổng cộng $\binom{m+1}{2}$ mục nhập trong các tùy chọn $\alpha$ và $2m$ mục nhập trong các tùy chọn $\beta$. Nhưng bài tập 20 chỉ ra rằng có thể đạt được việc sắp thứ tự theo cặp chỉ với $O(m \log m)$ mục nhập trong cả các $\alpha$ lẫn các $\beta$. Chẳng hạn, khi $m = 4$ nó tạo ra mẫu thanh lịch sau đây:
$$\begin{aligned}
\alpha_0 &= \text{'$a$'}; &\qquad \beta_0 &= \text{'$b\ y_1\ y_2$'}; \\
\alpha_1 &= \text{'$a\ y_1$'}; &\qquad \beta_1 &= \text{'$b\ y_2$'}; \\
\alpha_2 &= \text{'$a\ y_2$'}; &\qquad \beta_2 &= \text{'$b\ y_3$'}; \\
\alpha_3 &= \text{'$a\ y_3\ y_2$'}; &\qquad \beta_3 &= \text{'$b$'}.
\end{aligned} \tag{26}$$

<!-- [Vol. 4B | Book Page 73 | PDF Page 93] -->
<a id="page-73"></a>

**Các báo cáo tiến độ (Progress reports).** Nhiều ứng dụng của Thuật toán X tốn rất nhiều thời gian, đặc biệt là khi chúng ta đang sử dụng nó để giải một bài toán hóc búa mang tính đột phá. Vì vậy chúng ta không muốn chỉ khởi chạy nó rồi ngồi đan chéo ngón tay chờ đợi, hy vọng rằng nó sẽ sớm kết thúc. Chúng ta thực sự muốn quan sát nó hoạt động và xem nó đang làm việc ra sao. Có lẽ nó sẽ còn chạy thêm bao nhiêu giờ nữa? Liệu nó đã đi được gần nửa chặng đường chưa?

Một sửa đổi đơn giản đối với bước X2 sẽ làm dịu đi những nỗi lo lắng như vậy. Ở đầu bước đó, khi chúng ta đi vào một nút mới của cây tìm kiếm, chúng ta có thể kiểm tra xem thời gian chạy tích lũy $T$ đã vượt qua một ngưỡng $\Theta$ nhất định, vốn ban đầu được đặt bằng $\Delta$, hay chưa. Nếu $T \ge \Theta$, chúng ta in ra một báo cáo tiến độ và đặt $\Theta \leftarrow \Theta + \Delta$. (Do đó nếu $\Delta = \infty$, chúng ta không nhận được báo cáo nào; nếu $\Delta = 0$, chúng ta nhìn thấy một báo cáo tại mỗi nút.)

Chương trình thực nghiệm của tác giả đo thời gian bằng đơn vị mem, để ông có thể thu được các kết quả độc lập với máy tính; và ông thường lấy $\Delta = 10\text{ G}\mu$. Chương trình của ông có hai cách chính để hiển thị tiến độ, cụ thể là dạng dài và dạng ngắn. Dạng dài đưa ra chi tiết đầy đủ về trạng thái hiện tại của quá trình tìm kiếm, dựa trên bài tập 12. Chẳng hạn, dưới đây là báo cáo tiến độ đầu tiên mà nó hiển thị khi tìm tất cả các lời giải cho bài toán 16 quân hậu như đã mô tả ở trên:
```text
Current state (level 15):
 r8 c3 ab ba (4 of 16)
 c8 a8 bn r0 (1 of 13)
 r7 cb ai bj (7 of 10)
 r6 c4 aa bd (2 of 7)
  . . .
 3480159 solutions, 1000000071 mems, and max level 16 so far.
```
(Cách mã hóa nội bộ của máy tính cho các mục khác với những quy ước mà chúng ta đã sử dụng; chẳng hạn, '`r8 c3 ab ba`' đại diện cho cái mà chúng ta gọi là '$r_9\ c_4\ a_{13}\ b_5$'. Lựa chọn đầu tiên tại mức 0 là phủ mục `r8`, nghĩa là đặt một quân hậu vào hàng 9. Tùy chọn thứ tư trong số 16 tùy chọn cho mục đó đã đặt nó vào cột 4. Sau đó tại mức 1, chúng ta đã thử cách thứ nhất trong số 13 cách để phủ mục `c8`, nghĩa là đặt một quân hậu vào cột 9. Và cứ thế tiếp tục. Tại mỗi mức, mục ngoài cùng bên trái được hiển thị cho tùy chọn đang được thử là mục đã được chọn trong bước X3 để phân nhánh.)

Đó là dạng dài. Dạng ngắn, vốn là mặc định, chỉ tạo ra đúng một dòng cho mỗi báo cáo trạng thái:
```text
1000000071mu: 3480159 sols, 4g 1d 7a 27 36 24 23 13 12 12 22 12 ... .19048
2000000111mu: 6604373 sols, 7g cd 6a 88 36 35 44 44 24 11 12 22 .43074
3000000052mu: 9487419 sols, bg cd 9a 68 37 35 24 13 12 12 .68205
4000000586mu: 12890124 sols, fg 6d aa 68 46 35 23 33 23 .90370
Altogether 14772512 solutions, 62296+45565990457 mems, 193032021 nodes.
```
Các mã hai ký tự được sử dụng để chỉ vị trí hiện tại trong cây; chẳng hạn, '`4g`' có nghĩa là nhánh 4 trên 16, tiếp theo '`1d`' có nghĩa là nhánh 1 trên 13, v.v. Bằng cách quan sát những mã tăng đều đặn này — rất thú vị đấy! — chúng ta có thể theo dõi diễn biến hoạt động.

Mỗi dòng trong dạng ngắn kết thúc bằng một ước lượng về tỷ lệ phần cây đã được khảo sát, giả sử rằng cấu trúc cây tìm kiếm là khá đồng nhất. Chẳng hạn, '`.19048`' có nghĩa là chúng ta đã hoàn thành xấp xỉ 19%. Nếu hiện tại chúng ta đang làm việc ở mức $l$ trên lựa chọn $c_l$ của $t_l$, con số này được tính bằng công thức
$$\frac{c_0 - 1}{t_0} + \frac{c_1 - 1}{t_0 t_1} + \dots + \frac{c_l - 1}{t_0 t_1 \dots t_l} + \frac{1}{2 t_0 t_1 \dots t_l}. \tag{27}$$

<!-- [Vol. 4B | Book Page 74 | PDF Page 94] -->
<a id="page-74"></a>

**Sudoku.** Một "hình vuông sudoku" là một mảng $9 \times 9$ đã được chia thành các hộp $3 \times 3$ và được điền các chữ số $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ sao cho
- mỗi hàng chứa mỗi chữ số trong $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ đúng một lần;
- mỗi cột chứa mỗi chữ số trong $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ đúng một lần;
- mỗi hộp chứa mỗi chữ số trong $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ đúng một lần.

(Bởi vì có chín ô trong mỗi hàng, mỗi cột, và mỗi hộp, cụm từ 'đúng một lần' có thể được thay thế bằng 'ít nhất một lần' hoặc 'nhiều nhất một lần', ở bất kỳ đâu trong định nghĩa này.) Chẳng hạn, dưới đây là ba hình vuông sudoku có tính đối xứng rất cao:

![Equation (28): Three symmetrical sudoku squares](../../assets/vol4b/fig_07_2_2_1_eq28.png)

$$\tag{28}$$

Khi hình vuông mới chỉ được xác định một phần, tác vụ hoàn thiện nó — bằng cách điền vào các ô trống — thường hóa ra lại là một thử thách đầy cuốn hút. Howard Garns đã sử dụng ý tưởng này làm cơ sở cho một loạt câu đố mà ông gọi là Number Place, được xuất bản lần đầu tiên trong *Dell Pencil Puzzles & Word Games* #16 (Tháng 5 năm 1979), 6. Khái niệm này chẳng bao lâu đã lan sang Nhật Bản, nơi Nikoli Inc. đặt cho nó cái tên Su Doku (数独, "Những con số độc thân") vào năm 1984; và rốt cuộc nó đã lan truyền bùng nổ khắp thế giới. Vào đầu năm 2005, các tờ báo lớn đã bắt đầu đăng tải các câu đố sudoku hàng ngày. Ngày nay, sudoku được xếp vào hàng những trò giải trí phổ biến nhất mọi thời đại.

Mỗi câu đố sudoku tương ứng với một bài toán phủ chính xác có dạng đặc biệt đẹp mắt. Hãy xét, chẳng hạn, ba thực thể sau đây:

![Equation (29): Three sudoku puzzle instances](../../assets/vol4b/fig_07_2_2_1_eq29.png)

$$\tag{29}$$

(Các manh mối cho trước trong $(29\text{a})$ khớp với 32 chữ số đầu tiên của số $\pi$; nhưng các manh mối trong $(29\text{b})$ và $(29\text{c})$ lệch khỏi $\pi$ sau một hồi.) Để thuận tiện, hãy đánh số các hàng, các cột, và các hộp từ 0 đến 8. Khi đó mỗi hình vuông sudoku $S = (s_{ij})$ tương ứng một cách tự nhiên với lời giải của một bài toán phủ chính xác tổng (master exact cover problem) có $9 \cdot 9 \cdot 9 = 729$ tùy chọn là
$$\text{'$p_{ij}\ r_{ik}\ c_{jk}\ b_{xk}$'} \quad \text{với $0 \le i, j < 9$, $1 \le k \le 9$, và $x = 3\lfloor i/3 \rfloor + \lfloor j/3 \rfloor$,} \tag{30}$$
và có $4 \cdot 9 \cdot 9 = 324$ mục là $p_{ij}$, $r_{ik}$, $c_{jk}$, $b_{xk}$. Lý do là tùy chọn $(30)$ được chọn với các tham số $(i, j, k)$ khi và chỉ khi $s_{ij} = k$. Mục $p_{ij}$ phải được phủ bởi đúng một trong chín tùy chọn làm đầy ô $(i, j)$; mục $r_{ik}$ phải được phủ bởi đúng một trong chín tùy chọn đặt $k$ vào hàng $i$; $\dots$; mục $b_{xk}$ phải được phủ bởi đúng một trong chín tùy chọn đặt $k$ vào hộp $x$. Bạn nắm được rồi chứ?

<!-- [Vol. 4B | Book Page 75 | PDF Page 95] -->
<a id="page-75"></a>

> *Động cơ của riêng tôi khi viết về chủ đề này một phần là để biện minh cho*
> *số giờ đáng kinh hoàng mà tôi đã phung phí vào việc giải Sudoku.*
> — BRIAN HAYES, trong *American Scientist* (2006)

Để tìm tất cả các hình vuông sudoku có chứa một đặc tả *bộ phận* cho trước, chúng ta chỉ đơn giản loại bỏ tất cả các mục $p_{ij}$, $r_{ik}$, $c_{jk}$, $b_{xk}$ vốn đã được phủ rồi, cũng như tất cả các tùy chọn có liên quan đến bất kỳ mục nào trong số đó. Chẳng hạn, $(29\text{a})$ dẫn tới một bài toán phủ chính xác với $4 \cdot (81 - 32) = 196$ mục $p_{00}, p_{01}, p_{03}, \dots, r_{02}, r_{04}, r_{05}, \dots, c_{01}, c_{06}, c_{07}, \dots, b_{07}, b_{08}, b_{09}, \dots$; nó có $146$ tùy chọn, bắt đầu bằng '$p_{00}\ r_{07}\ c_{07}\ b_{07}$' và kết thúc bằng '$p_{88}\ r_{86}\ c_{86}\ b_{86}$'. Những tùy chọn này có thể được hình dung trực quan bằng cách lập một biểu đồ hiển thị mọi giá trị chưa bị loại trừ:

![Equation (31): Candidate chart for sudoku puzzle (29a)](../../assets/vol4b/fig_07_2_2_1_eq31.png)

$$\tag{31}$$

Danh sách đang hoạt động cho mục $p_{00}$, chẳng hạn, có các tùy chọn cho các giá trị $\{7, 8, 9\}$; danh sách đang hoạt động cho mục $r_{02}$ có các tùy chọn cho các cột $\{5, 6, 7\}$; danh sách đang hoạt động cho mục $c_{01}$ có các tùy chọn cho các hàng $\{4, 5, 6, 7\}$; và cứ thế tiếp tục. (Quả thực, các chuyên gia giải sudoku thường có những biểu đồ như thế này trong tâm trí, một cách ngầm ẩn hoặc tường minh, khi họ làm việc.)

A ha! Hãy nhìn vào số '${\scriptstyle 5}$' cô độc ở chính giữa kìa! Chỉ có duy nhất một tùy chọn cho $p_{44}$; vì vậy chúng ta có thể thăng cấp số '${\scriptstyle 5}$' đó lên thành '$5$'. Do đó chúng ta cũng có thể xóa các số '${\scriptstyle 5}$' khác xuất hiện trong hàng 4, cột 4, hoặc hộp 4. Phép toán này được gọi là "ép một phần tử đơn lộ diện" ("forcing a naked single").

Và có *một phần tử đơn lộ diện khác* ở ô $(8, 4)$. Việc thăng cấp phần tử này từ '${\scriptstyle 4}$' lên '$4$' tạo ra những phần tử đơn lộ diện khác ở các ô $(7, 4)$ và $(8, 2)$. Quả thực, nếu các mục $p_{ij}$ được đặt lên trước tiên trong bước X1, Thuật toán X sẽ đi theo một con đường vui tươi gồm toàn các nước đi bắt buộc dẫn ngay lập tức tới một lời giải hoàn chỉnh của $(29\text{a})$, *hoàn toàn* thông qua các phần tử đơn lộ diện.

Dĩ nhiên các câu đố sudoku không phải lúc nào cũng dễ như thế này. Chẳng hạn, $(29\text{b})$ chỉ có 17 manh mối, chứ không phải 32; điều đó làm cho các phần tử đơn lộ diện ít có khả năng xuất hiện hơn. (Câu đố $(29\text{b})$ đến từ bộ sưu tập trực tuyến của Gordon Royle gồm xấp xỉ 50,000 câu đố sudoku 17 manh mối — tất cả đều khác nhau về bản chất, và tất cả đều có cách hoàn thiện duy nhất bất chấp sự ít ỏi của các manh mối. Bộ sưu tập của Royle dường như đã gần như đầy đủ: Bất cứ khi nào một người hâm mộ cuồng nhiệt sudoku bắt gặp một câu đố 17 manh mối ngày nay, câu đố đó hầu như luôn luôn hóa ra là tương đương với một câu đố trong danh sách của Royle.)

Một phép tính máy tính quy mô lớn, do Gary McGuire giám sát và hoàn thành vào năm 2012, đã chỉ ra rằng *mọi câu đố sudoku giải được duy nhất đều phải*

<!-- [Vol. 4B | Book Page 76 | PDF Page 96] -->
<a id="page-76"></a>

*chứa ít nhất 17 manh mối*. Chúng ta sẽ thấy trong Mục 7.2.3 rằng có đúng $5{,}472{,}730{,}538$ hình vuông sudoku không đẳng cấu tồn tại. Chương trình của McGuire đã kiểm tra từng hình vuông trong số chúng, và chỉ ra rằng có tương đối ít tập hợp con 16 manh mối có khả năng đặc trưng cho nó. Khoảng $16{,}000$ tập hợp con thường sống sót qua bước sàng lọc ban đầu này; nhưng chúng cũng được chứng minh là đều thất bại. Tất cả những điều này đã được xác định trong khoảng $3.6$ giây cho mỗi hình vuông sudoku, nhờ vào các thuật toán thao tác bit không tầm thường và được tối ưu hóa cao độ. [Xem G. McGuire, B. Tugemann, và G. Civario, *Experimental Mathematics* **23** (2014), 190–217.]

17 manh mối của câu đố $(29\text{b})$ tạo ra biểu đồ sau đây tương tự như $(31)$:

![Equation (32): Candidate chart for 17-clue sudoku puzzle (29b)](../../assets/vol4b/fig_07_2_2_1_eq32.png)

$$\tag{32}$$

Biểu đồ này có 307 tùy chọn còn lại — nhiều gấp hơn hai lần so với trước. Đồng thời, như chúng ta có thể đã đoán được, nó không có phần tử đơn lộ diện nào. Nhưng nó vẫn tiết lộ những nước đi bắt buộc, nếu chúng ta nhìn kỹ hơn! Chẳng hạn, cột 3 chỉ chứa duy nhất một trường hợp của '${\scriptstyle 3}$'; chúng ta có thể thăng cấp nó lên thành '$3$', và tiêu diệt tất cả các số '${\scriptstyle 3}$' khác trong hàng 2 và hộp 1. Phép toán này được gọi là "ép một phần tử đơn ẩn" ("forcing a hidden single").

Tương tự, hộp 2 trong $(32)$ chỉ chứa duy nhất một trường hợp của '${\scriptstyle 4}$'; và hai phần tử đơn ẩn khác cũng có mặt (xem bài tập 47). Những nước đi bắt buộc này làm cho các phần tử đơn ẩn khác xuất hiện, và các phần tử đơn lộ diện cũng sớm nảy sinh. Nhưng sau khi 16 phép thăng cấp bắt buộc đã được thực hiện, những "trái ngọt dễ hái" đều đã hết sạch:

![Equation (33): Candidate chart for (29b) after 16 forced promotions](../../assets/vol4b/fig_07_2_2_1_eq33.png)

$$\tag{33}$$


<!-- [Vol. 4B | Book Page 77 | PDF Page 97] -->
<a id="page-77"></a>

Thuật toán X dễ dàng suy ra $(33)$ từ $(32)$, bởi vì nó nhìn thấy các phần tử đơn lộ diện và các phần tử đơn ẩn bất cứ khi nào một mục $p_{ij}$ hoặc $r_{ik}$ hoặc $c_{jk}$ hoặc $b_{xk}$ chỉ còn lại duy nhất một tùy chọn, và bởi vì các cấu trúc dữ liệu của nó thay đổi dễ dàng khi các liên kết nhảy múa. Nhưng khi đạt tới trạng thái $(33)$, thuật toán phải dùng đến việc phân nhánh hai ngả, trong trường hợp này là xem xét trước tiên trường hợp '${\scriptstyle 7}$' của $p_{16}$, sau đó quay lui để xét trường hợp '${\scriptstyle 8}$'.

Một chuyên gia sudoku con người thực ra sẽ liếc nhìn $(33)$ và nhận thấy rằng có một cách thông minh hơn để tiếp tục, bởi vì $(33)$ có chứa một "cặp lộ diện" ("naked pair"): Các ô $(4, 3)$ và $(4, 8)$ đều chứa cùng hai lựa chọn; do đó chúng ta được phép xóa '${\scriptstyle 1}$' và '${\scriptstyle 7}$' ở bất cứ đâu chúng xuất hiện tại những chỗ khác trong hàng 4; và điều này sẽ tạo ra một phần tử đơn lộ diện '${\scriptstyle 4}$' trong cột 1. Bài tập 49 khám phá những suy diễn bậc cao như vậy một cách chi tiết.

Thứ logic cầu kỳ liên quan đến các cặp và các bộ ba rất có thể là đáng ưa chuộng hơn đối với người địa cầu, nhưng việc quay lui đơn giản lại hoạt động hoàn toàn tốt đối với máy móc. Thực tế, Thuật toán X tìm ra lời giải cho $(29\text{b})$ sau khi khám phá một cây tìm kiếm chỉ có 89 nút, mà 16 nút đầu tiên trong đó đã dẫn nó đi thẳng tới $(33)$. (Nó dành khoảng 250 kilomem để khởi tạo các cấu trúc dữ liệu trong bước X1, sau đó thêm 50 kilomem nữa để hoàn thành tác vụ. Sẽ cần nhiều thời gian hơn thế rất nhiều nếu nó cố gắng tìm kiếm những mẫu phức tạp trong bước X3.) Dưới đây là lời giải mà nó khám phá ra:
```text
c33 b13 p23 r23 (1 of 1)
r13 c13 b03 p11 (1 of 1)
 .   .   .
c42 b72 p84 r82 (1 of 1)
p16 r18 c68 b28 (2 of 2)
b27 p18 r17 c87 (1 of 1)
 .   .   .
p85 r81 c51 b71 (1 of 1)
```
Sau khi nó chọn giá trị đúng cho cột 6 của hàng 1, phần còn lại đều là bắt buộc.

Phương pháp các liên kết nhảy múa thực sự băng băng tiến tới chiến thắng với tốc độ đáng kinh ngạc, trên hầu hết mọi câu đố sudoku đã biết. Trong số vài tá mẫu điển hình — được tác giả nhìn thấy kể từ năm 2005 trên các báo, tạp chí, sách, và các trang web trên toàn thế giới, rồi sau đó đưa vào cho Thuật toán X — xấp xỉ 70% được phát hiện là có thể giải được hoàn toàn bằng các nước đi bắt buộc, dựa trên các phần tử đơn lộ diện hoặc đơn ẩn, mặc dù nhiều câu đố trong số đó đã được xếp hạng là 'quỷ quyệt' ('diabolical') hay 'ác hiểm' ('fiendish') hay 'tra tấn' ('torturous')! Chỉ có 10% trong số chúng dẫn tới một cây tìm kiếm vượt quá 100 nút, và không có cây nào có nhiều hơn 282 nút. (Tuy nhiên, hãy xem bài tập 52.)

Thật thú vị khi xem xét điều gì sẽ xảy ra khi thuật toán bị làm yếu đi, sao cho các nước đi bắt buộc của nó chỉ đến từ các phần tử đơn lộ diện, vốn là những suy diễn dễ thực hiện nhất đối với con người. Giả sử chúng ta phân loại các mục $r_{ik}$, $c_{jk}$, và $b_{xk}$ là *thứ cấp*, chỉ để lại $p_{ij}$ là sơ cấp. (Nói cách khác, đặc tả sẽ đòi hỏi *nhiều nhất* một lần xuất hiện của mỗi giá trị $k$, trong mỗi hàng, mỗi cột, và mỗi hộp, nhưng nó sẽ không tường minh bắt buộc rằng mọi $k$ đều phải được phủ.) Khi đó cây tìm kiếm cho câu đố $(29\text{b})$ phình to lên tới con số khổng lồ là $41{,}877$ nút.

Cuối cùng, còn câu đố $(29\text{c})$ thì sao? Câu đố đó chỉ có 16 manh mối, vì vậy chúng ta biết rằng nó không thể có lời giải duy nhất. Nhưng 16 manh mối đó chỉ xác định bảy trong chín chữ số; chúng không cho chúng ta cách nào để phân biệt 7 với 8. Thuật toán X suy ra, với một cây tìm kiếm 129 nút, rằng chỉ có hai lời giải tồn tại. (Dĩ nhiên hai lời giải đó về bản chất là giống nhau; chúng có thể thu được từ nhau bằng cách hoán đổi $7 \leftrightarrow 8$.)

<!-- [Vol. 4B | Book Page 78 | PDF Page 98] -->
<a id="page-78"></a>

Những người sáng tạo câu đố đã phát minh ra nhiều biến thể hấp dẫn trên thử thách sudoku truyền thống, một số biến thể trong đó được thảo luận trong các bài tập dưới đây. Trong số những biến thể hay nhất là "các câu đố sudoku ghép hình" ("jigsaw sudoku puzzles", còn được gọi là "sudoku hình học", "sudoku polyomino", "sudoku ngoằn ngoèo", v.v.), nơi các hộp có những hình dạng khác nhau thay vì chỉ đơn giản là các hình vuông con $3 \times 3$. Hãy xét, chẳng hạn,

![Equation (34): Three jigsaw sudoku puzzles](../../assets/vol4b/fig_07_2_2_1_eq34.png)

$$\tag{34}$$

Trong câu đố $(34\text{a})$, do tác giả thiết kế vào năm 2017 với sự giúp đỡ của Bob Harris, người ta có thể thấy chẳng hạn rằng chỉ có hai vị trí để đặt một số '4' ở hàng trên cùng, bởi vì đã có số '4' ở hàng kế tiếp. Câu đố này là một bài toán phủ chính xác giống hệt như $(30)$, ngoại trừ việc $x$ giờ đây là một hàm phức tạp hơn của $i$ và $j$. Tương tự, câu đố kinh điển $(34\text{b})$ của Harris [*Mathematical Wizardry for a Gardner* (2009), 55–57] yêu cầu chúng ta đặt các chữ cái $\{\text{G}, \text{R}, \text{A}, \text{N}, \text{D}, \text{T}, \text{I}, \text{M}, \text{E}\}$ vào mỗi hàng, mỗi cột, và mỗi hộp có hình dạng bất quy tắc. Một lần nữa chúng ta sử dụng $(30)$, nhưng với các giá trị của $k$ chạy qua các chữ cái thay vì các chữ số. [*Gợi ý:* Ô $(0, 2)$ phải chứa 'A', bởi vì cột 2 cần một chữ 'A' ở đâu đó.] Câu đố $(34\text{c})$, Sudoku Ghép hình Hoa Kỳ (The United States Jigsaw Sudoku), là một kiệt tác được Thomas Snyder thiết kế và đăng tải trực tuyến vào năm 2006. Nó sử dụng một cách tài tình các hộp mang hình dáng của các bang West Virginia, Kentucky, Wyoming, Alabama, Florida, Nevada, Tennessee, New York (bao gồm cả Long Island), và Virginia — và các manh mối của nó chính là các mã bưu chính viết tắt của các bang! (Xem bài tập 59.)

Sudoku ghép hình được phát minh bởi J. Mark Thompson, người đã bắt đầu xuất bản những câu đố như vậy vào năm 1996 [*GAMES World of Puzzles*, #14 (Tháng 7 năm 1996), 51, 67] dưới tên gọi Hình vuông Latinh (Latin Squares). Vào thời điểm đó ông vẫn chưa nghe nói về sudoku; một trong những ưu điểm của các câu đố của ông so với sudoku thông thường là thực tế rằng chúng có thể có kích thước bất kỳ, không nhất thiết phải là $9 \times 9$. Những ví dụ đầu tiên của Thompson có kích thước $6 \times 6$.

Các *lời giải* cho những câu đố thuộc loại này thực ra có một lịch sử tiền thân khá thú vị: Walter Behrens, một người tiên phong trong việc ứng dụng toán học vào nông nghiệp, đã viết một bài báo có sức ảnh hưởng lớn vào năm 1956 đề xuất việc sử dụng những mẫu như vậy trong các nghiên cứu thực nghiệm về cây trồng được bón các loại phân bón khác nhau [*Zeitschrift für landwirtschaftliches Versuchs- und Untersuchungswesen* **2** (1956), 176–193]. Ông đã trình bày hàng tá thiết kế, trải rộng từ $4 \times 4$ đến $10 \times 10$, bao gồm

![Equation (35): Behrens's "gerechte" latin square designs](../../assets/vol4b/fig_07_2_2_1_eq35.png)

$$\tag{35}$$

<!-- [Vol. 4B | Book Page 79 | PDF Page 99] -->
<a id="page-79"></a>

Hãy lưu ý rằng $(35\text{b})$ của Behrens thực chất có kích thước $9 \times 7$, vì vậy các hàng của nó không trưng ra đủ cả 9 khả năng. Ông chỉ đòi hỏi rằng không có mã số nghiệm thức (treatment number) nào bị lặp lại trong bất kỳ hàng hay cột nào. Cũng xin lưu ý rằng $(35\text{c})$ của ông thực chất là một cách sắp xếp sudoku thông thường; đây là ấn phẩm sớm nhất được biết đến của cái mà ngày nay được gọi là một lời giải sudoku. Theo một gợi ý của F. Ragaller, Behrens đã gọi những thiết kế này là các hình vuông Latinh hoặc hình chữ nhật Latinh "gerechte" ("công bằng" / "equitable"), bởi vì chúng gán các cách phân nhóm lân cận cho những khoảnh đất đã được áp dụng tất cả $n$ nghiệm thức.

Tất cả các thiết kế của ông đều là những phân hoạch các hình chữ nhật thành các miền liên thông, mỗi miền có $n$ ô vuông. Tiếp theo chúng ta sẽ thấy rằng *chính ý tưởng đó* thực ra lại có một lịch sử lỗi lạc của riêng nó gồm những mẫu tổ hợp và trò giải trí đầy mê hoặc.

**Các đa ô vuông (Polyominoes).** Một miền liên thông theo nước đi của quân xe (rookwise-connected) gồm $n$ ô vuông thường được gọi là một *$n$-omino*, theo một gợi ý của S. W. Golomb [*AMM* **61** (1954), 675–682]. Khi $n = 1, 2, 3, \dots,$ định nghĩa của Golomb mang lại cho chúng ta các monomino, domino, tromino, tetromino, pentomino, hexomino, và cứ thế tiếp tục. Nhìn chung, khi $n$ không được chỉ định cụ thể, Golomb gọi những miền như vậy là các *polyomino*.

Chúng ta đã bắt gặp các polyomino nhỏ, cùng với mối liên hệ của chúng với việc phủ chính xác, trong 7.1.4–(130). Rõ ràng là một domino chỉ có duy nhất một hình dạng khả dĩ. Nhưng có hai loài tromino phân biệt, một loài là "thẳng" ($1 \times 3$) và loài kia là "cong" (gấp khúc), chiếm ba ô của một hình vuông $2 \times 2$. Tương tự, các tetromino có thể được phân loại thành năm kiểu phân biệt. (Bạn có thể vẽ ra cả năm kiểu, trước khi nhìn vào bài tập 274 không? Những người chơi Tetris® sẽ không gặp chút khó khăn nào khi làm điều này.)

Tuy nhiên, những polyomino hấp dẫn và thú vị nhất thì gần như chắc chắn là các *pentomino*, gồm có mười hai hình. Mười hai hình dạng này đã trở thành những người bạn thân thiết của hàng triệu người, bởi vì chúng có thể được ghép lại với nhau theo vô số cách thanh lịch. Các bộ pentomino, được làm từ gỗ cứng chế tác tinh xảo hoặc từ nhựa màu rực rỡ, luôn có sẵn trên thị trường với chi phí hợp lý. Mỗi gia đình thực sự nên có ít nhất một bộ như vậy — ngay cả khi các pentomino "ảo" có thể dễ dàng được thao tác trong các ứng dụng máy tính — bởi vì không gì có thể thay thế được trải nghiệm xúc giác kỳ lạ đầy cuốn hút của việc tự tay sắp xếp những vật thể vật lý đáng yêu này. Hơn nữa, chúng ta sẽ thấy rằng các pentomino có rất nhiều điều để dạy cho chúng ta về tính toán tổ hợp.

> *Nếu được bồi trên bìa cứng, [những mảnh ghép này]*
> *sẽ tạo thành một nguồn giải trí bất tận trong gia đình.*
> — HENRY E. DUDENEY, *The Canterbury Puzzles* (1907)
>
> *Những danh từ tiếng Anh nào tận cùng bằng -o thì tạo số nhiều bằng -s và những từ nào bằng -es?*
> *Nếu từ đó vẫn còn mang cảm giác hơi ngoại lai, nó nhận -s,*
> *trong khi nếu nó đã được bản địa hóa hoàn toàn vào tiếng Anh, nó nhận -es.*
> *Do đó, echoes, potatoes, tomatoes, dingoes, embargoes, v.v.,*
> *trong khi các thuật ngữ âm nhạc tiếng Ý là altos, bassos, cantos, pianos, solos, v.v.,*
> *và có những từ tiếng Tây Ban Nha như tangos, armadillos, v.v.*
> *Tôi đã từng giữ nhãn hiệu thương mại đối với từ 'Pentomino(-es)', nhưng giờ đây tôi thích*
> *để những từ này trở thành đóng góp của mình cho ngôn ngữ thuộc phạm vi công cộng.*
> — SOLOMON W. GOLOMB, thư gửi Donald Knuth (16 tháng 2 năm 1994)

<!-- [Vol. 4B | Book Page 80 | PDF Page 100] -->
<a id="page-80"></a>

Một trong những điều đầu tiên mà chúng ta có thể thử làm với mười hai mảnh ghép gồm 5 ô mỗi mảnh là xếp chặt chúng vào một chiếc hộp hình chữ nhật, có kích thước hoặc là $6 \times 10$ hoặc là $5 \times 12$ hoặc là $4 \times 15$ hoặc là $3 \times 20$. Ba tác vụ đầu tiên khá dễ dàng; nhưng một chiếc hộp $3 \times 20$ lại mang đến nhiều thử thách hơn. Golomb đã đặt ra câu hỏi này trong bài báo năm 1954 của ông, mà không đưa ra bất kỳ câu trả lời nào. Vào thời điểm đó ông không biết rằng Frans Hansson đã đưa ra một lời giải từ nhiều năm trước đó, trong một ấn phẩm ít người biết tới mang tên *The Problemist: Fairy Chess Supplement* **2**, 12 và 13 (Tháng 6 và Tháng 8 năm 1935), bài toán 1844:

![Equation (36): Frans Hansson's 3x20 pentomino packing](../../assets/vol4b/fig_07_2_2_1_eq36.png)

$$\tag{36}$$

Trên thực tế, Hansson đã nhận xét rằng các mảnh nằm trong dấu ngoặc "cũng có thể được xoay đi hai góc vuông, để mang lại lời giải khả dĩ duy nhất khác."

Bài toán này, và nhiều bài toán khác có cùng kiểu tương tự, có thể được phát biểu một cách đẹp mắt theo ngôn ngữ phủ chính xác. Nhưng trước khi làm điều này, chúng ta cần có *những cái tên* cho từng hình dạng pentomino riêng lẻ. Mọi người đều đồng ý rằng bảy trong số các pentomino nên được đặt tên theo bảy chữ cái liên tiếp của bảng chữ cái:

![Pentominoes T, U, V, W, X, Y, Z](../../assets/vol4b/fig_07_2_2_1_p80a.png)

Nhưng hai hệ thống danh pháp khác nhau đã được đề xuất cho năm hình còn lại:

![Golomb's F, I, L, P, N versus Conway's O, P, Q, R, S](../../assets/vol4b/fig_07_2_2_1_p80b.png)

trong đó Golomb thích nghĩ đến từ 'Filipino' trong khi Conway lại thích ánh xạ mười hai pentomino vào mười hai chữ cái liên tiếp từ O đến Z. Sơ đồ của Conway có xu hướng hoạt động tốt hơn trong các chương trình máy tính, vì vậy chúng ta sẽ sử dụng nó ở đây.

Tác vụ xếp chặt pentomino $3 \times 20$ là sắp xếp các pentomino sao cho mỗi tên mảnh ghép $\{\text{O}, \text{P}, \dots, \text{Z}\}$ được phủ đúng một lần, và mỗi ô $ij$ với $0 \le i < 3$ và $0 \le j < 20$ cũng vậy. Do đó có $12 + 3 \cdot 20 = 72$ mục; và có một tùy chọn cho mỗi cách đặt một pentomino riêng lẻ, cụ thể là
$$\begin{gathered}
\text{'`O 00 01 02 03 04`'} \\
\dots \\
\text{'`O 2f 2g 2h 2i 2j`'} \\
\text{'`P 00 01 02 10 11`'} \\
\dots \\
\text{'`Z 0j 1h 1i 1j 2h`'}
\end{gathered} \tag{37}$$
nếu chúng ta mở rộng ký hiệu thập lục phân sao cho các "chữ số" $(\text{`a`}, \text{`b`}, \dots, \text{`j`})$ biểu diễn $(10, 11, \dots, 19)$. Trong danh sách này, các mảnh $(\text{`O`}, \text{`P`}, \dots, \text{`Z`})$ đóng góp tương ứng $(48, 220,$

<!-- [Vol. 4B | Book Page 81 | PDF Page 101] -->
<a id="page-81"></a>

$136, 144, 136, 72, 110, 72, 72, 18, 136, 72)$ tùy chọn, tạo thành tổng cộng $1236$ tùy chọn. Bài tập 266 giải thích cách sinh tất cả các tùy chọn cho những bài toán giống như thế này.

Khi áp dụng Thuật toán X vào $(37)$, nó tìm thấy tám lời giải, bởi vì mỗi cách sắp xếp của Hansson đều thu được cùng với phép phản xạ ngang và/hoặc dọc. Chúng ta có thể loại bỏ sự đối xứng đó bằng cách bắt buộc rằng pentomino V phải xuất hiện theo hướng 'giống chữ $\Gamma$' của nó, như trong $(36)$, cụ thể là bằng cách loại bỏ tất cả ngoại trừ 18 trong số 72 tùy chọn của nó. (Bạn có thấy tại sao không? Hãy suy nghĩ về điều đó.) Nếu không có sự đơn giản hóa đó, một cây tìm kiếm $32{,}644$ nút sẽ tìm thấy 8 lời giải trong $146$ megamem; có nó, một cây tìm kiếm $21{,}805$ nút sẽ tìm thấy 2 lời giải trong $103$ megamem.

Một cái nhìn kỹ hơn cho thấy chúng ta thực sự có thể làm tốt hơn thế rất nhiều. Chẳng hạn, một trong các tùy chọn giống chữ $\Gamma$ cho V là '`V 09 0a 0b 19 29`', biểu diễn

![Equation (38): Unusable placement of V pentomino in 3x20 box](../../assets/vol4b/fig_07_2_2_1_eq38.png)

$$\tag{38}$$

nhưng cách đặt này không bao giờ có thể được sử dụng, bởi vì nó yêu cầu chúng ta xếp chặt các pentomino vào 27 ô ở bên trái của V. Nhiều tùy chọn cho các mảnh khác cũng không thể sử dụng được một cách tương tự, bởi vì (giống như $(38)$) chúng cô lập một miền có diện tích không phải là bội số của 5.

Thực tế, nếu chúng ta loại bỏ tất cả các tùy chọn như vậy, chỉ có 728 trong số 1236 vị trí đặt tiềm năng ban đầu còn sót lại; chúng bao gồm tương ứng $(48, 156, 132, 28, 128, 16, 44, 16, 12, 4, 128, 16)$ vị trí đặt của $(\text{`O`}, \text{`P`}, \dots, \text{`Z`})$. Điều đó mang lại cho chúng ta 716 tùy chọn, khi chúng ta loại bỏ thêm cả 12 vị trí đặt còn sống sót của V mà làm cho nó không có dạng '$\Gamma$'. Khi áp dụng Thuật toán X vào tập hợp đã rút gọn này, cây tìm kiếm để tìm tất cả các lời giải giảm xuống chỉ còn $1243$ nút, và thời gian chạy chỉ là $4.5$ megamem.

(Cũng có một cách tốt hơn đôi chút để loại bỏ tính đối xứng: Thay vì bắt buộc mảnh V trông giống chữ '$\Gamma$', chúng ta có thể bắt buộc mảnh X nằm ở nửa bên trái, và mảnh Z không bị "lật úp". Điều này hàm ý rằng có $(16, 2, 8)$ vị trí đặt tiềm năng cho $(\text{`V`}, \text{`X`}, \text{`Z`})$, thay vì $(4, 4, 16)$. Cây tìm kiếm thu được chỉ có $1128$ nút, và thời gian chạy là $4.0\text{ M}\mu$.)

Hãy lưu ý rằng lẽ ra chúng ta có thể bắt đầu bằng một cách phát biểu yếu hơn của bài toán này: Chúng ta có thể chỉ đơn thuần yêu cầu các cách sắp xếp pentomino sử dụng mỗi mảnh *nhiều nhất* một lần, trong khi phủ mỗi ô $ij$ đúng một lần. Điều đó về bản chất cũng giống như nói rằng tên của các mảnh $\{\text{O}, \text{P}, \dots, \text{Z}\}$ là các mục *thứ cấp* thay vì sơ cấp. Khi đó tập hợp ban đầu gồm 1236 tùy chọn trong $(37)$ sẽ dẫn tới một cây tìm kiếm có $61{,}851$ nút, và thời gian chạy là $291\text{ M}\mu$. Một cách đối ngẫu, chúng ta có thể giữ tên của các mảnh là sơ cấp nhưng biến tên của các ô thành thứ cấp; điều đó sẽ mang lại một cây có $1{,}086{,}521{,}921$ nút, với thời gian chạy là $2.94\text{ T}\mu$! Tuy nhiên, những con số thống kê này lại bị *đảo ngược* một cách kỳ lạ đối với tập hợp rút gọn gồm 716 tùy chọn thu được bằng cách loại bỏ các trường hợp giống như $(38)$: Khi đó việc đặt tên các mảnh làm thứ cấp mang lại $19306$ nút ($68\text{ M}\mu$); việc đặt tên các ô làm thứ cấp mang lại $11656$ nút ($37\text{ M}\mu$).

Trong những ngày đầu của ngành điện toán, các bài toán pentomino đóng vai trò là những bài kiểm tra chuẩn (benchmarks) hữu ích cho các phép tính tổ hợp. Các lập trình viên chưa có được sự xa xỉ của bộ nhớ truy cập ngẫu nhiên dung lượng lớn cho đến tận rất lâu sau này; vì vậy những kỹ thuật như các liên kết nhảy múa, trong đó hơn một ngàn tùy chọn được liệt kê và thao tác một cách tường minh, là điều không thể tưởng tượng nổi vào thời điểm đó. Thay vào đó, các tùy chọn cho mỗi mảnh được sinh ngầm định ngay tại chỗ (on-the-fly) khi cần đến, và không có động lực nào để sử dụng

<!-- [Vol. 4B | Book Page 82 | PDF Page 102] -->
<a id="page-82"></a>

các heuristic cầu kỳ trong khi quay lui. Mỗi nhánh của quá trình tìm kiếm về cơ bản đều dựa trên những cách hiện có để phủ ô $ij$ đầu tiên chưa bị chiếm chỗ.

Chúng ta có thể mô phỏng hành vi của những phương pháp lịch sử đó bằng cách chạy Thuật toán X mà không có heuristic MRV và chỉ đơn giản đặt $i \leftarrow \text{RLINK}(0)$ trong bước X3. Một hiện tượng thú vị giờ đây nảy sinh: Nếu các ô $ij$ được xét theo thứ tự tự nhiên của chúng — đầu tiên là `00`, tiếp theo là `01`, $\dots$, rồi đến `0j`, rồi `10`, $\dots$, cuối cùng là `2j` — thì cây tìm kiếm có $1.5$ tỷ nút. (Có 29 cách để phủ `00`; nếu chúng ta chọn '`00 01 02 03 04 O`' thì có 49 cách để phủ `05`; và cứ thế tiếp tục.) Nhưng nếu chúng ta xét bài toán $20 \times 3$ thay vì $3 \times 20$, sao cho các ô $ij$ với $0 \le i < 20$ và $0 \le j < 3$ được xử lý theo thứ tự `00`, `01`, `02`, `10`, $\dots$, `2j`, thì cây tìm kiếm chỉ có $71191$ nút, và cả tám lời giải đều được tìm thấy rất nhanh chóng. (Sự tăng tốc này chủ yếu là nhờ có "tiêu điểm" ("focus") tốt hơn, điều mà chúng ta sẽ thảo luận sau.) Một lần nữa chúng ta lại thấy rằng một thay đổi nhỏ trong cách thiết lập bài toán có thể dẫn tới những hệ quả khổng lồ.

Những chương trình tốt nhất trong số các chương trình thời kỳ đầu này đã được tinh chỉnh cao độ, được viết bằng hợp ngữ với những cách sử dụng tài tình các lệnh macro. Do đó, tính theo đơn vị mem, chúng vượt trội hơn Thuật toán X trên các bài toán hơi nhỏ. [Xem J. G. Fletcher, *CACM* **8**, 10 (Tháng 10 năm 1965), trang bìa và 621–623; N. G. de Bruijn, *FGbook* các trang 465–466.] Nhưng heuristic MRV rốt cuộc vẫn giành phần thắng, khi các bài toán trở nên lớn hơn.

Các bài tập 268–323 thảo luận một số trong vô vàn bài toán hấp dẫn và bổ ích nảy sinh khi chúng ta khám phá những mẫu có thể được tạo ra bằng các pentomino và các họ hình phẳng tương tự. Một số bài toán trong đó quả thực rất lớn — vượt quá khả năng của máy móc ngày nay.

**Các đa lập phương (Polycubes).** Và nếu bạn nghĩ rằng các hình dạng hai chiều đã thú vị, thì có lẽ bạn sẽ còn tận hưởng không gian ba chiều nhiều hơn thế nữa! Một *đa lập phương* (polycube) là một vật thể khối đặc được tạo thành bằng cách lấy một hoặc nhiều hình lập phương $1 \times 1 \times 1$ và ghép chúng áp mặt vào nhau. Chúng ta gọi chúng là các monocube, dicube, tricube, tetracube, pentacube, v.v.; nhưng chúng ta *không* gọi chúng là các "$n$-cube" khi chúng được tạo thành từ $n$ lập phương đơn vị (unit cubies), bởi vì các nhà toán học đã dành riêng thuật ngữ đó cho các đối tượng $n$ chiều.

Một tình huống mới nảy sinh khi $n = 4$. Trong không gian hai chiều, chúng ta thấy tự nhiên khi xem tetromino '$\ulcorner\!\!\!\square\!\!\!\square$' là giống hệt với ảnh phản chiếu qua gương của nó '$\square\!\!\!\square\!\!\!\urcorner$', bởi vì chúng ta có thể chỉ đơn giản lật úp nó lại. Nhưng khối tetracube (mảnh 5 trong $(39)$) lại khác biệt rõ rệt với ảnh phản chiếu qua gương của nó (mảnh 6 trong $(39)$), bởi vì chúng ta không thể biến hình này thành hình kia nếu không đi vào chiều không gian thứ tư. Các đa lập phương khác biệt với ảnh phản chiếu qua gương của chúng được gọi là có *tính bất đối xứng gương* (*chiral* / thuận nghịch bàn tay), một từ được Huân tước Kelvin đặt ra vào năm 1893 khi ông nghiên cứu các phân tử bất đối xứng gương.

Các đa lập phương đơn giản nhất là các *khối hộp chữ nhật* (*cuboids* — còn được gọi là "hình hộp chữ nhật" ("rectangular parallelepipeds") bởi những người thích những cái tên dài), trông giống như những viên gạch có kích thước $l \times m \times n$. Nhưng mọi thứ trở nên đặc biệt thú vị khi chúng ta xét các hình dạng không phải khối hộp chữ nhật. Piet Hein đã nhận thấy vào năm 1933 rằng bảy hình dạng nhỏ nhất thuộc loại đó, cụ thể là

![Equation (39): The seven Soma pieces](../../assets/vol4b/fig_07_2_2_1_eq39.png)

$$\tag{39}$$

có thể được ghép lại với nhau để tạo thành một hình lập phương $3 \times 3 \times 3$, và ông thích những mảnh ghép này đến mức đã gọi chúng là *Soma*. Hãy lưu ý rằng bốn mảnh đầu tiên về bản chất là phẳng, trong khi ba mảnh còn lại mang bản chất ba chiều cố hữu. Các mảnh xoắn có tính bất đối xứng gương (chiral).


<!-- [Vol. 4B | Book Page 83 | PDF Page 103] -->
<a id="page-83"></a>

Martin Gardner đã viết về những niềm vui của Soma trong *Scientific American* **199**, 3 (Tháng 9 năm 1958), 182–188, và nó nhanh chóng trở nên cực kỳ phổ biến: Hơn hai triệu khối lập phương SOMA® đã được bán ra chỉ tính riêng tại Mỹ, sau khi Parker Brothers bắt đầu đưa ra thị trường một bộ sản phẩm được chế tác tốt cùng với một cuốn sách nhỏ hướng dẫn do Hein viết.

> *Một số lượng tối thiểu các khối có hình dạng đơn giản được sử dụng. . . .*
> *Các thí nghiệm và tính toán đã chỉ ra rằng từ bộ bảy khối này*
> *người ta có thể xây dựng xấp xỉ cùng số lượng các hình hình học*
> *như có thể được xây dựng từ hai mươi bảy hình lập phương rời nhau.*
> — PIET HEIN, *United Kingdom Patent Specification 420,349* (1934)

Tác vụ xếp chặt bảy mảnh này vào một hình lập phương rất dễ được phát biểu dưới dạng một bài toán phủ chính xác, giống hệt như những gì chúng ta đã làm khi xếp chặt các pentomino. Nhưng lần này chúng ta có 24 phép quay 3D của các mảnh cần xem xét, thay vì 8 phép quay 2D và/hoặc phép phản xạ 3D; vì vậy bài tập 324 được sử dụng thay cho bài tập 266 để sinh các tùy chọn của bài toán. Hóa ra là có 688 tùy chọn, liên quan đến 34 mục mà chúng ta có thể gọi là `1`, `2`, $\dots$, `7`, `000`, `001`, $\dots$, `222`. Chẳng hạn, tùy chọn đầu tiên
$$\text{'`1 000 001 010`'} \tag{40}$$
đặc trưng cho một trong 144 cách tiềm năng để đặt mảnh "gấp khúc" 1.

Thuật toán X chỉ cần 407 megamem để tìm tất cả $11{,}520$ lời giải cho bài toán này. Hơn nữa, chúng ta có thể tiết kiệm phần lớn thời gian đó bằng cách tận dụng tính đối xứng: Mỗi lời giải đều có thể được xoay thành một lời giải "chính tắc" (canonical) duy nhất trong đó mảnh "chữ L" 2 không bị xoay; do đó chúng ta có thể giới hạn mảnh đó vào chỉ sáu vị trí đặt, cụ thể là $(\text{`000`}, \text{`010`}, \text{`020`}, \text{`100`})$, $(\text{`001`}, \text{`011`}, \text{`021`}, \text{`101`})$, $\dots$, $(\text{`102`}, \text{`112`}, \text{`122`}, \text{`202`})$ — tất cả đều là các phép dịch chuyển của nhau. Sự hạn chế này loại bỏ $138 = \frac{23}{24} \cdot 144$ tùy chọn, và giờ đây thuật toán tìm ra 480 lời giải chính tắc chỉ trong 20 megamem. (Những lời giải chính tắc này tạo thành 240 cặp ảnh phản chiếu qua gương.)

**Phân tích nhân tử một bài toán phủ chính xác (Factoring an exact cover problem).** Thực tế, chúng ta có thể đơn giản hóa bài toán khối lập phương Soma xa hơn nữa, sao cho tất cả các lời giải của nó thực sự có thể được tìm thấy bằng tay trong một khoảng thời gian hợp lý, bằng cách *phân tích nhân tử* (factoring) bài toán theo một cách khéo léo.

Trước hết hãy nhận xét rằng bất kỳ lời giải nào cho một bài toán phủ chính xác cũng tự động giải quyết vô số bài toán *khác*. Quay trở lại cách phát biểu ban đầu của chúng ta theo một ma trận $m \times n$ là $A = (a_{ij})$, tác vụ đặt ra là tìm tất cả các tập hợp hàng có tổng bằng $1$ ở mọi cột, cụ thể là tìm tất cả các vectơ nhị phân $x_1 \dots x_m$ sao cho $\sum_{i=1}^m x_i a_{ij} = 1$ với $1 \le j \le n$. Do đó nếu chúng ta đặt $b_i = \alpha_1 a_{i1} + \dots + \alpha_n a_{in}$ với $1 \le i \le m$, trong đó $(\alpha_1, \dots, \alpha_n)$ là một bộ $n$ hệ số bất kỳ, thì các vectơ $x_1 \dots x_m$ cũng sẽ thỏa mãn $\sum_{i=1}^m x_i b_i = \alpha_1 + \dots + \alpha_n$. Bằng cách chọn các hệ số $\alpha$ một cách thông minh, chúng ta có thể biết được rất nhiều điều về những khả năng cho $x_1 \dots x_m$.

Chẳng hạn, hãy xét lại ma trận $6 \times 7$ là $A$ trong $(5)$, và đặt $\alpha_1 = \dots = \alpha_7 = 1$. Tổng các phần tử trong mỗi hàng của $A$ hoặc là $2$ hoặc là $3$; như vậy chúng ta cần phải phủ $7$ thứ, bằng cách chôn lấp mỗi lần hoặc là $2$ hoặc là $3$ thứ. Không cần biết thêm bất cứ điều gì về cấu trúc chi tiết của $A$, chúng ta có thể kết luận ngay lập tức rằng chỉ có duy nhất một cách để thu được tổng bằng $7$, cụ thể là bằng cách chọn $2 + 2 + 3$! Hơn nữa, chỉ có các hàng 1 và 5 là có tổng bằng $2$; chúng ta *bắt buộc* phải chọn chúng.

<!-- [Vol. 4B | Book Page 84 | PDF Page 104] -->
<a id="page-84"></a>

Bây giờ đây là một thử thách thú vị hơn: "Hãy phủ 64 ô của một bàn cờ vua bằng 21 tromino thẳng và một monomino." Bài toán này tương ứng với một ma trận lớn có $96 + 64$ hàng và $1 + 64$ cột,
$$\begin{matrix}
\text{\footnotesize\texttt{M}} & \text{\footnotesize\texttt{00}} & \text{\footnotesize\texttt{01}} & \text{\footnotesize\texttt{02}} & \text{\footnotesize\texttt{03}} & \text{\footnotesize\texttt{04}} & \text{\footnotesize\texttt{05}} & \text{\footnotesize\texttt{06}} & \text{\footnotesize\texttt{07}} & \text{\footnotesize\texttt{10}} & \text{\footnotesize\texttt{11}} & \text{\footnotesize\texttt{12}} & \text{\footnotesize\texttt{13}} & \text{\footnotesize\texttt{14}} & \text{\footnotesize\texttt{15}} & \text{\footnotesize\texttt{16}} & \text{\footnotesize\texttt{17}} & \text{\footnotesize\texttt{20}} & \text{\footnotesize\texttt{21}} & \text{\footnotesize\texttt{22}} & \text{\footnotesize\texttt{23}} & \text{\footnotesize\texttt{24}} & & \text{\footnotesize\texttt{74}} & \text{\footnotesize\texttt{75}} & \text{\footnotesize\texttt{76}} & \text{\footnotesize\texttt{77}}
\end{matrix} \\
\left(\begin{matrix}
0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \dots & \cdot & \cdot & \cdot & \cdot \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 1 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
1 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \dots & \cdot & \cdot & \cdot & \cdot \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 1
\end{matrix}\right), \tag{41}$$
trong đó 96 hàng đầu tiên xác định tất cả các cách khả dĩ để đặt một tromino và 64 hàng còn lại xác định các khả năng cho monomino. Cột $ij$ biểu diễn ô $(i, j)$; cột '`M`' có nghĩa là "monomino".

Ba ô $(i, j)$ được phủ bởi một tromino thẳng luôn dẫn tới các giá trị phân biệt của $(i - j) \bmod 3$. Do đó, nếu chúng ta cộng 22 cột của $(41)$ mà tại đó $(i - j) \bmod 3 = 0$, ta thu được $1$ ở mỗi hàng trong 96 hàng đầu tiên, và $0$ hoặc $1$ ở 64 hàng còn lại. Lẽ ra chúng ta phải thu được tổng bằng $22$ trong các hàng được chọn; vì vậy monomino phải đi vào một ô $(i, j)$ có $i \equiv j$ (modulo 3).

Một lập luận tương tự, sử dụng $i + j$ thay vì $i - j$, chỉ ra rằng monomino cũng phải đi vào một ô có $i + j \equiv 1$ (modulo 3). Do đó $i \equiv j \equiv 2$. *Chúng ta đã chứng minh được rằng chỉ có bốn khả năng cho $(i, j)$, cụ thể là $(2, 2)$, $(2, 5)$, $(5, 2)$, $(5, 5)$.* [Golomb đã đưa ra nhận xét này trong bài báo năm 1954 giới thiệu các polyomino của ông, sau khi "tô màu" các ô của bàn cờ bằng ba màu. Khái niệm tổng quát về phân tích nhân tử bao hàm tất cả các lập luận tô màu như vậy như những trường hợp đặc biệt.]

Chứng minh của chúng ta rằng $(38)$ là một vị trí đặt pentomino bất khả thi cũng có thể được xem như một trường hợp của việc phân tích nhân tử. Bài toán phần dư, nếu $(38)$ được chọn, có tổng hoặc bằng $0$ hoặc bằng $5$ trong 27 cột đầu tiên của mỗi hàng còn lại của ma trận đi kèm. Vì vậy chúng ta không thể đạt được tổng bằng 27 từ những hàng đó.

Bây giờ hãy xét một bài toán ba chiều [J. Slothouber và W. Graatsma, *Cubics* (1970), 108–109]: Liệu sáu khối hộp chữ nhật $1 \times 2 \times 2$ có thể được xếp chặt vào một chiếc hộp $3 \times 3 \times 3$ hay không? Đây là bài toán chọn sáu hàng của ma trận $36 \times 27$
$$\begin{matrix}
\text{\tiny\texttt{000}} & \text{\tiny\texttt{001}} & \text{\tiny\texttt{002}} & \text{\tiny\texttt{010}} & \text{\tiny\texttt{011}} & \text{\tiny\texttt{012}} & \text{\tiny\texttt{020}} & \text{\tiny\texttt{021}} & \text{\tiny\texttt{022}} & \text{\tiny\texttt{100}} & \text{\tiny\texttt{101}} & \text{\tiny\texttt{102}} & \text{\tiny\texttt{110}} & \text{\tiny\texttt{111}} & \text{\tiny\texttt{112}} & \text{\tiny\texttt{120}} & \text{\tiny\texttt{121}} & \text{\tiny\texttt{122}} & \text{\tiny\texttt{200}} & \text{\tiny\texttt{201}} & \text{\tiny\texttt{202}} & \text{\tiny\texttt{210}} & \text{\tiny\texttt{211}} & \text{\tiny\texttt{212}} & \text{\tiny\texttt{220}} & \text{\tiny\texttt{221}} & \text{\tiny\texttt{222}}
\end{matrix} \\
\left(\begin{matrix}
1 & 1 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 1 & 1
\end{matrix}\right), \tag{42}$$
sao cho tất cả các tổng cột đều $\le 1$.

<!-- [Vol. 4B | Book Page 85 | PDF Page 105] -->
<a id="page-85"></a>

27 lập phương đơn vị $(i, j, k)$ của một hình lập phương $3 \times 3 \times 3$ rơi vào bốn lớp, tùy thuộc vào việc có bao nhiêu tọa độ của nó nhận giá trị ở giữa là $1$:
$$\begin{aligned}
&\text{Một lập phương đơn vị ở đỉnh không có số $1$ nào.} &\qquad &\bigl(\textstyle\binom{3}{0} 2^3 = 8\text{ trường hợp.}\bigr) \\
&\text{Một lập phương đơn vị ở cạnh có một số $1$.} &\qquad &\bigl(\textstyle\binom{3}{1} 2^2 = 12\text{ trường hợp.}\bigr) \\
&\text{Một lập phương đơn vị ở mặt có hai số $1$.} &\qquad &\bigl(\textstyle\binom{3}{2} 2^1 = 6\text{ trường hợp.}\bigr) \\
&\text{Một lập phương đơn vị ở tâm có ba số $1$.} &\qquad &\bigl(\textstyle\binom{3}{3} 2^0 = 1\text{ trường hợp.}\bigr)
\end{aligned} \tag{43}$$
Mọi phép đối xứng của hình lập phương đều bảo toàn các lớp này.

Hãy tưởng tượng việc đặt bốn cột mới $v, e, f, c$ ở bên phải của $(42)$, biểu diễn số lượng lập phương đơn vị ở đỉnh, cạnh, mặt, và tâm của một vị trí đặt. Khi đó 24 hàng sẽ có $(v, e, f, c) = (1, 2, 1, 0)$, và 12 hàng còn lại sẽ có $(v, e, f, c) = (0, 1, 2, 1)$. Nếu chúng ta chọn $a$ hàng thuộc loại thứ nhất và $b$ hàng thuộc loại thứ hai, phép phân tích nhân tử này cho chúng ta biết rằng chúng ta phải có
$$a \ge 0, \quad b \ge 0, \quad a + b = 6, \quad a \le 8, \quad 2a + b \le 12, \quad a + 2b \le 6, \quad b \le 1. \tag{44}$$
Chừng đó là quá đủ để chứng minh rằng $b = 0$ và $a = 6$, và qua đó tìm ra cách duy nhất về bản chất để xếp chặt sáu khối hộp chữ nhật đó.

(Chúng ta có thể diễn giải lại lập luận này như sau, làm cho nó ấn tượng hơn bằng cách che giấu đi phần đại số mức thấp đã truyền cảm hứng cho nó: "Mỗi khối hộp chữ nhật $1 \times 2 \times 2$ chiếm ít nhất một lập phương đơn vị ở mặt. Vì vậy mỗi khối trong số chúng phải được đặt trên một mặt khác nhau.")

Với những ví dụ này trong tâm trí, giờ đây chúng ta đã sẵn sàng áp dụng phép phân tích nhân tử cho khối lập phương Soma. Các giá trị $(v, e, f, c)$ khả dĩ cho các mảnh từ 1 đến 7 trong $(39)$ là:
$$\begin{aligned}
\text{Mảnh 1:}\ & (0, 1, 1, 1),\, (0, 0, 2, 1),\, (0, 1, 2, 0),\, (0, 2, 1, 0),\, (1, 1, 1, 0),\, (1, 2, 0, 0). \\
\text{Mảnh 2:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 2, 1, 0),\, (2, 2, 0, 0). \\
\text{Mảnh 3:}\ & (0, 0, 3, 1),\, (0, 2, 1, 1),\, (0, 3, 1, 0),\, (2, 1, 1, 0). \\
\text{Mảnh 4:}\ & (0, 1, 2, 1),\, (1, 2, 1, 0). \\
\text{Mảnh 5:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 1, 1, 1),\, (1, 2, 1, 0). \\
\text{Mảnh 6:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 1, 1, 1),\, (1, 2, 1, 0). \\
\text{Mảnh 7:}\ & (0, 2, 1, 1),\, (0, 0, 3, 1),\, (1, 1, 2, 0),\, (1, 3, 0, 0).
\end{aligned} \tag{45}$$
(Thực ra đây là lượng thông tin nhiều hơn rất nhiều so với những gì chúng ta cần, nhưng điều đó cũng chẳng hại gì.)

Chỉ nhìn vào các tổng cho $v$, ta thấy rằng chúng ta phải có
$$(0 \text{ hoặc } 1) + (0, 1, \text{ hoặc } 2) + (0 \text{ hoặc } 2) + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) \;=\; 8;$$
và cách *duy nhất* để đạt được điều này là thông qua
$$(0 \text{ hoặc } 1) + (1 \text{ hoặc } 2) + 2 + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) + (0 \text{ hoặc } 1) \;=\; 8,$$
qua đó loại bỏ được một số tùy chọn cho các mảnh 2 và 3. Chính xác hơn, *mảnh 2 phải chạm vào ít nhất một đỉnh; mảnh 3 phải được đặt dọc theo một cạnh.*

Nhìn tiếp vào các tổng cho $v + f$, tức là các lập phương đơn vị "màu đen" nếu chúng ta tô màu chúng xen kẽ đen và trắng với màu đen ở các góc, chúng ta cũng phải có
$$(1 \text{ hoặc } 2) + 2 + 3 + 2 + 2 + 2 + (1 \text{ hoặc } 3) \;=\; 14;$$

<!-- [Vol. 4B | Book Page 86 | PDF Page 106] -->
<a id="page-86"></a>

và cách duy nhất để đạt được điều này là với hai ô từ mảnh 1 và một ô từ mảnh 7: *Mảnh 1 phải chiếm hai lập phương đơn vị màu đen, và mảnh 7 chỉ được chiếm đúng một.*

Do đó chúng ta đã loại bỏ được 200 trong số 688 tùy chọn trong danh sách bắt đầu bằng $(40)$. Và chúng ta cũng biết rằng có đúng năm trong số các mảnh 1, 2, 4, 5, 6, 7 chiếm nhiều đỉnh góc nhất có thể xét theo từng mảnh riêng lẻ. Thông tin bổ sung này có thể được mã hóa bằng cách đưa vào 13 mục sơ cấp mới
$$\text{`*`},\;\; \text{`1+`},\;\; \text{`1-`},\;\; \text{`2+`},\;\; \text{`2-`},\;\; \text{`4+`},\;\; \text{`4-`},\;\; \text{`5+`},\;\; \text{`5-`},\;\; \text{`6+`},\;\; \text{`6-`},\;\; \text{`7+`},\;\; \text{`7-`} \tag{46}$$
và sáu tùy chọn mới
$$\begin{gathered}
\text{'`* 1+ 2- 4- 5- 6- 7-`'} \\
\text{'`* 1- 2+ 4- 5- 6- 7-`'} \\
\text{'`* 1- 2- 4+ 5- 6- 7-`'} \\
\text{'`* 1- 2- 4- 5+ 6- 7-`'} \\
\text{'`* 1- 2- 4- 5- 6+ 7-`'} \\
\text{'`* 1- 2- 4- 5- 6- 7+`'}
\end{gathered} \tag{47}$$
và bằng cách nối thêm $p\text{`+`}$ hoặc $p\text{`-`}$ vào mỗi tùy chọn của mảnh $p$ mà tương ứng có hoặc không chạm vào nhiều góc nhất. Chẳng hạn, tập hợp mới gồm $6 + 488$ tùy chọn này cho bài toán khối lập phương Soma bao gồm các cách điển hình sau đây để đặt các mảnh khác nhau:
$$\begin{aligned}
&\text{'`1 000 001 011 1+`'} \\
&\text{'`1 001 011 101 1-`'} \\
&\text{'`2 000 001 002 010 2+`'} \\
&\text{'`2 000 001 011 021 2-`'} \\
&\text{'`3 000 001 002 011`'} \\
&\text{'`4 000 001 011 012 4+`'} \\
&\text{'`4 001 011 111 121 4-`'} \\
&\text{'`5 000 001 010 110 5+`'} \\
&\text{'`5 001 010 011 101 5-`'} \\
&\text{'`6 000 001 010 101 6+`'} \\
&\text{'`6 001 010 011 110 6-`'} \\
&\text{'`7 000 001 010 100 7+`'} \\
&\text{'`7 001 010 011 111 7-`'}
\end{aligned}$$
Giống như trước, Thuật toán X tìm thấy $11{,}520$ lời giải; nhưng giờ đây nó chỉ cần 108 megamem để làm điều đó. Mỗi tùy chọn mới đều được sử dụng trong ít nhất 21 lời giải, do đó chúng ta đã loại bỏ hết toàn bộ "phần mỡ thừa" trong tập hợp ban đầu. [Phân tích giàu tính sư phạm này về Soma là của M. J. T. Guy, R. K. Guy, và J. H. Conway vào năm 1961. Xem Berlekamp, Conway, và Guy, *Winning Ways*, ấn bản thứ hai (2004), 845–847.]

Để giảm số lượng lời giải bằng cách sử dụng tính đối xứng, chúng ta có thể ép mảnh 3 chiếm các ô $\{\text{`000`}, \text{`001`}, \text{`002`}, \text{`011`}\}$ (qua đó tiết kiệm được một thừa số 24), và chúng ta có thể loại bỏ tất cả các tùy chọn cho mảnh 7 mà sử dụng một ô $ijk$ có $k = 2$ (tiết kiệm thêm một thừa số 2 nữa). Từ 455 tùy chọn còn lại, Thuật toán X chỉ cần 2 megamem để sinh tất cả 240 lời giải phân biệt về bản chất.

Bảy mảnh Soma có tính linh hoạt đáng kinh ngạc, và các đa lập phương kích thước nhỏ khác cũng vậy. Các bài tập 324–350 khám phá một số tính chất đáng chú ý của chúng, cùng với các tài liệu tham khảo lịch sử.

<!-- [Vol. 4B | Book Page 87 | PDF Page 107] -->
<a id="page-87"></a>

**Phủ có kiểm soát màu (Color-controlled covering).** *Hãy nghỉ giải lao một chút!* Trước khi đọc tiếp, xin hãy dành một hoặc hai phút giải câu đố "tìm từ" ("word search") trong Hình 71. Những câu đố tương đối không cần động não nhiều như câu đố này mang lại một cách thư giãn nhẹ nhàng để mài sắc kỹ năng nhận diện từ của bạn. Nó có thể được giải dễ dàng — chẳng hạn, bằng cách thực hiện tám lượt quét qua mảng — và lời giải có thể được tìm thấy trong Hình 72 ở trang kế tiếp.

**Hình 71.** Hãy tìm các nhà toán học\*:

Hãy khoanh hình bầu dục quanh những cái tên sau đây tại nơi chúng xuất hiện trong mảng $15 \times 15$ được hiển thị ở đây, đọc theo chiều xuôi hoặc ngược hoặc hướng lên hoặc hướng xuống, hoặc theo đường chéo theo bất kỳ hướng nào. Sau khi bạn đã hoàn thành, các chữ cái còn sót lại sẽ tạo thành một thông điệp ẩn. (Lời giải xuất hiện ở trang kế tiếp.)

```text
ABEL       HENSEL     MELLIN
BERTRAND   HERMITE    MINKOWSKI
BOREL      HILBERT    NETTO
CANTOR     HURWITZ    PERRON
CATALAN    JENSEN     RUNGE
FROBENIUS  KIRCHHOFF  STERN
GLAISHER   KNOPP      STIELTJES
GRAM       LANDAU     SYLVESTER
HADAMARD   MARKOFF    WEIERSTRASS
```

![Fig. 71. Find the mathematicians](../../assets/vol4b/fig_07_2_2_1_fig71.png)

Mục tiêu của chúng ta trong mục này không phải là thảo luận cách *giải* những câu đố như vậy; thay vào đó, chúng ta sẽ xem xét cách *tạo ra* chúng. Hoàn toàn không dễ dàng gì để xếp chặt 27 cái tên đó vào trong chiếc hộp sao cho 184 ký tự của chúng chỉ chiếm 135 ô, với tám hướng được trộn lẫn hài hòa. Làm thế nào có thể thực hiện điều đó với hiệu quả hợp lý?

Vì mục đích này, chúng ta sẽ mở rộng ý tưởng phủ chính xác bằng cách đưa vào các *mã màu* (color codes). Hãy tưởng tượng rằng mỗi ô $ij$ của mảng sẽ được "tô màu" bằng một trong các chữ cái $\{\text{`A`}, \dots, \text{`Z`}\}$. Khi đó tác vụ tạo ra một câu đố như vậy về bản chất là chọn từ một tập hợp khổng lồ các tùy chọn
$$\begin{aligned}
&\text{'`ABEL 00:A 01:B 02:E 03:L`'} \\
&\text{'`ABEL 00:A 10:B 20:E 30:L`'} \\
&\text{'`ABEL 00:A 11:B 22:E 33:L`'} \\
&\text{'`ABEL 00:L 01:E 02:B 03:A`'} \\
&\quad \cdot \quad \cdot \quad \cdot \quad \cdot \quad \cdot \quad \cdot \\
&\text{'`WEIERSTRASS e4:S e5:S e6:A e7:R e8:T e9:S ea:R eb:E ec:I ed:E ee:W`'}
\end{aligned} \tag{48}$$
sao cho các điều kiện sau đây được thỏa mãn:
- i) Phải chọn đúng một tùy chọn cho mỗi tên trong số 27 tên của các nhà toán học.
- ii) Các tùy chọn được chọn phải gán màu nhất quán cho mỗi ô trong số $15 \times 15$ ô $ij$.

---
\* Tạp chí *Acta Mathematica* đã kỷ niệm sinh nhật lần thứ 31 (lưu ý bản gốc tiếng Anh ghi 21st birthday cho năm 1882–1913) của mình bằng cách xuất bản một ấn phẩm đặc biệt *Table Générale des Tomes 1–35*, do Marcel Riesz biên tập (Uppsala: 1913), 179 trang. Nó chứa một danh sách đầy đủ tất cả các bài báo đã được xuất bản cho đến thời điểm đó trên tạp chí ấy, cùng với chân dung và tiểu sử tóm tắt của tất cả các tác giả. 27 nhà toán học được nhắc đến trong Hình 71 là những người sau đó đã được nhắc đến trong các Tập 1, 2, hoặc 3 của bộ *The Art of Computer Programming* — ngoại trừ những người như `MITTAG-LEFFLER` hay `POINCARÉ`, mà tên của họ có chứa các ký tự đặc biệt.

<!-- [Vol. 4B | Book Page 88 | PDF Page 108] -->
<a id="page-88"></a>

**Hình 72.** Lời giải cho câu đố tìm các nhà toán học ẩn giấu (Hình 71). Hãy lưu ý rằng chữ cái trung tâm `R` thực sự tham gia vào sáu cái tên khác nhau:
```text
BERTRAND
GLAISHER
HERMITE
HILBERT
KIRCHHOFF
WEIERSTRASS
```
Chữ `T` ở bên trái nó tham gia vào năm cái tên.

Dưới đây là nội dung mà các chữ cái còn sót lại nói lên:
> Những tác giả của các bài báo thời kỳ đầu trên tạp chí *Acta Mathematica* này đã được trích dẫn nhiều năm sau đó trong *The Art of Computer Programming*.

![Fig. 72. Solution to the puzzle of the hidden mathematicians](../../assets/vol4b/fig_07_2_2_1_fig72.png)

Cũng có những ràng buộc không chính thức: Người ta mong muốn có nhiều chữ cái dùng chung giữa các tên, và đan xen các hướng khác nhau, để câu đố có thật nhiều sự đa dạng và có lẽ cả một vài điều bất ngờ. Nhưng các điều kiện (i) và (ii) là những tiêu chuẩn quan trọng để máy tính xem xét; các yếu tố phụ trợ không chính thức được xử lý tốt nhất một cách tương tác, với sự hướng dẫn của con người.

Hãy lưu ý rằng các ràng buộc màu (ii) khác biệt đáng kể so với các ràng buộc tên (i). Nhiều tùy chọn *phân biệt* được phép chỉ định màu của *cùng* một ô, miễn là những chỉ định đó không xung đột với nhau.

Do đó chúng ta hãy định nghĩa một bài toán mới, *phủ chính xác có màu* (*exact covering with colors*), hay viết tắt là XCC. Giống như trước, chúng ta được cho một tập hợp các mục, trong đó có $N_1$ mục là sơ cấp và $N - N_1$ mục là thứ cấp. Chúng ta cũng được cho một họ gồm $M$ tùy chọn, mỗi tùy chọn bao gồm ít nhất một mục sơ cấp. Quy tắc mới là một *màu* được gán cho các mục thứ cấp của mỗi tùy chọn. Tác vụ mới là tìm tất cả các cách chọn tùy chọn sao cho
- i) mỗi mục sơ cấp xuất hiện đúng một lần; và
- ii) mỗi mục thứ cấp được gán nhiều nhất một màu.

Các mục sơ cấp là bắt buộc; các mục thứ cấp là tự chọn.

Các phép gán màu được ký hiệu bằng một dấu hai chấm; chẳng hạn, '`00:A`' trong $(48)$ có nghĩa là màu `A` được gán cho mục thứ cấp `00`. Khi một mục thứ cấp của một tùy chọn *không* được theo sau bởi một dấu hai chấm, nó được ngầm gán một màu *duy nhất*, không khớp với màu của bất kỳ tùy chọn nào khác. Do đó các bài toán phủ chính xác thông thường mà chúng ta đã nghiên cứu cho đến nay, trong đó các mục thứ cấp không nhận màu một cách tường minh nhưng không thể được chọn trong nhiều hơn một tùy chọn, chỉ là những trường hợp đặc biệt của bài toán XCC, mặc dù không có điều gì về màu sắc từng được nhắc tới.

Một sự đa dạng khổng lồ các bài toán tổ hợp có thể được biểu diễn dễ dàng trong khuôn khổ XCC. Và có một tin tốt lành: Kỹ thuật các liên kết nhảy múa hoạt động tuyệt đẹp với những bài toán như vậy! Quả thực, chúng ta sẽ thấy rằng bài toán tổng quát hơn đáng kể này có thể được giải quyết chỉ với một vài mở rộng nhỏ đối với Thuật toán X.

Các nút của Thuật toán X chỉ có ba trường: `TOP`, `ULINK`, và `DLINK`. Giờ đây chúng ta thêm vào một trường thứ tư, `COLOR`; trường này được đặt bằng giá trị dương $c$ khi

<!-- [Vol. 4B | Book Page 89 | PDF Page 109] -->
<a id="page-89"></a>

nút đó biểu diễn một mục đã được gán tường minh màu $c$. Hãy xét, chẳng hạn, bài toán đồ chơi sau đây với ba mục sơ cấp $\{\text{`p`}, \text{`q`}, \text{`r`}\}$ và hai mục thứ cấp $\{\text{`x`}, \text{`y`}\}$, trong đó các tùy chọn là
$$\begin{aligned}
&\text{'`p  q  x  y:A`' ;} \\
&\text{'`p  r  x:A  y`' ;} \\
&\text{'`p  x:B`' ;} \\
&\text{'`q  x:A`' ;} \\
&\text{'`r  y:B`' .}
\end{aligned} \tag{49}$$
Bảng 2 cho thấy cách nó sẽ được biểu diễn trong bộ nhớ, mở rộng các quy ước của Bảng 1. Hãy lưu ý rằng $\text{COLOR} = 0$ khi không có màu nào được chỉ định. Các trường `COLOR` của các nút đầu danh sách (các nút 1–5 trong ví dụ này) không cần phải được khởi tạo bởi vì chúng không bao giờ được kiểm tra ngoại trừ trong các bản in kết quả (xem lời giải của bài tập 12). Các trường `COLOR` của các nút ngăn cách (các nút 6, 11, 16, 19, 22, 25) là không quan trọng, ngoại trừ việc chúng phải không âm.

**Bảng 2**
NỘI DUNG BAN ĐẦU CỦA BỘ NHỚ TƯƠNG ỨNG VỚI $(49)$

| | | | | | | | |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $i$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{NAME}(i)$: | — | `p` | `q` | `r` | `x` | `y` | — |
| $\text{LLINK}(i)$: | 3 | 0 | 1 | 2 | 6 | 4 | 5 |
| $\text{RLINK}(i)$: | 1 | 2 | 3 | 0 | 5 | 6 | 4 |
| $x$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{LEN}(x), \text{TOP}(x)$: | — | 3 | 2 | 2 | 4 | 3 | 0 |
| $\text{ULINK}(x)$: | — | 17 | 20 | 23 | 21 | 24 | — |
| $\text{DLINK}(x)$: | — | 7 | 8 | 13 | 9 | 10 | 10 |
| $\text{COLOR}(x)$: | — | — | — | — | — | — | 0 |
| $x$: | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| $\text{TOP}(x)$: | 1 | 2 | 4 | 5 | $-1$ | 1 | 3 |
| $\text{ULINK}(x)$: | 1 | 2 | 4 | 5 | 7 | 7 | 3 |
| $\text{DLINK}(x)$: | 12 | 20 | 14 | 15 | 15 | 17 | 23 |
| $\text{COLOR}(x)$: | 0 | 0 | 0 | `A` | 0 | 0 | 0 |
| $x$: | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| $\text{TOP}(x)$: | 4 | 5 | $-2$ | 1 | 4 | $-3$ | 2 |
| $\text{ULINK}(x)$: | 9 | 10 | 12 | 12 | 14 | 17 | 8 |
| $\text{DLINK}(x)$: | 18 | 24 | 18 | 1 | 21 | 21 | 2 |
| $\text{COLOR}(x)$: | `A` | 0 | 0 | 0 | `B` | 0 | 0 |
| $x$: | 21 | 22 | 23 | 24 | 25 | | |
| $\text{TOP}(x)$: | 4 | $-4$ | 3 | 5 | $-5$ | | |
| $\text{ULINK}(x)$: | 18 | 20 | 13 | 15 | 23 | | |
| $\text{DLINK}(x)$: | 4 | 24 | 3 | 5 | — | | |
| $\text{COLOR}(x)$: | `A` | 0 | 0 | `B` | 0 | | |

Dễ thấy cách các trường `COLOR` này có thể được sử dụng để đạt được hiệu ứng mong muốn: Khi một tùy chọn được chọn, chúng ta "thanh lọc" ("purify") bất kỳ mục thứ cấp nào mà nó nêu tên, bằng cách loại bỏ một cách hiệu quả tất cả các tùy chọn có màu xung đột. Một điểm hơi tinh tế nảy sinh, bởi vì chúng ta không muốn lãng phí thời gian thanh lọc một danh sách vốn đã được sàng lọc rồi. Mẹo ở đây là đặt $\text{COLOR}(x) \leftarrow -1$ ở mọi nút $x$ đã được biết là có màu đúng, ngoại trừ ở những nút đã bị ẩn đi rồi.

Như vậy chúng ta muốn nâng cấp các phép toán ban đầu $\text{cover}(i)$ và $\text{hide}(p)$ trong $(12)$ và $(13)$, cũng như các phép toán đối ứng của chúng là $\text{uncover}(i)$ và $\text{unhide}(p)$ trong $(14)$ và $(15)$,

<!-- [Vol. 4B | Book Page 90 | PDF Page 110] -->
<a id="page-90"></a>

để kết hợp các kiểm soát màu. Những thay đổi này rất đơn giản:
$$\begin{aligned}
&\text{$\text{cover}'(i)$ giống như $\text{cover}(i)$, nhưng nó gọi $\text{hide}'(p)$ thay vì $\text{hide}(p)$;} \tag{50} \\
&\text{$\text{hide}'(p)$ giống như $\text{hide}(p)$, nhưng nó bỏ qua nút $q$ khi $\text{COLOR}(q) < 0$;} \tag{51} \\
&\text{$\text{uncover}'(i)$ giống như $\text{uncover}(i)$, nhưng nó gọi $\text{unhide}'(p)$ thay vì $\text{unhide}(p)$;} \tag{52} \\
&\text{$\text{unhide}'(p)$ giống như $\text{unhide}(p)$, nhưng nó bỏ qua nút $q$ khi $\text{COLOR}(q) < 0$.} \tag{53}
\end{aligned}$$
Thuật toán đầy màu sắc của chúng ta cũng đưa vào hai phép toán mới và các phép toán ngược của chúng:
$$\text{commit}(p, j) = \left\{\begin{aligned}
&\text{Nếu $\text{COLOR}(p) = 0$, thực hiện $\text{cover}'(j)$;} \\
&\text{nếu $\text{COLOR}(p) > 0$, thực hiện $\text{purify}(p)$.}
\end{aligned}\right. \tag{54}$$

$$\text{purify}(p) = \left\{\begin{aligned}
&\text{Đặt $c \leftarrow \text{COLOR}(p)$, $i \leftarrow \text{TOP}(p)$, $\text{COLOR}(i) \leftarrow c$, $q \leftarrow \text{DLINK}(i)$.} \\
&\text{Trong khi $q \ne i$, thực hiện các bước sau và đặt $q \leftarrow \text{DLINK}(q)$:} \\
&\quad \text{nếu $\text{COLOR}(q) = c$, đặt $\text{COLOR}(q) \leftarrow -1$;} \\
&\quad \text{ngược lại thực hiện $\text{hide}'(q)$.}
\end{aligned}\right. \tag{55}$$

$$\text{uncommit}(p, j) = \left\{\begin{aligned}
&\text{Nếu $\text{COLOR}(p) = 0$, thực hiện $\text{uncover}'(j)$;} \\
&\text{nếu $\text{COLOR}(p) > 0$, thực hiện $\text{unpurify}(p)$.}
\end{aligned}\right. \tag{56}$$

$$\text{unpurify}(p) = \left\{\begin{aligned}
&\text{Đặt $c \leftarrow \text{COLOR}(p)$, $i \leftarrow \text{TOP}(p)$, $q \leftarrow \text{ULINK}(i)$.} \\
&\text{Trong khi $q \ne i$, thực hiện các bước sau và đặt $q \leftarrow \text{ULINK}(q)$:} \\
&\quad \text{nếu $\text{COLOR}(q) < 0$, đặt $\text{COLOR}(q) \leftarrow c$;} \\
&\quad \text{ngược lại thực hiện $\text{unhide}'(q)$.}
\end{aligned}\right. \tag{57}$$
Ngoài ra thì Thuật toán C gần như giống hệt từng từ với Thuật toán X.

**Thuật toán C** (*Phủ chính xác có màu*). Thuật toán này thăm tất cả các lời giải cho một bài toán XCC cho trước, sử dụng cùng các quy ước như Thuật toán X.

- **C1.** [Khởi tạo.] Thiết lập bài toán trong bộ nhớ, như trong Bảng 2. (Xem bài tập 8.) Đồng thời đặt $N$ bằng số lượng các mục, $Z$ bằng địa chỉ nút ngăn cách cuối cùng, và $l \leftarrow 0$.
- **C2.** [Đi vào mức $l$.] Nếu $\text{RLINK}(0) = 0$ (do đó tất cả các mục đều đã được phủ), hãy thăm lời giải được xác định bởi $x_0 x_1 \dots x_{l-1}$ và chuyển sang C8. (Xem bài tập 13.)
- **C3.** [Chọn $i$.] Tại thời điểm này các mục $i_1, \dots, i_t$ vẫn cần được phủ, trong đó $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Hãy chọn một mục trong số chúng, và gọi nó là $i$. (Heuristic MRV của bài tập 9 thường hoạt động tốt trong thực tế.)
- **C4.** [Phủ $i$.] Phủ mục $i$ bằng cách sử dụng $(50)$, và đặt $x_l \leftarrow \text{DLINK}(i)$.
- **C5.** [Thử $x_l$.] Nếu $x_l = i$, chuyển sang C7 (chúng ta đã thử tất cả các tùy chọn cho $i$). Ngược lại đặt $p \leftarrow x_l + 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{ULINK}(p)$; ngược lại thực hiện $\text{commit}(p, j)$ và đặt $p \leftarrow p + 1$. (Bước này cam kết (commits) các mục $\ne i$ trong tùy chọn có chứa $x_l$.) Đặt $l \leftarrow l + 1$ và quay lại C2.
- **C6.** [Thử lại.] Đặt $p \leftarrow x_l - 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{DLINK}(p)$; ngược lại thực hiện $\text{uncommit}(p, j)$ và đặt $p \leftarrow p - 1$. (Bước này hủy cam kết (uncommits) các mục $\ne i$ trong tùy chọn có chứa $x_l$, sử dụng thứ tự đảo ngược.) Đặt $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, và quay lại C5.
- **C7.** [Quay lui.] Bỏ phủ mục $i$ bằng cách sử dụng $(52)$.
- **C8.** [Rời khỏi mức $l$.] Kết thúc nếu $l = 0$. Ngược lại đặt $l \leftarrow l - 1$ và chuyển sang C6. $\blacksquare$

<!-- [Vol. 4B | Book Page 91 | PDF Page 111] -->
<a id="page-91"></a>

Thuật toán C áp dụng trực tiếp cho một số bài toán mà chúng ta đã thảo luận trong các mục trước. Chẳng hạn, nó dễ dàng sinh các hình chữ nhật từ (word rectangles), cũng như những mẫu từ hấp dẫn có cấu trúc tinh vi hơn (xem các bài tập 87–93). Chúng ta có thể sử dụng nó để tìm tất cả các chu trình de Bruijn, và các đối ứng hai chiều của chúng (xem các bài tập 94–97). Tính tổng quát tăng thêm của các tùy chọn phủ chính xác cũng mời gọi chúng ta áp đặt thêm những ràng buộc bổ sung cho các ứng dụng đặc biệt. Hơn nữa, Thuật toán C tạo điều kiện thuận lợi cho các thử nghiệm với những viên gạch tetrad mà chúng ta đã nghiên cứu trong Mục 2.3.4.3 (xem các bài tập 120 và 121).

Nhà tổ hợp học vĩ đại P. A. MacMahon đã giới thiệu một số họ mẫu hình học đầy màu sắc từng tiếp tục mê hoặc ông trong suốt cuộc đời mình. Chẳng hạn, trong Bằng sáng chế Vương quốc Anh số 3927 năm 1892, viết chung với J. R. J. Jocelyn, ông đã xem xét 24 hình tam giác khác nhau có thể được tạo ra với bốn màu trên các cạnh của chúng,

![Equation (58): MacMahon's 24 four-colored triangles](../../assets/vol4b/fig_07_2_2_1_eq58.png)

$$\tag{58}$$

và chỉ ra hai cách mà chúng có thể được sắp xếp để tạo thành một hình lục giác với các màu khớp nhau tại các cạnh kề nhau và với các màu đồng nhất trên đường biên ngoài:

![Equation (59): Two hexagon arrangements of MacMahon's triangles](../../assets/vol4b/fig_07_2_2_1_eq59.png)

$$\tag{59}$$

(Hãy lưu ý rằng các cặp bất đối xứng gương (chiral pairs), giống như tam giác thứ 5 và thứ 6 trong $(58)$, được xem là phân biệt; các viên gạch của MacMahon có thể xoay được, nhưng không thể "lật úp" được.)

> *Bốn màu thích hợp là đen, trắng, đỏ, và xanh lam,*
> *bởi vì chúng dễ dàng phân biệt được vào ban đêm.*
> — P. A. MACMAHON, *New Mathematical Pastimes* (1921)

Hãy giả sử rằng đường biên được yêu cầu phải hoàn toàn màu trắng, như trong mẫu $(59\text{b})$. Có hàng triệu cách để thỏa mãn điều kiện này; nhưng mỗi lời giải thực sự phân biệt đều được đếm 72 lần, bởi vì hình lục giác có 12 phép đối xứng dưới phép quay và phép phản xạ, và bởi vì ba màu khác màu trắng có thể được hoán vị theo $3! = 6$ cách. Chúng ta có thể loại bỏ các phép đối xứng của hình lục giác bằng cách cố định vị trí của hình tam giác toàn màu trắng (xem bài tập 119). Và các phép đối xứng màu có thể được loại bỏ bằng cách sử dụng một mở rộng thú vị của Thuật toán C, giúp giảm số lượng lời giải đi một thừa số $d!$ khi các tùy chọn có tính đối xứng đối với $d$ màu (xem bài tập 122). Bằng cách này, tất cả các lời giải — bạn có đoán được là bao nhiêu không? — thực sự có thể được tìm thấy chỉ với $5.2\text{ G}\mu$ tính toán (xem bài tập 126).

MacMahon đã tiếp tục nghiên cứu nhiều bài toán ghép khớp khác với những hình tam giác này, cũng như với các bộ gạch tương tự dựa trên hình vuông, hình lục giác, và các hình dạng khác. Ông cũng xem xét các cách sắp xếp ba chiều của những hình lập phương được tô màu, vốn được yêu cầu phải khớp màu tại nơi chúng tiếp xúc nhau. Các bài tập 127–148 được dành cho một số câu hỏi đầy lôi cuốn đã nảy sinh từ công trình này.

<!-- [Vol. 4B | Book Page 92 | PDF Page 112] -->
<a id="page-92"></a>

**Đưa vào số bội (Introducing multiplicity).** Qua vô số ví dụ, giờ đây chúng ta đã thấy rằng Thuật toán C — vốn mở rộng Thuật toán X và giải quyết các bài toán XCC tùy ý — có tính linh hoạt vô cùng lớn. Thực tế, theo một nghĩa nào đó thì *mọi* bài toán thỏa mãn ràng buộc đều là một trường hợp đặc biệt của bài toán XCC (xem bài tập 100).

Nhưng chúng ta có thể mở rộng Thuật toán C xa hơn nữa, một lần nữa mà không cần những thay đổi lớn lao, sao cho nó vượt xa khỏi khái niệm phủ chính xác ban đầu. Chẳng hạn, hãy xét "câu đố chim đa đa" ("partridge puzzle", 1981) của Robert Wainwright, được truyền cảm hứng từ sự thật nổi tiếng là tổng của $n$ lập phương đầu tiên là một số chính phương:
$$1^3 + 2^3 + \dots + n^3 \;=\; N^2, \quad \text{trong đó $N = 1 + 2 + \dots + n$.} \tag{60}$$
Wainwright tự hỏi liệu hệ thức này có thể được kiểm chứng bằng hình học hay không, bằng cách lấy một hình vuông kích thước $1 \times 1$, hai hình vuông kích thước $2 \times 2$, $\dots$, $n$ hình vuông kích thước $n \times n$, và xếp chặt tất cả chúng vào một hình vuông lớn kích thước $N \times N$. (Chúng ta biết từ bài tập 1.2.1–8 rằng $4k$ hình vuông của mỗi kích thước $k \times k$ có thể được xếp chặt vào một hình vuông $2N \times 2N$. Nhưng Wainwright hy vọng vào một sự chứng thực trực tiếp hơn cho $(60)$.) Ông đã chứng minh tác vụ này là bất khả thi với $2 \le n \le 5$, nhưng lại tìm thấy một cách xếp chặt hoàn hảo khi $n = 12$; vì vậy ông đã nghĩ đến bài hát 12 ngày Giáng sinh (12 days of Christmas, với món quà "a partridge in a pear tree"), và đặt tên cho câu đố của mình theo đó (xem bài tập 154).

Câu đố chim đa đa này dễ dàng được biểu diễn theo các tùy chọn liên quan đến $n$ mục $\#k$ với $1 \le k \le n$, cũng như $N^2$ mục $ij$ với $0 \le i, j < N$. Tương tự như những gì chúng ta đã làm với các pentomino trong $(37)$, các tùy chọn là
$$\text{'$\#k\;\; ij\;\; i(j{+}1)\;\; \dots\;\; i(j{+}k{-}1)\;\; (i{+}1)j\;\; (i{+}1)(j{+}1)\;\; \dots\;\; (i{+}k{-}1)(j{+}k{-}1)$'} \tag{61}$$
với $1 \le k \le n$ và $0 \le i, j \le N - k$. (Có đúng $(N + 1 - k)^2$ tùy chọn liên quan đến $\#k$, và mỗi tùy chọn trong số chúng nêu tên $1 + k^2$ mục.) Chẳng hạn, các tùy chọn khi $n = 2$ là
$$\begin{gathered}
\text{'$\#1\ 00$'}, \text{'$\#1\ 01$'}, \text{'$\#1\ 02$'}, \text{'$\#1\ 10$'}, \text{'$\#1\ 11$'}, \text{'$\#1\ 12$'}, \text{'$\#1\ 20$'}, \text{'$\#1\ 21$'}, \text{'$\#1\ 22$'}, \\
\text{'$\#2\ 00\ 01\ 10\ 11$'}, \text{'$\#2\ 01\ 02\ 11\ 12$'}, \text{'$\#2\ 10\ 11\ 20\ 21$'}, \text{'$\#2\ 11\ 12\ 21\ 22$'}.
\end{gathered}$$
Giống như trước, chúng ta muốn phủ mỗi ô trong số $N^2$ ô $ij$ đúng một lần. Nhưng có một điểm khác biệt: Giờ đây chúng ta muốn phủ mục sơ cấp $\#k$ đúng $k$ lần, chứ không phải chỉ một lần.

Đó là một sự khác biệt khá lớn. Nhưng trong Thuật toán M dưới đây, chúng ta sẽ thấy rằng cách tiếp cận các liên kết nhảy múa có thể xử lý được điều đó. Chẳng hạn, thuật toán đó có thể chỉ ra rằng câu đố chim đa đa không có cách xếp chặt hoàn hảo nào cho $n = 6$ hoặc $n = 7$; nhưng nó lại tìm thấy hàng ngàn lời giải đáng kinh ngạc khi $n = 8$, chẳng hạn như

![Equation (62): Two solutions to the partridge puzzle for n = 8](../../assets/vol4b/fig_07_2_2_1_eq62.png)

$$\tag{62}$$

<!-- [Vol. 4B | Book Page 93 | PDF Page 113] -->
<a id="page-93"></a>

Khi chúng ta định nghĩa lần đầu tiên các bài toán phủ chính xác, ở gần đầu mục này, chúng ta đã xét các ma trận $M \times N$ gồm các số $0$ và $1$, chẳng hạn như $(5)$. Theo ngôn ngữ ma trận, tác vụ đặt ra là tìm tất cả các tập hợp con của các hàng có tổng bằng $1\,1\dots 1$. Thuật toán M sẽ làm được nhiều hơn thế rất nhiều: Nó sẽ tìm tất cả các tập hợp con của các hàng có tổng bằng $v_1 v_2 \dots v_N$, trong đó $v_1 v_2 \dots v_N$ là một vectơ số bội mong muốn *bất kỳ*.

Thực tế, Thuật toán M sẽ còn tiến xa hơn nữa, bằng cách cho phép các *khoảng* (intervals) $[u_j \mathinner{\ldotp\ldotp} v_j]$ được quy định cho mỗi số bội. Nó sẽ thực sự giải quyết *bài toán MCC* tổng quát, "phủ bội có màu" ("multiple covering with colors"), được định nghĩa như sau: Có $N$ mục, trong đó có $N_1$ mục là sơ cấp và $N - N_1$ mục là thứ cấp. Mỗi mục sơ cấp $j$ với $1 \le j \le N_1$ được gán một khoảng $[u_j \mathinner{\ldotp\ldotp} v_j]$ gồm các giá trị được phép, trong đó $0 \le u_j \le v_j$ và $v_j > 0$. Cũng có $M$ tùy chọn, mỗi tùy chọn bao gồm ít nhất một mục sơ cấp. Một màu được gán cho các mục thứ cấp của mỗi tùy chọn; một màu "trống" được hiểu là biểu diễn một màu duy nhất không xuất hiện ở bất kỳ nơi nào khác. Tác vụ đặt ra là tìm tất cả các tập hợp con của các tùy chọn sao cho
- i) mỗi mục sơ cấp $j$ xuất hiện ít nhất $u_j$ lần và nhiều nhất $v_j$ lần;
- ii) mỗi mục thứ cấp được gán nhiều nhất một màu.

Như vậy mọi bài toán XCC đều là trường hợp đặc biệt $u_j = v_j = 1$ của một bài toán MCC.

Quả thực, bài toán MCC *cực kỳ* tổng quát! Chẳng hạn, trường hợp đặc biệt $u_j = 1$ và $v_j = M$ của nó, không có các mục thứ cấp, chính là *bài toán phủ* (cover problem) không-nhất-thiết-chính-xác cổ điển, trong đó chúng ta chỉ đơn giản yêu cầu mỗi mục xuất hiện trong *ít nhất* một tùy chọn. Mục 7.2.2.6 sẽ được dành trọn vẹn cho bài toán phủ.

Hãy giới hạn sự chú ý của chúng ta ở đây vào một vài ví dụ nữa của bài toán MCC, để chuẩn bị cho Thuật toán M. Trước hết, chúng ta có thể giải quyết một phiên bản tinh chỉnh của câu đố chim đa đa của Wainwright: "Hãy xếp chặt nhiều nhất $k$ hình vuông kích thước $k \times k$, với $1 \le k \le n$, vào một hình vuông $N \times N$, không chồng lấp lên nhau, sao cho càng nhiều ô càng tốt trong số $N^2$ ô được phủ." (Giống như trước, $N = 1 + 2 + \dots + n$.) Chúng ta biết từ $(62)$ rằng toàn bộ hình vuông có thể được phủ kín khi $n = 8$; nhưng các trường hợp nhỏ hơn lại là một câu chuyện khác. Các lời giải cho $2 \le n \le 5$ dễ dàng được tìm thấy bằng tay:

![Equation (63): Optimum partridge packings for 2 <= n <= 5](../../assets/vol4b/fig_07_2_2_1_eq63.png)

$$\tag{63}$$

Và để chứng minh rằng mọi cách xếp chặt cho $n = 5$ đều phải để trống ít nhất 13 ô, Thuật toán M sẽ chỉ ra rằng bài toán MCC $(61)$ không có lời giải nào khi các mục $\#1$, $\#2$, $\#3$ lần lượt được gán các số bội $[0 \mathinner{\ldotp\ldotp} 13]$, $[0 \mathinner{\ldotp\ldotp} 2]$, $[0 \mathinner{\ldotp\ldotp} 3]$ thay vì $1$, $2$, $3$. Bài tập 157 xây dựng các cách xếp chặt tối ưu khi $n = 6$ và $n = 7$, qua đó giải quyết dứt điểm mọi trường hợp nhỏ của câu đố chim đa đa.

Tiếp theo, hãy xét một bài toán MCC thuộc một loại hoàn toàn khác: "Hãy đặt $m$ quân hậu sao cho chúng khống chế tất cả các ô của một bàn cờ vua $n \times n$." (Bài toán 5-quân-hậu kinh điển — cần được phân biệt với 'bài toán 5 quân hậu' đã xét trước đó — là trường hợp đặc biệt $m = 5$, $n = 8$.) Bài tập 7.1.4–241 thảo luận lịch sử của bài toán này, vốn quay ngược về một cuốn sách đáng chú ý của de Jaenisch (1863).

<!-- [Vol. 4B | Book Page 94 | PDF Page 114] -->
<a id="page-94"></a>

Chúng ta có thể giải nó, theo kiểu MCC, bằng cách đưa vào $n^2 + 1$ mục sơ cấp, cụ thể là các cặp $ij$ với $0 \le i, j < n$ và mục đặc biệt $\#$, cùng với $n^2$ tùy chọn:
$$\text{'$\#\;\; ij\;\; i_1j_1\;\; i_2j_2\;\; \dots\;\; i_tj_t$'} \quad \text{với $0 \le i, j < n$,} \tag{64}$$
trong đó $i_1j_1, i_2j_2, \dots, i_tj_t$ là các ô bị tấn công bởi một quân hậu đứng ở $ij$. Mỗi ô $ij$ được gán số bội $[1 \mathinner{\ldotp\ldotp} m]$; mục $\#$ nhận số bội $m$.

Từ đặc tả này, Thuật toán M sẽ dễ dàng tìm ra tất cả 4860 lời giải cho bài toán 5-quân-hậu, sau 13 gigamem tính toán. Chẳng hạn, nó bắt đầu với 22 cách để phủ ô góc `00`. Nếu nó đặt một quân hậu ở đó, nó có 22 cách để phủ ô `17`; và cứ thế tiếp tục. Hệ số phân nhánh tại mỗi bước có xu hướng giảm nhanh chóng sau khi ba quân hậu đã được đặt.

Vẻ đẹp của cách thiết lập MCC trong $(64)$ là chúng ta có thể giải nhiều bài toán liên quan bằng cách thực hiện những thay đổi đơn giản đối với các đặc tả. Chẳng hạn, bằng cách chỉ giữ lại 36 tùy chọn cho $1 \le i, j \le 6$, chúng ta có thể tìm ra 284 lời giải không đặt quân hậu nào ở các cạnh biên của bàn cờ. Hoặc bằng cách loại bỏ 16 tùy chọn cho $2 \le i, j \le 5$, chúng ta sẽ khám phá ra rằng có đúng 880 lời giải không đặt quân hậu nào ở gần chính giữa. Có đúng 88 lời giải tránh hai hàng trung tâm và hai cột trung tâm. Có đúng 200 lời giải đặt cả năm quân hậu lên các ô "màu đen" (với $i + j$ chẵn). Có đúng 90 lời giải tránh góc phần tư phía trên bên trái và phía dưới bên phải. Có đúng 2 lời giải (bạn có thể tìm ra chúng không?) đặt cả năm quân hậu ở nửa trên của bàn cờ.

Bằng cách đổi các số bội ở hàng dưới cùng từ $[1 \mathinner{\ldotp\ldotp} 5]$ thành $1$, chúng ta thu được 18 lời giải mà đối với chúng mọi ô trong hàng đó chỉ bị tấn công đúng một lần. Hoặc, việc đổi 16 số bội ở trung tâm thành $[2 \mathinner{\ldotp\ldotp} 5]$ mang lại 48 lời giải mà đối với chúng mọi ô ở gần tâm đều bị tấn công ít nhất hai lần. Việc đổi tất cả các số bội của ô thành $[1 \mathinner{\ldotp\ldotp} 4]$ làm giảm số lượng lời giải từ 4860 xuống 3248; đổi tất cả chúng thành $[1 \mathinner{\ldotp\ldotp} 3]$ làm giảm con số đó xuống còn 96. Bài tập 161 minh họa một số khả năng ít hiển nhiên hơn.

![Equation (65): Four special solutions to the 5-queens problem](../../assets/vol4b/fig_07_2_2_1_eq65.png)

$$\tag{65}$$

Các ví dụ về bài toán MCC mà chúng ta đã thấy cho đến nay mới chỉ liên quan đến các mục sơ cấp. Các mục thứ cấp, cùng các kiểm soát màu của chúng, bổ sung thêm những chiều kích mới và mở rộng phạm vi ứng dụng lên vô cùng lớn. Hãy xét, chẳng hạn, *các hình chữ nhật từ* (word rectangles) mà chúng ta đã khảo sát ngắn gọn trong Mục 7.2.2. Dưới đây là một hình chữ nhật từ $4 \times 5$ chỉ sử dụng chín chữ cái phân biệt của bảng chữ cái:
```text
L A B E L
A B I D E
S L A I N
T E S T S
```
Liệu chúng ta có thể tìm được một hình chữ nhật chỉ sử dụng *tám* chữ cái phân biệt, trong khi vẫn bám sát các từ thông dụng hay không? (Chính xác hơn, có tồn tại một hình chữ nhật như vậy mà các cột của nó được chọn từ 1000 từ bốn chữ cái thông dụng nhất của tiếng Anh, và các hàng của nó thuộc về `WORDS(2000)`, bộ sưu tập chọn lọc từ Stanford GraphBase hay không?)

<!-- [Vol. 4B | Book Page 95 | PDF Page 115] -->
<a id="page-95"></a>

Câu trả lời là có, và thực tế có sáu lời giải:
$$\begin{matrix}
\texttt{S T R U T} & \texttt{E A S E D} & \texttt{W A D E D} & \texttt{R A D A R} & \texttt{L L A M A} & \texttt{S C A R S} \\
\texttt{T E A S E} & \texttt{A G I L E} & \texttt{A R E N A} & \texttt{A R E N A} & \texttt{E A G E R} & \texttt{C O C O A} \\
\texttt{E A T E N} & \texttt{S E N S E} & \texttt{S E E D S} & \texttt{S E A T S} & \texttt{S T E A M} & \texttt{A R R A Y} \\
\texttt{P R E S S} & \texttt{E D G E D} & \texttt{H A R S H} & \texttt{H A R S H} & \texttt{T E S T S} & \texttt{R E E D S}
\end{matrix} \tag{66}$$
Một cách để tìm ra chúng là thiết lập một bài toán MCC trong đó các mục sơ cấp là $A_0, A_1, A_2, A_3, D_0, D_1, D_2, D_3, D_4, \#\text{`A`}, \#\text{`B`}, \dots, \#\text{`Z`}, \#$; tất cả chúng đều có số bội là $1$ ngoại trừ $\#$ có số bội là $8$. Cũng có các mục thứ cấp $\text{`A`}, \text{`B`}, \dots, \text{`Z`}$, và $ij$ với $0 \le i < 4$, $0 \le j < 5$. Việc đếm chữ cái được xử lý bởi $2 \cdot 26$ tùy chọn ngắn:
$$\text{'$\#\text{`A`}\ \text{`A:0`}$'}, \text{'$\#\text{`A`}\ \text{`A:1`}\ \#$'};\; \text{'$\#\text{`B`}\ \text{`B:0`}$'}, \text{'$\#\text{`B`}\ \text{`B:1`}\ \#$'};\; \dots;\; \text{'$\#\text{`Z`}\ \text{`Z:0`}$'}, \text{'$\#\text{`Z`}\ \text{`Z:1`}\ \#$'}. \tag{67}$$
Khi đó mỗi từ 5 chữ cái hợp lệ $c_1 c_2 c_3 c_4 c_5$ mang lại bốn tùy chọn, '$A_i\ i0\text{:}`c_1`\ i1\text{:}`c_2`\ i2\text{:}`c_3`\ i3\text{:}`c_4`\ i4\text{:}`c_5`\ c_1\text{:`1`}\ c_2\text{:`1`}\ c_3\text{:`1`}\ c_4\text{:`1`}\ c_5\text{:`1`}$', với $0 \le i < 4$; mỗi từ 4 chữ cái hợp lệ $c_1 c_2 c_3 c_4$ mang lại năm tùy chọn, '$D_j\ 0j\text{:}`c_1`\ 1j\text{:}`c_2`\ 2j\text{:}`c_3`\ 3j\text{:}`c_4`\ c_1\text{:`1`}\ c_2\text{:`1`}\ c_3\text{:`1`}\ c_4\text{:`1`}$', với $0 \le j < 5$. (Các chữ cái xuất hiện nhiều hơn một lần trong một từ chỉ được liệt kê một lần.)

Chẳng hạn, một trong các tùy chọn được chọn cho lời giải đầu tiên trong $(66)$ là '$A_3\ \text{`30:P 31:R 32:E 33:S 34:S P:1 R:1 E:1 S:1`}$'; nó ép các tùy chọn '$\#\text{`P P:1`}\ \#$', '$\#\text{`R R:1`}\ \#$', '$\#\text{`E E:1`}\ \#$', '$\#\text{`S S:1`}\ \#$' cũng phải được chọn theo, qua đó đóng góp bốn vào số lượng các tùy chọn được chọn có chứa $\#$.

Nhân tiện, khi áp dụng Thuật toán M vào những tùy chọn này, điều quan trọng là phải sử dụng "heuristic ưu tiên không chứa dấu thăng" ("nonsharp preference heuristic") được thảo luận trong bài tập 10 và lời giải của nó. Nếu không, thuật toán sẽ ngốc nghếch thực hiện các nhánh nhị phân trên các mục $\#\text{`A`}, \dots, \#\text{`Z`}$, trước khi thử các từ thực sự. Một nhánh 1000 ngả trên $D_0$ tốt hơn nhiều so với một nhánh 2 ngả trên $\#\text{`Q`}$, trong tình huống này.

**\*Một bước nhảy mới.** Để cài đặt số bội, chúng ta cần cập nhật các cấu trúc dữ liệu theo một cách mới. Giả sử, chẳng hạn, có năm tùy chọn khả dụng cho một mục sơ cấp $p$ nào đó, và giả sử chúng được biểu diễn trong các nút $a$, $b$, $c$, $d$, và $e$. Khi đó danh sách thẳng đứng gồm các tùy chọn đang hoạt động của $p$ có các liên kết sau đây:
$$\begin{matrix}
x\text{:} & p & a & b & c & d & e \\
\text{ULINK}(x)\text{:} & e & p & a & b & c & d \\
\text{DLINK}(x)\text{:} & a & b & c & d & e & p
\end{matrix} \tag{68}$$
Nếu số bội của $p$ là $3$, có $\binom{5}{3} = 10$ cách để chọn ba trong năm tùy chọn; nhưng chúng ta *không* muốn thực hiện một phép phân nhánh 10 ngả! Thay vào đó, mỗi nhánh của Thuật toán M dưới đây chỉ chọn tùy chọn *đầu tiên* trong số các tùy chọn sẽ xuất hiện trong lời giải. Sau đó nó rút gọn bài toán một cách đệ quy; bài toán đã rút gọn sẽ có một danh sách ngắn hơn cho $p$, mà từ đó hai tùy chọn nữa cần được chọn tiếp. Bởi vì chúng ta phải chọn hoặc là $a$, $b$, hoặc là $c$ làm tùy chọn đầu tiên, nên thuật toán sẽ bắt đầu bằng một phép phân nhánh 3 ngả. Chẳng hạn, nếu $b$ được chọn làm đầu tiên, bài toán đã rút gọn sẽ yêu cầu chọn tiếp hai trong số các tùy chọn $\{c, d, e\}$ về sau.

Thuật toán sẽ tìm tất cả các lời giải cho bài toán đã rút gọn đó một cách đệ quy. Nhưng nó sẽ không nhất thiết bắt đầu bằng cách phân nhánh một lần nữa trên *cùng* mục $p$ đó; một mục khác nào đó, $q$, rất có thể đã trở nên quan trọng hơn. Chẳng hạn, việc chọn

<!-- [Vol. 4B | Book Page 96 | PDF Page 116] -->
<a id="page-96"></a>

$b$ có thể đã gán các giá trị màu làm cho $\text{LEN}(q) \le 1$. (Việc chọn $b$ cũng có thể đã làm cho $c$, $d$, và/hoặc $e$ trở thành không hợp lệ.)

Điểm mấu chốt là, sau khi chúng ta đã chọn tùy chọn đầu tiên trong ba tùy chọn cho $p$ trong bài toán ban đầu, chúng ta vẫn *chưa* "phủ" $p$ như chúng ta từng làm trong các Thuật toán X và C. Mục $p$ vẫn đứng trên một vị thế bình đẳng với tất cả các mục đang hoạt động khác của bài toán đã rút gọn, vì vậy chúng ta cần sửa đổi $(68)$ cho phù hợp.

Phép toán rút gọn bài toán bằng cách loại bỏ một tùy chọn khỏi một danh sách mục, khi có sự hiện diện của số bội, được gọi là "vi chỉnh" ("tweaking") tùy chọn đó. Chẳng hạn, ngay sau khi thuật toán đã chọn $b$ làm tùy chọn đầu tiên cho $p$, nó sẽ đã vi chỉnh cả $a$ lẫn $b$. Phép toán này đơn giản đến bất ngờ:
$$\text{tweak}(x, p) \;=\; \left\{\begin{aligned}
&\text{Thực hiện $\text{hide}'(x)$ và đặt $d \leftarrow \text{DLINK}(x)$, $\text{DLINK}(p) \leftarrow d$,} \\
&\text{$\text{ULINK}(d) \leftarrow p$, $\text{LEN}(p) \leftarrow \text{LEN}(p) - 1$.}
\end{aligned}\right. \tag{69}$$
(Xem $(51)$. Chúng ta sẽ chỉ thực hiện $\text{tweak}(x, p)$ khi $x = \text{DLINK}(p)$ và $p = \text{ULINK}(x)$.) Hãy lưu ý rằng việc vi chỉnh $x$ làm nhiều việc hơn là ẩn $x$, nhưng lại làm ít việc hơn là phủ $p$.

Rốt cuộc thuật toán sẽ thử xong từng nút $a$, $b$, và $c$ với tư cách là tùy chọn đầu tiên của $p$, và nó sẽ muốn quay lui và hoàn tác việc vi chỉnh. Các hành động $\text{tweak}(a, p)$, $\text{tweak}(b, p)$, $\text{tweak}(c, p)$ sẽ đã ghi đè lên hầu hết các liên kết lên (uplinks) ban đầu trong $(68)$:
$$\begin{matrix}
x\text{:} & p & a & b & c & d & e \\
\text{ULINK}(x)\text{:} & e & p & p & p & p & d \\
\text{DLINK}(x)\text{:} & d & b & c & d & e & p
\end{matrix} \tag{70}$$
Thật không may, dữ liệu phần dư này không đủ để chúng ta khôi phục trạng thái ban đầu, bởi vì chúng ta đã mất dấu nút $a$. Nhưng nếu chúng ta đã ghi lại giá trị của $a$ khi mới bắt đầu, chúng ta sẽ ở trong tình trạng tốt đẹp, bởi vì một con trỏ tới nút $a$ cùng với các `DLINK` trong $(70)$ giờ đây sẽ dẫn chúng ta tới nút $b$, rồi tới $c$, và rồi tới $d$.

Do đó thuật toán duy trì một mảng $\text{FT}[l]$, để ghi nhớ vị trí của các "vi chỉnh đầu tiên" ("first tweaks") đã được thực hiện tại mỗi mức $l$. Và nó bổ sung thêm một bước nhảy mới, "hoàn tác vi chỉnh" ("untweaking"), vào vốn tiết mục thao tác liên kết của mình:
$$\text{untweak}(l) \;=\; \left\{\begin{aligned}
&\text{Đặt $a \leftarrow \text{FT}[l]$, $p \leftarrow (a \le N\text{? } a\text{: } \text{TOP}(a))$, $x \leftarrow a$, $y \leftarrow p$;} \\
&\text{đặt $z \leftarrow \text{DLINK}(p)$, $\text{DLINK}(p) \leftarrow x$, $k \leftarrow 0$;} \\
&\text{trong khi $x \ne z$, đặt $\text{ULINK}(x) \leftarrow y$ và $k \leftarrow k + 1$,} \\
&\qquad \text{thực hiện $\text{unhide}'(x)$, và đặt $y \leftarrow x$, $x \leftarrow \text{DLINK}(x)$;} \\
&\text{cuối cùng đặt $\text{ULINK}(z) \leftarrow y$ và $\text{LEN}(p) \leftarrow \text{LEN}(p) + k$.}
\end{aligned}\right. \tag{71}$$
(Xem bài tập 163. Phép tính này dựa trên một sự thật đáng ngạc nhiên được chứng minh trong bài tập 2(a), cụ thể là việc bỏ ẩn có thể được thực hiện một cách an toàn theo cùng thứ tự như việc ẩn.)

Cùng cơ chế đó có thể được sử dụng khi số bội được chỉ định là một *khoảng* thay vì một con số đơn lẻ. Chẳng hạn, giả sử mục $p$ trong ví dụ trên được yêu cầu xuất hiện trong hoặc là 2, 3, hoặc là 4 tùy chọn, chứ không phải đúng 3. Khi đó tùy chọn đầu tiên được chọn phải là $a$, $b$, $c$, hoặc $d$; và bài toán đã rút gọn sẽ yêu cầu $p$ xuất hiện trong hoặc là 1, 2, hoặc là 3 trong số các tùy chọn còn lại. Rốt cuộc thuật toán sẽ dùng đến việc hoàn tác vi chỉnh, sau khi $a$, $b$, $c$, và $d$ đều đã được vi chỉnh và khám phá xong.

Tương tự, nếu số bội của $p$ được chỉ định là hoặc 0, 1, hoặc 2, thuật toán dưới đây sẽ lần lượt vi chỉnh từng nút từ $a$ đến $e$. Nó cũng sẽ chạy qua tất cả các lời giải lược bỏ *tất cả* các tùy chọn của $p$, trước khi cuối cùng thực hiện hoàn tác vi chỉnh và quay lui.

<!-- [Vol. 4B | Book Page 97 | PDF Page 117] -->
<a id="page-97"></a>

Tuy nhiên, một trường hợp đặc biệt nảy sinh khi số bội của $p$ được chỉ định là hoặc $0$ hoặc $1$. Trong những trường hợp như vậy, chúng ta không được phép chọn các tùy chọn $b$, $c$, $d$, hoặc $e$ sau khi tùy chọn $a$ đã được chọn. Do đó, điều quan trọng là phải gọi $\text{cover}'(p)$, như trong Thuật toán C, thay vì ẩn từng tùy chọn một. (Xem $(50)$.) Các tùy chọn riêng lẻ của $p$ sau đó được vi chỉnh, để loại bỏ chúng từng cái một khỏi danh sách đang hoạt động; việc vi chỉnh này sử dụng phép toán đặc biệt $\text{tweak}'(x, p)$, giống như $\text{tweak}(x, p)$ trong $(69)$ ngoại trừ việc nó lược bỏ phép toán $\text{hide}'(x)$, bởi vì việc ẩn đã được thực hiện rồi khi $p$ được phủ. Cuối cùng, trường hợp số bội 0-hoặc-1 rốt cuộc kết thúc bằng cách gọi thủ tục $\text{untweak}'(l)$, giống như $\text{untweak}(l)$ trong $(71)$ ngoại trừ việc (i) nó lược bỏ $\text{unhide}'(x)$, và (ii) nó gọi $\text{uncover}'(p)$ sau khi khôi phục $\text{LEN}(p)$.

Giờ đây chúng ta đã sẵn sàng để viết Thuật toán M, ngoại trừ việc chúng ta cần một cách để biểu diễn các số bội trong các cấu trúc dữ liệu. Vì mục đích này, mỗi mục sơ cấp có hai trường mới, `SLACK` và `BOUND`. Giả sử số bội mong muốn của $p$ nằm trong khoảng $[u \mathinner{\ldotp\ldotp} v]$, trong đó $0 \le u \le v$ và $v \ne 0$; các Thuật toán X và C tương ứng với trường hợp $u = v = 1$. Khi đó chúng ta đặt
$$\text{SLACK}(p) \;\leftarrow\; v - u, \qquad \text{BOUND}(p) \;\leftarrow\; v \tag{72}$$
khi thuật toán bắt đầu. Giá trị của $\text{SLACK}(p)$ sẽ không bao giờ bị thay đổi. Nhưng $\text{BOUND}(p)$ sẽ giảm một cách linh động, khi chúng ta rút gọn bài toán, sao cho chúng ta sẽ không bao giờ chọn nhiều tùy chọn cho $p$ hơn cận hiện tại của nó.

**Thuật toán M** (*Phủ với số bội và màu*). Thuật toán này thăm tất cả các lời giải cho một bài toán MCC cho trước, mở rộng các Thuật toán X và C.

- **M1.** [Khởi tạo.] Thiết lập bài toán trong bộ nhớ như trong bước C1 của Thuật toán C, cùng với sự bổ sung của các đặc tả số bội $(72)$. Đồng thời đặt $N$ bằng số lượng các mục, $N_1$ bằng số lượng các mục sơ cấp, $Z$ bằng địa chỉ nút ngăn cách cuối cùng, và $l \leftarrow 0$.
- **M2.** [Đi vào mức $l$.] Nếu $\text{RLINK}(0) = 0$ (do đó tất cả các mục đều đã được phủ), hãy thăm lời giải được xác định bởi $x_0 x_1 \dots x_{l-1}$ và chuyển sang M9. (Xem bài tập 164.)
- **M3.** [Chọn $i$.] Tại thời điểm này các mục $i_1, \dots, i_t$ vẫn cần được phủ, trong đó $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Hãy chọn một mục trong số chúng, và gọi nó là $i$. (Heuristic MRV của bài tập 166 thường hoạt động tốt trong thực tế.) Nếu bậc phân nhánh $\theta_i$ bằng không (xem bài tập 166), chuyển sang M9.
- **M4.** [Chuẩn bị phân nhánh trên $i$.] Đặt $x_l \leftarrow \text{DLINK}(i)$ và $\text{BOUND}(i) \leftarrow \text{BOUND}(i) - 1$. Nếu $\text{BOUND}(i)$ giờ đây bằng không, hãy phủ mục $i$ bằng cách sử dụng $(50)$. Nếu $\text{BOUND}(i) \ne 0$ hoặc $\text{SLACK}(i) \ne 0$, đặt $\text{FT}[l] \leftarrow x_l$.
- **M5.** [Có thể vi chỉnh $x_l$.] Nếu $\text{BOUND}(i) = \text{SLACK}(i) = 0$, chuyển sang M6 nếu $x_l \ne i$, sang M8 nếu $x_l = i$. (Trường hợp đó giống như Thuật toán C.) Ngược lại nếu $\text{LEN}(i) \le \text{BOUND}(i) - \text{SLACK}(i)$, chuyển sang M8 (danh sách $i$ quá ngắn). Ngược lại nếu $x_l \ne i$, hãy gọi $\text{tweak}(x_l, i)$ (xem $(69)$), hoặc $\text{tweak}'(x_l, i)$ nếu $\text{BOUND}(i) = 0$. Ngược lại nếu $\text{BOUND}(i) \ne 0$, đặt $p \leftarrow \text{LLINK}(i)$, $q \leftarrow \text{RLINK}(i)$, $\text{RLINK}(p) \leftarrow q$, $\text{LLINK}(q) \leftarrow p$.
- **M6.** [Thử $x_l$.] Nếu $x_l \ne i$, đặt $p \leftarrow x_l + 1$, và thực hiện các bước sau trong khi $p \ne x_l$: Đặt $j \leftarrow \text{TOP}(p)$; nếu $j \le 0$, đặt $p \leftarrow \text{ULINK}(p)$; ngược lại nếu $j \le N_1$, đặt $\text{BOUND}(j) \leftarrow \text{BOUND}(j) - 1$, $p \leftarrow p + 1$, và thực hiện $\text{cover}'(j)$ nếu $\text{BOUND}(j)$ giờ đây bằng $0$;
