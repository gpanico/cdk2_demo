# Agent guidance

- This repository is a small AWS CDK v2 Python tutorial centered on `app.py`.
- Treat CDK synthesis/deployment as infrastructure operations. Never run `cdk deploy` or change resource destruction/retention behavior without explicit approval; review `RemovalPolicy` carefully.
- Preserve Python/CDK conventions and avoid adding AWS credentials or account-specific values to source.
- No dependency or test manifest is present at the root. Do not claim the app is runnable unless its CDK dependencies are supplied; use `python -m compileall app.py` for syntax-only checks when Python is available.
