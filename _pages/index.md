---
layout: page
title: Home
id: home
permalink: /
---

## 你是本网站的第42个访客。欢迎你！

<p style="padding: 1em 1em; background: #f5f7ff; border-radius: 4px;">
<strong>网站引言：</strong><br>
Death Grips的主唱MC Ride表示，尽管他也有很喜爱的音乐家，比如吉米·亨德里克斯，但比起人类的成就，他更多受到自己及自己内心挣扎的激励。<br>
MC Ride (Death Grips) stated although he has favorite musicians such as Jimi Hendrix, he is more inspired by himself and his internal struggles rather than human achievements.
</p>



<strong>Recently updated notes</strong>

<ul>
  {% assign recent_notes = site.notes | sort: "last_modified_at_timestamp" | reverse %}
  {% for note in recent_notes limit: 5 %}
    <li>
      {{ note.last_modified_at | date: "%Y-%m-%d" }} — <a class="internal-link" href="{{ site.baseurl }}{{ note.url }}">{{ note.title }}</a>
    </li>
  {% endfor %}
</ul>

<style>
  .wrapper {
    max-width: 46em;
  }
</style>
