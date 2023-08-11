```bash
mkdir mirror
cd mirror
repo init -u https://android.googlesource.com/platform/manifest -b refs/tags/android-platform-13.0.0_r10 --mirror
sed '/clone-depth/d' -i .repo/manifests/default.xml
repo sync
```
