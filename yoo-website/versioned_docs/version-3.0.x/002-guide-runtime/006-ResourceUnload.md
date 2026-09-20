# 资源卸载

学习资源卸载的使用方法。

### 资源句柄释放

每个资源对象加载方法都会返回一个资源句柄，开发者需要在该资源不再使用的时候释放该句柄，否则会造成资源泄露（一直存在于内存当中）

````csharp
IEnumerator Start()
{
    // 资源句柄释放可以减少该资源的引用计数，当资源引用计数为零的时候，可以使用资源卸载方法卸载资源包。
    AssetHandle handle = package.LoadAssetAsync<AudioClip>("Assets/GameRes/Audio/bgMusic.mp3");
    yield return handle;
    ...
    handle.Release();
}
````

### 弱引用资源句柄

已移除 `UseWeakReferenceHandle` 初始化参数，资源句柄仍需要在不再使用时主动释放。

### 资源卸载范例

````csharp
// 卸载所有引用计数为零的资源包。
// 可以在切换场景之后调用资源释放方法或者写定时器间隔时间去释放。
// 备注：支持同步操作。
private IEnumerator UnloadUnusedAssets()
{
    var package = YooAssets.GetPackage("DefaultPackage");
    var operation = package.UnloadUnusedAssetsAsync();
    operation.WaitForCompletion(); //支持同步操作
    yield return operation;
}

// 强制卸载所有资源包，该方法请在合适的时机调用。
// 注意：ResourcePackage在销毁的时候也会自动调用该方法。
// 备注：不支持同步操作。
private IEnumerator ForceUnloadAllAssets()
{
    var package = YooAssets.GetPackage("DefaultPackage");
    var operation = package.UnloadAllAssetsAsync();
    yield return operation;
}

// 尝试卸载指定的资源对象
// 注意：如果该资源还在被使用，该方法会无效。
private void TryUnloadUnusedAsset()
{
    var package = YooAssets.GetPackage("DefaultPackage");
    package.TryUnloadUnusedAsset("Assets/GameRes/Panel/login.prefab");
}
````

如果需要指定最大循环次数，使用 `UnloadUnusedAssetsOptions`：

```csharp
var options = new UnloadUnusedAssetsOptions(maxLoopCount);
var operation = package.UnloadUnusedAssetsAsync(options);
```

如果需要控制强制卸载行为，使用构造函数创建 `UnloadAllAssetsOptions`：

```csharp
var options = new UnloadAllAssetsOptions(
    shouldReleaseHandles: true,
    shouldLockLoading: true,
    shouldWaitUnloadUnused: true);
var operation = package.UnloadAllAssetsAsync(options);
```

参数说明：

`shouldWaitUnloadUnused` 开启后，异步操作会等待引擎底层资源卸载完毕。这个过程的耗时较长，会显著拉长等待时间，建议只在需要确保底层资源已经释放的场景下开启。

> **注意**：`ResourcePackage.DestroyPackageAsync()` 内部已经使用 `shouldWaitUnloadUnused: true`，因此销毁包裹本身就会等待底层资源卸载完毕。

### 场景卸载范例

```csharp
IEnumerator Start()
{
    // 异步加载场景
    var sceneHandle = package.LoadSceneAsync("Assets/GameRes/Scene/scene_home");
    yield return sceneHandle;
    
    ...
    
    // 场景卸载成功后，会自动释放该handle的引用计数！
    // 当前必须保留一个场景，无法卸载最后的场景！
    var operation = sceneHandle.UnloadSceneAsync();
    yield return operation;
}
```

