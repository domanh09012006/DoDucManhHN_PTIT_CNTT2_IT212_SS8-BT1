# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống Core Banking cũ

Khi nhập dữ liệu từ hệ thống cũ, có rất nhiều lỗi dữ liệu có thể xảy ra:

### Lỗi cấu trúc JSON

* JSON không đúng cú pháp.
* Thiếu dấu ngoặc `{}`, `[]`.
* Thiếu dấu phẩy giữa các thuộc tính.

### Lỗi dữ liệu giao dịch

* `id` bị null hoặc chuỗi rỗng.
* `amount` là số âm.
* `amount` chứa ký tự không phải số (ví dụ `"abc"`).
* `status` khác các giá trị hợp lệ (`SUCCESS`, `FAILED`).
* `transactionDate` sai định dạng ngày giờ.
* Thiếu một hoặc nhiều trường bắt buộc.

### Lỗi xử lý hệ thống

* Một bản ghi lỗi làm dừng toàn bộ quá trình parse.
* Exception không được bắt khiến ứng dụng crash.
* Không có logging để truy vết dữ liệu lỗi.
* Dữ liệu hợp lệ bị bỏ qua do xử lý exception không đúng.

Vì vậy parser cần:

* Parse từng bản ghi độc lập.
* Bỏ qua bản ghi lỗi.
* Ghi log lỗi.
* Tiếp tục xử lý các bản ghi còn lại.
* Không làm sập toàn bộ tiến trình.

---

# 2. Prompt tối ưu

```text
ROLE:
Bạn là Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng và xử lý dữ liệu tích hợp từ Core Banking.

GOAL:
Hãy thiết kế lớp TransactionParser để đọc một chuỗi JSON thô chứa danh sách giao dịch và chuyển đổi thành List<TransactionDTO>.

CONTEXT:
Dữ liệu đầu vào đến từ hệ thống Core Banking cũ, chứa nhiều dữ liệu lỗi.

Mỗi giao dịch có các trường:

- id
- amount
- status
- transactionDate

Đầu ra phải là:

List<TransactionDTO>

Trong đó:

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

CONSTRAINTS:

1. Sử dụng Java 17.
2. Sử dụng Jackson ObjectMapper.
3. Sử dụng LocalDateTime.
4. amount phải > 0.
5. status chỉ chấp nhận:
   - SUCCESS
   - FAILED
6. id không được null hoặc rỗng.
7. transactionDate phải parse được sang LocalDateTime.
8. Nếu một bản ghi không hợp lệ:
   - bỏ qua bản ghi đó
   - ghi log lỗi
   - không làm dừng toàn bộ quá trình
9. Sử dụng Lombok @Slf4j để logging.
10. Code phải tuân thủ Clean Code và SOLID.

CHAIN OF THOUGHT (DRY RUN):

Trước khi viết code:

Bước 1:
Phân tích các trường hợp dữ liệu lỗi có thể xảy ra.

Bước 2:
Phác thảo thuật toán xử lý từng bản ghi.

Bước 3:
Mô tả luồng validate dữ liệu.

Bước 4:
Dry-run với ví dụ JSON chứa:
- giao dịch hợp lệ
- id rỗng
- amount âm
- amount = "abc"
- status sai
- transactionDate sai định dạng

Sau đó mới sinh code.

FORMAT OUTPUT:

1. Phân tích thuật toán.
2. Dry-run minh họa.
3. TransactionDTO record.
4. TransactionParser hoàn chỉnh.
5. Giải thích ngắn gọn về cách xử lý lỗi.
```

---

# 3. Minh chứng chạy thực tế (Text Log)

## User

```text
[Prompt tối ưu ở trên]
```

## AI

### Phân tích thuật toán

```text
Bước 1:
Nhận chuỗi JSON đầu vào.

Bước 2:
Dùng ObjectMapper đọc thành JsonNode.

Bước 3:
Duyệt từng phần tử trong mảng.

Bước 4:
Validate:

- id != null && !blank
- amount > 0
- status thuộc SUCCESS hoặc FAILED
- transactionDate parse được

Bước 5:
Nếu hợp lệ:
    tạo TransactionDTO
    thêm vào danh sách kết quả

Bước 6:
Nếu lỗi:
    ghi log
    bỏ qua bản ghi

Bước 7:
Tiếp tục xử lý đến hết danh sách.

Bước 8:
Trả về List<TransactionDTO>.
```

---

### Dry-run

#### JSON mẫu

```json
[
  {
    "id":"TX001",
    "amount":100000,
    "status":"SUCCESS",
    "transactionDate":"2026-06-25T10:00:00"
  },
  {
    "id":"",
    "amount":50000,
    "status":"SUCCESS",
    "transactionDate":"2026-06-25T10:05:00"
  },
  {
    "id":"TX003",
    "amount":-100,
    "status":"SUCCESS",
    "transactionDate":"2026-06-25T10:10:00"
  },
  {
    "id":"TX004",
    "amount":"abc",
    "status":"SUCCESS",
    "transactionDate":"2026-06-25T10:15:00"
  },
  {
    "id":"TX005",
    "amount":1000,
    "status":"PENDING",
    "transactionDate":"2026-06-25T10:20:00"
  }
]
```

#### Kết quả

```text
TX001 -> Hợp lệ -> Được thêm vào danh sách

Record 2:
id rỗng -> Bỏ qua

Record 3:
amount âm -> Bỏ qua

Record 4:
amount không phải số -> Bỏ qua

Record 5:
status không hợp lệ -> Bỏ qua

Kết quả cuối cùng:
List<TransactionDTO> chỉ chứa TX001
```

---

### TransactionDTO

```java
package com.bank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

### TransactionParser

```java
package com.bank.parser;

import com.bank.dto.TransactionDTO;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private static final String SUCCESS = "SUCCESS";
    private static final String FAILED = "FAILED";

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> transactions = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            if (!root.isArray()) {
                log.error("Input JSON phải là mảng");
                return transactions;
            }

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        throw new IllegalArgumentException("ID rỗng");
                    }

                    String amountText =
                            node.path("amount").asText();

                    BigDecimal amount =
                            new BigDecimal(amountText);

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        throw new IllegalArgumentException(
                                "Amount phải > 0");
                    }

                    String status =
                            node.path("status").asText();

                    if (!SUCCESS.equals(status)
                            && !FAILED.equals(status)) {

                        throw new IllegalArgumentException(
                                "Status không hợp lệ");
                    }

                    LocalDateTime transactionDate =
                            LocalDateTime.parse(
                                    node.path("transactionDate")
                                            .asText()
                            );

                    transactions.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    transactionDate
                            )
                    );

                } catch (Exception ex) {

                    log.error(
                            "Bỏ qua giao dịch lỗi: {}",
                            node,
                            ex
                    );
                }
            }

        } catch (Exception ex) {

            log.error(
                    "Không thể parse JSON đầu vào",
                    ex
            );
        }

        return transactions;
    }
}
```

---

### Giải thích

```text
- Sử dụng ObjectMapper để parse JSON.
- Validate từng record độc lập.
- Nếu record lỗi thì ghi log và bỏ qua.
- Không làm dừng toàn bộ tiến trình import.
- Chỉ các giao dịch hợp lệ mới được chuyển thành TransactionDTO.
- Tuân thủ Java 17, LocalDateTime và Clean Code.
```

**Kết luận:** Prompt trên đáp ứng đầy đủ Role, Goal, Context, Constraints và CoT Dry-run, giúp AI sinh mã nguồn TransactionParser có khả năng chịu lỗi cao khi nhập dữ liệu JSON từ hệ thống Core Banking cũ.
