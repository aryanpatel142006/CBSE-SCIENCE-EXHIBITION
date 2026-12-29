<div align="center">

# VoxIQ

<h3>A quiz that adapts to the student, and to how they are able to answer.</h3>

<p>Difficulty changes with every pair of answers. Respond by keyboard, by hand gesture or by voice, in three languages.</p>

<p>
<img src="https://img.shields.io/badge/National_Award-Science_%26_Technology_Exhibition-d4a017?style=flat-square" alt="National Award, Science and Technology Exhibition">
<img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/OpenCV-5c3ee8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/MediaPipe-0097a7?style=flat-square&logo=mediapipe&logoColor=white" alt="MediaPipe">
<img src="https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/Tkinter-3776ab?style=flat-square" alt="Tkinter">
</p>

<p><img src="docs/images/banner.webp" width="80%" alt="VoxIQ: Adaptive Accessibility Assessment"></p>

<sub>
<a href="#the-problem">The problem</a> &nbsp;·&nbsp;
<a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
<a href="#run-it">Run it</a> &nbsp;·&nbsp;
<a href="#team">Team</a>
</sub>

</div>

<br>


## The problem

A fixed test is too easy for some students and discouraging for others. It also assumes everyone can read a screen and use
a keyboard. VoxIQ, first exhibited as the *Adaptive Assessment and Inclusive Learning Program*, changes both the questions and
the way you answer them. It won a **National Award** at a national Science & Technology Exhibition.

## What it does

- **Adapts as you go.** Two right answers move you up a level, one keeps you there, and none moves you down.
- **Reads questions aloud** for students who cannot see the screen.
- **Hand gestures.** Hold up one to four fingers to answer A to D, or five to hear the question again.
- **Voice answers.** Say "option two", "read again" or "quit".
- **Three languages.** English, Hindi and Gujarati versions, with recorded question audio in Hindi and Gujarati.
- **A useful result.** A weighted score, a breakdown by level and a review of every answer.

## Screenshots

| A medium question | A hard question, being answered |
|---|---|
| ![Question 1 with four options and a Speak Question button](docs/images/q1.webp) | ![Question 3 with D typed as the answer](docs/images/q3.webp) |
| **Start screen** | **Result** |
| ![Start screen](docs/images/start.webp) | ![Result screen with a total score of 25](docs/images/result.webp) |

<sub>The English version running with sample questions. It is laid out for a larger screen, so some titles are cut off here.</sub>

## How it works

![The quiz starts at medium and moves between easy, medium and hard; students answer by keyboard, gesture or voice](docs/images/how-it-works.svg)

- **Quiz:** Tkinter screens with questions from a MySQL table. Easy, medium and hard answers score 1, 2 and 3 points.
- **Gestures** (`Palm controls.py`): MediaPipe finds 21 hand landmarks in the webcam image, the script counts raised
  fingers, and PyAutoGUI enters the answer.
- **Voice** (`Voice recognisation.py`): SpeechRecognition turns speech into an answer and pyttsx3 confirms it aloud.

The gesture and voice scripts run beside the quiz and control it like a mouse and keyboard would.

## Run it

Needs Python 3, MySQL, a webcam for gestures and a microphone for voice.

```bash
git clone https://github.com/aryanpatel142006/CBSE-SCIENCE-EXHIBITION.git
cd CBSE-SCIENCE-EXHIBITION
pip install mysql-connector-python gTTS pyttsx3 playsound opencv-python mediapipe pyautogui SpeechRecognition PyAudio
```

Create the question table, then add at least 10 questions at each level (`1` easy, `2` medium, `3` hard):

```sql
CREATE DATABASE csproject_bhavans;
USE csproject_bhavans;
CREATE TABLE questions (question TEXT, level INT, answer CHAR(1));
INSERT INTO questions VALUES
  ('Which planet is known as the Red Planet?\n\n\nA : Venus\n\n\nB : Jupiter\n\n\nC : Mars\n\n\nD : Saturn', 2, 'C');
```

Start the quiz from its own folder so it finds its images:

```bash
export MYSQL_PASSWORD=...              # your local MySQL root password
cd "English Version"
python "Main Project English Version.py"
```

Then run `Palm controls.py` or `Voice recognisation.py` from a second terminal. Both click fixed screen positions, so
adjust the `pyautogui.click(x, y)` values for your display. The quiz uses a macOS cursor name; on Windows or Linux change
`cursor="hand"` to `cursor="hand2"`.

## Project structure

```
├── English Version/          quiz in English
├── Hindi Version/            quiz in Hindi, with recorded audio
├── Gujrati Version/          quiz in Gujarati, with recorded audio
├── Main Sql project/         earlier MySQL versions
├── Palm controls.py          answer with hand gestures
└── Voice recognisation.py    answer by voice
```

## Team

Developed by **Aryan Patel** and **Aryan Vasvaria**.
