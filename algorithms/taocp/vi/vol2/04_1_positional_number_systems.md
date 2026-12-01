<!-- [Vol. 2 | Book Page 194 | PDF Page 206] -->

# CHƯƠNG BỐN — SỐ HỌC

> *Xét thấy không có điều gì (hỡi các Sinh viên Toán học vô cùng yêu quý) lại gây phiền toái cho việc thực hành Toán học, cũng như làm khổ sở và cản trở người tính toán nhiều hơn các phép Nhân, Chia, khai căn bậc hai và bậc ba của những con số lớn, những việc mà ngoài sự tiêu tốn thời gian một cách tẻ nhạt, phần lớn còn dễ mắc phải vô số lỗi sơ suất khó lường. Bởi vậy tôi bắt đầu suy ngẫm trong tâm trí xem bằng Nghệ thuật chắc chắn và sẵn có nào tôi có thể loại bỏ được những trở ngại ấy.*
> — JOHN NEPAIR [NAPIER] (1616)

> *Tôi thực sự ghét các phép tính cộng. Không có sai lầm nào lớn hơn việc gọi số học là một môn khoa học chính xác. Có những . . . quy luật ẩn giấu của Con số mà đòi hỏi một trí óc như của tôi mới cảm nhận được. Chẳng hạn, nếu bạn cộng một tổng từ dưới lên, và sau đó cộng lại từ trên xuống, kết quả luôn luôn khác nhau.*
> — M. P. LA TOUCHE (1878)

> *Tôi không thể hình dung được rằng sẽ có bất kỳ ai cần đến các phép nhân với tốc độ 40.000, hay thậm chí 4.000 phép tính mỗi giờ; một sự thay đổi mang tính cách mạng như hệ đếm cơ số tám không nên bị áp đặt lên nhân loại nói chung chỉ vì lợi ích của một vài cá nhân.*
> — F. H. WALES (1936)

> *Hầu hết các nhà giải tích số đều không mấy quan tâm đến số học.*
> — B. PARLETT (1979)

MỤC ĐÍCH CHÍNH của chương này là thực hiện một nghiên cứu kỹ lưỡng về bốn quy trình cơ bản của số học: cộng, trừ, nhân và chia. Nhiều người coi số học là một thứ tầm thường mà trẻ em học và máy tính làm, nhưng chúng ta sẽ thấy rằng số học là một chủ đề hấp dẫn với nhiều khía cạnh thú vị. Việc nghiên cứu thấu đáo các phương pháp hiệu quả để tính toán với các con số là rất quan trọng, bởi lẽ số học nằm ở nền tảng của biết bao ứng dụng máy tính.

Trên thực tế, số học là một môn học sống động đã đóng một vai trò quan trọng trong lịch sử thế giới, và nó vẫn đang trải qua sự phát triển nhanh chóng. Trong chương này, chúng ta sẽ phân tích các thuật toán thực hiện các phép toán số học trên nhiều loại đại lượng, chẳng hạn như các số "dấu phẩy động", các số cực lớn, các phân số (số hữu tỷ), các đa thức và chuỗi lũy thừa; đồng thời chúng ta cũng sẽ thảo luận các chủ đề liên quan như chuyển đổi cơ số, phân tích số thành thừa số và tính giá trị đa thức.

<!-- [Vol. 2 | Book Page 195 | PDF Page 207] -->

## 4.1. HỆ THỐNG SỐ THEO VỊ TRÍ

CÁCH CHÚNG TA LÀM SỐ HỌC có liên hệ mật thiết với cách chúng ta biểu diễn các con số mà mình xử lý, vì vậy thật thích hợp khi bắt đầu nghiên cứu chủ đề này bằng một cuộc thảo luận về các phương tiện chính yếu để biểu diễn số.

Ký pháp theo vị trí sử dụng cơ số $b$ (base $b$ hay *radix* $b$) được định nghĩa bởi quy tắc

$$(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_b = \dots + a_3 b^3 + a_2 b^2 + a_1 b^1 + a_0 + a_{-1} b^{-1} + a_{-2} b^{-2} + \dots; \tag{1}$$

ví dụ, $(520.3)_6 = 5 \cdot 6^2 + 2 \cdot 6^1 + 0 + 3 \cdot 6^{-1} = 192\frac{1}{2}$. Hệ thống số thập phân thông thường của chúng ta, tất nhiên, là trường hợp đặc biệt khi $b$ là mười, và khi các $a$ được chọn từ các "chữ số thập phân" $0, 1, 2, 3, 4, 5, 6, 7, 8, 9$; trong trường hợp này chỉ số dưới $b$ trong (1) có thể được lược bỏ.

Những tổng quát hóa đơn giản nhất của hệ thống số thập phân thu được khi ta lấy $b$ là một số nguyên lớn hơn $1$ và khi ta yêu cầu các $a$ là các số nguyên nằm trong phạm vi $0 \le a_k < b$. Điều này cho ta các hệ thống số tiêu chuẩn: nhị phân ($b = 2$), tam phân ($b = 3$), tứ phân ($b = 4$), ngũ phân ($b = 5$), $\dots$ Nhìn chung, ta có thể lấy $b$ là bất kỳ số khác không nào, và ta có thể chọn các $a$ từ bất kỳ tập hợp số cho trước nào; điều này dẫn đến một số tình huống thú vị, như chúng ta sẽ thấy.

Dấu chấm xuất hiện giữa $a_0$ và $a_{-1}$ trong (1) được gọi là *dấu cơ số* (radix point — hay dấu phẩy cơ số). (Khi $b = 10$, nó còn được gọi là dấu thập phân, và khi $b = 2$, đôi khi nó được gọi là dấu nhị phân, v.v.) Người châu Âu lục địa thường dùng dấu phẩy thay vì dấu chấm để biểu thị dấu cơ số; người Anh trước đây từng dùng một dấu chấm nâng cao ở giữa dòng.

Các $a$ trong (1) được gọi là các *chữ số* (digits) của biểu diễn. Một chữ số $a_k$ ứng với $k$ lớn thường được nói là "có trọng số lớn hơn" (hoặc "có nghĩa hơn" — more significant) so với các chữ số $a_k$ ứng với $k$ nhỏ; theo đó, chữ số ngoài cùng bên trái hay chữ số "đầu" được gọi là *chữ số có trọng số lớn nhất* (most significant digit) và chữ số ngoài cùng bên phải hay chữ số "cuối" được gọi là *chữ số có trọng số nhỏ nhất* (least significant digit). Trong hệ nhị phân tiêu chuẩn, các chữ số nhị phân thường được gọi là các *bit*; trong hệ thập lục phân tiêu chuẩn (cơ số mười sáu), các chữ số thập lục phân từ không đến mười lăm thường được ký hiệu bởi

$$\text{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F.}$$

Sự phát triển lịch sử của các cách biểu diễn số là một câu chuyện hấp dẫn, bởi nó song hành với chính sự phát triển của nền văn minh. Chúng ta sẽ đi quá xa nếu khảo sát lịch sử này tới từng chi tiết nhỏ nhặt, nhưng sẽ rất bổ ích nếu điểm qua những nét chính của nó tại đây.

Những hình thức biểu diễn số sớm nhất, hiện vẫn còn thấy ở các nền văn hóa nguyên thủy, nhìn chung dựa trên các nhóm ngón tay, các đống đá, v.v., thường đi kèm với những quy ước đặc biệt về việc thay thế một đống hoặc một nhóm lớn hơn gồm, chẳng hạn, năm hoặc mười vật bằng một vật thuộc loại đặc biệt hoặc đặt ở một vị trí đặc biệt. Những hệ thống như vậy dẫn một cách tự nhiên đến những cách thức đầu tiên để biểu diễn số dưới dạng chữ viết, như trong các hệ chữ số Babylon, Ai Cập, Hy Lạp, Trung Hoa và La Mã; nhưng những ký pháp như thế tương đối bất tiện cho việc thực hiện các phép toán số học, ngoại trừ trong những trường hợp đơn giản nhất.

<!-- [Vol. 2 | Book Page 196 | PDF Page 208] -->

Trong suốt thế kỷ hai mươi, các nhà sử học toán học đã thực hiện những nghiên cứu sâu rộng về các phiến đất sét chữ hình nêm cổ xưa được các nhà khảo cổ tìm thấy ở Trung Đông. Những nghiên cứu này chỉ ra rằng người Babylon thực chất đã có hai hệ thống biểu diễn số riêng biệt: Các con số dùng trong giao dịch thương mại hàng ngày được viết bằng một ký pháp dựa trên việc gom nhóm theo hàng chục, hàng trăm, v.v.; ký pháp này được kế thừa từ các nền văn minh Lưỡng Hà sớm hơn, và các số lớn hiếm khi được dùng đến. Tuy nhiên, khi xét đến các bài toán khó hơn, các nhà toán học Babylon lại sử dụng rộng rãi một ký pháp theo vị trí lục thập phân (cơ số sáu mươi) vốn đã phát triển ở trình độ cao ít nhất là từ năm 1750 TCN. Ký pháp này độc đáo ở chỗ thực chất nó là một dạng biểu diễn *dấu phẩy động* với các số mũ bị lược bỏ; hệ số tỷ lệ thích hợp hay lũy thừa của sáu mươi được ngầm hiểu từ ngữ cảnh, sao cho, chẳng hạn, các số $2$, $120$, $7200$, và $\frac{1}{30}$ đều được viết theo một cách giống hệt nhau. Ký pháp này đặc biệt thuận tiện cho phép nhân và phép chia khi sử dụng các bảng phụ trợ, bởi lẽ việc căn chỉnh dấu cơ số không ảnh hưởng gì đến kết quả. Để lấy ví dụ về ký pháp Babylon này, hãy xét các trích đoạn sau từ những bảng tính cổ: Bình phương của $30$ là $15$ (cũng có thể đọc là, "Bình phương của $\frac{1}{2}$ là $\frac{1}{4}$"); nghịch đảo của $81 = (1\;\;21)_{60}$ là $(44\;\;26\;\;40)_{60}$; và bình phương của số sau là $(32\;\;55\;\;18\;\;31\;\;6\;\;40)_{60}$. Người Babylon đã có một ký hiệu cho số không, nhưng do triết lý "dấu phẩy động" của họ, nó chỉ được dùng ở bên trong các con số, chứ không đặt ở tận cùng bên phải để biểu thị một hệ số tỷ lệ. Để biết câu chuyện thú vị về toán học Babylon cổ đại, hãy xem O. Neugebauer, *The Exact Sciences in Antiquity* (Princeton, N. J.: Princeton University Press, 1952), và B. L. van der Waerden, *Science Awakening*, bản dịch tiếng Anh của A. Dresden (Groningen: P. Noordhoff, 1954); xem thêm D. E. Knuth, *CACM* **15** (1972), 671–677; **19** (1976), 108.

Ký pháp theo vị trí dấu phẩy tĩnh dường như được người Maya ở Trung Mỹ nghĩ ra đầu tiên cách đây khoảng 2000 năm; hệ thống cơ số 20 của họ đã phát triển rất cao, đặc biệt là trong mối liên hệ với các ghi chép thiên văn và ngày tháng lịch pháp. Họ bắt đầu sử dụng một ký hiệu viết cho số không vào khoảng năm 200 SCN. Nhưng những kẻ chinh phạt người Tây Ban Nha đã thiêu hủy gần như toàn bộ sách vở của người Maya về lịch sử và khoa học, nên chúng ta có tương đối ít hiểu biết về mức độ tinh vi mà người bản địa châu Mỹ đã đạt tới trong số học. Các bảng nhân chuyên dụng đã được tìm thấy, nhưng chưa có ví dụ nào về phép chia được biết đến. [Xem J. Eric S. Thompson, *Contributions to Amer. Anthropology and History* **7** (Carnegie Inst. of Washington, 1942), 37–62; J. Justeson, "Ancient Mesoamerican computing practices," *History of Science* **3** (Rome: Istituto della Enciclopedia Italiana), sắp xuất bản.]

Vài thế kỷ trước Công nguyên, người Hy Lạp đã sử dụng một dạng bàn tính sơ khai để thực hiện các phép tính số học của mình, dùng cát và/hoặc những viên sỏi trên một tấm bảng có các hàng hoặc các cột tương ứng một cách tự nhiên với hệ thập phân của chúng ta. Có lẽ chúng ta sẽ ngạc nhiên khi thấy rằng cùng ký pháp theo vị trí đó lại chưa bao giờ được áp dụng sang dạng viết của các con số, bởi chúng ta đã quá quen với việc tính toán thập phân bằng giấy và bút chì; nhưng sự dễ dàng vượt trội của việc tính toán bằng bàn tính (do viết chữ không phải là một kỹ năng phổ biến, và do người dùng bàn tính không cần phải học thuộc lòng bảng cộng và bảng nhân) có lẽ đã khiến người Hy Lạp cảm thấy thật ngớ ngẩn nếu ai đó gợi ý rằng việc tính toán có thể được làm tốt hơn trên "giấy

<!-- [Vol. 2 | Book Page 197 | PDF Page 209] -->

nháp". Cùng thời gian đó, các nhà thiên văn học Hy Lạp lại có sử dụng một ký pháp theo vị trí lục thập phân cho các phân số, thứ mà họ đã học được từ người Babylon.

Ký pháp thập phân của chúng ta, vốn khác với các hình thức cổ xưa hơn chủ yếu ở dấu cơ số cố định, cùng với ký hiệu cho số không để đánh dấu một vị trí trống, được phát triển đầu tiên ở Ấn Độ trong nền văn hóa Ấn Độ giáo (Hindu). Thời điểm chính xác khi ký pháp này xuất hiện lần đầu tiên là khá bất định; khoảng năm 600 SCN dường như là một phỏng đoán hợp lý. Khoa học Ấn Độ đã phát triển rất cao vào thời điểm đó, đặc biệt là trong thiên văn học. Các bản thảo Ấn Độ cổ nhất được biết đến có hiển thị ký pháp thập phân lại viết các con số ngược lại (với chữ số có trọng số lớn nhất nằm ở bên phải), nhưng chẳng bao lâu sau việc đặt chữ số có trọng số lớn nhất ở bên trái đã trở thành tiêu chuẩn.

Các nguyên lý số học thập phân của người Ấn Độ được đưa tới Ba Tư vào khoảng năm 750 SCN, khi một số tác phẩm quan trọng được dịch sang tiếng Ả Rập; một tường thuật sinh động về sự phát triển này được ghi lại trong một tài liệu tiếng Do Thái của Abraham Ibn Ezra, đã được dịch sang tiếng Anh trong *AMM* **25** (1918), 99–108. Không lâu sau đó, al-Khwārizmī đã viết cuốn sách giáo khoa bằng tiếng Ả Rập của ông về chủ đề này. (Như đã lưu ý ở Chương 1, từ "algorithm" — thuật toán — của chúng ta bắt nguồn từ tên của al-Khwārizmī.) Tác phẩm của ông đã được dịch sang tiếng Latinh và có ảnh hưởng mạnh mẽ đến Leonardo Pisano (Fibonacci), người mà cuốn sách về số học của ông (năm 1202 SCN) đã đóng một vai trò chủ chốt trong việc truyền bá các chữ số Ấn Độ - Ả Rập vào châu Âu. Thật thú vị khi lưu ý rằng thứ tự viết số từ trái sang phải không hề bị thay đổi qua hai lần chuyển giao này, mặc dù tiếng Ả Rập được viết từ phải sang trái trong khi các học giả Ấn Độ và Latinh nhìn chung đều viết từ trái sang phải. Một tường thuật chi tiết về sự lan truyền tiếp theo của phép đếm và số học thập phân tới mọi miền của châu Âu trong giai đoạn 1200–1600 đã được David Eugene Smith trình bày trong cuốn *History of Mathematics* **1** (Boston: Ginn and Co., 1923), Chương 6 và Chương 8.

Ban đầu, ký pháp thập phân chỉ được áp dụng cho các số nguyên, chứ chưa áp dụng cho phân số. Các nhà thiên văn học Ả Rập, những người cần đến phân số trong các bản đồ sao và các bảng tính khác của họ, vẫn tiếp tục sử dụng ký pháp của Ptolemy (nhà thiên văn học Hy Lạp nổi tiếng), một ký pháp dựa trên các phân số lục thập phân. Hệ thống này vẫn còn tồn tại đến ngày nay trong các đơn vị lượng giác độ, phút và giây của chúng ta, cũng như trong các đơn vị đo thời gian, như một di tích của ký pháp lục thập phân Babylon nguyên thủy. Các nhà toán học châu Âu thời kỳ đầu cũng sử dụng các phân số lục thập phân khi làm việc với các số không nguyên; chẳng hạn, Fibonacci đã đưa ra giá trị

$$1^\circ\; 22'\; 7''\; 42'''\; 33^{\text{IV}}\; 4^{\text{V}}\; 40^{\text{VI}}$$

làm một xấp xỉ cho nghiệm của phương trình $x^3 + 2x^2 + 10x = 20$. (Đáp số đúng là $1^\circ\; 22'\; 7''\; 42'''\; 33^{\text{IV}}\; 4^{\text{V}}\; 38^{\text{VI}}\; 30^{\text{VII}}\; 50^{\text{VIII}}\; 15^{\text{IX}}\; 43^{\text{X}}\dots$.)

Việc sử dụng ký pháp thập phân cho cả phần mười, phần trăm, v.v. theo cách tương tự dường như chỉ là một thay đổi tương đối nhỏ; nhưng tất nhiên, rất khó để phá bỏ truyền thống, và phân số lục thập phân có một ưu điểm hơn hẳn phân số thập phân bởi những con số như $\frac{1}{3}$ có thể được biểu diễn chính xác theo một cách đơn giản.

Các nhà toán học Trung Hoa — những người chưa bao giờ sử dụng hệ lục thập phân — dường như là những người đầu tiên làm việc với thứ tương đương với phân số thập phân, mặc dù hệ thống chữ số của họ (do thiếu số không) ban đầu không phải là một hệ thống số theo vị trí theo nghĩa chặt chẽ. Các đơn vị cân đo của Trung Hoa mang tính thập phân, nhờ đó

<!-- [Vol. 2 | Book Page 198 | PDF Page 210] -->

Tổ Xung Chi (Tsu Ch'ung-Chih, mất năm 501 SCN) đã có thể biểu thị một xấp xỉ của $\pi$ dưới dạng sau:

$$\text{3 trượng (chang), 1 xích (ch'in), 4 thốn (ts'un), 1 phân (fen), 5 ly (li), 9 hào (hao), 2 miểu (miao), 7 hốt (hu).}$$

Ở đây trượng, $\dots$, hốt là các đơn vị đo chiều dài; 1 hốt (đường kính của một sợi tơ tằm) bằng $1/10$ miểu, v.v. Việc sử dụng các phân số kiểu thập phân như vậy đã khá phổ biến ở Trung Hoa sau khoảng năm 1250.

Một hình thức phôi thai của phân số thập phân thực sự theo vị trí đã xuất hiện trong một cuốn sách số học thế kỷ thứ 10, được viết tại Damascus bởi một nhà toán học ít tên tuổi là al-Uqlīdisī ("người theo trường phái Euclid"). Thỉnh thoảng ông có đánh dấu vị trí của dấu thập phân, chẳng hạn liên quan đến một bài toán về lãi kép, tính 135 nhân với $(1.1)^n$ với $1 \le n \le 5$. [Xem A. S. Saidan, *The Arithmetic of al-Uqlīdisī* (Dordrecht: D. Reidel, 1975), 110, 114, 343, 355, 481–485.] Nhưng ông đã không phát triển ý tưởng này thật đầy đủ, và thủ thuật của ông sớm bị lãng quên. Al-Samaw'al ở Baghdad và Baku, khi viết vào năm 1172, đã hiểu rằng $\sqrt{10} = 3.162277\dots$, nhưng ông không có cách nào thuận tiện để viết ra những xấp xỉ như vậy. Nhiều thế kỷ trôi qua trước khi phân số thập phân được phát minh lại bởi một nhà toán học người Ba Tư là al-Kāshī, người qua đời năm 1429. Al-Kāshī là một người tính toán cực kỳ điêu luyện, người đã đưa ra giá trị của $2\pi$ như sau, chính xác tới 16 chữ số thập phân:

$$\begin{array}{|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|}
\hline
\multicolumn{2}{|c|}{\text{phần nguyên}} & \multicolumn{16}{c|}{\text{phần phân số}} \\
\hline
0 & 6 & 2 & 8 & 3 & 1 & 8 & 5 & 3 & 0 & 7 & 1 & 7 & 9 & 5 & 8 & 6 & 5 \\
\hline
\end{array}$$

Đây là xấp xỉ tốt nhất bỏ xa mọi kết quả khác của $\pi$ được biết đến cho tới khi Ludolph van Ceulen dày công tính tới 35 chữ số thập phân trong khoảng thời gian 1596–1610.

Ví dụ sớm nhất được biết đến về phân số thập phân ở châu Âu xuất hiện trong một văn bản thế kỷ 15, trong đó, chẳng hạn, $153.5$ được nhân với $16.25$ để được $2494.375$; cách làm này được gọi là một "phương pháp Thổ Nhĩ Kỳ". Năm 1525, Christof Rudolff ở Đức đã tự mình khám phá ra phân số thập phân; nhưng giống như al-Uqlīdisī, công trình của ông dường như có rất ít ảnh hưởng. François Viète đã gợi ý lại ý tưởng này vào năm 1579. Cuối cùng, một cuốn sách số học của Simon Stevin người Bỉ, người đã độc lập nảy ra ý tưởng về phân số thập phân vào năm 1585, đã trở nên phổ biến. Công trình của Stevin, cùng với sự khám phá ra lôgarit ngay sau đó, đã làm cho phân số thập phân trở nên thông dụng ở châu Âu trong suốt thế kỷ 17. [Xem D. E. Smith, *History of Mathematics* **2** (Boston: Ginn and Co., 1925), 228–247, và V. J. Katz, *A History of Mathematics* (New York: HarperCollins, 1993), để biết thêm các nhận xét và tài liệu tham khảo.]

Hệ thống ký pháp nhị phân cũng có lịch sử thú vị của riêng nó. Nhiều bộ lạc nguyên thủy còn tồn tại đến ngày nay được biết là có sử dụng hệ thống đếm nhị phân hay đếm theo "cặp" (tạo thành từng nhóm hai thay vì năm hoặc mười), nhưng họ không đếm theo một hệ thống cơ số 2 thực thụ, bởi lẽ họ không đối xử với các lũy thừa của 2 theo một cách đặc biệt. Xem *The Diffusion of Counting Practices* của Abraham Seidenberg, *Univ. of Calif. Publ. in Math.* **3** (1960), 215–300, để biết các chi tiết thú vị về những hệ thống số nguyên thủy. Một ví dụ "nguyên thủy" khác của một hệ thống về bản chất là nhị phân chính là ký pháp âm nhạc thông thường dùng để biểu thị nhịp điệu và trường độ thời gian.

Các hệ thống số phi thập phân đã được thảo luận ở châu Âu trong suốt thế kỷ mười bảy. Trong nhiều năm, các nhà thiên văn học thỉnh thoảng vẫn sử dụng số học lục thập phân

<!-- [Vol. 2 | Book Page 199 | PDF Page 211] -->

cho cả phần nguyên lẫn phần phân số của các con số, chủ yếu là khi thực hiện phép nhân [xem John Wallis, *Treatise of Algebra* (Oxford: 1685), 18–22, 30]. Sự kiện là *bất kỳ* số nguyên nào lớn hơn 1 đều có thể đóng vai trò làm cơ số dường như được phát biểu lần đầu tiên trên ấn phẩm bởi Blaise Pascal trong tác phẩm *De Numeris Multiplicibus*, được viết vào khoảng năm 1658 [xem *Œuvres Complètes* của Pascal (Paris: Éditions de Seuil, 1963), 84–89]. Pascal viết: "Denaria enim ex instituto hominum, non ex necessitate naturæ ut vulgus arbitratur, et sane satis inepte, posita est"; tức là, "Hệ thập phân đã được thiết lập, hẳn nhiên là khá ngớ ngẩn, theo tập quán của con người, chứ không phải từ một sự tất yếu tự nhiên như hầu hết mọi người vẫn tưởng." Ông cho rằng hệ thập nhị phân (cơ số mười hai) sẽ là một sự thay đổi đáng hoan nghênh, và ông đã đưa ra một quy tắc để kiểm tra tính chia hết cho chín của một số thập nhị phân. Erhard Weigel đã cố gắng khuấy động sự nhiệt tình đối với hệ tứ phân (cơ số bốn) trong một loạt ấn phẩm bắt đầu từ năm 1673. Một cuộc thảo luận chi tiết về số học cơ số mười hai đã được đưa ra bởi Joshua Jordaine, *Duodecimal Arithmetick* (London, 1687).

Mặc dù ký pháp thập phân gần như được sử dụng độc quyền cho số học trong thời đại đó, các hệ thống cân đo khác lại hiếm khi, nếu không muốn nói là chẳng bao giờ, dựa trên các bội số của 10, và các giao dịch thương mại đòi hỏi kỹ năng thành thạo trong việc cộng các đại lượng như bảng Anh (pound), shilling và xu (pence). Do đó, trong nhiều thế kỷ, các thương nhân đã học cách tính tổng và hiệu của các đại lượng được biểu thị bằng những đơn vị tiền tệ, cân nặng và đo lường kỳ lạ; như vậy là họ đã làm số học trong các hệ thống số phi thập phân. Các đơn vị đo chất lỏng phổ biến ở Anh, có từ thế kỷ 13 hoặc sớm hơn, đặc biệt đáng chú ý:

$$\begin{aligned}
2\text{ gill} &= 1\text{ chopin} \\
2\text{ chopin} &= 1\text{ pint} \\
2\text{ pint} &= 1\text{ quart} \\
2\text{ quart} &= 1\text{ pottle} \\
2\text{ pottle} &= 1\text{ gallon} \\
2\text{ gallon} &= 1\text{ peck} \\
2\text{ peck} &= 1\text{ demibushel}
\end{aligned}
\qquad\qquad
\begin{aligned}
2\text{ demibushel} &= 1\text{ bushel hoặc firkin} \\
2\text{ firkin} &= 1\text{ kilderkin} \\
2\text{ kilderkin} &= 1\text{ barrel} \\
2\text{ barrel} &= 1\text{ hogshead} \\
2\text{ hogshead} &= 1\text{ pipe} \\
2\text{ pipe} &= 1\text{ tun}
\end{aligned}$$

Các lượng chất lỏng được biểu thị bằng gallon, pottle, quart, pint, v.v. về bản chất được viết bằng ký pháp nhị phân. Có lẽ những nhà phát minh thực sự của số học nhị phân chính là các thương nhân buôn rượu người Anh!

Sự xuất hiện đầu tiên được biết đến của ký pháp nhị phân thuần túy là vào khoảng năm 1605 trong một số bản thảo chưa công bố của Thomas Harriot (1560–1621). Harriot là một người giàu sức sáng tạo, nổi tiếng lần đầu tiên nhờ việc đến châu Mỹ với tư cách là đại diện của Ngài Walter Raleigh. Ông đã phát minh ra (trong số nhiều thứ khác) một ký pháp giống như ký pháp hiện nay được dùng cho các quan hệ "nhỏ hơn" và "lớn hơn"; nhưng vì một lý do nào đó ông đã chọn không công bố nhiều khám phá của mình. Các trích đoạn từ ghi chép của ông về số học nhị phân đã được John W. Shirley tái bản trong *Amer. J. Physics* **19** (1951), 452–454; khám phá của Harriot về ký pháp nhị phân được Frank Morley trích dẫn lần đầu tiên trong *The Scientific Monthly* **14** (1922), 60–66.

Khảo luận được xuất bản đầu tiên về hệ nhị phân xuất hiện trong công trình của một giám mục dòng Xitô lỗi lạc, Juan de Caramuel Lobkowitz, *Mathesis Biceps* **1**

<!-- [Vol. 2 | Book Page 200 | PDF Page 212] -->

(Campaniæ: 1670), 45–48. Caramuel đã thảo luận khá dài về việc biểu diễn các số trong các cơ số 2, 3, 4, 5, 6, 7, 8, 9, 10, 12 và 60, nhưng không đưa ra ví dụ nào về các phép toán số học trong những hệ thống phi thập phân ngoại trừ trường hợp lục thập phân.

Cuối cùng, một bài báo của G. W. Leibniz [*Mémoires de l'Académie Royale des Sciences* (Paris: 1703), 110–116], minh họa phép cộng, trừ, nhân và chia nhị phân, đã thực sự đưa ký pháp nhị phân ra ánh sáng tâm điểm, và bài báo của ông thường được nhắc đến như sự khai sinh của số học cơ số 2. Sau đó Leibniz đã nhắc đến hệ nhị phân khá thường xuyên. Ông không khuyên dùng nó cho các tính toán thực tế, nhưng ông nhấn mạnh tầm quan trọng của nó trong các khảo sát lý thuyết số, bởi lẽ các quy luật trong các dãy số thường hiện rõ trong ký pháp nhị phân hơn là trong hệ thập phân; ông cũng nhìn thấy một ý nghĩa thần bí trong sự kiện là mọi thứ đều có thể biểu đạt được qua số không và số một. Các bản thảo chưa công bố của Leibniz cho thấy ông đã quan tâm đến ký pháp nhị phân từ tận năm 1679, khi ông gọi nó là hệ thống "bimal" (tương tự như "decimal").

Một nghiên cứu kỹ lưỡng về công trình thời kỳ đầu của Leibniz với các số nhị phân đã được thực hiện bởi Hans J. Zacher, *Die Hauptschriften zur Dyadik von G. W. Leibniz* (Frankfurt am Main: Klostermann, 1973). Zacher chỉ ra rằng Leibniz đã quen thuộc với cái gọi là "số học vị trí" (local arithmetic) của John Napier, một cách tính toán bằng những viên đá tương đương với việc sử dụng một bàn tính cơ số 2. [Napier đã công bố ý tưởng về số học vị trí như một phụ lục cho cuốn sách nhỏ *Rhabdologia* của ông vào năm 1617; nó có thể được gọi là "máy tính nhị phân" đầu tiên trên thế giới, và chắc chắn là chiếc máy rẻ nhất thế giới, mặc dù Napier cảm thấy rằng nó mang tính giải trí nhiều hơn là thực tiễn. Xem thảo luận của Martin Gardner trong *Knotted Doughnuts and Other Mathematical Entertainments* (New York: Freeman, 1986), Chương 8.]

Thật thú vị khi lưu ý rằng khái niệm quan trọng về các lũy thừa âm ở bên phải dấu cơ số vẫn chưa được hiểu rõ vào thời điểm đó. Leibniz đã nhờ James Bernoulli tính số $\pi$ trong hệ nhị phân, và Bernoulli đã "giải" bài toán bằng cách lấy một xấp xỉ 35 chữ số của $\pi$, nhân nó với $10^{35}$, rồi biểu diễn số nguyên này trong hệ nhị phân làm câu trả lời của mình. Ở quy mô nhỏ hơn, cách làm này giống như nói rằng $\pi \approx 3.14$, và $(314)_{10} = (100111010)_2$; suy ra $\pi$ trong hệ nhị phân là $100111010$! [Xem Leibniz, *Math. Schriften*, do K. Gehrhardt biên tập, **3** (Halle: 1855), 97; hai trong số 118 bit trong câu trả lời bị sai, do lỗi tính toán.] Động cơ cho phép tính của Bernoulli dường như là để xem liệu có thể quan sát thấy bất kỳ quy luật đơn giản nào trong biểu diễn này của $\pi$ hay không.

Vua Charles XII của Thụy Điển, người có tài năng toán học có lẽ vượt xa tất cả các vị vua khác trong lịch sử thế giới, đã nảy ra ý tưởng về số học cơ số 8 vào khoảng năm 1717. Đây có lẽ là phát minh của riêng ông, mặc dù ông từng gặp Leibniz chớp nhoáng vào năm 1707. Charles cảm thấy rằng cơ số 8 hoặc 64 sẽ thuận tiện cho việc tính toán hơn hệ thập phân, và ông đã cân nhắc việc đưa số học bát phân vào Thụy Điển; nhưng ông đã tử trận trước khi ban hành sắc lệnh cho một sự thay đổi như vậy. [Xem *The Works of Voltaire* **21** (Paris: E. R. DuMont, 1901), 49; E. Swedenborg, *Gentleman's Magazine* **24** (1754), 423–424.]

Ký pháp bát phân cũng được đề xuất tại châu Mỹ thuộc địa trước năm 1750, bởi Mục sư Hugh Jones, giáo sư tại trường Đại học William and Mary [xem *Gentleman's Magazine* **15** (1745), 377–379; H. R. Phalen, *AMM* **56** (1949), 461–465].

<!-- [Vol. 2 | Book Page 201 | PDF Page 213] -->

Hơn một thế kỷ sau, một kỹ sư xây dựng nổi tiếng người Mỹ gốc Thụy Điển tên là John W. Nystrom đã quyết định đưa các kế hoạch của Vua Charles XII tiến thêm một bước, bằng cách thiết kế một hệ thống đếm, cân và đo lường hoàn chỉnh dựa trên số học cơ số 16. Ông viết: "Tôi không e sợ, cũng chẳng ngần ngại, khi cổ vũ cho một hệ thống số học và đo lường nhị phân. Tôi biết mình có tự nhiên đứng về phía mình; nếu tôi không thành công trong việc làm cho các bạn thấy rõ tính hữu ích và tầm quan trọng to lớn của nó đối với nhân loại, thì điều đó sẽ chỉ làm giảm đi bấy nhiêu uy tín của thế hệ chúng ta, của các nhà khoa học và triết gia của chúng ta." Nystrom đã nghĩ ra những cách thức đặc biệt để phát âm các số thập lục phân; chẳng hạn, $(\text{C0160})_{16}$ sẽ được đọc là "vybong, bysanton." Toàn bộ hệ thống của ông được gọi là Hệ thống Tonal (Tonal System), và nó được mô tả trong *J. Franklin Inst.* **46** (1863), 263–275, 337–348, 402–407. Một hệ thống tương tự, nhưng sử dụng cơ số 8, đã được xây dựng bởi Alfred B. Taylor [*Proc. Amer. Pharmaceutical Assoc.* **8** (1859), 115–216; *Proc. Amer. Philosophical Soc.* **24** (1887), 296–366]. Việc gia tăng sử dụng hệ thống cân đo (hệ mét) của Pháp đã thúc đẩy những cuộc tranh luận sâu rộng về giá trị của số học thập phân trong thời đại đó; quả thực, số học bát phân thậm chí còn được đề xuất ngay tại Pháp [J. D. Colenne, *Le Système Octaval* (Paris: 1845); Aimé Mariage, *Numération par Huit* (Paris: Le Nonnant, 1857)].

Hệ nhị phân đã được biết đến rộng rãi như một điều kỳ thú kể từ thời Leibniz, và khoảng 20 tài liệu tham khảo thời kỳ đầu về nó đã được R. C. Archibald tổng hợp [*AMM* **25** (1918), 139–142]. Nó được áp dụng chủ yếu vào việc tính lũy thừa, như được giải thích trong Mục 4.6.3, và vào việc phân tích một số trò chơi và câu đố nhất định. Giuseppe Peano [*Atti della R. Accademia delle Scienze di Torino* **34** (1898), 47–55] đã sử dụng ký pháp nhị phân làm cơ sở cho một bộ ký tự "lôgic" gồm 256 ký hiệu. Joseph Bowden [*Special Topics in Theoretical Arithmetic* (Garden City: 1936), 49] đã đưa ra hệ thống danh pháp của riêng mình cho các số thập lục phân.

Cuốn sách *History of Binary and Other Nondecimal Numeration* của Anton Glaser (Los Angeles: Tomash, 1981) chứa đựng một cuộc thảo luận giàu thông tin và gần như đầy đủ về sự phát triển của ký pháp nhị phân, bao gồm các bản dịch tiếng Anh của nhiều công trình được trích dẫn ở trên [xem *Historia Math.* **10** (1983), 236–243].

Phần lớn lịch sử gần đây của các hệ thống số gắn liền với sự phát triển của máy tính. Các sổ tay năm 1838 của Charles Babbage cho thấy ông đã cân nhắc việc sử dụng các số phi thập phân trong Máy Phân tích (Analytical Engine) của mình [xem M. V. Wilkes, *Historia Math.* **4** (1977), 421]. Sự quan tâm ngày càng tăng đối với các thiết bị cơ khí phục vụ số học, đặc biệt là cho phép nhân, đã dẫn dắt nhiều người trong thập niên 1930 xem xét hệ nhị phân cho mục đích này. Một tường thuật đặc biệt thú vị về hoạt động như vậy xuất hiện trong bài báo "Binary Calculation" của E. William Phillips [*Journal of the Institute of Actuaries* **67** (1936), 187–221] cùng với biên bản cuộc thảo luận diễn ra sau một bài giảng của ông về chủ đề đó. Phillips mở đầu bằng câu nói: "Mục tiêu tối hậu [của bài báo này] là thuyết phục toàn bộ thế giới văn minh từ bỏ phép đếm thập phân và sử dụng phép đếm bát phân (octonal) [tức là cơ số 8] để thay thế."

Độc giả hiện đại đọc bài báo của Phillips có lẽ sẽ ngạc nhiên khi phát hiện ra rằng một hệ thống số cơ số 8 được gọi một cách chuẩn xác là "octonary" hoặc "octonal", theo tất cả các từ điển tiếng Anh vào thời điểm đó, giống hệt như hệ thống số cơ số 10 được gọi một cách chuẩn xác là "denary" hoặc "decimal"; từ

<!-- [Vol. 2 | Book Page 202 | PDF Page 214] -->

"octal" đã không xuất hiện trong các từ điển tiếng Anh cho mãi đến năm 1961, và dường như nó bắt nguồn là một thuật ngữ chỉ phần đế của một lớp đèn chân không nhất định. Từ "hexadecimal", vốn mới len lỏi vào ngôn ngữ của chúng ta gần đây hơn nữa, là một sự pha trộn giữa gốc từ tiếng Hy Lạp và tiếng Latinh; những thuật ngữ chuẩn xác hơn phải là "senidenary" hoặc "sedecimal" hoặc thậm chí là "sexadecimal", nhưng từ cuối có lẽ là quá nhạy cảm đối với các lập trình viên máy tính.

Lời bình luận của ông Wales được trích dẫn ở đầu chương này đã được lấy ra từ cuộc thảo luận in kèm với bài báo của Phillips. Một người khác tham dự cùng bài giảng đó đã phản đối hệ bát phân cho các mục đích kinh doanh: "5% trở thành $3.\dot{1}46\dot{3}$ phần 64, nghe thật kinh khủng."

Phillips lấy cảm hứng cho các đề xuất của mình từ một mạch điện tử có khả năng đếm bằng nhị phân [C. E. Wynn-Williams, *Proc. Roy. Soc. London* **A136** (1932), 312–324]. Hệ thống mạch cơ điện và điện tử cho các phép toán số học tổng quát đã được phát triển vào cuối những năm 1930, đáng chú ý là bởi John V. Atanasoff và George R. Stibitz ở Hoa Kỳ, L. Couffignal và R. Valtat ở Pháp, Helmut Schreyer và Konrad Zuse ở Đức. Tất cả những nhà phát minh này đều sử dụng hệ nhị phân, mặc dù sau đó Stibitz đã phát triển ký pháp thập phân mã hóa nhị phân quá 3 (excess-3 binary-coded-decimal). Một tường thuật hấp dẫn về những bước phát triển ban đầu này, bao gồm các bản in lại và bản dịch của những tài liệu đương thời quan trọng, xuất hiện trong cuốn sách *The Origins of Digital Computers* của Brian Randell (Berlin: Springer, 1973).

Những máy tính tốc độ cao đầu tiên của Mỹ, được chế tạo vào đầu những năm 1940, sử dụng số học thập phân. Nhưng vào năm 1946, một bản ghi nhớ quan trọng của A. W. Burks, H. H. Goldstine và J. von Neumann, liên quan đến việc thiết kế các máy tính chương trình lưu trữ (stored-program computers) đầu tiên, đã đưa ra những lý do chi tiết cho việc thực hiện một bước ngoặt triệt để rời bỏ truyền thống và sử dụng ký pháp cơ số hai [xem John von Neumann, *Collected Works* **5**, 41–65]. Kể từ đó, các máy tính nhị phân đã sinh sôi nảy nở. Sau một tá năm kinh nghiệm với các máy nhị phân, một cuộc thảo luận về những ưu điểm và nhược điểm tương đối của ký pháp cơ số 2 đã được W. Buchholz đưa ra trong bài báo "Fingers or Fists?" [*CACM* **2** (December 1959), 3–11].

Máy tính `MIX` được sử dụng trong bộ sách này đã được định nghĩa sao cho nó có thể là nhị phân hoặc thập phân. Thật thú vị khi lưu ý rằng gần như tất cả các chương trình `MIX` đều có thể được biểu diễn mà không cần biết ký pháp nhị phân hay thập phân đang được sử dụng — ngay cả khi ta đang thực hiện các phép tính liên quan đến số học độ chính xác bội (multiple-precision arithmetic). Như vậy ta thấy rằng việc lựa chọn cơ số không ảnh hưởng đáng kể đến việc lập trình máy tính. (Tuy nhiên, những ngoại lệ đáng chú ý đối với nhận định này là các thuật toán "Boole" được thảo luận trong Mục 7.1; xem thêm Thuật toán 4.5.2B.)

Có một số cách khác nhau để biểu diễn các số *âm* trong máy tính, và điều này đôi khi ảnh hưởng đến cách thức thực hiện số học. Để hiểu các ký pháp này, trước hết ta hãy xét `MIX` như thể nó là một máy tính thập phân; khi đó mỗi từ máy chứa 10 chữ số và một dấu, ví dụ

$$-12345\; 67890. \tag{2}$$

Đây được gọi là biểu diễn *dấu-độ lớn* (signed-magnitude). Một biểu diễn như vậy phù hợp với các quy ước ký hiệu thông thường, nên được nhiều lập trình viên ưa chuộng. Một nhược điểm tiềm tàng là cả số không âm ($-0$) lẫn số không dương ($+0$) đều có thể được biểu diễn,

<!-- [Vol. 2 | Book Page 203 | PDF Page 215] -->

trong khi thông thường chúng phải có nghĩa là cùng một con số; khả năng này đòi hỏi sự cẩn trọng nhất định trong thực tế, mặc dù đôi lúc nó lại tỏ ra hữu ích.

Hầu hết các máy tính cơ học thực hiện số học thập phân đều sử dụng một hệ thống khác được gọi là ký pháp *bù mười* (ten's complement). Nếu ta lấy $00000\; 00000$ trừ đi 1, ta nhận được $99999\; 99999$ trong ký pháp này; nói cách khác, không có dấu tường minh nào được gắn vào con số, và việc tính toán được thực hiện theo modulo $10^{10}$. Số $-12345\; 67890$ sẽ xuất hiện dưới dạng

$$87654\; 32110 \tag{3}$$

trong ký pháp bù mười. Theo quy ước, người ta coi bất kỳ số nào có chữ số đầu tiên là 5, 6, 7, 8 hoặc 9 là một giá trị âm trong ký pháp này, mặc dù xét về phép cộng và phép trừ thì chẳng có hại gì nếu coi (3) là số $+87654\; 32110$ nếu điều đó thuận tiện. Hãy chú ý rằng không có vấn đề số không âm trong một hệ thống như vậy.

Sự khác biệt chính giữa ký pháp dấu-độ lớn và ký pháp bù mười trong thực tế là việc dịch phải không chia độ lớn cho mười; ví dụ, số $-11 = \dots 99989$, khi dịch phải một vị trí, cho ra $\dots 99998 = -2$ (giả sử rằng một phép dịch sang phải sẽ chèn "9" làm chữ số đầu tiên khi số được dịch là số âm). Nhìn chung, $x$ dịch phải một chữ số trong ký pháp bù mười sẽ cho $\lfloor x/10 \rfloor$, bất kể $x$ dương hay âm.

Một nhược điểm có thể có của hệ thống bù mười là sự kiện nó không đối xứng qua điểm không; số âm có độ lớn lớn nhất biểu diễn được bằng $p$ chữ số là $500\dots 0$, và nó không phải là số đối của bất kỳ số dương $p$ chữ số nào. Do đó có khả năng việc đổi $x$ thành $-x$ sẽ gây ra tràn số (overflow). (Xem bài tập 7 và 31 để thảo luận về ký pháp bù cơ số với độ chính xác *vô hạn*.)

Một ký pháp khác đã được sử dụng từ những ngày đầu tiên của máy tính tốc độ cao được gọi là biểu diễn *bù chín* (nines' complement). Trong trường hợp này số $-12345\; 67890$ sẽ xuất hiện dưới dạng

$$87654\; 32109. \tag{4}$$

Mỗi chữ số của một số âm $(-x)$ bằng 9 trừ đi chữ số tương ứng của $x$. Không khó để thấy rằng ký pháp bù chín cho một số âm luôn nhỏ hơn một đơn vị so với ký pháp bù mười tương ứng. Phép cộng và phép trừ được thực hiện theo modulo $10^{10} - 1$, có nghĩa là một số nhớ tràn ra khỏi đầu bên trái sẽ được cộng vòng lại vào đầu bên phải. (Xem phần thảo luận về số học modulo $w - 1$ trong Mục 3.2.1.1.) Một lần nữa lại có vấn đề tiềm tàng với số không âm, bởi vì $99999\; 99999$ và $00000\; 00000$ biểu thị cùng một giá trị.

Những ý tưởng vừa giải thích cho số học cơ số 10 áp dụng theo cách tương tự cho số học cơ số 2, nơi ta có các ký pháp *dấu-độ lớn* (signed magnitude), *bù hai* (two's complement) và *bù một* (ones' complement). Số học bù hai trên các số $n$-bit là số học modulo $2^n$; số học bù một là modulo $2^n - 1$. Máy tính `MIX`, như được sử dụng trong các ví dụ của chương này, chỉ làm việc với số học dấu-độ lớn; tuy nhiên, các thủ tục thay thế cho các ký pháp bù cũng được thảo luận trong phần văn bản đi kèm khi điều đó là quan trọng.

Những độc giả chú trọng chi tiết và các biên tập viên bản thảo nên để ý vị trí của dấu lược (apostrophe) trong các thuật ngữ tiếng Anh như "two's complement" và "ones' complement": Một số bù hai (two's

<!-- [Vol. 2 | Book Page 204 | PDF Page 216] -->

complement) được lấy phần bù đối với một lũy thừa đơn lẻ của 2, trong khi một số bù một (ones' complement) được lấy phần bù đối với một dãy dài các chữ số 1. Quả thực, còn có cả "ký pháp bù các chữ số hai" (twos' complement notation), có cơ số 3 và lấy phần bù đối với $(2\dots 22)_3$.

Các tài liệu mô tả ngôn ngữ máy thường bảo chúng ta rằng mạch điện của máy tính được thiết lập với dấu cơ số nằm tại một vị trí cụ thể bên trong mỗi từ số. Những phát biểu như vậy thường nên được bỏ qua. Tốt hơn hết là học các quy tắc liên quan đến việc dấu cơ số sẽ xuất hiện ở đâu trong kết quả của một lệnh nếu ta giả sử rằng trước đó nó nằm ở một vị trí nhất định nào đó. Chẳng hạn, trong trường hợp của `MIX`, ta có thể coi các toán hạng của mình hoặc là các số nguyên với dấu cơ số nằm ở tận cùng bên phải, hoặc là các phân số với dấu cơ số nằm ở tận cùng bên trái, hoặc là một sự pha trộn nào đó giữa hai thái cực này; các quy tắc cho sự xuất hiện của dấu cơ số sau phép cộng, trừ, nhân hoặc chia là hoàn toàn trực tiếp.

Dễ thấy rằng có một mối liên hệ đơn giản giữa cơ số $b$ và cơ số $b^k$:

$$(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_b = (\dots A_3 A_2 A_1 A_0 . A_{-1} A_{-2} \dots)_{b^k}, \tag{5}$$

trong đó

$$A_j = (a_{kj + k - 1} \dots a_{kj + 1} a_{kj})_b;$$

xem bài tập 8. Nhờ vậy ta có những kỹ thuật đơn giản để chuyển đổi ngay bằng mắt thường giữa, chẳng hạn, ký pháp nhị phân và ký pháp thập lục phân.

Nhiều biến thể thú vị trên các hệ thống số theo vị trí là khả dĩ bên cạnh các hệ thống cơ số $b$ tiêu chuẩn đã thảo luận từ đầu đến giờ. Chẳng hạn, ta có thể có các số trong cơ số $(-10)$, sao cho

$$\begin{aligned}
(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_{-10} &= \dots + a_3(-10)^3 + a_2(-10)^2 + a_1(-10)^1 + a_0 + \dots \\
&= \dots - 1000a_3 + 100a_2 - 10a_1 + a_0 - \tfrac{1}{10}a_{-1} + \tfrac{1}{100}a_{-2} - \dots.
\end{aligned}$$

Ở đây từng chữ số riêng lẻ thỏa mãn $0 \le a_k \le 9$ giống hệt như trong hệ thập phân. Số $12345\; 67890$ xuất hiện trong hệ "thập phân âm" (negadecimal) dưới dạng

$$(1\; 93755\; 73910)_{-10}, \tag{6}$$

vì biểu thức sau biểu diễn $10305070900 - 9070503010$. Thật thú vị khi lưu ý rằng số đối của số này, $-12345\; 67890$, sẽ được viết là

$$(28466\; 48290)_{-10}, \tag{7}$$

và, trên thực tế, *mọi số thực dù dương hay âm đều có thể được biểu diễn mà không cần dấu* trong hệ thống $-10$.

Các hệ thống cơ số âm được xem xét lần đầu tiên bởi Vittorio Grünwald [*Giornale di Matematiche di Battaglini* **23** (1885), 203–221, 367], người đã giải thích cách thực hiện bốn phép toán số học trong các hệ thống như vậy; Grünwald cũng đã thảo luận về phép khai căn, các dấu hiệu chia hết và chuyển đổi cơ số. Tuy nhiên, công trình của ông dường như không có tác động nào đến các nghiên cứu khác, vì nó được công bố trên một tạp chí khá ít người biết tới, và sớm bị lãng quên. Ấn phẩm tiếp theo về các hệ thống cơ số âm dường như là của A. J. Kempner [*AMM* **43** (1936), 610–617],

<!-- [Vol. 2 | Book Page 205 | PDF Page 217] -->

người đã thảo luận các tính chất của những cơ số không nguyên và nhận xét trong một chú thích cuối trang rằng các cơ số âm cũng khả thi. Sau hai mươi năm nữa, ý tưởng này lại được tái khám phá, lần này là bởi Z. Pawlak và A. Wakulicz [*Bulletin de l'Académie Polonaise des Sciences*, Classe III, **5** (1957), 233–236; Série des sciences techniques **7** (1959), 713–721], và cả bởi L. Wadel [*IRE Transactions* **EC-6** (1957), 123]. Các máy tính thử nghiệm mang tên SKRZAT 1 và BINEG, sử dụng $-2$ làm cơ số số học, đã được chế tạo tại Ba Lan vào cuối những năm 1950; xem N. M. Blachman, *CACM* **4** (1961), 257; R. W. Marcziński, *Ann. Hist. Computing* **2** (1980), 37–48. Để xem thêm các tài liệu tham khảo, hãy xem *IEEE Transactions* **EC-12** (1963), 274–276; *Computer Design* **6** (May 1967), 52–63. Có bằng chứng cho thấy ý tưởng về các cơ số âm đã nảy đến một cách độc lập với khá nhiều người. Chẳng hạn, D. E. Knuth đã thảo luận về các hệ thống cơ số âm vào năm 1955, cùng với một sự tổng quát hóa xa hơn sang các cơ số nhận giá trị phức, trong một bài viết ngắn gửi tham dự cuộc thi "tìm kiếm tài năng khoa học" dành cho học sinh cuối cấp trung học.

Cơ số $2i$ làm nảy sinh một hệ thống được gọi là hệ thống số "tứ phân ảo" (quater-imaginary — tương tự như "quaternary" là tứ phân), mang đặc điểm khác thường là *mọi số phức đều có thể được biểu diễn bằng các chữ số $0$, $1$, $2$ và $3$ mà không cần dấu*. [Xem D. E. Knuth, *CACM* **3** (1960), 245–247.] Ví dụ,

$$(11210.31)_{2i} = 1 \cdot 16 + 1 \cdot (-8i) + 2 \cdot (-4) + 1 \cdot (2i) + 3 \cdot (-\tfrac{1}{2}i) + 1(-\tfrac{1}{4}) = 7\tfrac{3}{4} - 7\tfrac{1}{2}i.$$

Ở đây số $(a_{2n}\dots a_1 a_0 . a_{-1}\dots a_{-2k})_{2i}$ bằng

$$(a_{2n}\dots a_2 a_0 . a_{-2}\dots a_{-2k})_{-4} + 2i(a_{2n-1}\dots a_3 a_1 . a_{-1}\dots a_{-2k+1})_{-4},$$

do đó việc chuyển đổi sang và từ ký pháp tứ phân ảo quy về việc chuyển đổi sang và từ biểu diễn tứ phân âm của phần thực và phần ảo. Tính chất thú vị của hệ thống này là nó cho phép thực hiện phép nhân và phép chia các số phức theo một cách khá thống nhất mà không cần xử lý riêng rẽ phần thực và phần ảo. Chẳng hạn, ta có thể nhân hai số trong hệ thống này gần giống như cách ta làm với bất kỳ cơ số nào, chỉ đơn thuần sử dụng một quy tắc nhớ khác: Bất cứ khi nào một chữ số vượt quá $3$, ta trừ đi $4$ và nhớ $-1$ sang bên trái hai cột; khi một chữ số bị âm, ta cộng $4$ vào nó và nhớ $+1$ sang bên trái hai cột. Ví dụ sau đây cho thấy quy tắc nhớ kỳ lạ này hoạt động như thế nào:

$$\begin{array}{r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\quad}l}
& & & & 1 & 2 & 2 & 3 & 1 & [9 - 10i] \\
& & & & 1 & 2 & 2 & 3 & 1 & [9 - 10i] \\
\cline{5-9}
& & & & 1 & 2 & 2 & 3 & 1 \\
1 & 0 & 3 & 2 & 0 & 2 & 1 & 3 & \\
& & 1 & 3 & 0 & 2 & 2 & & \\
& 1 & 3 & 0 & 2 & 2 & & & \\
1 & 2 & 2 & 3 & 1 & & & & \\
\cline{1-9}
0 & 2 & 1 & 3 & 3 & 3 & 1 & 2 & 1 & [-19 - 180i]
\end{array}$$

Một hệ thống tương tự chỉ sử dụng hai chữ số $0$ và $1$ có thể được xây dựng dựa trên $\sqrt{2}\,i$, nhưng điều này đòi hỏi một khai triển vô hạn không tuần hoàn cho chính con số đơn giản "$i$". Vittorio Grünwald đã đề xuất sử dụng các chữ số $0$ và $1/\sqrt{2}$ ở các vị trí đánh số lẻ để tránh một vấn đề như vậy; nhưng cách đó thực sự lại làm hỏng toàn bộ hệ thống [xem *Commentari dell'Ateneo di Brescia* (1886), 43–54].

<!-- [Vol. 2 | Book Page 206 | PDF Page 218] -->

![Hình 1. Tập hợp fractal S được gọi là "song long" (twindragon).](../../assets/vol2/fig_4_1_1_twindragon.png)

**Hình 1.** Tập hợp fractal $S$ được gọi là "song long" (twindragon).

Một hệ thống số phức "nhị phân" khác có thể thu được bằng cách sử dụng cơ số $i - 1$, như được đề xuất bởi W. Penney [*JACM* **12** (1965), 247–248]:

$$(\dots a_4 a_3 a_2 a_1 a_0 . a_{-1} \dots)_{i-1} = \dots - 4a_4 + (2 + 2i)a_3 - 2ia_2 + (i - 1)a_1 + a_0 - \tfrac{1}{2}(i + 1)a_{-1} + \dots.$$

Trong hệ thống này, chỉ cần đến hai chữ số $0$ và $1$. Một cách để chứng minh rằng mọi số phức đều có một biểu diễn như vậy là xét tập hợp thú vị $S$ được hiển thị trong Hình 1; tập hợp này, theo định nghĩa, là tất cả các điểm có thể viết được dưới dạng $\sum_{k \ge 1} a_k (i - 1)^{-k}$, với một dãy vô hạn $a_1, a_2, a_3, \dots$ gồm các số không và số một. Nó còn được biết đến với tên gọi "fractal song long" (twindragon fractal) [xem M. F. Barnsley, *Fractals Everywhere*, ấn bản thứ hai (Academic Press, 1993), 306, 310]. Hình 1 cho thấy $S$ có thể được phân rã thành 256 mảnh đồng dạng (congruent) với $\frac{1}{16} S$. Hãy chú ý rằng nếu sơ đồ của $S$ được quay ngược chiều kim đồng hồ một góc $135^\circ$, ta thu được hai tập hợp kề nhau đồng dạng với $(1/\sqrt{2})\,S$, bởi vì $(i - 1)S = S \cup (S + 1)$. Để biết chi tiết về chứng minh rằng $S$ chứa tất cả các số phức có môđun đủ nhỏ, hãy xem bài tập 18.

<!-- [Vol. 2 | Book Page 207 | PDF Page 219] -->

Có lẽ hệ thống số đẹp đẽ nhất trong tất cả là ký pháp *tam phân cân bằng* (balanced ternary), bao gồm biểu diễn cơ số 3 sử dụng $-1$, $0$, và $+1$ làm các "trit" (chữ số tam phân) thay vì $0$, $1$, và $2$. Nếu ta cho ký hiệu $\bar{1}$ đại diện cho $-1$, ta có các ví dụ sau đây về các số tam phân cân bằng:

| Tam phân cân bằng | Thập phân |
| :--- | :--- |
| $10\bar{1}$ | $8$ |
| $11\bar{1}0.\bar{1}\bar{1}$ | $32\frac{5}{9}$ |
| $\bar{1}\bar{1}10.11$ | $-32\frac{5}{9}$ |
| $\bar{1}\bar{1}10$ | $-33$ |
| $0.11111\dots$ | $\frac{1}{2}$ |

Một cách để tìm biểu diễn của một số trong hệ tam phân cân bằng là bắt đầu bằng việc biểu diễn nó trong ký pháp tam phân thông thường; ví dụ,

$$208.3 = (21201.022002200220\dots)_3.$$

(Một phương pháp tính bằng giấy bút rất đơn giản để chuyển đổi sang ký pháp tam phân được cho trong bài tập 4.4–12.) Bây giờ hãy cộng thêm con số vô hạn $\dots 11111.11111\dots$ trong ký pháp tam phân; ở ví dụ trên, ta thu được con số vô hạn

$$(\dots 11111210012.210121012101\dots)_3.$$

Cuối cùng, trừ đi $\dots 11111.11111\dots$ bằng cách giảm mỗi chữ số đi 1; ta nhận được

$$208.3 = (10\bar{1}\bar{1}01.10\bar{1}010\bar{1}010\bar{1}0\dots)_3. \tag{8}$$

Quy trình này rõ ràng có thể được làm cho chặt chẽ nếu ta thay thế con số vô hạn nhân tạo $\dots 11111.11111\dots$ bằng một con số có một lượng thích hợp các chữ số 1.

Hệ thống số tam phân cân bằng có nhiều tính chất dễ chịu:
- a) Số đối của một số thu được bằng cách đổi chỗ $1$ và $\bar{1}$.
- b) Dấu của một số được cho bởi trit khác không có trọng số lớn nhất của nó, và nhìn chung ta có thể so sánh hai số bất kỳ bằng cách đọc chúng từ trái sang phải và sử dụng thứ tự từ điển, giống như trong hệ thập phân.
- c) Phép toán làm tròn tới số nguyên gần nhất trùng khít với phép chặt cụt (truncation); nói cách khác, ta chỉ việc xóa bỏ mọi thứ ở bên phải dấu cơ số.

Phép cộng trong hệ tam phân cân bằng khá đơn giản, sử dụng bảng

$$\begin{array}{ccccccccccccccccccccccccccc}
\bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
\bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 \\
\bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 \\
\hline
\bar{1}0 & \bar{1}\bar{1} & \bar{1} & \bar{1}\bar{1} & \bar{1} & 0 & \bar{1} & 0 & 1 & \bar{1}\bar{1} & \bar{1} & 0 & \bar{1} & 0 & 1 & 0 & 1 & 1\bar{1} & \bar{1} & 0 & 1 & 0 & 1 & 1\bar{1} & 1 & 1\bar{1} & 10
\end{array}$$

(Ba đầu vào của phép cộng là các chữ số của hai số cần cộng và chữ số nhớ.) Phép trừ là phép lấy số đối tiếp nối bởi phép cộng. Phép nhân

<!-- [Vol. 2 | Book Page 208 | PDF Page 220] -->

cũng quy về phép lấy số đối và phép cộng, như trong ví dụ sau đây:

$$\begin{array}{r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\quad}l}
& & & 1 & \bar{1} & 0 & \bar{1} & [17] \\
& & & 1 & \bar{1} & 0 & \bar{1} & [17] \\
\cline{4-7}
& & & \bar{1} & 1 & 0 & 1 \\
& \bar{1} & 1 & 0 & 1 & 0 & \\
1 & \bar{1} & 0 & \bar{1} & & & \\
\cline{1-7}
0 & 1 & 1 & \bar{1} & \bar{1} & 0 & 1 & [289]
\end{array}$$

Việc biểu diễn các số trong hệ tam phân cân bằng hiện diện ngầm trong một câu đố toán học nổi tiếng, thường được gọi là "bài toán quả cân của Bachet" mặc dù nó đã được Fibonacci phát biểu bốn thế kỷ trước khi Bachet viết sách của mình, và bởi Ṭabarī ở Ba Tư hơn 100 năm trước Fibonacci. [Xem W. Ahrens, *Mathematische Unterhaltungen und Spiele* **1** (Leipzig: Teubner, 1910), Mục 3.4; H. Hermelink, *Janus* **65** (1978), 105–117.] Các hệ thống số theo vị trí với các chữ số âm đã được phát minh bởi J. Colson [*Philos. Trans.* **34** (1726), 161–173], rồi bị lãng quên và được tái khám phá khoảng 100 năm sau bởi Ngài John Leslie [*The Philosophy of Arithmetic* (Edinburgh: 1817); xem các trang 33–34, 54, 64–65, 117, 150], và A. Cauchy [*Comptes Rendus Acad. Sci.* Paris **11** (1840), 789–798]. Cauchy đã chỉ ra rằng các chữ số âm giúp một người không cần phải học thuộc lòng bảng cửu chương quá $5 \times 5$. Một tuyên bố cho rằng những hệ thống số như vậy đã được biết đến ở Ấn Độ từ xa xưa [J. Bharati, *Vedic Mathematics* (Delhi: Motilal Banarsidass, 1965)] đã bị bác bỏ bởi K. S. Shukla [*Mathematical Education* **5**, 3 (1989), 129–133]. Sự xuất hiện thực sự đầu tiên của ký pháp tam phân cân bằng "thuần túy" là trong một bài báo của Léon Lalanne [*Comptes Rendus Acad. Sci.* Paris **11** (1840), 903–905], một nhà thiết kế các thiết bị cơ khí phục vụ số học. Hệ thống này rất hiếm khi được nhắc tới trong suốt 100 năm sau bài báo của Lalanne, cho tới khi các máy tính điện tử đầu tiên được phát triển tại Trường Kỹ thuật Điện Moore vào năm 1945–1946; vào thời điểm đó nó đã được xem xét nghiêm túc cùng với hệ nhị phân như một sự thay thế khả dĩ cho hệ thập phân. Độ phức tạp của mạch điện số học cho số học tam phân cân bằng không lớn hơn bao nhiêu so với hệ nhị phân, và một con số cho trước chỉ đòi hỏi $\ln 2 / \ln 3 \approx 63\%$ số lượng vị trí chữ số để biểu diễn nó. Các cuộc thảo luận về hệ thống số tam phân cân bằng xuất hiện trong *AMM* **57** (1950), 90–93, và trong *High-speed Computing Devices*, Engineering Research Associates (McGraw–Hill, 1950), 287–289. Máy tính thử nghiệm SETUN của Nga đã được xây dựng dựa trên ký pháp tam phân cân bằng [xem *CACM* **3** (1960), 149–150], và biết đâu các tính chất đối xứng cùng số học đơn giản của hệ thống số này sẽ chứng tỏ là khá quan trọng vào một ngày nào đó — khi mạch "flip-flop" được thay thế bằng một mạch "flip-flap-flop".

Ký pháp theo vị trí còn tổng quát hóa theo một hướng quan trọng khác thành hệ thống *cơ số hỗn hợp* (mixed-radix). Cho một dãy số $\langle b_n \rangle$ (trong đó $n$ có thể âm), ta định nghĩa

$$\left[\begin{matrix} \dots, a_3, a_2, a_1, a_0;\; a_{-1}, a_{-2}, \dots \\ \dots, b_3, b_2, b_1, b_0;\; b_{-1}, b_{-2}, \dots \end{matrix}\right] = \dots + a_3 b_2 b_1 b_0 + a_2 b_1 b_0 + a_1 b_0 + a_0 + a_{-1}/b_{-1} + a_{-2}/b_{-1} b_{-2} + \dots. \tag{9}$$

<!-- [Vol. 2 | Book Page 209 | PDF Page 221] -->

Trong các hệ thống cơ số hỗn hợp đơn giản nhất, ta chỉ làm việc với các số nguyên; ta cho $b_0, b_1, b_2, \dots$ là các số nguyên lớn hơn một, và chỉ xét các số không có dấu cơ số, trong đó $a_n$ được yêu cầu nằm trong phạm vi $0 \le a_n < b_n$.

Một trong những hệ thống cơ số hỗn hợp quan trọng nhất là *hệ thống số giai thừa* (factorial number system), trong đó $b_n = n + 2$. Sử dụng hệ thống này, ta có thể biểu diễn mọi số nguyên dương một cách duy nhất dưới dạng

$$c_n n! + c_{n-1}(n - 1)! + \dots + c_2 2! + c_1, \tag{10}$$

trong đó $0 \le c_k \le k$ với $1 \le k \le n$, và $c_n \ne 0$. (Xem Thuật toán 3.3.2P.)

Các hệ thống cơ số hỗn hợp rất quen thuộc trong đời sống hàng ngày, khi ta làm việc với các đơn vị đo lường. Chẳng hạn, đại lượng "3 tuần, 2 ngày, 9 giờ, 22 phút, 57 giây và 492 mili-giây" bằng

$$\left[\begin{matrix} 3, & 2, & 9, & 22, & 57; & 492 \\ & 7, & 24, & 60, & 60; & 1000 \end{matrix}\right] \text{ giây.}$$

Đại lượng "10 bảng, 6 shilling, và 3 xu rưỡi (thruppence ha'penny)" từng có giá trị bằng $\left[\begin{smallmatrix} 10, & 6, & 3; & 1 \\ & 20, & 12; & 2 \end{smallmatrix}\right]$ nửa-xu trong tiền tệ Anh, trước khi Vương quốc Anh chuyển sang một hệ thống tiền tệ thuần túy thập phân.

Ta có thể cộng và trừ các số cơ số hỗn hợp bằng cách sử dụng một sự tổng quát hóa trực tiếp của các thuật toán cộng và trừ thông thường, tất nhiên với điều kiện là cùng một hệ thống cơ số hỗn hợp đang được sử dụng cho cả hai toán hạng (xem bài tập 4.3.1–9). Tương tự, ta có thể dễ dàng nhân hoặc chia một số cơ số hỗn hợp với các hằng số nguyên nhỏ, bằng cách sử dụng những mở rộng đơn giản của các phương pháp tính bằng giấy bút quen thuộc.

Các hệ thống cơ số hỗn hợp được thảo luận lần đầu tiên ở mức độ tổng quát đầy đủ bởi Georg Cantor [*Zeitschrift für Math. und Physik* **14** (1869), 121–128]. Bài tập 26 và 29 cung cấp thêm thông tin về chúng.

Một số câu hỏi liên quan đến các cơ số *vô tỷ* đã được khảo sát bởi W. Parry, *Acta Math. Acad. Sci. Hung.* **11** (1960), 401–416.

Bên cạnh các hệ thống được mô tả trong mục này, một số cách khác để biểu diễn số cũng được đề cập ở những nơi khác trong bộ sách này: hệ thống số tổ hợp (bài tập 1.2.6–56); hệ thống số Fibonacci (các bài tập 1.2.8–34, 5.4.2–10); hệ thống số phi ($\phi$) (bài tập 1.2.8–35); các biểu diễn theo môđun (Mục 4.3.2); mã Gray (Mục 7.2.1); và chữ số La Mã (Mục 9.1).

### BÀI TẬP

**1.** $[15]$ Hãy biểu diễn $-10, -9, \dots, 9, 10$ trong hệ thống số có cơ số là $-2$.

**► 2.** $[24]$ Xét bốn hệ thống số sau đây: (a) nhị phân (dấu-độ lớn); (b) nhị phân âm (cơ số $-2$); (c) tam phân cân bằng; và (d) cơ số $b = \frac{1}{10}$. Hãy sử dụng từng hệ thống trong bốn hệ thống số này để biểu diễn mỗi số trong ba số sau: (i) $-49$; (ii) $-3\frac{1}{7}$ (hãy chỉ ra chu kỳ lặp); (iii) $\pi$ (tới một vài chữ số có nghĩa).

**3.** $[20]$ Hãy biểu diễn $-49 + i$ trong hệ thống tứ phân ảo.

**4.** $[15]$ Giả sử ta có một chương trình `MIX` trong đó ô nhớ `A` chứa một số có dấu cơ số nằm giữa byte 3 và byte 4, còn ô nhớ `B` chứa một số

<!-- [Vol. 2 | Book Page 210 | PDF Page 222] -->

có dấu cơ số nằm giữa byte 2 và byte 3. (Byte ngoài cùng bên trái là byte số 1). Dấu cơ số sẽ nằm ở đâu, trong các thanh ghi A và X, sau các lệnh dưới đây?
$$\text{(a) }\texttt{LDA A; MUL B} \qquad\qquad \text{(b) }\texttt{LDA A; SRAX 5; DIV B}$$

**5.** $[00]$ Hãy giải thích tại sao một số nguyên âm trong ký pháp bù chín lại có biểu diễn trong ký pháp bù mười luôn lớn hơn một đơn vị, nếu các biểu diễn đó được coi như các số dương.

**6.** $[16]$ Các số nguyên $p$-bit lớn nhất và nhỏ nhất có thể được biểu diễn trong (a) ký pháp nhị phân dấu-độ lớn (bao gồm một bit dành cho dấu), (b) ký pháp bù hai, (c) ký pháp bù một là bao nhiêu?

**7.** $[M20]$ Nội dung chính chỉ định nghĩa ký pháp bù mười cho các số nguyên được biểu diễn trong một từ máy tính đơn lẻ. Có cách nào để định nghĩa một ký pháp bù mười *cho mọi số thực*, có "độ chính xác vô hạn", tương tự như định nghĩa trong nội dung chính hay không? Có cách nào tương tự để định nghĩa một ký pháp bù chín cho mọi số thực hay không?

**8.** $[M10]$ Hãy chứng minh Phương trình (5).

**► 9.** $[15]$ Hãy đổi các số *bát phân* sau đây sang ký pháp *thập lục phân*, sử dụng các chữ số thập lục phân $\text{0, 1, \dots, 9, A, B, C, D, E, F}$: $12$; $5655$; $2550276$; $76545336$; $3726755$.

**10.** $[M22]$ Hãy tổng quát hóa Phương trình (5) sang ký pháp cơ số hỗn hợp như trong (9).

**11.** $[22]$ Hãy thiết kế một thuật toán sử dụng hệ thống số $-2$ để tính tổng của $(a_n \dots a_1 a_0)_{-2}$ và $(b_n \dots b_1 b_0)_{-2}$, thu được kết quả $(c_{n+2} \dots c_1 c_0)_{-2}$.

**12.** $[23]$ Hãy đặc tả các thuật toán chuyển đổi (a) số nhị phân dấu-độ lớn $\pm(a_n \dots a_0)_2$ sang dạng nhị phân âm $(b_{n+1} \dots b_0)_{-2}$ của nó; và (b) số nhị phân âm $(b_{n+1} \dots b_0)_{-2}$ sang dạng dấu-độ lớn $\pm(a_{n+1} \dots a_0)_2$ của nó.

**► 13.** $[M21]$ Trong hệ thập phân có một số con số có hai khai triển thập phân vô hạn; ví dụ, $2.3599999\dots = 2.3600000\dots$. Hệ *thập phân âm* (cơ số $-10$) có các khai triển duy nhất hay không, hay cũng có những số thực có hai khai triển vô hạn khác nhau trong cơ số này?

**14.** $[14]$ Hãy nhân $(11321)_{2i}$ với chính nó trong hệ thống tứ phân ảo bằng phương pháp được minh họa trong nội dung chính.

**15.** $[M24]$ Các tập hợp $S = \{\,\sum_{k \ge 1} a_k b^{-k} \mid a_k \text{ là một chữ số hợp lệ}\,\}$, tương tự như Hình 1, đối với hệ thống số thập phân âm và hệ thống số tứ phân ảo là gì?

**16.** $[M24]$ Hãy thiết kế một thuật toán để cộng $1$ vào $(a_n \dots a_1 a_0)_{i-1}$ trong hệ thống số $i - 1$.

**17.** $[M30]$ Có vẻ hơi kỳ lạ khi $i - 1$ được đề xuất làm một cơ số của hệ thống số, thay vì con số tương tự nhưng trực giác đơn giản hơn là $i + 1$. Liệu mọi số phức $a + bi$, trong đó $a$ và $b$ là các số nguyên, có thể được biểu diễn trong một hệ thống số theo vị trí với cơ số $i + 1$, chỉ sử dụng các chữ số $0$ và $1$ hay không?

**18.** $[HM32]$ Hãy chứng minh rằng hình song long ở Hình 1 là một tập đóng chứa một lân cận của gốc tọa độ. (Hệ quả là, mọi số phức đều có một biểu diễn nhị phân với cơ số $i - 1$.)

**► 19.** $[23]$ (David W. Matula.) Giả sử $D$ là một tập hợp gồm $b$ số nguyên, chứa đúng một nghiệm cho phương trình đồng dư $x \equiv j \pmod b$ với mỗi $0 \le j < b$. Hãy chứng minh rằng mọi số nguyên $m$ (dương, âm hoặc bằng không) đều có thể được biểu diễn dưới dạng $m = (a_n \dots a_0)_b$, trong đó tất cả các $a_j$ đều thuộc $D$, khi và chỉ khi mọi số nguyên nằm trong phạm vi $l \le m \le u$ đều có thể được biểu diễn như vậy, với $l = -\max\{a \mid a \in D\}/(b - 1)$ và $u = -\min\{a \mid a \in D\}/(b - 1)$. Ví dụ, $D = \{-1, 0, \dots, b - 2\}$ thỏa mãn các điều kiện với mọi $b \ge 3$. [*Gợi ý:* Hãy thiết kế một thuật toán dựng nên một biểu diễn thích hợp.]

<!-- [Vol. 2 | Book Page 211 | PDF Page 223] -->

**20.** $[HM28]$ (David W. Matula.) Xét một hệ thống số thập phân sử dụng các chữ số $D = \{-1, 0, 8, 17, 26, 35, 44, 53, 62, 71\}$ thay vì $\{0, 1, \dots, 9\}$. Kết quả của bài tập 19 suy ra (giống như trong bài tập 18) rằng mọi số thực đều có một khai triển thập phân vô hạn sử dụng các chữ số từ $D$.

Trong hệ thập phân thông thường, bài tập 13 chỉ ra rằng một số con số có hai biểu diễn. (a) Hãy tìm một số thực có *nhiều hơn* hai biểu diễn $D$-thập phân. (b) Hãy chứng minh rằng không có số thực nào có vô hạn biểu diễn $D$-thập phân. (c) Hãy chứng minh rằng có không đếm được các số có từ hai biểu diễn $D$-thập phân trở lên.

**21.** $[M22]$ (C. E. Shannon.) Liệu mọi số thực (dương, âm hoặc bằng không) có thể được biểu thị trong một hệ thống "thập phân cân bằng", tức là dưới dạng $\sum_{k \le n} a_k 10^k$, với một số nguyên $n$ nào đó và một dãy $a_n, a_{n-1}, a_{n-2}, \dots$ nào đó, trong đó mỗi $a_k$ là một trong mười số $\{-4\frac{1}{2}, -3\frac{1}{2}, -2\frac{1}{2}, -1\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, 1\frac{1}{2}, 2\frac{1}{2}, 3\frac{1}{2}, 4\frac{1}{2}\}$ hay không? (Mặc dù số không không nằm trong số các chữ số được phép, ta ngầm giả sử rằng $a_{n+1}, a_{n+2}, \dots$ đều bằng không.) Hãy tìm tất cả các biểu diễn của số không trong hệ thống số này, và tìm tất cả các biểu diễn của số một.

**22.** $[HM25]$ Đặt $\alpha = -\sum_{m \ge 1} 10^{-m^2}$. Cho $\epsilon > 0$ và một số thực $x$ bất kỳ, hãy chứng minh rằng tồn tại một biểu diễn "thập phân" sao cho $0 < |x - \sum_{k=0}^n a_k 10^k| < \epsilon$, trong đó mỗi $a_k$ chỉ được phép nhận một trong ba giá trị $0$, $1$, hoặc $\alpha$. (Không có lũy thừa âm nào của 10 được sử dụng trong biểu diễn này!)

**23.** $[HM30]$ Giả sử $D$ là một tập hợp gồm $b$ số thực sao cho mọi số thực dương đều có một biểu diễn $\sum_{k \le n} a_k b^k$ với mọi $a_k \in D$. Bài tập 20 cho thấy rằng có thể có nhiều số không có biểu diễn *duy nhất*; nhưng hãy chứng minh rằng tập hợp $T$ gồm tất cả các số như vậy có độ đo không (measure zero), nếu $0 \in D$. Hãy chỉ ra rằng kết luận này không nhất thiết đúng nếu $0 \notin D$.

**24.** $[M35]$ Hãy tìm vô hạn tập hợp $D$ khác nhau gồm mười số nguyên không âm thỏa mãn ba điều kiện sau: (i) $\gcd(D) = 1$; (ii) $0 \in D$; (iii) mọi số thực dương đều có thể được biểu diễn dưới dạng $\sum_{k \le n} a_k 10^k$ với mọi $a_k \in D$.

**25.** $[M25]$ (S. A. Cook.) Giả sử $b$, $u$ và $v$ là các số nguyên dương, với $b \ge 2$ và $0 < v < b^m$. Hãy chứng minh rằng biểu diễn cơ số $b$ của $u/v$ không chứa một mạch (run) gồm $m$ chữ số liên tiếp bằng $b - 1$, ở bất kỳ đâu bên phải dấu cơ số. (Theo quy ước, không có mạch gồm vô hạn chữ số $(b - 1)$ nào được cho phép trong biểu diễn cơ số $b$ tiêu chuẩn.)

**26.** $[HM30]$ (N. S. Mendelsohn.) Giả sử $\langle \beta_n \rangle$ là một dãy các số thực được xác định với mọi số nguyên $n$, $-\infty < n < \infty$, sao cho

$$\beta_n < \beta_{n+1}; \qquad \lim_{n \to \infty} \beta_n = \infty; \qquad \lim_{n \to -\infty} \beta_n = 0.$$

Giả sử $\langle c_n \rangle$ là một dãy tùy ý gồm các số nguyên dương được xác định với mọi số nguyên $n$, $-\infty < n < \infty$. Ta nói rằng một số $x$ có một "biểu diễn suy rộng" (generalized representation) nếu tồn tại một số nguyên $n$ và một dãy vô hạn các số nguyên $a_n, a_{n-1}, a_{n-2}, \dots$ sao cho $x = \sum_{k \le n} a_k \beta_k$, trong đó $a_n \ne 0$, $0 \le a_k \le c_k$, và $a_k < c_k$ với vô hạn chỉ số $k$.

Hãy chứng minh rằng mọi số thực dương $x$ có *đúng một* biểu diễn suy rộng khi và chỉ khi

$$\beta_{n+1} = \sum_{k \le n} c_k \beta_k \qquad \text{với mọi } n.$$

(Hệ quả là, các hệ thống cơ số hỗn hợp với các cơ số nguyên đều có tính chất này; và các hệ thống cơ số hỗn hợp với $\beta_1 = (c_0 + 1)\beta_0$, $\beta_2 = (c_1 + 1)(c_0 + 1)\beta_0$, $\dots$, $\beta_{-1} = \beta_0/(c_{-1} + 1)$, $\dots$ là những hệ thống số tổng quát nhất thuộc loại này.)

<!-- [Vol. 2 | Book Page 212 | PDF Page 224] -->

**27.** $[M21]$ Hãy chứng minh rằng mọi số nguyên khác không đều có một "biểu diễn nhị phân đảo dấu" (reversing binary representation) duy nhất

$$2^{e_0} - 2^{e_1} + \dots + (-1)^t 2^{e_t},$$

trong đó $e_0 < e_1 < \dots < e_t$.

**► 28.** $[M24]$ Hãy chứng minh rằng mọi số phức khác không có dạng $a + bi$ trong đó $a$ và $b$ là các số nguyên đều có một "biểu diễn nhị phân xoay vòng" (revolving binary representation) duy nhất

$$(1 + i)^{e_0} + i(1 + i)^{e_1} - (1 + i)^{e_2} - i(1 + i)^{e_3} + \dots + i^t(1 + i)^{e_t},$$

trong đó $e_0 < e_1 < \dots < e_t$. (Hãy so sánh với bài tập 27.)

**29.** $[M35]$ (N. G. de Bruijn.) Giả sử $S_0, S_1, S_2, \dots$ là các tập hợp gồm những số nguyên không âm; ta sẽ nói rằng họ $\{S_0, S_1, S_2, \dots\}$ có Tính chất B nếu mọi số nguyên không âm $n$ đều có thể được viết dưới dạng

$$n = s_0 + s_1 + s_2 + \dots, \qquad s_j \in S_j,$$

theo *đúng một* cách. (Tính chất B ngụ ý rằng $0 \in S_j$ với mọi $j$, vì $n = 0$ chỉ có thể được biểu diễn dưới dạng $0 + 0 + 0 + \dots$.) Bất kỳ hệ thống số cơ số hỗn hợp nào với các cơ số $b_0, b_1, b_2, \dots$ cũng cung cấp một ví dụ về một họ các tập hợp thỏa mãn Tính chất B, nếu ta đặt $S_j = \{0, B_j, \dots, (b_j - 1)B_j\}$, trong đó $B_j = b_0 b_1 \dots b_{j-1}$; ở đây biểu diễn của $n = s_0 + s_1 + s_2 + \dots$ tương ứng một cách hiển nhiên với biểu diễn cơ số hỗn hợp (9) của nó. Hơn nữa, nếu họ $\{S_0, S_1, S_2, \dots\}$ có Tính chất B, và nếu $A_0, A_1, A_2, \dots$ là một phân hoạch bất kỳ của tập các số nguyên không âm (sao cho ta có $A_0 \cup A_1 \cup A_2 \cup \dots = \{0, 1, 2, \dots\}$ và $A_i \cap A_j = \emptyset$ với $i \ne j$; một số tập $A_j$ có thể rỗng), thì họ "thu gọn" $\{T_0, T_1, T_2, \dots\}$ cũng có Tính chất B, trong đó $T_j$ là tập hợp tất cả các tổng $\sum_{i \in A_j} s_i$ lấy trên mọi cách chọn khả dĩ của $s_i \in S_i$.

Hãy chứng minh rằng *bất kỳ* họ $\{T_0, T_1, T_2, \dots\}$ nào thỏa mãn Tính chất B đều có thể thu được bằng cách thu gọn một họ $\{S_0, S_1, S_2, \dots\}$ nào đó tương ứng với một hệ thống số cơ số hỗn hợp.

**30.** $[M39]$ (N. G. de Bruijn.) Hệ thống số nhị phân âm cho ta thấy rằng mọi số nguyên (dương, âm hoặc bằng không) đều có một biểu diễn duy nhất dưới dạng

$$(-2)^{e_1} + (-2)^{e_2} + \dots + (-2)^{e_t}, \qquad e_1 > e_2 > \dots > e_t \ge 0, \qquad t \ge 0.$$

Mục đích của bài tập này là khám phá những sự tổng quát hóa của hiện tượng này.
- **a)** Giả sử $b_0, b_1, b_2, \dots$ là một dãy các số nguyên sao cho mọi số nguyên $n$ đều có một biểu diễn duy nhất dưới dạng
  $$n = b_{e_1} + b_{e_2} + \dots + b_{e_t}, \qquad e_1 > e_2 > \dots > e_t \ge 0, \qquad t \ge 0.$$
  (Một dãy $\langle b_n \rangle$ như vậy được gọi là một "cơ sở nhị phân" — binary basis.) Hãy chỉ ra rằng tồn tại một chỉ số $j$ sao cho $b_j$ là số lẻ, nhưng $b_k$ là số chẵn với mọi $k \ne j$.
- **b)** Hãy chứng minh rằng một cơ sở nhị phân $\langle b_n \rangle$ luôn có thể được sắp xếp lại thành dạng $d_0, 2d_1, 4d_2, \dots = \langle 2^n d_n \rangle$, trong đó mỗi $d_k$ đều là số lẻ.
- **c)** Nếu mỗi phần tử trong $d_0, d_1, d_2, \dots$ ở câu (b) đều bằng $\pm 1$, hãy chứng minh rằng $\langle b_n \rangle$ là một cơ sở nhị phân khi và chỉ khi có vô hạn số $+1$ và vô hạn số $-1$.
- **d)** Hãy chứng minh rằng $7, -13 \cdot 2, 7 \cdot 2^2, -13 \cdot 2^3, \dots, 7 \cdot 2^{2k}, -13 \cdot 2^{2k+1}, \dots$ là một cơ sở nhị phân, và tìm biểu diễn của $n = 1$.

<!-- [Vol. 2 | Book Page 213 | PDF Page 225] -->

**► 31.** $[M35]$ Một sự tổng quát hóa của số học bù hai, được gọi là "các số 2-adic", đã được K. Hensel giới thiệu trong *Crelle* **127** (1904), 51–84. (Trên thực tế ông đã khảo sát *các số $p$-adic*, với bất kỳ số nguyên tố $p$ nào.) Một số 2-adic có thể được xem như một số nhị phân

$$u = (\dots u_3 u_2 u_1 u_0 . u_{-1} \dots u_{-n})_2,$$

mà biểu diễn của nó kéo dài vô hạn về phía bên trái dấu nhị phân, nhưng chỉ có hữu hạn vị trí về phía bên phải. Phép cộng, trừ và nhân các số 2-adic được thực hiện theo các thủ tục số học thông thường, vốn về nguyên tắc có thể được mở rộng vô hạn về phía bên trái. Ví dụ,

$$\begin{aligned}
7 &= (\dots 00000000000111)_2 & \tfrac{1}{7} &= (\dots 110110110110111)_2 \\
-7 &= (\dots 11111111111001)_2 & -\tfrac{1}{7} &= (\dots 001001001001001)_2 \\
\tfrac{7}{4} &= (\dots 00000000000001.11)_2 & \tfrac{1}{10} &= (\dots 110011001100110.1)_2
\end{aligned}$$

$$\sqrt{-7} = (\dots 100000010110101)_2 \quad \text{hoặc} \quad (\dots 011111101001011)_2.$$

Ở đây $7$ xuất hiện như số nguyên nhị phân bảy thông thường, trong khi $-7$ là phần bù hai của nó (kéo dài vô hạn về bên trái); dễ dàng kiểm chứng rằng thủ tục thông thường để cộng các số nhị phân sẽ cho $-7 + 7 = (\dots 00000)_2 = 0$, khi thủ tục được tiếp tục vô hạn. Các giá trị của $\frac{1}{7}$ và $-\frac{1}{7}$ là các số 2-adic duy nhất mà, khi được nhân hình thức với $7$, lần lượt cho ra $1$ và $-1$. Các giá trị của $\frac{7}{4}$ và $\frac{1}{10}$ là những ví dụ về các số 2-adic không phải là "số nguyên" 2-adic, bởi chúng có các bit khác không ở bên phải dấu nhị phân. Hai giá trị của $\sqrt{-7}$, vốn là hai số đối nhau, là những số 2-adic duy nhất mà khi được bình phương một cách hình thức sẽ cho ra giá trị $(\dots 11111111111001)_2$.
- **a)** Hãy chứng minh rằng bất kỳ số 2-adic $u$ nào cũng có thể chia được cho bất kỳ số 2-adic khác không $v$ nào để thu được một số 2-adic duy nhất $w$ thỏa mãn $u = vw$. (Do đó tập hợp các số 2-adic tạo thành một "trường" — field; xem Mục 4.6.1.)
- **b)** Hãy chứng minh rằng biểu diễn 2-adic của số hữu tỷ $-1/(2n + 1)$ có thể thu được như sau, khi $n$ là một số nguyên dương: Trước hết tìm khai triển nhị phân thông thường của $+1/(2n + 1)$, vốn có dạng tuần hoàn $(0.\alpha\alpha\alpha\dots)_2$ với một xâu $\alpha$ nào đó gồm các số 0 và 1. Khi đó $-1/(2n + 1)$ là số 2-adic $(\dots\alpha\alpha\alpha)_2$.
- **c)** Hãy chứng minh rằng biểu diễn của một số 2-adic $u$ là tuần hoàn kể từ một lúc nào đó (tức là $u_{N+\lambda} = u_N$ với mọi $N$ đủ lớn, với một $\lambda \ge 1$ nào đó) khi và chỉ khi $u$ là số hữu tỷ (tức là $u = m/n$, với hai số nguyên $m$ và $n$ nào đó).
- **d)** Hãy chứng minh rằng, khi $n$ là một số nguyên, $\sqrt{n}$ là một số 2-adic khi và chỉ khi nó thỏa mãn $n \bmod 2^{2k+3} = 2^{2k}$ với một số nguyên không âm $k$ nào đó. (Như vậy, các khả năng là hoặc $n \bmod 8 = 1$, hoặc $n \bmod 32 = 4$, v.v.)

**32.** $[M40]$ (I. Z. Ruzsa.) Hãy dựng vô hạn số nguyên mà biểu diễn tam phân của chúng chỉ sử dụng các chữ số 0 và 1 đồng thời biểu diễn ngũ phân của chúng chỉ sử dụng các chữ số 0, 1 và 2.

**33.** $[M40]$ (D. A. Klarner.) Giả sử $D$ là một tập hợp số nguyên bất kỳ, $b$ là một số nguyên dương bất kỳ, và $k_n$ là số lượng các số nguyên phân biệt có thể được viết dưới dạng các số có $n$ chữ số $(a_{n-1} \dots a_1 a_0)_b$ theo cơ số $b$ với các chữ số $a_i$ thuộc $D$. Hãy chứng minh rằng dãy $\langle k_n \rangle$ thỏa mãn một hệ thức truy hồi tuyến tính, và giải thích cách tính hàm sinh $\sum_n k_n z^n$. Hãy minh họa thuật toán của bạn bằng cách chỉ ra rằng $k_n$ là một số Fibonacci trong trường hợp $b = 3$ và $D = \{-1, 0, 3\}$.

**► 34.** $[22]$ (G. W. Reitwiesner, 1960.) Hãy giải thích cách biểu diễn một số nguyên cho trước $n$ dưới dạng $(\dots a_2 a_1 a_0)_2$, trong đó mỗi $a_j$ là $-1$, $0$, hoặc $1$, sao cho sử dụng ít chữ số khác không nhất.
