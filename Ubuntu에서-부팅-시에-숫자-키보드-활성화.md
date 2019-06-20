
### Global Setting 값을 CLI로 변경하는 방법

#### root 권한 획득
    sudo -i
#### Adding to Access Control List on X
    xhost +SI:localuser:gdm
#### Swith to gdm(GNOME Display Manager) user
    su gdm -s /bin/bash
#### 'dconf database' 값 변경
    gsettings set org.gnome.settings-daemon.peripherals.keyboard numlock-state 'on'
    gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click true



### Global Setting 값을 GUI로 변경하는 방법

#### dconf-editor 설치
    sudo get install dconf-editor

#### root 권한으로 dconf-editor 실행
    sudo dconf-editor

#### 'system 설정 값' 항목의 기본 값 변경
    org.gnome.settings-daemon.peripherals.keyboard numlock-state : 'on'
    org.gnome.desktop.peripherals.touchpad tap-to-click : true

