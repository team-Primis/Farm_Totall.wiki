## 아이템
인벤토리, 보관함, 판매상자,자판기에 공통으로 쓰이는 '아이템' 에 대해 미리 클래스와 생성자를 정의하였다.
```C#
public class Item{
    public int Id;
    public string Kname; 
    public string Ename; 
    public string description; 
    public Sprite icon;  
    public int count;
    public Category category;
    public enum Category{
        item,tool,empty
    }
    public Dictionary<string,int> stats = new Dictionary<string,int>(); //체력회복:5 이런 식으로 사용
}

```
## 데이터베이스
빈 GameObject 하나를 만들고, 리스트 하나를 만들어, 인게임에서 사용할 모든 아이템에 대한 정보를 넣어두었다.<br>
`GetItem` 함수를 만들어 아이디와 영어이름을 통해 해당 Item을 리턴하도록 구현해 두었다.

## 인벤토리
외부(인게임 상 보이는 부분 - 유니티 UI )와 내부(실제 아이템 들어있는 공간 )으로 나누어서 구현하였다.
#### 외부 (inventory 스크립트)
```C#
public List<Item> characterItems = new List<Item>();
```
이 `characterItems` 컨테이너에 실제 Item 객체를 넣고 제거하면서 구현하였다.
##### 아이템 추가(putInventory)
아이디 또는 이름 또는 해당 객체를 매개변수로 넣으면 인벤토리의 내부와 외부에 해당 아이템이 추가되도록 구현하였다.





