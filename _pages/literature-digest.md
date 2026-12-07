---
layout: archive
title: "Literature Digest / 文献精选"
permalink: /literature/
author_profile: true
---

[推送规则与栏目说明]({{ '/literature/rules/' | relative_url }})

## 月刊归档

{% assign digest_issues = site.pages | where: "literature_digest_issue", true | sort: "literature_digest_month" | reverse %}
{% for issue in digest_issues %}
- **{{ issue.literature_digest_month }}** · [{{ issue.title }}]({{ issue.url | relative_url }})
{% endfor %}
