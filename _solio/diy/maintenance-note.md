---
layout: default
title: メンテナンスノート
description: 整備ログを時系列降順で表示します
category: solio
tags:
  - diy
  - maintenance
  - solio-ma26s
date: 2026-12-02 05:50:00 +0900
---

{% assign sorted_records = site.data.maintenance | sort: "date" | reverse %}
{% assign today = "now" | date: "%Y-%m-%d" %}

<div class="d-flex flex-wrap gap-2 mb-4" id="maintenance-filters">
  <button type="button" class="btn btn-sm btn-light active" data-filter="all">すべて</button>
  <button type="button" class="btn btn-sm btn-outline-info" data-filter="diy">DIY整備</button>
  <button type="button" class="btn btn-sm btn-outline-warning" data-filter="shop">ショップ整備</button>
</div>

<div class="list-group list-group-flush" id="maintenance-list">
  {% for item in sorted_records %}
    {% assign is_future = false %}
    {% if item.date > today %}
      {% assign is_future = true %}
    {% endif %}

    <div class="list-group-item bg-dark text-light border-secondary py-3 maintenance-item"
         data-performer="{{ item.performer }}">
      <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-1">
        <div class="d-flex flex-wrap align-items-center gap-2">
          <!-- 日付 -->
          <time class="font-monospace text-secondary small">{{ item.date }}</time>

          <!-- 未来の予定バッジ -->
          {% if is_future %}
            <span class="badge bg-primary">実施予定</span>
          {% endif %}

          <!-- DIY / ディーラー区分バッジ -->
          {% if item.performer == "diy" %}
            <span class="badge bg-info text-dark">DIY</span>
          {% elsif item.performer == "shop" %}
            <span class="badge bg-warning text-dark">ショップ</span>
          {% else %}
            <span class="badge bg-secondary">{{ item.performer }}</span>
          {% endif %}

          <!-- カテゴリー -->
          {% if item.category %}
            <span class="badge border border-secondary text-light fw-normal">{{ item.category }}</span>
          {% endif %}
        </div>

        <!-- 記事リンク / Coming Soon / リンクなし -->
        <div>
          {% if item.status == "done" and item.url != "" and item.url != nil %}
            <a href="{{ item.url | relative_url }}" class="btn btn-sm btn-outline-primary">
              関連記事を見る ＞
            </a>
          {% elsif item.status == "done" %}
            <span class="badge bg-secondary bg-opacity-50 text-light border border-secondary px-2 py-1">
              Coming Soon
            </span>
          {% endif %}
          <!-- status == "record_only" の場合は何も出力しない（リンクなし） -->
        </div>
      </div>

      <h5 class="mb-1 fs-6 fw-bold">{{ item.title }}</h5>

      {% if item.summary and item.summary != "" %}
        <p class="mb-1 small text-body-secondary">{{ item.summary }}</p>
      {% endif %}

      {% if item.note and item.note != "" %}
        <p class="mb-0 small text-secondary">
          <span class="text-info">メモ：</span>{{ item.note }}
        </p>
      {% endif %}
    </div>
  {% endfor %}
</div>

<script>
(() => {
  const filterButtons = document.querySelectorAll('#maintenance-filters [data-filter]');
  const items = document.querySelectorAll('.maintenance-item');

  filterButtons.forEach(btn => {
    btn.addEventListener('click', () => {
      const target = btn.dataset.filter;
      filterButtons.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');

      items.forEach(item => {
        if (target === 'all' || item.dataset.performer === target) {
          item.classList.remove('d-none');
        } else {
          item.classList.add('d-none');
        }
      });
    });
  });
})();
</script>