---
layout: default
title: 燃費改善ロードマップ（年次比較・施策×課題連動）
nav_title: 燃費改善ロードマップ
description: スズキ ソリオ（MA26S）の1年幅・年次重ね描き燃費グラフと燃費関連ログを連動させた改善ロードマップ。
category: solio
tags:
  - solio
  - ma26s
  - fuel-economy
  - roadmap
  - maintenance
  - issues
date: 2026-12-24T08:44:00+09:00
is_project_top: true
---

<div class="container py-4" data-bs-theme="dark">
  <div class="mb-4">
    <h1 class="h3 fw-bold mb-2">燃費改善ロードマップ</h1>
    <p class="text-secondary mb-0">
      季節変動に惑わされず「去年の同じ時期より伸びているか」を確認するための 1 年幅・年次重ね描きグラフと、
    </p>
  </div>

  <!-- サマリーカード -->
  <div class="row g-3 mb-4" id="roadmap-summary">
    <div class="col-6 col-lg-3">
      <div class="card bg-body-tertiary border-secondary h-100">
        <div class="card-body">
          <div class="small text-secondary">1年目 平均実燃費</div>
          <div class="fs-4 fw-bold text-info" id="kpi-y1-avg">-- km/L</div>
          <div class="small text-secondary" id="kpi-y1-range">基準期間</div>
        </div>
      </div>
    </div>
    <div class="col-6 col-lg-3">
      <div class="card bg-body-tertiary border-secondary h-100">
        <div class="card-body">
          <div class="small text-secondary">2年目 平均実燃費</div>
          <div class="fs-4 fw-bold text-success" id="kpi-y2-avg">-- km/L</div>
          <div class="small text-secondary" id="kpi-y2-diff">前年比 --</div>
        </div>
      </div>
    </div>
    <div class="col-6 col-lg-3">
      <div class="card bg-body-tertiary border-secondary h-100">
        <div class="card-body">
          <div class="small text-secondary">直近の実燃費</div>
          <div class="fs-4 fw-bold text-light" id="kpi-latest">-- km/L</div>
          <div class="small text-secondary" id="kpi-latest-date">--</div>
        </div>
      </div>
    </div>
    <div class="col-6 col-lg-3">
      <div class="card bg-body-tertiary border-secondary h-100">
        <div class="card-body">
          <div class="small text-secondary">ロードマップ対象件数</div>
          <div class="fs-4 fw-bold text-warning" id="kpi-item-count">0 件</div>
          <div class="small text-secondary">maintenance + issues</div>
        </div>
      </div>
    </div>
  </div>

  <!-- 年次重ね描きグラフ -->
  <div class="card bg-body-tertiary border-secondary mb-4">
    <div class="card-header d-flex flex-wrap justify-content-between align-items-center gap-2 border-secondary">
      <div>
        <div class="fw-bold">年次重ね描き実燃費グラフ（1年幅・経過日数 0〜365日）</div>
        <div class="small text-secondary">ラインをタップ／クリックするか、下の年次ボタンで連動リストを絞り込み</div>
      </div>
      <div class="btn-group btn-group-sm flex-wrap" role="group" aria-label="年次フィルタ" id="year-filter-buttons">
        <button type="button" class="btn btn-outline-light active" data-year="all">すべて</button>
      </div>
    </div>
    <div class="card-body">
      <div style="position: relative; height: 340px;">
        <canvas id="yearlyOverlayChart"></canvas>
      </div>
      <div class="small text-secondary mt-3">
        ※ 初回給油日からの経過日数で年次分割して重ねています。
      </div>
    </div>
  </div>

  <!-- リスト絞り込みコントロール -->
  <div class="card bg-body-tertiary border-secondary mb-4">
    <div class="card-body">
      <div class="row g-2 align-items-center">
        <div class="col-12 col-md-auto">
          <span class="fw-bold small text-light">表示フィルタ：</span>
        </div>
        <div class="col-auto">
          <div class="btn-group btn-group-sm" role="group" id="kind-filter-buttons">
            <button type="button" class="btn btn-outline-secondary active" data-kind="all">すべて</button>
            <button type="button" class="btn btn-outline-info" data-kind="maintenance">施策 (maintenance)</button>
            <button type="button" class="btn btn-outline-danger" data-kind="issues">課題 (issues)</button>
          </div>
        </div>
        <div class="col-auto">
          <select class="form-select form-select-sm bg-dark text-light border-secondary" id="impact-filter-select" aria-label="燃費影響フィルタ">
            <option value="all">燃費影響: すべて</option>
            <option value="high">燃費影響: high</option>
            <option value="medium">燃費影響: medium</option>
            <option value="low">燃費影響: low</option>
          </select>
        </div>
        <div class="col-12 col-md ms-md-auto text-md-end">
          <span class="badge text-bg-dark border border-secondary" id="active-filter-badge">年次: すべて / 種別: すべて</span>
        </div>
      </div>
    </div>
  </div>

  <!-- 統合時系列リスト -->
  <div class="mb-4">
    <div class="fw-bold fs-5 text-light mb-3">施策・課題の統合タイムライン</div>
    <div id="roadmap-timeline" class="d-flex flex-column gap-3"></div>
  </div>

  <!-- 時期未定バックログ -->
  <div class="card bg-body-tertiary border-secondary">
    <div class="card-header border-secondary fw-bold">時期未定の施策ストック</div>
    <div class="card-body">
      <div id="roadmap-undated" class="d-flex flex-column gap-2"></div>
    </div>
  </div>

  {% assign total_maint = site.data.maintenance | size %}
  {% assign planned_maint = site.data.maintenance | where: "status", "planned" | size %}

  <div class="mt-4 pt-2">
    <div class="card bg-dark text-light border-secondary shadow-sm garage-cta-card">
      <div class="card-body p-3 p-md-4 d-flex flex-column flex-md-row align-items-start align-items-md-center justify-content-between gap-3">
        
        <div>
          <div class="d-flex align-items-center gap-2 mb-1">
            <span class="badge bg-warning text-dark fw-bold">MAINTENANCE LOG</span>
            {% if total_maint > 0 %}
              <span class="small text-secondary">全 {{ total_maint }} 件記録{% if planned_maint > 0 %} / 予定 {{ planned_maint }} 件{% endif %}</span>
            {% endif %}
          </div>
          <h2 class="h5 fw-bold mb-1 text-white">
            <i class="bi bi-journal-check text-warning me-2"></i>ソリオ メンテナンスノート（整備記録・予定一覧）
          </h2>
          <p class="small text-secondary mb-0">
            定期交換サイクル・DIY作業履歴・今後の整備予定を一覧で確認できます。
          </p>
        </div>

        <a href="{{ '/solio/diy/maintenance-note/' | relative_url }}" class="btn btn-outline-warning fw-semibold text-nowrap px-4 py-2 align-self-stretch align-self-md-center text-center">
          整備一覧を開く <i class="bi bi-arrow-right ms-1"></i>
        </a>

      </div>
    </div>
  </div>

  {% assign total_issues = site.data.issues | size %}

  <div class="mt-4 pt-2">
    <div class="card bg-dark text-light border-secondary shadow-sm garage-cta-card">
      <div class="card-body p-3 p-md-4 d-flex flex-column flex-md-row align-items-start align-items-md-center justify-content-between gap-3">
        
        <div>
          <div class="d-flex align-items-center gap-2 mb-1">
            <span class="badge bg-danger text-dark fw-bold">ISSUES LOG</span>
            {% if total_issues > 0 %}
              <span class="small text-secondary">全 {{ total_issues }} 件</span>
            {% endif %}
          </div>
          <h2 class="h5 fw-bold mb-1 text-white">
            <i class="bi bi-journal-check text-danger me-2"></i>ソリオ 発生した問題一覧
          </h2>
          <p class="small text-secondary mb-0">
            ソリオに発生した問題とそれに対応した整備が確認できます。
          </p>
        </div>

        <a href="{{ '/solio/diy/issues-note/' | relative_url }}" class="btn btn-outline-danger fw-semibold text-nowrap px-4 py-2 align-self-stretch align-self-md-center text-center">
          発生した問題一覧を開く <i class="bi bi-arrow-right ms-1"></i>
        </a>

      </div>
    </div>
  </div>


</div>

{% assign fuel_logs = site.data.solio_fuel_log | sort: "date" %}
{% assign maint_items = site.data.maintenance | default: empty %}
{% assign issue_items = site.data.issues | default: empty %}
{% assign vehicle_states = site.data.fuel_model.vehicle_states | default: empty %}

<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
<script>
(() => {
  const RAW_FUEL_LOGS = [
    {% for row in fuel_logs %}
    {
      date: {{ row.date | date: "%Y-%m-%d" | jsonify }},
      odometer: {{ row.odometer | default: 0 }},
      fuel: {{ row.fuel | default: 0 }},
      pricePerLiter: {{ row.price_per_liter | default: 0 }},
      note: {{ row.note | default: "" | jsonify }},
      link: {{ row.link | default: "" | jsonify }},
      oil: {{ row.conditions.oil | default: "" | jsonify }},
      tire: {{ row.conditions.tire | default: "" | jsonify }},
      wheel: {{ row.conditions.wheel | default: "" | jsonify }},
      pressureF: {{ row.conditions.pressure_kpa_f | default: "" | jsonify }},
      pressureR: {{ row.conditions.pressure_kpa_r | default: "" | jsonify }}
    }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ];

  const RAW_MAINTENANCE = {{ maint_items | jsonify }};
  const RAW_ISSUES = {{ issue_items | jsonify }};
  const VEHICLE_STATES = {{ vehicle_states | jsonify }};

  const YEAR_PALETTE = [
    { border: "#38bdf8", bg: "rgba(56, 189, 248, 0.14)", dash: [6, 4] }, // 1年目
    { border: "#4ade80", bg: "rgba(74, 222, 128, 0.16)", dash: [] },     // 2年目
    { border: "#facc15", bg: "rgba(250, 204, 21, 0.16)", dash: [] },     // 3年目
    { border: "#c084fc", bg: "rgba(192, 132, 252, 0.16)", dash: [] }     // 4年目以降
  ];

  const DAY_MS = 86400000;
  const parseDateMs = (str) => {
    if (!str) return null;
    const m = String(str).match(/^(\d{4})-(\d{2})-(\d{2})/);
    if (!m) return null;
    return Date.UTC(Number(m[1]), Number(m[2]) - 1, Number(m[3]));
  };

  // 1. 給油ログから区間燃費を算出
  const fuelPoints = [];
  for (let i = 0; i < RAW_FUEL_LOGS.length; i++) {
    const cur = RAW_FUEL_LOGS[i];
    const prev = i > 0 ? RAW_FUEL_LOGS[i - 1] : null;
    const ms = parseDateMs(cur.date);
    if (ms === null || !cur.fuel) continue;
    const dist = prev ? (cur.odometer - prev.odometer) : null;
    const kml = (dist && dist > 0) ? (dist / cur.fuel) : null;
    fuelPoints.push({
      ...cur,
      ms,
      dist,
      kml
    });
  }

  const validKmlPoints = fuelPoints.filter(p => typeof p.kml === "number" && Number.isFinite(p.kml));
  const originMs = fuelPoints.length ? fuelPoints[0].ms : Date.UTC(2025, 8, 6);

  const calcYearIndex = (ms) => {
    if (ms === null) return null;
    const diffDays = Math.max(0, Math.floor((ms - originMs) / DAY_MS));
    return Math.floor(diffDays / 365) + 1;
  };

  const calcDayInYear = (ms) => {
    if (ms === null) return null;
    const diffDays = Math.max(0, Math.floor((ms - originMs) / DAY_MS));
    return diffDays % 365;
  };

  const formatDayLabel = (dayInYear) => {
    const d = new Date(originMs + dayInYear * DAY_MS);
    const mm = String(d.getUTCMonth() + 1).padStart(2, "0");
    const dd = String(d.getUTCDate()).padStart(2, "0");
    return `${mm}-${dd}`;
  };

  const findNearestFuel = (ms) => {
    if (ms === null || !validKmlPoints.length) return null;
    let best = validKmlPoints[0];
    let bestDiff = Math.abs(best.ms - ms);
    for (const p of validKmlPoints) {
      const diff = Math.abs(p.ms - ms);
      if (diff < bestDiff) {
        best = p;
        bestDiff = diff;
      }
    }
    return { ...best, diffDays: Math.round(bestDiff / DAY_MS) };
  };

  // 2. 年次データセット生成
  const yearBuckets = new Map();
  for (const p of validKmlPoints) {
    const yIdx = calcYearIndex(p.ms);
    const dayInYear = calcDayInYear(p.ms);
    if (!yearBuckets.has(yIdx)) yearBuckets.set(yIdx, []);
    yearBuckets.get(yIdx).push({
      x: dayInYear,
      y: Number(p.kml.toFixed(2)),
      actualDate: p.date,
      note: p.note,
      oil: p.oil,
      yearIndex: yIdx
    });
  }

  const yearIndices = Array.from(yearBuckets.keys()).sort((a, b) => a - b);

  // KPI 更新
  const calcAvg = (arr) => arr.length ? (arr.reduce((s, x) => s + x.y, 0) / arr.length) : null;
  const y1Avg = calcAvg(yearBuckets.get(1) || []);
  const y2Avg = calcAvg(yearBuckets.get(2) || []);
  const latest = validKmlPoints[validKmlPoints.length - 1];

  const setText = (id, txt) => {
    const el = document.getElementById(id);
    if (el) el.textContent = txt;
  };
  setText("kpi-y1-avg", y1Avg ? `${y1Avg.toFixed(2)} km/L` : "--");
  setText("kpi-y1-range", "day 0〜365");
  if (y2Avg) {
    setText("kpi-y2-avg", `${y2Avg.toFixed(2)} km/L`);
    if (y1Avg) {
      const diff = y2Avg - y1Avg;
      const sign = diff >= 0 ? "+" : "";
      setText("kpi-y2-diff", `1年目比 ${sign}${diff.toFixed(2)} km/L`);
    }
  } else {
    setText("kpi-y2-avg", "計測中");
    setText("kpi-y2-diff", "2年目データ蓄積中");
  }
  if (latest) {
    setText("kpi-latest", `${latest.kml.toFixed(2)} km/L`);
    setText("kpi-latest-date", `${latest.date}（${latest.oil || "-"}）`);
  }

  // 3. maintenance と issues を正規化して統合（fuel_roadmap: true のみ）
  const normalizeList = (raw, kind) => {
    if (!raw) return [];
    const arr = Array.isArray(raw) ? raw : Object.values(raw);
    return arr
      .filter(item => item && item.fuel_roadmap === true)
      .map((item, idx) => {
        const rawDate = item.date || item.scheduled_date || item.detected_date || "";
        const ms = parseDateMs(rawDate);
        const isScheduledOnly = !item.date && Boolean(item.scheduled_date);
        const yearIndex = item.year_index || (ms !== null ? calcYearIndex(ms) : null);
        const nearest = findNearestFuel(ms);
        const impact = (item.fuel_impact || "low").toLowerCase();
        return {
          id: item.id || `${kind}-${idx}`,
          kind,
          title: item.title || item.name || item.summary || "(無題)",
          dateStr: rawDate,
          ms,
          isUndated: ms === null,
          isScheduledOnly,
          yearIndex,
          impact: ["high", "medium", "low"].includes(impact) ? impact : "low",
          axis: item.fuel_axis || "",
          status: item.status || (isScheduledOnly ? "planned" : "done"),
          note: item.note || item.description || item.hypothesis || "",
          url: item.url || item.link || "",
          nearest
        };
      });
  };

  const mergedItems = [
    ...normalizeList(RAW_MAINTENANCE, "maintenance"),
    ...normalizeList(RAW_ISSUES, "issues")
  ];

  const datedItems = mergedItems
    .filter(x => !x.isUndated)
    .sort((a, b) => a.ms - b.ms);
  const undatedItems = mergedItems.filter(x => x.isUndated);

  setText("kpi-item-count", `${mergedItems.length} 件`);

  // 4. フィルタ状態と描画
  const state = {
    year: "all",
    kind: "all",
    impact: "all"
  };

  const impactBadgeClass = (impact) => {
    if (impact === "high") return "text-bg-success";
    if (impact === "medium") return "text-bg-warning text-dark";
    return "text-bg-secondary";
  };

  const renderLists = () => {
    const timelineEl = document.getElementById("roadmap-timeline");
    const undatedEl = document.getElementById("roadmap-undated");
    const badgeEl = document.getElementById("active-filter-badge");

    if (badgeEl) {
      const yLabel = state.year === "all" ? "すべて" : `${state.year}年目`;
      const kLabel = state.kind === "all" ? "すべて" : (state.kind === "maintenance" ? "施策" : "課題");
      badgeEl.textContent = `年次: ${yLabel} / 種別: ${kLabel} / 燃費影響: ${state.impact}`;
    }

    const filtered = datedItems.filter(item => {
      if (state.year !== "all" && String(item.yearIndex) !== String(state.year)) return false;
      if (state.kind !== "all" && item.kind !== state.kind) return false;
      if (state.impact !== "all" && item.impact !== state.impact) return false;
      return true;
    });

    if (!filtered.length) {
      timelineEl.innerHTML = `<div class="alert alert-secondary mb-0">条件に一致するログはありません。フィルタを解除してご確認ください。</div>`;
    } else {
      timelineEl.innerHTML = filtered.map(item => {
        const isMaint = item.kind === "maintenance";
        const borderClass = isMaint ? "border-info" : "border-danger";
        const kindBadge = isMaint
          ? `<span class="badge text-bg-info text-dark">施策</span>`
          : `<span class="badge text-bg-danger">課題</span>`;
        const yearBadge = item.yearIndex
          ? `<span class="badge text-bg-dark border border-secondary">${item.yearIndex}年目</span>`
          : "";
        const axisBadge = item.axis
          ? `<span class="badge text-bg-dark border border-secondary">${item.axis}</span>`
          : "";
        const nearText = item.nearest && item.nearest.kml
          ? `近傍燃費: <strong>${item.nearest.kml.toFixed(2)} km/L</strong>（${item.nearest.date} / 差 ${item.nearest.diffDays}日）`
          : "近傍燃費: --";
        const linkHtml = item.url
          ? `<a href="${item.url}" class="btn btn-sm btn-outline-light">詳細</a>`
          : "";

        return `
          <div class="card bg-dark border-start border-4 ${borderClass} border-secondary">
            <div class="card-body">
              <div class="d-flex flex-wrap justify-content-between align-items-start gap-2 mb-2">
                <div class="d-flex flex-wrap align-items-center gap-2">
                  <span class="font-monospace small text-secondary">${item.dateStr}${item.isScheduledOnly ? " (予定)" : ""}</span>
                  ${kindBadge}
                  <span class="badge ${impactBadgeClass(item.impact)}">燃費影響: ${item.impact}</span>
                  ${yearBadge}
                  ${axisBadge}
                </div>
                ${linkHtml}
              </div>
              <div class="fw-bold text-light mb-1">${item.title}</div>
              ${item.note ? `<p class="small text-secondary mb-2">${item.note}</p>` : ""}
              <div class="small text-info">${nearText}</div>
            </div>
          </div>
        `;
      }).join("");
    }

    if (!undatedItems.length) {
      undatedEl.innerHTML = `<div class="small text-secondary">時期未定の施策はありません。</div>`;
    } else {
      undatedEl.innerHTML = undatedItems.map(item => `
        <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 p-2 rounded bg-dark border border-secondary">
          <div>
            <span class="badge ${impactBadgeClass(item.impact)} me-2">impact: ${item.impact}</span>
            <span class="fw-bold text-light">${item.title}</span>
            ${item.note ? `<span class="small text-secondary ms-2">${item.note}</span>` : ""}
          </div>
          ${item.url ? `<a href="${item.url}" class="btn btn-sm btn-outline-secondary">詳細</a>` : ""}
        </div>
      `).join("");
    }
  };

  // 5. Chart.js 年次重ね描きグラフ構築
  const canvas = document.getElementById("yearlyOverlayChart");
  let chart = null;

  const syncButtons = () => {
    document.querySelectorAll("#year-filter-buttons button").forEach(btn => {
      btn.classList.toggle("active", btn.dataset.year === String(state.year));
    });
    document.querySelectorAll("#kind-filter-buttons button").forEach(btn => {
      btn.classList.toggle("active", btn.dataset.kind === state.kind);
    });
  };

  const applyChartHighlight = () => {
    if (!chart) return;
    chart.data.datasets.forEach((ds) => {
      const isSelected = state.year === "all" || String(ds.yearIndex) === String(state.year);
      ds.borderWidth = isSelected ? (state.year === "all" ? 2.5 : 3.5) : 1.2;
      ds.pointRadius = isSelected ? 4 : 2;
      ds.borderColor = isSelected ? ds.baseColor : "rgba(148, 163, 184, 0.25)";
    });
    chart.update();
  };

  if (canvas && window.Chart) {
    const btnWrap = document.getElementById("year-filter-buttons");
    yearIndices.forEach((yIdx) => {
      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "btn btn-outline-light";
      btn.dataset.year = String(yIdx);
      btn.textContent = `${yIdx}年目`;
      btnWrap.appendChild(btn);
    });

    const datasets = yearIndices.map((yIdx, i) => {
      const pal = YEAR_PALETTE[i % YEAR_PALETTE.length];
      const pts = (yearBuckets.get(yIdx) || []).sort((a, b) => a.x - b.x);
      return {
        label: `${yIdx}年目`,
        yearIndex: yIdx,
        baseColor: pal.border,
        borderColor: pal.border,
        backgroundColor: pal.bg,
        borderDash: pal.dash,
        borderWidth: 2.5,
        pointRadius: 4,
        pointHoverRadius: 6,
        tension: 0.25,
        data: pts
      };
    });

    chart = new Chart(canvas.getContext("2d"), {
      type: "line",
      data: { datasets },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: "nearest", axis: "x", intersect: false },
        onClick: (_event, elements) => {
          if (!elements.length) return;
          const clickedYear = chart.data.datasets[elements[0].datasetIndex]?.yearIndex;
          if (!clickedYear) return;
          state.year = (String(state.year) === String(clickedYear)) ? "all" : String(clickedYear);
          syncButtons();
          applyChartHighlight();
          renderLists();
        },
        scales: {
          x: {
            type: "linear",
            min: 0,
            max: 365,
            ticks: {
              stepSize: 30,
              color: "#adb5bd",
              callback: (val) => formatDayLabel(Number(val))
            },
            grid: { color: "rgba(255, 255, 255, 0.08)" }
          },
          y: {
            ticks: {
              color: "#adb5bd",
              callback: (v) => `${v} km/L`
            },
            grid: { color: "rgba(255, 255, 255, 0.08)" }
          }
        },
        plugins: {
          legend: {
            labels: { color: "#e9ecef" },
            onClick: (_e, legendItem, legend) => {
              const ds = legend.chart.data.datasets[legendItem.datasetIndex];
              if (!ds) return;
              state.year = (String(state.year) === String(ds.yearIndex)) ? "all" : String(ds.yearIndex);
              syncButtons();
              applyChartHighlight();
              renderLists();
            }
          },
          tooltip: {
            callbacks: {
              title: (items) => {
                const raw = items[0]?.raw;
                return raw ? `${raw.yearIndex}年目（実日付: ${raw.actualDate}）` : "";
              },
              label: (ctx) => {
                const raw = ctx.raw;
                const oilTxt = raw.oil ? ` / ${raw.oil}` : "";
                const noteTxt = raw.note ? ` — ${raw.note}` : "";
                return `${ctx.dataset.label}: ${raw.y.toFixed(2)} km/L${oilTxt}${noteTxt}`;
              }
            }
          }
        }
      }
    });
  }

  // イベント委譲
  document.getElementById("year-filter-buttons")?.addEventListener("click", (e) => {
    const btn = e.target.closest("button[data-year]");
    if (!btn) return;
    state.year = btn.dataset.year;
    syncButtons();
    applyChartHighlight();
    renderLists();
  });

  document.getElementById("kind-filter-buttons")?.addEventListener("click", (e) => {
    const btn = e.target.closest("button[data-kind]");
    if (!btn) return;
    state.kind = btn.dataset.kind;
    syncButtons();
    renderLists();
  });

  document.getElementById("impact-filter-select")?.addEventListener("change", (e) => {
    state.impact = e.target.value;
    renderLists();
  });

  // 参照用にコンソールへ保持（vehicle_states 活用の土台）
  window.__solioRoadmapDebug = { vehicleStates: VEHICLE_STATES, totalFuelLogs: fuelPoints.length };

  renderLists();
})();
</script>