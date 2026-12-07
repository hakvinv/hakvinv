# Hakvin Vosteen

I'm an economics student at the University of Bremen building AI systems for higher education and research. I'm interested in what happens after an AI generates an answer: where the information came from, whether a result can be checked, and how useful tools fit into everyday work.

## StudIPilot

<p align="center">
  <img src="images/studipilot-mascot.png" alt="StudIPilot mascot" width="110"><br>
  <img src="images/studipilot-wordmark.png" alt="StudIPilot" width="320">
</p>

**An LLM plugin for AI automation in German higher education.**

University life is scattered across course platforms, lecture slides, email, calendars, and deadlines. StudIPilot is an LLM plugin accessed directly inside an AI assistant, so students can ask questions in the chat instead of searching through each system separately.

The project synchronizes course materials from Stud.IP, indexes documents, and makes them searchable through an MCP gateway. It combines keyword and semantic search, retrieves the relevant source pages, and gives the assistant the information it needs to cite the original material. The same gateway connects university email, calendars, and tasks, making it possible to prepare briefings and find context across different sources.

StudIPilot is built with Python, FastMCP, SQLite, and Railway. Access is protected with OAuth 2.0 and PKCE, with separate permissions for different actions. The public repository is a development snapshot and a starting point for self-hosting; it does not contain my personal data or private app connection.

[**Explore StudIPilot on GitHub →**](https://github.com/hakvinv/studipilot-open-source)

## SuperFlow ML

<p align="center">
  <img src="images/superflow-mascot.png" alt="SuperFlow mascot" width="110"><br>
  <img src="images/superflow-wordmark.png" alt="SuperFlow" width="320">
</p>

**A verification layer for AI-generated proposals.**

AI can generate a promising answer without showing whether the underlying structure holds up. SuperFlow explores a different approach: define the space of candidate structures, check proposals against explicit rules and measurements, and record what survives independent verification. When the available evidence does not settle a claim, the system can abstain instead of forcing a decision.

The project also records checks and decisions in hash-chained, replayable logs, so the reasoning behind a result can be inspected later. SuperFlow is a private research and development project; the repository is not public.

One application is [**T3 QGT: Covariant Softspace Generator near a Complex-RHF Stability Crossing**](https://doi.org/10.5281/zenodo.22975222), a numerical research report whose underlying model structure was identified using SuperFlow. The Zenodo record is public; access to the report is restricted and available on request.

SuperFlow is also used as a checker in a number-theory project on Stepanov's method ([part I](https://doi.org/10.5281/zenodo.24407364) and [part II](https://doi.org/10.5281/zenodo.24557349) on Zenodo, [code](https://github.com/hakvinv/SProof-)). There it confirmed two exact laws blind, returning them as the only formulas passing its gate (the theorems themselves were proved by hand, and one law is still a conjecture in general); what the tool did and did not do is recorded result by result in the repository.

## Papers

Papers published on SSRN and Zenodo, each with a short note on why it exists.

### Preprints on SSRN

- **[The Regulatory Waterbed](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6415318)** · [code](https://github.com/hakvinv/asymmetry-migration)\
  Disclosure rules like the CSRD are meant to close information gaps. This paper asks whether they only move them elsewhere (to processing, supply chains and audit), models that with a graph Laplacian, and compares it with bibliometric data. One timing prediction partly failed, and the paper says so.
- **[The Besserwisser Effect](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6503718)** · [explainer](https://github.com/hakvinv/besserwisser-effect)\
  Why do people who have never built something judge it so confidently? Assuming P ≠ NP, judging an artifact is easy and producing one is hard, so skill at criticism cannot stand in for skill at production.

### Research reports on Zenodo

- **[T3 QGT: Covariant Softspace Generator near a Complex-RHF Stability Crossing](https://doi.org/10.5281/zenodo.22975222)** (restricted, available on request)\
  A numerical study and the first test of whether SuperFlow can find a usable model structure in a real physics problem.
- **Stepanov's method, [part I](https://doi.org/10.5281/zenodo.24407364) and [part II](https://doi.org/10.5281/zenodo.24557349)**\
  Number theory with a built-in check on the tool. The theorems are proved by hand, and SuperFlow had to find the same exact laws blind.

More working papers and essays are on [**H. Vosteen Research →**](https://hakvinv.github.io/H.Vosteen-Research-/)
