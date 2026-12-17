# HAVE Supabase 회원용 MVP
기존 랜딩 index.html, 기존 시연 앱 demo.html, 실제 회원용 app.html/member.js.
GitHub 새 저장소에 이 폴더 내부 전체를 업로드하고 Vercel Other로 배포합니다.
Supabase Authentication > URL Configuration: Site URL = 새 Vercel origin, Redirect URLs = 새 Vercel origin/app.html. Email provider 활성화 및 이메일 인증 설정 확인.
이전 SQL 11개 테이블이 필요합니다. RLS 정책은 이전 SQL에 포함되어 있습니다. 실제 서버 연결/권한은 배포 후 두 계정으로 확인해야 합니다.
회원용은 실제 CRUD 및 기본 리포트, 시연용은 기존 UI 그대로입니다. 가족 공유, AI, 사진 업로드, 알림, 결제는 미연동. 반복 루틴은 등록/일별 완료만 지원하며 복잡한 반복 일정 자동 계산은 미지원. 약물 삭제는 기존 투약 FK에 따라 제한될 수 있습니다.
