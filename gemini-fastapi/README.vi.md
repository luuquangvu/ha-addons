# Google Gemini cho Home Assistant

[![Home Assistant App](https://img.shields.io/badge/Home%20Assistant-Add--on-blue?style=for-the-badge&logo=home-assistant)](https://github.com/luuquangvu/ha-addons)

**[🇺🇸 English](README.md) | 🇻🇳 Tiếng Việt**

Tích hợp trực tiếp trí tuệ nhân tạo Gemini của Google vào hệ sinh thái Home Assistant. App này cung cấp cổng API tương thích với OpenAI và Gemini-native v1, cho phép Home Assistant Assist, các bot hội thoại và kịch bản tự động hóa tận dụng sức mạnh của AI tạo sinh (Generative AI) tiên tiến mà không cần đăng ký Google Cloud API key.

> [!NOTE]
> App này sử dụng một bản fork chuyên biệt của [Gemini-FastAPI](https://github.com/luuquangvu/Gemini-FastAPI) được tối ưu hóa để tích hợp mượt mà và cập nhật nhanh chóng cho Home Assistant.

---

## Tính năng Kỹ thuật

- **API Tương thích OpenAI và Gemini-Native**: Tích hợp dễ dàng với mọi thành phần Home Assistant hoặc ứng dụng bên thứ ba hỗ trợ tiêu chuẩn API OpenAI, đồng thời cung cấp các endpoint Gemini v1 ổn định mà Google Gen AI SDK sử dụng.
- **Tự động khám phá Mô hình**: Mô hình được khám phá từ từng tài khoản Gemini khi khởi động và tên do Google quyết định. Gọi `GET /v1/models` để xem các mô hình tài khoản của bạn có thể phục vụ; tránh hardcode tên mô hình vì chúng thay đổi khi Google ra mắt mô hình mới.
- **Xác thực qua Cookie**: Truy cập Gemini thông qua session cookie trình duyệt, loại bỏ các bước cấu hình phức tạp trên Google Cloud Project.
- **Ngữ cảnh Hội thoại**: Hỗ trợ hội thoại đa lượt với khả năng ghi nhớ, giúp việc điều khiển nhà thông minh trở nên tự nhiên hơn.
- **Tìm kiếm Google (Grounding)**: Tận dụng thông tin thời gian thực từ web để cung cấp câu trả lời chính xác.
- **Xử lý Đa phương thức**: Hỗ trợ trực tiếp việc xử lý văn bản, hình ảnh, âm thanh và tệp tin đính kèm trong các kịch bản tự động hóa; hình ảnh, video và âm thanh được tạo sẽ được lưu và trả về dưới dạng liên kết.
- **Hỗ trợ nhiều tài khoản**: Thêm nhiều tài khoản Gemini để phân tán yêu cầu và giảm giới hạn tần suất.
- **Tối ưu cho Home Assistant**: Thiết kế để vận hành nội bộ với cấu hình đơn giản ngay trong tab **Cấu hình** của App.

---

## Lưu ý về Bảo mật và Quyền riêng tư

- **Phương thức Xác thực**: App này sử dụng cookie trình duyệt để xác thực với dịch vụ Google Gemini. Việc này có thể vi phạm Điều khoản dịch vụ của Google, dẫn đến rủi ro tài khoản bị hạn chế.
- **Khuyến nghị**: Chúng tôi **đặc biệt khuyến nghị** bạn nên sử dụng một **tài khoản Google phụ tách biệt** để đảm bảo an toàn cho dữ liệu chính của mình.

---

## Hướng dẫn Cài đặt và Cấu hình

> [!WARNING]
> **Hãy dùng Firefox để lấy cookie.** Các phiên bản gần đây của trình duyệt dựa trên Chromium (Chrome, Edge, Brave, ...) sử dụng "Device Bound Session Credentials", giúp tăng cường bảo mật nhưng khiến cookie chỉ có hiệu lực trong vài giờ và không thể gia hạn. Hãy lấy header `Cookie` bằng **Firefox** để có phiên đăng nhập ổn định và dùng lâu hơn.

### Bước 1: Cài đặt App

1. Thêm kho lưu trữ [**luuquangvu/ha-addons**](https://github.com/luuquangvu/ha-addons) vào Cửa hàng App của Home Assistant.
2. Tìm và cài đặt **Gemini FastAPI**.
3. Nhập header `Cookie` của Gemini vào tab **Cấu hình** trước khi dùng App làm tác nhân hội thoại.

### Bước 2: Lấy Header Cookie Xác thực (Firefox)

1. Mở **Cửa sổ Riêng tư (Private Window)** trong **Firefox** (khuyến nghị; xem cảnh báo ở trên).
2. Đăng nhập vào [https://gemini.google.com](https://gemini.google.com) bằng tài khoản Google phụ.
3. Mở **Công cụ nhà phát triển** (F12 hoặc Chuột phải > Kiểm tra).
4. Mở tab **Network** và tải lại trang.
5. Chọn một request tới `gemini.google.com`, rồi trong **Request Headers** sao chép toàn bộ giá trị raw của `Cookie` (`name=value; name2=value2; ...`).
   - **Không** chỉ sao chép giá trị của từng cookie riêng lẻ và **không** chỉ sao chép tên các cookie trong ví dụ. App nhận toàn bộ giá trị raw của header `Cookie`.
   - Giá trị phải có `__Secure-1PSID`; transport `processSession` trực tiếp cũng cần `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID` và phần còn lại của bộ cookie đã đăng nhập (`SID`, `HSID`, `SSID`, `APISID`, `OSID`, ...) để ký request và cho BotGuard.
6. **Đóng cửa sổ riêng tư Firefox ngay lập tức** sau khi sao chép. Nếu để cửa sổ đã đăng nhập mở tiếp, Google có thể xoay cookie như `__Secure-1PSIDTS` trong nền, làm header đã sao chép bị cũ và gây lỗi xác thực.

> [!IMPORTANT]
> Hãy bật [Gemini Apps activity](https://myactivity.google.com/product/gemini) cho tài khoản Google để đảm bảo lịch sử hội thoại được lưu ổn định. Nếu tắt, một lỗi tạm thời, phiên TLS khởi động lại hoặc server khởi động lại có thể khiến Google làm mất metadata hội thoại, và mô hình sẽ mất ngữ cảnh của các lượt hội thoại trước.

### Bước 3: Cấu hình App

1. Mở App **Gemini FastAPI** và chuyển đến tab **Cấu hình**.
2. Trong mục **Tài khoản Gemini**, dán toàn bộ giá trị raw của header `Cookie` vào tài khoản đầu tiên:
   - **Header Cookie** (bắt buộc để đăng nhập): toàn bộ giá trị `Cookie`, phải có `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID` và phần còn lại của bộ cookie đã đăng nhập.
3. **(Tùy chọn)** Nếu dùng nhiều tài khoản Google, nhấn **Add** trong mục **Tài khoản Gemini** và nhập header cho tài khoản tiếp theo.
4. **(Khuyến nghị)** Bảo mật endpoint API bằng cách nhập **API key**.
5. Giữ các tùy chọn còn lại ở giá trị mặc định trừ khi bạn cần xử lý sự cố.
6. Nhấn **Lưu**.

> [!NOTE]
> Header Cookie không có `__Secure-1PSID` sẽ bị từ chối với lỗi rõ ràng. Nếu không cấu hình tài khoản nào, App sẽ chạy ở **chế độ khách**: có thể trả lời câu hỏi văn bản nhưng không có lịch sử hội thoại, không tải tệp lên và không chọn được mô hình. Cookie được làm mới sẽ được lưu trong thư mục `/data/cache` của App và tồn tại cùng vùng lưu trữ `/data`.

<!-- MD028/no-blanks-blockquote: Blank line inside blockquote -->

> [!IMPORTANT]
> Cấu hình chỉ được quản lý trong tab **Cấu hình**. App sử dụng tệp `config/config.yaml` mặc định của upstream đi kèm trong image và không còn tạo, sao chép hay gộp tệp cấu hình trong `/homeassistant/gemini-fastapi/config`. Chỉ các tùy chọn bên dưới là có thể thay đổi; các cài đặt khác của upstream dùng giá trị mặc định. Ở lần khởi động đầu tiên sau khi cập nhật, App sẽ xóa thư mục cấu hình cũ `/homeassistant/gemini-fastapi/config` và chuyển dữ liệu hội thoại cũ `/homeassistant/gemini-fastapi/data` vào vùng lưu trữ `/data` riêng. Nếu chưa có tài khoản, App sẽ khởi động ở chế độ khách: hãy nhập cookie và API key trong tab **Cấu hình** rồi khởi động lại. `/homeassistant` vẫn được gắn cho lần di chuyển này và sẽ được bỏ ở một bản phát hành sau. Nếu thư mục không khả dụng, App vẫn khởi động và thử lại ở lần sau.

### Bước 4: Khởi chạy

1. Quay lại trang App Gemini FastAPI và nhấn **Start**.
2. Kiểm tra tab **Log** để xác nhận dịch vụ đã khởi tạo thành công.

### Các tùy chọn cấu hình

| Tùy chọn    | Mặc định            | Mô tả                                                                                                                                                                |
| ----------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `api_key`   | trống               | Token tùy chọn mà ứng dụng dùng API phải gửi kèm. Để trống nếu không muốn xác thực.                                                                                  |
| `log_level` | `info`              | Mức ghi log của App: `debug`, `info`, `warning`, hoặc `error`.                                                                                                       |
| `clients`   | một tài khoản trống | Danh sách tài khoản Gemini. Mỗi mục cần header Cookie và có thể có ID client, proxy và chỉ số tài khoản Google. Nếu không có tài khoản nào, App chạy ở chế độ khách. |

#### Các trường của tài khoản Gemini

| Trường     | Mô tả                                                                                                                                                                                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`       | Tùy chọn. Để trống để tạo ID ổn định từ `__Secure-1PSID` trong header. Đặt rõ nếu muốn tên dễ đọc hoặc cần ghim tài khoản.                                                                                                                                             |
| `cookies`  | **Bắt buộc để đăng nhập.** Toàn bộ giá trị raw của header `Cookie` từ request đã đăng nhập tới `gemini.google.com`; phải có `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID` và phần còn lại của bộ cookie đã đăng nhập. Để trống nếu muốn khách. |
| `proxy`    | Proxy tùy chọn cho tài khoản này, ví dụ `socks5://127.0.0.1:1080`. Để trống để kết nối trực tiếp.                                                                                                                                                                      |
| `authuser` | Tùy chọn. Chỉ số tài khoản Google (`0`, `1`, `2`, ...) khi phiên đăng nhập có nhiều tài khoản Google. Để trống để thư viện upstream dùng mặc định (tài khoản đầu tiên, `0`). Chỉ chấp nhận số nguyên không âm.                                                         |

### Bề mặt API và Tên Mô hình

App cung cấp cả các endpoint tương thích OpenAI cho Home Assistant và các endpoint Gemini-native v1 ổn định mà Google Gen AI SDK sử dụng. Client OpenAI xác thực bằng `Authorization: Bearer <api_key>`; client Gemini-native có thể dùng `x-goog-api-key` hoặc query parameter `key=`.

Tên mô hình được khám phá từ từng tài khoản Gemini đã cấu hình khi khởi động và không cố định trong App này. Dùng `GET /v1/models` để liệt kê các mô hình tài khoản của bạn thực sự phục vụ được, rồi dùng một trong các tên đó trong request. Tên mô hình do Google quyết định và thay đổi khi có mô hình mới, nên tránh hardcode các tên mô hình cũ.

### Nhiều tài khoản Gemini

Mỗi mục trong **Tài khoản Gemini** được áp dụng thành một client Gemini riêng của upstream. Yêu cầu sẽ được phân tán trên tất cả tài khoản đã cấu hình, giúp giảm giới hạn tần suất của từng tài khoản.

- Header `cookies` phải có `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID` và phần còn lại của bộ cookie đã đăng nhập; header không nêu tài khoản nào sẽ bị từ chối với lỗi rõ ràng. Mục để trống là khách.
- Nếu không cấu hình tài khoản nào, App chạy ở chế độ khách mà không dùng lại cookie đã lưu của tài khoản cũ. Phiên khách có thể trả lời câu hỏi văn bản nhưng không có lịch sử hội thoại, không tải tệp lên và không chọn được mô hình.
- Upstream khởi tạo các tài khoản lần lượt, nên mỗi tài khoản thêm có thể làm thời gian khởi động tăng tới 30 giây.
- ID client tự sinh được tạo từ `__Secure-1PSID` trong header, nên việc thêm, xóa hoặc đổi thứ tự tài khoản không làm thay đổi lịch sử hội thoại. Xoay `__Secure-1PSIDTS` không đổi ID; xoay `__Secure-1PSID` sẽ đổi ID, nên hãy đặt `id` rõ ràng nếu cần giữ lịch sử.
- Đặt `id` rõ ràng nếu muốn tên dễ đọc hoặc cần ghim tài khoản khi cookie thay đổi.
- Nếu đang nâng cấp và muốn tiếp tục hội thoại được lưu dưới ID client cũ (ví dụ `client-id-1`), hãy đặt rõ `id` đó cho tài khoản.
- Dùng **URL proxy** khác nhau cho từng tài khoản nếu các tài khoản cần kết nối qua proxy riêng.

---

## Tích hợp với Home Assistant

Để sử dụng Gemini như một trợ lý hội thoại, chúng tôi khuyên dùng tích hợp [**Local OpenAI LLM**](https://github.com/luuquangvu/hass_local_openai_llm).

1. **Cài đặt Tích hợp**:
   - **Marketplace (Khuyên dùng, Home Assistant 2026.11 trở lên)**:
     [![Mở Local OpenAI LLM trong Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=luuquangvu&repository=hass_local_openai_llm&category=integration)

     Local OpenAI LLM là bản fork và **không có sẵn** trong danh mục Marketplace. Nhấp vào liên kết bên trên để thêm tự động, hoặc trong Home Assistant vào **Cài đặt > Marketplace**, chọn **Add from link** rồi dán `https://github.com/luuquangvu/hass_local_openai_llm`. Chọn **Local OpenAI LLM** từ repository vừa thêm và nhấp **Cài đặt (Install)**. Marketplace được tích hợp sẵn trong Home Assistant 2026.11.0 trở lên; không cần cài đặt HACS riêng hay khởi động lại Home Assistant.

   - **HACS (Phiên bản cũ, Home Assistant 2026.10.x trở về trước)**:
     [![Thêm Local OpenAI LLM vào HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=luuquangvu&repository=hass_local_openai_llm&category=integration)

     Local OpenAI LLM **không có trong danh mục HACS mặc định**. Đảm bảo [HACS](https://hacs.xyz/) đã được cài đặt, mở **HACS > Integrations**, mở menu ba chấm và chọn **Custom repositories**. Thêm `https://github.com/luuquangvu/hass_local_openai_llm` với loại **Integration**, sau đó tìm kiếm **Local OpenAI LLM**, nhấp **Tải xuống (Download)** và khởi động lại Home Assistant.
2. **Thêm Tích hợp**: Truy cập **Cấu hình > Thiết bị & Dịch vụ** và tìm "Local OpenAI LLM".
3. **Cấu hình Kết nối**:
   - **Base URL**: `http://IP_CỦA_HA:8000/v1` (hoặc `http://127.0.0.1:8000/v1` nếu chạy trên cùng host)
   - **API Key**: Mã `api_key` trong tab **Cấu hình** của App.

---

## Triển khai bằng Docker

### Docker Compose

```yaml
services:
  gemini-fastapi:
    image: ghcr.io/luuquangvu/gemini-fastapi:latest
    container_name: gemini-fastapi
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
      - ./cache:/app/cache
    environment:
      - "TZ=Asia/Ho_Chi_Minh"
      - "CONFIG_SERVER__API_KEY=your-api-key"
      - "CONFIG_GEMINI__CLIENTS__0__ID=main-client"
      - "CONFIG_GEMINI__CLIENTS__0__COOKIES=__Secure-1PSID=...; __Secure-1PSIDTS=...; SAPISID=...; __Secure-1PAPISID=...; SID=...; HSID=...; SSID=...; APISID=...; OSID=..."
      - "GEMINI_COOKIE_PATH=/app/cache"
```

### Docker CLI

```bash
docker run -d --name gemini-fastapi \
  -p 8000:8000 \
  -v ./data:/app/data \
  -v ./cache:/app/cache \
  -e "CONFIG_SERVER__API_KEY=your-api-key" \
  -e "CONFIG_GEMINI__CLIENTS__0__ID=main-client" \
  -e "CONFIG_GEMINI__CLIENTS__0__COOKIES=__Secure-1PSID=...; __Secure-1PSIDTS=...; SAPISID=...; __Secure-1PAPISID=...; SID=...; HSID=...; SSID=...; APISID=...; OSID=..." \
  -e "GEMINI_COOKIE_PATH=/app/cache" \
  ghcr.io/luuquangvu/gemini-fastapi:latest
```

> [!TIP]
> Để dùng nhiều tài khoản Gemini, lặp lại các biến client với chỉ số liên tiếp: `CONFIG_GEMINI__CLIENTS__0__...`, `CONFIG_GEMINI__CLIENTS__1__...`, v.v.
>
> Giá trị `COOKIES` phải là TOÀN BỘ giá trị raw của header `Cookie` (`name=value; name2=value2; ...`) sao chép từ request đã đăng nhập, không chỉ giá trị của từng cookie hoặc các khóa trong ví dụ.

---

## Xử lý Sự cố

- **Lỗi Xác thực**: Nếu log báo lỗi khởi tạo, cookie phiên làm việc của bạn có thể đã hết hạn. Hãy thực hiện lại quy trình bằng **Firefox** (xem cảnh báo ở đầu mục [Hướng dẫn Cài đặt và Cấu hình](#hướng-dẫn-cài-đặt-và-cấu-hình)) và dán header `Cookie` mới; header phải có `__Secure-1PSID` cùng phần còn lại của bộ cookie đã đăng nhập.
- **Chế độ khách**: Nếu không cấu hình tài khoản nào, hoặc Google không còn chấp nhận header, App chạy ở chế độ khách và chỉ trả lời được câu hỏi văn bản. Nhập header `Cookie` mới trong tab **Cấu hình** để bật lịch sử hội thoại, tải tệp lên và chọn mô hình.
- **Lỗi Kết nối**: Đảm bảo cổng `8000` có thể truy cập được và tùy chọn `api_key` khớp chính xác với cấu hình trong Home Assistant.
- **Độ ổn định của phiên**: Nếu cookie thường xuyên hết hạn, hãy trích xuất cookie bằng Firefox thay vì trình duyệt dựa trên Chromium; xem cảnh báo ở đầu mục [Hướng dẫn Cài đặt và Cấu hình](#hướng-dẫn-cài-đặt-và-cấu-hình).

---

## Lời cảm ơn

- Dựa trên bản fork [Gemini-FastAPI](https://github.com/luuquangvu/Gemini-FastAPI) của [Nativu5/Gemini-FastAPI](https://github.com/Nativu5/Gemini-FastAPI), sử dụng dự án [HanaokaYuzu/Gemini-API](https://github.com/HanaokaYuzu/Gemini-API) cùng bản fork [luuquangvu/Gemini-API](https://github.com/luuquangvu/Gemini-API).
