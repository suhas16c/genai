# GenAI and Agents Course - Setup Guide for Students

## Welcome! 🚀

This guide will help you set up your environment to run the GenAI course notebook on GitHub Codespaces.

## Prerequisites

- GitHub account
- OpenAI API key (https://platform.openai.com/api-keys)
- Anthropic API key (https://console.anthropic.com/)
- Python 3.8+ (pre-installed in Codespaces)

## Quick Start

### 1. Get Your API Keys

**OpenAI:**
- Go to https://platform.openai.com/api-keys
- Create a new API key
- Copy the key (you can only see it once!)

**Anthropic (Claude):**
- Go to https://console.anthropic.com/
- Navigate to API Keys
- Create a new API key
- Copy the key

### 2. Set Up Environment Variables

In GitHub Codespaces or your local environment:

```bash
# Copy the example file
cp .env.example .env

# Edit the .env file and add your API keys
# .env file should look like:
# OPENAI_API_KEY=sk-...
# ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Install Dependencies

The notebook will auto-install required packages when you run the setup cells.

Required packages:
- openai
- langchain
- langchain-community
- langchain-openai
- langchain-anthropic
- chromadb
- python-dotenv
- requests

### 4. Run the Notebook

```bash
# Start Jupyter
jupyter notebook

# Or use VS Code's built-in notebook support
# Open GenAI_Agents_Course.ipynb in VS Code
```

## Important Notes

⚠️ **Security Reminders:**
- Never commit your .env file to Git (it's in .gitignore)
- Never share your API keys
- Monitor API usage to avoid unexpected charges
- Set up spending limits on your OpenAI account

## GitHub Codespaces Specific Steps

1. **Create Codespace:**
   - Go to your repository on GitHub
   - Click "Code" → "Codespaces" → "Create codespace on main"

2. **Wait for setup to complete** (usually 1-2 minutes)

3. **Open the notebook:**
   - Click on `GenAI_Agents_Course.ipynb` in the file explorer
   - Click "Open in Notebook" or "Use Recommended" when prompted

4. **Configure environment:**
   - Terminal: Create and populate the .env file
   ```bash
   touch .env
   # Edit .env with your API keys using VS Code's editor
   ```

5. **Run cells in order:**
   - Start with setup cells (install dependencies, configure API keys)
   - Then run each lesson in sequence

## Troubleshooting

### "openai.error.AuthenticationError"
- Check your OPENAI_API_KEY in .env file
- Verify the key hasn't been revoked
- Ensure there are no leading/trailing spaces

### "Import Error: No module named 'langchain'"
- The setup cell installs packages automatically
- Make sure you've run the first Python cell
- Wait 2-3 minutes for installation to complete

### "Connection timeout"
- Check your internet connection
- API services might be down (check status.openai.com)
- Try again in a few minutes

### Rate limit errors
- Free trial API keys have low limits
- Consider upgrading your OpenAI account
- Wait a few minutes before retrying

## Cost Estimates

API calls made by this course are minimal:
- **OpenAI**: ~$0.01-0.05 for the entire course
- **Anthropic**: ~$0.01-0.05 for the entire course

Total estimated cost: < $0.20 for complete course

Set up spending limits to avoid surprises:
- OpenAI: https://platform.openai.com/account/billing/limits
- Anthropic: Check your console settings

## Getting Help

If you encounter issues:

1. Check the **Troubleshooting** section above
2. Review error messages carefully (they're often helpful!)
3. Search GitHub Issues in the course repository
4. Post in course discussion forum with:
   - Error message (full text)
   - What you were trying to do
   - Steps to reproduce the issue
   - Your OS and Python version

## Learning Path

**Recommended sequence:**
1. Run setup cells
2. Complete Lesson 3 (GenAI Fundamentals)
3. Complete Lesson 4 (Prompting & LangChain)
4. Complete Lesson 5 (RAG Basics)
5. Complete Lesson 6 (Advanced RAG)
6. Complete Lesson 7 (Responsible AI)
7. Complete Lesson 8 (Proof of Concept)

Each lesson builds on previous ones, so complete them in order.

## Next Steps

After completing the course:
1. Experiment with your own documents in the RAG examples
2. Try different prompt styles and temperatures
3. Extend the PoC with additional features
4. Deploy to a web service using FastAPI
5. Fine-tune a model on your own data

Happy learning! 🎓
