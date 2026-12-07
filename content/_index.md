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
        link: /publications/articles/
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
        - **[Publications](/publications/)** — all publications, grouped by type:
          [journal articles](/publications/articles/) (Scopus, Web of Science, NBUV, other) ·
          [monographs and chapters](/publications/monographs/) ·
          [teaching editions](/publications/teaching/) ·
          [patents](/patents/) ·
          [conference proceedings](/conferences/) ·
          [presentations](/talks/)
        - **[CV](/experience/)** — positions, education, awards, editorial and expert activity
        - **[CPD](/cpd/)** — accredited courses, conferences and webinars (continuing professional development)
    design:
      columns: '1'
---
