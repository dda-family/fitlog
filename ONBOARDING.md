# Fitlog — 새 Claude Code 세션 인수인계 문서

> 작성: 2026-09-23
> 목적: 맥북 VSCode + Claude Code 환경에서 다음 세션이 컨텍스트 없이도 바로 작업할 수 있도록.

---

## 1. 이 앱이 뭔지

iPhone 홈 화면에 추가한 **오프라인 우선 운동기록 PWA**. 서버·로그인 없음. 데이터는 기기 로컬 IndexedDB에만 저장. GitHub Pages 정적 배포.

GitHub: https://github.com/dda-family/fitlog
배포 URL: https://dda-family.github.io/fitlog/

---

## 2. ★ 절대 원칙 (어기면 안 됨)

1. **IndexedDB 절대 건드리지 않음**: 운동 기록은 IndexedDB "fitlog" DB에 있음. "PWA 삭제하세요" / "Safari 데이터 초기화하세요" 절대 말하지 말 것.
2. **SW는 Cache Storage만 관리**: service-worker.js는 앱 파일만 다룸. IndexedDB 손대지 않음.
3. **버전 번호 2곳 동시 올리기**: 코드 수정 시 service-worker.js의 CACHE_VERSION과 app.js의 APP_VERSION을 같은 숫자로 +1.
4. **safe-area env() 직접 사용**: CSS 변수로 감싸면 iOS PWA 첫 렌더 시 0으로 평가됨. env(safe-area-inset-bottom, 0px) 직접 쓸 것.
5. **src/ 폴더 없음**: v22에서 완전 폐지. 앱 파일 전부 루트에 있음.

---

## 3. 현재 버전

- APP_VERSION (app.js): v44
- CACHE_VERSION (service-worker.js): fitlog-v44
- 다음 수정 시 둘 다 v45로 올릴 것

---

## 4. 배포 워크플로우

```bash
git add app.js service-worker.js   # 예: 변경한 파일만 명시
git diff --cached --stat            # 스테이징 목록 확인
git commit -m "수정 내용"
git push
# → 1~2분 뒤 GitHub Pages 자동 반영
```
일괄 스테이징(`git add -A` / `.` / `-u`, `git commit -a`) 금지와 커밋 금지 파일 목록은 CLAUDE.md §8을 따른다. commit/push는 사용자 승인 후.

---

## 5. 완료된 기능 (Phase 1~4)

- Phase 1: 오늘화면·운동카드·세트완료·타이머(90s/180s)·워밍업·유산소·즉석운동추가
- Phase 2: IndexedDB 저장·지난번 기록·미정 중량 자동채움·기록 탭
- Phase 3: 가이드 편집·템플릿 CRUD·요일 매핑·JSON 백업/복원
- Phase 4: AI 코치(프롬프트 생성 + 제안 JSON 적용)
- 추가: 드래그 다이얼·기록 통계·분석기간·화면 유지 강화(WakeLock)
- v25: 운동 추가 → 상세 화면 3D 운동 애니메이션(바벨 컬·덤벨 이두 컬·케이블 컬, Astra 제작). 히트맵용 `assets/anatomy/human_3d.glb`와 애니메이션용 `assets/exercises/*.glb`는 별개 파일이며 서로 교체 금지
- `_astra_review/`는 외부 제작 패키지 검토용(읽기 전용, `.gitignore` 대상). 자산 수정·커밋 금지
- v26: Astra 대표 4종(벤치·푸시업·랫풀다운·경사 걷기)은 **technical_prototype**이다. 설정 → 개발자 · 시험 기능 → 3D 시제품 시험에서만 볼 수 있고, 정식 미리보기(`EXERCISE_PREVIEWS`)에는 품질 승인 전까지 등록 금지. `_astra_stage1/`도 `.gitignore` 대상
- v28: 장비 계약 2.1(`data/prototype/equipment-p1-manifest.json` + `equipment-manifest.schema.json`)을 2.0과 병행 지원. P1 대표 5종(숄더프레스·레터럴·펙덱·레그 익스텐션·어시스트 풀업)도 technical_prototype으로 시험 화면에만 있음(총 9종). `_astra_*/` 폴더는 모두 `.gitignore` 대상
- v29: P1 남은 9종(인클라인·딥스·로우·프론트 레이즈·리버스 펙덱·푸시다운·스쿼트·라잉 컬·힙 어브덕션)을 2.1 manifest에 추가. 시험 화면 18종, 3D 자산 준비 21종(정식 3 + 시제품 18). twoPoint·cable 실제 운동 검증 완료
- v30: Batch A 36종 추가 + 기존 16종 손 방향(Hand/Grip) 수정 clip 교체. 시험 화면 54종(그룹 4개), 3D 후보 기반 57종(정식 3 + 시제품 54). `dumbbell_shrug`는 계약 한계(쇄골 없음)로 미통합 — 앱에 넣지 말 것. 그립 변형 2종(덤벨 오버헤드 익스텐션·덤벨 로우)은 NEEDS_REVIEW
- v31: Batch B 15종 추가 + Batch A Repair(clip 12 + 풀업·친업 clearance 장비 + 공용 EZ바). 시험 화면 69종(그룹 5개), 3D 후보 72종(정식 3 + 시제품 69). 계약 미해결 3종(dumbbell_row·cable_lateral_raise 편측 강조, dumbbell_overhead_extension 손바닥 받침)은 기존 자산 유지 — 런타임 우회 금지. DESIGN_ONLY 계약 제안(2.2 후보)은 사용자 결정 전 구현 금지. 불가리안 뒷발 패드 관통은 Astra 재수정 대상
- v32: Final Repair 12 + Batch C 유산소 6. 2.1 manifest 70, 시험 화면 74종(그룹 6개), 3D 후보 77. dumbbell_overhead_extension은 3D 보류(manifest·시험 목록 제외, 카탈로그·기록 유지). 3D 미지원 2(shrug·overhead extension), 편측 강조 미해결 2. 장비 회전(crank 360°, roller 다회전)은 의도된 것 — 키 축약 금지
- v33: 정보구조 개편 — 하단 탭 오늘/내 운동/운동 찾기/AI 코치/설정. 내 운동 = 기록(주간·월간·기간 탐색) | 루틴(한 주간 루틴 = dayTemplateMap, 내 루틴 = 템플릿). 운동 추가 바텀시트 폐기 → 전체 화면 운동 찾기 → 공용 운동 상세. 새 파일 `my-workout.js`(내 운동), `exercise-finder.js`(운동 찾기·상세·3D 뷰어 정리). **사용자 요청으로 시제품 3D(74종)도 서비스 운동 상세에 같은 런타임으로 표시**("참고용 동작" 안내, 기술 옵션은 시험 화면에만). 스키마 변경 없음
- v34: 기록 › 기간 › 직접 설정의 시작일/종료일을 세로 2행·전체 너비로(iOS date input 겹침 수정, CSS만)
- v35: 시간형 운동·좌우 운동·연속 세트(`workout-runner.js`). 운동 측정 메타는 `FitlogCatalog.MEASUREMENT`(기존 `laterality`와 별개), 루틴 항목은 `measurementType`·`targetDurationSeconds`·`groupId`, 연속 세트는 `routineTemplates.groups`. 모두 선택 필드 — DB 버전·백업 형식 변경 없음. 상세는 DECISIONS v35
- v36: 시간형 준비 시간 3초 → 5초(`PREP_SECONDS`), 삑은 마지막 3·2·1초만
- v37: 사운드 정리 — `sound.js` 한 경로(HTML audio), 소리별 의미 고정. **소리를 바꾸기 전에 docs/SOUND_DESIGN.md부터 확인**
- v38: 오늘 세션 UX 안정화(`today-session.js`) — **저장된 루틴 ≠ 오늘 세션**: 오늘 화면의 추가·삭제·순서 변경은 `session.order`/`session.removed`만 바꾸고 루틴(DB)은 건드리지 않음. 실행 취소/다시 실행은 경로 패치 저널(`_act`/`_pushCmd`) — 오늘 세션을 바꾸는 새 동작을 만들 땐 이걸 거칠 것. 진행 중 세션은 `localStorage["fitlog-active-session"]`에 임시 저장(백업·IndexedDB와 별개). 남은 시간·↶↷는 v39부터 큰 제목 줄 + 접힌 헤더(`#today-mini`) + "오늘" 탭(`_paintLive`). 상세는 DECISIONS v38·v39

---

## 6. 미확인 버그 (iPhone에서 확인 필요)

1. 탭바 하단 위치 — 첫 실행 때 앱 화면 자체가 상태바 높이만큼 짧게 잡힘(아래는 그릴 수 없는 영역). CSS나 탭바 내리기(v23)로는 해결 불가. v24에서 짧게 잡힌 걸 감지하면 1px 스크롤을 유도하는 방식으로 재수정, 기기 확인 필요. 설정 → 앱 버전 옆 `화면 첫값→현재값/화면높이 · 보정 N` 진단값으로 확인
2. 운동 추가 검색창 — v23에서 해결 확인. v24에서 키보드가 열렸을 때 시트 상단이 상태바에 가리지 않게 safe-area만큼 내림

---

## 7. 문서 우선순위

문서 간 충돌 시 우선순위는 CLAUDE.md §6을 따른다(이 문서에 따로 두지 않는다).

새 작업 전 항상 CLAUDE.md → docs/DECISIONS.md 먼저 읽을 것.