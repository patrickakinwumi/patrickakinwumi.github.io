
---
layout: single
permalink: /about/
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am an interdisciplinary Artificial Intelligence and Machine Learning researcher and a Ph.D. student in Learning Sciences at [Clemson University](https://www.clemson.edu/), United States. My research centers on understanding learning and intelligence across biological and artificial systems. I am particularly interested in how computational neuroscience, cognitive modeling, and machine learning can advance our understanding of intelligence and inform the development of adaptive, interpretable, and trustworthy intelligent systems.

My academic background spans artificial intelligence, data analytics, and biochemistry, providing an interdisciplinary foundation for investigating intelligence from both computational and biological perspectives.

For more information about my research directions, please visit my [Research](/research.html) page.

## News

{% assign news_items = site.data.news | sort: "date" | reverse %}
{% for item in news_items %}
- **{{ item.date | date: "%b %Y" }}** — {{ item.content | markdownify | remove: '<p>' | remove: '</p>' }}
{% endfor %}

## Education

- **Ph.D. in Learning Sciences (In Progress)**  
  Clemson University, United States

- **MSc in Applied Artificial Intelligence and Data Analytics**

- **BSc in Biochemistry**

## Academic Activities

- [Research and Research Directions](/research.html)
- [Journal Articles and Conference Proceedings](/publications.html)
- [Research and Technical Projects](/projects.html)
- [Teaching and Mentoring](/teaching.html)
- [Honors and Awards](/awards.html)

## Academic and Professional Profiles

[Google Scholar](https://scholar.google.com/citations?user=SB7XBTwAAAAJ&hl=en) |
[ORCID](https://orcid.org/0009-0003-9777-7755) |
[GitHub](https://github.com/patrickakinwumi) |
[LinkedIn](https://www.linkedin.com/in/patrickakinwumi/) |
[Curriculum Vitae](https://docs.google.com/document/d/1MNk06BpxxIHfWjOQFIq0JRzWclBCjQ8p/edit)
