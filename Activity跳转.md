**_以下为一些样例，其他类型跳转按规律编写即可，或者按照业务逻辑自行封装。_**
- 启动一个Activity
```kotlin
ActivityUtils.startActivity(activity,  SecondActivity::class.java)
```
- 启动一个Activity并关闭当前Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java)
```
- 启动一个Activity并传递int类型数据
```kotlin
ActivityUtils.startActivity(activity,  SecondActivity::class.java, int)
```
- 启动一个Activity传递int类型数据并关闭Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java, int)
```
- 启动一个Activity并传递String类型数据
```kotlin
ActivityUtils.startActivity(activity, SecondActivity::class.java, String)
```
- 启动一个Activity传递String类型数据并关闭Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java, String)
```
- 启动一个Activity并传递Serializable类型数据
```kotlin
ActivityUtils.startActivity(activity, SecondActivity::class.java, Serializable)
```
- 启动一个Activity传递Serializable类型数据并关闭Activity
```kotlin
ActivityUtils.startActivityAndFinish(activity,  SecondActivity::class.java, Serializable)
```
- 启动一个Activity并且获取返回数据
```kotlin
ActivityUtils.startActivityForResult(activity,  SecondActivity::class.java, requestCode)
```
- 启动一个Activity并且清空栈内所有Activity
```kotlin
ActivityUtils.startActivityAndClear(activity,  SecondActivity::class)
```