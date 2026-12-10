---
layout: default
title_en: "Global Defense Map"
title_ko: "글로벌 방어 지도"
permalink: /map/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">🗺️ Geospatial Strategic Cartography</span>
            <span class="lang-ko-only">🗺️ 글로벌 방어 지리 탐색</span>
        </div>
        <h1 class="lang-en-only">Global Defense Map</h1>
        <h1 class="lang-ko-only">글로벌 방어 지도</h1>
        <p class="lang-en-only">
            Explore how geography shaped defensive systems from Britain and the Alps to Constantinople, the Judean Desert, Manchuria, Korea, and Japan.
        </p>
        <p class="lang-ko-only">
            영국과 알프스, 콘스탄티노플, 유대 사막부터 만주, 한반도, 일본까지 지리가 방어 전략을 어떻게 형성했는지 세계 지도에서 탐색하세요.
        </p>
    </div>
</section>

<div class="map-page container" markdown="0">
    <div class="map-toolbar">
        <div class="toolbar-group">
            <span class="toolbar-label lang-en-only">Type</span>
            <span class="toolbar-label lang-ko-only">유형</span>
            <button class="map-filter-btn active" data-type="all" type="button">
                <span class="lang-en-only">All</span>
                <span class="lang-ko-only">전체</span>
            </button>
            <button class="map-filter-btn" data-type="fortification" type="button">
                <span class="lang-en-only">🏰 Fortifications</span>
                <span class="lang-ko-only">🏰 방어 구조</span>
            </button>
            <button class="map-filter-btn" data-type="strategy" type="button">
                <span class="lang-en-only">⚔️ Strategies</span>
                <span class="lang-ko-only">⚔️ 전략</span>
            </button>
        </div>

        <div class="toolbar-group">
            <span class="toolbar-label lang-en-only">Era</span>
            <span class="toolbar-label lang-ko-only">시대</span>
            <select id="mapEraFilter" class="filter-select">
                <option value="all" data-en="All Eras" data-ko="모든 시대">All Eras</option>
                <option value="ancient" data-en="Ancient" data-ko="고대">Ancient</option>
                <option value="medieval" data-en="Medieval" data-ko="중세">Medieval</option>
                <option value="modern" data-en="Modern" data-ko="근대">Modern</option>
                <option value="contemporary" data-en="Contemporary" data-ko="현대">Contemporary</option>
            </select>
        </div>

        <div class="toolbar-group toolbar-right">
            <button id="fitAllBtn" class="map-action-btn" type="button">
                <span class="lang-en-only">🌐 Fit World</span>
                <span class="lang-ko-only">🌐 전체 보기</span>
            </button>
            <button id="tileToggleBtn" class="map-action-btn" type="button">
                <span class="lang-en-only">🌓 Map Style</span>
                <span class="lang-ko-only">🌓 지도 테마</span>
            </button>
        </div>
    </div>

    <div class="map-workspace">
        <div id="defense-map" class="map-display"></div>

        <aside class="map-sidebar">
            <div class="sidebar-header">
                <h3 class="lang-en-only">Archive Sites</h3>
                <h3 class="lang-ko-only">수록된 역사 거점</h3>
                <span id="mapSiteCount" class="site-count-pill">0</span>
            </div>
            <div id="mapSiteList" class="site-list"></div>
        </aside>
    </div>
</div>

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
      integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
      crossorigin=""/>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" markdown="0"
        integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo="
        crossorigin=""></script>

<script markdown="0">
(function() {
    const defenseData = [
        {% for fort in site.fortifications %}
        {% if fort.location %}
        {
            id: {{ fort.slug | jsonify }},
            type: 'fortification',
            era: {{ fort.era | default: 'ancient' | jsonify }},
            year: {{ fort.year | default: 0 }},
            location: [{{ fort.location[0] }}, {{ fort.location[1] }}],
            title_en: {{ fort.title_en | jsonify }},
            title_ko: {{ fort.title_ko | jsonify }},
            region_en: {{ fort.region_en | default: '' | jsonify }},
            region_ko: {{ fort.region_ko | default: '' | jsonify }},
            summary_en: {{ fort.summary_en | jsonify }},
            summary_ko: {{ fort.summary_ko | jsonify }},
            url: {{ fort.url | relative_url | jsonify }},
            metrics: {
                deterrence: {{ fort.metrics.deterrence_level | default: 0 }},
                communication: {{ fort.metrics.communication_efficiency | default: 0 }},
                durability: {{ fort.metrics.defensive_durability | default: 0 }},
                utility: {{ fort.metrics.strategic_utility | default: 0 }}
            },
            key_insight_en: {{ fort.key_insight_en | default: '' | jsonify }},
            key_insight_ko: {{ fort.key_insight_ko | default: '' | jsonify }}
        },
        {% endif %}
        {% endfor %}
        {% for strat in site.strategies %}
        {% if strat.location %}
        {
            id: {{ strat.slug | jsonify }},
            type: 'strategy',
            era: {{ strat.era | default: 'modern' | jsonify }},
            year: {{ strat.year | default: 0 }},
            location: [{{ strat.location[0] }}, {{ strat.location[1] }}],
            title_en: {{ strat.title_en | jsonify }},
            title_ko: {{ strat.title_ko | jsonify }},
            region_en: {{ strat.region_en | default: '' | jsonify }},
            region_ko: {{ strat.region_ko | default: '' | jsonify }},
            summary_en: {{ strat.summary_en | jsonify }},
            summary_ko: {{ strat.summary_ko | jsonify }},
            url: {{ strat.url | relative_url | jsonify }},
            metrics: {
                deterrence: {{ strat.metrics.deterrence_level | default: 0 }},
                communication: {{ strat.metrics.communication_efficiency | default: 0 }},
                innovation: {{ strat.metrics.innovation_index | default: 0 }},
                utility: {{ strat.metrics.strategic_utility | default: 0 }}
            },
            key_insight_en: {{ strat.key_insight_en | default: '' | jsonify }},
            key_insight_ko: {{ strat.key_insight_ko | default: '' | jsonify }}
        },
        {% endif %}
        {% endfor %}
    ];

    const map = L.map('defense-map', { zoomControl: true }).setView([38.0, 62.0], 3);

    const darkLayer = L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
        attribution: '&copy; OpenStreetMap contributors &copy; CARTO',
        subdomains: 'abcd',
        maxZoom: 19
    });

    const lightLayer = L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', {
        attribution: '&copy; OpenStreetMap contributors &copy; CARTO',
        subdomains: 'abcd',
        maxZoom: 19
    });

    let isDarkTiles = true;
    darkLayer.addTo(map);

    const fortIcon = L.divIcon({
        html: '<div class="custom-marker fortification">🏰</div>',
        className: 'custom-div-icon',
        iconSize: [38, 38],
        iconAnchor: [19, 19],
        popupAnchor: [0, -22]
    });

    const stratIcon = L.divIcon({
        html: '<div class="custom-marker strategy">⚔️</div>',
        className: 'custom-div-icon',
        iconSize: [38, 38],
        iconAnchor: [19, 19],
        popupAnchor: [0, -22]
    });

    let activeType = 'all';
    let activeEra = 'all';
    let markerEntries = [];

    function getLang() {
        return document.body.getAttribute('data-lang') || 'en';
    }

    function formatYear(y) {
        if (!y) return '';
        return y < 0 ? `${Math.abs(y)} BCE` : `${y} CE`;
    }

    function createPopupContent(item) {
        const lang = getLang();
        const title = lang === 'ko' ? item.title_ko : item.title_en;
        const region = lang === 'ko' ? item.region_ko : item.region_en;
        const summary = lang === 'ko' ? item.summary_ko : item.summary_en;
        const insight = lang === 'ko' ? item.key_insight_ko : item.key_insight_en;
        const typeLabel = lang === 'ko'
            ? (item.type === 'fortification' ? '방어 구조' : '전략 시스템')
            : (item.type === 'fortification' ? 'Fortification' : 'Strategy');
        const readMore = lang === 'ko' ? '상세 분석 보기' : 'View Full Dossier';

        const metricPairs = [
            { val: item.metrics.deterrence, en: 'Deterrence', ko: '억지력' },
            { val: item.metrics.communication, en: 'Communication', ko: '통신' },
            { val: item.metrics.durability, en: 'Durability', ko: '내구성' },
            { val: item.metrics.innovation, en: 'Innovation', ko: '혁신' },
            { val: item.metrics.utility, en: 'Utility', ko: '효용성' }
        ].filter(m => m.val > 0).slice(0, 3);

        const metricsHtml = metricPairs.map(m =>
            `<span class="popup-metric-pill">${lang === 'ko' ? m.ko : m.en}: <strong>${m.val}</strong></span>`
        ).join('');

        return `
            <div class="map-popup">
                <div class="popup-top">
                    <span class="popup-type ${item.type}">${typeLabel}</span>
                    ${item.year ? `<span class="popup-year">${formatYear(item.year)}</span>` : ''}
                </div>
                <h3 class="popup-title">${title}</h3>
                ${region ? `<div class="popup-region">📍 ${region}</div>` : ''}
                <p class="popup-summary">${summary}</p>
                ${metricsHtml ? `<div class="popup-metrics-row">${metricsHtml}</div>` : ''}
                ${insight ? `<p class="popup-insight">${insight}</p>` : ''}
                <a href="${item.url}" class="popup-link">${readMore} &rarr;</a>
            </div>
        `;
    }

    function renderMapAndList() {
        const lang = getLang();
        markerEntries.forEach(entry => map.removeLayer(entry.marker));
        markerEntries = [];

        const filtered = defenseData.filter(function(item) {
            const matchType = activeType === 'all' || item.type === activeType;
            const matchEra = activeEra === 'all' || item.era === activeEra;
            return matchType && matchEra;
        });

        const listEl = document.getElementById('mapSiteList');
        listEl.innerHTML = '';
        document.getElementById('mapSiteCount').textContent = filtered.length;

        filtered.forEach(function(item) {
            const icon = item.type === 'fortification' ? fortIcon : stratIcon;
            const marker = L.marker(item.location, { icon: icon })
                .bindPopup(createPopupContent(item), { maxWidth: 340, className: 'defense-popup' })
                .addTo(map);
            markerEntries.push({ item: item, marker: marker });

            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'site-list-item';
            btn.innerHTML = `
                <span class="site-icon">${item.type === 'fortification' ? '🏰' : '⚔️'}</span>
                <span class="site-info">
                    <strong class="site-name">${lang === 'ko' ? item.title_ko : item.title_en}</strong>
                    <span class="site-meta">${formatYear(item.year)}${(lang === 'ko' ? item.region_ko : item.region_en) ? ' · ' + (lang === 'ko' ? item.region_ko : item.region_en) : ''}</span>
                </span>
            `;
            btn.addEventListener('click', function() {
                map.flyTo(item.location, 6, { duration: 1.0 });
                marker.openPopup();
            });
            listEl.appendChild(btn);
        });
    }

    function fitAllMarkers() {
        if (markerEntries.length === 0) return;
        const group = L.featureGroup(markerEntries.map(e => e.marker));
        map.fitBounds(group.getBounds().pad(0.18));
    }

    // Leaflet measured the container before the page styles were applied (the <style>
    // block sits below this script), which leaves the map partially rendered.
    // Re-measure whenever the layout settles or the container is resized.
    function refreshMapSize() {
        map.invalidateSize({ animate: false });
    }

    document.addEventListener('DOMContentLoaded', function() {
        refreshMapSize();
        renderMapAndList();
        fitAllMarkers();

        window.addEventListener('load', function() {
            refreshMapSize();
            fitAllMarkers();
        });
        window.addEventListener('resize', refreshMapSize);
        if (window.ResizeObserver) {
            new ResizeObserver(refreshMapSize).observe(document.getElementById('defense-map'));
        }

        document.querySelectorAll('.map-filter-btn').forEach(function(btn) {
            btn.addEventListener('click', function() {
                document.querySelectorAll('.map-filter-btn').forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                activeType = this.dataset.type;
                renderMapAndList();
            });
        });

        document.getElementById('mapEraFilter').addEventListener('change', function() {
            activeEra = this.value;
            renderMapAndList();
        });

        document.getElementById('fitAllBtn').addEventListener('click', fitAllMarkers);

        document.getElementById('tileToggleBtn').addEventListener('click', function() {
            if (isDarkTiles) {
                map.removeLayer(darkLayer);
                lightLayer.addTo(map);
            } else {
                map.removeLayer(lightLayer);
                darkLayer.addTo(map);
            }
            isDarkTiles = !isDarkTiles;
        });

        document.addEventListener('languageChanged', renderMapAndList);
    });
})();
</script>

<style markdown="0">
.map-page {
    padding-bottom: 3.5rem;
}

.map-toolbar {
    background: var(--bg-surface);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 1rem 1.25rem;
    margin-bottom: 1.5rem;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem 1.5rem;
}

.toolbar-group {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.5rem;
}

.toolbar-right {
    margin-left: auto;
}

.toolbar-label {
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--text-muted);
    margin-right: 0.25rem;
}

.map-filter-btn,
.map-action-btn {
    background: var(--bg-base);
    color: var(--text-secondary);
    border: 1px solid var(--border-default);
    border-radius: var(--radius-pill);
    padding: 0.45rem 0.95rem;
    font-family: inherit;
    font-size: 0.85rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
}

.map-filter-btn:hover,
.map-action-btn:hover {
    border-color: var(--accent-blue);
    color: var(--text-primary);
}

.map-filter-btn.active {
    background: linear-gradient(135deg, var(--accent-blue), #2563eb);
    border-color: var(--accent-blue);
    color: #fff;
}

.map-workspace {
    display: grid;
    grid-template-columns: 1fr 320px;
    gap: 1.25rem;
    align-items: stretch;
}

#defense-map {
    width: 100%;
    min-height: 440px;
    height: 620px;
    border-radius: var(--radius-md);
    overflow: hidden;
    border: 1px solid var(--border-default);
    box-shadow: var(--shadow-md);
    background: #0d141d;
}

.map-sidebar {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    display: flex;
    flex-direction: column;
    max-height: 620px;
    overflow: hidden;
}

.sidebar-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 1.2rem;
    border-bottom: 1px solid var(--border-subtle);
    background: rgba(255, 255, 255, 0.02);
}

.sidebar-header h3 {
    font-size: 0.96rem;
    color: var(--text-primary);
}

.site-count-pill {
    font-size: 0.78rem;
    font-weight: 700;
    color: var(--accent-gold);
    background: rgba(226, 177, 84, 0.14);
    border: 1px solid rgba(226, 177, 84, 0.3);
    padding: 0.12rem 0.55rem;
    border-radius: var(--radius-pill);
}

.site-list {
    overflow-y: auto;
    padding: 0.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.site-list-item {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    width: 100%;
    text-align: left;
    padding: 0.65rem 0.75rem;
    background: transparent;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    color: var(--text-primary);
    font-family: inherit;
    cursor: pointer;
    transition: all 0.18s ease;
}

.site-list-item:hover {
    background: rgba(59, 130, 246, 0.12);
    border-color: rgba(59, 130, 246, 0.3);
}

.site-icon {
    font-size: 1.25rem;
    flex-shrink: 0;
}

.site-info {
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.site-name {
    font-size: 0.88rem;
    color: var(--text-primary);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.site-meta {
    font-size: 0.76rem;
    color: var(--text-muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

/* Markers & Dark Popups */
.custom-div-icon {
    background: none;
    border: none;
}

.custom-marker {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.25rem;
    background: rgba(15, 23, 42, 0.92);
    border: 2px solid var(--accent-blue-light);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.55);
    transition: transform 0.2s ease;
}

.custom-marker.strategy {
    border-color: #c084fc;
}

.custom-marker:hover {
    transform: scale(1.18);
}

.defense-popup .leaflet-popup-content-wrapper {
    background: #121b26;
    color: #f1f5f9;
    border: 1px solid rgba(148, 163, 184, 0.25);
    border-radius: 12px;
    box-shadow: 0 12px 32px rgba(0, 0, 0, 0.6);
    padding: 0;
}

.defense-popup .leaflet-popup-tip {
    background: #121b26;
}

.defense-popup .leaflet-popup-content {
    margin: 0;
    width: 300px !important;
}

.map-popup {
    padding: 1.1rem;
    font-family: var(--font-sans);
}

.popup-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.5rem;
}

.popup-type {
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    padding: 0.18rem 0.6rem;
    border-radius: 999px;
    background: rgba(59, 130, 246, 0.2);
    color: #93c5fd;
}

.popup-type.strategy {
    background: rgba(168, 85, 247, 0.22);
    color: #e9d5ff;
}

.popup-year {
    font-size: 0.76rem;
    color: #e2b154;
    font-weight: 600;
}

.popup-title {
    font-size: 1.08rem;
    color: #f8fafc;
    margin: 0 0 0.25rem;
}

.popup-region {
    font-size: 0.78rem;
    color: #94a3b8;
    margin-bottom: 0.6rem;
}

.popup-summary {
    font-size: 0.84rem;
    color: #cbd5e1;
    line-height: 1.5;
    margin: 0 0 0.75rem;
}

.popup-metrics-row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 0.75rem;
}

.popup-metric-pill {
    font-size: 0.75rem;
    color: #cbd5e1;
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(148, 163, 184, 0.18);
    padding: 0.18rem 0.5rem;
    border-radius: 6px;
}

.popup-metric-pill strong {
    color: #60a5fa;
}

.popup-insight {
    font-size: 0.8rem;
    color: #94a3b8;
    border-left: 2px solid #e2b154;
    padding-left: 0.65rem;
    margin: 0 0 0.85rem;
    line-height: 1.5;
}

.popup-link {
    display: inline-block;
    color: #60a5fa !important;
    font-weight: 700;
    font-size: 0.85rem;
    text-decoration: none;
}

@media (max-width: 960px) {
    .map-workspace {
        grid-template-columns: 1fr;
    }

    #defense-map {
        height: 440px;
    }

    .map-sidebar {
        max-height: 300px;
    }

    .toolbar-right {
        margin-left: 0;
    }
}
</style>
