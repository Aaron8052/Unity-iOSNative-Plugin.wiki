# `Notification`
## 概述
提供了对 iOS 本地通知系统的访问，包括初始化通知系统、推送定时通知、移除待定通知等功能。
> 本地定时通知需要在Apple Dev网站配置App的相关权限，具体方法查找互联网。

## API
### `void Initialize()`
初始化通知系统，不需要显式调用，当调用类中的其他方法时会自动初始化。

### `void PushNotification(string msg, string title, string identifier, int delay)`
推送本地定时通知。
- `msg` – 通知的内容。
- `title` – 通知的标题。
- `identifier` – 为通知指定的标识符，相同的标识符会被系统判定为同一个通知。
- `delay` – 延迟的时间，单位为秒。通知将在延迟后推送。

### `void RemovePendingNotifications(string identifier)`
移除某个待定通知。
- `identifier` – 要移除的通知的标识符。

### `void RemoveAllPendingNotifications()`
移除所有待定通知。