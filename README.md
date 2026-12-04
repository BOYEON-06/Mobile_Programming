# 웹 앱 모음 (`index.html`)

단일 HTML 파일로 구성된 세 개의 웹 앱을 한곳에서 선택해 실행할 수 있도록 만든 메인 페이지입니다.

## 폴더 및 파일 구조

```text
.
├── index.html
├── README.md
├── Kyungbok/
│   └── Gyeongbokgung.html
├── SeoulNavigation/
│   └── Seoul_GoogleMaps.html
└── Weather/
    └── WeatherApp.html
```

## 포함된 앱 목록

- **경복궁 문화유산 탐방 앱** (`./Kyungbok/Gyeongbokgung.html`)[cite: 3]
  - 경복궁 역사, 주요 건축물, 관람 예절 소개 및 영상·음악·갤러리 탐색 화면 제공[cite: 3]
- **서울 길찾기 · Google Maps** (`./SeoulNavigation/Seoul_GoogleMaps.html`)[cite: 1]
  - 서울 중심 장소 검색, 출발지·도착지 경로 조회, GPS 현위치 표시/추적, Google Maps API 키 설정 지원[cite: 1]
- **지역별 날씨** (`./Weather/watherapp.html`)[cite: 2]
  - 학습용 모의 데이터 및 Open-Meteo API 연동, 도시 검색, 현재 위치 조회, 즐겨찾기(`localStorage`), 24시간 SVG 그래프, 7일 예보, °C/°F 단위 전환 제공[cite: 2]

## 실행 및 GitHub 배포 안내

1. **로컬 실행**: 위치(GPS) 및 외부 API 요청이 정상 동작하도록 `file://` 직접 열기 대신 로컬 웹 서버(예: VS Code Live Server, `python -m http.server`, `npx serve`)로 실행하는 것을 권장합니다[cite: 1, 2].
2. **GitHub / GitHub Pages 업로드**: 저장소 루트에 `index.html`, `README.md`와 함께 `Kyungbok/`, `SeoulNavigation/`, `Weather/` 폴더를 그대로 푸시하면 상대경로 링크가 바로 연결됩니다[cite: 1, 2, 3].
