# Kế hoạch triển khai PayShield

PayShield là dự án cá nhân mô phỏng một cổng thanh toán VNĐ. Mục tiêu khi tốt nghiệp là có một bản demo công khai mà tác giả có thể triển khai lại từ mã nguồn, giải thích từng quyết định, chứng minh tiền được ghi nhận đúng và tự xử lý sự cố.

Tài liệu gốc là [PayShield Idea](PayShield_Idea.docx). Đây là kế hoạch đề xuất. Các quy tắc chi tiết trong [phân tích nghiệp vụ](docs/requirements.md) cần được chốt bằng ví dụ trước khi lập trình phần liên quan. [Kế hoạch kiểm thử và vận hành](docs/verification.md) mô tả cách thu bằng chứng.

## Phạm vi và nguồn lực

**Mốc hiện tại:** Đã chốt luồng thanh toán cơ bản. Chuyển sang [đầu việc tạo link thanh toán](docs/create-payment.md). Bỏ qua buổi QA trên giấy ở giai đoạn này. Khi triển khai, BA/Dev cập nhật tài liệu cùng thay đổi nghiệp vụ. Lộ trình theo tuần bên dưới là kế hoạch ban đầu để tham chiếu.

Giả định một người làm 12 giờ mỗi tuần trong 16 tuần, tổng cộng 192 giờ. Mỗi tuần dành 2 giờ phân tích và thiết kế, 5 giờ xây dựng, 3 giờ kiểm thử và vận hành, 1 giờ tổng kết, 1 giờ dự phòng. Đo lại thời gian thực tế sau tuần 2. Tuần 16 dành cho phát hành và xử lý phát sinh. Lịch tính theo tuần kể từ ngày bắt đầu vì chưa có ngày tốt nghiệp cụ thể.

- Bản đầu có một website mẫu, một ngân hàng giả lập, thanh toán VNĐ, hoàn tiền, đánh giá rủi ro theo quy tắc, xác thực bổ sung, sổ cái kép, đối soát và webhook. Dùng hai cửa hàng dữ liệu mẫu để kiểm thử phân quyền trên cùng hệ thống.
- Giữ kiến trúc đề xuất trong Idea. Một ứng dụng ASP.NET Core .NET 10 chia mô-đun, SQL Server và giao diện React với TypeScript. Ban đầu chạy tiến trình nền trong cùng ứng dụng. Lưu công việc cần xử lý trong SQL để tiếp tục sau khi khởi động lại. Dùng Docker để tái tạo môi trường.
- Giới hạn demo ở dữ liệu giả. Để sau bản đầu các phần kết nối ngân hàng thật, học máy, đa tiền tệ, giao diện phân tích nâng cao và tách dịch vụ.

## Cách một người đảm nhiệm bốn vai trò

| Vai trò | Câu hỏi phải trả lời mỗi tuần | Sản phẩm công việc |
|---|---|---|
| PM | Tuần này giảm được rủi ro nào? Việc gì đang chặn mốc tiếp theo? | Mục tiêu tuần, issue có ước lượng, phụ thuộc, thời gian thực tế và quyết định điều chỉnh |
| BA | Ai được làm gì, khi nào, với dữ liệu nào? Khi kết quả chưa rõ thì ai xử lý? | Luồng chính và ngoại lệ, quy tắc, ví dụ đầu vào và kết quả mong đợi |
| Dev | Thành phần nào sở hữu dữ liệu? Nếu hai yêu cầu đến cùng lúc hoặc ứng dụng dừng giữa chừng thì sao? | Sơ đồ, hợp đồng API, quyết định thiết kế, thay đổi nhỏ có thể chạy và hoàn tác |
| QA và vận hành | Bằng chứng nào chứng minh kết quả đúng? Phát hiện lỗi và phục hồi bằng cách nào? | Ca kiểm thử, dữ liệu trước và sau, log đã lọc, hướng dẫn phục hồi và kết quả diễn tập |

Đầu tuần chọn một mục tiêu có thể demo. Giữa tuần kiểm tra luồng thành công và ít nhất một tình huống lỗi. Cuối tuần chạy lại trên dữ liệu sạch, ghi kết quả và cập nhật kế hoạch. Giới hạn một issue đang làm. Khi tự duyệt thay đổi, đọc lại tiêu chí nghiệm thu trước khi xem mã.

**Điều kiện bắt đầu một issue** gồm tác nhân, mục tiêu, phạm vi, phụ thuộc, ví dụ thành công và thất bại, dữ liệu bị thay đổi và cách quan sát kết quả. Tách việc lớn hơn một tuần.

**Điều kiện đóng issue** gồm tiêu chí đạt, kiểm thử liên quan chạy lại được, quyền truy cập đã kiểm tra, hướng dẫn chạy đã cập nhật và có bằng chứng gắn với phiên bản. Với thay đổi dữ liệu cần thử nâng cấp từ phiên bản trước và ghi cách phục hồi khi triển khai lỗi.

## Lộ trình 16 tuần

Mã trong bảng liên kết với [yêu cầu](docs/requirements.md) và [ca kiểm thử](docs/verification.md). Mỗi hàng là mục tiêu cuối tuần, có thể tách thành các issue nhỏ khi bắt đầu tuần đó.

| Tuần | Phân tích và quyết định | Xây dựng và bàn giao | Cách xác nhận hoàn thành |
|---|---|---|---|
| 01 | Xác định bốn vai trò, vẽ luồng đơn 20 triệu, phân biệt đơn hàng, yêu cầu thanh toán và lần gọi ngân hàng. Chốt B01–B05. | Lập bảng công việc, từ điển nghiệp vụ, sơ đồ ngữ cảnh và bảng chuyển trạng thái. | Diễn giải được khách bấm hai lần, ngân hàng từ chối và ngân hàng mất phản hồi. Mỗi bước có chủ thể, dữ liệu và kết quả. |
| 02 | Chốt B06–B10, quyền truy cập, tài khoản kế toán mô phỏng, giới hạn hoàn và quy tắc cảnh báo. | Thiết kế quan hệ dữ liệu, ràng buộc duy nhất, hợp đồng API và webhook mẫu, sơ đồ tuần tự khi timeout. Ghi quyết định về kiến trúc và ngân sách triển khai. | Dùng dữ liệu trên giấy chạy T01–T10. Xác định dữ liệu nào chứng minh từng kết quả. Điều chỉnh ước lượng. |
| 03 | Xác định ranh giới mô-đun, cấu hình riêng từng môi trường và quyền đăng nhập. | Khởi tạo Git và dự án, kết nối SQL, migration đầu, đăng nhập, vai trò, dữ liệu mẫu, kiểm tra tự động khi gửi thay đổi. | Từ thư mục mới có thể dựng DB, chạy ứng dụng và kiểm thử. Tài khoản sai vai trò bị từ chối. |
| 04 | Phân biệt người dùng đăng nhập với website gọi API bằng khóa cửa hàng. | Quản lý cấp, thu hồi khóa, tạo yêu cầu và tra cứu theo cửa hàng, liên kết thanh toán, lịch sử trạng thái. | T05 và T10 trên các API hiện có. Kiểm tra khóa đã thu hồi và các trường nhạy cảm trong log. |
| 05 | Xác định lúc yêu cầu được coi là đã tiếp nhận và cách xử lý xung đột. | Tạo giao dịch chống trùng, lưu công việc gửi ngân hàng, ngân hàng giả lập có tra cứu theo mã và chế độ thành công, từ chối, mất phản hồi. | T01, T06 ở mức tạo yêu cầu và số lần trừ tại ngân hàng. Hai yêu cầu song song tạo một giao dịch. |
| 06 | Chốt thời điểm được ghi sổ, tài khoản ghi nợ và ghi có. | Ghi sổ kép, cập nhật trạng thái và lưu sự kiện trong cùng giao dịch SQL. | T04, T07. Tiêm lỗi giữa các thao tác ghi và xác minh rollback. |
| 07 | Quy định cách xử lý kết quả chưa rõ, giới hạn thử lại và chuyển kiểm tra thủ công. | Tiến trình nền đối soát, nhận lại công việc bị gián đoạn, log theo mã giao dịch. | T01, T02 và T11. Khởi động lại giữa lúc xử lý, xác minh số lần trừ và số bút toán. |
| 08 | Chọn kịch bản demo đầu tiên và mô hình triển khai thử. | Trang đặt hàng và thanh toán tối giản, website tra cứu trạng thái qua API, đóng gói Docker và triển khai môi trường thử. | Tạo đơn từ trình duyệt, theo dõi qua ngân hàng đến sổ cái. Thử mất phản hồi trên môi trường thử và ghi lại kết quả. |
| 09 | Chốt hoàn từng phần, hai yêu cầu hoàn đồng thời và hoàn chưa rõ kết quả. | API hoàn, giữ hạn mức, tra cứu kết quả hoàn, bút toán đảo và lịch sử. | T08 và T05 cho hoàn tiền. Đối chiếu số đã hoàn, đang giữ và còn được hoàn. |
| 10 | Chốt nội dung sự kiện, cách kiểm tra chữ ký và hợp đồng gửi lại. | Gửi webhook từ sự kiện đã lưu, website tiếp nhận chống trùng, theo dõi từng lần gửi. | T03, T09. Dừng website rồi bật lại, kiểm tra số lần xác nhận đơn. |
| 11 | Chốt ngưỡng, thứ tự áp dụng quy tắc và thời hạn xác thực. | Đánh giá trước khi gọi ngân hàng, lưu lý do và phiên bản quy tắc, thêm xác thực nhiều yếu tố cho luồng cần thiết. | T12 ở các biên và khi hết hạn. Kiểm tra số lệnh gửi ngân hàng trước và sau xác thực. |
| 12 | Xác định quyền duyệt, từ chối và thông tin cần kiểm toán. | Màn hình chuyên viên xử lý cảnh báo, lịch sử quyết định và lý do. | T05, T10, T12. Hai người cùng xử lý một cảnh báo chỉ tạo một quyết định có hiệu lực. |
| 13 | Rà soát trải nghiệm của khách và cửa hàng khi chờ, lỗi hoặc hoàn tiền. | Hoàn thiện website mẫu, trang tra cứu của khách, quản lý giao dịch và khóa của cửa hàng, màn hình quản trị tối thiểu. | Chạy toàn bộ hành trình theo bốn vai trò trên môi trường thử, ghi lỗi và ưu tiên sửa. |
| 14 | Xác định dấu hiệu sự cố, ngưỡng cảnh báo ban đầu và cách kiểm tra tính toàn vẹn. | Bổ sung chỉ số, cảnh báo, hướng dẫn xử lý, sao lưu và phục hồi vào DB riêng. | Diễn tập ba sự cố trong kế hoạch vận hành. Đo thời gian phát hiện và phục hồi. |
| 15 | Đối chiếu tiêu chí nghiệm thu với bản chuẩn bị phát hành. | Sửa lỗi, chạy hồi quy, hoàn thiện CI, cấu hình deploy, tài liệu tích hợp API tiếng Anh và README. | Chạy T01–T12, thử cài mới theo README, kiểm tra bản triển khai, diễn tập quay về phiên bản trước. |
| 16 | Đánh giá điều kiện phát hành và giới hạn đã biết. | Đưa bản demo lên môi trường công khai, công bố mã nguồn trên GitHub, gắn phiên bản và chuẩn bị nội dung CV. | Dùng trình duyệt mới thử đường dẫn demo và hướng dẫn tích hợp. Trình bày trong 5 phút, dẫn được tới bằng chứng kiểm thử và một báo cáo sự cố. |

## Quản lý tiến độ và quyết định

- Cuối tuần 2 chỉ chuyển sang xây dựng khi giải thích được các trạng thái, quyền và cách kiểm chứng năm tiêu chí gốc. Cuối tuần 8 cần có luồng chạy trên môi trường thử. Cuối tuần 12 cần chạy được toàn bộ nghiệp vụ chính. Cuối tuần 16 cần có bản phát hành tái tạo được.
- Theo dõi giờ dự kiến và thực tế, số tiêu chí đã chứng minh trên phiên bản hiện tại, lỗi còn mở và ngày dự kiến đạt mốc. Nếu trễ một tuần, giảm phần trang trí giao diện và tùy biến báo cáo trước. Nếu vẫn trễ, ước lượng lại và ghi rõ phạm vi dời sang phiên bản sau.
- Dừng phát hành nếu có lỗi trừ tiền trùng, sai lệch sổ, hoàn vượt hạn mức, lộ dữ liệu giữa cửa hàng hoặc demo không phục hồi được sau lỗi. Ghi ca tái hiện, sửa và chạy lại toàn bộ nhóm liên quan.
- Với mỗi quyết định lớn, lưu bối cảnh, phương án đã cân nhắc, lựa chọn, đánh đổi và phép thử có thể khiến mình đổi quyết định. Ưu tiên các quyết định về chống trùng, ranh giới giao dịch SQL, đối soát, giao sự kiện và cách triển khai.

## Tuần 1 theo từng buổi

| Thời lượng | Việc thực hiện | Đầu ra |
|---|---|---|
| 2 giờ | Đọc lại Idea với vai trò PM. Ghi ngày cần demo, số giờ thực có, chi phí có thể dành cho hosting. | Mốc cá nhân và danh sách việc ưu tiên |
| 2 giờ | Đóng vai khách, cửa hàng, ngân hàng và PayShield. Kể lại đơn 20 triệu ở từng bước. | Sơ đồ luồng chính, quyền và dữ liệu mỗi bên biết |
| 3 giờ | Thử gửi lặp, mất kết nối trước và sau khi trừ, hai khóa cho một đơn. | Bảng trạng thái và quyết định cho B01–B05 |
| 3 giờ | Đóng vai QA, lập bảng các bản ghi dự kiến ở cửa hàng, PayShield, ngân hàng và sổ cái. | Kết quả mong đợi cho T01, T02, T04, T06 |
| 2 giờ | Tự trình bày lại khi đóng tài liệu, ghi câu chưa giải thích được và cập nhật kế hoạch tuần 2. | Biên bản tự đánh giá, quyết định còn mở và thời gian đã dùng |

## Hồ sơ khi ra trường

README tiếng Anh dẫn tới demo, cách chạy cục bộ, sơ đồ kiến trúc, hướng dẫn tái hiện lỗi và giới hạn ngân hàng giả lập. Mỗi kết quả định lượng trên CV cần gắn với phiên bản, môi trường và kết quả đo thực tế. Kịch bản phỏng vấn đi từ một đơn hàng mất phản hồi đến truy vết, đối soát, kiểm tra sổ và xác nhận phía cửa hàng.
