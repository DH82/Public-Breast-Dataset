# .tcia 파일 ubuntu 다운로드 방법
Target Path : https://www.cancerimagingarchive.net/collection/duke-breast-cancer-mri/

## Download (Ubuntu 20.04)
1. Java 설치 확인
    ```
    java -version
    ```
    - 설치되지 않았을 경우
        ```
        sudo apt update
        sudo apt install openjdk-11-jre
        ```

2. Current NBIA Data Retriever Installation Files 다운로드
    - Path : https://wiki.cancerimagingarchive.net/display/NBIA/Version+4.4.3
        ```
        https://github.com/CBIIT/NBIA-TCIA/releases/download/DR-4_4_3-TCIA-20240916-1/nbia-data-retriever_4.4.3-1_amd64.deb
        ```
    - 파일을 다운로드 받은 후, 설치해 준다.
        ```
        sudo dpkg -i nbia-data-retriever_4.4.3-1_amd64.deb
        ```

3. 실행 파일 경로 확인
    - nbia-data-retriver 위치 확인
        ```
        dpkg -L nbia-data-retriever | grep bin
        ```
        ![png](./PNG/Dukepath.png)
        - 위와 같을 경우, /opt/nbia-data-retriever/bin/nbia-data-retriever에 저장되어 있음.
    - 환경 변수에 PATH 설정
        - 임시 추가
            ```
            export PATH=$PATH:/opt/nbia-data-retriever/bin
            ```
        - 영구 적용
            ```
            echo 'export PATH=$PATH:/opt/nbia-data-retriever/bin' >> ~/.bashrc
            source ~/.bashrc
            ```
    - 설치 확인
        ```
        nbia-data-retriever
        ```
        - 실행이 되면, 정상적으로 설치가 완료된 것.

4. 실행
    - Guide : https://wiki.cancerimagingarchive.net/display/NBIA/NBIA+Data+Retriever+Command-Line+Interface+Guide
        - 위의 링크를 참고하여, 파일 실행.
            - Form
                ```
                nbia-data-retriever --cli {tcia 저장 위치} -d {download 위치}
                ```
            - Example

                ```
                nbia-data-retriever --cli /home/ldh/Duke-Breast-Cancer-MRI_v2_20220609.tcia -d /data/nas/Duke-Breast-Cancer-MRI
                ```

## Error
1. HTTP Error code : 502가 발생할 경우.
    ![PNG](./PNG/DukeError.png)
    - 서버가 터진 것으로 몇 시간 후에 다시 실행.
    ![PNG](./PNG/DukeErrorImage.png)