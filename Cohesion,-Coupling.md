## Cohesion (응집도)
응집도란 모듈에 포함된 기능의 순수함을 나타내는 척도로,

모듈의 강도를 측정하는 단위다. 단계가 높을수록 순수하고 강하며 좋은 모듈이다.

**1. Cyclomatic Complexity**
  - Response For Class (RFC): 메소드 수 + 호출하는 메소드 종류의 수(중복제거)
<pre><code>
class GildedRose {
    Item[] items;

    public GildedRose(Item[] items) {
        this.items = items;
    }

    public void updateQuality() {
        for (int i = 0; i < items.length; i++) {
            Item item = items[i];
            GildedRoseItem gildedRoseItem = GildedRoseItemFactory.getInstance().createGildedRoseItem(item);
            gildedRoseItem.updateQuality();
            gildedRoseItem.updateSellIn();
        }
    }
}
</code></pre>
