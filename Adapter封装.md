**RecyclerView的Adapter编写时需要编写大量的ViewHolder，既繁琐又有很多重复代码，故对相关代码进行了封装优化，用非常简洁的方式完成adapter的编写。**
## 1. 引入
### 1、引入jitpack
```gradle
allprojects {
   repositories {
       maven { url 'https://jitpack.io' }
   }
}
```
### 2、添加
```gradle
implementation 'com.github.summersrest:SimpleAdapter:v1.0.2'
```
## 2. 使用
### 1、单布局使用
```kotlin
viewBinding.recyclerView.adapter = object : BaseAdapter<ItemMainBinding, String>(context, list) {
            override fun getViewBinding(viewType: Int, layoutInflater: LayoutInflater?, parent: ViewGroup?): ItemMainBinding {
                return ItemMainBinding.inflate(layoutInflater!!, parent, false)
            }

            override fun onBind(context: Context?, holder: ViewHolder<ItemMainBinding>?, item: String?, position: Int) {
                item?.let {
                    holder?.binding?.run {
                        //tvId.text = item.userId
                    }
                }

            }
        }
```
```kotlin
adapter.setOnItemClickListener(object : OnItemClickListener<String> {
            override fun onItemClick(view: View?, item: String?, position: Int) {
                TODO("Not yet implemented")
            }

            override fun onItemLongClick(view: View?, item: String?, position: Int): Boolean {
                TODO("Not yet implemented")
            }
        })
```
class UserListAdapter(val context: Context?, val data: MutableList<UserBean>?) : BaseAdapter<ItemUserListBinding, UserBean>(context, data) {
    override fun getViewBinding(viewType: Int, layoutInflater: LayoutInflater?, parent: ViewGroup?): ItemUserListBinding {
        return ItemUserListBinding.inflate(layoutInflater!!, parent, false)
    }

    override fun onBind(context: Context?, holder: ViewHolder<ItemUserListBinding>?, item: UserBean?, position: Int) {
        item?.let {
            holder?.binding?.run {
               
            }
        }

    }
}
**点击事件**
```kotlin
adapter?.setOnItemClickListener(object : SimpleOnItemClickListener<UserBean>() {
            override fun onItemClick(view: View?, item: UserBean?, position: Int) {

            }

        })
```
### 2、多布局使用方法
```kotlin
val multipleAdapter: MultipleAdapter<ItemBean> = MultipleAdapter(context, datas)
multipleAdapter.add(LeftEntrust())
multipleAdapter.add(RightEntrust())
viewBinding.recyclerView.adapter = multipleAdapter
multipleAdapter.setOnItemClickListener(object : OnItemClickListener<ItemBean> {
    override fun onItemClick(view: View?, item: ItemBean?, position: Int) {
        ToastUtils.showShort(item?.title)
    }

    override fun onItemLongClick(view: View?, item: ItemBean?, position: Int): Boolean {
        return false
    }
})
```
**Entrust**
```kotlin
class LeftEntrust : Entrust<ItemMainLeftBinding, ItemBean> {
    override fun getViewBinding(layoutInflater: LayoutInflater?, parent: ViewGroup?): ViewBinding {
        return ItemMainLeftBinding.inflate(layoutInflater!!, parent, false)
    }

    override fun isThisType(t: ItemBean?): Boolean {
        return t?.type == 0
    }

    override fun onBind(context: Context?, holder: ViewHolder<ItemMainLeftBinding>?, item: ItemBean?, position: Int) {
        holder?.binding?.let {
            it.tvTextLeft.text = item?.title
        }
    }
}
```

封装库：https://github.com/summersrest/SimpleAdapter