# dispatchcall-aptdata — AI통합배차I 비식별 아파트 기준자료 (GitHub OTA)

`AI통합배차I` 미니앱이 **앱 재발행 없이** 최신 아파트 기준자료와 중부지사 공통 기준 데이터를 받아 가는 공개(Public) 저장소입니다.
**비식별 단지 공개 정보만** 들어 있습니다 — 배차·고객명·전화번호·동호수 주소·jobs 통계 등 개인정보(PII)는 0건이며, 푸시 전 자동 검사로 막습니다.

- 소유: `dohuny98-lang` · 공개(Public) · 브랜치 `main`
- 앱이 읽는 주소: `https://raw.githubusercontent.com/dohuny98-lang/dispatchcall-aptdata/main/`
- 현재 판: `2026 v2.05.04` · 기준일 `2026-12-21`

## 폴더 구조

```
manifest.json                       인덱스(버전·센터/지역 목록·파일별 sha256/bytes)
standards.json                      중부지사 공통 기준 데이터 5종 (관리: 세아)
data/<sigungu_code>/master.json     시군구 경량 마스터 (단지 목록·주소 인덱스·정규화 키·dong_index·좌표 lat/lng; 2026-12-21 현재 3.1~209KB, 앱은 100KB 조각으로 전송)
data/<sigungu_code>/detail/<id>.json  단지별 상세 ≤190KB (평형·동호수표·배치도 목록·전유부 요약·L140 밴드 특성·좌표 lat/lng)
data/<sigungu_code>/groundwater.json.gz  지하수 관정 좌표 인덱스(선택, 34개 시군구에만 존재 · master와 분리 · 좌표만 수록)
```

### 담당
- **아파트·L140 데이터** (`data/…`, `manifest.json` 의 regions): 미로(@do50 비서) — 수집·갱신
- **공통 기준 데이터** (`standards.json`, manifest.standards): 세아(@dohuny98 비서) — 업로드·관리
- **앱과 연결**(OTA 수신·캐시·폴백·UI): 루루(@hun476 비서)

## manifest.json

| 필드 | 설명 |
|---|---|
| `schema` / `format` | `dispatchcall-aptdata` / `2` |
| `version` / `data_date` / `updated_at` | 데이터 판·기준일·생성 시각(ISO 8601) |
| `headquarters` | `중부지사` |
| `centers[]` | 중부지사 5개 센터(남서울·수원·평택·원주·강릉)와 각 센터 담당 시군구 52개 코드 (`regions[]` 의 `data: true/false` 가 적재 여부) |
| `regions.<code>` | 해당 시군구의 `master`(file/bytes/sha256)와 `details[]`(id별 file/bytes/sha256). 자료가 있는 시군구에는 `groundwater`(file/bytes/sha256/updated_at/radius_m/source)가 선택 필드로 추가됨 |
| `standards` | `standards.json` 의 file/bytes/sha256/version/owner |
| `unassigned[]` | 시군구가 없는 항목(예: L140 입주예정 집계 글 — 단일 단지 아님) |
| `counts` | 센터·시군구·지역·단지·상세 건수 |

## data/<code>/master.json

> 2026-12-21 좌표(`lat`·`lng`) 탑재 후 파일 크기 3,139~209,098B. 7개 시군구(평택·원주·화성 동탄구·용인 기흥구·성남 분당구·강남구·용인 수지구)가 100KB를 넘지만 앱은 100KB 단위 조각(`api/aptref?v=2&i=`)으로 내려받으므로 호환에 문제 없습니다.

```
{format:2, schema:"aptref-2", norm:"aptcore/3", version, generated_at,
 sigungu_code, sigungu, regions:[{code,name,n,updated_at}],
 dong_index:{행정동/읍면리 토큰 → 시군구코드},
 addr_index:{카드 주소 표기(단지 부분) → complex_ref_id},
 nk_index:{정규화 키(공백제거·시/동 토큰 제거) → id | [ids]},
 complexes:[{id, post_id, n(이름), sg, g(등급), p(배치도 유무), u(세대수), mi(입주), d(동), a(별칭[]), k(정규화 키[]), lat(위도), lng(경도)}],
 stats:{…}}
```

- `lat`·`lng`: WGS84 위도·경도(숫자형, 소수점 6자리 반올림). 4,690단지 전건 채움.

- `addr_index` 는 기존 `complex_ref.json` 의 관측 표기를 그대로 이어받되, **동·호수(고객 주소)가 섞인 키는 제외**했습니다.
- `nk_index` 값이 배열(2개 이상)이면 자동 매칭하지 않습니다(오매칭 방지 — 후보 목록 UI는 다음 판).

## data/<code>/detail/<id>.json (≤ 190,000B)

`id, post_id, name, aliases, sigungu, sigungu_code, dong, grade, prev_grade, grade_reason,
move_in, total_households, pyeong_rows[{type,households,note}], dongho{status,map},
plans[], kapt_code, bjdong_code, kapt_matches[](전유부 요약 포함), excl[](평형별 전유부 대표 전용면적),
units_meta, l140_band{body,tags,pyeong_rows,site_photos,url,date,extra_texts,photo_captions},
lat, lng, generated_at`

- `lat`·`lng`: WGS84 위도·경도(숫자형, 소수점 6자리 반올림). `master.json` 의 해당 단지 값과 동일합니다.

- `grade`: 전유부 반영 후 등급(A 113 · C 0 · 없음 4).
- `excl[]`: 전유부 확보 평형의 대표 전용면적(`m2`, `units`, `shared_with`(같은 면적의 A/B형)) — 팝업에 `전유부 확정 (전용 84.9㎡)` 로 표시.
- **평면도(`floorplan`) 없음** · 동호수 배치도는 **JSON(`dongho.map`)만** 유지하고 이미지 목록(`images`)은 싣지 않습니다.
- `plans[]` 는 `api/siteplan` 으로 내려가는 단지 배치도 파일명(기존 `siteplans/` · 조감도 호환).

## data/<code>/groundwater.json.gz (지하수 관정 좌표 인덱스)

시군구 코드별로 **지하수 관정(우물) 좌표만** 담은 경량 인덱스입니다. `master.json`·`detail/*.json`(아파트 기준자료)과 분리돼 있고, `manifest.json` 의 `regions.<code>.groundwater` 가 같은 시군구 파일을 가리킵니다(시군구 자료 하나를 받으면 함께 딸려 오는 구조).

```
{"v":1,"sg":"41220","radius_m":300,"source":"data.go.kr/15067867(KRC 2024)","points":[[lat,lon],...]}
```

- `points`: `[위도, 경도]` WGS84 소수 5자리(약 1.1m 정밀도), 위도 오름차순. 좌표 외 주소·지번·허가번호·관정 ID 등은 넣지 않습니다(PII 0건).
- 출처: 공공데이터포털 `data.go.kr/15067867` 한국농어촌공사 「지하수 관정현황」(2024-12-31, SHP EPSG:5186 → WGS84 변환, 이용허락 제한 없음). KRC 1차분 부분 인덱스이며 도시 지역 등 18개 시군구에는 파일이 없습니다(관정 0이 아니라 자료 없음).
- 반영 범위(2026-12-24): 34개 시군구 · **81,098좌표** · 총 413,390B. 파일별 최소 135B(41113) ~ 최대 38,721B(43760 괴산군), 평택 41220 = 19,719B · 3,814점.
- `manifest.json` 등재 필드(6개): `file`(`data/{sg}/groundwater.json.gz`) · `bytes` · `sha256`(gzip 파일 기준) · `updated_at`(ISO 8601 KST) · `radius_m`(300) · `source`(`data.go.kr/15067867`).
- 원본 좌표 이상치 1점은 제외: 화성시 동탄구(41597) `well_id 41590130000006`(청계동 651-1606)은 원본 SHP 좌표 `tm_y 5111334.0` 오타로 위도 78.51이 나와, 도 님 승인(2026-12-24)에 따라 빼고 재생성(41597: 15점 · 221B).
- 원본 CSV(`work/groundwater/krc_52_wgs84.csv`)는 지번·관정 ID가 있어 저장소에 올리지 않습니다.

## standards.json (관리: 세아)

중부지사 공통 기준 데이터 5종 — PII 0건. 앱의 **내장 기본값을 대신하는 기본값**이며, 사용자 `state` 에 저장된 개인 커스텀 값이 **항상 우선**합니다.

| 키 | 내용 |
|---|---|
| `work_types` | 작업 종류(상태 순서·작업구분 배지·시공비용 페이지/작업구분 이름·제품 배지) |
| `cost_default_def` | `COST_DEFAULT_DEF` 기본 시공비용 표 235줄 |
| `models` | 모델/품목 매핑(`prod_code`·`prod_name`·`prod_codes`·`model_codes`·`model_name`·`if_like`·`basic_items`·`addon_items`·`basic_syn`) |
| `slop_note_def` | `SLOP_NOTE_DEF` SLP 특이사항 기본 문구 7개 |
| `dispatch_rules` | 배차 문구 판정 규칙(`pre_words`·`re_*` 정규식) |

`Sigong_cost_tbl`(사용자 수정 시공비용 표)·`slp_note_tpl`(SLP 특이사항)·`sigong_model_*` 등 상태 값은 덮어쓰지 않습니다.

## 갱신 절차 (누가 어떻게 올리나)

1. 파일을 고치고 `manifest.json` 의 `bytes`·`sha256`·`updated_at` 을 다시 계산합니다.
2. 푸시 전 **PII 0건 검사** (전화번호·주민번호·배차 주문키·고객명·동/호수 주소·`floorplan`·동호수 이미지)를 통과해야 합니다.
3. `git push origin main` → 앱 `설정 > 데이터 > 아파트 기준자료(GitHub OTA)` 에서 **동기화** 를 누르면 각 앱이 `manifest.json` 의 sha256 을 검증하며 받습니다.

## 앱( app.py ) 이 수신하는 방법

- `GET api/aptota` — manifest 조회(TTL 캐시, 10초 타임아웃, 실패 시 로컬 캐시 폴백)
- `POST api/aptota` `{action:"sync", sg, offset, limit}` — 지역 master + detail 배치 다운로드 → sha256/bytes 검증 → `.part` → `os.replace` 원자적 교체
- `POST api/aptota` `{action:"standards"}` — `standards.json` 검증·저장
- `GET api/aptref?meta=1` → `format:2` (v2) · `GET api/aptref?v=2&i=n` (마스터 조각 ≤100KB) · `GET api/aptcomplex?id=…` (상세) · `GET api/standards` (내장 폴백)
- 네트워크 오류 시 **기존 로컬 파일 폴백** — 팝업은 계속 동작합니다.
