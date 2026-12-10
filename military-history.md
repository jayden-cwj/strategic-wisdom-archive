---
layout: default
title_en: "Military History"
title_ko: "군사 역사"
permalink: /military-history/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">📜 Chronological Archive of Conflicts</span>
            <span class="lang-ko-only">📜 시대별 군사 역사 연대기</span>
        </div>
        <h1 class="lang-en-only">Military History &amp; Defensive Turning Points</h1>
        <h1 class="lang-ko-only">군사 역사와 방어 전략의 전환점</h1>
        <p class="lang-en-only">
            Examine major conflicts across eras to see how geography, fortifications, logistics, and adaptive doctrine determined the fate of empires.
        </p>
        <p class="lang-ko-only">
            고대부터 현대까지의 주요 전쟁을 통해 지형, 방어 요새, 보급선, 그리고 전략적 적응력이 제국의 운명을 어떻게 가르는지 살펴보세요.
        </p>
    </div>
</section>

<div class="military-history-page container" markdown="0">
    <div class="historical-timeline">
        <div class="era-filter-container">
            <span class="filter-label lang-en-only">Filter by Era</span>
            <span class="filter-label lang-ko-only">시대별 필터</span>
            <div class="era-filter-buttons">
                <button class="era-filter-btn active" data-era="all" type="button">
                    <span class="lang-en-only">All Eras ({{ site.wars.size }})</span>
                    <span class="lang-ko-only">모든 시대 ({{ site.wars.size }})</span>
                </button>
                <button class="era-filter-btn" data-era="ancient" type="button">
                    <span class="lang-en-only">🏛️ Ancient</span>
                    <span class="lang-ko-only">🏛️ 고대</span>
                </button>
                <button class="era-filter-btn" data-era="medieval" type="button">
                    <span class="lang-en-only">🏰 Medieval</span>
                    <span class="lang-ko-only">🏰 중세</span>
                </button>
                <button class="era-filter-btn" data-era="modern" type="button">
                    <span class="lang-en-only">⚔️ Modern</span>
                    <span class="lang-ko-only">⚔️ 근대</span>
                </button>
                <button class="era-filter-btn" data-era="contemporary" type="button">
                    <span class="lang-en-only">🛡️ Contemporary</span>
                    <span class="lang-ko-only">🛡️ 현대</span>
                </button>
            </div>
        </div>

        {% assign all_wars = site.wars | sort: 'year' %}
        {% assign eras = "ancient,medieval,modern,contemporary,future,scifi,fantasy" | split: "," %}

        {% for era in eras %}
            {% assign era_wars = all_wars | where: "era", era %}
            {% if era_wars.size > 0 %}
            <section class="era-section" data-era="{{ era }}">
                <h2 class="era-title">
                    {% if era == "ancient" %}
                        <span class="lang-en-only">🏛️ Ancient Era (Before 500 CE)</span>
                        <span class="lang-ko-only">🏛️ 고대 (서기 500년 이전)</span>
                    {% elsif era == "medieval" %}
                        <span class="lang-en-only">🏰 Medieval Era (500–1500 CE)</span>
                        <span class="lang-ko-only">🏰 중세 (500–1500년)</span>
                    {% elsif era == "modern" %}
                        <span class="lang-en-only">⚔️ Modern Era (1500–1900 CE)</span>
                        <span class="lang-ko-only">⚔️ 근대 (1500–1900년)</span>
                    {% elsif era == "contemporary" %}
                        <span class="lang-en-only">🛡️ Contemporary Era (1900–Present)</span>
                        <span class="lang-ko-only">🛡️ 현대 (1900년–현재)</span>
                    {% elsif era == "scifi" %}
                        <span class="lang-en-only">🚀 Science Fiction</span>
                        <span class="lang-ko-only">🚀 공상과학</span>
                    {% elsif era == "fantasy" %}
                        <span class="lang-en-only">🐉 Fantasy</span>
                        <span class="lang-ko-only">🐉 판타지</span>
                    {% endif %}
                    <span class="entry-count">{{ era_wars.size }}</span>
                </h2>

                <div class="grid-container">
                    {% for war in era_wars %}
                    <a href="{{ war.url | relative_url }}" class="item-card">
                        <div class="card-visual">
                            <div class="era-banner era-war">
                                <div class="era-banner-top">
                                    <span class="era-pill war">
                                        <span class="lang-en-only">War / Conflict</span>
                                        <span class="lang-ko-only">전쟁 / 분쟁</span>
                                    </span>
                                    {% if war.war_info.period_en %}
                                    <span class="year-pill">
                                        <span class="lang-en-only">{{ war.war_info.period_en }}</span>
                                        <span class="lang-ko-only">{{ war.war_info.period_ko }}</span>
                                    </span>
                                    {% endif %}
                                </div>
                                <div class="era-banner-center">
                                    <span class="banner-emblem" aria-hidden="true">📜</span>
                                    {% if war.war_info.location_en %}
                                    <span class="banner-region">
                                        <span class="lang-en-only">{{ war.war_info.location_en }}</span>
                                        <span class="lang-ko-only">{{ war.war_info.location_ko }}</span>
                                    </span>
                                    {% endif %}
                                </div>
                            </div>
                        </div>
                        <div class="card-content">
                            <h3 class="card-title lang-en-only">{{ war.title_en }}</h3>
                            <h3 class="card-title lang-ko-only">{{ war.title_ko }}</h3>
                            <p class="card-summary lang-en-only">{{ war.summary_en }}</p>
                            <p class="card-summary lang-ko-only">{{ war.summary_ko }}</p>
                            <div class="card-metrics">
                                {% if war.defensive_structures %}
                                <span class="metric-badge">
                                    🏰 {{ war.defensive_structures.size }}
                                    <span class="lang-en-only">Fortifications</span>
                                    <span class="lang-ko-only">요새</span>
                                </span>
                                {% endif %}
                                {% if war.major_battles %}
                                <span class="metric-badge">
                                    ⚔️ {{ war.major_battles.size }}
                                    <span class="lang-en-only">Battles</span>
                                    <span class="lang-ko-only">전투</span>
                                </span>
                                {% endif %}
                            </div>
                        </div>
                    </a>
                    {% endfor %}
                </div>
            </section>
            {% endif %}
        {% endfor %}

        <div class="empty-state" id="warEmptyState" style="display: none;">
            <p class="lang-en-only">No recorded wars found for the selected era.</p>
            <p class="lang-ko-only">선택한 시대에 등록된 전쟁 사례가 없습니다.</p>
        </div>
    </div>

    <div class="quick-navigation">
        <div class="section-header">
            <h2 class="section-title lang-en-only">Continue Exploring</h2>
            <h2 class="section-title lang-ko-only">카테고리별 탐색</h2>
        </div>

        <div class="nav-cards">
            <a href="{{ '/fortifications/' | relative_url }}" class="nav-card">
                <div class="nav-icon">🏰</div>
                <div>
                    <h3 class="lang-en-only">Defense Structures</h3>
                    <h3 class="lang-ko-only">방어 구조</h3>
                    <p class="lang-en-only">Fortifications, walls, and defensive architecture</p>
                    <p class="lang-ko-only">요새, 성벽 및 방어 건축 아카이브</p>
                    <span class="nav-count">{{ site.fortifications.size }} <span class="lang-en-only">entries</span><span class="lang-ko-only">건 수록</span></span>
                </div>
            </a>

            <a href="{{ '/strategies/' | relative_url }}" class="nav-card">
                <div class="nav-icon">⚔️</div>
                <div>
                    <h3 class="lang-en-only">Strategic Systems</h3>
                    <h3 class="lang-ko-only">전략 시스템</h3>
                    <p class="lang-en-only">Tactical innovations and enduring defensive doctrines</p>
                    <p class="lang-ko-only">전술적 혁신과 시대를 초월한 방어 교리</p>
                    <span class="nav-count">{{ site.strategies.size }} <span class="lang-en-only">entries</span><span class="lang-ko-only">건 수록</span></span>
                </div>
            </a>
        </div>
    </div>
</div>

<style markdown="0">
.military-history-page {
    padding-bottom: 3rem;
}

.era-filter-container {
    background: var(--bg-surface);
    padding: 1.25rem 1.5rem;
    border-radius: var(--radius-md);
    margin-bottom: 2.5rem;
    border: 1px solid var(--border-subtle);
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem;
}

.filter-label {
    color: var(--text-muted);
    font-size: 0.85rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
}

.era-filter-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 0.55rem;
}

.era-filter-btn {
    background: var(--bg-base);
    border: 1px solid var(--border-default);
    border-radius: var(--radius-pill);
    padding: 0.5rem 1.1rem;
    color: var(--text-secondary);
    font-family: inherit;
    font-size: 0.88rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
}

.era-filter-btn:hover {
    border-color: var(--accent-blue);
    color: var(--text-primary);
}

.era-filter-btn.active {
    background: linear-gradient(135deg, var(--accent-blue), #2563eb);
    border-color: var(--accent-blue);
    color: #fff;
    box-shadow: 0 4px 14px rgba(59, 130, 246, 0.35);
}

.era-section {
    margin-bottom: 3.25rem;
}

.era-section.hidden {
    display: none;
}

.era-title {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: var(--text-primary);
    font-size: 1.45rem;
    margin-bottom: 1.5rem;
    padding-bottom: 0.65rem;
    border-bottom: 1px solid var(--border-subtle);
}

.entry-count {
    font-size: 0.82rem;
    font-weight: 700;
    color: var(--accent-gold);
    background: rgba(226, 177, 84, 0.14);
    border: 1px solid rgba(226, 177, 84, 0.3);
    padding: 0.15rem 0.6rem;
    border-radius: var(--radius-pill);
}

.quick-navigation {
    margin-top: 3.5rem;
}

.nav-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
}

.nav-card {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 1.75rem;
    text-decoration: none;
    color: inherit;
    display: flex;
    align-items: center;
    gap: 1.25rem;
    transition: all 0.25s ease;
}

.nav-card:hover {
    transform: translateY(-4px);
    border-color: var(--border-accent);
    box-shadow: var(--shadow-md);
}

.nav-icon {
    font-size: 2.8rem;
    flex-shrink: 0;
}

.nav-card h3 {
    color: var(--text-primary);
    font-size: 1.2rem;
    margin-bottom: 0.35rem;
}

.nav-card p {
    color: var(--text-muted);
    font-size: 0.9rem;
    margin-bottom: 0.5rem;
}

.nav-count {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--accent-blue-light);
}
</style>

<script markdown="0">
document.addEventListener('DOMContentLoaded', function() {
    const filterButtons = document.querySelectorAll('.era-filter-btn');
    const eraSections = document.querySelectorAll('.era-section');
    const emptyState = document.getElementById('warEmptyState');

    filterButtons.forEach(function(button) {
        button.addEventListener('click', function() {
            const selectedEra = this.dataset.era;
            filterButtons.forEach(function(btn) { btn.classList.remove('active'); });
            this.classList.add('active');

            let visibleCount = 0;
            eraSections.forEach(function(section) {
                if (selectedEra === 'all' || selectedEra === section.dataset.era) {
                    section.classList.remove('hidden');
                    visibleCount++;
                } else {
                    section.classList.add('hidden');
                }
            });

            emptyState.style.display = visibleCount === 0 ? 'block' : 'none';
        });
    });
});
</script>
