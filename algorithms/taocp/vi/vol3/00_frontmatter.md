<!-- [Vol. 3 | Book Page ii | PDF Page 1] -->

**DONALD E. KNUTH** *Đại học Stanford*

**ADDISON–WESLEY**  
**Một thương hiệu xuất bản của Addison Wesley Longman, Inc.**

---

<!-- [Vol. 3 | Book Page iii | PDF Page 2] -->

Tập 3 / **Sắp xếp và Tìm kiếm**

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH
## ẤN BẢN LẦN THỨ HAI

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 3 | Book Page iv | PDF Page 3] -->

$\TeX$ là một nhãn hiệu thương mại của Hội Toán học Hoa Kỳ (American Mathematical Society)  
`METAFONT` là một nhãn hiệu thương mại của Addison–Wesley

**Dữ liệu Biên mục xuất bản của Thư viện Quốc hội Hoa Kỳ**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth. -- 2nd ed.
  xiv,780 p.  24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms. -- v. 3. Sorting and Searching.
  ISBN 0-201-03809-9 (v. 1)
  ISBN 0-201-03822-6 (v. 2)
  ISBN 0-201-89685-0 (v. 3)
  1. Electronic digital computers--Programming.  I. Title.
QA76.6.K64  1997            001.6'42                   73-1830
                                                           CIP
```

Trang mạng `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` chứa thông tin hiện thời về cuốn sách này và các cuốn sách liên quan.

Bản quyền © 1998 bởi Addison Wesley Longman

Mọi quyền được bảo lưu. Không một phần nào của ấn phẩm này được phép sao chép, lưu trữ trong hệ thống truy xuất, hoặc truyền tải dưới bất kỳ hình thức nào hay bằng bất kỳ phương tiện nào, dù là điện tử, cơ học, chụp ảnh, ghi âm, hay cách khác, mà không có sự đồng ý trước bằng văn bản của nhà xuất bản. Được in tại Hợp chúng quốc Hoa Kỳ. Xuất bản đồng thời tại Canada.

ISBN 0-201-89685-0  
Văn bản được in trên giấy không chứa axit  
1 2 3 4 5 6 7 8 9 MA 0201009998  
Lần in thứ nhất, tháng 3 năm 1998

---

<!-- [Vol. 3 | Book Page v | PDF Page 4] -->

## LỜI TỰA

> *Nấu nướng đã trở thành một nghệ thuật,*
> *một môn khoa học cao quý;*
> *những người đầu bếp là những quý ông.*
> — TITUS LIVIUS, *Ab Urbe Condita* XXXIX.vi
> (Robert Burton, *Anatomy of Melancholy* 1.2.2.2)

CUỐN SÁCH NÀY tạo thành một phần tiếp theo tự nhiên cho phần tài liệu về các cấu trúc thông tin trong Chương 2 của Tập 1, bởi vì nó bổ sung thêm khái niệm dữ liệu được sắp thứ tự tuyến tính vào các ý tưởng cấu trúc cơ bản khác.

Tựa đề "Sắp xếp và Tìm kiếm" ("Sorting and Searching") nghe có vẻ như cuốn sách này chỉ dành cho những người lập trình hệ thống vốn quan tâm đến việc xây dựng các chương trình sắp xếp đa dụng hoặc các ứng dụng truy xuất thông tin. Nhưng trên thực tế, lĩnh vực sắp xếp và tìm kiếm cung cấp một khuôn khổ lý tưởng để thảo luận về hàng loạt các vấn đề tổng quát quan trọng:
- Các thuật toán tốt được khám phá như thế nào?
- Làm thế nào để có thể cải tiến các thuật toán và chương trình cho trước?
- Làm thế nào để phân tích hiệu quả của các thuật toán bằng toán học?
- Làm thế nào một người có thể lựa chọn một cách hợp lý giữa các thuật toán khác nhau cho cùng một tác vụ?
- Theo những nghĩa nào thì các thuật toán có thể được chứng minh là "tốt nhất có thể"?
- Lý thuyết tính toán tương tác với các cân nhắc thực tế như thế nào?
- Làm thế nào các bộ nhớ ngoài như băng từ, trống từ, hay đĩa từ có thể được sử dụng một cách hiệu quả với các cơ sở dữ liệu lớn?

Thật vậy, tôi tin rằng hầu như *mọi* khía cạnh quan trọng của lập trình đều nảy sinh ở đâu đó trong bối cảnh của việc sắp xếp hoặc tìm kiếm!

Tập sách này bao gồm Chương 5 và Chương 6 của toàn bộ bộ sách. Chương 5 quan tâm đến việc sắp xếp theo thứ tự; đây là một chủ đề lớn được chia chủ yếu thành hai phần, sắp xếp trong và sắp xếp ngoài. Ngoài ra còn có các mục bổ trợ, phát triển các lý thuyết phụ trợ về các hoán vị (Mục 5.1) và về các kỹ thuật tối ưu để sắp xếp (Mục 5.3). Chương 6 giải quyết bài toán tìm kiếm các mục được chỉ định trong các bảng hoặc các tệp; phần này được chia nhỏ thành các phương pháp tìm kiếm tuần tự, hoặc bằng cách so sánh các khóa, hoặc bằng các tính chất số (digital properties), hoặc bằng cách băm (hashing), và sau đó bài toán khó hơn về truy xuất theo khóa phụ được xem xét. Có một lượng tương tác đáng ngạc nhiên

<!-- [Vol. 3 | Book Page vi | PDF Page 5] -->

giữa cả hai chương, với những sự tương đồng mạnh mẽ gắn kết các chủ đề lại với nhau. Hai dạng cấu trúc thông tin quan trọng cũng được thảo luận, bên cạnh những cấu trúc đã được xét trong Chương 2, cụ thể là hàng đợi ưu tiên (Mục 5.2.3) và danh sách tuyến tính được biểu diễn dưới dạng cây cân bằng (Mục 6.2.3).

Giống như Tập 1 và Tập 2, cuốn sách này bao gồm rất nhiều tài liệu không xuất hiện trong các ấn phẩm khác. Nhiều người đã tử tế viết thư cho tôi về những ý tưởng của họ, hoặc trò chuyện với tôi về chúng, và tôi hy vọng rằng tôi đã không làm sai lệch tài liệu đi quá nhiều khi trình bày lại bằng lời văn của chính mình.

Tôi đã không có thời gian để lục tìm kho tài liệu bằng sáng chế một cách có hệ thống; thực ra, tôi kịch liệt phản đối xu hướng hiện nay là tìm kiếm bằng sáng chế cho các thuật toán (xem Mục 5.4.5). Nếu ai đó gửi cho tôi bản sao của một bằng sáng chế có liên quan mà hiện chưa được trích dẫn trong cuốn sách này, tôi sẽ nghiêm túc dẫn chiếu đến nó trong các ấn bản tương lai. Tuy nhiên, tôi muốn khuyến khích mọi người tiếp tục truyền thống toán học hàng thế kỷ nay là đưa các thuật toán mới được khám phá vào phạm vi công cộng (public domain). Có nhiều cách tốt hơn để kiếm sống hơn là ngăn cản người khác sử dụng những đóng góp của mình cho khoa học máy tính.

Trước khi nghỉ hưu ngừng giảng dạy, tôi đã sử dụng cuốn sách này làm giáo trình cho môn học thứ hai của sinh viên về cấu trúc dữ liệu, ở trình độ từ năm thứ ba đại học đến cao học, lược bỏ phần lớn các nội dung toán học. Tôi cũng đã sử dụng các phần toán học của cuốn sách này làm cơ sở cho các khóa học trình độ sau đại học về phân tích thuật toán, đặc biệt nhấn mạnh các Mục 5.1, 5.2.2, 6.3, và 6.4. Một khóa học sau đại học về độ phức tạp tính toán cụ thể cũng có thể dựa trên các Mục 5.3 và 5.4.4, kết hợp với các Mục 4.3.3, 4.6.3, và 4.6.4 của Tập 2.

Phần lớn cuốn sách này là tự khép kín, ngoại trừ những cuộc thảo luận đôi lúc liên quan đến máy tính `MIX` đã được giải thích trong Tập 1. Phụ lục B chứa một bản tóm tắt các ký hiệu toán học được sử dụng, một số trong đó hơi khác một chút so với những ký hiệu thường thấy trong các sách toán truyền thống.

### Lời tựa cho Ấn bản lần thứ hai

Ấn bản mới này đồng bộ với ấn bản lần thứ ba của Tập 1 và Tập 2, trong đó tôi đã có thể chào mừng sự hoàn thành của $\TeX$ và `METAFONT` bằng cách áp dụng chính những hệ thống đó vào các ấn phẩm mà chúng được thiết kế để phục vụ.

Việc chuyển đổi sang định dạng điện tử đã mang lại cho tôi cơ hội rà soát lại từng từ trong văn bản và từng dấu câu. Tôi đã cố gắng giữ lại sự hào hứng trẻ trung của những câu văn gốc trong khi có lẽ bổ sung thêm một số đánh giá chín chắn hơn. Hàng chục bài tập mới đã được thêm vào; hàng chục bài tập cũ đã được cung cấp lời giải mới và cải tiến hơn. Những thay đổi xuất hiện ở khắp mọi nơi, nhưng đáng kể nhất là trong các Mục 5.1.4 (về hoán vị và bảng Young), 5.3 (về sắp xếp tối ưu), 5.4.9 (về sắp xếp trên đĩa), 6.2.2 (về entropy), 6.4 (về băm phổ dụng), và 6.5 (về cây đa chiều và cây tiền tố trie).

<!-- [Vol. 3 | Book Page vii | PDF Page 6] -->

> 🚧 Tuy nhiên, *Nghệ thuật Lập trình Máy tính* vẫn là một công trình đang tiếp diễn. Nghiên cứu về sắp xếp và tìm kiếm tiếp tục phát triển với tốc độ phi thường. Do đó một số phần của cuốn sách này được đặt đầu đề bằng một biểu tượng "đang thi công", nhằm cáo lỗi về thực tế rằng phần tài liệu đó chưa được cập nhật mới nhất. Chẳng hạn, nếu hôm nay tôi dạy một lớp đại học về cấu trúc dữ liệu, chắc chắn tôi sẽ thảo luận khá kỹ về các cấu trúc ngẫu nhiên hóa như cây đống (treap); nhưng ở thời điểm hiện tại, tôi chỉ có thể trích dẫn các bài báo chính về chủ đề này, và thông báo kế hoạch cho một Mục 6.2.5 trong tương lai (xem trang 478). Các hồ sơ lưu trữ của tôi đang căng phồng những tư liệu quan trọng mà tôi dự định sẽ đưa vào ấn bản lần thứ ba, hoàn chỉnh và huy hoàng của Tập 3, có lẽ là 17 năm nữa kể từ bây giờ. Nhưng tôi phải hoàn thành Tập 4 và Tập 5 trước đã, và tôi không muốn trì hoãn việc xuất bản chúng thêm bất kỳ khoảng thời gian nào vượt quá mức tuyệt đối cần thiết.

Tôi vô cùng biết ơn hàng trăm người đã giúp tôi thu thập và tinh chỉnh nguồn tài liệu này trong suốt 35 năm qua. Phần lớn công việc nặng nhọc để chuẩn bị ấn bản mới đã được hoàn thành bởi Phyllis Winkler (người đã đưa văn bản của ấn bản thứ nhất sang dạng $\TeX$), bởi Silvio Levy (người đã biên tập nó một cách sâu rộng và giúp chuẩn bị hàng chục hình minh họa), và bởi Jeffrey Oldham (người đã chuyển đổi hơn 250 hình minh họa gốc sang định dạng `METAPOST`). Đội ngũ sản xuất tại Addison–Wesley cũng đã hỗ trợ cực kỳ đắc lực, như thường lệ.

Tôi đã sửa mọi lỗi mà các độc giả tinh tường phát hiện ra trong ấn bản thứ nhất — cũng như một số sai sót mà, than ôi, không ai nhận thấy — và tôi đã cố gắng tránh đưa thêm lỗi mới vào phần tài liệu mới. Tuy nhiên, tôi cho rằng một số khiếm khuyết vẫn còn sót lại, và tôi muốn sửa chúng càng sớm càng tốt. Do đó tôi sẽ vui vẻ trả \$2.56 cho người đầu tiên tìm ra mỗi lỗi kỹ thuật, lỗi in ấn, hoặc lỗi lịch sử. Trang mạng được dẫn chiếu ở trang iv chứa danh sách hiện thời của tất cả các đính chính đã được báo cáo cho tôi.

*Stanford, California*  
*Tháng 2 năm 1998*  
D. E. K.

> *Có những Đặc quyền chung nhất định của một Nhà văn,*
> *mà Lợi ích của chúng, tôi hy vọng, sẽ không có Lý do gì để nghi ngờ;*
> *Đặc biệt là, ở những chỗ tôi không được hiểu rõ, người ta sẽ kết luận rằng,*
> *có một điều gì đó vô cùng hữu ích và uyên thâm đang ẩn giấu bên dưới.*
> — JONATHAN SWIFT, *Tale of a Tub*, Lời tựa (1704)

---

<!-- [Vol. 3 | Book Page ix | PDF Page 7] -->

## GHI CHÚ VỀ CÁC BÀI TẬP

CÁC BÀI TẬP trong bộ sách này được thiết kế cho việc tự học cũng như học trên lớp. Thật khó, nếu không muốn nói là không thể, để bất kỳ ai học một môn học thuần túy bằng cách đọc về nó, mà không áp dụng thông tin đó vào các bài toán cụ thể và nhờ vậy được khuyến khích suy nghĩ về những gì đã đọc. Hơn nữa, tất cả chúng ta đều học tốt nhất những điều mà chính chúng ta tự khám phá ra. Do đó các bài tập tạo thành một phần trọng yếu của bộ sách này; một nỗ lực rõ rệt đã được thực hiện nhằm giữ cho chúng chứa đựng nhiều thông tin nhất có thể và chọn lọc những bài toán vừa thú vị vừa mang tính hướng dẫn cao.

Trong nhiều cuốn sách, các bài tập dễ được trộn lẫn một cách ngẫu nhiên giữa những bài cực kỳ khó. Điều này đôi khi thật đáng tiếc vì độc giả thích biết trước một bài toán sẽ tốn khoảng bao lâu — nếu không họ có thể sẽ bỏ qua tất cả các bài toán. Một ví dụ kinh điển của tình huống như vậy là cuốn sách *Dynamic Programming* (Quy hoạch động) của Richard Bellman; đây là một công trình tiên phong, quan trọng, trong đó một nhóm các bài toán được tập hợp lại cùng nhau ở cuối một số chương dưới tiêu đề "Bài tập và Bài toán Nghiên cứu" ("Exercises and Research Problems"), với những câu hỏi cực kỳ tầm thường xuất hiện ngay giữa những bài toán sâu sắc, chưa có lời giải. Người ta đồn rằng có lần ai đó đã hỏi Tiến sĩ Bellman làm thế nào để phân biệt được các bài tập với các bài toán nghiên cứu, và ông đã trả lời: "Nếu bạn giải được nó, thì đó là một bài tập; bằng không thì đó là một bài toán nghiên cứu."

Có thể đưa ra những lý lẽ xác đáng cho việc đưa cả các bài toán nghiên cứu lẫn các bài tập rất dễ vào một cuốn sách thuộc thể loại này; do đó, để cứu độc giả khỏi tình thế tiến thoái lưỡng nan có thể xảy ra khi phải xác định bài nào thuộc loại nào, *các chỉ số đánh giá* (*rating numbers*) đã được cung cấp để chỉ mức độ khó. Những con số này có ý nghĩa tổng quát như sau:

| Chỉ số | Ý nghĩa |
| :--- | :--- |
| *00* | Một bài tập cực kỳ dễ, có thể trả lời ngay lập tức nếu đã hiểu nội dung trong văn bản; một bài tập như vậy hầu như luôn có thể được giải "nhẩm trong đầu". |
| *10* | Một bài toán đơn giản khiến bạn phải suy ngẫm lại về những nội dung vừa đọc, nhưng hoàn toàn không khó. Bạn có thể làm bài này nhiều nhất là trong một phút; bút chì và giấy có thể hữu ích trong việc tìm ra lời giải. |
| *20* | Một bài toán trung bình kiểm tra mức độ hiểu cơ bản về tài liệu trong văn bản, nhưng bạn có thể cần khoảng mười lăm hoặc hai mươi phút để trả lời nó một cách trọn vẹn. |

<!-- [Vol. 3 | Book Page x | PDF Page 8] -->

| Chỉ số | Ý nghĩa |
| :--- | :--- |
| *30* | Một bài toán có độ khó và/hoặc độ phức tạp vừa phải; bài này có thể đòi hỏi hơn hai giờ làm việc để giải quyết một cách thỏa đáng, hoặc thậm chí lâu hơn nếu đang bật TV. |
| *40* | Một bài toán khá khó hoặc dài, phù hợp làm đồ án môn học trong các tình huống lớp học. Một sinh viên sẽ có thể giải được bài toán trong một khoảng thời gian hợp lý, nhưng lời giải không hề tầm thường. |
| *50* | Một bài toán nghiên cứu vẫn chưa được giải quyết một cách thỏa đáng, theo như tác giả được biết vào thời điểm viết sách, mặc dù nhiều người đã thử sức. Nếu bạn tìm ra câu trả lời cho một bài toán như vậy, bạn nên viết nó thành bài báo để công bố; hơn nữa, tác giả của cuốn sách này sẽ rất trân trọng nếu được nghe tin về lời giải đó càng sớm càng tốt (miễn là nó đúng). |

Bằng cách nội suy trong thang đo "lôgarit" này, ý nghĩa của các chỉ số đánh giá khác trở nên rõ ràng. Ví dụ, chỉ số *17* sẽ biểu thị một bài tập đơn giản hơn mức trung bình một chút. Các bài toán có chỉ số *50* mà sau đó được giải bởi một độc giả nào đó có thể sẽ xuất hiện với chỉ số *45* trong các ấn bản sau của cuốn sách, và trong bản đính chính được đăng trên mạng Internet (xem trang iv).

Số dư của chỉ số đánh giá khi chia cho 5 biểu thị khối lượng công việc chi tiết cần thực hiện. Như vậy, một bài tập có chỉ số *24* có thể mất nhiều thời gian để giải hơn một bài tập có chỉ số *25*, nhưng bài sau sẽ đòi hỏi nhiều sự sáng tạo hơn.

Tác giả đã cố gắng hết sức để gán các chỉ số đánh giá chính xác, nhưng thật khó cho người ra đề có thể biết chính xác bài toán đó sẽ gây khó khăn đến mức nào đối với người khác khi tìm lời giải; và mỗi người đều có năng khiếu với một số dạng bài toán nhất định hơn so với những dạng khác. Hy vọng rằng các chỉ số đánh giá thể hiện một phỏng đoán tốt về mức độ khó, nhưng chúng nên được xem như những hướng dẫn chung, chứ không phải là những chỉ báo tuyệt đối.

Cuốn sách này được viết cho những độc giả có mức độ rèn luyện và sự tinh thông toán học khác nhau; do đó, một số bài tập chỉ dành cho những độc giả có thiên hướng toán học nhiều hơn. Chỉ số đánh giá có chữ *M* đứng trước nếu bài tập liên quan đến các khái niệm hoặc động cơ toán học ở mức độ lớn hơn mức cần thiết đối với một người chủ yếu chỉ quan tâm đến việc lập trình bản thân các thuật toán. Một bài tập được đánh dấu bằng các chữ cái "*HM*" nếu lời giải của nó nhất thiết đòi hỏi kiến thức về giải tích hoặc toán học cao cấp khác không được phát triển trong cuốn sách này. Ký hiệu "*HM*" *không* nhất thiết ngụ ý là bài toán khó.

Một số bài tập có hình đầu mũi tên "►" đứng trước; ký hiệu này chỉ định các bài toán đặc biệt mang tính hướng dẫn và đặc biệt được khuyến khích làm. Tất nhiên, không độc giả/sinh viên nào được kỳ vọng sẽ làm *tất cả* các bài tập, vì vậy những bài dường như có giá trị nhất đã được tách riêng ra. (Điều này không có ý làm giảm giá trị của các bài tập khác!) Mỗi độc giả ít nhất nên thử giải tất cả các bài toán có chỉ số từ *10* trở xuống; và các mũi tên có thể giúp chỉ ra những bài toán nào có chỉ số cao hơn nên được ưu tiên.

Lời giải cho hầu hết các bài tập xuất hiện trong phần đáp án. Xin hãy sử dụng chúng một cách khôn ngoan; đừng lật xem đáp án cho đến khi bạn đã thực sự nỗ lực

<!-- [Vol. 3 | Book Page xi | PDF Page 9] -->

tự mình giải bài toán, hoặc trừ khi bạn hoàn toàn không có thời gian để làm bài toán cụ thể này. *Sau khi* có được lời giải của riêng mình hoặc đã thử sức một cách nghiêm túc với bài toán, bạn có thể thấy phần đáp án rất bổ ích và hữu dụng. Lời giải được đưa ra thường sẽ khá ngắn gọn, và nó sẽ phác thảo các chi tiết dưới giả định rằng trước đó bạn đã nghiêm túc cố gắng tự giải nó bằng khả năng của mình. Đôi khi lời giải đưa ra ít thông tin hơn những gì được hỏi; nhưng thường thì nó đưa ra nhiều hơn. Hoàn toàn có khả năng bạn có một câu trả lời tốt hơn câu trả lời được in ở đây, hoặc bạn có thể phát hiện ra một lỗi trong lời giải đã in; trong trường hợp như vậy, tác giả sẽ rất vui lòng được biết chi tiết. Các ấn bản sau của cuốn sách này sẽ đưa ra các lời giải được cải tiến cùng với tên của người giải ở những chỗ thích hợp.

Khi làm một bài tập, nhìn chung bạn có thể sử dụng đáp án của các bài tập trước đó, trừ khi điều này bị cấm rõ ràng. Các chỉ số đánh giá đã được gán với lưu ý này; do đó có thể xảy ra trường hợp bài tập $n + 1$ có chỉ số thấp hơn bài tập $n$, mặc dù nó bao gồm kết quả của bài tập $n$ như một trường hợp đặc biệt.

```text
Tóm tắt các mã ký hiệu:

►   Được khuyến nghị
M   Có định hướng toán học
HM  Đòi hỏi "toán cao cấp"

00  Làm được ngay
10  Đơn giản (một phút)
20  Trung bình (mười lăm phút)
30  Khá khó
40  Đồ án môn học
50  Bài toán nghiên cứu
```

### BÀI TẬP

- ► **1.** $[00]$ Chỉ số đánh giá "*M20*" có ý nghĩa gì?
- **2.** $[10]$ Các bài tập trong một cuốn sách giáo khoa có thể mang lại giá trị gì cho người đọc?
- **3.** $[HM45]$ Chứng minh rằng khi $n$ là một số nguyên, $n > 2$, phương trình $x^n + y^n = z^n$ không có nghiệm nguyên dương $x, y, z$.

> *Hai giờ tập luyện mỗi ngày ... sẽ là đủ*
> *để giữ cho một chú ngựa luôn sung sức cho công việc của mình.*
> — M. H. MAHON, *The Handy Horse Book* (1865)

---

<!-- [Vol. 3 | Book Page xii | PDF Page 10] -->

## MỤC LỤC

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| **Chương 5** | **Sắp xếp** | **1** |
| \*5.1. | Các tính chất tổ hợp của hoán vị | 11 |
| \*5.1.1. | Nghịch thế | 11 |
| \*5.1.2. | Hoán vị của một đa tập hợp | 22 |
| \*5.1.3. | Các mạch đơn điệu (Runs) | 35 |
| \*5.1.4. | Bảng Young (Tableaux) và phép đối hợp (Involutions) | 47 |
| 5.2. | Sắp xếp trong | 73 |
| 5.2.1. | Sắp xếp bằng cách chèn | 80 |
| 5.2.2. | Sắp xếp bằng cách đổi chỗ | 105 |
| 5.2.3. | Sắp xếp bằng cách chọn | 138 |
| 5.2.4. | Sắp xếp bằng cách trộn | 158 |
| 5.2.5. | Sắp xếp bằng cách phân phối | 168 |
| 5.3. | Sắp xếp tối ưu | 180 |
| 5.3.1. | Sắp xếp với số phép so sánh tối thiểu | 180 |
| \*5.3.2. | Trộn với số phép so sánh tối thiểu | 197 |
| \*5.3.3. | Chọn với số phép so sánh tối thiểu | 207 |
| \*5.3.4. | Mạng sắp xếp | 219 |
| 5.4. | Sắp xếp ngoài | 248 |
| 5.4.1. | Trộn nhiều đường và chọn thay thế | 252 |
| \*5.4.2. | Trộn đa pha | 267 |
| \*5.4.3. | Trộn tầng (Cascade Merge) | 288 |
| \*5.4.4. | Đọc băng từ theo chiều ngược | 299 |
| \*5.4.5. | Sắp xếp dao động | 311 |
| \*5.4.6. | Các cân nhắc thực tế cho việc trộn trên băng từ | 317 |
| \*5.4.7. | Sắp xếp theo cơ số ở bộ nhớ ngoài | 343 |
| \*5.4.8. | Sắp xếp với hai băng từ | 348 |
| \*5.4.9. | Đĩa từ và trống từ | 356 |
| 5.5. | Tóm tắt, Lịch sử, và Tài liệu tham khảo | 380 |
| **Chương 6** | **Tìm kiếm** | **392** |
| 6.1. | Tìm kiếm tuần tự | 396 |
| 6.2. | Tìm kiếm bằng cách so sánh các khóa | 409 |
| 6.2.1. | Tìm kiếm trên một bảng đã sắp thứ tự | 409 |
| 6.2.2. | Tìm kiếm trên cây nhị phân | 426 |
| 6.2.3. | Cây cân bằng | 458 |
| 6.2.4. | Cây nhiều đường | 481 |

<!-- [Vol. 3 | Book Page xiii | PDF Page 11] -->

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| 6.3. | Tìm kiếm số (Digital Searching) | 492 |
| 6.4. | Băm (Hashing) | 513 |
| 6.5. | Truy xuất trên các khóa phụ | 559 |
| **Đáp án các bài tập** | | **584** |
| **Phụ lục A** | **Các bảng đại lượng số** | **748** |
| 1. | Các hằng số cơ bản (thập phân) | 748 |
| 2. | Các hằng số cơ bản (bát phân) | 749 |
| 3. | Số điều hòa, Số Bernoulli, Số Fibonacci | 750 |
| **Phụ lục B** | **Chỉ mục các ký hiệu** | **752** |
| **Chỉ mục và Thuật ngữ** | | **757** |
