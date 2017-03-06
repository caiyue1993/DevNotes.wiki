# 几点须知
1. 宿主 app 可以视为 Extension Container ，它可以承接多个 extensions。它们最终都是绑在一个 app 的 bundle 里面然后传给 App Store 的。
另外， Extension Points 是指在 iOS 和 Mac OS 平台上，有多个暴露出来可以供我们接入的入口，这些入口叫做 Extension Points。例如， Notification Center Extensions 是绑在通知中心的，是从通知中心进入的。

2. 所有的 extension 是 purpose binaries，而不是 app。所以 extension 和 app 之间的交互不是 app-to-app IPC，但是我们依然可以使用 [UIApplication openURL:] 方法。
比方说 Safari 的 share Extension，当你点击时，Safari 是先去请求 SocialFrameWork，SocialFrameWork 去发消息给 extension。而不是 Safari 直接发消息给 extension，这是不允许的。