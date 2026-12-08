# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), có web search và trình duyệt tích hợp.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề | Tóm tắt đề, rubric, script kiểm và 6 ngành | Chọn ngành Giáo dục / AI tutor | Không cần sửa |
| Tìm case | Tìm qua web search và AI Incident Database, gợi ý 6 sự cố trong ngành: Ofqual 2020, IB 2020, Leaving Cert Ireland 2020, Proctorio, Turnitin/Vanderbilt 2023, Nevada/Infinite Campus 2024 | Kiểm tra và chốt case | Chỉ giữ case có nguồn gốc mở được và có con số. Nevada: trang Urban Institute và Education Week bị chặn (lỗi 403), bài New York Times có paywall, nên không dùng số từ ba nguồn này; thay bằng bài của New America và trang AIID |
| Kiểm nguồn | Mở từng đường dẫn trong trình duyệt, đọc đoạn văn chứa từng con số, so với số định ghi | tự mở lại từng link và kiểm tra đã khớp hay chưa | AIID mô tả Ofqual hạ điểm "disproportionately for state schools" nhưng nguồn của Ofqual không có câu này, nên chuyển sang "Chưa có bằng chứng". Nghiên cứu Stanford không nói Turnitin nằm trong 7 máy dò được thử, nên ghi rõ là căn cứ cho máy dò AI nói chung. Hai nguồn về Nevada lệch số (288.000 và hơn 270.000), nên ghi cả hai |
| Viết Snapshot, Brief Case, Harm Map | Viết bản nháp cả 3 case và Snapshot theo khung của repo | đọc lại, sửa phần nhận định bằng lời | Bỏ các câu nguồn không nói: GCSE công bố sau ngày Ofqual đổi hướng; Turnitin bật tính năng cho "mọi" khách hàng (nguồn chỉ nói "customers"); Turnitin "muốn" ẩn điểm (nguồn chỉ nói từng cân nhắc). Không nhân 38,5 triệu bài với 1% vì nguồn không cho số bài do người viết |
| Bảng của bàn | Đọc repo của Linh và Tân trên GitHub. Lấy nguyên dòng HR Linh đã viết; viết dòng Y tế từ Snapshot và case 1 của Tân; viết nháp phần B từ 6 case của cả bàn | <!-- Huy điền: gửi bàn xem lại, bàn chốt --> | Đếm harm lens và layer từ trường 4 và 6 của từng case, không đếm theo cảm giác. Mỗi kết luận ở phần B đều dẫn tên case cụ thể kèm người và ngành. Tân mới làm xong 1 case nên dòng Y tế chỉ dựa trên 1 case. Số bàn chưa có ai ghi |
