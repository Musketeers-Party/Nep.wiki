# Phạm vi & Ưu tiên MVP

> **Cập nhật:** 18/10/2026  
> Tài liệu này xác định phạm vi tính năng của MVP, thứ tự ưu tiên theo Impact–Effort, các rủi ro cần kiểm chứng và tiêu chí đánh giá thành công. MVP được thiết kế để kiểm chứng giả định A1 — liệu người dùng có sẵn sàng di chuyển thực tế để mở khóa lời nhắn không — và cung cấp dữ liệu để quyết định hướng phát triển tiếp theo.

## 1. Mục tiêu người dùng và luồng giá trị

### Mục tiêu chính
Nép hướng đến việc giúp người dùng khám phá những địa điểm mới ngay trong quá trình di chuyển hằng ngày. Thay vì chỉ xem thông tin trên bản đồ, người dùng cần đến đúng vị trí để mở khóa và đọc lời nhắn do người khác để lại.

### Luồng sử dụng chính

**Luồng 1: Khám phá**
Mở ứng dụng → Xem các Gem gần mình → Tham khảo chủ đề và khoảng cách → Di chuyển đến địa điểm → Mở khóa Gem → Đọc lời nhắn → Đánh giá nội dung bằng Good hoặc Trap.

**Luồng 2: Đóng góp**
Đến một địa điểm → Viết lời nhắn → Đăng lời nhắn tại vị trí hiện tại → Người dùng khác có thể tìm thấy và mở khóa lời nhắn đó.

Luồng đóng góp cũng rất quan trọng vì Nép cần có đủ nội dung để người dùng mới có thể khám phá ngay từ lần đầu sử dụng.

### MVP cần chứng minh điều gì?

Đối với Nép, câu hỏi chính là: **Người dùng có sẵn sàng di chuyển đến một địa điểm để mở khóa lời nhắn không, và nội dung nhận được có đủ thú vị để họ cảm thấy chuyến đi đó xứng đáng không?**

Đây là giả định A1 cần được kiểm chứng thông qua thử nghiệm thực tế. Ngoài ra, MVP cũng cần có những tính năng cơ bản để hạn chế nội dung không phù hợp và đảm bảo an toàn cho người tham gia thử nghiệm.

---

## 2. Phạm vi tính năng MVP

Các tính năng được chọn dựa trên mức độ cần thiết đối với trải nghiệm chính, kết quả khảo sát và khả năng triển khai trong phạm vi dự án bao phủ.

| Mã | Tính năng | User Story | Lý do đưa vào MVP |
| :--- | :--- | :--- | :--- |
| **F1** | Bản đồ và hiển thị Gem xung quanh | US01 | Giúp người dùng biết có những Gem nào gần mình và chọn địa điểm để khám phá. |
| **F2** | Hiển thị chủ đề, lý do đến và khoảng cách | US02 | Giúp người dùng có lý do để di chuyển thay vì phải đến một nơi mà không biết mình sẽ nhận được gì. Có 49% người được khảo sát lo ngại điều này. |
| **F3** | Chỉ sử dụng vị trí khi ứng dụng đang mở | US03 | Phù hợp với 74% người dùng chỉ chấp nhận cấp quyền vị trí khi sử dụng ứng dụng. |
| **F4** | Mở khóa theo bán kính và hiển thị trạng thái GPS | US04, US05 | Đây là cơ chế cốt lõi của Nép. Ứng dụng cần thông báo trạng thái định vị và cho phép thử lại khi GPS chưa đủ chính xác. |
| **F5** | Đánh giá nội dung bằng Good/Trap | US07 | Giúp thu thập phản hồi để đánh giá chất lượng lời nhắn và phát hiện nội dung không có giá trị. |
| **F6** | Báo cáo nội dung | US08 | Cho phép người dùng báo cáo nội dung đáng ngờ hoặc không phù hợp. Đây là tính năng cần thiết do 64% người được khảo sát lo ngại về an toàn. |
| **F7** | Tạo lời nhắn dạng văn bản tại vị trí hiện tại | US06 | Giúp người dùng đóng góp nội dung cho bản đồ. Theo khảo sát, 87% người tham gia sẵn sàng viết lời nhắn. |
| **F8** | Quản lý địa điểm công cộng và tạo nội dung mẫu (Seeding) | US09 | Giúp kiểm soát vị trí đặt Gem và giải quyết tình trạng bản đồ trống khi ứng dụng mới được thử nghiệm. |

### Ghi chú về giao diện
Nép sẽ sử dụng **Dark Mode làm giao diện mặc định**. Trong phạm vi MVP, nhóm chưa triển khai chức năng chuyển đổi giữa Light Mode và Dark Mode vì đây là lựa chọn về phong cách thiết kế, chưa phải tính năng cần thiết để kiểm chứng giá trị cốt lõi của sản phẩm.

---

## 3. Những tính năng chưa đưa vào MVP

Nhóm không triển khai tất cả ý tưởng ngay từ đầu mà ưu tiên những tính năng cần thiết nhất. Các hạng mục dưới đây sẽ được xem xét sau khi có kết quả thử nghiệm MVP.

| Hạng mục | Lý do chưa triển khai |
| :--- | :--- |
| **Lời nhắn hình ảnh** | Cần thêm dung lượng lưu trữ và cơ chế kiểm duyệt. Nhóm sẽ xem xét sau khi tính năng văn bản hoạt động ổn định. |
| **Lời nhắn giọng nói** | Tốn thêm thời gian phát triển và xử lý dữ liệu. Hiện tại, văn bản phù hợp hơn với phạm vi đồ án. |
| **Gửi lời nhắn riêng cho bạn bè (US10)** | Mới có tín hiệu từ 3 cuộc phỏng vấn, chưa đủ bằng chứng để ưu tiên triển khai. |
| **Tùy chỉnh thời gian tồn tại (US11)** | Chưa xác định rõ nhu cầu. Trong MVP, hệ thống sẽ tự thiết lập thời gian tồn tại của Gem, chẳng hạn 24 giờ hoặc lâu hơn. |
| **Bình luận và trả lời** | Làm tăng độ phức tạp và tạo thêm rủi ro về nội dung không phù hợp. |
| **Thông báo đẩy (Push Notification)** | Chưa có đủ bằng chứng cho thấy tính năng này cần thiết để người dùng quay lại ứng dụng. |
| **Định vị nền (Background Location)** | Không phù hợp với kết quả khảo sát về quyền riêng tư, khi chỉ 26% người tham gia đồng ý. Tính năng này cũng có thể làm hao pin. |
| **Gamification (điểm, chuỗi ngày, xếp hạng)** | Chưa biết cơ chế phần thưởng nào thực sự tạo động lực. Nhóm sẽ kiểm chứng giá trị của nội dung trước. |
| **Tính năng mạng xã hội (Follow, Add Friend)** | Không cần thiết đối với luồng khám phá chính và làm tăng phạm vi phát triển cũng như rủi ro về quyền riêng tư. |
| **Offline Mode, Smartwatch và Tracking** | Nằm ngoài phạm vi hiện tại và chưa có bằng chứng đủ mạnh về nhu cầu sử dụng. |

---

## 4. Ma trận Impact – Effort

Để quyết định thứ tự ưu tiên, nhóm sử dụng hai tiêu chí:
- **Impact:** Mức độ ảnh hưởng của tính năng đến việc kiểm chứng giá trị cốt lõi A1 và đảm bảo an toàn cho người dùng.
- **Effort:** Thời gian và công sức cần thiết để phát triển, kiểm thử và vận hành tính năng trong phạm vi đồ án.

*Effort trong bảng dưới đây là ước lượng ban đầu, chưa phải kết quả phân công hoặc cam kết về thời gian hoàn thành.*

| Tính năng | Impact | Effort | Phân loại | Quyết định |
| :--- | :--- | :--- | :--- | :--- |
| **F1 – Bản đồ và hiển thị Gem** | Cao | Trung bình | Dự án lớn, cần thiết | MVP |
| **F2 – Gợi ý chủ đề và khoảng cách** | Cao | Thấp | Thắng nhanh (Quick Win) | MVP |
| **F3 – Quyền vị trí Foreground** | Cao | Thấp | Thắng nhanh (Quick Win) | MVP |
| **F4 – Mở khóa và trạng thái GPS** | Cao | Trung bình – Cao | Dự án lớn, cần thiết | MVP |
| **F5 – Đánh giá Good/Trap** | Trung bình | Thấp | Thắng nhanh (Quick Win) | MVP |
| **F6 – Báo cáo nội dung** | Cao (An toàn) | Thấp | Thắng nhanh (Quick Win) | MVP |
| **F7 – Tạo lời nhắn văn bản** | Cao | Trung bình | Dự án lớn, cần thiết | MVP |
| **F8 – Quản lý địa điểm và Seeding** | Cao | Thấp (Vận hành) | Thắng nhanh (Quick Win) | MVP |
| Haptic khi mở khóa | Thấp | Thấp | Có thể bổ sung | Nếu còn thời gian |
| Lời nhắn hình ảnh | Trung bình | Trung bình – Cao | Cân nhắc sau | Sau MVP |
| Nhắn riêng cho bạn bè | Chưa rõ | Trung bình | Thiếu bằng chứng | Sau MVP |
| Push Notification | Thấp – Trung bình | Trung bình | Chưa ưu tiên | Ngoài MVP |
| Gamification | Chưa rõ | Cao | Chưa nên triển khai | Ngoài MVP |
| Lời nhắn giọng nói | Thấp | Cao | Chưa nên triển khai | Ngoài MVP |

### Lý do lựa chọn
Mặc dù F1, F4 và F7 cần nhiều công sức hơn, nhóm vẫn giữ chúng trong MVP vì đây là những phần không thể thiếu của trải nghiệm chính. Nếu không có bản đồ, người dùng không biết đi đâu; nếu không có cơ chế mở khóa, sản phẩm mất đi điểm khác biệt; nếu không thể tạo lời nhắn, nhóm khó kiểm chứng khả năng đóng góp nội dung của người dùng.

F6 cũng được ưu tiên vì liên quan trực tiếp đến an toàn. Nút báo cáo có phạm vi triển khai tương đối nhỏ nhưng giúp người dùng chủ động phản hồi khi gặp nội dung có vấn đề.

---

## 5. Rủi ro và các giả định cần kiểm chứng

| Rủi ro / Giả định | Ảnh hưởng | Phương án xử lý |
| :--- | :--- | :--- |
| Người dùng không muốn di chuyển để mở khóa Gem. | Không chứng minh được giá trị cốt lõi của Nép. | Tổ chức thử nghiệm thực địa và ghi nhận tỷ lệ người dùng thực sự đến được Gem. Nếu kết quả thấp, xem xét lại cách gợi ý và cơ chế mở khóa. |
| Bản đồ không có đủ Gem khi mới ra mắt. | Người dùng không có nội dung để khám phá. | Sử dụng F8 để chuẩn bị nội dung mẫu tại một số khu vực công cộng đã được lựa chọn trước. |
| Người dùng lo ngại về an toàn hơn là tò mò khám phá. | Người dùng có thể không muốn đến địa điểm hoặc sử dụng ứng dụng. | Chỉ đặt Gem tại khu vực công cộng phù hợp, cung cấp chức năng báo cáo và phỏng vấn người dùng sau thử nghiệm. |
| GPS không đủ chính xác khiến người dùng không mở khóa được. | Trải nghiệm bị gián đoạn dù người dùng đã đến gần địa điểm. | Hiển thị trạng thái và sai số GPS, cho phép thử lại và điều chỉnh bán kính mở khóa phù hợp. |
| Thời gian tồn tại 24 giờ không tạo được động lực quay lại. | Giả định về tính khẩn cấp của nội dung chưa được chứng minh. | Cho phép cấu hình TTL ở Backend để thử nghiệm các khoảng thời gian khác nhau, ví dụ 24 giờ và một khoảng thời gian dài hơn. |
| Người dùng nhầm nội dung mẫu với nội dung do người dùng tạo. | Làm giảm tính minh bạch và độ tin cậy. | Hiển thị nhãn rõ ràng cho Gem do Admin tạo. |
| Kết quả khảo sát chủ yếu đến từ sinh viên 18–22 tuổi. | Chưa phản ánh đầy đủ nhu cầu của các nhóm người dùng khác. | Bổ sung người đi làm vào nhóm thử nghiệm trước khi xem xét mở rộng sản phẩm. |

### Các quyết định kỹ thuật cần thống nhất
Trước khi triển khai, nhóm cần thống nhất một số vấn đề:
- Lựa chọn nhà cung cấp bản đồ và Map API phù hợp.
- Xác định cách định danh thiết bị ẩn danh, không bắt buộc đăng nhập.
- Xây dựng cơ chế xác định người dùng đã đến đủ gần Gem hay chưa, có tính đến sai số GPS.
- Thống nhất cách lưu trữ và quản lý thời gian tồn tại của Gem ở Backend.

Hiện tại, nhóm đã thống nhất sử dụng **React Native** cho ứng dụng di động.

---

## 6. Tiêu chí đánh giá thành công của MVP

MVP không chỉ cần hoàn thành các tính năng mà còn phải cung cấp dữ liệu để nhóm đánh giá liệu sản phẩm có thực sự đáp ứng nhu cầu hay không.

| Câu hỏi cần trả lời | Chỉ số theo dõi | Giả định / Mục tiêu |
| :--- | :--- | :--- |
| Người dùng có sẵn sàng di chuyển đến Gem không? | Tỷ lệ người dùng di chuyển đến Gem và mở khóa thành công. | **A1 – Động lực khám phá** |
| Nội dung có đủ hấp dẫn không? | Tỷ lệ đánh giá Good/Trap và phản hồi sau khi đọc. | **A1 – Giá trị nội dung** |
| Người dùng có chủ động đóng góp không? | Số lượng lời nhắn do người dùng tạo, không tính nội dung Admin seeding. | **N8 – Nhu cầu chia sẻ** |
| Người dùng có cảm thấy an toàn khi sử dụng không? | Tỷ lệ từ chối quyền vị trí, số lượt báo cáo và phản hồi phỏng vấn. | **A5, A6 – An toàn và quyền riêng tư** |
| Người dùng có quay lại ứng dụng không? | Tỷ lệ người dùng mở ứng dụng lần thứ hai trong vài ngày tiếp theo. | **Retention – Khả năng giữ chân người dùng** |

Các ngưỡng mục tiêu cụ thể đã được xác định trong [Kế hoạch Thu thập Bằng chứng](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Plan). Nhóm sẽ dựa vào kết quả thực tế để đánh giá các giả định, thay vì chỉ dựa trên số lượng tính năng đã hoàn thành.

---

## 7. Bảng truy vết từ bằng chứng đến tính năng

Bảng dưới đây tổng hợp mối liên hệ giữa kết quả nghiên cứu, nhu cầu, yêu cầu, User Story và tính năng tương ứng. Việc truy vết giúp nhóm giải thích được vì sao mỗi tính năng được đưa vào MVP.

| Bằng chứng | Mã nhu cầu | Mã yêu cầu | User Story | Tính năng | Luồng sử dụng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 86% người tham gia thường xuyên tìm kiếm địa điểm mới | N7 | R8 | US01 | **F1 – Bản đồ và hiển thị Gem** | Khám phá |
| 49% lo ngại đến nơi nhưng không có gì thú vị | N3 | R4 | US02 | **F2 – Gợi ý chủ đề và khoảng cách** | Khám phá |
| 74% chỉ chấp nhận cấp quyền vị trí khi mở ứng dụng | N2 | R3 | US03 | **F3 – Quyền vị trí Foreground** | Cả hai luồng |
| Giới hạn kỹ thuật liên quan đến sai số GPS | N9 | R9 | US04, US05 | **F4 – Mở khóa và trạng thái GPS** | Khám phá |
| 29% cho biết có thể xóa ứng dụng nếu gặp nội dung rác hoặc gây thất vọng | N4 | R5 | US07 | **F5 – Đánh giá Good/Trap** | Khám phá |
| 64% lo ngại về an toàn hoặc nội dung rác | N1, N4 | R2 | US08 | **F6 – Báo cáo nội dung** | Khám phá |
| 87% sẵn sàng để lại lời nhắn | N8 | R10 | US06 | **F7 – Tạo lời nhắn văn bản** | Đóng góp |
| Người dùng lo ngại về an toàn khi đến địa điểm lạ | N1 | R1 | US09 | **F8 – Quản lý địa điểm và Seeding** | Khám phá |

*Các số liệu trong bảng được lấy từ kết quả nghiên cứu người dùng của nhóm. Khi hoàn thiện báo cáo, nhóm cần đảm bảo các tỷ lệ này thống nhất với tài liệu khảo sát và kế hoạch thu thập bằng chứng.*

---

## Kết luận

Trong giai đoạn MVP, Nép sẽ tập trung vào ba phần chính: **khám phá Gem, mở khóa tại địa điểm thực tế và đóng góp lời nhắn**. Bên cạnh đó, nhóm sẽ triển khai các cơ chế đánh giá, báo cáo và quản lý địa điểm để hỗ trợ an toàn cũng như chất lượng nội dung.

Những tính năng chưa thực sự cần thiết sẽ được để lại cho các giai đoạn sau. Cách tiếp cận này giúp nhóm tập trung nguồn lực vào các giả định quan trọng nhất, thử nghiệm sản phẩm với người dùng thật và sử dụng kết quả thu được để quyết định hướng phát triển tiếp theo.

---

> **Ghi chú:** MVP được xây dựng dựa trên kết quả tại [Đánh giá Bằng chứng & Quyết định](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Evaluation-and-Product-Decision) và các User Story trong tài liệu [User Stories](https://github.com/Musketeers-Party/Nep/wiki/User-Stories).  
> *Lưu ý: Effort trong tài liệu hiện tại chỉ là ước lượng ban đầu, cần team Frontend xác nhận lại.*