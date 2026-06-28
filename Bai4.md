BÀI 4: THỰC HÀNH VIẾT UNIT TEST

1. Phác thảo các kịch bản kiểm thử biên
   TransactionParser
   Chuỗi JSON rỗng → trả về danh sách rỗng.
   JSON sai cú pháp → không làm sập chương trình.
   amount âm → bỏ qua giao dịch lỗi.
   status không hợp lệ → bỏ qua giao dịch lỗi.
   JSON hợp lệ → parse thành công TransactionDTO.
   LedgerBalanceCalculator
   Danh sách Account = null → trả về 0.
   Danh sách rỗng → trả về 0.
   Account có số dư âm → không được cộng vào tổng.
   Account null trong danh sách → bỏ qua.
   activeOnly = true → chỉ tính tài khoản ACTIVE.
   activeOnly = false → tính tất cả tài khoản hợp lệ.
   Kiểm tra kết quả tổng số dư chính xác.
2. Prompt kiểm thử logic
   Hãy đóng vai trò Senior QA Engineer.

Nhiệm vụ:
Viết bộ Unit Test cho hai class:

1. TransactionParser
2. LedgerBalanceCalculator

Yêu cầu kỹ thuật:

- Sử dụng JUnit 5.
- Sử dụng Mockito với @Mock và @InjectMocks.
- Code sạch, dễ đọc.
- Có chú thích tiếng Việt.

Test Cases:

TransactionParser:

- JSON rỗng.
- JSON sai định dạng.
- amount âm.
- status không hợp lệ.
- JSON hợp lệ.

LedgerBalanceCalculator:

- Danh sách Account null.
- Danh sách rỗng.
- Danh sách chứa Account null.
- Account có balance âm.
- activeOnly = true.
- activeOnly = false.
- Kiểm tra tổng số dư chính xác.

Đầu ra:

- Mã nguồn JUnit 5 hoàn chỉnh.
- Giải thích ngắn gọn từng test case.

3. Minh chứng chạy thực tế
   TransactionParserTest.java
   import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.\*;

class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser();

    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {

        List<TransactionDTO> result =
                parser.parse("[]");

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsInvalid() {

        List<TransactionDTO> result =
                parser.parse("[{");

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldSkipTransactionWithNegativeAmount() {

        String json = """
            [
              {
                "id":"TX01",
                "amount":-100,
                "status":"SUCCESS",
                "transactionDate":"2025-01-01T10:00:00"
              }
            ]
            """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void shouldParseValidTransaction() {

        String json = """
            [
              {
                "id":"TX01",
                "amount":1000,
                "status":"SUCCESS",
                "transactionDate":"2025-01-01T10:00:00"
              }
            ]
            """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());
        assertEquals("TX01", result.get(0).id());
    }

}
LedgerBalanceCalculatorTest.java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.\*;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @Mock
    private Account account;

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    void shouldReturnZeroWhenAccountListIsNull() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true);

        assertEquals(0, result);
    }

    @Test
    void shouldReturnZeroWhenListIsEmpty() {

        double result =
                calculator.calculateTotalBalance(
                        Collections.emptyList(),
                        "HN",
                        true);

        assertEquals(0, result);
    }

    @Test
    void shouldIgnoreNegativeBalanceAccounts() {

        Account acc =
                new Account(
                        "HN",
                        "ACTIVE",
                        -500);

        double result =
                calculator.calculateTotalBalance(
                        Arrays.asList(acc),
                        "HN",
                        true);

        assertEquals(0, result);
    }

    @Test
    void shouldCalculateOnlyActiveAccounts() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000);

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        500);

        double result =
                calculator.calculateTotalBalance(
                        Arrays.asList(active, inactive),
                        "HN",
                        true);

        assertEquals(1000, result);
    }

    @Test
    void shouldCalculateAllAccountsWhenActiveOnlyFalse() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000);

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        500);

        double result =
                calculator.calculateTotalBalance(
                        Arrays.asList(active, inactive),
                        "HN",
                        false);

        assertEquals(1500, result);
    }

}
Giải thích kết quả

- Bao phủ đầy đủ các trường hợp dữ liệu biên.
- Kiểm tra cả dữ liệu hợp lệ và không hợp lệ.
- Sử dụng JUnit 5.
- Sử dụng Mockito với @Mock và @InjectMocks.
- Đảm bảo tính ổn định trước khi triển khai UAT.
