# Derek Lai

Electrical Engineering student at UCLA interested in electronics, machine learning, and software development.

## Projects

### [Analog Audio Oscillator](https://github.com/lai-derek/analog-audio-oscillator)

A transistor-based audio oscillator inspired by a DJ deck, with an RC-filtered output that drives a passive buzzer. A potentiometer and two timing switches adjust the pitch. Holding a button fades the buzzer and LED through a separate RC envelope. Includes an LTspice model and a PyTorch CNN for reading the control positions from photos to estimate output.

### [Audio Transcriber](https://github.com/lai-derek/audio-transcriber)

A Windows app that uses local AI to turn audio into text, study notes, and summaries. NVIDIA's Parakeet TDT handles speech recognition through sherpa-onnx, and a Qwen2.5 7B model runs on any Windows PC, accelerated on Intel integrated graphics with Intel's OpenVINO GenAI. It can import audio from a link, including signed-in course pages, by capturing the stream over the Chrome DevTools Protocol, types dictation into any app, and ships as a Windows [installer](https://github.com/lai-derek/audio-transcriber/releases/latest) with in-app updates.

### [Student Workspace](https://github.com/lai-derek/student-workspace)

Shared infrastructure for a private student workspace containing profile information, source documents, and application drafts. Handles installation, updates, backups, saved evidence, and shared application-writing skills. Two tools use the same records, and one [setup download](https://github.com/lai-derek/student-workspace/releases/latest) installs either or both:

- **[Opportunity Discovery](https://github.com/lai-derek/opportunity-discovery):** Collects public internship, research, program, and event listings, tracks changes, and screens leads against a profile. A searchable dashboard supports reviewing leads and tracking applications.
- **[Academic Planning](https://github.com/lai-derek/academic-planning):** Tracks UCLA degree requirements, credit, and course plans, builds ranked section schedules, and generates an Excel planner and advising reports.

Users can work with their own AI agent to organize records, investigate eligibility, plan courses, and prepare drafts from profile information and source documents. The tools themselves run without a built-in AI service.

## Interests

Analog electronics · Computer vision · Local AI · Developer tools · Product development

[LinkedIn](https://www.linkedin.com/in/lai-derek)
