## 1. Why mobile?

Nép biến việc khám phá thành phố thành một hoạt động gắn với không gian thực: người dùng xem Gems trên bản đồ, di chuyển đến tọa độ được chỉ định và mở khóa lời nhắn khi ở trong khoảng 15–20 m. Vì nhiệm vụ cốt lõi diễn ra khi người dùng đang ở ngoài đường và di chuyển giữa các địa điểm, điện thoại phù hợp hơn desktop web: thiết bị luôn có thể mang theo và kết hợp bản đồ với vị trí hiện tại ngay tại điểm khám phá.

Khảo sát hiện có cũng cho thấy hành vi liên quan đến bối cảnh này: 60/70 người trả lời cho biết đã tìm hoặc ghé địa điểm ăn uống/giải trí mới trong tháng gần nhất; 44/70 cho biết sẵn sàng đi bộ từ 300 m trở lên để đến một điểm ẩn. Đây là tín hiệu ban đầu về mức độ phù hợp của trải nghiệm khám phá tại chỗ, không phải bằng chứng rằng họ chắc chắn sẽ sử dụng Nép. Mẫu khảo sát nghiêng về sinh viên và nhóm 18–22 tuổi; phân tích đầy đủ về chất lượng bằng chứng thuộc phần User / Market Research & Evidence Quality.

## 2. Fit between user task and mobile capabilities

| Nhu cầu trong hành trình Nép | Năng lực mobile liên quan | Ý nghĩa đối với sản phẩm |
|---|---|---|
| Phát hiện Gems và chọn điểm đến khi đang di chuyển | Bản đồ trên thiết bị cá nhân, giao diện cảm ứng | Người dùng có thể xem điểm và chọn nơi cần khám phá ngay tại hiện trường. |
| Xác định đã đến đủ gần Gem hay chưa | Dịch vụ định vị và quyền truy cập vị trí | Vị trí là một phần của logic mở khóa, không chỉ là tính năng phụ. |
| Mở khóa lời nhắn tại địa điểm | Kết hợp trạng thái vị trí với thao tác trên giao diện | Nối hành động số với việc di chuyển thực tế; cần xử lý rõ trường hợp vị trí chưa đủ tin cậy. |
| Xem nhiều Gems và tiếp tục hành trình | Trạng thái ứng dụng và khả năng quay lại phiên sử dụng | Có thể quan trọng nếu người dùng kiểm tra Nép nhiều lần trong một chuyến đi; tần suất này hiện vẫn là giả thuyết. |

Do định vị là điều kiện để mở khóa, mobile phù hợp về mặt chức năng. Tuy nhiên, yêu cầu 15–20 m không có nghĩa GPS luôn xác định vị trí chính xác trong phạm vi đó. Nhà cao tầng, vật cản, môi trường trong nhà, thiết bị và hệ điều hành có thể làm sai lệch vị trí. Thiết kế cần thể hiện trạng thái định vị, cho phép thử lại và tránh khiến người dùng hiểu nhầm rằng việc mở khóa thất bại luôn do họ chưa đến đúng điểm.

## 3. Why consider a Native App?

Native App có cơ sở để được cân nhắc vì Nép phụ thuộc vào vị trí thực tế và có thể yêu cầu người dùng tương tác lặp lại trong suốt một chuyến khám phá. So với mobile web/PWA, native cho phép tích hợp trực tiếp hơn với API định vị và vòng đời ứng dụng của hệ điều hành; điều này có thể giúp nhóm kiểm soát cách lấy vị trí, khôi phục trạng thái và xử lý một số tình huống khi người dùng chuyển ứng dụng.

Đây là lợi thế về khả năng triển khai, không phải bằng chứng rằng native luôn định vị chính xác hơn hoặc luôn đem lại trải nghiệm tốt hơn. PWA cũng có thể sử dụng định vị khi được cấp quyền và có thể đáp ứng luồng khám phá cơ bản. Vì vậy, lý do chọn native nên dựa trên mức độ quan trọng của tích hợp hệ điều hành đối với tác vụ cốt lõi, không dựa trên tuyên bố chung rằng ứng dụng native tốt hơn web.

Thông báo đẩy có thể hỗ trợ nhắc người dùng quay lại khi có Gems mới, nhưng hiện chưa có bằng chứng đủ mạnh rằng thông báo là nhu cầu cốt lõi của Nép. Tương tự, chưa có yêu cầu đã được xác nhận cho định vị nền, camera, micro hoặc trải nghiệm offline đầy đủ. Không nên dùng các năng lực này làm lý do chính để tăng phạm vi MVP.

## 4. Constraints and trade-offs

- **Độ tin cậy của vị trí:** Sai số GPS có thể làm gián đoạn mở khóa. Native không loại bỏ được giới hạn của tín hiệu, thiết bị hoặc môi trường.
- **Quyền riêng tư:** 52/70 người trả lời chỉ chấp nhận chia sẻ vị trí khi ứng dụng đang mở. Do đó, nên ưu tiên định vị khi ứng dụng đang hoạt động và chỉ yêu cầu quyền bổ sung khi có nhu cầu cụ thể.
- **Pin, dữ liệu và kết nối:** Lấy vị trí quá thường xuyên hoặc tải bản đồ liên tục có thể tăng mức tiêu thụ tài nguyên. Kết nối yếu có thể ảnh hưởng việc tải Gems và nội dung.
- **An toàn khi sử dụng ngoài đường:** Không nên khuyến khích người dùng thao tác màn hình khi đang đi bộ; Gems cần được đặt tại nơi công cộng, dễ tiếp cận và phù hợp để dừng lại.
- **Rào cản cài đặt và chi phí:** Native yêu cầu người dùng cài ứng dụng, đồng thời thường tạo thêm công việc phát triển, kiểm thử và phát hành. PWA giảm ma sát để thử ý tưởng và có thể phù hợp hơn khi cần xác thực nhu cầu sớm.

Các điểm trên ảnh hưởng trực tiếp đến trải nghiệm khám phá, nhưng không cần giải quyết tất cả bằng native. Một số vấn đề, như GPS yếu hoặc địa điểm không an toàn, đòi hỏi thiết kế sản phẩm và vận hành chứ không chỉ lựa chọn nền tảng.

## 5. Alternatives and recommendation

| Phương án | Điểm phù hợp | Hạn chế trong bối cảnh Nép |
|---|---|---|
| Desktop web | Quản lý nội dung, phân tích hoặc chuẩn bị dữ liệu Gems. | Không phù hợp làm giao diện chính cho nhiệm vụ đi bộ đến điểm và mở khóa tại chỗ. |
| Mobile web/PWA | Mở thử nhanh qua liên kết; phù hợp kiểm chứng bản đồ, định vị foreground và luồng mở khóa cơ bản với chi phí ban đầu thấp hơn. | Có thể bị giới hạn hơn native ở một số tích hợp hệ điều hành; mức ảnh hưởng thực tế với Nép chưa được xác nhận. |
| Native App | Phù hợp với trải nghiệm khám phá thường xuyên, có thể cần tích hợp hệ điều hành và quản lý trạng thái chặt chẽ hơn. | Có thêm ma sát cài đặt và chi phí phát triển, bảo trì; chưa có dữ liệu chứng minh lợi ích vượt trội so với PWA. |

**Recommendation:** Nép nên được xác định là một **mobile-first product** vì nhiệm vụ cốt lõi kết hợp bản đồ, vị trí và di chuyển thực tế. Native App là lựa chọn có cơ sở nếu nhóm ưu tiên trải nghiệm khám phá lặp lại và cần mức tích hợp hệ điều hành cao hơn. Tuy nhiên, bằng chứng hiện tại chưa đủ để kết luận native vượt trội PWA. Nếu cần xác thực luồng cốt lõi nhanh với chi phí thấp, PWA là phương án thử nghiệm hợp lý; nếu thử nghiệm cho thấy giới hạn của PWA làm giảm đáng kể tỷ lệ mở khóa hoặc khả năng tiếp tục hành trình, việc chọn native sẽ có cơ sở rõ hơn.

Các giả định cần kiểm chứng và tiêu chí quyết định giữa các nền tảng được trình bày trong phần Critical Assumptions & Evidence Plan và Evidence Evaluation & Product Decisions, tránh lặp lại ở đây.

## 6. Document status

| Thuộc tính | Giá trị |
|---|---|
| Tài liệu | Mobile Product Rationale |
| Sản phẩm | Nép |
| Trạng thái | Draft — Native-first hypothesis |
| Quyết định đang đánh giá | Native App có tạo lợi thế thực nghiệm đủ lớn so với mobile web/PWA không? |
