---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======

* Ph.D in Physics, École polytechnique fédérale de Lausanne (EPFL), July 2023 - Present
* M.S in Process Engineering — University of Colima. August 2019 - July 2021.
* B.S in Physics — University of Colima. August 2014 - June  2018.

Work experience
======
* 2023 - Present : Doctoral assistant
	* Ecole polytechnique fédérale de Lausanne (EPFL), Switzerland.

* 2018 - 2019, 2021 - 2022 : High-school teacher
	* Instituto Tecnológico de Monterrey, Campus Guadalajara
  
Skills
======
* Programming
	* Python
	* C
	* FPGA
* Lab skills
  * Ultra-high vacuum systems
  * Microscopy
  * X-ray spectroscopy
  * Process automatization
* Development of computational models
* Data analysis
* Numerical methods
* Statistics
* Technical writing and data visualization
* Analog and digital electronics
* Hands-on mechanical and electronic habilities

Publications
======
  <ul>{% for post in site.publications %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
{% assign sorted_talks = site.talks | sort: "date" | reverse %}
{% assign grouped_talks = sorted_talks | group_by: "title" %}

<ul>
{% for group in grouped_talks %}
  <li>
    <strong>{{ group.name }}</strong>
    <ul>
      {% for talk in group.items %}
        <li>
          {{ talk.type }}, {{ talk.venue }}{% if talk.location %}, {{ talk.location }}{% endif %} ({{ talk.date | date: "%Y" }})
        </li>
      {% endfor %}
    </ul>
  </li>
{% endfor %}
</ul>
  
<!--Teaching-->
<!--======-->
<!--  <ul>{% for post in site.teaching %}-->
<!--    {% include archive-single-cv.html %}-->
<!--  {% endfor %}</ul>-->
  
<!--Service and leadership-->
<!--======-->
<!--* Currently signed in to 43 different slack teams-->
