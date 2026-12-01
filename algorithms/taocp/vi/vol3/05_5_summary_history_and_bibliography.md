<!-- [Vol. 3 | Book Page 380 | PDF Page 391] -->
# 5.5. TÓM TẮT, LỊCH SỬ VÀ THƯ MỤC TÀI LIỆU

GIỜ ĐÂY KHI CHÚNG TA đã gần đi đến cuối chương sách dài khổng lồ này, tốt hơn hết chúng ta nên "sắp xếp lại" những sự kiện quan trọng nhất mà mình đã nghiên cứu.

Một thuật toán sắp xếp là một thủ tục bố trí lại một tệp gồm các bản ghi sao cho các khóa nằm theo thứ tự tăng dần. Sự sắp đặt có trật tự này rất hữu ích bởi vì nó gom các bản ghi có khóa bằng nhau lại gần nhau, cho phép xử lý hiệu quả nhiều tệp được sắp xếp theo cùng một khóa, dẫn đến các thuật toán truy xuất hiệu quả, và làm cho kết quả đầu ra của máy tính trông bớt hỗn độn hơn.

*Sắp xếp nội* (internal sorting) được sử dụng khi toàn bộ các bản ghi đều nằm vừa trong bộ nhớ trong tốc độ cao của máy tính. Chúng ta đã nghiên cứu hơn hai tá thuật toán sắp xếp nội ở các mức độ chi tiết khác nhau; và có lẽ chúng ta sẽ thấy hạnh phúc hơn nếu không biết quá nhiều cách tiếp cận khác nhau cho bài toán này! Việc tìm hiểu tất cả các kỹ thuật đó rất thú vị, nhưng giờ đây chúng ta phải đối mặt với viễn cảnh đáng sợ là phải thực sự quyết định xem nên dùng phương pháp nào trong một tình huống cho trước.

Sẽ thật tuyệt vời nếu chỉ một hoặc hai phương pháp sắp xếp chiếm ưu thế tuyệt đối so với tất cả các phương pháp còn lại, bất kể ứng dụng hay chiếc máy tính đang được sử dụng là gì. Nhưng trên thực tế, mỗi phương pháp đều có những ưu điểm đặc thù của riêng mình. Chẳng hạn, sắp xếp nổi bọt (Thuật toán 5.2.2B) dường như chẳng có điểm sáng nào để cứu vãn, vì luôn có một cách tốt hơn để làm những gì nó làm; thế nhưng ngay cả kỹ thuật này, khi được tổng quát hóa một cách thích hợp, lại hóa ra hữu ích cho việc sắp xếp trên hai băng từ (xem Mục 5.4.8). Do đó, ta thấy rằng hầu như tất cả các thuật toán đều xứng đáng được ghi nhớ, vì luôn có một số ứng dụng mà ở đó chúng tỏ ra là tốt nhất.

Bản điểm lược ngắn gọn dưới đây nêu bật những nét chính của các thuật toán quan trọng nhất mà chúng ta đã gặp đối với sắp xếp nội. Như thường lệ, $N$ biểu thị số lượng bản ghi trong tệp đã cho.

1. *Đếm phân phối* (Distribution counting), Thuật toán 5.2D, rất hữu ích khi các khóa có miền giá trị nhỏ. Thuật toán này ổn định (không làm ảnh hưởng đến thứ tự của các bản ghi có khóa bằng nhau), nhưng đòi hỏi không gian bộ nhớ cho các bộ đếm và cho $2N$ bản ghi. Một cải biên giúp tiết kiệm $N$ vị trí lưu bản ghi này với cái giá phải trả là mất tính ổn định xuất hiện trong bài tập 5.2–13.

2. *Chèn trực tiếp* (Straight insertion), Thuật toán 5.2.1S, là phương pháp đơn giản nhất để lập trình, không yêu cầu thêm không gian bộ nhớ, và khá hiệu quả đối với $N$ nhỏ (chẳng hạn $N \le 25$). Với $N$ lớn, nó chậm đến mức không thể chịu nổi trừ khi dữ liệu đầu vào đã gần như có thứ tự.

3. *Shellsort*, Thuật toán 5.2.1D, cũng khá dễ lập trình và sử dụng không gian bộ nhớ tối thiểu; đồng thời nó có hiệu quả hợp lý đối với $N$ lớn vừa phải (chẳng hạn $N \le 1000$).

4. *Chèn danh sách* (List insertion), Thuật toán 5.2.1L, sử dụng cùng ý tưởng cơ bản như chèn trực tiếp, nên chỉ phù hợp với $N$ nhỏ. Giống như các phương pháp sắp xếp danh sách khác được mô tả dưới đây, nó tiết kiệm chi phí di chuyển các bản ghi dài bằng cách thao tác trên các mối nối (links); điều này đặc biệt có lợi khi các bản ghi có độ dài thay đổi hoặc là một phần của các cấu trúc dữ liệu khác.

5. Các kỹ thuật *tính toán địa chỉ* (Address calculation) hoạt động hiệu quả khi các khóa có phân phối đã biết trước (thường là phân phối đều); các biến thể chính của cách tiếp cận này là *chèn đa danh sách* (multiple list insertion — Chương trình 5.2.1M), và phương pháp kết hợp cơ số-chèn của MacLaren

<!-- [Vol. 3 | Book Page 381 | PDF Page 392] -->
(được thảo luận ở cuối Mục 5.2.5). Phương pháp sau có thể được thực hiện chỉ với $O(\sqrt{N}\,)$ ô nhớ phụ trợ. Một phương pháp hai lượt có khả năng học một phân phối không đều được thảo luận trong Định lý 5.2.5T.

6. *Đổi chỗ trộn* (Merge exchange), Thuật toán 5.2.2M (phương pháp của Batcher) và người anh em họ của nó là *sắp xếp bitonic* (bài tập 5.3.4–10) rất hữu ích khi có thể thực hiện đồng thời một số lượng lớn các phép so sánh.

7. *Quicksort*, Thuật toán 5.2.2Q (phương pháp của Hoare) có lẽ là kỹ thuật đa dụng hữu ích nhất cho sắp xếp nội, bởi vì nó đòi hỏi rất ít không gian bộ nhớ và thời gian chạy trung bình của nó trên hầu hết các máy tính đều đánh bại các đối thủ cạnh tranh khi được cài đặt tốt. Tuy nhiên, nó có thể chạy *rất* chậm trong trường hợp xấu nhất, vì vậy cần phải lựa chọn cẩn thận các phần tử phân hoạch (chốt) bất cứ khi nào dữ liệu có khả năng không ngẫu nhiên. Việc chọn trung vị của ba phần tử, như gợi ý trong bài tập 5.2.2–55, làm cho hành vi trường hợp xấu nhất cực kỳ khó xảy ra và cũng cải thiện đôi chút thời gian chạy trung bình.

8. *Chọn trực tiếp* (Straight selection), Thuật toán 5.2.3S, là một phương pháp đơn giản đặc biệt phù hợp khi có sẵn phần cứng chuyên dụng để tìm nhanh phần tử nhỏ nhất của một danh sách.

9. *Heapsort*, Thuật toán 5.2.3H, yêu cầu bộ nhớ tối thiểu và được đảm bảo chạy khá nhanh; cả thời gian trung bình lẫn thời gian tối đa của nó đều xấp xỉ gấp đôi thời gian chạy trung bình của quicksort.

10. *Trộn danh sách* (List merging), Thuật toán 5.2.4L, là một phép sắp xếp danh sách mà giống như heapsort, được đảm bảo chạy khá nhanh ngay cả trong trường hợp xấu nhất; hơn nữa, nó ổn định đối với các khóa bằng nhau.

11. *Sắp xếp theo cơ số* (Radix sorting), sử dụng Thuật toán 5.2.5R, là một phép sắp xếp danh sách đặc biệt thích hợp cho các khóa hoặc khá ngắn hoặc có một trình tự đối chiếu từ điển khác thường. Phương pháp đếm phân phối (mục 1 ở trên) cũng có thể được sử dụng như một giải pháp thay thế cho việc nối kết; một thủ tục như vậy đòi hỏi $2N$ không gian bản ghi cộng với một bảng các bộ đếm, nhưng dạng thức đơn giản của vòng lặp trong cùng làm cho nó đặc biệt tốt đối với các máy tính "nghiền số" (number-crunching) siêu nhanh có bộ điều khiển nhìn trước (look-ahead control). *Cảnh báo:* Không nên dùng sắp xếp theo cơ số cho $N$ nhỏ!

12. *Chèn trộn* (Merge insertion), xem Mục 5.3.1, đặc biệt thích hợp cho các giá trị $N$ rất nhỏ trong một thủ tục được viết theo kiểu "mã trải thẳng" (straight-line-coded); chẳng hạn, nó sẽ là phương pháp thích hợp trong một ứng dụng đòi hỏi phải sắp xếp vô số nhóm gồm năm hoặc sáu bản ghi.

13. Các phương pháp lai (Hybrid methods), kết hợp một hoặc nhiều kỹ thuật ở trên, cũng hoàn toàn khả thi. Ví dụ, chèn trộn có thể được dùng để sắp xếp các tệp con ngắn phát sinh trong quicksort.

14. Cuối cùng, một phương pháp không tên xuất hiện trong lời giải của bài tập 5.2.1–3 dường như đòi hỏi chương trình sắp xếp ngắn nhất có thể. Nhưng thời gian chạy trung bình của nó, tỷ lệ thuận với $N^3$, khiến nó trở thành thủ tục sắp xếp chậm nhất trong cuốn sách này!

Bảng 1 tóm tắt các đặc trưng về tốc độ và không gian của nhiều phương pháp trong số này khi được lập trình cho máy `MIX`. Điều quan trọng cần nhận thức là các con số trong bảng này chỉ là những chỉ báo đại략 về thời gian sắp xếp tương đối; chúng chỉ áp dụng cho duy nhất một máy tính, và các giả định đưa ra về dữ liệu đầu vào không

<!-- [Vol. 3 | Book Page 382 | PDF Page 393] -->
**Bảng 1**
SO SÁNH CÁC PHƯƠNG PHÁP SẮP XẾP NỘI SỬ DỤNG MÁY TÍNH `MIX`

| Phương pháp | Tham chiếu | Ổn định? | Độ dài mã `MIX` | Không gian | Thời gian chạy: Trung bình | Thời gian chạy: Tối đa | $N = 16$ | $N = 1000$ | Ghi chú |
|---|---|---|---:|---|---|---|---:|---:|---|
| Đếm so sánh | Bài tập 5.2–5 | Có | 22 | $N(1 + \epsilon)$ | $4N^2 + 10N$ | $5.5N^2$ | 1065 | 3992432 | c |
| Đếm phân phối | Bài tập 5.2–9 | Có | 26 | $2N + 1000\epsilon$ | $22N + 10010$ | $22N$ | 10362 | 32010 | a |
| Chèn trực tiếp | Bài tập 5.2.1–33 | Có | 10 | $N + 1$ | $1.5N^2 + 9.5N$ | $3N^2$ | 412 | 1491928 | |
| Shellsort | Ch.trình 5.2.1D | Không | 21 | $N + \epsilon\lg N$ | $3.9N^{7/6} + 10N\lg N + 166N$ | $cN^{4/3}$ | 567 | 128758 | d, h |
| Chèn danh sách | Bài tập 5.2.1–33 | Có | 19 | $N(1 + \epsilon)$ | $1.25N^2 + 13.25N$ | $2.5N^2$ | 433 | 1248615 | b, c |
| Chèn đa danh sách | Ch.trình 5.2.1M | Không | 18 | $N + \epsilon(N + 100)$ | $.0175N^2 + 18N$ | $3.5N^2$ | 645 | 35246 | b, c, f, i |
| Đổi chỗ trộn | Bài tập 5.2.2–12 | Không | 35 | $N$ | $2.875N(\lg N)^2$ | $4N(\lg N)^2$ | 939 | 284366 | |
| Quicksort | Ch.trình 5.2.2Q | Không | 63 | $N + 2\epsilon\lg N$ | $11.67N\ln N - 1.74N$ | $\ge 2N^2$ | 470 | 81486 | |
| Quicksort trung vị của 3 | Bài tập 5.2.2–55 | Không | 100 | $N + 2\epsilon\lg N$ | $10.63N\ln N + 2.12N$ | $\ge N^2$ | 487 | 74574 | e |
| Đổi chỗ cơ số | Ch.trình 5.2.2R | Không | 45 | $N + 68\epsilon$ | $14.43N\ln N + 23.9N$ | $272N$ | 1135 | 137614 | g, i, j |
| Chọn trực tiếp | Ch.trình 5.2.3S | Không | 15 | $N$ | $2.5N^2 + 3N\ln N$ | $3.25N^2$ | 853 | 2525287 | j |
| Heapsort | Ch.trình 5.2.3H | Không | 30 | $N$ | $23.08N\ln N + 0.01N$ | $24.5N\ln N$ | 1068 | 159714 | h, j |
| Trộn danh sách | Ch.trình 5.2.4L | Có | 44 | $N(1 + \epsilon)$ | $14.43N\ln N + 4.92N$ | $14.4N\ln N$ | 761 | 104716 | b, c, j |
| Sắp xếp danh sách cơ số | Ch.trình 5.2.5R | Có | 36 | $N + \epsilon(N + 200)$ | $32N + 4838$ | $32N$ | 4250 | 36838 | b, c |

- **a:** Chỉ dành cho khóa có ba chữ số.
- **b:** Chỉ dành cho khóa có sáu chữ số (tức là ba byte).
- **c:** Đầu ra không được sắp đặt lại vật lý; trình tự cuối cùng được xác định ngầm thông qua các mối nối hoặc bộ đếm.
- **d:** Các số gia được chọn như trong 5.2.1–(11); một dãy tốt hơn đôi chút xuất hiện trong bài tập 5.2.1–29.
- **e:** $M = 9$, sử dụng `SRB`; đối với phiên bản dùng `DIV`, cộng thêm $1.60N$ vào thời gian chạy trung bình.
- **f:** $M = 100$ (kích thước byte).
- **g:** $M = 34$, vì $2^{34} > 10^{10} > 2^{33}$.
- **h:** Thời gian trung bình dựa trên ước lượng thực nghiệm, vì lý thuyết chưa hoàn chỉnh.
- **i:** Thời gian trung bình dựa trên giả định các khóa có phân phối đều.
- **j:** Các tinh chỉnh sâu hơn, được đề cập trong chính văn và các bài tập đi kèm chương trình này, sẽ làm giảm thêm thời gian chạy.

<!-- [Vol. 3 | Book Page 383 | PDF Page 394] -->
hoàn toàn nhất quán cho mọi chương trình. Những bảng so sánh như thế này đã được nhiều tác giả đưa ra, và chẳng có hai người nào đi đến cùng một kết luận. Mặt khác, các số liệu thời gian đó ít nhất cũng cho thấy một chỉ báo về mức tốc độ có thể kỳ vọng từ mỗi thuật toán khi sắp xếp một mảng khá nhỏ gồm các bản ghi dài một từ máy, bởi vì `MIX` là một máy tính khá điển hình.

Cột "Không gian" trong Bảng 1 cung cấp một số thông tin về lượng bộ nhớ phụ trợ được sử dụng bởi mỗi chương trình, tính theo đơn vị độ dài bản ghi. Ở đây $\epsilon$ biểu thị phân số của một bản ghi cần thiết cho một trường nối kết (link field); do đó, ví dụ, $N(1 + \epsilon)$ có nghĩa là phương pháp đòi hỏi không gian cho $N$ bản ghi cộng với $N$ trường nối kết.

Thời gian trung bình và thời gian tối đa tiệm cận xuất hiện trong Bảng 1 chỉ đưa ra các số hạng đầu chiếm ưu thế khi $N$ lớn, với giả định đầu vào ngẫu nhiên; $c$ biểu thị một hằng số không xác định. Những công thức này thường có thể gây hiểu lầm, vì vậy tổng thời gian chạy thực tế cũng đã được liệt kê cho các lần chạy mẫu của chương trình trên hai dãy dữ liệu đầu vào cụ thể. Trường hợp $N = 16$ đề cập đến mười sáu khóa xuất hiện trong rất nhiều ví dụ của Mục 5.2; còn trường hợp $N = 1000$ đề cập đến dãy $K_1, K_2, \dots, K_{1000}$ được xác định bởi

$$K_{1001} = 0; \qquad K_{n-1} = (3141592621K_n + 2113148651) \bmod 10^{10}.$$

Một chương trình `MIX` có chất lượng tương đối cao đã được sử dụng để đại diện cho mỗi thuật toán trong bảng, thường kết hợp cả những cải tiến đã được gợi ý trong các bài tập. Kích thước byte cho những lần chạy này là 100.

Các kỹ thuật *sắp xếp ngoại* (external sorting) khác với sắp xếp nội, bởi vì chúng phải sử dụng các cấu trúc dữ liệu tương đối nguyên thủy, và bởi vì người ta đặc biệt chú trọng đến việc cực tiểu hóa thời gian vào/ra của chúng. Mục 5.4.6 tóm tắt các phương pháp thú vị đã được phát triển cho việc trộn trên băng từ, và Mục 5.4.9 thảo luận về việc sử dụng đĩa từ và trống từ.

Tất nhiên, sắp xếp không phải là toàn bộ câu chuyện. Trong khi nghiên cứu tất cả các kỹ thuật sắp xếp này, chúng ta đã học được rất nhiều điều về cách thao tác với các cấu trúc dữ liệu, cách làm việc với bộ nhớ ngoài, và cách phân tích thuật toán; và có lẽ chúng ta thậm chí còn học được một chút về cách khám phá ra các thuật toán mới.

**Những bước phát triển buổi đầu.** Hành trình tìm kiếm nguồn gốc của các kỹ thuật sắp xếp ngày nay đưa chúng ta quay ngược về thế kỷ mười chín, khi những cỗ máy đầu tiên dùng để sắp xếp được phát minh. Hoa Kỳ tiến hành tổng điều tra dân số đối với toàn bộ công dân của mình vào đầu mỗi thập kỷ, và đến năm 1880 bài toán xử lý khối dữ liệu điều tra dân số đồ sộ đã trở nên vô cùng cấp bách; trên thực tế, tổng số người độc thân (so với người đã kết hôn) đã không bao giờ được lập bảng thống kê vào năm đó, mặc dù thông tin cần thiết đã được thu thập. Herman Hollerith, một nhân viên 20 tuổi của Cục Điều tra Dân số, đã chế tạo ra một cỗ máy lập bảng bằng điện tài tình nhằm đáp ứng nhu cầu thu thập thống kê tốt hơn, và khoảng 100 cỗ máy của ông đã được sử dụng thành công để lập bảng cho các cuộn hồ sơ điều tra dân số năm 1890.

Hình 94 cho thấy thiết bị chạy bằng pin nguyên bản của Hollerith; mối quan tâm chính của chúng ta nằm ở "hộp phân loại" (sorting box) ở bên phải, đã được mở ra để lộ một nửa trong số 26 ngăn bên trong. Người vận hành sẽ đưa một tấm bìa đục lỗ kích thước $6\frac{5}{8}'' \times 3\frac{1}{4}''$ vào "bộ ép" (press) và hạ tay cầm xuống; thao tác này làm cho các chốt gắn lò xo ở

<!-- [Vol. 3 | Book Page 384 | PDF Page 395] -->
tấm trên tiếp xúc với các chén thủy ngân ở tấm dưới tại bất kỳ vị trí nào có lỗ đục trên tấm bìa. Các mạch điện khép kín tương ứng sẽ làm cho các mặt đồng hồ liên kết trên bảng điều khiển nhích lên một đơn vị; và hơn thế nữa, một trong 26 nắp của hộp phân loại sẽ bật mở. Tại thời điểm này, người vận hành sẽ mở lại bộ ép, bỏ tấm bìa vào ngăn đang mở, rồi đóng nắp lại. Tương truyền có một người đàn ông đã chạy 19.071 tấm bìa qua cỗ máy này chỉ trong một ngày làm việc kéo dài $6\frac{1}{2}$ giờ, đạt trung bình khoảng 49 tấm bìa mỗi phút! (Một người vận hành điển hình sẽ làm việc với tốc độ bằng khoảng một phần ba mức này.)

![Hình 94. Máy lập bảng và phân loại nguyên bản của Hollerith.](../../assets/vol3/fig_05_94_hollerith_machine.png)

**Hình 94.** Máy lập bảng và phân loại nguyên bản của Hollerith. (Ảnh do kho lưu trữ IBM cung cấp.)

Dân số tiếp tục đà tăng trưởng không ngừng nghỉ, và các máy lập bảng-phân loại ban đầu không còn đủ nhanh để xử lý cuộc tổng điều tra dân số năm 1900; vì vậy Hollerith đã chế tạo một cỗ máy khác nhằm ngăn chặn một cuộc khủng hoảng xử lý dữ liệu mới. Thiết bị mới của ông (được cấp bằng sáng chế vào năm 1901 và 1904) có bộ nạp bìa tự động, và trên thực tế nó trông về cơ bản giống hệt các máy phân loại bìa hiện đại. Câu chuyện về những cỗ máy buổi đầu của Hollerith đã được kể lại với những chi tiết thú vị bởi Leon E. Truesdell, *The Development of Punch Card Tabulation* (Washington: U.S. Bureau of the Census, 1965); xem thêm các tường thuật đương thời trên *Columbia College School of Mines Quarterly* **10** (1889), 238–255; *J. Franklin Inst.* **129** (1890), 300–306; *The Electrical Engineer* **12** (November 11, 1891), 521–530; *J. Amer. Statistical Assn.* **2** (1891), 330–341, **4** (1895), 365; *J. Royal Statistical Soc.* **55** (1892), 326–327; *Allgemeines statistisches Archiv* **2** (1892), 78–126; *J. Soc. Statistique de Paris* **33** (1892), 87–96; *Các Bằng sáng chế Hoa Kỳ số 395781* (1889), *685608* (1901), *777209* (1904). Hollerith và

<!-- [Vol. 3 | Book Page 385 | PDF Page 396] -->
một cựu nhân viên khác của Cục Điều tra Dân số, James Powers, sau đó đã tiến tới thành lập các công ty đối thủ mà về sau lần lượt trở thành một phần của hai tập đoàn IBM và Remington Rand.

Cỗ máy phân loại của Hollerith tất nhiên chính là cơ sở cho các phương pháp sắp xếp theo cơ số hiện đang được sử dụng trong các máy tính số. Bằng sáng chế của ông đề cập rằng các mục số có hai cột cần được sắp xếp "riêng rẽ cho từng cột", nhưng ông không nói rõ nên xét cột hàng đơn vị hay cột hàng chục trước. Bằng sáng chế số 518240 của John K. Gore vào năm 1894, mô tả một cỗ máy thời kỳ đầu khác để phân loại bìa, đã gợi ý bắt đầu từ cột hàng chục. Mẹo không hề hiển nhiên là xử lý cột hàng đơn vị trước có lẽ đã được một nhân viên vận hành máy vô danh nào đó phát hiện ra và truyền lại cho những người khác (xem Mục 5.2.5); nó xuất hiện trong cuốn sổ tay hướng dẫn máy phân loại IBM cổ nhất còn lưu giữ được (1936). Lần đề cập đầu tiên được biết đến của kỹ thuật đi từ phải sang trái này nằm trong một cuốn sách của Robert Feindler, *Das Hollerith-Lochkarten-Verfahren* (Berlin: Reimar Hobbing, 1929), 126–130; nó cũng được nhắc tới vào khoảng cùng thời gian đó trong một bài báo của L. J. Comrie, *Transactions of the Office Machinery Users' Association* (London: 1930), 25–37. Nhân tiện, Comrie chính là người đầu tiên đưa ra nhận xét quan trọng rằng các máy lập bảng có thể được ứng dụng một cách hiệu quả vào các phép tính khoa học, mặc dù ban đầu chúng được thiết kế cho các ứng dụng thống kê và kế toán. Bài báo của ông đặc biệt thú vị vì nó cung cấp một mô tả chi tiết về các thiết bị lập bảng hiện có ở Anh vào năm 1930. Các máy phân loại vào thời điểm đó xử lý từ 360 đến 400 tấm bìa mỗi phút, và có thể được thuê với giá 9 bảng Anh mỗi tháng.

Ý tưởng về phép trộn bắt nguồn từ một cỗ máy xử lý bìa đục lỗ khác, *máy so trộn* (collator), vốn là một phát minh ra đời muộn hơn nhiều (1938). Với hai trạm nạp bìa, nó có thể trộn hai xấp bìa đã sắp xếp thành một chỉ trong một lượt duy nhất; kỹ thuật để thực hiện việc này đã được giải thích rõ ràng trong cuốn sổ tay hướng dẫn máy so trộn IBM đầu tiên (tháng 4 năm 1939). [Xem James W. Bryce, *Bằng sáng chế Hoa Kỳ số 2189024* (1940).]

Sau đó máy tính xuất hiện trên vũ đài, và việc sắp xếp có mối liên hệ mật thiết với sự phát triển này; trên thực tế, có bằng chứng cho thấy một thủ tục sắp xếp chính là chương trình đầu tiên từng được viết cho một máy tính có chương trình lưu trữ (stored program computer). Những nhà thiết kế máy EDVAC đặc biệt quan tâm đến bài toán sắp xếp, bởi vì nó là hiện thân tiêu biểu cho các ứng dụng phi số tiềm năng của máy tính; họ nhận ra rằng một bộ mã lệnh thỏa đáng không chỉ phải có khả năng biểu diễn các chương trình giải phương trình sai phân, mà còn phải có đủ độ linh hoạt để xử lý các khía cạnh "ra quyết định" mang tính tổ hợp của các thuật toán. Do đó, John von Neumann đã soạn thảo các chương trình sắp xếp trộn nội vào năm 1945 nhằm kiểm tra tính đầy đủ của một số mã lệnh mà ông đang đề xuất cho máy tính EDVAC. Sự tồn tại của các cỗ máy phân loại chuyên dụng hiệu quả đã cung cấp một tiêu chuẩn tự nhiên để qua đó có thể đánh giá những ưu điểm của cách tổ chức máy tính do ông đề xuất. Chi tiết về bước phát triển thú vị này đã được mô tả trong một bài báo của D. E. Knuth, *Computing Surveys* **2** (1970), 247–260; xem thêm *Collected Works* **5** của von Neumann (New York: Macmillan, 1963), 196–214, để biết dạng hoàn chỉnh cuối cùng của các chương trình sắp xếp nguyên bản của ông.

Tại Đức, K. Zuse đã độc lập xây dựng một chương trình sắp xếp chèn trực tiếp vào năm 1945, như một trong những ví dụ đơn giản nhất về các phép toán trên danh sách tuyến tính trong

<!-- [Vol. 3 | Book Page 386 | PDF Page 397] -->
ngôn ngữ "Plankalkül" của ông. (Công trình tiên phong này đã không được công bố trong gần 30 năm; xem *Berichte der Gesellschaft für Mathematik und Datenverarbeitung* **63** (Bonn: 1972), phần 4, 84–85.)

Kích thước bộ nhớ trong hạn chế được dự kiến cho các máy tính thời kỳ đầu khiến người ta tự nhiên nghĩ đến sắp xếp ngoại cũng như sắp xếp nội, và một bản "Báo cáo Tiến độ về EDVAC" (Progress Report on the EDVAC) do J. P. Eckert và J. W. Mauchly thuộc Trường Kỹ thuật Điện Moore soạn thảo (ngày 30 tháng 9 năm 1945) đã chỉ ra rằng một máy tính được trang bị thêm các thiết bị dây từ hoặc băng từ có thể mô phỏng hoạt động của thiết bị bìa đục lỗ, đạt được tốc độ sắp xếp nhanh hơn. Báo cáo tiến độ này đã mô tả phép sắp xếp cơ số hai đường cân bằng, và phép trộn hai đường cân bằng (được gọi là "so trộn" — collating), sử dụng bốn ổ dây từ hoặc băng từ, đọc hoặc ghi "ít nhất 5000 xung mỗi giây".

John Mauchly đã thuyết giảng về "Sắp xếp và So trộn" (Sorting and Collating) tại phiên họp chuyên đề về máy tính tổ chức tại Trường Moore vào năm 1946, và tập bài giảng của ông đã tạo nên tài liệu thảo luận được công bố đầu tiên về sắp xếp bằng máy tính [*Theory and Techniques for the Design of Electronic Digital Computers*, biên tập bởi G. W. Patterson, **3** (1946), 22.1–22.20]. Mauchly mở đầu bài trình bày của mình bằng một nhận xét thú vị: "Yêu cầu một cỗ máy duy nhất kết hợp cả khả năng tính toán lẫn khả năng sắp xếp nghe có vẻ giống như đòi một thiết bị duy nhất vừa làm được đồ khui hộp vừa làm được bút máy." Sau đó ông nhận xét rằng những cỗ máy có khả năng thực hiện các thủ tục toán học tinh vi thì cũng phải có khả năng sắp xếp và phân loại dữ liệu, đồng thời ông chỉ ra rằng việc sắp xếp thậm chí còn có thể hữu ích trong mối liên hệ với các phép tính số. Ông đã mô tả phương pháp chèn trực tiếp và chèn nhị phân, nhận xét rằng phương pháp trước sử dụng trung bình khoảng $N^2/4$ phép so sánh, trong khi phương pháp sau không bao giờ cần quá khoảng $N\lg N$ phép so sánh. Tuy nhiên chèn nhị phân đòi hỏi một cấu trúc dữ liệu khá phức tạp, và ông tiếp tục chỉ ra rằng trộn hai đường cũng đạt được số lượng phép so sánh thấp tương tự mà chỉ cần truy cập tuần tự vào các danh sách. Nửa cuối tập bài giảng của ông được dành để thảo luận về các phương pháp sắp xếp cơ số lượt chạy từng phần nhằm mô phỏng việc phân loại bìa theo chữ số trên bốn băng từ, sử dụng ít hơn bốn lượt cho mỗi chữ số (xem Mục 5.4.7).

Ngay sau đó, Eckert và Mauchly đã thành lập một công ty sản xuất một số máy tính điện tử đầu tiên, chiếc BINAC (cho các ứng dụng quân sự) và chiếc UNIVAC (cho các ứng dụng thương mại). Một lần nữa Cục Điều tra Dân số Hoa Kỳ lại đóng một vai trò trong sự phát triển này khi trở thành nơi tiếp nhận chiếc UNIVAC đầu tiên. Vào thời điểm đó, người ta hoàn toàn chưa rõ liệu máy tính có mang lại lợi nhuận kinh tế hay không; máy tính có thể sắp xếp nhanh hơn thiết bị bìa đục lỗ, nhưng chúng đắt đỏ hơn. Do đó, các lập trình viên UNIVAC, dưới sự dẫn dắt của Frances E. Holberton, đã dồn nhiều công sức vào việc thiết kế các thủ tục sắp xếp ngoại tốc độ cao, và những chương trình sơ bộ của họ cũng đã có ảnh hưởng đến thiết kế phần cứng. Theo ước tính của họ, 100 triệu bản ghi dài 10 từ máy có thể được sắp xếp trên UNIVAC trong 9000 giờ, tức 375 ngày.

UNIVAC I, chính thức khánh thành vào tháng 7 năm 1951, có bộ nhớ trong gồm 1000 từ máy dài 12 ký tự (72 bit). Nó được thiết kế để đọc và ghi các khối 60 từ máy trên băng từ với tốc độ 500 từ máy mỗi giây; việc đọc có thể thực hiện theo chiều xuôi hoặc chiều ngược, và có thể vừa đọc, vừa ghi, vừa tính toán đồng thời. Năm 1948, bà Holberton đã nghĩ ra một cách thú vị để thực hiện phép trộn hai đường với

<!-- [Vol. 3 | Book Page 387 | PDF Page 398] -->
sự gối lên nhau hoàn hảo giữa đọc, ghi và tính toán, sử dụng sáu bộ đệm đầu vào: Cho một "bộ đệm hiện hành" và hai "bộ đệm phụ" cho mỗi tệp đầu vào; ta có thể trộn theo cách sao cho bất cứ khi nào đến lúc xuất ra một khối, hai bộ đệm đầu vào hiện hành sẽ chứa tổng cộng đúng một khối các bản ghi chưa được xử lý. Do đó, có đúng một bộ đệm đầu vào bị cạn trong khi mỗi khối đầu ra đang được hình thành, và ta có thể thu xếp để ba trong số bốn bộ đệm phụ luôn đầy ở mọi thời điểm trong khi ta đang đọc dữ liệu vào bộ đệm thứ tư. Phương pháp này nhanh hơn một chút so với phương pháp dự báo của Thuật toán 5.4.6F, bởi vì không cần phải kiểm tra kết quả của một lần đọc đầu vào trước khi khởi phát lần đọc tiếp theo. [Xem "Collation Methods for the UNIVAC System," (Eckert-Mauchly Computer Corp., 1950), 2 tập.]

Đỉnh cao của công trình này là một chương trình sinh thủ tục sắp xếp (sort generator program), vốn là phần mềm lớn đầu tiên từng được phát triển cho lập trình tự động. Người dùng sẽ chỉ định kích thước bản ghi, vị trí của tối đa năm khóa trong các trường con của mỗi bản ghi, và các khóa cầm canh đánh dấu cuối tệp; sau đó chương trình sinh sắp xếp sẽ tạo ra một chương trình sắp xếp có bản quyền dành cho các tệp một cuộn băng. Lượt đầu tiên của chương trình này là một phép sắp xếp nội cho các khối 60 từ máy bằng phương pháp đếm so sánh (Thuật toán 5.2C); tiếp theo là một số lượt trộn hai đường cân bằng, đọc ngược và tránh khóa liên động băng từ (tape interlock) như đã mô tả ở trên. [Xem "Master Generating Routine for 2-way Sorting" (Eckert-Mauchly Division of Remington Rand, 1952); bản thảo đầu tiên của báo cáo này có tựa đề "Master Prefabrication Routine for 2-way Collation." Xem thêm F. E. Holberton, *Symposium on Automatic Programming* (Office of Naval Research, 1954), 34–39.]

Đến năm 1952, nhiều cách tiếp cận cho sắp xếp nội đã trở nên quen thuộc trong giới lập trình truyền miệng, nhưng lý thuyết được phát triển thì còn tương đối ít ỏi. Daniel Goldenberg ["Time analyses of various methods of sorting data," Digital Computer Laboratory memo M-1680 (Mass. Inst. of Tech., 17 October 1952)] đã viết mã cho năm phương pháp khác nhau trên máy tính Whirlwind, và thực hiện các phân tích trường hợp tốt nhất và xấu nhất cho từng chương trình. Khi sắp xếp một trăm từ máy 15 bit theo một khóa 8 bit, ông thấy rằng phương pháp nhanh nhất là sử dụng một bảng 256 từ máy, lưu mỗi bản ghi vào một vị trí duy nhất tương ứng với khóa của nó, rồi sau đó nén bảng lại. Nhưng kỹ thuật này có một nhược điểm hiển nhiên là nó sẽ làm mất một bản ghi bất cứ khi nào có một bản ghi theo sau mang cùng khóa. Bốn phương pháp còn lại mà ông phân tích được xếp hạng như sau: Trộn hai đường trực tiếp đánh bại sắp xếp cơ số 2, vốn đánh bại chọn trực tiếp, vốn đánh bại sắp xếp nổi bọt.

Các kết quả của Goldenberg đã được mở rộng bởi Harold H. Seward trong luận văn Thạc sĩ năm 1954 của ông ["Information sorting in the application of electronic digital computers to business operations," Digital Computer Lab. report R-232 (Mass. Inst. of Tech., 24 May 1954; 60 trang)]. Seward đã giới thiệu các ý tưởng về đếm phân phối và chọn thay thế; ông chứng minh rằng mạch đầu tiên trong một hoán vị ngẫu nhiên có độ dài trung bình là $e - 1$; đồng thời ông đã phân tích cả sắp xếp ngoại lẫn sắp xếp nội, trên nhiều loại bộ nhớ khối khác nhau cũng như trên băng từ.

Một luận án thậm chí còn đáng chú ý hơn — thực tế là một luận án Tiến sĩ — đã được viết bởi Howard B. Demuth vào năm 1956 ["Electronic Data Sorting" (Stanford University, October 1956), 92 trang; *IEEE Trans.* **C-34** (1985), 296–310]. Công trình này đã góp phần

<!-- [Vol. 3 | Book Page 388 | PDF Page 399] -->
đặt nền móng cho lý thuyết độ phức tạp tính toán. Nó xem xét ba mô hình trừu tượng của bài toán sắp xếp, sử dụng các bộ nhớ vòng (cyclic), tuyến tính (linear) và truy cập ngẫu nhiên (random-access); đồng thời các phương pháp tối ưu hoặc gần tối ưu đã được phát triển cho từng mô hình. (Xem bài tập 5.3.4–68.) Mặc dù không có hệ quả thực tiễn nào nảy sinh ngay lập tức từ luận án của Demuth, nó đã xác lập những ý tưởng quan trọng về cách gắn kết lý thuyết với thực hành.

Như vậy, lịch sử của bài toán sắp xếp đã gắn liền mật thiết với nhiều "cột mốc đầu tiên" trong ngành máy tính: những cỗ máy xử lý dữ liệu đầu tiên, những chương trình lưu trữ đầu tiên, những phần mềm đầu tiên, những phương pháp đệm đầu tiên, và những công trình đầu tiên về phân tích thuật toán và độ phức tạp tính toán.

Không một tài liệu liên quan đến máy tính nào được đề cập từ đầu đến giờ thực sự xuất hiện trên các "ấn phẩm công khai"; trên thực tế, phần lớn lịch sử buổi đầu của ngành máy tính nằm trong các báo cáo tương đối khó tiếp cận, bởi vì vào thời điểm đó có khá ít người làm việc với máy tính. Các tài liệu về sắp xếp cuối cùng cũng được in ấn rộng rãi vào giai đoạn 1955–1956, dưới dạng ba bài báo tổng quan lớn.

Bài báo đầu tiên do J. C. Hosken chuẩn bị [*Proc. Eastern Joint Computer Conference* **8** (1955), 39–55]. Ông mở đầu bằng một nhận xét sắc sảo: "Để giảm chi phí trên mỗi đơn vị sản phẩm đầu ra, người ta thường tăng quy mô hoạt động của mình lên. Nhưng dưới những điều kiện đó, chi phí đơn vị của việc sắp xếp thay vì giảm xuống lại tăng lên." Hosken đã khảo sát toàn bộ các thiết bị chuyên dụng đang được bán trên thị trường lúc bấy giờ, cũng như các phương pháp sắp xếp trên máy tính. Danh mục tài liệu tham khảo gồm 54 mục của ông chủ yếu dựa trên các tập tài liệu quảng cáo của các nhà sản xuất.

Bài báo toàn diện "Sorting on Electronic Computer Systems" của E. H. Friend [*JACM* **3** (1956), 134–168] là một cột mốc lớn trong sự phát triển của lĩnh vực sắp xếp. Mặc dù vô số kỹ thuật đã được phát triển kể từ năm 1956, bài báo này vẫn còn giữ được tính thời sự đáng kinh ngạc ở nhiều khía cạnh. Friend đã đưa ra những mô tả cẩn thận cho khá nhiều thuật toán sắp xếp nội và sắp xếp ngoại, đồng thời ông đặc biệt chú ý đến các kỹ thuật đệm và các đặc trưng của ổ băng từ. Ông đã giới thiệu một số phương pháp mới (ví dụ: chọn bằng cây, sắp xếp lưỡng đầu xà, và dự báo), cũng như phát triển một số tính chất toán học của các phương pháp cũ hơn.

Bài tổng quan thứ ba về sắp xếp xuất hiện vào khoảng thời gian này do D. W. Davies soạn thảo [*Proc. Inst. Elect. Engineers* **103B**, Supplement 1 (1956), 87–93]. Trong những năm tiếp theo, một số bài tổng quan đáng chú ý khác đã được công bố bởi D. A. Bell [*Comp. J.* **1** (1958), 71–77]; A. S. Douglas [*Comp. J.* **2** (1959), 1–9]; D. D. McCracken, H. Weiss, và T. Lee [*Programming Business Computers* (New York: Wiley, 1959), Chương 15, trang 298–332]; I. Flores [*JACM* **8** (1961), 41–80]; K. E. Iverson [*A Programming Language* (New York: Wiley, 1962), Chương 6, 176–245]; C. C. Gotlieb [*CACM* **6** (1963), 194–201]; T. N. Hibbard [*CACM* **6** (1963), 206–213]; M. A. Goetz [*Digital Computer User's Handbook*, biên tập bởi M. Klerer và G. A. Korn (New York: McGraw–Hill, 1967), Chương 1.10, trang 1.292–1.320]. Một hội nghị chuyên đề về sắp xếp đã được ACM tài trợ vào tháng 11 năm 1962; hầu hết các bài báo trình bày tại hội nghị đó đã được đăng trong số tháng 5 năm 1963 của tạp chí *CACM*, và chúng tạo nên một bức tranh đại diện tiêu biểu cho trình độ công nghệ vào thời điểm đó. Bài khảo sát của C. C. Gotlieb về các chương trình sinh sắp xếp đương thời,

<!-- [Vol. 3 | Book Page 389 | PDF Page 400] -->
bài khảo sát của T. N. Hibbard về sắp xếp nội dùng bộ nhớ tối thiểu, và nghiên cứu khám phá buổi đầu của G. U. Hubbard về sắp xếp tệp trên đĩa từ là những bài báo đặc biệt đáng chú ý trong tuyển tập này.

Các phương pháp sắp xếp mới liên tục được khám phá trong suốt giai đoạn này: Tính toán địa chỉ (1956), chèn trộn (1959), đổi chỗ cơ số (1959), trộn thác nước (1959), shellsort (1959), trộn đa pha (1960), chèn cây (1960), sắp xếp dao động (1962), quicksort của Hoare (1962), heapsort của Williams (1964), đổi chỗ trộn của Batcher (1964). Lịch sử của từng thuật toán riêng lẻ đã được lần theo dấu vết trong chính mục tương ứng mô tả phương pháp đó của chương này. Cuối những năm 1960 đã chứng kiến một sự phát triển chuyên sâu của lý thuyết tương ứng.

Một thư mục tài liệu đầy đủ gồm tất cả các bài báo về sắp xếp được tác giả xem xét khi chương này được viết lần đầu tiên, biên soạn với sự giúp đỡ của R. L. Rivest, đã xuất hiện trên *Computing Reviews* **13** (1972), 283–289.

**Những bước phát triển về sau.** Hàng tá thuật toán sắp xếp đã được phát minh kể từ năm 1970, mặc dù hầu hết chúng đều là các biến thể dựa trên những chủ đề trước đó. *Quicksort đa khóa* (Multikey quicksort), được thảo luận trong lời giải của bài tập 5.2.2–30, là một ví dụ xuất sắc cho những phương pháp mới hơn như vậy.

Một xu hướng khác, cho đến nay chủ yếu mang ý nghĩa lý thuyết, là nghiên cứu các sơ đồ sắp xếp có tính *thích nghi* (adaptive), theo nghĩa là chúng được đảm bảo chạy nhanh hơn khi dữ liệu đầu vào đã gần như có thứ tự theo các tiêu chí khác nhau. Xem, ví dụ, H. Mannila, *IEEE Transactions* **C-34** (1985), 318–325; V. Estivill-Castro và D. Wood, *Computing Surveys* **24** (1992), 441–476; C. Levcopoulos và O. Petersson, *Journal of Algorithms* **14** (1993), 395–413; A. Moffat, G. Eddy, và O. Petersson, *Software Practice & Experience* **26** (1996), 781–797.

Những thay đổi trong phần cứng máy tính đã thúc đẩy nhiều nghiên cứu thú vị về hiệu quả của các thuật toán sắp xếp khi các tiêu chí chi phí thay đổi; xem, chẳng hạn, phần thảo luận về bộ nhớ ảo trong bài tập 5.4.9–20. Ảnh hưởng của bộ nhớ đệm phần cứng (hardware caches) lên sắp xếp nội đã được nghiên cứu bởi A. LaMarca và R. E. Ladner, *SODA* **8** (1997), 370–379. Một trong những kết luận của họ là bước Q9 của Thuật toán 5.2.2Q là một ý tưởng tồi trên các cỗ máy hiện đại (mặc dù nó hoạt động rất tốt trên các máy tính truyền thống như `MIX`): Thay vì kết thúc quicksort bằng một lượt sắp xếp chèn trực tiếp, giờ đây tốt hơn hết là nên sắp xếp các tệp con ngắn sớm hơn, khi các khóa của chúng vẫn còn đang nằm trong bộ nhớ đệm (cache).

Đâu là trình độ tiên tiến nhất hiện nay trong việc sắp xếp những lượng dữ liệu khổng lồ? Một bài kiểm tra chuẩn (benchmark) phổ biến kể từ năm 1985 là tác vụ sắp xếp một triệu bản ghi dài 100 ký tự có khóa dài 10 ký tự ngẫu nhiên đều. Dữ liệu đầu vào và đầu ra được giả định là nằm trên đĩa từ, và mục tiêu là cực tiểu hóa tổng thời gian trôi qua trên thực tế (elapsed time), bao gồm cả thời gian cần thiết để khởi chạy chương trình. R. C. Agarwal [*SIGMOD Record* **25**, 2 (June 1996), 240–246] đã sử dụng một máy tính để bàn RISC, chiếc IBM RS/6000 model 39H, để cài đặt thuật toán sắp xếp theo cơ số với các tệp được phân dải (striped) trên 8 ổ đĩa, và ông đã hoàn thành tác vụ này trong 5.1 giây. Thao tác vào/ra là nút cổ chai chính; thật vậy, bộ vi xử lý chỉ cần 0.6 giây để điều khiển việc sắp xếp thực sự! Thời gian thậm chí còn nhanh hơn nữa đã đạt được khi có sẵn nhiều bộ vi xử lý:

<!-- [Vol. 3 | Book Page 390 | PDF Page 401] -->
Một mạng gồm 32 máy trạm UltraSPARC I, mỗi máy có hai ổ đĩa trong, có thể sắp xếp một triệu bản ghi trong 2.41 giây bằng một phương pháp lai có tên là NOW-Sort [A. C. Arpaci-Dusseau, R. H. Arpaci-Dusseau, D. E. Culler, J. M. Hellerstein, và D. A. Patterson, *SIGMOD Record* **26**, 2 (June 1997), 243–254].

Những bước tiến như vậy đồng nghĩa với việc bài kiểm tra chuẩn một triệu bản ghi giờ đây chủ yếu đã trở thành một bài kiểm tra về thời gian khởi động và tắt chương trình; cần có những tập dữ liệu lớn hơn để đưa ra các kết quả có ý nghĩa hơn. Chẳng hạn, kỷ lục thế giới hiện tại cho *sắp xếp một terabyte* — $10^{10}$ bản ghi mỗi bản ghi 100 ký tự — là 2.5 giờ, đạt được vào tháng 9 năm 1997 trên một hệ thống Silicon Graphics Origin2000 với 32 bộ vi xử lý, 8 gigabyte bộ nhớ trong, và 559 ổ đĩa mỗi ổ 4 gigabyte. Kỷ lục này được thiết lập bởi một phần mềm sắp xếp thương mại có tên là Nsort™, do C. Nyberg, C. Koester và J. Gray phát triển bằng những phương pháp hiện vẫn chưa được công bố.

Có lẽ ngay cả bài kiểm tra chuẩn một terabyte rồi cũng sẽ bị coi là quá nhỏ vào một ngày nào đó. Ứng cử viên sáng giá nhất hiện nay cho một bài kiểm tra chuẩn sẽ trường tồn mãi mãi là *MinuteSort*: Có thể sắp xếp được bao nhiêu bản ghi 100 ký tự trong vòng 60 giây? Khi cuốn sách này được đưa đi in, kỷ lục gia hiện tại của tác vụ này là NOW-Sort; 95 máy trạm chỉ cần 59.21 giây để đưa 90.25 triệu bản ghi vào đúng thứ tự, vào ngày 30 tháng 3 năm 1997. Nhưng các phương pháp ngày nay vẫn chưa chạm tới bất kỳ giới hạn cơ bản thực sự nào về tốc độ.

Tóm lại, bài toán sắp xếp hiệu quả ngày nay vẫn giữ nguyên sức hấp dẫn kỳ diệu như thuở ban đầu.

## BÀI TẬP

**1.** [*05*] Hãy tóm tắt nội dung của chương này bằng cách phát biểu một mệnh đề tổng quát hóa của Định lý 5.4.6A.

**2.** [*20*] Dựa trên thông tin trong Bảng 1, đâu là phương pháp sắp xếp danh sách tốt nhất cho các khóa sáu chữ số để sử dụng trên máy tính `MIX`?

**3.** [*37*] (*Sắp xếp ổn định trong bộ nhớ tối thiểu.*) Một thuật toán sắp xếp được gọi là đòi hỏi *bộ nhớ tối thiểu* (minimum storage) nếu nó chỉ sử dụng $O((\log N)^2)$ bit không gian bộ nhớ cho các biến của mình ngoài không gian cần thiết để lưu trữ $N$ bản ghi. Thuật toán phải có tính tổng quát theo nghĩa nó hoạt động đúng với mọi $N$, chứ không chỉ cho một giá trị $N$ cụ thể nào đó, với giả định rằng một lượng bộ nhớ truy cập ngẫu nhiên đủ lớn đã được cấp sẵn bất cứ khi nào thuật toán thực sự được gọi để sắp xếp.

Nhiều phương pháp sắp xếp mà chúng ta đã nghiên cứu vi phạm yêu cầu bộ nhớ tối thiểu này; cụ thể, việc sử dụng $N$ trường nối kết bị nghiêm cấm. Quicksort (Thuật toán 5.2.2Q) thỏa mãn yêu cầu bộ nhớ tối thiểu, nhưng thời gian chạy trường hợp xấu nhất của nó tỷ lệ thuận với $N^2$. Heapsort (Thuật toán 5.2.3H) là thuật toán $O(N \log N)$ duy nhất mà chúng ta đã học sử dụng bộ nhớ tối thiểu, mặc dù một thuật toán như vậy khác có thể được xây dựng bằng cách dùng ý tưởng của bài tập 5.2.4–18.

Thuật toán tổng quát nhanh nhất mà chúng ta đã xem xét có khả năng sắp xếp các khóa một cách *ổn định* là sắp xếp trộn danh sách (Thuật toán 5.2.4L), nhưng nó không sử dụng bộ nhớ tối thiểu. Trên thực tế, các thuật toán sắp xếp ổn định dùng bộ nhớ tối thiểu duy nhất mà ta đã thấy đều là các phương pháp $\Omega(N^2)$ (chèn trực tiếp, sắp xếp nổi bọt, và một biến thể của chọn trực tiếp).

Hãy thiết kế một thuật toán sắp xếp ổn định dùng bộ nhớ tối thiểu mà chỉ cần $O(N(\log N)^2)$ đơn vị thời gian trong trường hợp xấu nhất. [*Gợi ý:* Có thể thực hiện phép trộn ổn định dùng bộ nhớ tối thiểu trong $O(N \log N)$ đơn vị thời gian.]

<!-- [Vol. 3 | Book Page 391 | PDF Page 402] -->
**► 4.** [*28*] Một thuật toán sắp xếp được gọi là *tằn tiện* (parsimonious) nếu nó đưa ra các quyết định hoàn toàn bằng cách so sánh các khóa, và không bao giờ thực hiện một phép so sánh mà kết quả của nó có thể được dự đoán từ kết quả của các phép so sánh trước đó. Những phương pháp nào được liệt kê trong Bảng 1 là tằn tiện?

**5.** [*46*] Việc sắp xếp dữ liệu không ngẫu nhiên có nhiều khóa bằng nhau khó hơn rất nhiều so với việc sắp xếp dữ liệu ngẫu nhiên đều. Hãy nghĩ ra một bài kiểm tra chuẩn cho việc sắp xếp thỏa mãn: (i) thú vị ở hiện tại và nhiều khả năng vẫn sẽ thú vị sau 100 năm nữa; (ii) không sử dụng các khóa ngẫu nhiên đều; và (iii) không sử dụng các tập dữ liệu thay đổi theo thời gian.

> *Tôi sẽ hoàn thành mục đích của mình nếu tôi đã phân loại và sắp đặt theo một trật tự hợp lý tinh hoa của khối lượng tài liệu đồ sộ vốn đã được sản sinh ra về chủ đề sắp xếp trong suốt vài năm qua.*
> — J. C. HOSKEN (1955)
