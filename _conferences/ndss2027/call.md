---
title: Call for Artifacts
order: 20
---

Before submitting your artifact, please check the information and submission guidelines below.

## Important Dates

*All AE-related deadlines are Anywhere on Earth (AoE).*

### Summer Cycle
* Artifact registration deadline (for accepted/minor revisions): Wed, 5 Aug 2026
* Artifact submission deadline (for accepted/minor revisions): Mon, 10 Aug 2026
* Kick-the-tires stage (preliminary questions for authors): Wed, 12 Aug 2026 to Tue, 25 Aug 2026
* Artifact decisions: Fri, 9 Oct 2026
* Artifact registration deadline (for major revisions): Fri, 18 Sep 2026
* Artifact submission deadline (for major revisions): Sun, 20 Sep 2026
* Artifact decisions (for major revisions): Sun, 25 Oct 2026

Submission page: [https://ndss27ae-summer.hotcrp.com](https://ndss27ae-summer.hotcrp.com)

### Fall Cycle
* Artifact registration deadline (for accepted papers and minor/major revisions): ~~Wed, 9 Dec 2026~~ Tue, 15 Dec 2026
* Artifact submission deadline (for accepted papers and minor/major revisions): ~~Sun, 13 Dec 2026~~ Sun, 20 Dec 2026
* Kick-the-tires stage (preliminary questions for authors): ~~Tue, 15 Dec 2026 to Tue, 22 Dec 2026~~ Mon, 4 Jan 2027 to Sun, 10 Jan 2027
* Artifact decisions: Mon, 1 Feb 2027
* Camera-ready deadline for papers: Sun, 7 Feb 2027

**Change for the Fall cycle:** All papers, including those with a minor or major revision verdict, register their artifacts right after the initial paper notification. For papers under revision, artifact evaluation runs in parallel with the revision and badges are awarded only if the paper is accepted.

Submission page: [https://ndss27ae-fall.hotcrp.com](https://ndss27ae-fall.hotcrp.com)

## Artifact Evaluation Process

We follow a two step process: You first need to _register_ your artifact before then _submitting_ it a few days later. Papers that received an "accepted" or "minor revision" verdict are eligible for Artifact Evaluation. How papers with a "major revision" verdict are handled depends on the cycle: In the Summer cycle, they first need to complete their revision and become eligible once accepted, following separate deadlines (see above). In the Fall cycle, they register and submit their artifacts at the same deadlines as all other papers, while working on their revision.

Please note that we require at least one contact author to be reachable and respond to questions in a timely manner during the entire evaluation period to allow round trip communications between the AEC and the authors. Also note that artifacts must be submitted in their respective cycle.

### Artifact Registration

To properly register your paper for the registration deadline, create a submission on HotCRP. Your submission should at minimum include the following at registration time:

- A concise description of the research and how the artifacts support it ("Abstract" field)
- The paper as reviewed by the NDSS TPC
- The list of hardware and software requirements

The AEC operates on a tight timeline, and without the above information, they cannot start their work. You are allowed to enter provisional text and update it until the submission deadline, as long as the information provided at this stage is accurate and complete.

### Artifact Submission and Evaluation Process

For their submission, authors choose which badges they want to be evaluated for. The requirements that must be fulfilled for each badge are listed under [*badges*](badges). Members of the AEC will evaluate each artifact using the artifact appendix and instructions as guides, as detailed later on this page. Evaluators will communicate anonymously with authors through HotCRP to resolve minor issues and ask clarifying questions.

Evaluation starts with a *kick-the-tires* period during which evaluators ensure they can access their assigned artifacts and perform basic operations such as building and running a minimal working example. Artifact evaluations include feedback about the artifact, giving authors the option to address any significant blocking issues for AE work using this feedback. Communication after the kick-the-tires stage end can address interpretation concerns for the produced results or minor syntactic issues in the submitted materials.

After the kick-the-tires stage, in-depth reviewing commences. This stage includes sending preliminary reviews for authors and online AEC discussions.

As artifact author, your target should be to present and document your artifact in a way that AEC members can use it and complete the evaluation successfully with minimal (and ideally no) interaction. To ensure that your instructions are complete, we strongly recommend that you run through them on a fresh setup prior to submission, following exactly the instructions you have provided.

## Your Artifact

### Artifact Details and Requirements

Artifacts can be, e.g., software, datasets, models, test suites, or mechanized proofs. Paper proofs are not accepted, as evaluators lack the time and often the expertise to carefully review them. Physical objects, such as specialized computer hardware, are also not accepted, due to the difficulty of making them available to evaluators.

To ensure that the evaluation is practical for the AEC, the proposed **experiments should take at most 1 day and run on a commodity desktop machine**. When the paper's research involves longer durations, the authors should design scaled-down experiments and properly justify how those can still significantly support the paper's analyses. A commodity desktop machine is defined as one with an x86-64 CPU with 8 cores and 16 GB of RAM running a recent Linux or Windows operating system and software obtainable free of charge. If this requirement cannot be met, the authors should make arrangements to provide (e.g., via SSH to their own infrastructure, or renting it from providers) anonymous access to the AEC. Hardware and software requirements must be stated when registering an artifact. If you intend to provide access to special hardware, you must reach out to the AE chairs before the submission.

Artifact evaluation is single-blind. Each AEC member will independently test and review their assigned submissions. To maintain the anonymity of evaluators, artifact authors should not embed analytics or other tracking tools in any websites for their artifacts for the duration of the AE period. In cases where tracking is unavoidable, authors must notify the AE chairs in advance so that AEC members can take adequate safeguards.

Submitting an artifact for evaluation does not give the AEC permission to make its contents public or to retain any part of it after evaluation. Thus, authors are free to include proprietary models, data files, or code in artifacts. Participating in the AE process does not require the public release of artifacts, though it is highly encouraged.

### Artifact Preparation

Artifacts must be packaged for ease of evaluation and use. They must include instructions for the evaluators and an artifact appendix to complement the paper. Packaging is not only about evaluation, but it also enables future use of the artifact by other researchers who may want to build on top of it or use it as a baseline.

Some artifacts may attempt to perform malicious or destructive operations by design. Such cases should be explicitly flagged in detail at submission time so that the AEC can take appropriate precautions before installing and running these artifacts.

#### Instructions
An artifact package must include an _exhaustive_ "README" document containing adequate instructions and other documentation to present and explain the nature and functionality of the artifact and, if applicable, to conduct the required experiments for result reproduction.

When allowed by the characteristics of the artifact, authors are encouraged to provide a minimal working example. During the kick-the-tires stage, artifact evaluators will use it for preliminary functionality testing: doing so may anticipate issues that would otherwise only appear after a complete artifact evaluation attempt is conducted.

Along with badge descriptions, evaluator guides from AE efforts in related security and systems conferences can be very helpful for the authors to set their expectations on how well-prepared artifact instructions should look like. Several such resources are provided at the end of this page.

#### Artifact Appendix
The artifact appendix must be a self-contained document that describes a roadmap for evaluators. Alongside the description of the hardware, software, and other configuration requirements, the artifact appendix should enumerate the list of major **claims** made by the paper that can be reproduced through the artifact. The artifact appendix will be published in conjunction with the paper.

A template for the artifact appendix can be found here: [LaTeX Template](ndss_ae_appendix_template_v1.tex) (to be used in conjunction with the NDSS template for research papers). Artifact appendices are limited in length to **2 pages**; contact the AE chairs before submission to discuss well-motivated exceptions.

Linking the paper's claims to the artifact is a necessary step that allows artifact evaluators to reproduce results. Authors must state their paper's key results and claims clearly. Also, claims should be concrete, especially if these claims may differ from the expectations set by the paper. The AEC will still evaluate artifacts relatively to their paper, but an explanation can help set expectations up front, especially in cases that might frustrate the evaluators without prior notice. For example, authors are encouraged to be transparent with the AEC about difficulties that evaluators might encounter in using the artifact or its maturity relative to the paper's content.

### Artifact Packaging

Authors should consider one of the following methods to package the software components of their artifacts. Then, a link to access the package should be provided on the HotCRP submission form.

* Source code: When an artifact has few dependencies and can be installed easily on standard operating systems, authors may submit source code and build scripts. However, if an artifact has a long list of dependencies, please use one of the other formats below.

* Container/virtual machine: We recommend using a format that is easy for evaluators to work with, such as Docker images or an OVF virtual machine (e.g., to run it in VirtualBox). In any case, the Dockerfile or script used to initialize the virtual machine should be made available. A Docker image or virtual machine should already be set up with the right toolchain and runtime environment for the artifact.

* Live instance on the web: Authors must ensure it is available during the entire AE process.

* Internet-accessible hardware: If an artifact requires special hardware (e.g., SGX) or is actually a piece of hardware, the evaluators must be able to access the device. SSH-based access to the device might be an option.

Authors should reach out to the AE chairs when other formats look more reasonable in their judgment. For example, if properly justified, a single-blind video call may be scheduled to demonstrate Functionality or Reproducibility for experiments involving specialized hardware (e.g., jailbroken phones, software-defined radios, etc.).

### After Completion: Adding Badges to Paper

Once you successfully passed artifact evaluation and obtained one or more badges, there are two steps left to do:

1. Update your artifact appendix, such that it points to the DOI-backed storage as method of access, and then append the artifact appendix to your camera-ready paper. The artifact appendix may be at most two pages. It does not count toward the 18-page limit of the camera-ready paper, so your paper including the appendix may be up to 20 pages.
2. Second, use the `ndssbadges.sty` LaTeX style file to add obtained Artifact Evaluation badges to the front page of your NDSS camera-ready paper. Download the [ndssbadges](../ndss2026/ndss_ae_package.zip) package and place the following line early in your main .tex file:
```
% Valid options: available, functional, and/or reproduced
\usepackage[xx]{ndssbadges}
```

Replace `xx` with a comma-separated list of the awarded badges (e.g., `available,functional`) and copy the corresponding PDF graphics for the awarded badges to the working directory for LaTeX compilation.

Tips:

* Please use, where needed, manual line breaks and multi-line titles to ensure sufficient title-badge spacing. In the "demo/" folder of the package, you will find an example of an optimally spaced paper title and the source files we used to compile it.

* When you upload the camera-ready PDF, HotCRP's format checker may report that the paper exceeds 18 pages. Since the artifact appendix does not count toward that limit, you can ignore this error if the paper is otherwise correct.

* In your LaTeX document, the `\usepackage[...]{ndssbadges}` directive must come after `\documentclass` and before `\begin{document}`.

* If your LaTeX document has many `\usepackage` directives, place `\usepackage[...]{ndssbadges}` near the end of those. This may avoid problems relating to conflicting options for the `graphicx` package.

### Resources
The following materials may be useful when preparing an artifact:
- [HOWTO for AEC Submitters](https://docs.google.com/document/d/1pqzPtLVIvwLwJsZwCb2r7yzWMaifudHe1Xvn42T4CcA/edit), by Dan Barowy, Charlie Curtsinger, Emma Tosch, John Vilk, and Emery Berger
- [Artifact Evaluation: Tips for Authors](https://blog.padhye.org/Artifact-Evaluation-Tips-for-Authors/), by Rohan Padhye
- [Evaluator Guide](https://sysartifacts.github.io/eurosys2022/guide), by the AE chairs of EuroSys '22
- [How Are Award-winning Systems Research Artifacts Prepared (Part 1)](https://www.sigops.org/2021/how-are-award-winning-systems-research-artifacts-prepared-part-1/), by Tianyin Xu
- [Systems Research Artifacts](https://sysartifacts.github.io/), a website collecting AE results for systems conferences

## Acknowledgements
The AE process at NDSS 2027 was inspired by similar endeavors in other systems and security conferences. This call for artifacts builds on materials from the AE process of EuroSys '23, USENIX Security '23, and NDSS '24/25/26.
