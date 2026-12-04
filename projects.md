---
layout: page
permalink: /projects/
---

<h1>Personal Projects</h1>

<p>A collection of personal projects, experiments and things I've enjoyed building.</p>

<div class="project-list">

  {% assign projects = site.projects | sort: "project_date" | reverse %}

  {% for project in projects %}

    <div class="project-row {% cycle 'image-left', 'image-right' %}">

      <div class="project-image">
        <img src="{{ project.image | relative_url }}" alt="{{ project.title }}">
      </div>

      <div class="project-content">

        <div class="writeup-meta">
          <span>{{ project.platform }}</span>
          <span>{{ project.difficulty }}</span>
        </div>

        <h2>{{ project.title }}</h2>

        <p>{{ project.description }}</p>

        <!-- <div class="project-date">
          {{ project.project_date | date: "%B %Y" }}
        </div> -->

      </div>

    </div>

  {% endfor %}

</div>