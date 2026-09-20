---
title: Struct BundleUnpackInfo
sidebar_label: BundleUnpackInfo
description: "资源包解包判定信息"
---
# Struct BundleUnpackInfo
资源包解包判定信息

###### **Assembly**: YooAsset.dll
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L7)
```csharp title="Declaration"
public readonly struct BundleUnpackInfo
```
## Properties
### BundleName
资源包名称
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L14)
```csharp title="Declaration"
public string BundleName { get; }
```
### FileName
资源包文件名称
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L19)
```csharp title="Declaration"
public string FileName { get; }
```
### BundleType
资源包类型
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L24)
```csharp title="Declaration"
public int BundleType { get; }
```
### IsEncrypted
是否为加密资源包
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L29)
```csharp title="Declaration"
public bool IsEncrypted { get; }
```
### Tags
分类标签集合
###### [View Source](https://github.com/tuyoogame/YooAsset/blob/yoo3/Assets/YooAsset/Runtime/Interfaces/IBundleUnpackPolicy.cs#L34)
```csharp title="Declaration"
public PackageTags Tags { get; }
```
