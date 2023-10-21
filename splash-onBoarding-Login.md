### splash & onboarding
|온보딩|스플래시 테마모드|
|----|----|
|<img src='https://github.com/zaar625/wmApp/assets/69461545/d574c31a-ecd0-4e85-9ab6-3ce4975e5387' width=190px height='380px'/>|<img src='https://github.com/zaar625/wmApp/assets/69461545/5b40bd8d-3066-411b-a3d2-e309a56f8b71' width=190px height='380px'/>

해당 앱은 테마모드가 가능하도록 되어있습니다. 고려사항은 아래와 같습니다.
1. 앱을 종료하고 재시작 시 사용자가 선택한 테마모드로 적용.
2. 시스템모드로 선택시 사용자의 디바이스에서 디스플레이 테마를 변경했을 때 바로 적용
3. 온보딩도 함께 테마모드가 적용

### Login
|로그인|회원가입|
|----|----|
|<img src='https://github.com/zaar625/wmApp/assets/69461545/7add065b-7752-4040-9fa0-14a6e223c1b1' width=190px height='380px'/>|<img src='https://github.com/zaar625/wmApp/assets/69461545/bf02b569-327d-4f95-b8e3-80d027d9ab9d' width=190px height='380px'/>

파이어베이스에서 제공하는 Authentication을 이용하여 회원가입 및 로그아웃, 탈퇴 기능을 구현합니다. 고려사항은 아래와 같습니다.
1. 이메일 유효성 검사_('@','.'의 문자를 포함하며 '.' 뒤 영문 최소 두 글자 이상)
2. UX를 향상시키기 위해 
- 인풋 필드값 작성 완료시 다음 인풋 필드영역으로 자동 포커싱.
- 휴대폰 번호 작성완료되면 자동으로 키보드창 닫힘.
- 로그인 오류시 파이어베이스에서 리턴되는 오류값을 통해 사용자에게 안내 및 포커싱. 
- 입력하지 않은 필드값이 있을 경우 안내.
3.최종적인 필드값만 필요하므로 불필요한 리렌더링을 방지하기 위해 ```onChange``` 메서드 미사용.

적용하였습니다.


