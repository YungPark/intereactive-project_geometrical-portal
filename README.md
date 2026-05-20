# Geometrical Portal

양손의 엄지와 검지 끝으로 사각형을 만들면, 그 안에 반전색 포털이 열리는 인터랙티브 웹 경험입니다.

## 데모

> **카메라 접근이 필요합니다 (HTTPS 또는 localhost)**

## 실행 방법

### 방법 1 — 로컬 서버 (권장)
```bash
python3 -m http.server 8788
```
브라우저에서 `http://localhost:8788` 접속

### 방법 2 — GitHub Pages
레포 Settings → Pages → Branch: main → Save

## 사용법

1. 브라우저에서 카메라 권한 허용
2. 양손을 카메라 앞에 보여주세요
3. **엄지 끝 + 검지 끝** 4개의 점으로 사각형을 만들면 포털이 열립니다
4. 손을 움직이면 포털이 실시간으로 따라옵니다

## 기술 스택

- **MediaPipe Hands** — 손 랜드마크 추적 (21점 중 thumb tip #4, index tip #8)
- **WebGL** — 포털 렌더링 (GLSL 셰이더, 반전색 처리)
- **Canvas 2D** — 손가락 끝 오버레이
- 외부 라이브러리 없음 (Three.js 미사용)
