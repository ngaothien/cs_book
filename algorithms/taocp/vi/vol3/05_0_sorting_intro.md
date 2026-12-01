<!-- [Vol. 3 | Book Page 1 | PDF Page 12] -->

# CHƯƠNG NĂM: SẮP XẾP

> *Không có việc gì khó bắt tay vào làm hơn,*
> *nguy hiểm hơn khi tiến hành, hay bấp bênh hơn về khả năng thành công,*
> *bằng việc đi tiên phong trong công cuộc thiết lập*
> *một trật tự mới cho vạn vật.*
> — NICCOLÒ MACHIAVELLI, *Quân Vương* (*The Prince*, 1513)

> *"Nhưng anh không thể tra cứu hết từng ấy biển số xe*
> *cho kịp giờ được," Drake phản đối.*
> *"Chúng ta không cần phải làm thế, Paul ạ. Chúng ta chỉ việc sắp xếp thành một danh sách*
> *rồi tìm những chỗ trùng lặp."*
> — PERRY MASON, trong *The Case of the Angry Mourner* (1951)

> *Máy tính "Treesort" — Với 'phương pháp tiếp cận bằng máy tính' mới này*
> *để nghiên cứu tự nhiên, bạn có thể nhanh chóng nhận diện hơn 260*
> *loài cây khác nhau của Hoa Kỳ, Alaska, và Canada,*
> *kể cả các loài cọ, cây sa mạc, và các loài cây ngoại lai khác.*
> *Để sắp xếp phân loại, bạn chỉ cần xiên chiếc kim vào.*
> — Danh mục sản phẩm của Công ty Khoa học Edmund (1964)

TRONG CHƯƠNG NÀY chúng ta sẽ nghiên cứu một chủ đề nảy sinh thường xuyên trong lập trình: việc sắp xếp lại các mục dữ liệu theo thứ tự tăng dần hoặc giảm dần. Hãy thử tưởng tượng việc sử dụng một cuốn từ điển sẽ khó khăn đến mức nào nếu các từ của nó không được xếp theo thứ tự bảng chữ cái! Chúng ta sẽ thấy rằng, theo một cách tương tự, thứ tự lưu trữ các mục dữ liệu trong bộ nhớ máy tính thường có ảnh hưởng sâu sắc đến tốc độ và sự đơn giản của các thuật toán thao tác trên những mục dữ liệu đó.

Mặc dù các từ điển tiếng Anh định nghĩa từ "sorting" là quá trình tách biệt hoặc sắp xếp mọi thứ theo lớp hoặc loại, những người lập trình máy tính theo truyền thống lại sử dụng từ này theo một nghĩa chuyên biệt hơn nhiều là dàn xếp mọi thứ theo thứ tự tăng dần hoặc giảm dần. Quá trình này có lẽ nên được gọi là *sắp thứ tự* (*ordering*), chứ không phải là phân loại (*sorting*); nhưng bất kỳ ai cố gọi nó là "ordering" trong tiếng Anh sẽ sớm bị rơi vào sự rối rắm bởi có quá nhiều ý nghĩa khác nhau gắn liền với từ đó. Chẳng hạn, hãy xét câu tiếng Anh sau đây: "Since only two of our tape drives were in working order, I was ordered to order more tape units in short order, in order to order the data several orders of magnitude faster." ("Vì chỉ có hai ổ băng từ của chúng tôi là còn hoạt động tốt [in working order], tôi đã nhận được lệnh [ordered] phải đặt mua [order] thêm các thiết bị băng từ ngay lập tức [in short order], để [in order to] sắp thứ tự [order] dữ liệu nhanh hơn vài bậc độ lớn [orders of magnitude].") Thuật ngữ toán học còn tràn ngập nhiều nghĩa khác nữa của từ "order" (cấp của một nhóm, cấp của một hoán vị, cấp của một điểm rẽ nhánh, các quan hệ thứ tự, v.v. và v.v.). Như vậy chúng ta thấy rằng từ "order" (trật tự) có thể dẫn đến sự hỗn loạn.

Một số người đã gợi ý rằng "sequencing" (tuần tự hóa) sẽ là tên gọi tốt nhất cho quá trình sắp xếp theo thứ tự; nhưng từ này thường có vẻ thiếu mất sắc thái ý nghĩa

<!-- [Vol. 3 | Book Page 2 | PDF Page 13] -->

đúng đắn, đặc biệt là khi có mặt các phần tử bằng nhau, và đôi khi nó lại xung đột với các thuật ngữ khác. Hoàn toàn đúng là bản thân từ "sorting" trong tiếng Anh cũng là một từ bị lạm dụng quá mức ("I was sort of out of sorts after sorting that sort of data" — "Tôi có phần hơi khó ở sau khi sắp xếp loại dữ liệu kiểu đó"), nhưng nó đã được xác lập vững chắc trong ngôn ngữ ngành máy tính. Do đó chúng ta sẽ sử dụng từ "sắp xếp" ("sorting") chủ yếu theo nghĩa hẹp là sắp xếp theo thứ tự, mà không cần phải phân trần thêm nữa.

Một số ứng dụng quan trọng nhất của việc sắp xếp là:

a) *Giải quyết bài toán "tập hợp cùng chỗ" ("togetherness" problem)*, trong đó tất cả các mục có cùng định danh được gom lại gần nhau. Giả sử rằng chúng ta có 10000 mục theo thứ tự tùy ý, nhiều mục trong số đó có giá trị bằng nhau; và giả sử rằng chúng ta muốn sắp xếp lại dữ liệu sao cho tất cả các mục có giá trị bằng nhau xuất hiện ở các vị trí liên tiếp nhau. Đây về cơ bản là bài toán phân loại theo nghĩa cũ của từ "sorting"; và nó có thể được giải quyết dễ dàng bằng cách sắp xếp tệp theo nghĩa mới của từ này, sao cho các giá trị nằm theo thứ tự tăng dần, $v_1 \le v_2 \le \dots \le v_{10000}$. Hiệu quả có thể đạt được trong thủ tục này giải thích tại sao ý nghĩa ban đầu của từ "sorting" lại thay đổi.

b) *Đối sánh các mục trong hai hoặc nhiều tệp.* Nếu một vài tệp đã được sắp xếp theo cùng một thứ tự, ta có thể tìm thấy tất cả các mục khớp nhau chỉ trong một lượt duyệt tuần tự qua chúng, mà không cần phải quay lui. Đây là nguyên lý mà Perry Mason đã sử dụng để giúp phá một vụ án mạng (xem câu trích dẫn ở đầu chương này). Thông thường chúng ta có thể xử lý một danh sách thông tin nhanh nhất bằng cách duyệt nó tuần tự từ đầu đến cuối, thay vì nhảy cóc ngẫu nhiên khắp nơi trong danh sách, trừ khi toàn bộ danh sách đủ nhỏ để nằm gọn trong một bộ nhớ truy cập ngẫu nhiên tốc độ cao. Việc sắp xếp làm cho ta có thể sử dụng phương pháp truy cập tuần tự trên các tệp lớn, như một sự thay thế khả thi cho việc định địa chỉ trực tiếp.

c) *Tìm kiếm thông tin theo các giá trị khóa.* Sắp xếp cũng là một công cụ hỗ trợ đắc lực cho việc tìm kiếm, như chúng ta sẽ thấy trong Chương 6, do đó nó giúp chúng ta làm cho kết quả đầu ra của máy tính trở nên phù hợp hơn cho con người tiếp nhận. Trên thực tế, một bản danh sách đã được sắp xếp theo thứ tự bảng chữ cái thường trông rất đáng tin cậy ngay cả khi các thông tin số đi kèm đã bị tính toán sai.

Mặc dù theo truyền thống việc sắp xếp chủ yếu được sử dụng cho xử lý dữ liệu kinh doanh, nhưng thực chất nó là một công cụ cơ bản mà mọi lập trình viên nên luôn ghi nhớ để sử dụng trong hàng loạt các tình huống đa dạng. Chúng ta đã thảo luận về việc sử dụng nó để rút gọn các công thức đại số, trong bài tập 2.3.2–17. Các bài tập dưới đây minh họa sự đa dạng của các ứng dụng điển hình.

Một trong những hệ thống phần mềm quy mô lớn đầu tiên chứng minh tính linh hoạt của việc sắp xếp là Trình biên dịch Khoa học LARC (LARC Scientific Compiler) được phát triển bởi J. Erdwinn, D. E. Ferguson, và các cộng sự của họ tại Tập đoàn Khoa học Máy tính (Computer Sciences Corporation) vào năm 1960. Trình biên dịch tối ưu hóa này dành cho một ngôn ngữ FORTRAN mở rộng đã sử dụng rất nhiều phép sắp xếp để các thuật toán biên dịch khác nhau được cung cấp các phần liên quan của chương trình nguồn theo một trình tự thuận tiện. Lượt duyệt đầu tiên là một bước quét từ vựng chia mã nguồn FORTRAN thành các từ tố (token) riêng lẻ, mỗi từ tố đại diện cho một định danh hoặc một hằng số hoặc một toán tử, v.v. Mỗi từ tố được gán một vài số thứ tự; khi được sắp xếp theo tên và một số thứ tự thích hợp, tất cả các lần sử dụng của một định danh cho trước đều được gom lại cùng nhau. Các

<!-- [Vol. 3 | Book Page 3 | PDF Page 14] -->

"mục định nghĩa" mà qua đó người dùng chỉ định xem một định danh đại diện cho tên hàm, tham số, hay biến mảng có kích thước được gán các số thứ tự nhỏ, sao cho chúng sẽ xuất hiện đầu tiên trong số các từ tố có cùng một định danh cho trước; điều này giúp dễ dàng kiểm tra các cách sử dụng xung đột và cấp phát bộ nhớ liên quan đến các khai báo `EQUIVALENCE`. Thông tin thu thập được theo cách đó về mỗi định danh bây giờ được đính kèm vào từng từ tố; bằng cách này, không cần phải duy trì bất kỳ "bảng ký hiệu" ("symbol table") nào của các định danh trong bộ nhớ tốc độ cao. Các từ tố đã cập nhật sau đó được sắp xếp theo một số thứ tự khác, về cơ bản đưa chương trình nguồn trở lại thứ tự ban đầu của nó ngoại trừ việc sơ đồ đánh số được thiết kế khéo léo để đưa các biểu thức số học về dạng "tiền tố Ba Lan" ("Polish prefix") thuận tiện hơn. Việc sắp xếp cũng được sử dụng trong các pha sau của quá trình biên dịch, để tạo thuận lợi cho việc tối ưu hóa vòng lặp, để trộn các thông báo lỗi vào bản danh sách mã nguồn, v.v. Tóm lại, trình biên dịch được thiết kế sao cho hầu như toàn bộ quá trình xử lý đều có thể được thực hiện tuần tự từ các tệp được lưu trữ trong một bộ nhớ trống từ phụ trợ, vì các số thứ tự thích hợp đã được gắn vào dữ liệu theo cách sao cho nó có thể được sắp xếp thành nhiều cách bố trí thuận tiện khác nhau.

Các nhà sản xuất máy tính vào những năm 1960 ước tính rằng hơn 25 phần trăm thời gian chạy trên các máy tính của họ được dành cho việc sắp xếp, khi tính gộp tất cả các khách hàng của họ. Trên thực tế, có nhiều cơ sở máy tính mà ở đó tác vụ sắp xếp chiếm tới hơn một nửa thời gian tính toán. Từ những số liệu thống kê này, chúng ta có thể kết luận rằng hoặc (i) có rất nhiều ứng dụng quan trọng của việc sắp xếp, hoặc (ii) nhiều người thực hiện sắp xếp ngay cả khi họ không nên làm vậy, hoặc (iii) các thuật toán sắp xếp kém hiệu quả đã được sử dụng phổ biến. Sự thật thực sự có lẽ bao gồm cả ba khả năng này, nhưng dù sao đi nữa chúng ta cũng có thể thấy rằng việc sắp xếp rất đáng được nghiên cứu nghiêm túc, như một vấn đề thiết thực.

Ngay cả khi việc sắp xếp gần như vô dụng, thì đằng nào cũng sẽ có vô khối lý do xứng đáng để nghiên cứu nó! Các thuật toán tài tình đã được khám phá cho thấy rằng tự thân việc sắp xếp đã là một chủ đề cực kỳ thú vị để khám phá. Nhiều bài toán mở đầy mê hoặc vẫn còn tồn tại trong lĩnh vực này, cũng như khá nhiều bài toán đã được giải quyết.

Từ một góc nhìn rộng hơn, chúng ta cũng sẽ thấy rằng các thuật toán sắp xếp tạo nên một *nghiên cứu điển hình* (*case study*) có giá trị về cách tấn công các bài toán lập trình máy tính nói chung. Nhiều nguyên lý quan trọng của việc thao tác cấu trúc dữ liệu sẽ được minh họa trong chương này. Chúng ta sẽ khảo sát sự tiến hóa của các kỹ thuật sắp xếp khác nhau trong một nỗ lực nhằm chỉ ra làm thế nào các ý tưởng đó được khám phá ra ngay từ đầu. Bằng cách ngoại suy nghiên cứu điển hình này, chúng ta có thể học hỏi được rất nhiều về các chiến lược giúp chúng ta thiết kế các thuật toán tốt cho các bài toán máy tính khác.

Các kỹ thuật sắp xếp cũng cung cấp những minh họa tuyệt vời cho các ý tưởng tổng quát liên quan đến *phân tích thuật toán* — những ý tưởng được sử dụng để xác định các đặc trưng hiệu năng của các thuật toán sao cho có thể đưa ra một sự lựa chọn thông minh giữa các phương pháp cạnh tranh nhau. Những độc giả có thiên hướng toán học sẽ tìm thấy khá nhiều kỹ thuật bổ ích trong chương này để ước lượng tốc độ của các thuật toán máy tính và để giải các hệ thức truy hồi phức tạp. Mặt khác, tài liệu đã được bố trí sao cho những độc giả không có thiên hướng toán học có thể yên tâm bỏ qua các phép tính này.

<!-- [Vol. 3 | Book Page 4 | PDF Page 15] -->

Trước khi tiếp tục, chúng ta nên định nghĩa bài toán của mình rõ ràng hơn một chút, và giới thiệu một số thuật ngữ. Chúng ta được cho $N$ mục dữ liệu

$$R_1, R_2, \dots, R_N$$

cần được sắp xếp; chúng ta sẽ gọi chúng là các *bản ghi* (*records*), và toàn bộ tập hợp gồm $N$ bản ghi sẽ được gọi là một *tệp* (*file*). Mỗi bản ghi $R_j$ có một *khóa* (*key*), $K_j$, chi phối quá trình sắp xếp. Dữ liệu bổ sung, bên cạnh khóa, thường cũng có mặt; "thông tin vệ tinh" phụ thêm này không có ảnh hưởng gì đến việc sắp xếp ngoại trừ việc nó phải được mang theo như một phần của mỗi bản ghi.

Một quan hệ thứ tự "$<$" được xác định trên các khóa sao cho các điều kiện sau đây được thỏa mãn đối với các giá trị khóa bất kỳ $a$, $b$, $c$:
- **i)** Đúng một trong các khả năng $a < b$, $a = b$, $b < a$ là đúng. (Điều này được gọi là luật tam phân — law of trichotomy.)
- **ii)** Nếu $a < b$ và $b < c$, thì $a < c$. (Đây là luật bắc cầu quen thuộc — law of transitivity.)

Các tính chất (i) và (ii) đặc trưng cho khái niệm toán học về *thứ tự tuyến tính* (*linear ordering*), còn được gọi là *thứ tự toàn phần* (*total ordering*). Bất kỳ quan hệ "$<$" nào thỏa mãn hai tính chất này đều có thể được sắp xếp bằng hầu hết các phương pháp sẽ được đề cập trong chương này, mặc dù một số kỹ thuật sắp xếp được thiết kế để chỉ làm việc với các khóa số hoặc khóa chữ cái có thứ tự thông thường.

Mục tiêu của việc sắp xếp là xác định một hoán vị $p(1) p(2) \dots p(N)$ của các chỉ số $\{1, 2, \dots, N\}$ sao cho nó sẽ đưa các khóa về thứ tự không giảm:

$$K_{p(1)} \le K_{p(2)} \le \dots \le K_{p(N)}. \tag{1}$$

Phép sắp xếp được gọi là *ổn định* (*stable*) nếu chúng ta đặt thêm yêu cầu rằng các bản ghi có khóa bằng nhau phải giữ nguyên thứ tự tương đối ban đầu của chúng. Nói cách khác, sắp xếp ổn định có thêm tính chất là

$$p(i) < p(j) \quad \text{bất cứ khi nào} \quad K_{p(i)} = K_{p(j)} \quad \text{và} \quad i < j. \tag{2}$$

Trong một số trường hợp, chúng ta sẽ muốn các bản ghi được sắp xếp lại về mặt vật lý trong bộ nhớ sao cho các khóa của chúng nằm đúng thứ tự. Nhưng trong các trường hợp khác, chỉ cần có một bảng phụ trợ chỉ định hoán vị đó theo một cách nào đó là đủ, sao cho các bản ghi có thể được truy cập theo thứ tự các khóa của chúng.

Một vài phương pháp sắp xếp trong chương này giả định sự tồn tại của một hoặc cả hai giá trị "$\infty$" và "$-\infty$", được định nghĩa tương ứng là lớn hơn hoặc nhỏ hơn tất cả các khóa:

$$-\infty < K_j < \infty, \qquad \text{với } 1 \le j \le N. \tag{3}$$

Những giá trị cực trị như vậy đôi khi được sử dụng làm các khóa nhân tạo hoặc làm các chỉ báo cầm canh (sentinel indicators). Trường hợp dấu bằng bị loại trừ trong $(3)$; nếu dấu bằng có thể xảy ra, các thuật toán có thể được sửa đổi để chúng vẫn hoạt động, nhưng thường phải trả giá bằng sự giảm sút đôi chút về tính thanh lịch và hiệu quả.

Việc sắp xếp nhìn chung có thể được phân loại thành *sắp xếp trong* (*internal sorting*), trong đó các bản ghi được giữ hoàn toàn trong bộ nhớ truy cập ngẫu nhiên tốc độ cao của máy tính, và *sắp xếp ngoài* (*external sorting*), khi có nhiều bản ghi hơn mức có thể chứa một cách thoải mái trong

<!-- [Vol. 3 | Book Page 5 | PDF Page 16] -->

bộ nhớ cùng một lúc. Sắp xếp trong cho phép sự linh hoạt cao hơn trong việc cấu trúc hóa và truy cập dữ liệu, trong khi sắp xếp ngoài chỉ cho chúng ta cách chung sống với những ràng buộc truy cập khá ngặt nghèo.

Thời gian cần thiết để sắp xếp $N$ bản ghi, sử dụng một thuật toán sắp xếp đa dụng tử tế, tỷ lệ xấp xỉ với $N \log N$; chúng ta thực hiện khoảng $\log N$ "lượt duyệt" ("passes") qua dữ liệu. Đây là thời gian tối thiểu có thể đạt được, như chúng ta sẽ thấy trong Mục 5.3.1, nếu các bản ghi nằm theo thứ tự ngẫu nhiên và nếu việc sắp xếp được thực hiện bằng cách so sánh từng cặp khóa. Như vậy nếu chúng ta tăng gấp đôi số lượng bản ghi, sẽ mất thời gian lâu hơn gấp đôi một chút để sắp xếp chúng, khi mọi yếu tố khác đều giữ nguyên. (Thực ra, khi $N$ tiến tới vô cùng, một chỉ báo tốt hơn về thời gian cần thiết để sắp xếp là $N(\log N)^2$, nếu các khóa là phân biệt, vì kích thước của các khóa phải tăng nhanh ít nhất bằng $\log N$; nhưng cho các mục đích thực tế, $N$ không bao giờ thực sự tiến tới vô cùng.)

Mặt khác, nếu các khóa được biết là có phân phối ngẫu nhiên tuân theo một phân phối số liên tục nào đó, chúng ta sẽ thấy rằng việc sắp xếp có thể được hoàn thành trong trung bình $O(N)$ bước.

### BÀI TẬP — Bộ thứ nhất

- **1.** $[M20]$ Hãy chứng minh, từ luật tam phân và luật bắc cầu, rằng hoán vị $p(1) p(2) \dots p(N)$ được xác định *duy nhất* khi phép sắp xếp được giả sử là ổn định.

- **2.** $[21]$ Giả sử rằng mỗi bản ghi $R_j$ trong một tệp nhất định chứa *hai* khóa, một "khóa chính" ("major key") $K_j$ và một "khóa phụ" ("minor key") $k_j$, với một thứ tự tuyến tính $<$ được định nghĩa trên mỗi tập hợp khóa. Khi đó chúng ta có thể định nghĩa *thứ tự từ điển* (*lexicographic order*) giữa các cặp khóa $(K, k)$ theo cách thông thường:

$$(K_i, k_i) < (K_j, k_j) \quad \text{nếu} \quad K_i < K_j \quad \text{hoặc nếu} \quad K_i = K_j \quad \text{và} \quad k_i < k_j.$$

Alice lấy tệp này và sắp xếp nó trước tiên theo các khóa chính, thu được $n$ nhóm bản ghi có các khóa chính bằng nhau trong mỗi nhóm,

$$K_{p(1)} = \dots = K_{p(i_1)} < K_{p(i_1+1)} = \dots = K_{p(i_2)} < \dots < K_{p(i_{n-1}+1)} = \dots = K_{p(i_n)},$$

trong đó $i_n = N$. Sau đó cô sắp xếp từng nhóm trong số $n$ nhóm $R_{p(i_{j-1}+1)}, \dots, R_{p(i_j)}$ theo các khóa phụ của chúng.

Bill lấy cùng tệp ban đầu đó và sắp xếp nó trước tiên theo các khóa phụ; sau đó anh lấy tệp kết quả, và sắp xếp nó theo các khóa chính.

Chris lấy cùng tệp ban đầu đó và thực hiện một phép sắp xếp duy nhất trên nó, sử dụng thứ tự từ điển trên các khóa chính và khóa phụ $(K_j, k_j)$.

Có phải tất cả mọi người đều thu được cùng một kết quả hay không?

- **3.** $[M25]$ Cho $<$ là một quan hệ trên $K_1, \dots, K_N$ thỏa mãn luật tam phân nhưng *không* thỏa mãn luật bắc cầu. Chứng minh rằng ngay cả khi không có luật bắc cầu, vẫn có thể sắp xếp các bản ghi một cách ổn định, đáp ứng các điều kiện $(1)$ và $(2)$; trên thực tế, có ít nhất ba cách sắp xếp thỏa mãn các điều kiện đó!

- ► **4.** $[21]$ Những người biên soạn từ điển thực chất không sử dụng thứ tự từ điển nghiêm ngặt trong các cuốn từ điển, bởi vì chữ hoa và chữ thường phải được xếp xen kẽ nhau. Do đó họ muốn một thứ tự chẳng hạn như sau:

$$\text{a} < \text{A} < \text{aa} < \text{AA} < \text{AAA} < \text{Aachen} < \text{aah} < \dots < \text{zzz} < \text{ZZZ}.$$

Hãy giải thích cách cài đặt thứ tự từ điển này.

<!-- [Vol. 3 | Book Page 6 | PDF Page 17] -->

- ► **5.** $[M28]$ Hãy thiết kế một mã nhị phân cho tất cả các số nguyên không âm sao cho nếu $n$ được mã hóa thành xâu $\rho(n)$ thì ta có $m < n$ khi và chỉ khi $\rho(m)$ nhỏ hơn $\rho(n)$ theo thứ tự từ điển. Hơn nữa, $\rho(m)$ không được là tiền tố của $\rho(n)$ với bất kỳ $m \ne n$ nào. Nếu có thể, độ dài của $\rho(n)$ nên nhiều nhất là $\lg n + O(\log \log n)$ với mọi $n$ lớn. (Một bộ mã như vậy rất hữu ích nếu chúng ta muốn sắp xếp các văn bản trộn lẫn cả chữ và số, hoặc nếu chúng ta muốn ánh xạ các bảng chữ cái lớn tùy ý thành các xâu nhị phân.)

- **6.** $[15]$ Anh B. C. Dull (một lập trình viên `MIX`) muốn biết liệu số được lưu trong ô nhớ `A` là lớn hơn, nhỏ hơn, hay bằng số được lưu trong ô nhớ `B`. Vì vậy anh ta đã viết "`LDA A; SUB B`" rồi kiểm tra xem thanh ghi A là dương, âm, hay bằng không. Anh ta đã mắc phải sai lầm nghiêm trọng gì, và lẽ ra anh ta nên làm gì thay vì thế?

- **7.** $[17]$ Hãy viết một chương trình con `MIX` để so sánh các khóa đa chính xác, có các đặc tả sau đây:
  - Trình tự gọi: `JMP COMPARE`
  - Điều kiện đầu vào: $\text{rI1} = n$; $\text{CONTENTS}(\text{A} + k) = a_k$ và $\text{CONTENTS}(\text{B} + k) = b_k$, với $1 \le k \le n$; giả sử rằng $n \ge 1$.
  - Điều kiện đầu ra:
    - $\text{CI} = \text{GREATER}$, nếu $(a_n, \dots, a_1) > (b_n, \dots, b_1)$;
    - $\text{CI} = \text{EQUAL}$, nếu $(a_n, \dots, a_1) = (b_n, \dots, b_1)$;
    - $\text{CI} = \text{LESS}$, nếu $(a_n, \dots, a_1) < (b_n, \dots, b_1)$;
    - rX và rI1 có thể bị thay đổi.

  Ở đây quan hệ $(a_n, \dots, a_1) < (b_n, \dots, b_1)$ ký hiệu thứ tự từ điển từ trái sang phải; nghĩa là, có một chỉ số $j$ sao cho $a_k = b_k$ với $n \ge k > j$, nhưng $a_j < b_j$.

- ► **8.** $[30]$ Hai ô nhớ `A` và `B` chứa hai số tương ứng là $a$ và $b$. Hãy chỉ ra rằng có thể viết một chương trình `MIX` tính và lưu $\min(a, b)$ vào ô nhớ `C`, *mà không sử dụng bất kỳ lệnh nhảy nào*. (Cảnh báo: Vì bạn sẽ không thể kiểm tra xem tràn số học có xảy ra hay không, điều khôn ngoan là phải đảm bảo rằng tràn số không thể xảy ra bất kể giá trị của $a$ và $b$ là bao nhiêu.)

- **9.** $[M27]$ Sau khi $n$ biến ngẫu nhiên độc lập, có phân phối đều giữa $0$ và $1$ đã được sắp xếp theo thứ tự không giảm, xác suất để số nhỏ thứ $r$ trong các số này $\le x$ là bao nhiêu?

### BÀI TẬP — Bộ thứ hai

Mỗi bài tập sau đây nêu lên một bài toán mà một lập trình viên máy tính có thể đã phải giải quyết vào thời xưa khi máy tính chưa có nhiều bộ nhớ truy cập ngẫu nhiên. Hãy đề xuất một cách "tốt" để giải bài toán đó, *giả sử rằng chỉ có sẵn vài nghìn từ bộ nhớ trong*, được bổ sung bởi khoảng nửa tá ổ băng từ (đủ số ổ băng từ để sắp xếp). Các thuật toán hoạt động tốt dưới những giới hạn như vậy cũng tỏ ra rất hiệu quả trên các máy tính hiện đại.

- **10.** $[15]$ Bạn được cho một cuộn băng từ chứa một triệu từ dữ liệu. Làm thế nào bạn xác định được có bao nhiêu từ phân biệt đang có mặt trên cuộn băng đó?

- **11.** $[18]$ Bạn là Sở Thuế vụ Hoa Kỳ (U. S. Internal Revenue Service); bạn nhận được hàng triệu mẫu đơn "thông tin" từ các tổ chức cho biết họ đã trả bao nhiêu thu nhập cho mọi người, và hàng triệu mẫu đơn "thuế" từ mọi người khai báo họ đã nhận được bao nhiêu thu nhập. Làm thế nào bạn bắt được những người không khai báo toàn bộ thu nhập của họ?

- **12.** $[M25]$ (*Chuyển vị một ma trận.*) Bạn được cho một cuộn băng từ chứa một triệu từ, biểu diễn các phần tử của một ma trận $1000 \times 1000$ được lưu trữ theo thứ tự từng hàng: $a_{1,1}\, a_{1,2} \dots a_{1,1000}\, a_{2,1} \dots a_{2,1000} \dots a_{1000,1000}$. Làm thế nào bạn tạo ra một cuộn băng mà trong đó các

<!-- [Vol. 3 | Book Page 7 | PDF Page 18] -->

phần tử được lưu trữ theo từng cột $a_{1,1}\, a_{2,1} \dots a_{1000,1}\, a_{1,2} \dots a_{1000,2} \dots a_{1000,1000}$? (Hãy cố gắng thực hiện nhiều nhất là mười lượt duyệt qua dữ liệu.)

- **13.** $[M26]$ Làm thế nào bạn có thể "tráo" ("shuffle") một tệp lớn gồm $N$ từ thành một cách sắp xếp ngẫu nhiên?

- **14.** $[20]$ Bạn đang làm việc với hai hệ thống máy tính có các quy ước khác nhau về "trình tự đối chiếu" ("collating sequence") vốn định nghĩa thứ tự của các ký tự chữ-số. Làm thế nào bạn làm cho một máy tính sắp xếp các tệp chữ-số theo đúng thứ tự được sử dụng bởi máy tính kia?

- **15.** $[18]$ Bạn được cho một danh sách tên của một số lượng khá lớn những người sinh ra tại Hoa Kỳ, cùng với tên của tiểu bang nơi họ sinh ra. Làm thế nào bạn đếm được số người sinh ra ở mỗi tiểu bang? (Giả sử rằng không có ai xuất hiện trong danh sách nhiều hơn một lần.)

- **16.** $[20]$ Để giúp cho việc thực hiện các thay đổi đối với các chương trình FORTRAN lớn trở nên dễ dàng hơn, bạn muốn thiết kế một thủ tục "tham chiếu chéo" ("cross-reference"); một thủ tục như vậy nhận các chương trình FORTRAN làm đầu vào và in chúng ra cùng với một bảng chỉ mục hiển thị từng lần sử dụng của mỗi định danh (tức là mỗi tên) trong chương trình. Một thủ tục như vậy nên được thiết kế như thế nào?

- ► **17.** $[33]$ (*Sắp xếp thẻ thư mục thư viện.*) Trước thời đại của các cơ sở dữ liệu máy tính hóa, mọi thư viện đều duy trì một danh mục các thẻ để người dùng có thể tìm thấy những cuốn sách họ muốn. Nhưng công việc xếp các thẻ thư mục vào một thứ tự thuận tiện cho con người sử dụng hóa ra lại khá phức tạp khi các bộ sưu tập của thư viện ngày càng lớn. Danh sách "theo thứ tự bảng chữ cái" sau đây chỉ ra nhiều quy trình được khuyến nghị trong *Các quy tắc xếp thẻ thư mục của Hiệp hội Thư viện Hoa Kỳ* (*American Library Association Rules for Filing Catalog Cards*, Chicago: 1942):

| *Nội dung trên thẻ* | *Ghi chú* |
| :--- | :--- |
| R. Accademia nazionale dei Lincei, Rome | Bỏ qua tước hiệu hoàng gia nước ngoài (trừ Anh) |
| 1812; ein historischer Roman. | Achtzehnhundert zwölf (Mười tám trăm mười hai - tiếng Đức) |
| Bibliothèque d'histoire révolutionnaire. | Xem dấu nháy đơn như khoảng trắng trong tiếng Pháp |
| Bibliothèque des curiosités. | Bỏ qua các dấu phụ trên chữ cái |
| Brown, Mrs. J. Crosby | Bỏ qua danh xưng cấp bậc / địa vị |
| Brown, John | Tên có ngày tháng năm đi sau tên không có |
| Brown, John, mathematician | ... và những tên không có năm được xếp phụ thêm |
| Brown, John, of Boston | &nbsp;&nbsp;&nbsp;&nbsp;theo các từ mô tả |
| Brown, John, 1715–1766 | Xếp các tên trùng nhau theo năm sinh |
| BROWN, JOHN, 1715–1766 | Các tác phẩm viết "về" đi sau các tác phẩm viết "bởi" |
| Brown, John, d. 1811 | Đôi khi năm sinh phải được ước lượng |
| Brown, Dr. John, 1810–1882 | Bỏ qua danh xưng học vị / cấp bậc |
| Brown-Williams, Reginald Makepeace | Xem dấu gạch nối như khoảng trắng |
| Brown America. | Tựa sách đi sau các tên ghép |
| Brown & Dallison's Nevada directory. | Dấu & trong tiếng Anh trở thành "and" |
| Brownjohn, Alan | |
| Den', Vladimir Éduardovich, 1867– | Bỏ qua dấu nháy đơn trong tên riêng |
| The den. | Bỏ qua mạo từ đứng đầu |
| Den lieben süssen Mädeln. | ... miễn là nó ở danh cách (nominative case) |
| Dix, Morgan, 1827–1908 | Tên người đi trước từ vựng |
| 1812 ouverture. | Dix-huit cent douze (Mười tám trăm mười hai - tiếng Pháp) |
| Le XIXe siècle français. | Dix-neuvième (Thứ mười chín - tiếng Pháp) |
| The 1847 issue of U. S. stamps. | Eighteen forty-seven (Mười tám bốn mươi bảy - tiếng Anh) |
| 1812 overture. | Eighteen twelve (Mười tám mười hai - tiếng Anh) |
| I am a mathematician. | (một cuốn sách của Norbert Wiener) |

<!-- [Vol. 3 | Book Page 8 | PDF Page 19] -->

| *Nội dung trên thẻ* | *Ghi chú* |
| :--- | :--- |
| IBM journal of research and development. | Các chữ viết tắt được xem như các từ có một chữ cái |
| ha-I ha-ehad. | Bỏ qua mạo từ đứng đầu |
| Ia; a love story. | Bỏ qua dấu câu trong tựa sách |
| International Business Machines Corporation | |
| al-Khuwārizmī, Muḥammad ibn Mūsā, | |
| &nbsp;&nbsp;&nbsp;&nbsp;*fl.* 813–846 | Bỏ qua tiền tố "al-" đứng đầu trong tên tiếng Ả Rập |
| Labour. A magazine for all workers. | Đánh vần lại thành "Labor" |
| Labor research association | |
| Labour, *see* Labor | Thẻ tham chiếu chéo |
| McCall's cookbook | Bỏ qua dấu nháy đơn trong tiếng Anh |
| McCarthy, John, 1927– | Mc = Mac |
| Machine-independent computer | |
| &nbsp;&nbsp;&nbsp;&nbsp;programming. | Xem dấu gạch nối như khoảng trắng |
| MacMahon, Maj. Percy Alexander, | |
| &nbsp;&nbsp;&nbsp;&nbsp;1854–1929 | Bỏ qua danh xưng cấp bậc |
| Mrs. Dalloway. | "Mrs." = "Mistress" |
| Mistress of mistresses. | |
| Royal society of London | Không bỏ qua hoàng gia Anh |
| St. Petersburger Zeitung. | "St." = "Saint", ngay cả trong tiếng Đức |
| Saint-Saëns, Camille, 1835–1921 | Xem dấu gạch nối như khoảng trắng |
| Ste-Marie, Gaston P | Sainte |
| Seminumerical algorithms. | (một cuốn sách của Donald Ervin Knuth) |
| Uncle Tom's cabin. | (một cuốn sách của Harriet Beecher Stowe) |
| U. S. bureau of the census. | "U. S." = "United States" |
| Vandermonde, Alexandre Théophile, | |
| &nbsp;&nbsp;&nbsp;&nbsp;1735–1796 | |
| Van Valkenburg, Mac Elwyn, 1921– | Bỏ qua khoảng trắng sau tiền tố trong họ |
| Von Neumann, John, 1903–1957 | |
| The whole art of legerdemain. | Bỏ qua mạo từ đứng đầu |
| Who's afraid of Virginia Woolf? | Bỏ qua dấu nháy đơn trong tiếng Anh |
| Wijngaarden, Adriaan van, 1916– | Họ bắt đầu bằng chữ cái viết hoa |

(Hầu hết các quy tắc này đều có những ngoại lệ nhất định, và còn nhiều quy tắc khác không được minh họa ở đây.)

Nếu bạn được giao công việc sắp xếp một số lượng lớn các thẻ thư mục bằng máy tính, và về lâu dài phải duy trì một tệp rất lớn gồm các thẻ như vậy, đồng thời bạn không có cơ hội thay đổi những chính sách xếp thẻ đã tồn tại lâu đời này, thì bạn sẽ bố trí dữ liệu như thế nào để tạo thuận lợi cho các thao tác sắp xếp và trộn?

- **18.** $[M25]$ (E. T. Parker.) Leonhard Euler từng phỏng đoán [*Nova Acta Acad. Sci. Petropolitanæ* **13** (1795), 45–63, §3; viết năm 1778] rằng không có nghiệm nào cho phương trình

$$u^6 + v^6 + w^6 + x^6 + y^6 = z^6$$

với các số nguyên dương $u$, $v$, $w$, $x$, $y$, $z$. Cùng lúc đó ông cũng phỏng đoán rằng

$$x_1^n + \dots + x_{n-1}^n = x_n^n$$

sẽ không có nghiệm nguyên dương nào, với mọi $n \ge 3$, nhưng phỏng đoán tổng quát hơn này đã bị bác bỏ bởi đồng nhất thức do máy tính khám phá ra là $27^5 + 84^5 + 110^5 + 133^5 = 144^5$; xem L. J. Lander, T. R. Parkin, và J. L. Selfridge, *Math. Comp.* **21** (1967), 446–459.

<!-- [Vol. 3 | Book Page 9 | PDF Page 20] -->

Vô số phản ví dụ khi $n = 4$ sau đó đã được tìm thấy bởi Noam Elkies [*Math. Comp.* **51** (1988), 825–835]. Bạn có thể nghĩ ra cách nào mà việc sắp xếp sẽ giúp ích trong quá trình tìm kiếm các phản ví dụ cho phỏng đoán của Euler khi $n = 6$ hay không?

- ► **19.** $[24]$ Cho một tệp chứa khoảng một triệu từ nhị phân 30-bit phân biệt $x_1, \dots, x_N$, đâu là một cách tốt để tìm tất cả các cặp *bù nhau* (*complementary* pairs) $\{x_i, x_j\}$ đang có mặt? (Hai từ là bù nhau khi một từ có bit $0$ ở bất cứ vị trí nào mà từ kia có bit $1$, và ngược lại; do đó chúng bù nhau khi và chỉ khi tổng của chúng bằng $(11\dots 1)_2$, khi chúng được xem như các số nhị phân.)

- ► **20.** $[25]$ Cho một tệp chứa 1000 từ 30-bit $x_1, \dots, x_{1000}$, bạn sẽ chuẩn bị một danh sách gồm tất cả các cặp $(x_i, x_j)$ sao cho $x_i = x_j$ ngoại trừ tại nhiều nhất là hai vị trí bit như thế nào?

- **21.** $[22]$ Bạn sẽ tiến hành tìm kiếm các từ đảo chữ (anagrams) gồm năm chữ cái chẳng hạn như `CARET`, `CARTE`, `CATER`, `CRATE`, `REACT`, `RECTA`, `TRACE`; `CRUEL`, `LUCRE`, `ULCER`; `DOWRY`, `ROWDY`, `WORDY` như thế nào? [Người ta có thể muốn biết liệu có bất kỳ tập hợp nào gồm từ mười từ đảo chữ tiếng Anh năm chữ cái trở lên ngoài tập hợp đáng kinh ngạc sau đây hay không:

$$\text{\texttt{APERS, ASPER, PARES, PARSE, PEARS, PRASE, PRESA, RAPES, REAPS, SPAER, SPARE, SPEAR,}}$$

mà vào đó chúng ta còn có thể thêm từ tiếng Pháp `APRÈS`.]

- **22.** $[M28]$ Khi biết các đặc tả của một số lượng khá lớn các đồ thị có hướng, cách tiếp cận nào sẽ hữu ích để gom nhóm các đồ thị *đẳng cấu* (*isomorphic*) lại với nhau? (Các đồ thị có hướng là đẳng cấu nếu có một sự tương ứng một-một giữa các đỉnh của chúng và một sự tương ứng một-một giữa các cung của chúng, trong đó các sự tương ứng này bảo toàn quan hệ liên thuộc giữa các đỉnh và các cung.)

- **23.** $[30]$ Trong một nhóm nhất định gồm 4096 người, mỗi người có khoảng 100 người quen. Một tệp đã được chuẩn bị liệt kê tất cả các cặp người quen biết nhau. (Quan hệ này có tính đối xứng: Nếu $x$ quen $y$, thì $y$ quen $x$. Do đó tệp chứa khoảng 200.000 mục.) Bạn sẽ thiết kế một thuật toán như thế nào để liệt kê tất cả các *nhóm đầy đủ* (*cliques*) gồm $k$ người trong nhóm người này, khi biết $k$? (Một nhóm đầy đủ là một tập hợp những người quen biết lẫn nhau đôi một: Mọi người trong nhóm đều quen biết tất cả những người còn lại.) Giả sử rằng không có nhóm đầy đủ nào có kích thước 25, vì vậy tổng số nhóm đầy đủ không thể quá khổng lồ.

- ► **24.** $[30]$ Ba triệu người đàn ông có tên phân biệt được xếp nối tiếp nhau thành một hàng dài, trải dài từ New York đến California. Mỗi người tham gia được phát một mảnh giấy mà trên đó anh ta viết tên của chính mình và tên của người đứng ngay phía tây của mình trong hàng. Người đàn ông ở tận cùng phía tây không hiểu phải làm gì, nên anh ta đã vứt mảnh giấy của mình đi; 2.999.999 mảnh giấy còn lại được bỏ vào một chiếc giỏ khổng lồ và mang đến Cơ quan Lưu trữ Quốc gia ở Washington, D.C. Tại đây các mảnh giấy trong giỏ bị xáo trộn hoàn toàn và được chuyển vào các cuộn băng từ.

  Vào lúc này, một nhà khoa học thông tin nhận xét rằng có đủ thông tin trên các cuộn băng để khôi phục lại danh sách những người đó theo đúng thứ tự ban đầu của họ. Và một nhà khoa học máy tính đã khám phá ra một cách để thực hiện việc khôi phục với ít hơn 1000 lượt duyệt qua các băng dữ liệu, chỉ sử dụng truy cập tuần tự trên các tệp băng từ và một lượng nhỏ bộ nhớ truy cập ngẫu nhiên. Làm thế nào điều đó lại có thể thực hiện được?

  [Nói cách khác, khi biết các cặp $(x_i, x_{i+1})$, với $1 \le i < N$, theo thứ tự ngẫu nhiên, trong đó các $x_i$ là phân biệt, làm thế nào có thể thu được dãy $x_1 x_2 \dots x_N$, khi giới hạn mọi thao tác trong các kỹ thuật nối tiếp phù hợp để sử dụng với băng từ? Đây là bài toán sắp xếp theo thứ tự khi không có cách dễ dàng nào để biết khóa nào trong hai khóa cho trước đứng trước khóa nào; chúng ta đã từng nêu câu hỏi này như một phần của bài tập 2.2.3–25.]

<!-- [Vol. 3 | Book Page 10 | PDF Page 21] -->

- **25.** $[M21]$ (*Lôgarit rời rạc.*) Bạn biết rằng $p$ là một số nguyên tố (khá lớn), và $a$ là một căn nguyên thủy modulo $p$. Do đó, với mọi $b$ trong phạm vi $1 \le b < p$, tồn tại duy nhất một số $n$ sao cho $a^n \bmod p = b$, $1 \le n < p$. (Số $n$ này được gọi là chỉ số của $b$ modulo $p$, theo cơ số $a$.) Hãy giải thích cách tìm $n$, khi biết $b$, mà không cần đến $\Omega(n)$ bước. [*Gợi ý:* Đặt $m = \lceil \sqrt{p} \rceil$ và thử giải $a^{m n_1} \equiv b a^{-n_2}$ (modulo $p$) với $0 \le n_1, n_2 < m$.]
