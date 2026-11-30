# readclove-queue

ReadClove(readclove.com) 클라우드 발행 대기열.

- `queue/manifest.json`: 가져갈 항목 목록 `[{"id": "2026-12-01-slug"}]`
- `queue/<id>/post.json`: 글 정보(제목·슬러그·본문 HTML·요약·카테고리·태그·발행 시각·이미지 메타)
- `queue/<id>/*.jpg|png`: 본문 이미지. 본문에서는 `{{img:파일명}}`으로 참조

사이트(WordPress 스니펫 "ReadClove 클라우드 발행 수신기")가 1시간마다 manifest를 읽어 새 항목을 예약 글로 만들어요.
즉시 가져오기: https://readclove.com/wp-json/rc/v1/queue-pull · 상태: https://readclove.com/wp-json/rc/v1/queue-status
