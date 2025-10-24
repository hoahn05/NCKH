## Tìm hiểu về Open Source Data Loss Prevention 
### Tổng quan về DLP 
- Data Loss Prevention (DLP) hay còn gọi là giải pháp phòng chống thất thoát dữ liệu.
- DLP là một bộ giải pháp kết hợp giữa công cụ phần mềm và các quy định/ quy trình.
- DLP tập trung vào việc **phát hiện và ngăn chặn** việc mất mát, rò rỉ hoặc lạm dụng dữ liệu.
- Mục tiêu chính của DLP là bảo vệ dữ liệu nhạy cảm khỏi bị đánh cắp. trích xuất hoặc phá hủy không mong muốn nhằm đảm bảo tài sản dữ liệu của tổ chức, doanh nghiệp không bị đánh cắp, rò rỉ hoặc sử dụng sai mục đích một cách vô tình hoặc cố ý bởi người dùng.
- Các hệ thống DLP hoạt động bằng cách xem xét nội dung và ngữ cảnh của dữ liệu trong ba trạng thái:

  + **Dữ liệu đang di chuyển (Data in motion)**: Dữ liệu được truyền qua mạng, qua các ứng dụng nhắn tin như email và tin nhắn tức thời.
  + **Dữ liệu đang được sử dụng (Data in use)**: Dữ liệu trên thiết bị điểm cuối được quản lý
  + **Dữ liệu tĩnh (Data at rest)**: Dữ liệu được lưu trữ trên các máy chủ tệp cục bộ hoặc trong các ứng dụng/dịch vụ lưu trữ đám mây.

#### Các Tính năng và Khả năng Cốt lõi của DLP
 - Một hệ thống DLP thường có các tính năng sau :

    + Phát hiện và Phân loại Dữ liệu: Khả năng phát hiện và kiểm soát tất cả dữ liệu tĩnh là cốt lõi. Hệ thống nên tự động phân loại và áp dụng nhãn nhạy cảm cho các tệp.
    + Quét trên nhiều hệ thống: DLP có thể quét các hệ thống như máy trạm, cơ sở dữ liệu và lưu trữ đám mây để tìm thông tin nhạy cảm.
    + Ngăn chặn Exfiltration và Khắc phục Tức thì: Đây là một chức năng DLP quan trọng giúp giảm thiểu rủi ro trộm cắp và rò rỉ dữ liệu. Giải pháp phải có khả năng hành động và khắc phục ngay lập tức (ví dụ: thay thế, thay đổi, làm sạch hoặc xóa dữ liệu).
    + Kiểm soát Truy cập và Giám sát Hoạt động Người dùng: Kiểm soát truy cập dựa trên vai trò (Role-based access control) là thành phần thiết yếu. Theo dõi danh tính và vai trò của người dùng đối với các chính sách chi tiết giúp ngăn chặn các mối đe dọa nội bộ, chẳng hạn như chuyển tệp không tuân thủ
    + Hỗ trợ Tuân thủ: Các công cụ DLP thường cung cấp nhật ký kiểm toán chi tiết giúp việc báo cáo tuân thủ trở nên đơn giản
    + Kiểm soát Thiết bị: Kiểm soát chi tiết các cổng USB và các thiết bị ngoại vi được kết nối.
    + Mã hóa Bắt buộc: Thực thi mã hóa và quản lý để bảo mật các thiết bị lưu trữ USB
    + Tích hợp: DLP cần tích hợp tốt với các công cụ an ninh khác như nền tảng Quản lý Thông tin và Sự kiện Bảo mật (SIEM) (ví dụ: Splunk, QRadar) để tổng hợp cảnh báo, Tường lửa (để quét dữ liệu được lưu trữ trong hệ thống trong khi tường lửa xử lý lưu lượng vào/ra), và các dịch vụ đám mây.
#### Tầm quan trọng của DLP
- DLP là một phương pháp cốt lõi để tăng cường bảo mật thông tin và bảo vệ thông tin công ty khỏi các vi phạm dữ liệu bằng cách ngăn chặn người dùng cuối di chuyển dữ liệu nhạy cảm ra ngoài mạng lưới. Chính vì vậy nó có tầm quan trong trong hệ thống của tổ chức với nhiều lý do:

 + Tuân thủ quy định: Các luật và tiêu chuẩn như GDPR, HIPAA, và PCI DSS yêu cầu các doanh nghiệp phải xử lý dữ liệu một cách có trách nhiệm. DLP là bước cơ bản đầu tiên để đáp ứng các tiêu chí tuân thủ này.
 + Chi phí Vi phạm Dữ liệu: Một vụ vi phạm dữ liệu có thể gây ra thiệt hại nghiêm trọng cho các công ty khởi nghiệp và doanh nghiệp nhỏ, bao gồm tiền phạt, kiện tụng và tổn hại danh tiếng
 + Bảo vệ Tài sản Quan trọng: DLP giúp xác định và bảo vệ các tài sản thông tin quan trọng như bí mật thương mại, thông tin tài chính, danh sách khách hàng, và Tài sản Trí tuệ (IP) như mã nguồn hoặc bản thiết kế sản phẩm
 + Giảm thiểu Mối đe dọa Nội bộ: DLP giúp đảm bảo an ninh chống lại các cuộc tấn công nội bộ, dù là cố ý hay vô ý.
 + Bảo vệ Dữ liệu Điểm cuối: DLP giúp bảo vệ dữ liệu được lưu trữ trên các thiết bị điểm cuối như laptop và thiết bị di động, vốn có nguy cơ bị mất hoặc đánh cắp cao.

- Các tổ chức cần thiết DLP là các Startup/SME để giảm thiểu rủi ro thiệt hại lớn, các tỏ chức xử lý dữ liệu, thông tin tài chính, tài sản trí tuệ. 

#### Các Giải pháp DLP 
- Thị trường DLP cung cấp cả giải pháp nguồn mở (miễn phí) và thương mại (có phí).
- So sánh tương đối giữa hai giải pháp nguồn mở và thương mại có sự khác nhau rõ rệt tùy vào mục đích sử dụng của doanh nghiệp.

|Đặc điểm|DLP Nguồn Mở|DLP Thương mại|
|--------|------------|--------------|
|Chi phí|Không có chi phí trả trước (miễn phí)|Yêu cầu phí cấp phép ban đầu và liên tục|
|Tính năng & Bảo mật|Cung cấp các tính năng bảo mật cơ bản. Thường dựa chủ yếu vào biểu thức chính quy (regex) để quét nội dung. Độ bảo mật phụ thuộc vào sự tham gia tích cực của cộng đồng người dùng.|Thường cung cấp các tính năng bảo mật toàn diện hơn ngay lập tức, bao gồm các khả năng phát hiện nâng cao (như fingerprinting, phân tích ngữ cảnh/nội dung)|
|Linh hoạt & Tùy chỉnh|Linh hoạt cao, cho phép đội ngũ bảo mật sửa đổi mã nguồn để đáp ứng các yêu cầu bảo mật cụ thể.|Thường ít linh hoạt hơn về việc tùy chỉnh mã nguồn, nhưng đi kèm với các cấu hình dựng sẵn thân thiện với người dùng để triển khai nhanh chóng|
|Triển khai & Hỗ trợ|Yêu cầu chuyên môn IT đáng kể để tùy chỉnh và bảo trì, có thể làm tăng tổng chi phí sở hữu. Hỗ trợ có thể không tức thì.|Bao gồm hỗ trợ từ nhà cung cấp cho quản lý sự cố, cập nhật và khắc phục sự cố. Có thể triển khai nhanh chóng (ví dụ: Endpoint Protector có thể sẵn sàng trong 30 phút)|
|Đối tượng phù hợp|Các doanh nghiệp nhỏ và vừa (SMEs) hoặc các tổ chức có chuyên môn kỹ thuật cao, tìm kiếm giải pháp giá cả phải chăng.|Các doanh nghiệp lớn yêu cầu mức độ bảo vệ nghiêm ngặt, khả năng mở rộng và hỗ trợ nhà cung cấp.|
|Đại diện của DLP|OpenDLP, MyDLP| Endpoint Protector, Symantec|

- **OpenDLP** là một ví dụ nổi bật về giải pháp DLP nguồn mở. Nó được thiết kế là một công cụ nhẹ, tập trung vào việc quét, định vị và bảo mật dữ liệu nhạy cảm, sử dụng kiến trúc dựa trên agent, được quản lý tập trung và phân phối rộng rãi.
- Các giải pháp DLP nguồn mở khác có thể được cấu hình cho các tác vụ DLP bao gồm:

  + Security Onion: Phân phối Linux cho phát hiện xâm nhaapk IDS, có thể cấu hình cho DLP bằng cách sử dụng khả năng Logging. Chủ yếu phát hiện, không ngăn chặn trực tiếp.
  + Snort: Hệ thống ngăn chặn xâm nhập mạng IPS, phân tích traffic và packet logging thời gian thực, có thể viết Custom Rules để phát hiện PII.
  + Các công cụ hỗ trợ khác: Wazuh, ModSecurity, OSSEC, ELK Stack.

### Open Source Data Loss Prevention. 
