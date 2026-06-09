# Tailscale
- WireGuard 기반으로 동작하는 가상 사설망.
- Tailscale에 로그인 → 장치 등록 → 각 장치에 Tailscale IP 부여 방식으로 서비스가 이루어짐.
- 장치 간 자동 연결을 지원하며 가능하면 직접 통신(P2P)을 시도 함, 안 되면 중계 방식으로 접속 함.

## 설치 및 사용 방법.

### Ubuntu Server
1. 파일 설치
    ```
    curl -fsSL https://tailscale.com/install.sh | sh
    ```

2. 실행
    ```
    sudo tailscale up
    ```
- 현재 med.ai.ncc@gmail.com 계정을 메인으로 연결을 할당함.
- Tailscale는 3개의 계정까지 연결을 무료로 지원함.

3. 할당된 IP
![PNG](./PNG/TailscaleMachines.png)
    - Workstation1 : 100.65.255.57
    - Workstation2 : 100.118.211.34

4. Tag 설정
    ```
    sudo tailscale up --advertise-tags=tag:workstation
    ```

### [Window Client](https://tailscale.com/download/windows)
1. 윈도우에 Tailscale 앱을 설치함.
2. 개인 계정으로 로그인을 완료하고, 회사 계정(IP)에 접속을 함.
    ![PNG](./PNG/TailscaleAccount.png)
3. SSH 연결을 시도하면 접속이 완료됨.
    - Ex) ubuntu@100.65.255.57

## ACLS 보안 설정.
![PNG](./PNG/TailscaleACLS.png)

- 관리자 계정(med.ai.ncc@gmail.com)에서 ACLS 설정에 계정을 추가해야 SSH 접속이 가능해짐.
- Workstation tag를 지정한 기기만 접속이 가능함.
- Workstation tag에 접속 가능한 계정은 ACLS rule에 추가해야 함.

## Tailscale 삭제 방법
```
sudo tailscale logout
sudo tailscale down
sudo systemctl stop tailscaled
sudo apt remove --purge tailscale
sudo rm -rf /var/lib/tailscale /etc/default/tailscaled /etc/systemd/system/tailscaled.service.d
```

## Tailscle USER 추가 Link
- 유저 초대를 이용해서 사용자를 추가할 수 있음.
    ![PNG](./PNG/TailscaleUsers.png)
- [Github 요금제](https://tailscale.com/blog/community-github-pricing)
    - Github Organizations에 Public Repositories가 OSI license로 저장되어 있으면 무료 플랜이 지정 가능함.

## 응용
- 검진동 5층에서 연결할 때, 연구동 1층 컴퓨터에 원격 접속하지 않아도 접속이 가능해짐.
- 1기기 동시에 접속이 안되는 것으로 알려져(확인 안됨됨), 연구동에서 접속을 할 때는 기존 처럼 접속을 하는 것이 추천됨.
- Workstation을 인터넷을 통해 연결하기 때문에 Wifi 공유기 문제가 발생하지 않을 것으로 생각되나, 연결 끊김이 발생함.
    - 공유기의 Timeout과 관련해서 설정이 문제가 있거나, 공유기의 포트 부분이 문제가 있지 않을까 생각이 됨.