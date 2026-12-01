<!-- [Vol. 2 | Book Page 330 | PDF Page 342] -->

# 4.5. SỐ HỌC HỮU TỶ

THƯỜNG RẤT QUAN TRỌNG để biết rằng đáp số của một bài toán số nào đó chính xác là $1/3$, chứ không phải một con số dấu phẩy động được in ra là "$0.333333574$". Nếu số học được thực hiện trên các phân số thay vì trên các xấp xỉ của phân số, nhiều phép tính có thể được thực hiện hoàn toàn *mà không có bất kỳ sai số làm tròn tích lũy nào*. Điều này mang lại một cảm giác an tâm dễ chịu vốn thường thiếu vắng khi thực hiện các tính toán dấu phẩy động, và nó có nghĩa là độ chính xác của phép tính không thể cải thiện thêm được nữa.

## 4.5.1. Phân số

Khi mong muốn thực hiện số học phân số, các con số có thể được biểu diễn dưới dạng các cặp số nguyên, $(u/u')$, trong đó $u$ và $u'$ nguyên tố cùng nhau và $u' > 0$. Số không được biểu diễn là $(0/1)$. Ở dạng này, $(u/u') = (v/v')$ khi và chỉ khi $u = v$ và $u' = v'$.

Phép nhân các phân số dĩ nhiên rất dễ dàng; để lập $(u/u') \times (v/v') = (w/w')$, chúng ta chỉ cần tính $uv$ và $u'v'$. Hai tích $uv$ và $u'v'$ có thể không nguyên tố cùng nhau, nhưng nếu $d = \gcd(uv, u'v')$, thì đáp số mong muốn là $w = uv/d$, $w' = u'v'/d$. (Xem bài tập 2.) Các thuật toán hiệu quả để tính ước số chung lớn nhất được thảo luận trong Mục 4.5.2.

Một cách khác để thực hiện phép nhân là tìm $d_1 = \gcd(u, v')$ và $d_2 = \gcd(u', v)$; khi đó đáp số là $w = (u/d_1)(v/d_2)$, $w' = (u'/d_2)(v'/d_1)$. (Xem bài tập 3.) Phương pháp này đòi hỏi hai phép tính gcd, nhưng nó không thực sự chậm hơn phương pháp trước; quá trình tìm gcd bao hàm một số bước lặp về cơ bản tỷ lệ thuận với lôgarit của các đầu vào của nó, vì vậy tổng số bước lặp cần thiết để tính cả $d_1$ lẫn $d_2$ về cơ bản bằng với số bước lặp trong phép tính duy nhất của $d$. Hơn nữa, mỗi bước lặp trong quá trình tính $d_1$ và $d_2$ có tiềm năng nhanh hơn, bởi vì những con số được khảo sát là tương đối nhỏ. Nếu $u$, $u'$, $v$, và $v'$ là các đại lượng độ chính xác đơn, phương pháp này có ưu điểm là không có các số độ chính xác kép nào xuất hiện trong phép tính trừ phi không thể biểu diễn cả hai kết quả $w$ và $w'$ ở dạng độ chính xác đơn.

Phép chia có thể được thực hiện theo cách tương tự; xem bài tập 4.

Phép cộng và phép trừ hơi phức tạp hơn một chút. Quy trình hiển nhiên là đặt $(u/u') \pm (v/v') = \bigl((uv' \pm u'v)/u'v'\bigr)$ rồi rút gọn phân số này về dạng tối giản bằng cách tính $d = \gcd(uv' \pm u'v, u'v')$, giống như trong phương pháp nhân thứ nhất. Nhưng một lần nữa, hoàn toàn có thể tránh phải làm việc với những con số lớn như vậy, nếu chúng ta bắt đầu bằng cách tính $d_1 = \gcd(u', v')$. Nếu $d_1 = 1$, thì tử số và mẫu số mong muốn là $w = uv' \pm u'v$ và $w' = u'v'$. (Theo Định lý 4.5.2D, $d_1$ sẽ bằng $1$ trong khoảng $61$ phần trăm số trường hợp, nếu các mẫu số $u'$ và $v'$ phân phối ngẫu nhiên, vì vậy rất khôn ngoan nếu tách riêng trường hợp này ra.) Nếu $d_1 > 1$, thì đặt $t = u(v'/d_1) \pm v(u'/d_1)$ và tính $d_2 = \gcd(t, d_1)$; cuối cùng đáp số là $w = t/d_2$, $w' = (u'/d_1)(v'/d_2)$. (Bài tập 6 chứng minh rằng các giá trị này của $w$ và $w'$ nguyên tố cùng nhau.) Nếu đang sử dụng các số độ chính xác đơn, phương pháp này chỉ đòi hỏi các phép toán độ chính xác đơn, ngoại trừ việc

<!-- [Vol. 2 | Book Page 331 | PDF Page 343] -->

$t$ có thể là một số độ chính xác kép hoặc lớn hơn một chút (xem bài tập 7); vì $\gcd(t, d_1) = \gcd(t \bmod d_1, d_1)$, nên phép tính $d_2$ không đòi hỏi độ chính xác kép.

Chẳng hạn, để tính $(7/66) + (17/12)$, ta lập $d_1 = \gcd(66, 12) = 6$; sau đó $t = 7 \cdot 2 + 17 \cdot 11 = 201$, và $d_2 = \gcd(201, 6) = 3$, vì vậy đáp số là

$$
\frac{201}{3} \bigg/ \left(\frac{66}{6} \cdot \frac{12}{3}\right) = 67/44.
$$

Để giúp kiểm tra các chương trình con dành cho số học hữu tỷ, người ta gợi ý thực hiện việc nghịch đảo các ma trận đã biết trước ma trận nghịch đảo (chẳng hạn như các ma trận Cauchy, bài tập 1.2.3–41).

Kinh nghiệm với các tính toán phân số cho thấy trong nhiều trường hợp các con số phình ra khá lớn. Vì vậy, nếu $u$ và $u'$ được dự định là các số độ chính xác đơn cho mỗi phân số $(u/u')$, điều quan trọng là phải đưa các phép kiểm tra tràn số (*overflow*) vào từng chương trình con cộng, trừ, nhân, và chia. Đối với những bài toán số mà độ chính xác tuyệt đối là quan trọng, một bộ chương trình con dành cho số học phân số cho phép độ chính xác *tùy ý* ở tử số và mẫu số là hết sức hữu ích.

Các phương pháp của mục này cũng mở rộng sang các trường số khác ngoài các số hữu tỷ; chẳng hạn, chúng ta có thể thực hiện số học trên các đại lượng có dạng $(u + u'\sqrt{5})/u''$, trong đó $u$, $u'$, $u''$ là các số nguyên, $\gcd(u, u', u'') = 1$, và $u'' > 0$; hoặc trên các đại lượng có dạng $(u + u'\sqrt[3]{2} + u''\sqrt[3]{4})/u'''$, v.v.

Thay vì khăng khăng đòi hỏi các tính toán chính xác tuyệt đối với phân số, cũng rất thú vị khi xem xét các số "gạch chéo cố định" (*fixed slash*) và "gạch chéo động" (*floating slash*), vốn tương tự như các số dấu phẩy động nhưng dựa trên các phân số hữu tỷ thay vì các phân số định hướng theo cơ số. Trong cơ chế gạch chéo cố định nhị phân, tử số và mẫu số của một phân số biểu diễn được đều gồm tối đa $p$ bit, với $p$ cho trước nào đó. Trong cơ chế gạch chéo động, *tổng* số bit của tử số cộng với số bit của mẫu số phải có tổng tối đa là $q$, với $q$ cho trước nào đó, và một trường khác của biểu diễn được dùng để cho biết có bao nhiêu bit trong số $q$ bit này thuộc về tử số. Vô cực có thể được biểu diễn là $(1/0)$. Để thực hiện số học trên các số như vậy, ta định nghĩa $x \oplus y = \operatorname{round}(x + y)$, $x \ominus y = \operatorname{round}(x - y)$, v.v., trong đó $\operatorname{round}(x) = x$ nếu $x$ biểu diễn được, ngược lại nó là một trong hai số biểu diễn được nằm kề hai bên $x$.

Thoạt nhìn có vẻ như định nghĩa tốt nhất của $\operatorname{round}(x)$ sẽ là chọn số biểu diễn được nằm gần $x$ nhất, tương tự như cách chúng ta làm tròn trong số học dấu phẩy động. Nhưng kinh nghiệm đã chỉ ra rằng tốt nhất là nên thiên lệch phép làm tròn về phía các con số "đơn giản", bởi vì các số có tử số và mẫu số nhỏ xuất hiện thường xuyên hơn nhiều so với các phân số phức tạp. Chúng ta muốn có nhiều số làm tròn về $\frac{1}{2}$ hơn là về $\frac{127}{255}$. Quy tắc làm tròn tỏ ra thành công nhất trong thực tế được gọi là "làm tròn theo số trung gian" (*mediant rounding*): Nếu $(u/u')$ và $(v/v')$ là hai số biểu diễn được nằm liền kề nhau, sao cho bất cứ khi nào $u/u' \le x \le v/v'$ ta đều phải có $\operatorname{round}(x)$ bằng $(u/u')$ hoặc $(v/v')$, thì quy tắc làm tròn theo số trung gian nói rằng

$$
\operatorname{round}(x) = \frac{u}{u'}\ \text{khi } x < \frac{u + v}{u' + v'}, \qquad \operatorname{round}(x) = \frac{v}{v'}\ \text{khi } x > \frac{u + v}{u' + v'}.
\tag{1}
$$

<!-- [Vol. 2 | Book Page 332 | PDF Page 344] -->

Nếu $x = (u + v)/(u' + v')$ một cách chính xác, ta lấy $\operatorname{round}(x)$ là phân số lân cận có mẫu số nhỏ hơn (hoặc, nếu $u' = v'$, có tử số nhỏ hơn). Bài tập 4.5.3–43 chỉ ra rằng không khó để cài đặt phép làm tròn theo số trung gian một cách hiệu quả.

Chẳng hạn, giả sử chúng ta đang thực hiện số học gạch chéo cố định với $p = 8$, sao cho các số biểu diễn được $(u/u')$ có $-128 < u < 128$ và $0 \le u' < 256$ và $u \perp u'$. Độ chính xác này không cao lắm, nhưng đủ để mang lại cho chúng ta cảm nhận về số học gạch chéo. Các số nằm liền kề với $0 = (0/1)$ là $(-1/255)$ và $(1/255)$; theo quy tắc làm tròn theo số trung gian, do đó chúng ta sẽ có $\operatorname{round}(x) = 0$ khi và chỉ khi $|x| \le 1/256$. Giả sử chúng ta có một phép tính mà tổng thể có dạng $\frac{22}{7} = \frac{314}{159} + \frac{1300}{1113}$ nếu làm việc trong số học hữu tỷ chính xác, nhưng các đại lượng trung gian buộc phải được làm tròn về các số biểu diễn được. Trong trường hợp này, $\frac{314}{159}$ sẽ làm tròn thành $(79/40)$ và $\frac{1300}{1113}$ sẽ làm tròn thành $(7/6)$. Các số hạng đã làm tròn có tổng là $\frac{79}{40} + \frac{7}{6} = \frac{377}{120}$, giá trị này lại làm tròn thành $(22/7)$; như vậy chúng ta đã thu được đáp số chính xác mặc dù đã phải qua ba lần làm tròn. Ví dụ này không phải được cố tình dàn dựng. Khi đáp số của một bài toán là một phân số đơn giản, số học gạch chéo có xu hướng làm cho các sai số làm tròn trung gian tự triệt tiêu lẫn nhau.

Việc biểu diễn chính xác các phân số bên trong máy tính được thảo luận lần đầu tiên trong tài liệu khoa học bởi P. Henrici, *JACM* **3** (1956), 6–9. Số học gạch chéo cố định và gạch chéo động được đề xuất bởi David W. Matula, trong cuốn *Applications of Number Theory to Numerical Analysis*, do S. K. Zaremba biên tập (New York: Academic Press, 1972), 486–489. Những phát triển sâu hơn của ý tưởng này được thảo luận bởi Matula và Kornerup trong *Proc. IEEE Symp. Computer Arith.* **4** (1978), 29–47; *Lecture Notes in Comp. Sci.* **72** (1979), 383–397; *Computing*, Suppl. **2** (1980), 85–111; *IEEE Trans.* **C-32** (1983), 378–388; *IEEE Trans.* **C-34** (1985), 3–18; *IEEE Trans.* **C-39** (1990), 1106–1115.

### BÀI TẬP

**1.** $[15]$ Hãy đề xuất một phương pháp tính toán hợp lý để so sánh hai phân số, nhằm kiểm tra xem có phải $(u/u') < (v/v')$ hay không.

**2.** $[M15]$ Hãy chứng minh rằng nếu $d = \gcd(u, v)$ thì $u/d$ và $v/d$ nguyên tố cùng nhau.

**3.** $[M20]$ Hãy chứng minh rằng $u \perp u'$ và $v \perp v'$ kéo theo $\gcd(uv, u'v') = \gcd(u, v')\gcd(u', v)$.

**4.** $[11]$ Hãy thiết kế một thuật toán chia cho các phân số, tương tự như phương pháp nhân thứ hai trong bài học. (Lưu ý rằng phải xét đến dấu của $v$.)

**5.** $[10]$ Hãy tính $(17/120) + (-27/70)$ bằng phương pháp được khuyến nghị trong bài học.

**► 6.** $[M23]$ Hãy chứng minh rằng $u \perp u'$ và $v \perp v'$ kéo theo $\gcd(uv' + vu', u'v') = d_1 d_2$, trong đó $d_1 = \gcd(u', v')$ và $d_2 = \gcd\bigl(d_1, u(v'/d_1) + v(u'/d_1)\bigr)$. (Do đó nếu $d_1 = 1$ thì ta có $(uv' + vu') \perp u'v'$.)

**7.** $[M22]$ Giá trị tuyệt đối của đại lượng $t$ có thể lớn tới mức nào, trong phương pháp cộng-trừ được khuyến nghị trong bài học, nếu các tử số và mẫu số của dữ liệu đầu vào có giá trị tuyệt đối nhỏ hơn $N$?

**► 8.** $[22]$ Hãy thảo luận việc sử dụng $(1/0)$ và $(-1/0)$ làm các biểu diễn cho $\infty$ và $-\infty$, và/hoặc làm các biểu diễn của tràn số (*overflow*).

**9.** $[M23]$ Nếu $1 \le u', v' < 2^n$, hãy chứng minh rằng $\lfloor 2^{2n}u/u' \rfloor = \lfloor 2^{2n}v/v' \rfloor$ kéo theo $u/u' = v/v'$.

<!-- [Vol. 2 | Book Page 333 | PDF Page 345] -->

**10.** $[41]$ Hãy mở rộng các chương trình con được gợi ý trong bài tập 4.3.1–34 sao cho chúng xử lý được các số hữu tỷ "tùy ý".

**11.** $[M23]$ Xét các phân số có dạng $(u + u'\sqrt{5})/u''$, trong đó $u$, $u'$, $u''$ là các số nguyên, $\gcd(u, u', u'') = 1$, và $u'' > 0$. Hãy giải thích cách chia hai phân số như vậy và thu được một thương có cùng dạng.

**12.** $[M16]$ Số gạch chéo động hữu hạn lớn nhất là bao nhiêu, khi cho trước một cận $q$ trên độ dài tử số cộng với độ dài mẫu số? Những số nào làm tròn về $(0/1)$?

**13.** $[20]$ (Matula và Kornerup.) Hãy thảo luận việc biểu diễn các số gạch chéo động trong một từ nhớ 32-bit.

**14.** $[M23]$ Hãy giải thích cách tính số lượng chính xác các cặp số nguyên $(u, u')$ sao cho $M_1 < u \le M_2$ và $N_1 < u' \le N_2$ và $u \perp u'$. (Điều này có thể được dùng để xác định xem có bao nhiêu số biểu diễn được trong số học gạch chéo. Theo Định lý 4.5.2D, số lượng này sẽ xấp xỉ $(6/\pi^2)(M_2 - M_1)(N_2 - N_1)$.)

**15.** $[42]$ Hãy sửa đổi một trong các trình biên dịch tại cơ sở của bạn sao cho nó thay thế mọi phép tính dấu phẩy động bằng các phép tính gạch chéo động. Hãy thử nghiệm việc sử dụng số học gạch chéo bằng cách chạy những chương trình hiện có vốn được viết bởi những người lập trình thực sự có số học dấu phẩy động trong đầu. (Khi các chương trình con đặc biệt như căn bậc hai hoặc lôgarit được gọi, hệ thống của bạn phải tự động chuyển đổi các số gạch chéo sang dạng dấu phẩy động trước khi chương trình con được gọi, rồi chuyển ngược trở lại dạng gạch chéo sau đó. Cần có một tùy chọn mới để in các số gạch chéo ở định dạng phân số; tuy nhiên, bạn cũng nên in các số gạch chéo ở ký hiệu thập phân như thông thường, nếu không có thay đổi nào được thực hiện đối với chương trình nguồn của người dùng.) Các kết quả tốt hơn hay tệ hơn, khi các số gạch chéo động được thay vào?

**16.** $[40]$ Hãy thử nghiệm số học khoảng (*interval arithmetic*) trên các số gạch chéo.
