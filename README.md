<h1 align="center">Muting (Don) Ma<br>马牧亭</h1>

<p align="center">
  <a href="https://mutingma123.github.io/"><img src="https://mutingma123.github.io/images/profile.jpg" alt="Portrait of Muting (Don) Ma" width="150"></a>
</p>

<p align="center">
  <a href="https://mutingma123.github.io/"><strong>Homepage</strong></a> |
  <a href="CV/Muting_Don_Ma_Academia.pdf"><strong>CV</strong></a> |
  <a href="CV/Muting_Don_Ma_Industry.pdf"><strong>R&eacute;sum&eacute;</strong></a> |
  <a href="https://scholar.google.com/citations?user=Swl-hUcAAAAJ">Google Scholar</a> |
  <a href="https://orcid.org/0000-0003-0409-0974">ORCID</a> |
  <a href="https://linkedin.com/in/mutingma">LinkedIn</a> |
  <a href="https://www.youtube.com/@donma5996/featured">YouTube</a> |
  <a href="mailto:muting.ma@outlook.com">muting.ma@outlook.com</a>
</p>

<p align="center">
  Transportation and operations researcher at the Alabama Center for the Advancement of Artificial Intelligence, The University of Alabama.<br>
  Optimization, traffic safety analytics, and statistical learning for mobility, energy, health care, and AI systems.
</p>

## About

I earned my Ph.D. in civil engineering (transportation) from the University of Louisville and was a postdoctoral research associate at The University of Alabama's Institute of Data and Analytics. I am also completing an M.S. in operations management at Alabama's Culverhouse College of Business.

I study how to make good decisions when time, money, or information is limited. I build optimization and statistical models for these decisions, write the algorithms that solve them, and test them with field data, public records, or simulation. My work falls into five groups.

- **Intersections for autonomous vehicles.** Vehicles reserve their own time and space to cross, so no traffic signal is needed. [DP<sup>2</sup>](https://doi.org/10.1111/itor.70223) decides who crosses when. In the paper's tests, it cut computing time by 91% against an earlier exact method and by 99% against Gurobi, a commercial solver. Two other models plan how each vehicle moves: the [2021 model](https://doi.org/10.1016/j.trip.2021.100312) does not fix arrival times in advance, and the [2023 model](https://doi.org/10.1016/j.trc.2023.104266) maximizes speed. [TRADE](https://github.com/mutingma123/TRADE) compares schedules by the cost of their delay and the expected cost of their collisions.
- **Traffic safety.** Three works cover vehicle tests, intersections, and courts. The first asks when a car that fails a run in an automatic emergency braking test should still pass. The second is IPSV, a radar system that finds near-crashes at intersections without waiting for crash records. The third reviews the evidence on court monitoring, in which observers follow impaired-driving cases, and on where AI could help them.
- **Electric vehicles and charging.** [C2SLM](https://doi.org/10.1016/j.patcog.2025.111984), a statistical model, selects the factors that best predict demand for electric vehicles and forecasts it. Two studies turn to paying for public chargers. One asks which grant terms keep the most stations open for a fixed budget, such as a payment for each year that a station stays open. The other asks how much each partner should pay when several organizations apply for a grant together.
- **Rural health care.** Two studies ask how a regional hub serving rural clinics should plan specialist referrals under disruption: one chooses weekly capacity contracts and triage priorities, and the other decides which specialist appointments to reserve for high-risk referrals on a rolling calendar. A tutorial explains how a rural clinic chooses its services and pays for them.
- **AI systems.** One study decides which AI model handles each task when AI agents pass work to one another, and where a person should review it. Another asks how little testing it takes to pick the best of several options, such as AI models. A third tests whether a detector of state-backed tweets works on a campaign it has never seen.

The project list below gives a date, a description, and links for each work, newest first.

I welcome comments, suggestions, and collaboration. Please [reach out](mailto:muting.ma@outlook.com) if you would like to discuss a research question or a possible partnership.

## Projects

<!-- progress:start 2026-12-31 -->
<!-- The homepage bot writes this list. Changes made here by hand are overwritten. -->

Newest first, updated December 31, 2026.

| Date | Work | Links |
| --- | --- | --- |
| Dec&nbsp;2026 | **Model assignment and human review in AI-agent workflows.** Studies model assignment and human-review policies across AI-agent workflows to limit how far errors travel across handoffs, including a two-stage stochastic integer program whose code was released in November 2026. *Latest:* Extended the model to shared human-review capacity, proved the main propositions, completed the synthetic benchmark suite, finished live experiments on procurement and change management, completed the full paper and online appendix, and submitted them for review. | [code](https://github.com/mutingma123/agent-workflow-review-planning) |
| Dec&nbsp;2026 | **Specialist care for rural referrals.** Two studies plan weekly capacity contracts and rolling-calendar appointment reservations for a regional hub serving rural clinics under disruption. The benchmark task <em>Rural referral continuity</em> asks an AI agent to write a weekly planner. Its proposal was approved in November 2026, and in December a domain reviewer placed the redesigned task in the Lite set of Terminal-Bench-Science, which holds sound tasks that current AI agents already solve. *Latest:* Revised both manuscripts on weekly capacity planning and appointment protection and submitted both for review. | [pull request](https://github.com/harbor-framework/terminal-bench-science/pull/3034) &middot; [task proposal](https://github.com/harbor-framework/terminal-bench-science/discussions/2980) &middot; [benchmark](https://www.terminal-bench-science.ai) |
| Dec&nbsp;2026 | **Joint bids for public electric vehicle charging funds.** Asks how much of the private money each partner should have to pay when several organizations apply together for a public grant, before the agency knows their budgets. *Latest:* Finished the proofs and the tests on public grant records, and submitted a full paper with a supplement and an extended abstract for review. |  |
| Dec&nbsp;2026 | **Test design for automatic emergency braking.** Studies which failed runs a federal braking test can forgive, using 861 published test runs, exact calculations, and simulated fleets. A public comment to the National Highway Traffic Safety Administration summarizes the recommendation. *Latest:* Finished the main analysis, tested the assumptions behind the simulations, integrated the proofs and tables into the manuscript, and submitted the full paper. | [code and data](https://github.com/mutingma123/BrakingTestRules) &middot; [docket](https://www.regulations.gov/docket/NHTSA-2026-2476) |
| Dec&nbsp;2026 | **Grant terms that keep public charging stations open.** Asks which grant terms keep the most charging stations open for a fixed public budget: a bond that the owner loses if a station closes, a payment for each year that it stays open, or a promise to cover losses. *Latest:* Finished the simulations on real station records, tested the main assumptions, and submitted a full paper and an extended abstract for review. |  |
| Dec&nbsp;2026 | **Court monitoring for impaired driving.** A scoping review, in preparation, with a scripted and logged search and screening record: 3,167 unique records, 93 full texts assessed, and 81 reports included. *Latest:* Finished screening and assessing past studies for a literature review, and rewrote the full paper around case outcomes that can be verified. |  |
| Dec&nbsp;2026 | **Detecting tweets from state-backed campaigns.** On an Iranian campaign absent from training, a logistic regression trained on Russian and Bangladeshi campaigns ranked state-backed above ordinary tweets with an AUC of 0.775 when given account-level features, against 0.576 without them (AUC is the chance that a random state-backed tweet scores above a random ordinary one). Open-weight language models reached at most 0.656 from the same metadata. | [data](https://doi.org/10.7910/DVN/NO3I34) |
| Nov&nbsp;2026 | **Clinic service and business model tutorial.** Tutorial 4, <em>Clinic Service and Business Model Development</em>, prepared for the IRHR&ndash;ALAAI Rural Health Transformation Challenge. | [tutorial](https://byang12.github.io/rural-health-challenge/tutorials/tutorial-4.html) |
| Nov&nbsp;2026 | **Finding the best option with the least effort.** Finds how little testing it takes to pick the best of several options with a guaranteed error rate. *Latest:* Revised the full paper with formal proofs, an updated literature review, and a new experiment on choosing among AI language models, and submitted it. |  |
| Oct&nbsp;2026 | **TRADE: intersection scheduling priced by delay and collision cost.** A Python and Gurobi tool that schedules connected and autonomous vehicles through a reservation-based intersection, validates the trajectories, and prices delay and expected collision cost against first-come-first-served, actuated-signal, and all-way-stop control. Version 0.1.0 was released in October 2026. | [code](https://github.com/mutingma123/TRADE) &middot; [Zenodo](https://doi.org/10.5281/zenodo.23347048) |
| Jun&nbsp;2026 | **DP<sup>2</sup>: dynamic programming with dominance pruning.** A Python framework for scheduling connected and autonomous vehicles at a reservation-based intersection. It compares dynamic programming with dominance pruning against the prior dynamic program and against Gurobi. | [code](https://github.com/mutingma123/ITOR_DP2) &middot; [paper](https://doi.org/10.1111/itor.70223) |
| Jun&nbsp;2026 | **The simplex method on a polytope in &#8477;<sup>3</sup>.** An interactive prototype that steps through the simplex method on a linear program in three variables. Each pivot shows the entering variable, the ratio test, and the move to the next vertex of the polytope, next to a 3D view that can be rotated. | [demo](https://mutingma123.github.io/simplex3d/) |
| Dec&nbsp;2025 | **Linear programming on a Platonic octahedron.** Three Jupyter notebooks that connect primal-dual theory, the simplex tableau, and 3D geometry on the octahedron, solved with Gurobi. | [code](https://github.com/mutingma123/LinearProgrammingonaPlatonicOctahedron) |
| Jun&nbsp;2025 | **C2SLM: sparse learning for electric vehicle demand.** An R implementation of the correlation-based clustering-assisted sparse learning model. It selects features on panel data and forecasts electric vehicle market demand, and it grew out of the Alabama Mobility and Power Center project. | [code](https://github.com/mutingma123/C2SLM) &middot; [paper](https://doi.org/10.1016/j.patcog.2025.111984) |
| 2022 | **IPSV: radar-based intersection safety monitoring.** Fuses four 24 GHz Doppler radars, detects conflicts by time to collision, and was field-tested at three Louisville intersections against video (4.8% time-to-collision error, 80% true-positive and 100% true-negative rates). | [report](https://onlinepubs.trb.org/onlinepubs/IDEA/FinalReports/Highway/NCHRP217.pdf) &middot; [TRB page](https://www.trb.org/Main/Blurbs/182844.aspx) |

<!-- progress:end -->

## Publications

Journal articles (\* corresponding author):

- Zhixia Li, **Muting Ma**\*, and Mesut Yavuz. "Reservation-based intersection scheduling using dynamic programming with dominance pruning." *International Transactions in Operational Research*, 34(2), 946–974. Published online June 2026. [[paper](https://doi.org/10.1111/itor.70223)] [[code](https://github.com/mutingma123/ITOR_DP2)]
- **Muting Ma**\*, Mesut Yavuz, Matthew Hudnall, and Qin Wang. "C2SLM: a correlation-based clustering-assisted sparse learning model for electric vehicle market demand forecasting." *Pattern Recognition*, 170, 111984, 2025. [[paper](https://doi.org/10.1016/j.patcog.2025.111984)] [[code](https://github.com/mutingma123/C2SLM)]
- **Muting Ma** and Zhixia Li. "A speed-maximization trajectory optimization model on a reservation-based intersection control system." *Transportation Research Part C: Emerging Technologies*, 154, 104266, 2023. [[paper](https://doi.org/10.1016/j.trc.2023.104266)]
- **Muting Ma** and Zhixia Li. "A time-independent trajectory optimization approach for connected and autonomous vehicles under reservation-based intersection control." *Transportation Research Interdisciplinary Perspectives*, 9, 100312, 2021. [[paper](https://doi.org/10.1016/j.trip.2021.100312)]

Journal manuscripts under review:

- **Muting Ma**\*, James D. Geyer, Jiaqi Gong, and Beichen Yang. "A two-stage stochastic programming model for planning rural specialist referral capacity under disruptions." Submitted to *Socio-Economic Planning Sciences*, December 2026.
- Authors anonymized for review. "Governing AI agent workflows with limited human review." Submitted to *Journal of Management Information Systems*, December 2026.
- Authors anonymized for review. "Optimal sequential three-class acceptance sampling plans for automatic emergency braking under intermittent failures." Submitted to *Journal of Quality Technology*, December 2026.
- Authors anonymized for review. "Setting minimum contributions in joint grants: a robust optimization approach." Submitted to *Journal of the Operational Research Society*, December 2026.
- Authors anonymized for review. "Paying charging stations to stay open: contract terms for public grants." Submitted to *Research in Transportation Economics*, December 2026.
- **Muting Ma**\* and Jiaqi Gong. "Equal effort wastes time: the minimum expected time to find the best option." Revised manuscript under review at *Stochastic Models*, resubmitted November 2026.
- Authors anonymized for review. "TRADE: two-stage biobjective reservation-based intersection analysis of socioeconomic delay and exposure costs for connected and automated vehicles." Under review at *Journal of Intelligent Transportation Systems*, submitted October 2026.

Conference submissions under review:

- Authors anonymized for review. "Reserving specialist appointments for high-risk rural referrals: a two-stage stochastic programming approach." Full paper submitted in December 2026 to the Healthcare Operations Management SIG Day, 2027 INFORMS Manufacturing and Service Operations Management Conference, Banff, Canada, June 2027.
- Authors anonymized for review. "Paying charging stations to stay open: contract terms for public grants." Submitted in December 2026 to the 68th Transportation Research Forum, Kansas City, MO, April 2027.
- Authors anonymized for review. "When a minimum contribution becomes a maximum bid." Submitted in December 2026 to the 2027 INFORMS Manufacturing and Service Operations Management Conference, Banff, Canada, June 2027.

Manuscripts in preparation:

- **Muting Ma** and Jiaqi Gong. "Topology-aware model assignment and human oversight for limiting error cascades in AI-agent workflows." For *Autonomous Agents and Multi-Agent Systems*. [[code](https://github.com/mutingma123/agent-workflow-review-planning)]
- **Muting Ma**\*, Beichen Yang, and Jiaqi Gong. A scoping review of court monitoring for impaired driving and of where AI can assist it.

Technical report and public comment:

- **Muting Ma**. Public comment on repeated runs in emergency braking tests. National Highway Traffic Safety Administration, Docket NHTSA-2026-2476, December 2026. [[docket](https://www.regulations.gov/docket/NHTSA-2026-2476)]
- Zhixia Li and **Muting Ma**. "A real-time proactive intersection safety monitoring and visualization system based on radar sensor data." *NCHRP IDEA Project 217*, Transportation Research Board, 2022. [[report](https://onlinepubs.trb.org/onlinepubs/IDEA/FinalReports/Highway/NCHRP217.pdf)] [[TRB page](https://www.trb.org/Main/Blurbs/182844.aspx)]

Presentations, experience, funded projects, awards, education, and service are listed on the [homepage](https://mutingma123.github.io/).

## Research Bio

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/readme/c2slm-ev-demand-forecasting.png" alt="Correlation-based clustering and sparse learning model for EV demand forecasting" width="100%">
      <strong>EV demand learning.</strong> I build sparse panel-learning and correlation-based clustering models to identify stable electric-vehicle adoption drivers and improve market forecasting.
    </td>
    <td width="50%" valign="top">
      <img src="assets/readme/trip-trajectory-optimization.png" alt="Reservation-based connected and autonomous vehicle trajectory optimization" width="100%">
      <strong>Trajectory optimization.</strong> My doctoral work translates connected and autonomous vehicle intersection conflicts into reservation, scheduling, and trajectory decisions.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/readme/trc-traffic-control.png" alt="Traffic control and network-level performance modeling" width="100%">
      <strong>System efficiency.</strong> I connect local scheduling decisions with queue-theoretic objectives, mixed-integer models, and network-level traffic performance.
    </td>
    <td width="50%" valign="top">
      <img src="assets/readme/ipsv-intersection-safety.png" alt="Intersection safety monitoring and visual analytics" width="100%">
      <strong>Monitoring and risk.</strong> I use sensor fusion, conflict detection, and visual analytics to convert raw mobility data into operational safety priorities.
    </td>
  </tr>
</table>

## Skill Map

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mutingma123.github.io/simplex3d/" title="Open the interactive 3D simplex demo">
        <img src="assets/readme/simplex-polytope-3d.gif" alt="Simplex algorithm traversing the vertices of a convex polytope in 3D" width="90%">
      </a>
      <strong>Deterministic optimization.</strong> Linear systems, polyhedral geometry, simplex search, duality, KKT conditions, and Farkas certificates. The animation climbs the extreme points of a polytope in &#8477;&#179; &mdash; <a href="https://mutingma123.github.io/simplex3d/"><strong>interactive 3D demo &#9654;</strong></a>.
    </td>
    <td width="50%" valign="top">
      <img src="assets/readme/ec660-payoff-heatmap.png" alt="Payoff heatmap for strategic system sensitivity" width="100%">
      <strong>Strategic systems.</strong> Strategic-form, extensive-form, Bayesian, repeated, and auction games help me model coopetition, policy-sensitive adoption, and equilibrium incentives.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/readme/om601-convergence-theorems.png" alt="Monotone convergence, Fatou lemma, and dominated convergence comparison" width="100%">
      <strong>Stochastic modeling and control.</strong> Probability spaces, convergence theorems, stochastic processes, queues, dynamic programming, and Markov decision processes shape my uncertainty analysis.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/readme/om603-cutting-plane-concept.png" alt="Cutting plane concept for integer optimization" width="100%">
      <strong>Integer and combinatorial optimization.</strong> I work with formulation strength, integer hulls, relaxations, branching, branch-and-cut, decomposition, and dominance-pruned computation.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/readme/ban501-gradient-descent.png" alt="Gradient descent visualization for linear regression SSE reduction" width="100%">
      <strong>AI and predictive modeling.</strong> Gradient descent, stochastic gradient descent, backpropagation, supervised learning, representation learning, cross validation, calibration, and error diagnosis guide my machine-learning implementation work.
    </td>
  </tr>
</table>