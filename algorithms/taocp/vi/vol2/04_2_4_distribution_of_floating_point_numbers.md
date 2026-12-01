<!-- [Vol. 2 | Book Page 253 | PDF Page 265] -->

## 4.2.4. Phân phối của các số dấu phẩy động

Để phân tích hành vi trung bình của các thuật toán số học dấu phẩy động (và đặc biệt là để xác định thời gian chạy trung bình của chúng), chúng ta cần một số thông tin thống kê cho phép xác định tần suất xuất hiện của các trường hợp khác nhau. Mục đích của phần này là thảo luận về các tính chất thực nghiệm và lý thuyết của phân phối các số dấu phẩy động.

### A. Các chương trình con cộng và trừ.

Thời gian thực thi cho một phép cộng hoặc phép trừ dấu phẩy động phụ thuộc phần lớn vào hiệu số mũ ban đầu, và cũng phụ thuộc vào số bước chuẩn hóa cần thiết (sang trái hoặc sang phải). Chưa có cách nào được biết đến để đưa ra một mô hình lý thuyết tốt cho biết những đặc tính nào cần kỳ vọng, nhưng các khảo sát thực nghiệm sâu rộng đã được thực hiện bởi D. W. Sweeney [*IBM Systems J.* **4** (1965), 31–42].

Bằng một chương trình vết (tracing routine) đặc biệt, Sweeney đã chạy sáu chương trình tính toán số quy mô lớn "điển hình", được chọn từ một số phòng thí nghiệm máy tính khác nhau, và kiểm tra từng phép cộng hoặc phép trừ dấu phẩy động một cách rất cẩn thận. Hơn 250.000 phép cộng-trừ dấu phẩy động đã được thu thập trong dữ liệu này. Cứ khoảng mười lệnh được thực thi bởi các chương trình thử nghiệm thì có một lệnh là $\mathtt{FADD}$ hoặc $\mathtt{FSUB}$.

Phép trừ cũng giống như phép cộng nhưng có bước đổi dấu toán hạng thứ hai trước đó, vì vậy chúng ta có thể đưa ra tất cả các số liệu thống kê như thể chúng ta chỉ đang thực hiện phép cộng. Kết quả của Sweeney có thể được tóm tắt như sau:

Một trong hai toán hạng được cộng có giá trị bằng không trong khoảng 9 phần trăm thời gian, và toán hạng này thường là thanh ghi tích lũy ($\mathtt{ACC}$). 91 phần trăm các trường hợp còn lại chia xấp xỉ đều nhau giữa các toán hạng cùng dấu hoặc

<!-- [Vol. 2 | Book Page 254 | PDF Page 266] -->

### Bảng 1
**DỮ LIỆU THỰC NGHIỆM CHO VIỆC CĂN CHỈNH TOÁN HẠNG TRƯỚC KHI CỘNG**

| $\lvert e_u - e_v \rvert$ | $b = 2$ | $b = 10$ | $b = 16$ | $b = 64$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0.33 | 0.47 | 0.47 | 0.56 |
| 1 | 0.12 | 0.23 | 0.26 | 0.27 |
| 2 | 0.09 | 0.11 | 0.10 | 0.04 |
| 3 | 0.07 | 0.03 | 0.02 | 0.02 |
| 4 | 0.07 | 0.01 | 0.01 | 0.02 |
| 5 | 0.04 | 0.01 | 0.02 | 0.00 |
| trên 5 | 0.28 | 0.13 | 0.11 | 0.09 |
| **trung bình** | 3.1 | 0.9 | 0.8 | 0.5 |

### Bảng 2
**DỮ LIỆU THỰC NGHIỆM CHO VIỆC CHUẨN HÓA SAU KHI CỘNG**

| | $b = 2$ | $b = 10$ | $b = 16$ | $b = 64$ |
|:---|:---:|:---:|:---:|:---:|
| Dịch phải 1 | 0.20 | 0.07 | 0.06 | 0.03 |
| Không dịch | 0.59 | 0.80 | 0.82 | 0.87 |
| Dịch trái 1 | 0.07 | 0.08 | 0.07 | 0.06 |
| Dịch trái 2 | 0.03 | 0.02 | 0.01 | 0.01 |
| Dịch trái 3 | 0.02 | 0.00 | 0.01 | 0.00 |
| Dịch trái 4 | 0.02 | 0.01 | 0.00 | 0.01 |
| Dịch trái $> 4$ | 0.06 | 0.02 | 0.02 | 0.02 |

trái dấu, và xấp xỉ đều nhau giữa các trường hợp trong đó $\lvert u \rvert \le \lvert v \rvert$ hoặc $\lvert v \rvert \le \lvert u \rvert$. Kết quả tính được bằng không trong khoảng 1.4 phần trăm thời gian.

Hiệu giữa các số mũ có hành vi xấp xỉ được cho bởi các xác suất hiển thị trong Bảng 1, đối với các cơ số $b$ khác nhau. (Dòng "trên 5" của bảng đó về cơ bản bao gồm tất cả các trường hợp khi một toán hạng bằng không, nhưng dòng "trung bình" không bao gồm các trường hợp này.)

Khi $u$ và $v$ có cùng dấu và đã được chuẩn hóa, thì $u + v$ hoặc đòi hỏi một phép dịch sang *phải* (do tràn phần định trị), hoặc không cần bất kỳ phép dịch chuẩn hóa nào. Khi $u$ và $v$ trái dấu, chúng ta có không hoặc nhiều phép dịch *trái* trong quá trình chuẩn hóa. Bảng 2 đưa ra số phép dịch quan sát được cần thiết; dòng cuối cùng của bảng đó bao gồm tất cả các trường hợp mà kết quả bằng không. Số phép dịch trái trung bình trên mỗi lần chuẩn hóa là khoảng 0.9 khi $b = 2$; khoảng 0.2 khi $b = 10$ hoặc $16$; và khoảng 0.1 khi $b = 64$.

### B. Phần định trị.

Việc phân tích sâu hơn các chương trình con dấu phẩy động có thể dựa trên *phân phối thống kê của các phần định trị* (fraction parts) của các số dấu phẩy động chuẩn hóa được chọn ngẫu nhiên. Các sự kiện thực tế khá đáng ngạc nhiên, và có một lý thuyết thú vị giải thích cho những hiện tượng bất thường được quan sát thấy.

Để thuận tiện, chúng ta hãy tạm thời giả sử rằng chúng ta đang làm việc với số học *thập phân* dấu phẩy động (cơ số 10); việc sửa đổi cuộc thảo luận dưới đây cho bất kỳ cơ số nguyên dương $b$ nào khác sẽ rất dễ dàng. Giả sử chúng ta được cho một số dương chuẩn hóa "ngẫu nhiên" $(e, f) = 10^e \cdot f$. Vì $f$ đã được chuẩn hóa, chúng ta biết rằng chữ số đầu tiên của nó là 1, 2, 3, 4, 5, 6, 7, 8, hoặc 9, và một cách tự nhiên chúng ta có thể

<!-- [Vol. 2 | Book Page 255 | PDF Page 267] -->

kỳ vọng mỗi chữ số trong chín chữ số đầu tiên khả dĩ này sẽ xuất hiện khoảng một phần chín thời gian. Nhưng trên thực tế, hành vi trong thực tiễn lại hoàn toàn khác. Ví dụ, chữ số đầu tiên có xu hướng bằng 1 trong hơn 30 phần trăm thời gian!

Một cách để kiểm tra khẳng định vừa nêu là lấy một bảng các hằng số vật lý (như tốc độ ánh sáng hoặc gia tốc trọng trường) từ một tài liệu tham khảo tiêu chuẩn nào đó. Chẳng hạn, nếu chúng ta nhìn vào cuốn *Handbook of Mathematical Functions* (Bộ Thương mại Hoa Kỳ, 1964), chúng ta thấy rằng 8 trong số 28 hằng số vật lý khác nhau được cho trong Bảng 2.3, tức khoảng 29 phần trăm, có chữ số đầu tiên bằng 1. Các giá trị thập phân của $n!$ với $1 \le n \le 100$ bao gồm đúng 30 mục bắt đầu bằng 1; các giá trị thập phân của $2^n$ và của $F_n$, với $1 \le n \le 100$, cũng vậy. Chúng ta cũng có thể thử xem các báo cáo điều tra dân số, hoặc cuốn Niên giám Nông dân (Farmer's Almanack) (nhưng không phải danh bạ điện thoại).

Vào thời trước khi có máy tính bỏ túi, các trang trong những bảng lôgarit được sử dụng nhiều có xu hướng bị bẩn khá nhiều ở phần đầu, trong khi các trang cuối vẫn tương đối sạch sẽ và gọn gàng. Hiện tượng này dường như lần đầu tiên được đề cập trên ấn phẩm bởi nhà thiên văn học Simon Newcomb [*Amer. J. Math.* **4** (1881), 39–40], người đã đưa ra những cơ sở vững chắc để tin rằng chữ số đầu tiên $d$ xuất hiện với xác suất $\log_{10}(1 + 1/d)$. Cùng phân phối đó đã được khám phá bằng thực nghiệm nhiều năm sau bởi Frank Benford, người đã báo cáo kết quả của 20.229 quan sát lấy từ các nguồn khác nhau [*Proc. Amer. Philosophical Soc.* **78** (1938), 551–572].

Để giải thích cho quy luật chữ số đầu tiên này, chúng ta hãy xem xét kỹ hơn cách chúng ta viết các con số trong ký hiệu dấu phẩy động. Nếu chúng ta lấy bất kỳ số dương $u$ nào, phần định trị của nó được xác định bởi công thức $10f_u = 10^{(\log_{10} u) \bmod 1}$; do đó chữ số đầu tiên của nó nhỏ hơn $d$ khi và chỉ khi

$$(\log_{10} u) \bmod 1 < \log_{10} d. \tag{1}$$

Bây giờ nếu chúng ta có một số dương "ngẫu nhiên" $U$, được chọn từ một phân phối hợp lý nào đó có thể xuất hiện trong tự nhiên, chúng ta có thể kỳ vọng rằng $(\log_{10} U) \bmod 1$ sẽ được phân phối đều giữa không và một, ít nhất là ở mức xấp xỉ rất tốt. (Tương tự, chúng ta kỳ vọng $U \bmod 1$, $U^2 \bmod 1$, $\sqrt{U + \pi} \bmod 1$, v.v., được phân phối đều. Chúng ta kỳ vọng một bàn quay roulette là không chệch, về cơ bản cũng vì lý do tương tự.) Do đó theo (1), chữ số đầu tiên sẽ là 1 với xác suất $\log_{10} 2 \approx 30.103$ phần trăm; nó sẽ là 2 với xác suất $\log_{10} 3 - \log_{10} 2 \approx 17.609$ phần trăm; và tổng quát, nếu $r$ là bất kỳ giá trị thực nào giữa 1 và 10, chúng ta sẽ có $10f_U \le r$ xấp xỉ $\log_{10} r$ thời gian.

Thực tế là các chữ số đầu tiên có xu hướng nhỏ làm cho các kỹ thuật hiển nhiên nhất để ước lượng "sai số trung bình" cho các phép tính dấu phẩy động trở nên không hợp lệ. Sai số tương đối do làm tròn thường lớn hơn một chút so với kỳ vọng.

Tất nhiên, có thể nói một cách công bằng rằng lập luận heuristic ở trên không chứng minh được quy luật đã nêu. Nó chỉ cho chúng ta thấy một lý do hợp lý tại sao các chữ số đầu tiên lại hành xử như vậy. Một cách tiếp cận thú vị để phân tích các chữ số đầu tiên đã được đề xuất bởi R. Hamming: Gọi $p(r)$ là xác suất để $10f_U \le r$, trong đó $1 \le r \le 10$ và $f_U$ là phần định trị chuẩn hóa của một số dấu phẩy động chuẩn hóa ngẫu nhiên $U$. Nếu chúng ta nghĩ về các đại lượng ngẫu nhiên trong thế giới thực, chúng ta nhận thấy rằng chúng được đo bằng các đơn vị tùy ý; và nếu chúng ta thay đổi định nghĩa của một mét hoặc một gam, nhiều hằng số

<!-- [Vol. 2 | Book Page 256 | PDF Page 268] -->

vật lý cơ bản sẽ có các giá trị khác đi. Vậy giả sử rằng tất cả các con số trong vũ trụ đột nhiên được nhân với một hệ số hằng $c$; vũ trụ gồm các đại lượng dấu phẩy động ngẫu nhiên của chúng ta về cơ bản sẽ không thay đổi qua phép biến đổi này, vì vậy $p(r)$ không nên bị ảnh hưởng.

Việc nhân mọi thứ với $c$ có tác dụng biến đổi $(\log_{10} U) \bmod 1$ thành $(\log_{10} U + \log_{10} c) \bmod 1$. Bây giờ là lúc thiết lập các công thức mô tả hành vi mong muốn; chúng ta có thể giả sử rằng $1 \le c \le 10$. Theo định nghĩa,

$$p(r) = \Pr\bigl((\log_{10} U) \bmod 1 \le \log_{10} r\bigr).$$

Theo giả định của chúng ta, chúng ta cũng phải có

$$\begin{aligned}
p(r) &= \Pr\bigl((\log_{10} U + \log_{10} c) \bmod 1 \le \log_{10} r\bigr) \\
&= \begin{cases}
\Pr\bigl((\log_{10} U \bmod 1) \le \log_{10} r - \log_{10} c \\
\qquad\qquad \text{hoặc } (\log_{10} U \bmod 1) \ge 1 - \log_{10} c\bigr), & \text{nếu } c \le r; \\[4pt]
\Pr\bigl((\log_{10} U \bmod 1) \le \log_{10} r + 1 - \log_{10} c \\
\qquad\qquad \text{và } (\log_{10} U \bmod 1) \ge 1 - \log_{10} c\bigr), & \text{nếu } c \ge r;
\end{cases} \\
&= \begin{cases}
p(r/c) + 1 - p(10/c), & \text{nếu } c \le r; \\
p(10r/c) - p(10/c), & \text{nếu } c \ge r.
\end{cases}
\end{aligned} \tag{2}$$

Bây giờ chúng ta hãy mở rộng hàm $p(r)$ cho các giá trị nằm ngoài phạm vi $1 \le r \le 10$, bằng cách định nghĩa $p(10^n r) = p(r) + n$; khi đó nếu chúng ta thay $10/c$ bằng $d$, phương trình cuối cùng của (2) có thể được viết là

$$p(rd) = p(r) + p(d). \tag{3}$$

Nếu giả định của chúng ta về tính bất biến của phân phối dưới phép nhân với một hệ số hằng là hợp lệ, thì Phương trình (3) phải đúng với mọi $r > 0$ và $1 \le d \le 10$. Các dữ kiện $p(1) = 0$ và $p(10) = 1$ bây giờ kéo theo rằng

$$1 = p(10) = p\bigl((\sqrt[n]{10})^n\bigr) = p(\sqrt[n]{10}) + p\bigl((\sqrt[n]{10})^{n-1}\bigr) = \dots = np(\sqrt[n]{10});$$

do đó chúng ta suy ra rằng $p(10^{m/n}) = m/n$ với mọi số nguyên dương $m$ và $n$. Nếu bây giờ chúng ta quyết định đòi hỏi $p$ phải liên tục, chúng ta buộc phải kết luận rằng $p(r) = \log_{10} r$, và đây là quy luật mong muốn.

Mặc dù lập luận này có thể thuyết phục hơn lập luận đầu tiên, nhưng nó thực sự không đứng vững trước sự xem xét kỹ lưỡng nếu chúng ta bám sát các khái niệm quy ước về xác suất. Cách truyền thống để làm cho lập luận trên trở nên chặt chẽ là giả sử rằng có một phân phối cơ sở nào đó của các số $F(u)$ sao cho một số dương cho trước $U$ thỏa mãn $\le u$ với xác suất $F(u)$; khi đó xác suất mà chúng ta quan tâm là

$$p(r) = \sum_m \bigl(F(10^m r) - F(10^m)\bigr), \tag{4}$$

được lấy tổng trên tất cả các giá trị $-\infty < m < \infty$. Các giả định của chúng ta về tính bất biến tỷ lệ và tính liên tục đã dẫn chúng ta đến kết luận rằng

$$p(r) = \log_{10} r.$$

<!-- [Vol. 2 | Book Page 257 | PDF Page 269] -->

Sử dụng cùng lập luận đó, chúng ta có thể "chứng minh" rằng

$$\sum_m \bigl(F(b^m r) - F(b^m)\bigr) = \log_b r, \tag{5}$$

với mỗi số nguyên $b \ge 2$, khi $1 \le r \le b$. Nhưng *không có* hàm phân phối $F$ nào thỏa mãn phương trình này với mọi $b$ và $r$ như vậy! (Xem bài tập 7.)

Một cách để thoát khỏi khó khăn này là coi quy luật lôgarit $p(r) = \log_{10} r$ chỉ là một *xấp xỉ* rất sát với phân phối thực. Bản thân phân phối thực có lẽ đang thay đổi khi vũ trụ giãn nở, trở thành một xấp xỉ ngày càng tốt hơn khi thời gian trôi qua; và nếu chúng ta thay 10 bằng một cơ số tùy ý $b$, xấp xỉ đó có thể kém chính xác hơn (tại bất kỳ thời điểm cho trước nào) khi $b$ lớn lên. Một cách khá hấp dẫn khác để giải quyết tình thế tiến thoái lưỡng nan này, bằng cách từ bỏ ý tưởng truyền thống về một hàm phân phối, đã được đề xuất bởi R. A. Raimi, *AMM* **76** (1969), 342–348.

Sự rào đón trong đoạn văn vừa rồi có lẽ là một lời giải thích rất không thỏa đáng, và vì vậy phép tính tiếp theo dưới đây (vốn bám sát toán học chặt chẽ và tránh bất kỳ khái niệm xác suất trực giác nhưng nghịch lý nào) sẽ rất đáng hoan nghênh. Chúng ta hãy xét phân phối của các chữ số đầu tiên của *các số nguyên dương*, thay vì phân phối cho một tập hợp số thực tưởng tượng nào đó. Việc khảo sát chủ đề này khá thú vị, không chỉ vì nó làm sáng tỏ phần nào các phân phối xác suất của dữ liệu dấu phẩy động, mà còn vì nó tạo nên một ví dụ đặc biệt mang tính giáo dục về cách kết hợp các phương pháp của toán học rời rạc với các phương pháp của giải tích vô cùng bé.

Trong cuộc thảo luận dưới đây, gọi $r$ là một số thực cố định, $1 \le r \le 10$; chúng ta sẽ cố gắng đưa ra một định nghĩa hợp lý cho $p(r)$, "xác suất" để biểu diễn $10^{e_N} \cdot f_N$ của một số nguyên dương "ngẫu nhiên" $N$ có $10f_N < r$, giả sử độ chính xác vô hạn.

Để bắt đầu, chúng ta hãy thử tìm xác suất bằng cách sử dụng một phương pháp giới hạn giống như định nghĩa của "$\Pr$" trong Mục 3.5. Một cách hay để diễn đạt lại định nghĩa đó là định nghĩa

$$P_0(n) = \bigl[n = 10^e \cdot f \text{ trong đó } 10f < r\bigr] = \bigl[(\log_{10} n) \bmod 1 < \log_{10} r\bigr]. \tag{6}$$

Bây giờ $P_0(1), P_0(2), \dots$ là một dãy vô hạn gồm các số không và số một, với các số một biểu thị các trường hợp đóng góp vào xác suất mà chúng ta đang tìm kiếm. Chúng ta có thể thử "lấy trung bình" dãy này, bằng cách định nghĩa

$$P_1(n) = \frac{1}{n} \sum_{k=1}^n P_0(k). \tag{7}$$

Như vậy nếu chúng ta sinh một số nguyên ngẫu nhiên giữa $1$ và $n$ bằng cách sử dụng các kỹ thuật của Chương 3, và chuyển đổi nó sang dạng thập phân dấu phẩy động $(e, f)$, xác suất để $10f < r$ chính xác là $P_1(n)$. Thật tự nhiên khi đặt $\lim_{n\to\infty} P_1(n)$ là "xác suất" $p(r)$ mà chúng ta đang tìm kiếm, và đó chính là những gì chúng ta đã làm trong Định nghĩa 3.5A.

Nhưng trong trường hợp này giới hạn không tồn tại. Ví dụ, chúng ta hãy xét dãy con

$$P_1(s),\, P_1(10s),\, P_1(100s),\, \dots,\, P_1(10^n s),\, \dots,$$

<!-- [Vol. 2 | Book Page 258 | PDF Page 270] -->

trong đó $s$ là một số thực, $1 \le s \le 10$. Nếu $s \le r$, chúng ta thấy rằng

$$\begin{aligned}
P_1(10^n s) &= \frac{1}{10^n s} \bigl(\lceil r \rceil - 1 + \lceil 10r \rceil - 10 + \dots + \lceil 10^{n-1}r \rceil - 10^{n-1} + \lfloor 10^n s \rfloor + 1 - 10^n\bigr) \\
&= \frac{1}{10^n s} \bigl(r(1 + 10 + \dots + 10^{n-1}) + O(n) + \lfloor 10^n s \rfloor - 1 - 10 - \dots - 10^n\bigr) \\
&= \frac{1}{10^n s} \bigl(\tfrac{1}{9}(10^n r - 10^{n+1}) + \lfloor 10^n s \rfloor + O(n)\bigr).
\end{aligned} \tag{8}$$

Do đó khi $n \to \infty$, $P_1(10^n s)$ tiến tới giá trị giới hạn $1 + (r - 10)/9s$. Phép tính tương tự cũng hợp lệ cho trường hợp $s > r$ nếu chúng ta thay $\lfloor 10^n s \rfloor + 1$ bằng $\lceil 10^n r \rceil$; như vậy chúng ta thu được giá trị giới hạn $10(r - 1)/9s$ khi $s \ge r$. [Xem J. Franel, *Naturforschende Gesellschaft, Vierteljahrsschrift* **62** (Zürich: 1917), 286–295.]

Nói cách khác, dãy $\langle P_1(n) \rangle$ có các dãy con $\langle P_1(10^n s) \rangle$ mà giới hạn của chúng tăng từ $(r - 1)/9$ lên đến $10(r - 1)/9r$ rồi lại giảm xuống $(r - 1)/9$, khi $s$ đi từ $1$ đến $r$ rồi đến $10$. Chúng ta thấy rằng $P_1(n)$ không có giới hạn khi $n \to \infty$; và các giá trị của $P_1(n)$ với $n$ lớn cũng không phải là những xấp xỉ đặc biệt tốt cho giới hạn phỏng đoán $\log_{10} r$ của chúng ta!

Vì $P_1(n)$ không tiến tới một giới hạn, chúng ta có thể thử sử dụng lại ý tưởng giống như (7) một lần nữa, để "lấy trung bình" hành vi bất thường đó. Tổng quát, đặt

$$P_{m+1}(n) = \frac{1}{n} \sum_{k=1}^n P_m(k). \tag{9}$$

Khi đó $P_{m+1}(n)$ sẽ có xu hướng là một dãy cư xử tốt hơn so với $P_m(n)$. Chúng ta hãy thử xác nhận điều này bằng các phép tính định lượng; kinh nghiệm của chúng ta với trường hợp đặc biệt $m = 0$ chỉ ra rằng có thể đáng để xem xét dãy con $P_{m+1}(10^n s)$. Trên thực tế, các kết quả sau đây có thể được suy ra:

**Bổ đề Q.** *Với mọi số nguyên $m \ge 1$ và mọi số thực $\epsilon > 0$, tồn tại các hàm $Q_m(s)$, $R_m(s)$ và một số nguyên $N_m(\epsilon)$, sao cho bất cứ khi nào $n > N_m(\epsilon)$ và $1 \le s \le 10$, chúng ta có*

$$\bigl\lvert P_m(10^n s) - Q_m(s) - R_m(s)[s > r] \bigr\rvert < \epsilon. \tag{10}$$

*Hơn nữa các hàm $Q_m(s)$ và $R_m(s)$ thỏa mãn các hệ thức*

$$\begin{aligned}
Q_m(s) &= \frac{1}{s} \left(\frac{1}{9} \int_1^{10} Q_{m-1}(t)\, dt + \int_1^s Q_{m-1}(t)\, dt + \frac{1}{9} \int_r^{10} R_{m-1}(t)\, dt\right); \\
R_m(s) &= \frac{1}{s} \int_r^s R_{m-1}(t)\, dt; \\
Q_0(s) &= 1, \qquad R_0(s) = -1.
\end{aligned} \tag{11}$$

*Chứng minh.* Xét các hàm $Q_m(s)$ và $R_m(s)$ được định nghĩa bởi (11), và đặt

$$S_m(t) = Q_m(t) + R_m(t)[t > r]. \tag{12}$$

Chúng ta sẽ chứng minh bổ đề bằng quy nạp theo $m$.

<!-- [Vol. 2 | Book Page 259 | PDF Page 271] -->

Trước hết lưu ý rằng $Q_1(s) = \bigl(1 + (s - 1) - (10 - r)/9\bigr)/s = 1 + (r - 10)/9s$, và $R_1(s) = (r - s)/s$. Từ (8) chúng ta thấy rằng $\lvert P_1(10^n s) - S_1(s) \rvert = O(n)/10^n$; điều này thiết lập bổ đề khi $m = 1$.

Bây giờ với $m > 1$, chúng ta có

$$P_m(10^n s) = \frac{1}{s} \Biggl(\sum_{0 \le j < n} \frac{1}{10^{n-j}} \sum_{10^j \le k < 10^{j+1}} \frac{1}{10^j} P_{m-1}(k) + \sum_{10^n \le k \le 10^n s} \frac{1}{10^n} P_{m-1}(k)\Biggr),$$

và chúng ta muốn xấp xỉ đại lượng này. Theo quy nạp, hiệu số

$$\Biggl\lvert \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} P_{m-1}(k) - \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} S_{m-1}\left(\frac{k}{10^j}\right) \Biggr\rvert \tag{13}$$

nhỏ hơn $q\epsilon$ khi $1 \le q \le 10$ và $j > N_{m-1}(\epsilon)$. Vì $S_{m-1}(t)$ liên tục, nó là một hàm khả tích Riemann; và hiệu số

$$\Biggl\lvert \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} S_{m-1}\left(\frac{k}{10^j}\right) - \int_1^q S_{m-1}(t)\, dt \Biggr\rvert \tag{14}$$

nhỏ hơn $\epsilon$ với mọi $j$ lớn hơn một số $N$ nào đó, độc lập với $q$, theo định nghĩa của tích phân. Chúng ta có thể chọn $N$ sao cho $> N_{m-1}(\epsilon)$. Do đó với $n > N$, hiệu số

$$\Biggl\lvert P_m(10^n s) - \frac{1}{s} \Biggl(\sum_{0 \le j < n} \frac{1}{10^{n-j}} \int_1^{10} S_{m-1}(t)\, dt + \int_1^s S_{m-1}(t)\, dt\Biggr) \Biggr\rvert \tag{15}$$

bị chặn bởi $\sum_{j=0}^N (M / 10^{n-j}) + \sum_{N < j < n} (11\epsilon / 10^{n-j}) + 11\epsilon$, nếu $M$ là một cận trên cho $(13) + (14)$ hợp lệ với mọi số nguyên dương $j$. Cuối cùng, tổng $\sum_{0 \le j < n} (1 / 10^{n-j})$, xuất hiện trong (15), bằng $(1 - 1/10^n)/9$; vì vậy

$$\Biggl\lvert P_m(10^n s) - \frac{1}{s} \left(\frac{1}{9} \int_1^{10} S_{m-1}(t)\, dt + \int_1^s S_{m-1}(t)\, dt\right) \Biggr\rvert$$

có thể được làm nhỏ hơn, chẳng hạn, $20\epsilon$, nếu $n$ được lấy đủ lớn. So sánh điều này với (10) và (11) sẽ hoàn tất chứng minh. $\blacksquare$

Ý chính của Bổ đề Q là chúng ta có hệ thức giới hạn

$$\lim_{n\to\infty} P_m(10^n s) = S_m(s). \tag{16}$$

Ngoài ra, vì $S_m(s)$ không phải là hằng số khi $s$ biến thiên, nên giới hạn

$$\lim_{n\to\infty} P_m(n)$$

(vốn sẽ là "xác suất" mong muốn của chúng ta) không tồn tại với bất kỳ $m$ nào. Tình huống này được thể hiện trong Hình 5, cho thấy các giá trị của $S_m(s)$ khi $m$ nhỏ và $r = 2$.

<!-- [Vol. 2 | Book Page 260 | PDF Page 272] -->

![Hình 5. Xác suất để chữ số đầu tiên là 1.](../../assets/vol2/fig5_leading_digit_prob.png)

Mặc dù $S_m(s)$ không phải là một hằng số, nên chúng ta không có một giới hạn xác định cho $P_m(n)$, hãy lưu ý rằng ngay với $m = 3$ trong Hình 5, giá trị của $S_m(s)$ đã giữ ở mức rất gần với $\log_{10} 2 \approx 0.30103$. Do đó chúng ta có lý do chính đáng để nghi ngờ rằng $S_m(s)$ rất gần với $\log_{10} r$ với mọi $m$ lớn, và trên thực tế, dãy hàm $\langle S_m(s) \rangle$ hội tụ đều về hàm hằng $\log_{10} r$.

Thật thú vị khi chứng minh phỏng đoán này bằng cách tính tường minh $Q_m(s)$ và $R_m(s)$ với mọi $m$, như trong chứng minh của định lý sau đây:

**Định lý F.** *Gọi $S_m(s)$ là giới hạn được định nghĩa trong* (16). *Với mọi $\epsilon > 0$, tồn tại một số $N(\epsilon)$ sao cho*

$$\bigl\lvert S_m(s) - \log_{10} r \bigr\rvert < \epsilon, \qquad \text{với } 1 \le s \le 10, \tag{17}$$

*bất cứ khi nào $m > N(\epsilon)$.*

*Chứng minh.* Xét theo Bổ đề Q, chúng ta có thể chứng minh kết quả này nếu chúng ta chỉ ra được rằng có một số $M$ phụ thuộc vào $\epsilon$ sao cho, với $1 \le s \le 10$ và với mọi $m > M$, chúng ta có

$$\bigl\lvert Q_m(s) - \log_{10} r \bigr\rvert < \epsilon \qquad \text{và} \qquad \bigl\lvert R_m(s) \bigr\rvert < \epsilon. \tag{18}$$

Không khó để giải công thức truy hồi (11) cho $R_m$: Chúng ta có $R_0(s) = -1$, $R_1(s) = -1 + r/s$, $R_2(s) = -1 + (r/s)\bigl(1 + \ln(s/r)\bigr)$, và tổng quát

$$R_m(s) = -1 + \frac{r}{s} \left(1 + \frac{1}{1!} \ln\frac{s}{r} + \dots + \frac{1}{(m - 1)!} \left(\ln\frac{s}{r}\right)^{m-1}\right). \tag{19}$$

Đối với phạm vi đã nêu của $s$, biểu thức này hội tụ đều về $-1 + (r/s)\exp\bigl(\ln(s/r)\bigr) = 0$.

Hệ thức truy hồi (11) cho $Q_m$ có dạng

$$Q_m(s) = \frac{1}{s} \left(c_m + 1 + \int_1^s Q_{m-1}(t)\, dt\right), \tag{20}$$

trong đó

$$c_m = \frac{1}{9} \left(\int_1^{10} Q_{m-1}(t)\, dt + \int_r^{10} R_{m-1}(t)\, dt\right) - 1. \tag{21}$$

<!-- [Vol. 2 | Book Page 261 | PDF Page 273] -->

Và nghiệm của hệ thức truy hồi (20) dễ dàng tìm được bằng cách thử một vài trường hợp đầu tiên và đoán một công thức có thể chứng minh bằng quy nạp; chúng ta tìm được

$$Q_m(s) = 1 + \frac{1}{s} \left(c_m + \frac{1}{1!} c_{m-1} \ln s + \dots + \frac{1}{(m - 1)!} c_1 (\ln s)^{m-1}\right). \tag{22}$$

Phần việc còn lại của chúng ta là tính các hệ số $c_m$, mà theo (19), (21), và (22) thỏa mãn các hệ thức

$$\begin{aligned}
c_1 &= (r - 10)/9; \\
c_{m+1} &= \frac{1}{9} \Biggl(c_m \ln 10 + \frac{1}{2!} c_{m-1} (\ln 10)^2 + \dots + \frac{1}{m!} c_1 (\ln 10)^m \\
&\qquad\qquad + r\left(1 + \frac{1}{1!} \ln\frac{10}{r} + \dots + \frac{1}{m!} \left(\ln\frac{10}{r}\right)^m\right) - 10\Biggr).
\end{aligned} \tag{23}$$

Dãy này thoạt nhìn có vẻ rất phức tạp, nhưng thực ra chúng ta có thể phân tích nó không mấy khó khăn với sự trợ giúp của các hàm sinh. Đặt

$$C(z) = c_1 z + c_2 z^2 + c_3 z^3 + \dots;$$

khi đó vì $10^z = 1 + z\ln 10 + (1/2!)(z\ln 10)^2 + \dots$, chúng ta suy ra rằng

$$\begin{aligned}
c_{m+1} &= \frac{1}{10} c_{m+1} + \frac{9}{10} c_{m+1} \\
&= \frac{1}{10} \left(c_{m+1} + c_m \ln 10 + \dots + \frac{1}{m!} c_1 (\ln 10)^m\right) + \frac{r}{10} \left(1 + \dots + \frac{1}{m!} \left(\ln\frac{10}{r}\right)^m\right) - 1
\end{aligned}$$

là hệ số của $z^{m+1}$ trong hàm

$$\frac{1}{10} C(z) 10^z + \frac{r}{10} \left(\frac{10}{r}\right)^z \left(\frac{z}{1 - z}\right) - \frac{z}{1 - z}. \tag{24}$$

Điều kiện này đúng với mọi giá trị của $m$, vì vậy (24) phải bằng $C(z)$, và chúng ta thu được công thức tường minh

$$C(z) = \frac{-z}{1 - z} \left(\frac{(10/r)^{z-1} - 1}{10^{z-1} - 1}\right). \tag{25}$$

Chúng ta muốn nghiên cứu các tính chất tiệm cận của các hệ số của $C(z)$, để hoàn tất phân tích của mình. Thừa số lớn trong ngoặc đơn ở (25) tiến tới $\ln(10/r) / \ln 10 = 1 - \log_{10} r$ khi $z \to 1$, vì vậy chúng ta thấy rằng

$$C(z) + \frac{1 - \log_{10} r}{1 - z} = R(z) \tag{26}$$

là một hàm giải tích của biến phức $z$ trong hình tròn

$$\lvert z \rvert < \left\lvert 1 + \frac{2\pi i}{\ln 10} \right\rvert.$$

<!-- [Vol. 2 | Book Page 262 | PDF Page 274] -->

Đặc biệt, $R(z)$ hội tụ tại $z = 1$, vì vậy các hệ số của nó tiến tới không. Điều này chứng minh rằng các hệ số của $C(z)$ hành xử giống như các hệ số của $(\log_{10} r - 1)/(1 - z)$, nghĩa là,

$$\lim_{m\to\infty} c_m = \log_{10} r - 1.$$

Cuối cùng, chúng ta có thể kết hợp điều này với (22), để chỉ ra rằng $Q_m(s)$ tiến tới

$$1 + \frac{\log_{10} r - 1}{s} \left(1 + \ln s + \frac{1}{2!} (\ln s)^2 + \dots\right) = \log_{10} r$$

một cách hội tụ đều với $1 \le s \le 10$. $\blacksquare$

Do đó chúng ta đã thiết lập được quy luật lôgarit cho các số nguyên bằng phép tính trực tiếp, đồng thời thấy rằng nó là một xấp xỉ cực kỳ tốt cho hành vi trung bình mặc dù nó không bao giờ đạt được một cách tuyệt đối.

Các chứng minh của Bổ đề Q và Định lý F được đưa ra ở trên là những sự đơn giản hóa và mở rộng nhẹ của các phương pháp do B. J. Flehinger, *AMM* **73** (1966), 1056–1061 đưa ra. Nhiều tác giả đã viết về phân phối của các chữ số đầu tiên, chỉ ra rằng quy luật lôgarit là một xấp xỉ tốt cho nhiều phân phối cơ sở; xem các bài khảo sát của Ralph A. Raimi, *AMM* **83** (1976), 521–538, và Peter Schatte, *J. Information Processing and Cybernetics* **24** (1988), 443–455, để có một cái nhìn tổng quan toàn diện về các tài liệu chuyên ngành.

Bài tập 17 thảo luận về một cách tiếp cận đối với định nghĩa xác suất mà theo đó quy luật lôgarit đúng một cách chính xác trên các số nguyên. Hơn nữa, bài tập 18 chứng minh rằng *bất kỳ* định nghĩa hợp lý nào về xác suất trên các số nguyên cũng phải dẫn đến quy luật lôgarit, nếu nó gán một giá trị cho xác suất của các chữ số đầu tiên.

Tất nhiên, các phép tính dấu phẩy động chủ yếu hoạt động trên các số không nguyên; chúng ta đã nghiên cứu các số nguyên vì tính quen thuộc và sự đơn giản của chúng. Khi các số thực tùy ý được xem xét, các kết quả lý thuyết khó thu được hơn, nhưng bằng chứng đang tích lũy cho thấy cùng những số liệu thống kê đó được áp dụng, theo nghĩa là các phép tính lặp đi lặp lại với các số thực hầu như sẽ luôn có xu hướng mang lại những xấp xỉ ngày càng tốt hơn cho một phân phối lôgarit của các phần định trị. Ví dụ, Peter Schatte [*Zeitschrift für angewandte Math. und Mechanik* **53** (1973), 553–565] đã chỉ ra rằng, dưới những ràng buộc nhẹ, tích của các biến thực ngẫu nhiên độc lập, có cùng phân phối sẽ tiến tới phân phối lôgarit. Tổng của các biến như vậy cũng thế, nhưng chỉ theo nghĩa lấy trung bình lặp lại. Các kết quả tương tự cũng đã thu được bởi J. L. Barlow và E. H. Bareiss, *Computing* **34** (1985), 325–347.

## BÀI TẬP

**1.** [*13*] Cho trước $u$ và $v$ là các số thập phân dấu phẩy động khác không *cùng dấu*, xác suất xấp xỉ để xảy ra tràn phần định trị trong quá trình tính $u \oplus v$, theo Bảng 1 và Bảng 2 là bao nhiêu?

**2.** [*42*] Thực hiện thêm các thử nghiệm về phép cộng và phép trừ dấu phẩy động, để xác nhận hoặc cải thiện độ chính xác của Bảng 1 và Bảng 2.

<!-- [Vol. 2 | Book Page 263 | PDF Page 275] -->

**3.** [*15*] Xác suất để hai chữ số đầu tiên của một số thập phân dấu phẩy động là "23", theo quy luật lôgarit là bao nhiêu?

**4.** [*M18*] Văn bản chỉ ra rằng các trang đầu của một bảng lôgarit được sử dụng nhiều sẽ bẩn hơn các trang cuối. Điều gì sẽ xảy ra nếu thay vào đó chúng ta có một bảng *đối lôgarit* (antilogarithm), tức là một bảng cho chúng ta biết giá trị của $x$ khi biết $\log_{10} x$; những trang nào của một bảng như vậy sẽ bẩn nhất?

► **5.** [*M20*] Gọi $U$ là một số thực ngẫu nhiên được phân phối đều trong khoảng $0 < U < 1$. Phân phối của các chữ số đầu tiên của $U$ là gì?

**6.** [*23*] Nếu chúng ta có các từ máy nhị phân chứa $n + 1$ bit, chúng ta có thể sử dụng $p$ bit cho phần định trị của các số nhị phân dấu phẩy động, một bit cho dấu, và $n - p$ bit cho số mũ. Điều này có nghĩa là phạm vi các giá trị có thể biểu diễn được, cụ thể là tỷ số giữa giá trị chuẩn hóa dương lớn nhất và nhỏ nhất, về cơ bản là $2^{2^{n-p}}$. Cùng từ máy đó có thể được sử dụng để biểu diễn các số *thập lục phân* dấu phẩy động, nghĩa là các số dấu phẩy động với cơ số 16, với $p + 2$ bit cho phần định trị ($(p + 2)/4$ chữ số thập lục phân) và $n - p - 2$ bit cho số mũ; khi đó phạm vi các giá trị sẽ là $16^{2^{n-p-2}} = 2^{2^{n-p}}$, giống như trước, và có nhiều bit hơn trong phần định trị. Điều này nghe có vẻ như chúng ta đang nhận được thứ gì đó miễn phí, nhưng điều kiện chuẩn hóa cho cơ số 16 yếu hơn ở chỗ có thể có tới ba bit không đứng đầu trong phần định trị; do đó không phải tất cả $p + 2$ bit đều là "có nghĩa".

Trên cơ sở quy luật lôgarit, xác suất để phần định trị của một số dấu phẩy động cơ số 16 chuẩn hóa dương có đúng 0, 1, 2, và 3 bit không đứng đầu là bao nhiêu? Thảo luận về mức độ đáng mong muốn của hệ thập lục phân so với hệ nhị phân.

**7.** [*HM28*] Chứng minh rằng không có hàm phân phối $F(u)$ nào thỏa mãn (5) với mỗi số nguyên $b \ge 2$, và với mọi giá trị thực $r$ trong phạm vi $1 \le r \le b$.

**8.** [*HM23*] Công thức (10) có đúng khi $m = 0$ với $N_0(\epsilon)$ thích hợp không?

**9.** [*HM25*] (P. Diaconis.) Gọi $P_1(n), P_2(n), \dots$ là một dãy hàm bất kỳ được định nghĩa bằng cách lấy trung bình lặp đi lặp lại một hàm cho trước $P_0(n)$ theo Phương trình (9). Chứng minh rằng $\lim_{m\to\infty} P_m(n) = P_0(1)$ với mọi $n$ cố định.

► **10.** [*HM28*] Văn bản chỉ ra rằng $c_m = \log_{10} r - 1 + \epsilon_m$, trong đó $\epsilon_m$ tiến tới không khi $m \to \infty$. Hãy tìm số hạng tiếp theo trong khai triển tiệm cận của $c_m$.

**11.** [*M15*] Cho trước $U$ là một biến ngẫu nhiên được phân phối theo quy luật lôgarit, hãy chứng minh rằng $1/U$ cũng vậy.

**12.** [*HM25*] (R. W. Hamming.) Mục đích của bài tập này là chỉ ra rằng kết quả của phép nhân dấu phẩy động có xu hướng tuân theo quy luật lôgarit hoàn hảo hơn so với các toán hạng. Gọi $U$ và $V$ là các số dấu phẩy động dương, chuẩn hóa, ngẫu nhiên, có các phần định trị được phân phối độc lập với các hàm mật độ tương ứng là $f(x)$ và $g(x)$. Như vậy, $f_u \le r$ và $f_v \le s$ với xác suất $\int_{1/b}^r \int_{1/b}^s f(x)g(y)\, dy\, dx$, với $1/b \le r, s \le 1$. Gọi $h(x)$ là hàm mật độ của phần định trị của $U \times V$ (chưa làm tròn). Định nghĩa *độ bất thường* (abnormality) $A(f)$ của một hàm mật độ $f$ là sai số tương đối cực đại,

$$A(f) = \max_{1/b \le x \le 1} \left\lvert \frac{f(x) - l(x)}{l(x)} \right\rvert,$$

trong đó $l(x) = 1/(x\ln b)$ là mật độ của phân phối lôgarit.

Chứng minh rằng $A(h) \le \min\bigl(A(f), A(g)\bigr)$. (Đặc biệt, nếu một trong hai thừa số có phân phối lôgarit thì tích cũng có phân phối lôgarit.)

<!-- [Vol. 2 | Book Page 264 | PDF Page 276] -->

► **13.** [*M20*] Chương trình con nhân dấu phẩy động, Thuật toán 4.2.1M, đòi hỏi không hoặc một phép dịch trái trong quá trình chuẩn hóa, tùy thuộc vào việc $f_u f_v \ge 1/b$ hay không. Giả sử rằng các toán hạng đầu vào được phân phối độc lập theo quy luật lôgarit, xác suất để không cần phép dịch trái nào cho việc chuẩn hóa kết quả là bao nhiêu?

► **14.** [*HM30*] Gọi $U$ và $V$ là các số dấu phẩy động dương, chuẩn hóa, ngẫu nhiên có các phần định trị được phân phối độc lập theo quy luật lôgarit, và gọi $p_k$ là xác suất để hiệu các số mũ của chúng bằng $k$. Giả sử rằng phân phối của các số mũ độc lập với các phần định trị, hãy đưa ra một phương trình cho xác suất xảy ra "tràn phần định trị" trong quá trình cộng dấu phẩy động $U \oplus V$, theo cơ số $b$ và các đại lượng $p_0, p_1, p_2, \dots$. So sánh kết quả này với bài tập 1. (Bỏ qua việc làm tròn.)

**15.** [*HM28*] Gọi $U, V, p_0, p_1, \dots$ như trong bài tập 14, và giả sử rằng số học cơ số 10 đang được sử dụng. Hãy chỉ ra rằng bất kể giá trị của $p_0, p_1, p_2, \dots$ là bao nhiêu, tổng $U \oplus V$ sẽ *không* tuân theo quy luật lôgarit một cách chính xác, và trên thực tế xác suất để $U \oplus V$ có chữ số đầu tiên là 1 luôn *nhỏ hơn* nghiêm ngặt so với $\log_{10} 2$.

**16.** [*HM28*] (P. Diaconis.) Cho $P_0(n)$ bằng 0 hoặc 1 với mỗi $n$, và định nghĩa các "xác suất" $P_{m+1}(n)$ bằng cách lấy trung bình lặp lại, như trong (9). Hãy chỉ ra rằng nếu $\lim_{n\to\infty} P_1(n)$ không tồn tại, thì $\lim_{n\to\infty} P_m(n)$ cũng không tồn tại với bất kỳ $m$ nào. [*Gợi ý:* Chứng minh rằng $a_n \to 0$ bất cứ khi nào chúng ta có $(a_1 + \dots + a_n)/n \to 0$ và $a_{n+1} \le a_n + M/n$, với một hằng số cố định $M > 0$ nào đó.]

► **17.** [*HM25*] (M. Tsuji.) Một cách khác để định nghĩa giá trị của $\Pr(S(n))$ là tính đại lượng $\lim_{n\to\infty} \bigl(H_n^{-1} \sum_{k=1}^n [S(k)]/k\bigr)$; có thể chỉ ra rằng *xác suất điều hòa* (harmonic probability) này tồn tại và bằng $\Pr(S(n))$, bất cứ khi nào đại lượng sau tồn tại theo Định nghĩa 3.5A. Chứng minh rằng xác suất điều hòa của mệnh đề "$(\log_{10} n) \bmod 1 < r$" tồn tại và bằng $r$. (Như vậy, các chữ số đầu tiên của các số nguyên thỏa mãn quy luật lôgarit một cách *chính xác* theo nghĩa này.)

► **18.** [*HM30*] Gọi $P(S)$ là một hàm nhận giá trị thực bất kỳ được định nghĩa trên các tập hợp $S$ gồm các số nguyên dương, nhưng không nhất thiết trên tất cả các tập hợp như vậy, thỏa mãn các tiên đề khá yếu sau đây:
- i) Nếu $P(S)$ và $P(T)$ được định nghĩa và $S \cap T = \emptyset$, thì $P(S \cup T) = P(S) + P(T)$.
- ii) Nếu $P(S)$ được định nghĩa, thì $P(S + 1) = P(S)$, trong đó $S + 1 = \{n + 1 \mid n \in S\}$.
- iii) Nếu $P(S)$ được định nghĩa, thì $P(2S) = \frac{1}{2}P(S)$, trong đó $2S = \{2n \mid n \in S\}$.
- iv) Nếu $S$ là tập hợp *tất cả* các số nguyên dương, thì $P(S) = 1$.
- v) Nếu $P(S)$ được định nghĩa, thì $P(S) \ge 0$.

Giả sử thêm rằng $P(L_a)$ được định nghĩa với mọi số nguyên dương $a$, trong đó $L_a$ là tập hợp tất cả các số nguyên có biểu diễn thập phân bắt đầu bằng $a$:

$$L_a = \{n \mid 10^m a \le n < 10^m(a + 1) \text{ với một số nguyên } m \text{ nào đó}\}.$$

(Trong định nghĩa này, $m$ có thể âm; ví dụ, 1 là một phần tử của $L_{10}$, nhưng không phải của $L_{11}$.) Chứng minh rằng $P(L_a) = \log_{10}(1 + 1/a)$ với mọi số nguyên $a \ge 1$.

**19.** [*HM25*] (R. L. Duncan.) Chứng minh rằng các chữ số đầu tiên của các số Fibonacci tuân theo quy luật lôgarit của các phần định trị: $\Pr(10f_{F_n} < r) = \log_{10} r$.

**20.** [*HM40*] Làm sắc bén hơn công thức (16) bằng cách tìm hành vi tiệm cận của $P_m(10^n s) - S_m(s)$ khi $n \to \infty$.
