# Derek Lai

Electrical Engineering student at UCLA interested in electronics, machine learning, and software development.

## Projects

### [Analog Audio Oscillator](https://github.com/lai-derek/analog-audio-oscillator)

A transistor-based audio oscillator inspired by a DJ deck, with an RC-filtered output that drives a passive buzzer. A potentiometer and two timing switches adjust the pitch. Holding a button fades the buzzer and LED through a separate RC envelope. Includes an LTspice model and a PyTorch CNN for reading the control positions from photos to estimate output.

### [Audio Transcriber](https://github.com/lai-derek/audio-transcriber)

A Windows app that uses local AI to turn audio into text, study notes, and summaries. NVIDIA's Parakeet TDT handles speech recognition through sherpa-onnx, and a Qwen2.5 7B model runs on any Windows PC, accelerated on Intel integrated graphics with Intel's OpenVINO GenAI. It can import audio from a link, including signed-in course pages, by capturing the stream over the Chrome DevTools Protocol, types dictation into any app, and ships as a Windows [installer](https://github.com/lai-derek/audio-transcriber/releases/latest) with in-app updates.

### [Student Workspace](https://github.com/lai-derek/student-workspace)

A Windows app that uses AI to find internships, tailor résumés, and fill out applications. Adapters for Greenhouse, Lever, Ashby, and Workday pull postings from about 250 job boards into SQLite with change tracking, and the AI picks the best fits for the student's profile. Playwright fills forms in Chrome and rereads every field against the student's confirmed answers before Submit. It runs as a local FastAPI and React app, connects to OpenAI through Sign in with ChatGPT, encrypts personal details with Windows DPAPI, and ships as a Windows [setup download](https://github.com/lai-derek/student-workspace/releases/latest).

## Interests

Analog electronics · Computer vision · Local AI · Developer tools · Product development

[LinkedIn](https://www.linkedin.com/in/lai-derek)
