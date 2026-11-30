# 워프레임 위키 한국어 변환기

## INFO
워프레임 공식 위키(https://wiki.warframe.com/)의 영문 텍스트를 공식 한국어로 변환하고, 한글 검색 기능을 제공하는 크롬 확장프로그램 및 데이터 파서입니다.

## 사전 준비
Node.js 설치 후 의존성 패키지를 설치합니다.
```bash
npm install
```

## 데이터 업데이트 순서
`dataparser.bat`을 실행하거나 아래 명령어를 순서대로 실행합니다.

```bash
node getOfficialData.js
node getAppData.js
node getWFCD.js
node search.js
```

## 각 파일 역할
* **`getOfficialData.js`**: 워프레임 공식 PublicExport 인덱스(`index_ko/en.txt.lzma`)를 내려받아 압축 해제하고, 각 매니페스트 파일을 `app_appdata/`에 저장합니다.
* **`getAppData.js`**: `app_appdata/`의 한/영 매니페스트 데이터를 파싱하여 `export/totalData.json`을 생성합니다.
* **`getWFCD.js`**: [WFCD/warframe-worldstate-data](https://github.com/WFCD/warframe-worldstate-data)의 한국어/영문 데이터를 가져와 `export/totalData.json`에 병합합니다.
* **`search.js`**: `export/totalData.json`과 `custom.json`을 합쳐 `{ "영문": "한글" }` 형식의 최종 파일(`export/warframeKO.json`)을 생성합니다.
* **`custom.json`**: 공식 데이터에 없거나 수동 보정이 필요한 용어 매핑을 관리합니다.
* *(레거시)* `getData.js`, `hookAppData.cjs`: 이전 수동 해시 추출 방식 스크립트입니다.

## 폴더 구분
* **`ChromeExpansion/`**: 크롬 확장프로그램 소스코드 (GitHub의 `export/warframeKO.json`을 불러와 사용)
* **`export/`**: 파싱 결과물 출력 폴더 (`warframeKO.json`만 Git으로 관리)
* **`app_appdata/`**: `getOfficialData.js`가 내려받는 원본 매니페스트 임시 폴더 (`.gitignore` 제외)
