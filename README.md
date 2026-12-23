# agx32devkit-flash-image

[agx32devkit-build-image](https://github.com/JunghanShin/agx32devkit-build-image)로 만든 플래시 이미지를 **Jetson AGX Orin Developer Kit에 쓰는** 스크립트입니다. 이미지를 만들지는 않습니다. 처음부터 첫 부팅까지의 순서는 [agx32devkit-build-image README의 빠른 시작](https://github.com/JunghanShin/agx32devkit-build-image#빠른-시작)에 있습니다.

저장 위치(NVMe 또는 eMMC)는 이미지를 만들 때 정해지고, 이 스크립트는 작업 폴더의 `agx-image.info`를 읽어 같은 곳에 씁니다.

| 저장 위치 | 쓰는 곳 | eMMC |
|---|---|---|
| `nvme` | QSPI 부트로더, NVMe SSD | 그대로 둠 |
| `emmc` | QSPI 부트로더, eMMC | **전체를 새로 씀** |

QSPI 부트로더는 두 경우 모두 바뀝니다. NVMe에 설치해도 eMMC의 예전 시스템이 그대로 부팅된다는 보장은 없으니, 필요한 데이터는 미리 백업합니다.

## 준비

- 이미지를 만든 것과 **같은 Ubuntu 22.04** PC 또는 가상 머신. WSL2는 쓰지 않습니다.
- USB-C **데이터** 케이블. 보드의 **40핀 헤더 옆 USB-C 포트**에 연결합니다.
- `nvme`면 M.2 Key M 슬롯의 NVMe SSD (전원을 켜기 전에 꽂음)

## 설치

```bash
cd ~ && git clone https://github.com/JunghanShin/agx32devkit-flash-image.git
```

## 사용법

1. 전원을 끄고 USB-C를 연결합니다.
2. **Force Recovery** 버튼을 누른 채 **Power** 버튼을 눌렀다 떼고, Force Recovery를 뗍니다.
3. `0955:7023`이 `480M`으로 보이는지 확인합니다.
   ```bash
   lsusb -t
   ```
4. 씁니다. 도중에 USB 장치가 새로 잡히면 **가상 머신**에 연결합니다.
   ```bash
   ~/agx32devkit-flash-image/agx32devkit-flash-image.sh -w ~/agx-work
   ```
5. `Flash finished`가 나오면 끝입니다. 보드가 스스로 켜지지 않으면 Power 버튼을 누릅니다.

## 옵션

| 옵션 | 설명 |
|---|---|
| `-w 폴더` | `agx32devkit-build-image.sh`가 쓴 작업 폴더 (기본: `WORK_DIR`, 없으면 현재 폴더) |
| `--erase` | 쓰기 전에 보드의 저장 장치를 **모두** 지움. A603과 달리 **eMMC도 포함**되므로 `nvme` 설치에서도 eMMC 데이터가 없어짐 |
| `-h` | 사용법 출력 |

## 문제 해결

| 증상 | 조치 |
|---|---|
| `Finished flash images are missing` | 이미지를 만든 작업 폴더를 `-w`로 지정합니다. 이미지 생성이 중간에 끊긴 경우에도 나옵니다. |
| `Need a 480 Mbps recovery device` (`speed=missing`) | 리커버리 모드로 다시 들어갑니다. 가상 머신이면 장치 연결을 확인합니다. A603(Orin NX)이 연결된 경우에도 나옵니다. |
| `Need a 480 Mbps recovery device` (`speed=5000`) | PC의 USB 2.0 포트나 USB 2.0 허브를 씁니다. |
| `The board did not find the NVMe SSD` | 전원을 끄고 SSD를 다시 꽂습니다. SATA M.2는 안 됩니다. |

로그는 작업 폴더의 `flash-image.log`, 보드 쪽 로그는 `Linux_for_Tegra/initrdlog/`에 있습니다.

## 상태

- 2026-12-23 AGX Orin 32GB devkit의 NVMe SSD에 쓰고 부팅까지 확인했습니다.
- 아직 확인하지 않은 것: eMMC 설치, `--erase`.
