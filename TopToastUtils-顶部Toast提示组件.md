
## 概览

`TopToastUtils` 是 BasicUI 中封装的顶部Toast提示工具类，支持两种展示形式：

- **ToastBar**：直接附加到 Activity 的 DecorView 上，带滑入/滑出动画
- **Dialog**：以 Dialog 窗口形式展示，位于顶部，支持点击外部关闭

## 快速开始

```kotlin
// 成功提示
TopToastUtils.showSuccessToast("操作成功")

// 错误提示
TopToastUtils.showErrorToast("操作失败")

// 普通提示
TopToastUtils.showActionToast("这是一条普通提示")

// 提示并关闭页面
TopToastUtils.showActionToastWithFinish("操作完成，即将关闭", 2000)
```

---

## API 参考

### 1. 成功提示 (Success Toast)

ToastBar 样式，背景色为深绿色。

| 方法 | 说明 |
|------|------|
| `showSuccessToast(message: String)` | 默认3秒 |
| `showSuccessToast(message: String, duration: Int)` | 自定义时长(毫秒) |
| `showSuccessToast(activity: Activity?, message: String)` | 指定Activity，默认3秒 |
| `showSuccessToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

```kotlin
TopToastUtils.showSuccessToast("保存成功")           // 3s
TopToastUtils.showSuccessToast("长时间提示", 5000)    // 5s
```

### 2. 错误提示 (Error Toast)

ToastBar 样式，背景色为暗红色。**Debug 模式下会拦截异常堆栈信息，Release 下不展示。**

| 方法 | 说明 |
|------|------|
| `showErrorToast(message: String)` | 默认3秒 |
| `showErrorToast(message: String, duration: Int)` | 自定义时长 |
| `showErrorToast(activity: Activity?, message: String)` | 指定Activity |
| `showErrorToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

```kotlin
TopToastUtils.showErrorToast("网络请求失败")
TopToastUtils.showErrorToast("java.lang.NullPointerException") // Debug下展示，Release下拦截
```

### 3. 普通提示 (Action Toast)

ToastBar 样式，背景色为灰色 `#666666`。

| 方法 | 说明 |
|------|------|
| `showActionToast(message: String)` | 默认3秒 |
| `showActionToast(message: String, duration: Int)` | 自定义时长 |
| `showActionToast(activity: Activity?, message: String)` | 指定Activity |
| `showActionToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

```kotlin
TopToastUtils.showActionToast("正在加载...")
```

### 4. 提示并关闭页面

| 方法 | 说明 |
|------|------|
| `showActionToastWithFinish(message: String)` | 默认3秒后关闭 |
| `showActionToastWithFinish(message: String, duration: Int)` | 自定义时长后关闭 |

```kotlin
TopToastUtils.showActionToastWithFinish("提交成功，即将返回", 2000)
```

### 5. Dialog 成功提示

Dialog 样式，可点击外部关闭，自动管理单例避免重叠。

| 方法 | 说明 |
|------|------|
| `showSuccessDialogToast(message: String)` | 默认3秒 |
| `showSuccessDialogToast(message: String, duration: Int)` | 自定义时长 |
| `showSuccessDialogToast(activity: Activity?, message: String)` | 指定Activity |
| `showSuccessDialogToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

### 6. Dialog 错误提示

| 方法 | 说明 |
|------|------|
| `showErrorDialogToast(message: String)` | 默认3秒 |
| `showErrorDialogToast(message: String, duration: Int)` | 自定义时长 |
| `showErrorDialogToast(activity: Activity?, message: String)` | 指定Activity |
| `showErrorDialogToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

### 7. Dialog 普通提示

| 方法 | 说明 |
|------|------|
| `showActionDialogToast(message: String)` | 默认3秒 |
| `showActionDialogToast(message: String, duration: Int)` | 自定义时长 |
| `showActionDialogToast(activity: Activity?, message: String)` | 指定Activity |
| `showActionDialogToast(activity: Activity?, message: String, duration: Int)` | 指定Activity + 自定义时长 |

---

## ToastBar 高级用法

如果需要完全自定义 Toast 样式，可直接使用 `ToastBar` Builder API：

```kotlin
ToastBar.build(activity)
    .setCustomView(R.layout.your_custom_layout)   // 自定义布局
    .setBackground(R.color.your_color)             // 背景色
    .setDuration(3000)                             // 时长(毫秒)
    .setCustomViewInitializer { view ->            // 视图初始化
        view.findViewById<TextView>(R.id.tv_message).text = "自定义内容"
    }
    .show()
```

自定义布局必须包含：
- `R.id.toast_container` — `ShapeLinearLayout` 容器
- `R.id.tv_message` — `TextView` 消息文本

---

## 异常消息过滤

组件内置了异常堆栈信息过滤机制：

- **Debug 模式**：正常展示包含异常信息的提示
- **Release 模式**：自动拦截包含 `Exception`、`Error`、`Throwable` 关键字的提示，避免向用户展示技术性错误信息

受影响的 API：
- `showErrorToast` / `showErrorDialogToast`
- `showActionDialogToast`

---

## 布局说明

Toast 布局文件 `layout_toast_tips.xml`：

```xml
<com.peakmain.ui.widget.ShapeLinearLayout
    android:id="@+id/toast_container"
    android:paddingTop="@dimen/dimen_16"
    android:paddingBottom="@dimen/dimen_16"
    android:paddingHorizontal="@dimen/dimen_24"
    app:shapeLlBottomLeftRadius="@dimen/dimen_8"
    app:shapeLlBottomRightRadius="@dimen/dimen_8">

    <TextView
        android:id="@+id/tv_message"
        android:textColor="#FFFFFFFF"
        android:textSize="@dimen/font_size_14" />

</com.peakmain.ui.widget.ShapeLinearLayout>
```

状态栏高度会自动通过 `WindowInsetsCompat` 追加到 `paddingTop`，无需手动处理。

---

## Demo 参考

完整使用示例参见 `TopToastActivity`：

```
app/src/main/java/com/peakmain/basicui/activity/utils/TopToastActivity.kt
```

覆盖了全部 15 种调用方式：

| # | 调用方法 | 效果 |
|---|---------|------|
| 1 | `showSuccessToast("操作成功")` | Success 默认时长 |
| 2 | `showSuccessToast("自定义时长提示", 5000)` | Success 自定义时长 |
| 3 | `showErrorToast("操作失败")` | Error 默认时长 |
| 4 | `showErrorToast("自定义错误提示", 5000)` | Error 自定义时长 |
| 5 | `showErrorToast("java.lang.NullPointerException")` | Debug下异常拦截 |
| 6 | `showActionToast("这是一条普通提示")` | Action 默认时长 |
| 7 | `showActionToast("自定义普通提示", 5000)` | Action 自定义时长 |
| 8 | `showActionToastWithFinish("操作完成，即将关闭", 2000)` | 提示并关闭页面 |
| 9 | `showSuccessDialogToast("Dialog操作成功")` | Dialog Success |
| 10 | `showSuccessDialogToast("Dialog自定义时长", 5000)` | Dialog Success 自定义 |
| 11 | `showErrorDialogToast("Dialog操作失败")` | Dialog Error |
| 12 | `showErrorDialogToast("Dialog自定义错误", 5000)` | Dialog Error 自定义 |
| 13 | `showErrorDialogToast("java.lang.NullPointerException")` | Dialog Error Debug拦截 |
| 14 | `showActionDialogToast("Dialog普通提示")` | Dialog Action |
| 15 | `showActionDialogToast("Dialog自定义普通提示", 5000)` | Dialog Action 自定义 |