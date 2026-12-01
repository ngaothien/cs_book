<!-- [Vol. 3 | Book Page 356 | PDF Page 367] -->
# \*5.4.9. Đĩa từ và Trống từ (Disks and Drums)

Cho đến nay chúng ta đã xem xét băng từ như những phương tiện cho sắp xếp ngoại, nhưng các loại thiết bị lưu trữ dung lượng lớn linh hoạt hơn nhìn chung đều có sẵn. Mặc dù các thiết bị "bộ nhớ khối" (bulk memory) hay "lưu trữ truy cập trực tiếp" (direct-access storage) như vậy xuất hiện dưới nhiều hình thức khác nhau, chúng có thể được đặc trưng đại thể bởi các tính chất sau:

<!-- [Vol. 3 | Book Page 357 | PDF Page 368] -->
- i) Bất kỳ phần nào được chỉ định của thông tin lưu trữ đều có thể được truy cập nhanh chóng.
- ii) Các khối gồm những từ máy liên tiếp có thể được truyền nhanh chóng giữa bộ nhớ trong và bộ nhớ ngoài.

Băng từ thỏa mãn (ii) nhưng không thỏa mãn (i), bởi vì phải mất một thời gian dài để đi từ đầu này sang đầu kia của cuộn băng.

Mỗi thiết bị bộ nhớ ngoài đều có những đặc điểm riêng biệt cần được nghiên cứu kỹ lưỡng trước khi viết các chương trình lớn cho nó; nhưng công nghệ thay đổi nhanh đến mức không thể đưa ra ở đây một thảo luận hoàn chỉnh về tất cả các chủng loại phần cứng hiện có. Do đó, chúng ta sẽ chỉ xem xét một số thiết bị bộ nhớ điển hình nhằm minh họa những cách tiếp cận hữu ích cho bài toán sắp xếp.

Một trong những loại bộ nhớ ngoài phổ biến nhất thỏa mãn (i) và (ii) là thiết bị đĩa từ (xem Hình 89). Dữ liệu được lưu giữ trên một số đĩa tròn quay nhanh, phủ vật liệu từ tính; một cần truy cập (access arm) hình răng lược, chứa một hoặc nhiều "đầu đọc/ghi" cho mỗi bề mặt đĩa, được sử dụng để lưu trữ và truy xuất thông tin. Mỗi bề mặt riêng lẻ được chia thành các vòng tròn đồng tâm gọi là *rãnh* (tracks), sao cho toàn bộ một rãnh dữ liệu sẽ đi qua đầu đọc/ghi mỗi khi đĩa hoàn thành một vòng quay. Cần truy cập có thể di chuyển ra vào, dịch chuyển các đầu đọc/ghi từ rãnh này sang rãnh khác; nhưng chuyển động này tiêu tốn thời gian. Một tập hợp các rãnh có thể được đọc hoặc ghi mà không cần định vị lại cần truy cập được gọi là một *trụ* (cylinder). Chẳng hạn, Hình 89 minh họa một ổ đĩa chỉ có một đầu đọc/ghi cho mỗi bề mặt; các vòng tròn màu xám nhạt cho thấy một trong các trụ, bao gồm tất cả các rãnh hiện đang được quét bởi các đầu đọc/ghi.

![Hình 89. Một thiết bị đĩa từ.](../../assets/vol3/fig_05_89_disk_device.png)

**Hình 89.** Một thiết bị đĩa từ.

Để cụ thể hóa các ý tưởng, chúng ta hãy xét các ổ đĩa giả định `MIXTEC`, trong đó

$$\begin{aligned}
1\text{ rãnh (track)} &= 5000\text{ ký tự} \\
1\text{ trụ (cylinder)} &= \phantom{50}20\text{ rãnh} \\
1\text{ ổ đĩa (disk unit)} &= \phantom{5}200\text{ trụ}
\end{aligned}$$

Một ổ đĩa như vậy chứa 20 triệu ký tự, ít hơn một chút so với lượng dữ liệu có thể lưu trữ trên một cuộn băng từ `MIXT` đơn lẻ. Trên một số máy, các rãnh ở gần tâm có ít ký tự hơn các rãnh ở gần vành ngoài; điều này có xu hướng

<!-- [Vol. 3 | Book Page 358 | PDF Page 369] -->
làm cho việc lập trình trở nên phức tạp hơn nhiều, và may mắn thay `MIXTEC` tránh được những rắc rối như vậy. (Xem Mục 5.4.6 để biết thảo luận về băng từ `MIXT`. Cũng như trong mục đó, chúng ta đang nghiên cứu các kỹ thuật cổ điển bằng cách xem xét các đặc trưng máy tính điển hình của đầu những năm 1970; các ổ đĩa hiện đại lớn hơn và nhanh hơn rất nhiều.)

Lượng thời gian cần thiết để đọc hoặc ghi trên một thiết bị đĩa về cơ bản là tổng của ba đại lượng:
- thời gian tìm rãnh (seek time — thời gian để di chuyển cần truy cập đến đúng trụ);
- độ trễ quay (latency time — thời gian chờ đĩa quay cho đến khi đầu đọc/ghi chạm tới đúng điểm cần thiết);
- thời gian truyền (transmission time — thời gian đĩa quay trong khi dữ liệu đi qua đầu đọc/ghi).

Trên các thiết bị `MIXTEC`, thời gian tìm rãnh cần thiết để đi từ trụ $i$ đến trụ $j$ là $25 + \frac{1}{2}|i - j|$ mili-giây. Nếu $i$ và $j$ là các số nguyên được chọn ngẫu nhiên từ 1 đến 200, giá trị trung bình của $|i - j|$ là $2\binom{201}{3}/200^2 \approx 66.7$, nên thời gian tìm rãnh trung bình vào khoảng $60\text{ ms}$. Đĩa `MIXTEC` quay một vòng mất $25\text{ ms}$, vì vậy độ trễ quay trung bình vào khoảng $12.5\text{ ms}$. Thời gian truyền cho $n$ ký tự là $(n/5000) \times 25\text{ ms} = 5n\,\mu\text{s}$. (Tốc độ này nhanh gấp khoảng $3\frac{1}{3}$ lần tốc độ truyền của các băng từ `MIXT` đã được sử dụng trong các ví dụ của Mục 5.4.6.)

Như vậy, những điểm khác biệt chính giữa đĩa `MIXTEC` và băng `MIXT` là:
- a) Băng từ chỉ có thể được truy cập tuần tự.
- b) Từng thao tác đĩa riêng lẻ có xu hướng đòi hỏi chi phí phụ (overhead) lớn hơn đáng kể (thời gian tìm rãnh + độ trễ quay so với thời gian dừng/khởi động).
- c) Tốc độ truyền của đĩa nhanh hơn.

Bằng cách sử dụng các mẫu trộn khéo léo trên băng từ, chúng ta đã có thể bù đắp phần nào cho nhược điểm (a). Mục tiêu của chúng ta bây giờ là nghĩ ra một số thuật toán khéo léo cho sắp xếp trên đĩa nhằm bù đắp cho nhược điểm (b).

**Khắc phục độ trễ quay.** Trước hết, chúng ta hãy xem xét bài toán cực tiểu hóa sự chậm trễ gây ra bởi thực tế là các đĩa không phải lúc nào cũng nằm đúng vị trí khi ta muốn bắt đầu một lệnh vào/ra (I/O). Chúng ta không thể làm cho đĩa quay nhanh hơn, nhưng vẫn có thể áp dụng một số mẹo giúp giảm thiểu hoặc thậm chí loại bỏ hoàn toàn độ trễ quay. Việc bổ sung thêm nhiều cần truy cập rõ ràng sẽ giúp ích, nhưng đó lại là một sửa đổi phần cứng đắt đỏ. Dưới đây là một số ý tưởng về mặt phần mềm:

- Nếu ta đọc hoặc ghi nhiều rãnh của một trụ cùng một lúc, ta sẽ tránh được độ trễ quay (*và* cả thời gian tìm rãnh) trên tất cả các rãnh trừ rãnh đầu tiên. Nhìn chung, ta thường có thể đồng bộ hóa thời gian tính toán với chuyển động của đĩa sao cho một chuỗi các lệnh vào/ra có thể được thực hiện mà không gặp độ trễ quay.
- Hãy xét bài toán đọc một nửa rãnh dữ liệu (Hình 90): Nếu lệnh đọc bắt đầu khi các đầu từ đang ở trục $A$, sẽ không có độ trễ quay, và tổng thời gian để đọc chỉ là thời gian truyền, $\frac{1}{2} \times 25\text{ ms}$. Nếu lệnh bắt đầu khi các đầu từ ở $B$, ta cần $\frac{1}{4}$ vòng quay cho độ trễ quay và $\frac{1}{2}$ vòng cho việc truyền, tổng cộng là $\frac{3}{4} \times 25\text{ ms}$. Trường hợp thú vị nhất xảy ra khi

<!-- [Vol. 3 | Book Page 359 | PDF Page 370] -->
![Hình 90. Phân tích độ trễ quay khi đọc một nửa rãnh.](../../assets/vol3/fig_05_90_latency_half_track.png)

**Hình 90.** Phân tích độ trễ quay khi đọc một nửa rãnh.

các đầu từ ban đầu nằm ở $C$: Với phần cứng và phần mềm thích hợp, ta *không* cần phải lãng phí $\frac{3}{4}$ vòng quay cho độ trễ quay. Việc đọc có thể bắt đầu ngay lập tức vào nửa sau của bộ đệm đầu vào; sau đó, sau một khoảng tạm dừng $\frac{1}{2} \times 25\text{ ms}$, việc đọc có thể tiếp tục vào nửa đầu của bộ đệm, sao cho lệnh hoàn tất khi chạm tới trục $C$ một lần nữa. Theo cách tương tự, ta có thể đảm bảo rằng tổng độ trễ quay cộng với thời gian truyền sẽ không bao giờ vượt quá thời gian của một vòng quay, bất kể vị trí ban đầu của đĩa là ở đâu. Lượng độ trễ quay trung bình được giảm bớt nhờ sơ đồ này từ một nửa vòng quay xuống còn $\frac{1}{2}(1 - x^2)$ vòng quay, nếu ta đang đọc hoặc ghi một phân số $x$ cho trước của một rãnh, với $0 < x \le 1$. Khi toàn bộ một rãnh được đọc hoặc ghi ($x = 1$), kỹ thuật này loại bỏ *tất cả* độ trễ quay.

**Trống từ: Trường hợp không cần tìm rãnh.** Một số thiết bị bộ nhớ ngoài, theo truyền thống được gọi là bộ nhớ trống từ (drum memories), loại bỏ thời gian tìm rãnh bằng cách bố trí một đầu đọc/ghi cho mỗi rãnh. Nếu kỹ thuật của Hình 90 được áp dụng trên các thiết bị như vậy, cả thời gian tìm rãnh lẫn độ trễ quay đều giảm xuống bằng không, miễn là ta luôn đọc hoặc ghi trọn từng rãnh một; đây là tình huống lý tưởng mà trong đó thời gian truyền là yếu tố giới hạn duy nhất.

Chúng ta hãy xét lại ứng dụng ví dụ của Mục 5.4.6, sắp xếp 100.000 bản ghi mỗi bản ghi 100 ký tự, với bộ nhớ trong 100.000 ký tự. Tổng lượng dữ liệu cần sắp xếp lấp đầy một nửa ổ đĩa `MIXTEC`. Thông thường không thể vừa đọc vừa ghi đồng thời trên một ổ đĩa đơn lẻ; chúng ta sẽ giả sử có sẵn hai ổ đĩa để việc đọc và ghi có thể gối lên nhau. Trong lúc này, trên thực tế ta sẽ giả sử rằng các đĩa đó thực chất là các trống từ, chứa 4000 rãnh mỗi rãnh 5000 ký tự, và không tốn thời gian tìm rãnh.

Nên sử dụng thuật toán sắp xếp nào? Phương pháp trộn là một lựa chọn khá tự nhiên; các phương pháp sắp xếp nội khác không dễ thích nghi tốt với việc cài đặt trên đĩa, ngoại trừ các kỹ thuật cơ số của Mục 5.2.5.Những xem xét trong Mục 5.4.7 cho thấy sắp xếp theo cơ số thường kém hơn sắp xếp trộn đối với các ứng dụng đa dụng, bởi vì định lý đối ngẫu của mục đó áp dụng cho cả đĩa từ lẫn băng từ. Tuy nhiên, sắp xếp theo cơ số lại có một lợi thế mạnh mẽ khi các khóa có phân phối đều và nhiều ổ đĩa có thể được sử dụng song song, bởi lẽ một lượt phân phối khởi đầu theo các chữ số có nghĩa nhất của khóa sẽ chia nhỏ công việc thành các bài toán con độc lập không cần giao tiếp thêm với nhau. (Xem, chẳng hạn, R. C. Agarwal, *SIGMOD Record* **25**, 2 (June 1996), 240–246.)

<!-- [Vol. 3 | Book Page 360 | PDF Page 371] -->
Chúng ta sẽ tập trung vào sắp xếp trộn trong phần thảo luận tiếp theo. Để bắt đầu một phép sắp xếp trộn cho bài toán đã nêu, ta có thể sử dụng phương pháp chọn thay thế (replacement selection), với hai bộ đệm đầu vào 5000 ký tự và hai bộ đệm đầu ra 5000 ký tự. Trên thực tế, có thể giảm số lượng này xuống còn *ba* bộ đệm 5000 ký tự, nếu các bản ghi trong bộ đệm đầu vào hiện hành được thay thế bằng các bản ghi đi ra từ cây chọn. Điều đó để lại 85.000 ký tự (850 bản ghi) cho cây chọn, vì vậy một lượt quét qua dữ liệu ví dụ của chúng ta sẽ tạo ra khoảng 60 mạch khởi đầu (initial runs). (Xem Công thức 5.4.6–(3).) Lượt này chỉ mất khoảng 50 giây, nếu ta giả sử thời gian xử lý nội đủ nhanh để theo kịp tốc độ vào/ra, với một bản ghi di chuyển sang bộ đệm đầu ra sau mỗi 500 micro-giây. Nếu dữ liệu đầu vào cần sắp xếp nằm trên băng từ `MIXT` thay vì trống từ, lượt này sẽ chậm hơn, bị chi phối bởi tốc độ băng.

Với hai trống từ và thao tác đọc/ghi trọn rãnh, không khó để thấy rằng tổng thời gian truyền cho phép trộn $P$ đường đạt cực tiểu nếu ta chọn $P$ lớn nhất có thể. Đáng tiếc là ta không thể đơn giản thực hiện phép trộn 60 đường trên tất cả các mạch khởi đầu, vì không đủ chỗ cho 60 bộ đệm trong bộ nhớ. (Một bộ đệm ít hơn 5000 ký tự sẽ làm phát sinh độ trễ quay không mong muốn. Hãy nhớ rằng chúng ta vẫn đang giả vờ sống ở thập niên 1970, khi không gian bộ nhớ trong còn bị hạn chế đáng kể.) Nếu ta thực hiện các phép trộn $P$ đường, chuyển toàn bộ dữ liệu từ trống này sang trống kia sao cho việc đọc và ghi gối lên nhau, số lượt trộn sẽ là $\lceil \log_P 60 \rceil$, vì vậy ta có thể hoàn thành công việc trong hai lượt nếu $8 \le P \le 59$. Giá trị $P$ nhỏ nhất như vậy sẽ làm giảm lượng tính toán nội, nên ta chọn $P = 8$; nếu có 65 mạch khởi đầu được tạo thành thì ta sẽ chọn $P = 9$. Nếu có từ 82 mạch khởi đầu trở lên được tạo thành, ta có thể chọn $P = 10$, nhưng vì chỉ có chỗ cho 18 bộ đệm đầu vào và 2 bộ đệm đầu ra nên sẽ có khả năng xảy ra hiện tượng đình trệ (hangup) trong quá trình trộn (xem Thuật toán 5.4.6F); trong trường hợp như vậy, có thể tốt hơn là thực hiện hai lượt chạy từng phần trên một phần nhỏ dữ liệu nhằm giảm số mạch khởi đầu xuống còn 81 hoặc ít hơn.

Dưới các giả định của chúng ta, cả hai lượt trộn đều sẽ mất khoảng 50 giây, nên toàn bộ quá trình sắp xếp trong tình huống lý tưởng này sẽ hoàn tất chỉ trong 2.5 phút (cộng thêm vài giây cho việc quản lý sổ sách, khởi tạo, v.v.). Con số này nhanh gấp sáu lần so với phép sắp xếp sáu băng tốt nhất được xét trong Mục 5.4.6; lý do của sự tăng tốc này là tốc độ truyền ngoài/trong được cải thiện (nhanh gấp 3.5 lần), bậc trộn cao hơn (ta không thể trộn tám đường trên băng từ trừ khi có từ chín băng trở lên), và thực tế là kết quả đầu ra được để lại trên đĩa (không cần tua lại lần cuối, v.v.). Nếu dữ liệu đầu vào ban đầu và đầu ra đã sắp xếp được yêu cầu phải nằm trên băng từ `MIXT`, còn trống từ chỉ được dùng để trộn, thì thời gian sắp xếp tương ứng sẽ vào khoảng 8.2 phút.

Nếu chỉ có một trống từ thay vì hai, thời gian vào-ra sẽ lâu gấp đôi, vì việc đọc và ghi phải được thực hiện riêng rẽ. (Thực chất, các thao tác vào-ra sẽ mất thời gian *gấp ba lần*, bởi vì ta sẽ ghi đè lên dữ liệu đầu vào ban đầu; trong trường hợp như vậy, để thận trọng ta nên theo sau mỗi lần ghi bằng một thao tác "đọc lại để kiểm tra" (read-back check), phòng khi một số dữ liệu đầu vào bị mất không thể khôi phục nếu phần cứng không cung cấp cơ chế tự động xác minh thông tin đã ghi.) Nhưng một phần thời gian dôi ra này có thể được bù lại vì ta có thể sử dụng các phương pháp lượt chạy từng phần để xử lý một số bản ghi dữ liệu nhiều lần hơn những bản ghi khác. Trường hợp hai

<!-- [Vol. 3 | Book Page 361 | PDF Page 372] -->
trống từ đòi hỏi mọi dữ liệu phải được xử lý một số chẵn lần hoặc một số lẻ lần, nhưng trường hợp một trống từ có thể sử dụng các mẫu trộn tổng quát hơn.

Chúng ta đã nhận xét trong Mục 5.4.4 rằng các mẫu trộn có thể được biểu diễn bằng cây, và thời gian truyền tương ứng với một mẫu trộn tỷ lệ thuận với độ dài đường đi ngoài của cây đó. Chỉ một số cây nhất định (cây $T$-lifo hoặc cây $T$-fifo mạnh) mới có thể được dùng làm các mẫu trộn băng từ hiệu quả, bởi vì một số mạch bị chôn vùi ở giữa cuộn băng khi quá trình trộn diễn ra. Nhưng *trên đĩa từ hoặc trống từ, mọi cây đều xác định các mẫu trộn sử dụng được* miễn là bậc của các nút trong không quá lớn so với kích thước bộ nhớ trong hiện có.

Do đó, ta có thể cực tiểu hóa thời gian truyền bằng cách chọn một cây có độ dài đường đi ngoài nhỏ nhất, chẳng hạn như một cây $P$-phân hoàn chỉnh (complete $P$-ary tree) trong đó $P$ lớn nhất có thể. Theo Công thức 5.4.4–(9), độ dài đường đi ngoài của một cây như vậy bằng

$$qS - \lfloor (P^q - S)/(P - 1) \rfloor, \qquad q = \lceil \log_P S \rceil, \tag{1}$$

nếu có $S$ nút ngoài (lá).

Việc thiết kế một thuật toán trộn theo mẫu cây $P$-phân hoàn chỉnh là đặc biệt dễ dàng. Hãy xem, ví dụ, Hình 91, minh họa trường hợp $P = 3$, $S = 6$. Đầu tiên ta thêm vào các mạch giả (dummy runs), nếu cần, để làm cho $S \equiv 1 \pmod{P - 1}$; sau đó ta kết hợp các mạch theo quy tắc vào-trước-ra-trước (FIFO), ở mỗi giai đoạn trộn $P$ mạch cũ nhất ở đầu hàng đợi thành một mạch duy nhất rồi đặt vào cuối hàng đợi.

![Hình 91. Cây tam phân hoàn chỉnh có sáu lá, và mẫu trộn tương ứng.](../../assets/vol3/fig_05_91_ternary_tree_merge.png)

**Hình 91.** Cây tam phân hoàn chỉnh có sáu lá, và mẫu trộn tương ứng.

Cây $P$-phân hoàn chỉnh mang lại một mẫu tối ưu nếu tất cả các mạch khởi đầu đều có cùng độ dài, nhưng ta thường có thể làm tốt hơn nếu một số mạch dài hơn những mạch khác. Một mẫu tối ưu cho tình huống tổng quát này có thể được xây dựng không mấy khó khăn bằng cách sử dụng phương pháp của Huffman (bài tập 2.3.4.5–10), có thể phát biểu bằng ngôn ngữ trộn như sau: "Đầu tiên thêm $(1 - S) \bmod (P - 1)$ mạch giả có độ dài 0. Sau đó lặp đi lặp lại việc trộn $P$ mạch *ngắn nhất* hiện có lại với nhau cho đến khi chỉ còn lại một mạch duy nhất." Khi tất cả các mạch khởi đầu có cùng độ dài, phương pháp này rút gọn về quy tắc FIFO được mô tả ở trên.

Trong ví dụ 100.000 bản ghi của chúng ta, ta có thể thực hiện trộn chín đường, vì 18 bộ đệm đầu vào và hai bộ đệm đầu ra sẽ vừa khít trong bộ nhớ và Thuật toán 5.4.6F sẽ gối toàn bộ thời gian tính toán. Cây 9-phân hoàn chỉnh với 60 lá tương ứng với một mẫu trộn gồm $1\frac{29}{30}$ lượt, nếu mọi mạch khởi đầu đều có cùng độ dài. Tổng thời gian sắp xếp với một trống từ, có sử dụng kiểm tra đọc lại sau mỗi lần ghi,

<!-- [Vol. 3 | Book Page 362 | PDF Page 373] -->
do đó rơi vào khoảng 7.4 phút. Một giá trị $P$ cao hơn có thể làm giảm nhẹ thời gian chạy này; nhưng tình hình sẽ phức tạp vì "đình trệ đọc" (reading hangup) có thể xảy ra khi các bộ đệm trở nên quá đầy hoặc quá rỗng.

**Ảnh hưởng của thời gian tìm rãnh.** Thảo luận của chúng ta cho thấy việc xây dựng các mẫu trộn tối ưu cho trống từ là tương đối dễ dàng, bởi vì thời gian tìm rãnh và độ trễ quay về cơ bản có thể coi như không tồn tại. Nhưng khi đĩa từ được sử dụng với các bộ đệm nhỏ, ta thường tốn nhiều thời gian để tìm kiếm thông tin hơn là đọc nó, vì vậy thời gian tìm rãnh có ảnh hưởng đáng kể đến chiến lược sắp xếp. Việc giảm bậc trộn $P$ cho phép sử dụng các bộ đệm lớn hơn, nhờ đó cần ít lần tìm rãnh hơn; điều này thường bù đắp được cho thời gian truyền tăng thêm do giá trị $P$ nhỏ hơn đòi hỏi.

Thời gian tìm rãnh phụ thuộc vào quãng đường di chuyển của cần truy cập, và ta có thể cố gắng thu xếp mọi thứ sao cho quãng đường này được cực tiểu hóa. Chẳng hạn, có thể sẽ khôn ngoan nếu sắp xếp các bản ghi bên trong từng trụ trước. Tuy nhiên, việc trộn quy mô lớn đòi hỏi phải nhảy qua lại khá nhiều giữa các trụ (xem bài tập 2). Hơn nữa, khả năng đa chương trình (multiprogramming) của các hệ điều hành hiện đại đồng nghĩa với việc người dùng có xu hướng mất quyền kiểm soát đối với vị trí của các cần truy cập đĩa. Do đó, chúng ta thường có cơ sở chính đáng để giả định rằng mỗi lệnh đĩa đều bao hàm một lần tìm rãnh "ngẫu nhiên".

Mục tiêu của chúng ta là khám phá một mẫu trộn đạt được sự cân bằng tốt nhất giữa thời gian tìm rãnh và thời gian truyền. Vì mục đích này, ta cần một cách nào đó để ước lượng độ tốt của bất kỳ cây cụ thể nào đối với một cấu hình phần cứng cụ thể. Hãy xét, ví dụ, cây trong Hình 92; chúng ta muốn ước tính xem sẽ mất bao lâu để thực hiện phép trộn tương ứng, để từ đó có thể so sánh cây này với các cây khác.

Trong phần thảo luận tiếp theo, chúng ta sẽ đưa ra một số giả định đơn giản về việc trộn trên đĩa nhằm minh họa một số ý tưởng tổng quát. Giả sử rằng (i) mất $72.5 + 0.005n$ mili-giây để đọc hoặc ghi $n$ ký tự; (ii) có sẵn 100.000 ký tự bộ nhớ trong làm bộ nhớ làm việc; (iii) cần trung bình $0.004$ mili-giây thời gian tính toán để truyền mỗi ký tự từ đầu vào sang đầu ra; (iv) *không có sự gối lên nhau* giữa đọc, ghi hoặc tính toán; và (v) kích thước bộ đệm dùng khi xuất đầu ra không nhất thiết phải giống với kích thước bộ đệm dùng để đọc dữ liệu ở lượt tiếp theo. Việc phân tích bài toán sắp xếp dưới những giả định đơn giản này sẽ mang lại cho chúng ta một số hiểu biết sâu sắc khi chuyển sang các tình huống phức tạp hơn.

Nếu thực hiện trộn $P$ đường, ta có thể chia bộ nhớ làm việc bên trong thành $P + 1$ vùng đệm, $P$ vùng cho đầu vào và một vùng cho đầu ra, với $B = 100000/(P + 1)$ ký tự mỗi bộ đệm. Giả sử các tệp đang được trộn chứa tổng cộng $L$ ký tự; khi đó ta sẽ thực hiện xấp xỉ $L/B$ thao tác xuất và khoảng chừng ấy thao tác nhập, nên tổng thời gian trộn dưới các giả định của chúng ta sẽ xấp xỉ

$$2\left(72.5\frac{L}{B} + 0.005L\right) + 0.004L = (0.00145P + 0.01545)L \tag{2}$$

mili-giây.

<!-- [Vol. 3 | Book Page 363 | PDF Page 374] -->
![Hình 92. Một cây có độ dài đường đi ngoài là 16 và độ dài đường đi bậc là 52.](../../assets/vol3/fig_05_92_degree_path_length_tree.png)

**Hình 92.** Một cây có độ dài đường đi ngoài là 16 và độ dài đường đi bậc là 52.

Nói cách khác, một phép trộn $P$ đường trên $L$ ký tự mất khoảng $(\alpha P + \beta)L$ đơn vị thời gian, với các hằng số $\alpha$ và $\beta$ nào đó phụ thuộc vào thời gian tìm rãnh, độ trễ quay, thời gian tính toán và kích thước bộ nhớ. Công thức này dẫn đến một cách thú vị để xây dựng các mẫu trộn tốt cho đĩa từ. Hãy xét Hình 92 làm ví dụ, và giả sử rằng tất cả các mạch khởi đầu (được biểu diễn bằng các nút lá hình vuông) đều có độ dài $L_0$. Khi đó các phép trộn tại nút 9 và nút 10 mỗi phép mất $(2\alpha + \beta)(2L_0)$ đơn vị thời gian, phép trộn tại nút 11 mất $(3\alpha + \beta)(4L_0)$, và phép trộn cuối cùng tại nút 12 mất $(4\alpha + \beta)(8L_0)$. Do đó tổng thời gian trộn lên tới $(52\alpha + 16\beta)L_0$ đơn vị. Hệ số "16" ở đây rất quen thuộc với chúng ta, nó đơn giản là độ dài đường đi ngoài của cây. Tuy nhiên, hệ số "52" của $\alpha$ là một khái niệm mới, mà ta có thể gọi là *độ dài đường đi bậc* (degree path length) của cây; nó là tổng, lấy trên tất cả các nút lá, của bậc các nút trong nằm trên đường đi từ lá đó tới gốc. Chẳng hạn, trong Hình 92 độ dài đường đi bậc là

$$(2 + 4) + (2 + 4) + (3 + 4) + (2 + 3 + 4) + (2 + 3 + 4) + (3 + 4) + (4) + (4) = 52.$$

Nếu $\mathcal{T}$ là một cây bất kỳ, gọi $D(\mathcal{T})$ và $E(\mathcal{T})$ lần lượt là độ dài đường đi bậc và độ dài đường đi ngoài của nó. Phân tích của chúng ta có thể được tóm tắt như sau:

**Định lý H.** *Nếu thời gian cần thiết để thực hiện một phép trộn $P$ đường trên $L$ ký tự có dạng $(\alpha P + \beta)L$, và nếu có $S$ mạch có độ dài bằng nhau cần được trộn, thì mẫu trộn tốt nhất tương ứng với một cây $\mathcal{T}$ sao cho $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ đạt cực tiểu trên tất cả các cây có $S$ lá.* $\blacksquare$

(Định lý này đã hàm chứa ngầm trong một bài báo chưa công bố mà George U. Hubbard trình bày tại Hội nghị Quốc gia ACM vào năm 1963.)

Cho $\alpha$ và $\beta$ là các hằng số cố định; ta sẽ nói một cây là *tối ưu* (optimal) nếu nó có giá trị $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ nhỏ nhất trong số tất cả các cây $\mathcal{T}$ có cùng số lượng lá. Không khó để thấy rằng *mọi cây con của một cây tối ưu đều là cây tối ưu*, và do đó ta có thể xây dựng các cây tối ưu có $n$ lá bằng cách ghép các cây tối ưu có $< n$ lá lại với nhau.

<!-- [Vol. 3 | Book Page 364 | PDF Page 375] -->
**Định lý K.** *Cho dãy số $A_m(n)$ được xác định với $1 \le m \le n$ theo các quy tắc*

$$\begin{aligned}
A_1(1) &= 0; \tag{3} \\
A_m(n) &= \min_{1 \le k \le n/m} \bigl(A_1(k) + A_{m-1}(n - k)\bigr), \qquad \text{với } 2 \le m \le n; \tag{4} \\
A_1(n) &= \min_{2 \le m \le n} \bigl(\alpha mn + \beta n + A_m(n)\bigr), \qquad \text{với } n \ge 2. \tag{5}
\end{aligned}$$

*Khi đó $A_1(n)$ là giá trị cực tiểu của $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ trên tất cả các cây $\mathcal{T}$ có $n$ lá.*

*Chứng minh.* Phương trình (4) suy ra rằng $A_m(n)$ là giá trị cực tiểu của $A_1(n_1) + \cdots + A_1(n_m)$ lấy trên mọi số nguyên dương $n_1, \dots, n_m$ sao cho $n_1 + \cdots + n_m = n$. Kết quả bây giờ suy ra bằng quy nạp theo $n$. $\blacksquare$

Các hệ thức truy hồi (3), (4), (5) cũng có thể được dùng để xây dựng chính các cây tối ưu đó: Gọi $k_m(n)$ là một giá trị mà tại đó đạt được cực tiểu trong định nghĩa của $A_m(n)$. Khi đó ta có thể xây dựng một cây tối ưu có $n$ lá bằng cách nối $m = k_1(n)$ cây con tại gốc; các cây con này là những cây tối ưu có số lá lần lượt là $k_m(n),\, k_{m-1}(n - k_m(n)),\, k_{m-2}(n - k_m(n) - k_{m-1}(n - k_m(n))),\, \dots$.

Ví dụ, Bảng 1 minh họa cách xây dựng này khi $\alpha = \beta = 1$. Một đặc tả gọn nhẹ của các cây tối ưu tương ứng xuất hiện ở bên phải của bảng; chẳng hạn, mục "4:9:9" khi $n = 22$ có nghĩa là một cây tối ưu $\mathcal{T}_{22}$ có 22 lá có thể thu được bằng cách kết hợp $\mathcal{T}_4$, $\mathcal{T}_9$, và $\mathcal{T}_9$ (xem Hình 93). Các cây tối ưu không phải là duy nhất; ví dụ, 5:8:9 cũng tốt ngang bằng 4:9:9.

![Hình 93. Một cách tối ưu để trộn 22 mạch khởi đầu có độ dài bằng nhau, khi alpha = beta trong Định lý H.](../../assets/vol3/fig_05_93_optimum_merge_22_runs.png)

**Hình 93.** Một cách tối ưu để trộn 22 mạch khởi đầu có độ dài bằng nhau, khi $\alpha = \beta$ trong Định lý H. Mẫu này cực tiểu hóa thời gian tìm rãnh, dưới các giả định dẫn đến Phương trình (2) trong bài.

Cách thiết lập công thức (2) của chúng ta cho thấy hệ thức $\alpha \le \beta$ sẽ luôn đúng bất cứ khi nào sử dụng $P + 1$ vùng đệm bằng nhau. Trường hợp giới hạn $\alpha = \beta$, được trình bày trong Bảng 1 và Hình 93, xảy ra khi bản thân thời gian tìm rãnh cần được cực tiểu hóa mà không xét đến thời gian truyền.

Quay trở lại ứng dụng ban đầu của chúng ta, ta vẫn chưa xem xét làm thế nào để có được các mạch khởi đầu ngay từ đầu; khi không có sự gối lên nhau giữa đọc/ghi/tính toán, phương pháp chọn thay thế đánh mất một số lợi thế của nó. Có lẽ chúng ta nên lấp đầy toàn bộ bộ nhớ trong, sắp xếp nó, rồi xuất kết quả; các thao tác nhập và xuất như vậy

<!-- [Vol. 3 | Book Page 365 | PDF Page 376] -->
**Bảng 1**
CÁC ĐẶC TRƯNG CỦA CÂY TỐI ƯU $A_m(n), k_m(n)$ KHI $\alpha = \beta = 1$

| $n$ | $m=1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | Cây | $n$ |
|---:|---|---|---|---|---|---|---|---|---|---|---|---|---|---:|
| 1 | 0,0 | | | | | | | | | | | | — | 1 |
| 2 | 6,2 | 0,1 | | | | | | | | | | | 1:1 | 2 |
| 3 | 12,3 | 6,1 | 0,1 | | | | | | | | | | 1:1:1 | 3 |
| 4 | 20,4 | 12,1 | 6,1 | 0,1 | | | | | | | | | 1:1:1:1 | 4 |
| 5 | 30,5 | 18,2 | 12,1 | 6,1 | 0,1 | | | | | | | | 1:1:1:1:1 | 5 |
| 6 | 42,2 | 24,3 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | | | 3:3 | 6 |
| 7 | 52,3 | 32,3 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | | 1:3:3 | 7 |
| 8 | 62,3 | 40,4 | 30,2 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | 2:3:3 | 8 |
| 9 | 72,3 | 50,4 | 36,3 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | 3:3:3 | 9 |
| 10 | 84,3 | 60,5 | 44,3 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | 3:3:4 | 10 |
| 11 | 96,3 | 72,4 | 52,3 | 42,2 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | 3:4:4 | 11 |
| 12 | 108,3 | 82,4 | 60,4 | 48,3 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | 4:4:4 | 12 |
| 13 | 121,4 | 92,4 | 70,4 | 56,3 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 3:3:3:4 | 13 |
| 14 | 134,4 | 102,5 | 80,4 | 64,3 | 54,2 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 3:3:4:4 | 14 |
| 15 | 147,4 | 114,5 | 90,4 | 72,3 | 60,3 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 3:4:4:4 | 15 |
| 16 | 160,4 | 124,7 | 102,4 | 80,4 | 68,3 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 4:4:4:4 | 16 |
| 17 | 175,4 | 134,8 | 112,4 | 90,4 | 76,3 | 66,2 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 4:4:4:5 | 17 |
| 18 | 190,4 | 144,9 | 122,4 | 100,4 | 84,3 | 72,3 | 66,1 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 4:4:5:5 | 18 |
| 19 | 205,4 | 156,9 | 132,5 | 110,4 | 92,3 | 80,3 | 72,1 | 66,1 | 60,1 | 54,1 | 48,1 | 42,1 | 4:5:5:5 | 19 |
| 20 | 220,4 | 168,9 | 144,4 | 120,5 | 100,4 | 88,3 | 78,2 | 72,1 | 66,1 | 60,1 | 54,1 | 48,1 | 5:5:5:5 | 20 |
| 21 | 236,5 | 180,9 | 154,4 | 132,4 | 110,4 | 96,3 | 84,3 | 78,1 | 72,1 | 66,1 | 60,1 | 54,1 | 4:4:4:4:5 | 21 |
| 22 | 252,3 | 192,10 | 164,4 | 142,4 | 120,4 | 104,3 | 92,3 | 84,1 | 78,1 | 72,1 | 66,1 | 60,1 | 4:9:9 | 22 |
| 23 | 266,3 | 204,11 | 174,5 | 152,4 | 130,4 | 112,3 | 100,3 | 90,2 | 84,1 | 78,1 | 72,1 | 66,1 | 5:9:9 | 23 |
| 24 | 282,3 | 216,12 | 186,5 | 162,5 | 140,4 | 120,4 | 108,3 | 96,3 | 90,1 | 84,1 | 78,1 | 72,1 | 5:9:10 | 24 |
| 25 | 296,3 | 229,12 | 196,7 | 174,4 | 150,5 | 130,4 | 116,3 | 104,3 | 96,1 | 90,1 | 84,1 | 78,1 | 7:9:9 | 25 |

mỗi thao tác có thể được thực hiện chỉ với một lần tìm rãnh. Hoặc có lẽ chúng ta sẽ làm tốt hơn nếu sử dụng, chẳng hạn, 20 phần trăm bộ nhớ làm bộ đệm kết hợp vào/ra, và thực hiện chọn thay thế. Cách này đòi hỏi số lần tìm rãnh nhiều gấp năm lần (tốn thêm khoảng 60 giây!), nhưng nó làm giảm số mạch khởi đầu từ 100 xuống còn 64; mức giảm sẽ còn ấn tượng hơn nữa nếu tệp đầu vào vốn đã khá có thứ tự.

Nếu ta quyết định không sử dụng chọn thay thế, cây tối ưu cho $S = 100$, $\alpha = 0.00145$, $\beta = 0.01545$ [xem (2)] hóa ra lại khá tầm thường: Nó đơn giản là một phép trộn 10 đường, hoàn thành trong hai lượt quét qua dữ liệu. Dành 30 giây cho việc sắp xếp nội (chẳng hạn 100 lần chạy quicksort), lượt phân phối khởi đầu mất khoảng 2.5 phút, và các lượt trộn mỗi lượt mất gần 5 phút, tổng cộng là 12.4 phút. Nếu ta quyết định sử dụng chọn thay thế, cây tối ưu cho $S = 64$ hóa ra cũng kém thú vị không kém (hai lượt trộn 8 đường); lượt phân phối khởi đầu mất khoảng 3.5 phút, các lượt trộn mỗi lượt mất khoảng 4.5 phút, và tổng thời gian ước tính là 12.6 phút. Hãy nhớ rằng cả hai phương pháp này đều từ bỏ hầu như toàn bộ sự gối lên nhau giữa đọc/ghi/tính toán để đổi lấy các bộ đệm lớn hơn nhằm giảm thời gian tìm rãnh. Không có thời gian ước tính nào ở trên bao gồm thời gian có thể cần thiết cho các thao tác kiểm tra đọc lại.

Trong thực tế, lượt trộn cuối cùng có xu hướng khá khác biệt so với các lượt khác; ví dụ, kết quả đầu ra thường được mở rộng và/hoặc ghi ra băng từ. Trong những trường hợp như vậy, mẫu cây cần được chọn bằng cách sử dụng một tiêu chí tối ưu khác tại nút gốc.

<!-- [Vol. 3 | Book Page 366 | PDF Page 377] -->
**\*Xem xét kỹ hơn các cây tối ưu.** Thật thú vị khi khảo sát trường hợp cực đoan $\beta = 0$ trong Định lý H và K, mặc dù các tình huống thực tế thường dẫn đến các tham số có $0 \le \alpha \le \beta$. Cây nào có $n$ lá mà có độ dài đường đi bậc nhỏ nhất có thể? Kỳ lạ thay, hóa ra trộn ba đường lại là tốt nhất.

**Định lý L.** *Độ dài đường đi bậc của một cây có $n$ lá không bao giờ nhỏ hơn*

$$f(n) = \begin{cases}
3qn + 2(n - 3^q), & \text{nếu } 2 \cdot 3^{q-1} \le n \le 3^q; \\
3qn + 4(n - 3^q), & \text{nếu } 3^q \le n \le 2 \cdot 3^q.
\end{cases} \tag{6}$$

*Các cây tam phân $\mathcal{T}_n$ được xác định bởi các quy tắc*

![Công thức (7): Các cây tam phân T_n](../../assets/vol3/fig_05_4_9_eq7_ternary_trees.png)

$$\mathcal{T}_1 = \square, \qquad \mathcal{T}_2 = \text{root}(\square, \square), \qquad \mathcal{T}_n = \text{root}\bigl(\mathcal{T}_{\lfloor n/3 \rfloor}, \mathcal{T}_{\lfloor (n+1)/3 \rfloor}, \mathcal{T}_{\lfloor (n+2)/3 \rfloor}\bigr) \tag{7}$$

*có độ dài đường đi bậc đạt cực tiểu.*

*Chứng minh.* Điều quan trọng cần nhận xét là $f(n)$ là một *hàm lồi* (convex function), cụ thể là

$$f(n + 1) - f(n) \ge f(n) - f(n - 1) \qquad \text{với mọi } n \ge 2. \tag{8}$$

Sự liên quan của tính chất này bắt nguồn từ bổ đề sau đây, vốn đối ngẫu với kết quả của bài tập 2.3.4.5–17.

**Bổ đề C.** *Một hàm $g(n)$ xác định trên các số nguyên dương thỏa mãn*

$$\min_{1 \le k < n} \bigl(g(k) + g(n - k)\bigr) = g(\lfloor n/2 \rfloor) + g(\lceil n/2 \rceil), \qquad n \ge 2, \tag{9}$$

*khi và chỉ khi nó là hàm lồi.*

*Chứng minh.* Nếu $g(n + 1) - g(n) < g(n) - g(n - 1)$ với một $n \ge 2$ nào đó, ta có $g(n + 1) + g(n - 1) < g(n) + g(n)$, mâu thuẫn với (9). Ngược lại, nếu (8) đúng với $g$, và nếu $1 \le k < n - k$, ta có $g(k + 1) + g(n - k - 1) \le g(k) + g(n - k)$ do tính lồi. $\blacksquare$

Phần sau trong chứng minh của Bổ đề C có thể được mở rộng cho bất kỳ $m \ge 2$ nào để chỉ ra rằng

$$\begin{aligned}
\min_{\substack{n_1 + \cdots + n_m = n \\ n_1, \dots, n_m \ge 1}} &\bigl(g(n_1) + \cdots + g(n_m)\bigr) \\
&= g(\lfloor n/m \rfloor) + g(\lfloor (n + 1)/m \rfloor) + \cdots + g(\lfloor (n + m - 1)/m \rfloor) \tag{10}
\end{aligned}$$

bất cứ khi nào $g$ là hàm lồi. Đặt

$$f_m(n) = f(\lfloor n/m \rfloor) + f(\lfloor (n + 1)/m \rfloor) + \cdots + f(\lfloor (n + m - 1)/m \rfloor); \tag{11}$$

chứng minh của Định lý L được hoàn tất bằng cách chứng minh rằng $f_3(n) + 3n = f(n)$ và $f_m(n) + mn \ge f(n)$ với mọi $m \ge 2$. (Xem bài tập 11.) $\blacksquare$

Sẽ rất tuyệt nếu các cây tối ưu luôn có thể được đặc trưng một cách gọn gàng như trong Định lý L. Nhưng những kết quả chúng ta đã thấy cho $\alpha = \beta$ trong Bảng 1 chỉ ra rằng hàm $A_1(n)$ không phải lúc nào cũng lồi. Thực tế, Bảng 1 đủ để bác bỏ hầu hết các giả thuyết đơn giản về cây tối ưu! Tuy nhiên, chúng ta có thể cứu vãn một phần của Định lý L trong trường hợp tổng quát; M. Schlumberger và J. Vuillemin đã chứng minh rằng các bậc trộn *lớn* luôn có thể tránh được:

<!-- [Vol. 3 | Book Page 367 | PDF Page 378] -->
**Định lý M.** *Cho $\alpha$ và $\beta$ như trong Định lý H, tồn tại một cây tối ưu mà trong đó bậc của mọi nút tối đa là*

$$d(\alpha, \beta) = \left\lceil \min_{k \ge 1} \left(k + \left(1 + \frac{1}{k}\right)\left(1 + \frac{\beta}{\alpha}\right)\right) \right\rceil. \tag{12}$$

*Chứng minh.* Giả sử $n_1, \dots, n_m$ là các số nguyên dương sao cho $n_1 + \cdots + n_m = n$, $A(n_1) + \cdots + A(n_m) = A_m(n)$, và $n_1 \le \cdots \le n_m$, đồng thời giả sử rằng $m \ge d(\alpha, \beta) + 1$. Gọi $k$ là giá trị làm cực tiểu hóa (12); chúng ta sẽ chỉ ra rằng

$$\alpha n(m - k) + \beta n + A_{m-k}(n) \le \alpha n m + \beta n + A_m(n), \tag{13}$$

do đó giá trị cực tiểu trong (4) luôn đạt được với một $m \le d(\alpha, \beta)$ nào đó.

Theo định nghĩa, vì $m \ge k + 2$, ta phải có

$$\begin{aligned}
A_{m-k}(n) &\le A_1(n_1 + \cdots + n_{k+1}) + A_1(n_{k+2}) + \cdots + A_1(n_m) \\
&\le \alpha(n_1 + \cdots + n_{k+1})(k + 1) + \beta(n_1 + \cdots + n_{k+1}) + A_1(n_1) + \cdots + A_1(n_m) \\
&= (\alpha(k + 1) + \beta)(n_1 + \cdots + n_{k+1}) + A_m(n) \\
&\le (\alpha(k + 1) + \beta)(k + 1)n/m + A_m(n),
\end{aligned}$$

và (13) suy ra dễ dàng từ đây. (Kiểm tra kỹ chứng minh này cho thấy rằng (12) là cận tốt nhất có thể, theo nghĩa một số cây tối ưu bắt buộc phải có các nút mang bậc $d(\alpha, \beta)$; xem bài tập 13.) $\blacksquare$

Cách xây dựng trong Định lý K cần $O(N^2)$ ô nhớ và $O(N^2 \log N)$ bước để tính $A_m(n)$ với $1 \le m \le n \le N$; Định lý M chỉ ra rằng chỉ cần $O(N)$ ô nhớ và $O(N^2)$ bước. Schlumberger và Vuillemin đã khám phá thêm nhiều tính chất rất thú vị khác của các cây tối ưu [*Acta Informatica* **3** (1973), 25–36]. Hơn nữa, giá trị tiệm cận của $A_1(n)$ có thể được tính ra như trình bày trong bài tập 9.

**\*Một cách khác để cấp phát bộ đệm.** David E. Ferguson [*CACM* **14** (1971), 476–478] đã chỉ ra rằng thời gian tìm rãnh có thể được giảm bớt nếu ta không đặt tất cả các bộ đệm có cùng kích thước. Cùng ý tưởng này cũng đã xuất hiện vào khoảng cùng thời điểm у một số người khác [S. J. Waters, *Comp. J.* **14** (1971), 109–112; Ewing S. Walker, *Software Age* **4** (August–September, 1970), 16–17].

Giả sử chúng ta đang thực hiện phép trộn bốn đường trên các mạch có độ dài bằng nhau là $L_0$, với $M$ ký tự bộ nhớ. Nếu chia bộ nhớ thành các bộ đệm bằng nhau có kích thước $B = M/5$, ta cần khoảng $L_0/B$ lần tìm rãnh trên mỗi tệp đầu vào và $4L_0/B$ lần tìm rãnh cho đầu ra, tổng cộng là $8L_0/B = 40L_0/M$ lần tìm rãnh. Nhưng nếu ta sử dụng bốn bộ đệm đầu vào kích thước $M/6$ và một bộ đệm đầu ra kích thước $M/3$, ta chỉ cần khoảng $4 \times (6L_0/M) + 4 \times (3L_0/M) = 36L_0/M$ lần tìm rãnh! Thời gian truyền là như nhau trong cả hai trường hợp, nên ta không hề mất mát gì qua sự thay đổi này.

Tổng quát, giả sử chúng ta muốn trộn các tệp đã sắp xếp có độ dài $L_1, \dots, L_P$ thành một tệp đã sắp xếp có độ dài

$$L_{P+1} = L_1 + \cdots + L_P,$$

<!-- [Vol. 3 | Book Page 368 | PDF Page 379] -->
và giả sử rằng một bộ đệm có kích thước $B_k$ đang được sử dụng cho tệp thứ $k$. Như vậy

$$B_1 + \cdots + B_P + B_{P+1} = M, \tag{14}$$

trong đó $M$ là tổng kích thước của bộ nhớ trong hiện có. Số lần tìm rãnh sẽ xấp xỉ bằng

$$\frac{L_1}{B_1} + \cdots + \frac{L_P}{B_P} + \frac{L_{P+1}}{B_{P+1}}. \tag{15}$$

Hãy thử cực tiểu hóa đại lượng này dưới điều kiện ràng buộc (14), giả sử để thuận tiện rằng các $B_k$ không nhất thiết phải là số nguyên. Nếu ta tăng $B_j$ thêm $\delta$ và giảm $B_k$ đi cùng một lượng đó, số lần tìm rãnh sẽ thay đổi một lượng là

$$\frac{L_j}{B_j + \delta} - \frac{L_j}{B_j} + \frac{L_k}{B_k - \delta} - \frac{L_k}{B_k} = \left(\frac{L_k}{B_k(B_k - \delta)} - \frac{L_j}{B_j(B_j + \delta)}\right)\delta,$$

vì vậy việc cấp phát có thể được cải thiện nếu $L_j / B_j^2 \ne L_k / B_k^2$. Do đó ta chỉ thu được số lần tìm rãnh nhỏ nhất nếu

$$\frac{L_1}{B_1^2} = \cdots = \frac{L_P}{B_P^2} = \frac{L_{P+1}}{B_{P+1}^2}. \tag{16}$$

Vì giá trị cực tiểu thực sự tồn tại nên nó phải xảy ra khi

$$B_k = \sqrt{L_k}\, M / \bigl(\sqrt{L_1} + \cdots + \sqrt{L_{P+1}}\bigr), \qquad 1 \le k \le P + 1; \tag{17}$$

đây là những giá trị duy nhất của $B_1, \dots, B_{P+1}$ thỏa mãn cả (14) và (16). Thay (17) vào (15) cho ta một công thức khá đơn giản cho tổng số lần tìm rãnh:

$$\bigl(\sqrt{L_1} + \cdots + \sqrt{L_{P+1}}\bigr)^2 / M, \tag{18}$$

có thể đem so sánh với con số $(P + 1)(L_1 + \cdots + L_{P+1})/M$ thu được nếu tất cả các bộ đệm có độ dài bằng nhau. Theo bài tập 1.2.3–31, lượng cải thiện đạt được là

$$\sum_{1 \le j < k \le P+1} \bigl(\sqrt{L_j} - \sqrt{L_k}\bigr)^2 / M.$$

Đáng tiếc là công thức (18) không dễ dàng dẫn đến việc xác định các mẫu trộn tối ưu như trong Định lý K (xem bài tập 14).

**Sử dụng kỹ thuật nối chuỗi (chaining).** M. A. Goetz [*CACM* **6** (1963), 245–248] đã đề xuất một cách thú vị để tránh thời gian tìm rãnh khi xuất dữ liệu, bằng cách nối kết các rãnh riêng lẻ lại với nhau. Ý tưởng của ông đòi hỏi một bộ thủ tục quản lý lưu trữ đĩa khá cầu kỳ, nhưng nó áp dụng được cho nhiều bài toán ngoài sắp xếp, và do đó có thể là một kỹ thuật rất đáng giá cho mục đích sử dụng chung.

Khái niệm này rất đơn giản: Thay vì cấp phát các rãnh một cách tuần tự bên trong các trụ của đĩa, ta nối kết chúng lại với nhau và duy trì các danh sách không gian trống, mỗi danh sách cho một trụ. Khi đến lúc xuất ra một rãnh thông tin, ta ghi nó ngay lên trụ hiện tại (bất kể cần truy cập tình cờ đang ở đâu), trừ khi trụ đó đã đầy. Bằng cách này, thời gian tìm rãnh thường biến mất.

Điểm vướng mắc là ta không thể lưu một mối nối trỏ tới rãnh tiếp theo (link-to-next-track) ngay bên trong bản thân rãnh đó, bởi vì thông tin cần thiết chưa được biết vào đúng thời điểm đó. (Ta có thể lưu một

<!-- [Vol. 3 | Book Page 369 | PDF Page 380] -->
mối nối trỏ tới rãnh trước đó và đọc ngược tệp ở lượt tiếp theo, nếu cách đó phù hợp.) Một bảng chứa địa chỉ nối kết cho các rãnh của mỗi tệp có thể được duy trì riêng biệt, vì nó đòi hỏi không gian tương đối nhỏ. Các danh sách không gian trống có thể được biểu diễn gọn nhẹ bằng cách sử dụng các bảng bit, với 1000 bit xác định trạng thái sẵn sàng hay không sẵn sàng của 1000 rãnh.

**Trở lại kỹ thuật dự báo (Forecasting revisited).** Thuật toán 5.4.6F chỉ ra rằng chúng ta có thể dự báo bộ đệm đầu vào nào của một phép trộn $P$ đường sẽ cạn trước tiên, bằng cách nhìn vào các khóa cuối cùng trong mỗi bộ đệm. Nhờ đó ta có thể vừa đọc vừa tính toán cùng một lúc. Thuật toán đó sử dụng các bộ đệm đầu vào nổi (floating input buffers), không gắn cố định với một tệp cụ thể nào; vì vậy các bộ đệm đều phải có cùng kích thước, và kỹ thuật cấp phát bộ đệm ở trên không thể sử dụng được. Nhưng sự hạn chế về kích thước bộ đệm đồng nhất này không phải là một tổn thất lớn, bởi lẽ máy tính ngày nay có bộ nhớ trong lớn hơn rất nhiều so với trước kia. Ngày nay, một kích thước bộ đệm tự nhiên, chẳng hạn như dung lượng của trọn một rãnh đĩa, thường tự nó hiển hiện rõ ràng.

Do đó, chúng ta hãy hình dung rằng $P$ mạch cần trộn mỗi mạch bao gồm một dãy các *khối* dữ liệu, trong đó mỗi khối (có thể ngoại trừ khối cuối cùng) chứa đúng $B$ bản ghi. D. L. Whitlow và A. Sasson đã phát triển một thuật toán thú vị có tên là SyncSort [*Bằng sáng chế Hoa Kỳ số 4210961* (1980)], cải tiến Thuật toán 5.4.6F ở chỗ chỉ cần ba bộ đệm kích thước $B$ cùng với một vùng nhớ chung (memory pool) chứa $PB$ bản ghi và $PB$ con trỏ. Ngược lại, Thuật toán 5.4.6F đòi hỏi $2P$ bộ đệm đầu vào và 2 bộ đệm đầu ra, nhưng không cần con trỏ.

Ba bộ đệm của SyncSort được bố trí thành một vòng tròn. Khi quá trình trộn diễn ra, máy tính xử lý dữ liệu trong bộ đệm hiện hành, trong khi dữ liệu đầu vào đang được đọc vào bộ đệm tiếp theo và dữ liệu đầu ra đang được ghi từ bộ đệm thứ ba. Nhiều thiết bị đĩa cho phép đọc và ghi đồng thời trong cùng một trụ; thật vậy, việc trộn trên đĩa cho phép ta ghi các mạch mới đè vào chỗ của các mạch mà ta đang đọc. Bằng không, ta có thể sử dụng hai ổ đĩa, một để đọc và một để ghi. Nếu không thể đồng bộ hóa hoàn hảo giữa việc đọc và ghi (chẳng hạn do thời gian tìm rãnh), ta cũng có thể mở rộng vòng tròn lên bốn bộ đệm hoặc nhiều hơn, như trong Hình 26 của Mục 1.4.4.

SyncSort bắt đầu bằng cách đọc khối đầu tiên của mỗi mạch và đưa $PB$ bản ghi này vào vùng nhớ chung. Mỗi bản ghi trong vùng nhớ chung được nối kết tới phần tử kế tiếp của nó trong mạch mà nó thuộc về, ngoại trừ bản ghi cuối cùng trong mỗi khối hiện chưa có phần tử kế tiếp. Khóa nhỏ nhất trong số các khóa ở những bản ghi cuối cùng đó sẽ xác định mạch nào cần được nạp bổ sung trước tiên, vì vậy ta bắt đầu đọc khối thứ hai của mạch đó. Quá trình trộn bắt đầu ngay khi khối thứ hai đó vừa được đọc xong; bằng cách nhìn vào khóa cuối cùng của nó, ta có thể dự báo chính xác khối liên quan tiếp theo, và ta có thể tiếp tục theo cách tương tự để đọc trước (prefetch) chính xác những khối cần thiết cho đầu vào, ngay trước khi cần đến chúng.

Thuật toán trộn SyncSort hoán đổi mỗi bản ghi trong bộ đệm hiện hành với bản ghi đầu ra tiếp theo, cụ thể là bản ghi trong vùng nhớ chung có khóa nhỏ nhất. Cây chọn và các mối nối kế tiếp cũng được cập nhật thích hợp khi ta thực hiện mỗi phép hoán đổi.Một khi chạm tới cuối bộ đệm hiện hành, ta đã sẵn sàng để xoay vòng tròn bộ đệm: Bộ đệm đang đọc trở thành bộ đệm hiện hành, bộ đệm đang ghi được chuyển sang dùng để đọc, và ta bắt đầu ghi từ bộ đệm hiện hành trước đó.

<!-- [Vol. 3 | Book Page 370 | PDF Page 381] -->
**Sử dụng nhiều ổ đĩa.** Các thiết bị đĩa từng có thời rất đồ sộ cả về kích thước lẫn trọng lượng, nhưng chúng đã trở nên nhỏ hơn, nhẹ hơn và rẻ hơn một cách ngoạn mục vào cuối những năm 1980 — mặc dù chúng bắt đầu lưu trữ được nhiều dữ liệu hơn bao giờ hết. Do đó người ta bắt đầu thiết kế các thuật toán cho những cụm từng không thể tưởng tượng nổi gồm 5, 10 hay 50 thiết bị đĩa, hoặc thậm chí cho những trang trại đĩa (disk farms) còn lớn hơn thế.

Một cách dễ dàng để tăng tốc độ khi có thêm các ổ đĩa là sử dụng kỹ thuật *phân dải đĩa* (disk striping) cho các tệp lớn. Giả sử chúng ta có $D$ ổ đĩa, được đánh số $0, 1, \dots, D - 1$, và xét một tệp bao gồm $L$ khối $a_0 a_1 \dots a_{L-1}$. Phân dải tệp này trên $D$ đĩa có nghĩa là ta đặt khối $a_j$ lên đĩa số $j \bmod D$; như vậy, đĩa 0 giữ $a_0 a_D a_{2D} \dots$, đĩa 1 giữ $a_1 a_{D+1} a_{2D+1} \dots$, v.v. Khi đó ta có thể thực hiện $D$ thao tác đọc hoặc ghi đồng thời trên các nhóm $D$ khối $a_0 a_1 \dots a_{D-1}$, $a_D a_{D+1} \dots a_{2D-1}$, $\dots$, được gọi là các *siêu khối* (superblocks). Các khối riêng lẻ của mỗi siêu khối nên nằm trên các trụ tương ứng ở các đĩa khác nhau để thời gian tìm rãnh sẽ giống nhau trên mỗi ổ đĩa. Về bản chất, chúng ta đang hành xử như thể mình có một ổ đĩa duy nhất với các khối và bộ đệm có kích thước $DB$, nhưng các thao tác vào và ra chạy nhanh gấp $D$ lần.

Một cải tiến thanh lịch cho phương pháp phân dải siêu khối có thể được sử dụng khi ta thực hiện trộn 2 đường, hoặc tổng quát là bất cứ khi nào ta muốn đối sánh các bản ghi có khóa bằng nhau trong hai tệp đã được sắp thứ tự theo khóa. Giả sử các khối $a_0 a_1 a_2 \dots$ của tệp thứ nhất được phân dải trên $D$ đĩa như trên, nhưng các khối $b_0 b_1 b_2 \dots$ của tệp kia được phân dải theo chiều ngược lại, với khối $b_j$ nằm trên đĩa $(D - 1 - j) \bmod D$. Ví dụ, nếu $D = 5$, các khối $a_j$ xuất hiện lần lượt trên các đĩa $0, 1, 2, 3, 4, 0, 1, \dots$, trong khi các khối $b_j$ với $j \ge 0$ xuất hiện trên các đĩa $4, 3, 2, 1, 0, 4, 3, \dots$. Gọi $\alpha_j$ là khóa cuối cùng của khối $a_j$ và gọi $\beta_j$ là khóa cuối cùng của khối $b_j$. Bằng cách kiểm tra các $\alpha$ và $\beta$, ta có thể dự báo trình tự mà theo đó ta sẽ muốn đọc các khối dữ liệu; trình tự này, chẳng hạn, có thể là

$$a_0 b_0 a_1 a_2 b_1\ \ a_3 a_4 b_2 a_5 a_6\ \ a_7 a_8 b_3 b_4 b_5\ \ b_6 b_7 b_8 b_9 b_{10}\ \ \dots$$

Các khối này xuất hiện tương ứng trên các đĩa

$$0\ 4\ 1\ 2\ 3\ \ 3\ 4\ 2\ 0\ 1\ \ 2\ 3\ 1\ 0\ 4\ \ 3\ 2\ 1\ 0\ 4\ \ \dots$$

khi $D = 5$, và nếu ta đọc chúng mỗi lần năm khối, ta sẽ lần lượt nhập dữ liệu từ các đĩa $\{0, 4, 1, 2, 3\}$, $\{3, 4, 2, 0, 1\}$, $\{2, 3, 1, 0, 4\}$, $\{3, 2, 1, 0, 4\}$, $\dots$; sẽ không bao giờ xảy ra xung đột khiến ta phải đọc hai khối từ cùng một đĩa tại cùng một thời điểm! Tổng quát, với $D$ đĩa ta có thể đọc mỗi lần $D$ khối mà không bị xung đột, bởi vì nhóm đầu tiên sẽ có $k$ khối $a_0 \dots a_{k-1}$ trên các đĩa từ 0 đến $k - 1$ và $D - k$ khối $b_0 \dots b_{D-k-1}$ trên các đĩa từ $D - 1$ giảm về $k$, với một $k$ nào đó; sau đó ta sẽ ở vào tư thế sẵn sàng để tiếp tục theo đúng cách như vậy nhưng với số hiệu đĩa được dịch chuyển vòng quanh đi $k$ vị trí.

Mẹo này rất quen thuộc với các nhà ảo thuật bài, những người gọi nó là *nguyên lý Gilbreath* (Gilbreath principle); nó được phát minh vào những năm 1960 bởi Norman Gilbreath [xem Martin Gardner, *Mathematical Magic Show* (New York: Knopf, 1977), Chương 7; N. Gilbreath, *Genii* **52** (1989), 743–744]. Chúng ta cần biết các giá trị $\alpha$ và $\beta$ để quyết định xem những khối nào nên được đọc tiếp theo, nhưng thông tin đó chỉ chiếm một phần nhỏ không gian so với các khối $a$ và $b$, và có thể được lưu giữ trong các tệp riêng biệt. Nhờ vậy, ta cần ít bộ đệm hơn để duy trì việc nhập dữ liệu ở tốc độ tối đa (xem bài tập 23).

<!-- [Vol. 3 | Book Page 371 | PDF Page 382] -->
**Phân dải ngẫu nhiên (Randomized striping).** Nếu chúng ta muốn thực hiện trộn $P$ đường với $D$ đĩa khi $P$ và $D$ lớn, ta không thể tiếp tục đọc thông tin đồng thời từ $D$ đĩa mà không bị xung đột trừ khi có một số lượng lớn các bộ đệm, bởi vì không có nguyên lý nào tương tự như nguyên lý Gilbreath khi $P > 2$. Bất kể ta phân bổ các khối của một tệp vào các đĩa như thế nào, vẫn sẽ có khả năng ta phải đọc nhiều khối vào bộ nhớ trước khi sẵn sàng sử dụng chúng, bởi lẽ những khối mà ta thực sự cần có thể tình cờ cùng nằm trên một đĩa.

Giả sử, chẳng hạn, rằng chúng ta muốn thực hiện trộn 8 đường trên 5 đĩa, và giả sử rằng các khối $a_0 a_1 a_2 \dots$, $b_0 b_1 b_2 \dots$, $\dots$, $h_0 h_1 h_2 \dots$ của 8 mạch đã được phân dải với $a_j$ trên đĩa $j \bmod D$, $b_j$ trên đĩa $(j + 1) \bmod D$, $\dots$, $h_j$ trên đĩa $(j + 7) \bmod D$. Ta có thể cần truy cập các khối này theo thứ tự

$$a_0 b_0 c_0 d_0 e_0\, f_0 g_0 h_0 d_1 e_1\, d_2 e_2 d_3 a_1 f_1\, b_1 g_1 a_2 f_2 e_3\, d_4 c_1 h_1 b_2 g_2\, a_3 f_3 e_4 d_5 d_6\, \dots; \tag{19}$$

khi đó chúng xuất hiện trên các đĩa tương ứng là

$$0\ 1\ 2\ 3\ 4\ \, 0\ 1\ 2\ 4\ 0\ \, 0\ 1\ 1\ 1\ 1\ \, 2\ 2\ 2\ 2\ 2\ \, 2\ 3\ 3\ 3\ 3\ \, 3\ 3\ 3\ 3\ 4\ \dots, \tag{20}$$

vì vậy lựa chọn tốt nhất của chúng ta là nhập chúng như sau:

$$\begin{array}{ccccc}
\text{Thời điểm 1} & \text{Thời điểm 2} & \text{Thời điểm 3} & \text{Thời điểm 4} & \text{Thời điểm 5} \\
a_0 b_0 c_0 d_0 e_0 & f_0 g_0 h_0 c_1 d_1 & e_1 e_2 b_1 h_1 d_6 & d_2 d_3 g_1 b_2\,? & ?\,a_1 a_2 g_2\,? \\[6pt]
\end{array}$$
$$\begin{array}{cccc}
\text{Thời điểm 6} & \text{Thời điểm 7} & \text{Thời điểm 8} & \text{Thời điểm 9} \\
?\,f_1 f_2 a_3\,? & ?\,?\,e_3 f_3\,? & ?\,?\,d_4 e_4\,? & ?\,?\,?\,d_5\,?
\end{array} \tag{21}$$

Đến thời điểm chúng ta có thể nhìn tới khối $d_5$, ta đã phải đọc $d_6$ cũng như 15 khối dữ liệu tương lai được ký hiệu bởi "$?$", do sự tắc nghẽn trên đĩa 3. Và ta vẫn chưa xử lý xong bảy bộ đệm chứa phần còn lại của $a_3$, $b_2$, $c_1$, $e_4$, $f_3$, $g_2$, và $b_1$; vì vậy ta sẽ cần không gian bộ đệm cho ít nhất $(16 + 8 + 5)B$ bản ghi đầu vào trong ví dụ cụ thể này.

Cách tiếp cận siêu khối đơn giản đối với phân dải đĩa sẽ tiến hành đọc các khối $a_0 a_1 a_2 a_3 a_4$ tại thời điểm 1, $b_0 b_1 b_2 b_3 b_4$ tại thời điểm 2, $\dots$, $h_0 h_1 h_2 h_3 h_4$ tại thời điểm 8, rồi $d_5 d_6 d_7 d_8 d_9$ tại thời điểm 9 (vì $d_5 d_6 d_7 d_8 d_9$ là siêu khối cần đến tiếp theo), và cứ thế. Sử dụng chiến lược SyncSort, nó sẽ đòi hỏi các bộ đệm cho $(P + 3)DB$ bản ghi và $PDB$ con trỏ trong bộ nhớ. Cách tiếp cận linh hoạt hơn được chỉ ra ở trên có thể được chứng minh là chỉ cần khoảng một nửa không gian bộ đệm đó; nhưng yêu cầu bộ nhớ vẫn xấp xỉ tỷ lệ thuận với $PDB$ khi $P$ và $D$ lớn (xem bài tập 24).

R. D. Barve, E. F. Grove, và J. S. Vitter [*Parallel Computing* **23** (1997), 601–631] đã chỉ ra rằng một sửa đổi nhỏ của cách tiếp cận khối độc lập dẫn đến một thuật toán giữ cho thao tác vào/ra đĩa chạy ở gần tốc độ tối đa trong khi chỉ cần $O(P + D \log D)$ khối bộ đệm thay vì $\Omega(PD)$. Kỹ thuật *phân dải ngẫu nhiên* (randomized striping) của họ đặt khối $j$ của mạch $k$ lên đĩa $(x_k + j) \bmod D$, trong đó $x_k$ là một số nguyên ngẫu nhiên được chọn ngay trước khi mạch $k$ được ghi lần đầu tiên. Thay vì khăng khăng đòi $D$ khối phải liên tục được đọc vào, mỗi khối từ một đĩa, họ đã đưa ra một cơ chế đơn giản để kìm lại khi không có đủ không gian để tiếp tục đọc trước trên một số đĩa nhất định, và họ đã chứng minh rằng phương pháp của mình là tối ưu tiệm cận.

<!-- [Vol. 3 | Book Page 372 | PDF Page 383] -->
Để thực hiện trộn $P$ đường trên $D$ đĩa với phân dải ngẫu nhiên, ta có thể duy trì $2D + P + Q - 1$ bộ đệm đầu vào nổi, mỗi bộ đệm chứa một khối gồm $B$ bản ghi. Dữ liệu đầu vào thường được đọc vào $D$ bộ đệm trong số này, gọi là các *bộ đệm đọc tích cực* (active read buffers), trong khi $P$ bộ đệm khác chứa các khối dẫn đầu mà từ đó các bản ghi hiện đang được trộn; chúng được gọi là các *bộ đệm trộn tích cực* (active merge buffers). $D + Q - 1$ "bộ đệm nháp" (scratch buffers) còn lại hoặc đang trống hoặc chứa dữ liệu đã đọc trước sẽ cần dùng sau này; $Q$ là một tham số không âm có thể được tăng lên nhằm giảm khả năng việc đọc bị kìm lại trên bất kỳ đĩa nào.

Các khối của tất cả các mạch có thể được sắp xếp theo *thứ tự thời gian* (chronological order) như trong (19): Đầu tiên ta liệt kê khối 0 của mỗi mạch, sau đó liệt kê các khối khác bằng cách xác định thứ tự mà các bộ đệm trộn tích cực sẽ bị cạn. Như đã giải thích ở trên, thứ tự này được quyết định bởi các khóa cuối cùng trong mỗi khối, vì vậy ta có thể dễ dàng dự báo những khối nào cần được đọc trước đầu tiên.

Hãy xét lại ví dụ (19), với $P = 8$, $D = 5$, và $Q = 4$. Bây giờ chúng ta sẽ chỉ có $2D + P + Q - 1 = 21$ khối bộ đệm đầu vào để làm việc thay vì 29 khối cần thiết ở trên cho việc đọc ở tốc độ tối đa. Chúng ta sẽ sử dụng các độ lệch (offsets)

$$x_1 = 3,\ x_2 = 1,\ x_3 = 4,\ x_4 = 1,\ x_5 = 0,\ x_6 = 4,\ x_7 = 2,\ x_8 = 1 \tag{22}$$

(được gợi ý bởi các chữ số thập phân của số $\pi$) cho các mạch $a, b, \dots, h$; như vậy các đĩa tương ứng chứa

$$\begin{array}{lccccccccccccccccc}
\text{Đĩa} & \multicolumn{4}{l}{\text{Các khối}} \\
0: & & & e_0 & & & & f_1 & & a_2 & & d_4 c_1 & & & & & \dots \\
1: & b_0 & d_0 & & h_0 & e_1 & & & & & f_2 & & & a_3 & & d_5 & \dots \\
2: & & & g_0 & d_1 & & e_2 & & b_1 & & & & h_1 & & f_3 & & d_6\ \dots \\
3: & a_0 & & & & d_2 & & & & g_1 & & e_3 & & b_2 & & & \dots \\
4: & & c_0 & f_0 & & & & d_3 a_1 & & & & & & g_2 & & e_4 & \dots
\end{array} \tag{23}$$

nếu ta liệt kê các khối của chúng theo thứ tự thời gian. Các độ lệch "ngẫu nhiên" của (22), kết hợp với việc phân dải tuần tự bên trong mỗi mạch, sẽ có xu hướng cực tiểu hóa sự tắc nghẽn của bất kỳ trình tự thời gian cụ thể nào. Quá trình xử lý thực tế giờ đây diễn ra như sau:

$$\begin{array}{lcccc}
& \text{Đọc tích cực} & \text{Trộn tích cực} & \text{Bộ đệm nháp} & \text{Đang đợi} \\
\text{Thời điểm 1} & e_0 b_0 g_0 a_0 c_0 & -\ -\ -\ -\ -\ -\ -\ - & (-\ -\ -\ -\ -\ -\ -\ -) & a_0 \\
\text{Thời điểm 2} & f_1 d_0 d_1 d_2 f_0 & a_0 -\ -\ -\ -\ -\ -\ - & b_0 c_0 (e_0 g_0 -\ -\ -\ -) & d_0 \\
\text{Thời điểm 3} & a_2 h_0 e_2 g_1 d_3 & a_0 b_0 c_0 d_0 -\ -\ -\ - & e_0 f_0 g_0 (d_1 d_2 f_1 -\ -) & h_0 \\
\text{Thời điểm 4} & a_2 e_1 b_1 g_1 a_1 & a_0 b_0 c_0 d_0 e_0 f_0 g_0 h_0 & d_1 (d_2 e_2 d_3 f_1 g_1 a_2 -) & e_1 \\
\text{Thời điểm 5} & d_4 f_2 h_1 e_3 g_2 & a_0 b_0 c_0 d_1 e_1 f_0 g_0 h_0 & d_2 e_2 d_3 a_1 f_1 b_1 g_1 a_2 () & f_2 \\
\text{Thời điểm 6} & c_1 a_3 f_3 b_2 e_4 & a_2 b_1 c_0 d_3 e_2 f_2 g_1 h_0 & e_3 d_4 (h_1 g_2 -\ -\ -\ -) & c_1 \\
\text{Thời điểm 7} & ?\,d_5 d_6\,?\,? & a_2 b_1 c_1 d_4 e_3 f_2 g_1 h_0 & h_1 b_2 g_2 a_3 f_3 e_4 (-\ -) & d_5
\end{array} \tag{24}$$

Tại mỗi đơn vị thời gian, chúng ta đang đợi khối đầu tiên theo thứ tự thời gian mà chưa được trộn và cũng chưa nằm trong bộ đệm nháp; đây là một trong những khối hiện đang được đọc vào một bộ đệm đọc tích cực. Chúng ta giả sử rằng máy tính nhanh hơn rất nhiều so với các ổ đĩa; do đó, tất cả các khối đứng trước khối mà ta đang đợi đều sẽ đi vào quá trình trộn trước khi việc đọc hoàn tất. Chúng ta cũng

<!-- [Vol. 3 | Book Page 373 | PDF Page 384] -->
giả sử rằng có đủ các bộ đệm đầu ra để việc trộn không bị trì hoãn do thiếu chỗ chứa dữ liệu đầu ra (xem bài tập 26). Khi một vòng đọc hoàn tất, khối mà ta đang đợi lập tức được phân loại thành bộ đệm trộn tích cực, và bộ đệm trộn rỗng mà nó thay thế sẽ được dùng cho lượt đọc tích cực tiếp theo. $D - 1$ bộ đệm đọc tích cực còn lại bây giờ đổi chỗ cho $D - 1$ bộ đệm nháp ít quan trọng nhất; các bộ đệm nháp được xếp hạng theo thứ tự thời gian của nội dung bên trong chúng.Ở vòng tiếp theo, ta sẽ đợi khối chưa trộn đầu tiên không có mặt trong các bộ đệm nháp. Bất kỳ bộ đệm nháp nào đứng trước khối đó theo thứ tự thời gian sẽ trở thành một phần của phép trộn tích cực trước chu kỳ đọc tiếp theo, nhưng những bộ đệm khác — được đặt trong ngoặc đơn ở trên — sẽ được chuyển tiếp và vẫn giữ vai trò là bộ đệm nháp ở vòng kế tiếp. Tuy nhiên, tối đa chỉ có $Q$ bộ đệm trong ngoặc đơn có thể được chuyển tiếp, bởi vì ta sẽ cần chuyển đổi $D - 1$ bộ đệm nháp sang trạng thái đọc tích cực ngay sau khi dữ liệu đầu vào sẵn sàng. Bất kỳ bộ đệm nháp dư ra nào đều bị xóa trắng trên thực tế, như thể chúng chưa từng được đọc. Việc xóa trắng này xảy ra tại Thời điểm 4 trong (24): Ta không thể chuyển tiếp cả sáu khối $d_2 e_2 d_3 f_1 g_1 a_2$ sang Thời điểm 5, bởi vì $Q = 4$, nên ta phải đọc lại $g_1$ và $a_2$. Ngoài trường hợp đó ra, các thao tác đọc trong ví dụ này đều diễn ra ở tốc độ tối đa.

Bài tập 29 chứng minh rằng, với bất kỳ trình tự thời gian nào của các mạch cần trộn, phương pháp phân dải ngẫu nhiên sẽ đạt được số lần đọc đĩa tối thiểu trong phạm vi một hệ số $r(D, Q + 2)$ xét theo trung bình, trong đó hàm $r$ được lập bảng trong Bảng 2. Chẳng hạn, nếu $D = 4$ và $Q = 18$, thời gian trung bình để thực hiện phép trộn $P$ đường trên $L$ khối dữ liệu với 4 đĩa và $P + 25$ bộ đệm đầu vào tối đa sẽ bằng thời gian để đọc $r(4, 20)L/D \approx 1.785L/4$ khối trên một đĩa đơn lẻ. Cận trên lý thuyết này khá dè dặt; trong thực tế hiệu năng còn tốt hơn thế, rất gần với thời gian tối ưu $L/4$.

**Bảng 2**
ĐẢM BẢO VỀ HIỆU NĂNG CỦA PHÂN DẢI NGẪU NHIÊN

| | $r(d, d)$ | $r(d, 2d)$ | $r(d, 3d)$ | $r(d, 4d)$ | $r(d, 5d)$ | $r(d, 6d)$ | $r(d, 7d)$ | $r(d, 8d)$ | $r(d, 9d)$ | $r(d, 10d)$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $d = 2$ | 1.500 | 1.500 | 1.499 | 1.467 | 1.444 | 1.422 | 1.393 | 1.370 | 1.353 | 1.339 |
| $d = 4$ | 2.460 | 2.190 | 1.986 | 1.888 | 1.785 | 1.724 | 1.683 | 1.633 | 1.597 | 1.570 |
| $d = 8$ | 3.328 | 2.698 | 2.365 | 2.183 | 2.056 | 1.969 | 1.889 | 1.836 | 1.787 | 1.743 |
| $d = 16$ | 4.087 | 3.103 | 2.662 | 2.434 | 2.277 | 2.156 | 2.067 | 1.997 | 1.933 | 1.890 |
| $d = 32$ | 4.503 | 3.392 | 2.917 | 2.654 | 2.458 | 2.319 | 2.218 | 2.130 | 2.062 | 2.005 |
| $d = 64$ | 5.175 | 3.718 | 3.165 | 2.847 | 2.613 | 2.465 | 2.346 | 2.249 | 2.174 | 2.107 |
| $d = 128$ | 5.431 | 3.972 | 3.356 | 2.992 | 2.759 | 2.603 | 2.459 | 2.358 | 2.273 | 2.201 |
| $d = 256$ | 5.909 | 4.222 | 3.536 | 3.155 | 2.910 | 2.714 | 2.567 | 2.464 | 2.363 | 2.289 |
| $d = 512$ | 6.278 | 4.455 | 3.747 | 3.316 | 3.024 | 2.820 | 2.675 | 2.556 | 2.450 | 2.375 |
| $d = 1024$ | 6.567 | 4.689 | 3.879 | 3.434 | 3.142 | 2.937 | 2.780 | 2.639 | 2.536 | 2.452 |

**Sắp xếp khóa (keysorting) có giúp ích không?** Khi các bản ghi dài còn các khóa lại ngắn, người ta rất dễ bị cám dỗ bởi ý tưởng tạo ra một tệp mới chỉ bao gồm các khóa cùng với một số thứ tự xác định vị trí ban đầu của chúng trong tệp. Sau khi sắp xếp tệp khóa này, ta có thể thay thế các khóa bằng các số liên tiếp $1, 2, \dots$; tệp mới này sau đó có thể được sắp xếp theo vị trí tệp ban đầu và ta sẽ có một đặc tả thuận tiện về cách hoán vị ngược các bản ghi cho bước sắp đặt lại cuối cùng. Về mặt sơ đồ, quá trình này

<!-- [Vol. 3 | Book Page 374 | PDF Page 385] -->
có dạng như sau:

$$\begin{array}{rlcc}
\text{i)} & \text{Tệp ban đầu} & (K_1, I_1)(K_2, I_2) \dots (K_N, I_N) & \text{dài} \\
\text{ii)} & \text{Tệp khóa} & (K_1, 1)(K_2, 2) \dots (K_N, N) & \text{ngắn} \\
\text{iii)} & \text{Đã sắp xếp (ii)} & (K_{p_1}, p_1)(K_{p_2}, p_2) \dots (K_{p_N}, p_N) & \text{ngắn} \\
\text{iv)} & \text{Đã biên tập (iii)} & (1, p_1)(2, p_2) \dots (N, p_N) & \text{ngắn} \\
\text{v)} & \text{Đã sắp xếp (iv)} & (q_1, 1)(q_2, 2) \dots (q_N, N) & \text{ngắn} \\
\text{vi)} & \text{Đã biên tập (i)} & (q_1, I_1)(q_2, I_2) \dots (q_N, I_N) & \text{dài}
\end{array}$$

Ở đây $p_j = k$ khi và chỉ khi $q_k = j$. Hai quá trình sắp xếp ở (iii) và (v) diễn ra tương đối nhanh (thậm chí có thể là sắp xếp nội), bởi vì các bản ghi không dài lắm. Ở giai đoạn (vi), ta đã quy bài toán về việc sắp xếp một tệp mà các khóa của nó đơn giản là các số $\{1, 2, \dots, N\}$; mỗi bản ghi giờ đây chỉ định chính xác nơi nó cần được chuyển tới.

Bài toán sắp đặt lại ở bộ nhớ ngoài còn lại sau giai đoạn (vi) thoạt nhìn có vẻ tầm thường; nhưng thực chất nó lại khá hóc búa, và người ta vẫn chưa tìm ra thuật toán nào thực sự tốt (tốt hơn đáng kể so với việc sắp xếp). Rõ ràng ta có thể thực hiện việc sắp đặt lại trong $N$ bước, di chuyển từng bản ghi một; với $N$ đủ lớn thì cách này tốt hơn mức $N \log N$ của một phương pháp sắp xếp. Nhưng $N$ không bao giờ lớn đến mức đó; tuy nhiên, $N$ lại đủ lớn để khiến cho $N$ lần tìm rãnh trở thành điều không tưởng.

Một phương pháp sắp xếp theo cơ số có thể được sử dụng hiệu quả trên các bản ghi đã biên tập ở (vi), bởi vì các khóa của chúng có phân phối đều hoàn hảo. Trên các máy tính hiện đại, thời gian xử lý cho một phép phân phối tám đường nhanh hơn nhiều so với thời gian xử lý cho một phép trộn tám đường; do đó sắp xếp phân phối có lẽ là thủ tục tốt nhất. (Xem Mục 5.4.7, và xem thêm bài tập 19.)

Mặt khác, có vẻ thật lãng phí khi phải thực hiện một phép sắp xếp đầy đủ sau khi các khóa vốn đã được sắp xếp xong. Một lý do khiến bài toán sắp đặt lại ở bộ nhớ ngoài khó một cách bất ngờ đã được khám phá bởi R. W. Floyd, người đã tìm ra một cận dưới không tầm thường cho số lần tìm rãnh cần thiết để sắp đặt lại các bản ghi trên thiết bị đĩa [*Complexity of Computer Computations* (New York: Plenum, 1972), 105–109].

Thật thuận tiện khi mô tả kết quả của Floyd theo ngôn ngữ của bài toán thang máy ở Mục 5.4.8; nhưng lần này chúng ta muốn tìm một lịch trình thang máy làm cực tiểu hóa số *lần dừng* (stops), thay vì cực tiểu hóa quãng đường di chuyển. Việc cực tiểu hóa số lần dừng không hoàn toàn tương đương một cách chính xác với việc tìm thuật toán sắp đặt lại có số lần tìm rãnh tối thiểu, bởi vì một lần dừng kết hợp cả việc đưa người vào thang máy lẫn đưa người ra khỏi thang máy; nhưng tiêu chí cực tiểu hóa số lần dừng là đủ gần để chỉ ra những ý tưởng cơ bản.

Chúng ta sẽ sử dụng hàm "entropy rời rạc"

$$F(n) = \sum_{1 < k \le n} (\lceil \lg k \rceil + 1) = B(n) + n - 1 = n\lceil \lg n \rceil - 2^{\lceil \lg n \rceil} + n, \tag{25}$$

trong đó $B(n)$ là hàm chèn nhị phân, Công thức 5.3.1–(3). Theo Công thức 5.3.1–(34), $F(n)$ là độ dài đường đi ngoài nhỏ nhất của một cây nhị phân có $n$ lá, và

$$n \lg n \le F(n) \le n \lg n + 0.0861n. \tag{26}$$

<!-- [Vol. 3 | Book Page 375 | PDF Page 386] -->
Vì $F(n)$ là hàm lồi và thỏa mãn $F(n) = n + F(\lfloor n/2 \rfloor) + F(\lceil n/2 \rceil)$, ta biết theo Bổ đề C ở trên rằng

$$F(n) \le F(k) + F(n - k) + n, \qquad \text{với } 0 \le k \le n. \tag{27}$$

Hệ thức này cũng hiển nhiên từ đặc trưng độ dài đường đi ngoài của $F$; đó là sự kiện mấu chốt mà ta cần trong lập luận dưới đây.

Giống như trong Mục 5.4.8, chúng ta sẽ giả sử rằng mỗi tầng chứa $b$ người, thang máy chứa $m$ người, và có $n$ tầng. Gọi $s_{ij}$ là số người hiện đang ở tầng $i$ có đích đến là tầng $j$. *Chỉ số đoàn tụ* (togetherness rating) của bất kỳ cấu hình phân bố người nào trong tòa nhà được định nghĩa là tổng $\sum_{1 \le i, j \le n} F(s_{ij})$.

Ví dụ, giả sử $b = m = n = 6$ và 36 người ban đầu nằm rải rác giữa các tầng như sau:

$$\begin{array}{cccccc}
\texttt{␣␣␣␣␣␣} \\
\texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{28}$$

Thang máy đang trống, đỗ ở tầng 1; "`␣`" biểu thị một chỗ trống. Mỗi tầng chứa một người ứng với mỗi tầng đích khả dĩ, nên tất cả các $s_{ij}$ đều bằng 1 và chỉ số đoàn tụ bằng không. Nếu bây giờ thang máy chở sáu người lên tầng 2, ta có cấu hình

$$\begin{array}{cccccc}
& \texttt{123456} \\
\texttt{␣␣␣␣␣␣} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{29}$$

và chỉ số đoàn tụ trở thành $6F(0) + 24F(1) + 6F(2) = 12$. Giả sử tiếp theo thang máy chở 1, 1, 2, 3, 3, và 4 lên tầng 3:

$$\begin{array}{cccccc}
& & \texttt{112334} \\
\texttt{␣␣␣␣␣␣} & \texttt{245566} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{30}$$

Chỉ số đoàn tụ đã vọt lên mức $4F(2) + 2F(3) = 18$. Khi tất cả mọi người cuối cùng đã được chở đến đúng tầng đích của mình, chỉ số đoàn tụ sẽ là $6F(6) = 96$.

Floyd nhận thấy rằng chỉ số đoàn tụ không bao giờ có thể tăng thêm quá $b + m$ tại mỗi lần dừng, bởi vì một tập gồm $s$ người có cùng đích đến khi nhập chung vào một tập tương tự có kích thước $s'$ sẽ cải thiện chỉ số này một lượng là $F(s + s') - F(s) - F(s') \le s + s'$. Do đó ta có kết quả sau đây.

**Định lý F.** *Gọi $t$ là chỉ số đoàn tụ của một cấu hình ban đầu gồm $bn$ người, theo các định nghĩa ở trên. Thang máy phải thực hiện ít nhất*

$$\lceil (F(b)n - t)/(b + m) \rceil$$

*lần dừng để đưa tất cả họ đến đúng đích.* $\blacksquare$

Chuyển dịch kết quả này sang thuật ngữ đĩa từ, giả sử có $bn$ bản ghi, với $b$ bản ghi mỗi khối, và giả sử bộ nhớ trong có thể chứa $m$ bản ghi cùng một lúc. Mỗi lần đọc đĩa đưa một khối vào bộ nhớ, mỗi lần ghi đĩa lưu trữ một khối, và $s_{ij}$ là số lượng bản ghi trong khối $i$ thuộc về khối $j$. Nếu $n \ge b$, tồn tại những cấu hình ban đầu mà trong đó tất cả các $s_{ij}$ đều $\le 1$; vì vậy $t = 0$ và cần ít nhất $F(b)n/(b + m) \approx (bn \lg b)/m$ thao tác đọc khối để sắp đặt lại

<!-- [Vol. 3 | Book Page 376 | PDF Page 387] -->
các bản ghi. (Hệ số $\lg b$ làm cho cận dưới này trở nên không tầm thường khi $b$ lớn.) Bài tập 17 thiết lập một cận dưới mạnh hơn đáng kể cho trường hợp phổ biến khi $m$ lớn hơn $b$ nhiều.

## BÀI TẬP

**1.** [*M22*] Chính văn đã giải thích một phương pháp mà nhờ đó độ trễ quay trung bình cần thiết để đọc một phân số $x$ của một rãnh được giảm từ $\frac{1}{2}$ xuống còn $\frac{1}{2}(1 - x^2)$ vòng quay. Đây là giá trị nhỏ nhất có thể khi có một cần truy cập. Độ trễ quay trung bình nhỏ nhất tương ứng sẽ là bao nhiêu nếu có *hai* cần truy cập đặt lệch nhau $180^\circ$, giả sử rằng chỉ một cần có thể truyền dữ liệu tại mỗi thời điểm?

**2.** [*M30*] (A. G. Konheim.) Mục đích của bài toán này là khảo sát xem cần truy cập của đĩa phải di chuyển bao xa trong khi trộn các tệp được cấp phát "trực giao" với các trụ. Giả sử có $P$ tệp, mỗi tệp chứa $L$ khối bản ghi, và giả sử rằng khối đầu tiên của mỗi tệp xuất hiện trên trụ 1, khối thứ hai trên trụ 2, v.v. Thứ tự tương đối của các khóa cuối cùng trong mỗi khối chi phối chuyển động của cần truy cập trong quá trình trộn, do đó ta có thể biểu diễn tình huống này theo cách dễ xử lý về mặt toán học như sau: Xét một tập gồm $PL$ cặp có thứ tự

$$\begin{array}{cccc}
(a_{11}, 1) & (a_{21}, 1) & \dots & (a_{P1}, 1) \\
(a_{12}, 2) & (a_{22}, 2) & \dots & (a_{P2}, 2) \\
\vdots & \vdots & & \vdots \\
(a_{1L}, L) & (a_{2L}, L) & \dots & (a_{PL}, L)
\end{array}$$

trong đó tập $\{a_{ij} \mid 1 \le i \le P,\, 1 \le j \le L\}$ bao gồm các số $\{1, 2, \dots, PL\}$ theo một thứ tự nào đó, và trong đó $a_{ij} < a_{i(j+1)}$ với $1 \le j < L$. (Các hàng biểu diễn các trụ, các cột biểu diễn các tệp đầu vào.) Hãy sắp xếp các cặp theo thành phần thứ nhất của chúng và gọi dãy kết quả là $(1, j_1)\,(2, j_2) \dots (PL, j_{PL})$. Chứng minh rằng, nếu mỗi cách chọn trong số $(PL)!/L!^P$ cách chọn các $a_{ij}$ đều có khả năng xảy ra như nhau, thì giá trị trung bình của

$$|j_2 - j_1| + |j_3 - j_2| + \cdots + |j_{PL} - j_{PL-1}|$$

là

$$(L - 1)\left(1 + (P - 1) 2^{2L-2} \bigg/ \binom{2L}{L}\right).$$

[*Gợi ý:* Xem bài tập 5.2.1–14.] Chú ý rằng khi $L \to \infty$, giá trị này tiệm cận bằng $\frac{1}{4}(P - 1)L\sqrt{\pi L} + O(PL)$.

**3.** [*M15*] Giả sử bộ nhớ trong bị giới hạn khiến cho việc trộn 10 đường là không khả thi. Có thể sửa đổi các hệ thức truy hồi (3), (4), (5) như thế nào để $A_1(n)$ là giá trị nhỏ nhất của $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ trên tất cả các cây $\mathcal{T}$ có $n$ lá mà không có nút trong nào có bậc lớn hơn 9?

**► 4.** [*M21*] Xét một dạng cải biên của sơ đồ cấp phát bộ đệm theo căn bậc hai, trong đó tất cả $P$ bộ đệm đầu vào đều có độ dài bằng nhau, nhưng kích thước bộ đệm đầu ra cần được chọn sao cho cực tiểu hóa thời gian tìm rãnh.
- **a)** Hãy thiết lập một công thức tương ứng với (2) cho thời gian chạy của một phép trộn $P$ đường trên $L$ ký tự.
- **b)** Chứng minh rằng cách xây dựng trong Định lý K có thể được sửa đổi để thu được một mẫu trộn tối ưu theo công thức của bạn ở phần (a).

<!-- [Vol. 3 | Book Page 377 | PDF Page 388] -->
**5.** [*M20*] Khi sử dụng hai ổ đĩa sao cho việc đọc trên đĩa này gối lên việc ghi trên đĩa kia, ta không thể sử dụng các mẫu trộn như trong Hình 93 bởi vì một số lá nằm ở mức chẵn và một số lá nằm ở mức lẻ. Hãy chỉ ra cách sửa đổi phép xây dựng của Định lý K nhằm tạo ra các cây tối ưu thỏa mãn ràng buộc là tất cả các lá đều xuất hiện ở mức chẵn hoặc tất cả đều ở mức lẻ.

**► 6.** [*22*] Tìm một cây tối ưu theo nghĩa của bài tập 5, khi $n = 23$ và $\alpha = \beta = 1$. (Bạn có thể dùng máy tính nếu muốn.)

**► 7.** [*M24*] Khi các mạch khởi đầu không có cùng độ dài, mẫu trộn tốt nhất (theo nghĩa của Định lý H) sẽ cực tiểu hóa $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$, trong đó $D(\mathcal{T})$ và $E(\mathcal{T})$ lúc này biểu thị các độ dài đường đi *có trọng số*: Các trọng số $w_1, \dots, w_n$ (tương ứng với độ dài của các mạch khởi đầu) được gắn vào mỗi lá của cây, và các tổng bậc cũng như độ dài đường đi được nhân với các trọng số tương ứng. Ví dụ, nếu $\mathcal{T}$ là cây của Hình 92, ta sẽ có $D(\mathcal{T}) = 6w_1 + 6w_2 + 7w_3 + 9w_4 + 9w_5 + 7w_6 + 4w_7 + 4w_8$, $E(\mathcal{T}) = 2w_1 + 2w_2 + 2w_3 + 3w_4 + 3w_5 + 2w_6 + w_7 + w_8$.

Hãy chứng minh rằng luôn tồn tại một mẫu tối ưu mà trong đó $k$ mạch *ngắn nhất* được trộn trước tiên, với một $k$ nào đó.

**8.** [*49*] Có tồn tại hay không một thuật toán tìm các cây tối ưu cho $\alpha, \beta$ và các trọng số $w_1, \dots, w_n$ cho trước, theo nghĩa của bài tập 7, chỉ mất $O(n^c)$ bước với một hằng số $c$ nào đó?

**9.** [*HM39*] (L. Hyafil, F. Prusker, J. Vuillemin.) Chứng minh rằng, với $\alpha$ và $\beta$ cố định,

$$A_1(n) = \left(\min_{m \ge 2} \frac{\alpha m + \beta}{\log m}\right) n \log n + O(n)$$

khi $n \to \infty$, trong đó số hạng $O(n)$ là $\ge 0$.

**10.** [*HM44*] (L. Hyafil, F. Prusker, J. Vuillemin.) Chứng minh rằng khi $\alpha$ và $\beta$ cố định, $A_1(n) = \alpha mn + \beta n + A_m(n)$ với mọi $n$ đủ lớn, nếu $m$ làm cực tiểu hóa hệ số trong bài tập 9.

**11.** [*M29*] Theo ký hiệu của (6) và (11), hãy chứng minh rằng $f_m(n) + mn \ge f(n)$ với mọi $m \ge 2$ và $n \ge 2$, đồng thời xác định tất cả các giá trị $m$ và $n$ để dấu đẳng thức xảy ra.

**12.** [*25*] Chứng minh rằng, với mọi $n > 0$, tồn tại một cây có $n$ lá và có độ dài đường đi bậc đạt cực tiểu (6), mà tất cả các lá đều nằm ở cùng một mức.

**13.** [*M24*] Chứng minh rằng với $2 \le n \le d(\alpha, \beta)$, trong đó $d(\alpha, \beta)$ được định nghĩa trong (12), mẫu trộn tốt nhất duy nhất theo nghĩa của Định lý H là phép trộn $n$ đường.

**14.** [*40*] Sử dụng phương pháp cấp phát bộ đệm theo căn bậc hai, thời gian tìm rãnh cho mẫu trộn trong Hình 92 sẽ tỷ lệ thuận với $(\sqrt{2} + \sqrt{4} + \sqrt{1} + \sqrt{1} + \sqrt{8})^2 + (\sqrt{1} + \sqrt{1} + \sqrt{2})^2 + (\sqrt{1} + \sqrt{2} + \sqrt{1} + \sqrt{4})^2 + (\sqrt{1} + \sqrt{1} + \sqrt{2})^2$; đây là tổng, lấy trên mỗi nút trong, của $(\sqrt{n_1} + \cdots + \sqrt{n_m} + \sqrt{n_1 + \cdots + n_m})^2$, trong đó các cây con tương ứng của nút đó có $(n_1, \dots, n_m)$ lá. Hãy viết một chương trình máy tính sinh ra các cây có thời gian tìm rãnh tối thiểu với $1, 2, 3, \dots$ lá, dựa trên công thức này.

**15.** [*M22*] Chứng minh rằng Định lý F có thể được cải thiện đôi chút nếu ban đầu thang máy trống và nếu $F(b)n \ne t$: Cần ít nhất $\lceil (F(b)n + m - t)/(b + m) \rceil$ lần dừng trong trường hợp như vậy.

**16.** [*23*] (R. W. Floyd.) Hãy tìm một lịch trình thang máy vận chuyển tất cả mọi người trong (28) đến đúng đích của họ trong tối đa 12 lần dừng. (Cấu hình (29) cho thấy tình trạng sau một lần dừng, chứ không phải hai.)

<!-- [Vol. 3 | Book Page 378 | PDF Page 389] -->
**► 17.** [*HM25*] (R. W. Floyd, 1980.) Chứng minh rằng cận dưới của Định lý F có thể được cải thiện thành

$$\frac{n(b \ln n - \ln b - 1)}{\ln n + b(1 + \ln(1 + m/b))},$$

theo nghĩa là một cấu hình ban đầu nào đó bắt buộc phải đòi hỏi ít nhất chừng ấy lần dừng. [*Gợi ý:* Hãy đếm số cấu hình có thể thu được sau $s$ lần dừng.]

**18.** [*HM26*] Gọi $L$ là cận dưới của bài tập 17. Chứng minh rằng số lần dừng thang máy trung bình cần thiết để đưa tất cả mọi người đến tầng mong muốn của họ ít nhất là $L - 1$, khi $(bn)!$ hoán vị khả dĩ của các hành khách vào $bn$ bàn làm việc đều có khả năng xảy ra như nhau.

**► 19.** [*25*] (B. T. Bennett và A. C. McKellar.) Xét cách tiếp cận sau đây đối với sắp xếp khóa, được minh họa trên một tệp ví dụ có 10 khóa:
- **i)** Tệp ban đầu: $(50, I_0)(08, I_1)(51, I_2)(06, I_3)(90, I_4)(17, I_5)(89, I_6)(27, I_7)(65, I_8)(42, I_9)$
- **ii)** Tệp khóa: $(50, 0)(08, 1)(51, 2)(06, 3)(90, 4)(17, 5)(89, 6)(27, 7)(65, 8)(42, 9)$
- **iii)** Đã sắp xếp (ii): $(06, 3)(08, 1)(17, 5)(27, 7)(42, 9)(50, 0)(51, 2)(65, 8)(89, 6)(90, 4)$
- **iv)** Gán ngăn (xem bên dưới): $(2, 1)(2, 3)(2, 5)(2, 7)(2, 8)(2, 9)(1, 0)(1, 2)(1, 4)(1, 6)$
- **v)** Đã sắp xếp (iv): $(1, 0)(2, 1)(1, 2)(2, 3)(1, 4)(2, 5)(1, 6)(2, 7)(2, 8)(2, 9)$
- **vi)** (i) được phân phối vào các ngăn sử dụng (v):
  - Ngăn 1: $(50, I_0)(51, I_2)(90, I_4)(89, I_6)$
  - Ngăn 2: $(08, I_1)(06, I_3)(17, I_5)(27, I_7)(65, I_8)(42, I_9)$
- **vii)** Kết quả của phép chọn thay thế, đọc ngăn 2 trước, sau đó đến ngăn 1:
  - $(06, I_3)(08, I_1)(17, I_5)(27, I_7)(42, I_9)(50, I_0)(51, I_2)(65, I_8)(89, I_6)(90, I_4)$

Việc gán số hiệu ngăn ở bước (iv) được thực hiện bằng cách chạy *chọn thay thế* trên (iii), *từ phải sang trái*, theo thứ tự *giảm dần* của thành phần thứ hai. Số hiệu ngăn chính là số hiệu mạch. Ví dụ trên sử dụng phép chọn thay thế chỉ với hai phần tử trong cây chọn; cần sử dụng cây có cùng kích thước cho phép chọn thay thế ở cả (iv) lẫn (vii). Chú ý rằng nội dung trong từng ngăn không nhất thiết phải nằm theo thứ tự đã sắp xếp!

Hãy chứng minh rằng phương pháp này sẽ sắp xếp đúng, cụ thể là phép chọn thay thế ở (vii) sẽ chỉ tạo ra duy nhất một mạch. (Kỹ thuật này làm giảm số lượng ngăn cần thiết trong một phép sắp xếp khóa thông thường bằng phân phối, đặc biệt nếu dữ liệu đầu vào vốn đã phần lớn có thứ tự.)

**► 20.** [*25*] Các hệ thống phần cứng/phần mềm hiện đại cung cấp cho lập trình viên một *bộ nhớ ảo* (virtual memory): Các chương trình được viết như thể có một bộ nhớ trong cực lớn, có khả năng chứa toàn bộ dữ liệu. Bộ nhớ này được chia thành các *trang* (pages), mà chỉ một vài trang trong số đó thực sự nằm trong bộ nhớ trong vật lý tại mỗi thời điểm; các trang còn lại nằm trên đĩa từ hoặc trống từ. Lập trình viên không cần phải bận tâm đến những chi tiết như vậy, vì hệ thống sẽ lo liệu mọi thứ; các trang mới sẽ tự động được đưa vào bộ nhớ khi cần.

Có vẻ như sự ra đời của công nghệ bộ nhớ ảo làm cho các phương pháp sắp xếp ngoại trở nên lỗi thời, bởi vì công việc này có thể đơn giản được thực hiện bằng cách sử dụng các kỹ thuật đã phát triển cho sắp xếp nội. Hãy thảo luận về tình huống này; theo những khía cạnh nào thì một phương pháp sắp xếp ngoại được thiết kế chuyên biệt lại có thể tốt hơn việc áp dụng một kỹ thuật phân trang đa dụng cho một phương pháp sắp xếp nội?

**► 21.** [*M15*] Có bao nhiêu khối của một tệp gồm $L$ khối sẽ đi vào đĩa $j$ khi tệp đó được phân dải trên $D$ đĩa?

**22.** [*22*] Nếu bạn đang trộn hai tệp bằng nguyên lý Gilbreath và muốn lưu trữ các khóa $\alpha_j$ cùng với các khối $a$ và các khóa $\beta_j$ cùng với các khối $b$, thì $\alpha_j$ nên được đặt vào khối nào để thông tin này luôn có sẵn ngay khi cần đến?

<!-- [Vol. 3 | Book Page 379 | PDF Page 390] -->
**► 23.** [*20*] Cần bao nhiêu không gian cho các bộ đệm đầu vào để giữ cho dữ liệu đầu vào được đọc liên tục khi thực hiện trộn hai đường bằng (a) phân dải siêu khối? (b) nguyên lý Gilbreath?

**24.** [*M36*] Giả sử $P$ mạch đã được phân dải trên $D$ đĩa sao cho khối $j$ của mạch $k$ xuất hiện trên đĩa $(x_k + j) \bmod D$. Một phép trộn $P$ đường sẽ đọc các khối đó theo một thứ tự thời gian nào đó chẳng hạn như (19). Nếu các nhóm gồm $D$ khối phải được đọc vào liên tục, tại thời điểm $t$ ta sẽ đọc khối thứ $t$ theo thứ tự thời gian được lưu trữ trên mỗi đĩa, như trong (21). Số lượng bản ghi bộ đệm tối thiểu cần có trong bộ nhớ để giữ dữ liệu đầu vào chưa được trộn là bao nhiêu, bất kể thứ tự thời gian là gì? Hãy giải thích cách chọn các độ lệch $x_1, x_2, \dots, x_P$ sao cho số bộ đệm cần thiết trong trường hợp xấu nhất là ít nhất.

**25.** [*23*] Hãy giải lại ví dụ về phân dải ngẫu nhiên trong chính văn cho trường hợp $Q = 3$ thay vì $Q = 4$. Nội dung các bộ đệm nào sẽ xuất hiện thay cho (24)?

**26.** [*26*] Cần bao nhiêu bộ đệm đầu ra để đảm bảo rằng một phép trộn $P$ đường với phân dải ngẫu nhiên sẽ không bao giờ phải tạm dừng vì thiếu chỗ trong bộ nhớ trong để chứa dữ liệu đầu ra mới được trộn? Giả sử rằng thời gian để ghi một khối bằng thời gian để đọc một khối.

**27.** [*HM27*] (*Bài toán chiếm chỗ vòng quanh — The cyclic occupancy problem.*) Giả sử $n$ chiếc bình rỗng được xếp thành một vòng tròn và được gán các số hiệu $0, 1, \dots, n - 1$. Với $k = 1, 2, \dots, p$, ta bỏ $m_k$ quả bóng vào các bình $(X_k + j) \bmod n$ với $j = 0, 1, \dots, m_k - 1$, trong đó các số nguyên $X_k$ được chọn ngẫu nhiên. Gọi $S_n(m_1, \dots, m_p)$ là số quả bóng trong bình 0, và gọi $E_n(m_1, \dots, m_p)$ là kỳ vọng số quả bóng trong chiếc bình đầy nhất.
- **a)** Chứng minh rằng $E_n(m_1, \dots, m_p) \le \sum_{t=1}^m \min\bigl(1, n\Pr(S_n(m_1, \dots, m_p) \ge t)\bigr)$, trong đó $m = m_1 + \cdots + m_p$.
- **b)** Sử dụng bất đẳng thức đuôi, Công thức 1.2.10–(25), để chứng minh rằng

$$E_n(m_1, \dots, m_p) \le \sum_{t=1}^m \min\left(1, \frac{n(1 + \alpha_t/n)^m}{(1 + \alpha_t)^t}\right)$$

  với mọi số thực không âm $\alpha_1, \alpha_2, \dots, \alpha_m$. Những giá trị nào của $\alpha_1, \dots, \alpha_m$ mang lại cận trên tốt nhất?

**28.** [*HM47*] Tiếp tục bài tập 27, liệu $E_n(m_1, \dots, m_p) \ge E_n(m_1 + m_2, m_3, \dots, m_p)$ có đúng không?

**► 29.** [*M30*] Mục đích của bài tập này là thiết lập một cận trên cho thời gian trung bình cần thiết để nhập một dãy khối bất kỳ theo thứ tự thời gian bằng thủ tục phân dải ngẫu nhiên, khi các khối đại diện cho $P$ mạch và $D$ đĩa. Ta nói rằng khối đang được đợi tại mỗi bước thời gian khi thuật toán diễn ra (xem (24)) được "đánh dấu"; như vậy tổng thời gian nhập dữ liệu tỷ lệ thuận với số khối được đánh dấu. Việc đánh dấu chỉ phụ thuộc vào trình tự thời gian của các lần truy cập đĩa (xem (20)).
- **a)** Chứng minh rằng nếu $Q + 1$ khối liên tiếp theo thứ tự thời gian có $N_j$ khối nằm trên đĩa $j$, thì có tối đa $\max(N_0, N_1, \dots, N_{D-1})$ khối trong số đó được đánh dấu.
- **b)** Làm mạnh thêm kết quả của phần (a) bằng cách chỉ ra rằng nó cũng đúng cho $Q + 2$ khối liên tiếp.
- **c)** Bây giờ hãy sử dụng bài toán chiếm chỗ vòng quanh ở bài tập 27 để thu được một cận trên cho thời gian chạy trung bình theo một hàm $r(D, Q + 2)$ như trong Bảng 2, với bất kỳ thứ tự thời gian nào cho trước.

**30.** [*HM30*] Chứng minh rằng hàm $r(d, m)$ của bài tập 29 thỏa mãn $r(d, sd \log d) = 1 + O(1/\sqrt{s})$ với $d$ cố định khi $s \to \infty$.

**31.** [*HM48*] Hãy phân tích phương pháp phân dải ngẫu nhiên để xác định hành vi trung bình thực sự của nó, chứ không chỉ dừng lại ở một cận trên, như một hàm của $P$, $Q$, và $D$. (Ngay cả trường hợp $Q = 0$, vốn cần trung bình $\Theta(L/\sqrt{D})$ chu kỳ đọc, cũng rất thú vị.)
