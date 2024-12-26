# FloatingMenuView API

## UI使用接口

### class FloatingMenuView


```cangjie
FloatingMenuView(
    onMenuClick!: (MenuInfo) -> Unit, // 菜单点击事件回调
    menuInfo!: Array<MenuInfo>,        // 菜单信息数组
    titleSize!: Float64 = 16.px.value, // 标题文字大小，默认16px
    degree!: Int64 = 90,               // 主菜单展开的旋转角度，默认90
    menuSize!: Float64 = 48.px.value,  // 菜单大小，默认48px
    mainSize!: Float64 = 48.px.value,  // 主菜单大小，默认48px
    menuSpace!: Float64 = 10.px.value, // 菜单间隔，默认10px
    menuMargin!: Float64 = 10.px.value, // 菜单边距，默认10px
    direction!: String = "VERTICAL",    // 展示方向，默认垂直
    mainBackground!: UInt32 = 0Xdb4437, // 主菜单背景色，默认#db4437
    titleColor!: UInt32 = 0x999999,     // 菜单标题文字颜色，默认#999999
    mainNormalIcon!: CJResource = @rawfile(""), // 正常状态下的主菜单图标
    mainCloseIcon!: CJResource = @rawfile(""),  // 关闭状态下的主菜单图标
    isShow!: Bool = false                 // 是否显示
)
```
接口及属性

| **属性**                   | **必填** | **说明**                        |
|--------------------------| :------: |-------------------------------|
| onMenuClick: (MenuInfo) -> Unit |    否    | 菜单被点击的事件回调                    |
| mainNormalIcon: CJResource |    是    | 主菜单中心位置的正常时的图片资源              |
| mainCloseIcon: CJResource |    是    | 主菜单中心位置的关闭时的图片资源              |
| mainBackground: UInt32    |    否    | 主菜单背景色，默认#db4437（十六进制颜色值）     |
| mainSize: Float64        |    否    | 主菜单大小，默认48px（使用.px.value单位）   |
| menuSize: Float64        |    否    | 展示的菜单大小，默认48px（使用.px.value单位） |
| menuInfo: Array<MenuInfo> |    是    | 菜单信息                          |
| menuSpace: Float64       |    否    | 菜单间隔，默认10px（使用.px.value单位）    |
| direction: String        |    否    | 展示方向，默认"V"（垂直）                 |
| titleSize: Float64       |    否    | 菜单标题文字大小，默认16px（使用.px.value单位） |
| titleColor: UInt32       |    否    | 菜单标题文字颜色，默认#999999（十六进制颜色值）   |
| degree: Int64           |    否    | 主菜单展开的旋转角度，默认90               |


### 公共类 MenuInfo

``` cangjie
public struct MenuInfo {
    public let background : UInt32
    public let icon : CJResource
    public let title : String

    public init(background : UInt32, title : String, icon: CJResource){
        this.background = background
        this.title = title
        this.icon = icon
    }
}


```

### 公共类 Direction
``` cangjie
public class Driection {
    public static let VERTICAL = "V";
    public static let HORIZONTAL = "H";
}
```
