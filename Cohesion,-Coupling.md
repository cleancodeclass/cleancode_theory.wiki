## Cohesion (응집도)
응집도란 모듈에 포함된 기능의 순수함을 나타내는 척도로,

모듈의 강도를 측정하는 단위다. 단계가 높을수록 순수하고 강하며 좋은 모듈이다.

## Coupling (결합도)
모듈과 모듈간의 상호 의존 정도를 나타내는 척도.


**1. Cyclomatic Complexity**

**1. Coupling Metrics**
  * Response For Class (RFC): 메소드 수 + 호출하는 메소드 종류의 수(중복제거)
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
    - RFC 값은 6 - 생성자인 GildedRose(Item[] items) 메소드, UpdateQuality() 메소드 : 총 2개 - 호출하는 메소드는 getInstance(), createGildedRoseItem(item), updateQuality(), updateSellin() : 총 4개
    - 만약 gildedRoseItem.updateQuality()를 한번 더 호출한다면? => 그래도 6 중복 제거이므로

**2. Cohesion Metrics **