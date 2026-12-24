---
layout: kvant_issue
title: "Kvant 1971 — Số 9"
issue_slug: "1971-09"
issue: 9
year: 1971
label: "1971 № 9"
date_label: "Tháng 9/1971"
summary: "Bản dịch tiếng Việt trọn bộ 25 chuyên mục của Tạp chí Toán – Lý Kvant số 9 năm 1971 (Cơ học & hình học, Giao thoa sóng, Vật lý thiên văn, Bài toán M101–M105, F113–F117, Lời giải M61–M63, F72–F74, Hệ phương trình & bất đẳng thức, Olympic, Kvant cho học sinh nhỏ tuổi)."
permalink: /kvant/1971-09/
---

Nguồn lưu trữ bản gốc tiếng Nga: [Архив журнала «Квант» — 1971, № 9](https://www.kvant.digital/issues/1971/9/) (Viện Hàn lâm Khoa học Liên Xô và Viện Hàn lâm Khoa học Sư phạm Liên Xô).

## Mục lục

- [Máy tính và hệ đếm](#bai-1)
- [Trò chuyện về nguyên lý bất định](#bai-2)
- [M. V. Ostrogradsky](#bai-3)
- [Những chuyển động giống nhau](#bai-4)
- [Hai bài toán](#bai-5)
- [Những vệt trăng](#bai-6)
- [Vẻ lấp lánh trong tự nhiên, hay vì sao mắt mèo phát sáng](#bai-7)
- [Liệu máy có thể dịch được không?](#bai-8)
- [Mục bài tập của «Kvant» — Bài toán М101–М105 và Ф113–Ф117](#bai-9)
- [Giải thưởng của «Kvant»](#bai-10)
- [Lời giải các bài toán М61–М63 và Ф72–Ф74](#bai-11)
- [Trò chơi trên mặt phẳng](#bai-12)
- [Phương trình hàm](#bai-13)
- [Gửi bạn đọc — Thực hành cho thí sinh](#bai-14)
- [Tam thức bậc hai](#bai-15)
- [Động học](#bai-16)
- [Ghi chép toán học – cờ vua](#bai-17)
- [Lịch sử phát minh tụ điện](#bai-18)
- [Người ta nhìn thấy điều vô hình như thế nào](#bai-19)
- [«Hạt» và «phản hạt» trong cốc nước khoáng có ga Narzan](#bai-20)
- [Con tem và nhãn hộp diêm tưởng niệm M. V. Ostrogradsky](#bai-21)
- [Những khối lập phương logic](#bai-22)
- [Đáp số, hướng dẫn, lời giải và đính chính](#bai-23)
- [Kvant dành cho học sinh nhỏ tuổi](#bai-24)
- [Gửi các bạn đọc của chúng tôi!](#bai-25)

## Máy tính và hệ đếm {#bai-1}

*R. S. Guter · Toán học · Trang 1–6*

Một chiếc thước logarit nhỏ có thể bỏ gọn vào túi áo. Một chiếc máy tính điện tử cỡ nhỏ (chẳng hạn máy "Promin") có kích thước bằng một chiếc bàn viết, còn máy lớn thì không phải căn phòng nào cũng chứa nổi. Sự khác biệt về tốc độ còn lớn hơn nữa: máy tính bàn phím cơ VMM-2 thực hiện khoảng hai trăm năm mươi phép tính mỗi giờ, trong khi máy BESM-6 thực hiện khoảng một triệu phép tính mỗi giây. Thế nhưng, khi phân loại máy tính, người ta không dựa vào kích thước hay tốc độ mà dựa vào *nguyên lý hoạt động*. Theo nguyên lý hoạt động, máy tính được chia thành *máy tính liên tục* (còn gọi là *máy mô phỏng* hay *máy tương tự*) và *máy tính số* (*máy rời rạc*).

Một chiếc máy tính liên tục đơn giản nhất có thể dễ dàng tự lắp ráp trong phòng thí nghiệm vật lý ở trường học. Để làm được điều đó, chỉ cần lấy một nguồn điện một chiều bất kỳ và mắc kín nó qua một điện trở. Mắc thêm ampe kế và vôn kế vào mạch như chỉ ra trên hình 1, ta sẽ thu được một chiếc máy làm phép nhân và phép chia.

Thật vậy, cường độ dòng điện trong mạch này tuân theo định luật Ôm quen thuộc:

$$I = \frac{U}{R}.$$

Biết hiệu điện thế $$U$$ và điện trở $$R$$, ta có thể đọc số chỉ của ampe kế để tìm thương số $$I$$ của phép chia $$U$$ cho $$R$$. Biết cường độ dòng điện và điện trở, đọc số chỉ của vôn kế ta thu được tích $$U = IR$$.

Ví dụ sơ đẳng này giải thích rất rõ nhận định nghe có vẻ kỳ lạ thoạt đầu: máy tính liên tục thực ra không thực hiện bất kỳ phép tính nào cả. Chúng chỉ tái tạo (mô phỏng) một quá trình được mô tả bởi hàm số, phương trình hoặc hệ phương trình cho trước.

Ở đây, các con số được biểu diễn bằng những đại lượng vật lý có thể thay đổi liên tục. Đó có thể là cường độ dòng điện hoặc điện áp trong mạch điện, nhiệt độ, áp suất, độ dài đoạn thẳng, góc quay của trục, v.v. Độ chính xác của một máy như vậy được quyết định bởi độ chính xác của các dụng cụ vật lý dùng để đo các đại lượng tương ứng.

![Hình 1: Sơ đồ máy tính tương tự đơn giản gồm nguồn điện một chiều, vôn kế, miliampe kế và biến trở](/public/kvant/1971-09/figures/scan-0002.jpg)

Trong máy tính số, con số được biểu diễn hoàn toàn khác. Ở đây, nó được ghi lại dưới dạng số học thông thường và do đó đòi hỏi phải sử dụng một *hệ đếm* xác định nào đó.

Để biểu diễn mỗi chữ số (hàng) của một số trong máy tính số, người ta dành một phần tử đặc biệt có một số lượng xác định các trạng thái ổn định khác nhau. Chẳng hạn, trên bàn tính Nga thông thường (một họ hàng gần gũi hơn với máy tính hiện đại so với thước logarit), để biểu diễn chữ số của mỗi hàng người ta dùng một thanh ngang có xâu mười hạt tính. Độ chính xác khi biểu diễn số trên bàn tính được xác định bởi số hàng của số, tức là số thanh ngang có trên khung bàn tính.

Thuộc nhóm máy tính số còn có các máy tính cơ học (arithmometer) và máy tính phím bấm. Trong đó, để biểu diễn mỗi hàng của số người ta dùng một bánh răng có số răng thay đổi được, có thể nằm ở một trong mười trạng thái ổn định khác nhau tùy theo góc quay của bánh răng trên trục, hoặc một trục bậc thang cũng có mười trạng thái có thể có.

Trong tất cả các trường hợp nêu trên, người ta đều nói đến mười trạng thái của mỗi phần tử. Dễ dàng nhận thấy điều này gắn liền với hệ thập phân: trong mọi hệ đếm theo vị trí, *số lượng các ký hiệu (chữ số) khác nhau cần thiết để biểu diễn một số bằng cơ số của hệ*. Ở đây ta thấy hệ đếm đặt ra yêu cầu của mình đối với cấu tạo của máy tính. Đáp ứng những yêu cầu ấy không khó: trên thanh bàn tính ta có thể xâu bao nhiêu hạt tùy ý, hoặc trên bánh răng ta có thể khắc bao nhiêu răng cần thiết.

Nhưng cũng có khi chính máy tính đặt ra yêu cầu đối với hệ đếm. Chẳng hạn, đối với các phần tử điện, rơle và điện tử, đặc trưng nổi bật là sự tồn tại của *hai* trạng thái ổn định. Ví dụ, rơle điện cơ có thể đóng hoặc ngắt (như công tắc thông thường), tụ điện có thể tích điện hoặc phóng điện, đèn điện tử có thể dẫn điện hoặc không dẫn điện (mở hoặc khóa), lõi ferit có thể bị từ hóa theo chiều này hoặc chiều ngược lại, v.v. Việc sử dụng những phần tử như vậy đòi hỏi tìm đến một hệ đếm chỉ cần hai chữ số là đủ. Đó chính là *hệ đếm nhị phân*: hệ đếm theo vị trí có cơ số *hai*.

Trong hệ này, đơn vị của mỗi hàng tiếp theo gấp đôi đơn vị của hàng trước đó. Vì vậy, số "hai" được biểu diễn là $$10$$, số "bốn" là $$100$$, còn "tám" là $$1000$$.

Dưới đây là dạng biểu diễn của một số số trong hệ nhị phân:

| Số thập phân | Số nhị phân | Số thập phân | Số nhị phân |
| :- | :- | :- | :- |
| 1 | 1 | 6 | 110 |
| 2 | 10 | 7 | 111 |
| 3 | 11 | 8 | 1 000 |
| 4 | 100 | 50 | 110 010 |
| 5 | 101 | 100 | 1 100 100 |

Ưu điểm của hệ nhị phân đối với máy tính không chỉ dừng lại ở việc nó cho phép dùng trực tiếp các phần tử có hai trạng thái ổn định. Khi chế tạo máy tính, điều quan trọng là tổng số các trạng thái ổn định khác nhau của toàn bộ các phần tử. Và xét về mặt này, hệ nhị phân tỏ ra có lợi hơn hệ thập phân. Thật vậy, để ghi chẳng hạn các số nguyên trong khoảng $$1 \le N \le 999$$ trong hệ thập phân, chỉ cần ba phần tử (mỗi phần tử cho một hàng), mỗi phần tử có mười trạng thái. Tổng cộng ta có $$30$$ trạng thái có thể. Trong hệ nhị phân, ta cần mười phần tử, vì $$2^9 = 512 < 999$$ còn $$2^{10} = 1024 > 999$$, nhưng bù lại mỗi phần tử chỉ có hai trạng thái, tức là tổng cộng chỉ có $$20$$ trạng thái có thể.

Một ưu điểm nữa của hệ nhị phân gắn với đặc thù của các phép toán số học. Trong mọi hệ đếm theo vị trí, các phép toán trên số nhiều chữ số đều quy về các phép toán trên số có một chữ số, vì thế để thực hiện chúng chỉ cần biết bảng cộng và bảng nhân các số một chữ số. Trong hệ nhị phân, các bảng này vô cùng đơn giản:

$$\begin{aligned}
0 + 0 &= 0 & 0 \times 0 &= 0 \\
0 + 1 &= 1 + 0 = 1 & 0 \times 1 &= 1 \times 0 = 0 \\
1 + 1 &= 10 & 1 \times 1 &= 1
\end{aligned}$$

Vì ở đây không có chữ số nào khác ngoài số không và số một, nên phép nhân các số nhiều chữ số chỉ quy về việc dịch số và phép cộng. Như vậy, nền tảng của bộ số học trong máy tính làm việc theo hệ nhị phân là *bộ cộng nhị phân nhiều bit*, thực hiện phép cộng hai số nhị phân nhiều chữ số. Cũng chính nhờ nó mà người ta thực hiện tất cả các phép toán số học còn lại. Đến lượt mình, bộ cộng nhiều bit có thể được ghép từ các bộ cộng nhị phân một bit, mỗi bộ dùng để cộng các phần tử của một hàng.

Một bộ cộng nhị phân một bit như vậy phải có ba đầu vào: hai đầu vào nhận giá trị các chữ số ở hàng tương ứng của hai số hạng, còn đầu vào thứ ba là số nhớ có thể có chuyển từ hàng thấp hơn sang hàng này. Đầu ra của bộ cộng phải có hai đường: một đường là chữ số tổng ở hàng đang xét, đường thứ hai là số nhớ có thể có chuyển từ hàng đang xét lên hàng cao hơn. Trên các sơ đồ, bộ cộng nhị phân một bit được ký hiệu như ở hình 2. Bộ cộng nhị phân nhiều bit dễ dàng được ghép từ số lượng cần thiết các bộ cộng một bit (hình 3).

Mỗi chữ số đưa vào bất kỳ đầu vào nào của bộ cộng một bit đều chỉ có thể là không hoặc một. Vì có tất cả ba đầu vào, nên tổng cộng có tám ($$2^3$$) tổ hợp khác nhau. Với mỗi tổ hợp như vậy, bộ cộng phải cho ra các chữ số xác định ở đầu ra. Trong đó, mọi đầu vào đều bình đẳng và giá trị ở các đầu ra không phụ thuộc vào việc số nào đưa vào đầu vào nào, mà phụ thuộc vào tổng số chữ số $$1$$ được đưa vào các đầu vào.

![Hình 2: Ký hiệu bộ cộng nhị phân một bit trên sơ đồ](/public/kvant/1971-09/figures/scan-0003.jpg)

![Hình 3: Sơ đồ bộ cộng nhị phân nhiều bit ghép từ các bộ cộng một bit](/public/kvant/1971-09/figures/scan-0003.jpg)

Chẳng hạn, nếu đầu vào có hai số $$1$$ và một số $$0$$, thì ở đầu ra bộ cộng phải cho ra số $$0$$ làm chữ số tổng của hàng đó và số $$1$$ làm số nhớ chuyển lên hàng cao hơn ($$1 + 1 + 0 = 10$$), bất kể số $$0$$ ở đầu vào là số nhớ từ hàng thấp hơn hay là chữ số của một trong hai số hạng. Vì thế, hoạt động của bộ cộng nhị phân một bit có thể được mô tả bằng bảng dưới đây. Trong đó $$A$$ và $$B$$ ký hiệu các đầu vào nhận chữ số hàng tương ứng của số hạng thứ nhất và thứ hai, $$C$$ là đầu ra chứa chữ số tổng ở hàng đó, còn $$Z_1$$ và $$Z_2$$ lần lượt là số nhớ từ hàng thấp hơn vào hàng này (đầu vào) và từ hàng này sang hàng cao hơn (đầu ra). Bạn hãy tự kiểm tra tính đúng đắn của các kết quả trong bảng.

**Bảng hoạt động của bộ cộng nhị phân một bit**

| Đầu vào $$A$$ | Đầu vào $$B$$ | Đầu vào $$Z_1$$ | Đầu ra $$C$$ | Đầu ra $$Z_2$$ |
| :- | :- | :- | :- | :- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

Trước khi xét các mạch điện cho phép bộ cộng hoạt động theo đúng bảng trên, ta hãy làm quen với các *phép toán logic* (\*), được định nghĩa trên tập gồm hai phần tử $$0$$ và $$1$$.

1. Phép toán "hoặc" (còn gọi là *phép cộng logic*). Kết quả của phép toán này bằng $$1$$ nếu có ít nhất một số hạng bằng $$1$$. Ký hiệu phép toán này bằng dấu $$\lor$$, ta có bảng:

$$0 \lor 0 = 0, \quad 0 \lor 1 = 1 \lor 0 = 1, \quad 1 \lor 1 = 1.$$

2. Phép toán "và" (còn gọi là *phép nhân logic*). Kết quả của phép toán bằng $$1$$ nếu cả hai thừa số đều bằng $$1$$. Ký hiệu phép toán này bằng dấu $$\land$$:

$$0 \land 0 = 0, \quad 0 \land 1 = 1 \land 0 = 0, \quad 1 \land 1 = 1.$$

3. Phép toán *phủ định* được ký hiệu bằng dấu $$\neg$$. Nó biến $$1$$ thành $$0$$ và ngược lại:

$$\neg 0 = 1, \quad \neg 1 = 0.$$

(\*) Xem, chẳng hạn, tạp chí *Kvant* № 4, 1971, tr. 14.

![Hình 4: Các mạch tiếp điểm thực hiện phép toán VÀ và phép toán HOẶC](/public/kvant/1971-09/figures/scan-0004.jpg)

Để thực hiện các phép toán $$C = A \lor B$$ và $$C = A \land B$$, có thể dễ dàng xây dựng các *mạch tiếp điểm* đơn giản (hình 4). Ở đây, giá trị $$1$$ đối với $$A$$ và $$B$$ được biểu thị bằng tiếp điểm đóng, còn $$0$$ bằng tiếp điểm mở. Đối với $$C$$, giá trị $$1$$ tương ứng với sự có mặt của điện áp tại vị trí chỉ ra trên mạch, còn $$0$$ tương ứng với việc không có điện áp. Rõ ràng với phép toán "và", dòng điện đi qua điểm $$C$$ khi và chỉ khi *cả hai* tiếp điểm đều đóng, còn với phép toán "hoặc" — khi *ít nhất một* tiếp điểm đóng.

Người ta cũng dùng rộng rãi các mạch thuộc loại khác. Ví dụ, đối với phép cộng và phép nhân logic có thể dễ dàng lập các mạch diode, trong đó giá trị $$1$$ được đặc trưng bởi sự có mặt của điện thế cao so với đất tại điểm tương ứng, còn giá trị $$0$$ — bởi việc không có điện thế.

Trên hình 5 chỉ ra *mạch trùng hợp* diode thực hiện phép toán "và", trên hình 6 là *mạch gộp* thực hiện phép toán "hoặc". Trong các mạch này người ta dùng diode bán dẫn chỉ dẫn dòng điện theo một chiều, được chỉ ra bởi hướng các cạnh của hình tam giác. Thay vì chúng, có thể dùng đèn điện tử — diode hai điện cực, chỉ cho dòng điện đi qua từ anốt sang catốt.

Nếu đặt một điện thế dương cao vào các điểm $$A$$ và $$B$$ của mạch trùng hợp (hình 5), cả hai diode sẽ bị khóa và tại điểm $$C$$ ta thu được điện thế cao $$+E$$ so với đất. Điều này ứng với các đẳng thức $$A = B = 1$$ và $$C = 1$$. Nếu ở ít nhất một trong hai điểm $$A$$ hoặc $$B$$ không có điện thế cao, tức là $$A = 0$$ hoặc $$B = 0$$, thì diode tương ứng sẽ mở, dòng điện đi qua nó và tại điểm $$C$$ không có điện thế, tức là ta thu được $$C = 0$$.

![Hình 5: Mạch trùng hợp diode thực hiện phép toán VÀ](/public/kvant/1971-09/figures/scan-0005.jpg)

![Hình 6: Mạch gộp diode thực hiện phép toán HOẶC](/public/kvant/1971-09/figures/scan-0005.jpg)

![Hình 7: Bộ đảo pha transistor thực hiện phép toán phủ định KHÔNG](/public/kvant/1971-09/figures/scan-0005.jpg)

Mạch gộp (hình 6) cũng hoạt động tương tự. Nếu đặt điện thế cao vào ít nhất một trong hai điểm $$A$$ hoặc $$B$$, thì tại điểm $$C$$ cũng sẽ có điện thế cao, tức là $$C = 1$$. Trạng thái không có điện thế ở $$C$$, tức $$C = 0$$, chỉ xảy ra khi $$A = B = 0$$.

Hóa ra mạch thực hiện phép phủ định (*bộ đảo pha*) không thể lắp chỉ bằng diode — ở đây cần có *triode*: đèn điện tử ba điện cực, ngoài anốt và catốt còn có *lưới điều khiển*. Triode bán dẫn — *transistor* — cũng có ba chân: *emitơ* (cực phát), *colectơ* (cực góp) và *bazơ* (cực gốc). Transistor chỉ dẫn dòng theo một chiều (chiều này được chỉ bằng mũi tên trên sơ đồ); bazơ đóng vai trò lưới điều khiển: khi đặt vào nó một điện thế thích hợp thì transistor mở (dẫn điện), còn không có điện thế đó thì nó khóa. Những điều đã nói đủ để hiểu hoạt động của bộ đảo pha (hình 7).

Khi đã có trong tay các phần tử thực hiện ba phép toán mô tả ở trên, ta có thể lắp mạch bộ cộng nhị phân một bit hoạt động đúng theo bảng đã cho. Một trong những sơ đồ khả dĩ của bộ cộng được vẽ trên hình 8. Các phần tử cấu thành của nó là bộ đảo pha, các mạch gộp và các mạch trùng hợp. Tất cả chúng đều được vẽ trên sơ đồ dưới dạng các hình chữ nhật ghi tên viết tắt của phép toán mà chúng thực hiện.

Lần lượt xét hoạt động của tất cả các phần tử này, dễ dàng kiểm tra rằng với mọi tổ hợp có thể của dữ liệu đầu vào, các đầu ra đều khớp với bảng đã nêu. Để việc kiểm tra dễ dàng hơn, trên hình 8 người ta xét trường hợp $$A = 1$$, $$B = 0$$, $$Z_1 = 1$$ và đã ghi các chữ số tương ứng ở mọi đầu vào, đầu ra của từng phần tử. Ở đầu ra thu được $$C = 0$$ và $$Z_2 = 1$$, đúng như yêu cầu.

![Hình 8: Sơ đồ bộ cộng nhị phân một bit sử dụng các khối logic VÀ, HOẶC, KHÔNG](/public/kvant/1971-09/figures/scan-0005.jpg)

![Hình 9: Chiếc xe tự hành đầu tiên có "chân" cơ khí](/public/kvant/1971-09/figures/scan-0006.jpg)

Có thể nói rằng các máy tính làm việc theo hệ đếm theo vị trí bắt chước hành vi của con người khi tính "đặt cột". Về bản chất, mọi máy móc đều bắt đầu từ việc bắt chước những gì nhìn thấy ở tự nhiên, ở sinh vật sống: những "cỗ xe tự hành" đầu tiên có "chân" (hình 9), còn những thiết bị bay đầu tiên thì cố làm cánh đập. Không loại trừ khả năng những máy tính hoàn thiện hơn trong tương lai sẽ hoạt động với những hệ đếm hoàn toàn khác. Hiện nay khó có thể nói những hệ như vậy sẽ ra sao, nhưng những nỗ lực tìm kiếm nguyên lý mới đã được tiến hành, và ngay sau đây chúng ta sẽ kể về một trong số đó.

Nhược điểm của các hệ đếm theo vị trí (khi dùng trong máy tính) là các mối liên hệ giữa các hàng, làm chậm việc thực hiện phép toán: để nhận được kết quả cuối cùng ở một hàng nào đó, cần phải xử lý xong hàng đứng trước (hàng thấp hơn). Còn các hệ không theo vị trí (về những phương diện khác vốn kém tiện lợi hơn) lại cho phép làm việc với từng "hàng" một cách độc lập và tách biệt.

Một trong những cách biểu diễn số tự nhiên có thể xem như "hệ đếm không theo vị trí" là *hệ lớp thặng dư*. Trong hệ lớp thặng dư, một số được biểu diễn bằng các số dư của nó khi chia cho một hệ cơ số ("môđun") được chọn trước.

Khi chọn một môđun $$p$$, có $$p$$ số nguyên liên tiếp bất kỳ trong dãy số tự nhiên sở hữu các số dư khác nhau khi chia cho $$p$$. Nếu có nhiều môđun, thì miền các số có cách biểu diễn khác nhau sẽ được mở rộng.

Coi các số dư tương ứng là những ký hiệu biểu diễn con số, ta thu được một hệ đếm không theo vị trí, mà các hàng của nó là số dư ứng với từng môđun riêng biệt. Các chữ số ở mỗi hàng là những số dư khác nhau nhỏ hơn môđun đó. Chọn môđun càng lớn thì miền số biểu diễn được càng rộng và số giá trị có thể của số dư (chữ số ở hàng đó) càng nhiều. Đồng thời, tất cả các hàng của số trong hệ đếm này hoàn toàn độc lập với nhau.

Các phép toán số học trong hệ này được thực hiện rất đơn giản. Chẳng hạn, số dư của tổng hai số khi chia cho môđun $$p$$ bằng tổng các số dư của từng số hạng nếu tổng này nhỏ hơn $$p$$, hoặc kém tổng này một lượng $$p$$. Quy tắc tương tự cũng đúng cho phép nhân.

Ta xét ví dụ về một hệ lớp thặng dư được xác định bởi ba môđun $$p_1 = 7$$, $$p_2 = 9$$, $$p_3 = 10$$. Số $$n$$ trong hệ này sẽ được viết dưới dạng $$(a, b, c)$$, trong đó $$a, b, c$$ lần lượt là số dư khi chia $$n$$ cho $$p_1, p_2, p_3$$. Cách biểu diễn này xác định duy nhất các số tự nhiên trong miền $$0 \le n \le 629$$, với các giá trị có thể của $$a, b, c$$ nằm trong các khoảng $$0 \le a \le 6$$, $$0 \le b \le 8$$, $$0 \le c \le 9$$. Chẳng hạn:

$$5 = (5, 5, 5); \quad 20 = (6, 2, 0);$$

Các phép toán số học:

$$\begin{aligned}
(3, 2, 1) + (1, 4, 4) &= (4, 6, 5); \\
(2, 5, 3) \times (2, 7, 6) &= (4, 8, 8).
\end{aligned}$$

(Trong hệ thập phân, hai đẳng thức này lần lượt tương ứng với $$101 + 274 = 375$$ và $$23 \times 16 = 368$$.)

Tất nhiên, chúng tôi hoàn toàn không khẳng định rằng số học lớp thặng dư chắc chắn sẽ được ứng dụng khi chế tạo các máy tính thế hệ mới (ít nhất vì trong hệ này rất khó so sánh hai số, điều cần thiết cho nhiều mục đích). Nhưng nó là một ví dụ đơn giản và bổ ích cho mối liên hệ giữa các quy luật số học "trừu tượng" (và có phần "cổ điển") với các vấn đề "thuần túy kỹ thuật" của toán học máy tính hiện đại.

## Trò chuyện về nguyên lý bất định {#bai-2}

*M. Ya. Azbel · Vật lý · Trang 7–10*

*Trong số thứ hai của tạp chí chúng ta năm 1971 đã đăng bài viết của M. Ya. Azbel "Đối thoại về nhiệt độ". Bài viết nhận được nhiều phản hồi từ bạn đọc. Trong mọi bức thư đều nói rằng bài viết rất thú vị. Tuy nhiên, trong bài có nhiều lỗi in ấn mà ban biên tập và tác giả xin gửi lời xin lỗi. Trong các bức thư, bạn đọc đã đặt ra những câu hỏi rất hay. Vì vậy, chúng tôi quyết định không chỉ đưa ra danh sách đính chính đơn thuần mà mời tác giả tiếp tục trò chuyện cùng bạn đọc.*

**Tác giả.** Tôi không hề ngờ rằng ban biên tập lại giúp tôi biến cuộc đối thoại tưởng tượng với bạn đọc thành cuộc đối thoại có thật, thậm chí là một cuộc trò chuyện. Dưới đây là những gì bạn đọc Volodya Margulis từ Saransk viết.

**V. Margulis.** Trong bài "Đối thoại về nhiệt độ" của bác, cháu thấy có rất nhiều lỗi in ấn. Hằng số Boltzmann và hằng số Planck bị phóng đại lên hai bậc độ lớn, điện tích electron — lên một bậc độ lớn, v.v.

**Tác giả.** Cháu hoàn toàn đúng. Bác xin tiết lộ cho cháu một bí mật nghề nghiệp: giống như nhiều nhà vật lý lý thuyết khác, bác chỉ nhớ duy nhất một hệ đơn vị: CGSE. Mọi ước lượng và hằng số trong bài của bác đều được tính trong hệ này: hằng số Planck $$h \approx 6{,}5 \times 10^{-27}\text{ erg}\cdot\text{s}$$, hằng số Boltzmann $$k \sim 10^{-16}\text{ erg/độ}$$, điện tích electron $$e \sim 5 \cdot 10^{-10}$$ đơn vị CGSE. (Xin nhắc lại rằng chúng ta chỉ quan tâm đến *bậc độ lớn*!)

Tuy nhiên, trong bài đăng trên tạp chí, mọi phép tính lại được chuyển sang hệ SI và còn bị "biến dạng" nữa. Tất nhiên điều đó rất đáng tiếc, nhưng cũng không đến nỗi quá nghiêm trọng. Với mỗi bạn đọc học sinh — những người cần nắm vững các hệ đơn vị — việc tự tính toán lại và đưa chúng về dạng đúng là điều rất bổ ích. Thực tế là các lỗi đánh máy và lỗi in ấn trong các bài báo khoa học không phải chuyện hiếm, và ta cần học cách đối mặt với chúng một cách bình tĩnh, tự sửa khi cần thiết.

**V. Margulis.** Cháu cũng đã làm như vậy, nhưng phép tính đúng cho thấy đối với electron, thế năng nhỏ hơn động năng tới hai bậc độ lớn. Còn đối với heli, thế năng lại lớn hơn đáng kể so với động năng! (\*)

(\*) Đối với những bạn chưa đọc bài "Đối thoại về nhiệt độ", bác xin giải thích đang nói đến chuyện gì. Từ cái gọi là nguyên lý bất định suy ra rằng giá trị nhỏ nhất có thể của động lượng $$p_{\min}$$ của một hạt bị giam trong vùng có kích thước cỡ $$a$$ là $$p_{\min} \sim \frac{h}{a}$$. Từ đó, động năng nhỏ nhất có thể là $$E_{\text{đ}} \sim \frac{p_{\min}^2}{2m} \sim \frac{h^2}{2ma^2}$$, trong đó $$m$$ là khối lượng hạt.

**Tác giả.** Cháu lại bị một lỗi in ấn khác đánh lừa rồi. Trong mọi công thức của bài báo, viết đúng phải là hằng số Planck $$h$$ chứ không phải $$\hbar = \frac{h}{2\pi}$$. Do đó, động năng của dao động điểm không trong heli vào cỡ

$$\frac{h^2}{2ma^2} \sim 2 \cdot 10^{-15}\text{ erg} \sim 20^{\circ}\text{K}$$

(vì $$m \sim 10^{-23}\text{ g}$$, $$a \sim 3 \cdot 10^{-8}\text{ cm}$$). Giá trị này chỉ lớn hơn giá trị thực tế $$5$$ lần, bất chấp ước lượng rất thô sơ.

Phép tính thế năng tương tác giữa các nguyên tử heli thì bác không thực hiện, vì không thể làm điều đó chỉ từ các lập luận chung chung.

**V. Margulis.** Giờ thì cháu cũng hiểu rõ tình hình đối với khí electron. Theo công thức $$E_{\min} \sim \frac{h^2}{2ma^2}$$ với $$a \sim 3 \cdot 10^{-8}\text{ cm}$$ ta thu được khoảng $$2 \cdot 10^5\text{ K}$$. Và vì $$a$$ có thể thay đổi, ước lượng chỉ có ý nghĩa về bậc độ lớn. Khí electron thực sự có năng lượng cỡ hàng chục, thậm chí hàng trăm nghìn độ.

**Tác giả.** Hoàn toàn chính xác. Cuối cùng bác phải nói rằng bác rất thích bức thư của cháu. Bác rất vui chúc cháu thành công trên con đường tiến tới khoa học. À còn nữa — bác xin lỗi cháu cũng như tất cả các bạn tham gia cuộc trò chuyện vì đã biến thư của các bạn thành những lời thoại.

**Bạn đọc M. Mokhnatkin (Saratov).** Nhưng bác vẫn chưa thuyết phục được cháu đâu. Bởi vì theo nguyên lý bất định thì

$$\Delta p_x \cdot \Delta x = h,$$

chứ không phải $$\Delta p \cdot \Delta x = h$$ như đã viết trong "Đối thoại". Vậy thì, vì $$p^2 = p_x^2 + p_y^2 + p_z^2$$, giá trị năng lượng tối thiểu nêu ra phải nhân ba lên chứ!

**Tác giả.** Nếu trong hệ thức bất định là dấu bằng thì cháu hoàn toàn đúng. Nhưng điều rất quan trọng cần nhớ là: chúng ta chỉ đang nói đến *bậc độ lớn*. Để xác định, giả sử trong ba thành phần $$\Delta p_x, \Delta p_y, \Delta p_z$$ thì $$\Delta p_x$$ là lớn nhất. Khi đó đối với $$\Delta p = \sqrt{(\Delta p_x)^2 + (\Delta p_y)^2 + (\Delta p_z)^2}$$, ta nhận được $$\Delta p_x \le \Delta p \le \Delta p_x \sqrt{3}$$, nên chắc chắn $$\Delta p \sim \Delta p_x$$ và $$\Delta p \Delta x \sim h$$.

Khi tính toán bậc độ lớn, điều quan trọng là không được vượt quá độ chính xác của phép tính; việc "tinh chỉnh" các hệ số chỉ có thể làm mọi thứ tệ hơn. Những phép tính như vậy rất bổ ích, nhưng chúng không thể cho nhiều hơn những gì ta mong đợi — sai số một bậc (mười lần) là chuyện tự nhiên.

Cụ thể, đối với một hạt tự do "bị nhốt" trong một hộp cầu đường kính $$a$$, phép tính chính xác cho kết quả đúng bằng

$$E_{\min} = \frac{h^2}{2ma^2}.$$

**Bạn đọc V. Rubin (Moskva).** Thế tại sao trong trường hợp khí electron bác lại nói đến tương tác Coulomb? Bản thân các electron làm sao có thể tạo thành tinh thể được — chúng đẩy nhau mà!

**Tác giả.** Tất nhiên rồi. Vì thế bác đã nói về các electron *trong kim loại*. Ở đó, các ion dương giữ chúng khỏi bị bay tán loạn. Phép tính liên quan đến tương tác của chúng với các ion đó. Và ta lấy tương tác Coulomb vì lý do sau. Bản thân tương tác tĩnh điện là tương tác cổ điển. Giả sử ứng với mỗi nguyên tử có một electron tự do, khi đó khoảng cách đặc trưng duy nhất của bài toán là khoảng cách giữa các nguyên tử (chính xác hơn là giữa các ion) $$a$$, và ta chỉ quan tâm đến khoảng cách cỡ đó. Khi ấy, đại lượng duy nhất có thứ nguyên năng lượng có thể lập được từ $$a$$ và điện tích electron $$e$$ là $$\frac{e^2}{a}$$.

Tất nhiên, cách viết này chỉ đúng về bậc độ lớn và chỉ ở những khoảng cách như thế. Ở khoảng cách lớn hơn, các điện tích trái dấu che chắn lẫn nhau và tương tác giảm rất nhanh theo khoảng cách.

**V. Rubin.** Một câu hỏi nữa ạ. Tại sao khi bác tính được vận tốc của electron trong hạt nhân vượt quá vận tốc ánh sáng, bác vẫn sử dụng các công thức phi tương đối tính?

**Tác giả.** Bởi vì bác muốn cho thấy rằng: trong cơ học lượng tử phi tương đối tính, sự tồn tại của các electron "bị nhốt" trong hạt nhân sẽ dẫn đến những điều phiền toái. Và điều này gợi ý rằng có lẽ chúng không thể bị nhốt trong đó. Tuy nhiên, cháu tất nhiên đúng: lập luận kiểu như vậy chưa phải là một chứng minh.

Nhân tiện đã nhắc tới chuyện này, chúng ta hãy thực hiện một phép tính chặt chẽ hơn. Lại sử dụng nguyên lý bất định, ta nhận được bậc độ lớn động lượng tối thiểu $$p_{\min}$$ của một electron "bị nhốt" trong hạt nhân có bán kính $$R$$: $$p_{\min} \sim \frac{h}{R}$$. Theo thuyết tương đối, $$p = mv = \frac{m_0 v}{\sqrt{1 - v^2/c^2}}$$ ($$m_0$$ là khối lượng nghỉ của hạt, $$v$$ là vận tốc của nó). Động lượng "của chúng ta" thỏa mãn $$p_{\min} \gg m_0 c$$. Điều này có nghĩa là $$v \approx c$$ và $$p \approx mc$$ ($$m$$ là khối lượng của electron tương đối tính). Vậy đối với electron "bị nhốt" trong hạt nhân,

$$m \sim \frac{h}{Rc},$$

mà điều này cho một giá trị cỡ khối lượng nghỉ của proton. Do đó, việc khối lượng hạt nhân rất gần với tổng khối lượng của riêng các proton và neutron chứng tỏ không có các electron "bị nhốt" trong hạt nhân: nếu rơi vào hạt nhân, chúng dễ dàng thoát ra khỏi đó.

Các em thấy đấy, kích thước vùng mà các hạt tập trung quan trọng đến nhường nào. Vùng này có thể hoặc giới hạn chặt chẽ chuyển động của chúng (như hạt nhân đối với proton và neutron, hay nguyên tử đối với electron), hoặc chỉ mang tính đặc trưng xét theo quan điểm nguyên lý bất định.

**Bạn đọc A. Petrov (Leningrad).** Nếu khoảng cách trung bình giữa các hạt là $$a$$, thì $$\Delta x \ge a$$ và thậm chí có thể có $$\Delta x = L$$, trong đó $$L$$ là kích thước của hệ. Vậy thì $$p_{\min} \sim \frac{h}{L}$$!

**Tác giả.** Hoàn toàn đúng. Chúng ta đang ước lượng năng lượng *đặc trưng*, và nó được xác định bởi khoảng cách trung bình $$a$$. Còn năng lượng nhỏ nhất có thể có là $$\frac{h^2}{2mL^2}$$, đồng thời cũng tồn tại các giá trị năng lượng trung gian ứng với $$a < \Delta x < L$$.

Bác xin giải thích nhận xét này rõ hơn. Khoảng cách trung bình giữa các electron trong kim loại $$a$$ quyết định khoảng cách đặc trưng trong nguyên lý bất định và năng lượng dao động điểm không đặc trưng mà ta đã ước lượng. Tuy nhiên, về nguyên tắc, một số ít electron có thể ở trong các trạng thái hiếm gặp, cách nhau một khoảng cỡ kích thước hệ $$L$$. Tương ứng với điều đó, động năng tối thiểu (năng lượng dao động điểm không) mà một số rất nhỏ electron sở hữu vào cỡ $$\frac{h^2}{2mL^2}$$, tức là cực kỳ nhỏ.

Và chính tại đây bộc lộ sự khác biệt căn bản giữa hạt Fermi và hạt Bose.

Vì các hạt Bose có thể tập hợp với số lượng không giới hạn trong bất kỳ trạng thái nào, nên ở nhiệt độ rất thấp chúng bắt đầu dồn tụ vào chính những trạng thái có năng lượng cực nhỏ — bắt đầu hiện tượng gọi là *ngưng tụ Bose–Einstein* trong không gian năng lượng.

Những điều đã nói đủ để suy ra các đặc trưng cơ bản của khí Bose. Hãy bắt đầu bằng việc xét bức xạ nhiệt nằm trong hốc của một vật được nung nóng (và ở trạng thái cân bằng với vật đó). Vì bức xạ nhiệt gồm các lượng tử sóng điện từ (photon), mà số lượng của chúng trong một đơn vị thể tích do nhiệt độ của vật nung nóng phát ra quyết định, nên đặc trưng năng lượng duy nhất ở đây là nhiệt độ. Do đó năng lượng trung bình của một photon $$\varepsilon$$ vào cỡ $$kT$$. Bây giờ cái cho trước không phải là độ nhòe của khoảng cách, mà là độ nhòe nhiệt của năng lượng. Hãy viết lại nguyên lý bất định dưới dạng hơi khác bằng cách đưa vào thời gian đặc trưng $$\Delta t$$:

$$h \sim \Delta p \Delta x \sim \frac{\Delta p}{\Delta t} \Delta x \Delta t.$$

Nhưng độ biến thiên động lượng trong một khoảng thời gian chính là tích của lực với thời gian tác dụng: $$\Delta p = F \Delta t$$. Vậy thì $$\frac{\Delta p}{\Delta t} \Delta x = F \Delta x$$ chính là công của lực trên quãng đường $$\Delta x$$, tức là theo định luật bảo toàn năng lượng, bằng độ biến thiên năng lượng $$\Delta E$$. Như vậy,

$$\Delta E \Delta t \sim h$$

(một dạng rất quan trọng của nguyên lý bất định).

Đối với photon, $$\Delta E \sim \varepsilon$$, còn đại lượng $$\Delta t$$ vào cỡ thời gian $$\tau$$ đặc trưng cho chu kỳ dao động của photon. Do đó $$\varepsilon \tau \sim h$$ và $$\varepsilon \sim h\nu$$ ($$\nu = \frac{1}{\tau}$$).

Từ đẳng thức thu được, lưu ý rằng $$\varepsilon \sim kT$$, ta tìm được chu kỳ dao động $$\tau = \frac{1}{\nu} \sim \frac{h}{kT}$$ và bước sóng $$\lambda$$ (quãng đường sóng đi được với tốc độ ánh sáng $$c$$ trong một chu kỳ dao động $$\tau$$):

$$\lambda = c\tau \sim \frac{ch}{kT}.$$

Bước sóng quyết định khoảng cách đặc trưng "ứng với mỗi lượng tử" (\*). Thể tích tương ứng là $$\lambda^3$$, nên số photon trong một đơn vị thể tích vào cỡ

$$\lambda^{-3} \sim \left(\frac{kT}{ch}\right)^3.$$

Còn toàn bộ năng lượng của chúng trong một đơn vị thể tích, tức là mật độ năng lượng bức xạ nhiệt, bằng

$$E_1 \sim kT \cdot \lambda^{-3} \sim \frac{(kT)^4}{(ch)^3}.$$

Ta đã nhận được công thức Stefan–Boltzmann nổi tiếng! Công thức chính xác chỉ khác một hệ số $$\frac{\pi^2}{20} \approx \frac{1}{2}$$.

(\*) Tất nhiên khẳng định này nghe có vẻ không thật thuyết phục, nhưng nó hóa ra lại đúng, vì thế tạm thời các em hãy tin nhận nó.

Giờ hãy chuyển từ thế giới vĩ mô của chất khí sang thế giới vi mô của hạt nhân. Ta thử ước lượng bậc độ lớn của lực hạt nhân mà không cần biết gì về chúng, ngoài việc bán kính hạt nhân $$R \sim 10^{-12} - 10^{-13}\text{ cm}$$ và nó gồm các proton và neutron tương tác với nhau. Động năng vào cỡ $$\frac{h^2}{MR^2}$$. Và vì hạt nhân không bị vỡ tan cũng không bị nén lại mà được giữ cân bằng bởi lực hạt nhân, nên thế năng tương tác phải vào cỡ động năng!

Thế là chúng ta đã chạm tới năng lượng cỡ hàng nghìn tỷ ($$10^{12}$$) độ. Chỉ đừng quên rằng đây chính là *năng lượng đo bằng độ*, chứ hoàn toàn không phải *nhiệt độ* của các hạt trong hạt nhân!

Còn hiệu khối lượng của các hạt nhân — proton và neutron — vào cỡ khối lượng electron $$m_e$$. (Điều này không ngẫu nhiên, vì neutron có thể biến đổi thành proton và electron.) Nghĩa là năng lượng gắn với điện tích vào cỡ $$m_e c^2$$, tức là "chỉ" cỡ $$10^{10}$$ độ và nhỏ hơn đáng kể so với năng lượng tương tác hạt nhân. Vì thế lực hạt nhân hầu như không phụ thuộc vào điện tích, và nói riêng về neutron hay proton trong hạt nhân không còn ý nghĩa, người ta gọi chung chúng là "nuclôn".

Vậy vận tốc của các hạt trong hạt nhân là bao nhiêu? Trong cơ học phi tương đối tính $$\frac{Mv^2}{2} \sim \frac{h^2}{MR^2}$$ và $$v \sim \frac{h}{MR}$$. Ta nhận được vận tốc cỡ vận tốc ánh sáng! Ước lượng chính xác hơn dẫn đến $$v \sim 0{,}1c$$, do đó trong nhiều trường hợp, với các hạt trong hạt nhân ở phép gần đúng thô, ta vẫn có thể giới hạn trong lý thuyết phi tương đối tính.

Như các em thấy đấy, việc hiểu các định luật vật lý cơ bản mang lại những hệ quả vật lý sâu sắc, mà chúng ta mới chỉ chạm tới một phần nhỏ.

**Bài tập**

1. Xác định sự phụ thuộc của áp suất vào mật độ hạt (số hạt trong một đơn vị thể tích) trong khí Fermi lý tưởng (\*) ở nhiệt độ thấp. Rút ra phương trình trạng thái của chất khí đó (sai khác một thừa số số học). So sánh nó với phương trình trạng thái của khí cổ điển.
2. Tìm tiêu chuẩn lượng tử của khí Fermi lý tưởng.
3. Xác định sự phụ thuộc theo nhiệt độ của nhiệt dung khí Bose ở nhiệt độ thấp.
4. Tìm tiêu chuẩn cổ điển và tiêu chuẩn lượng tử của khí Bose.
5. Ước lượng kích thước của nguyên tử hiđrô.
6. Biết rằng liên kết giữa các nguyên tử trong chất lỏng và tinh thể chủ yếu do tương tác tĩnh điện quyết định, hãy ước lượng khoảng cách giữa các nguyên tử.

(\*) Xem bài "Đối thoại về nhiệt độ".

## M. V. Ostrogradsky {#bai-3}

*I. A. Maron · Nhân vật lịch sử · Trang 11–14*

*(Nhân kỷ niệm 170 năm ngày sinh)*

Số phận của các ý tưởng và phát kiến khoa học diễn ra rất khác nhau.

Có những ý tưởng ban đầu thu hút sự chú ý của người đương thời nhưng lại tàn lụi ngay khi tác giả còn sống. Có những ý tưởng tồn tại qua nhiều năm rồi rốt cuộc cũng lỗi thời và bị thay thế bởi những ý tưởng mới mẻ, độc đáo và phù hợp hơn. Lại có những ý tưởng dường như bất chấp thời gian, không hề hao mòn. Di sản khoa học và sư phạm của nhà toán học và nhà khai sáng kiệt xuất người Nga Mikhail Vasilyevich Ostrogradsky sở hữu một sức sống bền bỉ và lâu dài đáng ngưỡng mộ như thế.

M. V. Ostrogradsky sinh ngày 24 tháng 9 năm 1801 tại làng Pashennaya, huyện Kobelyak, tỉnh Poltava (nay là quận Kozelshchina, tỉnh Poltava, Cộng hòa XHCN Xô viết Ukraina) trong một gia đình địa chủ không giàu có.

Năm 1816, ông vào học khoa Vật lý – Toán thuộc Đại học Kharkov và chẳng bao lâu đã khiến mọi người kinh ngạc vì những thành công phi thường trong việc học toán. Hiệu trưởng nhà trường, giáo sư T. F. Osipovsky — một nhà toán học tài năng và nhà sư phạm kiệt xuất — đã để mắt tới Ostrogradsky, nhận chàng trai đầy triển vọng này làm học trò gần gũi và trực tiếp hướng dẫn ông học tập.

Tháng 10 năm 1818, Ostrogradsky tốt nghiệp Đại học Kharkov, và đến năm 1820 ông thi đỗ xuất sắc các kỳ thi lấy học vị phó tiến sĩ (kandidat nauk); tưởng chừng con đường thẳng tới chức giáo sư đại học đã mở ra trước mắt ông.

Thế nhưng Ostrogradsky đã không nhận được học vị khoa học, và nguyên nhân của điều đó bắt nguồn từ cuộc đấu tranh tư tưởng gay gắt bùng lên tại Đại học Kharkov và các trường đại học khác ở Nga do làn sóng phản động tràn tới trong những năm cuối triều đại Alexander I. Nạn nhân đầu tiên của thế lực phản động chính là nền khai sáng và các trường đại học.

Những kẻ ngu muội đủ mọi hạng — từ các giám sát viên khu giáo dục quản lý các trường đại học cho đến những kẻ cơ hội chiếm giữ các bộ môn ở đó — đã đồng loạt tấn công tất cả những gì tiên tiến và tiến bộ. Dĩ nhiên, trong hoàn cảnh ấy, giáo sư Osipovsky — người được sinh viên hết lòng yêu mến, con người có lập trường duy vật công khai — đã không còn hợp thời. Ông bị buộc phải nghỉ hưu, và cùng lúc đó thế lực phản động cũng giáng đòn xuống những người đồng chí hướng và môn đệ của ông. Một trong những người đầu tiên gánh chịu đòn thù là học trò giỏi nhất của Osipovsky — Ostrogradsky, người bị mật báo rằng đã không dự các bài giảng triết học và môn bắt buộc đối với mọi sinh viên là "thần học và giáo lý Cơ Đốc". Trên cơ sở nhỏ nhen và bịa đặt ấy, họ không chỉ từ chối cấp học vị phó tiến sĩ cho ông mà còn tước luôn bằng tốt nghiệp đại học. Đó là một sự sỉ nhục chưa từng có đối với nhà khoa học tương lai, người mà tài năng đã được nhìn thấy ngay từ khi ấy.

May thay, đám người ngu muội đã không thể dập tắt tài năng của Ostrogradsky. Ngược lại, tình yêu toán học trong ông càng được củng cố mạnh mẽ, và ông quyết định sang Paris tiếp tục học tập dưới sự hướng dẫn của các nhà toán học kiệt xuất tại Trường Bách khoa — đứa con của Cách mạng Pháp.

Ông tới Paris vào tháng 5 năm 1822. Tại Trường Bách khoa, Đại học Sorbonne và Collège de France, ông theo học các bài giảng của những nhà bác học lừng danh: Cauchy, Fourier, Laplace, Monge, Poisson, Legendre, Sturm, Poncelet, Binet và nhiều người khác — những người đang mở ra những con đường mới trong giải tích toán học, vật lý toán và cơ học. Sau khi nghiên cứu và nắm vững các thành tựu của trường phái toán học Pháp, Ostrogradsky tự mình bắt tay vào giải quyết những vấn đề quan trọng và thời sự bấy giờ, và nhiều khi còn đi trước các đồng nghiệp Paris. Năm 1826, nhà bác học Nga trình lên Viện Hàn lâm Khoa học Paris công trình khoa học đầu tiên của mình — *Luận văn về sự truyền sóng trong bể hình trụ* — được Cauchy đánh giá rất cao và in trong kỷ yếu của Viện Hàn lâm. Có thể đánh giá ý nghĩa khoa học của công trình này chỉ qua việc ngay từ năm 1816 Viện Hàn lâm đã mở một cuộc thi đặc biệt để tìm lời giải cho bài toán đó.

Trong giai đoạn 1824–1827, Ostrogradsky trình bày thêm vài luận văn nữa. Các công trình này củng cố danh tiếng khoa học của nhà bác học trẻ và mang lại cho ông tình bạn cùng sự kính trọng của nhiều nhà toán học Pháp.

Nhưng Mikhail Vasilyevich luôn khôn nguôi nhớ về tổ quốc, nơi người ta cũng biết rất rõ những thành công của ông. Chẳng phải ngẫu nhiên mà khi tiễn thanh niên ra nước ngoài du học, người thân và bạn bè thường dặn dò: "Hãy trở thành một Ostrogradsky."

Năm 1828, ông trở về Nga. Chuyến đi ấy vô cùng gian nan. Dọc đường ông bị cướp sạch, phải đi bộ từ Frankfurt-am-Main tới Petersburg. Một "khách bộ hành Nga" từ nước ngoài trở về trông thật đáng ngờ, và chính quyền đa nghi — vốn nhìn đâu cũng thấy âm mưu nổi dậy của những người Tháng Chạp — đã đặt ông dưới sự giám sát bí mật của cảnh sát. Có lẽ Ostrogradsky đã không hề biết điều này cho tới tận cuối đời.

![Hình 10: Chân dung nhà toán học Nga Mikhail Vasilyevich Ostrogradsky](/public/kvant/1971-09/figures/scan-0013.jpg)

Ngay sau khi Ostrogradsky tới Petersburg, công tác nghiên cứu đầy hiệu quả của ông tại Viện Hàn lâm Khoa học và hoạt động sư phạm sôi nổi đã bắt đầu. Viện Hàn lâm đánh giá rất cao hoạt động khoa học của Ostrogradsky: tháng 8 năm 1830, ông được bầu làm viện sĩ phi thường (extraordinary academician), và một năm sau — viện sĩ chính thức về toán học ứng dụng. Từ đó về sau, cuộc đời ông ngập tràn những thành công sáng tạo, và hoạt động của ông được ghi nhận bằng nhiều danh hiệu học thuật cao quý. Năm 1834 ông được bầu làm viện sĩ Viện Hàn lâm Khoa học Hoa Kỳ, năm 1841 — viện sĩ Viện Hàn lâm Torino, năm 1853 — viện sĩ Viện Hàn lâm Lincei ở Roma và năm 1856 — viện sĩ thông tấn của Viện Hàn lâm Paris.

Các mối quan tâm khoa học của Ostrogradsky đã định hình từ rất sớm, ngay trước khi ông sang Paris. Trong bản giải trình gửi hội đồng Đại học Kharkov hồi năm 1820, Ostrogradsky đã viết rằng ông mong muốn "hoàn thiện bản thân về những khoa học liên quan tới toán học ứng dụng". Và quả thật, ông đã cống hiến nhiều công trình cho vật lý toán và cơ học, cùng với Laplace, Poisson, Fourier, Cauchy, Jacobi và Hamilton đặt nền móng cho các ngành khoa học này.

Về vật lý toán, Ostrogradsky viết 15 công trình. Phần lớn chúng liên quan tới các bài toán truyền nhiệt, lý thuyết đàn hồi và thủy động lực học. Có giá trị khoa học lớn nhất là các công trình về lý thuyết nhiệt. Những nghiên cứu này, bên cạnh các kết quả cực kỳ quan trọng trực tiếp thuộc lý thuyết truyền nhiệt, còn có ý nghĩa toán học đại cương to lớn, bởi lẽ một mặt chúng đặt những bước khởi đầu cho hàng loạt lý thuyết quan trọng vẫn đang phát triển đến tận ngày nay, mặt khác trong đó ông thu được những định lý trở thành một trong các kết quả trung tâm của giải tích toán học.

Là người đầu tiên trong các nhà bác học Nga đi sâu vào cơ học giải tích, các công trình cơ học của ông — bao gồm *Bài giảng cơ học giải tích* và *Giáo trình cơ học thiên thể* — đã trở thành nền móng xây dựng và phát triển trường phái cơ học Nga. Các công trình của Ostrogradsky về giải tích toán học trong đa số trường hợp bắt nguồn từ các nghiên cứu vật lý toán và cơ học: chúng đưa ra lời giải cho các vấn đề toán học do khoa học tự nhiên lý thuyết thời bấy giờ đặt ra. Chẳng hạn, gắn với việc nghiên cứu truyền nhiệt trong vật rắn, ông đã tìm ra công thức nổi tiếng ngày nay có mặt trong mọi sách giáo khoa giải tích với tên gọi *công thức Ostrogradsky–Green*. Hiện nay, công thức này đóng vai trò hết sức to lớn trong vật lý toán, giải tích vectơ và nhiều ngành khác của toán học cùng ứng dụng. Không hề quá lời khi nói rằng Ostrogradsky đã có đóng góp kiệt xuất cho cả lĩnh vực giải tích toán học. Những kết quả của ông đã đi vào toán học hiện đại như một bộ phận cốt yếu, không thể tách rời và là thứ vũ khí cần thiết mà toán học không thể thiếu.

Phạm vi quan tâm của Ostrogradsky còn bao gồm đại số, lý thuyết số và lý thuyết xác suất. Theo lời N. E. Zhukovsky, "trong các tác phẩm của M. V. Ostrogradsky, chúng ta bị cuốn hút bởi tính tổng quát của phép giải tích, bởi tư tưởng chủ đạo rộng lớn như chính những cánh đồng quê hương của ông".

Ostrogradsky đã mang lại một đóng góp vô giá cho khoa học Nga khi đào tạo cả một thế hệ học trò tài năng, những người về sau trở thành các đại diện xuất sắc của khoa học Nga. Trong số học trò của ông có: I. A. Vyshnegradsky — người sáng lập lý thuyết điều chỉnh tự động; N. P. Petrov — tác giả lý thuyết thủy động lực về sự bôi trơn và các nghiên cứu kinh điển về lý thuyết cơ cấu; A. N. Tikhomandritsky, E. I. Beyer, D. M. Delaru, E. F. Sabinin — những giáo sư toán học nổi tiếng, cùng nhiều nhà toán học và kỹ sư kiệt xuất khác.

Một đặc điểm tuyệt vời của các đại diện tiên tiến trong nền khoa học tự nhiên Nga nói chung và các nhà toán học nói riêng là họ không chỉ là những nhà cách tân trong khoa học, những nhà tư tưởng táo bạo, mà còn là những người thầy theo nghĩa rộng lớn nhất của từ này; họ không thu mình trong phạm vi mối quan tâm khoa học cá nhân mà dành một phần đáng kể thời gian và sức lực cho sự nghiệp khai sáng.

Ý nghĩa tiến bộ trong hoạt động sư phạm của các nhà toán học Nga không chỉ nằm ở việc giảng dạy trực tiếp mà còn ở sự tham gia tích cực vào phong trào giáo dục chung, có ảnh hưởng sâu sắc đến sự phát triển của nền giáo dục và văn hóa toán học tại Nga. Hoạt động sư phạm của M. V. Ostrogradsky là minh chứng đặc biệt tiêu biểu cho điều đó.

Là con người của thời đại, một nhà tư tưởng táo bạo và giảng viên xuất sắc, ông đã làm việc không mệt mỏi và đạt nhiều thành quả trên lĩnh vực sư phạm. Ở những giai đoạn khác nhau, ông giảng dạy tại các lớp Sĩ quan thuộc Trường Thiếu sinh quân Hải quân (mở theo sáng kiến của nhà hàng hải và nhà bác học nổi tiếng I. F. Kruzenshtern); là giáo sư tại Viện Quân đoàn Kỹ sư Giao thông — trường kỹ thuật tốt nhất nước lúc bấy giờ (nay là Viện Giao thông Đường sắt Leningrad); giảng dạy tại khoa Vật lý – Toán thuộc Viện Sư phạm Chính — nơi D. I. Mendeleev, N. A. Dobrolyubov và I. A. Vyshnegradsky từng theo học. Từ năm 1841, ông giảng dạy tại các lớp Sĩ quan của Trường Pháo binh Chính và Trường Công binh Chính. Ostrogradsky giữ cương vị giáo sư của tất cả các cơ sở đào tạo đó cho đến cuối đời. Ông có công lớn trong việc thiết lập tiêu chuẩn đào tạo toán học rất cao tại mọi trường kỹ thuật quân sự tồn tại ở Petersburg thời bấy giờ.

Hoạt động sư phạm của Ostrogradsky không chỉ giới hạn ở việc đứng lớp. Trong khoảng hai mươi năm, ông trực tiếp chỉ đạo việc giảng dạy toán học tại các trường quân sự trên toàn nước Nga trên cương vị tổng thanh tra. Trong thời gian ấy, Ostrogradsky đã thực hiện một khối lượng công việc tổ chức và phương pháp luận đồ sộ nhằm nâng cao trình độ chung của nền giáo dục toán học. Ông thu hút vào công việc này những nhà toán học và cơ học lớn nhất đương thời: V. Ya. Bunyakovsky, O. I. Somov, A. N. Savich, I. A. Vyshnegradsky, G. E. Pauker, D. M. Perevoshchikov, P. L. Chebyshev và nhiều người khác.

Dựa trên các kế hoạch giảng dạy, chương trình và đề cương do Ostrogradsky tham gia và chỉ đạo biên soạn, hàng loạt giáo trình toán học dành cho các trường quân sự đã ra đời. Những cuốn sách này để lại dấu ấn sâu đậm trong việc giảng dạy các môn toán ở Nga và trong lịch sử phát triển giáo trình toán học. Bản thân Ostrogradsky cũng không đứng ngoài cuộc: ông đã viết một số tài liệu học tập cùng bộ *Hướng dẫn hình học sơ cấp* gồm ba tập.

Ostrogradsky kiên quyết ủng hộ việc đưa các ý tưởng về hàm số và các khái niệm mở đầu của giải tích vào các lớp cuối cấp trung học. Theo sáng kiến của ông, năm 1850 các yếu tố toán học cao cấp đã được đưa vào chương trình các trường thiếu sinh quân.

Ông còn đi xa hơn nữa và khẳng định rằng những khái niệm cơ bản của toán học cao cấp cần phải trở thành tài sản chung của đông đảo tầng lớp có học thức.

Ostrogradsky bền bỉ đấu tranh để việc giảng dạy toán học và cơ học được gắn chặt với vật lý và khoa học tự nhiên. Theo sáng kiến của ông, các hội nghị liên tịch giữa ủy ban toán học và ủy ban vật lý đã được triệu tập để cùng thảo luận chương trình giảng dạy (\*). Do đó, có đủ cơ sở để kết luận rằng trên nhiều phương diện, Ostrogradsky đã đi trước các ý tưởng của phong trào quốc tế cải cách giảng dạy toán học nảy sinh vào thế kỷ XX.

Mối quan tâm sư phạm của Ostrogradsky không chỉ dừng lại ở các vấn đề phương pháp giảng dạy toán. Ông còn quan tâm sâu sắc đến những vấn đề chung của giáo dục và đào tạo, điều đặc biệt cuốn hút ông trong những năm cuối đời. Đáng chú ý về mặt này là tác phẩm *Những suy nghĩ về giảng dạy*, được ông viết chung với nhà toán học Pháp A. Blum.

Những ý tưởng trình bày trong đó tươi mới và thú vị đến mức nếu cuốn sách nhỏ ấy xuất hiện vào ngày nay, độc giả Xô viết sẽ đón nhận nó như một tác phẩm sư phạm hấp dẫn bàn về những vấn đề giáo dục hoàn toàn hiện đại.

Như vậy, Ostrogradsky hiện ra trước chúng ta không chỉ là nhà toán học lớn nhất của thời đại mình, mà còn là một nhà hoạt động kiệt xuất đã hiến dâng biết bao công sức và nhiệt huyết sáng tạo cho sự nghiệp khai sáng của đất nước nói chung và giáo dục toán học nói riêng. Truyền thống tốt đẹp ấy đang được các nhà toán học Xô viết của chúng ta tiếp nối một cách vẻ vang.

(\*) Tổng thanh tra phụ trách giảng dạy vật lý tại các trường quân sự là viện sĩ E. Kh. Lenz.

## Những chuyển động giống nhau {#bai-4}

*Ya. A. Smorodinsky · Vật lý · Trang 15–17*

Tồn tại một loạt chuyển động cơ học tuy khác nhau về bề ngoài nhưng lại được mô tả bởi cùng những công thức. Vì thế, nếu ta làm rõ các đại lượng thay đổi như thế nào trong một chuyển động, ta có thể rút ra kết luận cho các chuyển động tương tự. Hãy kể về hai chuyển động như thế.

### 1. Dao động điều hòa

Giữa chuyển động tròn và chuyển động điều hòa có thể thiết lập một sự tương ứng rất hữu ích. Xét một chất điểm chuyển động đều trên đường tròn. Vận tốc của nó bằng $$v$$ và hướng theo tiếp tuyến của đường tròn. Nếu ký hiệu bán kính đường tròn là $$R$$, thì gia tốc hướng tâm của điểm bằng $$\frac{v^2}{R}$$ và hướng dọc theo bán kính về tâm (hình 1).

Ta xem hình chiếu của điểm lên một đường kính của đường tròn chuyển động như thế nào. Từ hình vẽ rõ ràng rằng nếu vị trí của điểm trên đường tròn được xác định bởi góc $$\varphi$$, thì vị trí hình chiếu của nó được xác định bởi tọa độ

$$x = R \cos \varphi. \qquad (1)$$

Hình chiếu của vận tốc lên đường kính (ký hiệu là $$u$$) bằng

$$u = -v \sin \varphi \qquad (2)$$

và cuối cùng, hình chiếu của gia tốc bằng

$$a = -\frac{v^2}{R} \cos \varphi. \qquad (3)$$

Từ các công thức (1) và (3) dễ dàng thu được rằng

$$a = -\left(\frac{v^2}{R^2}\right) x. \qquad (4)$$

Một chất điểm khối lượng $$m$$ cũng sẽ chuyển động với gia tốc y hệt như thế dưới tác dụng của lực

$$F = am = -\left(\frac{v^2}{R^2}\right) xm. \qquad (5)$$

Lực như vậy, tỷ lệ với tọa độ, được gọi là lực điều hòa, còn chuyển động dưới tác dụng của lực đó gọi là chuyển động điều hòa.

Thay vì vận tốc dài, ta đưa vào vận tốc góc $$\omega = \frac{v}{R}$$ (đơn vị $$\text{rad/s}$$). Khi đó $$\varphi = \omega t$$ và

$$x = R \cos \omega t, \quad u = -\omega R \sin \omega t, \quad a = -\omega^2 R \cos \omega t.$$

*(Ghi chú hình gốc trên trang 15 in thiếu dấu trừ ở biểu thức $$u = \omega R \sin \omega t$$.)*

![Hình 11: Chuyển động tròn đều và hình chiếu của tọa độ, vận tốc, gia tốc lên đường kính](/public/kvant/1971-09/figures/scan-0015.jpg)

Như vậy, chúng ta đã thu được tất cả các đặc trưng của chuyển động điều hòa. Từ đó có thể kết luận rằng ta có thể thay thế hình chiếu của điểm trên đường tròn bằng một hạt thực sự có chuyển động được mô tả bởi các công thức vừa tìm được.

Xin nhắc lại rằng các đại lượng $$F$$ và $$a$$ trong phương trình Newton là những vectơ. Do đó, có thể chiếu chúng lên bất kỳ phương nào, và mối liên hệ giữa các hình chiếu vẫn được mô tả bởi phương trình Newton.

### Các đường hầm xuyên qua Trái Đất

Hãy chứng tỏ rằng một điểm nằm bên trong Trái Đất cũng chịu tác dụng của một lực điều hòa (bên ngoài Trái Đất, điểm chịu tác dụng của lực $$F = \gamma \frac{Mm}{R^2}$$).

Giả sử chất điểm khối lượng $$m$$ nằm cách tâm Trái Đất một khoảng $$r$$. Tác dụng của Trái Đất lên điểm đó có thể tách thành hai phần (hình 2): tác dụng của hình cầu bên trong (màu đỏ) và tác dụng của lớp vỏ cầu bên ngoài (màu vàng).

Như đã biết, một lớp vỏ cầu không tạo ra trường hấp dẫn bên trong nó (nếu khối lượng riêng $$\rho$$ của nó không đổi) (\*). Vì vậy, chỉ có "phần màu đỏ" tác dụng lên chất điểm, với khối lượng là

$$M = \frac{4}{3}\pi r^3 \rho. \qquad (7)$$

Lực do "phần màu đỏ" tác dụng lên chất điểm bằng

$$F = -\gamma \frac{Mm}{r^2} = -\gamma \frac{4\pi\rho m}{3} \cdot r. \qquad (8)$$

Do đó, bên trong Trái Đất (trong đường hầm), chất điểm chịu tác dụng của một lực điều hòa tỷ lệ với khoảng cách từ nó đến tâm Trái Đất. Chuyển động trong đường hầm hóa ra giống với chuyển động của vật treo vào lò xo — lực đàn hồi của lò xo cũng tỷ lệ với độ giãn của nó.

Bây giờ ta có thể giải bài toán sau: người ta đào một đường hầm hẹp đi xuyên qua tâm Trái Đất (hình 3). Từ điểm $$A$$ người ta thả rơi một hòn đá (không vận tốc ban đầu). Hòn đá sẽ bay tới điểm $$B$$ rồi bắt đầu rơi ngược lại, bay tới $$A$$ rồi lại rơi về $$B$$, cứ thế tiếp diễn. Làm thế nào để tìm chu kỳ dao động?

Thực ra chúng ta đã giải xong bài toán này rồi. Chuyển động của hòn đá trong đường hầm có thể xem như chuyển động hình chiếu của một điểm quay quanh Trái Đất sát bề mặt (chẳng hạn, một vệ tinh trên quỹ đạo tròn gần mặt đất). Vì vậy, tần số dao động của hòn đá trong đường hầm bằng tần số góc quay của vệ tinh quanh Trái Đất. Vì gia tốc hướng tâm của vệ tinh là $$a = \omega^2 R$$ (khoảng cách từ vệ tinh đến bề mặt Trái Đất $$h \ll R$$) và $$a = \frac{F}{m}$$, nên

$$\omega = \sqrt{\frac{a}{R}} = \sqrt{\frac{F}{mR}} = \sqrt{\gamma \frac{4\pi\rho m R}{3mR}} = \sqrt{\gamma \frac{4\pi\rho}{3}}. \qquad (9)$$

![Hình 12: Phân chia Trái Đất thành hình cầu bên trong và lớp vỏ cầu bên ngoài](/public/kvant/1971-09/figures/scan-0016.jpg)

![Hình 13: Đường hầm hẹp đi xuyên qua tâm Trái Đất](/public/kvant/1971-09/figures/scan-0016.jpg)

(\*) Hoặc khối lượng riêng chỉ phụ thuộc vào bán kính mà không phụ thuộc vào góc (xem *Kvant* № 5 (1971), lời giải bài № Ф43 mục "Bài tập của Kvant").

Do đó, chu kỳ dao động bằng

$$T = \frac{2\pi}{\omega} = \sqrt{\frac{3\pi}{\rho\gamma}}. \qquad (10)$$

Cần lưu ý rằng công thức (10) cũng xác định chu kỳ dao động của vật trong một đường hầm đào xuyên qua Trái Đất theo *bất kỳ hướng nào* (không nhất thiết qua tâm). Điều này suy ra từ khẳng định nêu trên rằng phương trình Newton vẫn đúng nếu thay các đại lượng vectơ bằng hình chiếu của chúng lên một phương bất kỳ. Tuy nhiên, cũng có thể chứng minh trực tiếp bằng cách nhận xét rằng dây cung ngắn hơn đường kính bao nhiêu lần thì hình chiếu của lực lên phương dây cung cũng nhỏ hơn chính lực ấy bấy nhiêu lần. Các em hãy tự thử làm điều này.

Chính chu kỳ đó cũng mô tả chuyển động của một điểm dọc theo một đường hầm tròn ngầm có tâm trùng với tâm Trái Đất. (Hãy chứng minh.)

Giờ thì có lẽ các em đã tự chứng minh được rằng nếu đồng thời thả rơi nhiều vật vào các đường hầm khác nhau cùng xuất phát từ một điểm $$A$$ (hình 4), thì tại mọi thời điểm $$t_1, t_2, \dots$$ chúng sẽ cùng nằm trên một đường tròn đi qua điểm $$A$$.

![Hình 14: Các vật thả đồng thời từ điểm A vào các đường hầm dây cung khác nhau cùng nằm trên một đường tròn](/public/kvant/1971-09/figures/scan-0017.jpg)

## Hai bài toán {#bai-5}

*A. Dmitriev · Tạp văn · Trang 17*

**1.** Sau khi người cha qua đời, khoản thừa kế trị giá 1320 rúp được chia theo di chúc cho ba người con trai và một bệnh viện. Nếu người con trai cả, bên cạnh phần của mình, còn được nhận thêm phần dành cho bệnh viện, thì tổng số tiền anh ta nhận được sẽ bằng tổng phần thừa kế của hai người em. Nếu phần dành cho bệnh viện thuộc về người con trai thứ hai, thì cùng với phần vốn có, anh ta sẽ nhận được gấp đôi tổng phần của hai anh em kia. Nếu phần của bệnh viện chuyển cho người con trai thứ ba sử dụng, thì tổng số tiền của anh ta sẽ gấp ba lần tổng phần thừa kế của hai người anh. Hãy tìm giá trị mỗi phần thừa kế.

**2.** Trong trò chơi nổi tiếng "15 ô", các quân cờ được xếp như hình vẽ dưới đây.

| 1 | 2 | 3 | 4 |
| :- | :- | :- | :- |
| 5 | 6 | 7 | 8 |
| 9 | 10 | 11 | 12 |
| 13 | 15 | 14 | |

Cần di chuyển chúng sao cho tổng các số ghi trên các quân cờ ở mỗi trong bốn cột, mỗi trong bốn hàng và mỗi trong hai đường chéo đều bằng $$30$$. Hãy tìm số nước đi ít nhất và chỉ ra trình tự của chúng. Có thể tìm lời giải bằng cách tự cắt các quân cờ bằng bìa cứng đánh số rồi xếp theo thứ tự nêu trên.

## Những vệt trăng {#bai-6}

*L. G. Aslamazov · Vật lý · Trang 18–19*

Ánh sáng phản xạ từ rất nhiều nguồn sáng khác nhau trên mặt nước thường có dạng những dải sáng dài hướng từ nguồn sáng về phía mắt ta. Hãy nhớ lại hình ảnh Mặt Trời phản chiếu trên biển lúc hoàng hôn hay ánh đèn đường phản chiếu trên sông gần bờ kè. Mặt Trăng cũng trải một dải sáng rộng khi phản chiếu trên mặt biển hoặc mặt hồ.

Tất cả những hiện tượng ấy xảy ra do mỗi con sóng nhỏ trên mặt nước tạo ra một ảnh riêng biệt. Hãy thử tìm hiểu xem vì sao toàn bộ những con sóng được chiếu sáng lại hợp thành một hình thù thuôn dài kéo từ nguồn sáng tới người quan sát — một "vệt sáng".

Gợn sóng nhỏ (lăn tăn) hình thành trên mặt nước khi gió có tốc độ từ $$2$$ đến $$13\text{ m/s}$$. Khi gió nhẹ hơn, mặt nước phản chiếu như một chiếc gương phẳng (trạng thái lặng gió). Khi gió mạnh hơn — mặt nước phủ đầy bọt trắng xóa và vệt sáng mất đi đường viền rõ nét. Có thể hình dung gợn sóng lăn tăn như vô số sóng nhỏ phân bố hoàn toàn ngẫu nhiên trên mặt nước và xuất hiện với tần suất như nhau theo mọi hướng. Độ dốc sườn sóng khi ấy không vượt quá một giá trị giới hạn $$\alpha$$ nào đó, phụ thuộc vào sức gió và có thể đạt tới $$20^{\circ} - 30^{\circ}$$.

Giờ hãy thử tìm ranh giới của dải sáng bằng cách đơn giản hóa bài toán đôi chút. Cụ thể, ta coi rằng tại mọi vị trí trên mặt nước đều có rất nhiều sóng gương nhỏ có độ dốc sườn thay đổi từ $$0$$ đến $$\alpha$$ và hướng theo mọi phương khác nhau. Ngoài ra, để đơn giản, ta giả sử người quan sát và nguồn sáng nằm ở cùng một độ cao $$h$$ phía trên mặt nước (hình 1).

![Hình 15: Sơ đồ phản xạ ánh sáng tạo nên dải sáng dọc theo đường nối nguồn sáng và người quan sát](/public/kvant/1971-09/figures/scan-0018.jpg)

![Hình 16: Sơ đồ xác định bề rộng dải sáng theo độ nghiêng giới hạn của sóng](/public/kvant/1971-09/figures/scan-0018.jpg)

Một chiếc gương nhỏ nằm ngang sẽ hắt ánh sáng vào mắt người quan sát $$O$$ chỉ khi khoảng cách từ nó đến người quan sát bằng khoảng cách từ nó đến nguồn sáng (tại điểm $$M$$). Nếu gương nghiêng một góc $$\alpha$$ về phía người quan sát thì để ánh sáng phản xạ vẫn lọt vào mắt, gương phải dịch ra xa người quan sát một chút (điểm $$N$$). Chiếc gương nghiêng một góc $$\alpha$$ theo chiều ngược lại phải nằm tại điểm $$N'$$.

Những vị trí nghiêng đó tương ứng với các tư thế cực biên của sóng mà ánh sáng phản xạ từ chúng vẫn còn lọt vào mắt ta. Vì thế, khoảng cách giữa $$N$$ và $$N'$$ quyết định chiều dài của vệt sáng. Ở tất cả các điểm nằm giữa $$N$$ và $$N'$$, luôn tồn tại những sườn sóng có đủ độ nghiêng để phản xạ tia sáng vào mắt ta.

Bây giờ hãy xét các góc giữa các tia sáng. Từ hình vẽ ta thấy rằng $$\beta + \alpha = \gamma + \delta$$ và $$\beta - \alpha = \varepsilon = \delta$$, từ đó suy ra $$\gamma = \alpha + \beta - (\beta - \alpha) = 2\alpha$$. Như vậy, ta đi đến kết luận rằng góc trông trục lớn của vệt sáng đúng bằng góc giữa hai sườn sóng dốc nhất. Không khó để tính được cả kích thước thẳng của trục lớn $$NN'$$.

Trục ngắn của vệt sáng phản xạ cũng được tìm một cách tương tự. Nếu dịch chiếc gương nhỏ từ điểm $$M$$ theo phương vuông góc với $$NN'$$, thì để ánh sáng phản xạ lọt vào mắt người quan sát, phải xoay gương một góc nào đó quanh trục song song với $$NN'$$ (hình 2). Coi rằng góc nghiêng giới hạn của gương vẫn bằng $$\alpha$$, ta tìm được bề rộng dải sáng $$PP' = 2h\tan\alpha$$, và do đó trục ngắn trương một góc

$$\beta = \frac{2h\tan\alpha}{\sqrt{l^2 + h^2}}.$$

Tỷ số giữa hai bán trục biểu kiến của vệt sáng sẽ bằng $$\frac{\beta}{2\alpha}$$, hay nếu coi vệt sáng nhỏ và góc $$\alpha$$ nhỏ, bằng $$\frac{\beta}{2\alpha} = \sin\omega$$, trong đó $$\omega$$ là góc mà ta nhìn xuống mặt nước.

Góc này càng nhỏ thì vệt sáng càng thuôn dài. Nếu ánh nhìn lướt sát mặt nước thì vệt sáng sẽ kéo dài và thu hẹp ra vô hạn.

Khi quan sát các vệt sáng trên mặt biển, góc $$\omega$$ thường nhỏ — các vệt sáng kéo dài tới tận đường chân trời (xem các bức ảnh trên hình 3), vì vậy ta chỉ có thể nói về bề rộng của vệt sáng. Và mặc dù các công thức thu được không áp dụng đúng nguyên xi cho trường hợp này, dùng chúng ta vẫn không chỉ giải thích được về mặt định tính nguồn gốc của các vệt sáng mà còn hiểu được sự phụ thuộc của bề rộng vệt sáng vào sức gió và độ cao Mặt Trời trên đường chân trời: khi $$\alpha$$ và $$h$$ tăng thì bề rộng vệt sáng tăng lên.

![Hình 17: Bốn ảnh chụp vệt sáng trên mặt nước ở tốc độ gió 2, 5, 12, 12 m/s và độ cao Mặt Trời 7, 13, 20, 30 độ](/public/kvant/1971-09/figures/scan-0019.jpg)

*(Chú thích hình gốc: Hình 3. Tốc độ gió (từ trái sang phải): $$2\text{ m/s}$$, $$5\text{ m/s}$$, $$12\text{ m/s}$$, $$12\text{ m/s}$$. Độ cao của Mặt Trời trên đường chân trời: $$7^{\circ}$$, $$13^{\circ}$$, $$20^{\circ}$$, $$30^{\circ}$$.)*

## Vẻ lấp lánh trong tự nhiên, hay vì sao mắt mèo phát sáng {#bai-7}

*S. A. Kheyfets · Vật lý · Trang 20–24*

Niềm say mê những vật lấp lánh ẩn sâu ở đâu đó trong tiềm thức. Đứa trẻ lần đầu tiên nhìn thấy ánh sáng liền vươn tay về phía vật chói lọi; thổ dân sẵn sàng đổi cả thức ăn lẫn nước uống để lấy những món đồ trang sức lóng lánh. Người ta gọi một trí tuệ sắc sảo, sâu sắc là "tỏa sáng" (lấp lánh). Chúng ta sẽ không tìm hiểu xem sự chú ý dành cho vật lấp lánh có liên quan đến ký ức nguyên thủy về ngọn lửa nhảy múa hay thuật thôi miên hay không, mà hãy thử phân tích *vì sao* lại xuất hiện ánh lấp lánh — dù là ánh kim của vàng, vẻ rực rỡ của kim cương hay đôi mắt mèo trong bóng tối.

Chúng ta đánh giá độ sáng của một vật theo lượng ánh sáng phản xạ từ vật đó và lọt vào mắt mình (\*). Rõ ràng lượng sáng này phụ thuộc vào cả phần ánh sáng bị phản xạ lẫn tính định hướng của nó. Tờ giấy trắng phản xạ tốt hơn giấy đen, bề mặt gương phản xạ tốt hơn bề mặt nhám.

Hướng của ánh sáng phản xạ từ một bề mặt nhẵn được xác định bởi định luật quen thuộc: góc tới bằng góc phản xạ. Còn năng lượng ánh sáng phản xạ còn phụ thuộc vào chiết suất $$n$$ của môi trường. Nếu ánh sáng chiếu vuông góc tới mặt phân cách giữa hai môi trường có chiết suất $$n_1$$ và $$n_2$$, thì phần năng lượng bị phản xạ bằng

$$\eta = \left(\frac{n_1 - n_2}{n_1 + n_2}\right)^2.$$

Đối với thủy tinh $$n = 1{,}52$$, đối với không khí $$n = 1$$, nên chỉ có $$4{,}3\%$$ ánh sáng tới bị phản xạ. Đối với một tấm kính, phần năng lượng phản xạ sẽ lớn hơn khoảng hai lần, vì một phần ánh sáng truyền qua sẽ phản xạ từ mặt thứ hai của tấm kính rồi quay ngược trở lại. Nếu tia sáng không chiếu thẳng đứng mà chiếu xiên, chúng phản xạ tốt hơn (hình 1). Ở góc tới $$60^{\circ}$$, thủy tinh phản xạ không phải $$4{,}3\%$$ mà là $$9\%$$; ở $$80^{\circ}$$ đã là $$39\%$$. Khi góc tới tiến gần $$90^{\circ}$$ — tia sáng lướt sát — hầu như toàn bộ ánh sáng bị phản xạ (hệ số phản xạ tiến tới $$100\%$$). Ngay cả những vật rất đen như than chì, bồ hóng, vải nhung cũng bắt đầu bóng sáng nếu ta nhìn chúng dưới một góc rất nhỏ so với bề mặt.

(\*) Độ sáng được xác định bởi thông lượng ánh sáng rơi lên võng mạc mắt.

Khi ánh sáng chiếu vuông góc vào một tấm kính, phần năng lượng phản xạ vào khoảng $$8{,}6\%$$. Con số đó là ít hay nhiều? Hóa ra là ít. Tuyết mới rơi phản xạ tới $$80 - 85\%$$ ánh sáng tới, mây cũng phản xạ chừng ấy.

Thế nhưng một mảnh kính vỡ nằm trên tuyết lại rất dễ nhận ra, cũng giống như ánh lấp lánh của từng bông tuyết riêng lẻ. Điều này được giải thích không hẳn bởi khả năng phản xạ của tấm kính, mà bởi tính song song của các tia nắng Mặt Trời — độ phân kỳ của chúng chỉ vào khoảng $$31'$$ (xấp xỉ $$0{,}5^{\circ}$$, hay $$\frac{1}{100}\text{ rad}$$). Nếu mảnh kính phẳng, chùm tia phản xạ cũng phân kỳ rất yếu — ở khoảng cách $$100\text{ m}$$, kích thước của nó chỉ vào cỡ một mét (nếu mảnh kính nhỏ). Trong khi đó, mặt đất nơi mảnh kính nằm phản xạ ánh sáng đều ra mọi phía (trong góc $$180^{\circ}$$), nên mảnh kính rất dễ nổi bật trên nền xung quanh. Cũng chính vì lý do ấy mà đôi mắt mèo "phát sáng" trong bóng tối — ánh sáng chiếu vào chúng bị phản xạ lại thành một chùm gần như song song. Bạn thử lại gần mà xem — ánh sáng chói sẽ biến mất vì ưu thế của chùm tia định hướng không còn nữa. (Dĩ nhiên, việc ánh lấp lánh biến mất khi nhìn gần là chuyện rất thường thấy trong đời sống.) Nếu từng đi máy bay, có lẽ bạn đã nhận ra sông hồ lấp lánh dưới nắng hệt như một mảnh kính ở đằng xa. Trong trường hợp này, hệ số phản xạ của mặt nước là $$7\%$$ — gần bằng tấm kính, và tuy mặt hồ, mặt sông không phẳng được như tấm kính, kích thước của nó lại lớn hơn rất nhiều.

![Hình 18: Đường đi và sự phản xạ nhiều lần của tia sáng trong tấm kính](/public/kvant/1971-09/figures/scan-0021.jpg)

Thế tại sao những bông tuyết lấp lánh chỉ nhìn thấy ở khoảng cách ngắn, còn ra xa hơn thì tất cả hòa lẫn thành một màn trắng xóa? Ta đã xét lượng ánh sáng phản xạ từ mảnh kính. Tuy nhiên, bên cạnh các "tín hiệu có ích", còn có "nhiễu" — độ rọi trung bình của mặt đất hay mặt tuyết. Đặc điểm của mắt người là chúng ta chỉ phân biệt được hai vật thể nếu độ sáng của chúng chênh nhau không dưới $$5 - 10\%$$. (Tất nhiên điều này áp dụng khi độ sáng không quá nhỏ.) Vì vậy, chẳng hạn, khả năng nhìn thấy các ngôi sao phụ thuộc vào độ sáng chung của bầu trời. Bây giờ thì rõ chuyện gì xảy ra với bông tuyết rồi. Càng ra xa, độ sáng của nó càng giảm vì các tia phản xạ vẫn không hoàn toàn song song. Độ sáng của bông tuyết giảm tỷ lệ nghịch với bình phương khoảng cách. Trong khi đó, độ sáng của nền tuyết — có thể coi là bề mặt nhám — giảm tuyến tính theo khoảng cách. Cách dễ nhất để thấy điều này là nhận xét rằng ánh sáng phản xạ từ một bề mặt nhám lớn được chiếu sáng đều, ở gần nó, là sóng phẳng. Đối với người quan sát có đồng tử song song với bề mặt, độ sáng của nó không phụ thuộc vào khoảng cách. Còn nếu khoảng cách tới bề mặt bị cố định bởi chiều cao của người quan sát trong khi góc nhìn thay đổi, lượng ánh sáng lọt vào mắt giảm tỷ lệ với cosin góc nhìn. Khi độ sáng của nền và của bông tuyết bằng nhau, ta đơn giản không còn nhận ra bông tuyết nữa. Các em hãy thử ước lượng xem điều đó xảy ra ở khoảng cách nào và mùa đông này hãy kiểm chứng kết quả nhé.

![Hình 19: Góc nhìn dưới nước của cá với vùng nhìn thấy bầu trời khoảng 45 độ và vùng phản xạ toàn phần](/public/kvant/1971-09/figures/scan-0021.jpg)

Cho đến đây ta luôn giả sử tia sáng đi từ không khí tới bề mặt. Khi đó phần lớn ánh sáng đi vào bên trong vật hoặc bị vật hấp thụ. Vật chỉ lấp lánh khi ánh sáng phản xạ khác biệt về tính định hướng. Ngoại lệ là các tia "lướt sát" — lúc ấy vẻ lấp lánh là hệ quả của việc gần $$100\%$$ ánh sáng tới bị phản xạ. Tình huống tương tự cũng xảy ra khi tia sáng đi từ môi trường đặc hơn tới mặt phân cách hai môi trường. Nếu ánh sáng chiếu vuông góc, phần năng lượng phản xạ vẫn được xác định bởi công thức như trước. Với nước, điều đó có nghĩa là $$98\%$$ ánh sáng thoát ra ngoài không khí. Khi tăng góc tới $$\beta$$, cường độ tia khúc xạ giảm dần, và khi $$\sin\beta = \frac{1}{n}$$ thì tia khúc xạ biến mất. Lúc này toàn bộ ánh sáng tới bị phản xạ khỏi mặt phân cách — xảy ra hiện tượng gọi là *phản xạ toàn phần*. Đối với thủy tinh $$n = 1{,}52$$, nên các tia đi dưới góc $$\beta \ge 36^{\circ}$$ so với pháp tuyến sẽ không thoát được ra ngoài. Đối với nước $$n = 1{,}33$$, nên cá chỉ có thể nhìn thấy bầu trời qua một "ô cửa" có góc mở khoảng $$45^{\circ}$$ (hình 2). Phần còn lại của mặt nước (dưới góc nhìn của cá) sáng bóng như gương và chỉ phản chiếu đáy hồ. Mặt phân cách khi xảy ra phản xạ toàn phần là một chiếc gương lý tưởng.

Một ứng dụng thú vị nữa của hiệu ứng này là *sợi quang* (dẫn sáng). Nếu chiếu một tia sáng vào bên trong sợi thủy tinh, sau đó có thể uốn cong mềm mại những sợi ấy, thậm chí thắt nút, và tia sáng vẫn ngoan ngoãn uốn lượn theo đúng định luật phản xạ toàn phần.

![Hình 20: Phản xạ toàn phần của tia sáng từ bọt khí trong nước](/public/kvant/1971-09/figures/scan-0022.jpg)

Hãy nhúng một chiếc lá liễu bạc xuống nước. Mặt dưới của chiếc lá, phủ đầy vô số bọt khí, sẽ bắt đầu óng ánh như bạc. Còn vẻ lấp lánh của giọt sương thì chắc hẳn các em đều từng thấy. Trong cả hai trường hợp, nguyên nhân đều là phản xạ toàn phần: ở trường hợp đầu — từ mặt ngoài của bọt khí, ở trường hợp sau — từ mặt trong của giọt sương (hình 3, 4). Góc giữa tia đi vào và tia ló ra khỏi giọt nước dễ dàng xác định nếu lưu ý rằng bán kính vuông góc với mặt cầu. Góc đó là $$\varphi = 4\gamma - 2\alpha$$. Descartes là người đầu tiên thực hiện phép tính này. Khó hơn là phân tích sự phụ thuộc của góc lệch $$\varphi$$ vào tham số ngắm $$d$$.

Nếu các tia tới song song, sau khi đi qua giọt nước chúng bắt đầu phân kỳ. Tuy nhiên, tồn tại một góc lệch cực tiểu gần bằng $$42^{\circ}$$. Gần hướng này, các tia khúc xạ tụ lại dày đặc hơn, tức là phần lớn ánh sáng khúc xạ đi đúng theo hướng ấy. Giọt sương được quan sát dưới góc này sẽ lấp lánh đặc biệt rực rỡ. Cũng chính dưới góc này so với tia nắng Mặt Trời ta nhìn thấy cầu vồng.

![Hình 21: Đường đi của tia sáng bên trong giọt nước](/public/kvant/1971-09/figures/scan-0022.jpg)

Dù nguồn sáng rực rỡ (Mặt Trời, bầu trời sáng) nằm ở đâu, bạn vẫn luôn có thể thấy trong giọt sương một tia lấp lánh — ảnh của nó (hình 5). Các tia phản xạ từ bề mặt giọt nước có thể lọt vào mắt ngay cả khi góc $$\alpha$$ gần bằng $$180^{\circ}$$. Theo nghĩa đó, trong một giọt nước thực sự phản chiếu cả thế giới.

![Hình 22: Sự phản xạ ánh sáng từ bề mặt ngoài của giọt nước](/public/kvant/1971-09/figures/scan-0023.jpg)

Nói tới ánh lấp lánh thì không thể không nhắc đến đá quý. Thông thường chiết suất của chất rắn vào khoảng $$1{,}5 - 1{,}6$$. Kim cương sở hữu những tính chất đặc biệt. Từ rất lâu trước khi nhân loại hiểu được giá trị to lớn của nó với tư cách vật liệu tự nhiên cứng nhất, người ta đã tìm kiếm, khai thác và ca tụng kim cương. Chiết suất của kim cương bằng $$2{,}42$$. Dễ dàng tính được hệ số phản xạ của nó khi ấy là $$17\%$$ — gần gấp bốn lần thủy tinh. Nhưng kim cương nổi tiếng không phải nhờ phản xạ từ mặt ngoài mà nhờ phản xạ từ "mặt trong" (cũng giống như trong giọt nước). Nếu nhớ rằng có những tinh thể không có khuyết tật bên trong — kim cương "nước tinh khiết" — thì sự so sánh với giọt sương càng dễ hiểu hơn. Nhưng chỉ có viên kim cương đã qua chế tác, cắt giác (brilliant) mới thực sự mê hoặc con người. Góc phản xạ toàn phần của kim cương ($$24^{\circ}24'$$) cho phép tạo nên kiểu cắt giác thay thế mặt cầu của giọt nước, tập trung các tia ló ra gần những hướng xác định (hình 6, 7). Hiệu ứng này càng mạnh hơn vì chiết suất phụ thuộc vào bước sóng ánh sáng. Do đó điều kiện phản xạ toàn phần đối với các tia màu khác nhau là khác nhau. Tùy vào góc nhìn, viên kim cương cắt giác thay đổi cả độ sáng lẫn sắc màu của tia sáng. Chẳng phải vô cớ mà một trong số chúng mang tên "Koh-i-Noor", nghĩa là "ngọn núi ánh sáng". Tìm cách cắt giác kim cương tốt nhất là một bài toán nghiêm túc. Kiểu cắt đầu tiên xuất hiện từ tận năm 1454, và những nỗ lực cải tiến vẫn tiếp diễn cho tới tận ngày nay. Nhưng người đeo và nhìn thấy kim cương trang sức không nhiều lắm. Phổ biến hơn nhiều là kim cương công nghiệp. Trong dụng cụ (chiếm tới $$80\%$$ lượng kim cương khai thác), nó được dùng dưới dạng bụi kim cương hoặc bột đánh bóng. Và khi nhắc tới vẻ lấp lánh trong lĩnh vực này, người ta nói tới độ bóng của các bề mặt gia công không cần mài và đánh bóng bổ sung.

![Hình 23: Giác cắt kim cương nhìn ngang và giác cắt mặt đáy của viên kim cương](/public/kvant/1971-09/figures/scan-0023.jpg)

Vẻ lấp lánh của vàng đã trở thành một khái niệm quen thuộc. Mọi kim loại đều lấp lánh; người ta còn gọi đó là "ánh kim". Tính chất này thể hiện đầy đủ khi bề mặt kim loại nhẵn. Khi ánh sáng chiếu vuông góc, lớp bạc phản xạ $$85 - 95\%$$ ánh sáng tới, lớp niken — $$55 - 65\%$$, thép — $$50 - 55\%$$. Đặc tính này của kim loại gắn chặt với một đặc điểm khác của chúng — độ dẫn điện cao. Để hiểu tường tận nguyên nhân, cần phải "chui vào" bên trong kim loại. Xét kỹ các hiện tượng xảy ra sẽ đòi hỏi một bài báo riêng. Ta chỉ lưu ý rằng đặc tính của kim loại bắt nguồn từ liên kết yếu giữa một phần electron với nguyên tử, tạo nên một "khí" electron tự do rất linh động. Vì thế chuyển động của electron trong trường sóng điện từ ở kim loại khác hẳn so với ở điện môi, nơi mỗi electron "biết rõ" nguyên tử của mình. Các electron tự do dễ dàng hấp thụ và bức xạ ngược lại phần lớn ánh sáng chiếu tới bề mặt kim loại. Chính vì vậy kim loại phản xạ tốt sóng vô tuyến và cả ánh sáng nhìn thấy. Thông thường, khi ấy sóng điện từ đi vào trong kim loại bị hấp thụ rất mạnh. Điều thú vị là đôi khi ta thấy bức tranh ngược lại: những chất hấp thụ mạnh ánh sáng ở một vùng phổ nhất định cũng mang ánh kim (chẳng hạn, mực tím khô).

![Hình 24: Đường đi của một số tia sáng bên trong viên kim cương cắt giác](/public/kvant/1971-09/figures/scan-0024.jpg)

Kim loại bị ôxi hóa kém lấp lánh hơn nhiều, vì vậy có thể dự đoán chúng dẫn điện kém hơn kim loại sạch.

Dĩ nhiên, những thứ lấp lánh thường rất đẹp, nhưng đôi khi người ta lại phải *chống lại* ánh lấp lánh. Nếu thấu kính của ống nhòm hay máy ảnh bị lóa sáng, điều đó có nghĩa là ít ánh sáng lọt tới mắt hoặc phim ảnh hơn vì một phần bị phản xạ mất. Người ta khử ánh phản xạ bằng cách phủ lên bề mặt thấu kính một lớp màng rất mỏng và trong suốt. Bề dày và chiết suất của lớp màng được chọn sao cho các tia phản xạ từ hai mặt màng (hình 8) lệch pha nhau $$180^{\circ}$$ và giao thoa triệt tiêu lẫn nhau. Điều này không thể đạt được cho toàn bộ vùng ánh sáng nhìn thấy, nhưng có thể đạt được cho bước sóng mà phim ảnh hoặc mắt người nhạy cảm nhất.

Chúng ta chưa xét tới một hiện tượng thú vị là *ánh lấp lánh hạnh phúc* trong đôi mắt — nhưng có lẽ điều đó không thể mô tả chỉ bằng các định luật vật lý, và chắc ta cũng chẳng cần cố làm như vậy.

![Hình 25: Giao thoa trên màng mỏng khử phản xạ với hiệu quang lộ ABC bằng số lẻ lần nửa bước sóng](/public/kvant/1971-09/figures/scan-0024.jpg)

**Bài tập**

1. Độ sáng của Mặt Trăng thay đổi thế nào đối với một nhà du hành vũ trụ đang bay tới gần nó?
2. Sóng phản xạ hoàn toàn biến mất nếu cường độ các tia $$1$$ và $$2$$ (hình 8) bằng nhau. Hãy chứng minh rằng để được như vậy thì

$$n_{\text{màng}} = \sqrt{n}.$$

3. Có thể giảm sự phản xạ ánh sáng bằng cách làm mượt bước chuyển từ $$n = 1$$ sang $$n > 1$$. Hãy so sánh lượng ánh sáng phản xạ từ mặt phân cách không khí – thủy tinh và từ tấm thủy tinh có phủ một lớp nước (bỏ qua sự hấp thụ trong nước).
4. Có thể tăng lượng ánh sáng phản xạ bằng cách phủ một lớp màng trong suốt lên kính hay không (và bằng cách nào)?
5. Trên một số loại vải, khi nhìn dưới những góc nhất định sẽ thấy ánh bóng. Hãy giải thích hiệu ứng này.

## Liệu máy có thể dịch được không? {#bai-8}

*V. V. Raskin · Ngôn ngữ học toán học · Trang 25–30*

### Tháp Babel và hậu quả của nó

Hãy bắt đầu bằng những điều hiển nhiên. Con người sống trong xã hội. Mà trong xã hội thì cần phải giao tiếp với đồng loại. Giao tiếp bằng cách nào? Thế ngôn ngữ sinh ra để làm gì? Và từ thuở xa xưa đến nay, con người chỉ biết nói và nói. Vậy là mọi chuyện đều ổn. Có nhu cầu giao tiếp — cứ nói chuyện thôi. Nhưng lại có một rắc rối: con người chỉ có thể trò chuyện với nhau nếu nói cùng một thứ tiếng. Thế mà trên đời lại có vô số ngôn ngữ. Và nếu bạn nói một thứ tiếng khác khiến người xung quanh không hiểu, người ta sẽ gọi bạn là "người Đức" (*nemets*), bắt nguồn từ chữ *nemoy* ("người câm"), cứ như thể bạn chẳng biết nói vậy.

Tại sao lại xảy ra chuyện đó? Vô số ngôn ngữ từ đâu mà có? Những nỗ lực giải thích đã xuất hiện ngay trong các thần thoại cổ xưa nhất. Theo truyền thuyết Kinh Thánh, Chúa đã tước đi sự thấu hiểu lẫn nhau của con người (Ngài thừa biết sự thấu hiểu quan trọng thế nào đối với hoạt động chung!) và bắt họ nói những thứ tiếng khác nhau để không thể xây xong tháp Babel — ngọn tháp vươn tới trời, biểu tượng cho sự kiêu hãnh của loài người. Nhưng truyền thuyết này rõ ràng không tính đến (và không thể tính đến) những thành tựu của ngôn ngữ học so sánh. Khoảng một thế kỷ rưỡi trước, người ta đã chứng minh rằng nhiều ngôn ngữ có quan hệ họ hàng với nhau và bắt nguồn từ một cội nguồn chung.

Sự đa ngôn ngữ là kết quả của một quá trình tự nhiên. Nhưng điều đó chẳng làm mọi chuyện dễ chịu hơn. Nhu cầu trò chuyện với người ngoại bang xuất hiện từ rất sớm. Để dàn xếp các xung đột biên giới, để buôn bán, và cả trong chiến tranh, người ta đều cần đến một người làm nghề thực sự cổ xưa bậc nhất — thông dịch viên, phiên dịch viên.

Việc dịch từ ngôn ngữ này sang ngôn ngữ khác tốn kém vô cùng đối với nhân loại. Bạn thử nghĩ xem: nếu trên thế giới chỉ có $$100$$ ngôn ngữ thôi, thì để dịch từ mỗi ngôn ngữ sang bất kỳ ngôn ngữ nào khác (và ngược lại) sẽ cần tới

$$\frac{100 \times 99}{2} = 4950$$

phiên dịch viên. Mà thực tế số ngôn ngữ còn lớn hơn nhiều, vả lại không phải cặp ngôn ngữ nào cũng chỉ cần một phiên dịch viên là đủ. Chẳng có gì lạ khi cùng với sự xuất hiện của kỹ thuật tính toán điện tử hùng mạnh, đã lóe lên niềm hy vọng trút bớt gánh nặng dịch thuật lên vai cỗ máy.

### Khởi đầu câu chuyện kỳ lạ này

Ý tưởng dịch tự động (dịch máy) đã chinh phục quần chúng (dĩ nhiên là quần chúng các nhà khoa học) vào thời kỳ hậu chiến, ngay buổi bình minh của điều khiển học và những năm đầu kỷ nguyên điện tử.

Năm 1946. Giữa hai nhà khoa học Mỹ W. Weaver và A. D. Booth nổ ra một cuộc tranh luận về giới hạn ứng dụng của máy tính số tự động. Người thứ nhất cho rằng có thể tìm ra các "phần tử cơ bản của ngôn ngữ" nhờ các thiết bị giải mã được chế tạo trong chiến tranh để phá mật mã đối phương, và dựa trên các "phần tử" đó mà xây dựng hệ dịch máy. Người thứ hai thận trọng hơn: ông nói đến khả năng về nguyên tắc chỉ giới hạn ở dịch từng từ, mà cũng chỉ với một bộ từ điển rất nhỏ — vì dung lượng bộ nhớ máy lúc ấy còn hết sức khiêm tốn. (Năm sau đó, Booth cùng đồng nghiệp Britten đã xây dựng một chương trình dịch như vậy.) Nhưng Weaver vẫn tràn đầy lạc quan. Ông bắt đầu trao đổi thư từ với "cha đẻ của điều khiển học" Norbert Wiener. Wiener tỏ ra thận trọng trước ý tưởng của Weaver và chỉ ra những khó khăn to lớn đang chờ đón các nhà nghiên cứu. Weaver không nản lòng. Phương châm của ông là: "Một câu trong ngôn ngữ này đơn giản chỉ là một câu đã mã hóa của ngôn ngữ khác." Phải dạy cho máy biết giải mã. Tuy nhiên, Weaver đã không để ý tới một thực tế cực kỳ quan trọng: nhờ các phép toán giải mã hình thức dễ thực hiện trên máy, ta chỉ có thể quay về văn bản gốc bằng ngôn ngữ nguyên thủy. Nhưng hiểu văn bản bằng ngôn ngữ đó thì máy không thể làm được: muốn hiểu thì phải *biết* ngôn ngữ ấy. Trong Thế chiến thứ nhất, các nhà giải mã đã loay hoay mãi với một mật mã bí mật mà không tiến triển gì, cho tới khi có người đoán ra rằng văn bản bị mã hóa được viết bằng tiếng Nhật. Bản thân mật mã đã bị phát hiện ngay từ đầu, nhưng chỉ khi biết nó viết bằng ngôn ngữ nào và dựa vào sự am hiểu ngôn ngữ đó người ta mới hiểu được nội dung bức điện.

Trong Thế chiến thứ hai, các nhà giải mã Đức — những người bẻ khóa ngoạn mục mọi mật mã tối mật của lính điện đài Mỹ — đã chịu thua trước một loại "mật mã" hóa ra đơn giản chỉ là văn bản thường viết bằng một ngôn ngữ thổ dân da đỏ mà họ không hề biết. Như vậy, trong tay các nhà khoa học vẫn chưa có bất kỳ bằng chứng nào cho thấy ngôn ngữ tự nhiên của con người có thể "giải mã" được.

Dưới đây là một bài toán cho biết sẵn văn bản mã hóa viết bằng ngôn ngữ nào, và trong trường hợp này việc giải mã trở nên hoàn toàn không khó.

**Bài toán 1.** *(Ba phiên bản: Anh – Nga, Đức – Nga và Pháp – Nga.)*

Bên trái là các từ tiếng nước ngoài đã được mã hóa, bên phải (đối diện) là nghĩa tiếng Nga (đôi khi một từ có vài nghĩa dịch, nhưng không nhất thiết liệt kê hết). Các chữ cái Latinh được mã hóa (song ánh) bằng các chữ số Ả Rập, các chữ cái Nga — bằng chữ số La Mã. Các chữ cái trong cùng một từ cách nhau bởi dấu phẩy; các từ trong đề bài cách nhau bởi dấu chấm phẩy; các câu trong đề bài cách nhau bởi dấu chấm. Dấu phụ và dấu nháy đơn không được xét, nhưng "и" và "й" được coi là hai chữ cái khác nhau.

*English – Russian*

| Từ mã hóa (tiếng Anh) | Nghĩa mã hóa (tiếng Nga) | Từ mã hóa (tiếng Anh) | Nghĩa mã hóa (tiếng Nga) |
| :- | :- | :- | :- |
| 1 | I | 8, 4 | X |
| 2, 3, 4, 5, 6, 7 | II, III, IV, V | 11, 3, 12 | IV, XI hoặc XII, XI |
| 8, 9, 10 | V hoặc III | 9, 3 | XIII, IX, IV |
| 2, 11 | II, VII, VIII hoặc II, VII, I hoặc II, VII, IX | 4, 7, 6, 6 | XIV, IX, XV, IX, XII, V, I |
| 5, 6, 7 | IX, IX | 14, 7, 1, 6, 9, 10, 13 | XIV, XV, X, XVI, V, I |

*Hãy dịch sang tiếng Anh:*

I, XII; II, VII, XV, IX. IV, X, IV; VI; IV, III, II.
XII, IX, XV, XIII, VII.
II, IX, XIII, I; XVI, VII, XII, X, IV; IV, VII, II.
XII, VII, IV; II, VII, VIII; XIV, VII, II.

*Deutsch – Russisch*

| Từ mã hóa (tiếng Đức) | Nghĩa mã hóa (tiếng Nga) | Từ mã hóa (tiếng Đức) | Nghĩa mã hóa (tiếng Nga) |
| :- | :- | :- | :- |
| 1, 2, 3 | I | 1, 2, 10 | VII, VIII, IV |
| 4, 5, 6 | II | 11, 4, 12 | VIII, IX |
| 2, 7, 8 | III | 11, 5, 6, 13, 10 | X, XI, XII, V, VI, XIII |
| 9, 2, 7, 8 | I, IV, XIV, III | | |

*Hãy dịch sang tiếng Đức:*

VII, VI, XI, IV
I, VI; VII, VIII, VI, XIII
V, VI, XI, VI, X
IV, V, VI; X, VI, VII
VI, VIII; VII, VI, XIII; X, XI, XII, V

*Français – Russe*

| Từ mã hóa (tiếng Pháp) | Nghĩa mã hóa (tiếng Nga) | Từ mã hóa (tiếng Pháp) | Nghĩa mã hóa (tiếng Nga) |
| :- | :- | :- | :- |
| 1, 2 | I | 3, 8, 5 | II, III, IV hoặc II, IV, III, I, hoặc I |
| 3, 2 | II, III, IV hoặc II, IV, III, I | 10, 11, 6 | III, XIV |
| 4, 5 | V, II, IV, VI | 11, 9 | XII, XV, V, III |
| 4, 5, 3, 2, 6 | VII, VI, VIII, V, IX, X | 2, 7 | V hoặc XIV |
| 7, 8, 9 | IX, XI, XII, XIII hoặc IX, XI, XII, IV | | |

*Hãy dịch sang tiếng Pháp:*

XII, XV, V, III; XV, IV, III, X, I; IX, IV, VIII, I; VII, VI, VIII, VII, VI.

Năm tháng trôi qua. Số lượng nhà nghiên cứu dịch máy ngày càng tăng, số công trình cũng nhiều thêm.

Trong các năm 1954–1956 đã diễn ra những sự kiện hết sức quan trọng. Ở Mỹ, người ta tiến hành một cuộc trình diễn công khai về dịch máy bằng máy tính điện tử. Ở Liên Xô đã diễn ra hai thử nghiệm: tại Viện Cơ học Chính xác và Kỹ thuật Tính toán, người ta dịch văn bản khoa học – kỹ thuật tiếng Anh sang tiếng Nga, còn tại Viện Toán học Steklov — dịch văn bản toán học tiếng Pháp. Các thử nghiệm đều thành công. Thế có phải đã đến lúc ăn mừng chiến thắng chưa? Không. Chẳng bao lâu người ta nhận ra rằng, trái lại, vẫn còn quá sớm để tính tới chuyện đó.

### Đi bằng máy được bao xa, hay câu chuyện về việc thành công chớp nhoáng có thể hóa thành thất bại kéo dài

Cỗ máy biết làm gì? Nó biết thực hiện những phép toán cơ học đơn giản: so sánh nội dung của hai ô nhớ, cộng, trừ, nhân, v.v. Và đối với nó, đang thực hiện chương trình dịch thuật hay tính quỹ đạo vệ tinh thì cũng thế cả thôi. Nhưng máy có thể làm rất nhiều phép toán như vậy, và bằng cách phối hợp chúng theo đủ mọi kiểu, lập trình viên có thể bắt máy thực hiện những thao tác xác định, có mục đích.

Máy cần thực hiện những thao tác nào để dịch một văn bản từ ngôn ngữ này sang ngôn ngữ khác? Trước hết, nó phải "đọc" văn bản. Việc này không quá khó. Văn bản được nhập dưới dạng mã hóa vào các ô nhớ của máy, mà việc nhìn vào bộ nhớ của chính mình thì máy làm rất tốt. Tiếp theo, máy phải *nhận diện* các từ. Cách làm là: từng từ một (từ dấu cách này tới dấu cách tiếp theo) được đem so sánh với bộ từ điển lưu trong bộ nhớ máy. Máy phải xác định mỗi từ đang ở dạng nào (*phân tích hình thái học*), để rồi hiểu được các từ trong câu có quan hệ với nhau ra sao (*phân tích cú pháp*). Còn sau đó? Sau đó là dịch. Thực ra, người phiên dịch thực hiện toàn bộ các bước mô tả ở trên trong nháy mắt và hoàn toàn vô thức, và chính quá trình dịch thực sự bắt đầu từ thời điểm này. Cần tìm các từ tương đương trong ngôn ngữ đích (ngôn ngữ dịch sang) ứng với các từ của ngôn ngữ nguồn (ngôn ngữ cần dịch). Rồi đặt những từ đó vào dạng thích hợp, tức là sắp xếp chúng theo quy luật của cấu trúc hình thái và cú pháp của ngôn ngữ đích. Đến đây thì bước nào cũng gặp khó khăn. Chúng ta phải lần lượt gỡ rối chúng.

Những người nhiệt thành với dịch máy buổi đầu tính rằng có thể chỉ cần dịch từng từ (có chăng là thêm vài ngoại lệ nhỏ). Lấy câu tiếng Anh:

*I know his daughter.*

Bản dịch sát từng chữ của câu này tỏ ra đúng:

*Я знаю его дочь.* (*Tôi biết con gái anh ấy.*)

Thật ra, động từ tiếng Anh *know* chia khác với động từ tiếng Nga *знать* (*biết*): ở thì hiện tại, chỉ ở ngôi thứ ba số ít nó mới có đuôi *-s*, còn ở mọi ngôi khác đều có chung dạng *know*. Làm sao máy hiểu được rằng trong câu tiếng Nga, ứng với động từ đó phải là dạng *знаю* chứ không phải *знаешь* hay *знаете*? Chỉ dựa vào mục từ điển của *know* thì không thể rút ra điều đó, dù có ghi vào đó một dạng *знать* hay toàn bộ các dạng có thể: *знать, знаю, знаете, знаем, знают* và cuối cùng *знай(те)*. Tuy nhiên, gợi ý nằm ở từ tiếng Anh *I* — chỉ thẳng tới ngôi thứ nhất số ít. Vậy cần nạp vào máy một quy tắc: để dịch động từ *know* (cũng như các động từ tiếng Anh khác ở thì hiện tại) sang đúng dạng động từ tiếng Nga, máy phải xét chủ ngữ — tức là dịch từng từ tách rời chỉ bằng từ điển đối ứng liên ngôn ngữ là *không đủ* để dịch đúng. Còn nếu trong câu tiếng Anh có mạo từ mà tiếng Nga không có thì sao? Ghi gì trong mục từ điển của mạo từ? Vả lại nói chung nên ghi gì vào từ điển? Trong tiếng Nga, từ có thể xuất hiện dưới nhiều dạng khác nhau: danh từ biến cách, động từ chia ngôi. Chẳng lẽ ghi tất cả các dạng có thể của từ tiếng Nga bên cạnh từ tiếng Anh tương ứng? Nhưng như vậy sẽ làm phình to bộ từ điển, trong khi ta phải tiết kiệm bộ nhớ máy. Và quan trọng nhất là làm sao đoán được cần dùng dạng nào? Bởi trong tiếng Anh các từ cũng có dạng riêng — chọn dạng nào để ghi vào từ điển?

Câu trả lời cho những vấn đề này đã được tìm thấy khá nhanh. Cần tạo hai bộ từ điển riêng biệt: từ điển gốc từ và từ điển đuôi từ. Khi ấy, chẳng hạn với động từ tiếng Latinh *amat*, máy sẽ nhận diện như sau: đầu tiên nó tìm trong từ điển gốc từ xem gốc nào dài nhất chứa trong từ này — gốc *amat* nó không tìm thấy, *ama* cũng không, nhưng gốc *am* thì có, ứng với khái niệm *yêu*; máy ghi nhớ điều đó và vạch ranh giới: *am/at*; *at* là đuôi từ, cần tìm trong từ điển đuôi từ; nó ứng với ngôi thứ ba số ít. Vậy dịch là: gốc *люб*, đuôi *ит* — *любит* (*yêu*). Đúng rồi! Nhưng đó là do chúng ta gặp may: các đuôi tiếng Latinh ít nhiều tương ứng với tiếng Nga. Thế nhưng ngay cả với đuôi Latinh cũng không phải lúc nào cũng suôn sẻ. Trong tiếng Latinh có câu ngắn nhất thế giới, chỉ gồm đúng một chữ cái. Đó là *I* — *Hãy đi!* Ngoài ra, *i* còn có thể biểu thị thêm $$8$$ đuôi khác nhau nữa. Làm sao đoán được trong văn bản đang dùng nghĩa nào? Lại phải nhờ tới ngữ cảnh. Mà chìa khóa giải mã có thể không nằm ở từ bên cạnh, mà cách đó một từ, hai từ. Làm sao biết được là ở từ nào? Nhà ngôn ngữ học phải lường trước mọi thứ và trang bị cho máy quy tắc cho bất kỳ tình huống nào.

Cú pháp còn là một "hạt dẻ cứng" hơn nữa. Các em có thể tự mình kiểm chứng điều này.

**Bài toán 2.** Hãy xác lập các mối quan hệ ngữ pháp giữa các từ trong câu tiếng Nga:

*Раскапывайте погребенных в земле слепых исполинов.* *(Hãy đào bới những người khổng lồ mù bị chôn vùi dưới đất. — Bài toán của A. E. Kibrik.)*

*(Lời giải nào chỉ ra được ít nhất 9 cách hiểu được xem là tốt — tổng cộng có khoảng 20 cách.)*

Câu này được chọn có chủ đích. Nhưng trong ngôn ngữ có rất nhiều câu mà việc phân tích cú pháp có thể thực hiện không chỉ theo một cách duy nhất. Và điều đó làm thay đổi cả nghĩa của câu. Lấy câu: *"Мать любит дочь."* (*Mẹ yêu con gái* / *Con gái yêu mẹ*). Ai yêu ai (nói cách khác, đâu là chủ ngữ, đâu là tân ngữ)? Khi một câu như thế rơi vào máy, ngay cả khi máy xác định đúng dạng của mọi từ, nó vẫn lâm vào cảnh bối rối lớn: để xác định đúng cấu trúc cú pháp, phải vượt ra khỏi phạm vi câu này, tìm tới ngữ cảnh rộng hơn để hiểu người ta đang nói về chuyện gì.

Phải làm thế nào bây giờ?

Có lẽ một bạn đọc nhút nhát sẽ rụt rè đề xuất: thay vì từng từ riêng lẻ, ta ghi vào từ điển và dịch luôn cả cụm từ! Vì đằng nào ta cũng phải tìm tới ngữ cảnh mà. Vậy dịch cả cụm từ biết đâu sẽ dễ hơn? Được thôi! Hãy thử xem. Giả sử trong ngôn ngữ có $$1000$$ từ (mà thực tế còn có bao nhiêu từ nữa chứ!). Trong cụm *"что бы то ни было"* (*dù thế nào đi nữa*) có năm từ. Hãy thử ghi vào từ điển mọi cụm gồm năm từ (không lặp từ). Số lượng có thể về mặt lý thuyết của chúng là

$$N = 1000 \times 999 \times 998 \times 997 \times 996 \approx 10^{15}.$$

Tất nhiên, số cụm từ có nghĩa ít hơn rất nhiều, nhưng dù sao số lượng của chúng vẫn vượt quá dung lượng bộ nhớ của cỗ máy nhớ tốt nhất hiện nay. Ngoài ra, máy sẽ phải mất rất nhiều thời gian để dò tìm từng cụm từ trong một bộ từ điển khổng lồ như vậy.

Suốt nhiều năm, các nhà ngôn ngữ học đã tìm lối thoát khỏi tình thế khó khăn này. Họ nghĩ ra những thuật toán mới rất tinh vi, những mô hình ngôn ngữ thông minh, những phương pháp mô tả sáng tạo. Họ tính toán cách đơn giản hóa quy trình xử lý, cách nâng cao chất lượng dịch. Họ gặp gỡ, thảo luận, tranh cãi. Nhưng khoan đã — bạn đọc chợt sực nhớ — nếu sự việc phức tạp đến thế, tại sao những thử nghiệm đầu tiên lại thành công đến vậy?

Bí mật rất đơn giản. Những thử nghiệm ấy được tiến hành trên một ngữ liệu rất nhỏ. Và rõ ràng, với một văn bản nhỏ và hoàn toàn xác định, rất dễ lường trước mọi ngoại lệ và phương án, chuẩn bị sẵn các quy tắc cần thiết cho mọi trường hợp xuất hiện trong văn bản đó. Và văn bản được dịch trôi chảy. Các em có thể tự mình kiểm chứng điều này qua bài toán sau đây.

**Bài toán 3.** Các dãy chữ số Ả Rập được chuyển đổi thành dãy chữ số La Mã nhờ một hệ quy tắc. Ở mỗi bước, ta áp dụng một quy tắc thay thế một chữ số Ả Rập bằng một chữ số La Mã. Người ta sử dụng bốn loại quy tắc sau:

- Quy tắc phi ngữ cảnh: chẳng hạn $$2 \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$).
- Quy tắc đơn ngữ cảnh đơn:
  a) $$2(3) \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$ nếu ngay sau $$2$$ là $$3$$);
  b) $$(3)2 \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$ nếu ngay trước $$2$$ là $$3$$).
- Quy tắc đơn ngữ cảnh kép:
  a) $$2(3, 4) \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$ nếu ngay sau $$2$$ lần lượt là $$3$$ và $$4$$);
  b) $$(3, 4)2 \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$ nếu ngay trước $$2$$ lần lượt là $$3$$ và $$4$$).
- Quy tắc song ngữ cảnh: $$(3)2(4) \to \text{III}$$ (thay $$2$$ bằng $$\text{III}$$ nếu ngay trước $$2$$ là $$3$$ và ngay sau là $$4$$).

Đối với mỗi dãy chữ số Ả Rập, các quy tắc được áp dụng theo thứ tự ưu tiên sau: trước hết là mọi quy tắc song ngữ cảnh, tiếp theo là quy tắc đơn ngữ cảnh kép, tiếp theo là đơn ngữ cảnh đơn, và cuối cùng là phi ngữ cảnh. Mọi tập hợp các quy tắc thuộc những loại trên được gọi là một *chương trình*. Trong một chương trình không nhất thiết phải có mặt đủ cả bốn loại quy tắc.

Ta đánh số bằng chữ số Ả Rập từ $$1$$ đến $$6$$ cho các từ tiếng Anh (tiếng Pháp, tiếng Đức) sau đây:

- *lake, a, this, what, beautiful, is;*
- *champ, un, ce, que, vert, sera;*
- *Feld, das, was, grün, grüne, ist.*

*Yêu cầu 1.* Lập danh sách tất cả các câu có thể tạo thành từ các từ đã cho.
*Yêu cầu 2.* Lập danh sách tối thiểu các từ tiếng Nga cần thiết để dịch các câu ở Yêu cầu 1 sang tiếng Nga, và đánh số chúng bằng chữ số La Mã.
*Yêu cầu 3.* Xây dựng chương trình chuyển đổi các dãy chữ số sao cho mỗi dãy chữ số Ả Rập tương ứng với một câu tiếng nước ngoài II bất kỳ ở Yêu cầu 1 được chuyển thành dãy chữ số La Mã tương ứng với câu tiếng Nga là bản dịch đúng của câu II.

Nếu bài toán này được giải đúng, thì điều đó cũng có nghĩa là đã thực hiện thành công việc dịch máy toàn bộ các câu ở Yêu cầu 1 sang tiếng Nga: việc còn lại chỉ là ghi các từ đã đánh số vào các ô nhớ tương ứng của máy và nạp chương trình từ Yêu cầu 3 vào máy. Nhưng thế vẫn chưa đủ. Cần phải nghĩ ra những quy tắc, xây dựng một chương trình xử lý và lập một bộ từ điển sao cho máy có thể dịch được *bất kỳ* văn bản nào. Và chính tại đây mới bộc lộ tất cả những khó khăn mà chúng ta mới chỉ kịp kể về một phần rất nhỏ — và thậm chí còn chưa phải phần "khó nhất".

## Mục bài tập của «Kvant» — Bài toán М101–М105 và Ф113–Ф117 {#bai-9}

*Nhiều tác giả · Задачник «Кванта» · Trang 31–32*

**CÁC BÀI TOÁN**

Lời giải các bài toán trong mục «Mục bài tập của Kvant» có thể gửi về chậm nhất một tháng rưỡi sau khi số tạp chí tương ứng được phát hành. Lời giải mỗi bài phải được viết trên tờ (hoặc các tờ) giấy riêng; ở cuối mỗi lời giải cần ghi rõ: họ, tên và tên đệm; mã bưu chính sáu chữ số; lớp và trường bạn đang theo học.

**М101.** Một con vi-rút xâm nhập vào một quần thể gồm $$n$$ vi khuẩn. Ở phút thứ nhất, nó tiêu diệt một vi khuẩn, sau đó phân chia thành hai vi-rút mới, và đồng thời mỗi vi khuẩn còn lại cũng phân chia thành hai vi khuẩn mới. Ở phút tiếp theo, hai vi-rút mới xuất hiện tiêu diệt hai vi khuẩn, sau đó cả hai vi-rút và tất cả các vi khuẩn còn lại lại phân chia, và cứ thế tiếp tục. Quần thể này sẽ tồn tại vô hạn hay cuối cùng sẽ bị tiêu diệt hết?

*R. M. Kovtun*

**М102.** Một tập hợp trên mặt phẳng gồm hữu hạn điểm có tính chất sau: với hai điểm $$A$$ và $$B$$ bất kỳ của tập hợp, tồn tại một điểm $$C$$ thuộc tập hợp sao cho tam giác $$ABC$$ là tam giác đều. Tập hợp đó có thể chứa bao nhiêu điểm?

*V. Gurari*

**М103.** Hãy biện luận xem hệ phương trình
$$\begin{cases} x^2 + y^2 + xy = a, \\ x^2 - y^2 = b, \end{cases}$$
có bao nhiêu nghiệm, trong đó $$a$$ và $$b$$ là các số thực nào đó.

*E. A. Yasinovyi*

**М104.** Bên trong tam giác $$ABC$$ có hai điểm $$P$$ và $$Q$$ sao cho các đoạn thẳng $$AP$$ và $$AQ$$ tạo với đường phân giác của góc $$A$$ những góc bằng nhau, còn các đoạn thẳng $$BP$$ và $$BQ$$ tạo với đường phân giác của góc $$B$$ những góc bằng nhau. Chứng minh rằng các đoạn thẳng $$CP$$ và $$CQ$$ tạo với đường phân giác của góc $$C$$ những góc bằng nhau (Hình 1).

*V. N. Berezin*

![Hình 1: Tam giác ABC với hai điểm P và Q bên trong cùng các cặp đoạn thẳng đẳng giác đối với các phân giác góc A, B, C](/public/kvant/1971-09/figures/scan-0031.jpg)

**М105.** Tổng các chữ số của một số sau khi nhân với 8 có thể giảm đi: $$75 \cdot 8 = 300$$ — tổng các chữ số trước đó là $$7 + 5 = 12$$, còn sau đó là 3. Tuy nhiên, nó không thể giảm quá 8 lần.

Hãy chứng minh rằng $$\frac{S(8M)}{S(N)} \ge \frac{1}{8}$$ (trong đó $$M$$ — thực chất là $$N$$ trong đề bài — là số tự nhiên, còn $$S(A)$$ là tổng các chữ số của số $$A$$ trong hệ thập phân). Với những số tự nhiên $$k$$ nào khác thì tồn tại số dương $$c_k$$ sao cho
$$\frac{S(kN)}{S(N)} \ge c_k$$
với mọi số tự nhiên $$N$$? Hãy tìm giá trị $$c_k$$ thích hợp lớn nhất.

*I. N. Bernstein*

**Ф113.** Một bình chứa nước đến một nửa, trong nước có một cục nước đá đang nổi. Người ta đổ dầu hỏa lên trên lớp nước đá sao cho mực trên cùng của dầu hỏa nằm ở độ cao $$h$$ tính từ đáy bình. Độ cao này sẽ thay đổi như thế nào khi cục nước đá tan hết?

*Olympic Vật lý thành phố Leningrad, 1971*

**Ф114.** Hai quả cầu nhỏ có khối lượng $$m_1$$ và $$m_2$$ có thể dao động trên các lò xo có cùng độ cứng dọc theo một thanh ngang gắn cố định vào một khối gỗ khối lượng $$M$$ (Hình 2). Khối gỗ nằm trên mặt phẳng nằm ngang. Ban đầu, hai quả cầu được kéo lại gần nhau bằng một sợi chỉ mảnh có lực căng bằng $$T$$. Người ta đốt đứt sợi chỉ. Với hệ số ma sát tối thiểu nào giữa khối gỗ và mặt phẳng thì khối gỗ sẽ không bị xê dịch?

*G. L. Kotkin*

![Hình 2: Hai quả cầu khối lượng m1 và m2 gắn trên các lò xo dọc theo thanh ngang trên khối gỗ M](/public/kvant/1971-09/figures/scan-0032.jpg)

**Ф115.** Một «hộp đen» — hộp chứa một mạch điện không rõ bên trong — có hai đầu ra. Người ta mắc nối tiếp với hộp một điện trở $$R = 4\ \text{ôm}$$ rồi nối mạch này vào một nguồn điện có suất điện động $$E_1 = 5\ \text{V}$$ (Hình 3). Khi đó cường độ dòng điện chạy trong mạch là $$I_1 = 1\ \text{A}$$. Nếu nối mạch này vào nguồn điện có suất điện động $$E_2 = 20\ \text{V}$$ thì dòng điện chạy qua nó là $$I_2 = 2\ \text{A}$$. Hỏi bên trong «hộp đen» có mạch điện gì? Điện trở trong của các nguồn điện không đáng kể.

*Ya. A. Smorodinsky*

![Hình 3: Sơ đồ mạch điện gồm hộp đen dấu hỏi mắc nối tiếp với ampe kế A, điện trở R và hiệu điện thế U](/public/kvant/1971-09/figures/scan-0032.jpg)

**Ф116.** Nếu nhiệt độ của không khí trong xi lanh vẽ ở Hình 4 bằng $$t_0$$ ($$t_0 > 0^\circ\text{C}$$), thì nó nguội xuống nhiệt độ $$\frac{t_0}{2}$$ trong khoảng $$30\ \text{giây}$$. Người ta bắt đầu đẩy vào và kéo ra pít-tông với một tần số nào đó. Trong trường hợp nào thì lượng nước đá bao quanh xi lanh tan nhiều hơn sau 50 hành trình của pít-tông, nếu chúng được thực hiện: a) trong 1 phút; b) trong 1 giờ; c) trong 30 ngày đêm?

*G. L. Kotkin*

![Hình 4: Xi lanh có pít-tông đặt trong lớp nước đá, nước và lớp cách nhiệt](/public/kvant/1971-09/figures/scan-0032.jpg)

**Ф117.** Khi đi trên đường đóng băng, người ta thường bước những bước nhỏ. Hỏi một người phải bước những bước rộng bao nhiêu để không sợ bị trượt ngã, nếu chiều dài đôi chân người đó bằng 1 mét và hệ số ma sát giữa đế giày và mặt đường bằng 0,1?

*I. Sh. Slobodetsky*

## Giải thưởng của «Kvant» {#bai-10}

*Ban biên tập · Премии «Кванта» · Trang 33*

Ban biên tập tạp chí đã nhận được hơn 2000 bức thư gửi lời giải các bài toán đăng trong chuyên mục «Mục bài tập của Kvant». Trong số các tác giả của những bức thư này, hội đồng biên tập đã tuyển chọn những học sinh thường xuyên gửi về những lời giải đặc biệt độc đáo và xuất sắc. Các em được tặng thưởng gói đặt mua tạp chí «Kvant» dài hạn cả năm 1972.

Dưới đây là tên các bạn đạt giải trong cuộc thi của chúng tôi:

- **Dmitry Grigoryev** — Leningrad, trường nội trú số 45 trực thuộc LGU;
- **Yuri Obolonkov** — Voronezh, trường số 58;
- **Eduard Turkevich** — Chernovtsy, trường số 9;
- **Mikhail Preger** — Tomsk, trường số 51;
- **Arkady Chernyak** — Minsk, trường số 50;
- **Leonid Braginsky** — Frunze, trường số 61;
- **Viktor Krivitsky** — làng Kletnoye, huyện Borisov, tỉnh Minsk;
- **Alexander Grigoryan** — Baku, trường số 211;
- **Grigory Zaitsev** — Gagra, trường số 2;
- **Ivan Grichik** — David-Gorodok, tỉnh Brest, trường số 1;
- **Alexander Zhukov** — Kirovsk, huyện Khartsyzsk, tỉnh Donetsk, trường số 11;
- **Anatoly Anishchenko** — Sarapul, trường số 13, nước CHXHCN Xô viết tự trị Udmurt;
- **Evgeny Gubarev** — Moskva, trường số 144.

## Lời giải các bài toán М61–М63 và Ф72–Ф74 {#bai-11}

*Nhiều tác giả · Решения задач · Trang 34–39*

![Hình 5: Tranh minh họa hai nhà hiền triết ngồi trên trục số có các số 0, 1, 2, ..., 15, ...](/public/kvant/1971-09/figures/scan-0034.jpg)

Trong số này, chúng tôi công bố lời giải các bài toán М61–М63 và Ф72–Ф74.

### М61

Hai nhà hiền triết chơi một trò chơi mới như sau. Người ta viết ra các số $$0, 1, 2, \ldots, 1024$$. Nhà hiền triết thứ nhất gạch đi tùy ý 512 số, người thứ hai gạch đi 256 số trong các số còn lại, rồi người thứ nhất lại gạch tiếp 128 số, người thứ hai gạch thêm 64 số, v.v. Ở nước đi cuối cùng (lần thứ năm), người thứ hai gạch đi một số. Còn lại hai số, và người thứ hai trả cho người thứ nhất hiệu của hai số này. Người thứ nhất cần chơi như thế nào để thu được nhiều nhất? Người thứ hai cần chơi như thế nào để thua ít nhất? Người thứ hai sẽ trả cho người thứ nhất bao nhiêu nếu cả hai đều chơi tối ưu?

**Đáp số:** Khi cả hai chơi đúng, hiệu hai số còn lại bằng 32 (người ta nói rằng «giá trị của trò chơi» bằng 32).

Gợi ý dẫn đến đáp số này là những lập luận sau: người chơi thứ nhất muốn hiệu giữa các số còn lại càng lớn càng tốt, nên phải luôn cố gắng «làm thưa» tối đa tập số còn lại, còn người thứ hai có lợi khi gạch các số «ở hai rìa» để các số còn lại nằm ở gần giữa (Hình 1). Tất nhiên, những lập luận đó chưa phải là một chứng minh chặt chẽ. Nhiều bạn đọc, khi dựa trên những nhận định nghe cũng hợp lý chẳng kém — chẳng hạn người thứ nhất phải gạch các số sao cho còn lại những số có hiệu lớn — đã thu được những đáp số sai: 1, hoặc 5, hoặc 6, và nhiều giá trị khác.

![Hình 6: Minh họa chiến lược của người chơi thứ nhất (trái) và người chơi thứ hai (phải) qua các nước đi 1, 2, 3, 4](/public/kvant/1971-09/figures/scan-0034.jpg)

Để chứng minh đầy đủ đáp số, trong bài toán này (cũng như khi khảo sát bất kỳ tình huống trò chơi nào) ta cần chứng minh hai khẳng định: 1) dù người thứ hai chơi thế nào, người thứ nhất vẫn có thể thu được không ít hơn 32; 2) dù người thứ nhất chơi thế nào, người thứ hai vẫn có thể thua không quá 32.

Để chứng minh khẳng định 1), ta chỉ ra một chiến lược của người thứ nhất bảo đảm rằng, bất kể các nước đi của người thứ hai, hiệu của hai số còn lại luôn không nhỏ hơn 32. Chiến lược này được mô tả rất đơn giản: ở mỗi lượt đi, gạch bỏ cách một số, tức là gạch số thứ hai, thứ tư, thứ sáu,... trong các số còn lại (ta coi rằng các số luôn được sắp xếp theo thứ tự tăng dần). Khi đó, sau lượt thứ 1, hiệu giữa hai số kề nhau bất kỳ còn lại không nhỏ hơn 2; sau lượt thứ 2 — không nhỏ hơn 4; sau lượt thứ 3 — không nhỏ hơn 8; sau lượt thứ 4 — không nhỏ hơn 16; và sau lượt thứ 5 — không nhỏ hơn 32.

Để chứng minh khẳng định 2), chỉ cần nêu một chiến lược của người thứ hai cho phép người này, bất kể các nước đi của người thứ nhất, thua không quá 32. Chiến lược đó như sau. Ở nước đi đầu tiên, người thứ hai gạch bỏ tất cả các số nhỏ hơn 512, hoặc tất cả các số lớn hơn 512 (rõ ràng một trong hai nhóm đó có không quá 256 số còn lại). Sau đó hiệu giữa hai số biên của các số còn lại không lớn hơn 512. Tương tự, ở nước đi thứ hai, người ấy có thể làm sao cho mọi số còn lại chỉ nằm trong một trong các đoạn $$[0, 256]$$; $$[256, 512]$$; $$[512, 768]$$; $$[768, 1024]$$, tức là giảm hiệu giữa hai số biên xuống ít nhất còn 256. Hoàn toàn tương tự, ở nước đi thứ 3 có thể giảm hiệu này xuống còn 128, ở nước thứ 4 — còn 64, và ở nước thứ 5 — còn 32.

Những lời giải rõ ràng nhất cho bài toán này do **Yu. Obolonkov** (Voronezh) và **V. Luzgin** (Moskva) gửi về.

Dĩ nhiên, hoàn toàn tương tự ta có thể chứng minh rằng nếu trò chơi gồm $$n$$ lượt đi và bắt đầu với các số $$0, 1, 2, \ldots, 2^{2n}$$, thì «giá trị của trò chơi» bằng $$2^n$$. Song việc nghiên cứu chi tiết một trò chơi tương tự bắt đầu từ một tập hợp số bất kỳ (không nhất thiết là cấp số cộng) lại là một bài toán khó hơn nhiều về bản chất.

### М62

Chứng minh rằng với mọi số lẻ $$a$$ đều tồn tại một số tự nhiên $$b$$ sao cho $$2^b - 1$$ chia hết cho $$a$$.

Dưới đây là lời giải ngắn gọn nhất.

Xét các số $$2^0 - 1, 2^1 - 1, \ldots, 2^a - 1$$. Có tất cả $$(a + 1)$$ số như vậy. Chắc chắn phải có hai số nào đó cho cùng số dư khi chia cho $$a$$, vì chỉ có tổng cộng $$a$$ số dư khác nhau khi chia cho $$a$$ (lập luận này gọi là «nguyên lý Dirichlet», về các ứng dụng của nó đã được trình bày trong bài viết của A. Orlov ở «Kvant» số 7). Giả sử hai số $$2^k - 1$$ và $$2^m - 1$$ ($$k < m$$) cho cùng số dư khi chia cho $$a$$. Khi đó số $$(2^m - 1) - (2^k - 1) = 2^k(2^{m-k} - 1)$$ chia hết cho $$a$$, và vì $$a$$ lẻ nên $$2^{m-k} - 1$$ chia hết cho $$a$$.

Cũng hoàn toàn tương tự ta chứng minh được một khẳng định tổng quát hơn: nếu hai số tự nhiên $$a$$ và $$c$$ nguyên tố cùng nhau thì tồn tại số tự nhiên $$b$$ sao cho $$c^b - 1$$ chia hết cho $$a$$. Nhiều bạn đọc nhận xét rằng khẳng định của bài toán suy ra từ định lý Euler sau đây (chú thích của tạp chí: xem chẳng hạn sách của I. M. Vinogradov «Cơ sở lý thuyết số», GITTL, Moskva, 1953, hoặc một sách giáo khoa lý thuyết số khác): với mọi số tự nhiên $$a$$ và $$c$$ thì số $$c^{\varphi(a)+1} - c$$ chia hết cho $$a$$, trong đó $$\varphi(a)$$ là số các số tự nhiên nhỏ hơn $$a$$ và nguyên tố cùng nhau với $$a$$, và các bạn còn dẫn ra công thức tính «hàm Euler»:
$$\varphi\left(p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_r^{\alpha_r}\right) = \left(p_1^{\alpha_1} - p_1^{\alpha_1 - 1}\right)\left(p_2^{\alpha_2} - p_2^{\alpha_2 - 1}\right)\cdots\left(p_r^{\alpha_r} - p_r^{\alpha_r - 1}\right).$$

Những lời giải đúng do **A. Chernyak** (Minsk), **E. Turkevich**, **Sh. Slepoi** (Chernovtsy), **G. Levin** (Kuibyshev), **N. Demidenko** (làng Kolybovka, tỉnh Gomel), **A. Pukhalsky** (Moskva), **Yu. Semenyuk** (khu định cư Mirny, vùng Krasnodar) và các bạn đọc khác gửi về.

### М63

Có thể dùng 18 viên gạch kích thước $$1 \times 2$$ để lát kín một hình vuông sao cho không có một «đường nối» thẳng nào nối hai cạnh đối diện của hình vuông và chạy dọc theo mép các viên gạch hay không? (Chẳng hạn, cách xếp gạch như trên Hình 2 là không đạt yêu cầu, vì ở đây có «đường nối» $$AB$$.)

![Hình 7: Hình vuông 6×6 lát gạch 1×2 có đường nối thẳng AB](/public/kvant/1971-09/figures/scan-0036.jpg)

![Hình 8: Đường thẳng cắt hình vuông 6×6 thành hình chữ nhật 6×k chứa một số chẵn viên gạch bị cắt](/public/kvant/1971-09/figures/scan-0036.jpg)

![Hình 9: Cách mở rộng cách lát từ hình chữ nhật nhỏ hơn bằng cách thêm hai hàng hoặc cột](/public/kvant/1971-09/figures/scan-0036.jpg)

![Hình 10: Cách mở rộng cách lát đối với hình chữ nhật 6×8](/public/kvant/1971-09/figures/scan-0036.jpg)

Giả sử ta có thể lát kín hình vuông $$6 \times 6$$ bằng các viên gạch $$1 \times 2$$ mà không có «đường nối». Khi đó mỗi đường thẳng trong số mười đường thẳng chia hình vuông này thành các ô $$1 \times 1$$ đều phải cắt qua ít nhất một viên gạch $$1 \times 2$$. Không khó chứng minh rằng mỗi đường thẳng như vậy nhất thiết phải cắt qua một số chẵn viên gạch. Thật vậy, nó cắt khỏi hình vuông $$6 \times 6$$ một hình chữ nhật $$6 \times k$$ gồm một số chẵn ô $$1 \times 1$$; hình chữ nhật này chứa một số viên gạch nguyên $$1 \times 2$$ và thêm một số chẵn ô $$1 \times 1$$ — đó là các nửa của những viên gạch bị đường thẳng cắt ngang (Hình 3).

Nhưng nếu mỗi đường thẳng cắt qua không ít hơn hai viên gạch, thì tổng số viên gạch phải không nhỏ hơn $$2 \cdot 10 = 20$$, trong khi ta chỉ có tất cả 18 viên.

Như vậy, ta đã chứng minh rằng không thể cắt hình vuông $$6 \times 6$$ thành các viên gạch theo yêu cầu.

Những lời giải đúng cho bài toán này do **A. Kostyurin** (tỉnh Moskva), **I. Kashapov** (Ufa), **V. Shvarts** (Leningrad) và các bạn khác gửi về. Trong đa số thư gửi về, các bạn bàn tới câu hỏi tổng quát: khi nào một hình chữ nhật $$m \times n$$ có thể cắt thành các viên gạch $$1 \times 2$$ không có đường nối? Dễ dàng chứng minh rằng các hình chữ nhật $$2 \times n$$, $$3 \times n$$ và $$4 \times n$$ không thể cắt theo cách đó. Còn nếu $$m \ge 5$$, $$n \ge 5$$ và $$mn$$ chẵn (điều kiện cuối cùng dĩ nhiên là cần thiết), thì trong mọi trường hợp trừ trường hợp $$6 \times 6$$ đã xét ở trên, cách chia cần tìm đều tồn tại. Để chứng minh, chỉ cần nghĩ ra cách chia các hình chữ nhật $$5 \times 6$$ và $$6 \times 8$$ và nhận xét rằng từ cách chia hình chữ nhật $$m \times n$$ ta dễ dàng thu được cách chia hình chữ nhật $$(m + 2) \times n$$ (Hình 4 và 5).

*N. B. Vasilyev*

### Ф72

Vì sao vào tháng Ba độ dài ban ngày thay đổi nhanh hơn so với tháng Mười Hai?

Sự thay đổi độ dài ban ngày gắn liền với góc nghiêng của trục Trái Đất so với mặt phẳng quỹ đạo chuyển động của Trái Đất quanh Mặt Trời ($$\approx 23{,}5^\circ$$). Nếu trục Trái Đất vuông góc với mặt phẳng quỹ đạo, độ dài ban ngày hầu như sẽ không thay đổi.

Độ nghiêng của trục trong không gian không đổi, nhưng do Trái Đất quay quanh Mặt Trời nên khi nhìn từ Mặt Trời nó có vị trí khác nhau (Hình 6) — Mặt Trời chiếu sáng các vùng trên bề mặt Trái Đất với thời gian khác nhau, và độ dài ban ngày không cố định. Rõ ràng vào tháng Mười Hai và tháng Sáu, khi ở Bắc bán cầu độ dài ban ngày tương ứng là ngắn nhất hoặc dài nhất, còn cực Bắc nghiêng ra xa Mặt Trời hoặc hướng về phía Mặt Trời, vị trí của trục Trái Đất so với Mặt Trời thay đổi rất chậm. Độ dài ban ngày cũng thay đổi chậm theo. Trong khi đó, vào tháng Ba và tháng Chín, vị trí của trục thay đổi nhanh nhất — nên độ dài ban ngày cũng thay đổi nhanh nhất.

![Hình 11: Quỹ đạo Trái Đất quanh Mặt Trời vào các tháng 3, 6, 9, 12 thể hiện hướng nghiêng của trục Bắc–Nam](/public/kvant/1971-09/figures/scan-0036.jpg)

Thật thú vị khi vẽ đồ thị gần đúng biểu diễn sự phụ thuộc của độ dài ban ngày vào thời gian trong năm. Một cách gần đúng, đó là một đường hình sin (Hình 7). Tốc độ thay đổi độ dài ban ngày rõ ràng tỉ lệ với tang của góc nghiêng của tiếp tuyến với đồ thị. Vào tháng Mười Hai và tháng Sáu, tiếp tuyến gần như nằm ngang (nó nằm ngang vào ngày 22 tháng Sáu và ngày 22 tháng Mười Hai), còn vào tháng Ba và tháng Chín độ dốc của nó là lớn nhất.

![Hình 12: Đồ thị gần đúng hình sin biểu diễn độ dài ban ngày theo thời gian trong năm](/public/kvant/1971-09/figures/scan-0037.jpg)

Những lời giải đúng do **F. Takhvatulin** và **Z. Tarakulov** (Tashkent) gửi về.

### Ф73

Bên trong một ống thủy tinh có đổ dung dịch đường. Đầu dưới của ống được bịt bằng một màng mỏng thấm được nước nhưng không thấm được các phân tử đường. Người ta nhúng ống vào một bình nước tinh khiết đến ngang mực dung dịch đường rồi giữ cố định ở vị trí đó. Mực chất lỏng trong ống bắt đầu dâng lên và sau một khoảng thời gian đủ dài sẽ ổn định ở một độ cao nào đó phía trên mực nước trong bình (Hình 8).

Hiện tượng hút nước vào trong ống này được giải thích như thế nào? Năng lượng để nâng chất lỏng lên lấy từ đâu?

Nếu trong một bình được ngăn bởi một vách ngăn, ở hai bên vách ngăn là hai chất khí khác nhau (hoặc giống nhau), thì ngay khi ta rút vách ngăn, các chất khí sẽ trộn lẫn vào nhau sao cho nồng độ hỗn hợp khí và áp suất ở mọi điểm của bình đều như nhau. Hơn nữa, áp suất trong bình sẽ bằng tổng các áp suất riêng phần, tức là các áp suất mà mỗi khí sẽ gây ra nếu riêng nó chiếm toàn bộ thể tích của bình (định luật Dalton). Nhưng chỉ cần làm cho vách ngăn chỉ thấm được một trong các chất khí đó, bức tranh sẽ khác đi. Áp suất ở hai phía vách ngăn sẽ khác nhau, trong khi các áp suất riêng phần của chất khí đi qua được vách ngăn sẽ bằng nhau.

![Hình 13: Ống thủy tinh chứa dung dịch đường được bịt màng bán thấm đặt trong bình nước tinh khiết](/public/kvant/1971-09/figures/scan-0037.jpg)

![Hình 14: Bình hai ngăn cách bởi màng bán thấm với mực chất lỏng bên dung dịch cao hơn](/public/kvant/1971-09/figures/scan-0037.jpg)

Một hiện tượng tương tự cũng xảy ra trong chất lỏng. Nếu hai dung dịch có nồng độ chất tan khác nhau được ngăn cách bởi một ranh giới mà cả phân tử chất tan lẫn phân tử dung môi đều có thể đi qua (chẳng hạn, vách ngăn xốp), thì sau một thời gian — thường khá lâu — nhờ sự khuếch tán, nồng độ dung dịch sẽ trở nên như nhau. Bạn có thể quan sát điều này, chẳng hạn, khi pha trà trong cốc mà không khuấy bằng thìa.

Nhưng sẽ khác nếu hai chất lỏng được ngăn cách bởi một vách ngăn bán thấm, qua đó dung môi có thể đi qua tự do còn các phân tử chất tan thì không. Trong trường hợp này, dung môi sẽ đi vào dung dịch, và mực chất lỏng ở phần bình chứa dung dịch sẽ dâng lên cho đến khi thiết lập được một hiệu độ cao nhất định giữa dung dịch và dung môi. Khi đó, áp suất ở hai bên vách ngăn sẽ khác nhau (Hình 9). Ở phần bên phải của bình, nơi chứa dung dịch, áp suất tác dụng lên vách ngăn lớn hơn một lượng bằng áp suất do các phân tử chất tan gây ra. Áp suất này gọi là **áp suất thẩm thấu**. Điều kiện cân bằng của chất lỏng trong hai bình không phải là sự bằng nhau của áp suất thủy tĩnh ở hai bên vách ngăn, mà nói một cách gần đúng là sự bằng nhau của áp suất do các phân tử dung môi gây ra.

Các phân tử chất tan hành xử giống như các phân tử khí. Chúng có xu hướng chiếm thể tích lớn nhất có thể bằng cách đẩy vách ngăn (chúng sẽ làm được điều đó nếu vách ngăn di động được). Nhưng vì vách ngăn bị giữ cố định nên không phải nó dịch chuyển, mà mực dung dịch dịch chuyển.

Sự tương tự giữa hành vi của phân tử khí và phân tử chất tan là hoàn toàn. Nếu dung dịch loãng, các phân tử chất tan ở xa nhau và tương tác yếu với nhau — giống hệt các phân tử khí lý tưởng (chúng chỉ tương tác khi va chạm). Do đó áp suất thẩm thấu $$p$$ phải liên hệ với thể tích dung dịch $$V$$, nhiệt độ $$T$$ và số mol chất tan $$n$$ bằng cùng một công thức như áp suất của khí lý tưởng:
$$pV = nRT$$
($$R$$ — hằng số khí).

Định luật này đã được Van 't Hoff phát hiện và chứng minh bằng thực nghiệm. Áp suất thẩm thấu không phụ thuộc vào bản chất của chất tan mà chỉ được xác định bởi nồng độ dung dịch. Đối với dung dịch đặc (có nồng độ lớn), có thể viết một phương trình tương tự phương trình Van der Waals cho khí thực. Nếu trong dung dịch có nhiều chất khác nhau thì, tương tự như đối với chất khí, áp suất thẩm thấu bằng tổng các áp suất thẩm thấu riêng phần của từng chất tan. Trong trường trọng lực, dung dịch cũng hành xử giống khí lý tưởng: quy luật phân bố số phân tử theo độ cao hoàn toàn giống nhau. Điều này đã cho phép Perrin «cân» được nguyên tử (xem bài báo của M. P. Bronshtein «Nguyên tử đã được cân như thế nào», «Kvant» số 2, 1970).

Năng lượng để nâng chất lỏng lên được lấy từ nhiệt năng chuyển động của các hạt chất tan. Cũng giống hệt như một chất khí thực, «chất khí» gồm các hạt chất tan khi giãn nở và sinh công sẽ bị nguội đi. Khi đó, tất nhiên, toàn bộ dung dịch sẽ nguội đi.

Áp suất thẩm thấu đóng vai trò rất quan trọng trong đời sống của con người, động vật và thực vật. Màng của nhiều cơ quan là những vách ngăn bán thấm — chẳng hạn như thành mạch máu, thành ruột, bề mặt rễ cây, v.v. Chính áp suất thẩm thấu quyết định sự trao đổi chất.

Rất nhiều bạn đọc đã giải đúng bài toán này: **V. Sokolov** (khu định cư Myshansk, tỉnh Gomel, BSSR), **S. Araslanova** (khu định cư Nizhneivkino, huyện Kumensk, tỉnh Kirov), **N. Fedin** (Omsk), **N. Kolenko** (Bondar, tỉnh Odessa), **N. Egorov** (làng Maiya, huyện Mechinokangalassky, YaASSR), **M. Kozlovsky** (Moskva), **S. Panfin** (Novosibirsk), **P. Khmara** (Voroshilovgrad), **A. Fialkov** (Karaganda), **T. Rudakova** (Irkutsk), **O. Kim** (Ulyanovsk), **V. Tapezyan** (làng Msharskoye, huyện Gudauta, Abkhaz ASSR), **K. Kirillov** (Minusinsk, vùng Krasnoyarsk), **O. Maslyuk** (Novomirgorod, tỉnh Kirovograd, USSR), **M. Maksimenko** (Balakleya, tỉnh Kharkov), **A. Vereshchaga** (Orekhov, tỉnh Zaporozhye, USSR), **S. Ivanov** (Moskva).

### Ф74

Hai tụ điện được mắc nối tiếp. Tụ thứ nhất có điện dung $$C_1$$ và chịu được hiệu điện thế cực đại $$U_1$$, tụ thứ hai có điện dung $$C_2$$ và chịu được hiệu điện thế cực đại $$U_2$$. Có thể nối bộ tụ điện này vào hiệu điện thế bao nhiêu?

Vì hai tụ mắc nối tiếp nên điện tích của chúng bằng nhau, còn điện dung của bộ tụ là
$$C = \frac{C_1 C_2}{C_1 + C_2}.$$
Nếu đặt vào bộ tụ một hiệu điện thế $$U$$ thì điện tích của bộ tụ sẽ bằng
$$q = CU = \frac{C_1 C_2}{C_1 + C_2} U.$$
Điện tích này không được vượt quá điện tích cực đại mà mỗi tụ có thể chịu được: $$q_1 = C_1 U_1$$ và $$q_2 = C_2 U_2$$. Vì vậy phải thỏa mãn các bất đẳng thức
$$\frac{C_1 C_2}{C_1 + C_2} U \le C_1 U_1$$
và
$$\frac{C_1 C_2}{C_1 + C_2} U \le C_2 U_2.$$

Rõ ràng là điện tích của các tụ không được vượt quá giá trị nhỏ hơn trong hai điện tích cực đại có thể. Để xác định, giả sử
$$q_1 = C_1 U_1 < q_2 = C_2 U_2.$$
Khi đó
$$\frac{C_1 C_2}{C_1 + C_2} U \le C_1 U_1$$
và
$$U \le \frac{C_1 + C_2}{C_2} U_1.$$

Nếu $$C_1 U_1 = C_2 U_2$$ thì ta thu được kết quả tự nhiên:
$$U \le \frac{C_2 \frac{U_2}{U_1} + C_2}{C_2} U_1 = U_1 + U_2.$$

Những lời giải đúng cho bài toán này do **V. Chupik** (Torzhok, tỉnh Kalinin), **N. Nikolaeva** (làng Belaya Glina, vùng Krasnodar), **O. Maslyuk** (Novomirgorod, tỉnh Kirovograd), **S. Ivanov** (Moskva), **V. Sokolov** (khu định cư Myshansk, tỉnh Gomel, BSSR), **N. Fedin** (Omsk), **N. Kolenko** (Bondar, tỉnh Odessa), **N. Alekseenko** (Kirovsk, tỉnh Murmansk), **A. Starchenko** (khu định cư Petropavlovka, huyện Petropavlovka, tỉnh Dnepropetrovsk), **M. Kozlovsky** (Moskva), **P. Khmara** (Voroshilovgrad), **E. Golovko** (Stavropol), **V. Parkhomenko** (làng Pokolyubichi, tỉnh Gomel), **Yu. Batygin** (Moskva), **M. Ramazanov** (Makhachkala, DASSR), **E. Sviridchuk** (Rovenki, tỉnh Voroshilovgrad), **T. Selina** (làng Saltykovo, tỉnh Penza), **V. Sychev** (Alga, tỉnh Aktyubinsk), **A. Kostyurin** (khu định cư Krasnovo, tỉnh Moskva), **K. Kirillov** (Minusinsk, vùng Krasnoyarsk) gửi về.

*I. Sh. Slobodetsky*

## Trò chơi trên mặt phẳng {#bai-12}

*L. Limanov · Trò chơi · Trang 39*

Trên mặt phẳng có vẽ một số điểm (đỉnh). Một số trong chúng được nối với nhau bằng các đoạn thẳng. Vasya và Petya chơi một trò chơi như sau: họ lần lượt đánh dấu các đỉnh — Vasya đánh dấu chéo (X), còn Petya đánh dấu tròn (O). Sau khi tất cả các đỉnh đều đã được đánh dấu, Vasya đếm xem mình có bao nhiêu đoạn thẳng «của mình», tức là các đoạn thẳng mà cả hai đầu mút đều được đánh dấu chéo, còn Petya đếm xem mình có bao nhiêu đoạn thẳng của mình. Ai có nhiều đoạn thẳng hơn sẽ thắng. Hãy nghiên cứu xem cần chơi trò chơi này như thế nào. Ai có thể bảo đảm cho mình chiến thắng hoặc một ván hòa? Hãy xét các trường hợp sau:

a) khi hình vẽ là một đa giác;

b) khi ở hình vẽ đã cho, tại mỗi đỉnh có đúng $$k$$ đoạn thẳng gặp nhau;

c) khi tại các đỉnh khác nhau có số lượng đoạn thẳng gặp nhau khác nhau.

## Phương trình hàm {#bai-13}

*Ya. Kilimnik · Bài toán · Trang 39*

Cho phương trình:
$$m f\left(\frac{a + x}{c + x}\right) + n f\left(\frac{a - x}{c - x}\right) = kx, \qquad (m \neq n).$$
Hãy xác định hàm số $$f(x)$$.

## Gửi bạn đọc — Thực hành cho thí sinh {#bai-14}

*Ban biên tập · Практикум абитуриента · Trang 40*

Trong năm học hiện tại, trên các trang của tạp chí «Kvant» sẽ tiếp tục đăng tải các tài liệu thuộc chuyên mục «Thực hành cho thí sinh». Những bức thư gửi về tòa soạn cho thấy chuyên mục này nhận được sự quan tâm sôi nổi của nhiều bạn đọc. Chúng tôi rất cảm ơn tất cả những ai đã gửi nhận xét và đề xuất cho chúng tôi.

Tất nhiên, không có khả năng đề cập hết mọi vấn đề nằm trong chương trình thi tuyển sinh về toán và lý. Mà điều đó cũng không cần thiết — các vấn đề ấy đã được học ở trường và trình bày kỹ trong sách giáo khoa. Vì vậy, tòa soạn chỉ lựa chọn một số chủ đề có ý nghĩa nguyên tắc, thường xuất hiện nhất dưới dạng này hay dạng khác khi giải các bài toán thi tuyển sinh, và thường gây khó khăn cho thí sinh.

Chẳng hạn, chúng tôi dự định viết về sự tương đương của bất đẳng thức, về cách giải hệ phương trình phi tuyến, về các bài toán tổ hợp các khối hình không gian, về phương pháp đồ thị để giải một số bài toán lập phương trình, v.v. Về vật lý sẽ đăng các bài báo liên quan đến những vấn đề như phương trình động học của chuyển động, giải các bài toán cân bằng vật rắn, các quá trình nhiệt, các định luật về dòng điện và các chủ đề khác.

Các bài báo này sẽ trình bày tương đối chi tiết phần lý thuyết, kèm theo phần phân tích các bài toán lấy từ thực tiễn thi tuyển sinh.

Chúng tôi cũng dự định đăng tải để tham khảo một số đề thi mẫu môn toán và vật lý đã được ra trong kỳ thi tuyển sinh năm 1971 tại các trường đại học khác nhau trong nước. Các đề thi này sẽ chỉ kèm đáp số (hoặc hướng dẫn) — hy vọng bạn đọc sẽ thích thú tự mình thử sức giải các bài toán thi tuyển.

## Tam thức bậc hai {#bai-15}

*M. S. Atamukas · Thực hành cho thí sinh · Trang 41–46*

Tam thức bậc hai là đa thức bậc hai có dạng tổng quát
$$ax^2 + bx + c, \qquad a \neq 0.$$

Trong các kỳ thi tuyển sinh môn toán, các bài toán liên quan trực tiếp hoặc gián tiếp đến tam thức bậc hai xuất hiện khá thường xuyên. Điều đó cũng không có gì đáng ngạc nhiên — trong chương trình phổ thông, việc nghiên cứu phương trình bậc hai
$$ax^2 + bx + c = 0,$$
và khảo sát tính chất của hàm số bậc hai
$$y = ax^2 + bx + c$$
chiếm rất nhiều chỗ và thời gian.

Hàm số này cũng gặp trong vật lý; chẳng hạn, khi mô tả chuyển động của chất điểm được ném xiên góc với phương ngang.

Tất nhiên, học sinh đều nắm rõ mọi công thức liên quan đến tam thức bậc hai và biết vẽ đồ thị của hàm số bậc hai — đường parabol. Tuy nhiên, khi giải một bài toán cụ thể, phần lớn thường cố gắng làm hoàn toàn bằng giải tích, chỉ dùng công thức. Trong khi đó, rất nhiều lần việc sử dụng các lập luận hình học cho phép tìm ra đáp số đơn giản và nhanh chóng hơn.

Qua một vài ví dụ, chúng ta sẽ thấy việc suy nghĩ đồng thời bằng cả ngôn ngữ đại số lẫn ngôn ngữ hình học quan trọng như thế nào khi giải toán.

Để kiểm tra xem bạn đã nắm vững các tính chất của tam thức bậc hai đến mức nào, trước hết hãy xét bài toán sau (từng được ra trong các kỳ thi vấn đáp):

**1.** *Trên Hình 1 vẽ một số đồ thị của các tam thức bậc hai. Hình vẽ chỉ mang tính gần đúng, không chỉ rõ tỉ lệ xích. Với mỗi đồ thị, hãy xác định dấu của các hệ số tương ứng $$a$$, $$b$$ và $$c$$.*

![Hình 15: Bốn đường parabol đánh số 1, 2, 3, 4 trên hệ trục tọa độ Oxy](/public/kvant/1971-09/figures/scan-0042.jpg)

![Hình 16: Bốn vị trí khả dĩ của đường parabol cắt khoảng (α, β) tại đúng một điểm](/public/kvant/1971-09/figures/scan-0042.jpg)

Chẳng hạn, xét parabol 4; nó là đồ thị của một hàm số bậc hai nào đó
$$f(x) = ax^2 + bx + c.$$

Vì hai nhánh của parabol này hướng lên trên nên hệ số $$a > 0$$. (Hãy chứng minh! Nhiều thí sinh giải thích như sau: «Trong sách giáo khoa đã chứng minh rằng nếu $$a > 0$$ thì parabol hướng lên trên». Lời giải thích đó có thuyết phục không?) Tiếp theo, hệ số $$c$$ bằng giá trị của hàm số $$y$$ tại điểm $$x = 0$$, tức là $$c = f(0)$$. Từ hình vẽ thấy rõ parabol 4 cắt nửa dương trục tung, do đó $$c > 0$$. Hoành độ đỉnh của parabol bằng $$-\frac{b}{2a}$$; từ hình vẽ thấy rõ hoành độ này dương. Ta đã biết $$a > 0$$, và do đó $$b < 0$$.

**Đáp số:** $$a > 0$$, $$b < 0$$, $$c > 0$$.

Các trường hợp còn lại trên Hình 1, bạn đọc có thể tự phân tích.

Trong nhiều bài toán, cần làm rõ tính chất của hàm số bậc hai $$f(x) = ax^2 + bx + c$$ trên một khoảng $$(\alpha, \beta)$$ cho trước, mô tả vị trí các nghiệm của tam thức này đối với một điểm cố định $$x = \gamma$$ trên trục hoành, v.v. Trong các bài toán đó, ngôn ngữ hình học khiến lập luận trở nên đơn giản, trực quan (và đồng thời hoàn toàn chặt chẽ!).

**2.** *Trên trục hoành cho khoảng $$\alpha < x < \beta$$. Với những giá trị nào của $$a$$, $$b$$ và $$c$$ thì phương trình*
$$ax^2 + bx + c = 0, \qquad a \neq 0, \qquad b^2 - 4ac > 0$$
*có duy nhất một nghiệm trên khoảng này?*

Nói cách khác, cần tìm điều kiện để đồ thị của hàm số $$f(x) = ax^2 + bx + c$$ cắt trục hoành trên khoảng $$\alpha < x < \beta$$ đúng một lần.

Nếu cố gắng giải câu hỏi này bằng đại số thuần túy, sử dụng công thức nghiệm $$x_1$$ và $$x_2$$ của tam thức bậc hai, thì điều kiện để đúng một nghiệm nằm giữa $$\alpha$$ và $$\beta$$ sẽ viết ra rất cồng kềnh. Còn cách tiếp cận hình học cho phép nhận được điều kiện này ngay lập tức và dưới dạng đơn giản.

Hãy hình dung đồ thị của tam thức thỏa mãn điều kiện bài toán có thể như thế nào; rõ ràng có thể xảy ra một trong bốn vị trí biểu diễn trên Hình 2. Tiếp theo, nhận thấy rằng trong mỗi trường hợp này, giá trị của hàm số $$f(x)$$ tại các điểm $$\alpha$$ và $$\beta$$ có dấu trái nhau, tức là
$$f(\alpha) f(\beta) < 0,$$
hay chi tiết hơn,
$$(a\alpha^2 + b\alpha + c)(a\beta^2 + b\beta + c) < 0.$$

Điều kiện này là cần và đủ để phương trình $$ax^2 + bx + c = 0$$ (với $$a \neq 0$$, $$b^2 - 4ac > 0$$) có đúng một nghiệm trên khoảng $$(\alpha, \beta)$$.

Như vậy các đồ thị đã giúp chúng ta tìm ra điều kiện này. Chúng cũng gợi ý cách chứng minh rằng điều kiện đó là cần và đủ.

*Điều kiện cần.* Giả sử phương trình có hai nghiệm $$x_1$$ và $$x_2$$ ($$x_1 < x_2$$), trong đó một nghiệm nằm trong khoảng $$(\alpha, \beta)$$ và nghiệm kia nằm ngoài khoảng đó. Khi ấy một trong hai số $$\alpha, \beta$$ nằm trong khoảng $$(x_1, x_2)$$, còn số kia nằm ngoài khoảng đó. Nhưng trong sách giáo khoa đã chứng minh rằng giá trị của hàm số $$f(x) = ax^2 + bx + c$$ ở ngoài khoảng $$(x_1, x_2)$$ giữa hai nghiệm và giá trị của hàm số ở trong khoảng này luôn trái dấu nhau. Do đó, $$f(\alpha) f(\beta) < 0$$.

*Điều kiện đủ.* Giả sử hai số $$f(\alpha)$$ và $$f(\beta)$$ trái dấu nhau. Khi đó (chú thích của tác giả: hãy tự kiểm chứng rằng từ $$f(\alpha) f(\beta) < 0$$ suy ra $$b^2 - 4ac > 0$$) $$b^2 - 4ac > 0$$, phương trình $$ax^2 + bx + c = 0$$ có hai nghiệm $$x_1$$ và $$x_2$$, và giá trị của hàm số bên trong khoảng $$(x_1, x_2)$$ trái dấu với giá trị bên ngoài khoảng này. Vì vậy chỉ đúng một trong hai số $$\alpha, \beta$$ nằm bên trong khoảng $$(x_1, x_2)$$. Điều đó lại có nghĩa là chỉ đúng một trong hai số $$x_1, x_2$$ nằm bên trong khoảng $$(\alpha, \beta)$$.

Dễ hiểu rằng hàm số bậc hai
$$y = ax^2 + bx + c, \qquad a \neq 0, \qquad b^2 - 4ac = 0,$$
chỉ có một nghiệm $$x_0 = -\frac{b}{2a}$$, và nghiệm đó nằm trên khoảng $$(\alpha, \beta)$$ nếu
$$\alpha < -\frac{b}{2a} < \beta.$$

Ta hãy áp dụng các lập luận vừa trình bày để giải bài toán sau đây, lấy từ thực tiễn thi vấn đáp.

**3.** *Chứng minh rằng tam thức bậc hai*
$$f(x) = (x - a)(x - b) + \lambda(x - c)(x - d)$$
*có các nghiệm thực với mọi số thực $$\lambda$$, nếu biết rằng đúng một trong hai số $$c, d$$ nằm giữa $$a$$ và $$b$$.*

Nhận xét rằng
$$f(c) = (c - a)(c - b), \qquad f(d) = (d - a)(d - b).$$

Theo giả thiết, một trong hai giá trị này dương và giá trị kia âm. Do đó, tam thức có hai nghiệm thực, trong đó một nghiệm nằm trên khoảng $$(a, b)$$ và nghiệm kia nằm ngoài khoảng đó.

Khi quan sát đồ thị của các tam thức bậc hai khác nhau, dễ dàng nhận thấy một tính chất quan trọng: giá trị lớn nhất và nhỏ nhất của tam thức bậc hai trên đoạn $$[\alpha, \beta]$$ chỉ có thể đạt được tại ba điểm sau: tại điểm $$x = -\frac{b}{2a}$$, nếu tất nhiên điểm này thuộc đoạn $$[\alpha, \beta]$$; tại điểm $$\alpha$$; tại điểm $$\beta$$ (tức hai đầu mút của đoạn). Ta hãy chứng minh điều này; giả sử $$a > 0$$ (trường hợp $$a < 0$$ phân tích tương tự).

Tách bình phương đủ từ tam thức bậc hai:
$$f(x) = ax^2 + bx + c = a\left(x + \frac{b}{2a}\right)^2 + c - \frac{b^2}{4a}.$$

Dùng cách viết này, không khó để chứng tỏ rằng khi $$a > 0$$, hàm số $$f(x)$$ tại điểm $$x = -\frac{b}{2a}$$ đạt cực tiểu tuyệt đối bằng $$c - \frac{b^2}{4a}$$; trên khoảng $$\left(-\infty, -\frac{b}{2a}\right)$$ hàm đơn điệu giảm, còn trên khoảng $$\left(-\frac{b}{2a}, \infty\right)$$ hàm đơn điệu tăng.

![Hình 17: Ba đồ thị parabol 1, 2, 3 minh họa vị trí đỉnh so với đoạn [α, β]](/public/kvant/1971-09/figures/scan-0044.jpg)

Do đó, nếu
$$\alpha \le -\frac{b}{2a} \le \beta,$$
thì hàm số $$f(x)$$ trên đoạn $$[\alpha, \beta]$$ đạt giá trị nhỏ nhất $$c - \frac{b^2}{4a}$$ tại điểm $$-\frac{b}{2a}$$ (xem đồ thị 1 trên Hình 3).

Giá trị lớn nhất, do tính đơn điệu, đạt được tại một trong hai đầu mút của đoạn.

Bây giờ giả sử điểm $$-\frac{b}{2a}$$ nằm ngoài đoạn $$[\alpha, \beta]$$ (xem các đồ thị 2, 3 trên Hình 3).

Khi đó đoạn $$[\alpha, \beta]$$ thuộc về một trong các khoảng đơn điệu, và do đó giá trị nhỏ nhất đạt được tại một đầu mút của đoạn, còn giá trị lớn nhất — tại đầu mút kia.

Bây giờ bạn hãy thử phát biểu điều kiện cần và đủ để phương trình bậc hai $$ax^2 + bx + c = 0$$ có hai nghiệm trên khoảng $$\alpha < x < \beta$$ cho trước.

Tính chất vừa nhận xét của tam thức bậc hai sẽ giúp chúng ta dễ dàng giải các bài toán sau.

**4.** *(MGU, khoa Toán–Cơ, 1970). Với những giá trị nào của tham số $$\alpha$$ thì bất đẳng thức*
$$\sin^6 x + \cos^6 x + \alpha \sin x \cos x \ge 0$$
*nghiệm đúng với mọi $$x$$?*

Biến đổi vế trái của bất đẳng thức:
$$(\sin^2 x)^3 + (\cos^2 x)^3 + \alpha \sin x \cos x = (\sin^2 x + \cos^2 x)(\sin^4 x - \sin^2 x \cos^2 x + \cos^4 x) + \alpha \sin x \cos x$$
$$= \left[(\sin^2 x + \cos^2 x)^2 - 3\sin^2 x \cos^2 x\right] + \alpha \sin x \cos x = 1 - \frac{3}{4}\sin^2 2x + \frac{\alpha}{2}\sin 2x.$$

Đặt $$\sin 2x = y$$; rõ ràng $$-1 \le y \le 1$$, hệ số của $$y^2$$ âm, do đó trên đoạn $$[-1; 1]$$ giá trị nhỏ nhất của tam thức bậc hai $$-\frac{3}{4}y^2 + \frac{\alpha}{2}y + 1$$ đạt được tại các đầu mút của đoạn.

Vì vậy, bất đẳng thức
$$-\frac{3}{4}y^2 + \frac{\alpha}{2}y + 1 \ge 0$$
nghiệm đúng trên toàn bộ đoạn $$[-1; 1]$$ khi và chỉ khi tam thức không âm tại các đầu mút của đoạn:
$$\begin{cases} -\frac{3}{4}(-1)^2 + \frac{\alpha}{2}(-1) + 1 \ge 0, \\ -\frac{3}{4}\cdot 1^2 + \frac{\alpha}{2}\cdot 1 + 1 \ge 0, \end{cases}$$
tức là $$\alpha \le \frac{1}{2}$$ và $$\alpha \ge -\frac{1}{2}$$.

**Đáp số:** bất đẳng thức đã cho nghiệm đúng với mọi $$x$$ khi $$-\frac{1}{2} \le \alpha \le \frac{1}{2}$$.

![Hình 18: Parabol A(t) quay bề lõm xuống dưới với đỉnh bên trái gốc 0, giá trị nhỏ nhất trên [0, t0] tại t = t0](/public/kvant/1971-09/figures/scan-0045.jpg)

![Hình 19: Đồ thị đường thẳng A(t) đi xuống, giá trị nhỏ nhất trên [0, t0] tại t = t0](/public/kvant/1971-09/figures/scan-0045.jpg)

**5.** *(LGU, khoa Toán–Cơ, 1966). Một tên lửa phải đi hết một đoạn đường bằng $$H$$. Nó bắt đầu chuyển động với vận tốc không đổi $$v$$ và tại bất kỳ thời điểm nào cũng có thể bật thêm động cơ phụ tạo ra gia tốc không đổi $$a$$ ($$a > 0$$) và hoạt động cho đến cuối quãng đường. Lượng nhiên liệu tiêu thụ trên đoạn đường chuyển động với vận tốc không đổi tỉ lệ với thời gian chuyển động, còn khi bật động cơ phụ — tỉ lệ với bình phương thời gian với các hệ số tỉ lệ lần lượt là $$k_1$$ và $$k_2$$ ($$k_1, k_2 > 0$$). Tên lửa phải chuyển động trong thời gian bao lâu với động cơ phụ đang bật để tổng lượng nhiên liệu tiêu thụ là nhỏ nhất?*

Gọi $$\tau$$ là thời gian tên lửa chuyển động với vận tốc không đổi, $$t$$ là thời gian chuyển động khi bật động cơ phụ, $$A$$ là lượng nhiên liệu tiêu thụ. Từ các phương trình:
$$H = v\tau + vt + \frac{at^2}{2}, \qquad A = k_1 \tau + k_2 t^2$$
ta tìm được
$$\tau = \frac{1}{v}\left(H - vt - \frac{at^2}{2}\right), \qquad A = \left(k_2 - \frac{ak_1}{2v}\right)t^2 - k_1 t + \frac{k_1 H}{v}. \qquad (*)$$

Nhận xét rằng $$0 \le t \le t_0$$, trong đó $$t_0$$ là nghiệm dương của phương trình
$$H = vt + \frac{at^2}{2}, \qquad t_0 = \frac{-v + \sqrt{v^2 + 2aH}}{a}.$$
(Đây là thời gian bay trong trường hợp động cơ phụ được bật ngay từ đầu.)

Cần tìm giá trị nhỏ nhất của hàm số $$A = A(t)$$ $$(*)$$ xác định trên đoạn $$[0, t_0]$$.

1) $$k_2 - \frac{ak_1}{2v} < 0$$. Đỉnh của parabol $$A = A(t)$$ có hoành độ
$$t^* = \frac{k_1}{2\left(k_2 - \frac{ak_1}{2v}\right)} < 0.$$
Parabol nằm như chỉ ra trên Hình 4. Giá trị nhỏ nhất đạt được tại $$t = t_0$$.

2) $$k_2 - \frac{ak_1}{2v} = 0$$; $$A = -k_1 t + \frac{k_1 H}{v}$$. Giá trị nhỏ nhất đạt được tại $$t = t_0$$ (Hình 5).

3) $$k_2 - \frac{ak_1}{2v} > 0$$. Hoành độ đỉnh của parabol
$$t^* = \frac{vk_1}{2vk_2 - ak_1} > 0.$$

![Hình 20: Parabol A(t) quay bề lõm lên trên với đỉnh t* nằm trong [0, t0], giá trị nhỏ nhất tại t = t*](/public/kvant/1971-09/figures/scan-0046.jpg)

![Hình 21: Parabol A(t) quay bề lõm lên trên với đỉnh t* > t0, giá trị nhỏ nhất tại t = t0](/public/kvant/1971-09/figures/scan-0046.jpg)

Nếu $$t^* \le t_0$$ thì giá trị nhỏ nhất đạt được tại $$t = t^*$$ (Hình 6).

Nếu $$t^* \ge t_0$$ thì giá trị nhỏ nhất đạt được tại $$t = t_0$$ (Hình 7).

**Đáp số:** Nếu $$2vk_2 - ak_1 > 0$$ và
$$\frac{vk_1}{2vk_2 - ak_1} \le \frac{-v + \sqrt{v^2 + 2aH}}{a},$$
thì
$$t = \frac{vk_1}{2vk_2 - ak_1}.$$

Nếu $$2vk_2 - ak_1 \le 0$$ hoặc $$2vk_2 - ak_1 > 0$$ và
$$\frac{vk_1}{2vk_2 - ak_1} > \frac{-v + \sqrt{v^2 + 2aH}}{a},$$
thì
$$t = \frac{-v + \sqrt{v^2 + 2aH}}{a}.$$

**Bài tập**

1. Hãy chỉ ra các điều kiện để cả hai nghiệm của tam thức $$f(x) = ax^2 + bx + c$$ đều nhỏ hơn số $$\alpha$$ cho trước.

2. Hãy chỉ ra các điều kiện để số $$\alpha$$ cho trước nằm giữa hai nghiệm của tam thức $$f(x) = ax^2 + bx + c$$.

3. *(MGU, phân ban Ngôn ngữ học cấu trúc, 1968).* Tìm tất cả các giá trị của tham số $$b$$ để cả hai nghiệm của phương trình bậc hai $$x^2 - 2bx - 1 = 0$$ đều thực và có giá trị tuyệt đối không vượt quá 2.

4. *(MGU, khoa Vật lý, 1965).* Tìm tất cả các giá trị của $$a$$ để các nghiệm của phương trình $$x^2 + x + a = 0$$ đều thực và lớn hơn $$a$$.

5. *(MGU, phân ban Sinh học, 1969).* Tìm tất cả các giá trị của $$a$$ để hệ phương trình
$$\begin{cases} x^2 + y^2 = a, \\ x - y = a \end{cases}$$
có nghiệm duy nhất.

6. Bán kính đáy của một hình nón tròn xoay bằng $$R$$, chiều cao bằng $$H$$. Hãy xác định chiều cao của hình trụ nội tiếp hình nón đó và có diện tích xung quanh lớn nhất.

7. *(MGU, phân ban Ngôn ngữ học cấu trúc, 1969).* Hãy chỉ ra tất cả các nghiệm của phương trình $$x^2 + 1 = \cos x$$.

8. *(MGU, khoa Vật lý, 1964).* Tìm tất cả các giá trị của $$m$$ để biểu thức $$x^2 + mx + m^2 + 6m$$ âm với mọi $$x$$ thỏa mãn bất đẳng thức $$1 < x < 2$$.

9. *(MGU, khoa Vật lý, 1963).* Một viên đạn được bắn từ khẩu pháo dưới góc $$\alpha$$ so với phương ngang với vận tốc $$v_0$$. Tại điểm cao nhất của quỹ đạo, viên đạn vỡ thành hai mảnh có khối lượng bằng nhau, trong đó vận tốc của các mảnh ngay sau khi nổ đều nằm ngang và thuộc mặt phẳng quỹ đạo. Một nửa viên đạn rơi cách nơi bắn một khoảng $$S$$. Hãy xác định vị trí rơi của nửa viên đạn thứ hai nếu biết rằng nó rơi xa hơn nửa thứ nhất. Coi rằng viên đạn bay trong chân không.

## Động học {#bai-16}

*I. A. Zaitsev · Thực hành cho thí sinh · Trang 47–51*

Bạn giải các bài toán động học như thế nào? Bạn nhớ được bao nhiêu công thức? 5? 10? 15? Rất thường xuyên, việc giải bài bắt đầu bằng việc viết ra một loạt công thức — công thức quãng đường đi được trong giây thứ $$n$$, công thức tỉ số quãng đường đi được trong những khoảng thời gian liên tiếp, công thức hiệu bình phương vận tốc của vật, v.v. Sau đó người ta cố gắng thế chúng vào nhau, chia, nhân... Đôi khi bằng cách đó cũng tìm ra đáp số. Nhưng phần lớn các bài toán động học trở thành một rào cản không thể vượt qua. Đây có lẽ là một trong những phần khó nhất đối với thí sinh. Dù lẽ ra nó phải là một trong những phần đơn giản nhất. Ta hãy cùng tìm hiểu nhé.

Trước hết, ta nói về chuyển động thẳng của một vật. Nếu chọn đường thẳng mà vật chuyển động dọc theo làm trục tọa độ $$OX$$ (điểm $$O$$ là gốc tọa độ), thì vị trí của vật được xác định bởi tọa độ $$x$$ của nó. Khi chuyển động với gia tốc không đổi, tọa độ của vật thay đổi theo thời gian theo quy luật
$$x = x_0 + v_0 t + \frac{at^2}{2}, \qquad (*)$$
trong đó $$x_0$$ là tọa độ ban đầu của vật (tại $$t = 0$$), $$v_0$$ là vận tốc ban đầu và $$a$$ là gia tốc. Phương trình $$(*)$$ chính là phương trình động học của chuyển động của vật. Dĩ nhiên, phương trình $$(*)$$ là hình chiếu lên trục $$x$$ của phương trình véc-tơ cho bán kính-véc-tơ $$\vec{r}$$ xác định vị trí khối tâm của vật (Hình 1). Do đó, hình chiếu lên trục $$OX$$ của những đại lượng véc-tơ nào cùng hướng với trục $$OX$$ thì dương, còn ngược hướng thì âm. Cần tính đến điều này khi thay các đại lượng đó vào phương trình $$(*)$$.

![Hình 22: Trục tọa độ OX với gốc O, tọa độ x0, x và các véc-tơ r0, v0, a](/public/kvant/1971-09/figures/scan-0047.jpg)

Nhấn mạnh thêm một lần nữa: phương trình $$(*)$$ là phương trình cho tọa độ của vật, chứ không phải cho quãng đường mà vật đi được. Quãng đường là một đại lượng vô hướng dương không thể giảm đi. Trong khi đó, tọa độ của vật có thể biến thiên tùy ý. Chẳng hạn, nếu $$v_0$$ dương và $$a = -a_0$$ âm (véc-tơ vận tốc $$\vec{v}_0$$ hướng cùng chiều trục $$OX$$, còn véc-tơ gia tốc $$\vec{a}$$ hướng ngược chiều), thì ban đầu tọa độ của vật tăng lên, rồi sau đó giảm xuống. Điều này thấy ngay trên đồ thị biểu diễn sự phụ thuộc của $$x$$ vào $$t$$ (Hình 2). Sau một khoảng thời gian kể từ lúc bắt đầu chuyển động, tọa độ sẽ trở nên âm. Chỉ trong trường hợp vật chuyển động theo một chiều duy nhất thì quãng đường vật đi được mới bằng giá trị tuyệt đối của độ biến thiên tọa độ. Do đó, nếu cần tìm quãng đường đi được trong một khoảng thời gian nào đó, ta phải chia chuyển động thành các đoạn mà vật chuyển động theo một chiều, tìm độ biến thiên tọa độ trên từng đoạn rồi cộng các giá trị tuyệt đối của chúng lại. Nhưng ta không cần làm vậy nếu chỉ quan tâm đến các đại lượng khác — tọa độ, thời gian, vận tốc và gia tốc. Chỉ cần sử dụng phương trình động học của chuyển động $$(*)$$.

Ta hãy giải bài toán sau bằng phương trình đó.

**Bài toán 1.** Một hòn đá được ném thẳng đứng lên trên. Sau bao lâu nó sẽ rơi xuống mặt đất?

Chọn trục tọa độ hướng thẳng đứng lên trên, với gốc tọa độ gắn với mặt đất. Trong trường hợp này $$x_0 = 0$$, $$v_0 > 0$$ và $$a = -g < 0$$. Do đó
$$x = v_0 t - \frac{gt^2}{2}. \qquad (1)$$

Tại thời điểm rơi xuống mặt đất, $$x = 0$$. Thay giá trị này của $$x$$ vào phương trình động học của hòn đá $$(1)$$, ta được phương trình
$$gt^2 - 2v_0 t = 0,$$
giải ra ta tìm được
$$t_1 = 0, \qquad t_2 = \frac{2v_0}{g}.$$

![Hình 23: Đồ thị tọa độ x theo thời gian t có dạng parabol x = x0 + v0 t - a0 t²/2](/public/kvant/1971-09/figures/scan-0048.jpg)

Giá trị $$t_1 = 0$$ ứng với thời điểm ném hòn đá; $$t_2$$ là thời gian chuyển động của hòn đá.

Tất nhiên, phương trình chuyển động xác định tọa độ của vật tại mọi thời điểm. Sử dụng điều này, chẳng hạn hãy tìm thời điểm mà hòn đá ở độ cao $$h$$. Thay $$x = h$$ vào phương trình chuyển động, ta được
$$h = v_0 t - \frac{gt^2}{2}.$$
Từ đó
$$t_1 = \frac{v_0 - \sqrt{v_0^2 - 2gh}}{g},$$
$$t_2 = \frac{v_0 + \sqrt{v_0^2 - 2gh}}{g}.$$

Vật ở độ cao $$h$$ hai lần — vào thời điểm $$t_1$$ khi đi lên và thời điểm $$t_2$$ khi đi xuống (tất nhiên $$2gh \le v_0^2$$, vì độ cao cực đại mà vật lên tới là $$h_{\max} = \frac{v_0^2}{2g}$$).

Thường ta cần biết vận tốc của vật ở các thời điểm khác nhau. Vì $$\vec{v} = \vec{v}_0 + \vec{a}t$$, nên đối với hình chiếu của vận tốc lên trục $$OX$$ ta có
$$v_x = v_0 + at. \qquad (**)$$

Đây là phương trình động học thứ hai của chuyển động — phương trình vận tốc. Dĩ nhiên nó cũng đúng trong suốt thời gian chuyển động của vật, miễn là gia tốc $$a$$ không đổi.

Chẳng hạn, hãy tìm vận tốc của hòn đá vào thời điểm rơi xuống đất. Trong trường hợp này $$a = -g$$, $$t = t_2 = \frac{2v_0}{g}$$. Do đó
$$v(t_2) = v_0 - g \frac{2v_0}{g} = -v_0,$$
tức là vào thời điểm rơi xuống đất, vận tốc của hòn đá có độ lớn bằng vận tốc ban đầu nhưng ngược hướng.

Phương trình $$(**)$$ cho phép dễ dàng tìm thời gian đi lên $$t_{\text{l}}$$ của hòn đá. Vì tại điểm cao nhất vận tốc của hòn đá bằng không nên
$$0 = v_0 - g t_{\text{l}}.$$
Từ đó $$t_{\text{l}} = \frac{v_0}{g}$$. Thời gian đi lên bằng một nửa thời gian bay.

Ta thấy rằng hai phương trình — cho tọa độ và cho vận tốc — cho phép trả lời mọi câu hỏi liên quan đến chuyển động của hòn đá. Chính chúng là những phương trình bạn luôn phải ghi nhớ.

Ta hãy giải thêm một bài toán nữa.

**Bài toán 2.** Một vật rơi tự do trong giây cuối cùng đi được $$\frac{1}{3}$$ quãng đường của mình. Hỏi vật đã rơi trong bao nhiêu giây ($$n$$) và từ độ cao nào ($$h$$)?

Lấy gốc tọa độ tại điểm thả vật và hướng trục tọa độ thẳng đứng xuống dưới. Khi đó tọa độ của vật phụ thuộc vào thời gian theo quy luật
$$x = \frac{gt^2}{2}$$
($$v_0 = 0$$, $$x_0 = 0$$, $$a = g$$). Nếu vật rơi trong $$n$$ giây thì thời gian rơi là $$n \cdot \tau$$ ($$\tau = 1\ \text{giây}$$), và
$$h = \frac{gn^2 \tau^2}{2}. \qquad (1)$$

Sau thời gian $$(n - 1)\tau$$ kể từ lúc bắt đầu chuyển động, tọa độ của vật bằng $$\frac{2}{3}h$$. Do đó
$$\frac{2}{3}h = \frac{g(n - 1)^2 \tau^2}{2}. \qquad (2)$$

Giải hệ phương trình $$(1)$$ và $$(2)$$, ta tìm được
$$n = \frac{\sqrt{3}}{\sqrt{3} - \sqrt{2}} \approx 5{,}45, \qquad h \approx 145\ \text{m}.$$

Ta cũng có thể chọn một hệ tọa độ khác, chẳng hạn gắn với mặt đất và hướng trục tọa độ thẳng đứng lên trên. Khi đó phương trình chuyển động của vật sẽ là:
$$x = h - \frac{gt^2}{2} \qquad (x_0 = h, \quad v_0 = 0, \quad a = -g).$$
Ở đây tại $$t = n\tau$$ thì $$x = 0$$, còn tại $$t = (n - 1)\tau$$ thì $$x = \frac{1}{3}h$$.

Cũng có thể chọn thêm một hệ tọa độ nữa — với gốc tại điểm thả vật và trục hướng lên trên. Trong hệ này
$$x = -\frac{gt^2}{2};$$
tại $$t = n\tau$$ thì $$x = -h$$, còn tại $$t = (n - 1)\tau$$ thì $$x = -\frac{2}{3}h$$.

Trong bài toán này, việc chọn hệ tọa độ không quá quan trọng, nhưng nhiều khi nhờ chọn khéo hệ tọa độ mà lời giải đơn giản đi rất nhiều.

Chẳng hạn, ta hãy giải bài toán sau.

**Bài toán 3.** Hai giọt nước mưa rời khỏi mái nhà cách nhau một khoảng thời gian $$\tau$$ bằng bao nhiêu, nếu sau thời gian $$t_0$$ kể từ khi giọt thứ hai bắt đầu rơi thì khoảng cách giữa hai giọt bằng $$l$$?

Dĩ nhiên, có thể giải bài toán này trong hệ tọa độ gắn với mái nhà (bạn hãy tự làm).

Nhưng tiện hơn cả là chuyển sang hệ tọa độ gắn với giọt thứ hai. Vì hai giọt rơi với cùng một gia tốc đối với Trái Đất nên gia tốc tương đối của chúng bằng không: hai giọt chuyển động đều đối với nhau. Vận tốc tương đối của chúng bằng vận tốc của giọt thứ nhất đối với Trái Đất tại thời điểm giọt thứ hai rời mái nhà: $$v_0 = g\tau$$. Phương trình chuyển động của giọt thứ nhất trong hệ tọa độ gắn với giọt thứ hai có dạng:
$$x = v_0 t + x_0,$$
trong đó $$x_0 = \frac{g\tau^2}{2}$$. Tại $$t = t_0$$ thì $$x = l$$, tức là
$$l = g\tau t_0 + \frac{g\tau^2}{2}.$$

Giải phương trình này, ta thu được đáp số:
$$\tau = \sqrt{t_0^2 + \frac{l}{g}} - t_0.$$

Ta giải thêm một bài toán nữa.

**Bài toán 4.** Một viên đạn nổ tại một điểm nào đó trên quỹ đạo. Sau một khoảng thời gian $$t$$ kể từ khi nổ, các mảnh đạn sẽ nằm trên mặt nào?

Trong hệ tọa độ gắn với điểm nổ của viên đạn và chuyển động với cùng vận tốc như viên đạn và cùng gia tốc đối với Trái Đất, các mảnh đạn chuyển động thẳng đều. Vì vậy sau thời gian $$t$$, mỗi mảnh đều cách điểm nổ một khoảng $$v_0 t$$ ($$v_0$$ là vận tốc các mảnh trong hệ tọa độ của ta), tức là tất cả chúng sẽ nằm trên mặt cầu bán kính $$v_0 t$$ có tâm tại điểm nổ của viên đạn.

Hãy thử giải bài toán này trong hệ tọa độ gắn với Trái Đất.

Cuối cùng, ta xét trường hợp vật chuyển động theo quỹ đạo cong phẳng với gia tốc không đổi $$\vec{a}$$. Trong trường hợp này, bằng cách chiếu vận tốc $$\vec{v}_0$$ và gia tốc $$\vec{a}$$ của vật lên hai phương vuông góc với nhau — các trục $$OX$$ và $$OY$$ — ta thu được hai phương trình chuyển động cùng dạng:
$$x = x_0 + v_{0x} t + \frac{a_x t^2}{2},$$
$$y = y_0 + v_{0y} t + \frac{a_y t^2}{2},$$
và hai phương trình cho vận tốc $$v$$ của vật:
$$v_x = v_{0x} + a_x t, \qquad v_y = v_{0y} + a_y t.$$
(Nếu quỹ đạo chuyển động của vật không nằm trong một mặt phẳng thì ta phải viết ba phương trình.)

Ta hãy dùng các phương trình này để giải bài toán sau.

**Bài toán 5.** Một máy bay bay ngang ở độ cao $$h$$ với vận tốc $$v_0$$. Phi công cần thả bom trúng mục tiêu nằm phía trước máy bay. Hỏi vào thời điểm thả bom, phi công phải nhìn mục tiêu dưới góc $$\alpha$$ bằng bao nhiêu so với phương ngang?

Chọn hệ tọa độ cố định đối với Trái Đất có gốc tọa độ tại vị trí của máy bay vào thời điểm thả bom (Hình 3). Vận tốc ban đầu của bom bằng $$\vec{v}_0$$ và nằm ngang, còn gia tốc $$\vec{a} = \vec{g}$$ hướng dọc theo trục $$y$$. Do đó
$$x = v_0 t,$$
$$y = \frac{gt^2}{2}.$$

![Hình 24: Máy bay bay ngang ở độ cao h với vận tốc v0 thả bom trúng mục tiêu thấy dưới góc α](/public/kvant/1971-09/figures/scan-0050.jpg)

![Hình 25: Hòn đá ném ngang từ sườn dốc nghiêng góc α trong hệ trục tọa độ gắn với mặt dốc](/public/kvant/1971-09/figures/scan-0050.jpg)

Vào thời điểm $$t_0$$ bom chạm đất, trong hệ tọa độ đã chọn $$x = S$$ và $$y = h$$ (xem Hình 3; bản in gốc ghi nhầm Hình 4), do đó
$$S = v_0 t_0,$$
$$h = \frac{gt_0^2}{2}.$$
Khử $$t_0$$, ta được
$$S = v_0 \sqrt{\frac{2h}{g}},$$
$$\operatorname{tg} \alpha = \frac{h}{S} = \frac{1}{v_0} \sqrt{\frac{gh}{2}}.$$

Ta giải thêm một bài toán nữa.

**Bài toán 6.** Một hòn đá được ném ngang với vận tốc $$v_0$$ từ một ngọn núi có độ dốc bằng $$\alpha$$. Hòn đá sẽ rơi xuống mặt đất cách điểm ném một khoảng $$L$$ bằng bao nhiêu?

![Hình 26: Hòn đá ném ngang từ sườn dốc nghiêng góc α trong hệ trục tọa độ ngang–dọc](/public/kvant/1971-09/figures/scan-0051.jpg)

![Hình 27: Hai ô tô đi qua ngã tư tạo nhau góc α với vận tốc v1 và v2](/public/kvant/1971-09/figures/scan-0051.jpg)

Trong hệ tọa độ biểu diễn trên Hình 5 (bản in gốc ghi nhầm Hình 4), vị trí của hòn đá tại thời điểm $$t$$ được xác định bởi các tọa độ
$$x = v_0 t, \qquad y = \frac{gt^2}{2}.$$

Tại thời điểm $$t_0$$ rơi xuống đất, $$x = L \cos \alpha$$ và $$y = L \sin \alpha$$, tức là
$$L \cos \alpha = v_0 t_0,$$
$$L \sin \alpha = \frac{gt_0^2}{2}.$$
Từ đó
$$L = \frac{2 v_0^2 \sin \alpha}{g \cos^2 \alpha}.$$

Cũng có thể chọn một hệ tọa độ khác, chẳng hạn như chỉ ra trên Hình 4 (bản in gốc ghi nhầm Hình 5). Đôi khi điều này khá thuận tiện. Trong hệ tọa độ đó:
$$v_{0x} = v_0 \cos \alpha, \qquad v_{0y} = v_0 \sin \alpha,$$
$$a_x = g \sin \alpha \qquad \text{và} \qquad a_y = -g \cos \alpha.$$
Do đó
$$x = v_0 \cos \alpha \cdot t + \frac{g \sin \alpha \cdot t^2}{2},$$
$$y = v_0 \sin \alpha \cdot t - \frac{g \cos \alpha \cdot t^2}{2}.$$
Thay các giá trị $$x$$ và $$y$$ tại $$t = t_0$$ ($$x = L$$, $$y = 0$$) vào các phương trình này và giải đồng thời, ta tìm được đáp số.

**Bài tập**

1. Một hòn đá rơi tự do từ độ cao $$h$$. Trong bao lâu nó đi hết mét cuối cùng của quãng đường?

2. Một hòn đá được ném thẳng đứng lên trên, đi qua độ cao $$h$$ hai lần cách nhau một khoảng thời gian $$\tau$$. Hòn đá được ném với vận tốc ban đầu bằng bao nhiêu?

3. Một hòn đá được ném thẳng đứng lên trên với vận tốc $$v_0$$ từ độ cao $$h$$ so với mặt đất. Cùng lúc đó, từ mặt đất người ta ném thẳng đứng một hòn đá khác với vận tốc $$u_0$$. Sau bao lâu hai hòn đá ở cùng một độ cao? Độ cao đó bằng bao nhiêu?

4. Một mục tiêu ở trên đỉnh đồi được nhìn thấy dưới góc $$\alpha$$ so với phương ngang từ nơi đặt khẩu pháo. Nòng pháo phải hướng góc bao nhiêu so với phương ngang để bắn trúng mục tiêu, nếu vận tốc ban đầu của đạn là $$v_0$$ và chiều cao của đồi là $$h$$?

5. Ném một hòn đá xuống sông. Hình ảnh các gợn sóng sẽ như thế nào? Hãy vẽ nó.

6. Hai ô tô đồng thời đi qua một ngã tư và chạy theo hai con đường tạo với nhau góc $$\alpha$$ (Hình 6). Vận tốc của hai ô tô là $$v_1$$ và $$v_2$$. Sau bao lâu khoảng cách giữa hai ô tô bằng $$l$$?

*Hướng dẫn.* Thuận tiện nhất là chọn hệ tọa độ gắn với một trong hai ô tô. Trong hệ này, vận tốc của ô tô thứ hai là không đổi và bằng
$$\vec{v}_{\text{tđ}} = \vec{v}_2 + (-\vec{v}_1).$$

## Ghi chép toán học – cờ vua {#bai-17}

*E. Ya. Gik · Toán học và cờ vua · Trang 52–55*

![Hình 28: Tranh minh họa quân mã cờ vua phi nước đại](/public/kvant/1971-09/figures/scan-0052.jpg)

### Con ngựa của Attila

Chẳng cần phải là kỳ thủ mới biết quân cờ nào kỳ diệu nhất. Dĩ nhiên đó là quân mã. Không phải ngẫu nhiên mà cụm từ «nước đi của mã» đã trở thành thành ngữ quen thuộc trong đời sống hàng ngày của chúng ta. Còn đại kiện tướng hóm hỉnh S. Tartakower thì khẳng định thẳng rằng «toàn bộ ván cờ chỉ là một nước đi của mã được ngụy trang». Chính vì thế, khi chuyển từ bàn cờ sang các quân cờ, trước hết ta muốn dừng lại ở những bài toán có sự tham gia của quân mã.

Chắc chắn bài toán khó nhất và thú vị nhất trong số đó là bài toán nổi tiếng mang tên «Hành trình của mã».

*Cần đi quân mã qua tất cả các ô của bàn cờ vua sao cho không dừng lại hai lần ở bất kỳ ô nào.*

Trước đây bài toán này đã thu hút sự chú ý nghiêm túc của những nhà toán học lỗi lạc như Euler, De Moivre, Vandermonde, Hamilton. Người đầu tiên nghiên cứu sâu bài toán này là nhà toán học vĩ đại Euler, vì thế nó thường mang tên ông. Ban đầu chính Euler tin rằng bài toán không có lời giải, và mãi về sau ông mới xử lý vấn đề này bằng toán học.

Tuy nhiên, cho đến nay người ta vẫn chưa tìm được phương pháp tổng quát để giải cũng như xác định chính xác số lượng lời giải. Người ta mới chỉ chứng minh được rằng con số đó vượt quá 31 triệu và không lớn hơn $$C_{168}^{63}$$ (số tổ hợp chập 63 của 168 phần tử, gồm một trăm chữ số).

Ngay từ thời Euler người ta đã biết cái gọi là «hành trình mã tách đôi». Phương pháp này nằm ở việc tìm một hành trình trên một nửa bàn cờ, nhân đôi nó một cách đối xứng rồi nối hai hành trình lại với nhau (Hình 1).

![Hình 29: Hành trình mã tách đôi đối xứng trên bàn cờ 8×8 theo Euler](/public/kvant/1971-09/figures/scan-0052.jpg)

Hành trình nêu ra là khép kín — từ ô cuối e4, quân mã chỉ cần một nước đi là quay trở về ô xuất phát c5. Từ điều này suy ra sự tồn tại của lời giải đối với mọi ô xuất phát bất kỳ.

Nhiều tác giả vẽ sơ đồ «hành trình của mã» đã cố gắng đưa yếu tố thẩm mỹ vào công việc của mình hết mức có thể và đã đạt được những kết quả khá thú vị. Dưới đây là bốn ví dụ tiêu biểu nhất thuộc loại này (Hình 2a, b, c). Hình thứ nhất vẽ một cây thánh giá, hình thứ hai — chữ *N* (Napoleon), đồ thị của tác giả thứ ba gợi nhớ một chiếc bình hoa, còn ví dụ cuối cùng mô tả mặt trong của một bông hoa có các phần sắp xếp hết sức đối xứng (hình vẽ trên trang bìa; nhân tiện, hành trình của mã ở đó không khép kín).

![Hình 30: Sơ đồ hành trình mã tạo thành hình cây thánh giá (Hình 2a)](/public/kvant/1971-09/figures/scan-0053.jpg)

![Hình 31: Sơ đồ hành trình mã tạo thành hình chữ N — Napoleon (Hình 2b)](/public/kvant/1971-09/figures/scan-0053.jpg)

![Hình 32: Sơ đồ hành trình mã tạo thành hình chiếc bình hoa (Hình 2c)](/public/kvant/1971-09/figures/scan-0053.jpg)

Như đã nói, hiện vẫn chưa tìm thấy thuật toán tổng quát cho «hành trình của mã». Tuy nhiên, trong thực hành quy tắc sau đây luôn phát huy tác dụng, dù chưa được chứng minh về mặt lý thuyết:

*Mỗi lần nên đặt quân mã vào ô mà từ đó nó có thể thực hiện ít bước nhảy nhất đến các ô chưa đi qua; nếu có nhiều ô như vậy thì được phép chọn bất kỳ ô nào.*

Việc áp dụng quy tắc này trong thực tế hiệu quả đến mức nhờ nó quân mã có thể đi khắp bàn cờ ngay cả khi vài nước đi đầu tiên được thực hiện tùy ý. Chẳng hạn, trên Hình 3 quân mã đã thực hiện 40 nước đi (các số trong ô tương ứng với thứ tự nước đi). Trong tình huống khá khó khăn này, nhờ sử dụng quy tắc đã nêu, quân mã vẫn có thể kết thúc hành trình một cách tốt đẹp. Từ ô 40, nó có thể đi (ngoài ô 41) đến các ô 43, 45, 49 và 59 (Hình 4). Trong đó ô 43 «nối» với ba ô tự do: 42, 44 và 60. Từ mỗi ô 45, 49 và 59 cũng có thể đi ba nước. Riêng ô 41 chỉ có hai lối thoát tự do là 42 và 48; chính điều đó giải thích việc chọn ô 41.

![Hình 33: Bàn cờ ghi 40 nước đi đầu tiên của hành trình mã](/public/kvant/1971-09/figures/scan-0053.jpg)

![Hình 34: Bàn cờ hoàn thiện toàn bộ 64 nước đi của hành trình mã](/public/kvant/1971-09/figures/scan-0053.jpg)

![Hình 35: Hành trình mã tạo thành hình vuông ma thuật của K. Janisz với tổng mỗi hàng và cột bằng 260](/public/kvant/1971-09/figures/scan-0053.jpg)

Ở nước đi tiếp theo nảy sinh câu hỏi giữa hai ô 42 và 48. Trong đó ô thứ hai nối với bốn ô tự do, còn ô thứ nhất chỉ nối với một ô — ô 43. Từ ô 43, quân mã chọn giữa hai ô 44 và 60, mà mỗi ô lại nối với ba ô tự do. Không vi phạm quy tắc, có thể chọn bất kỳ ô nào (chúng tôi đề nghị chọn ô 44). Tiếp tục tiến theo cách đó, cuối cùng quân mã đến được ô 64 (Hình 4).

Để chỉ ra thêm một lời giải ấn tượng nữa của bài toán, ta xin đi chệch đề một chút.

*Một hình vuông kích thước $$n \times n$$ được điền các số từ 1 đến $$n^2$$ gọi là hình vuông ma thuật (hay ma phương) nếu tổng các số nằm trong mỗi cột và mỗi hàng của nó đều bằng nhau.*

Tuy những hình vuông như vậy không có ứng dụng thực tiễn trực tiếp, nhưng chúng vẫn là những đối tượng toán học khá thú vị và đã có không ít sách viết về chúng. Bây giờ hãy nhìn vào một «hành trình của mã» nữa (Hình 5), do kỳ thủ người Nga nổi tiếng K. Janisz nghĩ ra khoảng một trăm năm trước. Dễ dàng kiểm chứng rằng hình vuông này là ma phương, và tất cả các tổng nói trên đều bằng 260. «Hành trình mã ma thuật» nêu trên có thể xếp vào loại đặc biệt thú vị, vì nó không chỉ có tính chất vừa nói. Cấu trúc của nó đối xứng đến mức khi xoay bàn cờ đi $$180^\circ$$, nửa thứ nhất (các ô 1–32) biến thành nửa thứ hai (các ô 33–64). Thật thú vị là một «hành trình của mã» như vậy đã dẫn N. Rudin tới giả thuyết cho rằng cờ vua bắt nguồn từ các hình vuông ma thuật (chú thích của tác giả: xem chi tiết hơn về giả thuyết này trong sách của N. Rudin, «Từ hình vuông ma thuật đến cờ vua», Moskva, «Prosveshcheniye», 1969).

Một mối quan tâm đặc biệt khác là «hành trình của mã» khép kín. Ta hãy chứng minh rằng trên bàn cờ kích thước $$4 \times n$$, với $$n$$ là số tự nhiên bất kỳ (Hình 6), không tồn tại hành trình khép kín (lời giải thông thường thì có, chẳng hạn khi $$n = 3$$).

![Hình 36: Bàn cờ kích thước 4×n dùng để chứng minh không tồn tại hành trình mã khép kín](/public/kvant/1971-09/figures/scan-0054.jpg)

Giả sử ngược lại, tức là tồn tại hành trình đi hết bàn cờ. Quân mã chỉ có thể đi vào các ô biên từ các ô giữa (ta gọi các ô biên là những ô nằm trên hàng ngang trên cùng và dưới cùng, còn các ô giữa là những ô còn lại). Nếu quân mã đã đi qua tất cả các ô thỏa mãn điều kiện bài toán thì có $$2n$$ nước đi được thực hiện từ các ô biên sang các ô giữa. Khi đó $$2n$$ nước đi còn lại nó phải thực hiện từ các ô giữa sang các ô biên. Sau mỗi nước đi, màu của ô mà quân mã đứng đều thay đổi, do đó tất cả các ô của các hàng biên phải có cùng một màu, còn các ô giữa — có màu khác. Mâu thuẫn.

Kết thúc phần bàn về bài toán hành trình của mã, ta nhận xét rằng nó là một trường hợp riêng của một bài toán toán học quan trọng là tìm cái gọi là đường đi Hamilton trong một đồ thị đối xứng (chú thích của tác giả: xem Berge, «Lý thuyết đồ thị và ứng dụng của nó», IL, Moskva, 1962). Chính điều này có lẽ giải thích sức hấp dẫn đặc biệt của nó đối với các nhà toán học.

Ta xét thêm một bài toán khác về quân mã.

*Giả sử trên bàn cờ có một quân mã trắng và một quân vua đen, đồng thời quy định một số ô «bị cháy» (trên Hình 7 chúng được tô mực đen/xanh sẫm). Cần đưa quân mã tới ô có vua, rồi sau đó quay về ô ban đầu, sao cho dọc đường không được bước vào các ô «bị cháy» cũng như các ô đã đi qua.*

![Hình 37: Bàn cờ bài toán con ngựa của Attila với các ô bị cháy được tô màu](/public/kvant/1971-09/figures/scan-0055.jpg)

![Hình 38: Tàn cuộc vua và mã minh họa tính chẵn lẻ màu ô (Hình 8)](/public/kvant/1971-09/figures/scan-0055.jpg)

![Hình 39: Thế cờ nghiên cứu của V. Chekhover năm 1937 — Trắng đi trước và thắng (Hình 9)](/public/kvant/1971-09/figures/scan-0055.jpg)

Bài toán này nổi tiếng với tên gọi «Bài toán về con ngựa của Attila». «Cỏ sẽ không mọc nơi ngựa ta đặt chân!» — thủ lĩnh người Hung khoe khoang, ám chỉ rằng đạo quân của hắn hủy diệt mọi sự sống trên đường đi. Những bài toán kiểu này xuất hiện khi tìm đường ra khỏi mê cung và được giải chi tiết trong nhiều cuốn sách về lý thuyết đồ thị. Trong ví dụ của chúng ta, con ngựa của Attila phải di chuyển như sau:

**Mg4–f6–e8–g7–e6–f8–g6–e7–c6–a5–b3–d2–b1–a3–b5–d6–f7–h6–g4.**

Việc quân mã ở mỗi nước đi đều đổi màu ô đóng vai trò không nhỏ, như ta đã có dịp thấy. Đây là một câu hỏi khác về chủ đề này.

*Liệu quân mã xuất phát từ a1 có thể đến h8 bằng cách bước vào mỗi ô của bàn cờ đúng một lần không?*

Tất nhiên câu trả lời là không. Ở mỗi nước đi lẻ, quân mã luôn đáp xuống ô trắng vì ô xuất phát là ô đen. Tuy nhiên số 63 (ở nước đi này quân mã phải đến ô h8) là số lẻ, trong khi ô h8 lại là ô đen. Bài toán rất đơn giản, nhưng thú vị là trong một ván cờ thực tế, kỳ thủ đôi khi phải giải những bài toán tương tự.

Chẳng hạn, hãy nhìn Hình 8. Trong tàn cuộc này, hòa cờ chỉ đạt được bằng nước đi **1. Vc1!**. Giờ đây vua trắng sẽ di chuyển từ c1 sang c2 và ngược lại, mỗi lần chiếm ô cùng màu với quân mã. Ngược lại (1. Vc2) vua trắng sẽ dễ dàng bị đẩy lùi. Mã đen đến d3 đúng lúc vua trắng đứng ở c2. Sau đó ô c1 không còn với tới được, vua đen thoát khỏi thế giam và tốt phong hậu. Sự tương tự giữa bài toán cờ vua này với bài toán toán học ở trên là rõ ràng.

Để kết thúc, ta xét một ví dụ cờ vua khác phức tạp hơn. Trên Hình 9, cơ sở của thế cờ nghiên cứu sắc sảo (V. Chekhover, 1937. Trắng đi trước và thắng) cũng dựa trên tính chất quân mã đổi màu ô sau mỗi nước đi.

Con đường chiến thắng chỉ có một: dùng vua tiêu diệt mã đen h8 rồi phong hậu con tốt, vì các quân còn lại của Trắng đều bị kiềm chế. Tuy nhiên các ô trắng đối với vua đều bị «gài mìn» — tượng f1 sẽ lùi chiếu rồi tiếp theo là f2–f1H. Nỗ lực đi thẳng không mang lại kết quả gì: 1. Vb2 Mf7 2. Vc3 Mh8 3. Vd4 Mf7 (khống chế ô e5) 4. Vc5 Mh8 5. Vd6 Mg6! (khống chế các ô e5 và e7) hoặc 4. Ve3 Mh8 5. Vf4 Mf7! (khống chế các ô e5 và g5). Cần thay đổi sự tương ứng về màu ô giữa vua và tượng. Trước hết, đi theo các ô đen, vua hướng về ô trắng an toàn duy nhất — ô a8, rồi sau đó mới đột phá tới ô h8.

Lần sau chúng ta sẽ còn gặp lại các bài toán về quân mã, còn bây giờ xin đề xuất một số bài tập để bạn đọc tự giải.

1. Có một bàn cờ kích thước $$3 \times 3$$. Ở hai góc trên có hai quân mã đen, còn ở hai góc dưới có hai quân mã trắng (Hình 10). Chứng minh rằng cần thực hiện không ít hơn 16 nước đi để đổi chỗ hai quân mã trắng với hai quân mã đen.

![Hình 40: Bàn cờ 3×3 với hai mã đen ở hàng trên và hai mã trắng ở hàng dưới (Hình 10)](/public/kvant/1971-09/figures/scan-0055.jpg)

2. Chứng minh rằng có thể đi quân mã qua mỗi ô đúng một lần trên bàn cờ kích thước $$(4k + 1) \times (4k + 1)$$.

3. Có bao nhiêu cách xếp một quân mã trắng và một quân mã đen lên bàn cờ vua sao cho chúng không thể ăn nhau? Cũng câu hỏi đó cho bàn cờ $$m \times n$$.

4. Quân mã có thể đứng ở bao nhiêu ô khác nhau trên bàn cờ vô hạn sau khi thực hiện $$n$$ nước đi từ một ô cho trước?

5. Nước đi thông thường của quân mã là $$2 \times 1$$. Bây giờ xét nước đi của quân mã $$m \times n$$. Hai số $$m$$ và $$n$$ phải như thế nào để từ một ô cho trước, quân mã có thể đi đến mọi ô của bàn cờ vô hạn?

## Lịch sử phát minh tụ điện {#bai-18}

*A. K. Kikoin · Lịch sử vật lý · Trang 56*

Nửa đầu thế kỷ XVIII là thời kỳ tích lũy nhanh chóng các dữ kiện thực nghiệm về các hiện tượng điện. Chính vào thời gian này, chẳng hạn, người ta đã phát hiện ra rằng tồn tại hai loại điện.

Tuy nhiên, bản thân hiện tượng nhiễm điện của các vật và bản chất của điện vẫn hoàn toàn bí ẩn. Người ta thường cho rằng điện là một chất lỏng đặc biệt chứa trong mọi vật nhiễm điện. Còn sự giảm điện tích quan sát được một cách tự nhiên được giải thích là sự «bay hơi» của chất lỏng điện đó. Cũng tự nhiên như vậy là ý tưởng thử ngăn chặn sự «bay hơi» ấy bằng cách đặt vật nhiễm điện vào trong... một cái chai, và chọn nước làm vật nhiễm điện.

Chính thí nghiệm như vậy đã được viện trưởng một nhà thờ lớn ở Pomerania, Jürgen von Kleist, thực hiện vào năm 1745 (theo một số tài liệu khác, thí nghiệm được tiến hành nhằm tạo ra nước nhiễm điện được cho là có lợi cho sức khỏe). Ông đổ nước vào chai, đậy nút bần rồi cắm xuyên qua nút một thanh kim loại (nói đơn giản là một chiếc đinh) xuống nước. Sau khi nối đầu ngoài của thanh kim loại với một máy phát điện — thời đó là một quả cầu thủy tinh quay tròn có bàn tay người thí nghiệm cọ xát vào — Kleist truyền cho nước một điện tích đáng kể. Và rồi chuyện bất ngờ đã xảy ra. Khi một tay cầm chai, ông vô ý dùng tay kia chạm vào đầu đinh nhô ra khỏi nút, và lập tức cảm thấy ở hai tay và vai một cú giật cực mạnh làm tê dại cơ bắp. Quá sửng sốt trước chuyện vừa xảy ra, ông kể lại điều đó trong thư gửi một người bạn.

Do một sự trùng hợp ngẫu nhiên, gần như cùng thí nghiệm đó và gần như cùng thời điểm ấy cũng được giáo sư trường đại học ở thành phố Leiden (Hà Lan), Musschenbroek, tiến hành. Chỉ khác là thay vì chai dày, Musschenbroek dùng một lọ thủy tinh thành mỏng. Sau khi tích điện cho nước và một tay cầm lọ, ông cũng dùng tay kia chạm vào thanh kim loại dùng để dẫn điện tích vào nước. Khi ấy Musschenbroek cảm thấy một cú giật mạnh đến nỗi ở tay, vai và ngực khiến ông bất tỉnh và phải mất hai ngày mới hồi phục. Khi kể lại «cuộc phiêu lưu» này trong bức thư gửi một người bạn trao đổi thư từ ở Pháp, Musschenbroek nói thêm rằng ông sẽ không đồng ý lặp lại thí nghiệm ngay cả khi người ta hứa tặng ông cả vương quốc Pháp!

Ban đầu, các quan sát của Kleist và Musschenbroek được hiểu là biểu hiện của cái gọi là «điện sống», vì trong những thí nghiệm ấy bàn tay con người đóng vai trò rất quan trọng. Nhưng chẳng bao lâu sau, người ta hiểu rõ rằng bàn tay cầm lọ và chất lỏng nhiễm điện bên trong đóng vai trò là hai bản cực của tụ điện theo cách gọi ngày nay, và sẽ thu được một thiết bị còn hiệu quả hơn nếu phủ lên mặt ngoài và mặt trong thành lọ một lớp kim loại, chẳng hạn lá thiếc mỏng.

Thế là tụ điện đầu tiên ra đời, được nhà vật lý người Pháp Jean Nollet đặt tên là **lọ Leiden** — một cái tên vẫn chưa bị lãng quên cho tới ngày nay.

Có lẽ, tàn dư của những quan niệm ngây thơ thời ấy về điện và về nguồn gốc «trong chai» của tụ điện vẫn còn lại trong chính từ dùng để chỉ đặc trưng quan trọng nhất của tụ điện — **điện dung** (dung lượng).

## Người ta nhìn thấy điều vô hình như thế nào {#bai-19}

*V. A. Leshkovtsev · Điểm sách và thư mục · Trang 57–58*

Con người quen cực nhanh với những thành tựu kỳ diệu nhất của khoa học và kỹ thuật. Ngày nay liệu còn ai ngạc nhiên trước câu chuyện về tivi, máy bay phản lực hay vệ tinh nhân tạo của Trái Đất không? Ngay cả xe tự hành trên Mặt Trăng — tạo vật tuyệt vời ấy của khoa học hiện đại — cũng đã chiếm một vị trí bình thường trong trí tưởng tượng của chúng ta bên cạnh máy tính điện tử, nhà máy điện hạt nhân và cơ chế di truyền qua các thế hệ. Chúng ta đã quá quen với vô số khả năng tuyệt vời mà cuộc cách mạng khoa học – kỹ thuật hiện đại liên tục trao vào tay nhân loại. Hầu như chẳng còn gì có thể làm chúng ta ngạc nhiên nữa. Mà nhìn chung, điều đó không hay. Bởi không có sự ngạc nhiên thì không có sự hứng thú, mà không có hứng thú thì không có khát khao tìm hiểu thực sự, nghiên cứu và tự khám phá.

Nhưng hãy tạm gác thái độ «biết tuốt» đó sang một bên một phút và suy nghĩ về câu hỏi này. Nguyên tử gồm các electron và hạt nhân nguyên tử. Hạt nhân nguyên tử được tạo thành từ các proton và neutron. Kích thước của những hạt này là bao nhiêu? Bán kính của proton hay neutron vào cỡ $$10^{-13}\ \text{cm}$$. Do đó, nói thô sơ thì mỗi hạt này nằm gọn trong một thể tích cỡ $$10^{-38}\text{–}10^{-39}\ \text{cm}^3$$. Dấu chấm ở cuối câu trước có bán kính khoảng một phần tư milimét. Một quả cầu có bán kính đó sẽ có thể tích cỡ $$10^{-4}\ \text{cm}^3$$. Như vậy, bên trong nó có thể xếp vừa $$10^{35}$$ hạt cơ bản! Những hạt ấy phải nhỏ đến nhường nào mới có thể nằm gọn với số lượng khổng lồ như thế trong dấu chấm của chúng ta. Cả mắt thường lẫn kính hiển vi, dù có độ phóng đại mạnh nhất, đều không thể nhìn thấy chúng. Nhưng hẳn các bạn đều đã thấy trong sách giáo khoa và sách phổ biến khoa học những bức ảnh rõ nét về vết của những hạt như vậy. Chúng được chụp bằng buồng Wilson nổi tiếng. Hãy nhìn kỹ vào chúng, và một thế giới mới sẽ mở ra trước mắt bạn. Chẳng hạn, đây là những bức ảnh về vết do các electron để lại. Có những vết dài đi xuyên qua toàn bộ buồng, hơi uốn cong trong từ trường xuyên qua buồng. Những electron này có năng lượng lớn. Những vết khác ngắn hơn, uốn cong mạnh — các electron để lại chúng có năng lượng nhỏ. Một số vết dường như bị chẻ nhánh ở cuối — đó là do đã xảy ra va chạm với một nguyên tử, kết thúc bằng việc đánh bật một electron ra khỏi lớp vỏ của nó.

Bạn còn nhớ người ta đã phát hiện ra người vô hình — nhân vật trong cuốn tiểu thuyết cùng tên của Herbert Wells — như thế nào không? Những người truy đuổi đã nhìn thấy dấu chân trần xuất hiện nối tiếp nhau ngay trước mắt trên lớp tuyết mới rơi. Con người thì vô hình, nhưng dấu chân vẫn ở lại. Ở đây cũng vậy — các hạt vô hình, nhưng dấu vết công việc phá hủy của chúng vẫn hiện rõ.

Nhìn vào bức ảnh của một người xa lạ, ta hầu như chẳng biết gì nhiều về người đó. Có chăng ta đoán được giới tính và ước lượng sơ bộ tuổi tác. Bức ảnh không cho ta biết người ấy có trung thực không, có thích âm nhạc không, làm nghề gì, có con cái không và nếu có thì đối xử với chúng ra sao.

![Hình 41: Bìa cuốn sách «Cái vô hình để lại dấu vết» của I. Bekkerman](/public/kvant/1971-09/figures/scan-0057.jpg)

Khác hẳn như vậy là những bức ảnh về vết của các hạt cơ bản trong buồng Wilson. Nghiên cứu chúng, chúng ta có thể xác định chính xác bản chất của hạt, năng lượng, điện tích, đặc tính tương tác giữa chúng và các quá trình chuyển hóa lẫn nhau. Những bức ảnh đó là những tài liệu khoa học khách quan. Không phải vô cớ mà Ernest Rutherford đã đánh giá buồng Wilson như sau: «Đó là một thành tựu tuyệt vời, cho phép nhìn thấy tận từng chi tiết những gì xảy ra với các hạt khi chúng bay qua chất khí. Bất kỳ ai có chút ít trí tưởng tượng nào, khi xem các ảnh lập thể chụp vết của các hạt $$\alpha$$ nhanh, proton hay electron, đều không thể không thán phục sự hoàn hảo mà nhờ đó mọi chi tiết về cuộc đời ngắn ngủi nhưng đầy kịch tính của chúng đã được ghi lại. Buồng Wilson đã trở thành người trợ thủ vô giá trong vô số nghiên cứu đa dạng. Thiết bị này ở một mức độ nào đó giống như tòa án tối cao mà người làm thực nghiệm có thể hoàn toàn tin cậy. Không một ai, dù có tài tiên tri khoa học sáng suốt đến đâu, có thể dự đoán hết mọi khả năng của thiết bị mang sức mạnh phi thường và tiềm năng vô tận này».

Năm 1970, nhà xuất bản «Atomizdat» đã cho ra mắt cuốn sách khoa học phổ thông thú vị của I. M. Bekkerman mang tựa đề «Cái vô hình để lại dấu vết» (chú thích của tác giả: I. M. Bekkerman, *Невидимое оставляет след*, tái bản lần thứ 2, có sửa đổi và bổ sung, Atomizdat, 1970). Trong sách trình bày chi tiết câu chuyện buồng Wilson được tạo ra như thế nào và những khám phá kỳ diệu nào đã được thực hiện nhờ thiết bị này. Ưu điểm không thể phủ nhận của cuốn sách là I. M. Bekkerman không chỉ giới thiệu với bạn đọc các thiết bị và nghiên cứu, các ý tưởng khoa học và con đường hiện thực hóa chúng. Cuốn sách còn kể về tác giả của những ý tưởng và thiết bị đó — nhà vật lý người Anh lỗi lạc Charles Thomson Rees Wilson. Đọc sách, ta biết được nhiều chi tiết thú vị về cuộc đời ông, thấy được việc sáng tạo ra buồng Wilson đã đòi hỏi công sức và sự căng thẳng lớn lao đến mức nào. Ngày nay đối với chúng ta mọi thứ có vẻ đơn giản đáng kinh ngạc: «Sự ngưng tụ hơi quá bão hòa trên các hạt mang điện!» — một nhà vật lý hiện đại sẽ nói vậy. Nhưng vào những ngày Wilson bắt đầu nghiên cứu, hầu như chưa ai nói được điều gì rành mạch về cơ chế ngưng tụ hơi cũng như bản chất của các hạt mang điện. Năm 1895 Wilson bắt đầu nghiên cứu điều kiện hình thành sương mù, và mãi đến năm 1911 «buồng mây» của ông mới ra đời.

Cuốn sách theo dõi chi tiết số phận của buồng Wilson — các nhà vật lý Xô viết P. L. Kapitsa và D. V. Skobeltsyn đã đặt nó vào từ trường như thế nào (nhờ đó có thể dễ dàng xác định dấu điện tích của hạt qua hướng cong của quỹ đạo), nhà vật lý Nhật Bản Shimizu và nhà vật lý Anh Blackett đã tự động hóa hoạt động của nó ra sao, người ta đã khiến nó làm việc nhanh hơn nhiều để nghiên cứu các tia sét thu nhỏ — tức các phóng điện trong chất khí — v.v.

Sự xuất hiện của các hạt năng lượng cao được tạo ra bởi các máy gia tốc hạt mang điện hiện đại đã đặt ra nhu cầu phải cải tổ căn bản buồng Wilson. Để không cho các hạt thoát ra khỏi tầm quan sát của buồng, cần phải tăng mạnh mật độ vật chất trên đường bay của hạt. Các nhà khoa học đã chế tạo các buồng Wilson với áp suất khí rất cao. Nhưng ngay cả ở áp suất $$200\ \text{atm}$$, các hạt vẫn chỉ đi trong buồng một phần nhỏ quãng đường của chúng. Điều đó có nghĩa là nhiều sự kiện xảy ra với chúng ở bên ngoài buồng và không để lại dấu vết nào. Người ta buộc phải thay hơi quá bão hòa trong buồng Wilson thông thường bằng chất lỏng quá nhiệt, trong đó các hạt mang điện tạo ra các bọt khí dọc theo đường đi của chúng. Giống hệt các giọt sương mù, các bọt này trong chất lỏng đang sôi hình thành xung quanh các hạt mang điện. Người đầu tiên chế tạo «buồng bọt» như vậy là nhà vật lý người Mỹ Donald Glaser. Đôi khi người ta gọi nó là «phản buồng Wilson», vì trong buồng của Wilson hơi quá bão hòa ngưng tụ thành các giọt chất lỏng, còn ở Glaser trong chất lỏng quá nhiệt lại xuất hiện các bọt hơi.

Và một lần nữa, khi kể về sự ra đời của buồng bọt, tác giả lại theo dõi chi tiết dòng suy nghĩ của Donald Glaser, từng bước một dẫn dắt bạn đọc với tính tất yếu logic tới mục tiêu cuối cùng.

Trong sách của I. M. Bekkerman có đề cập đến những nghiên cứu hiện đại phức tạp trong lĩnh vực vật lý hạt cơ bản. Nhưng tác giả đã chọn lọc tài liệu rất khéo léo và trình bày hoàn toàn dễ hiểu bản chất vấn đề, điều cốt lõi trong các nghiên cứu đó.

Các sự kiện mô tả trong sách tiến sát đến tận ngày nay, đến những bài toán mà các nhà vật lý dự định giải quyết trên máy gia tốc hạt mang điện mạnh nhất nằm gần Moskva, cạnh thành phố Serpukhov, tại trung tâm khoa học trẻ Protvino. Ở đó người ta đã lắp đặt buồng bọt hydro lỏng khổng lồ «Mirabelle», do các nhà khoa học Pháp chế tạo đặc biệt cho máy gia tốc của chúng ta. Đường kính của buồng là $$1{,}6\ \text{m}$$, chiều dài $$4{,}5\ \text{m}$$. Khối lượng của nó cùng các giá đỡ cần thiết vượt quá 200 tấn. Cộng thêm một nam châm nặng 1150 tấn đặt bao quanh buồng. Khoảng cách từ buồng Wilson đầu tiên — thứ có thể xếp gọn dễ dàng trong một chiếc vali nhỏ — đến «Mirabelle» thật lớn lao biết bao! Thế mà chặng đường ấy đã được đi qua chỉ trong hơn nửa thế kỷ một chút.

Wilson qua đời ở tuổi chín mươi vì căn bệnh nặng đầu tiên và duy nhất trong đời mình. Cho đến những ngày cuối cùng ông vẫn làm việc bền bỉ, luôn thể hiện sự say mê sâu sắc trong việc tìm hiểu những hiện tượng tự nhiên mới mẻ chưa được khoa học biết đến.

«Trong tất cả các nhà khoa học vĩ đại của thế kỷ chúng ta, có lẽ ông là người dịu dàng nhất, điềm tĩnh nhất và thờ ơ nhất với danh vọng, vinh quang. Niềm đam mê vô bờ với khoa học của ông được khơi nguồn từ tình yêu đặc biệt đối với thế giới tự nhiên, từ sự kính ngưỡng trước vẻ đẹp của nó». Nhà nghiên cứu tia vũ trụ lỗi lạc người Anh Blackett đã đánh giá như thế về nhà vật lý Anh xuất sắc Charles Thomson Rees Wilson, người sáng tạo ra «buồng mây» nổi tiếng.

## «Hạt» và «phản hạt» trong cốc nước khoáng có ga Narzan {#bai-20}

*G. I. Pokrovsky · Vật lý thú vị · Trang 59*

Nếu rót vào cốc một loại nước giải khát có ga nào đó, chẳng hạn nước khoáng Narzan, ta có thể thấy khí cacbonic hòa tan trong nước tách ra thành những bọt nhỏ nổi nhanh lên trên. Có thể đặt những bọt này đối lập với các giọt chất lỏng. Các giọt tượng trưng cho các «hạt» của vật chất. Các bọt khí trong chất lỏng hành xử như những «phản hạt» với những tính chất ngược hẳn tính chất của các hạt tương ứng. Chẳng hạn, dưới tác dụng của trọng lực, các giọt rơi xuống dưới, còn các bọt lại nổi lên trên. Nếu quay bình nơi các giọt rơi xuống, các giọt sẽ bị văng ra phía rìa ngoài. Trong chất lỏng đang quay, các bọt lại hướng về phía trục quay. Nếu bên trong chất lỏng có một vật nặng nào đó, thì các bọt-phản hạt không bị hút về phía nó mà bị đẩy ra xa. Trong khi đó, hai bọt lại hút lẫn nhau.

Bề mặt chất lỏng trong các điều kiện đang xét cũng có những tính chất thú vị. Khi nổi từ dưới lên đến bề mặt này, bọt chạm vào lớp bề mặt và biến mất gần như tức thì, nhưng không phải là không để lại dấu vết: từ chỗ bọt biến mất, một giọt nước nhỏ bắn vọt lên trên. Trên bề mặt chất lỏng, các «phản hạt» biến thành các «hạt». Các hạt này, như thể tiếp nối chuyển động của các bọt đang nổi lên, bay vọt lên cao cho tới khi trọng lực chặn chúng lại và kéo rơi xuống.

## Con tem và nhãn hộp diêm tưởng niệm M. V. Ostrogradsky {#bai-21}

*N. N. Kolesnikov · Góc người sưu tầm · Trang 59*

![Hình 42: Nhãn hộp diêm năm 1967 và tem bưu chính Liên Xô mệnh giá 40 kô-pếch năm 1951 in chân dung nhà toán học M. V. Ostrogradsky](/public/kvant/1971-09/figures/scan-0059.jpg)

Nhân dịp kỷ niệm 150 năm ngày sinh nhà toán học Nga lỗi lạc M. V. Ostrogradsky, vào tháng 12 năm 1951 người ta đã phát hành một con tem bưu chính in chân dung nhà bác học. Tác phẩm thu nhỏ này được thực hiện theo nét vẽ của họa sĩ nổi tiếng V. Zavyalov bằng màu nâu đen trên giấy hồng.

Năm 1967, trong bộ nhãn hộp diêm in chân dung các nhà toán học và vật lý Nga lỗi lạc, đã xuất hiện một nhãn diêm dành cho M. V. Ostrogradsky. Trên đó, ngoài chân dung nhà toán học, còn có ghi cái gọi là «công thức Ostrogradsky» — một trong những kết quả cơ bản nhất của giải tích toán học. Công thức này được áp dụng rất thường xuyên trong các phép biến đổi toán học, được dùng rộng rãi trong vật lý và cơ học khi nghiên cứu các hiện tượng nhiệt, từ, điện và thủy cơ (chẳng hạn, khi chứng minh định luật cơ bản của thủy tĩnh học — định luật Archimedes).

## Những khối lập phương logic {#bai-22}

*G. I. Kopylov · Trò chơi logic · Trang 60–61*

![Hình 43: Tranh minh họa các miếng hình học đầy màu sắc — tròn, vuông, chữ nhật, tam giác — cho trò chơi «Khối lập phương logic»](/public/kvant/1971-09/figures/scan-0060.jpg)

Ở Pháp, người ta đã phát hành trò chơi «những khối lập phương logic». Bộ trò chơi gồm 48 miếng phẳng («khối»). Khi chế tạo chúng, người ta dùng ba màu (đỏ, xanh lam và xanh lục), hai kích thước (lớn và nhỏ cùng hình dáng và màu sắc), hai độ dày (dày và mỏng) và bốn hình dạng (hình tròn, hình vuông, hình chữ nhật và hình tam giác). Bằng cách kết hợp bốn dấu hiệu này, có thể chế tạo đúng $$3 \times 2 \times 2 \times 4 = 48$$ miếng.

Với một bộ như vậy, có thể nghĩ ra rất nhiều trò chơi cho mọi lứa tuổi, bắt đầu từ mẫu giáo. Mọi trò chơi đều có một điểm chung: chúng rèn luyện khả năng lập luận, tức là logic, giúp các em nhỏ làm quen với những khái niệm cơ bản của lý thuyết tập hợp mà không làm rối trí bằng những lời giải thích cầu kỳ, và cho phép thực hành các phép toán cơ bản trên tập hợp.

### Trò chơi cho các em nhỏ nhất

**Trò đơn giản nhất.** Xếp các khối lên bàn theo một thứ tự nào đó, cho em nhỏ ghi nhớ, và sau khi em quay đi thì đổi chỗ một vài khối. Hãy để em đoán xem điều gì đã thay đổi.

**Trò đơn giản khác.** Điều kiện tương tự, chỉ khác là phải đoán xem khối nào bị giấu đi hoặc có bao nhiêu khối loại nào đã bị giấu.

**Trò thứ ba.** Cần xếp các khối theo một thứ tự tự nghĩ ra (chẳng hạn, phân loại theo màu sắc).

**Trò thứ tư.** Yêu cầu em nhỏ kể ra hai khối bất kỳ khác nhau ở điểm nào và giống nhau ở điểm nào.

**Trao đổi.** Hai người cầm ở mỗi tay một khối và đổi cho nhau khối ở tay phải. Ai có cặp khối có nhiều điểm giống nhau hơn sẽ thắng và lấy cả bốn khối về mình. Cứ thế chơi hết 12 bộ bốn khối.

Qua các trò chơi này, khái niệm về dấu hiệu (thuộc tính) của sự vật được hình thành: em nhỏ nhận ra rằng các khối khác nhau không quá bốn thuộc tính: màu sắc, kích thước, độ dày hoặc hình dạng.

### Trò chơi cho lứa tuổi vừa

**Đô-mi-nô «một điểm khác biệt».** Giống như chơi đô-mi-nô, người chơi xếp các khối thành một chuỗi với điều kiện duy nhất: mỗi khối tiếp theo khác với khối ngay trước nó ở một (đúng một) dấu hiệu nào đó.

**Đô-mi-nô «hai điểm khác biệt».** Tương tự, nhưng hai khối kề nhau trên chuỗi phải khác nhau ở hai dấu hiệu (Hình 1). Tiếp theo có thể thử chơi «ba điểm khác biệt».

![Hình 44: Chuỗi đô-mi-nô «hai điểm khác biệt» xếp từ các khối logic (Hình 1)](/public/kvant/1971-09/figures/scan-0061.jpg)

**Những người đi tìm kho báu.** Hai người chơi tự chọn thầm một khối («kho báu») và cố gắng tìm ra kho báu mà đối thủ đã giấu bằng cách lần lượt chỉ vào các khối khác nhau. Đối thủ chỉ cho biết khối đó khác khối đã chọn ở bao nhiêu dấu hiệu. Ai đoán ra nhanh hơn sẽ thắng.

**Ba làng, hai thôn.** Những trò chơi giúp hình thành khái niệm giao của các tập hợp. «Hai thôn»: vẽ trên sàn hai vòng tròn — hai «thôn» — và viết tên lên đó, chẳng hạn «các hình vuông đỏ» trên vòng thứ nhất và «các hình nhỏ và dày» trên vòng thứ hai. Vào vòng thứ nhất phải đặt tất cả các hình vuông đỏ, vào vòng thứ hai — tất cả các khối nhỏ và dày (Hình 2). Cần nghĩ xem phải làm thế nào. Trò chơi tương tự «ba làng» còn thú vị hơn.

![Hình 45: Hai vòng tròn giao nhau biểu diễn trò chơi «Hai thôn» (Hình 2)](/public/kvant/1971-09/figures/scan-0061.jpg)

**Tên gọi của các làng.** Một người chơi xếp các khối vào «ba làng», nhưng không ghi tên lên các vòng tròn, còn người kia phải đoán ra tên của chúng (Hình 3).

![Hình 46: Ba vòng tròn giao nhau biểu diễn trò chơi «Ba làng» (Hình 3)](/public/kvant/1971-09/figures/scan-0061.jpg)

### Trò chơi cho lứa tuổi lớn hơn

Những trò chơi này có thể chơi hai người, ai cần ít câu hỏi hơn để đưa ra đáp án đúng sẽ thắng.

**Quy tắc chọn.** Một trong hai người chơi nghĩ ra một quy tắc chọn khối nào đó, chẳng hạn: «chỉ chọn màu vàng», còn người kia lấy ngẫu nhiên từng khối và nhận được câu trả lời «có» khi khối đó thỏa mãn quy tắc, và «không» trong trường hợp ngược lại. Cần đoán ra quy tắc. Quy tắc dần được làm phức tạp hơn bằng cách lập các hợp và giao của các dấu hiệu.

**Đưa dân vào làng.** Một người chơi nghĩ ra tên các làng, còn người kia cố gắng đưa các khối vào ở trong các làng đó, chỉ nhận được từ người thứ nhất các chỉ dẫn «có» hoặc «không».

**Những người đi tìm kho báu** (biến thể khó hơn). Người đoán «kho báu» xếp ngay lên bàn 3–4 khối «thử» và nhận câu trả lời mỗi khối thử khác với khối đã giấu ở bao nhiêu dấu hiệu. Sau đó phải chỉ ra đúng «kho báu» ngay từ lần đầu tiên.

**Đoán quy luật.** Người ta nghĩ ra một quy tắc để xếp các khối thành chuỗi. Chẳng hạn, «mọi khối ở vị trí chẵn đều lớn» hoặc «sau các hình vuông phải là các hình tròn mỏng». Người đoán bắt đầu xếp chuỗi một cách ngẫu nhiên từng khối một, mỗi lần đều nhận câu trả lời «có» khi đặt không vi phạm quy tắc, và «không» khi quy tắc bị vi phạm. Cần đoán ra quy luật.

## Đáp số, hướng dẫn, lời giải và đính chính {#bai-23}

*Ban biên tập · Ответы, указания, решения · Trang 62–64*

### Đối với bài báo «Cuộc trò chuyện về nguyên lý bất định»

1. Năng lượng đặc trưng của một fermion là
$$\varepsilon \sim \frac{h^2}{2ma^2}.$$
Nếu mật độ hạt là $$n$$ thì $$a \sim n^{-1/3}$$ và $$\varepsilon \sim \frac{h^2 n^{2/3}}{2m}$$. Từ đó năng lượng của một đơn vị thể tích là $$E_1 \sim \varepsilon n \sim \frac{h^2 n^{5/3}}{2m}$$. Năng lượng của thể tích $$V$$ là $$E = E_1 V$$. Khi nén một lượng $$\Delta V$$, ta thực hiện công cỡ $$P \Delta V$$ chống lại lực áp suất. Theo định luật bảo toàn năng lượng, $$P \sim \Delta E / \Delta V$$, trong đó $$\Delta E$$ là độ biến thiên năng lượng khi nén. Từ đó
$$P \sim \frac{E}{V} \sim \frac{h^2 n^{5/3}}{2m}.$$
Sai khác một thừa số số học (bằng $$\frac{1}{10}\left(\frac{3}{\pi}\right)^{2/3}$$), đây chính là phương trình trạng thái của khí Fermi.

Áp suất của nó khi bị nén tăng theo mật độ nhanh hơn so với khí cổ điển (nơi $$p \sim n$$). Đây là hệ quả của nguyên lý Pauli, dẫn đến lực đẩy hiệu dụng giữa các hạt fermion.

2. Đặc trưng cơ bản của tính lượng tử là năng lượng dao động không $$\varepsilon \sim \frac{h^2 n^{5/3}}{2m} = T_0$$. Năng lượng cổ điển được xác định bởi nhiệt độ $$T$$. Khi $$T \gg T_0$$ có thể bỏ qua tính lượng tử; khi $$T \ll T_0$$ các hạt chủ yếu tập trung ở các trạng thái năng lượng thấp nhất có thể — đây là trường hợp lượng tử giới hạn. Nhiệt độ $$T_0$$ được gọi là nhiệt độ suy biến.

3. Ở nhiệt độ thấp, một tỉ lệ nhất định các hạt tích tụ ở các trạng thái có năng lượng rất nhỏ và vì vậy hầu như không ảnh hưởng đến năng lượng toàn phần của hệ. Số lượng các hạt như vậy phụ thuộc vào nhiệt độ, nên số lượng boson đóng góp vào năng lượng của hệ không cố định mà được xác định bởi nhiệt độ. Điều đó có nghĩa là năng lượng đặc trưng duy nhất có bậc độ lớn là $$kT$$. Từ điều kiện $$\frac{p^2}{2m} \sim kT$$ ta tìm được $$p \sim \sqrt{2mkT}$$, còn từ nguyên lý bất định ta thu được khoảng cách đặc trưng giữa các hạt «giàu năng lượng»: $$pa \sim h$$, $$a \sim \frac{h}{\sqrt{2mkT}}$$.

Từ đó mật độ hạt
$$n \sim a^{-3} \sim \frac{(2mkT)^{3/2}}{h^3},$$
năng lượng của các hạt trong một đơn vị thể tích
$$E_1 \sim \varepsilon n \sim kT \frac{(2mkT)^{3/2}}{h^3},$$
còn năng lượng $$E$$ của thể tích $$V$$ là
$$E = E_1 V \sim kTV \frac{(2mkT)^{3/2}}{h^3}.$$

Còn nhiệt dung $$c_V$$, tức độ biến thiên năng lượng khi tăng nhiệt độ thêm một độ ở thể tích không đổi, là
$$c_V \sim E/T \sim kV \frac{(2mkT)^{3/2}}{h^3}.$$

4. Nhiệt độ đặc trưng được xác định bởi thời điểm bắt đầu sự ngưng tụ Bose–Einstein và do đó mật độ các hạt giàu năng lượng vẫn còn cỡ bằng mật độ toàn phần của nó. Điều này dẫn ngay đến cùng tiêu chuẩn như ở bài toán 2.

5. Giả sử kích thước đặc trưng là $$a$$. Khi đó động năng ở trạng thái bền, ứng với năng lượng nhỏ nhất, là $$\frac{h^2}{2ma^2} \sim \frac{mv^2}{2}$$, sao cho $$v \sim \frac{h}{ma}$$. Bây giờ cân bằng lực ly tâm $$\frac{mv^2}{a}$$ với lực hút Coulomb $$\frac{e^2}{a^2}$$. Ta sẽ thu được
$$\frac{h^2}{ma^3} \sim \frac{e^2}{a^2}, \qquad a \sim \frac{h^2}{me^2}.$$
Đây là cái gọi là bán kính Bohr.

6. Lập luận hoàn toàn tương tự như trong bài toán trước và cho cùng một kết quả.

### Đối với bài báo «Tam thức bậc hai»

1. Các điều kiện sau phải được thỏa mãn đồng thời:
$$b^2 - 4ac \ge 0, \qquad a f(\alpha) > 0, \qquad -\frac{b}{2a} < \alpha.$$

2. $$a f(\alpha) < 0.$$

3. Các nghiệm đều thực với mọi $$b$$. Chỉ còn dùng các điều kiện để cả hai nghiệm của tam thức $$f(x) = x^2 - 2bx - 1$$ đều nằm trên đoạn $$-2 \le x \le 2$$, cụ thể là $$f(-2) f(2) \ge 0$$. Đáp số: $$\lvert b \rvert \le \frac{3}{4}$$.

4. Dùng các điều kiện để cả hai nghiệm của tam thức
$$f(x) = x^2 + x + a$$
đều lớn hơn số $$a$$, cụ thể là
$$1 - 4a \ge 0, \qquad a^2 + 2a \ge 0, \qquad -\frac{1}{2} > a.$$
Đáp số: $$a < -2$$.

5. $$a = 0$$ và $$a = 2$$.

6. $$\frac{H}{2}$$.

7. Giá trị nhỏ nhất của hàm số $$x^2 + 1$$ bằng 1 và đạt được khi $$x = 0$$. Vì vậy
$$x^2 + 1 > \cos x$$
với mọi $$x \neq 0$$. Giá trị $$x = 0$$ là nghiệm của phương trình.

8. Dùng các điều kiện để cả hai nghiệm của tam thức bậc hai
$$f(x) = x^2 + mx + m^2 + 6m$$
đều nằm ngoài khoảng $$1 < x < 2$$, cụ thể là $$f(1) < 0$$, $$f(2) < 0$$.

Do đó cần tìm giá trị $$m$$ thỏa mãn đồng thời hai bất đẳng thức
$$m^2 + 7m + 1 < 0,$$
$$m^2 + 8m + 4 < 0.$$

Giải các bất đẳng thức này và lấy giao các nghiệm của chúng, ta tìm được đáp số:
$$\frac{-7 - 3\sqrt{5}}{2} < m < -4 + 2\sqrt{3}.$$

9. $$\frac{2v_0^2 \sin 2\alpha}{g} - S.$$

### Đối với bài báo «Ghi chép toán học – cờ vua» (xem «Kvant» số 8)

1. Chỉ cần nhận xét rằng mỗi quân (mảnh trimino) phủ hoặc 3 ô trắng, hoặc 3 ô đen, mà tổng cộng phải có 25 mảnh như vậy.

2. Dễ thấy rằng trong mọi cách phủ, mỗi mảnh trimino chứa đúng một ô có đường kẻ đỏ đi qua và đúng một ô có đường kẻ đen đi qua. Vì có 22 ô «đỏ» và 22 ô «đen», trong khi chỉ có 21 mảnh trimino, nên còn lại một ô «đỏ–đen» chưa được phủ trong số bốn ô được đánh dấu trên hình vẽ. Hãy kiểm chứng rằng các cách phủ tương ứng đều tồn tại.

![Hình 47: Bàn cờ 8×8 có các đường kẻ chéo màu đỏ và đen giao nhau tại bốn ô được đánh dấu](/public/kvant/1971-09/figures/scan-0063.jpg)

3. Viết lên mỗi ô của bàn cờ số thứ tự của hàng ngang chứa ô đó. Hãy kiểm chứng rằng mỗi mảnh trimino phủ các ô có tổng các số chia hết cho 3, trong khi ta cần phủ các ô có tổng bằng 296, chia cho 3 dư 2.

4. a) Không. Một con tốt «trắng» (đứng trên ô trắng) khi xếp lại phải trở thành «đen», còn «đen» — trở thành «trắng». Như vậy số tốt «trắng» bằng số tốt «đen», mâu thuẫn với tính lẻ của bàn cờ.

b) Không. Chứng minh rằng các con tốt đứng trên cột ngoài cùng bên trái vẫn ở nguyên chỗ cũ (từ a1 đến a8 có thể đi qua 6 ô kề nhau). Tiếp theo xét các ô b1 và b8.

### Đối với mục «Thêm vài bài toán của Vasya Smekalkin» (xem «Kvant» số 8, trang bìa 3)

1. Lập bảng hiệu các số của dãy đã cho (giữa hai số kề nhau ghi hiệu của chúng). Ở dòng thứ ba thu được dãy các lũy thừa của 2. Sau đó dễ thấy cách kéo dài bảng.

![Hình 48: Bảng hiệu ba dòng của dãy số 4, 7, 12, 21, 38, 71, 126, 245, ... cho thấy dòng thứ ba là lũy thừa của 2](/public/kvant/1971-09/figures/scan-0063.jpg)

2. $$312 - 184 = 128$$.

3. Chỉ cần nhận xét rằng
$$2 \cdot 4 \cdot 5 \cdot 10 \cdot 15 = 6000.$$

4. Đong được 2 lít trong bình 5 lít, rót sang bình 3 lít, sau đó rót thêm 1 lít nữa từ bình 5 lít (lúc này trong bình 5 lít còn lại 4 lít).

5. a) Tương tự bài 1, ta thu được đáp số: 17;

b) Mỗi số kể từ số thứ ba bằng tổng hai số đứng ngay trước nó. Đáp số: cũng là 17.

6. Một trong các cách: $$4 \times 17\ \text{kg} + 6 \times 16\ \text{kg} + 21\ \text{kg} = 185\ \text{kg}$$.

7. $$115 \times 98 = 11\,270$$ hoặc $$120 \times 98 = 11\,760$$.

8. Tất cả các quyển sách cùng giá: $$(42 + 40 + 38 + 36) : 3 = 52\ (\text{kô-pếch})$$.

10. Người chơi thứ nhất cần lấy 3 chiếc bút chì, và sau mỗi lượt đi của đối thủ thì lấy 4 chiếc bút chì trừ đi số bút chì đối thủ vừa lấy.

### Đính chính

- Trong «Kvant» số 1, trang 53, lời giải bài toán 4, các phương trình chuyển động phải là
$$v_0^2 = v_x^2 + v_y^2 + \frac{M}{m} u^2, \qquad m v_x = M u.$$
- Trong «Kvant» số 3, trang 9, cột phải, dòng 13 từ dưới lên, đã in «($$\text{TiO}_2$$ — hồng ngọc)», đúng ra phải là «($$\text{TiO}_2$$ — rutil)».
- Trong «Kvant» số 4, trang 53, cột phải, dòng 6 từ trên xuống, đã in «$$... = \alpha ...$$», đúng ra phải là «$$... = \beta ...$$»; ở dòng 20 từ trên xuống đã in
$$V = \frac{4}{3} R^3 \frac{\operatorname{ctg}^3 \frac{\beta}{3} \operatorname{tg} \beta}{\sin \alpha},$$
đúng ra phải là
$$V = \frac{4}{3} R^3 \frac{\operatorname{ctg}^3 \frac{\beta}{2} \operatorname{tg} \beta}{\sin \alpha}.$$
Ngoài ra, công thức tính $$OE$$ cần được dẫn ra trước công thức tính $$SO$$.

### Ban biên tập

- **Tổng biên tập** — viện sĩ **I. K. Kikoin**.
- **Phó tổng biên tập thứ nhất** — viện sĩ **A. N. Kolmogorov**.
- **Hội đồng biên tập:** L. A. Artsimovich; M. I. Bashmakov; V. G. Boltyansky; I. N. Bronshtein; N. B. Vasilyev; I. F. Ginzburg; V. G. Zubov; P. L. Kapitsa; V. A. Kirillin; V. A. Leshkovtsev (*phó tổng biên tập*); A. I. Markushevich; M. D. Millionshchikov; N. A. Patrikeeva; N. Kh. Rozov; A. P. Savin; I. Sh. Slobodetsky; M. L. Smolyansky (*phó tổng biên tập*); Ya. A. Smorodinsky; V. A. Fabrikant.

## Kvant dành cho học sinh nhỏ tuổi {#bai-24}

*Ban biên tập · Bìa 3 · Trang 64a*

1. Người ta làm cân bằng một chiếc cân đĩa không đều đòn bằng cách đặt một quả cân nhỏ lên một trong hai đĩa cân. Bây giờ liệu có thể cân vật bằng chiếc cân này theo cách thông thường nữa không?

2. Tại sao vào buổi tối con người khó phân biệt đường nét các vật thể hơn so với ban ngày?

3. Làm thế nào để xác định áp suất bên trong bóng đèn điện nhờ một bình nước hình trụ hoặc hình chữ nhật và một chiếc thước kẻ?

4. Một thợ lặn có bình dưỡng khí muốn đo độ sâu của hồ. Người đó có thể làm điều đó bằng cách nào nếu trong tay chỉ có một bình hình trụ và một chiếc thước kẻ?

5. Tại sao các tinh thể muối ăn đều không màu, còn khi để thành khối lớn thì muối lại có màu xám hoặc trắng?

![Hình 49: Các tranh minh họa cho 5 bài toán trong mục Kvant dành cho học sinh nhỏ tuổi](/public/kvant/1971-09/figures/scan-0064_a.jpg)

*Thông tin xuất bản:*
- Trưởng ban biên tập: L. V. Chernova
- Họa sĩ chính: A. I. Klimanov
- Biên tập viên mỹ thuật: O. N. Yakovleva
- Hiệu đính: V. P. Sorokina
- Nhà xuất bản «Nauka», Tổng ban biên tập văn học vật lý – toán học, Moskva, V-71, đại lộ Lenin, 15, ĐT 234-08-11
- Đưa vào sắp chữ: 26/V 1971. Ký duyệt in: 29/VII 1971. Khổ giấy $$70 \times 100^{1/16}$$. Số trang in vật lý: 4. Số trang in quy ước: 5,2. Số trang biên tập: 5,46. Số lượng phát hành: 266.135 bản. Mã T-12363. Giá: 30 kô-pếch. Đơn hàng: 1060.
- Nhà máy in liên hợp Chekhov thuộc Glavpoligrafprom trực thuộc Ủy ban In ấn Hội đồng Bộ trưởng Liên Xô, thành phố Chekhov, tỉnh Moskva.

## Gửi các bạn đọc của chúng tôi! {#bai-25}

*Ban biên tập · Bìa 4 · Trang 64b*

![Hình 50: Hình minh họa nhân vật biểu tượng của tạp chí Kvant cầm số tạp chí mới](/public/kvant/1971-09/figures/scan-0064_b.jpg)

Thông báo đặt mua dài hạn năm 1972 cho tạp chí vật lý – toán học phổ biến khoa học «Kvant».

Tạp chí dành cho học sinh các lớp 7–10. Tạp chí cũng hữu ích cho các thầy cô giáo, đặc biệt là những người phụ trách các câu lạc bộ hoặc các buổi học tự chọn, cùng tất cả những ai yêu thích toán học và vật lý.

Nội dung chính của tạp chí là các tài liệu giúp hiểu sâu hơn vật lý và toán học, học cách vận dụng những khoa học này để giải thích các hiện tượng và quá trình khác nhau gặp trong thực tiễn, và học cách giải bài tập.

Trên các trang tạp chí có đăng các bài báo tổng quan kể về những thành tựu của khoa học và những vấn đề còn đang chờ lời giải, các câu chuyện về các nhà khoa học và những câu chuyện do chính các nhà khoa học kể về việc «làm khoa học như thế nào».

Trong tạp chí, bạn đọc sẽ tìm thấy rất nhiều bài toán: các bài toán từng ra trong các kỳ thi tuyển sinh vào nhiều trường đại học khác nhau, các bài toán Olympic và những bài toán thú vị thông thường.

Các bài viết ngắn mô tả thiết bị và thí nghiệm vật lý sẽ giúp bạn đọc tự thiết lập và tiến hành thí nghiệm vật lý.

Tạp chí còn đăng các bài điểm sách — cả những cuốn đã xuất bản lẫn những cuốn sắp ra mắt.

Giá mỗi số: 30 kô-pếch. Giá đặt mua cả năm: 3 rúp 60 kô-pếch. Mã đặt báo của chúng tôi: **70465**.
