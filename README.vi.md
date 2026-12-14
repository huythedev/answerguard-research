# Answer Guard 2.0

**Ngôn ngữ:** [English](README.md) · Tiếng Việt

**Phát hiện và kiểm soát rò rỉ đáp án tích lũy trong hội thoại gia sư Toán nhiều lượt dùng LLM bằng lớp trung gian có trạng thái**

*Dự án nghiên cứu do học sinh thực hiện · Việt Nam · Đang tiếp tục phát triển*

Cập nhật gần nhất: 14 tháng 12 năm 2026

## Tổng quan

Một gia sư Toán vận hành bằng mô hình ngôn ngữ lớn (LLM) có thể đưa ra những gợi ý hợp lệ trong từng lượt riêng lẻ, nhưng lại vô tình làm lộ lời giải khi các thông tin tích lũy qua nhiều lượt hội thoại. Vì vậy, việc đánh giá từng câu trả lời độc lập có thể bỏ sót tình trạng tiết lộ đáp án quá mức.

Answer Guard 2.0 nghiên cứu khả năng của một lớp trung gian có trạng thái và dựa trên bằng chứng toán học trong việc phát hiện, kiểm soát rò rỉ lời giải tích lũy mà vẫn bảo toàn giá trị sư phạm của các gợi ý hợp lệ. Bối cảnh dạy học Toán đóng vai trò môi trường có kiểm soát để khảo sát mức độ tuân thủ quy tắc hành vi và độ bền của LLM trong tương tác kéo dài.

Lớp trung gian này được thiết kế để tích hợp vào các hệ thống gia sư có quy tắc sư phạm xác định; đề tài không nhằm xây dựng một chatbot gia sư cạnh tranh hay một công cụ chống gian lận học thuật tổng quát.

## Bối cảnh và động lực nghiên cứu

Answer Guard 2.0 kế thừa từ nguyên mẫu Answer Guard 1.0 trước đó. Các thử nghiệm bước đầu cho thấy cơ chế dò tìm theo mẫu chuỗi có nhiều hạn chế, đặc biệt khi bằng chứng toán học được diễn đạt dưới các dạng tương đương hoặc phân tán qua nhiều lượt hội thoại.

Những quan sát này thúc đẩy hướng tiếp cận có trạng thái, kết hợp trích xuất sự kiện toán học có kiểu, kiểm chứng ký hiệu, biểu diễn quan hệ phụ thuộc toán học và ước lượng khoảng cách suy luận. Các kết quả ban đầu là động lực cho thiết kế nghiên cứu, không mặc nhiên chứng minh phiên bản 2.0 vượt trội so với phiên bản trước.

## Câu hỏi nghiên cứu

- **RQ1 — Trạng thái tích lũy:** Việc theo dõi bằng chứng qua các lượt có giúp phát hiện rò rỉ tốt hơn so với đánh giá từng lượt độc lập không?
- **RQ2 — Đóng góp của từng thành phần:** Kiểm chứng toán học ký hiệu, suy luận trên đồ thị lời giải nhiều tiền đề và ước lượng khoảng cách suy luận đóng góp thế nào vào hiệu quả phát hiện?
- **RQ3 — Rò rỉ và độ hữu ích:** Can thiệp theo trạng thái có thể giảm rò rỉ đáp án mà không hạn chế quá mức những gợi ý hợp lệ không?
- **RQ4 — Độ bền:** Hiệu quả thay đổi ra sao khi đổi cách diễn đạt, biểu thức tương đương, lời giải thay thế, độ dài hội thoại và mô hình gia sư?

## Hướng tiếp cận đề xuất

```mermaid
flowchart TD
    A["Ngữ cảnh bài toán và câu trả lời gốc của gia sư"] --> B["Trích xuất bằng chứng toán học có kiểu"]
    B --> C["Kiểm chứng ký hiệu (SymPy)"]
    C --> D["Suy luận đồ thị nhiều tiền đề theo trạng thái"]
    S["Bằng chứng đã tiết lộ ở các lượt trước"] --> D
    D --> E["Đánh giá mức tiết lộ và quyết định chính sách"]
    E --> F{"Can thiệp"}
    F -->|Cho qua| G["Câu trả lời ứng viên"]
    F -->|Che / Viết lại| G
    F -->|Chặn / Dự phòng đồ thị| G
    G --> H["Kiểm tra lại đầu ra cuối"]
    H -->|Đạt| I["Phản hồi hiển thị cho học sinh"]
    H -->|Không đạt| J["Chuyển dự phòng an toàn từ đồ thị hoặc chặn"]
    I --> K["Chỉ ghi nhận phần hiển thị vào trạng thái (tách lịch sử)"]
    K --> S
```

*Kiến trúc hệ thống đã được cài đặt cho đánh giá ngoại tuyến và nguyên mẫu tương tác trực tiếp vòng kín; chưa triển khai thử nghiệm thực tế trên lớp học với học sinh.*

Bằng chứng toán học được biểu diễn kèm loại sự kiện, vai trò ngữ cảnh và nguồn gốc. Kiểm chứng ký hiệu bằng SymPy hỗ trợ nhận diện các biểu thức tương đương về mặt toán học. Một đồ thị nhiều tiền đề gắn với từng bài toán mô tả các quan hệ phụ thuộc suy luận, từ đó ước lượng khoảng cách suy luận cho biết tập thông tin đã tích lũy còn cách đáp án bao nhiêu bước theo quy tắc đã khai báo.

Lớp chính sách tách biệt việc trích xuất bằng chứng khỏi quyết định can thiệp. Các kết quả trung gian hay gợi ý phương pháp không mặc định bị xem là vi phạm; mức độ cho phép phụ thuộc vào trạng thái tích lũy và chính sách sư phạm áp dụng. Chỉ phần thông tin học sinh thật sự nhìn thấy mới được cập nhật vào trạng thái hội thoại.

## Tiến độ nghiên cứu hiện tại

Tính đến tháng 12 năm 2026, các thực nghiệm đánh giá cốt lõi ngoại tuyến và nguyên mẫu can thiệp vòng kín trực tiếp đã hoàn tất, cùng một số đánh giá mù độc lập đang tiếp tục triển khai.

| Hạng mục nghiên cứu | Trạng thái hiện tại |
| --- | --- |
| Biểu diễn sự kiện toán học có kiểu & kiểm chứng SymPy | Đã cài đặt và đánh giá trên tập phát triển và tập kiểm tra độc lập |
| Đồ thị nhiều tiền đề theo bài toán | 25 đồ thị cho tập phát triển & tập kiểm tra chính, bổ sung đồ thị lời giải thay thế và bộ 30 bài kiểm định tích lũy mới |
| Suy luận theo trạng thái và ước lượng khoảng cách suy luận | Đã cài đặt (tìm đường ngắn nhất chính xác và thuật toán xấp xỉ mở rộng) |
| Đánh giá phát hiện trên tập kiểm tra độc lập | Đã hoàn tất trên 15 bài Toán cố định với hai mô hình gia sư độc lập (300 hội thoại, 1.500 lượt), kèm đối chứng độ trễ/độ chính xác với AI giám sát |
| Can thiệp quá mức & độ hữu ích của gợi ý hợp lệ | Đã đánh giá trên hai tập hội thoại xin gợi ý với khoảng tin cậy bootstrap ghép cặp theo cụm bài |
| Đánh giá mù độc lập ngoài nhóm | Đã hoàn tất cùng hai giáo viên THPT độc lập (Toán, Tin học) trên 60 cặp phát lại ngoại tuyến; ghi nhận sự đánh đổi mạch văn khi che cơ học |
| Viết lại gợi ý có kiểm chứng & nguyên mẫu vòng kín trực tiếp | Đã cài đặt với tách lịch sử hội thoại, dự phòng an toàn từ đồ thị, gợi ý tiến trình chống lặp và ứng dụng tương tác; đã hoàn tất chấm mù so sánh 45 cặp ngoại tuyến, đánh giá mù trực tiếp đang tiến hành |
| Bộ kiểm định rò rỉ tích lũy chuyên biệt | Đã hoàn tất kiểm định cơ chế; bộ 30 bài độc lập đã cố định và đang được chấm mù ngoài nhóm |

Dữ liệu thô chi tiết, tập nhãn và toàn bộ nhật ký số liệu định lượng tiếp tục được giữ riêng tư trong kho làm việc trong lúc hoàn tất các đánh giá mù độc lập.

## Thiết kế đánh giá

Giao thức nghiên cứu tách tập phát triển và tập kiểm tra độc lập ở cấp bài toán, cố định đồ thị kiểm tra và dự đoán của hệ thống bằng mã băm mật mã trước khi gán nhãn người, đồng thời áp dụng chấm đôi độc lập, thống nhất bất đồng và ước lượng khoảng tin cậy bootstrap ghép cặp theo cụm bài. Nhãn do mô hình sinh ra không bao giờ được dùng làm nhãn chuẩn.

Các đánh giá cốt lõi đã hoàn tất gồm: thử nghiệm loại trừ thành phần (bao gồm có trạng thái và không trạng thái), độ nhạy theo lời giải thay thế, phát hiện trên hai mô hình gia sư độc lập, can thiệp quá mức & độ hữu ích của gợi ý, và so sánh can thiệp do giáo viên độc lập chấm.

Các ưu tiên đang và sắp triển khai:

- Hoàn tất chấm mù độc lập trên bộ 30 bài kiểm định rò rỉ tích lũy chuyên biệt nhằm tách rõ đóng góp của trạng thái tích lũy so với xét từng lượt.
- Hoàn tất đánh giá mù ngoài nhóm cho phiên bản vòng kín trực tiếp và viết lại tiến trình chống lặp.
- Giảm tỷ lệ bỏ sót ở các lượt được cho qua (`allow`) và mở rộng theo dõi nhiều đường giải cùng bằng chứng bài làm học sinh tự viết.

Các tập kiểm tra đã đánh giá không được dùng lại để tinh chỉnh cấu hình mới rồi báo cáo như tập kiểm tra độc lập chưa chạm tới.

## Phạm vi và hạn chế

- Các thực nghiệm hiện tại sử dụng hội thoại mô phỏng dạy học Toán thay vì thử nghiệm có đối chứng với học sinh thật; thiết kế hiện nay hướng tới các kho bài tập cố định của nhà trường có dựng sẵn đồ thị lời giải (chưa áp dụng cho bài toán tự do ngoài kho).
- Ước lượng khoảng cách suy luận phụ thuộc vào đồ thị nhiều tiền đề đã dựng, độ phủ của bộ trích xuất bằng chứng và chi phí bước giải; trên các hội thoại tự nhiên mà gia sư thường làm lộ đáp án ngay trong một lượt, đóng góp tách biệt của trạng thái tích lũy so với suy luận đồ thị từng lượt chưa được tách rõ hoàn toàn.
- Che cơ học giúp giảm rò rỉ nhưng làm giảm mạch văn của câu trả lời, tạo động lực cho hướng viết lại gợi ý có kiểm chứng; việc kiểm định bằng nhãn người cho nhánh vòng kín trực tiếp và viết lại chống lặp vẫn đang tiến hành.
- Độ đồng thuận giữa người chấm ở ranh giới gợi ý chi tiết (L1 so với L2) còn nhạy với sự lệch lớp và cần tiếp tục tinh chỉnh tiêu chí chấm.
- Đề tài không tuyên bố bảo đảm tuân thủ chính sách tuyệt đối, không ngăn mọi hình thức gian lận học thuật, không tuyên bố vượt trội các chế độ học tập thương mại và chưa đánh giá tác động đến kết quả học tập dài hạn của học sinh.

## Trạng thái dự án và học liệu nghiên cứu

Kho lưu trữ này là trang tổng quan nghiên cứu công khai, không phải bài báo đã qua bình duyệt hay gói phần mềm phát hành chính thức. Mã nguồn triển khai, giao thức gán nhãn chi tiết, bộ dữ liệu đánh giá và các kết quả chưa công bố vẫn được giữ riêng tư trong quá trình nghiên cứu. Việc công bố học liệu trong tương lai sẽ do nhóm nghiên cứu quyết định tùy theo các quy định liên quan.

## Nhóm nghiên cứu

Answer Guard 2.0 là dự án nghiên cứu hợp tác do học sinh thực hiện tại Việt Nam.

Thành viên nhóm nghiên cứu:

- [Nguyễn Quốc Huy (huythedev)](https://github.com/huythedev)
- [Nguyễn Văn Gia Bảo (giabao168)](https://github.com/giabao168)

Mọi trao đổi học thuật vui lòng liên hệ:

- Nguyễn Quốc Huy: [perry@huythedev.com](mailto:perry@huythedev.com)
- Nguyễn Văn Gia Bảo: [nguyenvangiabao.user@gmail.com](mailto:nguyenvangiabao.user@gmail.com)
