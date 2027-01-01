# Contributing

Thank you for improving this learning repository.

## Making a change

1. Fork the repository and create a focused branch.
2. Keep notebook outputs reasonable and remove machine-specific paths.
3. Never commit API keys or `.env` files.
4. Update README or requirements files when setup instructions or dependencies
   change.
5. Open a pull request with a concise description and testing notes.

## Local setup

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Before opening a pull request, verify that notebooks execute or that their
changes are limited to documentation and sample data.
