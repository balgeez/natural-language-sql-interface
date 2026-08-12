# Natural Language to SQL Interface

A command-line tool that turns plain-English questions into SQL and runs them against a local SQLite database, using an OpenAI chat model to translate the query.

## What it does
- Reads the schema (`CREATE TABLE` statements) straight out of your SQLite `.db` file.
- Builds a prompt combining that schema with your natural-language question.
- Sends it to `gpt-4o` and extracts the generated SQL from the response.
- Executes the SQL and prints the results.
- Runs as an interactive loop — ask as many questions as you want, type `quit` to exit.

## Setup
```bash
pip install -r requirements.txt
export OPENAI_API_KEY="your-key-here"
```

## Usage
```bash
python natural_language_sql_interface.py path/to/database.db
```
Then type questions like `How many customers are in California?` at the prompt.

## Tech
Python · OpenAI API (`gpt-4o`) · SQLite · `argparse` · `re`
