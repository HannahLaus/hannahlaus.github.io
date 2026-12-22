
About · MD
---
layout: about
title: about
permalink: /
subtitle: 
 
profile:
  align: right
  image: 1688455118217.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Boltzmannstrasse 3</p>
    <p>Garching bei München</p>
    <p>Germany</p>
 
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
 
announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder
 
latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---
Welcome to my personal webpage. Thank you for visiting!
 
I am Hannah, a mathematician and PhD student working on **efficient inference for large language models**, in particular on compressing and quantizing the key-value (KV) cache. I like to take a practical problem, write it down as mathematics, and use what I learn to build something that works better.
 
I am supervised by [Felix Krahmer](https://www.etit.tu-darmstadt.de/stsl//fb_stsl/members_stsl/felix_krahmer.en.jsp) at [TU Munich](https://tum.de), [TU Darmstadt](https://www.tu-darmstadt.de) and the [Munich Center for Machine Learning (MCML)](https://mcml.ai). In spring 2025, I was a visiting fellow at [Harvard University](https://www.harvard.edu) in the group of [Flavio Calmon](https://people.seas.harvard.edu/~flavio/), where my work on KV cache quantization started. You can read more about my stay in this [blogpost](https://mcml.ai/news/2025-09-17-blogpost-hannah/).
 
## research interests
 
**KV cache compression and quantization.** While a language model generates text, it stores keys and values for every past token, and for long contexts this cache takes up a lot of GPU memory. I use ideas from signal processing, such as transform coding and reverse water-filling, to decide where the bits matter most for the output of attention. Our method AATC compresses the cache by about 5.8x with near-lossless accuracy ([paper](https://arxiv.org/abs/2608.14191), [code](https://github.com/HannahLaus/aatc-kv-cache-transform-coding)).
 
**From theory to hardware.** A smaller cache only pays off if the hardware can use it well. I am interested in how number formats, bit packing, block sizes and memory access determine whether a compression method is also fast in practice. I am currently learning to write GPU kernels in Triton, with the goal of building one for low-bit KV caches. I also enjoy experimenting with small quantized language models on a Raspberry Pi, where every megabyte counts.
 
**Mathematical foundations and reliability.** My earlier PhD work covers uncertainty quantification, from debiased estimators and confidence intervals to applications in medical imaging, and convergence guarantees for neural networks that solve inverse problems. It still shapes how I work: I want to know why a method works and when it can be trusted.
 
## background
 
I obtained my B.Sc. in Mathematics from [Goethe University Frankfurt](https://www.goethe-university-frankfurt.de/en) and my M.Sc. in Mathematics from [RWTH Aachen University](https://www.rwth-aachen.de), including a semester abroad at [POSTECH](https://www.postech.ac.kr/eng/index.do) in South Korea.
 
If you are interested in my research or in a collaboration, feel free to reach out to me via [E-mail](mailto:hannah.laus@tum.de) (preferably through your institution or company email address, so I know it is not spam). I am happy to talk, especially about quantization, efficient inference and hardware!
 
<!--Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](http://reddit.com). You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder.-->
 
<!--Put your address / P.O. box / other info right below your picture. You can also disable any of these elements by editing `profile` property of the YAML header of your `_pages/about.md`. Edit `_bibliography/papers.bib` and Jekyll will render your [publications page](/al-folio/publications/) automatically.-->
 
<!--Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them.-->
 
