---
layout: default
title_en: "Strategic Systems"
title_ko: "전략 시스템"
permalink: /strategies/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">⚔️ Doctrine &amp; Tactical Systems</span>
            <span class="lang-ko-only">⚔️ 역사적 전략 및 전술 체계</span>
        </div>
        <h1 class="lang-en-only">Strategic Systems &amp; Defensive Doctrines</h1>
        <h1 class="lang-ko-only">시대를 초월한 전략 시스템</h1>
        <p class="lang-en-only">
            Study timeless strategic frameworks — from Fabian attrition and Thermopylae choke-point defense to Admiral Yi's Crane Wing formation and alpine deterrence.
        </p>
        <p class="lang-ko-only">
            파비우스 지연전과 테르모필레 협곡 방어부터 이순신 장군의 학익진 해전술, 알프스 무장 중립 교리까지 역사를 관통하는 전략 원리를 탐구하세요.
        </p>
    </div>
</section>

<div class="dashboard container" markdown="0">
    <div class="collection-filters">
        <div class="search-box">
            <span class="search-icon" aria-hidden="true">🔍</span>
            <input type="search" id="strat-search"
                   placeholder="Search strategies..."
                   data-placeholder-en="Search strategies, commanders..."
                   data-placeholder-ko="전략 이름, 지역 검색...">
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
            <label for="sort-select" class="lang-en-only">Sort:</label>
            <label for="sort-select" class="lang-ko-only">정렬:</label>
            <select id="sort-select" class="filter-select">
                <option value="year-asc" data-en="Year (Oldest First)" data-ko="연도 (오래된 순)">Year (Oldest First)</option>
                <option value="year-desc" data-en="Year (Newest First)" data-ko="연도 (최신 순)">Year (Newest First)</option>
                <option value="innovation-desc" data-en="Innovation (High-Low)" data-ko="혁신 지수 (높은 순)">Innovation</option>
                <option value="utility-desc" data-en="Strategic Utility (High-Low)" data-ko="전략적 효용성 (높은 순)">Strategic Utility</option>
                <option value="name-asc" data-en="Name (A-Z)" data-ko="이름 (가나다순)">Name</option>
            </select>
        </div>

        <div class="results-count">
            <span id="count-display" class="lang-en-only">Showing all</span>
            <span id="count-display-ko" class="lang-ko-only">전체 표시</span>
        </div>
    </div>

    <section class="collection-section">
        <div class="grid-container" id="strategies-grid">
            {% assign sorted_strats = site.strategies | sort: 'year' %}
            {% for strat in sorted_strats %}
            <a href="{{ strat.url | relative_url }}"
               class="item-card"
               data-era="{{ strat.era | default: 'modern' }}"
               data-year="{{ strat.year | default: 0 }}"
               data-name-en="{{ strat.title_en | downcase | escape }}"
               data-name-ko="{{ strat.title_ko | escape }}"
               data-search="{{ strat.title_en | downcase | escape }} {{ strat.title_ko | escape }} {{ strat.region_en | downcase | escape }} {{ strat.region_ko | escape }} {{ strat.summary_en | downcase | escape }} {{ strat.summary_ko | escape }}"
               data-innovation="{{ strat.metrics.innovation_index | default: 0 }}"
               data-utility="{{ strat.metrics.strategic_utility | default: 0 }}">
                <div class="card-visual">
                    {% if strat.thumbnail %}
                    <img src="{{ strat.thumbnail | relative_url }}" alt="{{ strat.title_en }}"
                         onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                    {% endif %}
                    <div class="era-banner era-{{ strat.era | default: 'modern' }}" {% if strat.thumbnail %}style="display:none;"{% endif %}>
                        <div class="era-banner-top">
                            <span class="era-pill {{ strat.era | default: 'modern' }}">
                                <span class="lang-en-only">{{ strat.era | default: 'modern' | capitalize }}</span>
                                <span class="lang-ko-only">{% if strat.era == 'ancient' %}고대{% elsif strat.era == 'medieval' %}중세{% elsif strat.era == 'modern' %}근대{% elsif strat.era == 'contemporary' %}현대{% else %}{{ strat.era }}{% endif %}</span>
                            </span>
                            {% if strat.year %}
                            <span class="year-pill">{% if strat.year < 0 %}{{ strat.year | abs }} BCE{% else %}{{ strat.year }} CE{% endif %}</span>
                            {% endif %}
                        </div>
                        <div class="era-banner-center">
                            <span class="banner-emblem" aria-hidden="true">⚔️</span>
                            {% if strat.region_en %}
                            <span class="banner-region">
                                <span class="lang-en-only">{{ strat.region_en }}</span>
                                <span class="lang-ko-only">{{ strat.region_ko }}</span>
                            </span>
                            {% endif %}
                        </div>
                    </div>
                </div>
                <div class="card-content">
                    <h3 class="card-title-en lang-en-only">{{ strat.title_en }}</h3>
                    <h3 class="card-title-ko lang-ko-only">{{ strat.title_ko }}</h3>
                    <p class="card-summary lang-en-only">{{ strat.summary_en }}</p>
                    <p class="card-summary lang-ko-only">{{ strat.summary_ko }}</p>
                    {% if strat.metrics %}
                    <div class="card-metrics">
                        <span class="metric-badge" title="Innovation">💡 {{ strat.metrics.innovation_index | default: "-" }}</span>
                        <span class="metric-badge" title="Communication">📡 {{ strat.metrics.communication_efficiency | default: "-" }}</span>
                        <span class="metric-badge" title="Strategic Utility">⭐ {{ strat.metrics.strategic_utility | default: "-" }}</span>
                    </div>
                    {% endif %}
                </div>
            </a>
            {% endfor %}

            <div class="empty-state" id="stratEmptyState" style="display: none;">
                <p class="lang-en-only">No strategies match your search or filter criteria.</p>
                <p class="lang-ko-only">검색 또는 필터 조건에 맞는 전략이 없습니다.</p>
            </div>
        </div>
    </section>
</div>

<script markdown="0">
document.addEventListener('DOMContentLoaded', function() {
    const grid = document.getElementById('strategies-grid');
    const searchInput = document.getElementById('strat-search');
    const eraFilter = document.getElementById('era-filter');
    const sortSelect = document.getElementById('sort-select');
    const emptyState = document.getElementById('stratEmptyState');
    const cards = Array.from(grid.querySelectorAll('.item-card'));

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
                case 'innovation-desc':
                    return parseInt(b.dataset.innovation, 10) - parseInt(a.dataset.innovation, 10);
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
        document.getElementById('count-display').textContent = `${visibleCards.length} / ${cards.length} strategies`;
        document.getElementById('count-display-ko').textContent = `총 ${cards.length}개 중 ${visibleCards.length}개 표시`;
    }

    searchInput.addEventListener('input', filterAndSort);
    eraFilter.addEventListener('change', filterAndSort);
    sortSelect.addEventListener('change', filterAndSort);
    document.addEventListener('languageChanged', filterAndSort);

    filterAndSort();
});
</script>
