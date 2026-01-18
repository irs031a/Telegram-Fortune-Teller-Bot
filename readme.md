# 🔮 Fortune Teller Telegram Bot  
### Multimodal Image Interpretation via OpenAI Vision API

A Telegram bot that accepts user-submitted images and returns symbolic, fortune-style interpretations using OpenAI’s multimodal vision model. Built with **Make.com** and **raw HTTP API calls** to demonstrate real-world AI automation patterns beyond basic chatbot wrappers.

---

## Why This Project Exists

This project was built to demonstrate **production-grade AI orchestration**, including:

- Multimodal AI (image + text)
- Raw API integration (no SDK shortcuts)
- Binary file handling and base64 transformation
- Intelligent routing and fallback logic
- Cost-aware design for vision models

This is **not** a tutorial bot — it is a **portfolio-grade integration example**.

---

## Key Features

### 📸 Multimodal Image Interpretation
- Accepts portraits, objects, scenes, and abstract images  
- Interprets visual elements symbolically (not factual or predictive)  
- Maintains a consistent creative persona  

### 🔀 Intelligent Message Routing
- Photo messages → vision analysis pipeline  
- Non-photo messages → user guidance response  
- Prevents silent failures via fallback route  

### 🧠 Prompt Engineering
- Explicitly permits image interpretation  
- Prevents refusal responses  
- Handles both people and non-person images seamlessly  

### 🔐 Direct OpenAI API Integration
- Raw HTTP calls to OpenAI `/v1/responses`  
- Inline base64 image encoding using Make.com functions  
- Structured JSON response parsing  

---

## Architecture Overview

High-level flow:

Telegram Webhook
→ Router (photo vs non-photo)
→ Image download
→ Base64 encoding
→ OpenAI Vision API
→ Parsed symbolic response
→ Threaded Telegram reply


A fallback route ensures every message receives a response.

---

## Technology Stack

- **Automation:** Make.com  
- **Messaging:** Telegram Bot API  
- **AI Model:** OpenAI `gpt-4o-mini` (multimodal vision)  
- **API Integration:** Raw HTTP (no SDKs)  
- **Data Handling:** Base64 image encoding  

---

## Cost Characteristics (Important)

This project intentionally demonstrates **real vision-API economics**.

- Image inputs dominate cost due to base64 tokenization  
- Typical execution:
  - ~8,500 input tokens (image encoding)
  - ~150–250 output tokens (fortune text, capped)

**Average cost per execution:** ≈ **$0.0014**

This is expected behavior for vision models and is explicitly controlled via output token limits.

---

## What This Project Proves

✅ You can integrate multimodal AI APIs without wrappers  
✅ You understand binary data transformation  
✅ You design robust routing logic, not linear flows  
✅ You account for cost and UX in real-world scenarios  
✅ You can ship client-facing automations, not demos  

---

## Setup

1. Import `Fortune_teller_bot_blueprint__5_.json` into Make.com  
2. Add Telegram bot token (Module 2)  
3. Add OpenAI API key (Module 4, Authorization header)  
4. Test with text → guidance message  
5. Test with photo → fortune response  

---

## Potential Extensions

- Error handling (Break handlers + user feedback messages)  
- Timeout configuration (prevent hanging requests)  
- Fortune style selection (mystical / poetic / humorous)  
- Usage analytics logging  
- Rate limiting per user  
- Multi-language responses  

These are **deliberate next steps**, not missing features.

---

## Author

**Ivan Stoyanov**  
Automation & AI Integration Engineer  

Specializing in:
- Make.com workflows  
- OpenAI text & vision APIs  
- Production-grade automation design  