# 배포 운영 흐름 프롬프트

## 1. CI/CD 파이프라인 구성
이 프로젝트에 GitHub Actions CI/CD를 설정해줘:
- push 시 자동 빌드
- main 브랜치 머지 시 Vercel 자동 배포
- 빌드 실패 시 Slack 알림

## 2. Hooks 설정
Claude Code hooks를 설정해줘:
- 커밋 전 린트 체크
- 푸시 전 테스트 실행
