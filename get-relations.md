```
public static void main(String[] args) {
        // the parameters are: parent entity, relation field name, parent id
	List<MyEntityChild> childs = new HCFConnection<>(MyEntityChild.class).getRelations(MyEntity.class, "childs", 1);
	childs.forEach(System.out::println);
}
```