---
title: My Perspective
permalink: /my-perspective/
---

# My Perspective

<p class="lead">A reflection on what this capstone taught me about myself: how I plan, how I learn on my own, how I ask for help, and how I respond when things don't go the way I expect.</p>

## Starting from behind

I started this quarter behind. By the end of week 2, I was 7.5 hours short of where I needed to be, and I had spent the first week and a half catching up on what I had missed. When I met with my instructor, the feedback was direct: don't hide bad news, and reach out earlier when something goes wrong.

That was uncomfortable to hear, because my instinct when I fall behind is to quietly work harder and only report back once I've fixed it. The problem is that nobody can help with a problem they don't know about. I started writing my status reports differently: stating the hours I was short, what I deferred and why, and what I planned to do about it, even when the news wasn't good.

What I learned about myself is that I communicate best when I treat the work like a job rather than a class. Saying "I'm behind, and here is my plan" early turned out to be far less stressful than hoping no one would notice, and it made every later conversation with my instructor and expert easier.

## Letting go of the first idea

My first design was an interactive dashboard comparing a motif scan with a DNA language model. I liked it because it sounded impressive. But when I met with my expert, she asked questions I couldn't answer: which dataset, which model, how would I build the negative examples? Her advice was to pick one published paper, mimic it as closely as possible, and keep the scope small.

Dropping the dashboard felt like giving something up. In practice, it was the most useful decision of the quarter. Anchoring the project on Tang et al. settled almost every open question at once, and it gave me a benchmark to check my work against. Later, when my expert suggested replacing the written paper with a poster, I recognized the same pattern and adjusted faster.

I learned that I tend to start too big and decide the details later. I now know to start from a clear question and a source I can check against, and to treat a smaller, well-defined project as more valuable than a broader one with weak foundations.

## It was harder than I thought

I expected the hard part of the project to be the machine learning. Instead, it was everything around it. The data download kept failing, and one corrupted file cost me time before I learned to verify a checksum. Long training runs died whenever my terminal session closed. The authors' code needed an old version of TensorFlow that wouldn't install on current Python.

None of these problems were interesting, but each one could have stopped the project. I got better at solving them by testing assumptions cheaply before committing to them. My plan said training needed a Google Colab GPU. Before setting that up, I ran a small test on my laptop and found it was fast enough on its own, which saved me a whole layer of setup.

Some problems didn't show up until the end. When my capstone reviewer went through my code and results, he found numbers that were computed correctly but would still mislead a reader. My total training time looked like 18 hours, but two runs had kept counting while my laptop was asleep; the real figure was about 5. My error-analysis script still compared the motif scan with a model I had dropped, so nobody could reproduce the numbers on my poster from my code. Fixing those took longer than writing the original code.

What I learned about myself is that I'm more patient with frustrating problems than I thought, as long as I break them into small checks. If I did this project again, I would set up the unglamorous infrastructure, like resumable downloads and background processes, on day one instead of after it broke.

## Learning to trust a number

When my first reproduction came back at 0.9886 against the paper's 0.988, my first reaction was relief. My second was suspicion: was it close for the right reasons? That instinct turned out to matter. Later, I noticed that my numbers looked slightly better than the paper's, and the difference came down to how AUROC was being calculated, not to anything my model did better.

That experience changed how I treat results. I started asking whether a difference was real before talking about it, which led me to add bootstrap confidence intervals. Without them, I couldn't have said that a gap of 0.005 between two models was meaningful, and I might have overclaimed or dismissed it.

I learned that I'd rather be careful than impressive. A result I can defend is worth more than a better-looking one I can't explain, and that is the habit I want to carry into graduate research.

## From running experiments to telling a story

Once the experiments were done, I assumed the poster would be the easy part. It wasn't. At my week 6 stand-up meeting, I showed charts that supported my conclusion, and the feedback was that bar charts were the easiest to follow. When I met with my expert about the poster, she pushed further: the poster needed a clear story, it needed to explain the background in plain words, and it needed to state why I chose this paper and this method.

Rebuilding my figures taught me that the accurate chart isn't always the clear one. My first error-analysis figure was a scatter plot of 17,453 sequences; the version on the poster is two bars. Writing the story section forced me to explain DNA, motifs, and binding in a way someone outside bioinformatics could follow, which showed me which parts I understood well and which parts I had only memorized.

I learned that communicating a result is a separate skill from producing it, and one I'm still building. Explaining my work to someone who hasn't seen it is now part of how I check that I understand it.

## Where this points me

My goal is a master's degree in bioinformatics and computational biology, and this capstone was a small version of what graduate research looks like: read a published study, rebuild it from public data, and test something new on top of it. Doing that full cycle on my own showed me I enjoy the careful, detailed side of the work more than I expected.

Researching graduate programs for my career preparation showed me that many programs expect applicants to have contacted labs or to have research experience. This project gives me something concrete to point to when I do, along with a public repository and a poster that show the work instead of just describing it.

What I learned about myself is that I'm ready to keep going in this direction. I know how I work best now: start from a clear question, check my assumptions early, say so when I'm behind, and don't trust a result until I can explain it.
