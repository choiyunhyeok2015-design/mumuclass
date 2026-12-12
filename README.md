# 코딩 프로젝트 허브

터미널형 화면에서 프로젝트를 살펴보고, 실행 가능한 웹 앱을 열거나 각 저장소의 소스 ZIP을 내려받을 수 있는 정적 사이트입니다.

## 공개 주소

- GitHub Pages: https://choiyunhyeok2015-design.github.io/mumuclass/
- 사용자 도메인: `CNAME` 파일에 설정되어 있습니다. DNS와 도메인 소유권 설정이 완료되어야 연결됩니다.

## 배포

`main` 브랜치에 push하면 `.github/workflows/pages.yml`이 사이트를 GitHub Pages에 배포합니다. 저장소의 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 설정하세요. 기본 사이트는 Pages에서 제공하고, 사용자 도메인은 DNS에 GitHub Pages 레코드를 별도로 연결해야 합니다.

## 포함된 프로젝트와 다운로드

각 다운로드 링크는 해당 저장소의 기본 브랜치 ZIP입니다.

| 프로젝트 | 실행/용도 | 소스 |
| --- | --- | --- |
| 초등 공부 모험대 | [웹 앱 열기](https://choiyunhyeok2015-design.github.io/choimisakstudy/) | [저장소](https://github.com/choiyunhyeok2015-design/choimisakstudy) · [ZIP](https://github.com/choiyunhyeok2015-design/choimisakstudy/archive/refs/heads/main.zip) |
| Homerun81 바이브코딩 작업실 | [웹 앱 열기](https://choiyunhyeok2015-design.github.io/homerun81.vivecoding/) | [저장소](https://github.com/choiyunhyeok2015-design/homerun81.vivecoding) · [ZIP](https://github.com/choiyunhyeok2015-design/homerun81.vivecoding/archive/refs/heads/main.zip) |
| Homerun81 앱 빌더 | 저장소에서 프로젝트 상태와 실행 안내를 확인하세요. | [저장소](https://github.com/choiyunhyeok2015-design/homerun81) · [ZIP](https://github.com/choiyunhyeok2015-design/homerun81/archive/refs/heads/main.zip) |
| 로켓 발사 시뮬레이터 | 저장소에서 프로젝트 상태와 실행 안내를 확인하세요. | [저장소](https://github.com/choiyunhyeok2015-design/rocket-launch-simulator) · [ZIP](https://github.com/choiyunhyeok2015-design/rocket-launch-simulator/archive/refs/heads/main.zip) |
| Unity 멀티플레이 FPS | Unity 2022.3.55f1 프로젝트입니다. GitHub Pages만으로 Unity 프로젝트를 실행할 수는 없습니다. | [저장소](https://github.com/choiyunhyeok2015-design/Multiplayer-FPS) · [ZIP](https://github.com/choiyunhyeok2015-design/Multiplayer-FPS/archive/refs/heads/master.zip) |
| Roblox 게임 제작 소스 | 책의 장별 소스 파일입니다. Roblox Studio에서 사용하세요. | [저장소](https://github.com/choiyunhyeok2015-design/Roblox_Game_Maker) · [ZIP](https://github.com/choiyunhyeok2015-design/Roblox_Game_Maker/archive/refs/heads/master.zip) |

저장소 목록에서 확인한 프로젝트 중 별도의 Vercel 배포 주소가 명시된 앱은 찾지 못했습니다. 주소를 확인하지 않은 배포 URL은 임의로 만들지 않았습니다.

## API 안내

| API | 설명 |
| --- | --- |
| `POST /api/chat` | 바이브코딩 작업실의 채팅 요청입니다. 백엔드는 해당 프로젝트의 `worker/index.ts` Cloudflare Worker가 처리합니다. |
| `VITE_API_BASE_URL` | 프런트엔드와 Worker가 서로 다른 도메인일 때 Worker origin을 지정하는 빌드 환경 변수입니다. |
| CORS | Worker에서 프런트엔드 origin을 허용해야 브라우저 요청이 가능합니다. |

Pages는 정적 파일만 제공합니다. AI API 키나 비밀값을 브라우저 코드에 넣지 말고, Worker의 서버 측 설정으로 관리하세요. 자세한 요청 본문과 응답 스키마는 바이브코딩 작업실 저장소의 `worker/index.ts`를 기준으로 확인하세요.

## 설문 응답

페이지의 설문은 서버로 전송하지 않고 현재 브라우저의 로컬 저장소에만 저장합니다. 설문 결과를 다른 기기와 공유하려면 별도의 백엔드/API를 연결해야 합니다. 현재는 페이지에서 JSON 파일로 내보낼 수 있습니다.
