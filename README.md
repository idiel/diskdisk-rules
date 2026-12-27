# diskdisk-rules

DiskDisk(맥 저장 공간 앱)가 홈 폴더의 무엇이 무엇인지 판단하는 규칙 문서 `rules.json`.

- 원본은 DiskDisk 소스의 `Sources/DiskDiskCore/Resources/rules.json`이고, 여기는 앱이 받아 가는 사본이다. 고칠 때는 원본을 고친 뒤 DiskDisk의 `scripts/publish-rules.sh`로 올린다.
- 문서는 데이터만 담는다. 정리 명령은 `commands`에 ID로 정의된 것만 쓸 수 있고, 지우면 안 되는 경로 막기 같은 안전장치는 앱 코드에 있어서 이 문서로 끌 수 없다.

## 버전

| 값 | 뜻 |
|---|---|
| `format` | 문서 형식. 앱은 자기가 읽을 수 있는 형식만 읽는다. 모양이 바뀔 때만 올린다 |
| `version` | 내용의 판 번호. 고칠 때마다 1씩 올린다. 앱은 지금 쓰는 판보다 높을 때만 바꾼다 |
| `minApp` | 이 문서를 쓸 수 있는 가장 낮은 앱 버전 |

앱은 이 세 값을 먼저 읽고, 형식을 모르거나 앱이 minApp보다 낮으면 나머지를 읽지 않고 지금 규칙을 그대로 쓴다.
