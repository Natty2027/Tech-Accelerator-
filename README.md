# Tech Role Accelerator Engine 🚀

App URL: https://ai.studio/apps/02ee6703-3399-42ab-8224-aee43d6afde5

An advanced AI career educator and practical job simulator powered by Google's Gemini API. The Tech Role Accelerator helps users bridge the gap between theoretical knowledge and the actual day-to-day duties of various tech roles (e.g., Data Scientist, Product Manager, Software Engineer).

![Tech Role Accelerator](https://picsum.photos/seed/techrole/800/400?blur=2)

## ✨ Features

*   🎯 **Structured Learning Paths:** Select a target tech role to generate a phased learning path, breaking down foundational concepts, core duties, and advanced techniques.
*   🌐 **Live Job Market Data:** Uses Google Search Grounding to fetch the most current, trending skills and tools companies are asking for *this week*.
*   💻 **Interactive Job Simulator:** Engage in a realistic, scenario-based simulation that mimics actual tasks handled by your chosen role. Submit your approach or code, and receive critical, industry-standard feedback.
*   🎮 **Concept Arcade (Gamified Quizzes):** Test your knowledge with dynamically generated, role-specific multiple-choice quizzes. Get instant feedback and explanations for correct answers.
*   📄 **Resume Tailor:** Paste your current resume and have the AI analyze it against current market trends for your target role, suggesting high-impact improvements.
*   🎙️ **Mock Interview (Audio Enabled):** Practice your interview skills with an AI hiring manager. The AI speaks its questions using Text-to-Speech (TTS), and you can type your responses for real-time evaluation.
*   🖼️ **AI Image Generation:** Automatically generates a high-quality, inspiring digital illustration of your selected role working in a modern tech environment.
*   💾 **Save & Export:** Download your entire learning path, simulator history, resume feedback, and interview transcript as a clean Markdown file.
*   📈 **Progress Tracking:** Automatically saves your session locally so you can pick up where you left off.
*   🎨 **Dynamic, Interactive UI:** Features a dynamic color-shifting and morphing user interface that responds to user interactions (like hover duration) for a highly engaging experience.

## 📸 Screenshots & Examples

### The Learning Path & Simulator
![Simulator](https://picsum.photos/seed/simulator/800/400?blur=2)
*Example Output:* "Phase 1: Foundational Concepts. Core Duties: Cleaning messy SQL databases, building basic dashboards..."

### Concept Arcade
![Concept Arcade](https://picsum.photos/seed/arcade/800/400?blur=2)
*Example Output:* "Question: What is the primary purpose of an A/B test? ... 🎉 Correct! A/B testing helps determine causal impact."

### Resume Tailor
![Resume Tailor](https://picsum.photos/seed/resume/800/400?blur=2)
*Example Output:* "Your experience with Python is great, but you are missing keywords like 'Airflow' and 'dbt'. Rewrite bullet point 2 to include metrics..."

### Mock Interview
![Mock Interview](https://picsum.photos/seed/interview/800/400?blur=2)
*Example Output:* (Audio plays) "Tell me about a time you had to communicate a complex technical concept to a non-technical stakeholder."

## 🛠️ Tech Stack

*   **Frontend Framework:** [React 19](https://react.dev/)
*   **Build Tool:** [Vite](https://vitejs.dev/)
*   **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
*   **AI Integration:** [@google/genai](https://www.npmjs.com/package/@google/genai) (Gemini 3.1 Pro Preview, Gemini 2.5 Flash Image, Gemini 2.5 Flash TTS)
*   **Animations:** [Motion (Framer Motion)](https://motion.dev/)
*   **Icons:** [Lucide React](https://lucide.dev/)
*   **Markdown:** `react-markdown` & `remark-gfm`

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Node.js (v18 or higher recommended)
*   npm or yarn
*   A Google Gemini API Key (Get one from [Google AI Studio](https://aistudio.google.com/))

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/tech-role-accelerator.git
    cd tech-role-accelerator
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    *   Copy the `.env.example` file to a new file named `.env`.
    *   Open `.env` and add your Gemini API key:
    ```env
    GEMINI_API_KEY="your_actual_api_key_here"
    ```

4.  **Start the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:3000`.

## 🧪 Testing and Verification

To ensure the codebase is clean and ready for production, you can run the following built-in scripts:

*   **Linting:** Check for syntax and type errors.
    ```bash
    npm run lint
    ```
*   **Building:** Compile the application for production.
    ```bash
    npm run build
    ```

## 📂 Project Structure

\`\`\`text
├── src/
│   ├── components/
│   │   └── MarkdownRenderer.tsx  # Component for rendering AI markdown output
│   ├── services/
│   │   └── geminiService.ts      # Gemini API initialization and system prompts
│   ├── App.tsx                   # Main application logic and UI components
│   ├── main.tsx                  # React entry point
│   └── index.css                 # Global styles and Tailwind configuration
├── .env.example                  # Example environment variables
├── package.json                  # Project dependencies and scripts
├── vite.config.ts                # Vite configuration
└── README.md                     # Project documentation
\`\`\`

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

Please see the [CONTRIBUTING.md](CONTRIBUTING.md) file for more details on how to get started.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
