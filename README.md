# PixelBatch — 사진 여러 장 한번에 리사이즈·압축·변환

**👉 바로 사용하기: https://smilemaskl.github.io/pixelbatch/**

설치 없이 브라우저에서 여러 장의 사진을 한 번에 줄이고, 압축하고, 형식을 바꾸는 무료 웹 도구입니다.
사진은 **내 기기 안에서만 처리**되며 서버로 전송되지 않습니다.

## 이런 분께 유용해요
- 쇼핑몰·블로그·중고거래에 올릴 사진 수십 장을 한 번에 줄이고 싶을 때
- 이메일·카톡 첨부 용량 제한 때문에 사진을 압축해야 할 때
- PNG를 용량 작은 JPG/WEBP로 바꾸고 싶을 때 (HEIC는 사파리 등 지원 브라우저에서만 열림)
- 개인 사진을 낯선 서버에 올리기 싫을 때

## 주요 기능
| 기능 | 설명 |
|---|---|
| 일괄 리사이즈 | 긴 변 기준 픽셀 크기 지정 (예: 1080px) |
| 압축 | 품질 30~100% 조절 |
| 형식 변환 | JPG · PNG · WEBP |
| 프리셋 | 자주 쓰는 설정을 한 번에 적용 |
| ZIP 다운로드 | 처리된 사진을 한 번에 저장 |
| 오프라인 사용 | PWA — 홈 화면에 추가하면 앱처럼 사용 |

## 개인정보
모든 처리는 브라우저의 Canvas API로 기기 안에서 이루어집니다. 사진 파일은 어디에도 업로드되지 않습니다.
자세한 내용은 [개인정보처리방침](https://smilemaskl.github.io/pixelbatch/privacy.html)을 참고하세요.

## 기술 스택
순수 HTML · CSS · JavaScript (프레임워크 없음), JSZip, Service Worker(PWA), GitHub Pages

## 문의·제안
버그나 원하는 기능은 [Issues](https://github.com/SmileMaskL/pixelbatch/issues)에 남겨 주세요.

---
같은 운영자의 다른 무료 도구: [연봉 실수령액 계산기](https://smilemaskl.github.io/) · [정부지원금 마감임박 모음](https://smilemaskl.github.io/benefit-hunter/) · [응급의료 QR카드](https://smilemaskl.github.io/emergency-qr/) · [PulseGuard PC 감시](https://smilemaskl.github.io/PulseGuard/)
