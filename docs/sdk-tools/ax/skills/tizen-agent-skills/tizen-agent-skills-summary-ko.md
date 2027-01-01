# Tizen Agent Skills 에이전트 요약

## 개요
Tizen Agent Skills는 AI 에이전트를 위한 전문 기능 모음으로, Tizen 개발 환경에서 다양한 작업을 자동화하고 지원합니다.

> [!NOTE]
> `tizen-sdk-skills`를 처음 사용한다면 한 페이지 요약인 플러그인 README부터 읽어 보세요. [한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.ko.md) 및 [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md)로 제공되며, 플러그인 기능, 전체 개발 흐름, 호스트별 설정, 자주 발생하는 문제를 정리했습니다. 전체 문서는 [README_FULL.ko.md](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README_FULL.ko.md)에 있습니다.

---

## 핵심 에이전트별 기능

### 1. dlog-analyzer (로그 분석기)
**주요 기능:**
- 증상 조사 흐름: investigate, probe, kernel collect/analyze, snapshot, timeline
- 문제 보고서 라우팅 (device-manager와 분리)
- 사용자 중심 재현 윈도우
- SDK 데이터 디렉토리에 로그 저장
- macOS 분석기 바이너리 지원

**사용 시기:** Tizen 장치/에뮬레이터 문제 조사 및 로그 분석

---

### 2. dotnet-setup (.NET 환경 설정)
**주요 기능:**
- 위치별 SDK 선택
- `--dotnet-root` / `--persist-env` 옵션 지원
- 현재 실행을 위한 번들 dotnet 사용

**사용 시기:** .NET 개발 환경 초기 설정

---

### 3. dotnet-debug (.NET 디버깅)
**주요 기능:**
- `.vscode/launch.json` 및 `tasks.json` 자동 생성
- relaunch preLaunchTask 지원

**사용 시기:** Tizen .NET 앱 원격 디버깅

---

### 4. sdk-install (SDK 설치)
**주요 기능:**
- UTC+9 호스트에서 download.tizen.org 사용
- Cline 분리 설치 (최대 4회 폴링)

**사용 시기:** Tizen SDK 초기 설치 및 구성

---

### 5. create-project (프로젝트 생성)
**주요 기능:**
- 10자 ASCII 문자/숫자 앱 이름 규칙
- `--force` 검증 순서 처리
- tizen-11.0 매니페스트 API 버전 수정
- 유효한 이름 예제 제공

**사용 시기:** 새로운 Tizen 앱 프로젝트 생성

---

### 6. sdb-helper / device-manager / file-transfer
**주요 기능:**
- 앱 언설치 지원
- stop + launch를 통한 에뮬레이터 재시작
- kernel-log 핸드오프
- 패키지 ID 처리
- MSYS 원격 경로 복원
- 여러 장치 동시 처리

**사용 시기:** 장치/에뮬레이터 관리, 파일 전송, 앱 제어

---

### 7. Standalone CLI (독립 실행형 CLI)
**주요 기능:**
- `--help`/`--version`에 JSON 인벨로프 지원
- `--schema` 민감한 플래그
- `TIZEN_SDK_INLINE_INSTALLER` 환경 변수

**사용 시기:** 명령줄 기반 자동화 및 스크립팅

---

## 주요 개선사항

| 항목 | 설명 |
|------|------|
| **로그 분석** | 상세한 증상 조사 및 kernel 레벨 분석 |
| **개발 환경** | .NET 워크로드 및 SDK 자동 관리 |
| **프로젝트 생성** | 명확한 규칙과 검증 로직 |
| **장치 관리** | 다중 장치 동시 지원 |
| **자동화** | CLI 기반 완전 자동화 가능 |

---

## 활용 시나리오

1. **신규 개발 환경 구성**
   - sdk-install → dotnet-setup → create-project

2. **앱 개발 및 테스트**
   - create-project → 코딩 → build → install-app

3. **문제 해결**
   - dlog-analyzer를 통한 로그 수집 및 분석

4. **배포 자동화**
   - CLI를 통한 스크립트 기반 빌드 및 설치

---

## v1.14.0 변경 사항 (2027-01-01)

tizen-agent-skills v1.14.0은 `tizen-sdk-skills` 1.17.0과 `tizen-action-skills` 1.0.0을 포함하는 열여덟 번째 통합 릴리스입니다. `tizen-create-emulator`로 에뮬레이터의 CPU 수와 GL 백엔드를 바꿀 수 있고, Apple Silicon Mac의 TV 에뮬레이터가 자기 CPU 수로 부팅합니다. DALi 데스크톱 setup이 받는 DALi 커밋은 2026-12-31 nightly 시험을 통과한 커밋으로 갱신되었습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.16.0 → 1.17.0으로 상향
- Tizen AI Extension(vsix) 1.17.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.17.0.zip` 동반 릴리스. 확장 자체 명령은 변경 없음
- 스킬 36개, 에이전트 30개, 독립 실행형 CLI 명령 38개로 변동 없음

### 추가
- **에뮬레이터 CPU 수 변경**: "my-vm을 CPU 2개로 바꿔줘"처럼 요청하면 `tizen-create-emulator`가 꺼져 있는 에뮬레이터의 CPU 수를 1부터 호스트 논리 CPU 수까지 바꿈(`modify --cpu-count N`). SDK 템플릿으로 만든 에뮬레이터는 처음에 4개. 에뮬레이터 매니저에 이 옵션이 없어 플러그인이 에뮬레이터의 `vm_config.xml`과 `vm_launch.conf`를 직접 수정하며, 에뮬레이터가 실행 중이면 아무것도 바꾸지 않음. 결과에는 변경 후 다시 읽은 CPU 수가 들어 있음. 독립 실행형 CLI: `tizen-sdk emulator-manager --action modify --vm-name my-vm --cpu-count 2`
- **에뮬레이터 GL 백엔드 선택**: 에뮬레이터를 만들거나 바꿀 때 `--virgl yes`는 virgl, `--virgl no`는 이전 방식인 YaGL을 선택. virgl 에뮬레이터에서 GL 가속을 끄려면 `--hw-gl-acceleration no --virgl no`를 함께 지정. Apple Silicon Mac에서 emulator-v2로 부팅하는 TV 에뮬레이터는 항상 VirGL을 씀. 에뮬레이터 매니저가 이 옵션보다 오래된 SDK는 `'-z' is not a valid option`으로 실패하고, 오류가 SDK 패키지 업데이트를 안내
- **에뮬레이터 CPU 수와 GL 백엔드 가이드**([한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.ko.md), [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.en.md))

### 변경
- **create와 modify에서만 쓰는 옵션**: launch, detail, reset 같은 다른 에뮬레이터 동작은 `--virgl`, `--hw-gl-acceleration`, `--hw-virtualization`을 무시하지 않고 거부. `--cpu-count`는 modify에서만 사용
- **DALi 고정 커밋**: `setup`이 2026-12-31 nightly 시험에서 빌드하고 시험한 커밋을 받음. `dali-core` `3d9a1e0`, `dali-adaptor` `e5b58e3`, `dali-ui` `05b3d1e`

### 수정 사항
- **Apple Silicon Mac의 TV 에뮬레이터가 늘 CPU 2개였던 문제**: emulator-v2 실행 설정이 에뮬레이터의 CPU 수를 복사하지 않아 항상 2개로 부팅하던 것을, 이제 에뮬레이터 자신의 CPU 수로 부팅

---

## v1.13.0 변경 사항 (2026-12-26)

tizen-agent-skills v1.13.0은 `tizen-sdk-skills` 1.16.0과 `tizen-action-skills` 1.0.0을 포함하는 열일곱 번째 통합 릴리스입니다. DALi 데스크톱 setup이 받는 DALi 커밋을 매일 밤 시험하고, 릴리스 때 그 시험을 통과한 커밋으로 갱신합니다. DALi 데스크톱 `check`와 `setup`은 작업 공간이 다른 커밋에 있으면 알려 줍니다. 네이티브 Basic UI 템플릿은 더 이상 제공하지 않습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.15.0 → 1.16.0으로 상향
- Tizen AI Extension(vsix) 1.16.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.16.0.zip` 동반 릴리스. 확장 자체 명령은 변경 없음
- 스킬 36개, 에이전트 30개, 독립 실행형 CLI 명령 38개로 변동 없음

### 추가
- **최신 DALi nightly 시험**: 프로젝트 CI가 매일 Ubuntu 24.04에서 `tizen-dali-desktop`으로 최신 `dali-core`, `dali-adaptor`, `dali-ui`를 빌드하고, `counter` 샘플 앱을 만들어 빌드, 단위 테스트, UI 테스트를 하고 DALi API를 조회. 릴리스 전에 고정 커밋을 마지막으로 통과한 실행의 커밋으로 갱신. nightly 시험과 고정 커밋 갱신 방법을 설명하는 가이드 추가([한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.md), [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.en.md))

### 변경
- **DALi 고정 커밋**: `setup`이 2026-12-26 nightly 시험에서 빌드하고 시험한 커밋을 받음. `dali-core` `6d47a75`, `dali-adaptor` `14ba894`, `dali-ui` `da9a20a`
- **DALi 데스크톱 `check`와 `setup`이 오래된 작업 공간을 알림**: `setup`은 `~/dali-workspace`에 이미 있는 DALi 폴더를 바꾸지 않아, 예전 플러그인 버전이 만든 작업 공간은 예전 커밋에 머묾. 이제 `check`와 `setup`이 고정 커밋에 있지 않은 폴더를 알려 주고, `setup --skip-deps` 전에 옮길 폴더를 경고로 안내. 자동으로 옮기지는 않으며, `setup --latest`는 경고하지 않음
- **DALi 계층 구조 문서**: 계층을 코드 의존 관계와 실행 중 그리기 흐름 두 가지로 보여 주고, 각 계층을 더 자세히 설명하며, `dali-adaptor` 아래에서 Tizen C API가 있는 곳과 앱이 DALi API와 함께 쓰는 방법을 설명([한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.md), [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.en.md))

### 제거
- **네이티브 Basic UI 템플릿**: 플러그인이 더 이상 제공하지 않으며, 프로젝트 목록 조회나 생성 때 SDK에 템플릿을 복사하지 않음. `ServiceApp`처럼 SDK가 제공하는 네이티브 템플릿을 사용. 예전 플러그인 버전이 SDK에 복사한 Basic UI 템플릿은 지우지 않지만 더 이상 표시하거나 생성하지 않으므로, SDK의 `platforms/tizen-X.Y/tizen/samples/Template/Native/BasicUI`를 지워도 됨

### 수정 사항
- **Codex 샌드박스에서 빈 템플릿 목록**: 템플릿을 찾지 못했고 샌드박스가 SDK 아래 쓰기를 막으면 오류가 그 사실을 알려, Codex가 권한을 올려 다시 실행

---

## v1.12.0 변경 사항 (2026-12-21)

tizen-agent-skills v1.12.0은 `tizen-sdk-skills` 1.15.0과 `tizen-action-skills` 1.0.0을 포함하는 열여섯 번째 통합 릴리스입니다. DALi 데스크톱 UI 테스트에서 `capture` 단계로 원하는 시점의 앱 창을 저장할 수 있고, DALi 데스크톱 setup이 Ubuntu 패키지를 직접 설치하며 Ubuntu 24.04에서도 동작합니다. DALi 라이브러리의 계층 구조와 Tizen API가 쓰이는 곳을 설명하는 문서가 추가되었습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.14.0 → 1.15.0으로 상향
- Tizen AI Extension(vsix) 1.15.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.15.0.zip` 동반 릴리스. 확장 자체 명령은 변경 없음
- 스킬 36개, 에이전트 30개, 독립 실행형 CLI 명령 38개로 변동 없음

### 추가
- **DALi 데스크톱 UI 테스트의 화면 캡처**: `uitests/*.txt` 스크립트의 `capture <filename>` 단계가 테스트 성공·실패와 관계없이 그 시점의 앱 창을 `build-uitest/<filename>`로 저장(`.png`가 없으면 붙임). `uitest`가 저장한 PNG 경로를 모두 돌려주므로 어시스턴트가 그림을 열어 화면을 보여 줄 수 있음. 이름에는 영문자, 숫자, `.`, `_`, `-`만 사용. 이 버전 전에 만든 앱은 예전 테스트 훅을 갖고 있어 `uitest`가 멈추고 `src/dali-uitest.h`를 지워 새로 받으라고 안내하며, 어시스턴트는 지우기 전에 사용자에게 먼저 물어봄
- **DALi 계층 구조와 Tizen API 문서**: `dali-core`, `dali-adaptor`, `dali-ui`의 계층 구조, Tizen API가 쓰이는 곳, DALi 앱에 Tizen API가 필요한 경우를 설명([한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.md), [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.en.md))

### 변경
- **DALi 데스크톱 setup이 Ubuntu 패키지를 직접 설치**: root이거나 비밀번호 없는 sudo가 있으면 macOS의 Homebrew처럼 `apt-get update`와 `apt-get install`을 직접 실행. 설치된 패키지를 지우지 않고, 다른 apt가 끝나기를 최대 5분 기다리며, 수정한 설정 파일은 유지. 그렇지 않으면 지금처럼 `sudo apt-get install` 명령을 안내. Ubuntu에서는 `setup` 전에 `git`과 `cmake`가 없어도 됨

### 수정 사항
- **Ubuntu 24.04에서 DALi 데스크톱 setup 동작**: 패키지 목록의 `libcurl4-gnutls-dev`가 `libefl-all-dev`에 필요한 `libcurl4-openssl-dev`와 충돌해 apt가 설치를 거부하던 문제 수정. 이제 `libcurl4-openssl-dev`와 `libfreetype-dev`를 요청하고, 디버깅용 `lldb`를 추가. `libcurl4-gnutls-dev`가 이미 설치되어 있으면 `setup`이 먼저 지우라고 안내

---

## v1.11.0 변경 사항 (2026-12-20)

tizen-agent-skills v1.11.0은 `tizen-sdk-skills` 1.14.0과 `tizen-action-skills` 1.0.0을 포함하는 열다섯 번째 통합 릴리스입니다. 스킬 두 개가 추가되었습니다. `tizen-dali-desktop`은 DALi3 라이브러리를 내 컴퓨터에서 빌드하고, DALi C++ 앱을 데스크톱 창에서 만들고, 테스트하고, 실행하고, 디버깅하고, RPM으로 패키징합니다. `tizen-gbs-env`는 Mac에서 Platform 프로젝트를 RPM으로 빌드할 수 있도록 GBS를 컨테이너에 구성합니다. Tizen AI Extension 명령 팔레트에 DALi Desktop 명령이 추가되었고, 제한 시간을 넘긴 빌드가 더 이상 컴파일러를 남기지 않습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.13.0 → 1.14.0으로 상향
- Tizen AI Extension(vsix) 1.14.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.14.0.zip` 동반 릴리스
- 스킬 36개, 에이전트 30개, 독립 실행형 CLI 명령 38개(새 명령 `dali-desktop`). `tizen-gbs-env`에는 별도 명령이 없음
- 플러그인 README가 한 페이지 요약(기존 빠른 가이드)으로 바뀌고 전체 문서는 `README_FULL.md`로 이동. `quick-guide.md` 파일은 없어짐

### 추가
- **DALi 데스크톱 개발(`tizen-dali-desktop`)**: macOS, Ubuntu, Windows에서 DALi3 라이브러리(`dali-core`, `dali-adaptor`, `dali-ui`)를 빌드하고, 에뮬레이터나 패키징, 서명 없이 DALi C++ 앱을 데스크톱 창에서 만들고, 빌드하고, 실행. 앱의 단위 테스트(CTest)와 UI 테스트(실제 창에서 자동화 ID로 뷰를 클릭하고 텍스트를 확인)도 실행. lldb로 중단점이나 크래시까지 실행해 디버깅하고, 설치된 헤더에서 DALi3 클래스와 멤버를 찾아 줌. 앱은 기본적으로 `~/dali-apps`에 만들어지고 창은 1280×720으로 열림
- **DALi 데스크톱 앱을 Tizen RPM으로 패키징**: `package` 동작이 앱의 RPM spec을 만들고 Linux, 또는 Mac에서는 `tizen-gbs-env`를 통해 GBS로 Tizen RPM을 빌드. 바이너리에 UI 테스트 훅이 남아 있으면 빌드가 실패
- **macOS에서 GBS(`tizen-gbs-env`)**: Colima, Docker CLI, `tizen-gbs` 가상 머신, `gbs`가 들어 있는 x86_64 Ubuntu 24.04 이미지를 구성. `gbs`가 없는 Mac에서 `tizen-build-project`가 이 컨테이너에서 Platform 프로젝트를 빌드하고 RPM을 Mac으로 복사. 꺼져 있던 가상 머신을 빌드가 켰다면 빌드가 끝난 뒤 다시 끔
- **Visual Studio Code의 DALi Desktop 명령**: **Check Environment**, **Set Up**, **Create App**, **Run App**, **Run Tests**, **Run UI Tests**, **Package as RPM**, **Debug App**. **Debug App**은 앱의 `.vscode/launch.json`과 `tasks.json`을 만들고, CodeLLDB가 없으면 설치한 뒤 디버깅을 시작

### 변경
- **대상을 말하지 않은 DALi 앱 요청은 먼저 질문**: 어디에서 실행할지 말하지 않고 DALi 앱을 요청하면, 데스크톱 창(`tizen-dali-desktop`)인지 에뮬레이터나 디바이스(GBS로 빌드하는 Platform 프로젝트)인지 먼저 물어봄

### 수정 사항
- **제한 시간을 넘긴 빌드가 컴파일러를 남기지 않음**: Linux와 macOS에서 제한 시간에 걸린 빌드는 빌드 스크립트와 그 아래의 모든 프로세스를 종료하고, 오류 메시지가 몇 분 만에 시간 초과로 중단되었는지 알려 줌
- **GL로 그리는 에뮬레이터의 스크린샷이 검게 나오지 않음**: `tizen-screenshot`이 Linux와 macOS에서 호스트 쪽에서 에뮬레이터 창을 캡처. macOS에서는 화면 기록 권한이 필요
- **Tizen 11.0 DALi 앱은 GBS로 안내**: Native 빌드에서 `dali_application.h`를 찾지 못하거나 `Dali::Application::New`를 해석하지 못하면 GBS로 빌드하는 Platform 프로젝트로 만들어야 한다고 알려 줌. `dali-demo` Platform 템플릿이 Tizen 11.0에서 검은 창으로 시작하지 않음
- **`DISPLAY is not set`일 때 사용할 X 서버 안내**: Linux에서 백그라운드 서비스에 `DISPLAY`가 없어 에뮬레이터 실행이 실패하면, 대기 중인 X 서버를 알려 주고 제안된 수정 명령이 그 서버로 다시 실행
- **거의 들리지 않는 재생 진단**: `tizen-dlog-analyzer`가 출력 볼륨이 9% 이하일 때 이를 알려 주어, 재생은 되지만 거의 들리지 않는 경우를 놓치지 않음

---

## v1.10.0 변경 사항 (2026-12-14)

tizen-agent-skills v1.10.0은 `tizen-sdk-skills` 1.13.0과 `tizen-action-skills` 1.0.0을 포함하는 열네 번째 통합 릴리스입니다. Tizen AI Extension이 Visual Studio Code 명령 팔레트에서 `tizen-sdk` CLI를 실행할 수 있게 되었습니다. 에뮬레이터가 하나도 없을 때 에뮬레이터 실행이 먼저 에뮬레이터를 만들고, Windows에서 에뮬레이터 실행이 실패하면 원인을 알려 줍니다. SDK 설치 시 SDK 패키지에 포함된 설치 스크립트를 실행하고, Ubuntu에서는 SDK에 필요한 호스트 패키지도 설치합니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.12.0 → 1.13.0으로 상향
- Tizen AI Extension(vsix) 1.13.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.13.0.zip` 동반 릴리스
- 스킬 34개, 에이전트 28개, 독립 실행형 CLI 명령 37개로 변동 없음

### 추가
- **VS Code 명령 팔레트에서 `tizen-sdk` 명령 실행**: **Tizen AI: Run SDK Command...**로 모든 `tizen-sdk` 명령을 실행하고, **Install SDK**, **Install TV SDK**, **Create Project**, **List Templates**, **Build Project**, **Install App**, **List Devices**, **Launch Emulator**로 자주 쓰는 명령을 바로 실행. 명령의 모든 옵션을 선택할 수 있고, 진행 알림에서 취소할 수 있으며, 로그는 **Tizen AI: SDK** 출력 채널에 기록. 신뢰할 수 있는 작업 영역에서만 실행. 명령별 설명은 GitHub의 [명령 팔레트 가이드](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/vscode/docs/command-palette-guide.ko.md) 참고
- **관리자 권한 단계를 터미널에서 열기**: 설치 후 관리자 권한이 필요한 단계가 남으면 명령 팔레트 결과에서 **Open in Terminal**을 제공하며, 명령을 실행하지 않고 새 터미널에 입력만 해 줌. Windows에서는 관리자 PowerShell용 **Copy Admin Command**를 제공
- **에뮬레이터가 없으면 Launch Emulator가 만들어서 실행**: 에뮬레이터가 하나도 없는 SDK에서 이름 없이 실행하면 설치된 최신 플랫폼에 1080 화면의 `tizen-vm`(TV 프로필은 `tv-vm`)을 만들어 부팅. **Tizen AI: Launch Emulator**에도 적용. 기존 에뮬레이터 중 요청한 프로필이 없거나 없는 이름을 지정한 경우는 여전히 오류
- **SDK 패키지 설치 스크립트 실행**: SDK 설치와 `tizen-update-package`가 SDK 패키지에 포함된 설치 스크립트 중 SDK 폴더나 셸 프로필만 바꾸는 스크립트를 실행. 에뮬레이터 네트워크, KVM, HAXM 설정처럼 관리자 권한이 필요한 스크립트는 실행하지 않고 직접 실행할 명령을 결과에 제공
- **Ubuntu 호스트 패키지 설치**: Ubuntu에서 SDK 설치가 SDK에 명시된 호스트 패키지(예: 에뮬레이터용 `libsdl1.2debian`, `bridge-utils`)를 root 또는 암호 없는 `sudo`로 실행될 때 설치. 그렇지 않으면 `sudo apt-get install` 명령을 출력하고 SDK 설치는 그대로 완료

### 변경
- **확장 설치 명령 이름 변경**: **Install / Re-sync**, **Show Install Status**, **Remove Installed Files**, **Show Log** → **Install / Re-sync Skills**, **Show Skill Install Status**, **Remove Installed Skills**, **Show Skill Install Log**

### 수정 사항
- **Windows 에뮬레이터 실행 실패 원인 안내**: 이전에는 `Error: Failed to start this VM.`에서 멈췄음. 이제 스킨 누락, `emulator-v2` 프로그램 누락, 다른 SDK 설치의 기본 이미지로 만든 에뮬레이터 중 원인과 해결 방법을 알려 주고, 해당 실행의 `emulator.log` 마지막 15줄을 포함
- **스크립트 설치 시 플러그인 캐시 버전을 하나만 유지**: 설치 스크립트가 새 버전을 복사한 뒤 `~/<dot-dir>/plugins/cache/tizen-platform/tizen-sdk-skills/` 아래의 이전 버전 폴더를 삭제(Tizen AI Extension과 같은 동작). 업데이트 중 열려 있던 어시스턴트 세션은 다시 시작 필요
- **VS Code 창 하나만 설치 진행**: 확장 업데이트 후 열려 있는 모든 창이 동시에 자동 동기화를 시작해 일부 스킬과 에이전트가 빠질 수 있었음. 이제 다른 설치가 진행 중이면 해당 창은 동기화를 건너뜀
- **패키지 목록 다운로드 연결 제한 180초**: 플랫폼, 에뮬레이터, 모바일, TV SDK, 패키지 업데이트 설치가 응답 없는 서버에 180초 후 연결을 포기. 데이터를 계속 받는 느린 다운로드는 끊지 않음
- **`tizen-sanitizer` symbolizer 경고 수정**: `llvm-symbolizer`가 없을 때 SDK에 없는 패키지 대신 SDK의 `tools/user-demand/symbolizer_<version>_<arch>.tar.gz`를 안내

---

## v1.9.0 변경 사항 (2026-12-07)

tizen-agent-skills v1.9.0은 `tizen-sdk-skills` 1.12.0과 `tizen-action-skills` 1.0.0을 포함하는 열세 번째 통합 릴리스입니다. 디바이스에서 네이티브 앱의 메모리 오류와 누수를 AddressSanitizer(ASan)·LeakSanitizer(LSan)로 검사하는 `tizen-sanitizer` 스킬을 추가했습니다. `--arch`로 네이티브 `.tpk`를 원하는 CPU용으로 빌드할 수 있게 했고, Apple Silicon Mac에서 SDK 툴체인이 실행되지 않으면 네이티브 빌드가 명확한 메시지와 함께 바로 중단되며, 앱 템플릿 목록 조회가 빨라졌습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.11.0 → 1.12.0으로 상향
- Tizen AI Extension(vsix) 1.12.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.12.0.zip` 동반 릴리스
- 스킬 34개, 에이전트 28개. 독립 실행형 CLI 명령은 37개 그대로(`tizen-sanitizer`는 전용 명령 없음)

### 추가
- **`tizen-sanitizer` 스킬·에이전트(네이티브 앱 ASan/LSan)**: "LSan으로 네이티브 앱 메모리 누수 검사해줘", "이 앱에 ASan 돌려줘" 같은 요청을 처리. 네이티브 Debug 빌드인지, 지원 컴파일러(플랫폼 10.0 이상은 GCC, 9.0 이하는 LLVM)인지 확인한 뒤 `tizen_native_project.yaml`에 sanitizer 플래그를 넣어 한 번 계측 빌드하고, 디바이스에 설치·실행한 다음 플래그를 다시 제거. 앱을 사용하는 동안 오류가 디바이스에 기록되고, 끝났다고 알리면 보고서를 프로젝트에 `reportASAN.txt`로 가져오고 계측 패키지를 제거한 뒤 오류, 스택 프레임, 내 코드의 `file:line:column` 위치를 돌려줌. 중단된 실행이 있으면 다음 실행이 프로젝트 파일부터 복구. 기존 `reportASAN.txt`는 디바이스 없이 다시 분석 가능. 실제 디바이스 전용(에뮬레이터 미지원)
- **Apple Silicon 툴체인 사전 확인**: Apple Silicon Mac에서 Tizen SDK의 Intel GCC 툴체인은 존재하지 않는 Intel Homebrew 경로의 라이브러리를 찾기 때문에 모든 컴파일이 `internal compiler error: Abort trap: 6`로 실패했음. 이제 네이티브 빌드가 작은 테스트 파일을 먼저 컴파일해 보고 `toolchain_host_libs_missing`(`TIZEN_SDK_BUILD_E003`)으로 중단하며, 메시지에 원인 확인 명령과 SDK 호스트 수정 방법을 제공
- **gtest 결과 검토 방법**: `tizen-gtest` 스킬이 테스트 출력 읽는 법(통과·실패 항목, 실패한 `file:line`, `--gtest_filter`로 실패한 테스트만 다시 실행)을 안내

### 수정 사항
- **`--arch`가 네이티브 `.tpk`도 해당 CPU용으로 빌드**: 이전에는 Platform(GBS) 빌드에만 적용되어 네이티브 프로젝트에 `--arch armv7l`을 줘도 x86_64 패키지가 나왔음. 이제 빌드 전에 아키텍처를 `tizen_native_project.yaml`에 기록(`armv7l` → `arm`, `i586` → `x86`). 값은 이후 빌드에도 유지되며 결과에 경고가 표시됨. 에뮬레이터용으로 돌아가려면 `--arch x86_64`로 빌드. Tizen 10.0에서 x86 rootstrap이 없는 `i586`처럼 빌드가 실패하면 이전 값으로 복구. `--arch`가 없으면 파일에 있는 아키텍처를 사용
- **앱 템플릿 목록 조회 속도 개선**: `list-templates`가 SDK 템플릿 목록을 최대 일곱 번이 아니라 한 번만 읽음. Windows PC에서 약 51초 → 21초

---

## v1.8.0 변경 사항 (2026-11-27)

tizen-agent-skills v1.8.0은 `tizen-sdk-skills` 1.11.0과 `tizen-action-skills` 1.0.0을 포함하는 열두 번째 통합 릴리스입니다. 실행 중인 에뮬레이터를 Emulator Control Panel로 제어하는 `tizen-ecp`, 네이티브 앱의 Google Test 단위 테스트를 실행하는 `tizen-gtest`, 공개 가이드를 근거로 사용법 질문에 답하는 `tizen-guide` 스킬을 추가했습니다. 에뮬레이터 생성에서 SDK 자체의 기본 에뮬레이터를 만들 수 있게 했고, `TIZEN_SDK_PATH`가 설정된 SDK 경로를 따르도록 했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.10.0 → 1.11.0으로 상향
- Tizen AI Extension(vsix) 1.11.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.11.0.zip` 동반 릴리스
- 스킬 33개, 에이전트 27개. 독립 실행형 CLI 명령은 37개(새 명령 `ecp`)

### 추가
- **`tizen-ecp` 스킬·에이전트(Emulator Control Panel)**: 실행 중인 에뮬레이터에 Emulator Control Panel(`ecp-cli`) 요청 하나를 실행. 플랫폼 버전이 지원하는 기기 목록 조회("9.0 버전 tv 프로필에서 쓸 수 있는 기기 알려줘"), 사용 가능한 명령 목록, 배터리 같은 기기 제어(`battery level <n>`, `battery charger on|off`, `battery status`)를 지원. 에뮬레이터가 하나 이상 실행 중이어야 하며, 없으면 `tizen-launch-emulator`를 안내. 독립 실행형 CLI에 `tizen-sdk ecp` 명령 추가
- **`tizen-gtest` 스킬·에이전트(네이티브 앱 Google Test)**: SDK의 `gtest` 템플릿으로 gtest 프로젝트를 만들고 `Test` 빌드 유형으로 빌드한 뒤 에뮬레이터나 디바이스에 설치·실행하고 gtest 출력을 수집. 테스트 앱이 실행 직후 종료되는 것은 정상이며 크래시로 보고하지 않음. 기존 러너를 사용하므로 새 CLI 명령은 없음
- **`tizen-guide` 스킬(공개 가이드 기반 사용법 안내)**: "인증서 만드는 방법 알려줘", "TV 에뮬레이터 가이드 어디 있어?" 같은 질문에 저장소 `llms.txt`가 색인한 사용자 가이드만 근거로 답하고 참고한 문서 링크를 제시. 가이드에 없는 내용은 없다고 알림. GitHub에서 가이드를 읽으므로 어느 작업 폴더에서나 동작하며, 실제 실행 요청은 해당 스킬이 처리
- **`--default` 에뮬레이터 생성**: `create --default --platform <image>`로 SDK 자체의 기본 에뮬레이터를 정식 이름으로 생성(예: `tizen-10.0-x86_64` → `T-10.0-x86_64`). 네이티브 Emulator Manager와 Tizen VS Code 확장이 쓰는 이름과 같음. `tizen-download-emulator-package`와 `tizen-tv-sdk-install`은 설치한 플랫폼의 기본 에뮬레이터가 없으면 만들어 줌

### 수정 사항
- **`TIZEN_SDK_PATH`가 설정된 SDK 경로를 따름**: 러너는 SDK 위치를 `~/.tizen.sdk.path.config`에서만 읽기 때문에, 이전 설치가 남긴 `TIZEN_SDK_PATH`가 셸과 직접 입력한 `sdb`를 다른 SDK로 가리키던 문제를 수정. `sdk-init`과 SDK 설치 스크립트가 `TIZEN_SDK_PATH`를 설정된 경로로 맞춤. Windows는 사용자 환경변수와 사용자 `Path`의 이전 SDK `bin`·`tools` 항목을 바꾸며 `%VAR%` 항목과 한글 폴더 이름은 그대로 유지. Linux·macOS는 셸 프로필에 있는 `export TIZEN_SDK_PATH=` 줄을 고침. 이미 열린 셸은 이전 값을 유지하므로 새 터미널을 열어야 함
- **`tizen-ecp` 배터리 명령이 `ecp-cli` 문법을 따름**: "배터리 레벨을 50으로 설정해줘"가 "Not supported commands."로 실패하지 않고 `battery level 50`으로 실행되며, `help battery`가 배터리 명령을 보여 줌
- `tizen-sdk --doctor`가 Node.js `DEP0190` 경고를 더 이상 출력하지 않음

---

## v1.7.0 변경 사항 (2026-11-20)

tizen-agent-skills v1.7.0은 `tizen-sdk-skills` 1.10.0과 `tizen-action-skills` 1.0.0을 포함하는 열한 번째 통합 릴리스입니다. Claude Code, Codex CLI, Cline이 서로의 Tizen 작업을 이어받을 수 있게 하는 `tizen-handoff` 스킬을 추가하고, 연결된 디바이스 전체 목록을 보여 주며, 저장소를 clone하지 않고 플러그인과 독립 실행형 CLI를 설치할 수 있게 하고, Apple Silicon Mac용 네이티브 로그 분석기를 포함했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.9.0 → 1.10.0으로 상향
- Tizen AI Extension(vsix) 1.10.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.10.0.zip` 동반 릴리스
- 스킬 30개. 독립 실행형 CLI 명령은 36개(이전 문서의 35개는 오기)

### 추가
- **`tizen-handoff` 스킬과 자동 인수인계 노트**: 프로젝트마다 프로젝트 밖의 `~/.tizen-sdk-skills/handoff/<project>-<id>/`에 Markdown 노트 폴더를 만들므로 `.wgt`에 포함되거나 git에 나타나지 않음. 러너가 빌드, 설치, 에뮬레이터·디바이스 동작, 파일 전송, 스크린샷, 로그 수집, 디버깅, SDK·플랫폼·패키지·인증서 변경을 자동으로 기록하며, list·check 같은 읽기 전용 호출은 제외. 에이전트는 작업과 진행 상황을 `STATE.md`에, 결정 사항을 `DECISIONS.md`에 기록. 직전 기록이 다른 에이전트의 것이면 엔벨로프에 먼저 읽을 폴더를 알려 주는 `Handoff notes:` 경고가 붙음. 인증서 명령은 동작과 상태만 기록하며, 노트 기록 실패는 엔벨로프와 종료 코드에 영향을 주지 않음. `TIZEN_HANDOFF=0`으로 기록 끄기, `TIZEN_HANDOFF=existing`으로 노트가 이미 있는 프로젝트만 기록, `TIZEN_HANDOFF_HOME`으로 노트 폴더 위치 변경
- **`device-manager --action list`로 연결된 디바이스 전체 표시**: `sdb devices`가 보고하는 모든 디바이스를 시리얼, 상태(`device`, `offline`, `locked`, `unauthorized` 또는 `no permissions` 같은 기타 sdb 상태), 유형(`emulator`, `usb`, `remote`)과 함께 `device_count`, `online_count`로 표시. 디바이스가 없으면 `device_not_found`가 아니라 경고와 함께 성공으로 보고. 기본 액션은 계속 디바이스 하나를 반환
- **clone 없이 설치**: `common/setup/setup-remote.sh`(`.ps1`, `.bat`)는 GitHub에서 소스를 내려받아 일반 셋업을 실행하고 성공하면 다운로드를 삭제. `common/setup/setup-tizen-sdk.sh`(`.ps1`, `.bat`)는 릴리스의 `tizen-sdk-v<version>.zip`으로 독립 실행형 `tizen-sdk` CLI를 설치. [설치 문서](install.md#install-without-cloning) 참고
- **`sdk-install`의 `--path <dir>`**: 사전 확인이 설정된 SDK 경로 대신 `<dir>`을 검사하고 설치 프로그램도 그 경로에 설치하며, 엔벨로프의 재실행 안내에도 옵션이 그대로 포함됨. `--repo-url`과 함께 사용 가능
- **`tizen-dlog-analyzer`의 `--full`**: 분석기는 에이전트의 컨텍스트를 보호하려고 출력 텍스트를 제한함. `--full`은 `error-analyze`, `app-log`, `search`, `investigate`, `kernel analyze`(각 `--file` 모드 포함)에서 제한을 해제하며, 에이전트는 사용자가 전체 출력을 요청할 때만 사용

### 변경
- **SDK 설치 사전 확인이 설치 드라이브의 여유 공간을 측정**: 홈 드라이브 대신 설치 경로의 드라이브를 검사하므로 다른 드라이브의 SDK 경로도 올바르게 확인
- **번들 로그 분석기를 0.3.0으로 갱신하고 Apple Silicon에서 네이티브 실행**: macOS 바이너리를 CPU 아키텍처에 따라 선택. 네이티브 빌드가 없으면 Intel 빌드를 Rosetta로 실행하며, 모든 결과에 대체 실행을 알리는 경고가 붙음

### 수정 사항
- 모든 디바이스 명령이 `device-manager list`와 같은 규칙으로 `sdb devices`를 읽음. `target device not found` 같은 메시지를 `target`이라는 디바이스로 오인하지 않고, `no permissions` 같은 상태의 디바이스를 누락하지 않음. sdb의 `error:` 줄은 "디바이스 없음" 대신 `io_error`로 보고하고, 셸에 안전하지 않은 시리얼은 선택하지 않으며, Samsung DUID 조회가 상태 대신 디바이스 이름을 반환

---

## v1.6.0 변경 사항 (2026-11-16)

tizen-agent-skills v1.6.0은 `tizen-sdk-skills` 1.9.0과 `tizen-action-skills` 1.0.0을 포함하는 열 번째 통합 릴리스입니다. 새 스킬은 없으며, 모든 호스트에 플러그인을 한 번에 설치하는 스크립트를 추가하고, Gemini CLI가 Codex CLI와 스킬 폴더를 함께 쓰도록 바꾸고, Gemini CLI와 Cline에서 스킬·에이전트가 로드되지 않던 문제를 수정했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.8.0 → 1.9.0으로 상향
- Tizen AI Extension(vsix) 1.9.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.9.0.zip` 동반 릴리스

### 추가
- **`setup-all`로 모든 호스트에 한 번에 설치**: `common/setup/setup-all.sh`(`.ps1`, `.bat`)가 Claude Code, Cline, Codex CLI, Gemini CLI 순서로 같은 옵션(`--repo`, `--skip-validation`, `--no-restart`)을 주어 셋업을 실행. 한 호스트가 실패해도 나머지는 계속 진행하고, 끝에 실패한 호스트를 요약하며 하나라도 실패하면 종료 코드 `1`

### 변경
- **Gemini CLI 스킬을 `~/.agents/skills`에 설치**: Gemini CLI는 `~/.gemini/skills`와 `~/.agents/skills`를 모두 읽고 Codex CLI 셋업은 이미 `~/.agents/skills`에 설치하므로, 두 호스트를 모두 설치하면 스킬마다 두 번 발견되어 `Skill conflict detected` 경고가 나왔음. 이제 Gemini 셋업도 `~/.agents/skills`에 설치하고, `~/.gemini/skills`에서는 이 플러그인의 스킬 폴더만 삭제(다른 폴더는 유지). Gemini CLI 0.28.0 미만은 `~/.agents/skills`를 읽지 않으므로 계속 `~/.gemini/skills`에 설치. Gemini CLI 버전을 읽을 수 없으면 `~/.agents/skills`에 설치하되 기존 사본은 남기고 경고. Codex CLI와 Gemini CLI가 스킬 한 벌을 함께 쓰므로, 둘 중 하나를 제거하기 전에 [설치 문서](install.md#update-or-remove)를 참고
- **에이전트 변환이 잘못된 이름·설명에서 오류로 중단**: Gemini CLI나 Codex CLI용 에이전트 변환이 `name`·`description`이 없거나 비어 있거나, `"C:\Tizen"`처럼 YAML이 거부하는 이스케이프가 든 큰따옴표 값이면 파일 이름과 함께 오류로 중단

### 수정 사항
- Gemini CLI가 변환된 에이전트를 모두 다시 로드. `": "`가 든 설명이 YAML 매핑으로 해석되어 에이전트 로드에 실패했으며, 이제 `name`과 `description`을 YAML 작은따옴표 문자열로 기록
- Cline이 `tizen-device-manager` 스킬을 다시 표시. 같은 `": "` 때문에 frontmatter가 잘못된 YAML이 되어 Cline이 오류 없이 스킬을 누락했음. 모든 스킬·에이전트 frontmatter가 엄격한 YAML인지 확인하는 테스트 추가
- Gemini CLI가 스킬의 러너 탐색을 "Command injection detected"로 차단하지 않음. Gemini CLI는 `$(...)`, 백틱, `<(...)`가 든 셸 명령을 거부하는데 모든 Bash 탐색이 `$(...)`를 사용했음. 이제 셸 내장 기능만으로 탐색하며, 순서(이 호스트의 캐시 → `~/.claude` → `~/.cline` → `~/.codex` → `~/.gemini`)는 동일

---

## v1.5.0 변경 사항 (2026-11-14)

tizen-agent-skills v1.5.0은 `tizen-sdk-skills` 1.8.0과 `tizen-action-skills` 1.0.0을 포함하는 아홉 번째 통합 릴리스입니다. 새 스킬은 없으며, Apple Silicon Mac에서 TV 에뮬레이터를 부팅하고, 원격 디바이스 검색이 사용자 자신의 디바이스만 탐색할 수 있게 하며, 설치 인계와 GBS 누락을 전용 상태로 보고하고, GBS 빌드·TV SDK ZIP 설치·macOS 설치 스크립트 문제를 수정했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.7.0 → 1.8.0으로 상향
- Tizen AI Extension(vsix) 1.8.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.8.0.zip` 동반 릴리스

### 추가
- **Apple Silicon Mac에서 TV 에뮬레이터 실행**: 이미지 버전 3.0 이상은 Intel 전용인 HAXM이 필요해 `em-cli`로는 ARM Mac에서 TV(`tv-samsung`) VM을 부팅할 수 없음. macOS arm64에서 TV VM의 `launch`, `create --launch`는 플랫폼의 emulator-v2(QEMU 9.x + VirGL)로 실행하며, 러너가 디스크를 v2 기본 이미지로 리베이스하고, VM의 해상도·스킨·RAM으로 실행 설정을 작성하고, v2 바이너리의 실행 권한을 복원한 뒤 평소처럼 `sdb` 연결을 대기. 엔벨로프는 `launch_method: "emulator-v2"`를 보고. 기존 VM 디스크 재생성과 macOS 격리 해제는 사용자 동의가 필요하며, 동의가 없으면 아무것도 바꾸지 않고 `--rebase-disk` 또는 `--clear-quarantine`으로 다시 실행할 명령과 함께 `user_input_required`를 반환. `TIZEN_TV_V2_LAUNCH=off`로 `em-cli` 유지 가능. M2 MacBook Pro의 Tizen 10.0에서 검증
- **`remote-device scan --connected-only`, `--saved-only`**: 기본 `scan`은 로컬 /24 서브넷의 모든 주소를 탐색해 다른 사람의 디바이스를 포함한 모든 개발자 모드 Tizen 디바이스를 보고함. `--connected-only`는 `sdb devices`에 표시된 원격 디바이스만, `--saved-only`는 북마크 목록만 탐색하며, 함께 쓰면 둘 다 탐색. 그 외 주소에는 접근하지 않음. `tizen-cli`에도 같은 두 옵션 추가

### 변경
- **사전 확인 후 설치 인계는 `status: "needs_action"`으로 보고**: 사전 확인을 통과하고 설치 프로그램 실행만 남은 경우(SDK, TV SDK, 사용자 지정 저장소, 에뮬레이터, 플랫폼, 모바일 플랫폼, 루트스트랩), 엔벨로프가 `failure`/`execution_error` 대신 새 `install_required` 카테고리(`TIZEN_SDK_PRECHECK_E001`)와 함께 `needs_action`을 보고. `errors[]`, `suggested_fix` 형식과 종료 코드 `1`은 동일
- **GBS가 없는 Platform 빌드는 `gbs_not_found`로 보고**(`TIZEN_SDK_BUILD_E002`): 일반적인 `build_failed` 대신 보고하며, `suggested_fix.command`가 Tizen 도구 apt 저장소를 추가하고 `gbs`를 설치
- **앱 실행 실패나 즉시 종료 시 `tizen-dlog-analyzer` 안내**: `install-app --run`이 앱을 실행하지 못하거나 앱이 시작 직후 종료되면(`app_running: false`) 엔벨로프 경고에 `tizen-dlog-analyzer`와 시작 흐름이 표시되고, 에이전트가 요청 없이도 로그 분석을 제안. `sdb-helper` 실행 실패에도 같은 안내 추가
- **`list-templates`가 네이티브 `BasicUI` 템플릿을 더 이상 표시하지 않음**: 에이전트가 제안하지 않으며, `create-project --type native --template BasicUI`처럼 이름을 지정하면 여전히 생성 가능

### 수정 사항
- 사용자 지정 `buildroot`를 쓰는 GBS 빌드가 "Package file not found"로 실패하던 문제 수정. RPM 검색 순서: `gbs build`가 출력한 로컬 저장소 → GBS 방식으로 해석한 빌드 루트 → `~/GBS-ROOT`. 소스 RPM은 빌드 결과물로 보고하지 않음
- `build/tizen/CMakeLists.txt`처럼 `CMakeLists.txt`가 루트에서 세 단계 아래까지 있는 Platform 프로젝트를 "Not a valid Tizen project"로 거부하지 않고 인식
- Apple Silicon Mac에서 Intel Homebrew bash가 Rosetta로 실행될 때 TV 에뮬레이터 생성이 `TIZEN_SDK_EMULATOR_E003`(HAXM)으로 실패하던 문제 수정
- `tizen-tv-sdk-install-from-zip`이 `TV-SAMSUNG-Public_10.0.0_macos-64.zip` 같은 현재 번들 이름에서 TV 버전을 다시 인식
- Linux·macOS에서 ZIP 설치 후 TV 에뮬레이터 바이너리의 실행 권한이 유지되어 `Permission denied`로 실행에 실패하지 않음
- macOS 기본 bash 3.2에서 설치 스크립트가 `declare: -A: invalid option`으로 멈추던 문제 수정. `PATH` 또는 Homebrew 경로의 bash 4 이상으로 다시 실행하며, 없으면 설치 전에 멈추고 `brew install bash`를 안내
- macOS에서 UTF-8 BOM이 있는 플랫폼 설치 기록을 올바르게 읽음
- `sdb-helper`가 한국어 디바이스 목록 요청과 `sdb devices`를 `Could not match request`로 실패하지 않고 `tizen-device-manager`로 넘기며, 여러 줄 요청을 한 줄 요청과 같게 분류

---

## v1.4.0 변경 사항 (2026-11-03)

tizen-agent-skills v1.4.0은 `tizen-sdk-skills` 1.7.0과 `tizen-action-skills` 1.0.0을 포함하는 여덟 번째 통합 릴리스입니다. 새 스킬은 없으며, Node.js 요구 버전을 22로 올리고, 사용자가 실제로 설치한 플랫폼을 보고하며, 서로 다른 버전의 TV SDK ZIP을 함께 설치할 수 있게 하고, 플랫폼 보고와 인증서 비밀번호 저장소 문제를 수정했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.6.1 → 1.7.0으로 상향
- Tizen AI Extension(vsix) 1.7.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.7.0.zip` 동반 릴리스

### 변경
- **Node.js 22 이상 필수**(Node.js 20은 2026-04-30에 지원 종료). `check-node`, `sdk-install` 사전 확인, `tizen-sdk doctor`가 하나의 검사를 공유: 22 이상은 통과, 18–21은 업그레이드 경고와 함께 실행, 18 미만은 `node_version_unsupported`(`TIZEN_SDK_ENV_E003`)로 실패
- Node.js 설치 안내는 실행 중인 Node.js의 설치 방식(nvm, nvm-windows, fnm, volta, Windows 설치 프로그램, Homebrew)을 알 때만 명령을 제시하며, Linux 시스템 Node.js 등 그 외에는 nodejs.org 다운로드 페이지 링크를 제공
- `sdk-install`, `sdk-install-custom-repo`, `platform-install --list`가 모든 `platforms/tizen-X.Y` 폴더 대신 `<sdk>/.platform-installed`에 기록된, 사용자가 설치한 플랫폼을 보고. 항목 이름은 `Tizen SDK X.Y`이며 프로필을 함께 표시하므로, TV 확장이 함께 설치하는 이전 버전의 `tv` 폴더가 설치된 버전으로 보고되지 않음
- 서로 다른 버전의 TV SDK ZIP을 `--force` 없이 함께 설치 가능. 새 `--tv-version <X.Y>` 옵션(PowerShell은 `-TvVersion`)으로 ZIP의 TV 버전 지정
- Cline이 Ask 또는 Plan 모드일 때 실행할 명령을 사용자에게 넘기지 않고 Act 모드로 전환하도록 요청

### 수정 사항
- `sdk-install --tizen-version 9.0`, `platform-install --platform-version 9.0`이 TV 확장의 `tv`, `tv-samsung` 폴더만 있는 경우 "이미 설치됨"으로 응답하던 문제 수정
- `sdk-install`이 최신 버전 하나만 담은 `Tizen Platforms (N)` 항목 대신 버전별 `Tizen Platform X.Y` 항목을 상태 및 프로필과 함께 보고
- 심볼릭 링크 또는 Windows 정션인 플랫폼·프로필 디렉터리를 설치된 것으로 인식하고, bash 설치 스크립트가 대소문자를 구분하는 파일 시스템에서 `Tizen-X.Y` 디렉터리를 찾음
- 백그라운드 설치 후 에이전트가 같은 버전으로 `sdk-install` 사전 확인을 다시 실행하므로, 누락된 플랫폼 버전은 `platform-install` 해결 방법과 함께 보고됨
- Samsung 인증서 비밀번호 저장소: macOS에서 `security`의 경고가 성공한 저장을 실패로 처리하지 않음, 빈 비밀번호는 모든 플랫폼에서 실패, 앞뒤 공백 유지, Linux `secret-tool`의 비 ASCII 문자 유지, Windows에서 읽은 비밀번호 끝에 `\r`이 붙지 않음, NUL 문자가 포함된 비밀번호는 내용을 노출하지 않고 거부

---

## v1.3.1 변경 사항 (2026-10-26)

tizen-agent-skills v1.3.1은 `tizen-sdk-skills` 1.6.1과 `tizen-action-skills` 1.0.0을 포함하는 일곱 번째 통합 릴리스(패치 릴리스)입니다. 새 스킬은 없으며, HTTPS를 재서명하는 프록시 환경과 느린 머신에서도 새 릴리스 알림이 동작하도록 수정하고, 업데이트 확인 실패 원인을 기록하며, 번들된 DLog Analyzer를 갱신하고, 한 페이지 빠른 가이드를 추가했습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.6.0 → 1.6.1로 상향
- Tizen AI Extension(vsix) 1.6.1 및 독립 실행형 CLI 번들 `tizen-sdk-v1.6.1.zip` 동반 릴리스

### 추가
- 한 페이지 빠른 가이드([한국어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.ko.md), [영어](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md); 1.14.0부터 플러그인 README) 추가. 플러그인 기능, 36개 명령을 포함한 개발 흐름, 호스트별 설정, 자주 발생하는 문제, 주요 위치를 요약해 새 사용자가 전체 README를 먼저 읽지 않아도 됨

### 변경
- 번들된 Linux, Windows, macOS용 DLog Analyzer 바이너리를 0.2.9a0으로 갱신. 모든 모드에서 `exception-detect --category` 값을 검증하고, `tls-trust` 프로브가 해시 이름 인증서와 번들 파일을 포함한 Tizen 신뢰 저장소를 찾음
- 업데이트 확인 캐시(`~/.tizen.agent.update.json`)에 확인 및 알림 시각을 현지 시간으로 기록한 `checkedAtText`, `notifiedAtText`를 추가해 사람이 읽기 쉽게 함
- 업데이트 확인 실패 시 캐시에 `error` 코드(예: `UNABLE_TO_VERIFY_LEAF_SIGNATURE`, `TIMEOUT`, `HTTP_404`, `PROXY_NEEDS_NODE_22_21`)를 기록하며, 다음 성공 시 지움. README에 각 코드를 설명하는 _No update notice_ 문제 해결 항목 추가

### 수정 사항
- OS는 신뢰하지만 Node.js는 신뢰하지 않는 루트 인증서로 HTTPS를 재서명하는 사내 프록시 환경에서 카탈로그 조회가 실패해 알림이 표시되지 않던 문제 수정. 프록시 재실행이 해당 요청에 한해 OS 인증서 저장소를 신뢰(`--use-system-ca`)하며 사용자 환경은 변경하지 않음. 프록시가 없는 환경에서는 `NODE_USE_SYSTEM_CA=1` 또는 `NODE_EXTRA_CA_CERTS`로 해결
- 프록시 재실행 제한 시간이 4초여서 실시간 바이러스 검사를 사용하는 Windows 머신에서 두 번째 `node` 프로세스가 시작되기에 부족하던 문제 수정. 제한 시간을 13초로 늘림
- 업데이트 확인용 `SessionStart` 훅이 5초 타임아웃으로 등록되어 느린 머신에서 캐시를 쓰기 전에 종료되고 알림이 표시되지 않던 문제 수정. 모든 호스트에서 타임아웃을 20초로 늘렸으며, 훅은 작업이 끝나는 즉시 종료됨. 등록된 항목을 갱신하려면 설치 스크립트를 다시 실행

### 내부 개선
- 저장소의 PR 리뷰 스킬에 단일 기준 절차를 가리키는 Codex 및 Cline 진입점을 추가하고, 모든 리뷰 코멘트 끝에 작성한 모델을 밝히는 줄을 추가

---

## v1.3.0 변경 사항 (2026-10-25)

tizen-agent-skills v1.3.0은 `tizen-sdk-skills` 1.6.0과 `tizen-action-skills` 1.0.0을 포함하는 여섯 번째 통합 릴리스입니다. 새 스킬은 없으며, 새 릴리스가 나오면 세션 시작 시 사용자에게 알려 주는 기능이 추가되었습니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.5.0 → 1.6.0으로 상향
- Tizen AI Extension(vsix) 1.6.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.6.0.zip` 동반 릴리스

### 세션 시작 시 새 릴리스 알림
- 설치 스크립트가 모든 호스트에 세션 시작 훅을 등록(Claude Code, Codex CLI, Gemini CLI는 `SessionStart`, Cline은 `TaskStart`). 설치된 플러그인 버전을 GitHub `main` 브랜치의 `.claude-plugin/marketplace.json`과 비교해 더 새 버전이 있으면 한 줄 알림을 표시. 훅 출력이 UI에 표시되지 않는 환경(Visual Studio Code용 Claude Code 확장, Cline)에서는 어시스턴트가 첫 응답에서 알림을 전달
- 카탈로그는 하루에 최대 한 번 조회하고(`~/.tizen.agent.update.json`에 캐시, 타임아웃 3초), 같은 알림도 하루에 최대 한 번 표시. 실패 시 아무것도 출력하지 않으며 4시간 후 재시도
- `HTTPS_PROXY` 환경에서는 Node.js 내장 프록시 지원(Node.js 22.21 이상 또는 24 이상)을 사용하며, 이전 버전의 Node.js에서는 확인을 건너뜀
- Visual Studio Code 확장은 이 확인을 등록하지 않지만, 확장 제거 시 `SessionStart` 항목과 Cline `TaskStart` 어댑터도 함께 제거

---

## v1.2.0 변경 사항 (2026-10-25)

tizen-agent-skills v1.2.0은 `tizen-sdk-skills` 1.5.0과 `tizen-action-skills` 1.0.0을 포함하는 다섯 번째 통합 릴리스입니다. 새 스킬은 없으며, 여러 Tizen 플랫폼 버전을 나란히 관리할 수 있게 되었고, Wayland/HWC 타겟용 스크린샷 폴백과 dlog-analyzer `crash-report` 액션이 추가되었으며, SDK·TV SDK·플랫폼 설치 관련 수정이 포함됩니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.4.5 → 1.5.0으로 상향
- Tizen AI Extension(vsix) 1.5.0 및 독립 실행형 CLI 번들 `tizen-sdk-v1.5.0.zip` 동반 릴리스

### 여러 플랫폼 버전 관리
- `platform-install --list`(tizen-cli `platform-list`, 새 읽기 전용 명령)가 각 `platforms/tizen-X.Y`를 `installed`, `incomplete`(완료되지 않은 `platform-install`), `not_installed`로 보고하며, 프로필과 에뮬레이터 이미지, 가장 높은 설치 버전을 함께 표시
- `create`와 `list-templates`가 `--platform-version <X.Y>`를 지원. 설치되지 않은 버전은 `platform_version_not_found`로 실패하며 `platform-install` 명령을 안내. 옵션이 없으면 가장 높은 설치 플랫폼을 사용. 기존에는 공유 `common` 데이터만 있는 버전을 선택할 수 있었음
- `--type tv`에서 버전을 지정하면 해당 `tv-samsung-X.Y` 프로필도 선택하며, 그 TV 확장이 없으면 TV 확장이 있는 버전을 안내하며 실패

### Wayland/HWC 타겟용 스크린샷 폴백
- DA 가전처럼 HWC가 UI를 오버레이 플레인에 올려 디바이스 덤프가 검은 화면으로 나오던 타겟에서, `enlightenment_info` 단계가 `winfo`로 배포된 클라이언트도 찾고 단색 덤프는 HWC를 끈 상태로 한 번 재시도한 뒤 HWC를 복원
- 모든 디바이스 측 방법 이후에 호스트 측 VNC 폴백이 실행됨. sdb로 디바이스의 5900 포트를 포워딩하거나 `TIZEN_VNC_SERVER`를 사용하며, 클라이언트는 모든 호스트의 vncdotool 또는 Linux의 `vncsnapshot`. 스크립트 타임아웃이 60초에서 90초로 늘었고, 엔벨로프 경고가 설치할 항목이나 VNC 연결 실패 원인을 안내

### dlog-analyzer 크래시 리포트
- 새 `crash-report` 액션이 `/opt/usr/share/crash/dump`, `/run/crash/dump`, `--dump-dir`의 crash-worker 덤프를 조회하고 앱 ID 또는 프로세스 이름(`--process`)으로 매칭하므로, 앱 ID가 없는 시스템 데몬도 다룰 수 있음. 최신 덤프(`--limit`, 기본값 3)의 시그널, 실행 파일, 콜 스택을 반환하고 `.info` 리포트와 함께 묶인 dlog를 저장하며 해당 `error-analyze` 호출을 제시. 읽을 수 있는 덤프 디렉터리가 없으면 `permission_denied`로 실패하며 `root on`을 안내

### 수정 사항
- `create`, `list-templates --type tv --platform-version X.Y`의 TV 안내가 `tizen-tv-sdk-install`과 `tizen-tv-sdk-install-from-zip`을 모두 제시하므로, 온라인 저장소에 없는 버전의 TV 확장도 ZIP으로 설치 가능. TV SDK가 이미 설치로 표시된 경우 `--force`를 추가
- 플랫폼 버전은 `platforms/tizen-X.Y`에 실제 플랫폼 콘텐츠가 있고 진행 중 마커가 남아 있지 않을 때만 설치된 것으로 판정. `tizen-platform-install`이 이미 있는 버전을 다시 내려받지 않고, `--force`가 다른 버전의 기록을 지우지 않으며, 실패한 실행은 완료로 간주되지 않고 이어서 재개됨
- Cline에서 TV SDK 설치가 동작: 스킬이 사용하던 `--detach`, `--status` 옵션을 설치 프로그램에 추가하고, Cline 실행 명령이 `--force`(Windows에서는 `-ZipPath`도)를 유지하며, Linux 폴러가 실행 중인 설치가 없을 때 `STATUS=running`을 보고하지 않고, Windows 분리 실행이 공백이 포함된 경로를 따옴표로 감쌈
- `--force` / `-Force`가 매니페스트가 있는 패키지를 모두 건너뛰지 않고 설치된 SDK를 실제로 재설치하므로, 새 패키지와 `--repo-url` 전환이 반영됨. 중간에 실패한 강제 실행은 더 이상 설치 완료로 보고되지 않음
- SDK 및 TV SDK 설치 스킬이 Cline 설치 실패를 포함한 모든 완료 경로에서 결과 엔벨로프를 보고

---

## v1.1.2 변경 사항 (2026-10-21)

tizen-agent-skills v1.1.2는 `tizen-sdk-skills` 1.4.5와 `tizen-action-skills` 1.0.0을 포함하는 네 번째 통합 릴리스입니다. 새 스킬은 없으며, 명령 가드 훅이 Tizen 작업으로 범위가 한정되고, Platform(GBS) 빌드가 ARM 디바이스를 겨냥할 수 있게 되었으며, 에뮬레이터·디버그·설치 관련 수정이 포함됩니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.4.4 → 1.4.5로 상향
- Tizen AI Extension(vsix) 1.4.5 및 독립 실행형 CLI 번들 `tizen-sdk-v1.4.5.zip` 동반 릴리스

### 명령 가드 훅
- 훅이 Tizen 작업으로 범위가 한정됨: Tizen 도구 규칙(tz 플래그, sdb 경로, gdbserver, em-cli, dlog 프로브, 타이머 대기)은 플러그인을 통해 SDK가 구성된 경우(`~/.tizen.sdk.path.config` 존재)에만 적용. 해당 파일이 없는 프로젝트에서는 호스트 셸 문법 규칙만 유지되므로 `which sdb`, `tizen version` 같은 일반 환경 확인이 더 이상 차단되지 않음
- Tizen Studio의 `tizen` CLI와 sdb 위치 확인(`which` / `where` / `Get-Command sdb`)을 더 이상 금지하지 않음
- 직접 입력한 sdb는 구성된 SDK의 `tools/sdb`여야 함. 다른 디렉터리의 sdb(두 번째 SDK 설치본, `tools/tizen-core/`, 복사본)는 구성된 경로와 `tizen-sdk-init`을 안내하는 메시지와 함께 거부

### Platform(GBS) 빌드
- `tizen-build-project`가 ARM 디바이스를 대상으로 할 수 있음. 요청을 `--arch x86_64`(에뮬레이터), `armv7l`(32비트 ARM), `aarch64`(64비트 ARM)로 매핑하고, 아키텍처가 지정되지 않은 디바이스 빌드에서는 묻는 흐름 추가. 디바이스의 `uname -m`과 `/usr/lib64` 존재 여부로 아키텍처를 판별. 기존에는 Platform 빌드가 항상 에뮬레이터 전용 x86_64 RPM을 생성

### 수정 사항
- `launch-emulator --timeout 0`이 실패 대신 300초 대기하던 문제 수정. `--timeout`이 없을 때만 300초 기본값을 사용하며, `0`은 1–540 범위 밖 값처럼 `invalid_parameters`로 거부
- `emulator-manager modify --size`가 `--platform` 없이 호출될 때 잘못된 템플릿 목록으로 크기를 해석하던 문제 수정. 이제 `list-vm --detail`로 VM의 플랫폼을 조회해 해당 플랫폼의 템플릿을 사용
- `tizen-gdb-debug`가 빈 `GDB init file:` 마커를 받아들이던 문제 수정. 빈 마커는 더 이상 성공으로 보고하지 않음
- `tizen-dotnet-debug`가 "package … not found" 출력을 모두 netcoredbg 누락으로 분류하던 문제 수정. netcoredbg 관련 출력만 해당 방식으로 분류
- `tizen-playwright-test`의 `--port`, `--setup-timeout`, `--timeout`이 `9222abc`, `1.9`, `30s` 같은 부분 숫자를 받아들이던 문제 수정. 이제 정수만 허용
- `tizen-install-app`, `tizen-playwright-test`, 프로젝트 생성·삭제·빌드·템플릿 조회, 삼성 인증서 플로우의 초기 검증 실패 시 `duration_ms`가 호출 시점부터 측정되도록 수정

### 내부 개선
- 에뮬레이터, 디버그, install-app, playwright-test, dlog-analyzer, sdb-helper, 삼성 인증서 모듈을 모듈 전용 헬퍼로 분리해 순환 복잡도를 낮춤. 동작 변화 없음: 내보내는 API, 엔벨로프, 메시지, 오류 코드는 모두 동일
- 저장소에 PR 검사(`check-pr.js`)와 이를 활용해 `tizen-sdk-skills` PR을 리뷰하는 에이전트 스킬이 추가됨

---

## v1.1.1 변경 사항 (2026-10-18)

tizen-agent-skills v1.1.1은 `tizen-sdk-skills` 1.4.4와 `tizen-action-skills` 1.0.0을 포함하는 세 번째 통합 릴리스입니다. 새 스킬은 없으며, 기존 스킬의 기능 추가와 라우팅 및 에뮬레이터 관련 수정이 포함됩니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.4.3 → 1.4.4로 상향
- Tizen AI Extension(vsix) 1.4.4 및 독립 실행형 CLI 번들 `tizen-sdk-v1.4.4.zip` 동반 릴리스

### tizen-dlog-analyzer
- 러너가 번들된 v0.2.8a0 분석기 바이너리의 기능 세트를 제공 (바이너리 자체는 v1.1.0과 동일)
- 새 `rules` 액션: `rules list` / `rules show <id>` / `rules validate [path]` / `rules test <fixture.json>`으로 내장 분석 규칙 24개를 읽기 전용으로 조회. `--rules-dir <path>`로 사용자 규칙 YAML 추가 로드
- `investigate`에 v0.2.8a0 옵션 추가 (`--rules-dir`, `--parallel`, `--max-workers`, `--deduplicate`, `--similarity-threshold`, `--allow-heavy`, `--no-noise-filter`, `--fuzzy-symptoms`, `--symptom-map`). 결과에 순위가 매겨진 `conclusions`(신뢰도, 역할, 근거, 수정), `ruled_out`, `unexplained`, `consent_needed`, `redaction_summary` 포함
- `probe run`에 앱 범위를 지정하는 `--app-id`와 사용자 동의 시에만 네트워크 프로브를 실행하는 `--allow-network-probe` 옵션 추가
- 기존 캡처 파일을 오프라인으로 분석하는 파일 모드 지원
- 분석 보고서 템플릿의 근본 원인 항목에 `Confidence`/`Role` 필드, `Ruled Out` 및 `Unexplained Anomalies` 섹션 추가
- 새 가드 규칙이 `sdb shell`에서 직접 입력한 `openssl s_client` / `curl` / `wget`을 거부하고, 동의 기반 `--allow-network-probe` 옵션을 안내

### 에뮬레이터 관리
- "사용 가능한 에뮬레이터 목록" 같은 요청이 `tizen-create-emulator`의 `list-vm --detail`로 라우팅되어, 어시스턴트가 VM을 직접 찾아 나서지 않음. 새 가드 규칙이 `em-cli` 직접 실행과 에뮬레이터 VM 디렉터리에 대한 `ls` / `find` / `Get-ChildItem`을 차단
- `list-vm --detail`이 플랫폼 이미지 이름에서 파생한 각 VM의 `profile`을 보고 (`tizen-*` → `tizen`, `tv-*` → `tv`). `tizen-10.0-x86_64` VM이 더 이상 Mobile 에뮬레이터로 표시되지 않음
- VM 이름을 지정하지 않으면 `tizen-launch-emulator`가 플랫폼 버전을 구간별로 비교하고 프로필로 필터링하여, `10.0`이 `9.0`보다 우선 선택되고 `tizen` 요청이 TV 이미지를 고르지 않음
- WSL용 에뮬레이터 홈 화면 복구가 헤드리스 Linux 호스트에도 적용됨

### 러너 탐색
- 모든 SKILL.md의 CLI 러너 탐색 섹션에 `node` 줄을 그대로 실행하라는 안내 추가

### 테스트 러너
- 플러그인 테스트 러너가 `PATH`의 전역 설치 `tizen-cli`/`tizen-sdk` 바이너리(오래된 설치일 수 있음)를 찾지 않고 항상 로컬로 빌드한 `tizen-sdk` 런처를 실행

---

## v1.1.0 변경 사항 (2026-10-14)

tizen-agent-skills v1.1.0은 `tizen-sdk-skills` 1.4.3과 `tizen-action-skills` 1.0.0을 포함하는 두 번째 통합 릴리스입니다. 새 스킬은 없으며, 아래 수정 및 개선이 포함됩니다.

### tizen-sdk-skills 플러그인
- 플러그인 버전 1.4.2 → 1.4.3으로 상향
- Tizen AI Extension(vsix) 1.4.3 동반 릴리스

### tizen-dlog-analyzer
- 번들 분석기 바이너리를 v0.2.8a0으로 갱신 (Linux / Windows / macOS)

### PowerShell 러너 탐색 개선
- 모든 SKILL.md의 PowerShell 러너 탐색 블록에 `FullName` 2차 정렬 키 추가: `powershell -Command "..."` 로 감싸서 실행할 때 외부 셸이 `$_` 를 빈 문자열로 전개하여 `[version]` 정렬이 무효화되는 문제를 완화
- 같은 자릿수 버전(1.4.0 vs 1.4.2)에서는 올바른 최신 버전을 선택하지만, 자릿수가 다른 버전(1.4.2 vs 1.4.10)에서는 더 낮은 버전을 고를 수 있으므로 래퍼 감싸기 사용은 여전히 권장하지 않음
- 가드 규칙에 이 완화책의 한계를 명시

### 리포지토리 문서
- AI 코딩 에이전트를 위한 리포지토리 수준 `AGENTS.md` 추가: 플러그인 구조, 버전 관리 모델, 문서 규칙, 보안, 커밋/PR 스타일, 플러그인별 검증 명령을 포함

---

## v1.0.0 변경 사항 (2026-10-07)

tizen-agent-skills PR #26으로 반영된 패치 릴리스입니다. 새 스킬은 없고, 아래 수정이 포함됩니다.

### dlog-analyzer
- 번들 분석기 바이너리를 v0.2.5a0으로 갱신 (Linux / Windows / macOS)
- 수집기 락(`_meta/collector.lock`) 처리 수정: 다른 수집기가 락을 쥐고 있을 때 `start`가 성공으로 보고된 뒤 락 파일을 지우던 문제를 고치고, 이제 `already_running`과 함께 보유 PID 및 중지 명령을 반환. 러너는 락 파일을 절대 건드리지 않음
- 이전 세션의 수집기가 락을 보유한 경우, PID의 실행 파일 이름을 확인해 `tizen-dlog-analyzer`일 때만 종료를 안내하고, PID가 재사용된 경우에는 stale lock으로 보고
- 러너가 자기 플러그인 버전에 포함된 바이너리를 우선 사용하고, 캐시를 탐색할 때는 최신 버전을 선택 (이전에는 처음 발견한 디렉토리의 구버전 바이너리를 실행해 `investigate`가 `No such command`로 실패할 수 있었음)
- Windows cp949 코드 페이지에서 `UnicodeEncodeError`로 보고서가 잘리면, 트레이스백만 반환하지 않고 출력된 보고서를 `success` + 경고 + `output_truncated: true`로 반환

### Cline on Windows (PowerShell 터미널)
- SKILL.md의 러너 탐색 블록 제목이 셸을 명시 (cmd.exe 체인은 cmd.exe 전용, PowerShell 블록은 터미널에서 직접 실행)
- PowerShell `node "$CLI" …` 줄에 `$CLI` 비어 있음 가드 추가 (단독 실행 시 `Cannot find module '<cwd>\list-templates'` 같은 오해를 부르는 MODULE_NOT_FOUND 방지)
- 가드 규칙(한국어 7/9, 영어 8/10)에 두 가지 실패 양상을 명시하고, 인코딩 래퍼는 `$`가 없는 명령에만 사용하도록 제한

### 설치 스크립트
- `setup.ps1`이 `setup.sh` 표기(`--harness … --repo … --skip-validation --no-restart`)도 수용

---

## 참고사항

- 모든 에이전트는 상호 보완적으로 작동
- 로그 분석은 모든 문제 보고의 중심
- 다중 플랫폼(Windows, macOS) 지원
- Tizen 11.0 이상 매니페스트 호환성 보장
