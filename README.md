**The same as:** https://github.com/fnvm/keyboardlayoutxkb

## Build

Requirements:
- Java 11
- cmdline-tools
- build-tools 29.0.3
- API 29

```bash
mkdir -p $HOME/Android/cmdline-tools
cd $HOME/Android
unzip cmdline-tools.zip -d cmdline-tools
mv cmdline-tools/cmdline-tools cmdline-tools/latest
```

`~/.bashrc`
```bash
export ANDROID_SDK_ROOT=$HOME/Android
export PATH=$PATH:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin
export PATH=$PATH:$ANDROID_SDK_ROOT/platform-tools
```

`source ~/.bashrc`

`sdkmanager --sdk_root=$ANDROID_SDK_ROOT "platform-tools" "platforms;android-29" "build-tools;29.0.3"`

`./gradlew assembleDebug`
