**_以下为一些样例，其他类型跳转按规律编写即可，或者按照业务逻辑自行封装。_**
- 启动一个Activity
```kotlin
ActivityUtils.startActivity(activity,  SecondActivity::class.java)
```
- 启动一个Activity并关闭当前Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java)
```
- 启动一个Activity并传递数据
```kotlin
ActivityUtils.startActivity(activity,  SecondActivity::class.java, vararg args: Any)
```
- 启动一个Activity传递数据并关闭Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java, vararg args: Any)
```
- 启动一个Activity并且清空栈内所有Activity
```kotlin
ActivityUtils.startActivityAndClear(activity,  SecondActivity::class)
```