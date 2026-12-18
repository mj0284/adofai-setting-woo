# ADOFAI setting (woo)

얼불춤(A Dance of Fire and Ice) 모드와 맵을 PC방 같은 새 PC에 한 번에 설치하는 프로그램입니다.
[mj0284/adofai-setting](https://github.com/mj0284/adofai-setting) 과 같은 설치기에 다른 모드·맵 묶음을 담은 버전입니다.

## 사용법

1. 얼불춤을 끈 상태에서 **[ADOFAI_Setting.exe 받기](https://github.com/mj0284/adofai-setting-woo/releases/latest/download/ADOFAI_Setting.exe)**
2. 실행하면 최신 릴리스에서 모드 데이터를 받아 옵니다.
   서명 안 된 exe 라서 Windows 경고가 뜨면 **추가 정보 → 실행** 을 누르세요.
3. 얼불춤 폴더가 맞는지 확인하고 **설치**
   - 모드 → 게임 폴더 (Doorstop · Unity Mod Manager · 필요한 모드(JALib 등) 자동 설치)
   - 맵 → `문서\[ADOFAI CUSTOM]`
   - 다 끝나면 설치 완료 창만 뜨고, 확인을 누르면 설치기가 자동으로 꺼집니다.
4. 게임 실행 후 `Ctrl+F10` 으로 모드 매니저를 열 수 있습니다.

## 포함된 것

- 모드: JALib · LineKeyViewer · PACL2 · Quartz · YouTubeStream (+ Doorstop · Unity Mod Manager)
- 맵: [구글 드라이브 폴더](https://drive.google.com/drive/folders/1HUnLqRso-tTNPR3RQ3Plv1MWeW3Ea4Gv)에 있는 맵 zip 전부 (현재 30개)
  - 설치할 때마다 폴더를 읽으므로, 맵 zip 을 추가하거나 빼면 다음 설치부터 바로 반영됩니다. 폴더는 "링크가 있는 모든 사용자"로 공개되어 있어야 합니다.
  - 드라이브가 막히면(다운로드 한도 등) 릴리스의 맵 백업으로 자동 설치합니다.

## 릴리스 파일

| 파일 | 내용 |
|---|---|
| `ADOFAI_Setting.exe` | 설치기 (실행하면 아래 파일을 받아서 설치) |
| `files.txt` | 설치기가 읽는 파일 목록 (`이름<TAB>크기`) |
| `mods.zip` | `Mods/…` 모드 폴더 + `Game/…` Doorstop · Unity Mod Manager |
| `maps-1.zip`, `maps-2.zip`, … | `[ADOFAI CUSTOM]/…` 맵 백업 (드라이브에서 못 받을 때 사용) |

설치기는 GitHub API 대신 `releases/latest/download/` 링크로 받기 때문에, 한 IP 를 여러 PC 가 같이 쓰는 PC방에서도 요청 수 제한에 걸리지 않습니다.

## 빌드

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1 -Release -Repo mj0284/adofai-setting-woo -ModsDir "<모드 폴더>" -MapsDir "<맵 폴더>" -MapsDrive "<드라이브 폴더 주소>" -ReleaseDir "<출력 폴더>"
```

설치 테스트:

```powershell
powershell -ExecutionPolicy Bypass -File tools\test_release.ps1 -ReleaseDir "<출력 폴더>"
```

## 참고

- 다른 사람이 만든 모드·맵을 그대로 담아 배포합니다. 각 모드·맵의 저작권은 제작자에게 있습니다.
- 공개 저장소라 링크를 아는 사람은 누구나 받을 수 있습니다.
