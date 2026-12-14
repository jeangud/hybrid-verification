<p align="center">
   <h1 align="center">
      Hybrid Verification
   </h1>

   <p align="center">
      <a href="https://github.com/jeangud/hybrid-verification">
         <img src="https://img.shields.io/badge/GitHub-hybrid--verification-lightgray.svg?logo=github" alt="Code link"></a>
   </p>

   <p align="center">
      <a href="https://www.linkedin.com/in/jeanguillaumedurand">Jean-Guillaume Durand</a><sup>1</sup>
      ·
      <a href="https://www.linkedin.com/in/maxime-gariel">Maxime Gariel</a><sup>1</sup>
      ·
      <a href="https://pkouvaros.github.io/">Panagiotis Kouvaros</a><sup>2</sup>
      ·
      <a href="https://www.doc.ic.ac.uk/~alessio/">Alessio Lomuscio</a><sup>2</sup>
   </p>

   <p align="center">
      <sup>1</sup>
      <a href="https://www.jobyaviation.com/"><img src=".github/assets/joby.svg" alt="Joby Aviation" height="28"></a>
      &nbsp;&nbsp;&nbsp;&nbsp;
      <sup>2</sup>
      <a href="https://www.safeintelligence.ai/">
         <picture>
            <source media="(prefers-color-scheme: dark)" srcset=".github/assets/safe-intelligence-dark.svg">
            <img src=".github/assets/safe-intelligence-light.svg" alt="Safe Intelligence" height="28">
         </picture></a>
   </p>

   <h2 align="center">
      📍 <a href="https://scitech.aiaa.org">AIAA SciTech 2027</a> |
      📄 Paper (coming soon) |
      💻 <a href="https://github.com/jeangud/hybrid-verification">Code</a>
   </h2>
</p>

<p align="center">
   <a href="https://scitech.aiaa.org">
      <picture>
         <source media="(prefers-color-scheme: dark)" srcset=".github/assets/coming-soon-dark.svg">
         <img src=".github/assets/coming-soon-light.svg" alt="Coming soon: the example code will be released around AIAA SciTech 2027 (11–15 January 2027)." width="100%">
      </picture></a>
</p>

<p align="justify">
   Deploying machine learning models in safety-critical and regulated industries (e.g. aviation, autonomous driving, medicine, banking, cloud) requires knowing how often they fail over their operating conditions. <i>Hybrid Verification</i> (HV) combines the global search of statistical validation with the strong guarantees of formal certificates around each sampled point. The certificates make the search more efficient and bound the failure probability from both sides.
</p>

<p align="center">
   <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/teaser-dark.png">
      <img src=".github/assets/teaser-light.png" alt="Bayesian Safety Validation and Hybrid Verification on a runway classifier" width="100%">
   </picture>
   <br>
   <b>Runway classifier application.</b>
   Bayesian Safety Validation (left) samples the operating conditions of a runway classifier and predicts where it fails. Hybrid Verification (right) pairs each sample with a formal certificate around it, guaranteeing the predictions from the surrogate.
</p>

**BibTeX citation:**
```bibtex
@inproceedings{durand2027hybrid,
    title     = {Hybrid Verification of Vision-Based Landing},
    author    = {Durand, Jean-Guillaume and Gariel, Maxime and Kouvaros, Panagiotis and Lomuscio, Alessio},
    booktitle = {AIAA SCITECH 2027},
    year      = {2027}
}
```
