这是 Creating Extensions for iOS and OS X (WWDC 2014   Session 205) 的有关内容。

最近打算给 app 加上通知中心预览的功能，因此来学习一下 Today Extensions。

Extension Container 可以视为宿主 app，它可以承接多个 extensions。它们最终都是绑在一个 app 的 bundle 里面然后传给 App Store。

另外， Extension Points 是指在 iOS 和 Mac OS 平台上，有多个地方暴露出来可以供我们接入，这些地方叫做 Extension Points。例如， Today Extension 是绑在通知中心的，是从通知中心进入的。

所有的 extension 是 purpose binaries，而不是 app。所以 extension 和 app 之间的交互不是 app-to-app IPC，然而我们依然可以使用 [UIApplication openURL:] 方法。

另外，比方说 Safari 的 share Extension，当你点击时，Safari 是先去请求 SocialFrameWork，SocialFrameWork 去发消息给 extension。

## Notification Center Widgets 开发的注意事项
Notification Center Widget 它是一个 view controller ，因此所有和 view controller 有关的知识你都可以拉过来（例如生命周期等）。
- 通知中心对 performance 要求比较高，因此，记得缓存另外当新的数据到来时自定义动画，将耗时耗资源的动作放在后台。
- 关于 widget 的高度，两种方式：要么 auto layout ，要么 手动设置 preferredContentSize。如果需要手动更新，可以通过这种方式:
```
CGSize updatedSize = [self preferredContentSize];
updatedSize.height = 100;
[self setPreferredContentSize:updatedSize];
```
当然，这不是被建议的。建议的方法是使用：

- (void)viewWillTransitionToSize:(CGSize)size withTransitionCoordinator:(id <UiViewControllerTransitionCoordinator>)coordinator;


