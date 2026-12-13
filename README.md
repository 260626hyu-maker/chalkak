# 찰칵없이

셔터음 없이 문제를 찍으면 AI가 바로 풀이해 주는 웹앱이에요.

- **무음 촬영**: 기본 카메라 앱을 쓰지 않고, 웹 카메라 화면을 그대로 캡처해서 셔터음이 나지 않아요.
- **질문 입력**: 찍기 전에 `답만 확인 · 힌트만 · 개념부터 · 내 풀이 검사 · 비슷한 문제` 중에서 고르거나, 모르는 부분을 직접 적을 수 있어요.
- **표시하고 풀기**: 찍은 뒤 빨간 펜이나 형광펜으로 모르는 곳을 칠해서 보낼 수 있어요.
- **이어서 묻기**: 풀이에서 문장을 길게 눌러 선택하면 그 부분만 다시 물어볼 수 있어요.
- 수식(KaTeX)과 화학식(`\ce{}`) 렌더링, 풀이 기록 60개 저장(이 기기에만)

## 1. 인터넷에 올리기 (둘 중 하나)

카메라는 **https 주소**에서만 켜지기 때문에, 파일을 그냥 열면 작동하지 않아요.

**GitHub Pages**
1. GitHub에서 새 저장소(public)를 만들어요. 이름은 예를 들어 `chalkak`.
2. **Add file → Upload files**로 이 폴더의 파일을 전부 올려요: `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
3. **Settings → Pages**에서 Branch를 `main` / `(root)`로 정하고 Save를 눌러요.
4. 1~2분 뒤 `https://내아이디.github.io/chalkak/` 주소가 생겨요.

**Vercel**
1. vercel.com에 로그인한 뒤 **Add New → Project**에서 이 폴더를 올려요.
2. 배포가 끝나면 `https://○○○.vercel.app` 주소가 생겨요.

## 2. 아이폰에 앱처럼 설치하기

1. Safari로 주소를 열어요.
2. **공유 → 홈 화면에 추가**를 눌러요.
3. 처음 열 때 카메라 권한을 **허용**해 주세요. (iOS가 가끔 다시 물어볼 수 있어요.)

## 3. 무료 Gemini API 키 넣기

1. https://aistudio.google.com/apikey 에 구글 계정으로 들어가요.
2. **Create API key**를 누르고 키를 복사해요.
3. 앱의 설정 → API 키 칸에 붙여넣어요.

- 기본 모델은 `gemini-3.8-flash`예요. 사용 한도에 걸리면 설정에서 `gemini-3.1-flash-lite`로 바꿔 보세요.
- Gemini 무료 등급은 보낸 내용이 Google 서비스 개선에 쓰일 수 있어요.
- 설정에서 Claude로 바꾸면 Claude API 키(유료)로도 쓸 수 있어요.
- 키는 이 기기의 브라우저에만 저장돼요. 저장소에 키를 적어 올리지 마세요.

## 디자인 참고

- 색과 간격: shadcn/ui의 zinc 팔레트
- 바텀시트: Emil Kowalski의 vaul (드래그해서 닫기, 뒤 화면이 살짝 줄어드는 효과, `cubic-bezier(.32,.72,0,1)` 곡선)
- 알림: 같은 사람이 만든 sonner 스타일 토스트
- 글꼴: 페이퍼로지(Paperlogy), 눈누 CDN
