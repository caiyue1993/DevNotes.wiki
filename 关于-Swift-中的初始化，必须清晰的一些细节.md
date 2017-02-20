关于 Swift 的初始化，先提出三个问题：
- Designated initializer 和 convenience initializer 的区别是什么。
- Class type 和 value type （struct 和 enum）初始化的区别又在哪。 
- 以 closure 的形式设定属性默认值时需要注意的事项有哪些。

本文中尽可能的用 详细的实例 + demo 的方式去引导该部分认知的过程。

## 三点常识

- Swift 中的初始化方法是没有返回值的(与 OC 不同)。不论是类 (class) 还是结构体 (struct)，在其*初始化过程*完成之后，都必须给实例的每个存储属性 (stored properties) 赋一个合适的初始值。
- 在设置属性初始值（初始化过程中）和设置默认值的时候，都不会触发属性的 observer。
- 在类类型 (class type)中，你可以不写 init 方法，但是每个值都必须有默认值。这种情况下 Swift 会自动生成*默认初始化器*，默认初始化器在初始化过程中可以将每个值都赋默认值；如果是值类型(value type)就比较随意，你可以在不为每个值都赋默认值的情况下同样不写明 init 方法，Swift 会默认为你生成 memberwise 初始化方法。

例如：
```Swift
struct Size {
    var width = 0.0
    var height: Double // 我们没有给 height 设定默认值
}
```
这时我们同样可以通过 struct 自动生成的 init(width:height:) 方法进行初始化。



