---
layout: default
title: Teaching
permalink: /teaching/
---

# Teaching

We are a strong advocate for free and open sharing of teaching and research artifacts to democratize education worldwide. Course materials are made available online wherever possible.

<section class="teaching">
  {%- assign groups = site.data.courses | group_by: "semester" -%}
  {%- for group in groups -%}
    <h2 class="teaching-semester">{{ group.name }}</h2>
    <div class="course-grid">
      {%- for c in group.items -%}
        <article class="course-card">
          {%- if c.url and c.url != "" -%}
            <a href="{{ c.url }}" class="course-card-link">
          {%- endif -%}
          {%- if c.image -%}
            <div class="course-card-image">
              <img src="{{ c.image }}" alt="{{ c.title }}">
            </div>
          {%- endif -%}
          <div class="course-card-content">
            <h3 class="course-card-title">{{ c.title }}{%- if c.code %} ({{ c.code }}){% endif %} - {{ c.level }}</h3>
            {%- if c.awards -%}
              <ul class="course-awards course-card-awards">
                {%- for a in c.awards -%}
                  <li class="course-award"><span class="course-award-icon" aria-hidden="true">🏆</span> {{ a }}</li>
                {%- endfor -%}
              </ul>
            {%- endif -%}
            {%- if c.description -%}
              <p class="course-card-desc">{{ c.description }}</p>
            {%- endif -%}
            {%- if c.highlights -%}
              <div class="course-card-highlights">
                {%- for h in c.highlights -%}
                  {%- assign label = h -%}
                  {%- if h == "slides" -%}{%- assign label = "Slides" -%}
                  {%- elsif h == "project" -%}{%- assign label = "Project" -%}
                  {%- elsif h == "tools" -%}{%- assign label = "Tools" -%}
                  {%- elsif h == "videos" -%}{%- assign label = "Demo Videos" -%}
                  {%- endif -%}
                  <span class="course-highlight-tag {{ h }}">{{ label }}</span>
                {%- endfor -%}
              </div>
            {%- endif -%}
            <br>
            {%- if c.url and c.url != "" -%}
              <span class="course-card-arrow">View course details and resources →</span>
            {%- endif -%}
          </div>
          {%- if c.url and c.url != "" -%}
            </a>
          {%- endif -%}
        </article>
      {%- endfor -%}
    </div>
  {%- endfor -%}
</section>
