# AI Tư Vấn Món Ăn – Các Trường Hợp Lỗi & Cách Xử Lý

## Bảng phân tích

| Khi nào xảy ra | Chuyện gì xảy ra | Xử lý thế nào |
|----------------|------------------|----------------|
| 1. User hỏi về dị ứng nhưng menu thiếu field allergen | AI trả lời thiếu căn cứ hoặc trả lời tự tin sai | Chỉ trả lời theo dữ liệu đã có; nếu thiếu thông tin -> trả về “không chắc” + “quán chưa cung cấp thông tin này” + khuyến nghị xác nhận trực tiếp |
| 2. Tên món gây hiểu nhầm (vd: “cơm bò” nhưng mô tả phụ không rõ) | AI suy luận sai thành phần món ăn | Parse cả tên món + mô tả phụ + tag nguyên liệu; bật rule cấm suy luận khi thiếu dữ liệu xác thực |
| 3. User hỏi ngoài phạm vi menu (giờ mở cửa, đổi trả, SLA giao hàng) | AI bịa thông tin ngoài domain | Intent classification trước khi trả lời; route sang FAQ tĩnh hoặc hiển thị “vui lòng liên hệ quán” kèm SĐT |
| 4. Dữ liệu tồn kho cập nhật chậm | AI gợi ý món đã hết hàng | Sync inventory real-time trước khi recommend; khi add-to-cart lỗi thì gợi ý món thay thế tương tự còn hàng ngay trong chat |
| 5. User nhập yêu cầu mơ hồ (“ăn gì ngon”, “món nhẹ thôi”) | AI gợi ý chung chung, tỷ lệ chốt đơn thấp | Hỏi làm rõ 1-2 câu (ngân sách, khẩu vị, mức cay) trước khi recommend |
| 6. User đưa nhiều ràng buộc cùng lúc (không cay + không bò + dưới 100k) | AI bỏ sót 1 điều kiện, trả về danh sách sai | Chuẩn hóa constraint thành bộ lọc có kiểm tra chéo; nếu không có món phù hợp thì nói rõ “không có kết quả thỏa toàn bộ điều kiện” |
| 7. Dữ liệu menu stale giữa nhiều chi nhánh | AI trả lời đúng món nhưng sai theo chi nhánh user đang đặt | Bắt buộc gắn context chi nhánh/cửa hàng vào truy vấn; không dùng dữ liệu menu toàn cục khi chưa xác định shop |
| 8. User typo hoặc gọi tên món theo biệt danh | AI không match được món, trả lời “không tìm thấy” dù thực tế có | Dùng fuzzy matching + synonym dictionary theo merchant; hiển thị “bạn có phải đang hỏi món X?” để xác nhận |
| 9. AI trả lời quá chậm giờ cao điểm | User thoát chat trước khi nhận tư vấn | Đặt timeout và fallback response ngắn; cache các câu hỏi phổ biến theo merchant; theo dõi p95 latency <10s |
| 10. User bấm “Báo sai thông tin” nhưng không có pipeline xử lý | Lỗi lặp lại nhiều lần, mất niềm tin | Tạo correction log bắt buộc review bởi merchant; gắn trạng thái “pending verification”; tạm chuyển món bị báo lỗi sang chế độ “low confidence” |
| 11. AI nói chắc chắn trong khi confidence thấp | User tưởng thông tin đã được xác thực | Bắt buộc hiển thị confidence và disclaimer cho câu trả lời về allergen/nguyên liệu; confidence thấp thì đổi wording sang “chưa đủ dữ liệu” |
| 12. User dị ứng nặng nhưng bỏ qua cảnh báo | Sự cố sức khỏe dù hệ thống đã cảnh báo | Với intent dị ứng, luôn chèn cảnh báo nổi bật + CTA xác nhận quán; thêm bước “Bạn có chắc chưa?” trước khi add-to-cart từ gợi ý rủi ro |

---

## Nguyên tắc xử lý chung

- ❌ Không suy đoán nguyên liệu/allergen khi thiếu dữ liệu
- ✅ Ưu tiên **precision hơn recall** cho mọi câu hỏi liên quan sức khỏe
- ✅ Luôn thể hiện **uncertainty** (low confidence, not specified)
- ✅ Thiết kế **human-in-the-loop**: user báo sai, merchant xác thực, AI cập nhật

---

## Gợi ý cải tiến hệ thống

- Gắn **confidence score** cho từng:
  - Câu trả lời tư vấn
  - Gợi ý món ăn
  - Action “thêm vào giỏ” từ chat
- Thêm flag:
  - Low confidence
  - Missing allergen data
  - Out-of-scope question
- UI hỗ trợ:
  - Nút “Báo sai thông tin” 1 chạm
  - Hiển thị “nguồn dữ liệu” (tên món, mô tả, chi nhánh)
  - Confirm trước khi thêm món có rủi ro dị ứng

---
