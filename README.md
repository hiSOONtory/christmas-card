# 정수훈의 크리스마스 카드

별을 누르면 트리에 불이 켜지고, 산타 썰매 → 선물 상자 → 편지와 불꽃놀이가 이어지는 카드입니다.

- `public/index.html` : 카드 본체. 편지 문구는 `<article id="letter">` 안의 글자를 고치면 됩니다.
- `public/og.jpg` : 카카오톡 미리보기 그림
- `public/*.jpg, *.webp` : 직접 렌더링한 3D 장면
- `public/*.mp3` : 징글벨(J. Pierpont, 1857년 곡, 저작권 만료)을 새로 편곡·연주한 음원과 효과음
- `wrangler.jsonc` : Cloudflare 배포 설정

배포 주소가 `christmas-card.hisoontory.workers.dev`가 아니면 `index.html` 위쪽의 `og:image` 주소도 바꿔 주세요.
