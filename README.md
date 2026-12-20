# PrunePie 배포

작업이 끝난 Git 워크트리와 브랜치, 오래된 캐시와 빌드 결과물을 정리하는 macOS 앱 PrunePie의 배포 파일을 올리는 저장소입니다. 소스 코드는 이 저장소에 없습니다.

## 설치하기

macOS 14 이상에서 사용할 수 있습니다. [Releases](https://github.com/will-kim-querypie/PrunePie-releases/releases/latest)에서 `.dmg`를 내려받아 열고 **PrunePie**를 **Applications** 폴더로 드래그하세요. Apple Silicon과 Intel Mac 모두 같은 파일을 사용합니다.

설치한 뒤에는 앱이 하루에 한 번 새 버전을 확인합니다. 새 버전이 있으면 사이드바에 **업데이트** 버튼이 나타납니다.

## 파일 확인하기

모든 DMG는 Developer ID로 서명되고 Apple 공증을 받습니다. 각 릴리스에는 SHA-256 체크섬과 앱이 읽는 업데이트 피드(`appcast.xml`)가 함께 올라갑니다.

```sh
shasum -a 256 -c PrunePie-<버전>-universal.dmg.sha256
```
