# Email Reply Assistant ✉️

An AI-powered Gmail reply generator — a Spring Boot backend integrated with Google's Gemini API, paired with a Chrome extension that injects an "AI Reply" button directly into Gmail's compose window.

## Features ✨

- **AI-generated email replies** — one click inside Gmail generates a context-aware reply based on the email you're viewing
- **Tone selector** — choose from professional, friendly, formal, casual, enthusiastic, empathetic, direct, or diplomatic
- **Accept / Reject flow** — review the AI-generated reply before it's inserted into your compose box
- **Character counter** — tracks reply length live as you type or after generation

## Tech Stack 🛠️

- **Backend**: Spring Boot 3.4
- **AI Integration**: Google Gemini API (`gemini-3.5-flash`)
- **HTTP Client**: Spring WebFlux `WebClient`
- **Frontend**: Chrome Extension (Manifest V3) — vanilla JavaScript content script
- **Build Tool**: Maven

## Prerequisites 📋

- Java 21+
- Maven 3.9+
- A Google Gemini API key — [get one here](https://ai.google.dev/gemini-api/docs/api-key)
- Google Chrome (for loading the extension)

## Project Structure 📁

```
email-generator/
├── src/main/java/com/email/writer/app/
│   ├── EmailGeneratorController.java   # REST endpoint
│   ├── EmailGeneratorService.java      # Gemini API integration
│   ├── EmailRequest.java               # Request DTO
│   └── CorsConfig.java                 # Allows the Chrome extension to call the backend
├── src/main/resources/
│   └── application.properties
└── email-reply-extension/
    ├── manifest.json
    ├── content.js                      # Injects the AI Reply button into Gmail
    └── content.css
```

## Installation & Setup ⚙️

### 1. Clone the repository
```bash
git clone https://github.com/Sushmachaudhary700/email-reply-assistant.git
cd email-reply-assistant
```

### 2. Set environment variables
This project reads your Gemini credentials from environment variables — **never hardcode them**.

In IntelliJ: **Run → Edit Configurations → Environment variables**, add:
```
GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash:generateContent;GEMINI_API_KEY=your_actual_key_here
```

Or, if running from the terminal:
```bash
export GEMINI_API_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash:generateContent"
export GEMINI_API_KEY="your_actual_key_here"
```

`src/main/resources/application.properties` should contain only references, never real values:
```properties
spring.application.name=email-writer
gemini.api.url=${GEMINI_API_URL}
gemini.api.key=${GEMINI_API_KEY}
server.port=9191
```

### 3. Build and run the backend
```bash
mvn clean install
mvn spring-boot:run
```
The server starts on `http://localhost:9191`.

### 4. Load the Chrome extension
1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** and select the `email-reply-extension` folder
4. Copy the **Extension ID** shown on the loaded extension's card

### 5. Update CORS with your Extension ID
In `CorsConfig.java`, replace the placeholder with your own extension ID:
```java
registry.addMapping("/api/**")
    .allowedOrigins("chrome-extension://YOUR_EXTENSION_ID")
    .allowedMethods("GET", "POST");
```
Restart the backend after this change.

### 6. Try it out
Open Gmail, click **Reply** on any email, and look for the **AI Reply** button above the compose box.

## Example API Request 🚀

```bash
curl -X POST "http://localhost:9191/api/email/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "emailContent": "Hi, can we reschedule tomorrow'\''s meeting to 3pm?",
    "tone": "formal"
  }'
```

## API Endpoint 📡

| Endpoint | Method | Description |
|---|---|---|
| `/api/email/generate` | POST | Generates an AI-powered email reply from `emailContent` and `tone` |

## Notes 📝

- Google periodically deprecates older Gemini model names — if you get a `404` from the Gemini endpoint, check [currently available models](https://ai.google.dev/gemini-api/docs/models) and update `GEMINI_API_URL` accordingly.
- Gmail's DOM structure changes over time; if the AI Reply button stops appearing, the selectors in `content.js` (`findComposeToolbar`, `getEmailContent`) may need updating.

## License

This project is for personal/educational use.