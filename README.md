
# Fajar AI Tools — Static Demo Website

This is a simple static website ready for VS Code + Live Server. It is a frontend demo containing pages for:
- Chat (frontend only)
- Remove Background (frontend preview)
- CapCut guide
- Canva info page
- Midjourney prompts
- Google Gemini info page

## How to use (VS Code)

1. Download/unzip this project.
2. Open folder in VS Code.
3. Install Live Server extension (Ritwick Dey) and run `Go Live` or open `index.html` in browser.
4. To enable real AI functionality, create a small backend (Node/Express or Flask) that holds your API keys and exposes endpoints like `/api/chat`, `/api/remove-bg`.
5. I can provide example backend code (Node or Python) if you want — say which one.

## Notes for integration

- **Never put API keys in client-side JS.** Always call third-party AI APIs from server-side.
- For background removal use services like `remove.bg` or `bgremover` or self-host models.
- For Chat use OpenAI or other providers and proxy responses through your server endpoint.

---
Made for Fajar (DTZ).
