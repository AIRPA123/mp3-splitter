# 🎵 MP3 두조각 (MP3 Splitter Web)

> **서버 업로드 없이 브라우저에서 안전하고 빠르게 MP3 파일을 원하는 시점에서 두 조각으로 분할하는 웹 도구**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Pure JS](https://img.shields.io/badge/Vanilla-JavaScript-yellow.svg)
![No Server Upload](https://img.shields.io/badge/Privacy-100%25%20Local-green.svg)

---

## 💡 주요 특징 (Features)

- **100% 클라이언트 사이드 동작 (개인정보 보호)**  
  업로드 과정이 전혀 없습니다. 모든 MP3 파일 분석 및 분할 작업이 사용자의 웹 브라우저 내에서 직접 수행되므로 보안상 안전합니다.
- **`ffmpeg.wasm` 비의존적 순수 MP3 프레임 파싱**  
  무거운 외부 WASM 엔진이나 CDN 로딩 없이, 순수 JavaScript 기반 MP3 프레임 분석 알고리즘을 사용합니다.
- **대용량 파일 지원 및 안정성**  
  100MB 이상의 대용량 MP3 파일 처리 시 발생하던 브라우저 메모리 초과 및 네트워크 CDN 오동작 문제를 완벽히 해결하였습니다.
- **직관적인 시간 조절 UI & 실시간 오디오 프리뷰**  
  타임라인 슬라이더, 시/분/초 수치 입력, 오디오 플레이어 연동을 통해 원하는 분할 지점을 정확히 설정할 수 있습니다.

---

## 🚀 시작하기 (Quick Start)

별도의 복잡한 설치 과정이나 외부 패키지 설치가 필요 없습니다.

### 1. 로컬 개발 서버 실행

Python이 설치되어 있다면 다음 명령어로 간편하게 실행할 수 있습니다:

```bash
# 프로젝트 디렉터리로 이동
cd mp3-splitter-web-fixed

# 로컬 웹 서버 실행 (8080 포트)
python -m http.server 8080
```

### 2. 브라우저 접속

웹 브라우저를 열고 아래 주소로 접속합니다:

```text
http://localhost:8080
```

> **Tip**: 기존 실행 중인 파일이 있거나 변경사항이 바로 반영되지 않을 경우 `Ctrl + F5` (Mac: `Cmd + Shift + R`)를 통해 강력 새로고침을 진행해 주세요.

---

## 📖 사용 방법 (How to Use)

1. **MP3 파일 선택**: `MP3 파일 선택` 버튼을 클릭하거나, 영역 내로 파일을 드래그 앤 드롭합니다.
2. **분할 시점 설정**: 
   - 재생 바를 이용해 분할 위치를 선택하거나, 
   - `시 : 분 : 초` 입력란에 직접 시간을 지정하거나,
   - `현재 재생 위치 가져오기` 버튼을 눌러 플레이어 위치로 설정합니다.
3. **MP3 자르기**: `MP3 자르기` 버튼을 누르면 즉시 분할이 진행됩니다.
4. **다운로드**: 분할 완료 후 생성된 Part 1과 Part 2 파일 다운로드 버튼을 눌러 저장합니다.

---

## 🛠️ 기술적 특징 (Technical Details)

- **MP3 Frame Parsing**:  
  MP3 헤더(Sync Word `0xFFE` / `0xFFF`) 및 비트레이트, 샘플링 레이트, 패딩 등을 바이트 단위로 실시간 파싱하여 음질 손실 없는(Lossless) 커팅을 지원합니다.
- **Accurate Frame Alignment**:  
  분할 지점은 MP3 오디오 프레임 경계에 맞춰 자동으로 정밀하게 조정(수십 ms 내)되어 파일 손상을 방지합니다.

---

## 📝 참고 사항 (Notes)

- 브라우저 개발자 도구 콘솔의 `favicon.ico 404` 에러는 웹 파비콘 아이콘 미지정에 따른 것으로 기능 동작과는 무관합니다.
- 모든 처리는 로컬 메모리(Web API ArrayBuffer / Blob) 상에서 이뤄집니다.

---

## 📄 라이선스 (License)

This project is licensed under the MIT License.
