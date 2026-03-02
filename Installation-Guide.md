# MAPLE Installation Guide

**Creator: Mahesh Vaijainthymala Krishnamoorthy (Mahesh Vaikri)**

---

## Prerequisites

- **Python**: 3.9+ (recommended: 3.12)
- **OS**: Windows 10/11, macOS 12+, Linux (Ubuntu 20.04+)
- **pip**: 21.0+

---

## Install from PyPI

```bash
# Core installation
pip install maple-oss

# With LLM support (OpenAI, Anthropic)
pip install maple-oss[llm]

# With security features (JWT authentication)
pip install maple-oss[security]

# With performance extras (uvloop, orjson)
pip install maple-oss[performance]

# Everything
pip install maple-oss[all]
```

### Verify Installation

```bash
python -c "
import maple
from maple import Agent, Message, Config, Result
from maple import AutonomousAgent, AutonomousConfig, LLMConfig
from maple import Tool, ToolRegistry, MemoryManager
print(f'MAPLE v{maple.__version__} installed successfully')
"
```

---

## Install from Source

```bash
# Clone the repository
git clone https://github.com/maheshvaikri-code/maple-oss.git
cd maple-oss

# Create virtual environment
python -m venv venv

# Activate
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install in development mode
pip install -e ".[dev,security,llm]"

# Run tests to verify (818 tests)
python -m pytest tests/ -v --tb=short -q
```

---

## Optional Dependencies

| Extra | Packages | Purpose |
|-------|----------|---------|
| `llm` | openai, anthropic | LLM provider support for AutonomousAgent |
| `security` | pyjwt | JWT authentication |
| `performance` | uvloop, orjson | High-performance event loop and serialization |
| `dev` | pytest, black, flake8, mypy, bandit | Development and testing tools |
| `all` | All of the above | Complete installation |

---

## Platform Setup

### Windows
```powershell
# Install Python from python.org (3.12 recommended)
pip install maple-oss[all]

# Verify
python -c "import maple; print(maple.__version__)"
```

### macOS
```bash
# Install Python via Homebrew
brew install python@3.12

# Install MAPLE
pip3 install maple-oss[all]
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install python3.12 python3.12-venv python3-pip

pip install maple-oss[all]
```

---

## Configuration

### Basic Agent Configuration

```python
from maple import Agent, Config

config = Config(
    agent_id="my_agent",
    broker_url="localhost:8080"
)

agent = Agent(config)
agent.start()
```

### Autonomous Agent Configuration

```python
from maple import AutonomousAgent, AutonomousConfig, LLMConfig

config = AutonomousConfig(
    llm=LLMConfig(
        provider="openai",       # or "anthropic"
        model="gpt-4",
        api_key="your-key",      # or set OPENAI_API_KEY env var
        temperature=0.7,
        max_tokens=4096
    ),
    max_reasoning_steps=20,
    working_memory_tokens=8000,
    reflection_frequency=5
)

agent = AutonomousAgent("my_agent", autonomy_config=config)
```

### Environment Variables

```bash
# LLM API keys
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...

# Broker configuration
export MAPLE_BROKER_URL=nats://localhost:4222
```

---

## Verification

### Run Tests
```bash
# All tests (818 tests, ~80% coverage)
python -m pytest tests/ -v --tb=short -q

# With coverage report
python -m pytest tests/ --cov=maple --cov-report=term-missing -q

# Specific test suites
python -m pytest tests/autonomy/ -v    # Autonomy tests
python -m pytest tests/llm/ -v         # LLM provider tests
python -m pytest tests/security/ -v    # Security tests
```

### Quick Functionality Check
```python
from maple import Agent, Config, Message, Result

# Test core functionality
config = Config(agent_id="test", broker_url="localhost:8080")
agent = Agent(config)

msg = Message("TEST", payload={"data": "hello"})
result = Result.ok(42)
assert result.is_ok()
assert result.unwrap() == 42

print("MAPLE is working correctly!")
```

---

## Troubleshooting

### Import Error
```
ImportError: No module named 'maple'
```
**Solution**: Ensure you installed `maple-oss` (not `maple`):
```bash
pip install maple-oss
```

### JWT Tests Fail
```
Failed to generate JWT: 'NoneType' object has no attribute 'encode'
```
**Solution**: Install the security extras:
```bash
pip install maple-oss[security]
```

### LLM Provider Not Found
```
Provider 'openai' not available
```
**Solution**: Install the LLM extras:
```bash
pip install maple-oss[llm]
```

---

## Next Steps

- [[Home]] — Project overview
- [[API Reference]] — Complete API documentation
- [[Autonomous Agent Guide]] — Build autonomous agents
- [Examples](https://github.com/maheshvaikri-code/maple-oss/tree/main/examples) — Working code examples
