# 성탄 플립북 카드

캐롤과 함께 열리는 성탄 카드입니다. 표지를 누르면 유튜브 캐롤이 흐르고, 창세기부터 예수 탄생까지 한 장씩 넘겨 봅니다.

## 배포 (GitHub → Vercel)
1. GitHub에서 새 저장소를 만들고 이 폴더의 `index.html`, `og.png`, `README.md`를 올립니다. (표지 그림은 `index.html` 안에 들어 있습니다.)
2. vercel.com → Add New → Project → 방금 만든 저장소 Import → Framework Preset은 **Other** → Deploy.
3. 배포 주소: https://christmascard-delta.vercel.app (카카오톡 미리보기 그림 주소도 이 주소로 맞춰 두었습니다.)

## 고쳐 쓰기 (`index.html`의 CONFIG)
- `youtubeId` : 배경 캐롤 영상 ID
- 받는 사람 이름: 주소 뒤에 `?to=김집사님` 처럼 붙였을 때만 표지 가운데에 `To. 김집사님`이 표시됩니다. 붙이지 않으면 이름 없이 열립니다.
- `photos` : 직접 가진 사진으로 바꾸려면 `images/` 폴더에 넣고 `{ 0:'images/creation.jpg' }` 처럼 적습니다. (0=창조 … 10=동방박사)

## 캐롤 재생
- 유튜브는 `https://` 주소에서만 재생됩니다. 내려받은 `index.html`을 더블클릭해 열면 소리가 나지 않으니, 반드시 버셀에 배포한 주소로 확인하세요.

## 두 가지 판
- `index.html` : 제목과 그림만 있는 판 (배포되는 카드)
- `index-with-text.html` : 본문 글이 있는 판. 이쪽을 쓰려면 파일 이름을 `index.html`로 바꿔 올리세요.

## 다른 언어판
- 영어: https://christmascard-delta.vercel.app/en
- 네팔어: https://christmascard-delta.vercel.app/ne
- 우즈베크어: https://christmascard-delta.vercel.app/uz
- 베트남어: https://christmascard-delta.vercel.app/vi

각 언어판은 `en/`, `ne/`, `uz/`, `vi/` 폴더의 `index.html`입니다. 한국어 `index.html`을 바탕으로 문구만 바꿔 만든 것입니다.

## 캐롤 재생 방식
- 표지에 유튜브 영상 창(쇼츠처럼 세로로 긴 9:16 작은 창)이 보이고, 받는 분이 그 영상의 재생 버튼을 직접 누르면 캐롤이 시작되면서 카드가 열립니다. 카드를 넘기는 동안에도 영상 창은 화면에 남아 있습니다.
- 이전 방식(열기 버튼을 누르면 배경으로 재생)은 `index-bg-music.html`에 보관되어 있습니다.
