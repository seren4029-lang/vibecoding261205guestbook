# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

우리 반 수강생이 수업 소감을 남기는 방명록 웹앱. 문서와 화면 문구는 한국어로 쓴다.

- [PRD.md](PRD.md): 요구사항의 기준. 데이터 스키마, 권한, 화면 규칙, 범위 밖 항목이 여기 있다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 순서의 체크리스트. 단계의 "끝난 기준"을 확인한 뒤 다음 단계로 넘어가고, 끝낸 항목은 체크한다.

## 실행과 검증

빌드, 린트, 자동 테스트가 없다. `index.html`을 브라우저에서 열어 확인한다. 로컬 서버가 필요하면:

```bash
python3 -m http.server 8000
```

검증은 STEPS.md 4단계의 수동 점검 항목을 따른다. 화면 확인은 폭 360px와 PC 화면 모두에서 한다.

## 구조

HTML·CSS·JS를 모두 담은 `index.html` 하나가 CDN의 `supabase-js`로 Supabase에 직접 접속한다. 자체 서버가 없고 공개 키는 누구나 볼 수 있으므로, **권한과 입력 검증은 DB에서 강제**해야 한다. 화면의 JS 검사는 우회할 수 있다.

- Supabase 프로젝트: `Day4 project` (ref `ejdobpvwgqkbgtvnwdgc`). 테이블과 권한 설정은 Supabase 커넥터(MCP)로 한다.
- 테이블 `public.guestbook`: `id`, `name`, `message`, `created_at`. 마이그레이션 `create_guestbook`으로 만들었고 SQL 파일은 저장소에 없으니, 스키마와 권한은 커넥터로 조회한다.

## 디자인

뱅크샐러드 design.md(저장소 밖 `../../banksalad.md`)의 시각 처리를 따른다: 흰 바탕, 쿨 그레이 글자, 초록 하나, 그림자 없는 평평한 면, Pretendard(jsDelivr CDN), 좁은 단일 열. 쓰는 값은 `index.html`의 `:root` 변수에 모은다. 로고·브랜드 이름·문구는 가져오지 않는다.

## 지켜야 할 규칙

- 공개 사용자는 읽기와 쓰기만 가능하다. RLS를 켜고, 기존 권한을 회수한 뒤 SELECT와 INSERT(`name`, `message` 열만)만 GRANT와 정책으로 허가한다. UPDATE와 DELETE는 열지 않는다.
- 빈 값과 공백만 있는 값은 JS와 DB 제약 조건 양쪽에서 거부한다.
- 사용자 입력은 `textContent`로 넣는다. `innerHTML`을 쓰지 않는다.
- 키는 publishable 키만 쓴다. secret / service_role 키는 코드, 문서, git 기록에 넣지 않는다.
- 로그인, 수정·삭제, 댓글, 검색, 실시간 갱신은 범위 밖이다 (PRD 8장).

## 미정

배포 서비스가 정해지지 않았다 (PRD 10장). 휴대폰에서 쓰려면 배포 주소가 필요하다.
