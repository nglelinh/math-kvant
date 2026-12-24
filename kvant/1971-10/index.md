---
layout: kvant_issue
title: "Kvant 1971 — Số 10"
issue_slug: "1971-10"
issue: 10
year: 1971
label: "1971 № 10"
date_label: "Tháng 10/1971"
summary: "Bản dịch tiếng Việt trọn bộ 22 chuyên mục của Tạp chí Toán – Lý Kvant số 10 năm 1971 (Số học & Hình học, Quang học & Nhiệt học, M106–M110, F118–F122, Lời giải M64–M69, F75–F78, Hệ phương trình đại số, Cờ vua – toán học, Olympic Ngôn ngữ học & Máy tính điện tử, Tem lò phản ứng hạt nhân)."
permalink: /kvant/1971-10/
---

Nguồn lưu trữ bản gốc tiếng Nga: [Архив журнала «Квант» — 1971, № 10](https://www.kvant.digital/issues/1971/10/) (Viện Hàn lâm Khoa học Liên Xô và Viện Hàn lâm Khoa học Sư phạm Liên Xô).

## Mục lục

- [Ngôn ngữ của con người và ngôn ngữ của máy móc](#bai-1)
- [Thăm dò địa âm các mỏ khoáng sản dưới đáy biển](#bai-2)
- [Khuếch tán trong kim loại](#bai-3)
- [Bức vẽ của Escher](#bai-4)
- [Về một tính chất của các hệ số nhị thức](#bai-5)
- [Cơ học của con quay đang xoay](#bai-6)
- [Các bài toán về giải đấu cờ vua](#bai-7)
- [Những con tàu liên sao trên nhíp hấp dẫn (dự án giả tưởng)](#bai-8)
- [Các nguyên tử kỳ lạ](#bai-9)
- [Ảo ảnh nhân tạo](#bai-10)
- [Chuyên mục bài toán của «Kvant» — Các bài toán M106–M110; Ф118–Ф122](#bai-11)
- [Lời giải các bài toán M64–M69; Ф75–Ф78](#bai-12)
- [Hệ phương trình đại số](#bai-13)
- [Ghi chép cờ vua – toán học](#bai-14)
- [Những tuyển tập sai lầm của tác giả](#bai-15)
- [Không phải sách giáo khoa cũng chẳng phải sách bài tập](#bai-16)
- [Ngôn ngữ học và toán học gặp nhau tại kỳ thi Olympic](#bai-17)
- [Kỳ thi Olympic do máy tính điện tử tổ chức](#bai-18)
- [Đáp số, hướng dẫn, lời giải](#bai-19)
- [Trên những con tem — các lò phản ứng hạt nhân](#bai-20)
- [Như thế nào? Tại sao?](#bai-21)
- [«Kvant» dành cho học sinh nhỏ tuổi](#bai-22)

## Ngôn ngữ của con người và ngôn ngữ của máy móc {#bai-1}

*R. S. Guter · Tin học và lập trình · Trang 1–5*

Nhiều độc giả của tạp chí «Kvant» hẳn đã có đôi chút hình dung về những gì máy tính điện tử có thể làm được. Lại càng thú vị hơn khi tìm hiểu xem chúng làm điều đó *như thế nào*.

Cần lưu ý rằng để thực hiện những bài toán khác nhau hoàn toàn không cần đến những chiếc máy khác nhau: máy tính điện tử có tính vạn năng, tức là đối với bài toán mới, ta không cần một chiếc máy mới mà chỉ cần một *chương trình mới* cho nó. Chính về chương trình, các cách lập và ghi chép chương trình sẽ là nội dung của bài viết này.

Bất kỳ máy tính điện tử nào cũng bao gồm:
1) các thiết bị vào và ra;
2) thiết bị ghi nhớ (gọi tắt là: bộ nhớ);
3) thiết bị số học (hay đơn giản là bộ số học);
4) thiết bị điều khiển (bộ điều khiển).

Thiết bị vào và ra dùng cho việc «giao tiếp» giữa con người và máy. Chúng cho phép «báo cho» máy biết dữ liệu ban đầu và cách xử lý dữ liệu đó (tức là chương trình), đồng thời «biết được» từ máy những kết quả thu được. Bộ nhớ của máy lưu giữ mọi thông tin cần thiết: dữ liệu ban đầu, kết quả trung gian và kết quả cuối cùng, và tất nhiên là cả chương trình. Bộ số học phục vụ cho việc thực hiện các phép toán trên các con số được đưa vào đó từ bộ nhớ (về cơ bản đây là các phép toán số học thông thường, do đó mà có thuật ngữ này). Cuối cùng, bộ điều khiển chỉ đạo chính quá trình giải bài toán: gọi từ bộ nhớ thông tin về phép toán kế tiếp và giải mã chúng, chuyển từ bộ nhớ vào bộ số học những con số cần thiết rồi gửi kết quả thu được trở lại bộ nhớ.

Ta có thể hình dung về mối liên hệ giữa các thiết bị vừa nêu qua hình 1, mô tả cái gọi là sơ đồ khối của máy tính.

![Hình 1: Sơ đồ khối của máy tính điện tử gồm bộ điều khiển, bộ số học, bộ nhớ, thiết bị vào và thiết bị ra](/public/kvant/1971-10/figures/scan-0001.jpg)

Bộ nhớ của máy gồm một số lớn (ta ký hiệu là $$N$$) các *ô* giống hệt nhau, được đánh số liên tiếp từ $$0$$ đến $$N - 1$$. Số hiệu của một ô được gọi là *địa chỉ* của nó. Mỗi ô chứa một số lượng chữ số nhị phân nhất định, tức là có thể đặt vào đó một tập hợp các số không và số một, cái gọi là *từ máy*.

Bộ số học của máy có thể thực hiện một tập hợp xác định các phép toán cơ bản. Thuật toán giải bất kỳ bài toán nào cũng cần được ghi dưới dạng một dãy các phép toán cơ bản như thế, và người ta gọi dãy đó là *chương trình*. Chương trình gồm từng *lệnh* riêng lẻ, mỗi lệnh chứa thông tin về một phép toán cơ bản.

Một lệnh (được biểu diễn bằng một từ máy) chia làm hai phần: phần phép toán và phần địa chỉ. Phần phép toán của lệnh chứa thông tin về bản chất của phép toán cần thực hiện (cộng, nhân, v.v.): các phép toán cơ bản của máy được đánh số, và vào các bit của ô nhớ dành cho phần phép toán người ta ghi số hiệu của phép toán cần dùng. Số hiệu này gọi là *mã lệnh* (ta sẽ gọi tắt là *mã*).

Phần địa chỉ của lệnh chứa địa chỉ của các ô nhớ có nội dung tham gia vào phép toán. Số lượng địa chỉ trong một lệnh ở các máy khác nhau có thể khác nhau. Ta sẽ chỉ xét các *máy ba địa chỉ*, trong phần địa chỉ của lệnh ghi địa chỉ của ba ô nhớ: địa chỉ thứ nhất, thứ hai và thứ ba của lệnh. Đối với phép toán số học (chẳng hạn, phép cộng), ở địa chỉ thứ nhất và thứ hai ghi số hiệu của các ô chứa các số ban đầu (các số hạng). Địa chỉ thứ ba chỉ ra số hiệu của ô cần ghi kết quả (tức là tổng). Đối với các phép toán cơ bản khác, cách sử dụng các địa chỉ có thể khác đi (cụ thể, một, hai hoặc thậm chí cả ba địa chỉ có thể không cần dùng cho một lệnh nào đó; khi ấy các ô địa chỉ tương ứng chỉ việc điền số không).

Chẳng hạn, giả sử hệ thống lệnh (tập hợp các phép toán cơ bản) của máy gồm $$64 = 2^6$$ phép toán cơ bản. Khi đó để đánh số chúng chỉ cần sáu chữ số nhị phân, tức là mã lệnh có thể được ghi trong bộ nhớ của máy bằng một số nhị phân sáu chữ số. Còn đối với người lập trình, thường tiện hơn cả là tách con số này thành hai «bộ ba», mỗi bộ ba sau đó được ghi bằng một chữ số trong hệ đếm bát phân ($$2^3 = 8$$), nhờ vậy thu được một số bát phân có hai chữ số. Nếu chẳng hạn $$N = 4096 = 2^{12}$$, thì trong hệ «nhị phân-bát phân» như vậy, để ghi bất kỳ địa chỉ nào không cần đến số mười hai chữ số mà chỉ cần số bốn chữ số, dễ viết và dễ đọc hơn nhiều.

Nếu, chẳng hạn, mã $$01$$ nghĩa là phép cộng, còn $$04$$ — phép chia, thì từ máy

$$01\ 1254\ 3172\ 6314$$

có nghĩa là lệnh: cộng hai số được ghi trong các ô có địa chỉ $$1254$$ và $$3172$$, và ghi tổng vào ô có địa chỉ $$6314$$. Tương tự, từ

$$04\ 4365\ 2710\ 5024$$

yêu cầu chia số từ ô $$4365$$ cho số từ ô $$2710$$ và đặt thương vào ô $$5024$$.

Địa chỉ của ô mà từ đó bộ điều khiển phải lấy lệnh tiếp theo để thực hiện được ghi trong một bộ đếm lệnh đặc biệt, là một phần của bộ điều khiển. Nếu trong bộ đếm ghi một địa chỉ $$A$$ nào đó, người ta nói rằng «quyền điều khiển đang ở ô $$A$$». Khi thực hiện lệnh tương ứng với phép toán số học, nội dung bộ đếm lệnh tự động được cộng thêm một đơn vị, nhờ đó quyền điều khiển được chuyển sang ô có địa chỉ kế tiếp. Vì thế, nếu ta muốn máy thực hiện một dãy phép toán số học nào đó, cần phải đặt các lệnh tương ứng vào các ô nhớ nối tiếp nhau.

Chẳng hạn, hãy viết chương trình để tính đại lượng

$$y = \frac{a + bx}{ax + b}.$$

Ngoài phép cộng và phép chia mà mã của chúng ta đã nêu ở trên, ở đây còn dùng phép nhân. Ta quy ước mã của phép nhân là $$05$$. Giả sử các số $$a$$ và $$b$$ được đặt trong các ô nhớ có địa chỉ $$1274$$ và $$1275$$, số $$x$$ — trong ô $$1362$$, còn cho số $$y$$ ta dành ô $$1400$$. Chương trình ta sẽ ghi vào các ô nhớ bắt đầu từ $$4000$$.

Khi đó chương trình có thể được viết, chẳng hạn, như sau (số ngoài cùng bên trái chỉ địa chỉ ô nhớ; sau dấu hai chấm là nội dung của nó):

$$4000:\ 05\ 1275\ 1362\ 1701$$
$$4001:\ 01\ 1274\ 1701\ 1702$$
$$4002:\ 05\ 1274\ 1362\ 1703$$
$$4003:\ 01\ 1703\ 1275\ 1704$$
$$4004:\ 04\ 1702\ 1704\ 1400$$
$$4005:\ 77$$

Ngoài các ô nhớ nêu trên, chương trình còn sử dụng các ô $$1701\text{–}1704$$, dùng để ghi và lưu giữ các kết quả trung gian. Mã $$77$$ trong ô $$4005$$, nơi quyền điều khiển chuyển tới sau khi thực hiện lệnh chia, biểu thị thao tác dừng máy (ở vị trí các địa chỉ của lệnh này, theo quy ước nêu trên, ta đặt các số không). Trên hình 2 cho thấy lệnh đầu tiên của chương trình trông như thế nào trong ô nhớ của máy. (Hãy so sánh kỹ hơn hai cách ghi, và bạn sẽ không còn chỗ nào chưa rõ về hệ «nhị phân-bát phân» nữa.)

![Hình 2: Biểu diễn nhị phân 45 bit của lệnh đầu tiên trong ô nhớ gồm mã lệnh, địa chỉ I, địa chỉ II và địa chỉ III](/public/kvant/1971-10/figures/scan-0003.jpg)

Để thực hiện chương trình, cần nạp nó vào bộ nhớ, nạp các giá trị số vào những ô dành cho chúng và đưa vào bộ đếm lệnh địa chỉ $$4000$$ của ô bắt đầu chương trình.

Chương trình của chúng ta, như người ta thường nói, «được viết bằng ngôn ngữ máy». Rốt cuộc mọi chương trình dành cho máy đều phải được viết bằng ngôn ngữ này — vì máy không hiểu bất kỳ ngôn ngữ nào khác. Nhưng, như chúng ta đã thấy, «ngôn ngữ máy» này rất xa rời ngôn ngữ toán học thông thường và quen thuộc của con người; viết bằng nó đã khó mà đọc còn khó hơn.

Chương trình sẽ trông đơn giản và quen thuộc hơn nhiều nếu ta ký hiệu địa chỉ các ô nhớ bằng những chữ cái thông thường vẫn dùng trong công thức cần lập trình, còn thay cho mã lệnh ta viết dấu phép toán. Khi đó vẫn chương trình ấy sẽ có dạng:

$$b \cdot x = R_1, \qquad R_3 + b = R_4,$$
$$a + R_1 = R_2, \qquad R_2 : R_4 = y.$$
$$a \cdot x = R_3,$$

Về một chương trình như vậy, người ta nói rằng nó được viết bằng «ký hiệu có nội dung».

Vả lại ý nghĩa của các «ký hiệu có nội dung» không phải lúc nào cũng nên hiểu theo nghĩa đen. Đây là một ví dụ đơn giản. Tích $$b \cdot x$$ được tính bởi lệnh đầu tiên của chương trình và ghi vào ô $$R_1$$ ($$1701$$) chỉ cần dùng làm số hạng trong lệnh thứ hai và sau khi sử dụng xong có thể xóa đi. Vì vậy tử số được tính bởi lệnh thứ hai có thể ghi vào chính ô đó, không cần chiếm thêm ô mới. Một lệnh như vậy

$$01\ 1274\ 1701\ 1701$$

(tức là «Cộng các số từ ô $$1274$$ và $$1701$$ rồi ghi tổng vào ô $$1701$$») trong ngôn ngữ «ký hiệu có nội dung» sẽ có dạng

$$a + R_1 = R_1.$$

Đây là cách ghi bằng ký hiệu có nội dung của lệnh: («cộng các số từ ô $$a$$ và $$R_1$$ rồi ghi tổng vào ô $$R_1$$»), điều mà tất nhiên tuyệt đối không nên hiểu là «đẳng thức» $$a = 0$$. Nhân tiện, thường thay vì dấu $$=$$ người ta viết ký hiệu gì đó đại loại như $$\to$$; nhưng chúng ta sẽ dùng mũi tên cho các mục đích khác.

Như đã nói, việc thực hiện một lệnh số học tự động chuyển quyền điều khiển sang ô kế tiếp bằng cách cộng thêm một đơn vị vào bộ đếm lệnh. Nhưng rất thường khi không thể xếp tất cả các lệnh cần thiết «thành một cột». Chẳng hạn, khi giải phương trình bậc hai $$ax^2 + bx + c = 0$$, tùy theo dấu của biệt thức $$D = b^2 - 4ac$$ mà ta cần tính các nghiệm thực hoặc các nghiệm ảo, mà như đã biết hai việc đó được làm khác nhau.

Để thay đổi thứ tự thực hiện lệnh, trong số các phép toán cơ bản của máy có dự trù các lệnh điều khiển đặc biệt (chính xác hơn là — *chuyển quyền điều khiển*), chúng không thực hiện phép toán lên nội dung các ô nhớ mà thay đổi nội dung bộ đếm lệnh.

Lệnh đơn giản nhất thuộc loại này là *lệnh chuyển quyền điều khiển không điều kiện*, luôn luôn chuyển quyền điều khiển tới ô nhớ được chỉ định trong nó. Khi thực hiện lệnh này, nội dung bộ đếm lệnh bị xóa đi và vào đó ghi địa chỉ được chỉ định trong lệnh, nhờ thế lệnh kế tiếp sẽ được bộ điều khiển lấy từ ô đã chỉ định.

Vì việc đó chỉ cần dùng một địa chỉ trong lệnh, còn hai địa chỉ kia để trống, nên ta có thể tận dụng chúng, buộc máy khi thực hiện chính lệnh đó làm thêm một thao tác nào khác. Thông thường người ta kết hợp chuyển quyền điều khiển với việc chuyển nội dung của một ô nhớ sang một ô khác. Chẳng hạn, quy ước rằng địa chỉ thứ ba của lệnh chuyển quyền điều khiển được đưa vào bộ đếm lệnh, ta có thể viết nó bằng ngôn ngữ ký hiệu có nội dung như sau:

$$a \to b, \quad c$$

(«chuyển nội dung của ô $$a$$ sang ô $$b$$ và chuyển quyền điều khiển sang ô $$c$$»).

Hoạt động phức tạp hơn là các *lệnh chuyển quyền điều khiển có điều kiện*, chỉ chuyển quyền điều khiển khi một điều kiện nào đó được thỏa mãn. Chính những lệnh như vậy là cần thiết khi lập trình các quá trình phân nhánh. Ta xét một trong các lệnh ấy:

$$a < b, \quad c.$$

Khi thực hiện nó, máy so sánh các số được ghi trong hai ô nhớ $$a$$ và $$b$$. Nếu bất đẳng thức viết trong lệnh là đúng, thì quyền điều khiển được chuyển sang ô $$c$$, tức là thay cho nội dung bộ đếm lệnh người ta đưa vào đó địa chỉ thứ ba của lệnh đang xét (giống như trong chuyển quyền điều khiển không điều kiện). Còn nếu $$a \ge b$$, thì nội dung bộ đếm lệnh được cộng thêm một đơn vị, giống như ở các phép toán số học.

Nhờ các lệnh vừa mô tả, ta đã có thể lập trình giải một số bài toán không mang tính tính toán thuần túy. Chẳng hạn, giả sử trong các ô $$x_1$$ và $$x_2$$ có ghi hai số nào đó, cần chọn ra số lớn hơn và ghi vào ô $$x$$. Có thể làm điều đó nhờ chương trình sau:

1) $$x_1 < x_2, \quad 3,$$
2) $$x_1 \to x, \quad 4,$$
3) $$0 + x_2 = x,$$
4) *stop*

Lệnh đầu tiên của nó là lệnh chuyển quyền điều khiển có điều kiện: nếu $$x_2$$ lớn hơn $$x_1$$, quyền điều khiển được chuyển tới lệnh 3). Đó là một lệnh số học, kết quả thực hiện của nó là số $$x_2$$ được ghi vào ô $$x$$. (Số $$0$$ rất thường gặp nên thuận tiện là «gắn cố định» nó với ô nhớ có số hiệu $$0$$, điều mà hầu hết các máy đều làm.) Sau đó quyền điều khiển chuyển sang ô tiếp theo 4), nơi có lệnh *stop*.

Nếu $$x_1 \ge x_2$$, lệnh 1) sẽ chuyển quyền điều khiển sang ô tiếp theo 2), nơi có lệnh chuyển quyền điều khiển không điều kiện, đưa số lớn hơn $$x_1$$ vào ô $$x$$ và chuyển quyền điều khiển ngay tới *stop*.

Thay vì ghi số hiệu hoặc ký hiệu quy ước của lệnh được chuyển quyền điều khiển tới, người ta thường đơn giản là kẻ một mũi tên đến lệnh cần thiết. Chẳng hạn, một chương trình tương tự yêu cầu chọn số lớn nhất trong ba số $$x_1, x_2, x_3$$ và ghi vào ô $$x$$ sẽ trông như sau:

$$x_2 < x_1 \longrightarrow \text{(nhảy đến } 0 + x_1 = x\text{)}$$
$$x_2 \to x \longrightarrow \text{(nhảy đến } x_3 < x\text{)}$$
$$0 + x_1 = x$$
$$x_3 < x \longrightarrow \text{(nhảy đến stop)}$$
$$0 + x_3 = x$$
$$\text{stop}$$

Các ví dụ đã nêu chỉ mang tính minh họa. Mỗi lệnh trong đó chỉ được thực hiện đúng một lần, và thời gian viết ra nó gấp hàng chục hay hàng trăm nghìn lần thời gian thực hiện. Máy tính chỉ nên được giao những bài toán đòi hỏi phải thực hiện một số lớn các thao tác tương đối đồng đều, sao cho cùng những lệnh ấy được thực hiện rất nhiều lần, còn chương trình thì càng ngắn càng tốt. Cách xây dựng chương trình như vậy đạt được bằng cách sử dụng các *vòng lặp* gồm những nhóm lệnh được thực hiện nhiều lần.

Ta xét ví dụ tính tổng

$$\Sigma = \frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \dots + \frac{1}{N^2}.$$

Mọi số hạng ở đây đều thu được giống hệt nhau. Nếu trong ô $$n$$ có chứa số hiệu của số hạng, thì để tìm chính số hạng đó chỉ cần thực hiện các lệnh:

$$\text{«1»} : n = R,$$
$$R \cdot R = R$$

«1» là địa chỉ của ô nhớ nơi đặt số $$1$$. (Nhờ quy ước đã nêu ở trên, thay vì ký hiệu tương tự «0» ta có thể viết đơn giản là $$0$$.) Nếu trong ô $$\Sigma$$ đã ghi tổng của tất cả các số hạng trước đó, thì sau khi tính xong số hạng tiếp theo cần thực hiện lệnh

$$\Sigma + R = \Sigma,$$

rồi sau đó tăng số hiệu của số hạng lên một đơn vị bằng lệnh

$$n + \text{«1»} = n,$$

sau đó có thể quay trở lại các lệnh tính số hạng vừa nêu ở trên. Chương trình cần tìm cuối cùng có thể viết như sau:

$$0 + 0 = \Sigma$$
$$\text{«1»} \to n \longrightarrow \text{(nhảy đến «1»} : n = R\text{)}$$
$$n + \text{«1»} = n \quad \text{(điểm quay lại từ } n < N\text{)}$$
$$\text{«1»} : n = R$$
$$R \cdot R = R$$
$$\Sigma + R = \Sigma$$
$$n < N \longrightarrow \text{(quay lại } n + \text{«1»} = n\text{)}$$
$$\text{stop}$$

Bạn hãy thử làm bài tập sau: lập một chương trình vòng lặp để tính lũy thừa tùy ý $$y = x^n$$, giả sử rằng số $$n$$ chưa biết trước được ghi trong một ô nhớ nào đó có thể là bất kỳ số nguyên dương nào.

![Hình 3: Một phần biểu mẫu phân bổ bộ nhớ cho chương trình vòng lặp](/public/kvant/1971-10/figures/scan-0005.jpg)

Để máy có thể thực hiện chương trình, ta cần dịch chương trình sang ngôn ngữ máy, hay như người ta nói, *mã hóa* nó.

Việc mã hóa chương trình gần như là một công việc máy móc, thực hiện theo các quy tắc hình thức. Các mã lệnh có thể ghi vào một bảng rồi tra cứu. Để việc phân bổ bộ nhớ được thuận tiện, có thể dùng các biểu mẫu đặc biệt ghi rõ đại lượng nào được lưu ở ô nào. Hình 3 cho thấy một phần của biểu mẫu («bảng ghi nhớ» hay «phao») như vậy với việc phân bổ bộ nhớ cho chương trình trên. Ví dụ, lệnh $$n + \text{«1»} = n$$ nằm ở ô $$1002$$ và có dạng $$01\ 1041\ 1011\ 1041$$.

Nếu việc mã hóa chương trình được thực hiện theo các quy tắc hình thức đơn giản, thì liệu có thể giao luôn nhiệm vụ đó cho chính máy tính hay không? — Hóa ra là được. Nhưng đó lại là chủ đề của một cuộc trò chuyện khác.


## Thăm dò địa âm các mỏ khoáng sản dưới đáy biển {#bai-2}

*O. G. Bespalov, A. I. Nastyukha · Vật lý · Trang 6–9*

Trong quá trình tìm kiếm các nguồn nguyên liệu mới, con người ngày càng hướng tới nguồn tài nguyên vô tận của các kho báu khoáng sản ẩn dưới mặt nước biển và đại dương. Theo đánh giá của các nhà khoa học, trữ lượng dầu mỏ, quặng kim loại và các khoáng vật khác nằm trên đáy và dưới đáy các vùng biển lớn gấp nhiều lần trữ lượng của những khoáng sản này trên đất liền.

Nhưng làm thế nào để biết những kho báu ấy ẩn giấu ở đâu dưới nước? Muốn vậy cần biết cấu trúc địa chất của lớp vỏ Trái Đất ở các vùng bị nước bao phủ. Dựa vào bản đồ cấu trúc địa chất, các chuyên gia có thể phán đoán nên tìm kiếm loại khoáng sản nào và ở đâu.

Để nghiên cứu địa chất đáy biển, cũng như trên đất liền, người ta áp dụng các phương pháp thăm dò địa vật lý — thăm dò địa chấn và khoan giếng. Nhưng để thu được thông tin chi tiết về địa chất một khu vực, cần khoan mò rất nhiều giếng mà mỗi giếng dù ở trên đất liền đã không dễ khoan chút nào. Còn khoan giếng ở đáy biển lại là một công việc cồng kềnh và cực kỳ tốn kém hơn nữa.

Thăm dò địa chấn nghiên cứu cấu trúc địa chất của lớp vỏ Trái Đất nhờ các vụ nổ. Người ta khoan một lỗ khoan nhỏ trong đất và kích nổ một lượng thuốc nổ ở đó. Các chất khí giãn nở sinh ra khi nổ làm biến dạng đất, nén ép lớp hạt bao quanh trực tiếp nơi nổ. Các lực đàn hồi phát sinh trong lớp bị nén truyền áp suất sang các lớp lân cận, và từ điểm nổ truyền đi mọi phía trong đá một sóng xung kích đàn hồi (hình 1).

Giả sử dưới lớp đá thứ nhất I ở độ sâu $$S$$ có lớp II cấu tạo từ loại đá có mật độ khác. Độ sâu nằm của lớp II không khó để xác định (xem hình 1):

$$S = \sqrt{S_1^2 - \left(\frac{S_2}{2}\right)^2},$$

trong đó $$S_1 = \frac{1}{2}ABC$$ là quãng đường sóng trực tiếp đi tới lớp II (sóng phản xạ cũng đi đúng quãng đường ấy), $$S_2$$ là khoảng cách dọc theo mặt đất giữa điểm nổ và máy thu địa chấn ghi lại thời điểm sóng phản xạ truyền tới.

Năng lượng của sóng đàn hồi khi truyền qua các lớp đá của Trái Đất bị hấp thụ một phần. Tỷ lệ năng lượng bị hấp thụ phụ thuộc vào tần số dao động của sóng. Khi nổ sẽ hình thành các sóng tần số hạ âm (dưới $$16\ \text{Hz}$$) và âm thanh (từ $$16\ \text{Hz}$$ đến $$20\,000\ \text{Hz}$$). Các sóng ở những tần số này bị các lớp đá hấp thụ tương đối ít, và chính điều đó quyết định việc sử dụng chúng trong thăm dò địa chấn.

![Hình 4: Sơ đồ nguyên lý của thăm dò địa chấn](/public/kvant/1971-10/figures/scan-0007.jpg)

Thăm dò địa chấn được áp dụng thành công để nghiên cứu cấu trúc đáy biển. Nhưng các vụ nổ trong nước lại nguy hiểm đối với đời sống sinh vật biển và gây thiệt hại không thể khắc phục cho nguồn lợi thủy sản. Vì vậy trong thăm dò địa chấn trên biển, người ta buộc phải cho nổ thưa và cách xa nhau, điều đó gây khó khăn cho việc thu thập số liệu chi tiết về cấu trúc của một vùng nào đó.

Định vị tiếng vang (hồi âm) mà các thủy thủ dùng để đo độ sâu của biển và ghi lại địa hình đáy biển có nguyên lý hoạt động giống như thăm dò địa chấn, nhưng khác ở chỗ nó sử dụng sóng siêu âm (tần số từ $$20\,000\ \text{Hz}$$ đến $$60\,000\ \text{Hz}$$).

Việc áp dụng sóng siêu âm trong trường hợp này là có thể vì đường đi của sóng tới và sóng phản xạ nằm hoàn toàn trong nước, nơi dao động siêu âm bị hấp thụ không đáng kể. Nhưng về cấu trúc địa chất của đáy biển thì không thể biết được gì nhờ định vị siêu âm, vì sóng siêu âm bị các lớp đá hấp thụ rất mạnh và tắt dần ngay ở những lớp bùn cát đầu tiên của đáy biển.

Trong những năm gần đây đã phát triển một phương pháp nghiên cứu cấu trúc đáy biển có tên là «định vị địa âm», kết hợp các ưu điểm của cả thăm dò địa chấn lẫn định vị tiếng vang. Định vị địa âm, giống như thăm dò địa chấn, được thực hiện nhờ các sóng tần số âm thanh. Nhưng tần suất phát các xung sóng đàn hồi được tăng lên, tương tự như trong định vị tiếng vang. Điều này trở nên khả thi nhờ việc sử dụng *phóng điện trong nước* — an toàn đối với đời sống sinh vật biển — làm nguồn phát sóng âm.

Phóng điện xảy ra nếu ta nối một nguồn điện áp cao vào hai điện cực nhúng trong nước. Nguồn đó có thể là một bộ tụ điện được nạp tới điện áp cao. Giữa hai điện cực sẽ bùng phát một hồ quang điện với dòng điện vài chục nghìn ampe. Bộ tụ điện khi đó phóng điện, và năng lượng tích trữ trong nó, đạt tới vài chục kilôjun, được giải phóng dưới dạng nhiệt và ánh sáng trong một khoảng thời gian ngắn (bằng khoảng $$0{,}00015\ \text{giây}$$) trong không gian giữa các điện cực. Năng lượng này đủ lớn và tương đương với năng lượng giải phóng khi nổ vài gam trinitrotoluen (TNT — một trong những chất nổ phổ biến nhất). Nhiệt lượng tỏa ra khiến chất lỏng trong khoảng giữa hai điện cực nhanh chóng hóa hơi; hơi giãn nở và kích thích sóng trong nước giống như khi nổ một lượng thuốc nổ trong đất. Sóng này truyền đi mọi phía trong nước. Tới đáy biển, sóng bị phản xạ một phần và hướng lên mặt nước. Phần kia của sóng xuyên sâu vào lớp đá đáy biển rồi lại bị phản xạ một phần tại ranh giới giữa các lớp đá. Các sóng phản xạ từ đáy biển và từ các lớp đáy được thiết bị thu ghi lại.

![Hình 5: Sơ đồ hoạt động của tàu thám hiểm địa âm với nguồn phát tia lửa điện, bộ tụ điện, dây cáp thu tín hiệu và sóng tới, sóng phản xạ](/public/kvant/1971-10/figures/scan-0008.jpg)

Bây giờ ta hãy dành vài phút đứng trên boong một con tàu thám hiểm đang tiến hành thăm dò địa âm. Con tàu có lắp đặt thiết bị thăm dò (hình 5) chạy chậm dọc theo mặt cắt địa chất cần khảo sát. Phía sau đuôi tàu có một sợi cáp thả xuống nước, ở đầu cáp cách mặt nước chừng một mét có gắn hai điện cực. Cứ mỗi $$10$$ giây, từ bộ tụ điện cao áp đặt trên tàu, một xung điện áp cao được cấp vào hai điện cực và giữa chúng lóe lên một tia chớp nhỏ. Có thể cảm nhận một cú giật khá rõ vào thân tàu, và sóng âm lao xuống đáy qua khối nước.

Các sóng phản xạ trên mặt biển được thu bởi một thiết bị thu kéo theo sau tàu, mà các nhà địa vật lý gọi là «dây cáp thu» (hay «bím tóc»). Đó là một ống nhựa mềm chứa đầy dầu, bên trong có các phần tử chuyển đổi năng lượng âm thanh của sóng phản xạ thành các xung điện (phần tử áp điện).

Theo dây cáp nối thiết bị thu với tàu, các xung điện đi tới bộ khuếch đại, và sau khi qua bộ khuếch đại sẽ được máy tự ghi ghi lại. Trong máy tự ghi đặt một dải giấy điện nhạy rộng. Ở mép trên của dải giấy có một «ngòi bút». Khi sóng âm từ vụ phóng điện bắt đầu hành trình xuống đáy, ngòi bút bắt đầu chuyển động ngang qua dải giấy về phía mép dưới, tựa như lặp lại theo tỷ lệ thu nhỏ chuyển động của sóng. Và khi các sóng phản xạ quay về tới dây cáp thu rồi qua bộ khuếch đại truyền tới ngòi bút, ngòi bút sẽ để lại trên giấy nhạy những chấm tương ứng với các lớp đá mà sóng âm đã gặp trên đường đi.

![Hình 6: Minh họa sự hình thành hình ảnh mặt cắt địa chất bằng các dòng chấm trên giấy điện nhạy](/public/kvant/1971-10/figures/scan-0009.jpg)

Trước lần phóng điện tiếp theo, ngòi bút quay trở lại phía trên, giấy được kéo nhích lên một chút, và máy tự ghi lại sẵn sàng ghi nhận các sóng phản xạ mới.

Sau vài phút làm việc, các dòng chấm đứt đoạn trên giấy tạo thành một hình vẽ trực quan và dễ đọc về cấu trúc mặt cắt địa chất đang khảo sát (hình 6).

Phương pháp định vị địa âm không chỉ được áp dụng để tìm kiếm khoáng sản. Nhờ nó có thể giải quyết các bài toán địa chất công trình — chọn vị trí xây đập cho nhà máy thủy điện, chọn nền móng cho các công trình cảng, đê chắn sóng, đường hầm, đường ống, và thậm chí tìm kiếm các thành phố cổ bị chìm dưới nước. Chi phí thăm dò bằng phương pháp này rẻ hơn từ $$5\text{–}10$$ lần so với thăm dò địa chấn và thăm dò bằng khoan giếng.

## Khuếch tán trong kim loại {#bai-3}

*B. Cullity · Vật lý · Trang 10–15*

Khuếch tán là một hiện tượng rất phổ biến trong tự nhiên và có ý nghĩa thực tiễn to lớn. Chúng tôi đăng ở đây bài viết của B. Cullity do nhà xuất bản «Nauka» chuẩn bị cho tập tiếp theo của tuyển tập «Những điều các nhà vật lý suy nghĩ». Bài viết được đăng trên tạp chí *Scientific American*. Bản dịch tiếng Nga do V. K. Fedyanin thực hiện.

Các nhà khoa học Liên Xô đã có những đóng góp đáng kể trong việc nghiên cứu hiện tượng khuếch tán. Những ai muốn tìm hiểu sâu hơn về hiện tượng này có thể tìm thấy nhiều thông tin thú vị trong cuốn sách khoa học phổ thông của Ya. E. Geguzin «Những tiểu luận về khuếch tán trong tinh thể», do nhà xuất bản «Nauka» ấn hành năm 1970.

Mùi nước hoa, như đã biết, có thể cảm nhận được ở một khoảng cách khá xa. Điều đó được giải thích là do hơi nước hoa rất dễ khuếch tán trong không khí. Những giọt chất nhuộm lỏng trong nước cũng dễ dàng khuếch tán khắp bình chứa. Khó hơn nhiều là quan sát sự khuếch tán trong chất rắn. Chính vì lý do này, việc nghiên cứu sự khuếch tán trong chất rắn đã trở thành một trong những hướng nghiên cứu thú vị nhất của vật lý học ngày nay.

Cũng giống như trong nhiều lĩnh vực hoạt động khác của con người, trong trường hợp này kỹ năng thực hành đã đi trước tri thức lý thuyết. Hàng thế kỷ nay, người thợ đã hàn kim loại và luyện thép bằng cách nung sắt rắn trong môi trường giàu cacbon mà chẳng hề có chút khái niệm nào về các quá trình khuếch tán diễn ra trong đó. Mãi đến năm 1896, việc nghiên cứu khoa học về vấn đề này mới bắt đầu.

Nhà luyện kim người Anh, ngài William Roberts-Austen, trong một thí nghiệm đơn giản đã đo sự khuếch tán của vàng vào chì. Ông gắn một đĩa vàng mỏng lên đầu một hình trụ bằng chì nguyên chất dài một inch ($$1\ \text{inch} \approx 2{,}5\ \text{cm}$$), đặt hình trụ này vào lò duy trì nhiệt độ khoảng $$200^\circ\text{C}$$ và giữ trong lò suốt $$10$$ ngày. Sau đó ông cắt hình trụ thành những đĩa mỏng và đo lượng vàng đã khuếch tán vào từng lát cắt của chì. Kết quả cho thấy, một lượng vàng hoàn toàn đo được đã đi xuyên qua cả hình trụ tới tận đầu «tinh khiết»; theo chiều ngược lại, chì cũng khuếch tán vào sâu bên trong đĩa vàng (hình 7). Roberts-Austen phát hiện ra rằng khi được đun nóng và ép chặt vào nhau, một kim loại sẽ khuếch tán vào kim loại kia.

![Hình 7: Minh họa thí nghiệm khuếch tán đầu tiên của Roberts-Austen giữa vàng và chì kèm đồ thị nồng độ vàng theo khoảng cách từ mép trên](/public/kvant/1971-10/figures/scan-0011.jpg)

Từ góc độ cấu tạo nguyên tử của vật chất, tính thấm qua nhau của các vật rắn chẳng có gì là kỳ lạ. Ngày nay chúng ta hiểu rõ rằng ngay cả vật rắn đặc nhất cũng chỉ là một tập hợp các nguyên tử liên kết với nhau khá lỏng lẻo. Trong các tinh thể tạo nên kim loại, các nguyên tử nằm trong một mạng tinh thể cố định tại những vị trí xác định, khó bị xê dịch ra khỏi đó. Tuy nhiên, không hề tồn tại những mạng tinh thể lý tưởng và lấp đầy hoàn toàn. Trong chúng luôn có một số lượng nhất định các nút khuyết, hay «lỗ trống», nơi các nguyên tử khuếch tán có thể «nhảy vào». Khi nhảy sang một nút khuyết nào đó, nguyên tử để lại phía sau một nút khuyết mới. Một nguyên tử lân cận lại có thể chuyển vào nút khuyết này; cứ như thế, bằng những dịch chuyển liên tiếp của các nguyên tử trong mạng, một nguyên tử có thể đi xuyên qua cả tinh thể (hình 8).

Điều gì buộc một nguyên tử rời bỏ chỗ của nó trong mạng tinh thể và «nhảy» vào nút khuyết? Vấn đề là trên thực tế các nguyên tử trong mạng không đứng yên tuyệt đối tại những vị trí cố định. Do chuyển động nhiệt, các nguyên tử liên tục dao động quanh một vị trí trung bình nào đó, hay chính xác hơn là vị trí trung bình giữa các chỗ có thể tồn tại. Biên độ của những dao động này có thể thay đổi rõ rệt từ nguyên tử này sang nguyên tử khác và theo thời gian. Thỉnh thoảng, một nguyên tử đi xa khỏi vị trí cân bằng đến mức có thể nhảy sang một vị trí khuyết lân cận. Xu hướng này tất nhiên tăng mạnh nếu ta đun nóng vật, nhờ đó buộc các nguyên tử dao động dữ dội hơn. Như vậy, tốc độ khuếch tán tăng rất nhanh khi nhiệt độ tăng. Ví dụ, kẽm khuếch tán vào đồng ở $$300^\circ\text{C}$$ nhanh gấp gần $$100$$ triệu lần so với ở nhiệt độ phòng.

Trong thí nghiệm của Roberts-Austen, ở $$200^\circ\text{C}$$ các nguyên tử vàng dao động đủ mạnh để bắt đầu nhảy vào các nút khuyết của mạng tinh thể (điều tương tự cũng xảy ra với các nguyên tử chì). Cuối cùng, nếu thí nghiệm được tiến hành đủ lâu, các nguyên tử vàng sẽ phân bố đồng đều khắp hình trụ chì. Có thể nêu một phép tương tự rất đơn giản: nếu bỏ vào hộp chứa đầy bi trắng vài viên bi đen rồi lắc hộp đủ lâu, các viên bi đen sẽ phân bố đều lẫn trong các viên bi trắng.

![Hình 8: Cơ chế di chuyển của nguyên tử vàng trong mạng tinh thể chì nhờ một nút khuyết duy nhất qua 6 bước liên tiếp](/public/kvant/1971-10/figures/scan-0012.jpg)

Sự khuếch tán của các nguyên tử trong một kim loại nguyên chất (cái gọi là «tự khuếch tán») có thể đo được bằng cách sử dụng một phần rất nhỏ các nguyên tử phóng xạ của chính nguyên tố đó. Chẳng hạn, để đo tốc độ tự khuếch tán trong đồng, cần mạ điện một lượng nhỏ đồng vị phóng xạ của đồng lên đầu một hình trụ đồng thường và nung nóng hình trụ tới một nhiệt độ xác định nào đó. Sau một khoảng thời gian đủ để sự khuếch tán diễn ra, mẫu được cắt thành các lát mỏng và người ta dùng ống đếm Geiger để đo độ phóng xạ của từng lát cắt liên tiếp. Các số liệu này cho phép tính ra tốc độ khuếch tán.

Một kim loại chỉ có thể khuếch tán vào kim loại khác khi có các nút khuyết trong mạng tinh thể, vì nguyên tử của dù hai kim loại khác nhau vẫn có kích thước xấp xỉ cùng bậc độ lớn.

Tuy nhiên, nguyên tử của nguyên tố phi kim có kích thước nhỏ hơn nhiều so với nguyên tử kim loại có thể lách vào giữa các nguyên tử trong tinh thể kim loại. Khi đó sự khuếch tán không phụ thuộc vào các nút khuyết và do vậy diễn ra nhanh hơn nhiều. Một trong những ví dụ quan trọng nhất cho trường hợp này là sự khuếch tán của cacbon vào sắt.

Ở dạng đơn giản nhất, thép là hợp kim của cacbon và sắt. Tính chất của thép thay đổi tùy thuộc vào hàm lượng cacbon trong hợp kim. Thép có hàm lượng cacbon thấp (chẳng hạn khoảng một phần tư phần trăm) không bền lắm và dễ rèn. Tăng hàm lượng cacbon làm cho thép bền hơn nhưng giòn hơn. Một chi tiết máy như bánh răng truyền động cần có bề mặt cứng để chống mài mòn, đồng thời phần lõi bên trong phải đủ đàn hồi để không bị gãy khi chịu va đập đột ngột. Những tính chất đó đạt được nhờ quá trình gọi là *tôi bề mặt* (thấm cacbon). Miếng kim loại được nung nóng và giữ trong khí giàu cacbon, chẳng hạn khí mêtan. Các nguyên tử cacbon từ khí khuếch tán chậm vào thép (hình 9). Sau vài giờ, chúng xâm nhập tới độ sâu cỡ một phần mười hai inch. Bề mặt, hay «lớp vỏ», của miếng thép sau xử lý như vậy chứa khoảng $$1{,}2\%$$ cacbon, trong khi phần bên trong chỉ chứa đúng một phần tư phần trăm (hình 10).

![Hình 9: Sự khuếch tán của nguyên tử cacbon vào mạng tinh thể sắt diễn ra qua các khoảng trống giữa các nguyên tử mà không phụ thuộc vào nút khuyết](/public/kvant/1971-10/figures/scan-0013.jpg)

Hiểu biết về các quá trình xảy ra khi nguyên tử khuếch tán vào kim loại có thể giúp chúng ta nghiên cứu cấu trúc bên trong của kim loại. Nói chung, một miếng kim loại được cấu tạo từ những tinh thể nhỏ, hay «hạt». Cấu trúc bên trong của từng hạt riêng lẻ rất đều đặn — nó là một mạng tinh thể gần như lý tưởng với một số nút khuyết hoặc những sai lệch nhỏ không đáng kể. Nhưng xét toàn thể thì các hạt không tạo thành một cấu trúc có trật tự. Sự sắp xếp tương đối giữa chúng hoàn toàn ngẫu nhiên. Rất hiếm khi mặt của một hạt áp khít vào mặt hạt kia sao cho sự sắp xếp đều đặn của các nguyên tử ở hạt này trông như sự nối tiếp của các nguyên tử ở hạt khác. Thông thường, các mặt hạt này tạo với nhau một góc lệch nào đó gọi là «góc lệch hướng». Các nguyên tử nằm ở vùng ranh giới giữa hai hạt bị cả hai tinh thể hút về phía mình và cuối cùng rơi vào một trong hai tinh thể. Kết quả là trong vùng này xuất hiện mức độ mất trật tự nguyên tử lớn hơn so với bên trong hạt. Các nguyên tử khuếch tán đi qua các vùng ranh giới như thế nhanh hơn nhiều so với đi qua mạng tinh thể đều đặn của chính hạt đó. Người ta biết rõ rằng các nguyên tử kim loại khuếch tán nhanh hơn nhiều trong kim loại hạt mịn — nơi dày đặc các ranh giới hạt — so với kim loại cấu tạo từ các tinh thể lớn.

M. Achter và R. Smoluchowski đã làm một thí nghiệm nhằm làm rõ ảnh hưởng của góc lệch hướng giữa các hạt lên tốc độ khuếch tán. Họ chế tạo một hình trụ đồng gồm các tinh thể dạng sợi lớn xếp sao cho các mặt phẳng mạng tinh thể tạo với nhau những góc nhất định. Vào đầu mẫu đồng này người ta hàn một hợp kim đồng–bạc và nung nóng toàn bộ lên tới nhiệt độ $$675^\circ\text{C}$$. Sau $$10$$ ngày, họ cắt các lát mỏng từ hình trụ và soi dưới kính hiển vi để đánh giá mức độ khuếch tán của bạc theo khoảng cách tới chỗ hàn. Kết quả cho thấy bạc khuếch tán nhanh hơn dọc theo vùng ranh giới giữa các hạt so với bên trong hạt. Qua một số vùng ranh giới có lượng bạc đi qua nhiều hơn một chút so với các vùng khác. Đo các góc lệch hướng ứng với từng vùng ranh giới, Achter và Smoluchowski phát hiện ra những mối liên hệ rất có quy luật. Trong trường hợp góc lệch hướng nhỏ hơn $$20^\circ$$, sự khuếch tán dọc theo ranh giới hạt không nhanh hơn so với xuyên qua hạt. Đối với những vùng có góc lệch hướng trên $$20^\circ$$, tốc độ khuếch tán ở vùng đó tăng lên, đạt cực đại tại góc $$45^\circ$$, sau đó lại giảm xuống. Góc $$45^\circ$$ là một góc lệch hướng tối ưu nào đó. Nếu một phần của mạng tinh thể đối xứng bị xoay đi một góc $$90^\circ$$ so với phần còn lại, thì các hàng nguyên tử của nó lại trở thành sự nối tiếp của các hàng nguyên tử mạng còn lại, và ta lại có một cấu trúc lý tưởng.

![Hình 10: Phân bố hàm lượng cacbon, ảnh vi cấu trúc và đồ thị độ bền của thép tôi bề mặt theo khoảng cách tính từ bề mặt](/public/kvant/1971-10/figures/scan-0014.jpg)

Cơ chế khuếch tán qua nút khuyết trong kim loại mới chỉ được xác lập vững chắc cách đây khoảng $$20$$ năm nhờ các thí nghiệm của E. Kirkendall tại Đại học Wayne. Kirkendall quyết định kiểm chứng một giả thuyết vốn là nền tảng của mọi công trình lý thuyết và thực nghiệm về khuếch tán trong chất rắn. Cho rằng tinh thể là một cấu trúc lý tưởng, các nhà lý thuyết từng tin rằng nếu một số lượng nguyên tử nhất định khuếch tán theo chiều này, thì cũng đúng bấy nhiêu nguyên tử chuyển động theo chiều ngược lại để bảo toàn tính lý tưởng và liên tục của cấu trúc tinh thể.

Tuy nhiên, vào năm 1942, khi nghiên cứu sự khuếch tán trong đồng thau (hợp kim của đồng và kẽm), Kirkendall đã chỉ ra rằng các nguyên tử kẽm khuếch tán nhanh hơn các nguyên tử đồng.

Báo cáo của Kirkendall bị đa số người đọc đánh giá là sai số thực nghiệm. Để thuyết phục những người hoài nghi, Kirkendall cùng cộng tác với A. Smigelskas đã thực hiện một loạt thí nghiệm mới. Họ mạ một lớp đồng dày lên hai mặt đối diện của một thanh đồng thau, và đặt các sợi dây molipđen giữa lớp đồng và thanh đồng thau ở cả hai phía để đánh dấu ranh giới giữa đồng và đồng thau. Sau đó mẫu được nung lên nhiệt độ cao. Nếu các nguyên tử đồng đi vào thanh đồng thau nhanh ngang với tốc độ các nguyên tử kẽm đi ra khỏi nó, thì kích thước ban đầu của thanh đồng thau sẽ không đổi. Điều đó sẽ thể hiện ở việc các dây molipđen đứng yên. Nhưng trên thực tế các dây molipđen đã dịch chuyển vào trong, chứng tỏ thanh đồng thau bị co lại; tức là các nguyên tử kẽm thoát ra khỏi thanh nhanh hơn các nguyên tử đồng đi vào. Dưới kính hiển vi người ta có thể thấy rõ những lỗ rỗng khá lớn hình thành trong thanh do xuất hiện một số lượng lớn nút khuyết tại nơi các nguyên tử kẽm nhanh chóng rời đi.

Các kết quả này được công bố vào năm 1947, và điều ngày nay mang tên «hiệu ứng Kirkendall» đã tạo ra một cơn chấn động thực sự trong giới luyện kim và tất cả các nhà nghiên cứu chất rắn.

Những thí nghiệm cũ được kiểm tra lại, những thí nghiệm mới được tiến hành. Vì hiệu ứng Kirkendall lập tức được phát hiện trong rất nhiều hợp kim khác, không còn chút nghi ngờ nào về việc nó thực sự tồn tại.

Không nghi ngờ gì nữa, việc nghiên cứu sự khuếch tán sẽ làm sâu sắc thêm hiểu biết của chúng ta về tính chất của chất rắn và mọi quy trình kỹ thuật – công nghệ trong đó khuếch tán đóng vai trò then chốt.

## Bức vẽ của Escher {#bai-4}

*L. Limanov · Toán học · Trang 15*

Nếu ta phủ kín mặt phẳng bằng các đa giác sao cho hai đa giác bất kỳ hoặc có chung một cạnh, hoặc có chung một đỉnh, hoặc hoàn toàn không có điểm chung nào, thì cách lát phủ như vậy được gọi là một *bộ lát* (hay lát gạch / parquet).

Trong tạp chí của chúng tôi (xem «Kvant» № 3, 1970, tr. 21), chúng tôi đã nêu một loạt bài toán liên quan đến các bộ lát.

Đối với một số bộ lát, có thể chỉ ra những phép biến hình của mặt phẳng biến các hình tạo nên bộ lát thành nhau sao cho bản thân bộ lát không thay đổi.

Đối với bộ lát cho trên hình dưới đây, các phép biến hình giữ nguyên nó sẽ là phép quay quanh điểm $$O$$ một góc $$60^\circ$$ và phép đối xứng qua đường thẳng $$l$$. Bạn còn có thể chỉ ra những phép biến hình nào khác không làm thay đổi bộ lát này?

![Hình 11: Bộ lát phẳng gồm các đa giác màu với tâm quay O góc 60 độ và trục đối xứng l](/public/kvant/1971-10/figures/scan-0015.jpg)

Một bộ lát thuộc loại hoàn toàn khác bạn có thể thấy trong bức vẽ của họa sĩ Hà Lan Escher (xem trang bìa). Bộ lát này đáng chú ý ở chỗ một trong những phép biến hình giữ nguyên nó là phép phóng đại gấp đôi mọi khoảng cách so với tâm (phép vị tự / đồng dạng). Vì vậy, nói một cách chặt chẽ, trên bức vẽ có vô hạn con thằn lằn nhỏ dần về phía tâm. Bạn hãy thử nghĩ ra những bộ lát khác không đổi qua phép đồng dạng.

## Về một tính chất của các hệ số nhị thức {#bai-5}

*A. I. Shirshov · Toán học · Trang 16–20*

Trong «Kvant» № 6 năm 1970 đã đăng bài viết của D. B. Fuks và M. B. Fuks «Số học các hệ số nhị thức». Trong bài viết này, các tác giả đề xuất bài toán sau: *giả sử $$p$$ là số nguyên tố; hãy tìm xem số $$C_{p^{n+1}}^{p^n} - C_{p^n}^{p^{n-1}}$$ chia hết cho lũy thừa nào của $$p$$*.

Bài toán này đã thu hút sự chú ý của nhiều độc giả của chúng tôi. Tòa soạn đã nhận được thư từ V. G. Gaidalovich (Tashkent), S. P. Krutik (làng Staro-Shcherbinovskaya, vùng Krasnodar), học sinh lớp 9 A. Merkuryev (Leningrad), V. V. Prilensky (Moskva) và nhiều bạn đọc khác gửi những lời giải có mức độ đầy đủ khác nhau.

Chúng tôi đã nhờ nhà đại số lỗi lạc của Liên Xô, Viện sĩ thông tấn Viện Hàn lâm Khoa học Liên Xô A. I. Shirshov trình bày chi tiết lời giải của bài toán đã nêu.

Học sinh hẳn đã quen thuộc với nhiều sách báo khoa học phổ thông về toán học. Chúng thường được viết hết sức đơn giản, chi tiết và dễ hiểu, bằng ngôn ngữ sinh động, tươi sáng, kèm những ví dụ lý thú và tranh ảnh màu sắc — để thu hút bạn đọc, giúp bạn đọc dễ dàng nắm bắt tài liệu.

Thế còn các bài báo toán học nghiêm túc trên những tạp chí khoa học uy tín thì được viết ra sao? Bài viết của A. I. Shirshov giới thiệu dưới đây sẽ mang lại hình dung về phong cách trình bày toán học khoa học. Về nội dung, nó hoàn toàn vừa sức với học sinh trung học phổ thông, nhưng được viết có chủ ý theo kiểu các bài báo gửi đăng chẳng hạn trên tạp chí «Báo cáo Viện Hàn lâm Khoa học Liên Xô» (*Doklady AN SSSR*).

Phong cách toán học khoa học được đặc trưng bởi sự cô đọng và súc tích. Thông thường, phần trình bày được chia thành từng bậc riêng biệt — các *bổ đề*, đi dần lên từng bậc ta sẽ tới kết quả cuối cùng — *định lý*. Một bài báo khoa học luôn nêu rõ cách đặt bài toán, giải thích các khái niệm và ký hiệu được đưa vào, cùng danh mục tài liệu tham khảo. Các phép chứng minh không được tái hiện từng chi tiết nhỏ mà chỉ vạch ra ý tưởng và hướng lập luận chung. Vì thế, đọc một bài báo như vậy chỉ có thể thực hiện khi cầm bút chì và giấy trong tay, tự khôi phục các bước biến đổi trung gian; hiểu được nội dung của nó đòi hỏi sự tập trung và tư duy độc lập nhất định.

Những người yêu toán hẳn sẽ thấy rất thú vị khi làm quen với phong cách trình bày toán học khoa học.

Trong bài báo [1] có nêu giả thuyết rằng các số dạng $$C_{p^k}^{p^{k-1}} - C_{p^{k-1}}^{p^{k-2}}$$, trong đó $$p$$ là số nguyên tố, chia hết cho một lũy thừa khá cao của $$p$$. Tuy nhiên, khẳng định này mới chỉ được chứng minh trong trường hợp $$p = 2$$ (định lý 5 trong [1]).

Ghi chú này dành cho việc chứng minh một định lý tổng quát hơn.

Mọi số $$m, k, t, s$$ v.v. được xét dưới đây đều là số tự nhiên, trong đó $$p$$ là số nguyên tố. Ký hiệu $$(m, n)$$, như thường lệ, biểu thị ước chung lớn nhất của hai số $$m$$ và $$n$$. Bằng ký hiệu $$[k, s]_n$$ ta sẽ chỉ tích của tất cả các số tự nhiên $$t$$ sao cho $$k \le t \le s$$ và $$(t, n) = 1$$; ví dụ, $$[7, 19]_3 = 7 \cdot 8 \cdot 10 \cdot 11 \cdot 13 \cdot 14 \cdot 16 \cdot 17 \cdot 19$$. Ta cũng nhắc lại rằng $$n! = 1 \cdot 2 \cdot \ldots \cdot (n - 1)n$$ và

$$C_n^m = \frac{n!}{m!(n - m)!}. \qquad (1)$$

**Bổ đề 1.** $$1^2 + 2^2 + 3^2 + \ldots + n^2 = \frac{n(n + 1)(2n + 1)}{6}.$$

Đây là công thức Archimedes quen thuộc, chứng minh bằng quy nạp (xem [2], tr. 16).

**Bổ đề 2.** $$1^2 + 3^2 + 5^2 + \ldots + (2n - 1)^2 = C_{2n+1}^3.$$

Chứng minh bằng quy nạp (xem [2], tr. 17).

**Bổ đề 3.** Nếu hai số $$m$$ và $$s$$ thỏa mãn $$1 \le s < m$$ và $$(m, s) = 1$$, thì tồn tại duy nhất một số $$s'$$, $$1 \le s' < m$$, sao cho $$ss' - 1$$ chia hết cho $$m$$, tức là

$$ss' - 1 = mr. \qquad (2)$$

*Chứng minh.* Chỉ cần chứng tỏ rằng trong các số $$1, 2, \ldots, m - 1$$ có duy nhất một số $$s'$$ sao cho $$ss'$$ chia cho $$m$$ dư $$1$$. Ta xét các số

$$s, 2s, 3s, \ldots, (m - 1)s. \qquad (3)$$

Như đã biết (xem [3]), tập hợp các số nguyên được chia thành $$m$$ lớp, mỗi lớp gồm tất cả các số cho cùng một số dư khi chia cho $$m$$. Hiển nhiên không có số nào trong dãy (3) thuộc lớp các số chia hết cho $$m$$. Ngoài ra, không thể có hai số nào trong dãy (3) thuộc cùng một lớp, bởi nếu hai số của (3) chia cho $$m$$ cho cùng một số dư thì khi lấy số lớn trừ số bé, ta sẽ thu được một số thuộc (3) chia hết cho $$m$$.

Như vậy, $$m - 1$$ số trong dãy (3) thuộc các lớp khác nhau gồm các số không chia hết cho $$m$$; có đúng $$m - 1$$ lớp như vậy. Do đó, mỗi lớp trong số các lớp này chứa đúng một số của dãy (3), và cụ thể, có một và chỉ một số trong (3) chia cho $$m$$ dư $$1$$.

**Bổ đề 4.** Nếu $$s_1, \ldots, s_q$$ là tất cả các số phân biệt sao cho $$1 \le s_i < m$$ và $$(m, s_i) = 1$$ với $$i = 1, \ldots, q$$, thì các số $$s_1', \ldots, s_q'$$, mỗi số có tính chất đã nêu trong bổ đề 3, có thể chỉ khác thứ tự so với các số $$s_1, \ldots, s_q$$.

*Chứng minh.* Dựa trên đẳng thức $$s_i s_i' - 1 = mr_i$$ (xem (2)), ta kết luận $$(m, s_i') = 1$$, $$i = 1, \ldots, q$$. Tiếp theo, các số $$s_1', \ldots, s_q'$$ đôi một phân biệt. Thật vậy, giả sử $$s_i' = s_j'$$, và không mất tính tổng quát giả sử $$s_i > s_j$$; khi đó hiệu của hai số $$s_i s_i' - 1$$ và $$s_j s_j' - 1$$ phải chia hết cho $$m$$, nhưng điều này là không thể do $$(m, s_i') = 1$$ và $$0 < s_i - s_j < m$$.

Do đó, $$s_1', \ldots, s_q'$$ là tất cả các số phân biệt sao cho $$1 \le s_i' < m$$ và $$(m, s_i') = 1$$ với $$i = 1, \ldots, q$$. Bổ đề được chứng minh.

**Bổ đề 5.** Nếu $$(m, s) = 1$$ và $$\frac{a}{s(m - s)}$$ là số nguyên, thì số

$$\frac{a}{s(m - s)} + a(s')^2$$

chia hết cho $$m$$.

*Chứng minh.* Sử dụng công thức (2), ta có

$$\frac{a}{s(m - s)} + a(s')^2 = \frac{a}{s(m - s)} \{1 + ss'(m - s)s'\} = \frac{a}{s(m - s)} \{1 + (mr + 1)(ms' - mr - 1)\} = mt,$$

trong đó số $$t$$ dễ dàng tính ra (khi cần thiết).

**Bổ đề 6.** Số

$$M = [1, p^{k-1}]_p \left\{ \frac{1}{1 \cdot (p^{k-1} - 1)} + \frac{1}{2(p^{k-1} - 2)} + \ldots + \frac{1}{(p - 1)(p^{k-1} - p + 1)} + \frac{1}{(p + 1)(p^{k-1} - p - 1)} + \ldots + \frac{1}{(p^{k-1} - 1) \cdot 1} + 1^2 + 2^2 + \ldots + (p - 1)^2 + (p + 1)^2 + \ldots + (p^{k-1} - 1)^2 \right\}$$

(trong biểu thức ở ngoặc nhọn liệt kê tất cả các số nguyên tố cùng nhau với $$p$$) là số nguyên và chia hết cho $$p^{k-1}$$.

*Chứng minh.* Nếu lấy $$m = p^{k-1}$$, thì các số

$$1, 2, \ldots, p - 1, p + 1, \ldots, p^2 - 1, p^2 + 1, \ldots, p^{k-1} - 1 \qquad (4)$$

thỏa mãn điều kiện của bổ đề 4. Vì vậy, thực hiện việc hoán vị cần thiết các số hạng trong ngoặc nhọn, ta có thể biểu diễn số $$M$$ dưới dạng tổng các số có dạng

$$[1, p^{k-1}]_p \left\{ \frac{1}{s(p^{k-1} - s)} + (s')^2 \right\},$$

trong đó $$s$$ nhận các giá trị (4). Từ định nghĩa ký hiệu $$[1, p^{k-1}]_p$$ suy ra rằng $$\frac{[1, p^{k-1}]_p}{s(p^{k-1} - s)}$$ là số nguyên, và do đó áp dụng bổ đề 5 ta hoàn tất phép chứng minh.

**Bổ đề 7.**

$$(p^k c)! = [1, p^k c]_p (p^{k-1} c)! p^{p^{k-1} c}. \qquad (5)$$

*Chứng minh.* Tích các thừa số ở vế trái của đẳng thức (5) không chia hết cho $$p$$ hiển nhiên cho thừa số đầu tiên ở vế phải của đẳng thức này. Dễ thấy rằng ở vế trái của đẳng thức (5) còn có $$p^{k-1} c$$ thừa số chia hết cho $$p$$; chia mỗi thừa số đó cho $$p$$, ta thu được hai thừa số tiếp theo ở vế phải của đẳng thức (5).

**Bổ đề 8.**

$$(p^k)! = [1, p^k]_p [1, p^{k-1}]_p \ldots [1, p^2]_p [1, p]_p p^{\frac{p^k - 1}{p - 1}},$$

$$(p^k - p^{k-1})! = [1, p^k - p^{k-1}]_p [1, p^{k-1} - p^{k-2}]_p \ldots [1, p^2 - p]_p [1, p - 1]_p p^{p^{k-1} - 1}.$$

Chứng minh cả hai công thức không khó thực hiện bằng quy nạp theo $$k$$ có vận dụng bổ đề 7.

**Bổ đề 9.**

$$C_{p^k}^{p^{k-1}} - C_{p^{k-1}}^{p^{k-2}} = p \frac{[p^k - p^{k-1}, p^k]_p - [1, p^{k-1}]_p}{[1, p^{k-1} - p^{k-2}]_p [1, p^{k-2} - p^{k-3}]_p \ldots [1, p^2 - p]_p [1, p - 1]_p}.$$

*Chứng minh.* Biểu thức ở vế phải đẳng thức này thu được bằng những biến đổi không phức tạp từ vế trái của nó nếu dùng công thức (1) và bổ đề 8.

**Bổ đề 10.** Với mọi số nguyên $$\alpha, x_1, \ldots, x_n$$, đẳng thức sau luôn đúng:

$$(\alpha + x_1)(\alpha + x_2) \ldots (\alpha + x_n) - x_1 x_2 \ldots x_n = \alpha x_1 x_2 \ldots x_n \left( \frac{1}{x_1} + \frac{1}{x_2} + \ldots + \frac{1}{x_n} \right) + \alpha^2 N,$$

trong đó $$N$$ là một số nguyên nào đó.

*Chứng minh.* Khi $$n = 1$$, đẳng thức hiển nhiên đúng. Ta áp dụng phương pháp quy nạp:

$$(\alpha + x_1) \ldots (\alpha + x_{n-1})(\alpha + x_n) - x_1 \ldots x_{n-1} x_n =$$

$$= \left\{ x_1 \ldots x_{n-1} + \alpha x_1 \ldots x_{n-1} \left( \frac{1}{x_1} + \ldots + \frac{1}{x_{n-1}} \right) + \alpha^2 N_1 \right\} (\alpha + x_n) - x_1 \ldots x_n =$$

$$= \alpha x_1 \ldots x_{n-1} + \alpha x_1 \ldots x_n \left( \frac{1}{x_1} + \ldots + \frac{1}{x_{n-1}} \right) + \alpha^2 x_1 \ldots x_{n-1} \left( \frac{1}{x_1} + \ldots + \frac{1}{x_{n-1}} \right) + \alpha^3 N_1 + \alpha^2 N_1 x_n =$$

$$= \alpha x_1 \ldots x_{n-1} x_n \left( \frac{1}{x_1} + \ldots + \frac{1}{x_{n-1}} + \frac{1}{x_n} \right) + \alpha^2 N,$$

điều phải chứng minh.

**Bổ đề 11.**

$$[p^k - p^{k-1}, p^k]_p - [1, p^{k-1}]_p = \frac{1}{2} p^{2k-1}(p - 1)[1, p^{k-1}]_p \left\{ \frac{1}{1 \cdot (p^{k-1} - 1)} + \ldots + \frac{1}{(p - 1)(p^{k-1} - p + 1)} + \frac{1}{(p + 1)(p^{k-1} - p - 1)} + \ldots + \frac{1}{(p^{k-1} - 1) \cdot 1} \right\} + p^{4k-2} Q, \qquad p > 2;$$

$$[2^k - 2^{k-1}, 2^k]_2 - [1, 2^{k-1}]_2 = 2^{2k-2}[1, 2^{k-1}]_2 \left\{ \frac{1}{1 \cdot (2^{k-1} - 1)} + \frac{1}{3(2^{k-1} - 3)} + \ldots + \frac{1}{(2^{k-1} - 1) \cdot 1} \right\} + 2^{4k-2} Q$$

(trong các biểu thức ở ngoặc nhọn liệt kê tất cả các số nguyên tố cùng nhau với $$p$$ và $$2$$ tương ứng).

*Chứng minh.* Hiển nhiên là

$$(p^k - p^{k-1} + s)(p^k - s) = p^{2k-1}(p - 1) + s(p^{k-1} - s).$$

Bây giờ ta viết khai triển tích $$[p^k - p^{k-1}, p^k]_p$$ và nhờ đẳng thức trên, nhân từng cặp các thừa số cách đều hai đầu:

$$[p^k - p^{k-1}, p^k]_p = (p^k - p^{k-1} + 1)(p^k - p^{k-1} + 2) \ldots (p^k - p^{k-1} + p - 1)(p^k - p^{k-1} + p + 1) \ldots (p^k - 2)(p^k - 1) =$$

$$= \{p^{2k-1}(p - 1) + 1(p^{k-1} - 1)\} \{p^{2k-1}(p - 1) + 2(p^{k-1} - 2)\} \ldots \{p^{2k-1}(p - 1) + (p - 1)(p^{k-1} - p + 1)\} \{p^{2k-1}(p - 1) + (p + 1)(p^{k-1} - p - 1)\} \ldots \left\{ p^{2k-1}(p - 1) + \frac{1}{2}(p^{k-1} - 1) \frac{1}{2}(p^{k-1} + 1) \right\}.$$

Ta biến đổi biểu thức thu được theo bổ đề 10, lấy $$\alpha = p^{2k-1}(p - 1)$$ và chọn các số $$x_i$$ là

$$1 \cdot (p^{k-1} - 1),\ 2(p^{k-1} - 2),\ \ldots,\ \frac{1}{2}(p^{k-1} - 1)\frac{1}{2}(p^{k-1} + 1).$$

Nhận xét rằng

$$1(p^{k-1} - 1) \cdot 2(p^{k-1} - 2) \ldots \frac{1}{2}(p^{k-1} - 1)\frac{1}{2}(p^{k-1} + 1) = [1, p^{k-1}]_p,$$

ta có thể viết:

$$[p^k - p^{k-1}, p^k]_p = [1, p^{k-1}]_p + p^{2k-1}(p - 1)[1, p^{k-1}]_p \cdot \frac{1}{2} \left\{ \frac{2}{1(p^{k-1} - 1)} + \ldots + \frac{2}{\frac{1}{2}(p^{k-1} - 1)\frac{1}{2}(p^{k-1} + 1)} \right\} + p^{4k-2} Q =$$

$$= [1, p^{k-1}]_p + \frac{1}{2} p^{2k-1}(p - 1)[1, p^{k-1}]_p \left\{ \frac{1}{1(p^{k-1} - 1)} + \ldots + \frac{1}{(p^{k-1} - 1) \cdot 1} \right\} + p^{4k-2} Q,$$

điều đó chứng minh bổ đề với $$p > 2$$.

Trường hợp $$p = 2$$ được xét theo đúng sơ đồ như vậy.

**Bổ đề 12.**

$$1^2 + 2^2 + \ldots + (p - 1)^2 + (p + 1)^2 + \ldots + (p^{k-1} - 1)^2 = \frac{1}{6} p^{k-1}(p^{k-1} + 1)(2p^{k-1} + 1) - p^k L, \qquad p > 2$$

(ở vế trái liệt kê tất cả các số nguyên tố cùng nhau với $$p$$).

*Chứng minh.* Chỉ cần biểu diễn vế trái dưới dạng

$$\sum_{i=1}^{p^{k-1}} i^2 - p^2 \sum_{i=1}^{p^{k-2}} i^2$$

và tính cả hai tổng theo bổ đề 1.

**Định lý.** Các đẳng thức sau đây đúng:

$$C_{p^k}^{p^{k-1}} - C_{p^{k-1}}^{p^{k-2}} = p^{3k-1} R, \qquad p > 3;$$

$$C_{3^k}^{3^{k-1}} - C_{3^{k-1}}^{3^{k-2}} = 3^{3k-2} S;$$

$$C_{2^k}^{2^{k-1}} - C_{2^{k-1}}^{2^{k-2}} = 2^{3k-3} T,$$

trong đó $$k \ge 3$$, còn $$R, S, T$$ là những số nguyên nào đó.

Chứng minh định lý được thực hiện bằng cách sử dụng liên tiếp các bổ đề 9, 11, 6, 12, 2.

*Nhận xét.* Từ phép chứng minh định lý còn có thể thấy thêm rằng các số $$S$$ và $$T$$ nêu trong định lý không chia hết cho $$3$$ và $$2$$ tương ứng. Tác giả không biết trong trường hợp tổng quát thì ra sao — số $$R$$ có chia hết cho $$p$$ hay không.

**Tài liệu trích dẫn**

1. Fuks D. B., Fuks M. B., *Số học các hệ số nhị thức*, «Kvant» № 6, 1970, tr. 17–25.
2. Sominsky I. S., *Phương pháp quy nạp toán học*, M., Fizmatgiz, 1961.
3. Egorov A. A., *Đồng dư thức theo môđun và số học phần dư*, «Kvant» № 5, 1970, tr. 27–33.

*Ghi chú của tòa soạn.* Theo thông báo của bạn đọc Yu. Trakhtman (Dnepropetrovsk), anh đã tìm được một số điều kiện để các số $$R, S, T$$ trong định lý không chia hết cho $$p, 3, 2$$ tương ứng. Tuy nhiên, kết quả này được phát biểu bằng những thuật ngữ chưa quen thuộc với học sinh và được chứng minh bằng các phương tiện không sơ cấp.

## Cơ học của con quay đang xoay {#bai-6}

*S. A. Krivoshlykov · Vật lý · Trang 21–25*

Tòa soạn tạp chí chúng tôi nhận được một bức thư:

«Em mua một con quay ở cửa hàng “Đồ chơi”. Khi quay, nó tự lật ngược lại và bắt đầu quay trên cán cầm.

Em muốn biết những định luật vật lý nào nằm ở nền tảng chuyển động của nó? Làm thế nào để tính toán kích thước của con quay?

Học sinh lớp 10 trường trung học Titarevskaya, V. Tkachev»

Chúng tôi nghĩ rằng câu trả lời cho bức thư này sẽ thú vị với nhiều độc giả của chúng tôi. Dưới đây chúng tôi đăng bài viết của học sinh lớp 10 trường № 45 thành phố Kiev, Sergey Krivoshlykov, chứa lời giải đáp cho các câu hỏi đã nêu. Đây là bản báo cáo của em tại Hội nghị khoa học học sinh Kiev lần thứ IV, có chỉnh sửa đôi chút.

Con quay mà Tkachev nhắc tới (người ta thường gọi nó là *con quay Thomson* hay con quay lật ngược) là một quả cầu nhỏ bị cắt phẳng phần đỉnh. Ở giữa mặt cắt có một chiếc cán — trục để ta vặn cho con quay quay (hình 12; các kích thước ghi bằng milimét).

Nếu ta xoay con quay khi mặt cầu hướng xuống dưới, nó vừa quay vừa nghiêng dần, nằm ngang ra, chạm cán cầm xuống mặt bàn, rồi bật đứng lên trên cán và tiếp tục quay êm ả trên cán với phần cầu hướng lên trên (hình 13). Khi tốc độ quay giảm xuống, con quay lại quay trở về vị trí ban đầu. Hành vi như thế của con quay thoạt nhìn có vẻ rất kỳ lạ. Khi nhảy lên đứng trên cán, con quay đã làm tăng thế năng của mình. Điều gì buộc nó làm như vậy? Bởi ai cũng biết mọi hệ đều có xu hướng chuyển về trạng thái có thế năng cực tiểu. Ta hãy xét các hiện tượng liên quan đến sự quay của một vật rắn quanh trục của nó.

Lấy một bánh đà lớn (ví dụ một bánh xe đạp) có thể quay tự do quanh một trục nằm ngang cứng.

![Hình 12: Con quay Thomson với các kích thước tính bằng milimét (đường kính 35 mm, chiều cao phần cầu 30 mm, chiều dài cán 10 mm)](/public/kvant/1971-10/figures/scan-0021.jpg)

![Hình 13: Bốn giai đoạn liên tiếp khi con quay Thomson tự nghiêng và lật ngược để đứng quay trên cán cầm](/public/kvant/1971-10/figures/scan-0022.jpg)

Sau khi cho bánh đà quay tít, ta thử nắm hai tay vào trục và xoay nó trong mặt phẳng thẳng đứng (như mũi tên màu xanh lá trên hình 14). Ta sẽ cảm thấy một lực cản đáng kể đối với chuyển động xoay này. Bánh đà đang quay có xu hướng bảo toàn mômen động lượng của mình (cả về độ lớn lẫn hướng, tức là bảo toàn vận tốc góc quay và hướng của trục quay; xem thêm bài viết của A. K. Kikoin «Chuyển động quay của các vật», «Kvant» № 1, 1971). Ta hãy dùng lực mạnh hơn. Kỳ lạ thay, ta sẽ không thu được chuyển động xoay như dự kiến và hướng dự kiến. Trục bánh xe không xoay trong mặt phẳng thẳng đứng như ta muốn, mà xoay trong *mặt phẳng nằm ngang* theo hướng mũi tên màu đỏ.

Dẫu vậy, điều này chỉ bất ngờ ở cái nhìn đầu tiên. Như chúng ta biết, trong chuyển động quay của vật rắn, vectơ mômen ngoại lực bằng tốc độ biến thiên của vectơ mômen động lượng: $$\mathbf{M} = \frac{\Delta(I\boldsymbol{\omega})}{\Delta t}$$ (tương tự như trong chuyển động thẳng, ngoại lực tác dụng lên vật bằng tốc độ biến thiên động lượng của vật: $$\mathbf{F} = \frac{\Delta(m\mathbf{v})}{\Delta t}$$). Do đó, vectơ biến thiên mômen động lượng $$\Delta(I\boldsymbol{\omega})$$ của bánh đà trong khoảng thời gian nhỏ $$\Delta t$$ song song với vectơ mômen lực $$\mathbf{M}$$ của các lực $$\mathbf{F}$$ (hình 15), tức là nằm trong mặt phẳng nằm ngang. Vectơ mômen động lượng mới cũng nằm trong chính mặt phẳng đó. Hơn nữa, vì vectơ $$\mathbf{M}$$ vuông góc với vectơ $$I\boldsymbol{\omega}$$, nên độ biến thiên mômen động lượng $$\Delta(I\boldsymbol{\omega})$$ vuông góc với chính vectơ mômen động lượng $$I\boldsymbol{\omega}$$. (Trên hình 15, vectơ $$\Delta(I\boldsymbol{\omega})$$ được vẽ lớn quá tỷ lệ cho dễ nhìn.) Vì vậy, trong trường hợp này mômen động lượng không thay đổi về độ lớn mà chỉ đổi hướng. Điều đó có nghĩa là vận tốc góc quay của bánh đà quanh trục nằm ngang của nó cũng không đổi.

Nếu ta cũng xoay trục như vậy trong trường hợp bánh đà quay theo chiều ngược lại, thì trục vẫn sẽ quay trong mặt phẳng nằm ngang, nhưng theo chiều ngược lại.

![Hình 14: Thí nghiệm tác dụng cặp lực làm xoay trục bánh xe đạp đang quay và hướng dịch chuyển thực tế của trục trong mặt phẳng nằm ngang](/public/kvant/1971-10/figures/scan-0022.jpg)

![Hình 15: Biểu diễn vectơ lực F, mômen lực M, mômen động lượng Iω và độ biến thiên Δ(Iω) của bánh đà](/public/kvant/1971-10/figures/scan-0022.jpg)

Sự lệch đi của trục một vật đang quay nhanh theo phương vuông góc với mặt phẳng tác dụng của các lực quay được gọi là *hiện tượng tiến động*.

Nếu mômen ngoại lực không đổi thì tốc độ biến thiên của vectơ $$I\boldsymbol{\omega}$$ cũng không đổi ($$\frac{\Delta(I\boldsymbol{\omega})}{\Delta t} = \text{const}$$).

Trong trường hợp này, trục bánh đà quay với một vận tốc góc $$\Omega$$ nào đó, gọi là *vận tốc góc tiến động*. Mômen lực tác dụng lên bánh đà càng lớn thì vận tốc góc tiến động càng lớn:

$$\Omega = \frac{\Delta\varphi}{\Delta t} = \frac{\frac{\Delta(I\boldsymbol{\omega})}{I\boldsymbol{\omega}}}{\Delta t} = \frac{\Delta(I\boldsymbol{\omega})}{\Delta t} \cdot \frac{1}{I\boldsymbol{\omega}} = \frac{M}{I\boldsymbol{\omega}}$$

(vì góc $$\Delta\varphi$$ nhỏ nên $$\Delta\varphi = \frac{\Delta(I\boldsymbol{\omega})}{I\boldsymbol{\omega}}$$).

Cũng rõ ràng là bánh đà quay càng nhanh ($$\omega$$ và $$I\omega$$ càng lớn), thì với cùng một mômen ngoại lực, vận tốc góc tiến động càng nhỏ (vì góc $$\Delta\varphi$$ trong thời gian $$\Delta t$$ càng nhỏ, xem hình 15).

Ta hãy xét một con quay hình đĩa thông thường đang quay. Lúc mới quay, khi vận tốc góc còn lớn, trục của nó gần như thẳng đứng. Sau đó vận tốc góc quay giảm dần dưới tác dụng của lực ma sát tại điểm $$A$$ và ma sát với không khí, và con quay bắt đầu tiến động quanh trục thẳng đứng, vẽ nên một mặt nón có đỉnh tại $$A$$ (hình 16). Tại sao điều này xảy ra?

Ta xét các lực tác dụng lên con quay. Trọng lực $$P$$ và phản lực của mặt tựa $$N$$ tạo thành một ngẫu lực có xu hướng làm đổ con quay. Điều đó khiến trục con quay dịch chuyển vuông góc với mặt phẳng tác dụng của hai lực này, tức là tiến động. Hướng dịch chuyển của trục được chỉ bằng mũi tên màu đỏ trên hình 16. Khi tiến động, trục con quay vạch ra một mặt nón có đỉnh tại điểm $$A$$.

Cần lưu ý rằng sự tiến động của trục con quay đã tồn tại ngay từ lúc bắt đầu quay do cú đẩy không tránh khỏi mà ta truyền cho nó khi vặn (không thể quay con quay một cách lý tưởng hoàn hảo), nhưng sự tiến động lúc đó rất nhỏ.

Ngoài mômen của ngẫu lực $$P$$ và $$N$$, lên con quay còn tác dụng mômen của lực ma sát $$F_{\text{ms}}$$ đối với khối tâm của con quay. Hình 17 cho thấy đầu nhọn phóng đại của con quay. Nếu điểm tiếp xúc của đầu nhọn với mặt phẳng không nằm trên trục quay của con quay (con quay đã nghiêng), thì mômen của lực ma sát nằm trong mặt phẳng hình vẽ và hướng về phía đường thẳng đứng. Độ biến thiên mômen động lượng của con quay do mômen lực ma sát gây ra cũng hướng về phía trục; do đó nhờ ma sát mà trục con quay có xu hướng chiếm vị trí thẳng đứng. Có thể dễ dàng kiểm chứng điều này nếu ta thả cho con quay quay ở tư thế nghiêng. Sau một thời gian, trục của nó sẽ dựng thẳng đứng. Mômen của các lực ma sát hướng về đường thẳng đứng (quy tắc cái vặn nút chai), do đó độ biến thiên mômen động lượng của con quay cũng hướng về đường thẳng đứng, và trục con quay cố gắng dựng vuông góc với mặt phẳng quay.

![Hình 16: Hiện tượng tiến động của con quay đĩa thông thường dưới tác dụng của ngẫu lực P và N](/public/kvant/1971-10/figures/scan-0023.jpg)

![Hình 17: Đầu nhọn phóng đại của con quay, điểm tiếp xúc, lực ma sát và mômen lực ma sát hướng về phía đường thẳng đứng](/public/kvant/1971-10/figures/scan-0023.jpg)

![Hình 18: Vị trí trọng tâm O' của con quay Thomson khi bị nghiêng so với tâm hình học O](/public/kvant/1971-10/figures/scan-0024.jpg)

![Hình 19: Quả cầu buộc dây quay nhanh quanh trục thẳng đứng vươn lên cao minh họa sự nâng trọng tâm](/public/kvant/1971-10/figures/scan-0024.jpg)

![Hình 20: Điểm tựa chuyển từ A sang B khi cán con quay chạm mặt bàn](/public/kvant/1971-10/figures/scan-0024.jpg)

Như vậy, lên con quay bị nghiêng có hai mômen lực tác dụng: mômen của ngẫu lực phản lực mặt tựa – trọng lực và mômen của lực ma sát. Chuyển động của con quay luôn diễn ra khi có mặt đồng thời cả hai mômen này.

Bây giờ ta quay trở lại con quay Thomson và thử giải thích hành vi của nó. Vì con quay Thomson cấu tạo từ một hình cầu bị cắt chỏm phía trên nên trọng tâm của nó nằm *thấp hơn* tâm hình học của quả cầu ban đầu. Khi vặn cho con quay quay, ta vô tình làm lệch trục của nó khỏi phương thẳng đứng. Nhưng do con quay có dạng mặt cầu nên điểm tựa của nó thay đổi khi nghiêng đi như thế. Còn trục quay của con quay vẫn giữ nguyên — thẳng đứng — và không còn trùng với trục hình học của nó nữa. Và vì trọng tâm của con quay nằm thấp hơn tâm hình học của quả cầu nên khi bị nghiêng, trọng tâm không còn nằm trên trục quay nữa (hình 18). Nó chiếm vị trí $$O'$$ và quay cùng với con quay quanh trục thẳng đứng. Khi quay với vận tốc góc lớn, trọng tâm của con quay sẽ dâng lên cao hệt như quả bóng nhỏ buộc vào sợi dây dâng lên khi ta quay dây như trên hình 19.

Con quay không dừng lại ở tư thế nằm ngang mà theo quán tính vượt qua nó, để cán cầm chạm vào mặt phẳng quay (hình 13). Ngay khi điều đó xảy ra, điểm tựa của con quay nhảy từ điểm $$A$$ sang điểm $$B$$ (hình 20), và con quay vừa quay vừa tiến động quanh trục $$BB'$$. Nói cách khác, con quay Thomson sẽ cư xử giống như một con quay «bình thường». Dưới tác dụng của mômen lực ma sát, nó đưa trục của mình trùng với trục thẳng đứng $$BB'$$ và tiếp tục quay với phần cầu hướng lên trên.

Từ những lập luận trên có thể thấy rằng ta có được hành vi kỳ lạ đến thế của con quay Thomson chính là nhờ lực ma sát. Thật vậy, nếu không có lực ma sát thì sau khi đập cán xuống mặt phẳng, con quay sẽ quay trở lại tư thế nằm ngang và cứ quay như thế chừng nào vận tốc góc còn đủ lớn. Rồi sau đó dưới tác dụng của mômen trọng lực, nó sẽ quay trở về tư thế ban đầu (hình 13).

![Hình 21: Vết xoắn ốc trên con quay Thomson quay trên mặt phẳng phủ phấn mỏng nhìn từ dưới và nhìn từ bên cạnh](/public/kvant/1971-10/figures/scan-0025.jpg)

Với con quay Thomson có thể làm một thí nghiệm thú vị. Nếu thả con quay quay trên một mặt phẳng phủ một lớp phấn (bột) mỏng, phấn sẽ để lại trên bề mặt con quay một dấu vết — quỹ đạo của điểm tiếp xúc giữa con quay và mặt phẳng. Dấu vết này được thể hiện trên hình 21. Đường vạch trên con quay cuộn lại theo hình xoắn ốc, nhưng tại đường xích đạo của quả cầu nó bắt đầu xoắn ngược lại. Tại sao điều này xảy ra? Định luật bảo toàn mômen động lượng đòi hỏi con quay phải quay theo *cùng một chiều*, cả ở tư thế ban đầu lẫn ở tư thế bị lật ngược. Giả sử ta quay con quay theo chiều kim đồng hồ (nếu nhìn từ trên xuống). Nếu con quay cứ lật ngược mà không ngừng quay quanh trục của chính mình thì khi đã lộn ngược, nó sẽ quay *ngược chiều kim đồng hồ*. Vì vậy, để định luật bảo toàn mômen động lượng được thỏa mãn, tại một thời điểm nào đó con quay phải ngừng quay quanh trục đi qua cán của nó, rồi bắt đầu quay theo chiều ngược lại. Căn cứ vào hình 21, điều này xảy ra đúng vào lúc con quay nằm ngang.

Còn về việc tính toán kích thước của con quay, nó có thể có kích thước bất kỳ, miễn sao trọng tâm của nó không trùng với tâm hình học của hình cầu dùng để chế tạo nó.

## Các bài toán về giải đấu cờ vua {#bai-7}

*Tòa soạn · Bài toán · Trang 25*

*(Chúng ta giả thiết rằng các kỳ thủ thi đấu vòng tròn một lượt, tức là hai kỳ thủ bất kỳ gặp nhau đúng một ván.)*

1. Có $$8$$ kỳ thủ tham gia một giải đấu. Tất cả họ đều đạt số điểm khác nhau, trong đó người giành giải nhì đạt số điểm bằng đúng tổng số điểm của tất cả các kỳ thủ xếp từ hạng $$5$$ đến hạng $$8$$. Hỏi kỳ thủ xếp hạng $$3$$ và kỳ thủ xếp hạng $$5$$ đã thi đấu với nhau kết quả thế nào?

2. Có hai học sinh lớp 7 và một số học sinh lớp 8 tham gia một giải đấu. Các học sinh lớp 7 đạt tổng cộng $$8$$ điểm, còn tất cả các học sinh lớp 8 đều đạt số điểm bằng nhau. Hỏi có thể có bao nhiêu học sinh lớp 8 đã tham gia giải đấu?

3. Có $$n$$ kỳ thủ tham gia một giải đấu gồm các đại kiện tướng và các kiện tướng. Sau khi giải kết thúc, hóa ra mỗi kỳ thủ đều đạt đúng một nửa tổng số điểm của mình trong các ván đấu gặp các kiện tướng. Chứng minh rằng $$\sqrt{n}$$ là một số nguyên.

4. Một kỳ thủ tập luyện bằng cách đánh ít nhất một ván mỗi ngày và để không bị quá sức, đánh không quá $$12$$ ván trong một tuần. Chứng minh rằng có thể tìm được một số ngày liên tiếp trong đó anh ta đánh đúng $$20$$ ván.

5. Trong một giải đấu, mỗi kỳ thủ đạt đúng một nửa số điểm của mình trong các cuộc đối đầu với ba kỳ thủ xếp cuối bảng. Hỏi có bao nhiêu người đã tham gia giải đấu?

6. Chứng minh rằng sau khi kết thúc giải đấu, có thể đánh số lại các kỳ thủ sao cho không có bất kỳ kỳ thủ nào thua người đứng liền ngay sau mình.

## Những con tàu liên sao trên nhíp hấp dẫn (dự án giả tưởng) {#bai-8}

*I. A. Vorobyov · Vật lý · Trang 26–28*

Ngay cả đến những ngôi sao gần nhất cũng rất xa. Đến các thiên hà khác lại càng xa hơn nữa. Từ thiên hà Tinh vân Tiên Nữ (Andromeda), ánh sáng phải mất chừng một triệu năm mới tới được chúng ta.

Liệu có thể tưởng tượng việc bay tới đó, chẳng hạn, trong vòng một tuần không? Theo thời gian trên Trái Đất thì không thể nào đến được Andromeda nhanh đến vậy. Mà tàu vũ trụ thì không thể chuyển động nhanh hơn ánh sáng. Nhưng theo thời gian của chính nhà du hành liên sao thì lại là chuyện khác, nếu tàu của anh ta bay với vận tốc đủ lớn. Khi chuyển động với vận tốc lớn, tuyệt đối mọi quá trình đều chậm lại cùng một số lần. Vận tốc càng lớn thì sự chậm lại này càng mạnh.

Vậy phải bay thế nào nếu ta muốn thực hiện chuyến du hành tới Tinh vân Tiên Nữ trong một tuần? Quãng đường $$10^6$$ năm ánh sáng phải vượt qua trong $$\frac{1}{52}$$ năm. Tính toán theo công thức của thuyết tương đối cho ra một kết quả đáng kinh ngạc: cần phải bay với gia tốc không đổi $$a = 700\,g$$! ($$g$$ là gia tốc rơi tự do).

Nhưng xử lý tình trạng quá tải ra sao? Với gia tốc $$700\,g$$, trọng lượng của chúng ta sẽ tăng lên $$700$$ lần! Chẳng khác nào có một chiếc xe lu rải nhựa đường cán qua người phi hành gia. Máu của chúng ta cũng nặng lên $$700$$ lần. Mà nó lại phải tuần hoàn khắp cơ thể. Trái tim không thể chịu nổi gánh nặng khổng lồ đến thế. Các phi công khi ngoặt gấp đôi khi bị mù tạm thời — máu không bơm lên nổi não, dù gia tốc $$a$$ lúc ấy không quá $$5 \div 10\,g$$. Có thể nằm xuống để giảm tải cho tim — khi ấy máu chỉ cần bơm lên độ cao nhỏ hơn. Nhưng ngay cả tình trạng quá tải gấp mười lần ở tư thế đó người ta cũng chỉ chịu nổi từ ba đến năm phút.

Chẳng lẽ không thể nghĩ ra một cách tốt hơn cho phép chuyển động với bất kỳ gia tốc nào mà không hề có quá tải?

Chẳng lẽ không thể đề xuất một thiết kế tàu vũ trụ giúp phi hành gia thoát khỏi mọi sự quá tải?

Trước khi lao vào tấn công kẻ thù, hãy tìm hiểu nó cho kỹ đã.

Trọng lượng từ đâu mà ra?

Nếu ta đứng lên một chiếc cân lò xo, kim cân sẽ lệch khỏi vị trí số không. Trái Đất hút cơ thể, mà vì ta đứng yên so với cân nên lực này phải được cân bằng bởi lực đàn hồi của lò xo. Kim cân chỉ cho ta thấy trọng lượng $$P = mg$$ ($$m$$ là khối lượng). Giả sử ta đo trọng lượng (số chỉ của cân lò xo) trong một thang máy đang đi lên với gia tốc $$a$$. Kim cân sẽ chỉ $$m(a + g)$$, xuất hiện tình trạng quá tải: lực đàn hồi không chỉ cân bằng lực hút của Trái Đất mà còn truyền cho cơ thể gia tốc $$a$$. Còn nếu thang máy rơi tự do thì trọng lượng sẽ bằng không — mọi vật rơi với cùng một gia tốc, độ dịch chuyển của ta đúng bằng độ dịch chuyển của lò xo và lò xo không bị nén. Cầm một quả táo trên tay, ta không cảm thấy trọng lượng của nó, nó không đè lên tay mà rơi tự do cùng với tay.

Như vậy, trọng lượng $$P = m(a + g)$$ nếu $$a$$ hướng lên trên. Khi $$a$$ hướng cùng chiều với gia tốc rơi tự do $$g$$ và $$\lvert a \rvert = \lvert g \rvert$$ (rơi tự do), trạng thái không trọng lượng xảy ra. Các nhà du hành vũ trụ trải nghiệm trạng thái này khi bay với động cơ đã tắt, bởi khi đó họ đang chuyển động đúng với gia tốc rơi tự do.

Điều quan trọng là trọng lượng được gây ra bởi cả gia tốc lẫn lực hấp dẫn. Từ đó nảy ra khả năng bù trừ cái này bằng cái kia. Ta có thể tạo ra trạng thái không trọng lượng vì gia tốc rơi tự do không phụ thuộc vào khối lượng hay bản chất hóa học của các vật rơi. Tính chất này đã được Galileo phát hiện từ lâu. Nhưng ngay cả hiện nay, các nhà nghiên cứu đôi khi vẫn không cưỡng lại được ham muốn kiểm chứng nó. Năm 1964, Roll, Krotkov và Dicke đã xác lập sự bằng nhau của gia tốc rơi tự do đối với vàng và nhôm với độ chính xác tới $$0{,}00000000001$$!

Ta gặp trạng thái không trọng lượng trong buồng thang máy rơi tự do. Ở đó hoàn toàn không có sự quá tải nào. Ta hãy lấy một vật thể khối lượng lớn tạo ra gia tốc rơi tự do $$a$$ có độ lớn đúng bằng gia tốc mong muốn của chuyến hành trình. Lắp lên nó những động cơ đủ khả năng tạo ra chính gia tốc ấy. Nhà du hành cùng mọi tiện nghi được đặt trong một khoang riêng biệt đang rơi tự do về phía vật thể này. Khoang rơi với gia tốc $$a$$, nhưng động cơ hoạt động và vật thể khối lượng lớn cũng chạy đi với đúng gia tốc đó.

Khi vận tốc ban đầu bằng không, khoảng cách giữa khoang và vật thể khối lượng lớn sẽ không đổi. Trong khoang rơi tự do có trạng thái không trọng lượng, nhưng đồng thời nó vẫn lao đi với gia tốc cần thiết.

Nhưng khi bay đến nửa đường, cần phải bắt đầu hãm phanh. Sự ăn khớp giữa gia tốc của vật thể lớn và gia tốc rơi tự do của khoang sẽ bị phá vỡ, và khoang sẽ đâm sầm vào vật thể lớn. Hơn nữa, luôn tồn tại nguy cơ bị tụt lại hoặc rơi vào vật thể mỗi khi gia tốc của con tàu (tức vật thể khối lượng lớn) thay đổi. Vậy là cần phải suy nghĩ kỹ hơn về cấu tạo của con tàu.

Ta hãy khoan dọc theo phương gia tốc một cái giếng xuyên qua tâm của vật thể khối lượng lớn có dạng hình cầu. Gia tốc rơi tự do sẽ thay đổi theo khoảng cách tới tâm quả cầu. Ký hiệu gia tốc trên bề mặt quả cầu là $$a_0$$, bán kính quả cầu là $$r_0$$. Ta vẽ đồ thị gia tốc $$a$$ theo khoảng cách $$r$$ tính từ tâm quả cầu (xem hình 22; bài toán này được phân tích chi tiết trong bài viết «Những chuyển động tương tự» của Ya. A. Smorodinsky, và sự phụ thuộc của lực hút vào khoảng cách tới tâm quả cầu đã được tìm thấy trong lời giải bài toán F43, «Kvant» № 5, 1971).

![Hình 22: Đồ thị sự phụ thuộc của gia tốc rơi tự do a theo khoảng cách r tính từ tâm quả cầu khối lượng lớn bán kính r_0](/public/kvant/1971-10/figures/scan-0027.jpg)

Trong khoảng từ $$-r_0$$ đến $$r_0$$ (tức là bên trong quả cầu), gia tốc rơi tự do thay đổi theo quy luật

$$a = a_0 \frac{r}{r_0},$$

còn khi $$r < -r_0$$ và $$r > r_0$$ (bên ngoài quả cầu), gia tốc là

$$a = -a_0 \left(\frac{r_0}{r}\right)^2.$$

Dấu trừ của gia tốc cho biết nó luôn hướng về phía tâm quả cầu.

Khi quả cầu chuyển động không gia tốc, tâm của nó là điểm cân bằng bền. Khi bị lệch nhỏ sẽ xuất hiện lực kéo về. Khi gia tốc của con tàu $$w$$ nhỏ hơn $$a_0$$, luôn tìm được một vị trí của khoang mà tại đó gia tốc rơi tự do đúng bằng $$w$$. Để tìm vị trí đó trên đồ thị, ta kẻ một đường thẳng nằm ngang ở phía dưới trục $$r$$, cách trục một đoạn bằng $$w$$. Sẽ xuất hiện hai giao điểm; hoành độ của chúng cho biết các khoảng cách cần tìm. Điểm nằm bên trong giếng ứng với trạng thái cân bằng bền. Khi gia tốc của con tàu thay đổi nhỏ, khoang sẽ dao động quanh điểm cân bằng mới, tự động giữ sự đồng bộ về gia tốc, trong khi suốt thời gian đó bên trong khoang vẫn giữ nguyên trạng thái không trọng lượng.

Khi hãm phanh với cùng gia tốc, điểm cân bằng sẽ nằm ở phía bên kia tâm quả cầu.

Chúng ta đã đề xuất một cách triệt để để chống lại tình trạng quá tải. Nhưng những chữ «nếu» nào đang cản trở việc thực hiện dự án giả tưởng này?

Nó không hề mâu thuẫn với các định luật tự nhiên. Những khó khăn chủ yếu nằm ở nguồn năng lượng: đó là khó khăn chung của mọi dự án tàu liên sao. Nhưng lấy đâu ra vật thể khối lượng lớn đó? Có thể lấy một vật thể có thể tích rất lớn, hoặc dùng chất có khối lượng riêng cực lớn. Để dễ suy ngẫm về điều này, bạn hãy thử giải các bài tập dưới đây.

**Bài tập**

1. Nếu một máy bay phản lực lao chúc xuống với gia tốc $$1{,}5\,g$$, thì trọng lượng của phi công bằng bao nhiêu và trọng lực (lực đè lên ghế) hướng về phía nào?

2. Hãy tìm tỷ số giữa bán kính và khối lượng của một quả cầu có cùng khối lượng riêng với Trái Đất so với bán kính và khối lượng của Trái Đất, nếu gia tốc trên bề mặt quả cầu là $$1000\,g$$.

Còn nếu khối lượng riêng của quả cầu lớn gấp $$10^6$$ lần khối lượng riêng của Trái Đất thì sao? (Trong một số điều kiện vật lý nhất định, chẳng hạn trên các ngôi sao gọi là sao lùn trắng, mật độ vật chất lớn hơn rất nhiều so với các giá trị quen thuộc với chúng ta.)

## Các nguyên tử kỳ lạ {#bai-9}

*Ya. A. Smorodinsky · Vật lý · Trang 28*

Tất cả chúng ta đều quen với cấu tạo nguyên tử như sau: ở tâm nguyên tử có hạt nhân, xung quanh hạt nhân có $$Z$$ electron chuyển động. Hạt nhân mang điện tích $$Ze$$ ($$-e$$ là điện tích electron), nhờ thế toàn bộ nguyên tử trung hòa điện.

Cách đây khoảng $$15$$ năm, người ta phát hiện ra rằng các hạt mêzôn $$\mu$$ và $$\pi$$ (có khối lượng lớn gấp $$205$$ và $$280$$ lần khối lượng electron tương ứng) có thể bị bắt vào quỹ đạo và quay quanh hạt nhân y hệt như electron, chỉ có điều ở khoảng cách trung bình gần hơn $$205$$ hoặc $$280$$ lần.

Sau đó người ta phát hiện hiệu ứng tương tự cũng quan sát được với mêzôn $$K$$ nặng hơn, có khối lượng gấp $$990$$ lần khối lượng electron. Tương ứng, nó tiến lại gần hạt nhân ở khoảng cách nhỏ hơn $$990$$ lần.

Mùa hè năm 1970, những nguyên tử còn kỳ lạ hơn nữa đã được phát hiện. Một phản proton đã «đậu» vào quỹ đạo trong nguyên tử tali. Quả thật, sau một khoảng thời gian rất ngắn (khoảng $$10^{-10}\ \text{giây}$$) nó biến mất — bị hủy cặp với một nuclôn trong hạt nhân, nhưng người ta vẫn kịp ghi nhận các tia Röntgen mà nó phát ra khi nhảy từ quỹ đạo này sang quỹ đạo khác trong nguyên tử ấy.

Ngoài phản proton, một hạt khác cũng từng đóng vai trò «kẻ thay thế» electron trong nguyên tử — đó là hypêron sigma âm $$\Sigma^-$$, có khối lượng lớn hơn proton và bằng $$2395$$ lần khối lượng electron. Người ta đã phát hiện ra nó (chính xác hơn là phổ tia Röntgen mà nó phát ra) trong các nguyên tử lưu huỳnh, clo và kẽm. Sau khoảng $$1{,}5 \cdot 10^{-10}\ \text{giây}$$, hypêron $$\Sigma^-$$ phân rã thành một nơtron và một mêzôn $$\pi$$ âm. Nhưng ngay cả trong khoảng thời gian ngắn ngủi như vậy, người ta vẫn hy vọng thu được những thông tin về cách hạt này tương tác với hạt nhân.

## Ảo ảnh nhân tạo {#bai-10}

*R. Wood · Phòng thí nghiệm của «Kvant» · Trang 29–32*

Tên tuổi nhà vật lý lỗi lạc người Mỹ Robert Wood quen thuộc với mọi nhà vật lý và mọi người yêu thích vật lý. Điều đó gắn liền với việc ông không chỉ là người sáng lập quang học vật lý hiện đại, không chỉ là bậc thầy và phù thủy của thực nghiệm, mà còn là người say mê những thí nghiệm biểu diễn đầy ấn tượng và là một người trình diễn xuất sắc.

Dưới đây chúng tôi đăng bài viết của ông mô tả những thí nghiệm biểu diễn đầy ấn tượng. Bài viết được đăng trên tạp chí *Philosophical Magazine* năm 1899. Bản đăng do L. A. Savina chuẩn bị.

Giáo sư Everett, khi bàn về hiện tượng ảo ảnh (*Nature*, ngày 19 tháng 11 năm 1874), đã chỉ ra rằng để hình thành các ảo ảnh có đường nét rõ rệt cần có một mặt phẳng nằm ngang có chiết suất cực đại. Khi đi lên trên hoặc xuống dưới khỏi mặt phẳng này, mật độ quang học giảm tỷ lệ với khoảng cách tới nó.

Một tia sáng nằm ngang hoặc gần nằm ngang sẽ bị bẻ cong về phía mặt phẳng có mật độ quang học cực đại và cắt qua nó (xem thêm về bản chất ảo ảnh trong bài viết của G. Ya. Myakishev «Nguyên lý Fermat và các định luật quang hình học», «Kvant» № 11, 1970). Sau đó nó đổi chiều cong và lại uốn về phía mặt phẳng đó, cứ cắt đi cắt lại mặt phẳng, vạch nên quỹ đạo gần giống hình sin.

Quan sát đường đi của tia sáng trong một bình chứa đầy dung dịch muối (mật độ quang học của dung dịch tăng theo độ sâu), tôi nghĩ rằng bằng cách thay đổi chiết suất của chất lỏng, có thể buộc tia sáng di chuyển theo đường hình sin.

Kết quả là thu được những thí nghiệm khá đẹp mắt có thể trình diễn trước cả hội trường. Có lẽ nên công bố chúng, dù sau này tôi mới biết những thí nghiệm tương tự đã được Wiener mô tả trước đó.

Tôi làm một chiếc bình bằng kính tấm dày dài khoảng $$50\ \text{cm}$$, cao $$10\ \text{cm}$$ và rộng $$2\ \text{cm}$$. Tôi đổ dung dịch phèn bão hòa vào bình cao $$3\ \text{cm}$$, và phía trên rót một lớp dung dịch rượu trong nước ($$\sim 10\%$$) dày $$3\ \text{cm}$$. (Việc thêm rượu làm tăng chiết suất của nước.) Cần rót nước vào bình cẩn thận bằng một chiếc ống nhỏ giọt có hình dạng như trên hình 23.

Để làm chất lỏng có chiết suất cao, có trọng lượng riêng lớn hơn nước nhưng nhỏ hơn dung dịch phèn, tôi dùng hỗn hợp glyxêrin với rượu $$85\%$$. Tỷ lệ thích hợp của hỗn hợp dễ dàng tìm được bằng thực nghiệm. Hỗn hợp phải nổi trên dung dịch phèn và chìm trong nước. Nó được đưa vào giữa hai lớp chất lỏng nhờ ống nhỏ giọt. Độ dày của lớp này khoảng $$3\ \text{cm}$$.

![Hình 23: Hình dạng ống nhỏ giọt dùng để đưa cẩn thận các lớp chất lỏng vào bình](/public/kvant/1971-10/figures/scan-0030.jpg)

Cả ba dung dịch đều cần được axit hóa bằng vài giọt axit sunfuric và làm phát quang bằng cách thêm quinin. Sự chênh lệch sức căng bề mặt giữa các lớp có thể gây phiền toái: khi rút ống nhỏ giọt ra, nó có thể kéo theo hỗn hợp glyxêrin và rượu đi lên xuyên qua lớp nước. Khi đó toàn bộ các lớp sẽ bị phá vỡ. Để tránh điều này, người ta thêm rượu vào nước; cũng có thể thêm nước vào hỗn hợp glyxêrin. Ống nhỏ giọt phải được rút ra từ từ và thật nghiêng để chất lỏng nặng kịp được rửa trôi trước khi ống chạm tới mặt thoáng.

Bây giờ có thể lắc nhẹ bình để tăng tốc độ khuếch tán, sau đó để yên vài phút cho đến khi biến mất ranh giới rõ rệt giữa các lớp.

Nếu bây giờ chiếu một chùm sáng song song xiên vào một đầu bình, ta sẽ thấy nó truyền qua chất lỏng thành một dải sóng màu xanh lam rất đẹp mà độ cong thay đổi tùy theo góc tới của tia sáng. Các tia sáng chuyển động theo đường hình sin được thể hiện trên hình 24 và 25.

Giáo sư Everett trong bài báo của mình đã chỉ ra rằng một chùm tia song song hoặc hơi phân kỳ đi vào môi trường mô tả trên sẽ bị hội tụ thành một đường sáng, rồi sau đó liên tiếp phân kỳ và hội tụ lại (hình 26).

Tôi chưa từng thấy ai mô tả thí nghiệm này, mặc dù Exner khẳng định rằng mắt của một số loài côn trùng hoạt động theo cách tương tự: cơ quan thị giác gồm một vật thể hình trụ trong suốt mà trục của nó có chiết suất cao; càng rời xa trục thì mật độ quang học giảm dần liên tục.

![Hình 24: Tia sáng chuyển động theo đường hình sin trong lớp chất lỏng có chiết suất biến đổi](/public/kvant/1971-10/figures/scan-0030.jpg)

![Hình 25: Quỹ đạo hình sin của tia sáng với góc tới khác](/public/kvant/1971-10/figures/scan-0030.jpg)

![Hình 26: Chùm tia sáng song song hội tụ rồi lại phân kỳ liên tiếp trong môi trường chiết suất biến đổi](/public/kvant/1971-10/figures/scan-0030.jpg)

Những ảo ảnh sa mạc thu nhỏ tuyệt đẹp mà tôi từng thấy trên vỉa hè thành phố San Francisco đã gợi cho tôi ý tưởng tái tạo hiện tượng này ở quy mô nhỏ trong giảng đường. Dù tôi đã mô tả ngắn gọn các thí nghiệm loại này, nay tôi xin mô tả lại chi tiết hơn.

Ba hoặc bốn tấm kim loại hoàn toàn phẳng (mỗi tấm dài khoảng $$1\ \text{m}$$ và rộng $$30\ \text{cm}$$) được lắp nối tiếp nhau trên các giá đỡ ba chân bằng sắt và căn chỉnh thật cẩn thận cho thẳng hàng. Các tấm phải đủ dày (chẳng hạn $$0{,}5\ \text{cm}$$) để không bị cong vênh khi đun nóng. Tôi đã sử dụng rất thành công các tấm thạch cao đúc từ thạch cao nung trên kính tấm dày, dù những tấm này giòn và kém bền. Có lẽ các tấm đá phiến (lợp mái) sẽ rất tốt, vì chúng chịu nhiệt khá mạnh và có thể làm phẳng nhẵn.

Cần rắc lên các tấm một lớp cát dày để loại bỏ sự phản xạ từ bề mặt. Bề mặt cát phải trông hoàn toàn phẳng. Để thí nghiệm thành công cần có một sa mạc tuyệt đối bằng phẳng; vì thế đừng nghĩ rằng bạn đã bỏ quá nhiều công sức để cân chỉnh các tấm. Ở một đầu sa mạc cần tạo ra bầu trời nhân tạo. Tốt nhất là dùng một tấm gương lớn đặt cạnh cửa sổ để phản chiếu bầu trời.

Giữa bầu trời và sa mạc cần đặt một dãy núi nhỏ cắt bằng bìa cứng. Các đỉnh núi riêng lẻ nên cao từ $$1$$ đến $$2\ \text{cm}$$, còn các thung lũng giữa chúng chỉ hơi nhô lên một chút so với mặt sa mạc. Sơ đồ bố trí chung được thể hiện trên hình 27.

![Hình 27: Sơ đồ bố trí thí nghiệm sa mạc nhân tạo với gương phản chiếu bầu trời, dãy núi bằng bìa cứng và các tấm kim loại đun nóng bằng đèn gas](/public/kvant/1971-10/figures/scan-0031.jpg)

Sau đó các tấm được đun nóng bằng các đèn khò gas; thỉnh thoảng cần di chuyển các đèn để việc đun nóng được đều.

Nếu bây giờ ta nhìn dọc theo sa mạc cao hơn mặt cát một chút, ta sẽ thấy dãy núi hiện rõ trên nền trời: khi nhiệt độ tăng lên, trước dãy núi bắt đầu hình thành một mặt hồ, và sau vài khoảnh khắc xuất hiện ảnh lộn ngược của các đỉnh núi, tựa như in bóng dưới mặt nước. Nếu nhìn thấp xuống thêm một chút, chân núi hoàn toàn biến mất trong mặt hồ trong suốt mà lúc này trông như đã tràn bờ. Những cảnh tượng đó được thể hiện trên hình 28, trong đó người ta chụp lại ảo ảnh có thật trong sa mạc nhân tạo. Bức ảnh thứ nhất cho thấy cảnh phía trên các tấm còn nguội, bức ảnh thứ hai — mặt hồ giả với các đỉnh núi soi bóng dưới nước, và bức ảnh thứ ba — sự biến mất của phần chân dãy núi. Để tăng hiệu ứng, người ta đã cắm thêm vào cát hai hoặc ba cây cọ cắt bằng giấy.

![Hình 28: Ba ảnh chụp ảo ảnh sa mạc nhân tạo: (trên) khi tấm còn nguội, (giữa) mặt hồ giả phản chiếu đỉnh núi, (dưới) chân dãy núi biến mất](/public/kvant/1971-10/figures/scan-0031.jpg)

![Hình 29: Ảnh chụp tức thời cơn lốc xoáy nhỏ tạo ra từ hơi amoni clorua trên tấm kim loại nung nóng](/public/kvant/1971-10/figures/scan-0032.jpg)

Trong sa mạc nóng bức, kích thước theo phương thẳng đứng của các vật thể có thể bị phóng to. Nếu dẹp dãy núi đi và đặt ở đầu xa của sa mạc một viên bi đá cẩm thạch nhỏ, thì ở một vị trí mắt nhất định đường viền tròn sẽ biến thành hình elip, còn nếu hạ mắt xuống thấp hơn thì hình ảnh sẽ co lại thành một đoạn thẳng và cuối cùng biến mất. Sự tăng kích thước trong trường hợp này do ta đồng thời quan sát được cả ảnh thật lẫn ảnh phản xạ bị dịch lệch nhau. Tôi từng quan sát thấy một hiện tượng tương tự trên mặt hồ: khi nước ấm còn không khí lạnh, những mảng tuyết bên bờ đối diện (quá nhỏ để phân biệt bằng mắt ở độ cao vài mét trên mặt hồ) trở nên thấy rất rõ nếu hạ mình xuống sát mép nước.

Những điều kiện khí quyển cần thiết cho sự hình thành ảo ảnh cũng có thể gây ra các cơn lốc bụi thường gặp ở sa mạc, và ở quy mô lớn là các cơn vòi rồng. Các cơn vòi rồng, cũng như ảo ảnh, có thể được tái tạo ở quy mô nhỏ.

Tôi rắc cát thạch anh lên một trong các tấm kim loại và đun nóng bằng nhiều đèn khò. Sau vài phút, trên bề mặt bắt đầu xuất hiện những cơn lốc rất đẹp di chuyển qua lại, cuốn lớp cát mỏng thành những xoáy hình phễu; đôi khi chúng kéo dài $$10\text{–}15\ \text{giây}$$.

Tuy nhiên, các cơn xoáy tạo theo cách đó không thể quan sát được trong một giảng đường lớn. Vì vậy tôi đã tìm cách tạo ra chúng ở quy mô lớn hơn. Để làm điều đó, sau khi quét sạch cát, tôi đun thật nóng tấm kim loại rồi rắc lên đó amoni clorua (muối amôn): từ bề mặt nóng lập tức bốc lên một đám mây hơi trắng đặc và chẳng bao lâu ở chính giữa xuất hiện một cơn lốc thu nhỏ thực sự cao khoảng $$2\ \text{cm}$$. Đặt tấm kim loại vào chùm sáng của đèn chiếu trong phòng tối, có thể trình diễn các cơn lốc trước cả hội trường lớn. Tôi cho rằng tốt hơn hết là rắc amoni clorua lên tấm kim loại trước rồi mới đun nóng: khi ấy các cơn lốc xuất hiện gần như liên tục và thường duy trì được khá lâu.

Trên hình 29 cho thấy bức ảnh chụp tức thời một trong những cơn lốc như vậy, được chụp dưới ánh nắng mặt trời rực rỡ.

Phương pháp tạo xoáy khí quyển này ưu việt hơn cách cũ dùng một cái trống quay nhanh có các vách ngăn ngang (xem bài viết của N. E. Zhukovsky «Cơ sở lý thuyết về xoáy», «Kvant» № 4, 1971), bởi vì ở đây các cơn xoáy phát sinh do đúng những nguyên nhân và trong đúng những điều kiện như trong tự nhiên.

## Chuyên mục bài toán của «Kvant» — Các bài toán M106–M110; Ф118–Ф122 {#bai-11}

*Nhiều tác giả · Chuyên mục bài toán của «Kvant» · Trang 33–34*

Trong số báo này, «Chuyên mục bài toán của Kvant» được tuyển chọn từ các bài toán đã được ra trong vòng chung kết Kỳ thi Olympic Toán và Vật lý toàn Liên bang lần thứ năm.

### Bài toán Toán học

**M106.** Chứng minh rằng nếu với các số $$p_1, p_2, q_1, q_2$$ có bất đẳng thức

$$(q_1 - q_2)^2 + (p_1 - p_2)(p_1 q_2 - p_2 q_1) < 0,$$

thì các tam thức bậc hai $$x^2 + p_1 x + q_1$$ và $$x^2 + p_2 x + q_2$$ đều có nghiệm thực và giữa hai nghiệm của tam thức này có một nghiệm của tam thức kia.

*I. F. Sharygin*

**M107.** a) Cho đa giác lồi $$A_1 A_2 \dots A_n$$ (hình 1). Trên cạnh $$A_1 A_2$$ lấy các điểm $$B_1$$ và $$D_2$$, trên cạnh $$A_2 A_3$$ lấy các điểm $$B_2$$ và $$D_3$$, …, trên cạnh $$A_n A_1$$ lấy các điểm $$B_n$$ và $$D_1$$ sao cho nếu dựng các hình bình hành $$A_1 B_1 C_1 D_1, A_2 B_2 C_2 D_2, \dots, A_n B_n C_n D_n$$ thì các đường thẳng $$A_1 C_1, A_2 C_2, \dots, A_n C_n$$ đồng quy tại một điểm. Chứng minh rằng

$$A_1 B_1 \cdot A_2 B_2 \cdot \dots \cdot A_n B_n = A_1 D_1 \cdot A_2 D_2 \cdot \dots \cdot A_n D_n.$$

![Hình 1: Đa giác lồi A1A2A3A4A5 với các điểm B_i, D_i trên các cạnh và các hình bình hành có đường chéo đồng quy](/public/kvant/1971-10/figures/scan-0033.jpg)

b) Chứng minh rằng với tam giác, mệnh đề đảo cũng đúng: giả sử trên cạnh $$A_1 A_2$$ chọn các điểm $$B_1$$ và $$D_2$$, trên cạnh $$A_2 A_3$$ chọn các điểm $$B_2$$ và $$D_3$$, trên cạnh $$A_3 A_1$$ chọn các điểm $$B_3$$ và $$D_1$$ sao cho

$$A_1 B_1 \cdot A_2 B_2 \cdot A_3 B_3 = A_1 D_1 \cdot A_2 D_2 \cdot A_3 D_3;$$

khi đó nếu dựng các hình bình hành $$A_1 B_1 C_1 D_1, A_2 B_2 C_2 D_2, A_3 B_3 C_3 D_3$$ thì các đường thẳng $$A_1 C_1, A_2 C_2$$ và $$A_3 C_3$$ đồng quy tại một điểm.

*V. L. Gutenmacher*

**M108.** a) Chứng minh rằng một đường thẳng chia một tam giác cho trước thành hai đa giác có diện tích bằng nhau và chu vi bằng nhau thì đi qua tâm đường tròn nội tiếp tam giác đó.

b) Chứng minh khẳng định tương tự cho một đa giác bất kỳ ngoại tiếp được một đường tròn.

*Iu. I. Ionin*

**M109.** a) Tại đỉnh $$A_1$$ của đa giác đều 12 cạnh $$A_1 A_2 A_3 \dots A_{12}$$ có đặt dấu trừ, còn ở tất cả các đỉnh khác đặt dấu cộng. Cho phép đồng thời đổi dấu thành ngược lại ở sáu đỉnh liên tiếp bất kỳ của đa giác. Chứng minh rằng sau một số lần thực hiện phép biến đổi đó không thể đạt được trạng thái mà chỉ ở đỉnh $$A_2$$ có dấu trừ, còn tất cả các đỉnh khác có dấu cộng.

b) Chứng minh khẳng định tương tự nếu cho phép đồng thời đổi dấu không phải ở sáu, mà ở bốn đỉnh liên tiếp của đa giác.

c) Chứng minh khẳng định tương tự nếu cho phép đồng thời đổi dấu ở ba đỉnh liên tiếp của đa giác.

*G. A. Rozenblium*

**M110.** Trên một tờ giấy kẻ ô vuông vô hạn có $$N$$ ô được tô màu đen. Chứng minh rằng có thể cắt từ tờ giấy đó một số hữu hạn hình vuông sao cho thỏa mãn đồng thời hai điều kiện:
1) tất cả các ô màu đen đều nằm trong các hình vuông đã cắt;
2) trong bất kỳ hình vuông $$K$$ nào đã cắt, diện tích phần các ô màu đen chiếm không ít hơn $$\frac{1}{5}$$ và không nhiều hơn $$\frac{4}{5}$$ diện tích của $$K$$.

*G. A. Rozenblium*

### Bài toán Vật lý

**Ф118.** Vào buồng đốt của một động cơ phản lực tên lửa, mỗi giây người ta cung cấp khối lượng $$m$$ hiđrô và lượng ôxi cần thiết để hiđrô cháy hoàn toàn. Tiết diện cửa ra của vòi phun là $$S$$. Áp suất tại tiết diện này là $$P$$, nhiệt độ tuyệt đối là $$T$$. Hãy xác định lực đẩy của động cơ. *(Lớp 9–10)*

*G. L. Kotkin*

![Hình 2: Hệ con lắc kép AB có quả nặng M và BC có quả nặng m, điểm treo A dao động ngang](/public/kvant/1971-10/figures/scan-0034.jpg)

![Hình 3: Mặt cắt ngang lòng đường đua xe đạp](/public/kvant/1971-10/figures/scan-0034.jpg)

**Ф119.** Vào con lắc $$AB$$ mang quả cầu khối lượng $$M$$ người ta treo thêm con lắc $$BC$$ mang quả cầu khối lượng $$m$$ (hình 2). Điểm $$A$$ dao động theo phương ngang với chu kỳ $$T$$. Tìm chiều dài sợi dây $$BC$$, nếu biết rằng sợi dây $$AB$$ luôn luôn giữ phương thẳng đứng. *(Lớp 10)*

*G. L. Kotkin*

**Ф120.** Vận động viên trượt băng trên đường đua băng cố gắng đi qua khúc cua càng xa mép trong càng tốt. Vận động viên đua xe đạp trên đường đua lòng chảo lại đi qua khúc cua càng gần mép trong càng tốt. Làm thế nào để giải thích sự khác nhau đó trong chuyển động của người trượt băng và người đi xe đạp khi vào cua? Biên dạng mặt cắt của đường đua xe đạp được vẽ ở hình 3. *(Lớp 8)*

*M. M. Balashov*

**Ф121.** Trong một bình kín có một cục nước đá khối lượng $$M$$ nổi trên mặt nước, bên trong cục đá có đóng băng một viên bi chì khối lượng $$m$$. Cần cung cấp một nhiệt lượng bằng bao nhiêu để viên bi bắt đầu chìm? Biết khối lượng riêng của chì là $$11{,}3\text{ g/cm}^3$$, khối lượng riêng của nước đá là $$0{,}9\text{ g/cm}^3$$, nhiệt nóng chảy riêng của nước đá là $$80\text{ cal/g}$$. Nhiệt độ nước trong bình là $$0^\circ\text{C}$$. *(Lớp 8)*

![Hình 4: Ba vật m1, m2, m3 trên mặt phẳng ngang không ma sát, vật giữa có vận tốc v](/public/kvant/1971-10/figures/scan-0034.jpg)

**Ф122.** Ba vật có khối lượng $$m_1, m_2$$ và $$m_3$$ có thể trượt không ma sát trên một mặt phẳng nằm ngang (hình 4), trong đó $$m_1 \gg m_2$$ và $$m_2 \ll m_3$$. Hãy xác định các vận tốc cực đại mà hai vật ngoài cùng có thể đạt được, nếu tại thời điểm ban đầu chúng đứng yên, còn vật ở giữa có vận tốc $$v$$. Coi các va chạm là hoàn toàn đàn hồi. *(Lớp 9)*

*E. Kuznetsov*

## Lời giải các bài toán M64–M69; Ф75–Ф78 {#bai-12}

*Nhiều tác giả · Chuyên mục bài toán của «Kvant» · Trang 35–44*

Trong số này chúng tôi đăng lời giải của các bài toán M64–M69.

### M64

*Trên mặt phẳng cho đường thẳng $$l$$ và hai điểm $$P$$ và $$Q$$ nằm cùng một phía đối với $$l$$. Tìm trên đường thẳng $$l$$ điểm $$M$$ sao cho khoảng cách giữa các chân đường cao của tam giác $$PQM$$ hạ lên các cạnh $$PM$$ và $$QM$$ là nhỏ nhất.*

Nhận xét rằng các chân đường cao $$K$$ (của $$PK$$) và $$H$$ (của $$QH$$) của tam giác $$PQM$$ nằm trên đường tròn $$c$$ đường kính $$PQ$$. Ta xét hai trường hợp.

1) Đường tròn $$c$$ có một hoặc hai điểm chung với đường thẳng $$l$$. Khi đó rõ ràng bất kỳ điểm chung nào trong số đó cũng là điểm $$M$$ cần tìm; tam giác $$PQM$$ vuông và khoảng cách giữa hai chân đường cao bằng không; các điểm $$K$$ và $$H$$ trùng với $$M$$.

2) Đường tròn $$c$$ không có điểm chung với đường thẳng $$l$$. Khi đó không khó chứng minh rằng góc nhọn nội tiếp chắn cung $$KH$$ bằng $$90^\circ - \angle PMQ$$. Thật vậy, với mọi vị trí của điểm $$M$$, ít nhất một trong hai điểm $$K$$ hoặc $$H$$ nằm trên cạnh của tam giác $$PQM$$ chứ không nằm trên phần kéo dài của cạnh đó; giả sử là $$H$$. Khi đó $$\angle KHP = 90^\circ - \angle QMP = \angle KPM = 90^\circ - \angle KMP$$. Như vậy, dây cung $$KH$$ càng nhỏ khi góc $$QMP$$ càng lớn (hình 1).

![Hình 5: Đường tròn đường kính PQ cắt PM và QM tại K và H](/public/kvant/1971-10/figures/scan-0035.jpg)

![Hình 6: Đường tròn đi qua P, Q tiếp xúc đường thẳng l tại M, C là giao điểm của PQ và l](/public/kvant/1971-10/figures/scan-0035.jpg)

Bài toán quy về việc: tìm trên đường thẳng $$l$$ điểm $$M$$ sao cho góc $$PMQ$$ lớn nhất. Không khó đoán rằng điểm $$M$$ phải có tính chất: đường tròn đi qua ba điểm $$P, Q, M$$ tiếp xúc với đường thẳng $$l$$. Để dựng điểm $$M$$, cần (trong trường hợp đoạn thẳng $$PQ$$ không song song với đường thẳng $$l$$) từ giao điểm $$C$$ của $$PQ$$ và $$l$$ đặt trên đường thẳng $$l$$ các đoạn thẳng $$CM_1 = CM_2 = \sqrt{CP \cdot CQ}$$, sau đó trong hai điểm $$M_1$$ và $$M_2$$ chọn điểm mà góc $$M_i C P$$ nhọn (hoặc vuông). Việc chứng minh rằng chính tại điểm này góc $$PMQ$$ đạt cực đại gần như hiển nhiên và dành lại cho bạn đọc tự thực hiện (xem thêm chi tiết trong sách của N. B. Vasiliev và V. L. Gutenmacher «Đường thẳng và đường cong», tủ sách «Thư viện trường phổ thông Toán–Lý», NXB «Nauka», 1969, tr. 76–78) (hình 2).

Thật lạ là nhiều bạn đọc gửi thư về đã quên mất một trong hai khả năng 1) và 2). Những lời giải đầy đủ nhất do O. Kim, G. Levin, A. Pukhalsky, V. Luzgin, Iu. Obolonkov, A. Kostiurin gửi đến.

### M65

*a) Giả sử $$E, F, G$$ là các điểm trên các cạnh $$AB, BC, CA$$ của tam giác $$ABC$$ sao cho $$\frac{AE}{EB} = \frac{BF}{FC} = \frac{CG}{GA} = k$$, với $$0 < k < 1$$. Tìm tỉ số diện tích của tam giác $$KLM$$ tạo bởi các đường thẳng $$AF, BG, CE$$ với diện tích của tam giác $$ABC$$ (hình 3a).*

*b) Hãy cắt một tam giác bằng sáu đường thẳng thành các mảnh sao cho từ đó có thể ghép được bảy tam giác bằng nhau.*

![Hình 7: Tam giác ABC với các điểm E, F, G và tam giác KLM ở giữa](/public/kvant/1971-10/figures/scan-0036.jpg)

![Hình 8: Cắt tam giác ABC thành 13 mảnh và ghép lại thành 7 tam giác bằng nhau](/public/kvant/1971-10/figures/scan-0036.jpg)

a) Ký hiệu diện tích tam giác có các đỉnh $$X, Y, Z$$ là $$s(XYZ)$$. Dựa vào việc tỉ số diện tích các tam giác có cùng đường cao (hoặc cùng đáy) bằng tỉ số các đáy (tương ứng là các đường cao), ta không khó chứng minh rằng

$$s(ACK) = \frac{1}{k} s(ABK) = \frac{k+1}{k^2} s(AEK) = \frac{k+1}{k^2+k+1} s(AEC) = \frac{k}{k^2+k+1} s(ABC).$$

Hoàn toàn tương tự có thể chứng minh rằng

$$s(BLA) = s(CMB) = \frac{k}{k^2+k+1} s(ABC).$$

Do đó

$$\frac{s(KLM)}{s(ABC)} = 1 - \frac{3k}{k^2+k+1} = \frac{(1-k)^2}{k^2+k+1} = \frac{(1-k)^3}{1-k^3}.$$

b) Nhận thấy rằng khi $$k = \frac{1}{2}$$, tỉ số này bằng $$\frac{1}{7}$$ và mỗi một trong ba đoạn $$AF, BG, CE$$ bị hai đoạn kia chia theo tỉ số $$3 : 3 : 1$$, sao cho nếu kẻ qua các điểm $$M, K, L$$ thêm ba đường thẳng lần lượt song song với các đoạn thẳng đó thì mỗi cạnh của tam giác $$ABC$$ sẽ bị chia theo tỉ số $$2 : 1 : 1 : 2$$.

Bây giờ không khó để từ 13 mảnh mà tam giác $$ABC$$ được cắt ra, ghép thành 7 tam giác bằng nhau (một trong số đó gồm duy nhất mảnh $$KLM$$; hình 3b).

Các lời giải tương tự do A. Alekseev (Leningrad), A. Aliaev (tỉnh Penza), E. Turkevich, A. Cherniak, Iu. Obolonkov gửi đến.

### M66

*Dưới đây là một vài ví dụ khi tổng các bình phương của $$k$$ số tự nhiên liên tiếp bằng tổng các bình phương của $$(k-1)$$ số tự nhiên tiếp theo:*

$$3^2 + 4^2 = 5^2, \quad 36^2 + 37^2 + 38^2 + 39^2 + 40^2 = 41^2 + 42^2 + 43^2 + 44^2,$$

$$55^2 + 56^2 + 57^2 + 58^2 + 59^2 + 60^2 = 61^2 + 62^2 + 63^2 + 64^2 + 65^2.$$

*Hãy tìm công thức tổng quát bao quát tất cả các trường hợp như vậy.*

Ta chứng minh rằng với mỗi số tự nhiên $$k$$, tồn tại duy nhất một số tự nhiên $$n$$ sao cho

$$(n - k + 1)^2 + (n - k + 2)^2 + \dots + (n - 1)^2 + n^2 = (n + 1)^2 + (n + 2)^2 + \dots + (n + k - 1)^2. \quad (1)$$

(Chú ý rằng ở vế phải của đẳng thức có $$(k-1)$$ số hạng, còn ở vế trái có $$k$$ số hạng.) Đẳng thức (1) tương đương với các đẳng thức sau:

$$n^2 = [(n+1)^2 - (n-k+1)^2] + [(n+2)^2 - (n-k+2)^2] + \dots + [(n+k-1)^2 - (n-1)^2], \quad (2)$$

$$n^2 = k(2n - k + 2) + k(2n - k + 4) + \dots + k(2n + k - 2), \quad (3)$$

$$n^2 = 2k(k - 1)n. \quad (4)$$

Như vậy khẳng định đã được chứng minh: đẳng thức (1) với các số tự nhiên $$k$$ và $$n$$ thỏa mãn khi và chỉ khi $$n = 2k^2 - 2k$$. (Khi chuyển từ (3) sang (4) ta đã sử dụng việc tổng $$(k-1)$$ số hạng của cấp số cộng $$(2n-k+2) + (2n-k+4) + \dots + (2n+k-2)$$ bằng $$(k-1) \frac{(2n-k+2)+(2n+k-2)}{2} = 2(k-1)n$$.) Qua đó ta nhận được công thức tổng quát cần tìm. Có thể viết nó, chẳng hạn, như sau:

$$(2k^2 - 3k + 1)^2 + (2k^2 - 3k + 2)^2 + \dots + (2k^2 - 2k)^2 = (2k^2 - 2k + 1)^2 + (2k^2 - 2k + 2)^2 + \dots + (2k^2 - k - 1)^2,$$

trong đó $$k$$ là số tự nhiên tùy ý. Các ví dụ trong đề bài nhận được từ công thức này khi $$k$$ lần lượt bằng $$2, 4$$ và $$5$$.

Rất nhiều bạn đọc đã tìm được công thức này (hoặc các công thức tương đương) — phần lớn trình bày chứng minh gần giống chúng tôi hoặc dùng công thức tính tổng bình phương các số tự nhiên.

### M67

*Người ta đặt thợ kim hoàn làm một chiếc nhẫn vàng có bề rộng $$h$$, có dạng một vật thể giới hạn bởi mặt cầu tâm $$O$$ và mặt trụ bán kính $$r$$ có trục đi qua điểm $$O$$ (hình 4). Người thợ đã làm chiếc nhẫn như vậy nhưng chọn $$r$$ quá nhỏ. Người thợ sẽ phải thêm bao nhiêu vàng nếu cần tăng $$r$$ lên $$k$$ lần mà vẫn giữ nguyên bề rộng $$h$$?*

![Hình 9: Chiếc nhẫn vàng hình vành cầu có bề rộng h và đường kính trong 2r](/public/kvant/1971-10/figures/scan-0037.jpg)

Không khó chứng minh rằng thể tích của *vành cầu* — vật thể tạo thành khi quay viên phân cung $$AB$$ quanh một đường kính $$MN$$ không cắt viên phân đó — bằng $$\frac{\pi}{6} AB^2 \cdot A_1 B_1$$, trong đó $$A_1 B_1$$ là hình chiếu của dây cung $$AB$$ lên đường kính $$MN$$. Công thức này được trình bày, chẳng hạn, trong sách của J. Hadamard «Hình học sơ cấp», phần II, chương IV, mục 500.

Thể tích của chiếc nhẫn bằng $$\frac{\pi}{6} h^3$$, tức là không phụ thuộc vào bán kính $$r$$, vì vậy người thợ sẽ không cần phải thêm chút vàng nào cả.

### M68

*Lưới các đường vẽ trên hình 5 (xem thêm bìa «Kvant» № 2, 1971) gồm các đường tròn đồng tâm bán kính $$1, 2, 3, 4, \dots$$ tâm $$O$$, đường thẳng $$l$$ đi qua $$O$$, và tất cả các tiếp tuyến với các đường tròn song song với $$l$$. Toàn bộ mặt phẳng bị các đường này chia thành các ô được tô xen kẽ kiểu bàn cờ. Trong chuỗi các điểm màu hồng chỉ ra trên hình, hai điểm kề nhau bất kỳ là hai đỉnh đối diện của một ô tối màu. Chứng minh rằng tất cả các điểm của một chuỗi vô hạn như vậy nằm trên cùng một parabol (do đó toàn bộ hình vẽ trông như được dệt từ các parabol vàng và tối màu).*

![Hình 10: Lưới các đường tròn đồng tâm và các đường thẳng song song tạo thành các chuỗi điểm nằm trên parabol](/public/kvant/1971-10/figures/scan-0038.jpg)

Chọn đường thẳng $$l$$ làm trục $$Ox$$, điểm $$O$$ làm gốc của hệ tọa độ vuông góc như trên hình 5. Đơn vị tỷ lệ đã cho trong đề bài. Lưới các đường thẳng và đường tròn nói đến gồm các đường tròn bán kính $$n$$ tâm $$O$$ (phương trình $$x^2 + y^2 = n^2$$) và các đường thẳng $$y = m$$, với $$m, n$$ là các số nguyên bất kỳ và $$n > 0$$. Như vậy, mỗi giao điểm (hoặc tiếp điểm) của các đường này — mỗi «nút» $$(x, y)$$ trên lưới — tương ứng với một cặp giá trị xác định $$n = \sqrt{x^2 + y^2}$$ và $$m = y$$. Nhận thấy rằng khi chuyển từ một điểm màu hồng sang điểm màu hồng kế tiếp, cả $$m$$ và $$n$$ đều thay đổi 1 đơn vị sao cho hiệu của chúng $$n - m = \sqrt{x^2 + y^2} - y$$ không đổi; hiệu này đối với tất cả các điểm màu hồng đều bằng $$6$$.

Phương trình $$\sqrt{x^2 + y^2} - y = 6$$ tương đương với $$x^2 + y^2 = (y + 6)^2$$, hay $$y = \frac{x^2}{12} - 3$$. Như vậy, mọi điểm màu hồng đều nằm trên *parabol* $$y = \frac{x^2}{12} - 3$$.

Trong một chuỗi điểm tương tự khác mà chúng tôi tô màu xanh lam, khi chuyển từ điểm này sang điểm kề tiếp, $$\sqrt{x^2 + y^2}$$ và $$y$$ thay đổi 1 đơn vị sao cho tổng của chúng không đổi: $$\sqrt{x^2 + y^2} + y = 4$$. Phương trình này sau khi biến đổi cũng trở thành phương trình của một parabol $$y = -\frac{x^2}{6} + \frac{3}{2}$$.

Hoàn toàn tương tự có thể chỉ ra rằng bất kỳ chuỗi vô hạn điểm nào mà hai điểm kề nhau là hai đỉnh đối diện của một ô (hoặc một viên phân) đều nằm trên parabol $$y = -\frac{x^2}{2p} + \frac{p}{2}$$, trong đó $$p$$ là một số nguyên khác không. Ngược lại, trên mỗi parabol như vậy đều có một chuỗi vô hạn điểm tương ứng (chính là các giao điểm của parabol với mọi đường thẳng $$y = m$$).

Chú ý rằng nếu $$p < 0$$, tức là nhánh parabol hướng lên trên, thì với $$p$$ chẵn parabol đi qua các ô tối màu, còn với $$p$$ lẻ đi qua các ô màu vàng; nếu $$p > 0$$ thì ngược lại. Khi đó qua mỗi giao điểm của đường thẳng và đường tròn trên lưới (trừ các tiếp điểm nằm trên đường thẳng $$x = 0$$) có hai parabol đi qua: một đi qua ô vàng, một đi qua ô tối; một quay nhánh lên trên, một quay xuống dưới.

Nhiều bạn đọc đã gửi lời giải bài toán này. Một số người sử dụng định nghĩa hình học của parabol: *parabol là tập hợp các điểm cách đều một điểm cho trước và một đường thẳng cho trước*. Về bản chất, lời giải bài M68 rất gần với chứng minh sự tương đương giữa định nghĩa này và định nghĩa quen thuộc trong chương trình phổ thông (parabol là đồ thị của tam thức bậc hai). Nếu chọn hệ tọa độ sao cho điểm đã cho là gốc tọa độ và đường thẳng có phương trình $$y = c$$, thì điều kiện điểm $$(x, y)$$ cách đều chúng được viết thành $$\sqrt{x^2 + y^2} = \lvert y - c \rvert$$, tương đương với phương trình $$y = -\frac{x^2}{2c} + \frac{c}{2}$$.

### M69

*Số 76 có tính chất thú vị: hai chữ số cuối cùng của $$76^2 = 5776$$ lại chính là số 76.*
*a) Còn có số có hai chữ số nào như vậy nữa không?*
*b) Tìm tất cả các số có ba chữ số $$A$$ sao cho ba chữ số cuối cùng của $$A^2$$ tạo thành chính số $$A$$.*
*c) Tồn tại hay không một dãy chữ số vô hạn $$a_1, a_2, a_3, \dots$$ sao cho với mọi $$n$$, bình phương của số «$$a_n a_{n-1} \dots a_2 a_1$$» có dạng «$$\dots a_n a_{n-1} \dots a_2 a_1$$»? (Dấu ngoặc kép ký hiệu cách ghi thập phân của số. Ta loại trừ nghiệm tầm thường $$a_i = 0$$ với mọi $$i > 1$$.)*

Đáp số cho bài toán này là: với mọi $$n > 1$$ tồn tại đúng hai số có $$n$$ chữ số như vậy (không kể các số tầm thường $$0\dots0000$$ và $$0\dots0001$$) — với $$n = 2$$ là $$76$$ và $$25$$, với $$n = 3$$ là $$376$$ và $$625$$, với $$n = 4$$ là $$9376$$ và $$0625$$, với $$n = 5$$ là $$09376$$ và $$90625$$, v.v. Do đó tồn tại hai dãy chữ số vô hạn như trong câu c): một dãy bắt đầu bởi $$6, 7, 3, 9, 0, 1, \dots$$, dãy kia bắt đầu bởi $$5, 2, 6, 0, 9, 8, \dots$$ (Chú thích: ta không loại trừ việc xét các số «$$a_n a_{n-1} \dots a_1$$» có chữ số đầu $$a_n$$ hoặc vài chữ số đầu bằng không. Các bạn đọc không xét các số đó tự nhiên chỉ đi đến số bốn chữ số $$9376$$ và số ba chữ số $$625$$.)

Ta bắt đầu từ câu a). Cách đơn giản nhất để tìm các số có hai chữ số được nhiều bạn đọc nêu ra như sau: nếu $$A^2$$ tận cùng bằng hai chữ số giống $$A$$ thì $$A^2 - A = A(A - 1)$$ chia hết cho $$100 = 25 \cdot 4$$. Vì $$A$$ và $$A - 1$$ nguyên tố cùng nhau (không có ước chung nào lớn hơn 1), nên một trong hai số phải chia hết cho 25, số kia chia hết cho 4. Thử lần lượt từng số $$25, 50, 75$$ vào vai trò $$A$$ hoặc $$A - 1$$ (cả hai đều có hai chữ số), chỉ cần kiểm tra xem số kề với chúng có chia hết cho 4 hay không. Ta chỉ tìm được $$76$$ và $$24$$, do đó $$A$$ chỉ có thể bằng $$25$$ hoặc $$76$$.

Tương tự có thể giải câu b), nhưng ta chứng minh luôn mệnh đề tổng quát hơn: nếu bình phương của số $$B = \text{«}a_{n-1} a_{n-2} \dots a_1\text{»}$$ tận cùng bởi các chữ số «$$\dots a_{n-1} a_{n-2} \dots a_1$$», thì có thể chọn được một và chỉ một chữ số $$a_n$$ sao cho bình phương của số $$A = \text{«}a_n a_{n-1} \dots a_1\text{»}$$ tận cùng bởi «$$\dots a_n a_{n-1} \dots a_1$$».

Giả sử $$B^2 = \text{«}\dots b_n a_{n-1} a_{n-2} \dots a_1\text{»}$$. Khi đó (vì $$n \ge 2 \Rightarrow 2n > n + 1$$):

$$A^2 = (10^n a_n + B)^2 = 10^{2n} a_n + 2 \cdot 10^n a_n B + B^2 = \text{«}\dots c_n a_{n-1} a_{n-2} \dots a_1\text{»},$$

trong đó $$c_n$$ là chữ số tận cùng của $$2 a_n a_1 + b_n$$. Ta phải chọn $$a_n$$ sao cho $$c_n = a_n$$, tức là $$2 a_n a_1 + b_n - a_n = (2a_1 - 1)a_n + b_n$$ chia hết cho 10. Rõ ràng điều này thực hiện được và chỉ có một cách duy nhất. Trong hai trường hợp $$a_1 = 5$$ và $$a_1 = 6$$ mà ta quan tâm, hàm $$b_n \to a_n$$ đặc biệt đơn giản: nếu $$a_1 = 5$$ thì $$a_n = b_n$$, còn nếu $$a_1 = 6$$ thì $$a_n = 10 - b_n$$ khi $$b_n > 0$$ và $$a_n = 0$$ khi $$b_n = 0$$.

Cách tiếp cận chi tiết hơn đối với bài toán này được bàn trong sách của Ia. I. Perelman «Đại số giải trí», tr. 81–85.

Đối với những bạn đọc đã đọc bài của M. I. Bashmakov «Bạn có thích xoay xở với các số nguyên không?» («Kvant» № 3, 1971), ta nhận xét rằng khẳng định vừa chứng minh có thể phát biểu lại như sau: từ việc đồng dư thức $$x^2 - x \equiv 0 \pmod{10^n}$$ có nghiệm suy ra đồng dư thức đó có nghiệm theo môđun $$10^{n+1}$$. Chúng ta đã dùng khẳng định này để dựng hai nghiệm không tầm thường của phương trình $$x^2 - x = 0$$ trong các số 10-adic — những số «vô hạn về bên trái»: $$x_1 = \text{«}\dots 890625\text{»}$$ và $$x_2 = \text{«}\dots 109376\text{»}$$ (hai nghiệm tầm thường là $$0 = \text{«}\dots 0000\text{»}$$ và $$1 = \text{«}\dots 0001\text{»}$$). Chú thích: trong bài của M. I. Bashmakov chỉ nói về các số $$p$$-adic với $$p$$ nguyên tố; tương tự ta có thể xây dựng các số $$m$$-adic với $$m$$ hợp số, nhưng chúng không còn nhiều tính chất tốt đẹp nữa — chẳng hạn tích hai số $$m$$-adic khác không có thể bằng không, và phương trình bậc hai có thể có hơn hai nghiệm. Hãy kiểm tra các tính chất $$x_1 + x_2 = 1$$; $$x_1 x_2 = 0$$. Hãy thử suy nghĩ xem với những giá trị $$m$$ nào thì phương trình $$x^2 - x = 0$$ có các nghiệm trong số $$m$$-adic khác 0 và 1.

*N. B. Vasiliev*



Trong số này chúng tôi đăng lời giải của các bài toán **Ф75–Ф78**.

### Ф75

*Một pit-tông có diện tích $$S$$ được nối bản lề với một vòng trượt $$C$$ trượt không ma sát trên đòn bẩy $$AB$$ (hình 6). Chiều dài đòn bẩy là $$L$$. Cần tác dụng lên đòn bẩy một lực nhỏ nhất bằng bao nhiêu để áp suất trong chất lỏng tăng thêm $$\Delta p$$?*

![Hình 11: Pit-tông diện tích S nối bản lề với vòng trượt C trên đòn bẩy AB dài L nghiêng góc alpha](/public/kvant/1971-10/figures/scan-0040.jpg)

Để áp suất trong chất lỏng tăng thêm $$\Delta p$$, lực tác dụng lên cần pit-tông phải tăng thêm $$\Delta p \cdot S$$. Điều đó có nghĩa là lực tác dụng lên vòng trượt $$C$$ từ phía đòn bẩy phải tăng thêm $$N = \frac{\Delta p S}{\cos \alpha}$$; lực này vuông góc với đòn bẩy vì không có ma sát giữa đòn bẩy và vòng trượt. Bản thân đòn bẩy ở trạng thái cân bằng. Do đó tổng mômen các lực tác dụng lên nó đối với trục quay đi qua điểm $$A$$ phải bằng không, tức là mômen của lực $$N$$ do vòng trượt tác dụng lên đòn bẩy phải bằng mômen của lực $$F$$ tác dụng lên đòn bẩy.

Rõ ràng lực $$F$$ là nhỏ nhất nếu nó đặt tại điểm $$B$$ và hướng vuông góc với đòn bẩy. Chính trong trường hợp này cánh tay đòn của lực $$F$$ là cực đại và bằng $$L$$. Viết điều kiện cân bằng của đòn bẩy:

$$FL = N \frac{l}{\cos \alpha},$$

ta thu được

$$F = \frac{\Delta p S l}{L \cos^2 \alpha}.$$

Đa số các sai lầm khi giải bài toán đều liên quan đến việc tính lực tác dụng lên đòn bẩy tại điểm $$C$$.

Lời giải đúng do I. Altunin (Mogilev), E. Kuleshov (Rechitsa, tỉnh Gomel), S. Chernikov (Semipalatinsk), S. Ivanov (Moskva), A. Kostiurin (làng Kraskovo, tỉnh Moskva), M. Kozlovsky (Moskva), A. Starchenko (làng Petropavlovka, tỉnh Dnepropetrovsk) gửi đến.

### Ф76

*Một chiếc vòng nặng có các nan hoa không khối lượng nằm trong mặt phẳng thẳng đứng và có thể quay quanh trục nằm ngang đi qua tâm. Trên vành của nó gắn một quả cầu nhỏ có khối lượng bằng khối lượng của chính chiếc vòng. Chu kỳ dao động của hệ là bao nhiêu? Chu kỳ đó sẽ thay đổi như thế nào nếu: a) đưa chiếc vòng này lên Mặt Trăng? b) nhúng nó vào trong một chất lỏng mà ở đó nó chuyển động không ma sát?*

![Hình 12: So sánh dao động con lắc toán học chiều dài R và chiếc vòng có gắn quả cầu cùng khối lượng](/public/kvant/1971-10/figures/scan-0041.jpg)

Ta hãy dùng phép tương tự (bạn đọc có thể làm quen với phương pháp này qua bài viết của Ia. A. Smorodinsky «Những chuyển động tương tự» ở số 8 của tạp chí năm nay). Hãy so sánh với một con lắc toán học có chiều dài $$R$$.

Nếu góc lệch cực đại của con lắc và của quả cầu gắn trên vòng là $$\alpha_0$$ (hình 7), thì khi đó chúng ở độ cao $$h = R(1 - \cos \alpha_0)$$ so với vị trí cân bằng. Tại góc lệch $$\alpha$$, động năng của con lắc (và của chiếc vòng kèm quả cầu) bằng hiệu thế năng tại góc $$\alpha_0$$ và góc $$\alpha$$. Đối với con lắc toán học ta có

$$\frac{mv^2}{2} = mgR(\cos \alpha - \cos \alpha_0).$$

Do đó vận tốc của con lắc là

$$v = \sqrt{2gR(\cos \alpha - \cos \alpha_0)}.$$

Thế năng của chiếc vòng kèm quả cầu thay đổi giống hệt như thế năng của con lắc toán học. Thế năng của riêng chiếc vòng không đổi, nhưng động năng của hệ trong trường hợp này bằng tổng động năng của quả cầu $$E_{\text{q}} = \frac{mv^2}{2}$$ và của chiếc vòng $$E_0 = \frac{mv^2}{2}$$ (về động năng của chiếc vòng, xem bài viết của A. K. Kikoin «Chuyển động quay của vật rắn», «Kvant» № 1, 1971). Do đó trong trường hợp chiếc vòng có quả cầu, từ định luật bảo toàn năng lượng suy ra

$$\frac{mv^2}{2} + \frac{mv^2}{2} = mgR(\cos \alpha - \cos \alpha_0),$$

và vận tốc của quả cầu là

$$v = \sqrt{gR(\cos \alpha - \cos \alpha_0)}.$$

Tại mọi góc lệch khỏi vị trí cân bằng, vận tốc của quả cầu nhỏ hơn $$\sqrt{2}$$ lần so với vận tốc của con lắc toán học. Do đó chu kỳ dao động của chiếc vòng có quả cầu lớn hơn $$\sqrt{2}$$ lần so với chu kỳ dao động của con lắc toán học và bằng

$$T = 2\pi \sqrt{\frac{2R}{g}}.$$

![Hình 13: Phân tích trọng lực mg và thành phần tiếp tuyến F kéo con lắc về vị trí cân bằng](/public/kvant/1971-10/figures/scan-0042.jpg)

Cũng có thể tiếp cận bài toán này theo một cách khác. Nếu con lắc toán học lệch khỏi vị trí cân bằng một góc $$\alpha$$, thì lực kéo nó về vị trí cân bằng là thành phần tiếp tuyến của trọng lực (hình 8):

$$F = mg \sin \alpha.$$

Vì góc $$\alpha$$ nhỏ nên $$\sin \alpha \approx \alpha \approx \frac{x}{R}$$, trong đó $$x$$ là độ dịch chuyển của con lắc khỏi vị trí cân bằng. Từ đó $$F \approx mg \frac{x}{R}$$. Vì vậy, đối với gia tốc tiếp tuyến của con lắc ta viết được phương trình

$$mg \frac{x}{R} = ma \quad \text{hay} \quad a = \frac{g}{R} x = cx,$$

trong đó $$c = \frac{g}{R}$$ là một hệ số không đổi đối với con lắc này. Chu kỳ dao động của con lắc bằng $$2\pi \sqrt{\frac{R}{g}}$$, tức là $$2\pi / \sqrt{c}$$.

Kết quả tương tự cũng thu được cho một vật nhỏ gắn vào lò xo và dao động dọc theo mặt phẳng ngang. Phương trình chuyển động của vật đó là $$kx = ma$$, còn chu kỳ dao động là $$T = 2\pi \sqrt{\frac{m}{k}}$$.

Trong trường hợp của chúng ta, lực kéo quả cầu về vị trí cân bằng cũng bằng $$mg \frac{x}{R}$$ giống như con lắc toán học, nhưng gia tốc $$a$$ được truyền cho cả quả cầu lẫn chiếc vòng, tức là cho khối lượng $$2m$$. Do đó $$mg \frac{x}{R} = 2ma$$; nghĩa là $$c = \frac{g}{2R}$$ và chu kỳ dao động của hệ là $$T = 2\pi \sqrt{\frac{2R}{g}}$$.

Nếu đưa chiếc vòng kèm quả cầu lên Mặt Trăng hoặc đặt vào trong bình chất lỏng thì chu kỳ dao động của nó thay đổi hoàn toàn giống như chu kỳ dao động của con lắc toán học: trong trường hợp đầu tăng lên $$\sqrt{6}$$ lần ($$g_{\text{T}} = \frac{1}{6} g_{\text{Đ}}$$) do sự thay đổi của gia tốc rơi tự do, còn trong trường hợp sau giảm đi (thực tế: tăng lên, tác giả dùng cụm từ bị nhầm chiều — tăng lên theo tỉ số $$\frac{1}{\sqrt{1 - \rho/\rho_{\text{в}}}}$$) với hệ số $$\sqrt{1 - \frac{\rho}{\rho_{\text{в}}}}$$ ($$\rho$$ là khối lượng riêng của nước và $$\rho_{\text{в}}$$ là khối lượng riêng của vật liệu làm quả cầu) do ảnh hưởng của lực đẩy Ác-si-mét.

Lời giải đúng do S. Ivanov (Moskva), G. Zaitsev (Gagra), A. Proskuriakov (Moskva) gửi đến.

### Ф77

*Một thanh hình hộp chữ nhật có chiều cao lớn hơn rất nhiều so với chiều dài và chiều rộng, đứng trên một mặt phẳng ngang. Làm thế nào để xác định hệ số ma sát giữa thanh và mặt phẳng nếu chỉ có duy nhất một dụng cụ đo là chiếc thước kẻ?*

![Hình 14: Khối chữ nhật chịu lực kéo ngang F ở độ cao h](/public/kvant/1971-10/figures/scan-0043.jpg)

![Hình 15: Khối chữ nhật nghiêng góc alpha chịu lực F dọc trục, phản lực N và lực ma sát F_mp](/public/kvant/1971-10/figures/scan-0043.jpg)

Làm một vòng thòng lọng bằng sợi chỉ, luồn vào thanh và kéo theo phương ngang (hình 9). Nếu sợi chỉ được luồn gần mặt phẳng ngang thì thanh sẽ trượt. Nếu ta nâng dần sợi chỉ lên dọc theo thanh, thì đến một độ cao $$h_0$$ nào đó so với mặt phẳng, thanh sẽ không trượt nữa mà bắt đầu lật. Khi đó lực kéo $$F$$ bằng lực ma sát:

$$F = kmg,$$

và mômen của lực $$F$$ đối với trục đi qua điểm $$A$$ bằng mômen của trọng lực:

$$F h_0 = mg \frac{a}{2},$$

trong đó $$a$$ là cạnh của đáy hình vuông của thanh. Giải hệ hai phương trình này ta tìm được

$$k = \frac{a}{2h_0}.$$

Dùng thước đo $$a$$ và $$h_0$$ ta tìm được hệ số ma sát giữa thanh và mặt phẳng.

Lời giải như trên do I. Sidorov (Moskva), A. Petrov (Asbest, tỉnh Sverdlovsk), M. Rozov (Minsk), S. Iudin (Volgograd), D. Shapiro (Cheliabinsk), A. Aleksandrov (Glazov), G. Simonenkov (Kaunas) gửi đến.

Một lời giải thú vị khác do A. Kalika (Baku) và S. Sobolev (Moskva) gửi đến như sau. Làm nghiêng thanh và giữ nó dưới một góc $$\alpha$$ nào đó so với phương thẳng đứng, tác dụng lên thanh một lực $$F$$ dọc theo trục thanh (hình 10). Khi đó ngoài trọng lực còn có phản lực $$N = mg + F \cos \alpha$$ và lực ma sát $$F_{\text{mp}}$$ tác dụng lên thanh. Nếu lực ma sát chưa đạt tới giá trị cực đại bằng $$kN = k(mg + F \cos \alpha)$$ thì đầu dưới của thanh không trượt. Khi đó lực ma sát bằng $$F \sin \alpha$$. Như vậy đầu thanh không trượt khi

$$F \sin \alpha < kmg + kF \cos \alpha,$$

tức là khi

$$F < \frac{kmg}{\sin \alpha - k \cos \alpha}.$$

Không khó thấy rằng khi $$k > \operatorname{tg} \alpha$$ thì không thể làm thanh dịch chuyển được dù lực $$F$$ có lớn đến đâu. Tìm góc $$\alpha_0$$ mà tại đó thanh bắt đầu dịch chuyển. Dùng thước kẻ đo độ cao từ mặt phẳng ngang đến cạnh đầu trên của thanh nghiêng và bề rộng thanh rồi tính $$\operatorname{tg} \alpha_0$$, ta tìm được hệ số ma sát $$k$$.

### Ф78

*Người ta đưa rất chậm $$20\text{ g}$$ khí hêli đựng trong xilanh có pit-tông từ trạng thái I ($$P_1 = 4{,}1\text{ atm}, V_1 = 32\text{ l}$$) sang trạng thái II ($$P_2 = 15{,}5\text{ atm}, V_2 = 9\text{ l}$$). Hỏi khí đạt tới nhiệt độ lớn nhất bằng bao nhiêu trong quá trình này, nếu đồ thị phụ thuộc của áp suất theo thể tích là một đường thẳng (hình 11)?*

![Hình 16: Đồ thị P(V) với đường thẳng I–II tiếp xúc với một đường đẳng nhiệt](/public/kvant/1971-10/figures/scan-0044.jpg)

Vẽ lên đồ thị một lưới các đường đẳng nhiệt — các hypebol $$PV = \frac{m}{\mu} RT = \text{const}$$. Nhiệt độ khí càng cao thì đỉnh hypebol càng xa gốc tọa độ. Do đó rõ ràng trong quá trình I–II, khí đạt nhiệt độ cực đại tại trạng thái mà đường hypebol tương ứng không cắt đoạn thẳng I–II mà chỉ tiếp xúc với nó.

Vì điểm có tọa độ $$P$$ và $$V$$ tương ứng với nhiệt độ cực đại nằm cả trên hypebol lẫn trên đường thẳng, nên tọa độ của nó thỏa mãn đồng thời hai phương trình: phương trình hypebol

$$PV = \frac{m}{\mu} RT$$

và phương trình đường thẳng

$$P = \alpha V + \beta$$

($$\alpha$$ và $$\beta$$ là các hằng số sẽ được xác định ngay sau đây). Thay $$P$$ từ phương trình thứ hai vào phương trình thứ nhất ta được phương trình bậc hai đối với $$V$$:

$$\alpha V^2 + \beta V - \frac{m}{\mu} RT = 0.$$

Vì hypebol và đường thẳng chỉ có một điểm chung nên phương trình này chỉ có thể có một nghiệm, tức là biệt thức của nó bằng không:

$$\beta^2 + 4\alpha \frac{m}{\mu} RT = 0.$$

Giải phương trình cuối cùng theo $$T$$, ta tìm được

$$T = -\frac{\beta^2 \mu}{4\alpha m R}.$$

Bây giờ ta thế giá trị của $$\alpha$$ và $$\beta$$ vào biểu thức này. Do các điểm I và II thuộc đường thẳng $$P = \alpha V + \beta$$ nên $$P_1 = \alpha V_1 + \beta$$ và $$P_2 = \alpha V_2 + \beta$$. Giải hệ phương trình này ta tìm được

$$\alpha = -\frac{P_2 - P_1}{V_1 - V_2}, \qquad \beta = \frac{P_2 V_1 - P_1 V_2}{V_1 - V_2}.$$

Do đó

$$T = \frac{(P_2 V_1 - P_1 V_2)^2 \mu}{4(P_2 - P_1)(V_1 - V_2) m R}.$$

Thay các giá trị số của các đại lượng vào biểu thức trên ta thu được

$$T \approx 490^\circ\text{K}.$$

Lời giải đúng do M. Preger (Tomsk), V. Rudko (Kiev), N. Fedin (Omsk), G. Zaitsev (Gagra), L. Knizhnerman (Moskva), O. Masliuk (Novomirgorod), V. Trunkov (Gomel), E. Rozov (Minsk), A. Petrov (Asbest), L. Tsiferblat (Lvov), I. Vigdorovich (Simferopol), V. Tyryshkin (Kuibyshev), V. Martynov (Ioshkar-Ola), V. Klimov (Solnechnogorsk), A. Tovbsh (Odessa), G. Fast (Karaganda), M. Glikman (Kishinev), A. Zisman (Pskov), A. Esin (Ligiul), A. Tarnopolsky (Nikolaev), M. Sarkisian (Agaran) gửi đến.

*I. Sh. Slobodetsky*

## Hệ phương trình đại số {#bai-13}

*M. I. Shabunin · Thực hành cho thí sinh · Trang 45–48*

Trong các kỳ thi tuyển sinh vào các trường đại học, người ta thường ra các hệ phương trình đại số; đặc biệt, những hệ như vậy xuất hiện trong các bài toán lập phương trình. Kinh nghiệm chấm thi cho thấy nhiều thí sinh xử lý việc giải hệ phương trình chưa đạt yêu cầu.

Vấn đề là học sinh thường hiểu việc tìm nghiệm của một hệ phương trình chỉ đơn thuần như việc thực hiện máy móc một loạt các phép biến đổi đại số «quen thuộc». Trong khi đó lại bỏ qua một điều quan trọng: một số phép biến đổi có thể dẫn đến xuất hiện nghiệm ngoại lai hoặc làm mất nghiệm của hệ ban đầu.

Nếu không có sự biện luận tương ứng thì lời giải của hệ phương trình không chặt chẽ về mặt logic. Đặc biệt, chúng ta có thể không nhận ra việc đánh mất một số nghiệm. Đáng tiếc là những lời giải hệ phương trình có lập luận chặt chẽ và trình bày chuẩn xác trong bài làm của thí sinh lại rất hiếm gặp.

Việc trình bày chi tiết tất cả các vấn đề quan trọng liên quan đến hệ phương trình sẽ đòi hỏi quá nhiều chỗ (bạn đọc có thể tham khảo thêm cuốn sách của V. G. Boltiansky, Iu. V. Sidorov và M. I. Shabunin «Các bài giảng và bài toán về toán học sơ cấp», Moskva, NXB «Nauka», 1971). Do đó chúng tôi chỉ giới hạn ở việc nêu các kiến thức lý thuyết cơ bản liên quan đến giải hệ ba phương trình ba ẩn, sau đó xét một vài ví dụ.

Trước tiên hãy nhắc lại một số định nghĩa.

Một hệ ba phương trình ba ẩn có thể viết dưới dạng

$$\begin{cases} f_1(x, y, z) = 0, \\ f_2(x, y, z) = 0, \\ f_3(x, y, z) = 0 \end{cases} \quad (1)$$

hoặc viết gọn bằng cách bỏ qua các ẩn:

$$\begin{cases} f_1 = 0, \\ f_2 = 0, \\ f_3 = 0. \end{cases}$$

Chúng tôi sẽ chỉ xét các hệ đại số, tức là các hệ mà vế trái của mỗi phương trình là một đa thức đối với các ẩn.

*Nghiệm* của hệ (1) là bộ ba số $$(x_0, y_0, z_0)$$ mà khi thay lần lượt vào $$x, y, z$$ thì mỗi phương trình của hệ (1) trở thành một đẳng thức số đúng. *Giải hệ phương trình* có nghĩa là tìm tất cả các nghiệm của nó.

Hai hệ phương trình

$$\begin{cases} f_1 = 0, \\ f_2 = 0, \\ f_3 = 0 \end{cases} \quad (2) \qquad \text{và} \qquad \begin{cases} g_1 = 0, \\ g_2 = 0, \\ g_3 = 0 \end{cases} \quad (3)$$

được gọi là *tương đương* nếu chúng có cùng tập nghiệm, nghĩa là mọi nghiệm của hệ (2) đều là nghiệm của hệ (3) và ngược lại, mọi nghiệm của hệ (3) đều là nghiệm của hệ (2). Để ký hiệu sự tương đương của hệ (2) và hệ (3), người ta dùng ký hiệu «$$(2) \Longleftrightarrow (3)$$».

Nhận xét rằng nếu ta tìm được tất cả các nghiệm của hệ (3) tương đương với hệ (2), thì qua đó cũng đã tìm được tất cả các nghiệm của hệ (2). Trong trường hợp này không cần phải thử lại nghiệm, tức là không cần thay các giá trị tìm được của ẩn vào hệ ban đầu (2).

Phương trình

$$F(x, y, z) = 0 \quad (4)$$

được gọi là *hệ quả* của hệ (1) nếu mỗi nghiệm của hệ (1) đều thỏa mãn phương trình (4). Ký hiệu «$$(1) \Longrightarrow (4)$$» có nghĩa là phương trình (4) là hệ quả của hệ (1).

Ta nói hệ (1) tương đương với *tuyển (hợp)* các hệ

$$\begin{cases} F_1 = 0, \\ F_2 = 0, \\ F_3 = 0 \end{cases} \quad (5) \qquad \text{và} \qquad \begin{cases} G_1 = 0, \\ G_2 = 0, \\ G_3 = 0, \end{cases} \quad (6)$$

nếu thỏa mãn hai điều kiện sau:
a) mỗi nghiệm của hệ (1) là nghiệm của ít nhất một trong hai hệ (5), (6);
b) mỗi nghiệm của bất kỳ hệ nào trong (5), (6) đều là nghiệm của hệ (1).

Ký hiệu «$$(1) \Longleftrightarrow [(5) \lor (6)]$$» có nghĩa là hệ (1) tương đương với tuyển của hai hệ (5) và (6).

Nếu hệ (1) tương đương với tuyển hai hệ (5) và (6), ta có thể giải từng hệ (5), (6) rồi lấy hợp các tập nghiệm của chúng; hợp này cho toàn bộ tập nghiệm của hệ (1) (tuyển các hệ xuất hiện khi xét các trường hợp khác nhau kiểu $$x > 0, x < 0, x = 0$$).

Bây giờ hãy phát biểu một số tính chất thường dùng nhất khi giải hệ phương trình. Chúng tôi không chứng minh các tính chất này; dựa vào các định nghĩa trên, bạn đọc có thể dễ dàng tự chứng minh.

**I.** Giả sử một trong các phương trình của hệ (1), để cụ thể là phương trình thứ nhất, «tách» thành hai phương trình, chẳng hạn có dạng

$$g_1(x, y, z) g_2(x, y, z) = 0,$$

trong đó $$g_1, g_2$$ là các đa thức theo $$x, y, z$$. Khi đó hệ (1) tương đương với tuyển hai hệ sau:

$$\begin{cases} g_1 = 0, \\ f_2 = 0, \\ f_3 = 0 \end{cases} \qquad \text{và} \qquad \begin{cases} g_2 = 0, \\ f_2 = 0, \\ f_3 = 0. \end{cases}$$

Khẳng định này dễ dàng mở rộng cho trường hợp hai hoặc ba phương trình của hệ (1) «tách» thành nhiều phương trình.

**II.** Nếu phương trình (4) là hệ quả của hệ (1), thì khi bổ sung phương trình (4) vào hệ (1), ta thu được hệ gồm bốn phương trình $$\{(1), (4)\}$$ tương đương với hệ ban đầu.

**III.** Giả sử phương trình (4), là hệ quả của hệ (1), «tách» thành hai phương trình:

$$F_1(x, y, z) \cdot F_2(x, y, z) = 0,$$

với $$F_1, F_2$$ là các đa thức theo $$x, y, z$$. Khi đó hệ (1) tương đương với tuyển hai hệ:

$$\begin{cases} f_1 = 0, \\ f_2 = 0, \\ f_3 = 0, \\ F_1 = 0 \end{cases} \qquad \text{và} \qquad \begin{cases} f_1 = 0, \\ f_2 = 0, \\ f_3 = 0, \\ F_2 = 0. \end{cases}$$

**IV.** Hệ phương trình (1) tương đương với mỗi hệ sau đây:

$$\begin{cases} f_1 - f_2 = 0, \\ f_2 = 0, \\ f_3 = 0; \end{cases} \qquad \begin{cases} f_1 - f_2 = 0, \\ f_2 - f_3 = 0, \\ f_3 = 0; \end{cases} \qquad \begin{cases} f_1 + f_2 = 0, \\ f_1 + f_3 = 0, \\ f_2 + f_3 = 0 \end{cases}$$

(khả năng cộng vào một phương trình của hệ một phương trình khác nhân với một số tùy ý).

**V.** Giả sử một trong các phương trình của hệ (1), chẳng hạn phương trình đầu $$f_1(x, y, z) = 0$$, tương đương với phương trình $$x = \varphi(y, z)$$ — một đa thức theo $$y$$ và $$z$$. Khi đó hệ (1) tương đương với hệ

$$\begin{cases} x = \varphi(y, z), \\ f_2[\varphi(y, z), y, z] = 0, \\ f_3[\varphi(y, z), y, z] = 0. \end{cases}$$

Khẳng định này là cơ sở của *phương pháp thế (khử ẩn)*: hệ (1) được đưa về hệ phương trình

$$\begin{cases} f_2[\varphi(y, z), y, z] = 0, \\ f_3[\varphi(y, z), y, z] = 0 \end{cases}$$

với hai ẩn $$y, z$$.

Trước khi chuyển sang phân tích các ví dụ, ta lưu ý một điều. Khi xét một hệ phương trình cụ thể, không phải lúc nào cũng nhận ra ngay tổ hợp các phương trình đóng vai trò «chìa khóa» cho lời giải, hay tìm được phép biến đổi giúp đơn giản hóa đủ mức. Tất nhiên không có công thức chung nào để tìm cách giải hệ. Chỉ có kinh nghiệm phong phú mới giúp «nhìn thấy» những đặc điểm của hệ đã cho để đưa nó về một hệ khác giải được dễ dàng.

**Ví dụ 1.** *Giải hệ phương trình*

$$\begin{cases} xy + z^2 = 2, \\ yz + x^2 = 2, \\ xz + y^2 = 2. \end{cases} \quad (7)$$

*Lời giải.* Trừ phương trình thứ nhất khỏi phương trình thứ hai và phân tích vế trái thành nhân tử, ta được

$$(x - z)(x - y + z) = 0.$$

Tương tự, trừ phương trình thứ hai khỏi phương trình thứ ba, ta tìm được

$$(y - x)(x + y - z) = 0.$$

Theo tính chất IV, hệ (7) tương đương với hệ

$$\begin{cases} (x - z)(x - y + z) = 0, \\ (y - x)(x + y - z) = 0, \\ xz + y^2 = 2. \end{cases} \quad (8)$$

Vì vế trái của hai phương trình đầu hệ (8) là tích của hai đa thức nên hệ (8) tương đương (theo tính chất I) với tuyển bốn hệ sau:

$$\begin{cases} x - z = 0, \\ y - x = 0, \\ xz + y^2 = 2; \end{cases} \quad (8_1) \qquad \begin{cases} x - z = 0, \\ x + y - z = 0, \\ xz + y^2 = 2; \end{cases} \quad (8_2)$$

$$\begin{cases} x - y + z = 0, \\ y - x = 0, \\ xz + y^2 = 2; \end{cases} \quad (8_3) \qquad \begin{cases} x - y + z = 0, \\ x + y - z = 0, \\ xz + y^2 = 2. \end{cases} \quad (8_4)$$

Rõ ràng mỗi hệ trong bốn hệ thu được đều đơn giản hơn hệ ban đầu (7).

Giải các hệ $$(8_1), (8_2), (8_3), (8_4)$$ bằng phương pháp khử ẩn (tính chất V) rồi lấy hợp các nghiệm của chúng, ta thu được tám bộ ba số sau:

$$(1, 1, 1), \quad (-1, -1, -1),$$

$$(\sqrt{2}, 0, \sqrt{2}), \quad (-\sqrt{2}, 0, -\sqrt{2}),$$

$$(\sqrt{2}, \sqrt{2}, 0), \quad (-\sqrt{2}, -\sqrt{2}, 0),$$

$$(0, \sqrt{2}, \sqrt{2}), \quad (0, -\sqrt{2}, -\sqrt{2}).$$

Tám bộ số này tạo thành toàn bộ tập nghiệm của hệ (7), vì

$$(7) \Longleftrightarrow (8) \Longleftrightarrow [(8_1) \lor (8_2) \lor (8_3) \lor (8_4)].$$

Trong trường hợp này việc thử lại nghiệm là thừa.

**Ví dụ 2** *(MFTI, 1969).* *Giải hệ phương trình*

$$\begin{cases} x^2 y = x + y - z, \\ z^2 x = x - y + z, \\ y^2 x = y - x + z. \end{cases} \quad (9)$$

*Lời giải.* (Lưu ý trong nguyên bản phương trình cuối là $$y^2 z$$ hoặc in nhầm $$y^2 x$$ ở dòng đầu nhưng sang bước sau biến đổi thành $$y^2 z$$.) Cộng từng cặp phương trình của hệ này, ta thu được hệ

$$\begin{cases} x^2 y + z^2 x = 2x, \\ x^2 y + y^2 z = 2y, \\ z^2 x + y^2 z = 2z, \end{cases} \quad (10)$$

hệ này (theo tính chất IV) tương đương với hệ (9). Hệ (10) đơn giản hơn hệ (9) vì mỗi phương trình của hệ (10) đều «tách» thành hai phương trình.

Có thể viết lại hệ (10) như sau:

$$\begin{cases} x(z^2 + xy - 2) = 0, \\ y(x^2 + yz - 2) = 0, \\ z(y^2 + xz - 2) = 0; \end{cases}$$

theo khẳng định I, nó tương đương với tuyển tám hệ sau:

$$\begin{cases} x = 0, \\ y = 0, \\ z = 0; \end{cases} \quad (10_1) \qquad \begin{cases} x = 0, \\ y = 0, \\ y^2 + xz - 2 = 0; \end{cases} \quad (10_2)$$

$$\begin{cases} x = 0, \\ x^2 + yz - 2 = 0, \\ z = 0; \end{cases} \quad (10_3) \qquad \begin{cases} z^2 + xy - 2 = 0, \\ y = 0, \\ z = 0; \end{cases} \quad (10_4)$$

$$\begin{cases} z^2 + xy - 2 = 0, \\ x^2 + yz - 2 = 0, \\ z = 0; \end{cases} \quad (10_5) \qquad \begin{cases} x = 0, \\ x^2 + yz - 2 = 0, \\ y^2 + xz - 2 = 0; \end{cases} \quad (10_6)$$

$$\begin{cases} z^2 + xy - 2 = 0, \\ y = 0, \\ y^2 + xz - 2 = 0; \end{cases} \quad (10_7) \qquad \begin{cases} z^2 + xy - 2 = 0, \\ x^2 + yz - 2 = 0, \\ y^2 + xz - 2 = 0. \end{cases} \quad (10_8)$$

Hệ $$(10_1)$$ có nghiệm $$(0, 0, 0)$$; các hệ $$(10_2), (10_3), (10_4)$$ vô nghiệm; hệ $$(10_5)$$ có các nghiệm $$(\sqrt{2}, \sqrt{2}, 0), (-\sqrt{2}, -\sqrt{2}, 0)$$; hệ $$(10_6)$$ có các nghiệm $$(0, \sqrt{2}, \sqrt{2}), (0, -\sqrt{2}, -\sqrt{2})$$; hệ $$(10_7)$$ có các nghiệm $$(\sqrt{2}, 0, \sqrt{2}), (-\sqrt{2}, 0, -\sqrt{2})$$; hệ $$(10_8)$$ trùng với hệ (7) đã xét ở ví dụ 1. Vì

$$(9) \Longleftrightarrow (10) \Longleftrightarrow [(10_1) \lor (10_2) \lor \dots \lor (10_7) \lor (7)],$$

nên tập tất cả các nghiệm của hệ (9) là hợp các tập nghiệm của các hệ $$(10_1), (10_5), (10_6), (10_7), (7)$$. Kết quả thu được bộ nghiệm của hệ (7) đã nêu ở trên cùng với thêm một nghiệm $$(0, 0, 0)$$.

### Bài tập

Tìm tất cả các nghiệm của các hệ phương trình:

**1.** *(MFTI, 1969).* $$\begin{cases} xy + x + y = 7, \\ yz + y + z = -3, \\ xz + x + z = -5. \end{cases}$$

**2.** *(MFTI, 1970).* $$\begin{cases} 3xy - \frac{16}{xz} = -5, \\ xz + \frac{8}{yz} = 4, \\ yz - \frac{3}{xy} = 1. \end{cases}$$

**3.** *(MFTI, 1970).* $$\begin{cases} 4xy + x^2 + y^2 = 1, \\ 8xz + x^2 + 4z^2 = -2, \\ 8yz + y^2 + 4z^2 = 1. \end{cases}$$

**4.** *(MFTI, 1969).* $$\begin{cases} 2(x^2 + y^2) = xyz, \\ 10(y^2 + z^2) = 29xyz, \\ 5(z^2 + x^2) = 13xyz. \end{cases}$$

Tìm các nghiệm thực của các hệ phương trình:

**5.** *(MFTI, 1969).* $$\begin{cases} xyz^2 = -y - 2x, \\ 2x^2 yz = -y - z, \\ 3xy^2 z = 2x - z. \end{cases}$$

**6.** *(MFTI, 1969).* $$\begin{cases} x^3 + y^3 = 19xy + 7xz + 11yz, \\ x^3 + z^3 = 26(xy + xz + yz), \\ y^3 + z^3 = 47xy + 35xz + 39yz. \end{cases}$$

**7.** *(MFTI, 1970).* $$\begin{cases} 3x - 6y - 8z = xyz^2, \\ 2x - 5y - 7z = -x^2 yz, \\ 3x - 9y - 13z = -xy^2 z. \end{cases}$$

## Ghi chép cờ vua – toán học {#bai-14}

*E. Ia. Gik · Cờ vua – Toán học · Trang 49–52*

### Quân hậu — người lính gác

Ở phần trước của loạt bài ghi chép (xem «Kvant» № 8, 9), chúng ta đã biết rằng quân mã có thể đi qua tất cả các ô của bàn cờ kích thước $$8 \times 8$$, mỗi ô đúng một lần.

Vấn đề đi qua hết bàn cờ thông thường bằng các quân cờ khác được giải quyết đơn giản hơn nhiều. Chẳng hạn, đối với quân xe, một lộ trình như vậy được vẽ trên hình 1. Ở đây quân xe đạt mục tiêu của mình bằng 14 lần rẽ dọc đường. Hãy chứng minh rằng không thể giảm số lần rẽ này xuống được nữa.

![Hình 17: Đường đi hở của quân xe đi qua 64 ô bàn cờ với 14 lần rẽ](/public/kvant/1971-10/figures/scan-0049.jpg)

![Hình 18: Đường đi khép kín của quân xe trên bàn cờ 8×8](/public/kvant/1971-10/figures/scan-0049.jpg)

Lộ trình nói trên (nhân tiện, cũng phù hợp cho cả quân hậu và quân vua) không khép kín. Tuy nhiên có thể đề xuất một lộ trình khép kín (hình 2). Ở đây quân xe nếu muốn từ ô kết thúc hành trình là a2 có thể quay trở lại ô xuất phát a1. Hãy tự kiểm chứng rằng trên bàn cờ có kích thước lẻ (chẳng hạn $$7 \times 7$$ hoặc $$9 \times 9$$), không tồn tại đường đi khép kín cho quân xe nữa.

Dễ hiểu rằng đối với quân tượng, bài toán nói chung là không đặt ra đúng (quân tượng chỉ đi được trên các ô cùng màu), nhưng nếu chỉ giới hạn ở các ô trắng hoặc chỉ các ô đen thì nó cũng dễ dàng được giải quyết.

Bây giờ chúng ta chuyển sang một trong những lớp bài toán toán học phổ biến nhất trên bàn cờ. Những bài toán này liên quan đến các cách xếp quân cờ khác nhau, nên thường được gọi là các bài toán tổ hợp. Có lẽ nổi tiếng nhất trong số đó là «bài toán tám quân hậu» được nhà toán học Đức vĩ đại C. F. Gauss đặt ra vào năm 1850.

*Hãy xếp lên bàn cờ 8 quân hậu sao cho không có hai quân nào đe dọa nhau.* (Tất nhiên, dưới góc độ cờ vua, hai quân cùng màu không thể đe dọa nhau, nhưng chúng ta dùng thuật ngữ truyền thống.)

![Hình 19: Một cách xếp 8 quân hậu không ăn nhau trên bàn cờ 8×8](/public/kvant/1971-10/figures/scan-0049.jpg)

![Hình 20: Thế cờ đối xứng gương của hình 3 qua đường nét đứt](/public/kvant/1971-10/figures/scan-0050.jpg)

Trên hình 3 vẽ một trong các lời giải có thể của bài toán, còn tổng cộng có tất cả 92 lời giải. Người ta cũng đã chứng minh rằng cả 92 lời giải đều thu được từ 12 thế cơ bản bằng cách lấy đối xứng gương và xoay bàn cờ đi $$90^\circ, 180^\circ$$ và $$270^\circ$$. Chẳng hạn, khi lấy đối xứng gương (qua đường nét đứt) thế cờ đã cho, ta nhận được một thế cờ khác thỏa mãn yêu cầu (hình 4). (Bài toán này được giải chi tiết trong sách của L. Ia. Okunev «Các bài toán tổ hợp trên bàn cờ», ONTI NKTP Liên Xô, 1936.)

Thật thú vị là bản thân Gauss ban đầu dự đoán rằng bài toán chỉ có 72 lời giải và nghi ngờ tính đúng đắn của con số 92. Ngày nay bài toán này và những bài tương tự được giải chỉ trong vài phút. Chỉ cần lập một chương trình không phức tạp và nạp vào máy tính điện tử, chẳng mấy chốc cả 92 thế cờ sẽ được in ra.

Hãy phát biểu hai câu hỏi dẫn ta tương ứng tới hai lớp bài toán tổ hợp đa dạng:

1. *Số lượng lớn nhất các quân cờ cùng loại (hậu, xe, mã, tượng và vua) có thể xếp lên bàn cờ sao cho không có hai quân nào đe dọa nhau là bao nhiêu?*
2. *Số lượng nhỏ nhất các quân cờ cùng loại có thể xếp lên bàn cờ sao cho chúng kiểm soát (đe dọa) toàn bộ các ô còn trống trên bàn cờ là bao nhiêu?*

Số thứ nhất trong lý thuyết đồ thị được gọi là *số ổn định trong*, còn số thứ hai gọi là *số ổn định ngoài*. Những khái niệm này không hề trừu tượng mà đóng vai trò quan trọng trong nhiều bài toán toán học. Một ví dụ là bài toán *người lính gác* nổi tiếng: *Trong nhà tù của thành phố $$N$$, cạnh mỗi phòng giam có thể đặt một lính gác. Đứng ở một phòng giam, người lính gác cũng nhìn thấy những gì đang xảy ra trong một số phòng giam khác có hành lang dẫn thẳng tới phòng này. Cần ít nhất bao nhiêu lính gác để quan sát toàn bộ các phòng giam?*

Nếu xem bàn cờ như một nhà tù (mong các kỳ thủ thứ lỗi cho phép so sánh này), trong đó các ô là các phòng giam, còn các cột dọc, hàng ngang và đường chéo là các hành lang, thì làm «lính gác» tự nhiên nhất là các quân hậu có thể quan sát theo mọi hướng bất kỳ.

![Hình 21: Cách xếp 5 quân hậu canh giữ toàn bộ 64 ô bàn cờ](/public/kvant/1971-10/figures/scan-0050.jpg)

Hóa ra chỉ cần 5 quân hậu là hoàn toàn đủ để canh giữ toàn bộ «nhà tù» bàn cờ (hình 5). Thực chất chúng ta đã xác định được số ổn định ngoài của quân hậu bằng 5 (không khó chứng minh rằng bốn lính gác là chưa đủ). Người ta đã chứng minh rằng có 4860 cách xếp 5 quân hậu làm lính gác. Nhân tiện, trong ví dụ của chúng tôi các quân hậu còn có thêm một tính chất thú vị: bản thân chúng không đe dọa lẫn nhau.

Từ đó suy ra rằng để bắt được một quân hậu đơn độc của đối phương (không có vua trên bàn cờ), chỉ cần có 5 quân hậu là đủ. Tuy nhiên trong cờ đam người ta biết rằng 3 quân hậu (đam) có thể thắng 1 quân hậu (nếu quân này không đứng trên «đường lớn»), dù chúng không thể kiểm soát đồng thời tất cả các ô đen của bàn cờ. Sẽ rất thú vị nếu tìm hiểu xem liệu có thể bắt được quân hậu đối phương với ít hơn năm quân hậu hay không.

Nếu đặt lên bàn cờ 9 quân hậu thì ít nhất hai trong số đó sẽ nằm trên cùng một cột dọc hoặc hàng ngang, tức là sẽ đe dọa nhau. Do đó số ổn định trong của quân hậu bằng 8 (hình 3, 4), và có tất cả 92 thế phù hợp.

Các bài toán của chúng ta giải đặc biệt dễ dàng đối với quân xe — có lẽ vì bản tính thẳng thắn của nó. Cần 8 quân xe làm lính gác; chỉ cần xếp chúng dọc theo một hàng ngang hoặc cột dọc bất kỳ. Cũng không khó chỉ ra rằng số ổn định trong của quân xe bằng 8, và số cách xếp tương ứng là $$8!$$ — số hoán vị của 8 phần tử ($$n! = 1 \cdot 2 \cdot \dots \cdot n$$; xem chẳng hạn bài viết của N. Ia. Vilenkin «Tổ hợp», «Kvant» № 1, 1971). Thế cờ trên hình 6 thỏa mãn cả hai yêu cầu.

![Hình 22: Cách xếp 8 quân xe vừa không ăn nhau vừa kiểm soát toàn bộ bàn cờ](/public/kvant/1971-10/figures/scan-0051.jpg)

Hãy chứng minh rằng nếu các quân xe được đánh số (tức là phân biệt với nhau) thì có tới $$(8!)^2$$ cách xếp cần thiết. Trên bàn cờ kích thước $$n \times n$$, các số này tương ứng là $$n!$$ và $$(n!)^2$$.

Đối với quân tượng, để kiểm soát toàn bộ bàn cờ cũng cần số lượng đúng bằng quân xe — 8 (hình 7). Tuy nhiên số quân tượng có thể xếp sao cho không ăn nhau lại gần gấp đôi quân xe — 14 (hình 8). Để chứng minh, hãy xét các đường chéo đi lên từ trái sang phải (trên hình 8 là các đường nét đứt); có tổng cộng 15 đường chéo như vậy. Trên mỗi đường chỉ có thể đặt nhiều nhất một quân tượng vì chúng không được đe dọa nhau. Do đó tổng số quân tượng không vượt quá 15. Nhưng cũng không thể xếp đúng 15 quân tượng: hai đường chéo ngoài cùng chỉ gồm một ô duy nhất. Vậy số cần tìm không lớn hơn 14. Một lời giải được vẽ trên hình 8. Lập luận tương tự cho thấy trên bàn cờ kích thước $$n \times n$$ không thể xếp quá $$2n - 2$$ quân tượng.

![Hình 23: Cách xếp 8 quân tượng kiểm soát toàn bộ bàn cờ](/public/kvant/1971-10/figures/scan-0051.jpg)

![Hình 24: Cách xếp 14 quân tượng không ăn nhau trên bàn cờ 8×8](/public/kvant/1971-10/figures/scan-0051.jpg)

Hãy chứng minh rằng số cách xếp tượng hợp lệ trên một bàn cờ bất kỳ là bình phương của một số.

Bây giờ hãy chuyển sang quân mã. Đặt 32 quân mã chỉ vào các ô trắng hoặc chỉ vào các ô đen, ta được một cách xếp mà chúng không ăn nhau. Ta chứng minh 32 là số ổn định trong của quân mã. Để làm điều đó, chia bàn cờ thành 8 hình chữ nhật bằng nhau (hình 9). Dễ nhận thấy một quân mã đặt trong một hình chữ nhật tấn công đúng một ô khác trong chính hình chữ nhật đó, và với hai quân mã khác nhau thì hai ô bị tấn công cũng khác nhau. Vì mỗi hình chữ nhật có 8 ô nên bên trong nó có thể xếp nhiều nhất 4 quân mã không ăn nhau, và tổng số không vượt quá $$4 \times 8 = 32$$. Hãy chứng minh rằng chỉ có đúng hai cách xếp nói trên — các quân mã chỉ đứng trên các ô trắng hoặc chỉ đứng trên các ô đen.

![Hình 25: Chia bàn cờ thành 8 hình chữ nhật bằng nhau để chứng minh số ổn định trong của quân mã là 32](/public/kvant/1971-10/figures/scan-0052.jpg)

![Hình 26: Cách xếp 12 quân mã kiểm soát toàn bộ bàn cờ](/public/kvant/1971-10/figures/scan-0052.jpg)

Số ổn định ngoài của quân mã bằng 12 (hình 10).

Bây giờ hãy xét quân vua. Không khó kiểm tra rằng không thể xếp quá 16 quân vua không đứng cạnh nhau (tức là không đe dọa nhau) (hình 11). Số ổn định ngoài của quân vua bằng 9 (hình 12). Trong mỗi một trong 9 hình chữ nhật đánh dấu trên hình 12 có một ô mà chỉ quân vua đứng trên ô của chính hình chữ nhật đó mới có thể đe dọa tới được. Do đó để tất cả các ô đều bị kiểm soát, trong mỗi một trong 9 phần phải có ít nhất một quân vua, vậy số cần tìm bằng 9.

![Hình 27: Cách xếp 16 quân vua không ăn nhau trên bàn cờ](/public/kvant/1971-10/figures/scan-0052.jpg)

![Hình 28: Cách xếp 9 quân vua kiểm soát toàn bộ bàn cờ](/public/kvant/1971-10/figures/scan-0052.jpg)

![Hình 29: Cách xếp 32 quân tốt thỏa mãn cả hai điều kiện](/public/kvant/1971-10/figures/scan-0052.jpg)

Rõ ràng hai quân tốt không thể đồng thời đe dọa lẫn nhau. Tuy nhiên nếu trong câu hỏi 1 (tr. 50) thay cụm từ «đe dọa lẫn nhau» bằng «ít nhất một quân đe dọa quân kia» và cho phép tốt đứng trên hàng ngang thứ nhất thì hai câu hỏi 1 và 2 cũng trở nên hợp lệ đối với quân tốt. Đáp số là 32, và cách xếp các quân tốt trên hình 13 thỏa mãn cả hai yêu cầu.

Tổng kết lại các nghiên cứu, ta có thể lập bảng sau:

| Quân cờ | Vua | Hậu | Xe | Tượng | Mã | Tốt |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Số ổn định ngoài | 9 | 5 | 8 | 8 | 12 | 32 |
| Số ổn định trong | 16 | 8 | 8 | 14 | 32 | 32 |

Việc khôi phục các chứng minh còn thiếu, tìm số lượng các cách xếp tương ứng và rút ra kết luận từ bảng trên được dành lại cho bạn đọc tự thực hiện. Dưới dạng các bài toán hết sức nghiêm túc, có thể đề xuất tất cả các bài chúng ta vừa xét nhưng trên bàn cờ kích thước $$n \times n$$ (một loạt các bài toán như vậy được xét trong sách của A. M. Iaglom và I. M. Iaglom «Các bài toán không sơ cấp được trình bày một cách sơ cấp», Moskva, NXB Fizmatgiz, 1954). Lưu ý rằng một số trong đó rất khó, còn một số khác thậm chí đến nay vẫn chưa tìm được lời giải. Chẳng hạn, số ổn định ngoài của quân hậu đến nay vẫn chưa biết. Nói cách khác, bài toán mở sau vẫn chưa có lời giải:

*Vấn đề.* Số lượng nhỏ nhất các quân hậu có thể xếp lên bàn cờ kích thước $$n \times n$$ sao cho tất cả các ô trống trên bàn cờ đều nằm dưới sự đe dọa là bao nhiêu?

## Những tuyển tập sai lầm của tác giả {#bai-15}

*A. F. Khrustalev · Điểm sách, Thư mục · Trang 53–54*

Khát khao tri thức ngày càng tăng của thanh niên và triển vọng phát triển rộng lớn của nền giáo dục đại học trong nước do Đại hội XXIV ĐCS Liên Xô vạch ra đặt ra những yêu cầu đặc biệt đối với chất lượng sách xuất bản cho học sinh, sinh viên, và đặc biệt là chất lượng các sách hướng dẫn ôn thi vào đại học. Ban biên tập từng lưu ý rằng trong số các sách đó có những cuốn chứa nhiều thiếu sót nghiêm trọng và thậm chí cả những sai lầm thô bạo (xem «Kvant» № 11, 1970). Đáng tiếc là chúng tôi buộc phải quay lại vấn đề này một lần nữa.

Trong số này chúng tôi đăng bài điểm sách hai cuốn giáo trình được xuất bản tại Kiev và Leningrad. Được in với số lượng lớn, những cuốn sách này đã phát tán khắp cả nước. Chúng tôi muốn cảnh báo bạn đọc không nên quá tin tưởng vào những cuốn sách như vậy. Ban biên tập tạp chí «Kvant» đã gửi thư lên Bộ Giáo dục đại học và trung học chuyên nghiệp Liên Xô về sự cần thiết phải thiết lập sự kiểm soát đáng tin cậy đối với việc xuất bản sách ôn thi vào đại học.

Gần đây Nhà xuất bản Đại học Kiev đã cho ra mắt hai cuốn sách hướng dẫn môn toán của V. F. Kovalev (*Thực hành toán học dành cho thí sinh thi vào đại học. Số học và Đại số*, Kiev, NXB Đại học Kiev, 1970, 388 tr., in 75 000 bản, giá 88 kop.; *Thực hành toán học dành cho thí sinh thi vào đại học. Hình học và Lượng giác*, Kiev, NXB Đại học Kiev, 1971, 316 tr., in 100 000 bản, giá 74 kop.; để ngắn gọn, trong các trích dẫn tiếp theo hai cuốn này được ký hiệu lần lượt là I và II). Theo lời giới thiệu, chúng dành cho thí sinh thi vào đại học và có thể hữu ích cho học viên, giảng viên các lớp ôn thi cũng như học sinh cuối cấp trung học. Đọc qua những cuốn sách này cho thấy chúng được viết ở trình độ khoa học – sư phạm cực kỳ thấp, và vì vậy chỉ có thể gây hại cho việc chuẩn bị kiến thức toán học của học sinh.

Nhiều vấn đề lý thuyết then chốt của chương trình toán phổ thông bị tác giả trình bày vụng về, thiếu chính xác hoặc thậm chí sai lầm thô bạo, và một số lượng đáng kể các bài tập mẫu bị giải sai. Danh sách chi tiết các nhận xét và giải thích về thiếu sót của hai cuốn sách này có thể chiếm cả một số tạp chí, vì vậy ở đây chúng tôi chỉ dẫn ra một vài ví dụ.

Các định nghĩa về những khái niệm cơ bản của toán học sơ cấp được đưa ra trong sách không phải lúc nào cũng chính xác, còn các giải thích kèm theo thì mơ hồ và đôi khi sai. Chẳng hạn, vấn đề về căn bậc hai số học bị làm cho hoàn toàn rối rắm.

Liệu có thể hiểu chính xác nghĩa của câu sau đây không: «… $$\sqrt{a^2}$$ nhận hai giá trị: $$a$$ và $$-a$$. Nhưng số dương trong hai số đó chỉ có một, và nó bằng $$\sqrt{a^2}$$» (I, tr. 45)? Không có gì đáng ngạc nhiên khi với cách hiểu dấu căn bậc hai như thế, tác giả đã mắc vô số lỗi khi giải bài tập: chứng minh rằng $$\sqrt{7 - \sqrt{24}} = \sqrt{6} - 1$$ (I, tr. 170), rồi sau đó lại thông báo rằng

$$\sqrt{7 - 4\sqrt{3}} = \pm(2 - \sqrt{3})$$

(I, tr. 347); tuyên bố $$y = 1$$ là nghiệm của phương trình $$\sqrt{y} = -1$$ (I, tr. 311); khi tính giá trị một số hàm lượng giác qua hàm khác lại dùng công thức kiểu $$\cos \alpha = \sqrt{1 - \sin^2 \alpha}$$ (II, tr. 149, 152, 164) v.v.

Trong hai cuốn sách chỉ chú trọng tới các phép biến đổi hình thức thuần túy mà không có bất kỳ sự phân tích nào về các phép toán đã thực hiện. Chính vì thế khi giải phương trình và hệ phương trình thường thu được các kết quả sai: mất nghiệm, không loại nghiệm ngoại lai v.v. (I, tr. 134–135, 202–203; II, tr. 214, 222–227, 312 v.v.). Các «công thức» giải một số dạng phương trình do tác giả đưa ra do thiếu sự phân tích cần thiết nên hoàn toàn vô nghĩa.

Để minh họa, xin chép lại «lời giải» của phương trình $$\lvert ax + b \rvert = c$$: «Theo định nghĩa giá trị tuyệt đối

$$\lvert ax + b \rvert = \begin{cases} ax + b, & \text{nếu } ax + b > 0, \\ -(ax + b), & \text{nếu } ax + b < 0. \end{cases}$$

Do đó phương trình… quy về hai phương trình không chứa dấu giá trị tuyệt đối: $$ax + b = c; \quad -(ax + b) = c$$. Phương trình thứ nhất cho $$x = \frac{c - b}{a}$$, còn phương trình thứ hai cho $$x = \frac{-c - b}{a}$$. Thử lại trực tiếp ta thấy cả hai nghiệm đều thỏa mãn phương trình ban đầu» (I, tr. 85–86).

Việc giải bất phương trình cũng được trình bày hình thức hệt như vậy. Còn trong những trường hợp tác giả cố đưa ra lời khuyên thì sự rối rắm chỉ càng tăng lên.

Chẳng hạn, đây là lời khuyên đối với việc giải bất phương trình

$$\frac{(x + 3)(x - 2)}{x + 3} > 0.$$

«Khi giải các bất phương trình tương tự, người ta rất hay mắc lỗi rút gọn tử số và mẫu số cho thừa số chung, ở đây là $$x + 3$$. Việc rút gọn đó là bất hợp pháp, vì thừa số có thể nhận cả giá trị dương lẫn giá trị âm. Bất phương trình đã cho tương đương với hai hệ bất phương trình

$$\begin{cases} (x + 3)(x - 2) \ge 0, \\ x + 3 > 0 \end{cases} \qquad \text{và} \qquad \begin{cases} (x + 3)(x - 2) \le 0, \\ x + 3 < 0, \end{cases}$$

giải ra ta tìm được $$x \ge 2$$, $$-3 < x \le 2$$» (I, tr. 245–246). Nhân tiện xin lưu ý rằng đáp số thứ hai là sai.

Phần bất phương trình lượng giác (II, tr. 228–244) không chịu nổi bất kỳ sự phê bình nào, trong nhiều bài toán người ta thu được những đáp số vô nghĩa.

Phần trình bày lý thuyết hình học chỉ là một bản sưu tập giản đơn các phát biểu định nghĩa và định lý lấy từ sách giáo khoa phổ thông. Ý nghĩa của một «bản tóm tắt sách giáo khoa» như vậy không rõ ràng, huống hồ ở nhiều chỗ cách trình bày của tác giả còn kém xa yêu cầu.

Một số bài toán hình học được giải sai hoặc không đầy đủ (II, tr. 27, 53, 83, 93 v.v.).

Hai cuốn sách còn chứa cả một loạt vấn đề đã bị loại khỏi chương trình phổ thông từ lâu và không yêu cầu trong các kỳ thi tuyển sinh (sơ đồ Horner, định lý Bézout, khai căn số phức, công thức căn lồng, lý thuyết chi tiết về hàm lượng giác ngược). Tiếc rằng tác giả không muốn tuyển chọn tài liệu cẩn thận, hơn nữa chính những vấn đề này cũng không phải lúc nào được trình bày tốt nhất.

Chẳng hạn, từ lâu người ta đã đúng đắn từ bỏ việc xét các «hàm» $$y = \operatorname{Arcsin} x$$ v.v., nhưng không hiểu sao tác giả lại khơi lại cách tiếp cận lỗi thời này; các phép chứng minh công thức liên hệ giữa các hàm lượng giác ngược và cách giải các phương trình đơn giản nhất chứa các hàm đó thường sai do thiếu các điều kiện ràng buộc cần thiết (II, tr. 244–257).

Hai cuốn sách đầy rẫy những cách diễn đạt sai ngữ pháp cũng như những câu văn hoàn toàn khó hiểu: «… đồ thị là một hypebol có đỉnh tại điểm…» (I, tr. 208); «… hàm số… tại các điểm này không tồn tại, hay nói chính xác hơn, nhận giá trị lớn vô cùng» (I, tr. 227); «nếu môđun của biểu thức $$2x + 8$$ lớn hơn 7, thì bản thân biểu thức đó phải lớn hơn 7 và nhỏ hơn $$-7$$» (I, tr. 242); «ta biểu diễn $$\cos 2x$$ qua cung một nửa» (II, tr. 215) v.v.

Những điều đã nêu chứng tỏ một cách rõ ràng rằng hai cuốn sách đang xét không phải là cẩm nang cho những ai muốn ôn tập chương trình toán phổ thông, mà đúng hơn là những tuyển tập sai lầm, đôi khi thô bạo đến mức ngay cả trong bài thi của thí sinh ngày nay cũng hiếm gặp.

## Không phải sách giáo khoa cũng chẳng phải sách bài tập {#bai-16}

*S. V. Ashcheulov, V. A. Baryshev · Điểm sách, Thư mục · Trang 54–55*

Năm 1970, chi nhánh Leningrad của Hội «Tri thức» (Znanie) đã xuất bản cuốn sách của Ia. I. Marianovsky *«Tri thức — cho tuổi trẻ. Hỗ trợ thí sinh thi vào đại học. Vật lý»* với số lượng in 215 500 bản. Nền tảng của cuốn sách là «một phiên bản hơi rút gọn các bài giảng của tác giả đã giảng nhiều năm tại giảng đường Trung tâm hỗ trợ thí sinh thi vào các trường đại học» (từ đây về sau các trích dẫn nguyên văn từ cuốn sách được đặt trong ngoặc kép).

«Phần trình bày dành cho bạn đọc đã có trình độ học vấn trung học.»

Tuy nhiên, bạn đọc ơi, đừng vội bắt tay vào nghiên cứu kỹ lưỡng cuốn sách. Đang chờ đợi bạn không ít khó khăn đâu! Hãy thử sức mình trước đã.

«Trọng lượng là lực mà vật bị Trái Đất hút. Không nên nghĩ rằng trọng lượng của vật chỉ bằng lực hấp dẫn của Trái Đất tác dụng lên vật đó» (tr. 36). Câu hỏi kiểm tra cho bạn đọc: cần phải nghĩ và không nên nghĩ gì về trọng lượng?… Nếu bạn đọc đã hiểu ra điều này thì bạn không cần thêm bình luận của chúng tôi nữa. Cứ mạnh dạn tự đi tiếp. Ngược lại, đừng nản lòng nếu thử thách đầu tiên quá sức. Trong phòng thi cũng đôi khi phải bốc lại phiếu khác. Ta thử thêm lần nữa nhé.

«Quá trình đẳng nhiệt là quá trình diễn ra ở nhiệt độ không đổi.» Nhớ chưa? Đi tiếp nhé: «Khi giãn nở đẳng nhiệt, khí sẽ lạnh đi… Về mặt này các quá trình đẳng nhiệt khác hẳn với các quá trình đoạn nhiệt… Chẳng hạn, khi giãn nở đoạn nhiệt, khí lạnh đi…» (tr. 124–125).

Thế đấy, khí trong quá trình đẳng nhiệt lại bị lạnh đi. Xin hỏi: tính đẳng nhiệt của quá trình đó ở đâu và «sự khác hẳn» với đoạn nhiệt nằm ở chỗ nào? Có vẻ đối với nhiều người câu trả lời chẳng hiển nhiên chút nào.

Nếu bạn đọc vẫn chưa hiểu được những câu đố trên thì nghĩa là bạn chưa đủ trình độ đọc cuốn sách này. Cần tìm thứ gì đơn giản hơn. Trong trường hợp đó, tác giả độ lượng «giới thiệu bạn đọc tham khảo cuốn sách giáo khoa vật lý sơ cấp do viện sĩ G. S. Landsberg chủ biên gồm ba tập» (tr. 2).

Tuy nhiên chúng ta đừng vội mừng rằng mọi người không vượt qua được bài kiểm tra sẽ nghe lời khuyên của chúng ta. Có thể khuyên gì cho những người cứng đầu như vậy?

Trước hết họ cần vứt bỏ những quan niệm lỗi thời và sai lệch đã ăn sâu trong đầu về các hiện tượng, định nghĩa và định luật vật lý. Hãy tự phán xét xem.

Trước đây người ta cho rằng khi độ cao tăng lên thì thế năng của vật tăng. Còn theo Marianovsky thì điều đó chỉ đúng «thoạt nhìn» và chỉ cho «những độ cao rất nhỏ so với bán kính Trái Đất» (tr. 77–78).

Điều gì sẽ xảy ra với một vật chịu tác dụng theo phương ngang của hai lực không bằng nhau? Chuyển động có gia tốc ư? Sai rồi! «Chẳng hạn, một cái hòm nằm trên sàn. Ta tác dụng lên nó một lực, nhưng cái hòm đứng yên. Lực của ta nhỏ hơn lực ma sát nghỉ» (tr. 23). (Xin giải thích hộ: ý tác giả muốn nói là giá trị cực đại của lực ma sát nghỉ.)

Thông thường phải làm gì nếu khi tính điện trở của một đoạn mạch mà «đáp số thu được giá trị âm»?

«Trong trường hợp này cần đổi chiều dòng điện sang ngược lại rồi giải lại bài toán» (tr. 175).

Những người hoài nghi sẽ bảo rằng chiều dòng điện không ảnh hưởng đến dấu của điện trở, rằng dòng điện có thể đã được tìm ra hoặc đã cho trước và chỉ có thể đổi chiều bằng cách đảo cực tất cả các nguồn điện trong mạch. Ôi, những kẻ hoài nghi này! Bạn đọc hãy tránh xa họ ra! Sự hoài nghi của họ bắt nguồn từ sự thiếu hiểu biết và cố che giấu điều đó. Hãy thử hỏi một người như thế: giá trị nhỏ nhất của một vectơ (không phải độ lớn, mà là bản thân vectơ) bằng bao nhiêu? Cá rằng kẻ hoài nghi sẽ nói không biết, rằng chẳng có giá trị nào như thế cả. Còn bạn đọc của chúng tôi thì biết (nếu đã đọc đến tr. 17). Nhưng thôi đừng nói về những kẻ hoài nghi nữa. Cứ để họ học đi. Rồi theo thời gian họ sẽ hiểu được ngay cả những khái niệm «quan trọng nhất» như «năng lượng của trường tại một điểm» (tr. 148), hay «trọng lượng của lực đẩy của điện trường tĩnh» (bài 82), mà chúng ta hoàn toàn phải biết ơn cuốn sách này vì đã khai sinh ra chúng.

Đã nói đến bài tập thì ta xem thêm vài bài nữa. Chẳng hạn bài 48. Một vật quay trên sợi dây (không phải thanh cứng!) trong mặt phẳng thẳng đứng với vận tốc dài không đổi. Và vì tính không đổi của vận tốc mâu thuẫn với định luật bảo toàn năng lượng (lại cái định luật phiền phức này! Cứ vướng chân hoài!), tác giả xử lý như sau: lặng lẽ hủy bỏ định luật khi đặt đề bài, rồi lại làm nó sống dậy trong lời giải.

Những sự kiện kỳ diệu không kém cũng đi kèm với người đi xe máy thực hiện trò «vòng lượn tử thần» kinh điển. «Cần phải hiểu rằng», tác giả viết, nếu «một vật trượt từ độ cao» bằng chiều cao của vòng lượn «thì ở điểm cao nhất của vòng… nó sẽ rơi xuống». Nhưng có lẽ cũng «cần phải hiểu rằng» một vật như thế sẽ không bao giờ lên tới được điểm cao nhất của vòng lượn.

Nhưng thôi nói về vật lý vậy đủ rồi. Bạn đọc có thể hình dung sai về cuốn sách này như một cuốn sách quá chuyên biệt và phiến diện. Xin đính chính ngay. Thức ăn cho trí óc còn được dành cả cho các nhà toán học (tr. 7, 25, 127, 129, 139 v.v.) và các nhà logic học. Cũng cần lưu ý rằng về mặt tiếng Nga thì mọi thứ cũng chẳng ổn lắm: «… Trạng thái đứng yên tương đối đối với hệ» (tr. 3). «Vật rắn (nếu nó không phải dạng hạt rời)» (tr. 121). «Công của lực là thước đo năng lượng tích lũy trong quá trình đó» (tr. 77).

Còn một thủ pháp phong cách của tác giả hẳn sẽ thú vị với cả thi sĩ lẫn nhà vật lý. Đó là cách dùng dấu ngoặc đơn: «Lực hút (hấp dẫn)» (tr. 55). «Lực hấp dẫn (lực hút)» (tr. 61).

Cuối cùng bạn đọc hãy tự kiểm tra sự vững chắc của những quan điểm vật lý mới của mình. Cho hai điện tích cùng dấu bằng nhau. Phải đặt điện tích thứ ba cùng dấu ở đâu để nó nằm cân bằng? Rõ ràng là ở chính giữa đoạn thẳng nối hai điện tích đã cho. Thế thì nếu lập luận của tác giả trong tình huống này (bài 81): «Vị trí tìm được là duy nhất mà tại đó điện tích cân bằng. Do đó trạng thái cân bằng của điện tích là bền» — mà có vẻ thuyết phục đối với bạn, thì tác giả đã đạt mục đích rồi đấy. Còn chúng tôi chỉ biết chúc đạo quân khổng lồ gồm 215 500 người hạnh phúc sở hữu cuốn sách này, những ai hay tiếp thu thiếu phê phán và lại thiếu khiếu hài hước: mong trời đừng xui khiến bạn gặp phải vị giám khảo chưa kịp đọc cuốn sách này và vẫn giữ quan điểm truyền thống (vẫn còn những người như thế đấy!). Cuộc trò chuyện với ông ta có thể dẫn đến kết quả bi đát. Đừng quên rằng «cuốn sách này không phải là sách giáo khoa và không phải là sách bài tập» (tr. 2). Và đây là trích dẫn duy nhất trong số các trích dẫn trên không cần bình luận gì thêm.

## Ngôn ngữ học và toán học gặp nhau tại kỳ thi Olympic {#bai-17}

*V. V. Raskin · Thông tin · Trang 56–58*

Chủ nhật ngày 13 tháng 12 năm 1970, với buổi chữa bài vòng II, trao bằng khen và phát những giải thưởng sách dày cộp, Kỳ thi Olympic Ngôn ngữ học và Toán học truyền thống lần thứ VII đã kết thúc. Từ năm 1965, Bộ môn Ngôn ngữ học cấu trúc và ứng dụng thuộc khoa Ngữ văn Đại học Quốc gia Moskva (MGU) tổ chức thường niên các kỳ thi Olympic ngôn ngữ học và toán học. Đây không phải là kỳ thi về hai «môn học» tách biệt nêu trong tên gọi, mà về một «môn học» thống nhất, rất mới và thú vị — ngôn ngữ học cấu trúc và ứng dụng.

Ngôn ngữ học cấu trúc và ứng dụng là một hướng nghiên cứu trong ngành ngôn ngữ học cổ xưa và đáng kính, hình thành trong những năm gần đây nhằm đưa vào khoa học này những phát biểu chính xác, những mô tả chính xác và những phương pháp nghiên cứu chính xác về ngôn ngữ, đồng thời gắn bó chặt chẽ với việc ứng dụng tri thức ngôn ngữ học vào thực tiễn: trong dịch máy, tìm kiếm thông tin và các vấn đề hiện đại tối quan trọng khác liên quan đến xử lý thông tin tự động và «giao tiếp» giữa con người với máy tính điện tử. Như vậy, ngôn ngữ học cấu trúc và ứng dụng là khoa học nằm kề bên toán học, điều khiển học, tin học (các bạn đã nghe nói về môn khoa học mới này chưa?), tâm lý học và các khoa học khác.

Thành công lớn tại các kỳ thi này luôn thuộc về học sinh các trường chuyên toán và những học sinh có năng khiếu toán học rõ rệt. Đáng tiếc là không phải lúc nào họ cũng tự hào được về trình độ ngoại ngữ (thậm chí có người viết trong bài giải của bài toán duy nhất kiểm tra ngoại ngữ «trường phổ thông» là: «i knows Inglish veri vel») hay vốn hiểu biết tổng quát rộng rãi. Tuy vậy những thành công ấy không hề ngẫu nhiên.

Chuyện là ở trường phổ thông không có môn học riêng là ngôn ngữ học. Vì vậy các bài toán của kỳ thi Olympic ngôn ngữ học và toán học mang tính chất hoàn toàn đặc thù: chúng không thể dựa vào một khối kiến thức đã học sẵn nào, không thể kiểm tra xem học sinh thuộc bài hay «biết rồi nhưng quên». Khác với các bài toán ở kỳ thi Olympic toán, vật lý, hóa học, hay thậm chí văn học và các môn học phổ thông khác, các bài toán ngôn ngữ học tự chứa toàn bộ những gì cần thiết để giải, và được giải bằng cách phân tích, hệ thống hóa cẩn thận dữ liệu, lập luận logic rành mạch, thường có sử dụng một số thủ pháp toán học nhất định và dĩ nhiên có sự tham gia của cảm giác ngôn ngữ và trực giác ngôn ngữ của người giải. Không cần bất kỳ kiến thức chuẩn bị trước nào!

Và hóa ra một ràng buộc chặt chẽ như vậy đối với hình thức bài toán ngôn ngữ học (do đặc điểm chương trình phổ thông quy định) lại đem lại lợi thế rất lớn: khi sắp xếp và hệ thống hóa dữ liệu, suy luận logic, phát hiện và ghi nhận những quy luật xác định, tự «phát minh» ra phương pháp giải, học sinh vô tình mô phỏng — tuy còn sơ lược và ước lệ trên tư liệu chọn lọc — đúng công việc thực thụ của một nhà ngôn ngữ học cấu trúc.

Bởi vì một trong những bài toán lớn nhất của khoa học hiện đại là dạy cho máy tính điện tử xử lý thông tin được ghi bằng ngôn ngữ tự nhiên; chỉ khi đó máy tính mới có thể giải quyết những nhiệm vụ cấp thiết như dịch tự động từ ngôn ngữ này sang ngôn ngữ khác, lưu trữ trong bộ nhớ những khối lượng thông tin khổng lồ và truy xuất nhanh chóng dữ kiện cần thiết (tìm kiếm thông tin), cùng nhiều vấn đề khác. Mà dạy máy hiểu ngôn ngữ con người không hề dễ. Máy chỉ hiểu thứ ngôn ngữ lập trình hoàn toàn chính xác và hình thức hóa tuyệt đối của nó. Vì thế nhà ngôn ngữ học phải phát hiện và ghi lại dưới dạng hình thức hóa dễ hiểu đối với máy tất cả các tính chất và quy luật của ngôn ngữ con người cần thiết để máy hiểu. Khi làm việc đó, nhà ngôn ngữ học giải một bài toán ngôn ngữ học khổng lồ, khó hơn gấp bội và không có ai sắp xếp sẵn dữ liệu gợi ý phương pháp giải như trong bài toán Olympic.

Hầu như tất cả các bài toán Olympic ngôn ngữ học và toán học ở mức độ này hay khác đều mang tính «toán học». Chẳng hạn một bài tưởng như thuần túy ngôn ngữ là dịch từ ngôn ngữ này sang ngôn ngữ khác (xem bài toán I). Thật ra tại các kỳ thi này bạn được yêu cầu dịch từ một ngôn ngữ xa lạ, hoặc sang một ngôn ngữ xa lạ, thậm chí từ một ngôn ngữ xa lạ sang một ngôn ngữ xa lạ khác (!). Tuy vậy việc đó hoàn toàn làm được: các bài toán được thiết kế sao cho phân tích logic đầy đủ dữ liệu sẽ bảo đảm khả năng thực hiện phép dịch khác thường đó. Không phải vô cớ mà «những người thích kẻ bảng» — cách ban tổ chức gọi các thí sinh giỏi sắp xếp dữ liệu thành bảng — luôn thành công trong dạng bài này và các dạng khác.

Các dạng bài khác còn «toán học» hơn nữa (xem bài II, III). Chúng sử dụng các thủ pháp toán học như tổ hợp, logic…, nhưng nguyên tắc chung vẫn không đổi: bài toán không đòi hỏi kiến thức trước — tất cả phải suy ra từ đề bài, người giải phải tự suy luận được «ngay tại chỗ».

Những kỳ thi Olympic độc đáo ấy đã trở thành chuyện quen thuộc tại Đại học Moskva. Đã có khoảng 2000 học sinh trung học tham gia. Nhiều thí sinh đoạt giải nay đang học tại Bộ môn Ngôn ngữ học cấu trúc và ứng dụng và tự soạn đề thi Olympic. Mời các bạn thử sức năng lực của mình, nhất là năng lực toán học, trên một lĩnh vực mới đầy thú vị. Ngày 21 tháng 11 năm 1971 sẽ diễn ra vòng I của Kỳ thi Olympic Ngôn ngữ học và Toán học truyền thống lần thứ VIII. Ban tổ chức mời tất cả những ai muốn tham dự có mặt lúc 10 giờ sáng tại tòa nhà mới các khoa nhân văn MGU (đồi Lenin).

Và bây giờ xin mời các bạn giải một vài bài toán ngôn ngữ – toán học mà các thí sinh Olympic đã giải thành công.

### Các bài toán Olympic ngôn ngữ học và toán học

**I.** Cho các câu tiếng Đan Mạch kèm bản dịch tiếng Nga:

1. *Vores hus har et stort loft.* — Ngôi nhà của chúng tôi có một gác mái lớn.
2. *Vores stad har tre store biografer.* — Thành phố của chúng tôi có ba rạp chiếu phim lớn.
3. *Loftferne, der er i vores hus, er store.* — Những gác mái ở trong ngôi nhà của chúng tôi thì lớn.
4. *Vores stad har en stor biograf.* — Thành phố của chúng tôi có một rạp chiếu phim lớn.
5. *Loftet af vores hus er stort.* — Gác mái của ngôi nhà của chúng tôi thì lớn.

*Yêu cầu 1.* Hãy dịch các câu sau sang tiếng Đan Mạch:
1. Những rạp chiếu phim ở trong thành phố của chúng tôi thì lớn.
2. Trong ngôi nhà của chúng tôi có ba gác mái lớn.
3. Rạp chiếu phim của thành phố của chúng tôi thì lớn.

*Yêu cầu 2.* Phân tích cấu tạo từ *loftferne* và ghi rõ nghĩa của từng phần.

**II.** Về một ghi chép tiếng Nga:

*vnuchk… zanimał… et… chas…* (cháu gái/cháu trai… đang học/đang chiếm… này… giờ/đồng hồ…)

biết rằng nó thu được từ một câu tiếng Nga đúng ngữ pháp gồm bốn từ bằng cách cắt bỏ một số chữ cái cuối (không quá 3 chữ cái ở mỗi từ), trong đó chỉ cắt phần đuôi biến cách và ở một số từ có thể không cắt.

*Yêu cầu.* Xác định xem ghi chép đó có thể thu được từ bao nhiêu câu khác nhau.

**III.** Cho một đoạn trong bảng cửu chương tiếng Nhật (phiên âm Nga):

- futatsu × yottsu = yattsu
- itsutsu × itsutsu = nijuugo
- yattsu × kokonotsu = shichijuuni
- itsutsu × yattsu = yonjuu
- mittsu × mittsu = juuhachi *(lưu ý trong bản gốc in là мицу × мицу = дзюхати, thực chất trong tiếng Nhật là 3×6 hoặc lỗi in từ nguyên bản tiếng Nga)*
- kokonotsu × mittsu = nijuushichi
- kokonotsu × muttsu = ?
- kokonotsu × ? = hachijuuichi
- yottsu × ? = sanjuu
- futatsu × nanatsu = ?

*Yêu cầu.* Điền vào các chỗ có dấu «?».

## Kỳ thi Olympic do máy tính điện tử tổ chức {#bai-18}

*Iu. I. Sorkin, N. B. Skundina · Thông tin · Trang 58–61*

Từ tháng Giêng đến tháng Tư năm nay, lần đầu tiên Viện Kinh tế – Thống kê Moskva (MESI) đã tổ chức kỳ thi Olympic toán học dành cho học sinh các lớp cuối cấp có sự tham gia của máy tính điện tử. Kỳ thi diễn ra trong hai vòng. Vòng hai được tiến hành với sự hỗ trợ của máy tính «Minsk-22», chỉ những học sinh vượt qua vòng một mới được tham dự.

Vòng một được tổ chức theo hình thức gửi bài qua thư. Tất cả học sinh Moskva và các huyện lân cận tỉnh Moskva đều có thể tham gia. Thời gian giải năm bài toán của vòng một là một tháng (đến hết ngày 15 tháng Hai).

### Các bài toán vòng một

**1.** Một hình lập phương cạnh $$a$$ bị cắt phẳng qua các góc sao cho phần còn lại của mỗi mặt là một đa giác đều. Tìm thể tích khối đa diện thu được.

**2.** Phương trình $$b^2 x^2 + (b^2 + c^2 - a^2) x + c^2 = 0$$, trong đó $$a, b, c$$ là độ dài ba cạnh của một tam giác, có nghiệm thực hay không?

**3.** Tổng của một số số tự nhiên liên tiếp bằng $$1000$$. Tìm tất cả các dãy số đó.

**4.** Chứng minh rằng với mọi tam giác tù ta có bất đẳng thức $$\cos^2 A + \cos^2 B + \cos^2 C > 1$$.

**5.** Xác định góc của một tam giác mà tại đó trung tuyến, phân giác và đường cao chia góc thành bốn phần bằng nhau.

### Lời giải các bài toán vòng một

**1.** Rõ ràng mỗi một trong tám phần bị cắt ở góc hình lập phương là một hình chóp tam giác đều có các góc giữa các cạnh bên đều là góc vuông (hình 1).

![Hình 30: Hình chóp tam giác đều EABC bị cắt ở đỉnh hình lập phương](/public/kvant/1971-10/figures/scan-0059.jpg)

Nếu ký hiệu cạnh đáy của hình chóp là $$b$$, thì $$AD = \frac{b\sqrt{3}}{2}$$, $$OD = \frac{b\sqrt{3}}{6}$$, $$CD = \frac{b}{2}$$, và theo định lý Pitago chiều cao hình chóp là $$EO = \frac{b\sqrt{6}}{6}$$. Diện tích đáy bằng $$\frac{b^2 \sqrt{3}}{4}$$. Do đó thể tích mỗi hình chóp như vậy bằng $$\frac{b^3 \sqrt{2}}{24}$$, và thể tích khối thu được sau khi cắt tám hình chóp từ hình lập phương là

$$a^3 - \frac{b^3 \sqrt{2}}{3}. \quad (1)$$

Vì theo đề bài phần còn lại của mỗi mặt lập phương phải là đa giác đều nên có hai lời giải: chúng có thể là hình bát giác đều hoặc hình vuông (hình 2a, 2b).

![Hình 31: Khối đa diện khi các mặt còn lại là hình bát giác đều](/public/kvant/1971-10/figures/scan-0059.jpg)

![Hình 32: Khối đa diện khi các mặt còn lại là hình vuông](/public/kvant/1971-10/figures/scan-0059.jpg)

Trong trường hợp đầu $$b = a(\sqrt{2} - 1)$$, từ (1) sau khi biến đổi ta nhận được

$$V = \frac{7a^3 (\sqrt{2} - 1)}{3}.$$

Trong trường hợp thứ hai $$b = \frac{a\sqrt{2}}{2}$$, từ (1) ta tìm được

$$V = \frac{5a^3}{6}.$$

Lưu ý rằng chỉ có 20% học sinh tìm ra cả hai lời giải. Những em còn lại chỉ tìm được một lời giải, và không có sự thiên vị rõ rệt cho đa diện nào — mỗi trường hợp nhận được số lượt gần bằng nhau.

**2.** Ta chứng minh biệt thức $$D$$ của phương trình bậc hai đã cho là âm. Thật vậy,

$$D = (b^2 + c^2 - a^2)^2 - 4b^2 c^2 = (b^2 + c^2 - a^2 - 2bc)(b^2 + c^2 - a^2 + 2bc) = [(b - c)^2 - a^2][(b + c)^2 - a^2].$$

Vì $$a, b, c$$ là độ dài ba cạnh tam giác nên $$\lvert b - c \rvert < a$$ và $$b + c > a$$, tức là tương ứng $$(b - c)^2 - a^2 < 0$$ và $$(b + c)^2 - a^2 > 0$$, do đó $$D < 0$$.

**3.** Giả sử dãy số cần tìm có dạng $$k + 1, k + 2, \dots, n - 1, n$$. Khi đó tổng của nó có thể biểu diễn dưới dạng hiệu tổng các đoạn đầu của dãy số tự nhiên từ 1 đến $$n$$ và từ 1 đến $$k$$, tức là

$$\frac{(n + 1)n}{2} - \frac{(k + 1)k}{2} = 1000 \quad \text{hay} \quad n^2 + n - k^2 - k = 2000.$$

Phân tích vế trái thành nhân tử và vế phải thành thừa số nguyên tố:

$$(n + k + 1)(n - k) = 2^4 \cdot 5^3.$$

Nhận thấy hai thừa số $$n + k + 1$$ và $$n - k$$ không thể cùng chẵn vì tổng của chúng $$2n + 1$$ là số lẻ. Hơn nữa thừa số thứ nhất lớn hơn thừa số thứ hai. Ta đi đến tuyển bốn hệ:

$$\begin{cases} n + k + 1 = 2000, \\ n - k = 1, \end{cases} \qquad \begin{cases} n + k + 1 = 400, \\ n - k = 5, \end{cases}$$

$$\begin{cases} n + k + 1 = 80, \\ n - k = 25, \end{cases} \qquad \begin{cases} n + k + 1 = 125, \\ n - k = 16. \end{cases}$$

Hệ thứ nhất cho «dãy» tầm thường chỉ gồm một số 1000. Các hệ còn lại dẫn đến các dãy:

- $$198, 199, 200, 201, 202;$$
- $$28, 29, \dots, 51, 52;$$
- $$54, 55, \dots, 69, 70.$$

**4.** Để cụ thể, giả sử góc tù là $$C$$. Khi đó $$0 < B < \frac{\pi}{2} - A$$, nên

$$\cos B > \cos\left(\frac{\pi}{2} - A\right) = \sin A > 0,$$

do đó $$\cos^2 B > \sin^2 A$$. Khi đó $$\cos^2 A + \cos^2 B > \cos^2 A + \sin^2 A = 1$$, và hiển nhiên suy ra

$$\cos^2 A + \cos^2 B + \cos^2 C > 1,$$

điều phải chứng minh.

**5.** Phần lớn thí sinh giải bài này bằng cách xét đường tròn phụ (xem «Kvant» № 1, 1971). Tuy nhiên bài toán có một lời giải ngắn gọn hơn (của Galina Averbukh, lớp 10B trường số 200, và Aleksei Vodovozov, lớp 10A trường số 569).

![Hình 33: Tam giác ABC có trung tuyến BD, phân giác BE và đường cao BF chia góc B thành bốn phần bằng nhau](/public/kvant/1971-10/figures/scan-0060.jpg)

Giả sử trong tam giác $$ABC$$ (hình 3), trung tuyến $$BD$$, phân giác $$BE$$ và đường cao $$BF$$ chia góc $$B$$ thành bốn phần bằng nhau, mỗi phần là $$\alpha$$. Khi đó

$$AF = h \operatorname{tg} 3\alpha; \qquad DF = h \operatorname{tg} 2\alpha; \qquad FC = h \operatorname{tg} \alpha.$$

Tiếp theo, $$AD = AF - DF = h(\operatorname{tg} 3\alpha - \operatorname{tg} 2\alpha)$$, $$DC = DF + FC = h(\operatorname{tg} 2\alpha + \operatorname{tg} \alpha)$$, nhưng theo giả thiết $$AD = DC$$ nên

$$\operatorname{tg} 3\alpha - \operatorname{tg} 2\alpha = \operatorname{tg} 2\alpha + \operatorname{tg} \alpha \quad \text{hay} \quad 2 \operatorname{tg} 2\alpha = \operatorname{tg} 3\alpha - \operatorname{tg} \alpha,$$

$$\frac{2 \sin 2\alpha}{\cos 2\alpha} = \frac{\sin 2\alpha}{\cos 3\alpha \cos \alpha}.$$

Vì $$\sin 2\alpha \ne 0$$ nên $$2 \cos 3\alpha \cos \alpha = \cos 2\alpha$$ hay $$\cos 2\alpha + \cos 4\alpha = \cos 2\alpha$$, tức là $$\cos 4\alpha = 0$$. Từ đó suy ra góc $$B$$ là góc vuông.

### Vòng hai

Bốn mươi tám học sinh vượt qua vòng một đã tập trung vào ngày 25 tháng Tư tại MESI để tiếp tục «cuộc thi tài».

Trong vòng hai, một trong những «thành viên» của ban tổ chức là máy tính điện tử «Minsk-22». Phần việc chính thuộc về «thành viên» này. Vào bộ nhớ máy tính người ta đã nạp vài nghìn bài toán. Mỗi bài toán có mã đặc biệt chỉ rõ phân môn toán học và độ khó (tất cả bài toán được chia thành bốn bậc khó). Chương trình được viết sao cho máy tính chọn ngẫu nhiên để lập thành các đề (mỗi đề 5 bài) thuộc các phân môn khác nhau nhưng có tổng độ khó bằng nhau.

Máy tính in riêng một đề cho mỗi thí sinh.

Hết thời gian làm bài (bốn tiết, mỗi tiết 45 phút), các bài làm được giao cho máy tính chấm (tất cả các bài đều có đáp số bằng số). Máy so sánh đáp số của thí sinh với đáp số của mình và công bố người chiến thắng là những em giải đúng cả 5 bài. Máy làm xong toàn bộ công việc này ngay trong lúc thí sinh đang đi tham quan viện.

Sáu học sinh lớp 10 các trường phổ thông Moskva đã được trao bằng khen của MESI và quà lưu niệm: *Elena Savina, Viktor Zak, Sergei Mapenov, Mark Rigel, Aleksandr Rozin, Leonid Terekhov*.

Việc dùng máy tính tổ chức kỳ thi Olympic toán là giai đoạn kết thúc cho công tác chuẩn bị tổ chức thi tuyển sinh đại học môn toán và vật lý bằng máy tính điện tử. Công trình lớn này do hiệu trưởng MESI GS M. A. Korolev, GS I. G. Venetsky và tiến sĩ khoa học kỹ thuật A. G. Morozov chỉ đạo.

### Một số bài toán vòng hai

**1.** Ngoại tiếp một hình lập phương bằng một hình trụ sao cho đường chéo hình lập phương là trục của hình trụ. Tìm diện tích xung quanh của hình trụ nếu diện tích thiết diện chéo của hình lập phương bằng $$18 - 6\sqrt{2}$$.

**2.** Giải phương trình $$\lg^2 3 + \lg^2 2 = \lg^2 3x + \lg^2 2x$$.

**3.** Một mặt cắt chia một hình chóp tam giác thành hai khối đa diện. Tìm tỉ số thể tích của hai khối đó nếu các cạnh bên bị mặt cắt chia theo tỉ số $$1 : 2; \; 1 : 2; \; 1 : 3$$ kể từ đỉnh.

**4.** Tìm nghiệm hữu tỉ của phương trình $$\frac{2}{\sqrt{x}} + x\sqrt{x} = 3$$.

**5.** Giải phương trình $$5^{3x} + 9 \cdot 5^x + 27(5^{-3x} + 5^{-x}) = 64$$.

**6.** Đáy của hình chóp $$SABCD$$ là hình thoi có các đường chéo $$AC = a, BD = b$$. Cạnh bên $$SA$$ vuông góc với mặt phẳng đáy và bằng $$q$$. Qua điểm $$A$$ và trung điểm $$K$$ của cạnh $$SC$$ kẻ một mặt phẳng song song với đường chéo đáy $$BD$$. Xác định diện tích thiết diện.

**7.** Tìm nghiệm nhỏ nhất của phương trình $$\sqrt[4]{97 - x} + \sqrt[4]{x - 15} = 4$$.

**8.** Giải bất phương trình $$x^{\log_2 x - 4} < 32$$.

**9.** Một hình nón và một hình trụ có chung đáy, còn đỉnh hình nón nằm tại tâm đáy kia của hình trụ. Tính sin góc giữa trục hình nón và đường sinh của nó, biết rằng tỉ số diện tích toàn phần của hình trụ và diện tích toàn phần của hình nón bằng $$\frac{7}{4}$$.

**10.** Tìm nghiệm nhỏ nhất của phương trình $$\sqrt[3]{x^2 + 14x + 24} - \sqrt[3]{x^2 - 5x + 14} = \sqrt[3]{x + 2}$$.

## Đáp số, hướng dẫn, lời giải {#bai-19}

*Nhiều tác giả · Đáp số, hướng dẫn, lời giải · Trang 62*

### Cho bài viết «Hệ phương trình đại số»

**1.** $$(3, 1, -2); \; (-5, -3, 0)$$.
**2.** $$(2, -\frac{1}{2}, 4); \; (-2, \frac{1}{2}, -4); \; (\frac{\sqrt{2}}{2}, \sqrt{2}, 2\sqrt{2}); \; (-\frac{\sqrt{2}}{2}, -\sqrt{2}, -2\sqrt{2})$$.
**3.** $$(1, 0, -\frac{1}{2}); \; (-1, 0, \frac{1}{2}); \; (\frac{i}{\sqrt{3}}, -\frac{2i}{\sqrt{3}}, \frac{i}{2\sqrt{3}}); \; (-\frac{i}{\sqrt{3}}, \frac{2i}{\sqrt{3}}, -\frac{i}{2\sqrt{3}})$$.
**4.** $$(0, 0, 0); \; (1, 2, 5); \; (-1, 2, -5); \; (-1, -2, 5)$$.
**5.** $$(0, 0, 0); \; (-\frac{1}{2}, -1, 2)$$.
**6.** $$(0, 0, 0); \; (-1, 2, 3)$$.
**7.** $$(0, 0, 0); \; (-\sqrt[3]{\frac{1}{2}}, -2\sqrt[3]{\frac{1}{2}}, \sqrt[3]{\frac{1}{2}}); \; (\sqrt[3]{\frac{32}{35}}, \frac{7}{4}\sqrt[3]{\frac{32}{35}}, -\frac{5}{4}\sqrt[3]{\frac{32}{35}})$$.

### Cho bài viết «Ghi chép cờ vua – toán học» (xem «Kvant» № 9)

**1.** Hãy đánh số tất cả các ô của bàn cờ $$3 \times 3$$ (trừ ô trung tâm mà quân mã không thể đi tới) theo thứ tự quân mã đi qua (hình 1a) và xét sơ đồ hỗ trợ hình 1b.

![Hình 34: Đánh số các ô trên bàn cờ 3×3 theo thứ tự bước nhảy của quân mã và sơ đồ liên kết](/public/kvant/1971-10/figures/scan-0062.jpg)

**2.** Xét một dải rộng 2 ô chạy dọc theo mép bàn cờ. Hãy kiểm chứng rằng quân mã có thể đi qua mọi ô của dải này mỗi ô đúng một lần (có thể bắt đầu từ ô bất kỳ của dải). Chia toàn bộ bàn cờ thành những dải như vậy và bắt đầu đường đi từ ô trung tâm.

**3.** $$m^2 n^2 - 9mn + 12m + 12n - 16$$. Khi $$m = n = 8$$ ta nhận được $$3696$$.

**4.** Ký hiệu số ô cần tìm là $$N(n)$$. Dễ kiểm tra trực tiếp rằng $$N(0) = 1, N(1) = 8, N(2) = 33$$. Khi $$n = 3$$, quân mã có thể đi tới tất cả các ô trắng của hình bát giác có bốn ô trắng trên mỗi cạnh vẽ trên hình 2 (ô xuất phát ở tâm). Hãy chứng minh bằng phương pháp quy nạp toán học rằng với mọi $$n \ge 3$$, các ô cần tìm lấp kín không hở toàn bộ các ô cùng màu của hình bát giác tương ứng. Đếm số ô này ta được: $$N(n) = 17n^2 + 4n + 1$$ với $$n \ge 3$$.

![Hình 35: Hình bát giác gồm các ô cờ mà quân mã đi tới sau 3 bước](/public/kvant/1971-10/figures/scan-0062.jpg)

**5.** Hai số $$m$$ và $$n$$ phải nguyên tố cùng nhau và ít nhất một trong hai số phải là số lẻ.

### Cho mục «Kvant dành cho học sinh nhỏ tuổi» («Kvant» № 9, 1971, bìa 3)

**1.** Không thể. Tuy chiếc cân đang thăng bằng nhưng các quả cân có khối lượng bằng nhau đặt lên hai đĩa cân vẫn sẽ tạo ra các mômen lực khác nhau đối với trục đòn cân.

**2.** Buổi tối trời tối nên đồng tử mắt người giãn rộng. Nhưng thủy tinh thể của mắt không phải là một thấu kính lý tưởng. Các ảnh tạo bởi những vùng khác nhau của thủy tinh thể bị lệch nhau do quang sai. Phần thủy tinh thể «hoạt động» càng lớn thì ảnh càng bị nhòe.

**3.** Nhúng đầu nhọn bóng đèn vào bình nước rồi bẻ vỡ nó, dùng thước đo thể tích nước tràn vào. Sau đó đổ đầy nước vào bóng đèn để đo thể tích toàn bộ bóng đèn. Dùng định luật $$p_1 V_1 = p_2 V_2$$, ta dễ dàng tìm được áp suất trong bóng đèn.

**4.** Úp ngược bình xuống mặt hồ, dùng thước đo thể tích không khí còn lại. Sau đó làm tương tự như bài 3.

**5.** Do sự phản xạ ánh sáng nhiều lần trên bề mặt biên giữa các tinh thể băng nhỏ.

## Trên những con tem — các lò phản ứng hạt nhân {#bai-20}

*A. V. Altykix · Góc nhà sưu tập · Trang 63*

Việc sử dụng năng lượng nguyên tử vì mục đích hòa bình gắn liền mật thiết với việc chế tạo các lò phản ứng hạt nhân. Lò phản ứng là trái tim của mọi nhà máy điện nguyên tử hay động cơ nguyên tử. Bên trong nó diễn ra phản ứng dây chuyền phân hạch hạt nhân có điều khiển và giải phóng năng lượng nguyên tử. Hiện nay người ta đã xây dựng rất nhiều loại lò phản ứng hạt nhân khác nhau.

![Hình 36: Ảnh các con tem bưu chính in hình lò phản ứng hạt nhân của Liên Xô, CHDC Đức, Tiệp Khắc, Romania, Nam Tư, Pháp và Canada](/public/kvant/1971-10/figures/scan-0063.jpg)

Lò phản ứng hạt nhân đầu tiên vì mục đích hòa bình được xây dựng tại Liên Xô ở nhà máy điện nguyên tử Obninsk, đi vào hoạt động năm 1954. Nhân sự kiện này, tháng Giêng năm 1956 Liên Xô đã phát hành bộ tem gồm ba con tem. Trên một trong số đó in hình phần trên của lò phản ứng (xem ảnh).

Các lò phản ứng hạt nhân vì mục đích hòa bình đã được xây dựng ở nhiều quốc gia trên thế giới. Trong ảnh có các con tem in hình những lò phản ứng hạt nhân đầu tiên của CHDC Đức, Tiệp Khắc và Romania được xây dựng với sự giúp đỡ của Liên Xô, cùng con tem in hình lò phản ứng đầu tiên của Nam Tư xây tại Belgrade.

Biểu trưng cho việc sử dụng năng lượng nguyên tử vì mục đích hòa bình còn có các con tem của Canada và Pháp in hình lò phản ứng hạt nhân trong ảnh.

## Như thế nào? Tại sao? {#bai-21}

*V. N. Lange, A. P. Rymkevich · Như thế nào? Tại sao? · Trang 64*

**1.** Làm thế nào để dùng một sợi dây mảnh dài, đồng hồ bấm giây và quả cân nặng $$100\text{ g}$$ để xác định thể tích của một căn phòng?

**2.** Làm thế nào để xác định thể tích của một căn phòng nếu có một cuộn dây đồng, chiếc cân kèm bộ quả cân, ắc quy, vôn kế và ampe kế?

**3.** Tại ngã tư đường phố ở một số thành phố có lắp đặt thiết bị điện tử tự động tính toán và hiển thị lên bảng đèn tốc độ mà người lái ô tô cần duy trì để đi tới đèn giao thông tiếp theo đúng lúc đèn xanh. Thông thường chỉ số trên bảng thay đổi theo trình tự: đầu tiên là $$45\text{ km/giờ}$$, sau đó $$50\text{ km/giờ}$$ và cuối cùng là $$60\text{ km/giờ}$$. Sau đó bảng đèn thường tắt vì tốc độ trên $$60\text{ km/giờ}$$ chỉ được phép trên rất ít tuyến đường.

Làm thế nào chỉ bằng việc quan sát chỉ số trên bảng đèn cùng một chiếc đồng hồ mà có thể xác định được khoảng cách tới đèn giao thông tiếp theo?

*Tổng biên tập: Viện sĩ I. K. Kikoin. Phó tổng biên tập thứ nhất: Viện sĩ A. N. Kolmogorov. Hội đồng biên tập: L. A. Artsimovich, M. I. Bashmakov, V. G. Boltiansky, I. N. Bronshtein, N. B. Vasiliev, I. F. Ginzburg, V. G. Zubov, P. L. Kapitsa, V. A. Kirillin, V. A. Leshkovtsev (phó tổng biên tập), A. I. Markushevich, M. D. Millionshchikov, N. A. Patrikeeva, N. Kh. Rozov, A. P. Savin, I. Sh. Slobodetsky, M. L. Smoliansky (phó tổng biên tập), Ia. A. Smorodinsky, V. A. Fabrikant.*

## «Kvant» dành cho học sinh nhỏ tuổi {#bai-22}

*A. P. Savin · «Kvant» dành cho học sinh nhỏ tuổi · Bìa 3–4*

**1.** Cho số $$123456789101112\dots9899100$$. Hãy gạch bỏ đi $$150$$ chữ số sao cho số còn lại là lớn nhất có thể.

**2.** Trên tường treo thẳng đứng một chiếc gương. Mép dưới của gương ở độ cao $$1\text{ m}$$ so với sàn nhà. Cần phải đứng cách tường một khoảng bằng bao nhiêu để nhìn thấy đôi giày của mình trong gương? Coi rằng mắt người ở độ cao $$1{,}5\text{ m}$$ so với sàn nhà.

![Hình 37: Minh họa bài 2 — Chiếc gương treo tường mép dưới cao 1 m, mắt người cao 1,5 m](/public/kvant/1971-10/figures/scan-0064_a.jpg)

**3.** Có $$77$$ chiếc điện thoại. Liệu có thể nối từng cặp chúng với nhau sao cho mỗi chiếc đều được nối đúng với $$13$$ chiếc khác hay không?

![Hình 38: Minh họa bài 3 — Chàng trai giữa 77 chiếc điện thoại nối cặp](/public/kvant/1971-10/figures/scan-0064_a.jpg)

**4.** Chứng minh rằng tích của bốn số nguyên liên tiếp cộng thêm $$1$$ luôn là một số chính phương.

*Thông tin xuất bản (Bìa 3):* Trưởng ban biên tập L. V. Chernova. Họa sĩ trưởng A. I. Klimanov. Biên tập mỹ thuật O. N. Iakovleva. Sửa bản in A. L. Ipatova. Nhà xuất bản «Nauka», Ban biên tập chính sách báo vật lý – toán học, Moskva, V-71, đại lộ Leninsky, 15. Điện thoại 234-08-11. Nộp sắp chữ 23/VI 1971. Ký in 20/VIII 1971. Khổ giấy $$70 \times 100^{1/16}$$. Số trang in vật lý 4. Số trang in quy đổi 5,2. Số trang in tác giả 5,69. Số lượng in 266 690 bản. Mã T-14324. Giá 30 kop. Đơn hàng 1251. Tổ hợp in Chekhov thuộc Ủy ban Báo chí thuộc Hội đồng Bộ trưởng Liên Xô, thành phố Chekhov, tỉnh Moskva.

*Bìa 4:* Giá 30 kop. Chỉ số 70465. Biểu trưng Nhà xuất bản «Nauka» và logo tạp chí «Kvant 10».
