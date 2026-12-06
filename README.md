# Phân tích rủi ro tín dụng — Credit Risk Analysis & Credit Risk Prediction

> Phân tích danh mục, xây dựng mô hình dự đoán default và hệ thống hỗ trợ phân luồng hồ sơ vay.
> 🌐 **Demo**: [NovaBank Credit Risk](https://credit-risk-prediction-pi.vercel.app/en/apply)
> 🛠️ **Tech Stack**: Python · SQL Server · Scikit-learn · LightGBM · Optuna · SHAP · Power BI · FastAPI · Next.js · PostgreSQL

Dự án kết nối **phân tích dữ liệu, mô hình học máy và ứng dụng chấm điểm tín dụng**: khám phá dữ liệu hồ sơ vay, thiết kế đặc trưng, so sánh mô hình, phân tích sai số và chuyển kết quả thành điểm tín dụng nội bộ cùng các quy tắc phân luồng. Notebook lưu quá trình thực nghiệm; ứng dụng web sử dụng pipeline đã xuất để chấm điểm từng hồ sơ.

---

## 1. Bối Cảnh Nghiệp Vụ & Mục Tiêu Dự Án

### 1.1 Bài toán nghiệp vụ

Thẩm định tín dụng cần cân bằng giữa **phát hiện khách hàng có nguy cơ default** và **hạn chế loại nhầm khách hàng có khả năng trả nợ**. Ba khó khăn cần giải quyết là thời gian xử lý thủ công, tính thiếu nhất quán giữa người thẩm định và sự hạn chế của các quy tắc đạt/trượt cố định.

Mục tiêu dự án là xây dựng một quy trình hỗ trợ quyết định có thể dự đoán rủi ro, phân luồng hồ sơ và cung cấp thông tin giải thích để người thẩm định xem xét.

### 1.2 Giải pháp & Giá trị hướng tới

| Đối tượng | Giá trị hướng tới |
|---|---|
| **Quản trị rủi ro** | Nhận diện các phân khúc có tỷ lệ default cao và hỗ trợ xây dựng chính sách. |
| **Vận hành tín dụng** | Hỗ trợ phân luồng `APPROVE / REVIEW / REJECT`, kèm cảnh báo theo hồ sơ. |
| **Quản lý** | Theo dõi đặc điểm danh mục qua báo cáo Power BI. |
| **Phát triển sản phẩm** | Khai thác khác biệt giữa các nhóm khách hàng và mục đích vay. |

Kết quả phân tích và kiểm thử trong README mô tả bộ dữ liệu của dự án; lợi ích về thời gian xử lý, doanh thu và tổn thất tín dụng chưa được đo lường bằng một thử nghiệm vận hành thực tế.

---

## 2. Tổng Quan Dữ Liệu & Thống Kê Cơ Bản

### 2.1 Mô tả bộ dữ liệu

Theo mô tả đi kèm, bộ dữ liệu ghi nhận danh mục cho vay cá nhân của một tổ chức tài chính hoạt động đa quốc gia, bao phủ ba thị trường chính là **Hoa Kỳ, Vương quốc Anh và Canada**. Các khoản vay phục vụ tiêu dùng cá nhân, y tế, giáo dục, cải thiện nhà ở, hợp nhất nợ và đầu tư kinh doanh, phản ánh nhiều mục đích trong danh mục cho vay bán lẻ.

| Hạng mục | Thông tin |
|---|---|
| Quy mô | **32.581 hồ sơ, 29 cột** trong [CSV dữ liệu](raw_data/Credit%20Risk%20Dataset.xlsx%20-%20Credit%20Risk%20Data.csv). |
| Đơn vị quan sát | Mỗi dòng là một hồ sơ; `client_ID` không trùng trong file hiện tại. |
| Biến mục tiêu | `loan_status`: `0 = Non-default`, `1 = Default`, theo [từ điển dữ liệu](raw_data/Credit%20Risk%20Dataset.xlsx%20-%20Data%20Dictionary.csv). CSV có **29 cột tổng cộng, đã bao gồm biến mục tiêu**; các cột còn lại gồm định danh và đặc trưng hồ sơ. |
| Phạm vi quốc gia trong dữ liệu | Các mã `USA`, `UK`, `Canada` được nêu trong mô tả/phân loại dữ liệu. |
| Mục đích vay | `PERSONAL`, `MEDICAL`, `EDUCATION`, `HOMEIMPROVEMENT`, `DEBTCONSOLIDATION`, `VENTURE`. |
| Phân bố nhãn | Non-default: **25.473 (78,18%)**; default: **7.108 (21,82%)**. |

**Lưu ý về nguồn gốc:** repository chưa kèm trích dẫn nguồn phát hành hoặc hồ sơ thu thập để xác nhận độc lập xuất xứ từ tổ chức tài chính và tính đại diện cho ba thị trường. Vì vậy, phạm vi trên được trình bày theo mô tả đi kèm dữ liệu.

### 2.2 Đánh giá chất lượng dữ liệu

Kiểm tra dưới đây mô tả dữ liệu gốc. Giá trị cực đoan cần được xác minh theo định nghĩa biến và nguồn thu thập; không nên tự động xem mọi giá trị lớn là lỗi hoặc xóa chúng chỉ dựa trên biểu đồ.

| Hạng mục | Phát hiện trong dữ liệu | Nhận định |
|---|---|---|
| Thiếu dữ liệu | `person_emp_length`: **895 (2,75%)**; `loan_int_rate`: **3.116 (9,56%)**. Nhóm thiếu tương ứng có tỷ lệ default **31,51%** và **20,67%**. | Tỷ lệ thiếu có thể mang thông tin; cần giữ cờ thiếu và fit cách điền trong pipeline huấn luyện. |
| Tuổi | Giá trị lớn nhất **144 tuổi**, có **3 hồ sơ tuổi 144**; tổng cộng **7 hồ sơ trên 80 tuổi**. | Cần xác minh lỗi nhập liệu/định nghĩa tuổi trước khi loại hoặc giới hạn. |
| Kinh nghiệm làm việc | Giá trị lớn nhất **123 năm**; có **2 hồ sơ trên 60 năm**. | Không hợp lý về mặt nghiệp vụ nếu tính theo số năm làm việc của một cá nhân; cần đối chiếu nguồn. |
| Thu nhập năm | Có **9 hồ sơ trên 1 triệu USD**; lớn nhất **6 triệu USD/năm**. | Có thể là ngoại lệ hợp lệ hoặc sai đơn vị/ghi nhận; cần kiểm tra trước khi xử lý. |
| Tỷ lệ tổng nợ trên thu nhập | `debt_to_income_ratio` lớn hơn **1,0** ở **4 hồ sơ**, giá trị lớn nhất khoảng **1,054**. | Theo cách tính của dự án, tỷ lệ trên 1 có thể phản ánh dư nợ vượt thu nhập năm; cần kiểm tra định nghĩa và cách giới hạn ở bước mô hình. |
| Lãi suất khoản vay | Có **74/29.465** giá trị quan sát lớn hơn **20%**; cao nhất **23,22%**. | Cần đối chiếu sản phẩm, thời điểm và thang đo lãi suất; chưa đủ căn cứ để kết luận đây là lỗi. |
| Trùng lặp | **0 dòng trùng toàn bộ** và **0 `client_ID` trùng**. | Không phát hiện trùng lặp theo hai kiểm tra này. |

Các biến có phân phối lệch phải mạnh: skewness của `person_income` là **32,865349**, `other_debt` **28,461944**, `person_emp_length` **2,614455** và `person_age` **2,581393**. Thu nhập và nợ khác lệch nhiều nhất; các giá trị cao kéo dài đuôi phân phối và nén phần lớn quan sát vào vùng hẹp. Cách xử lý trong mô hình được mô tả ở [mục 4.3](#43-xử-lý-dữ-liệu-và-kỹ-thuật-đặc-trưng).

---

## 3. Phân Tích Khám Phá Dữ Liệu — EDA & Các Phát Hiện Chính

EDA sử dụng [CSV của dự án](raw_data/Credit%20Risk%20Dataset.xlsx%20-%20Credit%20Risk%20Data.csv); `loan_status = 1` biểu thị default theo [từ điển dữ liệu](raw_data/Credit%20Risk%20Dataset.xlsx%20-%20Data%20Dictionary.csv). Nguồn dữ liệu chưa mô tả thời hạn quan sát vỡ nợ, nên các phát hiện dưới đây mang tính mô tả. Xem [kiểm tra dữ liệu](notebooks/data_understanding.ipynb) và [notebook EDA](notebooks/EDA.ipynb).

### 3.1 Phân bố trạng thái khoản vay

![Phân bố số lượng và tỷ lệ hồ sơ theo loan status](./images/ph%C3%A2n%20ph%E1%BB%91i%20loan%20status.png)

**Trạng thái khoản vay.** Trong **32.581 hồ sơ**, có **7.108 hồ sơ vỡ nợ (21,82%)** và **25.473 hồ sơ không vỡ nợ (78,18%)**. Tức là cứ khoảng **4,6 hồ sơ thì có một hồ sơ default**; nhóm non-default lớn gấp **3,58 lần** nhóm default. Đây là tỷ lệ default cao và mất cân bằng đáng chú ý trong chính bộ dữ liệu này: mô hình luôn dự đoán non-default vẫn đạt accuracy **78,18%** nhưng bỏ sót toàn bộ hồ sơ default. Vì vậy cần xem thêm recall, precision và Average Precision. Do nguồn dữ liệu chưa mô tả cửa sổ quan sát và cách lấy mẫu, không nên xem 21,82% là tỷ lệ đại diện cho danh mục tín dụng thực tế.

### 3.2 Phân tích đơn biến

Các biểu đồ dưới đây mô tả từng đặc trưng riêng lẻ. Trong mỗi hàng, hai biểu đồ được đặt cạnh nhau; phần chú thích ngay bên dưới nêu chỉ số chính và cách đọc phân phối.

| | |
| --- | --- |
| ![Histogram và boxplot độ tuổi với trung vị 26 tuổi](./images/ph%C3%A2n%20t%C3%ADch%20%C4%91%E1%BB%99%20tu%E1%BB%95i.png) | ![Histogram và boxplot thu nhập năm với trung vị 55.000 USD](./images/ph%C3%A2n%20t%C3%ADch%20thu%20nh%E1%BA%ADp.png) |
| **Độ tuổi.** Trung vị là **26 tuổi**; 50% hồ sơ nằm trong khoảng **23–30 tuổi**. Histogram tập trung ở nhóm trẻ, còn boxplot giúp nhận diện một số tuổi nằm xa phần lớn mẫu. | **Thu nhập năm.** Trung vị **55.000 USD**; 50% hồ sơ nằm trong khoảng **38.500–79.200 USD**. Đa số hồ sơ tập trung quanh dải thu nhập phổ biến trong mẫu, nhưng một số giá trị rất cao kéo đuôi phân phối sang phải. |
| ![Histogram và boxplot kinh nghiệm làm việc với trung vị 4 năm](./images/ph%C3%A2n%20t%C3%ADch%20kinh%20nghi%E1%BB%87m%20l%C3%A0m%20vi%E1%BB%87c.png) | ![Phân bố hồ sơ theo trạng thái nhà ở](./images/tr%E1%BA%A1ng%20th%C3%A1i%20nh%C3%A0%20%E1%BB%9F.png) |
| **Kinh nghiệm làm việc.** Trung vị **4 năm**; 50% giá trị quan sát nằm trong khoảng **2–7 năm**. Phần lớn hồ sơ có thâm niên tương đối ngắn, bên cạnh một số giá trị lớn cần kiểm tra tính hợp lệ. | **Trạng thái nhà ở.** Nhóm **thuê nhà (50,5%)** và **đang trả góp nhà (41,3%)** chiếm tổng cộng **91,7%**. Nhóm sở hữu nhà là **7,9%**, còn nhóm khác chỉ **0,3%**. |
| ![Phân bố hồ sơ theo loại hình việc làm](./images/lo%E1%BA%A1i%20h%C3%ACnh%20l%C3%A0m%20vi%E1%BB%87c.png) | ![Phân bố kỳ hạn vay 12, 24, 36 và 60 tháng](./images/k%C3%AC%20h%E1%BA%A1n%20kho%E1%BA%A3n%20vay.png) |
| **Loại hình việc làm.** Toàn thời gian chiếm **59,8%**, bán thời gian **20,0%**, tự kinh doanh **15,1%** và thất nghiệp **5,1%**. Mẫu tập trung chủ yếu ở nhóm làm việc toàn thời gian. | **Kỳ hạn vay.** Kỳ hạn **36 tháng (39,7%)** phổ biến nhất, tiếp theo là **60 tháng (30,5%)**, **24 tháng (19,6%)** và **12 tháng (10,3%)**. |

Nhìn chung, hồ sơ tập trung ở nhóm khách hàng trẻ và dải thu nhập phổ biến trong mẫu: **76,19%** khách hàng không quá 30 tuổi; **73,23%** có thu nhập trên **30.000 đến 100.000 USD/năm**; **56,55%** đồng thời thuộc cả hai nhóm. Dải này thể hiện vùng tập trung của dữ liệu, không có nghĩa toàn bộ khách hàng đều có thu nhập thấp. Các biểu đồ cũng có đuôi dài và điểm ngoại lệ, nên những giá trị rất lớn có thể làm phần lớn quan sát bị nén lại khi nhìn trên cùng một thang đo.

### 3.3 Độ lệch phân phối và hình dạng dữ liệu

Các chỉ số skewness và giá trị cực đoan được tổng hợp tại [mục 2.2](#22-đánh-giá-chất-lượng-dữ-liệu). Trên histogram và boxplot, thu nhập và nợ khác có đuôi phải dài nhất; tuổi và thâm niên cũng có một số điểm xa cụm quan sát chính. Vì vậy phần lớn hồ sơ có thể bị nén vào một vùng hẹp khi dùng chung thang đo. Mô hình hiện áp dụng `log1p` cho thu nhập và nợ khác; cách biến đổi được mô tả ở [mục 4.3.3](#433-xử-lý-độ-lệch-bằng-phép-biến-đổi-logarit), còn giới hạn giá trị ở [mục 4.3.1](#431-giới-hạn-dữ-liệu-bất-thường).

### 3.4 Phân tích với biến mục tiêu

Các biểu đồ đối chiếu đặc trưng với `loan_status`. **LTI** là số tiền vay chia cho thu nhập năm. **DTI** trong bộ dữ liệu được tính bằng tổng số tiền vay và nợ khác chia cho thu nhập năm.

| | |
| --- | --- |
| ![Số tiền vay theo trạng thái khoản vay](./images/ph%C3%A2n%20tich%20s%E1%BB%91%20ti%E1%BB%81n%20vay%20v%E1%BB%9Bi%20loan%20sstatus.png) | ![Lãi suất vay theo trạng thái khoản vay](./images/ph%C3%A2n%20t%C3%ADch%20l%C3%A3i%20su%E1%BA%A5t%20vay%20v%E1%BB%9Bi%20loan%20sstatus.png) |
| **Số tiền vay theo trạng thái khoản vay.** Trung vị là **9.600 USD** ở nhóm default và **8.000 USD** ở nhóm non-default. Hai phân phối vẫn chồng lấn đáng kể; nên xem số tiền vay cùng thu nhập và khả năng trả nợ. | **Lãi suất theo trạng thái khoản vay.** Trong các hồ sơ có lãi suất, trung vị là **13,49%** ở nhóm default và **10,59%** ở nhóm non-default. Mức lãi suất cao hơn đi cùng tỷ lệ default cao hơn trong mẫu, nhưng biểu đồ này không chứng minh quan hệ nhân quả. |
| ![Tỷ lệ khoản vay trên thu nhập theo trạng thái khoản vay](./images/ph%C3%A2n%20t%C3%ADch%20t%E1%BB%B7%20l%E1%BB%87%20kh%E1%BB%8Fa%20vay%20tr%C3%AAn%20thu%20nh%E1%BA%ADp.png) | ![Tỷ lệ tổng nợ trên thu nhập theo trạng thái khoản vay](./images/ph%C3%A2n%20t%C3%ADch%20t%E1%BB%95ng%20n%E1%BB%A3%20tr%C3%AAn%20thu%20nh%E1%BA%ADp.png) |
| **LTI theo trạng thái khoản vay.** Trung vị là **23,9%** ở nhóm default và **13,3%** ở nhóm non-default. Phân phối cho thấy nhóm có gánh nặng khoản vay cao tập trung nhiều hơn ở phía default. | **DTI theo trạng thái khoản vay.** Trung vị là **41,8%** ở nhóm default và **31,8%** ở nhóm non-default. Nhóm default có phân phối kéo dài hơn về phía DTI cao. |
| ![Tỷ lệ và số hồ sơ default theo lịch sử vỡ nợ](./images/phan%20t%C3%ADch%20l%E1%BB%8Bch%20x%E1%BB%AD%20v%E1%BB%A1%20n%E1%BB%A3%20trc%20%C4%91%C3%A2y%20v%E1%BB%9Bi%20loanstatus.png) | ![Thu nhập năm theo trạng thái khoản vay](./images/ph%C3%A2n%20t%C3%ADch%20thu%20nh%E1%BA%ADp%20v%E1%BB%9Bi%20loan%20status.png) |
| **Tiền sử vỡ nợ.** Default chiếm **37,81% (2.172/5.745)** ở nhóm từng vỡ nợ và **18,39% (4.936/26.836)** ở nhóm chưa ghi nhận tiền sử; tỷ lệ nhóm có tiền sử cao gấp khoảng **2,06 lần**. | **Thu nhập năm theo trạng thái khoản vay.** Trung vị là **41.498 USD** ở nhóm default và **60.000 USD** ở nhóm non-default. Phân tích theo dải thu nhập bên dưới làm rõ hơn chênh lệch giữa các nhóm. |
| ![Tỷ lệ và số hồ sơ default theo hình thức nhà ở](./images/eda-home-ownership.png) | ![Tỷ lệ và số hồ sơ default theo mục đích vay](./images/eda-loan-intent.png) |
| **Trạng thái nhà ở.** Default rate là **31,57%** ở nhóm thuê nhà (`RENT`), **12,57%** ở nhóm đang trả góp nhà và **7,47%** ở nhóm sở hữu nhà. Nhóm nhà ở khác chỉ có **107 hồ sơ**, nên cần thận trọng khi diễn giải. | **Mục đích vay.** Default rate là **28,59%** với hợp nhất nợ (`DEBTCONSOLIDATION`), **26,70%** với y tế (`MEDICAL`) và **26,10%** với cải thiện nhà ở (`HOMEIMPROVEMENT`); cả ba cao hơn nhóm kinh doanh (`VENTURE`, **14,81%**) trong mẫu. |

Default rate theo loại hình việc làm nằm trong khoảng **21,57–22,67%**, chênh lệch nhỏ hơn so với khác biệt quan sát được giữa các nhóm nhà ở và mục đích vay.

![Tỷ lệ default theo các dải thu nhập, tuổi, LTI và DTI](./images/eda-risk-bands.png)

**Tỷ lệ default theo dải LTI, DTI, thu nhập và tuổi.** Mỗi cột là số hồ sơ default chia cho tổng số hồ sơ trong nhóm. Các dải dùng biên trên bao gồm theo `pd.cut`; ví dụ, dải LTI `0.3–0.4` gồm giá trị **trên 0,30 đến hết 0,40**. Số liệu được tính lại từ CSV theo cùng ranh giới trong notebook.

- **LTI tăng rõ quanh 0,30.** Default rate tăng từ **22,09%** ở dải trên 0,20 đến 0,30 lên **66,49%** ở dải trên 0,30 đến 0,40, gần **3 lần giữa hai dải liền kề**. Gộp toàn bộ hồ sơ, nhóm LTI trên 0,30 có tỷ lệ **68,93%**, so với **15,17%** ở nhóm còn lại.
- **DTI tăng mạnh từ dải 0,40–0,60.** Default rate tăng từ **14,99%** ở dải 0,20–0,40 lên **33,87%** ở dải 0,40–0,60, rồi **71,84%** ở dải 0,60–0,80. Nhóm trên 0,80 đạt **74,32%** nhưng chỉ có **74 hồ sơ**, so với **1.236** ở dải liền trước; cần kiểm chứng thêm trước khi kết luận rủi ro đã bão hòa.
- **Thu nhập cao hơn thường đi cùng default rate thấp hơn.** Tỷ lệ giảm từ **45,53%** ở nhóm đến 30.000 USD/năm xuống **9,23%** ở nhóm trên 100.000 đến 200.000 USD/năm. Nhóm trên 200.000 USD/năm tăng nhẹ lên **12,08%** và có **447 hồ sơ**.
- **Tuổi có xu hướng giảm rồi tăng trở lại.** Tỷ lệ là **23,85%** ở nhóm 18–23 tuổi và thấp nhất **20,01%** ở nhóm 37–40 tuổi. Nhóm 51–60 tuổi ghi nhận **25,69%** với **218 hồ sơ**; nhóm từ 61 tuổi là **24,29%** với **70 hồ sơ**. Cỡ mẫu nhỏ ở hai nhóm lớn tuổi hạn chế độ chắc chắn của xu hướng.

**Kết luận và nhóm cần thẩm định thận trọng.** Trong mẫu này, default tập trung nhiều hơn ở các hồ sơ có **số tiền vay và lãi suất cao**, **thu nhập thấp**, **LTI trên 0,30**, **DTI từ khoảng 0,40 trở lên**, hoặc **đã có tiền sử vỡ nợ**. Cần chú ý thêm nhóm thuê nhà (`RENT`) và các mục đích vay `MEDICAL`, `DEBTCONSOLIDATION`, `HOMEIMPROVEMENT`, vì các nhóm này có tỷ lệ default tương đối cao trong biểu đồ. Đây là mối liên hệ quan sát được, không chứng minh nguyên nhân; nên dùng để ưu tiên rà soát hồ sơ và kiểm định mô hình/chính sách trên dữ liệu đại diện, không tự động từ chối chỉ dựa trên một biểu đồ hay một đặc trưng.

---

## 4. Quy Trình Tiền Xử Lý Dữ Liệu

Quy trình thực nghiệm nằm trong [model.ipynb](notebooks/model.ipynb); các transformer dùng chung được định nghĩa tại [notebooks/preprocessors.py](notebooks/preprocessors.py). Tách train/test trước khi fit bước điền thiếu hoặc học category giúp tránh để thông tin từ tập test lọt vào quá trình huấn luyện.

### 4.1 Nguyên tắc tiền xử lý

Thứ tự tổng quát là **tách dữ liệu → tạo đặc trưng và áp dụng các quy tắc cố định → fit imputer/categorical transformer trên train → transform validation/test**. Các bước học tham số từ dữ liệu được fit riêng trong từng fold train khi cross-validation; tập test chỉ dùng để đánh giá sau khi chọn cấu hình.

### 4.2 Chia tập dữ liệu

Dữ liệu được chia ngẫu nhiên thành train/test theo tỷ lệ **80/20**, dùng `stratify=loan_status` để giữ gần như nguyên tỷ lệ default/non-default ở cả hai tập.

```text
32.581 hồ sơ — stratified split theo loan_status, random_state=42
├── Train: 26.064 hồ sơ (80%)
│   ├── Non-default: 20.378
│   └── Default:      5.686
└── Test: 6.517 hồ sơ (20%)
    ├── Non-default: 5.095
    └── Default:     1.422
```

Tập test không được dùng để fit mô hình hay imputer. Tuy vậy, EDA của dự án đã xem toàn bộ dữ liệu và một số band điểm được khảo sát trên test; vì vậy test hiện tại chưa phải một tập hoàn toàn chưa từng được quan sát trong suốt quá trình phân tích.

### 4.3 Xử lý dữ liệu và kỹ thuật đặc trưng

#### 4.3.1 Giới hạn dữ liệu bất thường

Các ngưỡng giới hạn được áp dụng mà không xóa hồ sơ:

| Đặc trưng | Giới hạn trong notebook |
|---|---:|
| `person_age` | Tối đa **80 tuổi** |
| `person_emp_length` | Tối đa **60 năm** |
| `debt_to_income_ratio` | Tối đa **1,0** |

Đây là clipping theo ngưỡng cố định, không phải bằng chứng các giá trị ban đầu đều sai. Cần tiếp tục đối chiếu các bản ghi cực đoan với nguồn dữ liệu; đồng thời việc clipping trong notebook chưa được đồng bộ hoàn toàn với hàm tạo đặc trưng chạy ở backend.

#### 4.3.2 Kỹ thuật đặc trưng

| Đặc trưng | Cách tạo | Ý nghĩa |
|---|---|---|
| `emp_length_missing` | 1 nếu `person_emp_length` bị thiếu, ngược lại 0 | Giữ lại tín hiệu trường thâm niên ban đầu bị thiếu. |
| `loan_int_rate_missing` | 1 nếu `loan_int_rate` bị thiếu, ngược lại 0 | Giữ lại tín hiệu trường lãi suất ban đầu bị thiếu. |
| `has_prior_default` | 1 nếu `cb_person_default_on_file = Y`, ngược lại 0 | Mã hóa tiền sử vỡ nợ thành biến nhị phân. |
| `high_loan_burden_flag` | 1 nếu LTI **>0,30** hoặc DTI **>0,40**, ngược lại 0 | Đánh dấu hồ sơ có gánh nặng khoản vay cao theo ngưỡng đặc trưng của mô hình. |
| `loan_to_income_ratio` | `loan_amnt / person_income` | Đo khoản vay so với thu nhập năm. |
| `debt_to_income_ratio` | `(other_debt + loan_amnt) / person_income` | Đo tổng dư nợ so với thu nhập năm theo định nghĩa của dự án. |


#### 4.3.3 Xử lý độ lệch bằng phép biến đổi logarit

`person_income` và `other_debt` lệch phải mạnh. Dự án dùng phép biến đổi logarit tự nhiên **`ln(1 + x)`**, được cài đặt bằng `log1p(x)`. Phép biến đổi thu hẹp thang đo, trong đó các giá trị lớn bị nén mạnh hơn; nó giúp giảm ảnh hưởng của đuôi phải nhưng không đảm bảo dữ liệu sau biến đổi có phân phối chuẩn.

![Phân phối của person_income_log và other_debt_log sau biến đổi log1p](./images/person-income-other-debt-log.png)

*Sau biến đổi, phân phối của `person_income_log` và `other_debt_log` tập trung hơn trên thang đo. Biểu đồ minh họa hình dạng phân phối, không thay thế việc kiểm tra ngoại lệ hoặc xác minh nguồn dữ liệu.*

#### 4.3.4 Xử lý dữ liệu bị thiếu (missing value)

Do các biến tài chính và nhân khẩu học lệch phải, dự án dùng **median (trung vị)** thay vì mean để hạn chế tác động của giá trị cực đoan. `person_emp_length` được điền bằng trung vị theo `employment_type`; `loan_int_rate` được điền bằng trung vị theo `loan_intent`. Nếu nhóm không có trung vị phù hợp, transformer dùng trung vị chung đã học từ tập fit. Cờ missing được tạo **trước khi điền** để giữ trạng thái ban đầu.

`GroupMedianImputer` chỉ học các trung vị từ tập train (và được fit lại trong từng fold train khi cross-validation). Một số nhóm việc làm trong output có cùng trung vị thâm niên 4 năm; dự án chưa có ablation chứng minh điền theo nhóm tốt hơn trung vị chung.

---

## 5. Huấn Luyện Mô Hình & Chấm Điểm Tín Dụng

Quy trình huấn luyện được lưu trong [model.ipynb](notebooks/model.ipynb); pipeline xuất cho backend và thông tin đặc trưng được mô tả ở mục 5.5.

### 5.1 Định nghĩa bài toán & Lựa chọn đầu vào

Bài toán là **phân loại nhị phân**, dự đoán nhãn default `loan_status = 1`. Từ dữ liệu SQL, notebook chọn **19 biến đầu vào** gồm 14 biến số và 5 biến phân loại, sau đó tạo tập đặc trưng riêng cho Logistic Regression và LightGBM.

ID, địa lý, giới tính, tình trạng hôn nhân và `loan_grade` không nằm trong tập biến đã chọn. Việc không sử dụng các trường này là mô tả cấu hình hiện tại, chưa phải bằng chứng rằng từng trường đều vô ích hoặc gây leakage. Với `loan_grade` và lãi suất `loan_int_rate`, cần phân biệt thông tin có sẵn tại thời điểm chấm điểm với thông tin hình thành sau một quyết định tín dụng; mô hình hiện vẫn dùng lãi suất nếu được cung cấp.

### 5.2 Mô hình cơ sở & Xử lý mất cân bằng

| Mô hình | Tiền xử lý / Cấu hình chính | Vai trò |
|---|---|---|
| **Logistic Regression** | Group imputation → `RobustScaler` cho biến số; One-hot cho category (`drop='first'`, `handle_unknown='ignore'`); cờ nhị phân đi thẳng vào mô hình | Baseline tuyến tính; `class_weight='balanced'`, `C=1`, solver `saga`, tối đa 1.000 vòng lặp. |
| **LightGBM baseline** | Group imputation → categorical casting → 100 cây boosting | Đánh giá khả năng học phi tuyến và tương tác đặc trưng. |
| **LightGBM tuned** | Cùng cách biểu diễn của baseline, tối ưu tham số và số vòng boosting | Cấu hình được chọn để xuất artifact. |

Để giảm ảnh hưởng của mất cân bằng nhãn, LightGBM dùng `scale_pos_weight` để tăng trọng số của lớp dương trong hàm mục tiêu khi huấn luyện. Cấu hình được tính theo `scale_pos_weight = w`, với:

```math
w = \frac{N_{\text{negative}}}{N_{\text{positive}}}
```

- `N_negative`: số hồ sơ thuộc lớp đa số `loan_status = 0` (Non-default).
- `N_positive`: số hồ sơ thuộc lớp thiểu số `loan_status = 1` (Default).
- `w`: hệ số tăng trọng số cho các hồ sơ Default so với trọng số cơ sở.

Điều này khiến lỗi trên lớp Default đóng góp nhiều hơn vào quá trình tối ưu so với khi hai lớp có trọng số bằng nhau. Trọng số được tính từ tập train và giữ cố định trong các fold của notebook; tập test không được dùng để tính trọng số. Phương pháp này **không tạo thêm hồ sơ và không thay đổi số lượng thực tế của hai lớp**. Nó có thể giúp mô hình chú ý hơn đến Default, nhưng không đảm bảo giảm mọi loại lỗi: recall có thể tăng trong khi precision thay đổi. Vì vậy cần đánh giá bằng Average Precision, precision/recall và chọn ngưỡng theo mục tiêu nghiệp vụ; xác suất cũng cần được kiểm tra hiệu chỉnh riêng.


### 5.3 Tối ưu LightGBM với Optuna & Early Stopping

Optuna sử dụng **TPE sampler**, seed 42, **50 trials**. Mỗi trial được đánh giá bằng trung bình **Average Precision (AP)** qua **5 Stratified folds**, shuffle với seed 42; số vòng boosting khi tìm tham số là 500. Bộ imputer và caster được fit trong từng fold.

| Tham số | Không gian tìm kiếm | Giá trị được chọn, làm tròn |
|---|---|---:|
| `max_depth` | 3–6 | 6 |
| `num_leaves` | 5–60 | 22 |
| `learning_rate` | 0,01–0,04, thang log | 0,034454 |
| `min_child_samples` | 120–400 | 163 |
| `min_split_gain` | 0,05–1,0 | 0,204817 |
| `reg_alpha` / `reg_lambda` | 0,001–10 / 0,005–20, thang log | 0,004249 / 0,161679 |
| `feature_fraction` | 0,6–0,8 | 0,622638 |
| `bagging_fraction` | 0,6–0,8 | 0,706959 |

Sau tìm tham số, notebook tách 10% train làm validation, đặt tối đa 1.000 vòng boosting và early stopping với patience 100. Log theo dõi AP và binary log loss ghi nhận **best iteration = 816**. Cấu hình được fit lại trên toàn bộ train với 816 vòng rồi mới báo cáo kết quả test. Điểm CV trong bước tìm tham số dùng 500 vòng; không đồng nhất với cấu hình 816 vòng cuối cùng.

### 5.4 Quy đổi điểm & Phân nhóm rủi ro

Sau khi LightGBM dự đoán xác suất vỡ nợ (`PD`), ứng dụng chuyển xác suất này thành **điểm tín dụng nội bộ** để biểu diễn mức rủi ro dễ diễn giải hơn. Công thức PDO (Points to Double the Odds) tuyến tính hóa log-odds:

$$
\text{Odds}=\frac{1-\text{PD}}{\text{PD}},\qquad
\text{Factor}=\frac{\text{PDO}}{\ln 2},\qquad
\text{Offset}=\text{BaseScore}-\text{Factor}\times\ln(\text{BaseOdds})
$$

$$
\text{Score}=\text{Offset}+\text{Factor}\times\ln(\text{Odds})
$$

Trong đó `PD` là xác suất default; `Odds` là tỷ lệ giữa xác suất không default và xác suất default. `PDO` quy định số điểm thay đổi khi odds tốt tăng gấp đôi; `Factor` chuyển thay đổi log-odds thành điểm; `Offset` xác định mốc điểm ứng với `BaseOdds` đã chọn.

Dự án đặt `BaseScore = 600`, `PDO = 20` và `BaseOdds = 1` (tỷ lệ 1:1, tương ứng `PD = 0,5`). Vì `ln(1) = 0`, `Offset = 600`, nên công thức rút gọn là:

$$
\text{Score}=600+\frac{20}{\ln(2)}\times\ln\left(\frac{1-\text{PD}}{\text{PD}}\right)
$$

Ở mốc `PD = 0,5`, điểm trước giới hạn là **600**. Khi odds không default tăng gấp đôi, điểm tăng **20**; PD thấp hơn cho điểm cao hơn và PD cao hơn cho điểm thấp hơn. Trong ứng dụng, PD được giới hạn vào `[10⁻⁶, 1−10⁻⁶]` trước khi tính; điểm sau đó được giới hạn trong **300–850** và chuyển thành số nguyên. Đây là thang điểm nội bộ, **không phải FICO**, và phép quy đổi không tự hiệu chỉnh xác suất mô hình.

| Điểm trước business rules | Nhóm rủi ro | Luồng ban đầu |
|---|---|---|
| **≤616** | High | `REJECT` |
| **617–643** | Medium | `REVIEW` |
| **≥644** | Low | `APPROVE` |

Ngưỡng 616 và 643 được hình thành từ biên phân vị điểm trên test, tương ứng khoảng 30% và 50% thấp nhất theo output đã lưu. Đây là **phân tích khám phá ngưỡng**, chưa phải ngưỡng được tối ưu theo chi phí hay kiểm định trên một tập độc lập khác. Sau bước này, quy tắc ở mục 7.6 có thể đổi luồng và điểm cuối.

### 5.5 Đóng gói pipeline & Suy luận trên ứng dụng

```text
16 trường nhập từ hồ sơ
  → Tạo DataFrame 22 đặc trưng theo metadata
  → GroupMedianImputer → CategoricalCaster → LightGBM
  → Xác suất mô hình → Điểm tín dụng → Luồng ban đầu
  → Business rules → Quyết định và mã giải thích → Lưu lịch sử
```

Notebook xuất `lgbm_pipeline.pkl` và `metadata.json`; backend tải pipeline một lần khi khởi động. Metadata lưu thứ tự đặc trưng, category, cấu hình điểm và phiên bản `lgbm_tuned`. Xem [ml/preprocess.py](App/BE/ml/preprocess.py), [ml/model.py](App/BE/ml/model.py) và [prediction_service.py](App/BE/service/prediction_service.py).

Các phép tạo đặc trưng còn nằm ngoài pipeline đã serialize. Clipping tuổi/thâm niên/DTI trong notebook cũng chưa được thực hiện lại ở hàm tạo đặc trưng backend, nên chưa thể coi toàn bộ tiền xử lý train và suy luận là đồng nhất.

Các mã như `PRIOR_DEFAULT`, `PAST_DELINQUENCIES`, `HIGH_LTI`, `HIGH_DTI`, `RENTER_NO_COLLATERAL` được tạo từ quy tắc và dịch sang Việt/Anh ở frontend. Đây là giải thích điều kiện nghiệp vụ; phân tích SHAP của mô hình được trình bày riêng ở mục 6.4.

---

## 6. Đánh Giá Hiệu Năng & Giải Thích Mô Hình

### 6.1 So sánh ba mô hình

Cả ba pipeline được đánh giá trên cùng **6.517 hồ sơ test**. F1 là chỉ số của **lớp default (1)** tại ngưỡng xác suất **0,5**, trước business rules. AP được tính bằng `average_precision_score`; notebook gọi chỉ số này là PR-AUC, nhưng ở đây ghi rõ **Average Precision**, phân biệt với diện tích PR tính bằng quy tắc hình thang.

| Pipeline | ROC-AUC | Average Precision | F1 lớp default |
|---|---:|---:|---:|
| Logistic Regression | 0,8607 | 0,6931 | 0,6032 |
| LightGBM baseline | 0,9382 | 0,8850 | 0,7843 |
| **LightGBM tuned** | **0,9431** | **0,8916** | **0,7873** |

Bước cải thiện lớn đến từ LR sang LightGBM. Tuning nâng AP thêm **0,0066** so với LightGBM baseline; đây là cải thiện quan sát trong lần chia dữ liệu hiện tại, chưa có khoảng tin cậy để kết luận mức cải thiện ổn định qua nhiều mẫu.

ROC-AUC phản ánh khả năng xếp hạng hai lớp; AP tóm tắt đánh đổi precision–recall của lớp default. F1 cho biết kết quả tại ngưỡng 0,5. Không dùng accuracy đơn lẻ vì chỉ dự đoán tất cả là non-default đã đạt khoảng 78,18% trên toàn bộ dữ liệu.

### 6.2 Confusion Matrix & Phân tích lỗi theo phân khúc

Hai biểu đồ dưới đây cho thấy lỗi phân loại tại ngưỡng 0,5 và khả năng xếp hạng khi thay đổi ngưỡng.

| | |
| --- | --- |
| ![Confusion matrix LightGBM tuned trên tập train và test](./images/LightGBM%20Confusion%20matrix.png) | ![ROC và Precision–Recall của LightGBM tuned trên tập test](./images/model-roc-pr.png) |
| **Confusion matrix.** Ở test: **TN = 4.778**, **FP = 317**, **FN = 293**, **TP = 1.129**. Recall lớp default là **79,40%**, precision **78,08%**; 293 hồ sơ default bị bỏ sót tại ngưỡng này. Hình cũng cho thấy ma trận train, nên có thể đối chiếu với test. | **ROC và Precision–Recall.** ROC-AUC trên test là **0,9431** (xấp xỉ **0,94** trên hình), thể hiện khả năng xếp hạng hai lớp. Average Precision là **0,8916** (xấp xỉ **0,89**); đường PR cho thấy đánh đổi precision–recall qua nhiều ngưỡng và đặc biệt hữu ích khi nhãn default ít hơn. |

Các giá trị trong confusion matrix phụ thuộc ngưỡng 0,5; còn ROC-AUC và AP tổng hợp hành vi qua nhiều ngưỡng. Đây là kết quả phân loại, chưa đồng nghĩa trực tiếp với quyết định duyệt/từ chối sau business rules.

| Phân khúc | FP / Số non-default | FPR | FN / Số default | FNR |
|---|---:|---:|---:|---:|
| `MORTGAGE` | 143 / 2.391 | 5,98% | 150 / 366 | **40,98%** |
| `RENT` | 168 / 2.236 | 7,51% | 140 / 1.012 | 13,83% |
| `OWN` | 4 / 454 | 0,88% | 2 / 40 | 5,00% |
| `EDUCATION` | 57 / 1.068 | 5,34% | 65 / 207 | **31,40%** |
| `PERSONAL` | 61 / 929 | 6,57% | 63 / 214 | **29,44%** |

FPR được tính trong các hồ sơ thực tế non-default; FNR trong các hồ sơ thực tế default của từng nhóm. `MORTGAGE` có mức bỏ sót default đáng chú ý, trong khi FPR thấp hơn `RENT`. Output chưa chứng minh nguyên nhân là thiếu LTV hoặc đủ cơ sở để áp dụng ngoại lệ phê duyệt cho toàn bộ nhóm này.

### 6.3 Giải thích mô hình bằng SHAP

Notebook sử dụng `shap.TreeExplainer` trên mô hình tuned sau bước imputation/categorical casting. Biểu đồ importance xếp hạng đặc trưng theo mean absolute SHAP; beeswarm cho thấy tác động của từng giá trị đặc trưng trên các hồ sơ.

| | |
| --- | --- |
| ![SHAP feature importance của LightGBM tuned](./images/SHAP%20Feature%20Importance.png) | ![SHAP beeswarm của LightGBM tuned trên test](./images/model-shap-beeswarm.png) |
| **SHAP feature importance.** Trục ngang là mean absolute SHAP value, tức mức độ đóng góp trung bình theo độ lớn, không thể hiện chiều tác động. Các đặc trưng nổi bật nhất trong hình là `person_home_ownership` (**0,81**), `loan_int_rate` (**0,77**), `person_income_log` (**0,68**) và `loan_to_income_ratio` (**0,63**). | **SHAP beeswarm.** Mỗi điểm là một hồ sơ; trục ngang cho biết SHAP value trên raw output/log-odds. Điểm bên phải đẩy đầu ra về phía lớp default, bên trái đẩy theo chiều ngược lại. Màu sắc biểu thị giá trị thấp/cao của đặc trưng; các biến phân loại có thể hiện màu xám. |

- Nhà ở, lãi suất, thu nhập log và LTI nằm trong các biến có đóng góp lớn ở biểu đồ hiện tại.
- Thu nhập thấp và LTI cao thường đẩy đầu ra về phía default; chiều tác động thay đổi theo giá trị và tương tác trong mô hình.
- Bảng SHAP theo category cho thấy đóng góp trung bình dương ở `RENT`, âm ở `OWN`; nhóm mục đích `VENTURE` có đóng góp trung bình âm.

SHAP mô tả cách mô hình sử dụng dữ liệu, không chứng minh nguyên nhân gây default và chưa được tích hợp vào API để giải thích từng hồ sơ trực tuyến.

### 6.4 Phạm vi kiểm định & Chất lượng xác suất

| Kiểm tra | Kết quả / Trạng thái hiện tại |
|---|---|
| Train–test gap | Tuned ROC-AUC: **0,9781 / 0,9431**; AP: **0,9438 / 0,8916**. Có chênh lệch hiệu năng, chưa đủ cơ sở khẳng định không overfit. |
| Kiểm định theo thời gian | Notebook hiện chia ngẫu nhiên có phân tầng; chưa có out-of-time test. |
| Calibration | Chưa có calibration curve, Brier score, log loss trên test hoặc bước hiệu chỉnh xác suất được lưu trong quy trình hiện tại. |
| Đối chiếu xác suất theo band | Nhóm Low có xác suất dự đoán trung bình **7,04%**, so với default rate **1,97%**. Đây là dấu hiệu cần đánh giá calibration kỹ hơn. |
| So sánh phương pháp cân bằng | Code hiện dùng class weights; chưa có bảng thực nghiệm SMOTE để kết luận phương pháp nào vượt trội. |

Khả năng xếp hạng tốt không tự chứng minh xác suất đã được hiệu chỉnh. Vì đầu ra còn được dùng để quy đổi điểm, chất lượng xác suất và hiệu quả của quyết định sau business rules cần được đánh giá riêng với cùng định nghĩa nhãn và phạm vi dữ liệu.

### 6.5 Khả năng phân tầng rủi ro: Gini, KS & Decile

Notebook tính **Gini = 2 × ROC-AUC − 1 = 0,8862** từ ROC-AUC **0,9431**. Gini/ROC đo khả năng phân biệt hai lớp; KS đo khoảng cách lớn nhất giữa tỷ lệ tích lũy của default và non-default khi xếp hồ sơ theo rủi ro.

| | |
| --- | --- |
| ![Đường cong ROC và hệ số Gini của LightGBM](./images/GINI.png) | ![Biểu đồ KS của LightGBM theo decile](./images/KS.png) |
| **Gini.** Đường ROC nằm cao hơn đường ngẫu nhiên; trên hình **AUC = 0,9431** và **Gini = 0,8862**. Gini được tính bằng `2 × AUC − 1`, không phải tỷ lệ khách hàng được duyệt. | **KS.** Khoảng cách lớn nhất giữa tỷ lệ tích lũy default và non-default là **73,08 điểm phần trăm**, đạt tại **decile 2**. Giá trị trên hình là KS tính theo các mốc decile, không phải quét toàn bộ ngưỡng xác suất. |

Chia test thành 10 nhóm theo xác suất default, từ rủi ro dự đoán cao nhất (decile 1) đến thấp nhất (decile 10):

| Decile | Số hồ sơ | Số default | Default rate | % default lũy kế |
|---|---:|---:|---:|---:|
| 1 | 652 | 652 | 100,0% | 45,85% |
| 2 | 652 | 445 | 68,3% | 77,14% |
| 3 | 651 | 131 | 20,1% | 86,36% |
| 4 | 652 | 75 | 11,5% | 91,63% |
| 5 | 651 | 54 | 8,3% | 95,43% |
| 6 | 652 | 28 | 4,3% | 97,40% |
| 7 | 652 | 22 | 3,4% | 98,95% |
| 8 | 651 | 6 | 0,9% | 99,37% |
| 9 | 652 | 9 | 1,4% | 100,00% |
| 10 | 652 | 0 | 0,0% | 100,00% |

**Khoảng 20% hồ sơ có rủi ro dự đoán cao nhất chứa 77,14% tổng số default trong test.** Default rate nhìn chung giảm theo mức rủi ro nhưng **không đơn điệu hoàn toàn**: decile 8 là 0,9%, decile 9 là 1,4%. Các kết quả cực trị như 100% hoặc 0% chỉ mô tả mẫu test này.

Phân bố điểm trong từng decile trên tập test:

| Decile | Score min | Score max |
|---:|---:|---:|
| 1 | 312 | 498 |
| 2 | 499 | 593 |
| 3 | 594 | 616 |
| 4 | 617 | 631 |
| 5 | 632 | 643 |
| 6 | 644 | 655 |
| 7 | 656 | 668 |
| 8 | 669 | 687 |
| 9 | 688 | 726 |
| 10 | 727 | 850 |

Điểm nhỏ nhất trong test là **312**, điểm lớn nhất **850**. Khi gộp thành ba nhóm điểm trước business rules, notebook ghi nhận:

| Nhóm theo điểm, trước business rules | Số hồ sơ | Số default | Default rate |
|---|---:|---:|---:|
| High | 1.970 | 1.232 | 62,54% |
| Medium | 1.302 | 126 | 9,68% |
| Low | 3.245 | 64 | 1,97% |

Các bảng decile và nhóm điểm mô tả khả năng phân tầng trên lần chia test hiện tại; chúng chưa chứng minh hiệu quả của chính sách trên một tập dữ liệu tương lai hoặc độc lập với bước chọn ngưỡng.

### 6.6 Tác động của chấm điểm đến tỷ lệ vỡ nợ và phê duyệt

Bộ dữ liệu gốc có **7.108 hồ sơ vỡ nợ (21,82%)** và **25.473 hồ sơ không vỡ nợ (78,18%)**. Để so sánh trên cùng một tập hồ sơ, lấy tỷ lệ vỡ nợ của toàn bộ tập test làm mốc trước phân luồng, tương ứng **1.422 trên 6.517 hồ sơ (21,82%)**.

LightGBM dự đoán xác suất vỡ nợ cho từng hồ sơ. Hệ thống quy đổi xác suất thành điểm tín dụng và dùng các ngưỡng điểm ở mục 5.4 để đề xuất luồng xử lý. Bảng dưới đây đối chiếu từng luồng với nhãn vỡ nợ thực tế trên tập test, trước khi áp dụng quy tắc nghiệp vụ ở mục 7.6.

| Nhóm rủi ro | Luồng đề xuất | Số hồ sơ | Vỡ nợ trong nhóm | Không vỡ nợ trong nhóm |
|---|---|---:|---:|---:|
| Low | `APPROVE` | 3.245 | 64 (**1,97%**) | 3.181 (**98,03%**) |
| Medium | `REVIEW` | 1.302 | 126 (**9,68%**) | 1.176 (**90,32%**) |
| High | `REJECT` | 1.970 | 1.232 (**62,54%**) | 738 (**37,46%**) |

- **Low — Duyệt tự động.** Nhóm này chiếm **49,79%** tập test. Tỷ lệ duyệt nhầm theo nhãn quan sát là **1,97%**, thấp hơn **19,85 điểm phần trăm** so với tỷ lệ vỡ nợ của toàn bộ tập test.
- **Medium — Thẩm định thêm.** **90,32%** hồ sơ trong nhóm không vỡ nợ và **9,68%** vỡ nợ. Luồng này giữ cơ hội phê duyệt thêm cho các hồ sơ đủ điều kiện. Nếu giả định duyệt toàn bộ `REVIEW`, tỷ lệ duyệt tăng lên **69,77%** và tỷ lệ vỡ nợ trong nhóm duyệt tăng lên **4,18%**. Kết quả cuối cùng phụ thuộc vào hồ sơ được duyệt sau thẩm định.
- **High — Từ chối.** Trong số hồ sơ được đề xuất từ chối, **62,54%** thực tế vỡ nợ và **37,46%** thực tế không vỡ nợ. Theo nhãn quan sát, 738 hồ sơ không vỡ nợ này là các ca từ chối nhầm, chiếm **14,48%** tổng số hồ sơ không vỡ nợ trên tập test.

Hai luồng `REVIEW` và `REJECT` nhận **1.358 trên 1.422 hồ sơ thực tế vỡ nợ (95,50%)**. Kết quả mô phỏng cho thấy mô hình có thể tập trung các hồ sơ rủi ro vào hai luồng này, đồng thời giữ luồng thẩm định để cân đối tỷ lệ duyệt với rủi ro của danh mục được chọn.

---

## 7. Khung Chính Sách Tín Dụng & Quy Tắc Phân Luồng

Chính sách được chia theo năm nhóm thông tin. **Các quy tắc đã triển khai** được đối chiếu với [ml/scoring.py](App/BE/ml/scoring.py); **đề xuất nghiệp vụ** là hướng sử dụng kết quả phân tích, chưa phải chức năng tự động của ứng dụng.

### 7.1 Khả năng tài chính & Đòn bẩy

**Đã triển khai:** dùng LTI/DTI để chặn hoặc hạ luồng; cảnh báo thu nhập, khoản vay và nợ khác có giá trị lớn. Điều kiện cụ thể được tập trung tại mục 7.6.

Trong backend, `LTI = loan_amnt / person_income` và `DTI = (other_debt + loan_amnt) / person_income`, với thu nhập năm và mẫu số tối thiểu 1. Đây là tỷ số tổng số dư nợ trên thu nhập năm theo cách tính của dự án, không phải tỷ lệ nghĩa vụ trả nợ hàng tháng. **Đề xuất nghiệp vụ:** bổ sung thông tin dòng tiền trả nợ thực tế khi đánh giá khả năng chi trả.

### 7.2 Lịch sử tín dụng & Thanh toán

**Đã triển khai:** số lần quá hạn có thể chặn hoặc hạ luồng; lịch sử default sinh mã `PRIOR_DEFAULT`. Riêng tiền sử default không phải điều kiện bắt buộc của quy tắc chặn khi quá hạn ≥5 lần.

**Đề xuất nghiệp vụ:** đối soát thông tin quá hạn và lịch sử tín dụng khi chuyên viên thẩm định. Ứng dụng chưa có cơ chế cộng điểm cố định hoặc ưu đãi lãi suất cho một band sử dụng thẻ.

### 7.3 Hình thức nhà ở

**Đã triển khai:** nhà ở là đặc trưng của mô hình và tạo mã giải thích theo nhóm `RENT`/`OWN`.

**Đề xuất nghiệp vụ:** xem xét thêm tài sản và chi phí nhà ở khi thẩm định. Chưa có quy tắc miễn từ chối cho `MORTGAGE`; các mã có từ “collateral” trong code là nhãn gợi ý, không xác nhận tài sản thế chấp thực tế.

### 7.4 Mục đích sử dụng vốn

**Đã triển khai:** mục đích vay là đặc trưng mô hình và sinh mã `RISKY_LOAN_PURPOSE` hoặc `GOOD_LOAN_PURPOSE` theo nhóm đã cấu hình.

**Đề xuất nghiệp vụ:** dùng mục đích vay để định hướng kiểm tra chứng từ. Các mức cộng/trừ lãi suất chưa được triển khai trong logic hiện tại.

### 7.5 Đặc điểm khách hàng

**Đã triển khai:** tuổi, loại việc làm và học vấn có trong tập đặc trưng. Quốc gia và các trường địa lý không nằm trong tập biến mô hình hiện tại.

**Đề xuất nghiệp vụ:** kiểm tra tính phù hợp và hiệu năng theo phân khúc trước khi bổ sung chính sách riêng; ứng dụng chưa có quy tắc giới hạn kỳ hạn theo tuổi hoặc điều chỉnh theo quốc gia.

### 7.6 Ma trận quy tắc đã triển khai

| Tầng | Điều kiện | Hành động |
|---|---|---|
| **Knock-out** | Quá hạn **≥5 lần**, **hoặc** LTI **≥0,80**, **hoặc** DTI **≥0,60** | Trả `REJECT`, risk `high`; điểm cuối là `min(điểm mô hình, 500)`. |
| **Soft downgrade** | Quá hạn **≥3 lần**, **hoặc** LTI **≥0,30**, **hoặc** DTI **≥0,40** | Nếu luồng ban đầu là `low`, chuyển sang `medium / REVIEW`; giữ nguyên điểm. |
| **Cờ giá trị lớn** | Thu nhập **>150.000 USD/năm**, khoản vay **>25.000 USD**, hoặc nợ khác **>30.000 USD** | Sinh cảnh báo theo từng điều kiện; bản thân các cờ này không đổi điểm hoặc quyết định. |

Knock-out được xét trước soft downgrade. Các quy tắc áp dụng sau dự đoán; kết quả mô hình độc lập trong mục 6 chưa bao gồm tác động của lớp chính sách này.

---

## 8. Báo Cáo Quản Trị Trực Quan (Power BI Dashboard)

Dashboard được xây dựng trong [file Power BI](Power%20BI/risk.pbix), gồm bốn góc nhìn về quy mô danh mục, hồ sơ khách hàng, rủi ro tài chính và đặc điểm khoản vay.

### 8.1 Tổng quan danh mục — Overview

![Dashboard tổng quan danh mục tín dụng](./images/OverView.png)

**Ý nghĩa.** Trang này gom các KPI về quy mô và kết quả ước tính: **32,6 nghìn khách hàng**, **7.108 hồ sơ default (21,8%)**, tổng giá trị danh mục, doanh thu/tổn thất ước tính, cùng các chỉ số như LTI, DTI, số tài khoản và thâm niên làm việc. Có thể dùng trang này để xem nhanh cả rủi ro lẫn quy mô danh mục; các con số doanh thu và tổn thất là KPI tính trên dữ liệu phân tích, chưa được đối soát với sổ sách tài chính thực tế.

### 8.2 Nhân khẩu học và hồ sơ khách hàng — Risk Demographics

![Dashboard phân tích nhân khẩu học và tỷ lệ default theo phân khúc](./images/Risk%20Demographics.png)

**Ý nghĩa.** Trang này so sánh tỷ lệ default theo tuổi, thu nhập, loại hình việc làm, trạng thái nhà ở, hạng tín dụng, học vấn, giới tính và tình trạng hôn nhân; bảng chéo thu nhập–tuổi giúp xem hai chiều cùng lúc. Trong hình, tỷ lệ cao hơn xuất hiện ở nhóm thu nhập dưới **30.000 USD (45,5%)**, khách hàng thuê nhà (`RENT`, **31,6%**) và các nhóm tuổi **51–60 (25,7%)** hoặc **61+ (24,3%)**. Đây là khác biệt mô tả trong mẫu; nên đọc kèm số hồ sơ mỗi nhóm, đặc biệt với các nhóm nhỏ. Các thẻ tóm tắt đầu trang cũng có thể phụ thuộc bộ lọc đang chọn.

### 8.3 Phân tích rủi ro tài chính — Financial Risk Analysis

![Dashboard phân tích LTI, DTI, lịch sử tín dụng và tổn thất](./images/Financial%20Risk%20Analysis.png)

**Ý nghĩa.** Trang này tập trung vào gánh nặng khoản vay và lịch sử tín dụng: tỷ lệ default tăng mạnh ở các dải **LTI trên 0,30** và **DTI từ 0,40 trở lên**; nhóm từng default có tỷ lệ **37,81%**; biểu đồ lãi suất cho thấy tỷ lệ default cao hơn ở các band lãi suất cao. Nhóm lãi suất trên **20%** có tỷ lệ **85,1%** trên hình nhưng chỉ có **74 hồ sơ** trong dữ liệu, nên cần thận trọng khi khái quát. Các KPI về doanh thu và tổn thất ở trang này là ước tính của dashboard, không phải số liệu kế toán đã xác nhận.

### 8.4 Đặc điểm khoản vay và thị trường — Market Insight

![Dashboard phân tích mục đích vay, lịch sử thanh toán và địa lý](./images/Maket%20Insight.png)

**Ý nghĩa.** Trang này tổng hợp đặc điểm khoản vay, lịch sử thanh toán, số tài khoản, mục đích vay, kỳ hạn–số tiền vay và phân bố theo địa lý. Trong mẫu, `DEBTCONSOLIDATION` (**28,6%**), `MEDICAL` (**26,7%**) và `HOMEIMPROVEMENT` (**26,1%**) có tỷ lệ default cao hơn `VENTURE` (**14,8%**). Tỷ lệ theo quốc gia trên hình khá gần nhau: Canada **21,9%**, Hoa Kỳ **21,9%**, Vương quốc Anh **21,7%**; vì vậy chưa đủ căn cứ để kết luận Canada là thị trường rủi ro cao nhất.

**Lưu ý đối soát KPI.** Hai trang Overview và Financial Risk Analysis hiện hiển thị các con số doanh thu/lợi nhuận ròng khác nhau (doanh thu **35,3M** so với **10,1M**, kết quả ròng **−41,8M** so với **−67,0M**). Cần thống nhất định nghĩa, bộ lọc và công thức trước khi trình bày chúng như một bộ chỉ số tài chính thống nhất.

---

## 9. Kiến Trúc Kỹ Thuật & Công Nghệ

```
┌─────────────────────────────────────────────────────────────┐
│                   GIAO DIỆN NGƯỜI DÙNG (Vercel)             │
│    Next.js 16 (React 19) • TypeScript • Tailwind CSS • i18n │
│  - Màn hình nộp hồ sơ & xem kết quả phê duyệt trong 1 phút  │
│  - Tra cứu lịch sử thẩm định, xem chi tiết các mã lý do     │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │ HTTPS / REST API (JWT Bearer)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   MÁY CHỦ XỬ LÝ (Render)                    │
│             FastAPI • Uvicorn • Pydantic v2                 │
│  ┌───────────────────────────┬───────────────────────────┐  │
│  │   Dịch vụ Xác thực        │   Dịch vụ Chấm điểm       │  │
│  │   (Tài khoản & Phân quyền)│   (Pipeline & Reason Code)│  │
│  └───────────────────────────┴─────────────┬─────────────┘  │
│                                            │                │
│                                            ▼                │
│                              ┌───────────────────────────┐  │
│                              │   Mô hình Máy học         │  │
│                              │   LightGBM + Preprocessor│  │
│                              │   File cấu hình: metadata │  │
│                              └───────────────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │ SQLAlchemy 2.0 ORM
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   CƠ SỞ DỮ LIỆU (PostgreSQL)                │
│  - Bảng users: Quản lý thông tin đăng nhập và quyền hạn     │
│  - Bảng predictions: Lưu trữ kết quả chấm điểm & lịch sử vay│
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Hướng Dẫn Cài Đặt & Chạy Thử

### Yêu cầu môi trường:
- Python $\ge$ 3.10
- Node.js $\ge$ 18.0.0 & npm $\ge$ 9.0.0
- PostgreSQL (Cài đặt trên máy hoặc dùng Supabase Cloud miễn phí)

### Bước 1 — Khởi động Backend (FastAPI)

```bash
# 1. Di chuyển vào thư mục Backend
cd App/BE

# 2. Tạo và kích hoạt môi trường ảo Python
python -m venv venv
# Trên Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Trên Linux / macOS:
source venv/bin/activate

# 3. Cài đặt các thư viện cần thiết
pip install -r requirements.txt

# 4. Tạo file cấu hình môi trường
cp .env.example .env
# Mở file .env và điền chuỗi kết nối DATABASE_URL và JWT Secret phù hợp

# 5. Khởi chạy máy chủ API
uvicorn main:app --reload --port 8000
```
- Tài liệu API (Swagger UI): `http://localhost:8000/docs`
- Kiểm tra trạng thái máy chủ: `http://localhost:8000/health`

---

### Bước 2 — Khởi động Frontend (Next.js)

```bash
# 1. Mở một cửa sổ dòng lệnh mới, di chuyển vào thư mục Frontend
cd App/FE

# 2. Cài đặt các thư viện giao diện
npm install

# 3. Thiết lập địa chỉ kết nối API
echo 'NEXT_PUBLIC_API_URL=http://localhost:8000' > .env.local

# 4. Khởi chạy giao diện thử nghiệm
npm run dev
```
- Truy cập ứng dụng tại trình duyệt: `http://localhost:3000`

---

### Bước 3 — Khám phá các Notebook Phân Tích

```bash
# Khởi động Jupyter Notebook
pip install jupyter
jupyter notebook
```

**Thứ tự các file phân tích:**
1. [`notebooks/data_understanding.ipynb`](notebooks/data_understanding.ipynb): Tìm hiểu cấu trúc dữ liệu, kiểm tra dữ liệu thiếu và phân phối các biến.
2. [`notebooks/EDA.ipynb`](notebooks/EDA.ipynb): Khảo sát phân phối, tương quan và tỷ lệ default theo các nhóm đặc trưng.
3. [`notebooks/model.ipynb`](notebooks/model.ipynb): Huấn luyện các mô hình, tinh chỉnh siêu tham số với Optuna và xuất file mô hình hoàn chỉnh.
4. [`notebooks/powerBi.ipynb`](notebooks/powerBi.ipynb): Chuẩn bị các bảng số liệu sạch để đưa lên báo cáo Power BI.

`data_understanding.ipynb` đọc CSV trong `raw_data/`. Hai notebook `EDA.ipynb` và `model.ipynb` cần SQL Server, ODBC Driver 18 và view `dbo.vw_credit_risk_base` trên database `NovaBank_CreditRisk`. Repository hiện chưa kèm script tạo view, nên các output đã lưu có thể được đọc trực tiếp nhưng chưa đủ để tái tạo toàn bộ bước SQL chỉ từ mã nguồn hiện có.

---

## 11. Cấu Trúc Thư Mục Dự Án

```
NovaBank_CreditRisk/
│
├── App/
│   ├── BE/                          # Máy chủ xử lý nghiệp vụ & Mô hình (FastAPI)
│   │   ├── api/                     # Các cổng API (đăng nhập, chấm điểm, xem lịch sử)
│   │   ├── artifacts/               # File mô hình đã huấn luyện (metadata.json, lgbm_pipeline.pkl)
│   │   ├── database/                # Kết nối cơ sở dữ liệu PostgreSQL (SQLAlchemy)
│   │   ├── domain/                  # Định nghĩa định dạng dữ liệu đầu vào/ra (Pydantic)
│   │   ├── ml/                      # Module tải mô hình và biến đổi dữ liệu
│   │   ├── repository/              # Tương tác dữ liệu (truy vấn người dùng, lưu kết quả)
│   │   ├── service/                 # Xử lý logic nghiệp vụ và xác thực tài khoản
│   │   ├── main.py                  # Điểm khởi chạy ứng dụng FastAPI
│   │   ├── scoring.py               # Logic quy đổi điểm tín dụng nội bộ & bộ quy tắc ngân hàng
│   │   └── requirements.txt         # Danh sách thư viện Python của Backend
│   │
│   └── FE/                          # Ứng dụng Web giao diện người dùng (Next.js 16)
│       ├── public/                  # Hình ảnh, biểu tượng tĩnh
│       ├── src/
│       │   ├── app/                 # Các trang giao diện (nộp hồ sơ, đăng nhập, lịch sử)
│       │   ├── components/          # Các thành phần tái sử dụng (thanh menu, đồng hồ điểm tín dụng nội bộ)
│       │   ├── lib/                 # Các hàm gọi API và công cụ hỗ trợ
│       │   └── messages/            # Hỗ trợ đa ngôn ngữ (tiếng Việt vi.json, tiếng Anh en.json)
│       └── package.json             # Danh sách thư viện và tập lệnh Node.js
│
├── notebooks/                       # Toàn bộ quá trình phân tích dữ liệu & huấn luyện
│   ├── data_understanding.ipynb     # Khám phá cấu trúc dữ liệu ban đầu
│   ├── EDA.ipynb                    # Phân tích phân phối, tương quan & default theo phân khúc
│   ├── model.ipynb                  # Huấn luyện mô hình, tối ưu Optuna & đánh giá
│   ├── powerBi.ipynb                # Tạo bảng tổng hợp phục vụ Power BI
│   └── preprocessors.py             # Bộ biến đổi dữ liệu tùy biến (Custom Transformers)
│
├── Power BI/
│   └── risk.pbix                    # File báo cáo điều hành Power BI tương tác
│
├── raw_data/
│   └── Credit Risk Dataset.xlsx - Credit Risk Data.csv  # Bộ dữ liệu gốc 32,581 hồ sơ tín dụng
│
├── docs/
│   └── images/                     # Biểu đồ EDA và mô hình xuất từ output notebook
│
├── requirements.txt                 # Thư viện phân tích dữ liệu chung của dự án
├── README.md                        # Tài liệu hướng dẫn toàn diện của dự án
└── .gitignore                       # Danh sách các file bỏ qua không đưa lên Git
```

---

*NovaBank Credit Risk — Hệ Thống Chấm Điểm Tín Dụng & Quản Trị Rủi Ro Cho Vay Bán Lẻ*  
*Xây dựng với FastAPI, LightGBM, Next.js 16, PostgreSQL và Power BI*
