# Bài 1: Phân tích và lựa chọn prompt viết hàm Java

## Đáp án lựa chọn

Phương án tối ưu nhất là: B.

## Phân tích lý do chọn phương án B

Phương án B là prompt tốt nhất vì mô tả đầy đủ vai trò, đầu vào, đầu ra, ràng buộc xử lý, ngôn ngữ lập trình và quy trình kiểm chứng trước khi sinh mã. Khi yêu cầu AI viết code cho một bài toán có xử lý XML và dữ liệu biên, prompt càng rõ thì khả năng AI tạo ra mã đúng, an toàn và dễ kiểm thử càng cao.

Xét theo 4 cấu phần kỹ thuật:

1. Input:

Prompt B mô tả rõ đầu vào là một chuỗi XML đại diện cho danh sách giao dịch, trong đó mỗi giao dịch gồm các thẻ `id`, `amount`, `status`. Điều này giúp AI không phải tự suy đoán cấu trúc XML.

2. Processing:

Prompt B nêu rõ cách xử lý cần có: dùng thư viện XML tích hợp của Java, kiểm tra `amount > 0`, kiểm tra `id` không được null hoặc rỗng, ném `InvalidTransactionException` khi dữ liệu không hợp lệ, đồng thời xử lý lỗi phân tích cú pháp XML.

3. Output:

Prompt B xác định đầu ra là `List<TransactionDTO>`, trong đó `TransactionDTO` là Java record gồm `String id`, `double amount`, `String status`. Đây là yêu cầu cụ thể, giúp AI sinh code có kiểu dữ liệu nhất quán.

4. Language:

Prompt B chỉ rõ dùng Java 17. Vì Java 17 hỗ trợ `record`, AI có thể dùng cú pháp hiện đại, ngắn gọn và phù hợp với đề bài.

Về kỹ thuật Dry-run CoT, phương án B yêu cầu AI chưa viết code ngay mà phải phác thảo thuật toán bằng pseudocode, chạy thử bằng tay với ca lỗi thiếu thẻ đóng `</id>`, rồi mới sinh mã. Đây là điểm rất quan trọng vì giúp phát hiện trước cách xử lý lỗi XML bị sai định dạng, thay vì chỉ viết code theo cảm tính.

## Lý do loại trừ các phương án còn lại

### Phương án A

Phương án A quá ngắn và mơ hồ. Prompt chỉ nói "đọc chuỗi XML giao dịch" và "bắt các lỗi dữ liệu", nhưng không nói rõ:

- XML có cấu trúc như thế nào.
- `TransactionDTO` gồm những trường nào.
- Điều kiện dữ liệu hợp lệ là gì.
- Dùng Java phiên bản nào.
- Khi XML lỗi định dạng thì phải xử lý ra sao.
- Ngoại lệ nghiệp vụ cần ném là ngoại lệ nào.

Vì thiếu ràng buộc, AI có thể sinh ra code không đúng kiểu dữ liệu, bỏ sót kiểm tra biên hoặc dùng thư viện ngoài không phù hợp.

### Phương án C

Phương án C đi sai hướng so với yêu cầu. Đề bài yêu cầu đọc XML, kiểm duyệt dữ liệu và ánh xạ sang DTO, nhưng phương án C lại yêu cầu dùng Stream song song, Spring XML Reader, bỏ qua dòng lỗi và lưu thẳng vào database.

Các rủi ro chính:

- Dùng Spring XML Reader là phụ thuộc ngoài, trong khi đề bài yêu cầu Java 17 và thư viện XML tích hợp.
- Bỏ qua dòng lỗi trái với yêu cầu phải ném `InvalidTransactionException` khi giao dịch không hợp lệ.
- Lưu thẳng vào database làm mở rộng phạm vi bài toán, gây sai mục tiêu.
- Stream song song không phù hợp với phân tích XML dạng DOM/SAX trong bài toán nhỏ và có thể làm code phức tạp không cần thiết.

## Mã nguồn Java hoàn chỉnh

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionXmlParser {

    public List<TransactionDTO> parseTransactions(String xml) throws InvalidTransactionException {
        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML input must not be null or blank");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
            factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
            factory.setXIncludeAware(false);
            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xml)));
            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");
            List<TransactionDTO> transactions = new ArrayList<>();

            for (int index = 0; index < transactionNodes.getLength(); index++) {
                Node node = transactionNodes.item(index);
                if (node.getNodeType() != Node.ELEMENT_NODE) {
                    continue;
                }

                Element transactionElement = (Element) node;
                String id = getRequiredText(transactionElement, "id");
                String amountText = getRequiredText(transactionElement, "amount");
                String status = getRequiredText(transactionElement, "status");

                if (id.isBlank()) {
                    throw new InvalidTransactionException("Transaction id must not be blank");
                }

                double amount;
                try {
                    amount = Double.parseDouble(amountText);
                } catch (NumberFormatException exception) {
                    throw new InvalidTransactionException("Transaction amount must be a valid number", exception);
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException("Transaction amount must be greater than 0");
                }

                transactions.add(new TransactionDTO(id.trim(), amount, status.trim()));
            }

            return transactions;
        } catch (ParserConfigurationException | SAXException | IOException exception) {
            throw new InvalidTransactionException("Invalid XML format", exception);
        }
    }

    private String getRequiredText(Element parent, String tagName) throws InvalidTransactionException {
        NodeList nodes = parent.getElementsByTagName(tagName);
        if (nodes.getLength() == 0) {
            throw new InvalidTransactionException("Missing required tag: " + tagName);
        }

        String value = nodes.item(0).getTextContent();
        if (value == null) {
            throw new InvalidTransactionException("Tag value must not be null: " + tagName);
        }

        return value.trim();
    }
}

record TransactionDTO(String id, double amount, String status) {
}

class InvalidTransactionException extends Exception {
    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

## Minh chứng cuộc trò chuyện với AI

```text
Người dùng:
Hãy đóng vai trò là một Java Tech Lead. Nhiệm vụ của bạn là viết một hàm Java 17 để chuyển đổi chuỗi XML giao dịch thành danh sách đối tượng TransactionDTO.
Đầu vào là chuỗi XML gồm nhiều nút transaction, mỗi nút có id, amount, status.
Đầu ra là List<TransactionDTO>.
TransactionDTO là Java record gồm String id, double amount, String status.
Hãy dùng thư viện XML tích hợp của Java, kiểm tra amount phải lớn hơn 0, id không được null hoặc rỗng.
Nếu dữ liệu không hợp lệ hoặc XML sai định dạng, hãy ném InvalidTransactionException.
Trước khi viết code, hãy nêu pseudocode và dry-run với XML bị thiếu thẻ đóng id.

AI:
Pseudocode:
1. Kiểm tra chuỗi XML không null và không rỗng.
2. Tạo DocumentBuilderFactory và bật cấu hình an toàn để hạn chế XML external entity.
3. Parse chuỗi XML thành Document.
4. Lấy danh sách node transaction.
5. Với từng transaction, đọc id, amount, status.
6. Nếu id rỗng hoặc amount không phải số hoặc amount <= 0 thì ném InvalidTransactionException.
7. Nếu XML sai định dạng, ví dụ thiếu thẻ đóng id, parser sẽ ném SAXException và được bọc lại thành InvalidTransactionException.
8. Trả về List<TransactionDTO>.

Dry-run:
Với XML có đoạn <id>TX01<amount>100</amount>, trình phân tích XML phát hiện thẻ id chưa được đóng hợp lệ. DocumentBuilder.parse không tạo được Document và ném SAXException. Khối catch bắt SAXException và ném InvalidTransactionException với thông điệp Invalid XML format. Vì vậy lỗi XML không bị bỏ qua âm thầm.

Sau đó AI sinh mã nguồn Java hoàn chỉnh như phần mã nguồn trong bài làm.
```
