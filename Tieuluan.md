# TÊN ĐỀ TÀI

**PHÂN TÍCH, THIẾT KẾ VÀ TRIỂN KHAI HỆ THỐNG AIoT PHÂN TÁN DỰA TRÊN ESP32, WEB SERVER VÀ CƠ SỞ DỮ LIỆU SQL**

---

## THÔNG TIN LUẬN VĂN

- Sinh viên thực hiện: ...
- Mã số sinh viên: ...
- Lớp: ...
- Khoa/Bộ môn: ...
- Giảng viên hướng dẫn: ...
- Trường: ...
- Năm thực hiện: 2026

---

## LỜI CAM ĐOAN

... 

## LỜI CẢM ƠN

... 

## TÓM TẮT ĐỀ TÀI

... 

## ABSTRACT

... 

## DANH MỤC TỪ VIẾT TẮT

| Từ viết tắt | Diễn giải |
|---|---|
| AI | Artificial Intelligence |
| AIoT | Artificial Intelligence of Things |
| API | Application Programming Interface |
| CNN | Convolutional Neural Network |
| Edge AI | Trí tuệ nhân tạo tại biên |
| GPIO | General Purpose Input/Output |
| HTTP | HyperText Transfer Protocol |
| JWT | JSON Web Token |
| MCU | Microcontroller Unit |
| REST | Representational State Transfer |
| SQL | Structured Query Language |
| TFLite | TensorFlow Lite |
| TFLite Micro | TensorFlow Lite for Microcontrollers |
| WebSocket | Giao thức truyền dữ liệu hai chiều thời gian thực |

## DANH MỤC HÌNH VẼ

... 

## DANH MỤC BẢNG BIỂU

... 

## MỤC LỤC

1. CHƯƠNG 1: TỔNG QUAN
2. CHƯƠNG 2: CƠ SỞ LÝ THUYẾT
3. CHƯƠNG 3: PHÂN TÍCH HỆ THỐNG
4. CHƯƠNG 4: THIẾT KẾ KIẾN TRÚC
5. CHƯƠNG 5: TRIỂN KHAI
6. CHƯƠNG 6: THỬ NGHIỆM VÀ ĐÁNH GIÁ
7. CHƯƠNG 7: KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN
8. TÀI LIỆU THAM KHẢO
9. PHỤ LỤC

---

# CHƯƠNG 1: TỔNG QUAN

## 1.1. Bối cảnh hình thành đề tài

Trong khoảng một thập niên trở lại đây, Internet of Things đã chuyển từ giai đoạn kết nối thiết bị đơn lẻ sang giai đoạn hình thành các nền tảng số có khả năng giám sát, điều khiển và tối ưu vận hành theo thời gian thực. Nếu ở thế hệ đầu của IoT, nhiệm vụ trọng tâm chỉ là thu nhận dữ liệu cảm biến và truyền dữ liệu đó về máy chủ trung tâm, thì ở thế hệ hiện nay, hệ thống được kỳ vọng phải thực hiện đồng thời nhiều yêu cầu hơn: duy trì kết nối ổn định với số lượng thiết bị tăng dần, hỗ trợ điều khiển hai chiều gần thời gian thực, lưu trữ dữ liệu lịch sử có cấu trúc, đảm bảo bảo mật danh tính giữa người dùng và thiết bị, và đặc biệt là chuẩn bị nền tảng để tích hợp trí tuệ nhân tạo tại lớp biên. Khi những yêu cầu này cùng xuất hiện, bài toán không còn là bài toán “thiết bị gửi dữ liệu lên server” theo nghĩa đơn giản, mà trở thành bài toán kiến trúc hệ thống phân tán có ràng buộc chặt chẽ giữa nhúng, mạng, web và dữ liệu.

Trong thực tế, nhiều mô hình giám sát thiết bị thông minh tại phòng thí nghiệm, nhà thông minh, nhà màng, xưởng sản xuất quy mô nhỏ hoặc mô hình đào tạo đại học thường được xây dựng theo hướng nhanh, chủ yếu tập trung vào việc kết nối ESP32 với WiFi, sau đó dùng một giao diện web để xem trạng thái hoặc bật tắt một relay. Cách tiếp cận này phù hợp ở giai đoạn chứng minh ý tưởng, nhưng khi triển khai nghiêm túc sẽ bộc lộ hàng loạt vấn đề. Thứ nhất, kiến trúc không phân lớp rõ ràng sẽ làm cho giao diện, nghiệp vụ và lưu trữ phụ thuộc lẫn nhau; khi thay đổi một thành phần sẽ phát sinh lỗi dây chuyền. Thứ hai, nếu không có cơ chế xác thực độc lập giữa người dùng và thiết bị, hệ thống rất dễ bị lẫn lộn phạm vi quyền truy cập. Thứ ba, nếu dữ liệu cảm biến chỉ được truyền và hiển thị mà không được tổ chức thành luồng dữ liệu có ý nghĩa, hệ thống sẽ khó mở rộng sang phân tích, dự báo hoặc phát hiện bất thường.

Đề tài này được hình thành từ một hệ thống đang tồn tại ở mức triển khai thực tế, không phải từ một mô hình giả định thuần lý thuyết. Trong hệ thống đó, giao diện người dùng được xây dựng bằng React và TypeScript; backend sử dụng NestJS với TypeORM để cung cấp REST API và kênh WebSocket thời gian thực; cơ sở dữ liệu là PostgreSQL chạy trong Docker; thiết bị nhúng sử dụng ESP32 và firmware C++ để kết nối WiFi, nhận cấu hình chân, gửi trạng thái GPIO và phản hồi lệnh điều khiển. Các thành phần này tạo thành một hệ thống nhất quán với các lớp chức năng đã phân định tương đối rõ: lớp trình bày, lớp dịch vụ, lớp lưu trữ dữ liệu và lớp edge device.

Điểm xuất phát của luận văn vì vậy mang tính thực tiễn cao. Thay vì xây dựng một đề tài theo kiểu mô tả tổng quát về IoT, luận văn tập trung phân tích một nền tảng đang vận hành với các chức năng cụ thể như đăng ký người dùng, đăng nhập bằng JWT, tạo thiết bị, sinh device key, cấu hình các chân GPIO cho từng thiết bị, điều khiển chân output từ web, đọc trạng thái số và giá trị analog, đồng bộ trạng thái thiết bị online hoặc offline, lưu lịch sử dữ liệu cảm biến và hiển thị theo thời gian thực. Từ nền tảng này, đề tài tiếp tục mở rộng theo hướng AIoT, tức kết hợp cơ chế xử lý thông minh tại biên nhằm nâng cao tính tự chủ của thiết bị, giảm phụ thuộc vào cloud và giảm độ trễ phản ứng của hệ thống.

Sự hội tụ giữa IoT và AI hiện nay được xem là xu hướng tất yếu. Trong mô hình IoT truyền thống, toàn bộ dữ liệu thường được đẩy về backend để xử lý tập trung. Tuy nhiên, khi số lượng cảm biến tăng lên, chu kỳ lấy mẫu dày hơn và yêu cầu phản ứng nhanh hơn, cách tiếp cận cloud-centric trở nên kém hiệu quả vì tiêu tốn băng thông, tăng chi phí lưu trữ và kéo dài thời gian phản hồi. Với các bài toán như phát hiện bất thường, nhận dạng trạng thái môi trường hoặc kích hoạt cảnh báo cục bộ, thiết bị biên cần có khả năng thực hiện suy luận ngay tại chỗ. Đây chính là lý do khiến Edge AI trở thành trục phát triển quan trọng của các hệ thống AIoT hiện đại.

Tuy nhiên, cần nhấn mạnh một cách khoa học rằng mã nguồn hiện tại của hệ thống mới hoàn thiện ở lớp IoT nền tảng, chưa chứa các tạo tác AI như mô hình TensorFlow Lite, thư viện TensorFlow Lite Micro hay pipeline huấn luyện trong repo. Do đó, trong luận văn này, phần AIoT không được trình bày như một tính năng đã hoàn thiện tuyệt đối trong mã nguồn, mà được xây dựng như một hướng triển khai có cơ sở vững chắc trên nền kiến trúc hiện hữu. Cách tiếp cận này phù hợp với tư duy nghiên cứu kỹ thuật: trước hết cần có một hạ tầng dữ liệu và giao tiếp ổn định, sau đó mới tích hợp mô hình AI ở lớp biên một cách có kiểm chứng.

Từ bối cảnh trên, đề tài có thể được phát biểu ngắn gọn là: nghiên cứu, phân tích, thiết kế và triển khai một hệ thống AIoT phân tán dựa trên ESP32, web frontend, backend NestJS và cơ sở dữ liệu SQL; trong đó phần IoT cốt lõi được xây dựng và kiểm chứng trên hệ thống thực tế, còn phần AI tại biên được đề xuất như một hướng mở rộng kỹ thuật dựa trên luồng dữ liệu cảm biến đã có. Việc lựa chọn một đề tài có chân đế thực tế như vậy giúp luận văn tránh được nhược điểm thường gặp là nói nhiều về công nghệ nhưng thiếu đối tượng triển khai cụ thể.

## 1.2. Tính cấp thiết của đề tài

Tính cấp thiết của đề tài thể hiện trước hết ở nhu cầu số hóa các hệ thống giám sát và điều khiển phân tán quy mô nhỏ và trung bình. Trong các môi trường vận hành như phòng thiết bị, khu thử nghiệm, nhà thông minh, nông nghiệp công nghệ cao hay hệ thống cảnh báo cục bộ, người vận hành thường cần theo dõi thiết bị từ xa, kiểm tra trạng thái online hoặc offline, xem giá trị cảm biến và tác động lên cơ cấu chấp hành ngay khi cần thiết. Nếu không có một nền tảng tập trung cho giao diện, xác thực, cơ sở dữ liệu và đồng bộ thời gian thực, việc quản lý thiết bị trở nên rời rạc, phụ thuộc vào từng chương trình đơn lẻ và rất khó mở rộng.

Thứ hai, tính cấp thiết còn đến từ yêu cầu điều khiển gần thời gian thực. Trong hệ thống đang triển khai, người dùng truy cập giao diện web để điều khiển trực tiếp các chân GPIO được cấu hình là output trên thiết bị ESP32. Khi lệnh bật hoặc tắt được gửi từ UI, backend phải xác minh quyền sở hữu thiết bị, ghi lại trạng thái mới, chuyển lệnh xuống đúng thiết bị qua WebSocket và phát lại trạng thái tới các phiên web đang theo dõi thiết bị đó. Toàn bộ chuỗi thao tác này phải diễn ra với độ trễ thấp, nếu không trải nghiệm điều khiển sẽ không còn phù hợp với các ứng dụng thực tế. Nhu cầu này đặt ra yêu cầu nghiêm túc đối với kiến trúc WebSocket, tổ chức service backend và cách lưu trạng thái hiện thời trong cơ sở dữ liệu.

Thứ ba, dữ liệu cảm biến liên tục tạo ra nhu cầu lưu trữ và phân tích có cấu trúc. Từ góc nhìn triển khai, ESP32 đọc dữ liệu theo chu kỳ khoảng một giây và gửi lên server. Backend vừa lưu trạng thái mới nhất của chân vào bảng pin_states, vừa ghi lại lịch sử analog vào bảng sensor_history nhằm phục vụ truy vấn biểu đồ. Chính cơ chế lưu trữ song tầng này phản ánh một yêu cầu kỹ thuật rất thực tế: hệ thống cần vừa có trạng thái tức thời để phản hồi nhanh, vừa có dữ liệu lịch sử để phân tích xu hướng. Khi bài toán tiến tới AIoT, chính dữ liệu lịch sử này sẽ là đầu vào quan trọng cho các bước làm sạch, gán nhãn, trích chọn đặc trưng và huấn luyện mô hình.

Thứ tư, hệ thống phân tán chỉ có ý nghĩa khi đi cùng cơ chế bảo mật phù hợp. Trong mã nguồn hiện có, người dùng web được xác thực bằng JWT, còn thiết bị ESP32 được nhận diện bằng device key dài 64 ký tự hex. Việc tách biệt hai miền xác thực này rất quan trọng. Nếu thiết bị và người dùng dùng chung một loại danh tính hoặc cùng chia sẻ một cơ chế xác thực không tách lớp, rủi ro giả mạo thiết bị hoặc truy cập sai phạm vi tài nguyên sẽ tăng lên đáng kể. Đây là một vấn đề có tính cấp thiết trong các hệ thống AIoT, bởi dữ liệu càng quan trọng thì yêu cầu đảm bảo tính toàn vẹn và xác minh nguồn phát sinh càng cao.

Thứ năm, xu hướng Edge AI làm cho những nền tảng IoT thuần giám sát trở nên chưa đủ. Trong nhiều trường hợp, gửi toàn bộ dữ liệu thô về server để xử lý là một cách làm dễ triển khai nhưng không tối ưu về độ trễ, băng thông và tính tự chủ. Nếu thiết bị có thể thực hiện một mức suy luận cục bộ, ví dụ nhận biết trạng thái bất thường, phân lớp tín hiệu hoặc đưa ra ngưỡng cảnh báo sơ cấp, hệ thống sẽ phản ứng nhanh hơn nhiều so với khi phải đưa toàn bộ dữ liệu về cloud rồi chờ kết quả trả về. Sự dịch chuyển từ IoT sang AIoT vì vậy không chỉ là xu hướng công nghệ, mà là yêu cầu tự nhiên của các hệ thống thông minh thời gian thực.

Cuối cùng, đề tài còn cấp thiết ở góc độ đào tạo và chuẩn hóa tri thức kỹ thuật. Nhiều đồ án chỉ dừng ở việc mô tả thành phần riêng lẻ, chẳng hạn “thiết kế web điều khiển ESP32” hoặc “dùng ESP32 đọc cảm biến”, trong khi thực tế triển khai đòi hỏi năng lực tích hợp xuyên suốt giữa frontend, backend, database và embedded. Việc phân tích một hệ thống hoàn chỉnh và trình bày nó dưới dạng luận văn học thuật giúp chuyển tri thức từ dạng kinh nghiệm lập trình phân tán sang dạng cấu trúc kiến thức có thể tái sử dụng, đánh giá và mở rộng. Điều này đặc biệt có giá trị đối với các sinh viên ngành kỹ thuật máy tính, điện tử viễn thông, công nghệ thông tin hoặc tự động hóa, những người cần một hình mẫu kiến trúc rõ ràng để phát triển các hệ thống AIoT quy mô thực tế.

## 1.3. Bài toán thực tế của hệ thống

Hệ thống được nghiên cứu trong đề tài này giải quyết bài toán quản lý và điều khiển từ xa các thiết bị ESP32 thông qua nền tảng web, đồng thời thu nhận và lưu trữ dữ liệu cảm biến phục vụ giám sát theo thời gian thực. Mỗi thiết bị ESP32 được xem như một nút edge có thể được gán cho một người dùng cụ thể, được cấu hình các chân I/O khác nhau và được theo dõi trạng thái hoạt động trong suốt vòng đời kết nối. Bài toán không chỉ là “bật tắt được một chân GPIO”, mà là xây dựng một cơ chế quản lý nhiều thiết bị, nhiều chân, nhiều loại dữ liệu và nhiều phiên truy cập người dùng trong một kiến trúc nhất quán.

Xét từ góc độ nghiệp vụ, hệ thống phải cho phép một người dùng tạo mới thiết bị từ dashboard. Ngay khi thiết bị được tạo, backend sinh một device key ngẫu nhiên có độ dài 64 ký tự hexa. Device key này là danh tính dành riêng cho thiết bị, được sao chép vào firmware ESP32 để thiết bị có thể xác thực với server qua WebSocket. Như vậy, bài toán thực tế ở lớp đầu tiên là quản trị vòng đời thiết bị: tạo thiết bị, lưu chủ sở hữu, cấp khóa thiết bị và ghi nhận thời điểm hoạt động gần nhất.

Ở lớp thứ hai, hệ thống phải hỗ trợ cấu hình chân phần cứng theo từng thiết bị. Người dùng từ trang điều khiển của thiết bị có thể thêm mới hoặc cập nhật cấu hình cho từng pin, trong đó mỗi pin có pinNumber, pinMode, pinType và nhãn mô tả. Về mặt mã nguồn, pinMode hỗ trợ các giá trị INPUT, OUTPUT, INPUT_PULLUP, INPUT_PULLDOWN và ANALOG; pinType hỗ trợ DIGITAL hoặc ANALOG. Sau khi cấu hình được lưu trong bảng pin_configs, backend phải phát thông tin này tới thiết bị đang online để firmware áp dụng cấu hình phần cứng tương ứng. Đây là một yêu cầu quan trọng vì nó thể hiện tính “cấu hình từ cloud xuống edge”, vốn là đặc trưng của hệ thống phân tán hiện đại.

Ở lớp thứ ba, hệ thống phải hỗ trợ điều khiển output từ xa. Khi người dùng bật hoặc tắt một output trên giao diện React, frontend gọi API POST /gpio/digital/write. Backend xác nhận người dùng có quyền thao tác trên thiết bị, kiểm tra pin đã được cấu hình là OUTPUT hay chưa, sau đó lưu trạng thái mới vào pin_states và phát lệnh gpio:write qua WebSocket tới thiết bị. Thiết bị nhận lệnh, thực hiện digitalWrite và gửi trạng thái ngược lại để đồng bộ lại giao diện. Chuỗi tác vụ này phản ánh bài toán điều khiển hai chiều có xác minh quyền, có lưu vết trạng thái và có phản hồi thời gian thực.

Ở lớp thứ tư, hệ thống phải hỗ trợ giám sát dữ liệu cảm biến. ESP32 định kỳ đọc trạng thái các chân đã cấu hình, với chu kỳ hiện tại khoảng một giây cho dữ liệu cảm biến và ba mươi giây cho heartbeat. Với dữ liệu số, hệ thống ghi nhận digitalValue. Với dữ liệu tương tự, hệ thống ghi analogValue vào pin_states như trạng thái hiện tại và đồng thời lưu một bản ghi value vào bảng sensor_history để phục vụ truy vấn theo khoảng thời gian. Khi backend nhận được dữ liệu mới, nó phát sự kiện pin:state và sensor:update cho các client đang theo dõi thiết bị đó. Đây là bài toán truyền dữ liệu từ edge lên server rồi từ server lên UI theo thời gian thực với hai đích khác nhau: lưu trữ có cấu trúc và hiển thị tức thì.

Ở lớp thứ năm, hệ thống phải giải quyết bài toán nhận diện tình trạng online hoặc offline của thiết bị. Trong mã nguồn, WebSocket gateway duy trì ánh xạ giữa socket và deviceId; khi thiết bị kết nối, server gọi updateHeartbeat, đánh dấu thiết bị online và phát sự kiện device:online. Khi socket thiết bị ngắt, server xóa ánh xạ, cập nhật isOnline về false và phát tiếp trạng thái offline. Từ góc nhìn nghiệp vụ, đây là thông tin rất quan trọng vì người dùng không thể tin cậy vào các lệnh điều khiển nếu không biết thiết bị hiện còn kết nối hay không.

Từ các phân tích trên có thể thấy bài toán thực tế của hệ thống gồm nhiều chiều đồng thời: quản trị danh tính người dùng, quản trị danh tính thiết bị, cấu hình phần cứng từ xa, điều khiển cơ cấu chấp hành, thu thập dữ liệu cảm biến, đồng bộ trạng thái theo thời gian thực và lưu trữ dữ liệu lịch sử để phục vụ phân tích sau này. Đây là một bài toán tích hợp tiêu biểu của AIoT, trong đó phần “AI” chưa xuất hiện trực tiếp dưới dạng mô hình trong repo nhưng toàn bộ tiền đề kỹ thuật cho AI đã có sẵn: dữ liệu cảm biến có cấu trúc, dữ liệu gắn với thiết bị và thời gian, khả năng phát lệnh xuống edge, và hạ tầng web để hiển thị kết quả suy luận trong tương lai.

## 1.4. Mục tiêu nghiên cứu

### 1.4.1. Mục tiêu tổng quát

Mục tiêu tổng quát của đề tài là xây dựng và hệ thống hóa một kiến trúc AIoT phân tán dựa trên ESP32, backend NestJS, cơ sở dữ liệu PostgreSQL và giao diện web React, trong đó hệ thống IoT lõi được triển khai và phân tích dựa trên mã nguồn thực tế, đồng thời đề xuất đầy đủ lộ trình mở rộng sang xử lý thông minh tại biên bằng mô hình TensorFlow Lite. Nói cách khác, luận văn hướng đến việc biến một hệ thống điều khiển và giám sát ESP32 qua web thành một đối tượng nghiên cứu hoàn chỉnh, có thể giải thích được từ tầng nghiệp vụ, dữ liệu, giao thức thời gian thực cho tới khả năng tiến hóa lên AIoT.

Mục tiêu tổng quát này bao hàm ba lớp ý nghĩa. Lớp thứ nhất là xây dựng được hệ thống nền tảng đáp ứng nhu cầu quản lý thiết bị và giám sát thời gian thực. Lớp thứ hai là phân tích và chuẩn hóa kiến trúc đó thành các thành phần có ràng buộc rõ ràng, bao gồm frontend, backend, database và firmware embedded. Lớp thứ ba là mở ra hướng nghiên cứu triển khai Edge AI trên chính luồng dữ liệu và hạ tầng giao tiếp của hệ thống, từ đó tạo ra giá trị học thuật vượt lên trên một bài thực hành IoT thông thường.

### 1.4.2. Mục tiêu cụ thể

Trên cơ sở mục tiêu tổng quát, đề tài đặt ra các mục tiêu cụ thể như sau.

Trước hết, đề tài phải khảo sát đầy đủ hệ thống hiện tại để xác định đúng vai trò của từng thành phần. Điều này bao gồm việc mô tả cơ chế xác thực người dùng bằng JWT, cơ chế nhận diện thiết bị bằng device key, phương thức tạo thiết bị và sinh khóa thiết bị, cách lưu cấu hình chân trong cơ sở dữ liệu và cách backend sử dụng WebSocket để phát cấu hình xuống ESP32.

Tiếp theo, đề tài phải làm rõ luồng dữ liệu đầu cuối của hệ thống. Cụ thể, luận văn cần giải thích được khi người dùng tương tác trên giao diện thì dữ liệu di chuyển qua những lớp nào, khi thiết bị gửi trạng thái cảm biến thì backend xử lý ra sao, dữ liệu nào được coi là trạng thái hiện thời và dữ liệu nào được lưu thành lịch sử. Đây là mục tiêu cốt lõi vì nếu không hiểu luồng dữ liệu, không thể thiết kế hay đánh giá một hệ thống AIoT một cách nghiêm túc.

Một mục tiêu quan trọng khác là chuẩn hóa thiết kế cơ sở dữ liệu quan hệ. Luận văn cần phân tích mô hình dữ liệu gồm users, devices, pin_configs, pin_states và sensor_history; chỉ ra quan hệ giữa các bảng, các ràng buộc toàn vẹn, các chỉ mục hỗ trợ truy vấn và cách từng bảng phục vụ các yêu cầu nghiệp vụ khác nhau. Trong bối cảnh dữ liệu cảm biến tăng liên tục, cách tổ chức dữ liệu quyết định trực tiếp đến hiệu năng truy vấn, khả năng tái sử dụng dữ liệu cho AI và chi phí mở rộng về sau.

Đề tài cũng đặt mục tiêu đánh giá kiến trúc frontend và backend dưới góc nhìn triển khai thực tế. Ở frontend, cần trình bày cách React kết hợp với axios và socket.io-client để hình thành dashboard, trang điều khiển thiết bị, quản lý token và đồng bộ realtime. Ở backend, cần làm rõ cách NestJS tổ chức thành các module auth, devices, gpio, websocket và database; cách service xử lý nghiệp vụ; cách gateway duy trì room theo device để tối ưu phát dữ liệu thời gian thực.

Một mục tiêu chuyên sâu là phân tích khả năng triển khai Edge AI trên ESP32. Do repo hiện chưa có mô hình học máy, luận văn không tuyên bố kết quả suy luận sẵn có, nhưng phải xây dựng được pipeline kỹ thuật đầy đủ cho bước tiếp theo: thu thập dữ liệu từ sensor_history, làm sạch và chuẩn hóa, thiết kế đặc trưng đầu vào, huấn luyện mô hình phù hợp, chuyển đổi sang TensorFlow Lite, lượng tử hóa INT8 và tích hợp xuống firmware ESP32. Mục tiêu này tạo ra sự liên thông giữa phần IoT hiện hữu và phần AIoT định hướng phát triển.

Cuối cùng, đề tài hướng đến việc rút ra các đánh giá kỹ thuật về tính đúng đắn, độ trễ, khả năng mở rộng và giới hạn tài nguyên. Các đánh giá này không chỉ phục vụ báo cáo tốt nghiệp mà còn có thể dùng như tài liệu thiết kế cho những nhóm phát triển tiếp theo muốn mở rộng hệ thống theo hướng đa thiết bị, đa người dùng hoặc tích hợp AI thực sự tại lớp biên.

## 1.5. Đối tượng và phạm vi nghiên cứu

### 1.5.1. Đối tượng nghiên cứu

Đối tượng nghiên cứu trực tiếp của luận văn là một hệ thống AIoT phân tán gồm bốn thành phần chính. Thành phần thứ nhất là giao diện web xây dựng bằng React và TypeScript, chịu trách nhiệm cho phép người dùng đăng ký, đăng nhập, tạo thiết bị, mở bảng điều khiển và quan sát dữ liệu thời gian thực. Thành phần thứ hai là backend server xây dựng bằng NestJS, đóng vai trò lớp nghiệp vụ trung tâm, cung cấp REST API và WebSocket gateway. Thành phần thứ ba là cơ sở dữ liệu PostgreSQL dùng để lưu trữ toàn bộ dữ liệu có cấu trúc của hệ thống. Thành phần thứ tư là firmware ESP32 với chức năng kết nối mạng, xác thực với server, nhận cấu hình chân, điều khiển GPIO và gửi dữ liệu cảm biến.

Ngoài đối tượng là hệ thống phần mềm và phần cứng cụ thể, luận văn còn nghiên cứu các khái niệm và cơ chế kỹ thuật liên quan trực tiếp tới quá trình vận hành của hệ thống như: kiến trúc AIoT phân tán, truyền thông thời gian thực bằng WebSocket, xác thực bằng JWT và Bearer token, quản trị trạng thái thiết bị, xử lý dữ liệu chuỗi thời gian, và định hướng triển khai suy luận tại biên bằng TensorFlow Lite. Các nội dung này không được trình bày như lý thuyết rời rạc mà luôn gắn với hệ thống đang nghiên cứu.

### 1.5.2. Phạm vi nghiên cứu

Phạm vi nghiên cứu của đề tài được xác định theo hướng vừa đủ rộng để phản ánh một hệ thống thực tế, vừa đủ hẹp để đảm bảo tính khả thi của luận văn tốt nghiệp. Về mặt chức năng, đề tài tập trung vào quản lý người dùng, quản lý thiết bị, cấu hình chân GPIO, điều khiển output, đọc dữ liệu đầu vào số và tương tự, truyền nhận dữ liệu thời gian thực, lưu trạng thái và lịch sử cảm biến. Đây là phạm vi đã có đối tượng hiện thực rõ ràng trong mã nguồn.

Về mặt nền tảng phần cứng, đề tài giới hạn ở dòng ESP32 sử dụng firmware Arduino C++ với WiFi tích hợp. Trong repo hiện có, cấu hình phần cứng tham chiếu đến ESP32S3 SuperMini với nhóm chân digital input, digital output, analog input và một chân LED trạng thái. Luận văn không mở rộng sang các nền tảng khác như Raspberry Pi, STM32MPU hay Jetson Nano, ngoại trừ việc so sánh mang tính lý thuyết khi cần làm rõ ưu và nhược điểm của ESP32 trong bối cảnh Edge AI.

Về mặt AI, đây là điểm cần xác định phạm vi một cách minh bạch. Repo hiện tại chưa có mô hình học máy, chưa có tệp .tflite, chưa tích hợp TensorFlow Lite Micro vào firmware và chưa có thư mục training pipeline. Do đó, phạm vi triển khai thực nghiệm của luận văn ở mức hiện hữu là hệ thống IoT nền tảng. Phần AIoT trong luận văn được trình bày ở mức thiết kế kỹ thuật chi tiết, đề xuất quy trình huấn luyện, lượng tử hóa và triển khai, đồng thời phân tích các tác động của nó lên kiến trúc hệ thống. Cách xác định phạm vi này giúp luận văn vẫn giữ được chiều sâu kỹ thuật mà không mâu thuẫn với hiện trạng mã nguồn.

Về mặt triển khai hạ tầng, đề tài sử dụng PostgreSQL chạy bằng Docker Compose, backend chạy cổng 3000 và giao diện web phát triển ở cổng 3010 theo script khởi động của dự án. Luận văn không đi sâu vào các chủ đề ngoài phạm vi như cân bằng tải đa node, triển khai Kubernetes, tối ưu hệ thống phân tán quy mô rất lớn hay bảo mật cấp doanh nghiệp với PKI hoàn chỉnh. Những nội dung này được xem là hướng phát triển tiếp theo sau khi hệ thống nền tảng và cơ chế AI tại biên đã ổn định.

## 1.6. Phương pháp nghiên cứu

### 1.6.1. Phương pháp khảo sát hệ thống

Phương pháp nghiên cứu đầu tiên được sử dụng trong đề tài là khảo sát hệ thống hiện hữu thông qua phân tích mã nguồn, cấu hình triển khai và hành vi vận hành của từng thành phần. Đây là phương pháp phù hợp vì đối tượng của luận văn không phải một mô hình giả định mà là một dự án phần mềm và nhúng cụ thể. Từ mã nguồn backend, luận văn xác định cấu trúc module, service, controller, entity và gateway; từ mã nguồn frontend, luận văn xác định các trang giao diện, context quản lý xác thực, API client và cơ chế đồng bộ realtime; từ firmware ESP32, luận văn rút ra chu trình kết nối WiFi, bắt tay Socket.IO, cấu hình chân và truyền dữ liệu.

Khảo sát hệ thống không chỉ dừng ở việc liệt kê thành phần, mà còn nhằm phát hiện logic quyết định trong từng lớp. Chẳng hạn, từ DevicesService có thể xác định deviceKey được sinh bởi crypto.randomBytes(32).toString('hex'); từ GpioService có thể xác định backend ghi đồng thời pin_states và sensor_history cho dữ liệu analog; từ WebsocketGateway có thể xác định thiết bị và người dùng được tách biệt bằng hai nhánh xác thực khác nhau. Những phát hiện kiểu này đóng vai trò như “sự kiện kiến trúc” giúp luận văn tránh suy diễn và bám sát hiện trạng kỹ thuật.

### 1.6.2. Phương pháp thiết kế và triển khai

Phương pháp thứ hai là thiết kế hệ thống theo hướng phân lớp kết hợp triển khai thực nghiệm. Ở lớp giao diện, hệ thống được tổ chức theo mô hình single-page application với các trang login, register, dashboard và device control. Ở lớp backend, hệ thống dùng NestJS để tách chức năng thành module xác thực, module quản lý thiết bị, module GPIO, module WebSocket và module dữ liệu. Ở lớp lưu trữ, PostgreSQL được cấu trúc thành các bảng quan hệ với khóa ngoại và chỉ mục. Ở lớp nhúng, firmware ESP32 được thiết kế theo chu kỳ lặp không chặn, duy trì cả kết nối WiFi lẫn WebSocket.

Phương pháp triển khai của đề tài là xây dựng từng lớp theo nguyên tắc giao diện rõ ràng, sau đó tích hợp theo luồng dữ liệu đầu-cuối. Người dùng thao tác qua UI; UI gọi REST API hoặc tham gia WebSocket room; backend xác nhận danh tính và thực thi nghiệp vụ; cơ sở dữ liệu lưu trạng thái hoặc lịch sử; WebSocket gateway chuyển tiếp các sự kiện giữa người dùng và thiết bị; firmware áp dụng cấu hình hoặc gửi phản hồi. Cách triển khai này cho phép hệ thống hoạt động như một thực thể thống nhất, đồng thời tạo điều kiện thuận lợi để sau này chèn thêm pipeline AI vào lớp edge.

### 1.6.3. Phương pháp đánh giá thực nghiệm

Phương pháp thứ ba là đánh giá thực nghiệm trên các chỉ số kỹ thuật phản ánh đúng tính chất của một hệ thống AIoT. Đối với lớp IoT nền tảng, các chỉ số quan trọng gồm thời gian phản hồi điều khiển từ UI xuống ESP32, độ trễ cập nhật trạng thái cảm biến từ ESP32 lên giao diện, tính ổn định của kết nối WebSocket, khả năng lưu lịch sử dữ liệu và mức độ nhất quán giữa trạng thái hiển thị với trạng thái phần cứng. Đối với phần mở rộng AI, các chỉ số dự kiến bao gồm độ chính xác mô hình, độ trễ suy luận, dung lượng flash chiếm dụng, mức sử dụng RAM và hiệu quả sau lượng tử hóa INT8.

Ngoài đo đạc định lượng, đề tài còn sử dụng phương pháp so sánh kiến trúc. Cụ thể, luận văn đối chiếu mô hình hiện tại với mô hình cloud-only truyền thống để chỉ ra lợi ích của edge inference trong các bài toán cần phản ứng nhanh. Đồng thời, luận văn so sánh trạng thái hệ thống trước và sau khi bổ sung lớp AI ở khía cạnh băng thông, độ tự chủ của thiết bị và khả năng tạo ra cảnh báo cục bộ. Phương pháp này giúp luận văn không chỉ mô tả “cái đang có” mà còn đánh giá “cái nên có” dựa trên các luận cứ kỹ thuật rõ ràng.

## 1.7. Ý nghĩa khoa học và thực tiễn của đề tài

### 1.7.1. Ý nghĩa khoa học

Về mặt khoa học, đề tài đóng góp một trường hợp nghiên cứu cụ thể cho lĩnh vực AIoT phân tán, nơi ranh giới giữa hệ thống nhúng, ứng dụng web và hạ tầng dữ liệu được nối lại thành một tổng thể có thể phân tích được. Khác với các bài viết mô tả công nghệ theo từng phần rời rạc, luận văn xây dựng mối liên hệ chặt chẽ giữa mô hình dữ liệu, cơ chế xác thực, giao thức realtime và năng lực mở rộng sang suy luận tại biên. Điều này giúp hình thành một góc nhìn hệ thống, trong đó hiệu năng và tính đúng đắn của một thành phần chỉ có thể được hiểu đầy đủ khi đặt trong ngữ cảnh của toàn bộ kiến trúc.

Đề tài cũng có giá trị khoa học ở chỗ chứng minh rằng AIoT không nhất thiết phải bắt đầu từ mô hình học máy, mà phải bắt đầu từ một hạ tầng dữ liệu và giao tiếp đủ vững. Cơ sở dữ liệu chuỗi thời gian, device identity, room-based broadcast, pin configuration from server và event synchronization chính là những tiền điều kiện để mô hình AI có thể xuất hiện và hoạt động có ý nghĩa trong hệ thống thực. Cách tiếp cận này có ý nghĩa phương pháp luận rõ ràng cho các nghiên cứu AIoT sau này.

### 1.7.2. Ý nghĩa thực tiễn

Về mặt thực tiễn, hệ thống được nghiên cứu có thể áp dụng trực tiếp cho các nhu cầu giám sát và điều khiển thiết bị thông minh qua web. Một phòng thí nghiệm có thể dùng mô hình này để theo dõi cảm biến và điều khiển tải thử nghiệm; một hệ thống nhà màng có thể dùng nó để đọc nhiệt độ, độ ẩm hoặc tín hiệu analog từ các cảm biến môi trường; một mô hình đào tạo có thể dùng nó để minh họa trọn vẹn chuỗi giá trị từ MCU đến web dashboard. Việc nền tảng đã có khả năng quản lý nhiều thiết bị và nhiều chân cấu hình giúp nó vượt lên trên mức một demo đơn chức năng.

Ngoài khả năng sử dụng trực tiếp, đề tài còn có giá trị như một nền móng phát triển. Từ hệ thống hiện tại, nhóm phát triển có thể mở rộng sang cảnh báo thông minh, phát hiện bất thường, dự báo xu hướng và điều khiển tự động dựa trên mô hình AI. Nhờ kiến trúc dữ liệu và giao tiếp đã được chuẩn hóa, việc mở rộng như vậy sẽ diễn ra tự nhiên hơn so với bắt đầu lại từ một hệ thống đơn giản, thiếu lớp lưu trữ và thiếu chuẩn định danh thiết bị.

## 1.8. Cấu trúc của luận văn

Luận văn được tổ chức thành bảy chương theo logic từ tổng quan đến triển khai và đánh giá. Chương 1 trình bày bối cảnh, tính cấp thiết, bài toán thực tế, mục tiêu, phạm vi và ý nghĩa của đề tài. Chương này đóng vai trò định nghĩa đối tượng nghiên cứu và xây dựng khung nhìn chung để người đọc hiểu vì sao hệ thống được xây dựng theo hướng AIoT thay vì IoT thuần túy.

Chương 2 trình bày cơ sở lý thuyết, nhưng không theo cách liệt kê khái niệm chung chung. Nội dung tập trung vào hệ thống AIoT phân tán, vi điều khiển ESP32 trong bối cảnh Edge AI, nguyên lý xử lý tín hiệu và suy luận trên thiết bị nhúng, cùng các công nghệ cụ thể được sử dụng trong hệ thống như React, NestJS, PostgreSQL, WebSocket, JWT và device key.

Chương 3 đi vào phân tích hệ thống. Trọng tâm của chương là mô tả bài toán nghiệp vụ, các tác nhân tham gia, use case, yêu cầu chức năng, yêu cầu phi chức năng, ràng buộc tài nguyên và kịch bản hoạt động tổng quát của hệ thống đang tồn tại. Đây là cầu nối giữa lớp lý thuyết ở Chương 2 và lớp thiết kế chi tiết ở Chương 4.

Chương 4 trình bày thiết kế kiến trúc tổng thể. Nội dung phân rã hệ thống thành frontend, backend, database và ESP32; mô tả luồng dữ liệu giữa các thành phần; giải thích lý do lựa chọn công nghệ và chỉ ra vị trí có thể tích hợp Edge AI vào hệ thống. Đây là chương trung tâm của luận văn vì nó diễn giải cách các thành phần tương tác để tạo nên hành vi toàn cục.

Chương 5 tập trung vào triển khai, bao gồm môi trường chạy thực tế, cấu trúc mã nguồn, API, firmware, cơ sở dữ liệu và lộ trình training pipeline, lượng tử hóa INT8, triển khai TensorFlow Lite và suy luận trên ESP32. Trong đó, các phần AI được trình bày dưới góc độ thiết kế triển khai chi tiết dựa trên nền hạ tầng hiện có.

Chương 6 trình bày thử nghiệm và đánh giá, bao gồm độ chính xác, độ trễ, mức dùng tài nguyên và so sánh giữa các phương án triển khai. Chương 7 tổng kết các kết quả đạt được, nêu hạn chế và đề xuất hướng phát triển. Cấu trúc này bảo đảm luận văn đi từ bối cảnh và nền tảng kỹ thuật đến hệ thống thực tế, rồi mở rộng sang đánh giá và định hướng nghiên cứu tiếp theo một cách logic.

---

# CHƯƠNG 2: CƠ SỞ LÝ THUYẾT

## 2.1. Hệ thống AIoT phân tán

### 2.1.1. Khái niệm AIoT phân tán

AIoT phân tán có thể được hiểu là mô hình hệ thống trong đó các đối tượng vật lý có gắn cảm biến, cơ cấu chấp hành và năng lực tính toán được kết nối thông qua hạ tầng mạng, đồng thời một phần năng lực trí tuệ nhân tạo được đưa vào các nút biên hoặc các tầng trung gian thay vì tập trung hoàn toàn tại cloud. Nếu IoT truyền thống tập trung vào ba hành vi chính là thu thập, truyền dẫn và hiển thị dữ liệu, thì AIoT bổ sung một hành vi thứ tư là suy luận. Hành vi này có thể diễn ra ở cloud, fog hoặc edge tùy ràng buộc độ trễ, dung lượng dữ liệu và năng lực tài nguyên của thiết bị.

Khái niệm “phân tán” trong AIoT không chỉ hàm ý có nhiều thiết bị cùng tồn tại, mà còn hàm ý trách nhiệm xử lý được phân bổ cho nhiều lớp. Thiết bị biên chịu trách nhiệm tiếp nhận tín hiệu vật lý và phản ứng cục bộ. Backend chịu trách nhiệm quản trị danh tính, luồng nghiệp vụ và điều phối dữ liệu. Database duy trì bộ nhớ lâu dài cho trạng thái và lịch sử. Giao diện web cung cấp điểm tương tác cho con người. Khi một hệ thống được tổ chức theo cách này, trí tuệ không còn là chức năng độc quyền của cloud, mà trở thành một thuộc tính phân bố trên nhiều thành phần. Đây chính là tinh thần cốt lõi của AIoT hiện đại.

Trong hệ thống đang nghiên cứu, dù phần AI chưa được nhúng trực tiếp vào firmware, kiến trúc đã thể hiện rõ tính phân tán theo nghĩa trên. ESP32 không phải là một cảm biến “mù” chỉ truyền dữ liệu, mà là một node có khả năng nhận cấu hình, áp dụng trạng thái phần cứng, quản lý kết nối và duy trì chu kỳ đọc sensor. Backend không chỉ là bộ tiếp nhận dữ liệu, mà còn là bộ điều phối giữa người dùng và thiết bị. Giao diện web không chỉ hiển thị, mà còn trực tiếp tham gia vòng điều khiển. Vì vậy, khi mở rộng thêm khả năng suy luận tại biên, hệ thống này sẽ chuyển từ IoT phân tán sang AIoT phân tán một cách tự nhiên.

### 2.1.2. Kiến trúc phân tầng trong AIoT

Một hệ thống AIoT phân tán thường được mô tả bằng kiến trúc phân tầng. Cách phân tầng phổ biến nhất gồm tầng cảm nhận, tầng edge, tầng giao tiếp, tầng dịch vụ dữ liệu và tầng ứng dụng. Tầng cảm nhận gồm các cảm biến, chân I/O, bộ chấp hành và mạch ghép nối tín hiệu. Tầng edge là nơi vi điều khiển hoặc thiết bị biên đọc dữ liệu, tiền xử lý, lọc nhiễu, chuẩn hóa đầu vào và có thể thực hiện suy luận cục bộ. Tầng giao tiếp đảm nhiệm việc truyền dữ liệu và điều khiển thông qua các giao thức như HTTP, MQTT, CoAP hoặc WebSocket. Tầng dịch vụ dữ liệu đảm nhiệm lưu trữ, quản lý trạng thái, xác thực, phân quyền và điều phối luồng dữ liệu. Tầng ứng dụng là nơi con người tương tác với hệ thống dưới dạng dashboard, cảnh báo, báo cáo hoặc lệnh điều khiển.

Áp dụng vào hệ thống cụ thể của đề tài, tầng cảm nhận bao gồm các chân digital input, digital output và analog input trên ESP32S3 SuperMini. Tầng edge là firmware C++ chạy trên ESP32 với khả năng kết nối WiFi, đọc dữ liệu định kỳ, nhận cấu hình chân và thực hiện digitalWrite hoặc analogRead. Tầng giao tiếp được hiện thực bằng REST API và WebSocket Socket.IO giữa UI, backend và thiết bị. Tầng dịch vụ dữ liệu chính là NestJS backend kết hợp PostgreSQL, nơi lưu users, devices, pin_configs, pin_states và sensor_history. Tầng ứng dụng là React UI với dashboard, trang điều khiển thiết bị, trang đăng nhập và trang đăng ký.

Kiến trúc phân tầng mang lại nhiều lợi ích. Trước hết, nó giúp tách trách nhiệm, từ đó làm giảm độ phụ thuộc giữa các thành phần. Thứ hai, nó giúp tối ưu theo từng mục tiêu cụ thể: lớp giao diện tối ưu trải nghiệm, lớp backend tối ưu nghiệp vụ, lớp database tối ưu tính nhất quán và truy vấn, lớp edge tối ưu phản hồi gần thiết bị. Thứ ba, nó tạo nền tảng rõ ràng để chèn AI vào đúng vị trí hợp lý. Nếu một tác vụ cần phản ứng nhanh và đầu vào chỉ phụ thuộc vào tín hiệu cục bộ, AI nên nằm ở edge. Nếu tác vụ cần lượng dữ liệu lịch sử lớn và mô hình nặng, AI có thể nằm ở cloud. Chính việc phân tầng rõ ràng giúp quyết định này có căn cứ kỹ thuật.

### 2.1.3. Vai trò của edge, fog và cloud trong hệ thống AIoT

Trong một hệ thống AIoT hoàn chỉnh, edge, fog và cloud không loại trừ nhau mà bổ sung cho nhau. Edge là lớp gần nhất với thế giới vật lý, thường có độ trễ thấp nhất nhưng tài nguyên tính toán hạn chế nhất. Cloud có năng lực xử lý và lưu trữ lớn nhưng phụ thuộc mạnh vào đường truyền mạng. Fog hoặc gateway trung gian là lớp cân bằng, dùng để gom dữ liệu từ nhiều edge node, thực hiện phân tích cục bộ trong phạm vi hẹp và giảm tải cho cloud. Cách phân bố nhiệm vụ giữa ba lớp này quyết định trực tiếp đến hiệu năng, chi phí và độ tin cậy của hệ thống.

Trong hệ thống hiện tại, ESP32 là edge node, còn backend NestJS đóng vai trò gần với fog hoặc cloud application service tùy cách nhìn. Vì hệ thống hiện chưa có một fog node riêng biệt, backend đang kiêm đồng thời nhiệm vụ quản trị nghiệp vụ, lưu trữ và phát dữ liệu theo thời gian thực. Khi mở rộng hệ thống, có thể bổ sung một lớp gateway cục bộ để tập trung nhiều ESP32 rồi đồng bộ lên cloud theo lô. Tuy nhiên, với quy mô hiện tại, mô hình edge trực tiếp kết nối backend là hợp lý vì giữ được độ đơn giản mà vẫn đáp ứng được nhu cầu quản lý và điều khiển.

Về mặt AI, edge nên thực hiện các tác vụ suy luận nhẹ như phân loại nhanh, phát hiện ngưỡng bất thường, dự đoán trạng thái ngắn hạn hoặc kích hoạt cảnh báo cục bộ. Cloud nên đảm nhiệm việc huấn luyện mô hình, đánh giá mô hình, lưu tập dữ liệu lớn, thực hiện các truy vấn lịch sử dài hạn và cập nhật phiên bản mô hình. Nếu bài toán phát hiện bất thường dựa trên chuỗi ngắn gần hiện tại, edge inference sẽ tối ưu hơn. Nếu bài toán cần học từ tập dữ liệu nhiều thiết bị qua nhiều tháng, cloud training là tất yếu. Luận văn sử dụng chính logic này để đề xuất pipeline AI cho hệ thống.

### 2.1.4. Luồng dữ liệu trong hệ thống AIoT phân tán

Luồng dữ liệu là hạt nhân của hệ thống AIoT. Một thiết bị không tạo ra giá trị nếu dữ liệu của nó không được tổ chức thành một dòng chảy nhất quán từ cảm biến đến quyết định. Trong hệ thống đang xét, có thể nhận diện ba luồng dữ liệu chính. Luồng thứ nhất là luồng điều khiển từ người dùng xuống thiết bị. Luồng này khởi phát từ giao diện React, đi qua REST API tới backend, được kiểm tra quyền truy cập, sau đó được biến thành sự kiện WebSocket và đẩy xuống ESP32. Luồng thứ hai là luồng trạng thái từ thiết bị lên UI. Dữ liệu từ ESP32 được gửi lên gateway, backend ghi xuống cơ sở dữ liệu và đồng thời broadcast tới các client web cùng theo dõi thiết bị. Luồng thứ ba là luồng lịch sử phục vụ phân tích. Các giá trị analog được ghi lại trong sensor_history, từ đó có thể truy vấn theo khoảng thời gian để hiển thị biểu đồ hoặc làm đầu vào cho pipeline AI.

Khi mở rộng sang AIoT, luồng dữ liệu cần thêm một nhánh suy luận. Tùy phương án, dữ liệu có thể được xử lý theo hai kiểu. Kiểu thứ nhất là cloud-assisted training: dữ liệu lịch sử được trích xuất từ sensor_history, tiền xử lý trong môi trường có tài nguyên lớn, dùng để huấn luyện mô hình, rồi chuyển mô hình đã nén về thiết bị. Kiểu thứ hai là edge inference online: ESP32 lấy các mẫu mới nhất, chuẩn hóa về miền đầu vào mong muốn, đưa vào mô hình TensorFlow Lite Micro và nhận kết quả suy luận ngay trên thiết bị. Kết quả suy luận này sau đó có thể được đẩy ngược lên backend và giao diện web như một dạng trạng thái thông minh. Khi đó, luồng dữ liệu của hệ thống sẽ không còn dừng ở “đo và hiển thị”, mà chuyển thành “đo, suy luận, phản ứng và ghi nhận”.

### 2.1.5. Các yêu cầu kỹ thuật của hệ thống AIoT thực tế

Một hệ thống AIoT thực tế phải thỏa mãn đồng thời nhiều nhóm yêu cầu kỹ thuật. Nhóm yêu cầu đầu tiên là khả năng nhận diện và quản lý danh tính. Mỗi người dùng và mỗi thiết bị phải có danh tính riêng, có vòng đời xác thực riêng và có phạm vi tài nguyên được phép truy cập rõ ràng. Trong hệ thống nghiên cứu, yêu cầu này được hiện thực bởi JWT cho người dùng và device key cho ESP32.

Nhóm yêu cầu thứ hai là khả năng truyền dữ liệu theo thời gian thực với độ trễ chấp nhận được. Điều này đặc biệt quan trọng đối với các lệnh điều khiển hoặc cảnh báo. Hệ thống sử dụng Socket.IO để giải quyết yêu cầu đó, đồng thời dùng room device:${deviceId} để giới hạn miền phát dữ liệu cho đúng các client quan tâm. Đây là một chi tiết thiết kế có ý nghĩa kỹ thuật vì nó giảm phát tán dư thừa và tăng khả năng mở rộng logic broadcast.

Nhóm yêu cầu thứ ba là tổ chức dữ liệu lịch sử có cấu trúc. Dữ liệu AI chỉ có giá trị khi nó được gắn với ngữ cảnh cụ thể: phát sinh từ thiết bị nào, pin nào, thời điểm nào và dưới loại tín hiệu nào. Các bảng pin_states và sensor_history trong hệ thống chính là nền tảng thực hiện yêu cầu này. Nhóm yêu cầu thứ tư là khả năng hoạt động trong môi trường tài nguyên hạn chế. ESP32 có RAM và flash giới hạn, vì vậy mọi chiến lược AI tại biên đều phải tính đến lượng tử hóa mô hình, giới hạn kích thước tensor, tối ưu buffer và tránh các thao tác cấp phát động quá mức.

Nhóm yêu cầu thứ năm là khả năng bảo trì và mở rộng. Một hệ thống AIoT tốt không chỉ chạy được hôm nay mà còn phải cho phép thêm thiết bị, thêm trường dữ liệu, thêm loại model hoặc thêm dashboard mà không phá hỏng kiến trúc nền. Chính vì vậy, việc chọn React, NestJS, TypeORM và PostgreSQL trong đề tài không chỉ là lựa chọn công nghệ quen thuộc, mà là lựa chọn theo hướng mô-đun hóa và dễ tiến hóa.

## 2.2. Vi điều khiển ESP32 trong Edge AI

### 2.2.1. Kiến trúc phần cứng ESP32

ESP32 là dòng vi điều khiển tích hợp WiFi và Bluetooth được sử dụng rất phổ biến trong các ứng dụng IoT nhờ cân bằng tốt giữa chi phí, hiệu năng và mức độ hỗ trợ hệ sinh thái. Trong đề tài này, firmware tham chiếu tới một bo ESP32S3 SuperMini với các chân digital input, digital output, analog input và một LED trạng thái. Dù không phải là một bộ xử lý mạnh theo tiêu chuẩn máy tính biên công suất lớn, ESP32 vẫn đủ khả năng để đóng vai trò edge node trong nhiều hệ thống giám sát và điều khiển nhờ có CPU, bộ nhớ tích hợp, các ngoại vi số và tương tự, cùng khả năng kết nối không dây.

Từ góc nhìn hệ thống, ưu điểm quan trọng nhất của ESP32 là nó cho phép gom nhiều vai trò vào một thiết bị duy nhất: đọc cảm biến, giao tiếp mạng, xử lý điều khiển và duy trì một phần logic ứng dụng. Trong mã nguồn firmware hiện tại, ESP32 vừa thực hiện kết nối tới WiFi, vừa chạy WebSocket client theo chuẩn Socket.IO, vừa lưu cấu hình pin trong một cấu trúc PinConfig cục bộ, vừa định kỳ đọc và gửi dữ liệu. Điều này cho thấy ESP32 không phải chỉ là cầu nối truyền thông đơn thuần, mà là một node thực hiện nhiều tác vụ đồng thời ở lớp biên.

Về phần cứng I/O, hệ thống tham chiếu nhóm chân 1-4 cho ngõ vào số, 5-8 cho ngõ ra số, 9-12 cho ngõ vào tương tự, và 13 cho đèn LED trạng thái. Việc tách chân theo nhóm như vậy làm đơn giản hóa firmware và giao diện cấu hình, đồng thời tạo ra một bản đồ chân có ý nghĩa nghiệp vụ rõ ràng. Khi chuyển sang Edge AI, các chân analog là nguồn dữ liệu quan trọng hơn cả, bởi chúng tạo ra chuỗi số liên tục có thể dùng làm đầu vào cho mô hình học máy.

### 2.2.2. Khả năng kết nối và giao tiếp của ESP32

Khả năng kết nối là yếu tố khiến ESP32 trở thành lựa chọn phù hợp cho AIoT cơ bản. Trong hệ thống hiện tại, ESP32 hoạt động ở chế độ WiFi station, kết nối tới SSID cấu hình sẵn và giao tiếp với backend ở địa chỉ IP máy chủ cùng cổng 3000. Sau khi kết nối mạng, firmware khởi tạo WebSocket client theo đường dẫn /socket.io/?EIO=4&transport=websocket, tức tuân theo cơ chế bắt tay của Engine.IO và Socket.IO v4. Quá trình này không đơn giản như mở một kết nối TCP, mà phải đi qua gói OPEN của Engine.IO, sau đó mới gửi gói 40 để kết nối namespace Socket.IO, rồi tiếp tục xác thực thiết bị.

Chi tiết bắt tay này rất có ý nghĩa vì nó phản ánh một vấn đề thực tế trong tích hợp embedded với web framework. Nếu firmware xử lý sai trình tự của Engine.IO và Socket.IO, backend có thể mở một socket mới và ngắt socket cũ, dẫn đến hiện tượng kết nối chập chờn rất khó chẩn đoán. Trong mã nguồn hiện tại, phần chú thích firmware đã chỉ ra điều này khá rõ: không gửi "40" quá sớm trước khi nhận OPEN packet, nếu không server sẽ tạo một socket khác và hủy socket ban đầu. Đây là ví dụ điển hình cho việc thành công của một hệ thống AIoT không chỉ phụ thuộc vào mô hình AI, mà còn phụ thuộc vào việc hiểu đúng giao thức mạng thời gian thực.

Ngoài kết nối WebSocket, ESP32 còn hỗ trợ heartbeat định kỳ ba mươi giây và tự động reconnect sau mỗi năm giây nếu mất kết nối. Thiết kế này giúp thiết bị duy trì sự hiện diện trên hệ thống và cho phép backend suy ra trạng thái online hoặc offline tương đối tin cậy. Trong những hệ thống cần AI tại biên, tính liên tục của kênh giao tiếp rất quan trọng, bởi kết quả suy luận chỉ có giá trị khi được gửi đi đúng lúc và gắn với ngữ cảnh trạng thái kết nối của thiết bị.

### 2.2.3. Giới hạn tài nguyên và tác động đến triển khai AI

Mặc dù ESP32 có nhiều ưu điểm cho IoT, nó vẫn là một vi điều khiển tài nguyên hạn chế nếu so với các thiết bị biên mạnh hơn như Raspberry Pi hoặc Jetson. Bộ nhớ RAM, flash, tốc độ xử lý và khả năng thực thi số thực đều có giới hạn. Khi triển khai một mô hình AI trên vi điều khiển, những giới hạn này nhanh chóng trở thành rào cản chính. Mô hình càng lớn, càng nhiều lớp, càng nhiều tensor trung gian thì càng chiếm nhiều bộ nhớ; việc tiền xử lý dữ liệu cũng phải được tính toán cẩn thận để không tạo ra overhead không cần thiết.

Trong hệ thống nghiên cứu, firmware hiện tại đã phải duy trì cùng lúc các đối tượng kết nối WiFi, WebSocket, bộ đệm JSON, mảng cấu hình pin, chu kỳ heartbeat và chu kỳ đọc sensor. Điều này có nghĩa là phần dung lượng còn lại cho AI không phải là toàn bộ tài nguyên của ESP32 mà chỉ là phần sau khi đã trừ cho các tác vụ IoT nền. Từ góc nhìn thiết kế, đây là lý do bắt buộc phải chọn mô hình nhỏ, ưu tiên lượng tử hóa INT8, sử dụng kích thước đầu vào tối giản và tránh những kiến trúc mạng quá sâu.

Giới hạn tài nguyên cũng ảnh hưởng tới cách tổ chức pipeline suy luận. Thay vì nạp một cửa sổ tín hiệu dài hàng nghìn mẫu, thiết bị có thể chỉ dùng các thống kê đặc trưng như trung bình trượt, phương sai, năng lượng tín hiệu, tần suất vượt ngưỡng hoặc một vector đặc trưng cỡ nhỏ. Cách làm này giúp giữ chi phí suy luận trong mức chấp nhận được. Đây là nguyên tắc thiết kế quan trọng của Edge AI: đưa mô hình xuống edge không có nghĩa là sao chép nguyên xi mô hình cloud xuống thiết bị, mà phải tái thiết kế cả đầu vào lẫn mô hình theo giới hạn của phần cứng.

### 2.2.4. Khả năng triển khai suy luận tại biên trên ESP32

Khả năng triển khai suy luận tại biên trên ESP32 phụ thuộc vào ba yếu tố: độ phức tạp của mô hình, kích thước và dạng của dữ liệu đầu vào, và cách tối ưu hóa mô hình trước khi đưa xuống thiết bị. ESP32 phù hợp với các bài toán phân loại đơn giản, phát hiện bất thường, nhận diện trạng thái rời rạc hoặc dự báo rất ngắn hạn khi đầu vào là các chuỗi tín hiệu nhỏ hoặc các đặc trưng đã nén. Trong bối cảnh đề tài, dữ liệu analog đọc từ các chân ADC là ứng viên phù hợp cho các mô hình như logistic regression, MLP nhỏ, 1D CNN nông hoặc mô hình cây được chuyển đổi dạng tương thích.

Quy trình suy luận tại biên thường bao gồm các bước: thu một cửa sổ dữ liệu ngắn, thực hiện chuẩn hóa hoặc trích chọn đặc trưng, nạp đặc trưng vào tensor đầu vào của interpreter TFLite Micro, gọi invoke và đọc tensor đầu ra. Nếu mô hình được lượng tử hóa INT8, đầu vào floating-point cần được ánh xạ sang miền số nguyên 8 bit theo scale và zero-point. Kết quả đầu ra cũng cần được giải lượng tử để diễn giải thành xác suất hoặc lớp dự đoán. Tất cả các bước này phải được thực hiện với chi phí tính toán thấp, tránh thao tác bộ nhớ phức tạp.

Trong hệ thống hiện tại, chưa có mô hình AI thực thi trong firmware, nhưng kiến trúc đã có các vị trí thích hợp để chèn pipeline suy luận. Cụ thể, ngay sau bước readAndReportSensors, thiết bị có thể lưu thêm một cửa sổ mẫu gần nhất, sau đó gọi inferModel() trước khi quyết định gửi dữ liệu. Nếu kết quả suy luận vượt ngưỡng cảnh báo, firmware có thể vừa gửi sự kiện inference:result lên server, vừa kích hoạt một output cục bộ. Cách chèn như vậy giữ được tính tự chủ của edge mà không phá vỡ luồng IoT đang vận hành.

### 2.2.5. So sánh ESP32 với một số nền tảng edge khác

So với Raspberry Pi, ESP32 có hiệu năng thấp hơn đáng kể nhưng tiêu thụ năng lượng thấp hơn, chi phí thấp hơn và cấu hình triển khai đơn giản hơn. Raspberry Pi thích hợp với các bài toán cần hệ điều hành Linux, camera pipeline, xử lý ảnh, mô hình lớn hoặc kết nối ngoại vi phức tạp. Ngược lại, ESP32 phù hợp với các tác vụ cảm biến và điều khiển quy mô nhỏ, nơi độ ổn định, chi phí và mức độ nhúng sâu vào phần cứng là ưu tiên hàng đầu.

So với STM32 không có WiFi tích hợp, ESP32 có lợi thế rõ ràng ở khả năng kết nối mạng sẵn có. Điều này làm giảm đáng kể độ phức tạp triển khai cho các đề tài IoT hoặc AIoT phân tán. So với các nền tảng AI chuyên dụng như Kendryte, Himax hoặc Edge TPU, ESP32 yếu hơn về năng lực suy luận, nhưng lại có cộng đồng lớn và hệ sinh thái phát triển quen thuộc đối với sinh viên và nhóm phát triển nhỏ. Do đó, với bài toán của đề tài là xây dựng một nền tảng AIoT thực tế, có thể học, có thể mở rộng và có chi phí hợp lý, ESP32 là lựa chọn cân bằng.

## 2.3. Nguyên lý xử lý tín hiệu và AI trên thiết bị nhúng

### 2.3.1. Chuỗi xử lý tín hiệu từ cảm biến đến đặc trưng đầu vào

Trong các hệ thống AIoT sử dụng cảm biến, tín hiệu đầu vào hiếm khi có thể được đưa thẳng vào mô hình học máy mà không qua xử lý trung gian. Chuỗi xử lý thường bắt đầu từ hiện tượng vật lý, ví dụ điện áp, dòng, nhiệt độ, độ ẩm hoặc dao động cơ học. Cảm biến chuyển hiện tượng đó thành tín hiệu điện. Vi điều khiển số hóa tín hiệu bằng ADC hoặc đọc trạng thái logic. Sau đó, dữ liệu số phải được lọc, chuẩn hóa hoặc gom thành cửa sổ thời gian trước khi trích chọn đặc trưng hay đưa trực tiếp vào mô hình. Đây là quy trình nền tảng quyết định chất lượng đầu vào cho bất kỳ thuật toán AI nào.

Trong hệ thống nghiên cứu, các chân analog 9 đến 12 trên ESP32 đóng vai trò cửa nhận tín hiệu tương tự. Giá trị analogRead mà firmware thu được là dữ liệu thô. Nếu chỉ dùng để hiển thị dashboard, dữ liệu này có thể được gửi lên server gần như nguyên trạng. Nhưng nếu dùng cho AI, dữ liệu đó cần được tổ chức thành các cửa sổ có độ dài xác định, chẳng hạn 16, 32 hoặc 64 mẫu gần nhất. Mỗi cửa sổ sau đó có thể được chuyển thành vector đặc trưng như trung bình, phương sai, giá trị cực đại, cực tiểu, tốc độ biến thiên, số lần vượt ngưỡng hoặc hệ số phổ cơ bản. Việc lựa chọn đặc trưng nào phụ thuộc vào loại bài toán: phát hiện bất thường, phân lớp trạng thái hay dự báo xu hướng.

Chuỗi xử lý này cho thấy một nguyên tắc quan trọng: không phải mọi dữ liệu cảm biến đều có giá trị như nhau ở mọi mức chi tiết. Đôi khi toàn bộ chuỗi mẫu mới là đầu vào tốt nhất cho mô hình 1D CNN; đôi khi chỉ cần vài đặc trưng thống kê đã đủ. Trong bối cảnh tài nguyên hạn chế như ESP32, lựa chọn biểu diễn đầu vào hợp lý thường quan trọng hơn việc chọn một mô hình quá phức tạp.

### 2.3.2. Tiền xử lý dữ liệu trên vi điều khiển

Tiền xử lý dữ liệu trên vi điều khiển là bước chuyển tín hiệu từ dạng “đọc được” sang dạng “sẵn sàng để suy luận”. Các thao tác tiền xử lý phổ biến gồm lọc nhiễu, chuẩn hóa thang đo, cắt cửa sổ thời gian, tính đạo hàm rời rạc, làm trơn theo trung bình trượt, loại bỏ outlier đơn lẻ và chuyển đổi kiểu dữ liệu. Do vi điều khiển có tài nguyên hạn chế, tiền xử lý phải đơn giản, tuyến tính và ít cấp phát bộ nhớ.

Đối với hệ thống hiện tại, giá trị analog được đọc định kỳ mỗi giây. Nếu triển khai Edge AI, có thể bổ sung một bộ đệm vòng để giữ lại $N$ mẫu gần nhất cho mỗi chân analog. Sau khi nhận mẫu mới, firmware cập nhật trung bình trượt hoặc vector đặc trưng. Nếu đầu vào mô hình cần chuẩn hóa về đoạn $[-1, 1]$ hoặc $[0, 1]$, thiết bị có thể áp dụng công thức chuẩn hóa tuyến tính dựa trên min-max đã học từ tập huấn luyện. Nếu dùng mô hình INT8, giá trị chuẩn hóa tiếp tục được lượng tử hóa thành số nguyên 8 bit thông qua scale và zero-point. Những bước này vừa đảm bảo đầu vào đúng miền mong đợi của mô hình, vừa tránh sai lệch khi môi trường vận hành thay đổi.

Tiền xử lý cũng có ý nghĩa làm giảm phụ thuộc mạng. Nếu dữ liệu được lọc và gom cục bộ trước khi gửi lên server, lượng gói tin có thể giảm xuống và backend sẽ nhận được thông tin có giá trị hơn thay vì một dòng dữ liệu thô quá dày. Điều này đặc biệt hữu ích khi hệ thống mở rộng lên nhiều thiết bị hoặc khi dữ liệu analog có tần suất cao hơn một giây mỗi mẫu.

### 2.3.3. Trích chọn đặc trưng cho dữ liệu cảm biến

Trích chọn đặc trưng là bước biến dữ liệu thô thành biểu diễn ngắn gọn nhưng giàu thông tin hơn cho mô hình. Trong các hệ thống cảm biến, đặc trưng có thể chia thành hai nhóm lớn: đặc trưng miền thời gian và đặc trưng miền tần số. Đặc trưng miền thời gian gồm trung bình, độ lệch chuẩn, phương sai, biên độ, mức năng lượng, độ dốc, số lần đổi dấu, số lần vượt ngưỡng. Đặc trưng miền tần số thường đòi hỏi biến đổi nhanh Fourier hoặc các phép biến đổi khác, phù hợp hơn với thiết bị có tài nguyên mạnh hơn.

Đối với đề tài này, do mục tiêu tương lai là triển khai trên ESP32, chiến lược hợp lý là ưu tiên đặc trưng miền thời gian chi phí thấp. Ví dụ, với dữ liệu cảm biến môi trường hoặc tín hiệu mức analog từ hệ công nghiệp nhỏ, chỉ cần một cửa sổ ngắn và vài đặc trưng cơ bản đã đủ nhận diện trạng thái ổn định, dao động bất thường hoặc vượt ngưỡng. Nếu bài toán là phát hiện hư hỏng hay rung động, có thể bổ sung thêm các đặc trưng như RMS, crest factor hoặc năng lượng dải cục bộ. Điều quan trọng là đặc trưng phải cân bằng giữa độ phân biệt của thông tin và chi phí tính toán trên edge.

Trong hệ thống hiện tại, sensor_history lưu trữ giá trị analog cùng timestamp và pinNumber. Cấu trúc này rất thuận lợi cho việc trích xuất các chuỗi con theo cửa sổ thời gian ở phía backend hoặc notebook huấn luyện. Như vậy, dù firmware chưa suy luận AI, kiến trúc dữ liệu hiện thời đã đủ để hỗ trợ quá trình nghiên cứu đặc trưng và huấn luyện mô hình ngoài thiết bị.

### 2.3.4. Suy luận mô hình học máy trên thiết bị nhúng

Suy luận trên thiết bị nhúng là quá trình chạy forward pass của mô hình học máy với đầu vào mới ngay trên phần cứng biên. Khác với huấn luyện, suy luận không cập nhật trọng số mà chỉ thực thi các phép toán đã được cố định. Vì vậy, suy luận là giai đoạn phù hợp để đưa xuống edge. Tuy nhiên, để triển khai được trên vi điều khiển, mô hình phải thỏa nhiều ràng buộc: kích thước nhỏ, số phép toán ít, tensor arena vừa đủ với RAM, và đầu vào không quá lớn.

Quy trình suy luận có thể khái quát như sau. Đầu tiên, thiết bị thu nhận dữ liệu cảm biến mới và cập nhật bộ đệm đầu vào. Thứ hai, dữ liệu được tiền xử lý để đưa về đúng miền dữ liệu mô hình yêu cầu. Thứ ba, thiết bị sao chép dữ liệu vào input tensor của interpreter. Thứ tư, interpreter thực hiện invoke để tính toán đầu ra. Cuối cùng, thiết bị đọc output tensor, biến đổi sang dạng dễ hiểu như xác suất, nhãn lớp hoặc điểm bất thường, rồi quyết định hành động tiếp theo. Trong hệ thống AIoT, hành động này có thể là gửi cảnh báo lên server, cập nhật dashboard hoặc tác động trực tiếp lên output cục bộ.

Đặc trưng của suy luận trên thiết bị nhúng là tính quyết đoán về thời gian. Nếu mô hình được thiết kế hợp lý, thời gian chạy có thể được dự đoán gần đúng cho mỗi chu kỳ lấy mẫu, giúp hệ thống đảm bảo không phá vỡ lịch đọc sensor hoặc lịch heartbeat. Đây là điểm khác biệt lớn so với cloud inference, nơi độ trễ tổng còn phụ thuộc vào mạng và hàng đợi xử lý phía server.

### 2.3.5. Quantization INT8 và ý nghĩa trong hệ thống nhúng

Quantization INT8 là kỹ thuật chuyển các trọng số và đôi khi cả đầu vào hoặc đầu ra của mô hình từ biểu diễn dấu phẩy động sang biểu diễn số nguyên 8 bit. Mục đích của kỹ thuật này là giảm dung lượng mô hình, giảm chi phí truy cập bộ nhớ và tăng tốc các phép toán trên phần cứng có hỗ trợ tốt cho số nguyên. Trong các hệ thống nhúng, lượng tử hóa thường là điều kiện gần như bắt buộc nếu muốn đưa mô hình học máy xuống vi điều khiển.

Về nguyên lý, một giá trị thực $x$ được ánh xạ sang giá trị nguyên $q$ thông qua quan hệ gần đúng $x \approx scale \times (q - zero\_point)$. Trong đó scale là hệ số co giãn, zero\_point là điểm dịch để biểu diễn miền thực bằng miền nguyên. Với lượng tử hóa hậu huấn luyện, các tham số scale và zero\_point được xác định từ phạm vi giá trị quan sát trên tập đại diện. Khi mô hình chạy trên thiết bị, các phép toán nội bộ chủ yếu diễn ra trên miền số nguyên, giúp giảm yêu cầu tài nguyên.

Ý nghĩa thực tiễn của INT8 đối với hệ thống đề tài là rất rõ. ESP32 không dư dả RAM và flash. Nếu mô hình vẫn ở dạng float32, cả bộ nhớ chứa trọng số lẫn tensor trung gian đều tăng đáng kể, chưa kể chi phí tính toán số thực. Ngược lại, với INT8, kích thước mô hình có thể giảm khoảng bốn lần so với float32, và chi phí suy luận cũng giảm đáng kể. Điều này mở ra khả năng đưa các mô hình MLP nhỏ hoặc CNN nông xuống thiết bị để thực hiện phát hiện bất thường hoặc phân loại trạng thái cảm biến. Tuy nhiên, quantization luôn đặt ra bài toán đánh đổi giữa độ chính xác và hiệu quả tài nguyên, vì vậy cần có bước đánh giá trước và sau lượng tử hóa như một phần bắt buộc của pipeline.

### 2.3.6. TensorFlow Lite và TensorFlow Lite Micro

TensorFlow Lite là nền tảng rút gọn của TensorFlow dành cho triển khai mô hình trên thiết bị biên và di động. TensorFlow Lite Micro là biến thể tối giản hơn, hướng đến các vi điều khiển không có hệ điều hành, không có hệ thống file và có bộ nhớ rất hạn chế. Điểm khác biệt cốt lõi là TFLite Micro sử dụng một vùng tensor arena tĩnh do lập trình viên cấp phát trước, nhờ đó tránh phụ thuộc vào cơ chế cấp phát động phức tạp trên vi điều khiển.

Trong một pipeline điển hình, mô hình được huấn luyện bằng TensorFlow hoặc Keras trên máy tính, sau đó chuyển đổi sang định dạng .tflite. Nếu mục tiêu là vi điều khiển, mô hình thường tiếp tục được lượng tử hóa INT8. Tệp .tflite sau đó được chuyển thành mảng byte C/C++ và biên dịch vào firmware. Khi khởi động, firmware tạo interpreter, đăng ký các toán tử cần thiết, cấp phát tensor arena và chuẩn bị input hoặc output tensor. Đây là lộ trình kỹ thuật hợp lý để mở rộng hệ thống hiện tại sang AIoT ở lớp edge.

Mặc dù repo hiện tại chưa chứa thư viện TensorFlow Lite Micro, nhưng việc trình bày cơ chế này trong luận văn là cần thiết vì nó cho thấy con đường cụ thể để bổ sung trí tuệ cho hệ thống. Không có TFLite Micro, AI tại ESP32 chỉ dừng ở mức ý tưởng. Có TFLite Micro cùng mô hình lượng tử hóa phù hợp, hệ thống mới thực sự bước sang giai đoạn Edge AI khả thi.

### 2.3.7. Các chỉ số đánh giá mô hình trên edge device

Khi đánh giá một mô hình AI triển khai trên thiết bị nhúng, độ chính xác không phải là chỉ số duy nhất. Một mô hình có accuracy cao nhưng mất quá lâu để suy luận hoặc chiếm quá nhiều RAM sẽ không phù hợp với AIoT thời gian thực. Do đó, các chỉ số đánh giá cần được chia thành hai nhóm: nhóm chất lượng mô hình và nhóm chi phí triển khai.

Nhóm thứ nhất gồm accuracy, precision, recall, F1-score hoặc AUC tùy loại bài toán. Nhóm thứ hai gồm thời gian suy luận cho một mẫu hoặc một cửa sổ dữ liệu, kích thước tệp mô hình, dung lượng flash tăng thêm, mức dùng RAM của tensor arena, mức tiêu thụ năng lượng bổ sung và độ ổn định khi chạy liên tục. Trong bối cảnh hệ thống nghiên cứu, cần bổ sung thêm một chỉ số quan trọng là tác động của suy luận lên chu kỳ đọc sensor và heartbeat. Nếu mô hình làm thiết bị chậm tới mức trễ dữ liệu hoặc trễ phản hồi lệnh điều khiển, mô hình đó là không phù hợp dù có độ chính xác cao.

Các chỉ số này cho thấy việc đánh giá AI trên edge phải gắn chặt với hành vi hệ thống, không thể tách rời khỏi nền IoT nơi mô hình đang hoạt động. Đây cũng là lý do tại sao luận văn không xem AI như một thành phần độc lập, mà luôn gắn nó với toàn bộ kiến trúc AIoT phân tán.

## 2.4. Cơ sở công nghệ sử dụng trong hệ thống thực tế

### 2.4.1. React trong xây dựng giao diện điều khiển thời gian thực

React được lựa chọn để xây dựng giao diện người dùng vì phù hợp với mô hình single-page application, cho phép quản lý trạng thái tốt và dễ kết hợp với dữ liệu realtime. Trong repo hiện tại, UI được xây dựng bằng React kết hợp TypeScript, Material UI, axios, recharts và socket.io-client. Các trang chính gồm LoginPage, RegisterPage, DashboardPage và DeviceControlPage. Cấu trúc này phản ánh đúng nhu cầu của hệ thống: một cổng xác thực, một bảng quản lý thiết bị và một giao diện điều khiển chuyên biệt theo từng thiết bị.

Điểm đáng chú ý của frontend không nằm ở số lượng trang, mà nằm ở cách nó tham gia vào luồng dữ liệu. AuthContext lưu token và trạng thái đăng nhập. WebSocketContext mở kết nối socket đến backend với token JWT trong handshake auth. DashboardPage gọi devicesAPI để tải danh sách thiết bị và hiển thị trạng thái online hoặc offline. DeviceControlPage vừa gọi REST API để lấy cấu hình chân và gửi lệnh điều khiển, vừa lắng nghe các sự kiện pin:state và device:online để cập nhật giao diện theo thời gian thực. Cách kết hợp này cho phép UI giữ được tính nhất quán với trạng thái backend và thiết bị.

Về mặt lý thuyết, React đóng vai trò lớp trình bày, nhưng trong một hệ thống AIoT thực tế, lớp trình bày cũng là nơi tiêu thụ các sự kiện hệ thống và biến chúng thành thông tin hành động cho con người. Khi mở rộng sang AI, giao diện có thể tiếp tục hiển thị xác suất lớp, mức độ bất thường hoặc cảnh báo cục bộ mà không cần thay đổi triết lý kiến trúc hiện có.

### 2.4.2. NestJS trong xây dựng backend hướng module

NestJS là framework backend cho Node.js và TypeScript theo triết lý mô-đun, tiêm phụ thuộc và lập trình hướng decorator. Trong đề tài, NestJS được dùng để xây dựng backend với các module auth, devices, gpio, websocket, database và users. Cách tổ chức này tạo ra các biên chức năng rõ ràng: auth xử lý đăng ký và đăng nhập; devices quản lý thiết bị và device key; gpio xử lý cấu hình chân và trạng thái; websocket làm cầu nối realtime; database quản lý tích hợp TypeORM với PostgreSQL.

Ưu điểm của NestJS đối với hệ thống AIoT là khả năng kết hợp nhiều phong cách giao tiếp trong một backend duy nhất. Hệ thống vừa có REST API cho các thao tác CRUD và truy vấn lịch sử, vừa có WebSocket gateway cho các sự kiện thời gian thực. Nếu trong tương lai cần thêm hàng đợi, scheduler, message broker hoặc service riêng cho AI, NestJS cũng hỗ trợ mở rộng khá thuận lợi. Đây là lý do NestJS phù hợp không chỉ ở giai đoạn đồ án mà còn ở giai đoạn nâng cấp thành nền tảng có cấu trúc.

### 2.4.3. PostgreSQL trong lưu trữ dữ liệu thiết bị và lịch sử cảm biến

PostgreSQL là hệ quản trị cơ sở dữ liệu quan hệ mạnh, có khả năng đảm bảo tính nhất quán, hỗ trợ chỉ mục tốt và phù hợp với các hệ thống cần lưu dữ liệu có cấu trúc cùng ràng buộc rõ ràng. Trong dự án, PostgreSQL chạy bằng Docker Compose với cơ sở dữ liệu esp32_iot. Các entity users, devices, pin_configs, pin_states và sensor_history được ánh xạ qua TypeORM. Cách tiếp cận này cho phép backend duy trì được mô hình dữ liệu chặt chẽ đồng thời giảm tải công sức viết SQL thuần cho các thao tác cơ bản.

Vai trò của PostgreSQL trong hệ thống không chỉ là nơi “cất dữ liệu”, mà còn là lớp đảm bảo tính toàn vẹn của trạng thái hệ thống. Chẳng hạn, pin_configs được đặt unique theo cặp deviceId và pinNumber; sensor_history được đánh chỉ mục theo deviceId, pinNumber, timestamp; devices liên kết với users bằng khóa ngoại. Những ràng buộc này giúp hệ thống vận hành nhất quán và hỗ trợ các truy vấn theo thời gian. Đối với định hướng AIoT, PostgreSQL còn là nguồn dữ liệu để xây dựng tập huấn luyện từ lịch sử cảm biến.

### 2.4.4. WebSocket trong đồng bộ trạng thái thời gian thực

WebSocket là công nghệ nền tảng để hiện thực hóa tính thời gian thực của hệ thống. Nếu chỉ sử dụng REST API, giao diện buộc phải polling định kỳ để biết trạng thái thiết bị hoặc cảm biến mới nhất, dẫn đến độ trễ cao và tốn tài nguyên. Trong dự án, Socket.IO được sử dụng ở cả backend và frontend, còn firmware ESP32 hiện thực bắt tay tương thích với Socket.IO v4. Cơ chế này cho phép duy trì một kênh hai chiều lâu dài giữa server với thiết bị và giữa server với người dùng.

Trên backend, WebSocketGateway chịu trách nhiệm xác thực socket, ánh xạ user hoặc device với socket tương ứng, cho phép client tham gia room theo deviceId, nhận sự kiện gpio:state từ ESP32 và phát pin:state hoặc device:online cho web client. Đây là cơ chế trung tâm tạo nên tính “đồng bộ sống” của hệ thống. Đối với AIoT, WebSocket còn là con đường thích hợp để gửi kết quả suy luận và cảnh báo bất thường ngay sau khi edge vừa tính xong.

### 2.4.5. JWT và device key trong cơ chế xác thực lai người dùng - thiết bị

Một đặc trưng quan trọng của hệ thống là sử dụng cơ chế xác thực lai. Người dùng con người đăng ký và đăng nhập bằng email cùng mật khẩu, sau đó backend sinh JWT chứa thông tin định danh. Thiết bị ESP32 không dùng JWT mà dùng device key dài 64 ký tự hex do backend sinh ngẫu nhiên bằng crypto.randomBytes. Khi ESP32 kết nối WebSocket, nó gửi Authorization: Bearer <deviceKey> trong header; backend tra khóa này trong bảng devices để xác định thiết bị.

Việc tách hai loại định danh này mang lại nhiều lợi ích. Thứ nhất, vòng đời và rủi ro của người dùng và thiết bị là khác nhau nên không nên dùng cùng một thực thể xác thực. Thứ hai, device key gắn trực tiếp với thiết bị và có thể sao chép vào firmware, trong khi JWT mang tính phiên của người dùng web. Thứ ba, mô hình này giúp đơn giản hóa logic phân quyền: người dùng chỉ thao tác trên những device thuộc userId của mình, còn thiết bị chỉ được gửi dữ liệu trong phạm vi chính danh tính thiết bị đó. Đây là thiết kế bảo mật hợp lý cho một nền tảng AIoT mức cơ sở.

---

# CHƯƠNG 3: PHÂN TÍCH HỆ THỐNG

## 3.1. Mô tả bài toán và yêu cầu nghiệp vụ

Hệ thống được xây dựng để phục vụ một nghiệp vụ rõ ràng: cho phép người dùng quản lý các thiết bị ESP32 của mình thông qua giao diện web, cấu hình hành vi phần cứng của từng thiết bị, điều khiển các chân output từ xa và giám sát dữ liệu cảm biến theo thời gian thực. Về bản chất, đây là bài toán quản trị thiết bị edge trong một nền tảng phân tán có người dùng, thiết bị, dữ liệu và giao tiếp hai chiều.

Từ góc nhìn nghiệp vụ, người dùng mong muốn có một nơi tập trung để thực hiện toàn bộ vòng đời tương tác với thiết bị. Thay vì nạp firmware và theo dõi qua cổng serial như trong các mô hình thử nghiệm đơn giản, họ cần một dashboard cho phép nhìn thấy danh sách thiết bị, trạng thái online hoặc offline, thời điểm hoạt động gần nhất, mô tả thiết bị và khu vực điều khiển chuyên biệt cho từng thiết bị. Khi đi vào một thiết bị cụ thể, người dùng cần thêm, xóa hoặc chỉnh sửa cấu hình chân; sao chép device key để nạp vào firmware; xem trạng thái HIGH hoặc LOW của chân số; quan sát giá trị analog; và mở biểu đồ lịch sử của từng pin analog. Toàn bộ các thao tác này đều đã được phản ánh trong mã nguồn frontend và backend hiện có.

Yêu cầu nghiệp vụ cũng bao gồm việc phân định rạch ròi giữa người sử dụng và thiết bị. Người dùng là chủ thể ra quyết định và có quyền quản trị tài nguyên theo phạm vi sở hữu. Thiết bị là tác tử thực thi ở lớp edge, chỉ có nhiệm vụ kết nối, xác thực, nhận lệnh và gửi trạng thái. Việc tách hai vai trò này giúp hệ thống xử lý đúng logic nghiệp vụ: người dùng không thể điều khiển thiết bị không thuộc quyền của mình, và thiết bị không thể gửi dữ liệu giả danh sang một thiết bị khác.

Một yêu cầu quan trọng khác là dữ liệu phải có hai chế độ sử dụng song song: trạng thái tức thời và lịch sử phân tích. Người dùng cần nhìn thấy trạng thái gần nhất của thiết bị để điều khiển, nhưng đồng thời cũng cần xem lại lịch sử cảm biến để đánh giá xu hướng hoặc chẩn đoán vấn đề. Đây là lý do khiến hệ thống phải duy trì cả bảng pin_states và sensor_history. Về mặt nghiệp vụ, đây là sự kết hợp giữa giám sát thời gian thực và phân tích hậu nghiệm, đặt nền cho AIoT ở giai đoạn sau.

Trong tương lai, yêu cầu nghiệp vụ còn mở rộng theo hướng hệ thống không chỉ phản hồi lệnh của con người mà còn hỗ trợ suy luận và phản ứng bán tự động dựa trên mô hình AI. Khi đó, thiết bị không chỉ báo “giá trị hiện tại là bao nhiêu” mà còn có thể báo “trạng thái này bất thường” hoặc “cần kích hoạt hành động tại chỗ”. Luận văn vì vậy xem phần nghiệp vụ hiện tại là hạt nhân của một hệ thống AIoT đang được hình thành, chứ không phải một hệ thống đóng kín ở mức điều khiển GPIO đơn thuần.

## 3.2. Các tác nhân tham gia hệ thống

### 3.2.1. Người dùng cuối

Người dùng cuối là tác nhân trung tâm trong lớp ứng dụng của hệ thống. Đây là chủ thể đăng ký tài khoản, đăng nhập, tạo thiết bị, cấu hình chân, theo dõi cảm biến và phát lệnh điều khiển. Trong thiết kế hiện tại, người dùng tương tác với hệ thống thông qua giao diện React, và mọi thao tác nghiệp vụ đều phải đi qua JWT đã được cấp sau khi đăng nhập thành công.

Ở mức hành vi, người dùng cuối kỳ vọng giao diện phản hồi nhanh, trạng thái hiển thị đúng với thiết bị thật và việc quản lý nhiều thiết bị không gây nhầm lẫn. Điều đó đặt ra yêu cầu cho hệ thống về dashboard rõ ràng, room WebSocket theo thiết bị và phân quyền chặt chẽ. Trong trường hợp mở rộng sang AIoT, người dùng cuối còn là người tiếp nhận các cảnh báo hoặc kết quả suy luận do hệ thống tạo ra.

### 3.2.2. Quản trị hệ thống

Trong phạm vi mã nguồn hiện tại, chưa có một module quản trị hệ thống tách biệt với vai trò người dùng thường. Tuy nhiên, dưới góc nhìn phân tích hệ thống, tác nhân quản trị vẫn tồn tại như một vai trò logic phụ trách triển khai cơ sở dữ liệu, cấu hình biến môi trường, khởi động backend và frontend, cũng như nạp device key tương ứng vào firmware ESP32. Quản trị hệ thống có thể là giảng viên, kỹ thuật viên phòng lab hoặc chính nhóm phát triển trong giai đoạn vận hành.

Vai trò này quan trọng ở chỗ nhiều quyết định triển khai thực tế không diễn ra trên giao diện người dùng mà diễn ra ở lớp hạ tầng. Ví dụ, script start.sh khởi động PostgreSQL qua Docker Compose, mở backend NestJS và giao diện React trong các terminal khác nhau. Những thao tác như vậy thuộc về tác nhân quản trị. Khi hệ thống mở rộng, quản trị còn có trách nhiệm quản lý version mô hình AI, cập nhật firmware và giám sát chất lượng dữ liệu.

### 3.2.3. Thiết bị ESP32

ESP32 trong hệ thống không chỉ là phần cứng thụ động mà là một tác nhân mạng có hành vi rõ ràng. Sau khi được nạp firmware và device key, thiết bị tự kết nối WiFi, thiết lập WebSocket với backend, xác thực bằng Bearer token, nhận cấu hình chân từ server, đọc trạng thái phần cứng và định kỳ gửi dữ liệu lên hệ thống. Thiết bị cũng là nơi thực thi lệnh gpio:write khi người dùng điều khiển output từ web.

Việc xem thiết bị như một tác nhân riêng là cần thiết vì nó có vòng đời kết nối và trạng thái riêng biệt với người dùng. Thiết bị có thể online hoặc offline, có thể mất mạng, reconnect, hoặc gửi dữ liệu không hợp lệ. Backend phải quản lý thiết bị giống như quản lý một client độc lập. Đây là đặc điểm điển hình của AIoT phân tán.

### 3.2.4. Dịch vụ backend và cơ sở dữ liệu

Backend và cơ sở dữ liệu có thể được xem như một tác nhân dịch vụ trung tâm. Dù không phải tác nhân theo nghĩa con người hoặc thiết bị vật lý, chúng là thành phần chủ động điều phối trạng thái hệ thống. Backend xác thực, kiểm tra quyền, ghi dữ liệu, phát sự kiện realtime và quyết định thông tin nào được gửi cho ai. Database duy trì sự bền vững của trạng thái và lịch sử hệ thống.

Trong dự án này, backend không chỉ là lớp trung gian chuyển tiếp dữ liệu, mà còn là nơi áp đặt logic nghiệp vụ. Ví dụ, người dùng chỉ được cấu hình pin cho thiết bị thuộc userId của mình; pin chỉ được điều khiển nếu đã cấu hình là OUTPUT; analogValue được ghi thêm vào sensor_history; khi socket thiết bị mất kết nối thì trạng thái online được cập nhật thành false. Những luật như vậy tạo nên “luật chơi” của hệ thống, vì thế backend và database cần được phân tích như một tác nhân tổ chức trung tâm.

## 3.3. Phân tích use case

### 3.3.1. Use case đăng ký và đăng nhập

Use case đầu tiên của hệ thống là đăng ký và đăng nhập người dùng. Người dùng mới nhập email, mật khẩu và tên qua giao diện. Backend kiểm tra email đã tồn tại hay chưa; nếu chưa, mật khẩu được băm bằng bcrypt với salt rounds bằng 10 rồi lưu vào bảng users. Sau khi đăng ký thành công, backend sinh JWT và trả lại cho frontend cùng thông tin cơ bản của người dùng. Quy trình này rút ngắn đường đi nghiệp vụ, giúp người dùng đăng ký xong có thể sử dụng hệ thống ngay.

Ở use case đăng nhập, backend tìm user theo email, so khớp mật khẩu bằng bcrypt.compare và nếu hợp lệ thì phát JWT mới. Frontend nhận token, lưu trong AuthContext và dùng token đó để gọi các API bảo vệ cũng như mở WebSocket. Ý nghĩa của use case này là thiết lập phiên làm việc của con người trong hệ thống. Nếu phiên không tồn tại hoặc token không hợp lệ, frontend không thể truy cập dashboard hay điều khiển thiết bị.

### 3.3.2. Use case tạo và quản lý thiết bị

Sau khi đăng nhập, người dùng đi đến dashboard và thực hiện use case tạo thiết bị. Giao diện yêu cầu nhập tên thiết bị và mô tả tùy chọn. Backend tạo bản ghi mới trong bảng devices, gắn userId hiện tại, sinh deviceKey ngẫu nhiên 64 ký tự hex và khởi tạo isOnline bằng false. Device key sau đó được hiển thị ở trang điều khiển thiết bị để người dùng sao chép vào firmware.

Use case này có vai trò rất quan trọng vì nó là cầu nối giữa thế giới người dùng với thế giới thiết bị nhúng. Device key chính là danh tính của thiết bị. Nếu không có bước tạo thiết bị ở backend, firmware sẽ không có cách nào để chứng minh thiết bị nào đang kết nối. Ngoài tạo thiết bị, người dùng còn có thể xem danh sách thiết bị, mở trang điều khiển của từng thiết bị, cập nhật mô tả hoặc xóa thiết bị. Mọi hành vi này đều chịu ràng buộc ownership theo userId.

### 3.3.3. Use case cấu hình chân GPIO

Use case cấu hình chân cho phép người dùng định nghĩa cách từng chân của ESP32 sẽ được sử dụng. Trên DeviceControlPage, người dùng mở dialog thêm pin, nhập số chân, chọn pinMode, pinType và nhãn mô tả. Frontend gọi API /gpio/config. Backend xác minh thiết bị tồn tại và thuộc về người dùng, sau đó kiểm tra xem cấu hình của pin đó đã có chưa. Nếu có, hệ thống cập nhật; nếu chưa, hệ thống tạo mới.

Điểm đáng chú ý của use case này là sau khi lưu thành công xuống cơ sở dữ liệu, backend không dừng lại ở thao tác CRUD. Nó lập tức gửi cấu hình gpio:config xuống thiết bị qua WebSocket. Như vậy, use case cấu hình chân đồng thời là use case đồng bộ cấu hình từ cloud xuống edge. Điều này cho thấy cấu hình giao diện không chỉ phục vụ hiển thị, mà tác động trực tiếp đến hành vi của firmware.

### 3.3.4. Use case điều khiển chân output từ giao diện web

Khi một pin được cấu hình là OUTPUT và thuộc loại DIGITAL, giao diện hiển thị công tắc chuyển trạng thái. Người dùng bật hoặc tắt công tắc sẽ kích hoạt API POST /gpio/digital/write với deviceId, pinNumber và giá trị boolean mong muốn. Backend tìm thiết bị, kiểm tra quyền truy cập, xác minh pin đã được cấu hình và pinMode đúng là OUTPUT. Nếu điều kiện hợp lệ, backend lưu trạng thái mới vào bảng pin_states và gửi sự kiện gpio:write tới ESP32 tương ứng.

Sau khi thiết bị thực thi digitalWrite, firmware gửi lại trạng thái để backend phát pin:state cho các web client. Cách làm này giúp giao diện không chỉ dựa vào phản hồi đồng bộ của HTTP mà còn được xác nhận lại bởi dòng trạng thái từ thiết bị. Đây là điểm rất đáng giá trong các hệ thống điều khiển thật, bởi nó giảm nguy cơ UI hiển thị một trạng thái mà phần cứng chưa thực thi được.

### 3.3.5. Use case nhận dữ liệu cảm biến và hiển thị thời gian thực

Thiết bị ESP32 định kỳ đọc dữ liệu cảm biến và trạng thái pin. Mỗi khi có dữ liệu mới, firmware gửi sự kiện gpio:state chứa pinNumber cùng digitalValue hoặc analogValue. Backend nhận dữ liệu qua WebSocketGateway, xác định deviceId, ghi dữ liệu vào pin_states và nếu là analogValue thì ghi thêm vào sensor_history. Sau đó server phát pin:state và sensor:update cho các client đang theo dõi room của thiết bị.

Trên frontend, DeviceControlPage lắng nghe pin:state để cập nhật trạng thái hiển thị của từng pin theo thời gian thực. Với pin analog, người dùng còn có thể xem biểu đồ thông qua component SensorChart dùng thư viện recharts. Use case này thể hiện đúng tinh thần dashboard giám sát trực tuyến: dữ liệu phát sinh ở edge, đi qua backend, được ghi vào database và đồng thời hiển thị gần như tức thì trên giao diện.

### 3.3.6. Use case lưu lịch sử và truy vấn biểu đồ cảm biến

Không giống trạng thái số vốn chủ yếu phục vụ phản hồi tức thời, dữ liệu analog có giá trị lớn ở khía cạnh lịch sử. Mỗi giá trị analog được backend lưu vào sensor_history với deviceId, pinNumber, value và timestamp. Khi người dùng muốn xem biểu đồ, frontend gọi API /gpio/history/:deviceId/:pinNumber cùng khoảng thời gian from và to nếu có. Backend trả về tối đa 1000 điểm theo thứ tự thời gian tăng dần.

Use case này giúp người dùng quan sát xu hướng thay đổi của tín hiệu và tạo ra nền dữ liệu cho phân tích hậu nghiệm. Đây cũng chính là use case gắn chặt nhất với định hướng AI, bởi lịch sử chuỗi thời gian là nguyên liệu cho huấn luyện mô hình phát hiện bất thường, phân loại trạng thái hoặc dự báo. Có thể nói, sensor_history là chiếc cầu dữ liệu nối từ IoT sang AIoT trong toàn bộ hệ thống.

### 3.3.7. Use case đồng bộ trạng thái thiết bị online/offline

Trạng thái online hoặc offline là một use case nhỏ về giao diện nhưng có ý nghĩa lớn về niềm tin vận hành. Khi ESP32 kết nối thành công, backend ghi lastSeen, đặt isOnline = true và phát device:online tới các client. Khi socket bị ngắt, backend cập nhật ngược lại isOnline = false và tiếp tục phát sự kiện. DashboardPage dùng thông tin này để hiển thị chip Online hoặc Offline cạnh mỗi thiết bị, còn DeviceControlPage dùng nó để phản ánh tình trạng kết nối của thiết bị đang mở.

Use case này làm rõ rằng hệ thống không chỉ cần dữ liệu cảm biến, mà còn phải quản lý sức khỏe truyền thông của thiết bị. Trong AIoT, đây là thông tin thiết yếu vì một cảnh báo thông minh từ edge sẽ vô nghĩa nếu trung tâm không biết thiết bị có còn online để gửi tiếp trạng thái hay không.

## 3.4. Phân tích yêu cầu chức năng

### 3.4.1. Nhóm chức năng xác thực và phân quyền

Nhóm chức năng xác thực và phân quyền bao gồm đăng ký người dùng, đăng nhập, sinh JWT, kiểm tra token ở backend, xác thực thiết bị bằng device key và tách biệt phạm vi truy cập giữa người dùng với thiết bị. Đây là nhóm chức năng nền móng vì mọi nghiệp vụ khác đều phụ thuộc vào nó. Nếu xác thực không chặt, hệ thống sẽ không đảm bảo được ai được tạo thiết bị, ai được điều khiển pin và dữ liệu nào là do thiết bị nào gửi lên.

Yêu cầu chức năng cụ thể của nhóm này là: cho phép tạo tài khoản mới nếu email chưa tồn tại; từ chối đăng nhập nếu thông tin sai; cho phép gọi API bảo vệ khi token hợp lệ; cho phép thiết bị kết nối WebSocket nếu device key tồn tại; từ chối ngay socket không có thông tin xác thực hợp lệ. Ngoài ra, mọi thao tác trên deviceId đều phải được kiểm tra quyền sở hữu dựa trên userId đang đăng nhập.

### 3.4.2. Nhóm chức năng quản lý thiết bị

Nhóm chức năng quản lý thiết bị bao gồm tạo, xem, cập nhật và xóa thiết bị. Khi tạo thiết bị, hệ thống phải sinh khóa định danh duy nhất. Khi truy vấn danh sách, hệ thống phải trả về đúng những thiết bị thuộc người dùng hiện tại. Khi xem chi tiết, hệ thống phải cung cấp cả pinConfigs. Khi xóa thiết bị, dữ liệu liên quan ở các bảng phụ phải được xóa theo onDelete: CASCADE hoặc logic tương đương.

Yêu cầu ở đây không chỉ là CRUD cơ bản, mà còn là đảm bảo tính nhất quán của vòng đời thiết bị. Nếu một thiết bị bị xóa, các cấu hình pin, trạng thái pin và lịch sử cảm biến của nó không được để lại như các orphan record gây bẩn dữ liệu. Cấu trúc quan hệ hiện tại của TypeORM đã hỗ trợ tốt cho yêu cầu này.

### 3.4.3. Nhóm chức năng điều khiển GPIO

Nhóm chức năng điều khiển GPIO bao gồm cấu hình pin, xóa cấu hình pin, đọc trạng thái số, đọc giá trị analog và ghi trạng thái output từ giao diện web. Hệ thống phải cho phép người dùng định nghĩa mode và type của pin, sau đó áp dụng cấu hình xuống thiết bị. Với pin OUTPUT, hệ thống phải cho phép gửi lệnh HIGH hoặc LOW. Với pin DIGITAL hoặc ANALOG đầu vào, hệ thống phải cho phép truy vấn trạng thái mới nhất hoặc lịch sử dữ liệu tùy ngữ cảnh.

Một yêu cầu chức năng quan trọng là mọi lệnh điều khiển phải đi kèm xác thực, kiểm tra ownership và kiểm tra tính hợp lệ của cấu hình pin. Điều này tránh trường hợp người dùng gửi lệnh tới một pin chưa cấu hình hoặc không phải pin OUTPUT. Đó là lý do backend thực hiện các bước kiểm tra trước khi phát lệnh xuống thiết bị.

### 3.4.4. Nhóm chức năng giám sát dữ liệu cảm biến

Nhóm chức năng này bao gồm việc nhận dữ liệu từ ESP32, lưu trạng thái mới nhất, lưu lịch sử analog và phục vụ dữ liệu cho dashboard hoặc biểu đồ. Hệ thống phải đảm bảo rằng dữ liệu từ thiết bị được gắn với đúng deviceId, pinNumber và timestamp. Dữ liệu analog cần được lưu ở hai lớp: pin_states để giữ bản ghi gần nhất và sensor_history để phục vụ phân tích chuỗi thời gian.

Yêu cầu chức năng của nhóm này cũng bao gồm truy vấn theo khoảng thời gian, giới hạn số điểm trả về và đồng bộ tức thì với UI qua WebSocket. Nếu chỉ có lưu trữ mà không có phát realtime, hệ thống sẽ mất đi tính tương tác sống. Nếu chỉ có realtime mà không lưu lịch sử, hệ thống sẽ không thể hỗ trợ phân tích dài hạn hay AI. Hệ thống hiện tại đáp ứng được cả hai yêu cầu này ở mức nền tảng.

### 3.4.5. Nhóm chức năng đồng bộ thời gian thực

Đồng bộ thời gian thực là nhóm chức năng làm cho hệ thống có chất lượng vận hành cao hơn một ứng dụng web thông thường. Hệ thống phải hỗ trợ thiết bị kết nối WebSocket, người dùng kết nối WebSocket, client tham gia room của từng thiết bị và nhận sự kiện khi có thay đổi trạng thái. Người dùng đang mở DeviceControlPage phải thấy pin thay đổi gần như ngay khi thiết bị gửi dữ liệu hoặc khi người dùng khác điều khiển cùng thiết bị.

Nhóm chức năng này còn bao gồm phát trạng thái online hoặc offline, gửi cấu hình pin khi thiết bị vừa kết nối và broadcast sensor update khi có analogValue mới. Đây là hạt nhân của trải nghiệm realtime trong hệ thống, và cũng là nền tảng để hiển thị cảnh báo AI trong tương lai.

### 3.4.6. Nhóm chức năng hỗ trợ triển khai AIoT trong tương lai

Mặc dù repo hiện chưa có mã AI, hệ thống vẫn cần được nhìn nhận dưới góc độ chức năng hỗ trợ AIoT. Nhóm chức năng này bao gồm lưu được dữ liệu cảm biến theo thời gian, gắn dữ liệu với thiết bị và pin, duy trì device identity, hỗ trợ phát thông tin mới lên UI theo thời gian thực và có một firmware đủ linh hoạt để chèn thêm pipeline suy luận. Những chức năng này không tạo ra AI trực tiếp nhưng là “hạ tầng tiền AI”.

Nếu thiếu các chức năng này, việc triển khai AI sẽ rất chắp vá. Chẳng hạn, nếu không có sensor_history thì không có dữ liệu huấn luyện; nếu không có device key thì khó quản lý model theo thiết bị; nếu không có WebSocket thì kết quả suy luận không thể phát lên dashboard kịp thời. Vì vậy, nhóm chức năng này xứng đáng được tách riêng như một góc nhìn phân tích hệ thống.

## 3.5. Phân tích yêu cầu phi chức năng

### 3.5.1. Hiệu năng

Về hiệu năng, hệ thống phải đảm bảo hai chuỗi tác vụ chính hoạt động ổn định: chuỗi điều khiển từ web xuống thiết bị và chuỗi báo trạng thái từ thiết bị lên web. Độ trễ của chuỗi điều khiển cần thấp để người dùng cảm nhận được tính phản hồi tức thời. Chu kỳ đọc sensor một giây hiện tại cho thấy backend và database phải đủ năng lực xử lý số lượng bản ghi tương ứng khi hệ thống mở rộng từ một thiết bị lên nhiều thiết bị. Vì vậy, hiệu năng không thể chỉ được hiểu ở nghĩa “API trả nhanh”, mà phải hiểu như tổng hợp của thời gian mạng, xử lý ứng dụng, ghi cơ sở dữ liệu và broadcast realtime.

### 3.5.2. Độ tin cậy

Hệ thống phải hoạt động ổn định trong điều kiện mạng có thể chập chờn. Firmware hiện tại đã có cơ chế reconnect WiFi và tự khởi tạo lại WebSocket theo chu kỳ năm giây. Backend cập nhật trạng thái online hoặc offline khi socket kết nối hoặc ngắt. Đây là các cơ chế cơ sở để bảo đảm độ tin cậy. Trong tương lai, độ tin cậy còn phải bao gồm cả việc buffer dữ liệu tạm thời ở edge khi mất mạng hoặc cơ chế gửi bù sau khi kết nối lại.

### 3.5.3. Khả năng mở rộng

Khả năng mở rộng được thể hiện ở việc hệ thống có thể tăng số lượng người dùng, số lượng thiết bị, số lượng pin và lượng dữ liệu cảm biến mà không buộc phải thiết kế lại hoàn toàn. Kiến trúc module của NestJS, room-based WebSocket và mô hình dữ liệu tách rời thành nhiều bảng là các yếu tố hỗ trợ mở rộng. Tuy nhiên, khi số lượng sensor_history tăng mạnh, hệ thống có thể cần tối ưu thêm về indexing, phân vùng dữ liệu hoặc dùng time-series extension. Đây là giới hạn tự nhiên của phiên bản hiện tại và cũng là một điểm cần được luận văn chỉ ra rõ.

### 3.5.4. Bảo mật

Bảo mật của hệ thống nằm ở ba lớp chính. Lớp thứ nhất là bảo mật định danh người dùng bằng email, mật khẩu băm bcrypt và JWT. Lớp thứ hai là bảo mật định danh thiết bị bằng device key. Lớp thứ ba là bảo mật phân quyền tài nguyên dựa trên userId. Hệ thống hiện đáp ứng tốt mức bảo mật cơ bản cho môi trường thử nghiệm và triển khai nhỏ. Tuy nhiên, để đạt mức cao hơn, có thể cần bổ sung TLS, xoay vòng khóa thiết bị, refresh token hoặc audit log đầy đủ. Việc phân tích đúng mức này giúp luận văn không phóng đại hiện trạng nhưng vẫn chỉ ra được nền móng bảo mật đã có.

### 3.5.5. Khả năng bảo trì và phát triển

Khả năng bảo trì của hệ thống được đảm bảo nhờ cấu trúc mô-đun khá rõ. Frontend tách page, api, context và component. Backend tách controller, service, DTO và entity. Database được mô tả qua TypeORM entity. Firmware tách phần kết nối, xử lý event và logic pin. Cách tổ chức này giúp người phát triển mới có thể đọc và sửa từng lớp mà không cần hiểu toàn bộ hệ thống ngay lập tức.

Khả năng phát triển còn thể hiện ở việc có thể thêm loại pin, thêm endpoint, thêm kiểu hiển thị UI hoặc thêm pipeline AI mà không cần phá hỏng cấu trúc hiện tại. Đây là điểm rất quan trọng đối với một đề tài tốt nghiệp có định hướng tiếp nối sau khi bảo vệ xong.

## 3.6. Ràng buộc hệ thống và thách thức kỹ thuật

### 3.6.1. Ràng buộc tài nguyên trên ESP32

Ràng buộc rõ nhất của hệ thống nằm ở ESP32. Thiết bị vừa phải duy trì WiFi, vừa phải giữ WebSocket, vừa phải parse JSON, vừa phải đọc sensor, vừa phải quản lý trạng thái pin. Nếu bổ sung AI, phần tài nguyên còn lại cho mô hình sẽ bị thu hẹp đáng kể. Đây là lý do mọi giải pháp Edge AI cho hệ thống phải ưu tiên mô hình nhỏ, dữ liệu đầu vào gọn và lượng tử hóa mạnh.

### 3.6.2. Ràng buộc kết nối mạng và độ trễ

Kết nối WiFi trong môi trường thực tế có thể không ổn định, đặc biệt nếu nhiều thiết bị cùng hoạt động hoặc điểm truy cập nằm xa. Vì vậy, hệ thống phải chấp nhận khả năng mất gói, trễ kết nối lại hoặc gián đoạn ngắn. Độ trễ mạng cũng ảnh hưởng trực tiếp đến trải nghiệm điều khiển. Đây là lý do Edge AI trở nên hấp dẫn: nếu có thể quyết định một số hành động ở edge, hệ thống sẽ ít phụ thuộc vào round-trip time qua server hơn.

### 3.6.3. Ràng buộc đồng bộ giữa web, server và thiết bị

Một thách thức quan trọng là đảm bảo ba trạng thái luôn gần nhau: trạng thái mà người dùng nhìn thấy, trạng thái mà backend đã lưu và trạng thái thật trên phần cứng. Trong một hệ thống phân tán, ba trạng thái này không nhất thiết luôn trùng nhau tại mọi thời điểm do độ trễ và bất định mạng. Hệ thống hiện xử lý vấn đề này bằng cách lưu lệnh điều khiển vào pin_states, phát lệnh xuống thiết bị và tiếp tục lắng nghe phản hồi pin:state từ MCU. Tuy nhiên, đây vẫn là một vùng cần quan sát kỹ nếu mở rộng quy mô.

### 3.6.4. Ràng buộc dữ liệu khi tích hợp AI

Muốn tích hợp AI, dữ liệu phải đủ sạch, đủ đại diện và có nhãn hoặc tiêu chí phát hiện bất thường phù hợp. Trong khi đó, sensor_history hiện mới lưu giá trị analog thô và timestamp. Đây là nền tốt nhưng chưa đủ cho mọi bài toán AI. Nhóm phát triển sẽ cần xác định rõ loại bài toán, ví dụ phân loại trạng thái hay phát hiện bất thường không giám sát, để từ đó quyết định cách thu thập và gán nhãn dữ liệu. Đây là thách thức thường bị xem nhẹ trong các đề tài AIoT, nhưng thực tế lại là yếu tố quyết định thành công của mô hình.

## 3.7. Kịch bản hoạt động tổng quát của hệ thống

Kịch bản hoạt động tổng quát của hệ thống có thể mô tả như sau. Trước hết, quản trị hệ thống khởi động PostgreSQL bằng Docker Compose, sau đó khởi động backend NestJS ở cổng 3000 và UI React ở cổng 3010. Người dùng truy cập giao diện web, đăng ký hoặc đăng nhập để lấy JWT. Sau đó họ vào dashboard, tạo một thiết bị mới và nhận device key. Device key này được chèn vào firmware ESP32.

Tiếp theo, ESP32 khởi động, kết nối tới WiFi, mở WebSocket tới backend, gửi device key trong header Authorization và được backend xác thực. Nếu hợp lệ, backend đánh dấu thiết bị online, cho socket tham gia room thiết bị và gửi lại toàn bộ cấu hình pin đang có. Firmware nhận cấu hình, thiết lập pin tương ứng và gửi trạng thái ban đầu về server.

Khi người dùng mở trang điều khiển của thiết bị, frontend gọi API để lấy pinConfigs và đồng thời tham gia room WebSocket của device đó. Từ thời điểm này, mọi thay đổi trạng thái pin do thiết bị gửi lên hoặc do người dùng phát lệnh sẽ được phản ánh trực tiếp trên giao diện. Người dùng có thể thêm pin mới, xóa pin, bật hoặc tắt output, xem trạng thái online hoặc offline và mở biểu đồ dữ liệu analog. Song song, ESP32 tiếp tục gửi heartbeat và báo trạng thái định kỳ.

Nếu trong tương lai tích hợp AI, kịch bản sẽ được mở rộng bằng cách thêm bước suy luận ngay sau khi thu thập đủ một cửa sổ dữ liệu cảm biến trên ESP32. Kết quả suy luận có thể được gửi lên backend như một event riêng, được lưu xuống database và hiển thị trên UI như một lớp thông tin cao hơn. Khi đó, hệ thống sẽ chuyển từ giám sát thiết bị sang giám sát trạng thái thông minh của thiết bị.

---

# CHƯƠNG 4: THIẾT KẾ KIẾN TRÚC

## 4.1. Thiết kế kiến trúc tổng thể hệ thống

### 4.1.1. Mô hình kiến trúc nhiều lớp

Hệ thống được thiết kế theo mô hình nhiều lớp nhằm tách biệt rõ trách nhiệm giữa trình bày, nghiệp vụ, lưu trữ và thực thi tại biên. Cách thiết kế này đặc biệt phù hợp với AIoT vì mỗi lớp có đặc tính tài nguyên, độ trễ và kiểu dữ liệu khác nhau. Nếu dồn toàn bộ logic vào một lớp duy nhất, hệ thống sẽ khó bảo trì, khó mở rộng và rất khó bổ sung AI ở vị trí hợp lý.

Lớp thứ nhất là lớp trình bày, gồm giao diện web React và các context quản lý phiên đăng nhập, kết nối WebSocket. Lớp này chịu trách nhiệm tiếp nhận thao tác của người dùng, trình bày trạng thái thiết bị, biểu đồ và kết quả thời gian thực. Lớp thứ hai là lớp dịch vụ ứng dụng, hiện thực bằng NestJS. Lớp này tiếp nhận HTTP request và WebSocket event, kiểm tra xác thực, phân quyền, thực thi nghiệp vụ và điều phối dữ liệu giữa UI, database và ESP32. Lớp thứ ba là lớp dữ liệu, được xây dựng trên PostgreSQL và TypeORM, đảm nhiệm lưu trữ bền vững cho người dùng, thiết bị, cấu hình pin, trạng thái pin và lịch sử cảm biến. Lớp thứ tư là lớp edge device, nơi ESP32 tương tác trực tiếp với thế giới vật lý và thực hiện các tác vụ gần phần cứng.

Thiết kế nhiều lớp mang lại hai lợi ích lớn. Lợi ích thứ nhất là mỗi lớp có thể được tối ưu theo mục tiêu riêng: UI tối ưu tương tác, backend tối ưu luồng nghiệp vụ, database tối ưu nhất quán và truy vấn, ESP32 tối ưu độ trễ và tài nguyên. Lợi ích thứ hai là hệ thống có thể tiến hóa theo từng lớp. Chẳng hạn, AI có thể được bổ sung vào ESP32 mà không cần viết lại giao diện; hoặc có thể thêm dịch vụ huấn luyện ở backend mà không phải thay firmware điều khiển GPIO cơ bản.

### 4.1.2. Sơ đồ kiến trúc tổng thể

```text
+------------------+        +-------------------+        +------------------+
|  Web Frontend    | <----> |  Backend Server   | <----> |  SQL Database    |
|  React UI        |        |  NestJS + WS/API  |        |  PostgreSQL      |
+------------------+        +-------------------+        +------------------+
          ^                           ^
          |                           |
          +---------------------------+
                      WebSocket / HTTP
                              |
                      +------------------+
                      |   ESP32 Client    |
                      |  GPIO + Sensors   |
                      +------------------+
```

### 4.1.3. Phân rã vai trò của từng thành phần

Frontend giữ vai trò lớp tương tác người dùng. Nó tiếp nhận đầu vào nghiệp vụ như đăng nhập, tạo thiết bị, cấu hình pin và điều khiển output. Đồng thời, nó tiêu thụ dữ liệu thời gian thực do backend phát ra. Trong một hệ thống AIoT, frontend không chỉ là nơi hiển thị dữ liệu, mà là nơi hợp nhất dữ liệu sống, dữ liệu lịch sử và kết quả suy luận thành một ngữ cảnh có thể hiểu được bởi con người.

Backend là trung tâm điều phối. Nó kết nối giữa danh tính người dùng, danh tính thiết bị, dữ liệu lưu trữ và sự kiện realtime. Đây là nơi kiến trúc được “chốt quy tắc”: ai được điều khiển thiết bị nào, pin nào được phép ghi, event nào phát tới ai và dữ liệu nào phải lưu. Khi AI xuất hiện, backend còn có thể chịu trách nhiệm phiên bản hóa mô hình, phân phối cấu hình suy luận hoặc ghi lại kết quả inference.

Database là bộ nhớ có cấu trúc của hệ thống. Mọi đối tượng quan trọng đều được gắn định danh và quan hệ rõ ràng. Vai trò của database không chỉ là lưu lâu dài, mà còn là làm mỏ dữ liệu cho phân tích hệ thống và huấn luyện mô hình. ESP32 là lớp tiếp xúc vật lý, nơi lệnh điều khiển được biến thành tác động phần cứng và tín hiệu phần cứng được biến thành dữ liệu số. Trong kiến trúc AIoT, đây là vị trí tự nhiên để triển khai Edge AI.

## 4.2. Thiết kế Frontend

### 4.2.1. Kiến trúc giao diện người dùng

Kiến trúc frontend của hệ thống theo hướng single-page application với React Router điều hướng giữa các trang. Cách tổ chức này giúp người dùng chuyển đổi mượt giữa các tác vụ mà không phải tải lại toàn bộ ứng dụng. Các trang login và register xử lý xác thực; dashboard trình bày danh sách thiết bị; device control cung cấp không gian thao tác chuyên sâu cho từng thiết bị. Việc tách page theo chức năng làm cho cấu trúc giao diện tương thích tốt với cấu trúc nghiệp vụ của backend.

Ngoài page, frontend còn có hai context quan trọng. AuthContext quản lý trạng thái người dùng và token; WebSocketContext quản lý kết nối socket, trạng thái connected và các thao tác join hoặc leave device room. Nhờ đó, page không phải tự quản lý toàn bộ chi tiết kết nối mà chỉ tiêu thụ các năng lực đã được đóng gói. Đây là quyết định thiết kế hợp lý để tránh lặp logic và làm giao diện dễ bảo trì hơn.

### 4.2.2. Các module chính của frontend

Module giao diện đăng nhập và đăng ký chịu trách nhiệm cho vòng đời xác thực người dùng. Nó gửi dữ liệu tới auth API, nhận token và khởi tạo phiên người dùng ở client. Module dashboard chịu trách nhiệm tải danh sách thiết bị, hiển thị trạng thái online hoặc offline, tạo thiết bị mới và xóa thiết bị. Đây là màn hình quản trị tài nguyên ở cấp cao nhất.

Module device control là module phức tạp nhất của frontend. Nó hiển thị device key để nạp vào firmware, lấy pinConfigs hiện có, truy vấn trạng thái hiện tại của từng pin, cho phép thêm hoặc xóa cấu hình pin, cho phép bật hoặc tắt pin output, và lắng nghe cập nhật realtime từ socket. Module chart dùng recharts để vẽ lịch sử cảm biến, giúp người dùng không chỉ quan sát giá trị tức thời mà còn nhìn được xu hướng theo thời gian. Nhìn từ góc độ kiến trúc, device control chính là nơi ba lớp dữ liệu gặp nhau: dữ liệu cấu hình, dữ liệu trạng thái tức thời và dữ liệu lịch sử.

### 4.2.3. Luồng tương tác người dùng với hệ thống

Luồng tương tác bắt đầu từ thao tác đăng nhập. Sau khi token được cấp, frontend mở WebSocket và chuyển sang dashboard. Tại dashboard, người dùng có thể tạo thiết bị hoặc đi vào trang điều khiển của một thiết bị. Khi vào device control, frontend thực hiện hai nhánh song song: gọi REST API để lấy dữ liệu nền và tham gia room WebSocket để nhận cập nhật sống. Đây là một thiết kế tốt vì REST thích hợp cho tải dữ liệu ban đầu, còn WebSocket thích hợp cho thay đổi phát sinh sau đó.

Khi người dùng cấu hình pin, frontend gửi request lên backend và sau đó refresh lại danh sách pin. Khi người dùng điều khiển output, frontend gửi request ghi trạng thái rồi cập nhật local state, đồng thời vẫn lắng nghe pin:state như nguồn xác nhận mới nhất. Luồng tương tác này phản ánh một nguyên tắc quan trọng trong hệ thống realtime: không nên chỉ dựa vào optimistic update, mà cần có dòng phản hồi từ hệ thống thật để hợp thức hóa trạng thái hiển thị.

### 4.2.4. Cơ chế quản lý trạng thái xác thực và phiên đăng nhập

Quản lý trạng thái xác thực ở frontend được thực hiện thông qua AuthContext. Sau khi đăng nhập hoặc đăng ký thành công, token JWT được lưu ở client và được đính kèm vào các request qua axiosInstance. Điều này đảm bảo mọi request tới backend đều mang định danh phiên hiện tại. Nếu người dùng logout, token bị xóa, socket bị ngắt và các trang cần xác thực sẽ không còn truy cập được.

Cơ chế này có hai ưu điểm. Thứ nhất, nó tập trung hóa logic phiên người dùng, tránh việc mỗi page phải tự xử lý token. Thứ hai, nó tạo điều kiện để WebSocketContext dùng chung token cho handshake socket. Trong AIoT, nơi một giao diện có thể tiêu thụ nhiều luồng dữ liệu nhạy cảm theo thiết bị, việc nhất quán hóa xác thực ở lớp client là rất quan trọng.

### 4.2.5. Cơ chế nhận và hiển thị dữ liệu thời gian thực

WebSocketContext tạo socket tới backend bằng socket.io-client và truyền token trong handshake auth. Sau khi kết nối thành công, page có thể gọi joinDevice(deviceId) để tham gia room tương ứng. DeviceControlPage lắng nghe các sự kiện pin:state và device:online. Khi nhận pin:state, nó cập nhật map pinStates cục bộ theo pinNumber. Khi nhận device:online, nó cập nhật trạng thái kết nối của thiết bị. Nhờ cấu trúc này, UI có thể phản ứng gần như tức thì với thay đổi từ ESP32 hoặc từ thao tác của người dùng khác.

Ở góc nhìn thiết kế, việc phân biệt dữ liệu nền với dữ liệu sống là rất quan trọng. Dữ liệu nền được nạp bằng REST để đảm bảo có snapshot ban đầu đầy đủ. Dữ liệu sống được duy trì qua WebSocket để đảm bảo tính kịp thời. Cách kết hợp này giúp giảm phụ thuộc vào polling, tiết kiệm băng thông và phù hợp với đặc tính của hệ thống điều khiển thời gian thực.

## 4.3. Thiết kế Backend Server

### 4.3.1. Kiến trúc module của backend

Backend được thiết kế theo mô hình module của NestJS. AppModule nạp ConfigModule toàn cục, DatabaseModule, AuthModule, UsersModule, DevicesModule, GpioModule và WebsocketModule. Mỗi module có controller tiếp nhận request, service thực thi nghiệp vụ và trong nhiều trường hợp có DTO để kiểm tra dữ liệu đầu vào. Cấu trúc này làm backend vừa rõ ràng về chức năng, vừa phù hợp với nguyên tắc separation of concerns.

AuthModule xử lý đăng ký và đăng nhập. DevicesModule quản lý thiết bị và heartbeat. GpioModule quản lý cấu hình pin, trạng thái pin, lịch sử cảm biến và điều khiển output. WebsocketModule quản lý socket cho cả người dùng lẫn thiết bị. DatabaseModule tập trung toàn bộ cấu hình TypeORM tới PostgreSQL. Đây là cách phân rã điển hình cho một nền tảng AIoT quy mô nhỏ đến vừa.

### 4.3.2. Module xác thực người dùng và thiết bị

Module xác thực của hệ thống được thiết kế theo hai nhánh. Nhánh người dùng sử dụng AuthController và AuthService. Khi đăng ký, AuthService kiểm tra email trùng, băm mật khẩu bằng bcrypt và sinh JWT chứa email cùng sub là user.id. Khi đăng nhập, AuthService thực hiện xác thực tương tự và trả lại JWT mới. Trên các API cần bảo vệ, JwtAuthGuard được dùng để giải mã và xác nhận token.

Nhánh thiết bị sử dụng DeviceAuthGuard cho một số endpoint HTTP dành cho thiết bị và logic xác thực trực tiếp trong WebSocketGateway cho các socket thiết bị. Thiết bị gửi Bearer token là device key. Gateway gọi devicesService.getDeviceByKey để kiểm tra. Nếu thành công, socket được gắn cờ isDevice = true, lưu deviceId và cho tham gia room device tương ứng. Thiết kế này vừa thực dụng, vừa bám đúng hành vi mạng thực tế của firmware ESP32.

### 4.3.3. Module quản lý thiết bị

DevicesModule chịu trách nhiệm cho vòng đời của thiết bị ở mức metadata. DevicesService.createDevice sinh deviceKey bằng crypto.randomBytes(32).toString('hex'), lưu userId, name, description và khởi tạo isOnline = false. Service cũng hỗ trợ lấy danh sách thiết bị theo userId, xem chi tiết thiết bị, cập nhật metadata, xóa thiết bị, cập nhật heartbeat và đánh dấu offline khi socket ngắt.

Thiết kế của module này đáng chú ý ở chỗ nó tách rõ metadata quản trị khỏi dữ liệu trạng thái cảm biến. Device chỉ lưu những gì phục vụ định danh và sức khỏe kết nối: name, deviceKey, description, isOnline, lastSeen. Các dữ liệu biến thiên nhanh được chuyển sang các bảng riêng. Đây là một lựa chọn thiết kế dữ liệu đúng đắn vì tránh trộn metadata chậm thay đổi với dòng dữ liệu thời gian thực.

### 4.3.4. Module điều khiển GPIO

GpioModule là trái tim nghiệp vụ của hệ thống. Khi người dùng cấu hình pin, GpioService kiểm tra ownership và tạo hoặc cập nhật PinConfig. Sau đó service gọi websocketGateway.sendGpioConfigToDevice để đẩy thay đổi xuống ESP32. Khi người dùng điều khiển output, service kiểm tra pin đã là OUTPUT hay chưa, ghi trạng thái vào PinState, gửi lệnh gpio:write tới thiết bị và phát trạng thái mới tới UI. Khi thiết bị gửi trạng thái, service ghi vào PinState và, nếu là analog, ghi thêm vào SensorHistory.

Có thể thấy GpioService là nơi giao nhau của bốn mối quan hệ: người dùng, thiết bị, dữ liệu hiện thời và dữ liệu lịch sử. Thiết kế này giúp tập trung nghiệp vụ GPIO vào một lớp thay vì để controller hoặc gateway chứa quá nhiều logic. Khi mở rộng sang AI, một phần logic xử lý kết quả suy luận cũng có thể được đưa vào một service tương tự để giữ được cấu trúc gọn gàng.

### 4.3.5. Module WebSocket Gateway

WebsocketGateway chịu trách nhiệm kết nối thời gian thực giữa ba loại đối tượng: user socket, device socket và room theo thiết bị. Khi có một socket mới, gateway kiểm tra header Authorization trước. Nếu token là device key hợp lệ, socket được xem là thiết bị. Nếu token là JWT hợp lệ, socket được xem là người dùng. Nếu không có xác thực hợp lệ, socket bị ngắt ngay. Thiết kế này cho thấy gateway vừa là bộ định tuyến dữ liệu, vừa là bộ thực thi xác thực cấp socket.

Gateway duy trì ba cấu trúc dữ liệu chính: userSockets là map userId sang tập socketId, deviceSockets là map deviceId sang socketId và socketToDevice là map socketId sang deviceId. Nhờ đó, hệ thống dễ dàng xác định socket nào tương ứng với thiết bị nào hoặc user nào. Khi thiết bị vừa kết nối, gateway còn gọi sendPinConfigToDevice để gửi cấu hình hiện tại xuống thiết bị. Khi nhận gpio:state, gateway cập nhật cơ sở dữ liệu qua GpioService rồi phát pin:state tới room device:${deviceId}. Đây là luồng realtime trung tâm của toàn bộ hệ thống.

### 4.3.6. Luồng xử lý yêu cầu từ UI đến thiết bị

Khi người dùng điều khiển một output trên giao diện, luồng xử lý diễn ra theo nhiều bước có thứ tự. Bước một, frontend gửi POST /gpio/digital/write kèm JWT. Bước hai, JwtAuthGuard xác thực người dùng. Bước ba, GpioService xác minh thiết bị thuộc người dùng và pin đã được cấu hình là OUTPUT. Bước bốn, backend lưu trạng thái mới vào PinState để có dấu vết dữ liệu. Bước năm, backend gửi sự kiện gpio:write tới device socket tương ứng. Bước sáu, gateway phát trạng thái mới tới các web client quan tâm để giao diện phản ứng ngay.

Sơ đồ text của luồng này có thể mô tả như sau:

```text
User Action
    |
    v
React DeviceControlPage
    |
    v
POST /gpio/digital/write + JWT
    |
    v
NestJS JwtAuthGuard -> GpioService
    |
    +--> verify ownership
    +--> verify pin mode == OUTPUT
    +--> save pin state
    |
    v
WebsocketGateway.sendGpioWriteToDevice()
    |
    v
ESP32 executes digitalWrite()
    |
    v
ESP32 reports updated state
    |
    v
Gateway broadcasts pin:state -> UI
```

Luồng này cho thấy server đóng vai trò “bộ hòa giải” giữa ý định người dùng và trạng thái thiết bị, thay vì cho frontend giao tiếp trực tiếp với ESP32. Cách làm đó tăng tính kiểm soát, tính bảo mật và khả năng ghi vết.

### 4.3.7. Luồng xử lý dữ liệu từ thiết bị đến database và UI

Khi ESP32 gửi dữ liệu cảm biến, luồng xử lý bắt đầu ở WebSocketGateway. Gateway nhận gpio:state, lấy deviceId từ socket hoặc từ deviceKey nếu cần, sau đó gọi GpioService.updatePinState hoặc savePinStateFromDevice tùy ngữ cảnh. GpioService tạo PinState mới với timestamp hiện tại. Nếu gói dữ liệu chứa analogValue, hệ thống tạo thêm một bản ghi SensorHistory. Sau đó gateway hoặc service phát pin:state và sensor:update tới room tương ứng cho các client web.

Đặc biệt, việc ghi dữ liệu được chia làm hai mức. PinState là bảng lưu “ảnh chụp trạng thái” mới nhất theo thời điểm. SensorHistory là bảng lưu chuỗi thời gian cho dữ liệu analog. Nhờ vậy, UI có thể vừa truy vấn nhanh giá trị gần nhất, vừa lấy chuỗi dữ liệu để vẽ biểu đồ. Thiết kế hai tầng lưu trữ này là một lựa chọn kiến trúc rất quan trọng của hệ thống.

## 4.4. Thiết kế cơ sở dữ liệu SQL

### 4.4.1. Mô hình dữ liệu tổng quát

Mô hình dữ liệu tổng quát của hệ thống có thể tóm tắt bằng chuỗi quan hệ: User sở hữu nhiều Device; mỗi Device có nhiều PinConfig, nhiều PinState và nhiều SensorHistory. Trong đó PinConfig mô tả cách dùng chân; PinState mô tả trạng thái tại các thời điểm; SensorHistory mô tả chuỗi giá trị analog dùng cho phân tích sâu hơn.

Sơ đồ quan hệ khái quát:

```text
users (1) ----- (N) devices
devices (1) --- (N) pin_configs
devices (1) --- (N) pin_states
devices (1) --- (N) sensor_history
```

Việc chọn mô hình quan hệ thay vì lưu một document lớn cho mỗi thiết bị là phù hợp vì các thực thể có ràng buộc rõ ràng, và nhiều truy vấn cần lọc theo trường cụ thể như deviceId, pinNumber, timestamp. Đây là thế mạnh của cơ sở dữ liệu quan hệ.

### 4.4.2. Thiết kế bảng users

Bảng users lưu trữ thông tin định danh của người dùng web. Các trường chính gồm id kiểu UUID, email duy nhất, password, name, created_at và updated_at. Email được đặt unique nhằm ngăn đăng ký trùng lặp. Password không lưu dạng thuần mà lưu giá trị đã băm bằng bcrypt. Bảng này giữ vai trò điểm gốc cho mọi quyền sở hữu trong hệ thống.

Về mặt thiết kế, việc dùng UUID cho khóa chính giúp giảm phụ thuộc vào số nguyên tăng dần và thuận lợi hơn nếu hệ thống sau này phân tán hoặc nhập liệu từ nhiều nguồn. Trường created_at và updated_at giúp phục vụ truy vết và vận hành. Dù bảng khá đơn giản, nó là nền cho toàn bộ mô hình phân quyền của dự án.

### 4.4.3. Thiết kế bảng devices

Bảng devices là bảng trung tâm ở mức nghiệp vụ. Mỗi thiết bị có id kiểu UUID, user_id là khóa ngoại sang users, name, device_key, description, is_online, last_seen, created_at và updated_at. Trường device_key được đặt unique và có độ dài 64 ký tự, phản ánh cách backend sinh khóa bằng 32 byte ngẫu nhiên mã hóa hex. is_online và last_seen cho phép hệ thống hiển thị tình trạng kết nối theo thời gian thực và lịch sử gần nhất.

Thiết kế bảng devices thể hiện rõ quan điểm tách metadata với dữ liệu động. Những thuộc tính như name, description hay device_key thay đổi ít. Trạng thái cảm biến không được lưu trực tiếp ở đây mà ở các bảng chuyên biệt. Điều này làm bảng devices nhẹ, dễ truy vấn danh sách dashboard và giảm nguy cơ phình metadata khi hệ thống mở rộng.

### 4.4.4. Thiết kế bảng pin_configs

Bảng pin_configs dùng để lưu cấu hình logic của từng chân thuộc từng thiết bị. Mỗi bản ghi có id, device_id, pin_number, pin_mode, pin_type, label, created_at và updated_at. Ràng buộc Unique(deviceId, pinNumber) đảm bảo trên cùng một thiết bị không thể tồn tại hai cấu hình cho cùng một pin. Đây là một ràng buộc rất quan trọng vì toàn bộ logic điều khiển và đọc dữ liệu đều dựa vào giả định mỗi pin có đúng một cấu hình hiệu lực.

pin_mode là enum gồm INPUT, OUTPUT, INPUT_PULLUP, INPUT_PULLDOWN và ANALOG; pin_type là enum DIGITAL hoặc ANALOG. Sự phân biệt giữa mode và type giúp hệ thống biểu diễn được cả chức năng điện của chân lẫn loại tín hiệu cần xử lý. label là trường thuận tiện cho giao diện, cho phép người dùng đặt tên thân thiện như “Relay bơm”, “Cảm biến mức nước” thay vì chỉ nhìn số pin.

### 4.4.5. Thiết kế bảng pin_states

Bảng pin_states lưu các trạng thái pin phát sinh theo thời gian. Mỗi bản ghi gồm id, device_id, pin_number, digital_value, analog_value và timestamp. Chỉ một trong hai trường digital_value hoặc analog_value có ý nghĩa tùy loại pin. Bảng được đánh chỉ mục theo deviceId, pinNumber, timestamp để tăng tốc truy vấn trạng thái gần nhất hoặc lọc theo khoảng thời gian ngắn.

Vai trò của pin_states là duy trì lịch sử trạng thái ở mức gần thao tác hệ thống. Khi người dùng điều khiển output, backend lưu một PinState. Khi thiết bị gửi gpio:state, backend cũng lưu một PinState. Điều này biến bảng pin_states thành nhật ký biến thiên trạng thái có thể dùng cho nhiều mục đích như hiển thị mới nhất, đối soát hành vi điều khiển hoặc phân tích các sự kiện gần thời gian thực.

### 4.4.6. Thiết kế bảng sensor_history

Bảng sensor_history chuyên lưu dữ liệu analog để phục vụ biểu đồ và phân tích. Mỗi bản ghi gồm id, device_id, pin_number, value và timestamp; đồng thời có chỉ mục theo deviceId, pinNumber, timestamp. Khác với pin_states là bảng lưu mọi thay đổi trạng thái, sensor_history có nghĩa như một kho dữ liệu chuỗi thời gian cho phần tín hiệu analog. Đây là bảng quan trọng nhất đối với hướng AI của đề tài.

Lý do tách sensor_history khỏi pin_states là để đơn giản hóa truy vấn phân tích và tránh làm lẫn vai trò của dữ liệu. Nếu dùng riêng pin_states cho cả hiển thị trạng thái và biểu đồ dài hạn, các truy vấn có thể trở nên mơ hồ và tốn chi phí lọc. Bằng cách tách bảng, hệ thống thể hiện rõ triết lý: một lớp dữ liệu cho vận hành tức thời, một lớp dữ liệu cho phân tích và học máy.

### 4.4.7. Quan hệ giữa các bảng và ràng buộc toàn vẹn

Quan hệ giữa các bảng được xây dựng theo mô hình parent-child khá chuẩn. Users là cha của devices; devices là cha của pin_configs, pin_states và sensor_history. Các quan hệ đều khai báo onDelete: CASCADE trong TypeORM để đảm bảo khi một user hoặc device bị xóa, các bản ghi phụ thuộc không bị bỏ rơi. Cách này giữ cho dữ liệu sạch và nhất quán.

Ràng buộc toàn vẹn còn thể hiện ở unique email trong users, unique device_key trong devices, unique(device_id, pin_number) trong pin_configs và các chỉ mục hỗ trợ truy vấn thời gian. Đây không phải các chi tiết phụ; chúng trực tiếp quyết định khả năng hệ thống tránh được trùng lặp, sai lệch trạng thái và suy giảm hiệu năng khi dữ liệu tăng lên.

## 4.5. Thiết kế ESP32 IoT Client

### 4.5.1. Kiến trúc firmware tổng quát

Firmware ESP32 được thiết kế theo mô hình vòng lặp chính không chặn, trong đó các tác vụ được kích hoạt theo mốc thời gian thay vì dùng nhiều luồng phức tạp. Phần setup khởi tạo serial, làm sạch mảng pinConfigs, cấu hình LED trạng thái, gọi setupWiFi và setupWebSocket. Phần loop gọi webSocket.loop để xử lý sự kiện mạng, sau đó kiểm tra các mốc thời gian cho heartbeat, đọc sensor và reconnect WiFi.

Mô hình này rất phù hợp với vi điều khiển vì đơn giản, dễ kiểm soát thời gian và tránh overhead của đa luồng. Khi cần bổ sung AI, có thể chèn bước suy luận vào một mốc thời gian riêng hoặc ngay sau khi cập nhật cửa sổ sensor mà vẫn giữ được cấu trúc tổng thể của firmware.

### 4.5.2. Cơ chế kết nối WiFi và tái kết nối

Firmware sử dụng WiFi.mode(WIFI_STA) và WiFi.begin để tham gia mạng đã cấu hình. Trong quá trình chờ kết nối, LED trạng thái nhấp nháy để phản ánh tiến trình. Nếu kết nối thành công, firmware in địa chỉ IP lên serial và bật LED. Nếu thất bại, LED tắt. Trong vòng lặp chính, nếu WiFi bị ngắt và đã quá RECONNECT_INTERVAL, firmware gọi lại setupWiFi.

Cơ chế tái kết nối đơn giản nhưng hiệu quả này phù hợp với môi trường phòng lab hoặc nội bộ. Nó bảo đảm thiết bị không cần sự can thiệp thủ công khi mạng chập chờn ngắn hạn. Đối với AIoT, cơ chế reconnect là tối quan trọng vì nếu thiết bị hoạt động lâu dài ngoài hiện trường, việc đòi hỏi khởi động lại thủ công là không thực tế.

### 4.5.3. Cơ chế xác thực thiết bị bằng device key

Thiết bị xác thực với server thông qua device key được gắn cứng trong firmware. Trong setupWebSocket, firmware xây dựng chuỗi Authorization: Bearer <deviceKey> và gắn vào extra headers của WebSocket client. Khi socket kết nối, backend lấy header này để tra cứu thiết bị trong database. Nếu đúng, server gắn deviceId vào socket và gửi cấu hình chân về cho thiết bị.

Về mặt kiến trúc, đây là một giải pháp xác thực rất phù hợp cho thiết bị nhúng vì không yêu cầu quy trình cấp phát JWT hay refresh token phức tạp. Tuy nhiên, device key cần được bảo vệ tốt hơn nếu triển khai quy mô lớn, ví dụ bằng cách đưa vào vùng bảo mật hoặc hỗ trợ cơ chế xoay khóa từ xa. Luận văn ghi nhận đây là một giải pháp hợp lý ở mức hệ thống hiện tại và là điểm có thể phát triển trong tương lai.

### 4.5.4. Cơ chế nhận cấu hình chân từ server

Sau khi xác thực thành công, backend gửi event device:config chứa danh sách pins. Mỗi phần tử có pinNumber, mode, type và label đã được chuẩn hóa về chữ thường. Firmware duyệt từng phần tử, gọi configurePinFromServer để cấu hình chân tương ứng. Điều này có nghĩa là trạng thái phần cứng của thiết bị được đồng bộ từ cơ sở dữ liệu trung tâm, chứ không phải chỉ dựa vào cấu hình hard-code trong firmware.

Thiết kế này rất quan trọng vì nó biến thiết bị thành một edge node có cấu hình động. Nếu mai sau hệ thống có nhiều thiết bị khác nhau hoặc nhiều mẫu pin configuration, backend vẫn có thể điều phối từ một giao diện duy nhất. Đây cũng là cơ chế sẽ rất hữu ích nếu AI cần được bật hoặc tắt theo cấu hình từ trung tâm trong tương lai.

### 4.5.5. Cơ chế đọc cảm biến và điều khiển GPIO

Firmware duy trì mảng pinConfigs cục bộ với tối đa 40 phần tử. Mỗi phần tử lưu pinNumber, mode, pinType và configured. Khi nhận lệnh gpio:write, firmware kiểm tra pin hợp lệ, đã cấu hình hay chưa, rồi thực hiện digitalWrite. Khi nhận yêu cầu đọc hoặc đến chu kỳ đọc sensor, firmware đọc digitalRead hoặc analogRead tùy theo loại pin và gửi kết quả lên server qua event gpio:state.

Thiết kế này cho phép ESP32 hoạt động như một thiết bị đa năng, không bị bó buộc vào một sơ đồ pin cố định ngoài phạm vi phần cứng cho phép. Nhờ có pinConfigs, firmware có thể phản ánh gần như trực tiếp các quyết định cấu hình của người dùng trên giao diện web.

### 4.5.6. Chu trình gửi dữ liệu cảm biến về backend

Trong loop, nếu currentMillis - lastSensorRead lớn hơn SENSOR_READ_INTERVAL, firmware gọi readAndReportSensors. Hàm này quét qua các pin đã cấu hình, đọc trạng thái tương ứng và gửi về backend. Song song, heartbeat được gửi theo chu kỳ ba mươi giây để backend cập nhật lastSeen và duy trì trạng thái online. Đây là một cơ chế nhịp kép: nhịp nhanh cho dữ liệu sensor, nhịp chậm hơn cho sức khỏe kết nối.

Chu trình này có hai ý nghĩa. Thứ nhất, nó giúp backend luôn có dữ liệu khá mới để hiển thị. Thứ hai, nó tạo ra dòng dữ liệu lịch sử đều đặn, rất thuận lợi cho việc xây dựng tập dữ liệu huấn luyện AI sau này. Nếu muốn tăng độ chính xác của AI, hệ thống có thể tăng tần số lấy mẫu hoặc chuyển sang cơ chế lấy mẫu thích nghi theo ngưỡng biến động.

### 4.5.7. Vị trí tích hợp mô hình AI tại biên

Vị trí tích hợp AI hợp lý nhất trong firmware là ngay sau bước thu thập đủ dữ liệu đầu vào và trước bước gửi kết quả lên server. Cụ thể, sau khi readAndReportSensors đọc xong một cửa sổ hoặc cập nhật bộ đệm vòng, firmware có thể gọi hàm inferEdgeModel. Hàm này sẽ chuẩn hóa dữ liệu, điền input tensor, chạy interpreter và trả về dự đoán. Dự đoán sau đó có thể được dùng theo hai cách: một là gửi lên server như một event mới, hai là kích hoạt một output cục bộ nếu vượt ngưỡng cảnh báo.

Sơ đồ tích hợp có thể mô tả như sau:

```text
Sensor Read
    |
    v
Window Buffer Update
    |
    v
Preprocess / Normalize
    |
    v
TFLite Micro Inference
    |
    +--> local action on GPIO (optional)
    |
    v
send inference result to backend/UI
```

Vị trí tích hợp này không phá vỡ luồng IoT hiện hữu mà chỉ bổ sung thêm một nhánh xử lý thông minh trước khi dữ liệu được xuất ra ngoài thiết bị.

## 4.6. Thiết kế luồng dữ liệu toàn hệ thống

### 4.6.1. Data flow khi người dùng điều khiển GPIO

```text
User -> React UI -> REST/WebSocket -> NestJS -> WebSocket Gateway -> ESP32
ESP32 -> cập nhật trạng thái -> NestJS -> Database -> broadcast -> React UI
```

### 4.6.2. Data flow khi ESP32 gửi dữ liệu cảm biến

```text
Sensor -> ESP32 -> WebSocket event -> NestJS -> pin_states/sensor_history
                                              -> broadcast realtime -> UI chart
```

### 4.6.3. Data flow cho pipeline AIoT mở rộng

```text
Historical sensor data -> preprocessing -> model training -> TFLite export
-> quantization INT8 -> deploy to ESP32 -> local inference -> event/action
```

## 4.7. Phân tích lựa chọn thiết kế

### 4.7.1. Lý do chọn React, NestJS và PostgreSQL

React được chọn vì mạnh ở xây dựng SPA, quản lý trạng thái giao diện và kết hợp dễ dàng với socket.io-client. Với một dashboard điều khiển thiết bị, việc cập nhật từng phần của giao diện theo sự kiện realtime là rất phù hợp với mô hình component của React. TypeScript giúp tăng tính an toàn kiểu dữ liệu trong các API và event.

NestJS được chọn vì hỗ trợ rất tốt cho TypeScript, kiến trúc mô-đun và việc kết hợp đồng thời REST với WebSocket. Đối với một hệ thống có nhiều miền chức năng như auth, devices, gpio và websocket, NestJS giúp mã nguồn rõ ràng và dễ bảo trì. PostgreSQL được chọn vì quan hệ dữ liệu trong hệ thống có cấu trúc rõ ràng, cần khóa ngoại, chỉ mục và truy vấn thời gian. Đây là bộ ba công nghệ cân bằng giữa tính hiện đại, độ phổ biến và khả năng triển khai trong môi trường đại học hoặc nhóm nhỏ.

### 4.7.2. Lý do chọn WebSocket thay vì chỉ dùng REST

Nếu chỉ dùng REST, giao diện sẽ phải gọi lặp lại API để biết trạng thái pin mới nhất hoặc để phát hiện thiết bị online hay offline. Điều này tạo ra độ trễ không cần thiết và làm tăng tải backend. Ngược lại, WebSocket cho phép server chủ động đẩy thay đổi tới client và thiết bị. Đây là nhu cầu tự nhiên của hệ thống điều khiển thời gian thực.

Việc chọn Socket.IO còn mang lại lợi thế về tính thực dụng. Nó hỗ trợ room, event name, reconnect, handshake auth và dễ tích hợp với React lẫn NestJS. Dù firmware phải xử lý bắt tay Engine.IO và Socket.IO phức tạp hơn thuần WebSocket, lợi ích về kiến trúc tổng thể là đáng kể.

### 4.7.3. Lý do chọn ESP32 làm edge node

ESP32 được chọn vì chi phí thấp, WiFi tích hợp, hệ sinh thái lập trình quen thuộc và đủ năng lực cho bài toán điều khiển, giám sát cảm biến và Edge AI mức nhẹ. Đối với một đề tài tốt nghiệp, đây là lựa chọn vừa khả thi vừa có tính ứng dụng. Nếu chọn nền tảng quá mạnh, chi phí và độ phức tạp triển khai sẽ tăng; nếu chọn nền tảng quá yếu hoặc không có mạng tích hợp, hệ thống sẽ khó thể hiện rõ tính chất AIoT phân tán.

### 4.7.4. Lý do định hướng AI tại biên thay vì cloud-only

Cloud-only có lợi thế ở tài nguyên tính toán lớn, nhưng bất lợi ở độ trễ, phụ thuộc mạng và chi phí truyền dữ liệu. Với các bài toán phát hiện bất thường hoặc cảnh báo cần phản ứng nhanh, đưa suy luận xuống edge là hợp lý hơn. Thiết bị có thể phản ứng ngay cả khi mạng chậm hoặc mất kết nối tạm thời. Trong khi đó, cloud vẫn giữ vai trò huấn luyện, quản trị mô hình và lưu trữ dữ liệu lịch sử.

Định hướng AI tại biên vì thế không phủ nhận vai trò của server, mà là phân bổ lại trách nhiệm sao cho phù hợp với tính chất phân tán của hệ thống. Đây là bước tiến logic từ nền tảng IoT hiện hữu của đề tài.

---

# CHƯƠNG 5: TRIỂN KHAI

## 5.1. Môi trường triển khai hệ thống

### 5.1.1. Môi trường phần cứng

Môi trường phần cứng của hệ thống gồm một máy tính chạy backend và frontend, một phiên bản PostgreSQL chạy container, và một hoặc nhiều thiết bị ESP32S3 SuperMini đóng vai trò node IoT. Máy tính đóng vai trò máy phát triển và máy chủ ứng dụng. ESP32 chịu trách nhiệm giao tiếp với phần cứng I/O thực tế. Trong triển khai hiện tại, nhóm chân được phân theo cấu trúc phần cứng cụ thể: GPIO 1-4 cho digital input qua optocoupler, GPIO 5-8 cho digital output qua mạch điều khiển, GPIO 9-12 cho analog input và GPIO 13 cho LED trạng thái.

Kiến trúc phần cứng này khá phù hợp cho mô hình thí nghiệm hoặc prototype vì vừa đủ để kiểm thử nhiều loại tín hiệu. Các chân input và output riêng biệt giúp dễ minh họa bài toán giám sát và điều khiển. Nhóm chân analog lại là nền quan trọng cho nghiên cứu AI sau này, bởi chính dữ liệu tương tự mới tạo ra giá trị cho các mô hình phát hiện trạng thái và bất thường.

### 5.1.2. Môi trường phần mềm

Về mặt phần mềm, database được triển khai bằng Docker Compose với image postgres:16-alpine. Cơ sở dữ liệu mặc định là esp32_iot, tài khoản postgres/postgres, mở cổng 5432 ra máy chủ. Backend sử dụng NestJS 11, TypeORM 0.3.x, socket.io 4.8.x, pg 8.20.x, bcryptjs và passport-jwt. Frontend sử dụng React 19, TypeScript, Material UI, axios, recharts và socket.io-client. Firmware ESP32 sử dụng các thư viện WiFi, HTTPClient, ArduinoJson và WebSocketsClient.

Script start.sh cung cấp một môi trường vận hành khá thuận tiện cho người dùng cuối hoặc người quản trị. Script kiểm tra Docker, khởi động database, mở terminal mới cho backend ở thư mục server bằng lệnh npm run start:dev, rồi mở terminal khác cho UI bằng npm start. Theo script, backend chạy ở cổng 3000 và giao diện truy cập qua localhost:3010. Việc tự động hóa này giúp giảm sai sót thao tác khi khởi động hệ thống nhiều lần trong quá trình thử nghiệm.

### 5.1.3. Các công cụ phát triển và kiểm thử

Các công cụ phát triển chính của hệ thống gồm Visual Studio Code cho lập trình backend và frontend, Arduino IDE hoặc môi trường tương đương cho firmware ESP32, Docker Desktop cho PostgreSQL và trình duyệt web để kiểm thử giao diện. Ở phía backend, Jest được cấu hình cho kiểm thử đơn vị và e2e. Ở frontend, react-scripts test có thể phục vụ kiểm thử cơ bản. Ở mức hệ thống, cách kiểm thử thực tế nhất là chạy toàn bộ stack và xác minh luồng điều khiển từ web tới thiết bị, cũng như luồng dữ liệu từ thiết bị lên dashboard.

Nếu triển khai AI trong giai đoạn tiếp theo, môi trường công cụ sẽ mở rộng thêm Python, TensorFlow hoặc TensorFlow Lite Converter, Jupyter Notebook và các thư viện xử lý dữ liệu như NumPy, pandas, scikit-learn. Điều này cho thấy AIoT là một bài toán đa môi trường, không chỉ gói gọn trong một IDE hay một ngôn ngữ lập trình.

## 5.2. Triển khai frontend

### 5.2.1. Cấu trúc thư mục và tổ chức mã nguồn

Frontend được tổ chức theo cấu trúc tương đối chuẩn của một ứng dụng React dùng TypeScript. Thư mục src chứa các nhóm chính: pages, contexts, api, types và components. pages là nơi đặt các màn hình lớn như DashboardPage hay DeviceControlPage. contexts đóng gói trạng thái toàn cục như AuthContext và WebSocketContext. api đóng gói các lời gọi REST thông qua axios. types định nghĩa interface TypeScript cho user, device và GPIO. components chứa các thành phần tái sử dụng như biểu đồ.

Cách tổ chức này mang lại hai lợi ích lớn. Thứ nhất, logic được gom theo vai trò nên dễ điều hướng khi phát triển. Thứ hai, việc tách kiểu dữ liệu khỏi page và api giúp tránh lệch kiểu giữa frontend với backend. Đây là một chi tiết thường bị xem nhẹ, nhưng với hệ thống có dữ liệu realtime và nhiều endpoint, việc đồng bộ kiểu dữ liệu là rất quan trọng để tránh lỗi runtime khó phát hiện.

### 5.2.2. Triển khai đăng nhập, đăng ký và quản lý token

Phần xác thực của frontend sử dụng các form nhập liệu để gửi email, mật khẩu và tên tới backend. Sau khi backend trả token, AuthContext lưu token và thông tin user, từ đó cấp trạng thái isAuthenticated cho toàn bộ ứng dụng. axiosInstance được cấu hình để tự động đính JWT vào header của các request tiếp theo. Nhờ vậy, pages không cần tự gắn header cho từng request riêng lẻ.

Thiết kế này đơn giản nhưng hiệu quả. Nó phản ánh triết lý “single source of truth” cho phiên người dùng ở phía client. Khi logout, token bị xóa, WebSocketContext ngắt socket và người dùng quay về trạng thái chưa xác thực. Đây là cơ chế đủ tốt cho môi trường ứng dụng hiện tại. Nếu triển khai ở môi trường có yêu cầu bảo mật cao hơn, có thể bổ sung refresh token hoặc lưu token trong cơ chế an toàn hơn.

### 5.2.3. Triển khai trang dashboard và điều khiển thiết bị

DashboardPage chịu trách nhiệm hiển thị danh sách thiết bị của người dùng. Khi tải trang, nó gọi devicesAPI.getDevices, nhận danh sách các device với id, name, description, isOnline, lastSeen và createdAt. Mỗi thiết bị được trình bày dưới dạng card với nút mở control panel và nút xóa. Người dùng cũng có thể mở dialog để thêm thiết bị mới bằng cách nhập tên và mô tả.

DeviceControlPage là màn hình phức tạp hơn. Trang này tải thông tin chi tiết thiết bị, lấy cấu hình pin, truy vấn trạng thái mới nhất của từng pin, hiển thị device key để sao chép, cho phép thêm pin mới và điều khiển output. Dữ liệu pinStates được lưu trong state dạng Record<number, boolean | number>, rất phù hợp để ánh xạ pinNumber sang trạng thái hiện thời. Đây là một cách triển khai gọn và trực tiếp, phù hợp với UI điều khiển GPIO.

### 5.2.4. Triển khai biểu đồ dữ liệu cảm biến

Biểu đồ cảm biến được hiện thực bằng component SensorChart sử dụng thư viện recharts. Dữ liệu biểu đồ được lấy từ API lịch sử /gpio/history theo deviceId và pinNumber. Trên thực tế, đây là một triển khai rất quan trọng vì nó cho phép chuyển dữ liệu cảm biến từ dạng con số rời rạc thành dạng xu hướng có thể quan sát trực quan. Đối với người vận hành, một dãy giá trị đơn lẻ ít có ý nghĩa hơn nhiều so với một đường biểu diễn biến thiên theo thời gian.

Về mặt AIoT, giao diện biểu đồ còn đóng vai trò cầu nối giữa hệ thống hiện tại và các bài toán tương lai. Chính giao diện này sẽ là nơi thuận tiện nhất để hiển thị nhãn dự đoán, vùng bất thường, xác suất lớp hoặc các mốc thời gian mà edge model đã phát cảnh báo.

## 5.3. Triển khai backend API

### 5.3.1. Xây dựng API xác thực

API xác thực gồm POST /auth/register và POST /auth/login. Register nhận RegisterDto gồm email, password và name. Login nhận LoginDto gồm email và password. Việc sử dụng DTO kết hợp ValidationPipe toàn cục giúp backend tự động kiểm tra định dạng đầu vào, loại bỏ trường thừa và ép kiểu khi cần. Đây là một thực hành tốt vì nó chặn lỗi sớm từ biên ứng dụng.

Sau khi xử lý thành công, API trả về message, user và token. Thiết kế response này đủ dùng cho frontend để cập nhật phiên đăng nhập ngay lập tức. Cấu trúc API gọn, rõ ràng và phù hợp với nhu cầu hiện tại của hệ thống.

### 5.3.2. Xây dựng API quản lý thiết bị

API quản lý thiết bị gồm POST /devices, GET /devices, GET /devices/:id, PUT /devices/:id và DELETE /devices/:id. Tất cả đều được bảo vệ bởi JwtAuthGuard. POST /devices sinh thiết bị và trả về deviceKey để người dùng tích hợp vào firmware. GET /devices trả về danh sách dashboard. GET /devices/:id trả về thông tin chi tiết kèm pinConfigs. PUT cho phép sửa metadata. DELETE loại bỏ toàn bộ thực thể cùng dữ liệu liên quan.

Một điểm đáng chú ý là backend còn có POST /devices/heartbeat dùng DeviceAuthGuard, cho phép thiết bị cập nhật heartbeat qua HTTP nếu cần. Dù trong triển khai realtime hiện tại heartbeat chủ yếu đi qua WebSocket, endpoint này vẫn thể hiện tư duy thiết kế đa kênh của backend.

### 5.3.3. Xây dựng API cấu hình và điều khiển GPIO

API GPIO là nhóm endpoint nghiệp vụ nhất của hệ thống. POST /gpio/config dùng để tạo hoặc cập nhật cấu hình pin. GET /gpio/config/:deviceId dùng để lấy toàn bộ cấu hình. DELETE /gpio/config/:deviceId/:pinNumber dùng để xóa cấu hình. POST /gpio/digital/write dùng để ghi output số. GET /gpio/digital/read/:deviceId/:pinNumber và GET /gpio/analog/read/:deviceId/:pinNumber dùng để lấy trạng thái mới nhất. GET /gpio/history/:deviceId/:pinNumber dùng để lấy chuỗi dữ liệu lịch sử.

Thiết kế nhóm API này phản ánh rõ quan điểm tách nghiệp vụ điều khiển với nghiệp vụ truy vấn lịch sử. Điều khiển luôn đi qua POST và có kiểm tra quyền. Truy vấn lịch sử đi qua GET với điều kiện lọc từ hoặc đến. Cấu trúc đó giúp frontend dễ dùng và backend dễ bảo trì. Khi cần mở rộng, có thể bổ sung thêm endpoint cho inference result hoặc configuration của AI mà không phá logic hiện có.

### 5.3.4. Tích hợp WebSocket Gateway

WebSocket Gateway được tích hợp như kênh giao tiếp sống song song với REST. Khi frontend xác thực thành công, WebSocketContext kết nối tới server với token JWT. Khi firmware ESP32 khởi động, nó cũng kết nối tới cùng gateway nhưng dùng header Authorization chứa device key. Gateway phân nhánh hai loại client này và quản lý room theo device.

Việc tích hợp gateway theo kiểu này cho phép backend đóng vai trò message broker nhẹ. Nó không chỉ phát dữ liệu từ thiết bị lên UI, mà còn đẩy cấu hình và lệnh từ UI xuống thiết bị. Đây là cơ chế cốt lõi làm cho hệ thống vượt qua mức web CRUD thông thường để trở thành nền tảng điều khiển thời gian thực.

### 5.3.5. Cơ chế lưu dữ liệu và truy xuất lịch sử cảm biến

Khi nhận analogValue từ thiết bị, backend tạo hai bản ghi logic: một PinState để phản ánh trạng thái mới nhất của pin và một SensorHistory để lưu vào kho lịch sử. Khi frontend cần xem trạng thái hiện thời, nó chỉ cần gọi endpoint read. Khi cần vẽ biểu đồ, nó gọi endpoint history với khoảng thời gian phù hợp. Đây là thiết kế tối ưu cho cả hai loại nhu cầu truy cập dữ liệu.

Ở mức triển khai, GpioService.getSensorHistory mặc định lấy dữ liệu 24 giờ gần nhất nếu không có tham số from, và giới hạn 1000 điểm. Giới hạn này là hợp lý cho giao diện biểu đồ vì tránh trả quá nhiều điểm gây nặng frontend. Tuy nhiên, khi số lượng mẫu tăng cao hơn trong tương lai, có thể cần thêm downsampling hoặc aggregation để tối ưu trực quan hóa.

## 5.4. Triển khai cơ sở dữ liệu

### 5.4.1. Khởi tạo schema và entity

DatabaseModule dùng TypeOrmModule.forRootAsync để lấy cấu hình từ biến môi trường DATABASE_HOST, DATABASE_PORT, DATABASE_USER, DATABASE_PASSWORD và DATABASE_NAME. Các entity User, Device, PinConfig, PinState và SensorHistory được khai báo trực tiếp trong module. Tùy chọn synchronize được bật trong môi trường hiện tại để TypeORM tự đồng bộ schema. Đây là lựa chọn tiện lợi cho giai đoạn phát triển và nghiên cứu, dù trong production nên thay bằng migration.

Mỗi entity được khai báo rõ tên bảng, kiểu cột, khóa chính, khóa ngoại và các quan hệ. Điều này làm cho mô hình dữ liệu thể hiện trực tiếp trong mã nguồn backend và dễ đối chiếu với nội dung luận văn. Việc ánh xạ rõ ràng giữa code và schema là một ưu điểm lớn cho mục đích học thuật.

### 5.4.2. Cơ chế ánh xạ ORM và đồng bộ dữ liệu

TypeORM đóng vai trò lớp ánh xạ giữa đối tượng TypeScript với bảng quan hệ. Nhờ Repository pattern, service có thể thao tác tạo, tìm, cập nhật, xóa dữ liệu bằng API quen thuộc mà không phải viết toàn bộ SQL bằng tay. Ví dụ, DevicesService.createDevice dùng deviceRepository.create và save; GpioService.getPinConfigs dùng pinConfigRepository.find; getSensorHistory dùng điều kiện Between cho timestamp.

Ưu điểm của ORM trong bối cảnh này là tăng tốc phát triển và làm cho logic nghiệp vụ dễ đọc hơn. Tuy nhiên, ORM không loại bỏ nhu cầu hiểu cơ sở dữ liệu. Nhà phát triển vẫn phải thiết kế chỉ mục, unique constraint và cấu trúc bảng hợp lý. Đề tài tận dụng được cả hai phía: sự tiện lợi của ORM và tính kỷ luật của mô hình quan hệ.

### 5.4.3. Tối ưu truy vấn cho dữ liệu cảm biến

Dữ liệu cảm biến là vùng có nguy cơ tăng trưởng nhanh nhất. Hệ thống hiện đã có chỉ mục trên deviceId, pinNumber, timestamp cho pin_states và sensor_history. Điều này hỗ trợ tốt cho các truy vấn kiểu “lấy trạng thái gần nhất của pin X trên device Y” hoặc “lấy chuỗi dữ liệu trong khoảng thời gian T1 đến T2”. Ngoài ra, giới hạn 1000 điểm khi lấy history giúp tránh quá tải frontend và backend trong ngắn hạn.

Nếu mở rộng hệ thống, có thể cần thêm các kỹ thuật tối ưu như phân vùng theo thời gian, bảng hypertable hoặc cơ chế lưu trữ lạnh cho dữ liệu cũ. Với AI, có thể cần tạo thêm các bảng feature hoặc nhãn để tách dữ liệu thô khỏi dữ liệu đã xử lý. Tuy nhiên, ở phạm vi hiện tại, mô hình dữ liệu đang đủ tốt để phục vụ giám sát thời gian thực và chuẩn bị dữ liệu cho bước nghiên cứu AI ban đầu.

## 5.5. Triển khai firmware ESP32

### 5.5.1. Cấu hình thiết bị và thông số kết nối

Firmware khai báo sẵn SSID WiFi, password, SERVER_HOST, SERVER_PORT và DEVICE_KEY. Đây là các tham số đủ để thiết bị tự gia nhập hệ thống. Chu kỳ HEARTBEAT_INTERVAL là 30000 ms, RECONNECT_INTERVAL là 5000 ms và SENSOR_READ_INTERVAL là 1000 ms. Nhóm chân hợp lệ cũng được khai báo rõ cho digital và analog. Cách tổ chức cấu hình này làm firmware dễ hiểu và dễ thay đổi khi triển khai ở môi trường khác.

Từ góc độ thực hành, DEVICE_KEY là tham số quan trọng nhất vì nó gắn firmware với một bản ghi device cụ thể trên server. Nếu người dùng tạo thiết bị mới trên dashboard, họ chỉ cần sao chép device key mới vào firmware là có thể đưa một ESP32 mới vào hệ thống. Đây là một cơ chế triển khai rất trực quan và phù hợp với các phòng thí nghiệm hoặc mô hình học tập.

### 5.5.2. Cài đặt kết nối server và đăng ký thiết bị

Kết nối server được xây dựng qua WebSocketsClient với đường dẫn Socket.IO v4. Firmware phải xử lý đúng trình tự Engine.IO và Socket.IO như đã mô tả. Sau khi namespace connect thành công, firmware gọi sendDeviceAuth để xác nhận danh tính thiết bị. Nếu xác thực thành công, backend trả về auth:success và thiết bị tiếp tục nhận device:config.

Phần cài đặt này cho thấy mức độ chi tiết cần thiết khi tích hợp một MCU với backend web hiện đại. Không thể giả định mọi thư viện WebSocket đều tương thích sẵn với Socket.IO. Việc firmware xử lý tường minh handshake là một điểm kỹ thuật rất đáng giá trong hệ thống này.

### 5.5.3. Cài đặt đọc cảm biến và cập nhật GPIO

Firmware duy trì hàm handleGpioWrite để nhận lệnh điều khiển output, handleGpioRead để phản hồi yêu cầu đọc pin, handleGpioConfig để áp dụng cấu hình lẻ và handleDeviceConfig để áp dụng toàn bộ cấu hình. Khi pin được cấu hình, firmware dùng configurePinFromServer để thiết lập pinMode tương ứng. Việc tách các handler theo event làm cho mã nguồn rõ ràng và phản ánh trực tiếp mô hình event-driven của thiết bị.

Ở phía đọc cảm biến, firmware quét qua các pin đã cấu hình và gửi trạng thái thông qua sendPinState hoặc sendAllPinStates. Đây là cách triển khai phù hợp với mô hình pin động và cho phép backend nhận được trạng thái toàn diện theo chu kỳ định sẵn.

### 5.5.4. Cài đặt gửi và nhận thông điệp thời gian thực

Giao tiếp thời gian thực của firmware dựa trên các event như gpio:write, gpio:config, gpio:read và device:config. Khi nhận các event này, firmware cập nhật phần cứng hoặc phản hồi trạng thái. Khi cần gửi dữ liệu lên server, firmware đóng gói JSON theo định dạng Socket.IO event message và truyền qua webSocket.sendTXT. Cách tổ chức thông điệp theo event name thay vì gói byte tùy biến giúp backend và frontend dễ diễn giải hơn, đồng thời phù hợp với đặc tính của Socket.IO.

Nếu sau này bổ sung AI, có thể định nghĩa thêm các event như inference:result, anomaly:alert hoặc model:config mà không cần thay đổi giao thức nền tảng. Đây là một ưu điểm lớn của việc tổ chức truyền thông theo tên sự kiện ở mức ứng dụng.

### 5.5.5. Mã giả chu trình điều khiển và giám sát trên ESP32

```text
initialize_wifi()
initialize_gpio()
connect_server(device_key)

loop:
    if websocket_disconnected:
        reconnect()

    read_input_pins()
    read_analog_sensors()
    package_payload()
    send_sensor_update()

    if control_command_received:
        apply_output_state()
        confirm_state_to_server()
```

## 5.6. Training pipeline cho mô hình AI

### 5.6.1. Thu thập dữ liệu từ hệ thống thực tế

Mặc dù repo hiện chưa chứa notebook huấn luyện hay thư mục dataset, hệ thống hiện tại đã có sẵn một nguồn dữ liệu rất phù hợp để xây dựng training pipeline: bảng sensor_history. Từ bảng này, có thể trích xuất chuỗi giá trị analog theo từng deviceId, pinNumber và khoảng thời gian. Nếu mỗi pin analog gắn với một loại tín hiệu vật lý nhất định, dữ liệu này có thể trở thành nền cho bài toán phân loại trạng thái hoặc phát hiện bất thường.

Quá trình thu thập dữ liệu nên được thực hiện theo nguyên tắc có kiểm soát. Trước hết cần xác định rõ bài toán, ví dụ phát hiện trạng thái bình thường và bất thường của nguồn tín hiệu, hay nhận diện các chế độ làm việc khác nhau của thiết bị. Sau đó, cần ghi nhận dữ liệu trong nhiều điều kiện vận hành khác nhau để đảm bảo tập dữ liệu đại diện. Một yêu cầu quan trọng là dữ liệu phải được gắn nhãn hoặc ít nhất được gắn ngữ cảnh vận hành một cách nhất quán. Không có bước này, mọi cố gắng huấn luyện sẽ thiếu cơ sở thực nghiệm.

### 5.6.2. Làm sạch dữ liệu và gán nhãn

Sau khi trích xuất dữ liệu thô, bước tiếp theo là làm sạch dữ liệu. Các thao tác thường gồm loại bỏ bản ghi lỗi, xử lý giá trị thiếu, đồng bộ hóa mốc thời gian, loại bỏ các khoảng mất kết nối dài hoặc các điểm nhiễu do khởi động thiết bị. Nếu bài toán là học có giám sát, cần gán nhãn cho từng đoạn dữ liệu hoặc từng cửa sổ dữ liệu. Nhãn có thể đến từ quan sát thực nghiệm, trạng thái hệ thống biết trước hoặc ngưỡng kỹ thuật do chuyên gia xác định.

Trong bối cảnh hệ thống hiện tại, một cách gán nhãn hợp lý là dựa trên điều kiện vận hành của thiết bị hoặc tình huống thử nghiệm đã biết. Ví dụ, nếu tín hiệu analog mô phỏng ba trạng thái khác nhau, dữ liệu trong mỗi pha có thể được gắn nhãn tương ứng. Nếu hướng đến phát hiện bất thường không giám sát, có thể dùng dữ liệu ở trạng thái bình thường để huấn luyện autoencoder hoặc mô hình one-class, rồi dùng sai số tái tạo làm tín hiệu cảnh báo. Dù chọn cách nào, bước làm sạch và gán nhãn vẫn là điểm quyết định chất lượng mô hình.

### 5.6.3. Tiền xử lý và chuẩn hóa đặc trưng

Sau khi dữ liệu được làm sạch, cần tổ chức thành các mẫu đầu vào cho mô hình. Một mẫu có thể là cửa sổ gồm $N$ giá trị liên tiếp hoặc là một vector đặc trưng rút ra từ cửa sổ đó. Nếu dùng cửa sổ thô, dữ liệu cần được chuẩn hóa theo min-max hoặc z-score. Nếu dùng đặc trưng thống kê, từng đặc trưng cũng cần được đưa về miền giá trị ổn định để mô hình hội tụ tốt hơn và để dễ lượng tử hóa về sau.

Ở giai đoạn triển khai AI trên ESP32, nên ưu tiên những phép chuẩn hóa có thể tái hiện được dễ dàng trên vi điều khiển. Ví dụ, min-max normalization chỉ cần hai hằng số min và max; z-score cần thêm mean và standard deviation. Các hằng số này phải được lưu kèm cùng mô hình hoặc cùng firmware để bảo đảm dữ liệu vận hành và dữ liệu huấn luyện đi qua cùng một pipeline. Đây là điều kiện cần để mô hình duy trì hiệu quả khi triển khai thực tế.

### 5.6.4. Lựa chọn mô hình phù hợp cho edge deployment

Lựa chọn mô hình cho edge deployment phải xuất phát từ ràng buộc phần cứng chứ không chỉ từ độ chính xác trên máy tính. Với ESP32, các mô hình phù hợp thường là MLP nhỏ, CNN 1D nông, logistic regression nhiều lớp hoặc các mô hình phát hiện bất thường có cấu trúc gọn. Nếu dữ liệu đầu vào đã là vector đặc trưng thấp chiều, MLP vài lớp fully connected thường là ứng viên hợp lý. Nếu đầu vào là chuỗi thời gian ngắn có cấu trúc, CNN 1D nhỏ có thể cho hiệu quả tốt hơn.

Không nên chọn mô hình quá sâu hoặc dùng quá nhiều tham số vì sẽ làm tăng kích thước tệp .tflite và chiếm nhiều tensor arena. Ngoài ra, mô hình nên ưu tiên các toán tử được TensorFlow Lite Micro hỗ trợ ổn định. Đây là một yêu cầu triển khai rất thực tế, vì một mô hình đẹp trên notebook nhưng dùng toán tử không được hỗ trợ tốt trên MCU sẽ rất khó đưa vào firmware.

### 5.6.5. Huấn luyện, đánh giá và chọn mô hình

Quá trình huấn luyện nên được thực hiện ngoài thiết bị, trên máy tính hoặc môi trường notebook. Sau khi chia train, validation và test, mô hình được huấn luyện cho đến khi hội tụ hoặc đạt mức hiệu quả mong muốn. Đánh giá không chỉ dừng ở accuracy mà cần theo dõi precision, recall, F1-score và ma trận nhầm lẫn nếu bài toán là phân loại. Nếu là phát hiện bất thường, cần quan tâm đến tỷ lệ báo động giả và bỏ sót.

Sau khi có vài ứng viên, cần chọn mô hình không chỉ dựa trên chất lượng dự đoán mà còn dựa trên kích thước và khả năng triển khai. Một mô hình nhỏ hơn một chút nhưng dễ lượng tử hóa và chạy ổn định trên ESP32 thường đáng giá hơn một mô hình rất chính xác nhưng quá nặng. Đây là nguyên tắc thiết kế cốt lõi của AIoT tại biên.

## 5.7. Model deployment bằng TFLite

### 5.7.1. Chuyển đổi mô hình sang TensorFlow Lite

Sau khi chọn được mô hình cuối cùng, bước tiếp theo là dùng TensorFlow Lite Converter để chuyển mô hình từ định dạng huấn luyện sang định dạng .tflite. Nếu mô hình được xây bằng Keras, quá trình chuyển đổi thường bắt đầu từ tệp SavedModel hoặc trực tiếp từ đối tượng mô hình đã huấn luyện. Kết quả là một tệp nhị phân gọn hơn, phù hợp cho triển khai trên thiết bị biên.

Trong lộ trình của đề tài, tệp .tflite sau đó cần được chuyển thành mảng byte C/C++ để nhúng vào firmware. Đây là bước nối giữa thế giới AI trên máy tính và thế giới nhúng trên ESP32. Dù repo hiện chưa có bước này, luận văn mô tả chi tiết nó như một phần tất yếu của quá trình triển khai AIoT hoàn chỉnh.

### 5.7.2. Quantization INT8 để giảm kích thước và độ trễ

Sau bước chuyển đổi cơ bản, mô hình cần được lượng tử hóa INT8 để phù hợp hơn với ESP32. Quy trình này dùng một representative dataset để ước lượng phạm vi giá trị của các tensor. Sau lượng tử hóa, mô hình cần được đánh giá lại trên tập test để xem mức suy giảm độ chính xác có chấp nhận được hay không. Đồng thời, cần so sánh kích thước tệp và độ trễ suy luận trước và sau lượng tử hóa.

Ý nghĩa thực tiễn của bước này rất lớn. Nếu không có INT8, khả năng mô hình chạy ổn định trong không gian tài nguyên còn lại của firmware sẽ thấp hơn nhiều. Bởi vậy, trong đề tài, quantization không phải là phần tối ưu hóa tùy chọn mà là phần trung tâm của chiến lược Edge AI.

### 5.7.3. Tích hợp mô hình vào firmware ESP32

Sau khi có tệp .tflite đã lượng tử hóa, nhóm phát triển cần chuyển nó thành mảng byte và đưa vào firmware. Firmware sẽ khai báo model data, tạo MicroInterpreter, đăng ký các toán tử cần thiết, cấp phát tensor arena và lấy con trỏ tới input và output tensor. Ngoài mô hình, firmware còn phải chứa các hằng số chuẩn hóa dữ liệu như min, max hoặc mean, std nếu cần.

Về mặt tổ chức mã, nên tách phần AI thành các tệp riêng như model_data.h, inference.h và inference.cpp thay vì nhét toàn bộ vào file .ino chính. Cách này giữ firmware dễ đọc và tạo đường biên rõ ràng giữa phần IoT hạ tầng và phần AI. Mặc dù đây là phần chưa có trong repo hiện tại, luận văn coi đây là thực hành triển khai chuẩn nên cần trình bày rõ.

### 5.7.4. Thiết kế pipeline suy luận cục bộ trên thiết bị

Pipeline suy luận cục bộ có thể được thiết kế theo các bước sau. Bước một, firmware tích lũy đủ số mẫu trong cửa sổ. Bước hai, dữ liệu được chuẩn hóa hoặc biến thành vector đặc trưng. Bước ba, vector này được lượng tử hóa theo scale và zero-point của input tensor INT8. Bước bốn, interpreter.invoke được gọi. Bước năm, output tensor được giải lượng tử hoặc diễn giải thành lớp dự đoán. Bước sáu, firmware quyết định hành động, ví dụ chỉ gửi kết quả lên server hoặc vừa gửi vừa kích hoạt một chân output cục bộ.

Pseudo-code minh họa:

```text
collect_new_sample()
update_window_buffer()

if window_is_ready:
    features = extract_features(window_buffer)
    q_input = quantize_int8(features, input_scale, input_zero_point)
    write_input_tensor(q_input)
    invoke_model()
    prediction = decode_output_tensor()

    if prediction indicates anomaly:
        trigger_local_action()

    send_inference_result_to_server(prediction)
```

Pipeline này cho thấy AI không thay thế hệ thống hiện tại mà bổ sung một lớp xử lý ngay trước khi dữ liệu được đẩy lên backend.

## 5.8. ESP32 inference và cơ chế phản ứng tại biên

### 5.8.1. Chuỗi xử lý đầu vào cho mô hình

Chuỗi xử lý đầu vào bắt đầu từ các mẫu analog thu được theo chu kỳ. Những mẫu này được lưu trong bộ đệm vòng. Khi đủ số lượng mẫu cho một cửa sổ, firmware tính đặc trưng hoặc dùng trực tiếp chuỗi mẫu đã chuẩn hóa. Sau đó dữ liệu được chuyển sang dạng đúng với input tensor của mô hình. Nếu mô hình là INT8, đây là lúc cần áp dụng phép lượng tử hóa đầu vào.

Điều quan trọng là chuỗi xử lý này phải đồng nhất với pipeline khi huấn luyện. Nếu ở máy tính dùng min-max normalization nhưng trên ESP32 lại dùng thang khác, mô hình sẽ suy luận sai lệch. Vì vậy, luận văn coi sự nhất quán giữa training pipeline và deployment pipeline là một nguyên tắc bắt buộc.

### 5.8.2. Thực thi suy luận trên thiết bị

Khi dữ liệu đầu vào đã sẵn sàng, thiết bị ghi dữ liệu vào tensor đầu vào và gọi hàm suy luận. Thời gian suy luận phải được đo để chắc chắn không phá vỡ chu kỳ đọc sensor. Nếu thời gian quá dài, có thể giảm kích thước cửa sổ, giảm số đặc trưng hoặc thay mô hình nhỏ hơn. Đây là bài toán tối ưu đa mục tiêu giữa độ chính xác và thời gian phản hồi.

Trong thực tế, phần khó nhất của suy luận trên ESP32 không chỉ nằm ở việc chạy được mô hình, mà là chạy được mô hình trong khi toàn bộ ngăn xếp IoT vẫn hoạt động ổn định. Thiết bị vẫn phải giữ WiFi, vẫn phải phản hồi WebSocket và vẫn phải duy trì điều khiển GPIO. Vì vậy, hiệu quả hệ thống phải được đánh giá ở cấp toàn cục, không phải chỉ riêng trong một hàm AI.

### 5.8.3. Diễn giải đầu ra và kích hoạt hành động

Sau khi suy luận xong, output tensor cần được diễn giải thành thông tin nghiệp vụ. Nếu mô hình là phân loại nhiều lớp, đầu ra có thể là xác suất của từng lớp và lớp dự đoán là argmax. Nếu mô hình là phát hiện bất thường, đầu ra có thể là điểm bất thường hoặc sai số tái tạo, sau đó so sánh với một ngưỡng. Việc thiết lập ngưỡng là bước cần hiệu chỉnh cẩn thận để tránh quá nhiều cảnh báo giả hoặc bỏ sót.

Khi đã diễn giải được kết quả, hệ thống có thể kích hoạt phản ứng theo nhiều mức. Mức nhẹ nhất là gửi kết quả lên backend và chỉ hiển thị trên dashboard. Mức thứ hai là gửi lên backend đồng thời bật một output cục bộ để cảnh báo tại chỗ. Mức thứ ba là cho phép backend đưa ra một quyết định phối hợp khác dựa trên cả thông tin AI và trạng thái hệ thống. Tùy bài toán, có thể chọn một trong các mức này hoặc kết hợp chúng.

### 5.8.4. Đồng bộ kết quả suy luận với backend và UI

Kết quả suy luận ở edge chỉ thật sự hữu ích khi nó được tích hợp trở lại vào vòng đời dữ liệu của hệ thống. Sau khi thiết bị có prediction, firmware nên gửi một event mới lên server, ví dụ inference:result, chứa deviceId ngầm định qua socket, pinNumber hoặc sensor group, nhãn dự đoán, confidence và timestamp. Backend lưu bản ghi này vào một bảng mới hoặc log tương ứng, sau đó broadcast tới UI. Trên dashboard, người dùng có thể xem lịch sử cảnh báo, trạng thái dự đoán hiện tại hoặc biểu đồ điểm bất thường.

Thiết kế đồng bộ này làm cho AI trở thành một phần tự nhiên của hệ thống thay vì một khối xử lý tách rời. Nói cách khác, AI không chỉ “chạy trên thiết bị”, mà phải “tham gia vào kiến trúc hệ thống” thông qua các luồng dữ liệu, lưu trữ và hiển thị giống như các dữ liệu IoT khác.

---

# CHƯƠNG 6: THỬ NGHIỆM VÀ ĐÁNH GIÁ

## 6.1. Mục tiêu thử nghiệm

...

## 6.2. Kịch bản và môi trường thử nghiệm

### 6.2.1. Kịch bản thử nghiệm hệ thống IoT nền tảng

...

### 6.2.2. Kịch bản thử nghiệm thành phần AI tại biên

...

### 6.2.3. Thiết lập công cụ đo đạc và thu thập số liệu

...

## 6.3. Đánh giá độ chính xác mô hình

### 6.3.1. Bộ chỉ số đánh giá

...

### 6.3.2. Kết quả accuracy, precision, recall, F1-score

...

### 6.3.3. Phân tích ma trận nhầm lẫn

...

## 6.4. Đánh giá độ trễ hệ thống

### 6.4.1. Độ trễ điều khiển từ UI đến ESP32

...

### 6.4.2. Độ trễ truyền dữ liệu cảm biến từ ESP32 đến UI

...

### 6.4.3. Độ trễ suy luận mô hình trên ESP32

...

## 6.5. Đánh giá sử dụng tài nguyên

### 6.5.1. Bộ nhớ RAM sử dụng trên ESP32

...

### 6.5.2. Bộ nhớ Flash cho firmware và mô hình

...

### 6.5.3. Tải xử lý trên backend và database

...

## 6.6. So sánh các phương án triển khai

### 6.6.1. So sánh cloud inference và edge inference

...

### 6.6.2. So sánh mô hình trước và sau quantization INT8

...

### 6.6.3. So sánh hiệu quả kiến trúc hiện tại với phương án tập trung truyền thống

...

## 6.7. Đánh giá tổng hợp

### 6.7.1. Các kết quả đạt được

...

### 6.7.2. Các hạn chế còn tồn tại

...

### 6.7.3. Bài học kỹ thuật rút ra

...

---

# CHƯƠNG 7: KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

## 7.1. Kết luận

...

## 7.2. Những đóng góp chính của đề tài

...

## 7.3. Hạn chế của hệ thống và của nghiên cứu

...

## 7.4. Hướng phát triển trong tương lai

### 7.4.1. Mở rộng quy mô nhiều thiết bị và nhiều gateway

...

### 7.4.2. Tối ưu pipeline dữ liệu và lưu trữ chuỗi thời gian

...

### 7.4.3. Nâng cấp mô hình AI và cơ chế cập nhật từ xa

...

### 7.4.4. Tăng cường bảo mật và khả năng chịu lỗi

...

### 7.4.5. Hoàn thiện hệ sinh thái AIoT hoàn chỉnh cho ứng dụng thực tế

...

---

# TÀI LIỆU THAM KHẢO

## A. Sách và giáo trình

...

## B. Bài báo khoa học

...

## C. Tài liệu kỹ thuật và tài liệu công nghệ

...

## D. Tài liệu mã nguồn và framework

...

---

# PHỤ LỤC

## Phụ lục A. Sơ đồ kiến trúc chi tiết

...

## Phụ lục B. Danh sách API chính của hệ thống

...

## Phụ lục C. Mã giả và đoạn mã minh họa

...

## Phụ lục D. Kết quả thực nghiệm chi tiết

...

## Phụ lục E. Hướng dẫn triển khai hệ thống

...