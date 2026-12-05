# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

우리 반 수강생이 수업 소감을 남기는 방명록 웹앱. 문서와 화면 문구는 한국어로 쓴다.

- [PRD.md](PRD.md): 요구사항의 기준. 데이터 스키마, 권한, 화면 규칙, 범위 밖 항목이 여기 있다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 체크리스트와 점검 결과. 네 단계를 진행했고, 시험 글 정리 항목만 미완료다.

## 실행과 검증

빌드, 린트, 자동 테스트가 없다. 로컬 서버로 띄워 확인한다.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

앱 안 미리보기는 `.claude/launch.json`의 `guestbook` 설정을 쓴다(저장소에는 올리지 않는다).

검증은 STEPS.md 4단계의 수동 점검 항목을 따른다. 화면 확인은 폭 360px와 PC 화면 모두에서 한다.

**로컬에서 실행해도 실제 DB에 접속한다.** 시험용 DB가 따로 없고 앱에서는 글을 지울 수 없으므로:

- 화면 모양과 오류 상태는 페이지 안에서 `entries`·`loadState`를 바꾸고 `render()`를 부르거나 `window.fetch`를 가로채서, 저장 없이 확인한다.
- 실제로 저장하는 시험은 최소한으로 하고, 넣은 글을 알린다. 삭제는 사용자 확인을 받은 뒤에 한다.
- 수강생이나 사용자가 쓴 글은 시험 대상으로 삼지 않는다. 2026-12-05 기준 `시험1`, `시험2`, `점검4글`은 시험 글이며 남겨 두기로 했다.

## 구조

HTML·CSS·JS를 모두 담은 `index.html` 하나가 CDN의 `supabase-js`로 Supabase에 직접 접속한다. 자체 서버가 없고 공개 키는 누구나 볼 수 있으므로, **권한과 입력 검증은 DB에서 강제**해야 한다. 화면의 JS 검사는 우회할 수 있다.

화면 상태: 불러온 글과 방금 저장한 글을 `entries`(id → 글) Map에 합치고 `render()`가 목록 전체를 다시 그린다. 목록 안내 문구와 모양은 `loadState`(`loading` / `done` / `failed`)가 정한다. 입력 안내와 저장 실패 문구는 `#notice`에 따로 쓴다.

Supabase:

- 프로젝트 `Day4 project` (ref `ejdobpvwgqkbgtvnwdgc`). 테이블과 권한 설정은 Supabase 커넥터(MCP)로 한다.
- 테이블 `public.guestbook`: `id`, `name`, `message`, `created_at`. 마이그레이션 `create_guestbook`으로 만들었고 SQL 파일은 저장소에 없으니, 스키마와 권한은 커넥터로 조회한다.
- 글자 수 제한(이름 20, 한마디 200)은 DB 제약 조건과 입력 칸의 `maxlength`·안내 글자에 함께 있다. 바꾸려면 모두 고친다.
- 보안 점검의 `public.rls_auto_enable()` 경고는 이 앱이 만든 것이 아닌 이벤트 트리거 함수에 관한 것이며, 바꾸지 않았다.

## 디자인

뱅크샐러드 design.md(저장소 밖 `../../banksalad.md`)의 시각 처리를 따른다: 흰 바탕, 쿨 그레이 글자, 초록 하나, 그림자 없는 평평한 면, Pretendard(jsDelivr CDN), 좁은 단일 열. 색과 반경은 `index.html`의 `:root` 변수에 모은다. 로고·브랜드 이름·문구는 가져오지 않는다.

## 지켜야 할 규칙

- 공개 사용자는 읽기와 쓰기만 가능하다. RLS를 켜고, 기존 권한을 회수한 뒤 SELECT와 INSERT(`name`, `message` 열만)만 GRANT와 정책으로 허가한다. UPDATE와 DELETE는 열지 않는다.
- 빈 값과 공백만 있는 값은 JS와 DB 제약 조건 양쪽에서 거부한다.
- 사용자 입력은 `textContent`로 넣는다. `innerHTML`을 쓰지 않는다.
- 키는 publishable 키만 쓴다. secret / service_role 키는 코드, 문서, git 기록에 넣지 않는다.
- 로그인, 수정·삭제, 댓글, 검색, 실시간 갱신은 범위 밖이다 (PRD 8장).

## 저장소와 배포

- 원격은 GitHub의 **공개** 저장소이고 `main`에 푸시한다. `방명록.txt`와 `.claude/`는 커밋하지 않는다.
- 배포: Vercel 프로젝트 `vibecoding261205guestbook` (팀 `soobini`), 공개 주소 <https://vibecoding261205guestbook.vercel.app>. 팀 이름이 붙은 다른 배포 주소들은 Vercel 로그인을 요구하므로 수강생에게 주지 않는다.
- GitHub와 연결되어 **`main`에 푸시하면 바로 운영 사이트가 바뀐다.** 빌드 설정이 없어 커밋한 파일은 문서까지 모두 웹에서 열린다.
