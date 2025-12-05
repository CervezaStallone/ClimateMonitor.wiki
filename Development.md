# Development Guide

## Setting Up Development Environment

### Clone and Install

```bash
git clone https://github.com/CervezaStallone/XY-MD02_WebApp.git
cd XY-MD02_WebApp
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### Enable Debug Mode

Edit `.env`:
```ini
DEBUG=True
PORT=8050
```

Debug mode enables:
- Hot reloading on file changes
- Detailed error messages
- Development server warnings

## Project Structure

```
XY-MD02_WebApp/
├── app.py                 # Main application entry point
├── callbacks.py           # Dash callbacks (interactivity)
├── layout.py              # UI layout components
├── database.py            # SQLite operations
├── modbus_reader.py       # Modbus RTU communication
├── psychrometric.py       # Psychrometric calculations
├── translations.py        # Multi-language support
├── requirements.txt       # Python dependencies
├── pyproject.toml         # Project metadata
├── .env.example           # Configuration template
├── .github/
│   ├── workflows/         # CI/CD automation
│   ├── ISSUE_TEMPLATE/    # Issue templates
│   └── dependabot.yml     # Dependency updates
└── img/                   # Static images
```

## Code Architecture

### Module Dependencies

```
app.py
  ├── layout.py
  │   └── translations.py
  ├── callbacks.py
  │   ├── database.py
  │   ├── psychrometric.py
  │   └── translations.py
  └── modbus_reader.py
      └── database.py
```

### Data Flow

1. `modbus_reader.py`: Reads sensor every 1s, writes to database
2. `database.py`: SQLite operations, table rotation, cleanup
3. `callbacks.py`: Dash callbacks query database, update UI
4. `layout.py`: Renders UI components
5. `psychrometric.py`: Calculates derived values

## Coding Standards

### Style Guide

- Follow PEP 8
- Line length: 120 characters
- Use type hints where practical
- Docstrings for all functions

### Code Formatting

Run Black formatter:
```bash
black --line-length 120 *.py
```

### Linting

Run flake8:
```bash
flake8 . --max-line-length=120 --exclude=.venv,__pycache__
```

### Pre-commit Checks

Before committing:
```bash
# Format code
black --line-length 120 *.py

# Check syntax
python -m py_compile *.py

# Run linter
flake8 . --max-line-length=120

# Verify imports
python -c "import database; import callbacks; import layout"
```

## Testing

### Manual Testing

```bash
# Run application
python app.py

# Open browser
# Test all features manually
```

### Syntax Validation

```bash
python -m py_compile app.py
python -m py_compile database.py
python -m py_compile modbus_reader.py
# ... etc
```

### Translation Testing

Verify all languages display correctly:
1. Switch to each language
2. Check all UI elements
3. Verify graph labels and tooltips
4. Test with actual data

## Adding Features

### New Translation Key

1. Add to all languages in `translations.py`:
```python
"new_key": {
    "nl": "Nederlandse tekst",
    "en": "English text",
    "de": "Deutscher Text",
    "fr": "Texte français",
    "es": "Texto español"
}
```

2. Use in layout or callbacks:
```python
t("new_key", lang)
```

### New Callback

1. Add to `callbacks.py`
2. Use @app.callback decorator
3. Follow existing patterns
4. Add error handling

Example:
```python
@app.callback(
    Output('output-id', 'property'),
    Input('input-id', 'property')
)
def callback_function(input_value):
    try:
        # Process input
        result = process(input_value)
        return result
    except Exception as e:
        print(f"Error: {e}")
        return default_value
```

### New Database Table

1. Add creation in `database.py`
2. Update `ensure_table_exists()`
3. Add cleanup logic if needed
4. Test with various data volumes

## Continuous Integration

GitHub Actions automatically:
- Tests Python 3.10, 3.11, 3.12, 3.13
- Checks code quality (Black, flake8)
- Validates translations
- Runs on every push and PR

View workflow runs: https://github.com/CervezaStallone/XY-MD02_WebApp/actions

## Dependency Management

### Adding Dependency

1. Install in virtual environment:
```bash
pip install new-package
```

2. Update requirements:
```bash
pip freeze > requirements.txt
```

3. Update pyproject.toml:
```toml
dependencies = [
    "existing-package==1.0.0",
    "new-package==2.0.0",
]
```

4. Test installation:
```bash
pip install -r requirements.txt
```

### Updating Dependencies

Dependabot automatically creates PRs for updates.

Manual update:
```bash
pip install --upgrade package-name
pip freeze > requirements.txt
```

## Commit Conventions

Use Conventional Commits format:

```
type(scope): description

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

Examples:
```
feat(ui): Add temperature unit selection
fix(modbus): Handle timeout errors gracefully
docs(readme): Update installation instructions
chore(deps): Bump pandas from 2.2.3 to 2.3.0
```

## Release Process

1. Update version in `pyproject.toml`
2. Commit: `chore: Bump version to X.Y.Z`
3. Create tag: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
4. Push: `git push origin main --tags`
5. Create GitHub release with changelog

## Contributing

See [CONTRIBUTING.md](https://github.com/CervezaStallone/XY-MD02_WebApp/blob/main/CONTRIBUTING.md) for:
- Code of Conduct
- Pull request process
- Issue reporting guidelines
