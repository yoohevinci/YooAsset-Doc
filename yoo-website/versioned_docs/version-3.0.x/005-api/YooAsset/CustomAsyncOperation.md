---
title: Class CustomAsyncOperation
sidebar_label: CustomAsyncOperation
description: "自定义异步操作基类"
---
# Class CustomAsyncOperation
自定义异步操作基类

###### **Assembly**: YooAsset.dll
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/AsyncOperation/CustomAsyncOperation.cs#L6)
```csharp title="Declaration"
public abstract class CustomAsyncOperation : AsyncOperationBase, IEnumerator, IComparable<AsyncOperationBase>
```
## Methods
### Start()
开始异步操作
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/AsyncOperation/CustomAsyncOperation.cs#L11)
```csharp title="Declaration"
public void Start()
```
### Update()
更新异步操作
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/AsyncOperation/CustomAsyncOperation.cs#L19)
```csharp title="Declaration"
public void Update()
```
### Abort()
终止异步操作（递归中止所有子任务）
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/AsyncOperation/CustomAsyncOperation.cs#L27)
```csharp title="Declaration"
public void Abort()
```

## Implements

* `System.Collections.IEnumerator`
* `System.IComparable<YooAsset.AsyncOperationBase>`
