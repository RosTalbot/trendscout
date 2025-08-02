# 🎯 Vibe Agent 01: TrendScout

*TrendScout* is a micro-agent that scrapes live YouTube search results and uses GPT to analyze video titles for packaging effectiveness. It breaks down hook type, emotional appeal, formatting choices, and keyword strength — helping creators and content teams optimize titles and brainstorm smarter.

⸻

## 🚀 What It Does
- 🔍 Searches YouTube titles via SERP API
- 🧠 Analyzes titles using GPT-4
- 📝 Extracts:
  - Hook type or emotional appeal
  - Use of urgency, curiosity, or numbers
  - Formatting elements (caps, symbols, parentheses, etc.)
- 📧 Emails a CSV summary to the user

⸻

## 🧪 Project Snapshot
- **Version:** v1a (text-only mode)
- **Build Time:** ~2 hours
- **Tools:**
  - GPT-4 (Turbo or 4)
  - SERP API
  - n8n (automation platform)
  - Native Email node
  - CSV export node
- **Bootcamp Use:** Week 2 AI Agent assignment for rapid prototyping

⸻

## 📁 Example Output
Sample fields included in CSV:
- Title (text only)
- Hook Type
- Emotional Framing
- Formatting Style

Each title receives GPT commentary on how it attracts viewers and what stylistic patterns are used.

⸻

## 🛠 Limitations
- No source attribution (original URLs or full video metadata)
- Output is unstructured GPT response (pending parsing upgrades)
- Manual trigger; no full automation or vision analysis yet

⸻

## 🔮 Next Steps
- Parse GPT output into structured fields
- Add original video metadata (channel, link, publish date)
- Schedule automatic runs (e.g. every 3 weeks)
- Integrate feedback loop from A/B testing tools
- Migrate to full *ThumbScout* agent with Vision model

⸻

## 🧱 Built By
Ros Talbot – [@RosTalbot](https://github.com/RosTalbot)  
This is part of the **Vibe Agents** series: lightweight, practical AI tools with real-world utility and strategic UX design.

