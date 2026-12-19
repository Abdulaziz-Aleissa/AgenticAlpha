# AgenticAlpha

Multi-agent financial analysis system built with CrewAI and Python. Specialized agents work together on market research, trading strategy, execution planning, and risk management, with a Streamlit interface in `app/main.py`.

## Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Set your OpenAI API key as an environment variable (never commit it to the repository):

   ```bash
   export OPENAI_API_KEY="your_openai_api_key_here"
   ```

3. Run the application:

   ```bash
   streamlit run app/main.py --server.port 5000 --server.address 0.0.0.0
   ```
