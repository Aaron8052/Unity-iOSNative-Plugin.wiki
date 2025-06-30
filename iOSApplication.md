# iOSApplication
## 概述
此类提供了一些与iOS原生应用相关的功能，如获取 Bundle Identifier、Bundle Version 等

## API - APP ICON
### `string GetAlternateIconName()`
获取当前使用的游戏图标
- 返回值：当前使用的 AppIcon，默认图标返回 null

### `void SetAlternateIconName(string iconName)`
设置要使用的 AppIcon，使用默认图标可传入 null 
- 返回值：iconName

## API - 获取APP信息
### `string GetBundleIdentifier()`
获取当前应用的Bundle Identifier
- 返回值：Bundle Identifier (与`Application.identifier`一致)

### `string GetVersion()`
获取应用版本号
- 返回值：应用版本号 (与`Application.version`一致)

### `string GetBundleVersion()`
获取应用构建号
- 返回值：应用构建号

## API - Settings Bundle用户设置
用于系统设置中本APP用户设置的交互，如开关、滑块等。
> 具体Xcode配置请参考[Apple官方文档](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/UserDefaults/Preferences/Preferences.html)

### `void OpenAppSettings()`
打开本App的系统设置界面

### `void SetUserSettingsBool(string identifier, bool value)`
设置用户设置中的布尔值（Switch）
- `identifier` – 设置项的标识符
- `value` – 设置的值

### `bool GetUserSettingsBool(string identifier)`
获取用户设置中的布尔值（Switch）
- `identifier` – 设置项的标识符
- 返回值：设置的值

### `void SetUserSettingsString(string identifier, string value)`
设置用户设置中的字符串值（TextArea）
- `identifier` – 设置项的标识符
- `value` – 设置的值

### `string GetUserSettingsString(string identifier)`
获取用户设置中的字符串值（TextArea）
- `identifier` – 设置项的标识符
- 返回值：设置的值

### `void SetUserSettingsFloat(string identifier, float value)`
设置用户设置中的浮点值（Slider）
- `identifier` – 设置项的标识符
- `value` – 设置的值

### `float GetUserSettingsFloat(string identifier)`
获取用户设置中的浮点值（Slider）
- `identifier` – 设置项的标识符
- 返回值：设置的值

### `void SetUserSettingsInt(string identifier, int value)`
设置用户设置中的整数值（Slider）
- `identifier` – 设置项的标识符
- `value` – 设置的值

### `int GetUserSettingsInt(string identifier)`
获取用户设置中的整数值（Slider）
- `identifier` – 设置项的标识符
- 返回值：设置的值
