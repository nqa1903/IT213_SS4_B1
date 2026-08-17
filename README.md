# AI Logistics Incident Reporter — Bài 1: Profiles

## 1. Mục tiêu

Project minh họa Hybrid AI Runtime:

- `local`: Spring AI + Ollama, model `qwen2.5-coder:7b`, chạy tại `localhost:11434`.
- `cloud`: Spring AI OpenAI-compatible + OpenRouter, model `google/gemini-2.5-flash`.
- Java Controller không thay đổi khi chuyển profile.
- API `/api/v1/incident/config` dùng để đối soát profile và model đang được chọn.

Spring AI hiện hỗ trợ cấu hình Ollama bằng `spring.ai.ollama.*` và OpenAI-compatible endpoint bằng `spring.ai.openai.*`. Việc chọn implementation của ChatModel được điều khiển bằng `spring.ai.model.chat`. 

## 2. Cấu trúc

```text
ai-logistics-incident-reporter/
├── build.gradle
├── settings.gradle
├── README.md
└── src/
    └── main/
        ├── java/com/example/ailogistics/
        │   ├── AiLogisticsIncidentReporterApplication.java
        │   └── SystemConfigController.java
        └── resources/
            ├── application.properties
            ├── application-local.properties
            └── application-cloud.properties
```

## 3. Cấu hình

### Mặc định

`application.properties`:

```properties
spring.application.name=ai-logistics-incident-reporter
spring.profiles.active=local
server.port=8080
```

### Local

`application-local.properties`:

```properties
spring.ai.model.chat=ollama
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.model=qwen2.5-coder:7b
```

### Cloud

`application-cloud.properties`:

```properties
spring.ai.model.chat=openai
spring.ai.openai.base-url=https://openrouter.ai/api
spring.ai.openai.api-key=${ROUTER_API_KEY}
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

API key không được hard-code vào source code. Khi chạy Cloud, tạo biến môi trường:

```powershell
$env:ROUTER_API_KEY="YOUR_OPENROUTER_KEY"
```

Linux/macOS:

```bash
export ROUTER_API_KEY="YOUR_OPENROUTER_KEY"
```

## 4. Controller

Endpoint:

```text
GET http://localhost:8080/api/v1/incident/config
```

Ví dụ Local:

```json
{
  "application": "ai-logistics-incident-reporter",
  "activeProfiles": ["local"],
  "llmProvider": "Ollama",
  "llmModel": "qwen2.5-coder:7b",
  "baseUrl": "http://localhost:11434"
}
```

Ví dụ Cloud:

```json
{
  "application": "ai-logistics-incident-reporter",
  "activeProfiles": ["cloud"],
  "llmProvider": "OpenRouter",
  "llmModel": "google/gemini-2.5-flash",
  "baseUrl": "https://openrouter.ai/api"
}
```

## 5. Cơ chế Spring Boot Profiles

Khi ứng dụng khởi động, Spring Boot đọc `application.properties` trước để lấy cấu hình chung và profile mặc định.

Nếu không truyền tham số khác, dòng:

```properties
spring.profiles.active=local
```

làm cho `application-local.properties` được nạp thêm.

Khi chạy:

```bash
./gradlew bootRun --args="--spring.profiles.active=cloud"
```

hoặc:

```bash
java -jar build/libs/ai-logistics-incident-reporter-0.0.1-SNAPSHOT.jar --spring.profiles.active=cloud
```

tham số dòng lệnh có độ ưu tiên cao hơn cấu hình mặc định, nên profile `cloud` được kích hoạt.

Sau đó Spring Boot tạo Environment chứa các property của profile đang active. Spring AI auto-configuration đọc `spring.ai.model.chat` để chọn ChatModel implementation tương ứng:

- `ollama` → Ollama ChatModel.
- `openai` → OpenAI-compatible ChatModel, ở đây endpoint được trỏ sang OpenRouter.

Nhờ đó, Controller và các class Java không cần sửa khi chuyển Local → Cloud.

## 6. Minh chứng chạy thực tế

### 6.1. Local

Điều kiện:

```bash
ollama serve
ollama pull qwen2.5-coder:7b
```

Chạy:

```bash
./gradlew bootRun --args="--spring.profiles.active=local"
```

Log cần chụp từ console của máy thực tế. Có thể dùng đoạn dưới làm mẫu đối chiếu:

```text
:: Spring Boot ::                (v3.5.6)

... Started AiLogisticsIncidentReporterApplication ...
... The following 1 profile is active: "local"
```

Sau đó gọi:

```text
GET http://localhost:8080/api/v1/incident/config
```

Kết quả cần thể hiện:

```text
activeProfiles = ["local"]
llmProvider    = "Ollama"
llmModel       = "qwen2.5-coder:7b"
baseUrl        = "http://localhost:11434"
```

### 6.2. Cloud

Đặt API key:

```powershell
$env:ROUTER_API_KEY="YOUR_OPENROUTER_KEY"
```

Chạy:

```bash
./gradlew bootRun --args="--spring.profiles.active=cloud"
```

Log cần chụp từ console của máy thực tế. Mẫu đối chiếu:

```text
:: Spring Boot ::                (v3.5.6)

... Started AiLogisticsIncidentReporterApplication ...
... The following 1 profile is active: "cloud"
```

Gọi:

```text
GET http://localhost:8080/api/v1/incident/config
```

Kết quả cần thể hiện:

```text
activeProfiles = ["cloud"]
llmProvider    = "OpenRouter"
llmModel       = "google/gemini-2.5-flash"
baseUrl        = "https://openrouter.ai/api"
```

> Lưu ý: không nên tự nhận các đoạn log trên là “log chạy thực tế”. Khi nộp bài, hãy chụp console thật sau khi chạy Local và Cloud.

## 7. Đẩy lên GitHub

Tạo repository riêng, ví dụ:

```text
ai-logistics-incident-reporter
```

Sau đó:

```bash
git init
git add .
git commit -m "feat: implement Spring Boot hybrid AI profiles"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/ai-logistics-incident-reporter.git
git push -u origin main
```

Link nộp bài có dạng:

```text
https://github.com/<YOUR_USERNAME>/ai-logistics-incident-reporter
```

## 8. Lưu ý về OpenRouter

OpenRouter cung cấp API tương thích OpenAI. Project dùng Spring AI OpenAI starter và thay đổi `base-url`, vì vậy Java code không phụ thuộc trực tiếp vào SDK riêng của OpenRouter.

Nếu muốn đổi model Cloud, chỉ cần sửa:

```properties
spring.ai.openai.chat.options.model=<MODEL_ID>
app.llm.model=<MODEL_ID>
```

không cần sửa Controller.
