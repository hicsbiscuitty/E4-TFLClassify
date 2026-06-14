# E4 基于 TensorFlow Lite 和 CameraX 的实时花卉识别应用
**初始代码获取：**
```bash
git clone https://github.com/hoitab/TFLClassify.git
```
---

**运行初始代码**
1. 启动 Android Studio，选择 Open an Existing Project，并定位到下载的 `TFLClassify/build.gradle`生成整个项目。
2. 第一次编译项目弹出“Gradle Sync”，将下载相应的gradle wrapper
**添加 TensorFlow Lite**
1. 右键 `start` 模块
2. 选择 `New -> Other -> TensorFlow Lite Model`
3. 选择已经下载的自定义的训练模型 `finish/ml` 目录下的 `FlowerModel.tflite` 文件
4. 点击"finish"系统将自动下载依赖并生成模型类
**完成TODO项重新运行**

***TODO1. 初始化模型***

定位“start”模块MainActivity.kt文件
```kotlin
private val flowerModel = FlowerModel.newInstance(ctx)
```

***TODO2. 图像预处理***

在 `analyze` 方法中将 `ImageProxy` 转换为 `TensorImage`：

```kotlin
val tfImage = TensorImage.fromBitmap(toBitmap(imageProxy))
```

***TODO3. 模型推理与排序***

对图像进行分类，并按置信度从高到低排序：

```kotlin
val outputs = flowerModel.process(tfImage)
    .probabilityAsCategoryList
    .apply {
        sortByDescending { it.score }
    }
    .take(MAX_RESULT_DISPLAY)
```

***TODO4. 数据转化与显示***

将模型输出转化为 UI 需要的 `Recognition` 对象
```kotlin
for (output in outputs) {
      items.add(Recognition(output.label, output.score))
  }
```
并移除初始代码中的虚拟数据占位符。
```kotlin
for (i in 0..MAX_RESULT_DISPLAY-1){
    items.add(Recognition("Fake label $i", Random.nextFloat()))
}
```
***TODO5. Optional GPU Delegates***

`start/build.gradle`dependency中添加
```kotlin
implementation 'org.tensorflow:tensorflow-lite-gpu:2.3.0'
```
***TODO6. Optional GPU acceleration***

将原来使用默认配置初始化模型的代码:
```kotlin
private val flowerModel = FlowerModel.newInstance(ctx)
```
删除或注释掉，改为使用Lazy Initializatio创建模型，并根据设备是否支持 GPU 自动选择推理方式。

```kotlin
private val flowerModel: FlowerModel by lazy{

            // TODO 6. Optional GPU acceleration
            val compatList = CompatibilityList()

            val options = if(compatList.isDelegateSupportedOnThisDevice) {
                Log.d(TAG, "This device is GPU Compatible ")
                Model.Options.Builder().setDevice(Model.Device.GPU).build()
            } else {
                Log.d(TAG, "This device is GPU Incompatible ")
                Model.Options.Builder().setNumThreads(4).build()
            }

            // Initialize the Flower Model
            FlowerModel.newInstance(ctx, options)
        }
```
**运行效果**

授予相机权限，并对着花卉
应用将实时在屏幕上展示：
* 识别出的花卉种类
* 对应的置信度概率
* 实时相机预览画面

<img width="1080" height="2400" alt="Screenshot_20260527_122134" src="https://github.com/user-attachments/assets/fcd643e4-8167-43d8-a3d8-b50c876ab914" />
             <img width="1080" height="2400" alt="Screenshot_20260529_145759" src="https://github.com/user-attachments/assets/c2d9fa7b-24a9-4b0a-95c4-033738ac5be4" />
             <img width="1080" height="2400" alt="Screenshot_20260529_145905" src="https://github.com/user-attachments/assets/394bbd37-96db-4f4e-b8ea-7bd69edb9fd2" />


