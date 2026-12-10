---
layout: default
title_en: "Wisdom Chronicles"
title_ko: "지혜 연대기"
permalink: /insights/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">📖 Bilingual Strategic Essays</span>
            <span class="lang-ko-only">📖 이중 언어 전략 칼럼</span>
        </div>
        <h1 class="lang-en-only">Wisdom Chronicles</h1>
        <h1 class="lang-ko-only">지혜 연대기</h1>
        <p class="lang-en-only">
            Connecting historical defensive architectures to modern challenges in leadership, cybersecurity, organizational resilience, and peace.
        </p>
        <p class="lang-ko-only">
            역사적 방어 시스템에서 추출한 시대를 초월한 원칙을 현대의 리더십, 사이버 보안, 조직 회복력, 평화의 과제로 연결합니다.
        </p>
    </div>
</section>

<div class="insights-page container" markdown="0">
    <div class="insights-grid">
        {% assign sorted_insights = site.insights | sort: 'date' | reverse %}
        {% for insight in sorted_insights %}
        <article class="insight-card">
            <div class="card-content">
                <div class="card-meta">
                    <time datetime="{{ insight.date | date_to_xmlschema }}">
                        {{ insight.date | date: "%B %d, %Y" }}
                    </time>
                    {% if insight.category %}
                    <span class="category-badge">{{ insight.category }}</span>
                    {% endif %}
                </div>

                <h2 class="insight-card-title">
                    <a href="{{ insight.url | relative_url }}">
                        <span class="lang-en-only">{{ insight.title_en }}</span>
                        <span class="lang-ko-only">{{ insight.title_ko }}</span>
                    </a>
                </h2>

                {% if insight.subtitle_en %}
                <p class="insight-card-subtitle lang-en-only">{{ insight.subtitle_en }}</p>
                <p class="insight-card-subtitle lang-ko-only">{{ insight.subtitle_ko }}</p>
                {% endif %}

                <p class="insight-card-summary lang-en-only">{{ insight.summary_en }}</p>
                <p class="insight-card-summary lang-ko-only">{{ insight.summary_ko }}</p>

                {% if insight.tags %}
                <div class="card-tags">
                    {% for tag in insight.tags limit:4 %}
                    <span class="tag">#{{ tag }}</span>
                    {% endfor %}
                </div>
                {% endif %}

                <a href="{{ insight.url | relative_url }}" class="read-more">
                    <span class="lang-en-only">Read Essay &rarr;</span>
                    <span class="lang-ko-only">칼럼 읽기 &rarr;</span>
                </a>
            </div>
        </article>
        {% endfor %}

        {% if site.insights.size == 0 %}
        <div class="empty-state">
            <p class="lang-en-only">No insights published yet.</p>
            <p class="lang-ko-only">아직 게시된 인사이트가 없습니다.</p>
        </div>
        {% endif %}
    </div>
</div>

<style markdown="0">
.insights-page {
    padding-bottom: 3.5rem;
}

.insights-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 1.5rem;
}

.insight-card {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-top: 3px solid var(--accent-gold);
    border-radius: var(--radius-md);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}

.insight-card:hover {
    transform: translateY(-6px);
    border-color: var(--border-accent);
    box-shadow: var(--shadow-md);
}

.card-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.9rem;
    font-size: 0.84rem;
    color: var(--text-muted);
}

.insight-card-title {
    margin-bottom: 0.5rem;
    line-height: 1.35;
}

.insight-card-title a {
    color: var(--text-primary);
    text-decoration: none;
    font-size: 1.32rem;
    font-weight: 700;
}

.insight-card-title a:hover {
    color: var(--accent-blue-light);
}

.insight-card-subtitle {
    font-size: 0.92rem;
    color: var(--accent-gold);
    margin-bottom: 0.75rem;
}

.insight-card-summary {
    color: var(--text-muted);
    font-size: 0.92rem;
    line-height: 1.65;
    margin-bottom: 1.15rem;
    flex: 1;
}

.card-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 1.15rem;
}

.read-more {
    color: var(--accent-blue-light);
    text-decoration: none;
    font-weight: 600;
    font-size: 0.92rem;
    display: inline-flex;
    align-items: center;
}

.read-more:hover {
    transform: translateX(4px);
}

@media (max-width: 768px) {
    .insights-grid {
        grid-template-columns: 1fr;
    }
}
</style>
