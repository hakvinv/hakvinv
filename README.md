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

Each entry links to the paper and says in one line why it exists. Most of these are **formal models**: they propose a mechanism and derive what follows from it. Unless an entry mentions data, it is not an empirical test.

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

### Working papers and essays

**Markets and signaling**

- **[Cartel or Creative Destruction?](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-22-cartel-schumpeter.pdf)**\
  High market concentration can mean collusion or a firm that won by innovating, and concentration indices cannot tell the two apart. The paper proposes a spectral diagnostic (eigenvector asymmetry) that can.
- **[Platform Information Laundering](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-14-platform-laundering.pdf)**\
  Spence's signaling theory assumes observers weigh signals carefully. On platforms most observers react instantly and at almost no cost, so cheap likes end up as metrics that look like costly validation.
- **[A Theory of Strategic LARP](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-14-strategic-larp.pdf)**\
  Why can weak founders, applicants or projects imitate strong ones for so long? When observers can check very little, the standard result that the truth eventually comes out no longer holds.
- **[Money or Vibe](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-05-money-or-vibe.pdf)** (essay)\
  Bankers and artists each find the other irrational. The essay models both with a two-asset utility function and argues that the disagreement is built in, not a sign that either side is foolish.

**Platforms and attention**

- **[Instagram Reels Is a TikTok Echo](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-05-reels-echo.pdf)**\
  Reels launched in the same month a US TikTok ban was threatened. The paper treats that timing as rational imitation in a Stackelberg game, in which Instagram's social graph is the only real architectural difference.
- **[The Platform Has a Food Chain. You Are In It.](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-06-platform-food-chain.pdf)**\
  The same roles keep appearing around every creator: sharers, haters, lurkers and drama aggregators. The paper models them as an ecosystem feeding on one attention pool.
- **[The TikTok Peer Review](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-26-tiktok-peer-review.pdf)**\
  Academic review is slow and sequential, while comment sections are fast and parallel. The paper asks how many substantive commenters it would take for comments to reach the depth of a review.
- **[Why a Bad Post Doesn't Tank Your Account](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-post-recovery.pdf)** (essay)\
  It addresses a common creator worry. In this model the algorithm settles its view of a single post within about 90 seconds, so a flop closes one trial and does not damage the whole account.
- **[Tier Lists as Identity Filters](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-27-tier-list-identity.pdf)** (essay)\
  It starts from one TikTok post where most of the replies were about the commenters' own identity, not the ranking. The essay formalizes why tier lists sort the audience more than they sort the topic.

**Behavior**

- **[Burnout Is Not Too Much Work](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-07-burnout-paper.pdf)** · [playground](https://hakvinv.github.io/H.Vosteen-Research-/burnout.html) · essay versions [v1](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-burnout.pdf), [v2](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-06-burnout-v2.pdf), [v3](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-07-burnout-v3.pdf), [v4](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-07-burnout-v4.pdf)\
  If burnout were only too much work, rest would fix it, and often it doesn't. The model combines four mechanisms (friction, drift, hedonic decay and optimal stopping) and ends with a rule for when quitting is the rational move.
- **[Personality Is Not Who You Are. It Is Your Cost Tensor.](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-06-cost-tensor.pdf)**\
  Trait scores assume people behave the same everywhere, which they don't. The paper replaces them with four costs (of being wrong, ignored, categorized or rude), so that changes from one context to another become predictable.
- **[Ghosting Isn't Cowardice. It's Math.](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-ghosting-math.pdf)** (essay)\
  Ending contact is modeled as a game. Whenever staying silent costs less than replying, ghosting is the equilibrium, so the essay looks at incentives and not at character.
- **[ADHD Is Not a Deficit. It's a Different Attractor.](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-adhd-attractor.pdf)** (essay)\
  A theoretical reframing, not a clinical claim. Attention is treated as a dynamical system with several stable states, and ADHD as a different basin rather than something missing.
- **[Why Two Bumble Filters Cut Your Pool by 80 Percent](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-bumble-filters.pdf)** (essay)\
  Filters multiply instead of adding up, so the pool shrinks much faster than intuition expects.

**Science**

- **[Why One Methyl Group Makes a Drug 1000× Stronger](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-04-24-magic-methyl.pdf)** (essay)\
  It explains the "magic methyl" effect in drug design using statistical mechanics. It's where my chemistry minor meets the modeling work.

**Method**

- **[Architecture > Population](https://hakvinv.github.io/H.Vosteen-Research-/papers/2026-05-07-research-program.pdf)**\
  The common thread. Almost every piece above takes something usually read as character or culture and rewrites it as the equilibrium of a mechanism with a threshold. This paper states that method as a research program, including its limits.

All entries, with citations and version history, are at [**H. Vosteen Research →**](https://hakvinv.github.io/H.Vosteen-Research-/)
