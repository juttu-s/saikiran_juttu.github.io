---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "4rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/Resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: hero.jpg
          filters:
            brightness: 0.28
          size: cover
          position: center
          parallax: false

  - block: collection
    content:
      title: Recent work
      text: Autonomy stacks on real hardware, the safety layer, the planner and the perception that feeds them.
      count: 3
      filters:
        folders:
          - project
      order: desc
    design:
      view: article-grid
      fill_image: false
      columns: 3

  - block: collection
    content:
      title: Research
      filters:
        folders:
          - publication
    design:
      view: citation

  - block: markdown
    content:
      title: ''
      subtitle: ''
      text: |-
        <div class="text-center">

        **Looking for robotics engineer roles.** I like the work that ends up on a real robot rather than stopping at simulation.

        [Browse the projects](./projects/) · [Read the experience](./experience/) · [Email me](mailto:juttu.s@northeastern.edu)

        </div>
---
