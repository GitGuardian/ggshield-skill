# ggshield Secret Scanner

A MoltHub skill that wraps [GitGuardian's ggshield](https://github.com/GitGuardian/ggshield) CLI for detecting hardcoded secrets in your code.

## What This Skill Does

Scans your code for 500+ types of hardcoded secrets before they're committed to git:

- AWS Access Keys, GCP Service Accounts, Azure credentials
- API tokens (GitHub, Slack, Stripe, OpenAI, etc.)
- Database passwords and connection strings
- Private encryption keys and certificates
- OAuth tokens and refresh tokens

## Prerequisites

This skill **wraps the ggshield CLI** - it doesn't embed it. Users need:

1. **ggshield installed**:
   ```bash
   pip install ggshield
   # or
   uv add ggshield
   ```

2. **GitGuardian API Key** (free):
   - Sign up at https://dashboard.gitguardian.com
   - Generate an API key in Settings
   - Set environment variable:
   ```bash
   export GITGUARDIAN_API_KEY="your-api-key"
   ```

## Installation

### From MoltHub

```bash
npx molthub@latest install ggshield-scanner
```

### Manual

Clone this repo into your skills directory:
```bash
git clone https://github.com/achillemascia/ggshield-skill.git ~/.moltbot/skills/ggshield-scanner
```

## Commands

| Command | Description |
|---------|-------------|
| `scan-repo <path>` | Scan entire git repository for secrets |
| `scan-file <path>` | Scan a single file |
| `scan-staged` | Scan only staged git changes (fast pre-commit) |
| `install-hooks [type]` | Install git pre-commit or pre-push hook |
| `scan-docker <image>` | Scan Docker image layers for secrets |

## Usage Examples

```
@agent scan-repo .
✅ Repository clean: .

@agent scan-file config.py
❌ Secrets found in config.py:
   - AWS Access Key ID at line 42

@agent scan-staged
✅ Staged changes are clean

@agent install-hooks
✅ Installed pre-commit hook.
From now on, commits with secrets will be blocked.

@agent scan-docker myapp:latest
✅ Docker image myapp:latest is clean
```

## Local Testing

### 1. Set up environment

```bash
cd ggshield-skill

# Install dependencies
uv sync

# Set API key
export GITGUARDIAN_API_KEY="your-api-key"
```

### 2. Test the module imports

```bash
python -c "from ggshield_skill import GGShieldSkill; s = GGShieldSkill(); print(s.name)"
# Output: ggshield
```

### 3. Test scanning

Create a test file with fake secrets:
```bash
mkdir -p test-data
echo 'AWS_KEY="AKIAIOSFODNN7EXAMPLE"' > test-data/secrets.py
echo 'SLACK_TOKEN="xoxb-1234567890-abcdefghij"' >> test-data/secrets.py
```

Run a scan:
```bash
python -c "
import asyncio
from ggshield_skill import GGShieldSkill

async def test():
    skill = GGShieldSkill()
    result = await skill.scan_file('./test-data/secrets.py')
    print(result)

asyncio.run(test())
"
```

### 4. Test all methods

```bash
python -c "
import asyncio
from ggshield_skill import GGShieldSkill

async def test_all():
    s = GGShieldSkill()

    # Test repo scan
    print('=== scan_repo ===')
    print(await s.scan_repo('.'))

    # Test file scan (non-existent - should error gracefully)
    print('\n=== scan_file (missing) ===')
    print(await s.scan_file('/nonexistent.py'))

    # Test staged scan
    print('\n=== scan_staged ===')
    print(await s.scan_staged())

    # Test docker scan (image probably doesn't exist)
    print('\n=== scan_docker ===')
    print(await s.scan_docker('nonexistent:latest'))

asyncio.run(test_all())
"
```

### 5. Run with pytest (optional)

```bash
uv add --dev pytest pytest-asyncio

# Create a simple test
cat > test_skill.py << 'EOF'
import pytest
from ggshield_skill import GGShieldSkill

def test_skill_initialization():
    """
    GIVEN a GGShieldSkill class
    WHEN instantiated
    THEN it should have correct metadata
    """
    skill = GGShieldSkill()
    assert skill.name == "ggshield"
    assert skill.version == "1.0.0"
    assert skill.requires_api_key is True

@pytest.mark.asyncio
async def test_scan_file_not_found():
    """
    GIVEN a non-existent file path
    WHEN scan_file is called
    THEN it should return an error message
    """
    skill = GGShieldSkill()
    result = await skill.scan_file("/nonexistent/file.py")
    assert "File not found" in result
    assert "❌" in result

@pytest.mark.asyncio
async def test_scan_repo_not_found():
    """
    GIVEN a non-existent directory path
    WHEN scan_repo is called
    THEN it should return an error message
    """
    skill = GGShieldSkill()
    result = await skill.scan_repo("/nonexistent/dir")
    assert "Path not found" in result
    assert "❌" in result
EOF

pytest test_skill.py -v
```

## Publishing to MoltHub

### 1. Login to MoltHub

```bash
npx molthub@latest login
```

This opens a browser for GitHub authentication.

### 2. Publish

```bash
npx molthub@latest publish . \
  --slug ggshield-scanner \
  --name "ggshield Secret Scanner" \
  --version 1.0.0 \
  --changelog "Initial release: secret scanning for AI agents"
```

### 3. Verify

```bash
npx molthub@latest search "ggshield"
```

Visit: https://clawdhub.com/skills/ggshield-scanner

## Project Structure

```
ggshield-skill/
├── SKILL.md           # MoltHub metadata + documentation
├── ggshield_skill.py  # Main Python implementation
├── pyproject.toml     # uv/pip dependencies
├── README.md          # This file
├── .gitignore
└── LICENSE            # MIT
```

## How It Works

The skill is a Python class that:

1. **Wraps ggshield CLI** - Calls `ggshield` via subprocess
2. **Handles errors gracefully** - Missing API key, ggshield not installed, file not found
3. **Returns user-friendly messages** - With emoji indicators (✅ ❌ 🔍)
4. **Async methods** - Compatible with async AI agent frameworks

```python
class GGShieldSkill:
    async def scan_repo(self, path: str) -> str: ...
    async def scan_file(self, path: str) -> str: ...
    async def scan_staged(self) -> str: ...
    async def install_hooks(self, hook_type: str = "pre-commit") -> str: ...
    async def scan_docker(self, image: str) -> str: ...
```

## Privacy & Security

- **Local scanning** - ggshield sends only metadata (hashes, not actual secrets) to GitGuardian
- **Enterprise option** - GitGuardian Enterprise supports on-premise scanning with zero data transmission
- See [ggshield privacy docs](https://docs.gitguardian.com/ggshield-docs/) for details

## Related

- [ggshield GitHub](https://github.com/GitGuardian/ggshield)
- [GitGuardian Dashboard](https://dashboard.gitguardian.com)
- [MoltHub Registry](https://clawdhub.com)

## License

MIT
