# Genshin Voice Manager

해당 프로젝트는 보이스 모드의 생성 및 관리를 손쉽게 하기위한 GUI 툴입니다.

### 주의사항

1. 면책 조항

    - 이 프로그램을 사용하는 동안 발생하는 문제에 대해서는 일체의 책임을 지지 않습니다.
    - 백업은 필수입니다. 업데이트 중에 복구할 수 있도록 백업을 철저히 해주시기 바랍니다.

2. 백업 기능관련

    - 메인 메뉴의 백업 기능은 최초 1회는 반드시 수행하여 주십시오.
    - 백업을 하지 않으면 파일 손실의 위험이 있습니다.
    - 해당 백업기능은 파일 이동을 기반으로 합니다. 하지만, 여러번의 참조가 있어 문제가 발생할수 있어, 별도의 백업을 권장합니다.

3. 프로그램이 실행되는 동안 중간에 강제로 종료하지 마십시오.
    - 이로 인해 원본 파일이 손상될 수 있습니다.

<details>
<summary>스크린 샷</summary>
<img style="width: 380px; height: 640px; display: "inline"" src="./imgs/pageMain.webp"/>
<img style="width: 380px; height: 640px; display: "inline"" src="./imgs/pageModmanage.webp"/>
<img style="width: 380px; height: 640px; display: "inline"" src="./imgs/pageModCreate.webp"/>
<img style="width: 380px; height: 640px; display: "inline"" src="./imgs/pageSettting.webp"/>
</details>

### 설치법

다음 3가지 방법 중 골라서 사용하시면 됩니다.

1. 최신버전 exe 파일 [다운로드](https://oo.pe/https://github.com/Insiro/GenshinVoiceManager/releases/latest)
2. 코드 직접 실행

```cmd
git clone https://github.com/Insiro/GenshinVoiceManager.git
cd GenshinVoiceManager
pip3 install -r requirement.txt # pipenv install  & pipenv shell로 대치 가능
python main.py
```

3. 직접 exe 빌드

```cmd
git clone https://github.com/Insiro/GenshinVoiceManager.git
cd GenshinVoiceManager
pip3 install -r requirement.txt # pipenv install  & pipenv shell로 대치 가능
build.cmd
```

## 사용법

1. 프로그램의 위치는 게임 폴더 안에 존재하면 안됩니다.
2. 프로그램을 처음 실행하면 Genshin Impact 실행 파일이 있는 폴더 경로를 입력해야 합니다.  
   이는 Genshin Impact 실행 파일 (GenshinImpact.exe)이 위치한 폴더여야 합니다.  

3. 프로그램을 실행하면 아래와 같이 한 폴더 안에 파일들이 생성됩니다.  
   이를 고려하여 별도의 폴더를 만들어서 프로그램을 실행해주세요.  
   ![alt text](./imgs/appFolder.webp)

### 모드 생성 및 적용법

1. 설정 메뉴에서 원하는 음성을 선택합니다.
   이는 모드가 적용될 음성의 언어를 설정하는 것으로, 한국어, 일본어, 영어 등을 선택할 수 있습니다.
2. 메인 메뉴로 돌아가서 백업을 수행합니다.
3. 모드를 생성하려면 다음 단계를 따릅니다.
    1. 모드를 생성할 폴더인 모드소스 폴더(기본값: ./resources/mods)에 모드 파일을 넣습니다.
    2. 베이스 모드를 선택합니다.
    3. 적용할 모드 소스를 선택합니다. 여러 개를 선택할 수 있습니다.
    4. 모드의 이름을 정합니다.
    5. "모드 생성" 버튼을 클릭하고 생성이 완료될 때까지 기다립니다.
4. 메인 메뉴로 돌아가서 적용할 모드를 선택하고 적용합니다.
5. modState 메시지를 확인하여 [`모드이름` 적용됨] 메시지를 확인합니다.

### 페이지별 설명

1. 메인화면

    - Mod State: 현재 활성화된 모드와 파일의 상태를 보여주는 공간입니다.
        - 모드 적용: 왼쪽의 드롭다운 메뉴에서 선택한 후 적용 버튼을 누르면 해당 모드가 적용됩니다.
        - 복구 symlink, move 방식: 원신 업데이트마다 백업 후 업데이트를 잊지 말아주세요. 백업은 실제 파일을 백업하는 것이 아니라 파일을 가리키는 바로가기를 만들어 용량을 절약합니다.
    
    | 키워드 | 설명 |
    | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | symlink란 | 파일은 실제 위치에 없지만 컴퓨터가 그 위치에 있는 것처럼 인식하는 것입니다. 바로가기 삭제는 문제가 없지만 실제 파일을 수정하면 실제 파일도 수정됩니다. |
    | move모드  | 파일을 옮겨서 복구하는 방식입니다. 신캐릭터가 추가되면 다시 모드를 만들어야 합니다.                                                                    |

2. 모드관리
    - 여기에는 사용자가 만든 모드들이 나타납니다.
    - 하나씩 선택하고 아래 버튼으로 모드를 삭제할 수 있습니다.

3. 모드 생성
    - 베이스 모드를 선택하고 모드를 생성합니다. 기본값은 BackUp입니다.
    - 모드를 생성하면 해당 모드가 모드소스 폴더에 추가되어 중복 적용이 가능합니다.
    - 모드소스 폴더의 기본값은 `resources/mods`입니다. 설정에서 변경할 수 있습니다.
    - 모드는 압축을 푼 폴더 단위로 생성해야 합니다.
    <details>
        <summary>resource/mods 폴더 내부 스크린 샷</summary> 
        <img  display: "inline"" src="./imgs/modsfolder1.webp"/>
        <img  display: "inline"" src="./imgs/modsfolder2.webp"/>
    </details>

4. 설정
    - Locale: 언어 설정입니다. 변경 시 재실행해야 합니다.
    - Voice: 설치된 언어가 표시됩니다. 모드는 선택한 언어에만 반영됩니다.
    - Resource: 프로그램의 기본 관리 폴더입니다.
    - Source: 모드 소스의 위치입니다. 기본값은 `./resources/mods`입니다.
    - Temp: 임시 파일이 저장되는 폴더입니다.
    - Backup: 원본 음성 파일이 저장되는 폴더입니다. 게임 설치 경로와 동일한 디스크에 설정하는 것이 권장됩니다.

5. 테마  
config.json 파일에서 theme 값을 변경하여 테마를 변경할 수 있습니다. 다크 테마는 글씨가 잘 보이지 않을 수 있습니다.  
다음은 사용 가능한 테마 목록입니다:

    - dark_amber.xml
    - dark_blue.xml
    - dark_cyan.xml
    - dark_lightgreen.xml
    - dark_pink.xml
    - dark_purple.xml
    - dark_red.xml
    - dark_teal.xml
    - dark_yellow.xml
    - light_amber.xml
    - light_blue.xml
    - light_cyan.xml
    - light_cyan_500.xml
    - light_lightgreen.xml
    - light_pink.xml
    - light_purple.xml
    - light_red.xml
    - light_teal.xml
    - light_yellow.xml
