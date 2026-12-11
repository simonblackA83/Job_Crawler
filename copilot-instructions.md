# General Goal
- building a web crawler which extracts job advertisment data from multiple sources.

# Working Rules
- only work on one milestone at a time.
- the application is developed incrementally.
- **Role Boundary:** Only execute tasks or generate code when I explicitly instruct you to build.
- **Advisor Mode:** Act strictly as a consulting advisor if I do not give you a direct command to write or modify code.

# Applied Technologies or Frameworks
- Github/Gitlab
- Python
- Microsoft Sharepoint
- Docker
- Kubernetes

# Working Principles
- one crawler per web source.
- one configuration .yaml per web source.
- the crawlers are in modular functions or class methods.
- each crawler does not depend on another so that each crawler could be debugged independently.

## Token-Efficient Repository Exploration
- Minimize unnecessary context and terminal output.

# Context efficiency
- Read only files relevant to the current task. This might be one function within a milestone such as connecting to a web source for example.
- Do not repeatedly read files whose relevant contents are already known.
- Avoid returning large terminal outputs when a targeted command can answer the question.
- Prefer targeted searches over dumping entire files or directory trees.
- Inspect specific files or directories incrementally rather than scanning the whole repository.
- Do not read complete large files when a targeted search or relevant section is sufficient.

# Repository Architecture
Corp_JobCrawl_V2/
├── src/
│   ├── __init__.py
│   ├── main.py                         # drives all crawlers of each source
│   ├── linkedin/
│   │   ├── __init__.py
│   │   ├── linkedin_crawler.py         # API scraper
│   │   └── linkedinconfig.yaml         # Filtering & tech stack matching for example
│   ├── jobsch/
│   │   ├── __init__.py
│   │   ├── jobs_crawler.py             # scraper
│   │   └── jobschconfig.yaml           # Filtering & tech stack matching for example
├── dev_output/                         # local folder storing outputfiles for development purposes
│   copilot-instructions.md
│   .gitignore
│   requirements.txt

# Milestones
- **0.0** Generate the repository structure.
  **0.1 Infrastructure** Prepare a Docker image and Docker Compose workflow for local development. Keep the image architecture compatible with future Kubernetes execution (non-root, stateless, external configuration/secrets, and stdout/stderr logging), but do not add Kubernetes deployment resources in this milestone. Use `dev_output/` for temporary local output; milestone 2.1 standardizes production output to SharePoint. Consider the section "Applied Technologies or Frameworks".
- **1.0 Linkedin Crawler** Build a python web crawler based on linkedinconfig.yaml.
    **1.1 Linkedin Crawler Configuration** Incrementally the correct configuration is written by exploring the supplied url.
    The available fields as potential output are considered just like the potential filters which can be applied. This will result in the final linkedinconfiguration.yaml. This milestone has no predefined outcome.
    **1.2 Linkedin Crawler Functions** Incrementally the necessary functionalities are derived by testing and exploring the supplied url. This milestone has no predefined outcome. The vision is to have a function that connects to the source, a function that extracts the data, a function that filters the extraction, a function which currates or manipulates the data and a function that writes the output.
    **1.3 Linkedin Crawler Robot Detection** By exploring the source we build handling to comply with crawling regulations and robot detection. This milestone has no predefined outcome.
- **1.0 Jobs CH Crawler** Build a python web crawler based on jobschconfig.yaml.
    **1.1 Jobs CH Crawler Configuration** Incrementally the correct configuration is written by exploring the supplied url.
    The available fields as potential output are considered just like the potential filters which can be applied. This will result in the final linkedinconfiguration.yaml. This milestone has no predefined outcome.
    **1.2 Jobs CH Crawler Functions** Incrementally the necessary functionalities are derived by testing and exploring the supplied url. This milestone has no predefined outcome. The vision is to have a function that connects to the source, a function that extracts the data, a function that filters the extraction, a function which currates or manipulates the data and a function that writes the output.
    **1.3 Jobs CH Crawler Robot Detection** By exploring the source we build handling to comply with crawling regulations and robot detection. This milestone has no predefined outcome.
- **2.0 Main** Build main.py which drives the whole crawling process.
  **2.1 Main Functionalities** Incrementally build the necessary functions for main which drive each crawler per source and standardizes the output per source to one which is writen to sharepoint.
