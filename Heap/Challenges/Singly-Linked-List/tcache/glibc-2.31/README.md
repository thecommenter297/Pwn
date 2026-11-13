## Tải glibc 2.31

**setup-libc.sh**
```bash
#!/usr/bin/env bash
# Only download and extract glibc 2.31 runtime (libc.so.6 + loader).
# Does NOT download, compile, patch, or run any challenge.
set -Eeuo pipefail

HERE="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P)"
VERSION="2.31-0ubuntu9.18"
PACKAGE="libc6_${VERSION}_amd64.deb"
URLS=(
  "https://archive.ubuntu.com/ubuntu/pool/main/g/glibc/$PACKAGE"
  "https://old-releases.ubuntu.com/ubuntu/pool/main/g/glibc/$PACKAGE"
  "https://old-releases.archive.ubuntu.com/ubuntu/pool/main/g/glibc/$PACKAGE"
)
TEMP=""
die() { printf 'ERROR: %s\n' "$*" >&2; exit 1; }
cleanup() { [[ -z "$TEMP" ]] || rm -rf -- "$TEMP"; }
trap cleanup EXIT

[[ "$(uname -m)" == x86_64 ]] || die "Chỉ hỗ trợ x86_64."
for cmd in curl dpkg-deb mktemp cp mv; do
  command -v "$cmd" >/dev/null 2>&1 || die "Thiếu công cụ: $cmd (không tự cài)."
done
TEMP="$(mktemp -d "$HERE/.glibc231.XXXXXXXX")"

valid_package() {
  [[ -s "$1" ]] &&
  [[ "$(dpkg-deb -f "$1" Package 2>/dev/null || true)" == libc6 ]] &&
  [[ "$(dpkg-deb -f "$1" Version 2>/dev/null || true)" == "$VERSION" ]] &&
  [[ "$(dpkg-deb -f "$1" Architecture 2>/dev/null || true)" == amd64 ]]
}

DEB="$HERE/$PACKAGE"
if valid_package "$DEB"; then
  printf 'Dùng gói đã có: %s\n' "$DEB"
else
  for url in "${URLS[@]}"; do
    printf 'Thử tải: %s\n' "$url"
    if curl -fLsS --connect-timeout 12 --max-time 120 --retry 1 \
      -o "$TEMP/$PACKAGE" "$url" && valid_package "$TEMP/$PACKAGE"; then
      mv -f -- "$TEMP/$PACKAGE" "$DEB"
      break
    fi
    rm -f -- "$TEMP/$PACKAGE"
  done
  valid_package "$DEB" || die "Không tải/xác minh được $PACKAGE."
fi

dpkg-deb -x "$DEB" "$TEMP/extracted"
SOURCE="$TEMP/extracted/lib/x86_64-linux-gnu"
[[ -s "$SOURCE/libc-2.31.so" ]] || die "Không tìm thấy libc-2.31.so trong gói."
[[ -s "$SOURCE/ld-2.31.so" ]] || die "Không tìm thấy ld-2.31.so trong gói."

# Do not silently overwrite existing libraries.
for output in libc.so.6 ld-linux-x86-64.so.2; do
  [[ ! -e "$HERE/$output" && ! -L "$HERE/$output" ]] ||
    die "$HERE/$output đã tồn tại. Không ghi đè; hãy tự quyết định cách xử lý."
done

cp -- "$SOURCE/libc-2.31.so" "$TEMP/libc.so.6"
cp -- "$SOURCE/ld-2.31.so" "$TEMP/ld-linux-x86-64.so.2"
chmod 755 "$TEMP/libc.so.6" "$TEMP/ld-linux-x86-64.so.2"
mv -n -- "$TEMP/libc.so.6" "$HERE/libc.so.6"
mv -n -- "$TEMP/ld-linux-x86-64.so.2" "$HERE/ld-linux-x86-64.so.2"
printf '\nXong. Chỉ tạo các file trong %s:\n  %s\n  libc.so.6\n  ld-linux-x86-64.so.2\n' "$HERE" "$PACKAGE"
printf 'Không tải/compile/patch/chạy challenge.\n'
```

