+++
title = "Sidequest Sundays: trying out Typst"
description = "A jobless tinkerer swaps LaTeX resume templates for Typst and JSON."
date = 2026-12-15
updated = "2026-12-17"

[taxonomies]
tags = ["tutorial", "programming", "typst", "latex", "llm"]

[extra]
katex = true
quick_navigation_buttons = true
social_media_card = "img/social_cards/blog_sidequest_sundays_typst.jpg"
+++
As a perennially online person on a random Saturday morning, I was going through Hacker News when one submission caught my eye: [Portable Markdown -- A PDF Alternative.](https://news.ycombinator.com/item?id=50859578) In their words:

> Portable Markdown (PMD) is a document format you can edit as plain text. A single .pmd file holds the text, styles, fonts and images so PMD viewers can reproduce the same line and page breaks.

Which in itself isn't interesting. I failed to see the appeal of this over $\LaTeX$. Sure, editing multiple files for one document can be tedious, but the rich ecosystem and *decades* of samples for any issue one might face make up for it. I did compose all the presentations I gave during my master's course using $\LaTeX$ beamer. Couple of scrolls later, my thoughts were vindicated. Enter this user:

![Comment on Hacker News that reads "There is typst already, which imo is superior to pmd. But I can see why people would like pmd due to its simplicity."](img/hn-comment-tadasv.png)

Now I'm intrigued. I immediately clicked on the link to open their website at [https://typst.app](https://typst.app). I started using $\LaTeX$ in 2019, relatively later than expected for a STEM student of my age, and yet Typst's demos blew me away. So is this a lightweight typesetter that brings all the best parts of $\LaTeX$ and markdown based WYSIWYG editing? I hop over to their Wikipedia (Yes, I still do that) and it gets more interesting:

> Typst... was first published in 2022 by Laurenz Mädje and Martin Haug for their master's theses at Technische Universität Berlin.

Now I just had to try it out, marking the beginning of this side quest. I have used $\LaTeX$-based resume templates before. I tried Microsoft Word based templates, proprietary web editor based templates that promised ATS compatibility, and [modern-cv](https://ctan.org/pkg/moderncv) package based templates using $\LaTeX$ since 2019. I became a Claudio Ranieri level Tinkerman when it comes to resumes and templates (which is probably why I am still unemployed, he did land on a consistent lineup by the time he won the league with Leicester City, so maybe that's the key). At this point I do acknowledge that any LLM based agent on free tier usage limits could have given me a working template fit for my needs in five minutes, but where's the fun in that? 

### Rewriting *my* resume in Typst

I landed on this YouTube video: [Rewriting my resume in Typst](https://www.youtube.com/watch?v=Bwo1oX4wapE) from this blog post: [Learning Typst - Sumner Evans](https://sumnerevans.com/posts/programming/learning-typst/) and followed the steps, and there I was with a fully functional resume template written and rendered using Typst. Did this fulfil the quest objectives I set? It should have, but it didn't. My gripe here was simpler: that was good, but it didn't replace my existing workflow. 

From years of advice from my friends, my existing template was $\LaTeX$-based devoid of any colour or design. Be bland and boring, ATS parsers said. Out of sheer determination to avoid actually editing $\LaTeX$ files for every new job listing, I burned a few litres of water to land on a pipeline that takes JSON files as input and generates PDF files using pdf$\LaTeX$. Basically, [Jinja](https://jinja.palletsprojects.com/en/stable/) fills placeholders in a $\LaTeX$ template and produces a plain-text `.tex` file, which is then rendered using `pdflatex` on a sub-process launched by the same Python script. It worked, I even expanded it to support German labels using a separate $\LaTeX$ template and a `lang` key on the source JSON files. Do you see where this is going? 

This is where I stumbled upon this blog post (by the power of ~~friendship~~ indie web): [generating my résumé because i'm unemployed · fredrik](https://www.pvv.ntnu.no/~frero/blog/cv/) where the author used Typst as a skeleton file and JSON as the source. There's my precedent. Admittedly, here is where I pointed my favourite LLM at this problem because I already had a semblance of a custom JSON schema for my resume. This is now a minor refactor, because I also found this project: [typst-py documentation](https://typst-py.readthedocs.io/en/latest/), "*Python bindings to the typst <https://github.com/typst/typst>, a new markup-based typesetting system that is powerful and easy to learn.*" So my entire flow boiled down to this snippet:

```Python
source = (
    f"#let data = json({json.dumps('/' + <path to JSON>)})\n"
    '#import "<path to cv.typ>": render\n'
    "#render(data)\n"
).encode("utf-8")
<destination path>.parent.mkdir(parents=True, exist_ok=True)
typst.compile(source, root=str(ROOT), format="pdf", output=str(<destination path>))
```
### What did this solve?

This solved two problems for me. One, I no longer need two Jinja or $\LaTeX$ template files for German and English variants. Typst can take input labels from the JSON file directly, which meant that I just needed to adjust the language in that JSON file. A well-designed `cv.typ` handles all design related decisions instead of a separate `style.cls` file in addition to a `.tex` intermediate file. 

Two, I no longer need to reboot into my Linux partition just to use $\LaTeX$ binaries, because I never figured out TeX Live on Windows. I can't think of anyone who used Windows and figured out `~/texmf` integration for university's branded templates provided by their TeX users group. (Yes, I also still dual-boot. In 2026.) Typst, on the other hand is often a `pip install typst` away on either Linux or Windows, and the headache then would be `Path` handling on Windows.

Now I could try out Portable Markdown based templates as well, but ~~hallucinating~~ hacking together a Python interface that lets me pipe my existing JSON flow stays deferred as it is the Gwent game of this scenario. Quest fulfilled.
