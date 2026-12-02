# Kodak DCS Photo Desk Tribute

**PhotoDesk (Tribute)** brings Kodak DCS Photo Desk 4.3 back to modern Windows and Macs.
It is a native, cross-platform reimplementation for opening and developing Kodak DCS raw files
with the same interface, the same workflow and Kodak's original colour profiles.

Current version: **0.6.2** ([release notes](../../releases/tag/v0.6.2))

[한국어 안내는 아래에 있습니다.](#한국어)

## Download

Get the latest build from [Releases](../../releases/latest).

| Platform | File |
|---|---|
| Windows 10/11 (x64) | `PhotoDesk-Tribute-0.6.2-windows-x64.zip` |
| macOS 15 or later (Apple Silicon) | `PhotoDesk-Tribute-0.6.2-macos15-arm64.zip` |
| macOS 15 or later (Intel) | `PhotoDesk-Tribute-0.6.2-macos15-x86_64.zip` |

The SHA-256 checksums of the files are listed in each release's notes.

### Windows

1. Unzip the file anywhere. It contains a single `PhotoDesk.exe`.
2. Run `PhotoDesk.exe`.
3. Windows SmartScreen may warn about an unknown publisher on first start. Choose **More info → Run anyway**.
4. Run PhotoDesk as a normal user, not as administrator: Windows blocks drag and drop from Explorer
   into programs running as administrator.

### macOS

1. Unzip the file and move `PhotoDesk.app` to **Applications**.
2. The app is ad-hoc signed and not notarized by Apple. On first start,
   **right-click (Control-click) the app → Open → Open**.
   If macOS says the app is damaged, run this once in Terminal:
   ```
   xattr -dr com.apple.quarantine /Applications/PhotoDesk.app
   ```

The Mac builds declare macOS 15.0 as their minimum, and every binary in them was checked against it.
They were run on a newer macOS on Apple Silicon. They were not run on macOS 15 itself. The Intel
build was run only under Rosetta.

## What's new in 0.6.2

- **White point** can be adjusted for every Kodak DCS raw file (DCS460C/560C/660C/760C, Pro Back 645 and
  others), without turning on *Unlock All Camera Features*. For models other than the Pro 14n/SLR it is an
  approximation along the illuminant locus.
- **Drag to open:** drop a file onto the grey workspace or any window to open it for editing; drop a folder
  to open it as a contact sheet. To copy or move files into a contact sheet, hold Ctrl (copy) or Shift (move),
  or drag with the right mouse button and choose from the menu.
- **Faster thumbnails:** colour conversion tables are kept on disk and reused on later starts (same output).
  In one test, a folder of 18 images took 13 s to show all thumbnails before, 7 s on first open now, and
  1.4 s after a restart. Cache location: `%APPDATA%\PhotoDesk\cache\lut` (Windows),
  `~/Library/Application Support/PhotoDesk/cache/lut` (macOS); the 32 most recent tables are kept.

## Features

- The original interface: menus, toolbar, contact sheets, image windows, image controls and info panels,
  dialogs, cursors and icons, in all 10 original languages (including Korean).
- Kodak DCS raw files, including the raw TIFF files of older bodies such as the DCS460/560/660.
- Kodak colour processing with the original ICC profiles: camera/lighting source corrections, ERIMM,
  every installed Look and RGB working spaces.
- Exposure, tone, white balance (preset/click/auto), colour balance, white point, noise reduction,
  sharpening, lens optimization (with manual red/blue edge correction), crop and rotation;
  settings copy/paste and undo/redo.
- Finished TIFF/JPEG files (for example TIFFs saved by the original Photo Desk): exposure, manual edge
  colour correction, crop and rotation, keeping 16-bit precision and the embedded ICC profile.
  White balance, Looks, noise and sharpening need the original raw file.
- JPEG/TIFF export with IPTC and EXIF (including GPS), printing and contact sheets, white balance (.wb) files.
- Batch conversion from the command line: `PhotoDesk convert <files|folders> -o <output folder>`.

The original help files are not included, so **Help Topics** reports that no help file is available.

## Disclaimer

This is an unofficial, non-commercial tribute made by a Kodak DCS user. It is not affiliated with,
endorsed by or supported by Eastman Kodak Company. Kodak, DCS and Photo Desk are trademarks of their
respective owners.

Kodak DCS Photo Desk was discontinued and is no longer offered on Kodak's website. To keep the original
colour rendition, the builds contain Kodak's colour profiles, the official translation table and the
interface resources (dialog layouts, menus, bitmaps and strings) of the original program. The original
program code and help files are not included.

The software is provided "as is", without warranty of any kind. Keep copies of your original raw files.

---

## 한국어

**PhotoDesk (Tribute)** 는 Kodak DCS Photo Desk 4.3을 최신 Windows와 Mac에서 다시 쓸 수 있도록 새로 구현한
프로그램입니다. Kodak DCS raw 파일을 원본과 같은 화면, 같은 작업 방식, Kodak 원본 색 프로파일로 열고 현상합니다.

현재 버전: **0.6.2** ([릴리즈 노트](../../releases/tag/v0.6.2))

### 다운로드

[Releases](../../releases/latest)에서 최신 버전을 받습니다.

| 플랫폼 | 파일 |
|---|---|
| Windows 10/11 (x64) | `PhotoDesk-Tribute-0.6.2-windows-x64.zip` |
| macOS 15 이상 (Apple Silicon) | `PhotoDesk-Tribute-0.6.2-macos15-arm64.zip` |
| macOS 15 이상 (Intel) | `PhotoDesk-Tribute-0.6.2-macos15-x86_64.zip` |

파일 체크섬(SHA-256)은 각 릴리즈 노트에 있습니다.

### Windows

1. 원하는 곳에 압축을 풉니다. 안에는 `PhotoDesk.exe` 하나만 있습니다.
2. `PhotoDesk.exe`를 실행합니다.
3. 처음 실행할 때 SmartScreen 경고가 나오면 **추가 정보 → 실행**을 누릅니다.
4. 관리자 권한이 아닌 일반 권한으로 실행하세요. 관리자 권한으로 실행한 프로그램에는 Windows가 탐색기의 끌어 놓기를 막습니다.

### macOS

1. 압축을 풀고 `PhotoDesk.app`을 **응용 프로그램** 폴더로 옮깁니다.
2. 애드혹 서명만 되어 있고 Apple 공증은 받지 않은 앱이라, 처음에는 **앱을 우클릭(Control-클릭) → 열기 → 열기**로 실행합니다.
   "손상되었습니다"라고 나오면 터미널에서 한 번 실행합니다.
   ```
   xattr -dr com.apple.quarantine /Applications/PhotoDesk.app
   ```

Mac 빌드는 최소 OS를 macOS 15.0으로 선언했고, 포함된 모든 실행 파일이 15.0 이하를 요구하는지 검사했습니다.
실행은 Apple Silicon의 더 새로운 macOS에서 했으며 macOS 15 자체에서는 실행해 보지 않았습니다. Intel 빌드는 Rosetta에서만 실행했습니다.

### 0.6.2 변경 사항

- **화이트포인트:** 모든 Kodak DCS raw 파일(DCS460C/560C/660C/760C, Pro Back 645 등)에서 *전체 기능 잠금 해제* 없이 조절할 수 있습니다.
  Pro 14n/SLR 이외 기종은 조명 궤적을 따라 근사한 색온도입니다.
- **끌어서 열기:** 파일을 회색 작업 영역이나 열린 창에 끌어 놓으면 보정 창이, 폴더를 끌어 놓으면 컨택트 시트가 열립니다.
  컨택트 시트로 파일을 복사·이동하려면 Ctrl(복사)·Shift(이동)를 누르거나 오른쪽 버튼으로 끌어 메뉴에서 고릅니다.
- **섬네일 속도:** 색 변환표를 디스크에 보관해 다음 실행부터 다시 만들지 않습니다(결과 동일). 한 테스트에서 18장 폴더의
  섬네일이 모두 나오기까지 기존 13초 → 처음 열 때 7초, 재실행 후 1.4초였습니다.
  보관 위치: Windows `%APPDATA%\PhotoDesk\cache\lut`, macOS `~/Library/Application Support/PhotoDesk/cache/lut`(최근 32개 유지).

### 기능

- 원본과 같은 화면: 메뉴, 툴바, 컨택트 시트, 이미지 창, 이미지 조절·정보 패널, 대화상자, 커서, 아이콘. 원본의 10개 언어(한국어 포함).
- Kodak DCS raw 파일. DCS460/560/660 같은 구형 기종의 TIFF 형식 raw도 엽니다.
- 원본 Kodak ICC 프로파일로 색 처리: 카메라·광원별 Source Correction, ERIMM, 설치된 모든 Look, RGB 작업 색 공간.
- 노출, 톤, 화이트 밸런스(사전 설정/클릭/자동), 컬러 밸런스, 화이트포인트, 노이즈 제거, 샤프닝, 렌즈 최적화(수동 적색·청색 주변부 보정 포함),
  트리밍, 회전. 설정 복사/붙여넣기, 실행 취소/다시 실행.
- 완성 TIFF/JPEG 파일(원본 Photo Desk가 저장한 TIFF 등): 노출, 수동 주변부 색 보정, 트리밍, 회전. 16비트 정밀도와 내장 ICC를 유지합니다.
  화이트 밸런스, Look, 노이즈, 샤프닝은 원본 raw 파일이 있어야 합니다.
- JPEG/TIFF 내보내기(IPTC, GPS 포함 EXIF), 인쇄와 컨택트 시트, 화이트 밸런스(.wb) 파일.
- 명령줄 일괄 변환: `PhotoDesk convert <파일|폴더> -o <출력 폴더>`.

원본 도움말은 포함하지 않아 **도움말 항목**을 누르면 도움말 파일이 없다고 나옵니다.

### 면책

Kodak DCS 사용자가 만든 비공식·비상업 트리뷰트입니다. Eastman Kodak Company와 관계가 없으며, Kodak의 승인이나 지원을
받지 않았습니다. Kodak, DCS, Photo Desk는 각 소유자의 상표입니다.

Kodak DCS Photo Desk는 단종되어 지금은 Kodak 홈페이지에서도 받을 수 없습니다. 원본과 같은 색을 지키기 위해 Kodak 색 프로파일,
공식 번역표, 원본 프로그램의 화면 리소스(대화상자 배치, 메뉴, 비트맵, 문자열)를 포함했습니다. 원본 프로그램 코드와 도움말은
포함하지 않았습니다.

이 소프트웨어는 어떠한 보증도 없이 "있는 그대로" 제공됩니다. 원본 raw 파일은 따로 보관하세요.
