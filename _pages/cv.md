---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[<i class="fas fa-file-pdf"></i> Download CV (PDF)]({{ base_path }}/files/cv.pdf){: .btn .btn--inverse}

Research interests
======
Bayesian statistics; biostatistics; Bayesian borrowing; power priors; computational statistics; probabilistic forecasting of infectious diseases.

Education
======
* **M.Sc. in Applied Mathematics and Data Science**, 2025 – present  
  School of Applied Mathematics, Fundação Getulio Vargas (FGV EMAp), Rio de Janeiro, Brazil
  * Academic performance: 5 A grades across 7 graduate-level courses
* **B.Sc. in Applied Mathematics**, 2021 – 2024  
  School of Applied Mathematics, Fundação Getulio Vargas (FGV EMAp), Rio de Janeiro, Brazil
  * Academic performance: 9.08/10. Undergraduate scholarship, FGV EMAp (2021–2024)
  * Completed graduate-level coursework through PICME, a national program for OBMEP medalists (2021–2023)

Publications
======
<small>* Equal contribution.</small>
<div class="cv-pubs">
{%- for category in site.publication_category %}
{%- assign title_shown = false %}
{%- for post in site.publications reversed %}
{%- if post.category != category[0] %}{% continue %}{%- endif %}
{%- unless title_shown %}<h3>{{ category[1].title }}</h3><ul>{%- assign title_shown = true %}{%- endunless %}
<li>{{ post.citation }}{% if post.paperurl %} [<a href="{{ post.paperurl }}">Paper</a>]{%- endif %}{% if post.codeurl %} [<a href="{{ post.codeurl }}">Code</a>]{%- endif %}</li>
{%- endfor %}
{%- if title_shown %}</ul>{%- endif %}
{%- endfor %}
</div>

Research experience
======
* **Research Assistant – Mosqlimate Project**, FGV EMAp, 2025 – present
  * Team lead for FGV EMAp's Epidematicos team, producing dengue and chikungunya forecasts for the 3rd Infodengue–Mosqlimate Dengue Challenge (IMDC). [[Code](https://github.com/EzequielEBS/3rd_imdc_emap_epidematicos)]
* **Graduate Research – Bayesian Dynamic Borrowing**, FGV EMAp, 2025 – present
  * Developing theory and Stan implementations of the normalized power prior for multiple and sequential historical datasets, with conjugate derivations and simulation studies.
  * Co-leading (joint first author) the development of a principled dynamic borrowing method that calibrates how much historical information is borrowed via adaptive methods.
  * Co-authored a tutorial on dynamic borrowing priors with the hdbayes R package, applied to historical clinical trial data.
* **Team Lead – World Cup 2026 Probabilistic Forecasting**, FGV EMAp, 2025 – 2026
  * Led a team building Poisson models and Monte Carlo simulations to forecast match scores and qualification probabilities. [[Project page](https://copa-com-dados.github.io/copa-com-dados/)]
* **Undergraduate Researcher**, FGV EMAp, 2023 – 2024
  * Statistical modeling and ranking of clubs and players in the Brazilian football championship (PIBIC scholarship).
  * Study and implementation of joint models in Stan.

Presentations
======
* **2026** – *Bayesian borrowing of historical information from multiple historical datasets via the power prior*. Poster, FGV EMAp 15 Years: Multidisciplinarity in Mathematics and Data Science (Honorable Mention, Poster Award).
* **2025** – *Principled and modern Bayesian analysis with the normalized power prior*. Poster, National Congress of Applied and Computational Mathematics (CNMAC), and Statistics Week (SEMEST), Universidade Federal Fluminense.

Conferences attended
======
* II International Colloquium on Mathematical Modelling in Epidemiology, 2025
* E-Vigilância 2025
* Research in Options (RiO), 2025

Teaching
======
Teaching assistant at FGV EMAp, 02/2023 – present:
<ul>{% for post in site.teaching reversed %}
  <li>{{ post.title | remove: " (TA)" }}, {{ post.type | downcase }}, {{ post.date | date: "%Y" }}</li>
{% endfor %}</ul>

Honors and awards
======
* Graduate Scholarship – FGV EMAp, 2025 – present
* Poster Award (Honorable Mention) – FGV EMAp 15 Years, 2026
* Undergraduate Scholarship – FGV EMAp, 2021 – 2024
* PICME Scholarship (graduate coursework for OBMEP medalists) – FGV EMAp, 2021 – 2023
* Bronze Medal (2019) and Silver Medals (2017, 2018) – Brazilian Public School Mathematics Olympiad (OBMEP)

Skills
======
* **Programming:** R, Python, Stan, Julia, MATLAB, LaTeX, Git
* **Methods:** Bayesian inference and computation (MCMC, INLA, variational inference), GLMs, time series, survival analysis, stochastic processes
* **Languages:** Portuguese (native), English (advanced)
