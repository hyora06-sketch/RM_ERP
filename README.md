# RM 수수료 정산 ERP - 독립 웹사이트 설치 방법

Firebase(구글)에 올리는 방식입니다. 소규모 사용은 무료 구간으로 충분한 경우가 많습니다. 요금은 사용량에 따라 달라지므로 Firebase 요금 안내를 확인하세요.

## 1. Firebase 프로젝트 만들기
1. https://console.firebase.google.com 에서 프로젝트 추가
2. 빌드 > Authentication > 시작하기 > 로그인 방법에서 Google 사용 설정
3. 빌드 > Firestore Database > 데이터베이스 만들기 (위치는 asia-northeast3 서울 권장, 프로덕션 모드)
4. 프로젝트 설정 > 내 앱 > 웹 앱(</>) 추가 > 표시되는 설정값 복사

## 2. 설정 파일 고치기
- `firebase-config.js`의 값을 복사한 설정값으로 교체
- `firestore.rules`의 이메일 목록을 실제로 접속할 사람 계정으로 교체 (목록에 없는 사람은 읽지도 쓰지도 못합니다)

## 3. 배포
컴퓨터에 Node.js가 필요합니다.
```
npm install -g firebase-tools
firebase login
firebase use --add        # 만든 프로젝트 선택
firebase deploy
```
배포가 끝나면 `https://프로젝트이름.web.app` 주소가 나옵니다. 회사 도메인은 Firebase 콘솔 > Hosting > 도메인 추가에서 연결합니다.

## 4. 첫 접속
- 허용된 구글 계정으로 로그인하면 빈 화면이 나옵니다. 정산 데이터는 파일에 들어 있지 않습니다(사이트 주소를 아는 누구나 소스를 볼 수 있기 때문입니다).
- 왼쪽 메뉴 '데이터 관리'에서 월별 엑셀(6월~)을 한 달씩 불러와 저장하세요. 저장된 데이터는 로그인한 사람에게만 보입니다.

## 주의
- 금액 정보는 로그인 후 서버에서만 불러옵니다. 로그인 허용 계정을 최소로 유지하세요.
- 차량 변동, 휴차, 메일·계산서·입금 상태는 새로 입력해야 합니다.
- 백업: Firebase 콘솔 > Firestore > 가져오기/내보내기, 또는 gcloud firestore export 를 정기적으로 사용하세요.
- 데이터는 Firestore 제한 때문에 문서마다 JSON 문자열(`j` 필드)로 저장됩니다. 다른 도구로 직접 수정하기보다 이 앱을 통해 입력하세요.
