# Matthew Lieb

AI engineer in Austin, TX. I build agent systems that do real engineering work: drive CAD, run simulations, read documents and ship ads.

I lead AI and software at [Subcritical Systems](https://subcritical.com), a nuclear energy startup. Before that I spent three years as a systems engineer on the Sentinel ICBM program at Northrop Grumman. M.S. Data Science and Analytics, Georgia Tech. B.S. Lehigh.

## What I'm building

| Project | What it does | Stack |
| --- | --- | --- |
| **[Brainforest](https://www.brain-forest.ai)** | Turns a brand's website into a batch of finished, on-brand ads for Meta and TikTok, pushes them to the brand's ad account paused, and reads the results back. Live product. | Next.js, Python agent pipeline, Claude, Supabase, Railway |
| **[fusion360-agent](https://github.com/matthewlieb/fusion360-agent)** | Natural language to real Fusion 360 CAD through MCP. Retrieval grounds the specifics, deterministic skills build the geometry, and the agent returns a native drawing and a procurement draft. | Claude Agent SDK, MCP, Agent Skills, Chroma, FastAPI, React |
| **[nx-agent](https://github.com/matthewlieb/nx-agent)** | The Siemens NX counterpart. Takes text, sketches or photos. A separate read-only QA agent re-measures every build against the design intent and forces up to three repairs. | Deep Agents (LangGraph), MCP, FastAPI, React |
| **[Stackd](https://stackdrewards.netlify.app)** | iOS app that tracks credit card benefits from linked bank transactions. A discoverer agent proposes catalog changes, an independent validator checks them, and a human approves. | SwiftUI, Supabase, Claude, Firecrawl, Teller, RevenueCat |
| **[TempoTrove](https://tempotrove.com)** | Music discovery agent that researches your Spotify library and the web, then builds playlists with approval gates before it writes. | Deep Agents, FastAPI, Next.js, pgvector, LangSmith |
| **[Waypoint](https://github.com/matthewlieb/waypoint)** | Self-hosted personal finance dashboard. Connect banks through Plaid, then track net worth, budget and goals. One deploy per person, bank tokens encrypted at rest. | Python, Plaid, Chart.js, Railway |
| **ResearchVault** | Private research assistant for a historian. Claude Vision screened 1,038 archival newspaper pages for about $9, then cited Q&A and research memos run over the saved articles. | Claude, Voyage embeddings, ChromaDB, Streamlit |

## At work

- **ATLAS:** the company's AI engineering knowledge platform. Hybrid retrieval over the engineering corpus, a Deep Agents harness on Claude in AWS GovCloud, and an MCP server that connects it to Claude Code and Claude Desktop.
- **CADI:** an agentic CAD workbench (1,700+ tests) that turns drawings and specs into verified parametric CAD. It built 225 of 228 parts of a 259-component assembly.
- **Simulation automation:** CST Studio and Poisson Superfish wrapped in agent planners, MCP servers and a Slurm cluster. A 280-run optimization saved about two engineer-weeks.
- **Earlier, at Northrop Grumman:** LLM and RAG tools that won an internal hackathon, plus requirements and MBSE on Sentinel.

## Also

- **Brightwater Academy:** an 8-bit school where about 30 characters are independent agents on Claude, OpenAI and local models, each with memory, a schedule and a spend cap.
- **RideScout:** compares Uber, Lyft and robotaxi prices in Austin. Claude reads screenshots of the real quotes and recalibrates the fare model.
- **[Philly Sports Daily](https://phillysportdaily.com):** sports news aggregator with automated short-form video publishing.

## How I work

Python, TypeScript and Swift. Claude Agent SDK, Deep Agents and LangGraph, MCP, RAG and evals. I come from mechanical and systems engineering, so I care about requirements, verification and what happens when the model is wrong: deterministic skills for the hard math, independent checkers, and a human gate before anything irreversible.

## Contact

[Portfolio](https://matthewlieb.github.io) · [LinkedIn](https://linkedin.com/in/matthew-lieb) · matt.lieb@hotmail.com
