---
title: "Newsletter"
permalink: /newsletter/
excerpt: "The week in AI products in one short email, every Sunday."
---

**One email every Sunday.** The week's most useful AI product news for students, the newest review or guide, and one question for you. It takes about five minutes to read and it is free.

{% if site.newsletter_form_url != "" %}
<iframe src="{{ site.newsletter_form_url }}" width="100%" height="620" frameborder="0" marginheight="0" marginwidth="0" title="Newsletter sign-up form">Loading…</iframe>
{% else %}
The sign-up form is being set up. Until then you can follow every new post through the [RSS feed](/feed.xml).
{% endif %}

## What you get

- **The Sunday wrap**: the stories that mattered, without the noise
- **One practical thing to try** that week
- **A reader poll** on which tool to review next

{% if site.poll_form_url != "" %}
## Vote: which tool should I review next?

<a href="{{ site.poll_form_url }}" class="btn btn--primary btn--large">Open the reader poll</a>
{% endif %}

Your email address is used only for this newsletter. You can unsubscribe at any time.
