## Cohesion (응집도)
응집도란 모듈에 포함된 기능의 순수함을 나타내는 척도로,

모듈의 강도를 측정하는 단위다. 단계가 높을수록 순수하고 강하며 좋은 모듈이다.

**1. Cohesion Metrics**
  * LCOM(Lack of cohension of methods)
    - 메소드 전체 조합에서 필드 교집합이 없는 개수 = P
    - 메소드 전체 조합에서 필드 교집합이 있는 개수 = Q
    - LCOM = |P| - |Q|, (단, |P| > |Q| 일 경우만), 또는 0
    - 예제 1

      ![1](https://user-images.githubusercontent.com/42139382/58449061-de5e6c00-8144-11e9-9306-74bfc8c147ff.png)
      - 계산 : LCOM = (교집합이 없는 개수)2 - (교집합이 있는 개수)1 = 1
               ※ 교집합이 있는 갯수가 더 많을때는 0

    - 예제 2

      ![1](https://user-images.githubusercontent.com/42139382/58449213-883df880-8145-11e9-83ef-a00aab564f37.png)
      - 계산 : LCOM = (교집합이 없는 개수)9 - (교집합이 있는 개수)1 = 8
               ※ 이 예제에서 메서드 조합 전체의 갯수는 10
    - LCOM값이 0에 가까울 수록 Cohesion은 High (즉, 0에 가까울 수록 긍정적)
     
## Coupling (결합도)
모듈과 모듈간의 상호 의존 정도를 나타내는 척도.

**1. Coupling Metrics**
  * **R**esponse **F**or **C**lass (RFC) : 메소드 수 + 호출하는 메소드 종류의 수(중복제거)
    - RFC 값은 6 - 생성자인 GildedRose(Item[] items) 메소드, UpdateQuality() 메소드 : 총 2개 - 호출하는 메소드는 getInstance(), createGildedRoseItem(item), updateQuality(), updateSellin() : 총 4개
    - 만약 gildedRoseItem.updateQuality()를 한번 더 호출한다면? => 그래도 6 중복 제거이므로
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

  * **C**oupling **B**etween **O**bjects (CBO): 클래스 참조 횟수+참조된 횟수 (생성자로 호출된 경우 & 단순히 Reference type으로 전달하는 경우는 제외)
    - CBO 값은 5 - Item을 생성 또는 호출하는 클래스는 모두 7개 : AgedBrieItem, BackstagePassItem, GildedRose, GildedRoseItem, NormalItem, SulfurasItem, GildedRoseItemFactory - 하지만, 생성자에서만 사용하는 경우인 SulfurasItem(:updateQuality() 메소드는 빈칸임), Reference Type으로 사용하는 GildedRose 의 경우는 제외됨.
<pre><code>
public class Item {

    public String name;
    public int sellIn;
    public int quality;

    public Item(String name, int sellIn, int quality) {
        this.name = name;
        this.sellIn = sellIn;
        this.quality = quality;
    }

   @Override
   public String toString() {
        return this.name + ", " + this.sellIn + ", " + this.quality;
    }
}
</code></pre>

## CK Metrics 소개
Metrics by Chidamber & Kemerer

RFC, CBO, LCOM, WMC, NOC, DIT 지표의 종합

  * Response For a Class (RFC)
  * Coupling between objects (CBO)
  * Lack of Cohesion in Methods (LCOM)
  * Weighted Methods Per Class (WMC)
    - Class를 개발하고 유지하는 데 얼마나 많은 시간과 노력이 필요한지에 대한 예측 요소 - 더 많은 method를 가지고 있을 수록 자식 Class에 미치는 영향은 크다.
    - Class의 Complexity : 메소드 당 1(생성자는 제외), 메소드의 Complexity의 총합(if절 등)
  * Number of Children (NOC)
    - 클래스 계층 구조의 클래스에 종속 된 즉각적인 하위 클래스 수 (작은값을 가질수록 재사용성이 떨어짐. 낮은 복잡도.)
    - 적당선에서..마무리 필요..
  * Depth of Inheritance Tree (DIT)
    - 노드에서 트리의 루트까지의 최대 길이
      (개발자의 이해도가 높은 소스의 경우 대개 작은 값을 가지지만, 이는 재사용성이 떨어지는 소스일 가능성이 높음)
    - 적당선에서..마무리 필요..
  * CK Matrix
     ![1](https://user-images.githubusercontent.com/42139382/58449563-d69fc700-8146-11e9-8428-62254f4bb5f0.png)

## STAN4J 소개
Structure Analysis for JavaStructure Analysis for Java
  * CK Metircs 수치를 측정해줌.
  * Eclipse Plug-in 형태로 제공(http://stan4j.com/download/ide/)
     ![1](https://user-images.githubusercontent.com/42139382/58450583-84f93b80-814a-11e9-9130-90097a1fc94c.png)
 
