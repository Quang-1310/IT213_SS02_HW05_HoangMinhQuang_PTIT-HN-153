# Bài 5: Kiến trúc & Code — Thiết kế Loosely Coupled

## 1. Mã nguồn lớp FeedbackAnalysisService (Java)

```java
package ra.edu.ss2_demo.service;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class FeedbackAnalysisService {

    private final ChatModel chatModel;

    @Autowired
    public FeedbackAnalysisService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public String analyzeFeedback(String feedbackText) {
        Prompt prompt = new Prompt(feedbackText);
        
        ChatResponse response = this.chatModel.call(prompt);
        
        if (response != null && response.getResult() != null && response.getResult().getOutput() != null) {
            return response.getResult().getOutput().getText();
        }
        return "No response from AI Model";
    }
}
```

---

## 2. Giải thích thiết kế Loosely Coupled (Lập trình hướng giao diện)

Việc inject interface `ChatModel` thể hiện đúng tư duy thiết kế Loosely Coupled (Liên kết lỏng lẻo) qua các yếu tố sau:

- **Độc lập với Công nghệ Triển khai**: Lớp `FeedbackAnalysisService` chỉ cần biết các hành vi (behavior) định nghĩa bởi interface `ChatModel` (như phương thức `call()`). Nó hoàn toàn không quan tâm đến việc xử lý bên dưới chạy trên GPU local (Ollama) hay gọi qua API cloud (OpenAI/OpenRouter).
- **Dễ dàng Bảo trì và Thay đổi**: Khi muốn nâng cấp, chuyển đổi từ mô hình chạy local sang Cloud, hoặc chuyển đổi từ OpenAI sang Azure OpenAI / Gemini... ta chỉ cần cấu hình lại Spring Boot configuration hoặc đổi profile mà **không cần sửa đổi một dòng mã nguồn nào** trong lớp nghiệp vụ `FeedbackAnalysisService`.
- **Hỗ trợ Unit Testing tối ưu**: Ta có thể dễ dàng tạo bản mock của interface `ChatModel` (ví dụ sử dụng Mockito) để viết kiểm thử đơn vị cho `FeedbackAnalysisService` mà không cần chạy một mô hình LLM thực sự hoặc tốn chi phí API key.

---

## 3. Giải pháp giải quyết xung đột trùng Bean (Ambiguous Bean Definition)

Khi khai báo cả hai dependency starter (`Ollama` và `OpenAI`), Spring Boot Auto-configuration sẽ tạo ra 2 Bean thực thi cùng một interface `ChatModel` trong Context. Để giải quyết lỗi xung đột, chúng ta có thể áp dụng các cách sau:

### Cách 1: Sử dụng `@Profile` tại cấu hình (Khuyên dùng cho Hybrid Runtime)
Sử dụng class cấu hình để chỉ định khởi tạo Bean tùy theo profile đang active.

```java
package ra.edu.ss2_demo.config;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.ollama.OllamaChatModel;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;
import org.springframework.context.annotation.Primary;

@Configuration
public class ChatModelConfig {

    @Bean
    @Primary
    @Profile("local")
    public ChatModel localChatModel(OllamaChatModel ollamaChatModel) {
        return ollamaChatModel;
    }

    @Bean
    @Primary
    @Profile("cloud")
    public ChatModel cloudChatModel(OpenAiChatModel openAiChatModel) {
        return openAiChatModel;
    }
}
```

### Cách 2: Sử dụng `@Primary` để chỉ định Bean mặc định
Dùng `@Primary` trên Bean nào được ưu tiên lựa chọn trước khi có nhiều sự lựa chọn.

```java
@Configuration
public class ChatModelConfig {

    @Bean
    @Primary
    public ChatModel primaryChatModel(OllamaChatModel ollamaChatModel) {
        return ollamaChatModel;
    }
}
```

### Cách 3: Bật/Tắt Auto-configuration qua Properties (Không cần sửa code Java)
Spring AI cung cấp sẵn thuộc tính `enabled` cho từng starter. Bằng cách định nghĩa trong các file properties của mỗi profile:

- **Trong file `application-local.properties`**:
  ```properties
  spring.ai.ollama.chat.enabled=true
  spring.ai.openai.chat.enabled=false
  ```
- **Trong file `application-cloud.properties`**:
  ```properties
  spring.ai.ollama.chat.enabled=false
  spring.ai.openai.chat.enabled=true
  ```
Khi cấu hình như trên, Spring Boot sẽ chỉ đăng ký 1 Bean `ChatModel` duy nhất vào Context dựa trên profile được kích hoạt, tránh triệt để lỗi trùng lặp Bean.
