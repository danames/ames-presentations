---
marp: true
theme: ames
size: 16:9
paginate: true
title: "Every Graduate Student Needs to Publish"
description: "How to choose a journal, outline a research paper, and write the abstract and introduction"
style: |
  section { background: #fff; color: #213447; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; font-size: 30px; line-height: 1.3; padding: 40px 56px 44px !important; justify-content: flex-start !important; }
  section:not(.lead):not(.divider):not(.center):not(.middle) > h1:first-child + * { margin-top: auto; }
  section:not(.lead):not(.divider):not(.center):not(.middle) > :last-child { margin-bottom: auto; }
  h1 { color: #002e5d; font-size: 50px; line-height: 1.1; margin: 0 0 14px; letter-spacing: -1px; }
  p { margin: 0 0 16px; }
  strong { color: #002e5d; }
  a { color: #0a5aa8; }
  ul, ol { padding-left: 32px; margin: 0; }
  li { margin: 0 0 16px; }
  em { font-style: italic; }
  section::after { color: #8a9aaa; font-size: 16px; right: 26px; bottom: 16px; }
  .eyebrow { font-size: 22px; letter-spacing: 1.5px; text-transform: uppercase; color: #a57a22; font-weight: 700; margin-bottom: 10px; }
  .credit { font-size: 16px; color: #607286; text-align: center; margin: 8px 0 0; }
  .tiny { font-size: 18px; line-height: 1.3; color: #607286; }
  mark { background: #ffe98a; color: inherit; padding: 0 5px; border-radius: 3px; }
  .c1 { background: #002e5d; } .c2 { background: #1d5a8e; } .c3 { background: #3d8a8a; } .c4 { background: #c49a45; } .c5 { background: #b4532a; }
  /* picture beside a few words */
  .pic { display: grid; grid-template-columns: 1.6fr 1fr; gap: 44px; align-items: center; }
  .pic.flip { grid-template-columns: 1fr 1.45fr; }
  .pic.even { grid-template-columns: 1.2fr 1fr; }
  .toon { display: block; width: 100%; border-radius: 10px; border: 1px solid #dbe2e8; }
  .strip { display: block; margin: 0 auto; border: 1px solid #dbe2e8; background: #fff; }
  .caption { font-size: 26px; font-style: italic; text-align: center; margin: 12px 0 0; }
  .say { font-size: 56px; line-height: 1.06; font-weight: 800; color: #002e5d; letter-spacing: -1.5px; margin: 0 0 18px; }
  .say.hot { color: #b4532a; }
  .huge { font-size: 112px; line-height: 0.98; font-weight: 800; color: #002e5d; letter-spacing: -3px; margin: 0; }
  .asks { list-style: none; padding: 0; }
  .asks li { font-size: 34px; line-height: 1.2; font-weight: 600; color: #002e5d; border-left: 8px solid #c49a45; padding: 4px 0 4px 18px; margin-bottom: 20px; }
  /* how publishing works */
  .flow { display: flex; align-items: stretch; gap: 0; margin: 30px 0 34px; }
  .flow div { flex: 1; color: #fff; font-weight: 800; font-size: 32px; text-align: center; padding: 44px 6px 44px 26px; clip-path: polygon(0 0, 88% 0, 100% 50%, 88% 100%, 0 100%, 12% 50%); margin-right: -14px; }
  .flow div:first-child { clip-path: polygon(0 0, 88% 0, 100% 50%, 88% 100%, 0 100%); padding-left: 6px; }
  .flow span { display: block; font-size: 19px; font-weight: 500; opacity: 0.92; margin-top: 6px; }
  /* shelf of journals */
  .shelf { display: flex; align-items: flex-end; justify-content: center; gap: 10px; border-bottom: 14px solid #8a6a3c; padding: 0 30px; margin: 6px 0 22px; }
  .shelf div { writing-mode: vertical-rl; transform: rotate(180deg); color: #fff; font-weight: 700; font-size: 23px; line-height: 1.1; width: 108px; display: flex; align-items: center; justify-content: center; text-align: center; padding: 18px 0; border-radius: 4px 4px 0 0; box-shadow: inset -8px 0 0 rgba(0,0,0,0.14); }
  .shelf .gold { color: #002e5d; }
  /* paper outline */
  .paper { display: grid; gap: 8px; }
  .paper div { display: grid; grid-template-columns: 330px 1fr; align-items: center; background: #f3f6f9; border-radius: 6px; overflow: hidden; font-size: 28px; }
  .paper b { color: #fff; padding: 13px 20px; font-size: 29px; }
  .paper span { padding: 0 22px; }
  /* mirror */
  .mirror { display: grid; grid-template-columns: 1fr 90px 1fr; gap: 18px 0; align-items: center; margin-top: 8px; }
  .mirror .h { font-size: 26px; text-transform: uppercase; letter-spacing: 1.5px; font-weight: 700; color: #a57a22; text-align: center; }
  .mirror .b { color: #fff; border-radius: 10px; padding: 30px 24px; text-align: center; font-size: 38px; font-weight: 800; }
  .mirror .b span { display: block; font-size: 23px; font-weight: 500; margin-top: 8px; opacity: 0.93; }
  .mirror .ar { text-align: center; font-size: 54px; color: #c49a45; font-weight: 800; }
  .chips { display: flex; gap: 16px; margin: 24px 0; }
  .chips div { flex: 1; color: #fff; text-align: center; font-size: 34px; font-weight: 800; border-radius: 10px; padding: 26px 10px; }
  /* five-part sequence */
  .five { display: grid; gap: 10px; }
  .five .row { display: grid; grid-template-columns: 56px 1fr; align-items: center; gap: 18px; border-radius: 8px; padding: 10px 18px 10px 12px; background: #f3f6f9; }
  .five .n, .part .n { width: 52px; height: 52px; border-radius: 50%; color: #fff; font-weight: 800; display: flex; align-items: center; justify-content: center; font-size: 28px; }
  .five .q { display: block; font-size: 18px; text-transform: uppercase; letter-spacing: 1.2px; font-weight: 700; color: #607286; }
  .five .a { display: block; font-size: 29px; line-height: 1.2; color: #002e5d; font-weight: 600; }
  .five.big .a { font-size: 36px; font-weight: 700; }
  .five.big .row { padding: 15px 20px 15px 14px; }
  .five .row.lit { background: #fff6e0; outline: 2px solid #c49a45; }
  .note { font-size: 26px; color: #a5501f; font-weight: 700; margin: 16px 0 0; text-align: center; }
  /* worked example */
  .part { display: flex; align-items: center; gap: 22px; margin-bottom: 30px; }
  .part .n { width: 92px; height: 92px; font-size: 52px; flex: none; }
  .part h1 { margin: 0; }
  .part .eyebrow { margin: 0 0 4px; }
  .pull { font-size: 50px; line-height: 1.28; color: #002e5d; font-weight: 600; border-left: 10px solid #c49a45; padding: 6px 0 6px 30px; margin: 0 0 30px; }
  .inpaper { font-size: 30px; color: #4a5d70; margin: 0; }
  .dots { display: flex; gap: 12px; position: absolute; left: 56px; bottom: 30px; }
  .dots { margin: 0 !important; }
  .dots i { width: 46px; height: 10px; border-radius: 5px; }
  .dots i:not([class]) { background: #dbe2e8; }
  .cite { border: 1px solid #c9d5df; border-radius: 8px; padding: 26px 30px; background: #fbfcfd; }
  /* abstract and introduction side by side */
  .line { display: grid; grid-template-columns: 190px repeat(7, 1fr); gap: 10px; align-items: stretch; margin-bottom: 16px; }
  .line .lab { font-size: 27px; font-weight: 800; color: #002e5d; display: flex; align-items: center; }
  .line .chip { color: #fff; border-radius: 8px; font-size: 23px; font-weight: 700; line-height: 1.15; text-align: center; padding: 34px 4px; display: flex; align-items: center; justify-content: center; }
  .line .chip.off { background: none; border: 2px dashed #c3ced8; color: #9aa8b5; font-weight: 500; }
  .c6 { background: #5b6b7a; }
  .quote { background: #f3f6f9; border-radius: 8px; padding: 18px 24px; font-size: 30px; font-style: italic; }
  .tiles { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
  .tiles div { color: #fff; border-radius: 10px; padding: 34px 28px; font-size: 38px; font-weight: 800; line-height: 1.1; }
  .tiles span { display: block; font-size: 23px; font-weight: 500; margin-top: 10px; opacity: 0.93; }
  .swap { display: grid; grid-template-columns: auto auto 1fr; gap: 22px 32px; align-items: center; font-size: 54px; font-weight: 800; }
  .swap s { color: #b4532a; text-decoration-thickness: 5px; }
  .swap i { color: #c49a45; font-style: normal; }
  .swap b { color: #002e5d; }
  section.lead { background: #002e5d; color: #fff; justify-content: center !important; }
  section.lead h1, section.lead strong { color: #fff; }
  section.lead h1 { font-size: 78px; line-height: 1.04; letter-spacing: -2px; }
  section.lead p { color: #d7e5f0; }
  section.lead .eyebrow, section.divider .eyebrow { color: #e2be71; }
  section.lead .toon { border: none; }
  section.divider { background: #002e5d; color: #fff; justify-content: center !important; }
  section.divider h1 { color: #fff; font-size: 76px; margin-bottom: 14px; letter-spacing: -2px; }
  section.divider p { color: #d7e5f0; font-size: 32px; }
  section.center { justify-content: center !important; text-align: center; }
  section.middle { justify-content: center !important; }
---
<!-- _class: lead -->
<!-- _paginate: skip -->

<p class="eyebrow">Graduate research seminar</p>

# Every Graduate Student<br>Needs to Publish!

<p style="font-size:30px;margin-top:26px;">Dr. Dan Ames · Civil and Construction Engineering · Brigham Young University</p>

<!--
This talk encourages graduate students to publish their research and walks through the practical steps: what publishing means, why and where to do it, how a research paper is organized, and how to write the two hardest parts, the abstract and the introduction. Both follow the same five-part sequence, which is the core of the talk.
-->

---
<!-- _class: middle -->

<div class="pic">
<img class="toon" src="images/you-can-do-it.jpg" alt="Cartoon of a very determined toddler on a beach clenching a fist">
<div>
<p class="eyebrow">First thing to remember</p>
<p class="huge">Yes,<br>you can!</p>
</div>
</div>

<!--
The first point is encouragement. Publishing a paper feels intimidating the first time, but it is a learnable process with known steps and a known structure. It is not a talent that some people have and others lack. Students who follow the structure and keep writing get published.
-->

---

# What are you going to write about?

<img class="strip" src="images/phd-grad-student.jpg" alt="PhD Comics strip: a timeline from before grad school to emeritus professor showing who decides what you research at each career stage" style="height:500px;">
<p class="credit">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>

<!--
The comic, from Piled Higher and Deeper by Jorge Cham, shows who decides what a researcher works on at each career stage. The graduate student researches whatever the professor wants. For the purpose of publishing this is an advantage: the student already has a funded, defined project to write about.
-->

---

# What exactly do we mean by "publish"?

<img class="strip" src="images/phd-publishing.png?v=2" alt="PhD Comics strip describing the business of scientific publishing: scientists give their work for free, volunteers review it for free, and the publisher bundles it and sells it back" style="height:500px;">
<p class="credit">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>

<!--
The comic, from Piled Higher and Deeper by Jorge Cham, gives a candid description of the business of scientific publishing: scientists give their work to the journal for free, volunteer scientists review it for free, and the publisher sells it back. The next slide shows the same process step by step.
-->

---

# We mean a peer-reviewed journal article

<div class="flow">
<div class="c1">Write</div>
<div class="c2">Submit</div>
<div class="c3">Review<span>2 or 3 volunteers</span></div>
<div class="c4">Revise<span>answer every comment</span></div>
<div class="c5">Published!<span>with a permanent DOI</span></div>
</div>

<p style="text-align:center;font-size:32px;">A conference paper is good practice. A thesis is required. <strong>The journal article is the goal.</strong></p>

<!--
In this talk, publishing means a peer-reviewed journal article: a paper that other researchers in the field have reviewed and an editor has accepted. The process: the author writes and submits, an editor checks that the paper fits the journal and sends it to two or three volunteer reviewers, the reviewers recommend acceptance, revision, or rejection, the author revises and responds to every comment, and the accepted paper is published with a permanent DOI. Conference papers are good practice and exposure, and the thesis is required for the degree, but the journal article is the standard of record. A thesis written as a set of papers makes the journal submission much easier.
-->

---

# Why publish?

<div class="pic even">
<img class="toon" src="images/trophy-paper.jpg" alt="Cartoon of a graduate student hoisting a journal overhead like a trophy while lab mates cheer">
<div>
<ul class="asks">
<li>Considering a PhD?</li>
<li>Professor without tenure yet?</li>
<li>Want some bragging rights?</li>
<li>Want your work to last?</li>
</ul>
<p class="say hot" style="font-size:44px;margin:0;">Then you need to publish!</p>
</div>
</div>

<!--
Four reasons to publish. Students considering or enrolled in a PhD need publications, which open doors to programs, fellowships, and jobs. Faculty who do not yet have tenure, called continuing faculty status at BYU, depend on their students' papers. A publication carries prestige that stays on a CV for a whole career. And published work has a longer-lasting impact because others can find it, cite it, and build on it. In every case the answer is the same: you need to publish.
-->

---

# Where to publish?

<div class="pic">
<img class="toon" src="images/rock-journal.jpg" alt="Cartoon of a rock guitarist on a concert stage reading a scholarly journal">
<div>
<p style="font-size:33px;">There is a journal for <em>everything</em>.</p>
<p style="font-size:33px;">Even the <strong>Biannual Online-Journal of Springsteen Studies</strong>.</p>
<p style="font-size:27px;color:#607286;">If that is not the right home for your paper, keep going…</p>
</div>
</div>

<!--
There is a scholarly journal for nearly every topic, including the Biannual Online-Journal of Springsteen Studies, known as BOSS. Most civil engineering papers will not fit there, so the next slides cover how to find the right journal.
-->

---

# Let your reference list tell you

<div class="pic even">
<img class="toon" src="images/journal-wall.jpg" alt="Cartoon of a student scratching their head in front of an enormous wall of journals, with one journal glowing">
<ul class="asks">
<li>Where do your cited authors publish?</li>
<li>Which journal shows up most in your literature review?</li>
<li>What comes up on Google Scholar for your key words?</li>
</ul>
</div>

<!--
The best guide to where to publish is the student's own reference list. Look at where the cited authors publish and which journal appears most often in the literature review. A keyword search on scholar.google.com shows where similar work has appeared, and the advisor knows which journals people in the field read. Good journals are run by professional societies or established publishers and are indexed in Scopus or Web of Science. Warning signs of a predatory journal include unsolicited email invitations and promises of acceptance within days. Many journals offer open access for a fee; discuss article processing charges with the advisor before agreeing to pay one.
-->

---

# A few to consider

<div class="shelf">
<div class="c1" style="height:260px;">Journal of Hydrologic Engineering</div>
<div class="c3" style="height:310px;">J. Water Resources Planning and Management</div>
<div class="c2" style="height:240px;">J. Computing in Civil Engineering</div>
<div class="c5" style="height:290px;">J. American Water Resources Association</div>
<div class="c1" style="height:250px;">Water Resources Research</div>
<div class="c3" style="height:220px;">Journal of Hydrology</div>
<div class="c2" style="height:300px;">Environmental Modelling &amp; Software</div>
<div class="c4 gold" style="height:270px;">Your subfield's journal</div>
</div>

<p style="text-align:center;font-size:32px;margin:0 0 16px;">Pick the journal <strong>before</strong> you write. For each candidate:</p>

<div class="chips" style="margin:0;">
<div class="c1" style="font-size:28px;padding:18px 10px;">Check the scope</div>
<div class="c3" style="font-size:28px;padding:18px 10px;">Skim recent articles</div>
<div class="c5" style="font-size:28px;padding:18px 10px;">Read author instructions</div>
</div>

<!--
For civil and environmental engineering students, the ASCE Library at ascelibrary.org/journals publishes more than thirty journals covering structures, geotechnical, transportation, construction, water resources, and computing, including the Journal of Hydrologic Engineering, the Journal of Water Resources Planning and Management, and the Journal of Computing in Civil Engineering. Water resources students also publish in the Journal of the American Water Resources Association, Water Resources Research, the Journal of Hydrology, and Environmental Modelling and Software. Every subfield has two or three journals that everyone reads. The target journal should be chosen before writing begins, because it determines the audience, the length limit, the reference style, and which prior work to cite. For each candidate journal, read the aims and scope (if the topic is not named there, pick a different journal), skim recent issues to see whether the paper looks like the papers the journal publishes, and read the guide for authors for length, sections, figures, and reference style. Environmental Modelling and Software is a good example to look at.
-->

---

# How to submit

<div class="pic even">
<img class="toon" src="images/submit-button.jpg" alt="Cartoon of a nervous student with eyes shut and one finger hovering over a big red button on a laptop">
<ul class="asks">
<li>Write a draft</li>
<li>Review with co-authors</li>
<li>Revise</li>
<li style="border-left-color:#b4532a;color:#b4532a;">Submit your paper!</li>
</ul>
</div>

<!--
Submitting follows four steps. Write a complete draft. Review it with the co-authors, starting with the advisor. Revise it based on their comments. Then submit: upload the paper through the journal's online system with a short cover letter. A first decision usually takes a few months, and a request for major revision is good news: the editor is inviting the author to fix the paper and send it back.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 1</p>

# The shape of a paper

Every section has one job

<!--
The next section covers how a research paper is organized, following the outline in the research paper template given to graduate students in the lab.
-->

---

# The outline

<div class="paper">
<div><b class="c6">Title and abstract</b><span>Most readers see only this</span></div>
<div><b class="c1">1. Introduction</b><span>The problem, the gap, your goals</span></div>
<div><b class="c2">2. Methods</b><span>What you planned to do</span></div>
<div><b class="c3">3. Results</b><span>What happened</span></div>
<div><b class="c4">4. Discussion</b><span>What it means: good, bad, wish it were better</span></div>
<div><b class="c5">5. Conclusions</b><span>Reflect the introduction. Did you meet your goals?</span></div>
<div><b class="c6">Acknowledgments</b><span>Funding, and everyone who helped</span></div>
</div>

<!--
A research paper has a title and abstract followed by five numbered sections. The abstract is one paragraph that can stand alone, and most readers will see only that. The introduction states the problem, what has been done, the gap, and the goals, and it includes the literature review. Methods describe the plan in enough detail that someone else could reproduce it. Results report what happened, clearly and concisely. The discussion interprets the results: were they good, bad, and what could be better? The conclusions mirror the introduction by restating the problem and goals, reporting whether they were met, and pointing to future work. Acknowledgments credit the funding source and people who helped but are not co-authors. A thesis follows the same outline, and its literature review may become a separate chapter.
-->

---

# Methods and results mirror each other

<div class="mirror">
<div class="h">2. Methods: the plan</div><div></div><div class="h">3. Results: what happened</div>
<div class="b c2">Design<span>architecture, workflow, algorithms</span></div><div class="ar">→</div><div class="b c3">Implementation<span>what you actually built</span></div>
<div class="b c2">Test case<span>how you will prove it works</span></div><div class="ar">→</div><div class="b c3">Test results<span>exactly those tests, reported</span></div>
</div>

<p style="text-align:center;margin-top:26px;">Every method gets a result. No result appears without a method.</p>

<!--
The methods and results sections should mirror each other. For a software or technology paper, the methods section has two parts. The first is the design of the software or model: an architecture diagram, a workflow diagram, novel functions, and pseudo-code for key algorithms. The second is the design of an experimental test case that will show whether the goals from the introduction were met: is the tool faster, more accurate, or easier to use, and compared against what data? The results section then has the two matching parts: the implementation that was actually built, with screen captures and any departures from the design, and the results of exactly the tests that were proposed. The general rule applies to any paper: each method has a corresponding result.
-->

---
<!-- _class: middle -->

<p class="eyebrow">Software and technology papers</p>
<p class="say" style="font-size:66px;">A paper is not a user manual.</p>

<div class="chips">
<div class="c1">Design</div>
<div class="c3">Development</div>
<div class="c5">Experimental testing</div>
</div>

<p style="font-size:32px;">Could another scientist <strong>duplicate your work</strong> from what you wrote?</p>

<!--
A common misconception in software and technology papers is that describing the tool is enough. Descriptions that read like a user manual are not journal articles. The paper should present design, development, and experimental testing in enough detail that a reader could duplicate the effort, in the same way a chemistry paper lets other scientists verify an experiment and then build on it. The work should be novel, interesting, suited to the journal's audience, clearly built on previous work, and a demonstrable advance for the field. Titles should be concise and informative, avoid abbreviations, and generally avoid naming the specific software, which narrows the readership. A software and data availability section should give the name, developer, license, repository, and requirements.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 2</p>

# The introduction

Often the hardest part to write

<!--
The next section covers the introduction, which many students find the hardest part of the paper to write.
-->

---

# The introduction: what you imagine

<div class="pic">
<div>
<img class="toon" src="images/impressive-fog.jpg" alt="Cartoon of a smug graduate student holding up a page that is pouring fog into the room, beside a tower of thesauruses, while a dog looks on confused">
<p class="caption">"I added twelve more syllables. Now nobody can tell me I'm wrong."</p>
</div>
<div>
<p class="say" style="font-size:46px;">Impressive is not the goal.</p>
<p class="say hot" style="font-size:46px;">Clear is the goal.</p>
</div>
</div>

<!--
Students often imagine that an introduction must sound academic and impressive, with dense language and exhaustive coverage of the literature. The goal of an introduction is clarity, not impressiveness. The reader should finish it knowing exactly what problem was addressed and why it was worth doing.
-->

---

# The introduction: what it should be

<div class="pic">
<img class="toon" src="images/stacked-stones.jpg" alt="Five smooth stones in different colors balanced in a stack on a beach">
<div>
<p class="say">Five simple pieces, stacked in order.</p>
<p>One or two paragraphs each.</p>
</div>
</div>

<!--
A good introduction is five simple pieces stacked in order: the big-picture problem, the specific problem within it, what has already been done, the gaps that remain, and the research goals of the paper. Each piece is narrower than the one before it, so by the last one the research goal reads as the obvious next step. Each piece usually needs only a paragraph or two, and numbered subsections are not required.
-->

---

# Organizing the introduction

<div class="five big">
<div class="row"><div class="n c1">1</div><div><span class="a">What is the big-picture problem?</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="a">What is your specific problem?</span></div></div>
<div class="row lit"><div class="n c3">3</div><div><span class="a">What has been done already?</span></div></div>
<div class="row lit"><div class="n c4">4</div><div><span class="a">What are the gaps?</span></div></div>
<div class="row"><div class="n c5">5</div><div><span class="a">What do you propose to do?</span></div></div>
</div>
<p class="note">3 and 4 are your literature review!</p>

<!--
The introduction answers five questions in order. What is the big-picture problem? Start where any reader in the field will agree. What is the specific problem of interest? Narrow to the part this paper is about. What has been done already? The studies, methods, and tools that exist today. What are the gaps in the science? What the existing work cannot do or has not answered. What is the research plan? The goals, stated plainly and aimed straight at the gap. The third and fourth questions make up the literature review of the paper. The author answers them with assertions supported by citations.
-->

---

# Example 1: dinner

<div class="pic even">
<img class="toon" src="images/dinner.jpg" alt="Cartoon of a hungry student holding a fork and knife over an empty plate, daydreaming about a cheeseburger">
<div class="five">
<div class="row"><div class="n c1">1</div><div><span class="q">Big picture</span><span class="a">People need to eat.</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="q">Specific problem</span><span class="a">I need to eat.</span></div></div>
<div class="row"><div class="n c3">3</div><div><span class="q">What has been done</span><span class="a">I ate breakfast and lunch.</span></div></div>
<div class="row"><div class="n c4">4</div><div><span class="q">The gap</span><span class="a">I have not had dinner.</span></div></div>
<div class="row"><div class="n c5">5</div><div><span class="q">What I propose</span><span class="a">I will go to Wendy's.</span></div></div>
</div>
</div>

<!--
A deliberately simple example. Big picture: people need to eat. Specific problem: I need to eat. What has been done: I ate breakfast and lunch. The gap: I have not had dinner. The proposal: I will go to Wendy's. The structure holds even for a trivial problem. A slightly more research-like version is to test five restaurants for grease content and use the results to choose the best place for lunch.
-->

---

# Example 2: a dating app

<div class="pic even" style="grid-template-columns:1fr 1fr;">
<img class="toon" src="images/dating-app.jpg" alt="Cartoon of a phone showing a dating profile of someone wearing an obvious fake nose, glasses, and moustache">
<div class="five">
<div class="row"><div class="n c1">1</div><div><span class="q">Big picture</span><span class="a">Dating apps are fraught with fraud.</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="q">Specific problem</span><span class="a">Who is this person, really?</span></div></div>
<div class="row lit"><div class="n c3">3</div><div><span class="q">What has been done</span><span class="a">GPS checks. Social logins.</span></div></div>
<div class="row lit"><div class="n c4">4</div><div><span class="q">The gap</span><span class="a">Neither proves a profile is real.</span></div></div>
<div class="row"><div class="n c5">5</div><div><span class="q">What I propose</span><span class="a">Require a short video introduction.</span></div></div>
</div>
</div>

<!--
A second example with more substance. Big picture: digital dating with smartphone apps is fraught with fraud. Specific problem: it is difficult to guarantee a user's identity. What has been done: some apps require a valid GPS location and some require login through a social media account. The gaps: nothing guarantees that the profile picture, description, account, or location is real. The proposal: build an app that requires users to post a short video introduction giving their username, the date, and the name of the app. The highlighted rows, what exists and what it cannot do, are the literature review.
-->

---

# Example 3: flood forecasting

<div class="five">
<div class="row"><div class="n c1">1</div><div><span class="q">Big picture</span><span class="a">Flooding is a major global problem.</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="q">Specific problem</span><span class="a">We need better flooding models.</span></div></div>
<div class="row lit"><div class="n c3">3</div><div><span class="q">What has been done</span><span class="a">The National Water Model and GEOGLOWS have been built.</span></div></div>
<div class="row lit"><div class="n c4">4</div><div><span class="q">The gap</span><span class="a">The National Water Model under-predicts in snow-driven landscapes.</span></div></div>
<div class="row"><div class="n c5">5</div><div><span class="q">Research plan</span><span class="a">Build and test a snow model to integrate into it.</span></div></div>
</div>

<!--
A research example. Flooding is a major global problem. Better flooding models are needed. The National Water Model and GEOGLOWS have been built. The National Water Model under-predicts in snow-driven landscapes. The plan is to build and test a snow model to integrate into the National Water Model.
-->

---

# Example 4: model interoperability

<div class="five">
<div class="row"><div class="n c1">1</div><div><span class="q">Big picture</span><span class="a">Hydrologic models are not interoperable.</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="q">Specific problem</span><span class="a">This is partly due to a lack of data standards.</span></div></div>
<div class="row lit"><div class="n c3">3</div><div><span class="q">What has been done</span><span class="a">WaterML and GML have been developed.</span></div></div>
<div class="row lit"><div class="n c4">4</div><div><span class="q">The gap</span><span class="a">No standard holds spatial and temporal data together.</span></div></div>
<div class="row"><div class="n c5">5</div><div><span class="q">Research goal</span><span class="a">Create and test such a standard.</span></div></div>
</div>
<p class="note">Your turn: write these five sentences for your own project.</p>

<!--
A second research example. Hydrologic models are not interoperable. This is due partly to a lack of data standards. WaterML and GML have been developed. There is no standard for holding spatial and temporal data together. The goal is to create and test such a standard. Students should now try writing one sentence for each of the five rows for their own project.
-->

---

# A real example: Snow Inspector

<div class="pic even">
<img class="toon" src="images/snow-satellite.jpg" alt="Cartoon of a snowy mountain valley with a satellite overhead and a laptop showing a line chart">
<div class="cite">
<p class="tiny" style="letter-spacing:1px;text-transform:uppercase;margin-bottom:12px;">Journal of the American Water Resources Association · August 2016</p>
<p style="font-size:31px;font-weight:700;color:#002e5d;line-height:1.2;">Extracting Snow Cover Time Series Data from Open Access Web Mapping Tile Services</p>
<p style="font-size:24px;margin-bottom:8px;">Jiří Kadlec, A. Woodruff Miller, and Daniel P. Ames</p>
<p class="tiny" style="margin:0;"><a href="https://doi.org/10.1111/1752-1688.12387">doi.org/10.1111/1752-1688.12387</a></p>
</div>
</div>

<!--
The next slides use a published paper as a worked example: Kadlec, Miller, and Ames, 2016, Extracting Snow Cover Time Series Data from Open Access Web Mapping Tile Services, Journal of the American Water Resources Association, volume 52, number 4, pages 916 to 932. The introduction of this paper follows the five-part sequence in about one page. The slides summarize each part; readers should open the paper itself and find each part in the text.
-->

---
<!-- _class: middle -->

<div class="part"><div class="n c1">1</div><div><p class="eyebrow">Snow Inspector · opening paragraph</p><h1>The big-picture problem</h1></div></div>

<p class="pull" style="border-left-color:#002e5d;">Snow covers a huge, changing share of the Northern Hemisphere. Knowing where it is <mark>improves hydrologic model forecasts</mark>.</p>

<p class="inpaper">Every claim has a citation, and no reader will disagree with any of it.</p>

<div class="dots"><i class="c1"></i><i></i><i></i><i></i><i></i></div>

<!--
Part one of the Snow Inspector introduction is the opening paragraph. It states how much of the Northern Hemisphere is covered by snow, names the fields that depend on snow information, such as climatology, hydrology, and recreation, and ends with the point that accurate information about the presence or absence of snow improves hydrologic model forecasts. Each statement is supported by a citation.
-->

---
<!-- _class: middle -->

<div class="part"><div class="n c2">2</div><div><p class="eyebrow">Snow Inspector · second paragraph</p><h1>The specific problem</h1></div></div>

<p class="pull" style="border-left-color:#1d5a8e;">Where a site is remote or a sensor costs too much, <mark>external snow data sources need to be used</mark>.</p>

<p class="inpaper">One "However" sentence turns the reader from snow in general to this narrower problem.</p>

<div class="dots"><i class="c1"></i><i class="c2"></i><i></i><i></i><i></i></div>

<!--
Part two is the second paragraph. It narrows from snow in general to a specific problem: at a remote site, or where a sensor is too expensive, external snow data sources such as remote sensing products must be used, and their values need to be comparable through time at a point or watershed. A single sentence beginning with "However" makes the turn.
-->

---
<!-- _class: middle -->

<div class="part"><div class="n c3">3</div><div><p class="eyebrow">Snow Inspector · next three paragraphs</p><h1>What has been done?</h1></div></div>

<p class="pull" style="border-left-color:#3d8a8a;">Snow time series have been extracted from satellite data <mark>in many studies</mark>. Web tools such as CryoLand, LifeWatch, and NASA Reverb share snow data.</p>

<p class="inpaper">One statement, then six citations to back it up. Not six summaries.</p>

<div class="dots"><i class="c1"></i><i class="c2"></i><i class="c3"></i><i></i><i></i></div>

<!--
Part three covers what has been done. The paper states that extracting time series from multi-temporal satellite snow datasets has been applied in many studies and cites several of them together. It then describes existing web applications that distribute snow data, including CryoLand, LifeWatch, and NASA's Reverb tool. The authors make an assertion and support it with a group of citations instead of summarizing each cited paper one at a time.
-->

---
<!-- _class: middle -->

<div class="part"><div class="n c4">4</div><div><p class="eyebrow">Snow Inspector · same paragraphs</p><h1>What are the gaps?</h1></div></div>

<p class="pull" style="border-left-color:#c49a45;">One tool covers <mark>only Europe</mark>. Another lets you download the files, but you <mark>still process each one by hand</mark>.</p>

<p class="inpaper">Each existing tool is followed by a "However" or "While" sentence saying what it cannot do.</p>

<div class="dots"><i class="c1"></i><i class="c2"></i><i class="c3"></i><i class="c4"></i><i></i></div>

<!--
Part four identifies the gaps. In this paper the gaps are woven into the same paragraphs that describe existing work. Each existing tool is described and then followed by a sentence stating its limitation: one covers only Europe and supports only long-term mean seasonal values, and another allows download of multiple files but still leaves the user to process each file manually for every time step to get a time series.
-->

---
<!-- _class: middle -->

<div class="part"><div class="n c5">5</div><div><p class="eyebrow">Snow Inspector · final paragraph</p><h1>What have I done?</h1></div></div>

<p class="pull" style="border-left-color:#b4532a;">"This article presents…" <mark>a new web-based automated script</mark> that extracts snow cover time series for any location.</p>

<p class="inpaper">The goal answers the gap directly: the by-hand step is now automated.</p>

<div class="dots"><i class="c1"></i><i class="c2"></i><i class="c3"></i><i class="c4"></i><i class="c5"></i></div>

<!--
Part five is the final paragraph of the introduction, which begins "This article presents." It states that the paper presents the design and development of a new web-based automated script for extracting snow cover probability time series from web map tile services published by open access data sources, deployed as a web application with both a user interface and an application programming interface. The goal responds directly to the gap: the manual processing step is automated for any point location.
-->

---
<!-- _class: divider -->
<!-- _paginate: skip -->

<p class="eyebrow">Part 3</p>

# The abstract

The same idea, in one paragraph

<!--
The abstract uses nearly the same sequence as the introduction, compressed into one paragraph.
-->

---

# The abstract: about six sentences

<div class="five big">
<div class="row"><div class="n c1">1</div><div><span class="a">The big-picture problem</span></div></div>
<div class="row"><div class="n c2">2</div><div><span class="a">The specific problem</span></div></div>
<div class="row"><div class="n c5">3</div><div><span class="a">Our research goals</span></div></div>
<div class="row"><div class="n c6">4</div><div><span class="a">The methods</span></div></div>
<div class="row"><div class="n c6">5</div><div><span class="a">Two or three key results, <mark>with numbers</mark></span></div></div>
</div>
<p class="note" style="color:#4a5d70;font-weight:500;">It must stand alone: no citations, no undefined abbreviations.</p>

<!--
The abstract is one paragraph with a specific sequence: one sentence on the big-picture problem, one on the specific problem, one on the research goals, one on the methods, and two or three sentences on the key results, both qualitative and quantitative. Journals typically allow between 150 and 300 words, so the limit should be checked. Abstracts are often read separately from the paper, so they must stand alone, without citations and without undefined abbreviations. About five keywords follow the abstract.
-->

---

# The abstract and the introduction line up

<div class="line" style="margin-top:26px;">
<div class="lab">Introduction</div>
<div class="chip c1">Big picture</div><div class="chip c2">Specific problem</div><div class="chip c3">What has been done</div><div class="chip c4">The gaps</div><div class="chip c5">Goals</div><div class="chip off">—</div><div class="chip off">—</div>
</div>
<div class="line">
<div class="lab">Abstract</div>
<div class="chip c1">Big picture</div><div class="chip c2">Specific problem</div><div class="chip off">—</div><div class="chip off">—</div><div class="chip c5">Goals</div><div class="chip c6">Methods</div><div class="chip c6">Key results</div>
</div>
<div class="line">
<div class="lab">Conclusions</div>
<div class="chip c1">Big picture</div><div class="chip c2">Specific problem</div><div class="chip off">—</div><div class="chip off">—</div><div class="chip c5">Goals: met?</div><div class="chip off">—</div><div class="chip c6">What they mean</div>
</div>

<p style="text-align:center;margin-top:24px;">Learn the sequence once. Use it three times.</p>

<!--
The abstract and the introduction line up. Both open with the big-picture problem and the specific problem, and both state the research goals. The introduction adds what has been done and the gaps, which the abstract leaves out because an abstract has no literature review. The abstract adds the methods and key results, which the introduction leaves out. The conclusions section uses the same sequence a third time, restating the problems and goals, reporting whether the goals were met, and explaining what the results mean.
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

# The literature review: what it isn't

<div class="pic">
<img class="toon" src="images/library-tower.jpg" alt="Cartoon of a tiny student looking up at an impossibly tall, teetering tower of old books in a library">
<ul class="asks">
<li>An annotated bibliography</li>
<li>Everything ever written on your subject</li>
<li>A box to check</li>
</ul>
</div>

<!--
The literature review is not an annotated bibliography that summarizes each paper in turn. It is not a thorough analysis of everything ever written on the subject. And it is not a box to check.
-->

---
<!-- _class: center -->

<p class="eyebrow">The literature review: what it is</p>
<p class="huge">15 to 30 references</p>
<p style="font-size:40px;margin:22px 0 26px;">to key work that <strong>backs up your statements</strong>.</p>
<p class="say hot" style="font-size:64px;margin:0;">That's it!</p>

<!--
The literature review is fifteen to thirty references to key work that back up the author's own statements. That is all. In a journal paper it sits inside the introduction, mainly in the parts on what has been done and what gaps remain. The author makes the assertions and the references provide credibility.
-->

---

# When do you need a citation?

<p class="quote">"Clear skies are blue. This is due to scattered blue light travelling in small, short wavelengths."</p>

<div class="chips" style="margin:20px 0;">
<div class="c6" style="font-size:27px;">It is self-evident<br><span style="font-weight:500;font-size:22px;">no citation</span></div>
<div class="c6" style="font-size:27px;">Your results back it up<br><span style="font-weight:500;font-size:22px;">no citation</span></div>
<div class="c5" style="font-size:27px;">Someone else's research backs it up<br><span style="font-weight:500;font-size:22px;">cite it!</span></div>
</div>

<p class="quote">"Clear skies are blue. This is due to scattered blue light travelling in small, short wavelengths <mark>(NASA 2018)</mark>."</p>

<!--
To decide where citations belong, write the paragraph first and then look for assertions. For each assertion, decide which applies: it is self-evident, the author's own results support it, or someone else's research supports it. If only the third is true, the assertion needs a citation. In the example, the statement that clear skies are blue is self-evident, but the explanation involving scattered blue light relies on someone else's research, so it gets a citation.
-->

---

# Citing well

<div class="tiles">
<div class="c1">Referencing is persuasion.<span>Citations convince the reader. They do not prove you did the reading.</span></div>
<div class="c2">Read before you cite.<span>Copied citation errors are common and easy to spot.</span></div>
<div class="c3">Use a reference manager.<span>Zotero is free. Never type a reference list by hand.</span></div>
<div class="c5">Check anything AI suggests.<span>AI tools can invent references that look real.</span></div>
</div>

<!--
Four habits for citing well. First, references are a tool of persuasion: they convince the reader that the author's assertions are sound, as Gilbert described in "Referencing as persuasion," Social Studies of Science, 1977. Second, read every paper before citing it; Simkin and Roychowdhury showed in "Read before you cite!" in 2002 that citation errors propagate when authors copy references without reading them. Third, use a reference manager such as Zotero, which is free and works with Word, Google Docs, and LaTeX. Fourth, verify any reference suggested by an AI tool, because these tools can produce references that do not exist. Find the paper, confirm it exists, read it, and follow the target journal's policy on disclosing AI assistance.
-->

---

# The dreaded literature review: secret information

<div class="pic">
<img class="toon" src="images/secret.jpg" alt="Cartoon of a professor whispering a secret behind a raised hand to a wide-eyed graduate student">
<p class="say hot" style="font-size:48px;margin:0;">Cite recent, appropriate research published in your target journal!</p>
</div>

<!--
The "secret" of the literature review is to cite recent, relevant research published in the target journal. Editors appreciate it because it establishes that the paper is in scope and because it supports the journal's citation metrics. Reviewers are likely to work in the same field and publish in the same journal. It also works as a test: if no relevant papers can be found in the target journal, a different journal is probably a better fit.
-->

---

# A few requests about your writing

<div class="swap" style="margin-top:10px;">
<s>in order to</s><i>→</i><b>to</b>
<s>utilize</s><i>→</i><b>use</b>
<s>don't, can't</s><i>→</i><b>do not, cannot</b>
<s>two spaces. After a period</s><i>→</i><b>one</b>
</div>

<p style="margin-top:30px;font-size:31px;">Captions are complete sentences. Define every abbreviation once.</p>

<!--
A short list of writing requests. Avoid "in order to" and "utilize," along with any words that add no meaning. Avoid contractions in formal writing. Use one space after a period. Write figure captions as complete sentences and keep each figure with its caption. Define abbreviations at first use and use them consistently. List as authors those who made a significant contribution to the conception, design, execution, or interpretation of the study, and thank other helpers and the funding source in the acknowledgments section.
-->

---

# Don't be afraid!

<div class="pic">
<div>
<img class="toon" src="images/reviewer-two.jpg" alt="Cartoon of a nervous scientist clutching a manuscript at the foot of a staircase leading up to three stern judges holding giant red pens">
<p class="caption">"Reviewer 2 will see you now."</p>
</div>
<div>
<p style="font-size:31px;">How to guarantee you will <strong>not</strong> get published:</p>
<p class="say hot" style="font-size:60px;">Never submit your paper!</p>
</div>
</div>

<!--
The one guaranteed way to not get published is to never submit the paper. Peer review can feel intimidating, but finding problems is the reviewers' job and their comments improve the paper. A rejection only costs a few weeks before submitting elsewhere. A paper that is never submitted is never published.
-->

---

# Be confident in your work!

<img class="strip" src="images/phd-insignificant.png" alt="PhD Comics strip: a student is told the value of research is never immediately apparent and that in twenty years someone may find her work useful" style="width:1120px;">
<p class="credit">"Piled Higher and Deeper" by Jorge Cham www.phdcomics.com</p>

<!--
The comic is from Piled Higher and Deeper by Jorge Cham. Students should be confident in their work. The value of research is often not apparent right away, and a paper may prove useful to someone years later, which is only possible if it has been published. A graduate student usually knows the project better than almost anyone, most papers make one modest and clear contribution, and the advisor is a co-author who shares the work.
-->

---

# Write *something* every day

<div class="pic">
<img class="toon" src="images/sand-laptop.jpg" alt="Cartoon of a person lying on a beach happily typing on a laptop sculpted from sand while a wave creeps toward it">
<p class="say" style="margin:0;">Anywhere.<br>On anything.</p>
</div>

<!--
The closing advice is to write something every day. Regular, small amounts of writing finish papers. The five-part sequence, big picture, specific problem, what has been done, the gaps, and the goals, is the place to start.
-->

---
<!-- _class: lead -->
<!-- _paginate: skip -->

<div class="pic">
<img class="toon" src="images/should-be-writing.jpg" alt="Cartoon of a very grumpy cat with one paw on a closed laptop">
<p class="say" style="color:#fff;font-size:66px;margin:0;">"You should be writing."</p>
</div>

<!--
A final reminder to go and write.
-->
