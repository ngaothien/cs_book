<!-- [Vol. 2 | Book Page 184 | PDF Page 196] -->

## 3.6. TÓM TẮT

CHÚNG TA ĐÃ ĐỀ CẬP đến một số lượng khá lớn các chủ đề trong chương này: Cách sinh các số ngẫu nhiên, cách kiểm định chúng, cách biến đổi chúng trong các ứng dụng, và cách suy ra các sự kiện lý thuyết về chúng. Có lẽ câu hỏi chính trong tâm trí của nhiều độc giả sẽ là, "Kết quả của toàn bộ lý thuyết này là gì? Đâu là một bộ sinh đơn giản, chuẩn mực mà tôi có thể sử dụng trong các chương trình của mình để có được một nguồn số ngẫu nhiên đáng tin cậy?"

Các khảo sát chi tiết trong chương này gợi ý rằng thủ tục sau đây mang lại bộ sinh số ngẫu nhiên đơn giản nhất cho ngôn ngữ máy của hầu hết các máy tính: Ở đầu chương trình, đặt một biến nguyên $X$ bằng một giá trị $X_0$ nào đó. Biến $X$ này chỉ được sử dụng cho mục đích sinh số ngẫu nhiên. Bất cứ khi nào chương trình cần một số ngẫu nhiên mới, hãy đặt

$$X \leftarrow (aX + c) \bmod m \tag{1}$$

và sử dụng giá trị mới của $X$ làm giá trị ngẫu nhiên. Cần phải chọn $X_0$, $a$, $c$, và $m$ một cách thích hợp, và sử dụng các số ngẫu nhiên một cách khôn ngoan, theo các nguyên tắc sau đây:

- **i)** Số "hạt giống" (seed) $X_0$ có thể được chọn tùy ý. Nếu chương trình được chạy nhiều lần và mỗi lần cần một nguồn số ngẫu nhiên khác nhau, hãy đặt $X_0$ bằng giá trị cuối cùng mà $X$ đạt được ở lần chạy trước; hoặc (nếu thuận tiện hơn) đặt $X_0$ bằng ngày và giờ hiện tại. Nếu chương trình có thể cần được chạy lại sau đó với *cùng* các số ngẫu nhiên (chẳng hạn, khi gỡ lỗi), hãy nhớ in ra $X_0$ nếu không có cách nào khác để biết nó.
- **ii)** Số $m$ phải lớn, chẳng hạn ít nhất là $2^{30}$. Nó có thể được lấy một cách thuận tiện bằng kích thước từ máy của máy tính, vì điều này giúp cho việc tính $(aX + c) \bmod m$ khá hiệu quả. Mục 3.2.1.1 thảo luận chi tiết hơn về việc chọn $m$. Việc tính $(aX + c) \bmod m$ phải được thực hiện *chính xác*, không có sai số làm tròn.
- **iii)** Nếu $m$ là một lũy thừa của 2 (tức là nếu đang sử dụng máy tính nhị phân), hãy chọn $a$ sao cho $a \bmod 8 = 5$. Nếu $m$ là một lũy thừa của 10 (tức là nếu đang sử dụng máy tính thập phân), hãy chọn $a$ sao cho $a \bmod 200 = 21$. Cách chọn $a$ này cùng với cách chọn $c$ được đưa ra dưới đây đảm bảo rằng bộ sinh số ngẫu nhiên sẽ tạo ra tất cả $m$ giá trị khả dĩ khác nhau của $X$ trước khi nó bắt đầu lặp lại (xem Mục 3.2.1.2) và đảm bảo "tiềm lực" (potency) cao (xem Mục 3.2.1.3).
- **iv)** Hệ số nhân $a$ tốt nhất nên được chọn nằm giữa $.01m$ và $.99m$, và các chữ số nhị phân hoặc thập phân của nó *không* được có một quy luật đơn giản, đều đặn. Bằng cách chọn một hằng số ngẫu hứng nào đó như $a = 3141592621$ (vốn thỏa mãn cả hai điều kiện trong (iii)), người ta hầu như luôn thu được một hệ số nhân tương đối tốt. Tất nhiên cần phải thực hiện kiểm định thêm nếu bộ sinh số ngẫu nhiên sẽ được sử dụng rộng rãi; ví dụ, không được có các thương số lớn khi thuật toán Euclid được sử dụng để tìm ước chung lớn nhất của $a$ và $m$ (xem Mục 3.3.3). Hệ số nhân phải vượt qua phép kiểm định phổ (Mục 3.3.4)

<!-- [Vol. 2 | Book Page 185 | PDF Page 197] -->

  và một vài phép kiểm định của Mục 3.3.2, trước khi nó được coi là thực sự có một "giấy chứng nhận sức khỏe" hoàn hảo.
- **v)** Giá trị của $c$ là không quan trọng khi $a$ là một hệ số nhân tốt, ngoại trừ việc $c$ không được có ước chung nào với $m$ khi $m$ là kích thước từ máy của máy tính. Do đó ta có thể chọn $c = 1$ hoặc $c = a$. Nhiều người đã sử dụng $c = 0$ cùng với $m = 2^e$, nhưng họ đang hy sinh hai bit độ chính xác và một nửa số giá trị hạt giống chỉ để tiết kiệm vài nano giây thời gian chạy (xem bài tập 3.2.1.2–9).
- **vi)** Các chữ số có trọng số thấp nhất (bên phải) của $X$ không ngẫu nhiên lắm, vì vậy các quyết định dựa trên số $X$ phải luôn chịu ảnh hưởng chủ yếu bởi các chữ số có trọng số cao nhất. Nhìn chung, tốt nhất là nên nghĩ về $X$ như một phân số ngẫu nhiên $X/m$ nằm giữa 0 và 1, tức là hình dung $X$ có dấu phẩy cơ số ở bên trái nó, hơn là xem $X$ như một số nguyên ngẫu nhiên nằm giữa 0 và $m - 1$. Để tính một số nguyên ngẫu nhiên nằm giữa 0 và $k - 1$, ta nên nhân với $k$ rồi cắt bỏ phần lẻ của kết quả. (Đừng chia cho $k$; xem bài tập 3.4.1–3.)
- **vii)** Một hạn chế quan trọng đối với tính ngẫu nhiên của dãy (1) được thảo luận trong Mục 3.3.4, nơi chỉ ra rằng "độ chính xác" trong không gian $t$ chiều sẽ chỉ vào khoảng một phần $\sqrt[t]{m}$. Các ứng dụng Monte Carlo đòi hỏi độ phân giải cao hơn có thể cải thiện tính ngẫu nhiên bằng cách áp dụng các kỹ thuật được thảo luận trong Mục 3.2.2.
- **viii)** Chỉ nên sinh nhiều nhất vào khoảng $m/1000$ số; nếu không tương lai sẽ hành xử ngày càng giống với quá khứ. Nếu $m = 2^{32}$, điều này có nghĩa là một sơ đồ mới (chẳng hạn, một hệ số nhân $a$ mới) nên được áp dụng sau mỗi vài triệu số ngẫu nhiên được tiêu thụ.

Các nhận xét ở trên áp dụng chủ yếu cho việc lập trình bằng ngôn ngữ máy. Một số ý tưởng cũng hoạt động tốt trong các ngôn ngữ lập trình bậc cao; ví dụ, (1) chỉ đơn giản trở thành `X=a*X+c` trong ngôn ngữ C, nếu `X` có kiểu `unsigned long` và nếu $m$ là mô-đun của số học `unsigned long` (thường là $2^{32}$ hoặc $2^{64}$). Nhưng C không cho chúng ta cách thức tốt nào để xem `X` như một phân số, như yêu cầu trong mục (vi) ở trên, trừ khi chúng ta chuyển đổi sang các số dấu phẩy động độ chính xác kép.

Do đó, một biến thể khác của (1) thường được sử dụng trong các ngôn ngữ như C: Chúng ta chọn $m$ là một số nguyên tố gần với số nguyên lớn nhất có thể tính toán dễ dàng, và ta đặt $a$ là một căn nguyên thủy của $m$; số gia $c$ thích hợp cho trường hợp này là bằng không. Khi đó (1) có thể được cài đặt hoàn toàn bằng số học đơn giản trên các số luôn nằm trong khoảng giữa $-m$ và $+m$, sử dụng kỹ thuật của bài tập 3.2.1.1–9. Ví dụ, khi $a = 48271$ và $m = 2^{31} - 1$ (xem dòng 20 của Bảng 3.3.4–1), chúng ta có thể tính $X \leftarrow aX \bmod m$ bằng đoạn mã C

```c
#define MM 2147483647                  /* một số nguyên tố Mersenne */
#define AA 48271       /* hệ số này đạt kết quả tốt trong kiểm định phổ */
#define QQ 44488       /* (long)(MM/AA) */
#define RR 3399        /* MM % AA; điều quan trọng là RR<QQ */
X=AA*(X%QQ)-RR*(long)(X/QQ);
if (X<0) X+=MM;
```

<!-- [Vol. 2 | Book Page 186 | PDF Page 198] -->

ở đây `X` có kiểu `long`, và `X` phải được khởi tạo bằng một giá trị hạt giống khác không nhỏ hơn `MM`. Vì `MM` là số nguyên tố, các bit có trọng số thấp nhất của `X` cũng ngẫu nhiên không kém gì các bit có trọng số cao nhất, nên các biện pháp phòng ngừa ở mục (vi) không còn cần phải thực hiện nữa.

Nếu bạn cần hàng triệu hàng triệu số ngẫu nhiên, bạn có thể kết hợp thủ tục đó với một thủ tục khác, như trong công thức 3.3.4–(38), bằng cách viết thêm một số dòng mã:

```c
#define MMM 2147483399             /* một số nguyên tố không phải Mersenne */
#define AAA 40692                  /* một câu chuyện thành công khác về phổ */
#define QQQ 52774                  /* (long)(MMM/AAA) */
#define RRR 3791                   /* MMM % AAA; một lần nữa nhỏ hơn QQQ */
Y=AAA*(Y%QQQ)-RRR*(long)(Y/QQQ);
if (Y<0) Y+=MMM;
Z=X-Y; if (Z<=0) Z+=MM;
```

Giống như `X`, biến `Y` ban đầu cần phải khác không. Đoạn mã này lệch một chút so với 3.3.4–(38) để đầu ra, `Z`, không bao giờ bằng không; `Z` luôn nằm thực sự giữa 0 và $2^{31}$. Độ dài chu kỳ của dãy `Z` là khoảng 74 triệu tỷ ($74 \times 10^{15}$), và các số của nó giờ đây có số bit chính xác gấp khoảng hai lần so với các số `X`.

Phương pháp này có tính khả chuyển và khá đơn giản, nhưng không nhanh lắm. Một sơ đồ thay thế dựa trên các dãy Fibonacci trễ có phép trừ (bài tập 3.2.2–23) thậm chí còn hấp dẫn hơn, bởi vì nó không chỉ cho phép dễ dàng chuyển đổi giữa các máy tính, mà còn nhanh hơn đáng kể, và mang lại các số ngẫu nhiên có chất lượng tốt hơn do độ chính xác $t$ chiều có lẽ đều tốt với mọi $t \le 100$. Dưới đây là một chương trình con viết bằng C *ran_array*(`long` *aa*`[]`, `int` $n$) sinh ra $n$ số ngẫu nhiên mới và đặt chúng vào một mảng cho trước *aa*, sử dụng hệ thức truy hồi

$$X_j = (X_{j-100} - X_{j-37}) \bmod 2^{30}. \tag{2}$$

Hệ thức truy hồi này đặc biệt phù hợp với các máy tính hiện đại. Giá trị của $n$ phải ít nhất là 100; các giá trị lớn hơn như 1000 được khuyến nghị sử dụng.

```c
#define KK 100                                  /* độ trễ dài */
#define LL  37                                  /* độ trễ ngắn */
#define MM (1L<<30)                             /* mô-đun */
#define mod_diff(x,y) (((x)-(y))&(MM-1))        /* (x-y) mod MM */

long ran_x[KK];                        /* trạng thái của bộ sinh */

void ran_array(long aa[],int n) {
  register int i,j;
  for (j=0;j<KK;j++) aa[j]=ran_x[j];
  for (;j<n;j++) aa[j]=mod_diff(aa[j-KK],aa[j-LL]);
  for (i=0;i<LL;i++,j++) ran_x[i]=mod_diff(aa[j-KK],aa[j-LL]);
  for (;i<KK;i++,j++) ran_x[i]=mod_diff(aa[j-KK],ran_x[i-LL]);
}
```

Mọi thông tin về các số sẽ được sinh ra bởi các lời gọi *ran_array* trong tương lai đều nằm trong *ran_x*, vì vậy bạn có thể tạo một bản sao của mảng đó ngay giữa một quá trình tính toán nếu bạn muốn khởi động lại tại cùng điểm đó về sau mà không cần quay

<!-- [Vol. 2 | Book Page 187 | PDF Page 199] -->

ngược lại toàn bộ về điểm bắt đầu của dãy. Tất nhiên, điều lắt léo khi sử dụng một hệ thức truy hồi như (2) là làm sao khởi động mọi thứ một cách đúng đắn ngay từ đầu, bằng cách thiết lập các giá trị thích hợp cho $X_0, \dots, X_{99}$. Chương trình con sau đây *ran_start*(`long` *seed*) khởi tạo bộ sinh một cách tốt đẹp khi được cung cấp bất kỳ số hạt giống nào nằm trong khoảng từ 0 đến $2^{30} - 3 = 1{,}073{,}741{,}821$ (kể cả hai đầu mút):

```c
#define TT  70   /* khoảng cách tách biệt được đảm bảo giữa các luồng */
#define is_odd(x)  ((x)&1)          /* bit hàng đơn vị của x */
#define evenize(x) ((x)&(MM-2))            /* làm cho x chẵn */

void ran_start(long seed) { /* dùng hàm này để thiết lập ran_array */
  register int t,j;
  long x[KK+KK-1];              /* bộ đệm chuẩn bị */
  register long ss=evenize(seed+2);
  for (j=0;j<KK;j++) {
    x[j]=ss;                      /* mồi khởi động bộ đệm */
    ss<<=1; if (ss>=MM) ss-=MM-2; /* dịch vòng 29 bit */
  }
  for (;j<KK+KK-1;j++) x[j]=0;
  x[1]++;              /* làm cho x[1] (và chỉ x[1]) lẻ */
  ss=seed&(MM-1); t=TT-1; while (t) {
    for (j=KK-1;j>0;j--) x[j+j]=x[j];       /* "bình phương" */
    for (j=KK+KK-2;j>KK-LL;j-=2) x[KK+KK-1-j]=evenize(x[j]);
    for (j=KK+KK-2;j>=KK;j--) if(is_odd(x[j])) {
      x[j-(KK-LL)]=mod_diff(x[j-(KK-LL)],x[j]);
      x[j-KK]=mod_diff(x[j-KK],x[j]);
    }
    if (is_odd(ss)) {              /* "nhân với z" */
      for (j=KK;j>0;j--) x[j]=x[j-1];
      x[0]=x[KK];          /* dịch vòng bộ đệm */
      if (is_odd(x[KK])) x[LL]=mod_diff(x[LL],x[KK]);
    }
    if (ss) ss>>=1; else t--;
  }
  for (j=0;j<LL;j++) ran_x[j+KK-LL]=x[j];
  for (;j<KK;j++) ran_x[j-LL]=x[j];
}
```

Những thao tác có phần kỳ lạ của *ran_start* được giải thích trong bài tập 9, nơi chứng minh rằng các dãy số được sinh ra từ các hạt giống khởi đầu khác nhau là độc lập với nhau: *Mọi khối gồm 100 giá trị liên tiếp $X_n, X_{n+1}, \dots, X_{n+99}$ trong đầu ra tiếp theo của* *ran_array* *sẽ phân biệt với các khối xuất hiện cùng với một hạt giống khác.* (Nói một cách chặt chẽ, điều này chỉ được biết là đúng khi $n < 2^{70}$; nhưng có ít hơn $2^{55}$ nano giây trong một năm.) Do đó, nhiều tiến trình có thể bắt đầu song song với các hạt giống khác nhau và yên tâm rằng chúng đang thực hiện các phép tính độc lập; các nhóm nhà khoa học khác nhau cùng làm việc trên một bài toán tại các trung tâm máy tính khác nhau có thể chắc chắn rằng họ không lặp lại

<!-- [Vol. 2 | Book Page 188 | PDF Page 200] -->

công việc của người khác nếu họ tự giới hạn trong các tập hợp hạt giống khác nhau. Như vậy, hơn một tỷ lô số ngẫu nhiên về cơ bản là rời nhau được cung cấp chỉ bởi các thủ tục đơn lẻ *ran_array* và *ran_start*. Và nếu chừng đó vẫn chưa đủ, bạn có thể thay thế các tham số chương trình 100 và 37 bằng các giá trị khác từ Bảng 3.2.2–1.

Các thủ tục C này sử dụng phép toán AND theo bit '`&`' để đạt hiệu quả cao, vì vậy chúng không hoàn toàn khả chuyển trừ khi máy tính sử dụng biểu diễn bù hai cho các số nguyên. Hầu hết các máy tính hiện đại đều dựa trên số học bù hai, nhưng phép '`&`' không thực sự cần thiết cho thuật toán này. Bài tập 10 chỉ ra cách thu được chính xác cùng các dãy số đó trong FORTRAN mà không dùng bất kỳ mẹo nào như vậy. Mặc dù các chương trình minh họa ở đây được thiết kế để sinh các số nguyên 30 bit, chúng có thể dễ dàng được sửa đổi để sinh các phân số ngẫu nhiên 52 bit nằm giữa 0 và 1, trên các máy tính có số học dấu phẩy động đáng tin cậy; xem bài tập 11.

Bạn có thể muốn đưa *ran_array* vào một thư viện các chương trình con, hoặc bạn có thể thấy rằng ai đó đã làm điều này rồi. Một cách để kiểm tra xem một bản cài đặt của *ran_array* và *ran_start* có tuân thủ đúng đoạn mã ở trên hay không là chạy chương trình kiểm tra sơ bộ sau đây:

```c
void main() { register int m; long a[2009];
  ran_start(310952);
  for (m=0;m<2009;m++) ran_array(a,1009);
  printf("%ld\n", ran_x[0]);
  ran_start(310952);
  for (m=0;m<1009;m++) ran_array(a,2009);
  printf("%ld\n", ran_x[0]);
}
```

Đầu ra được in ra phải là `461390032` (hai lần).

Cảnh báo: Các số được sinh ra bởi *ran_array* thất bại trước phép kiểm định khoảng cách ngày sinh của Mục 3.3.2J, và chúng có những khiếm khuyết khác đôi khi lộ ra trong các mô phỏng có độ phân giải cao (xem các bài tập 3.3.2–31 và 3.3.2–35). Một cách để tránh vấn đề khoảng cách ngày sinh là đơn giản chỉ sử dụng một nửa các số (bỏ qua các phần tử ở vị trí lẻ); nhưng điều đó không chữa được các vấn đề khác. Một thủ tục thậm chí còn tốt hơn là làm theo gợi ý của Martin Lüscher, đã được thảo luận trong Mục 3.2.2: Sử dụng *ran_array* để sinh ra, chẳng hạn, 1009 số, nhưng chỉ sử dụng 100 số đầu tiên trong số này. (Xem bài tập 15.) *Phương pháp này có sự hỗ trợ lý thuyết vừa phải và không có khiếm khuyết nào được biết đến.* Hầu hết người dùng sẽ không cần đến biện pháp phòng ngừa như vậy, nhưng nó chắc chắn ít rủi ro hơn, và nó cho phép một sự đánh đổi thuận tiện giữa tính ngẫu nhiên và tốc độ.

Người ta đã biết rất nhiều về các dãy đồng dư tuyến tính như (1), nhưng tương đối ít điều được chứng minh về các tính chất ngẫu nhiên của các dãy Fibonacci trễ như (2). Cả hai cách tiếp cận đều có vẻ đáng tin cậy trong thực tế, nếu chúng được sử dụng cùng với những lời cảnh báo đã nêu.

Khi chương này được viết lần đầu tiên vào cuối những năm 1960, một bộ sinh số ngẫu nhiên thực sự kinh khủng có tên là `RANDU` đã được sử dụng phổ biến trên hầu hết các máy tính của thế giới (xem Mục 3.3.4). Các tác giả của nhiều đóng góp cho khoa học sinh số ngẫu nhiên thường không nhận thức được rằng các phương pháp cụ thể mà họ đang cổ xúy sẽ tỏ ra không thỏa đáng. Một ví dụ đặc biệt đáng chú ý

<!-- [Vol. 2 | Book Page 189 | PDF Page 201] -->

là trải nghiệm của Alan M. Ferrenberg và các đồng nghiệp của ông, được báo cáo trong *Physical Review Letters* **69** (1992), 3382–3384: Họ đã kiểm tra các thuật toán của mình cho một bài toán ba chiều bằng cách xét trước một bài toán hai chiều có liên quan với đáp số đã biết, và phát hiện ra rằng các bộ sinh số ngẫu nhiên hiện đại được cho là có siêu chất lượng lại đưa ra kết quả sai ở chữ số thập phân thứ năm. Ngược lại, một bộ sinh đồng dư tuyến tính cổ điển bình thường, $X \leftarrow 16807X \bmod (2^{31} - 1)$, lại hoạt động tốt. Có lẽ các nghiên cứu sâu hơn sẽ chỉ ra rằng ngay cả các bộ sinh số ngẫu nhiên được khuyến nghị ở đây cũng chưa thỏa đáng; chúng ta hy vọng điều này không xảy ra, nhưng lịch sử của chủ đề này cảnh báo chúng ta phải thận trọng. Chính sách khôn ngoan nhất mà một người nên tuân theo là chạy mỗi chương trình Monte Carlo ít nhất hai lần bằng cách sử dụng các nguồn số ngẫu nhiên hoàn toàn khác nhau, trước khi coi trọng các câu trả lời của chương trình; điều này không chỉ đưa ra một chỉ báo về tính ổn định của các kết quả, mà nó còn bảo vệ chống lại nguy cơ đặt niềm tin vào một bộ sinh có những khiếm khuyết ẩn giấu. (Mọi bộ sinh số ngẫu nhiên đều sẽ thất bại trong ít nhất một ứng dụng.)

Các thư mục tài liệu tham khảo xuất sắc về các công trình trước năm 1972 về sinh số ngẫu nhiên đã được biên soạn bởi Richard E. Nance và Claude Overstreet, Jr., *Computing Reviews* **13** (1972), 495–508, và bởi E. R. Sowey, *International Stat. Review* **40** (1972), 355–371. Giai đoạn 1972–1984 được Sowey bao quát trong *International Stat. Review* **46** (1978), 89–102; *J. Royal Stat. Soc.* **A149** (1986), 83–107. Những phát triển tiếp theo được thảo luận bởi Shu Tezuka, *Uniform Random Numbers* (Boston: Kluwer, 1995).

Để có một nghiên cứu chi tiết về việc sử dụng các số ngẫu nhiên trong giải tích số, hãy xem J. M. Hammersley và D. C. Handscomb, *Monte Carlo Methods* (London: Methuen, 1964). Cuốn sách này chỉ ra rằng một số phương pháp số được tăng cường nhờ sử dụng các số "tựa ngẫu nhiên" ("quasirandom"), được thiết kế chuyên biệt cho một mục đích nhất định (không nhất thiết phải thỏa mãn các phép kiểm định thống kê mà chúng ta đã thảo luận). Nguồn gốc của các phương pháp Monte Carlo cho máy tính được thảo luận bởi N. Metropolis và R. Eckhardt trong *Stanislaw Ulam 1909–1984*, một số đặc biệt của tạp chí *Los Alamos Science* **15** (1987), 125–136.

Mọi độc giả đều được khuyến khích làm bài tập 6 trong tập hợp các bài toán sau đây.

## BÀI TẬP

- **1.** $[21]$ Hãy viết một chương trình con `MIX` với các đặc trưng sau đây, sử dụng phương pháp (1):

  | | |
  | :--- | :--- |
  | Trình tự gọi: | `JMP RANDI` |
  | Điều kiện đầu vào: | $\text{rA} = k$, một số nguyên dương $< 5000$. |
  | Điều kiện đầu ra: | $\text{rA} \leftarrow \text{một số nguyên ngẫu nhiên } Y$, $1 \le Y \le k$, với mỗi số nguyên có xác suất xấp xỉ bằng nhau; $\text{rX} = \text{?}$; cờ tràn tắt. |

- ► **2.** $[15]$ Một số người từng lo sợ rằng một ngày nào đó máy tính sẽ thống trị thế giới; nhưng họ được trấn an bởi phát biểu rằng một cỗ máy không thể làm bất cứ điều gì thực sự mới mẻ, vì nó chỉ đang tuân theo mệnh lệnh của chủ nhân nó, người lập trình viên. Phu nhân Lovelace đã viết vào năm 1844, "Máy Phân tích (Analytical Engine) không hề có tham vọng *khởi tạo* ra bất cứ thứ gì. Nó có thể làm *bất cứ điều gì mà chúng ta biết cách ra lệnh cho nó* thực hiện." Phát biểu của bà đã được nhiều nhà triết học phát triển sâu thêm. Hãy thảo luận chủ đề này, với các bộ sinh số ngẫu nhiên trong tâm trí.

<!-- [Vol. 2 | Book Page 190 | PDF Page 202] -->

- **3.** $[32]$ (*Một trò chơi xúc xắc.*) Hãy viết một chương trình mô phỏng việc gieo hai con xúc xắc, mỗi con nhận các giá trị $1, 2, \dots, 6$ với xác suất bằng nhau. Nếu tổng là 7 hoặc 11 ngay ở lần gieo đầu tiên, ván chơi thắng; tổng là 2, 3, hoặc 12 thì thua; và với bất kỳ tổng nào khác, hãy gọi tổng đó là "điểm" ("point") và tiếp tục gieo xúc xắc cho đến khi hoặc xuất hiện tổng 7 (thua) hoặc số điểm đó xuất hiện trở lại (thắng).

  Hãy chơi mười ván. Kết quả của mỗi lần gieo xúc xắc cần được in ra dưới dạng $mn$, trong đó $m$ và $n$ là giá trị của hai con xúc xắc, theo sau bởi một lời bình luận thích hợp nào đó (như "snake eyes" [mắt rắn — hai điểm 1] hoặc "little Joe" [chàng Joe nhỏ — tổng bằng 4] hoặc "the hard way" [cách khó — hai mặt giống nhau], v.v.).

- **4.** $[40]$ (*Trò chơi bài Solitaire hay Patience.*) Một số người dành rất nhiều thời gian quý báu để chơi các trò đánh bài một mình (solitaire), và có lẽ tự động hóa sẽ tạo ra một bước tiến quan trọng trong lĩnh vực này. Hãy viết một chương trình thực hiện (i) tráo một bộ bài mô phỏng; (ii) chơi một trò solitaire phổ biến nào đó dựa trên thứ tự của các lá bài trong bộ bài; và (iii) hiển thị kết quả của ván chơi, chỉ ra chương trình đã tiến gần đến chiến thắng tới mức nào. Cần lưu giữ các số liệu thống kê tích lũy. Chương trình có thể được thiết lập để "ăn gian" khi có yêu cầu.

- **5.** $[46]$ (*Sáng tác văn học bằng máy tính.*) Một chương trình truyền hình có tựa đề "Cỗ máy biết suy nghĩ" ("The Thinking Machine"), được phát sóng bởi mạng lưới truyền hình CBS vào ngày 26 tháng 10 năm 1960, đã giới thiệu (trong số những thứ khác) hai vở kịch ngắn theo phong cách miền Viễn Tây được viết bởi một chương trình máy tính. Dưới đây là hai kịch bản đúng như khi chúng được máy tính in ra:

  *Truyện #1.* `(Khẩu súng ở trong tay phải; tiền ở trong tay trái; chiếc ly ở trên bàn; cái chai ở trên bàn; bao súng ở trên người tên cướp; súng của cảnh sát trưởng ở trong tay phải của cảnh sát trưởng; bao súng của cảnh sát trưởng ở trên người cảnh sát trưởng.)`

  ```text
  ROBBER:  (The robber is at the window.) Go to door; open door; go thru door; close
           door; go to corner; put money down at corner; go to table; put gun on
           table; sit and fidget; sit at table; pick up glass with right hand (empty);
           put glass on table; pick up bottle with right hand; pour; put bottle on
           table; pick up glass with right hand; take a drink from glass; put glass on
           table; pick up bottle with right hand; sit at table; sit at table; go to corner;
           go to window; go to table; put bottle on table; sit and fidget; sit at table;
           sit and fidget; go to window; go to table; pick up glass with right hand.
  SHERIFF: (The sheriff is at the window.) See robber; (robber sees sheriff); go to
           door.
  ROBBER:  Put glass on table; pick up gun with right hand; check gun.
  SHERIFF: Wait; open door; see robber; (robber sees sheriff); go thru door.
  ROBBER:  Go to window; aim; fire; SHERIFF NICKED.
  SHERIFF: Go to window; aim; fire; MISSED; go to door; go to window.
  ROBBER:  Go to door; aim; aim.
  SHERIFF: Aim; fire; MISSED.
  ROBBER:  Fire; SHERIFF NICKED.
  SHERIFF: Go to door; aim; fire; MISSED; go thru door; aim.
  ROBBER:  Aim; fire; MISSED; aim; fire; MISSED.
  SHERIFF: Fire; MISSED; go to window; aim; fire; MISSED.
  ROBBER:  Aim; fire; MISSED; aim; fire; MISSED; aim; fire; SHERIFF NICKED.
  SHERIFF: Aim; fire; ROBBER HIT.
  ROBBER:  Drop gun; robber dies.
  SHERIFF: Put gun in holster; go to table; pick up glass with right hand (empty); take
           glass from right hand with left hand; pick up bottle with right hand; pour;
           put bottle on table; take glass from left hand with right hand; take a drink
           from glass; take glass from right hand with left hand; pick up bottle with
           right hand; pour; put bottle on table; take glass from left hand with right
           hand; take a drink from glass; put glass on table; go to corner; pick up
           money with right hand; go to door; go thru door; close door. CURTAIN.
  ```

<!-- [Vol. 2 | Book Page 191 | PDF Page 203] -->

  ![Cuộc đấu súng miền Viễn Tây giữa tên cướp và cảnh sát trưởng.](../../assets/vol2/fig_03_06_western_saga.png)

  *Truyện #2.* `(Khẩu súng ở trong tay phải; tiền ở trong tay trái; chiếc ly ở trên bàn; cái chai ở trên bàn; bao súng ở trên người tên cướp; súng của cảnh sát trưởng ở trong tay phải của cảnh sát trưởng; bao súng của cảnh sát trưởng ở trên người cảnh sát trưởng.)`

  ```text
  ROBBER:  (The robber is at the window.) Go to door; open door; go thru door;
           close door; go to corner; put money down at corner; go to window; put
           gun down at window; lean on window and look; lean on window and look;
           go to corner; count money; go to table; pick up glass with right hand
           (empty); take glass from right hand with left hand; pick up bottle with
           right hand; pour; put bottle on table; take glass from left hand with right
           hand; take a drink from glass; put glass on table; pick up bottle with right
           hand; pour; go to corner; put bottle down at corner; go to window; pick
           up gun with right hand; check gun; put gun in holster; go to table; pick
           up glass with right hand; take a drink from glass; go to window; put glass
           down at window.
  SHERIFF: (The sheriff is at the window.) See robber; (robber sees sheriff); go to
           door.
  ROBBER:  Take gun from holster with right hand; check gun; go to door; check gun;
           put gun down at door.
  SHERIFF: Open door; see robber; (robber sees sheriff); go thru door; go to window.
  ROBBER:  Pick up gun with right hand.
  SHERIFF: Go to table.
  ROBBER:  Aim; fire; MISSED; aim; fire; SHERIFF HIT; blow out barrel; put gun in
           holster.
  SHERIFF: Drop gun; sheriff dies.
  ROBBER:  Go to corner; pick up money with right hand; go to door; go thru door;
           close door. CURTAIN.
  ```

  Việc đọc kỹ các kịch bản này cho thấy sự kịch tính cao độ hiện diện ở đây. Chương trình máy tính đã cẩn thận theo dõi vị trí của từng nhân vật, những thứ đang cầm trong tay họ, v.v. Các hành động được thực hiện bởi các nhân vật là ngẫu nhiên, được chi phối bởi các xác suất nhất định; xác suất của một hành động ngớ ngẩn tăng lên tùy thuộc vào việc nhân vật đó đã uống bao nhiêu rượu và anh ta đã bị đạn sượt qua bao nhiêu lần. Độc giả sẽ có thể suy luận ra các tính chất khác của chương trình bằng cách nghiên cứu các kịch bản mẫu.

<!-- [Vol. 2 | Book Page 192 | PDF Page 204] -->

  Tất nhiên, ngay cả những kịch bản hay nhất cũng đều được viết lại trước khi chúng được dàn dựng, và điều này đặc biệt đúng khi một biên kịch thiếu kinh nghiệm đã chuẩn bị bản thảo ban đầu. Dưới đây là các kịch bản đúng như khi chúng thực sự được sử dụng trong chương trình truyền hình:

  *Truyện #1. Nhạc nổi lên.*
  ```text
  MS  Robber peering thru window of shack.
  CU  Robber's face.
  MS  Robber entering shack.
  CU  Robber sees whiskey bottle on table.
  CU  Sheriff outside shack.
  MS  Robber sees sheriff.
  LS  Sheriff in doorway over shoulder of robber, both draw.
  MS  Sheriff drawing gun.
  LS  Shooting it out. Robber gets shot.
  MS  Sheriff picking up money bags.
  MS  Robber staggering.
  MS  Robber dying. Falls across table, after trying to take last shot at sheriff.
  MS  Sheriff walking thru doorway with money.
  MS  of robber's body, now still, lying across table top. Camera dollies back. (Laughter)
  ```

  *Truyện #2. Nhạc nổi lên.*
  ```text
  CU  of window. Robber appears.
  MS  Robber entering shack with two sacks of money.
  MS  Robber puts money bags on barrel.
  CU  Robber — sees whiskey on table.
  MS  Robber pouring himself a drink at table. Goes to count money. Laughs.
  MS  Sheriff outside shack.
  MS  thru window.
  MS  Robber sees sheriff thru window.
  LS  Sheriff entering shack. Draw. Shoot it out.
  CU  Sheriff. Writhing from shot.
  M/2 shot Sheriff staggering to table for a drink . . . falls dead.
  MS  Robber leaves shack with money bags.*
  ```

  [*Ghi chú:* $\text{CU} = \text{``cận cảnh'' (close up)}$, $\text{MS} = \text{``trung cảnh'' (medium shot)}$, v.v. Các chi tiết ở trên đã được cung cấp một cách hào phóng cho tác giả bởi Thomas H. Wolf, nhà sản xuất của chương trình truyền hình, người đã đề xuất ý tưởng về một vở kịch ngắn do máy tính viết ngay từ đầu, và cả bởi Douglas T. Ross cùng Harrison R. Morse, những người đã tạo ra chương trình máy tính đó.]

  Vào mùa hè năm 1952, Christopher Strachey đã sử dụng bộ sinh số ngẫu nhiên phần cứng của máy tính Ferranti Mark I để soạn bức thư sau đây:

  ```text
  Honey Dear
     My sympathetic affection beautifully attracts your affectionate enthusi-
  asm. You are my loving adoration: my breathless adoration. My fellow
  feeling breathlessly hopes for your dear eagerness. My lovesick adoration
  cherishes your avid ardour.
                                                        Yours wistfully,
                                                             M. U. C.
  ```

  [*Encounter* **3** (1954), 4, 25–31; một ví dụ khác xuất hiện trong bài viết về Máy tính Điện tử trong ấn bản lần thứ 64 của *Pears Cyclopedia* (London, 1955), 190–191.]

  > \* © 1962 bởi Columbia Broadcasting System, Inc. Mọi quyền được bảo lưu. Được sử dụng với sự cho phép. Để biết thêm thông tin, xem J. E. Pfeiffer, *The Thinking Machine* (New York: J. B. Lippincott, 1962).

<!-- [Vol. 2 | Book Page 193 | PDF Page 205] -->

  Độc giả chắc chắn sẽ có nhiều ý tưởng về cách dạy cho một chiếc máy tính biết sáng tác văn học; và đó chính là mục đích của bài tập này.

- ► **6.** $[40]$ Hãy xem xét thư viện chương trình con của từng hệ thống máy tính trong tổ chức của bạn, và thay thế các bộ sinh số ngẫu nhiên bằng những bộ sinh tốt. Hãy cố gắng đừng quá sốc trước những gì bạn tìm thấy.

- ► **7.** $[M40]$ Một lập trình viên quyết định mật mã hóa các tệp của mình bằng cách sử dụng một dãy đồng dư tuyến tính $\langle X_n \rangle$ có chu kỳ $2^{32}$ được sinh bởi (1) với $m = 2^{32}$. Anh ta lấy các bit có trọng số cao nhất $\lfloor X_n/2^{16} \rfloor$ và thực hiện phép XOR (hoặc loại trừ) chúng vào dữ liệu của mình, nhưng giữ bí mật các tham số $a, c$, và $X_0$.

  Hãy chỉ ra rằng đây không phải là một sơ đồ an toàn lắm, bằng cách nghĩ ra một phương pháp suy luận ra hệ số nhân $a$ và sai phân bậc nhất $X_1 - X_0$ trong một khoảng thời gian hợp lý, khi chỉ biết các giá trị của $\lfloor X_n/2^{16} \rfloor$ với $0 \le n < 150$.

- **8.** $[M15]$ Hãy đề xuất một cách tốt để kiểm tra xem một bản cài đặt của các bộ sinh đồng dư tuyến tính có đang hoạt động đúng hay không.

- **9.** $[HM32]$ Gọi $X_0, X_1, \dots$ là các số được tạo ra bởi *ran_array* sau khi *ran_start* đã khởi tạo quá trình sinh với hạt giống $s$, và xét các đa thức
  $$P_n(z) = X_{n+62} z^{99} + X_{n+61} z^{98} + \cdots + X_n z^{37} + X_{n+99} z^{36} + \cdots + X_{n+64} z + X_{n+63}.$$
  - **a)** Chứng minh rằng $P_n(z) \equiv z^{h(s)-n}$ (modulo 2 và $z^{100} + z^{37} + 1$), với một số mũ $h(s)$ nào đó.
  - **b)** Biểu diễn $h(s)$ theo biểu diễn nhị phân của $s$.
  - **c)** Chứng minh rằng nếu $X'_0, X'_1, \dots$ là dãy các số được tạo ra bởi cùng các thủ tục đó từ hạt giống $s' \ne s$, ta có $X_{n+k} \equiv X'_{n'+k} \pmod 2$ với $0 \le k < 100$ chỉ khi $|n - n'| \ge 2^{70} - 1$.

- **10.** $[22]$ Hãy chuyển đổi mã C của *ran_array* và *ran_start* sang các chương trình con FORTRAN 77 sinh ra chính xác cùng các dãy số đó.

- ► **11.** $[M25]$ Giả sử rằng số học dấu phẩy động trên các số thuộc kiểu `double` được làm tròn đúng đắn theo nghĩa của Mục 4.2.2 (do đó chính xác khi các giá trị được giới hạn thích hợp), hãy chuyển đổi các thủ tục C *ran_array* và *ran_start* thành các chương trình tương tự trả về các phân số ngẫu nhiên độ chính xác kép trong phạm vi $[0\,..\,1)$, thay vì các số nguyên 30 bit.

- ► **12.** $[M21]$ Bộ sinh số ngẫu nhiên nào sẽ phù hợp cho một máy tính mini chỉ thực hiện các phép toán số học trên các số nguyên trong phạm vi $[-32768\,..\,32767]$?

- **13.** $[M25]$ Hãy so sánh các bộ sinh trừ-có-mượn của bài tập 3.2.1.1–12 với các bộ sinh Fibonacci trễ được cài đặt trong các chương trình của mục này.

- ► **14.** $[M35]$ (*Tương lai đối đầu với quá khứ.*) Cho $X_n = (X_{n-37} + X_{n-100}) \bmod 2$ và xét dãy
  $$\langle Y_0, Y_1, \dots \rangle = \langle X_0, X_1, \dots, X_{99}, X_{200}, X_{201}, \dots, X_{299}, X_{400}, X_{401}, \dots, X_{499}, X_{600}, \dots \rangle.$$
  (Dãy này tương ứng với việc gọi *ran_array*($a, 200$) lặp đi lặp lại và chỉ nhìn vào các bit có trọng số thấp nhất, sau khi loại bỏ một nửa số phần tử.) Thí nghiệm sau đây đã được lặp lại một triệu lần bằng cách sử dụng dãy $\langle Y_n \rangle$: "Sinh 100 bit ngẫu nhiên; sau đó nếu có từ 60 bit trở lên trong số chúng bằng 0, hãy sinh thêm một bit nữa và in nó ra." Kết quả là in ra 14527 số 0 và 13955 số 1; nhưng xác suất để 28482 bit ngẫu nhiên chứa nhiều nhất 13955 số 1 chỉ vào khoảng $.000358$.

  Hãy đưa ra một lời giải thích toán học tại sao lại có nhiều số 0 được xuất ra đến vậy.

- ► **15.** $[25]$ Hãy viết mã C giúp thuận tiện cho việc sinh các số nguyên ngẫu nhiên thu được từ *ran_array* bằng cách loại bỏ tất cả ngoại trừ 100 phần tử đầu tiên trong mỗi 1009 phần tử, như được khuyến nghị trong phần nội dung chính.
