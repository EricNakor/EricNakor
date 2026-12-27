<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,100:00D1FF&height=180&section=header&text=Na%20Junho&fontColor=FFFFFF&fontSize=56&fontAlignY=42" alt="Na Junho" width="100%" />

**코드부터 클러스터까지,<br>직접 만들고 직접 운영합니다**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=00D1FF&center=true&vCenter=true&width=560&lines=Kotlin+%C2%B7+Spring+Boot+%C2%B7+Next.js;k3s+%C2%B7+ArgoCD+%C2%B7+GitOps+HomeLab;3+services+in+production%2C+self-hosted" alt="Kotlin · Spring Boot · Next.js / k3s · ArgoCD · GitOps HomeLab / 3 services in production, self-hosted" />

<p>
  <a href="https://ericna.pages.dev"><img src="https://img.shields.io/badge/Blog-ericna.pages.dev-00D1FF?style=flat-square&logo=obsidian&logoColor=white" alt="Blog"></a>
  <a href="mailto:ericna130@gmail.com"><img src="https://img.shields.io/badge/Gmail-ericna130-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://www.linkedin.com/in/junho-na-771005157"><img src="https://img.shields.io/badge/LinkedIn-Junho_Na-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://komarev.com/ghpvc/?username=EricNakor&label=Visitors&color=00D1FF&style=flat-square" alt="profile visitors">
</p>

</div>

## About

서비스를 **기획·개발하고, 그 서비스가 도는 서버까지 직접 운영**합니다.
지금은 운영 중인 웹 서비스 세 개를 자체 구축한 k3s 클러스터 위에서 GitOps 로 배포·관측하고 있어요.

- **Full-Stack** — Kotlin/Java · Spring Boot 4 백엔드와 Next.js 16 · React 19 프론트엔드를 함께 만듭니다.
- **Self-Hosted Platform** — Proxmox 위 k3s 를 Terraform·Ansible 로 세우고, ArgoCD·Sealed Secrets 로 선언적으로 운영합니다.
- **Observability First** — 지표·알림을 먼저 깔고, 장애는 추측이 아니라 측정으로 원인을 좁힙니다.
- **Write it down** — 겪은 문제와 결정의 근거를 [블로그](https://ericna.pages.dev)에 남깁니다.

## Services in Production

### [DoEatFit](https://doeatfit.org)

식단 기록·목표 칼로리·운동 기록과 PT 수업·수강권 관리까지 묶은 건강 관리 플랫폼

- Java → Kotlin 전면 전환, OpenAPI 스펙으로 프론트 타입 생성, 캐시 정책 단일 등록표
- `Kotlin` `Spring Boot 4` `Kotlin JDSL` `Flyway` `MySQL` `Redis` `Meilisearch` `Next.js 16` `React Query` `OpenTelemetry`

### [Chois International](https://steel.choisintl.co)

철강·수산물 무역사의 다국어 기업 사이트와 문의 접수·CMS

- 사이트·CMS 분리, 메뉴·다국어 콘텐츠를 관리자에서 직접 운영
- `Java` `Spring Boot 4` `PostgreSQL` `Redis` `ShedLock` `Next.js 16` `Zustand` `Tailwind 4`

### [The Seoul House](https://www.theseoulhouse.com)

서울 BnB 의 다국어 소개·예약 문의 사이트

- Kotlin 백엔드, 예약 문의 흐름과 SEO 설정을 관리자에서 편집
- `Kotlin` `Spring Boot 4` `PostgreSQL` `Flyway` `Redis` `Next.js 16` `shadcn/ui` `Tailwind 4`

> 세 서비스 모두 같은 틀로 운영합니다 — `app → GHCR 이미지 → infra 저장소 → ArgoCD 동기화`, 오브젝트 스토리지는 S3 호환 SeaweedFS, 시크릿은 Sealed Secrets.

## HomeLab Platform

- **Provisioning** — Terraform 으로 VM 을, Ansible 로 k3s 노드를 구성합니다.
- **Delivery** — GitHub Actions 가 이미지를 GHCR 로 올리고, infra 저장소의 변경을 ArgoCD 가 클러스터에 맞춥니다.
- **Secrets** — 평문 시크릿은 저장소에 두지 않고 Sealed Secrets 로 봉인합니다.
- **Ops** — 지표와 알림으로 상태를 보고, 겪은 장애는 회고로 남겨 같은 실수를 막는 장치로 바꿉니다.

## Tech Stack

| 영역 | 도구 |
|---|---|
| **Backend** | <img src="https://skillicons.dev/icons?i=kotlin" alt="Kotlin" height="32"> <img src="https://skillicons.dev/icons?i=java" alt="Java" height="32"> <img src="https://skillicons.dev/icons?i=spring" alt="Spring" height="32"> <img src="https://skillicons.dev/icons?i=gradle" alt="Gradle" height="32"> <img src="https://skillicons.dev/icons?i=mysql" alt="MySQL" height="32"> <img src="https://skillicons.dev/icons?i=postgres" alt="PostgreSQL" height="32"> <img src="https://skillicons.dev/icons?i=redis" alt="Redis" height="32"> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=ts" alt="TypeScript" height="32"> <img src="https://skillicons.dev/icons?i=react" alt="React" height="32"> <img src="https://skillicons.dev/icons?i=nextjs" alt="Next.js" height="32"> <img src="https://skillicons.dev/icons?i=tailwind" alt="Tailwind" height="32"> <img src="https://skillicons.dev/icons?i=vitest" alt="Vitest" height="32"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"> |
| **Infra** | <img src="https://skillicons.dev/icons?i=kubernetes" alt="Kubernetes" height="32"> <img src="https://skillicons.dev/icons?i=docker" alt="Docker" height="32"> <img src="https://skillicons.dev/icons?i=terraform" alt="Terraform" height="32"> <img src="https://skillicons.dev/icons?i=ansible" alt="Ansible" height="32"> <img src="https://skillicons.dev/icons?i=linux" alt="Linux" height="32"> <img src="https://skillicons.dev/icons?i=cloudflare" alt="Cloudflare" height="32"> <img src="https://skillicons.dev/icons?i=githubactions" alt="GitHub Actions" height="32"> <img src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox"> <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="ArgoCD"> <img src="https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white" alt="Envoy"> |
| **Observability** | <img src="https://skillicons.dev/icons?i=prometheus" alt="Prometheus" height="32"> <img src="https://skillicons.dev/icons?i=grafana" alt="Grafana" height="32"> <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"> |
| **Also** | <img src="https://skillicons.dev/icons?i=python" alt="Python" height="32"> <img src="https://skillicons.dev/icons?i=fastapi" alt="FastAPI" height="32"> <img src="https://skillicons.dev/icons?i=idea" alt="IntelliJ IDEA" height="32"> <img src="https://skillicons.dev/icons?i=vscode" alt="VS Code" height="32"> <img src="https://skillicons.dev/icons?i=git" alt="Git" height="32"> <img src="https://skillicons.dev/icons?i=obsidian" alt="Obsidian" height="32"> <img src="https://skillicons.dev/icons?i=figma" alt="Figma" height="32"> |

## More

- **k3s-homelab** — 위 홈랩 플랫폼의 IaC·GitOps 저장소 (`Terraform`, `Ansible`, `ArgoCD`) · 비공개
- **[DaLabel](https://github.com/EricNakor/Dalabel)** — 데이터 라벨링 웹 서비스 팀 프로젝트 (`Java`, `Spring Framework`)
- **[Algorithm](https://github.com/EricNakor/codingTest_Backjoon)** — 백준 문제 풀이 (`Java`)
- **Flowright** — 노드 기반 흐름 에디터 (`TypeScript`, `React`, `Electron`) · 보관됨

## Blog Series

세 서비스를 만들고 운영하며 쓴 기록입니다.

| 시리즈 | 편 | 내용 |
|---|:-:|---|
| [DoEatFit k3s 운영기](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%8F%8B%EF%B8%8Fdo-eat-fit/%E2%98%B8%EF%B8%8Fk3s-%EC%9A%B4%EC%98%81%EA%B8%B0/doeatfit-k3s-%EC%9A%B4%EC%98%81%EA%B8%B0-1---%EB%8B%A8%EC%9D%BC-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C-k3s%EB%A1%9C) | 7 | 단일 서버에서 k3s 로 옮긴 뒤 배포·시크릿·네트워크·장애가 어떻게 바뀌었나 |
| [DoEatFit 초보 UX 개선기](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%8F%8B%EF%B8%8Fdo-eat-fit/%F0%9F%A7%AD%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0/doeatfit-%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0-1---%EB%A9%94%EB%89%B4%EA%B0%80-%EC%95%84%EB%8B%88%EB%9D%BC-%EC%98%A4%EB%8A%98-%ED%95%A0-%EC%9D%BC) | 2 | "초보에게 불친절하다" 는 피드백을 가설로 쪼개 조사한 과정 |
| [Chois Intl](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%9A%A2choisintl/chois-intl-1---%EB%91%90-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EC%82%AC%EC%9D%B4%ED%8A%B8%EB%A5%BC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%ED%95%98%EB%82%98%EB%A1%9C) | 6 | 두 브랜드 사이트를 인스턴스 하나로 서빙하는 멀티테넌트 사이트와 CMS |
| [The Seoul House](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%8F%A8theseoulhouse/the-seoul-house-1---inquiry-first) | 5 | 결제 없는 예약 사이트, iCal 동기화, Turnstile 직접 구현 |

**기초 스터디** — [Kubernetes (8)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%E2%98%B8%EF%B8%8Fkubernetes/%EA%B8%B0%EC%B4%88/kubernetes-%EA%B8%B0%EC%B4%88-1---%EC%84%A0%EC%96%B8%EA%B3%BC-%EC%A1%B0%EC%A0%95-%EB%A3%A8%ED%94%84) · [인프라 (8)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%F0%9F%96%A5%EF%B8%8Fdevops/%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B8%B0%EC%B4%88/%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B8%B0%EC%B4%88-1---%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EB%8A%94-%EA%B0%80%EC%83%81%EB%A8%B8%EC%8B%A0%EC%9D%B4-%EC%95%84%EB%8B%88%EB%8B%A4) · [Java (8)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%E2%98%95java/%EA%B8%B0%EC%B4%88/%EC%B2%B4%ED%81%AC-%EC%98%88%EC%99%B8%EC%99%80-%EC%96%B8%EC%B2%B4%ED%81%AC-%EC%98%88%EC%99%B8) · [Kotlin (7)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%F0%9F%9F%A3kotlin/1.-kotlin-%EC%9D%98-null-%EC%95%88%EC%A0%84%EC%84%B1) · [SQL (7)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%F0%9F%97%83%EF%B8%8Fdb/sql/sql-%EA%B8%B0%EC%B4%88-1---%EC%93%B0%EB%8A%94-%EC%88%9C%EC%84%9C%EC%99%80-%EC%8B%A4%ED%96%89%EB%90%98%EB%8A%94-%EC%88%9C%EC%84%9C%EB%8A%94-%EB%8B%A4%EB%A5%B4%EB%8B%A4) · [JavaScript (7)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%F0%9F%9F%A8javascript/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EA%B8%B0%EC%B4%88-1---%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%A3%A8%ED%94%84) · [TypeScript (7)](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%F0%9F%94%B7typescript/typescript-%EA%B8%B0%EC%B4%88-1---%EA%B5%AC%EC%A1%B0%EB%A1%9C-%ED%8C%90%EB%8B%A8%ED%95%98%EB%8A%94-%ED%83%80%EC%9E%85)

## Latest Blog Posts
<!-- BLOG-POST-LIST:START -->
- [DoEatFit 초보 UX 개선기 &lpar;1편&rpar;: 메뉴가 아니라 오늘 할 일](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%8F%8B%EF%B8%8Fdo-eat-fit/%F0%9F%A7%AD%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0/doeatfit-%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0-1---%EB%A9%94%EB%89%B4%EA%B0%80-%EC%95%84%EB%8B%88%EB%9D%BC-%EC%98%A4%EB%8A%98-%ED%95%A0-%EC%9D%BC) - 2026-10-24
- [DoEatFit 초보 UX 개선기 &lpar;2편&rpar;: 다주 플래너가 남긴 1주차](https://ericna.pages.dev/%F0%9F%91%BBproject/%F0%9F%8F%8B%EF%B8%8Fdo-eat-fit/%F0%9F%A7%AD%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0/doeatfit-%EC%B4%88%EB%B3%B4-ux-%EA%B0%9C%EC%84%A0%EA%B8%B0-2---%EB%8B%A4%EC%A3%BC-%ED%94%8C%EB%9E%98%EB%84%88%EA%B0%80-%EB%82%A8%EA%B8%B4-1%EC%A3%BC%EC%B0%A8) - 2026-10-24
- [Kubernetes 기초 &lpar;1편&rpar;: 선언과 조정 루프](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%E2%98%B8%EF%B8%8Fkubernetes/%EA%B8%B0%EC%B4%88/kubernetes-%EA%B8%B0%EC%B4%88-1---%EC%84%A0%EC%96%B8%EA%B3%BC-%EC%A1%B0%EC%A0%95-%EB%A3%A8%ED%94%84) - 2026-09-30
- [Kubernetes 기초 &lpar;2편&rpar;: Pod 와 프로브](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%E2%98%B8%EF%B8%8Fkubernetes/%EA%B8%B0%EC%B4%88/kubernetes-%EA%B8%B0%EC%B4%88-2---pod-%EC%99%80-%ED%94%84%EB%A1%9C%EB%B8%8C) - 2026-09-30
- [Kubernetes 기초 &lpar;3편&rpar;: Deployment 와 롤링 업데이트](https://ericna.pages.dev/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BBdevelop/%E2%98%B8%EF%B8%8Fkubernetes/%EA%B8%B0%EC%B4%88/kubernetes-%EA%B8%B0%EC%B4%88-3---deployment-%EC%99%80-%EB%A1%A4%EB%A7%81-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) - 2026-09-30<!-- BLOG-POST-LIST:END -->

<p align="right"><a href="https://ericna.pages.dev">더 읽기 →</a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D1FF,100:0B1220&height=110&section=footer" alt="" width="100%" />
