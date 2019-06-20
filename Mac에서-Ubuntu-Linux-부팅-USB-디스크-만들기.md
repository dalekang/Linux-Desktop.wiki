
### 1. 사용 가능한 USB 디스크(Thumb Drive)를 찾기

### 2. OS 용량을 고려하여 적당한 크기를 선택

### 3. Application >> Utility >> <Disk Utility>를 Click 
![diskutility](https://user-images.githubusercontent.com/52050941/59881613-fb582900-93ea-11e9-801a-1c4924caab52.png)

### 4. <Format(지우기)>를 Click
![diskutility2](https://user-images.githubusercontent.com/52050941/59881616-fb582900-93ea-11e9-948a-15f026a866a7.png)

### 5. 다음 값을 선택하고 <지우기> Click
![diskutility3](https://user-images.githubusercontent.com/52050941/59881612-fabf9280-93ea-11e9-9885-6516213a9fb4.png)

> * 이름 : 적당한 이름 입력
> * 포맷 : Mac OS 확장(저널링)
> * 설계 : GUID 파티션 맵

![diskutility4](https://user-images.githubusercontent.com/52050941/59881621-ff844680-93ea-11e9-8233-e288f3eb1a7a.png)


### 6. <완료>를 Click하고 USB 디스크의 디바이스 이름을 확인
![diskutility5](https://user-images.githubusercontent.com/52050941/59881617-fb582900-93ea-11e9-8a33-ceb86bcfeb23.png)

> * 기기: "disk3"을 기억



### 7. Terminal(터미널)을 실행하고 다운로드한 파일 복사 준비
![console1](https://user-images.githubusercontent.com/52050941/59881609-fabf9280-93ea-11e9-97c0-2861df1a1180.png)

* 설치 OS 파일을 다운로드한 디렉터리로 이동하고 ISO 파일 확인
<pre>
     cd Downloads  # 다운로드한 ISO 파일이 있는 곳으로 이동
     ls ubuntu*        # ubuntu ISO 파일을 확인`
</pre>
* hdiutil을 사용하여 ISO 파일을 dmg 파일로 변경하고 dmg 파일 확인
<pre>
     #"hdiutil convert -format UDRW -o 출력파일명  입력파일명" 형식 사용
     hdiutil convert -format UDRW -o ubuntu-19.04 ubuntu-19.04-desktop-amd64.iso
     ls -l ubuntu*    # 생성된 dmg 파일을 확인
</pre>

### 8. 준비된 파일을 'dd' 명령어를 통해 USB에 복사
![console2](https://user-images.githubusercontent.com/52050941/59881610-fabf9280-93ea-11e9-8bce-d4fb7e56c367.png)

* 마운트된 USB 디스크를 추출함 (그냥 추출하면 안됨)
<pre>
    diskutil unmountDisk /dev/disk3              # disk3은 "5"에서 확인한 "기기" 명
    sudo dd if=ubuntu-19.04.dmg of=/dev/rdisk3 bs=1m  # rdisk3은 'disk3'의 Raw Device명
</pre>

* sudo 실행을 위한 패스워드 입력

* 진행 정도를 확인하고 싶으면 "Control+T"를 누르면 확인 가능

### 9. 정상적으로 복사가 되면 다음 화면을 볼 수 있다.  당연히 <추출>을 Click
![eject1](https://user-images.githubusercontent.com/52050941/59881611-fabf9280-93ea-11e9-8985-ddcb35b66fd4.png)


### 10. 만들어진 부팅디스크를 사용하여 설치 시작






