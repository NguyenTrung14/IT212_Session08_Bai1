# BAI 1: Thuc hanh Tich hop & Sinh Code - Import giao dich JSON

## 1. Phan tich cac truong hop bien khi doc JSON tu he thong cu

Khi SecureBank nhap du lieu giao dich tu he thong Core Banking cu, chuoi JSON tho co the chua nhieu loi du lieu. Cac truong hop bien can duoc tinh den:

- **JSON null hoac rong:** Chuoi dau vao khong co noi dung, parser khong nen sap tien trinh.
- **JSON sai cu phap:** Thieu dau ngoac, thua dau phay, sai dinh dang array/object.
- **Khong dung cau truc danh sach:** Dau vao khong phai JSON array hoac object khong co truong `transactions`.
- **Thieu id giao dich:** `id` null, rong hoac chi co khoang trang.
- **Amount sai dinh dang:** `amount` la chuoi chu nhu `"abc"`, chua ky tu dac biet, null hoac la object/array.
- **Amount khong hop le ve nghiep vu:** So tien bang 0 hoac am.
- **Status khong hop le:** Chi chap nhan `SUCCESS` hoac `FAILED`; cac gia tri nhu `PENDING`, `DONE`, `ERROR` phai bi bo qua.
- **Ngay giao dich sai dinh dang:** `transactionDate` khong parse duoc sang `LocalDateTime`, vi du `2026-99-40T10:00:00`.
- **Thieu truong ngay giao dich:** Khong co `transactionDate` hoac rong.
- **Ban ghi khong phai object:** Trong mang JSON co phan tu la string, number hoac null.
- **Du lieu co field thua:** Nen bo qua field thua, chi map cac truong can thiet.
- **Loi tung dong khong duoc lam sap ca batch:** Dong nao loi thi log va bo qua, cac dong hop le van duoc import.

## 2. Prompt toi uu thiet ke cho AI

```text
[Vai tro]
Hay dong vai tro la Senior Java Developer co kinh nghiem tich hop du lieu ngan hang va xu ly du lieu loi tu he thong legacy.

[Muc tieu]
Viet ma nguon Java 17 cho class TransactionParser de parse chuoi JSON tho cua SecureBank thanh danh sach TransactionDTO hop le.

[Input]
Dau vao la mot raw JSON string dai dien cho danh sach giao dich. Moi giao dich co cac truong:
- id
- amount
- status
- transactionDate

Hay gia dinh JSON co the chua du lieu loi, vi du:
[
  {"id":"TX001","amount":1000000,"status":"SUCCESS","transactionDate":"2026-06-15T10:30:00"},
  {"id":"","amount":50000,"status":"SUCCESS","transactionDate":"2026-06-15T10:35:00"},
  {"id":"TX003","amount":"abc","status":"FAILED","transactionDate":"2026-06-15T10:40:00"},
  {"id":"TX004","amount":-20000,"status":"SUCCESS","transactionDate":"2026-06-15T10:45:00"},
  {"id":"TX005","amount":30000,"status":"PENDING","transactionDate":"2026-06-15T10:50:00"},
  {"id":"TX006","amount":90000,"status":"SUCCESS","transactionDate":"2026-99-99T10:00:00"}
]

[Processing]
1. Su dung Jackson ObjectMapper cua Spring Boot de parse JSON.
2. Parser phai chap nhan raw JSON la array truc tiep hoac object co field "transactions" la array.
3. Kiem tra tung transaction:
   - id khong duoc null/rong.
   - amount phai parse duoc thanh BigDecimal va phai > 0.
   - status chi duoc nhan SUCCESS hoac FAILED.
   - transactionDate phai parse duoc thanh LocalDateTime theo ISO format.
4. Neu mot transaction khong hop le, bo qua transaction do, ghi log WARN, khong lam sap toan bo tien trinh doc.
5. Neu ca JSON sai cu phap, ghi log ERROR va tra ve danh sach rong.
6. Khong log toan bo raw JSON vi co the chua du lieu nhay cam.

[Output]
Tra ve List<TransactionDTO>.
TransactionDTO la Java record gom:
- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

[Language/Framework]
Su dung Java 17, Spring Boot, Jackson ObjectMapper, SLF4J Logger.

[Dry-run CoT]
Truoc khi viet code, hay trinh bay luong suy luan tung buoc:
1. Phac thao thuat toan bang pseudocode.
2. Dry-run voi JSON mau o tren, neu ro dong nao hop le, dong nao bi bo qua va ly do.
3. Sau do moi sinh ma nguon Java hoan chinh cho TransactionDTO va TransactionParser.

[Dinh dang dau ra]
Tra loi bang tieng Viet, gom:
1. Phac thao thuat toan.
2. Dry-run chi tiet.
3. Ma nguon Java 17 hoan chinh trong code block markdown.
```

## 3. Minh chung chay thuc te - Text log phan hoi cua AI

~~~markdown
### USER

[Vai tro]
Hay dong vai tro la Senior Java Developer co kinh nghiem tich hop du lieu ngan hang va xu ly du lieu loi tu he thong legacy.

[Muc tieu]
Viet ma nguon Java 17 cho class TransactionParser de parse chuoi JSON tho cua SecureBank thanh danh sach TransactionDTO hop le.

[Input]
Dau vao la mot raw JSON string dai dien cho danh sach giao dich. Moi giao dich co cac truong: id, amount, status, transactionDate. JSON co the chua cac dong loi nhu id rong, amount la "abc", amount am, status khong hop le hoac ngay sai dinh dang.

[Processing]
Su dung Jackson ObjectMapper cua Spring Boot de parse JSON. Parser phai chap nhan raw JSON la array truc tiep hoac object co field "transactions" la array. Kiem tra tung transaction: id khong duoc null/rong, amount phai parse duoc thanh BigDecimal va > 0, status chi duoc nhan SUCCESS hoac FAILED, transactionDate phai parse duoc thanh LocalDateTime. Neu mot transaction khong hop le, bo qua transaction do, ghi log WARN, khong lam sap toan bo tien trinh doc. Neu ca JSON sai cu phap, ghi log ERROR va tra ve danh sach rong. Khong log toan bo raw JSON.

[Output]
Tra ve List<TransactionDTO>. TransactionDTO la Java record gom String id, BigDecimal amount, String status, LocalDateTime localDateTime.

[Language/Framework]
Su dung Java 17, Spring Boot, Jackson ObjectMapper, SLF4J Logger.

[Dry-run CoT]
Truoc khi viet code, hay trinh bay: pseudocode, dry-run voi JSON mau co cac dong loi, sau do sinh ma nguon Java hoan chinh.

### AI

## 1. Phac thao thuat toan

Pseudocode:

```text
parse(rawJson):
    if rawJson null or blank:
        log warn
        return empty list

    try:
        root = objectMapper.readTree(rawJson)
    catch JsonProcessingException:
        log error
        return empty list

    transactionArray = resolve array:
        if root is array => root
        else if root has "transactions" and it is array => root["transactions"]
        else => log warn and return empty list

    result = empty list

    for each item in transactionArray with index:
        if item is not object:
            log warn and continue

        id = read text field id
        amount = parse amount as BigDecimal
        status = read text field status and normalize uppercase
        date = parse transactionDate as LocalDateTime

        if any validation fails:
            log warn and continue

        add new TransactionDTO(id, amount, status, date) to result

    return result
```

## 2. Dry-run voi JSON mau

JSON mau:

```json
[
  {"id":"TX001","amount":1000000,"status":"SUCCESS","transactionDate":"2026-06-15T10:30:00"},
  {"id":"","amount":50000,"status":"SUCCESS","transactionDate":"2026-06-15T10:35:00"},
  {"id":"TX003","amount":"abc","status":"FAILED","transactionDate":"2026-06-15T10:40:00"},
  {"id":"TX004","amount":-20000,"status":"SUCCESS","transactionDate":"2026-06-15T10:45:00"},
  {"id":"TX005","amount":30000,"status":"PENDING","transactionDate":"2026-06-15T10:50:00"},
  {"id":"TX006","amount":90000,"status":"SUCCESS","transactionDate":"2026-99-99T10:00:00"}
]
```

Ket qua dry-run:

- Dong 0: `TX001` hop le, amount > 0, status `SUCCESS`, ngay dung ISO => duoc them vao ket qua.
- Dong 1: `id` rong => log WARN va bo qua.
- Dong 2: `amount` la `"abc"`, khong parse duoc `BigDecimal` => log WARN va bo qua.
- Dong 3: `amount` am `-20000` => log WARN va bo qua.
- Dong 4: `status` la `PENDING`, khong nam trong `SUCCESS/FAILED` => log WARN va bo qua.
- Dong 5: `transactionDate` sai dinh dang ngay thang => log WARN va bo qua.

Ket qua cuoi cung chi co 1 transaction hop le: `TX001`.

## 3. Ma nguon Java 17

### TransactionDTO.java

```java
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

### TransactionParser.java

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Objects;
import java.util.Set;

public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final Set<String> VALID_STATUSES = Set.of("SUCCESS", "FAILED");
    private static final DateTimeFormatter DATE_TIME_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = Objects.requireNonNull(objectMapper, "objectMapper must not be null");
    }

    public List<TransactionDTO> parse(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Skipping transaction import because raw JSON is null or blank");
            return List.of();
        }

        JsonNode rootNode = readRootNode(rawJson);
        if (rootNode == null) {
            return List.of();
        }

        JsonNode transactionsNode = resolveTransactionsNode(rootNode);
        if (transactionsNode == null || !transactionsNode.isArray()) {
            log.warn("Skipping transaction import because JSON does not contain a transaction array");
            return List.of();
        }

        List<TransactionDTO> validTransactions = new ArrayList<>();

        for (int index = 0; index < transactionsNode.size(); index++) {
            JsonNode transactionNode = transactionsNode.get(index);
            parseTransaction(transactionNode, index).ifPresent(validTransactions::add);
        }

        return List.copyOf(validTransactions);
    }

    private JsonNode readRootNode(String rawJson) {
        try {
            return objectMapper.readTree(rawJson);
        } catch (JsonProcessingException exception) {
            log.error("Failed to parse transaction JSON because the payload is malformed");
            return null;
        }
    }

    private JsonNode resolveTransactionsNode(JsonNode rootNode) {
        if (rootNode.isArray()) {
            return rootNode;
        }

        JsonNode transactionsNode = rootNode.get("transactions");
        if (transactionsNode != null && transactionsNode.isArray()) {
            return transactionsNode;
        }

        return null;
    }

    private java.util.Optional<TransactionDTO> parseTransaction(JsonNode transactionNode, int index) {
        if (transactionNode == null || !transactionNode.isObject()) {
            log.warn("Skipping transaction at index {} because it is not a JSON object", index);
            return java.util.Optional.empty();
        }

        String id = readText(transactionNode, "id");
        if (id == null || id.isBlank()) {
            log.warn("Skipping transaction at index {} because id is blank", index);
            return java.util.Optional.empty();
        }

        BigDecimal amount = parseAmount(transactionNode.get("amount"), index);
        if (amount == null) {
            return java.util.Optional.empty();
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Skipping transaction at index {} because amount is not positive", index);
            return java.util.Optional.empty();
        }

        String status = readText(transactionNode, "status");
        if (status == null || status.isBlank()) {
            log.warn("Skipping transaction at index {} because status is blank", index);
            return java.util.Optional.empty();
        }

        String normalizedStatus = status.trim().toUpperCase(Locale.ROOT);
        if (!VALID_STATUSES.contains(normalizedStatus)) {
            log.warn("Skipping transaction at index {} because status is invalid", index);
            return java.util.Optional.empty();
        }

        String transactionDateText = readText(transactionNode, "transactionDate");
        LocalDateTime transactionDate = parseTransactionDate(transactionDateText, index);
        if (transactionDate == null) {
            return java.util.Optional.empty();
        }

        return java.util.Optional.of(new TransactionDTO(
                id.trim(),
                amount,
                normalizedStatus,
                transactionDate
        ));
    }

    private String readText(JsonNode node, String fieldName) {
        JsonNode fieldNode = node.get(fieldName);
        if (fieldNode == null || fieldNode.isNull()) {
            return null;
        }
        return fieldNode.asText();
    }

    private BigDecimal parseAmount(JsonNode amountNode, int index) {
        if (amountNode == null || amountNode.isNull()) {
            log.warn("Skipping transaction at index {} because amount is missing", index);
            return null;
        }

        try {
            if (amountNode.isNumber()) {
                return amountNode.decimalValue();
            }

            if (amountNode.isTextual()) {
                return new BigDecimal(amountNode.asText().trim());
            }

            log.warn("Skipping transaction at index {} because amount has unsupported JSON type", index);
            return null;
        } catch (NumberFormatException exception) {
            log.warn("Skipping transaction at index {} because amount is not numeric", index);
            return null;
        }
    }

    private LocalDateTime parseTransactionDate(String transactionDateText, int index) {
        if (transactionDateText == null || transactionDateText.isBlank()) {
            log.warn("Skipping transaction at index {} because transactionDate is blank", index);
            return null;
        }

        try {
            return LocalDateTime.parse(transactionDateText.trim(), DATE_TIME_FORMATTER);
        } catch (DateTimeParseException exception) {
            log.warn("Skipping transaction at index {} because transactionDate is invalid", index);
            return null;
        }
    }
}
```
~~~

## 4. Ket luan

Prompt tren giup AI sinh code co day du 4 cau phan ky thuat:

- **Input:** Raw JSON string co cac truong va du lieu loi bien.
- **Processing:** Jackson parse, validate tung record, log loi va bo qua dong sai.
- **Output:** `List<TransactionDTO>` voi record ro kieu du lieu.
- **Language:** Java 17, Spring Boot, Jackson ObjectMapper va SLF4J.

Yeu cau dry-run giup AI kiem tra logic truoc khi viet code, dac biet quan trong voi bai toan import du lieu legacy co nhieu ban ghi loi.
