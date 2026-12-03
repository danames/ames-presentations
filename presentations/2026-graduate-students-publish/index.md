---
marp: true
theme: ames
size: 16:9
paginate: true
title: "Every Graduate Student Needs to Publish"
description: "How to choose a journal, outline a research paper, and write the abstract and introduction"
style: |
  section { background: #fff; color: #213447; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; font-size: 27px; line-height: 1.35; padding: 44px 56px 48px !important; justify-content: flex-start; }
  h1 { color: #002e5d; font-size: 42px; line-height: 1.12; margin: 0 0 24px; letter-spacing: -0.8px; }
  h2 { color: #002e5d; font-size: 28px; line-height: 1.2; margin: 0 0 10px; }
  p { margin: 0 0 18px; }
  strong { color: #002e5d; }
  a { color: #0a5aa8; }
  ul, ol { padding-left: 28px; margin: 0; }
  li { margin: 0 0 14px; }
  section::after { color: #697e91; font-size: 17px; right: 28px; bottom: 19px; }
  .small { font-size: 24px; }
  .tiny { font-size: 18px; line-height: 1.3; color: #607286; }
  .rule { border-top: 2px solid #c49a45; padding-top: 14px; margin-top: 18px; }
  .eyebrow { font-size: 21px; letter-spacing: 1.5px; text-transform: uppercase; color: #a57a22; font-weight: 700; margin-bottom: 10px; }
  .split { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: start; }
  .cards { display: grid; gap: 18px; }
  .cards.two { grid-template-columns: 1fr 1fr; }
  .cards.three { grid-template-columns: repeat(3, 1fr); }
  .cards.four { grid-template-columns: repeat(4, 1fr); }
  .card { background: #f3f6f9; border-left: 6px solid #002e5d; border-radius: 6px; padding: 16px 20px; font-size: 25px; line-height: 1.3; }
  .card b { display: block; color: #002e5d; font-size: 27px; margin-bottom: 6px; }
  .card.gold { border-left-color: #c49a45; }
  .big { font-size: 64px; line-height: 1.05; font-weight: 800; color: #002e5d; letter-spacing: -1.5px; margin: 0 0 18px; }
  .callout { background: #fff6e0; border: 2px solid #c49a45; border-radius: 8px; padding: 14px 20px; font-size: 26px; }
  .quote { background: #f3f6f9; border-radius: 6px; padding: 14px 20px; font-size: 24px; font-style: italic; }
  mark { background: #ffe98a; color: inherit; padding: 0 3px; border-radius: 2px; }
  /* five-part sequence */
  .five { display: grid; gap: 9px; }
  .five .row { display: grid; grid-template-columns: 54px 1fr 1.25fr; align-items: center; gap: 16px; border-radius: 6px; padding: 9px 16px 9px 10px; background: #f3f6f9; font-size: 25px; line-height: 1.25; }
  .five .n { width: 44px; height: 44px; border-radius: 50%; color: #fff; font-weight: 800; display: flex; align-items: center; justify-content: center; font-size: 24px; }
  .five .q { font-weight: 700; color: #002e5d; }
  .five .a { color: #213447; }
  .c1 { background: #002e5d; } .c2 { background: #1d5a8e; } .c3 { background: #3d8a8a; } .c4 { background: #c49a45; } .c5 { background: #b4532a; }
  .five .row.dim { opacity: 0.32; }
  .five .row.lit { background: #fff6e0; outline: 2px solid #c49a45; }
  /* funnel */
  .funnel { display: flex; flex-direction: column; align-items: center; gap: 7px; }
  .funnel div { color: #fff; font-weight: 700; text-align: center; padding: 16px 10px; border-radius: 5px; font-size: 26px; line-height: 1.2; }
  .funnel span { display: block; font-weight: 400; font-size: 20px; opacity: 0.92; }
  /* paper outline */
  table { border-collapse: collapse; width: 100%; font-size: 24px; line-height: 1.28; }
  th { background: #002e5d; color: #fff; text-align: left; padding: 8px 12px; }
  td { padding: 8px 12px; border-bottom: 1px solid #dbe2e8; vertical-align: top; }
  section.lead { background: #002e5d; color: #fff; justify-content: center; }
  section.lead h1, section.lead strong { color: #fff; }
  section.lead h1 { font-size: 60px; line-height: 1.08; }
  section.lead p { color: #d7e5f0; }
  section.lead .eyebrow { color: #e2be71; }
  section.divider { background: #002e5d; color: #fff; justify-content: center; }
  section.divider h1 { color: #fff; font-size: 54px; margin-bottom: 14px; }
  section.divider p { color: #d7e5f0; font-size: 28px; }
  section.divider .eyebrow { color: #e2be71; }
  section.center { justify-content: center; text-align: center; }
  .toon { display: block; width: 100%; border-radius: 8px; border: 1px solid #dbe2e8; }
  .caption { font-size: 25px; font-style: italic; text-align: center; margin: 12px 0 0; color: #213447; }
  .credit { font-size: 16px; color: #607286; text-align: center; margin: 8px 0 0; }
  .strip { display: block; margin: 0 auto; border: 1px solid #dbe2e8; background: #fff; }
---
<!-- _class: lead -->
<!-- _paginate: skip -->

<p class="eyebrow">Graduate research seminar</p>

# Every Graduate Student<br>Needs to Publish

<p style="font-size:30px;">Choosing a journal, outlining the paper,<br>and writing the abstract and introduction</p>

<p class="small rule" style="max-width:520px;">Dr. Dan Ames<br>Civil and Construction Engineering, Brigham Young University</p>

<!--
This talk encourages graduate students to publish their research and walks through the practical steps: what publishing means, why and where to do it, how a research paper is organized, and how to write the two hardest parts, the abstract and the introduction. Both follow the same five-part sequence, which is the core of the talk.
-->

---
<!-- _class: center -->

<div class="split" style="grid-template-columns:1.25fr 1fr;align-items:center;text-align:left;gap:44px;">
<img class="toon" src="images/you-can-do-it.jpg" alt="Cartoon of a very determined toddler on a beach clenching a fist">
<div>
<p class="eyebrow">First thing to remember</p>
<p class="big" style="font-size:100px;margin-bottom:22px;">Yes,<br>you can!</p>
<p style="font-size:27px;">Publishing is a learnable process with a known structure. It is not a talent that some people have and others lack.</p>
</div>
</div>

<!--
The first point is encouragement. Publishing a paper feels intimidating the first time, but it is a process with known steps and a known structure. Students who follow the structure and keep writing get published.
-->

---

# What are you going to write about?

<img class="strip" src="images/phd-grad-student.jpg" alt="PhD Comics strip: a timeline from before grad school to emeritus professor showing who decides what you research at each career stage" style="height:440px;">
<p class="credit">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>
<p class="small" style="text-align:center;margin-top:10px;">As a graduate student, your topic is mostly chosen for you. That is good news: you already have something to write about.</p>

<!--
The comic, from Piled Higher and Deeper by Jorge Cham, shows who decides what a researcher works on at each career stage. The graduate student researches whatever the professor wants. For the purpose of publishing this is an advantage: the student already has a funded, defined project to write about.
-->

---

# What exactly do we mean by "publish"?

<img class="strip" src="images/phd-publishing.png" alt="PhD Comics strip describing the business of scientific publishing: scientists give their work for free, volunteers review it for free, and the publisher bundles it and sells it back" style="height:470px;">
<p class="credit">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>

<!--
The comic, from Piled Higher and Deeper by Jorge Cham, gives a candid description of the business of scientific publishing: scientists give their work to the journal for free, volunteer scientists review it for free, and the publisher sells it back. The next slide describes the same process step by step.
-->

---

# How publishing works

<div class="split" style="grid-template-columns:1.05fr 1fr;"><div>
<p>A <strong>peer-reviewed journal article</strong>: a paper that other researchers in your field have reviewed and an editor has accepted.</p>
<ol>
<li>You write the paper and submit it to a journal.</li>
<li>An editor checks the scope and sends it to two or three volunteer reviewers.</li>
<li>Reviewers recommend: accept, revise, or reject.</li>
<li>You revise and respond to every comment.</li>
<li>The journal publishes it with a permanent DOI.</li>
</ol>
</div><div class="cards">
<div class="card"><b>Journal article</b>The standard of record. Peer reviewed, indexed, citable. This is the goal.</div>
<div class="card gold"><b>Conference paper or abstract</b>Good practice and good exposure. Often a first step toward the journal paper.</div>
<div class="card gold"><b>Thesis or dissertation</b>Required for the degree, but few people will read it. Each chapter can become a paper.</div>
</div></div>

<!--
In this talk, publishing means a peer-reviewed journal article. The process: the author submits, an editor checks that the paper fits the journal and sends it to volunteer reviewers, the reviewers recommend acceptance, revision, or rejection, the author revises and responds, and the accepted paper is published with a DOI. Conference papers and the thesis are valuable, but the journal article is the standard of record. A thesis written as a set of papers makes the journal submission much easier.
-->

---

# Why publish?

<div class="cards two" style="margin-top:6px;">
<div class="card"><b>You are considering a PhD</b>Or you are already in a PhD program. Publications are how doctoral work is measured, and they open doors to programs, fellowships, and jobs.</div>
<div class="card"><b>Your advisor needs it</b>If your professor does not yet have tenure ("continuing faculty status" at BYU), your papers matter to both of you.</div>
<div class="card"><b>Prestige and bragging rights</b>Your name on a paper in a respected journal stays on your CV for the rest of your career.</div>
<div class="card"><b>Longer-lasting impact</b>A published paper can be found, read, cited, and built on. Unpublished work mostly disappears.</div>
</div>
<p class="callout" style="margin-top:22px;">In every one of these cases, the answer is the same: you need to publish.</p>

<!--
Four reasons to publish. Students considering or enrolled in a PhD need publications. Faculty who do not yet have tenure, called continuing faculty status at BYU, depend on their students' papers. A publication carries prestige that lasts. And published work has a longer-lasting impact because others can find it, cite it, and build on it.
-->

---

# Where to publish?

<div class="split" style="grid-template-columns:1.1fr 1fr;"><div>
<p>Let your own reference list tell you:</p>
<ul>
<li><strong>Where do your cited authors publish?</strong></li>
<li><strong>Which journal shows up most in your literature review?</strong></li>
<li><strong>Search <a href="https://scholar.google.com">scholar.google.com</a></strong> for your key words. See which papers come up and where they were published.</li>
<li><strong>Ask your advisor</strong> which journals the people in your field read.</li>
</ul>
</div><div>
<div class="card" style="margin-bottom:16px;"><b>Good signs</b>Run by a professional society or established publisher. Indexed in Scopus or Web of Science. Your committee recognizes the name.</div>
<div class="card gold"><b>Warning signs</b>An unsolicited email inviting you to submit. Acceptance promised in days. A journal nobody you cite has published in.</div>
</div></div>
<p class="tiny" style="margin-top:14px;">Many journals now offer open access for a fee. Ask your advisor before agreeing to pay an article processing charge.</p>

<!--
The best guide to where to publish is the student's own reference list. Look at where the cited authors publish and which journal appears most often in the literature review. A keyword search on Google Scholar shows where similar work has appeared. Good journals are run by professional societies or established publishers and are indexed. Warning signs of a predatory journal include unsolicited invitations and promises of very fast acceptance. Open access fees should be discussed with the advisor first.
-->

---

# Journals to consider in civil and environmental engineering

<div class="cards three">
<div class="card"><b>ASCE Library</b>More than 30 journals across structures, geotechnical, transportation, construction, water resources, and computing. Examples: <i>Journal of Hydrologic Engineering</i>, <i>Journal of Water Resources Planning and Management</i>, <i>Journal of Computing in Civil Engineering</i>.</div>
<div class="card"><b>Water and environment</b><i>Journal of the American Water Resources Association</i>, <i>Water Resources Research</i>, <i>Journal of Hydrology</i>, <i>Environmental Modelling &amp; Software</i>.</div>
<div class="card"><b>Your own subfield</b>Every specialty has two or three journals that everyone reads. Your literature review will show you which ones they are.</div>
</div>
<p class="rule">Pick the target journal <strong>before</strong> you write. The journal sets your audience, your length limit, your reference style, and which papers you should be citing.</p>
<p class="tiny">Browse the ASCE list at <a href="https://ascelibrary.org/journals">ascelibrary.org/journals</a>.</p>

<!--
For civil and environmental engineering students, the ASCE Library publishes more than thirty journals covering every specialty area. Water resources students also publish in journals such as the Journal of the American Water Resources Association, Water Resources Research, Journal of Hydrology, and Environmental Modelling and Software. Every subfield has a few journals that everyone reads. The target journal should be chosen before writing begins, because it determines the audience, length, reference format, and which prior work to cite.
-->

---

# How to submit

<p>Every journal's website has the same four things. Example: <a href="https://www.sciencedirect.com/journal/environmental-modelling-and-software"><i>Environmental Modelling &amp; Software</i></a>.</p>
<div class="cards four" style="margin-top:10px;">
<div class="card"><b>1. Check the scope</b>Read "Aims and scope." If your topic is not named there, pick a different journal.</div>
<div class="card"><b>2. View existing articles</b>Skim recent issues. Does your paper look like these papers?</div>
<div class="card"><b>3. Read the author instructions</b>"Guide for authors" gives the length, sections, figures, and reference style.</div>
<div class="card gold"><b>4. Submit your paper</b>Upload through the online system with a short cover letter. Then wait for reviews.</div>
</div>
<p class="rule small">Expect a few months for the first decision. "Major revision" is good news: the editor is inviting you to fix the paper and send it back.</p>

<!--
Submitting follows the same four steps at every journal, shown here with Environmental Modelling and Software as the example. Check the aims and scope. Look at existing articles to see whether the paper fits. Read the guide for authors for length, structure, and formatting requirements. Then submit through the journal's online system. A first decision usually takes a few months, and a request for major revision is an invitation to improve and resubmit, not a rejection.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 1</p>

# The shape of a research paper

Six sections, and each one has a job

<!--
The next section covers how a research paper is organized, following the outline in the research paper template given to graduate students in the lab.
-->

---

# The outline

<table>
<tr><th style="width:21%;">Section</th><th>Its job</th></tr>
<tr><td><strong>Title and abstract</strong></td><td>One paragraph that can stand alone. Most readers will see only this.</td></tr>
<tr><td><strong>1. Introduction</strong></td><td>The problem, what has been done, the gap, and your goals. This includes the literature review.</td></tr>
<tr><td><strong>2. Methods</strong></td><td>What you planned to do, in enough detail that someone else could reproduce it.</td></tr>
<tr><td><strong>3. Results</strong></td><td>What happened. Clear and concise, one result for every method.</td></tr>
<tr><td><strong>4. Discussion</strong></td><td>What the results mean. Were they good? Bad? What do you wish was better?</td></tr>
<tr><td><strong>5. Conclusions</strong></td><td>Reflect the introduction: restate the problem and goals, say how you did or did not meet them, and point to future work.</td></tr>
<tr><td><strong>Acknowledgments, references</strong></td><td>Credit the funding source and the people who helped but are not co-authors.</td></tr>
</table>
<p class="small" style="margin-top:14px;">A thesis follows the same outline. The literature review may become its own chapter.</p>

<!--
A research paper has a title and abstract followed by five numbered sections: introduction, methods, results, discussion, and conclusions. The introduction states the problem and includes the literature review. Methods describe the plan in reproducible detail. Results report what happened. The discussion interprets the results. The conclusions mirror the introduction by restating the problem and goals and reporting whether they were met, with opportunities for future work. Acknowledgments credit funding sources and helpers who are not co-authors. A thesis uses the same structure.
-->

---

# Methods and results mirror each other

<div class="split" style="gap:26px;">
<div>
<h2>2. Methods: the plan</h2>
<div class="card" style="margin-bottom:14px;"><b>2.1 Design</b>Software or model design: architecture diagram, workflow diagram, novel functions, pseudo-code for key algorithms.</div>
<div class="card gold"><b>2.2 Experimental test case</b>How will you show that you met the goals in the introduction? Faster, more accurate, easier to use? Compared against what data?</div>
</div>
<div>
<h2>3. Results: what happened</h2>
<div class="card" style="margin-bottom:14px;"><b>3.1 Implementation</b>What you actually built: screen captures, the user experience, and where it departed from the design.</div>
<div class="card gold"><b>3.2 Test case results</b>The outcome of exactly the tests you proposed: the comparisons, timings, and usability results.</div>
</div>
</div>
<p class="rule small">This two-part pattern suits software and technology papers. For other studies the rule is the same: every method gets a result, and no result appears without a method.</p>

<!--
The methods and results sections should mirror each other. For a software or technology paper, the methods section has two parts: the design of the software or model, and the design of an experimental test case that will show whether the goals from the introduction were met. The results section then has the two matching parts: the implementation that was actually built, and the results of the test case. The general rule applies to any paper: each method has a corresponding result.
-->

---

# A software paper is not a user manual

<div class="split" style="grid-template-columns:1fr 1fr;"><div>
<p>It is not enough to describe the software you built. A journal article needs <strong>design, development, and experimental testing</strong>, at a level of detail that lets a reader duplicate the work.</p>
<p>Think of a chemistry paper: the experiment is described well enough for other scientists to verify the result and then build on it.</p>
</div><div>
<div class="card" style="margin-bottom:14px;"><b>The work should be</b>Novel, interesting, right for the journal's audience, clearly built on previous work, and a demonstrable advance for the field.</div>
<div class="card gold" style="margin-bottom:14px;"><b>Keep the title general</b>Concise and informative. Avoid abbreviations, and avoid naming your specific software: it narrows your readers and your citations.</div>
<div class="card gold"><b>Share the software and data</b>Include an availability section: name, developer, license, repository, and requirements.</div>
</div></div>

<!--
A common misconception in software and technology papers is that describing the tool is enough. Descriptions that read like a user manual are not journal articles. The paper should present design, development, and experimental validation in enough detail that a reader could duplicate the effort, in the same way a chemistry paper lets others verify an experiment. The work should be novel, suited to the journal, built on previous work, and an advance for the field. Titles should be concise and should generally avoid naming specific software. A software and data availability section should say where to get the tool and under what license.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 2</p>

# The introduction

Often the hardest part of the paper to write

<!--
The next section covers the introduction, which many students find the hardest part of the paper to write.
-->

---

# The introduction: what you imagine

<div class="split" style="grid-template-columns:1.2fr 1fr;align-items:center;gap:36px;">
<div>
<img class="toon" src="images/impressive-fog.jpg" alt="Cartoon of a smug graduate student holding up a page that is pouring fog into the room, beside a tower of thesauruses, while a dog looks on confused">
<p class="caption">"I added twelve more syllables. Now nobody can tell me I'm wrong."</p>
</div>
<div>
<p class="quote" style="font-size:21px;">"The epistemological ramifications of multi-scalar hydro-informatic paradigms necessitate a holistic reconceptualization of..."</p>
<p class="big" style="font-size:44px;margin-bottom:10px;">Impressive is not the goal.</p>
<p style="font-size:30px;"><strong>Clear</strong> is the goal.</p>
<p class="small rule">The reader should finish your introduction knowing exactly what problem you worked on and why it was worth doing.</p>
</div>
</div>

<!--
Students often imagine that an introduction must sound academic and impressive, with dense language and exhaustive coverage of the literature. The example sentence on the slide is invented to show the style to avoid. The goal of an introduction is clarity: the reader should finish it knowing what problem was addressed and why it matters.
-->

---

# The introduction: what it should be

<div class="split" style="grid-template-columns:1.15fr 1fr;align-items:center;">
<div class="funnel">
<div class="c1" style="width:100%;">1. The big-picture problem<span>Everyone agrees this matters</span></div>
<div class="c2" style="width:86%;">2. Your specific problem<span>The piece of it you care about</span></div>
<div class="c3" style="width:72%;">3. What has been done<span>The work you are building on</span></div>
<div class="c4" style="width:58%;">4. The gaps<span>What is still missing</span></div>
<div class="c5" style="width:44%;">5. Your goals<span>What this paper does</span></div>
</div>
<div>
<p style="font-size:30px;"><strong>Five simple pieces, stacked in order.</strong></p>
<p>Each one is narrower than the one before it. By the last piece, your research goal is the obvious next step.</p>
<p class="small rule">One or two paragraphs for each piece is usually enough. Numbered subsections are not required.</p>
</div>
</div>

<!--
A good introduction is five simple pieces stacked in order, each narrower than the last: the big-picture problem, the specific problem within it, what has already been done, the gaps that remain, and the research goals of the paper. When the pieces are in this order, the research goal reads as the natural next step. Each piece usually needs only a paragraph or two.
-->

---

# Five questions that organize the introduction

<div class="five">
<div class="row"><div class="n c1">1</div><div class="q">What is the big-picture problem?</div><div class="a">Start where any reader in your field will agree with you.</div></div>
<div class="row"><div class="n c2">2</div><div class="q">What is the specific problem we are interested in?</div><div class="a">Narrow to the part of the problem this paper is about.</div></div>
<div class="row"><div class="n c3">3</div><div class="q">What has been done already?</div><div class="a">The studies, methods, and tools that exist today.</div></div>
<div class="row"><div class="n c4">4</div><div class="q">What are the gaps in the science?</div><div class="a">What the existing work cannot do or has not answered.</div></div>
<div class="row"><div class="n c5">5</div><div class="q">What is our research plan?</div><div class="a">Your goals, stated plainly, aimed straight at the gap.</div></div>
</div>
<p class="callout" style="margin-top:18px;">Questions 1 through 4 <strong>are</strong> your literature review. You answer them with your own statements and back those statements up with citations.</p>

<!--
The introduction answers five questions in order. What is the big-picture problem? What is the specific problem of interest? What has been done already? What are the gaps in the science? What is the research plan? The first four questions, and especially the third and fourth, make up the literature review of the paper. The author answers them with assertions supported by citations.
-->

---

# Example 1: dinner

<div class="five">
<div class="row"><div class="n c1">1</div><div class="q">What is the big-picture problem?</div><div class="a">People need to eat.</div></div>
<div class="row"><div class="n c2">2</div><div class="q">What is your specific problem?</div><div class="a">I need to eat.</div></div>
<div class="row"><div class="n c3">3</div><div class="q">What has been done in the field?</div><div class="a">I ate breakfast and lunch.</div></div>
<div class="row"><div class="n c4">4</div><div class="q">What are the gaps?</div><div class="a">I have not had dinner.</div></div>
<div class="row"><div class="n c5">5</div><div class="q">What do I propose to do?</div><div class="a">I will go to Wendy's.</div></div>
</div>
<p class="small rule">The research version: "We will test five restaurants for grease content and use the results to find the best place for lunch."</p>

<!--
A deliberately simple example. Big picture: people need to eat. Specific problem: I need to eat. What has been done: I ate breakfast and lunch. The gap: I have not had dinner. The proposal: I will go to Wendy's. The structure holds even for a trivial problem. A slightly more research-like version is to test five restaurants for grease content and use the results to choose the best place for lunch.
-->

---

# Example 2: a dating app

<div class="five">
<div class="row"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Digital dating with smartphone apps is fraught with fraud.</div></div>
<div class="row"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a">It is difficult to guarantee a user's identity.</div></div>
<div class="row lit"><div class="n c3">3</div><div class="q">What has been done</div><div class="a">Some apps require a valid GPS location. Some require login through a social media account.</div></div>
<div class="row lit"><div class="n c4">4</div><div class="q">The gaps</div><div class="a">Nothing guarantees that the profile picture, description, account, or location is real.</div></div>
<div class="row"><div class="n c5">5</div><div class="q">What I propose to do</div><div class="a">Build an app that requires a short video introduction giving the username, the date, and the name of the app.</div></div>
</div>
<p class="callout" style="margin-top:16px;">The highlighted rows are <strong>your literature review</strong>: what exists, and what it cannot do.</p>

<!--
A second example with more substance. Big picture: dating apps are fraught with fraud. Specific problem: it is hard to guarantee a user's identity. What has been done: some apps check GPS location and some require login through a social media account. The gaps: none of these guarantee that the picture, description, account, or location is real. The proposal: an app that requires a short video introduction stating the username, date, and app name. The third and fourth rows, what exists and what it cannot do, are the literature review.
-->

---

# Examples 3 and 4: water resources

<table>
<tr><th style="width:23%;"></th><th style="width:38.5%;">Flood forecasting</th><th>Model interoperability</th></tr>
<tr><td><strong>1. Big picture</strong></td><td>Flooding is a major global problem.</td><td>Hydrologic models are not interoperable.</td></tr>
<tr><td><strong>2. Specific problem</strong></td><td>We need better flooding models.</td><td>This is partly due to a lack of data standards.</td></tr>
<tr><td><strong>3. What has been done</strong></td><td>The National Water Model and GEOGLOWS have been built.</td><td>WaterML and GML have been developed.</td></tr>
<tr><td><strong>4. The gaps</strong></td><td>The National Water Model under-predicts in snow-driven landscapes.</td><td>There is no standard for holding spatial and temporal data together.</td></tr>
<tr><td><strong>5. Research plan</strong></td><td>Build and test a snow model to integrate into the National Water Model.</td><td>Create and test such a standard.</td></tr>
</table>
<p class="small" style="margin-top:16px;">Try it now: write one sentence for each of the five rows for your own project.</p>

<!--
Two research examples side by side. For flood forecasting: flooding is a major global problem, better flooding models are needed, the National Water Model and GEOGLOWS exist, the National Water Model under-predicts in snow-driven landscapes, and the plan is to build and test a snow model to integrate into it. For model interoperability: models are not interoperable, partly because of a lack of data standards, WaterML and GML exist, no standard holds spatial and temporal data together, and the goal is to create and test one. Students should try writing the five sentences for their own project.
-->

---

# A real example: Snow Inspector

<div class="split" style="grid-template-columns:1.2fr 1fr;align-items:center;">
<div style="border:1px solid #c9d5df;border-radius:6px;padding:26px 30px;background:#fbfcfd;">
<p class="tiny" style="letter-spacing:1px;text-transform:uppercase;margin-bottom:14px;">Journal of the American Water Resources Association · Vol. 52, No. 4 · August 2016</p>
<p style="font-size:29px;font-weight:700;color:#002e5d;line-height:1.2;">Extracting Snow Cover Time Series Data from Open Access Web Mapping Tile Services</p>
<p class="small" style="margin-bottom:8px;">Jiří Kadlec, A. Woodruff Miller, and Daniel P. Ames</p>
<p class="tiny" style="margin:0;"><a href="https://doi.org/10.1111/1752-1688.12387">doi.org/10.1111/1752-1688.12387</a></p>
</div>
<div>
<p>The next five slides walk through this paper's introduction.</p>
<p>Open the paper and find each of the five parts for yourself. They are all there, in order, in about one page.</p>
</div>
</div>

<!--
The next slides use a published paper as a worked example: Kadlec, Miller, and Ames, 2016, Extracting Snow Cover Time Series Data from Open Access Web Mapping Tile Services, Journal of the American Water Resources Association, volume 52, number 4, pages 916 to 932. The introduction of this paper follows the five-part sequence in about one page. The slides summarize each part; readers should open the paper itself and find each part in the text.
-->

---

# Part 1: the big-picture problem

<div class="five">
<div class="row lit"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Snow covers a large and changing share of the Northern Hemisphere. Knowing where snow is <mark>improves hydrologic model forecasts</mark>.</div></div>
<div class="row dim"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a"></div></div>
<div class="row dim"><div class="n c3">3</div><div class="q">What has been done</div><div class="a"></div></div>
<div class="row dim"><div class="n c4">4</div><div class="q">The gaps</div><div class="a"></div></div>
<div class="row dim"><div class="n c5">5</div><div class="q">What this paper does</div><div class="a"></div></div>
</div>
<p class="rule small"><strong>In the paper:</strong> the opening paragraph. It gives the extent of snow cover, lists the fields that depend on it (climatology, hydrology, recreation), and cites a source for each claim. No reader will disagree with any of it.</p>

<!--
Part one of the Snow Inspector introduction is the opening paragraph. It states how much of the Northern Hemisphere is covered by snow, names the fields that depend on snow information, and ends with the point that accurate information about the presence or absence of snow improves hydrologic model forecasts. Each statement is supported by a citation.
-->

---

# Part 2: the specific problem

<div class="five">
<div class="row dim"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Knowing where snow is improves hydrologic forecasts.</div></div>
<div class="row lit"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a">Where a site is remote or a sensor costs too much, <mark>external snow data sources need to be used</mark>, and they must be comparable over time at a point or watershed.</div></div>
<div class="row dim"><div class="n c3">3</div><div class="q">What has been done</div><div class="a"></div></div>
<div class="row dim"><div class="n c4">4</div><div class="q">The gaps</div><div class="a"></div></div>
<div class="row dim"><div class="n c5">5</div><div class="q">What this paper does</div><div class="a"></div></div>
</div>
<p class="rule small"><strong>In the paper:</strong> the second paragraph. One "However" sentence turns the reader from the broad topic of snow to the narrower problem of getting snow data for a place where you have no sensor.</p>

<!--
Part two is the second paragraph. It narrows from snow in general to a specific problem: at a remote site, or where a sensor is too expensive, external snow data sources such as remote sensing products must be used, and their values need to be comparable through time at a point or watershed. A single sentence beginning with "However" makes the turn.
-->

---

# Part 3: what has been done

<div class="five">
<div class="row dim"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Knowing where snow is improves hydrologic forecasts.</div></div>
<div class="row dim"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a">Ungauged sites depend on external snow data sources.</div></div>
<div class="row lit"><div class="n c3">3</div><div class="q">What has been done</div><div class="a">Time series have been extracted from satellite snow datasets <mark>in many studies</mark>. Web applications such as CryoLand, LifeWatch, and NASA Reverb distribute snow data.</div></div>
<div class="row dim"><div class="n c4">4</div><div class="q">The gaps</div><div class="a"></div></div>
<div class="row dim"><div class="n c5">5</div><div class="q">What this paper does</div><div class="a"></div></div>
</div>
<p class="rule small"><strong>In the paper:</strong> three paragraphs. Notice the pattern: the authors make a statement ("this has been applied in many studies") and then cite six papers to back it up. They do not summarize the six papers one at a time.</p>

<!--
Part three covers what has been done. The paper states that extracting time series from multi-temporal satellite snow datasets has been applied in many studies and cites several of them together. It then describes existing web applications that distribute snow data, including CryoLand, LifeWatch, and NASA's Reverb tool. The authors make an assertion and support it with a group of citations instead of summarizing each cited paper.
-->

---

# Part 4: the gaps

<div class="five">
<div class="row dim"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Knowing where snow is improves hydrologic forecasts.</div></div>
<div class="row dim"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a">Ungauged sites depend on external snow data sources.</div></div>
<div class="row dim"><div class="n c3">3</div><div class="q">What has been done</div><div class="a">Many studies and several web applications exist.</div></div>
<div class="row lit"><div class="n c4">4</div><div class="q">The gaps</div><div class="a">One tool covers <mark>only Europe</mark> and only long-term seasonal means. Another lets you download many files, but you <mark>still process each file by hand</mark> to get a time series.</div></div>
<div class="row dim"><div class="n c5">5</div><div class="q">What this paper does</div><div class="a"></div></div>
</div>
<p class="rule small"><strong>In the paper:</strong> the gaps are woven into the same paragraphs as part 3. Each existing tool is described and then followed by a "However" or "While" sentence that says what it cannot do.</p>

<!--
Part four identifies the gaps. In this paper the gaps are woven into the same paragraphs that describe existing work. Each existing tool is described and then followed by a sentence stating its limitation: one covers only Europe and supports only long-term mean seasonal values, and another allows download of multiple files but still leaves the user to process each file manually for every time step to get a time series.
-->

---

# Part 5: what this paper does

<div class="five">
<div class="row dim"><div class="n c1">1</div><div class="q">Big-picture problem</div><div class="a">Knowing where snow is improves hydrologic forecasts.</div></div>
<div class="row dim"><div class="n c2">2</div><div class="q">Specific problem</div><div class="a">Ungauged sites depend on external snow data sources.</div></div>
<div class="row dim"><div class="n c3">3</div><div class="q">What has been done</div><div class="a">Many studies and several web applications exist.</div></div>
<div class="row dim"><div class="n c4">4</div><div class="q">The gaps</div><div class="a">Limited coverage, and time series still built by hand.</div></div>
<div class="row lit"><div class="n c5">5</div><div class="q">What this paper does</div><div class="a">Presents the design and development of <mark>a new web-based automated script</mark> that extracts snow cover time series from web map tile services, with a user interface and an API.</div></div>
</div>
<p class="rule small"><strong>In the paper:</strong> the final paragraph of the introduction begins "This article presents..." The goal answers the gap directly: the manual step is now automated, for any location.</p>

<!--
Part five is the final paragraph of the introduction, which begins "This article presents." It states that the paper presents the design and development of a new web-based automated script for extracting snow cover probability time series from web map tile services published by open access data sources, deployed as a web application with both a user interface and an application programming interface. The goal responds directly to the gap: the manual processing step is automated for any point location.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 3</p>

# The abstract

The same five-part idea, in one paragraph

<!--
The abstract uses nearly the same sequence as the introduction, compressed into one paragraph.
-->

---

# The abstract: one paragraph, about six sentences

<div class="five">
<div class="row"><div class="n c1">1</div><div class="q">One sentence</div><div class="a">The big-picture problem.</div></div>
<div class="row"><div class="n c2">2</div><div class="q">One sentence</div><div class="a">The specific problem we are interested in.</div></div>
<div class="row"><div class="n c3">3</div><div class="q">One sentence</div><div class="a">Our research goals.</div></div>
<div class="row"><div class="n c4">4</div><div class="q">One sentence</div><div class="a">The methods.</div></div>
<div class="row"><div class="n c5">5</div><div class="q">Two or three sentences</div><div class="a">Key results, both qualitative and quantitative. Include numbers.</div></div>
</div>
<div class="split" style="margin-top:16px;gap:24px;">
<p class="small" style="margin:0;"><strong>Length:</strong> 150 to 300 words. Check the journal's limit.<br><strong>Keywords:</strong> about five words or phrases.</p>
<p class="small" style="margin:0;"><strong>It must stand alone:</strong> no citations, and no abbreviations unless you define them in the abstract itself.</p>
</div>

<!--
The abstract is one paragraph with a specific sequence: one sentence on the big-picture problem, one on the specific problem, one on the research goals, one on the methods, and two or three sentences on the key results, both qualitative and quantitative. Journals typically allow between 150 and 300 words, so the limit should be checked. Abstracts are often read separately from the paper, so they must stand alone, without citations and without undefined abbreviations. About five keywords follow the abstract.
-->

---

# The abstract and the introduction line up

<table>
<tr><th style="width:8%;"></th><th style="width:46%;">Introduction (about a page)</th><th>Abstract (one paragraph)</th></tr>
<tr><td><strong>1</strong></td><td>The big-picture problem</td><td>The big-picture problem</td></tr>
<tr><td><strong>2</strong></td><td>The specific problem</td><td>The specific problem</td></tr>
<tr><td><strong>3</strong></td><td>What has been done already</td><td rowspan="2" style="color:#607286;vertical-align:middle;">Left out. The abstract has no literature review.</td></tr>
<tr><td><strong>4</strong></td><td>The gaps in the science</td></tr>
<tr><td><strong>5</strong></td><td>Our research plan and goals</td><td>Our research goals</td></tr>
<tr><td></td><td style="color:#607286;">Not in the introduction. No methods detail, no summary of results.</td><td>The methods, then the key results</td></tr>
</table>
<p class="callout" style="margin-top:18px;">The <strong>conclusions</strong> use the sequence a third time: restate the big-picture problem, the specific problem, and the goals, then say what the results mean for each.</p>

<!--
The abstract and the introduction line up. Both open with the big-picture problem and the specific problem, and both state the research goals. The introduction adds what has been done and the gaps, which the abstract leaves out. The abstract adds the methods and key results, which the introduction leaves out. The conclusions section uses the same sequence a third time, restating the problems and goals and explaining what the results mean for each.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 4</p>

# The dreaded literature review

It is smaller than you think

<!--
The next section covers the literature review, which students tend to overestimate.
-->

---

# The literature review

<div class="split">
<div>
<h2>What it is not</h2>
<ul>
<li>An <strong>annotated bibliography</strong> that summarizes each paper in turn.</li>
<li>A thorough analysis of <strong>everything ever written</strong> on your subject.</li>
<li>A <strong>box to check</strong>.</li>
</ul>
</div>
<div>
<h2>What it is</h2>
<p class="big" style="font-size:54px;margin-bottom:10px;">15 to 30 references</p>
<p>to key work that <strong>backs up your statements</strong>.</p>
<p style="font-size:34px;font-weight:800;color:#b4532a;">That's it!</p>
</div>
</div>
<p class="rule small">In a journal paper the literature review lives inside the introduction, in parts 3 and 4. You make the assertions. The references give you credibility.</p>

<!--
The literature review is not an annotated bibliography, not a complete analysis of everything written on the subject, and not a box to check. It is fifteen to thirty references to key work that back up the author's own statements. In a journal paper it sits inside the introduction, mainly in the parts on what has been done and what gaps remain. The author makes the assertions and the references provide credibility.
-->

---

# When do you need a citation?

<p>Write your paragraph, then look for your assertions.</p>
<p class="quote">"Clear skies are blue. This is due to scattered blue light travelling in small, short wavelengths."</p>
<div class="cards three" style="margin:16px 0;">
<div class="card"><b>1. It is self-evident</b>No citation needed.</div>
<div class="card"><b>2. Your own results back it up</b>Point to your figure or table.</div>
<div class="card gold"><b>3. Someone else's research backs it up</b>If only this one is true, you need a citation.</div>
</div>
<p class="quote">"Clear skies are blue. This is due to scattered blue light travelling in small, short wavelengths <mark>(NASA 2018)</mark>."</p>

<!--
To decide where citations belong, write the paragraph first and then look for assertions. For each assertion, decide which applies: it is self-evident, the author's own results support it, or someone else's research supports it. If only the third is true, the assertion needs a citation. In the example, the statement that clear skies are blue is self-evident, but the explanation involving scattered blue light relies on someone else's research, so it gets a citation.
-->

---

# Citing well

<div class="cards two">
<div class="card"><b>Referencing is persuasion</b>References are there to convince the reader that your assertions are sound, not to prove you did the reading.</div>
<div class="card"><b>Read before you cite</b>Never cite a paper you have not read. Citation errors copied from other reference lists are common and easy to spot.</div>
<div class="card"><b>Use a reference manager</b><a href="https://www.zotero.org">Zotero</a> is free and works with Word, Google Docs, and LaTeX. Do not type reference lists by hand.</div>
<div class="card gold"><b>If an AI tool suggested it, check it</b>AI assistants can invent references that look real. Find the paper, confirm it exists, and read it. Follow your journal's policy on disclosing AI use.</div>
</div>
<p class="tiny" style="margin-top:16px;">Gilbert, G. N. (1977). Referencing as persuasion. <i>Social Studies of Science</i>, 7(1), 113–122. · Simkin, M. V., and Roychowdhury, V. P. (2002). Read before you cite! arXiv:cond-mat/0212043.</p>

<!--
Four habits for citing well. First, references are a tool of persuasion: they convince the reader that the author's assertions are sound, as Gilbert described in 1977. Second, read every paper before citing it; Simkin and Roychowdhury showed in 2002 that citation errors propagate when authors copy references without reading them. Third, use a reference manager such as Zotero instead of typing references by hand. Fourth, verify any reference suggested by an AI tool, because these tools can produce references that do not exist, and follow the target journal's policy on disclosing AI assistance.
-->

---
<!-- _class: center -->

<p class="eyebrow">The dreaded literature review · secret information</p>
<p class="big" style="font-size:66px;max-width:1050px;margin:0 auto 26px;">Cite recent, appropriate research published in your target journal.</p>
<div class="cards three" style="text-align:left;">
<div class="card"><b>Editors appreciate it</b>It shows your paper is in scope, and it helps the journal's citation metrics.</div>
<div class="card"><b>Reviewers appreciate it</b>Your reviewers probably work in the same field and publish in the same journal.</div>
<div class="card gold"><b>It is a test</b>Cannot find any relevant papers in the journal? You are probably targeting the wrong journal.</div>
</div>

<!--
The "secret" of the literature review is to cite recent, relevant research published in the target journal. Editors appreciate it because it establishes that the paper is in scope and because it supports the journal's citation metrics. Reviewers are likely to work in the same field and will appreciate seeing their work recognized. It also works as a test: if no relevant papers can be found in the target journal, a different journal is probably a better fit.
-->

---

# A few requests about your writing

<div class="split">
<div>
<h2>Leave these out</h2>
<ul>
<li><strong>"in order to"</strong> → "to"</li>
<li><strong>"utilize"</strong> → "use"</li>
<li>Any word that adds no meaning to the sentence</li>
<li><strong>Contractions:</strong> write "do not" and "cannot"</li>
<li>Two spaces after a period</li>
</ul>
</div>
<div>
<h2>Do these</h2>
<ul>
<li>Write every <strong>figure caption</strong> as a complete sentence.</li>
<li>Keep each figure together with its caption.</li>
<li><strong>Define abbreviations</strong> at first use, and use them consistently.</li>
<li>List as <strong>authors</strong> everyone who made a significant contribution. Thank everyone else, and your funding source, in the acknowledgments.</li>
</ul>
</div>
</div>

<!--
A short list of writing requests. Avoid "in order to" and "utilize," along with any words that add no meaning. Avoid contractions in formal writing. Use one space after a period. Write figure captions as complete sentences and keep each figure with its caption. Define abbreviations at first use. List as authors those who made a significant contribution to the conception, design, execution, or interpretation of the study, and acknowledge other helpers and the funding source in the acknowledgments section.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 5</p>

# Now go do it

<!--
The final section returns to encouragement.
-->

---
# Don't be afraid!

<div class="split" style="grid-template-columns:1.2fr 1fr;align-items:center;gap:36px;">
<div>
<img class="toon" src="images/reviewer-two.jpg" alt="Cartoon of a nervous scientist clutching a manuscript at the foot of a staircase leading up to three stern judges holding giant red pens">
<p class="caption">"Reviewer 2 will see you now."</p>
</div>
<div>
<p style="font-size:28px;">How do you guarantee that you will <strong>not</strong> get published?</p>
<p class="big" style="font-size:60px;color:#b4532a;">Never submit your paper.</p>
<p class="small rule">Reviewers will find problems. That is their job, and their comments make the paper better. A rejection costs you a few weeks. An unsubmitted paper costs you the publication.</p>
</div>
</div>

<!--
The one guaranteed way to not get published is to never submit the paper. Peer review can feel intimidating, but reviewers' comments improve the paper, and a rejection only costs time before submitting elsewhere. A paper that is never submitted is never published.
-->

---
# Be confident in your work!

<img class="strip" src="images/phd-insignificant.png" alt="PhD Comics strip: a student is told the value of research is never immediately apparent and that in twenty years someone may find her work useful" style="height:300px;">
<p class="credit" style="margin-bottom:16px;">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>
<div class="cards three" style="text-align:left;">
<div class="card"><b>You know this topic</b>After a year or two on your project, you know it better than nearly anyone else.</div>
<div class="card"><b>Small steps count</b>Most papers are one clear, modest contribution. That is how science moves.</div>
<div class="card gold"><b>Your advisor is a co-author</b>You are not doing this alone. Ask for help early and often.</div>
</div>

<!--
The comic is from Piled Higher and Deeper by Jorge Cham. Students should be confident in their work. The value of research is often not apparent right away, and a paper may prove useful to someone years later, which is only possible if it has been published. A graduate student usually knows the project better than almost anyone, most papers make one modest and clear contribution, and the advisor is a co-author who shares the work.
-->

---
<!-- _class: lead -->
<!-- _paginate: skip -->

<div class="split" style="grid-template-columns:1fr 1.2fr;align-items:center;gap:40px;">
<div>
<p class="eyebrow">Last thing to remember</p>
<h1>Write <em>something</em><br>every day.</h1>
<p class="small rule">Big picture · Specific problem · What has been done · The gaps · Your goals</p>
</div>
<div>
<img class="toon" src="images/should-be-writing.jpg" alt="Cartoon of a very grumpy cat with one paw on a closed laptop" style="border:none;">
<p class="caption" style="color:#fff;font-size:30px;">"You should be writing."</p>
</div>
</div>

<!--
The closing advice is to write something every day. Regular, small amounts of writing finish papers. The five-part sequence, big picture, specific problem, what has been done, the gaps, and the goals, is the place to start.
-->
