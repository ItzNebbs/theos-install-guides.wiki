This guide will help you install Theos on Windows 10 using WSL 2.

For the best result, copy/paste each command directly from this guide.

Note: This guide assumes you already have WSL 2 installed and setup on your device. This guide will not cover that process.

1. Install the following prerequisites:

		sudo apt-get install fakeroot git perl build-essential libtinfo5

2. Setup fakeroot:

		sudo update-alternatives --set fakeroot /usr/bin/fakeroot-tcp

3. Create a text file in /root/etc/ called wsl.conf, and add the following contents:

		[automount]
		options="metadata"

4. Restart WSL using Powershell (Administrator):

		Get-Service LxssManager | Restart-Service

5. Set up the `THEOS` environment variable:

		echo "export THEOS=~/theos" >> ~/.profile
		source ~/.profile

6. Clone the Theos repository to your device:

		git clone --recursive https://github.com/theos/theos.git $THEOS

7. Get the toolchain:

		curl -LO https://github.com/sbingner/llvm-project/releases/download/v10.0.0-1/linux-ios-arm64e-clang-toolchain.tar.lzma
		TMP=$(mktemp -d)
		tar --lzma -xvf linux-ios-arm64e-clang-toolchain.tar.lzma -C $TMP
		mkdir -p $THEOS/toolchain/linux/iphone
		mv $TMP/ios-arm64e-clang-toolchain/* $THEOS/toolchain/linux/iphone/
		rm -r $TMP linux-ios-arm64e-clang-toolchain.tar.lzma

8. Get an iOS SDK:

		curl -LO https://github.com/xybp888/iOS-SDKs/archive/master.zip
		TMP=$(mktemp -d)
		unzip master.zip -d $TMP
		mv $TMP/iOS-SDKs-master/*.sdk $THEOS/sdks
		rm -r $TMP master.zip