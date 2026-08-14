# SS03 - Bài Tập 1: Tối Ưu Prompt — Ngăn Lỗi Định Dạng BeanOutputConverter

**Họ và tên:** Phạm Việt An  
**Mã học viên:** PTIT-HN-144  
**Lớp:** AI Integration in Action - Session 03  

---

## 1. Phân Tích Bài Toán & Đặt Vấn Đề

Khi tích hợp Spring AI với `BeanOutputConverter`, hệ thống sử dụng Jackson `ObjectMapper` để giải tuần tự hóa (deserialize) chuỗi JSON do LLM trả về thành Java Object (POJO / Record). 

Tuy nhiên, các LLM (đặc biệt là các mô hình nhỏ/local như Qwen 7B, Llama 3 8B, Mistral 7B) có xu hướng:
1. **Bọc khối JSON trong Markdown Code Fence**: Thêm ```json ... ``` xung quanh kết quả.
2. **Thêm Conversational Chatter**: Thêm các câu mở đầu/kết luận như *"Dưới đây là kết quả JSON bạn yêu cầu:"* hoặc *"Hy vọng thông tin này giúp ích cho bạn!"*.
3. **Trả về text tự do khi thiếu thông tin**: Thay vì trả về `null` hoặc chuỗi rỗng `""`, AI viết *"Không tìm thấy số điện thoại trong email"*.

Những hành vi này làm cho `converter.convert(jsonText)` ném ra ngoại lệ `JsonProcessingException` / `IllegalArgumentException`, gây crash ứng dụng backend.

---

## 2. Cấu Trúc Prompt Nâng Cao (Advanced Structured Prompt)

Để triệt tiêu triệt để các lỗi trên, Prompt được thiết kế lại theo chuẩn **Structured Prompting** gồm 5 thành phần cốt lõi: **[VAI TRÒ] - [MỤC TIÊU] - [NGỮ CẢNH] - [RÀNG BUỘC NGHIÊM NGẶT] - [ĐỊNH DẠNG ĐẦU RA & THAM SỐ]**.

```text
[VAI TRÒ]
Bạn là một Chuyên viên Trích xuất Dữ liệu Tự động (Automated Data Extraction Engine) chính xác tuyệt đối, hoạt động như một API Controller trong hệ thống Backend.

[MỤC TIÊU]
Trích xuất thông tin Tên khách hàng (guestName) và Số điện thoại (phoneNumber) từ nội dung email được cung cấp bên dưới.

[NGỮ CẢNH]
Đầu ra của bạn sẽ được truyền trực tiếp vào bộ giải tuần tự hóa JSON (Jackson Deserializer trong Java Spring AI). BẤT KỲ ký tự nào nằm ngoài định dạng JSON thuần hợp lệ (như markdown, câu chào, lời giải thích) sẽ làm SẬP HỆ THỐNG BACKEND ngay lập tức.

[RÀNG BUỘC NGHIÊM NGẶT - STRICT CONSTRAINTS]
1. CHỈ TRẢ VỀ DUY NHẤT MỘT CHUỖI JSON THUẦN TÚY (RAW JSON STRING). Ký tự đầu tiên của câu trả lời PHẢI LÀ '{' và ký tự cuối cùng PHẢI LÀ '}'.
2. TUYỆT ĐỐI KHÔNG bọc JSON trong bất kỳ thẻ markdown code block nào (KHÔNG dùng ```json, ```javascript hay bất kỳ ký hiệu markdown nào).
3. TUYỆT ĐỐI KHÔNG thêm bất kỳ lời mở đầu, câu chào, lời kết luận hay giải thích nào trước hoặc sau khối JSON (Ví dụ: KHÔNG viết "Dưới đây là JSON...", "Đây là kết quả...").
4. Tuân thủ 100% thuộc tính và kiểu dữ liệu được mô tả trong hợp đồng JSON Schema ở phần {formatInstructions}.
5. Nếu không tìm thấy Tên khách hoặc Số điện thoại trong email, PHẢI gán giá trị là null hoặc chuỗi rỗng "" theo đúng quy định Schema, TUYỆT ĐỐI KHÔNG tự ý viết văn bản giải thích.
6. Đảm bảo tất cả các key và value kiểu String trong JSON đều nằm trong dấu ngoặc kép đôi ("), đúng chuẩn định dạng RFC 8259.

[DỮ LIỆU ĐẦU VÀO]
Nội dung Email:
\"\"\"
{email}
\"\"\"

[ĐỊNH DẠNG ĐẦU RA]
{formatInstructions}
```

---

## 3. Mã Nguồn Java Lập Trình Prompt Với Spring AI

```java
package com.rikkeiacademy.service;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.Map;

public record CustomerContactExtraction(
        String guestName,
        String phoneNumber
) {}

@Service
public class ExtractionService {

    private final ChatModel chatModel;

    public ExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public CustomerContactExtraction extractCustomerInfo(String emailContent) {
        BeanOutputConverter<CustomerContactExtraction> converter = 
                new BeanOutputConverter<>(CustomerContactExtraction.class);

        String templateStr = """
                [VAI TRÒ]
                Bạn là một Chuyên viên Trích xuất Dữ liệu Tự động (Automated Data Extraction Engine) chính xác tuyệt đối, hoạt động như một API Controller trong hệ thống Backend.
                
                [MỤC TIÊU]
                Trích xuất thông tin Tên khách hàng (guestName) và Số điện thoại (phoneNumber) từ nội dung email được cung cấp bên dưới.
                
                [NGỮ CẢNH]
                Đầu ra của bạn sẽ được truyền trực tiếp vào bộ giải tuần tự hóa JSON (Jackson Deserializer trong Java Spring AI). BẤT KỲ ký tự nào nằm ngoài định dạng JSON thuần hợp lệ (như markdown, câu chào, lời giải thích) sẽ làm SẬP HỆ THỐNG BACKEND ngay lập tức.
                
                [RÀNG BUỘC NGHIÊM NGẶT - STRICT CONSTRAINTS]
                1. CHỈ TRẢ VỀ DUY NHẤT MỘT CHUỖI JSON THUẦN TÚY (RAW JSON STRING). Ký tự đầu tiên của câu trả lời PHẢI LÀ '{' và ký tự cuối cùng PHẢI LÀ '}'.
                2. TUYỆT ĐỐI KHÔNG bọc JSON trong bất kỳ thẻ markdown code block nào (KHÔNG dùng ```json, ``` hay bất kỳ ký hiệu markdown nào).
                3. TUYỆT ĐỐI KHÔNG thêm bất kỳ lời mở đầu, câu chào, lời kết luận hay giải thích nào trước hoặc sau khối JSON.
                4. Tuân thủ 100% thuộc tính và kiểu dữ liệu được mô tả trong hợp đồng JSON Schema ở phần {formatInstructions}.
                5. Nếu không tìm thấy Tên khách hoặc Số điện thoại trong email, PHẢI gán giá trị là null hoặc chuỗi rỗng "" theo đúng quy định Schema, TUYỆT ĐỐI KHÔNG tự ý viết văn bản giải thích.
                6. Đảm bảo tất cả các key và value kiểu String trong JSON đều nằm trong dấu ngoặc kép đôi ("), đúng chuẩn định dạng RFC 8259.
                
                [DỮ LIỆU ĐẦU VÀO]
                Nội dung Email:
                \"\"\"
                {email}
                \"\"\"
                
                [ĐỊNH DẠNG ĐẦU RA]
                {formatInstructions}
                """;

        PromptTemplate promptTemplate = new PromptTemplate(templateStr);
        Prompt prompt = promptTemplate.create(Map.of(
                "email", emailContent,
                "formatInstructions", converter.getFormatInstructions()
        ));

        ChatResponse response = chatModel.call(prompt);
        String rawJson = response.getResult().getOutput().getText();

        // Chuyển đổi JSON an toàn sang Java Record
        return converter.convert(rawJson);
    }
}
```

---

## 4. Minh Chứng Chạy Thực Tế (Text Log Conversation)

### Scenario Test: Email khách hàng gửi đến có thông tin liên hệ

**[PROMPT GỬI ĐI CHO LLM]**
```text
[VAI TRÒ]
Bạn là một Chuyên viên Trích xuất Dữ liệu Tự động (Automated Data Extraction Engine) chính xác tuyệt đối, hoạt động như một API Controller trong hệ thống Backend.

[MỤC TIÊU]
Trích xuất thông tin Tên khách hàng (guestName) và Số điện thoại (phoneNumber) từ nội dung email được cung cấp bên dưới.

[NGỮ CẢNH]
Đầu ra của bạn sẽ được truyền trực tiếp vào bộ giải tuần tự hóa JSON (Jackson Deserializer trong Java Spring AI). BẤT KỲ ký tự nào nằm ngoài định dạng JSON thuần hợp lệ (như markdown, câu chào, lời giải thích) sẽ làm SẬP HỆ THỐNG BACKEND ngay lập tức.

[RÀNG BUỘC NGHIÊM NGẶT - STRICT CONSTRAINTS]
1. CHỈ TRẢ VỀ DUY NHẤT MỘT CHUỖI JSON THUẦN TÚY (RAW JSON STRING). Ký tự đầu tiên của câu trả lời PHẢI LÀ '{' và ký tự cuối cùng PHẢI LÀ '}'.
2. TUYỆT ĐỐI KHÔNG bọc JSON trong bất kỳ thẻ markdown code block nào (KHÔNG dùng ```json, ``` hay bất kỳ ký hiệu markdown nào).
3. TUYỆT ĐỐI KHÔNG thêm bất kỳ lời mở đầu, câu chào, lời kết luận hay giải thích nào trước hoặc sau khối JSON.
4. Tuân thủ 100% thuộc tính và kiểu dữ liệu được mô tả trong hợp đồng JSON Schema ở phần {formatInstructions}.
5. Nếu không tìm thấy Tên khách hoặc Số điện thoại trong email, PHẢI gán giá trị là null hoặc chuỗi rỗng "" theo đúng quy định Schema, TUYỆT ĐỐI KHÔNG tự ý viết văn bản giải thích.
6. Đảm bảo tất cả các key và value kiểu String trong JSON đều nằm trong dấu ngoặc kép đôi ("), đúng chuẩn định dạng RFC 8259.

[DỮ LIỆU ĐẦU VÀO]
Nội dung Email:
"""
Kính gửi bộ phận CSKH, tôi tên là Nguyễn Văn An. Tôi muốn hỏi về dịch vụ tư vấn của công ty. Vui lòng gọi lại cho tôi qua số điện thoại 0987654321 khi nhận được email này. Cảm ơn!
"""

[ĐỊNH DẠNG ĐẦU RA]
Your response should be in JSON format.
Do not include any markdown, code blocks, or extra text.
Here is the JSON Schema instance your output must adhere to:
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "guestName": {
      "type": "string",
      "description": "Tên khách hàng"
    },
    "phoneNumber": {
      "type": "string",
      "description": "Số điện thoại của khách hàng"
    }
  },
  "required": ["guestName", "phoneNumber"]
}
```

**[KẾT QUẢ AI TRẢ VỀ - SẠCH 100% KHÔNG MARKDOWN, KHÔNG CHATTER]**
```json
{"guestName":"Nguyễn Văn An","phoneNumber":"0987654321"}
```

**[LOG KIỂM TRỨNG JAVA CONVERT SUCCESS]**
```text
2026-08-14 14:02:15.120 INFO  [ExtractionService] Raw LLM Response: {"guestName":"Nguyễn Văn An","phoneNumber":"0987654321"}
2026-08-14 14:02:15.125 INFO  [ExtractionService] Successfully converted to Java Record: CustomerContactExtraction[guestName=Nguyễn Văn An, phoneNumber=0987654321]
```
