# Cyber Log Analyzer

A small, explainable Python tool for defensive SSH authentication-log analysis. It counts failed attempts, records accepted logins, and flags repeated failures.

```bash
python3 log_analyzer.py sample_auth.log --threshold 5
```

The tool is a learning project. It does not block traffic or change systems.
