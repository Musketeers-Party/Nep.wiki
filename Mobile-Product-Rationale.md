# Lý do Phát triển Mobile

> **Cập nhật:** 18/10/2026  
> Tài liệu này giải thích tại sao Nép được phát triển dưới dạng ứng dụng di động, phân tích sự phù hợp giữa nền tảng và nhu cầu sử dụng, đánh giá các phương án thay thế và xác định các ràng buộc cần cân nhắc. Các giả định về hành vi người dùng sẽ được kiểm chứng qua [Nghiên cứu Người dùng & Thị trường](https://github.com/Musketeers-Party/Nep/wiki/User-and-Market-Research).

## 1. Tại sao là Mobile?

Nép biến việc khám phá thành phố thành một hoạt động gắn với không gian thực: người dùng xem Gems trên bản đồ, di chuyển đến tọa độ được chỉ định và mở khóa lời nhắn khi ở trong khoảng 15–20 m. Vì nhiệm vụ cốt lõi diễn ra khi người dùng đang ở ngoài đường và di chuyển giữa các địa điểm, điện thoại phù hợp hơn Desktop Web: thiết bị luôn có thể mang theo và kết hợp bản đồ với vị trí hiện tại ngay tại điểm khám phá.

Nhóm **giả định** rằng người dùng mục tiêu có hành vi tìm kiếm hoặc ghé thăm địa điểm mới thường xuyên và sẵn sàng đi bộ một quãng đường (ví dụ: 300 m trở lên) để đến một điểm ẩn nếu có đủ động lực. Đây mới chỉ là hướng tiếp cận ban đầu về mức độ phù hợp của trải nghiệm khám phá tại chỗ và cần được kiểm chứng bằng số liệu thực tế. Các giả định này sẽ được đo lường cụ thể qua [Nghiên cứu Người dùng & Thị trường](https://github.com/Musketeers-Party/Nep/wiki/User-and-Market-Research).

## 2. Sự phù hợp giữa tác vụ người dùng và năng lực của Mobile

| Nhu cầu trong hành trình Nép | Năng lực Mobile liên quan | Ý nghĩa đối với sản phẩm |
|---|---|---|
| Phát hiện Gems và chọn điểm đến khi đang di chuyển | Bản đồ trên thiết bị cá nhân, giao diện cảm ứng | Người dùng có thể xem điểm và chọn nơi cần khám phá ngay tại hiện trường. |
| Xác định đã đến đủ gần Gem hay chưa | Dịch vụ định vị và quyền truy cập vị trí | Vị trí là một phần của logic mở khóa, không chỉ là tính năng phụ. |
| Mở khóa lời nhắn tại địa điểm | Kết hợp trạng thái vị trí với thao tác trên giao diện | Nối hành động số với việc di chuyển thực tế; cần xử lý rõ trường hợp vị trí chưa đủ tin cậy. |
| Xem nhiều Gems và tiếp tục hành trình | Trạng thái ứng dụng và khả năng quay lại phiên sử dụng | Có thể quan trọng nếu người dùng kiểm tra Nép nhiều lần trong một chuyến đi; tần suất này hiện vẫn là giả thuyết. |

Do định vị là điều kiện để mở khóa, Mobile được xem là lựa chọn phù hợp về mặt chức năng. Tuy nhiên, thiết kế cần thể hiện trạng thái định vị, cho phép thử lại và tránh khiến người dùng hiểu nhầm rằng việc mở khóa thất bại luôn là do họ chưa đến đúng điểm.

## 3. Tại sao cân nhắc Native App?

Native App có cơ sở để được cân nhắc vì Nép phụ thuộc vào vị trí thực tế và có thể yêu cầu người dùng tương tác lặp lại trong suốt một chuyến khám phá. So với Mobile Web/PWA (Progressive Web App), Native cho phép tích hợp trực tiếp hơn với API định vị và vòng đời ứng dụng của hệ điều hành; điều này có thể giúp nhóm kiểm soát cách lấy vị trí, khôi phục trạng thái và xử lý một số tình huống khi người dùng chuyển ứng dụng.

Thông báo đẩy (Push Notification) có thể hỗ trợ nhắc người dùng quay lại khi có Gems mới, nhưng hiện chưa có dữ liệu thực tế chứng minh rằng thông báo là nhu cầu cốt lõi của Nép. Tương tự, chưa có yêu cầu đã được xác nhận cho định vị nền (Background Location), Camera, Micro hoặc trải nghiệm Offline đầy đủ. Không nên dùng các năng lực này làm lý do chính để tăng phạm vi MVP.

## 4. Ràng buộc và sự đánh đổi (Trade-offs)

- **Độ tin cậy của vị trí:** Sai số GPS có thể làm gián đoạn mở khóa. Native không loại bỏ được giới hạn của tín hiệu, thiết bị hoặc môi trường.
- **Quyền riêng tư:** Nhóm **giả định** phần lớn người dùng sẽ quan ngại về quyền riêng tư và có khả năng chỉ chấp nhận chia sẻ vị trí khi ứng dụng đang mở (Foreground). Do đó, nên ưu tiên thiết kế luồng định vị khi ứng dụng đang hoạt động và chỉ yêu cầu quyền bổ sung khi thực sự cần thiết.
- **Pin, dữ liệu và kết nối:** Lấy vị trí quá thường xuyên hoặc tải bản đồ liên tục có thể tăng mức tiêu thụ tài nguyên. Kết nối yếu có thể ảnh hưởng việc tải Gems và nội dung.
- **An toàn khi sử dụng ngoài đường:** Không nên khuyến khích người dùng thao tác màn hình khi đang đi bộ; Gems cần được đặt tại nơi công cộng, dễ tiếp cận và phù hợp để dừng lại.
- **Rào cản cài đặt và chi phí:** Native yêu cầu người dùng cài ứng dụng, đồng thời thường tạo thêm công việc phát triển, kiểm thử và phát hành. PWA giảm ma sát để thử ý tưởng và có thể phù hợp hơn khi cần xác thực nhu cầu sớm.

Các điểm trên ảnh hưởng trực tiếp đến trải nghiệm khám phá, nhưng việc tập trung vào thiết kế sản phẩm và vận hành sẽ có ưu điểm vượt trội hơn so với việc tận dụng lợi thế nền tảng.

## 5. Các phương án thay thế và Đề xuất

| Phương án | Điểm phù hợp | Hạn chế trong bối cảnh Nép |
|---|---|---|
| Desktop Web | Quản lý nội dung, phân tích hoặc chuẩn bị dữ liệu Gems. | Không phù hợp làm giao diện chính cho nhiệm vụ đi bộ đến điểm và mở khóa tại chỗ. |
| Mobile Web/PWA | Mở thử nhanh qua liên kết; phù hợp kiểm chứng bản đồ, định vị Foreground và luồng mở khóa cơ bản với chi phí ban đầu thấp hơn. | Có thể bị giới hạn hơn Native ở một số tích hợp của hệ điều hành; mức ảnh hưởng thực tế với Nép cần được kiểm chứng thêm. |
| Native App | Phù hợp với trải nghiệm khám phá thường xuyên, có thể cần tích hợp hệ điều hành và quản lý trạng thái chặt chẽ hơn. | Có thêm ma sát cài đặt và chi phí phát triển, bảo trì; chưa có dữ liệu chứng minh lợi ích vượt trội so với PWA. |

**Đề xuất:** Nép nên được xác định là một sản phẩm ưu tiên di động (Mobile-first) vì nhiệm vụ cốt lõi kết hợp bản đồ, vị trí và di chuyển thực tế. Native App là lựa chọn có cơ sở nếu nhóm ưu tiên trải nghiệm khám phá lặp lại và cần mức tích hợp hệ điều hành cao hơn. Tuy nhiên, trước khi có dữ liệu người dùng thực tế, chưa thể kết luận Native vượt trội PWA. Nếu cần xác thực luồng cốt lõi nhanh với chi phí thấp, PWA là phương án thử nghiệm hợp lý; nếu thử nghiệm cho thấy giới hạn của PWA làm giảm đáng kể tỷ lệ mở khóa hoặc khả năng tiếp tục hành trình, việc chuyển sang Native sẽ có cơ sở rõ ràng hơn.

Các giả định cần kiểm chứng và tiêu chí quyết định giữa các nền tảng sẽ được trình bày trong phần [Giả định Cốt lõi](https://github.com/Musketeers-Party/Nep/wiki/Critical-Assumptions), [Kế hoạch Thu thập Bằng chứng](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Plan), và cập nhật tại [Đánh giá Bằng chứng & Quyết định](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Evaluation-and-Product-Decision).