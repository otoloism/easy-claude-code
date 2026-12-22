# 무조건 따라하는 클로드코드 (Easy Claude Code)

클로드 코드(Claude Code)로 **세컨드 브레인**을 만들어 끝까지 키워 가는 강의 시리즈 **[무조건 따라하는 클로드코드]**의 이미지 자료 저장소입니다.
코딩을 몰라도 따라 할 수 있도록 비유와 그림으로 설명한 강의 글에 들어가는 도식(SVG)과 공개 웹 화면 스크린샷(PNG)을 모아 두었습니다.

- 블로그 시리즈: [위키독스 블로그 @mldict](https://wikidocs.net/blog/@mldict/)
- 이미지 주소 형식: `https://raw.githubusercontent.com/otoloism/easy-claude-code/main/images/png/<파일>.png`

## 📚 강의 목차 (총 10편)

| 편 | 제목 | 내용 |
|---|---|---|
| 00 | 전체 강의 구성 | 강의 전체의 차례와 섹션별 목표, 수강 전 준비물 |
| 01 | 들어가며 | 강의가 다루는 것과 실습으로 만드는 세컨드 브레인, 섹션이 이어지는 순서 |
| 02 | 처음 만나는 클로드 | 클로드가 어떤 AI인지, 구독 방법, Claude Chat과 Claude Code의 차이 |
| 03 | 실습환경 설정 | 클로드 코드 설치와 첫 실행, 설치 오류 해결, 권한 모드, 토큰, VSCode |
| 04 | 하네스 엔지니어링 | 클로드가 내 방식대로 일하게 만드는 CLAUDE.md, 스킬, 훅 |
| 05 | 컨텍스트 엔지니어링 | 대화가 길어져도 품질을 지키는 컨텍스트 관리와 서브 에이전트·오케스트레이션 |
| 06 | MCP와 자동화 | 커넥터·MCP로 메일과 브라우저 연결하기, 예약 작업으로 자동화하기 |
| 07 | 바이브코딩 | 말로 시켜 지식 대시보드 웹사이트 만들기 |
| 08 | 버전관리 | Git·GitHub로 기록 남기고 되돌리기, 자동 커밋 훅 |
| 09 | VPS로 24시간 가동하기 | 빌린 서버에 세컨드 브레인 올리기, 도메인·HTTPS 공개, 모바일 접속, 자동 동기화 |

## 🖼️ 이미지 폴더 (images/)

| 위치 | 내용 |
|---|---|
| `images/*.svg` | 강의 도식 원본 SVG 26개 (벡터, 확대해도 선명함) |
| `images/png/*.png` | 위 SVG를 2배 해상도(가로 1800px)로 렌더링한 PNG 26개 — 블로그 본문 임베드용 |
| `images/*.png` | 공식 문서·공개 웹 페이지 스크린샷 PNG 6개 |

### 도식 (SVG 원본 → PNG 렌더링본)

| 편 | 설명 | SVG | PNG |
|---|---|---|---|
| 01 | 클로드 강의 아홉 섹션 로드맵 | [s1-roadmap.svg](images/s1-roadmap.svg) | [s1-roadmap.png](images/png/s1-roadmap.png) |
| 02 | Claude Chat과 Claude Code 비교 | [s2-chat-vs-code.svg](images/s2-chat-vs-code.svg) | [s2-chat-vs-code.png](images/png/s2-chat-vs-code.png) |
| 03 | 설치와 오류 해결 흐름 | [s3-install-flow.svg](images/s3-install-flow.svg) | [s3-install-flow.png](images/png/s3-install-flow.png) |
| 03 | PATH 환경변수가 실행 파일을 찾는 과정 | [s3-path-phonebook.svg](images/s3-path-phonebook.svg) | [s3-path-phonebook.png](images/png/s3-path-phonebook.png) |
| 03 | 작업 경로와 전용 폴더 안전 구조 | [s3-workspace-folder-tree.svg](images/s3-workspace-folder-tree.svg) | [s3-workspace-folder-tree.png](images/png/s3-workspace-folder-tree.png) |
| 03 | 권한 모드가 바뀌는 순서 | [s3-permission-modes.svg](images/s3-permission-modes.svg) | [s3-permission-modes.png](images/png/s3-permission-modes.png) |
| 03 | 토큰 개념과 입력 출력 계산 | [s3-token-split.svg](images/s3-token-split.svg) | [s3-token-split.png](images/png/s3-token-split.png) |
| 04 | 하네스를 이루는 세 가지 | [s4-harness-structure.svg](images/s4-harness-structure.svg) | [s4-harness-structure.png](images/png/s4-harness-structure.png) |
| 04 | 세션 한 통화 속에서 하네스가 작동하는 시점 | [s4-session-flow-hook-timing.svg](images/s4-session-flow-hook-timing.svg) | [s4-session-flow-hook-timing.png](images/png/s4-session-flow-hook-timing.png) |
| 05 | 컨텍스트 창을 책상 공간으로 비유한 그림 | [s5-context-desk.svg](images/s5-context-desk.svg) | [s5-context-desk.png](images/png/s5-context-desk.png) |
| 05 | 비울지 압축할지 고르기 | [s5-context-cleanup.svg](images/s5-context-cleanup.svg) | [s5-context-cleanup.png](images/png/s5-context-cleanup.png) |
| 05 | 서브 에이전트로 컨텍스트를 분리하는 구조 | [s5-subagent-context-separation.svg](images/s5-subagent-context-separation.svg) | [s5-subagent-context-separation.png](images/png/s5-subagent-context-separation.png) |
| 05 | 작업에 맞는 에이전트 방식 | [s5-orchestration.svg](images/s5-orchestration.svg) | [s5-orchestration.png](images/png/s5-orchestration.png) |
| 06 | MCP 공용 규격으로 외부 서비스를 연결하는 구조 | [s6-mcp-connection.svg](images/s6-mcp-connection.svg) | [s6-mcp-connection.png](images/png/s6-mcp-connection.png) |
| 06 | 연결 방법 고르기 | [s6-choose-connection-method.svg](images/s6-choose-connection-method.svg) | [s6-choose-connection-method.png](images/png/s6-choose-connection-method.png) |
| 06 | 로컬 예약 작업과 클라우드 예약 작업 비교 | [s6-scheduled-task-location.svg](images/s6-scheduled-task-location.svg) | [s6-scheduled-task-location.png](images/png/s6-scheduled-task-location.png) |
| 07 | 브라우저와 서버 | [s7-web-how-it-works.svg](images/s7-web-how-it-works.svg) | [s7-web-how-it-works.png](images/png/s7-web-how-it-works.png) |
| 07 | prompt.md로 대시보드를 만들고 확인하는 바이브코딩 흐름 | [s7-prompt-file-flow.svg](images/s7-prompt-file-flow.svg) | [s7-prompt-file-flow.png](images/png/s7-prompt-file-flow.png) |
| 07 | 지식 대시보드 화면 배치 구조 | [s7-dashboard-layout.svg](images/s7-dashboard-layout.svg) | [s7-dashboard-layout.png](images/png/s7-dashboard-layout.png) |
| 08 | Git과 GitHub의 흐름 | [s8-git-flow.svg](images/s8-git-flow.svg) | [s8-git-flow.png](images/png/s8-git-flow.png) |
| 08 | 작업 폴더에서 스테이징, 로컬 커밋, GitHub 푸시로 이어지는 흐름 | [s8-staging-and-commit.svg](images/s8-staging-and-commit.svg) | [s8-staging-and-commit.png](images/png/s8-staging-and-commit.png) |
| 08 | 리버트와 리셋 | [s8-revert-vs-reset.svg](images/s8-revert-vs-reset.svg) | [s8-revert-vs-reset.png](images/png/s8-revert-vs-reset.png) |
| 08 | 자동 커밋 훅의 흐름 | [s8-auto-commit-hook.svg](images/s8-auto-commit-hook.svg) | [s8-auto-commit-hook.png](images/png/s8-auto-commit-hook.png) |
| 09 | 전체 구조 | [s9-overall-structure.svg](images/s9-overall-structure.svg) | [s9-overall-structure.png](images/png/s9-overall-structure.png) |
| 09 | 도메인 입력부터 DNS 조회와 HTTPS 응답까지의 흐름 | [s9-domain-dns.svg](images/s9-domain-dns.svg) | [s9-domain-dns.png](images/png/s9-domain-dns.png) |
| 09 | 내 컴퓨터와 GitHub와 VPS 서버 사이의 동기화 흐름 | [s9-sync-flow-direction.svg](images/s9-sync-flow-direction.svg) | [s9-sync-flow-direction.png](images/png/s9-sync-flow-direction.png) |

### 스크린샷 (PNG)

| 편 | 설명 | 파일 |
|---|---|---|
| 02 | 클로드 공식 요금제 페이지 | [s2-claude-pricing.png](images/s2-claude-pricing.png) |
| 03 | 클로드 코드 공식 설치 문서 | [s3-claude-code-install-docs.png](images/s3-claude-code-install-docs.png) |
| 03 | VS Code Marketplace의 Korean Language Pack | [s3-vscode-korean-pack.png](images/s3-vscode-korean-pack.png) |
| 06 | Chrome 웹 스토어의 Claude 확장 프로그램 페이지 | [s6-claude-in-chrome-store.png](images/s6-claude-in-chrome-store.png) |
| 08 | Git 공식 다운로드 페이지 | [s8-git-download.png](images/s8-git-download.png) |
| 09 | Hostinger VPS 공식 안내 페이지 | [s9-hostinger-vps.png](images/s9-hostinger-vps.png) |

## 📝 참고

- 스크린샷은 각 서비스의 공개 웹 페이지를 캡처한 것으로, 해당 화면의 권리는 각 서비스 제공자에게 있습니다.
