---
layout: default
title_en: "Home"
title_ko: "홈"
---

<section class="home-hero" markdown="0">
    <div class="container hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">🛡️ Global Defense &amp; Strategy Archive</span>
            <span class="lang-ko-only">🛡️ 세계 방어 및 전략 지혜 아카이브</span>
        </div>
        <h1 class="hero-title lang-en-only">The Architecture of Protection &amp; Strategic Wisdom</h1>
        <h1 class="hero-title lang-ko-only">보호의 건축과 시대를 초월한 전략적 지혜</h1>
        <p class="hero-subtitle lang-en-only">
            Discover how civilizations across millennia engineered resilient fortifications, information networks, and asymmetric strategies to deter threats and endure crises.
        </p>
        <p class="hero-subtitle lang-ko-only">
            고대부터 현대까지 인류가 어떻게 방어 요새, 조기 경보 네트워크, 비대칭 전략을 설계하여 위협을 억제하고 위기를 극복했는지 탐구합니다.
        </p>

        <div class="hero-cta-row">
            <a href="{{ '/fortifications/' | relative_url }}" class="btn-primary">
                <span class="lang-en-only">Explore Fortifications &rarr;</span>
                <span class="lang-ko-only">방어 구조 탐색하기 &rarr;</span>
            </a>
            <a href="{{ '/map/' | relative_url }}" class="btn-secondary">
                <span class="lang-en-only">🗺️ Open World Map</span>
                <span class="lang-ko-only">🗺️ 세계 지도 열기</span>
            </a>
            <a href="{{ '/simulator/' | relative_url }}" class="btn-secondary">
                <span class="lang-en-only">🧮 Run Simulator</span>
                <span class="lang-ko-only">🧮 시뮬레이터 실행</span>
            </a>
        </div>

        <div class="hero-stats">
            <a href="{{ '/military-history/' | relative_url }}" class="stat-pill">
                <span class="stat-number">{{ site.wars.size }}</span>
                <span class="stat-label lang-en-only">Historic Wars</span>
                <span class="stat-label lang-ko-only">역사적 전쟁</span>
            </a>
            <a href="{{ '/fortifications/' | relative_url }}" class="stat-pill">
                <span class="stat-number">{{ site.fortifications.size }}</span>
                <span class="stat-label lang-en-only">Fortifications</span>
                <span class="stat-label lang-ko-only">방어 구조</span>
            </a>
            <a href="{{ '/strategies/' | relative_url }}" class="stat-pill">
                <span class="stat-number">{{ site.strategies.size }}</span>
                <span class="stat-label lang-en-only">Strategies</span>
                <span class="stat-label lang-ko-only">전략 시스템</span>
            </a>
            <a href="{{ '/insights/' | relative_url }}" class="stat-pill">
                <span class="stat-number">{{ site.insights.size }}</span>
                <span class="stat-label lang-en-only">Insights</span>
                <span class="stat-label lang-ko-only">인사이트</span>
            </a>
        </div>
    </div>
</section>

<div class="dashboard container" markdown="0">
    <!-- Interactive Tools -->
    <section class="collection-section">
        <div class="section-header">
            <div>
                <h2 class="section-title lang-en-only">Interactive Strategic Laboratory</h2>
                <h2 class="section-title lang-ko-only">전략적 지혜를 탐구하는 세 가지 도구</h2>
                <p class="section-subtitle lang-en-only">Analyze, map, and simulate the principles behind history's greatest defensive systems</p>
                <p class="section-subtitle lang-ko-only">역사상 가장 위대한 방어 체계의 원리를 시뮬레이션하고, 지도 위에서 비교하며, 현대적 통찰을 읽어보세요</p>
            </div>
        </div>

        <div class="activities-grid">
            <a href="{{ '/simulator/' | relative_url }}" class="activity-card accent-blue">
                <div class="activity-icon">🧮</div>
                <h3 class="lang-en-only">Strategic Logic Simulator</h3>
                <h3 class="lang-ko-only">전략 논리 시뮬레이터</h3>
                <p class="lang-en-only">
                    Load real historical fortresses or tune deterrence, communication, durability, and terrain to test defensive survival probability.
                </p>
                <p class="lang-ko-only">
                    역사적 요새 프리셋을 불러오거나 억지력, 통신, 내구성, 지형 변수를 조정하여 방어 생존 확률을 실험해 보세요.
                </p>
                <span class="activity-cta lang-en-only">Launch Simulator &rarr;</span>
                <span class="activity-cta lang-ko-only">시뮬레이터 실행 &rarr;</span>
            </a>

            <a href="{{ '/map/' | relative_url }}" class="activity-card accent-emerald">
                <div class="activity-icon">🗺️</div>
                <h3 class="lang-en-only">Global Defense Map</h3>
                <h3 class="lang-ko-only">글로벌 방어 지도</h3>
                <p class="lang-en-only">
                    Navigate fortifications and strategies from Hadrian's Wall and Constantinople to Himeji Castle and Suwon Hwaseong.
                </p>
                <p class="lang-ko-only">
                    하드리아누스 방벽과 콘스탄티노플 성벽부터 히메지성과 수원 화성까지 전 세계 방어 유산을 지도에서 탐색하세요.
                </p>
                <span class="activity-cta lang-en-only">Explore World Map &rarr;</span>
                <span class="activity-cta lang-ko-only">지도 탐색 &rarr;</span>
            </a>

            <a href="{{ '/insights/' | relative_url }}" class="activity-card accent-gold">
                <div class="activity-icon">📖</div>
                <h3 class="lang-en-only">Wisdom Chronicles</h3>
                <h3 class="lang-ko-only">지혜 연대기</h3>
                <p class="lang-en-only">
                    Bilingual essays translating lessons from Thermopylae, the Maginot Line, and Joseon beacons into modern leadership and security.
                </p>
                <p class="lang-ko-only">
                    테르모필레, 마지노선, 조선 봉수대의 교훈을 현대 리더십과 사이버 보안으로 연결하는 이중 언어 칼럼.
                </p>
                <span class="activity-cta lang-en-only">Read Chronicles &rarr;</span>
                <span class="activity-cta lang-ko-only">인사이트 읽기 &rarr;</span>
            </a>
        </div>
    </section>

    <!-- Featured Fortifications -->
    <section class="collection-section">
        <div class="section-header">
            <div>
                <h2 class="section-title lang-en-only">Iconic Fortifications</h2>
                <h2 class="section-title lang-ko-only">역사 속 대표 방어 구조</h2>
                <p class="section-subtitle lang-en-only">Monumental walls, mountain citadels, star forts, and frontier lines</p>
                <p class="section-subtitle lang-ko-only">고대의 성벽과 산성부터 근대 성형 요새와 현대 방어선까지</p>
            </div>
            <a href="{{ '/fortifications/' | relative_url }}" class="view-all lang-en-only">View All ({{ site.fortifications.size }}) &rarr;</a>
            <a href="{{ '/fortifications/' | relative_url }}" class="view-all lang-ko-only">전체 보기 ({{ site.fortifications.size }}) &rarr;</a>
        </div>

        {% assign sorted_forts = site.fortifications | sort: 'year' %}
        <div class="grid-container">
            {% for fort in sorted_forts limit:6 %}
            <a href="{{ fort.url | relative_url }}" class="item-card">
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
                    <h3 class="card-title lang-en-only">{{ fort.title_en }}</h3>
                    <h3 class="card-title lang-ko-only">{{ fort.title_ko }}</h3>
                    <p class="card-summary lang-en-only">{{ fort.summary_en }}</p>
                    <p class="card-summary lang-ko-only">{{ fort.summary_ko }}</p>
                    {% if fort.metrics %}
                    <div class="card-metrics">
                        <span class="metric-badge" title="Deterrence">🛡️ {{ fort.metrics.deterrence_level | default: "-" }}</span>
                        <span class="metric-badge" title="Durability">🧱 {{ fort.metrics.defensive_durability | default: "-" }}</span>
                        <span class="metric-badge" title="Strategic Utility">⭐ {{ fort.metrics.strategic_utility | default: "-" }}</span>
                    </div>
                    {% endif %}
                </div>
            </a>
            {% endfor %}
        </div>
    </section>

    <!-- Featured Strategies -->
    <section class="collection-section">
        <div class="section-header">
            <div>
                <h2 class="section-title lang-en-only">Masterworks of Strategic Thinking</h2>
                <h2 class="section-title lang-ko-only">역사를 바꾼 전략 시스템</h2>
                <p class="section-subtitle lang-en-only">Asymmetric defense, elastic depth, naval geometry, and deterrence doctrine</p>
                <p class="section-subtitle lang-ko-only">비대칭 방어, 종심 방어, 학익진 해전술, 그리고 무장 중립 억지 교리</p>
            </div>
            <a href="{{ '/strategies/' | relative_url }}" class="view-all lang-en-only">View All ({{ site.strategies.size }}) &rarr;</a>
            <a href="{{ '/strategies/' | relative_url }}" class="view-all lang-ko-only">전체 보기 ({{ site.strategies.size }}) &rarr;</a>
        </div>

        {% assign sorted_strats = site.strategies | sort: 'year' %}
        <div class="grid-container">
            {% for strat in sorted_strats limit:6 %}
            <a href="{{ strat.url | relative_url }}" class="item-card">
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
                    <h3 class="card-title lang-en-only">{{ strat.title_en }}</h3>
                    <h3 class="card-title lang-ko-only">{{ strat.title_ko }}</h3>
                    <p class="card-summary lang-en-only">{{ strat.summary_en }}</p>
                    <p class="card-summary lang-ko-only">{{ strat.summary_ko }}</p>
                    {% if strat.metrics %}
                    <div class="card-metrics">
                        <span class="metric-badge" title="Innovation">💡 {{ strat.metrics.innovation_index | default: "-" }}</span>
                        <span class="metric-badge" title="Communication">📡 {{ strat.metrics.communication_efficiency | default: "-" }}</span>
                        <span class="metric-badge" title="Utility">⭐ {{ strat.metrics.strategic_utility | default: "-" }}</span>
                    </div>
                    {% endif %}
                </div>
            </a>
            {% endfor %}
        </div>
    </section>

    <!-- Featured Wars -->
    <section class="collection-section">
        <div class="section-header">
            <div>
                <h2 class="section-title lang-en-only">Decisive Historical Conflicts</h2>
                <h2 class="section-title lang-ko-only">주요 역사적 전쟁과 분쟁</h2>
                <p class="section-subtitle lang-en-only">How fortifications and strategies collided in history's turning points</p>
                <p class="section-subtitle lang-ko-only">역사의 전환점에서 방어 구조와 전략이 어떻게 맞부딪혔는지 살펴보세요</p>
            </div>
            <a href="{{ '/military-history/' | relative_url }}" class="view-all lang-en-only">Full Timeline ({{ site.wars.size }}) &rarr;</a>
            <a href="{{ '/military-history/' | relative_url }}" class="view-all lang-ko-only">전체 연대기 ({{ site.wars.size }}) &rarr;</a>
        </div>

        {% assign sorted_wars = site.wars | sort: 'year' %}
        <div class="grid-container">
            {% for war in sorted_wars limit:3 %}
            <a href="{{ war.url | relative_url }}" class="item-card">
                <div class="card-visual">
                    <div class="era-banner era-war">
                        <div class="era-banner-top">
                            <span class="era-pill {{ war.era | default: 'ancient' }}">
                                <span class="lang-en-only">{{ war.era | default: 'ancient' | capitalize }}</span>
                                <span class="lang-ko-only">{% if war.era == 'ancient' %}고대{% elsif war.era == 'medieval' %}중세{% elsif war.era == 'modern' %}근대{% elsif war.era == 'contemporary' %}현대{% else %}{{ war.era }}{% endif %}</span>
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
                        <span class="metric-badge">🏰 {{ war.defensive_structures.size }}</span>
                        {% endif %}
                        {% if war.major_battles %}
                        <span class="metric-badge">⚔️ {{ war.major_battles.size }}</span>
                        {% endif %}
                    </div>
                </div>
            </a>
            {% endfor %}
        </div>
    </section>

    <!-- Latest Insights -->
    <section class="collection-section">
        <div class="section-header">
            <div>
                <h2 class="section-title lang-en-only">Latest Wisdom Chronicles</h2>
                <h2 class="section-title lang-ko-only">최신 지혜 연대기</h2>
            </div>
            <a href="{{ '/insights/' | relative_url }}" class="view-all lang-en-only">All Insights &rarr;</a>
            <a href="{{ '/insights/' | relative_url }}" class="view-all lang-ko-only">전체 보기 &rarr;</a>
        </div>

        {% assign latest_insights = site.insights | sort: 'date' | reverse %}
        <div class="insights-list">
            {% for insight in latest_insights limit:3 %}
            <a href="{{ insight.url | relative_url }}" class="insight-preview">
                <div class="insight-meta">
                    <time>{{ insight.date | date: "%B %d, %Y" }}</time>
                    {% if insight.category %}
                    <span class="category-badge">{{ insight.category }}</span>
                    {% endif %}
                </div>
                <h3 class="lang-en-only">{{ insight.title_en }}</h3>
                <h3 class="lang-ko-only">{{ insight.title_ko }}</h3>
                <p class="lang-en-only">{{ insight.summary_en | truncate: 170 }}</p>
                <p class="lang-ko-only">{{ insight.summary_ko | truncate: 150 }}</p>
            </a>
            {% endfor %}
        </div>
    </section>
</div>

<style markdown="0">
.home-hero {
    position: relative;
    padding: 4.5rem 0 3.75rem;
    margin-bottom: 3.5rem;
    border-bottom: 1px solid var(--border-subtle);
    background:
        radial-gradient(ellipse 70% 60% at 50% 0%, rgba(59, 130, 246, 0.22) 0%, transparent 70%),
        radial-gradient(ellipse 40% 50% at 85% 80%, rgba(226, 177, 84, 0.12) 0%, transparent 70%),
        repeating-linear-gradient(90deg, rgba(148, 163, 184, 0.03) 0 1px, transparent 1px 56px),
        repeating-linear-gradient(0deg, rgba(148, 163, 184, 0.03) 0 1px, transparent 1px 56px);
}

.hero-inner {
    text-align: center;
    max-width: 900px;
}

.hero-title {
    font-family: var(--font-display);
    font-size: clamp(2.1rem, 4.8vw, 3.4rem);
    font-weight: 700;
    line-height: 1.18;
    color: var(--text-primary);
    margin-bottom: 1.15rem;
    letter-spacing: 0.01em;
}

body[data-lang="ko"] .hero-title {
    font-family: var(--font-sans);
    font-weight: 800;
    letter-spacing: -0.02em;
}

.hero-subtitle {
    font-size: 1.12rem;
    color: var(--text-secondary);
    max-width: 720px;
    margin: 0 auto 2rem;
    line-height: 1.75;
}

.hero-cta-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.85rem;
    margin-bottom: 2.75rem;
}

.btn-primary,
.btn-secondary {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.45rem;
    padding: 0.8rem 1.5rem;
    border-radius: var(--radius-pill);
    font-weight: 600;
    font-size: 0.95rem;
    text-decoration: none;
    transition: all 0.22s ease;
}

.btn-primary {
    background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
    color: #fff;
    box-shadow: 0 6px 20px rgba(59, 130, 246, 0.35);
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 26px rgba(59, 130, 246, 0.48);
    color: #fff;
}

.btn-secondary {
    background: rgba(18, 27, 38, 0.85);
    color: var(--text-primary);
    border: 1px solid var(--border-default);
}

.btn-secondary:hover {
    border-color: var(--accent-blue);
    background: rgba(59, 130, 246, 0.14);
    transform: translateY(-2px);
}

.hero-stats {
    display: grid;
    grid-template-columns: repeat(4, minmax(120px, 1fr));
    gap: 1rem;
    max-width: 740px;
    margin: 0 auto;
}

.stat-pill {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 1.15rem 1rem;
    background: rgba(18, 27, 38, 0.78);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    text-decoration: none;
    transition: all 0.22s ease;
}

.stat-pill:hover {
    border-color: var(--border-accent);
    transform: translateY(-3px);
}

.stat-number {
    font-size: 2.1rem;
    font-weight: 800;
    color: var(--accent-gold);
    line-height: 1.1;
    margin-bottom: 0.25rem;
}

.stat-label {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--text-muted);
    letter-spacing: 0.03em;
}

.activities-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 1.5rem;
}

.activity-card {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 2rem 1.75rem;
    text-decoration: none;
    display: flex;
    flex-direction: column;
    transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}

.activity-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-md);
}

.activity-card.accent-blue:hover { border-color: rgba(59, 130, 246, 0.6); }
.activity-card.accent-emerald:hover { border-color: rgba(16, 185, 129, 0.6); }
.activity-card.accent-gold:hover { border-color: rgba(226, 177, 84, 0.6); }

.activity-icon {
    font-size: 2.6rem;
    margin-bottom: 1rem;
}

.activity-card h3 {
    font-size: 1.28rem;
    color: var(--text-primary);
    margin-bottom: 0.65rem;
}

.activity-card p {
    font-size: 0.92rem;
    color: var(--text-muted);
    line-height: 1.65;
    flex: 1;
    margin-bottom: 1.25rem;
}

.activity-cta {
    font-size: 0.9rem;
    font-weight: 700;
    color: var(--accent-blue-light);
}

.activity-card.accent-emerald .activity-cta { color: #34d399; }
.activity-card.accent-gold .activity-cta { color: var(--accent-gold); }

.insights-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
    gap: 1.25rem;
}

.insight-preview {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-left: 3px solid var(--accent-gold);
    border-radius: var(--radius-md);
    padding: 1.5rem;
    text-decoration: none;
    display: flex;
    flex-direction: column;
    transition: transform 0.22s ease, border-color 0.22s ease;
}

.insight-preview:hover {
    transform: translateY(-4px);
    border-color: var(--border-accent);
}

.insight-preview h3 {
    color: var(--text-primary);
    font-size: 1.15rem;
    margin-bottom: 0.5rem;
    line-height: 1.4;
}

.insight-preview p {
    color: var(--text-muted);
    font-size: 0.9rem;
    line-height: 1.6;
}

@media (max-width: 768px) {
    .home-hero {
        padding: 3rem 0 2.5rem;
    }

    .hero-stats {
        grid-template-columns: repeat(2, 1fr);
    }
}
</style>
