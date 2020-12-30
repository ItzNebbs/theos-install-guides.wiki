**Note: This guide has only been tested with Ubuntu.**

**For the best result, copy/paste each command directly from this guide.**

**1. Install the following prerequisites:**

```
sudo apt-get install fakeroot git perl build-essential libtinfo5
```

**2. Set up the `THEOS` environment variable:**

```
echo "export THEOS=~/theos" >> ~/.profile
source ~/.profile
```

**3. Clone the Theos repository to your device:**

```
git clone --recursive https://github.com/theos/theos.git $THEOS
```

**4. Get the toolchain:**

```
curl -LO https://github.com/sbingner/llvm-project/releases/download/v10.0.0-1/linux-ios-arm64e-clang-toolchain.tar.lzma
TMP=$(mktemp -d)
tar --lzma -xvf linux-ios-arm64e-clang-toolchain.tar.lzma -C $TMP
mkdir -p $THEOS/toolchain/linux/iphone
mv $TMP/ios-arm64e-clang-toolchain/* $THEOS/toolchain/linux/iphone/
rm -r $TMP linux-ios-arm64e-clang-toolchain.tar.lzma
```

**5. Get an iOS SDK:**

```
curl -LO https://github.com/xybp888/iOS-SDKs/archive/master.zip
TMP=$(mktemp -d)
unzip master.zip -d $TMP
mv $TMP/iOS-SDKs-master/*.sdk $THEOS/sdks
rm -r $TMP master.zip
```