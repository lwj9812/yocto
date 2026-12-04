# Yocto 5.0.10 (Scarthgap, aarch64) Air-Gapped LDAP, Crontab & AutoFS Bundle

패키지 피드와 외부 인터넷이 없는 **Yocto Linux 5.0.10 (`aarch64`, `glibc 2.39`)** 폐쇄망 서버에 **LDAP(CLI + NSS/PAM)**, **Crontab(`cronie` / 정적 `busybox`)**, **AutoFS(`autofs 5.1.7` + LDAP/NFS/Bind 플러그인)** 를 기존 OS 파일 덮어쓰기 없이 `/opt` 경로로 안전하게 격리 설치하기 위한 오프라인 번들 저장소입니다.

## 구성 파일

| 경로 | 설명 | 크기 |
| :--- | :--- | :--- |
| `yocto-ldap-cron-autofs-isolated-aarch64.tar.gz` | `/opt/ldap`, `/opt/cron`, `/opt/autofs`, `/opt/yocto-installer` 완전 격리 설치 번들 (`DT_RPATH` 고정, 94개 `aarch64` ELF 검증 완료) | 9.78 MB |
| `yocto-ldap-cron-autofs-isolated-aarch64.tar.gz.sha256` | 번들 무결성 검증용 SHA256 체크섬 | - |
| `packages/*.rpm` | 공식 AlmaLinux 9 (`BaseOS`·`AppStream`) 및 EPEL 9 `aarch64` 원본 RPM 패키지 39개 (최대 요구 심볼 `GLIBC_2.34 <= 2.39`) | 10.62 MB |

## 외부 PC에서 단일 번들만 바로 다운로드

```sh
curl -LO https://raw.githubusercontent.com/lwj9812/yocto/main/yocto-ldap-cron-autofs-isolated-aarch64.tar.gz
curl -LO https://raw.githubusercontent.com/lwj9812/yocto/main/yocto-ldap-cron-autofs-isolated-aarch64.tar.gz.sha256
```

## 폐쇄망 Yocto 서버 설치 절차

```sh
# 1. 무결성 검증 및 /opt 격리 배치 (기존 OS 파일 무변경)
sha256sum -c yocto-ldap-cron-autofs-isolated-aarch64.tar.gz.sha256
tar -xzpf yocto-ldap-cron-autofs-isolated-aarch64.tar.gz -C /

# 2. 읽기 전용 사전 점검 (아키텍처, glibc, 루트 FS ro/rw, PAM/systemd, 커널 autofs 지원 확인)
/opt/yocto-installer/preflight.sh

# 3. 안전 격리 설치 (LDAP CLI + Crontab(cronie 또는 static busybox 자동 선택) + AutoFS)
/opt/yocto-installer/install.sh --all-safe

# (개별 선택 옵션)
# /opt/yocto-installer/install.sh --ldap-cli
# /opt/yocto-installer/install.sh --cron-busybox   # 또는 --cron-cronie
# /opt/yocto-installer/install.sh --autofs
#
# (선택) OS 계정 조회 및 SSH/PAM LDAP 로그인 연동 (별도 root SSH 세션 유지 필수)
# /opt/yocto-installer/install.sh --ldap-nss-pam

# 4. PATH 반영 및 전수 동작 검증
. /etc/profile.d/opt-yocto-ldap-cron.sh
/opt/yocto-installer/verify.sh
```

## AutoFS 주요 참고사항

* 플러그인 경로(`/usr/lib64/autofs` → `/opt/autofs/lib/autofs`), non-usrmerge Yocto용 `/usr/bin/{mount,umount}` 링크, `/etc/netconfig`(`libtirpc`용)는 `install.sh --autofs`가 자동 점검·구성하며 롤백 시 원복됩니다.
* `libsystemd.so.0`이 `/opt/autofs/lib`에 격리 포함되어 `systemd` 환경과 SysV init 환경 모두에서 `automount`가 동작합니다.
* 실제 마운트 동작을 위해 타깃 Yocto 커널에 `CONFIG_AUTOFS_FS` (`autofs`/`autofs4`)가 활성화되어 있어야 하며, NFS 자동 마운트 사용 시 서버에 `mount.nfs`가 필요합니다.

## 롤백 (완전 원복)

```sh
/opt/yocto-installer/uninstall.sh
```
