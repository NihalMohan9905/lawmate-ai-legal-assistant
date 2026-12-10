<div align="center">

# LawMate – AI Legal Assistant

**A JavaFX desktop app that turns case details and legal documents into structured, AI-generated arguments and counter-arguments.**

![Java](https://img.shields.io/badge/Java-17%2B-0d1117?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-desktop%20UI-0d1117?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-3.6%2B-0d1117?style=flat-square&logo=apachemaven&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-0d1117?style=flat-square)

</div>

> **Source code:** the full project is currently available as a download here:
> [Google Drive – LawMate project](https://drive.google.com/file/d/13BfkQhg90JhOuax264QW60cvmJLloYd_/view?usp=sharing)

---

## Overview

LawMate helps users prepare a legal case analysis. You describe a case in plain text or upload supporting documents, and the app uses an AI model to produce arguments, key points and legal reasoning. It can also draft replies to an opposing position.

## Features

| Feature | What it does |
|---|---|
| Case input | Write a case summary or upload PDF, DOCX or TXT files |
| AI case analysis | Generates structured arguments, points and legal reasoning |
| Opposition reply | Drafts counter-arguments against an opposing position |
| Multi-language output | Produces the analysis in several languages |
| Document parsing | Extracts text from uploaded legal documents |
| Export ready | Save and share the generated analysis |

## Screenshots

<!-- Add screenshots to docs/screenshots/ and uncomment the lines below -->
<!-- ![Main window](docs/screenshots/main-window.png) -->
<!-- ![Case analysis result](docs/screenshots/analysis.png) -->

## Tech Stack

| Area | Technology |
|---|---|
| UI | JavaFX (FXML + CSS) |
| HTTP client | OkHttp |
| JSON | Gson |
| PDF parsing | Apache PDFBox |
| Word parsing | Apache POI |
| File handling | Apache Commons IO |
| Build | Maven |

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- An API key from an AI provider

### 1. Get the project

Download and extract the project from the Google Drive link above, then open a terminal in the project folder.

### 2. Configure the AI API

Open `src/main/java/com/ailawyer/service/AIService.java` and set:

```java
private static final String API_KEY = "YOUR_API_KEY_HERE";
private static final String API_ENDPOINT = "https://api.openai.com/v1/chat/completions";
```

Supported providers: OpenAI, Anthropic, Azure OpenAI, Google AI, or any OpenAI-compatible API. If you use a non-OpenAI provider, adjust the request format in `AIService`.

### 3. Build and run

```bash
mvn clean install
mvn javafx:run
```

## How to Use

1. **Select a language** from the dropdown.
2. **Describe the case** in the text area.
3. **Upload documents** (optional) – PDF, DOCX or TXT.
4. Click **Analyze Case** to get AI-generated legal arguments.
5. **Respond to opposition** (optional) – enter the opposing arguments to get counter-arguments.

## Project Structure

```
src/
└── main/
    ├── java/com/ailawyer/
    │   ├── App.java                    # Main application
    │   ├── controller/
    │   │   └── MainController.java     # UI controller
    │   ├── model/
    │   │   └── CaseData.java           # Case data model
    │   └── service/
    │       ├── AIService.java          # AI integration
    │       └── FileParserService.java  # Document parsing
    └── resources/
        ├── fxml/main-view.fxml         # UI layout
        └── css/styles.css              # Styling
pom.xml                                 # Maven configuration
```

## Customization

- **Languages:** add more in `MainController.initialize()`
- **AI model:** change it in `AIService.callAI()`
- **Theme:** edit `styles.css`

## Security Notes

- Never commit API keys to version control.
- Prefer environment variables or a config file for keys, and add `.env` or `config.properties` to `.gitignore`.
- Use secure key management in production.

## Roadmap

- Voice input and output for arguments
- Case law database integration
- Multi-case management
- Collaboration features
- Advanced document analysis
- Citation generator
- Court filing preparation

## Disclaimer

This application is for educational purposes only. It is not a substitute for professional legal advice. Always consult a qualified attorney for legal matters.

## License

MIT License – free to use and modify.

---

<div align="center">
Built by <a href="https://github.com/NihalMohan9905">Nihal Mohan Kasturi</a>
</div>
