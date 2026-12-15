
---
title: "Publications"
layout: page
permalink: /publications/

publications:
  - type: journal
    year: 2026
    title: "Language, Narrative, and Bias: ‘Deliveries’ and ‘Variations’ in Indian Cricket Broadcast"
    authors: "Prakash, V., & Kaushik, A."
    venue: "Communication & Sport"
    link: "https://doi.org/10.1177/21674795261504033"

  - type: journal
    year: 2026
    title: "Not a ‘silly point’: The gender differentiator in digital discourse and criticisms of India's cricket teams"
    authors: "Prakash, V., & Kaushik, A."
    venue: "Media Watch"
    details: "17(2), 305–326"
    link: "https://doi.org/10.1177/09760911251380942"

  - type: journal
    year: 2026
    title: "Akhadas and Media Logic: A Comparative Coverage of Maha Kumbh 2025"
    authors: "Prakash, V., & Kaushik, A."
    venue: "SJCC International Journal of Communication Research"
    details: "3(1), 9–28"
    link: "https://www.sjcc.ac.in/journal/articles/vol-3-issue-1/article-1.pdf"

  - type: conference
    year: 2025
    title: "Reimagining access: ONOS and the transformative role of librarians in India's scholarly future"
    authors: "Kaushik, A., Sarang, A., & Prakash, V."
    book_title: "Contemporary Innovations in Library Information Services and Technologies"
    pages: "pp. 350–358"
    publisher: "Integrity Education India"
---

<div class="publications-page" data-publications>

  <h1>Publications</h1>

  {% assign pub_years = page.publications | map: "year" | uniq | sort | reverse %}

  <nav class="pub-year-filters" aria-label="Filter publications by year">

    <button type="button"
            class="pub-year-filter"
            data-publication-filter="all"
            aria-pressed="true">
      All
    </button>

    {% for year in pub_years %}
      <button type="button"
              class="pub-year-filter"
              data-publication-filter="{{ year }}"
              aria-pressed="false">
        {{ year }}
      </button>
    {% endfor %}

  </nav>

  {% assign journals = page.publications | where: "type", "journal" %}

  {% if journals.size > 0 %}
  <section class="pub-category" data-publication-section>

    <h2>Peer-Reviewed Journal Articles</h2>

    <div class="pub-card-list">

      {% for pub in journals %}
      <article class="pub-card"
               data-publication-card
               data-year="{{ pub.year }}">

        <div class="pub-card__main">
          <h3 class="pub-card__heading">

            {% if pub.link %}
            <a class="pub-card__title-link"
               href="{{ pub.link | escape }}"
               target="_blank"
               rel="noopener noreferrer">
              {{ pub.title | escape }}
            </a>
            {% else %}
            <span class="pub-card__title-text">
              {{ pub.title | escape }}
            </span>
            {% endif %}

          </h3>

          <p class="pub-card__citation">
            {{ pub.authors | escape }} ({{ pub.year }}).
            <em>{{ pub.venue | escape }}</em>{% if pub.details %}, {{ pub.details | escape }}{% endif %}.
          </p>
        </div>

        <span class="year-badge pub-card__year">
          {{ pub.year }}
        </span>

      </article>
      {% endfor %}

    </div>
  </section>
  {% endif %}

  {% assign conferences = page.publications | where: "type", "conference" %}

  {% if conferences.size > 0 %}
  <section class="pub-category" data-publication-section>

    <h2>Conference Proceedings</h2>

    <div class="pub-card-list">

      {% for pub in conferences %}
      <article class="pub-card"
               data-publication-card
               data-year="{{ pub.year }}">

        <div class="pub-card__main">
          <h3 class="pub-card__heading">

            {% if pub.link %}
            <a class="pub-card__title-link"
               href="{{ pub.link | escape }}"
               target="_blank"
               rel="noopener noreferrer">
              {{ pub.title | escape }}
            </a>
            {% else %}
            <span class="pub-card__title-text">
              {{ pub.title | escape }}
            </span>
            {% endif %}

          </h3>

          <p class="pub-card__citation">
            {{ pub.authors | escape }} ({{ pub.year }}).
            In <em>{{ pub.book_title | escape }}</em>
            ({{ pub.pages | escape }}).
            {{ pub.publisher | escape }}.
          </p>
        </div>

        <span class="year-badge pub-card__year">
          {{ pub.year }}
        </span>

      </article>
      {% endfor %}

    </div>
  </section>
  {% endif %}

</div>
