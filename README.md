# Yocto 5.0.10 (Scarthgap, aarch64) Air-Gapped LDAP & Crontab Bundle

패키지 피드와 외부 인터넷이 없는 **Yocto Linux 5.0.10 (`aarch64`, `glibc 2.39`)** 폐쇄망 서버에 **LDAP(CLI + NSS/PAM)** 및 **Crontab(`cronie` / 정적 `busybox`)** 을 기존 OS 파일 덮어쓰기 없이 `/opt` 경로로 안전하게 격리 설치하기 위한 오프라인 번들 저장소입니다.

## 구성 파일

| 경로 | 설명 | 크기 |
| :--- | :--- | :--- |
| `yocto-ldap-cron-isolated-aarch64.tar.gz` | `/opt/ldap`, `/opt/cron`, `/opt/yocto-installer` 완전 격리 설치 번들 (`DT_RPATH` 고정, 63개 `aarch64` ELF 검증 완료) | 7.31 MB |
| `yocto-ldap-cron-isolated-aarch64.tar.gz.sha256` | 번들 무결성 검증용 SHA256 체크섬 | - |
| `packages/*.rpm` | 공식 AlmaLinux 9 (`BaseOS`·`AppStream`) 및 EPEL 9 `aarch64` 원본 RPM 패키지 26개 (최대 요구 심볼 `GLIBC_2.34 <= 2.39`) | 7.10 MB |

## 폐쇄망 Yocto 서버 설치 절차

```sh
# 1. 무결성 검증 및 /opt 격리 배치 (기존 OS 파일 무변경)
sha256sum -c yocto-ldap-cron-isolated-aarch64.tar.gz.sha256
tar -xzpf yocto-ldap-cron-isolated-aarch64.tar.gz -C /

# 2. 읽기 전용 사전 점검 (아키텍처, glibc, 루트 FS ro/rw, PAM/systemd 확인)
/opt/yocto-installer/preflight.sh

# 3. 안전 격리 설치 (LDAP CLI + PAM 유무에 따라 cronie 또는 static busybox 자동 선택)
/opt/yocto-installer/install.sh --all-safe

# (선택) OS 계정 조회 및 SSH/PAM LDAP 로그인 연동이 필요한 경우 (별도 root SSH 세션 유지 필수)
# /opt/yocto-installer/install.sh --ldap-nss-pam

# 4. PATH 반영 및 전수 동작 검증
. /etc/profile.d/opt-yocto-ldap-cron.sh
/opt/yocto-installer/verify.sh
```

## 롤백 (완전 원복)

```sh
/opt/yocto-installer/uninstall.sh
```
