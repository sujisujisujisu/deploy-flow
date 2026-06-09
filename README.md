# 수정하면 자동으로 반영되는 운영 흐름 만들기

## 폴더 구조
- `input/` - 배포 체크리스트 (deployment-checklist.txt)
- `PROMPT.md` - Claude에게 보낼 지시문
- `output/` - 결과물이 저장되는 폴더

## 사전 준비
이 프로젝트는 자동 배포 파이프라인을 구축하는 실습입니다:
- GitHub 계정 (https://github.com)
- Vercel 계정 (https://vercel.com)

> 앞선 Part 3 프로젝트에서 사용한 계정을 그대로 활용합니다.

## 사용법
1. `input/` 폴더의 배포 체크리스트를 확인합니다
2. 이 폴더에서 Claude Code를 실행합니다
3. PROMPT.md의 프롬프트를 복사해서 붙여넣습니다
4. `output/` 폴더에 생성된 배포 가이드를 확인합니다
