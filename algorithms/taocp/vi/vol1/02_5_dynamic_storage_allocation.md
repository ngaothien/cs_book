<!-- [Vol. 1 | Book Page 435 | PDF Page 451] -->

## 2.5. CẤP PHÁT BỘ NHỚ ĐỘNG

CHÚNG TA ĐÃ THẤY cách việc sử dụng các liên kết hàm ý rằng các cấu trúc dữ liệu không nhất thiết phải nằm tuần tự trong bộ nhớ; một số bảng có thể co giãn độc lập với nhau trong một vùng bộ nhớ dùng chung. Tuy nhiên, các thảo luận của chúng ta từ trước đến nay luôn ngầm giả định rằng mọi nút đều có cùng kích thước — rằng mỗi nút đều chiếm một số lượng ô nhớ cố định nào đó.

Đối với rất nhiều ứng dụng, người ta có thể tìm được một sự thỏa hiệp thích hợp sao cho một kích thước nút đồng nhất thực sự được sử dụng cho mọi cấu trúc (chẳng hạn, xem bài tập 2). Thay vì chỉ đơn giản lấy kích thước tối đa cần thiết và gây lãng phí không gian ở các nút nhỏ hơn, người ta thường chọn một kích thước nút khá nhỏ và áp dụng thứ có thể gọi là *triết lý bộ nhớ liên kết* cổ điển: “Nếu không đủ chỗ cho thông tin ở đây, ta hãy đặt nó ở một nơi khác và cài một liên kết trỏ tới đó.”

Tuy nhiên, đối với rất nhiều ứng dụng khác, một kích thước nút duy nhất là không hợp lý; chúng ta thường mong muốn có các nút với kích thước biến đổi cùng chia sẻ một vùng bộ nhớ chung. Nói theo cách khác, chúng ta cần các thuật toán để đặt chỗ (reserving) và giải phóng (freeing) các khối bộ nhớ có kích thước biến đổi từ một vùng lưu trữ lớn hơn, trong đó các khối này phải bao gồm các ô nhớ liên tiếp nhau. Các kỹ thuật như vậy thường được gọi là các thuật toán *cấp phát bộ nhớ động* (dynamic storage allocation).

Đôi khi, thường là trong các chương trình mô phỏng, chúng ta cần cấp phát bộ nhớ động cho các nút có kích thước khá nhỏ (chẳng hạn từ một đến mười từ máy); và vào những lúc khác, thường là trong các hệ điều hành, chúng ta lại chủ yếu làm việc với những khối thông tin khá lớn. Hai quan điểm này dẫn đến những cách tiếp cận hơi khác nhau đối với việc cấp phát bộ nhớ động, mặc dù các phương pháp có rất nhiều điểm chung. Để thống nhất thuật ngữ giữa hai cách tiếp cận này, chúng ta nhìn chung sẽ sử dụng các thuật ngữ *khối* (block) và *vùng* (area) thay vì “nút” trong mục này, để chỉ một tập hợp các ô nhớ liền kề nhau.

Một số tác giả từ khoảng năm 1975 đã bắt đầu gọi kho bộ nhớ khả dụng là một “đống” (heap). Nhưng trong bộ sách hiện tại, chúng ta sẽ chỉ sử dụng từ đó theo nghĩa truyền thống hơn của nó liên quan đến hàng đợi ưu tiên (xem Mục 5.2.3).

**A. Đặt chỗ (Reservation).** Hình 42 hiển thị một *bản đồ bộ nhớ* (memory map) hay “bàn cờ” điển hình, một biểu đồ cho thấy trạng thái hiện tại của một kho bộ nhớ nào đó. Trong trường hợp này, bộ nhớ được hiển thị phân hoạch thành 53 khối lưu trữ đã được “đặt chỗ” (reserved), tức là đang được sử dụng, xen kẽ với 21 khối “tự do” (free) hay “khả dụng” (available) hiện không được sử dụng. Sau khi việc cấp phát bộ nhớ động đã hoạt động được một thời gian, bộ nhớ máy tính có lẽ sẽ trông giống như thế này. Bài toán đầu tiên của chúng ta là trả lời hai câu hỏi:

a) Sự phân hoạch không gian khả dụng này sẽ được biểu diễn bên trong máy tính như thế nào?
b) Cho trước một biểu diễn như vậy của các không gian khả dụng, đâu là thuật toán tốt để tìm một khối gồm $n$ ô nhớ tự do liên tiếp và đặt chỗ chúng?

Câu trả lời cho câu hỏi (a) tất nhiên là lưu giữ một *danh sách* các không gian khả dụng ở đâu đó; việc này hầu như luôn được thực hiện tốt nhất bằng cách sử dụng *chính* không gian khả dụng đó để chứa một danh sách như vậy. (Một ngoại lệ là trường hợp khi chúng ta đang cấp phát lưu trữ cho một tệp trên đĩa hoặc bộ nhớ khác mà thời gian truy cập không đồng nhất làm cho việc duy trì một thư mục không gian khả dụng riêng biệt trở nên tốt hơn.)

<!-- [Vol. 1 | Book Page 436 | PDF Page 452] -->

![Hình 42. Một bản đồ bộ nhớ.](../../assets/vol1/fig_02_42_memory_map.png)

**Hình 42.** Một bản đồ bộ nhớ.

Như vậy, chúng ta có thể *liên kết với nhau* các phân đoạn khả dụng: Từ máy đầu tiên của mỗi vùng lưu trữ tự do có thể chứa kích thước của khối đó và địa chỉ của vùng tự do kế tiếp. Các khối tự do có thể được liên kết với nhau theo thứ tự kích thước tăng dần hoặc giảm dần, hoặc theo thứ tự địa chỉ bộ nhớ, hoặc theo thứ tự về cơ bản là ngẫu nhiên.

Chẳng hạn, hãy xét Hình 42, minh họa một bộ nhớ gồm 131.072 từ máy, được đánh địa chỉ từ 0 đến 131071. Nếu chúng ta liên kết các khối khả dụng với nhau theo thứ tự vị trí ô nhớ, chúng ta sẽ có một biến `AVAIL` trỏ tới khối tự do đầu tiên (trong trường hợp này `AVAIL` sẽ bằng 0), và các khối khác sẽ được biểu diễn như sau:

$$
\begin{array}{rrrl}
\textit{địa chỉ} & \texttt{SIZE} & \texttt{LINK} & \\[2pt]
0 & 101 & 632 & \\
632 & 42 & 1488 & \\
\vdots & \vdots & \vdots & \text{[17 mục tương tự]} \\
73654 & 1909 & 77519 & \\
77519 & 53553 & \Lambda & \text{[dấu hiệu đặc biệt cho liên kết cuối]}
\end{array}
$$

Như vậy các ô nhớ từ 0 đến 100 tạo thành khối khả dụng đầu tiên; sau các vùng đã đặt chỗ 101–290 và 291–631 hiển thị trong Hình 42, chúng ta có thêm không gian tự do tại các ô nhớ 632–673; v.v.

Đối với câu hỏi (b), nếu chúng ta cần $n$ từ máy liên tiếp, rõ ràng chúng ta phải định vị một khối nào đó gồm $m \ge n$ từ máy khả dụng và giảm kích thước của nó xuống còn $m - n$. (Hơn nữa, khi $m = n$, chúng ta cũng phải xóa khối này khỏi danh sách.) Có thể có nhiều khối chứa từ $n$ ô nhớ trở lên, và do đó câu hỏi đặt ra là, nên chọn vùng *nào*?

Hai câu trả lời chính cho câu hỏi này tự khắc nảy ra: Chúng ta có thể sử dụng *phương pháp vừa khít nhất* (best-fit method) hoặc *phương pháp vừa đầu tiên* (first-fit method). Trong trường hợp thứ nhất, chúng ta quyết định chọn một vùng có $m$ ô nhớ, trong đó $m$ là giá trị nhỏ nhất hiện có mà lớn hơn hoặc bằng $n$. Điều này có thể đòi hỏi phải tìm kiếm toàn bộ danh sách không gian khả dụng trước khi có thể đưa ra quyết định. Mặt khác, phương pháp vừa đầu tiên chỉ đơn giản chọn vùng đầu tiên bắt gặp có $\ge n$ từ máy.

Về mặt lịch sử, phương pháp vừa khít nhất đã được sử dụng rộng rãi trong suốt nhiều năm; đây tự nhiên có vẻ là một chủ trương tốt vì nó dành dụm các vùng khả dụng lớn hơn

<!-- [Vol. 1 | Book Page 437 | PDF Page 453] -->

cho một thời điểm sau này khi có thể cần đến chúng. Nhưng có thể nêu ra một số phản biện đối với kỹ thuật vừa khít nhất: Nó khá chậm, vì nó bao hàm một cuộc tìm kiếm khá dài; nếu phương pháp vừa khít nhất không vượt trội hơn hẳn phương pháp vừa đầu tiên vì những lý do khác, thì thời gian tìm kiếm tăng thêm này là không đáng công. Quan trọng hơn, phương pháp vừa khít nhất có xu hướng làm tăng số lượng các khối rất nhỏ, và sự sinh sôi của các khối nhỏ thường là điều không mong muốn. Có những tình huống nhất định trong đó kỹ thuật vừa đầu tiên tỏ ra tốt hơn rõ rệt so với phương pháp vừa khít nhất; chẳng hạn, giả sử chúng ta chỉ có hai vùng bộ nhớ khả dụng, có kích thước 1300 và 1200, và giả sử tiếp theo có các yêu cầu xin cấp phát các khối có kích thước 1000, 1100, và 250:

$$
\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}c}
\textit{yêu cầu} & \textit{các vùng khả dụng,} & \textit{các vùng khả dụng,} \\
\textit{bộ nhớ} & \textit{vừa đầu tiên (first-fit)} & \textit{vừa khít nhất (best-fit)} \\[4pt]
\text{---} & 1300,\ 1200 & 1300,\ 1200 \\
1000 & \phantom{1}300,\ 1200 & 1300,\ \phantom{1}200 \\
1100 & \phantom{1}300,\ \phantom{1}100 & \phantom{1}200,\ \phantom{1}200 \\
\phantom{1}250 & \phantom{13}50,\ \phantom{1}100 & \text{bế tắc}
\end{array}
\tag{1}
$$

(Một ví dụ theo chiều ngược lại xuất hiện trong bài tập 7.) Vấn đề cốt lõi là không có phương pháp nào chiếm ưu thế tuyệt đối so với phương pháp kia, do đó phương pháp vừa đầu tiên đơn giản có thể được khuyến nghị sử dụng.

**Thuật toán A** (*Phương pháp vừa đầu tiên — First-fit method*). Giả sử `AVAIL` trỏ tới khối lưu trữ khả dụng đầu tiên, và giả sử rằng mỗi khối khả dụng có địa chỉ `P` đều có hai trường: `SIZE(P)`, số lượng từ máy trong khối; và `LINK(P)`, một con trỏ trỏ tới khối khả dụng kế tiếp. Con trỏ cuối cùng bằng $\Lambda$. Thuật toán này tìm kiếm và đặt chỗ một khối gồm `N` từ máy, hoặc báo cáo thất bại.

- **A1.** [Khởi tạo.] Đặt $\texttt{Q} \leftarrow \texttt{LOC(AVAIL)}$. (Xuyên suốt thuật toán chúng ta sử dụng hai con trỏ, `Q` và `P`, nhìn chung có quan hệ với nhau bởi điều kiện $\texttt{P} = \texttt{LINK(Q)}$. Chúng ta giả sử rằng $\texttt{LINK(LOC(AVAIL))} = \texttt{AVAIL}$.)
- **A2.** [Cuối danh sách?] Đặt $\texttt{P} \leftarrow \texttt{LINK(Q)}$. Nếu $\texttt{P} = \Lambda$, thuật toán kết thúc không thành công; không còn chỗ cho một khối gồm `N` từ máy liên tiếp.
- **A3.** [`SIZE` có đủ lớn không?] Nếu $\texttt{SIZE(P)} \ge \texttt{N}$, chuyển sang A4; ngược lại đặt $\texttt{Q} \leftarrow \texttt{P}$ và quay lại bước A2.
- **A4.** [Đặt chỗ `N`.] Đặt $\texttt{K} \leftarrow \texttt{SIZE(P)} - \texttt{N}$. Nếu $\texttt{K} = 0$, đặt $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P)}$ (qua đó loại bỏ một vùng rỗng khỏi danh sách); ngược lại đặt $\texttt{SIZE(P)} \leftarrow \texttt{K}$. Thuật toán kết thúc thành công, sau khi đã đặt chỗ một vùng có độ dài `N` bắt đầu tại địa chỉ $\texttt{P} + \texttt{K}$. $\blacksquare$

Thuật toán này chắc chắn là đủ trực tiếp và dễ hiểu. Tuy nhiên, có thể thực hiện một cải tiến đáng kể về tốc độ chạy của nó chỉ với một thay đổi khá nhỏ trong chiến lược. Cải tiến này khá quan trọng, và độc giả sẽ thấy rất thú vị khi tự mình khám phá ra nó mà không cần được tiết lộ bí mật trước (xem bài tập 6).

Thuật toán A có thể được sử dụng bất kể việc cấp phát lưu trữ được mong muốn cho `N` nhỏ hay `N` lớn. Tuy nhiên, hãy tạm thời giả sử rằng chúng ta chủ yếu quan tâm đến các giá trị *lớn* của `N`. Khi đó hãy chú ý chuyện gì sẽ xảy ra khi `SIZE(P)` bằng $\texttt{N} + 1$ trong thuật toán đó: Chúng ta đi đến bước A4 và giảm `SIZE(P)` xuống còn 1. Nói cách khác, một

<!-- [Vol. 1 | Book Page 438 | PDF Page 454] -->

khối khả dụng có kích thước bằng 1 vừa mới được tạo ra; khối này nhỏ đến mức hầu như vô dụng, và nó chỉ làm tắc nghẽn hệ thống. Chúng ta lẽ ra đã ở trong tình trạng tốt hơn nếu đặt chỗ luôn toàn bộ khối gồm $\texttt{N} + 1$ từ máy đó, thay vì tiết kiệm một từ máy dư ra; thường sẽ tốt hơn nếu tiêu tốn thêm một vài từ máy bộ nhớ để tránh phải xử lý những chi tiết vụn vặt không quan trọng. Những nhận xét tương tự cũng áp dụng cho các khối gồm $\texttt{N} + \texttt{K}$ từ máy khi `K` rất nhỏ.

Nếu chúng ta cho phép khả năng đặt chỗ nhiều hơn `N` từ máy một chút, sẽ cần phải ghi nhớ xem có bao nhiêu từ máy đã được đặt chỗ, để sau này khi khối này trở lại trạng thái khả dụng thì toàn bộ tập hợp gồm $\texttt{N} + \texttt{K}$ từ máy được giải phóng. Khối lượng công việc ghi chép sổ sách tăng thêm này có nghĩa là chúng ta đang phải chiếm giữ không gian trong *mọi* khối chỉ để làm cho hệ thống hiệu quả hơn trong một số hoàn cảnh nhất định khi tìm thấy một chỗ vừa khít; vì vậy chiến lược này dường như không đặc biệt hấp dẫn. Tuy nhiên, một *từ điều khiển* (control word) đặc biệt nằm ở từ máy đầu tiên của mỗi khối có kích thước biến đổi thường lại hóa ra là đáng mong muốn vì những lý do khác, và do đó thường không có gì là vô lý khi kỳ vọng trường `SIZE` hiện diện ở từ máy đầu tiên của tất cả các khối, bất kể chúng đang khả dụng hay đã được đặt chỗ.

Theo đúng các quy ước này, chúng ta sẽ sửa đổi bước A4 ở trên thành như sau:

- **A4$'$.** [Đặt chỗ $\ge \texttt{N}$.] Đặt $\texttt{K} \leftarrow \texttt{SIZE(P)} - \texttt{N}$. Nếu $\texttt{K} < c$ (trong đó $c$ là một hằng số dương nhỏ được chọn để phản ánh lượng lưu trữ mà chúng ta sẵn lòng hy sinh vì lợi ích tiết kiệm thời gian), đặt $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P)}$ và $\texttt{L} \leftarrow \texttt{P}$. Ngược lại đặt $\texttt{SIZE(P)} \leftarrow \texttt{K}$, $\texttt{L} \leftarrow \texttt{P} + \texttt{K}$, $\texttt{SIZE(L)} \leftarrow \texttt{N}$. Thuật toán kết thúc thành công, sau khi đã đặt chỗ một vùng có độ dài từ `N` trở lên bắt đầu tại địa chỉ `L`.

Một giá trị cho hằng số $c$ vào khoảng 8 hoặc 10 được gợi ý sử dụng, mặc dù có rất ít lý thuyết hay bằng chứng thực nghiệm tồn tại để so sánh giá trị này với các lựa chọn khác. Khi phương pháp vừa khít nhất được sử dụng, phép kiểm tra $\texttt{K} < c$ thậm chí còn *quan trọng hơn* so với trong phương pháp vừa đầu tiên, bởi vì các trường hợp vừa khít (các giá trị nhỏ của `K`) có khả năng xảy ra cao hơn rất nhiều, và số lượng các khối khả dụng cần phải được giữ ở mức nhỏ nhất có thể đối với thuật toán đó.

**B. Giải phóng (Liberation).** Bây giờ chúng ta hãy xét bài toán ngược lại: Chúng ta nên hoàn trả các khối về danh sách không gian khả dụng như thế nào khi chúng không còn cần thiết nữa?

Có lẽ người ta dễ bị cám dỗ gạt bỏ bài toán này bằng cách sử dụng thu gom rác (xem Mục 2.3.5); chúng ta có thể tuân theo một chủ trương là cứ việc không làm gì cả cho đến khi hết sạch không gian, rồi sau đó tìm kiếm tất cả các vùng hiện đang được sử dụng và tạo lập một danh sách `AVAIL` mới.

Tuy nhiên, ý tưởng thu gom rác không được khuyến nghị cho mọi ứng dụng. Trước hết, chúng ta cần một cách sử dụng con trỏ khá “kỷ luật” nếu muốn có thể đảm bảo rằng tất cả các vùng hiện đang được sử dụng sẽ dễ dàng được định vị, và mức độ kỷ luật này thường thiếu vắng trong các ứng dụng được xem xét ở đây. Thứ hai, như chúng ta đã thấy trước đó, quá trình thu gom rác có xu hướng chạy chậm khi bộ nhớ gần đầy.

Có một lý do khác quan trọng hơn giải thích tại sao thu gom rác không thỏa đáng, xuất phát từ một hiện tượng chưa từng đối mặt với chúng ta trong phần thảo luận trước đây về kỹ thuật này: Giả sử rằng có hai vùng bộ nhớ liền kề nhau, cả hai

<!-- [Vol. 1 | Book Page 439 | PDF Page 455] -->

đều đang khả dụng, nhưng do triết lý thu gom rác nên một trong hai vùng đó (được hiển thị tô bóng) không nằm trong danh sách `AVAIL`.

![Sơ đồ bộ nhớ (2)](../../assets/vol1/fig_02_5_eq2.png)

$$
\tag{2}
$$

Trong sơ đồ này, các vùng được tô bóng đậm ở ngoài cùng bên trái và bên phải là không khả dụng. Bây giờ chúng ta có thể đặt chỗ một phần của vùng được biết là đang khả dụng:

![Sơ đồ bộ nhớ (3)](../../assets/vol1/fig_02_5_eq3.png)

$$
\tag{3}
$$

Nếu việc thu gom rác diễn ra tại thời điểm này, chúng ta sẽ có hai vùng tự do tách rời nhau,

![Sơ đồ bộ nhớ (4)](../../assets/vol1/fig_02_5_eq4.png)

$$
\tag{4}
$$

Ranh giới giữa các vùng khả dụng và các vùng đã đặt chỗ có xu hướng tự duy trì dai dẳng, và khi thời gian trôi đi tình hình càng lúc càng trở nên tồi tệ hơn. Nhưng nếu chúng ta sử dụng triết lý hoàn trả các khối về danh sách `AVAIL` ngay khi chúng vừa trở nên tự do, *và gộp các vùng khả dụng liền kề lại với nhau*, thì chúng ta đã gộp (2) thành

![Sơ đồ bộ nhớ (5)](../../assets/vol1/fig_02_5_eq5.png)

$$
\tag{5}
$$

và chúng ta sẽ thu được

![Sơ đồ bộ nhớ (6)](../../assets/vol1/fig_02_5_eq6.png)

$$
\tag{6}
$$

tốt hơn rất nhiều so với (4). Hiện tượng này làm cho kỹ thuật thu gom rác để lại bộ nhớ bị phân mảnh vụn vặt hơn mức đáng lẽ phải thế.

Để loại bỏ khó khăn này, chúng ta có thể sử dụng thu gom rác kết hợp với quá trình *nén gọn bộ nhớ* (compacting memory), nghĩa là di chuyển tất cả các khối đã đặt chỗ về các ô nhớ liên tiếp nhau, sao cho tất cả các khối khả dụng đều tụ họp lại với nhau bất cứ khi nào việc thu gom rác được thực hiện. Thuật toán cấp phát lúc này trở nên hoàn toàn tầm thường nếu đem đối chiếu với Thuật toán A, bởi vì chỉ có duy nhất một khối khả dụng tại mọi thời điểm. Mặc dù kỹ thuật này tiêu tốn thời gian để sao chép lại tất cả các ô nhớ đang được sử dụng, và để thay đổi giá trị của các trường liên kết bên trong đó, nó vẫn có thể được áp dụng với hiệu quả hợp lý khi có sự sử dụng con trỏ một cách kỷ luật, và khi có một trường liên kết dự phòng trong mỗi khối để các thuật toán thu gom rác sử dụng. (Xem bài tập 33.)

Vì nhiều ứng dụng không đáp ứng được các yêu cầu về tính khả thi của việc thu gom rác, nên bây giờ chúng ta sẽ nghiên cứu các phương pháp hoàn trả các khối bộ nhớ về danh sách không gian khả dụng. Khó khăn duy nhất trong các phương pháp này là bài toán gộp khối (collapsing problem): Hai vùng tự do liền kề nhau cần phải được hợp nhất thành một. Trên thực tế, khi một vùng nằm kẹp giữa hai khối khả dụng trở nên tự do, cả ba vùng cần phải được hợp nhất lại với nhau thành một. *Bằng cách này, một sự cân bằng tốt sẽ đạt được trong bộ nhớ ngay cả khi các vùng lưu trữ liên tục được đặt chỗ và giải phóng trong suốt một khoảng thời gian dài.* (Để xem chứng minh cho sự kiện này, hãy xem “quy tắc năm mươi phần trăm” bên dưới.)

Bài toán đặt ra là xác định xem liệu các vùng ở hai bên của khối vừa được hoàn trả hiện có đang khả dụng hay không; và nếu có, chúng ta muốn cập nhật danh sách `AVAIL` một cách thích hợp. Thao tác thứ hai này thực ra khó hơn một chút so với vẻ bề ngoài của nó.

<!-- [Vol. 1 | Book Page 440 | PDF Page 456] -->

Giải pháp đầu tiên cho các vấn đề này là duy trì danh sách `AVAIL` theo thứ tự vị trí ô nhớ tăng dần.

**Thuật toán B** (*Giải phóng với danh sách đã sắp xếp*). Dưới các giả định của Thuật toán A, cùng với giả định bổ sung rằng danh sách `AVAIL` được sắp xếp theo vị trí ô nhớ (nghĩa là, nếu `P` trỏ tới một khối khả dụng và $\texttt{LINK(P)} \ne \Lambda$, thì $\texttt{LINK(P)} > \texttt{P}$), thuật toán này đưa khối gồm `N` ô nhớ liên tiếp bắt đầu tại địa chỉ `P0` vào danh sách `AVAIL`. Tất nhiên chúng ta giả định rằng không có ô nhớ nào trong số `N` ô nhớ này hiện đã ở trạng thái khả dụng.

- **B1.** [Khởi tạo.] Đặt $\texttt{Q} \leftarrow \texttt{LOC(AVAIL)}$. (Xem các nhận xét trong bước A1 ở trên.)
- **B2.** [Tiến `P`.] Đặt $\texttt{P} \leftarrow \texttt{LINK(Q)}$. Nếu $\texttt{P} = \Lambda$, hoặc nếu $\texttt{P} > \texttt{P0}$, chuyển sang B3; ngược lại đặt $\texttt{Q} \leftarrow \texttt{P}$ và lặp lại bước B2.
- **B3.** [Kiểm tra cận trên.] Nếu $\texttt{P0} + \texttt{N} = \texttt{P}$ và $\texttt{P} \ne \Lambda$, đặt $\texttt{N} \leftarrow \texttt{N} + \texttt{SIZE(P)}$ và đặt $\texttt{LINK(P0)} \leftarrow \texttt{LINK(P)}$. Ngược lại đặt $\texttt{LINK(P0)} \leftarrow \texttt{P}$.
- **B4.** [Kiểm tra cận dưới.] Nếu $\texttt{Q} + \texttt{SIZE(Q)} = \texttt{P0}$ (chúng ta giả sử rằng

$$
\texttt{SIZE(LOC(AVAIL))} = 0,
$$

  nên phép kiểm tra này luôn thất bại khi $\texttt{Q} = \texttt{LOC(AVAIL)}$), đặt $\texttt{SIZE(Q)} \leftarrow \texttt{SIZE(Q)} + \texttt{N}$ và $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P0)}$. Ngược lại đặt $\texttt{LINK(Q)} \leftarrow \texttt{P0}$, $\texttt{SIZE(P0)} \leftarrow \texttt{N}$. $\blacksquare$

Hai bước B3 và B4 thực hiện việc gộp khối như mong muốn, dựa trên sự kiện là các con trỏ $\texttt{Q} < \texttt{P0} < \texttt{P}$ là các địa chỉ bắt đầu của ba vùng khả dụng liên tiếp.

Nếu danh sách `AVAIL` không được duy trì theo thứ tự vị trí ô nhớ, độc giả có thể thấy rằng một cách tiếp cận “vét cạn” cho bài toán gộp khối sẽ đòi hỏi một cuộc tìm kiếm toàn diện qua toàn bộ danh sách `AVAIL`; Thuật toán B giảm con số này xuống còn một cuộc tìm kiếm qua khoảng *một nửa* danh sách `AVAIL` (trong bước B2) xét theo trung bình. Bài tập 11 chỉ ra cách cải biên Thuật toán B sao cho, xét theo trung bình, chỉ cần tìm kiếm qua khoảng một phần ba danh sách `AVAIL`. Nhưng hiển nhiên là khi danh sách `AVAIL` dài, tất cả các phương pháp này đều chậm hơn nhiều so với mức chúng ta mong muốn. Liệu có cách nào để đặt chỗ và giải phóng các vùng lưu trữ mà không cần phải thực hiện việc tìm kiếm sâu rộng qua danh sách `AVAIL` hay không?

Bây giờ chúng ta sẽ xem xét một phương pháp loại bỏ hoàn toàn mọi việc tìm kiếm khi hoàn trả lưu trữ và có thể được cải biên, như trong bài tập 6, để tránh hầu hết việc tìm kiếm khi đặt chỗ lưu trữ. Kỹ thuật này sử dụng một trường `TAG` ở cả hai đầu của mỗi khối, và một trường `SIZE` ở từ máy đầu tiên của mỗi khối; phần chi phí phụ trội (overhead) này là không đáng kể khi các khối có kích thước tương đối lớn đang được sử dụng, mặc dù có lẽ là một cái giá quá đắt phải trả trong những tình huống khi các khối có kích thước trung bình rất nhỏ. Một phương pháp khác được mô tả trong bài tập 19 chỉ đòi hỏi một bit trong từ máy đầu tiên của mỗi khối, với cái giá phải trả là tốn thêm một chút thời gian chạy và một chương trình hơi phức tạp hơn một chút.

Dù sao đi nữa, bây giờ chúng ta hãy giả sử rằng chúng ta không ngại thêm vào một chút thông tin điều khiển, nhằm tiết kiệm một lượng lớn thời gian so với Thuật toán B khi danh sách `AVAIL` dài. Phương pháp mà chúng ta sẽ mô tả giả định rằng mỗi khối đều có

<!-- [Vol. 1 | Book Page 441 | PDF Page 457] -->

dạng như sau:

![Định dạng khối dùng thẻ biên (7)](../../assets/vol1/fig_02_5_eq7_boundary_tags.png)

$$
\tag{7}
$$

Ý tưởng trong thuật toán sau đây là duy trì một danh sách `AVAIL` liên kết kép, sao cho các mục có thể được xóa một cách thuận tiện từ những phần ngẫu nhiên của danh sách. Trường `TAG` ở mỗi đầu của một khối có thể được dùng để điều khiển quá trình gộp khối, vì chúng ta có thể dễ dàng nhận biết liệu cả hai khối liền kề có đang khả dụng hay không.

Liên kết kép đạt được theo một cách quen thuộc, bằng cách để trường `LINK` trong từ máy thứ nhất trỏ tới khối tự do kế tiếp trong danh sách, và để trường `LINK` trong từ máy thứ hai trỏ ngược về khối trước đó; như vậy, nếu `P` là địa chỉ của một khối khả dụng, chúng ta luôn có

$$
\texttt{LINK(LINK(P)} + 1\texttt{)} = \texttt{P} = \texttt{LINK(LINK(P} + 1\texttt{))}. \tag{8}
$$

Để đảm bảo các “điều kiện biên” thích hợp, đầu danh sách được thiết lập như sau:

![Thiết lập đầu danh sách (9)](../../assets/vol1/fig_02_5_eq9_list_head.png)

$$
\tag{9}
$$

Một thuật toán đặt chỗ theo kiểu vừa đầu tiên cho kỹ thuật này có thể được thiết kế rất giống với Thuật toán A, nên chúng ta sẽ không xem xét nó ở đây (xem bài tập 12). Đặc điểm mới chính yếu của phương pháp này là cách khối nhớ có thể được giải phóng trong một khoảng thời gian về cơ bản là cố định:

**Thuật toán C** (*Giải phóng dùng thẻ biên — Liberation with boundary tags*). Giả sử rằng các khối ô nhớ có các dạng hiển thị trong (7), và giả sử rằng danh sách `AVAIL` được liên kết kép, như đã mô tả ở trên. Thuật toán này đưa khối ô nhớ bắt đầu tại địa chỉ `P0` vào danh sách `AVAIL`. Nếu kho lưu trữ khả dụng chạy từ địa chỉ $m_0$ đến $m_1$, tính cả hai đầu mút, để thuận tiện thuật toán giả định rằng

$$
\texttt{TAG(}m_0 - 1\texttt{)} = \texttt{TAG(}m_1 + 1\texttt{)} = \text{“}\texttt{+}\text{”}.
$$

- **C1.** [Kiểm tra cận dưới.] Nếu $\texttt{TAG(P0} - 1\texttt{)} = \text{“}\texttt{+}\text{”}$, chuyển sang C3.
- **C2.** [Xóa vùng bên dưới.] Đặt $\texttt{P} \leftarrow \texttt{P0} - \texttt{SIZE(P0} - 1\texttt{)}$, rồi đặt $\texttt{P1} \leftarrow \texttt{LINK(P)}$, $\texttt{P2} \leftarrow \texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P1} + 1\texttt{)} \leftarrow \texttt{P2}$, $\texttt{LINK(P2)} \leftarrow \texttt{P1}$, $\texttt{SIZE(P)} \leftarrow \texttt{SIZE(P)} + \texttt{SIZE(P0)}$, $\texttt{P0} \leftarrow \texttt{P}$.
- **C3.** [Kiểm tra cận trên.] Đặt $\texttt{P} \leftarrow \texttt{P0} + \texttt{SIZE(P0)}$. Nếu $\texttt{TAG(P)} = \text{“}\texttt{+}\text{”}$, chuyển sang C5.
- **C4.** [Xóa vùng bên trên.] Đặt $\texttt{P1} \leftarrow \texttt{LINK(P)}$, $\texttt{P2} \leftarrow \texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P1} + 1\texttt{)} \leftarrow \texttt{P2}$, $\texttt{LINK(P2)} \leftarrow \texttt{P1}$, $\texttt{SIZE(P0)} \leftarrow \texttt{SIZE(P0)} + \texttt{SIZE(P)}$, $\texttt{P} \leftarrow \texttt{P} + \texttt{SIZE(P)}$.

<!-- [Vol. 1 | Book Page 442 | PDF Page 458] -->

- **C5.** [Thêm vào danh sách `AVAIL`.] Đặt $\texttt{SIZE(P} - 1\texttt{)} \leftarrow \texttt{SIZE(P0)}$, $\texttt{LINK(P0)} \leftarrow \texttt{AVAIL}$, $\texttt{LINK(P0} + 1\texttt{)} \leftarrow \texttt{LOC(AVAIL)}$, $\texttt{LINK(AVAIL} + 1\texttt{)} \leftarrow \texttt{P0}$, $\texttt{AVAIL} \leftarrow \texttt{P0}$, $\texttt{TAG(P0)} \leftarrow \texttt{TAG(P} - 1\texttt{)} \leftarrow \text{“}\texttt{-}\text{”}$. $\blacksquare$

Các bước của Thuật toán C là hệ quả trực tiếp của bố cục lưu trữ (7); một thuật toán dài hơn đôi chút nhưng nhanh hơn một chút xuất hiện trong bài tập 15. Trong bước C5, `AVAIL` là cách viết tắt cho `LINK(LOC(AVAIL))`, như hiển thị trong (9).

**C. “Hệ thống bạn đồng hành” (The “buddy system”).** Bây giờ chúng ta sẽ nghiên cứu một cách tiếp cận khác cho việc cấp phát bộ nhớ động, thích hợp để sử dụng với các máy tính nhị phân. Phương pháp này sử dụng một bit chi phí phụ trội trong mỗi khối, và nó đòi hỏi mọi khối phải có độ dài bằng 1, 2, 4, 8, hoặc 16, v.v. Nếu một khối không dài đúng $2^k$ từ máy với một số nguyên $k$ nào đó, lũy thừa của 2 cao hơn kế tiếp sẽ được chọn và phần không gian dư ra không dùng đến sẽ được cấp phát theo đó.

Ý tưởng của phương pháp này là giữ các danh sách riêng biệt cho các khối khả dụng thuộc mỗi kích thước $2^k$, $0 \le k \le m$. Toàn bộ kho không gian bộ nhớ được cấp phát bao gồm $2^m$ từ máy, có thể giả sử là có các địa chỉ từ 0 đến $2^m - 1$. Ban đầu, toàn bộ khối gồm $2^m$ từ máy là khả dụng. Sau đó, khi cần một khối gồm $2^k$ từ máy, và nếu không có khối nào thuộc kích thước này đang khả dụng, một khối khả dụng lớn hơn sẽ được *tách* (split) thành hai phần bằng nhau; cuối cùng, một khối có đúng kích thước $2^k$ sẽ xuất hiện. Khi một khối tách thành hai (mỗi khối có kích thước bằng một nửa khối ban đầu), hai khối này được gọi là hai *bạn đồng hành* (buddies). Sau này khi cả hai khối bạn đồng hành đều trở lại trạng thái khả dụng, chúng sẽ hợp nhất trở lại thành một khối duy nhất; nhờ vậy quá trình có thể được duy trì vô thời hạn, trừ phi chúng ta cạn kiệt không gian tại một thời điểm nào đó.

Sự kiện then chốt làm nền tảng cho tính hữu dụng thực tiễn của phương pháp này là nếu chúng ta biết địa chỉ của một khối (vị trí ô nhớ của từ máy đầu tiên của nó), và nếu chúng ta cũng biết kích thước của khối đó, chúng ta sẽ biết được địa chỉ của khối bạn đồng hành của nó. Chẳng hạn, bạn đồng hành của khối có kích thước 16 bắt đầu tại địa chỉ nhị phân 101110010110000 là một khối bắt đầu tại địa chỉ nhị phân 101110010100000. Để thấy tại sao điều này luôn đúng, trước hết chúng ta nhận xét rằng khi thuật toán tiến hành, *địa chỉ của một khối có kích thước $2^k$ luôn là một bội số của $2^k$*. Nói cách khác, địa chỉ trong ký hiệu nhị phân có ít nhất $k$ chữ số 0 ở tận cùng bên phải. Nhận xét này dễ dàng được chứng minh bằng quy nạp: Nếu nó đúng với mọi khối có kích thước $2^{k+1}$, thì nó chắc chắn đúng khi một khối như vậy được chia đôi.

Do đó một khối có kích thước, chẳng hạn, 32 sẽ có địa chỉ thuộc dạng $xx\dots x00000$ (trong đó các chữ $x$ biểu diễn hoặc 0 hoặc 1); nếu nó bị tách đôi, các khối bạn đồng hành vừa mới hình thành sẽ có các địa chỉ là $xx\dots x00000$ và $xx\dots x10000$. Tổng quát, gọi $\text{buddy}_k(x) = \text{địa chỉ}$ của bạn đồng hành của khối có kích thước $2^k$ mang địa chỉ $x$; chúng ta tìm được

$$
\text{buddy}_k(x) = \begin{cases}
x + 2^k, & \text{nếu } x \bmod 2^{k+1} = 0; \\
x - 2^k, & \text{nếu } x \bmod 2^{k+1} = 2^k.
\end{cases}
\tag{10}
$$

Hàm này được tính toán dễ dàng bằng lệnh “hoặc loại trừ” — exclusive or (đôi khi được gọi là “bù có chọn lọc” hay “cộng không nhớ”) thường có trên các máy tính nhị phân; xem bài tập 28.

Hệ thống bạn đồng hành sử dụng một trường `TAG` gồm một bit trong mỗi khối:

$$
\begin{aligned}
\texttt{TAG(P)} &= 0, & &\text{nếu khối có địa chỉ }\texttt{P}\text{ đã được đặt chỗ;} \\
\texttt{TAG(P)} &= 1, & &\text{nếu khối có địa chỉ }\texttt{P}\text{ đang khả dụng.}
\end{aligned}
\tag{11}
$$

<!-- [Vol. 1 | Book Page 443 | PDF Page 459] -->

Bên cạnh trường `TAG` này vốn hiện diện trong mọi khối, các khối *khả dụng* còn có thêm hai trường liên kết, `LINKF` và `LINKB`, là các liên kết tiến và lùi thông thường của một danh sách liên kết kép; và chúng cũng có một trường `KVAL` để chỉ định $k$ khi kích thước của chúng là $2^k$. Các thuật toán bên dưới sử dụng các ô bảng `AVAIL[0]`, `AVAIL[1]`, $\dots$, `AVAIL[`$m$`]`, đóng vai trò tương ứng là đầu của các danh sách lưu trữ khả dụng có kích thước $1, 2, 4, \dots, 2^m$. Các danh sách này được liên kết kép, nên như thường lệ các đầu danh sách chứa hai con trỏ (xem Mục 2.2.5):

$$
\begin{aligned}
\texttt{AVAILF[}k\texttt{]} &= \texttt{LINKF(LOC(AVAIL[}k\texttt{]))} = \text{liên kết trỏ tới cuối danh sách }\texttt{AVAIL[}k\texttt{]}; \\
\texttt{AVAILB[}k\texttt{]} &= \texttt{LINKB(LOC(AVAIL[}k\texttt{]))} = \text{liên kết trỏ tới đầu danh sách }\texttt{AVAIL[}k\texttt{]}.
\end{aligned}
\tag{12}
$$

Ban đầu, trước khi có bất kỳ vùng lưu trữ nào được cấp phát, chúng ta có

$$
\begin{gathered}
\texttt{AVAILF[}m\texttt{]} = \texttt{AVAILB[}m\texttt{]} = 0, \\
\texttt{LINKF(0)} = \texttt{LINKB(0)} = \texttt{LOC(AVAIL[}m\texttt{])}, \\
\texttt{TAG(0)} = 1, \qquad \texttt{KVAL(0)} = m
\end{gathered}
\tag{13}
$$

(biểu thị một khối khả dụng duy nhất có độ dài $2^m$, bắt đầu tại địa chỉ 0), và

$$
\texttt{AVAILF[}k\texttt{]} = \texttt{AVAILB[}k\texttt{]} = \texttt{LOC(AVAIL[}k\texttt{])}, \qquad \text{với } 0 \le k < m \tag{14}
$$

(biểu thị các danh sách rỗng cho các khối khả dụng có độ dài $2^k$ với mọi $k < m$).

Từ mô tả này về hệ thống bạn đồng hành, độc giả có thể thấy thú vị khi tự thiết kế các thuật toán cần thiết để đặt chỗ và giải phóng các vùng lưu trữ trước khi nhìn vào các thuật toán được đưa ra bên dưới. Hãy chú ý sự dễ dàng tương đối khi chia đôi các khối trong thuật toán đặt chỗ.

**Thuật toán R** (*Đặt chỗ theo hệ thống bạn đồng hành*). Thuật toán này tìm và đặt chỗ một khối gồm $2^k$ ô nhớ, hoặc báo cáo thất bại, sử dụng cách tổ chức của hệ thống bạn đồng hành như đã giải thích ở trên.

- **R1.** [Tìm khối.] Gọi $j$ là số nguyên nhỏ nhất trong phạm vi $k \le j \le m$ sao cho $\texttt{AVAILF[}j\texttt{]} \ne \texttt{LOC(AVAIL[}j\texttt{])}$, tức là danh sách các khối khả dụng có kích thước $2^j$ không rỗng. Nếu không tồn tại số $j$ nào như vậy, thuật toán kết thúc không thành công, vì không có khối khả dụng nào được biết có đủ kích thước để đáp ứng yêu cầu.
- **R2.** [Loại bỏ khỏi danh sách.] Đặt $\texttt{L} \leftarrow \texttt{AVAILF[}j\texttt{]}$, $\texttt{P} \leftarrow \texttt{LINKF(L)}$, $\texttt{AVAILF[}j\texttt{]} \leftarrow \texttt{P}$, $\texttt{LINKB(P)} \leftarrow \texttt{LOC(AVAIL[}j\texttt{])}$, và $\texttt{TAG(L)} \leftarrow 0$.
- **R3.** [Có cần tách đôi không?] Nếu $j = k$, thuật toán kết thúc (chúng ta đã tìm thấy và đặt chỗ một khối khả dụng bắt đầu tại địa chỉ `L`).
- **R4.** [Tách đôi.] Giảm $j$ đi 1. Sau đó đặt $\texttt{P} \leftarrow \texttt{L} + 2^j$, $\texttt{TAG(P)} \leftarrow 1$, $\texttt{KVAL(P)} \leftarrow j$, $\texttt{LINKF(P)} \leftarrow \texttt{LINKB(P)} \leftarrow \texttt{LOC(AVAIL[}j\texttt{])}$, $\texttt{AVAILF[}j\texttt{]} \leftarrow \texttt{AVAILB[}j\texttt{]} \leftarrow \texttt{P}$. (Bước này tách đôi một khối lớn và đưa nửa không dùng đến vào danh sách $\texttt{AVAIL[}j\texttt{]}$ vốn đang rỗng.) Quay lại bước R3. $\blacksquare$

**Thuật toán S** (*Giải phóng theo hệ thống bạn đồng hành*). Thuật toán này hoàn trả một khối gồm $2^k$ ô nhớ, bắt đầu tại địa chỉ `L`, về vùng lưu trữ tự do, sử dụng cách tổ chức của hệ thống bạn đồng hành như đã giải thích ở trên.

<!-- [Vol. 1 | Book Page 444 | PDF Page 460] -->

- **S1.** [Bạn đồng hành có đang khả dụng không?] Đặt $\texttt{P} \leftarrow \text{buddy}_k(\texttt{L})$. (Xem công thức (10).) Nếu $k = m$ hoặc nếu $\texttt{TAG(P)} = 0$, hoặc nếu $\texttt{TAG(P)} = 1$ và $\texttt{KVAL(P)} \ne k$, chuyển sang S3.
- **S2.** [Kết hợp với bạn đồng hành.] Đặt

$$
\texttt{LINKF(LINKB(P))} \leftarrow \texttt{LINKF(P)}, \qquad \texttt{LINKB(LINKF(P))} \leftarrow \texttt{LINKB(P)}.
$$

  (Bước này loại bỏ khối `P` khỏi danh sách $\texttt{AVAIL[}k\texttt{]}$.) Sau đó đặt $k \leftarrow k + 1$, và nếu $\texttt{P} < \texttt{L}$ đặt $\texttt{L} \leftarrow \texttt{P}$. Quay lại S1.
- **S3.** [Đưa vào danh sách.] Đặt $\texttt{TAG(L)} \leftarrow 1$, $\texttt{P} \leftarrow \texttt{AVAILF[}k\texttt{]}$, $\texttt{LINKF(L)} \leftarrow \texttt{P}$, $\texttt{LINKB(P)} \leftarrow \texttt{L}$, $\texttt{KVAL(L)} \leftarrow k$, $\texttt{LINKB(L)} \leftarrow \texttt{LOC(AVAIL[}k\texttt{])}$, $\texttt{AVAILF[}k\texttt{]} \leftarrow \texttt{L}$. (Bước này đưa khối `L` vào danh sách $\texttt{AVAIL[}k\texttt{]}$.) $\blacksquare$

**D. So sánh các phương pháp.** Việc phân tích toán học các thuật toán cấp phát bộ nhớ động này đã tỏ ra khá khó khăn, nhưng có một hiện tượng thú vị khá dễ phân tích, đó là “quy tắc năm mươi phần trăm” (fifty-percent rule):

> *Nếu các Thuật toán A và B được sử dụng liên tục theo một cách sao cho hệ thống tiến tới một trạng thái cân bằng, nơi có trung bình $N$ khối đã đặt chỗ trong hệ thống, mỗi khối đều có khả năng như nhau trở thành khối tiếp theo bị xóa, và nơi đại lượng $\texttt{K}$ trong Thuật toán A nhận các giá trị khác không (hoặc tổng quát hơn, các giá trị $\ge c$ như trong bước A4$'$) với xác suất $p$, thì số lượng trung bình các khối khả dụng có xu hướng xấp xỉ bằng $\frac{1}{2}pN$.*

Quy tắc này cho chúng ta biết xấp xỉ danh sách `AVAIL` sẽ dài bao nhiêu. Khi đại lượng $p$ gần bằng 1 — điều này sẽ xảy ra nếu $c$ rất nhỏ và nếu kích thước các khối không thường xuyên bằng nhau — chúng ta có số lượng khối khả dụng bằng khoảng một nửa số lượng khối không khả dụng; từ đó có tên gọi “quy tắc năm mươi phần trăm.”

Không khó để suy ra quy tắc này. Hãy xét bản đồ bộ nhớ sau đây:

![Bản đồ bộ nhớ minh họa quy tắc năm mươi phần trăm](../../assets/vol1/fig_02_5_fifty_percent_map.png)

Bản đồ này cho thấy các khối đã đặt chỗ được chia thành ba loại:
- $A$: khi được giải phóng, số lượng khối khả dụng sẽ giảm đi một;
- $B$: khi được giải phóng, số lượng khối khả dụng sẽ không thay đổi;
- $C$: khi được giải phóng, số lượng khối khả dụng sẽ tăng thêm một.

Bây giờ gọi $N$ là số lượng khối đã đặt chỗ, và gọi $M$ là số lượng khối khả dụng; gọi $A$, $B$, và $C$ là số lượng các khối thuộc các loại vừa được xác định ở trên. Chúng ta có

$$
\begin{aligned}
N &= A + B + C \\
M &= \frac{1}{2}(2A + B + \epsilon)
\end{aligned}
\tag{15}
$$

trong đó $\epsilon = 0$, 1, hoặc 2 tùy thuộc vào các điều kiện tại biên dưới và biên trên.

Chúng ta hãy giả sử rằng $N$ về cơ bản là hằng số, nhưng $A$, $B$, $C$, và $\epsilon$ là các đại lượng ngẫu nhiên đạt tới một phân phối dừng sau khi một khối được giải phóng và một phân phối dừng (hơi khác một chút) sau khi một khối được cấp phát. Độ biến thiên trung bình của $M$ khi một khối được giải phóng là giá trị trung bình của $(C - A)/N$; độ biến thiên trung bình của $M$ khi một khối được cấp phát là $1 - p$. Do đó giả định cân bằng

<!-- [Vol. 1 | Book Page 445 | PDF Page 461] -->

cho chúng ta biết rằng giá trị trung bình của $C - A - N + pN$ bằng không. Nhưng khi đó giá trị trung bình của $2M$ bằng $pN$ cộng với giá trị trung bình của $\epsilon$, bởi vì $2M = N + A - C + \epsilon$ theo (15). Quy tắc năm mươi phần trăm được suy ra từ đó.

Giả định của chúng ta rằng mỗi phép xóa áp dụng cho một khối đã đặt chỗ ngẫu nhiên sẽ có hiệu lực nếu thời gian sống (lifetime) của một khối là một biến ngẫu nhiên có phân phối mũ. Mặt khác, nếu mọi khối đều có thời gian sống xấp xỉ như nhau, giả định này là sai; John E. Shore đã chỉ ra rằng các khối loại A có xu hướng “già hơn” so với các khối loại C khi các phép cấp phát và giải phóng có xu hướng mang tính chất vào trước ra trước (first-in-first-out) ở một mức độ nào đó, bởi vì một dãy các khối đã đặt chỗ liền kề nhau có xu hướng nằm theo thứ tự từ trẻ nhất đến già nhất và bởi vì khối vừa mới được cấp phát gần nhất hầu như không bao giờ thuộc loại A. Điều này có xu hướng tạo ra một số lượng khối khả dụng nhỏ hơn, mang lại hiệu năng thậm chí còn tốt hơn mức mà quy tắc năm mươi phần trăm dự đoán. [Xem *CACM* **20** (1977), 812–820.]

Để biết thêm thông tin chi tiết về quy tắc năm mươi phần trăm, xem D. J. M. Davies, *BIT* **20** (1980), 279–288; C. M. Reeves, *Comp. J.* **26** (1983), 25–35; G. Ch. Pflug, *Comp. J.* **27** (1984), 328–333.

Bên cạnh quy tắc thú vị này, hiểu biết của chúng ta về hiệu năng của các thuật toán cấp phát bộ nhớ động hầu như hoàn toàn dựa trên các thí nghiệm Monte Carlo. Độc giả sẽ thấy rất bổ ích khi tự tiến hành các thí nghiệm mô phỏng của riêng mình khi đang lựa chọn giữa các thuật toán cấp phát bộ nhớ cho một máy tính cụ thể và một ứng dụng hoặc lớp ứng dụng cụ thể. Tác giả đã thực hiện một số thí nghiệm như vậy ngay trước khi viết mục này (và quả thực, quy tắc năm mươi phần trăm đã được nhận thấy trong quá trình làm các thí nghiệm đó trước khi tìm ra phép chứng minh cho nó); chúng ta hãy điểm qua ngắn gọn các phương pháp và kết quả của những thí nghiệm đó tại đây.

Chương trình mô phỏng cơ bản đã chạy như sau, với `TIME` ban đầu bằng không và vùng bộ nhớ ban đầu hoàn toàn khả dụng:

- **P1.** Tăng `TIME` thêm 1.
- **P2.** Giải phóng tất cả các khối trong hệ thống đã được lên lịch giải phóng tại giá trị hiện tại của `TIME`.
- **P3.** Tính hai đại lượng $S$ (kích thước ngẫu nhiên) và $T$ (thời gian sống ngẫu nhiên), dựa trên một số phân phối xác suất nào đó, sử dụng các phương pháp của Chương 3.
- **P4.** Đặt chỗ một khối mới có độ dài $S$, sẽ đến hạn được giải phóng tại thời điểm $(\texttt{TIME} + T)$. Quay lại P1. $\blacksquare$

Bất cứ khi nào `TIME` là một bội số của 200, các số liệu thống kê chi tiết về hiệu năng của các thuật toán đặt chỗ và giải phóng lại được in ra. Cùng một dãy các giá trị của $S$ và $T$ đã được sử dụng cho mỗi cặp thuật toán được thử nghiệm. Sau khi `TIME` vượt qua 2000, hệ thống thường đã đạt tới một trạng thái ít nhiều ổn định và có mọi dấu hiệu cho thấy sẽ được duy trì vô thời hạn kể từ đó trở đi. Tuy nhiên, tùy thuộc vào tổng lượng lưu trữ khả dụng và vào các phân phối của $S$ và $T$ trong bước P3, các thuật toán cấp phát đôi khi thất bại trong việc tìm đủ không gian và thí nghiệm mô phỏng khi đó bị chấm dứt.

<!-- [Vol. 1 | Book Page 446 | PDF Page 462] -->

Gọi $C$ là tổng số ô nhớ khả dụng, và gọi $\bar{S}$ cùng $\bar{T}$ biểu thị các giá trị trung bình của $S$ và $T$ trong bước P3. Dễ thấy rằng số lượng kỳ vọng các từ máy không khả dụng của bộ nhớ tại bất kỳ thời điểm cho trước nào là $\bar{S}\bar{T}$, một khi `TIME` đủ lớn. Khi $\bar{S}\bar{T}$ lớn hơn khoảng $\frac{2}{3}C$ trong các thí nghiệm, hiện tượng tràn bộ nhớ thường xảy ra, thường là trước khi thực sự cần đến $C$ từ máy bộ nhớ. Bộ nhớ có khả năng được lấp đầy trên 90 phần trăm khi kích thước khối là nhỏ so với $C$, nhưng khi kích thước các khối được phép vượt quá $\frac{1}{3}C$ (cũng như nhận các giá trị nhỏ hơn nhiều) thì chương trình có xu hướng xem bộ nhớ là đã “đầy” ngay khi mới chỉ có chưa tới $\frac{1}{2}C$ ô nhớ thực sự đang được sử dụng. Bằng chứng thực nghiệm gợi ý mạnh mẽ rằng *các kích thước khối lớn hơn $\frac{1}{10}C$ không nên được sử dụng với cấp phát bộ nhớ động* nếu mong muốn hệ thống vận hành hiệu quả.

Lý do của hành vi này có thể được hiểu thông qua quy tắc năm mươi phần trăm: Nếu hệ thống đạt tới một trạng thái cân bằng trong đó kích thước $f$ của một khối tự do trung bình nhỏ hơn kích thước $r$ của một khối đang sử dụng trung bình, chúng ta có thể dự kiến sẽ gặp phải một yêu cầu không thể đáp ứng được trừ phi có sẵn một khối tự do lớn dành cho các trường hợp khẩn cấp. Do đó $f \ge r$ trong một hệ thống bão hòa không bị tràn, và chúng ta có $C = fM + rN \ge rM + rN \approx (\frac{1}{2}p + 1)rN$. Tổng bộ nhớ đang sử dụng vì thế là $rN \le C/(\frac{1}{2}p + 1)$; khi $p \approx 1$ chúng ta không thể sử dụng nhiều hơn khoảng $\frac{2}{3}$ số ô nhớ.

Các thí nghiệm đã được tiến hành với ba phân phối kích thước cho $S$:
- $(S1)$ một số nguyên được chọn đều giữa 100 và 2000;
- $(S2)$ các kích thước $(1, 2, 4, 8, 16, 32)$ được chọn với các xác suất tương ứng là $(\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}, \frac{1}{32}, \frac{1}{32})$;
- $(S3)$ các kích thước $(10, 12, 14, 16, 18, 20, 30, 40, 50, 60, 70, 80, 90, 100, 150, 200, 250, 500, 1000, 2000, 3000, 4000)$ được chọn với xác suất bằng nhau.

Phân phối thời gian $T$ thường là một số nguyên ngẫu nhiên được chọn đều giữa 1 và $t$, với $t = 10$, 100, hoặc 1000 cố định.

Các thí nghiệm cũng đã được thực hiện trong đó $T$ được chọn đều giữa 1 và $\min(\lfloor \frac{5}{4}U \rfloor, 12500)$ ở bước P3, trong đó $U$ là số đơn vị thời gian còn lại cho đến lần giải phóng đã lên lịch kế tiếp của một khối nào đó hiện đang được đặt chỗ trong hệ thống. Phân phối thời gian này nhằm mục đích mô phỏng một hành vi “gần như vào sau ra trước” (almost-last-in-first-out): Bởi vì nếu $T$ luôn được chọn $\le U$, hệ thống cấp phát lưu trữ sẽ suy biến thành một thao tác ngăn xếp đơn thuần không đòi hỏi bất kỳ thuật toán phức tạp nào. (Xem bài tập 1.) Phân phối đã nêu khiến cho $T$ được chọn lớn hơn $U$ khoảng 20 phần trăm số lần, nên chúng ta có một thao tác gần như, nhưng chưa hoàn toàn, là ngăn xếp. Khi phân phối này được sử dụng, các thuật toán như A, B, và C hoạt động tốt hơn bình thường rất nhiều; hiếm khi, nếu có, xuất hiện nhiều hơn hai mục trong toàn bộ danh sách `AVAIL`, trong khi có khoảng 14 khối đã đặt chỗ. Mặt khác, các thuật toán hệ thống bạn đồng hành, R và S, lại chậm hơn khi phân phối này được sử dụng, bởi vì chúng có xu hướng tách và hợp nhất các khối thường xuyên hơn trong một thao tác kiểu ngăn xếp. Các tính chất lý thuyết của phân phối thời gian này dường như khá khó suy luận (xem bài tập 32).

Hình 42, xuất hiện ở gần đầu mục này, là cấu hình của bộ nhớ tại thời điểm $\texttt{TIME} = 5000$, với phân phối kích thước $(S1)$ và với

<!-- [Vol. 1 | Book Page 447 | PDF Page 463] -->

![Hình 43. Bản đồ bộ nhớ thu được bằng phương pháp vừa khít nhất.](../../assets/vol1/fig_02_43_memory_map_best_fit.png)

**Hình 43.** Bản đồ bộ nhớ thu được bằng phương pháp vừa khít nhất. (Hãy so sánh hình này với Hình 42 hiển thị phương pháp vừa đầu tiên, và Hình 44 hiển thị hệ thống bạn đồng hành, đối với cùng một dãy các yêu cầu lưu trữ.)

phân phối thời gian được chọn ngẫu nhiên giữa 1 và 100, sử dụng phương pháp vừa đầu tiên giống hệt như trong các Thuật toán A và B ở trên. Đối với thí nghiệm này, xác suất $p$ đi vào “quy tắc năm mươi phần trăm” về cơ bản bằng 1, nên chúng ta kỳ vọng số lượng khối khả dụng bằng khoảng một nửa số lượng khối đã đặt chỗ. Thực tế Hình 42 hiển thị 21 khối khả dụng và 53 khối đã đặt chỗ. Điều này không bác bỏ quy tắc năm mươi phần trăm: Chẳng hạn, tại $\texttt{TIME} = 4600$ có 25 khối khả dụng và 49 khối đã đặt chỗ. Cấu hình trong Hình 42 chỉ đơn thuần cho thấy quy tắc năm mươi phần trăm chịu những biến thiên thống kê như thế nào. Số lượng khối khả dụng nhìn chung dao động giữa 20 và 30, trong khi số lượng khối đã đặt chỗ nhìn chung nằm giữa 45 và 55.

Hình 43 hiển thị cấu hình bộ nhớ thu được với *cùng bộ dữ liệu như Hình 42* nhưng sử dụng phương pháp vừa khít nhất thay vì phương pháp vừa đầu tiên. Hằng số $c$ trong bước A4$'$ được đặt bằng 16, nhằm loại bỏ các khối nhỏ, và kết quả là xác suất $p$ giảm xuống còn khoảng 0.7 và có ít vùng khả dụng hơn.

Khi phân phối thời gian được thay đổi để biến thiên từ 1 đến 1000 thay vì từ 1 đến 100, các tình huống hoàn toàn tương tự như những gì hiển thị trong Hình 42 và 43 đã thu được, với tất cả các đại lượng thích hợp xấp xỉ được nhân lên với 10. Chẳng hạn, có 515 khối đã đặt chỗ; và 240 khối tự do trong trường hợp tương đương với Hình 42, 176 khối tự do trong trường hợp tương đương với Hình 43.

Trong tất cả các thí nghiệm so sánh hai phương pháp vừa khít nhất và vừa đầu tiên, phương pháp thứ hai luôn tỏ ra vượt trội hơn. Khi kích thước bộ nhớ bị cạn kiệt, phương pháp vừa đầu tiên thực sự duy trì hoạt động được lâu hơn so với phương pháp vừa khít nhất trước khi hiện tượng tràn bộ nhớ xảy ra, trong hầu hết các trường hợp.

Hệ thống bạn đồng hành cũng đã được áp dụng cho cùng bộ dữ liệu dẫn đến Hình 42 và 43, và Hình 44 là kết quả thu được. Ở đây, mọi kích thước trong phạm vi từ 257 đến 512 đều được xử lý như là 512, những kích thước nằm giữa 513 và 1024 được nâng lên thành 1024, v.v. Xét theo trung bình, điều này có nghĩa là lượng bộ nhớ được yêu cầu tăng lên bằng khoảng bốn phần ba (xem bài tập 21); tất nhiên hệ thống bạn đồng hành hoạt động tốt hơn trên các phân phối kích thước giống như $(S2)$ ở trên, thay vì $(S1)$. Hãy chú ý rằng có các khối khả dụng thuộc các kích thước $2^9$, $2^{10}$, $2^{11}$, $2^{12}$, $2^{13}$, và $2^{14}$ trong Hình 44.

Việc mô phỏng hệ thống bạn đồng hành cho thấy nó hoạt động tốt hơn nhiều so với mức người ta có thể dự đoán. Rõ ràng là hệ thống bạn đồng hành đôi khi sẽ cho phép hai vùng liền kề nhau có cùng kích thước cùng ở trạng thái khả dụng mà không hợp nhất chúng lại thành một

<!-- [Vol. 1 | Book Page 448 | PDF Page 464] -->

![Hình 44. Bản đồ bộ nhớ thu được bằng hệ thống bạn đồng hành.](../../assets/vol1/fig_02_44_memory_map_buddy.png)

**Hình 44.** Bản đồ bộ nhớ thu được bằng hệ thống bạn đồng hành. (Cấu trúc cây chỉ ra sự phân chia của một số khối lớn thành các khối bạn đồng hành có kích thước bằng một nửa. Các ô vuông chỉ các khối khả dụng.)

(nếu chúng không phải là bạn đồng hành của nhau); nhưng tình huống này không xuất hiện trong Hình 44 và, trên thực tế, nó rất hiếm gặp trong thực tiễn. Trong những trường hợp xảy ra tràn bộ nhớ, bộ nhớ đã được đặt chỗ tới 95 phần trăm, và điều này phản ánh một sự cân bằng cấp phát tốt đến ngạc nhiên. Hơn nữa, rất hiếm khi cần phải tách các khối trong Thuật toán R, hoặc hợp nhất chúng trong Thuật toán S; cây vẫn giữ nguyên trạng thái rất giống Hình 44, với các khối khả dụng nằm ở những mức thường được sử dụng nhất. Một số kết quả toán học mang lại cái nhìn sâu sắc về hành vi này, ở mức thấp nhất của cây, đã đạt được bởi P. W. Purdom, Jr., và S. M. Stigler, *JACM* **17** (1970), 683–697.

Một sự ngạc nhiên khác là hành vi tuyệt vời của Thuật toán A sau khi thực hiện cải biên được mô tả trong bài tập 6; chỉ cần trung bình 2.8 lần kiểm tra kích thước các khối khả dụng (sử dụng phân phối kích thước $(S1)$ và thời gian được chọn đều giữa 1 và 1000), và trong hơn một nửa số lần chỉ cần giá trị tối thiểu, tức là một bước lặp duy nhất. Điều này đúng bất chấp thực tế là có khoảng 250 khối khả dụng đang hiện diện. Cùng thí nghiệm đó với Thuật toán A chưa cải biên cho thấy cần trung bình khoảng 125 bước lặp (tức là khoảng một nửa danh sách `AVAIL` phải bị kiểm tra mỗi lần); từ 200 bước lặp trở lên được thấy là cần thiết trong khoảng 20 phần trăm số lần.

Hành vi này của Thuật toán A chưa cải biên, trên thực tế, có thể được dự đoán như một hệ quả của quy tắc năm mươi phần trăm. Tại trạng thái cân bằng, phần bộ nhớ chứa nửa cuối của các khối đã đặt chỗ cũng sẽ chứa nửa cuối của các khối tự do; phần đó sẽ tham gia vào một nửa số lần khi một khối được giải phóng, và do đó nó phải tham gia vào một nửa số lần cấp phát để duy trì trạng thái cân bằng. Cùng lập luận đó vẫn đúng khi thay một phần hai bằng bất kỳ phân số nào khác. (Những nhận xét này là của J. M. Robson.)

<!-- [Vol. 1 | Book Page 449 | PDF Page 465] -->

Các bài tập bên dưới bao gồm các chương trình `MIX` cho hai phương pháp chính được khuyến nghị như một hệ quả của những nhận xét ở trên: (i) hệ thống thẻ biên, như được cải biên trong các bài tập 12 và 16; và (ii) hệ thống bạn đồng hành. Dưới đây là các kết quả xấp xỉ:

| | Thời gian đặt chỗ | Thời gian giải phóng |
| :--- | :--- | :--- |
| Hệ thống thẻ biên: | $33 + 7A$ | $18, 29, 31, \text{ hoặc } 34$ |
| Hệ thống bạn đồng hành: | $19 + 25R$ | $27 + 26S$ |

Ở đây $A \ge 1$ là số bước lặp cần thiết khi tìm kiếm một khối khả dụng đủ lớn; $R \ge 0$ là số lần một khối bị tách làm đôi (hiệu số ban đầu $j - k$ trong Thuật toán R); và $S \ge 0$ là số lần các khối bạn đồng hành được đoàn tụ trong suốt Thuật toán S. Các thí nghiệm mô phỏng chỉ ra rằng dưới các giả định đã nêu với phân phối kích thước $(S1)$ và thời gian được chọn giữa 1 và 1000, chúng ta có thể lấy trung bình $A = 2.8$, $R = S = 0.04$. (Các giá trị trung bình $A = 1.3$, $R = S = 0.9$ đã được quan sát thấy khi phân phối thời gian “gần như vào sau ra trước” được thay thế vào như đã giải thích ở trên.) Điều này cho thấy cả hai phương pháp đều khá nhanh, với hệ thống bạn đồng hành nhanh hơn đôi chút trong trường hợp của `MIX`. Hãy nhớ rằng hệ thống bạn đồng hành đòi hỏi nhiều không gian hơn khoảng 44 phần trăm khi kích thước các khối không bị ràng buộc phải là các lũy thừa của 2.

Một ước lượng thời gian tương ứng cho thuật toán thu gom rác và nén gọn của bài tập 33 là khoảng 104 đơn vị thời gian để định vị một nút tự do, giả sử rằng việc thu gom rác diễn ra khi bộ nhớ đầy xấp xỉ một nửa, và giả sử rằng các nút có độ dài trung bình là 5 từ máy với 2 liên kết trên mỗi nút. Những ưu và nhược điểm của việc thu gom rác đã được thảo luận trong Mục 2.3.5. Khi bộ nhớ không bị tải nặng và khi các hạn chế thích hợp được đáp ứng, việc thu gom rác và nén gọn là rất hiệu quả; chẳng hạn, trên máy tính `MIX`, phương pháp thu gom rác nhanh hơn hai phương pháp kia, nếu các mục có thể truy cập được không bao giờ chiếm quá khoảng một phần ba tổng không gian bộ nhớ, và nếu các nút là tương đối nhỏ.

Nếu các giả định làm nền tảng cho việc thu gom rác được đáp ứng, chiến lược tốt nhất có thể là chia kho bộ nhớ thành hai nửa và thực hiện mọi việc cấp phát một cách tuần tự bên trong một nửa. Thay vì giải phóng các khối ngay khi chúng trở nên khả dụng, chúng ta chỉ đơn giản chờ cho đến khi nửa bộ nhớ đang hoạt động hiện tại đầy lên; khi đó chúng ta có thể sao chép toàn bộ dữ liệu đang hoạt động sang nửa bên kia, đồng thời loại bỏ mọi lỗ trống giữa các khối, bằng một phương pháp giống như của bài tập 33. Kích thước của mỗi nửa kho nhớ cũng có thể được điều chỉnh khi chúng ta chuyển đổi từ nửa này sang nửa kia.

Các kỹ thuật mô phỏng đề cập ở trên cũng đã được áp dụng cho một số thuật toán cấp phát lưu trữ khác. Các phương pháp khác kém cỏi đến mức khi đặt cạnh các thuật toán của mục này, chúng sẽ chỉ được đề cập ngắn gọn tại đây:

a) Các danh sách `AVAIL` riêng biệt được duy trì cho từng kích thước. Một khối tự do đơn lẻ đôi khi được tách thành hai khối nhỏ hơn khi cần thiết, nhưng không có nỗ lực nào được thực hiện để ghép các khối như vậy lại với nhau. Bản đồ bộ nhớ bị phân mảnh thành những phần ngày càng vụn vặt hơn cho đến khi nó rơi vào tình trạng vô cùng tồi tệ; một lược đồ đơn giản như thế này gần như tương đương với việc thực hiện cấp phát riêng rẽ trong các vùng rời nhau, mỗi vùng dành cho một kích thước khối.

<!-- [Vol. 1 | Book Page 450 | PDF Page 466] -->

b) Một nỗ lực đã được thực hiện nhằm cấp phát hai mức: Bộ nhớ được chia thành 32 khu vực (sectors) lớn. Một phương pháp cấp phát vét cạn được dùng để đặt chỗ các khối lớn gồm 1, 2, hoặc 3 (hiếm khi nhiều hơn) khu vực liền kề nhau; mỗi khối lớn như vậy lại được chia nhỏ hơn để đáp ứng các yêu cầu lưu trữ cho đến khi không còn chỗ trống nào bên trong khối lớn hiện tại, và khi đó một khối lớn khác lại được đặt chỗ để sử dụng trong các lần cấp phát tiếp theo. Mỗi khối lớn chỉ được hoàn trả về vùng lưu trữ tự do khi *toàn bộ* không gian bên trong nó đều trở nên khả dụng. Phương pháp này hầu như luôn cạn kiệt không gian lưu trữ rất nhanh chóng.

Mặc dù phương pháp cấp phát hai mức cụ thể này là một thất bại đối với bộ dữ liệu được xem xét trong các thí nghiệm mô phỏng của tác giả, vẫn có những hoàn cảnh khác (xảy ra không phải là hiếm trong thực tế) khi một chiến lược cấp phát đa mức có thể mang lại lợi ích. Chẳng hạn, nếu một chương trình khá lớn vận hành theo nhiều giai đoạn, chúng ta có thể biết rằng một số kiểu nút nhất định chỉ cần dùng bên trong một chương trình con nào đó. Một số chương trình cũng có thể thấy đáng mong muốn khi sử dụng những chiến lược cấp phát hoàn toàn khác nhau cho những lớp nút khác nhau. Ý tưởng cấp phát lưu trữ theo từng phân vùng (zones), với các chiến lược có thể khác nhau được áp dụng trong mỗi phân vùng cùng khả năng giải phóng toàn bộ một phân vùng cùng một lúc, được thảo luận bởi Douglas T. Ross trong *CACM* **10** (1967), 481–492.

Để xem thêm các kết quả thực nghiệm về cấp phát bộ nhớ động, hãy xem các bài báo của B. Randell, *CACM* **12** (1969), 365–369, 372; P. W. Purdom, S. M. Stigler, và T. O. Cheam, *BIT* **11** (1971), 187–195; B. H. Margolin, R. P. Parmelee, và M. Schatzoff, *IBM Systems J.* **10** (1971), 283–304; J. A. Campbell, *Comp. J.* **14** (1971), 7–9; John E. Shore, *CACM* **18** (1975), 433–440; Norman R. Nielsen, *CACM* **20** (1977), 864–873.

**\*E. Vừa theo phân phối (Distributed fit).** Nếu phân phối của kích thước các khối được biết trước, và nếu mỗi khối đang hiện diện đều có khả năng như nhau trở thành khối tiếp theo được giải phóng bất kể nó đã được cấp phát từ lúc nào, chúng ta có thể sử dụng một kỹ thuật có mức độ tận dụng bộ nhớ tốt hơn đáng kể so với các kỹ thuật đa năng đã mô tả từ đầu đến giờ, bằng cách làm theo những gợi ý của E. G. Coffman, Jr., và F. T. Leighton [*J. Computer and System Sci.* **38**, (1989), 2–35]. Phương pháp “vừa theo phân phối” (distributed fit) của họ hoạt động bằng cách phân hoạch bộ nhớ thành xấp xỉ $N + \sqrt{N} \lg N$ khe (slots), trong đó $N$ là số lượng khối tối đa mong muốn cần xử lý ở trạng thái ổn định. Mỗi khe có một kích thước cố định, mặc dù các khe khác nhau có thể có kích thước khác nhau; điểm cốt yếu là bất kỳ khe cho trước nào cũng có ranh giới cố định, và nó hoặc sẽ trống hoặc chỉ chứa một khối đã cấp phát duy nhất.

$N$ khe đầu tiên trong lược đồ của Coffman và Leighton được bố trí theo phân phối kích thước giả định, trong khi $\sqrt{N} \lg N$ khe cuối cùng đều có kích thước tối đa. Chẳng hạn, nếu chúng ta giả sử rằng kích thước các khối sẽ có phân phối đều giữa 1 và 256, và nếu chúng ta dự kiến xử lý $N = 2^{14}$ khối như vậy, chúng ta sẽ chia bộ nhớ thành $N/256 = 2^6$ khe cho mỗi kích thước 1, 2, $\dots$, 256, theo sau bởi một “vùng tràn” (overflow area) chứa $\sqrt{N} \lg N = 2^7 \cdot 14 = 1792$ khối có kích thước 256. Khi hệ thống đang vận hành ở mức toàn tải, chúng ta kỳ vọng nó xử lý $N$ khối có kích thước trung bình $\frac{257}{2}$, chiếm giữ $\frac{257}{2}N = 2^{21} + 2^{13} = 2{.}105{.}344$ ô nhớ; đây chính là lượng không gian mà chúng ta đã cấp phát cho $N$ khe đầu tiên. Chúng ta cũng đã

<!-- [Vol. 1 | Book Page 451 | PDF Page 467] -->

dành riêng thêm $1792 \cdot 256 = 458{.}752$ ô nhớ để xử lý tác động của những biến thiên ngẫu nhiên; phần chi phí phụ trội bổ sung này chiếm $O(N^{-1/2} \log N)$ tổng không gian, thay vì một bội số hằng số của $N$ như trong hệ thống bạn đồng hành, nên nó trở thành một tỷ lệ không đáng kể khi $N \to \infty$. Tuy nhiên, trong ví dụ của chúng ta, nó vẫn chiếm tới khoảng 18% tổng lượng cấp phát.

Các khe cần được sắp xếp theo thứ tự sao cho các khe nhỏ hơn đứng trước các khe lớn hơn. Với cách bố trí này, chúng ta có thể cấp phát các khối bằng cách sử dụng kỹ thuật vừa đầu tiên hoặc vừa khít nhất. (Cả hai phương pháp đều tương đương nhau trong trường hợp này, bởi vì kích thước các khe đã được sắp thứ tự.) Hiệu quả đạt được, dưới các giả định của chúng ta, là bắt đầu tìm kiếm tại một vị trí về cơ bản là ngẫu nhiên trong số $N$ khe đầu tiên bất cứ khi nào có một yêu cầu cấp phát mới gửi đến, và tiếp tục cho đến khi chúng ta tìm thấy một khe trống.

Nếu khe bắt đầu cho mỗi cuộc tìm kiếm thực sự là ngẫu nhiên giữa 1 và $N$, chúng ta sẽ không phải xâm phạm vào vùng tràn quá thường xuyên. Quả thực, nếu chúng ta chèn đúng $N$ mục bắt đầu tại các khe ngẫu nhiên, hiện tượng tràn sẽ chỉ xảy ra trung bình $O(\sqrt{N})$ lần. Lý do là chúng ta có thể so sánh thuật toán này với phép băm dò tuyến tính (Thuật toán 6.4L), vốn có cùng hành vi ngoại trừ việc quá trình tìm kiếm một ô trống sẽ vòng lại từ $N$ về 1 thay vì đi vào một vùng tràn. Phép phân tích Thuật toán 6.4L trong Định lý 6.4K chỉ ra rằng, khi $N$ mục đã được chèn vào, độ dịch chuyển trung bình của mỗi mục tính từ địa chỉ băm của nó là $\frac{1}{2}(Q(N) - 1) \sim \sqrt{\pi N/8}$; nhờ tính đối xứng vòng, dễ thấy giá trị trung bình này cũng đúng bằng số lần trung bình mà một cuộc tìm kiếm đi từ khe $k$ sang khe $k + 1$, với mỗi $k$. Các lần tràn trong phương pháp vừa theo phân phối tương ứng với các cuộc tìm kiếm đi từ khe $N$ sang khe 1, ngoại trừ việc tình huống của chúng ta thậm chí còn tốt hơn bởi vì chúng ta tránh được một số sự tắc nghẽn nhờ không vòng lại. Do đó sẽ có trung bình ít hơn $\sqrt{\pi N/8}$ lần tràn xảy ra. Phép phân tích này chưa tính đến các phép xóa, vốn chỉ bảo toàn các giả định của Thuật toán 6.4L nếu chúng ta dời các khối lùi lại khi xóa một khối khác nằm xen giữa các khe bắt đầu và các khe được cấp phát của chúng (xem Thuật toán 6.4R); tuy nhiên, một lần nữa, việc dời chúng lùi lại sẽ chỉ làm tăng khả năng bị tràn mà thôi. Phép phân tích của chúng ta cũng chưa tính đến tác động của việc có nhiều hơn $N$ khối hiện diện cùng một lúc; điều này có thể xảy ra nếu chúng ta chỉ giả định rằng khoảng thời gian giữa hai lần khối đến bằng khoảng một phần $N$ thời gian lưu trú. Đối với trường hợp có nhiều hơn $N$ khối, chúng ta cần mở rộng phép phân tích của Thuật toán 6.4L, nhưng Coffman và Leighton đã chứng minh được rằng vùng tràn sẽ hầu như không bao giờ cần tới nhiều hơn $\sqrt{N} \lg N$ khe; xác suất bị vượt quá đầu mút cuối nhỏ hơn $O(N^{-M})$ với mọi $M$.

Trong ví dụ của chúng ta, khe bắt đầu cho cuộc tìm kiếm trong một lần cấp phát không phân phối đều giữa các khe 1, 2, $\dots$, $N$; thay vào đó, nó phân phối đều giữa các khe 1, 65, 129, $\dots$, $N - 63$, bởi vì có $N/256 = 64$ khe cho mỗi kích thước. Nhưng sự sai lệch này so với mô hình ngẫu nhiên được xét trong đoạn văn trước càng làm cho hiện tượng tràn ít có khả năng xảy ra hơn so với dự đoán. Tất nhiên, mọi tính toán đều không còn giá trị nếu các giả định về phân phối kích thước khối và thời gian chiếm giữ bị vi phạm.

**F. Tràn bộ nhớ (Overflow).** Chúng ta phải làm gì khi không còn chỗ trống nào khả dụng nữa? Giả sử có một yêu cầu xin cấp phát, chẳng hạn, $n$ từ máy liên tiếp, trong khi tất cả các khối khả dụng đều quá nhỏ. Lần đầu tiên chuyện này xảy ra, thường vẫn còn nhiều hơn $n$ ô nhớ khả dụng

<!-- [Vol. 1 | Book Page 452 | PDF Page 468] -->

đang hiện diện, nhưng chúng lại không nằm liên tiếp nhau; việc nén gọn bộ nhớ (nghĩa là di chuyển một số ô nhớ đang được sử dụng, sao cho tất cả các ô nhớ khả dụng được gom lại gần nhau) sẽ đồng nghĩa với việc chúng ta có thể tiếp tục xử lý. Thế nhưng việc nén gọn rất chậm, và nó đòi hỏi một cách sử dụng con trỏ có kỷ luật; hơn nữa, đại đa số các trường hợp trong đó phương pháp vừa đầu tiên hết chỗ trống thì ngay sau đó đằng nào cũng sẽ hết sạch không gian hoàn toàn, bất kể có thực hiện nén gọn và tái nén gọn bao nhiêu lần đi chăng nữa. Do đó nhìn chung không đáng công sức để viết một chương trình nén gọn, ngoại trừ dưới những hoàn cảnh đặc biệt đi kèm với việc thu gom rác, như trong bài tập 33. Nếu dự kiến hiện tượng tràn sẽ xảy ra, có thể sử dụng một phương pháp nào đó để lấy bớt các mục ra khỏi bộ nhớ và lưu trữ chúng trên một thiết bị bộ nhớ ngoài, kèm theo cơ chế dự phòng để đưa thông tin quay trở lại khi cần đến. Điều này hàm ý rằng tất cả các chương trình tham chiếu tới vùng bộ nhớ động phải chịu sự hạn chế nghiêm ngặt liên quan đến các tham chiếu được phép mà chúng tạo ra tới các khối khác, và phần cứng máy tính đặc biệt (chẳng hạn, ngắt khi vắng mặt dữ liệu, hoặc “phân trang” tự động) nhìn chung là cần thiết để vận hành hiệu quả dưới những điều kiện này.

Cần phải có một thủ tục ra quyết định nào đó để quyết định xem những khối nào là ứng cử viên có khả năng cao nhất cần được dời đi. Một ý tưởng là duy trì một danh sách liên kết kép gồm các khối đã đặt chỗ, trong đó một khối được chuyển lên đầu danh sách mỗi khi nó được truy cập; khi đó các khối trên thực tế được sắp xếp theo thứ tự lần truy cập cuối cùng của chúng, và khối nằm ở cuối danh sách là khối sẽ bị dời đi đầu tiên. Một hiệu quả tương tự có thể đạt được một cách đơn giản hơn bằng cách đưa các khối đã đặt chỗ vào một danh sách vòng và đưa thêm một bit “vừa mới dùng” (recently used) vào mỗi khối; bit này được đặt thành 1 bất cứ khi nào khối được truy cập. Khi đến lúc cần dời một khối đi, một con trỏ sẽ di chuyển dọc theo danh sách vòng, đặt lại tất cả các bit “vừa mới dùng” về 0 cho đến khi tìm thấy một khối chưa hề được sử dụng kể từ lần cuối cùng con trỏ đi qua phần này của vòng tròn.

J. M. Robson đã chứng minh [*JACM* **18** (1971), 416–423] rằng các chiến lược cấp phát bộ nhớ động không bao giờ định vị lại các khối đã đặt chỗ thì không thể nào được đảm bảo là sẽ sử dụng bộ nhớ một cách hiệu quả; sẽ luôn có những tình huống bệnh lý trong đó phương pháp bị đổ vỡ. Chẳng hạn, ngay cả khi các khối bị giới hạn chỉ có kích thước bằng 1 và 2, hiện tượng tràn vẫn có thể xảy ra khi bộ nhớ mới chỉ đầy khoảng $\frac{2}{3}$, bất kể sử dụng thuật toán cấp phát nào! Các kết quả thú vị của Robson được điểm qua trong các bài tập 36–40, và trong các bài tập 42–43 nơi ông đã chứng minh rằng phương pháp vừa khít nhất có trường hợp xấu nhất vô cùng tệ hại khi đem so sánh với phương pháp vừa đầu tiên.

**G. Tài liệu đọc thêm.** Một bài khảo sát toàn diện và đánh giá phản biện về các kỹ thuật cấp phát bộ nhớ động, dựa trên kinh nghiệm của nhiều năm hơn rất nhiều so với những gì tác giả có được khi tài liệu ở trên được viết, đã được biên soạn bởi Paul R. Wilson, Mark S. Johnstone, Michael Neely, và David Boles, *Lecture Notes in Computer Science* **986** (1995), 1–116.

### BÀI TẬP

**1.** $[20]$ Có thể thực hiện những sự đơn giản hóa nào đối với các thuật toán đặt chỗ và giải phóng của mục này, nếu các yêu cầu lưu trữ luôn xuất hiện theo kiểu “vào sau ra trước”, nghĩa là, nếu không có khối đã đặt chỗ nào được giải phóng cho đến sau khi tất cả các khối được đặt chỗ sau nó đều đã được giải phóng?

<!-- [Vol. 1 | Book Page 453 | PDF Page 469] -->

**2.** $[HM23]$ (E. Wolman.) Giả sử rằng chúng ta muốn chọn một kích thước nút cố định cho các mục có độ dài biến đổi, và giả sử thêm rằng khi mỗi nút có độ dài $k$ và khi một mục có độ dài $l$, sẽ cần $\lceil l/(k - b) \rceil$ nút để lưu trữ mục này. (Ở đây $b$ là một hằng số, có nghĩa là $b$ từ máy của mỗi nút chứa thông tin điều khiển, chẳng hạn như một liên kết trỏ tới nút kế tiếp.) Nếu độ dài trung bình $l$ của một mục là $L$, cách chọn $k$ nào sẽ cực tiểu hóa lượng không gian lưu trữ trung bình cần thiết? (Giả sử rằng giá trị trung bình của $(l/(k - b)) \bmod 1$ bằng $1/2$, với mọi $k$ cố định, khi $l$ biến thiên.)

**3.** $[40]$ Bằng mô phỏng máy tính, hãy so sánh các phương pháp cấp phát lưu trữ vừa khít nhất (best-fit), vừa đầu tiên (first-fit), và *kém khít nhất* (worst-fit); trong phương pháp thứ ba, khối khả dụng lớn nhất luôn được chọn. Có sự khác biệt đáng kể nào trong việc sử dụng bộ nhớ hay không?

**4.** $[22]$ Viết một chương trình `MIX` cho Thuật toán A, chú ý đặc biệt đến việc làm cho vòng lặp bên trong chạy nhanh. Giả sử rằng trường `SIZE` là `(4:5)`, trường `LINK` là `(0:2)`, và $\Lambda < 0$.

► **5.** $[18]$ Giả sử biết rằng `N` luôn từ 100 trở lên trong Thuật toán A. Liệu có phải là một ý tưởng hay nếu đặt $c = 100$ trong bước sửa đổi A4$'$?

► **6.** $[23]$ (*Vừa kế tiếp — Next fit.*) Sau khi Thuật toán A đã được sử dụng lặp đi lặp lại, sẽ có một xu hướng mạnh mẽ là các khối có `SIZE` nhỏ đọng lại ở phần đầu của danh sách `AVAIL`, khiến cho thường phải tìm kiếm khá sâu vào trong danh sách trước khi tìm thấy một khối có độ dài từ `N` trở lên. Chẳng hạn, hãy chú ý cách kích thước của các khối về cơ bản tăng dần trong Hình 42, đối với cả các khối đã đặt chỗ lẫn các khối tự do, tính từ đầu bộ nhớ đến cuối bộ nhớ. (Danh sách `AVAIL` được sử dụng trong khi chuẩn bị Hình 42 được giữ sắp xếp theo thứ tự vị trí ô nhớ, như yêu cầu của Thuật toán B.) Bạn có thể đề xuất một cách cải biên Thuật toán A sao cho (a) các khối ngắn không có xu hướng tích tụ lại ở một vùng cụ thể, và (b) danh sách `AVAIL` vẫn có thể được giữ theo thứ tự vị trí ô nhớ tăng dần, phục vụ cho mục đích của các thuật toán giống như Thuật toán B hay không?

**7.** $[10]$ Ví dụ (1) cho thấy phương pháp vừa đầu tiên đôi khi có thể vượt trội rõ rệt so với phương pháp vừa khít nhất. Hãy đưa ra một ví dụ tương tự chỉ ra một trường hợp trong đó phương pháp vừa khít nhất vượt trội hơn phương pháp vừa đầu tiên.

**8.** $[21]$ Hãy chỉ ra cách sửa đổi Thuật toán A theo một cách đơn giản để thu được một thuật toán cho phương pháp vừa khít nhất, thay vì vừa đầu tiên.

► **9.** $[26]$ Một thuật toán đặt chỗ có thể được thiết kế theo những cách nào để sử dụng phương pháp vừa khít nhất, mà không cần tìm kiếm qua toàn bộ danh sách `AVAIL`? (Hãy cố gắng nghĩ ra những cách giúp cắt giảm việc tìm kiếm cần thiết càng nhiều càng tốt.)

**10.** $[22]$ Hãy chỉ ra cách sửa đổi Thuật toán B sao cho khối gồm `N` ô nhớ liên tiếp bắt đầu tại địa chỉ `P0` được chuyển thành khả dụng, mà không giả định rằng mỗi ô trong số `N` ô nhớ này hiện đang không khả dụng; trên thực tế, hãy giả định rằng vùng đang được giải phóng có thể thực sự gối lên một số khối hiện đã tự do sẵn rồi.

**11.** $[M25]$ Hãy chứng tỏ rằng cải tiến cho Thuật toán A được gợi ý trong lời giải của bài tập 6 cũng có thể được sử dụng để dẫn đến một cải tiến nhỏ trong Thuật toán B, giúp cắt giảm độ dài tìm kiếm trung bình từ một nửa độ dài danh sách `AVAIL` xuống còn một phần ba độ dài này. (Giả sử rằng khối đang được giải phóng sẽ được chèn vào một vị trí ngẫu nhiên bên trong danh sách `AVAIL` đã sắp xếp.)

► **12.** $[20]$ Hãy sửa đổi Thuật toán A sao cho nó tuân theo các quy ước thẻ biên của (7)–(9), sử dụng bước sửa đổi A4$'$ được mô tả trong bài, và đồng thời kết hợp cả cải tiến của bài tập 6.

**13.** $[21]$ Viết một chương trình `MIX` cho thuật toán của bài tập 12.

<!-- [Vol. 1 | Book Page 454 | PDF Page 470] -->

**14.** $[21]$ Sẽ tạo ra sự khác biệt gì đối với Thuật toán C và thuật toán của bài tập 12, (a) nếu trường `SIZE` không hiện diện trong từ máy cuối cùng của một khối tự do? hoặc (b) nếu trường `SIZE` không hiện diện trong từ máy đầu tiên của một khối đã đặt chỗ?

► **15.** $[24]$ Hãy chỉ ra cách tăng tốc Thuật toán C với cái giá phải trả là một chương trình hơi dài hơn một chút, bằng cách không thay đổi bất kỳ liên kết nào nhiều hơn mức tuyệt đối cần thiết trong mỗi trường hợp của bốn trường hợp tùy thuộc vào việc $\texttt{TAG(P0} - 1\texttt{)}$, $\texttt{TAG(P0} + \texttt{SIZE(P0))}$ mang dấu cộng hay dấu trừ.

**16.** $[24]$ Viết một chương trình `MIX` cho Thuật toán C, có kết hợp các ý tưởng của bài tập 15.

**17.** $[10]$ Nội dung của `LOC(AVAIL)` và $\texttt{LOC(AVAIL)} + 1$ trong (9) phải là gì khi không có khối khả dụng nào hiện diện?

► **18.** $[20]$ Hai Hình 42 và 43 đã thu được bằng cách sử dụng cùng một bộ dữ liệu, và về cơ bản là cùng các thuật toán (Thuật toán A và B), ngoại trừ việc Hình 43 được chuẩn bị bằng cách sửa đổi Thuật toán A để chọn vừa khít nhất thay vì vừa đầu tiên. Tại sao điều này lại khiến cho Hình 42 có một vùng khả dụng lớn nằm ở các vị trí *cao hơn* của bộ nhớ, trong khi ở Hình 43 lại có một vùng khả dụng lớn nằm ở các vị trí *thấp hơn*?

► **19.** $[24]$ Giả sử rằng các khối bộ nhớ có dạng của (7), nhưng không đòi hỏi các trường `TAG` hay `SIZE` trong từ máy cuối cùng của khối. Giả sử thêm rằng thuật toán đơn giản sau đây đang được sử dụng để biến một khối đã đặt chỗ thành tự do trở lại: $\texttt{Q} \leftarrow \texttt{AVAIL}$, $\texttt{LINK(P0)} \leftarrow \texttt{Q}$, $\texttt{LINK(P0} + 1\texttt{)} \leftarrow \texttt{LOC(AVAIL)}$, $\texttt{LINK(Q} + 1\texttt{)} \leftarrow \texttt{P0}$, $\texttt{AVAIL} \leftarrow \texttt{P0}$, $\texttt{TAG(P0)} \leftarrow \text{“}\texttt{-}\text{”}$. (Thuật toán này không làm gì cả về việc gộp các vùng liền kề lại với nhau.)

Hãy thiết kế một thuật toán đặt chỗ, tương tự như Thuật toán A, thực hiện việc gộp cần thiết đối với các khối tự do liền kề trong lúc đang tìm kiếm trên danh sách `AVAIL`, và đồng thời tránh mọi sự phân mảnh không cần thiết của bộ nhớ như trong (2), (3), và (4).

**20.** $[00]$ Tại sao người ta lại mong muốn các danh sách $\texttt{AVAIL[}k\texttt{]}$ trong hệ thống bạn đồng hành được liên kết kép thay vì chỉ đơn giản là các danh sách tuyến tính thẳng?

**21.** $[HM25]$ Hãy khảo sát tỷ số $a_n/b_n$, trong đó $a_n$ là tổng của $n$ số hạng đầu tiên của $1 + 2 + 4 + 4 + 8 + 8 + 8 + 8 + 16 + 16 + \dots$, và $b_n$ là tổng của $n$ số hạng đầu tiên của $1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10 + \dots$, khi $n$ tiến ra vô cùng.

► **22.** $[21]$ Nội dung trong bài nhiều lần phát biểu rằng hệ thống bạn đồng hành chỉ cho phép sử dụng các khối có kích thước $2^k$, và bài tập 21 cho thấy điều này có thể dẫn đến sự gia tăng đáng kể về lượng lưu trữ cần thiết. Thế nhưng nếu cần một khối 11 từ máy trong mối liên hệ với hệ thống bạn đồng hành, tại sao chúng ta không thể tìm một khối 16 từ máy rồi chia nó thành một mảnh 11 từ máy cùng với hai khối tự do có kích thước 4 và 1?

**23.** $[05]$ Địa chỉ nhị phân của bạn đồng hành của khối có kích thước 4 mang địa chỉ nhị phân 011011110000 là gì? Nó sẽ là gì nếu khối đó có kích thước 16 thay vì 4?

**24.** $[20]$ Theo thuật toán trong bài, khối lớn nhất (có kích thước $2^m$) không có bạn đồng hành, vì nó biểu diễn toàn bộ vùng lưu trữ. Liệu có đúng đắn không nếu định nghĩa $\text{buddy}_m(0) = 0$ (cụ thể là biến khối này thành bạn đồng hành của chính nó), và sau đó tránh được việc phải kiểm tra $k = m$ trong bước S1?

► **25.** $[22]$ Hãy phê bình ý tưởng sau đây: “Việc cấp phát bộ nhớ động sử dụng hệ thống bạn đồng hành sẽ không bao giờ đặt chỗ một khối có kích thước $2^m$ trong các tình huống thực tế (vì điều này sẽ lấp đầy toàn bộ bộ nhớ), và nhìn chung, có một kích thước tối đa $2^n$ sao cho không có khối nào có kích thước lớn hơn từng được đặt chỗ. Do đó thật lãng phí thời gian khi bắt đầu với những khối khả dụng lớn như vậy, và khi kết hợp các bạn đồng hành trong Thuật toán S lúc khối được kết hợp có kích thước lớn hơn $2^n$.”

► **26.** $[21]$ Hãy giải thích làm thế nào hệ thống bạn đồng hành có thể được sử dụng để cấp phát bộ nhớ động trong các ô nhớ từ 0 đến $\texttt{M} - 1$ ngay cả khi `M` không có dạng $2^m$ như yêu cầu trong bài.

<!-- [Vol. 1 | Book Page 455 | PDF Page 471] -->

**27.** $[24]$ Viết một chương trình `MIX` cho Thuật toán R, và xác định thời gian chạy của nó.

**28.** $[25]$ Giả sử rằng `MIX` là một máy tính nhị phân, với một mã lệnh mới `XOR` được định nghĩa như sau (sử dụng ký hiệu của Mục 1.3.1): “$\text{C} = 5$, $\text{F} = 5$. Đối với mỗi vị trí bit trong ô nhớ M có giá trị bằng 1, vị trí bit tương ứng trong thanh ghi A được lấy bù (đổi từ 0 sang 1 hoặc từ 1 sang 0); dấu của $\text{rA}$ không bị ảnh hưởng. Thời gian thực thi là $2u$.”

Viết một chương trình `MIX` cho Thuật toán S, và xác định thời gian chạy của nó.

**29.** $[20]$ Liệu hệ thống bạn đồng hành có thể hoạt động mà không cần bit thẻ (tag bit) trong mỗi khối đã đặt chỗ hay không?

**30.** $[M48]$ Hãy phân tích hành vi trung bình của các Thuật toán R và S, cho trước các phân phối hợp lý đối với dãy các yêu cầu lưu trữ.

**31.** $[M40]$ Liệu một hệ thống cấp phát lưu trữ tương tự như hệ thống bạn đồng hành có thể được thiết kế bằng cách sử dụng dãy Fibonacci thay vì các lũy thừa của hai hay không? (Như vậy, chúng ta có thể bắt đầu với $F_m$ từ máy khả dụng, và tách một khối khả dụng gồm $F_k$ từ máy thành hai khối bạn đồng hành có độ dài tương ứng là $F_{k-1}$ và $F_{k-2}$.)

**32.** $[HM47]$ Hãy xác định $\lim_{n \to \infty} \alpha_n$, nếu giới hạn đó tồn tại, trong đó $\alpha_n$ là giá trị trung bình của $t_n$ trong một dãy ngẫu nhiên được định nghĩa như sau: Cho trước các giá trị của $t_k$ với $1 \le k < n$, gọi $t_n$ được chọn đều từ $\{1, 2, \dots, g_n\}$, trong đó

$$
g_n = \lfloor \tfrac{5}{4} \min(10000, f(t_{n-1} - 1), f(t_{n-2} - 2), \dots, f(t_1 - (n - 1))) \rfloor,
$$

và $f(x) = x$ nếu $x > 0$, $f(x) = \infty$ nếu $x \le 0$. (*Lưu ý:* Một số thử nghiệm thực nghiệm hạn chế chỉ ra rằng $\alpha_n$ có thể xấp xỉ bằng 14, nhưng con số này có lẽ không chính xác lắm.)

► **33.** $[28]$ (*Thu gom rác và nén gọn.*) Giả sử rằng các ô nhớ $1, 2, \dots, \texttt{AVAIL} - 1$ đang được sử dụng làm một kho lưu trữ cho các nút có kích thước biến đổi, có dạng như sau: Từ máy đầu tiên của `NODE(P)` chứa các trường

$$
\begin{aligned}
\texttt{SIZE(P)} &= \text{số lượng từ máy trong }\texttt{NODE(P)}; \\
\texttt{T(P)} &= \text{số lượng trường liên kết trong }\texttt{NODE(P)};\quad \texttt{T(P)} < \texttt{SIZE(P)}; \\
\texttt{LINK(P)} &= \text{trường liên kết đặc biệt chỉ dùng trong quá trình thu gom rác.}
\end{aligned}
$$

Nút nằm ngay tiếp theo sau `NODE(P)` trong bộ nhớ là $\texttt{NODE(P} + \texttt{SIZE(P))}$. Giả sử rằng các trường duy nhất trong `NODE(P)` được dùng làm liên kết trỏ tới các nút khác là $\texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P} + 2\texttt{)}$, $\dots$, $\texttt{LINK(P} + \texttt{T(P))}$, và mỗi trường liên kết trong số này hoặc bằng $\Lambda$ hoặc là địa chỉ của từ máy đầu tiên của một nút khác. Cuối cùng, giả sử rằng có thêm một biến liên kết nữa trong chương trình, gọi là `USE`, và nó trỏ tới một trong các nút.

Hãy thiết kế một thuật toán thực hiện: (i) xác định tất cả các nút có thể truy cập trực tiếp hoặc gián tiếp từ biến `USE`, (ii) di chuyển các nút này về các ô nhớ từ 1 đến $\texttt{K} - 1$, với một số `K` nào đó, đồng thời thay đổi tất cả các liên kết sao cho các mối quan hệ cấu trúc được bảo toàn, và (iii) đặt $\texttt{AVAIL} \leftarrow \texttt{K}$.

Chẳng hạn, hãy xét nội dung bộ nhớ sau đây, trong đó `INFO(L)` biểu thị nội dung của ô nhớ `L`, không tính `LINK(L)`:

$$
\begin{array}{r@{\ }l@{\qquad\qquad}r@{\ }l@{\qquad\qquad}l}
1\text{:} & \texttt{SIZE} = 2,\ \texttt{T} = 1 & 6\text{:} & \texttt{SIZE} = 2,\ \texttt{T} = 0 & \texttt{AVAIL} = 11, \\
2\text{:} & \texttt{LINK} = 6,\ \texttt{INFO} = \text{A} & 7\text{:} & \texttt{CONTENTS} = \text{D} & \texttt{USE} = 3. \\
3\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 1 & 8\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 2 & \\
4\text{:} & \texttt{LINK} = 8,\ \texttt{INFO} = \text{B} & 9\text{:} & \texttt{LINK} = 8,\ \texttt{INFO} = \text{E} & \\
5\text{:} & \texttt{CONTENTS} = \text{C} & 10\text{:} & \texttt{LINK} = 3,\ \texttt{INFO} = \text{F} &
\end{array}
$$

Thuật toán của bạn phải biến đổi cấu hình này thành

$$
\begin{array}{r@{\ }l@{\qquad\qquad}r@{\ }l@{\qquad\qquad}l}
1\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 1 & 4\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 2 & \texttt{AVAIL} = 7, \\
2\text{:} & \texttt{LINK} = 4,\ \texttt{INFO} = \text{B} & 5\text{:} & \texttt{LINK} = 4,\ \texttt{INFO} = \text{E} & \texttt{USE} = 1. \\
3\text{:} & \texttt{CONTENTS} = \text{C} & 6\text{:} & \texttt{LINK} = 1,\ \texttt{INFO} = \text{F} &
\end{array}
$$

<!-- [Vol. 1 | Book Page 456 | PDF Page 472] -->

**34.** $[29]$ Viết một chương trình `MIX` cho thuật toán của bài tập 33, và xác định thời gian chạy của nó.

**35.** $[22]$ Hãy đối chiếu các phương pháp cấp phát bộ nhớ động của mục này với các kỹ thuật dành cho các danh sách tuần tự có kích thước biến đổi đã thảo luận ở cuối Mục 2.2.2.

► **36.** $[20]$ Một quầy ăn trưa nọ ở Hollywood, California, có 23 chiếc ghế xếp thành một hàng ngang. Thực khách bước vào quán theo từng nhóm một hoặc hai người, và một nữ tiếp viên quyến rũ sẽ chỉ chỗ ngồi cho họ. Hãy chứng minh rằng cô ấy sẽ luôn có thể xếp chỗ ngồi cho khách ngay lập tức mà không làm tách lẻ bất kỳ cặp đôi nào, nếu không có vị khách đi lẻ nào được xếp vào bất kỳ chiếc ghế nào mang số $2, 5, 8, \dots, 20$, miễn là không bao giờ có quá 16 thực khách hiện diện cùng một lúc. (Các cặp đôi rời đi cùng nhau.)

► **37.** $[26]$ Tiếp tục bài tập 36, hãy chứng minh rằng nữ tiếp viên không phải lúc nào cũng có thể làm tốt công việc như vậy khi chỉ có 22 chiếc ghế tại quầy: Bất kể cô ấy sử dụng chiến lược nào, sẽ luôn có thể dẫn đến một tình huống trong đó hai người bạn bước vào khi mới chỉ có 14 người đang ngồi, nhưng không có hai chiếc ghế liền kề nào còn trống.

**38.** $[M21]$ (J. M. Robson.) Bài toán quầy ăn trưa trong các bài tập 36 và 37 có thể được tổng quát hóa để thiết lập hiệu năng trong trường hợp xấu nhất của bất kỳ thuật toán cấp phát bộ nhớ động nào không bao giờ định vị lại các khối đã đặt chỗ. Gọi $N(n, m)$ là lượng bộ nhớ nhỏ nhất sao cho bất kỳ chuỗi yêu cầu cấp phát và giải phóng nào cũng đều có thể được xử lý mà không bị tràn, miễn là mọi kích thước khối đều $\le m$ và tổng lượng không gian được yêu cầu không bao giờ vượt quá $n$. Các bài tập 36 và 37 chứng minh rằng $N(16, 2) = 23$; hãy xác định giá trị chính xác của $N(n, 2)$ với mọi $n$.

**39.** $[HM23]$ (J. M. Robson.) Theo ký hiệu của bài tập 38, hãy chứng minh rằng $N(n_1 + n_2, m) \le N(n_1, m) + N(n_2, m) + N(2m - 2, m)$; từ đó suy ra với $m$ cố định, $\lim_{n \to \infty} N(n, m)/n = N(m)$ tồn tại.

**40.** $[HM50]$ Tiếp tục bài tập 39, hãy xác định $N(3)$, $N(4)$, và $\lim_{m \to \infty} N(m)/\lg m$ nếu giới hạn đó tồn tại.

**41.** $[M27]$ Mục đích của bài tập này là xem xét mức sử dụng bộ nhớ trong trường hợp xấu nhất của hệ thống bạn đồng hành. Chẳng hạn, một trường hợp đặc biệt tồi tệ xảy ra nếu chúng ta bắt đầu với một bộ nhớ rỗng và tiến hành như sau: Trước hết đặt chỗ $n = 2^{r+1}$ khối có độ dài 1, đi vào các ô nhớ từ 0 đến $n - 1$; sau đó với $k = 1, 2, \dots, r$, giải phóng tất cả các khối có địa chỉ bắt đầu không chia hết cho $2^k$, rồi đặt chỗ $2^{-k-1}n$ khối có độ dài $2^k$, đi vào các ô nhớ từ $\frac{1}{2}(1 + k)n$ đến $\frac{1}{2}(2 + k)n - 1$. Thủ tục này sử dụng lượng bộ nhớ gấp $1 + \frac{1}{2}r$ lần lượng bộ nhớ tối đa từng thực sự bị chiếm giữ.

Hãy chứng minh rằng trường hợp xấu nhất không thể tồi tệ hơn mức này một cách đáng kể: Khi mọi yêu cầu đều dành cho các kích thước khối $1, 2, \dots, 2^r$, và nếu tổng không gian được yêu cầu tại bất kỳ thời điểm nào không bao giờ vượt quá $n$, trong đó $n$ là một bội số của $2^r$, thì hệ thống bạn đồng hành sẽ không bao giờ làm tràn một vùng bộ nhớ có kích thước $(r + 1)n$.

**42.** $[M40]$ (J. M. Robson, 1975.) Gọi $N_{\text{BF}}(n, m)$ là lượng bộ nhớ cần thiết để đảm bảo không bị tràn khi phương pháp vừa khít nhất được sử dụng để cấp phát như trong bài tập 38. Hãy tìm một chiến lược tấn công để chứng tỏ rằng $N_{\text{BF}}(n, m) \ge mn - O(n + m^2)$.

**43.** $[HM35]$ Tiếp tục bài tập 42, gọi $N_{\text{FF}}(n, m)$ là lượng bộ nhớ cần thiết khi phương pháp vừa đầu tiên được sử dụng. Hãy tìm một chiến lược phòng thủ để chứng tỏ rằng $N_{\text{FF}}(n, m) \le H_m n/\ln 2$. (Do đó trường hợp xấu nhất của phương pháp vừa đầu tiên không cách xa trường hợp xấu nhất tốt nhất có thể.)

**44.** $[M21]$ Giả sử hàm phân phối $F(x) = (\text{xác suất để một khối có kích thước} \le x)$ là liên tục. Chẳng hạn, $F(x)$ bằng $(x - a)/(b - a)$ với $a \le x \le b$ nếu các kích thước có phân phối đều giữa $a$ và $b$. Hãy đưa ra một công thức biểu diễn kích thước của $N$ khe đầu tiên cần được thiết lập khi chúng ta sử dụng phương pháp vừa theo phân phối.
