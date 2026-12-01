<!-- [Vol. 1 | Book Page 244 | PDF Page 260] -->

### 2.2.2. Cấp phát tuần tự

Cách đơn giản và tự nhiên nhất để lưu giữ một danh sách tuyến tính bên trong máy tính là đặt các mục của danh sách vào các vị trí liên tiếp nhau, nút này nối tiếp nút kia. Khi đó chúng ta sẽ có

$$\texttt{LOC(X[}j + 1\texttt{])} = \texttt{LOC(X[}j\texttt{])} + c,$$

trong đó $c$ là số lượng từ nhớ trên mỗi nút. (Thông thường $c = 1$. Khi $c > 1$, đôi khi sẽ thuận tiện hơn nếu tách một danh sách đơn lẻ thành $c$ danh sách "song song", sao cho từ nhớ thứ $k$ của nút $\texttt{X[}j\texttt{]}$ được lưu trữ cách vị trí của từ nhớ đầu tiên của $\texttt{X[}j\texttt{]}$ một khoảng cố định, phụ thuộc vào $k$. Tuy nhiên, chúng ta sẽ luôn giả sử rằng các nhóm gồm $c$ từ nhớ liền kề nhau tạo thành một nút duy nhất.) Nhìn chung,

$$\texttt{LOC(X[}j\texttt{])} = \text{L}_0 + cj, \tag{1}$$

trong đó $\text{L}_0$ là một hằng số được gọi là *địa chỉ cơ sở* (*base address*), tức là vị trí của một nút giả định $\texttt{X[0]}$.

Kỹ thuật biểu diễn danh sách tuyến tính này hiển nhiên và quen thuộc đến mức dường như chẳng cần phải bàn sâu thêm nữa. Nhưng ở phần sau của chương này chúng ta sẽ bắt gặp nhiều phương pháp biểu diễn "tinh vi hơn" khác, và sẽ rất tốt nếu xem xét kỹ trường hợp đơn giản trước tiên để thấy chúng ta có thể tiến xa đến đâu với nó. Điều quan trọng là phải hiểu rõ những hạn chế cũng như sức mạnh của việc sử dụng cấp phát tuần tự.

Cấp phát tuần tự khá thuận tiện khi xử lý một *ngăn xếp* (*stack*). Chúng ta chỉ đơn giản có một biến $\texttt{T}$ được gọi là *con trỏ ngăn xếp* (*stack pointer*). Khi ngăn xếp rỗng, ta đặt $\texttt{T} = 0$. Để đặt một phần tử mới $\texttt{Y}$ lên đỉnh của ngăn xếp, ta thực hiện

$$\texttt{T} \leftarrow \texttt{T} + 1; \qquad \texttt{X[T]} \leftarrow \texttt{Y}. \tag{2}$$

Và khi ngăn xếp không rỗng, ta có thể đặt $\texttt{Y}$ bằng nút trên đỉnh rồi xóa nút đó bằng cách đảo ngược các thao tác của $(2)$:

$$\texttt{Y} \leftarrow \texttt{X[T]}; \qquad \texttt{T} \leftarrow \texttt{T} - 1. \tag{3}$$

(Bên trong máy tính, thông thường việc duy trì giá trị $c\texttt{T}$ thay vì $\texttt{T}$ sẽ hiệu quả nhất, do công thức $(1)$. Những sửa đổi như vậy được thực hiện rất dễ dàng, vì thế chúng ta sẽ tiếp tục thảo luận như thể $c = 1$.)

Việc biểu diễn một *hàng đợi* (*queue*) hoặc một *hàng đợi hai đầu* (*deque*) tổng quát hơn thì hơi phức tạp hơn một chút. Một giải pháp hiển nhiên là giữ hai con trỏ, chẳng hạn $\texttt{F}$ và $\texttt{R}$ (cho đầu và cuối hàng đợi), với $\texttt{F} = \texttt{R} = 0$ khi hàng đợi rỗng. Khi đó việc chèn một phần tử vào cuối hàng đợi sẽ là

$$\texttt{R} \leftarrow \texttt{R} + 1; \qquad \texttt{X[R]} \leftarrow \texttt{Y}. \tag{4}$$

Việc lấy nút ở đầu hàng đợi ra ($\texttt{F}$ trỏ ngay phía dưới phần tử đầu) sẽ là

$$\texttt{F} \leftarrow \texttt{F} + 1; \qquad \texttt{Y} \leftarrow \texttt{X[F]}; \qquad \text{nếu } \texttt{F} = \texttt{R}, \text{ thì đặt } \texttt{F} \leftarrow \texttt{R} \leftarrow 0. \tag{5}$$

Nhưng hãy lưu ý điều gì có thể xảy ra: Nếu $\texttt{R}$ luôn đi trước $\texttt{F}$ (sao cho luôn có ít nhất một nút trong hàng đợi), thì các mục bảng được sử dụng sẽ là $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[1000]}, \dots,$ cứ thế mãi đến vô tận (*ad infinitum*), và điều này gây lãng phí không gian lưu trữ một cách khủng khiếp. Do đó, phương pháp đơn giản của $(4)$ và $(5)$ chỉ nên được sử dụng trong tình huống

<!-- [Vol. 1 | Book Page 245 | PDF Page 261] -->

mà người ta biết chắc rằng $\texttt{F}$ sẽ đuổi kịp $\texttt{R}$ một cách khá thường xuyên — chẳng hạn, nếu mọi phép xóa diễn ra theo từng đợt làm rỗng toàn bộ hàng đợi.

Để khắc phục vấn đề hàng đợi vượt quá giới hạn bộ nhớ, chúng ta có thể dành riêng $\texttt{M}$ nút $\texttt{X[1]}, \dots, \texttt{X[M]}$ được sắp xếp ngầm định thành một vòng tròn với $\texttt{X[1]}$ nối tiếp ngay sau $\texttt{X[M]}$. Khi đó các quá trình $(4)$ và $(5)$ ở trên trở thành

$$\begin{aligned}
\text{nếu } \texttt{R} = \texttt{M} \text{ thì } \texttt{R} &\leftarrow 1, \quad \text{ngược lại } \texttt{R} \leftarrow \texttt{R} + 1; & \texttt{X[R]} &\leftarrow \texttt{Y}. \tag{6} \\
\text{nếu } \texttt{F} = \texttt{M} \text{ thì } \texttt{F} &\leftarrow 1, \quad \text{ngược lại } \texttt{F} \leftarrow \texttt{F} + 1; & \texttt{Y} &\leftarrow \texttt{X[F]}. \tag{7}
\end{aligned}$$

Trên thực tế, chúng ta đã từng thấy hoạt động hàng đợi vòng giống như thế này khi xem xét kỹ thuật đệm vào-ra trong Mục 1.4.4.

Cuộc thảo luận của chúng ta cho đến nay vẫn còn rất thiếu thực tế, bởi vì chúng ta đã ngầm giả sử rằng không có sự cố gì có thể xảy ra. Khi xóa một nút khỏi ngăn xếp hoặc hàng đợi, chúng ta đã giả sử rằng có ít nhất một nút đang hiện diện. Khi chèn một nút vào ngăn xếp hoặc hàng đợi, chúng ta đã giả sử rằng vẫn còn chỗ cho nó trong bộ nhớ. Nhưng rõ ràng phương pháp của $(6)$ và $(7)$ chỉ cho phép tối đa $\texttt{M}$ nút trong toàn bộ hàng đợi, và các phương pháp $(2)$, $(3)$, $(4)$, $(5)$ chỉ cho phép $\texttt{T}$ và $\texttt{R}$ đạt tới một giá trị cực đại nhất định nào đó bên trong bất kỳ chương trình máy tính cho trước nào. Các đặc tả sau đây chỉ ra cách viết lại các thao tác đó cho trường hợp phổ biến khi chúng ta không giả sử rằng những hạn chế này được tự động thỏa mãn:

$$\begin{aligned}
\texttt{X} \Leftarrow \texttt{Y} \text{ (chèn vào ngăn xếp):} &\quad \begin{cases}
\texttt{T} \leftarrow \texttt{T} + 1; \\
\text{nếu } \texttt{T} > \texttt{M}, \text{ thì } \texttt{OVERFLOW}; \\
\texttt{X[T]} \leftarrow \texttt{Y}.
\end{cases} \tag{2a} \\[6pt]
\texttt{Y} \Leftarrow \texttt{X} \text{ (xóa khỏi ngăn xếp):} &\quad \begin{cases}
\text{nếu } \texttt{T} = 0, \text{ thì } \texttt{UNDERFLOW}; \\
\texttt{Y} \leftarrow \texttt{X[T]}; \\
\texttt{T} \leftarrow \texttt{T} - 1.
\end{cases} \tag{3a} \\[6pt]
\texttt{X} \Leftarrow \texttt{Y} \text{ (chèn vào hàng đợi):} &\quad \begin{cases}
\text{nếu } \texttt{R} = \texttt{M}, \text{ thì } \texttt{R} \leftarrow 1, \text{ ngược lại } \texttt{R} \leftarrow \texttt{R} + 1; \\
\text{nếu } \texttt{R} = \texttt{F}, \text{ thì } \texttt{OVERFLOW}; \\
\texttt{X[R]} \leftarrow \texttt{Y}.
\end{cases} \tag{6a} \\[6pt]
\texttt{Y} \Leftarrow \texttt{X} \text{ (xóa khỏi hàng đợi):} &\quad \begin{cases}
\text{nếu } \texttt{F} = \texttt{R}, \text{ thì } \texttt{UNDERFLOW}; \\
\text{nếu } \texttt{F} = \texttt{M}, \text{ thì } \texttt{F} \leftarrow 1, \text{ ngược lại } \texttt{F} \leftarrow \texttt{F} + 1; \\
\texttt{Y} \leftarrow \texttt{X[F]}.
\end{cases} \tag{7a}
\end{aligned}$$

Ở đây chúng ta giả sử rằng $\texttt{X[1]}, \dots, \texttt{X[M]}$ là tổng dung lượng không gian được phép dành cho danh sách; `OVERFLOW` (tràn trên) và `UNDERFLOW` (tràn dưới / cạn) có nghĩa là sự dư thừa hoặc thiếu hụt các mục. Thiết lập ban đầu $\texttt{F} = \texttt{R} = 0$ cho các con trỏ hàng đợi không còn hợp lệ khi chúng ta sử dụng $(6\text{a})$ và $(7\text{a})$, bởi vì hiện tượng tràn sẽ không được phát hiện khi $\texttt{F} = 0$; chẳng hạn, chúng ta nên bắt đầu với $\texttt{F} = \texttt{R} = 1$.

Độc giả được khuyến khích làm bài tập 1, trong đó thảo luận một khía cạnh không tầm thường của cơ chế hàng đợi đơn giản này.

Câu hỏi tiếp theo là: "Chúng ta phải làm gì khi `UNDERFLOW` hoặc `OVERFLOW` xảy ra?" Trong trường hợp `UNDERFLOW`, chúng ta đã cố lấy ra một mục không tồn tại; đây thường là một điều kiện có ý nghĩa — chứ không phải một tình huống lỗi — có thể được dùng để điều khiển luồng chạy của chương trình. Chẳng hạn, chúng ta có thể muốn xóa các mục liên tiếp cho đến khi `UNDERFLOW` xảy ra. Tuy nhiên, một tình huống `OVERFLOW` thì

<!-- [Vol. 1 | Book Page 246 | PDF Page 262] -->

thường là một lỗi; nó có nghĩa là bảng đã đầy rồi, thế nhưng vẫn còn thêm thông tin đang chờ được đưa vào. Chính sách thông thường trong trường hợp `OVERFLOW` là miễn cưỡng thông báo rằng chương trình không thể tiếp tục vì đã vượt quá dung lượng lưu trữ của nó; sau đó chương trình kết thúc.

Dĩ nhiên chúng ta rất ghét phải bỏ cuộc trong một tình huống `OVERFLOW` khi chỉ có một danh sách trở nên quá lớn, trong khi các danh sách khác của cùng chương trình đó rất có thể vẫn còn dư dả chỗ trống. Trong cuộc thảo luận ở trên, chúng ta chủ yếu nghĩ đến một chương trình chỉ có một danh sách. Tuy nhiên, chúng ta thường xuyên bắt gặp những chương trình liên quan đến nhiều ngăn xếp, mà mỗi ngăn xếp lại có kích thước biến đổi động. Trong một tình huống như vậy, chúng ta không muốn áp đặt một kích thước tối đa lên từng ngăn xếp, vì kích thước đó thường không thể đoán trước được; và ngay cả khi đã xác định được kích thước tối đa cho từng ngăn xếp, chúng ta cũng hiếm khi thấy *tất cả* các ngăn xếp đồng thời lấp đầy dung lượng tối đa của chúng.

Khi chỉ có hai danh sách có kích thước thay đổi, chúng có thể cùng tồn tại với nhau rất đẹp mắt nếu chúng ta cho hai danh sách phát triển hướng vào nhau:

![Hai danh sách có kích thước thay đổi phát triển hướng vào nhau trong bộ nhớ](../../assets/vol1/fig_02_02_two_lists_memory.png)

Ở đây danh sách 1 mở rộng sang bên phải, và danh sách 2 (được lưu trữ theo thứ tự ngược lại) mở rộng sang bên trái. `OVERFLOW` sẽ không xảy ra trừ phi tổng kích thước của cả hai danh sách làm cạn kiệt toàn bộ không gian bộ nhớ. Các danh sách có thể độc lập mở rộng và thu hẹp sao cho kích thước tối đa hiệu dụng của mỗi danh sách có thể lớn hơn đáng kể so với một nửa không gian hiện có. Cách bố trí không gian bộ nhớ này được sử dụng rất thường xuyên.

Tuy nhiên, chúng ta có thể dễ dàng tự thuyết phục mình rằng không có cách nào để lưu trữ từ ba danh sách tuần tự có kích thước thay đổi trở lên trong bộ nhớ sao cho (a) `OVERFLOW` chỉ xảy ra khi tổng kích thước của tất cả các danh sách vượt quá tổng không gian, và (b) mỗi danh sách có một vị trí cố định cho phần tử "đáy" của nó. Khi có, chẳng hạn, mười danh sách có kích thước thay đổi trở lên — và điều này không phải là hiếm — thì bài toán cấp phát lưu trữ trở nên hết sức quan trọng. Nếu muốn thỏa mãn điều kiện (a), chúng ta buộc phải từ bỏ điều kiện (b); nghĩa là chúng ta phải cho phép các phần tử "đáy" của các danh sách thay đổi vị trí của chúng. Điều này có nghĩa là vị trí $\text{L}_0$ của công thức $(1)$ không còn là hằng số nữa; không một tham chiếu nào tới bảng được phép thực hiện tới một địa chỉ bộ nhớ tuyệt đối, vì mọi tham chiếu đều phải tương đối so với địa chỉ cơ sở $\text{L}_0$. Trong trường hợp của `MIX`, đoạn mã để đưa nút một từ nhớ thứ `I` vào thanh ghi A được thay đổi từ

$$\begin{array}{ll}
\texttt{LD1} & \texttt{I} \\
\texttt{LDA} & \text{L}_0\texttt{,1}
\end{array}
\qquad\text{thành, chẳng hạn,}\qquad
\begin{array}{ll}
\texttt{LD1} & \texttt{I} \\
\texttt{LDA} & \texttt{BASE(0:2)} \\
\texttt{STA} & \texttt{*+1(0:2)} \\
\texttt{LDA} & \texttt{*,1}
\end{array} \tag{8}$$

trong đó `BASE` chứa

$$\begin{array}{|c|c|c|c|}
\hline
\quad \text{L}_0 \quad & 0 & 0 & 0 \\
\hline
\end{array}\,.$$

Việc định địa chỉ tương đối như vậy hiển nhiên tốn nhiều thời gian hơn so với định địa chỉ cơ sở cố định, mặc dù nó sẽ chỉ chậm hơn một chút nếu `MIX` có tính năng "định địa chỉ gián tiếp" (*indirect addressing* — xem bài tập 3).

<!-- [Vol. 1 | Book Page 247 | PDF Page 263] -->

Một trường hợp đặc biệt quan trọng xảy ra khi mỗi danh sách có kích thước thay đổi là một ngăn xếp. Khi đó, vì chỉ có phần tử trên đỉnh của mỗi ngăn xếp là có liên quan tại mọi thời điểm, nên chúng ta có thể tiến hành gần như hiệu quả tương đương với trước đây. Giả sử rằng chúng ta có $n$ ngăn xếp; các thuật toán chèn và xóa ở trên sẽ trở thành như sau, nếu $\texttt{BASE[}i\texttt{]}$ và $\texttt{TOP[}i\texttt{]}$ là các biến liên kết cho ngăn xếp thứ $i$, và nếu mỗi nút dài một từ nhớ:

$$\begin{aligned}
\text{Chèn:} &\quad \texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} + 1;\ \text{nếu } \texttt{TOP[}i\texttt{]} > \texttt{BASE[}i + 1\texttt{]},\ \text{thì} \\
&\qquad \texttt{OVERFLOW};\ \text{ngược lại đặt } \texttt{CONTENTS(TOP[}i\texttt{])} \leftarrow \texttt{Y}. \tag{9} \\[6pt]
\text{Xóa:} &\quad \text{nếu } \texttt{TOP[}i\texttt{]} = \texttt{BASE[}i\texttt{]},\ \text{thì } \texttt{UNDERFLOW};\ \text{ngược lại} \\
&\qquad \text{đặt } \texttt{Y} \leftarrow \texttt{CONTENTS(TOP[}i\texttt{])},\ \texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} - 1. \tag{10}
\end{aligned}$$

Ở đây $\texttt{BASE[}i + 1\texttt{]}$ là vị trí cơ sở của ngăn xếp thứ $(i + 1)$. Điều kiện $\texttt{TOP[}i\texttt{]} = \texttt{BASE[}i\texttt{]}$ có nghĩa là ngăn xếp $i$ đang rỗng.

Trong $(9)$, `OVERFLOW` không còn là một cuộc khủng hoảng như trước nữa; chúng ta có thể "dồn lại bộ nhớ" (*repack memory*), lấy bớt một phần không gian từ những bảng chưa đầy để nhường chỗ cho bảng vừa bị tràn. Có một số cách để thực hiện việc dồn lại bộ nhớ tự nảy ra; bây giờ chúng ta sẽ xem xét chi tiết một vài cách trong số đó, vì chúng có thể khá quan trọng khi các danh sách tuyến tính được cấp phát tuần tự. Chúng ta sẽ bắt đầu bằng cách đưa ra phương pháp đơn giản nhất, và sau đó sẽ xem xét một số phương án thay thế.

Giả sử rằng có $n$ ngăn xếp, và các giá trị $\texttt{BASE[}i\texttt{]}$ cùng $\texttt{TOP[}i\texttt{]}$ sẽ được thao tác như trong $(9)$ và $(10)$. Tất cả các ngăn xếp này được cho là dùng chung một vùng nhớ gồm mọi vị trí $\text{L}$ thỏa mãn $\text{L}_0 < \text{L} \le \text{L}_\infty$. (Ở đây $\text{L}_0$ và $\text{L}_\infty$ là các hằng số chỉ định tổng số từ nhớ có sẵn để sử dụng.) Chúng ta có thể bắt đầu với tất cả các ngăn xếp đều rỗng, và

$$\texttt{BASE[}j\texttt{]} = \texttt{TOP[}j\texttt{]} = \text{L}_0 \qquad \text{với } 1 \le j \le n. \tag{11}$$

Chúng ta cũng đặt $\texttt{BASE[}n + 1\texttt{]} = \text{L}_\infty$ để $(9)$ hoạt động đúng đắn khi $i = n$.

Khi `OVERFLOW` xảy ra đối với ngăn xếp $i$, có ba khả năng:

- a) Chúng ta tìm số $k$ nhỏ nhất sao cho $i < k \le n$ và $\texttt{TOP[}k\texttt{]} < \texttt{BASE[}k + 1\texttt{]}$, nếu tồn tại một số $k$ như vậy. Bây giờ hãy dịch chuyển mọi thứ *lên trên* một nấc:
  $$\text{Đặt } \texttt{CONTENTS(L} + 1\texttt{)} \leftarrow \texttt{CONTENTS(L)}, \quad \text{với } \texttt{TOP[}k\texttt{]} \ge \text{L} > \texttt{BASE[}i + 1\texttt{]}.$$
  (Việc này phải được thực hiện theo các giá trị giảm dần, chứ không phải tăng dần, của $\text{L}$ để tránh làm mất thông tin. Có thể xảy ra trường hợp $\texttt{TOP[}k\texttt{]} = \texttt{BASE[}i + 1\texttt{]}$, khi đó không cần phải dịch chuyển gì cả.) Cuối cùng ta đặt $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{BASE[}j\texttt{]} + 1$ và $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} + 1$, với $i < j \le k$.
- b) Không tìm được số $k$ nào như trong (a), nhưng ta tìm được số $k$ lớn nhất sao cho $1 \le k < i$ và $\texttt{TOP[}k\texttt{]} < \texttt{BASE[}k + 1\texttt{]}$. Bây giờ hãy dịch chuyển mọi thứ *xuống dưới* một nấc:
  $$\text{Đặt } \texttt{CONTENTS(L} - 1\texttt{)} \leftarrow \texttt{CONTENTS(L)}, \quad \text{với } \texttt{BASE[}k + 1\texttt{]} < \text{L} \le \texttt{TOP[}i\texttt{]}.$$
  (Việc này phải được thực hiện theo các giá trị tăng dần của $\text{L}$.) Sau đó đặt $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{BASE[}j\texttt{]} - 1$ và $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - 1$, với $k < j \le i$.
- c) Ta có $\texttt{TOP[}k\texttt{]} = \texttt{BASE[}k + 1\texttt{]}$ với mọi $k \ne i$. Khi đó hiển nhiên chúng ta không thể tìm được chỗ cho mục ngăn xếp mới, và đành phải dừng cuộc.

<!-- [Vol. 1 | Book Page 248 | PDF Page 264] -->

![Hình 4. Ví dụ về cấu hình bộ nhớ sau một số phép chèn và xóa.](../../assets/vol1/fig_02_04_memory_configuration.png)

**Hình 4.** Ví dụ về cấu hình bộ nhớ sau một số phép chèn và xóa.

Hình 4 minh họa cấu hình của bộ nhớ cho trường hợp $n = 4$, $\text{L}_0 = 0$, $\text{L}_\infty = 20$, sau dãy các thao tác liên tiếp

$$\text{I}_1^*\, \text{I}_1^*\, \text{I}_4^{\phantom{*}}\, \text{I}_2^*\, \text{D}_1^{\phantom{*}}\, \text{I}_3^*\, \text{I}_1^{\phantom{*}}\, \text{I}_1^*\, \text{I}_2^*\, \text{I}_4^{\phantom{*}}\, \text{D}_2^{\phantom{*}}\, \text{D}_1^{\phantom{*}}. \tag{12}$$

(Ở đây $\text{I}_j$ và $\text{D}_j$ chỉ việc chèn và xóa trong ngăn xếp $j$, và dấu hoa thị chỉ sự xuất hiện của `OVERFLOW`, giả sử rằng ban đầu không có không gian nào được cấp phát cho các ngăn xếp $1, 2,$ và $3$.)

Rõ ràng là nhiều lần tràn ngăn xếp đầu tiên xảy ra với phương pháp này có thể được loại bỏ nếu chúng ta chọn các điều kiện ban đầu một cách khôn ngoan, thay vì cấp phát toàn bộ không gian ban đầu cho ngăn xếp thứ $n$ như gợi ý trong $(11)$. Chẳng hạn, nếu chúng ta kỳ vọng mỗi ngăn xếp có cùng kích thước, ta có thể bắt đầu với

$$\texttt{BASE[}j\texttt{]} = \texttt{TOP[}j\texttt{]} = \biggl\lfloor \biggl(\frac{j - 1}{n}\biggr)(\text{L}_\infty - \text{L}_0) \biggr\rfloor + \text{L}_0, \qquad \text{với } 1 \le j \le n. \tag{13}$$

Kinh nghiệm vận hành với một chương trình cụ thể có thể gợi ý những giá trị khởi đầu tốt hơn; tuy nhiên, cho dù việc cấp phát ban đầu có được thiết lập tốt đến đâu đi nữa, nó cũng chỉ có thể tiết kiệm tối đa một số lượng cố định các lần tràn, và hiệu quả chỉ đáng kể trong những giai đoạn đầu khi chạy chương trình. (Xem bài tập 17.)

Một cách khả dĩ khác để cải tiến phương pháp trên là tạo chỗ trống cho nhiều hơn một mục mới mỗi khi bộ nhớ được dồn lại. Ý tưởng này đã được J. Garwick khai thác; ông đề xuất việc dồn lại toàn bộ bộ nhớ khi xảy ra tràn, dựa trên độ thay đổi kích thước của mỗi ngăn xếp kể từ lần dồn bộ nhớ gần nhất. Thuật toán của ông sử dụng thêm một mảng gọi là $\texttt{OLDTOP[}j\texttt{]}$, $1 \le j \le n$, dùng để lưu giữ giá trị mà $\texttt{TOP[}j\texttt{]}$ có ngay sau lần cấp phát bộ nhớ trước đó. Ban đầu, các bảng được thiết lập như trước, với $\texttt{OLDTOP[}j\texttt{]} = \texttt{TOP[}j\texttt{]}$. Thuật toán diễn ra như sau:

**Thuật toán G** (*Tái cấp phát các bảng tuần tự*). Giả sử rằng `OVERFLOW` đã xảy ra ở ngăn xếp $i$, theo $(9)$. Sau khi Thuật toán G được thực hiện, hoặc chúng ta sẽ thấy dung lượng bộ nhớ bị vượt quá, hoặc bộ nhớ sẽ được sắp xếp lại sao cho thao tác $\texttt{NODE(TOP[}i\texttt{])} \leftarrow \texttt{Y}$ có thể được thực hiện. (Hãy chú ý rằng $\texttt{TOP[}i\texttt{]}$ đã được tăng lên trong $(9)$ trước khi Thuật toán G diễn ra.)

- **G1.** [Khởi tạo.] Đặt $\texttt{SUM} \leftarrow \text{L}_\infty - \text{L}_0$, $\texttt{INC} \leftarrow 0$. Sau đó thực hiện bước G2 với $1 \le j \le n$. (Hiệu quả sẽ là làm cho `SUM` bằng tổng lượng không gian bộ nhớ còn trống, và `INC` bằng tổng lượng tăng thêm về kích thước của các bảng kể từ lần cấp phát gần nhất.) Sau khi hoàn tất việc này, chuyển sang bước G3.

<!-- [Vol. 1 | Book Page 249 | PDF Page 265] -->

- **G2.** [Thu thập thống kê.] Đặt $\texttt{SUM} \leftarrow \texttt{SUM} - (\texttt{TOP[}j\texttt{]} - \texttt{BASE[}j\texttt{]})$. Nếu $\texttt{TOP[}j\texttt{]} > \texttt{OLDTOP[}j\texttt{]}$, đặt $\texttt{D[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - \texttt{OLDTOP[}j\texttt{]}$ và $\texttt{INC} \leftarrow \texttt{INC} + \texttt{D[}j\texttt{]}$; ngược lại đặt $\texttt{D[}j\texttt{]} \leftarrow 0$.
- **G3.** [Bộ nhớ đã đầy chưa?] Nếu $\texttt{SUM} < 0$, chúng ta không thể tiếp tục.
- **G4.** [Tính các hệ số cấp phát.] Đặt $\alpha \leftarrow 0.1 \times \texttt{SUM}/n$, $\beta \leftarrow 0.9 \times \texttt{SUM}/\texttt{INC}$. (Ở đây $\alpha$ và $\beta$ là các số phân số, không phải số nguyên, cần được tính với độ chính xác hợp lý. Bước tiếp theo sẽ phân bổ không gian còn trống cho từng danh sách riêng lẻ như sau: Khoảng $10$ phần trăm bộ nhớ hiện còn trống sẽ được chia đều cho $n$ danh sách, và $90$ phần trăm còn lại sẽ được chia tỷ lệ thuận với lượng tăng kích thước bảng kể từ lần cấp phát trước.)
- **G5.** [Tính các địa chỉ cơ sở mới.] Đặt $\texttt{NEWBASE[1]} \leftarrow \texttt{BASE[1]}$ và $\sigma \leftarrow 0$; sau đó với $j = 2, 3, \dots, n$ đặt $\tau \leftarrow \sigma + \alpha + \texttt{D[}j - 1\texttt{]}\beta$, $\texttt{NEWBASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j - 1\texttt{]} + \texttt{TOP[}j - 1\texttt{]} - \texttt{BASE[}j - 1\texttt{]} + \lfloor \tau \rfloor - \lfloor \sigma \rfloor$, và $\sigma \leftarrow \tau$.
- **G6.** [Dồn bộ nhớ.] Đặt $\texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} - 1$. (Điều này phản ánh kích thước thực sự của danh sách thứ $i$, để không có nỗ lực nào cố di chuyển thông tin nằm ngoài ranh giới danh sách.) Thực hiện Thuật toán R dưới đây, rồi đặt lại $\texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} + 1$. Cuối cùng đặt $\texttt{OLDTOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]}$ với $1 \le j \le n$. $\blacksquare$

Có lẽ phần thú vị nhất của toàn bộ thuật toán này là quá trình dồn lại bộ nhớ tổng quát, mà chúng ta sẽ mô tả ngay bây giờ. Việc dồn lại bộ nhớ không hề tầm thường, vì một số phần của bộ nhớ dịch chuyển lên trên còn những phần khác lại dịch chuyển xuống dưới; hiển nhiên điều quan trọng là không được ghi đè lên bất kỳ thông tin hữu ích nào trong bộ nhớ trong khi nó đang được di chuyển.

**Thuật toán R** (*Định vị lại các bảng tuần tự*). Với $1 \le j \le n$, thông tin được chỉ định bởi $\texttt{BASE[}j\texttt{]}$ và $\texttt{TOP[}j\texttt{]}$ theo các quy ước đã nêu ở trên được di chuyển tới các vị trí mới được chỉ định bởi $\texttt{NEWBASE[}j\texttt{]}$, đồng thời các giá trị của $\texttt{BASE[}j\texttt{]}$ và $\texttt{TOP[}j\texttt{]}$ được điều chỉnh phù hợp. Thuật toán này dựa trên sự kiện dễ kiểm chứng rằng dữ liệu cần dịch chuyển xuống dưới không thể chồng lấn với bất kỳ dữ liệu nào cần dịch chuyển lên trên, cũng như không chồng lấn với bất kỳ dữ liệu nào được giữ nguyên tại chỗ.

- **R1.** [Khởi tạo.] Đặt $j \leftarrow 1$.
- **R2.** [Tìm điểm bắt đầu dịch chuyển.] (Lúc này tất cả các danh sách từ $1$ đến $j$ cần được dịch chuyển xuống dưới đều đã được dịch chuyển vào vị trí mong muốn.) Tăng $j$ từng bước $1$ đơn vị cho đến khi tìm thấy một trong hai điều kiện:
  - a) $\texttt{NEWBASE[}j\texttt{]} < \texttt{BASE[}j\texttt{]}$: Chuyển sang R3; hoặc
  - b) $j > n$: Chuyển sang R4.
- **R3.** [Dịch chuyển danh sách xuống dưới.] Đặt $\delta \leftarrow \texttt{BASE[}j\texttt{]} - \texttt{NEWBASE[}j\texttt{]}$. Đặt $\texttt{CONTENTS(L} - \delta\texttt{)} \leftarrow \texttt{CONTENTS(L)}$, với $\text{L} = \texttt{BASE[}j\texttt{]} + 1, \texttt{BASE[}j\texttt{]} + 2, \dots, \texttt{TOP[}j\texttt{]}$. (Có thể xảy ra trường hợp $\texttt{BASE[}j\texttt{]}$ bằng $\texttt{TOP[}j\texttt{]}$, khi đó không cần thực hiện thao tác nào.) Đặt $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j\texttt{]}$, $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - \delta$. Quay lại bước R2.
- **R4.** [Tìm điểm bắt đầu dịch chuyển.] (Lúc này tất cả các danh sách từ $j$ đến $n$ cần được dịch chuyển lên trên đều đã được dịch chuyển vào vị trí mong muốn.) Giảm $j$ từng bước $1$ đơn vị cho đến khi tìm thấy một trong hai điều kiện:
  - a) $\texttt{NEWBASE[}j\texttt{]} > \texttt{BASE[}j\texttt{]}$: Chuyển sang R5; hoặc
  - b) $j = 1$: Thuật toán kết thúc.

<!-- [Vol. 1 | Book Page 250 | PDF Page 266] -->

- **R5.** [Dịch chuyển danh sách lên trên.] Đặt $\delta \leftarrow \texttt{NEWBASE[}j\texttt{]} - \texttt{BASE[}j\texttt{]}$. Đặt $\texttt{CONTENTS(L} + \delta\texttt{)} \leftarrow \texttt{CONTENTS(L)}$, với $\text{L} = \texttt{TOP[}j\texttt{]}, \texttt{TOP[}j\texttt{]} - 1, \dots, \texttt{BASE[}j\texttt{]} + 1$. (Giống như ở bước R3, có thể thực tế không cần thao tác nào ở đây.) Đặt $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j\texttt{]}$, $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} + \delta$. Quay lại bước R4. $\blacksquare$

Hãy chú ý rằng ngăn xếp 1 không bao giờ cần phải di chuyển. Do đó chúng ta nên đặt ngăn xếp lớn nhất ở vị trí đầu tiên, nếu chúng ta biết trước ngăn xếp nào sẽ lớn nhất.

Trong Thuật toán G và Thuật toán R, chúng ta đã cố tình thiết kế để có thể cho phép

$$\texttt{OLDTOP[}j\texttt{]} \equiv \texttt{D[}j\texttt{]} \equiv \texttt{NEWBASE[}j + 1\texttt{]}$$

với $1 \le j \le n$; nghĩa là ba bảng này có thể dùng chung các vị trí bộ nhớ vì giá trị của chúng không bao giờ cần đến vào những thời điểm xung đột nhau.

Chúng ta đã mô tả các thuật toán dồn bộ nhớ này cho các ngăn xếp, nhưng rõ ràng là chúng có thể được điều chỉnh cho bất kỳ các bảng định địa chỉ tương đối nào mà trong đó thông tin hiện thời nằm giữa $\texttt{BASE[}j\texttt{]}$ và $\texttt{TOP[}j\texttt{]}$. Các con trỏ khác (chẳng hạn $\texttt{FRONT[}j\texttt{]}$ và $\texttt{REAR[}j\texttt{]}$) cũng có thể được gắn vào các danh sách, làm cho chúng đóng vai trò như một hàng đợi hoặc hàng đợi hai đầu. Xem bài tập 8, trong đó khảo sát chi tiết trường hợp của một hàng đợi.

Việc phân tích toán học các thuật toán cấp phát lưu trữ động giống như những thuật toán ở trên là cực kỳ khó khăn. Một số kết quả thú vị xuất hiện trong các bài tập dưới đây, mặc dù chúng mới chỉ chạm tới bề nổi xét về hành vi tổng quát.

Lấy một ví dụ về lý thuyết *có thể* suy導 được, giả sử chúng ta xét trường hợp khi các bảng chỉ phát triển bằng phép chèn; các phép xóa và những phép chèn tiếp theo triệt tiêu hiệu ứng của chúng được bỏ qua. Chúng ta hãy giả sử thêm rằng mỗi bảng được kỳ vọng sẽ đầy lên với cùng một tốc độ. Tình huống này có thể được mô hình hóa bằng cách tưởng tượng một dãy gồm $m$ phép chèn $a_1, a_2, \dots, a_m$, trong đó mỗi $a_i$ là một số nguyên nằm giữa $1$ và $n$ (biểu thị một phép chèn lên đỉnh của ngăn xếp $a_i$). Chẳng hạn, dãy $1, 1, 2, 2, 1$ có nghĩa là hai phép chèn vào ngăn xếp 1, tiếp theo là hai phép chèn vào ngăn xếp 2, rồi tiếp theo là một phép chèn nữa vào ngăn xếp 1. Chúng ta có thể coi mỗi một trong số $n^m$ đặc tả khả dĩ $a_1, a_2, \dots, a_m$ là đồng khả năng, và khi đó chúng ta có thể hỏi về số lần trung bình cần phải di chuyển một từ nhớ từ vị trí này sang vị trí khác trong suốt các thao tác dồn bộ nhớ khi toàn bộ bảng được xây dựng. Đối với thuật toán đầu tiên, bắt đầu với toàn bộ không gian trống được giao cho ngăn xếp thứ $n$, câu hỏi này được phân tích trong bài tập 9. Chúng ta tìm được số lượng trung bình các phép di chuyển cần thiết là

$$\frac{1}{2}\biggl(1 - \frac{1}{n}\biggr)\binom{m}{2}. \tag{14}$$

Như vậy, đúng như ta có thể dự đoán, số lượng phép di chuyển về cơ bản tỷ lệ thuận với *bình phương* số lần các bảng phát triển. Điều tương tự cũng đúng nếu các ngăn xếp riêng lẻ không đồng khả năng (xem bài tập 10).

Bài học rút ra ở đây dường như là sẽ có một số lượng rất lớn các phép di chuyển được thực hiện nếu một số lượng mục tương đối lớn được đưa vào các bảng. Đây là cái giá mà chúng ta phải trả cho khả năng đóng gói chặt chẽ một số lượng lớn các bảng tuần tự lại với nhau. Chưa có lý thuyết nào được phát triển để phân tích hành vi trung bình

<!-- [Vol. 1 | Book Page 251 | PDF Page 267] -->

của Thuật toán G, và ít có khả năng một mô hình đơn giản nào lại có thể mô tả được các đặc trưng của những bảng thực tế trong một môi trường như vậy. Tuy nhiên, bài tập 18 cung cấp một sự đảm bảo cho trường hợp xấu nhất rằng thời gian chạy sẽ không quá tệ nếu bộ nhớ không bị quá đầy.

Kinh nghiệm cho thấy khi bộ nhớ chỉ mới đầy một nửa (tức là khi không gian còn trống bằng một nửa tổng không gian), chúng ta cần rất ít sự sắp xếp lại các bảng với Thuật toán G. Điều quan trọng có lẽ là thuật toán hoạt động tốt trong trường hợp đầy một nửa và ít nhất nó vẫn đưa ra kết quả đúng trong trường hợp gần đầy.

Nhưng chúng ta hãy suy nghĩ kỹ hơn về trường hợp gần đầy. Khi các bảng gần như lấp đầy bộ nhớ, Thuật toán R mất khá nhiều thời gian để thực hiện công việc của nó. Và tệ hơn nữa, `OVERFLOW` lại xảy ra thường xuyên hơn hẳn ngay trước khi không gian bộ nhớ bị dùng hết. Có rất ít chương trình tiến tới mức *gần* lấp đầy bộ nhớ mà lại không nhanh chóng làm tràn hoàn toàn bộ nhớ ngay sau đó; và những chương trình thực sự làm tràn bộ nhớ có lẽ sẽ lãng phí một lượng thời gian khổng lồ trong các Thuật toán G và R ngay trước khi bộ nhớ bị vượt quá giới hạn. Đáng tiếc là những chương trình chưa được gỡ lỗi xong sẽ thường xuyên làm tràn dung lượng bộ nhớ. Để tránh lãng phí toàn bộ khoảng thời gian này, một gợi ý khả dĩ là dừng Thuật toán G ở bước G3 nếu `SUM` nhỏ hơn $S_{\min}$, trong đó giá trị $S_{\min}$ do người lập trình chọn để ngăn ngừa việc dồn bộ nhớ quá mức. Khi có nhiều bảng tuần tự có kích thước thay đổi, chúng ta *không* nên kỳ vọng tận dụng được $100$ phần trăm không gian bộ nhớ trước khi bộ nhớ bị vượt quá giới hạn.

Nghiên cứu sâu hơn về Thuật toán G đã được thực hiện bởi D. S. Wise và D. C. Watson, *BIT* **16** (1976), 442–450. Xem thêm A. S. Fraenkel, *Inf. Proc. Letters* **8** (1979), 9–10, người đề xuất làm việc với từng cặp ngăn xếp phát triển hướng vào nhau.

### BÀI TẬP

**► 1.** $[15]$ Trong các thao tác hàng đợi được cho bởi $(6\text{a})$ và $(7\text{a})$, có thể có tối đa bao nhiêu mục trong hàng đợi tại cùng một thời điểm mà không xảy ra `OVERFLOW`?

**► 2.** $[22]$ Hãy tổng quát hóa phương pháp của $(6\text{a})$ và $(7\text{a})$ sao cho nó áp dụng được cho bất kỳ hàng đợi hai đầu nào có ít hơn $\texttt{M}$ phần tử. Nói cách khác, hãy đưa ra các đặc tả cho hai thao tác còn lại: "xóa khỏi cuối" và "chèn vào đầu."

**3.** $[21]$ Giả sử rằng `MIX` được mở rộng như sau: Trường $\text{I}$ của mỗi lệnh sẽ có dạng $8\text{I}_1 + \text{I}_2$, trong đó $0 \le \text{I}_1 < 8$, $0 \le \text{I}_2 < 8$. Trong hợp ngữ, người ta viết "`OP ADDRESS,I1:I2`" hoặc (như hiện tại) "`OP ADDRESS,I2`" nếu $\text{I}_1 = 0$. Ý nghĩa của nó là trước tiên thực hiện "sửa đổi địa chỉ" $\text{I}_1$ trên `ADDRESS`, sau đó thực hiện "sửa đổi địa chỉ" $\text{I}_2$ trên địa chỉ kết quả, và cuối cùng thực hiện phép toán `OP` với địa chỉ mới. Các phép sửa đổi địa chỉ được định nghĩa như sau:
- $0$: $\text{M} = \text{A}$
- $1$: $\text{M} = \text{A} + \text{rI1}$
- $2$: $\text{M} = \text{A} + \text{rI2}$
- $\dots$
- $6$: $\text{M} = \text{A} + \text{rI6}$
- $7$: $\text{M} =$ địa chỉ kết quả được xác định từ các trường "`ADDRESS,I1:I2`" tìm thấy trong vị trí $\text{A}$. Trường hợp $\text{I}_1 = \text{I}_2 = 7$ trong vị trí $\text{A}$ không được phép. (Lý do của hạn chế sau cùng này được thảo luận trong bài tập 5.)

<!-- [Vol. 1 | Book Page 252 | PDF Page 268] -->

Ở đây $\text{A}$ biểu thị địa chỉ trước thao tác, và $\text{M}$ biểu thị địa chỉ kết quả sau phép sửa đổi địa chỉ. Trong mọi trường hợp, kết quả là không xác định nếu giá trị của $\text{M}$ không vừa trong hai byte và một dấu. Thời gian thực thi tăng thêm một đơn vị cho mỗi thao tác "định địa chỉ gián tiếp" (sửa đổi $7$) được thực hiện.

Lấy một ví dụ không tầm thường, giả sử rằng vị trí $1000$ chứa "`NOP 1000,1:7`"; vị trí $1001$ chứa "`NOP 1000,2`"; và các thanh ghi chỉ số $1$ và $2$ lần lượt chứa $1$ và $2$. Khi đó lệnh "`LDA 1000,7:2`" tương đương với "`LDA 1004`", bởi vì

$$\texttt{1000,7:2} = (\texttt{1000,1:7})\texttt{,2} = (\texttt{1001,7})\texttt{,2} = (\texttt{1000,2})\texttt{,2} = \texttt{1002,2} = \texttt{1004}.$$

- a) Sử dụng tính năng định địa chỉ gián tiếp này (nếu cần), hãy chỉ ra cách đơn giản hóa đoạn mã ở vế phải của $(8)$ sao cho tiết kiệm được hai lệnh cho mỗi lần tham chiếu tới bảng. Đoạn mã của bạn nhanh hơn $(8)$ bao nhiêu?
- b) Giả sử có một số bảng mà địa chỉ cơ sở của chúng được lưu trữ tại các vị trí $\texttt{BASE} + 1, \texttt{BASE} + 2, \texttt{BASE} + 3, \dots$; làm thế nào có thể sử dụng tính năng định địa chỉ gián tiếp để đưa phần tử thứ `I` của bảng thứ `J` vào thanh ghi A chỉ trong một lệnh, giả sử rằng `I` nằm trong rI1 và `J` nằm trong rI2?
- c) Hiệu ứng của lệnh "`ENT4 X,7`" là gì, giả sử rằng trường $(3:3)$ tại vị trí `X` bằng không?

**4.** $[25]$ Giả sử rằng `MIX` đã được mở rộng như trong bài tập 3. Hãy chỉ ra cách đưa ra một *lệnh duy nhất* (cộng với các hằng số phụ trợ) cho mỗi hành động sau đây:
- a) Lặp vô hạn vì việc định địa chỉ gián tiếp không bao giờ kết thúc.
- b) Đưa vào thanh ghi A giá trị $\texttt{LINK(LINK(}x\texttt{))}$, trong đó giá trị của biến liên kết $x$ được lưu trữ trong trường $(0:2)$ của vị trí có địa chỉ ký hiệu là `X`, giá trị của $\texttt{LINK(}x\texttt{)}$ được lưu trữ trong trường $(0:2)$ của vị trí $x$, v.v., giả sử rằng các trường $(3:3)$ tại những vị trí này đều bằng không.
- c) Đưa vào thanh ghi A giá trị $\texttt{LINK(LINK(LINK(}x\texttt{)))}$, dưới những giả định giống như trong (b).
- d) Đưa vào thanh ghi A nội dung của vị trí $\text{rI1} + \text{rI2} + \text{rI3} + \text{rI4} + \text{rI5} + \text{rI6}$.
- e) Nhân bốn giá trị hiện tại của rI6.

**► 5.** $[35]$ Sự mở rộng của `MIX` được đề xuất trong bài tập 3 có một hạn chế đáng tiếc là "`7:7`" không được phép xuất hiện trong một vị trí được định địa chỉ gián tiếp.
- a) Hãy đưa ra một ví dụ để chỉ ra rằng, nếu không có hạn chế này, phần cứng của `MIX` có lẽ sẽ buộc phải có khả năng duy trì một ngăn xếp nội bộ dài gồm các mục ba-bit. (Đây sẽ là phần cứng đắt đỏ đến mức không thể chấp nhận được, ngay cả đối với một máy tính thần thoại như `MIX`.)
- b) Hãy giải thích tại sao một ngăn xếp như vậy lại không cần thiết dưới hạn chế hiện tại; nói cách khác, hãy thiết kế một thuật toán mà bằng cách đó phần cứng của máy tính có thể thực hiện các phép sửa đổi địa chỉ mong muốn mà không cần thêm nhiều dung lượng thanh ghi.
- c) Hãy đưa ra một hạn chế nhẹ nhàng hơn so với hạn chế của bài tập 3 đối với việc sử dụng `7:7` sao cho giảm bớt được những khó khăn của bài tập 4(c), mà vẫn có thể được cài đặt với chi phí rẻ trong phần cứng máy tính.

**6.** $[10]$ Bắt đầu với cấu hình bộ nhớ được hiển thị trong Hình 4, hãy xác định xem dãy thao tác nào sau đây gây ra tràn trên (*overflow*) hoặc tràn dưới (*underflow*):

$$\text{(a) } \text{I}_1; \quad \text{(b) } \text{I}_2; \quad \text{(c) } \text{I}_3; \quad \text{(d) } \text{I}_4\text{I}_4\text{I}_4\text{I}_4\text{I}_4; \quad \text{(e) } \text{D}_2\text{D}_2\text{I}_2\text{I}_2\text{I}_2.$$

**7.** $[12]$ Bước G4 của Thuật toán G chỉ định một phép chia cho đại lượng `INC`. Liệu `INC` có bao giờ bằng không tại thời điểm đó trong thuật toán hay không?

**► 8.** $[26]$ Hãy giải thích cách sửa đổi $(9)$, $(10)$, và các thuật toán dồn bộ nhớ cho trường hợp một hoặc nhiều danh sách là hàng đợi được xử lý theo kiểu vòng như trong $(6\text{a})$ và $(7\text{a})$.

<!-- [Vol. 1 | Book Page 253 | PDF Page 269] -->

**► 9.** $[M27]$ Sử dụng mô hình toán học được mô tả ở gần cuối bài học, hãy chứng minh rằng công thức $(14)$ chính là số lượng phép di chuyển kỳ vọng. (Lưu ý rằng dãy $1, 1, 4, 2, 3, 1, 2, 4, 2, 1$ chỉ định $0 + 0 + 0 + 1 + 1 + 3 + 2 + 0 + 3 + 6 = 16$ phép di chuyển.)

**10.** $[M28]$ Hãy sửa đổi mô hình toán học của bài tập 9 sao cho một số bảng được kỳ vọng sẽ lớn hơn những bảng khác: Gọi $p_k$ là xác suất để $a_j = k$, với $1 \le j \le m$, $1 \le k \le n$. Như vậy $p_1 + p_2 + \dots + p_n = 1$; bài tập trước đã xem xét trường hợp đặc biệt $p_k = 1/n$ với mọi $k$. Hãy xác định số lượng phép di chuyển kỳ vọng, giống như trong công thức $(14)$, cho trường hợp tổng quát hơn này. Người ta có thể sắp xếp lại thứ tự tương đối của $n$ danh sách sao cho các danh sách được kỳ vọng dài hơn được đặt ở bên phải (hoặc ở bên trái) của các danh sách được kỳ vọng ngắn hơn; thứ tự tương đối nào cho $n$ danh sách sẽ làm cực tiểu hóa số lượng phép di chuyển kỳ vọng, dựa trên $p_1, p_2, \dots, p_n$?

**11.** $[M30]$ Hãy tổng quát hóa lập luận của bài tập 9 sao cho $t$ phép chèn đầu tiên vào bất kỳ ngăn xếp nào không gây ra sự dịch chuyển nào, trong khi các phép chèn tiếp theo không bị ảnh hưởng. Như vậy nếu $t = 2$, dãy trong bài tập 9 chỉ định $0 + 0 + 0 + 0 + 0 + 3 + 0 + 0 + 3 + 6 = 12$ phép di chuyển. Tổng số phép di chuyển trung bình dưới giả định này là bao nhiêu? [Đây là một xấp xỉ cho hành vi của thuật toán khi mỗi ngăn xếp bắt đầu với $t$ chỗ trống có sẵn.]

**12.** $[M28]$ Ưu điểm của việc cho hai bảng cùng tồn tại trong bộ nhớ bằng cách phát triển hướng vào nhau, thay vì giữ chúng trong các vùng độc lập có giới hạn riêng biệt, có thể được ước lượng định lượng (ở một mức độ nhất định) như sau. Hãy sử dụng mô hình của bài tập 9 với $n = 2$; đối với mỗi dãy trong số $2^m$ dãy đồng xác suất $a_1, a_2, \dots, a_m$, giả sử có $k_1$ số $1$ và $k_2$ số $2$. (Ở đây $k_1$ và $k_2$ là kích thước tương ứng của hai bảng sau khi bộ nhớ đầy. Chúng ta có thể chạy thuật toán với $m = k_1 + k_2$ vị trí khi hai bảng kề nhau, thay vì $2 \max(k_1, k_2)$ vị trí để đạt được cùng hiệu quả với hai bảng tách biệt.)

Giá trị trung bình của $\max(k_1, k_2)$ là bao nhiêu?

**13.** $[HM42]$ Giá trị $\max(k_1, k_2)$ được khảo sát trong bài tập 12 sẽ còn lớn hơn nữa nếu những biến động lớn hơn trong các bảng được đưa vào bằng cách cho phép các phép *xóa* ngẫu nhiên cũng như các phép chèn ngẫu nhiên. Giả sử chúng ta thay đổi mô hình sao cho với xác suất $p$, giá trị phần tử dãy $a_j$ được hiểu là một phép xóa thay vì một phép chèn; quá trình tiếp tục cho đến khi $k_1 + k_2$ (tổng số vị trí bảng đang được sử dụng) bằng $m$. Một phép xóa khỏi một danh sách rỗng không gây ra hiệu ứng gì.

Chẳng hạn, nếu $m = 4$, có thể chứng minh rằng chúng ta thu được phân phối xác suất sau đây khi quá trình dừng lại:

$$\begin{array}{rccccc}
(k_1, k_2) = & (0, 4) & (1, 3) & (2, 2) & (3, 1) & (4, 0) \\[6pt]
\text{với xác suất} & \dfrac{1}{16 - 12p + 4p^2}, & \dfrac{1}{4}, & \dfrac{6 - 6p + 2p^2}{16 - 12p + 4p^2}, & \dfrac{1}{4}, & \dfrac{1}{16 - 12p + 4p^2}.
\end{array}$$

Như vậy khi $p$ tăng lên, độ chênh lệch giữa $k_1$ và $k_2$ có xu hướng tăng lên. Không khó để chứng minh rằng ở giới hạn khi $p$ tiến tới $1$, phân phối của $k_1$ về cơ bản trở thành phân phối đều, và giá trị kỳ vọng giới hạn của $\max(k_1, k_2)$ bằng đúng $\frac{3}{4}m + \frac{1}{4m}[m \text{ lẻ}]$. Hành vi này khá khác biệt so với hành vi trong bài tập trước (khi $p = 0$); tuy nhiên, nó có thể không quá quan trọng, bởi vì khi $p$ tiến tới $1$, lượng thời gian cần thiết để kết thúc quá trình sẽ nhanh chóng tiến tới vô cùng. Bài toán đặt ra trong bài tập này là khảo sát sự phụ thuộc của $\max(k_1, k_2)$ vào $p$ và $m$, đồng thời xác định các công thức tiệm cận cho $p$ cố định (chẳng hạn $p = \frac{1}{3}$) khi $m$ tiến tới vô cùng. Trường hợp $p = \frac{1}{2}$ đặc biệt thú vị.

<!-- [Vol. 1 | Book Page 254 | PDF Page 270] -->

**14.** $[HM43]$ Hãy tổng quát hóa kết quả của bài tập 12 cho $n \ge 2$ bất kỳ, bằng cách chứng minh rằng khi $n$ cố định và $m$ tiến tới vô cùng, đại lượng

$$\frac{m!}{n^m} \sum_{\substack{k_1 + k_2 + \dots + k_n = m \\ k_1, k_2, \dots, k_n \ge 0}} \frac{\max(k_1, k_2, \dots, k_n)}{k_1!\,k_2!\dots k_n!}$$

có dạng tiệm cận $m/n + c_n\sqrt{m} + O(1)$. Hãy xác định các hằng số $c_2, c_3, c_4,$ và $c_5$.

**15.** $[40]$ Sử dụng phương pháp Monte Carlo, hãy mô phỏng hành vi của Thuật toán G dưới các phân phối chèn và xóa khác nhau. Các thực nghiệm của bạn hàm ý điều gì về tính hiệu quả của Thuật toán G? Hãy so sánh hiệu năng của nó với thuật toán đã nêu trước đó vốn dịch chuyển lên và xuống từng nút một mỗi lần.

**16.** $[20]$ Bài học đã minh họa cách bố trí hai ngăn xếp sao cho chúng phát triển hướng vào nhau, nhờ đó tận dụng hiệu quả một vùng nhớ chung. Liệu hai *hàng đợi*, hoặc một ngăn xếp và một hàng đợi, có thể sử dụng một vùng nhớ chung với cùng hiệu quả như vậy hay không?

**17.** $[30]$ Nếu $\sigma$ là một dãy bất kỳ gồm các phép chèn và xóa chẳng hạn như $(12)$, gọi $s_0(\sigma)$ là số lần tràn ngăn xếp xảy ra khi phương pháp đơn giản của Hình 4 được áp dụng cho $\sigma$ với các điều kiện ban đầu $(11)$, và gọi $s_1(\sigma)$ là số lần tràn tương ứng đối với các điều kiện ban đầu khác chẳng hạn như $(13)$. Hãy chứng minh rằng $s_0(\sigma) \le s_1(\sigma) + \text{L}_\infty - \text{L}_0$.

**► 18.** $[M30]$ Hãy chứng minh rằng tổng thời gian chạy cho bất kỳ dãy gồm $m$ phép chèn và/hoặc xóa nào bằng các Thuật toán G và R là $O\bigl(m + n\sum_{k=1}^m \alpha_k / (1 - \alpha_k)\bigr)$, trong đó $\alpha_k$ là tỷ lệ bộ nhớ bị chiếm chỗ ở lần dồn bộ nhớ gần nhất trước thao tác thứ $k$; $\alpha_k = 0$ trước lần dồn bộ nhớ đầu tiên. (Do đó nếu bộ nhớ không bao giờ đầy quá, chẳng hạn, $90\%$, thì mỗi thao tác tốn tối đa $O(n)$ đơn vị thời gian theo nghĩa khấu hao, bất kể tổng kích thước bộ nhớ là bao nhiêu.) Giả sử rằng $\text{L}_\infty - \text{L}_0 \ge n^2$.

**► 19.** $[16]$ (*Đánh chỉ số từ gốc 0.*) Những lập trình viên giàu kinh nghiệm đều hiểu rằng nhìn chung sẽ khôn ngoan hơn nếu ký hiệu các phần tử của một danh sách tuyến tính bằng $\texttt{X[0]}, \texttt{X[1]}, \dots, \texttt{X[}n - 1\texttt{]}$, thay vì sử dụng ký hiệu truyền thống $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[}n\texttt{]}$. Khi đó, chẳng hạn, địa chỉ cơ sở $\text{L}_0$ trong $(1)$ sẽ trỏ tới ô nhớ nhỏ nhất của mảng.

Hãy viết lại các phương pháp chèn và xóa $(2\text{a})$, $(3\text{a})$, $(6\text{a})$, và $(7\text{a})$ cho ngăn xếp và hàng đợi sao cho chúng tuân theo quy ước này. Nói cách khác, hãy thay đổi chúng sao cho các phần tử danh sách sẽ xuất hiện trong mảng $\texttt{X[0]}, \texttt{X[1]}, \dots, \texttt{X[M} - 1\texttt{]}$, thay vì $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[M]}$.
