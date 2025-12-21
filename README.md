# GenAI and Agents Course 🚀

A comprehensive, modular course on Generative AI, Language Models, RAG, and Responsible AI practices. Built for GitHub Codespaces with individual lesson notebooks for easy scaling and future expansion.

## Course Structure

This course is organized into **separate lesson notebooks** for flexibility and scalability:

```
📁 Course Files:
├── 00_Setup.ipynb                              (⭐ START HERE - Setup & Overview)
├── Lesson_3_Introduction_to_GenAI.ipynb        (GenAI fundamentals)
├── Lesson_4_Prompting_and_LangChain.ipynb      (Prompt engineering & LangChain)
├── Lesson_5_Introduction_to_RAG.ipynb          (RAG basics)
├── Lesson_6_Advanced_RAG_and_Finetuning.ipynb  (Advanced techniques)
├── Lesson_7_Responsible_AI.ipynb               (Safety & compliance)
├── Lesson_8_Proof_of_Concept.ipynb             (Capstone project)
├── .env.example                                 (API key template)
├── SETUP_GUIDE.md                               (Detailed setup instructions)
├── requirements.txt                             (Python dependencies)
└── README.md                                    (This file)
```

### Key Advantages of This Structure:
- ✅ **Modular Design**: Each lesson is self-contained and independent
- ✅ **Scalable**: Easy to add more lessons in the future
- ✅ **Clear Progression**: Students follow a logical learning path
- ✅ **Parallel Development**: Multiple instructors can work on different lessons
- ✅ **Maintenance**: Update individual lessons without affecting others

## Course Curriculum

### 📚 Lesson 3: Introduction to Generative AI
- What is GenAI and how does it work?
- Understanding Language Models and tokens
- Working with OpenAI and Claude APIs
- Your first API calls

### 📚 Lesson 4: Introduction to Prompting and LangChain
- Prompt engineering best practices
- Specific vs. vague prompts
- Role-based prompting
- Introduction to LangChain framework
- Building composable chains

### 📚 Lesson 5: Introduction to RAG
- What is Retrieval-Augmented Generation?
- Vector databases and embeddings
- Document chunking and retrieval
- Building a Q&A system grounded in facts
- Advantages of RAG

### 📚 Lesson 6: Advanced RAG and Fine-tuning
- Query expansion techniques
- Metadata filtering and re-ranking
- Hierarchical retrieval
- Fine-tuning fundamentals
- Training data preparation (JSONL format)
- Fine-tuning best practices

### 📚 Lesson 7: Responsible AI in Code
- Bias, fairness, and transparency
- Handling hallucinations
- Privacy and data protection
- Input validation and prompt injection prevention
- Content moderation
- Audit logging for compliance
- Practical code patterns

### 📚 Lesson 8: Proof of Concept
- Intelligent Document Q&A System
- Combining all course concepts
- Complete system architecture
- Input validation → Retrieval → Answer → Audit
- Production-ready patterns

## Quick Start

### 1. Prerequisites
- Python 3.8+
- OpenAI API key
- Anthropic API key
- Git (for cloning the repo)

### 2. Setup (5 minutes)

```bash
# Clone the repository
git clone <repository-url>
cd APAC-AISA1

# Copy and configure environment
cp .env.example .env
# Edit .env with your API keys

# Install dependencies
pip install -r requirements.txt

# Start notebook
jupyter notebook GenAI_Agents_Course.ipynb
```

**Or use GitHub Codespaces** (No local setup needed!)
1. Click "Code" on GitHub → "Codespaces" → "Create codespace"
2. The notebook will open automatically
3. Configure .env file with your API keys

### 3. Run the Course
Execute cells in order (1 through 6):
- Setup cells (install packages, configure API keys)
- Lesson 3-8 cells
- Each lesson builds on the previous

## What You'll Learn

✅ How Large Language Models work  
✅ Prompt engineering techniques  
✅ Building with LangChain  
✅ Retrieval-Augmented Generation (RAG)  
✅ Advanced retrieval strategies  
✅ Fine-tuning fundamentals  
✅ Responsible AI and safety patterns  
✅ Building production systems  

## Key Features

🎯 **Hands-on Examples**: Every concept includes runnable code  
📖 **Well-Documented**: Clear comments explaining every step  
🔒 **Security First**: Input validation and responsible AI patterns  
🧪 **Complete PoC**: Production-ready example system  
🚀 **Cloud Ready**: Works perfectly in GitHub Codespaces  
💰 **Cost-Efficient**: ~$0.20 total API costs for full course  

## File Structure

```
APAC-AISA1/
├── GenAI_Agents_Course.ipynb    # Main notebook (all lessons)
├── requirements.txt              # Python dependencies
├── .env.example                  # API key template
├── SETUP_GUIDE.md               # Detailed setup instructions
└── README.md                     # This file
```

## API Models Used

- **OpenAI**: GPT-3.5-turbo (lessons 1, 2, 4, 5, 6)
- **Anthropic**: Claude 3.5 Sonnet (lesson 3)
- **Embeddings**: OpenAI text-embedding-3-small (lesson 5, 8)

## Cost Breakdown

| Component | Estimated Cost |
|-----------|-----------------|
| OpenAI GPT-3.5 calls | ~$0.08 |
| Claude API calls | ~$0.05 |
| Embeddings | ~$0.02 |
| **Total** | **~$0.15** |

Set API spending limits to stay within budget!

## Common Issues & Solutions

### "ModuleNotFoundError"
Run the setup cell first to install dependencies.

### "API authentication failed"
Check your .env file - verify API keys are correct and not revoked.

### "Rate limit exceeded"
Wait a few minutes. Free tier has lower limits. Consider upgrading.

### Notebook not running in VS Code?
Ensure you have the Jupyter extension installed.

See [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed troubleshooting.

## Learning Tips

1. **Read the comments** - They explain the "why" not just the "what"
2. **Modify the code** - Change prompts, parameters, and test edge cases
3. **Experiment** - Try different models, temperatures, and retrieval methods
4. **Take notes** - Document what you learn in each lesson
5. **Complete all lessons** - Each builds on previous concepts

## Next Steps After Course

1. **Extend the PoC**: Add more documents and categories
2. **Deploy**: Create a FastAPI service for your system
3. **Fine-tune**: Train a model on your own domain data
4. **Add features**: Implement feedback loops, caching, or multi-turn conversations
5. **Optimize costs**: Implement prompt caching and embeddings caching
6. **Add UI**: Build a web interface with Streamlit or React

## Useful Resources

- [OpenAI Documentation](https://platform.openai.com/docs)
- [Anthropic Claude API](https://docs.anthropic.com)
- [LangChain Documentation](https://python.langchain.com)
- [Chroma Vector Database](https://www.trychroma.com)
- [LLM Fundamentals Course](https://github.com/run-llm/llm-from-scratch)

## Instructor Notes

- Total lesson time: 3-4 hours
- Recommended pacing: 30-45 minutes per lesson
- Each lesson has working code that students can modify
- Encourage experimentation with different prompts and parameters
- Monitor API costs during class

## Support

Issues or questions?
1. Check the SETUP_GUIDE.md
2. Review the inline code comments
3. Post in course discussion forum
4. Create a GitHub issue with error details

## License

This course material is provided as-is for educational purposes.

---

**Happy Learning! 🎓**

Start with Lesson 3 and progress through Lesson 8 to master GenAI development.
