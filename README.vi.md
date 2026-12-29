# Giải pháp AI cho Home Assistant

[![Home Assistant App](https://img.shields.io/badge/Home%20Assistant-App-blue?style=for-the-badge&logo=home-assistant)](https://github.com/luuquangvu/ha-addons)

**[🇺🇸 English](README.md) | 🇻🇳 Tiếng Việt**

Tích hợp các công nghệ trí tuệ nhân tạo tiên tiến vào hệ sinh thái Home Assistant của bạn. Kho lưu trữ này cung cấp các App chuyên biệt giúp mang đến AI tạo sinh (Generative AI), xử lý giọng nói cục bộ (STT & TTS), tự động hóa thông minh và các tích hợp nâng cao cho ngôi nhà thông minh.

## Nội dung Kho lưu trữ

- **Google Gemini cho Home Assistant (Gemini FastAPI)**
  - Tích hợp **Google Gemini** vào nhà thông minh hoàn toàn miễn phí. Đây là một cổng API tương thích với OpenAI và Gemini-native v1 sử dụng session cookie trình duyệt, giúp loại bỏ nhu cầu sử dụng Google Cloud API key. Ứng dụng hỗ trợ ghi nhớ lịch sử hội thoại, xử lý đa phương thức, cung cấp câu trả lời thời gian thực với Google Search và hỗ trợ nhiều tài khoản Gemini để cân bằng tải ngay trong Home Assistant Assist.
  - **📖 Hướng dẫn Chi tiết:** [Xem hướng dẫn đầy đủ tại đây →](gemini-fastapi/README.vi.md)

- **Giọng nói tiếng Việt cho Home Assistant (Wyoming Vietnamese)**
  - Mang giọng nói tiếng Việt đến Assist mà vẫn chạy hoàn toàn trên thiết bị của bạn. App cung cấp cả nhận diện giọng nói và tổng hợp giọng nói qua một cổng Wyoming Protocol duy nhất, với 3 engine STT (Zipformer, Gipformer và TinyASR), 28 giọng đọc tiếng Việt qua 2 engine TTS thế hệ mới (NghiTTS & ZeroTTS), không cần tài khoản đám mây và không cần API key.
  - **📖 Hướng dẫn Chi tiết:** [Xem hướng dẫn đầy đủ tại đây →](wyoming-vietnamese/README.vi.md)

## Hướng dẫn Cài đặt

> [!WARNING]
> **Với Gemini FastAPI: hãy dùng Firefox để lấy cookie.** Các phiên bản gần đây của trình duyệt dựa trên Chromium (Chrome, Edge, Brave, ...) sử dụng "Device Bound Session Credentials", giúp tăng cường bảo mật nhưng khiến cookie chỉ có hiệu lực trong vài giờ và không thể gia hạn. Hãy lấy header `Cookie` bằng Firefox để có phiên đăng nhập ổn định và dùng lâu hơn.

Bạn có thể thêm kho lưu trữ này vào Home Assistant bằng một trong các phương pháp sau:

### 1. Phương pháp Tự động (Khuyến nghị)

Nhấp vào nút bên dưới để tự động thêm kho lưu trữ vào Assistant của bạn:

[![Mở Home Assistant của bạn và hiển thị hộp thoại thêm kho App Store với URL kho lưu trữ cụ thể được điền sẵn.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fluuquangvu%2Fha-addons)

### 2. Phương pháp Thủ công

1. Trong Home Assistant, đi tới **Cấu hình > Apps > App Store**.
2. Nhấp vào **menu ba chấm** (⋮) ở góc trên bên phải và chọn **Repositories** (Kho lưu trữ).
3. Thêm URL kho lưu trữ: `https://github.com/luuquangvu/ha-addons`
4. Nhấp vào **Add** (Thêm) và chọn **Close** (Đóng).
5. Các App hiện có sẽ xuất hiện trong cửa hàng để bạn có thể cài đặt.

> [!TIP]
> Cách cấu hình và hành vi ở lần khởi động đầu tiên phụ thuộc vào từng App (ví dụ: **Gemini FastAPI** được cấu hình trong tab **Cấu hình** của App, trong khi **Wyoming Vietnamese** sẽ tải về các mô hình nhận diện và giọng đọc). Vui lòng tham khảo tài liệu chi tiết của từng App để biết hướng dẫn cụ thể.

## Bảo trì và Cập nhật

- **Cập nhật**: Home Assistant sẽ tự động kiểm tra định kỳ các bản cập nhật mới. Bạn cũng có thể nhấn nút **Reload** trong App Store để làm mới danh sách thủ công.
- **Gỡ bỏ**: Để xóa kho lưu trữ, hãy mở lại hộp thoại **Repositories**, chọn `luuquangvu/ha-addons` và nhấn **Remove**. Các App đã cài đặt sẽ không bị mất cho đến khi bạn gỡ cài đặt chúng thủ công.

---

## Hỗ trợ & Lời cảm ơn

- **Hỗ trợ**: Báo lỗi hoặc đóng góp ý kiến qua [GitHub Issues](https://github.com/luuquangvu/ha-addons/issues).
- **Lời cảm ơn**:
  - **Gemini FastAPI**: Dựa trên [luuquangvu/Gemini-FastAPI](https://github.com/luuquangvu/Gemini-FastAPI) (bản fork của [Nativu5/Gemini-FastAPI](https://github.com/Nativu5/Gemini-FastAPI)) và sử dụng [HanaokaYuzu/Gemini-API](https://github.com/HanaokaYuzu/Gemini-API) cùng bản fork [luuquangvu/Gemini-API](https://github.com/luuquangvu/Gemini-API).
  - **Wyoming Vietnamese**: Sử dụng mô hình và thư viện từ [nghimestudio/nghitts](https://github.com/nghimestudio/nghitts), [zeroweight-ai/ZeroTTS](https://github.com/zeroweight-ai/ZeroTTS), [hynt](https://huggingface.co/hynt), [g-group-ai-lab](https://huggingface.co/g-group-ai-lab), [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) và [Wyoming Protocol](https://github.com/OHF-Voice/wyoming).

## Giấy phép

Phát hành dưới Giấy phép MIT. Xem tệp [LICENSE](LICENSE) để biết thêm chi tiết.
