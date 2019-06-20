### 1. 사용 가능한 USB 디스크(Thumb Drive)를 찾기

### 2. OS 용량을 고려하여 적당한 크기를 선택

### 3. Application >> Utility >> <Disk Utility>를 Click 
![diskutility](https://user-images.githubusercontent.com/52050941/59879530-e0cf8100-93e5-11e9-9a28-51ed0fe30d49.png)

### 4. <Format(지우기)>를 Click
![diskutility2](https://user-images.githubusercontent.com/52050941/59879678-37d55600-93e6-11e9-9ae7-7e3e6f8551a2.png)

### 5. 다음 값을 선택하고 <지우기> Click
![diskutility3](https://user-images.githubusercontent.com/52050941/59879690-3dcb3700-93e6-11e9-9bfe-2e644abe3aea.png)
> > 이름 : 적당한 이름 입력
> > 포맷 : Mac OS 확장(저널링)
> > 설계 : GUID 파티션 맵

![diskutility4](https://user-images.githubusercontent.com/52050941/59879689-3d32a080-93e6-11e9-93d2-c03a7995de5c.png)


### 6. <완료>를 Click하고 USB 디스크의 디바이스 이름을 확인
![diskutility5](https://user-images.githubusercontent.com/52050941/59879688-3d32a080-93e6-11e9-9641-56008092e54c.png)

> 기기: "disk3"을 기억



### Terminal(터미널)을 실행하고 다운로드한 파일 복사 준비
![console1](https://user-images.githubusercontent.com/52050941/59879687-3d32a080-93e6-11e9-95f1-3236db1c0cdd.png)

> 설치 OS 파일을 다운로드한 디렉터리로 이동하고 ISO 파일 확인
    cd Downloads  # 다운로드한 ISO 파일이 있는 곳으로 이동
    ls ubuntu*        # ubuntu ISO 파일을 확인
> hdiutil을 사용하여 ISO 파일을 dmg 파일로 변경하고 dmg 파일 확인
> "hdiutil convert -format UDRW -o 출력파일명  입력파일명" 형식 사용
    hdiutil convert -format UDRW -o ubuntu-19.04 ubuntu-19.04-desktop-amd64.iso
    ls -l ubuntu*    # 생성된 dmg 파일을 확인


### 준비된 파일을 'dd' 명령어를 통해 USB에 복사
![console2](https://user-images.githubusercontent.com/52050941/59879685-3d32a080-93e6-11e9-8e80-8bf9b713dab9.png)

> 마운트된 USB 디스크를 추출함 (그냥 추출하면 안됨)
    diskutil unmountDisk /dev/disk3              # disk3은 "5"에서 확인한 "기기" 명
    sudo dd if=ubuntu-19.04.dmg of=/dev/rdisk3 bs=1m  # rdisk3은 'disk3'의 Raw Device명
> sudo 실행을 위한 패스워드 입력
> 진행 정도를 확인하고 싶으면 "Control+T"를 누르면 확인 가능

### 정상적으로 복사가 되면 다음 화면을 볼 수 있다.  당연히 <추출>을 Click
![eject1](https://user-images.githubusercontent.com/52050941/59879684-3c9a0a00-93e6-11e9-8a9d-1bc68330475d.png)


### 만들어진 부팅디스크를 사용하여 설치 시작






