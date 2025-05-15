目前支持为异画卡添加解锁条件（`SIGNATURE_UNLOCK_CONDITION`）和画师信息（`SIGNATURE_ILLUSTRATOR`）两个额外字段。

解锁条件只会在异画未解锁时显示，作者信息只会在异画已解锁并开启时显示。

如果是继承了 `AbstractSignatureCard` 的异画卡，可以直接在 `CardStrings` 中添加对应字段：

```json
{
  "ExampleMod:DeusExMachina": {
    "NAME": "机械战神",
    "DESCRIPTION": "噶人闷机械战神配合精神护盾起甲特别强",
    "SIGNATURE_UNLOCK_CONDITION": "这里写解锁条件",
    "SIGNATURE_ILLUSTRATOR": "这里写画师信息，例如画师 ID 或者 Pixiv ID 之类"
  }
}
```

如果是为原版卡添加异画，则需要使用 `SignatureHelper.addUnlockConditions(jsonFilePath)` 和 `SignatureHelper.addIllustrators(jsonFilePath)`：

```java
public static void addUnlockConditions(String jsonFile) { ... }

public static void addIllustrators(String jsonFile) { ... }
```