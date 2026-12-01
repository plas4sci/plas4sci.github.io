---
layout: bare
nav_exclude: true
---

<style>
.page-content p, .page-content li { text-align: justify; }
</style>

# ![Fortran logo](assets/fortran-logo.png){: style="height: 1.2em; vertical-align: middle; margin-right: 0.3em;"} FLight: A Mechanised Semantics for a Subset of Fortran
{: style="font-size: 1.7em; font-weight: 700;"}

FLight is a formalised core subset of Fortran 90 and Fortran 2023, 
taking Fortran 2023 as the ground truth for
the features the two standards share. We intend FLight to serve as the core 
from which a verified Fortran compiler
and other tooling can be built and verified, shoring up the foundations of modern scientific computing.

The project is a **work in progress**,
and we currently have a *version 1* specification (see the [preprint](assets/oopsla26-preprint.pdf) below).

We have formalised the syntax and semantics in the [Ott tool](https://github.com/ott-lang/ott), from which is generated corresponding definitions in the [Rocq](https://rocq-prover.org/) interactive theorem prover. We implemented a reference interpreter in Rocq that we prove sound and complete with respect to the extracted semantics.
The reference implementation is obtained by extraction
to OCaml and linked with an FLight parser. On a test suite of FLight programs, the implementation agrees with
five modern Fortran compilers. 

* [Read the preprint paper](assets/oopsla26-preprint.pdf)

* [Download the reference interpreter](https://github.com/plas4sci/FLight-Artefact)

<span style='color:#a00'>**Help wanted**</span> We are seeking Fortran users to take part in a survey, in 2027, 
on  particulars of Fortran semantics and intepretation of the standard. We would
appreciate all levels of Fortran experience:

* [Fortran User Survey Signup](https://docs.google.com/forms/d/e/1FAIpQLSdSoMUCX4fjo3fEkO0lXWj1OMn5RaGPTMykVNWTRMU6qvwycg/viewform?usp=publish-editor)

## Team

The project is a collaboration
between the [Institute of Computing for Climate Science](https://iccs.cam.ac.uk/), University of Cambridge and the [Programming Languages and Systems for Science group](https://plas4sci.github.io/), University of Kent.

* [Chinmayi Baramashetru](https://chinmayiprabhu.com/)
* [Nikolaus Huber](https://nikolaushuber.github.io/)
* [Dominic Orchard](https://dorchard.github.io/)

<p style="margin-top: 1.5em; text-align: left;">
<a href="https://iccs.cam.ac.uk/"><img src="assets/images/iccs-logo.jpg" alt="Institute of Computing for Climate Science, University of Cambridge" style="height: 60px; vertical-align: middle; margin-right: 2em;" /></a>
<a href="https://www.kent.ac.uk/"><img src="https://camfort.github.io/tvcs2017/kent-logo.jpg" alt="University of Kent" style="height: 60px; vertical-align: middle;" /></a>
</p>