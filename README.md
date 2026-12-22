# AI语音扬声器 / AI Voice Speaker

<img src="https://raw.githubusercontent.com/liuzhaoyu0409-cell/AiVoiceSpeaker/main/assets/icon.png" width="112" alt="AI Voice Speaker icon">

让自选应用的语音通话走手机扬声器外放，不再走听筒。适用于 Muse、ChatGPT、豆包、元宝等 AI 语音应用，也可以自己勾选其他应用。

Force selected apps' voice-chat audio to the phone loudspeaker instead of the earpiece. It works well for AI voice apps such as Muse, ChatGPT, Doubao and Yuanbao, and you can select other apps yourself.

## 使用方法 / How to use

1. 安装 APK，在 LSPosed 里启用本模块。
2. 打开“AI语音扬声器”，勾选要外放的应用。常用 AI 应用会置顶并默认打开。
3. 回到 LSPosed，把同一个应用勾进本模块的**作用域**。
4. 强制停止并重新打开该应用，再开始语音通话。

1. Install the APK and enable this module in LSPosed.
2. Open **AI Voice Speaker** and turn on the apps you want.
3. In LSPosed, add those same apps to this module's **scope**.
4. Force-stop and reopen each app before starting a voice chat.

> 两处都要勾：设置页决定“要不要外放”，LSPosed 作用域决定“模块能不能进入这个应用”。只勾一处不会生效。
>
> Both switches matter: the settings page decides whether speaker mode is wanted, while the LSPosed scope decides whether the module may load in that app.

## 注意事项 / Notes

- 先小声测试。把通话音频改成媒体流后，部分手机的回声消除会变弱，外放可能出现回声或啸叫。
- 应用明确选择蓝牙耳机或有线耳机时，本模块不会强行改回扬声器。
- 设置页需要“查询所有应用”权限，只用来列出已装应用供勾选；模块不联网、不收集数据。
- 需要 Android 8.0+、已 Root，并使用支持新版共享设置的 LSPosed（API 93+）。
- Start at a low volume. Treating communication audio as media can weaken echo cancellation on some phones and may cause echo or howling.
- If an app explicitly selects a Bluetooth or wired headset, this module does not force it back to the speaker.
- The settings page uses the “query all packages” permission only to list installed apps. The module has no network access and collects no data.
- Requires Android 8.0+, root, and LSPosed with the new shared-preferences support (API 93+).

## 原理 / How it works

在被勾选应用的进程内拦截音频路由：

- `MODE_IN_COMMUNICATION` / `MODE_IN_CALL` 改为 `MODE_NORMAL`；
- `USAGE_VOICE_COMMUNICATION` 改为 `USAGE_MEDIA`；
- 听筒通信设备改选内置扬声器；
- 录音源 `VOICE_COMMUNICATION` 改为普通麦克风，避免部分机型把路由拉回听筒。

Inside each selected app process, the module rewrites communication audio routing as media audio and pins the communication device to the built-in speaker.

## 源码 / Source

[GitHub: liuzhaoyu0409-cell/AiVoiceSpeaker](https://github.com/liuzhaoyu0409-cell/AiVoiceSpeaker)

## 许可 / License

[MIT](https://github.com/liuzhaoyu0409-cell/AiVoiceSpeaker/blob/main/LICENSE)
