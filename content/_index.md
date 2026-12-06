---
title: ''
summary: ''
date: 2026-11-24
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/Romanchuk_CV.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: small
        shape: circle
  - block: content-collection
    id: recent
    content:
      title: 'Recent publications'
      text: ''
      count: 5
      filters:
        folders:
          - publications
      sort_by: Date
      sort_ascending: false
      archive:
        enable: true
        text: 'All publications'
        link: /publications/
    design:
      view: citation
      columns: '1'
  - block: markdown
    id: explore
    content:
      title: 'On this site'
      subtitle: ''
      text: |-
        - **[Research](/research/)** — methods and current lines of work
        - **[Publications](/publications/)** — complete list of journal articles, with DOIs
        - **[Ukrainian journals](/ukrainian-journals/)** — articles indexed by the Vernadsky National Library of Ukraine, with full-text links
        - **[Zenodo archive](/zenodo/)** — open-access copies of articles and conference papers deposited on Zenodo
        - **[Books and manuals](/books/)** — monographs and teaching editions, each with a DOI and an open landing page
        - **[Patents](/patents/)** — 14 patents of Ukraine for inventions and utility models, 1998–2016
        - **[Conference proceedings](/conferences/)** — 14 volumes of the Odesa conferences (2010–2016), full texts on Zenodo
        - **[Talks and posters](/talks/)** — conference presentations, with PDFs
        - **[CV](/experience/)** — positions, education, awards, editorial and expert activity
        - **[CPD](/cpd/)** — accredited courses, conferences and webinars (continuing professional development)
    design:
      columns: '1'
---
