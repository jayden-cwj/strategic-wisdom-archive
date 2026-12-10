---
layout: default
title_en: "Strategic Logic Simulator"
title_ko: "전략 논리 시뮬레이터"
permalink: /simulator/
---

<section class="page-hero" markdown="0">
    <div class="container page-hero-inner">
        <div class="page-eyebrow">
            <span class="lang-en-only">🧮 Interactive Defense Modeling</span>
            <span class="lang-ko-only">🧮 대화형 방어 논리 모델링</span>
        </div>
        <h1 class="lang-en-only">Strategic Logic Simulator</h1>
        <h1 class="lang-ko-only">전략 논리 시뮬레이터</h1>
        <p class="lang-en-only">
            Test defensive architectures by tuning six core strategic variables — or load famous historical fortresses to compare why some endured centuries while others fell.
        </p>
        <p class="lang-ko-only">
            6가지 핵심 전략 변수를 직접 조정하거나 역사 속 유명 요새 프리셋을 불러와 어떤 시스템이 수세기를 버티고 어떤 시스템이 무너졌는지 실험해 보세요.
        </p>
    </div>
</section>

<div class="simulator-container container" markdown="0">
    <!-- Historical Presets Strip -->
    <div class="presets-bar">
        <div class="presets-header">
            <h2 class="lang-en-only">Load Historical Case Preset</h2>
            <h2 class="lang-ko-only">역사적 사례 프리셋 불러오기</h2>
            <span class="presets-hint lang-en-only">Click any fortress to load its historical metrics</span>
            <span class="presets-hint lang-ko-only">요새를 클릭하면 실제 역사 지표가 즉시 반영됩니다</span>
        </div>
        <div class="preset-chips" id="preset-chips">
            {% assign sorted_forts = site.fortifications | sort: 'year' %}
            {% for fort in sorted_forts %}
            <button type="button" class="preset-chip" data-preset-id="{{ fort.slug }}">
                <span class="lang-en-only">🏰 {{ fort.title_en }}</span>
                <span class="lang-ko-only">🏰 {{ fort.title_ko }}</span>
            </button>
            {% endfor %}
            <button type="button" class="preset-chip special" data-preset-id="balanced">
                <span class="lang-en-only">⚖️ Balanced Baseline</span>
                <span class="lang-ko-only">⚖️ 균형 기준선</span>
            </button>
        </div>
    </div>

    <div class="simulator-body">
        <!-- Left: Controls -->
        <div class="simulator-controls">
            <div class="panel-heading">
                <h2 class="lang-en-only">Defense System Variables</h2>
                <h2 class="lang-ko-only">방어 시스템 변수</h2>
                <a id="active-preset-link" class="preset-profile-link" href="#" style="display:none;">
                    <span class="lang-en-only">View Full Case &rarr;</span>
                    <span class="lang-ko-only">사례 상세 보기 &rarr;</span>
                </a>
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="deterrence">
                        <span class="lang-en-only">Deterrence Level (14%)</span>
                        <span class="lang-ko-only">억지력 — 심리적 위압감 (14%)</span>
                    </label>
                    <span class="value-display" id="deterrence-value">60</span>
                </div>
                <p class="help-text lang-en-only">Psychological cost imposed on potential attackers before engagement</p>
                <p class="help-text lang-ko-only">교전 전 잠재적 침략자에게 부여하는 심리적·정치적 부담</p>
                <input type="range" id="deterrence" min="0" max="100" value="60" step="1">
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="communication">
                        <span class="lang-en-only">Communication Efficiency (24%)</span>
                        <span class="lang-ko-only">통신 효율성 — 조기 경보망 (24%)</span>
                    </label>
                    <span class="value-display" id="communication-value">60</span>
                </div>
                <p class="help-text lang-en-only">Speed and clarity of early warning signals and coordinated response</p>
                <p class="help-text lang-ko-only">봉화·신호망 등 위협 탐지와 연합 대응의 전파 속도</p>
                <input type="range" id="communication" min="0" max="100" value="60" step="1">
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="durability">
                        <span class="lang-en-only">Defensive Durability (20%)</span>
                        <span class="lang-ko-only">방어 내구성 — 물리적 강도 (20%)</span>
                    </label>
                    <span class="value-display" id="durability-value">60</span>
                </div>
                <p class="help-text lang-en-only">Physical structural resilience against siege weapons and sustained assault</p>
                <p class="help-text lang-ko-only">공성 병기와 장기간 포격·돌격을 버텨내는 물리적 강도</p>
                <input type="range" id="durability" min="0" max="100" value="60" step="1">
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="terrain">
                        <span class="lang-en-only">Terrain Advantage (16%)</span>
                        <span class="lang-ko-only">지형 이점 — 자연 지리 활용 (16%)</span>
                    </label>
                    <span class="value-display" id="terrain-value">60</span>
                </div>
                <p class="help-text lang-en-only">Force multiplication through cliffs, passes, straits, and elevation</p>
                <p class="help-text lang-ko-only">절벽, 산악 협곡, 해협 등 자연 지형을 활용한 전력 배가 효과</p>
                <input type="range" id="terrain" min="0" max="100" value="60" step="1">
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="resources">
                        <span class="lang-en-only">Logistics &amp; Sustainability (10%)</span>
                        <span class="lang-ko-only">보급 지속성 — 자원 가용성 (10%)</span>
                    </label>
                    <span class="value-display" id="resources-value">60</span>
                </div>
                <p class="help-text lang-en-only">Water, food, garrison maintenance, and long-term siege endurance</p>
                <p class="help-text lang-ko-only">장기 포위전을 버티기 위한 식수·식량·유지보수 지속 가능성</p>
                <input type="range" id="resources" min="0" max="100" value="60" step="1">
            </div>

            <div class="control-group">
                <div class="control-top">
                    <label for="utility">
                        <span class="lang-en-only">Strategic Utility &amp; Adaptability (16%)</span>
                        <span class="lang-ko-only">전략적 효용성 및 유연성 (16%)</span>
                    </label>
                    <span class="value-display" id="utility-value">60</span>
                </div>
                <p class="help-text lang-en-only">Overall alignment with grand strategy and resistance to being bypassed</p>
                <p class="help-text lang-ko-only">전체 국가 전략과의 정합성 및 우회·환경 변화에 대한 대응력</p>
                <input type="range" id="utility" min="0" max="100" value="60" step="1">
            </div>
        </div>

        <!-- Right: Results & Radar -->
        <div class="simulator-results">
            <div class="result-display">
                <div class="result-top">
                    <div>
                        <span class="result-eyebrow lang-en-only">Calculated Defense Index</span>
                        <span class="result-eyebrow lang-ko-only">종합 방어 생존 확률</span>
                        <div class="survival-score" id="survival-score">60%</div>
                        <p class="score-label lang-en-only" id="score-label-en">Strong Defense</p>
                        <p class="score-label lang-ko-only" id="score-label-ko">강력한 방어</p>
                    </div>
                    <div class="sim-radar-box">
                        <svg id="simRadar" viewBox="0 0 240 220" aria-label="Live Defense Profile"></svg>
                    </div>
                </div>
                <div class="score-bar">
                    <div class="score-fill" id="score-fill" style="width: 60%"></div>
                </div>
            </div>

            <div class="insights-panel">
                <h3 class="lang-en-only">Strategic Assessment</h3>
                <h3 class="lang-ko-only">전략적 종합 평가</h3>
                <div id="analysis-output" class="analysis-text"></div>
            </div>

            <div class="diag-grid">
                <div class="strength-analysis">
                    <h3 class="lang-en-only">Key Strengths (&ge;75)</h3>
                    <h3 class="lang-ko-only">핵심 강점 (75 이상)</h3>
                    <ul id="strengths-list" class="diag-list strengths"></ul>
                </div>

                <div class="weakness-analysis">
                    <h3 class="lang-en-only">Vulnerabilities (&lt;55)</h3>
                    <h3 class="lang-ko-only">취약 지점 (55 미만)</h3>
                    <ul id="weaknesses-list" class="diag-list weaknesses"></ul>
                </div>
            </div>
        </div>
    </div>
</div>

<script markdown="0">
(function() {
    const metrics = {
        deterrence: 60,
        communication: 60,
        durability: 60,
        terrain: 60,
        resources: 60,
        utility: 60
    };

    const weights = {
        deterrence: 0.14,
        communication: 0.24,
        durability: 0.20,
        terrain: 0.16,
        resources: 0.10,
        utility: 0.16
    };

    const presets = {
        {% for fort in site.fortifications %}
        {{ fort.slug | jsonify }}: {
            deterrence: {{ fort.metrics.deterrence_level | default: 70 }},
            communication: {{ fort.metrics.communication_efficiency | default: 70 }},
            durability: {{ fort.metrics.defensive_durability | default: 70 }},
            terrain: {{ fort.metrics.terrain_advantage | default: 70 }},
            resources: {{ fort.metrics.resource_cost | default: 70 }},
            utility: {{ fort.metrics.strategic_utility | default: 70 }},
            url: {{ fort.url | relative_url | jsonify }},
            note_en: {{ fort.key_insight_en | default: fort.summary_en | jsonify }},
            note_ko: {{ fort.key_insight_ko | default: fort.summary_ko | jsonify }}
        },
        {% endfor %}
        'balanced': {
            deterrence: 70,
            communication: 70,
            durability: 70,
            terrain: 70,
            resources: 70,
            utility: 70,
            url: null,
            note_en: 'A balanced multi-layered defense system avoids extreme single-point failures while maintaining manageable upkeep.',
            note_ko: '균형 잡힌 다층 방어 시스템은 과도한 비용 없이 단일 지점 붕괴를 방지하는 안정적인 기준선입니다.'
        }
    };

    let activePresetId = null;

    function renderRadar() {
        const svg = document.getElementById('simRadar');
        if (!svg) return;
        const lang = document.body.getAttribute('data-lang') || 'en';
        const axes = [
            { en: 'Deter', ko: '억지력', val: metrics.deterrence },
            { en: 'Comm', ko: '통신', val: metrics.communication },
            { en: 'Durab', ko: '내구', val: metrics.durability },
            { en: 'Terrain', ko: '지형', val: metrics.terrain },
            { en: 'Supply', ko: '보급', val: metrics.resources },
            { en: 'Utility', ko: '효용', val: metrics.utility }
        ];
        const cx = 120, cy = 110, r = 72, n = axes.length;
        let html = '';

        [0.25, 0.5, 0.75, 1].forEach(function(s) {
            const pts = axes.map(function(_, i) {
                const a = (Math.PI * 2 * i / n) - Math.PI / 2;
                return (cx + r * s * Math.cos(a)).toFixed(1) + ',' + (cy + r * s * Math.sin(a)).toFixed(1);
            }).join(' ');
            html += `<polygon points="${pts}" fill="none" stroke="rgba(148,163,184,0.22)" stroke-width="1"/>`;
        });

        axes.forEach(function(ax, i) {
            const a = (Math.PI * 2 * i / n) - Math.PI / 2;
            html += `<line x1="${cx}" y1="${cy}" x2="${(cx + r * Math.cos(a)).toFixed(1)}" y2="${(cy + r * Math.sin(a)).toFixed(1)}" stroke="rgba(148,163,184,0.18)" stroke-width="1"/>`;
            const lx = cx + (r + 20) * Math.cos(a);
            const ly = cy + (r + 16) * Math.sin(a);
            html += `<text x="${lx.toFixed(1)}" y="${ly.toFixed(1)}" text-anchor="middle" dominant-baseline="middle" fill="#cbd5e1" font-size="10" font-weight="600">${lang === 'ko' ? ax.ko : ax.en}</text>`;
        });

        const dataPts = axes.map(function(ax, i) {
            const a = (Math.PI * 2 * i / n) - Math.PI / 2;
            const ratio = ax.val / 100;
            return (cx + r * ratio * Math.cos(a)).toFixed(1) + ',' + (cy + r * ratio * Math.sin(a)).toFixed(1);
        }).join(' ');

        html += `<polygon points="${dataPts}" fill="rgba(59,130,246,0.34)" stroke="#60a5fa" stroke-width="2"/>`;
        axes.forEach(function(ax, i) {
            const a = (Math.PI * 2 * i / n) - Math.PI / 2;
            const ratio = ax.val / 100;
            html += `<circle cx="${(cx + r * ratio * Math.cos(a)).toFixed(1)}" cy="${(cy + r * ratio * Math.sin(a)).toFixed(1)}" r="3.2" fill="#e2b154" stroke="#0b1118" stroke-width="1.2"/>`;
        });
        svg.innerHTML = html;
    }

    function updateSimulator() {
        const survivalScore = Math.round(
            metrics.deterrence * weights.deterrence +
            metrics.communication * weights.communication +
            metrics.durability * weights.durability +
            metrics.terrain * weights.terrain +
            metrics.resources * weights.resources +
            metrics.utility * weights.utility
        );

        document.getElementById('survival-score').textContent = survivalScore + '%';
        const scoreFill = document.getElementById('score-fill');
        scoreFill.style.width = survivalScore + '%';

        if (survivalScore >= 82) {
            scoreFill.style.background = 'linear-gradient(90deg, #059669, #34d399)';
        } else if (survivalScore >= 65) {
            scoreFill.style.background = 'linear-gradient(90deg, #2563eb, #38bdf8)';
        } else if (survivalScore >= 45) {
            scoreFill.style.background = 'linear-gradient(90deg, #d97706, #fbbf24)';
        } else {
            scoreFill.style.background = 'linear-gradient(90deg, #dc2626, #f87171)';
        }

        const labelEn = survivalScore >= 82 ? 'Exceptional Multi-Layered Defense' :
                        survivalScore >= 65 ? 'Strong Strategic Defense' :
                        survivalScore >= 45 ? 'Moderate Defense (Exposed Flanks)' : 'Vulnerable Defense System';
        const labelKo = survivalScore >= 82 ? '탁월한 다층 방어 체계' :
                        survivalScore >= 65 ? '견고한 전략적 방어' :
                        survivalScore >= 45 ? '보통 수준 방어 (취약 구간 존재)' : '취약한 방어 시스템';

        document.getElementById('score-label-en').textContent = labelEn;
        document.getElementById('score-label-ko').textContent = labelKo;

        let textEn = '';
        let textKo = '';
        if (activePresetId && presets[activePresetId]) {
            textEn = presets[activePresetId].note_en;
            textKo = presets[activePresetId].note_ko;
        } else if (metrics.durability >= 85 && metrics.utility < 55) {
            textEn = 'Warning — Maginot Line Paradox detected: extreme physical fortification paired with low strategic flexibility invites adversaries to bypass rather than assault head-on.';
            textKo = '경고 — 마지노선 역설 감지: 압도적인 물리적 방어력에 비해 전략적 유연성이 낮으면, 적은 정면 돌파 대신 우회 기동을 선택합니다.';
        } else if (survivalScore >= 82) {
            textEn = 'This architecture achieves elite resilience. Strong early-warning communication combined with durable structures and terrain leverage creates a high-deterrence system that exhausts attackers.';
            textKo = '이 아키텍처는 최상위 수준의 회복력을 갖추었습니다. 신속한 조기 경보망, 견고한 방어선, 지형 우위가 결합되어 공격자의 의지를 꺾는 억지력을 발휘합니다.';
        } else if (survivalScore >= 65) {
            textEn = 'A capable defensive posture with clear strengths. Elevating communication efficiency (24% weight) or strategic adaptability (16% weight) will yield the highest survival gains.';
            textKo = '분명한 강점을 갖춘 견고한 방어 태세입니다. 통신 효율성(가중치 24%)이나 전략적 유연성(16%)을 높이면 생존 확률을 가장 크게 끌어올릴 수 있습니다.';
        } else if (survivalScore >= 45) {
            textEn = 'Moderate survivability with exploitable gaps. Prioritize signal networks and terrain integration before pouring excess resources into static walls alone.';
            textKo = '적의 돌파를 허용할 수 있는 공백이 존재합니다. 정적인 성벽에만 자원을 쏟기보다 조기 경보 통신망과 지형 통합을 우선 개선하세요.';
        } else {
            textEn = 'Critical systemic vulnerability. Without reliable early warning and structural durability, even local raids can cascade into strategic collapse.';
            textKo = '심각한 체계적 취약 상태입니다. 신뢰할 수 있는 조기 경보와 물리적 내구성이 없으면 국지적 공격만으로도 방어선 전체가 붕괴할 수 있습니다.';
        }

        document.getElementById('analysis-output').innerHTML =
            `<p class="lang-en-only">${textEn}</p><p class="lang-ko-only">${textKo}</p>`;

        const defs = [
            { key: 'communication', en: 'Communication Efficiency', ko: '통신 효율성', w: 24 },
            { key: 'durability', en: 'Defensive Durability', ko: '방어 내구성', w: 20 },
            { key: 'terrain', en: 'Terrain Advantage', ko: '지형 이점', w: 16 },
            { key: 'utility', en: 'Strategic Utility', ko: '전략적 효용성', w: 16 },
            { key: 'deterrence', en: 'Deterrence Level', ko: '억지력', w: 14 },
            { key: 'resources', en: 'Logistics & Supply', ko: '보급 지속성', w: 10 }
        ];

        const strengths = defs.filter(d => metrics[d.key] >= 75);
        const weaknesses = defs.filter(d => metrics[d.key] < 55);

        const sList = document.getElementById('strengths-list');
        if (strengths.length === 0) {
            sList.innerHTML = `<li class="lang-en-only">No standout strengths yet (raise key metrics to 75+)</li><li class="lang-ko-only">두드러진 강점 없음 (주요 지표를 75 이상으로 조정)</li>`;
        } else {
            sList.innerHTML = strengths.map(s =>
                `<li class="lang-en-only"><strong>${s.en}</strong>: ${metrics[s.key]}/100</li><li class="lang-ko-only"><strong>${s.ko}</strong>: ${metrics[s.key]}/100</li>`
            ).join('');
        }

        const wList = document.getElementById('weaknesses-list');
        if (weaknesses.length === 0) {
            wList.innerHTML = `<li class="lang-en-only">No critical vulnerabilities detected (all &ge; 55)</li><li class="lang-ko-only">치명적 취약점 없음 (모든 지표 55 이상)</li>`;
        } else {
            wList.innerHTML = weaknesses.map(w =>
                `<li class="lang-en-only"><strong>${w.en}</strong>: ${metrics[w.key]}/100 (Weight ${w.w}%)</li><li class="lang-ko-only"><strong>${w.ko}</strong>: ${metrics[w.key]}/100 (가중치 ${w.w}%)</li>`
            ).join('');
        }

        renderRadar();
    }

    function loadPreset(presetId) {
        const preset = presets[presetId];
        if (!preset) return;
        activePresetId = presetId;

        ['deterrence', 'communication', 'durability', 'terrain', 'resources', 'utility'].forEach(function(key) {
            metrics[key] = preset[key];
            document.getElementById(key).value = preset[key];
            document.getElementById(key + '-value').textContent = preset[key];
        });

        document.querySelectorAll('.preset-chip').forEach(function(btn) {
            btn.classList.toggle('active', btn.dataset.presetId === presetId);
        });

        const link = document.getElementById('active-preset-link');
        if (preset.url) {
            link.href = preset.url;
            link.style.display = 'inline-flex';
        } else {
            link.style.display = 'none';
        }

        updateSimulator();
    }

    document.addEventListener('DOMContentLoaded', function() {
        document.querySelectorAll('.preset-chip').forEach(function(btn) {
            btn.addEventListener('click', function() {
                loadPreset(this.dataset.presetId);
            });
        });

        ['deterrence', 'communication', 'durability', 'terrain', 'resources', 'utility'].forEach(function(id) {
            const slider = document.getElementById(id);
            const valEl = document.getElementById(id + '-value');
            slider.addEventListener('input', function() {
                activePresetId = null;
                document.querySelectorAll('.preset-chip').forEach(b => b.classList.remove('active'));
                document.getElementById('active-preset-link').style.display = 'none';
                metrics[id] = parseInt(this.value, 10);
                valEl.textContent = this.value;
                updateSimulator();
            });
        });

        document.addEventListener('languageChanged', renderRadar);

        // Load first historical preset or default
        if (presets['theodosian-walls']) {
            loadPreset('theodosian-walls');
        } else if (presets['great-wall']) {
            loadPreset('great-wall');
        } else {
            updateSimulator();
        }
    });
})();
</script>

<style markdown="0">
.simulator-container {
    padding-bottom: 3.5rem;
}

.presets-bar {
    background: var(--bg-surface);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 1.35rem 1.5rem;
    margin-bottom: 2rem;
}

.presets-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1rem;
}

.presets-header h2 {
    font-size: 1.05rem;
    color: var(--accent-gold);
    text-transform: uppercase;
    letter-spacing: 0.06em;
}

.presets-hint {
    font-size: 0.85rem;
    color: var(--text-muted);
}

.preset-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.55rem;
}

.preset-chip {
    background: var(--bg-base);
    color: var(--text-secondary);
    border: 1px solid var(--border-default);
    border-radius: var(--radius-pill);
    padding: 0.45rem 0.95rem;
    font-family: inherit;
    font-size: 0.84rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
}

.preset-chip:hover {
    border-color: var(--accent-blue);
    color: var(--text-primary);
    transform: translateY(-1px);
}

.preset-chip.active {
    background: linear-gradient(135deg, var(--accent-blue), #2563eb);
    border-color: var(--accent-blue);
    color: #fff;
    box-shadow: 0 4px 14px rgba(59, 130, 246, 0.35);
}

.preset-chip.special {
    border-style: dashed;
}

.simulator-body {
    display: grid;
    grid-template-columns: 1fr 1.15fr;
    gap: 2rem;
    align-items: start;
}

.simulator-controls {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 1.75rem;
}

.panel-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1.5rem;
    padding-bottom: 0.85rem;
    border-bottom: 1px solid var(--border-subtle);
}

.panel-heading h2 {
    font-size: 1.25rem;
    color: var(--text-primary);
}

.preset-profile-link {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--accent-gold);
    text-decoration: none;
    padding: 0.3rem 0.7rem;
    border-radius: var(--radius-pill);
    background: rgba(226, 177, 84, 0.12);
    border: 1px solid rgba(226, 177, 84, 0.3);
}

.control-group {
    margin-bottom: 1.45rem;
}

.control-group:last-child {
    margin-bottom: 0;
}

.control-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.2rem;
}

.control-top label {
    font-weight: 600;
    font-size: 0.94rem;
    color: var(--text-primary);
}

.value-display {
    font-weight: 800;
    font-size: 0.95rem;
    color: var(--accent-blue-light);
    background: rgba(59, 130, 246, 0.14);
    border: 1px solid rgba(59, 130, 246, 0.3);
    padding: 0.1rem 0.6rem;
    border-radius: var(--radius-pill);
    min-width: 44px;
    text-align: center;
}

.help-text {
    font-size: 0.82rem;
    color: var(--text-muted);
    margin-bottom: 0.55rem;
}

.control-group input[type="range"] {
    width: 100%;
    height: 7px;
    background: rgba(148, 163, 184, 0.2);
    border-radius: var(--radius-pill);
    outline: none;
    -webkit-appearance: none;
    appearance: none;
}

.control-group input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    appearance: none;
    width: 18px;
    height: 18px;
    background: var(--accent-gold);
    border: 2px solid #0b1118;
    border-radius: 50%;
    cursor: pointer;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

.control-group input[type="range"]::-moz-range-thumb {
    width: 18px;
    height: 18px;
    background: var(--accent-gold);
    border: 2px solid #0b1118;
    border-radius: 50%;
    cursor: pointer;
}

.result-display {
    background: linear-gradient(145deg, #16263d 0%, #101a28 100%);
    border: 1px solid rgba(59, 130, 246, 0.35);
    border-radius: var(--radius-md);
    padding: 1.75rem;
    margin-bottom: 1.5rem;
    box-shadow: var(--shadow-md);
}

.result-top {
    display: grid;
    grid-template-columns: 1fr 220px;
    gap: 1.25rem;
    align-items: center;
}

.result-eyebrow {
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--accent-gold);
}

.survival-score {
    font-size: 3.6rem;
    font-weight: 800;
    line-height: 1.1;
    color: var(--text-primary);
    margin: 0.35rem 0;
}

.score-label {
    font-size: 1.08rem;
    font-weight: 600;
    color: var(--accent-blue-light);
}

.sim-radar-box svg {
    width: 100%;
    height: auto;
    display: block;
}

.score-bar {
    width: 100%;
    height: 14px;
    background: rgba(148, 163, 184, 0.16);
    border-radius: var(--radius-pill);
    overflow: hidden;
    margin-top: 1.25rem;
}

.score-fill {
    height: 100%;
    border-radius: var(--radius-pill);
    transition: width 0.35s ease, background 0.35s ease;
}

.insights-panel,
.strength-analysis,
.weakness-analysis {
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-md);
    padding: 1.35rem 1.5rem;
    margin-bottom: 1.25rem;
}

.insights-panel {
    border-left: 4px solid var(--accent-blue);
}

.insights-panel h3,
.strength-analysis h3,
.weakness-analysis h3 {
    font-size: 0.95rem;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    margin-bottom: 0.85rem;
    color: var(--accent-blue-light);
}

.strength-analysis h3 { color: #34d399; }
.weakness-analysis h3 { color: #f87171; }

.analysis-text p {
    color: var(--text-secondary);
    line-height: 1.75;
    font-size: 0.96rem;
}

.diag-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.25rem;
}

.diag-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

.diag-list li {
    padding: 0.6rem 0.85rem;
    background: rgba(255, 255, 255, 0.03);
    border-radius: var(--radius-sm);
    font-size: 0.86rem;
    color: var(--text-secondary);
    border-left: 3px solid var(--accent-emerald);
}

.diag-list.weaknesses li {
    border-left-color: var(--accent-crimson);
}

@media (max-width: 960px) {
    .simulator-body {
        grid-template-columns: 1fr;
    }

    .result-top {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .sim-radar-box {
        max-width: 240px;
        margin: 0 auto;
    }

    .diag-grid {
        grid-template-columns: 1fr;
    }
}
</style>
