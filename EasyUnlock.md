大多数情况下，你可能只想在一局游戏结束时才解锁异画，又不想写 patch。

`EasyUnlock` 便是为这种情况而生的，你可以通过订阅 `EasyUnlockSubscriber` 来在结算界面自行决定要解锁哪些异画，然后 `EasyUnlock` 会自动帮你弹出一个类似原版的解锁界面。

```java
public class EasyUnlock {
  public ArrayList<AbstractCard> cards = null;
  public String title = null;
  public String tip = null;
}
```

