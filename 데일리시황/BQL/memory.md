# BQL 작업 현황

정리일: 2026-12-25. 현재 유효한 내용만 둔다. 2026-09-17까지의 실험·수정 기록은 [memory_archive_20260917.md](memory_archive_20260917.md)에 원문 그대로 있으며, **현재 규칙으로 쓰지 않는다**.

## 어떤 문서를 따르나

| 작업 | 기준 문서 |
|---|---|
| BQL 수식·블룸버그 엑셀 | `.claude/skills/bql/SKILL.md` (저장소 루트 기준) |
| 데일리 표·아침시황 범위, 가중 방식, BM | [데일리_작업규칙.md](../데일리_작업규칙.md) |
| 1D·5D 등 기간 계산 | [PERIOD_POLICY.md](PERIOD_POLICY.md) |
| 아침시황 5D 제작, 시장 목록, bp 표시 | [Morning/README.md](Theme/Material/Morning/README.md) |
| 원자료 병합·Master | [Rawfile/README.md](Rawfile/README.md) |
| 지역별 대시보드 | [REGIONAL_DASHBOARDS.md](REGIONAL_DASHBOARDS.md) |
| Bloomberg 코멘트 정리 | [블벅코멘트/DESCRIPTION.md](블벅코멘트/DESCRIPTION.md) |

문서끼리 다르면 날짜가 더 최근인 사용자 지시를 따른다.

## 현재 계산 기준 요약

2026-12-25에 위 문서와 생성 코드를 대조했다.

- 섹터·산업·AI 밸류체인: 각 기간 **시작일 시가총액 가중평균**, 배당 제외
- 시장 BM: 구성종목 합성이 아닌 BQuant `Index Level`의 실제 지수 레벨
- 5D: 유효 종가 6개, 수익률 구간 5개. 부족하면 산출하지 않음
- 섹터 보고서 시장(8개): STOXX 600, S&P 500, TOPIX, Hang Seng, DAX, FTSE 100, ASX 200, CSI 300

## 확인이 필요한 항목

- `Morning/README.md`의 2026-10-12·10-14 절은 AI를 단순평균으로 적고 있다. 2026-10-15 최종 지시와 현재 코드는 시총가중이다.
- `Top10_Down10/compute_10d_rankings.py`와 `Theme/Material/build_report_datasets.py`는 거래일 판별에 공통 기준(2%)이 아닌 10%를 쓴다.
- 저장소에서 US·TOPIX 대시보드 폴더는 `Dashbaord/새 폴더/` 안에 있으나 생성 코드는 `Dashbaord/` 바로 아래에서 찾는다.
