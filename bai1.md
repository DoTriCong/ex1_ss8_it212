# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## Phân tích các trường hợp biên

Khi đọc chuỗi JSON từ hệ thống Core Banking cũ, có thể gặp các lỗi sau:

- **ID giao dịch rỗng hoặc null** → không thể định danh giao dịch.
- **Ngày tháng sai định dạng** (ví dụ: `"2021-13-40"`) → parse LocalDateTime thất bại.
- **Số tiền âm hoặc chứa ký tự đặc biệt** (ví dụ: `"-5000"`, `"abc"`) → không hợp lệ.
- **Status không hợp lệ** (chỉ chấp nhận `"SUCCESS"` hoặc `"FAILED"`) → bỏ qua.
- **Danh sách null hoặc trống** → cần xử lý an toàn, trả về danh sách rỗng.

---

## Prompt tối ưu

"Hãy đóng vai trò là một **Senior Java Developer**. Nhiệm vụ của bạn là viết class `TransactionParser` để nhập danh sách giao dịch từ một chuỗi JSON thô.  
Yêu cầu kỹ thuật:

1. **Đầu vào**: Chuỗi JSON thô chứa danh sách giao dịch (id, amount, status, transactionDate).
2. **Đầu ra**: Trả về `List<TransactionDTO>` (Java record gồm: id, amount, status, localDateTime).
3. **Ràng buộc**:
   - Sử dụng Jackson `ObjectMapper` của Spring Boot để parse JSON.
   - Kiểm duyệt dữ liệu biên: amount > 0, status ∈ {"SUCCESS","FAILED"}, id không rỗng, ngày tháng hợp lệ.
   - Nếu dữ liệu không hợp lệ thì bỏ qua dòng đó, ghi log lỗi, không làm sập tiến trình.
4. **Dry-run CoT**: Trước khi viết code, hãy phân tích luồng suy luận từng bước (CoT) và phác thảo thuật toán.
5. **Ngôn ngữ**: Java 17.
6. **Đầu ra cuối cùng**: Mã nguồn Java hoàn chỉnh cho `TransactionParser` và `TransactionDTO`."

---

## Minh chứng chạy thực tế (Log phản hồi của AI)

### Phác thảo thuật toán (Dry-run CoT)

1. Parse chuỗi JSON thành danh sách đối tượng thô.
2. Duyệt từng giao dịch:
   - Kiểm tra id khác null và không rỗng.
   - Parse amount sang BigDecimal, kiểm tra > 0.
   - Kiểm tra status hợp lệ.
   - Parse transactionDate sang LocalDateTime.
3. Nếu hợp lệ → tạo `TransactionDTO` và thêm vào danh sách kết quả.
4. Nếu không hợp lệ → ghi log lỗi, bỏ qua.
5. Trả về danh sách kết quả.

---

### Mã nguồn Java sinh ra

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.logging.Logger;

public class TransactionParser {

    private static final Logger logger = Logger.getLogger(TransactionParser.class.getName());
    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();
        if (rawJson == null || rawJson.isBlank()) {
            return result;
        }

        try {
            List<Map<String, Object>> rawList = objectMapper.readValue(rawJson, new TypeReference<>() {});
            for (Map<String, Object> item : rawList) {
                try {
                    String id = (String) item.get("id");
                    if (id == null || id.isBlank()) {
                        logger.warning("Invalid transaction: missing id");
                        continue;
                    }

                    Object amountObj = item.get("amount");
                    BigDecimal amount;
                    try {
                        amount = new BigDecimal(amountObj.toString());
                    } catch (Exception e) {
                        logger.warning("Invalid amount for transaction id=" + id);
                        continue;
                    }
                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        logger.warning("Amount must be > 0 for transaction id=" + id);
                        continue;
                    }

                    String status = (String) item.get("status");
                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        logger.warning("Invalid status for transaction id=" + id);
                        continue;
                    }

                    String dateStr = (String) item.get("transactionDate");
                    LocalDateTime date;
                    try {
                        date = LocalDateTime.parse(dateStr);
                    } catch (DateTimeParseException e) {
                        logger.warning("Invalid date format for transaction id=" + id);
                        continue;
                    }

                    result.add(new TransactionDTO(id, amount, status, date));
                } catch (Exception e) {
                    logger.warning("Error parsing transaction: " + e.getMessage());
                }
            }
        } catch (Exception e) {
            logger.severe("Failed to parse JSON: " + e.getMessage());
        }

        return result;
    }
}
```
