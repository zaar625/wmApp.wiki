# 개요
사용자는 매장내 비치된 QR 코드를 스캔하여 출/퇴근 등록을 할 수 있습니다.<br>
투명한 근태를 위하여 사용자의 디바이스에 연결된 wifi 와 매장에 등록한 wifi의 일치 여부를 판단하여 등록이 가능합니다. 

## 1. 출/퇴근 등록
<img src='https://github.com/zaar625/wmApp/assets/69461545/0f5446ec-df43-450b-8e66-b41cd12c6e10' width=190px height='380px'/>

#### 사용자 인터렉션에 따른 로직
0. 카메라 허용 여부를 체크합니다.
1. 해당 탭에서 버튼을 터치하면 QR 스크린이 활성화됩니다. 
>! 초기 탭스크린으로 바로 활성화하였으나 IOS 에너지효율의 증가로 디바이스가 뜨거워지는 현상을 발견했습니다.<br>저는 사용자가 빠르게 출/퇴근 등록을 할 수 있도록 희망합니다.
따라서 스크린을 분리하는 대신 쉐이킹 이벤트핸들러를 추가하여 디바이스를 흔들어 바로 활성화 되도록 하였습니다.


  |분리전|분리후|
  |----|----|
  |<img src='https://github.com/zaar625/wmApp/assets/69461545/c85cd021-6e1d-4606-8dd4-002cb75ec587' width=200/>|<img src='https://github.com/zaar625/wmApp/assets/69461545/280285e7-2b06-4f44-bdae-4b15366cc124' width=200/>

2. 매장 내 비치된 QR을 스캔하면 매장 정보를 가져옵니다.```{class:업종, id:고유값,name:매장이름,wifi:[SSID,SSID]}``` <br> 
스캔한 코드가 유효한지(등록된 매장인지), wifi 정보가 일치한지 확인하고 출/퇴근 등록을 합니다. 받아오는 정보는 아래 그림과 같습니다.<br><img src='https://github.com/zaar625/wmApp/assets/69461545/f3beced3-65f5-461b-97b8-ec14f8677930' width=400/><br>코드가 유효할 경우 화면에 현재 매장 네임이 나타납니다. 

***

## 2. 수정요청
<img src='https://github.com/zaar625/wmApp/assets/69461545/6e54c472-4737-4be3-9f90-194b069b4f6f' width=190px height='380px'/>

사용자가 출/퇴근 미등록 혹은 수정이 필요할 경우 관리자에게 요청할 수 있습니다.

#### 구성
- 수정시간 및 사유를 작성해야지만 요청할 수 있음
- 요청취소 기능
- 마이페이지에서 요청 상세 내역 확인 가능, 요청 데이터는 아래와 같습니다. 
```
before:{date:근무일자,id:고유값,start:출근,end:퇴근,storeInfo:매장정보},
after:{date:근무일자,id:고유값,start:근무시작(수정후),end:퇴근(수정후),storeInfo:매장정보},
confirm:관리자 승인 상태,
createAt: 요청일
reason: 사유,
user: 요청자,
id: 요청 문서 고유값
```

