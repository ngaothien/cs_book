<!-- [Vol. 3 | Book Page 559 | PDF Page 570] -->
<a id="page-559"></a>

# 6.5. TRUY XUẤT TRÊN CÁC KHÓA PHỤ

CHÚNG TA ĐÃ HOÀN TẤT việc nghiên cứu về tìm kiếm *các khóa chính* (primary keys), cụ thể là các khóa xác định duy nhất một bản ghi trong một tệp. Nhưng đôi khi cần phải tiến hành tìm kiếm dựa trên giá trị của các trường khác trong các bản ghi bên cạnh khóa chính; những trường khác này thường được gọi là *các khóa phụ* (secondary keys) hoặc *các thuộc tính* (attributes) của bản ghi. Ví dụ, trong một tệp ghi danh chứa thông tin về các sinh viên tại một trường đại học, người ta có thể muốn tìm tất cả các sinh viên năm thứ hai đến từ bang Ohio mà không học chuyên ngành toán hoặc thống kê; hoặc tìm tất cả các nữ học viên cao học độc thân nói tiếng Pháp; v.v.

Nói chung, chúng ta giả sử rằng mỗi bản ghi chứa một vài thuộc tính, và chúng ta muốn tìm tất cả các bản ghi có những giá trị nhất định ở những thuộc tính nhất định. Việc đặc tả các bản ghi mong muốn được gọi là một *truy vấn* (query). Các truy vấn thường được giới hạn ở tối đa ba loại sau đây:
- a) Một *truy vấn đơn giản* (simple query) đưa ra một giá trị cụ thể của một thuộc tính cụ thể; ví dụ, `MAJOR = MATHEMATICS`, hoặc `RESIDENCE.STATE = OHIO`.
- b) Một *truy vấn miền* (range query) đưa ra một miền giá trị cụ thể cho một thuộc tính cụ thể; ví dụ, `COST < $18.00`, hoặc `21 < AGE <= 23`.
- c) Một *truy vấn Boole* (Boolean query) bao gồm các loại trên được kết hợp bằng các phép toán `AND`, `OR`, `NOT`; ví dụ,
  ```text
  (CLASS = SOPHOMORE) AND (RESIDENCE.STATE = OHIO)
    AND NOT ((MAJOR = MATHEMATICS) OR (MAJOR = STATISTICS))
  ```

Bài toán tìm ra các kỹ thuật tìm kiếm hiệu quả cho ba loại truy vấn này vốn đã khá khó, và do đó các truy vấn thuộc những loại phức tạp hơn thường không được xem xét. Ví dụ, một công ty đường sắt có thể có một tệp cung cấp trạng thái hiện tại của tất cả các toa xe chở hàng của mình; một truy vấn như "tìm tất cả các toa xe đông lạnh đang rỗng trong phạm vi 500 dặm tính từ Seattle" sẽ không được cho phép một cách tường minh, trừ phi "khoảng cách từ Seattle" là một thuộc tính được lưu trữ bên trong mỗi bản ghi thay vì là một hàm phức tạp phải được suy ra từ các thuộc tính khác. Và việc sử dụng các lượng từ logic, ngoài `AND`, `OR`, và `NOT`, sẽ đưa thêm vào những sự phức tạp mới, chỉ bị giới hạn bởi trí tưởng tượng của người đặt truy vấn; chẳng hạn, với một tệp thống kê bóng chày, chúng ta có thể hỏi về chuỗi trận ghi điểm liên tiếp dài nhất trong các trận đấu ban đêm. Những ví dụ này tuy phức tạp, nhưng chúng vẫn có thể được xử lý bằng cách duyệt một lượt qua một tệp được sắp xếp phù hợp. Các truy vấn khác thậm chí còn khó hơn — ví dụ, tìm tất cả các cặp bản ghi có cùng giá trị trên năm thuộc tính trở lên (mà không chỉ định trước những thuộc tính nào phải khớp nhau). Những truy vấn như vậy có thể được xem là các tác vụ lập trình tổng quát nằm ngoài phạm vi của cuộc thảo luận này, mặc dù chúng thường có thể được chia nhỏ thành các bài toán con thuộc loại được xem xét ở đây.

Trước khi bắt đầu nghiên cứu các kỹ thuật khác nhau cho việc truy xuất khóa phụ, điều quan trọng là phải đặt chủ đề này vào một bối cảnh kinh tế thích hợp. Mặc dù có một số lượng khổng lồ các ứng dụng khớp với khuôn khổ chung của ba loại truy vấn được phác thảo ở trên, nhưng không có nhiều ứng dụng trong số đó thực sự phù hợp với những kỹ thuật tinh vi mà chúng ta sẽ nghiên cứu, và một số trong chúng thậm chí làm

<!-- [Vol. 3 | Book Page 560 | PDF Page 571] -->
<a id="page-560"></a>
bằng tay còn tốt hơn làm bằng máy! Con người leo lên đỉnh Everest "bởi vì nó ở đó" và bởi vì các công cụ đã được phát triển giúp cho việc leo núi trở nên khả thi; tương tự, khi đứng trước một núi dữ liệu, người ta thường bị cám dỗ sử dụng máy tính để tìm câu trả lời cho những truy vấn khó nhất mà họ có thể mơ tới, trong một môi trường thời gian thực trực tuyến, mà không cân đối chi phí một cách thỏa đáng. Các phép tính mong muốn đều khả thi, nhưng chúng không phải là lựa chọn đúng đắn cho ứng dụng của tất cả mọi người.

Ví dụ, hãy xét cách tiếp cận đơn giản sau đây đối với việc truy xuất khóa phụ: Sau khi *gom lô* (batching) một số lượng truy vấn, chúng ta có thể thực hiện một tìm kiếm tuần tự xuyên suốt toàn bộ tệp, truy xuất tất cả các bản ghi có liên quan. ("Gom lô" có nghĩa là chúng ta tích lũy một số lượng truy vấn trước khi làm bất cứ điều gì với chúng.) Phương pháp này khá thỏa đáng nếu tệp không quá lớn và nếu các truy vấn không cần phải được xử lý ngay lập tức. Nó có thể được sử dụng ngay cả với các tệp băng từ, và nó chỉ chiếm dụng máy tính vào những khoảng thời gian rảnh rỗi, nên nó sẽ có xu hướng rất tiết kiệm xét về chi phí thiết bị. Hơn nữa, nó thậm chí còn xử lý được các truy vấn tính toán thuộc kiểu "khoảng cách tới Seattle" đã thảo luận ở trên.

Một cách đơn giản khác để tạo điều kiện thuận lợi cho việc truy xuất khóa phụ là để *con người* làm một phần công việc, bằng cách cung cấp cho họ các bản chỉ mục in sẵn phù hợp cho thông tin đó. Phương pháp này thường là cách tiến hành hợp lý và kinh tế nhất (tất nhiên là với điều kiện giấy cũ được tái chế mỗi khi một bản chỉ mục mới được in ra), đặc biệt là bởi vì con người có xu hướng nhận ra những quy luật thú vị khi họ có quyền tiếp cận thuận tiện tới những khối dữ liệu lớn.

Các ứng dụng không được xử lý thỏa đáng bởi những lược đồ đơn giản nêu trên đều liên quan đến các tệp rất lớn mà đối với chúng việc phản hồi nhanh chóng cho các truy vấn là điều quan trọng. Chẳng hạn, một tình huống như vậy sẽ xảy ra nếu tệp liên tục bị truy vấn bởi một số người dùng đồng thời, hoặc nếu các truy vấn được sinh ra bởi máy móc thay vì con người. Mục tiêu của chúng ta trong mục này sẽ là xem xét mức độ tốt nhất mà ta có thể thực hiện truy xuất khóa phụ bằng các máy tính thông thường, dưới những giả định khác nhau về cấu trúc tệp. May mắn thay, các phương pháp mà chúng ta sẽ thảo luận đang ngày càng trở nên khả thi hơn trong thực tế, khi chi phí tính toán tiếp tục giảm xuống một cách ngoạn mục.

Rất nhiều ý tưởng hay đã được phát triển để giải quyết bài toán này, nhưng (như độc giả hẳn đã đoán được từ tất cả những nhận xét rào đón ở trên) các thuật toán ở đây hoàn toàn không thể tốt bằng những thuật toán sẵn có cho việc truy xuất khóa chính. Do sự đa dạng phong phú của các tệp và các ứng dụng, chúng ta sẽ không thể đưa ra một cuộc thảo luận đầy đủ về tất cả các khả năng đã được xem xét, hay phân tích hành vi của từng thuật toán trong các môi trường điển hình. Phần còn lại của mục này trình bày các cách tiếp cận cơ bản đã được đề xuất, và dành cho trí tưởng tượng của độc giả việc quyết định xem sự kết hợp các kỹ thuật nào là thích hợp nhất trong từng trường hợp cụ thể.

**Tệp nghịch đảo (Inverted files).** Lớp kỹ thuật quan trọng đầu tiên cho việc truy xuất khóa phụ dựa trên ý tưởng về một *tệp nghịch đảo*. Điều này không có nghĩa là tệp bị lộn ngược từ trên xuống dưới; nó có nghĩa là vai trò của các bản ghi và các thuộc tính được đảo ngược lại. Thay vì liệt kê các thuộc tính của một bản ghi cho trước, chúng ta liệt kê các bản ghi có một thuộc tính cho trước.

<!-- [Vol. 3 | Book Page 561 | PDF Page 572] -->
<a id="page-561"></a>
Chúng ta bắt gặp các tệp nghịch đảo (dưới những tên gọi khác) khá thường xuyên trong cuộc sống hàng ngày. Ví dụ, tệp nghịch đảo tương ứng với một cuốn từ điển Nga–Anh là một cuốn từ điển Anh–Nga. Tệp nghịch đảo tương ứng với cuốn sách này là bảng tra cứu (index) xuất hiện ở cuối sách. Các kế toán viên theo truyền thống sử dụng "ghi sổ kép" (double-entry bookkeeping), trong đó mọi giao dịch đều được ghi vào cả tài khoản tiền mặt lẫn tài khoản khách hàng, sao cho cả vị thế tiền mặt hiện tại lẫn công nợ khách hàng hiện tại đều dễ dàng truy cập được.

Nói chung, một tệp nghịch đảo thường không đứng một mình; nó được sử dụng cùng với tệp gốc chưa nghịch đảo. Nó cung cấp thông tin trùng lặp, dư thừa nhằm tăng tốc việc truy xuất khóa phụ. Các thành phần của một tệp nghịch đảo được gọi là *các danh sách nghịch đảo* (inverted lists), cụ thể là các danh sách gồm tất cả các bản ghi có một giá trị cho trước của một thuộc tính nào đó.

Giống như mọi danh sách, các danh sách nghịch đảo có thể được biểu diễn theo nhiều cách bên trong máy tính, và các phương thức biểu diễn khác nhau sẽ thích hợp vào những thời điểm khác nhau. Một số trường khóa phụ chỉ có hai giá trị (ví dụ, "`SEX`"), và các danh sách nghịch đảo tương ứng khá dài; nhưng các trường khác lại thường có rất nhiều giá trị với ít sự trùng lặp (ví dụ, "`PHONENUMBER`").

Hãy tưởng tượng rằng chúng ta muốn lưu trữ thông tin trong một cuốn danh bạ điện thoại sao cho tất cả các mục đều có thể được truy xuất trên cơ sở hoặc tên, hoặc số điện thoại, hoặc địa chỉ cư trú. Một giải pháp đơn giản là tạo ra ba tệp riêng biệt, được định hướng để truy xuất trên từng loại khóa. Một ý tưởng khác là kết hợp các tệp lại, chẳng hạn bằng cách tạo ba bảng băm đóng vai trò là các đầu danh sách cho phương pháp nối dây chuyền. Trong lược đồ sau, mỗi bản ghi của tệp sẽ là một phần tử của ba danh sách, và do đó nó sẽ chứa ba trường liên kết; đây là cái gọi là phương pháp *đa danh sách* (multilist) được minh họa trong Hình 13 của Mục 2.2.6 và được thảo luận thêm ở bên dưới. Khả năng thứ ba là kết hợp cả ba tệp thành một siêu tệp duy nhất, tương tự như các tủ phiếu thư mục trong thư viện nơi phiếu tác giả, phiếu nhan đề, và phiếu chủ đề đều được xếp chung theo thứ tự bảng chữ cái.

Việc xem xét định dạng được sử dụng trong bảng tra cứu của cuốn sách này dẫn đến những ý tưởng xa hơn về biểu diễn danh sách nghịch đảo. Đối với các trường khóa phụ mà trong đó thường có khoảng năm mục cho mỗi giá trị thuộc tính, chúng ta có thể đơn giản tạo một danh sách tuần tự ngắn gồm các vị trí bản ghi (tương tự như số trang trong bảng tra cứu của sách), theo sau giá trị khóa. Nếu các bản ghi có liên quan có xu hướng tụm lại liên tiếp nhau, một mã đặc tả khoảng (ví dụ, các trang 559–582) sẽ rất hữu ích. Nếu các bản ghi trong tệp có xu hướng được cấp phát lại thường xuyên, có thể sẽ tốt hơn nếu sử dụng các khóa chính thay vì các vị trí bản ghi trong các tệp nghịch đảo, để không cần phải thực hiện việc cập nhật khi các vị trí thay đổi; ví dụ, các tham chiếu tới các đoạn Kinh Thánh luôn được đưa ra theo chương và câu, và bảng tra cứu của một số cuốn sách được dựa trên số thứ tự đoạn văn thay vì số trang.

Không có ý tưởng nào trong số này là đặc biệt thích hợp cho trường hợp của một thuộc tính hai giá trị như "`SEX`". Trong trường hợp như vậy, tất nhiên chỉ cần một danh sách nghịch đảo, vì những người không phải nam sẽ là nữ và ngược lại. Nếu mỗi giá trị liên quan đến khoảng một nửa số phần tử của tệp, danh sách nghịch đảo sẽ dài một cách kinh khủng, nhưng chúng ta có thể giải quyết bài toán này khá đẹp trên một máy tính nhị phân bằng cách sử dụng biểu diễn xâu bit (bit string), với mỗi bit chỉ định giá trị của một bản ghi cụ thể. Như vậy

<!-- [Vol. 3 | Book Page 562 | PDF Page 573] -->
<a id="page-562"></a>
xâu bit `01001011101...` có thể có nghĩa là bản ghi đầu tiên trong tệp chỉ một người nam, bản ghi thứ hai chỉ một người nữ, hai bản ghi tiếp theo chỉ người nam, v.v.

Những phương pháp như vậy là đủ để xử lý các truy vấn đơn giản về các giá trị thuộc tính cụ thể. Một sự mở rộng nhỏ giúp có thể xử lý được các truy vấn miền, ngoại trừ việc một lược đồ tìm kiếm dựa trên so sánh (Mục 6.2) phải được sử dụng thay cho việc băm.

Đối với các truy vấn Boole như "`(MAJOR = MATHEMATICS) AND (RESIDENCE.STATE = OHIO)`", chúng ta cần lấy giao của hai danh sách nghịch đảo. Việc này có thể được thực hiện theo một vài cách; ví dụ, nếu cả hai danh sách đều được sắp thứ tự, một lượt duyệt qua mỗi danh sách sẽ lọc ra tất cả các mục chung. Một cách khác, chúng ta có thể chọn danh sách *ngắn nhất* và tra cứu từng bản ghi của nó, kiểm tra các thuộc tính còn lại; nhưng phương pháp này chỉ hoạt động cho các phép `AND`, chứ không hoạt động cho các phép `OR`, và nó không hấp dẫn trên các tệp ngoài bởi vì nó đòi hỏi nhiều lần truy cập tới các bản ghi sẽ không thỏa mãn truy vấn.

Những cân nhắc tương tự chỉ ra rằng một tổ chức đa danh sách như đã mô tả ở trên là không hiệu quả đối với các truy vấn Boole trên một tệp ngoài, vì nó kéo theo nhiều lần truy cập không cần thiết. Ví dụ, hãy tưởng tượng điều gì sẽ xảy ra nếu bảng tra cứu của cuốn sách này được tổ chức theo kiểu đa danh sách: Mỗi mục của bảng tra cứu sẽ chỉ tham chiếu tới trang cuối cùng mà chủ đề cụ thể của nó được nhắc tới; sau đó trên mỗi trang sẽ có một tham chiếu tiếp theo, cho mỗi chủ đề trên trang đó, trỏ tới lần xuất hiện trước đó của chủ đề ấy. Để tìm tất cả các trang có liên quan đến "`[Phân tích thuật toán] và [(Sắp xếp ngoài) hoặc (Tìm kiếm ngoài)]`", chúng ta sẽ cần phải lật rất nhiều trang sách. Mặt khác, cùng truy vấn đó có thể được giải quyết bằng cách chỉ nhìn vào hai trang của bảng tra cứu thực tế đúng như nó đang được trình bày, thực hiện các phép toán đơn giản trên các danh sách nghịch đảo để tìm ra tập con nhỏ các trang thỏa mãn truy vấn.

Khi một danh sách nghịch đảo được biểu diễn dưới dạng một xâu bit, các tổ hợp Boole của những truy vấn đơn giản tất nhiên được thực hiện một cách dễ dàng, bởi vì máy tính có thể thao tác trên các xâu bit với tốc độ tương đối cao. Đối với các truy vấn hỗn hợp trong đó một số thuộc tính được biểu diễn dưới dạng các danh sách tuần tự gồm các số hiệu bản ghi trong khi các thuộc tính khác được biểu diễn dưới dạng các xâu bit, không khó để chuyển đổi các danh sách tuần tự thành các xâu bit, sau đó thực hiện các phép toán Boole trên những xâu bit này.

Một ví dụ định lượng về một ứng dụng giả định có thể sẽ hữu ích tại thời điểm này. Giả sử rằng chúng ta có 1,000,000 bản ghi, mỗi bản ghi gồm 40 ký tự, và tệp của chúng ta được lưu trữ trên các đĩa `MIXTEC`, như được mô tả trong Mục 5.4.9. Do đó, bản thân tệp lấp đầy hai ổ đĩa, và các danh sách nghịch đảo có lẽ sẽ lấp đầy một vài ổ đĩa nữa. Mỗi rãnh từ (track) chứa 5000 ký tự = 30,000 bit, vì vậy một danh sách nghịch đảo cho một thuộc tính cụ thể sẽ chiếm nhiều nhất là 34 rãnh từ. (Số lượng rãnh từ cực đại này xảy ra khi biểu diễn xâu bit là biểu diễn ngắn nhất có thể.) Giả sử rằng chúng ta có một truy vấn khá phức tạp đề cập đến một tổ hợp Boole của 10 danh sách nghịch đảo; trong trường hợp xấu nhất chúng ta sẽ phải đọc 340 rãnh từ thông tin từ tệp nghịch đảo, với tổng thời gian đọc là $340 \times 25\text{ ms} = 8.5\text{ giây}$. Độ trễ quay đĩa (latency delay) trung bình sẽ bằng khoảng một nửa thời gian đọc, nhưng bằng cách lập trình cẩn thận chúng ta có thể loại bỏ được độ trễ này. Bằng cách lưu trữ rãnh từ đầu tiên của mỗi danh sách xâu bit trong một trụ từ (cylinder), và rãnh từ thứ hai của mỗi danh sách trong trụ từ tiếp theo, v.v., phần lớn thời gian tìm rãnh (seek time) sẽ được loại bỏ, vì vậy chúng ta có thể ước lượng thời gian tìm rãnh cực đại vào khoảng $34 \times 26\text{ ms} \approx 0.9\text{ giây}$ (hoặc gấp đôi con số này nếu có liên quan đến hai ổ

<!-- [Vol. 3 | Book Page 563 | PDF Page 574] -->
<a id="page-563"></a>
đĩa độc lập). Cuối cùng, nếu có $q$ bản ghi thỏa mãn truy vấn, chúng ta sẽ cần thêm khoảng $q \times \bigl(60\text{ ms (tìm rãnh)} + 12.5\text{ ms (trễ quay)} + 0.2\text{ ms (đọc)}\bigr)$ thời gian để nạp từng bản ghi phục vụ cho việc xử lý tiếp theo. Như vậy một ước lượng lạc quan cho tổng thời gian kỳ vọng để xử lý truy vấn khá phức tạp này là vào khoảng $(10 + .073q)$ giây. Con số này có thể được đặt đối lập với khoảng 210 giây để đọc xuyên suốt toàn bộ tệp ở tốc độ tối đa dưới cùng các giả định mà không sử dụng bất kỳ danh sách nghịch đảo nào.

Ví dụ này cho thấy việc tối ưu hóa không gian có liên hệ mật thiết với việc tối ưu hóa thời gian trong bộ nhớ đĩa; thời gian để xử lý các danh sách nghịch đảo xấp xỉ bằng thời gian cần thiết để tìm rãnh và đọc chúng.

Cuộc thảo luận ở trên ít nhiều đã giả sử rằng tệp không phình to ra hay co nhỏ lại trong khi chúng ta truy vấn nó; chúng ta nên làm gì nếu cần phải cập nhật thường xuyên? Trong nhiều ứng dụng, chỉ cần gom lô một số lượng yêu cầu cập nhật, và xử lý chúng vào những lúc nhàn rỗi khi không có truy vấn nào cần được trả lời là đủ. Một cách khác, nếu việc cập nhật tệp có độ ưu tiên cao, phương pháp $B$-cây (Mục 6.2.4) sẽ rất hấp dẫn. Toàn bộ tập hợp các danh sách nghịch đảo có thể được tạo thành một $B$-cây khổng lồ duy nhất, với các quy ước đặc biệt cho các nút lá sao cho các nút nhánh chứa các giá trị khóa trong khi các nút lá chứa cả các khóa lẫn các danh sách con trỏ tới các bản ghi. Việc cập nhật tệp cũng có thể được xử lý bằng những phương pháp khác mà chúng ta sẽ thảo luận ở bên dưới.

**Dữ liệu hình học.** Rất nhiều ứng dụng làm việc với các điểm, các đường thẳng, và các hình khối trong không gian từ hai chiều trở lên. Một trong những cách tiếp cận đầu tiên đối với các truy vấn định hướng khoảng cách là "cây bưu điện" (post-office tree) được đề xuất vào năm 1972 bởi Bruce McNutt. Giả sử, chẳng hạn, rằng chúng ta muốn xử lý các truy vấn như "Thành phố nào gần điểm $x$ nhất?", khi biết giá trị của $x$. Mỗi nút trong cây của McNutt tương ứng với một thành phố $y$ và một "bán kính kiểm tra" $r$; cây con bên trái của nút này tương ứng với tất cả các thành phố $z$ được đưa vào phần này của cây về sau sao cho khoảng cách từ $y$ đến $z$ là $\le r + \delta$, và cây con bên phải tương tự dành cho các khoảng cách $\ge r - \delta$. Ở đây $\delta$ là một dung sai cho trước; các thành phố nằm cách $y$ trong khoảng từ $r - \delta$ đến $r + \delta$ phải được đưa vào *cả hai* cây con. Việc tìm kiếm trong một cây như vậy giúp có thể định vị tất cả các thành phố nằm trong phạm vi khoảng cách $\delta$ tính từ một điểm cho trước. (Xem Hình 45.)

![Fig. 45. The top levels of an example "post-office tree."](../../assets/vol3/fig_06_45_post_office_tree.png)

**Hình 45.** Các mức trên cùng của một "cây bưu điện" ví dụ. Để tìm tất cả các thành phố ở gần một điểm cho trước $x$, hãy bắt đầu tại gốc: Nếu $x$ nằm trong phạm vi 1800 dặm tính từ Las Vegas, đi sang trái, ngược lại đi sang phải; sau đó lặp lại quá trình cho đến khi gặp một nút đầu cuối. Phương pháp xây dựng cây đảm bảo rằng tất cả các thành phố nằm trong phạm vi 20 dặm tính từ $x$ sẽ được bắt gặp trong quá trình tìm kiếm này.

<!-- [Vol. 3 | Book Page 564 | PDF Page 575] -->
<a id="page-564"></a>
Một vài thử nghiệm dựa trên ý tưởng này đã được tiến hành bởi McNutt và Edward Pring, sử dụng 231 thành phố đông dân nhất ở lục địa Hoa Kỳ theo thứ tự ngẫu nhiên làm cơ sở dữ liệu ví dụ. Họ để các bán kính kiểm tra co nhỏ lại một cách đều đặn, thay thế $r$ bằng $0.67r$ khi đi sang trái, và bằng $0.57r$ khi đi sang phải, ngoại trừ việc $r$ được giữ nguyên không đổi khi đi theo nhánh phải thứ hai trong hai nhánh phải liên tiếp. Kết quả là cần 610 nút trong cây ứng với $\delta = 20$ dặm, và cần 1600 nút ứng với $\delta = 35$ dặm. Các mức trên cùng trong cây nhỏ hơn của họ được hiển thị ở Hình 45. (Ở các mức còn lại của cây này, Orlando FL xuất hiện bên dưới cả Jacksonville lẫn Miami. Một số thành phố xuất hiện khá thường xuyên; ví dụ, có tới 17 nút là dành cho Brockton MA!)

Sự phình to nhanh chóng của tệp khi $\delta$ tăng cho thấy rằng các cây bưu điện có lẽ có phạm vi ứng dụng hạn chế. Chúng ta có thể làm tốt hơn bằng cách làm việc trực tiếp với *các tọa độ* của mỗi điểm, coi các tọa độ như những thuộc tính hoặc các khóa phụ; khi đó chúng ta có thể thực hiện các truy vấn Boole dựa trên các miền giá trị của khóa. Ví dụ, giả sử rằng các bản ghi của tệp chỉ các thành phố ở Bắc Mỹ, và truy vấn yêu cầu tìm tất cả các thành phố có

$$(21.49^\circ \le \texttt{LATITUDE} \le 37.41^\circ) \quad\texttt{AND}\quad (70.34^\circ \le \texttt{LONGITUDE} \le 75.72^\circ).$$

Việc tham chiếu tới một tấm bản đồ sẽ chỉ ra rằng có nhiều thành phố thỏa mãn miền vĩ độ (`LATITUDE`) này, và nhiều thành phố thỏa mãn miền kinh độ (`LONGITUDE`), nhưng hầu như chẳng có thành phố nào nằm trong cả hai miền. Một cách tiếp cận đối với những *truy vấn miền trực giao* (orthogonal range queries) như vậy là phân hoạch tập hợp tất cả các giá trị `LATITUDE` và `LONGITUDE` có thể có một cách khá thô, chỉ với một vài lớp cho mỗi thuộc tính (ví dụ, bằng cách cắt cụt xuống bội số thấp hơn tiếp theo của $5^\circ$), sau đó có một danh sách nghịch đảo cho mỗi lớp kết hợp (`LATITUDE`, `LONGITUDE`). Điều này giống như việc có các bản đồ với một trang cho mỗi vùng địa phương. Khi sử dụng các khoảng $5^\circ$, truy vấn ở trên sẽ tham chiếu tới tám trang, cụ thể là $(20^\circ, 70^\circ)$, $(25^\circ, 70^\circ)$, $\dots$, $(35^\circ, 75^\circ)$. Truy vấn miền cần được xử lý cho từng trang trong số các trang này, hoặc bằng cách đi tới một phân hoạch mịn hơn bên trong trang đó hoặc bằng cách tham chiếu trực tiếp tới chính các bản ghi, tùy thuộc vào số lượng bản ghi tương ứng với trang đó. Theo một nghĩa nào đó, đây là một cấu trúc cây với sự phân nhánh hai chiều tại mỗi nút trong.

Một sự phát triển chi tiết đáng kể của cách tiếp cận này, được gọi là một *tệp lưới* (grid file), đã được phát triển bởi J. Nievergelt, H. Hinterberger, và K. C. Sevcik [*ACM Trans. Database Systems* **9** (1984), 38–71]. Nếu mỗi điểm $x$ có $k$ tọa độ $(x_1, \dots, x_k)$, họ chia các giá trị tọa độ thứ $i$ thành các miền

$$-\infty = g_{i0} < g_{i1} < \cdots < g_{ir_i} = +\infty \tag{1}$$

và định vị $x$ bằng cách xác định các chỉ số $(j_1, \dots, j_k)$ sao cho

$$0 \le j_i < r_i, \qquad g_{ij_i} \le x_i < g_{i(j_i+1)} \qquad \text{với } 1 \le i \le k. \tag{2}$$

Tất cả các điểm có một giá trị cho trước của $(j_1, \dots, j_k)$ được gọi là *các ô* (cells). Các bản ghi cho các điểm trong cùng một ô được lưu trữ trong cùng một thùng (bucket) ở bộ nhớ ngoài. Các thùng cũng được phép chứa các điểm từ một vài ô kề nhau, miễn là mỗi thùng tương ứng với một miền hình hộp chữ nhật $k$ chiều hay "siêu ô" (supercell). Nhiều chiến lược khác nhau để cập nhật các giá trị biên của lưới $g_{ij}$ và để tách hoặc gộp các thùng là hoàn toàn khả thi; xem, chẳng hạn, K. Hinrichs, *BIT* **25**

<!-- [Vol. 3 | Book Page 565 | PDF Page 576] -->
<a id="page-565"></a>
(1985), 569–592. Các đặc tính của tệp lưới với dữ liệu ngẫu nhiên đã được phân tích bởi M. Regnier, *BIT* **25** (1985), 335–357; P. Flajolet và C. Puech, *JACM* **33** (1986), 371–407, §4.2.

Một cách đơn giản hơn để giải quyết các truy vấn miền trực giao đã được giới thiệu bởi J. L. Bentley và R. A. Finkel, sử dụng các cấu trúc gọi là *cây tứ phân* (quadtrees) [*Acta Informatica* **4** (1974), 1–9]. Trong trường hợp hai chiều của cách xây dựng này, mỗi nút của một cây như vậy biểu diễn một hình chữ nhật và đồng thời chứa một trong các điểm nằm trong hình chữ nhật đó; có bốn cây con, tương ứng với bốn góc phần tư của hình chữ nhật ban đầu tính tương đối theo tọa độ của điểm đã cho. Tương tự, trong không gian ba chiều có sự phân nhánh tám hướng, và các cây đôi khi được gọi là *cây bát phân* (octrees). Một cây tứ phân $k$ chiều có sự phân nhánh $2^k$ hướng.

Việc phân tích toán học cho các cây tứ phân ngẫu nhiên khá khó, nhưng vào năm 1988 dạng tiệm cận của thời gian chèn kỳ vọng cho nút thứ $N$ trong một cây tứ phân $k$ chiều ngẫu nhiên đã được xác định là

$$\frac{2}{k} \ln N + O(1), \tag{3}$$

bởi hai nhóm các nhà nghiên cứu làm việc độc lập: Xem L. Devroye và L. Laforest, *SICOMP* **19** (1990), 821–832; P. Flajolet, G. Gonnet, C. Puech, và J. M. Robson, *Algorithmica* **10** (1993), 473–500. Lưu ý rằng khi $k = 1$, kết quả này thống nhất với công thức nổi tiếng cho việc chèn vào một cây tìm kiếm nhị phân, Công thức 6.2.2–(5). Công trình tiếp theo của P. Flajolet, G. Labelle, L. Laforest, và B. Salvy trên thực tế đã chỉ ra rằng độ dài đường đi trong trung bình có thể được biểu diễn dưới dạng thanh lịch đáng ngạc nhiên là

$$\sum_{l \ge 2} \binom{N}{l} (-1)^l \prod_{j=3}^l \left(1 - \frac{2^k}{j^k}\right), \tag{4}$$

và nhờ đó các phân tích sâu hơn về cây tứ phân ngẫu nhiên đã trở nên khả thi với sự trợ giúp của các hàm siêu bội [xem *Random Structures and Algorithms* **7** (1995), 117–144].

Bentley tiếp tục đơn giản hóa biểu diễn cây tứ phân hơn nữa bằng cách giới thiệu "các cây $k$-d" ($k$-d trees), vốn chỉ có sự phân nhánh hai hướng tại mỗi nút [*CACM* **18** (1975), 509–517; *IEEE Transactions* **SE-5** (1979), 333–340]. Một cây 1-d chỉ là một cây tìm kiếm nhị phân thông thường, như trong Mục 6.2.2; một cây 2-d cũng tương tự, nhưng các nút ở các mức chẵn so sánh tọa độ $x$ và các nút ở các mức lẻ so sánh tọa độ $y$ khi phân nhánh. Tổng quát, một cây $k$-d có các nút với $k$ tọa độ, và việc phân nhánh ở mỗi mức chỉ dựa trên một trong các tọa độ đó; ví dụ, chúng ta có thể phân nhánh trên tọa độ số $(k \bmod l) + 1$ ở mức $l$. Một quy tắc phân định hòa dựa trên số thứ tự của bản ghi hoặc vị trí trong bộ nhớ có thể được sử dụng để đảm bảo rằng không có hai bản ghi nào trùng nhau ở bất kỳ vị trí tọa độ nào. Các cây $k$-d được phát triển ngẫu nhiên hóa ra có cùng độ dài đường đi trung bình và phân phối hình dạng giống hệt như các cây tìm kiếm nhị phân thông thường, bởi vì những giả định làm nền tảng cho sự phát triển của chúng là giống hệt như trong trường hợp một chiều (xem bài tập 6.2.2–6).

<!-- [Vol. 3 | Book Page 566 | PDF Page 577] -->
<a id="page-566"></a>
Nếu tệp không thay đổi động, chúng ta có thể cân bằng bất kỳ cây $k$-d $N$ nút nào sao cho chiều cao của nó là $\approx \lg N$, bằng cách chọn một giá trị trung vị để phân nhánh tại mỗi nút. Khi đó chúng ta có thể chắc chắn rằng một vài loại truy vấn cơ bản sẽ được xử lý một cách hiệu quả. Ví dụ, Bentley đã chứng minh rằng chúng ta có thể nhận diện tất cả các bản ghi có $t$ tọa độ được chỉ định trong $O(N^{1-t/k})$ bước. Chúng ta cũng có thể tìm tất cả các bản ghi nằm trong một miền hình hộp chữ nhật cho trước trong nhiều nhất là $O(t N^{1-1/k} + q)$ bước, nếu $t$ tọa độ bị giới hạn trong các miền con và có tổng cộng $q$ bản ghi như vậy [D. T. Lee và C. K. Wong, *Acta Informatica* **23** (1977), 23–29]. Thực tế, nếu miền đã cho gần như có dạng hình lập phương và $q$ nhỏ, đồng thời nếu tọa độ được chọn để phân nhánh tại mỗi nút có độ trải rộng các giá trị thuộc tính lớn nhất, Friedman, Bentley, và Finkel [*ACM Trans. Math. Software* **3** (1977), 209–226] đã chỉ ra rằng thời gian trung bình cho một truy vấn miền như vậy sẽ chỉ là $O(\log N + q)$. Cùng công thức đó áp dụng được khi tìm kiếm trong các cây $k$-d như vậy để tìm láng giềng gần nhất của một điểm cho trước trong không gian $k$ chiều.

Khi các cây $k$-d là ngẫu nhiên thay vì cân bằng hoàn hảo, thời gian chạy trung bình cho các phép khớp bộ phận của $t$ tọa độ được chỉ định tăng lên đôi chút thành $\Theta(N^{1-t/k+f(t/k)})$; ở đây hàm $f$ được định nghĩa ẩn bởi phương trình

$$\bigl(f(x) + 3 - x\bigr)^x \bigl(f(x) + 2 - x\bigr)^{1-x} = 2, \tag{5}$$

và nó khá nhỏ: Ta có

$$0 \le f(x) < 0.06329\,33881\,23738\,85718\,14011\,27797\,33590\,58170-, \tag{6}$$

và giá trị cực đại xảy ra khi $x$ ở gần $0.585$. [Xem P. Flajolet và C. Puech, *JACM* **33** (1986), 371–407, §3.]

Do sức hấp dẫn thẩm mỹ và tầm quan trọng to lớn của các thuật toán hình học, đã có một sự phát triển khổng lồ về các kỹ thuật giải những bài toán tìm kiếm nhiều chiều và các câu hỏi liên quan thuộc nhiều loại khác nhau. Thực vậy, một phân ngành mới của toán học và khoa học máy tính gọi là Hình học Tính toán (Computational Geometry) đã phát triển nhanh chóng kể từ những năm 1970. Cuốn *Handbook of Discrete and Computational Geometry*, biên tập bởi J. E. Goodman và J. O'Rourke (Boca Raton, Florida: CRC Press, 1997), là một tài liệu tham khảo xuất sắc về trình độ tiên tiến nhất trong lĩnh vực đó tính đến năm 1997.

Một khảo sát toàn diện về các cấu trúc dữ liệu và thuật toán cho các trường hợp đặc biệt quan trọng của các đối tượng hai và ba chiều đã được biên soạn bởi Hanan Samet trong một cặp sách bổ trợ nhau, *The Design and Analysis of Spatial Data Structures* và *Applications of Spatial Data Structures* (Addison–Wesley, 1990). Samet chỉ ra rằng các cây tứ phân ban đầu của Bentley và Finkel giờ đây được gọi chính xác hơn là "cây tứ phân điểm" (point quadtrees); bản thân tên gọi "cây tứ phân" đã trở thành một thuật ngữ chung cho bất kỳ sự phân rã phân cấp nào của dữ liệu hình học.

**Các thuộc tính ghép.** Người ta có thể kết hợp hai hay nhiều thuộc tính thành một siêu thuộc tính duy nhất. Ví dụ, một "thuộc tính `(CLASS, MAJOR)`" có thể được tạo ra bằng cách kết hợp hai trường `CLASS` và `MAJOR` của một tệp ghi danh đại học. Bằng cách này, các truy vấn thường có thể được thỏa mãn bằng cách lấy hợp của các danh sách ngắn, rời nhau thay vì lấy giao của các danh sách dài hơn.

<!-- [Vol. 3 | Book Page 567 | PDF Page 578] -->
<a id="page-567"></a>
Ý tưởng kết hợp thuộc tính đã được phát triển xa hơn bởi V. Y. Lum [*CACM* **13** (1970), 660–665], người đã đề xuất việc sắp thứ tự các danh sách nghịch đảo của những thuộc tính kết hợp theo thứ tự từ điển từ trái sang phải, và tạo ra nhiều bản sao, với các thuộc tính riêng lẻ được hoán vị theo một cách khéo léo. Ví dụ, giả sử rằng chúng ta có ba thuộc tính `A`, `B`, và `C`; chúng ta có thể tạo thành ba thuộc tính ghép

$$\texttt{(A, B, C)}, \qquad \texttt{(B, C, A)}, \qquad \texttt{(C, A, B)} \tag{7}$$

và xây dựng các danh sách nghịch đảo có thứ tự cho từng thuộc tính ghép này. (Như vậy trong danh sách đầu tiên, các bản ghi xuất hiện theo thứ tự giá trị `A` của chúng, với tất cả các bản ghi có cùng giá trị `A` được xếp theo thứ tự của `B` và sau đó là của `C`.) Cách tổ chức này giúp có thể thỏa mãn các truy vấn dựa trên bất kỳ sự kết hợp nào của ba thuộc tính; ví dụ, tất cả các bản ghi có các giá trị được chỉ định cho `A` và `C` sẽ xuất hiện liên tiếp nhau trong danh sách thứ ba.

Tương tự, từ bốn thuộc tính `A`, `B`, `C`, `D`, chúng ta có thể tạo thành sáu thuộc tính kết hợp

$$\texttt{(A, B, C, D)},\ \texttt{(B, C, D, A)},\ \texttt{(B, D, A, C)},\ \texttt{(C, A, D, B)},\ \texttt{(C, D, A, B)},\ \texttt{(D, A, B, C)}, \tag{8}$$

vốn đủ để trả lời mọi sự kết hợp của các truy vấn đơn giản liên quan đến các giá trị đồng thời của một, hai, ba, hoặc bốn thuộc tính. Có một thủ tục tổng quát để xây dựng $\binom{n}{k}$ thuộc tính kết hợp từ $n$ thuộc tính, trong đó $k \le \frac{1}{2}n$, sao cho tất cả các bản ghi có các tổ hợp được chỉ định của nhiều nhất $k$ hoặc ít nhất $n - k$ giá trị thuộc tính sẽ xuất hiện liên tiếp nhau trong một trong các danh sách thuộc tính kết hợp (xem bài tập 1). Một cách khác, chúng ta có thể xoay xở với ít tổ hợp hơn khi một số thuộc tính có số lượng giá trị hạn chế. Ví dụ, nếu `D` chỉ đơn giản là một thuộc tính hai giá trị, thì ba tổ hợp

$$\texttt{(D, A, B, C)}, \qquad \texttt{(D, B, C, A)}, \qquad \texttt{(D, C, A, B)} \tag{9}$$

thu được bằng cách đặt `D` vào phía trước của (7) sẽ tốt gần bằng (8) với độ dư thừa chỉ bằng một nửa, vì các truy vấn không phụ thuộc vào `D` có thể được xử lý bằng cách chỉ nhìn vào hai vị trí trong một trong các danh sách.

**Các thuộc tính nhị phân.** Thật bổ ích khi xem xét trường hợp đặc biệt trong đó tất cả các thuộc tính đều có hai giá trị. Theo một nghĩa nào đó, đây là *mặt đối lập* của việc kết hợp các thuộc tính, vì chúng ta có thể biểu diễn bất kỳ giá trị nào dưới dạng một số nhị phân và coi các bit riêng lẻ của số đó như những thuộc tính tách biệt. Bảng 1 hiển thị một tệp điển hình liên quan đến các thuộc tính "có–không"; trong trường hợp này các bản ghi đại diện cho các công thức làm bánh quy được chọn lọc, và các thuộc tính chỉ định những nguyên liệu nào được sử dụng. Ví dụ, bánh Almond Lace Wafers được làm từ bơ (butter), bột mì (flour), sữa (milk), các loại hạt (nuts), và đường cát (granulated sugar). Nếu chúng ta coi Bảng 1 như một ma trận gồm các số 0 và 1, thì chuyển vị của ma trận này chính là tệp nghịch đảo, ở dạng xâu bit.

Cột bên phải của Bảng 1 được sử dụng để chỉ các nguyên liệu đặc biệt chỉ xuất hiện hiếm hoi. Những nguyên liệu này có thể được mã hóa theo một cách hiệu quả hơn là dành trọn cả một cột cho mỗi loại; và cột "Bột bắp" (Cornstarch) cũng có thể được xử lý tương tự. Một cách đối ngẫu, chúng ta có thể tìm một cách hiệu quả hơn để mã hóa cột "Bột mì" (Flour), vì bột mì xuất hiện trong mọi loại bánh ngoại trừ bánh Meringues. Tuy nhiên, hiện tại chúng ta hãy tạm gác những cân nhắc này sang một bên và đơn giản là bỏ qua cột "Nguyên liệu đặc biệt" (Special ingredients).

<!-- [Vol. 3 | Book Page 568 | PDF Page 579] -->
<a id="page-568"></a>
**Bảng 1**
MỘT TỆP VỚI CÁC THUỘC TÍNH NHỊ PHÂN

| Recipe | Allspice | Anise seed | Baking powder | Baking soda | Butter | Cardamom | Chocolate | Cinnamon | Cloves | Coconut | Coffee | Cornstarch | Dates | Egg whites | Egg yolk | Flour | Ginger | Lemon juice | Lemon peel | Milk | Molasses | Nutmeg | Nuts | Oatmeal | Raisins | Salt | Sugar, brown | Sugar, granulated | Sugar, powdered | Vanilla extract | Special ingredients |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Almond Lace Wafers | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Applesauce-Spice Squares | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | Applesauce |
| Banana-Oatmeal Cookies | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | Bananas |
| Chocolate Chip Cookies | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Coconut Macaroons | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Cream-Cheese Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | Cream cheese |
| Delicious Prune Bars | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | Oranges, prunes |
| Double-Chocolate Drops | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | — |
| Dream Bars | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | — |
| Filled Turnovers | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Finska Kakor | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | Almond extract |
| Glazed Gingersnaps | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | Vinegar |
| Hermits | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | Apricots |
| Jewel Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | Currant jelly |
| Jumbles | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | Salad oil |
| Kris Kringles | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Lebkuchen Rounds | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | Honey |
| Meringues | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | Candied cherries |
| Moravian Spice Cookies | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | — |
| Oatmeal-Date Bars | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | — |
| Old-Fashioned Sugar Cookies | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | Sour cream |
| Peanut-Butter Pinwheels | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | Peanut butter |
| Petticoat Tails | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | — |
| Pfeffernuesse | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | Citron, mace, pepper |
| Scotch Oatmeal Shortbread | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Shortbread Stars | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Springerle | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | — |
| Spritz Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Swedish Kringler | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Swiss-Cinnamon Crisps | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | — |
| Toffee Bars | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | — |
| Vanilla-Nut Icebox Cookies | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |

Tài liệu tham khảo: *McCall's Cook Book* (New York: Random House, 1963), Chương 9.

<!-- [Vol. 3 | Book Page 569 | PDF Page 580] -->
<a id="page-569"></a>
Hãy định nghĩa một *truy vấn cơ bản* (basic query) trong một tệp thuộc tính nhị phân là một yêu cầu tìm tất cả các bản ghi có các bit `0` ở những cột nhất định, các bit `1` ở những cột khác, và các giá trị tùy ý ở những cột còn lại. Sử dụng ký hiệu "`*`" để đại diện cho một giá trị tùy ý, chúng ta có thể biểu diễn bất kỳ truy vấn cơ bản nào dưới dạng một dãy các ký hiệu `0`, `1`, và `*`. Ví dụ, hãy xét một người đàn ông đang có hứng ăn bánh quy dừa (coconut), nhưng anh ta bị dị ứng với sô-cô-la (chocolate), ghét hạt hồi (anise), và đã hết sạch tinh chất va-ni (vanilla extract); anh ta có thể lập truy vấn

$$\texttt{* 0 * * * * 0 * * 1 * * * * * * * * * * * * * * * * * * * 0.} \tag{10}$$

Bảng 1 lúc này cho biết bánh Delicious Prune Bars chính là thứ anh ta cần.

Trước khi xem xét bài toán tổng quát về việc tổ chức một tệp cho các truy vấn cơ bản, điều quan trọng là phải nhìn vào trường hợp đặc biệt khi không có bit `0` nào được chỉ định, mà chỉ có các bit `1` và `*`. Đây có thể được gọi là một *truy vấn bao gồm* (inclusive query), bởi vì nó yêu cầu tìm tất cả các bản ghi bao gồm một tập hợp thuộc tính nhất định, nếu chúng ta giả sử rằng các bit `1` biểu thị các thuộc tính có mặt và các bit `0` biểu thị các thuộc tính vắng mặt. Ví dụ, các công thức trong Bảng 1 cần cả bột nở (baking powder) lẫn muối nở (baking soda) là Glazed Gingersnaps và Old-Fashioned Sugar Cookies.

Trong một số ứng dụng, chỉ cần đáp ứng trường hợp đặc biệt của các truy vấn bao gồm là đủ. Chẳng hạn, điều này xảy ra trong trường hợp của nhiều hệ thống lưu trữ phiếu thủ công, chẳng hạn như "phiếu khía cạnh" (edge-notched cards) hoặc "phiếu đặc trưng" (feature cards). Một hệ thống phiếu khía cạnh tương ứng với Bảng 1 sẽ có một tấm phiếu cho mỗi công thức làm bánh, với các lỗ được bấm khía ra cho từng nguyên liệu (xem Hình 46). Để xử lý một truy vấn bao gồm, tệp phiếu được xếp thành một xấp gọn gàng và các cây kim đan được xiên qua từng vị trí cột tương ứng với một thuộc tính cần được bao gồm. Sau khi nhấc các cây kim lên, tất cả các phiếu có những thuộc tính thích hợp sẽ rơi xuống.

![Fig. 46. An edge-notched card.](../../assets/vol3/fig_06_46_edge_notched_card.png)

**Hình 46.** Một tấm phiếu khía cạnh.

Một hệ thống phiếu đặc trưng hoạt động trên tệp nghịch đảo theo một cách tương tự. Trong trường hợp này có một tấm phiếu cho mỗi thuộc tính, và các lỗ được đục tại những vị trí được chỉ định trên bề mặt tấm phiếu cho mọi bản ghi sở hữu thuộc tính đó. Do đó, một tấm phiếu 80 cột thông thường có thể được sử dụng để cho biết những bản ghi nào trong số $12 \times 80 = 960$

<!-- [Vol. 3 | Book Page 570 | PDF Page 581] -->
<a id="page-570"></a>
bản ghi có một thuộc tính cho trước. Để xử lý một truy vấn bao gồm, các tấm phiếu đặc trưng cho những thuộc tính được chỉ định sẽ được chọn ra và áp chồng lên nhau; khi đó ánh sáng sẽ chiếu xuyên qua tất cả các vị trí tương ứng với những bản ghi mong muốn. Thao tác này tương tự như việc xử lý các truy vấn Boole bằng cách lấy giao các xâu bit nghịch đảo như đã giải thích ở trên.

**Bảng 2**
MỘT VÍ DỤ VỀ MÃ HÓA CHỒNG CHẬP

| Flavoring | Code | Flavoring | Code |
|---|---|---|---|
| **Mã cho từng hương liệu riêng lẻ** | | | |
| Almond extract | `0100000001` | Dates | `1000000100` |
| Allspice | `0000100001` | Ginger | `0000110000` |
| Anise seed | `0000011000` | Honey | `0000000011` |
| Applesauce | `0010010000` | Lemon juice | `1000100000` |
| Apricots | `1000010000` | Lemon peel | `0011000000` |
| Bananas | `0000100010` | Mace | `0000010100` |
| Candied cherries | `0000101000` | Molasses | `1001000000` |
| Cardamom | `1000000001` | Nutmeg | `0000010010` |
| Chocolate | `0010001000` | Nuts | `0000100100` |
| Cinnamon | `1000000010` | Oranges | `0100000100` |
| Citron | `0100000010` | Peanut butter | `0000000101` |
| Cloves | `0001100000` | Pepper | `0010000100` |
| Coconut | `0001010000` | Prunes | `0010000010` |
| Coffee | `0001000100` | Raisins | `0101000000` |
| Currant jelly | `0010000001` | Vanilla extract | `0000001001` |

| Recipe | Superimposed code | Recipe | Superimposed code |
|---|---|---|---|
| **Các mã chồng chập** | | | |
| Almond Lace Wafers | `0000100100` | Lebkuchen Rounds | `1011110111` |
| Applesauce-Spice Squares | `1111111111` | Meringues | `1000101100` |
| Banana-Oatmeal Cookies | `1000111111` | Moravian Spice Cookies | `1001110011` |
| Chocolate Chip Cookies | `0010101101` | Oatmeal-Date Bars | `1000100100` |
| Coconut Macaroons | `0001111101` | Old-Fashioned Sugar Cookies | `0000011011` |
| Cream-Cheese Cookies | `0010001001` | Peanut-Butter Pinwheels | `0010001101` |
| Delicious Prune Bars | `0111110110` | Petticoat Tails | `0000001001` |
| Double-Chocolate Drops | `0010101100` | Pfeffernuesse | `1111111111` |
| Dream Bars | `0001111101` | Scotch Oatmeal Shortbread | `0000001001` |
| Filled Turnovers | `1011101101` | Shortbread Stars | `0000000000` |
| Finska Kakor | `0100100101` | Springerle | `0011011000` |
| Glazed Gingersnaps | `1001110010` | Spritz Cookies | `0000001001` |
| Hermits | `1101010110` | Swedish Kringler | `0000000000` |
| Jewel Cookies | `0010101101` | Swiss-Cinnamon Crisps | `1000000010` |
| Jumbles | `1000001011` | Toffee Bars | `0010101101` |
| Kris Kringles | `1011100101` | Vanilla-Nut Icebox Cookies | `0000101101` |

**Mã hóa chồng chập (Superimposed coding).** Lý do khiến các hệ thống phiếu thủ công này được chúng ta đặc biệt quan tâm là người ta đã nghĩ ra những lược đồ tài tình nhằm tiết kiệm không gian trên các tấm phiếu khía cạnh; những nguyên lý tương tự có thể được áp dụng trong việc biểu diễn các tệp máy tính. Mã hóa chồng chập là một kỹ thuật tương tự như băm, và thực tế nó đã được

<!-- [Vol. 3 | Book Page 571 | PDF Page 582] -->
<a id="page-571"></a>
phát minh ra vài năm trước khi bản thân kỹ thuật băm được khám phá. Ý tưởng là ánh xạ các thuộc tính thành các mã $k$-bit ngẫu nhiên trong một trường $n$-bit, và chồng chập (superimpose) các mã cho từng thuộc tính có mặt trong một bản ghi. Một truy vấn bao gồm cho một tập thuộc tính nào đó có thể được chuyển đổi thành một truy vấn bao gồm cho các mã bit chồng chập tương ứng. Một vài bản ghi dư ra có thể thỏa mãn truy vấn này, nhưng số lượng những "quả rơi giả" (false drops) như vậy có thể được kiểm soát về mặt thống kê. [Xem Calvin N. Mooers, *Amer. Chem. Soc. Meeting* **112** (September 1947), 14E–15E; *American Documentation* **2** (1951), 20–32.]

Để lấy một ví dụ về mã hóa chồng chập, hãy xét lại Bảng 1, nhưng chỉ xét các hương liệu (flavorings) thay vì các nguyên liệu cơ bản như bột nở, mỡ trừu, trứng, và bột mì. Bảng 2 cho thấy điều gì xảy ra nếu chúng ta gán các mã 2-bit ngẫu nhiên trong một trường 10-bit cho từng thuộc tính hương liệu và chồng chập mã hóa đó lại. Ví dụ, mục dành cho bánh Chocolate Chip Cookies thu được bằng cách chồng chập các mã cho chocolate, nuts, và vanilla:

$$\texttt{0010001000} \lor \texttt{0000100100} \lor \texttt{0000001001} = \texttt{0010101101}.$$

Sự chồng chập của các mã này cũng tạo ra một số thuộc tính giả mạo, trong trường hợp này là tiêu Jamaica (allspice), anh đào ngào đường (candied cherries), thạch lý chua (currant jelly), bơ đậu phộng (peanut butter), và hạt tiêu (pepper); những thuộc tính này sẽ khiến các quả rơi giả xảy ra trên những truy vấn nhất định (và chúng cũng gợi ý việc sáng tạo ra một công thức làm bánh mới mang tên Bánh Quy Rơi Giả — False Drop Cookies!).

Thực ra mã hóa chồng chập không hoạt động tốt lắm trong Bảng 2, bởi vì bảng đó là một ví dụ nhỏ lại có quá nhiều thuộc tính hiện diện. Trên thực tế, bánh Applesauce-Spice Squares sẽ rơi ra đối với *mọi* truy vấn, vì nó thu được bằng cách chồng chập bảy mã phủ kín cả mười vị trí; và bánh Pfeffernuesse thậm chí còn tệ hơn, thu được bằng cách chồng chập mười hai mã. Mặt khác, Bảng 2 hoạt động tốt một cách đáng ngạc nhiên ở một số khía cạnh; ví dụ, nếu chúng ta thử truy vấn "Vanilla extract", chỉ có bản ghi cho bánh Pfeffernuesse là xuất hiện như một quả rơi giả.

Một ví dụ thích hợp hơn của mã hóa chồng chập xảy ra nếu chúng ta có, chẳng hạn, một trường 32-bit và một tập hợp gồm $\binom{32}{3} = 4960$ thuộc tính khác nhau, trong đó mỗi bản ghi được phép sở hữu tối đa sáu thuộc tính và mỗi thuộc tính được mã hóa bằng cách chỉ định 3 trong số 32 bit. Trong tình huống này, nếu chúng ta giả sử rằng mỗi bản ghi có sáu thuộc tính được chọn ngẫu nhiên, xác suất xảy ra một quả rơi giả trong một truy vấn bao gồm

$$\begin{array}{lr}
\text{trên một thuộc tính là} & .07948358\phantom{;} \\
\text{trên hai thuộc tính là} & .00708659\phantom{;} \\
\text{trên ba thuộc tính là} & .00067094; \\
\text{trên bốn thuộc tính là} & .00006786; \\
\text{trên năm thuộc tính là} & .00000728; \\
\text{trên sáu thuộc tính là} & .00000082.
\end{array} \tag{11}$$

Như vậy nếu có $M$ bản ghi không thực sự thỏa mãn một truy vấn hai thuộc tính, sẽ có khoảng $.007M$ bản ghi có mã chồng chập khớp giả mạo với tất cả các bit mã của hai thuộc tính được chỉ định. (Các xác suất này được tính trong bài tập 4.) Tổng số bit cần thiết trong tệp nghịch đảo chỉ bằng 32 lần số lượng bản ghi, tức là chưa đến một nửa số bit cần thiết để chỉ định bản thân các thuộc tính trong tệp gốc.
<!-- [Vol. 3 | Book Page 572 | PDF Page 583] -->
<a id="page-572"></a>
Nếu sử dụng các mã không ngẫu nhiên được chọn lọc cẩn thận, ta có thể tránh hoàn toàn các quả rơi giả trong mã hóa chồng chập, như đã được chứng minh bởi W. H. Kautz và R. C. Singleton, *IEEE Trans.* **IT-10** (1964), 363–377; một trong các cách xây dựng của họ xuất hiện trong bài tập 16.

Malcolm C. Harrison [*CACM* **14** (1971), 777–779] đã nhận xét rằng mã hóa chồng chập có thể được sử dụng để tăng tốc *tìm kiếm văn bản*. Giả sử rằng chúng ta muốn định vị tất cả các lần xuất hiện của một chuỗi ký tự cụ thể trong một khối văn bản dài, mà không cần xây dựng một bảng lớn như trong Thuật toán 6.3P; và giả sử, ví dụ, rằng văn bản được chia thành các dòng riêng lẻ $c_1 c_2 \dots c_{50}$ mỗi dòng gồm 50 ký tự. Harrison đề xuất mã hóa mỗi cặp trong số 49 cặp $c_1 c_2, c_2 c_3, \dots, c_{49} c_{50}$ bằng cách băm mỗi cặp thành một số giữa 0 và 127, chẳng hạn; khi đó "chữ ký" (signature) của dòng $c_1 c_2 \dots c_{50}$ là chuỗi 128 bit $b_0 b_1 \dots b_{127}$, trong đó $b_i = 1$ khi và chỉ khi $h(c_j c_{j+1}) = i$ đối với một $j$ nào đó.

Bây giờ nếu chúng ta muốn tìm kiếm tất cả các lần xuất hiện của từ `NEEDLE` trong một tệp văn bản lớn có tên là `HAYSTACK`, chúng ta chỉ việc tìm tất cả các dòng có chữ ký chứa các bit 1 ở các vị trí $h(\texttt{NE})$, $h(\texttt{EE})$, $h(\texttt{ED})$, $h(\texttt{DL})$, và $h(\texttt{LE})$. Giả sử rằng hàm băm là ngẫu nhiên, xác suất để một dòng ngẫu nhiên chứa tất cả các bit này trong chữ ký của nó chỉ là $0.00341$ (xem bài tập 4); do đó phép giao của năm chuỗi bit danh sách nghịch đảo sẽ nhanh chóng xác định tất cả các dòng chứa `NEEDLE`, cùng với một vài quả rơi giả.

Giả định về tính ngẫu nhiên không thực sự hợp lý trong ứng dụng này, vì văn bản điển hình có quá nhiều sự dư thừa; phân phối của các cặp chữ cái liền kề trong các từ tiếng Anh có độ thiên lệch rất cao. Ví dụ, có lẽ sẽ rất hữu ích nếu loại bỏ tất cả các cặp $c_j c_{j+1}$ có chứa ký tự khoảng trắng, vì khoảng trắng thường phổ biến hơn nhiều so với bất kỳ ký hiệu nào khác.

Một ứng dụng thú vị khác của mã hóa chồng chập cho các bài toán tìm kiếm đã được đề xuất bởi Burton H. Bloom [*CACM* **13** (1970), 422–426]; phương pháp của ông thực chất áp dụng cho truy xuất khóa *chính*, mặc dù việc chúng ta thảo luận nó trong mục này là thích hợp nhất. Hãy tưởng tượng một ứng dụng tìm kiếm với một cơ sở dữ liệu lớn trong đó không cần thực hiện tính toán nào nếu phép tìm kiếm không thành công. Ví dụ, chúng ta có thể muốn kiểm tra xếp hạng tín dụng hoặc số hộ chiếu của ai đó, và nếu không có bản ghi nào của người đó xuất hiện trong tệp thì chúng ta không cần phải điều tra thêm. Tương tự trong một ứng dụng sắp chữ bằng máy tính, chúng ta có thể có một thuật toán đơn giản ngắt âm tiết hầu hết các từ một cách chính xác, nhưng nó lại thất bại trên khoảng 50.000 từ ngoại lệ; nếu chúng ta không tìm thấy từ đó trong tệp ngoại lệ thì chúng ta có thể tự do sử dụng thuật toán đơn giản kia.

Trong những tình huống như vậy, ta có thể duy trì một bảng bit trong bộ nhớ trong sao cho hầu hết các khóa không có trong tệp đều có thể được nhận biết là vắng mặt mà không cần thực hiện *bất kỳ* tham chiếu nào đến bộ nhớ ngoài. Cách làm như sau: Gọi bảng bit nội bộ là $b_0 b_1 \dots b_{M-1}$, trong đó $M$ khá lớn. Với mỗi khóa $K_j$ trong tệp, hãy tính $k$ hàm băm độc lập $h_1(K_j), \dots, h_k(K_j)$, và đặt $k$ bit $b$ tương ứng bằng 1. (Các giá trị $k$ này không nhất thiết phải phân biệt.) Như vậy $b_i = 1$ khi và chỉ khi $h_l(K_j) = i$ đối với một $j$ và $l$ nào đó. Bây giờ để xác định xem một đối số tìm kiếm $K$ có nằm trong tệp ngoài hay không, trước tiên hãy kiểm tra xem $b_{h_l(K)} = 1$ với mọi $1 \le l \le k$ hay không; nếu không, không cần truy cập bộ nhớ ngoài, còn nếu có, một phép tìm kiếm thông thường

<!-- [Vol. 3 | Book Page 573 | PDF Page 584] -->
<a id="page-573"></a>
nhiều khả năng sẽ tìm thấy $K$ nếu $k$ và $M$ đã được chọn hợp lý. Khả năng xảy ra một quả rơi giả khi có $N$ bản ghi trong tệp xấp xỉ bằng $(1 - e^{-kN/M})^k$. Theo một nghĩa nào đó, phương pháp của Bloom coi toàn bộ tệp như một bản ghi duy nhất, với các khóa chính là các thuộc tính hiện diện, và với mã hóa chồng chập trong một trường $M$-bit khổng lồ.

Một biến thể khác nữa của mã hóa chồng chập đã được phát triển bởi Richard A. Gustafson [Luận án Tiến sĩ (Đại học South Carolina, 1969)]. Giả sử rằng chúng ta có $N$ bản ghi và mỗi bản ghi sở hữu sáu thuộc tính được chọn từ một tập hợp gồm 10.000 khả năng. Ví dụ, các bản ghi có thể đại diện cho các bài báo kỹ thuật và các thuộc tính có thể là các từ khóa mô tả bài báo. Gọi $h$ là một hàm băm ánh xạ mỗi thuộc tính thành một số giữa 0 và 15. Nếu một bản ghi có các thuộc tính $a_1, a_2, \dots, a_6$, Gustafson đề xuất ánh xạ bản ghi đó thành số 16-bit $b_0 b_1 \dots b_{15}$, trong đó $b_i = 1$ khi và chỉ khi $h(a_j) = i$ với một $j$ nào đó; và hơn nữa nếu phương pháp này dẫn đến chỉ có $k$ bit trong các $b$ bằng 1, với $k < 6$, thì $6 - k$ bit 1 khác sẽ được bổ sung bằng một phương pháp ngẫu nhiên nào đó (không nhất thiết phụ thuộc vào bản thân bản ghi). Có $\binom{16}{6} = 8008$ mã mười sáu bit trong đó có đúng sáu bit 1 hiện diện, và nếu may mắn thì khoảng $N/8008$ bản ghi sẽ được ánh xạ vào mỗi giá trị. Chúng ta có thể lưu giữ 8008 danh sách bản ghi, tính toán trực tiếp địa chỉ tương ứng với $b_0 b_1 \dots b_{15}$ bằng một công thức phù hợp. Trên thực tế, nếu các bit 1 xuất hiện ở các vị trí $0 \le p_1 < p_2 < \cdots < p_6$, hàm

$$\binom{p_1}{1} + \binom{p_2}{2} + \cdots + \binom{p_6}{6}$$

sẽ chuyển đổi mỗi chuỗi $b_0 b_1 \dots b_{15}$ thành một số duy nhất giữa 0 và 8007, như chúng ta đã thấy trong các bài tập 1.2.6–56 và 2.2.6–7.

Bây giờ nếu chúng ta muốn tìm tất cả các bản ghi có ba thuộc tính cụ thể $A_1, A_2, A_3$, chúng ta tính $h(A_1), h(A_2), h(A_3)$; giả sử rằng ba giá trị này là phân biệt, chúng ta chỉ cần xem xét các bản ghi được lưu trữ trong $\binom{13}{3} = 286$ danh sách có mã bit $b_0 b_1 \dots b_{15}$ chứa các bit 1 ở ba vị trí đó. Nói cách khác, chỉ khoảng $286/8008 \approx 3.5$ phần trăm số bản ghi cần được kiểm tra trong quá trình tìm kiếm.

Xem bài báo của C. S. Roberts, *Proc. IEEE* **67** (1979), 1624–1642, để có một trình bày xuất sắc về mã hóa chồng chập, cùng với một ứng dụng cho cơ sở dữ liệu lớn gồm các mục danh bạ điện thoại. Một ứng dụng cho phần mềm kiểm tra chính tả được thảo luận bởi J. K. Mullin và D. J. Margoliash, *Software Practice & Exper.* **20** (1990), 625–630.

**Băm tổ hợp (Combinatorial hashing).** Ý tưởng nền tảng của phương pháp Gustafson vừa mô tả là tìm một cách nào đó để ánh xạ các bản ghi vào các vị trí bộ nhớ sao cho tương đối ít vị trí có liên quan đến một truy vấn cụ thể. Nhưng phương pháp của ông chỉ áp dụng cho các truy vấn bao gồm khi các bản ghi riêng lẻ sở hữu ít thuộc tính. Một kiểu ánh xạ khác, được thiết kế để xử lý các truy vấn cơ bản tùy ý như (10) bao gồm các ký hiệu `0`, `1`, và `*`, đã được khám phá bởi Ronald L. Rivest vào năm 1971. [Xem *SICOMP* **5** (1976), 19–50.]

Trước hết giả sử rằng chúng ta muốn xây dựng một từ điển giải ô chữ cho tất cả các từ tiếng Anh có sáu chữ cái; một truy vấn điển hình yêu cầu tất cả các từ có dạng `N**D*E`, chẳng hạn, và nhận được câu trả lời `{NEEDLE, NIDDLE, NODDLE, NOODLE, NUDDLE}`. Chúng ta

<!-- [Vol. 3 | Book Page 574 | PDF Page 585] -->
<a id="page-574"></a>
có thể giải quyết bài toán này một cách đẹp mắt bằng cách giữ $2^{12}$ danh sách, đặt từ `NEEDLE` vào danh sách số

$$h(\texttt{N})\,h(\texttt{E})\,h(\texttt{E})\,h(\texttt{D})\,h(\texttt{L})\,h(\texttt{E}).$$

Ở đây $h$ là một hàm băm biến mỗi chữ cái thành một giá trị 2-bit, và chúng ta nhận được một địa chỉ danh sách 12-bit bằng cách ghép sáu cặp bit lại với nhau. Khi đó truy vấn `N**D*E` có thể được trả lời bằng cách chỉ duyệt qua 64 trong số 4096 danh sách.

Tương tự, hãy giả sử rằng chúng ta có 1.000.000 bản ghi mỗi bản ghi chứa 10 khóa phụ, trong đó mỗi khóa phụ có một số lượng giá trị khả dĩ khá lớn. Chúng ta có thể ánh xạ các bản ghi có các khóa phụ là $(K_1, K_2, \dots, K_{10})$ thành số 20-bit

$$h(K_1)\,h(K_2)\,\dots\,h(K_{10}), \tag{12}$$

trong đó $h$ là một hàm băm biến mỗi khóa phụ thành một giá trị 2-bit, và (12) biểu thị việc ghép kề mười cặp bit này. Sơ đồ này ánh xạ 1.000.000 bản ghi vào $2^{20} = 1{,}048{,}576$ giá trị khả dĩ, và chúng ta có thể coi ánh xạ tổng thể như một hàm băm với $M = 2^{20}$; phương pháp nối chuỗi (chaining) có thể được sử dụng để giải quyết đụng độ. Nếu chúng ta muốn truy xuất tất cả các bản ghi có giá trị được chỉ định của năm khóa phụ bất kỳ, chúng ta chỉ cần xem xét $2^{10}$ danh sách, tương ứng với năm cặp bit không được chỉ định trong (12); do đó trung bình chỉ cần kiểm tra khoảng $1000 = \sqrt{N}$ bản ghi. (Một cách tiếp cận tương tự đã được đề xuất bởi M. Arisawa, *J. Inf. Proc. Soc. Japan* **12** (1971), 163–167, và bởi B. Dwyer (chưa công bố). Dwyer đề xuất sử dụng một ánh xạ linh hoạt hơn (12), cụ thể là

$$\bigl(h_1(K_1) + h_2(K_2) + \cdots + h_{10}(K_{10})\bigr) \bmod M,$$

trong đó $M$ là một số thuận tiện bất kỳ, và các $h_i$ là các hàm băm tùy ý có thể có dạng $w_i K_i$ với các $w_i$ "ngẫu nhiên".)

Rivest đã phát triển ý tưởng này xa hơn nữa để trong nhiều trường hợp chúng ta có tình huống sau đây. Giả sử rằng có $N \approx 2^n$ bản ghi, mỗi bản ghi có $m$ khóa phụ. Mỗi bản ghi được ánh xạ thành một địa chỉ băm $n$-bit, theo cách sao cho một truy vấn để trống giá trị của $k$ khóa không chỉ định sẽ tương ứng với xấp xỉ $N^{k/m}$ địa chỉ băm. Tất cả các phương pháp khác mà chúng ta đã thảo luận trong mục này (ngoại trừ phương pháp của Gustafson) đều đòi hỏi cỡ $N$ bước để truy xuất, mặc dù hằng số tỷ lệ là nhỏ; với $N$ đủ lớn, phương pháp của Rivest sẽ nhanh hơn, và nó không đòi hỏi các tệp nghịch đảo.

Nhưng chúng ta phải định nghĩa một ánh xạ thích hợp trước khi có thể áp dụng kỹ thuật này. Dưới đây là một ví dụ với các tham số nhỏ, khi $m = 4$ và $n = 3$ và khi tất cả các khóa phụ đều có giá trị nhị phân; chúng ta có thể ánh xạ các bản ghi 4-bit vào tám địa chỉ như sau:

$$\begin{array}{r@{\ \to\ }l@{\qquad\qquad}r@{\ \to\ }l}
\texttt{*\ 0\ 0\ 1} & 0 & \texttt{*\ 1\ 1\ 0} & 4 \\
\texttt{0\ *\ 0\ 0} & 1 & \texttt{1\ *\ 1\ 1} & 5 \\
\texttt{1\ 0\ *\ 0} & 2 & \texttt{0\ 1\ *\ 1} & 6 \\
\texttt{1\ 1\ 0\ *} & 3 & \texttt{0\ 0\ 1\ *} & 7
\end{array} \tag{13}$$

Kiểm tra bảng này cho thấy tất cả các bản ghi tương ứng với truy vấn `0 * * *` đều được ánh xạ vào các vị trí 1, 2, 5, 7, và 8 [tức 0, 1, 4, 6, và 7 trong đánh số 0..7]; và tương tự *bất kỳ* truy vấn cơ bản nào có ba dấu `*` đều tương ứng với đúng năm vị trí. Các truy vấn cơ bản

<!-- [Vol. 3 | Book Page 575 | PDF Page 586] -->
<a id="page-575"></a>
với hai dấu `*` tương ứng với ba vị trí mỗi truy vấn; và các truy vấn cơ bản với một dấu `*` tương ứng với một hoặc hai vị trí, trung bình là $(8 \times 1 + 24 \times 2)/32 = 1.75$. Như vậy chúng ta có

$$\begin{array}{cc}
\text{Số bit không được chỉ định} & \text{Số vị trí} \\
\text{trong truy vấn} & \text{cần tìm kiếm} \\[4pt]
4 & 8 = 8^{4/4} \\
3 & 5 \approx 8^{3/4} \\
2 & 3 \approx 8^{2/4} \\
1 & \phantom{1.75}1.75 \approx 8^{1/4}\phantom{1.75} \\
0 & 1 = 8^{0/4}
\end{array} \tag{14}$$

Tất nhiên đây là một ví dụ quá nhỏ, chúng ta có thể xử lý nó dễ dàng hơn bằng cách vét cạn. Nhưng nó dẫn đến các ứng dụng không tầm thường, vì chúng ta cũng có thể sử dụng nó khi $m = 4r$ và $n = 3r$, ánh xạ các bản ghi $4r$-bit vào $2^{3r} \approx N$ vị trí bằng cách chia các khóa phụ thành $r$ nhóm mỗi nhóm 4 bit và áp dụng (13) trong mỗi nhóm. Ánh xạ thu được có tính chất mong muốn: *Một truy vấn để lại $k$ trong số $m$ bit không được chỉ định sẽ tương ứng với xấp xỉ $N^{k/m}$ vị trí.* (Xem bài tập 6.)

Vào năm 1997, A. E. Brouwer đã tìm ra một cách hấp dẫn để nén 8 bit thành 5 bit, với một ánh xạ tương tự như (13). Mọi byte 8-bit đều thuộc về đúng một trong 32 lớp sau đây:

$$\begin{array}{cccc}
\texttt{0*000*0*} & \texttt{01*0**11} & \texttt{00*11**1} & \texttt{*11**101} \\
\texttt{1*000*0*} & \texttt{11*0**11} & \texttt{10*11**1} & \texttt{*11**010} \\
\texttt{0*010*0*} & \texttt{01*1**11} & \texttt{00*0*01*} & \texttt{*10*0*10} \\
\texttt{1*010*0*} & \texttt{11*1**11} & \texttt{10*0*01*} & \texttt{*10*1*01} \\
\texttt{0*10*1*0} & \texttt{0*1*000*} & \texttt{*01*01*1} & \texttt{*0*1001*} \\
\texttt{1*10*1*0} & \texttt{1*1*000*} & \texttt{*10*10*0} & \texttt{*0*0100*} \\
\texttt{0*11*1*0} & \texttt{0*0*11*0} & \texttt{*00*011*} & \texttt{*0*011*1} \\
\texttt{1*11*1*0} & \texttt{1*0*11*0} & \texttt{*11*100*} & \texttt{*0*110*0}
\end{array} \tag{15}$$

Các dấu `*` trong thiết kế này được sắp xếp sao cho có 3 dấu trong mỗi hàng và 12 dấu trong mỗi cột. Bài tập 18 giải thích cách thu được các sơ đồ tương tự có thể nén các bản ghi có, chẳng hạn, $m = 4^r$ bit thành các địa chỉ có $n = 3^r$ bit. Trong thực tế, các thùng chứa (buckets) kích thước $b$ sẽ được sử dụng, và chúng ta sẽ lấy $N \approx 2^n b$; trường hợp $b = 1$ đã được sử dụng trong thảo luận ở trên nhằm làm đơn giản cách trình bày.

Rivest cũng đã đề xuất một cách đơn giản khác để xử lý các truy vấn cơ bản. Giả sử chúng ta có, chẳng hạn, $N \approx 2^{10}$ bản ghi mỗi bản ghi 30 bit, trong đó chúng ta muốn trả lời các truy vấn cơ bản 30-bit tùy ý như (10). Khi đó chúng ta chỉ cần chia 30 bit thành ba trường 10-bit, và duy trì ba bảng băm riêng biệt có kích thước $M = 2^{10}$. Mỗi bản ghi được lưu trữ ở ba nơi, trong các danh sách tương ứng với cấu hình bit của nó ở ba trường. Dưới các điều kiện thích hợp, mỗi danh sách sẽ chứa khoảng một phần tử. Cho một truy vấn cơ bản với $k$ bit không được chỉ định, ít nhất một trong các trường sẽ có $\lfloor k/3 \rfloor$ hoặc ít hơn số bit không được chỉ định; do đó chúng ta chỉ cần tìm trong tối đa $2^{\lfloor k/3 \rfloor} \approx N^{k/30}$ danh sách để tìm tất cả các câu trả lời cho truy vấn. Hoặc chúng ta có thể sử dụng bất kỳ kỹ thuật nào khác để xử lý các truy vấn cơ bản trong trường được chọn.

<!-- [Vol. 3 | Book Page 576 | PDF Page 587] -->
<a id="page-576"></a>
**Cây trie tổng quát hóa (Generalized tries).** Rivest tiếp tục đề xuất thêm một cách tiếp cận nữa, dựa trên một cấu trúc dữ liệu giống như các cây trie trong Mục 6.3. Chúng ta có thể để mỗi nút trong của một cây trie nhị phân tổng quát chỉ định xem nó đại diện cho bit nào của bản ghi. Ví dụ, trong dữ liệu của Bảng 1 chúng ta có thể để gốc của cây trie đại diện cho Tinh chất vani (Vanilla extract); khi đó cây trie con bên trái sẽ tương ứng với 16 công thức làm bánh quy bỏ qua Tinh chất vani, trong khi cây trie con bên phải sẽ dành cho 15 công thức có sử dụng nó. Sự phân chia 16–15 này chia đôi tệp một cách đẹp mắt; và chúng ta có thể xử lý mỗi tệp con theo cách tương tự. Khi một tệp con trở nên đủ nhỏ, chúng ta biểu diễn nó bằng một nút lá (terminal node).

Để xử lý một truy vấn cơ bản, chúng ta bắt đầu tại gốc của cây trie. Khi tìm kiếm một cây trie tổng quát mà gốc của nó chỉ định một thuộc tính tại đó truy vấn có `0` hoặc `1`, chúng ta tìm kiếm tương ứng trên cây trie con bên trái hoặc bên phải; và nếu truy vấn có `*` ở vị trí bit đó, chúng ta tìm kiếm cả hai cây trie con.

Giả sử các thuộc tính không phải là nhị phân, nhưng chúng được biểu diễn bằng ký hiệu nhị phân. Chúng ta có thể xây dựng một cây trie bằng cách trước tiên xét bit thứ nhất của thuộc tính 1, sau đó là bit thứ nhất của thuộc tính 2, $\dots$, bit thứ nhất của thuộc tính $m$, tiếp theo là bit thứ hai của thuộc tính 1, v.v. Một cấu trúc như vậy được gọi là một "cây trie $m$-d" ($m$-d trie), tương tự như các cây $m$-d (vốn phân nhánh bằng phép so sánh thay vì kiểm tra bit). P. Flajolet và C. Puech đã chứng minh rằng thời gian trung bình để trả lời một truy vấn khớp một phần trong một cây trie $m$-d ngẫu nhiên gồm $N$ nút là $\Theta(N^{k/m})$ khi $k/m$ các thuộc tính không được chỉ định [*JACM* **33** (1986), 371–407, §4.1]; phương sai đã được tính bởi W. Schachinger, *Random Structures and Algorithms* **7** (1995), 81–95.

Các thuật toán tương tự có thể được phát triển cho các phiên bản $m$ chiều của cây tìm kiếm số (digital search trees) và cây Patricia trong Mục 6.3. Các cấu trúc này, vốn có xu hướng cân bằng tốt hơn một chút so với các cây trie $m$-d, đã được phân tích bởi P. Kirschenhofer và H. Prodinger, *Random Structures and Algorithms* **5** (1994), 123–134.

**\*Các sơ đồ lưu trữ cân bằng (Balanced filing schemes).** Một cách tiếp cận tổ hợp khác cho việc truy xuất thông tin, dựa trên *các thiết kế khối không đầy đủ cân bằng* (balanced incomplete block designs), đã là chủ đề của rất nhiều nghiên cứu. Mặc dù chủ đề này khá thú vị từ góc độ toán học, nhưng đáng tiếc là cho đến nay nó vẫn chưa chứng tỏ được tính hữu ích vượt trội hơn so với các phương pháp khác đã mô tả ở trên. Một phần giới thiệu ngắn gọn về lý thuyết này sẽ được trình bày ở đây nhằm chỉ ra hương vị của các kết quả, với hy vọng rằng độc giả có thể nghĩ ra những cách hay để đưa các ý tưởng này vào ứng dụng thực tế.

Một *hệ bộ ba Steiner* (Steiner triple system) là một cách sắp xếp $v$ đối tượng thành các bộ ba không thứ tự sao cho mỗi cặp đối tượng xuất hiện trong đúng một bộ ba. Ví dụ, khi $v = 7$ về cơ bản chỉ có một hệ bộ ba Steiner duy nhất, đó là

$$\begin{array}{cc}
\text{Bộ ba} & \text{Các cặp bao gồm} \\[4pt]
\{1, 2, 4\} & \{1, 2\},\ \{1, 4\},\ \{2, 4\} \\
\{2, 3, 5\} & \{2, 3\},\ \{2, 5\},\ \{3, 5\} \\
\{3, 4, 6\} & \{3, 4\},\ \{3, 6\},\ \{4, 6\} \\
\{4, 5, 0\} & \{0, 4\},\ \{0, 5\},\ \{4, 5\} \\
\{5, 6, 1\} & \{1, 5\},\ \{1, 6\},\ \{5, 6\} \\
\{6, 0, 2\} & \{0, 2\},\ \{0, 6\},\ \{2, 6\} \\
\{0, 1, 3\} & \{0, 1\},\ \{0, 3\},\ \{1, 3\}
\end{array} \tag{16}$$

<!-- [Vol. 3 | Book Page 577 | PDF Page 588] -->
<a id="page-577"></a>
Vì có $\frac{1}{2}v(v - 1)$ cặp đối tượng và ba cặp trên mỗi bộ ba, nên tổng cộng phải có $\frac{1}{6}v(v - 1)$ bộ ba; và vì mỗi đối tượng phải được ghép cặp với $v - 1$ đối tượng khác, nên mỗi đối tượng phải xuất hiện trong đúng $\frac{1}{2}(v - 1)$ bộ ba. Các điều kiện này ngụ ý rằng một hệ bộ ba Steiner không thể tồn tại trừ khi $\frac{1}{6}v(v - 1)$ và $\frac{1}{2}(v - 1)$ là các số nguyên, và điều này tương đương với việc nói rằng $v$ là số lẻ và không đồng dư với 2 theo modulo 3; do đó

$$v \bmod 6 = 1 \text{ hoặc } 3. \tag{17}$$

Ngược lại, T. P. Kirkman đã chứng minh vào năm 1847 rằng các hệ bộ ba Steiner thực sự tồn tại với mọi $v \ge 1$ sao cho (17) thỏa mãn. Cách xây dựng thú vị của ông được cho trong bài tập 10.

Các hệ bộ ba Steiner có thể được sử dụng để giảm sự dư thừa của các chỉ mục tệp nghịch đảo kết hợp. Ví dụ, hãy xét lại tệp công thức làm bánh quy của Bảng 1, và chuyển cột ngoài cùng bên phải thành thuộc tính thứ 31 có giá trị là 1 nếu cần bất kỳ nguyên liệu đặc biệt nào, và 0 trong trường hợp ngược lại. Giả sử rằng chúng ta muốn trả lời tất cả các truy vấn bao gồm trên các cặp thuộc tính, chẳng hạn như "Những công thức nào sử dụng cả dừa và nho khô?" Chúng ta có thể lập một danh sách nghịch đảo cho mỗi truy vấn trong số $\binom{31}{2} = 465$ truy vấn khả dĩ. Nhưng hóa ra cách này tốn rất nhiều không gian vì bánh Pfeffernuesse (chẳng hạn) sẽ xuất hiện trong $\binom{17}{2} = 136$ danh sách, và một bản ghi có tất cả 31 thuộc tính sẽ xuất hiện trong mọi danh sách! Một hệ bộ ba Steiner có thể được sử dụng để tạo ra một cải tiến nhỏ trong tình huống này. Có một hệ bộ ba Steiner trên 31 đối tượng, với 155 bộ ba và mỗi cặp đối tượng xuất hiện trong đúng một trong các bộ ba đó. Chúng ta có thể liên kết bốn danh sách với mỗi bộ ba $\{a, b, c\}$, một danh sách cho tất cả các bản ghi có các thuộc tính $a, b, \bar{c}$ (tức là có $a$ và $b$ nhưng không có $c$); một danh sách khác cho $a, \bar{b}, c$; một danh sách khác cho $\bar{a}, b, c$; và một danh sách khác cho các bản ghi có cả ba thuộc tính $a, b, c$. Điều này đảm bảo rằng không có bản ghi nào sẽ được đưa vào nhiều hơn 155 danh sách nghịch đảo, và nó tiết kiệm không gian bất cứ khi nào một bản ghi có ba thuộc tính tương ứng với một bộ ba của hệ thống.

Các hệ bộ ba là những trường hợp đặc biệt của các thiết kế khối (block designs) có các khối gồm ba đối tượng trở lên. Ví dụ, có một cách sắp xếp 31 đối tượng thành các bộ sáu (sextuples) sao cho mỗi cặp đối tượng xuất hiện trong đúng một bộ sáu:

$$\{0, 4, 16, 21, 22, 24\},\ \{1, 5, 17, 22, 23, 25\},\ \dots,\ \{30, 3, 15, 20, 21, 23\} \tag{18}$$

(Thiết kế này được tạo thành từ khối đầu tiên bằng phép cộng $\bmod 31$. Để kiểm chứng rằng nó có tính chất đã nêu, hãy lưu ý rằng 30 giá trị $(a_i - a_j) \bmod 31$, với $i \ne j$, là phân biệt, trong đó $(a_1, a_2, \dots, a_6) = (0, 4, 16, 21, 22, 24)$. Để tìm bộ sáu chứa một cặp $(x, y)$, hãy chọn $i$ và $j$ sao cho $a_i - a_j \equiv x - y \pmod{31}$; bây giờ nếu $k = (x - a_i) \bmod 31$, chúng ta có $(a_i + k) \bmod 31 = x$ và $(a_j + k) \bmod 31 = y$.)

Chúng ta có thể sử dụng thiết kế ở trên để lưu trữ các danh sách nghịch đảo theo cách sao cho không có bản ghi nào có thể xuất hiện quá 31 lần. Mỗi bộ sáu $\{a, b, c, d, e, f\}$ được liên kết với 57 danh sách, ứng với các khả năng khác nhau của các bản ghi có từ hai thuộc tính trở lên trong số các thuộc tính $a, b, c, d, e, f$, cụ thể là $(a, b, \bar{c}, \bar{d}, \bar{e}, \bar{f})$, $(a, \bar{b}, c, \bar{d}, \bar{e}, \bar{f})$, $\dots$, $(a, b, c, d, e, f)$; và câu trả lời cho mỗi truy vấn bao gồm 2 thuộc tính là hợp rời nhau của 16 danh sách thích hợp trong bộ sáu thích hợp. Đối với thiết kế này, bánh Pfeffernuesse sẽ được lưu trữ trong 29 trên 31 khối, vì bản ghi đó có hai trong số sáu thuộc tính ở tất cả các khối ngoại trừ các khối $\{19, 23, 4, 9, 10, 12\}$ và $\{13, 17, 29, 3, 4, 6\}$ nếu chúng ta đánh số các cột từ 0 đến 30.

<!-- [Vol. 3 | Book Page 578 | PDF Page 589] -->
<a id="page-578"></a>
Lý thuyết về các thiết kế khối và các mẫu liên quan được phát triển chi tiết trong cuốn sách *Combinatorial Theory* của Marshall Hall, Jr. (Waltham, Mass.: Blaisdell, 1967). Mặc dù các cấu hình tổ hợp như vậy rất đẹp, ứng dụng chính của chúng cho việc truy xuất thông tin cho đến nay mới chỉ là làm giảm sự dư thừa phát sinh khi các danh sách nghịch đảo ghép được sử dụng; và David K. Chow [*Information and Control* **15** (1969), 377–396] đã nhận xét rằng kiểu giảm thiểu này có thể đạt được ngay cả khi không sử dụng các thiết kế tổ hợp.

**Lịch sử tóm tắt và thư mục tài liệu.** Bài báo được công bố đầu tiên đề cập đến một kỹ thuật truy xuất khóa phụ là của L. R. Johnson trong *CACM* **4** (1961), 218–222. Hệ thống đa danh sách (multilist) được phát triển độc lập bởi Noah S. Prywes, H. J. Gray, W. I. Landauer, D. Lefkowitz, và S. Litwin vào khoảng cùng thời gian đó; xem *IEEE Trans. on Communication and Electronics* **82** (1963), 488–492. Một ấn phẩm khá sớm khác có ảnh hưởng đến các công trình sau này là của D. R. Davis và A. D. Lin, *CACM* **8** (1965), 243–246.

Kể từ đó, một khối lượng lớn tài liệu về chủ đề này đã phát triển nhanh chóng, nhưng phần lớn trong số đó đề cập đến giao diện người dùng và các cân nhắc về ngôn ngữ lập trình, vốn không nằm trong phạm vi của cuốn sách này. Ngoài các bài báo đã được trích dẫn, các bài báo được công bố sau đây được tác giả thấy là hữu ích nhất khi mục này được viết lần đầu tiên vào năm 1972: Jack Minker và Jerome Sable, *Ann. Rev. of Information Science and Technology* **2** (1967), 123–160; Robert E. Bleier, *Proc. ACM Nat. Conf.* **22** (1967), 41–49; Jerome A. Feldman và Paul D. Rovner, *CACM* **12** (1969), 439–449; Burton H. Bloom, *Proc. ACM Nat. Conf.* **24** (1969), 83–95; H. S. Heaps và L. H. Thiel, *Information Storage and Retrieval* **6** (1970), 137–153; Vincent Y. Lum và Huei Ling, *Proc. ACM Nat. Conf.* **26** (1971), 349–356. Một khảo sát tốt về các hệ thống lưu trữ thẻ thủ công xuất hiện trong *Methods of Information Handling* của C. P. Bourne (New York: Wiley, 1963), Chương 5. Các sơ đồ lưu trữ cân bằng ban đầu được phát triển bởi C. T. Abraham, S. P. Ghosh, và D. K. Ray-Chaudhuri vào năm 1965; xem bài báo của R. C. Bose và Gary G. Koch, *SIAM J. Appl. Math.* **17** (1969), 1203–1214.

> *[Biển báo công trình đang thực hiện]* *Hầu hết các thuật toán cổ điển cho dữ liệu đa thuộc tính được biết là có tầm quan trọng thực tế đều đã được thảo luận ở trên; nhưng một vài chủ đề nữa đang được lên kế hoạch cho ấn bản tiếp theo của cuốn sách này, bao gồm những nội dung sau:*
> - E. M. McCreight đã giới thiệu *cây tìm kiếm ưu tiên* (priority search trees) [*SICOMP* **14** (1985), 257–276], được thiết kế đặc biệt để biểu diễn các phép giao của các họ khoảng thay đổi động, và để xử lý các truy vấn khoảng có dạng "Tìm tất cả các bản ghi có $x_0 \le x \le x_1$ và $y \le y_1$." (Lưu ý rằng cận dưới của $y$ phải là $-\infty$, nhưng $x$ có thể bị chặn ở cả hai phía.)
> - M. L. Fredman đã chứng minh một số cận dưới cơ bản, cho thấy rằng một dãy gồm $N$ phép chèn, xóa và truy vấn khoảng $k$ chiều xen kẽ nhau phải mất $\Omega(N(\log N)^k)$ phép toán trong trường hợp xấu nhất, bất kể cấu trúc dữ liệu nào đang được sử dụng. Xem *JACM* **28** (1981), 696–705; *SICOMP* **10** (1981), 1–10; *J. Algorithms* **1** (1981), 77–87.
>
> *Các thuật toán cơ bản cho đối sánh mẫu (pattern matching) và đối sánh mẫu xấp xỉ trong các chuỗi văn bản sẽ được thảo luận trong Chương 9.*

<!-- [Vol. 3 | Book Page 579 | PDF Page 590] -->
<a id="page-579"></a>
Thật thú vị khi lưu ý rằng bộ não con người giỏi truy xuất khóa phụ hơn nhiều so với máy tính; trên thực tế, con người thấy khá dễ dàng trong việc nhận diện khuôn mặt hoặc giai điệu chỉ từ những thông tin rời rạc, trong khi máy tính hầu như chưa thể làm được điều này chút nào. Do đó không phải là không có khả năng một ngày nào đó người ta sẽ khám phá ra một cách tiếp cận hoàn toàn mới đối với thiết kế máy tính giúp giải quyết triệt để bài toán truy xuất khóa phụ một lần và mãi mãi, khiến toàn bộ mục này trở nên lỗi thời.

## BÀI TẬP

**► 1.** [*M27*] Cho $0 \le k \le n/2$. Chứng minh rằng cách xây dựng sau đây tạo ra $\binom{n}{k}$ hoán vị của $\{1, 2, \dots, n\}$ sao cho mọi tập con $t$ phần tử của $\{1, 2, \dots, n\}$ đều xuất hiện như $t$ phần tử đầu tiên của ít nhất một trong các hoán vị đó, với $t \le k$ hoặc $t \ge n - k$: Xét một đường đi trong mặt phẳng từ $(0, 0)$ đến $(n, r)$ trong đó $r \ge n - 2k$, mà bước thứ $i$ đi từ $(i - 1, j)$ đến $(i, j + 1)$ hoặc đến $(i, j - 1)$; khả năng thứ hai chỉ được phép nếu $j \ge 1$, sao cho đường đi không bao giờ xuống dưới trục $x$. Có đúng $\binom{n}{k}$ đường đi như vậy. Với mỗi đường đi thuộc loại này, một hoán vị được xây dựng như sau, sử dụng ba danh sách ban đầu rỗng: Với $i = 1, 2, \dots, n$, nếu bước thứ $i$ của đường đi hướng lên trên, hãy đưa số $i$ vào danh sách $B$; nếu bước đó hướng xuống dưới, hãy đưa $i$ vào danh sách $A$ và chuyển phần tử lớn nhất hiện tại của danh sách $B$ sang danh sách $C$. Hoán vị thu được bằng nội dung cuối cùng của danh sách $A$, tiếp theo là danh sách $B$, rồi đến danh sách $C$, mỗi danh sách theo thứ tự tăng dần.

Ví dụ, khi $n = 4$ và $k = 2$, sáu đường đi và các hoán vị được xác định bởi thủ tục này là

![Six paths and permutations for n = 4, k = 2](../../assets/vol3/fig_06_5_ex1_paths.png)

$$\begin{array}{cccccc}
|1\ 2\ 3\ 4| & 2|3\ 4|1 & 2\ 4||1\ 3 & 3|1\ 4|2 & 3\ 4||1\ 2 & 4|1\ 2|3
\end{array}$$

(Các đường thẳng đứng chỉ sự phân chia giữa các danh sách $A$, $B$, và $C$. Sáu hoán vị này tương ứng với các thuộc tính ghép trong (8).)

*Gợi ý:* Biểu diễn mỗi tập con $t$ phần tử $S$ bằng một đường đi từ $(0, 0)$ đến $(n, n - 2t)$, mà bước thứ $i$ của nó chạy từ $(i - 1, j)$ đến $(i, j + 1)$ nếu $i \notin S$ và đến $(i, j - 1)$ nếu $i \in S$. Chuyển đổi mọi đường đi như vậy thành một đường đi thích hợp có dạng đặc biệt đã nêu ở trên.

**2.** [*M25*] (Sakti P. Ghosh.) Tìm chiều dài nhỏ nhất có thể $l$ của một danh sách $r_1 r_2 \dots r_l$ gồm các tham chiếu đến các bản ghi, sao cho tập hợp tất cả các câu trả lời cho bất kỳ truy vấn bao gồm nào trong số `\*\*1`, `\*1\*`, `1\*\*`, `\*11`, `1\*1`, `11\*`, `111` trên ba khóa phụ có giá trị nhị phân sẽ xuất hiện ở các vị trí liên tiếp $r_i \dots r_j$.

**3.** [*19*] Trong Bảng 2, những truy vấn bao gồm nào sẽ khiến (a) Old-Fashioned Sugar Cookies, (b) Oatmeal-Date Bars, thu được trong số các quả rơi giả?

**4.** [*M30*] Tìm các công thức chính xác cho các xác suất trong (11), giả sử rằng mỗi bản ghi có $r$ thuộc tính phân biệt được chọn ngẫu nhiên từ $\binom{n}{k}$ mã $k$-bit trong một trường $n$-bit và truy vấn liên quan đến $q$ thuộc tính phân biệt nhưng ngẫu nhiên. (Đừng hoảng sợ nếu các công thức không rút gọn được.)

**5.** [*40*] Thử nghiệm với nhiều cách khác nhau để tránh sự dư thừa của văn bản khi sử dụng kỹ thuật của Harrison để tìm kiếm chuỗi con.

**► 6.** [*M20*] Tổng số truy vấn cơ bản $m$-bit với $t$ bit được chỉ định là $s = \binom{m}{t} 2^t$. Nếu một hàm băm tổ hợp như hàm trong (13) chuyển đổi các truy vấn này thành $l_1, l_2,$

<!-- [Vol. 3 | Book Page 580 | PDF Page 591] -->
<a id="page-580"></a>
$\dots, l_s$ vị trí, tương ứng, thì $L(t) = (l_1 + l_2 + \cdots + l_s)/s$ là số lượng vị trí trung bình trên mỗi truy vấn. [Ví dụ, trong (13) chúng ta có $L(3) = 1.75$.]

Bây giờ hãy xét một hàm băm hợp thành trên một trường $(m_1 + m_2)$-bit, được tạo thành bằng cách ánh xạ $m_1$ bit đầu tiên bằng một hàm băm và $m_2$ bit còn lại bằng một hàm băm khác, trong đó $L_1(t)$ và $L_2(t)$ là số lượng vị trí trung bình tương ứng trên mỗi truy vấn. Hãy tìm một công thức biểu diễn $L(t)$, đối với hàm hợp thành, theo $L_1$ và $L_2$.

**7.** [*M24*] (R. L. Rivest.) Tìm các hàm $L(t)$, như được định nghĩa trong bài tập trước, cho các hàm băm tổ hợp sau đây:

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{(a) } m = 3,\ n = 2 & \text{(b) } m = 4,\ n = 2 \\[4pt]
\begin{array}{r@{\ \to\ }l}
\texttt{0\ 0\ *} & 0 \\
\texttt{1\ *\ 0} & 1 \\
\texttt{*\ 1\ 1} & 2 \\
\texttt{1\ 0\ 1} & 3 \\
\texttt{0\ 1\ 0} & 3
\end{array}
&
\begin{array}{r@{\ \to\ }l}
\texttt{0\ 0\ *\ *} & 0 \\
\texttt{*\ 1\ *\ 0} & 1 \\
\texttt{*\ 1\ 1\ 1} & 2 \\
\texttt{1\ 0\ 1\ *} & 2 \\
\texttt{*\ 1\ 0\ 1} & 3 \\
\texttt{1\ 0\ 0\ *} & 3
\end{array}
\end{array}$$

**8.** [*M32*] (R. L. Rivest.) Xét tập hợp $Q_{t,m}$ gồm tất cả $2^t \binom{m}{t}$ truy vấn cơ bản $m$-bit như (10) trong đó có đúng $t$ bit được chỉ định. Cho một tập hợp $S$ gồm các bản ghi $m$-bit, gọi $f_t(S)$ là số lượng truy vấn trong $Q_{t,m}$ mà câu trả lời của nó chứa một phần tử của $S$; và gọi $f_t(s, m)$ là giá trị nhỏ nhất của $f_t(S)$ trên tất cả các tập hợp $S$ như vậy có $s$ phần tử, với $0 \le s \le 2^m$. Theo quy ước, $f_t(0, 0) = 0$ và $f_t(1, 0) = \delta_{t0}$.
- **a)** Chứng minh rằng, với mọi $t \ge 1$ và $m \ge 1$, và với $0 \le s \le 2^m$,

$$f_t(s, m) = f_t(\lceil s/2 \rceil, m - 1) + f_{t-1}(\lceil s/2 \rceil, m - 1) + f_{t-1}(\lfloor s/2 \rfloor, m - 1).$$

- **b)** Xét một hàm băm tổ hợp bất kỳ $h$ từ $2^m$ bản ghi khả dĩ vào $2^n$ danh sách, với mỗi danh sách tương ứng với $2^{m-n}$ bản ghi. Nếu mỗi truy vấn trong $Q_{t,m}$ đều có khả năng xảy ra như nhau, số lượng danh sách trung bình cần được kiểm tra trên mỗi truy vấn là $1 / 2^t \binom{m}{t}$ nhân với

$$\sum_{Q \in Q_{t,m}} (\text{số danh sách được kiểm tra cho } Q) = \sum_{\text{các danh sách } S} (\text{số truy vấn thuộc } Q_{t,m} \text{ có liên quan đến } S) \ge 2^n f_t(2^{m-n}, m).$$

  Hãy chỉ ra rằng $h$ là tối ưu, theo nghĩa đạt được cận dưới này, khi mỗi danh sách là một "siêu lập phương con" (subcube); nói cách khác, hãy chỉ ra rằng dấu bằng xảy ra trong trường hợp mỗi danh sách tương ứng với một tập hợp các bản ghi thỏa mãn một truy vấn cơ bản nào đó với đúng $n$ bit được chỉ định.

**9.** [*M20*] Chứng minh rằng khi $v = 3^n$, tập hợp tất cả các bộ ba có dạng

$$\bigl\{(a_1 \dots a_{k-1}\, 0\, b_1 \dots b_{n-k})_3,\ (a_1 \dots a_{k-1}\, 1\, c_1 \dots c_{n-k})_3,\ (a_1 \dots a_{k-1}\, 2\, d_1 \dots d_{n-k})_3\bigr\},$$

$1 \le k \le n$, tạo thành một hệ bộ ba Steiner, trong đó các $a$, $b$, $c$, và $d$ chạy qua tất cả các tổ hợp của các số $0$, $1$, và $2$ sao cho $b_j + c_j + d_j \equiv 0 \pmod 3$ với $1 \le j \le n - k$.

**10.** [*M32*] (Thomas P. Kirkman, *Cambridge and Dublin Math. Journal* **2** (1847), 191–204.) Chúng ta hãy nói rằng một *hệ bộ ba Kirkman* (Kirkman triple system) cấp $v$ là một cách sắp xếp $v + 1$ đối tượng $\{x_0, x_1, \dots, x_v\}$ thành các bộ ba sao cho mọi cặp $\{x_i, x_j\}$ với $i \ne j$ đều xuất hiện trong đúng một bộ ba, ngoại trừ việc $v$ cặp $\{x_i, x_{(i+1) \bmod v}\}$ không bao giờ xuất hiện trong cùng một bộ ba, với $0 \le i < v$. Ví dụ,

$$\{x_0, x_2, x_4\},\ \{x_1, x_3, x_4\}$$

là một hệ bộ ba Kirkman cấp 4.

<!-- [Vol. 3 | Book Page 581 | PDF Page 592] -->
<a id="page-581"></a>
- **a)** Chứng minh rằng một hệ bộ ba Kirkman chỉ có thể tồn tại khi $v \bmod 6 = 0$ hoặc $4$.
- **b)** Cho một hệ bộ ba Steiner $S$ trên $v$ đối tượng $\{x_1, \dots, x_v\}$, hãy chứng minh rằng cách xây dựng sau đây mang lại một hệ Steiner khác $S'$ trên $2v + 1$ đối tượng và một hệ bộ ba Kirkman $K'$ cấp $2v - 2$: Các bộ ba của $S'$ là các bộ ba của $S$ cộng thêm
  - i) $\{x_i, y_j, y_k\}$ trong đó $j + k \equiv i \pmod v$ và $j < k$, $1 \le i, j, k \le v$;
  - ii) $\{x_i, y_j, z\}$ trong đó $2j \equiv i \pmod v$, $1 \le i, j \le v$.

  Các bộ ba của $K'$ là các bộ ba của $S'$ trừ đi tất cả những bộ ba có chứa $y_1$ và/hoặc $y_v$.
- **c)** Cho một hệ bộ ba Kirkman $K$ trên $\{x_0, x_1, \dots, x_v\}$, trong đó $v = 2u$, hãy chứng minh rằng cách xây dựng sau đây mang lại một hệ bộ ba Steiner $S'$ trên $2v + 1$ đối tượng và một hệ bộ ba Kirkman $K'$ cấp $2v - 2$: Các bộ ba của $S'$ là các bộ ba của $K$ cộng thêm
  - i) $\{x_i, x_{(i+1) \bmod v}, y_{i+1}\}$, $0 \le i < v$;
  - ii) $\{x_i, y_j, y_k\}$, $j + k \equiv 2i + 1 \pmod{v - 1}$, $1 \le j < k - 1 \le v - 2$, $1 \le i \le v - 2$;
  - iii) $\{x_i, y_j, y_v\}$, $2j \equiv 2i + 1 \pmod{v - 1}$, $1 \le j \le v - 1$, $1 \le i \le v - 2$;
  - iv) $\{x_0, y_{2j}, y_{2j+1}\}$, $\{x_{v-1}, y_{2j-1}, y_{2j}\}$, $\{x_v, y_j, y_{v-j}\}$, với $1 \le j < u$;
  - v) $\{x_v, y_u, y_v\}$.

  Các bộ ba của $K'$ là các bộ ba của $S'$ trừ đi tất cả những bộ ba có chứa $y_1$ và/hoặc $y_{v-1}$.
- **d)** Sử dụng các kết quả trước đó để chứng minh rằng các hệ bộ ba Kirkman cấp $v$ tồn tại với mọi $v \ge 0$ có dạng $6k$ hoặc $6k + 4$, và các hệ bộ ba Steiner trên $v$ đối tượng tồn tại với mọi $v \ge 1$ có dạng $6k + 1$ hoặc $6k + 3$.

**11.** [*M25*] Nội dung chính của mục đã mô tả việc sử dụng các hệ bộ ba Steiner trong mối liên hệ với các truy vấn bao gồm; để mở rộng điều này cho tất cả các truy vấn cơ bản, việc định nghĩa khái niệm sau đây là hoàn toàn tự nhiên. Một *hệ bộ ba có phần bù* (complemented triple system) cấp $v$ là một cách sắp xếp $2v$ đối tượng $\{x_1, \dots, x_v, \bar{x}_1, \dots, \bar{x}_v\}$ thành các bộ ba sao cho mọi cặp đối tượng đều xuất hiện cùng nhau trong đúng một bộ ba, ngoại trừ việc các cặp bù nhau $\{x_i, \bar{x}_i\}$ không bao giờ xuất hiện cùng nhau. Ví dụ,

$$\{x_1, x_2, x_3\},\ \{x_1, \bar{x}_2, \bar{x}_3\},\ \{\bar{x}_1, x_2, \bar{x}_3\},\ \{\bar{x}_1, \bar{x}_2, x_3\}$$

là một hệ bộ ba có phần bù cấp ba.

Chứng minh rằng các hệ bộ ba có phần bù cấp $v$ tồn tại với mọi $v \ge 0$ không có dạng $3k + 2$.

**12.** [*M23*] Tiếp tục bài tập 11, hãy xây dựng một hệ *bộ bốn* có phần bù (complemented quadruple system) cấp 7.

**13.** [*M25*] Xây dựng các hệ bộ bốn với $v = 4^n$ phần tử, tương tự như hệ bộ ba của bài tập 9.

**14.** [*28*] Thảo luận bài toán xóa các nút khỏi cây tứ phân (quadtrees), cây $k$-d, và cây bưu điện (post-office trees) như Hình 45.

**15.** [*HM30*] (P. Elias.) Cho một bộ sưu tập lớn gồm các bản ghi $m$-bit, giả sử chúng ta muốn tìm một bản ghi gần nhất với một đối số tìm kiếm cho trước, theo nghĩa là nó khớp ở nhiều bit nhất. Hãy thiết kế một thuật toán để giải bài toán này một cách hiệu quả, giả sử rằng một mã sửa $t$ lỗi $m$-bit gồm $2^n$ phần tử đã được cho trước, và mỗi bản ghi đã được băm vào một trong $2^n$ danh sách tương ứng với từ mã gần nhất.

**► 16.** [*25*] (W. H. Kautz và R. C. Singleton.) Chỉ ra rằng một hệ bộ ba Steiner cấp $v$ có thể được sử dụng để xây dựng $v(v - 1)/6$ từ mã mỗi từ gồm $v$ bit sao cho không có từ mã nào bị chứa trong sự chồng chập của hai từ mã bất kỳ khác.

<!-- [Vol. 3 | Book Page 582 | PDF Page 593] -->
<a id="page-582"></a>
**► 17.** [*M30*] Xét cách sau đây để rút gọn các khóa $(2n + 1)$-bit $a_{-n} \dots a_0 \dots a_n$ thành các địa chỉ thùng chứa $(n + 1)$-bit $b_0 \dots b_n$:

$$\begin{aligned}
&b_0 \leftarrow a_0; \\
&\text{nếu } b_{k-1} = 0 \text{ thì } b_k \leftarrow a_{-k} \text{ ngược lại } b_k \leftarrow a_k, \text{ với } 1 \le k \le n.
\end{aligned}$$

- **a)** Mô tả các khóa xuất hiện trong thùng chứa $b_0 \dots b_n$.
- **b)** Số lượng thùng chứa lớn nhất cần phải kiểm tra là bao nhiêu, trong một truy vấn cơ bản có $t$ bit được chỉ định?

**► 18.** [*M35*] (*Các thiết kế khối kết hợp — Associative block designs.*) Một tập hợp các bộ $m$ giống như (13), với đúng $m - n$ dấu `*` trong mỗi hàng của $2^n$ hàng, được gọi là một $\text{ABD}(m, n)$ nếu mỗi cột chứa cùng một số lượng dấu `*` và nếu mỗi cặp hàng có một "sự lệch khớp" (`0` so với `1`) ở một cột nào đó. Khi đó mọi số nhị phân $m$-bit sẽ khớp với đúng một hàng. Ví dụ, (13) là một $\text{ABD}(4, 3)$.
- **a)** Chứng minh rằng một $\text{ABD}(m, n)$ là không thể có trừ khi $m$ là một ước số của $2^{n-1}n$ và $n^2 \ge 2m(1 - 2^{-n})$.
- **b)** Một hàng của một ABD được gọi là có *tính chẵn lẻ lẻ* (odd parity) nếu nó chứa một số lẻ các bit `1`. Hãy chỉ ra rằng, với mọi cách chọn $m - n$ cột trong một $\text{ABD}(m, n)$, số lượng hàng có tính chẵn lẻ lẻ với các dấu `*` ở các cột này bằng với số lượng hàng có tính chẵn lẻ chẵn. Đặc biệt, mỗi mẫu dấu hoa thị phải xuất hiện ở một số chẵn các hàng.
- **c)** Tìm một $\text{ABD}(4, 3)$ không thể thu được từ (13) bằng cách hoán vị và/hoặc lấy phần bù các cột.
- **d)** Xây dựng một $\text{ABD}(16, 9)$.
- **e)** Xây dựng một $\text{ABD}(16, 10)$. Hãy bắt đầu với $\text{ABD}(16, 9)$ của phần (d), thay vì $\text{ABD}(8, 5)$ của (15).

**19.** [*M22*] Phân tích $\text{ABD}(8, 5)$ của (15), giống như (13) đã được phân tích trong (14): Có bao nhiêu vị trí trong số 32 vị trí phải được tìm kiếm đối với một truy vấn trung bình có $k$ bit không được chỉ định? Có bao nhiêu vị trí phải được tìm kiếm trong trường hợp xấu nhất?

**20.** [*M47*] Tìm tất cả các $\text{ABD}(m, n)$ khi $n = 5$ hoặc $n = 6$.

<!-- [Vol. 3 | Book Page 583 | PDF Page 594] -->
<a id="page-583"></a>
> *[Biển báo công trình đang thực hiện]* *Một Mục 6.6 mới dành riêng cho "các cấu trúc dữ liệu bền vững" (persistent data structures) đang được lên kế hoạch cho ấn bản tiếp theo của cuốn sách hiện tại. Các cấu trúc bền vững có khả năng biểu diễn thông tin thay đổi theo cách sao cho lịch sử quá khứ có thể được tái tạo lại một cách hiệu quả. Nói cách khác, chúng ta có thể thực hiện nhiều phép chèn và xóa, nhưng chúng ta vẫn có thể tiến hành các phép tìm kiếm như thể các cập nhật sau một thời điểm cho trước chưa từng được thực hiện. Các tài liệu tham khảo sớm có liên quan đến chủ đề này bao gồm các bài báo sau:*
> - J. K. Mullin, *Comp. J.* **24** (1981), 367–373;
> - M. H. Overmars, *Lecture Notes in Comp. Sci.* **156** (1983), Chapter 9;
> - E. W. Myers, *ACM Symp. Principles of Prog. Lang.* **11** (1984), 66–75;
> - B. Chazelle, *Information and Control* **63** (1985), 77–99;
> - D. Dobkin và J. I. Munro, *J. Algorithms* **6** (1985), 455–465;
> - R. Cole, *J. Algorithms* **7** (1986), 202–220;
> - D. Field, *Information Processing Letters* **24** (1987), 95–96;
> - C. W. Fraser và E. W. Myers, *ACM Trans. Prog. Lang. and Systems* **9** (1987), 277–295;
> - J. R. Driscoll, N. Sarnak, D. D. Sleator, và R. E. Tarjan, *J. Comp. Syst. Sci.* **38** (1989), 86–124;
> - R. B. Dannenberg, *Software Practice & Experience* **20** (1990), 109–132;
> - J. R. Driscoll, D. D. K. Sleator, và R. E. Tarjan, *JACM* **41** (1994), 943–959.

> *Các bảng lệnh [chương trình] sẽ phải được lập nên*
> *bởi các nhà toán học có kinh nghiệm tính toán*
> *và có lẽ có một khả năng giải đố nhất định.*
> *Có lẽ sẽ có rất nhiều công việc thuộc loại này cần phải làm,*
> *bởi vì mọi quy trình đã biết đều phải được*
> *dịch sang dạng bảng lệnh ở một giai đoạn nào đó. ...*
> *Quá trình xây dựng các bảng lệnh này hẳn sẽ vô cùng hấp dẫn.*
> *Không cần phải lo ngại có nguy cơ thực sự nào khiến nó trở thành một công việc nặng nhọc nhàm chán,*
> *bởi bất kỳ quy trình nào hoàn toàn mang tính máy móc*
> *đều có thể được bàn giao cho chính cỗ máy thực hiện.*
> — ALAN M. TURING (1945)
