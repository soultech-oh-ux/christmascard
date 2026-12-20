# 성탄 플립북 카드

캐롤과 함께 열리는 성탄 카드입니다. 표지를 누르면 유튜브 캐롤이 흐르고, 창세기부터 예수 탄생까지 한 장씩 넘겨 봅니다.

## 배포 (GitHub → Vercel)
1. GitHub에서 새 저장소를 만들고 이 폴더의 `index.html`, `og.png`, `README.md`를 올립니다. (표지 그림은 `index.html` 안에 들어 있습니다.)
2. vercel.com → Add New → Project → 방금 만든 저장소 Import → Framework Preset은 **Other** → Deploy.
3. 배포 주소가 나오면 `index.html` 위쪽의 `og:image` 값을 `https://내주소.vercel.app/og.png` 로 바꿔 다시 올립니다. (카카오톡 미리보기 그림)

## 고쳐 쓰기 (`index.html`의 CONFIG)
- `youtubeId` : 배경 캐롤 영상 ID
- `from`, `to` : 보내는 사람 / 받는 사람. 주소 뒤에 `?to=김집사님&from=오경근` 처럼 붙여도 됩니다.
- 카드 마지막 장의 **✎ 이름 바꾸기**를 누르면 화면에서 바로 이름을 바꿀 수 있고, 바뀐 이름이 주소에 담겨 그대로 전해집니다.
- `photos` : 직접 가진 사진으로 바꾸려면 `images/` 폴더에 넣고 `{ 0:'images/creation.jpg' }` 처럼 적습니다. (0=창조 … 10=동방박사)

## 캐롤 재생
- 유튜브는 `https://` 주소에서만 재생됩니다. 내려받은 `index.html`을 더블클릭해 열면 소리가 나지 않으니, 반드시 버셀에 배포한 주소로 확인하세요.

## 두 가지 판
- `index.html` : 표지만 새 그림으로 바꾼 판 (본문 글 있음)
- `index-pictures-only.html` : 본문 글을 지우고 제목과 그림만 남긴 판. 이쪽을 쓰려면 파일 이름을 `index.html`로 바꿔 올리세요.
