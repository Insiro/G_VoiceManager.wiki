# GVM CLI 버전 사용법

1. 의존성 설치
   `pip3 install -r requirement.txt`
2. 실행
   `python main.py`

### config.json 수정

![alt text](./imgs/config.webp)

1. 압축해제 및 설정
   압축해제하면 아래 처럼 폴더가 보입니다.

    모드 소스 위치 기본값은 `.\resources\mods`입니다.  
     해당 위치에 이렇게 모드를 압출풀어서 두면됩니다.  
     ![mods1](./imgs/modsfolder1.webp)  
     ![mods2](./imgs/modsfolder2.webp)

2. 프로그램 실행 및 설정
   필요시경로의 수정이 가능힙니다.  
   ![alt text](./imgs/cli_mconfig.webp)
3. 원본 백업(2번 메뉴)  
   최초 1회는 반드시 해야합니다, 안하면 애초에 동작이 안됩니다.  
   다만, 현재 테스트중이라, 문제생길수있으니 추가로 따로 백업을 권장합니다.
4. 모드 파일 생성
    1. 기반 모드 선택 : 기존 모드 위에 덮어쓰기가 가능합니다
    2. 모드 소스 선택
    3. 모드 생성
5. 모드 적용
6. 모드 복구
   업데이트시 복구후, 모드를 재생성 해야합니다.

### 기본 메뉴

1. 설정
2. 원본 백업
3. 모드 적용
4. 원본 복구
5. 모드 파일 생성  
   ![alt text](./imgs/cli_main.webp)

### 모드 생성 메뉴

1. 기반 모드 선택(미선택지 백업본사용)
2. 모드 소스 추가
3. 모드 소스폴더 비우기
4. 모드 생성  
   ![alt text](./imgs/cli_mod.webp)





### Desc configuration

| name             | desc                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------ |
| temp path        | Path for Temprary file save                                                                |
| resource path    | Path for Save Resource files like `Generated Sound File`                                   |
| genshin path     | Genshin GameData Path                                                                      |
| mods source path | Mod Source folders saved path                                                              |
| backup path      | Path for Original Sound File will saved, **Recommand to Set same drive with Genshin Path** |
| voice_lang       | Voice Language for apply mod                                                               |
| locale           | display locale, Currently support code are [`en`, `kr`]                                    |

<details><summary>Json Example</summary>
    
```json
{
    "temp_path": ".\\temp",
    "resource_path": ".\\resources",
    "genshin_path": "C:\\Program Files\\Genshin Impact\\Genshin Impact game",
    "mod_sources_path": ".\\resources\\mods",
    "voice_lang": "Japanese",
    "backup_path": ".\\resources\\backup",
    "locale": "en"
}
```