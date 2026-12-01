<!-- [Vol. 4A | Book Page Cover | PDF Page 1] -->
<a id="page-cover"></a>

TÁC PHẨM KINH ĐIỂN
MỞ RỘNG VÀ TINH CHỈNH

# Nghệ Thuật Lập Trình Máy Tính (The Art of Computer Programming)

TẬP 4A
Thuật Toán Tổ Hợp (Combinatorial Algorithms)
Phần 1

**DONALD E. KNUTH**

---

<!-- [Vol. 4A | Book Page i | PDF Page 2] -->
<a id="page-i"></a>

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH

---

<!-- [Vol. 4A | Book Page ii | PDF Page 3] -->
<a id="page-ii"></a>

**DONALD E. KNUTH** *Đại học Stanford*

**ADDISON–WESLEY**

---

<!-- [Vol. 4A | Book Page iii | PDF Page 4] -->
<a id="page-iii"></a>

Tập 4A / **Thuật toán tổ hợp, Phần 1**

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH

Upper Saddle River, NJ · Boston · Indianapolis · San Francisco
New York · Toronto · Montréal · London · Munich · Paris · Madrid
Capetown · Sydney · Tokyo · Singapore · Mexico City

---

<!-- [Vol. 4A | Book Page iv | PDF Page 5] -->
<a id="page-iv"></a>

Bài thơ ở trang 437 được trích dẫn từ tác phẩm *The Golden Gate* của Vikram Seth (New York: Random House, 1986), bản quyền © 1986 bởi Vikram Seth.

Tác giả và nhà xuất bản đã hết sức cẩn trọng trong quá trình biên soạn cuốn sách này, nhưng không đưa ra bất kỳ cam kết bảo đảm rõ ràng hay ngụ ý nào và không chịu trách nhiệm đối với các sai sót hoặc thiếu sót. Không chịu trách nhiệm pháp lý đối với các thiệt hại ngẫu nhiên hoặc hệ quả phát sinh từ hoặc liên quan đến việc sử dụng thông tin hay các chương trình chứa trong cuốn sách này.

Nhà xuất bản cung cấp mức chiết khấu ưu đãi cho cuốn sách này khi đặt hàng với số lượng lớn phục vụ mục đích tập thể hoặc bán hàng đặc biệt, có thể bao gồm các phiên bản điện tử và/hoặc bìa tùy chỉnh cùng nội dung phù hợp riêng với doanh nghiệp, mục tiêu đào tạo, trọng tâm tiếp thị, và lợi ích thương hiệu của bạn. Để biết thêm thông tin, vui lòng liên hệ:

> U.S. Corporate and Government Sales (800) 382–3419
> `corpsales@pearsontechgroup.com`

Đối với việc mua hàng ngoài Hoa Kỳ, vui lòng liên hệ:

> International Sales `international@pearsoned.com`

Truy cập trang web của chúng tôi: `informit.com/aw`

**Dữ liệu Biên mục xuất bản phẩm của Thư viện Quốc hội Hoa Kỳ (Library of Congress Cataloging-in-Publication Data)**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth.
  xvi,883 p. 24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms. -- v. 3. Sorting and searching. -- v. 4a. Combinatorial
algorithms, part 1.
  Contents: v. 4a. Combinatorial algorithms, part 1.
  ISBN 978-0-201-89683-1 (v. 1, 3rd ed.)
  ISBN 978-0-201-89684-8 (v. 2, 3rd ed.)
  ISBN 978-0-201-89685-5 (v. 3, 2nd ed.)
  ISBN 978-0-201-03804-0 (v. 4a)
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--DC21                                                 97-2147
```

Trang mạng `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` chứa thông tin cập nhật về cuốn sách này và các cuốn sách liên quan.

Xem thêm `http://www-cs-faculty.stanford.edu/~knuth/sgb.html` để biết thông tin về *The Stanford GraphBase*, bao gồm phần mềm có thể tải xuống để xử lý các đồ thị được sử dụng trong nhiều ví dụ.

Và xem `http://www-cs-faculty.stanford.edu/~knuth/mmix.html` để biết thông tin cơ bản về máy tính $\text{MMIX}$.

Bản quyền © 2011 bởi Pearson Education, Inc.

Mọi quyền được bảo lưu. In tại Hợp chủng quốc Hoa Kỳ. Ấn phẩm này được bảo vệ bởi luật bản quyền, và phải xin phép nhà xuất bản trước khi thực hiện bất kỳ hành vi sao chép, lưu trữ trong hệ thống truy xuất, hoặc truyền tải bị cấm nào dưới mọi hình thức hay bằng bất kỳ phương tiện nào, điện tử, cơ học, sao chụp, ghi âm, hoặc tương tự. Để biết thông tin liên quan đến việc cấp phép, xin gửi thư về:

> Pearson Education, Inc.
> Rights and Contracts Department
> 501 Boylston Street, Suite 900
> Boston, MA 02116 Fax: (617) 671-3447

ISBN-13 978-0-201-03804-0
ISBN-10 0-201-03804-8

Văn bản được in tại Hoa Kỳ tại Courier Westford ở Westford, Massachusetts.
Lần in thứ nhất, tháng 1 năm 2011

---

<!-- [Vol. 4A | Book Page v | PDF Page 6] -->
<a id="page-v"></a>

## LỜI TỰA

> *Đưa tất cả những điều tinh túy vào trong một cuốn sách hiển nhiên là chuyện bất khả thi,*
> *và ngay cả việc cố gắng trình bày tương đối toàn diện*
> *về một vài khía cạnh nhất định của chủ đề cũng rất dễ dẫn đến sự phình to vượt tầm kiểm soát.*
>
> — GERALD B. FOLLAND, "Editor's Corner" (2005)

NHAN ĐỀ của Tập 4 là *Thuật toán tổ hợp (Combinatorial Algorithms)*, và khi đề xuất tên gọi này, tôi đã rất muốn thêm vào một phụ đề: *Kiểu lập trình mà tôi yêu thích nhất*. Các biên tập viên của tôi đã quyết định tiết chế sự hào hứng thái quá đó, nhưng sự thật vẫn là các chương trình mang hương vị tổ hợp luôn luôn là niềm yêu thích hàng đầu của tôi.

Mặt khác, tôi thường ngạc nhiên khi nhận thấy rằng, trong tâm trí của nhiều người, từ "tổ hợp" (combinatorial) lại gắn liền với sự khó khăn về mặt tính toán. Quả thực, Samuel Johnson, trong cuốn từ điển tiếng Anh nổi tiếng của ông (1755), đã nói rằng danh từ tương ứng "hiện nay nhìn chung được dùng theo nghĩa xấu." Các đồng nghiệp kể cho tôi nghe những câu chuyện đầy bi ai, trong đó họ thuật lại rằng "bản chất tổ hợp của tình huống đã đánh bại chúng tôi." Tại sao đối với tôi, tổ hợp học lại khơi dậy những cảm xúc thuần khiết của niềm vui sướng, thế mà đối với nhiều người khác nó lại gợi lên nỗi hoảng sợ tột cùng?

Đúng là các bài toán tổ hợp thường gắn liền với những con số khổng lồ đến mức khó tin. Mục từ trong từ điển của Johnson cũng bao gồm một trích dẫn từ Ephraim Chambers, người đã khẳng định rằng tổng số từ có độ dài từ 24 trở xuống, trong một bảng chữ cái gồm 24 chữ cái, là 1,391,724,288,887,252,999,425,128,493,402,200. Con số tương ứng đối với một bảng chữ cái gồm 10 chữ cái là 11,111,111,110; và nó chỉ là 3905 khi số lượng chữ cái là 5. Như vậy một "sự bùng nổ tổ hợp" (combinatorial explosion) chắc chắn sẽ xảy ra khi kích thước của bài toán tăng từ 5 lên 10 rồi lên 24 và xa hơn nữa.

Các cỗ máy tính toán đã trở nên mạnh mẽ hơn gấp bội trong suốt cuộc đời tôi. Khi tôi viết những dòng chữ này, tôi biết rằng chúng đang được xử lý bởi một chiếc "máy tính xách tay" (laptop) có tốc độ nhanh hơn gấp 100.000 lần so với chiếc máy tính IBM Type 650 đáng tin cậy mà tôi đã đề tặng bộ sách này; dung lượng bộ nhớ của cỗ máy hiện tại của tôi cũng lớn hơn gấp 100.000 lần. Những chiếc máy tính của ngày mai sẽ còn nhanh hơn và có sức chứa lớn hơn nữa. Thế nhưng những tiến bộ đáng kinh ngạc ấy không hề làm giảm bớt khát khao của con người đối với lời giải cho các câu hỏi tổ hợp; mà hoàn toàn ngược lại. Khả năng tính toán nhanh chóng từng một thời không thể tưởng tượng nổi của chúng ta đã nâng cao kỳ vọng của chúng ta, và kích thích sự thèm muốn nhiều hơn nữa — bởi vì, trên thực tế, kích thước của một bài toán tổ hợp có thể tăng lên hơn 100.000 lần chỉ khi $n$ đơn giản tăng thêm 1.

Các thuật toán tổ hợp có thể được định nghĩa một cách không hình thức là các kỹ thuật nhằm thao tác tốc độ cao trên các đối tượng tổ hợp chẳng hạn như các hoán vị hoặc các đồ thị. Chúng ta thường cố gắng tìm kiếm các mẫu (patterns) hoặc các cách sắp đặt (arrangements) là những cách tốt nhất có thể để thỏa mãn những ràng buộc nhất định. Số lượng các bài toán như vậy là vô cùng lớn, và nghệ thuật

<!-- [Vol. 4A | Book Page vi | PDF Page 7] -->
<a id="page-vi"></a>

viết những chương trình như thế lại đặc biệt quan trọng và hấp dẫn bởi vì chỉ một ý tưởng hay duy nhất cũng có thể tiết kiệm được hàng năm hoặc thậm chí hàng thế kỷ thời gian chạy máy tính.

Thật vậy, việc các thuật toán tốt cho các bài toán tổ hợp có thể mang lại hiệu quả đền đáp tuyệt vời đã dẫn đến những bước tiến vượt bậc trong trình độ phát triển của ngành. Nhiều bài toán từng bị coi là bất khả trị (intractable) giờ đây có thể được giải quyết gọn ghẽ một cách dễ dàng, và nhiều thuật toán từng được biết đến là tốt giờ đây lại càng trở nên tốt hơn. Bắt đầu từ khoảng năm 1970, các nhà khoa học máy tính bắt đầu trải nghiệm một hiện tượng mà chúng tôi gọi là "Bổ đề Floyd" (Floyd's Lemma): Những bài toán tưởng chừng cần tới $n^3$ phép toán thực ra có thể được giải trong $O(n^2)$; những bài toán tưởng chừng đòi hỏi $n^2$ lại có thể được xử lý trong $O(n \log n)$; và $n \log n$ thường có thể rút gọn xuống còn $O(n)$. Những bài toán khó hơn thì chứng kiến sự sụt giảm thời gian chạy từ $O(2^n)$ xuống $O(1.5^n)$ rồi xuống $O(1.3^n)$, v.v. Những bài toán khác tuy vẫn còn khó trong trường hợp tổng quát, nhưng người ta đã phát hiện ra chúng có những trường hợp đặc biệt quan trọng đơn giản hơn rất nhiều. Nhiều câu hỏi tổ hợp mà tôi từng nghĩ rằng sẽ chẳng bao giờ được giải đáp trong suốt cuộc đời mình giờ đây đã được giải quyết, và những đột phá đó chủ yếu là nhờ những cải tiến trong thuật toán chứ không phải nhờ những cải tiến về tốc độ bộ vi xử lý.

Đến năm 1975, những nghiên cứu như vậy tiến triển nhanh chóng đến mức một tỷ lệ đáng kể các bài báo đăng trên những tạp chí hàng đầu về khoa học máy tính đều dành cho các thuật toán tổ hợp. Và những bước tiến ấy không chỉ được tạo ra bởi những người làm trong phần cốt lõi của khoa học máy tính; những đóng góp quan trọng còn đến từ các nhà nghiên cứu trong kỹ thuật điện, trí tuệ nhân tạo, vận trù học, toán học, vật lý học, thống kê học, và các lĩnh vực khác. Tôi đã cố gắng hoàn thành Tập 4 của bộ *The Art of Computer Programming*, nhưng thay vào đó tôi có cảm giác như mình đang ngồi trên nắp của một chiếc ấm đang sôi sùng sục: Tôi phải đối mặt với một sự bùng nổ tổ hợp thuộc một kiểu khác, một sự bùng nổ phi thường của những ý tưởng mới!

Bộ sách này ra đời vào đầu năm 1962, khi tôi ngây thơ viết ra một danh sách các tiêu đề chương dự kiến cho một cuốn sách gồm 12 chương. Vào thời điểm đó, tôi quyết định đưa vào một chương ngắn gọn về các thuật toán tổ hợp, chỉ để cho vui. "Này nhìn xem, hầu hết mọi người dùng máy tính để làm việc với các con số, nhưng chúng ta cũng có thể viết các chương trình làm việc với các mẫu hình." Vào những ngày ấy, thật dễ dàng để đưa ra một mô tả khá đầy đủ về hầu như mọi thuật toán tổ hợp từng được biết đến. Và ngay cả đến năm 1966, khi tôi hoàn thành bản thảo đầu tiên dài khoảng 3000 trang viết tay cho cuốn sách vốn đã phình to quá mức đó, thì chưa đầy 100 trang trong số ấy thuộc về Chương 7. Tôi hoàn toàn không ngờ rằng thứ mà tôi từng hình dung như một kiểu "món rau trộn khai vị" rốt cuộc lại trở thành món chính.

Sự lên men tổ hợp vĩ đại của năm 1975 vẫn tiếp tục sôi sục, khi ngày càng có nhiều người bắt đầu tham gia. Những ý tưởng mới cải thiện các ý tưởng cũ, nhưng hiếm khi thay thế hoàn toàn hoặc làm cho chúng trở nên lỗi thời. Vì thế tất nhiên tôi đã phải từ bỏ mọi hy vọng từng ấp ủ về việc có thể bao quát trọn vẹn lĩnh vực này, để viết nên một cuốn sách chung cuộc sắp đặt mọi thứ vào trật tự và cung cấp một điểm đến duy nhất cho bất kỳ ai có các bài toán tổ hợp cần giải quyết. Hàng loạt các kỹ thuật có thể áp dụng đã mọc lên như nấm sau mưa đến mức tôi hầu như không bao giờ có thể thảo luận về một chủ đề con rồi tuyên bố, "Đây là lời giải cuối cùng: kết thúc câu chuyện." Thay vào đó, tôi buộc phải tự giới hạn mình trong việc giải thích những nguyên lý quan trọng nhất dường như làm nền tảng cho tất cả các phương pháp tổ hợp hiệu quả mà tôi đã bắt gặp cho đến nay.

<!-- [Vol. 4A | Book Page vii | PDF Page 8] -->
<a id="page-vii"></a>

Hiện tại tôi đã tích lũy được lượng tư liệu thô cho Tập 4 nhiều gấp hơn hai lần so với toàn bộ các Tập 1–3 cộng lại.

Khối lượng tư liệu đồ sộ này hàm ý rằng "Tập 4" từng được lên kế hoạch thực chất phải trở thành một vài tập sách vật lý. Hiện bạn đang nhìn vào Tập 4A. Các Tập 4B và 4C sẽ hiện diện vào một ngày nào đó, giả sử rằng tôi vẫn giữ được sức khỏe; và (ai mà biết được?) có thể cũng sẽ có các Tập 4D, 4E, ...; nhưng chắc chắn không đến 4Z.

Kế hoạch của tôi là đi một cách có hệ thống qua các hồ sơ tư liệu mà tôi đã thu thập từ năm 1962 và kể lại những câu chuyện mà tôi tin rằng vẫn đang chờ được kể, bằng tất cả khả năng của mình. Tôi không thể tham vọng đạt tới sự đầy đủ tuyệt đối, nhưng tôi thực sự muốn ghi nhận xứng đáng công lao của tất cả những người tiên phong đã tạo ra các ý tưởng then chốt; vì vậy tôi sẽ không hà tiện các chi tiết lịch sử. Hơn thế nữa, bất cứ khi nào tôi học được một điều gì đó mà tôi nghĩ rằng nhiều khả năng vẫn sẽ còn quan trọng sau 50 năm nữa kể từ bây giờ, một điều cũng có thể được giải thích một cách thanh lịch trong một hoặc hai đoạn văn, tôi đều không nỡ bỏ qua nó. Ngược lại, những nội dung khó đòi hỏi một phép chứng minh dài dòng thì nằm ngoài phạm vi của những cuốn sách này, trừ phi chủ đề đó thực sự mang tính nền tảng.

Được rồi, rõ ràng là lĩnh vực Thuật toán Tổ hợp vô cùng rộng lớn, và tôi không thể bao quát hết tất cả. Vậy đâu là những điều quan trọng nhất mà tôi sẽ lược bỏ? Điểm mù lớn nhất của tôi, theo tôi nghĩ, là hình học, bởi vì tôi luôn giỏi hình dung và biến đổi các công thức đại số hơn nhiều so với các vật thể trong không gian. Do đó tôi không cố gắng giải quyết trong những cuốn sách này các bài toán tổ hợp có liên quan đến hình học tính toán (computational geometry), chẳng hạn như bài toán xếp chặt các hình cầu, hay phân cụm các điểm dữ liệu trong không gian Euclid $n$ chiều, hoặc ngay cả bài toán cây Steiner trên mặt phẳng. Đáng kể hơn, tôi có xu hướng tránh xa tổ hợp đa diện (polyhedral combinatorics), và các cách tiếp cận dựa chủ yếu vào quy hoạch tuyến tính, quy hoạch nguyên, hoặc quy hoạch nửa xác định. Những chủ đề đó đã được trình bày rất tốt trong nhiều cuốn sách khác về chuyên ngành này, và chúng dựa trên trực giác hình học. Những sự phát triển thuần túy tổ hợp thì dễ hiểu hơn đối với tôi.

Tôi cũng phải thú nhận một sự thiên kiến chống lại các thuật toán chỉ hiệu quả theo nghĩa tiệm cận, những thuật toán mà hiệu năng vượt trội của chúng không bắt đầu "phát huy tác dụng" cho đến khi kích thước của bài toán vượt quá kích thước của vũ trụ. Rất nhiều công trình xuất bản ngày nay được dành cho những thuật toán thuộc loại đó. Tôi có thể hiểu tại sao việc chiêm nghiệm về các giới hạn tối hậu lại có sức hấp dẫn trí tuệ và mang một dấu ấn uy tín học thuật; nhưng trong *The Art of Computer Programming*, tôi có xu hướng chỉ điểm qua ngắn gọn bất kỳ phương pháp nào mà bản thân tôi sẽ không bao giờ cân nhắc sử dụng trong một chương trình thực tế. (Tất nhiên, vẫn có những ngoại lệ cho quy tắc này, đặc biệt là đối với các khái niệm cơ bản nằm ở phần cốt lõi của chủ đề. Một số phương pháp thiếu thực tế đơn giản là quá đẹp đẽ và/hoặc quá sâu sắc đến mức không thể loại bỏ; một số khác lại cung cấp những ví dụ mang tính giáo dục cao về những gì *không* nên làm.)

Hơn nữa, giống như trong các tập trước của bộ sách này, tôi chủ đích tập trung hầu như hoàn toàn vào các thuật toán *tuần tự* (sequential algorithms), mặc dù máy tính ngày càng có khả năng thực hiện các hoạt động song song. Tôi không đủ khả năng phán đoán xem những ý tưởng nào về tính toán song song có khả năng sẽ hữu ích sau năm hay mười năm nữa kể từ bây giờ, chứ chưa nói đến năm mươi năm, vì vậy tôi vui vẻ nhường lại những câu hỏi như thế cho những người khác thông thái hơn tôi. Bản thân các phương pháp tuần tự cũng đã thử thách giới hạn khả năng của chính tôi trong việc nhận định xem những người lập trình tài hoa của ngày mai sẽ muốn biết những gì.

<!-- [Vol. 4A | Book Page viii | PDF Page 9] -->
<a id="page-viii"></a>

Quyết định chính mà tôi cần phải đưa ra khi lên kế hoạch trình bày khối tư liệu này là nên tổ chức nó theo các bài toán hay theo các kỹ thuật. Chẳng hạn, Chương 5 trong Tập 3 được dành cho một bài toán duy nhất, bài toán sắp xếp dữ liệu theo thứ tự; hơn hai tá kỹ thuật đã được áp dụng cho các khía cạnh khác nhau của bài toán đó. Ngược lại, các thuật toán tổ hợp liên quan đến rất nhiều bài toán khác nhau, mà chúng lại thường được giải quyết bằng một kho kỹ thuật nhỏ gọn hơn. Cuối cùng tôi quyết định rằng một chiến lược hỗn hợp sẽ hoạt động hiệu quả hơn bất kỳ cách tiếp cận thuần túy nào. Do đó, ví dụ, những cuốn sách này khảo sát bài toán tìm đường đi ngắn nhất trong Mục 7.3, và các bài toán về tính liên thông trong Mục 7.4.1; nhưng nhiều mục khác lại được dành cho các kỹ thuật cơ bản, chẳng hạn như việc sử dụng đại số Boole (Mục 7.1), quay lui (Mục 7.2), lý thuyết matroid (Mục 7.6), hoặc quy hoạch động (Mục 7.7). Bài toán Người chào hàng (Traveling Salesrep Problem) nổi tiếng, cùng các tác vụ tổ hợp kinh điển khác liên quan đến phủ (covering), tô màu (coloring), và đóng gói (packing), không có các mục riêng cho chúng, nhưng chúng xuất hiện nhiều lần ở những nơi khác nhau khi được xử lý bằng các phương pháp khác nhau.

Tôi đã đề cập đến những tiến bộ to lớn trong nghệ thuật tính toán tổ hợp, nhưng tôi không có ý ám chỉ rằng tất cả các bài toán tổ hợp đều đã thực sự được khuất phục. Khi thời gian chạy của một chương trình máy tính tăng vọt ngoài tầm kiểm soát, những người lập trình nó không nên kỳ vọng tìm thấy một "viên đạn bạc" giải quyết mọi nhu cầu của họ trong cuốn sách này. Các phương pháp được mô tả ở đây thường sẽ hoạt động nhanh hơn rất nhiều so với những cách tiếp cận đầu tiên mà một lập trình viên thử nghiệm; nhưng chúng ta hãy nhìn thẳng vào sự thật: Các bài toán tổ hợp trở nên khổng lồ cực kỳ nhanh chóng. Chúng ta thậm chí có thể chứng minh một cách chặt chẽ rằng một bài toán tự nhiên, nhỏ gọn nhất định sẽ *không bao giờ* có được một lời giải khả thi trong thế giới thực, mặc dù về mặt nguyên lý thì nó giải được (xem định lý của Stockmeyer và Meyer trong Mục 7.1.2). Trong những trường hợp khác, hiện tại chúng ta chưa thể chứng minh rằng không tồn tại một thuật toán tốt nào cho một bài toán cho trước, nhưng chúng ta biết rằng những phương pháp như vậy là rất khó xảy ra, bởi vì bất kỳ thuật toán hiệu quả nào cũng sẽ mang lại một cách tốt để giải hàng ngàn bài toán khác vốn đã làm bó tay những chuyên gia lỗi lạc nhất thế giới (xem phần thảo luận về tính NP-đầy đủ trong Mục 7.9).

Kinh nghiệm cho thấy rằng các thuật toán tổ hợp mới sẽ tiếp tục được phát minh, cho những bài toán tổ hợp mới cũng như cho các biến thể hoặc trường hợp đặc biệt mới được nhận diện của những bài toán cũ; và rằng sự khao khát của con người đối với những thuật toán như vậy cũng sẽ tiếp tục gia tăng. Nghệ thuật lập trình máy tính không ngừng vươn tới những đỉnh cao mới khi các lập trình viên phải đối mặt với những thách thức như thế này. Tuy vậy, các phương pháp của ngày hôm nay nhiều khả năng cũng sẽ vẫn giữ nguyên giá trị.

Phần lớn cuốn sách này có tính độc lập tự thân (self-contained), mặc dù thường xuyên có những mối liên hệ gắn kết với các chủ đề đã được thảo luận trong các Tập 1–3. Các chi tiết cấp thấp của lập trình ngôn ngữ máy đã được trình bày sâu rộng trong những tập sách đó, vì vậy các thuật toán trong cuốn sách hiện tại thường chỉ được đặc tả ở mức trừu tượng, độc lập với bất kỳ cỗ máy nào. Tuy nhiên, một số khía cạnh của lập trình tổ hợp lại phụ thuộc nặng nề vào các chi tiết cấp thấp chưa từng phát sinh trước đây; trong những trường hợp như vậy, tất cả các ví dụ trong cuốn sách này đều dựa trên máy tính $\text{MMIX}$, cỗ máy thay thế cho máy $\text{MIX}$ vốn được định nghĩa trong các ấn bản đầu tiên của Tập 1. Các chi tiết về $\text{MMIX}$ xuất hiện trong một ấn phẩm bổ sung bìa mềm cho tập đó có tên là *The Art of Computer Programming, Volume 1, Fascicle 1*, chứa các Mục $1.3.1'$, $1.3.2'$, v.v.; chúng cũng có sẵn trên mạng Internet, cùng với các trình hợp dịch (assemblers) và trình mô phỏng (simulators) có thể tải xuống.

<!-- [Vol. 4A | Book Page ix | PDF Page 10] -->
<a id="page-ix"></a>

Một tài nguyên có thể tải xuống khác, một bộ sưu tập các chương trình và dữ liệu có tên là *The Stanford GraphBase*, được trích dẫn rộng rãi trong các ví dụ của cuốn sách này. Độc giả được khuyến khích vọc thử với nó, để tìm hiểu về các thuật toán tổ hợp theo cách mà tôi nghĩ sẽ là hiệu quả nhất và thú vị nhất.

Nhân tiện, trong khi viết phần nội dung giới thiệu ở đầu Chương 7, tôi rất vui khi nhận thấy thật tự nhiên khi được nhắc đến một số công trình của người hướng dẫn luận án tiến sĩ của tôi, Marshall Hall, Jr. (1910–1990), cũng như một số công trình của người hướng dẫn luận án của *ông*, Oystein Ore (1899–1968), cũng như một số công trình của người hướng dẫn luận án của *ông ấy*, Thoralf Skolem (1887–1963). Người hướng dẫn của Skolem, Axel Thue (1863–1922), thì đã hiện diện từ trong Chương 6.

Tôi vô cùng biết ơn hàng trăm độc giả đã giúp tôi dò tìm ra vô số sai sót mà tôi đã mắc phải trong các bản thảo đầu tiên của tập sách này, vốn ban đầu được đăng tải trên mạng Internet và sau đó được in thành các tập nhỏ (fascicles) bìa mềm. Đặc biệt, những nhận xét sâu rộng của Thorsten Dahlheimer, Marc van Leeuwen, và Udo Wermuth đã có ảnh hưởng vô cùng to lớn. Nhưng tôi e rằng những lỗi khác vẫn còn ẩn nấp đâu đó giữa các chi tiết được thu thập ở đây, và tôi muốn sửa chúng càng sớm càng tốt. Do đó tôi sẽ vui vẻ trao thưởng $\$2.56$ cho người đầu tiên tìm ra mỗi lỗi kỹ thuật, lỗi in ấn, hoặc lỗi lịch sử. Trang web `taocp` được dẫn ở trang iv chứa danh sách cập nhật của tất cả các đính chính đã được báo lại cho tôi.

*Stanford, California* — D. E. K.
*Tháng 10 năm 2010*

> *Trong lời tựa cho ấn bản đầu tiên,*
> *tôi đã van nài độc giả đừng chú ý đến những sai sót.*
> *Giờ đây tôi ước gì mình đã không làm như vậy*
> *và vô cùng biết ơn một vài độc giả đã phớt lờ lời thỉnh cầu của tôi.*
>
> — STUART SUTHERLAND, *The International Dictionary of Psychology* (1996)

> *Lẽ tự nhiên, tôi chịu trách nhiệm về những sai sót còn sót lại—*
> *mặc dù, theo ý kiến của tôi, bạn bè tôi lẽ ra đã có thể bắt thêm được vài lỗi nữa.*
>
> — CHRISTOS H. PAPADIMITRIOU, *Computational Complexity* (1994)

> *Tôi thích làm việc trong nhiều lĩnh vực khác nhau*
> *để trải mỏng những sai lầm của mình ra.*
>
> — VICTOR KLEE (1999)

**Một lưu ý về tài liệu tham khảo.** Một số tạp chí và kỷ yếu hội nghị thường xuyên được trích dẫn có các tên mã đặc biệt, xuất hiện trong phần Bảng tra và Thuật ngữ (Index and Glossary) ở cuối cuốn sách này. Tuy nhiên, các loại tạp chí *IEEE Transactions* khác nhau được trích dẫn bằng cách đưa vào một mã chữ cái chỉ loại giao dịch (transactions), in đậm đứng trước số tập. Ví dụ, '*IEEE Trans.* **C-35**' có nghĩa là *IEEE Transactions on Computers*, tập 35. Hiệp hội IEEE không còn sử dụng các mã chữ cái tiện lợi này nữa, nhưng các mã đó không quá khó để giải mã: '**EC**' từng viết tắt cho "Electronic Computers" (Máy tính điện tử), '**IT**' cho "Information Theory" (Lý thuyết thông tin), '**SE**' cho "Software Engineering" (Kỹ thuật phần mềm), và '**SP**' cho "Signal Processing" (Xử lý tín hiệu), v.v.; '**CAD**' có nghĩa là "Computer-Aided Design of Integrated Circuits and Systems" (Thiết kế mạch tích hợp và hệ thống có sự trợ giúp của máy tính).

Một tham chiếu chéo chẳng hạn như 'bài tập 7.10–00' trỏ tới một bài tập tương lai trong Mục 7.10 mà số thứ tự của nó hiện chưa được biết.

<!-- [Vol. 4A | Book Page x | PDF Page 11] -->
<a id="page-x"></a>

**Một lưu ý về ký hiệu.** Các quy ước đơn giản và trực quan để biểu diễn đại số cho các khái niệm toán học luôn là một phước lành cho sự tiến bộ, đặc biệt là khi hầu hết các nhà nghiên cứu trên thế giới cùng chia sẻ một ngôn ngữ ký hiệu chung. Đáng tiếc là hiện trạng trong toán học tổ hợp lại hơi hỗn độn về phương diện này, bởi vì cùng một ký hiệu đôi khi lại được các nhóm người khác nhau sử dụng với những ý nghĩa hoàn toàn khác nhau; một số chuyên gia làm việc trong các phân ngành tương đối hẹp đã vô tình sản sinh ra những hệ thống ký hiệu xung đột nhau. Khoa học máy tính — ngành tương tác với những mảng rộng lớn của toán học — cần phải tránh xa mối nguy hiểm này bằng cách áp dụng các ký hiệu nhất quán nội tại bất cứ khi nào có thể. Do đó, tôi thường xuyên phải lựa chọn giữa một số hệ thống ký hiệu đang cạnh tranh nhau, dù biết rằng sẽ không thể làm hài lòng tất cả mọi người. Tôi đã cố gắng hết sức để đưa ra những ký hiệu mà tôi tin là sẽ tốt nhất cho tương lai, thường là sau nhiều năm thử nghiệm và thảo luận với các đồng nghiệp, thường xuyên đắn đo thay đổi qua lại giữa các phương án cho đến khi tìm được một thứ hoạt động tốt. Thông thường, vẫn có thể tìm được những quy ước thuận tiện mà những người khác chưa sử dụng theo các cách mâu thuẫn nhau.

Phụ lục B là một bảng tra cứu toàn diện cho tất cả các ký hiệu chính được sử dụng trong cuốn sách hiện tại, tất yếu bao gồm cả một số ký hiệu (chưa?) phải là tiêu chuẩn. Nếu bạn bắt gặp một công thức trông có vẻ kỳ lạ và/hoặc khó hiểu, khả năng khá cao là Phụ lục B sẽ chỉ dẫn bạn tới một trang sách nơi ý định của tôi được làm rõ. Nhưng tôi cũng xin liệt kê ngay tại đây một vài trường hợp mà bạn có thể muốn lưu tâm khi đọc cuốn sách này lần đầu tiên:

- Các hằng số hệ thập lục phân (hexadecimal) được đặt sau một dấu thăng. Ví dụ, ${}^\#\mathtt{123}$ có nghĩa là $(123)_{16}$.
- Phép toán "monus" $x \mathbin{\dot{-}} y$, đôi khi được gọi là trừ chấm (dot-minus) hoặc phép trừ bão hòa (saturating subtraction), cho kết quả là $\max(0, x - y)$.
- Trung vị (median) của ba số $\{x, y, z\}$ được ký hiệu bởi $\langle xyz \rangle$.
- Một tập hợp chẳng hạn như $\{x\}$, vốn chỉ gồm một phần tử duy nhất, thường được ký hiệu đơn giản là $x$ trong các ngữ cảnh như $X \cup x$ hoặc $X \setminus x$.
- Nếu $n$ là một số nguyên không âm, số lượng bit 1 trong biểu diễn nhị phân của $n$ là $\nu n$. Hơn nữa, nếu $n > 0$, bit 1 ngoài cùng bên trái và bit 1 ngoài cùng bên phải của $n$ lần lượt là $2^{\lambda n}$ và $2^{\rho n}$. Ví dụ, $\nu 10 = 2$, $\lambda 10 = 3$, $\rho 10 = 1$.
- Tích Descartes của hai đồ thị $G$ và $H$ được ký hiệu bởi $G \mathbin{\square} H$. Ví dụ, $C_m \mathbin{\square} C_n$ ký hiệu một hình xuyến (torus) $m \times n$, bởi vì $C_n$ ký hiệu một chu trình gồm $n$ đỉnh.

---

<!-- [Vol. 4A | Book Page xi | PDF Page 12] -->
<a id="page-xi"></a>

## GHI CHÚ VỀ CÁC BÀI TẬP

CÁC BÀI TẬP trong bộ sách này được thiết kế để phục vụ việc tự học cũng như học tập trên lớp. Rất khó, nếu không muốn nói là không thể, để bất kỳ ai học một chủ đề thuần túy bằng cách đọc về nó, mà không áp dụng thông tin đó vào các bài toán cụ thể và qua đó được khích lệ suy ngẫm về những gì đã đọc. Hơn nữa, tất cả chúng ta đều học tốt nhất những điều mà tự bản thân mình khám phá ra. Do đó, các bài tập tạo thành một phần trọng yếu của công trình này; một nỗ lực rõ rệt đã được thực hiện nhằm giữ cho chúng mang tính cung cấp thông tin cao nhất có thể và chọn lọc những bài toán vừa thú vị vừa giàu tính giáo dục.

Trong nhiều cuốn sách, các bài tập dễ được trộn lẫn ngẫu nhiên giữa những bài cực kỳ khó. Tuy nhiên, một sự pha trộn tạp nham như vậy thường gây bất lợi bởi vì độc giả muốn biết trước một bài toán sẽ tốn khoảng bao lâu — nếu không, họ có thể sẽ bỏ qua luôn tất cả các bài toán. Một ví dụ kinh điển của tình huống như vậy là cuốn sách *Dynamic Programming* (Quy hoạch động) của Richard Bellman; đây là một công trình tiên phong, quan trọng, trong đó một nhóm các bài toán được tập hợp lại ở cuối một số chương dưới tiêu đề "Bài tập và Bài toán nghiên cứu" (Exercises and Research Problems), với những câu hỏi cực kỳ tầm thường xuất hiện ngay giữa những bài toán sâu sắc, chưa có lời giải. Có lời đồn rằng từng có người hỏi Tiến sĩ Bellman làm thế nào để phân biệt được bài tập với bài toán nghiên cứu, và ông đã trả lời, "Nếu bạn giải được nó, thì nó là một bài tập; bằng không thì đó là một bài toán nghiên cứu."

Có thể đưa ra những lý lẽ thuyết phục cho việc bao gồm cả các bài toán nghiên cứu lẫn những bài tập rất dễ trong một cuốn sách thuộc loại này; do đó, để giúp độc giả khỏi rơi vào tình thế tiến thoái lưỡng nan khi phải xác định bài nào thuộc loại nào, *các chỉ số đánh giá* (rating numbers) đã được cung cấp nhằm chỉ rõ mức độ khó. Những con số này có ý nghĩa tổng quát như sau:

| *Chỉ số* | *Ý nghĩa giải thích* |
| :--- | :--- |
| *00* | Một bài tập cực kỳ dễ, có thể trả lời ngay lập tức nếu đã hiểu nội dung của văn bản; một bài tập như vậy hầu như luôn có thể được giải "nhẩm trong đầu", trừ phi bạn đang làm nhiều việc cùng lúc. |
| *10* | Một bài toán đơn giản khiến bạn suy nghĩ lại về nội dung vừa đọc, nhưng hoàn toàn không khó. Bạn có thể làm xong bài này nhiều nhất là trong một phút; bút chì và giấy có thể hữu ích trong việc tìm ra lời giải. |
| *20* | Một bài toán trung bình kiểm tra mức độ hiểu cơ bản về nội dung văn bản, nhưng bạn có thể cần khoảng mười lăm hoặc hai mươi phút để trả lời nó một cách trọn vẹn. Thậm chí có thể là hai mươi lăm phút. |

<!-- [Vol. 4A | Book Page xii | PDF Page 13] -->
<a id="page-xii"></a>

| *Chỉ số* | *Ý nghĩa giải thích* |
| :--- | :--- |
| *30* | Một bài toán có độ khó và/hoặc độ phức tạp vừa phải; bài này có thể đòi hỏi hơn hai giờ làm việc để giải quyết thỏa đáng, hoặc thậm chí lâu hơn nếu đang bật TV. |
| *40* | Một bài toán khá khó hoặc dài, phù hợp làm đồ án môn học trong môi trường lớp học. Sinh viên có thể giải được bài toán trong một khoảng thời gian hợp lý, nhưng lời giải không hề tầm thường. |
| *50* | Một bài toán nghiên cứu chưa được giải quyết thỏa đáng, theo như tác giả được biết vào thời điểm viết sách, mặc dù đã có nhiều người thử sức. Nếu bạn tìm ra lời giải cho một bài toán như vậy, bạn nên viết nó thành bài báo để công bố; hơn nữa, tác giả của cuốn sách này sẽ rất trân trọng nếu được nghe tin về lời giải đó càng sớm càng tốt (miễn là nó đúng). |

Bằng cách nội suy trên thang đo "logarit" này, ý nghĩa của các chỉ số đánh giá khác trở nên rõ ràng. Ví dụ, chỉ số *17* biểu thị một bài tập đơn giản hơn mức trung bình một chút. Những bài toán có chỉ số *50* mà sau đó được một độc giả nào đó giải ra có thể sẽ xuất hiện với chỉ số *45* trong các ấn bản sau của cuốn sách, và trong bản đính chính đăng trên mạng Internet (xem trang iv).

Số dư của chỉ số đánh giá khi chia cho 5 cho biết khối lượng công việc chi tiết cần thực hiện. Như vậy, một bài tập có chỉ số *24* có thể mất nhiều thời gian để giải hơn một bài tập có chỉ số *25*, nhưng bài sau sẽ đòi hỏi nhiều sự sáng tạo hơn.

Tác giả đã cố gắng hết sức để gán các chỉ số đánh giá chính xác, nhưng rất khó để người ra đề biết chính xác bài toán sẽ khó khăn đến mức nào đối với một người khác khi tìm lời giải; và mỗi người đều có năng khiếu với một số dạng bài toán nhất định hơn những dạng khác. Hy vọng rằng các chỉ số đánh giá đại diện cho một sự ước lượng tốt về mức độ khó, nhưng chúng nên được xem là những hướng dẫn chung, chứ không phải những chỉ báo tuyệt đối.

Cuốn sách này được viết cho những độc giả có mức độ đào tạo và sự tinh thông toán học khác nhau; do đó, một số bài tập chỉ dành riêng cho những độc giả có thiên hướng toán học nhiều hơn. Chỉ số đánh giá sẽ có chữ *M* đứng trước nếu bài tập liên quan đến các khái niệm hoặc động cơ toán học ở mức độ lớn hơn mức cần thiết đối với một người chủ yếu chỉ quan tâm đến việc lập trình bản thân các thuật toán. Một bài tập được đánh dấu bằng hai chữ cái "*HM*" nếu lời giải của nó nhất thiết đòi hỏi kiến thức về giải tích hoặc toán học cao cấp khác không được phát triển trong cuốn sách này. Ký hiệu "*HM*" *không* nhất thiết hàm ý là bài toán khó.

Một số bài tập có dấu đầu mũi tên "**►**" đứng trước; ký hiệu này chỉ định những bài toán đặc biệt mang tính hướng dẫn cao và đặc biệt được khuyến nghị làm. Tất nhiên, không độc giả/sinh viên nào được kỳ vọng sẽ làm *tất cả* các bài tập, vì vậy những bài dường như có giá trị nhất đã được chọn lọc riêng ra. (Sự phân biệt này không có ý làm giảm giá trị của các bài tập khác!) Mỗi độc giả ít nhất nên thử giải tất cả các bài toán có chỉ số đánh giá từ *10* trở xuống; và các mũi tên có thể giúp chỉ ra những bài toán nào có chỉ số cao hơn nên được ưu tiên.

Một số mục có hơn 100 bài tập. Làm thế nào bạn có thể tìm được lối đi giữa muôn vàn bài tập như thế? Nhìn chung, trình tự của các bài tập có xu hướng đi theo trình tự

<!-- [Vol. 4A | Book Page xiii | PDF Page 14] -->
<a id="page-xiii"></a>

của các ý tưởng trong văn bản chính. Các bài tập liền kề nhau được xây dựng nối tiếp nhau, giống như trong những cuốn sách bài tập tiên phong của Pólya và Szegő. Các bài tập cuối cùng của một mục thường liên quan đến toàn bộ mục đó, hoặc giới thiệu những chủ đề bổ sung.

Lời giải cho hầu hết các bài tập xuất hiện trong phần đáp án. Xin hãy sử dụng chúng một cách khôn ngoan; đừng lật xem đáp án cho đến khi bạn đã thực sự nỗ lực tự mình giải bài toán, hoặc trừ phi bạn hoàn toàn không có thời gian để làm bài toán cụ thể này. *Sau khi* tìm ra lời giải của riêng mình hoặc đã cố gắng giải bài toán một cách nghiêm túc, bạn có thể thấy phần đáp án rất bổ ích và hữu dụng. Lời giải được đưa ra thường sẽ khá ngắn gọn, và nó sẽ phác thảo các chi tiết dưới giả định rằng trước đó bạn đã thực tâm cố gắng tự giải nó bằng phương tiện của chính mình. Đôi khi lời giải cung cấp ít thông tin hơn những gì được hỏi; nhưng thường thì nó cung cấp nhiều hơn. Hoàn toàn có khả năng bạn có một lời giải tốt hơn lời giải được công bố ở đây, hoặc bạn có thể phát hiện ra một sai sót trong lời giải đã in; trong trường hợp như vậy, tác giả sẽ rất vui lòng được biết chi tiết. Các lần in sau của cuốn sách này sẽ đưa ra những lời giải được cải tiến cùng với tên của người giải ở những chỗ thích hợp.

Khi làm một bài tập, nhìn chung bạn có thể sử dụng đáp án của các bài tập trước đó, trừ phi bị cấm làm vậy một cách cụ thể. Các chỉ số đánh giá đã được gán với lưu ý này trong đầu; do đó có thể xảy ra trường hợp bài tập $n + 1$ có chỉ số đánh giá thấp hơn bài tập $n$, mặc dù nó bao hàm kết quả của bài tập $n$ như một trường hợp đặc biệt.

| Tóm tắt các mã ký hiệu: | | | |
| :--- | :--- | :--- | :--- |
| | | *00* | Ngay lập tức |
| | | *10* | Đơn giản (một phút) |
| | | *20* | Trung bình (mười lăm phút) |
| **►** | Khuyến nghị | *30* | Khá khó |
| *M* | Định hướng toán học | *40* | Đồ án học kỳ |
| *HM* | Đòi hỏi "toán cao cấp" | *50* | Bài toán nghiên cứu |

### BÀI TẬP

**► 1.** *[00]* Chỉ số đánh giá "*M15*" có ý nghĩa là gì?

**2.** *[10]* Các bài tập trong một cuốn sách giáo khoa có thể mang lại giá trị gì cho người đọc?

**3.** *[HM45]* Chứng minh rằng mọi đa tạp 3 chiều đóng, đơn liên đều tương đương tôpô với một mặt cầu 3 chiều.

> *Nghệ thuật thu nhận một phần đáng kể sự rèn luyện bổ ích của nó*
> *từ việc bay ngược lại những định kiến đương nhiên.*
>
> — HENRY JAMES, "The Art of Fiction" (1884)

---

<!-- [Vol. 4A | Book Page xiv | PDF Page 15] -->
<a id="page-xiv"></a>

> *Tôi biết ơn tất cả những người bạn của mình,*
> *và ngay tại đây, ngay lúc này, tôi xin ghi lại lòng cảm kích đặc biệt nhất*
> *dành cho những người bạn mà, sau một khoảng thời gian lịch sự vừa đủ,*
> *đã ngừng hỏi tôi rằng, "Cuốn sách tiến triển thế nào rồi?"*
>
> — PETER J. GOMES, *The Good Book* (1996)

> *Cuối cùng tôi cũng trao cho thế giới một Tác phẩm mà tôi đã hứa hẹn từ lâu,*
> *và là tác phẩm mà, tôi e rằng, đã được đặt quá nhiều kỳ vọng.*
> *Sự chậm trễ trong việc xuất bản nó phải được quy cho, ở một mức độ đáng kể,*
> *lòng nhiệt thành phi thường mà những nhân vật lỗi lạc*
> *ở khắp mọi nơi đã thể hiện nhằm cung cấp thêm thông tin cho tôi.*
>
> — JAMES BOSWELL, *The Life of Samuel Johnson, LL.D.* (1791)

> *Tác giả đặc biệt biết ơn Công ty Xuất bản Addison–Wesley*
> *vì sự kiên nhẫn của họ khi chờ đợi trọn một thập kỷ cho bản thảo này*
> *kể từ ngày hợp đồng được ký kết.*
>
> — FRANK HARARY, *Graph Theory* (1969)

> *Một cậu bé bình thường vốn ghét cay ghét đắng căn bậc hai hay đại số*
> *lại tìm thấy niềm thích thú khi giải những câu đố có liên quan đến*
> *các nguyên lý tương tự, và có thể được dẫn dắt vào một lộ trình học tập*
> *giúp phát triển các năng khiếu toán học và sáng chế*
> *theo một cách khiến nhà tướng sọ học của gia đình cũng phải kinh ngạc.*
>
> — SAM LOYD, *The World of Puzzledom* (1896)

> *Bitte ein Bit! (Làm ơn cho một Bit!)*
>
> — Khẩu hiệu của hãng bia Bitburger Brauerei (1951)

---

<!-- [Vol. 4A | Book Page xv | PDF Page 16] -->
<a id="page-xv"></a>

## MỤC LỤC

| Mục | Trang |
| :--- | ---: |
| **Chương 7 — Tìm kiếm tổ hợp (Combinatorial Searching)** | **1** |
| 7.1. Số Không và Số Một (Zeros and Ones) | 47 |
| 7.1.1. Cơ sở đại số Boole (Boolean Basics) | 47 |
| 7.1.2. Tính giá trị hàm Boole (Boolean Evaluation) | 96 |
| 7.1.3. Các thủ thuật và kỹ thuật thao tác bit (Bitwise Tricks and Techniques) | 133 |
| 7.1.4. Biểu đồ quyết định nhị phân (Binary Decision Diagrams) | 202 |
| 7.2. Sinh tất cả các khả năng (Generating All Possibilities) | 281 |
| 7.2.1. Sinh các mẫu tổ hợp cơ bản (Generating Basic Combinatorial Patterns) | 281 |
| 7.2.1.1. Sinh tất cả các bộ $n$ phần tử (Generating all $n$-tuples) | 281 |
| 7.2.1.2. Sinh tất cả các hoán vị (Generating all permutations) | 319 |
| 7.2.1.3. Sinh tất cả các tổ hợp (Generating all combinations) | 355 |
| 7.2.1.4. Sinh tất cả các phân hoạch số (Generating all partitions) | 390 |
| 7.2.1.5. Sinh tất cả các phân hoạch tập hợp (Generating all set partitions) | 415 |
| 7.2.1.6. Sinh tất cả các cây (Generating all trees) | 440 |
| 7.2.1.7. Lịch sử và tài liệu tham khảo thêm (History and further references) | 486 |
| **Lời giải bài tập (Answers to Exercises)** | **514** |
| **Phụ lục A — Các bảng đại lượng số (Tables of Numerical Quantities)** | **818** |
| 1. Các hằng số cơ bản (hệ thập phân) | 818 |
| 2. Các hằng số cơ bản (hệ thập lục phân) | 819 |
| 3. Số điều hòa, Số Bernoulli, Số Fibonacci | 820 |
| **Phụ lục B — Bảng tra ký hiệu (Index to Notations)** | **822** |
| **Phụ lục C — Bảng tra thuật toán và định lý (Index to Algorithms and Theorems)** | **828** |
| **Phụ lục D — Bảng tra các bài toán tổ hợp (Index to Combinatorial Problems)** | **830** |
| **Bảng tra cứu và Thuật ngữ (Index and Glossary)** | **834** |

---

<!-- [Vol. 4A | Book Page xvi | PDF Page 17] -->
<a id="page-xvi"></a>

![Hommage à Bach.](../../assets/vol4a/fig_00_hommage_a_bach.png)
