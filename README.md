# 🌙 Night Shift Agent - AI Agent That Works While You Sleep

An Autonomous AI Agent that works overnight for 6 hours while you sleep and gives you a Morning Report when you wake up.

## 😴 Problem
We sleep 6-8 hours every day. During that time, our emails pile up, news gets missed, and files stay unorganized. That time is wasted.

## 💡 Solution
Night Shift Agent works the whole night for you. You sleep, it works. You wake up, your work is DONE.

## ⚙️ How It Works
1.  Agent starts at night
2.  It checks emails, summarizes top AI news, cleans temp files, and backs up notes
3.  If power goes off / laptop restarts, it uses `checkpoint.json` to resume from where it stopped - no work is repeated
4.  In the morning, it creates `morning_report.md`

## ✨ Key Features
- **Autonomous:** Works alone without human help
- **Checkpoint & Resume:** Never repeats done tasks
- **Logging:** Every action is saved in `agent.log`
- **Morning Report:** Clean summary every morning
- **Demo Mode:** DEMO_MODE = True vaicha 1 minute la 6 cycles test pannalam. Real-ku False nu maatha, 6 Hours odum.

## 🛠️ Tech Stack
- Python
- JSON for Checkpoint Memory
- File Handling

## ▶️ How To Run
```bash
python main.py