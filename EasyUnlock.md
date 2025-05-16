大多数情况下，你可能只想在一局游戏结束时才解锁异画，又不想写 patch。

`EasyUnlock` 便是为这种情况而生的，你可以通过订阅 `EasyUnlockSubscriber` 来在结算界面自行决定要解锁哪些异画，然后 `EasyUnlock` 会自动帮你弹出一个类似原版的解锁界面。

## `EasyUnlock`

```java
public class EasyUnlock {
    public ArrayList<AbstractCard> cards = null;
    public String title = null;
    public String tip = null;
}
```

### `cards`

代表你要解锁的异画卡（最多只会同时显示三张）。

之所以用 `AbstractCard` 而不是只存储 ID，是为了方便你在显示之前自行处理——例如如果一张卡的攻击牌和技能牌形态有不同的异画，就需要你写一个自行切换攻击牌和技能牌的逻辑。

### `title`, `tips`（可选）

`title` 和 `tip` 可以用于在解锁界面显示自定义的标题和底部提示。

如果留空的话，默认会显示“解锁新异画！”和“提示：你可以在大图预览界面切换是否启用异画。”。

### 用法

`EasyUnlock` 只提供了一个空的构造函数。要添加卡牌或是文本，需要使用成员函数。

`.cards(AbstractCard... cards)` 或者 `.cards(ArrayList<AbstractCard> cards)` 可以添加卡牌。注意，如果使用这种用法，那么不会自动解锁异画——你需要自己加上解锁（和开启）异画的逻辑。

如果你不需要特殊处理，也可以直接用 `.IDs(String... ids)` 或 `.IDs(ArrayList<String> ids)` 添加对应 ID 的卡牌。调用 `IDs` 会自动解锁并开启这几张牌的异画，不需要再特殊处理了。

类似地，`.title(String title)` 和 `.tip(String tip)` 也可以设置标题和提示。

这里有几个例子：

```java
new EasyUnlock().IDs("Miracle", "DeusExMachina", "Alpha");
```

这样会生成一个包括奇迹、机械降神和阿尔法三张牌的异画解锁界面。

```java
ArrayList<AbstractCard> cards = new ArrayList<>();
cards.add(CardLibrary.getCopy("Miracle"));
cards.add(CardLibrary.getCopy("DeusExMachina"));
cards.add(CardLibrary.getCopy("Alpha"));
cards.forEach(c -> {
    c.upgrade();
    SignatureHelper.unlock(c.cardID, true);
    SignatureHelper.enable(c.cardID, true);
});

return new EasyUnlock().cards(cards).title("这是标题，基米！").tip("提示：噶人闷机械战神特别强");
```

这样会生成一个包括这三张牌的升级版的异画解锁界面，并且标题和提示很有基米精神。

## `EasyUnlockSubscriber`

单独的 `EasyUnlock` 没有什么意义，它唯一的用法就是作为 `EasyUnlockSubscriber.receiveOnGameOver()` 的返回值。

```java
public interface EasyUnlockSubscriber {
    default EasyUnlock receiveOnGameOver(GameOverScreen screen) {
        return null;
    }
}
```

顾名思义，这个接口只有在游戏结束时的结算界面才会被调用。这时候 `AbstractDungeon.player` 和其它数据都还没有清空，可以在这时进行检查——例如是否碎心，是否是 A20 碎心，或者卡组中是否有某张卡。

作为一个接口，异画库并没有实现自动检测，需要调用 `SignatureHelper.registerEasyUnlock(EasyUnlockSubscriber subscriber)` 手动注册。

例如如果只在本局为自定义角色并且是 A20 碎心，并且卡组中有对应牌的情况下才可以解锁异画，可以这样写：

```java
public class MyEasyUnlock implements EasyUnlockSubscriber {
    @Override
    public EasyUnlock receiveOnGameOver(GameOverScreen screen) {
        if (AbstractDungeon.player instanceof MyCharacter && AbstractDungeon.ascensionLevel >= 20 &&
                screen instanceof VictoryScreen && CardCrawlGame.dungeon instanceof TheEnding) { // 检测是否碎心
            ArrayList<String> ids = new ArrayList<>();
            ids.add("MyModID:PaintballLob");
            ids.add("MyModID:BubbleGum")
            ids.add("MyModID:Moments");

            ids.removeAll(id -> Abstractdungeon.player.masterDeck.noneMatch(c -> c.cardID.equals(id));

            return new EasyUnlock().IDs(ids); // cards 为空的 EasyUnlock 会自动被忽略
        }
    }
}
```

然后在模组核心的 `receivePostInitialize` 里注册即可：

```java
SignatureHelper.registerEasyUnlock(new MyEasyUnlock());
```