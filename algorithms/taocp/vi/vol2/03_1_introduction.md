<!-- [Vol. 2 | Book Page 1 | PDF Page 13] -->

# CHƯƠNG BA (CHAPTER THREE)

# SỐ NGẪU NHIÊN (RANDOM NUMBERS)

> *Bất kỳ ai cân nhắc các phương pháp số học*  
> *để tạo ra những chữ số ngẫu nhiên*  
> *thì, tất nhiên, đều đang ở trong trạng thái tội lỗi.*  
> — JOHN VON NEUMANN (1951)

> *Để người đời khỏi nghi ngờ câu chuyện của anh là giả dối,*  
> *Hãy luôn giữ tính hợp lý có xác suất ở trong tầm mắt.*  
> — JOHN GAY (1727)

> *Không thiếu những tia sáng*  
> *dẫn đường cho con người thực hành năng lực Phỏng đoán Ngẫu nhiên (Stocastick) của mình.*  
> — JOHN OWEN (1662)

## 3.1. GIỚI THIỆU (INTRODUCTION)

NHỮNG CON SỐ được "chọn ngẫu nhiên" rất hữu ích trong nhiều loại ứng dụng khác nhau. Ví dụ:

a) *Mô phỏng (Simulation).* Khi máy tính được sử dụng để mô phỏng các hiện tượng tự nhiên, các số ngẫu nhiên là cần thiết để làm cho mọi thứ trở nên chân thực. Mô phỏng bao trùm nhiều lĩnh vực, từ nghiên cứu vật lý hạt nhân (nơi các hạt chịu những va chạm ngẫu nhiên) cho đến vận trù học (nơi mọi người đi vào, chẳng hạn, một sân bay sau những khoảng thời gian ngẫu nhiên).

b) *Lấy mẫu (Sampling).* Việc kiểm tra tất cả các trường hợp khả dĩ thường là không khả thi trong thực tế, nhưng một mẫu ngẫu nhiên sẽ mang lại cái nhìn sâu sắc về những gì cấu thành nên hành vi "điển hình".

c) *Giải tích số (Numerical analysis).* Nhiều kỹ thuật tài tình để giải các bài toán số phức tạp đã được phát minh bằng cách sử dụng các số ngẫu nhiên. Nhiều cuốn sách đã được viết về chủ đề này.

d) *Lập trình máy tính (Computer programming).* Các giá trị ngẫu nhiên tạo nên một nguồn dữ liệu tốt để kiểm thử tính hiệu quả của các thuật toán máy tính. Quan trọng hơn, chúng giữ vai trò cốt tử đối với hoạt động của các *thuật toán ngẫu nhiên hóa* (*randomized algorithms*), vốn thường vượt trội hơn hẳn so với các thuật toán tất định tương ứng. Cách sử dụng số ngẫu nhiên này là ứng dụng chính mà chúng ta quan tâm trong bộ sách này; điều đó lý giải tại sao

<!-- [Vol. 2 | Book Page 2 | PDF Page 14] -->

các số ngẫu nhiên đã được đem ra xem xét ngay tại đây trong Chương 3, trước khi hầu hết các thuật toán máy tính khác xuất hiện.

e) *Ra quyết định (Decision making).* Có những báo cáo cho biết nhiều nhà điều hành đưa ra quyết định của mình bằng cách tung đồng xu hoặc ném phi tiêu, v.v. Người ta cũng đồn rằng một số giáo sư đại học chấm điểm trên cơ sở như vậy. Đôi khi việc đưa ra một quyết định hoàn toàn "không thiên vị" (*unbiased*) là rất quan trọng. Tính ngẫu nhiên cũng là một phần thiết yếu của các chiến lược tối ưu trong lý thuyết trò chơi ma trận.

f) *Thẩm mỹ (Aesthetics).* Thêm một chút ngẫu nhiên sẽ làm cho đồ họa và âm nhạc do máy tính tạo ra có vẻ sống động hơn. Ví dụ, một mẫu hình như

![Một lưới các hình vuông bị nhiễu nhẹ có xu hướng trông bắt mắt hơn một lưới các hình vuông đều đặn cứng nhắc.](../../assets/vol2/fig_03_01_aesthetics.png)

trong những ngữ cảnh nhất định. [Xem D. E. Knuth, *Bull. Amer. Math. Soc.* **1** (1979), 369.]

g) *Giải trí (Recreation).* Đổ xúc xắc, tráo các bộ bài, quay bánh xe roulette, v.v., là những trò tiêu khiển hấp dẫn đối với hầu hết mọi người. Những cách sử dụng số ngẫu nhiên truyền thống này đã gợi lên tên gọi "phương pháp Monte Carlo" (*Monte Carlo method*), một thuật ngữ chung dùng để mô tả bất kỳ thuật toán nào có sử dụng số ngẫu nhiên.

Những người suy ngẫm về chủ đề này hầu như lúc nào cũng đi vào các cuộc thảo luận triết học về việc từ "ngẫu nhiên" (*random*) có nghĩa là gì. Theo một nghĩa nào đó, không hề có thứ gọi là một con số ngẫu nhiên đơn lẻ; chẳng hạn, số 2 có phải là một số ngẫu nhiên không? Thay vào đó, chúng ta nói về một *dãy các số ngẫu nhiên độc lập* (*sequence of independent random numbers*) với một *phân phối* (*distribution*) xác định trước, và điều này nói một cách nôm na có nghĩa là mỗi số thu được thuần túy nhờ sự tình cờ, không liên quan gì đến các số khác của dãy, và mỗi số có một xác suất xác định trước để rơi vào bất kỳ khoảng giá trị cho trước nào.

Một phân phối *đều* (*uniform distribution*) trên một tập hợp hữu hạn các số là phân phối mà trong đó mỗi số khả dĩ đều có khả năng xảy ra ngang nhau. Một phân phối thường được hiểu ngầm là phân phối đều trừ khi một phân phối nào khác được nêu cụ thể.

Mỗi chữ số trong mười chữ số từ 0 đến 9 sẽ xuất hiện khoảng $\frac{1}{10}$ số lần trong một dãy chữ số ngẫu nhiên (phân phối đều). Mỗi cặp hai chữ số liên tiếp sẽ xuất hiện khoảng $\frac{1}{100}$ số lần, v.v. Tuy nhiên, nếu chúng ta lấy một dãy ngẫu nhiên thực sự gồm một triệu chữ số, nó sẽ không phải lúc nào cũng có đúng 100,000 chữ số không, 100,000 chữ số một, v.v. Trên thực tế, cơ hội xảy ra điều này là khá mong manh; một *dãy* gồm những dãy như vậy mới có tính chất này xét theo mức trung bình.

Bất kỳ dãy xác định nào gồm một triệu chữ số đều có khả năng xảy ra ngang bằng với bất kỳ dãy nào khác. Do đó, nếu chúng ta đang chọn ngẫu nhiên một triệu chữ số và nếu 999,999 chữ số đầu tiên trong đó tình cờ đều ra bằng không, thì cơ hội để chữ số cuối cùng bằng không vẫn chính xác là $\frac{1}{10}$, trong một tình huống ngẫu nhiên thực sự. Những phát biểu này có vẻ nghịch lý đối với nhiều người, nhưng thực chất không hề có mâu thuẫn nào cả.

Có một số cách để xây dựng những định nghĩa trừu tượng chuẩn chỉnh về tính ngẫu nhiên, và chúng ta sẽ quay lại chủ đề thú vị này trong Mục 3.5; nhưng hiện tại, hãy tạm bằng lòng với cách hiểu trực giác về khái niệm này.

Nhiều năm trước đây, những người cần các số ngẫu nhiên trong công việc nghiên cứu khoa học của mình thường rút các quả bóng ra khỏi một "chiếc bình được khuấy kỹ", hoặc họ đổ xúc xắc hay chia

<!-- [Vol. 2 | Book Page 3 | PDF Page 15] -->

bài. Một bảng gồm hơn 40,000 chữ số ngẫu nhiên, "được lấy ngẫu nhiên từ các báo cáo điều tra dân số", đã được L. H. C. Tippett công bố vào năm 1927. Kể từ đó, một số thiết bị đã được chế tạo để sinh số ngẫu nhiên bằng cơ học. Cỗ máy đầu tiên như vậy được M. G. Kendall và B. Babington-Smith sử dụng vào năm 1939 để tạo ra một bảng gồm 100,000 chữ số ngẫu nhiên. Máy tính Ferranti Mark I, được lắp đặt lần đầu vào năm 1951, có một lệnh tích hợp sẵn đưa 20 bit ngẫu nhiên vào thanh ghi tích lũy (*accumulator*) bằng cách sử dụng một bộ tạo nhiễu điện trở; tính năng này đã được A. M. Turing đề xuất. Năm 1955, Tập đoàn RAND (RAND Corporation) đã công bố một bảng được sử dụng rộng rãi gồm một triệu chữ số ngẫu nhiên thu được với sự trợ giúp của một thiết bị chuyên dụng khác. Một cỗ máy sinh số ngẫu nhiên nổi tiếng tên là ERNIE đã được sử dụng trong nhiều năm để chọn ra các con số trúng thưởng trong giải xổ số Trái phiếu Tiết kiệm Cao cấp (Premium Savings Bonds) của Anh. [Xem các bài báo của Kendall và Babington-Smith trong *J. Royal Stat. Soc.* **A101** (1938), 147–166; **B6** (1939), 51–61. Xem thêm thảo luận của S. H. Lavington về máy Mark I trong *CACM* **21** (1978), 4–12; bài điểm sách về bảng RAND trong *Math. Comp.* **10** (1956), 39–43; và thảo luận về máy ERNIE của W. E. Thomson, *J. Royal Stat. Soc.* **A122** (1959), 301–333.]

Ngay sau khi máy tính ra đời, người ta bắt đầu tìm kiếm những cách hiệu quả để thu được các số ngẫu nhiên ngay bên trong các chương trình máy tính. Có thể sử dụng một bảng tra sẵn, nhưng phương pháp này có tính ứng dụng hạn chế do yêu cầu về dung lượng bộ nhớ và thời gian nhập dữ liệu, do bảng có thể quá ngắn, và do việc chuẩn bị cũng như duy trì bảng khá phiền phức. Một cỗ máy như ERNIE có thể được gắn vào máy tính, giống như trong máy Ferranti Mark I, nhưng cách này đã tỏ ra không thỏa đáng vì không thể tái tạo lại chính xác các phép tính ở lần thứ hai khi kiểm tra lỗi chương trình; hơn nữa, những cỗ máy như vậy thường có xu hướng gặp phải các trục trặc cực kỳ khó phát hiện. Những tiến bộ về công nghệ đã làm cho các bảng tra trở nên hữu ích trở lại trong thập niên 1990, bởi vì một tỷ byte ngẫu nhiên đã được kiểm định kỹ lưỡng có thể được phân phối trên đĩa CDROM. George Marsaglia đã giúp hồi sinh các bảng số ngẫu nhiên vào năm 1995 bằng cách chuẩn bị một đĩa trình diễn chứa 650 megabyte ngẫu nhiên, được tạo ra bằng cách kết hợp đầu ra của một mạch đi-ốt nhiễu với nhạc rap được xáo trộn tất định. (Ông gọi đó là "nhiễu trắng và đen" — *"white and black noise"*.)

Sự bất cập của các phương pháp cơ học trong những ngày đầu đã dẫn đến mối quan tâm tới việc tạo ra các số ngẫu nhiên bằng cách sử dụng chính các phép toán số học thông thường của máy tính. John von Neumann lần đầu tiên đề xuất hướng tiếp cận này vào khoảng năm 1946; ý tưởng của ông là lấy bình phương của số ngẫu nhiên liền trước và trích ra các chữ số ở giữa. Ví dụ, nếu chúng ta đang sinh các số có 10 chữ số và giá trị liền trước là 5772156649, chúng ta bình phương nó lên để được

$$33317792380594909201;$$

do đó số tiếp theo là 7923805949.

Có một sự phản bác khá hiển nhiên đối với kỹ thuật này: Làm sao một dãy được sinh ra theo cách như vậy lại có thể là ngẫu nhiên được, khi mà mỗi số đều hoàn toàn được xác định bởi số đứng trước nó? (Hãy xem lời bình luận của von Neumann ở đầu chương này.) Câu trả lời là dãy đó *không* ngẫu nhiên, nhưng nó *có vẻ* (*appears*) là ngẫu nhiên. Trong các ứng dụng điển hình, mối quan hệ thực sự giữa một số và

<!-- [Vol. 2 | Book Page 4 | PDF Page 16] -->

số kế tiếp nó không mang ý nghĩa vật lý nào; do đó bản chất phi ngẫu nhiên không thực sự là điều bất lợi. Về mặt trực giác, các chữ số ở giữa của bình phương dường như là một sự xáo trộn khá tốt của con số liền trước.

Các dãy được sinh ra theo cách tất định như thế này thường được gọi là các dãy *giả ngẫu nhiên* (*pseudorandom*) hoặc *tựa ngẫu nhiên* (*quasirandom*) trong các tài liệu kỹ thuật hàn lâm, nhưng ở hầu hết các nơi trong cuốn sách này chúng ta sẽ gọi đơn giản chúng là các dãy ngẫu nhiên, với sự hiểu ngầm rằng chúng chỉ *có vẻ* là ngẫu nhiên. Mà thực ra "có vẻ ngẫu nhiên" có lẽ cũng là tất cả những gì có thể nói về bất kỳ dãy ngẫu nhiên nào. Các số ngẫu nhiên được sinh một cách tất định trên máy tính đã hoạt động khá tốt trong hầu hết mọi ứng dụng, miễn là một phương pháp phù hợp đã được lựa chọn cẩn thận. Tất nhiên, các dãy tất định không phải lúc nào cũng là câu trả lời; chúng chắc chắn không nên thay thế máy ERNIE để quay xổ số.

"Phương pháp bình phương lấy giữa" (*middle-square method*) nguyên thủy của von Neumann trên thực tế đã tỏ ra là một nguồn sinh số ngẫu nhiên tương đối kém. Mối nguy hiểm nằm ở chỗ dãy số có xu hướng rơi vào một lối mòn, tức là một chu trình ngắn gồm các phần tử lặp đi lặp lại. Ví dụ, nếu số không bao giờ xuất hiện như một số của dãy, nó sẽ tự duy trì chính nó mãi mãi.

Một số người đã thử nghiệm với phương pháp bình phương lấy giữa vào đầu những năm 1950. Làm việc với các số có bốn chữ số thay vì mười chữ số, G. E. Forsythe đã thử 16 giá trị khởi đầu khác nhau và nhận thấy rằng 12 trong số đó dẫn đến các dãy kết thúc bằng chu trình 6100, 2100, 4100, 8100, 6100, $\dots$, trong khi hai trong số chúng suy biến về số không. Các phép thử nghiệm sâu rộng hơn đã được thực hiện bởi N. Metropolis, chủ yếu trong hệ nhị phân. Ông đã chỉ ra rằng khi sử dụng các số 20 bit, có 13 chu trình khác nhau mà dãy bình phương lấy giữa có thể suy biến vào đó, và chu trình dài nhất trong số đó có độ dài chu kỳ là 142.

Khá dễ để khởi động lại phương pháp bình phương lấy giữa tại một giá trị mới khi phát hiện ra số không, nhưng các chu trình dài thì khó tránh hơn đôi chút. Bài tập 6 và 7 thảo luận một số cách thú vị để xác định chu trình của các dãy tuần hoàn mà chỉ sử dụng rất ít dung lượng bộ nhớ.

Một nhược điểm lý thuyết của phương pháp bình phương lấy giữa được nêu trong bài tập 9 và 10. Mặt khác, khi làm việc với các số 38 bit, Metropolis đã thu được một dãy gồm khoảng 750,000 số trước khi sự suy biến xảy ra, và $750,000 \times 38$ bit thu được đã vượt qua các phép kiểm định thống kê về tính ngẫu nhiên một cách thỏa đáng. [*Symp. on Monte Carlo Methods* (Wiley, 1956), 29–36.] Kinh nghiệm này cho thấy rằng phương pháp bình phương lấy giữa *có thể* mang lại kết quả dùng được, nhưng khá nguy hiểm nếu đặt nhiều niềm tin vào nó trước khi thực hiện những tính toán kiểm tra công phu.

Nhiều bộ sinh số ngẫu nhiên đang được sử dụng vào thời điểm chương này được viết lần đầu tiên không được tốt cho lắm. Theo truyền thống, người ta thường có xu hướng né tránh việc tìm hiểu về những chương trình con như vậy; các phương pháp cũ tương đối bất cập cứ thế được truyền tay một cách mù quáng từ lập trình viên này sang lập trình viên khác, cho đến khi những người sử dụng chẳng còn hiểu gì về những hạn chế ban đầu nữa. Trong chương này chúng ta sẽ thấy rằng những sự thật quan trọng nhất về các bộ sinh số ngẫu nhiên không hề khó học, mặc dù sự thận trọng là cần thiết để tránh những cạm bẫy thường gặp.

Không dễ gì phát minh ra một nguồn sinh số ngẫu nhiên hoàn hảo không thể sai sót. Sự thật này đã để lại ấn tượng sâu sắc đầy thuyết phục đối với tác giả vào năm 1959, khi ông cố gắng tạo ra một bộ sinh số ngẫu nhiên cực kỳ tốt bằng cách sử dụng hướng tiếp cận kỳ lạ sau đây:

<!-- [Vol. 2 | Book Page 5 | PDF Page 17] -->

**Thuật toán K** (*Bộ sinh số "siêu ngẫu nhiên" — "Super-random" number generator*). Cho một số thập phân 10 chữ số $X$, thuật toán này có thể được dùng để biến đổi $X$ thành con số sẽ xuất hiện tiếp theo trong một dãy được kỳ vọng là ngẫu nhiên. Mặc dù thuật toán này có vẻ như sẽ tạo ra một dãy khá ngẫu nhiên, những lý do được nêu dưới đây chỉ ra rằng trên thực tế nó hoàn toàn không tốt chút nào. (Người đọc không cần nghiên cứu thuật toán này quá chi tiết ngoại trừ việc quan sát xem nó phức tạp đến mức nào; đặc biệt, hãy lưu ý các bước K1 và K2.)

- **K1.** [Chọn số lần lặp.] Đặt $Y \leftarrow \lfloor X/10^9 \rfloor$, chữ số có trọng số lớn nhất của $X$. (Chúng ta sẽ thực hiện các bước từ K2 đến K13 đúng $Y + 1$ lần; nghĩa là, chúng ta sẽ áp dụng các phép biến đổi ngẫu nhiên hóa một số *ngẫu nhiên* lần.)
- **K2.** [Chọn bước ngẫu nhiên.] Đặt $Z \leftarrow \lfloor X/10^8 \rfloor \bmod 10$, chữ số có trọng số lớn thứ hai của $X$. Chuyển tới bước $\text{K}(3 + Z)$. (Nghĩa là, bây giờ chúng ta nhảy tới một bước *ngẫu nhiên* trong chương trình.)
- **K3.** [Đảm bảo $\ge 5 \times 10^9$.] Nếu $X < 5000000000$, đặt $X \leftarrow X + 5000000000$.
- **K4.** [Bình phương lấy giữa.] Thay $X$ bằng $\lfloor X^2/10^5 \rfloor \bmod 10^{10}$, tức là bằng phần giữa của bình phương của $X$.
- **K5.** [Nhân.] Thay $X$ bằng $(1001001001\,X) \bmod 10^{10}$.
- **K6.** [Giả phần bù.] Nếu $X < 100000000$, thì đặt $X \leftarrow X + 9814055677$; ngược lại đặt $X \leftarrow 10^{10} - X$.
- **K7.** [Đổi chỗ hai nửa.] Đổi chỗ năm chữ số bậc thấp của $X$ với năm chữ số bậc cao; nghĩa là, đặt $X \leftarrow 10^5(X \bmod 10^5) + \lfloor X/10^5 \rfloor$, tức 10 chữ số ở giữa của $(10^{10} + 1)X$.
- **K8.** [Nhân.] Giống như bước K5.
- **K9.** [Giảm các chữ số.] Giảm mỗi chữ số khác không trong biểu diễn thập phân của $X$ đi một đơn vị.
- **K10.** [Biến đổi 99999.] Nếu $X < 10^5$, đặt $X \leftarrow X^2 + 99999$; ngược lại đặt $X \leftarrow X - 99999$.
- **K11.** [Chuẩn hóa.] (Tại thời điểm này $X$ không thể bằng không.) Nếu $X < 10^9$, đặt $X \leftarrow 10X$ và lặp lại bước này.
- **K12.** [Bình phương lấy giữa có cải biên.] Thay $X$ bằng $\lfloor X(X - 1)/10^5 \rfloor \bmod 10^{10}$, tức là bằng 10 chữ số ở giữa của $X(X - 1)$.
- **K13.** [Lặp lại?] Nếu $Y > 0$, giảm $Y$ đi 1 và quay lại bước K2. Nếu $Y = 0$, thuật toán kết thúc với $X$ là giá trị "ngẫu nhiên" mong muốn. $\blacksquare$

(Chương trình ngôn ngữ máy tương ứng với thuật toán này được chủ đích viết phức tạp đến mức một người đọc bản in mã lệnh của nó mà không có các chú thích giải thích sẽ không thể biết chương trình đang làm gì.)

Xét tất cả những bước biến đổi lắt léo của Thuật toán K, chẳng phải nghe rất hợp lý khi cho rằng nó sẽ tạo ra một nguồn cung gần như vô hạn các con số ngẫu nhiên đến mức khó tin hay sao? Không hề! Trên thực tế, khi thuật toán này lần đầu tiên được đưa lên máy tính, nó gần như ngay lập tức hội tụ về giá trị 10 chữ số 6065038420, một con số mà — do sự trùng hợp

<!-- [Vol. 2 | Book Page 6 | PDF Page 18] -->

**Bảng 1**  
MỘT SỰ TRÙNG HỢP KHỔNG LỒ: CON SỐ 6065038420 ĐƯỢC BIẾN ĐỔI THÀNH CHÍNH NÓ BỞI THUẬT TOÁN K.

| Bước | $X$ (sau bước đó) | | Bước | $X$ (sau bước đó) | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| K1 | 6065038420 | | K9 | 1107855700 | |
| K3 | 6065038420 | | K10 | 1107755701 | |
| K4 | 6910360760 | | K11 | 1107755701 | |
| K5 | 8031120760 | | K12 | 1226919902 | $Y = 3$ |
| K6 | 1968879240 | | K5 | 0048821902 | |
| K7 | 7924019688 | | K6 | 9862877579 | |
| K8 | 9631707688 | | K7 | 7757998628 | |
| K9 | 8520606577 | | K8 | 2384626628 | |
| K10 | 8520506578 | | K9 | 1273515517 | |
| K11 | 8520506578 | | K10 | 1273415518 | |
| K12 | 0323372207 | $Y = 6$ | K11 | 1273415518 | |
| K6 | 9676627793 | | K12 | 5870802097 | $Y = 2$ |
| K7 | 2779396766 | | K11 | 5870802097 | |
| K8 | 4942162766 | | K12 | 3172562687 | $Y = 1$ |
| K9 | 3831051655 | | K4 | 1540029446 | |
| K10 | 3830951656 | | K5 | 7015475446 | |
| K11 | 3830951656 | | K6 | 2984524554 | |
| K12 | 1905867781 | $Y = 5$ | K7 | 2455429845 | |
| K12 | 3319967479 | $Y = 4$ | K8 | 2730274845 | |
| K6 | 6680032521 | | K9 | 1620163734 | |
| K7 | 3252166800 | | K10 | 1620063735 | |
| K8 | 2218966800 | | K11 | 1620063735 | |
| | | | K12 | 6065038420 | $Y = 0$ |

phi thường — lại bị biến đổi thành chính nó bởi thuật toán (xem Bảng 1). Với một số khởi đầu khác, dãy bắt đầu lặp lại sau 7401 giá trị, trong một chu kỳ tuần hoàn có độ dài 3178.

Bài học rút ra từ câu chuyện này là *các số ngẫu nhiên không nên được sinh ra bằng một phương pháp được chọn ngẫu nhiên*. Cần phải sử dụng một số cơ sở lý thuyết nhất định.

Trong các mục tiếp theo, chúng ta sẽ xem xét những bộ sinh số ngẫu nhiên vượt trội hơn hẳn phương pháp bình phương lấy giữa và Thuật toán K. Các dãy số tương ứng được đảm bảo có những tính chất ngẫu nhiên đáng mong đợi nhất định, và hiện tượng suy biến sẽ không xảy ra. Chúng ta sẽ khám phá chi tiết những lý do đằng sau hành vi giống như ngẫu nhiên này, đồng thời cũng sẽ xem xét các kỹ thuật để thao tác trên các số ngẫu nhiên. Ví dụ, một trong những khảo sát của chúng ta sẽ là việc tráo một bộ bài được mô phỏng bên trong một chương trình máy tính.

Mục 3.6 tóm tắt chương này và liệt kê một số nguồn tài liệu tham khảo.

## BÀI TẬP (EXERCISES)

- ► **1.** $[20]$ Giả sử bạn muốn thu được một chữ số thập phân một cách ngẫu nhiên mà không dùng máy tính. Những phương pháp nào sau đây sẽ phù hợp?

<!-- [Vol. 2 | Book Page 7 | PDF Page 19] -->

  - **a)** Mở một cuốn danh bạ điện thoại tại một vị trí ngẫu nhiên bằng cách chọc ngón tay vào đâu đó trong cuốn sổ, và sử dụng chữ số hàng đơn vị của con số đầu tiên tìm thấy trên trang được chọn.
  - **b)** Giống như (a), nhưng sử dụng chữ số hàng đơn vị của số *trang*.
  - **c)** Đổ một viên xúc xắc có hình dạng khối hai mươi mặt đều (*regular icosahedron*), mà hai mươi mặt của nó đã được đánh nhãn bằng các chữ số $0, 0, 1, 1, \dots, 9, 9$. Sử dụng chữ số xuất hiện ở mặt trên cùng khi viên xúc xắc dừng lại. (Một chiếc bàn phủ nỉ có bề mặt cứng được khuyên dùng khi đổ xúc xắc.)
  - **d)** Đặt một ống đếm Geiger trước một nguồn phóng xạ trong một phút (có che chắn bảo vệ bản thân) và sử dụng chữ số hàng đơn vị của số đếm thu được. Giả sử rằng ống đếm Geiger hiển thị số lượng xung đếm theo ký hiệu thập phân, và số đếm ban đầu bằng không.
  - **e)** Liếc nhìn đồng hồ đeo tay của bạn; và nếu vị trí của kim giây nằm giữa $6n$ và $6(n + 1)$ giây, hãy chọn chữ số $n$.
  - **f)** Nhờ một người bạn nghĩ ra một chữ số ngẫu nhiên, và sử dụng chữ số mà người đó đọc lên.
  - **g)** Nhờ một kẻ thù nghĩ ra một chữ số ngẫu nhiên, và sử dụng chữ số mà người đó đọc lên.
  - **h)** Giả sử có 10 con ngựa tham gia vào một cuộc đua và bạn hoàn toàn không biết chút gì về năng lực của chúng. Hãy gán cho những con ngựa này các chữ số từ 0 đến 9 theo cách tùy ý, và sau cuộc đua hãy sử dụng chữ số của con ngựa chiến thắng.

- **2.** $[M22]$ Trong một dãy ngẫu nhiên gồm một triệu chữ số thập phân, xác suất để có đúng 100,000 chữ số cho mỗi chữ số khả dĩ là bao nhiêu?

- **3.** $[10]$ Con số nào đứng tiếp theo sau 1010101010 trong phương pháp bình phương lấy giữa?

- **4.** $[20]$ (a) Tại sao giá trị của $X$ không thể bằng không khi bước K11 của Thuật toán K được thực hiện? Thuật toán sẽ gặp trục trặc gì nếu $X$ có thể bằng không? (b) Hãy sử dụng Bảng 1 để suy ra điều gì sẽ xảy ra khi Thuật toán K được áp dụng lặp đi lặp lại với giá trị khởi đầu $X = 3830951656$.

- **5.** $[15]$ Hãy giải thích tại sao, trong mọi trường hợp, không thể kỳ vọng Thuật toán K cung cấp vô hạn số ngẫu nhiên, theo nghĩa là (ngay cả khi sự trùng hợp nêu trong Bảng 1 đã không xảy ra) người ta biết trước rằng bất kỳ dãy nào được sinh bởi Thuật toán K cuối cùng cũng sẽ tuần hoàn.

- ► **6.** $[M21]$ Giả sử chúng ta muốn sinh một dãy các số nguyên $X_0, X_1, X_2, \dots,$ trong phạm vi $0 \le X_n < m$. Gọi $f(x)$ là một hàm bất kỳ sao cho $0 \le x < m$ kéo theo $0 \le f(x) < m$. Xét một dãy được tạo thành theo quy tắc $X_{n+1} = f(X_n)$. (Các ví dụ là phương pháp bình phương lấy giữa và Thuật toán K.)
  - **a)** Chứng minh rằng dãy này sẽ tuần hoàn kể từ một lúc nào đó (*ultimately periodic*), theo nghĩa là tồn tại các số $\lambda$ và $\mu$ sao cho các giá trị
    $$X_0, \, X_1, \, \dots, \, X_\mu, \, \dots, \, X_{\mu+\lambda-1}$$
    là đôi một phân biệt, nhưng $X_{n+\lambda} = X_n$ khi $n \ge \mu$. Hãy tìm giá trị lớn nhất và nhỏ nhất có thể có của $\mu$ và $\lambda$.
  - **b)** (R. W. Floyd.) Chứng minh rằng tồn tại một số $n > 0$ sao cho $X_n = X_{2n}$; và giá trị nhỏ nhất như vậy của $n$ nằm trong khoảng $\mu \le n \le \mu + \lambda$. Hơn nữa giá trị của $X_n$ là duy nhất theo nghĩa nếu $X_n = X_{2n}$ và $X_r = X_{2r}$, thì $X_r = X_n$.
  - **c)** Sử dụng ý tưởng của phần (b) để thiết kế một thuật toán tính $\mu$ và $\lambda$ cho bất kỳ hàm $f$ cho trước và bất kỳ $X_0$ cho trước nào, chỉ sử dụng $O(\mu + \lambda)$ bước và chỉ một số lượng bị chặn các ô nhớ.

<!-- [Vol. 2 | Book Page 8 | PDF Page 20] -->

- ► **7.** $[M21]$ (R. P. Brent, 1977.) Gọi $\ell(n)$ là lũy thừa lớn nhất của 2 nhỏ hơn hoặc bằng $n$; như vậy, chẳng hạn, $\ell(15) = 8$ và $\ell(\ell(n)) = \ell(n)$.
  - **a)** Chứng minh rằng, theo ký hiệu trong bài tập 6, tồn tại một số $n > 0$ sao cho $X_n = X_{\ell(n)-1}$. Hãy tìm một công thức biểu diễn số $n$ nhỏ nhất như vậy theo các tham số tuần hoàn $\mu$ và $\lambda$.
  - **b)** Áp dụng kết quả này để thiết kế một thuật toán có thể dùng kết hợp với bất kỳ bộ sinh số ngẫu nhiên nào thuộc dạng $X_{n+1} = f(X_n)$, nhằm ngăn không cho nó lặp chu trình vô hạn. Thuật toán của bạn phải tính được độ dài chu kỳ $\lambda$, và chỉ được sử dụng một lượng nhỏ dung lượng bộ nhớ — bạn không được phép đơn thuần lưu trữ tất cả các giá trị của dãy đã tính!

- **8.** $[23]$ Hãy khảo sát đầy đủ phương pháp bình phương lấy giữa trong trường hợp các số thập phân có hai chữ số.
  - **a)** Chúng ta có thể bắt đầu quá trình với bất kỳ giá trị nào trong 100 giá trị khả dĩ 00, 01, $\dots$, 99. Có bao nhiêu giá trị trong số này cuối cùng dẫn đến chu trình lặp 00, 00, $\dots$? [*Ví dụ:* Bắt đầu với 43, chúng ta thu được dãy 43, 84, 05, 02, 00, 00, 00, $\dots$.]
  - **b)** Có bao nhiêu chu trình cuối cùng khả dĩ? Chu trình dài nhất có độ dài bao nhiêu?
  - **c)** Giá trị hoặc những giá trị khởi đầu nào sẽ cho số lượng phần tử phân biệt lớn nhất trước khi dãy lặp lại?

- **9.** $[M14]$ Chứng minh rằng phương pháp bình phương lấy giữa sử dụng các số có $2n$ chữ số trong hệ cơ số $b$ có nhược điểm sau đây: Nếu dãy chứa bất kỳ số nào có $n$ chữ số có trọng số lớn nhất bằng không, thì các số tiếp theo sẽ ngày càng nhỏ đi cho đến khi số không xuất hiện lặp đi lặp lại.

- **10.** $[M16]$ Dưới các giả thiết của bài tập liền trước, bạn có thể nói gì về dãy các số đứng sau $X$ nếu $n$ chữ số có trọng số *nhỏ nhất* của $X$ bằng không? Điều gì xảy ra nếu $n + 1$ chữ số có trọng số nhỏ nhất bằng không?

- ► **11.** $[M26]$ Xét các dãy của những bộ sinh số ngẫu nhiên có dạng được mô tả trong bài tập 6. Nếu chúng ta chọn ngẫu nhiên $f(x)$ và $X_0$ — nói cách khác, nếu chúng ta giả sử rằng mỗi hàm trong số $m^m$ hàm khả dĩ $f(x)$ đều có xác suất ngang nhau và mỗi giá trị trong số $m$ giá trị khả dĩ của $X_0$ đều có xác suất ngang nhau — thì xác suất để dãy cuối cùng sẽ suy biến thành một chu trình có độ dài $\lambda = 1$ là bao nhiêu? (*Lưu ý:* Các giả thiết của bài toán này mang lại một cách tự nhiên để hình dung về một bộ sinh số ngẫu nhiên "ngẫu nhiên" thuộc loại này. Một phương pháp như Thuật toán K có thể được kỳ vọng sẽ hành xử phần nào giống với bộ sinh đang xét ở đây; câu trả lời cho bài toán này cung cấp một thước đo cho thấy sự trùng hợp trong Bảng 1 thực sự khổng lồ đến mức nào.)

- ► **12.** $[M31]$ Dưới các giả thiết của bài tập liền trước, độ dài trung bình của chu trình cuối cùng là bao nhiêu? Độ dài trung bình của dãy trước khi nó bắt đầu đi vào chu trình là bao nhiêu? (Theo ký hiệu của bài tập 6, chúng ta muốn khảo sát các giá trị trung bình của $\lambda$ và của $\mu + \lambda$.)

- **13.** $[M42]$ Nếu $f(x)$ được chọn ngẫu nhiên theo nghĩa của bài tập 11, thì độ dài trung bình của chu trình *dài nhất* có thể thu được bằng cách thay đổi giá trị khởi đầu $X_0$ là bao nhiêu? (*Lưu ý:* Chúng ta đã từng xét bài toán tương tự trong trường hợp $f(x)$ là một hoán vị ngẫu nhiên; xem bài tập 1.3.3–23.)

- **14.** $[M38]$ Nếu $f(x)$ được chọn ngẫu nhiên theo nghĩa của bài tập 11, thì số lượng trung bình các chu trình cuối cùng phân biệt có thể thu được bằng cách thay đổi giá trị khởi đầu là bao nhiêu? [Xem bài tập 8(b).]

- **15.** $[M15]$ Nếu $f(x)$ được chọn ngẫu nhiên theo nghĩa của bài tập 11, thì xác suất để không có chu trình cuối cùng nào có độ dài bằng 1, bất kể cách chọn $X_0$, là bao nhiêu?

<!-- [Vol. 2 | Book Page 9 | PDF Page 21] -->

- **16.** $[15]$ Một dãy được sinh như trong bài tập 6 phải bắt đầu lặp lại sau khi tối đa $m$ giá trị đã được sinh ra. Giả sử chúng ta tổng quát hóa phương pháp sao cho $X_{n+1}$ phụ thuộc vào cả $X_{n-1}$ lẫn $X_n$; một cách hình thức, gọi $f(x, y)$ là một hàm sao cho $0 \le x, y < m$ kéo theo $0 \le f(x, y) < m$. Dãy được xây dựng bằng cách chọn $X_0$ và $X_1$ tùy ý, và sau đó đặt
  $$X_{n+1} = f(X_n, X_{n-1}), \qquad \text{với } n > 0.$$
  Chu kỳ tối đa có thể hình dung đạt được trong trường hợp này là bao nhiêu?

- **17.** $[10]$ Hãy tổng quát hóa tình huống trong bài tập liền trước sao cho $X_{n+1}$ phụ thuộc vào $k$ giá trị đứng liền trước của dãy.

- **18.** $[M20]$ Hãy phát minh một phương pháp tương tự như phương pháp ở bài tập 7 để tìm chu trình trong dạng tổng quát của bộ sinh số ngẫu nhiên được thảo luận ở bài tập 17.

- **19.** $[M48]$ Giải các bài toán từ bài tập 11 đến 15 cho trường hợp tổng quát hơn khi $X_{n+1}$ phụ thuộc vào $k$ giá trị đứng liền trước của dãy; mỗi hàm trong số $m^{m^k}$ hàm $f(x_1, \dots, x_k)$ được coi là có xác suất ngang nhau. (*Lưu ý:* Số lượng các hàm mang lại chu kỳ *tối đa* được phân tích trong bài tập 2.3.4.2–23.)

- **20.** $[30]$ Tìm tất cả các số không âm $X < 10^{10}$ cuối cùng dẫn tới con số tự tái tạo trong Bảng 1 thông qua Thuật toán K.

- **21.** $[42]$ Chứng minh hoặc bác bỏ: Ánh xạ $X \mapsto f(X)$ được xác định bởi Thuật toán K có đúng năm chu trình, với các độ dài 3178, 1606, 1024, 943, và 1.

- **22.** $[21]$ (H. Rolletschek.) Liệu có phải là một ý tưởng hay nếu sinh các số ngẫu nhiên bằng cách sử dụng dãy $f(0), f(1), f(2), \dots,$ trong đó $f$ là một hàm ngẫu nhiên, thay vì sử dụng $x_0, f(x_0), f(f(x_0)),$ v.v.?

- ► **23.** $[M26]$ (D. Foata và A. Fuchs, 1970.) Chứng minh rằng mỗi hàm trong số $m^m$ hàm $f(x)$ được xét trong bài tập 6 đều có thể được biểu diễn dưới dạng một dãy $(x_0, x_1, \dots, x_{m-1})$ có các tính chất sau đây:
  - **i)** $(x_0, x_1, \dots, x_{m-1})$ là một hoán vị của $(f(0), f(1), \dots, f(m - 1))$.
  - **ii)** $(f(0), \dots, f(m - 1))$ có thể được khôi phục một cách duy nhất từ $(x_0, x_1, \dots, x_{m-1})$.
  - **iii)** Các phần tử xuất hiện trong các chu trình của $f$ là $\{x_0, x_1, \dots, x_{k-1}\}$, trong đó $k$ là chỉ số dưới lớn nhất sao cho $k$ phần tử này đôi một phân biệt.
  - **iv)** $x_j \notin \{x_0, x_1, \dots, x_{j-1}\}$ kéo theo $x_{j-1} = f(x_j)$, trừ khi $x_j$ là phần tử nhỏ nhất trong một chu trình của $f$.
  - **v)** $(f(0), f(1), \dots, f(m - 1))$ là một hoán vị của $(0, 1, \dots, m - 1)$ khi và chỉ khi $(x_0, x_1, \dots, x_{m-1})$ biểu diễn hoán vị *ngược* (*inverse*) của hoán vị đó theo "tương ứng khác thường" (*unusual correspondence*) ở Mục 1.3.3.
  - **vi)** $x_0 = x_1$ khi và chỉ khi $(x_1, \dots, x_{m-1})$ biểu diễn một cây có hướng (*oriented tree*) theo phép dựng của bài tập 2.3.4.4–18, với $f(x)$ là nút cha của $x$.
