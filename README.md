# 🍳 AI Chef Assistant

An intelligent AI-powered chef assistant that helps you create delicious meals from your available ingredients. Built with LangChain, supports both OpenAI and local Ollama models.

## Features

✅ **Ingredient Analysis** - Tell the chef what ingredients you have  
✅ **Meal Suggestions** - Get personalized meal recommendations  
✅ **Step-by-Step Guidance** - Follow the complete workflow from ingredient to recipe  
✅ **Flexible Cooking Styles** - Choose between strict (consistent) or creative (experimental) recipes  
✅ **Adjustable Details** - Get concise or detailed cooking instructions  
✅ **Memory-Enabled** - Chef remembers your conversation context  
✅ **Dual Model Support** - Use OpenAI (cloud) or Ollama (local)  
✅ **Structured Output** - Recipes in organized JSON format with Pydantic validation  

## Workflow

The AI Chef follows a strict 5-step workflow:

1. **Analyze** - Understand what ingredients you have available
2. **Suggest** - Recommend 3-5 possible meals
3. **Preference** - Ask which meal you'd like to make
4. **Confirm** - Verify your choice and serving size
5. **Recipe** - Provide complete step-by-step recipe

Each step is never skipped, ensuring a thorough and guided cooking experience.

## Project Structure

```
ai-chef-assistant/
├── app.py                 # Main CLI application
├── chef_agent.py          # Chef agent logic and model initialization
├── schemas.py             # Pydantic models for structured output
├── config.py              # Configuration and environment variables
├── utils.py               # Helper functions
├── requirements.txt       # Python dependencies
├── .env.example           # Example environment variables
└── README.md             # This file
```

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- OpenAI API key (for OpenAI model) OR Ollama running locally (for Mistral model)

## Installation

### Step 1: Clone or Download the Project

Navigate to the project directory in your terminal.

### Step 2: Create and Activate Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate it
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Set Up Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Edit `.env` and add your configuration:

```
OPENAI_API_KEY=your_actual_openai_key_here
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=mistral
```

## Running the Application

### Using OpenAI (GPT-4o-mini)

1. Make sure your OpenAI API key is set in `.env`
2. Run the application:

```bash
python app.py
```

3. When prompted, select "OpenAI (gpt-4o-mini)"
4. Choose your cooking preferences (strict/creative, concise/detailed)
5. Start chatting with your AI chef!

### Using Ollama (Local Mistral Model)

#### Step 1: Install and Start Ollama

First, download Ollama from https://ollama.ai

```bash
# After installing, pull the mistral model
ollama pull mistral

# Start the Ollama server (usually starts automatically)
ollama serve
```

#### Step 2: Run the Application

```bash
python app.py
```

3. When prompted, select "Ollama (mistral - local)"
4. Choose your cooking preferences
5. Start chatting with your AI chef!

## Usage Guide

### Example Interaction

```
🍳 Welcome to AI Chef Assistant 🍳

Tell me what ingredients you have available.
(Enter each ingredient on a new line, or type 'done' when finished)

Ingredient 1: chicken
✅ Added: chicken
Ingredient 2: rice
✅ Added: rice
Ingredient 3: garlic
✅ Added: garlic
Ingredient 4: done

👤 You: I have these ingredients available: chicken, rice, and garlic

👨‍🍳 Chef: Wonderful! With chicken, rice, and garlic, you have some fantastic options!
Let me suggest some delicious meals you can make...

[Chef provides suggestions and continues the conversation]
```

### Commands

During a conversation:

- Type normally to chat with the chef
- Type **`reset`** to start a fresh conversation
- Type **`exit`** or **`quit`** to end the session

## Understanding the Code

### Key Components

**`config.py`**
- Loads environment variables from `.env`
- Defines model parameters (temperature, model names)
- Sets temperature thresholds for strict vs creative modes

**`schemas.py`**
- Defines Pydantic models for type-safe responses
- `IngredientStatus` - tracks ingredient availability
- `Meal` - complete recipe structure
- `MealResponse` - list of meal suggestions
- `ChefContext` - conversation state management

**`chef_agent.py`**
- `ChefAgent` class - main agent logic
- Initializes OpenAI or Ollama models
- Manages conversation history
- Implements the 5-step workflow
- Uses LangChain for prompt templates and chains

**`utils.py`**
- Image encoding and validation
- Text formatting helpers
- Step separators for CLI output

**`app.py`**
- CLI interface
- User input handling
- Model selection
- Preference configuration
- Conversation loop

## Temperature Settings Explained

The `temperature` parameter controls how creative or consistent the model is:

- **Low Temperature (0.2)** = STRICT mode
  - More consistent, predictable responses
  - Traditional recipe recommendations
  - Good for learning cooking fundamentals

- **High Temperature (0.8)** = CREATIVE mode
  - More varied, experimental responses
  - Innovative flavor combinations
  - Good for experienced cooks wanting inspiration

## Model Comparison

### OpenAI (gpt-4o-mini)
- **Pros**: Advanced reasoning, better context understanding, works anywhere
- **Cons**: Requires API key, costs per request, internet required
- **Best for**: More complex recipes and nuanced conversations

### Ollama (mistral - local)
- **Pros**: Free, runs locally, no internet needed, privacy-focused
- **Cons**: Requires local setup, less advanced than GPT-4, slower responses
- **Best for**: Quick testing, privacy-conscious users, offline use

## Troubleshooting

### Issue: "OPENAI_API_KEY not found"

**Solution**: 
1. Make sure you have a `.env` file in the project directory
2. Add your actual OpenAI API key to `.env`
3. Run the app again

### Issue: "Ollama connection failed"

**Solution**:
1. Make sure Ollama is installed from https://ollama.ai
2. Run `ollama serve` in a separate terminal
3. Make sure the model is pulled: `ollama pull mistral`
4. Check that OLLAMA_BASE_URL in `.env` is `http://localhost:11434`

### Issue: "ModuleNotFoundError"

**Solution**:
1. Make sure virtual environment is activated
2. Run `pip install -r requirements.txt` again
3. Check Python version: `python --version` (should be 3.8+)

### Issue: Slow responses

**Solution**:
- OpenAI: Check your internet connection
- Ollama: Make sure your computer has enough RAM (8GB+ recommended)
- Both: Reduce max_tokens in config.py if needed

## Learning Resources

### About the Technologies

- **LangChain**: https://python.langchain.com/
- **OpenAI API**: https://platform.openai.com/docs/
- **Ollama**: https://ollama.ai/
- **Pydantic**: https://docs.pydantic.dev/

### About Generative AI Concepts

- Temperature and creativity
- Prompt engineering
- Few-shot vs zero-shot learning
- Structured outputs with schemas
- Conversation memory and state

## Next Steps to Enhance

Potential improvements to explore:

1. **Image Processing**
   - Use vision API to detect ingredients from photos
   - Parse recipe images

2. **Persistence**
   - Save conversations to database
   - Load previous recipes

3. **More Models**
   - Support for Claude, Cohere, LLaMA
   - Model benchmarking

4. **Web Interface**
   - Flask/FastAPI backend
   - React frontend
   - Real-time streaming responses

5. **User Personalization**
   - Dietary restrictions
   - Cuisine preferences
   - Difficulty level

## Project Code Style

This project follows these principles:

- **Beginners-first**: Code is verbose with explanations
- **Well-commented**: Each step is explained with comments
- **Modular**: Concerns separated into different files
- **Pythonic**: Follows PEP 8 conventions
- **Pedagogical**: Designed for learning Gen AI concepts

## License

This is an educational project. Feel free to modify and learn!

## Support

If you encounter issues:

1. Check the Troubleshooting section above
2. Review the comments in the code
3. Make sure all dependencies are installed
4. Verify API keys and model setup

---

Made with ❤️ for learning AI engineering. Happy cooking! 🍽️
