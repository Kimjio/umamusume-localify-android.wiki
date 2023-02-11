## 범례

- ✅ 지원, 정상 작동
- 🤔 지원하나, 해당 모듈과는 관련 없이 앱이 작동하지 않음
- ⚙️ 확인 중
- ❌ 지원하지 않거나, 설치가 불가능

## 지원 VM 목록

| 이름 | VM 버전 | Android 버전 | 지원 여부 | 비고 |
|------|--------|--------------|----------|------|
| Mumu | 12.0.4.0 | 12.1 | ✅ |
| Nox | 7.0.3.8 | 9 | ✅ | 소리 딜레이 있음 (VM 문제) |
| BlueStacks | 5.10 | 9 | ✅ | ramdisk의 init.zygote*.rc 수정으로 Zygisk 구동 가능 |
| BlueStacks | 5.10 | 11 | ✅ | /system/etc/init.d/hw에 있는 init.zygote*.rc 수정으로 Zygisk 구동 가능 |
| MEmu | 8.0.2 | 9 | ❌ | Magisk 작동안함 |
| Windows Subsystem for Android | 2204 | 12.1 | 🤔 | Cygames 로고 표시 후 다음으로 넘어가지 않음 |
| LDPlayer | 9.0.28 | 9 | ✅ |
| Waydroid | 1.3.4 | 11 (18.1_20230128-2) | ✅ | Arch Linux / xanmod |