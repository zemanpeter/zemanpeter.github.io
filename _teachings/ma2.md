---
layout: page
title: Mathematical analysis 2 (tutorial)
img: assets/img/ma2-logo.svg
img_light: assets/img/ma2-logo.svg
img_dark: assets/img/ma2-logo-dark.svg
description: NMAI055
importance: 1
category: "26/27: zimný semester (winter term)"
year: "26/27"
term: "winter"
_styles: |
  .post article h4 { margin-top: 2rem; margin-bottom: 1rem; }
  @media (min-width: 768px) {
    .ma2-intro-text { display: flow-root; }
  }
  .ma2-schedule table { width: 100%; }
  .ma2-schedule th:first-child { width: 12%; }
  .ma2-schedule th:nth-child(2) { width: 64%; }
  .ma2-schedule td:first-child,
  .ma2-schedule td:last-child a { white-space: nowrap; }
---

<div class="float-right ml-3 mb-3" style="width: 28%; max-width: 220px;">
  <img src="{{ '/assets/img/ma2-logo.svg' | relative_url }}" class="theme-img-light img-fluid" alt="Mathematical analysis 2 logo">
  <img src="{{ '/assets/img/ma2-logo-dark.svg' | relative_url }}" class="theme-img-dark img-fluid" alt="Mathematical analysis 2 logo">
</div>

<div class="ma2-intro-text" markdown="1">

**Tutorials:** Wednesday 14:00–15:30 in S1.

**Tutor:** Peter Zeman.

**Lectures:** [Course website](https://kam.mff.cuni.cz/~klazar/MAII26en.html) by Martin Klazar, with lecture notes and slides.

**Conditions:** There will be three 45-minute written tests, one for each topic: metric spaces, differential calculus, and integrals. Let $p_i$ denote the maximum number of points available on test $i$, for $i=1,2,3$. To pass the tutorials, you must earn at least $\frac{1}{2}(p_1+p_2+p_3)$ points in total across the three tests. You may use any written or printed materials during the tests. Using electronic devices during a test will result in zero points for that test. The test problems will be similar to those covered during the tutorials.

</div>

<div class="clearfix"></div>

#### Schedule and materials

<div class="table-responsive ma2-schedule" markdown="1">

| Date   | Content                                                     | Materials                                                |
| :----- | :---------------------------------------------------------- | :------------------------------------------------------- |
| 30.09. | **General overview.**                                       | [Notes][notes-1]                                         |
| 07.10. | **Metric spaces 1.**                                        | [Sheet 1][sheet-1] · [Solutions][solutions-1]            |
| 14.10. | **Metric spaces 2.**                                        | [Sheet 2][sheet-2] · [Solutions][solutions-2]            |
| 21.10. | **First test: metric spaces.** [Mock exam][mock-4].         | [Exam][exam-4] · [Solutions][exam-solutions-4]           |
| 28.10. | _No tutorial._                                              |                                                          |
| 04.11. | **Multivariable derivatives 1.**                            | [Sheet 3][sheet-3] · [Solutions][solutions-3]            |
| 11.11. | **Multivariable derivatives 2.**                            | [Sheet 4][sheet-4] · [Solutions][solutions-4]            |
| 18.11. | **Chain rule.**                                             | [Sheet 5][sheet-5] · [Solutions][solutions-5]            |
| 25.11. | **Local extrema and the Hessian.**                          | [Sheet 6][sheet-6] · [Solutions][solutions-6]            |
| 02.12. | **Second test: multivariable differential calculus.**       | [Mock exam][mock-solutions-9] · [Exam][exam-solutions-9] |
| 09.12. | **The implicit function theorem and Lagrange multipliers.** | [Notes][notes-10]                                        |
| 16.12. |                                                             |                                                          |
| 06.01. | **Third test: multivariable integral calculus.**            |                                                          |

</div>

The first test has two problems: proving that a distance is a metric and sketching a ball; and finding the domain of a function of two variables, deciding whether the domain is open or closed, and determining continuity. Each problem is worth 5 points (10 points total), with 45 minutes for the whole test. The mock exam illustrates the format and level.

[notes-1]: {{ '/assets/teaching/ma2/ma2_01_overview.pdf' | relative_url }}
[sheet-1]: {{ '/assets/teaching/ma2/ma2_02_metric_spaces.pdf' | relative_url }}
[solutions-1]: {{ '/assets/teaching/ma2/ma2_02_metric_spaces_solutions.pdf' | relative_url }}
[sheet-2]: {{ '/assets/teaching/ma2/ma2_03_open_sets_continuity.pdf' | relative_url }}
[solutions-2]: {{ '/assets/teaching/ma2/ma2_03_open_sets_continuity_solutions.pdf' | relative_url }}

[mock-4]: {{ '/assets/teaching/ma2/ma2_04_mock_exam.pdf' | relative_url }}
[exam-4]: {{ '/assets/teaching/ma2/ma2_04_exam.pdf' | relative_url }}
[exam-solutions-4]: {{ '/assets/teaching/ma2/ma2_04_exam_solutions.pdf' | relative_url }}
[sheet-3]: {{ '/assets/teaching/ma2/ma2_05_multivariable_derivatives.pdf' | relative_url }}
[solutions-3]: {{ '/assets/teaching/ma2/ma2_05_multivariable_derivatives_solutions.pdf' | relative_url }}
[sheet-4]: {{ '/assets/teaching/ma2/ma2_06_multivariable_derivatives.pdf' | relative_url }}
[solutions-4]: {{ '/assets/teaching/ma2/ma2_06_multivariable_derivatives_solutions.pdf' | relative_url }}
[sheet-5]: {{ '/assets/teaching/ma2/ma2_07_chain_rule.pdf' | relative_url }}
[solutions-5]: {{ '/assets/teaching/ma2/ma2_07_chain_rule_solutions.pdf' | relative_url }}
[sheet-6]: {{ '/assets/teaching/ma2/ma2_08_hessian.pdf' | relative_url }}
[solutions-6]: {{ '/assets/teaching/ma2/ma2_08_hessian_solutions.pdf' | relative_url }}
[mock-solutions-9]: {{ '/assets/teaching/ma2/ma2_09_mock_exam_solutions.pdf' | relative_url }}
[exam-solutions-9]: {{ '/assets/teaching/ma2/ma2_09_exam_solutions.pdf' | relative_url }}
[notes-10]: {{ '/assets/teaching/ma2/ma2_10_lagrange_multipliers.pdf' | relative_url }}

#### Additional resources

[Analysis II: Several Variables](https://metaphor.ethz.ch/x/2026/fs/401-1262-07L/lec_notes.pdf) by Joaquim Serra (ETH Zürich). These lecture notes cover more material than this course, but follow a similar approach. The [ETH course page](https://metaphor.ethz.ch/x/2026/fs/401-1262-07L/) also provides additional exercise sheets with solutions.

Two video series by 3Blue1Brown for visual intuition and revision:

- [Essence of linear algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab).
- [Essence of calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr).
