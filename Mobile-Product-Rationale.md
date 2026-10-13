## 1. Purpose and decision question

Phần này đánh giá vì sao Nép nên được thiết kế như một mobile product và trong điều kiện nào **Native App** có thể là lựa chọn phù hợp hơn **mobile web/PWA**. Lập luận không dựa đơn thuần vào việc Nép là ứng dụng hướng đến người tiêu dùng, mà dựa trên đặc điểm của nhiệm vụ: khám phá địa điểm ngoài đời thực, xác định khoảng cách đến một Gem và mở khóa nội dung khi đến gần tọa độ được chỉ định.

Cần phân biệt ba lớp thông tin:

- **Thông tin sản phẩm đã mô tả:** Gems gắn với tọa độ GPS; người dùng cần đến gần trong khoảng 15–20 m để mở khóa; radar cận cảnh được mô tả ở khoảng 50–100 m; nội dung có vòng đời 24 giờ và được đánh giá Good/Trap.
- **Dữ kiện khảo sát hiện có:** khảo sát 70 người cho thấy 60/70 từng tìm hoặc ghé địa điểm ăn uống/giải trí mới trong tháng gần nhất; 44/70 cho biết sẵn sàng đi bộ từ 300 m trở lên để đến một điểm ẩn; 52/70 chỉ chấp nhận chia sẻ vị trí khi ứng dụng đang mở.
- **Giả định thiết kế và giả thuyết cần kiểm chứng:** tần suất sử dụng nhiều lần trong một chuyến đi, nhu cầu tiếp tục tác vụ khi chuyển ứng dụng, giá trị của thông báo đẩy và mức độ khác biệt giữa Native App với PWA.

Khảo sát có mẫu nghiêng về sinh viên và nhóm tuổi 18–22; câu trả lời về ý định không chứng minh hành vi thực tế. Vì vậy, các kết quả trên chỉ hỗ trợ việc hình thành giả thuyết, không đủ để kết luận người dùng chắc chắn cần Native App.

## 2. Nature of the user task

Nép đề xuất một quy trình khám phá gắn với địa điểm thực tế:

1. Xem bản đồ và phát hiện Gems.
2. Chọn một điểm và quyết định có nên tiếp cận.
3. Di chuyển đến khu vực được chỉ định.
4. Kiểm tra vị trí và mở khóa nội dung trong khoảng 15–20 m.
5. Đánh giá nội dung hoặc để lại lời nhắn.

Nhiệm vụ này khác với một ứng dụng chỉ hiển thị thông tin địa điểm. Giá trị của Nép phụ thuộc vào việc kết nối liên tục giữa trạng thái số (vị trí của Gem, trạng thái mở khóa, nội dung và đánh giá) với hành động vật lý (di chuyển đến điểm thực tế).

Vì vậy, nền tảng cần hỗ trợ ba yêu cầu quan trọng: **định vị đủ tin cậy tại hiện trường, tương tác thuận tiện trong các phiên ngắn và khả năng duy trì trạng thái của hành trình khám phá**. Native App có cơ sở để được xem xét ưu tiên nếu thử nghiệm chứng minh rằng những yêu cầu này vượt quá khả năng đáp ứng thực tế của mobile web/PWA.

## 3. Why mobile is necessary for the core experience

### 3.1. Mobility and continuity between digital and physical activity

Điện thoại có thể theo người dùng trong các hoạt động thường ngày như đi học, đi làm, đi bộ hoặc gặp bạn bè. Người dùng có thể phát hiện một Gem, đi đến đó và mở khóa nội dung trên cùng thiết bị. Desktop web không phù hợp bằng cho luồng sử dụng tại hiện trường vì người dùng không thường mang máy tính theo khi đi bộ khám phá.

Đây là lý do mạnh để chọn **mobile-first**, nhưng chưa tự nó chứng minh cần native: mobile web/PWA cũng chạy trên điện thoại và có thể kiểm chứng luồng khám phá cơ bản.

### 3.2. Location is part of the product logic

Định vị không chỉ là một tiện ích bổ sung. Nó quyết định liệu người dùng có thể mở khóa Gem hay không. Khoảng cách mở khóa 15–20 m và radar cận cảnh 50–100 m đặt ra yêu cầu phải xử lý vị trí, sai số và trạng thái định vị một cách minh bạch.

Native App có thể tích hợp trực tiếp hơn với API định vị của hệ điều hành và cho phép kiểm soát chi tiết hơn đối với thời điểm lấy vị trí, quyền truy cập và vòng đời ứng dụng. Tuy nhiên, native không bảo đảm GPS chính xác hơn trong mọi điều kiện: nhà cao tầng, môi trường trong nhà, vật cản và phần cứng thiết bị vẫn có thể gây sai số. Do đó, lợi thế native cần được chứng minh bằng tỷ lệ mở khóa thành công, độ trễ và tỷ lệ lỗi trong thử nghiệm so sánh, không chỉ bằng tuyên bố kỹ thuật.

### 3.3. Repeated, short interactions during one outing

**Giả định thiết kế A1:** trong một chuyến khám phá, người dùng có thể mở Nép nhiều lần để xem Gems, kiểm tra khoảng cách, mở khóa và đánh giá nội dung.

Nếu giả định này đúng, độ thuận tiện khi khởi chạy lại, duy trì trạng thái và chuyển giữa các tác vụ trở nên quan trọng. Native App có thể tạo trải nghiệm tích hợp và nhất quán hơn trên thiết bị, đặc biệt khi người dùng quay lại ứng dụng nhiều lần trong ngày. Tuy nhiên, đây là giả thuyết về hành vi cần được kiểm chứng bằng dữ liệu phiên sử dụng; không thể suy ra chỉ từ mô tả tính năng.

### 3.4. Operating-system integration as a conditional advantage

**Giả định thiết kế A2:** trong các thử nghiệm thực tế, người dùng có thể chuyển sang ứng dụng bản đồ, nhắn tin hoặc màn hình khác rồi quay lại Nép khi đang tìm một Gem.

Nếu việc chuyển ứng dụng làm gián đoạn trạng thái, tăng độ trễ hoặc gây lỗi cho luồng định vị, Native App có thể có lợi thế nhờ khả năng tích hợp sâu hơn với vòng đời ứng dụng và API của hệ điều hành. Mức độ lợi thế thực tế còn phụ thuộc vào hệ điều hành, phiên bản trình duyệt, quyền người dùng và cách triển khai.

Không nên mặc định rằng Nép cần theo dõi vị trí nền. Dữ liệu khảo sát hiện có cho thấy 52/70 người chỉ chấp nhận chia sẻ vị trí khi ứng dụng đang mở. Vì vậy, thiết kế ban đầu nên ưu tiên định vị ở foreground. Chỉ xem xét định vị nền nếu một tác vụ đã được xác định rõ và thử nghiệm chứng minh rằng không thể đáp ứng tốt bằng cách lấy vị trí khi ứng dụng đang hoạt động.

### 3.5. Potential for timely, opt-in re-engagement

**Giả định thiết kế A3:** khi mật độ Gems đủ cao, người dùng có thể có lợi từ thông báo về nội dung mới hoặc hoạt động khám phá gần khu vực họ quan tâm.

Native App hỗ trợ cơ chế thông báo đẩy tích hợp với hệ điều hành, có thể hữu ích cho sản phẩm có nội dung thay đổi theo thời gian. Tuy nhiên, Nép chưa có bằng chứng cho thấy thông báo làm tăng giữ chân người dùng; điểm khảo sát về việc nội dung hết hạn sau 24 giờ khiến người dùng mở ứng dụng thường xuyên chỉ đạt trung bình 2,94/5. Vì vậy, thông báo không nên được dùng làm luận cứ cốt lõi để chọn native. Nếu được thử nghiệm, thông báo phải có sự đồng ý của người dùng, tần suất kiểm soát được và chỉ gửi khi có giá trị rõ ràng.

## 4. Why Native App may be preferable to mobile web/PWA

| Tiêu chí | Mobile web/PWA | Native App | Ý nghĩa đối với Nép |
|---|---|---|---|
| Rào cản tiếp cận ban đầu | Có thể mở qua liên kết, thường ít bước hơn trước khi dùng thử. | Cần cài đặt và cấp quyền, tạo thêm bước trước trải nghiệm đầu tiên. | PWA có lợi cho khám phá thử; native cần tạo đủ giá trị để bù rào cản cài đặt. |
| Định vị khi ứng dụng đang mở | Có thể hỗ trợ định vị qua trình duyệt, tùy quyền và nền tảng. | Tích hợp trực tiếp với API định vị của hệ điều hành. | Cần so sánh tỷ lệ mở khóa, độ trễ và lỗi thực tế; không mặc định native chính xác hơn. |
| Hành vi khi chuyển ứng dụng hoặc chạy nền | Có thể bị giới hạn bởi trình duyệt, hệ điều hành và vòng đời trang. | Có thêm lựa chọn tích hợp vòng đời ứng dụng và các API nền được hệ điều hành cho phép. | Có thể quan trọng nếu luồng tìm Gem cần tiếp tục khi người dùng chuyển tác vụ; phải kiểm chứng và tôn trọng quyền riêng tư. |
| Thông báo | Khả năng và hành vi khác nhau theo trình duyệt, thiết bị và nền tảng. | Có cơ chế thông báo đẩy tích hợp hơn với hệ điều hành. | Chỉ là lợi thế nếu thông báo tạo giá trị và người dùng chủ động đồng ý nhận. |
| Lưu trữ cục bộ và khôi phục trạng thái | Có thể dùng cache và lưu trữ web, nhưng bị giới hạn theo trình duyệt/chính sách hệ thống. | Có thể kiểm soát lưu trữ cục bộ và khôi phục trạng thái sâu hơn theo thiết kế. | Có thể giúp duy trì tiến trình khám phá khi mạng không ổn định; không thay thế được kết nối cần thiết hoặc giải quyết GPS yếu. |
| Chi phí phát triển và bảo trì | Thường phù hợp để thử nghiệm nhanh trên nhiều thiết bị bằng một triển khai web. | Có thể cần đội ngũ, quy trình phát hành và kiểm thử riêng theo nền tảng. | Native chỉ hợp lý nếu cải thiện các chỉ số trọng yếu đủ để bù chi phí và công sức duy trì. |
| Khả năng lặp lại hành trình | Có thể đáp ứng các tác vụ cơ bản trên trình duyệt. | Có thể mang lại trải nghiệm nhất quán hơn khi dùng thường xuyên và tích hợp với hệ điều hành. | Cần kiểm tra tần suất sử dụng thật và các điểm ma sát trước khi kết luận. |

**Luận điểm đề xuất:** Nép có cơ sở để chọn mobile-first ngay từ đầu. Native App có thể là lựa chọn ưu tiên nếu sản phẩm được xác định là trải nghiệm khám phá lặp lại tại hiện trường, và nếu thử nghiệm cho thấy PWA gây ra giới hạn đáng kể về độ tin cậy của luồng định vị, duy trì trạng thái hoặc tích hợp hệ điều hành. Nếu PWA đáp ứng tốt các tác vụ cốt lõi, native chưa chắc là phương án hiệu quả hơn ở giai đoạn kiểm chứng ban đầu.

## 5. Assumptions register

| Mã | Giả định | Mức độ hiện tại | Bằng chứng cần thu thập | Hệ quả nếu sai |
|---|---|---|---|---|
| A1 | Người dùng mở Nép nhiều lần trong một chuyến đi để tìm và mở khóa nhiều Gems. | Giả thuyết, chưa xác nhận. | Quan sát thử nghiệm thực địa; số Gems được xem/mở khóa mỗi phiên; số lần quay lại. | Lợi ích của trải nghiệm native lặp lại có thể thấp hơn dự kiến. |
| A2 | Chuyển ứng dụng hoặc khóa màn hình là tình huống phổ biến và có thể làm gián đoạn tác vụ. | Giả thuyết, chưa xác nhận. | Kiểm thử tác vụ có chuyển ứng dụng; ghi nhận mất trạng thái, lỗi và thời gian hoàn thành trên PWA và native. | Không cần ưu tiên các năng lực vòng đời ứng dụng nâng cao. |
| A3 | Thông báo về Gems mới có thể tạo thêm giá trị sử dụng. | Giả thuyết yếu; khảo sát chưa xác nhận rõ động lực mở ứng dụng thường xuyên. | Thử nghiệm thông báo tự nguyện; tỷ lệ mở, tắt thông báo, phản hồi gây phiền và giữ chân. | Không nên đầu tư vào thông báo như một lý do chọn native. |
| A4 | Native cải thiện đủ rõ độ tin cậy hoặc độ trễ của luồng mở khóa so với PWA. | Chưa xác nhận; phụ thuộc triển khai và thiết bị. | Thử nghiệm so sánh cùng thiết bị, cùng điểm và cùng điều kiện; đo tỷ lệ mở khóa, độ trễ và lỗi. | PWA có thể là lựa chọn tốt hơn về chi phí và tốc độ thử nghiệm. |
| A5 | Giá trị của khám phá đủ lớn để người dùng chấp nhận cài app và cấp quyền vị trí. | Chưa xác nhận; khảo sát cho thấy có quan tâm nhưng mẫu bị lệch về người trẻ/sinh viên. | Funnel từ tiếp cận đến cài đặt, cấp quyền, đi đến Gem và mở khóa thành công. | Rào cản cài đặt có thể làm giảm mạnh số người dùng mới; nên ưu tiên web/PWA hoặc mô hình kết hợp. |

## 6. Risks and design implications

| Rủi ro | Tác động tiềm năng | Hướng xử lý |
|---|---|---|
| Sai số GPS hoặc định vị không ổn định | Người dùng đã đến điểm nhưng không mở khóa được. | Thử nghiệm ngoài trời và gần công trình; hiển thị trạng thái định vị; cho phép thử lại; xác định rõ cách xử lý sai số. |
| Quyền riêng tư và từ chối quyền vị trí | Người dùng bỏ cuộc hoặc lo ngại bị theo dõi. | Giải thích mục đích, thời điểm và phạm vi dùng vị trí; ưu tiên foreground; không yêu cầu quyền nền nếu chưa cần. |
| Pin và dữ liệu di động | Theo dõi liên tục hoặc tải bản đồ thường xuyên có thể tăng mức tiêu thụ. | Lấy vị trí khi cần, hạn chế polling, đo pin/dữ liệu trong thử nghiệm. |
| Kết nối không ổn định | Bản đồ hoặc nội dung không tải được. | Thiết kế trạng thái lỗi rõ ràng; xem xét cache phù hợp; không hứa hẹn offline đầy đủ khi chưa kiểm thử. |
| Cài đặt tạo ma sát | Người dùng mới không muốn cài ứng dụng chỉ để thử một Gem. | Đo tỷ lệ bỏ cuộc trước và sau cài đặt; cân nhắc liên kết web giới thiệu hoặc trải nghiệm thử có giới hạn. |
| An toàn khi khám phá | Người dùng có thể bị dẫn đến vị trí riêng tư, khó tiếp cận hoặc không an toàn. | Chỉ thử nghiệm ở điểm công khai, dễ tiếp cận; cung cấp báo cáo/loại bỏ điểm; tránh khuyến khích thao tác màn hình khi đang đi bộ. |
| Chi phí native quá cao so với bằng chứng | Nguồn lực bị tiêu hao trước khi xác nhận nhu cầu. | Đặt ngưỡng ra quyết định và tiêu chí so sánh với PWA trước khi đầu tư mở rộng. |

## 7. Validation plan and decision criteria

Để xác định Native App có thực sự tốt hơn mobile web/PWA cho Nép, nên thực hiện thử nghiệm so sánh trên cùng nhóm thiết bị và các địa điểm tương đồng. Cần kiểm soát khác biệt về mạng, quyền vị trí và điều kiện môi trường để tránh quy mọi lỗi cho nền tảng.

Các chỉ số tối thiểu:

- Tỷ lệ người dùng cấp quyền vị trí.
- Tỷ lệ hoàn thành luồng từ chọn Gem đến mở khóa.
- Tỷ lệ mở khóa thất bại khi người dùng đã đến gần điểm.
- Thời gian từ lúc chọn Gem đến lúc mở khóa.
- Tỷ lệ bỏ cuộc ở bước truy cập, cài đặt và cấp quyền.
- Số lần mất trạng thái khi chuyển ứng dụng hoặc khóa màn hình.
- Mức tiêu thụ pin/dữ liệu trong một phiên khám phá.
- Mức độ sẵn sàng tiếp tục sử dụng và phản hồi về quyền riêng tư/an toàn.

Có thể xác định trước một **ngưỡng quyết định nội bộ** để tránh lựa chọn nền tảng theo cảm tính. Ví dụ, nhóm dự án có thể chỉ ưu tiên Native App nếu thử nghiệm cho thấy nó cải thiện đáng kể tỷ lệ hoàn thành hoặc giảm lỗi/độ trễ của tác vụ cốt lõi, trong khi tỷ lệ bỏ cuộc vì cài đặt không vượt quá mức nhóm chấp nhận. Các ngưỡng số cụ thể phải được nhóm đặt trước khi thử nghiệm; không nên gán chúng thành kết quả khảo sát khi chưa có dữ liệu.

## 8. Recommendation

Khuyến nghị định hướng là **Native-first có điều kiện**, không phải native bằng mọi giá.

Lập luận ủng hộ native mạnh nhất khi Nép được xem là một trải nghiệm khám phá tại hiện trường, trong đó định vị, duy trì trạng thái và tương tác lặp lại là các thành phần quan trọng của nhiệm vụ. Native cung cấp nhiều lựa chọn tích hợp hệ điều hành hơn và có thể giúp kiểm soát trải nghiệm tốt hơn khi người dùng chuyển ứng dụng hoặc quay lại trong hành trình. Những lợi ích này có ý nghĩa nếu chúng cải thiện được các chỉ số hoàn thành nhiệm vụ trong thử nghiệm.

Tuy nhiên, bằng chứng hiện tại mới hỗ trợ mạnh cho lựa chọn **mobile-first**, chưa chứng minh đầy đủ rằng native vượt trội PWA. Do đó, quyết định cuối cùng nên dựa trên thử nghiệm so sánh. Nếu nhóm cần chứng minh tính khả thi của ý tưởng với chi phí thấp, PWA vẫn là phương án thử nghiệm hợp lý; nếu yêu cầu về định vị, vòng đời ứng dụng hoặc tích hợp hệ điều hành được xác nhận là giới hạn thực tế, Native App trở thành lựa chọn có cơ sở hơn.

## 9. Document status

| Thuộc tính | Giá trị |
|---|---|
| Tài liệu | Mobile Product Rationale |
| Sản phẩm | Nép |
| Trạng thái | Draft — Native-first hypothesis |
| Quyết định đang đánh giá | Native App có tạo lợi thế thực nghiệm đủ lớn so với mobile web/PWA không? |
