# GenAI and Agents Course - Lesson Index

Welcome! This document helps you navigate the course structure and understand how the modular lesson design works.

## 📖 Course Overview

This course is organized into **7 interconnected notebooks** that you should complete in order:

### Learning Path

```
START
  ↓
00_Setup.ipynb
  ↓
Lesson_1_Introduction_to_GenAI.ipynb
  ↓
Lesson_2_Prompting_and_LangChain.ipynb
  ↓
Lesson_3_Introduction_to_RAG.ipynb
  ↓
Lesson_4_Advanced_RAG_and_Finetuning.ipynb
  ↓
Lesson_5_Responsible_AI.ipynb
  ↓
Lesson_6_Proof_of_Concept.ipynb
  ↓
COMPLETION ✅
```

## 📚 Lesson Details

### 00_Setup.ipynb ⭐ START HERE
**Duration:** 5-10 minutes  
**Topics:**
- Install dependencies
- Configure API keys
- Course overview
- Learning tips

**What to Do:**
1. Run the dependency installation cell
2. Run the API key verification cell
3. Read the course overview
4. Move to Lesson 1

---

### Lesson_1_Introduction_to_GenAI.ipynb
**Duration:** 30-45 minutes  
**Prerequisites:** 00_Setup.ipynb  
**Topics:**
- What is Generative AI?
- How language models work
- Understanding tokens and parameters
- Your first API calls with OpenAI
- Using Claude API from Anthropic
- Understanding temperature and randomness

**Key Code Concepts:**
- OpenAI client initialization
- Chat completion API
- Claude messages API
- Parameter tuning (temperature, max_tokens)

**What You'll Build:**
- Call GPT-3.5-turbo for text generation
- Call Claude for comparison
- Experiment with temperature settings

---

### Lesson_2_Prompting_and_LangChain.ipynb
**Duration:** 45-60 minutes  
**Prerequisites:** Lesson 1  
**Topics:**
- Prompt engineering best practices
- Writing effective prompts
- Introduction to LangChain
- Building composable chains
- Prompt templates with variables
- Multi-step reasoning

**Key Code Concepts:**
- ChatPromptTemplate
- LangChain chains (|)
- Reusable prompt structures
- Sequential operations

**What You'll Build:**
- Compare vague vs specific prompts
- Create reusable prompt templates
- Build multi-step chains
- Generate questions and answers automatically

---

### Lesson_3_Introduction_to_RAG.ipynb
**Duration:** 60-75 minutes  
**Prerequisites:** Lesson 2  
**Topics:**
- What is RAG? (Retrieval-Augmented Generation)
- Vector databases and embeddings
- Document chunking strategies
- Similarity search
- Building a fact-grounded Q&A system
- Why RAG solves hallucination problems

**Key Code Concepts:**
- CharacterTextSplitter for document chunking
- OpenAI embeddings
- Chroma vector database
- Retriever interface
- RAG prompt patterns

**What You'll Build:**
- Load and chunk documents
- Create embeddings
- Build a vector store
- Query and retrieve relevant documents
- Generate answers grounded in facts

---

### Lesson_4_Advanced_RAG_and_Finetuning.ipynb
**Duration:** 75-90 minutes  
**Prerequisites:** Lesson 3  
**Topics:**
- Query expansion for better retrieval
- Metadata filtering and re-ranking
- Hierarchical retrieval patterns
- Introduction to fine-tuning
- Training data preparation
- JSONL format for training
- Fine-tuning best practices

**Key Code Concepts:**
- Query expansion prompts
- Metadata-aware filtering
- JSON/JSONL formatting
- Training data structure
- Fine-tuning data validation

**What You'll Build:**
- Expand queries into multiple variations
- Filter documents by metadata
- Create JSONL training data
- Prepare data for fine-tuning job

---

### Lesson_5_Responsible_AI.ipynb
**Duration:** 60-75 minutes  
**Prerequisites:** Lesson 4  
**Topics:**
- Input validation and security
- Preventing prompt injection attacks
- System message guardrails
- Confidence scoring
- Audit logging for compliance
- Privacy and data protection
- Hallucination mitigation

**Key Code Concepts:**
- Input validation functions
- Prompt injection detection
- Guardrail patterns
- Confidence calculation
- Audit log classes
- Risk assessment

**What You'll Build:**
- Validate user inputs
- Detect malicious patterns
- Set up safety guardrails
- Score answer confidence
- Log interactions for audit trail

---

### Lesson_6_Proof_of_Concept.ipynb
**Duration:** 90-120 minutes  
**Prerequisites:** All previous lessons  
**Topics:**
- Complete system architecture
- Integrating all course concepts
- Production-ready patterns
- Testing and validation
- Audit reporting
- Performance optimization
- Real-world application

**What You'll Build:**
The **Intelligent Document Q&A System** combining:
- Document loading and embedding
- Retrieval with guardrails
- Question validation
- Fact-grounded answers
- Confidence scoring
- Audit logging
- System monitoring

**System Features:**
- ✅ Input validation (security)
- ✅ Document retrieval (RAG)
- ✅ Guardrails (responsible AI)
- ✅ Confidence scoring (transparency)
- ✅ Audit logging (compliance)

---

## 🎯 Learning Outcomes

By the end of this course, you'll be able to:

**After Lesson 1:**
- [ ] Explain how language models work
- [ ] Use OpenAI and Claude APIs
- [ ] Understand and adjust model parameters

**After Lesson 2:**
- [ ] Write effective prompts
- [ ] Use LangChain for composable AI
- [ ] Build multi-step reasoning chains

**After Lesson 3:**
- [ ] Implement retrieval-augmented generation
- [ ] Create vector databases
- [ ] Build fact-grounded Q&A systems

**After Lesson 4:**
- [ ] Apply advanced RAG techniques
- [ ] Prepare data for fine-tuning
- [ ] Understand model adaptation

**After Lesson 5:**
- [ ] Build secure AI systems
- [ ] Implement guardrails
- [ ] Monitor for safety and compliance

**After Lesson 6:**
- [ ] Design complete AI systems
- [ ] Integrate all course concepts
- [ ] Deploy production-ready applications

---

## 📝 How to Use This Course

### For Self-Study
1. Start with 00_Setup.ipynb
2. Complete each lesson sequentially
3. Run all code cells
4. Try variations and experiments
5. Take notes on key concepts

### For Classroom Teaching
1. Each lesson is approximately 1 hour
2. Can be delivered as one per session
3. Encourage hands-on coding
4. Students should modify examples
5. Assign small projects between lessons

### For Corporate Training
1. Lessons can be combined (2 per session)
2. Focus on Lesson 6 for practical application
3. Customize examples with internal data
4. Emphasize Lesson 5 (Responsible AI)

---

## 🔄 Course Progression

```
FOUNDATIONS (Lessons 1-2)
├─ Understand LLMs
├─ Learn APIs
├─ Master prompting
└─ Use LangChain

TECHNICAL DEPTH (Lessons 3-4)
├─ Build RAG systems
├─ Advanced retrieval
├─ Model adaptation
└─ Production optimization

PRODUCTION READINESS (Lesson 5)
├─ Security & validation
├─ Compliance & auditing
├─ Responsible practices
└─ System monitoring

INTEGRATION (Lesson 6)
├─ Complete architecture
├─ Real-world application
├─ Testing & validation
└─ Deployment readiness
```

---

## 💡 Tips for Success

1. **Type the code** - Don't copy-paste; understanding comes from practice
2. **Experiment freely** - Change parameters, try different inputs
3. **Complete exercises** - Don't skip hands-on activities
4. **Ask questions** - Use discussion forums or study groups
5. **Review concepts** - Revisit earlier lessons to reinforce learning
6. **Build projects** - Apply knowledge to real problems
7. **Keep notes** - Document insights and discoveries

---

## 📚 Additional Resources

### Official Documentation
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Anthropic Claude Docs](https://docs.anthropic.com)
- [LangChain Documentation](https://python.langchain.com)
- [Chroma Vector DB](https://www.trychroma.com)

### Learning Materials
- Papers with Code: https://paperswithcode.com
- Hugging Face: https://huggingface.co
- GitHub: Search "awesome llm"

### Communities
- r/MachineLearning
- r/LanguageModels
- AI/ML Discord communities
- Twitter AI/ML accounts

---

## 🚀 Next Steps After Course

**Immediate:**
- Review all lessons
- Run code locally
- Experiment with variations

**Short-term:**
- Deploy a Q&A service
- Fine-tune a model
- Implement advanced retrieval

**Medium-term:**
- Build production systems
- Optimize performance
- Add monitoring/alerting

**Long-term:**
- Contribute to open source
- Build AI products
- Pursue specializations

---

## 📞 Support

If you encounter issues:
1. Check SETUP_GUIDE.md
2. Review the error message carefully
3. Check course discussion forum
4. Search previous Q&A
5. Ask with full error details

---

**Happy Learning! 🎓 Welcome to the world of Generative AI! 🚀**
