# My TRAE Project

This project is a simple command-line chatbot that uses the Google Gemini API to generate responses.

## Features

*   **Interactive Chat:** Have a conversation with a large language model directly from your terminal.
*   **Google Gemini Integration:** Powered by the `gemini-2.5-flash` model.
*   **Easy to Run:** Simple setup and execution.

## Project Structure

```
.
├── .env
├── .gitignore
├── .python-version
├── llm_app.py
├── main.py
├── pyproject.toml
├── README.md
├── requirements.txt
└── uv.lock
```

*   **`llm_app.py`**: The main application file containing the chatbot logic.
*   **`main.py`**: A secondary entry point, currently prints a "Hello" message.
*   **`requirements.txt` / `pyproject.toml`**: Defines the Python dependencies for the project.
*   **`.env`**:  Stores environment variables, such as your `GOOGLE_API_KEY`.
*   **`.python-version`**: Specifies the Python version used in this project (3.13).
*   **`uv.lock`**: A lock file for the `uv` package manager.

## Getting Started

### Prerequisites

*   Python 3.13
*   A Google API key with the Gemini API enabled.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/my-trae-project.git
    cd my-trae-project
    ```

2.  **Create a virtual environment:**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up your environment variables:**
    Create a file named `.env` in the root of the project and add your Google API key:
    ```
    GOOGLE_API_KEY="YOUR_API_KEY"
    ```

### Running the Application

To start the chatbot, run the `llm_app.py` file:

```bash
python llm_app.py
```

You can then start typing your prompts to the chatbot. To exit, type `exit`.

## How it Works

The `llm_app.py` script uses the `google-genai` library to interact with the Gemini API. It loads your API key from the `.env` file, and then enters a loop where it prompts you for input, sends the input to the Gemini model, and prints the response.
