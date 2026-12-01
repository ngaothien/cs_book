<!-- [Vol. 1 | Book Page 280 | PDF Page 296] -->

### 2.2.5. Danh sách liên kết kép

Để đạt được sự linh hoạt cao hơn nữa trong việc thao tác với các danh sách tuyến tính, ta có thể đưa hai liên kết vào mỗi nút, trỏ tới các phần tử ở hai phía của nút đó:

![Danh sách liên kết kép với hai con trỏ LEFT và RIGHT](../../assets/vol1/fig_02_2_5_eq1_doubly_linked.png)

$$
\tag{1}
$$

Ở đây `LEFT` và `RIGHT` là các biến con trỏ trỏ tới đầu bên trái và đầu bên phải của danh sách. Mỗi nút của danh sách bao gồm hai liên kết, được gọi chẳng hạn là `LLINK` và `RLINK`. Các phép toán của một hàng đợi hai đầu (deque) tổng quát có thể được thực hiện một cách dễ dàng với cách biểu diễn như vậy; xem bài tập 1. Tuy nhiên, các thao tác trên danh sách liên kết kép hầu như luôn trở nên dễ dàng hơn rất nhiều nếu có một nút *đầu danh sách* (list head) làm một phần của mỗi danh sách, như đã mô tả trong mục trước. Khi có mặt đầu danh sách, ta có sơ đồ điển hình sau đây của một danh sách liên kết kép:

![Danh sách liên kết kép có đầu danh sách](../../assets/vol1/fig_02_2_5_eq2_list_head.png)

$$
\tag{2}
$$

Các trường `RLINK` và `LLINK` của đầu danh sách thay thế cho `LEFT` và `RIGHT` trong (1). Có sự đối xứng hoàn toàn giữa trái và phải; đầu danh sách hoàn toàn có thể được vẽ ở phía bên phải của (2). Nếu danh sách rỗng, cả hai trường liên kết của đầu danh sách đều trỏ tới chính đầu danh sách đó.

Cách biểu diễn danh sách (2) hiển nhiên thỏa mãn điều kiện

$$
\texttt{RLINK(LLINK(X))} = \texttt{LLINK(RLINK(X))} = \texttt{X} \tag{3}
$$

<!-- [Vol. 1 | Book Page 281 | PDF Page 297] -->

nếu `X` là địa chỉ của bất kỳ nút nào trong danh sách (kể cả đầu danh sách). Sự kiện này là lý do chính khiến cách biểu diễn (2) được ưa chuộng hơn (1).

Một danh sách liên kết kép thường chiếm nhiều không gian bộ nhớ hơn so với danh sách liên kết đơn (mặc dù đôi khi vẫn còn chỗ cho một liên kết nữa trong một nút chưa lấp đầy một từ máy hoàn chỉnh). Nhưng các phép toán bổ sung có thể được thực hiện hiệu quả nhờ các liên kết hai chiều thường bù đắp dư thừa cho yêu cầu thêm không gian đó. Bên cạnh ưu điểm hiển nhiên là có thể di chuyển qua lại tùy ý khi kiểm tra một danh sách liên kết kép, một trong những khả năng mới chủ yếu là *ta có thể xóa $\texttt{NODE(X)}$ khỏi danh sách chứa nó khi chỉ biết giá trị của $\texttt{X}$*. Phép toán xóa này rất dễ suy ra từ một sơ đồ “trước và sau” (Hình 11) và vô cùng đơn giản:

$$
\begin{gathered}
\texttt{RLINK(LLINK(X))} \leftarrow \texttt{RLINK(X)}, \qquad \texttt{LLINK(RLINK(X))} \leftarrow \texttt{LLINK(X)}, \\
\texttt{AVAIL} \Leftarrow \texttt{X}.
\end{gathered}
\tag{4}
$$

Trong một danh sách chỉ có liên kết một chiều, ta không thể xóa $\texttt{NODE(X)}$ mà không biết nút nào đứng trước nó trong chuỗi, bởi vì nút đứng trước cần phải được sửa đổi liên kết khi $\texttt{NODE(X)}$ bị xóa. Trong tất cả các thuật toán được xét ở các Mục 2.2.3 và 2.2.4, thông tin bổ sung này luôn có sẵn mỗi khi một nút cần bị xóa; cụ thể, hãy xem Thuật toán 2.2.4A, nơi ta có con trỏ `Q1` đi theo sau con trỏ `Q` chỉ vì mục đích này. Nhưng chúng ta sẽ gặp một số thuật toán đòi hỏi phải loại bỏ các nút ngẫu nhiên ở giữa danh sách, và danh sách liên kết kép thường xuyên được sử dụng chính vì lý do đó. (Chúng ta nên chỉ ra rằng trong một danh sách vòng, ta có thể xóa $\texttt{NODE(X)}$ khi biết `X` nếu ta đi vòng quanh toàn bộ vòng tròn để tìm nút đứng trước `X`. Nhưng thao tác này rõ ràng không hiệu quả khi danh sách dài, do đó nó hiếm khi là một sự thay thế chấp nhận được cho việc liên kết kép danh sách. Xem thêm lời giải bài tập 2.2.4–8.)

![Hình 11. Phép xóa khỏi một danh sách liên kết kép.](../../assets/vol1/fig_02_11_deletion_doubly_linked.png)

**Hình 11.** Phép xóa khỏi một danh sách liên kết kép.

Tương tự, một danh sách liên kết kép cho phép chèn dễ dàng một nút vào kề với $\texttt{NODE(X)}$ ở phía bên trái hoặc bên phải. Các bước

$$
\begin{gathered}
\texttt{P} \Leftarrow \texttt{AVAIL}, \qquad \texttt{LLINK(P)} \leftarrow \texttt{X}, \qquad \texttt{RLINK(P)} \leftarrow \texttt{RLINK(X)}, \\
\texttt{LLINK(RLINK(X))} \leftarrow \texttt{P}, \qquad \texttt{RLINK(X)} \leftarrow \texttt{P}
\end{gathered}
\tag{5}
$$

thực hiện việc chèn như vậy vào phía bên phải của $\texttt{NODE(X)}$; và bằng cách hoán đổi trái và phải, ta thu được thuật toán tương ứng để chèn vào phía bên trái. Phép toán (5) làm thay đổi thiết lập của năm liên kết, vì vậy nó chậm hơn một chút so với phép toán chèn trong danh sách một chiều, nơi chỉ cần thay đổi ba liên kết.

<!-- [Vol. 1 | Book Page 282 | PDF Page 298] -->

Để làm ví dụ về việc sử dụng danh sách liên kết kép, bây giờ chúng ta sẽ xét việc viết một chương trình *mô phỏng rời rạc* (discrete simulation). “Mô phỏng rời rạc” có nghĩa là mô phỏng một hệ thống mà trong đó mọi thay đổi về trạng thái của hệ thống đều có thể được giả thiết là xảy ra tại những thời điểm rời rạc nhất định. “Hệ thống” được mô phỏng thường là một tập hợp các hoạt động riêng lẻ, phần lớn độc lập mặc dù chúng có tương tác với nhau; ví dụ như khách hàng tại một cửa tiệm, tàu thuyền trong bến cảng, nhân sự trong một tập đoàn. Trong một mô phỏng rời rạc, ta tiến hành bằng cách thực hiện bất cứ việc gì cần làm tại một thời điểm mô phỏng nhất định, sau đó đẩy đồng hồ mô phỏng tiến tới thời điểm tiếp theo khi có một hành động nào đó được lên lịch xảy ra.

Ngược lại, một “mô phỏng liên tục” sẽ là mô phỏng các hoạt động chịu sự biến đổi liên tục, chẳng hạn như giao thông di chuyển trên đường cao tốc, tàu vũ trụ du hành tới các hành tinh khác, v.v. Mô phỏng liên tục thường có thể được xấp xỉ một cách thỏa đáng bằng mô phỏng rời rạc với các khoảng thời gian rất nhỏ giữa các bước; tuy nhiên, trong trường hợp đó ta thường có mô phỏng rời rạc “đồng bộ” (synchronous), trong đó nhiều bộ phận của hệ thống cùng bị thay đổi đôi chút tại mỗi khoảng thời gian rời rạc, và một ứng dụng như vậy nhìn chung đòi hỏi một kiểu tổ chức chương trình hơi khác so với kiểu được xét ở đây.

Chương trình được phát triển dưới đây mô phỏng hệ thống thang máy trong tòa nhà Toán học của Viện Công nghệ California (Caltech). Kết quả của một cuộc mô phỏng như vậy có lẽ sẽ chỉ hữu ích cho những người khá thường xuyên ghé thăm Caltech; và ngay cả đối với họ, việc thử đi thang máy vài lần có lẽ còn đơn giản hơn là viết một chương trình máy tính. Nhưng, như thường thấy trong các nghiên cứu mô phỏng, các phương pháp mà chúng ta sẽ sử dụng thú vị hơn nhiều so với các câu trả lời do chương trình đưa ra. Các phương pháp được thảo luận dưới đây minh họa những kỹ thuật cài đặt điển hình được dùng trong các chương trình mô phỏng rời rạc.

Tòa nhà Toán học có năm tầng: tầng hầm phụ (sub-basement), tầng hầm (basement), tầng một, tầng hai và tầng ba. Có một thang máy duy nhất với hệ thống điều khiển tự động và có thể dừng ở mỗi tầng. Để thuận tiện, ta sẽ đánh số lại các tầng là 0, 1, 2, 3 và 4.

Trên mỗi tầng có hai nút gọi thang, một nút cho chiều lên (`UP`) và một nút cho chiều xuống (`DOWN`). (Thực ra tầng 0 chỉ có nút `UP` và tầng 4 chỉ có nút `DOWN`, nhưng ta có thể bỏ qua điểm dị biệt đó vì các nút thừa sẽ không bao giờ được sử dụng.) Tương ứng với các nút này, có mười biến $\texttt{CALLUP[}j\texttt{]}$ và $\texttt{CALLDOWN[}j\texttt{]}$, $0 \le j \le 4$. Ngoài ra còn có các biến $\texttt{CALLCAR[}j\texttt{]}$, $0 \le j \le 4$, đại diện cho các nút bấm bên trong buồng thang máy, dùng để điều hướng nó tới tầng đích. Khi một người nhấn nút, biến thích hợp sẽ được đặt bằng 1; thang máy sẽ xóa biến đó về 0 sau khi yêu cầu đã được đáp ứng.

Cho đến nay chúng ta mới mô tả thang máy từ góc nhìn của người sử dụng; tình hình sẽ thú vị hơn khi nhìn từ phía thang máy. Thang máy ở một trong ba trạng thái: `GOINGUP` (đang đi lên), `GOINGDOWN` (đang đi xuống), hoặc `NEUTRAL` (trung gian/nghỉ). (Trạng thái hiện tại được báo cho hành khách bằng các mũi tên phát sáng bên trong thang máy.) Nếu nó đang ở trạng thái `NEUTRAL` và không ở tầng 2, cỗ máy sẽ đóng cửa lại và (nếu không có lệnh nào được đưa ra cho đến lúc cửa đã đóng kín) nó sẽ chuyển sang `GOINGUP` hoặc `GOINGDOWN`, hướng về tầng 2. (Đây là “tầng nhà”, vì hầu hết hành khách đều bước vào từ tầng này.) Ở tầng 2 trong trạng thái `NEUTRAL`, cuối cùng cửa sẽ đóng lại và cỗ máy sẽ chờ đợi

<!-- [Vol. 1 | Book Page 283 | PDF Page 299] -->

trong im lặng để nhận một lệnh khác. Lệnh đầu tiên nhận được cho một tầng khác sẽ đặt cỗ máy vào trạng thái `GOINGUP` hoặc `GOINGDOWN` một cách thích hợp; nó duy trì ở trạng thái này cho đến khi không còn lệnh nào đang chờ theo cùng chiều đó nữa, và khi ấy nó sẽ đổi chiều hoặc chuyển sang `NEUTRAL` ngay trước khi mở cửa, tùy thuộc vào những lệnh khác đang có trong các biến `CALL`. Thang máy cần một khoảng thời gian nhất định để mở và đóng cửa, để tăng tốc và giảm tốc, cũng như để di chuyển từ tầng này sang tầng khác. Tất cả các đại lượng này đều được chỉ rõ trong thuật toán dưới đây, vốn chính xác hơn nhiều so với bất kỳ mô tả không hình thức nào. Thuật toán mà chúng ta sắp nghiên cứu có thể không phản ánh đúng hoàn toàn các nguyên lý vận hành thực sự của thang máy, nhưng người ta tin rằng đó là tập hợp quy tắc đơn giản nhất giải thích được mọi hiện tượng quan sát được trong suốt nhiều giờ thử nghiệm của tác giả khi viết mục này.

Hệ thống thang máy được mô phỏng bằng cách sử dụng hai đồng thường trình (coroutines), một cho hành khách và một cho thang máy; các thường trình này quy định mọi hành động cần thực hiện, cũng như các độ trễ thời gian khác nhau được dùng trong mô phỏng. Trong phần mô tả dưới đây, biến `TIME` biểu thị giá trị hiện tại của đồng hồ thời gian mô phỏng. Mọi đơn vị thời gian đều được tính bằng *phần mười giây*. Ngoài ra còn có một số biến khác:

- `FLOOR`, vị trí hiện tại của thang máy;
- `D1`, một biến bằng không ngoại trừ trong khoảng thời gian có người đang bước vào hoặc bước ra khỏi thang máy;
- `D2`, một biến trở thành bằng không nếu thang máy đã đứng yên tại một tầng mà không di chuyển trong 30 giây trở lên;
- `D3`, một biến bằng không ngoại trừ khi cửa đang mở nhưng không có ai đang bước vào hoặc bước ra khỏi thang máy;
- `STATE`, trạng thái hiện tại của thang máy (`GOINGUP`, `GOINGDOWN`, hoặc `NEUTRAL`).

Ban đầu $\texttt{FLOOR} = 2$, $\texttt{D1} = \texttt{D2} = \texttt{D3} = 0$, và $\texttt{STATE} = \texttt{NEUTRAL}$.

**Đồng thường trình U** (*Người dùng — Users*). Mọi người bước vào hệ thống đều bắt đầu thực hiện các hành động được quy định dưới đây, xuất phát từ bước U1.

- **U1.** [Bước vào, chuẩn bị cho người tiếp theo.] Các đại lượng sau đây được xác định theo một cách thức nào đó sẽ không được chỉ rõ ở đây:
  - `IN`, tầng mà tại đó người dùng mới bước vào hệ thống;
  - `OUT`, tầng mà người dùng này muốn đi tới ($\texttt{OUT} \ne \texttt{IN}$);
  - `GIVEUPTIME`, khoảng thời gian người dùng này sẽ chờ thang máy trước khi hết kiên nhẫn và quyết định đi bộ;
  - `INTERTIME`, khoảng thời gian trước khi một người dùng khác bước vào hệ thống.

  Sau khi các đại lượng này đã được tính xong, chương trình mô phỏng thiết lập mọi thứ sao cho một người dùng khác sẽ bước vào hệ thống tại thời điểm $\texttt{TIME} + \texttt{INTERTIME}$.

- **U2.** [Bấm nút gọi và chờ.] (Mục đích của bước này là gọi thang máy; một số trường hợp đặc biệt sẽ phát sinh nếu thang máy đã ở sẵn đúng tầng đó.) Nếu $\texttt{FLOOR} = \texttt{IN}$ và nếu hành động tiếp theo của thang máy là bước E6 dưới đây (tức là nếu cửa thang máy hiện đang đóng lại), hãy chuyển thang máy ngay lập tức tới bước E3 của nó và hủy bỏ

<!-- [Vol. 1 | Book Page 284 | PDF Page 300] -->

  hoạt động E6 của nó. (Điều này có nghĩa là cửa sẽ mở ra lại trước khi thang máy di chuyển.) Nếu $\texttt{FLOOR} = \texttt{IN}$ và nếu $\texttt{D3} \ne 0$, hãy đặt $\texttt{D3} \leftarrow 0$, đặt `D1` thành một giá trị khác không, và khởi động lại hoạt động E4 của thang máy. (Điều này có nghĩa là cửa thang máy đang mở ở tầng này, nhưng tất cả những người khác đã bước vào hoặc bước ra xong. Bước E4 của thang máy là một bước điều phối tuần tự nhằm cấp quyền cho mọi người bước vào thang máy theo các quy tắc lịch sự thông thường; do đó, việc khởi động lại E4 sẽ trao cho người dùng này cơ hội bước vào trước khi cửa đóng.) Trong mọi trường hợp khác, người dùng đặt $\texttt{CALLUP[IN]} \leftarrow 1$ hoặc $\texttt{CALLDOWN[IN]} \leftarrow 1$, tùy theo $\texttt{OUT} > \texttt{IN}$ hay $\texttt{OUT} < \texttt{IN}$; và nếu $\texttt{D2} = 0$ hoặc thang máy đang ở vị trí “ngủ” E1 của nó, chương trình con `DECISION` được quy định dưới đây sẽ được thực hiện. (Chương trình con `DECISION` được dùng để đưa thang máy ra khỏi trạng thái `NEUTRAL` tại một số thời điểm then chốt nhất định.)

- **U3.** [Xếp vào hàng đợi.] Chèn người dùng này vào cuối $\texttt{QUEUE[IN]}$, vốn là một danh sách tuyến tính biểu diễn những người đang đứng chờ ở tầng này. Bây giờ người dùng kiên nhẫn chờ trong `GIVEUPTIME` đơn vị thời gian, trừ khi thang máy đến trước — chính xác hơn, trừ khi bước E4 của thường trình thang máy dưới đây chuyển người dùng này tới U5 và hủy bỏ hoạt động U4 đã được lên lịch.

- **U4.** [Bỏ cuộc.] Nếu $\texttt{FLOOR} \ne \texttt{IN}$ hoặc $\texttt{D1} = 0$, hãy xóa người dùng này khỏi $\texttt{QUEUE[IN]}$ và khỏi hệ thống mô phỏng. (Người dùng đã quyết định rằng thang máy quá chậm, hoặc vận động một chút sẽ tốt hơn là đi thang máy.) Nếu $\texttt{FLOOR} = \texttt{IN}$ và $\texttt{D1} \ne 0$, người dùng sẽ ở lại và tiếp tục chờ (vì biết rằng sẽ không phải chờ lâu nữa).

- **U5.** [Bước vào.] Người dùng này bây giờ rời khỏi $\texttt{QUEUE[IN]}$ và bước vào `ELEVATOR`, vốn là một danh sách kiểu ngăn xếp biểu diễn những người hiện đang ở trên thang máy. Đặt $\texttt{CALLCAR[OUT]} \leftarrow 1$.

  Bây giờ nếu $\texttt{STATE} = \texttt{NEUTRAL}$, hãy đặt $\texttt{STATE} \leftarrow \texttt{GOINGUP}$ hoặc `GOINGDOWN` một cách thích hợp, và đặt hoạt động E5 của thang máy được thực thi sau 25 đơn vị thời gian. (Đây là một tính năng đặc biệt của thang máy, cho phép cửa đóng nhanh hơn bình thường nếu thang máy đang ở trạng thái `NEUTRAL` khi người dùng chọn tầng đích. Khoảng thời gian 25 đơn vị trao cho bước E4 cơ hội đảm bảo rằng `D1` được thiết lập đúng đắn trước thời điểm bước E5 — hành động đóng cửa — diễn ra.)

  Bây giờ người dùng chờ cho đến khi được bước E4 dưới đây chuyển tới bước U6, khi thang máy đã đến tầng mong muốn.

- **U6.** [Bước ra.] Xóa người dùng này khỏi danh sách `ELEVATOR` và khỏi hệ thống mô phỏng. $\blacksquare$

**Đồng thường trình E** (*Thang máy — Elevator*). Đồng thường trình này biểu diễn các hành động của thang máy; bước E4 cũng xử lý việc kiểm soát thời điểm mọi người bước vào và bước ra.

- **E1.** [Chờ lệnh gọi.] (Tại thời điểm này, thang máy đang đứng yên ở tầng 2 với cửa đóng kín, chờ một điều gì đó xảy ra.) Nếu có ai đó nhấn nút, chương trình con `DECISION` sẽ đưa ta tới bước E3 hoặc E6. Trong khi đó, hãy chờ.

- **E2.** [Đổi trạng thái?] Nếu $\texttt{STATE} = \texttt{GOINGUP}$ và $\texttt{CALLUP[}j\texttt{]} = \texttt{CALLDOWN[}j\texttt{]} = \texttt{CALLCAR[}j\texttt{]} = 0$ với mọi $j > \texttt{FLOOR}$, thì đặt $\texttt{STATE} \leftarrow \texttt{NEUTRAL}$ hoặc $\texttt{STATE} \leftarrow$

<!-- [Vol. 1 | Book Page 285 | PDF Page 301] -->

  `GOINGDOWN`, tùy theo $\texttt{CALLCAR[}j\texttt{]} = 0$ với mọi $j < \texttt{FLOOR}$ hay không, đồng thời đặt tất cả các biến `CALL` của tầng hiện tại về không. Nếu $\texttt{STATE} = \texttt{GOINGDOWN}$, hãy thực hiện các hành động tương tự với chiều ngược lại.

- **E3.** [Mở cửa.] Đặt `D1` và `D2` thành các giá trị khác không bất kỳ. Đặt hoạt động E9 của thang máy khởi chạy độc lập sau 300 đơn vị thời gian. (Hoạt động này có thể bị hủy ở bước E6 dưới đây trước khi nó xảy ra. Nếu nó đã được lên lịch từ trước và chưa bị hủy, ta hủy nó đi rồi lên lịch lại.) Đồng thời đặt hoạt động E5 của thang máy khởi chạy độc lập sau 76 đơn vị thời gian. Sau đó chờ 20 đơn vị thời gian (để mô phỏng việc mở cửa) rồi chuyển sang E4.

- **E4.** [Cho người ra, vào.] Nếu bất kỳ ai trong danh sách `ELEVATOR` có $\texttt{OUT} = \texttt{FLOOR}$, hãy chuyển người dùng thuộc loại này mà mới bước vào gần đây nhất ngay lập tức tới bước U6, chờ 25 đơn vị thời gian, và lặp lại bước E4. Nếu không có người dùng nào như vậy, nhưng $\texttt{QUEUE[FLOOR]}$ không rỗng, hãy chuyển người đứng đầu hàng đợi đó ngay lập tức tới bước U5 thay vì U4, chờ 25 đơn vị thời gian, và lặp lại bước E4. Nhưng nếu $\texttt{QUEUE[FLOOR]}$ rỗng, hãy đặt $\texttt{D1} \leftarrow 0$, làm cho `D3` khác không, và chờ một hoạt động khác khởi phát hành động tiếp theo. (Bước E5 sẽ chuyển ta tới E6, hoặc bước U2 sẽ khởi động lại E4.)

- **E5.** [Đóng cửa.] Nếu $\texttt{D1} \ne 0$, hãy chờ 40 đơn vị thời gian và lặp lại bước này (cánh cửa hơi nhấp nháy đóng một chút, nhưng lại bật mở ra ngay, vì vẫn còn người đang bước ra hoặc bước vào). Ngược lại, đặt $\texttt{D3} \leftarrow 0$ và đặt thang máy bắt đầu tại bước E6 sau 20 đơn vị thời gian. (Điều này mô phỏng việc đóng cửa sau khi mọi người đã bước vào hoặc bước ra xong; nhưng nếu một người dùng mới xuất hiện ở tầng này trong lúc cửa đang đóng, cửa sẽ mở ra lại như đã nêu ở bước U2.)

- **E6.** [Chuẩn bị di chuyển.] Đặt $\texttt{CALLCAR[FLOOR]}$ về không; đồng thời đặt $\texttt{CALLUP[FLOOR]}$ về không nếu $\texttt{STATE} \ne \texttt{GOINGDOWN}$, và đặt $\texttt{CALLDOWN[FLOOR]}$ về không nếu $\texttt{STATE} \ne \texttt{GOINGUP}$. (*Ghi chú:* Nếu $\texttt{STATE} = \texttt{GOINGUP}$, thang máy không xóa `CALLDOWN`, vì nó giả định rằng những người muốn đi xuống sẽ không bước vào; nhưng hãy xem bài tập 6.) Bây giờ hãy thực hiện chương trình con `DECISION`.

  Nếu $\texttt{STATE} = \texttt{NEUTRAL}$ ngay cả sau khi chương trình con `DECISION` đã tác động, hãy chuyển tới E1. Ngược lại, nếu $\texttt{D2} \ne 0$, hãy hủy hoạt động E9 của thang máy. Cuối cùng, nếu $\texttt{STATE} = \texttt{GOINGUP}$, hãy chờ 15 đơn vị thời gian (để thang máy tăng tốc) rồi chuyển tới E7; nếu $\texttt{STATE} = \texttt{GOINGDOWN}$, hãy chờ 15 đơn vị thời gian rồi chuyển tới E8.

- **E7.** [Đi lên một tầng.] Đặt $\texttt{FLOOR} \leftarrow \texttt{FLOOR} + 1$ và chờ 51 đơn vị thời gian. Bây giờ, nếu $\texttt{CALLCAR[FLOOR]} = 1$ hoặc $\texttt{CALLUP[FLOOR]} = 1$, hoặc nếu $((\texttt{FLOOR} = 2 \text{ hoặc } \texttt{CALLDOWN[FLOOR]} = 1) \text{ và } \texttt{CALLUP[}j\texttt{]} = \texttt{CALLDOWN[}j\texttt{]} = \texttt{CALLCAR[}j\texttt{]} = 0 \text{ với mọi } j > \texttt{FLOOR})$, hãy chờ 14 đơn vị thời gian (để giảm tốc) rồi chuyển tới E2. Ngược lại, lặp lại bước này.

- **E8.** [Đi xuống một tầng.] Bước này giống như E7 với chiều ngược lại, và các khoảng thời gian 51 và 14 cũng được đổi tương ứng thành 61 và 23. (Thang máy đi xuống mất nhiều thời gian hơn đi lên.)

- **E9.** [Đặt chỉ báo bất động.] Đặt $\texttt{D2} \leftarrow 0$ và thực hiện chương trình con `DECISION`. (Hành động độc lập này được khởi phát ở bước E3 nhưng hầu như luôn bị hủy ở bước E6. Xem bài tập 4.) $\blacksquare$

<!-- [Vol. 1 | Book Page 286 | PDF Page 302] -->

**Bảng 1**
MỘT SỐ HÀNH ĐỘNG CỦA HỆ THỐNG THANG MÁY

| `TIME` | `STATE` | `FLOOR` | `D1` | `D2` | `D3` | bước | hành động | `TIME` | `STATE` | `FLOOR` | `D1` | `D2` | `D3` | bước | hành động |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0000 | N | 2 | 0 | 0 | 0 | U1 | Người dùng 1 đến tầng 0, đích là 2. | 1083 | D | 1 | X | X | 0 | U6 | Người dùng 4 bước ra, rời hệ thống. |
| 0035 | D | 2 | 0 | 0 | 0 | E8 | Thang máy đang đi xuống | 1108 | D | 1 | X | X | 0 | U6 | Người dùng 3 bước ra, rời hệ thống. |
| 0038 | D | 1 | 0 | 0 | 0 | U1 | Người dùng 2 đến tầng 4, đích là 1. | 1133 | D | 1 | X | X | 0 | U6 | Người dùng 5 bước ra, rời hệ thống. |
| 0096 | D | 1 | 0 | 0 | 0 | E8 | Thang máy đang đi xuống | 1139 | D | 1 | X | X | 0 | E5 | Cửa nhấp nháy. |
| 0136 | D | 0 | 0 | 0 | 0 | U1 | Người dùng 3 đến tầng 2, đích là 1. | 1158 | D | 1 | X | X | 0 | U6 | Người dùng 2 bước ra, rời hệ thống. |
| 0141 | D | 0 | 0 | 0 | 0 | U1 | Người dùng 4 đến tầng 2, đích là 1. | 1179 | D | 1 | X | X | 0 | E5 | Cửa nhấp nháy. |
| 0152 | D | 0 | 0 | 0 | 0 | U4 | Người dùng 1 quyết định bỏ cuộc, rời hệ thống. | 1183 | D | 1 | X | X | 0 | U5 | Người dùng 7 bước vào. |
| 0180 | D | 0 | 0 | 0 | 0 | E2 | Thang máy dừng lại. | 1208 | D | 1 | X | X | 0 | U5 | Người dùng 8 bước vào. |
| 0180 | N | 0 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. | 1219 | D | 1 | X | X | 0 | E5 | Cửa nhấp nháy. |
| 0200 | N | 0 | X | X | 0 | E4 | Cửa mở, không có ai ở đó. | 1233 | D | 1 | X | X | 0 | U5 | Người dùng 9 bước vào. |
| 0256 | N | 0 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. | 1259 | D | 1 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. |
| 0291 | U | 0 | 0 | X | 0 | U1 | Người dùng 5 đến tầng 3, đích là 1. | 1294 | D | 1 | 0 | X | 0 | E8 | Thang máy đang đi xuống |
| 0291 | U | 0 | 0 | X | 0 | E7 | Thang máy đang đi lên | 1378 | D | 0 | 0 | X | 0 | E2 | Thang máy dừng lại. |
| 0342 | U | 1 | 0 | X | 0 | E7 | Thang máy đang đi lên | 1378 | U | 0 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. |
| 0364 | U | 2 | 0 | X | 0 | U1 | Người dùng 6 đến tầng 2, đích là 1. | 1398 | U | 0 | X | X | 0 | U6 | Người dùng 8 bước ra, rời hệ thống. |
| 0393 | U | 2 | 0 | X | 0 | E7 | Thang máy đang đi lên | 1423 | U | 0 | X | X | 0 | U5 | Người dùng 10 bước vào. |
| 0444 | U | 3 | 0 | X | 0 | E7 | Thang máy đang đi lên | 1454 | U | 0 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. |
| 0509 | U | 4 | 0 | X | 0 | E2 | Thang máy dừng lại. | 1489 | U | 0 | 0 | X | 0 | E7 | Thang máy đang đi lên |
| 0509 | N | 4 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. | 1554 | U | 1 | 0 | X | 0 | E2 | Thang máy dừng lại. |
| 0529 | N | 4 | X | X | 0 | U5 | Người dùng 2 bước vào. | 1554 | U | 1 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. |
| 0540 | D | 4 | X | X | 0 | U4 | Người dùng 6 quyết định bỏ cuộc, rời hệ thống. | 1630 | U | 1 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. |
| 0554 | D | 4 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. | 1665 | U | 1 | 0 | X | 0 | E7 | Thang máy đang đi lên |
| 0589 | D | 4 | 0 | X | 0 | E8 | Thang máy đang đi xuống | $\cdots$ | | | | | | | |
| 0602 | D | 3 | 0 | X | 0 | U1 | Người dùng 7 đến tầng 1, đích là 2. | 4257 | N | 2 | 0 | X | 0 | E1 | Thang máy ngủ |
| 0673 | D | 3 | 0 | X | 0 | E2 | Thang máy dừng lại. | 4384 | N | 2 | 0 | X | 0 | U1 | Người dùng 17 đến tầng 2, đích là 3. |
| 0673 | D | 3 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. | 4404 | N | 2 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. |
| 0693 | D | 3 | X | X | 0 | U5 | Người dùng 5 bước vào. | 4424 | N | 2 | X | X | 0 | U5 | Người dùng 17 bước vào. |
| 0749 | D | 3 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. | 4449 | U | 2 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. |
| 0784 | D | 3 | 0 | X | 0 | E8 | Thang máy đang đi xuống | 4484 | U | 2 | 0 | X | 0 | E7 | Thang máy đang đi lên |
| 0827 | D | 2 | 0 | X | 0 | U1 | Người dùng 8 đến tầng 1, đích là 0. | 4549 | U | 3 | 0 | X | 0 | E2 | Thang máy dừng lại. |
| 0868 | D | 2 | 0 | X | 0 | E2 | Thang máy dừng lại. | 4549 | N | 3 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. |
| 0868 | D | 2 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. | 4569 | N | 3 | X | X | 0 | U6 | Người dùng 17 bước ra, rời hệ thống. |
| 0876 | D | 2 | X | X | 0 | U1 | Người dùng 9 đến tầng 1, đích là 3. | 4625 | N | 3 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. |
| 0888 | D | 2 | X | X | 0 | U5 | Người dùng 3 bước vào. | 4660 | D | 3 | 0 | X | 0 | E8 | Thang máy đang đi xuống |
| 0913 | D | 2 | X | X | 0 | U5 | Người dùng 4 bước vào. | 4744 | D | 2 | 0 | X | 0 | E2 | Thang máy dừng lại. |
| 0944 | D | 2 | 0 | X | X | E5 | Cửa thang máy bắt đầu đóng. | 4744 | N | 2 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. |
| 0979 | D | 2 | 0 | X | 0 | E8 | Thang máy đang đi xuống | 4764 | N | 2 | X | X | 0 | E4 | Cửa mở, không có ai ở đó. |
| 1048 | D | 1 | 0 | X | 0 | U1 | Người dùng 10 đến tầng 0, đích là 4. | 4820 | N | 2 | 0 | X | 0 | E5 | Cửa thang máy bắt đầu đóng. |
| 1063 | D | 1 | 0 | X | 0 | E2 | Thang máy dừng lại. | 4840 | N | 2 | 0 | X | 0 | E1 | Thang máy ngủ |
| 1063 | D | 1 | 0 | X | 0 | E3 | Cửa thang máy bắt đầu mở. | $\cdots$ | | | | | | | |

<!-- [Vol. 1 | Book Page 287 | PDF Page 303] -->

**Chương trình con D** (*Chương trình con* `DECISION`). Chương trình con này được thực hiện tại một số thời điểm then chốt nhất định, như đã quy định trong các đồng thường trình ở trên, khi cần đưa ra một quyết định về hướng đi tiếp theo của thang máy.

- **D1.** [Có cần quyết định không?] Nếu $\texttt{STATE} \ne \texttt{NEUTRAL}$, thoát khỏi chương trình con này.
- **D2.** [Có nên mở cửa không?] Nếu thang máy đang định vị tại E1 và nếu $\texttt{CALLUP[2]}$, $\texttt{CALLCAR[2]}$, và $\texttt{CALLDOWN[2]}$ không đồng thời bằng không, hãy làm cho thang máy bắt đầu hoạt động E3 của nó sau 20 đơn vị thời gian, và thoát khỏi chương trình con này. (Nếu chương trình con `DECISION` hiện đang được gọi bởi hoạt động độc lập E9, đồng thường trình thang máy có thể đang định vị tại E1.)
- **D3.** [Có lệnh gọi nào không?] Tìm $j \ne \texttt{FLOOR}$ nhỏ nhất mà tại đó $\texttt{CALLUP[}j\texttt{]}$, $\texttt{CALLCAR[}j\texttt{]}$, hoặc $\texttt{CALLDOWN[}j\texttt{]}$ khác không, rồi chuyển sang bước D4. Nhưng nếu không tồn tại $j$ nào như vậy, thì đặt $j \leftarrow 2$ nếu chương trình con `DECISION` hiện đang được gọi bởi bước E6; ngược lại thì thoát khỏi chương trình con này.
- **D4.** [Đặt `STATE`.] Nếu $\texttt{FLOOR} > j$, đặt $\texttt{STATE} \leftarrow \texttt{GOINGDOWN}$; nếu $\texttt{FLOOR} < j$, đặt $\texttt{STATE} \leftarrow \texttt{GOINGUP}$.
- **D5.** [Thang máy đang ngủ?] Nếu đồng thường trình thang máy đang định vị tại bước E1, và nếu $j \ne 2$, hãy đặt thang máy thực hiện bước E6 sau 20 đơn vị thời gian. Thoát khỏi chương trình con. $\blacksquare$

Hệ thống thang máy được mô tả ở trên khá phức tạp khi so sánh với các thuật toán khác mà chúng ta đã thấy trong cuốn sách này, nhưng việc lựa chọn một hệ thống có thực ngoài đời mang tính điển hình cho một bài toán mô phỏng hơn bất kỳ “ví dụ sách giáo khoa” tự bịa nào.

Để giúp hiểu rõ hệ thống, hãy xét Bảng 1, nơi cung cấp một phần lịch sử của một ca mô phỏng. Có lẽ tốt nhất là nên bắt đầu bằng cách xem xét trường hợp đơn giản xuất phát tại thời điểm 4257: Thang máy đang đứng nhàn rỗi ở tầng 2 với cửa đóng kín, thì một người dùng xuất hiện (thời điểm 4384); cứ cho tên của người dùng đó là Don. Hai giây sau, cửa mở ra, và Don bước vào sau hai giây nữa. Bằng cách nhấn nút “3”, anh ta làm cho thang máy bắt đầu đi lên; cuối cùng anh ta bước ra ở tầng 3 và thang máy quay trở về tầng 2.

Các mục đầu tiên trong Bảng 1 cho thấy một kịch bản kịch tính hơn nhiều: Một người dùng gọi thang máy tới tầng 0, nhưng mất kiên nhẫn và bỏ cuộc sau 15,2 giây. Thang máy dừng ở tầng 0 nhưng không thấy ai ở đó; sau đó nó hướng lên tầng 4, vì có một số lệnh gọi muốn đi xuống; v.v.

Việc lập trình hệ thống này cho máy tính (trong trường hợp của chúng ta là `MIX`) xứng đáng được nghiên cứu kỹ lưỡng. Tại bất kỳ thời điểm cho trước nào trong quá trình mô phỏng, ta có thể có nhiều người dùng mô phỏng trong hệ thống (nằm trong các hàng đợi khác nhau và sẵn sàng “bỏ cuộc” vào những thời điểm khác nhau), đồng thời cũng có khả năng thực thi gần như đồng thời các bước E4, E5 và E9 nếu nhiều người đang cố bước ra trong lúc thang máy đang cố đóng cửa lại. Sự trôi qua của thời gian mô phỏng và việc xử lý “tính đồng thời” có thể được lập trình bằng cách cho mỗi thực thể được đại diện bởi một nút bao gồm một trường `NEXTTIME` (biểu thị thời điểm mà hành động tiếp theo của thực thể này sẽ diễn ra) và một trường `NEXTINST` (biểu thị địa chỉ bộ nhớ nơi thực thể này sẽ bắt đầu thực thi các lệnh, tương tự như liên kết đồng thường trình

<!-- [Vol. 1 | Book Page 288 | PDF Page 304] -->

![Hình 12. Một số danh sách được sử dụng trong chương trình mô phỏng thang máy. (Các đầu danh sách xuất hiện ở bên trái.)](../../assets/vol1/fig_02_12_elevator_lists.png)

**Hình 12.** Một số danh sách được sử dụng trong chương trình mô phỏng thang máy. (Các đầu danh sách xuất hiện ở bên trái.)

thông thường). Mỗi thực thể đang chờ thời gian trôi qua được đặt vào một danh sách liên kết kép gọi là danh sách `WAIT`; “lịch trình” (agenda) này được sắp xếp theo các trường `NEXTTIME` của các nút của nó, sao cho các hành động có thể được xử lý theo đúng trình tự thời gian mô phỏng. Chương trình cũng sử dụng các danh sách liên kết kép cho danh sách `ELEVATOR` và cho các danh sách `QUEUE`.

Mỗi nút đại diện cho một hoạt động (dù là một người dùng hay một hành động của thang máy) đều có dạng

$$
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{IN} & \multicolumn{2}{c|}{\texttt{LLINK1}} & \multicolumn{2}{c|}{\texttt{RLINK1}} \\
\hline
\texttt{+} & \multicolumn{5}{c|}{\texttt{NEXTTIME}} \\
\hline
\texttt{+} & \multicolumn{2}{c|}{\texttt{NEXTINST}} & \texttt{0} & \texttt{0} & \texttt{39} \\
\hline
\texttt{+} & \texttt{OUT} & \multicolumn{2}{c|}{\texttt{LLINK2}} & \multicolumn{2}{c|}{\texttt{RLINK2}} \\
\hline
\end{array} \ . \tag{6}
$$

Ở đây `LLINK1` và `RLINK1` là các liên kết cho danh sách `WAIT`; `LLINK2` và `RLINK2` được dùng làm các liên kết trong các danh sách `QUEUE` hoặc danh sách `ELEVATOR`. Hai trường sau cùng này cùng với trường `IN` và `OUT` có ý nghĩa khi nút (6) đại diện cho một người dùng, nhưng chúng không có ý nghĩa đối với các nút đại diện cho các hành động của thang máy. Từ máy thứ ba của nút thực chất là một lệnh “`JMP`” của `MIX`.

Hình 12 cho thấy nội dung điển hình của danh sách `WAIT`, danh sách `ELEVATOR`, và một trong các danh sách `QUEUE`; mỗi nút trong danh sách `QUEUE` đồng thời cũng nằm trong danh sách `WAIT` với $\texttt{NEXTINST} = \text{U4}$, nhưng điều này không được thể hiện trong hình vẽ, vì sự phức tạp của việc liên kết sẽ làm lu mờ ý tưởng cơ bản.

Bây giờ chúng ta hãy xét bản thân chương trình. Nó khá dài, mặc dù (giống như mọi chương trình dài khác) nó được chia thành những phần nhỏ mà mỗi phần tự thân nó lại khá đơn giản.

<!-- [Vol. 1 | Book Page 289 | PDF Page 305] -->

Trước hết là một số dòng mã chỉ dùng để định nghĩa nội dung ban đầu của các bảng. Có một vài điểm đáng chú ý ở đây: Ta có các đầu danh sách cho danh sách `WAIT` (dòng 010–011), các danh sách `QUEUE` (dòng 026–031), và danh sách `ELEVATOR` (dòng 032–033). Mỗi đầu danh sách này là một nút có dạng (6), nhưng các từ máy không quan trọng đã được lược bỏ; đầu danh sách `WAIT` chỉ chứa hai từ máy đầu tiên của một nút, còn các đầu danh sách `QUEUE` và `ELEVATOR` chỉ đòi hỏi từ máy cuối cùng của một nút. Ta cũng có bốn nút luôn hiện diện trong hệ thống (dòng 012–023): `USER1`, một nút luôn được định vị tại bước U1 để sẵn sàng đưa một người dùng mới vào hệ thống; `ELEV1`, một nút điều khiển các hành động chính của thang máy tại các bước E1, E2, E3, E4, E6, E7 và E8; cùng với `ELEV2` và `ELEV3`, các nút được dùng cho các hành động E5 và E9 của thang máy, vốn diễn ra độc lập với các hành động khác của thang máy xét theo thời gian mô phỏng. Mỗi nút trong bốn nút này chỉ chứa ba từ máy, vì chúng không bao giờ xuất hiện trong các danh sách `QUEUE` hay `ELEVATOR`. Các nút đại diện cho từng người dùng thực sự trong hệ thống sẽ xuất hiện trong một kho lưu trữ (storage pool) nằm ngay sau chương trình chính.

$$
\begin{array}{rllll}
\textit{001} & \texttt{*} & \multicolumn{3}{l}{\texttt{THE ELEVATOR SIMULATION}} \\
\textit{002} & \texttt{IN} & \texttt{EQU} & \texttt{1:1} & \text{Định nghĩa các trường} \\
\textit{003} & \texttt{LLINK1} & \texttt{EQU} & \texttt{2:3} & \quad\text{bên trong các nút} \\
\textit{004} & \texttt{RLINK1} & \texttt{EQU} & \texttt{4:5} & \\
\textit{005} & \texttt{NEXTINST} & \texttt{EQU} & \texttt{0:2} & \\
\textit{006} & \texttt{OUT} & \texttt{EQU} & \texttt{1:1} & \\
\textit{007} & \texttt{LLINK2} & \texttt{EQU} & \texttt{2:3} & \\
\textit{008} & \texttt{RLINK2} & \texttt{EQU} & \texttt{4:5} & \\[6pt]
\textit{009} & \texttt{*} & \multicolumn{3}{l}{\texttt{FIXED-SIZE TABLES AND LIST HEADS}} \\
\textit{010} & \texttt{WAIT} & \texttt{CON} & \texttt{*+2(LLINK1),*+2(RLINK1)} & \text{Đầu danh sách của danh sách }\texttt{WAIT} \\
\textit{011} & & \texttt{CON} & \texttt{0} & \quad\texttt{NEXTTIME} = 0\text{ luôn luôn} \\
\textit{012} & \texttt{USER1} & \texttt{CON} & \texttt{*-2(LLINK1),*-2(RLINK1)} & \text{Nút này đại diện cho hành động} \\
\textit{013} & & \texttt{CON} & \texttt{0} & \quad\text{U1 và ban đầu nó là phần tử} \\
\textit{014} & & \texttt{JMP} & \texttt{U1} & \quad\text{duy nhất trong danh sách }\texttt{WAIT}. \\
\textit{015} & \texttt{ELEV1} & \texttt{CON} & \texttt{0} & \text{Nút này đại diện cho các} \\
\textit{016} & & \texttt{CON} & \texttt{0} & \quad\text{hành động của thang máy, ngoại trừ} \\
\textit{017} & & \texttt{JMP} & \texttt{E1} & \quad\text{E5 và E9.} \\
\textit{018} & \texttt{ELEV2} & \texttt{CON} & \texttt{0} & \text{Nút này đại diện cho} \\
\textit{019} & & \texttt{CON} & \texttt{0} & \quad\text{hành động thang máy độc lập} \\
\textit{020} & & \texttt{JMP} & \texttt{E5} & \quad\text{tại E5.} \\
\textit{021} & \texttt{ELEV3} & \texttt{CON} & \texttt{0} & \text{Nút này đại diện cho} \\
\textit{022} & & \texttt{CON} & \texttt{0} & \quad\text{hành động thang máy độc lập} \\
\textit{023} & & \texttt{JMP} & \texttt{E9} & \quad\text{tại E9.} \\
\textit{024} & \texttt{AVAIL} & \texttt{CON} & \texttt{0} & \text{Liên kết tới các nút khả dụng} \\
\textit{025} & \texttt{TIME} & \texttt{CON} & \texttt{0} & \text{Thời gian mô phỏng hiện tại} \\
\textit{026} & \texttt{QUEUE} & \texttt{EQU} & \texttt{*-3} & \\
\textit{027} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{Đầu danh sách cho }\texttt{QUEUE[0]} \\
\textit{028} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{Đầu danh sách cho }\texttt{QUEUE[1]} \\
\textit{029} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{Mọi hàng đợi ban đầu} \\
\textit{030} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \quad\text{đều rỗng} \\
\textit{031} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{Đầu danh sách cho }\texttt{QUEUE[4]}
\end{array}
$$

<!-- [Vol. 1 | Book Page 290 | PDF Page 306] -->

$$
\begin{array}{rllll}
\textit{032} & \texttt{ELEVATOR} & \texttt{EQU} & \texttt{*-3} & \\
\textit{033} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{Đầu danh sách cho }\texttt{ELEVATOR} \\
\textit{034} & & \texttt{CON} & \texttt{0} & \text{Phần “đệm” cho bảng }\texttt{CALL} \\
\textit{035} & & \texttt{CON} & \texttt{0} & \quad\text{(xem dòng 183–186)} \\
\textit{036} & & \texttt{CON} & \texttt{0} & \\
\textit{037} & & \texttt{CON} & \texttt{0} & \\
\textit{038} & \texttt{CALL} & \texttt{CON} & \texttt{0} & \texttt{CALLUP[0]},\ \texttt{CALLCAR[0]},\ \texttt{CALLDOWN[0]} \\
\textit{039} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[1]},\ \texttt{CALLCAR[1]},\ \texttt{CALLDOWN[1]} \\
\textit{040} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[2]},\ \texttt{CALLCAR[2]},\ \texttt{CALLDOWN[2]} \\
\textit{041} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[3]},\ \texttt{CALLCAR[3]},\ \texttt{CALLDOWN[3]} \\
\textit{042} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[4]},\ \texttt{CALLCAR[4]},\ \texttt{CALLDOWN[4]} \\
\textit{043} & & \texttt{CON} & \texttt{0} & \text{Phần “đệm” cho bảng }\texttt{CALL} \\
\textit{044} & & \texttt{CON} & \texttt{0} & \quad\text{(xem dòng 178–181)} \\
\textit{045} & & \texttt{CON} & \texttt{0} & \\
\textit{046} & & \texttt{CON} & \texttt{0} & \\
\textit{047} & \texttt{D1} & \texttt{CON} & \texttt{0} & \text{Cho biết cửa mở, có hoạt động} \\
\textit{048} & \texttt{D2} & \texttt{CON} & \texttt{0} & \text{Cho biết không đứng yên kéo dài} \\
\textit{049} & \texttt{D3} & \texttt{CON} & \texttt{0} & \text{Cho biết cửa mở, không có hoạt động}\quad\blacksquare
\end{array}
$$

Phần tiếp theo của mã chương trình chứa các chương trình con cơ sở và các thường trình điều khiển chính cho quá trình mô phỏng. Hai chương trình con `INSERT` và `DELETE` thực hiện các thao tác điển hình trên danh sách liên kết kép; chúng đưa nút hiện tại vào hoặc lấy nút hiện tại ra khỏi một danh sách `QUEUE` hoặc `ELEVATOR`. (Trong chương trình, “nút hiện tại” `C` luôn được biểu diễn bởi thanh ghi chỉ số 6.) Ngoài ra còn có các chương trình con dành cho danh sách `WAIT`: Chương trình con `SORTIN` thêm nút hiện tại vào danh sách `WAIT`, sắp xếp nó vào đúng vị trí dựa trên trường `NEXTTIME` của nó. Chương trình con `IMMED` chèn nút hiện tại vào đầu danh sách `WAIT`. Chương trình con `HOLD` đưa nút hiện tại vào danh sách `WAIT`, với `NEXTTIME` bằng thời gian hiện tại cộng với đại lượng nằm trong thanh ghi A. Chương trình con `DELETEW` xóa nút hiện tại khỏi danh sách `WAIT`.

Thường trình `CYCLE` là trái tim của bộ điều khiển mô phỏng: Nó quyết định hoạt động nào sẽ tác động tiếp theo (cụ thể là phần tử đầu tiên của danh sách `WAIT`, vốn ta biết là khác rỗng), và nhảy tới đó. Có hai lối vào đặc biệt dẫn tới `CYCLE`: `CYCLE1` trước tiên thiết lập `NEXTINST` trong nút hiện tại, còn `HOLDC` thì tương tự nhưng có thêm một lời gọi tới chương trình con `HOLD`. Như vậy, hiệu ứng của lệnh “`JMP HOLDC`” với đại lượng $t$ trong thanh ghi A là tạm dừng hoạt động trong $t$ đơn vị thời gian mô phỏng rồi sau đó quay lại ô nhớ kế tiếp.

$$
\begin{array}{rllll}
\textit{050} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINES AND CONTROL ROUTINE}} \\
\textit{051} & \texttt{INSERT} & \texttt{STJ} & \texttt{9F} & \text{Chèn }\texttt{NODE(C)}\text{ vào bên trái của }\texttt{NODE(rI1)}\text{:} \\
\textit{052} & & \texttt{LD2} & \texttt{3,1(LLINK2)} & \text{rI2} \leftarrow \texttt{LLINK2(rI1)}. \\
\textit{053} & & \texttt{ST2} & \texttt{3,6(LLINK2)} & \texttt{LLINK2(C)} \leftarrow \text{rI2}. \\
\textit{054} & & \texttt{ST6} & \texttt{3,1(LLINK2)} & \texttt{LLINK2(rI1)} \leftarrow \texttt{C}. \\
\textit{055} & & \texttt{ST6} & \texttt{3,2(RLINK2)} & \texttt{RLINK2(rI2)} \leftarrow \texttt{C}. \\
\textit{056} & & \texttt{ST1} & \texttt{3,6(RLINK2)} & \texttt{RLINK2(C)} \leftarrow \text{rI1}. \\
\textit{057} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát khỏi chương trình con.} \\
\textit{058} & \texttt{DELETE} & \texttt{STJ} & \texttt{9F} & \text{Xóa }\texttt{NODE(C)}\text{ khỏi danh sách của nó:} \\
\textit{059} & & \texttt{LD1} & \texttt{3,6(LLINK2)} & \texttt{P} \leftarrow \texttt{LLINK2(C)}. \\
\textit{060} & & \texttt{LD2} & \texttt{3,6(RLINK2)} & \texttt{Q} \leftarrow \texttt{RLINK2(C)}.
\end{array}
$$

<!-- [Vol. 1 | Book Page 291 | PDF Page 307] -->

$$
\begin{array}{rllll}
\textit{061} & & \texttt{ST1} & \texttt{3,2(LLINK2)} & \texttt{LLINK2(Q)} \leftarrow \texttt{P}. \\
\textit{062} & & \texttt{ST2} & \texttt{3,1(RLINK2)} & \texttt{RLINK2(P)} \leftarrow \texttt{Q}. \\
\textit{063} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát khỏi chương trình con.} \\
\textit{064} & \texttt{IMMED} & \texttt{STJ} & \texttt{9F} & \text{Chèn }\texttt{NODE(C)}\text{ vào đầu danh sách }\texttt{WAIT}\text{:} \\
\textit{065} & & \texttt{LDA} & \texttt{TIME} & \\
\textit{066} & & \texttt{STA} & \texttt{1,6} & \text{Đặt }\texttt{NEXTTIME(C)} \leftarrow \texttt{TIME}. \\
\textit{067} & & \texttt{ENT1} & \texttt{WAIT} & \texttt{P} \leftarrow \texttt{LOC(WAIT)}. \\
\textit{068} & & \texttt{JMP} & \texttt{2F} & \text{Chèn }\texttt{NODE(C)}\text{ vào bên phải của }\texttt{NODE(P)}. \\
\textit{069} & \texttt{HOLD} & \texttt{ADD} & \texttt{TIME} & \text{rA} \leftarrow \texttt{TIME} + \text{rA}. \\
\textit{070} & \texttt{SORTIN} & \texttt{STJ} & \texttt{9F} & \text{Sắp xếp }\texttt{NODE(C)}\text{ vào danh sách }\texttt{WAIT}\text{:} \\
\textit{071} & & \texttt{STA} & \texttt{1,6} & \text{Đặt }\texttt{NEXTTIME(C)} \leftarrow \text{rA}. \\
\textit{072} & & \texttt{ENT1} & \texttt{WAIT} & \texttt{P} \leftarrow \texttt{LOC(WAIT)}. \\
\textit{073} & & \texttt{LD1} & \texttt{0,1(LLINK1)} & \texttt{P} \leftarrow \texttt{LLINK1(P)}. \\
\textit{074} & & \texttt{CMPA} & \texttt{1,1} & \text{So sánh các trường }\texttt{NEXTTIME}\text{, từ phải sang trái.} \\
\textit{075} & & \texttt{JL} & \texttt{*-2} & \text{Lặp lại cho đến khi }\texttt{NEXTTIME(C)} \ge \texttt{NEXTTIME(P)}. \\
\textit{076} & \texttt{2H} & \texttt{LD2} & \texttt{0,1(RLINK1)} & \texttt{Q} \leftarrow \texttt{RLINK1(P)}. \\
\textit{077} & & \texttt{ST2} & \texttt{0,6(RLINK1)} & \texttt{RLINK1(C)} \leftarrow \texttt{Q}. \\
\textit{078} & & \texttt{ST1} & \texttt{0,6(LLINK1)} & \texttt{LLINK1(C)} \leftarrow \texttt{P}. \\
\textit{079} & & \texttt{ST6} & \texttt{0,1(RLINK1)} & \texttt{RLINK1(P)} \leftarrow \texttt{C}. \\
\textit{080} & & \texttt{ST6} & \texttt{0,2(LLINK1)} & \texttt{LLINK1(Q)} \leftarrow \texttt{C}. \\
\textit{081} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Thoát khỏi chương trình con.} \\
\textit{082} & \texttt{DELETEW} & \texttt{STJ} & \texttt{9F} & \text{Xóa }\texttt{NODE(C)}\text{ khỏi danh sách }\texttt{WAIT}\text{:} \\
\textit{083} & & \texttt{LD1} & \texttt{0,6(LLINK1)} & \text{(Giống hệt các dòng 058–063} \\
\textit{084} & & \texttt{LD2} & \texttt{0,6(RLINK1)} & \quad\text{ngoại trừ }\texttt{LLINK1}\text{, }\texttt{RLINK1}\text{ được dùng} \\
\textit{085} & & \texttt{ST1} & \texttt{0,2(LLINK1)} & \quad\text{thay cho }\texttt{LLINK2}\text{, }\texttt{RLINK2}\text{.)} \\
\textit{086} & & \texttt{ST2} & \texttt{0,1(RLINK1)} & \\
\textit{087} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \\
\textit{088} & \texttt{CYCLE1} & \texttt{STJ} & \texttt{2,6(NEXTINST)} & \text{Đặt }\texttt{NEXTINST(C)} \leftarrow \text{rJ}. \\
\textit{089} & & \texttt{JMP} & \texttt{CYCLE} & \\
\textit{090} & \texttt{HOLDC} & \texttt{STJ} & \texttt{2,6(NEXTINST)} & \text{Đặt }\texttt{NEXTINST(C)} \leftarrow \text{rJ}. \\
\textit{091} & & \texttt{JMP} & \texttt{HOLD} & \text{Chèn }\texttt{NODE(C)}\text{ vào }\texttt{WAIT}\text{, trễ một lượng rA.} \\
\textit{092} & \texttt{CYCLE} & \texttt{LD6} & \texttt{WAIT(RLINK1)} & \text{Đặt nút hiện tại }\texttt{C} \leftarrow \texttt{RLINK1(LOC(WAIT))}. \\
\textit{093} & & \texttt{LDA} & \texttt{1,6} & \\
\textit{094} & & \texttt{STA} & \texttt{TIME} & \texttt{TIME} \leftarrow \texttt{NEXTTIME(C)}. \\
\textit{095} & & \texttt{JMP} & \texttt{DELETEW} & \text{Loại bỏ }\texttt{NODE(C)}\text{ khỏi danh sách }\texttt{WAIT}. \\
\textit{096} & & \texttt{JMP} & \texttt{2,6} & \text{Nhảy tới }\texttt{NEXTINST(C)}.\quad\blacksquare
\end{array}
$$

Tiếp theo là chương trình cho Đồng thường trình U. Khi bắt đầu bước U1, nút hiện tại `C` là `USER1` (xem dòng 012–014 ở trên), và các dòng 099–100 của chương trình làm cho `USER1` được chèn lại vào danh sách `WAIT` sao cho người dùng tiếp theo sẽ được sinh ra sau `INTERTIME` đơn vị thời gian mô phỏng. Các dòng 101–114 tiếp theo đảm nhận việc thiết lập một nút cho người dùng vừa mới được sinh ra; tầng `IN` và tầng `OUT` được ghi nhận vào vị trí nút này. Ngăn xếp `AVAIL` được liên kết đơn trong trường `RLINK1` của mỗi nút. Lưu ý rằng các dòng 101–108 thực hiện hành động “$\texttt{C} \Leftarrow \texttt{AVAIL}$” bằng kỹ thuật `POOLMAX`, 2.2.3–(7); ở đây không cần kiểm tra `OVERFLOW`, vì tổng kích thước của kho lưu trữ (số lượng người dùng trong hệ thống tại bất kỳ thời điểm nào) hiếm khi vượt quá 10 nút (40 từ máy). Việc hoàn trả một nút về ngăn xếp `AVAIL` xuất hiện ở các dòng 156–158.

<!-- [Vol. 1 | Book Page 292 | PDF Page 308] -->

Trong suốt chương trình, thanh ghi chỉ số 4 bằng biến `FLOOR`, và thanh ghi chỉ số 5 mang giá trị dương, âm hoặc bằng không, tùy thuộc vào việc $\texttt{STATE} = \texttt{GOINGUP}$, `GOINGDOWN`, hay `NEUTRAL`. Các biến $\texttt{CALLUP[}j\texttt{]}$, $\texttt{CALLCAR[}j\texttt{]}$, và $\texttt{CALLDOWN[}j\texttt{]}$ lần lượt chiếm các trường `(1:1)`, `(3:3)`, và `(5:5)` của ô nhớ $\texttt{CALL} + j$.

$$
\begin{array}{rllll}
\textit{097} & \texttt{*} & \multicolumn{3}{l}{\texttt{COROUTINE U}} \\
\textit{098} & \texttt{U1} & \texttt{JMP} & \texttt{VALUES} & \underline{\text{U1. Bước vào, chuẩn bị cho người tiếp theo.}} \\
\textit{099} & & \texttt{LDA} & \texttt{INTERTIME} & \text{Tính }\texttt{IN}\text{, }\texttt{OUT}\text{, }\texttt{GIVEUPTIME}\text{, }\texttt{INTERTIME}. \\
\textit{100} & & \texttt{JMP} & \texttt{HOLD} & \texttt{INTERTIME}\text{ được tính bởi chương trình con }\texttt{VALUES}. \\
\textit{101} & & \texttt{LD6} & \texttt{AVAIL} & \text{Đưa }\texttt{NODE(C)}\text{ vào }\texttt{WAIT}\text{, trễ }\texttt{INTERTIME}. \\
\textit{102} & & \texttt{J6P} & \texttt{1F} & \texttt{C} \leftarrow \texttt{AVAIL}. \\
\textit{103} & & \texttt{LD6} & \texttt{POOLMAX} & \text{Nếu }\texttt{AVAIL} \ne \Lambda\text{, nhảy.} \\
\textit{104} & & \texttt{INC6} & \texttt{4} & \texttt{C} \leftarrow \texttt{POOLMAX} + 4. \\
\textit{105} & & \texttt{ST6} & \texttt{POOLMAX} & \texttt{POOLMAX} \leftarrow \texttt{C}. \\
\textit{106} & & \texttt{JMP} & \texttt{*+3} & \text{Giả sử rằng tràn bộ nhớ sẽ không xảy ra.} \\
\textit{107} & \texttt{1H} & \texttt{LDA} & \texttt{0,6(RLINK1)} & \\
\textit{108} & & \texttt{STA} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{RLINK1(AVAIL)}. \\
\textit{109} & & \texttt{LD1} & \texttt{INFLOOR} & \text{rI1} \leftarrow \texttt{INFLOOR}\text{ (được tính bởi }\texttt{VALUES}\text{ ở trên).} \\
\textit{110} & & \texttt{ST1} & \texttt{0,6(IN)} & \texttt{IN(C)} \leftarrow \text{rI1}. \\
\textit{111} & & \texttt{LD2} & \texttt{OUTFLOOR} & \text{rI2} \leftarrow \texttt{OUTFLOOR}\text{ (được tính bởi }\texttt{VALUES}\text{).} \\
\textit{112} & & \texttt{ST2} & \texttt{3,6(OUT)} & \texttt{OUT(C)} \leftarrow \text{rI2}. \\
\textit{113} & & \texttt{ENTA} & \texttt{39} & \text{Đặt hằng số 39 (mã lệnh }\texttt{JMP}\text{)} \\
\textit{114} & & \texttt{STA} & \texttt{2,6} & \quad\text{vào từ máy thứ ba của định dạng nút (6).} \\
\textit{115} & \texttt{U2} & \texttt{ENTA} & \texttt{0,4} & \underline{\text{U2. Bấm nút gọi và chờ.}}\text{ Đặt rA} \leftarrow \texttt{FLOOR}. \\
\textit{116} & & \texttt{DECA} & \texttt{0,1} & \texttt{FLOOR} - \texttt{IN}. \\
\textit{117} & & \texttt{ST6} & \texttt{TEMP} & \text{Lưu giá trị của C.} \\
\textit{118} & & \texttt{JANZ} & \texttt{2F} & \text{Nhảy nếu }\texttt{FLOOR} \ne \texttt{IN}. \\
\textit{119} & & \texttt{ENT6} & \texttt{ELEV1} & \text{Đặt }\texttt{C} \leftarrow \texttt{LOC(ELEV1)}. \\
\textit{120} & & \texttt{LDA} & \texttt{2,6(NEXTINST)} & \text{Thang máy có đang định vị tại E6 không?} \\
\textit{121} & & \texttt{DECA} & \texttt{E6} & \\
\textit{122} & & \texttt{JANZ} & \texttt{3F} & \\
\textit{123} & & \texttt{ENTA} & \texttt{E3} & \text{Nếu có, định vị lại nó tại E3.} \\
\textit{124} & & \texttt{STA} & \texttt{2,6(NEXTINST)} & \\
\textit{125} & & \texttt{JMP} & \texttt{DELETEW} & \text{Loại bỏ nó khỏi danh sách }\texttt{WAIT} \\
\textit{126} & & \texttt{JMP} & \texttt{4F} & \quad\text{và chèn lại nó vào đầu danh sách }\texttt{WAIT}. \\
\textit{127} & \texttt{3H} & \texttt{LDA} & \texttt{D3} & \\
\textit{128} & & \texttt{JAZ} & \texttt{2F} & \text{Nhảy nếu }\texttt{D3} = 0. \\
\textit{129} & & \texttt{ST6} & \texttt{D1} & \text{Ngược lại, làm cho }\texttt{D1}\text{ khác không.} \\
\textit{130} & & \texttt{STZ} & \texttt{D3} & \text{Đặt }\texttt{D3} \leftarrow 0. \\
\textit{131} & \texttt{4H} & \texttt{JMP} & \texttt{IMMED} & \text{Chèn }\texttt{ELEV1}\text{ vào đầu danh sách }\texttt{WAIT}. \\
\textit{132} & & \texttt{JMP} & \texttt{U3} & \text{(rI1 và rI2 đã thay đổi.)} \\
\textit{133} & \texttt{2H} & \texttt{DEC2} & \texttt{0,1} & \text{rI2} \leftarrow \texttt{OUT} - \texttt{IN}. \\
\textit{134} & & \texttt{ENTA} & \texttt{1} & \\
\textit{135} & & \texttt{J2P} & \texttt{*+3} & \text{Nhảy nếu đi lên.} \\
\textit{136} & & \texttt{STA} & \texttt{CALL,1(5:5)} & \text{Đặt }\texttt{CALLDOWN[IN]} \leftarrow 1. \\
\textit{137} & & \texttt{JMP} & \texttt{*+2} & \\
\textit{138} & & \texttt{STA} & \texttt{CALL,1(1:1)} & \text{Đặt }\texttt{CALLUP[IN]} \leftarrow 1. \\
\textit{139} & & \texttt{LDA} & \texttt{D2} &
\end{array}
$$

<!-- [Vol. 1 | Book Page 293 | PDF Page 309] -->

$$
\begin{array}{rllll}
\textit{140} & & \texttt{JAZ} & \texttt{*+3} & \text{Nếu }\texttt{D2} = 0\text{, gọi chương trình con }\texttt{DECISION}. \\
\textit{141} & & \texttt{LDA} & \texttt{ELEV1+2(NEXTINST)} & \\
\textit{142} & & \texttt{DECA} & \texttt{E1} & \text{Nếu thang máy đang ở E1, gọi} \\
\textit{143} & & \texttt{JAZ} & \texttt{DECISION} & \quad\text{chương trình con }\texttt{DECISION}. \\
\textit{144} & \texttt{U3} & \texttt{LD6} & \texttt{TEMP} & \underline{\text{U3. Xếp vào hàng đợi.}} \\
\textit{145} & & \texttt{LD1} & \texttt{0,6(IN)} & \\
\textit{146} & & \texttt{ENT1} & \texttt{QUEUE,1} & \text{rI1} \leftarrow \texttt{LOC(QUEUE[IN])}. \\
\textit{147} & & \texttt{JMP} & \texttt{INSERT} & \text{Chèn }\texttt{NODE(C)}\text{ vào đầu bên phải của }\texttt{QUEUE[IN]}. \\
\textit{148} & \texttt{U4A} & \texttt{LDA} & \texttt{GIVEUPTIME} & \\
\textit{149} & & \texttt{JMP} & \texttt{HOLDC} & \text{Chờ }\texttt{GIVEUPTIME}\text{ đơn vị thời gian.} \\
\textit{150} & \texttt{U4} & \texttt{LDA} & \texttt{0,6(IN)} & \underline{\text{U4. Bỏ cuộc.}} \\
\textit{151} & & \texttt{DECA} & \texttt{0,4} & \texttt{IN(C)} - \texttt{FLOOR}. \\
\textit{152} & & \texttt{JANZ} & \texttt{*+3} & \\
\textit{153} & & \texttt{LDA} & \texttt{D1} & \texttt{FLOOR} = \texttt{IN(C)}. \\
\textit{154} & & \texttt{JANZ} & \texttt{U4A} & \text{Xem bài tập 7.} \\
\textit{155} & \texttt{U6} & \texttt{JMP} & \texttt{DELETE} & \underline{\text{U6. Bước ra.}}\ \texttt{NODE(C)}\text{ bị xóa} \\
\textit{156} & & \texttt{LDA} & \texttt{AVAIL} & \quad\text{khỏi }\texttt{QUEUE}\text{ hoặc }\texttt{ELEVATOR}. \\
\textit{157} & & \texttt{STA} & \texttt{0,6(RLINK1)} & \texttt{AVAIL} \Leftarrow \texttt{C}. \\
\textit{158} & & \texttt{ST6} & \texttt{AVAIL} & \\
\textit{159} & & \texttt{JMP} & \texttt{CYCLE} & \text{Tiếp tục mô phỏng.} \\
\textit{160} & \texttt{U5} & \texttt{JMP} & \texttt{DELETE} & \underline{\text{U5. Bước vào.}}\ \texttt{NODE(C)}\text{ bị xóa} \\
\textit{161} & & \texttt{ENT1} & \texttt{ELEVATOR} & \quad\text{khỏi }\texttt{QUEUE}. \\
\textit{162} & & \texttt{JMP} & \texttt{INSERT} & \text{Chèn nó vào bên phải của }\texttt{ELEVATOR}. \\
\textit{163} & & \texttt{ENTA} & \texttt{1} & \\
\textit{164} & & \texttt{LD2} & \texttt{3,6(OUT)} & \\
\textit{165} & & \texttt{STA} & \texttt{CALL,2(3:3)} & \text{Đặt }\texttt{CALLCAR[OUT(C)]} \leftarrow 1. \\
\textit{166} & & \texttt{J5NZ} & \texttt{CYCLE} & \text{Nhảy nếu }\texttt{STATE} \ne \texttt{NEUTRAL}. \\
\textit{167} & & \texttt{DEC2} & \texttt{0,4} & \text{rI2} \leftarrow \texttt{OUT(C)} - \texttt{FLOOR}. \\
\textit{168} & & \texttt{ENT5} & \texttt{0,2} & \text{Đặt }\texttt{STATE}\text{ theo đúng hướng.} \\
\textit{169} & & \texttt{ENT6} & \texttt{ELEV2} & \text{Đặt }\texttt{C} \leftarrow \texttt{LOC(ELEV2)}. \\
\textit{170} & & \texttt{JMP} & \texttt{DELETEW} & \text{Loại bỏ hành động E5 khỏi danh sách }\texttt{WAIT}. \\
\textit{171} & & \texttt{ENTA} & \texttt{25} & \\
\textit{172} & & \texttt{JMP} & \texttt{E5A} & \text{Khởi động lại hành động E5 sau 25 đơn vị kể từ bây giờ.}\quad\blacksquare
\end{array}
$$

Chương trình cho đồng thường trình E là một bản chuyển dịch khá trực tiếp từ phần mô tả bán hình thức đã nêu trước đó. Có lẽ phần thú vị nhất là việc chuẩn bị cho các hành động độc lập của thang máy ở bước E3, và việc tìm kiếm trên các danh sách `ELEVATOR` và `QUEUE` ở bước E4.

$$
\begin{array}{rllll}
\textit{173} & \texttt{*} & \multicolumn{3}{l}{\texttt{COROUTINE E}} \\
\textit{174} & \texttt{E1A} & \texttt{JMP} & \texttt{CYCLE1} & \text{Đặt }\texttt{NEXTINST} \leftarrow \text{E1, chuyển tới }\texttt{CYCLE}. \\
\textit{175} & \texttt{E1} & \texttt{EQU} & \texttt{*} & \underline{\text{E1. Chờ lệnh gọi.}}\text{ (không có hành động)} \\
\textit{176} & \texttt{E2A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{177} & \texttt{E2} & \texttt{J5N} & \texttt{1F} & \underline{\text{E2. Đổi trạng thái?}} \\
\textit{178} & & \texttt{LDA} & \texttt{CALL+1,4} & \text{Trạng thái là }\texttt{GOINGUP}. \\
\textit{179} & & \texttt{ADD} & \texttt{CALL+2,4} & \\
\textit{180} & & \texttt{ADD} & \texttt{CALL+3,4} & \\
\textit{181} & & \texttt{ADD} & \texttt{CALL+4,4} & \\
\textit{182} & & \texttt{JAP} & \texttt{E3} & \text{Có lệnh gọi nào cho các tầng cao hơn không?}
\end{array}
$$

<!-- [Vol. 1 | Book Page 294 | PDF Page 310] -->

$$
\begin{array}{rllll}
\textit{183} & & \texttt{LDA} & \texttt{CALL-1,4(3:3)} & \text{Nếu không, hành khách trong} \\
\textit{184} & & \texttt{ADD} & \texttt{CALL-2,4(3:3)} & \quad\text{thang máy có gọi xuống các tầng thấp hơn không?} \\
\textit{185} & & \texttt{ADD} & \texttt{CALL-3,4(3:3)} & \\
\textit{186} & & \texttt{ADD} & \texttt{CALL-4,4(3:3)} & \\
\textit{187} & & \texttt{JMP} & \texttt{2F} & \\
\textit{188} & \texttt{1H} & \texttt{LDA} & \texttt{CALL-1,4} & \text{Trạng thái là }\texttt{GOINGDOWN}. \\
\textit{189} & & \texttt{ADD} & \texttt{CALL-2,4} & \text{Các hành động giống như dòng 178–186.} \\
\vdots & & & & \\
\textit{196} & & \texttt{ADD} & \texttt{CALL+4,4(3:3)} & \\
\textit{197} & \texttt{2H} & \texttt{ENN5} & \texttt{0,5} & \text{Đảo ngược hướng của }\texttt{STATE}. \\
\textit{198} & & \texttt{STZ} & \texttt{CALL,4} & \text{Đặt các biến }\texttt{CALL}\text{ về không.} \\
\textit{199} & & \texttt{JANZ} & \texttt{E3} & \text{Nhảy nếu được gọi theo hướng ngược lại;} \\
\textit{200} & & \texttt{ENT5} & \texttt{0} & \quad\text{ngược lại đặt }\texttt{STATE} \leftarrow \texttt{NEUTRAL}. \\
\textit{201} & \texttt{E3} & \texttt{ENT6} & \texttt{ELEV3} & \underline{\text{E3. Mở cửa.}} \\
\textit{202} & & \texttt{LDA} & \texttt{0,6} & \text{Nếu hoạt động E9 đã được lên lịch,} \\
\textit{203} & & \texttt{JANZ} & \texttt{DELETEW} & \quad\text{hãy loại bỏ nó khỏi danh sách }\texttt{WAIT}. \\
\textit{204} & & \texttt{ENTA} & \texttt{300} & \\
\textit{205} & & \texttt{JMP} & \texttt{HOLD} & \text{Lên lịch hoạt động E9 sau 300 đơn vị.} \\
\textit{206} & & \texttt{ENT6} & \texttt{ELEV2} & \\
\textit{207} & & \texttt{ENTA} & \texttt{76} & \\
\textit{208} & & \texttt{JMP} & \texttt{HOLD} & \text{Lên lịch hoạt động E5 sau 76 đơn vị.} \\
\textit{209} & & \texttt{ST6} & \texttt{D2} & \text{Đặt }\texttt{D2}\text{ khác không.} \\
\textit{210} & & \texttt{ST6} & \texttt{D1} & \text{Đặt }\texttt{D1}\text{ khác không.} \\
\textit{211} & & \texttt{ENTA} & \texttt{20} & \\
\textit{212} & \texttt{E4A} & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{213} & & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{214} & \texttt{E4} & \texttt{ENTA} & \texttt{0,4} & \underline{\text{E4. Cho người ra, vào.}} \\
\textit{215} & & \texttt{SLA} & \texttt{4} & \text{Đặt trường }\texttt{OUT}\text{ của rA thành }\texttt{FLOOR}. \\
\textit{216} & & \texttt{ENT6} & \texttt{ELEVATOR} & \texttt{C} \leftarrow \texttt{LOC(ELEVATOR)}. \\
\textit{217} & \texttt{1H} & \texttt{LD6} & \texttt{3,6(LLINK2)} & \texttt{C} \leftarrow \texttt{LLINK2(C)}. \\
\textit{218} & & \texttt{CMP6} & \texttt{=ELEVATOR=} & \text{Tìm kiếm danh sách }\texttt{ELEVATOR}\text{, từ phải sang trái.} \\
\textit{219} & & \texttt{JE} & \texttt{1F} & \text{Nếu }\texttt{C} = \texttt{LOC(ELEVATOR)}\text{, việc tìm kiếm hoàn tất.} \\
\textit{220} & & \texttt{CMPA} & \texttt{3,6(OUT)} & \text{So sánh }\texttt{OUT(C)}\text{ với }\texttt{FLOOR}. \\
\textit{221} & & \texttt{JNE} & \texttt{1B} & \text{Nếu không bằng, tiếp tục tìm kiếm;} \\
\textit{222} & & \texttt{ENTA} & \texttt{U6} & \quad\text{ngược lại chuẩn bị chuyển người dùng tới U6.} \\
\textit{223} & & \texttt{JMP} & \texttt{2F} & \\
\textit{224} & \texttt{1H} & \texttt{LD6} & \texttt{QUEUE+3,4(RLINK2)} & \text{Đặt }\texttt{C} \leftarrow \texttt{RLINK2(LOC(QUEUE[FLOOR]))}. \\
\textit{225} & & \texttt{CMP6} & \texttt{3,6(RLINK2)} & \text{Có phải }\texttt{C} = \texttt{RLINK2(C)}\text{?} \\
\textit{226} & & \texttt{JE} & \texttt{1F} & \text{Nếu đúng, hàng đợi đang rỗng.} \\
\textit{227} & & \texttt{JMP} & \texttt{DELETEW} & \text{Nếu không, hủy hành động U4 của người dùng này.} \\
\textit{228} & & \texttt{ENTA} & \texttt{U5} & \text{Chuẩn bị thay thế U4 bằng U5.} \\
\textit{229} & \texttt{2H} & \texttt{STA} & \texttt{2,6(NEXTINST)} & \text{Đặt }\texttt{NEXTINST(C)}. \\
\textit{230} & & \texttt{JMP} & \texttt{IMMED} & \text{Đưa người dùng vào đầu danh sách }\texttt{WAIT}. \\
\textit{231} & & \texttt{ENTA} & \texttt{25} & \\
\textit{232} & & \texttt{JMP} & \texttt{E4A} & \text{Chờ 25 đơn vị và lặp lại E4.} \\
\textit{233} & \texttt{1H} & \texttt{STZ} & \texttt{D1} & \text{Đặt }\texttt{D1} \leftarrow 0. \\
\textit{234} & & \texttt{ST6} & \texttt{D3} & \text{Đặt }\texttt{D3}\text{ khác không.} \\
\textit{235} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay lại để mô phỏng các sự kiện khác.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 295 | PDF Page 311] -->

$$
\begin{array}{rllll}
\textit{236} & \texttt{E5A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{237} & \texttt{E5} & \texttt{LDA} & \texttt{D1} & \underline{\text{E5. Đóng cửa.}} \\
\textit{238} & & \texttt{JAZ} & \texttt{*+3} & \text{Có phải }\texttt{D1} = 0\text{?} \\
\textit{239} & & \texttt{ENTA} & \texttt{40} & \text{Nếu không, vẫn còn người đang bước vào hoặc ra.} \\
\textit{240} & & \texttt{JMP} & \texttt{E5A} & \text{Chờ 40 đơn vị, lặp lại E5.} \\
\textit{241} & & \texttt{STZ} & \texttt{D3} & \text{Nếu }\texttt{D1} = 0\text{, đặt }\texttt{D3} \leftarrow 0. \\
\textit{242} & & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{243} & & \texttt{ENTA} & \texttt{20} & \\
\textit{244} & & \texttt{JMP} & \texttt{HOLDC} & \text{Chờ 20 đơn vị, sau đó chuyển tới E6.} \\
\textit{245} & \texttt{E6} & \texttt{J5N} & \texttt{*+2} & \underline{\text{E6. Chuẩn bị di chuyển.}} \\
\textit{246} & & \texttt{STZ} & \texttt{CALL,4(1:3)} & \text{Nếu }\texttt{STATE} \ne \texttt{GOINGDOWN}\text{, }\texttt{CALLUP}\text{ và }\texttt{CALLCAR} \\
\textit{247} & & \texttt{J5P} & \texttt{*+2} & \quad\text{ở tầng này được đặt lại về không.} \\
\textit{248} & & \texttt{STZ} & \texttt{CALL,4(3:5)} & \text{Nếu }\ne \texttt{GOINGUP}\text{, đặt lại }\texttt{CALLCAR}\text{ và }\texttt{CALLDOWN}. \\
\textit{249} & & \texttt{J5Z} & \texttt{DECISION} & \text{Thực hiện chương trình con }\texttt{DECISION}. \\
\textit{250} & \texttt{E6B} & \texttt{J5Z} & \texttt{E1A} & \text{Nếu }\texttt{STATE} = \texttt{NEUTRAL}\text{, chuyển tới E1 và chờ.} \\
\textit{251} & & \texttt{LDA} & \texttt{D2} & \\
\textit{252} & & \texttt{JAZ} & \texttt{*+4} & \\
\textit{253} & & \texttt{ENT6} & \texttt{ELEV3} & \text{Ngược lại, nếu }\texttt{D2} \ne 0\text{,} \\
\textit{254} & & \texttt{JMP} & \texttt{DELETEW} & \quad\text{hủy hoạt động E9} \\
\textit{255} & & \texttt{STZ} & \texttt{ELEV3} & \quad\text{(xem dòng 202).} \\
\textit{256} & & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{257} & & \texttt{ENTA} & \texttt{15} & \text{Chờ 15 đơn vị thời gian.} \\
\textit{258} & & \texttt{J5N} & \texttt{E8A} & \text{Nếu }\texttt{STATE} = \texttt{GOINGDOWN}\text{, chuyển tới E8.} \\
\textit{259} & \texttt{E7A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{260} & \texttt{E7} & \texttt{INC4} & \texttt{1} & \underline{\text{E7. Đi lên một tầng.}} \\
\textit{261} & & \texttt{ENTA} & \texttt{51} & \\
\textit{262} & & \texttt{JMP} & \texttt{HOLDC} & \text{Chờ 51 đơn vị.} \\
\textit{263} & & \texttt{LDA} & \texttt{CALL,4(1:3)} & \text{Có phải }\texttt{CALLCAR[FLOOR]}\text{ hoặc }\texttt{CALLUP[FLOOR]} \ne 0\text{?} \\
\textit{264} & & \texttt{JAP} & \texttt{1F} & \\
\textit{265} & & \texttt{ENT1} & \texttt{-2,4} & \text{Nếu không,} \\
\textit{266} & & \texttt{J1Z} & \texttt{2F} & \quad\text{có phải }\texttt{FLOOR} = 2\text{?} \\
\textit{267} & & \texttt{LDA} & \texttt{CALL,4(5:5)} & \text{Nếu không, có phải }\texttt{CALLDOWN[FLOOR]} \ne 0\text{?} \\
\textit{268} & & \texttt{JAZ} & \texttt{E7} & \text{Nếu không, lặp lại bước E7.} \\
\textit{269} & \texttt{2H} & \texttt{LDA} & \texttt{CALL+1,4} & \\
\textit{270} & & \texttt{ADD} & \texttt{CALL+2,4} & \\
\textit{271} & & \texttt{ADD} & \texttt{CALL+3,4} & \\
\textit{272} & & \texttt{ADD} & \texttt{CALL+4,4} & \\
\textit{273} & & \texttt{JANZ} & \texttt{E7} & \text{Có lệnh gọi nào cho các tầng cao hơn không?} \\
\textit{274} & \texttt{1H} & \texttt{ENTA} & \texttt{14} & \text{Đã đến lúc dừng thang máy.} \\
\textit{275} & & \texttt{JMP} & \texttt{E2A} & \text{Chờ 14 đơn vị và chuyển tới E2.} \\
\textit{276} & \texttt{E8A} & \texttt{JMP} & \texttt{HOLDC} & \\
\vdots & & & & \text{(Xem bài tập 8.)} \\
\textit{292} & & \texttt{JMP} & \texttt{E2A} & \\
\textit{293} & \texttt{E9} & \texttt{STZ} & \texttt{0,6} & \underline{\text{E9. Đặt chỉ báo bất động.}}\text{ (Xem dòng 202.)} \\
\textit{294} & & \texttt{STZ} & \texttt{D2} & \texttt{D2} \leftarrow 0. \\
\textit{295} & & \texttt{JMP} & \texttt{DECISION} & \text{Thực hiện chương trình con }\texttt{DECISION}. \\
\textit{296} & & \texttt{JMP} & \texttt{CYCLE} & \text{Quay lại mô phỏng các sự kiện khác.}\quad\blacksquare
\end{array}
$$

<!-- [Vol. 1 | Book Page 296 | PDF Page 312] -->

Ở đây chúng ta sẽ không xét chương trình con `DECISION` (xem bài tập 9), cũng như chương trình con `VALUES` được dùng để xác định các nhu cầu đối với thang máy. Ở ngay cuối chương trình là đoạn mã

$$
\begin{array}{llll}
\texttt{BEGIN} & \texttt{ENT4} & \texttt{2} & \text{Bắt đầu với }\texttt{FLOOR} = 2 \\
& \texttt{ENT5} & \texttt{0} & \quad\text{và }\texttt{STATE} = \texttt{NEUTRAL}. \\
& \texttt{JMP} & \texttt{CYCLE} & \text{Bắt đầu mô phỏng.} \\
\texttt{POOLMAX} & \texttt{CON} & \texttt{POOL} & \\
\texttt{POOL} & \texttt{END} & \texttt{BEGIN} & \text{Kho lưu trữ nằm tiếp sau các hằng nguyên bản và bộ nhớ tạm.}\quad\blacksquare
\end{array}
$$

Chương trình trên thực hiện rất tốt việc mô phỏng hệ thống thang máy qua từng bước vận hành. Nhưng việc chạy chương trình này sẽ chẳng có ích gì, bởi vì không hề có đầu ra! Thực tế, tác giả đã thêm vào một chương trình con `PRINT` được gọi tại hầu hết các bước then chốt trong chương trình trên, và chương trình con này đã được dùng để lập nên Bảng 1; các chi tiết đã được lược bỏ, vì chúng rất đơn giản nhưng lại chỉ làm rối mã nguồn.

Nhiều ngôn ngữ lập trình đã được thiết kế nhằm giúp cho việc đặc tả các hành động trong một mô phỏng rời rạc trở nên khá dễ dàng, và sử dụng một trình biên dịch để dịch các đặc tả đó sang ngôn ngữ máy. Tất nhiên, hợp ngữ đã được sử dụng trong mục này, vì ở đây chúng ta đang quan tâm đến các kỹ thuật cơ bản của việc thao tác trên danh sách liên kết, và chúng ta muốn thấy tận mắt chi tiết về cách thức mà các mô phỏng rời rạc có thể thực sự được thực hiện bởi một chiếc máy tính vốn chỉ có khả năng suy nghĩ đơn luồng (one-track mind). Kỹ thuật sử dụng một danh sách `WAIT` hay lịch trình (agenda) để điều khiển trình tự thực hiện của các đồng thường trình, như chúng ta đã làm trong mục này, được gọi là *xử lý tựa song song* (quasi-parallel processing).

Rất khó để đưa ra một phân tích chính xác về thời gian chạy của một chương trình dài như vậy, bởi những tương tác phức tạp có liên quan; nhưng các chương trình lớn thường dành phần lớn thời gian của chúng trong những thường trình tương đối ngắn để làm những việc tương đối đơn giản. Do đó, ta thường có thể có được một chỉ báo tốt về hiệu năng tổng thể bằng cách sử dụng một thường trình vết (trace routine) đặc biệt gọi là *bộ đo vết hiệu năng* (profiler), vốn thực thi chương trình và ghi lại tần suất thực hiện của từng lệnh. Công cụ này giúp nhận diện các “điểm nghẽn cổ chai” (bottlenecks), tức là những nơi cần được dành sự chú ý đặc biệt. [Xem bài tập 1.4.3.2–7. Xem thêm *Software Practice & Experience* **1** (1971), 105–133, để biết các ví dụ về những nghiên cứu như vậy trên các chương trình FORTRAN được chọn ngẫu nhiên tìm thấy trong các sọt rác tại Trung tâm Máy tính Stanford.] Tác giả đã thực hiện một thí nghiệm như vậy với chương trình thang máy ở trên, cho nó chạy trong 10000 đơn vị thời gian thang máy mô phỏng; 26 người dùng đã bước vào hệ thống mô phỏng. Các lệnh trong vòng lặp `SORTIN`, dòng 073–075, được thực thi thường xuyên nhất, vượt xa các lệnh khác với 1432 lần, trong khi bản thân chương trình con `SORTIN` được gọi 437 lần. Thường trình `CYCLE` được thực hiện 407 lần; vì vậy ta có thể tăng thêm một chút tốc độ bằng cách không gọi chương trình con `DELETEW` tại dòng 095: Bốn dòng lệnh của chương trình con đó có thể được viết trải phẳng trực tiếp (để tiết kiệm $4u$ mỗi lần `CYCLE` được sử dụng). Bộ đo vết hiệu năng cũng cho thấy rằng chương trình con `DECISION` chỉ được gọi 32 lần và vòng lặp trong E4 (dòng 216–218) chỉ được thực thi 142 lần.

Hy vọng rằng một số độc giả sẽ học hỏi được nhiều điều về mô phỏng từ ví dụ trên cũng giống như những gì tác giả đã học được về thang máy trong quá trình chuẩn bị ví dụ này.

<!-- [Vol. 1 | Book Page 297 | PDF Page 313] -->

### BÀI TẬP

**1.** $[21]$ Hãy đưa ra các đặc tả cho việc chèn và xóa thông tin ở đầu bên trái của một danh sách liên kết kép được biểu diễn như trong (1). (Cùng với các phép toán đối ngẫu ở đầu bên phải, vốn thu được nhờ tính đối xứng, ta sẽ có đầy đủ mọi tác vụ của một hàng đợi hai đầu tổng quát.)

► **2.** $[22]$ Hãy giải thích tại sao một danh sách liên kết đơn không thể cho phép vận hành hiệu quả như một hàng đợi hai đầu tổng quát; việc xóa các phần tử chỉ có thể được thực hiện hiệu quả ở một đầu duy nhất của danh sách liên kết đơn.

► **3.** $[22]$ Hệ thống thang máy được mô tả trong bài sử dụng ba biến gọi thang, `CALLUP`, `CALLCAR`, và `CALLDOWN`, cho mỗi tầng, đại diện cho các nút bấm đã được nhấn bởi những người dùng trong hệ thống. Có thể hình dung rằng thang máy thực sự chỉ cần một hoặc hai biến nhị phân cho các nút gọi ở mỗi tầng, thay vì ba. Hãy giải thích làm thế nào một người thử nghiệm có thể nhấn các nút theo một trình tự nhất định với hệ thống thang máy này để *chứng minh* rằng có ba biến nhị phân độc lập cho mỗi tầng (ngoại trừ tầng trên cùng và tầng dưới cùng).

**4.** $[24]$ Hoạt động E9 trong đồng thường trình thang máy thường bị hủy bởi bước E6; và ngay cả khi chưa bị hủy, nó cũng không làm được gì nhiều. Hãy giải thích trong những hoàn cảnh nào thì thang máy sẽ hành xử khác đi nếu hoạt động E9 bị xóa bỏ khỏi hệ thống. Chẳng hạn, liệu đôi khi nó có ghé thăm các tầng theo một thứ tự khác hay không?

**5.** $[20]$ Trong Bảng 1, người dùng 10 đã đến tầng 0 vào thời điểm 1048. Hãy chứng tỏ rằng nếu người dùng 10 đến tầng 2 thay vì tầng 0, thì thang máy sẽ đi *lên* sau khi đón các hành khách ở tầng 1, thay vì đi xuống, bất chấp thực tế là người dùng 8 muốn đi xuống tầng 0.

**6.** $[23]$ Trong khoảng thời gian 1183–1233 ở Bảng 1, cả ba người dùng 7, 8 và 9 đều bước vào thang máy ở tầng 1; sau đó thang máy đi xuống tầng 0 và chỉ có người dùng 8 bước ra. Tiếp theo, thang máy lại dừng một lần nữa ở tầng 1, có lẽ là để đón hai người dùng 7 và 9 vốn đã ở sẵn trên thang máy; thực tế không có ai ở tầng 1 đang chờ bước vào cả. (Tình huống này xảy ra không hiếm tại Caltech; nếu bạn bước vào thang máy đang đi ngược chiều mong muốn, bạn phải chờ thêm một lần dừng phụ khi đi ngang qua lại tầng xuất phát ban đầu của mình.) Trong nhiều hệ thống thang máy, người dùng 7 và 9 sẽ không bước lên thang máy vào thời điểm 1183, bởi vì đèn báo bên ngoài thang máy sẽ cho thấy rằng nó đang đi xuống chứ không phải đi lên; những người dùng đó sẽ chờ cho đến khi thang máy quay trở lên và dừng lại đón họ. Trên hệ thống được mô tả, không có những đèn báo như vậy và không thể biết được thang máy sắp đi theo chiều nào cho đến khi bạn đã bước vào bên trong nó; do đó Bảng 1 phản ánh đúng tình huống thực tế.

Cần phải thực hiện những thay đổi gì đối với các đồng thường trình U và E nếu ta muốn mô phỏng cùng hệ thống thang máy đó, nhưng có trang bị đèn chỉ báo, sao cho mọi người không bước vào thang máy khi trạng thái của nó ngược với hướng đi mong muốn của họ?

**7.** $[25]$ Mặc dù lỗi (bugs) trong chương trình thường gây bối rối cho lập trình viên, nhưng nếu muốn học hỏi từ những sai lầm của mình, chúng ta nên ghi chép lại chúng và kể cho người khác nghe thay vì quên chúng đi. Lỗi sau đây (trong số những lỗi khác) đã bị tác giả mắc phải khi ông viết chương trình trong mục này lần đầu tiên: Dòng 154 đã viết “`JANZ CYCLE`” thay vì “`JANZ U4A`”. Lý lẽ lúc đó là nếu quả thực thang máy đã đến tầng của người dùng này, thì không cần phải thực hiện hoạt động “bỏ cuộc” U4 nữa, vì vậy ta có thể đơn giản chuyển tới `CYCLE` và tiếp tục mô phỏng các hoạt động khác. Lỗi đó nằm ở đâu?

**8.** $[21]$ Hãy viết đoạn mã cho bước E8, dòng 277–292, vốn đã được lược bỏ khỏi chương trình trong bài.

<!-- [Vol. 1 | Book Page 298 | PDF Page 314] -->

**9.** $[23]$ Hãy viết đoạn mã cho chương trình con `DECISION`, vốn đã được lược bỏ khỏi chương trình trong bài.

**10.** $[40]$ Có lẽ đáng chú ý là mặc dù tác giả đã sử dụng hệ thống thang máy này trong nhiều năm và tưởng rằng mình hiểu rất rõ về nó, nhưng mãi cho đến khi bắt tay vào viết mục này, ông mới nhận ra rằng có khá nhiều sự thật về hệ thống chọn hướng của thang máy mà ông chưa hề biết. Ông đã quay lại thử nghiệm với chiếc thang máy sáu lần riêng biệt, mỗi lần đều tin rằng cuối cùng mình đã đạt được sự thấu hiểu trọn vẹn về *phương thức hoạt động* (*modus operandi*) của nó. (Giờ đây ông ngại đi chiếc thang máy đó vì sợ rằng một khía cạnh mới nào đó trong hoạt động của nó sẽ xuất hiện, mâu thuẫn với các thuật toán đã đưa ra.) Chúng ta thường không nhận ra mình biết ít đến mức nào về một thứ cho đến khi chúng ta cố gắng mô phỏng nó trên máy tính.

Hãy thử đặc tả các hành động của một chiếc thang máy nào đó mà bạn quen thuộc. Hãy kiểm tra thuật toán bằng các thí nghiệm với chính chiếc thang máy đó (việc nhìn vào mạch điện của nó là không công bằng!); sau đó hãy thiết kế một bộ mô phỏng rời rạc cho hệ thống và chạy nó trên máy tính.

► **11.** $[21]$ (*Bộ nhớ cập nhật thưa.*) Bài toán sau đây thường phát sinh trong các mô phỏng *đồng bộ*: Hệ thống có $n$ biến $\texttt{V[1]}, \dots, \texttt{V[}n\texttt{]}$, và tại mỗi bước mô phỏng, các giá trị mới cho một số biến trong đó được tính toán từ các giá trị cũ. Các phép tính này được giả thiết là thực hiện “đồng thời” theo nghĩa là các biến không chuyển sang giá trị mới cho đến sau khi mọi phép gán đã được thực hiện xong. Như vậy, hai câu lệnh

$$
\texttt{V[1]} \leftarrow \texttt{V[2]} \qquad \text{và} \qquad \texttt{V[2]} \leftarrow \texttt{V[1]}
$$

xuất hiện tại cùng một thời điểm mô phỏng sẽ hoán đổi giá trị của $\texttt{V[1]}$ và $\texttt{V[2]}$; điều này khác hẳn với những gì sẽ xảy ra trong một phép tính tuần tự.

Tất nhiên, tác vụ mong muốn có thể được mô phỏng bằng cách duy trì một bảng phụ $\texttt{NEWV[1]}, \dots, \texttt{NEWV[}n\texttt{]}$. Trước mỗi bước mô phỏng, ta có thể đặt $\texttt{NEWV[}k\texttt{]} \leftarrow \texttt{V[}k\texttt{]}$ với $1 \le k \le n$, sau đó ghi nhận mọi thay đổi của $\texttt{V[}k\texttt{]}$ vào $\texttt{NEWV[}k\texttt{]}$, và cuối cùng, sau bước đó ta có thể đặt $\texttt{V[}k\texttt{]} \leftarrow \texttt{NEWV[}k\texttt{]}$, $1 \le k \le n$. Nhưng cách tiếp cận “vét cạn” (brute force) này không hoàn toàn thỏa đáng, vì những lý do sau: (1) Thường thì $n$ rất lớn, nhưng số lượng biến bị thay đổi trên mỗi bước lại khá nhỏ. (2) Các biến thường không được sắp xếp trong một bảng gọn đẹp $\texttt{V[1]}, \dots, \texttt{V[}n\texttt{]}$, mà nằm rải rác khắp bộ nhớ một cách khá hỗn độn. (3) Phương pháp này không phát hiện được tình huống (thường là một lỗi trong mô hình) khi một biến được gán hai giá trị trong cùng một bước mô phỏng.

Giả sử rằng số lượng biến bị thay đổi trên mỗi bước là khá nhỏ, hãy thiết kế một thuật toán hiệu quả để mô phỏng các tác vụ mong muốn, sử dụng hai bảng phụ $\texttt{NEWV[}k\texttt{]}$ và $\texttt{LINK[}k\texttt{]}$, $1 \le k \le n$. Nếu có thể, thuật toán của bạn cần dừng báo lỗi nếu cùng một biến lại được gán hai giá trị khác nhau trong cùng một bước.

► **12.** $[22]$ Tại sao việc sử dụng danh sách liên kết kép thay vì danh sách liên kết đơn hoặc danh sách tuần tự trong chương trình mô phỏng của mục này lại là một ý tưởng hay?
