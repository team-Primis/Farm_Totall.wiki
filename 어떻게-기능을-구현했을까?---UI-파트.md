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
#### 외부
(inventory 스크립트)
```C#
public List<Item> characterItems = new List<Item>();
```
이 `characterItems` 컨테이너에 실제 Item 객체를 넣고 제거하면서 구현하였다.
##### 아이템 추가
(putInventory)
아이디 또는 이름 또는 해당 객체를 매개변수로 넣으면 인벤토리의 내부와 외부에 해당 아이템이 추가되도록 overloading하여 구현하였다.
매개변수로 받은 것을 이용해서 데이터베이스에서 Item 객체를 가져온다. 해당 Item이 처음 추가될 땐 `characterItems` 리스트에 새 아이템 추가, 외부 UI에 아이템이 추가되도록 한다. 이미 있는 아이템일 경우, 인벤토리에서 보이는 갯수만 바꿔준다.
```C#
public Item CheckForItem(int id){
    return characterItems.Find(item => item.id = id);
}

public void putInventory(int id, int plusNum=1){
    Item itemToAdd = db.GetItem(id); //db에서 아이템 객체를 가져오기
    if(itemToAdd == null){
        Debug.Log("해당 item이 db에 존재하지 않습니다.");
        return;
    }
    if(checkForItem(id) == null){ //아이템이 인벤토리에 없을 시
        Item item = new Item(itemToAdd); //아이템 객체 생성 
        item.count = plusNum;
        characterItems.Add(item); // 내부 인벤토리에 추가
        inventoryUI.AddNewItem(item); // 외부에도 추가
    }
    else{
        Item item = checkForItem(id);
        item.count+= plusNum;  // 아이템 갯수만 증가시키고
        inventoryUI.UpdateItemNumUICount(item); //증가시킨 것을 UI상으로 반영
    }
    itemToAdd.count += plusNum; //DB에도 갯수 증가된 것 반영
    sellingUI.isItemChanged = true;
}

```
##### 아이템 제거
(RemoveItem)
아이템이 하나밖에 없다면 객체 자체를 제거하고, 아이템이 여러개라면 갯수를 하나 줄이고 UI에 반영한다.
```C#
public void RemoveItem(int id){
   Item itemToRemove = CheckForItem(id);
   if(itemToRemove != null){
        if(itemToRemove.count == 1){
            characterItems.Remove(item);
            inventoryUI.RemoveItem(item);
            sellingUI.isItemChanged = true;
        }
        else{
            itemToRemove.count--;
            inventoryUI.UpdateItemNumUI(itemToRemove);
        }
    }
}

```

##### 아이템 사용
(UseItem)
id, 이름, 아이템, 장착된 아이템 자체(void) 등에 대해 overload 시켜 두었다.
아이템을 하나 감소시키고, 해당 효과를 캐릭터에 적용하는 식으로 구현하였다.
```C#
public void UseItem(Item item){
    if(item.Ename!="empty" && item.count>0 && item.category==Item.Category.Item){
        RemoveItem(item.id);
        sellingUI.isItemChanged=true;
        //stat이 dictionary 형태기 때문에, 특정 특성이 있는지 확인하고 효과를 적용시켜준다.
        //여기서는 체력을 회복시켜준다.
        if( item.stats.ContainsKey("recovery")){
            int recoveryInt = item.stats["recovery"];
            hpBar.FillHp(recoveryInt);
        }
    }
}
```
##### 아이템 분리
(PutSplitedItem)
장착된 아이템을 1개 / 나머지로 분리시킨다. 여기서는 살짝 트릭을 사용하였다.
원래 아이템을 삭제시키고, putInventory의 로직을 사용해서 갯수 1개 줄인 아이템 넣고, 1개짜리 아이템을 넣었다.
putInventory 함수 자체는 아이디가 같으면 하나로 통합되게 해놓았기 때문에, 별도로 코딩하였다.
```C#
public void PutSplitedItem(){
    if(equipedItem.count<=1) return;
    if(characterItems.Count >= 12) return ; //최대 인벤토리 크기 초과
    //기존 아이템 제거
    characterItems.Remove(equipedItem);
    inventoryUI.Remove(equipedItem);

    //갯수 하나 적은 아이템 넣기
    Item itemToAdd = new Item(equipedItem);
    itemToAdd.count = equipedItem.count-1;
    characterItems.Add(itemToAdd);
    inventoryUI.AddNewItem(itemToAdd);

    // 1개짜리 아이템 만들어서 넣기
    Item itenSplited= new Item(equipedItem);
    itemToAdd.count = 1;
    characterItems.Add(itenSplited);
    inventoryUI.AddNewItem(itenSplited);

    equipedItem = emptyItem; //장착템 초기화
    clearSlot();  //장착 표시 제거
    sellingUI.isItemChanged = true;

}

```

#### 내부 
(UIInventory 스크립트 + UIitem 스크립트)
##### inventoryUI의 핵심 기능
인벤토리 자체를 총괄하는 것이 inventoryUI로, 리스트를 하나 만들어 UIitem 스크립트를 넣어 관리한다. 
특정 이벤트가 일어났을때, inventoryUI의 list안의 UIitem을 돌면서, 고유 id가 일치하는 것을 찾아 결국 UIitem의 함수가 실행되도록 구현하였다. 해당 오브젝트가 비활성 상태여도 실행되도록 Awake를 이용하였다.
패널을 만들어 inventoryUI스크립트를 붙여두었고, gridLayout을 설정해 내부 요소가 붙기 좋도록 구현해 두었다.
Awake때 해당 문이 실행되어 uiitem이 스크립트로 붙어있는 슬롯의 프리팹이 해당 패널 안에 붙게 되고, uiitem 스크립트는 UIInventory 스크립트의 uiitems 리스트에 들어가게 된다.<br>
```C#
public List<UIItem> uiitems = new List<UIItem>();

private void Awake(){
    for(int i=0;i<12;i++){ //총 슬롯 12개
        GameObject instance = Instantiate(slotPrefab); 
        instance.transform.setParent(slotPanel);
        uiitems.Add(instance.GetComponentInChildren<UIItem>());
    }
    
}

```
<**grid layout group 설정한 모습**><br>
![image](https://user-images.githubusercontent.com/39826053/131715670-b1540063-fc51-477d-aa63-28a01a5a8932.png)
<**실제 uiitems 가 들어있는 모습**><br>
![image](https://user-images.githubusercontent.com/39826053/131715854-c3710299-6481-4b63-aadb-96d429899561.png)

##### 아이템 업데이트(AddNewItem)
특정 아이템을 매개변수로 넣으면, 인벤토리의 빈 공간에 해당 item에 해당하는 그림과 갯수를 UI상에 표시해주는 함수이다.
매개변수로 받은 아이템과 같은 이름의 아이템을 uiitems 리스트에서 돌아가면서 찾고, 해당 위치의 스크립트의 UpdateItem 함수를 실행시켜주면 된다.
UIItem의 UpdateItem 함수는, 해당 아이템이 소모품이면 갯수과 그림을, 소모품이 아니면 그림만 표시해주는 함수이다.

```C#
//UIInventory 함수
public void UpdateSlot(int slot, Item item){
    uiitems[slot].UpdateItem(item);
}
public void AddNewItem(Item item){
    UpdateSlot(uiitems.FindIndex(i=>i.item.Ename=="empty"),item);
}

//UIItem 함수
private item item;
public Text ItemCountText;

public void UpdateItem(Item item){
    this.item = item;
    if(this.item.Ename!="empty"){
        spriteImage.sprite = this.item.icon;
        spriteImage.color = Color.white;
        ItemCountText.text = this.item.count.ToString();
        //색깔 투명 관련 함수 생략.
    }
    else{
        spriteImage.color = Color.clear;
        ItemcountText.color = Color.clear;
    }
}

```

##### 아이템 선택 및 위치바꾸기
(OnPointerClick 내장 이용)
오른쪽 버튼으로 아이템을 클릭하고 빈공간이나 다른 아이템을 클릭하면 위치 바꾸기, 왼쪽 버튼 클릭 시 아이템이 장착되도록 만들었다. 오른쪽 버튼을 클릭한 상태에서는, 다른 아이템을 클릭하기 전에는 마우스를 따라다니며 드래그 같은 효과를 주도록 하였다. 이 기능은 게임오브젝트 하나(`selectedItem`)에 UIitem + 마우스를 따라다니도록 하는 스크립트를 부착하는 식으로 구현하였다.
빈 공간이나 다른 아이템을 누르는 경우 `selectedItem` 과 원래 아이템 위치의 item객체가 바뀌도록 해서 구현하였다.
```C#
pubic void OnPointerClick(PointEventData eventData){
    if(eventData.button==PointerEventData.InputButton.Right){
        if(this.item.Ename!="empty"){ //아이템 있는 칸 누름
            if(selectedItem.item.Ename!="empty"){

                //특정 아이템을 클릭한 다음(selectedItem이 뭔가 있음) 무언가 있는 칸을 누른다면 둘이 모양 바뀜
                Item clone = selectedItem.item;
                selectedItem.UpdateItem(this.item);
                UpdateItem(clone);
            }             
            else{
                //뭔가 클릭하기 전 아이템이 있는 칸을 누름 > 아이템이 드래그 되도록 바뀜. 원래칸은 빈 칸으로
                selectedItem.UpdateItem(this.item);
                UpdateItem(emptyItem);
            }
        }
        //빈공간 누름 + 전에 선택된 아이템 있음 > 선택되었던 아이템이 빈 공간에 채워짐
        else if (selectedItem.item!=emptyItem){
             UpdateItem(selectedItem.item);
             selectedItem.UpdateItem(emptyItem);
        }
    }
    else if(eventData.button==PointerEventData.InputButton.Left){
        inven.equipedItem = this.item; //아이템을 장착된 아이템으로 변경
    }
}
```

## UI 여닫기 관련
UI를 trigger 시키는 자판기, 보관함, 정산상자에 `DetectPlayer` 스크립트를 추가해서 trigger 시켰다. 유니티 인스펙터 창에서 각자 tag를 적어두고, 규칙에 맞게 UI를 배치한 후 해당 태그를 이용해서 특정 게임 오브젝트를 찾아오는 식으로 구현하였다.
```C#
void Awake(){
    Gameobject panelToOpen = Gameobject.Find("Canvas2").transform.Find(gameObject.tag+"Panel").gameObject;
}
```

