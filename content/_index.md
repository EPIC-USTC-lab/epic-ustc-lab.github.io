---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  - block: hero
    content:
      title: |
        EPIC Lab
      text: |
        **EPIC 实验室**（**E**nergy-efficient · **P**arallel · **I**ntelligent · **C**omputing）隶属于中国科学技术大学 · 苏州高等研究院。我们研究如何让智能模型和应用在不同计算平台上<span class="epic-hero-accent">高效、可靠地运行</span>。

        研究涵盖高能效 AI 基础设施、端侧智能计算、智能体决策与执行以及天基智能计算。
    design:
      css_class: epic-ai-hero
      background:
        image:
          filename: epic-ai-hero.png
          filters:
            brightness: 1
          parallax: false
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['112px', '0', '112px', '0']
  
  - block: markdown
    content:
      title: 研究方向
      text: |
        - **高能效 AI 基础设施** · 面向异构算力优化大模型推理、资源调度与功耗。
        - **端侧智能计算** · 研究低比特量化、端侧模型部署与云边端协同。
        - **智能体决策与执行** · 研究多步任务规划、工具调用和智能体操作系统。
        - **天基智能计算** · 研究单星在轨处理、多星协同与星载计算可靠性。

        {{% cta cta_link=./research/ cta_text=查看研究方向 %}}
    design:
      columns: '1'

  - block: people
    content:
      title: 团队成员
      subtitle: 教师团队
      text: |
        实验室教师团队在计算机系统、人工智能与航天计算等领域开展研究与人才培养。
      user_groups:
        - 教师
      sort_by: Params.weight
      sort_ascending: true
    design:
      show_interests: true
      show_role: true
      show_social: true
      show_avatar: true
      text_align: center

  - block: collection
    content:
      title: 最新论文
      text: ""
      count: 5
      filters:
        folders:
          - publication
      offset: 0
      order: desc
    design:
      view: citation
      columns: '1'

  - block: collection
    content:
      title: 最新动态
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: card
      columns: '1'

  - block: markdown
    enabled: false  # 涉及合作信息，确认可公开后改为 true
    content:
      title: 合作伙伴
      subtitle: 产学研合作
      text: |
        <img src="/uploads/home/partners.png" alt="EPIC 实验室合作伙伴" loading="lazy">
    design:
      columns: '1'
      css_class: epic-partners

---
