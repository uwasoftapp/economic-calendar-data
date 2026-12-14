# economic-calendar-data

경제일정 앱(uwasoft)이 내려받는 **공개 일정 파일**입니다. 앱 소스 코드와 인증키는 이 저장소에 없습니다.

- `key_schedule.json` : 주요 경제 일정·휴장일·공휴일·기준금리
- `fx.json` : 환율 (한국수출입은행 매매기준율, 영업일마다 자동 갱신)
- `scripts/update_fx.py` : 환율 받기 (GitHub Actions 가 실행)
- `.github/workflows/update-fx.yml` : 자동 실행 설정

## 출처
- 경제 일정: 각 기관 공식 발표 일정 (항목마다 `sourceName`, `sourceUrl`, `checkedAt` 기재)
- 환율: 한국수출입은행 매매기준율 (공공데이터)

※ 일정 안내 자료이며 투자 권유가 아닙니다.
