---
layout: default
title_en: "Defense Structures"
title_ko: "방어 구조"
permalink: /fortifications/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">🏰 Architectural Defense Catalog</span>
            <span class="lang-ko-only">🏰 세계 방어 건축 아카이브</span>
        </div>
        <h1 class="lang-en-only">Fortifications &amp; Defense Structures</h1>
        <h1 class="lang-ko-only">역사 속 방어 구조와 요새</h1>
        <p class="lang-en-only">
            From ancient desert citadels and Roman frontier walls to star fortresses and subterranean concrete bunkers — compare how architecture multiplies defensive power.
        </p>
        <p class="lang-ko-only">
            고대 사막 요새와 로마 국경 방벽부터 르네상스 성형 요새와 현대 지하 요새선까지 — 건축과 지형이 방어력을 어떻게 극대화하는지 비교해 보세요.
        </p>
    </div>
</section>

<div class="dashboard container" markdown="0">
    <div class="collection-filters">
        <div class="search-box">
            <span class="search-icon" aria-hidden="true">🔍</span>
            <input type="search" id="fort-search"
                   placeholder="Search fortifications..."
                   data-placeholder-en="Search fortifications, regions..."
                   data-placeholder-ko="요새 이름, 지역 검색...">
        </div>

        <div class="filter-group">
            <label for="era-filter" class="lang-en-only">Era:</label>
            <label for="era-filter" class="lang-ko-only">시대:</label>
            <select id="era-filter" class="filter-select">
                <option value="all" data-en="All Eras" data-ko="모든 시대">All Eras</option>
                <option value="ancient" data-en="Ancient (Before 500 CE)" data-ko="고대 (500년 이전)">Ancient</option>
                <option value="medieval" data-en="Medieval (500-1500)" data-ko="중세 (500-1500년)">Medieval</option>
                <option value="modern" data-en="Modern (1500-1900)" data-ko="근대 (1500-1900년)">Modern</option>
                <option value="contemporary" data-en="Contemporary (1900-Present)" data-ko="현대 (1900년-현재)">Contemporary</option>
            </select>
        </div>

        <div class="filter-group">
            <label for="war-filter" class="lang-en-only">War:</label>
            <label for="war-filter" class="lang-ko-only">전쟁:</label>
            <select id="war-filter" class="filter-select">
                <option value="all" data-en="Jump to War..." data-ko="전쟁별 이동...">Jump to War...</option>
                {% assign sorted_wars = site.wars | sort: 'year' %}
                {% for war in sorted_wars %}
                <option value="{{ war.url | relative_url }}" data-en="{{ war.title_en }}" data-ko="{{ war.title_ko }}">{{ war.title_en }}</option>
                {% endfor %}
            </select>
        </div>

        <div class="filter-group">
            <label for="sort-select" class="lang-en-only">Sort:</label>
            <label for="sort-select" class="lang-ko-only">정렬:</label>
            <select id="sort-select" class="filter-select">
                <option value="year-asc" data-en="Year (Oldest First)" data-ko="연도 (오래된 순)">Year (Oldest First)</option>
                <option value="year-desc" data-en="Year (Newest First)" data-ko="연도 (최신 순)">Year (Newest First)</option>
                <option value="utility-desc" data-en="Strategic Utility (High-Low)" data-ko="전략적 효용성 (높은 순)">Strategic Utility</option>
                <option value="deterrence-desc" data-en="Deterrence (High-Low)" data-ko="억지력 (높은 순)">Deterrence</option>
                <option value="name-asc" data-en="Name (A-Z)" data-ko="이름 (가나다순)">Name</option>
            </select>
        </div>

        <div class="results-count">
            <span id="count-display" class="lang-en-only">Showing all</span>
            <span id="count-display-ko" class="lang-ko-only">전체 표시</span>
        </div>
    </div>

    <section class="collection-section">
        <div class="grid-container" id="fortifications-grid">
            {% assign sorted_forts = site.fortifications | sort: 'year' %}
            {% for fort in sorted_forts %}
            <a href="{{ fort.url | relative_url }}"
               class="item-card"
               data-era="{{ fort.era | default: 'ancient' }}"
               data-year="{{ fort.year | default: 0 }}"
               data-name-en="{{ fort.title_en | downcase | escape }}"
               data-name-ko="{{ fort.title_ko | escape }}"
               data-search="{{ fort.title_en | downcase | escape }} {{ fort.title_ko | escape }} {{ fort.region_en | downcase | escape }} {{ fort.region_ko | escape }} {{ fort.summary_en | downcase | escape }} {{ fort.summary_ko | escape }}"
               data-deterrence="{{ fort.metrics.deterrence_level | default: 0 }}"
               data-utility="{{ fort.metrics.strategic_utility | default: 0 }}">
                <div class="card-visual">
                    {% if fort.thumbnail %}
                    <img src="{{ fort.thumbnail | relative_url }}" alt="{{ fort.title_en }}"
                         onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                    {% endif %}
                    <div class="era-banner era-{{ fort.era | default: 'ancient' }}" {% if fort.thumbnail %}style="display:none;"{% endif %}>
                        <div class="era-banner-top">
                            <span class="era-pill {{ fort.era | default: 'ancient' }}">
                                <span class="lang-en-only">{{ fort.era | default: 'ancient' | capitalize }}</span>
                                <span class="lang-ko-only">{% if fort.era == 'ancient' %}고대{% elsif fort.era == 'medieval' %}중세{% elsif fort.era == 'modern' %}근대{% elsif fort.era == 'contemporary' %}현대{% else %}{{ fort.era }}{% endif %}</span>
                            </span>
                            {% if fort.year %}
                            <span class="year-pill">{% if fort.year < 0 %}{{ fort.year | abs }} BCE{% else %}{{ fort.year }} CE{% endif %}</span>
                            {% endif %}
                        </div>
                        <div class="era-banner-center">
                            <span class="banner-emblem" aria-hidden="true">🏰</span>
                            {% if fort.region_en %}
                            <span class="banner-region">
                                <span class="lang-en-only">{{ fort.region_en }}</span>
                                <span class="lang-ko-only">{{ fort.region_ko }}</span>
                            </span>
                            {% endif %}
                        </div>
                    </div>
                </div>
                <div class="card-content">
                    <h3 class="card-title-en lang-en-only">{{ fort.title_en }}</h3>
                    <h3 class="card-title-ko lang-ko-only">{{ fort.title_ko }}</h3>
                    <p class="card-summary lang-en-only">{{ fort.summary_en }}</p>
                    <p class="card-summary lang-ko-only">{{ fort.summary_ko }}</p>
                    {% if fort.metrics %}
                    <div class="card-metrics">
                        <span class="metric-badge" title="Deterrence">🛡️ {{ fort.metrics.deterrence_level | default: "-" }}</span>
                        <span class="metric-badge" title="Communication">📡 {{ fort.metrics.communication_efficiency | default: "-" }}</span>
                        <span class="metric-badge" title="Durability">🧱 {{ fort.metrics.defensive_durability | default: "-" }}</span>
                        <span class="metric-badge" title="Strategic Utility">⭐ {{ fort.metrics.strategic_utility | default: "-" }}</span>
                    </div>
                    {% endif %}
                </div>
            </a>
            {% endfor %}

            <div class="empty-state" id="fortEmptyState" style="display: none;">
                <p class="lang-en-only">No fortifications match your search or filter criteria.</p>
                <p class="lang-ko-only">검색 또는 필터 조건에 맞는 방어 구조가 없습니다.</p>
            </div>
        </div>
    </section>
</div>

<script markdown="0">
document.addEventListener('DOMContentLoaded', function() {
    const grid = document.getElementById('fortifications-grid');
    const searchInput = document.getElementById('fort-search');
    const eraFilter = document.getElementById('era-filter');
    const warFilter = document.getElementById('war-filter');
    const sortSelect = document.getElementById('sort-select');
    const emptyState = document.getElementById('fortEmptyState');
    const cards = Array.from(grid.querySelectorAll('.item-card'));

    warFilter.addEventListener('change', function() {
        if (this.value !== 'all') {
            window.location.href = this.value;
        }
    });

    function filterAndSort() {
        const query = (searchInput.value || '').trim().toLowerCase();
        const selectedEra = eraFilter.value;
        const sortMethod = sortSelect.value;
        const lang = document.body.getAttribute('data-lang') || 'en';

        let visibleCards = cards.filter(function(card) {
            const matchesEra = selectedEra === 'all' || card.dataset.era === selectedEra;
            const matchesQuery = !query || (card.dataset.search || '').toLowerCase().includes(query);
            return matchesEra && matchesQuery;
        });

        visibleCards.sort(function(a, b) {
            switch (sortMethod) {
                case 'name-asc':
                    return lang === 'ko'
                        ? a.dataset.nameKo.localeCompare(b.dataset.nameKo, 'ko')
                        : a.dataset.nameEn.localeCompare(b.dataset.nameEn);
                case 'year-asc':
                    return parseInt(a.dataset.year, 10) - parseInt(b.dataset.year, 10);
                case 'year-desc':
                    return parseInt(b.dataset.year, 10) - parseInt(a.dataset.year, 10);
                case 'deterrence-desc':
                    return parseInt(b.dataset.deterrence, 10) - parseInt(a.dataset.deterrence, 10);
                case 'utility-desc':
                    return parseInt(b.dataset.utility, 10) - parseInt(a.dataset.utility, 10);
                default:
                    return 0;
            }
        });

        cards.forEach(function(card) { card.style.display = 'none'; });
        visibleCards.forEach(function(card, idx) {
            card.style.display = 'flex';
            card.style.order = idx;
        });

        emptyState.style.display = visibleCards.length === 0 ? 'block' : 'none';
        document.getElementById('count-display').textContent = `${visibleCards.length} / ${cards.length} structures`;
        document.getElementById('count-display-ko').textContent = `총 ${cards.length}개 중 ${visibleCards.length}개 표시`;
    }

    searchInput.addEventListener('input', filterAndSort);
    eraFilter.addEventListener('change', filterAndSort);
    sortSelect.addEventListener('change', filterAndSort);
    document.addEventListener('languageChanged', filterAndSort);

    filterAndSort();
});
</script>
