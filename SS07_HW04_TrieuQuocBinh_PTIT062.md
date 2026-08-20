### 1. Prompt đã thiết kế:

```text
Bạn là một trợ lý AI chuyên nghiệp phụ trách hệ thống CRM. Nhiệm vụ của bạn là bóc tách thông tin từ đoạn văn bản phản hồi/khiếu nại tự do của khách hàng dưới đây thành một đối tượng dữ liệu có cấu trúc định dạng JSON.

Nội dung khiếu nại của khách hàng:
---
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. 
Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, 
nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
---

Yêu cầu bóc tách và quy tắc xử lý (chống ảo tưởng dữ liệu):
1. **orderCode**: Tìm và trích xuất mã đơn hàng có trong văn bản (ví dụ: "APP-9981"). Hãy loại bỏ ký tự `#` nếu có để chỉ lấy phần mã chữ và số chính xác. Nếu không tìm thấy mã đơn hàng nào, hãy trả về null.
2. **issueType**: Phải phân loại và ánh xạ sự cố vào một trong các giá trị enum cố định sau:
   - `LATE_DELIVERY`: Giao hàng chậm trễ, trễ hẹn so với cam kết.
   - `DAMAGED_GOODS`: Hàng hóa nhận được bị hư hỏng, bể vỡ, lỗi vật lý.
   - `WRONG_ITEM`: Giao sai sản phẩm, sai mẫu mã, thiếu hàng.
   - `REFUND_REQUEST`: Khách hàng trực tiếp yêu cầu hoàn tiền mà không thuộc về các lỗi cụ thể nêu trên.
   - `OTHER`: Các vấn đề khác không thuộc danh sách trên.
   *(Lưu ý: Đối với đoạn văn bản trên, lý do chính là giao hàng trễ hẹn, do đó giá trị phải là "LATE_DELIVERY").*
3. **delayHours**: Tính toán thời gian trễ thực tế và chuyển đổi hoàn toàn sang đơn vị GIỜ (kiểu số nguyên).
   - Hãy tìm cụm từ chỉ thời gian trễ hẹn (ví dụ: "Trễ hẹn tới tận 4 ngày").
   - Thực hiện phép nhân quy đổi: Lấy số ngày trễ nhân với 24 giờ để ra số giờ trễ thực tế (Ví dụ: 4 ngày trễ = 4 * 24 = 96 giờ).
   - Điền trực tiếp giá trị số nguyên này vào trường `delayHours`. Tuyệt đối không điền chuỗi như "4 ngày" hay điền số 4.
4. **customerDemand**: Trích xuất ngắn gọn yêu cầu cụ thể cuối cùng của khách hàng từ văn bản (ví dụ: "Yêu cầu kiểm tra ngay, hoàn tiền nếu lỗi vận chuyển").
5. **requiresUrgentEscalation**: Trả về giá trị Boolean (`true` hoặc `false`):
   - Trả về `true` nếu khách hàng có yêu cầu hoàn tiền ("hoàn tiền lại cho tôi") HOẶC thể hiện thái độ bức xúc, nóng vội nghiêm trọng (dùng nhiều dấu chấm cảm, yêu cầu xử lý khẩn cấp).
   - Trả về `false` nếu không có các yếu tố trên.

{format_instructions}
```

---

### 2. Cấu trúc JSON Schema / Format Instructions giả định:

Đây là định dạng hướng dẫn đầu ra (Format Instructions) do `BeanOutputConverter` tự động tạo ra dựa trên Java Record `ComplaintExtraction` để nối tiếp vào prompt thông qua biến `{format_instructions}`:

```text
Your response must be a JSON object with the following structure:
{
  "orderCode": String, // The extracted order code without '#' symbol, or null if not found.
  "issueType": String, // Must be one of: [LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER]
  "delayHours": Integer, // The calculated delay in hours (e.g. convert 4 days to 96 hours).
  "customerDemand": String, // The clean extraction of customer demands/requests.
  "requiresUrgentEscalation": Boolean // true if customer demands refund or is highly frustrated, otherwise false.
}

Do not include any HTML tags, Markdown code block wrapper (like ```json), or any introductory/concluding remarks. Return ONLY the raw JSON string.
```

*Hoặc cấu trúc JSON Schema chi tiết được gửi kèm:*

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ComplaintExtraction",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": ["string", "null"],
      "description": "Mã đơn hàng đã được loại bỏ ký tự '#'"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"]
    },
    "delayHours": {
      "type": "integer",
      "minimum": 0,
      "description": "Thời gian trễ quy đổi ra đơn vị giờ"
    },
    "customerDemand": {
      "type": "string",
      "description": "Yêu cầu của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Mức độ khẩn cấp (true nếu đòi hoàn tiền hoặc cực kỳ bức xúc)"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"],
  "additionalProperties": false
}
```

---

### 3. Kết quả JSON AI sinh ra khớp với yêu cầu:

```json
{
  "orderCode": "APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra ngay lập tức, hoàn tiền nếu lỗi do vận chuyển",
  "requiresUrgentEscalation": true
}
```