# StatSphere

StatSphere is a football analytics and social prediction platform built as a university project. It brings match statistics, simulated predictions, social features and an AI analyst together in one web application.

**Team:** Alejandro Landeros Lopez and Santiago Ferrer Hernandez  
**Course:** Non-relational Databases, ITESO

## Product overview

Football fans often look for match information, statistics and opinions in different places. The idea behind StatSphere is to make that information easier to explore in one place and let users compare predictions with their friends.

The project is designed for football fans who want to follow matches, explore historical data and understand team and player performance. It uses historical matches and demo accounts; it is an academic prototype, not a real-money betting service.

## Main features

- Explore teams, players and match statistics.
- Replay historical matches to simulate a live match experience.
- Create simulated predictions, track results and view a leaderboard.
- Follow other users and interact with their predictions.
- Ask football questions using an AI analyst that returns sources.
- Explore which database and query are used behind each part of the web application.

The dataset covers 34 Bayer Leverkusen matches from the 2023/24 Bundesliga season, with 24 completed matches and 10 available for replay after the default setup. The loader also creates 200 demo users.

## Architecture and technology decisions

The project uses four databases because different features have different data and query needs.

| Technology | What it handles | Why it fits |
| --- | --- | --- |
| Cassandra | Match events, live statistics, odds history and activity | Time-based queries and frequent event writes |
| MongoDB | Users, match details and prediction documents | Flexible documents with related information stored together |
| Dgraph | Follows, recommendations and social relationships | Graph queries for connections between users |
| ChromaDB | Match reports, player profiles and analyst notes | Semantic search and retrieval for AI answers |

The frontend is built with HTML, CSS and JavaScript. A Python REST API built with Falcon connects the application to the databases. Ollama runs the local language model, and Docker Compose helps run the services together.

```mermaid
flowchart TD
    UI[Web application] --> API[Python REST API]
    CLI[Console client] --> API
    API --> CA[Cassandra]
    API --> MO[MongoDB]
    API --> DG[Dgraph]
    API --> CH[ChromaDB]
    API --> OL[Ollama]
    CH -. Retrieved context .-> OL
```

Using several databases adds complexity. The project uses shared IDs across engines and an outbox that retries failed cross-database writes. A match finalizer also updates related data when a replay ends. See the [technical guide](docs/setup.md) for details.

## AI analyst and RAG

The AI analyst uses retrieval-augmented generation (RAG) to answer questions using the project dataset rather than relying only on the language model.

1. Search for relevant passages in ChromaDB.
2. Filter the results using a cosine distance threshold.
3. Send up to six relevant passages to the local Ollama model.
4. Return an answer along with its sources and retrieval distances.

When no passage meets the threshold, the application returns a message saying it could not find the information, without calling the model. The prompt asks the model to cite the supplied passages. This helps limit unsupported answers, but does not guarantee that every answer is correct.

The [RAG check](statsphere/rag_check.py) and [saved answer examples](tests/results/rag_answers.txt) provide a way to explore retrieval quality. A useful next step would be to check answer accuracy and source relevance with a larger set of questions.

## Testing and results

The project includes tests for 42 functional requirements. The saved test report records **42 passed and 0 failed**.

| Area | Evidence |
| --- | --- |
| Functional requirements | [Test results (CSV)](tests/results/results.csv) |
| Automated test report | [JUnit report](tests/results/junit.xml) |
| AI analyst | [RAG answer examples](tests/results/rag_answers.txt) |
| Database queries and performance | [Query evidence](tests/results/evidence.txt) |

These are results saved by the project team, not a new test run or a guarantee of production performance.

## Try the project

The web interface is available at `http://localhost:8085/ui/` after running the local setup. It includes an overview, match center, predictions, social graph and AI analyst. There is also a console client.

To get started:

```bash
git clone https://github.com/Santiago104034/StatSphere.git
cd StatSphere
```

Follow the [installation and technical guide](docs/setup.md) to configure the Python environment, start Docker, load the dataset, run the API and execute the tests.

## Next steps

Ideas for a future version:

- Test the main user flows with football fans and identify confusing steps.
- Improve onboarding and the match exploration experience.
- Measure time to find useful match information and the completion rate of key tasks.
- Evaluate AI answer accuracy, source relevance and response time.
- Improve account security and add access controls before any public deployment.

These are proposed improvements and metrics, not features or results already delivered.

## Limitations and data sources

This project is a local academic prototype. The account flow and service configuration are designed for demonstration, not public deployment. Do not expose the services to the internet or use real personal or payment data. Match replay is based on historical events, not a live feed.

The project uses StatsBomb Open Data and historical odds from football-data.co.uk. See the original source terms before reusing or redistributing the data.

## Team

Developed by Alejandro Landeros Lopez and Santiago Ferrer Hernandez as a team project at ITESO. The work presented here is shared; the repository history and this case study should not be interpreted as proof that one person developed every feature.
