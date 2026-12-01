<!-- [Vol. 3 | Book Page 317 | PDF Page 328] -->

## \*5.4.6. Các Cân Nhắc Thực Tế cho Việc Trộn Băng

Bây giờ chúng ta đi vào những chi tiết thực tế cốt lõi: Chúng ta đã thảo luận các họ mẫu trộn khác nhau, nên đã đến lúc xem xét cách chúng thực sự được áp dụng cho các cấu hình thực tế của máy tính và băng từ, cũng như so sánh chúng theo một cách có ý nghĩa. Nghiên cứu của chúng ta về sắp xếp nội (internal sorting) đã chỉ ra rằng chúng ta không thể đánh giá thỏa đáng hiệu năng của một phương pháp sắp xếp chỉ bằng cách đếm số lượng phép so sánh mà nó thực hiện; tương tự như vậy, chúng ta không thể đánh giá đúng đắn một phương pháp sắp xếp ngoại (external sorting) chỉ bằng việc biết số lượng lượt quét mà nó thực hiện qua dữ liệu.

<!-- [Vol. 3 | Book Page 318 | PDF Page 329] -->

Trong mục này chúng ta sẽ thảo luận các đặc tính của những thiết bị băng điển hình, và cách chúng ảnh hưởng đến việc phân phối khởi đầu cùng việc trộn. Đặc biệt, chúng ta sẽ nghiên cứu một số lược đồ cấp phát bộ đệm (buffer allocation), và những tác động tương ứng lên thời gian chạy. Chúng ta cũng sẽ xem xét ngắn gọn việc xây dựng các chương trình *sinh bộ sắp xếp* (sort generator).

**Băng từ hoạt động như thế nào.** Các nhà sản xuất khác nhau đã cung cấp các thiết bị băng với những đặc tính biến thiên rất rộng. Để thuận tiện, chúng ta sẽ định nghĩa một thiết bị băng giả định `MIXT`, khá điển hình cho các trang thiết bị được sản xuất vào thời điểm cuốn sách này được viết lần đầu. `MIXT` đọc và ghi 800 ký tự trên mỗi inch băng, với tốc độ 75 inch mỗi giây. Điều này có nghĩa là cứ mỗi $\frac{1}{60}\text{ ms}$, hay $16\frac{2}{3}$ micrô giây, lại có một ký tự được đọc hoặc ghi, khi băng đang hoạt động. Các thiết bị băng thực tế có mặt vào năm 1970 có mật độ nằm trong khoảng từ 200 đến 1600 ký tự trên mỗi inch, và tốc độ băng nằm trong khoảng từ $37\frac{1}{2}$ đến 150 inch mỗi giây, nên tốc độ hiệu dụng của chúng biến thiên từ $1/8$ đến gấp $4$ lần tốc độ của `MIXT`.

Tất nhiên, chúng ta đã nhận xét ở gần đầu Mục 5.4 rằng băng từ nói chung ngày nay gần như đã lỗi thời. Thế nhưng rất nhiều bài học đã được rút ra trong suốt nhiều thập kỷ khi sắp xếp trên băng đóng vai trò trọng yếu, và những bài học đó ngày nay vẫn còn nguyên giá trị. Do đó mối quan tâm chính của chúng ta ở đây không phải là thu lấy những câu trả lời cụ thể; mà là học cách kết hợp lý thuyết và thực hành theo một cách hợp lý. Phương pháp luận quan trọng hơn rất nhiều so với hiện tượng luận, bởi vì các nguyên lý giải quyết vấn đề vẫn luôn hữu ích bất chấp những thay đổi về công nghệ. Độc giả sẽ thu nhận được nhiều lợi ích nhất từ tài liệu này bằng cách tạm thời đặt mình vào tâm thế của những năm 1970. *Vì vậy chúng ta hãy giả vờ rằng chúng ta vẫn đang sống trong kỷ nguyên đã qua đó.*

Một trong những cân nhắc quan trọng cần ghi nhớ, khi chúng ta đứng trên góc nhìn của những ngày đầu đó, là thực tế rằng mỗi cuộn băng riêng lẻ đều có một dung lượng giới hạn nghiêm ngặt. Mỗi cuộn (reel) chứa tối đa 2400 bộ (feet) băng hoặc ít hơn; do đó chỉ có chỗ cho tối đa khoảng 23.000.000 ký tự trên mỗi cuộn băng `MIXT`, và mất khoảng $23000000 / 3600000 \approx 6.4$ phút để đọc hết toàn bộ chúng. Nếu cần phải sắp xếp các tệp lớn hơn, nhìn chung tốt nhất là sắp xếp từng cuộn băng đầy một, rồi sau đó trộn các cuộn băng đã được sắp xếp riêng rẽ lại với nhau, nhằm tránh việc phải thao tác tháo lắp băng quá mức. Điều này có nghĩa là số lượng các mạch khởi đầu, $S$, thực sự hiện diện trong các mẫu trộn mà chúng ta đang nghiên cứu không bao giờ cực kỳ lớn. Chúng ta sẽ không bao giờ bắt gặp $S > 5000$, ngay cả với một bộ nhớ trong rất nhỏ chỉ tạo ra các mạch khởi đầu dài 5000 ký tự. Hệ quả là các công thức đưa ra hiệu năng tiệm cận của các thuật toán khi $S \to \infty$ chủ yếu chỉ mang ý nghĩa học thuật.

Dữ liệu xuất hiện trên băng theo từng *khối* (blocks — Hình 79), và mỗi lệnh đọc/ghi truyền đi một khối duy nhất. Các khối trên băng thường được gọi là "bản ghi" (records), nhưng chúng ta sẽ tránh thuật ngữ đó bởi vì nó xung đột với thực tế là chúng ta đang sắp xếp một tệp gồm các "bản ghi" theo một nghĩa khác. Sự phân biệt như vậy là không cần thiết trong nhiều chương trình sắp xếp thời kỳ đầu được viết trong những năm 1950, bởi vì chỉ có một bản ghi được ghi trong mỗi khối; nhưng chúng ta sẽ thấy rằng thường rất có lợi khi gom khá nhiều bản ghi vào trong mỗi khối trên băng.

Một *khoảng trống liên khối* (interblock gap), dài 480 vị trí ký tự, xuất hiện giữa các khối liền kề nhau, nhằm cho phép băng dừng lại và khởi động giữa các lệnh đọc hoặc ghi riêng lẻ. Tác động của các khoảng trống liên khối là làm giảm số lượng

<!-- [Vol. 3 | Book Page 319 | PDF Page 330] -->

![Hình 79. Băng từ với các khối có kích thước biến đổi.](../../assets/vol3/fig_5_4_6_79.png)

**Hình 79.** Băng từ với các khối có kích thước biến đổi.

ký tự trên mỗi cuộn băng, tùy thuộc vào số lượng ký tự trên mỗi khối (xem Hình 80); và số lượng ký tự trung bình được truyền đi mỗi giây cũng giảm xuống theo cùng một cách như vậy, bởi vì băng di chuyển với tốc độ khá ổn định.

![Hình 80. Số lượng ký tự trên mỗi cuộn băng MIXT, như một hàm theo kích thước khối.](../../assets/vol3/fig_5_4_6_80.png)

**Hình 80.** Số lượng ký tự trên mỗi cuộn băng `MIXT`, như một hàm theo kích thước khối.

Nhiều máy tính kiểu cũ có kích thước khối cố định khá nhỏ; thiết kế của chúng được phản ánh trong máy tính `MIX` như đã định nghĩa ở Chương 1, vốn luôn đọc và ghi các khối 100 từ máy. Nhưng quy ước của `MIX` tương ứng với khoảng 500 ký tự trên mỗi khối, và 480 ký tự trên mỗi khoảng trống, do đó gần một nửa cuộn băng bị lãng phí! Vì vậy hầu hết các máy tính của những năm 1970 đều cho phép kích thước khối có thể biến đổi; chúng ta sẽ thảo luận việc lựa chọn các kích thước khối thích hợp ở bên dưới.

Vào cuối một thao tác đọc hoặc ghi, thiết bị băng "trôi theo đà" (coasts) ở tốc độ tối đa qua khoảng 66 ký tự đầu tiên của khoảng trống. Nếu thao tác kế tiếp trên cùng băng đó được khởi phát trong khoảng thời gian này, chuyển động của băng sẽ tiếp tục mà không bị gián đoạn. Nhưng nếu thao tác kế tiếp không đến đủ sớm, băng sẽ dừng lại và nó cũng sẽ đòi hỏi một khoảng thời gian để tăng tốc lên tốc độ tối đa ở thao tác kế tiếp. Tổng thời gian trễ dừng/khởi động (stop/start time delay) kết hợp là $5\text{ ms}$, $2$ cho việc dừng và $3$ cho việc khởi động (xem Hình 81). Như vậy nếu chúng ta vừa lỡ mất cơ hội đọc liên tục ở tốc độ tối đa, tác động lên thời gian chạy về cơ bản sẽ giống hệt như thể có 780 ký tự thay vì 480 ký tự trong khoảng trống liên khối.

Bây giờ chúng ta hãy xét thao tác *tua lại* (rewinding). Thật không may, thời gian chính xác cần thiết để tua lại qua một số lượng $n$ ký tự cho trước không dễ đặc trưng hóa. Trên một số máy có chế độ tua lại tốc độ cao chỉ áp dụng khi $n$ lớn hơn khoảng 5 triệu; đối với các giá trị nhỏ hơn của $n$, việc tua lại diễn ra ở

<!-- [Vol. 3 | Book Page 320 | PDF Page 331] -->

![Hình 81. Cách tính thời gian trễ dừng/khởi động. (Thời gian này được cộng thêm vào thời gian dùng để đọc hoặc ghi các khối và các khoảng trống.)](../../assets/vol3/fig_5_4_6_81.png)

**Hình 81.** Cách tính thời gian trễ dừng/khởi động. (Thời gian này được cộng thêm vào thời gian dùng để đọc hoặc ghi các khối và các khoảng trống.)

tốc độ đọc/ghi bình thường. Trên các máy khác, một động cơ đặc biệt được dùng để điều khiển tất cả các thao tác tua lại; nó tăng tốc dần dần cuộn băng lên tới một số vòng quay mỗi phút nhất định, sau đó hãm phanh lại khi đến lúc cần dừng, và tốc độ băng thực tế biến thiên tùy theo độ đầy của cuộn băng. Để đơn giản, chúng ta sẽ giả sử rằng `MIXT` đòi hỏi $\max(30, n/150)\text{ ms}$ để tua lại qua $n$ vị trí ký tự (tính cả các khoảng trống), tức là mất khoảng hai phần năm thời gian so với lúc ghi chúng. Đây là một xấp xỉ khá tốt cho hành vi của nhiều thiết bị băng thực tế, nơi tỷ số giữa thời gian đọc/ghi và thời gian tua lại nhìn chung nằm giữa $2$ và $3$, nhưng nó chưa mô hình hóa thỏa đáng tác động của việc kết hợp tua lại tốc độ thấp và tốc độ cao vốn hiện diện trên nhiều máy tính khác. (Xem Hình 82.)

Việc nạp băng ban đầu và/hoặc tua lại sẽ định vị băng tại "điểm nạp" (load point), và cần thêm $110\text{ ms}$ cho bất kỳ thao tác đọc hoặc ghi nào được khởi phát từ điểm nạp. Khi băng không nằm ở điểm nạp, nó có thể được đọc ngược; cần cộng thêm $32\text{ ms}$ vào thời gian của bất kỳ thao tác ngược nào diễn ra ngay sau một thao tác thuận hoặc bất kỳ thao tác thuận nào diễn ra ngay sau một thao tác ngược.

![Hình 82. Thời gian chạy xấp xỉ cho hai kỹ thuật tua lại thường được sử dụng.](../../assets/vol3/fig_5_4_6_82.png)

**Hình 82.** Thời gian chạy xấp xỉ cho hai kỹ thuật tua lại thường được sử dụng.

<!-- [Vol. 3 | Book Page 321 | PDF Page 332] -->

**Xem xét lại việc trộn.** Bây giờ chúng ta hãy nhìn lại quá trình trộn $P$-đường, với trọng tâm đặt vào các hoạt động nhập và xuất, giả sử rằng có $P + 1$ thiết bị băng đang được sử dụng cho các tệp đầu vào và tệp đầu ra. Mục tiêu của chúng ta là gối chồng (overlap) các thao tác nhập/xuất càng nhiều càng tốt với nhau và với các tính toán của chương trình, sao cho tổng thời gian trộn được cực tiểu hóa.

Rất bổ ích khi xem xét trường hợp đặc biệt sau đây, trong đó những hạn chế nghiêm ngặt được áp đặt lên mức độ đồng thời có thể có. Giả sử rằng
- **a)** có tối đa một băng được ghi tại bất kỳ thời điểm nào;
- **b)** có tối đa một băng được đọc tại bất kỳ thời điểm nào;
- **c)** việc đọc, ghi, và tính toán chỉ có thể diễn ra đồng thời khi cả hai thao tác đọc và ghi được khởi phát đồng thời cùng một lúc.

Hóa ra là một hệ thống gồm $2P$ bộ đệm đầu vào và $2$ bộ đệm đầu ra là đủ để giữ cho băng luôn chuyển động ở tốc độ về cơ bản là tối đa của nó, ngay cả khi ba hạn chế này bị áp đặt, trừ phi máy tính chậm một cách bất thường. Lưu ý rằng điều kiện (a) thực sự không phải là một hạn chế, bởi vì chỉ có duy nhất một băng đầu ra. Hơn nữa lượng dữ liệu đầu vào đúng bằng lượng dữ liệu đầu ra, nên xét trung bình chỉ có một băng được đọc tại bất kỳ thời điểm cho trước nào; nếu điều kiện (b) không được thỏa mãn, nhất thiết sẽ có những khoảng thời gian mà không có hoạt động nhập nào diễn ra cả. Như vậy chúng ta có thể cực tiểu hóa thời gian trộn nếu chúng ta luôn giữ cho băng đầu ra bận rộn.

Một kỹ thuật quan trọng gọi là *dự báo* (forecasting) dẫn đến hiệu quả mong muốn. Trong khi chúng ta đang thực hiện một phép trộn $P$-đường, chúng ta nhìn chung có $P$ *bộ đệm đầu vào hiện hành* (current input buffers), đang được sử dụng làm nguồn cung cấp dữ liệu; một số bộ đệm trong đó đầy hơn những bộ đệm khác, tùy thuộc vào việc có bao nhiêu phần dữ liệu của chúng đã được quét qua. Nếu tất cả chúng đều trở nên rỗng vào khoảng cùng một thời điểm, chúng ta sẽ cần phải thực hiện rất nhiều việc đọc trước khi có thể tiếp tục đi xa hơn, trừ phi chúng ta đã lường trước tình huống này từ sớm. May thay, luôn có thể nhận biết được bộ đệm nào sẽ cạn trước tiên, chỉ đơn giản bằng cách nhìn vào bản ghi *cuối cùng* trong mỗi bộ đệm. Bộ đệm nào có bản ghi cuối cùng mang khóa nhỏ nhất sẽ luôn là bộ đệm đầu tiên bị cạn, bất kể giá trị của bất kỳ khóa nào khác; vì vậy chúng ta luôn biết tệp nào cần được chọn làm nguồn cho lệnh nhập kế tiếp của mình. Thuật toán sau đây trình bày chi tiết nguyên lý này.

**Thuật toán F** (*Dự báo với các bộ đệm nổi — Forecasting with floating buffers*). Thuật toán này điều khiển hoạt động đệm trong suốt một phép trộn $P$-đường của các tệp đầu vào dài, với $P \ge 2$. Giả sử rằng các băng và tệp đầu vào được đánh số $1, 2, \dots, P$. Thuật toán sử dụng $2P$ bộ đệm đầu vào $\text{I}[1], \dots, \text{I}[2P]$; hai bộ đệm đầu ra $\text{O}[0]$ và $\text{O}[1]$; cùng các bảng phụ sau đây:

- $\text{A}[j]$, $1 \le j \le 2P$: bằng $0$ nếu $\text{I}[j]$ đang khả dụng để nhận đầu vào, bằng $1$ trong trường hợp ngược lại.
- $\text{B}[i]$, $1 \le i \le P$: Chỉ số của bộ đệm đang giữ khối cuối cùng được đọc tính đến thời điểm hiện tại từ tệp $i$.
- $\text{C}[i]$, $1 \le i \le P$: Chỉ số của bộ đệm hiện đang được sử dụng cho đầu vào từ tệp $i$.
- $\text{L}[i]$, $1 \le i \le P$: Khóa cuối cùng được đọc tính đến thời điểm hiện tại từ tệp $i$.
- $\text{S}[j]$, $1 \le j \le 2P$: Chỉ số của bộ đệm sẽ được sử dụng khi $\text{I}[j]$ trở nên rỗng.

Thuật toán được mô tả ở đây không tự kết thúc; một cách thích hợp để tắt nó đi sẽ được thảo luận ở bên dưới.

<!-- [Vol. 3 | Book Page 322 | PDF Page 333] -->

![Hình 83. Dự báo với các bộ đệm nổi.](../../assets/vol3/fig_5_4_6_83.png)

**Hình 83.** Dự báo với các bộ đệm nổi.

- **F1.** [Khởi tạo.] Đọc khối đầu tiên từ băng $i$ vào bộ đệm $\text{I}[i]$, đặt $\text{A}[i] \leftarrow 1$, $\text{A}[P + i] \leftarrow 0$, $\text{B}[i] \leftarrow i$, $\text{C}[i] \leftarrow i$, và đặt $\text{L}[i]$ bằng khóa của bản ghi cuối cùng trong bộ đệm $\text{I}[i]$, với $1 \le i \le P$. Sau đó tìm $m$ sao cho $\text{L}[m] = \min\{\text{L}[1], \dots, \text{L}[P]\}$; rồi đặt $t \leftarrow 0$, $k \leftarrow P + 1$. Bắt đầu đọc từ băng $m$ vào bộ đệm $\text{I}[k]$.
- **F2.** [Trộn.] Trộn các bản ghi từ các bộ đệm $\text{I}[\text{C}[1]], \dots, \text{I}[\text{C}[P]]$ sang $\text{O}[t]$, cho đến khi $\text{O}[t]$ đầy. Nếu trong quá trình này có một bộ đệm đầu vào, chẳng hạn $\text{I}[\text{C}[i]]$, trở nên rỗng mà $\text{O}[t]$ vẫn chưa đầy, đặt $\text{A}[\text{C}[i]] \leftarrow 0$, $\text{C}[i] \leftarrow \text{S}[\text{C}[i]]$, và tiếp tục trộn.
- **F3.** [Hoàn tất I/O.] Chờ cho đến khi thao tác đọc (hoặc đọc/ghi) trước đó hoàn tất. Sau đó đặt $\text{A}[k] \leftarrow 1$, $\text{S}[\text{B}[m]] \leftarrow k$, $\text{B}[m] \leftarrow k$, và đặt $\text{L}[m]$ bằng khóa của bản ghi cuối cùng trong $\text{I}[k]$.
- **F4.** [Dự báo.] Tìm $m$ sao cho $\text{L}[m] = \min\{\text{L}[1], \dots, \text{L}[P]\}$, và tìm $k$ sao cho $\text{A}[k] = 0$.
- **F5.** [Đọc/ghi.] Bắt đầu đọc từ băng $m$ vào bộ đệm $\text{I}[k]$, và ghi từ bộ đệm $\text{O}[t]$ lên băng đầu ra. Sau đó đặt $t \leftarrow 1 - t$ và quay lại F2. $\blacksquare$

Ví dụ trong Hình 84 chỉ ra cách kỹ thuật dự báo hoạt động khi $P = 2$, giả sử rằng mỗi khối trên băng chỉ chứa hai bản ghi. Nội dung của các bộ đệm đầu vào được minh họa mỗi khi chúng ta đi tới đầu bước F2. Thuật toán F về cơ bản hình thành $P$ *hàng đợi các bộ đệm*, với $\text{C}[i]$ trỏ tới đầu và $\text{B}[i]$ trỏ tới cuối của hàng đợi thứ $i$, và với $\text{S}[j]$ trỏ tới phần tử kế tiếp của bộ đệm $\text{I}[j]$; các con trỏ này được hiển thị dưới dạng các mũi tên trong Hình 84. Dòng 1 minh họa trạng thái sau khi khởi tạo: Có một bộ đệm cho mỗi tệp đầu vào, và một khối khác đang được đọc từ Tệp 1 (bởi vì $03 < 05$). Dòng 2 hiển thị trạng thái sau khi khối đầu tiên đã được trộn xong: Chúng ta đang xuất một khối chứa $\begin{array}{|c|} \hline 01\ 02 \\ \hline \end{array}$, và đang nhập khối kế tiếp từ Tệp 2 (bởi vì $05 < 09$). Lưu ý rằng ở dòng 3, ba trong số bốn bộ đệm đầu vào về cơ bản đã được giao cho Tệp 2, bởi vì chúng ta đang đọc từ tệp đó trong khi đã có sẵn một bộ đệm đầy và một bộ đệm đầy một phần trong

<!-- [Vol. 3 | Book Page 323 | PDF Page 334] -->

![Hình 84. Xếp hàng bộ đệm, theo Thuật toán F.](../../assets/vol3/fig_5_4_6_84.png)

**Hình 84.** Xếp hàng bộ đệm, theo Thuật toán F.

hàng đợi của nó. Cách bố trí bộ đệm nổi (floating-buffer) này là một tính năng quan trọng của Thuật toán F, bởi vì chúng ta sẽ không thể tiếp tục ở dòng 4 nếu chúng ta đã chọn Tệp 1 thay vì Tệp 2 để nhập ở dòng 3.

Để chứng minh rằng Thuật toán F là đúng đắn, chúng ta phải chỉ ra hai điều:
- **i)** Luôn có một bộ đệm đầu vào khả dụng (nghĩa là, chúng ta luôn có thể tìm được một chỉ số $k$ trong bước F4).
- **ii)** Nếu một bộ đệm đầu vào bị cạn kiệt trong lúc đang trộn, phần tử kế tiếp của nó đã hiện diện sẵn trong bộ nhớ rồi (nghĩa là, $\text{S}[\text{C}[i]]$ có nghĩa trong bước F2).

Giả sử (i) sai, sao cho tất cả các bộ đệm đều không khả dụng tại một thời điểm nào đó khi chúng ta đi tới bước F4. Mỗi khi chúng ta đi tới bước đó, tổng lượng dữ liệu chưa được xử lý nằm trong tất cả các bộ đệm đúng bằng $P$ lần dung lượng bộ đệm (bufferloads), vừa đủ dữ liệu để lấp đầy $P$ bộ đệm nếu được phân phối lại, bởi vì chúng ta đang nhập và xuất dữ liệu với cùng một tốc độ. Một số bộ đệm chỉ đầy một phần; nhưng có tối đa một bộ đệm cho mỗi tệp là đầy một phần, nên có tối đa $P$ bộ đệm ở trong tình trạng đó. Theo giả thiết, cả $2P$ bộ đệm đều không khả dụng; do đó phải có ít nhất $P$ bộ đệm trong số chúng đang đầy hoàn toàn. Điều này chỉ có thể xảy ra nếu có đúng $P$ bộ đệm đầy và $P$ bộ đệm rỗng, bằng không chúng ta sẽ có quá nhiều dữ liệu. Thế nhưng có tối đa một bộ đệm có thể vừa không khả dụng vừa rỗng tại bất kỳ thời điểm nào; do đó (i) không thể sai.

Giả sử (ii) sai, sao cho chúng ta không còn bản ghi chưa xử lý nào trong bộ nhớ đối với một tệp nào đó, trong khi bộ đệm đầu ra hiện hành vẫn chưa đầy. Theo nguyên lý dự báo, chúng ta không thể có nhiều hơn một khối dữ liệu cho mỗi tệp trong số các tệp còn lại, bởi vì chúng ta không đọc vào một khối cho một tệp trừ phi khối đó sẽ cần dùng đến trước khi các bộ đệm của bất kỳ tệp nào khác bị cạn kiệt. Do đó tổng số lượng các bản ghi chưa xử lý tối đa chỉ bằng $P - 1$ khối; cộng thêm bộ đệm đầu ra chưa đầy vào sẽ dẫn đến tổng lượng dữ liệu trong bộ nhớ ít hơn $P$ lần dung lượng bộ đệm, mâu thuẫn.

<!-- [Vol. 3 | Book Page 324 | PDF Page 335] -->

Lập luận này thiết lập tính đúng đắn của Thuật toán F; đồng thời nó cũng chỉ ra khả năng xảy ra những tình huống bệnh lý mà dưới đó thuật toán chỉ vừa vặn thoát khỏi thảm họa trong gang tấc. Một điểm tinh tế quan trọng mà chúng ta chưa đề cập, liên quan đến khả năng xuất hiện các khóa bằng nhau, được thảo luận trong bài tập 5. Xem thêm bài tập 4, xem xét trường hợp $P = 1$.

Một cách để kết thúc Thuật toán F một cách êm đẹp là đặt $\text{L}[m]$ bằng $\infty$ trong bước F3 nếu khối vừa đọc là khối cuối cùng của một mạch. (Người ta thường biểu thị điểm kết thúc của một mạch theo một cách đặc biệt nào đó.) Sau khi toàn bộ dữ liệu trên tất cả các tệp đã được đọc xong, cuối cùng chúng ta sẽ thấy tất cả các giá trị $L$ đều bằng $\infty$ trong bước F4; khi đó thường có thể bắt đầu đọc các khối đầu tiên của mạch kế tiếp trên mỗi tệp, bắt đầu việc khởi tạo cho pha trộn kế tiếp trong khi $P + 1$ khối cuối cùng đang được xuất ra.

Như vậy chúng ta có thể giữ cho băng đầu ra chạy ở tốc độ về cơ bản là tối đa, mà không cần đọc nhiều hơn một băng tại một thời điểm. Một ngoại lệ cho quy tắc này xảy ra ở bước F1, nơi sẽ rất có lợi nếu đọc nhiều băng cùng một lúc để khởi động mọi thứ vào lúc ban đầu; nhưng bước F1 thường có thể được thu xếp để gối chồng với phần tính toán đứng trước đó.

Ý tưởng nhìn vào bản ghi cuối cùng trong mỗi khối, để dự đoán bộ đệm nào sẽ cạn trước tiên, đã được khám phá vào năm 1953 bởi F. E. Holberton. Kỹ thuật này lần đầu tiên được công bố bởi E. H. Friend [*JACM* **3** (1956), 144–145, 165]. Thuật toán khá phức tạp của ông sử dụng $3P$ bộ đệm đầu vào, với ba bộ đệm dành riêng cho mỗi tệp đầu vào; Thuật toán F cải thiện tình hình bằng cách sử dụng các bộ đệm nổi, cho phép bất kỳ tệp đơn lẻ nào cũng có thể chiếm tới $P + 1$ bộ đệm đầu vào cùng một lúc, nhưng tổng cộng không bao giờ cần quá $2P$ bộ đệm. Một thảo luận về việc trộn với ít hơn $2P$ bộ đệm đầu vào xuất hiện ở cuối mục này. Một số cải tiến thú vị cho Thuật toán F được thảo luận trong Mục 5.4.9.

**Hành vi so sánh của các mẫu trộn.** Bây giờ chúng ta hãy sử dụng những gì đã biết về băng từ và phép trộn để so sánh tính hiệu quả của các mẫu trộn khác nhau mà chúng ta đã nghiên cứu từ Mục 5.4.2 đến Mục 5.4.5. Sẽ rất bổ ích nếu tính toán chi tiết khi áp dụng từng phương pháp cho cùng một tác vụ. Do đó, hãy xét bài toán sắp xếp một tệp mà mỗi bản ghi của nó chứa 100 ký tự, khi có 100.000 vị trí ký tự của bộ nhớ khả dụng để lưu trữ dữ liệu — không tính không gian cần thiết cho chương trình và các biến phụ của nó, hay không gian bị chiếm giữ bởi các liên kết trong một cây chọn. (Hãy nhớ rằng chúng ta đang giả vờ sống trong thời kỳ mà bộ nhớ còn rất nhỏ.) Dữ liệu đầu vào xuất hiện theo thứ tự ngẫu nhiên trên băng, trong các khối gồm 5000 ký tự mỗi khối, và dữ liệu đầu ra cũng phải xuất hiện theo cùng định dạng đó. Có năm băng nháp (scratch tapes) để làm việc, bên cạnh thiết bị chứa băng đầu vào.

Tổng số lượng bản ghi cần sắp xếp là 100.000, nhưng thông tin này không được thuật toán sắp xếp biết trước.

Hình minh họa gấp mở trong Biểu đồ A (Chart A) tóm tắt các hành động diễn ra khi mười lược đồ trộn khác nhau được áp dụng cho bộ dữ liệu này. Cách tốt nhất để quan sát hình minh họa quan trọng này là tưởng tượng rằng bạn đang thực sự theo dõi quá trình sắp xếp diễn ra: Hãy quét chậm rãi từng dòng từ trái sang phải, hình dung rằng bạn có thể thực sự nhìn thấy sáu cuộn băng đang đọc, ghi, tua lại, và/hoặc đọc ngược, như

<!-- [Vol. 3 | Book Page 325 | PDF Page 336] -->

được chỉ ra trên sơ đồ. Trong suốt một phép trộn $P$-đường, các băng đầu vào sẽ chỉ chuyển động với tần suất bằng $1/P$ lần so với băng đầu ra. Khi băng đầu vào ban đầu đã được đọc xong hoàn toàn (và được tua lại "kèm khóa bảo vệ"), Biểu đồ A giả định rằng một nhân viên vận hành máy tính lành nghề sẽ tháo nó ra và thay bằng một băng nháp, chỉ trong vòng 30 giây. Trong các ví dụ 2, 3, và 4, đây là "thời gian đường găng" (critical path time) khi máy tính phải nằm chờ không tải đợi nhân viên vận hành thao tác xong; nhưng trong các ví dụ còn lại, thao tác tháo-lắp băng này được gối chồng với các xử lý khác.

**Ví dụ 1. Trộn cân bằng đọc thuận.** Chúng ta hãy điểm lại các thông số kỹ thuật của bài toán: Các bản ghi dài 100 ký tự, có đủ bộ nhớ trong để chứa 1000 bản ghi cùng một lúc, và mỗi khối trên băng đầu vào chứa 5000 ký tự (50 bản ghi). Tổng cộng có 100.000 bản ghi ($= 10{.}000{.}000$ ký tự $= 2000$ khối).

Chúng ta được tự do lựa chọn kích thước khối cho các tệp trung gian. Một phép trộn cân bằng sáu băng sử dụng phép trộn ba đường, nên kỹ thuật của Thuật toán F đòi hỏi 8 bộ đệm; do đó chúng ta có thể sử dụng các khối chứa $1000/8 = 125$ bản ghi ($= 12500$ ký tự) mỗi khối.

Lượt phân phối khởi đầu có thể tận dụng phép chọn thay thế (Thuật toán 5.4.1R), và để giữ cho các băng chạy trơn tru chúng ta có thể sử dụng hai bộ đệm đầu vào gồm 50 bản ghi mỗi bộ, cộng với hai bộ đệm đầu ra gồm 125 bản ghi mỗi bộ. Điều này chừa lại chỗ cho 650 bản ghi trong cây chọn thay thế. Do đó hầu hết các mạch khởi đầu sẽ dài khoảng 1300 bản ghi (10 hoặc 11 khối); hóa ra là có 78 mạch khởi đầu được tạo ra trong Biểu đồ A, với mạch cuối cùng khá ngắn.

Lượt trộn đầu tiên được hiển thị cho thấy chín mạch được trộn sang băng 4, thay vì luân phiên giữa các băng 4, 5, và 6. Điều này làm cho máy có thể thực hiện công việc hữu ích trong lúc nhân viên vận hành máy tính đang lắp một băng nháp lên thiết bị băng 6; bởi vì tổng số lượng $S$ các mạch đã được biết một khi việc phân phối khởi đầu hoàn tất, thuật toán biết rằng cần trộn $\lceil S / 9 \rceil$ mạch sang băng 4, sau đó $\lceil (S - 3) / 9 \rceil$ mạch sang băng 5, rồi $\lceil (S - 6) / 9 \rceil$ mạch sang băng 6.

Toàn bộ thủ tục sắp xếp cho ví dụ này có thể được tóm tắt theo cách sau đây, sử dụng ký hiệu đã giới thiệu trong Mục 5.4.2:

$$\begin{array}{cccccc}
1^{26} & 1^{26} & 1^{26} & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & 3^9 & 3^9 & 3^8 \\
9^3 & 9^3 & 9^2 6^1 & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & 27^1 & 27^1 & 24^1 \\
78^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Ví dụ 2. Trộn đa pha đọc thuận.** Ví dụ thứ hai trong Biểu đồ A thực hiện phép trộn đa pha, theo Thuật toán 5.4.2D. Trong trường hợp này chúng ta thực hiện trộn năm đường, nên bộ nhớ được chia thành 12 bộ đệm gồm 83 bản ghi mỗi bộ. Trong suốt quá trình chọn thay thế khởi đầu, chúng ta có hai bộ đệm đầu vào 50 bản ghi và hai bộ đệm đầu ra 83 bản ghi, chừa lại 734 bản ghi trong cây; vì vậy các mạch khởi đầu lần này dài khoảng 1468 bản ghi (17 hoặc 18 khối). Tình huống được minh họa cho thấy đã thu được $S = 70$ mạch khởi đầu, với hai mạch cuối cùng

<!-- [Vol. 3 | Book Page 326 | PDF Page 337] -->

thực sự chỉ dài tương ứng bốn khối và một khối. Mẫu trộn có thể được tóm tắt như sau:

$$\begin{array}{cccccc}
0^{13} 1^{18} & 0^{13} 1^{17} & 0^{13} 1^{15} & 0^{12} 1^{12} & 0^8 1^8 & \text{---} \\
1^{15} & 1^{14} & 1^{12} & 1^8 & \text{---} & 0^8 1^4 2^1 5^3 \\
1^7 & 1^6 & 1^4 & \text{---} & 4^8 & 1^4 2^1 5^3 \\
1^3 & 1^2 & \text{---} & 8^4 & 4^4 & 2^1 5^3 \\
1^1 & \text{---} & 16^1 19^1 & 8^2 & 4^2 & 5^2 \\
\text{---} & 34^1 & 19^1 & 8^1 & 4^1 & 5^1 \\
70^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

Kỳ lạ thay, trộn đa pha thực sự lại mất *nhiều hơn* khoảng 25 giây so với phép trộn cân bằng vốn kém tinh vi hơn rất nhiều! Có hai lý do chính cho điều này:

1) Trộn cân bằng đặc biệt gặp may trong trường hợp này, bởi vì $S = 78$ chỉ vừa nhỏ hơn một lũy thừa hoàn hảo của $3$. Nếu có 82 mạch khởi đầu được tạo ra, phép trộn cân bằng hẳn đã cần thêm một lượt quét nữa.

2) Trộn đa pha đã lãng phí mất 30 giây trong lúc băng đầu vào đang được thay thế, và tổng cộng hơn 5 phút đã trôi qua trong lúc nó phải nằm chờ các thao tác tua lại hoàn tất. Ngược lại, phép trộn cân bằng chỉ cần tương đối ít thời gian tua lại. Trong pha thứ hai của phép trộn đa pha, đã tiết kiệm được 13 giây bởi vì 8 mạch giả trên băng 6 có thể được giả định là đang hiện diện ngay cả khi băng đó đang tua lại; nhưng không có sự gối chồng tua lại nào khác diễn ra. Do đó trộn đa pha đã chịu thua mặc dù nó đòi hỏi ít thời gian đọc/ghi hơn đáng kể.

**Ví dụ 3. Trộn thác nước đọc thuận.** Trường hợp này tương tự như ví dụ trước, nhưng sử dụng Thuật toán 5.4.3C. Quá trình trộn có thể được tóm tắt như sau:

$$\begin{array}{cccccc}
1^{14} & 1^{15} & 1^{12} & 1^{14} & 1^{15} & \text{---} \\
1^5 & 1^9 & \text{---} & 1^{14} & 1^{15} & 1^3 2^3 3^6 \\
5^1 6^3 & 5^3 & 5^3 6^2 & \text{---} & 1^1 & 2^2 \\
\text{---} & 12^1 & 6^1 & 18^1 & 18^1 & 16^1 \\
70^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

(Hãy nhớ theo dõi từng ví dụ này trong quá trình hoạt động, bằng cách quét qua Biểu đồ A trong hình minh họa gấp mở.)

**Ví dụ 4. Trộn đa pha tách băng (Tape-splitting polyphase merge).** Thủ tục này, được mô tả ở cuối Mục 5.4.2, cho phép gối chồng phần lớn thời gian tua lại. Nó sử dụng phép trộn bốn đường, nên chúng ta chia bộ nhớ thành mười bộ đệm 100 bản ghi; có 700 bản ghi trong cây chọn thay thế, nên hóa ra có 72 mạch khởi đầu được hình thành. Mạch cuối cùng, một lần nữa, rất ngắn. Một lược đồ phân phối tương tự như Thuật toán 5.4.2D đã được sử dụng, theo sau bởi một phương pháp đặt các mạch giả đơn giản nhưng có phần tình thế (ad hoc):

<!-- [Vol. 3 | Book Page 327 | PDF Page 338] -->

$$\begin{array}{cccccc}
1^{21} & 1^{19} & 1^{15} & 1^8 & \text{---} & 0^2 1^9 \\
0^2 1^{17} & 0^2 1^{15} & 0^2 1^{11} & 0^2 1^4 & \text{---} & 0^2 1^9 4^4 \\
1^{13} & 1^{11} & 1^7 & \text{---} & 0^2 4^4 & 0^2 1^9 4^4 \\
1^{10} & 1^8 & 1^4 & \text{---} & 0^2 4^4 3^2 4^1 & 1^8 4^4 \\
1^6 & 1^4 & \text{---} & 4^4 & 0^2 4^4 3^2 4^1 & 1^4 4^4 \\
1^5 & 1^3 & \text{---} & 4^4 3^1 & 0^1 4^4 3^2 4^1 & 1^3 4^4 \\
1^2 & \text{---} & 3^1 7^2 & 4^4 3^1 & 4^2 3^2 4^1 & 4^4 \\
1^1 & \text{---} & 3^1 7^2 13^1 & 4^3 3^1 & 4^1 3^2 4^1 & 4^3 \\
\text{---} & 13^1 & 3^1 7^2 13^1 & 4^2 3^1 & 3^2 4^1 & 4^2 \\
\text{---} & 13^1 14^1 & 7^2 13^1 & 4^1 3^1 & 3^1 4^1 & 4^1 \\
18^1 & 13^1 14^1 & 7^1 13^1 & 3^1 & 4^1 & \text{---} \\
18^1 & 14^1 & 13^1 & \text{---} & \text{---} & 27^1 \\
\text{---} & \text{---} & \text{---} & 72^1 & \text{---} & \text{---}
\end{array}$$

Cách này hóa ra lại mang lại thời gian chạy tốt nhất trong số tất cả các ví dụ trong Biểu đồ A không sử dụng đọc ngược. Vì $S$ sẽ không bao giờ quá lớn, nên hoàn toàn có thể phát triển một thuật toán phức tạp hơn đặt các mạch giả theo một cách thậm chí còn tốt hơn nữa; xem công thức 5.4.2–(26).

**Ví dụ 5. Trộn thác nước có gối chồng tua lại.** Thủ tục này chạy nhanh gần bằng ví dụ trước, mặc dù thuật toán điều khiển nó đơn giản hơn rất nhiều. Chúng ta chỉ việc sử dụng phương pháp sắp xếp thác nước như trong Thuật toán 5.4.3C cho việc phân phối khởi đầu, nhưng với $T = 5$ thay vì $T = 6$. Khi đó mỗi pha của mỗi "thác nước" sẽ bố trí lệch pha các băng sao cho thông thường chúng ta không ghi lên một băng cho đến sau khi nó đã có cơ hội được tua lại xong. Mẫu trộn, tóm tắt rất ngắn gọn, là

$$\begin{array}{cccccc}
1^{21} & 1^{22} & 1^{19} & 1^{10} & \text{---} & \text{---} \\
1^4 & 1^7 & \text{---} & \text{---} & 1^2 2^2 3^5 & 4^{10} \\
7^2 & \text{---} & 8^3 & 7^2 8^2 & \text{---} & 4^1 \\
\text{---} & 26^1 & \text{---} & 8^1 & 22^1 & 16^1 \\
72^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Ví dụ 6. Trộn cân bằng đọc ngược.** Ví dụ này giống như ví dụ 1 nhưng toàn bộ việc tua lại đã được loại bỏ:

$$\begin{array}{cccccc}
A_1^{26} & A_1^{26} & A_1^{26} & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & D_3^9 & D_3^9 & D_3^8 \\
A_9^3 & A_9^3 & A_9^2 A_6^1 & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & D_{24}^1 & D_{27}^1 & D_{27}^1 \\
A_{78}^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

<!-- [Vol. 3 | Book Page 328 | PDF Page 339] -->

Vì có tương đối ít việc tua lại trong ví dụ 1, nên lược đồ này không tốt hơn quá nhiều so với trường hợp đọc thuận. Trên thực tế, nó hóa ra lại hơi chậm hơn một chút so với trộn đa pha tách băng, bất chấp giá trị may mắn $S = 78$.

**Ví dụ 7. Trộn đa pha đọc ngược.** Trong ví dụ này chỉ có năm trong số sáu băng được sử dụng, nhằm loại bỏ thời gian tua lại và thay băng đầu vào. Do đó, phép trộn chỉ là bốn đường, và việc cấp phát bộ đệm giống như trong các ví dụ 4 và 5. Một cách phân phối giống như Thuật toán 5.4.2D được sử dụng, nhưng với chiều của các mạch luân phiên nhau, và với băng 1 được cố định làm băng đầu ra cuối cùng. Đầu tiên một mạch tăng dần được ghi lên băng 1; sau đó là các mạch giảm dần trên các băng 2, 3, 4; rồi đến các mạch tăng dần trên 2, 3, 4; rồi giảm dần trên 1, 2, 3; v.v. Mỗi khi chúng ta đảo chiều, phép chọn thay thế thường tạo ra một mạch ngắn hơn, nên hóa ra có 77 mạch khởi đầu được hình thành thay vì 72 như trong các ví dụ 4 và 5.

Thủ tục này dẫn đến một phân phối gồm $(22, 21, 19, 15)$ mạch, và phân phối hoàn hảo kế tiếp là $(29, 56, 52, 44)$. Bài tập 5.4.4–5 chỉ ra cách sinh các xâu số trộn có thể được dùng để đặt các mạch giả vào những vị trí tối ưu; một thủ tục như vậy là khả thi trong thực tế bởi vì tính hữu hạn của một cuộn băng đảm bảo rằng $S$ không bao giờ quá lớn. Do đó ví dụ trong Biểu đồ A đã được xây dựng bằng cách sử dụng một phương pháp đặt mạch giả như vậy (xem bài tập 7). Cách này hóa ra lại là nhanh nhất trong số tất cả các ví dụ được minh họa.

**Ví dụ 8. Trộn thác nước đọc ngược.** Giống như trong ví dụ 7, chỉ có năm băng được sử dụng ở đây. Thủ tục này tuân theo Thuật toán 5.4.3C, sử dụng việc tua lại và đọc thuận để tránh phải trộn một đường (bởi vì việc tua lại nhanh hơn gấp đôi so với việc đọc trên các thiết bị `MIXT`). Do đó việc phân phối giống hệt như trong ví dụ 6. Mẫu trộn có thể được tóm tắt ngắn gọn như sau, sử dụng ký hiệu $\downarrow$ để chỉ việc tua lại:

$$\begin{array}{ccccc}
A_1^{21} & A_1^{22} & A_1^{19} & A_1^{10} & \text{---} \\
A_1^4\downarrow & A_1^7\downarrow & \text{---} & D_1^2 D_2^2 D_3^5 & D_4^{10} \\
A_8 A_7^2 & A_5^2 & A_9^4 & \text{---} & D_4^1\downarrow \\
\text{---} & D_{17} & A_9\downarrow & D_{25} & D_{21} \\
A_{72} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Ví dụ 9. Sắp xếp dao động đọc ngược.** Sắp xếp dao động với $T = 5$ (Thuật toán 5.4.5B) có thể sử dụng cách cấp phát bộ đệm giống như trong các ví dụ 4, 5, 7, và 8, bởi vì nó thực hiện trộn bốn đường. Tuy nhiên, phép chọn thay thế không hoạt động theo cùng một cách như vậy, bởi vì một mạch có độ dài 700 (chứ không phải khoảng 1400) được xuất ra ngay trước khi bước vào mỗi pha trộn, nhằm giải phóng bộ nhớ trong. Hệ quả là có 85 mạch được tạo ra trong ví dụ này, thay vì 72. Một số bước then chốt trong quá trình là

$$\begin{array}{ccccc}
\text{---} & A_1 & A_1 A_1 & A_1 A_1 & A_1 A_1 \\
D_4 & \text{---} & A_1 & A_1 & A_1 \\
\multispan{5}{\dotfill}
\end{array}$$

<!-- [Vol. 3 | Book Page 329 | PDF Page 340] -->

$$\begin{array}{ccccc}
D_4 D_4 & D_4 D_4 & D_4 D_4 & D_4 & \text{---} \\
D_4 & D_4 & D_4 & \text{---} & A_{16} \\
\multispan{5}{\dotfill} \\
D_4 & A_{16} D_4 D_4 & A_{16} D_4 & A_{16} D_4 A_1 & A_{16} \\
D_4 & A_{16} D_4 D_4 & A_{16} D_4 D_1 & A_{16} D_4 & A_{16} \\
\text{---} & A_{16} D_4 & A_{16} D_4 & A_{16} & A_{16} A_{13} \\
\text{---} & A_{16} D_4 & A_{16} & A_{16} A_4 & A_{16} A_{13} \\
\text{---} & A_{16} & A_{16} A_4 & A_{16} A_4 & A_{16} A_{13} \\
D_{37} & \text{---} & A_{16}\downarrow & A_{16}\downarrow & A_{16}\downarrow \\
\text{---} & A_{85} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Ví dụ 10. Sắp xếp dao động đọc thuận.** Trong ví dụ cuối cùng, phép chọn thay thế không được sử dụng bởi vì tất cả các mạch khởi đầu đều phải có cùng độ dài. Do đó các mẻ nạp đầy bộ nhớ gồm 1000 bản ghi được sắp xếp nội bất cứ khi nào cần đến một mạch khởi đầu; điều này làm cho $S = 100$. Một số bước then chốt trong quá trình là

$$\begin{array}{ccccc}
A_1 & A_1 & A_1 & A_1 & A_1 \\
\text{---} & \text{---} & \text{---} & \text{---} & A_1 A_4 \\
\multispan{5}{\dotfill} \\
A_1 & A_1 & A_1 & A_1 & A_1 A_4 \\
\text{---} & \text{---} & \text{---} & A_1 A_4 & \not{A}_1 A_4 \\
\text{---} & \text{---} & \text{---} & A_1 A_4 & A_1 A_4 \\
\multispan{5}{\dotfill} \\
A_1 & A_1 A_4 & A_1 A_4 & A_1 A_4 & A_1 A_4 \\
A_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 \\
A_1 A_4 A_{16} & \text{---} & \text{---} & \text{---} & \text{---} \\
\multispan{5}{\dotfill} \\
\text{---} & A_1 A_4 & A_1 A_4 & A_1 A_4 & A_1 A_4 A_{16} A_{64} \\
A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 A_{16} A_{64} \\
A_4 A_{16} & \text{---} & \text{---} & \text{---} & \not{A}_1 \not{A}_4 A_{16} A_{64} \\
\not{A}_4 A_{16} & A_4 & \text{---} & \text{---} & \not{A}_1 \not{A}_4 A_{16} A_{64} \\
\text{---} & \text{---} & \text{---} & A_{36} & \not{A}_1 \not{A}_4 \not{A}_{16} A_{64} \\
A_{100} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

Thủ tục này hóa ra lại là chậm nhất trong tất cả, một phần vì nó không sử dụng phép chọn thay thế, nhưng chủ yếu là vì phần kết thúc khá vụng về của nó (một phép trộn hai đường).

<!-- [Vol. 3 | Book Page 330 | PDF Page 341] -->

![Hình 85. Một cách có phần gây hiểu lầm khi so sánh các mẫu trộn.](../../assets/vol3/fig_5_4_6_85.png)

**Hình 85.** Một cách có phần gây hiểu lầm khi so sánh các mẫu trộn.

**Ước lượng thời gian chạy.** Bây giờ chúng ta hãy xem làm thế nào để tính ra thời gian thực thi xấp xỉ của một phương pháp sắp xếp sử dụng các băng `MIXT`. Liệu chúng ta có thể dự đoán trước các kết quả hiển thị trong Biểu đồ A mà không cần thực hiện một phép mô phỏng chi tiết hay không?

Một cách truyền thống thường được sử dụng để so sánh các mẫu trộn khác nhau là chồng ghép các đồ thị giống như chúng ta đã thấy trong các Hình 70, 74, và 78 lên nhau. Các đồ thị này hiển thị số lượng lượt quét hiệu dụng qua dữ liệu, như một hàm theo số lượng các mạch khởi đầu, giả sử rằng mỗi mạch khởi đầu có độ dài xấp xỉ như nhau. (Xem Hình 85.) Thế nhưng đây *không phải* là một phép so sánh thực tế cho lắm, bởi vì chúng ta đã thấy rằng các phương pháp khác nhau dẫn đến số lượng các mạch khởi đầu khác nhau; hơn nữa lại có thời gian phụ trội (overhead time) khác nhau gây ra bởi tần suất tương đối của các khoảng trống liên khối, và thời gian tua lại cũng có những tác động đáng kể. Tất cả những đặc điểm phụ thuộc máy này làm cho không thể nào lập được những biểu đồ cung cấp một sự so sánh độc lập máy hợp lệ giữa các phương pháp. Mặt khác, Hình 85 thực sự cho chúng ta thấy rằng, ngoại trừ trộn cân bằng, số lượng lượt quét hiệu dụng có thể được xấp xỉ khá tốt bằng những đường cong trơn có dạng $\alpha \ln S + \beta$. Do đó chúng ta có thể thực hiện một phép so sánh khá tốt giữa các phương pháp trong bất kỳ tình huống cụ thể nào, bằng cách nghiên cứu các công thức xấp xỉ thời gian chạy. Mục tiêu của chúng ta, tất nhiên, là tìm ra những công thức vừa đơn giản vừa đủ thực tế.

Bây giờ chúng ta hãy thử phát triển các công thức như vậy, theo các tham số sau đây:
- $N =$ số lượng bản ghi cần sắp xếp,
- $C =$ số lượng ký tự trên mỗi bản ghi,
- $M =$ số lượng vị trí ký tự khả dụng trong bộ nhớ trong (giả sử là một bội số của $C$),

<!-- [Vol. 3 | Book Page 331 | PDF Page 342] -->

- $\tau =$ số giây để đọc hoặc ghi một ký tự,
- $\rho \tau =$ số giây để tua lại qua một ký tự,
- $\sigma \tau =$ số giây cho thời gian trễ dừng/khởi động,
- $\gamma =$ số lượng ký tự trên mỗi khoảng trống liên khối,
- $\delta =$ số giây để nhân viên vận hành tháo và thay băng đầu vào,
- $B_i =$ số lượng ký tự trên mỗi khối trong đầu vào chưa sắp xếp,
- $B_o =$ số lượng ký tự trên mỗi khối trong đầu ra đã sắp xếp.

Đối với `MIXT`, chúng ta có $\tau = 1/60000$, $\rho = 2/5$, $\sigma = 300$, $\gamma = 480$. Ứng dụng ví dụ được xét ở trên có $N = 100000$, $C = 100$, $M = 100000$, $\delta = 30$, $B_i = B_o = 5000$. Các tham số này thường là những đặc tính của máy và dữ liệu có ảnh hưởng quyết định nhất đến thời gian sắp xếp (mặc dù thời gian tua lại thường được cho bởi một biểu thức phức tạp hơn là một tỷ số đơn giản $\rho$). Cho trước các tham số ở trên cùng một mẫu trộn, chúng ta sẽ tính thêm các đại lượng khác như
- $P =$ bậc trộn tối đa trong mẫu,
- $P' =$ số lượng bản ghi trong cây chọn thay thế,
- $S =$ số lượng các mạch khởi đầu,
- $\pi = \alpha \ln S + \beta =$ số lần trung bình xấp xỉ mà mỗi ký tự được đọc và ghi, không tính lượt phân phối khởi đầu hay lượt trộn cuối cùng,
- $\pi' = \alpha' \ln S + \beta' =$ số lần trung bình xấp xỉ tua lại qua mỗi ký tự trong các pha trộn trung gian,
- $B =$ số lượng ký tự trên mỗi khối trong các pha trộn trung gian,
- $\omega_i, \omega, \omega_o =$ "tỷ số phụ trội" (overhead ratio), tức thời gian hiệu dụng cần thiết để đọc hoặc ghi một ký tự (do các khoảng trống và việc dừng/khởi động) chia cho thời gian phần cứng $\tau$.

Các ví dụ của Biểu đồ A đã chọn kích thước khối và bộ đệm theo công thức

$$B = \left\lfloor \frac{M}{C(2P + 2)} \right\rfloor C, \tag{1}$$

sao cho các khối có thể lớn nhất có thể mà vẫn nhất quán với lược đồ đệm của Thuật toán F. (Để tránh rắc rối trong lượt cuối cùng, $P$ cần đủ nhỏ sao cho $(1)$ làm cho $B \ge B_o$.) Kích thước của cây trong suốt quá trình chọn thay thế khi đó là

$$P' = (M - 2B_i - 2B) / C. \tag{2}$$

Đối với dữ liệu ngẫu nhiên, số lượng các mạch khởi đầu $S$ có thể được ước lượng là

$$S \approx \left\lceil \frac{N}{2P'} + \frac{7}{6} \right\rceil, \tag{3}$$

<!-- [Vol. 3 | Book Page 332 | PDF Page 343] -->

sử dụng các kết quả của Mục 5.4.1. Giả sử rằng $B_i < B$ và băng đầu vào có thể chạy ở tốc độ tối đa trong suốt quá trình phân phối (xem bên dưới), sẽ mất khoảng $N C \omega_i \tau$ giây để phân phối các mạch khởi đầu, trong đó

$$\omega_i = (B_i + \gamma) / B_i. \tag{4}$$

Trong khi trộn, lược đồ đệm cho phép đọc, ghi, và tính toán đồng thời, nhưng việc chuyển đổi thường xuyên giữa các băng đầu vào có nghĩa là chúng ta phải cộng thêm khoản phạt thời gian dừng/khởi động; do đó chúng ta đặt

$$\omega = (B + \gamma + \sigma) / B, \tag{5}$$

và thời gian trộn xấp xỉ bằng

$$(\pi + \rho \pi') N C \omega \tau. \tag{6}$$

Công thức này phạt việc tua lại hơi nặng một chút, bởi vì $\omega$ bao gồm cả thời gian dừng/khởi động, nhưng những cân nhắc khác, chẳng hạn như khóa liên động khi tua lại (rewind interlock) và khoản phạt khi đọc từ điểm nạp, thường sẽ bù trừ lại cho điều này. Lượt trộn cuối cùng, giả sử rằng $B_o \le B$, chịu sự chi phối bởi tỷ số phụ trội

$$\omega_o = (B_o + \gamma) / B_o. \tag{7}$$

Chúng ta có thể ước lượng thời gian chạy của lượt trộn cuối cùng và việc tua lại là

$$N C (1 + \rho) \omega_o \tau;$$

trên thực tế nó có thể mất nhiều thời gian hơn đôi chút do sự hiện diện của các độ dài khối không bằng nhau (đầu vào và đầu ra không được đồng bộ hóa như trong Thuật toán F), nhưng thời gian chạy sẽ gần như giống nhau đối với mọi mẫu trộn.

Trước khi đi vào các công thức cụ thể hơn cho từng mẫu riêng biệt, chúng ta hãy thử biện minh cho hai trong số các giả định đã đưa ra ở trên.

**a)** *Liệu phép chọn thay thế có thể theo kịp tốc độ của băng đầu vào hay không?* Trong các ví dụ của Biểu đồ A thì rất có khả năng là được, bởi vì mất khoảng mười bước lặp của vòng lặp bên trong của Thuật toán 5.4.1R để chọn ra bản ghi kế tiếp, và chúng ta có $C \omega_i \tau > 1667$ micrô giây để thực hiện việc này. Với việc lập trình cẩn thận vòng lặp chọn thay thế, điều này có thể thực hiện được trên hầu hết các máy tính (ngay cả trong những năm 1970). Hãy chú ý rằng tình hình ít căng thẳng hơn đôi chút trong lúc trộn: Thời gian tính toán trên mỗi bản ghi hầu như luôn nhỏ hơn thời gian băng trên mỗi bản ghi trong suốt một phép trộn $P$-đường, bởi vì $P$ không lớn lắm.

**b)** *Chúng ta có thực sự nên chọn $B$ là kích thước bộ đệm tối đa có thể, như trong $(1)$ hay không?* Một kích thước bộ đệm lớn giúp cắt giảm tỷ số phụ trội $\omega$ trong $(5)$; nhưng nó cũng làm tăng số lượng các mạch khởi đầu $S$, bởi vì $P'$ bị giảm xuống. Không rõ ràng ngay lập tức xem nhân tố nào quan trọng hơn. Xét thời gian trộn như một hàm theo $x = C P'$, chúng ta có thể biểu diễn nó dưới dạng xấp xỉ

$$\left( \theta_1 \ln \left( \frac{N}{x} + \frac{7}{6} \right) + \theta_2 \right) \left( \frac{\theta_3 - x}{\theta_4 - x} \right) \tag{8}$$

với các hằng số thích hợp $\theta_1$, $\theta_2$, $\theta_3$, $\theta_4$ nào đó, trong đó $\theta_3 > \theta_4$. Lấy đạo hàm theo $x$ chỉ ra rằng tồn tại một giá trị $N_0$ nào đó sao cho với mọi $N \ge N_0$, việc

<!-- [Vol. 3 | Book Page 333 | PDF Page 344] -->

tăng $x$ bằng cách hy sinh kích thước bộ đệm là không có lợi. Chẳng hạn, trong ứng dụng sắp xếp của Biểu đồ A, $N_0$ hóa ra xấp xỉ bằng $10000$; khi sắp xếp nhiều hơn $10000$ bản ghi thì kích thước bộ đệm lớn là vượt trội hơn.

Tuy nhiên, hãy lưu ý rằng với phép trộn cân bằng, số lượng lượt quét tăng vọt lên đột ngột khi $S$ vượt qua một lũy thừa của $P$. Nếu biết trước một giá trị xấp xỉ của $N$, kích thước bộ đệm nên được chọn sao cho $S$ có khả năng cao nhất là nhỏ hơn một chút so với một lũy thừa của $P$. Chẳng hạn, kích thước bộ đệm cho dòng đầu tiên của Biểu đồ A là $12500$; vì $S = 78$, nên mức này là rất thỏa đáng, nhưng nếu $S$ hóa ra lại bằng $82$ thì sẽ tốt hơn rất nhiều nếu giảm kích thước bộ đệm đi một chút.

**Các công thức cho mười ví dụ.** Quay trở lại Biểu đồ A, chúng ta hãy thử đưa ra các công thức xấp xỉ thời gian chạy trong mỗi phương pháp của mười phương pháp. Trong hầu hết các trường hợp, công thức cơ bản

$$N C \omega_i \tau + (\pi + \rho \pi') N C \omega \tau + (1 + \rho) N C \omega_o \tau \tag{9}$$

sẽ là một xấp xỉ đủ tốt cho tổng thời gian sắp xếp, một khi chúng ta đã xác định được số lượng các lượt trộn trung gian $\pi = \alpha \ln S + \beta$ và số lượng các lượt tua lại trung gian $\pi' = \alpha' \ln S + \beta'$. Đôi khi cần phải cộng thêm một lượng hiệu chỉnh nữa vào $(9)$; chi tiết cho từng phương pháp có thể được tính toán như sau:

**Ví dụ 1. Trộn cân bằng đọc thuận.** Các công thức

$$\pi = \lceil \ln S / \ln P \rceil - 1, \qquad \pi' = \lceil \ln S / \ln P \rceil / P$$

có thể được sử dụng cho phép trộn $P$-đường trên $2P$ băng.

**Ví dụ 2. Trộn đa pha đọc thuận.** Chúng ta có thể lấy $\pi' \approx \pi$, bởi vì mỗi pha thường được theo sau bởi một lần tua lại có cùng độ dài xấp xỉ với phép trộn trước đó. Từ Bảng 5.4.2–1 chúng ta nhận được các giá trị $\alpha \approx 0.795$, $\beta \approx 0.864 - 2$, trong trường hợp sáu băng. (Chúng ta trừ đi $2$ bởi vì mục trong bảng bao gồm cả lượt khởi đầu và lượt cuối cùng bên cạnh các lượt trung gian.) Thời gian để tua lại băng đầu vào sau lượt phân phối khởi đầu, cụ thể là $\rho N C \omega_i \tau + \delta$, cần được cộng thêm vào $(9)$.

**Ví dụ 3. Trộn thác nước đọc thuận.** Bảng 5.4.3–1 cho các giá trị $\alpha \approx 0.773$, $\beta \approx 0.808 - 2$. Thời gian tua lại tương đối khó ước lượng; có lẽ việc đặt $\pi' \approx \pi$ là đủ chính xác. Giống như trong ví dụ 2, chúng ta cần cộng thêm thời gian tua lại khởi đầu vào $(9)$.

**Ví dụ 4. Trộn đa pha tách băng.** Bảng 5.4.2–6 cho chúng ta biết rằng $\alpha \approx 0.752$, $\beta \approx 1.024 - 2$. Thời gian tua lại hầu như được gối chồng hoàn toàn ngoại trừ ngay sau bước khởi tạo ($\rho N C \omega_i \tau + \delta$) và hai pha ở gần cuối ($2 \rho N C \omega \tau$ nhân với 36 phần trăm). Chúng ta cũng có thể trừ đi $0.18$ khỏi $\beta$ bởi vì nửa pha đầu tiên được gối chồng bởi lần tua lại khởi đầu.

**Ví dụ 5. Trộn thác nước có gối chồng tua lại.** Trong trường hợp này chúng ta sử dụng Bảng 5.4.3–1 cho $T = 5$, để thu được $\alpha \approx 0.897$, $\beta \approx 0.800 - 2$. Gần như toàn bộ phần tua lại không được gối chồng chỉ xảy ra ngay sau lượt phân phối khởi đầu và ngay sau mỗi

<!-- [Vol. 3 | Book Page 334 | PDF Page 345] -->

phép trộn hai đường. Sau một lượt phân phối khởi đầu hoàn hảo, băng dài nhất chứa khoảng $1/g$ dữ liệu, trong đó $g$ là "tỷ số tăng trưởng" (growth ratio). Sau mỗi phép trộn hai đường, lượng dữ liệu tua lại trong trường hợp sáu băng là $d_k d_{n-k}$ (xem bài tập 5.4.3–5), do đó lượng dữ liệu tua lại sau các phép trộn hai đường trong trường hợp $T$-băng có thể được chứng minh là xấp xỉ bằng

$$(2 / (2T - 1)) (1 - \cos(4\pi / (2T - 1)))$$

của tệp. Trong trường hợp của chúng ta, $T = 5$, con số này bằng $\frac{2}{9}(1 - \cos 80^\circ) \approx 0.184$ của tệp, và số lần nó xảy ra là $0.946 \ln S + 0.796 - 2$.

**Ví dụ 6. Trộn cân bằng đọc ngược.** Ví dụ này giống như ví dụ 1, ngoại trừ việc hầu hết quá trình tua lại đều được loại bỏ. Sự đảo chiều từ thuận sang ngược gây ra một số độ trễ, nhưng chúng không đáng kể. Có cơ hội 50-50 là sẽ cần phải tua lại trước lượt cuối cùng, nên chúng ta có thể lấy $\pi' = 1 / (2P)$.

**Ví dụ 7. Trộn đa pha đọc ngược.** Vì phép chọn thay thế trong trường hợp này tạo ra các mạch đảo chiều sau khoảng mỗi $P$ lần, nên chúng ta phải thay thế $(3)$ bằng một công thức khác cho $S$. Một xấp xỉ khá tốt, được gợi ý bởi bài tập 5.4.1–24, là $S = \lceil N(3 + 1/P) / (6P') \rceil + 1$. Toàn bộ thời gian tua lại được loại bỏ, và Bảng 5.4.2–1 cho $\alpha \approx 0.863$, $\beta \approx 0.921 - 2$.

**Ví dụ 8. Trộn thác nước đọc ngược.** Từ Bảng 5.4.3–1 chúng ta có $\alpha \approx 0.897$, $\beta \approx 0.800 - 2$. Thời gian tua lại có thể được ước lượng bằng hai lần hiệu số giữa "số lượt có sao chép" trừ đi "số lượt không sao chép" trong bảng đó, cộng thêm $1 / (2P)$ phòng trường hợp phép trộn cuối cùng phải có bước tua lại đi trước để thu được thứ tự tăng dần.

**Ví dụ 9. Sắp xếp dao động đọc ngược.** Trong trường hợp này phép chọn thay thế phải khởi động và dừng lại nhiều lần; từng đợt từ $P - 1$ đến $2P - 1$ mạch được phân phối mỗi lần, có độ dài trung bình là $P$; do đó độ dài trung bình của các mạch hóa ra xấp xỉ bằng $P'(2P - 4/3)/P$, và chúng ta có thể ước lượng $S = \lceil N / ((2 - 4/(3P))P') \rceil + 1$. Một chút thời gian được tiêu tốn để chuyển đổi từ trộn sang phân phối và ngược lại; lượng thời gian này xấp xỉ bằng thời gian để đọc vào $P'$ bản ghi từ băng đầu vào, cụ thể là $P' C \omega_i \tau$, và nó xảy ra khoảng $S / P$ lần. Thời gian tua lại và thời gian trộn có thể được ước lượng giống như trong ví dụ 6.

**Ví dụ 10. Sắp xếp dao động đọc thuận.** Phương pháp này không dễ phân tích, bởi vì các pha "dọn dẹp" cuối cùng được thực hiện sau khi đầu vào đã cạn kiệt không hiệu quả bằng các pha trước đó. Bỏ qua khía cạnh phiền toái này, và chỉ đơn giản coi nó là thêm một lượt quét phụ, chúng ta có thể ước lượng thời gian trộn bằng cách đặt $\alpha = 1 / \ln P$, $\beta = 0$, và $\pi' = \pi / P$. Việc phân phối các mạch hơi khác một chút trong trường hợp này, bởi vì phép chọn thay thế không được sử dụng; chúng ta đặt $P' = M / C$ và $S = \lceil N / P' \rceil$. Nếu khéo léo, chúng ta sẽ có thể gối chồng việc tính toán, đọc, và ghi trong suốt quá trình phân phối, với một thừa số bổ sung vào khoảng $(M + 2B)/M$ trong phần chi phí phụ trội. Thời gian "chuyển đổi chế độ" được đề cập trong ví dụ 9 là không cần thiết trong trường hợp hiện tại bởi vì nó đã được gối chồng bởi việc tua lại. Do đó thời gian sắp xếp ước lượng trong trường hợp này là $(9)$ cộng thêm $2B N C \omega_i \tau / M$.

<!-- [Vol. 3 | Book Page 335 | PDF Page 346] -->

**Bảng 1**  
TÓM TẮT CÁC ƯỚC LƯỢNG THỜI GIAN SẮP XẾP

| VD | $P$ | $B$ | $P'$ | $S$ | $\omega$ | $\alpha$ | $\beta$ | $\alpha'$ | $\beta'$ | $(9)$ | Cộng thêm vào $(9)$ | Tổng ước lượng | Tổng thực tế |
| ---: | :---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: | ---: | :---: | ---: | ---: |
| 1 | 3 | 12500 | 650 | 79 | 1.062 | 0.910 | $-1.000$ | 0.303 | $\phantom{-}0.000$ | 1064 | | 1064 | 1076 |
| 2 | 5 | 8300 | 734 | 70 | 1.094 | 0.795 | $-1.136$ | 0.795 | $-1.136$ | 1010 | $\rho N C \omega_i \tau + \delta$ | 1113 | 1103 |
| 3 | 5 | 8300 | 734 | 70 | 1.094 | 0.773 | $-1.192$ | 0.773 | $-1.192$ | 972 | $\rho N C \omega_i \tau + \delta$ | 1075 | 1127 |
| 4 | 4 | 10000 | 700 | 73 | 1.078 | 0.752 | $-0.994$ | 0.000 | $\phantom{-}0.720$ | 844 | $\rho N C \omega_i \tau + \delta$ | 947 | 966 |
| 5 | 4 | 10000 | 700 | 73 | 1.078 | 0.897 | $-1.200$ | 0.173 | $\phantom{-}0.129$ | 972 | | 972 | 992 |
| 6 | 3 | 12500 | 650 | 79 | 1.062 | 0.910 | $-1.000$ | 0.000 | $\phantom{-}0.167$ | 981 | | 981 | 980 |
| 7 | 4 | 10000 | 700 | 79 | 1.078 | 0.863 | $-1.079$ | 0.000 | $\phantom{-}0.000$ | 922 | | 922 | 907 |
| 8 | 4 | 10000 | 700 | 73 | 1.078 | 0.897 | $-1.200$ | 0.098 | $\phantom{-}0.117$ | 952 | | 952 | 949 |
| 9 | 4 | 10000 | 700 | 87 | 1.078 | 0.721 | $-1.000$ | 0.000 | $\phantom{-}0.125$ | 846 | $P' S C \omega_i \tau / P$ | 874 | 928 |
| 10 | 4 | 10000 | --- | 100 | 1.078 | 0.721 | $\phantom{-}0.000$ | 0.180 | $\phantom{-}0.000$ | 1095 | $2B N C \omega_i \tau / M$ | 1131 | 1158 |

Bảng 1 cho thấy các ước lượng không đến nỗi quá tệ trong các ví dụ này, mặc dù ở một vài trường hợp có sự chênh lệch vào khoảng 50 giây. Các công thức trong các ví dụ 2 và 3 chỉ ra rằng trộn thác nước lẽ ra phải đáng ưa chuộng hơn so với trộn đa pha trên sáu băng, thế nhưng trên thực tế trộn đa pha lại tốt hơn. Lý do là các đồ thị giống như Hình 85 (hiển thị trường hợp năm băng) có dạng gần giống đường thẳng hơn đối với thuật toán đa pha; trộn thác nước vượt trội hơn trộn đa pha trên sáu băng khi $14 \le S \le 15$ và $43 \le S \le 55$, tức ở gần các con số thác nước "hoàn hảo" 15 và 55, nhưng phân phối đa pha của Thuật toán 5.4.2D lại bằng hoặc tốt hơn đối với mọi giá trị $S \le 100$ khác. Trộn thác nước sẽ chiến thắng trộn đa pha khi $S \to \infty$, nhưng $S$ trên thực tế không tiến tới $\infty$. Việc ước lượng thấp hơn thực tế trong ví dụ 9 cũng bắt nguồn từ những hoàn cảnh tương tự; trộn đa pha vượt trội hơn sắp xếp dao động mặc dù lý thuyết tiệm cận bảo chúng ta rằng sắp xếp dao động sẽ tốt hơn đối với $S$ lớn.

**Một số nhận xét tản mạn.** Bây giờ là lúc thích hợp để đưa ra một vài quan sát ít nhiều ngẫu nhiên về việc trộn băng.

- Các công thức ở trên chỉ ra rằng chi phí của việc sắp xếp trên băng về cơ bản là một hàm theo tích của $N$ nhân với $C$, chứ không phải theo $N$ và $C$ một cách độc lập. Ngoại trừ một vài cân nhắc tương đối nhỏ (chẳng hạn như thực tế rằng $B$ được lấy là một bội số của $C$), các công thức của chúng ta nói rằng thời gian để sắp xếp một triệu bản ghi gồm 10 ký tự mỗi bản ghi cũng xấp xỉ bằng thời gian để sắp xếp 100.000 bản ghi gồm 100 ký tự mỗi bản ghi. Thực tế có thể có sự khác biệt, không bộc lộ trong các công thức của chúng ta, do không gian được sử dụng bởi các trường liên kết trong suốt quá trình chọn thay thế. Trong mọi trường hợp, kích thước của *khóa* hầu như không tạo ra bất kỳ sự khác biệt nào, trừ phi các khóa trở nên quá dài và phức tạp đến mức việc tính toán nội không thể theo kịp tốc độ của các băng.

  Với các bản ghi dài và các khóa ngắn, người ta rất dễ bị cám dỗ bởi ý tưởng "tách rời" các khóa ra, sắp xếp chúng trước, rồi sau đó bằng cách nào đó sắp xếp lại toàn bộ các bản ghi. Thế nhưng ý tưởng này không thực sự hiệu quả; nó chỉ đơn thuần trì hoãn nỗi thống khổ mà thôi, bởi vì thủ tục sắp xếp lại cuối cùng cũng tiêu tốn thời gian xấp xỉ bằng một phép sắp xếp trộn thông thường.

- Khi viết một chương trình con sắp xếp sẽ được sử dụng lặp đi lặp lại nhiều lần, sẽ rất khôn ngoan nếu ước lượng thời gian chạy thật cẩn thận và đem so sánh lý thuyết với hiệu năng quan sát được trên thực tế. Vì lý thuyết về sắp xếp đã được phát triển khá tốt, thủ tục đối chiếu này được biết là đã từng giúp phát hiện ra những lỗi trong phần cứng hoặc

<!-- [Vol. 3 | Book Page 336 | PDF Page 347] -->

  phần mềm nhập/xuất trên các hệ thống hiện có; dịch vụ chạy chậm hơn đáng kể so với mức đáng lẽ phải đạt được, thế nhưng chẳng một ai nhận ra điều đó cho đến khi chương trình con sắp xếp chạy quá chậm!

- Phép phân tích của chúng ta về chọn thay thế đã được thực hiện cho các tệp "ngẫu nhiên", nhưng các tệp thực sự phát sinh trong thực tế lại rất thường xuyên có sẵn một mức độ thứ tự đáng kể. (Trên thực tế, đôi khi người ta còn đem sắp xếp một tệp vốn đã có sẵn thứ tự rồi, chỉ để cho chắc chắn.) Do đó kinh nghiệm đã chỉ ra rằng phép chọn thay thế đáng ưa chuộng hơn so với các kiểu sắp xếp nội khác, thậm chí còn vượt xa hơn cả những gì các công thức của chúng ta thể hiện. Ưu thế này bị giảm nhẹ đôi chút trong trường hợp sắp xếp đa pha đọc ngược, bởi vì có một số mạch giảm dần phải được tạo ra; quả thực, R. L. Gilstad (người đầu tiên công bố phép trộn đa pha) ban đầu đã bác bỏ kỹ thuật đọc ngược vì lý do đó. Nhưng về sau ông nhận thấy rằng việc luân phiên chiều vẫn sẽ gom được các mạch tăng dần dài. Hơn nữa, trộn đa pha đọc ngược là kỹ thuật tiêu chuẩn duy nhất ưa thích cả các tệp đầu vào giảm dần lẫn các tệp đầu vào tăng dần.

- Một ưu điểm khác của phép chọn thay thế là nó cho phép đọc, ghi, và tính toán đồng thời. Nếu chúng ta chỉ đơn thuần thực hiện sắp xếp nội theo một cách hiển nhiên — lấp đầy bộ nhớ, sắp xếp nó, rồi ghi nó ra trong khi bộ nhớ đang được lấp đầy bởi mẻ dữ liệu kế tiếp — thì lượt phân phối sẽ mất thời gian dài gấp khoảng hai lần.

  Phép sắp xếp nội duy nhất khác mà chúng ta đã thảo luận có vẻ thích hợp với việc đọc, ghi, và tính toán đồng thời là sắp xếp vun đống (heapsort). Để thuận tiện, giả sử rằng bộ nhớ trong chứa được 1000 bản ghi, và mỗi khối trên băng chứa được 100 bản ghi. Ví dụ 10 của Biểu đồ A đã được chuẩn bị bằng chiến lược sau đây, gọi $B_1 B_2 \dots B_{10}$ biểu thị nội dung của bộ nhớ được chia thành mười khối 100 bản ghi:

  - *Bước 0.* Lấp đầy bộ nhớ, và làm cho các phần tử của $B_2 \dots B_{10}$ thỏa mãn các bất đẳng thức của một đống (với phần tử nhỏ nhất nằm ở gốc).
  - *Bước 1.* Biến $B_1 \dots B_{10}$ thành một đống, sau đó trích chọn ra 100 bản ghi nhỏ nhất và chuyển chúng vào $B_{10}$.
  - *Bước 2.* Ghi $B_{10}$ ra ngoài, trong khi đang chọn 100 bản ghi nhỏ nhất của $B_1 \dots B_9$ và chuyển chúng vào $B_9$.
  - *Bước 3.* Đọc vào $B_{10}$, và ghi $B_9$ ra ngoài, trong khi đang chọn 100 bản ghi nhỏ nhất của $B_1 \dots B_8$ và chuyển chúng vào $B_8$.
  - $\vdots$
  - *Bước 9.* Đọc vào $B_4$, và ghi $B_3$ ra ngoài, trong khi đang chọn 100 bản ghi nhỏ nhất của $B_1 B_2$ và chuyển chúng vào $B_2$ đồng thời làm cho các bất đẳng thức đống có hiệu lực trong $B_5 \dots B_{10}$.
  - *Bước 10.* Đọc vào $B_3$, và ghi $B_2$ ra ngoài, trong khi đang sắp xếp $B_1$ đồng thời làm cho các bất đẳng thức đống có hiệu lực trong $B_4 \dots B_{10}$.
  - *Bước 11.* Đọc vào $B_2$, và ghi $B_1$ ra ngoài, trong khi đang làm cho các bất đẳng thức đống có hiệu lực trong $B_3 \dots B_{10}$.
  - *Bước 12.* Đọc vào $B_1$, trong khi đang làm cho các bất đẳng thức đống có hiệu lực trong $B_2 \dots B_{10}$. Quay lại bước 1. $\blacksquare$

<!-- [Vol. 3 | Book Page 337 | PDF Page 348] -->

- Chúng ta từ đầu đến giờ vẫn giả định rằng số lượng $N$ các bản ghi cần sắp xếp không được biết trước. Thực ra trong hầu hết các ứng dụng máy tính, hoàn toàn có thể theo dõi số lượng bản ghi trong mọi tệp tại mọi thời điểm, và chúng ta có thể giả định rằng hệ thống máy tính của chúng ta có khả năng cho chúng ta biết giá trị của $N$. Điều này sẽ giúp ích được bao nhiêu? Thật không may, chẳng giúp được bao nhiêu cả! Chúng ta đã thấy rằng phép chọn thay thế là rất có lợi, nhưng nó lại dẫn đến một số lượng các mạch khởi đầu không thể đoán trước. Trong một phép trộn cân bằng, chúng ta có thể sử dụng thông tin về $N$ để đặt kích thước bộ đệm $B$ theo một cách sao cho $S$ có khả năng cao sẽ vừa vặn nhỏ hơn một lũy thừa của $P$; và trong một phân phối đa pha với cách bố trí tối ưu các mạch giả, chúng ta có thể sử dụng thông tin về $N$ để quyết định xem nên nhắm tới mức nào (xem Bảng 5.4.2–2).

- Các ổ băng từ có xu hướng là bộ phận kém tin cậy nhất của một máy tính. Do đó *băng đầu vào ban đầu không bao giờ được phép bị ghi đè phá hủy cho đến khi biết chắc rằng toàn bộ quá trình sắp xếp đã hoàn tất một cách thỏa đáng.* "Thời gian nhân viên vận hành tháo băng" khá phiền toái trong một số ví dụ của Biểu đồ A, nhưng sẽ là quá mạo hiểm nếu ghi đè lên đầu vào xét đến xác suất có thứ gì đó có thể gặp trục trặc trong suốt một quá trình sắp xếp kéo dài.

- Khi chuyển đổi từ ghi thuận sang đọc ngược, chúng ta có thể tiết kiệm được một chút thời gian bằng cách không bao giờ ghi mẻ bộ đệm cuối cùng lên băng; đằng nào thì nó cũng sẽ chỉ được đọc ngược trở vào ngay sau đó mà thôi. Nhưng Biểu đồ A cho thấy mẹo này thực sự tiết kiệm được tương đối ít thời gian, ngoại trừ trong sắp xếp dao động nơi chiều chuyển động bị đảo ngược thường xuyên.

- Mặc dù một hệ thống máy tính lớn có thể có rất nhiều thiết bị băng, chúng ta có thể lại ở vào tình thế tốt hơn nếu không sử dụng hết tất cả chúng. Sự chênh lệch phần trăm giữa $\log_P S$ và $\log_{P+1} S$ là không lớn lắm khi $P$ lớn, và bậc trộn cao hơn thường hàm ý kích thước khối nhỏ hơn. (Hãy nghĩ cả đến anh nhân viên vận hành máy tính tội nghiệp phải lắp tất cả những cuộn băng nháp đó nữa.) Mặt khác, bài tập 12 mô tả một cách thú vị để tận dụng các thiết bị băng bổ sung, bằng cách nhóm chúng lại để gối chồng thời gian nhập/xuất mà không làm tăng bậc trộn.

- Trên các máy tính giống như `MIX`, vốn có kích thước khối cố định khá nhỏ, hầu như chẳng cần đến bao nhiêu bộ nhớ trong khi trộn. Khi đó sắp xếp dao động trở nên hấp dẫn hơn, bởi vì ta có thể duy trì cây chọn thay thế ngay trong bộ nhớ trong lúc đang trộn. Trên thực tế, chúng ta có thể cải tiến sắp xếp dao động trong trường hợp này (như được đề xuất bởi Colin J. Bell vào năm 1962), bằng cách trộn thêm một mạch khởi đầu mới vào đầu ra mỗi khi chúng ta trộn từ các băng làm việc.

- Chúng ta đã nhận xét rằng các tệp gồm nhiều cuộn băng (multireel files) nên được sắp xếp từng cuộn một, nhằm tránh việc phải thao tác tháo lắp băng quá mức. Đây đôi khi được gọi là một ứng dụng "thời gian cuộn" ("reel time" — chơi chữ đồng âm với "real time" tức thời gian thực). Thực ra một phép trộn cân bằng trên sáu băng có thể sắp xếp *ba* cuộn băng đầy, cho đến tận thời điểm của phép trộn cuối cùng, nếu nó được lập trình một cách cẩn thận.

  Để trộn một số lượng khá lớn các cuộn băng đã được sắp xếp riêng rẽ, một cây trộn có độ dài đường đi cực tiểu sẽ là nhanh nhất (xem Mục 5.4.4). Phép dựng này lần đầu tiên được thực hiện bởi E. H. Friend [*JACM* **3** (1956), 166–167]; sau đó W. H. Burge [*Information and Control* **1** (1958), 181–197] đã chỉ ra rằng một cách tối ưu để trộn các mạch có độ dài cho trước (có thể không bằng nhau) sẽ thu được bằng cách xây dựng một cây có độ dài đường đi *có trọng số* cực tiểu, sử dụng độ dài của các mạch làm trọng số (xem các Mục 2.3.4.5 và 5.4.9), nếu chúng ta bỏ qua thời gian thao tác băng.

<!-- [Vol. 3 | Book Page 338 | PDF Page 349] -->

- Các thảo luận của chúng ta đã vô tư giả định rằng chúng ta có quyền kiểm soát trực tiếp đối với các lệnh nhập/xuất cho các thiết bị băng, và không có hệ điều hành phức tạp nào ngăn cản chúng ta sử dụng băng hiệu quả đúng như ý đồ của những người thiết kế băng. Những giả định lý tưởng hóa này mang lại cho chúng ta cái nhìn sâu sắc về bài toán trộn băng, và có thể gợi mở đôi điều về cách thiết kế thích hợp cho các giao diện hệ điều hành, nhưng chúng ta cần nhận thức rằng đa chương trình (multiprogramming) và đa xử lý (multiprocessing) có thể làm cho tình hình trở nên phức tạp hơn đáng kể.

- Các vấn đề mà chúng ta đã nghiên cứu trong mục này lần đầu tiên được thảo luận trên ấn phẩm in bởi E. H. Friend [*JACM* **3** (1956), 134–168], W. Zoberbier [*Elektronische Datenverarbeitung* **5** (1960), 28–44], và M. A. Goetz [*Digital Computer User's Handbook* (New York: McGraw–Hill, 1967), 1.292–1.320].

**Tóm tắt.** Chúng ta có thể tổng kết những gì đã học được về hiệu năng tương đối của các cách tiếp cận khác nhau đối với việc sắp xếp trên băng theo cách sau đây:

**Định lý A.** *Rất khó để quyết định xem mẫu trộn nào là tốt nhất trong một tình huống cho trước.* $\blacksquare$

Các ví dụ mà chúng ta đã thấy trong Biểu đồ A chỉ ra cách 100.000 bản ghi dài 100 ký tự có thứ tự ngẫu nhiên (hoặc 1 triệu bản ghi dài 10 ký tự) có thể được sắp xếp bằng cách sử dụng sáu băng dưới những giả định thực tế. Ngần ấy dữ liệu lấp đầy khoảng một nửa cuộn băng, và nó có thể được sắp xếp trong khoảng từ 15 đến 19 phút trên các băng `MIXT`. Tuy nhiên, có sự biến thiên đáng kể trong các trang thiết bị băng hiện có, và thời gian chạy cho một công việc như vậy có thể dao động từ khoảng bốn phút cho đến khoảng hai giờ trên các máy tính khác nhau của những năm 1970. Trong các ví dụ của chúng ta, khoảng 3 phút trong tổng thời gian được dùng cho việc phân phối khởi đầu các mạch và sắp xếp nội; khoảng $4\frac{1}{2}$ phút được dùng cho phép trộn cuối cùng và tua lại băng đầu ra; và khoảng từ $7\frac{1}{2}$ đến $11\frac{1}{2}$ phút được dành cho các chặng trộn trung gian.

Cho trước sáu băng không thể đọc ngược, phương pháp sắp xếp tốt nhất dưới các giả định của chúng ta là "trộn đa pha tách băng" (ví dụ 4); và đối với các băng có cho phép đọc ngược, phương pháp tốt nhất hóa ra lại là trộn đa pha đọc ngược với cách bố trí phức tạp các mạch giả (ví dụ 7). Sắp xếp dao động (ví dụ 9) bám sát ở vị trí thứ hai. Trong cả hai trường hợp, phép trộn thác nước cung cấp một phương án thay thế đơn giản hơn mà chỉ chậm hơn một chút (các ví dụ 5 và 8). Trong trường hợp đọc thuận, một phép trộn cân bằng trực tiếp (ví dụ 1) lại hiệu quả đến ngạc nhiên, một phần nhờ may mắn trong ví dụ cụ thể này nhưng một phần cũng bởi vì nó tiêu tốn tương đối ít thời gian cho việc tua lại.

Tình hình sẽ thay đổi đôi chút nếu chúng ta có một số lượng băng khả dụng khác.

**Các chương trình sinh bộ sắp xếp (Sort generators).** Trước sự biến thiên rộng lớn của các đặc tính dữ liệu và trang thiết bị, hầu như không thể viết một chương trình sắp xếp ngoại đơn lẻ nào lại thỏa đáng trong hàng loạt ứng dụng khác nhau. Và cũng khá khó để chuẩn bị một chương trình thực sự xử lý các băng một cách hiệu quả. Do đó việc chuẩn bị phần mềm sắp xếp là một công việc đặc biệt đầy thách thức. Một *chương trình sinh bộ sắp xếp* (sort generator) là một chương trình tạo ra mã máy được thiết kế riêng cho các ứng dụng sắp xếp cụ thể,

<!-- [Vol. 3 | Book Page 339 | PDF Page 350] -->

dựa trên các tham số mô tả định dạng dữ liệu và cấu hình phần cứng. Một chương trình như vậy thường được gắn kết với các ngôn ngữ bậc cao như COBOL hoặc PL/I.

Một trong những tính năng thường được cung cấp bởi một chương trình sinh bộ sắp xếp là khả năng chèn "mã riêng" (own coding) của người dùng, tức một dãy các lệnh đặc biệt sẽ được kết hợp vào lượt đầu tiên và lượt cuối cùng của chương trình con sắp xếp. Mã riêng ở lượt đầu tiên thường được dùng để biên tập các bản ghi đầu vào, thường là thu gọn chúng lại hoặc mở rộng chúng ra một chút thành một dạng dễ sắp xếp hơn. Chẳng hạn, giả sử rằng các bản ghi đầu vào cần được sắp xếp trên một khóa dài chín ký tự biểu diễn một ngày tháng theo định dạng tháng-ngày-năm:

$$\text{\texttt{JUL041776\ \ OCT311517\ \ NOV051605\ \ JUL141789\ \ NOV071917}}$$

Ở lượt đầu tiên, mã tháng gồm ba chữ cái có thể được tra cứu trong một bảng, và các mã tháng có thể được thay thế bằng các con số với các trường có trọng số lớn nhất nằm ở bên trái:

$$\text{\texttt{17760704\ \ 15171031\ \ 16051105\ \ 17890714\ \ 19171107}}$$

Việc này làm giảm độ dài bản ghi và làm cho các phép so sánh tiếp theo trở nên đơn giản hơn rất nhiều. (Một mã thậm chí còn gọn hơn nữa cũng có thể được thay thế vào.) Mã riêng ở lượt cuối cùng có thể được dùng để khôi phục lại định dạng ban đầu, và/hoặc thực hiện các thay đổi mong muốn khác đối với tệp, và/hoặc tính một hàm nào đó của các bản ghi đầu ra. Các thuật toán trộn mà chúng ta đã nghiên cứu được tổ chức theo một cách sao cho rất dễ phân biệt lượt cuối cùng với các phép trộn khác. Hãy chú ý rằng khi có mặt mã riêng, phải có ít nhất hai lượt quét qua tệp ngay cả khi tệp đó ban đầu đã có sẵn thứ tự. Mã riêng làm thay đổi kích thước bản ghi có thể gây khó khăn cho phép sắp xếp dao động trong việc gối chồng một số thao tác nhập/xuất của nó.

Các chương trình sinh bộ sắp xếp cũng đảm nhận các chi tiết hệ thống như quy ước nhãn băng, và chúng thường cung cấp các "tổng băm" (hash totals) hoặc các phép kiểm tra khác để đảm bảo rằng không có dữ liệu nào bị mất mát hay biến đổi. Đôi khi còn có các cơ chế dự phòng để tạm dừng việc sắp xếp tại những điểm thuận tiện và tiếp tục chạy lại vào lúc khác. Những chương trình sinh cầu kỳ nhất còn cho phép các bản ghi có độ dài biến đổi động [xem D. J. Waks, *CACM* **6** (1963), 267–272].

**Trộn với ít bộ đệm hơn.** Chúng ta đã thấy rằng $2P + 2$ bộ đệm là đủ để giữ cho các băng chuyển động nhanh chóng trong suốt một phép trộn $P$-đường. Chúng ta hãy khép lại mục này bằng việc thực hiện một phân tích toán học về thời gian trộn khi có *ít hơn* $2P + 2$ bộ đệm hiện diện.

Hai bộ đệm đầu ra rõ ràng là điều đáng mong muốn, bởi vì chúng ta có thể vừa ghi từ một bộ đệm vừa hình thành khối đầu ra kế tiếp trong bộ đệm kia. Do đó chúng ta có thể bỏ qua hoàn toàn câu hỏi về đầu ra, và chỉ tập trung vào đầu vào.

Giả sử có $P + Q$ bộ đệm đầu vào, trong đó $1 \le Q \le P$. Chúng ta sẽ sử dụng mô hình xấp xỉ sau đây cho tình huống này, như được đề xuất bởi L. J. Woodrum [*IBM Systems J.* **9** (1970), 118–144]: Mất một đơn vị thời gian để đọc một khối trên băng. Trong khoảng thời gian này, có xác suất $p_0$ là không có bộ đệm đầu vào nào bị làm rỗng, xác suất $p_1$ là có một bộ đệm bị làm rỗng, xác suất $p_{\ge 2}$ là có từ hai bộ đệm trở lên bị làm rỗng, v.v. Khi hoàn tất một thao tác đọc băng, chúng ta ở vào một trong $Q + 1$ trạng thái:

<!-- [Vol. 3 | Book Page 340 | PDF Page 351] -->

- *Trạng thái $0$.* Có $Q$ bộ đệm đang rỗng; chúng ta bắt đầu đọc một khối vào một trong số chúng từ tệp thích hợp, sử dụng kỹ thuật dự báo đã giải thích ở phần trước của mục này. Sau một đơn vị thời gian, chúng ta chuyển sang trạng thái $1$ với xác suất $p_0$, ngược lại chúng ta vẫn ở lại trạng thái $0$.
- *Trạng thái $1$.* Có $Q - 1$ bộ đệm đang rỗng; chúng ta bắt đầu đọc vào một trong số chúng, dự báo tệp thích hợp. Sau một đơn vị thời gian, chúng ta chuyển sang trạng thái $2$ với xác suất $p_0$, sang trạng thái $1$ với xác suất $p_1$, và về trạng thái $0$ với xác suất $p_{\ge 2}$.
- $\vdots$
- *Trạng thái $Q - 1$.* Có một bộ đệm đang rỗng; chúng ta bắt đầu đọc vào nó, dự báo tệp thích hợp. Sau một đơn vị thời gian, chúng ta chuyển sang trạng thái $Q$ với xác suất $p_0$, sang trạng thái $Q - 1$ với xác suất $p_1$, $\dots$, về trạng thái $1$ với xác suất $p_{Q-1}$, và về trạng thái $0$ với xác suất $p_{\ge Q}$.
- *Trạng thái $Q$.* Tất cả các bộ đệm đều đã được lấp đầy. Việc đọc băng tạm dừng trong trung bình $\mu$ đơn vị thời gian và sau đó chúng ta chuyển về trạng thái $Q - 1$.

Chúng ta bắt đầu ở trạng thái $0$. Mô hình này của tình huống tương ứng với một *quá trình Markov* (xem bài tập 2.3.4.2–26), có thể được phân tích thông qua các hàm sinh theo cách thú vị sau đây: Gọi $z$ là một tham số tùy ý, và giả sử rằng mỗi khi chúng ta có cơ hội đọc từ băng, chúng ta đưa ra quyết định thực hiện việc đọc với xác suất $z$, nhưng quyết định chấm dứt thuật toán với xác suất $1 - z$. Bây giờ gọi $g_Q(z) = \sum_{n \ge 0} a_n^{(Q)} z^n (1 - z)$ là số lần trung bình mà trạng thái $Q$ xảy ra trong một quá trình như vậy; từ đó suy ra rằng $a_n^{(Q)}$ là số lần trung bình mà trạng thái $Q$ xảy ra khi có đúng $n$ khối đã được đọc. Khi đó $n + a_n^{(Q)} \mu$ là tổng thời gian trung bình cho việc nhập cộng với tính toán. Nếu chúng ta có sự gối chồng hoàn hảo, như trong thuật toán $(2P + 2)$ bộ đệm, tổng thời gian sẽ chỉ là $n$ đơn vị, nên $a_n^{(Q)} \mu$ biểu diễn thời gian "đình trệ đọc" (reading hangup).

Gọi $A_{ij}$ là xác suất để chúng ta chuyển từ trạng thái $i$ sang trạng thái $j$ trong quá trình này, với $0 \le i, j \le Q + 1$, trong đó $Q + 1$ là một trạng thái "đã dừng" mới. Chẳng hạn, ma trận $A$ có các dạng sau đây đối với $Q$ nhỏ:

$$\begin{aligned}
Q = 1\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 1 - z \\
1 & 0 & 0 \\
0 & 0 & 0
\end{pmatrix}, \\[6pt]
Q = 2\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 0 & 1 - z \\
p_{\ge 2} z & p_1 z & p_0 z & 1 - z \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix}, \\[6pt]
Q = 3\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 0 & 0 & 1 - z \\
p_{\ge 2} z & p_1 z & p_0 z & 0 & 1 - z \\
p_{\ge 3} z & p_2 z & p_1 z & p_0 z & 1 - z \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0
\end{pmatrix}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 341 | PDF Page 352] -->

Bài tập 2.3.4.2–26(b) cho chúng ta biết rằng $g_Q(z) = \operatorname{cofactor}_{Q 0}(I - A) / \det(I - A)$. Như vậy chẳng hạn khi $Q = 1$ chúng ta có

$$\begin{aligned}
g_1(z) &= \det \begin{pmatrix}
0 & -p_0 z & z - 1 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix} \bigg/ \det \begin{pmatrix}
1 - p_{\ge 1} z & -p_0 z & z - 1 \\
-1 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix} \\
&= \frac{p_0 z}{1 - p_{\ge 1} z - p_0 z} = \frac{p_0 z}{1 - z} = \sum_{n \ge 0} n p_0 z^n (1 - z),
\end{aligned}$$

nên $a_n^{(1)} = n p_0$. Điều này tất nhiên là hiển nhiên *tiên nghiệm* (*a priori*), bởi vì bài toán rất đơn giản khi $Q = 1$. Một tính toán tương tự khi $Q = 2$ (xem bài tập 14) mang lại công thức ít hiển nhiên hơn là

$$a_n^{(2)} = \frac{p_0^2 n}{1 - p_1} - \frac{p_0^2(1 - p_1^n)}{(1 - p_1)^2}. \tag{10}$$

Tổng quát, chúng ta có thể chứng minh rằng $a_n^{(Q)}$ có dạng $\alpha^{(Q)} n + O(1)$ khi $n \to \infty$, trong đó hằng số $\alpha^{(Q)}$ không quá khó tính toán. (Xem bài tập 15.) Hóa ra là $\alpha^{(3)} = p_0^3 / ((1 - p_1)^2 - p_0 p_2)$.

Bản chất của phép trộn làm cho việc giả định rằng $\mu = 1 / P$ và rằng chúng ta có một phân phối nhị thức

$$p_k = \binom{P}{k} \left( \frac{1}{P} \right)^k \left( \frac{P - 1}{P} \right)^{P - k}$$

trở nên khá hợp lý. Chẳng hạn, khi $P = 5$ chúng ta có $p_0 = .32768$, $p_1 = .4096$, $p_2 = .2048$, $p_3 = .0512$, $p_4 = .0064$, và $p_5 = .00032$; do đó $\alpha^{(1)} \approx 0.328$, $\alpha^{(2)} \approx 0.182$, và $\alpha^{(3)} \approx 0.125$. Nói cách khác, nếu chúng ta sử dụng $5 + 3$ bộ đệm đầu vào thay vì $5 + 5$, chúng ta có thể dự kiến thời gian "đình trệ đọc" sẽ tăng thêm khoảng $0.125 / 5 \approx 2.5$ phần trăm.

Tất nhiên mô hình này chỉ là một xấp xỉ rất thô; chúng ta biết rằng khi $Q = P$ thì hoàn toàn không có thời gian đình trệ nào cả, thế nhưng mô hình lại nói rằng có. Thời gian đình trệ đọc tăng thêm đối với $Q$ nhỏ hơn chỉ vừa vặn bù trừ lại phần tiết kiệm chi phí phụ trội thu được nhờ có các khối lớn hơn, vì vậy lược đồ đơn giản với $Q = P$ dường như đã được minh chứng là hợp lý.

### BÀI TẬP

- **1.** $[13]$ Hãy đưa ra một công thức cho số lượng ký tự chính xác trên mỗi cuộn băng, khi mọi khối trên băng đều chứa $n$ ký tự. Giả sử rằng cuộn băng có thể chứa đúng 23000000 ký tự nếu không có các khoảng trống liên khối.

- **2.** $[15]$ Hãy giải thích tại sao bộ đệm đầu tiên dành cho Tệp 2, ở dòng 6 của Hình 84, lại hoàn toàn trống rỗng.

- **3.** $[20]$ Liệu Thuật toán F có hoạt động đúng đắn nếu chỉ có $2P - 1$ bộ đệm đầu vào thay vì $2P$ hay không? Nếu có, hãy chứng minh điều đó; nếu không, hãy đưa ra một ví dụ mà nó thất bại.

- **4.** $[20]$ Có thể thay đổi Thuật toán F như thế nào để nó cũng hoạt động được khi $P = 1$?

- ► **5.** $[21]$ Khi có các khóa bằng nhau hiện diện trên các tệp khác nhau, cần phải hết sức cẩn thận trong quá trình dự báo. Hãy giải thích tại sao, và chỉ ra cách tránh gặp khó khăn bằng cách định nghĩa các thao tác trộn và dự báo của Thuật toán F một cách chính xác hơn.

<!-- [Vol. 3 | Book Page 342 | PDF Page 353] -->

- **6.** $[22]$ Cần thực hiện những thay đổi gì đối với Thuật toán 5.4.3C nhằm chuyển đổi nó thành một thuật toán trộn thác nước *có gối chồng tua lại*, trên $T + 1$ băng?

- ► **7.** $[26]$ Lượt phân phối khởi đầu trong ví dụ 7 của Biểu đồ A tạo ra

$$(A_1 D_1)^{11} \qquad D_1 (A_1 D_1)^{10} \qquad D_1 (A_1 D_1)^9 \qquad D_1 (A_1 D_1)^7$$

  trên các băng 1–4, trong đó $(A_1 D_1)^7$ có nghĩa là $A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1$. Hãy chỉ ra cách chèn thêm các mạch giả $A_0$ và $D_0$ theo một cách "tốt nhất có thể" (theo nghĩa là tổng số lượng các mạch khởi đầu được xử lý trong lúc trộn đạt cực tiểu), đưa phân phối lên thành

$$A(DA)^{14} \qquad (DA)^{28} \qquad (DA)^{26} \qquad (DA)^{22}.$$

  *Gợi ý:* Để bảo toàn tính chẵn lẻ, cần phải chèn nhiều mạch $A_0$ và $D_0$ dưới dạng các cặp liền kề nhau. Các số trộn cho mỗi mạch khởi đầu có thể được tính như trong bài tập 5.4.4–5; có một số sự đơn giản hóa xảy ra bởi vì các mạch liền kề nhau luôn có các số trộn liền kề nhau.

- **8.** $[20]$ Biểu đồ A cho thấy hầu hết các lược đồ phân phối khởi đầu các mạch (ngoại trừ phân phối khởi đầu cho phép trộn thác nước) đều có xu hướng đặt các mạch liên tiếp lên các băng khác nhau. Nếu các mạch liên tiếp đi vào cùng một băng, chúng ta có thể tiết kiệm được thời gian dừng/khởi động; vậy có phải là một ý tưởng hay không nếu sửa đổi các thuật toán phân phối sao cho chúng ít chuyển đổi băng hơn?

- ► **9.** $[22]$ Hãy ước lượng xem thuật toán đa pha đọc ngược sẽ mất bao lâu trong Biểu đồ A, nếu chúng ta sử dụng tất cả $T = 6$ băng để sắp xếp, thay vì $T = 5$ như trong ví dụ 7. Việc tránh sử dụng băng đầu vào có phải là khôn ngoan hay không?

- **10.** $[M23]$ Hãy sử dụng các phép phân tích trong các Mục 5.4.2 và 5.4.3 để chỉ ra rằng độ dài của mỗi lần tua lại trong suốt một phép trộn đa pha hoặc thác nước sáu băng tiêu chuẩn hiếm khi vượt quá khoảng 54 phần trăm tệp (ngoại trừ các lần tua lại khởi đầu và cuối cùng vốn trải dài trên toàn bộ tệp).

- **11.** $[23]$ Bằng cách sửa đổi các mục thích hợp trong Bảng 1, hãy ước lượng xem chín ví dụ đầu tiên của Biểu đồ A sẽ mất bao lâu nếu chúng ta có cơ chế tua lại kết hợp tốc độ thấp/tốc độ cao. Giả sử rằng $\rho = 1$ khi băng đầy chưa tới khoảng một phần tư, và thời gian tua lại đối với các băng đầy hơn xấp xỉ bằng năm giây cộng với thời gian sẽ thu được ứng với $\rho = \frac{1}{5}$. Hãy thay đổi ví dụ 8 sao cho nó sử dụng phép trộn thác nước *có* sao chép, bởi vì việc tua lại rồi đọc thuận chậm hơn so với việc sao chép trong trường hợp này. [*Gợi ý:* Sử dụng kết quả của bài tập 10.]

- **12.** $[40]$ Hãy xét việc phân hoạch sáu băng thành ba cặp băng, với mỗi cặp đóng vai trò như một băng đơn lẻ trong một phép trộn đa pha với $T = 3$. Một băng của mỗi cặp sẽ chứa các khối $1, 3, 5, \dots$ và băng kia sẽ chứa các khối $2, 4, 6, \dots$; bằng cách này về cơ bản chúng ta có thể có hai băng đầu vào và hai băng đầu ra cùng hoạt động tại mọi thời điểm trong lúc trộn, qua đó làm tăng gấp đôi tốc độ trộn trên thực tế.
  - **a)** Hãy tìm một cách thích hợp để mở rộng Thuật toán F cho tình huống này. Cần có bao nhiêu bộ đệm?
  - **b)** Hãy ước lượng tổng thời gian chạy sẽ thu được nếu phương pháp này được sử dụng để sắp xếp 100.000 bản ghi dài 100 ký tự, xét cả hai trường hợp đọc thuận và đọc ngược.

- **13.** $[20]$ Liệu một phép sắp xếp dao động năm băng, như được định nghĩa trong Thuật toán 5.4.5B, có thể được sử dụng để sắp xếp bốn cuộn băng đầy dữ liệu đầu vào, cho đến tận thời điểm của phép trộn cuối cùng hay không?

- **14.** $[M19]$ Hãy suy ra công thức $(10)$.

<!-- [Vol. 3 | Book Page 343 | PDF Page 354] -->

- **15.** $[HM29]$ Chứng minh rằng $g_Q(z) = h_Q(z) / (1 - z)$, trong đó $h_Q(z)$ là một hàm hữu tỷ theo $z$ không có điểm kỳ dị nào nằm bên trong đường tròn đơn vị; từ đó suy ra $a_n^{(Q)} = h_Q(1) n + O(1)$ khi $n \to \infty$. Đặc biệt, hãy chỉ ra rằng

$$h_3(1) = \det \begin{pmatrix}
0 & -p_0 & 0 & 0 \\
0 & 1 - p_1 & -p_0 & 0 \\
0 & -p_2 & 1 - p_1 & -p_0 \\
1 & 0 & 0 & 0
\end{pmatrix} \bigg/ \det \begin{pmatrix}
1 & -p_0 & 0 & 0 \\
1 & 1 - p_1 & -p_0 & 0 \\
1 & -p_2 & 1 - p_1 & -p_0 \\
0 & 0 & -1 & 1
\end{pmatrix}.$$

- **16.** $[41]$ Hãy thực hiện các nghiên cứu chi tiết về bài toán sắp xếp 100.000 bản ghi dài 100 ký tự, vẽ các biểu đồ giống như trong Biểu đồ A, giả sử rằng có 3, 4, hoặc 5 băng khả dụng.
