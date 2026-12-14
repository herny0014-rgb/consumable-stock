# 자재관리 앱 (모바일 PWA)

핸드폰에서 쓰는 자재 재고 관리 앱. 빌드 도구 없는 순수 HTML/JS 정적 사이트.
**작업 이력과 결정 사항은 `종합이력.md`를 먼저 읽을 것.**

## 구조
- `index.html` — 앱 전체(UI + 로직 + 스타일). 이 파일을 고친다. 데이터는 `localStorage`(`items`, `logs`)에 저장.
- `data.js` — 기본 자재 목록(`window.DEMO`), 첫 실행 시 야드창고/7선석에 시드.
- `자재관리_단일파일.html` — 배포용 단일 파일. **직접 고치지 말고** `python build_single.py`로 생성.
- `manifest.json`, `icon.svg`, `sw.js` — PWA. 파일을 추가하면 `sw.js`의 `F` 목록에도 추가.
- `자재어플.xlsx` — 원본. **DRM(DRMONE) 암호화**로 읽을 수 없음. `자재리스트1.txt`와 함께 git 제외.

## 데이터 모델
- 자재 `items[]`: `{id, zone, code, name, spec, cat, unit, qty, min, loc}`
  - `zone`: `yard`=야드창고, `berth7`=7선석 (화면 상단 2탭)
  - `min`: 사용 안 함(안전재고 기능 삭제, 호환용으로만 남김)
- 사용내역 `logs[]`: `{id, zone, itemId, name, type:'in'|'out', qty, memo(사용처), date:'YYYY-MM-DD', sample?}`
  - `sample`: `true`=옛 샘플, `2`=현재 샘플(출고만, 재고 영향 없음)

## 규칙
- 한국어 UI. 모바일 우선(터치 영역 크게, 입력창 font-size 16px 이상).
- 외부 라이브러리/서버 없음(공용 저장은 Firestore **REST를 fetch로 직접 호출**, SDK 미사용). 공용 저장 구조·주의는 `종합이력.md` 8-2번. 데이터는 기기 내부 저장이므로 백업(JSON)·CSV 내보내기 유지.
- 구조 변경 시 기존 `localStorage` 데이터와 호환되게. 일회성 변환은 플래그 키로 한 번만 실행.
- 현재고는 마이너스 불가(출고 차단). 사용내역 탭은 기본적으로 출고만 표시.
- DRM 파일은 우회하지 말고, 사용자에게 DRM 해제본(xlsx/csv) 요청.
- 로컬 서버를 `0.0.0.0`으로 열어 폴더를 네트워크에 노출하지 않는다.

## 수정 후 할 일
1. `python build_single.py` 로 단일 파일 갱신
2. 문법/동작 확인(Playwright로 `file:///.../자재관리_단일파일.html` 열어 스크린샷)
3. **`종합이력.md` 10번 변경 로그 표에 한 줄 추가**(결정이 바뀌면 5번도 수정)
4. 코드와 함께 커밋

## 배포
- GitHub Pages(main 브랜치 루트, 공개 저장소). 회사망에서는 GitHub가 차단됨 → 집에서 업로드.
- **배포 완료**: https://herny0014-rgb.github.io/consumable-stock/ (저장소 herny0014-rgb/consumable-stock). 재배포 절차·주의(noreply 이메일)는 `종합이력.md` 8번.
- 업로드 대상: `index.html, data.js, manifest.json, sw.js, icon.svg`(+`README.md`, `CLAUDE.md`). 엑셀/txt/.git은 제외.
- 전역 설치됨: `playwright`(npm -g), GitHub CLI `gh`(로그인은 `gh auth login` 필요).

## TODO
- 공용 저장(사내 서버 또는 Firebase) — 사용자 환경 확인 필요
- 실제 입출고 자료 가져오기, 단위 표시(본/장), PNG 아이콘
