# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

---

# 1. Đáp án lựa chọn

## Chọn: B

---

# 2. Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì mô tả đầy đủ các thành phần kỹ thuật cần thiết để AI hiểu chính xác yêu cầu và sinh code đúng ngay từ đầu.

Prompt B áp dụng tốt cấu trúc:

```
Input - Processing - Output - Language
```

kết hợp với kỹ thuật:

```
Dry-run CoT
```

---

# Phân tích từng thành phần

## 1. Input (Đầu vào)

Prompt B mô tả rõ:

- Dữ liệu đầu vào là chuỗi XML.
- XML chứa danh sách giao dịch.
- Các node gồm:

```xml
<id>
<amount>
<status>
```

Điều này giúp AI hiểu chính xác dữ liệu cần xử lý.

---

## 2. Processing (Quy trình xử lý)

Prompt yêu cầu rõ:

- Sử dụng XML Parser.
- Parse dữ liệu.
- Mapping sang TransactionDTO.
- Kiểm tra dữ liệu biên.

Bao gồm:

```text
amount > 0
id không được null hoặc rỗng
```

Nếu sai:

```
InvalidTransactionException
```

được ném ra.

---

## 3. Output (Kết quả)

Prompt chỉ rõ:

Kết quả trả về:

```java
List<TransactionDTO>
```

Ngoài ra TransactionDTO được yêu cầu:

```java
record
```

giúp code rõ ràng theo Java 17.

---

## 4. Language (Ngôn ngữ)

Prompt chỉ rõ:

```
Java 17
```

và yêu cầu:

- DOM Parser hoặc SAX Parser.
- Xử lý XML Exception.

Giúp tránh việc AI dùng sai thư viện.

---

# Vai trò của Dry-run CoT

Dry-run yêu cầu AI:

1. Viết pseudocode.
2. Mô phỏng lỗi XML.
3. Sau đó mới sinh code.

Điều này giúp:

- Phát hiện lỗi logic trước khi code.
- Kiểm tra cách xử lý XML lỗi.
- Giảm nguy cơ AI sinh code thiếu validation.

---

# 3. Loại trừ các phương án còn lại

---

# Phương án A

Nội dung:

```text
Viết hộ tôi một hàm Java đọc XML...
```

## Nhược điểm:

Thiếu nhiều thông tin:

- Không nói Java version.
- Không nói thư viện XML.
- Không mô tả cấu trúc XML.
- Không nói DTO.
- Không nói exception cụ thể.


Hậu quả:

AI có thể:

- Tự chọn thư viện ngoài.
- Bỏ qua validation.
- Không xử lý XML lỗi.

---

# Phương án C

Nội dung:

```text
Dùng Stream API song song
```

## Nhược điểm:

Không phù hợp nghiệp vụ.

XML parsing là quá trình phụ thuộc thứ tự.

Ngoài ra:

- Spring XML Reader không được xác định.
- Bỏ qua dữ liệu lỗi là nguy hiểm.
- Ghi trực tiếp database làm sai phạm phạm vi yêu cầu.

Có thể gây:

- Mất dữ liệu.
- Khó debug.
- Sai transaction.


---

# 4. Mã nguồn Java hoàn chỉnh do AI sinh ra

## TransactionDTO.java

```java
public record TransactionDTO(
        String id,
        double amount,
        String status
) {
}
```

---

# InvalidTransactionException.java

```java
public class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message){
        super(message);
    }
}
```

---

# TransactionParser.java

```java
import org.w3c.dom.*;
import javax.xml.parsers.*;
import java.io.*;
import java.util.*;

public class TransactionParser {
    public List<TransactionDTO> parseTransactions(String xml){
        List<TransactionDTO> result = new ArrayList<>();
        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            DocumentBuilder builder = factory.newDocumentBuilder();
            InputStream input = new ByteArrayInputStream(xml.getBytes());
            Document document = builder.parse(input);
            NodeList nodes = document.getElementsByTagName("transaction");
            for(int i = 0; i < nodes.getLength(); i++){
                Element element = (Element) nodes.item(i);
                String id = element.getElementsByTagName("id").item(0).getTextContent();
                double amount = Double.parseDouble(element.getElementsByTagName("amount").item(0).getTextContent());
                String status = element.getElementsByTagName("status").item(0).getTextContent();
                validate(id, amount);
                result.add(new TransactionDTO(id, amount, status));
            }
            return result;
        }catch(Exception e){
            throw new InvalidTransactionException("XML không hợp lệ");
        }
    }

    private void validate(String id, double amount){
        if(id == null || id.isBlank()){
            throw new InvalidTransactionException("Transaction id không hợp lệ");
        }
        if(amount <= 0){
            throw new InvalidTransactionException("Amount phải lớn hơn 0");
        }
    }
}
```

---

# 5. Kết luận

Prompt B tối ưu vì:

- Có đầy đủ Input.
- Có quy trình Processing.
- Có Output rõ ràng.
- Có Language cụ thể.
- Có Dry-run CoT kiểm tra trước khi sinh code.

Nhờ vậy AI có khả năng tạo ra code:

- Đúng nghiệp vụ.
- Có validation.
- Xử lý lỗi XML.
- Phù hợp Java 17.
```