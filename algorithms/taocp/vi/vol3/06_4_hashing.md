<!-- [Vol. 3 | Book Page 513 | PDF Page 524] -->
<a id="page-513"></a>

## 6.4. BĂM (HASHING)

CHO ĐẾN NAY CHÚNG TA ĐÃ XEM XÉT các phương pháp tìm kiếm dựa trên việc so sánh đối số cho trước $K$ với các khóa trong bảng, hoặc sử dụng các chữ số của nó để điều khiển một quá trình rẽ nhánh. Khả năng thứ ba là tránh toàn bộ việc lục lọi loanh quanh này bằng cách thực hiện một số tính toán số học trên $K$, tính một hàm $f(K)$ chính là vị trí của $K$ và dữ liệu liên kết trong bảng.

Ví dụ, ta hãy xét lại tập hợp gồm $31$ từ tiếng Anh mà ta từng áp dụng nhiều chiến lược tìm kiếm khác nhau trong các Mục 6.2.2 và 6.3. Bảng 1 trình bày một chương trình `MIX` ngắn giúp biến đổi mỗi khóa trong số $31$ khóa thành một số duy nhất $f(K)$ nằm giữa $-10$ và $30$. Nếu ta so sánh phương pháp này với các chương trình `MIX` cho những phương pháp khác mà ta đã xét (chẳng hạn như tìm kiếm nhị phân, tìm kiếm cây tối ưu, bộ nhớ trie, tìm kiếm cây số), ta thấy rằng nó vượt trội xét trên phương diện cả không gian lẫn tốc độ, ngoại trừ việc tìm kiếm nhị phân sử dụng ít không gian hơn một chút. Thực tế, thời gian trung bình cho một phép tìm kiếm thành công, khi sử dụng chương trình của Bảng 1 với dữ liệu tần suất ở Hình 12, chỉ vào khoảng $17.8u$, và chỉ cần $41$ vị trí bảng để lưu trữ $31$ khóa.

Đáng tiếc là những hàm $f(K)$ như vậy không hề dễ khám phá. Có $41^{31} \approx 10^{50}$ hàm khả dĩ từ một tập hợp $31$ phần tử vào một tập hợp $41$ phần tử, và chỉ có $41 \cdot 40 \cdot \dots \cdot 11 = 41!/10! \approx 10^{43}$ hàm trong số đó sẽ cho các giá trị phân biệt ứng với mỗi đối số; như vậy chỉ có khoảng một trong mỗi $10$ triệu hàm là phù hợp.

Những hàm tránh được các giá trị trùng lặp hiếm một cách đáng ngạc nhiên, ngay cả với một bảng khá lớn. Chẳng hạn, "nghịch lý ngày sinh" (birthday paradox) nổi tiếng khẳng định rằng nếu có từ $23$ người trở lên cùng có mặt trong một căn phòng, thì khả năng cao là hai người trong số họ sẽ có cùng ngày và tháng sinh! Nói cách khác, nếu ta chọn một hàm ngẫu nhiên ánh xạ $23$ khóa vào một bảng có kích thước $365$, xác suất để không có hai khóa nào ánh xạ vào cùng một vị trí chỉ là $0.4927$ (nhỏ hơn một nửa). Những người hoài nghi kết quả này nên thử tìm các cặp trùng ngày sinh tại những bữa tiệc đông người tiếp theo mà họ tham dự. [Nghịch lý ngày sinh từng được các nhà toán học thảo luận một cách không chính thức vào những năm 1930, nhưng nguồn gốc của nó khá mờ mịt; xem I. J. Good, *Probability and the Weighing of Evidence* (Griffin, 1950), 38. Xem thêm R. von Mises, *İstanbul Üniversitesi Fen Fakültesi Mecmuasi* **4** (1939), 145–163, và W. Feller, *An Introduction to Probability Theory* (New York: Wiley, 1950), Mục 2.3.]

Mặt khác, cách tiếp cận được sử dụng trong Bảng 1 lại khá linh hoạt [xem M. Greniewski và W. Turski, *CACM* **6** (1963), 322–323], và đối với một bảng cỡ trung bình, ta có thể tìm được một hàm phù hợp sau khoảng một ngày làm việc. Thực ra, việc giải một câu đố như thế này khá thú vị. Các kỹ thuật thích hợp đã được nhiều người thảo luận, bao gồm chẳng hạn R. Sprugnoli, *CACM* **20** (1977), 841–850, **22** (1979), 104, 553; R. J. Cichelli, *CACM* **23** (1980), 17–19; T. J. Sager, *CACM* **28** (1985), 523–532, **29** (1986), 557; B. S. Majewski, N. C. Wormald, G. Havas, và Z. J. Czech, *Comp. J.* **39** (1996), 547–554; Czech, Havas, và Majewski, *Theoretical Comp. Sci.* **182** (1997), 1–143. Xem thêm bài báo của J. Körner và K. Marton, *Europ. J. Combinatorics* **9** (1988), 523–530, về các giới hạn lý thuyết đối với các hàm băm hoàn hảo (perfect hash functions).

Tất nhiên phương pháp này có một nhược điểm nghiêm trọng, bởi lẽ nội dung của bảng phải được biết trước; việc thêm dù chỉ một khóa nữa nhiều khả năng sẽ làm hỏng tất cả,

<!-- [Vol. 3 | Book Page 514 | PDF Page 525] -->
<a id="page-514"></a>

**Bảng 1**
BIẾN ĐỔI MỘT TẬP HỢP CÁC KHÓA THÀNH CÁC ĐỊA CHỈ DUY NHẤT

| Lệnh | `A` | `AND` | `ARE` | `AS` | `AT` | `BE` | `BUT` | `BY` | `FOR` | `FROM` | `HAD` | `HAVE` | `HE` | `HER` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `   LD1N K(1:1)` | $-1$ | $-1$ | $-1$ | $-1$ | $-1$ | $-2$ | $-2$ | $-2$ | $-6$ | $-6$ | $-8$ | $-8$ | $-8$ | $-8$ |
| `   LD2  K(2:2)` | $-1$ | $-1$ | $-1$ | $-1$ | $-1$ | $-2$ | $-2$ | $-2$ | $-6$ | $-6$ | $-8$ | $-8$ | $-8$ | $-8$ |
| `   INC1 -8,2` | $-9$ | $6$ | $10$ | $13$ | $14$ | $-5$ | $14$ | $18$ | $2$ | $5$ | $-15$ | $-15$ | $-11$ | $-11$ |
| `   J1P  *+2` | $-9$ | $6$ | $10$ | $13$ | $14$ | $-5$ | $14$ | $18$ | $2$ | $5$ | $-15$ | $-15$ | $-11$ | $-11$ |
| `   INC1 16,2` | $7$ | . | . | . | . | $16$ | . | . | . | . | $2$ | $2$ | $10$ | $10$ |
| `   LD2  K(3:3)` | $7$ | $6$ | $10$ | $13$ | $14$ | $16$ | $14$ | $18$ | $2$ | $5$ | $2$ | $2$ | $10$ | $10$ |
| `   J2Z  9F` | $7$ | $6$ | $10$ | $13$ | $14$ | $16$ | $14$ | $18$ | $2$ | $5$ | $2$ | $2$ | $10$ | $10$ |
| `   INC1 -28,2` | . | $-18$ | $-13$ | . | . | . | $9$ | . | $-7$ | $-7$ | $-22$ | $-1$ | . | $-1$ |
| `   J1P  9F` | . | $-18$ | $-13$ | . | . | . | $9$ | . | $-7$ | $-7$ | $-22$ | $-1$ | . | $-1$ |
| `   INC1 11,2` | . | $-3$ | $3$ | . | . | . | . | . | $23$ | $20$ | $-7$ | $35$ | . | . |
| `   LDA  K(4:4)` | . | $-3$ | $3$ | . | . | . | . | . | $23$ | $20$ | $-7$ | $35$ | . | . |
| `   JAZ  9F` | . | $-3$ | $3$ | . | . | . | . | . | $23$ | $20$ | $-7$ | $35$ | . | . |
| `   DEC1 -5,2` | . | . | . | . | . | . | . | . | . | $9$ | . | $15$ | . | . |
| `   J1N  9F` | . | . | . | . | . | . | . | . | . | $9$ | . | $15$ | . | . |
| `   INC1 10` | . | . | . | . | . | . | . | . | . | $19$ | . | $25$ | . | . |
| `9H LDA  K` | $7$ | $-3$ | $3$ | $13$ | $14$ | $16$ | $9$ | $18$ | $23$ | $19$ | $-7$ | $25$ | $10$ | $1$ |
| `   CMPA TABLE,1` | $7$ | $-3$ | $3$ | $13$ | $14$ | $16$ | $9$ | $18$ | $23$ | $19$ | $-7$ | $25$ | $10$ | $1$ |
| `   JNE  FAILURE` | $7$ | $-3$ | $3$ | $13$ | $14$ | $16$ | $9$ | $18$ | $23$ | $19$ | $-7$ | $25$ | $10$ | $1$ |

khiến ta buộc phải làm lại gần như từ đầu. Ta có thể thu được một phương pháp đa năng hơn nhiều nếu từ bỏ ý tưởng về tính duy nhất, cho phép các khóa khác nhau mang lại cùng một giá trị $f(K)$, và sử dụng một phương pháp đặc biệt để phân giải mọi sự nhập nhằng sau khi $f(K)$ đã được tính xong.

Những xem xét này dẫn đến một lớp các phương pháp tìm kiếm phổ biến thường được biết đến với tên gọi là kỹ thuật *băm* (hashing) hay *lưu trữ phân tán* (scatter storage). Động từ "to hash" trong tiếng Anh có nghĩa là băm nhỏ thứ gì đó ra hoặc làm cho nó trở nên lộn xộn; ý tưởng trong phép băm là xáo trộn một số khía cạnh của khóa và sử dụng thông tin từng phần này làm cơ sở cho việc tìm kiếm. Ta tính một *địa chỉ băm* (hash address) $h(K)$ và bắt đầu tìm kiếm từ đó.

Nghịch lý ngày sinh cho ta biết rằng nhiều khả năng sẽ có các khóa phân biệt $K_i \ne K_j$ cùng băm ra một giá trị $h(K_i) = h(K_j)$. Một sự việc như vậy được gọi là *đụng độ* (collision), và một số hướng tiếp cận thú vị đã được nghĩ ra để xử lý bài toán đụng độ. Để sử dụng một bảng băm, các lập trình viên phải đưa ra hai quyết định gần như độc lập với nhau: Họ phải chọn một hàm băm $h(K)$, và họ phải chọn một phương pháp phân giải đụng độ. Bây giờ ta sẽ lần lượt xem xét hai khía cạnh này của bài toán.

**Các hàm băm.** Để làm cho mọi thứ tường minh hơn, ta hãy giả thiết xuyên suốt mục này rằng hàm băm $h$ của ta nhận tối đa $M$ giá trị khác nhau, với
$$0 \le h(K) < M, \tag{1}$$
đối với mọi khóa $K$. Các khóa trong những tệp thực tế phát sinh trong thực tiễn thường có mức độ dư thừa rất lớn; ta phải cẩn thận tìm một hàm băm có khả năng phá vỡ các cụm khóa gần như giống hệt nhau, nhằm giảm thiểu số lượng đụng độ.

<!-- [Vol. 3 | Book Page 515 | PDF Page 526] -->
<a id="page-515"></a>

*Nội dung của `rI1` sau khi thực thi lệnh, ứng với một khóa $K$ cụ thể*

| `HIS` | `I` | `IN` | `IS` | `IT` | `NOT` | `OF` | `ON` | `OR` | `THAT` | `THE` | `THIS` | `TO` | `WAS` | `WHICH` | `WITH` | `YOU` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| $-8$ | $-9$ | $-9$ | $-9$ | $-9$ | $-15$ | $-16$ | $-16$ | $-16$ | $-23$ | $-23$ | $-23$ | $-23$ | $-26$ | $-26$ | $-26$ | $-28$ |
| $-8$ | $-9$ | $-9$ | $-9$ | $-9$ | $-15$ | $-16$ | $-16$ | $-16$ | $-23$ | $-23$ | $-23$ | $-23$ | $-26$ | $-26$ | $-26$ | $-28$ |
| $-7$ | $-17$ | $-2$ | $5$ | $6$ | $-7$ | $-18$ | $-9$ | $-5$ | $-23$ | $-23$ | $-23$ | $-15$ | $-33$ | $-26$ | $-25$ | $-20$ |
| $-7$ | $-17$ | $-2$ | $5$ | $6$ | $-7$ | $-18$ | $-9$ | $-5$ | $-23$ | $-23$ | $-23$ | $-15$ | $-33$ | $-26$ | $-25$ | $-20$ |
| $18$ | $-1$ | $29$ | . | . | $25$ | $4$ | $22$ | $30$ | $1$ | $1$ | $1$ | $17$ | $-16$ | $-2$ | $0$ | $12$ |
| $18$ | $-1$ | $29$ | $5$ | $6$ | $25$ | $4$ | $22$ | $30$ | $1$ | $1$ | $1$ | $17$ | $-16$ | $-2$ | $0$ | $12$ |
| $18$ | $-1$ | $29$ | $5$ | $6$ | $25$ | $4$ | $22$ | $30$ | $1$ | $1$ | $1$ | $17$ | $-16$ | $-2$ | $0$ | $12$ |
| $12$ | . | . | . | . | $20$ | . | . | . | $-26$ | $-22$ | $-18$ | . | $-22$ | $-21$ | $-5$ | $8$ |
| $12$ | . | . | . | . | $20$ | . | . | . | $-26$ | $-22$ | $-18$ | . | $-22$ | $-21$ | $-5$ | $8$ |
| . | . | . | . | . | . | . | . | . | $-14$ | $-6$ | $2$ | . | $11$ | $-1$ | $29$ | . |
| . | . | . | . | . | . | . | . | . | $-14$ | $-6$ | $2$ | . | $11$ | $-1$ | $29$ | . |
| . | . | . | . | . | . | . | . | . | $-14$ | $-6$ | $2$ | . | $11$ | $-1$ | $29$ | . |
| . | . | . | . | . | . | . | . | . | $-10$ | . | $-2$ | . | . | $-5$ | $11$ | . |
| . | . | . | . | . | . | . | . | . | $-10$ | . | $-2$ | . | . | $-5$ | $11$ | . |
| . | . | . | . | . | . | . | . | . | . | . | . | . | . | . | $21$ | . |
| $12$ | $-1$ | $29$ | $5$ | $6$ | $20$ | $4$ | $22$ | $30$ | $-10$ | $-6$ | $-2$ | $17$ | $11$ | $-5$ | $21$ | $8$ |
| $12$ | $-1$ | $29$ | $5$ | $6$ | $20$ | $4$ | $22$ | $30$ | $-10$ | $-6$ | $-2$ | $17$ | $11$ | $-5$ | $21$ | $8$ |
| $12$ | $-1$ | $29$ | $5$ | $6$ | $20$ | $4$ | $22$ | $30$ | $-10$ | $-6$ | $-2$ | $17$ | $11$ | $-5$ | $21$ | $8$ |

Về mặt lý thuyết, không thể định nghĩa được một hàm băm tạo ra dữ liệu ngẫu nhiên thực sự từ dữ liệu không ngẫu nhiên trong các tệp thực tế. Nhưng trong thực hành, không khó để tạo ra một sự mô phỏng dữ liệu ngẫu nhiên khá tốt, bằng cách sử dụng số học đơn giản như chúng ta đã thảo luận ở Chương 3. Và trên thực tế, ta thường có thể làm tốt hơn thế nữa, bằng cách khai thác các tính chất không ngẫu nhiên của dữ liệu thực tế để xây dựng một hàm băm dẫn đến ít đụng độ hơn so với những gì các khóa thực sự ngẫu nhiên sẽ tạo ra.

Hãy xét, chẳng hạn, trường hợp các khóa $10$ chữ số trên một máy tính thập phân. Một hàm băm tự gợi mở ra là đặt $M = 1000$, giả sử vậy, và cho $h(K)$ là ba chữ số được chọn từ đâu đó gần chính giữa của tích $20$ chữ số $K \times K$. Cách này dường như sẽ mang lại một sự trải rộng khá tốt của các giá trị giữa $000$ và $999$, với xác suất đụng độ thấp. Thực chất, các thử nghiệm với dữ liệu thực tế cho thấy phương pháp "bình phương lấy giữa" (middle square) này không tệ, miễn là các khóa không có quá nhiều chữ số $0$ ở đầu hoặc ở cuối; nhưng hóa ra vẫn có những cách thức an toàn và lành mạnh hơn để tiến hành, giống hệt như ở Chương 3 ta đã nhận thấy rằng phương pháp bình phương lấy giữa không phải là một bộ sinh số ngẫu nhiên đặc biệt tốt.

Các thử nghiệm sâu rộng trên những tệp điển hình đã chỉ ra rằng hai loại hàm băm chính hoạt động khá tốt. Một loại dựa trên phép chia, và loại kia dựa trên phép nhân.

Phương pháp chia đặc biệt dễ dàng; ta chỉ đơn giản sử dụng số dư modulo $M$:
$$h(K) = K \bmod M. \tag{2}$$
Trong trường hợp này, hiển nhiên một số giá trị của $M$ tốt hơn nhiều so với những giá trị khác. Chẳng hạn, nếu $M$ là một số chẵn, $h(K)$ sẽ chẵn khi $K$ chẵn và lẻ

<!-- [Vol. 3 | Book Page 516 | PDF Page 527] -->
<a id="page-516"></a>

khi $K$ lẻ, và điều này sẽ dẫn đến một sự thiên lệch đáng kể trong nhiều tệp. Sẽ còn tệ hơn nữa nếu chọn $M$ là một lũy thừa của cơ số máy tính, bởi vì khi đó $K \bmod M$ sẽ chỉ đơn giản là các chữ số có trọng số thấp nhất của $K$ (độc lập với các chữ số khác). Tương tự, ta có thể lập luận rằng có lẽ $M$ không nên là một bội số của $3$; vì nếu các khóa là chữ cái, hai khóa chỉ khác nhau bởi một phép hoán vị các chữ cái khi đó sẽ có giá trị số chênh nhau một bội của $3$. (Điều này xảy ra bởi vì $2^{2n} \bmod 3 = 1$ và $10^n \bmod 3 = 1$.) Tổng quát hơn, ta muốn tránh các giá trị của $M$ là ước của $r^k \pm a$, trong đó $k$ và $a$ là các số nhỏ và $r$ là cơ số của bộ ký tự chữ cái (thường là $r = 64, 256$, hoặc $100$), bởi lẽ một số dư modulo một giá trị $M$ như vậy có xu hướng phần lớn chỉ là một sự chồng chập đơn giản của các chữ số khóa. Những xem xét như vậy gợi ý rằng ta nên *chọn $M$ là một số nguyên tố* sao cho $r^k \not\equiv \pm a \pmod M$ với các giá trị $k$ và $a$ nhỏ. Sự lựa chọn này đã được chứng tỏ là khá thỏa đáng trong hầu hết các trường hợp.

Ví dụ, trên máy tính `MIX` ta có thể chọn $M = 1009$, tính $h(K)$ bằng chuỗi lệnh
$$\begin{array}{lll}
\texttt{LDX} & \texttt{K} & \text{rX} \leftarrow K. \\
\texttt{ENTA} & \texttt{0} & \text{rA} \leftarrow 0. \\
\texttt{DIV} & \texttt{=1009=} & \text{rX} \leftarrow K \bmod 1009.
\end{array} \tag{3}$$

Sơ đồ băm nhân cũng dễ thực hiện không kém, nhưng hơi khó mô tả hơn một chút bởi vì ta phải hình dung mình đang làm việc với các phân số thay vì các số nguyên. Gọi $w$ là kích thước từ máy của máy tính, sao cho $w$ thường là $10^{10}$ hoặc $2^{30}$ đối với `MIX`; ta có thể coi một số nguyên $A$ như phân số $A/w$ nếu ta tưởng tượng dấu phẩy cơ số nằm ở phía bên trái của từ máy. Phương pháp ở đây là chọn một hằng số nguyên $A$ nào đó nguyên tố cùng nhau với $w$, và đặt
$$h(K) = \left\lfloor M\left(\left(\frac{A}{w}K\right) \bmod 1\right)\right\rfloor. \tag{4}$$
Trong trường hợp này ta thường chọn $M$ là một lũy thừa của $2$ trên máy tính nhị phân, sao cho $h(K)$ bao gồm các bit dẫn đầu của nửa có trọng số thấp nhất của tích $AK$.

Trong mã `MIX`, nếu ta đặt $M = 2^m$ và giả định cơ số nhị phân, hàm băm nhân là
$$\begin{array}{lll}
\texttt{LDA} & \texttt{K} & \text{rA} \leftarrow K. \\
\texttt{MUL} & \texttt{A} & \text{rAX} \leftarrow AK. \\
\texttt{ENTA} & \texttt{0} & \text{rAX} \leftarrow AK \bmod w. \\
\texttt{SLB} & m & \text{Dịch rAX } m \text{ bit sang trái.}
\end{array} \tag{5}$$
Lúc này $h(K)$ xuất hiện trong thanh ghi A. Vì `MIX` có các lệnh nhân và dịch khá chậm, chuỗi lệnh này mất thời gian tính toán đúng bằng (3); nhưng trên nhiều máy tính khác, phép nhân nhanh hơn đáng kể so với phép chia.

Theo một nghĩa nào đó, phương pháp này có thể được xem là một sự tổng quát hóa của (3), bởi vì ta có thể, chẳng hạn, lấy $A$ làm một xấp xỉ cho $w/1009$; nhân với nghịch đảo của một hằng số thường nhanh hơn chia cho hằng số đó. Kỹ thuật của (5) gần như là một phương pháp "bình phương lấy giữa", nhưng có một điểm khác biệt quan trọng: Ta sẽ thấy rằng phép nhân với một hằng số thích hợp có những tính chất tốt có thể chứng minh được.

<!-- [Vol. 3 | Book Page 517 | PDF Page 528] -->
<a id="page-517"></a>

Một trong những đặc điểm đẹp đẽ của sơ đồ nhân là không có thông tin nào bị mất đi khi ta xóa trắng thanh ghi A trong (5); ta có thể xác định lại $K$, khi chỉ biết nội dung của rAX sau khi (5) kết thúc. Lý do là vì $A$ nguyên tố cùng nhau với $w$, nên thuật toán Euclid có thể được dùng để tìm một hằng số $A'$ sao cho $AA' \bmod w = 1$; điều này hàm ý rằng $K = \bigl(A'(AK \bmod w)\bigr) \bmod w$. Nói cách khác, nếu $f(K)$ ký hiệu nội dung của thanh ghi X ngay trước lệnh `SLB` trong (5), thì
$$K_1 \ne K_2 \qquad\text{kéo theo}\qquad f(K_1) \ne f(K_2). \tag{6}$$
Tất nhiên $f(K)$ nhận các giá trị trong phạm vi từ $0$ đến $w - 1$, nên nó chẳng có tác dụng gì nếu làm một hàm băm, nhưng nó lại có thể rất hữu ích trong vai trò một *hàm xáo trộn* (scrambling function), tức là một hàm thỏa mãn (6) có xu hướng ngẫu nhiên hóa các khóa. Một hàm như vậy có thể rất hữu ích khi kết hợp với các thuật toán tìm kiếm cây ở Mục 6.2.2, nếu thứ tự của các khóa là không quan trọng, bởi vì nó loại bỏ nguy cơ suy biến khi các khóa đi vào cây theo thứ tự tăng dần. (Xem bài tập 6.2.2–10.) Một hàm xáo trộn cũng hữu ích khi kết hợp với thuật toán tìm kiếm cây số ở Mục 6.3, nếu các bit của những khóa thực tế bị thiên lệch.

Một đặc điểm nữa của phương pháp băm nhân là nó tận dụng tốt tính không ngẫu nhiên được tìm thấy trong nhiều tệp. Các tập hợp khóa thực tế thường có một số lượng áp đảo các cấp số cộng, nơi $\{K, K + d, K + 2d, \dots, K + td\}$ đều cùng xuất hiện trong tệp; chẳng hạn, hãy xét những tên chữ cái như $\{\texttt{PART1}, \texttt{PART2}, \texttt{PART3}\}$ hoặc $\{\texttt{TYPEA}, \texttt{TYPEB}, \texttt{TYPEC}\}$. Phương pháp băm nhân chuyển đổi một cấp số cộng thành một cấp số cộng xấp xỉ $h(K), h(K + d), h(K + 2d), \dots$ gồm các giá trị băm phân biệt, làm giảm số lượng đụng độ so với mức ta kỳ vọng trong một tình huống ngẫu nhiên. Phương pháp chia cũng có cùng tính chất này.

![Hình 37. Băm Fibonacci.](../../assets/vol3/fig37_fibonacci_hashing.png)

**Hình 37.** Băm Fibonacci.

Hình 37 minh họa khía cạnh này của phương pháp băm nhân trong một trường hợp đặc biệt thú vị. Giả sử rằng $A/w$ xấp xỉ tỷ lệ vàng $\phi^{-1} = (\sqrt{5} - 1)/2 \approx 0.6180339887$; khi đó các giá trị liên tiếp $h(K), h(K + 1), h(K + 2), \dots$ về cơ bản có cùng hành vi như các giá trị băm liên tiếp $h(0), h(1),$

<!-- [Vol. 3 | Book Page 518 | PDF Page 529] -->
<a id="page-518"></a>

$h(2), \dots$, vì vậy thí nghiệm sau đây tự nó gợi mở ra: Bắt đầu với đoạn thẳng $[0\,..\,1]$, ta lần lượt đánh dấu các điểm $\{\phi^{-1}\}$, $\{2\phi^{-1}\}$, $\{3\phi^{-1}\}, \dots$, trong đó $\{x\}$ ký hiệu phần lẻ của $x$ (tức là $x - \lfloor x \rfloor$, hay $x \bmod 1$). Như được thể hiện trên Hình 37, các điểm này giữ được khoảng cách tách biệt nhau rất tốt; thực tế, mỗi điểm mới được thêm vào đều rơi vào một trong những khoảng còn lại lớn nhất, và chia khoảng đó theo tỷ lệ vàng! [Hiện tượng này được J. Oderfeld phỏng đoán lần đầu tiên và được S. Świerczkowski chứng minh, *Fundamenta Math.* **46** (1958), 187–189. Các số Fibonacci đóng một vai trò quan trọng trong phép chứng minh.]

Tính chất phân tán đáng kinh ngạc của tỷ lệ vàng thực chất chỉ là một trường hợp đặc biệt của một kết quả rất tổng quát, ban đầu do Hugo Steinhaus phỏng đoán và được Vera Turán Sós chứng minh lần đầu tiên [*Acta Math. Acad. Sci. Hung.* **8** (1957), 461–471; *Ann. Univ. Sci. Budapest. Eötvös Sect. Math.* **1** (1958), 127–134]:

**Định lý S.** *Cho $\theta$ là một số vô tỷ bất kỳ. Khi các điểm $\{\theta\}$, $\{2\theta\}, \dots, \{n\theta\}$ được đặt vào đoạn thẳng $[0\,..\,1]$, $n + 1$ đoạn thẳng được tạo thành có tối đa ba độ dài khác nhau. Hơn nữa, điểm tiếp theo $\{(n + 1)\theta\}$ sẽ rơi vào một trong những đoạn hiện có lớn nhất.* $\blacksquare$

Như vậy, các điểm $\{\theta\}, \{2\theta\}, \dots, \{n\theta\}$ được trải ra rất đều giữa $0$ và $1$. Nếu $\theta$ là số hữu tỷ, định lý tương tự vẫn đúng nếu ta đưa ra một cách diễn giải thích hợp cho các đoạn có độ dài $0$ xuất hiện khi $n$ lớn hơn hoặc bằng mẫu số của $\theta$. Một phép chứng minh cho Định lý S, cùng với một phân tích chi tiết về cấu trúc nền tảng của tình huống này, xuất hiện trong bài tập 8; hóa ra các đoạn có một độ dài cho trước được tạo ra và bị phá hủy theo kiểu vào-trước-ra-trước (first-in-first-out). Tất nhiên, một số giá trị $\theta$ tốt hơn những giá trị khác, bởi vì chẳng hạn một giá trị nằm gần $0$ hoặc $1$ sẽ khởi đầu với nhiều đoạn nhỏ và một đoạn lớn. Bài tập 9 chỉ ra rằng hai số $\phi^{-1}$ và $\phi^{-2} = 1 - \phi^{-1}$ dẫn đến các dãy "được phân phối đều nhất", trong số tất cả các số $\theta$ nằm giữa $0$ và $1$.

Lý thuyết trên gợi ý phương pháp *băm Fibonacci* (Fibonacci hashing), trong đó ta chọn hằng số $A$ là số nguyên gần nhất với $\phi^{-1}w$ mà nguyên tố cùng nhau với $w$. Chẳng hạn, nếu `MIX` là một máy tính thập phân, ta sẽ lấy
$$A = \begin{array}{|c|c|c|c|c|c|} \hline + & 61 & 80 & 33 & 98 & 87 \\ \hline \end{array}\;. \tag{7}$$
Số nhân này sẽ trải rộng các khóa chữ cái như `LIST1`, `LIST2`, `LIST3` ra rất đẹp. Nhưng hãy chú ý điều gì xảy ra khi ta có một cấp số cộng ở vị trí ký tự thứ tư, như trong các khóa `SUM1␣`, `SUM2␣`, `SUM3␣`: Hiệu ứng diễn ra giống như thể Định lý S đang được sử dụng với $\theta = \{100A/w\} = .80339887$ thay vì $\theta = .6180339887 = A/w$. Hành vi thu được vẫn ổn, bất chấp thực tế là giá trị $\theta$ này không tốt bằng $\phi^{-1}$. Mặt khác, nếu cấp số cộng xuất hiện ở vị trí ký tự thứ hai, như trong `A1␣␣␣`, `A2␣␣␣`, `A3␣␣␣`, thì giá trị $\theta$ hiệu dụng là $.9887$, và giá trị này có lẽ quá gần với $1$.

Do đó ta có thể làm tốt hơn với một số nhân như
$$A = \begin{array}{|c|c|c|c|c|c|} \hline + & 61 & 61 & 61 & 61 & 61 \\ \hline \end{array}$$
thay cho (7); một số nhân như vậy sẽ tách biệt các dãy khóa liên tiếp khác nhau ở *bất kỳ* vị trí ký tự nào. Đáng tiếc là sự lựa chọn này lại vấp phải

<!-- [Vol. 3 | Book Page 519 | PDF Page 530] -->
<a id="page-519"></a>

một vấn đề khác tương tự như sự khó khăn của việc chia cho $r^k \pm 1$: Các khóa như `XY` và `YX` sẽ có xu hướng băm vào cùng một vị trí! Một lối thoát khỏi khó khăn này là nhìn kỹ hơn vào cấu trúc nền tảng của Định lý S. Đối với các cấp số cộng ngắn của các khóa, chỉ có một vài thương bộ phận đầu tiên trong biểu diễn liên phân số của $\theta$ là có liên quan, và các thương bộ phận nhỏ tương ứng với các tính chất phân phối tốt. Do đó ta tìm thấy rằng những giá trị tốt nhất của $\theta$ nằm trong các khoảng
$$\frac{1}{4} < \theta < \frac{3}{10}, \qquad \frac{1}{3} < \theta < \frac{3}{7}, \qquad \frac{4}{7} < \theta < \frac{2}{3}, \qquad \frac{7}{10} < \theta < \frac{3}{4}.$$
Ta có thể tìm được một giá trị của $A$ sao cho mỗi byte của nó đều nằm trong một khoảng tốt và không quá gần với giá trị của các byte khác hoặc phần bù của chúng, ví dụ như
$$A = \begin{array}{|c|c|c|c|c|c|} \hline + & 61 & 25 & 42 & 33 & 71 \\ \hline \end{array}\;. \tag{8}$$
Một số nhân như vậy rất đáng được khuyến nghị sử dụng. (Những ý tưởng này về phép băm nhân phần lớn là của R. W. Floyd.)

Một hàm băm tốt cần thỏa mãn hai yêu cầu:
- **a)** Việc tính toán nó phải rất nhanh.
- **b)** Nó phải làm cực tiểu hóa các vụ đụng độ.

Tính chất (a) phụ thuộc vào máy tính, còn tính chất (b) phụ thuộc vào dữ liệu. Nếu các khóa thực sự ngẫu nhiên, ta có thể chỉ đơn giản trích xuất một vài bit từ chúng và dùng các bit đó làm hàm băm; nhưng trong thực tế, gần như lúc nào ta cũng cần có một hàm băm phụ thuộc vào tất cả các bit của khóa để thỏa mãn (b).

Cho đến nay ta đã xem xét cách băm các khóa dài một từ máy. Các khóa dài nhiều từ máy hoặc có độ dài thay đổi có thể được xử lý bằng các mở rộng đa độ chính xác của những phương pháp trên, nhưng nhìn chung để tăng tốc mọi thứ, việc kết hợp các từ máy riêng lẻ lại với nhau thành một từ máy duy nhất, rồi thực hiện một phép nhân hoặc một phép chia đơn lẻ như trên là đã đủ. Việc kết hợp có thể được thực hiện bằng phép cộng $\bmod w$, hoặc bằng phép hoặc-loại-trừ (exclusive-or) trên máy tính nhị phân; cả hai phép toán này đều có ưu điểm là khả nghịch, nghĩa là chúng phụ thuộc vào tất cả các bit của cả hai đối số, và phép hoặc-loại-trừ đôi khi được ưa chuộng hơn bởi vì nó tránh được hiện tượng tràn số học. Tuy nhiên, cả hai phép toán này đều có tính giao hoán, do đó $(X, Y)$ và $(Y, X)$ sẽ băm ra cùng một địa chỉ; G. D. Knott đã đề xuất cách tránh vấn đề này bằng việc thực hiện một phép dịch vòng (cyclic shift) ngay trước khi cộng hoặc hoặc-loại-trừ.

Một cách thậm chí còn tốt hơn để băm các khóa dài $l$ ký tự hoặc $l$ từ máy $K = x_1 x_2 \dots x_l$ là tính
$$h(K) = \bigl(h_1(x_1) + h_2(x_2) + \dots + h_l(x_l)\bigr) \bmod M, \tag{9}$$
trong đó mỗi $h_j$ là một hàm băm độc lập. Ý tưởng này, được J. L. Carter và M. N. Wegman giới thiệu vào năm 1977, đặc biệt hiệu quả khi mỗi $x_j$ là một ký tự đơn lẻ, bởi vì khi đó ta có thể sử dụng một mảng tính sẵn cho mỗi $h_j$. Những mảng như vậy làm cho phép nhân trở nên không cần thiết; và nếu $M$ là một lũy thừa của $2$, ta có thể tránh phép chia trong (9) bằng cách thay phép cộng bằng phép hoặc-loại-trừ. Do đó (9) chắc chắn thỏa mãn tính chất (a). Hơn thế nữa, Carter và Wegman đã chứng minh rằng nếu các $h_j$ được chọn ngẫu nhiên, tính chất (b) sẽ nghiệm đúng *bất kể dữ liệu đầu vào là gì*. (Xem bài tập 72.)

<!-- [Vol. 3 | Book Page 520 | PDF Page 531] -->
<a id="page-520"></a>

Nhiều phương pháp băm khác nữa đã được đề xuất, nhưng chưa có phương pháp nào trong số đó chứng tỏ được sự vượt trội so với các phương pháp đơn giản được mô tả ở trên. Để xem một khảo sát về một số hướng tiếp cận cùng với các số liệu thống kê chi tiết về hiệu năng của chúng trên các tệp thực tế, hãy xem bài báo của V. Y. Lum, P. S. T. Yuen, và M. Dodd, *CACM* **14** (1971), 228–239.

Trong tất cả các phương pháp băm khác từng được thử nghiệm, có lẽ thú vị nhất là một kỹ thuật dựa trên lý thuyết mã hóa đại số; ý tưởng này tương tự như phương pháp chia ở trên, nhưng ta chia cho một đa thức modulo $2$ thay vì chia cho một số nguyên. (Như đã nhận xét ở Mục 4.6, phép toán này tương tự như phép chia, giống hệt như phép cộng tương tự với phép hoặc-loại-trừ.) Đối với phương pháp này, $M$ cần là một lũy thừa của $2$, giả sử $M = 2^m$, và ta sử dụng một đa thức bậc $m$ là $P(x) = x^m + p_{m-1}x^{m-1} + \dots + p_0$. Một khóa nhị phân $n$ chữ số $K = (k_{n-1}\dots k_1 k_0)_2$ có thể được coi như đa thức $K(x) = k_{n-1}x^{n-1} + \dots + k_1 x + k_0$, và ta tính đa thức dư
$$K(x) \bmod P(x) = h_{m-1}x^{m-1} + \dots + h_1 x + h_0$$
bằng số học đa thức modulo $2$; khi đó $h(K) = (h_{m-1}\dots h_1 h_0)_2$. Nếu $P(x)$ được chọn đúng cách, hàm băm này có thể được đảm bảo tránh được các vụ đụng độ giữa những khóa gần bằng nhau. Ví dụ, nếu $n = 15$, $m = 10$, và
$$P(x) = x^{10} + x^8 + x^5 + x^4 + x^2 + x + 1, \tag{10}$$
ta có thể chứng minh rằng $h(K_1)$ sẽ khác $h(K_2)$ bất cứ khi nào $K_1$ và $K_2$ là các khóa phân biệt khác nhau ở ít hơn bảy vị trí bit. (Xem bài tập 7 để biết thêm thông tin về sơ đồ này; tất nhiên, nó thích hợp để cài đặt bằng phần cứng hoặc vi chương trình hơn là bằng phần mềm.)

Khi gỡ lỗi một chương trình, việc sử dụng hàm băm hằng $h(K) = 0$ thường khá thuận tiện, bởi vì tất cả các khóa sẽ được lưu trữ cùng nhau; một hàm $h(K)$ hiệu quả có thể được thay thế vào sau đó.

**Phân giải đụng độ bằng "nối dây chuyền" (chaining).** Ta đã nhận xét rằng một số địa chỉ băm nhiều khả năng sẽ phải gánh nhiều khóa hơn phần định mức của chúng. Có lẽ cách hiển nhiên nhất để giải quyết vấn đề này là duy trì $M$ danh sách liên kết, một danh sách cho mỗi mã băm khả dĩ. Một trường `LINK` cần được đưa vào trong mỗi bản ghi, và cũng sẽ có $M$ đầu danh sách (list heads), được đánh số chẳng hạn từ $1$ đến $M$. Sau khi băm khóa, ta chỉ đơn giản thực hiện tìm kiếm tuần tự trong danh sách số $h(K) + 1$. (Xem bài tập 6.1–2. Tình huống này rất giống với sắp xếp chèn đa danh sách, Chương trình 5.2.1M.)

Hình 38 minh họa sơ đồ nối dây chuyền đơn giản này khi $M = 9$, đối với dãy gồm bảy khóa
$$K = \texttt{EN}, \texttt{TO}, \texttt{TRE}, \texttt{FIRE}, \texttt{FEM}, \texttt{SEKS}, \texttt{SYV} \tag{11}$$
(các số từ $1$ đến $7$ trong tiếng Na Uy), có các mã băm tương ứng là
$$h(K) + 1 = 3, 1, 4, 1, 5, 9, 2. \tag{12}$$
Danh sách thứ nhất có hai phần tử, và ba trong số các danh sách là rỗng.

<!-- [Vol. 3 | Book Page 521 | PDF Page 532] -->
<a id="page-521"></a>

![Hình 38. Nối dây chuyền tách biệt.](../../assets/vol3/fig38_separate_chaining.png)

**Hình 38.** Nối dây chuyền tách biệt (Separate chaining).

Phương pháp nối dây chuyền khá nhanh, bởi vì các danh sách đều ngắn. Nếu $365$ người tụ tập cùng nhau trong một căn phòng, nhiều khả năng sẽ có nhiều cặp có cùng ngày sinh, nhưng số người trung bình có bất kỳ một ngày sinh cho trước nào sẽ chỉ là $1$! Tổng quát hơn, nếu có $N$ khóa và $M$ danh sách, kích thước danh sách trung bình là $N/M$; như vậy phép băm làm giảm khối lượng công việc trung bình cần thiết cho tìm kiếm tuần tự đi xấp xỉ $M$ lần. (Một công thức chính xác được tính ra trong bài tập 34.)

Phương pháp này là một sự kết hợp trực tiếp của các kỹ thuật mà ta đã thảo luận trước đây, nên ta không cần phát biểu một thuật toán chi tiết cho các bảng băm nối dây chuyền. Thường thì việc giữ cho các danh sách riêng lẻ có thứ tự theo khóa là một ý tưởng hay, giúp cho các phép chèn và tìm kiếm không thành công diễn ra nhanh hơn. Như vậy, nếu ta chọn làm cho các danh sách tăng dần, các nút `TO` và `FIRE` của Hình 38 sẽ được đổi chỗ cho nhau, và tất cả các liên kết $\Lambda$ sẽ được thay thế bằng các con trỏ trỏ tới một bản ghi giả có khóa là $\infty$. (Xem Thuật toán 6.1T.) Một cách khác, ta có thể tận dụng khái niệm "tự tổ chức" đã thảo luận ở Mục 6.1; thay vì giữ các danh sách theo thứ tự khóa, chúng có thể được giữ theo thứ tự dựa trên thời điểm xuất hiện gần đây nhất.

Vì lợi ích tốc độ, ta muốn làm cho $M$ khá lớn. Nhưng khi $M$ lớn, nhiều danh sách sẽ bị rỗng và phần lớn không gian dành cho $M$ đầu danh sách sẽ bị lãng phí. Điều này gợi ý một hướng tiếp cận khác, khi các bản ghi có kích thước nhỏ: Ta có thể xếp chồng vùng lưu trữ bản ghi lên các đầu danh sách, dành chỗ cho tổng cộng $M$ bản ghi và $M$ liên kết thay vì cho $N$ bản ghi và $M + N$ liên kết. Đôi khi ta có thể thực hiện một lượt duyệt qua toàn bộ dữ liệu để tìm xem những đầu danh sách nào sẽ được sử dụng, rồi sau đó thực hiện một lượt duyệt nữa để chèn tất cả các bản ghi "tràn" (overflow) vào các khe còn trống. Nhưng cách này thường thiếu thực tế hoặc bất khả thi, và ta mong muốn có một kỹ thuật chỉ xử lý mỗi bản ghi đúng một lần khi nó mới đi vào hệ thống hơn. Thuật toán sau đây, của F. A. Williams [*CACM* **2**, 6 (June 1959), 21–24], là một cách thuận tiện để giải quyết vấn đề.

**Thuật toán C** (*Tìm kiếm và chèn bảng băm nối dây chuyền*). Thuật toán này tìm một khóa cho trước $K$ trong một bảng $M$ nút. Nếu $K$ không có trong bảng và bảng chưa đầy, $K$ sẽ được chèn vào.

<!-- [Vol. 3 | Book Page 522 | PDF Page 533] -->
<a id="page-522"></a>

![Hình 39. Tìm kiếm và chèn bảng băm nối dây chuyền.](../../assets/vol3/fig39_chained_hash_flowchart.png)

**Hình 39.** Tìm kiếm và chèn bảng băm nối dây chuyền.

Các nút của bảng được ký hiệu bởi $\text{TABLE}[i]$, với $0 \le i \le M$, và chúng thuộc hai loại có thể phân biệt được là *trống* (empty) và *đã chiếm chỗ* (occupied). Một nút đã chiếm chỗ chứa một trường khóa $\text{KEY}[i]$, một trường liên kết $\text{LINK}[i]$, và có thể có thêm các trường khác.

Thuật toán sử dụng một hàm băm $h(K)$. Một biến phụ $R$ cũng được sử dụng để giúp tìm các chỗ trống; khi bảng trống, ta có $R = M + 1$, và khi các phép chèn được thực hiện, sẽ luôn đúng là $\text{TABLE}[j]$ đã bị chiếm chỗ với mọi $j$ trong phạm vi $R \le j \le M$. Theo quy ước, $\text{TABLE}[0]$ sẽ luôn trống.

- **C1.** [Băm.] Đặt $i \leftarrow h(K) + 1$. (Lúc này $1 \le i \le M$.)
- **C2.** [Có danh sách nào không?] Nếu $\text{TABLE}[i]$ trống, chuyển sang bước C6. (Ngược lại $\text{TABLE}[i]$ đã bị chiếm chỗ; ta sẽ xem xét danh sách các nút đã chiếm chỗ bắt đầu tại đây.)
- **C3.** [So sánh.] Nếu $K = \text{KEY}[i]$, thuật toán kết thúc thành công.
- **C4.** [Tiến tới nút tiếp theo.] Nếu $\text{LINK}[i] \ne 0$, đặt $i \leftarrow \text{LINK}[i]$ và quay lại bước C3.
- **C5.** [Tìm nút trống.] (Phép tìm kiếm không thành công, và ta muốn tìm một vị trí trống trong bảng.) Giảm $R$ một hoặc nhiều lần cho đến khi tìm thấy một giá trị sao cho $\text{TABLE}[R]$ trống. Nếu $R = 0$, thuật toán kết thúc với tình trạng tràn (không còn nút trống nào nữa); ngược lại, đặt $\text{LINK}[i] \leftarrow R$, $i \leftarrow R$.
- **C6.** [Chèn khóa mới.] Đánh dấu $\text{TABLE}[i]$ là một nút đã chiếm chỗ, với $\text{KEY}[i] \leftarrow K$ và $\text{LINK}[i] \leftarrow 0$. $\blacksquare$

Thuật toán này cho phép một số danh sách hợp nhất lại với nhau (coalesce), nhờ đó các bản ghi không cần phải di chuyển sau khi chúng đã được chèn vào bảng. Chẳng hạn, hãy xem Hình 40, nơi `SEKS` xuất hiện trong danh sách chứa `TO` và `FIRE` bởi vì khóa sau đã được chèn từ trước vào vị trí $9$.

Để xem Thuật toán C so sánh với các thuật toán khác trong chương này ra sao, ta có thể viết chương trình `MIX` sau đây. Phân tích được thực hiện ở phần dưới cho thấy các danh sách gồm những ô đã chiếm chỗ có xu hướng ngắn, và chương trình đã được thiết kế với lưu tâm đến thực tế này.

<!-- [Vol. 3 | Book Page 523 | PDF Page 534] -->
<a id="page-523"></a>

![Hình 40. Nối dây chuyền hợp nhất.](../../assets/vol3/fig40_coalesced_chaining.png)

**Hình 40.** Nối dây chuyền hợp nhất (Coalesced chaining).

**Chương trình C** (*Tìm kiếm và chèn bảng băm nối dây chuyền*). Để thuận tiện, các khóa được giả thiết là chỉ dài ba byte, và các nút được biểu diễn như sau:
$$\begin{aligned}
\text{nút trống} \qquad & \begin{array}{|c|c|c|c|c|c|} \hline - & 1 & 0 & 0 & 0 & 0 \\ \hline \end{array}\;; \\[4pt]
\text{nút đã chiếm chỗ} \qquad & \begin{array}{|c|c|c|} \hline + & \text{LINK} & \quad\text{KEY}\quad \\ \hline \end{array}\;.
\end{aligned} \tag{13}$$
Kích thước bảng $M$ được giả thiết là số nguyên tố; $\text{TABLE}[i]$ được lưu trữ tại ô nhớ $\texttt{TABLE} + i$. $\text{rI1} \equiv i$, $\text{rA} \equiv K$.

```mixal
01  KEY   EQU  3:5
02  LINK  EQU  0:2
03  START LDX  K                  1         C1. Băm.
04        ENTA 0                  1
05        DIV  =M=                1
06        STX  *+1(0:2)           1
07        ENT1 *                  1         i <- h(K)
08        INC1 1                  1             + 1.
09        LDA  K                  1
10        LD2  TABLE,1(LINK)      1         C2. Có danh sách nào không?
11        J2N  6F                 1         Tới C6 nếu TABLE[i] trống.
12        CMPA TABLE,1(KEY)       A         C3. So sánh.
13        JE   SUCCESS            A         Thoát nếu K = KEY[i].
14        J2Z  5F                 A - S1    Tới C5 nếu LINK[i] = 0.
15  4H    ENT1 0,2                C - 1     C4. Tiến tới nút tiếp theo.
16        CMPA TABLE,1(KEY)       C - 1     C3. So sánh.
17        JE   SUCCESS            C - 1     Thoát nếu K = KEY[i].
18        LD2  TABLE,1(LINK)      C - 1 - S2
19        J2NZ 4B                 C - 1 - S2 Tiến lên nếu LINK[i] != 0.
20  5H    LD2  R                  A - S     C5. Tìm nút trống.
21        DEC2 1                  T         R <- R - 1.
22        LDX  TABLE,2            T
23        JXNN *-2                T         Lặp lại cho đến khi TABLE[R] trống.
24        J2Z  OVERFLOW           A - S     Thoát nếu không còn nút trống nào.
25        ST2  TABLE,1(LINK)      A - S     LINK[i] <- R.
26        ENT1 0,2                A - S     i <- R.
```

<!-- [Vol. 3 | Book Page 524 | PDF Page 535] -->
<a id="page-524"></a>

```mixal
27        ST2  R                  A - S     Cập nhật R trong bộ nhớ.
28  6H    STZ  TABLE,1(LINK)      1 - S     C6. Chèn khóa mới. LINK[i] <- 0.
29        STA  TABLE,1(KEY)       1 - S     KEY[i] <- K.  ■
```

Thời gian chạy của chương trình này phụ thuộc vào
- $C = \text{số lượng mục bảng được thăm dò (probed) trong khi tìm kiếm}$;
- $A = [\text{lần thăm dò đầu tiên tìm thấy một nút đã chiếm chỗ}]$;
- $S = [\text{phép tìm kiếm thành công}]$;
- $T = \text{số lượng mục bảng được thăm dò trong khi tìm một chỗ trống}$.

Ở đây $S = S1 + S2$, trong đó $S1 = 1$ nếu thành công ngay ở lần thử đầu tiên. Tổng thời gian chạy cho pha tìm kiếm của Chương trình C là $(7C + 4A + 17 - 3S + 2S1)u$, và việc chèn một khóa mới khi $S = 0$ mất thêm $(8A + 4T + 4)u$.

Giả sử có $N$ khóa trong bảng vào lúc bắt đầu chương trình này, và đặt
$$\alpha = N/M = \text{hệ số tải (load factor) của bảng}. \tag{14}$$
Khi đó giá trị trung bình của $A$ trong một phép tìm kiếm không thành công hiển nhiên là $\alpha$, nếu hàm băm là ngẫu nhiên; và bài tập 39 chứng minh rằng giá trị trung bình của $C$ trong một phép tìm kiếm không thành công là
$$C'_N = 1 + \frac{1}{4}\left(\left(1 + \frac{2}{M}\right)^N - 1 - \frac{2N}{M}\right) \approx 1 + \frac{e^{2\alpha} - 1 - 2\alpha}{4}. \tag{15}$$
Như vậy khi bảng đầy một nửa, số lần thăm dò trung bình được thực hiện trong một phép tìm kiếm không thành công là khoảng $\frac{1}{4}(e + 2) \approx 1.18$; và ngay cả khi bảng trở nên đầy hoàn toàn, số lần thăm dò trung bình được thực hiện ngay trước khi chèn phần tử cuối cùng cũng sẽ chỉ vào khoảng $\frac{1}{4}(e^2 + 1) \approx 2.10$. Độ lệch chuẩn cũng nhỏ, như được chỉ ra trong bài tập 40. Các số liệu thống kê này chứng minh rằng *các danh sách vẫn duy trì độ dài ngắn mặc dù thuật toán thỉnh thoảng cho phép chúng hợp nhất với nhau*, khi hàm băm là ngẫu nhiên. Tất nhiên $C$ có thể cao tới mức $N$, nếu hàm băm tồi hoặc nếu ta cực kỳ thiếu may mắn.

Trong một phép tìm kiếm thành công, ta luôn có $A = 1$. Số lần thăm dò trung bình trong một phép tìm kiếm thành công có thể được tính bằng cách lấy tổng đại lượng $C + A$ trên $N$ phép tìm kiếm không thành công đầu tiên rồi chia cho $N$, nếu ta giả thiết rằng mỗi khóa đều có khả năng được tìm như nhau. Do đó ta thu được
$$\begin{aligned}
C_N = \frac{1}{N} \sum_{0 \le k < N} \left(C'_k + \frac{k}{M}\right) &= 1 + \frac{1}{8}\frac{M}{N}\left(\left(1 + \frac{2}{M}\right)^N - 1 - \frac{2N}{M}\right) + \frac{1}{4}\frac{N - 1}{M} \\
&\approx 1 + \frac{e^{2\alpha} - 1 - 2\alpha}{8\alpha} + \frac{\alpha}{4}
\end{aligned} \tag{16}$$
là số lần thăm dò trung bình trong một phép tìm kiếm thành công ngẫu nhiên. Ngay cả một bảng đầy cũng sẽ chỉ đòi hỏi trung bình khoảng $1.80$ lần thăm dò để tìm thấy một phần tử! Tương tự (xem bài tập 42), giá trị trung bình của $S1$ hóa ra là
$$S1_N = 1 - \tfrac{1}{2}\bigl((N - 1)/M\bigr) \approx 1 - \tfrac{1}{2}\alpha. \tag{17}$$

Thoạt nhìn, có vẻ như bước C5 không hiệu quả, bởi vì nó phải tìm kiếm tuần tự một vị trí trống. Nhưng thực ra tổng số lần thăm dò bảng

<!-- [Vol. 3 | Book Page 525 | PDF Page 536] -->
<a id="page-525"></a>

được thực hiện ở bước C5 trong suốt quá trình xây dựng bảng sẽ không bao giờ vượt quá số lượng phần tử trong bảng; vì vậy trung bình ta chỉ thực hiện tối đa một lần thăm dò loại này cho mỗi phép chèn. Bài tập 41 chứng minh rằng $T$ xấp xỉ bằng $\alpha e^\alpha$ trong một phép tìm kiếm không thành công ngẫu nhiên.

Ta có thể sửa đổi Thuật toán C sao cho không có hai danh sách nào hợp nhất với nhau, nhưng khi đó sẽ cần phải di chuyển các bản ghi. Ví dụ, hãy xét tình huống ở Hình 40 ngay trước khi ta muốn chèn `SEKS` vào vị trí $9$; để giữ cho các danh sách tách biệt nhau, ta sẽ cần phải di chuyển `FIRE`, và vì mục đích này ta sẽ cần phải phát hiện xem nút nào đang trỏ tới `FIRE`. Ta có thể giải quyết vấn đề này mà không cần cung cấp liên kết hai chiều bằng cách băm `FIRE` và tìm kiếm dọc xuống danh sách của nó, như D. E. Ferguson đã gợi ý, bởi vì các danh sách đều ngắn. Bài tập 34 chỉ ra rằng số lần thăm dò trung bình, khi các danh sách không bị hợp nhất, giảm xuống còn
$$\begin{aligned}
C'_N &= 1 + \frac{N(N - 1)}{2M^2} \approx 1 + \frac{\alpha^2}{2} \qquad\text{(tìm kiếm không thành công)}; \tag{18} \\[4pt]
C_N &= 1 + \frac{N - 1}{2M} \approx 1 + \frac{\alpha}{2} \qquad\text{(tìm kiếm thành công)}; \tag{19}
\end{aligned}$$
Mức cải thiện này so với (15) và (16) là không đủ lớn để đáng phải thay đổi thuật toán.

Mặt khác, Butler Lampson đã nhận xét rằng phần lớn không gian thực sự cần thiết cho các liên kết thực chất có thể được tiết kiệm trong phương pháp nối dây chuyền, nếu ta tránh việc hợp nhất các danh sách. Điều này dẫn đến một thuật toán thú vị được thảo luận trong bài tập 13. Phương pháp của Lampson đưa thêm một bit thẻ (tag bit) vào mỗi mục, và làm cho số lần thăm dò trung bình cần thiết trong một phép tìm kiếm không thành công giảm đi đôi chút, từ (18) xuống còn
$$\left(1 - \frac{1}{M}\right)^N + \frac{N}{M} \approx e^{-\alpha} + \alpha. \tag{18'}$$

Phương pháp nối dây chuyền tách biệt như trong Hình 38 có thể được sử dụng khi $N > M$, nên hiện tượng tràn không phải là một vấn đề nghiêm trọng trong trường hợp đó. Khi các danh sách hợp nhất như trong Hình 40 và Thuật toán C, ta có thể liên kết các phần tử dư thêm vào một kho lưu trữ phụ; L. Guibas đã chứng minh rằng số lần thăm dò trung bình để chèn phần tử thứ $(M + L + 1)$ khi đó là $(L/2M + \frac{1}{4})\bigl((1 + 2/M)^M - 1\bigr) + \frac{1}{2}$. Tuy nhiên, thông thường người ta ưa dùng một sơ đồ thay thế đặt những phần tử đụng độ đầu tiên vào một vùng lưu trữ phụ, chỉ cho phép các danh sách hợp nhất khi vùng phụ này đã đầy; xem bài tập 43.

**Phân giải đụng độ bằng "định địa chỉ mở" (open addressing).** Một cách khác để giải quyết bài toán đụng độ là loại bỏ hoàn toàn các liên kết, chỉ đơn giản xem xét lần lượt từng mục khác nhau của bảng cho đến khi hoặc tìm thấy khóa $K$ hoặc tìm thấy một vị trí trống. Ý tưởng là đề ra một quy tắc nào đó mà theo đó mỗi khóa $K$ xác định một "dãy thăm dò" (probe sequence), tức là một dãy các vị trí bảng sẽ được kiểm tra bất cứ khi nào $K$ được chèn hoặc được tra cứu. Nếu ta bắt gặp một vị trí mở (trống) trong khi đang tìm kiếm $K$, sử dụng dãy thăm dò được xác định bởi $K$, ta có thể kết luận rằng $K$ không có trong bảng, bởi vì cùng dãy thăm dò đó sẽ được thực hiện mỗi

<!-- [Vol. 3 | Book Page 526 | PDF Page 537] -->
<a id="page-526"></a>

khi $K$ được xử lý. Lớp các phương pháp tổng quát này được W. W. Peterson đặt tên là *định địa chỉ mở* (open addressing) [*IBM J. Research & Development* **1** (1957), 130–146].

Sơ đồ định địa chỉ mở đơn giản nhất, được biết đến với tên gọi *thăm dò tuyến tính* (linear probing), sử dụng dãy thăm dò vòng quanh
$$h(K),\; h(K) - 1,\; \dots,\; 0,\; M - 1,\; M - 2,\; \dots,\; h(K) + 1 \tag{20}$$
như trong thuật toán dưới đây.

**Thuật toán L** (*Thăm dò tuyến tính và chèn*). Thuật toán này tìm kiếm trên một bảng $M$ nút, tìm một khóa cho trước $K$. Nếu $K$ không có trong bảng và bảng chưa đầy, $K$ sẽ được chèn vào.

Các nút của bảng được ký hiệu bởi $\text{TABLE}[i]$, với $0 \le i < M$, và chúng thuộc hai loại có thể phân biệt được là *trống* và *đã chiếm chỗ*. Một nút đã chiếm chỗ chứa một khóa, gọi là $\text{KEY}[i]$, và có thể có thêm các trường khác. Một biến phụ $N$ được dùng để theo dõi xem có bao nhiêu nút đã bị chiếm chỗ; biến này được coi là một phần của bảng, và nó được tăng thêm $1$ bất cứ khi nào một khóa mới được chèn vào.

Thuật toán này sử dụng một hàm băm $h(K)$, và nó dùng dãy thăm dò tuyến tính (20) để định địa chỉ bảng. Các sửa đổi đối với dãy đó sẽ được thảo luận ở phần dưới.

- **L1.** [Băm.] Đặt $i \leftarrow h(K)$. (Lúc này $0 \le i < M$.)
- **L2.** [So sánh.] Nếu $\text{TABLE}[i]$ trống, chuyển sang bước L4. Ngược lại, nếu $\text{KEY}[i] = K$, thuật toán kết thúc thành công.
- **L3.** [Tiến tới vị trí tiếp theo.] Đặt $i \leftarrow i - 1$; nếu lúc này $i < 0$, đặt $i \leftarrow i + M$. Quay lại bước L2.
- **L4.** [Chèn.] (Phép tìm kiếm không thành công.) Nếu $N = M - 1$, thuật toán kết thúc với tình trạng tràn. (Thuật toán này coi bảng là đầy khi $N = M - 1$, chứ không phải khi $N = M$; xem bài tập 15.) Ngược lại, đặt $N \leftarrow N + 1$, đánh dấu $\text{TABLE}[i]$ là đã chiếm chỗ, và đặt $\text{KEY}[i] \leftarrow K$. $\blacksquare$

Hình 41 cho thấy điều gì xảy ra khi bảy khóa ví dụ (11) được chèn bằng Thuật toán L, sử dụng các mã băm tương ứng $2, 7, 1, 8, 2, 8, 1$: Ba khóa cuối cùng, `FEM`, `SEKS`, và `SYV`, đã bị dịch chuyển khỏi vị trí ban đầu $h(K)$ của chúng.

![Hình 41. Định địa chỉ mở tuyến tính.](../../assets/vol3/fig41_linear_open_addressing.png)

**Hình 41.** Định địa chỉ mở tuyến tính.

<!-- [Vol. 3 | Book Page 527 | PDF Page 538] -->
<a id="page-527"></a>

**Chương trình L** (*Thăm dò tuyến tính và chèn*). Chương trình này xử lý các khóa dài trọn một từ máy; nhưng một khóa bằng $0$ không được phép, bởi vì giá trị $0$ được dùng để báo hiệu một vị trí trống trong bảng. (Một cách khác, ta có thể yêu cầu các khóa không âm, và cho các vị trí trống chứa $-1$.) Kích thước bảng $M$ được giả thiết là số nguyên tố, và $\text{TABLE}[i]$ được lưu trữ tại ô nhớ $\texttt{TABLE} + i$ với $0 \le i < M$. Để tăng tốc trong vòng lặp trong, ô nhớ $\texttt{TABLE} - 1$ được giả thiết là chứa $0$. Ô nhớ `VACANCIES` được giả thiết là chứa giá trị $M - 1 - N$; và $\text{rA} \equiv K$, $\text{rI1} \equiv i$.

Để tăng tốc vòng lặp trong của chương trình này, phép kiểm tra "$i < 0$" đã được đưa ra khỏi vòng lặp sao cho chỉ còn lại những phần cốt yếu của các bước L2 và L3. Tổng thời gian chạy cho pha tìm kiếm tính ra là $(7C + 9E + 21 - 4S)u$, và phép chèn sau một lần tìm kiếm không thành công cộng thêm $8u$ nữa.

```mixal
01  START LDX  K                  1         L1. Băm.
02        ENTA 0                  1
03        DIV  =M=                1
04        STX  *+1(0:2)           1
05        ENT1 *                  1         i <- h(K).
06        LDA  K                  1
07        JMP  2F                 1
08  8H    INC1 M+1                E         L3. Tiến tới vị trí tiếp theo.
09  3H    DEC1 1                  C + E - 1 i <- i - 1.
10  2H    CMPA TABLE,1            C + E     L2. So sánh.
11        JE   SUCCESS            C + E     Thoát nếu K = KEY[i].
12        LDX  TABLE,1            C + E - S
13        JXNZ 3B                 C + E - S Tới L3 nếu TABLE[i] khác rỗng.
14        J1N  8B                 E + 1 - S Tới L3 với i <- M nếu i = -1.
15  4H    LDX  VACANCIES          1 - S     L4. Chèn.
16        JXZ  OVERFLOW           1 - S     Thoát báo tràn nếu N = M - 1.
17        DECX 1                  1 - S
18        STX  VACANCIES          1 - S     Tăng N thêm 1.
19        STA  TABLE,1            1 - S     TABLE[i] <- K.  ■
```

Giống như trong Chương trình C, biến $C$ ký hiệu số lần thăm dò, và $S$ cho biết phép tìm kiếm có thành công hay không. Ta có thể bỏ qua biến $E$, biến này chỉ bằng $1$ nếu một lần thăm dò giả vào $\text{TABLE}[-1]$ được thực hiện, bởi vì giá trị trung bình của nó là $(C - 1)/M$.

Kinh nghiệm với phương pháp thăm dò tuyến tính cho thấy thuật toán hoạt động tốt cho đến khi bảng bắt đầu đầy; nhưng rốt cuộc quá trình sẽ chậm lại, với những cuộc tìm kiếm kéo dài lê thê ngày càng trở nên thường xuyên hơn. Lý do của hành vi này có thể hiểu được bằng cách xét bảng băm giả định sau đây trong đó $M = 19$ và $N = 9$:

![Bảng băm giả định (21)](../../assets/vol3/fig_p527_eq21.png)

Các ô vuông tô bóng biểu diễn các vị trí đã bị chiếm chỗ. Khóa tiếp theo $K$ được chèn vào bảng sẽ đi vào một trong mười chỗ trống, nhưng các chỗ trống này không có khả năng được chọn ngang nhau; thực tế, $K$ sẽ được chèn vào vị trí $11$ nếu $11 \le h(K) \le 15$, trong khi nó

<!-- [Vol. 3 | Book Page 528 | PDF Page 539] -->
<a id="page-528"></a>

sẽ chỉ rơi vào vị trí $8$ nếu $h(K) = 8$. Do đó vị trí $11$ có khả năng được chọn cao gấp năm lần vị trí $8$; các danh sách dài có xu hướng mọc dài thêm nữa.

Bản thân hiện tượng này chưa đủ để giải thích cho hành vi tương đối kém của thăm dò tuyến tính, bởi vì một điều tương tự cũng xảy ra trong Thuật toán C. (Một danh sách có độ dài $4$ có khả năng dài thêm cao gấp bốn lần một danh sách có độ dài $1$ trong Thuật toán C.) Vấn đề thực sự xảy ra khi một ô như $4$ hoặc $16$ bị chiếm chỗ trong (21); khi đó hai danh sách riêng biệt bị *gộp lại*, trong khi các danh sách ở Thuật toán C không bao giờ dài thêm quá một bước tại mỗi thời điểm. Hệ quả là hiệu năng của thăm dò tuyến tính suy giảm nhanh chóng khi $N$ tiến gần tới $M$.

Ở phần sau của mục này ta sẽ chứng minh rằng số lần thăm dò trung bình cần thiết bởi Thuật toán L xấp xỉ bằng
$$\begin{aligned}
C'_N &\approx \frac{1}{2}\left(1 + \left(\frac{1}{1 - \alpha}\right)^2\right) && \text{(tìm kiếm không thành công)}; \tag{22} \\[4pt]
C_N &\approx \frac{1}{2}\left(1 + \frac{1}{1 - \alpha}\right) && \text{(tìm kiếm thành công)}, \tag{23}
\end{aligned}$$
trong đó $\alpha = N/M$ là hệ số tải của bảng. Do đó Chương trình L nhanh gần bằng Chương trình C, khi bảng đầy dưới $75$ phần trăm, bất chấp thực tế là Chương trình C xử lý các khóa ngắn một cách phi thực tế. Mặt khác, khi $\alpha$ tiến gần tới $1$, điều tốt đẹp nhất ta có thể nói về Chương trình L là nó vẫn chạy được, chậm mà chắc. Thực vậy, khi $N = M - 1$, chỉ còn đúng một chỗ trống trong bảng, nên số lần thăm dò trung bình trong một phép tìm kiếm không thành công là $(M + 1)/2$; ta cũng sẽ chứng minh rằng số lần thăm dò trung bình trong một phép tìm kiếm thành công xấp xỉ bằng $\sqrt{\pi M/8}$ khi bảng đầy.

Hiện tượng dồn ứ (pileup) làm cho thăm dò tuyến tính trở nên tốn kém trên một bảng gần đầy càng trở nên trầm trọng hơn khi sử dụng phép băm chia, nếu các giá trị khóa liên tiếp $\{K, K + 1, K + 2, \dots\}$ có khả năng xuất hiện cao, bởi vì những khóa này sẽ có các mã băm liên tiếp nhau. Phép băm nhân sẽ phá vỡ các cụm này một cách thỏa đáng.

Một cách khác để bảo vệ chống lại vấn đề mã băm liên tiếp là đặt $i \leftarrow i - c$ ở bước L3, thay vì $i \leftarrow i - 1$. Bất kỳ giá trị dương nào của $c$ đều dùng được, miễn là nó *nguyên tố cùng nhau* với $M$, bởi vì dãy thăm dò sẽ vẫn kiểm tra mọi vị trí của bảng trong trường hợp này. Một thay đổi như vậy sẽ làm cho Chương trình L chậm đi một chút, do phép kiểm tra $i < 0$. Việc giảm đi $c$ thay vì $1$ sẽ không làm thay đổi hiện tượng dồn ứ, bởi vì các nhóm bản ghi cách nhau một khoảng $c$ sẽ vẫn được hình thành; các phương trình (22) và (23) sẽ vẫn áp dụng được. Nhưng sự xuất hiện của các khóa liên tiếp $\{K, K + 1, K + 2, \dots\}$ giờ đây thực sự sẽ trở thành một sự trợ giúp thay vì một sự cản trở.

Mặc dù một giá trị cố định của $c$ không làm giảm hiện tượng dồn ứ, ta có thể cải thiện tình hình một cách tốt đẹp bằng việc cho $c$ phụ thuộc vào $K$. Ý tưởng này dẫn đến một sửa đổi quan trọng đối với Thuật toán L, được giới thiệu lần đầu tiên bởi Guy de Balbine [Luận án Tiến sĩ, Calif. Inst. of Technology (1968), 149–150]:

**Thuật toán D** (*Định địa chỉ mở với băm kép*). Thuật toán này gần như giống hệt Thuật toán L, nhưng nó thăm dò bảng theo một cách hơi khác một chút bằng việc sử dụng hai hàm băm $h_1(K)$ và $h_2(K)$. Như thường lệ, $h_1(K)$ tạo ra một giá trị nằm giữa $0$ và $M - 1$, tính cả hai đầu mút; nhưng $h_2(K)$ phải tạo ra một giá trị nằm giữa

<!-- [Vol. 3 | Book Page 529 | PDF Page 540] -->
<a id="page-529"></a>

$1$ và $M - 1$ mà *nguyên tố cùng nhau* với $M$. (Ví dụ, nếu $M$ là số nguyên tố, $h_2(K)$ có thể là bất kỳ giá trị nào từ $1$ đến $M - 1$; hoặc nếu $M = 2^m$, $h_2(K)$ có thể là bất kỳ giá trị *lẻ* nào giữa $1$ và $2^m - 1$.)
- **D1.** [Băm lần một.] Đặt $i \leftarrow h_1(K)$.
- **D2.** [Thăm dò lần đầu.] Nếu $\text{TABLE}[i]$ trống, chuyển sang bước D6. Ngược lại, nếu $\text{KEY}[i] = K$, thuật toán kết thúc thành công.
- **D3.** [Băm lần hai.] Đặt $c \leftarrow h_2(K)$.
- **D4.** [Tiến tới vị trí tiếp theo.] Đặt $i \leftarrow i - c$; nếu lúc này $i < 0$, đặt $i \leftarrow i + M$.
- **D5.** [So sánh.] Nếu $\text{TABLE}[i]$ trống, chuyển sang bước D6. Ngược lại, nếu $\text{KEY}[i] = K$, thuật toán kết thúc thành công. Ngược lại, quay lại bước D4.
- **D6.** [Chèn.] Nếu $N = M - 1$, thuật toán kết thúc với tình trạng tràn. Ngược lại, đặt $N \leftarrow N + 1$, đánh dấu $\text{TABLE}[i]$ là đã chiếm chỗ, và đặt $\text{KEY}[i] \leftarrow K$. $\blacksquare$

Một số khả năng đã được đề xuất để tính $h_2(K)$. Nếu $M$ là số nguyên tố và $h_1(K) = K \bmod M$, ta có thể đặt $h_2(K) = 1 + \bigl(K \bmod (M - 1)\bigr)$; nhưng vì $M - 1$ là số chẵn, sẽ tốt hơn nếu đặt $h_2(K) = 1 + \bigl(K \bmod (M - 2)\bigr)$. Điều này gợi ý việc chọn $M$ sao cho $M$ và $M - 2$ là "cặp số nguyên tố sinh đôi" như $1021$ và $1019$. Một cách khác, ta có thể đặt $h_2(K) = 1 + \bigl(\lfloor K/M \rfloor \bmod (M - 2)\bigr)$, bởi vì thương số $\lfloor K/M \rfloor$ có thể đang có sẵn trong một thanh ghi như một sản phẩm phụ của quá trình tính $h_1(K)$.

Nếu $M = 2^m$ và ta đang dùng phương pháp băm nhân, $h_2(K)$ có thể được tính đơn giản bằng cách dịch trái thêm $m$ bit nữa và "OR thêm" một bit $1$, sao cho chuỗi lệnh trong (5) sẽ được tiếp nối bởi
$$\begin{array}{lll}
\texttt{ENTA} & \texttt{0} & \text{Xóa rA.} \\
\texttt{SLB} & m & \text{Dịch rAX } m \text{ bit sang trái.} \\
\texttt{OR} & \texttt{=1=} & \text{rA} \leftarrow \text{rA} \vee 1.
\end{array} \tag{24}$$
Cách này nhanh hơn phương pháp chia.

Trong mỗi kỹ thuật được gợi ý ở trên, $h_1(K)$ và $h_2(K)$ về cơ bản là độc lập với nhau, theo nghĩa là các khóa khác nhau sẽ mang lại cùng giá trị cho cả $h_1$ lẫn $h_2$ với xác suất xấp xỉ tỷ lệ với $1/M^2$ thay vì với $1/M$. Các thử nghiệm thực nghiệm cho thấy hành vi của Thuật toán D với các hàm băm độc lập về bản chất không thể phân biệt được với số lần thăm dò cần thiết nếu các khóa được chèn ngẫu nhiên vào bảng; hầu như không có hiện tượng "dồn ứ" hay "tụ cụm" (clustering) như trong Thuật toán L.

Cũng có thể cho $h_2(K)$ phụ thuộc vào $h_1(K)$, như Gary Knott đã đề xuất vào năm 1968; chẳng hạn, nếu $M$ là số nguyên tố ta có thể đặt
$$h_2(K) = \begin{cases}
1, & \text{nếu } h_1(K) = 0; \\
M - h_1(K), & \text{nếu } h_1(K) > 0.
\end{cases} \tag{25}$$
Cách này sẽ nhanh hơn việc thực hiện thêm một phép chia nữa, nhưng ta sẽ thấy rằng nó thực sự gây ra một mức độ *tụ cụm thứ cấp* (secondary clustering) nhất định, đòi hỏi nhiều lần thăm dò hơn đôi chút do làm tăng khả năng hai hay nhiều khóa sẽ đi theo cùng một đường. Các công thức được suy ra dưới đây có thể được dùng để xác định xem phần thời gian băm tiết kiệm được có vượt trội hơn phần thời gian thăm dò bị mất thêm hay không.

<!-- [Vol. 3 | Book Page 530 | PDF Page 541] -->
<a id="page-530"></a>

Hai Thuật toán L và D rất giống nhau, tuy nhiên vẫn có đủ những điểm khác biệt khiến cho việc so sánh thời gian chạy của các chương trình `MIX` tương ứng trở nên rất bổ ích.

**Chương trình D** (*Định địa chỉ mở với băm kép*). Vì chương trình này về cơ bản giống Chương trình L, nó được trình bày mà không kèm chú thích. $\text{rI2} \equiv c - 1$.

```mixal
01  START LDX  K            1       15  3H  DEC1 1,2          C - 1
02        ENTA 0            1       16      J1NN *+2          C - 1
03        DIV  =M=          1       17      INC1 M            B
04        STX  *+1(0:2)     1       18      CMPA TABLE,1      C - 1
05        ENT1 *            1       19      JE   SUCCESS      C - 1
06        LDX  TABLE,1      1       20      LDX  TABLE,1      C - 1 - S2
07        CMPX K            1       21      JXNZ 3B           C - 1 - S2
08        JE   SUCCESS      1       22  4H  LDX  VACANCIES    1 - S
09        JXZ  4F           1 - S1  23      JXZ  OVERFLOW     1 - S
10        SRAX 5            A - S1  24      DECX 1            1 - S
11        DIV  =M-2=        A - S1  25      STX  VACANCIES    1 - S
12        STX  *+1(0:2)     A - S1  26      LDA  K            1 - S
13        ENT2 *            A - S1  27      STA  TABLE,1      1 - S  ■
14        LDA  K            A - S1
```

Các số đếm tần suất $A, C, S1, S2$ trong chương trình này có cách diễn giải tương tự như trong Chương trình C ở trên. Biến còn lại $B$ trung bình sẽ vào khoảng $(C - 1)/2$. (Nếu ta hạn chế miền giá trị của $h_2(K)$ trong khoảng, giả sử, $1 \le h_2(K) \le M/2$, thì $B$ sẽ chỉ vào khoảng $(C - 1)/4$; sự gia tăng tốc độ này nhiều khả năng sẽ *không* bị triệt tiêu bởi một sự gia tăng đáng kể nào về số lần thăm dò.) Khi có $N = \alpha M$ khóa trong bảng, giá trị trung bình của $A$ tất nhiên là $\alpha$ trong một phép tìm kiếm không thành công, và $A = 1$ trong một phép tìm kiếm thành công. Giống như trong Thuật toán C, giá trị trung bình của $S1$ trong một phép tìm kiếm thành công là $1 - \frac{1}{2}\bigl((N - 1)/M\bigr) \approx 1 - \frac{1}{2}\alpha$. Số lần thăm dò trung bình rất khó xác định chính xác, nhưng các thử nghiệm thực nghiệm cho thấy sự phù hợp tốt với các công thức được suy ra dưới đây cho phương pháp "thăm dò đều" (uniform probing), cụ thể là
$$\begin{aligned}
C'_N &= \frac{M + 1}{M + 1 - N} \approx (1 - \alpha)^{-1} && \text{(tìm kiếm không thành công)}, \tag{26} \\[4pt]
C_N &= \frac{M + 1}{N}(H_{M+1} - H_{M+1-N}) \approx -\alpha^{-1}\ln(1 - \alpha) && \text{(tìm kiếm thành công)}, \tag{27}
\end{aligned}$$
khi $h_1(K)$ và $h_2(K)$ độc lập với nhau. Khi $h_2(K)$ phụ thuộc vào $h_1(K)$ như trong (25), hiện tượng tụ cụm thứ cấp làm cho (26) và (27) tăng lên thành
$$\begin{aligned}
C'_N &= \frac{M + 1}{M + 1 - n} - \frac{N}{M + 1} + H_{M+1} - H_{M+1-N} + O(M^{-1}) \\
&\approx (1 - \alpha)^{-1} - \alpha - \ln(1 - \alpha); \tag{28} \\[4pt]
C_N &= 1 + H_{M+1} - H_{M+1-N} - \frac{N}{2(M + 1)} - (H_{M+1} - H_{M+1-N})/N + O(N^{-1}) \\
&\approx 1 - \ln(1 - \alpha) - \tfrac{1}{2}\alpha. \tag{29}
\end{aligned}$$
(Xem bài tập 44.) Lưu ý rằng khi bảng trở nên đầy, các giá trị này của $C_N$ tiến tới $H_{M+1} - 1$ và $H_{M+1} - \frac{1}{2}$, một cách tương ứng, khi $N = M$; kết quả này tốt hơn nhiều so với những gì ta quan sát được ở Thuật toán L, nhưng không tốt bằng trong các phương pháp nối dây chuyền.

<!-- [Vol. 3 | Book Page 531 | PDF Page 542] -->
<a id="page-531"></a>

![Hình 42. Thời gian chạy cho phép tìm kiếm thành công bằng ba sơ đồ định địa chỉ mở.](../../assets/vol3/fig42_open_addressing_running_time.png)

**Hình 42.** Thời gian chạy cho phép tìm kiếm thành công bằng ba sơ đồ định địa chỉ mở.

Vì mỗi lần thăm dò mất ít thời gian hơn một chút trong Thuật toán L, phương pháp băm kép chỉ có lợi thế khi bảng trở nên đầy. Hình 42 so sánh thời gian chạy trung bình của Chương trình L, Chương trình D, và một Chương trình D cải biên có liên quan đến tụ cụm thứ cấp, thay thế phép tính $h_2(K)$ khá chậm ở các dòng 10–13 bằng ba lệnh sau đây:
$$\begin{array}{lll}
\texttt{ENN2} & \texttt{1-M,1} & c \leftarrow M - i. \\
\texttt{J1NZ} & \texttt{*+2} & \\
\texttt{ENT2} & \texttt{0} & \text{Nếu } i = 0, c \leftarrow 1.
\end{array} \tag{30}$$
Chương trình D mất tổng cộng $8C + 19A + B + 26 - 13S - 17S1$ đơn vị thời gian; cải biên (30) tiết kiệm được khoảng $15(A - S1) \approx 7.5\alpha$ đơn vị trong số này đối với một phép tìm kiếm thành công. Trong trường hợp này, tụ cụm thứ cấp được ưa chuộng hơn so với băm kép độc lập.

Trên một máy tính nhị phân, ta có thể tăng tốc việc tính $h_2(K)$ theo một cách khác, nếu $M$ là số nguyên tố lớn hơn, chẳng hạn, $512$, bằng cách thay thế các dòng 10–13 bởi
$$\begin{array}{lll}
\texttt{AND} & \texttt{=511=} & \text{rA} \leftarrow \text{rA} \bmod 512. \\
\texttt{STA} & \texttt{*+1(0:2)} & \\
\texttt{ENT2} & \texttt{*} & c \leftarrow \text{rA} + 1.
\end{array} \tag{31}$$
Ý tưởng này (do Bell và Kaman đề xuất, *CACM* **13** (1970), 675–677, những người đã khám phá ra Thuật toán D một cách độc lập) tránh được hiện tượng tụ cụm thứ cấp mà không phải chịu chi phí của một phép chia nữa.

Nhiều dãy thăm dò khác đã được đề xuất như những cải tiến cho Thuật toán L, nhưng dường như không có dãy nào vượt trội hơn Thuật toán D ngoại trừ có chăng là phương pháp được mô tả trong bài tập 20.

Bằng cách sử dụng thứ tự tương đối của các khóa, ta có thể giảm thời gian chạy trung bình cho các phép tìm kiếm không thành công bằng Thuật toán L hoặc D xuống bằng thời gian chạy trung bình cho phép tìm kiếm thành công; xem bài tập 66. Kỹ thuật này có thể rất quan trọng trong những ứng dụng mà các phép tìm kiếm không thành công diễn ra phổ biến; chẳng hạn, $\TeX$ sử dụng một thuật toán như vậy khi tìm kiếm các trường hợp ngoại lệ cho các quy tắc gạch nối tách từ của nó.

<!-- [Vol. 3 | Book Page 532 | PDF Page 543] -->
<a id="page-532"></a>

![Hình 43. Số lần một trình biên dịch thường tìm kiếm tên các biến. Các tên được liệt kê từ trái sang phải theo thứ tự xuất hiện lần đầu tiên của chúng.](../../assets/vol3/fig43_compiler_variable_searches.png)

**Hình 43.** Số lần một trình biên dịch thường tìm kiếm tên các biến. Các tên được liệt kê từ trái sang phải theo thứ tự xuất hiện lần đầu tiên của chúng.

**Biến thể của Brent.** Richard P. Brent đã khám phá ra một cách sửa đổi Thuật toán D sao cho thời gian tìm kiếm thành công trung bình vẫn bị chặn khi bảng trở nên đầy. Phương pháp của ông [*CACM* **16** (1973), 105–109] dựa trên thực tế là các phép tìm kiếm thành công phổ biến hơn nhiều so với các phép chèn trong nhiều ứng dụng; do đó ông đề xuất thực hiện nhiều công việc hơn khi chèn một phần tử, di chuyển các bản ghi nhằm làm giảm thời gian truy hồi kỳ vọng.

Ví dụ, Hình 43 cho thấy số lần mỗi định danh thực sự được tìm thấy xuất hiện trong một thủ tục PL/I điển hình. Dữ liệu này chỉ ra rằng một trình biên dịch PL/I sử dụng bảng băm để theo dõi tên các biến sẽ tra cứu nhiều tên trong số đó từ năm lần trở lên nhưng chỉ chèn chúng đúng một lần. Tương tự, Bell và Kaman nhận thấy rằng một trình biên dịch COBOL đã sử dụng thuật toán bảng ký hiệu của nó $10988$ lần trong khi biên dịch một chương trình, nhưng chỉ thực hiện $735$ phép chèn vào bảng; tức là trung bình có khoảng $14$ lần tìm kiếm thành công cho mỗi lần tìm kiếm không thành công. Đôi khi một bảng thực sự chỉ được tạo ra đúng một lần (chẳng hạn, một bảng các mã lệnh tượng trưng trong một trình hợp dịch), và sau đó chỉ được sử dụng thuần túy cho việc truy hồi.

Ý tưởng của Brent là thay đổi quá trình chèn trong Thuật toán D như sau. Giả sử một phép tìm kiếm không thành công đã thăm dò các vị trí $p_0, p_1, \dots, p_{t-1}, p_t$, trong đó $p_j = \bigl(h_1(K) - jh_2(K)\bigr) \bmod M$ và $\text{TABLE}[p_t]$ trống. Nếu $t \le 1$, ta chèn $K$ vào vị trí $p_t$ như thường lệ; nhưng nếu $t \ge 2$, ta tính $c_0 = h_2(K_0)$, trong đó $K_0 = \text{KEY}[p_0]$, và xem liệu $\text{TABLE}[(p_0 - c_0) \bmod M]$ có trống hay không. Nếu trống, ta đặt nó bằng $\text{TABLE}[p_0]$ rồi sau đó chèn $K$ vào vị trí $p_0$. Việc này làm tăng thời gian truy hồi đối với $K_0$ thêm một bước, nhưng lại làm giảm thời gian truy hồi đối với $K$ đi $t \ge 2$ bước, nên xét tổng thể nó mang lại một sự cải thiện ròng. Tương tự, nếu $\text{TABLE}[(p_0 - c_0) \bmod M]$ đã bị chiếm chỗ và $t \ge 3$, ta thử $\text{TABLE}[(p_0 - 2c_0) \bmod M]$; nếu vị trí đó cũng đầy, ta tính $c_1 = h_2(\text{KEY}[p_1])$ và thử $\text{TABLE}[(p_0 - c_1) \bmod M]$; v.v. Tổng quát, đặt $c_j = h_2(\text{KEY}[p_j])$ và

<!-- [Vol. 3 | Book Page 533 | PDF Page 544] -->
<a id="page-533"></a>

$p_{j,k} = (p_j - k c_j) \bmod M$; nếu ta đã thấy $\text{TABLE}[p_{j,k}]$ bị chiếm chỗ với mọi chỉ số $j$ và $k$ sao cho $j + k < r$, và nếu $t \ge r + 1$, ta xem xét $\text{TABLE}[p_{0,r}], \text{TABLE}[p_{1,r-1}], \dots, \text{TABLE}[p_{r-1,1}]$. Nếu chỗ trống đầu tiên xuất hiện tại vị trí $p_{j,r-j}$, ta đặt $\text{TABLE}[p_{j,r-j}] \leftarrow \text{TABLE}[p_j]$ và chèn $K$ vào vị trí $p_j$.

Phân tích của Brent chỉ ra rằng số lần thăm dò trung bình cho mỗi phép tìm kiếm thành công giảm xuống các mức được hiển thị trên Hình 44, ở trang 545, với giá trị cực đại vào khoảng $2.49$.

Số lần thăm dò $t+1$ trong một phép tìm kiếm không thành công không được giảm bớt bởi biến thể của Brent; nó vẫn giữ nguyên ở mức được chỉ ra bởi Công thức (26), tiến tới $\frac{1}{2}(M + 1)$ khi bảng trở nên đầy. Số lần trung bình cần phải tính $h_2$ trên mỗi phép chèn là $\alpha^2 + \alpha^5 + \frac{1}{3}\alpha^6 + \cdots$, theo phân tích của Brent, rốt cuộc tiến tới $\Theta(\sqrt{M})$; và số lượng vị trí bảng bổ sung được thăm dò trong khi quyết định cách thức thực hiện phép chèn là khoảng $\alpha^2 + \alpha^4 + \frac{4}{3}\alpha^5 + \alpha^6 + \cdots$.

E. G. Mallach [*Comp. J.* **20** (1977), 137–140] đã thử nghiệm với các tinh chỉnh trên biến thể của Brent, và những kết quả sâu hơn nữa đã được thu nhận bởi Gaston H. Gonnet và J. Ian Munro [*SICOMP* **8** (1979), 463–478].

### Phép xóa.

Nhiều lập trình viên máy tính đặt niềm tin rất lớn vào các thuật toán, và họ ngạc nhiên khi phát hiện ra rằng *cách hiển nhiên để xóa các bản ghi khỏi một bảng băm lại không hoạt động*. Chẳng hạn, nếu ta cố xóa khóa `EN` khỏi Hình 41, ta không thể chỉ đơn giản đánh dấu vị trí bảng đó là trống, bởi vì một khóa khác là `FEM` sẽ bất ngờ bị lãng quên! (Hãy nhớ lại rằng cả `EN` lẫn `FEM` đều băm vào cùng một vị trí. Khi tra `FEM`, ta sẽ gặp một chỗ trống, báo hiệu một phép tìm kiếm không thành công.) Một vấn đề tương tự cũng xảy ra với Thuật toán C, do sự hợp nhất của các danh sách; hãy thử hình dung việc xóa cả `TO` lẫn `FIRE` khỏi Hình 40.

Nhìn chung, ta có thể xử lý các phép xóa bằng cách đặt một giá trị mã đặc biệt vào ô tương ứng, sao cho có ba loại mục bảng: trống (empty), đã chiếm chỗ (occupied), và đã xóa (deleted). Khi tìm kiếm một khóa, ta cần nhảy qua các ô đã xóa, coi như thể chúng đang bị chiếm chỗ. Nếu phép tìm kiếm không thành công, khóa có thể được chèn vào thay thế cho vị trí đã xóa hoặc vị trí trống đầu tiên bắt gặp.

Nhưng ý tưởng này chỉ khả thi khi các phép xóa rất hiếm khi xảy ra, bởi vì các mục của bảng không bao giờ trở lại trạng thái trống nữa một khi chúng đã từng bị chiếm chỗ. Sau một chuỗi dài các phép chèn và xóa lặp đi lặp lại, tất cả các chỗ trống rốt cuộc sẽ biến mất, và mọi phép tìm kiếm không thành công sẽ mất $M$ lần thăm dò! Hơn nữa, thời gian cho mỗi lần thăm dò sẽ tăng lên, bởi vì ta sẽ phải kiểm tra xem liệu $i$ đã quay trở lại giá trị xuất phát của nó ở bước D4 hay chưa; và số lần thăm dò trong một phép tìm kiếm thành công sẽ trôi dần lên phía trên từ $C_N$ tới $C'_N$.

Khi phương pháp thăm dò tuyến tính đang được sử dụng (Thuật toán L), ta có thể thực hiện các phép xóa theo một cách tránh được tình cảnh đáng buồn như vậy, nếu ta sẵn lòng làm thêm một số công việc cho phép xóa.

**Thuật toán R** (*Xóa với thăm dò tuyến tính*). Giả sử rằng một bảng băm mở đã được xây dựng bằng Thuật toán L, thuật toán này xóa bản ghi khỏi một vị trí cho trước $\text{TABLE}[i]$.

- **R1.** [Làm trống một ô.] Đánh dấu $\text{TABLE}[i]$ là trống, và đặt $j \leftarrow i$.

<!-- [Vol. 3 | Book Page 534 | PDF Page 545] -->
<a id="page-534"></a>

- **R2.** [Giảm $i$.] Đặt $i \leftarrow i - 1$, và nếu việc này làm cho $i$ âm thì đặt $i \leftarrow i + M$.
- **R3.** [Kiểm tra $\text{TABLE}[i]$.] Nếu $\text{TABLE}[i]$ trống, thuật toán kết thúc. Ngược lại, đặt $r \leftarrow h(\text{KEY}[i])$, tức địa chỉ băm ban đầu của khóa hiện đang lưu tại vị trí $i$. Nếu $i \le r < j$ hoặc nếu $r < j < i$ hoặc $j < i \le r$ (nói cách khác, nếu $r$ nằm theo chu trình giữa $i$ và $j$), quay lại bước R2.
- **R4.** [Di chuyển một bản ghi.] Đặt $\text{TABLE}[j] \leftarrow \text{TABLE}[i]$, và quay lại bước R2. $\blacksquare$

Bài tập 22 chỉ ra rằng thuật toán này không gây ra sự suy giảm nào về hiệu năng; nói cách khác, số lần thăm dò trung bình được dự đoán trong các Công thức (22) và (23) sẽ vẫn giữ nguyên như cũ. (Một kết quả yếu hơn đối với phép chèn cây đã được chứng minh trong Định lý 6.2.2H.) Nhưng tính hợp lệ của Thuật toán R phụ thuộc nặng nề vào thực tế là ta đang dùng thăm dò tuyến tính, và không thể có một thủ tục xóa tương tự nào để dùng với Thuật toán D. Thời gian chạy trung bình của Thuật toán R được phân tích trong bài tập 64.

Tất nhiên, khi phương pháp nối dây chuyền được sử dụng với các danh sách riêng biệt cho mỗi giá trị băm khả dĩ, việc xóa không gây ra vấn đề gì bởi vì nó chỉ đơn giản là phép xóa khỏi một danh sách tuyến tính liên kết. Việc xóa với Thuật toán C được thảo luận trong bài tập 23.

Thuật toán R có thể làm di chuyển một số mục bảng, và điều này là không mong muốn nếu chúng đang được trỏ tới từ một nơi khác. Một hướng tiếp cận khác đối với các phép xóa có thể thực hiện được bằng cách điều chỉnh một số ý tưởng dùng trong thu gom rác (xem Mục 2.3.5): Ta có thể lưu một biến đếm tham chiếu cùng với mỗi khóa cho biết có bao nhiêu khóa khác đụng độ với nó; khi đó ta có thể chuyển đổi các ô không bị chiếm chỗ về trạng thái trống khi số tham chiếu của chúng giảm xuống bằng không. Một cách khác, ta có thể duyệt qua toàn bộ bảng bất cứ khi nào có quá nhiều mục đã xóa tích tụ lại, đổi tất cả các vị trí không bị chiếm chỗ thành trống rồi sau đó tra cứu lại tất cả các khóa còn lại, nhằm xem những vị trí không bị chiếm chỗ nào vẫn cần trạng thái "đã xóa". Các thủ tục này, vốn tránh được việc tái định vị và hoạt động được với bất kỳ kỹ thuật băm nào, ban đầu được đề xuất bởi T. Gunji và E. Goto [*J. Information Proc.* **3** (1980), 1–12].

### \*Phân tích các thuật toán.

Việc biết được hành vi trung bình của một phương pháp băm là đặc biệt quan trọng, bởi vì ta đã cam kết đặt niềm tin vào các quy luật xác suất bất cứ khi nào ta thực hiện băm. Trường hợp xấu nhất của những thuật toán này tồi tệ đến mức gần như không tưởng tượng nổi, cho nên ta cần được trấn an rằng hành vi trung bình là rất tốt.

Trước khi đi vào phân tích thăm dò tuyến tính, v.v., ta hãy xét một mô hình xấp xỉ của tình huống này, gọi là *thăm dò đều* (uniform probing). Trong mô hình này, vốn được đề xuất bởi W. W. Peterson [*IBM J. Research & Development* **1** (1957), 135–136], ta giả thiết rằng mỗi khóa được đặt vào một vị trí hoàn toàn ngẫu nhiên của bảng, sao cho mỗi cấu hình trong số $\binom{M}{N}$ cấu hình khả dĩ gồm $N$ ô đã chiếm chỗ và $M - N$ ô trống đều có khả năng xảy ra như nhau. Mô hình này bỏ qua mọi hiệu ứng của sự tụ cụm sơ cấp hay thứ cấp; việc chiếm chỗ của mỗi ô trong bảng về cơ bản là độc lập với tất cả các ô khác. Khi đó, xác suất để cần đúng $r$ lần thăm dò khi chèn phần tử thứ $(N+1)$ là số lượng cấu hình trong đó $r-1$ ô cho trước đã bị chiếm chỗ và một ô khác thì trống, chia cho $\binom{M}{N}$, tức là

$$P_r = \binom{M - r}{N - r + 1} \bigg/ \binom{M}{N};$$

<!-- [Vol. 3 | Book Page 535 | PDF Page 546] -->
<a id="page-535"></a>

do đó số lần thăm dò trung bình đối với thăm dò đều là

$$\begin{aligned}
C'_N = \sum_{r=1}^M r P_r &= M + 1 - \sum_{r=1}^M (M + 1 - r) P_r \\
&= M + 1 - \sum_{r=1}^M (M + 1 - r) \binom{M - r}{M - N - 1} \bigg/ \binom{M}{N} \\
&= M + 1 - \sum_{r=1}^M (M - N) \binom{M + 1 - r}{M - N} \bigg/ \binom{M}{N} \\
&= M + 1 - (M - N) \binom{M + 1}{M - N + 1} \bigg/ \binom{M}{N} \\
&= M + 1 - (M - N) \frac{M + 1}{M - N + 1} = \frac{M + 1}{M - N + 1}, \quad \text{với } 1 \le N < M.
\end{aligned} \tag{32}$$

(Thực chất ta đã giải bài toán tương tự trong mối liên hệ với việc lấy mẫu ngẫu nhiên, ở bài tập 3.4.2–5.) Đặt $\alpha = N/M$, công thức chính xác này cho $C'_N$ xấp xỉ bằng

$$\frac{1}{1 - \alpha} = 1 + \alpha + \alpha^2 + \alpha^3 + \cdots, \tag{33}$$

một chuỗi có cách diễn giải trực giác đại khái như sau: Với xác suất $\alpha$ ta cần nhiều hơn một lần thăm dò, với xác suất $\alpha^2$ ta cần nhiều hơn hai lần, v.v. Số lần thăm dò trung bình tương ứng cho một phép tìm kiếm thành công là

$$\begin{aligned}
C_N = \frac{1}{N} \sum_{k=0}^{N-1} C'_k &= \frac{M + 1}{N} \left( \frac{1}{M + 1} + \frac{1}{M} + \cdots + \frac{1}{M - N + 2} \right) \\
&= \frac{M + 1}{N} (H_{M+1} - H_{M-N+1}) \approx \frac{1}{\alpha} \ln \frac{1}{1 - \alpha}.
\end{aligned} \tag{34}$$

Như đã nhận xét ở trên, các thử nghiệm sâu rộng cho thấy Thuật toán D với hai hàm băm độc lập về cơ bản hành xử giống như thăm dò đều, xét trên mọi mục đích thực tế. Thực vậy, băm kép tương đương tiệm cận với thăm dò đều, tại giới hạn khi $M \to \infty$ (xem bài tập 70).

Điều này khép lại phần phân tích của chúng ta về thăm dò đều. Để nghiên cứu thăm dò tuyến tính và các kiểu phân giải đụng độ khác, ta cần thiết lập lý thuyết theo một cách khác, thực tế hơn. Mô hình xác suất mà ta sẽ sử dụng cho mục đích này giả định rằng mỗi dãy trong số $M^N$ "dãy băm" (hash sequences) khả dĩ

$$a_1\,a_2 \dots a_N, \qquad 0 \le a_j < M, \tag{35}$$

đều có khả năng xảy ra như nhau, trong đó $a_j$ ký hiệu địa chỉ băm ban đầu của khóa thứ $j$ được chèn vào bảng. Số lần thăm dò trung bình trong một phép tìm kiếm thành công, ứng với bất kỳ thuật toán tìm kiếm cụ thể nào, sẽ được ký hiệu bởi $C_N$ như trên; đại lượng này được giả thiết là số lần thăm dò trung bình cần thiết để tìm khóa thứ $k$, lấy trung bình trên $1 \le k \le N$ với mỗi khóa có khả năng như nhau, và lấy trung bình trên tất cả các dãy băm (35) với mỗi dãy có khả năng như nhau. Tương tự, số lần thăm dò trung bình cần thiết

<!-- [Vol. 3 | Book Page 536 | PDF Page 547] -->
<a id="page-536"></a>

khi khóa thứ $N$ được chèn vào, coi tất cả các dãy (35) đều có khả năng như nhau, sẽ được ký hiệu bởi $C'_{N-1}$; đây là số lần thăm dò trung bình trong một phép tìm kiếm không thành công bắt đầu với $N - 1$ phần tử trong bảng. Khi định địa chỉ mở được sử dụng,

$$C_N = \frac{1}{N} \sum_{k=0}^{N-1} C'_k, \tag{36}$$

nhờ đó ta có thể suy ra đại lượng này từ đại lượng kia giống như đã làm trong (34).

Nói một cách chặt chẽ, có hai khiếm khuyết ngay cả trong mô hình chính xác hơn này. Thứ nhất, các dãy băm khác nhau không hoàn toàn có cùng xác suất xảy ra như nhau, bởi vì bản thân các khóa là phân biệt. Điều này làm cho xác suất để $a_1 = a_2$ nhỏ hơn $1/M$ một chút; nhưng sự khác biệt này thường không đáng kể bởi vì tập hợp tất cả các khóa khả dĩ thường rất lớn so với $M$. (Xem bài tập 24.) Hơn nữa, một hàm băm tốt sẽ khai thác tính không ngẫu nhiên của dữ liệu điển hình, làm cho khả năng $a_1 = a_2$ lại càng thấp hơn nữa; kết quả là các ước lượng của chúng ta về số lần thăm dò sẽ mang tính bi quan. Một điểm thiếu chính xác nữa trong mô hình được chỉ ra trên Hình 43: Những khóa xuất hiện sớm hơn (với một số ngoại lệ) có nhiều khả năng được tra cứu hơn so với những khóa xuất hiện muộn hơn. Do đó ước lượng $C_N$ của chúng ta có xu hướng bi quan kép, và các thuật toán sẽ hoạt động tốt hơn một chút trong thực tế so với dự đoán của phân tích.

Với những lưu ý phòng ngừa này, chúng ta đã sẵn sàng thực hiện một phân tích "chính xác" về thăm dò tuyến tính.\* Gọi $f(M, N)$ là số lượng dãy băm (35) sao cho vị trí $0$ của bảng sẽ trống sau khi các khóa đã được chèn vào bằng Thuật toán L. Tính đối xứng vòng tròn của thăm dò tuyến tính hàm ý rằng vị trí $0$ có tần suất trống đúng bằng bất kỳ vị trí nào khác, nên nó trống với xác suất $1 - N/M$; nói cách khác

$$f(M, N) = \left(1 - \frac{N}{M}\right) M^N. \tag{37}$$

Theo quy ước ta cũng đặt $f(0, 0) = 1$. Bây giờ gọi $g(M, N, k)$ là số lượng dãy băm (35) sao cho thuật toán để lại vị trí $0$ trống, các vị trí từ $1$ đến $k$ bị chiếm chỗ, và vị trí $k + 1$ trống. Ta có

$$g(M, N, k) = \binom{N}{k} f(k + 1, k) f(M - k - 1, N - k), \tag{38}$$

bởi vì tất cả các dãy băm như vậy đều được cấu thành từ hai dãy con, một dãy con (chứa $k$ phần tử $a_i \le k$) để lại vị trí $0$ trống và các vị trí từ $1$ đến $k$ bị chiếm chỗ, và một dãy con (chứa $N - k$ phần tử $a_j \ge k + 1$) để lại vị trí $k + 1$ trống; có $f(k + 1, k)$ dãy con thuộc loại trước và $f(M - k - 1, N - k)$ thuộc loại sau, và có $\binom{N}{k}$ cách đan xen hai dãy con như thế. Cuối cùng, gọi $P_k$ là xác suất để cần đúng $k + 1$ lần thăm dò khi khóa thứ $(N + 1)$ được chèn vào; suy ra (xem bài tập 25)

> \* Tác giả không thể cưỡng lại việc chèn thêm một ghi chú tiểu sử tại điểm này: Tôi thiết lập phép biến đổi sau đây lần đầu tiên vào năm 1962, không lâu sau khi bắt đầu viết bộ sách *The Art of Computer Programming*. Vì đây là thuật toán không tầm thường đầu tiên mà tôi từng phân tích được một cách thỏa đáng, nó đã có một ảnh hưởng mạnh mẽ lên cấu trúc của những cuốn sách này. Kể từ ngày hôm đó, việc phân tích thuật toán trên thực tế đã trở thành một trong những chủ đề lớn của cuộc đời tôi.

<!-- [Vol. 3 | Book Page 537 | PDF Page 548] -->
<a id="page-537"></a>

rằng

$$P_k = M^{-N}\bigl(g(M, N, k) + g(M, N, k+1) + \cdots + g(M, N, N)\bigr). \tag{39}$$

Bây giờ $C'_N = \sum_{k=0}^N (k + 1)P_k$; kết hợp phương trình này cùng với (36)–(39) và rút gọn sẽ mang lại kết quả dưới đây.

**Định lý K.** *Số lần thăm dò trung bình cần thiết bởi Thuật toán L, với giả thiết rằng tất cả $M^N$ dãy băm* (35) *đều có khả năng xảy ra như nhau, là*

$$\begin{aligned}
C_N &= \tfrac{1}{2}\bigl(1 + Q_0(M, N - 1)\bigr) && \text{(tìm kiếm thành công)}, \tag{40} \\[3pt]
C'_N &= \tfrac{1}{2}\bigl(1 + Q_1(M, N)\bigr) && \text{(tìm kiếm không thành công)}, \tag{41}
\end{aligned}$$

*trong đó*

$$\begin{aligned}
Q_r(M, N) &= \binom{r}{0} + \binom{r+1}{1}\frac{N}{M} + \binom{r+2}{2}\frac{N(N-1)}{M^2} + \cdots \\
&= \sum_{k \ge 0} \binom{r + k}{k} \frac{N}{M} \frac{N - 1}{M} \cdots \frac{N - k + 1}{M}.
\end{aligned} \tag{42}$$

*Chứng minh.* Chi tiết của phép tính được giải trong bài tập 27. (Về phương sai, xem các bài tập 28, 67, và 68.) $\blacksquare$

Hàm $Q_r(M, N)$ trông có vẻ khá kỳ lạ xuất hiện trong định lý này thực ra không khó xử lý. Ta có

$$N^k - \binom{k}{2} N^{k-1} \le N(N - 1)\dots(N - k + 1) \le N^k;$$

do đó nếu $N/M = \alpha$,

$$\begin{aligned}
\sum_{k \ge 0} \binom{r + k}{k} \left( N^k - \binom{k}{2} N^{k-1} \right) \bigg/ M^k &\le Q_r(M, N) \le \sum_{k \ge 0} \binom{r + k}{k} N^k / M^k, \\
\sum_{k \ge 0} \binom{r + k}{k} \alpha^k - \frac{\alpha}{M} \sum_{k \ge 0} \binom{r + k}{k} \binom{k}{2} \alpha^{k-2} &\le Q_r(M, \alpha M) \le \sum_{k \ge 0} \binom{r + k}{k} \alpha^k;
\end{aligned}$$

nghĩa là,

$$\frac{1}{(1 - \alpha)^{r+1}} - \frac{1}{M}\binom{r + 2}{2}\frac{\alpha}{(1 - \alpha)^{r+3}} \le Q_r(M, \alpha M) \le \frac{1}{(1 - \alpha)^{r+1}}. \tag{43}$$

Hệ thức này cho ta một ước lượng tốt về $Q_r(M, N)$ khi $M$ lớn và $\alpha$ không quá gần $1$. (Cận dưới là một xấp xỉ tốt hơn cận trên.) Khi $\alpha$ tiến gần tới $1$, các công thức này trở nên vô dụng, nhưng may mắn thay $Q_0(M, M - 1)$ chính là hàm $Q(M)$ mà dáng điệu tiệm cận của nó đã được nghiên cứu rất chi tiết ở Mục 1.2.11.3; còn $Q_1(M, M - 1)$ đơn giản là bằng $M$ (xem bài tập 50). Theo ký hiệu chuẩn cho các hàm siêu bội, Công thức 1.2.6–39, ta có $Q_r(M, N) = F(r + 1, -N; ; -1/M) = F\bigl(\begin{smallmatrix} r+1, -N, 1 \\ 1 \end{smallmatrix} \bigm| -\frac{1}{M}\bigr)$.


<!-- [Vol. 3 | Book Page 538 | PDF Page 549] -->
<a id="page-538"></a>

Một hướng tiếp cận khác để phân tích phương pháp thăm dò tuyến tính đã được G. Schay, Jr. và W. G. Spruth thực hiện vào những ngày đầu [*CACM* **5** (1962), 459–462]. Mặc dù phương pháp của họ chỉ mang lại một xấp xỉ cho các công thức chính xác trong Định lý K, nó giúp làm sáng tỏ thêm về thuật toán, nên ta sẽ phác thảo ngắn gọn ở đây. Trước hết, hãy xét một tính chất đáng ngạc nhiên của thăm dò tuyến tính được W. W. Peterson nhận thấy lần đầu tiên vào năm 1957:

**Định lý P.** *Số lần thăm dò trung bình trong một phép tìm kiếm thành công bằng Thuật toán L độc lập với thứ tự mà các khóa được chèn vào; nó chỉ phụ thuộc vào số lượng khóa băm vào từng địa chỉ.*

Nói cách khác, bất kỳ sự sắp xếp lại nào của một dãy băm $a_1\,a_2\dots a_N$ cũng đều mang lại một dãy băm có cùng độ dịch chuyển trung bình của các khóa khỏi địa chỉ băm của chúng. (Như đã nêu trước đó, ta đang giả thiết rằng mọi khóa trong bảng đều có tầm quan trọng ngang nhau. Nếu một số khóa được truy cập thường xuyên hơn những khóa khác, phép chứng minh có thể được mở rộng để chỉ ra rằng một cách sắp xếp tối ưu sẽ đạt được nếu ta chèn chúng theo thứ tự tần suất giảm dần, sử dụng phương pháp của Định lý 6.1S.)

*Chứng minh.* Chỉ cần chứng minh rằng tổng số lần thăm dò cần thiết để chèn các khóa đối với dãy băm $a_1\,a_2\dots a_N$ bằng với tổng số lần thăm dò cần thiết đối với $a_1\dots a_{i-1}\,a_{i+1}\,a_i\,a_{i+2}\dots a_N$, $1 \le i < N$, là đủ. Rõ ràng không có sự khác biệt nào trừ phi khóa thứ $(i + 1)$ trong dãy thứ hai rơi vào đúng vị trí bị chiếm chỗ bởi khóa thứ $i$ trong dãy thứ nhất. Nhưng khi đó khóa thứ $i$ và khóa thứ $(i + 1)$ chỉ đơn thuần đổi chỗ cho nhau, nên số lần thăm dò cho khóa thứ $(i + 1)$ giảm đi đúng bằng lượng mà số lần thăm dò cho khóa thứ $i$ tăng thêm. $\blacksquare$

Định lý P cho ta biết rằng độ dài tìm kiếm trung bình cho một dãy băm $a_1\,a_2\dots a_N$ có thể được xác định từ các số $b_0\,b_1\dots b_{M-1}$, trong đó $b_j$ là số lượng các $a$ bằng $j$. Từ dãy này ta có thể xác định "dãy nhớ" (carry sequence) $c_0\,c_1\dots c_{M-1}$, trong đó $c_j$ là số lượng khóa mà cả hai vị trí $j$ và $j - 1$ đều được thăm dò khi khóa đó được chèn vào. Dãy này được xác định bởi quy tắc

$$c_j = \begin{cases} 0, & \text{nếu } b_j = c_{(j+1) \bmod M} = 0; \\ b_j + c_{(j+1) \bmod M} - 1, & \text{ngược lại.} \end{cases} \tag{44}$$

Ví dụ, cho $M = 10$, $N = 8$, và $b_0\dots b_9 = 0\ 3\ 2\ 0\ 1\ 0\ 0\ 0\ 0\ 2$; khi đó $c_0\dots c_9 = 2\ 3\ 1\ 0\ 0\ 0\ 0\ 1\ 2\ 3$, bởi vì một khóa cần được "nhớ sang" từ vị trí $2$ sang vị trí $1$, ba khóa từ vị trí $1$ sang vị trí $0$, hai trong số này từ vị trí $0$ sang vị trí $9$, v.v. Ta có $b_0 + b_1 + \cdots + b_{M-1} = N$, và số lần thăm dò trung bình cần thiết để truy hồi $N$ khóa là

$$1 + (c_0 + c_1 + \cdots + c_{M-1}) / N. \tag{45}$$

Quy tắc (44) có vẻ như là một định nghĩa luẩn quẩn của các $c$ theo chính chúng, nhưng thực chất có một nghiệm duy nhất cho các phương trình đã nêu bất cứ khi nào $N < M$ (xem bài tập 32).

Schay và Spruth đã sử dụng ý tưởng này để xác định xác suất $q_k$ để $c_j = k$, theo xác suất $p_k$ để $b_j = k$. (Các xác suất này độc lập

<!-- [Vol. 3 | Book Page 539 | PDF Page 550] -->
<a id="page-539"></a>

với $j$.) Do đó

$$\begin{aligned}
q_0 &= p_0 q_0 + p_1 q_0 + p_0 q_1, \\
q_1 &= p_2 q_0 + p_1 q_1 + p_0 q_2, \\
q_2 &= p_3 q_0 + p_2 q_1 + p_1 q_2 + p_0 q_3,
\end{aligned} \tag{46}$$

v.v., bởi vì, chẳng hạn, xác suất để $c_j = 2$ là xác suất để $b_j + c_{(j+1) \bmod M} = 3$. Gọi $B(z) = \sum p_k z^k$ và $C(z) = \sum q_k z^k$ là các hàm sinh cho những phân phối xác suất này; các phương trình (46) tương đương với

$$B(z)C(z) = p_0 q_0 + (q_0 - p_0 q_0)z + q_1 z^2 + \cdots = p_0 q_0(1 - z) + z C(z).$$

Vì $B(1) = 1$, ta có thể viết $B(z) = 1 + (z - 1)D(z)$, và suy ra rằng

$$C(z) = \frac{p_0 q_0}{1 - D(z)} = \frac{1 - D(1)}{1 - D(z)}, \tag{47}$$

vì $C(1) = 1$. Số lần thăm dò trung bình cần thiết cho việc truy hồi, theo (45), do đó sẽ là

$$1 + \frac{M}{N} C'(1) = 1 + \frac{M}{N} \frac{D'(1)}{1 - D(1)} = 1 + \frac{M}{2N} \frac{B''(1)}{1 - B'(1)}. \tag{48}$$

Vì ta đang giả thiết rằng mỗi dãy băm $a_1 \dots a_N$ đều có khả năng như nhau, ta có

$$\begin{aligned}
p_k &= \Pr(\text{có đúng } k \text{ số trong các } a_i \text{ bằng } j, \text{ với } j \text{ cố định}) \\
&= \binom{N}{k} \left(\frac{1}{M}\right)^k \left(1 - \frac{1}{M}\right)^{N-k};
\end{aligned} \tag{49}$$

do đó

$$B(z) = \left(1 + \frac{z - 1}{M}\right)^N, \qquad B'(1) = \frac{N}{M}, \qquad B''(1) = \frac{N(N - 1)}{M^2}, \tag{50}$$

và số lần thăm dò trung bình theo (48) sẽ là

$$C_N = \frac{1}{2}\left(1 + \frac{M - 1}{M - N}\right). \tag{51}$$

Độc giả có thể phát hiện ra điểm lập luận không chính xác đã khiến cho câu trả lời này khác với kết quả đúng trong Định lý K hay không? (Xem bài tập 33.)

### \*Các xem xét về tính tối ưu.

Chúng ta đã thấy một số ví dụ về các dãy thăm dò cho định địa chỉ mở, và thật tự nhiên khi đặt câu hỏi tìm một dãy có thể chứng minh được là *tốt nhất có thể* theo một nghĩa có ý nghĩa nào đó. Bài toán này đã được J. D. Ullman thiết lập theo cách thú vị sau đây [*JACM* **19** (1972), 569–575]: Thay vì tính một địa chỉ băm $h(K)$, ta ánh xạ mỗi khóa $K$ vào toàn bộ một hoán vị của $\{0, 1, \dots, M - 1\}$, hoán vị này biểu diễn dãy thăm dò sẽ dùng cho $K$. Mỗi hoán vị trong số $M!$ hoán vị được gán một xác suất, và hàm băm suy rộng được giả định là sẽ chọn mỗi hoán vị với xác suất đó. Câu hỏi đặt ra là, "Cách gán xác suất nào cho các hoán vị mang lại hiệu năng tốt nhất,

<!-- [Vol. 3 | Book Page 540 | PDF Page 551] -->
<a id="page-540"></a>

theo nghĩa là số lần thăm dò trung bình tương ứng $C_N$ hoặc $C'_N$ đạt cực tiểu?"

Ví dụ, nếu ta gán xác suất $1/M!$ cho mỗi hoán vị, dễ thấy rằng ta thu được chính xác hành vi của *thăm dò đều* mà ta đã phân tích ở trên trong (32) và (34). Tuy nhiên, Ullman đã tìm ra một ví dụ với $M = 4$ và $N = 2$ mà tại đó $C'_N$ nhỏ hơn giá trị $\frac{5}{3}$ thu được với thăm dò đều. Phép dựng của ông gán xác suất bằng không cho tất cả ngoại trừ sáu hoán vị sau đây:

$$\begin{array}{cccc}
\text{Hoán vị} & \text{Xác suất} & \text{Hoán vị} & \text{Xác suất} \\[2pt]
0\ 1\ 2\ 3 & (1 + 2\epsilon)/6 & 1\ 0\ 3\ 2 & (1 + 2\epsilon)/6 \\
2\ 0\ 1\ 3 & (1 - \epsilon)/6 & 2\ 1\ 0\ 3 & (1 - \epsilon)/6 \\
3\ 0\ 1\ 2 & (1 - \epsilon)/6 & 3\ 1\ 0\ 2 & (1 - \epsilon)/6
\end{array} \tag{52}$$

Nói một cách đại khái, lần thăm dò đầu tiên có xu hướng là $2$ hoặc $3$, nhưng lần thăm dò thứ hai luôn là $0$ hoặc $1$. Số lần thăm dò trung bình cần thiết để chèn phần tử thứ ba, $C'_2$, hóa ra bằng $\frac{5}{3} - \frac{1}{9}\epsilon + O(\epsilon^2)$, nên ta có thể cải thiện vượt qua thăm dò đều bằng cách lấy $\epsilon$ là một giá trị dương nhỏ.

Tuy nhiên, giá trị tương ứng của $C'_1$ đối với các xác suất này là $\frac{23}{18} + O(\epsilon)$, lớn hơn $\frac{5}{4}$ (giá trị của thăm dò đều). Ullman đã chứng minh rằng bất kỳ cách gán xác suất nào sao cho $C'_N < (M + 1)/(M + 1 - N)$ với một $N$ nào đó đều luôn hàm ý rằng $C'_n > (M + 1)/(M + 1 - n)$ với một $n < N$ nào đó; bạn không thể lúc nào cũng thắng được phương pháp thăm dò đều.

Thực ra, số lần thăm dò $C_N$ cho một phép tìm kiếm *thành công* là một thước đo tốt hơn so với $C'_N$. Các hoán vị trong (52) không dẫn đến một giá trị $C_N$ cải thiện hơn đối với bất kỳ $N$ nào, và quả thực Ullman đã phỏng đoán rằng không có cách gán xác suất nào có thể làm cho $C_N$ nhỏ hơn giá trị thăm dò đều $\bigl((M + 1)/N\bigr)(H_{M+1} - H_{M+1-N})$. Andrew Yao đã chứng minh một dạng tiệm cận của phỏng đoán này bằng cách chỉ ra rằng chi phí giới hạn khi $N = \alpha M$ và $M \to \infty$ luôn $\ge \frac{1}{\alpha} \ln \frac{1}{1-\alpha}$ [*JACM* **32** (1985), 687–693].

Dạng mạnh của phỏng đoán Ullman dường như rất khó chứng minh, đặc biệt bởi vì có rất nhiều cách gán xác suất để đạt được hiệu ứng của thăm dò đều; ta không nhất thiết phải gán $1/M!$ cho mỗi hoán vị. Chẳng hạn, cách gán sau đây cho $M = 4$ tương đương với thăm dò đều:

$$\begin{array}{cccc}
\text{Hoán vị} & \text{Xác suất} & \text{Hoán vị} & \text{Xác suất} \\[2pt]
0\ 1\ 2\ 3 & 1/6 & 0\ 2\ 1\ 3 & 1/12 \\
1\ 2\ 3\ 0 & 1/6 & 1\ 3\ 2\ 0 & 1/12 \\
2\ 3\ 0\ 1 & 1/6 & 2\ 0\ 3\ 1 & 1/12 \\
3\ 0\ 1\ 2 & 1/6 & 3\ 1\ 0\ 2 & 1/12
\end{array} \tag{53}$$

với xác suất bằng không được gán cho 16 hoán vị còn lại.

Định lý sau đây đặc trưng hóa *tất cả* các cách gán tạo ra hành vi của thăm dò đều.

**Định lý U.** *Một cách gán xác suất cho các hoán vị sẽ làm cho mỗi cấu hình trong số $\binom{M}{N}$ cấu hình gồm các ô trống và các ô đã chiếm chỗ đều có khả năng xảy ra như nhau sau $N$*

<!-- [Vol. 3 | Book Page 541 | PDF Page 552] -->
<a id="page-541"></a>

*phép chèn, với $0 < N < M$, khi và chỉ khi tổng các xác suất được gán cho tất cả các hoán vị có $N$ phần tử đầu tiên là các phần tử của một tập hợp $N$ phần tử cho trước bằng $1/\binom{M}{N}$, với mọi $N$ và với mọi tập hợp $N$ phần tử.*

Ví dụ, tổng các xác suất được gán cho mỗi hoán vị trong số $3!(M - 3)!$ hoán vị bắt đầu bằng các số $\{0, 1, 2\}$ theo một thứ tự nào đó phải bằng $1/\binom{M}{3} = 3!(M - 3)!/M!$. Hãy quan sát thấy rằng điều kiện của định lý này nghiệm đúng trong (53), bởi vì $1/6 + 1/12 = 1/4$.

*Chứng minh.* Cho $A \subseteq \{0, 1, \dots, M - 1\}$, và gọi $\Pi(A)$ là tập hợp tất cả các hoán vị có $|A|$ phần tử đầu tiên là các phần tử của $A$; đồng thời gọi $S(A)$ là tổng các xác suất được gán cho những hoán vị đó. Gọi $P_k(A)$ là xác suất để $|A|$ phép chèn đầu tiên của thủ tục định địa chỉ mở chiếm các vị trí được chỉ định bởi $A$, và phép chèn cuối cùng đòi hỏi đúng $k$ lần thăm dò. Cuối cùng, đặt $P(A) = P_1(A) + P_2(A) + \cdots$. Phép chứng minh tiến hành bằng quy nạp theo $N \ge 1$, giả thiết rằng

$$P(A) = S(A) = 1 \bigg/ \binom{M}{N}$$

đối với mọi tập hợp $A$ có $|A| = n < N$. Cho $B$ là một tập hợp $N$ phần tử bất kỳ. Khi đó

$$P_k(B) = \sum_{\substack{A \subseteq B \\ |A| = k}} \sum_{\pi \in \Pi(A)} \Pr(\pi) P\bigl(B \setminus \{\pi_k\}\bigr),$$

trong đó $\Pr(\pi)$ là xác suất được gán cho hoán vị $\pi$ và $\pi_k$ là phần tử thứ $k$ của nó. Theo giả thiết quy nạp

$$P_k(B) = \sum_{\substack{A \subseteq B \\ |A| = k}} \frac{1}{\binom{M}{N-1}} \sum_{\pi \in \Pi(A)} \Pr(\pi),$$

biểu thức này bằng

$$\binom{N}{k} \bigg/ \binom{M}{N - 1}\binom{M}{k}, \qquad \text{nếu } k < N;$$

do đó

$$P(B) = \frac{1}{\binom{M}{N-1}}\left(S(B) + \sum_{k=1}^{N-1} \frac{\binom{N}{k}}{\binom{M}{k}}\right),$$

và đại lượng này có thể bằng $1/\binom{M}{N}$ khi và chỉ khi $S(B)$ mang giá trị đúng. $\blacksquare$

### Tìm kiếm ngoài.

Các kỹ thuật băm rất thích hợp cho việc tìm kiếm ngoài trên các thiết bị lưu trữ truy cập trực tiếp như đĩa từ hoặc trống từ. Đối với những ứng dụng như vậy, giống như ở Mục 6.2.4, ta muốn làm cực tiểu hóa số lần truy cập vào tệp, và điều này có hai tác động lớn đến việc lựa chọn thuật toán:

1. Việc dành nhiều thời gian hơn để tính hàm băm là hoàn toàn hợp lý, bởi vì cái giá phải trả cho việc băm tồi lớn hơn nhiều so với chi phí thời gian tăng thêm cần thiết để thực hiện một công việc cẩn thận.
2. Các bản ghi thường được nhóm lại thành các trang hoặc các *thùng* (buckets), sao cho mỗi lần có một số bản ghi được lấy ra từ bộ nhớ ngoài.

<!-- [Vol. 3 | Book Page 542 | PDF Page 553] -->
<a id="page-542"></a>

Tệp được chia thành $M$ thùng, mỗi thùng chứa $b$ bản ghi. Giờ đây các vụ đụng độ không gây ra vấn đề gì trừ phi có nhiều hơn $b$ khóa có cùng địa chỉ băm. Ba hướng tiếp cận sau đây để phân giải đụng độ dường như là tốt nhất:

A) *Nối dây chuyền với các danh sách tách biệt.* Nếu có nhiều hơn $b$ bản ghi rơi vào cùng một thùng, một liên kết trỏ tới một bản ghi tràn có thể được chèn vào cuối thùng đầu tiên. Các bản ghi tràn này được lưu giữ trong một vùng tràn đặc biệt. Thường thì không có lợi ích gì khi tổ chức các thùng trong vùng tràn, bởi vì có tương đối ít trường hợp tràn xảy ra; do đó, các bản ghi dư thêm thường được liên kết lại với nhau sao cho bản ghi thứ $(b + k)$ của một danh sách đòi hỏi $1 + k$ lần truy cập. Thường thì việc chừa lại một số chỗ trống cho các bản ghi tràn trên mỗi trụ từ (cylinder) của một tệp đĩa là một ý tưởng hay, giúp cho hầu hết các lần truy cập đều diễn ra trên cùng một trụ từ.

Mặc dù phương pháp xử lý tràn này có vẻ không hiệu quả, số lượng bản ghi tràn về mặt thống kê đủ nhỏ để thời gian tìm kiếm trung bình là rất tốt. Hãy xem Bảng 2 và 3, thể hiện số lần truy cập trung bình cần thiết như một hàm theo hệ số tải

$$\alpha = N / Mb, \tag{54}$$

với $\alpha$ cố định khi $M, N \to \infty$. Thật kỳ lạ là khi $\alpha = 1$, số lần truy cập tiệm cận cho một phép tìm kiếm không thành công lại tăng lên khi $b$ tăng.

**Bảng 2**
SỐ LẦN TRUY CẬP TRUNG BÌNH TRONG MỘT PHÉP TÌM KIẾM KHÔNG THÀNH CÔNG BẰNG NỐI DÂY CHUYỀN TÁCH BIỆT

| Kích thước thùng, $b$ | 10% | 20% | 30% | 40% | Hệ số tải, $\alpha$<br>50% | 60% | 70% | 80% | 90% | 95% |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.0048 | 1.0187 | 1.0408 | 1.0703 | 1.1065 | 1.1488 | 1.197 | 1.249 | 1.307 | 1.34 |
| 2 | 1.0012 | 1.0088 | 1.0269 | 1.0581 | 1.1036 | 1.1638 | 1.238 | 1.327 | 1.428 | 1.48 |
| 3 | 1.0003 | 1.0038 | 1.0162 | 1.0433 | 1.0898 | 1.1588 | 1.252 | 1.369 | 1.509 | 1.59 |
| 4 | 1.0001 | 1.0016 | 1.0095 | 1.0314 | 1.0751 | 1.1476 | 1.253 | 1.394 | 1.571 | 1.67 |
| 5 | 1.0000 | 1.0007 | 1.0056 | 1.0225 | 1.0619 | 1.1346 | 1.249 | 1.410 | 1.620 | 1.74 |
| 10 | 1.0000 | 1.0000 | 1.0004 | 1.0041 | 1.0222 | 1.0773 | 1.201 | 1.426 | 1.773 | 2.00 |
| 20 | 1.0000 | 1.0000 | 1.0000 | 1.0001 | 1.0028 | 1.0234 | 1.113 | 1.367 | 1.898 | 2.29 |
| 50 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0007 | 1.018 | 1.182 | 1.920 | 2.70 |

**Bảng 3**
SỐ LẦN TRUY CẬP TRUNG BÌNH TRONG MỘT PHÉP TÌM KIẾM THÀNH CÔNG BẰNG NỐI DÂY CHUYỀN TÁCH BIỆT

| Kích thước thùng, $b$ | 10% | 20% | 30% | 40% | Hệ số tải, $\alpha$<br>50% | 60% | 70% | 80% | 90% | 95% |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.0500 | 1.1000 | 1.1500 | 1.2000 | 1.2500 | 1.3000 | 1.350 | 1.400 | 1.450 | 1.48 |
| 2 | 1.0063 | 1.0242 | 1.0520 | 1.0883 | 1.1321 | 1.1823 | 1.238 | 1.299 | 1.364 | 1.40 |
| 3 | 1.0010 | 1.0071 | 1.0215 | 1.0458 | 1.0806 | 1.1259 | 1.181 | 1.246 | 1.319 | 1.36 |
| 4 | 1.0002 | 1.0023 | 1.0097 | 1.0257 | 1.0527 | 1.0922 | 1.145 | 1.211 | 1.290 | 1.33 |
| 5 | 1.0000 | 1.0008 | 1.0046 | 1.0151 | 1.0358 | 1.0699 | 1.119 | 1.186 | 1.268 | 1.32 |
| 10 | 1.0000 | 1.0000 | 1.0002 | 1.0015 | 1.0070 | 1.0226 | 1.056 | 1.115 | 1.206 | 1.27 |
| 20 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0005 | 1.0038 | 1.018 | 1.059 | 1.150 | 1.22 |
| 50 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.001 | 1.015 | 1.083 | 1.16 |

<!-- [Vol. 3 | Book Page 543 | PDF Page 554] -->
<a id="page-543"></a>

B) *Nối dây chuyền với các danh sách hợp nhất.* Thay vì cung cấp một vùng tràn riêng biệt, ta có thể điều chỉnh Thuật toán C cho phù hợp với các tệp ngoài. Một danh sách liên kết kép gồm các không gian khả dụng có thể được duy trì cho mỗi trụ từ, liên kết tất cả các thùng chưa đầy lại với nhau. Theo sơ đồ này, mỗi thùng chứa một số đếm cho biết có bao nhiêu vị trí bản ghi còn trống, và thùng chỉ bị loại khỏi danh sách liên kết kép khi số đếm của nó giảm về không. Một "con trỏ lưu động" (roving pointer) có thể được sử dụng để phân phối các bản ghi tràn (xem bài tập 2.5–6), sao cho các dây chuyền khác nhau có xu hướng sử dụng các thùng tràn khác nhau. Phương pháp này vẫn chưa được phân tích, nhưng nó có thể sẽ chứng tỏ là khá hữu ích.

C) *Định địa chỉ mở.* Ta cũng có thể làm việc mà không cần các liên kết, sử dụng một phương pháp "mở". Thăm dò tuyến tính có lẽ tốt hơn thăm dò ngẫu nhiên khi ta xét việc tìm kiếm ngoài, bởi vì số gia $c$ thường có thể được chọn sao cho nó làm cực tiểu hóa độ trễ quay đĩa (latency delays) giữa các lần truy cập liên tiếp. Mô hình lý thuyết xấp xỉ của thăm dò tuyến tính đã được xây dựng ở trên có thể được tổng quát hóa để tính đến ảnh hưởng của các thùng, và nó chỉ ra rằng thăm dò tuyến tính quả thực rất thỏa đáng trừ phi bảng đã trở nên rất đầy. Chẳng hạn, hãy xem Bảng 4; khi hệ số tải là 90 phần trăm và kích thước thùng là 50, số lần truy cập trung bình trong một phép tìm kiếm thành công chỉ là 1.04. Con số này thực sự *tốt hơn* so với 1.08 lần truy cập cần thiết bởi phương pháp nối dây chuyền (A) với cùng kích thước thùng!

**Bảng 4**
SỐ LẦN TRUY CẬP TRUNG BÌNH TRONG MỘT PHÉP TÌM KIẾM THÀNH CÔNG BẰNG THĂM DÒ TUYẾN TÍNH

| Kích thước thùng, $b$ | 10% | 20% | 30% | 40% | Hệ số tải, $\alpha$<br>50% | 60% | 70% | 80% | 90% | 95% |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.0556 | 1.1250 | 1.2143 | 1.3333 | 1.5000 | 1.7500 | 2.167 | 3.000 | 5.500 | 10.50 |
| 2 | 1.0062 | 1.0242 | 1.0553 | 1.1033 | 1.1767 | 1.2930 | 1.494 | 1.903 | 3.147 | 5.64 |
| 3 | 1.0009 | 1.0066 | 1.0201 | 1.0450 | 1.0872 | 1.1584 | 1.286 | 1.554 | 2.378 | 4.04 |
| 4 | 1.0001 | 1.0021 | 1.0085 | 1.0227 | 1.0497 | 1.0984 | 1.190 | 1.386 | 2.000 | 3.24 |
| 5 | 1.0000 | 1.0007 | 1.0039 | 1.0124 | 1.0307 | 1.0661 | 1.136 | 1.289 | 1.777 | 2.77 |
| 10 | 1.0000 | 1.0000 | 1.0001 | 1.0011 | 1.0047 | 1.0154 | 1.042 | 1.110 | 1.345 | 1.84 |
| 20 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0003 | 1.0020 | 1.010 | 1.036 | 1.144 | 1.39 |
| 50 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.001 | 1.005 | 1.040 | 1.13 |

Việc phân tích các phương pháp (A) và (C) liên quan đến một số phần toán học rất thú vị; ở đây ta sẽ chỉ tóm tắt các kết quả, vì các chi tiết đã được giải trong các bài tập 49 và 55. Các công thức có liên quan đến hai hàm gắn bó chặt chẽ với các hàm $Q$ của Định lý K, cụ thể là

$$R(\alpha, n) = \frac{n}{n + 1} + \frac{n^2 \alpha}{(n + 1)(n + 2)} + \frac{n^3 \alpha^2}{(n + 1)(n + 2)(n + 3)} + \cdots, \tag{55}$$

và

$$\begin{aligned}
t_n(\alpha) &= e^{-n\alpha} \left( \frac{(\alpha n)^n}{(n + 1)!} + 2\frac{(\alpha n)^{n+1}}{(n + 2)!} + 3\frac{(\alpha n)^{n+2}}{(n + 3)!} + \cdots \right) \\
&= \frac{e^{-n\alpha} n^n \alpha^n}{n!} \bigl(1 - (1 - \alpha)R(\alpha, n)\bigr).
\end{aligned} \tag{56}$$

<!-- [Vol. 3 | Book Page 544 | PDF Page 555] -->
<a id="page-544"></a>

Biểu diễn theo các hàm này, số lần truy cập trung bình được thực hiện bởi phương pháp nối dây chuyền (A) trong một phép tìm kiếm không thành công là

$$C'_N = 1 + \alpha b t_b(\alpha) + O\left(\frac{1}{M}\right) \tag{57}$$

khi $M, N \to \infty$, và con số tương ứng trong một phép tìm kiếm thành công là

$$C_N = 1 + \frac{e^{-b\alpha} b^b \alpha^b}{2 b!} \Bigl(2 + (\alpha - 1)b + \bigl(\alpha^2 + (\alpha - 1)^2(b - 1)\bigr) R(\alpha, b)\Bigr) + O\left(\frac{1}{M}\right). \tag{58}$$

Các giá trị giới hạn của những công thức này chính là các đại lượng được hiển thị trong Bảng 2 và 3.

Vì phương pháp nối dây chuyền (A) đòi hỏi một vùng tràn riêng biệt, ta cần ước lượng xem sẽ có bao nhiêu trường hợp tràn xảy ra. Số lượng tràn trung bình sẽ là $M(C'_N - 1) = N t_b(\alpha)$, bởi vì $C'_N - 1$ là số lượng tràn trung bình trong bất kỳ danh sách cho trước nào. Do đó Bảng 2 có thể được sử dụng để suy ra dung lượng không gian tràn cần thiết. Với $\alpha$ cố định, độ lệch chuẩn của tổng số lượng tràn sẽ xấp xỉ tỷ lệ với $\sqrt{M}$ khi $M \to \infty$.

Các giá trị tiệm cận cho $C'_N$ và $C_N$ xuất hiện trong bài tập 53, nhưng các xấp xỉ không được tốt lắm khi $b$ nhỏ hoặc $\alpha$ lớn; may mắn thay, chuỗi của $R(\alpha, n)$ hội tụ khá nhanh ngay cả khi $\alpha$ lớn, nên các công thức có thể được tính đến bất kỳ độ chính xác mong muốn nào mà không gặp nhiều khó khăn. Các giá trị cực đại đạt được tại $\alpha = 1$, khi đó

$$\begin{aligned}
\max C'_N &= 1 + \frac{e^{-b} b^{b+1}}{b!} = \sqrt{\frac{b}{2\pi}} + 1 + O(b^{-1/2}), \tag{59} \\[4pt]
\max C_N &= 1 + \frac{e^{-b} b^b}{2 b!}\bigl(R(b) + 1\bigr) = \frac{5}{4} + \sqrt{\frac{2}{9\pi b}} + O(b^{-1}), \tag{60}
\end{aligned}$$

khi $b \to \infty$, theo xấp xỉ Stirling và phân tích hàm $R(n) = R(1, n) - 1$ ở Mục 1.2.11.3.

Số lần truy cập trung bình trong một phép tìm kiếm ngoài thành công với *thăm dò tuyến tính* có biểu thức đơn giản đến đáng kinh ngạc

$$C_N \approx 1 + t_b(\alpha) + t_{2b}(\alpha) + t_{3b}(\alpha) + \cdots, \tag{61}$$

có thể được hiểu như sau: Tổng số lần truy cập trung bình để tra cứu tất cả $N$ khóa là $N C_N$, và đại lượng này bằng $N + T_1 + T_2 + \cdots$, trong đó $T_k$ là số lượng khóa trung bình đòi hỏi nhiều hơn $k$ lần truy cập. Định lý P cho biết rằng ta có thể đưa các khóa vào theo bất kỳ thứ tự nào mà không làm ảnh hưởng đến $C_N$, và từ đó suy ra $T_k$ chính là số lượng bản ghi tràn trung bình sẽ xảy ra trong phương pháp nối dây chuyền nếu ta có $M/k$ thùng với kích thước $kb$, tức là bằng $N t_{kb}(\alpha)$ theo những gì ta đã nói ở trên. Lý giải sâu hơn cho Công thức (61) xuất hiện trong bài tập 55.

Một cuộc thảo luận xuất sắc thời kỳ đầu về những xem xét thực tế liên quan đến việc thiết kế các bảng băm ngoài đã được đưa ra bởi Charles A. Olson, *Proc. ACM Nat. Conf.* **24** (1969), 539–549. Ông đã đưa vào một số ví dụ tính toán cụ thể và chỉ ra rằng số lượng bản ghi tràn sẽ tăng lên đáng kể nếu tệp chịu các hoạt động chèn/xóa thường xuyên mà không tái định vị các bản ghi. Ông cũng trình bày một phân tích cho tình huống này thu được trong công trình hợp tác với J. A. de Peyster.

<!-- [Vol. 3 | Book Page 545 | PDF Page 556] -->
<a id="page-545"></a>

![Hình 44. So sánh các phương pháp phân giải đụng độ: các giá trị giới hạn của số lần thăm dò trung bình khi $M \to \infty$.](../../assets/vol3/fig44_collision_resolution_comparison.png)

**Hình 44.** So sánh các phương pháp phân giải đụng độ: các giá trị giới hạn của số lần thăm dò trung bình khi $M \to \infty$.

### So sánh các phương pháp.

Đến đây chúng ta đã nghiên cứu một số lượng lớn các kỹ thuật tìm kiếm; làm thế nào ta có thể chọn được đúng kỹ thuật phù hợp cho một ứng dụng cho trước? Thật khó để tóm tắt trong vài lời tất cả các chi tiết liên quan của những sự đánh đổi trong việc lựa chọn một phương pháp tìm kiếm, nhưng những điều dưới đây dường như có tầm quan trọng hàng đầu xét về tốc độ tìm kiếm và không gian lưu trữ cần thiết.

Hình 44 tóm tắt các phân tích của mục này, chỉ ra rằng các phương pháp phân giải đụng độ khác nhau dẫn đến số lần thăm dò khác nhau. Nhưng việc đếm số lần thăm dò

<!-- [Vol. 3 | Book Page 546 | PDF Page 557] -->
<a id="page-546"></a>

chưa nói lên toàn bộ câu chuyện, bởi vì thời gian cho mỗi lần thăm dò thay đổi tùy theo từng phương pháp khác nhau, và sự biến thiên này có một tác động đáng kể lên thời gian chạy (như ta đã thấy trên Hình 42). Thăm dò tuyến tính truy cập bảng thường xuyên hơn so với các phương pháp khác được hiển thị trên Hình 44, nhưng nó có ưu điểm là đơn giản. Hơn nữa, ngay cả thăm dò tuyến tính cũng không đến nỗi quá tệ: Khi bảng đầy 90 phần trăm, Thuật toán L đòi hỏi trung bình chưa đến $5.5$ lần thăm dò để định vị một phần tử ngẫu nhiên trong bảng. (Tuy nhiên, một bảng đầy 90 phần trăm quả thực đòi hỏi khoảng $50.5$ lần thăm dò cho mỗi phần tử *mới* được chèn bởi Thuật toán L.)

Hình 44 cho thấy các phương pháp nối dây chuyền khá tiết kiệm xét về số lần thăm dò, nhưng không gian bộ nhớ phụ thêm cần thiết cho các trường liên kết đôi khi làm cho định địa chỉ mở trở nên hấp dẫn hơn đối với các bản ghi nhỏ. Chẳng hạn, nếu ta phải chọn giữa một bảng băm nối dây chuyền có sức chứa $500$ và một bảng băm mở có sức chứa $1000$, thì bảng sau rõ ràng được ưa chuộng hơn, bởi vì nó cho phép tìm kiếm hiệu quả khi có mặt $500$ bản ghi và nó có khả năng tiếp nhận lượng dữ liệu nhiều gấp đôi. Mặt khác, đôi khi kích thước và định dạng bản ghi sẽ cho phép dành chỗ cho các trường liên kết mà hầu như không tốn thêm chi phí nào. (Xem bài tập 65.)

Các phương pháp băm so sánh với những chiến lược tìm kiếm khác mà ta đã nghiên cứu trong chương này như thế nào? Xét trên phương diện tốc độ, ta có thể lập luận rằng chúng tốt hơn khi số lượng bản ghi lớn, bởi vì thời gian tìm kiếm trung bình cho một phương pháp băm vẫn bị chặn khi $N \to \infty$ nếu ta quy định rằng bảng không bao giờ trở nên quá đầy. Ví dụ, Chương trình L sẽ chỉ mất khoảng $55$ đơn vị thời gian cho một phép tìm kiếm thành công khi bảng đầy 90 phần trăm; con số này đánh bại thủ tục tìm kiếm nhị phân `MIX` nhanh nhất mà ta từng thấy (bài tập 6.2.1–24) khi $N$ lớn hơn khoảng $600$, với cái giá chỉ là 11 phần trăm không gian lưu trữ. Hơn nữa, tìm kiếm nhị phân chỉ thích hợp cho các bảng cố định, trong khi bảng băm cho phép thực hiện các phép chèn hiệu quả.

Ta cũng có thể so sánh Chương trình L với các phương pháp tìm kiếm định hướng cây cho phép chèn động. Chương trình L với một bảng đầy 90 phần trăm nhanh hơn Chương trình 6.2.2T khi $N$ lớn hơn khoảng $90$, và nhanh hơn Chương trình 6.3D (bài tập 6.3–9) khi $N$ lớn hơn khoảng $75$.

Chỉ có duy nhất một phương pháp tìm kiếm trong chương này đạt hiệu quả cho tìm kiếm thành công mà hầu như không tốn chi phí lưu trữ phụ trội, đó là biến thể của Brent cho Thuật toán D. Phương pháp của ông cho phép ta đặt $N$ bản ghi vào một bảng có kích thước $M = N + 1$, và tìm bất kỳ bản ghi nào trong trung bình khoảng $2.5$ lần thăm dò. Không cần thêm không gian cho các trường liên kết hay các bit thẻ; tuy nhiên, một phép tìm kiếm không thành công sẽ rất chậm, đòi hỏi khoảng $N/2$ lần thăm dò.

Như vậy phương pháp băm có một số ưu điểm. Mặt khác, có ba khía cạnh quan trọng mà ở đó việc tìm kiếm bảng băm thua kém các phương pháp khác:

a) Sau một phép tìm kiếm không thành công trong một bảng băm, ta chỉ biết rằng khóa mong muốn không có mặt. Các phương pháp tìm kiếm dựa trên so sánh luôn mang lại nhiều thông tin hơn; chúng cho phép ta tìm khóa lớn nhất $\le K$ và/hoặc khóa nhỏ nhất $\ge K$. Điều này rất quan trọng trong nhiều ứng dụng; chẳng hạn, nó cho phép ta nội suy các giá trị hàm từ một bảng lưu trữ sẵn. Ta cũng có thể sử dụng các thuật toán dựa trên so sánh để định vị tất cả các khóa nằm *giữa* hai giá trị cho trước $K$ và $K'$. Hơn thế nữa, các thuật toán tìm kiếm cây của Mục 6.2 giúp ta dễ dàng duyệt nội dung của một bảng theo thứ tự tăng dần, mà không cần phải sắp xếp nó một cách riêng biệt.

<!-- [Vol. 3 | Book Page 547 | PDF Page 558] -->
<a id="page-547"></a>

b) Việc cấp phát lưu trữ cho các bảng băm thường hơi khó khăn; ta phải dành riêng một vùng bộ nhớ nhất định để sử dụng làm bảng băm, và có thể không dễ thấy rõ nên cấp phát bao nhiêu không gian. Nếu ta cung cấp quá nhiều bộ nhớ, ta có thể đang lãng phí dung lượng lưu trữ làm thiệt hại cho các danh sách khác hoặc những người dùng máy tính khác; còn nếu ta không cung cấp đủ chỗ, bảng sẽ bị tràn. Ngược lại, các thuật toán tìm kiếm và chèn cây làm việc với những cây không bao giờ phát triển lớn hơn mức cần thiết. Trong môi trường bộ nhớ ảo, ta có thể giữ cho các lần truy cập bộ nhớ mang tính cục bộ nếu sử dụng tìm kiếm cây hoặc tìm kiếm cây số, thay vì tạo ra một bảng băm lớn buộc hệ điều hành phải truy cập một trang mới gần như mỗi lần ta băm một khóa.

c) Cuối cùng, ta cần rất nhiều niềm tin vào lý thuyết xác suất khi sử dụng các phương pháp băm, bởi vì chúng chỉ hiệu quả xét trên mức trung bình, trong khi trường hợp xấu nhất của chúng lại vô cùng khủng khiếp! Giống như trong trường hợp các bộ sinh số ngẫu nhiên, ta không bao giờ có thể hoàn toàn chắc chắn rằng một hàm băm sẽ hoạt động đúng đắn khi nó được áp dụng cho một tập dữ liệu mới. Do đó các bảng băm không thích hợp cho một số ứng dụng thời gian thực nhất định như kiểm soát không lưu, nơi sinh mạng con người đang bị đe dọa; các thuật toán cây cân bằng ở các Mục 6.2.3 và 6.2.4 an toàn hơn nhiều, bởi vì chúng cung cấp các cận trên được đảm bảo cho thời gian tìm kiếm.

### Lịch sử.

Ý tưởng về phép băm dường như được khởi xướng bởi H. P. Luhn, người đã viết một bản ghi nhớ nội bộ của IBM vào tháng 1 năm 1953 đề xuất việc sử dụng phương pháp nối dây chuyền; thực tế, đề xuất của ông là một trong những ứng dụng đầu tiên của danh sách tuyến tính liên kết. Ông đã chỉ ra sự đáng mong muốn của việc sử dụng các thùng chứa nhiều hơn một phần tử cho việc tìm kiếm ngoài. Không lâu sau đó, A. D. Lin đã phát triển phân tích của Luhn đi xa hơn, và đề xuất một kỹ thuật xử lý tràn sử dụng "các địa chỉ suy biến" (degenerative addresses); chẳng hạn, các bản ghi tràn từ thùng sơ cấp $2748$ được đặt vào thùng thứ cấp $274$; các bản ghi tràn từ thùng đó lại đi tới thùng cấp ba $27$, và cứ tiếp tục như vậy, giả sử có sự hiện diện của $10000$ thùng sơ cấp, $1000$ thùng thứ cấp, $100$ thùng cấp ba, v.v. Các hàm băm do Luhn đề xuất ban đầu mang bản chất số; ví dụ, ông kết hợp các cặp chữ số khóa liền kề bằng cách cộng chúng lại theo $\bmod 10$, sao cho $31415926$ sẽ được nén thành $4548$.

Vào khoảng cùng thời gian đó, ý tưởng về phép băm cũng nảy sinh một cách độc lập у một nhóm nhân viên IBM khác: Gene M. Amdahl, Elaine M. Boehme, N. Rochester, và Arthur L. Samuel, những người đang xây dựng một chương trình hợp dịch cho máy IBM 701. Để xử lý bài toán đụng độ, Amdahl đã khởi xướng ý tưởng định địa chỉ mở với thăm dò tuyến tính.

Mã hóa băm được mô tả lần đầu tiên trên các ấn phẩm công khai bởi Arnold I. Dumey, *Computers and Automation* **5**, 12 (December 1956), 6–9. Ông là người đầu tiên nhắc đến ý tưởng chia cho một số nguyên tố và sử dụng số dư làm địa chỉ băm. Bài báo thú vị của Dumey có nhắc đến phương pháp nối dây chuyền nhưng không nhắc đến định địa chỉ mở. A. P. Ershov ở Nga đã khám phá độc lập phương pháp định địa chỉ mở tuyến tính vào năm 1957 [*Doklady Akad. Nauk SSSR* **118** (1958), 427–430]; ông đã công bố các kết quả thực nghiệm về số lần thăm dò, phỏng đoán chính xác rằng số lần thăm dò trung bình cho mỗi phép tìm kiếm thành công là $< 2$ khi $N/M < 2/3$.

<!-- [Vol. 3 | Book Page 548 | PDF Page 559] -->
<a id="page-548"></a>

Một bài báo kinh điển của W. W. Peterson, *IBM J. Research & Development* **1** (1957), 130–146, là công trình lớn đầu tiên giải quyết bài toán tìm kiếm trong các tệp lớn. Peterson đã định nghĩa phương pháp định địa chỉ mở nói chung, phân tích hiệu năng của thăm dò đều, và đưa ra nhiều số liệu thống kê thực nghiệm về hành vi của định địa chỉ mở tuyến tính với các kích thước thùng khác nhau, đồng thời ghi nhận sự suy giảm hiệu năng xảy ra khi các phần tử bị xóa đi. Một bài khảo sát toàn diện khác về chủ đề này được công bố sáu năm sau đó bởi Werner Buchholz [*IBM Systems J.* **2** (1963), 86–111], người đã đưa ra một cuộc thảo luận đặc biệt xuất sắc về các hàm băm. Các phân tích đúng đắn cho Thuật toán L được công bố lần đầu tiên bởi A. G. Konheim và B. Weiss, *SIAM J. Appl. Math.* **14** (1966), 1266–1274; V. Podderjugin, *Wissenschaftliche Zeitschrift der Technischen Universität Dresden* **17** (1968), 1087–1089.

Cho đến thời điểm này, thăm dò tuyến tính là loại sơ đồ định địa chỉ mở duy nhất từng xuất hiện trong các tài liệu khoa học, nhưng một sơ đồ khác dựa trên việc thăm dò ngẫu nhiên lặp đi lặp lại bằng các hàm băm độc lập đã được một số người phát triển một cách độc lập (xem bài tập 48). Trong vài năm tiếp theo, kỹ thuật băm trở nên được sử dụng hết sức rộng rãi, nhưng hầu như không có thêm điều gì được công bố về nó. Sau đó Robert Morris đã viết một bài khảo sát có tầm ảnh hưởng rất lớn về chủ đề này [*CACM* **11** (1968), 38–44], trong đó ông giới thiệu ý tưởng thăm dò ngẫu nhiên với tụ cụm thứ cấp. Bài báo của Morris đã châm ngòi cho một làn sóng hoạt động sôi nổi mà đỉnh cao là Thuật toán D và các tinh chỉnh của nó.

Thật thú vị khi lưu ý rằng từ "hashing" (băm) dường như chưa bao giờ xuất hiện trên mặt báo in, với ý nghĩa hiện tại của nó, mãi cho đến cuối những năm 1960, mặc dù vào thời điểm đó nó đã trở thành biệt ngữ thông dụng ở nhiều nơi trên thế giới. Lần xuất hiện được xuất bản đầu tiên của từ này dường như là trong cuốn sách *Digital Computer System Principles* của H. Hellerman (New York: McGraw–Hill, 1967), 152; lần xuất hiện duy nhất trước đó trong số khoảng 60 tài liệu liên quan được tác giả nghiên cứu khi đang viết mục này là trong một bản ghi nhớ chưa xuất bản do W. W. Peterson viết vào năm 1961. Bằng một cách nào đó, động từ "to hash" đã trở thành thuật ngữ tiêu chuẩn một cách kỳ diệu cho phép biến đổi khóa vào khoảng giữa những năm 1960, thế nhưng chẳng có ai đủ liều lĩnh để sử dụng một từ ngữ kém trang trọng như vậy trên ấn phẩm in mãi cho đến năm 1967!

### Những phát triển về sau.

Nhiều tiến bộ trong lý thuyết và thực hành về băm đã được thực hiện kể từ khi tác giả chuẩn bị chương này lần đầu tiên vào năm 1972, mặc dù những ý tưởng cơ bản được thảo luận ở trên vẫn còn hữu ích cho các ứng dụng thông thường. Chẳng hạn, cuốn sách *Design and Analysis of Coalesced Hashing* của J. S. Vitter và W.-C. Chen (New York: Oxford Univ. Press, 1987) thảo luận và phân tích một số biến thể bổ ích của Thuật toán C.

Xét trên quan điểm thực tiễn, kỹ thuật băm quan trọng nhất được phát minh vào cuối những năm 1970 có lẽ là phương pháp mà Witold Litwin gọi là *băm tuyến tính* (linear hashing) [*Proc. 6th International Conf. on Very Large Databases* (1980), 212–223]. Băm tuyến tính — nhân tiện xin nói là chẳng liên quan gì đến kỹ thuật thăm dò tuyến tính cổ điển — cho phép số lượng địa chỉ băm tăng lên và/hoặc co lại một cách nhịp nhàng khi các phần tử được chèn vào và/hoặc bị xóa đi. Một cuộc thảo luận xuất sắc về băm

<!-- [Vol. 3 | Book Page 549 | PDF Page 560] -->
<a id="page-549"></a>

tuyến tính, bao gồm các so sánh với những phương pháp khác cho tìm kiếm trong, đã được Per-Åke Larson đưa ra trong *CACM* **31** (1988), 446–457; xem thêm W. G. Griswold và G. M. Townsend, *Software Practice & Exp.* **23** (1993), 351–367, về những cải tiến khi có nhiều bảng lớn và/hoặc nhỏ cùng hiện diện đồng thời. Băm tuyến tính cũng có thể được sử dụng cho các cơ sở dữ liệu khổng lồ được phân tán giữa nhiều địa điểm khác nhau trên một mạng [xem Litwin, Neimat, và Schneider, *ACM Trans. Database Syst.* **21** (1996), 480–525]. Một sơ đồ thay thế có tên là *băm mở rộng được* (extendible hashing), có tính chất là cần tối đa hai lần tham chiếu tới các trang ngoài để truy hồi bất kỳ bản ghi nào, đã được đề xuất vào khoảng cùng thời gian đó bởi R. Fagin, J. Nievergelt, N. Pippenger, và H. R. Strong [*ACM Trans. Database Syst.* **4** (1979), 315–344]. Cả băm tuyến tính lẫn băm mở rộng được đều được ưa chuộng hơn so với các *B*-cây của Mục 6.2.4, khi thứ tự của các khóa là không quan trọng.

Trong lĩnh vực lý thuyết, những phương pháp phức tạp hơn đã được nghĩ ra mà nhờ đó ta có thể đảm bảo thời gian tối đa $O(1)$ cho mỗi lần truy cập, với thời gian khấu hao (amortized time) trung bình $O(1)$ cho mỗi phép chèn và xóa, bất kể các khóa đang được kiểm tra là gì; hơn nữa, tổng dung lượng lưu trữ được sử dụng tại bất kỳ thời điểm nào bị chặn bởi một hằng số nhân với số lượng phần tử hiện đang có mặt, cộng với một hằng số cộng thêm khác. Kết quả này, được xây dựng dựa trên những ý tưởng của Fredman, Komlós, và Szemerédi [*JACM* **31** (1984), 538–544], là của Dietzfelbinger, Karlin, Mehlhorn, Meyer auf der Heide, Rohnert, và Tarjan [*SICOMP* **23** (1994), 738–761].

## BÀI TẬP

1. $[20]$ Khi tới lệnh `9H` trong Bảng 1, nội dung của `rI1` có thể nhỏ nhất và lớn nhất là bao nhiêu, giả sử rằng các byte 1, 2, 3 của $K$ mỗi byte đều chứa các mã ký tự chữ cái nhỏ hơn $30$?

2. $[20]$ Hãy tìm một từ tiếng Anh tương đối thông dụng không có trong Bảng 1 mà có thể được thêm vào bảng đó mà không cần thay đổi chương trình.

3. $[23]$ Hãy giải thích tại sao không có chương trình nào bắt đầu bằng năm lệnh
```mixal
LD1  K(1:1)   hoặc   LD1N K(1:1)
LD2  K(2:2)   hoặc   LD2N K(2:2)
INC1 a,2
LD2  K(3:3)
J2Z  9F
```
có thể được dùng để thay cho chương trình phức tạp hơn trong Bảng 1, với bất kỳ hằng số $a$ nào, bởi vì các địa chỉ duy nhất sẽ không được tạo ra cho các khóa đã cho.

4. $[M30]$ Cần mời bao nhiêu người tới dự một bữa tiệc để nhiều khả năng có *ba* người có cùng ngày sinh?

5. $[15]$ Anh B. C. Dull đang viết một trình biên dịch FORTRAN sử dụng máy tính `MIX` thập phân, và anh cần một bảng ký hiệu để theo dõi tên của các biến trong chương trình FORTRAN đang được biên dịch. Những tên này bị giới hạn có độ dài tối đa mười ký tự. Anh quyết định sử dụng một bảng băm với $M = 100$, và dùng hàm băm nhanh $h(K) = \text{byte tận cùng bên trái của } K$. Đây có phải là một ý tưởng hay không?

6. $[15]$ Có khôn ngoan không nếu đổi hai lệnh đầu tiên của (3) thành `LDA K; ENTX 0`?

7. $[HM30]$ (*Băm đa thức.*) Mục đích của bài tập này là xem xét việc xây dựng các đa thức $P(x)$ chẳng hạn như (10), giúp chuyển đổi các khóa $n$ bit thành các địa chỉ $m$ bit,

<!-- [Vol. 3 | Book Page 550 | PDF Page 561] -->
<a id="page-550"></a>

theo một cách sao cho các khóa phân biệt khác nhau ở từ $t$ bit trở xuống sẽ băm ra các địa chỉ khác nhau. Cho trước $n$ và $t \le n$, và cho trước một số nguyên $k$ sao cho $n$ là ước của $2^k - 1$, ta sẽ xây dựng đa thức có bậc $m$ là một hàm theo $n$, $t$, và $k$. (Thông thường $n$ được tăng thêm, nếu cần, để $k$ có thể được chọn tương đối nhỏ.)

Gọi $S$ là tập hợp các số nguyên nhỏ nhất sao cho $\{1, 2, \dots, t\} \subseteq S$ và $(2j) \bmod n \in S$ với mọi $j \in S$. Ví dụ, khi $n = 15$, $k = 4$, và $t = 6$, ta có $S = \{1, 2, 3, 4, 5, 6, 8, 10, 12, 9\}$. Bây giờ ta định nghĩa đa thức $P(x) = \prod_{j \in S} (x - \alpha^j)$, trong đó $\alpha$ là một phần tử có cấp $n$ trong trường hữu hạn $\text{GF}(2^k)$, và các hệ số của $P(x)$ được tính trong trường này. Bậc $m$ của $P(x)$ là số phần tử của $S$. Vì $\alpha^{2j}$ là một nghiệm của $P(x)$ bất cứ khi nào $\alpha^j$ là một nghiệm, suy ra các hệ số $p_j$ của $P(x)$ thỏa mãn $p_j^2 = p_j$, nên chúng bằng $0$ hoặc $1$.

Hãy chứng minh rằng nếu $R(x) = r_{n-1}x^{n-1} + \cdots + r_1 x + r_0$ là một đa thức khác không bất kỳ modulo $2$, với tối đa $t$ hệ số khác không, thì $R(x)$ không phải là một bội của $P(x)$ modulo $2$. [Từ đó suy ra rằng hàm băm tương ứng hoạt động đúng như đã quảng cáo.]

8. $[M34]$ (*Định lý ba khoảng cách.*) Cho $\theta$ là một số vô tỷ giữa $0$ và $1$, có biểu diễn liên phân số chính quy theo ký hiệu của Mục 4.5.3 là $\theta = //a_1, a_2, a_3, \dots//$. Đặt $q_0 = 0$, $p_0 = 1$, $q_1 = 1$, $p_1 = 0$, và $q_{k+1} = a_k q_k + q_{k-1}$, $p_{k+1} = a_k p_k + p_{k-1}$ với $k \ge 1$. Gọi $\{x\}$ ký hiệu $x \bmod 1 = x - \lfloor x \rfloor$, và $\{x\}^+$ ký hiệu $x - \lceil x \rceil + 1$. Khi các điểm $\{\theta\}, \{2\theta\}, \{3\theta\}, \dots$ lần lượt được chèn vào đoạn $[0\,..\,1]$, giả sử các đoạn thẳng được đánh số khi chúng xuất hiện theo cách sao cho đoạn đầu tiên có một độ dài cho trước mang số $0$, đoạn tiếp theo mang số $1$, v.v. Hãy chứng minh rằng tất cả các khẳng định sau đây đều đúng: Đoạn số $s$ có độ dài $\{t\theta\}$, trong đó $t = r q_k + q_{k-1}$ và $0 \le r < a_k$ và $k$ chẵn và $0 \le s < q_k$, có đầu mút trái là $\{s\theta\}$ và đầu mút phải là $\{(s + t)\theta\}^+$. Đoạn số $s$ có độ dài $1 - \{t\theta\}$, trong đó $t = r q_k + q_{k-1}$ và $0 \le r < a_k$ và $k$ lẻ và $0 \le s < q_k$, có đầu mút trái là $\{(s + t)\theta\}$ và đầu mút phải là $\{s\theta\}^+$. Mọi số nguyên dương $n$ đều có thể được biểu diễn duy nhất dưới dạng $n = r q_k + q_{k-1} + s$ với một $k \ge 1$, $1 \le r \le a_k$, và $0 \le s < q_k$ nào đó. Theo biểu diễn này, ngay trước khi điểm $\{n\theta\}$ được chèn vào, $n$ đoạn hiện diện bao gồm
   - $s$ đoạn đầu tiên (được đánh số $0, \dots, s - 1$) có độ dài $\{(-1)^k(r q_k + q_{k-1})\theta\}$;
   - $n - q_k$ đoạn đầu tiên (được đánh số $0, \dots, n - q_k - 1$) có độ dài $\{(-1)^k q_k \theta\}$;
   - $q_k - s$ đoạn cuối cùng (được đánh số $s, \dots, q_k - 1$) có độ dài $\{(-1)^k((r - 1)q_k + q_{k-1})\theta\}$.

Thao tác chèn $\{n\theta\}$ sẽ loại bỏ đoạn số $s$ thuộc loại thứ ba và chuyển đổi nó thành đoạn số $s$ thuộc loại thứ nhất và đoạn số $n - q_k$ thuộc loại thứ hai.

9. $[M30]$ Khi ta lần lượt chèn các điểm $\{\theta\}, \{2\theta\}, \dots$ vào đoạn $[0\,..\,1]$, Định lý S khẳng định rằng mỗi điểm mới luôn chia tách một trong những đoạn còn lại lớn nhất. Nếu đoạn $[a\,..\,c]$ qua đó bị chia thành hai phần $[a\,..\,b]$, $[b\,..\,c]$, ta có thể gọi đó là một *phép chia tồi* (bad break) nếu một trong hai phần này dài hơn gấp đôi phần kia, tức là nếu $b - a > 2(c - b)$ hoặc $c - b > 2(b - a)$.

Hãy chứng minh rằng các phép chia tồi sẽ xảy ra tại một $\{n\theta\}$ nào đó trừ phi $\theta \bmod 1 = \phi^{-1}$ hoặc $\phi^{-2}$; và hai giá trị sau của $\theta$ *không bao giờ* tạo ra các phép chia tồi.

10. $[M38]$ (R. L. Graham.) Nếu $\theta, \alpha_1, \dots, \alpha_d$ là các số thực với $\alpha_1 = 0$, và nếu $n_1, \dots, n_d$ là các số nguyên dương, và nếu các điểm $\{n\theta + \alpha_j\}$ được chèn vào đoạn $[0\,..\,1]$ với $0 \le n < n_j$ và $1 \le j \le d$, hãy chứng minh rằng $n_1 + \cdots + n_d$ đoạn thu được (có thể rỗng) có tối đa $3d$ độ dài khác nhau.

11. $[16]$ Các phép tìm kiếm thành công thường diễn ra phổ biến hơn các phép tìm kiếm không thành công. Vì vậy, liệu có phải là một ý tưởng hay nếu đổi chỗ các dòng 12–13 của Chương trình C với các dòng 10–11?

<!-- [Vol. 3 | Book Page 551 | PDF Page 562] -->
<a id="page-551"></a>

12. ► $[21]$ Hãy chỉ ra rằng Chương trình C có thể được viết lại sao cho chỉ có duy nhất một lệnh nhảy có điều kiện trong vòng lặp trong. So sánh thời gian chạy của chương trình cải biên với chương trình gốc.

13. ► $[24]$ (*Các khóa rút gọn.*) Cho $h(K)$ là một hàm băm, và gọi $q(K)$ là một hàm của $K$ sao cho $K$ có thể được xác định một khi biết $h(K)$ và $q(K)$. Ví dụ, trong phép băm chia ta có thể đặt $h(K) = K \bmod M$ và $q(K) = \lfloor K/M \rfloor$; trong phép băm nhân ta có thể cho $h(K)$ là các bit dẫn đầu của $(AK/w) \bmod 1$, còn $q(K)$ có thể là các bit còn lại.

Hãy chỉ ra rằng khi phương pháp nối dây chuyền được sử dụng mà không xếp chồng các danh sách, ta chỉ cần lưu trữ $q(K)$ thay vì $K$ trong mỗi bản ghi. (Việc này gần như tiết kiệm được toàn bộ không gian cần thiết cho các trường liên kết.) Hãy sửa đổi Thuật toán C sao cho nó cho phép các khóa rút gọn như vậy bằng cách tránh làm chồng lấp các danh sách, nhưng vẫn không sử dụng thêm các ô nhớ phụ cho các bản ghi tràn.

14. $[24]$ (E. W. Elcock.) Hãy chỉ ra rằng có thể cho một bảng băm lớn *chia sẻ bộ nhớ* với bất kỳ số lượng danh sách liên kết nào khác. Giả sử mỗi từ máy của vùng danh sách có một trường `TAG` 2 bit và hai trường liên kết gọi là `LINK` và `AUX`, với cách diễn giải sau đây:
   - $\text{TAG}(P) = 0$ chỉ một từ máy nằm trong danh sách không gian khả dụng; $\text{LINK}(P)$ trỏ tới mục tiếp theo trong danh sách này, còn $\text{AUX}(P)$ không được sử dụng.
   - $\text{TAG}(P) = 1$ chỉ một từ máy đang được sử dụng mà tại đó $P$ không phải là địa chỉ băm của bất kỳ khóa nào trong bảng băm; các trường khác của từ máy tại vị trí $P$ có thể có bất kỳ định dạng mong muốn nào.
   - $\text{TAG}(P) = 2$ chỉ ra rằng $P$ là địa chỉ băm của ít nhất một khóa; $\text{AUX}(P)$ trỏ tới một danh sách liên kết xác định tất cả các khóa như vậy, và $\text{LINK}(P)$ trỏ tới một từ máy khác trong bộ nhớ danh sách. Bất cứ khi nào một từ máy có $\text{TAG}(P) = 2$ được truy cập trong quá trình xử lý bất kỳ danh sách nào, ta đặt $P \leftarrow \text{LINK}(P)$ lặp đi lặp lại cho đến khi gặp một từ máy có $\text{TAG}(P) \le 1$. (Để đạt hiệu quả, khi đó ta cũng có thể thay đổi các liên kết trước đó để không cần phải nhảy qua cùng các mục đó lặp đi lặp lại nhiều lần.)

Hãy xác định các thuật toán thích hợp để chèn và truy hồi các khóa trong một bảng băm như vậy.

15. $[16]$ Tại sao việc Thuật toán L và Thuật toán D báo hiệu tràn khi $N = M - 1$ thay vì khi $N = M$ lại là một ý tưởng hay?

16. $[10]$ Chương trình L nói rằng $K$ không được bằng không. Nhưng chẳng phải thực ra nó vẫn hoạt động ngay cả khi $K$ bằng không hay sao?

17. $[15]$ Tại sao không đơn giản định nghĩa $h_2(K) = h_1(K)$ trong (25), khi $h_1(K) \ne 0$?

18. ► $[21]$ (31) tốt hơn hay kém hơn (30), khi dùng để thay thế cho các dòng 10–13 của Chương trình D? Hãy đưa ra câu trả lời của bạn dựa trên cơ sở các giá trị trung bình của $A$, $S1$, và $C$.

19. $[40]$ Hãy kiểm tra bằng thực nghiệm tác động của việc hạn chế miền giá trị của $h_2(K)$ trong Thuật toán D, sao cho (a) $1 \le h_2(K) \le r$ với $r = 1, 2, 3, \dots, 10$; (b) $1 \le h_2(K) \le \rho M$ với $\rho = \frac{1}{10}, \frac{2}{10}, \dots, \frac{9}{10}$.

20. $[M25]$ (R. Krutar.) Hãy thay đổi Thuật toán D như sau, tránh dùng hàm băm $h_2(K)$: Ở bước D3, đặt $c \leftarrow 0$; và ở đầu bước D4, đặt $c \leftarrow c + 1$. Chứng minh rằng nếu $M = 2^m$, dãy thăm dò tương ứng $h_1(K)$, $(h_1(K) - 1) \bmod M$, $\dots$, $\bigl(h_1(K) - \binom{M}{2}\bigr) \bmod M$ sẽ là một hoán vị của $\{0, 1, \dots, M - 1\}$. Khi phương pháp "thăm dò bậc hai" (quadratic probing) này được lập trình cho máy `MIX`, nó so sánh với ba chương trình được xét trong Hình 42 như thế nào, giả sử rằng thuật toán hành xử giống như thăm dò ngẫu nhiên với tụ cụm thứ cấp?

<!-- [Vol. 3 | Book Page 552 | PDF Page 563] -->
<a id="page-552"></a>

21. ► $[20]$ Giả sử rằng ta muốn xóa một bản ghi khỏi một bảng được xây dựng bằng Thuật toán D, đánh dấu nó là "đã xóa" như được gợi ý trong chính văn. Ta có nên giảm cả biến $N$ được dùng để điều khiển Thuật toán D hay không?

22. $[27]$ Chứng minh rằng Thuật toán R để lại bảng giống hệt như trạng thái lẽ ra nó phải có nếu $\text{KEY}[i]$ chưa bao giờ được chèn vào ngay từ đầu.

23. ► $[33]$ Hãy thiết kế một thuật toán tương tự như Thuật toán R, để xóa các mục khỏi một bảng băm nối dây chuyền đã được xây dựng bằng Thuật toán C.

24. $[M20]$ Giả sử rằng tập hợp tất cả các khóa khả dĩ có thể xuất hiện có $MP$ phần tử, trong đó có đúng $P$ khóa băm vào bất kỳ địa chỉ cho trước nào. (Trong các trường hợp thực tế, $P$ rất lớn; chẳng hạn, nếu các khóa là các số 10 chữ số tùy ý và nếu $M = 10^3$, ta có $P = 10^7$.) Giả thiết rằng $M \ge 7$ và $N = 7$. Nếu bảy khóa phân biệt được chọn ngẫu nhiên từ tập hợp tất cả các khóa khả dĩ, xác suất chính xác để thu được dãy băm $1\ 2\ 6\ 2\ 1\ 6\ 1$ (tức là $h(K_1) = 1$, $h(K_2) = 2$, $\dots$, $h(K_7) = 1$) là bao nhiêu, biểu diễn dưới dạng một hàm theo $M$ và $P$?

25. $[M19]$ Giải thích tại sao Công thức (39) lại đúng.

26. $[M20]$ Có bao nhiêu dãy băm $a_1\,a_2\dots a_9$ mang lại mẫu các ô bị chiếm chỗ (21), khi sử dụng thăm dò tuyến tính?

27. $[M27]$ Hoàn tất phép chứng minh Định lý K. [*Gợi ý:* Đặt

$$s(n, x, y) = \sum_k \binom{n}{k} (x + k)^{k+1} (y - k)^{n-k-1} (y - n);$$

sử dụng định lý nhị thức Abel, Công thức 1.2.6–(16), để chứng minh rằng $s(n, x, y) = x(x + y)^n + n s(n - 1, x + 1, y - 1)$.]

28. $[M30]$ Vào thời xưa khi máy tính còn chậm hơn bây giờ rất nhiều, người ta có thể nhìn các bóng đèn nhấp nháy và thấy được Thuật toán L đang chạy nhanh đến đâu. Khi bảng bắt đầu đầy lên, một số mục sẽ được xử lý rất nhanh, trong khi những mục khác lại mất rất nhiều thời gian.

Trải nghiệm này gợi ý rằng độ lệch chuẩn của số lần thăm dò trong một phép tìm kiếm không thành công là khá cao, khi sử dụng thăm dò tuyến tính. Hãy tìm một công thức biểu diễn phương sai theo các hàm $Q_r$ được định nghĩa trong Định lý K, và ước lượng phương sai khi $N = \alpha M$ lúc $M \to \infty$.

29. $[M21]$ (*Bài toán đỗ xe.*) Một con phố một chiều nọ có $m$ chỗ đỗ xe nằm liên tiếp thành một hàng, được đánh số từ $1$ đến $m$. Một người đàn ông cùng người vợ đang ngủ gật lái xe đi ngang qua, và đột nhiên bà vợ tỉnh giấc và ra lệnh cho ông đỗ xe ngay lập tức. Ông chồng ngoan ngoãn đỗ vào chỗ trống đầu tiên; nhưng nếu không còn chỗ trống nào mà ông có thể đi tới mà không cần lùi xe (tức là, nếu vợ ông thức dậy khi chiếc xe tiến tới chỗ số $k$, nhưng các chỗ $k, k + 1, \dots, m$ đều đã kín hết), ông đành bày tỏ sự tiếc nuối và lái xe đi tiếp.

Thực tế, giả sử điều này xảy ra đối với $n$ chiếc xe khác nhau, trong đó bà vợ thứ $j$ thức dậy vừa kịp lúc để đỗ vào chỗ $a_j$. Trong bao nhiêu dãy $a_1\dots a_n$ thì tất cả các xe đều sẽ đỗ được an toàn, giả thiết rằng con phố ban đầu hoàn toàn trống và không có ai rời đi sau khi đã đỗ xe? Ví dụ, khi $m = n = 9$ và $a_1\dots a_9 = 3\ 1\ 4\ 1\ 5\ 9\ 2\ 6\ 5$, các xe sẽ đỗ được như sau:

![Bài tập 29 các xe đã đỗ](../../assets/vol3/fig_p552_ex29_cars.png)

[*Gợi ý:* Sử dụng phân tích của thăm dò tuyến tính.]

<!-- [Vol. 3 | Book Page 553 | PDF Page 564] -->
<a id="page-553"></a>

30. $[M38]$ Khi $n = m$ trong bài toán đỗ xe của bài tập 29, hãy chứng minh rằng tất cả các xe đều đỗ được khi và chỉ khi tồn tại một hoán vị $p_1\,p_2\dots p_n$ của $\{1, 2, \dots, n\}$ sao cho $a_j \le p_j$ với mọi $j$.

31. $[M40]$ Khi $n = m$ trong bài toán đỗ xe của bài tập 29, số lượng nghiệm hóa ra là $(n + 1)^{n-1}$; và từ bài tập 2.3.4.4–22 ta biết rằng con số này đúng bằng số lượng cây tự do trên $n + 1$ đỉnh có nhãn! Hãy tìm một mối liên hệ thú vị giữa các dãy đỗ xe và các cây.

32. $[M27]$ Chứng minh rằng hệ phương trình (44) có một nghiệm duy nhất $(c_0, c_1, \dots, c_{M-1})$, bất cứ khi nào $b_0, b_1, \dots, b_{M-1}$ là các số nguyên không âm có tổng nhỏ hơn $M$. Hãy thiết kế một thuật toán để tìm nghiệm đó.

33. ► $[M23]$ Hãy giải thích tại sao (51) chỉ là một xấp xỉ cho số lần thăm dò trung bình thực sự được thực hiện bởi Thuật toán L. Có điểm gì trong phép suy diễn ra (51) là không hoàn toàn chính xác một cách chặt chẽ?

34. ► $[M23]$ Mục đích của bài tập này là khảo sát số lần thăm dò trung bình trong một bảng băm nối dây chuyền khi các danh sách được giữ tách biệt như trong Hình 38.
   - a) $P_{Nk}$, xác suất để một danh sách cho trước có độ dài $k$, khi $M^N$ dãy băm (35) có khả năng xảy ra như nhau, là bao nhiêu?
   - b) Tìm hàm sinh $P_n(z) = \sum_{k \ge 0} P_{Nk} z^k$.
   - c) Biểu diễn số lần thăm dò trung bình cho một phép tìm kiếm thành công theo hàm sinh này.
   - d) Suy ra số lần thăm dò trung bình trong một phép tìm kiếm *không thành công*, xét các biến thể của cấu trúc dữ liệu trong đó sử dụng các quy ước sau: (i) việc băm luôn trỏ tới một đầu danh sách (xem Hình 38); (ii) việc băm trỏ tới một vị trí bảng (xem Hình 40), nhưng tất cả các khóa ngoại trừ khóa đầu tiên của một danh sách đều đi vào một vùng tràn riêng biệt; (iii) việc băm trỏ tới một vị trí bảng và tất cả các mục đều xuất hiện trong bảng băm.

35. $[M24]$ Tiếp tục bài tập 34, số lần thăm dò trung bình trong một phép tìm kiếm không thành công là bao nhiêu khi các danh sách riêng lẻ được giữ theo thứ tự giá trị khóa của chúng? Hãy xét các cấu trúc dữ liệu (i), (ii), và (iii).

36. $[M23]$ Tiếp tục bài tập 34(d), hãy tìm *phương sai* của số lần thăm dò khi phép tìm kiếm không thành công, sử dụng các cấu trúc dữ liệu (i) và (ii).

37. ► $[M29]$ Công thức (19) cho biết số lần thăm dò trung bình trong phương pháp nối dây chuyền tách biệt khi phép tìm kiếm thành công; *phương sai* của số lần thăm dò đó là bao nhiêu?

38. $[M32]$ (*Băm cây.*) Một lập trình viên thông minh có thể thử sử dụng các cây tìm kiếm nhị phân thay vì các danh sách tuyến tính trong phương pháp nối dây chuyền, qua đó kết hợp Thuật toán 6.2.2T với phép băm. Hãy phân tích số lần thăm dò trung bình cần thiết bởi thuật toán kết hợp này, cho cả các phép tìm kiếm thành công lẫn không thành công. [*Gợi ý:* Xem Công thức 5.2.1–(15).]

39. $[M28]$ Gọi $c_N(k)$ là tổng số lượng danh sách có độ dài $k$ được hình thành khi áp dụng Thuật toán C cho tất cả $M^N$ dãy băm (35). Hãy tìm một hệ thức truy hồi trên các số $c_N(k)$ cho phép xác định một công thức đơn giản cho tổng

$$S_N = \sum_k \binom{k}{2} c_N(k).$$

$S_N$ có liên hệ như thế nào với số lần thăm dò trong một phép tìm kiếm không thành công bằng Thuật toán C?

40. $[M33]$ Công thức (15) cho biết số lần thăm dò trung bình được sử dụng bởi Thuật toán C trong một phép tìm kiếm không thành công; *phương sai* của số lần thăm dò đó là bao nhiêu?

<!-- [Vol. 3 | Book Page 554 | PDF Page 565] -->
<a id="page-554"></a>

41. $[M40]$ Hãy phân tích $T_N$, số lần trung bình mà chỉ số $R$ bị giảm đi $1$ khi phần tử thứ $(N + 1)$ đang được chèn bởi Thuật toán C.

42. ► $[M20]$ Hãy suy ra (17), xác suất để Thuật toán C thành công ngay lập tức.

43. $[HM44]$ Hãy phân tích một cải biên của Thuật toán C sử dụng một bảng có kích thước $M' \ge M$. Chỉ có $M$ vị trí đầu tiên được dùng để băm, nên $M' - M$ nút trống đầu tiên được tìm thấy ở bước C5 sẽ nằm ở các vị trí dư thêm của bảng. Với $M'$ cố định, sự lựa chọn $M$ nào trong phạm vi $1 \le M \le M'$ dẫn đến hiệu năng tốt nhất?

44. $[M43]$ (*Thăm dò ngẫu nhiên với tụ cụm thứ cấp.*) Mục tiêu của bài tập này là xác định số lần thăm dò kỳ vọng trong sơ đồ định địa chỉ mở với dãy thăm dò

$$h(K), \quad \bigl(h(K) + p_1\bigr) \bmod M, \quad \bigl(h(K) + p_2\bigr) \bmod M, \quad \dots, \quad \bigl(h(K) + p_{M-1}\bigr) \bmod M,$$

trong đó $p_1\,p_2\dots p_{M-1}$ là một hoán vị được chọn ngẫu nhiên của $\{1, 2, \dots, M - 1\}$ phụ thuộc vào $h(K)$. Nói cách khác, tất cả các khóa có cùng giá trị $h(K)$ đều đi theo cùng một dãy thăm dò, và $(M - 1)!^M$ cách chọn khả dĩ của $M$ dãy thăm dò có tính chất này đều có khả năng xảy ra như nhau.

Tình huống này có thể được mô hình hóa chính xác bằng thủ tục thử nghiệm sau đây được thực hiện trên một mảng tuyến tính ban đầu trống có kích thước $m$. Thực hiện thao tác sau đây $n$ lần: "Với xác suất $p$, chiếm chỗ vị trí trống tận cùng bên trái. Ngược lại (tức là, với xác suất $q = 1 - p$), chọn bất kỳ vị trí bảng nào ngoại trừ vị trí ở ngoài cùng bên trái, với mỗi vị trí trong số $m - 1$ vị trí này đều có khả năng như nhau. Nếu vị trí được chọn còn trống, hãy chiếm chỗ nó; ngược lại, chọn *bất kỳ* vị trí trống nào (bao gồm cả vị trí tận cùng bên trái) và chiếm chỗ nó, coi mỗi vị trí trống đều có khả năng như nhau."

Ví dụ, khi $m = 5$ và $n = 3$, cấu hình mảng sau một thử nghiệm như vậy sẽ là (đã chiếm chỗ, đã chiếm chỗ, trống, đã chiếm chỗ, trống) với xác suất

$$\tfrac{7}{192}qqq + \tfrac{1}{6}pqq + \tfrac{1}{6}qpq + \tfrac{11}{64}qqp + \tfrac{1}{3}ppq + \tfrac{1}{4}pqp + \tfrac{1}{4}qpp.$$

(Thủ tục này tương ứng với thăm dò ngẫu nhiên có tụ cụm thứ cấp, khi $p = 1/m$, bởi vì ta có thể đánh số lại các mục bảng sao cho một dãy thăm dò cụ thể là $0, 1, 2, \dots$ còn tất cả các dãy khác là ngẫu nhiên.)

Hãy tìm một công thức cho số lượng trung bình các vị trí bị chiếm chỗ ở phía bên trái của mảng (cụ thể là $2$ trong ví dụ trên). Đồng thời tìm giá trị tiệm cận của đại lượng này khi $p = 1/m$, $n = \alpha(m + 1)$, và $m \to \infty$.

45. $[M43]$ Hãy giải bài toán tương tự bài tập 44 với *tụ cụm cấp ba* (tertiary clustering), khi dãy thăm dò bắt đầu bằng $h_1(K)$, $\bigl(h_1(K) + h_2(K)\bigr) \bmod M$, và các lần thăm dò tiếp theo được chọn ngẫu nhiên chỉ phụ thuộc vào $h_1(K)$ và $h_2(K)$. (Như vậy $(M - 2)!^{M(M-1)}$ cách chọn khả dĩ của $M(M - 1)$ dãy thăm dò có tính chất này được coi là có khả năng xảy ra như nhau.) Thủ tục này có tương đương tiệm cận với thăm dò đều hay không?

46. $[M42]$ Hãy xác định $C'_N$ và $C_N$ cho phương pháp định địa chỉ mở sử dụng dãy thăm dò

$$h(K), \ 0, \ 1, \ \dots, \ h(K) - 1, \ h(K) + 1, \ \dots, \ M - 1.$$

47. $[M25]$ Tìm số lần thăm dò trung bình cần thiết bởi định địa chỉ mở khi dãy thăm dò là

$$h(K), \ h(K) - 1, \ h(K) + 1, \ h(K) - 2, \ h(K) + 2, \ \dots.$$

Dãy thăm dò này từng được đề xuất bởi vì tất cả các khoảng cách giữa những lần thăm dò liên tiếp đều phân biệt khi $M$ chẵn. [*Gợi ý:* Tìm ra mẹo giải thì bài toán này rất dễ.]

<!-- [Vol. 3 | Book Page 555 | PDF Page 566] -->
<a id="page-555"></a>

48. ► $[M21]$ Hãy phân tích phương pháp định địa chỉ mở thăm dò các vị trí $h_1(K)$, $h_2(K)$, $h_3(K), \dots$, khi cho trước một dãy vô hạn các hàm băm ngẫu nhiên độc lập từng đôi một $\langle h_n(K) \rangle$. Trong thiết lập này, có thể thăm dò cùng một vị trí hai lần, chẳng hạn nếu $h_1(K) = h_2(K)$, nhưng những sự trùng hợp như vậy khá khó xảy ra cho đến khi bảng trở nên đầy.

49. $[HM24]$ Tổng quát hóa bài tập 34 cho trường hợp $b$ bản ghi trên mỗi thùng, hãy xác định số lần thăm dò (số lần truy cập bộ nhớ ngoài) trung bình $C_N$ và $C'_N$, đối với phương pháp nối dây chuyền với các danh sách tách biệt, giả sử rằng một danh sách chứa $k$ phần tử đòi hỏi $\max(1, k - b + 1)$ lần thăm dò trong một phép tìm kiếm không thành công. Thay vì sử dụng xác suất chính xác $P_{Nk}$ như trong bài tập 34, hãy dùng *xấp xỉ Poisson*

$$\begin{aligned}
\binom{N}{k}\left(\frac{1}{M}\right)^k\left(1 - \frac{1}{M}\right)^{N-k} &= \frac{N}{M}\frac{N-1}{M}\cdots\frac{N-k+1}{M}\left(1 - \frac{1}{M}\right)^N\left(1 - \frac{1}{M}\right)^{-k}\frac{1}{k!} \\
&= \frac{e^{-\rho}\rho^k}{k!}\bigl(1 + O(k^2/M)\bigr),
\end{aligned}$$

có hiệu lực với $N = \rho M$ và $k \le \sqrt{M}$ khi $M \to \infty$; hãy suy ra các công thức (57) và (58).

50. $[M20]$ Chứng minh rằng $Q_1(M, N) = M - (M - N - 1)Q_0(M, N)$, theo ký hiệu của (42). [*Gợi ý:* Trước hết hãy chứng minh rằng $Q_1(M, N) = (N + 1)Q_0(M, N) - N Q_0(M, N - 1)$.]

51. $[HM17]$ Biểu diễn hàm $R(\alpha, n)$ được định nghĩa trong (55) theo hàm $Q_0$ được định nghĩa trong (42).

52. $[HM20]$ Chứng minh rằng $Q_0(M, N) = \int_0^\infty e^{-t}(1 + t/M)^N\,dt$.

53. $[HM20]$ Chứng minh rằng hàm $R(\alpha, n)$ có thể được biểu diễn theo hàm gamma không đầy đủ, và sử dụng kết quả của bài tập 1.2.11.3–9 để tìm giá trị tiệm cận của $R(\alpha, n)$ đến độ chính xác $O(n^{-2})$ khi $n \to \infty$, với $\alpha < 1$ cố định.

54. $[HM28]$ Chứng minh rằng khi $b = 1$, Công thức (61) tương đương với Công thức (23). *Gợi ý:* Ta có

$$t_n(\alpha) = \frac{(-1)^{n-1}}{n!\,\alpha} \sum_{m > n} \frac{(-n\alpha)^m}{m(m - 1)(m - n - 1)!}.$$

55. $[HM43]$ Tổng quát hóa mô hình Schay–Spruth, được thảo luận sau Định lý P, cho trường hợp $M$ thùng kích thước $b$. Chứng minh rằng $C(z)$ bằng $Q(z)/(B(z) - z^b)$, trong đó $Q(z)$ là một đa thức bậc $b$ và $Q(1) = 0$. Chỉ ra rằng số lần thăm dò trung bình là

$$1 + \frac{M}{N}C'(1) = 1 + \frac{1}{b}\left(\frac{1}{1 - q_1} + \cdots + \frac{1}{1 - q_{b-1}} - \frac{1}{2}\frac{B''(1) - b(b - 1)}{B'(1) - b}\right),$$

trong đó $q_1, \dots, q_{b-1}$ là các nghiệm của $Q(z)/(z - 1)$. Thay phân phối xác suất nhị thức $B(z)$ bằng xấp xỉ Poisson $P(z) = e^{b\alpha(z-1)}$, trong đó $\alpha = N/Mb$, và sử dụng công thức nghịch đảo Lagrange (xem Công thức 2.3.4.4–(9) và bài tập 4.7–8), hãy rút gọn câu trả lời của bạn về Công thức (61).

56. $[HM43]$ Tổng quát hóa Định lý K, thu lấy một phân tích chính xác cho thăm dò tuyến tính với các thùng kích thước $b$. Số lần thăm dò tiệm cận trong một phép tìm kiếm thành công khi bảng đầy ($N = Mb$) là bao nhiêu?

57. $[M47]$ Liệu cách gán xác suất đều cho các dãy thăm dò có mang lại giá trị nhỏ nhất của $C_N$, xét trên tất cả các phương pháp định địa chỉ mở hay không?

58. $[M21]$ (S. C. Johnson.) Tìm mười hoán vị trên $\{0, 1, 2, 3, 4\}$ tương đương với thăm dò đều theo nghĩa của Định lý U.

<!-- [Vol. 3 | Book Page 556 | PDF Page 567] -->
<a id="page-556"></a>

59. $[M25]$ Chứng minh rằng nếu một cách gán xác suất cho các hoán vị tương đương với thăm dò đều, theo nghĩa của Định lý U, thì số lượng hoán vị có xác suất khác không vượt quá $M^a$ với bất kỳ số mũ cố định $a$ nào, khi $M$ đủ lớn.

60. $[M47]$ Ta nói rằng một sơ đồ định địa chỉ mở có liên quan đến *băm đơn* (single hashing) nếu nó sử dụng đúng $M$ dãy thăm dò, mỗi dãy bắt đầu bằng một giá trị khả dĩ của $h(K)$, và mỗi dãy xuất hiện với xác suất $1/M$.

Liệu các sơ đồ băm đơn tốt nhất (theo nghĩa đạt cực tiểu $C_N$) có tốt hơn về mặt tiệm cận so với các sơ đồ ngẫu nhiên được mô tả bởi (29) hay không? Cụ thể, liệu có phải $C_{\alpha M} \ge 1 + \frac{1}{2}\alpha + \frac{1}{2}\alpha^2 + O(\alpha^3)$ khi $M \to \infty$ hay không?

61. $[M46]$ Liệu phương pháp được phân tích trong bài tập 46 có phải là sơ đồ băm đơn tồi tệ nhất có thể, theo nghĩa của bài tập 60 hay không?

62. $[M49]$ Một sơ đồ băm đơn được gọi là *vòng quanh* (cyclic) nếu các số gia $p_1\,p_2\dots p_{M-1}$ theo ký hiệu của bài tập 44 là cố định đối với mọi $K$. (Ví dụ về những phương pháp như vậy là thăm dò tuyến tính và các dãy được xét trong bài tập 20 và 47.) Một sơ đồ băm đơn *tối ưu* là một sơ đồ mà tại đó $C_M$ đạt cực tiểu, xét trên tất cả $(M - 1)!^M$ sơ đồ băm đơn ứng với một $M$ cho trước. Khi $M \le 5$, các sơ đồ băm đơn tốt nhất đều là vòng quanh. Điều này có đúng với mọi $M$ hay không?

63. $[M25]$ Nếu các phép chèn và xóa ngẫu nhiên được thực hiện lặp đi lặp lại trong một bảng băm, trung bình cần bao nhiêu phép chèn độc lập trước khi tất cả $M$ vị trí đều đã từng bị chiếm chỗ vào lúc này hay lúc khác? (Đây là thời gian trung bình dẫn tới hỏng hóc của phương pháp xóa chỉ đơn giản đánh dấu các ô là "đã xóa".)

64. $[M41]$ Hãy phân tích hành vi kỳ vọng của Thuật toán R (xóa với thăm dò tuyến tính). Trung bình bước R4 sẽ được thực hiện bao nhiêu lần?

65. ► $[20]$ (*Các khóa có độ dài thay đổi.*) Nhiều ứng dụng của bảng băm làm việc với các khóa có thể dài bất kỳ số lượng ký tự nào. Trong những trường hợp như vậy, ta không thể chỉ đơn giản lưu trữ khóa trong bảng như trong các chương trình của mục này. Đâu sẽ là một cách tốt để xử lý các khóa có độ dài thay đổi trong một bảng băm trên máy tính `MIX`?

66. ► $[25]$ (Ole Amble, 1973.) Có thể chèn các khóa vào một bảng băm mở đồng thời tận dụng cả thứ tự số hoặc thứ tự bảng chữ cái của chúng, sao cho một phép tìm kiếm bằng Thuật toán L hoặc Thuật toán D được biết ngay là không thành công bất cứ khi nào bắt gặp một khóa *nhỏ hơn* đối số tìm kiếm hay không?

67. $[M41]$ Nếu Thuật toán L chèn $N$ khóa với các địa chỉ băm tương ứng $a_1\,a_2\dots a_N$, gọi $d_j$ là độ dịch chuyển của khóa thứ $j$ khỏi địa chỉ gốc $a_j$ của nó; khi đó $C_N = 1 + (d_1 + d_2 + \cdots + d_N)/N$. Định lý P cho ta biết rằng việc hoán vị các $a$ không có tác động gì lên tổng $d_1 + d_2 + \cdots + d_N$. Tuy nhiên, phép hoán vị như vậy có thể làm thay đổi mạnh mẽ tổng $d_1^2 + d_2^2 + \cdots + d_N^2$. Chẳng hạn, dãy băm $1\ 2\ \dots\ N-1\ N-1$ làm cho $d_1\ d_2\ \dots\ d_{N-1}\ d_N = 0\ 0\ \dots\ 0\ N-1$ và $\sum d_j^2 = (N - 1)^2$, trong khi ảnh phản xạ của nó là $N-1\ N-1\ \dots\ 2\ 1$ lại dẫn đến các độ dịch chuyển ôn hòa hơn nhiều là $0\ 1\ \dots\ 1\ 1$ mà tại đó $\sum d_j^2 = N - 1$.
   - a) Cách sắp xếp lại nào của $a_1\,a_2\dots a_N$ làm cực tiểu hóa $\sum d_j^2$?
   - b) Hãy giải thích cách sửa đổi Thuật toán L sao cho nó duy trì một tập hợp các độ dịch chuyển có phương sai nhỏ nhất sau mỗi phép chèn.
   - c) Xác định giá trị trung bình của $\sum d_j^2$ khi có và không có sửa đổi này.

68. $[M41]$ Phương sai của số lần thăm dò trung bình trong một phép tìm kiếm thành công bằng Thuật toán L là bao nhiêu? Cụ thể, giá trị trung bình của $(d_1 + d_2 + \cdots + d_N)^2$ theo ký hiệu của bài tập 67 là bao nhiêu?

<!-- [Vol. 3 | Book Page 557 | PDF Page 568] -->
<a id="page-557"></a>

69. $[M25]$ (Andrew Yao.) Chứng minh rằng mọi sơ đồ băm đơn vòng quanh theo nghĩa của bài tập 62 đều thỏa mãn bất đẳng thức $C'_{\alpha M} \ge \frac{1}{2}\bigl(1 + 1/(1 - \alpha)\bigr)$. [*Gợi ý:* Chỉ ra rằng một phép tìm kiếm không thành công mất đúng $k$ lần thăm dò với xác suất $p_k \le (M - N)/M$.]

70. $[HM43]$ Chứng minh rằng số lần thăm dò kỳ vọng cần thiết để chèn phần tử thứ $(\alpha M + 1)$ bằng phương pháp băm kép tối đa bằng số lần thăm dò kỳ vọng cần thiết để chèn phần tử thứ $(\alpha M + \sqrt{O(\log M)/M})$ bằng phương pháp thăm dò đều.

71. $[40]$ Hãy thử nghiệm hành vi của Thuật toán C khi nó được điều chỉnh cho việc tìm kiếm ngoài như mô tả trong chính văn.

72. ► $[M28]$ (*Băm phổ quát.*) Hãy hình dung một ma trận khổng lồ $H$ có một cột cho mỗi khóa khả dĩ $K$. Các phần tử của $H$ là những số nằm giữa $0$ và $M - 1$; các hàng của $H$ biểu diễn các hàm băm. Ta nói rằng $H$ xác định một *họ hàm băm phổ quát* (universal family of hash functions) nếu hai cột bất kỳ trùng nhau ở tối đa $R/M$ hàng, trong đó $R$ là tổng số hàng.
   - a) Chứng minh rằng nếu $H$ là phổ quát theo nghĩa này, và nếu ta chọn một hàm băm $h$ bằng cách chọn ngẫu nhiên một hàng của $H$, thì kích thước kỳ vọng của danh sách chứa bất kỳ khóa cho trước $K$ nào trong phương pháp nối dây chuyền tách biệt (Hình 38) sẽ $\le 1 + N/M$, sau khi ta đã chèn bất kỳ tập hợp gồm $N$ khóa phân biệt $K_1, K_2, \dots, K_N$ nào.
   - b) Giả sử mỗi $h_j$ trong (9) là một ánh xạ được chọn ngẫu nhiên từ tập hợp tất cả các ký tự vào tập hợp $\{0, 1, \dots, M - 1\}$. Hãy chỉ ra rằng điều này tương ứng với một họ hàm băm phổ quát.
   - c) Liệu kết quả của phần (b) có còn đúng không nếu $h_j(0) = 0$ với mọi $j$, nhưng $h_j(x)$ là ngẫu nhiên với $x \ne 0$?

73. $[M26]$ (Carter và Wegman.) Hãy chỉ ra rằng phần (b) của bài tập trước vẫn đúng ngay cả khi các $h_j$ không phải là những hàm hoàn toàn ngẫu nhiên, mà chúng có một trong hai dạng đặc biệt sau đây: (i) Gọi $x_j$ là số nhị phân $(b_{j(n-1)}\dots b_{j1}b_{j0})_2$. Khi đó $h_j(x_j) = (a_{j(n-1)}b_{j(n-1)} + \cdots + a_{j1}b_{j1} + a_{j0}b_{j0}) \bmod M$, trong đó mỗi $a_{jk}$ được chọn ngẫu nhiên modulo $M$. (ii) Giả sử $M$ là số nguyên tố và giả thiết rằng $0 \le x_j < M$. Khi đó $h_j(x_j) = (a_j x_j + b_j) \bmod M$, trong đó $a_j$ và $b_j$ được chọn ngẫu nhiên modulo $M$.

74. $[M29]$ Giả sử $H$ xác định một họ hàm băm phổ quát. Hãy chứng minh hoặc bác bỏ: Cho bất kỳ $N$ cột phân biệt nào, và bất kỳ hàng nào được chọn ngẫu nhiên, số lượng số không kỳ vọng trong các cột đó là $O(1) + O(N/M)$. [Như vậy, mọi danh sách trong phương pháp nối dây chuyền tách biệt sẽ đều có kích thước kỳ vọng này.]

75. $[M26]$ Hãy chứng minh hoặc bác bỏ các khẳng định sau đây về hàm băm $h$ của (9), khi các $h_j$ là các hàm ngẫu nhiên độc lập:
   - a) Xác suất để $h(K) = m$ là $1/M$, với mọi $0 \le m < M$.
   - b) Nếu $K \ne K'$, xác suất để $h(K) = m$ và $h(K') = m'$ là $1/M^2$, với mọi $0 \le m, m' < M$.
   - c) Nếu $K$, $K'$, và $K''$ phân biệt, xác suất để $h(K) = m$, $h(K') = m'$, và $h(K'') = m''$ là $1/M^3$, với mọi $0 \le m, m', m'' < M$.
   - d) Nếu $K$, $K'$, $K''$, và $K'''$ phân biệt, xác suất để $h(K) = m$, $h(K') = m'$, $h(K'') = m''$, và $h(K''') = m'''$ là $1/M^4$, với mọi $0 \le m, m', m'', m''' < M$.

76. ► $[M21]$ Hãy đề xuất một cách sửa đổi (9) cho các khóa có độ dài thay đổi, bảo toàn các tính chất của băm phổ quát.

77. $[M22]$ Giả sử $H$ xác định một họ hàm băm phổ quát từ các khóa 32 bit vào các khóa 16 bit. (Như vậy $H$ có $2^{32}$ cột, và $M = 2^{16}$, theo ký hiệu của bài tập 72.) Một khóa 256 bit có thể được xem như phép ghép nối của tám phần 32 bit $x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8$; ta

<!-- [Vol. 3 | Book Page 558 | PDF Page 569] -->
<a id="page-558"></a>

có thể ánh xạ nó vào một địa chỉ 16 bit bằng hàm băm

$$h_4\Bigl(h_3\bigl(h_2(h_1(x_1)h_1(x_2))\,h_2(h_1(x_3)h_1(x_4))\bigr)\,h_3\bigl(h_2(h_1(x_5)h_1(x_6))\,h_2(h_1(x_7)h_1(x_8))\bigr)\Bigr),$$

trong đó $h_1, h_2, h_3,$ và $h_4$ là các hàng của $H$ được chọn một cách ngẫu nhiên và độc lập. (Ở đây, chẳng hạn, $h_1(x_1)h_1(x_2)$ đại diện cho số 32 bit thu được bằng cách ghép nối $h_1(x_1)$ với $h_1(x_2)$.) Hãy chứng minh rằng xác suất để hai khóa phân biệt băm ra cùng một địa chỉ là nhỏ hơn $2^{-14}$. [Sơ đồ này đòi hỏi ít lựa chọn ngẫu nhiên hơn đáng kể so với (9).]

> *Quả thực, cô ấy đã băm nhừ (làm rối tung) các tên riêng.*
> — GRANT ALLEN (*The Tents of Shem*, 1889)

> *BĂM (HASH), x. Chẳng có định nghĩa nào*
> *cho từ này cả —*
> *không ai biết món băm là cái gì.*
> — AMBROSE BIERCE (*Từ điển của Quỷ*, 1906)
