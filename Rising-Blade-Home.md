# Welcome to the Rising Blade Wiki

Rising Blade is a sophisticated scraping and monitoring suite designed to aggregate and parse community data from the Rising World ecosystem, including the official forums, Steam Community discussions, and the community-driven Wiki.

## Project Goal
To provide a structured, real-time local knowledge base of the Rising World community, enabling trend analysis, member monitoring, and centralized information access.

## Architecture
This project utilizes a multi-database architecture with SQLite to store:
1.  **Members:** Comprehensive tracking of forum member activity.
2.  **Official Forums:** Relational storage of boards, threads, posts, and conversational history.
3.  **Steam Forum:** Targeted tracking of general discussions, suggestions, and offtopic threads.
4.  **Wiki:** Aggregated content from the Rising World Fandom Wiki via the MediaWiki API.

## How to Get Started
- **Prerequisites:** Ensure you have Python 3.12+ and all dependencies installed via `requirements.txt`.
- **Initialization:** Use the provided `init_*.py` scripts to set up the SQLite database schemas.
- **Scraping:** Execute the `scrape_*.py` scripts to populate and maintain the local data repositories.

## Contributing
We welcome contributions to improve our scraping accuracy, database analysis, or reporting features. Please ensure all modifications follow the existing patterns and maintain the stealth configuration to respect the target platforms.
