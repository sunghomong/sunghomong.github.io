---
# the default layout is 'page'
layout: blank
icon: fas fa-info-circle
order: 4
---

<style>
    @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');
    
    body {
        font-family: 'Pretendard', sans-serif;
        font-weight: 300;
        word-wrap: break-word;
        word-break: keep-all;
        line-height: 1.8;
        background: #ffffff;
        margin: 0;
        padding: 0;
        color: #2c3e50;
    }
    
    p, li, span, div {
        color: #2c3e50;
    }
    
    .container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 20px;
    }
    
    h1 {
        color: #3c78d8;
        margin-bottom: 20px;
    }
    
    h2 {
        color: #3c78d8;
        margin-top: 40px;
        margin-bottom: 20px;
    }
    
    h4 {
        color: #555;
        font-weight: 500;
    }
    
    i {
        color: #666;
    }
    
    a {
        color: #3c78d8;
        text-decoration: none;
    }
    
    a:hover {
        color: #2c5aa0;
        text-decoration: underline;
    }
    
    small {
        color: #777;
    }
    
    .badge {
        display: inline-block;
        padding: 0.25em 0.6em;
        font-size: 75%;
        font-weight: 700;
        line-height: 1;
        text-align: center;
        white-space: nowrap;
        vertical-align: baseline;
        border-radius: 0.25rem;
    }
    
    .badge-primary {
        color: #fff;
        background-color: #007bff;
    }
    
    .badge-secondary {
        color: #fff;
        background-color: #6c757d;
    }
    
    .badge-info {
        color: #fff;
        background-color: #17a2b8;
    }

    .exp-item {
        margin-bottom: 1.75em;
    }

    .exp-item > div + div {
        margin-top: 0.9em;
    }

    .exp-item .exp-title {
        display: block;
        font-weight: 600;
        margin-bottom: 2px;
    }

    .exp-item > div {
        display: flex;
        align-items: flex-start;
    }

    .exp-label {
        flex: 0 0 5.6em;
        margin-right: 8px;
        font-style: italic;
        font-weight: 500;
        color: rgba(44, 62, 80, 0.45);
    }

    .exp-body {
        flex: 1;
        min-width: 0;
    }

    .exp-how {
        flex: 1;
        min-width: 0;
        margin: 0;
        padding-left: 1.15em;
    }

    .exp-points {
        margin: 0.45em 0 0;
        padding-left: 0;
        list-style: none;
    }

    .exp-points li + li {
        margin-top: 0.35em;
    }

    .exp-key {
        margin-right: 0.35em;
        font-style: italic;
        font-weight: 500;
        color: rgba(44, 62, 80, 0.45);
    }
    
    .alert {
        position: relative;
        padding: 0.75rem 1.25rem;
        margin-bottom: 1rem;
        border: 1px solid transparent;
        border-radius: 0.25rem;
    }
    
    .alert-secondary {
        color: #2c3e50;
        background-color: #e2e3e5;
        border-color: #d6d8db;
    }
    
    hr {
        margin-top: 1rem;
        margin-bottom: 1rem;
        border: 0;
        border-top: 1px solid rgba(0,0,0,.1);
    }
    
    ul {
        padding-left: 20px;
    }
    
    .text-right {
        text-align: right;
    }
    
    .text-center {
        text-align: center;
    }
    
    .text-md-right {
        text-align: right;
    }
    
    .text-md-left {
        text-align: left;
    }
    
    @media (max-width: 768px) {
        .text-md-right {
            text-align: center;
        }
        .text-md-left {
            text-align: center;
        }
    }

    .mt-5 {
        margin-top: 1rem !important;
    }
    .key-word {
        font-weight: bold;
    }

    .resume {
        font-family: Pretendard, sans-serif;
        font-weight: 300;
        word-wrap: break-word;
        line-height: 1.8;
    }

    .lang-panel[lang="ko"] {
        word-break: keep-all;
    }

    .lang-panel[lang="en"] {
        word-break: normal;
    }

    .lang-switch {
        display: flex;
        justify-content: flex-end;
        gap: 8px;
        margin-top: 12px;
    }

    .lang-tab {
        border: 1px solid #3c78d8;
        background: #fff;
        color: #3c78d8;
        border-radius: 999px;
        padding: 0.2rem 0.9rem;
        font-family: Pretendard, sans-serif;
        font-size: 13px;
        font-weight: 600;
        letter-spacing: 0.04em;
        cursor: pointer;
    }

    .lang-tab.is-active,
    html[data-about-lang="ko"] .lang-tab[data-lang="ko"],
    html[data-about-lang="en"] .lang-tab[data-lang="en"] {
        background: #3c78d8;
        color: #fff;
    }

    html[data-about-lang="en"] .lang-tab[data-lang="ko"],
    html[data-about-lang="ko"] .lang-tab[data-lang="en"] {
        background: #fff;
        color: #3c78d8;
    }

    html[data-about-lang="ko"] .lang-panel[data-lang="en"],
    html[data-about-lang="en"] .lang-panel[data-lang="ko"],
    html:not([data-about-lang]) .lang-panel[data-lang="en"] {
        display: none;
    }

</style>

<script>
    (function () {
        var lang = (location.hash || "").toLowerCase();
        if (lang !== "#en" && lang !== "#ko") {
            try {
                lang = localStorage.getItem("about-lang") === "en" ? "#en" : "#ko";
            } catch (e) {
                lang = "#ko";
            }
        }
        document.documentElement.setAttribute("data-about-lang", lang === "#en" ? "en" : "ko");
        document.documentElement.lang = lang === "#en" ? "en" : "ko-KR";
    })();
</script>

<div id="__next">
    <div class="container resume">
        <div class="lang-switch" role="tablist" aria-label="Language">
            <button type="button" class="lang-tab is-active" data-lang="ko" role="tab" aria-selected="true">KO</button>
            <button type="button" class="lang-tab" data-lang="en" role="tab" aria-selected="false">EN</button>
        </div>
        <div class="lang-panel" data-lang="ko" lang="ko">
        <!-- 프로필 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <div class="pb-3 text-md-right text-center">
                        <img style="max-height:320px" class="img-fluid rounded" src="/assets/img/logo_images/profile.jpg" alt="Profile">
                    </div>
                </div>
                <div class="col-sm-12 col-md-9">
                    <div class="row">
                        <div class="text-center text-md-left col">
                            <h1 style="color:#3c78d8">조성호 <small>(Cho Sung Ho)</small></h1>
                        </div>
                    </div>
                    <div class="row">
                        <div class="pt-3 col">
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-envelope"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="mailto:kidcojsh@gmail.com" target="_blank" rel="noreferrer noopener">kidcojsh@gmail.com</a>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-phone"></i>
                                </div>
                                <div class="col-auto">
                                    <span style="color:black;">Please contact me by email</span>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-pen"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="https://sunghomong.github.io/" target="_blank" rel="noreferrer noopener">https://sunghomong.github.io/</a>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fab fa-github"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="https://github.com/sunghomong" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong</a>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div class="mt-3 alert alert-secondary fade show" role="alert">
                                <i class="far fa-bell mr-2"></i> 이메일로 연락 부탁드립니다.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- INTRODUCE 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <h2 style="color:#3c78d8">INTRODUCE</h2>
                </div>
                <div class="col-sm-12 col-md-9">
                    <p>
                        "적극적인 소통으로 비즈니스 요구사항을 조율하고, 그 성과를 숫자로 증명하는 백엔드 중심 풀스택 개발자 조성호입니다."
                    </p>                    
                    <p>
                        현재 Healthcare Product 웹/앱 서비스의 개발 및 운영을 담당하고 있습니다. 결제 시스템 구축, SSO 통합, 레거시 시스템 마이그레이션 등 다양한 프로젝트를 수행하며 서비스 아키텍처 설계부터 운영, 장애 대응 및 개선까지 경험했습니다.
                    </p>
                    <p>
                        특히 AI 기술에 관심을 가지고 있으며, 새로운 기술과 오픈소스를 탐색하고 실무에 적용할 수 있는 방안을 연구하는 것을 즐깁니다. 빠르게 변화하는 IT 환경 속에서 지속적으로 새로운 기술을 학습하고 검증하며 성장하는 개발자가 되고자 노력하고 있습니다.
                    </p>
                </div>
            </div>
        </div>
        <!-- AI-DRIVEN DEVELOPMENT 섹션 -->
        <div class="mt-5" style="margin-top: 3rem !important;">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <h2 style="color:#3c78d8">AI-DRIVEN DEVELOPMENT</h2>
                </div>
                <div class="col-sm-12 col-md-9">
                    <p>
                        "AI를 단순한 코드 생성 도구가 아닌 기술적 문제 해결을 위한 협업 파트너로 활용하며,
                        설계부터 구현 및 검증까지 개발 전 과정의 생산성과 완성도를 높입니다."
                    </p>
                    <ul class="pt-2">
                        <li class="exp-item">
                            <div class="exp-title">AI 기반 코드 분석 및 개발 생산성 향상</div>
                            <div>
                                <span class="exp-body">
                                    Cursor, ChatGPT, Gemini 등을 활용하여 레거시 코드 분석,
                                    복잡한 비즈니스 로직 파악, API 연동 구조 설계 및 반복적인
                                    코드 작성 등 개발 전반의 생산성을 향상합니다.
                                    특히 기존 Spring MVC/JSP 기반 시스템을 Spring Boot,
                                    Vue, TypeScript 기반으로 전환하는 과정에서 코드 구조 분석과
                                    구현 방향 검토에 적극 활용했습니다.
                                </span>
                            </div>
                        </li>
                        <li class="exp-item">
                            <div class="exp-title">아키텍처 및 비즈니스 로직 검증</div>
                            <div>
                                <span class="exp-body">
                                    AI가 제안한 코드를 그대로 수용하지 않고, 실제 서비스 요구사항과
                                    데이터 흐름을 기준으로 로직의 정합성을 검증합니다.
                                    결제 상태 동기화, Redis 세션 관리, OAuth2 기반 인증·인가 등
                                    복잡한 도메인 로직에 대해 다양한 구현 방식과 예외 처리 시나리오를
                                    비교 및 검토하고, 보안성 및 유지보수성을 고려하여 직접 개선합니다.
                                </span>
                            </div>
                        </li>
                        <li class="exp-item">
                            <div class="exp-title">반복적인 피드백을 통한 기술적 의사결정 고도화</div>
                            <div>
                                <span class="exp-body">
                                    단순한 코드 생성을 넘어 문제 상황과 기술적 제약 조건을 구체적으로
                                    정의하고, AI와 반복적인 질의 및 피드백을 통해 최적의 구현 대안을
                                    도출합니다. 제안된 결과물은 직접 테스트하고 검증하며,
                                    최종적인 기술적 판단과 구현 책임은 개발자가 주도하는
                                    AI 협업 개발 방식을 지향합니다.
                                </span>
                            </div>
                        </li>
                    </ul>
                    <p class="text-right"><small>Latest Updated</small> <span class="badge badge-secondary">2026. 12. 29</span></p>
                </div>
            </div>
        </div>
        <!-- SKILL 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2><span style="color:#3c78d8">SKILL</span></h2>
                        </div>
                    </div>
                    <div>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Languages</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Java</li>
                                            <li>JavaScript</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>TypeScript</li>
                                            <li>HTML/CSS</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Frameworks & Libraries</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Spring Boot</li>
                                            <li>JPA</li>
                                            <li>Node.js</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Thymeleaf</li>
                                            <li>Vue</li>
                                            <li>REST API</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>JSP</li>
                                            <li>WebSocket</li>
                                            <li>React</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Infrastructure & Databases</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>MySQL</li>
                                            <li>Oracle</li>
                                            <li>PostgreSQL</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Docker</li>
                                            <li>Redis</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>SFTP</li>
                                            <li>MongoDB</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Security</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>OAuth2</li>
                                            <li>Spring Security</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Keycloak</li>
                                            <li>Okta</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Microsoft Azure AD</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">AI Tools</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Cursor</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Claude</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Gemini</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Collaboration</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Notion</li>
                                            <li>Slack</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Git</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Redmine</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- EXPERIENCE 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">WORK EXPERIENCE   <span style="font-size:50%"><span class="badge badge-secondary">총 2년 10개월</span></span></h2>
                        </div>
                    </div>
                    <div>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">2024. 03 ~</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <h4 style="display:inline-flex;align-items:center">옴니 D&C - 옴니케어 (omnicare) <span style="font-size:65%;display:inline-flex;align-items:center"><span class="ml-1 badge badge-info" style="margin-left: 3px;">2년 10개월</span></span></h4>
                            </div>
                        </div>
                        <div class="mt-2 row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <span style="color:gray">2024. 03 ~ 현재</span>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <i style="color:gray">Healthcare Product / 건강 검진 플랫폼 풀스택 개발자</i>
                                <ul class="pt-2">
                                    <li class="exp-item">
                                        <div class="exp-title">결제 도메인 파이프라인 개편 및 자동화 (연 15억 원 규모 결제 정상화)</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">기존 결제 프로세스의 높은 실패율 및 수동 입금 확인 병목을 해결하기 위해 Redis 기반의 TTL 입금 만료 처리 및 결제 자동화 파이프라인 구축</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">결제 처리 안정성을 제고하여 연간 약 15억 원 규모의 결제 데이터 정상화 및 결제 모듈 전환을 통한 가입 버튼 클릭률 기존 대비 5% 증가</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">외부 API 비용 최적화 및 데이터 모델링 (연 2억 원+ 인프라 비용 방어)</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">호출당 10~20원의 비용이 발생하는 외부 연계 API 구조 분석 후, ERD 재설계를 통해 50분 TTL DB 캐싱 기반 토큰 갱신 프로세스 구축 및 사용자 요청 기반(On-demand) 조회로 전환</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">150만+ 회원 대상 불필요한 API 호출을 원천 차단하여 연간 약 2억원 상당의 외부 연계 운영 비용 절감</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">글로벌/중견/대기업 대상 SSO 통합 인증 체계 구축</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">다양해진 B2B 이해관계자의 보안 및 로그인 편의성 요구사항에 맞춰 Keycloak 및 Microsoft Azure AD 기반 통합 SSO 로그인 환경 주도적 설계</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">엔터프라이즈 고객사 대상 보안 신뢰성 확보 및 멀티 도메인 인증 절차 단축</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">건강검진 차세대 플랫폼 리뉴얼 및 신규 API 파이프라인 구축</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">노후화된 레거시 백엔드 로직 및 사용자 UI/UX 전면 개편</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">개발 6개월, 안정화까지 총 9개월에 걸쳐 Vue 기반 웹/앱 UI 및 Spring Boot/JPA 기반 API 백엔드 전체 구조를 구축하여 사용성 정상화</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">신사업 연계 신규 서비스 4개 런칭 및 API 파이프라인 구축</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">사내 신사업 확장 및 비즈니스 요구사항에 맞춰 MSA/모듈러 구조를 고려한 확장성 있는 데이터 모델링 및 신규 API 파이프라인 설계·구축</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">비즈니스 성장에 발맞추어 단기간 내에 신규 서비스 4개를 성공적으로 런칭하며 서비스 확장성 증명</span></div>
                                    </li>
                                    <li>
                                        <strong>Skill Keywords</strong>
                                        <div>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">MongoDB</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Keycloak</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Microsoft Azure AD</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                        </div>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- PROJECT 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">PROJECT</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 02 ~ 현재</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>SSO (Single-Sign-On) 연동</h4>
                                        <i style="color:gray">통합 SSO 구축 및 외부 인증 연동</i>
                                        <div class="exp-item pt-2">
                                            <div class="exp-how-row">
                                                <em class="exp-label">WHY</em>
                                                <ul class="exp-how">
                                                    <li>다수의 B2B 고객사 및 해외 협력사로부터 글로벌 보안 표준을 충족하는 통합 인증(SSO) 연동 요구사항 접수</li>
                                                    <li>서로 다른 3rd Party 도메인 환경 간의 파편화된 인증 세션을 매끄럽게 연결해야 하는 기술적 과제 직면</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>Keycloak / Microsoft Azure AD 기반 통합 SSO 아키텍처 설계</li>
                                                    <li>SK 계열사 및 쿠O okta SSO 기반 통합 SSO 아키텍처 설계</li>
                                                    <li>해외 협력사 및 고객사 기술팀과의 주도적인 커뮤니케이션을 통해 복잡한 권한 매핑 및 인증 예외 처리 시나리오 수립</li>
                                                    <li>CORS 및 보안 정책을 고려하여 제3자(3rd Party) 도메인 간의 크로스 도메인(Cross-Domain) SSO 환경 구축</li>
                                                    <li>state 및 nonce 검증 로직을 도입하여 CSRF 공격 방어 및 인증 세션 보안 강화</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>약 154만 명을 신규 통합 SSO 환경으로 성공적으로 전환 완료</li>
                                                    <li>엔터프라이즈 고객사 및 다양한 3rd Party 도메인 대상 멀티 도메인 인증 절차 간소화 및 state·nonce 검증으로 인증 보안 강화</li>
                                                    <li>Okta 연동으로 B2B 고객사에 관리 권한 위임 체계를 구축하여 사내 수동 운영 공수를 없애고 운영 비용 대폭 절감</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Microsoft Azure AD</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Keycloak</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Okta</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">PKCE</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">OAuth 2.0</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">SAML</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">OIDC</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div><hr>
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 10 ~ 2026. 06</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>결제 도메인 아키텍처 고도화 및 자체 결제 시스템 구축</h4>
                                        <i style="color:gray">결제 서비스 전담으로서 개선 및 고도화 작업</i>
                                        <div class="exp-item pt-2">
                                            <div class="exp-how-row">
                                                <em class="exp-label">WHY</em>
                                                <div class="exp-body">
                                                    결제 전반의 구조적 한계 및 비효율성을 극복하기 위해 다음 핵심 문제들 직면
                                                    <ul class="exp-points">
                                                        <li><span class="exp-key">(안정성)</span>파편화된 BFF 구조 및 모바일 환경에서의 세션 데이터 유실로 인한 결제 불안정성</li>
                                                        <li><span class="exp-key">(정합성)</span>PG사 결제망과 내부 시스템 간의 결제 상태 불일치로 인한 데이터 누락 및 수동 동기화 이슈</li>
                                                        <li><span class="exp-key">(사용성)</span>외부 결제 링크 방식의 낮은 편의성으로 인한 결제 이탈률 증가</li>
                                                        <li><span class="exp-key">(운영성)</span>수동 환불 및 결제 확인 병목으로 인한 심각한 운영 생산성 저하</li>
                                                    </ul>
                                                </div>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>결제 시스템 2.0 아키텍처 설계 및 고도화 주도 및 Redis 기반 세션 관리 도입</li>
                                                    <li>PG사 결제 통보 연동 및 내부 DB 간의 결제 상태 자동 동기화 파이프라인 구축으로 데이터 정합성 확보</li>
                                                    <li>PG 결제 통보 수신 엔드포인트를 신규 구축하고, 결제 상태값을 먼저 검증해 중복 처리 방지(멱등성)</li>
                                                    <li>결제 관리 관리자 페이지 및 자동 환불 프로세스 구축</li>
                                                    <li>BFF API 통합 및 마이그레이션을 통한 결제 서비스 구조 전면 개편</li>
                                                    <li>Vue/TypeScript 기반 자체 결제 페이지 전면 구축 및 카카오 알림톡 및 그룹웨어 메일 연동</li>
                                                    <li>Redis TTL 기반 가상계좌 입금 만료 및 예약 취소 자동화 프로세스 설계</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>결제 상태 누락 방지 및 연간 15억 원 규모 결제 데이터 자동 동기화 및 정상화 달성</li>
                                                    <li>가입 버튼 클릭률 기존 대비 5% 증가 및 반복적인 수동 운영 업무 공수를 80% 이상 절감</li>
                                                    <li>2,102건의 비정상 결제 건 자동 처리 및 결제 안정성 극대화</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>                         
                            <div><hr> 
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 09 ~ 2026.05</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>리뉴얼 및 차세대 시스템 구축</h4>
                                        <i style="color:gray">건강검진 플랫폼 리뉴얼 프로젝트</i>
                                        <div class="exp-item pt-2">
                                            <div><em class="exp-label">WHY</em><span class="exp-body">기존 레거시 시스템(JSTL/Spring)의 높은 결합도와 파편화된 구조로 인해 기능 확장 및 유지보수 생산성이 저하되는 한계 직면</span></div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>프론트엔드와 백엔드를 완전 분리하고, 레거시 시스템을 Vue, TypeScript, Spring Boot, JPA 기반 차세대 아키텍처로 전면 마이그레이션</li>
                                                    <li>Spring Security 커스터마이징을 통한 JWT 기반 인증 및 인가 체계 구축</li>
                                                    <li>개발 5명, 퍼블리셔 1명 중 회원·결제 도메인 마이그레이션을 전담하고, 테스트 코드와 시나리오로 검증 및 ISMS 보안 요구사항 반영</li>
                                                    <li>CI/CD 도입 전 서버에서 JAR를 빌드해 직접 배포</li>
                                                </ul>
                                            </div>
                                            <div><em class="exp-label">OUTPUT</em><span class="exp-body"><a href="https://www.docdocdoc.co.kr/news/articleView.html?idxno=3032565" target="_blank" rel="noreferrer noopener">차세대 서비스의 성공적인 런칭</a>을 견인하고, 프론트엔드·백엔드 분리로 기능 확장 및 유지보수 기반 마련</span></div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Security</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MongoDB</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Linux</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>                                                       
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 04 ~ 2026. 06</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>신사업 연계 신규 서비스 런칭 및 API 파이프라인 구축</h4>
                                        <i style="color:gray">비즈니스 확장에 따른 다수 신규 서비스 설계 및 런칭</i>
                                        <div class="exp-item pt-2">
                                            <div><em class="exp-label">WHY</em><span class="exp-body">사내 신사업 확장 및 비즈니스 요구사항에 따라, 단기간 내에 새로운 도메인의 서비스들을 연달아 추가하고 외부 인프라와 안정적으로 연동해야 하는 과제 직면</span></div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li><span class="exp-key">[공통 아키텍처]</span>MSA 및 모듈러 구조를 고려하여 확장성 있는 데이터 모델링(ERD) 수행 및 신규 API 파이프라인 설계 및 구축</li>
                                                    <li><span class="exp-key">[마음검진 서비스]</span>외부 전문 심리 평가 기관 연계 REST API 기반 부가 서비스 설계 및 다양한 문항을 지원하는 동적 설문 시스템 구축 (SFTP 결과지 연동 및 신규 검사 항목 유연 대응)</li>                                                    
                                                    <li><span class="exp-key">[설문평가 서비스]</span>사내 자체 기준의 검진 항목을 B2C 고객에게 제공하기 위해, 내부 요구사항에 맞춰 문항이 유연하게 렌더링되는 자체 동적 설문 시스템 구축</li>
                                                    <li><span class="exp-key">[국가건강검진 조회]</span>CODEF API 기반 10년치 검진 기록 조회 서비스 및 TXID 기반 2단계 인증 처리 구조 구축 (토큰 재사용 캐싱 도입으로 API 호출 비용 절감 및 Chart.js를 활용하여 데이터 시각화)</li>
                                                    <li><span class="exp-key">[건강검진 리포트]</span>외부 AI 추천 시스템에 내부 건강 데이터를 제공하는 REST API를 개발하여, 맞춤형 헬스케어 리포트 제공 기반 마련</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>단기간 내 다수의 신규 서비스를 성공적으로 런칭하며, 서비스 확장성 증명 및 데이터 기반(AI 연동) 비즈니스 기술 대응력 입증</li>
                                                    <li>마음검진 및 설문평가 서비스에 이용 인원수 기반의 과금(청구) 모델을 연동하여, B2B 고객사 대상의 실질적인 신규 영업 이익(매출) 창출에 기여</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">SFTP</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Chart.js</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>        
        <!-- SIDE PROJECT 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">SIDE PROJECT</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2026. 11 ~ 현재</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Tetheri (테더리)</h4>
                                        <i style="color:gray">매장과 손님을 연결하는 B2B SaaS형 테이블 커뮤니케이션 플랫폼</i>
                                        <ul class="pt-2">
                                            <li>개인 사이드 프로젝트로 기획부터 백엔드·프론트엔드·DB 설계까지 단독 구축</li>
                                            <li>QR·매장 인증 코드 입장과 닉네임 세션, JWT Bearer 인증으로 손님과 매장 연결 흐름 구현</li>
                                            <li>WebSocket 기반 실시간 채팅을 구현하고, 채팅방 단위로 라이어 게임 등 미니게임을 제공</li>
                                            <li>채팅방 참여/퇴장, 메시지 페이징, 읽음 처리 등 테이블 단위 커뮤니케이션 흐름 구현</li>
                                            <li>매장별 피드(게시물·좋아요·댓글)와 메뉴판을 제공하고, 매장 단위 커스터마이징을 고려한 구조로 확장</li>
                                            <li>Flyway 기반 스키마 버전 관리와 PostgreSQL/Docker 로컬 환경으로 마이그레이션·API 테스트 체계화</li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Java</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">MyBatis</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">PostgreSQL</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Flyway</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JWT</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">WebSocket</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">React</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Docker</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Cursor</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Claude</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div class="mt-5">
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 10 ~ 2023.11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Social Meeting Service (요즘 뭐해?)</h4>
                                        <i style="color:gray">취미 기반 소셜 모임 서비스 플랫폼 프로젝트</i>
                                        <ul class="pt-2">
                                            <li>팀장으로서 기획, 구축, 개발까지 주도하여 교육 과정 내 최우수 프로젝트(1위) 수상</li>
                                            <li>HTTP Polling 방식의 한계를 개선하고자 WebSocket을 도입하여 실시간 양방향 통신 구현</li>
                                            <li>WebSocket 적용으로 동시 접속 50명 지원, 메시지 지연시간 100ms 이하 달성</li>
                                            <li>게시글, 댓글, 공지사항, 채팅, 관리자 기능 등 주요 기능 구현 및 ERD 설계</li>
                                            <li><strong>Open Source : </strong><a href="https://github.com/sunghomong/social_meeting_site" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/social_meeting_site</a></li>                                            
                                            <li><strong>회고록 : </strong><a href="https://sunghomong.github.io/posts/Project_Meeting_project" target="_blank" rel="noreferrer noopener">https://sunghomong.github.io/posts/Project_Meeting_project</a></li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Java</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Thymeleaf</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">WebSocket</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>        
        <!-- OPEN SOURCE 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">OPEN SOURCE</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">NICE PAY 연동 모듈</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>NICE PAY 결제 시스템 연동을 위한 Java/Spring Boot 기반 오픈소스 모듈 개발</li>
                                            <li>Java & Spring Boot</li>
                                            <li><a href="https://github.com/sunghomong/NICEPAY_JAVA" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/NICEPAY_JAVA</a></li>
                                        </ul>
                                    </div>
                                </div>
                            </div>                            
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">SSO 연동 모듈</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>Microsoft Azure AD 및 Keycloak 기반 SSO 연동을 위한 Java/Spring Boot 오픈소스 모듈 개발</li>
                                            <li>Microsoft Azure AD & Keycloak</li>
                                            <li>Java & Spring Boot</li>
                                            <li><a href="https://github.com/sunghomong/SSO_PROJECT" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/SSO_PROJECT</a></li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">Jekyll Blog</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>Jekyll 테마(Chirpy)를 fork하여 커스터마이징한 개인 블로그 구축 및 운영</li>
                                            <li>Rollup과 Babel을 활용한 JavaScript 번들링 및 트랜스파일링 구성</li>
                                            <li>GitHub Actions를 활용한 자동 빌드 및 배포 파이프라인 구성</li>
                                            <li><a href="https://github.com/sunghomong/sunghomong.github.io" target="_blank" rel="noreferrer noopener">Repository</a> / <a href="https://github.com/cotes2020/jekyll-theme-chirpy" target="_blank" rel="noreferrer noopener">Original Theme</a></li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Jekyll</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Ruby</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">SCSS</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Bootstrap</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Rollup</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Babel</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">GitHub Actions</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Markdown</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Liquid</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- EDUCATION 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">EDUCATION</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 04 ~ 2025. 05</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>도커-쿠버네티스-스터디</h4>
                                        <i style="color:gray">스터디 모임활동</i>
                                        <ul class="pt-2">
                                            <li>GitOps, ArgoCD 등을 활용한 지속적 배포(CD) 및 자동화 환경 구성 실습</li>
                                            <li>인프라 자동화 및 운영환경에 대한 이해도를 높이고 클라우드 네이티브 및 MSA 환경에 대한 실전 감각 향상을 목표로 스터디 참여</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 03 ~ 2025. 08</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Growth Log - 3기</h4>
                                        <i style="color:gray">대학교 커뮤니티 참여</i>
                                        <ul class="pt-2">
                                            <li>대학생 개발 커뮤니티에 참여하여 지식 공유 및 팀 단위 프로젝트 수행을 목적으로 활동</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 03 ~ 현재</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>방송통신대학교</h4>
                                        <i style="color:gray">컴퓨터과학과 재학 중</i>
                                        <ul class="pt-2">
                                            <li>컴퓨터 구조, 자료구조, 운영체제 등 컴퓨터 공학의 기초 이론을 학습</li>
                                            <li>직무 관련 실무 경험과 이론 지식을 병행하여 이론 기반의 문제 해결 능력을 향상</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 03 ~ 2024. 10</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Docker & Kubernetes : 실전 가이드</h4>
                                        <i style="color:gray">Udemy 강의 수료</i>
                                        <ul class="pt-2">
                                            <li>Docker 컨테이너 활용 및 Kubernetes 오케스트레이션을 실습 위주로 학습</li>
                                            <li>CI/CD 구성 감각을 익히고 개발-배포 파이프라인 자동화의 기본 구조 이해에 목적을 두고 초급부터 전문가 수준까지의 영상 기반 강의를 수료</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 12</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>정보처리 산업기사</h4>
                                        <i style="color:gray">자격증 취득</i>
                                        <ul class="pt-2">
                                            <li>소프트웨어 개발 직무에 필요한 기초 이론과 실무 능력 검증을 목적으로 취득</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 05 ~ 2023. 11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>자바(JAVA)기반 풀스택 개발 과정</h4>
                                        <i style="color:gray">프론트엔드, 백엔드 개발 과정</i>
                                        <ul class="pt-2">
                                            <li>총 6개월 과정으로 객체지향 프로그래밍(OOP) 개념부터 Java 웹 개발 실무 전반을 학습</li>
                                            <li>프론트엔드와 백엔드를 연계한 웹 시스템 구현 프로젝트 경험 및 프로젝트 1등 수상</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- ETC 섹션 -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">ETC</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2020. 04 ~ 2023. 03</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>건설업 종사</h4>
                                        <i style="color:gray">도면 작업, 현장 관리</i>
                                    </div>
                                </div>
                            </div>                            
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2022. 11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>방수기능사</h4>
                                        <i style="color:gray">한국산업인력공단 자격증 취득</i>
                                    </div>
                                </div>
                            </div>                            
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2020. 07</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>건축도장기능사</h4>
                                        <i style="color:gray">한국산업인력공단 자격증 취득</i>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2018. 08 ~ 2020. 03</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>해병대 병장 만기 전역</h4>
                                        <i style="color:gray">군대 만기 전역</i>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        </div>
        <div class="lang-panel" data-lang="en" lang="en" hidden>
        <!-- Profile -->
        <div class="mt-5">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <div class="pb-3 text-md-right text-center">
                        <img style="max-height:320px" class="img-fluid rounded" src="/assets/img/logo_images/profile.jpg" alt="Profile">
                    </div>
                </div>
                <div class="col-sm-12 col-md-9">
                    <div class="row">
                        <div class="text-center text-md-left col">
                            <h1 style="color:#3c78d8">Cho Sung Ho <small>(조성호)</small></h1>
                        </div>
                    </div>
                    <div class="row">
                        <div class="pt-3 col">
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-envelope"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="mailto:kidcojsh@gmail.com" target="_blank" rel="noreferrer noopener">kidcojsh@gmail.com</a>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-phone"></i>
                                </div>
                                <div class="col-auto">
                                    <span style="color:black;">Please contact me by email</span>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fas fa-pen"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="https://sunghomong.github.io/" target="_blank" rel="noreferrer noopener">https://sunghomong.github.io/</a>
                                </div>
                            </div>
                            <div class="pb-2 row">
                                <div class="text-right col-1">
                                    <i class="fab fa-github"></i>
                                </div>
                                <div class="col-auto">
                                    <a href="https://github.com/sunghomong" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong</a>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div class="mt-3 alert alert-secondary fade show" role="alert">
                                <i class="far fa-bell mr-2"></i> Please reach me by email.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- INTRODUCE -->
        <div class="mt-5">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <h2 style="color:#3c78d8">INTRODUCE</h2>
                </div>
                <div class="col-sm-12 col-md-9">
                    <p>
                        "I am Cho Sung Ho, a backend-focused full-stack developer who aligns business requirements through direct communication and proves the result in numbers."
                    </p>
                    <p>
                        I develop and operate web and app services for a healthcare product. Across payment systems, SSO integration, and legacy migration, I have covered architecture, operations, incident response, and improvement.
                    </p>
                    <p>
                        I am especially interested in AI. I enjoy looking through new technology and open source and finding what can be used in production. I keep learning and checking new tools so I can grow with a fast-moving industry.
                    </p>
                </div>
            </div>
        </div>
        <!-- AI-DRIVEN DEVELOPMENT -->
        <div class="mt-5" style="margin-top: 3rem !important;">
            <div class="row">
                <div class="col-sm-12 col-md-3">
                    <h2 style="color:#3c78d8">AI-DRIVEN DEVELOPMENT</h2>
                </div>
                <div class="col-sm-12 col-md-9">
                    <p>
                        "I use AI as a partner for technical problem solving, beyond code generation, and raise both productivity and quality from design through implementation and verification."
                    </p>
                    <ul class="pt-2">
                        <li class="exp-item">
                            <div class="exp-title">AI-assisted code analysis and higher output</div>
                            <div>
                                <span class="exp-body">
                                    I use Cursor, ChatGPT, and Gemini to analyze legacy code,
                                    understand complex business logic, design API integration,
                                    and speed up repetitive coding.
                                    I relied on them while moving a Spring MVC/JSP system to
                                    Spring Boot, Vue, and TypeScript, for structure analysis and
                                    implementation review.
                                </span>
                            </div>
                        </li>
                        <li class="exp-item">
                            <div class="exp-title">Checking architecture and business logic</div>
                            <div>
                                <span class="exp-body">
                                    I check AI-suggested code against the real requirements and
                                    data flow before adopting it.
                                    For payment-status sync, Redis session handling, and OAuth2
                                    authentication and authorization, I compare approaches and
                                    exception cases, then revise the result myself for security
                                    and maintainability.
                                </span>
                            </div>
                        </li>
                        <li class="exp-item">
                            <div class="exp-title">Sharper technical decisions through feedback</div>
                            <div>
                                <span class="exp-body">
                                    I define the problem and the constraints, then iterate with
                                    AI until a workable approach appears. I test the result myself.
                                    The developer owns the final technical judgment and the
                                    implementation.
                                </span>
                            </div>
                        </li>
                    </ul>
                    <p class="text-right"><small>Latest Updated</small> <span class="badge badge-secondary">2026. 12. 29</span></p>
                </div>
            </div>
        </div>
        <!-- SKILL -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2><span style="color:#3c78d8">SKILL</span></h2>
                        </div>
                    </div>
                    <div>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Languages</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Java</li>
                                            <li>JavaScript</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>TypeScript</li>
                                            <li>HTML/CSS</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Frameworks & Libraries</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Spring Boot</li>
                                            <li>JPA</li>
                                            <li>Node.js</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Thymeleaf</li>
                                            <li>Vue</li>
                                            <li>REST API</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>JSP</li>
                                            <li>WebSocket</li>
                                            <li>React</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Infrastructure & Databases</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>MySQL</li>
                                            <li>Oracle</li>
                                            <li>PostgreSQL</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Docker</li>
                                            <li>Redis</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>SFTP</li>
                                            <li>MongoDB</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Security</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>OAuth2</li>
                                            <li>Spring Security</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Keycloak</li>
                                            <li>Okta</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Microsoft Azure AD</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">AI Tools</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Cursor</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Claude</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Gemini</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div><hr>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">Collaboration</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <div class="mt-2 mt-md-0 row">
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Notion</li>
                                            <li>Slack</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Git</li>
                                        </ul>
                                    </div>
                                    <div class="col-12 col-md-4">
                                        <ul>
                                            <li>Redmine</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- EXPERIENCE -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">WORK EXPERIENCE   <span style="font-size:50%"><span class="badge badge-secondary">2 years 10 months</span></span></h2>
                        </div>
                    </div>
                    <div>
                        <div class="row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <h4 style="color:gray">2024. 03 ~</h4>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <h4 style="display:inline-flex;align-items:center">Omni D&C - Omnicare <span style="font-size:65%;display:inline-flex;align-items:center"><span class="ml-1 badge badge-info" style="margin-left: 3px;">2 years 10 months</span></span></h4>
                            </div>
                        </div>
                        <div class="mt-2 row">
                            <div class="text-md-right col-sm-12 col-md-3">
                                <span style="color:gray">2024. 03 ~ Present</span>
                            </div>
                            <div class="col-sm-12 col-md-9">
                                <i style="color:gray">Healthcare product / full-stack developer, health checkup platform</i>
                                <ul class="pt-2">
                                    <li class="exp-item">
                                        <div class="exp-title">Payment pipeline redesign and automation (about KRW 1.5 billion a year brought back into a healthy state)</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">Built a Redis TTL flow for deposit expiry and an automated payment pipeline, to cut a high failure rate and the bottleneck of checking deposits by hand.</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">Stabilized payment processing, normalized about KRW 1.5 billion of annual payment data, and increased sign-up button click-through by 5% over the previous level after the payment-module change.</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">External API cost control and data modeling (held off KRW 200 million+ a year in infrastructure cost)</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">Analyzed a partner API that cost KRW 10–20 per call, redesigned the ERD, added a 50-minute TTL database cache for token refresh, and switched lookups to on-demand.</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">Stopped unnecessary calls for 1.5 million+ members and cut about KRW 200 million a year in partner API operating cost.</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">SSO for global, mid-size, and enterprise customers</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">Designed a Keycloak and Microsoft Azure AD SSO to meet growing B2B requirements for security and easier sign-in.</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">Earned trust with enterprise customers and shortened multi-domain authentication.</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">Next-generation checkup platform and a new API pipeline</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">Rebuilt aging backend logic and the user interface end to end.</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">Over six months of development and nine months in total including stabilization, shipped a Vue web and app UI and a Spring Boot/JPA API, and restored day-to-day usability.</span></div>
                                    </li>
                                    <li class="exp-item">
                                        <div class="exp-title">Four new services for new business, with API pipelines</div>
                                        <div><em class="exp-label">HOW</em><span class="exp-body">Designed data models and API pipelines that can grow with an MSA and modular structure, following in-house business needs.</span></div>
                                        <div><em class="exp-label">OUTPUT</em><span class="exp-body">Launched four services in a short time and showed the platform can extend with the business.</span></div>
                                    </li>
                                    <li>
                                        <strong>Skill Keywords</strong>
                                        <div>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">MongoDB</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Keycloak</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Microsoft Azure AD</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                            <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                        </div>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- PROJECT -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">PROJECT</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 02 ~ Present</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>SSO (Single Sign-On) integration</h4>
                                        <i style="color:gray">Integrated SSO and external identity providers</i>
                                        <div class="exp-item pt-2">
                                            <div class="exp-how-row">
                                                <em class="exp-label">WHY</em>
                                                <ul class="exp-how">
                                                    <li>B2B customers and overseas partners asked for SSO that meets global security standards</li>
                                                    <li>Fragmented auth sessions across third-party domains had to be connected cleanly</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>Designed an integrated SSO architecture on Keycloak and Microsoft Azure AD</li>
                                                    <li>Designed SSO for SK affiliates and a commerce partner on Okta</li>
                                                    <li>Worked directly with overseas partner and customer engineering teams on role mapping and auth exception cases</li>
                                                    <li>Built cross-domain SSO with CORS and security policy in mind</li>
                                                    <li>Added state and nonce checks to block CSRF and harden the auth session</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>Moved about 1.54 million people onto the new SSO</li>
                                                    <li>Shortened multi-domain sign-in for enterprise customers and third-party domains, and strengthened authentication security with state and nonce checks</li>
                                                    <li>Okta let B2B customers administer their own access, which removed in-house manual work and cut operating cost</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Microsoft Azure AD</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Keycloak</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Okta</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">PKCE</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">OAuth 2.0</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">SAML</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">OIDC</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div><hr>
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 10 ~ 2026. 06</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Payment architecture upgrade and an in-house payment system</h4>
                                        <i style="color:gray">Owned the payment service, from improvement through the upgrade</i>
                                        <div class="exp-item pt-2">
                                            <div class="exp-how-row">
                                                <em class="exp-label">WHY</em>
                                                <div class="exp-body">
                                                    The payment stack had structural limits that showed up as four problems
                                                    <ul class="exp-points">
                                                        <li><span class="exp-key">(Stability)</span>A fragmented BFF and lost session data on mobile made payments unreliable</li>
                                                        <li><span class="exp-key">(Consistency)</span>Payment status drifted between the PG and internal systems, so data went missing and sync stayed manual</li>
                                                        <li><span class="exp-key">(Usability)</span>External payment links were inconvenient, and more users dropped off</li>
                                                        <li><span class="exp-key">(Operations)</span>Manual refunds and payment checks became a serious bottleneck</li>
                                                    </ul>
                                                </div>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>Led the payment system 2.0 design and introduced Redis-based session management</li>
                                                    <li>Connected PG payment notifications and built an automatic status sync with the internal database</li>
                                                    <li>Built a new endpoint for PG payment notifications that checks payment status first to prevent duplicate processing (idempotency)</li>
                                                    <li>Built an admin payment page and an automatic refund process</li>
                                                    <li>Merged BFF APIs and migrated the payment service onto the new structure</li>
                                                    <li>Built an in-house payment page in Vue and TypeScript, and connected Kakao Alimtalk and groupware mail</li>
                                                    <li>Designed Redis TTL automation for virtual-account deposit expiry and reservation cancellation</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>Stopped missing payment status and automatically synced about KRW 1.5 billion a year of payment data</li>
                                                    <li>Increased sign-up button click-through by 5% over the previous level and cut repetitive manual work by more than 80%</li>
                                                    <li>Handled 2,102 abnormal payments automatically and made the payment flow much more stable</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 09 ~ 2026.05</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Renewal and the next-generation system</h4>
                                        <i style="color:gray">Health checkup platform renewal</i>
                                        <div class="exp-item pt-2">
                                            <div><em class="exp-label">WHY</em><span class="exp-body">The legacy JSTL/Spring system was tightly coupled and fragmented, so adding features and maintaining it had become slow</span></div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li>Split the frontend and backend, and migrated the legacy system to Vue, TypeScript, Spring Boot, and JPA</li>
                                                    <li>Customized Spring Security for JWT authentication and authorization</li>
                                                    <li>On a team of five developers and one publisher, owned the member and payment migration, verified it with test code and scenarios, and applied ISMS security requirements</li>
                                                    <li>Before CI/CD was introduced, built the JAR on the server and deployed it by hand</li>
                                                </ul>
                                            </div>
                                            <div><em class="exp-label">OUTPUT</em><span class="exp-body">Helped <a href="https://www.docdocdoc.co.kr/news/articleView.html?idxno=3032565" target="_blank" rel="noreferrer noopener">launch the next-generation service</a>, and split the frontend and backend as a base for new features and maintenance</span></div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Vue</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JPA</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Security</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Redis</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MongoDB</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Linux</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Node.js</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 04 ~ 2026. 06</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>New services for new business, and API pipelines</h4>
                                        <i style="color:gray">Designed and launched several services as the business expanded</i>
                                        <div class="exp-item pt-2">
                                            <div><em class="exp-label">WHY</em><span class="exp-body">New business required several new domains in a short time, each connected stably to outside systems</span></div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">HOW</em>
                                                <ul class="exp-how">
                                                    <li><span class="exp-key">[Shared architecture]</span>Modeled data (ERD) and built API pipelines with MSA and modular growth in mind</li>
                                                    <li><span class="exp-key">[Mind checkup]</span>Designed an add-on service on REST APIs with an external psychology provider, and a dynamic questionnaire that can take many item types (SFTP result files, and room for new tests)</li>
                                                    <li><span class="exp-key">[Survey assessment]</span>Built an in-house dynamic survey so B2C customers receive checkup items under internal rules, with questions rendered to match those rules</li>
                                                    <li><span class="exp-key">[National health checkup lookup]</span>Built a CODEF API lookup for 10 years of records and a TXID two-step auth flow (a token-reuse cache cut API cost, and Chart.js visualizes the data)</li>
                                                    <li><span class="exp-key">[Health checkup report]</span>Built a REST API that provides internal health data to an external AI recommendation system, as the base for a personalized healthcare report</li>
                                                </ul>
                                            </div>
                                            <div class="exp-how-row">
                                                <em class="exp-label">OUTPUT</em>
                                                <ul class="exp-how">
                                                    <li>Launched several new services quickly, and showed the platform can extend and work with AI-backed data</li>
                                                    <li>Tied mind checkup and survey assessment to usage-based billing, which contributed new B2B revenue</li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="pt-2">
                                            <strong>Skill Keywords</strong>
                                            <div>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">REST API</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">MySQL</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">SFTP</span>
                                                <span style="font-weight:400" class="mr-1 badge badge-secondary">Chart.js</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- SIDE PROJECT -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">SIDE PROJECT</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2026. 11 ~ Present</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Tetheri</h4>
                                        <i style="color:gray">A B2B SaaS table-communication platform that connects stores and guests</i>
                                        <ul class="pt-2">
                                            <li>Planned and built the backend, frontend, and database alone as a personal side project</li>
                                            <li>Connected guests and stores through QR or store auth-code entry, nickname sessions, and JWT Bearer authentication</li>
                                            <li>Built real-time chat on WebSocket, and offered mini-games such as Liar Game in each chat room</li>
                                            <li>Implemented table-level communication, including join and leave, message paging, and read receipts</li>
                                            <li>Added a per-store feed (posts, likes, comments) and a menu, with a structure that can be customized per store</li>
                                            <li>Used Flyway for schema versioning and a PostgreSQL/Docker local setup to organize migrations and API tests</li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Java</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">MyBatis</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">PostgreSQL</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Flyway</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JWT</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">WebSocket</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">React</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">TypeScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Docker</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Cursor</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Claude</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div class="mt-5">
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 10 ~ 2023.11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Social Meeting Service (요즘 뭐해?)</h4>
                                        <i style="color:gray">A hobby-based social meetup platform</i>
                                        <ul class="pt-2">
                                            <li>Led planning, build, and development as team lead, and the project placed 1st in the course</li>
                                            <li>Replaced HTTP polling with WebSocket for real-time two-way communication</li>
                                            <li>Supported 50 concurrent users, with message latency under 100ms</li>
                                            <li>Built posts, comments, notices, chat, and admin, and designed the ERD</li>
                                            <li><strong>Open Source : </strong><a href="https://github.com/sunghomong/social_meeting_site" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/social_meeting_site</a></li>
                                            <li><strong>Retrospective : </strong><a href="https://sunghomong.github.io/posts/Project_Meeting_project" target="_blank" rel="noreferrer noopener">https://sunghomong.github.io/posts/Project_Meeting_project</a></li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Java</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Spring Boot</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Thymeleaf</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">WebSocket</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Oracle</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- OPEN SOURCE -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">OPEN SOURCE</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">NICE PAY integration module</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>A Java/Spring Boot module for integrating the NICE PAY payment system</li>
                                            <li>Java & Spring Boot</li>
                                            <li><a href="https://github.com/sunghomong/NICEPAY_JAVA" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/NICEPAY_JAVA</a></li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">SSO integration module</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>A Java/Spring Boot module for SSO with Microsoft Azure AD and Keycloak</li>
                                            <li>Microsoft Azure AD & Keycloak</li>
                                            <li>Java & Spring Boot</li>
                                            <li><a href="https://github.com/sunghomong/SSO_PROJECT" target="_blank" rel="noreferrer noopener">https://github.com/sunghomong/SSO_PROJECT</a></li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">Jekyll Blog</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <ul class="">
                                            <li>A personal blog built by forking and customizing the Chirpy Jekyll theme</li>
                                            <li>JavaScript bundling and transpiling with Rollup and Babel</li>
                                            <li>Automatic build and deploy with GitHub Actions</li>
                                            <li><a href="https://github.com/sunghomong/sunghomong.github.io" target="_blank" rel="noreferrer noopener">Repository</a> / <a href="https://github.com/cotes2020/jekyll-theme-chirpy" target="_blank" rel="noreferrer noopener">Original Theme</a></li>
                                            <li>
                                                <strong>Skill Keywords</strong>
                                                <div>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Jekyll</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Ruby</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">JavaScript</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">SCSS</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Bootstrap</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Rollup</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Babel</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">GitHub Actions</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Markdown</span>
                                                    <span style="font-weight:400" class="mr-1 badge badge-secondary">Liquid</span>
                                                </div>
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- EDUCATION -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">EDUCATION</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 04 ~ 2025. 05</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Docker, Kubernetes study</h4>
                                        <i style="color:gray">Study group</i>
                                        <ul class="pt-2">
                                            <li>Practiced continuous delivery and automation with GitOps and Argo CD</li>
                                            <li>Joined to understand infrastructure automation and operations, and to build a working sense of cloud-native and MSA environments</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 03 ~ 2025. 08</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Growth Log - Cohort 3</h4>
                                        <i style="color:gray">University community</i>
                                        <ul class="pt-2">
                                            <li>Joined a university developer community to share knowledge and work on team projects</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2025. 03 ~ Present</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Korea National Open University</h4>
                                        <i style="color:gray">Department of Computer Science, currently enrolled</i>
                                        <ul class="pt-2">
                                            <li>Studying core computer science: computer architecture, data structures, and operating systems</li>
                                            <li>Pairing on-the-job work with theory to get better at solving problems from first principles</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2024. 03 ~ 2024. 10</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Docker & Kubernetes: Practical Guide</h4>
                                        <i style="color:gray">Udemy course, completed</i>
                                        <ul class="pt-2">
                                            <li>Hands-on Docker containers and Kubernetes orchestration</li>
                                            <li>Completed a beginner-to-advanced video course to learn the shape of CI/CD and how a build-to-deploy pipeline is automated</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 12</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Industrial Engineer Information Processing</h4>
                                        <i style="color:gray">Certificate</i>
                                        <ul class="pt-2">
                                            <li>Earned to confirm core theory and practical skill for software development</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2023. 05 ~ 2023. 11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Java full-stack development course</h4>
                                        <i style="color:gray">Frontend and backend training</i>
                                        <ul class="pt-2">
                                            <li>A six-month course from object-oriented programming through practical Java web development</li>
                                            <li>Built a web system that connects frontend and backend, and the project placed 1st</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- ETC -->
        <div class="mt-5">
            <div class="row">
                <div class="col">
                    <div class="pb-5 row">
                        <div class="col">
                            <h2 style="color:#3c78d8">ETC</h2>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2020. 04 ~ 2023. 03</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Construction work</h4>
                                        <i style="color:gray">Drawings and site management</i>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2022. 11</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Waterproofing Craftsman</h4>
                                        <i style="color:gray">Certificate, Human Resources Development Service of Korea</i>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2020. 07</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Architectural Painting Craftsman</h4>
                                        <i style="color:gray">Certificate, Human Resources Development Service of Korea</i>
                                    </div>
                                </div>
                            </div>
                            <div><hr>
                                <div class="row">
                                    <div class="text-md-right col-sm-12 col-md-3">
                                        <div class="row">
                                            <div class="col-md-12">
                                                <h4 style="color:gray">2018. 08 ~ 2020. 03</h4>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="col-sm-12 col-md-9">
                                        <h4>Republic of Korea Marine Corps, Sergeant, full term of service</h4>
                                        <i style="color:gray">Completed military service</i>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        </div>
        <!-- Footer -->
        <div class="row">
            <div style="background-color:#f5f5f5;padding-left:0;padding-right:0;margin-top:50px;height:80px" class="col">
                <div class="text-center mt-4">
                    <div class="row">
                        <div class="col">
                            <small>v.1.0.6 / <a href="https://github.com/sunghomong" target="_blank" rel="noreferrer noopener">Github</a></small>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
<script>
    (function () {
        var tabs = document.querySelectorAll(".lang-tab");
        var panels = document.querySelectorAll(".lang-panel");
        function apply(lang, updateHash) {
            if (lang !== "en" && lang !== "ko") lang = "ko";
            panels.forEach(function (panel) {
                panel.hidden = panel.getAttribute("data-lang") !== lang;
            });
            tabs.forEach(function (tab) {
                var on = tab.getAttribute("data-lang") === lang;
                tab.classList.toggle("is-active", on);
                tab.setAttribute("aria-selected", on ? "true" : "false");
            });
            document.documentElement.setAttribute("data-about-lang", lang);
            document.documentElement.lang = lang === "en" ? "en" : "ko-KR";
            try { localStorage.setItem("about-lang", lang); } catch (e) {}
            if (updateHash) {
                var next = "#" + lang;
                if (location.hash !== next) history.replaceState(null, "", next);
            }
        }
        tabs.forEach(function (tab) {
            tab.addEventListener("click", function () {
                apply(tab.getAttribute("data-lang"), true);
            });
        });
        window.addEventListener("hashchange", function () {
            var hash = (location.hash || "").replace("#", "").toLowerCase();
            if (hash === "en" || hash === "ko") apply(hash, false);
        });
    })();
</script>
