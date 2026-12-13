---
layout: post
title: a post with bibliography
date: 2023-07-12 09:56:00-0400
description: an example of a blog post with bibliography
tags: formatting bib
categories: sample-posts
giscus_comments: true
related_posts: false
related_publications: false
---

To cite a publication in a blog post, use its BibTeX key from `_bibliography/papers.bib`. Replace `paper_key` and `another_key` in these [jekyll-scholar](https://github.com/inukshuk/jekyll-scholar) examples with keys from your bibliography.

{% raw %}

```liquid
{% cite paper_key %}
{% cite paper_key another_key %}
{% reference paper_key %}

{% quote paper_key %}
Insert the quoted passage here.
{% endquote %}
```

{% endraw %}

Set `related_publications: true` in the post's front matter to list the cited publications at the end of the post.

If you would like something more academic, check the [distill style post]({% post_url 2018-12-22-distill %}).
