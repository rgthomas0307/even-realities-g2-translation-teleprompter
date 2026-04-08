# Even Realities G2 - Conversational Translation Teleprompter

## 📌 Product Vision
A real-time, conversational teleprompter designed to bridge language barriers. While the native G2 app handles passive listening translation well, this application was designed for active participation: it captures the user's spoken English, translates it into Spanish, and projects the translated text onto the heads-up display so the user can fluidly read the response back to their conversational partner.

## 🏗️ Architecture & Stack
* **Hardware Target:** Even Realities G2 AI Glasses
* **Core Integration:** Even Realities SDK, Real-time Speech-to-Text (STT), and a Translation API (DeepL/Google)
* **Data Processing:** Python 

## 🚧 Current Status & Technical Constraints
This project is currently paused. As a Product Manager, a core part of my process is validating technical feasibility early. During the development of this proof-of-concept, I identified a critical constraint that led to a strategic pause:
* **Latency & Conversational Fluidity:** Achieving a natural conversational rhythm requires extremely low latency. Routing the audio stream to a cloud STT engine, passing it through a translation API, and pushing the text payload back to the display via the current Bluetooth SDK introduced too much round-trip latency, breaking the natural flow of a live conversation.
* **Resource Reallocation:** I made the decision to pivot my personal engineering cycles toward scaling out a multi-protocol cryptocurrency mining network (ALPH, KAS, ALEO) to better understand current blockchain hardware constraints.

## 💡 Key Learnings
Building this integration reinforced the importance of bridging hardware capabilities with user-centric design. It highlighted the friction points in current wearable AI SDKs and provided hands-on experience navigating early-stage hardware integrations—experience that directly translates into scoping out complex, decentralized infrastructure.
