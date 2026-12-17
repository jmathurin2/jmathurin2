# Jonathan Mathurin

Senior Software Engineer · Applied AI, developer tools and workflow automation

I build tools that help engineers investigate incidents and plan changes across multiple repositories. I’ve spent more than a decade in financial services, working across application development, workflow automation and production support.

At work, I built GitHub Copilot workspaces that help engineers trace a defect from a user interface through backend services and workflow definitions. The agent uses layered instructions to find the relevant references. Engineers can then review which repositories need changes before starting implementation.

## Independent projects

### LifeOS (https://github.com/jmathurin2/lifeos)

How do you let an assistant summarize personal information while keeping the source records read-only? I built a SQLite data layer, a FastAPI service and a web app. Tests check what happens when an assistant invents details or references records it was never given.

Try the demo with synthetic data from the repository root. It runs locally without a GPU.

python3 web/fixture_server.py

### Inference optimization (https://github.com/jmathurin2/inference-optimization)

I built a replay harness to compare local models under realistic workloads. The repository includes benchmark reports, a reproducible test corpus and tests that check which data can appear on the dashboard.

One lesson from running agents locally changed how I evaluate models. A model matched my baseline on 17 checks, yet in live sessions it omitted required tool arguments and the p90 gap between responses rose from 7.1 to 52 seconds. I rolled it back and added checks for tool arguments and destructive actions.

## Tools I use

Python, FastAPI, Java, Spring Boot, React, SQL, Camunda, Docker, Linux, vLLM and llama.cpp.
