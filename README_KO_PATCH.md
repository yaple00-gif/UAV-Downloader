# UAV Downloader 한국어 언어 패치 (v3.8.8)

## 포함 내용
- UAV Browser / UAV Watcher GUI에 한국어(`ko`) 언어 선택 추가
- 주요 탐색, 다운로드, 설정, 대기열, 오류 및 AI 자막 UI 문구 번역
- ReazonSpeech / Whisper 음성 인식 설정 설명 번역
- Silero VAD 등 음성 인식 엔진의 모델 이름은 원래 표기를 유지
- Windows 한국어 기본 글꼴 `맑은 고딕(Malgun Gothic)` 지정
- 한국어 설정 저장 및 재실행 시 유지 지원
- 번역 문자열의 포맷 변수(`{count}`, `{path}` 등) 보존

## 적용 방법 (소스 코드)
1. UAV Browser와 UAV Watcher를 종료합니다.
2. 원본 `UAV-Downloader-master` 폴더를 백업합니다.
3. 이 ZIP의 내용을 프로젝트 최상위 폴더에 압축 해제하고 파일을 덮어씁니다.
   - `src/uav_downloader/i18n/locales.py`
   - `src/uav_downloader/core/config.py`
   - `tests/test_locales.py`
4. 소스에서 실행하거나 Windows 환경에서 PyInstaller로 다시 빌드합니다.
5. 앱의 언어 설정에서 `한국어`를 선택합니다.

## 중요한 제한
이 파일은 **소스 코드용 한국어 패치**입니다. 기존 `UAV_Browser.exe` 파일에 바로 덮어씌우는 실행 파일 패치가 아닙니다.
UAV는 PyInstaller 단일 실행 파일로 패키징되므로, EXE에 적용하려면 패치가 적용된 소스로 Windows에서 다시 빌드해야 합니다.

프로젝트는 Python 3.12를 요구합니다. 원본 프로젝트의 Windows 빌드 워크플로는 FFmpeg 번들 검증, 의존성 설치, 테스트 실행 및 PyInstaller 빌드를 수행합니다.
빌드 절차는 `.github/workflows/windows-build.yml`을 기준으로 진행하세요.

## 번역 범위
앱 공통 UI와 AI 자막/음성 인식 관련 설정은 한국어로 번역했습니다. 사이트에서 받아오는 일부 태그·카테고리 이름과 사이트 고유 콘텐츠명은 원문 또는 영어로 남을 수 있습니다. 브랜드명, API 명칭, 파일 확장자 및 모델명은 혼동을 막기 위해 원래 표기를 유지했습니다.

## 검증
- `locales.py` Python 문법 컴파일 확인
- 영어/한국어 번역 키 455개 일치 확인
- 문자열 치환 변수 자리표시자 일치 확인
- 전체 테스트는 현재 실행 환경에 `pycryptodome` 의존성이 없어 테스트 수집 단계에서 실행되지 않았습니다.
