本文中尽可能的用 实例 + 代码 的方式去引导该部分认知的过程。

作者：[@CaiYue_](http://weibo.com/caiyue233)

==========

## 认清中心原则

Swift 中的初始化方法是没有返回值的。不论是类类型(class type)还是值类型(value type)，在其初始化过程完成之后，实例的每个属性都必须被赋上合适的初始值。

## 自动生成的初始化器
在类类型中，你可以不写 init 方法，但是在这种情况下，每个属性都必须有默认值。这种情况下 Swift 会自动生成**默认初始化器**，默认初始化器在初始化过程中将每个属性值都赋其默认值；如果是值类型就比较随意，你可以在不为每个值都赋默认值的情况下同样不写 init 方法，Swift 会自动生成 memberwise 初始化器。具体什么是 memberwise 初始化方法，后文会具体涉及。

例如：
```Swift
struct Size {
    let width = 0.0
    let height: Double // 我们没有给 height 设定默认值
}
```
这时我们同样可以通过 struct 自动生成的 init(height:) 方法进行初始化，此处自动生成的 init(height:)方法即是 memberwise 初始化器。（注意，即使是用 let 声明的常量（此处指 height）并且没有默认值，那么它同样可以在 init 方法中被赋值。当然，在该常量的生命周期里，只可能被赋值这一次，其它地方均不能再修改它。）

## 指定初始化器 （Designated Initializer）
**指定初始化器是将每个属性值都赋好值的初始化器。**上面提到的 Swift 自动生成的初始化器给每个值都赋了一个默认值，所以自动生成的初始化器也是指定初始化器。所以你也能意识到了，**每一个类都必须至少有一个指定初始化器，因为只有这样才可以保证每个属性都在初始化过程结束过后获得合适的初始值，这保证了使用时的安全性**。例如：

```Swift
class Date {
    let year: Int = 1993
    let month: Int = 12
    var day: Int?
}
```
在上面的例子中，每个值都有了一个默认值(注意，**对于 Optional 类型的 var 变量，系统会默认将初始值赋为 nil**)，那么 Swift 就给这个类自动生成了默认初始化方法，由上一小节可知，在外部我们可以通过 Date() 来对该类进行初始化。 

另外，对于 **结构体**，Swift 还有一个特别照顾的策略：如果结构体中没有手动提供初始化方法，无论属性值有没有提供默认值，Swift 会自动为结构体生成一个 memberwise 初始化器。例如：

```Swift
struct Date{
    let year: Int = 1993
    let month: Int
}
```
那么在外部，我们可以通过 Date(month: 12) 的方式初始化该结构体。

如果在值类型中曾经手动提供了初始化方法，那么你将不再能调用到 memberwise 初始化方法。例：

```Swift
struct Date{
    let year: Int = 1993
    let month: Int
    init() {
        self.month = 12
    }
}
```
在这种情况下你只能通过定义过的 Date() 的方式来初始化了。

## 关于初始化代理（Initializer Delegation）
初始化代理的目的是减少写重复的代码。在这里，值类型（value type）和类类型 (class type) 不太一样：

值类型并不支持继承，所以它们在初始化的时候只能调用它们自己的其它初始化方法。所以在这一小节不谈值类型。

类类型的话，由于存在继承的机制，所以需要保证所有的属性都得到合适的初始化值。下面具体来谈：

### 类的继承和初始化
类的所有属性值，包括从父类中继承来的，都必须在初始化过程中提供初始值（还是得遵循中心原则）。
Swift 中有两类初始化类型，除了上文提到的指定初始化方法 (designated Initializer)外，还有便捷初始化方法 (convenience Initializer)。

#### 两类初始化方法的关系
在外形上，便捷初始化方法在 init 前多了关键字 convenience。与此同时，Swift 要求以下三条规则：

1. 一个指定初始化方法中必须调用它的直接上一级父类中的指定初始化方法。（如果没有父类，那么忽略此条）
2. 一个便捷初始化方法必须调用本类中另一个初始化方法。
3. 一个便捷初始化方法其实**最终**调用的还是指定初始化方法。

拿一个常用的场景来说，当我们要自定义一个 UIButton 的时候：
```Swift
class customButton: UIButton {
    var color: UIColor

    // 没有 convenience 表示这是一个指定初始化方法
    init(color: UIColor) {
        self.color = color // 对子类的属性进行赋初始值，完成初始化过程
        super.init(frame: .zero) // 调用上一级父类（也就是 UIButton）的指定初始化方法
    }
    
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    } // 父类要求的 required 初始化方法必须实现
}
```

#### override 关键字
与 Objective-C 不同，**默认情况下 Swift 子类是不继承父类的初始化方法的，这没有意义**（因为如果你在子类中有未设定默认值的属性值，继承来的初始化器并不会给该属性赋初始值，因此违背中心原则，这样的继承来的初始化器没有完成相应的初始化要求，这是默认不会继承的原因）。但是，如果你想要在子类中拥有和父类相同名字的初始化方法，那么你必须加上 override 关键字，并且将子类中额外声明的属性值设定初始值，这样才满足中心原则）
举个例子：

```Swift
class Vehicle {
  var numberOfWheels = 0
  var description: String {
    return "\(numberOfWheels) wheel(s)"
  }
}
```

根据之前提到的我们知道，“如果类或结构给所有的存储属性值都提供了默认的值，并且没有手动提供任何一个初始化器，那么 Swift 将会自动生成一个默认初始化器。” 因此该类会自动生成一个默认的初始化器。并且默认的初始化器总是该类的指定初始化方法（因为只有这一个指定初始化方法）。即我们可以这样调用：

```Swift
let vehicle = Vehicle()
print("Vehicle:\(vehicle.description)")
```
这时如果我们打算自定义它的子类 Bicycle 并且 override 父类的默认初始化方法：

```Swift
class Bicycle: Vehicle {
  override init() {
    super.init()
    numberOfWheels = 2
  }
}
```

*在这里 super.init() 必须写在 numberOfWheels 的前面，保证 numberOfWheels 属性在父类中成功分配内存初始化，从而之后可以被修改。*

### 自动初始化方法继承
在上一节提到了，**默认情况下**子类是不继承父类的初始化方法的。然而，如果满足一些特定条件，子类还是会自动继承父类的初始化方法的。这也就意味着，在很多相同的场景下你不需要再去重复写初始化方法了。

假设你已经给子类中的新属性赋默认值了，那么这时有下面两条规则：

1. 如果该子类没有提供任何指定构造器，它将自动继承父类**所有的**指定初始化器。
2. 如果该子类拥有父类所有的指定初始化器（包括通过第一条规则中获取来的指定初始化器），那么该子类自动继承父类的所有便捷初始化方法。

## 以闭包(closure)或者函数的方式设定默认值
这种方式在实际使用中应用的最多。如果我们要对某个存储属性进行个性配置或者优化，那么可以通过闭包或者函数的方式。（作者：个人觉得这么写满足软件工程“高内聚”的特点，因此建议使用）下面是一个范例：

```Swift
class SomeClass {
    let someProperty: SomeType = {
        // do init process and configuration
        return someValue
    }()
}
```

注意，在大括号外面还有一对小括号，这告诉 Swift 立即执行这个闭包。如果你不加上这个括号，就表示将该闭包赋值给该变量，这明显是错误的。

