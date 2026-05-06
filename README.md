# Awesome Urban Emergence [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of theories, methods, tools, datasets, and learning resources for understanding **cross-scale transmission mechanisms in urban behavioral systems** — how micro-level individual behaviors generate and sustain macro-level spatial structures through meso-level interaction networks.

**Scope**: This list covers the intersection of time geography, social network theory, complex systems, agent-based modeling, and causal emergence as applied to urban mobility and behavior. Contributions welcome!

---

## Contents

- [Papers](#papers)
  - [Scale Theory & Cross-Scale Transmission](#scale-theory--cross-scale-transmission)
  - [Time Geography & Activity-Based Models](#time-geography--activity-based-models)
  - [Social Interaction & Social Network Theory](#social-interaction--social-network-theory)
  - [Urban Economics & Innovation Diffusion](#urban-economics--innovation-diffusion)
  - [Complex Systems & Collective Dynamics](#complex-systems--collective-dynamics)
  - [Urban Scaling & City Science](#urban-scaling--city-science)
  - [Nonlinear Dynamics & Systems Theory](#nonlinear-dynamics--systems-theory)
  - [Complex Networks & Network Dynamics](#complex-networks--network-dynamics)
  - [Agent-Based Modeling & Multi-Agent Systems](#agent-based-modeling--multi-agent-systems)
  - [LLM-Based Agents & Generative Simulation](#llm-based-agents--generative-simulation)
  - [Causal Emergence & Effective Information](#causal-emergence--effective-information)
  - [Neural ODE & Physics-Informed Learning](#neural-ode--physics-informed-learning)
  - [Human Mobility & Spatial Behavior](#human-mobility--spatial-behavior)
- [Books](#books)
- [Software & Code](#software--code)
- [Open Datasets](#open-datasets)
- [Online Courses & Tutorials](#online-courses--tutorials)
- [Key Concepts Glossary](#key-concepts-glossary)
- [Related Lists](#related-lists)

---

## Papers

### Scale Theory & Cross-Scale Transmission

How do macro-level patterns arise from micro-level interactions? This section collects foundational works on emergence, hierarchy, and the epistemology of scale in both natural and social systems.

- [More Is Different](https://doi.org/10.1126/science.177.4047.393) - Anderson, P. W. (1972). *Science*. Foundational argument that each level of organization requires fundamentally new laws, not mere extrapolation from lower levels.
- [The Architecture of Complexity](https://doi.org/10.1007/978-1-4899-0718-9_31) - Simon, H. A. (1962). Introduces near-decomposability: complex systems are built from stable subsystems with weak inter-module coupling.
- [Order out of Chaos](https://doi.org/10.1063/1.2813716) - Prigogine, I. & Stengers, I. (1984). Shows how dissipative structures arise far from equilibrium, providing a thermodynamic basis for self-organization.
- [Synergetics](https://doi.org/10.1016/S0378-4363(84)80007-8) - Haken, H. (1984). Formalizes how slow-changing order parameters enslave fast micro variables near phase transitions.
- [The limits to scale? Methodological reflections on scalar structuration](https://doi.org/10.1191/030913201682688959) - Brenner, N. (2001). *Progress in Human Geography*. Argues that scales are socially constructed through political-economic processes, not pre-given containers.
- [Contours of a Spatialized Politics: Homeless Vehicles and the Production of Geographical Scale](https://doi.org/10.2307/466434) - Smith, N. (1992). *Social Text*. Demonstrates how scale itself is politically produced and contested.
- [Human geography without scale](https://doi.org/10.1111/j.1475-5661.2005.00180.x) - Marston, S. A. et al. (2005). *TIBG*. Provocative flat-ontology alternative that challenges hierarchical scalar thinking.
- [Theorizing Sociospatial Relations](https://doi.org/10.1068/d9107) - Jessop, B. et al. (2008). *Environment and Planning D*. Realist synthesis — scales are constructed yet possess real causal efficacy.
- [The Modifiable Areal Unit Problem](https://catalogue.nla.gov.au/Record/2288710) - Openshaw, S. (1984). Geo Books. Demonstrates how spatial aggregation choices fundamentally alter statistical results.
- [Ecological Correlations and the Behavior of Individuals](https://doi.org/10.2307/2087176) - Robinson, W. S. (1950). *ASR*. Classic demonstration that aggregate-level correlations cannot be attributed to individuals.
- [Emergence: Contemporary Readings in Philosophy and Science](https://doi.org/10.7551/mitpress/9780262026215.001.0001) - Bedau, M. A. & Humphreys, P. (2008). MIT Press. Comprehensive anthology spanning philosophy, physics, and biology perspectives on emergence.
- [Simplifying complexity: A review of complexity theory](https://doi.org/10.1016/S0016-7185(00)00035-X) - Manson, S. M. (2001). *Geoforum*. Accessible review distinguishing algorithmic, deterministic, and aggregate complexity for geographers.

### Time Geography & Activity-Based Models

Individual behavior unfolds under space-time constraints. This section covers frameworks that model how people allocate time across activities, travel, and interactions within physical and virtual environments.

- [What about people in regional science?](https://doi.org/10.1111/j.1435-5597.1970.tb01464.x) - Hägerstrand, T. (1970). *Papers in Regional Science*. Founding work introducing space-time paths, prisms, and capability/coupling/authority constraints.
- [Innovation Diffusion as a Spatial Process](https://press.uchicago.edu/ucp/books/book/chicago/I/bo5965698.html) - Hägerstrand, T. (1953/1973). Univ. of Chicago Press. Pioneering Monte Carlo simulation of spatial diffusion through contact networks.
- [A Measurement Theory for Time Geography](https://doi.org/10.1111/j.1538-4632.2005.00575.x) - Miller, H. J. (2005). *Geographical Analysis*. Formalizes potential path space and space-time prisms as measurable geometric objects.
- [A GIS-based time-geographic approach](https://doi.org/10.1016/j.jtrangeo.2008.11.012) - Shaw, S.-L. & Yu, H. (2009). *J. Transport Geography*. Extends time geography into hybrid physical-virtual activity spaces.
- [Understanding the New Human Dynamics in Smart Spaces](https://doi.org/10.1080/24694452.2019.1631145) - Shaw, S.-L. & Sui, D. (2020). *Annals of the AAG*. Updates time geography for the era of ubiquitous sensing and ICT-mediated interaction.
- [Activity-based approaches to travel analysis](https://doi.org/10.1080/01441649208716826) - Axhausen, K. W. & Gärling, T. (1992). *Transport Reviews*. Foundational review establishing activities (not trips) as the unit of analysis.
- [Discrete choice analysis: Theory and application to travel demand](https://mitpress.mit.edu/9780262022170/) - Ben-Akiva, M. E. & Lerman, S. R. (1985). MIT Press. Standard reference for random utility models underlying modern activity-based models.
- [The Uncertain Geographic Context Problem](https://doi.org/10.1080/00045608.2012.687349) - Kwan, M.-P. (2012). *Annals of the AAG*. Shows that arbitrary spatial context definitions can invalidate exposure and health studies.
- [Geographies of Mobility](https://doi.org/10.1080/24694452.2015.1123067) - Kwan, M.-P. & Schwanen, T. (2016). *Annals of the AAG*. Rethinks mobility as socially differentiated and politically contested.
- [Wayfinding Behavior: Cognitive Mapping and Other Spatial Processes](https://www.press.jhu.edu/books/title/1769/wayfinding-behavior) - Golledge, R. G. (1999). Johns Hopkins Univ. Press. Synthesizes cognitive approaches to spatial navigation and decision-making.
- [Effects of Urban Spatial Structure on Individual Behavior](https://doi.org/10.2307/143224) - Horton, F. E. & Reynolds, D. R. (1971). *Economic Geography*. Early empirical work defining "activity space" as individual spatial footprint.
- [A Computer Movie Simulating Urban Growth in the Detroit Region](https://doi.org/10.2307/143141) - Tobler, W. R. (1970). *Economic Geography*. Articulates the first law of geography: near things are more related than distant things.
- [Geographically weighted regression](https://doi.org/10.1002/0470868554) - Fotheringham, A. S. et al. (2002). Wiley. Allows regression coefficients to vary spatially, revealing local process heterogeneity.
- [Multiscale Geographically Weighted Regression (MGWR)](https://doi.org/10.1080/24694452.2017.1352480) - Fotheringham, A. S. et al. (2017). *Annals of the AAG*. Extends GWR to let each covariate operate at its own spatial scale.

### Social Interaction & Social Network Theory

Micro-level face-to-face encounters aggregate into meso-level network structures that channel information, norms, and behaviors. This section spans from interaction ritual theory to formal network analysis.

- [The sociology of Georg Simmel](https://archive.org/details/sociologyofgeorg00simm) - Simmel, G. (1964). Free Press. Foundational analysis of social forms — how dyads, triads, and group size shape interaction dynamics.
- [Mind, Self, and Society](https://press.uchicago.edu/ucp/books/book/chicago/M/bo20099389.html) - Mead, G. H. (1934/2015). Univ. of Chicago Press. Origin of symbolic interactionism — self emerges through social communication.
- [Interaction Ritual: Essays on Face-to-Face Behavior](https://doi.org/10.4324/9780203788387) - Goffman, E. (1967/1982). Pantheon. Micro-sociology of face-work, frames, and situated encounters.
- [The Interaction Order](https://doi.org/10.2307/2095141) - Goffman, E. (1983). *ASR*. Demonstrates how macro social order is maintained through structured micro interaction.
- [Interaction Ritual Chains](https://doi.org/10.2307/j.ctt13x0rs3) - Collins, R. (2004/2014). Princeton Univ. Press. Models how emotional energy accumulates across chained encounters to produce stratification.
- [Social Behavior as Exchange](https://doi.org/10.1086/222355) - Homans, G. C. (1958). *AJS*. Recasts social interaction as reward-cost exchange, enabling formal micro–macro linkage.
- [Exchange and Power in Social Life](https://doi.org/10.4324/9780203792643) - Blau, P. M. (1964/2017). Routledge. Shows how dyadic exchange generates macro power structures and institutional norms.
- [The Strength of Weak Ties](https://doi.org/10.1086/225469) - Granovetter, M. S. (1973). *AJS*. Weak ties bridge communities, enabling novel information flow across structural gaps.
- [Threshold Models of Collective Behavior](https://doi.org/10.1086/226707) - Granovetter, M. (1978). *AJS*. Formalizes how heterogeneous individual thresholds generate cascade dynamics.
- [Economic Action and Social Structure: The Problem of Embeddedness](https://doi.org/10.1086/228311) - Granovetter, M. (1985). *AJS*. Economic behavior is embedded in ongoing social network relations, not atomistic.
- [Structural equivalence of individuals in social networks](https://doi.org/10.1080/0022250X.1971.9989788) - Lorrain, F. & White, H. C. (1971). *J. Math. Sociology*. Introduces blockmodeling — grouping actors by equivalent network positions.
- [Structural Holes: The Social Structure of Competition](https://www.hup.harvard.edu/books/9780674843714) - Burt, R. S. (1992/2010). Harvard Univ. Press. Actors bridging disconnected groups gain information and control advantages.
- [Social Capital in the Creation of Human Capital](https://doi.org/10.1086/228943) - Coleman, J. S. (1988). *AJS*. Shows how network closure and shared norms create social capital as a collective resource.
- [Foundations of Social Theory](https://www.hup.harvard.edu/books/9780674312265) - Coleman, J. S. (1990/2000). Harvard Univ. Press. Systematic micro-to-macro theory via rational action within social structures.
- [Forms of Capital](https://doi.org/10.1002/9780470755679.ch15) - Bourdieu, P. (1986/2021). Distinguishes economic, cultural, and social capital; introduces field and habitus.
- [Making Democracy Work](https://press.princeton.edu/books/paperback/9780691037387/making-democracy-work) - Putnam, R. D. (1993). Princeton Univ. Press. Empirical demonstration that civic social capital explains institutional performance differences.
- [Bowling Alone](https://www.simonandschuster.com/books/Bowling-Alone/Robert-D-Putnam/9780743203043) - Putnam, R. D. (2000). Simon & Schuster. Documents decline of American associational life; distinguishes bonding vs. bridging capital.
- [Social Capital: A Theory of Social Structure and Action](https://doi.org/10.1017/CBO9780511815447) - Lin, N. (2001). Cambridge Univ. Press. Network-based theory of social resources accessed through ties.
- [Social Network Analysis: Methods and Applications](https://doi.org/10.1017/CBO9780511815478) - Wasserman, S. & Faust, K. (1994). Cambridge Univ. Press. Definitive methods textbook covering graph theory, centrality, and statistical models.
- [Complex Contagions and the Weakness of Long Ties](https://doi.org/10.1086/521848) - Centola, D. & Macy, M. (2007). *AJS*. Shows that behaviors requiring social reinforcement spread differently from simple information.
- [The Spread of Obesity in a Large Social Network over 32 Years](https://doi.org/10.1056/NEJMsa066082) - Christakis, N. A. & Fowler, J. H. (2007). *NEJM*. Empirical evidence of health behavior cascading through social ties up to three degrees.

### Urban Economics & Innovation Diffusion

Cities exist because proximity lowers interaction costs. This section covers agglomeration theory, spatial equilibrium models, and the mechanisms by which innovations diffuse through urban hierarchies.

- [Principles of Economics](https://doi.org/10.1057/9781137375261) - Marshall, A. (1890/2013). First systematic treatment of industrial districts, knowledge spillovers, and agglomeration externalities.
- [Location and Land Use](https://doi.org/10.4159/harvard.9780674730854) - Alonso, W. (1964). Harvard Univ. Press. Establishes the bid-rent model and monocentric city framework.
- [Cities and Housing](https://press.uchicago.edu/ucp/books/book/chicago/C/bo5951660.html) - Muth, R. F. (1969/1975). Univ. of Chicago Press. Formal treatment of residential density gradients and housing markets.
- [Studies in the Structure of the Urban Economy](https://www.press.jhu.edu/books/title/7643) - Mills, E. S. (1972). Johns Hopkins Press. Extends monocentric model with production sectors and commuting costs.
- [The Spatial Economy: Cities, Regions, and International Trade](https://mitpress.mit.edu/9780262561471/) - Fujita, M., Krugman, P. R. & Venables, A. (1999). MIT Press. Core text of New Economic Geography — transport costs + increasing returns → spatial concentration.
- [Micro-foundations of urban agglomeration economies](https://doi.org/10.1016/S1574-0080(04)80005-1) - Duranton, G. & Puga, D. (2004). Decomposes agglomeration into sharing, matching, and learning mechanisms.
- [Diffusion of Innovations](https://www.simonandschuster.com/books/Diffusion-of-Innovations-5th-Edition/Everett-M-Rogers/9780743222099) - Rogers, E. M. (1962/2003). 5th ed. Free Press. Classic S-curve framework with adopter categories and communication channels.
- [A New Product Growth for Model Consumer Durables](https://doi.org/10.1287/mnsc.15.5.215) - Bass, F. M. (1969). *Management Science*. Separates external (advertising) from internal (word-of-mouth) influence in diffusion.
- [An Evolutionary Theory of Urban Systems](https://doi.org/10.1007/978-981-10-7799-9_1) - Pumain, D. (2018). Models hierarchical innovation diffusion through systems of cities over centuries.
- [Alternative Explanations of Hierarchical Differentiation in Urban Systems](https://doi.org/10.1007/1-4020-4127-6_8) - Pumain, D. (2006). Tests competing hypotheses for persistent city-size hierarchies.
- [Theoretical Principles in Interurban Simulation Models](https://doi.org/10.1068/a45620) - Pumain, D. & Sanders, L. (2013). *Environment and Planning A*. Synthesizes principles for multi-level urban system simulation.
- [Competing Technologies, Increasing Returns, and Lock-In](https://doi.org/10.2307/2234208) - Arthur, W. B. (1989). *The Economic Journal*. Shows how positive feedback produces path dependence and technological lock-in.

### Complex Systems & Collective Dynamics

How do populations of bounded-rational agents produce statistical regularities, phase transitions, and collective motion? This section covers opinion dynamics, pedestrian models, and social physics.

- [A treatise on man and the development of his faculties](https://archive.org/details/treatiseonmandev00quet) - Quetelet, A. (1835/1969). First application of statistical regularities to social phenomena — the "average man" concept.
- [Suicide: A Study in Sociology](https://doi.org/10.4324/9780203994320) - Durkheim, É. (1897/2002). Demonstrates macro-level statistical regularity emerging from individual acts, founding sociological method.
- [The Statistical Description of Polarization Phenomena in Society](https://doi.org/10.1111/j.2044-8317.1971.tb00470.x) - Weidlich, W. (1971). *BJMSP*. Applies master equations from physics to model social opinion phase transitions.
- [Sociophysics: A Physicist's Modeling of Psycho-Political Phenomena](https://doi.org/10.1007/978-1-4614-2032-3) - Galam, S. (2012). Springer. Systematic treatment of majority-rule models, contrarian behavior, and opinion tipping points.
- [Sociophysics simulations](https://doi.org/10.1109/MCISE.2003.1196310) - Stauffer, D. (2003). *Computing in Science & Engineering*. Accessible overview of computational approaches to Ising-type social models.
- [Dynamic models of segregation](https://doi.org/10.1080/0022250X.1971.9989794) - Schelling, T. C. (1971). *J. Math. Sociology*. Classic demonstration: mild individual preferences → extreme macro segregation.
- [Reaching a Consensus](https://doi.org/10.1080/01621459.1974.10480137) - DeGroot, M. H. (1974). *JASA*. Weighted-averaging opinion dynamics converging to consensus under connectivity conditions.
- [A model for spatial conflict (Voter model)](https://doi.org/10.1093/biomet/60.3.581) - Clifford, P. & Sudbury, A. (1973). *Biometrika*. Minimal stochastic model of opinion copying on lattices.
- [Opinion Evolution in Closed Community (Sznajd model)](https://doi.org/10.1142/S0129183100000936) - Sznajd-Weron, K. & Sznajd, J. (2000). *IJMPC*. Social validation principle — aligned pairs convince neighbors.
- [Mixing beliefs among interacting agents (Deffuant model)](https://doi.org/10.1142/S0219525900000078) - Deffuant, G. et al. (2000). *Advances in Complex Systems*. Bounded-confidence dynamics with pairwise continuous opinion adjustment.
- [Opinion dynamics and bounded confidence models](https://www.jasss.org/5/3/2.html) - Hegselmann, R. K. (2002). *JASSS*. Synchronous bounded-confidence model showing clustering and polarization.
- [Flocks, herds and schools: A distributed behavioral model](https://doi.org/10.1145/37401.37406) - Reynolds, C. W. (1987). *SIGGRAPH*. Three local rules (separation, alignment, cohesion) generate realistic collective motion.
- [Novel Type of Phase Transition in a System of Self-Driven Particles](https://doi.org/10.1103/PhysRevLett.75.1226) - Vicsek, T. et al. (1995). *PRL*. Minimal model showing order–disorder phase transition in collective motion.
- [Social force model for pedestrian dynamics](https://doi.org/10.1103/PhysRevE.51.4282) - Helbing, D. & Molnár, P. (1995). *Physical Review E*. Models pedestrian movement as driven by social forces — foundation of crowd simulation.
- [Prospect Theory: An Analysis of Decision under Risk](https://doi.org/10.2307/1914185) - Kahneman, D. & Tversky, A. (1979). *Econometrica*. Demonstrates systematic deviations from expected utility — loss aversion, probability weighting.
- [A Behavioral Model of Rational Choice](https://doi.org/10.2307/1884852) - Simon, H. A. (1955). *QJE*. Introduces bounded rationality — agents satisfice rather than optimize.

### Urban Scaling & City Science

Cities exhibit systematic statistical regularities that scale with population. This section covers scaling laws, fractal geometry, and synthetic theories of cities as complex adaptive systems.

- [The Death and Life of Great American Cities](https://www.penguinrandomhouse.com/books/86058/the-death-and-life-of-great-american-cities-by-jane-jacobs/) - Jacobs, J. (1961). Argues cities thrive through fine-grained diversity and bottom-up self-organization, not top-down planning.
- [Cities and Complexity](https://mitpress.mit.edu/9780262524797/) - Batty, M. (2005). MIT Press. Applies CA, ABM, and fractal analysis to show cities as emergent complex systems.
- [The New Science of Cities](https://mitpress.mit.edu/9780262019521/) - Batty, M. (2013). MIT Press. Reconceives cities primarily as networks of flows rather than locations.
- [Fractal Cities: A Geometry of Form and Function](https://www.elsevier.com/books/fractal-cities/batty/978-0-12-455570-9) - Batty, M. & Longley, P. A. (1994). Academic Press. Demonstrates fractal regularity in urban morphology across scales.
- [The Fractal Geometry of Nature](https://doi.org/10.1119/1.13295) - Mandelbrot, B. B. (1982). W.H. Freeman. Foundational work on self-similar structures in natural and built environments.
- [Growth, innovation, scaling, and the pace of life in cities](https://doi.org/10.1073/pnas.0610172104) - Bettencourt, L. M. A. et al. (2007). *PNAS*. Establishes universal superlinear scaling of socioeconomic outputs with city population.
- [Introduction to Urban Science](https://doi.org/10.7551/mitpress/13909.001.0001) - Bettencourt, L. M. A. (2021). MIT Press. Integrates scaling, networks, and information theory into a unified urban science framework.
- [Self-Organization and the City](https://doi.org/10.1007/978-3-662-04099-7) - Portugali, J. (2000). Springer. Applies synergetics and information theory to urban pattern formation.
- [Complexity, Cognition and the City](https://doi.org/10.1007/978-3-642-19451-1) - Portugali, J. (2011). Springer. Extends synergetic city theory with cognitive agents and information-based self-organization.
- [For Space](https://uk.sagepub.com/en-gb/eur/for-space/book227109) - Massey, D. B. (2005). SAGE. Reconceptualizes space as the product of ongoing interrelations, multiplicity, and becoming.
- [Cities: Reimagining the Urban](https://www.wiley.com/en-gb/Cities%3A+Reimagining+the+Urban-p-9780745624143) - Amin, A. & Thrift, N. J. (2002). Polity. Theorizes cities as rhythmic assemblages of flows, networks, and encounters.
- [Spatial Networks](https://doi.org/10.1016/j.physrep.2010.11.002) - Barthélemy, M. (2011). *Physics Reports*. Comprehensive review of networks embedded in physical space — planar graphs, transportation.
- [Emergence of network features from multiplexity](https://doi.org/10.1038/srep01344) - Cardillo, A. et al. (2013). *Scientific Reports*. Shows how coupling multiple network layers produces emergent structural properties.
- [Cities and Regions as Self-Organizing Systems](https://doi.org/10.4324/9780203990018) - Allen, P. M. (1997/2012). Routledge. Dissipative-structure models of urban evolution driven by innovation and selection.

### Nonlinear Dynamics & Systems Theory

Continuous dynamical systems, feedback loops, and bifurcations provide the mathematical language for modeling urban transitions. This section covers system dynamics, chaos theory, and nonlinear urban models.

- [General System Theory](https://www.penguinrandomhouse.com/books/324813/) - von Bertalanffy, L. (1968/2009). Braziller. Founding text establishing systems thinking as a transdisciplinary framework.
- [Cybernetics or Control and Communication](https://mitpress.mit.edu/9780262537841/) - Wiener, N. (1948/2007). MIT Press. Establishes feedback control as the organizing principle of complex systems.
- [Urban Dynamics](https://mitpress.mit.edu/9780262560184/) - Forrester, J. W. (1969/1973). MIT Press. First application of system dynamics (stocks, flows, delays) to urban decline and renewal.
- [Complex Spatial Systems: The Modelling Foundations of Urban and Regional Analysis](https://doi.org/10.4324/9780203256541) - Wilson, A. G. (2000/2014). Boltzmann-Lotka-Volterra framework unifying spatial interaction and competitive dynamics.
- [A Two-Fluid Approach to Town Traffic](https://doi.org/10.1126/science.204.4389.148) - Herman, R. & Prigogine, I. (1979). *Science*. Applies dissipative-structure theory to macroscopic traffic flow.
- [Nonlinear Dynamics and Chaos](https://www.stevenstrogatz.com/books/nonlinear-dynamics-and-chaos-with-applications-to-physics-biology-chemistry-and-engineering) - Strogatz, S. H. (2015). Westview Press. Standard textbook on bifurcations, limit cycles, and strange attractors.
- [Inductive Reasoning and Bounded Rationality (El Farol)](https://www.jstor.org/stable/2117868) - Arthur, W. B. (1994). *AER*. Demonstrates how agents with inductive reasoning self-organize without equilibrium.

### Complex Networks & Network Dynamics

Network topology fundamentally shapes dynamics — spreading, synchronization, and cascading failure. This section covers structural models, epidemic spreading, temporal networks, and higher-order interactions.

- [Collective dynamics of 'small-world' networks](https://doi.org/10.1038/30918) - Watts, D. J. & Strogatz, S. H. (1998). *Nature*. Random rewiring produces high clustering + short paths — the small-world model.
- [Emergence of Scaling in Random Networks](https://doi.org/10.1126/science.286.5439.509) - Barabási, A.-L. & Albert, R. (1999). *Science*. Preferential attachment generates scale-free degree distributions with dominant hubs.
- [Epidemic Spreading in Scale-Free Networks](https://doi.org/10.1103/PhysRevLett.86.3200) - Pastor-Satorras, R. & Vespignani, A. (2001). *PRL*. Scale-free topology eliminates the epidemic threshold — any infection rate can spread.
- [Spread of epidemic disease on networks](https://doi.org/10.1103/PhysRevE.66.016128) - Newman, M. E. J. (2002). *Physical Review E*. Establishes percolation-epidemic equivalence for arbitrary degree distributions.
- [Community structure in social and biological networks](https://doi.org/10.1073/pnas.122653799) - Girvan, M. & Newman, M. E. J. (2002). *PNAS*. Introduces edge-betweenness method and modularity metric for community detection.
- [A simple model of global cascades on random networks](https://doi.org/10.1073/pnas.082090499) - Watts, D. J. (2002). *PNAS*. Derives analytical conditions for global cascades from local threshold rules.
- [Centrality in social networks: Conceptual clarification](https://doi.org/10.1016/0378-8733(78)90021-7) - Freeman, L. C. (1978). *Social Networks*. Defines and distinguishes degree, betweenness, and closeness centrality.
- [Stochastic blockmodels: First steps](https://doi.org/10.1016/0378-8733(83)90021-7) - Holland, P. W. et al. (1983). *Social Networks*. Probabilistic framework for networks with latent group structure.
- [Stochastic blockmodels and community structure in networks](https://doi.org/10.1103/PhysRevE.83.016107) - Karrer, B. & Newman, M. E. J. (2011). *Physical Review E*. Degree-corrected stochastic block model handling heterogeneous node activity.
- [Temporal networks](https://doi.org/10.1016/j.physrep.2012.03.001) - Holme, P. & Saramäki, J. (2012). *Physics Reports*. Comprehensive review of networks where edges activate and deactivate over time.
- [The structure and dynamics of multilayer networks](https://doi.org/10.1016/j.physrep.2014.07.001) - Boccaletti, S. et al. (2014). *Physics Reports*. Unified framework for multiplex, interdependent, and interconnected networks.
- [Networks beyond pairwise interactions: Structure and dynamics](https://doi.org/10.1016/j.physrep.2020.05.004) - Battiston, F. et al. (2020). *Physics Reports*. Reviews higher-order interactions (simplicial complexes, hypergraphs) and their dynamical consequences.
- [Higher-Order Networks: An Introduction to Simplicial Complexes](https://doi.org/10.1017/9781108770996) - Bianconi, G. (2021). Cambridge Univ. Press. First textbook treatment of simplicial-complex topology for network science.
- [Mining Heterogeneous Information Networks](https://doi.org/10.1007/978-3-031-01902-9) - Sun, Y. & Han, J. (2012). Springer. Introduces meta-path analysis for typed nodes and edges.
- [Statistical physics of social dynamics](https://doi.org/10.1103/RevModPhys.81.591) - Castellano, C. et al. (2009). *Reviews of Modern Physics*. Authoritative review bridging statistical mechanics and social dynamics models.
- [The origin of bursts and heavy tails in human dynamics](https://doi.org/10.1038/nature03459) - Barabási, A.-L. (2005). *Nature*. Explains bursty inter-event times through priority-queue decision processes.

### Agent-Based Modeling & Multi-Agent Systems

Bottom-up simulation of heterogeneous, interacting agents offers a generative explanation of macro patterns. This section covers ABM frameworks, multi-agent architectures, and foundational models from artificial life to reinforcement learning.

- [Theory of Self-reproducing Automata](https://archive.org/details/theoryofselfrepr00vonn) - von Neumann, J. (1966). Univ. of Illinois Press. Establishes theoretical foundations for cellular automata and self-replication.
- [A New Kind of Science](https://www.wolframscience.com/nks/) - Wolfram, S. (2002). Wolfram Media. Demonstrates computational universality and complex behavior from simple cellular automaton rules.
- [Growing Artificial Societies: Social Science from the Bottom Up](https://www.brookings.edu/books/growing-artificial-societies/) - Epstein, J. M. & Axtell, R. (1996). Brookings. Sugarscape — landmark model growing trade, conflict, and culture from micro rules.
- [Generative Social Science: Studies in Agent-Based Computational Modeling](https://press.princeton.edu/books/paperback/9780691130026/generative-social-science) - Epstein, J. M. (2006). Princeton. Articulates the principle: "if you didn't grow it, you didn't explain it."
- [Agent-based modeling: Methods and techniques for simulating human systems](https://doi.org/10.1073/pnas.082080899) - Bonabeau, E. (2002). *PNAS*. Accessible overview of when and why ABM outperforms equation-based approaches.
- [Geographic Automata Systems](https://doi.org/10.1080/13658810512331325139) - Torrens, P. M. & Benenson, I. (2005). *IJGIS*. Unifies CA and ABM within a geographic computation framework.
- [Agent-Based Modelling and Geographical Information Systems](https://doi.org/10.4135/9781529793543) - Crooks, A. et al. (2019). SAGE. Practical textbook coupling ABM with GIS for spatial social simulation.
- [TRANSIMS: Transportation Analysis and Simulation System](https://doi.org/10.2172/88648) - Smith, L. et al. (1995). Los Alamos. First large-scale agent-based transportation microsimulation.
- [Multi-Agent Transport Simulation MATSim](https://doi.org/10.5334/baw) - Horni, A. et al. (2016). Ubiquity Press. Open-access reference for co-evolutionary transport demand and supply simulation.
- [La reconstruction du nid — théorie de la stigmergie](https://doi.org/10.1007/BF02223791) - Grassé, P.-P. (1959). *Insectes Sociaux*. Introduces stigmergy — indirect coordination through environmental traces.
- [A Brief History of Stigmergy](https://doi.org/10.1162/106454699568700) - Theraulaz, G. & Bonabeau, E. (1999). *Artificial Life*. Reviews stigmergic coordination across biological and artificial systems.
- [Intention, Plans, and Practical Reason](https://www.hup.harvard.edu/books/9780674458185) - Bratman, M. (1987). Harvard. Philosophical foundations for the BDI (Belief-Desire-Intention) agent architecture.
- [BDI Agents: From Theory to Practice](https://aaai.org/papers/icmas95-042-bdi-agents-from-theory-to-practice/) - Rao, A. S. & Georgeff, M. P. (1995). *ICMAS*. Operationalizes BDI into implementable agent systems.
- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) - Sutton, R. S. & Barto, A. G. (2018). MIT Press. Free online. Standard reference for agent learning through reward signals.
- [The Evolution of Cooperation](https://www.basicbooks.com/titles/robert-axelrod/the-evolution-of-cooperation/9780465005642/) - Axelrod, R. M. (1984/2006). Basic Books. Tournament showing tit-for-tat sustains cooperation among self-interested agents.
- [Hidden Order: How Adaptation Builds Complexity](https://www.perseusbooksgroup.com/titles/john-h-holland/hidden-order/9780201442304/) - Holland, J. H. (1995). Perseus. Formalizes Complex Adaptive Systems with building blocks, internal models, and tagging.
- [Multiagent Systems: Algorithmic, Game-Theoretic, and Logical Foundations](https://doi.org/10.1017/CBO9780511811654) - Shoham, Y. & Leyton-Brown, K. (2009). Cambridge. Comprehensive textbook spanning mechanism design, social choice, and learning.

### LLM-Based Agents & Generative Simulation

Large language models enable a new class of generative agent that can reason, plan, and interact in natural language. This section covers emerging work on LLM-powered social simulation and its validation challenges.

- [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) - Park, J. S. et al. (2023). *ACM UIST*. Introduces memory stream, reflection, and planning architecture for believable LLM agents in a virtual town.
- [Systematic Biases in LLM Simulations of Debates](https://doi.org/10.18653/v1/2024.emnlp-main.16) - Taubenfeld, A. et al. (2024). *EMNLP*. Documents homogenization bias — LLM agents converge to similar opinions regardless of assigned personas.

### Causal Emergence & Effective Information

Can macro descriptions be more causally informative than micro descriptions? This section covers the mathematical framework for quantifying when coarse-graining increases causal power.

- [Quantifying causal emergence shows that macro can beat micro](https://doi.org/10.1073/pnas.1314922110) - Hoel, E. P. et al. (2013). *PNAS*. Formalizes effective information (EI) and proves macro models can exceed micro causal content.
- [When the Map Is Better Than the Territory](https://doi.org/10.3390/e19050188) - Hoel, E. (2017). *Entropy*. Develops the full theory of causal emergence — conditions under which coarse-graining gains information.
- [Causality: Models, Reasoning, and Inference](https://doi.org/10.1017/CBO9780511803161) - Pearl, J. (2000/2009). Cambridge. Definitive treatment of structural causal models, do-calculus, and interventionist causality.
- [Quantifying High-Order Interdependencies via Multivariate Extensions of the Mutual Information](https://doi.org/10.1103/PhysRevE.100.032305) - Rosas, F. E. et al. (2019). *Physical Review E*. Introduces O-information to measure redundancy vs. synergy in multivariate systems.
- [Causal emergence in discrete and continuous dynamical systems](https://doi.org/10.3390/e24091300) - Comolatti, R. & Hoel, E. (2022). *Entropy*. Extends causal emergence to continuous dynamics and neural network systems.

### Neural ODE & Physics-Informed Learning

Data-driven methods that respect physical constraints can learn system dynamics from observations. This section covers neural differential equations and physics-informed neural networks.

- [Neural Ordinary Differential Equations](https://doi.org/10.48550/arXiv.1806.07366) - Chen, R. T. Q. et al. (2018). *NeurIPS*. Treats neural network layers as continuous dynamics — enables learning unknown ODEs from data.
- [Latent ODEs for Irregularly-Sampled Time Series](https://proceedings.neurips.cc/paper/2019/hash/42a6845a557bef704ad8ac9cb4461d43-Abstract.html) - Rubanova, Y. et al. (2019). *NeurIPS*. Combines variational autoencoders with ODE solvers for irregularly-sampled temporal data.
- [Physics-informed neural networks](https://doi.org/10.1016/j.jcp.2018.10.045) - Raissi, M. et al. (2019). *J. Computational Physics*. Embeds PDE residuals into loss functions, enforcing physical laws during training.

### Human Mobility & Spatial Behavior

Empirical regularities in human movement — heavy-tailed displacements, recurrent locations, temporal rhythms — provide the micro-level substrate for cross-scale models. This section covers mobility laws and measurement approaches.

- [Human mobility: Models and applications](https://doi.org/10.1016/j.physrep.2018.01.001) - Barbosa, H. et al. (2018). *Physics Reports*. Comprehensive review spanning gravity models, radiation models, and individual trajectory analysis.
- [Understanding individual human mobility patterns](https://doi.org/10.1038/nature06958) - González, M. C. et al. (2008). *Nature*. Discovers truncated Lévy-flight displacements and high temporal regularity in mobile phone traces.
- [A survey of results on mobile phone datasets analysis](https://doi.org/10.1140/epjds/s13688-015-0046-0) - Blondel, V. D. et al. (2015). *EPJ Data Science*. Surveys methods and findings from CDR-based mobility and social network studies.

---

## Books

| Title | Author(s) | Year | Focus |
|-------|-----------|------|-------|
| [Network Science](http://networksciencebook.com/) | Barabási | 2016 | Free online. Network structure & dynamics |
| [The New Science of Cities](https://mitpress.mit.edu/9780262019521/) | Batty | 2013 | Cities as complex networked systems |
| [Cities and Complexity](https://mitpress.mit.edu/9780262524797/) | Batty | 2005 | CA, ABM, fractals for cities |
| [Introduction to Urban Science](https://doi.org/10.7551/mitpress/13909.001.0001) | Bettencourt | 2021 | Scaling, networks, urban theory |
| [Complexity, Cognition and the City](https://doi.org/10.1007/978-3-642-19451-1) | Portugali | 2011 | Synergetics for urban systems |
| [Causality](https://doi.org/10.1017/CBO9780511803161) | Pearl | 2009 | SCM, do-calculus |
| [Social Network Analysis](https://doi.org/10.1017/CBO9780511815478) | Wasserman & Faust | 1994 | Classic methods text |
| [Generative Social Science](https://press.princeton.edu/books/paperback/9780691130026/) | Epstein | 2006 | ABM as explanation |
| [Reinforcement Learning](http://incompleteideas.net/book/the-book-2nd.html) | Sutton & Barto | 2018 | Free online. Agent learning |
| [Nonlinear Dynamics and Chaos](https://www.stevenstrogatz.com/books/nonlinear-dynamics-and-chaos-with-applications-to-physics-biology-chemistry-and-engineering) | Strogatz | 2015 | Dynamical systems intro |

---

## Software & Code

### Agent-Based Modeling
- [Mesa](https://github.com/projectmesa/mesa) - Python ABM framework. Modular, Jupyter-friendly.
- [NetLogo](https://github.com/NetLogo/NetLogo) - Classic ABM platform with visual interface and model library.
- [GAMA Platform](https://github.com/gama-platform/gama) - GIS-integrated multi-agent simulation.
- [Repast4Py](https://github.com/Repast/repast4py) - Python-based, MPI-enabled ABM for HPC.
- [MATSim](https://github.com/matsim-org/matsim-libs) - Multi-agent transport simulation.
- [AgentPy](https://github.com/jofmi/agentpy) - Python ABM with built-in experiment tools.

### Network Analysis
- [NetworkX](https://github.com/networkx/networkx) - Standard Python graph library.
- [graph-tool](https://github.com/count0/graph-tool) - High-performance C++/Python with SBM.
- [igraph](https://github.com/igraph/python-igraph) - Fast graph library (C core).
- [python-louvain](https://github.com/taynaud/python-louvain) - Louvain community detection.
- [leidenalg](https://github.com/vtraag/leidenalg) - Leiden algorithm (improved Louvain).
- [NDlib](https://github.com/GiulioRossetti/ndlib) - Network diffusion (SIR/SIS/threshold).
- [HyperNetX](https://github.com/pnnl/HyperNetX) - Hypergraph analysis.
- [PyG (PyTorch Geometric)](https://github.com/pyg-team/pytorch_geometric) - Graph neural networks.
- [DyNetx](https://github.com/GiulioRossetti/dynetx) - Dynamic/temporal networks.

### Dynamical Systems & Neural ODE
- [torchdiffeq](https://github.com/rtqichen/torchdiffeq) - Neural ODE in PyTorch.
- [DiffEqFlux.jl](https://github.com/SciML/DiffEqFlux.jl) - Julia differentiable ODE solvers.
- [Diffrax](https://github.com/patrick-kidger/diffrax) - JAX numerical DE solvers.
- [DeepXDE](https://github.com/lululxvi/deepxde) - PINN library.
- [PySINDy](https://github.com/dynamicslab/pysindy) - Sparse identification of nonlinear dynamics.

### Causal Inference & Emergence
- [DoWhy](https://github.com/py-why/dowhy) - Causal inference (SCM, do-calculus).
- [pyphi](https://github.com/wmayner/pyphi) - Integrated Information Theory computation.
- [dit](https://github.com/dit/dit) - Discrete information theory (MI, TE, EI).
- [IDTxl](https://github.com/pwollstadt/IDTxl) - Transfer entropy, active information storage.

### Urban Simulation & Mobility
- [SUMO](https://github.com/eclipse-sumo/sumo) - Microscopic traffic simulation.
- [OSMnx](https://github.com/gboeing/osmnx) - Street network analysis from OpenStreetMap.
- [scikit-mobility](https://github.com/scikit-mobility/scikit-mobility) - Human mobility analysis.
- [MovingPandas](https://github.com/movingpandas/movingpandas) - Trajectory analysis.
- [PySAL](https://github.com/pysal/pysal) - Spatial analysis (autocorrelation, GWR).
- [UrbanSim](https://github.com/UDST/urbansim) - Land use microsimulation.

---

## Open Datasets

| Dataset | Description | Access |
|---------|-------------|--------|
| NYC TLC Trip Records | Taxi & ridehail with coordinates/times | [nyc.gov](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| Microsoft Geolife | 182 users, 17K GPS trajectories, Beijing | [microsoft.com](https://www.microsoft.com/en-us/research/publication/geolife-gps-trajectory-dataset-user-guide/) |
| T-Drive (Beijing Taxi) | 10,357 taxis, 15M GPS points | [microsoft.com](https://www.microsoft.com/en-us/research/publication/t-drive-trajectory-data-sample/) |
| OpenStreetMap | Global street networks, POIs, land use | [openstreetmap.org](https://www.openstreetmap.org/) |
| Foursquare Places | 100M+ global POIs | [foursquare.com](https://location.foursquare.com/products/places/) |
| US Census LEHD/LODES | Commuting flows, employment | [census.gov](https://lehd.ces.census.gov/) |
| Telecom Italia Big Data | CDR + social pulse, Milan/Trentino | [dandelion.eu](https://dandelion.eu/datamine/open-big-data/) |
| Citibike NYC | Bikeshare trip histories | [citibikenyc.com](https://citibikenyc.com/system-data) |
| Porto Taxi (Kaggle) | 1.7M trips with full GPS traces | [kaggle.com](https://www.kaggle.com/c/pkdd-15-predict-taxi-service-trajectory-i/data) |
| SocioPatterns | Face-to-face contact networks | [sociopatterns.org](http://www.sociopatterns.org/datasets/) |
| Copenhagen Networks Study | Multi-layer social + mobility | [doi.org](https://doi.org/10.1371/journal.pone.0095978) |

---

## Online Courses & Tutorials

### Complexity & Agent-Based Modeling
- [Introduction to Complexity](https://www.complexityexplorer.org/courses/165-introduction-to-complexity) - Santa Fe Institute. Free.
- [Agent-Based Models with Python (Mesa)](https://www.complexityexplorer.org/courses/172-agent-based-models-with-python-an-introduction-to-mesa) - SFI.
- [Nonlinear Dynamics: Mathematical and Computational Approaches](https://www.complexityexplorer.org/courses/145-nonlinear-dynamics-mathematical-and-computational-approaches) - SFI.

### Network Science
- [Network Science (free textbook)](http://networksciencebook.com/) - Barabási. Interactive.
- [Social Network Analysis (Coursera)](https://www.coursera.org/learn/social-network-analysis) - Univ. of Michigan.
- [NetworkX Tutorial](https://networkx.org/documentation/stable/tutorial.html) - Official docs.

### Urban & Mobility
- [MATSim Documentation & Tutorials](https://matsim.org/docs) - Transport simulation.
- [OSMnx Examples](https://github.com/gboeing/osmnx-examples) - Urban network analysis notebooks.
- [scikit-mobility tutorials](https://github.com/scikit-mobility/scikit-mobility/tree/master/examples) - Mobility patterns.

### Machine Learning for Dynamics
- [Neural ODE examples (torchdiffeq)](https://github.com/rtqichen/torchdiffeq/tree/master/examples) - Original repo.
- [DeepXDE tutorials](https://deepxde.readthedocs.io/en/latest/demos.html) - PINN demos.

---

## Key Concepts Glossary

| Concept | Definition |
|---------|-----------|
| **Cross-scale transmission** | Mechanism by which micro behaviors propagate across scale boundaries to generate macro patterns |
| **Co-temporal exposure** | Different individuals present at the same place during the same time period |
| **Causal emergence** | When a coarse-grained (macro) description has higher EI than the micro description |
| **Effective Information (EI)** | Mutual information between intervention and system response: EI = I(do(X); X') |
| **Behavior-network co-evolution** | Behavior shapes network topology; network constrains subsequent behavior |
| **Stigmergy** | Indirect coordination through environmental traces left by individual actions |
| **Generative explanation** | Macro pattern is only explained if micro mechanisms can computationally generate it |
| **Order parameter** | Slow macro variable that "enslaves" fast micro variables near critical points |
| **MAUP** | Same data at different aggregation levels → different/contradictory results |
| **Structural holes** | Network positions bridging disconnected groups — information advantages |
| **Scale-free network** | Power-law degree distribution — hubs dominate connectivity |
| **Small-world network** | High clustering + short paths — rapid cross-group transmission |
| **Complex contagion** | Spread requiring multiple exposures (vs. simple: one exposure suffices) |
| **Near-decomposability** | System can be partitioned into subsystems with strong internal / weak external coupling |

---

## Related Lists

- [awesome-network-analysis](https://github.com/briatte/awesome-network-analysis) - Comprehensive network analysis resources across disciplines.
- [awesome-gis](https://github.com/sshuair/awesome-gis) - GIS tools, data, and resources.
- [awesome-complex-systems](https://github.com/selvasamuel/awesome-complex-systems) - Complex systems and nonlinear dynamics.
- [awesome-agent-based-modeling](https://github.com/jmclip/awesome-agent-based-modeling) - ABM tools and models.
- [awesome-causality](https://github.com/rguo12/awesome-causality-algorithms) - Causal inference algorithms and libraries.
- [awesome-deep-learning-for-graphs](https://github.com/DeepGraphLearning/LiteratureDL4Graph) - Graph neural networks and geometric deep learning.

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
