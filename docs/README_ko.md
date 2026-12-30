<div align="center">

[English](../README.md) | **한국어**

<img src="../app-icon.png" width="96" alt="Headland" />

# Headland

### git 저장소를 섬 지도로 그려 주는 git 클라이언트

[![Release](https://img.shields.io/github/v/release/Bogoomi010/headland-releases?style=flat-square&color=8b5cf6)](../../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../../releases/latest)
[![Sponsor](https://img.shields.io/badge/%ED%9B%84%EC%9B%90-GitHub%20Sponsors-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Bogoomi010)

**[내려받기](../../../releases/latest) | [문의](../../../issues) | [후원](https://github.com/sponsors/Bogoomi010)**

<br />

<img src="assets/sea-day.png" width="920" alt="Headland 섬 지도: 비스듬히 내려다본 바다 위에 branch 마다 섬 하나, 섬마다 마을, 현재 branch 에는 금테와 HEAD 칸의 등대" />

</div>

Headland 는 Windows 용 git 클라이언트입니다. branch 하나가 섬 하나, commit 하나가 칸 하나라서 어떤 branch 가 있는지, 어디서 갈라졌는지, 무엇이 merge 됐는지, 아직 push 하지 않은 것이 무엇인지 한눈에 보입니다.

## 지도에 보이는 것

| 바다에서 | git 에서 |
|---|---|
| **섬** | branch. 칸 하나가 commit 하나 |
| **금테와 등대** | 현재 branch 와 HEAD |
| **점선 모래 칸** | 아직 push 하지 않은 commit |
| **안개** | 원격에만 있는 commit |
| **노란 깃발** | 그 칸을 가리키는 다른 branch |
| **화물선** | merge 나 push |
| **우편 비행기** | fetch 나 pull |

<div align="center">
<img src="assets/sea.gif" width="880" alt="움직이는 섬 지도: merge 선을 따라가는 돛단배, 섬 둘레의 물거품, 도는 등대 불빛, 떠올랐다 가라앉는 크라켄" />
</div>

- 휠로 확대, 가운데 버튼으로 끌어 옮기기, 칸에 마우스를 올리면 그 commit 이 보입니다.
- 섬을 다른 branch 의 섬에 끌어다 놓으면 merge, 섬을 더블클릭하면 checkout 합니다.
- 우클릭으로 checkout, merge, rebase, tag, revert, cherry-pick 등을 합니다.
- `Ctrl+F` 로 메시지, 작성자, 해시, 파일, 코드로 commit 을 찾습니다. 섬 지도와 기존 히스토리 모두 됩니다.

## 화면 세 가지

| | |
|---|---|
| **섬 지도** (기본) | 위의 카툰 바다입니다. |
| **심플 섬** | 같은 지도를 평평한 칸과 기본 화면으로 봅니다. 회사처럼 차분한 화면이 필요할 때 ⚙ 설정의 **심플 섬** 을 켜세요. |
| **기존 히스토리** | 익숙한 commit 그래프입니다. ⚙ 설정의 **기존 히스토리** 를 켜세요. |

세 화면 모두 변경사항, commit, pull, push, stash 단추는 같습니다.

## 안전

- 변경 폐기, 삭제, reset, rebase 는 실행할 명령을 먼저 보여 줍니다. force push 와 `reset --hard` 는 없습니다.
- PC 에 있는 git 과 인증 정보를 그대로 씁니다. 비밀번호는 git 에 바로 넘기고 저장하지 않습니다.
- 업데이트는 뒤에서 받고, 모든 업데이트에 서명이 있습니다.

## 설치

Windows 10 이상, 64비트, git 이 `PATH` 에 잡혀 있어야 합니다.

1. [최신 릴리스](../../../releases/latest)에서 `Headland_x.y.z_x64-setup.exe` 를 받습니다.
2. 실행합니다. 사용자 폴더에 설치되어 관리자 권한 창이 뜨지 않습니다.

아직 코드 서명이 없어서 SmartScreen 이 막으면 **추가 정보**, **실행** 을 차례로 누르세요. 언어는 English, 한국어, 日本語, 中文 을 지원합니다.

## 후원

Headland 는 무료이고 유료판이 없습니다. 고마운 마음을 전하고 싶으시면 [GitHub Sponsors](https://github.com/sponsors/Bogoomi010) 에서 후원하실 수 있습니다. 후원해도 열리는 기능은 없고, 후원하지 않아도 괜찮습니다.

## 라이선스

[GPL-3.0-only](../LICENSE). 소스는 [Bogoomi010/headland](https://github.com/Bogoomi010/headland) 에 있습니다. 라이선스는 코드에만 적용되고 Headland 이름과 로고에는 적용되지 않으니, 고친 버전은 이름과 로고를 따로 정해 주세요([TRADEMARK.md](https://github.com/Bogoomi010/headland/blob/main/TRADEMARK.md)). 함께 들어 있는 오픈소스는 각자의 라이선스를 따릅니다(설치 폴더의 `THIRD-PARTY-NOTICES.txt`).

<sub>화면과 녹화: Windows 11, 이전 버전 Headland 의 화면, 시연용 저장소.</sub>
