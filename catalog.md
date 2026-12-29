---
layout: page
title: Services
permalink: /services/
---

<p class="section-lead mb-5">Aircraft and helicopter spare parts supply, repairs, inventory management and logistics services — delivered for private and commercial operators, part-145 companies, MROs, teardown companies and brokers.</p>

<div class="row g-4">
    {% assign catalog = site.pages | where_exp: "item" , "item.path contains 'catalog/'" | sort: "title" %}
    {% for page in catalog %}
        <div class="col-12 col-md-6 col-xl-4 reveal {% if forloop.index == 2 %}reveal-d1{% elsif forloop.index == 3 %}reveal-d2{% endif %}">
            <div class="svc-card h-100">
                <div class="img-wrap"><img src="{{ site.baseurl }}{{ page.img }}" alt="{{ page.title }}" loading="lazy" /></div>
                <div class="card-body">
                    <div class="card-index">SVC-{{ forloop.index | prepend: '0' | slice: -2, 2 }}</div>
                    <h3 class="card-title">{{ page.title }}</h3>
                    <p class="card-text">{{ page.desc }}</p>
                    <div class="mt-3"><a href="{{ site.baseurl }}/contacts/" class="btn btn-hazard btn-sm">REQUEST</a></div>
                </div>
            </div>
        </div>
    {% endfor %}
</div>
