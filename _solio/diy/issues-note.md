---
layout: default
title: 発生した問題一覧
nav_title: 問題一覧
description: 車両メンテナンス中に検知した不具合・気付きと、関連する整備記録を一覧表示します
category: solio
tags:
  - issues
  - maintenance
  - solio-ma26s
date: 2026-12-23 12:22:00 +0900
---

{% assign sorted_issues = site.data.issues | sort: "detected_date" | reverse %}

<div class="d-flex flex-wrap gap-2 mb-4" id="issue-filters" role="group" aria-label="問題ステータス絞り込み">
  <button type="button" class="btn btn-sm btn-light active" data-filter="all">すべて</button>
  <button type="button" class="btn btn-sm btn-outline-success" data-filter="resolved">解決済み</button>
  <button type="button" class="btn btn-sm btn-outline-warning" data-filter="monitoring">経過観察</button>
  <button type="button" class="btn btn-sm btn-outline-info" data-filter="scheduled">メンテナンス予定</button>
</div>

<div class="list-group list-group-flush" id="issue-list">
  {% for issue in sorted_issues %}
    {% assign issue_status = issue.status | default: "monitoring" %}
    {% assign collapse_id = "issue-related-" | append: forloop.index %}
    {% assign related_ids = issue.related_maintenance_ids %}

    <div class="list-group-item bg-dark text-light border-secondary py-3 issue-item"
         data-status="{{ issue_status }}">
      <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-1">
        <div class="d-flex flex-wrap align-items-center gap-2">
          <time class="font-monospace text-secondary small">{{ issue.detected_date }}</time>

          {% if issue_status == "resolved" %}
            <span class="badge bg-success">解決済み</span>
          {% elsif issue_status == "monitoring" %}
            <span class="badge bg-warning text-dark">経過観察</span>
          {% elsif issue_status == "scheduled" %}
            <span class="badge bg-info text-dark">メンテナンス予定</span>
          {% else %}
            <span class="badge bg-secondary">{{ issue_status }}</span>
          {% endif %}

          {% if related_ids and related_ids.size > 0 %}
            <span class="badge border border-secondary text-light fw-normal">
              関連整備 {{ related_ids.size }}件
            </span>
          {% endif %}
        </div>
      </div>

      <button type="button"
              class="btn btn-link p-0 text-start text-decoration-none text-light w-100 issue-toggle"
              data-bs-toggle="collapse"
              data-bs-target="#{{ collapse_id }}"
              aria-expanded="false"
              aria-controls="{{ collapse_id }}">
        <span class="d-flex justify-content-between align-items-start gap-2">
          <span class="fw-bold fs-6">{{ issue.title }}</span>
          <span class="text-secondary small flex-shrink-0">詳細・関連整備 ▾</span>
        </span>
      </button>

      {% if issue.symptom and issue.symptom != "" %}
        <p class="mt-1 mb-0 small text-secondary">{{ issue.symptom }}</p>
      {% endif %}

      <div class="collapse mt-3" id="{{ collapse_id }}">
        <div class="p-3 rounded bg-black bg-opacity-25 border border-secondary">
          <div class="small fw-semibold text-warning mb-2">関連するメンテナンス記録</div>

          {% if related_ids and related_ids.size > 0 %}
            <div class="list-group list-group-flush">
              {% for target_id in related_ids %}
                {% assign matched_records = site.data.maintenance | where: "id", target_id %}
                {% if matched_records.size > 0 %}
                  {% for m in matched_records %}
                    <div class="list-group-item bg-transparent text-light border-secondary px-0 py-2">
                      <div class="d-flex flex-wrap justify-content-between align-items-start gap-2">
                        <div>
                          <div class="d-flex flex-wrap align-items-center gap-2 mb-1">
                            <time class="font-monospace text-secondary small">
                              {{ m.date | default: m.scheduled_date }}
                            </time>
                            {% if m.performer == "diy" %}
                              <span class="badge bg-info text-dark">DIY</span>
                            {% elsif m.performer == "shop" %}
                              <span class="badge bg-warning text-dark">ショップ</span>
                            {% endif %}
                            {% if m.status == "planned" %}
                              <span class="badge bg-primary">予定</span>
                            {% endif %}
                          </div>
                          <div class="fw-semibold small">{{ m.title }}</div>
                          {% if m.summary and m.summary != "" %}
                            <div class="small text-secondary mt-1">{{ m.summary }}</div>
                          {% endif %}
                        </div>

                        <div class="flex-shrink-0">
                          {% if m.status == "done" and m.url != "" and m.url != nil %}
                            <a href="{{ m.url | relative_url }}" class="btn btn-sm btn-outline-primary">
                              関連記事を見る ＞
                            </a>
                          {% elsif m.status == "done" %}
                            <span class="badge bg-secondary bg-opacity-50 text-light border border-secondary px-2 py-1">
                              Coming Soon
                            </span>
                          {% elsif m.status == "record_only" %}
                            <span class="badge bg-secondary">記録のみ</span>
                          {% endif %}
                        </div>
                      </div>
                    </div>
                  {% endfor %}
                {% else %}
                  <div class="small text-secondary py-1">
                    整備ID「<code class="text-light">{{ target_id }}</code>」は maintenance.yml に未登録です。
                  </div>
                {% endif %}
              {% endfor %}
            </div>
          {% else %}
            <div class="small text-secondary">紐づくメンテナンス記録はありません。</div>
          {% endif %}
        </div>
      </div>
    </div>
  {% endfor %}
</div>

<script>
(() => {
  const filterButtons = document.querySelectorAll('#issue-filters [data-filter]');
  const items = document.querySelectorAll('.issue-item');

  filterButtons.forEach(btn => {
    btn.addEventListener('click', () => {
      const target = btn.dataset.filter;

      filterButtons.forEach(b => {
        b.classList.remove('active', 'btn-light');
        const filterType = b.dataset.filter;
        if (filterType === 'all') b.classList.add('btn-outline-light');
        if (filterType === 'resolved') b.classList.add('btn-outline-success');
        if (filterType === 'monitoring') b.classList.add('btn-outline-warning');
        if (filterType === 'scheduled') b.classList.add('btn-outline-info');
      });

      btn.classList.add('active');
      if (target === 'all') {
        btn.classList.remove('btn-outline-light');
        btn.classList.add('btn-light');
      }

      items.forEach(item => {
        const matches = target === 'all' || item.dataset.status === target;
        item.classList.toggle('d-none', !matches);
      });
    });
  });
})();
</script>