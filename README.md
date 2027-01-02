강의노트와 프로젝트 기록을 올려 공부와 작업을 돌아보는 개인 블로그입니다. 글은 이 레포의 Markdown 파일로 관리하고, 백엔드 서버와 DB를 두지 않습니다.

> 현재 계획 단계이며 애플리케이션 코드는 아직 없습니다. 아래 사용법은 구현할 동작입니다. 목표와 범위는 [프로젝트 관리 계획서](docs/specs/1-spmp.md)에 있습니다.

## 사용법

1. 관리자 화면의 [Sveltia CMS](https://sveltiacms.app/en/docs/intro)에서 글을 작성합니다. 로컬에서 Markdown 파일을 수정해 푸시해도 됩니다.
2. 관리자 화면에서 저장하면 GitHub API를 통해 Markdown 파일이 이 레포에 커밋됩니다.
3. Cloudflare Workers Builds가 커밋을 감지해 [Astro](https://astro.build)로 사이트를 빌드하고 정적 파일을 배포합니다.

글을 저장하려면 이 레포에 쓰기 권한이 있는 GitHub 계정이 필요합니다.

## 기여

[CONTRIBUTING.md](CONTRIBUTING.md)를 참고해 주세요.
