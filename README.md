# Derek Lai

Electrical Engineering student at UCLA interested in electronics, machine learning, and software development.

## Projects

### [Analog Audio Oscillator with Computer Vision](https://github.com/lai-derek/analog-audio-oscillator)

A DJ-deck-inspired analog audio oscillator built with discrete transistors, switchable timing capacitors, an RC low-pass filter, and a button-controlled audio and LED fade. A two-stage PyTorch CNN, trained from scratch on 80 manually labeled photographs and evaluated on 40 more, identifies the control settings. The software combines these predictions with potentiometer calibration and SPICE simulations to estimate the oscillator's frequency from a single photograph.

### [Audio Transcriber](https://github.com/lai-derek/audio-transcriber)

A Windows app that uses local AI to turn lecture recordings into transcripts, study notes, and summaries with timestamped playback. Supports importing recordings from signed-in course pages and live dictation into other apps. Runs NVIDIA Parakeet for speech recognition and Qwen2.5 7B through Intel OpenVINO GenAI, with inference optimizations that reduced transcript cleanup from 135 to 14 seconds on a 15-minute talk. Available as a Windows [installer](https://github.com/lai-derek/audio-transcriber/releases/latest). [Demo](https://github.com/lai-derek/audio-transcriber#demo)

### [Student Workspace](https://github.com/lai-derek/student-workspace)

A full-stack Windows app that lets students search for internships in natural language, tailor résumés using evidence from their projects, and track applications through interviews. A concurrent Python pipeline collects and deduplicates postings from roughly 250 public sources, tracking changes in SQLite. The React interface and AI assistant share a local FastAPI backend. The assistant derives its tools from the application's OpenAPI schema, with server-enforced permissions and support for rolling back workspace changes. Available as a Windows [installer](https://github.com/lai-derek/student-workspace/releases/latest). [Demo](https://github.com/lai-derek/student-workspace#demo)

## Interests

Analog electronics · Computer vision · Local AI · Developer tools · Product development

[LinkedIn](https://www.linkedin.com/in/lai-derek) · [Website](https://dereklai.dev)
