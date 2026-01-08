# Scaling Smart: AI Agents for Content Creation

🚀 **Build your first AI agent that multiplies your productivity 10x**

This is the starter kit from the "Scaling Smart" video series. Learn to build autonomous AI agents for content creation, automation, and exponential growth.

## What You'll Build

- ✅ LinkedIn content generator agent
- ✅ Multi-platform content distribution (YouTube, Twitter, Email)
- ✅ Voice input processing pipeline
- ✅ Real-time content approval workflow
- ✅ Analytics dashboard for tracking impact

## Quick Start (5 minutes)

### Prerequisites
- Python 3.10+
- OpenAI API key (or Claude)
- AWS account (optional, for hosting)

### Installation

```bash
git clone https://github.com/BR47777/scaling-smart-ai-agents.git
cd scaling-smart-ai-agents
pip install -r requirements.txt
```

### Run Your First Agent

```bash
python examples/linkedin_generator.py
```

## Project Structure

```
scaling-smart-ai-agents/
├── agents/                # Core AI agent implementations
│   ├── base_agent.py     # Base agent class
│   ├── content_agent.py  # Content generation logic
│   └── orchestrator.py   # Multi-agent coordination
├── examples/              # Ready-to-run examples
│   ├── linkedin_generator.py
│   ├── youtube_script_writer.py
│   └── multi_platform_publisher.py
├── prompts/              # LangChain prompt templates
│   └── content_prompts.py
├── utils/                # Helper functions
│   ├── llm_config.py    # LLM initialization
│   └── validators.py    # Output validation
└── requirements.txt
```

## Core Technologies

- **LangChain**: Agent orchestration and chains
- **FastAPI**: REST API for agent access
- **OpenAI/Claude**: LLM backends
- **Pydantic**: Data validation
- **Python 3.10+**: Core language

## Environment Variables

```bash
OPENAI_API_KEY=your_key_here
CLAUDE_API_KEY=your_key_here  # Optional
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_key
```

## Usage Examples

### Example 1: Generate LinkedIn Posts

```python
from agents.content_agent import LinkedInContentAgent

agent = LinkedInContentAgent()
idea = "AI agents are the future of content creation"
posts = agent.generate_posts(idea, count=3)
for post in posts:
    print(post)
```

### Example 2: Generate YouTube Scripts

```python
from agents.content_agent import YouTubeScriptAgent

agent = YouTubeScriptAgent()
topic = "How to build AI agents with LangChain"
script = agent.generate_script(topic, duration_minutes=15)
print(script)
```

## Video Series

This code accompanies the "Scaling Smart" YouTube series:

1. **Video 1**: How AI Agents Multiplied My Productivity 10x
   - Why autonomous systems > tools
   - Real results from VibeVoice and Bazai Studio
   
2. **Video 2**: From Manual to Autonomous: Building AI Systems
   - Live walkthrough of this code
   - How to deploy to production
   
3. **Video 3**: The Truth About Scaling Content with AI
   - What actually works (with metrics)
   - Common pitfalls to avoid
   
4. **Video 4**: Building Your 2026 Growth System
   - Complete system architecture
   - Month-by-month implementation plan

## Contributing

Build your own agents and share them! This is a community project.

```bash
git checkout -b feature/my-agent
# Build your agent
git push origin feature/my-agent
```

## License

MIT - Build what you want

## Support

- Join the Discord community: [Coming soon]
- Issues: GitHub Issues
- Discussions: GitHub Discussions

## Roadmap

- [ ] Email workflow automation
- [ ] Slack integration
- [ ] Advanced multi-turn conversations
- [ ] Fine-tuning workflows
- [ ] Dashboard UI
- [ ] Cloud deployment templates

---

**Start building. Your 10x growth starts today.**
