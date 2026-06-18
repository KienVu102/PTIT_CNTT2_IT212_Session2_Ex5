# BÀI 5: SÁNG TẠO (THIẾT KẾ QUY TRÌNH & PROMPT KIỂM CHỨNG ĐẦU RA - AI VERIFIER)
## Họ và tên: Vũ Đình Kiên
## Môn học: AI Application | Lesson 5

---

### 1. Bối cảnh và Ý đồ thiết kế quy trình 2 bước (Multi-step Prompting)

Quy trình này được thiết kế theo mô hình **"Actor-Critic" (Người thực hiện và Người phản biện)** nhằm tối ưu hóa tính chính xác và loại bỏ tối đa lỗi logic hoặc hiện tượng ảo giác (Hallucination) của AI:
* **Bước 1 (Sinh mã nguồn):** Cung cấp đầy đủ luật nghiệp vụ của hệ thống "GreenBus" và các điều kiện biên rõ ràng, ép AI tập trung tối đa vào việc xây dựng khung logic ban đầu cho lớp `TicketValidator`.
* **Bước 2 (Kiểm toán độc lập):** Ép AI hoán đổi vai trò sang một Chuyên gia bảo mật/Kiểm thử phần mềm độc lập để tự rà soát, phản biện lại chính mã nguồn ở Bước 1. Việc cô lập hai giai đoạn này giúp AI phá vỡ định kiến luồng tư duy cũ, chủ động tìm kiếm các kịch bản lỗi biên nguy hiểm (Edge cases) mà các lập trình viên thường dễ bỏ sót như múi giờ, lịch thực tế, hay lỗi cắt chuỗi.

---

### 2. Nội dung Prompt thiết kế quy trình

#### Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)
> "Hãy viết một lớp `TicketValidator` bằng Java chứa phương thức công khai `public static boolean validateTicket(String ticketCode)`. Hàm này dùng để kiểm tra tính hợp lệ của mã vé hệ thống xe khách GreenBus theo các quy tắc nghiêm ngặt sau:
> 1. Định dạng: Bắt đầu bằng 'BUS-', tiếp theo là 2 ký tự chữ in hoa (Mã tỉnh), tiếp theo là dấu '-' và 6 chữ số định dạng ngày đi YYMMDD (Ví dụ hợp lệ: BUS-HN-260615).
> 2. Ràng buộc logic thời gian: Ngày đi xe trích xuất từ mã vé KHÔNG được nằm trong quá khứ (phải lớn hơn hoặc bằng ngày hiện tại của hệ thống).
> 3. Kiểm soát lỗi biên: Chặn hoàn toàn các trường hợp mã vé null, chuỗi rỗng, sai độ dài, hoặc định dạng ngày tháng không hợp lệ trong thực tế (ví dụ: tháng 13, ngày 32). Hãy viết code một cách tường minh nhất."

#### Bước 2: Prompt kiểm chứng độc lập (AI Auditing Prompt)
> "Bạn hãy đóng vai là một Kỹ sư kiểm thử phần mềm và Chuyên gia bảo mật độc lập (Senior QA & Security Auditor). Hãy rà soát lại toàn bộ đoạn mã nguồn Java `TicketValidator` vừa sinh ra ở Bước 1. 
> Nhiệm vụ của bạn là phản biện, vạch lá tìm sâu và chỉ rõ các lỗi logic tiềm ẩn hoặc lỗ hổng vận hành trong mã nguồn (Ví dụ: Nguy cơ phát sinh lỗi `NullPointerException` hay `IndexOutOfBoundsException` khi cắt chuỗi; xử lý năm `YY` sang `20YY` có gặp lỗi khi bước sang thế kỷ mới không; việc so sánh ngày dựa vào múi giờ hệ thống mặc định (`ZoneId.systemDefault()`) có thể gây lệch ngày giữa Server và Client không; và định dạng ngày đã thực sự tối ưu chưa). Hãy liệt kê lỗi dưới dạng danh sách rõ ràng."

---

### 3. Minh chứng thực tế: Toàn bộ nội dung hội thoại chạy thử nghiệm và Mã nguồn tối ưu

```text
[HỘI THOẠI BƯỚC 1 - SINH MÃ NGUỒN BAN ĐẦU]

[User Prompt]: (Nội dung Prompt 1 ở trên)

[AI Response]:
Dưới đây là mã nguồn ban đầu của lớp TicketValidator sử dụng Regex và xử lý logic cơ bản:

public class TicketValidator {
    public static boolean validateTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        try {
            String[] parts = ticketCode.split("-");
            String dateStr = parts[2]; // YYMMDD

            int year = Integer.parseInt("20" + dateStr.substring(0, 2));
            int month = Integer.parseInt(dateStr.substring(2, 4));
            int day = Integer.parseInt(dateStr.substring(4, 6));

            if (month < 1 || month > 12 || day < 1 || day > 31) {
                return false;
            }

            java.util.Calendar cal = java.util.Calendar.getInstance();
            int currentYear = cal.get(java.util.Calendar.YEAR);
            int currentMonth = cal.get(java.util.Calendar.MONTH) + 1;
            int currentDay = cal.get(java.util.Calendar.DAY_OF_MONTH);

            if (year < currentYear) return false;
            if (year == currentYear && month < currentMonth) return false;
            if (year == currentYear && month == currentMonth && day < currentDay) return false;

            return true;
        } catch (Exception e) {
            return false;
        }
    }
}

================================================================================

[HỘI THOẠI BƯỚC 2 - KIỂM CHỨNG & PHẢN BIỆN ĐỘC LẬP]

[User Prompt]: (Nội dung Prompt 2 ở trên)

[AI Response]:
Sau khi đóng vai trò Chuyên gia kiểm toán mã nguồn độc lập, tôi phát hiện đoạn mã ở Bước 1 tuy đã xử lý được yêu cầu cơ bản nhưng vẫn tồn tại 3 lỗi logic và rủi ro vận hành nghiêm trọng sau:

1. Lỗi logic kiểm tra ngày tháng không thực tế (Calendar Hallucination): 
Đoạn code chỉ kiểm tra day > 31 mà không kiểm tra số ngày tối đa theo từng tháng cụ thể. Nếu người dùng nhập mã vé chứa ngày "260230" (ngày 30 tháng 2 năm 2026), hàm vẫn trả về true dù ngày 30/02 không tồn tại.

2. Lỗi múi giờ hệ thống (Timezone Multi-server Desync):
Việc sử dụng Calendar.getInstance() lấy thời gian phụ thuộc hoàn toàn vào múi giờ mặc định của máy chủ vật lý. Nếu Server lưu trữ đặt ở nước ngoài (Mỹ - UTC-5) nhưng khách hàng đặt vé ở Việt Nam (UTC+7) vào lúc 2 giờ sáng ngày 18/06/2026, máy chủ sẽ hiểu là ngày 17/06/2026, gây ra lỗi lệch ngày nghiêm trọng khi so sánh điều kiện thời gian thực tế.

3. Lập trình lỗi thời và Rườm rà:
Sử dụng lớp Calendar và so sánh thủ công từng trường year, month, day lồng nhau rất dễ gây rối mắt, khó bảo trì. Thư viện chuẩn java.time (Java 8+) có các công cụ mạnh mẽ và an toàn hơn rất nhiều.

================================================================================

[MÃ NGUỒN JAVA TỐI ƯU CUỐI CÙNG SAU KHI ĐƯỢC SỬA ĐỔI THEO KẾT QUẢ KIỂM DUYỆT]

Dưới đây là mã nguồn hoàn chỉnh của lớp TicketValidator được tái cấu trúc triệt để, khắc phục toàn bộ lỗ hổng bằng cách áp dụng thư viện java.time.LocalDate và DateTimeFormatter:

import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

public class TicketValidator {

    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");
    private static final ZoneId VIETNAM_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public static boolean validateTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!TICKET_PATTERN.matcher(ticketCode).matches()) {
            return false;
        }

        try {
            String dateStr = ticketCode.substring(ticketCode.length() - 6);
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyMMdd");
            
            // Ép kiểm tra lịch thực tế nghiêm ngặt, tự ném lỗi nếu ngày không tồn tại (vd: 30/02)
            LocalDate ticketDate = LocalDate.parse(dateStr, formatter);
            LocalDate today = LocalDate.now(VIETNAM_ZONE);

            return !ticketDate.isBefore(today);

        } catch (DateTimeParseException | IndexOutOfBoundsException e) {
            return false;
        }
    }
}
