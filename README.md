
# SafeNet – Detecting Online Scams

## Inspiration
Millions of elderly and less-educated people are targeted daily by online fraud. Many cannot distinguish between safe and scam messages. I wanted to build a tool that empowers them to stay safe online.

## What it does
SafeNet scans text messages (emails, SMS, or chats) and uses algorithms to detect fraud indicators such as suspicious keywords, fake links, and phishing patterns.  
It classifies messages as **Safe ✅** or **Suspicious ❌**, giving simple warnings for vulnerable users.

## How we built it
- **Python** for the core algorithm  
- **Scikit-learn** for lightweight ML classification  
- **NLTK** for text preprocessing  
- **Rule-based logic** (keywords & URL checks) + ML predictions  
- Prototype tested in **Jupyter/Colab notebook**  
- **Streamlit** planned for a simple UI demo  

## Challenges we ran into
- Limited dataset: scam message datasets are not freely available, so I built a small demo dataset manually.  
- Balancing simplicity and accuracy while keeping it easy for non-technical users.  

## Accomplishments
- Built a working prototype in a short time.  
- Designed something meaningful that can genuinely help vulnerable people.  
- Combined rule-based + ML detection into a lightweight solution.  

## What we learned
- Fraud patterns can be identified through text analysis.  
- Importance of designing for non-technical users.  
- Combining algorithms with social good makes tech more impactful.  

## What's next
- Train on a larger dataset for better accuracy.  
- Add multi-language support.  
- Build a browser extension & mobile app for real-time scam detection.  
- Extend to detect **voice scam calls**.  

## Built With
- Python  
- NLTK  
- Scikit-learn  
- Streamlit  

## Try it out
👉 [Google Colab Demo]([https://colab.research.google.com/drive/1-ildbY6bUVxIMNHGQ8eVssY0YFEnvl27#scrollTo=uWrpRUSF4lE7])

---
