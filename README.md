# Neon Pinball

브라우저에서 바로 즐기는 네온 핀볼 (PC + 모바일).

- PC: `←`/`Z` 왼쪽 플리퍼, `→`/`M` 오른쪽 플리퍼, `Space` 길게 눌렀다 떼서 발사
- 모바일: 화면 중앙 세로선 기준 왼쪽/오른쪽 터치로 각 플리퍼, 발사대에서 길게 눌렀다 떼서 발사

## Cloudflare Pages 배포

정적 사이트라 빌드가 필요 없습니다. 출력 폴더는 `public` 입니다.

```
npx wrangler pages deploy public --project-name neon-pinball
```

Git 연동 시: Framework preset `None`, Build command 비움, Build output directory `public`.
